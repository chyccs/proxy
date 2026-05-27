# 우분투 서버 환경 프록시 패키지 수동 설치 및 구성 가이드

이 문서는 Docker 환경을 사용하지 않고, 단일 Ubuntu 서버(20.04 또는 22.04 LTS)에 이 프로젝트의 모든 프록시 컴포넌트(Squid, Mock API, Nginx Forward/Reverse Proxy, Apache Forward Proxy)를 직접 설치하고 유기적으로 구성하는 수동 설치 매뉴얼입니다.

단일 서버 내에서 바이너리 및 설정의 충돌을 방지하기 위해 다음과 같이 역할을 격리하여 구성합니다.
* **시스템 기본 Nginx (Apt 패키지)**: `mock-api-https` (SSL 터미네이션, Port 9001) 및 `nginx-proxy` (역방향 프록시, Port 9003) 담당
* **커스텀 Nginx (소스 컴파일 설치, `/usr/local/nginx-forward`)**: `nginx-forward-proxy` (CONNECT 패치 탑재 포워드 프록시, Port 9002) 담당
* **Apache HTTP Server (Apt 패키지)**: `apache-forward-proxy` (포워드 프록시 및 CONNECT 터널링, Port 9005) 담당

---

## 🗺️ 전체 구성 요약 및 네트워킹 계획

단일 서버 내부에서 도메인 및 포트 해석을 위해 로컬 DNS(Hosts 파일) 설정과 포트 맵핑을 아래와 같이 조율합니다.

### 1. 로컬 호스트 네임 바인딩 (`/etc/hosts`)
가상 도메인을 로컬 IP로 매핑하여 프록시 및 curl 테스트가 가능하도록 설정합니다.
```bash
sudo bash -c 'cat <<EOF >> /etc/hosts

# 프록시 테스트용 가상 도메인
127.0.0.1 mock-api
127.0.0.1 mock-api-https
EOF'
```

### 2. 컴포넌트별 리스닝 포트 요약
* **Mock API (httpbin)**: `127.0.0.1:8081` (Gunicorn 구동)
* **Squid 포워드 프록시 (Apt)**: `0.0.0.0:9000` (또는 수동 빌드된 포트 `9004`)
* **Mock API HTTPS 터미네이션**: `0.0.0.0:9001` (기본 Nginx 가상호스트)
* **Nginx Forward Proxy (컴파일 설치)**: `0.0.0.0:9002`
* **Nginx Reverse Proxy**: `0.0.0.0:9003` (기본 Nginx 가상호스트)
* **Apache Forward Proxy (Apt)**: `0.0.0.0:9005` (Apache 가상호스트 및 모듈 활성화)

---

## 🔒 0. 테스트용 자체 서명 인증서 생성

HTTPS 테스트를 위해 SSL 인증서 파일이 필요합니다. 임의의 디렉토리 `/etc/nginx/certs`에 인증서를 생성합니다.

```bash
sudo mkdir -p /etc/nginx/certs
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/certs/server.key \
  -out /etc/nginx/certs/server.crt \
  -subj "/CN=mock-api" \
  -addext "subjectAltName=DNS:mock-api,DNS:localhost"
```

---

## 📦 1. Squid Forward Proxy 설치 및 설정 (Port 9000)

Ubuntu 공식 패키지 저장소의 Squid를 사용하여 포워드 프록시를 구동합니다.

### 1-1. 패키지 설치
```bash
sudo apt update
sudo apt install -y squid
```

### 1-2. 설정 파일 적용
제공된 `squid.conf` 파일 내용을 적용하되, 포트를 `9000`으로 바인딩합니다.
```bash
# 기본 설정 백업
sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.bak

# 설정 파일 덮어쓰기
sudo tee /etc/squid/squid.conf > /dev/null <<'EOF'
# Squid Forward Proxy 설정
acl localnet src 127.0.0.1/32
acl localnet src 10.0.0.0/8
acl localnet src 172.16.0.0/12
acl localnet src 192.168.0.0/16

acl SSL_ports port 443
acl Safe_ports port 80
acl Safe_ports port 443

http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports
http_access allow localhost
http_access allow localnet
http_access deny all

# 포트 설정 (9000번 포트로 구동)
http_port 9000

coredump_dir /var/spool/squid
refresh_pattern .		0	20%	4320
EOF
```

