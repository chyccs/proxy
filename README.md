# 프록시 설정 테스트 환경 (Proxy Configuration Test Environment)

이 프로젝트는 다양한 프록시 설정(순방향 프록시, 역방향 프록시 등)을 로컬 환경에서 간편하게 비교하고 검증할 수 있는 종합 테스트 랩을 제공합니다. 본 환경은 포워드 프록시(기본 Squid, 우분투 기반 수동 설치 Squid, CONNECT 터널링이 지원되는 커스텀 Nginx, Apache httpd 포워드 프록시), 리버스 프록시(Nginx), 그리고 보안 HTTPS 통신 검증을 위한 모의(Mock) API 백엔드로 구성되어 있습니다.

## 🛠️ 기술 스택 및 서비스 목록

이 워크스페이스는 `docker-compose.yml`을 통해 다음과 같은 서비스를 제공합니다.

| 서비스명 | 프록시 분류 | 호스트 포트 | 컨테이너 포트 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| **`squid`** | 포워드 프록시 | `9000` | `3128` | 공식 Ubuntu Squid 이미지를 사용하는 표준 HTTP/HTTPS 순방향 프록시. |
| **`squid-ubuntu`** | 포워드 프록시 | `9004` | `3128` | 순정 Ubuntu 22.04 이미지에 직접 Squid를 설치하고 실행하는 커스텀 포워드 프록시. |
| **`mock-api`** | 백엔드 API (HTTP) | *내부망 전용* | `80` | 요청 정보 및 헤더를 검사하기 위해 `kennethreitz/httpbin`으로 실행되는 모의 서버. |
| **`mock-api-https`** | 백엔드 API (HTTPS) | `9001` | `443` | 자체 서명 인증서(Self-signed)를 사용하여 `mock-api` 앞단에서 SSL을 터미네이션하는 Nginx 서비스. |
| **`nginx-forward-proxy`** | 포워드 프록시 | `9002` | `8080` | `ngx_http_proxy_connect_module` 모듈을 패치 및 컴파일하여 HTTPS 터널링(`CONNECT` 메서드)을 지원하는 커스텀 Nginx. |
| **`nginx-proxy`** | 리버스 프록시 | `9003` | `9000` | 외부 요청을 내부 `mock-api-https` 서비스로 라우팅하는 표준 Nginx 역방향 프록시. |
| **`apache-forward-proxy`** | 포워드 프록시 | `9005` | `8080` | Apache httpd 엔진에 순방향 프록시 및 CONNECT 터널링 모듈을 활성화한 HTTP/HTTPS 포워드 프록시. |

---

## 🔒 자체 서명 인증서 설정

HTTPS 모의 서버 통신을 위한 테스트용 SSL 인증서가 [certs/](file:///Users/gr/Documents/Workspace/proxy/certs) 디렉토리에 미리 생성되어 있습니다.
- `CN=mock-api`
- `SAN=DNS:mock-api,DNS:localhost`

인증서를 만료 등의 이유로 직접 재생성해야 하는 경우 다음 명령어를 사용하십시오.
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/server.key -out certs/server.crt \
  -subj "/CN=mock-api" \
  -addext "subjectAltName=DNS:mock-api,DNS:localhost"
```

---

## 🏗️ 오프라인(폐쇄망) Nginx Forward Proxy 빌드 설계

외부 인터넷 연결이 불가능한 폐쇄망 환경을 고려하여, `Dockerfile.nginx-forward`는 빌드 시점에 실시간 네트워크 다운로드를 받지 않고 로컬 자원을 활용하여 빌드되도록 작성되었습니다.

1. **Nginx 소스 아카이브**: `nginx-1.26.3.tar.gz` (루트 디렉토리에 위치해야 하며, Git 관리 대상에서 제외됩니다.)
2. **모듈 소스**: `ngx_http_proxy_connect_module` 폴더가 루트 디렉토리에 복사(혹은 클론)되어 있어야 합니다.

### Dockerfile 빌드 특징
- 멀티 스테이지 빌드(`builder` -> 최종 런타임 이미지)를 적용하여 실행 이미지 용량을 최소화하고 컴파일 도구를 남기지 않습니다.
- 패치 파일(`proxy_connect_rewrite_102101.patch`)과의 호환성을 위해 Nginx 버전을 안정 버전인 `nginx:1.26-alpine`으로 고정하였습니다.
- 로컬 파일 복사 방식으로 빌드하므로, 컨테이너 빌드 과정에서 외부 패키지를 직접 다운로드하는 런타임 의존성이 차단되어 안전합니다.

---

## 🚀 실행 방법

모든 컨테이너 서비스를 빌드하고 백그라운드에서 기동하려면 아래 명령어를 실행하십시오.
```bash
docker compose up -d --build
```

실행 중인 모든 서비스를 중지하고 컨테이너를 제거하려면 아래 명령어를 실행하십시오.
```bash
docker compose down
```

---

## 🧪 검증 및 테스트 명령어 가이드

동작 중인 각 프록시 서버는 다음 `curl` 명령어를 통해 손쉽게 프록시 동작을 검증할 수 있습니다.

### 1. 기본 Squid 포워드 프록시 검증 (`localhost:9000`)
- **HTTP 요청 테스트**:
  ```bash
  curl -s -x http://localhost:9000 http://mock-api/headers
  ```
- **HTTPS 요청 테스트** (자체 서명 인증서 무시를 위해 `-k` 옵션 사용):
  ```bash
  curl -s -k -x http://localhost:9000 https://mock-api-https/headers
  ```

### 2. Ubuntu 기반 수동 설치 Squid 포워드 프록시 검증 (`localhost:9004`)
- **HTTP 요청 테스트**:
  ```bash
  curl -s -x http://localhost:9004 http://mock-api/headers
  ```
- **HTTPS 요청 테스트**:
  ```bash
  curl -s -k -x http://localhost:9004 https://mock-api-https/headers
  ```

### 3. 모의 HTTPS 백엔드 직접 연결 검증 (`localhost:9001`)
- **HTTPS 접속 테스트**:
  ```bash
  curl -s -k https://localhost:9001/headers
  ```

### 4. Nginx 커스텀 포워드 프록시 검증 (`localhost:9002`)
- **HTTP 요청 테스트**:
  ```bash
  curl -s -x http://localhost:9002 http://mock-api/headers
  ```
- **HTTPS 요청 테스트** (클라이언트와 서버 간의 SSL CONNECT 터널 접속 검증):
  ```bash
  curl -s -k -x http://localhost:9002 https://mock-api-https/headers
  ```

### 5. Nginx 역방향(Reverse) 프록시 검증 (`localhost:9003`)
- **역방향 라우팅 및 SSL 프록시 접속 테스트**:
  ```bash
  curl -s http://localhost:9003/headers
  ```

### 6. Apache httpd 포워드 프록시 검증 (`localhost:9005`)
- **HTTP 요청 테스트**:
  ```bash
  curl -s -x http://localhost:9005 http://mock-api/headers
  ```
- **HTTPS 요청 테스트** (Apache CONNECT 모듈 기반 터널 접속 검증):
  ```bash
  curl -s -k -x http://localhost:9005 https://mock-api-https/headers
  ```