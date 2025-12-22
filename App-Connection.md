# App Connection | App 接入指南

This guide covers downloading and connecting NanoLink desktop applications to the server.

本指南介绍下载 NanoLink 桌面应用并连接到服务端。

---

## Table of Contents | 目录

- [Download | 下载](#download--下载)
- [Installation | 安装](#installation--安装)
- [First Time Setup | 首次设置](#first-time-setup--首次设置)
- [Connecting to Server | 连接服务器](#connecting-to-server--连接服务器)
- [Configuration | 配置](#configuration--配置)
- [Features | 功能](#features--功能)

---

## Download | 下载

### Download Links | 下载链接

Download from [GitHub Releases](https://github.com/chenqi92/NanoLink/releases):

从 [GitHub Releases](https://github.com/chenqi92/NanoLink/releases) 下载：

| Platform | File | 平台 | 文件 |
|----------|------|------|------|
| Windows x64 | `NanoLink_x.x.x_x64_en-US.msi` | Windows x64 | MSI 安装包 |
| macOS Intel | `NanoLink_x.x.x_x64.dmg` | macOS Intel | DMG 镜像 |
| macOS Apple Silicon | `NanoLink_x.x.x_aarch64.dmg` | macOS Apple Silicon | DMG 镜像 |

---

## Installation | 安装

### Windows

1. Download the `.msi` file | 下载 `.msi` 文件
2. Double-click to run installer | 双击运行安装程序
3. Follow the installation wizard | 按照向导完成安装
4. Launch from Start Menu | 从开始菜单启动

### macOS

1. Download the `.dmg` file | 下载 `.dmg` 文件
2. Open the DMG | 打开 DMG 文件
3. Drag NanoLink to Applications | 拖动 NanoLink 到应用程序
4. Right-click and select "Open" (first time) | 首次运行右键选择"打开"

> **Note**: On first launch, macOS may require you to allow the app in System Preferences > Security & Privacy.

> **注意**: 首次启动时，macOS 可能需要在系统偏好设置 > 安全性与隐私中允许应用。

---

## First Time Setup | 首次设置

### Initial Configuration | 初始配置

1. Launch NanoLink desktop app | 启动 NanoLink 桌面应用
2. Click "Add Server" or "Settings" | 点击"添加服务器"或"设置"
3. Enter server information | 输入服务器信息

### Server Connection Form | 服务器连接表单

| Field | Description | 字段 | 说明 |
|-------|-------------|------|------|
| Server URL | Server address (e.g., `monitor.example.com`) | 服务器 URL | 服务器地址 |
| Port | WebSocket port (default: 9100) | 端口 | WebSocket 端口 |
| HTTPS | Enable secure connection | HTTPS | 启用安全连接 |
| Username | Login username | 用户名 | 登录用户名 |
| Password | Login password | 密码 | 登录密码 |

---

## Connecting to Server | 连接服务器

### Connection Methods | 连接方式

**Direct Connection | 直接连接:**
```
Server: monitor.example.com
Port: 9100
Use HTTPS: ✓ (recommended for production)
```

**Local Development | 本地开发:**
```
Server: localhost
Port: 9100
Use HTTPS: ✗
```

### Connection Status | 连接状态

| Status | Meaning | 状态 | 含义 |
|--------|---------|------|------|
| 🟢 Connected | Successfully connected | 已连接 | 连接成功 |
| 🟡 Connecting | Attempting to connect | 连接中 | 正在连接 |
| 🔴 Disconnected | Not connected | 断开 | 未连接 |
| ⚠️ Error | Connection error | 错误 | 连接错误 |

### Troubleshooting Connection | 连接故障排除

1. **Check server is running** | 检查服务器是否运行
2. **Verify port is accessible** | 验证端口可访问
3. **Check credentials** | 检查凭据
4. **Try HTTP if HTTPS fails** | HTTPS 失败尝试 HTTP
5. **Check firewall rules** | 检查防火墙规则

---

## Configuration | 配置

### Configuration File Location | 配置文件位置

| OS | Path | 操作系统 | 路径 |
|----|------|---------|------|
| Windows | `%APPDATA%\NanoLink\config.json` | Windows | `%APPDATA%\NanoLink\config.json` |
| macOS | `~/Library/Application Support/NanoLink/config.json` | macOS | `~/Library/Application Support/NanoLink/config.json` |

### Example Configuration | 配置示例

```json
{
  "servers": [
    {
      "name": "Production",
      "host": "monitor.example.com",
      "port": 9100,
      "https": true,
      "username": "admin"
    },
    {
      "name": "Development",
      "host": "localhost",
      "port": 9100,
      "https": false,
      "username": "dev"
    }
  ],
  "theme": "dark",
  "refreshInterval": 5000,
  "notifications": {
    "enabled": true,
    "cpuThreshold": 80,
    "memoryThreshold": 90,
    "diskThreshold": 90
  }
}
```

---

## Features | 功能

### Dashboard View | 仪表板视图

- Real-time metrics for all connected agents | 所有 Agent 的实时指标
- CPU, Memory, Disk, Network graphs | CPU、内存、磁盘、网络图表
- Agent status overview | Agent 状态概览

### Agent Details | Agent 详情

- Detailed metrics per agent | 每个 Agent 的详细指标
- Historical data charts | 历史数据图表
- Process list | 进程列表

### Multi-Server Support | 多服务器支持

- Add multiple server connections | 添加多个服务器连接
- Quick switch between servers | 快速切换服务器
- Server status at a glance | 服务器状态概览

### Desktop Notifications | 桌面通知

Configure alerts for:

配置告警：

- Agent goes offline | Agent 离线
- High CPU usage | CPU 使用率过高
- High memory usage | 内存使用率过高
- Low disk space | 磁盘空间不足

### Keyboard Shortcuts | 快捷键

| Shortcut | Action | 快捷键 | 操作 |
|----------|--------|--------|------|
| `Ctrl/Cmd + R` | Refresh | 刷新 |
| `Ctrl/Cmd + ,` | Settings | 设置 |
| `Ctrl/Cmd + Q` | Quit | 退出 |
| `Ctrl/Cmd + 1-9` | Switch server | 切换服务器 |

---

## Building from Source | 从源码构建

### Requirements | 要求

- Node.js 18+
- Rust 1.70+
- Tauri CLI

### Build Steps | 构建步骤

```bash
# Clone repository | 克隆仓库
git clone https://github.com/chenqi92/NanoLink.git
cd NanoLink/apps/desktop

# Install dependencies | 安装依赖
npm install

# Development mode | 开发模式
npm run tauri dev

# Build for production | 生产构建
npm run tauri build
```

Build output location: `src-tauri/target/release/bundle/`

构建输出位置：`src-tauri/target/release/bundle/`

---

**Next**: [Demo Guide](Demo-Guide) | **下一步**: [Demo 指南](Demo-Guide)
