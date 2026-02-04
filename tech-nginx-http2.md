# Nginx HTTP/2 및 성능 최적화

## 개요

Nginx를 통해 HTTP/2, Keep-alive, SSL 설정 등을 최적화하여 클라이언트-서버 간 통신 성능을 향상시켰습니다.

## 적용된 최적화 항목

### HTTP/2 설정

```nginx
server {
    listen 443 ssl;
    http2 on;
    ...
}
```

**목적:**

- HTTP/2의 멀티플렉싱으로 여러 요청을 동시에 처리
- 헤더 압축(HPACK)으로 오버헤드 감소
- 단일 TCP 연결로 여러 스트림 관리

**설정:**

- `http2_max_concurrent_streams 128`: 동시에 처리할 수 있는 최대 스트림 수

### Keep-Alive 설정

#### Server와의 Keep-Alive 연결 유지

```nginx
upstream api_server {
    server server:8080;
    keepalive 32;
    keepalive_timeout 60s;
    keepalive_requests 1000;
}
```

**목적:**

- TCP 연결 재사용으로 3-way handshake 오버헤드 제거
- 연결 재설정 비용 감소

**설정값:**

- `keepalive 32`: 캐시할 유휴 연결 수
- `keepalive_timeout 60s`: 연결 유지 시간
- `keepalive_requests 1000`: 연결당 최대 요청 수

**연결당 최대 요청 수가 필요한 이유:**

- 장시간 유지된 연결은 메모리를 계속 차지하므로, 주기적으로 연결을 끊고 새로 만들어서 메모리 정리

### 프록시 설정

```nginx
location /api/ {
    proxy_pass http://api_server;
    proxy_http_version 1.1;
    proxy_set_header Connection "";  # Keep-Alive 활성화
    ...
}
```

**내부 통신은 HTTP/1.1 유지하는 이유:**

- 서버에서 추가적인 http2 설정 없이 기존 구조 유지 가능
- HTTP/1.1에서 Keep-Alive 연결을 재사용하면 HTTP/2 없이도 성능이 충분하고 더 간단하고 예측 가능함

**특징:**

- `Connection ""`: Keep-Alive 연결 유지 (Connection 헤더 제거)
- 서버와 재사용 가능한 연결 유지

### SSL/TLS 보안 설정

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ecdh_curve X25519:prime256v1:secp384r1;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:...;
ssl_prefer_server_ciphers off;
```

**설정 기준:**

- Mozilla 권장 설정 참고 (https://ssl-config.mozilla.org/)
- 최신 프로토콜(TLS 1.2, 1.3)만 지원
- 강력한 암호화 알고리즘 사용

#### 보안 헤더

```nginx
add_header Strict-Transport-Security "max-age=63072000" always;
```

**목적:**

- HSTS로 항상 HTTPS 사용 강제

[**HSTS란?**](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)

#### SSL 세션 캐싱

```nginx
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 1d;
ssl_session_tickets on;
```

**목적:**

- TLS handshake 성능 향상
- 세션 재개를 통한 연결 시간 단축

[**TLS handshake란?**](https://www.cloudflare.com/ko-kr/learning/ssl/what-happens-in-a-tls-handshake/)

### 응답 압축 (gzip)

```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types text/plain text/css text/xml text/javascript
           application/json application/javascript application/xml+rss;
```

**목적:**

- 응답 크기 감소
- 네트워크 대역폭 절감

**설정:**

- `gzip_min_length 1024`: 1KB 이상의 응답만 압축
- `gzip_vary on`: 압축 여부를 Vary 헤더에 기록