### 1-3. 서비스 구동 및 상태 확인
```bash
sudo systemctl restart squid
sudo systemctl enable squid
sudo systemctl status squid
```

---

## 🐍 2. Mock API (httpbin) 가상환경 설치 및 기동 (Port 8081)

Python의 WSGI 웹서버인 `Gunicorn`을 사용해 `httpbin` 앱을 백그라운드 데몬으로 띄웁니다.

### 2-1. 의존성 패키지 및 파이썬 가상환경 구축
```bash
sudo apt install -y python3-pip python3-venv python3-dev
sudo mkdir -p /opt/httpbin
sudo python3 -m venv /opt/httpbin/venv

# 가상환경 활성화 및 패키지 설치
source /opt/httpbin/venv/bin/activate
pip install --upgrade pip
pip install gunicorn httpbin
```

### 2-2. systemd 서비스 등록 (백그라운드 자동 기동용)
Systemd 서비스 유닛을 작성하여 httpbin이 부팅 시 자동으로 실행되도록 설정합니다.
```bash
sudo tee /etc/systemd/system/httpbin.service > /dev/null <<'EOF'
[Unit]
Description=httpbin Mock API Server
After=network.target

[Service]
Type=simple
User=nobody
WorkingDirectory=/opt/httpbin
ExecStart=/opt/httpbin/venv/bin/gunicorn -b 127.0.0.1:8081 httpbin:app
Restart=always

[Install]
WantedBy=multi-user.target
EOF
```

### 2-3. 서비스 구동
```bash
sudo systemctl daemon-reload
sudo systemctl enable httpbin
sudo systemctl start httpbin
sudo systemctl status httpbin
```

---

## 🌐 3. 기본 Nginx 설치 및 모의 HTTPS/역방향 프록시 구성 (Port 9001, 9003)

Ubuntu 패키지 매니저로 기본 Nginx를 설치한 후, 가상 호스트 설정을 추가하여 HTTPS 모의 서버와 역방향 프록시 역할을 분담합니다.

### 3-1. 기본 Nginx 설치
```bash
sudo apt install -y nginx
```

### 3-2. Mock API HTTPS 설정 (Port 9001)
`https://mock-api-https` 요청을 수신하여 로컬의 `httpbin (127.0.0.1:8081)`으로 프록시 패스해 주는 서버 블록을 작성합니다.
```bash
sudo tee /etc/nginx/sites-available/mock-api-https > /dev/null <<'EOF'
server {
    listen 9001 ssl;
    server_name mock-api-https localhost;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
EOF
```

### 3-3. Nginx 역방향 프록시 설정 (Port 9003)
`http://localhost:9003`으로 들어오는 모든 일반 웹 트래픽을 SSL 터미네이션 서버(`https://localhost:9001`)로 넘겨줍니다.
```bash
sudo tee /etc/nginx/sites-available/nginx-reverse-proxy > /dev/null <<'EOF'
server {
    listen 9003;
    server_name localhost;

    location / {
        proxy_pass https://127.0.0.1:9001;
        proxy_set_header Host mock-api-https;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 자체 서명 인증서 검증 무시
        proxy_ssl_verify off;
    }
}
EOF
```

### 3-4. 사이트 활성화 및 Nginx 재시작
```bash
sudo ln -sf /etc/nginx/sites-available/mock-api-https /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/nginx-reverse-proxy /etc/nginx/sites-enabled/

# 기본 default 사이트 비활성화 (포트 충돌 방지용)
sudo rm -f /etc/nginx/sites-enabled/default

# Nginx 구문 검사 후 재시작
sudo nginx -t
sudo systemctl restart nginx
```

---

## 🛠️ 4. CONNECT 모듈 패치 커스텀 Nginx 소스 빌드 및 설치 (Port 9002)

HTTPS CONNECT 터널링 기능이 필요한 포워드 프록시 서버용 Nginx 바이너리를 소스 컴파일하여 `/usr/local/nginx-forward`에 독립적으로 배치합니다.

