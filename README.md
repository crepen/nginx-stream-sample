# Nginx Multi-Tenant Reverse Proxy Sample

SNI 기반 라우팅을 활용한 멀티 테넌트 Nginx 구성 샘플입니다.  
Root Nginx가 TLS SNI를 미리 읽어 도메인별 Slave Nginx로 트래픽을 분기하고, Slave Nginx가 TLS를 종료한 뒤 백엔드로 프록시합니다.

---

## 디렉터리 구조

```
.
├── root-nginx/
│   ├── nginx.conf          # Root Nginx 메인 설정 (stream + http)
│   ├── slave1.conf         # HTTP → nginx-slave-1 프록시 설정
│   └── slave2.conf         # HTTP → nginx-slave-2 프록시 설정
├── nginx-slave-1/
│   └── demo.slave1.localtest.local.conf   # Slave-1 가상호스트 (TLS 종료)
└── nginx-slave-2/
    └── demo.slave2.localtest.local.conf   # Slave-2 가상호스트 (TLS 종료)
```

---

## 구성 요소

| 컨테이너 | 역할 |
|---|---|
| `root-nginx` | SNI 기반 스트림 라우터 + HTTP 리버스 프록시 |
| `nginx-slave-1` | `*.slave1.localtest.local` TLS 종료 및 백엔드 프록시 |
| `nginx-slave-2` | `*.slave2.localtest.local` TLS 종료 및 백엔드 프록시 |
| `backend-server-slave1` | Slave-1 실제 애플리케이션 서버 (`:3000`) |
| `backend-server-slave2` | Slave-2 실제 애플리케이션 서버 (`:3000`) |

---

## 흐름도

### HTTPS 요청 흐름 (포트 443)

```mermaid
flowchart TD
    Client(["클라이언트"])

    subgraph Root["root-nginx"]
        Stream["stream 블록\n포트 443\nssl_preread on\nproxy_protocol on"]
        Map{"ssl_preread_server_name\n도메인 분기"}
    end

    subgraph Slave1["nginx-slave-1"]
        S1_443["포트 443\nssl + proxy_protocol\nTLS 종료"]
        S1_80["포트 80\nproxy_protocol\nHTTP → HTTPS 리다이렉트"]
    end

    subgraph Slave2["nginx-slave-2"]
        S2_443["포트 443\nssl + proxy_protocol\nTLS 종료"]
        S2_80["포트 80\nproxy_protocol\nHTTP → HTTPS 리다이렉트"]
    end

    B1(["backend-server-slave1\n:3000"])
    B2(["backend-server-slave2\n:3000"])

    Client -->|"HTTPS :443"| Stream
    Stream --> Map
    Map -->|"*.slave1.localtest.local"| S1_443
    Map -->|"*.slave2.localtest.local"| S2_443
    Map -->|"default"| Default["127.0.0.1:444\n(default fallback)"]

    S1_443 -->|"proxy_protocol\n실제 IP 복원"| B1
    S2_443 -->|"proxy_protocol\n실제 IP 복원"| B2
```

### HTTP 요청 흐름 (포트 80)

```mermaid
flowchart TD
    Client(["클라이언트"])

    subgraph Root["root-nginx (HTTP)"]
        HTTP["http 블록\n포트 80\nserver_name 기반 라우팅"]
    end

    subgraph Slave1["nginx-slave-1"]
        S1_80["포트 80 proxy_protocol\n301 → https://$host$request_uri"]
    end

    subgraph Slave2["nginx-slave-2"]
        S2_80["포트 80 proxy_protocol\n301 → https://$host$request_uri"]
    end

    Client -->|"HTTP :80"| HTTP
    HTTP -->|"*.slave1.localtest.local"| S1_80
    HTTP -->|"*.slave2.localtest.local"| S2_80
    S1_80 -->|"301 Redirect"| Client
    S2_80 -->|"301 Redirect"| Client
```

---

## 핵심 동작 설명

### 1. SNI 기반 스트림 라우팅 (root-nginx)

Root Nginx의 `stream` 블록은 TLS를 **직접 종료하지 않고** `ssl_preread`로 SNI(Server Name Indication)만 읽어 도메인별 Slave로 패킷을 그대로 전달합니다.

```nginx
map $ssl_preread_server_name $proxy_map {
    hostnames;
    .slave1.localtest.local   slave1_server;
    .slave2.localtest.local   slave2_server;
    default                   default_server;
}
```

### 2. Proxy Protocol 전파

Root Nginx는 Slave로 전달 시 `proxy_protocol on`을 활성화해 클라이언트 실제 IP를 헤더에 포함합니다.  
Slave Nginx는 `proxy_protocol` 모드로 수신하고, `real_ip_header proxy_protocol`로 실제 IP를 복원합니다.

```nginx
# Slave에서 실제 IP 복원
set_real_ip_from  192.168.0.0/16;
real_ip_header    proxy_protocol;
```

### 3. TLS 종료 (Slave Nginx)

각 Slave Nginx가 도메인별 인증서로 TLS를 종료합니다.

```
/etc/nginx/cert/demo.slave1.localtest.local/fullchain.pem
/etc/nginx/cert/demo.slave1.localtest.local/key.pem
```

백엔드(`backend-server-slave1:3000`)에는 HTTP로 전달하며, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto` 헤더를 통해 원본 정보를 전달합니다.

---

## 도메인 구성

| 도메인 패턴 | 라우팅 대상 |
|---|---|
| `*.slave1.localtest.local` (HTTPS) | nginx-slave-1:443 |
| `*.slave2.localtest.local` (HTTPS) | nginx-slave-2:443 |
| `*.slave1.localtest.local` (HTTP) | nginx-slave-1:80 → HTTPS 리다이렉트 |
| `*.slave2.localtest.local` (HTTP) | nginx-slave-2:80 → HTTPS 리다이렉트 |
| `demo.slave1.localtest.local` | backend-server-slave1:3000 |
| `demo.slave2.localtest.local` | backend-server-slave2:3000 |
