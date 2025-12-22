# Server Deployment | 服务端部署指南

This guide covers deploying NanoLink Server using Docker or standalone binaries.

本指南介绍使用 Docker 或独立二进制文件部署 NanoLink 服务端。

---

## Table of Contents | 目录

- [Docker Deployment | Docker 部署](#docker-deployment--docker-部署)
- [Docker Compose | Docker Compose](#docker-compose)
- [Standalone Deployment | 独立部署](#standalone-deployment--独立部署)
- [Configuration | 配置](#configuration--配置)
- [Reverse Proxy | 反向代理](#reverse-proxy--反向代理)

---

## Docker Deployment | Docker 部署

### Quick Start | 快速启动

```bash
docker run -d \
  --name nanolink-server \
  -p 8080:8080 \
  -p 9100:9100 \
  -p 9200:9200 \
  -e NANOLINK_ADMIN_USERNAME=admin \
  -e NANOLINK_ADMIN_PASSWORD=yourpassword \
  -e NANOLINK_JWT_SECRET=your-jwt-secret-key \
  ghcr.io/chenqi92/nanolink-server:latest
```

### Port Mappings | 端口映射

| Port | Purpose | 端口 | 用途 |
|------|---------|------|------|
| 8080 | HTTP API & Dashboard | 8080 | HTTP API 和 Dashboard |
| 9100 | WebSocket (Dashboard real-time) | 9100 | WebSocket（Dashboard 实时通信） |
| 9200 | gRPC (Agent connections) | 9200 | gRPC（Agent 连接） |

### Environment Variables | 环境变量

| Variable | Description | Default | 变量 | 说明 |
|----------|-------------|---------|------|------|
| `NANOLINK_ADMIN_USERNAME` | Admin username | admin | 管理员用户名 |
| `NANOLINK_ADMIN_PASSWORD` | Admin password | (required) | 管理员密码（必填） |
| `NANOLINK_JWT_SECRET` | JWT signing key | (required) | JWT 签名密钥（必填） |
| `NANOLINK_JWT_EXPIRE_HOUR` | JWT expiration hours | 24 | JWT 过期时间（小时） |
| `NANOLINK_DATABASE_TYPE` | Database type | sqlite | 数据库类型 |
| `NANOLINK_DATABASE_PATH` | SQLite path | /app/data/nanolink.db | SQLite 路径 |
| `NANOLINK_SERVER_MODE` | Server mode | release | 服务器模式 |
| `TZ` | Timezone | UTC | 时区 |

---

## Docker Compose

### Basic docker-compose.yml

```yaml
version: '3.8'

services:
  nanolink-server:
    image: ghcr.io/chenqi92/nanolink-server:latest
    container_name: nanolink-server
    restart: unless-stopped
    ports:
      - "8080:8080"   # HTTP API & Dashboard
      - "9100:9100"   # WebSocket
      - "9200:9200"   # gRPC
    volumes:
      - nanolink-data:/app/data
      - ./config.yaml:/app/config.yaml:ro
    environment:
      - TZ=Asia/Shanghai
      - NANOLINK_SERVER_MODE=release
      - NANOLINK_ADMIN_USERNAME=admin
      - NANOLINK_ADMIN_PASSWORD=changeme
      - NANOLINK_JWT_SECRET=your-secret-key
      - NANOLINK_DATABASE_TYPE=sqlite
      - NANOLINK_DATABASE_PATH=/app/data/nanolink.db
    healthcheck:
      test: ["CMD", "wget", "--spider", "http://localhost:8080/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  nanolink-data:
```

### Start Services | 启动服务

```bash
# Start | 启动
docker-compose up -d

# View logs | 查看日志
docker-compose logs -f

# Stop | 停止
docker-compose down

# Update | 更新
docker-compose pull
docker-compose up -d
```

---

## Standalone Deployment | 独立部署

### Download Binary | 下载二进制文件

Download from [Releases](https://github.com/chenqi92/NanoLink/releases):

从 [Releases](https://github.com/chenqi92/NanoLink/releases) 下载：

- `nanolink-server-linux-amd64`
- `nanolink-server-linux-arm64`
- `nanolink-server-darwin-amd64`
- `nanolink-server-darwin-arm64`
- `nanolink-server-windows-amd64.exe`

### Run Server | 运行服务

```bash
# Linux/macOS
chmod +x nanolink-server-linux-amd64
./nanolink-server-linux-amd64 -c config.yaml

# Windows
nanolink-server-windows-amd64.exe -c config.yaml
```

### Systemd Service (Linux)

```bash
# Create service file | 创建服务文件
sudo cat > /etc/systemd/system/nanolink-server.service << 'EOF'
[Unit]
Description=NanoLink Server
After=network.target

[Service]
Type=simple
User=nanolink
WorkingDirectory=/opt/nanolink
ExecStart=/opt/nanolink/nanolink-server -c /opt/nanolink/config.yaml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

# Enable and start | 启用并启动
sudo systemctl daemon-reload
sudo systemctl enable nanolink-server
sudo systemctl start nanolink-server
```

---

## Configuration | 配置

### config.yaml

```yaml
server:
  http_port: 8080
  ws_port: 9100
  grpc_port: 9200

auth:
  enabled: true
  # Agent tokens
  tokens:
    - token: "agent-admin-token"
      permission: 3
      description: "Admin agents"
    - token: "agent-readonly-token"
      permission: 0
      description: "Read-only agents"

storage:
  type: sqlite           # sqlite, postgres, mysql
  path: ./data/nanolink.db
  # For PostgreSQL:
  # type: postgres
  # host: localhost
  # port: 5432
  # database: nanolink
  # username: nanolink
  # password: secret

dashboard:
  enabled: true

logging:
  level: info
  format: json
```

---

## Reverse Proxy | 反向代理

### Nginx

```nginx
upstream nanolink_http {
    server 127.0.0.1:8080;
}

upstream nanolink_ws {
    server 127.0.0.1:9100;
}

server {
    listen 443 ssl http2;
    server_name monitor.example.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # HTTP API & Dashboard
    location / {
        proxy_pass http://nanolink_http;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    # WebSocket
    location /ws {
        proxy_pass http://nanolink_ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}

# gRPC (separate port)
server {
    listen 443 ssl http2;
    server_name grpc.monitor.example.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    location / {
        grpc_pass grpc://127.0.0.1:9200;
    }
}
```

### Caddy

```caddyfile
monitor.example.com {
    # HTTP API & Dashboard
    reverse_proxy localhost:8080
    
    # WebSocket
    @websocket {
        path /ws*
        header Connection *Upgrade*
        header Upgrade websocket
    }
    reverse_proxy @websocket localhost:9100
}

grpc.monitor.example.com {
    reverse_proxy h2c://localhost:9200
}
```

---

## Accessing Dashboard | 访问 Dashboard

After deployment, access the Dashboard:

部署完成后，访问 Dashboard：

```
http://your-server-ip:8080
```

Default login (first deployment):
- Username: `admin` (or your configured username)
- Password: your configured password

默认登录（首次部署）：
- 用户名：`admin`（或您配置的用户名）
- 密码：您配置的密码

---

**Next**: [Dashboard Configuration](Dashboard-Configuration) | **下一步**: [Dashboard 配置](Dashboard-Configuration)