### 4-1. 빌드 필수 패키지 설치
```bash
sudo apt install -y build-essential libpcre3 libpcre3-dev zlib1g zlib1g-dev libssl-dev libxslt1-dev libgd-dev libgeoip-dev patch git
```

### 4-2. Nginx 소스 및 CONNECT 터널링 모듈 준비
프로젝트 루트 폴더에 미리 받아놓은 파일이 있을 경우 이를 사용하거나, 인터넷이 가능한 상태라면 직접 새로 다운로드합니다.
```bash
mkdir -p ~/nginx-build && cd ~/nginx-build

# 1. Nginx 1.26.3 소스 압축 해제 (또는 다운로드)
# wget http://nginx.org/download/nginx-1.26.3.tar.gz
tar -zxf nginx-1.26.3.tar.gz

# 2. CONNECT 모듈 클론 (또는 준비)
# git clone https://github.com/chobits/ngx_http_proxy_connect_module.git
```

### 4-3. Nginx 소스 패치 적용 및 소스 컴파일 빌드
```bash
cd nginx-1.26.3
# Nginx 1.26.x 버전에 맞는 패치 파일 적용
patch -p1 < ../ngx_http_proxy_connect_module/patch/proxy_connect_rewrite_102101.patch

# 빌드 구성 설정 (의존성 경로 및 설치 공간을 독립 디렉토리로 격리)
./configure \
  --prefix=/usr/local/nginx-forward \
  --sbin-path=/usr/local/nginx-forward/sbin/nginx \
  --conf-path=/usr/local/nginx-forward/conf/nginx.conf \
  --pid-path=/usr/local/nginx-forward/run/nginx.pid \
  --lock-path=/usr/local/nginx-forward/run/nginx.lock \
  --error-log-path=/usr/local/nginx-forward/log/error.log \
  --http-log-path=/usr/local/nginx-forward/log/access.log \
  --with-http_ssl_module \
  --with-http_v2_module \
  --add-module=../ngx_http_proxy_connect_module

# 컴파일 및 설치
make
sudo make install
```

### 4-4. 커스텀 Nginx 설정 파일 적용
포워드 프록시 전용 설정 파일(`/usr/local/nginx-forward/conf/nginx.conf`)을 작성합니다.
```bash
sudo tee /usr/local/nginx-forward/conf/nginx.conf > /dev/null <<'EOF'
worker_processes  1;
events { worker_connections 1024; }

http {
    log_format proxy_log '$remote_addr - $remote_user [$time_local] '
                         '"$request" $status $body_bytes_sent '
                         '"$http_host" "$http_user_agent" '
                         'upstream: $upstream_addr';

    access_log /usr/local/nginx-forward/log/access.log proxy_log;
    error_log  /usr/local/nginx-forward/log/error.log warn;

    server {
        listen 9002;

        # 로컬 DNS 리졸버 적용 (기본 시스템 DNS)
        resolver 8.8.8.8 1.1.1.1 valid=300s;
        resolver_timeout 5s;

        # HTTPS CONNECT 터널링 설정 활성화
        proxy_connect;
        proxy_connect_allow            443 563;
        proxy_connect_connect_timeout  10s;
        proxy_connect_read_timeout     10s;
        proxy_connect_send_timeout     10s;

        location / {
            # Forward Proxy: 수신된 요청 Host 값 기반으로 단순 전달
            proxy_pass http://$http_host$request_uri;
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            proxy_connect_timeout 10s;
            proxy_read_timeout 30s;
            proxy_send_timeout 30s;
        }
    }
}
EOF
```

