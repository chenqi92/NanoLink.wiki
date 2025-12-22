# Dashboard Configuration | Dashboard 配置

This guide covers NanoLink Dashboard usage and configuration.

本指南介绍 NanoLink Dashboard 的使用和配置。

---

## Table of Contents | 目录

- [Accessing Dashboard | 访问 Dashboard](#accessing-dashboard--访问-dashboard)
- [Dashboard Features | Dashboard 功能](#dashboard-features--dashboard-功能)
- [Understanding Metrics | 理解指标](#understanding-metrics--理解指标)
- [Real-time Monitoring | 实时监控](#real-time-monitoring--实时监控)
- [Customization | 自定义](#customization--自定义)

---

## Accessing Dashboard | 访问 Dashboard

### URL Structure | URL 结构

| Deployment | URL | 部署方式 | URL |
|------------|-----|---------|-----|
| Docker | `http://server-ip:8080` | Docker | `http://server-ip:8080` |
| SDK (Java/Go/Python) | `http://server-ip:9100` | SDK | `http://server-ip:9100` |
| Desktop App | Built-in | 桌面应用 | 内置 |

### First Login | 首次登录

1. Open the Dashboard URL in browser | 在浏览器打开 Dashboard URL
2. Login with admin credentials | 使用管理员凭据登录
3. You'll see a list of connected agents | 将看到已连接的 Agent 列表

---

## Dashboard Features | Dashboard 功能

### Overview Page | 概览页面

The main dashboard shows:

主面板显示：

- **Connected Agents**: Number of online agents | 在线 Agent 数量
- **Total CPU Usage**: Aggregate CPU across all agents | 所有 Agent 的 CPU 总使用率
- **Total Memory**: Aggregate memory usage | 内存总使用量
- **Alerts**: Active warnings and alerts | 活动警告和告警

### Agent List | Agent 列表

Each agent card displays:

每个 Agent 卡片显示：

| Info | Description | 信息 | 说明 |
|------|-------------|------|------|
| Hostname | Server hostname | 主机名 | 服务器主机名 |
| OS | Operating system | 操作系统 | 操作系统类型 |
| Status | Online/Offline | 状态 | 在线/离线 |
| CPU | Current CPU usage | CPU | 当前 CPU 使用率 |
| Memory | Current memory usage | 内存 | 当前内存使用率 |
| Uptime | System uptime | 运行时间 | 系统运行时间 |

### Agent Detail Page | Agent 详情页面

Click an agent to view detailed metrics:

点击 Agent 查看详细指标：

- **CPU**: Usage graphs, per-core stats, frequency, temperature
- **Memory**: Usage, swap, cached memory
- **Disk**: Mount points, usage, read/write rates
- **Network**: Interface list, RX/TX rates
- **GPU**: Utilization, VRAM, temperature (if available)
- **Processes**: Top processes by CPU/memory

---

## Understanding Metrics | 理解指标

### CPU Metrics | CPU 指标

| Metric | Description | 指标 | 说明 |
|--------|-------------|------|------|
| Usage % | Total CPU utilization | 使用率 | CPU 总使用率 |
| Load Average | 1/5/15 minute load | 负载平均 | 1/5/15 分钟负载 |
| Cores | Per-core utilization | 每核使用 | 每个核心使用率 |
| Frequency | Current/Max frequency (GHz) | 频率 | 当前/最大频率 |
| Temperature | CPU temperature (if available) | 温度 | CPU 温度 |

### Memory Metrics | 内存指标

| Metric | Description | 指标 | 说明 |
|--------|-------------|------|------|
| Total | Total physical memory | 总量 | 物理内存总量 |
| Used | Currently used memory | 已用 | 当前使用内存 |
| Available | Available for applications | 可用 | 可供应用使用 |
| Cached | Filesystem cache | 缓存 | 文件系统缓存 |
| Swap | Swap usage | 交换 | 交换空间使用 |

### Disk Metrics | 磁盘指标

| Metric | Description | 指标 | 说明 |
|--------|-------------|------|------|
| Mount Point | Filesystem mount path | 挂载点 | 文件系统挂载路径 |
| Total | Disk capacity | 总容量 | 磁盘总容量 |
| Used | Used space | 已用 | 已使用空间 |
| Read Rate | Bytes/sec read | 读取速率 | 字节/秒读取 |
| Write Rate | Bytes/sec write | 写入速率 | 字节/秒写入 |
| Type | SSD/HDD/NVMe | 类型 | SSD/HDD/NVMe |

### Network Metrics | 网络指标

| Metric | Description | 指标 | 说明 |
|--------|-------------|------|------|
| Interface | Network interface name | 接口 | 网络接口名称 |
| Type | ethernet/wifi/loopback | 类型 | 以太网/WiFi/回环 |
| RX Rate | Receive bytes/sec | 接收速率 | 接收字节/秒 |
| TX Rate | Transmit bytes/sec | 发送速率 | 发送字节/秒 |
| IP Address | IPv4/IPv6 addresses | IP 地址 | IPv4/IPv6 地址 |

### GPU Metrics | GPU 指标

| Metric | Description | 指标 | 说明 |
|--------|-------------|------|------|
| Utilization | GPU core usage % | 使用率 | GPU 核心使用率 |
| Memory Used | VRAM usage | 显存使用 | 显存使用量 |
| Temperature | GPU temperature | 温度 | GPU 温度 |
| Power | Current power draw | 功耗 | 当前功耗 |
| Fan Speed | Fan RPM percentage | 风扇转速 | 风扇转速百分比 |

---

## Real-time Monitoring | 实时监控

### WebSocket Connection | WebSocket 连接

Dashboard uses WebSocket for real-time updates:

Dashboard 使用 WebSocket 进行实时更新：

- Automatic reconnection on disconnect | 断开后自动重连
- Data updates every 1-5 seconds | 每 1-5 秒更新数据
- Connection status indicator | 连接状态指示器

### Alerts & Notifications | 告警和通知

Configure alerts for:

可配置告警：

- High CPU usage (>80%) | CPU 使用率过高
- High memory usage (>90%) | 内存使用率过高
- Disk space low (<10%) | 磁盘空间不足
- Agent offline | Agent 离线

---

## Customization | 自定义

### Building Dashboard | 构建 Dashboard

To customize the Dashboard:

自定义 Dashboard：

```bash
cd dashboard
npm install
npm run dev      # Development | 开发模式
npm run build    # Production build | 生产构建
```

### Custom Themes | 自定义主题

Edit `src/styles/` for theme customization.

编辑 `src/styles/` 自定义主题。

### Embedding Dashboard | 嵌入 Dashboard

Use SDK's static files feature:

使用 SDK 的静态文件功能：

```java
// Java
NanoLinkServer.builder()
    .staticFilesPath("/path/to/custom/dashboard")
    .build();
```

```go
// Go
server := nanolink.NewServer(nanolink.Config{
    StaticFilesPath: "/path/to/custom/dashboard",
})
```

---

**Next**: [App Connection](App-Connection) | **下一步**: [App 接入](App-Connection)
