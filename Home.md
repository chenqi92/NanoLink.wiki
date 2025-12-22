# NanoLink Wiki

[![Test](https://github.com/chenqi92/NanoLink/actions/workflows/test.yml/badge.svg)](https://github.com/chenqi92/NanoLink/actions/workflows/test.yml)
[![Release](https://github.com/chenqi92/NanoLink/actions/workflows/release.yml/badge.svg)](https://github.com/chenqi92/NanoLink/actions/workflows/release.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**NanoLink** is a lightweight, cross-platform server monitoring system.

**NanoLink** 是一个轻量级、跨平台的服务器监控系统。

---

## Quick Navigation | 快速导航

| Page | Description | 页面 | 说明 |
|------|-------------|------|------|
| [Agent Installation](Agent-Installation) | Agent deployment guide | Agent 安装 | Agent 部署指南 |
| [SDK Usage](SDK-Usage) | Java/Go/Python SDK integration | SDK 使用 | Java/Go/Python SDK 集成 |
| [Server Deployment](Server-Deployment) | Server setup & Docker | 服务端部署 | Server 搭建与 Docker |
| [Dashboard Configuration](Dashboard-Configuration) | Dashboard usage | Dashboard 配置 | Dashboard 使用说明 |
| [App Connection](App-Connection) | Desktop app setup | App 接入 | 桌面应用连接 |
| [Demo Guide](Demo-Guide) | Demo projects usage | Demo 指南 | 示例项目使用 |

---

## Architecture | 系统架构

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Target Server                                   │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                         NanoLink Agent (Rust)                          │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │  │
│  │  │   CPU   │ │  Memory │ │  Disk   │ │ Network │ │   GPU   │          │  │
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘          │  │
│  │       └───────────┴───────────┴───────────┴───────────┘               │  │
│  │                               │                                        │  │
│  │                    ┌──────────▼──────────┐                             │  │
│  │                    │     Ring Buffer     │  ← 10min offline cache      │  │
│  │                    └──────────┬──────────┘                             │  │
│  └───────────────────────────────┼───────────────────────────────────────┘  │
└──────────────────────────────────┼──────────────────────────────────────────┘
                                   │
                        gRPC (Port 39100) / WebSocket (Port 9100)
                                   │
                        ┌──────────▼──────────┐
                        │   NanoLink Server   │
                        │  (SDK / Apps)       │
                        └──────────┬──────────┘
                                   │
                        ┌──────────▼──────────┐
                        │     Dashboard       │
                        │  (Port 8080)        │
                        └─────────────────────┘
```

---

## Core Components | 核心组件

| Component | Description | Tech Stack |
|-----------|-------------|------------|
| [Agent](https://github.com/chenqi92/NanoLink/tree/main/agent) | Monitoring agent | Rust |
| [SDK](https://github.com/chenqi92/NanoLink/tree/main/sdk) | Client libraries | Java / Go / Python |
| [Dashboard](https://github.com/chenqi92/NanoLink/tree/main/dashboard) | Web visualization | Vue 3 + TailwindCSS |
| [Apps](https://github.com/chenqi92/NanoLink/tree/main/apps) | Standalone applications | Go + Tauri |

| 组件 | 说明 | 技术栈 |
|------|------|--------|
| Agent | 监控代理 | Rust |
| SDK | 客户端库 | Java / Go / Python |
| Dashboard | Web 可视化面板 | Vue 3 + TailwindCSS |
| Apps | 独立应用 | Go + Tauri |

---

## Communication Ports | 通信端口

| Port | Protocol | Purpose | 端口 | 用途 |
|------|----------|---------|------|------|
| 8080 | HTTP | REST API & Dashboard | 8080 | REST API 和 Dashboard |
| 9100 | WebSocket | Dashboard real-time | 9100 | Dashboard 实时通信 |
| 39100 | gRPC | Agent connection | 39100 | Agent 连接 |

---

## Quick Start | 快速开始

### 1. Deploy Server | 部署服务端

```bash
docker run -d -p 8080:8080 -p 9100:9100 -p 9200:9200 \
  -e NANOLINK_ADMIN_USERNAME=admin \
  -e NANOLINK_ADMIN_PASSWORD=yourpassword \
  ghcr.io/chenqi92/nanolink-server:latest
```

### 2. Install Agent | 安装 Agent

**Linux/macOS:**
```bash
curl -fsSL https://raw.githubusercontent.com/chenqi92/NanoLink/main/agent/scripts/install.sh | sudo bash
```

**Windows (PowerShell Admin):**
```powershell
irm https://raw.githubusercontent.com/chenqi92/NanoLink/main/agent/scripts/install.ps1 | iex
```

### 3. Access Dashboard | 访问 Dashboard

Open browser: `http://your-server-ip:8080`

打开浏览器: `http://your-server-ip:8080`

---

## License | 许可证

MIT License - See [LICENSE](https://github.com/chenqi92/NanoLink/blob/main/LICENSE)