### 4-5. 커스텀 Nginx systemd 등록 및 실행
기본 Nginx와 겹치지 않게 시스템 서비스로 등록합니다.
```bash
sudo tee /etc/systemd/system/nginx-forward.service > /dev/null <<'EOF'
[Unit]
Description=Custom Nginx Forward Proxy (with CONNECT support)
After=network.target

[Service]
Type=forking
PIDFile=/usr/local/nginx-forward/run/nginx.pid
ExecStartPre=/usr/local/nginx-forward/sbin/nginx -t -q -g 'daemon on; master_process on;'
ExecStart=/usr/local/nginx-forward/sbin/nginx -g 'daemon on; master_process on;'
ExecReload=/usr/local/nginx-forward/sbin/nginx -g 'daemon on; master_process on;' -s reload
ExecStop=-/sbin/start-stop-daemon --quiet --stop --retry QUIT/5 --pidfile /usr/local/nginx-forward/run/nginx.pid
TimeoutStopSec=5
KillMode=mixed

[Install]
WantedBy=multi-user.target
EOF
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable nginx-forward
sudo systemctl start nginx-forward
sudo systemctl status nginx-forward
```

---

## 🌲 5. Apache HTTP Server 포워드 프록시 설치 및 구성 (Port 9005)

우분투 기본 패키지 관리자를 통해 Apache 서버를 설치하고, 프록시 관련 모듈을 활성화하여 포워드 프록시로 동작하도록 가상 호스트를 구성합니다.

### 5-1. Apache 패키지 설치
```bash
sudo apt install -y apache2
```

### 5-2. 프록시 모듈 활성화
Apache가 순방향 프록시 및 CONNECT 터널링을 처리할 수 있도록 내장 모듈을 활성화합니다.
```bash
sudo a2enmod proxy proxy_http proxy_connect
```

### 5-3. 포워드 프록시 전용 가상 호스트 설정 (Port 9005)
Apache가 포트 `9005`에서 신호를 대기하고 순방향 프록시 동작을 수행하도록 전용 설정 파일을 작성합니다.
```bash
sudo tee /etc/apache2/sites-available/apache-forward-proxy.conf > /dev/null <<'EOF'
# 9005번 포트로 서비스 대기하도록 지시
Listen 9005

<VirtualHost *:9005>
    # 순방향 프록시 활성화
    ProxyRequests On
    ProxyVia On

    # SSL CONNECT 터널링을 허용할 원격 포트 정의
    AllowCONNECT 443 563

    # 프록시 요청 접근 제어 허용
    <Proxy *>
        Require all granted
    </Proxy>

    # 로그 설정 분리
    ErrorLog ${APACHE_LOG_DIR}/apache-forward-error.log
    CustomLog ${APACHE_LOG_DIR}/apache-forward-access.log combined
</VirtualHost>
EOF
```

### 5-4. 사이트 활성화 및 Apache 서버 재시작
```bash
# 가상 호스트 사이트 활성화
sudo a2ensite apache-forward-proxy

# 구문 검사 및 설정 재시작
sudo apache2ctl configtest
sudo systemctl restart apache2
sudo systemctl enable apache2
```

---

## 🧪 6. 직접 검증 테스트 목록

모든 컴포넌트가 우분투 서버 위에 직접 구동 중일 때, 다음 명령어로 프록시 동작을 테스트할 수 있습니다.

### 1) Squid 포워드 프록시 (Port 9000) 테스트
```bash
# HTTP 요청 프록시
curl -s -x http://localhost:9000 http://mock-api/headers

# HTTPS 요청 프록시
curl -s -k -x http://localhost:9000 https://mock-api-https/headers
```

### 2) Mock API HTTPS 백엔드 직접 테스트 (Port 9001)
```bash
curl -s -k https://localhost:9001/headers
```

### 3) 커스텀 Nginx 포워드 프록시 (Port 9002) 테스트
```bash
# HTTP 요청 프록시
curl -s -x http://localhost:9002 http://mock-api/headers

# HTTPS CONNECT 터널링 테스트
curl -s -k -x http://localhost:9002 https://mock-api-https/headers
```

### 4) Nginx 리버스 프록시 (Port 9003) 테스트
```bash
curl -s http://localhost:9003/headers
```

### 5) Apache httpd 포워드 프록시 (Port 9005) 테스트
```bash
# HTTP 요청 프록시
curl -s -x http://localhost:9005 http://mock-api/headers

# HTTPS CONNECT 터널링 테스트
curl -s -k -x http://localhost:9005 https://mock-api-https/headers
```
