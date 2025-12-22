# Agent Installation | Agent 安装指南

This guide covers NanoLink Agent installation on Linux, macOS, and Windows.

本指南介绍如何在 Linux、macOS 和 Windows 上安装 NanoLink Agent。

---

## Table of Contents | 目录

- [One-Click Installation | 一键安装](#one-click-installation--一键安装)
- [Silent Installation | 静默安装](#silent-installation--静默安装)
- [Configuration | 配置文件](#configuration--配置文件)
- [Multi-Server Management | 多服务器管理](#multi-server-management--多服务器管理)
- [Service Management | 服务管理](#service-management--服务管理)
- [Uninstall | 卸载](#uninstall--卸载)

---

## One-Click Installation | 一键安装

### Linux/macOS

```bash
curl -fsSL https://raw.githubusercontent.com/chenqi92/NanoLink/main/agent/scripts/install.sh | sudo bash
```

The script will:
- Detect your OS and architecture
- Download the appropriate binary
- Prompt for server URL, token, and permission level
- Create configuration file
- Install and start the service

脚本将自动：
- 检测操作系统和架构
- 下载对应的二进制文件
- 提示输入服务器 URL、Token 和权限级别
- 创建配置文件
- 安装并启动服务

### Windows (PowerShell Admin)

```powershell
irm https://raw.githubusercontent.com/chenqi92/NanoLink/main/agent/scripts/install.ps1 | iex
```

> **Note**: Run PowerShell as Administrator  
> **注意**: 需要以管理员身份运行 PowerShell

---

## Silent Installation | 静默安装

For automated deployment without interactive prompts:

用于无交互的自动化部署：

### Linux/macOS

```bash
curl -fsSL https://raw.githubusercontent.com/chenqi92/NanoLink/main/agent/scripts/install.sh | sudo bash -s -- \
  --silent \
  --url "wss://monitor.example.com:9100" \
  --token "your_auth_token" \
  --permission 2
```

### Windows

```powershell
$env:NANOLINK_URL = "wss://monitor.example.com:9100"
$env:NANOLINK_TOKEN = "your_auth_token"
$env:NANOLINK_PERMISSION = "2"
irm https://raw.githubusercontent.com/chenqi92/NanoLink/main/agent/scripts/install.ps1 | iex
```

### Available Parameters | 可用参数

| Parameter | Description | 参数 | 说明 |
|-----------|-------------|------|------|
| `--silent` | No prompts | `--silent` | 无交互模式 |
| `--url` | Server WebSocket URL | `--url` | 服务器 WebSocket URL |
| `--token` | Auth token | `--token` | 认证令牌 |
| `--permission` | Permission level (0-3) | `--permission` | 权限级别 (0-3) |
| `--hostname` | Override hostname | `--hostname` | 自定义主机名 |
| `--no-tls-verify` | Skip TLS verification | `--no-tls-verify` | 跳过 TLS 验证 |
| `--shell-enabled` | Enable shell commands | `--shell-enabled` | 启用 Shell 命令 |
| `--shell-token` | Shell super token | `--shell-token` | Shell 超级令牌 |

---

## Configuration | 配置文件

Configuration file location: `/etc/nanolink/nanolink.yaml` (Linux/macOS) or `%ProgramData%\NanoLink\nanolink.yaml` (Windows)

配置文件位置：`/etc/nanolink/nanolink.yaml` (Linux/macOS) 或 `%ProgramData%\NanoLink\nanolink.yaml` (Windows)

### Example Configuration | 配置示例

```yaml
# Agent settings | Agent 设置
agent:
  hostname: ""              # Leave empty for auto-detection | 留空自动检测
  heartbeat_interval: 30    # Seconds | 秒
  reconnect_delay: 5
  max_reconnect_delay: 300

# Server connections | 服务器连接
servers:
  - host: monitor.example.com
    port: 39100             # gRPC port | gRPC 端口
    token: "your-auth-token"
    permission: 2           # 0-3, see Permission Levels | 参见权限级别
    tls_enabled: false      # Enable TLS | 启用 TLS
    tls_verify: true        # Verify TLS certificates | 验证 TLS 证书

# Metrics collection | 指标采集
collector:
  realtime_interval_ms: 5000    # CPU/Memory/IO interval | CPU/内存/IO 间隔
  disk_usage_interval_ms: 30000 # Disk usage interval | 磁盘使用间隔
  enable_disk_io: true
  enable_network: true
  enable_per_core_cpu: true

# Ring buffer for offline caching | 离线缓存环形缓冲区
buffer:
  capacity: 720   # At 5s interval = 1 hour | 5秒间隔=1小时数据

# Shell commands (DANGEROUS) | Shell 命令（危险）
shell:
  enabled: false
  # super_token: "your_super_token"
  timeout_seconds: 30
  blacklist:
    - "rm -rf"
    - "mkfs"
    - "> /dev"

# Logging | 日志
logging:
  level: info               # debug, info, warn, error
  audit_enabled: true
  audit_file: /var/log/nanolink-audit.log

# Management API | 管理 API
management:
  enabled: true
  port: 9101
```

### Permission Levels | 权限级别

| Level | Name | Allowed Operations | 级别 | 允许的操作 |
|-------|------|-------------------|------|-----------|
| 0 | READ_ONLY | Read metrics, view processes | 0 | 读取指标、查看进程 |
| 1 | BASIC_WRITE | Download logs, clear temp files | 1 | 下载日志、清理临时文件 |
| 2 | SERVICE_CONTROL | Restart services, Docker, kill processes | 2 | 重启服务、Docker、杀进程 |
| 3 | SYSTEM_ADMIN | System reboot, shell commands | 3 | 系统重启、Shell 命令 |

---

## Multi-Server Management | 多服务器管理

Agent can connect to multiple servers simultaneously.

Agent 支持同时连接多个服务器。

### Add Server | 添加服务器

```bash
# Using install script | 使用安装脚本
sudo ./install.sh --add-server --host "second.example.com" --port 39100 --token "token2"

# Using Agent CLI | 使用 Agent CLI
nanolink-agent server add --host "second.example.com" --port 39100 --token "token2" --permission 1

# Using Management API (hot-reload) | 使用管理 API（热加载）
curl -X POST http://localhost:9101/api/servers \
  -H "Content-Type: application/json" \
  -d '{"host":"second.example.com","port":39100,"token":"token2","permission":1}'
```

### Remove Server | 移除服务器

```bash
# Using Agent CLI
nanolink-agent server remove --host "old.example.com" --port 39100

# Using Management API
curl -X DELETE "http://localhost:9101/api/servers?host=old.example.com&port=39100"
```

### List Servers | 列出服务器

```bash
nanolink-agent server list
```

---

## Service Management | 服务管理

### Linux (systemd)

```bash
sudo systemctl start nanolink-agent    # Start | 启动
sudo systemctl stop nanolink-agent     # Stop | 停止
sudo systemctl restart nanolink-agent  # Restart | 重启
sudo systemctl status nanolink-agent   # Status | 状态
sudo journalctl -u nanolink-agent -f   # Logs | 日志
```

### macOS (launchd)

```bash
sudo launchctl start com.nanolink.agent
sudo launchctl stop com.nanolink.agent
tail -f /var/log/nanolink/agent.log
```

### Windows (Services)

```powershell
Start-Service NanoLinkAgent
Stop-Service NanoLinkAgent
Restart-Service NanoLinkAgent
Get-Service NanoLinkAgent
```

Or use Services Manager (services.msc)

或使用服务管理器 (services.msc)

---

## Uninstall | 卸载

### Linux/macOS

```bash
curl -fsSL https://raw.githubusercontent.com/chenqi92/NanoLink/main/agent/scripts/uninstall.sh | sudo bash
```

### Windows (PowerShell Admin)

```powershell
irm https://raw.githubusercontent.com/chenqi92/NanoLink/main/agent/scripts/uninstall.ps1 | iex
```

---

## Troubleshooting | 故障排除

### Agent can't connect | Agent 无法连接

1. Check if server is running | 检查服务器是否运行
2. Verify firewall allows port 39100/9100 | 验证防火墙允许端口 39100/9100
3. Check agent logs | 检查 Agent 日志
4. Verify token is correct | 验证 Token 正确

### High CPU usage | CPU 使用率过高

1. Increase collection intervals | 增加采集间隔
2. Disable unnecessary collectors | 禁用不需要的采集器

```yaml
collector:
  realtime_interval_ms: 10000  # Increase to 10s
  enable_per_core_cpu: false   # Disable per-core stats
```

---

**Next**: [SDK Usage](SDK-Usage) | **下一步**: [SDK 使用](SDK-Usage)
