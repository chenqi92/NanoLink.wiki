# SDK Usage | SDK 使用指南

NanoLink provides SDKs for Java, Go, and Python to embed monitoring capabilities into your existing services.

NanoLink 提供 Java、Go 和 Python SDK，用于将监控能力集成到现有服务中。

---

## Table of Contents | 目录

- [Java SDK](#java-sdk)
- [Go SDK](#go-sdk)
- [Python SDK](#python-sdk)
- [Common Features | 通用功能](#common-features--通用功能)

---

## Java SDK

### Installation | 安装

**Maven:**
```xml
<dependency>
    <groupId>com.kkape</groupId>
    <artifactId>nanolink-sdk</artifactId>
    <version>0.2.3</version>
</dependency>
```

**Gradle:**
```groovy
implementation 'com.kkape:nanolink-sdk:0.2.3'
```

### Basic Usage | 基本用法

```java
import com.kkape.nanolink.NanoLinkServer;

public class MonitoringApp {
    public static void main(String[] args) {
        NanoLinkServer server = NanoLinkServer.builder()
            .wsPort(9100)        // Dashboard WebSocket port
            .grpcPort(39100)     // Agent gRPC port
            .onAgentConnect(agent -> {
                System.out.println("Agent connected: " + agent.getHostname());
            })
            .onAgentDisconnect(agent -> {
                System.out.println("Agent disconnected: " + agent.getHostname());
            })
            .onMetrics(metrics -> {
                System.out.printf("CPU: %.1f%% | Memory: %.1f%%%n",
                    metrics.getCpu().getUsagePercent(),
                    metrics.getMemory().getUsedPercent());
            })
            .build();
        
        server.start();
    }
}
```

### Spring Boot Integration | Spring Boot 集成

```java
@Configuration
public class NanoLinkConfig {
    
    @Value("${nanolink.server.port:9100}")
    private int port;
    
    @Value("${nanolink.server.token:}")
    private String token;
    
    @Bean
    public NanoLinkServer nanoLinkServer(MetricsService metricsService) {
        return NanoLinkServer.builder()
            .wsPort(port)
            .grpcPort(39100)
            .token(token)
            .onAgentConnect(metricsService::registerAgent)
            .onMetrics(metricsService::processMetrics)
            .build();
    }
    
    @Bean
    public CommandLineRunner startServer(NanoLinkServer server) {
        return args -> server.start();
    }
}
```

**application.yml:**
```yaml
nanolink:
  server:
    port: 9100
    token: "your-secret-token"
    dashboard:
      enabled: true
```

### Sending Commands | 发送命令

```java
// Restart a service | 重启服务
server.sendCommand(agentId, Command.restartService("nginx"));

// Kill a process | 杀死进程
server.sendCommand(agentId, Command.killProcess(1234));

// Restart Docker container | 重启 Docker 容器
server.sendCommand(agentId, Command.restartDocker("my-container"));

// Execute shell command (requires permission 3) | 执行 Shell 命令（需要权限 3）
server.sendCommand(agentId, Command.shell("df -h"), superToken);
```

---

## Go SDK

### Installation | 安装

```bash
go get github.com/chenqi92/NanoLink/sdk/go/nanolink
```

### Basic Usage | 基本用法

```go
package main

import (
    "log"
    "github.com/chenqi92/NanoLink/sdk/go/nanolink"
)

func main() {
    server := nanolink.NewServer(nanolink.Config{
        WsPort:   9100,    // Dashboard WebSocket port
        GrpcPort: 39100,   // Agent gRPC port
        Token:    "your-token",
    })
    
    server.OnAgentConnect(func(agent *nanolink.AgentConnection) {
        log.Printf("Agent connected: %s (%s)", agent.Hostname, agent.OS)
    })
    
    server.OnAgentDisconnect(func(agent *nanolink.AgentConnection) {
        log.Printf("Agent disconnected: %s", agent.Hostname)
    })
    
    server.OnMetrics(func(m *nanolink.Metrics) {
        log.Printf("CPU: %.1f%% | Memory: %.1f%%",
            m.CPU.UsagePercent, m.Memory.UsedPercent)
    })
    
    if err := server.Start(); err != nil {
        log.Fatal(err)
    }
}
```

### Gin Framework Integration | Gin 框架集成

```go
package main

import (
    "github.com/gin-gonic/gin"
    "github.com/chenqi92/NanoLink/sdk/go/nanolink"
)

var nlServer *nanolink.Server

func main() {
    // Start NanoLink server
    nlServer = nanolink.NewServer(nanolink.Config{
        WsPort:   9100,
        GrpcPort: 39100,
    })
    go nlServer.Start()
    
    // Gin routes
    r := gin.Default()
    r.GET("/api/agents", getAgents)
    r.GET("/api/metrics", getMetrics)
    r.Run(":8080")
}

func getAgents(c *gin.Context) {
    agents := nlServer.GetConnectedAgents()
    c.JSON(200, agents)
}

func getMetrics(c *gin.Context) {
    metrics := nlServer.GetAllMetrics()
    c.JSON(200, metrics)
}
```

---

## Python SDK

### Installation | 安装

```bash
pip install nanolink-sdk
```

### Basic Usage | 基本用法

```python
import asyncio
from nanolink import NanoLinkServer, ServerConfig

async def main():
    config = ServerConfig(
        ws_port=9100,      # Dashboard WebSocket port
        grpc_port=39100,   # Agent gRPC port
        token="your-token"
    )
    server = NanoLinkServer(config)
    
    @server.on_agent_connect
    async def on_connect(agent):
        print(f"Agent connected: {agent.hostname} ({agent.os})")
    
    @server.on_agent_disconnect
    async def on_disconnect(agent):
        print(f"Agent disconnected: {agent.hostname}")
    
    @server.on_metrics
    async def on_metrics(metrics):
        print(f"CPU: {metrics.cpu.usage_percent:.1f}%")
        print(f"Memory: {metrics.memory.used_percent:.1f}%")
    
    await server.run_forever()

asyncio.run(main())
```

### FastAPI Integration | FastAPI 集成

```python
from fastapi import FastAPI
from contextlib import asynccontextmanager
from nanolink import NanoLinkServer, ServerConfig

nl_server = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global nl_server
    config = ServerConfig(ws_port=9100, grpc_port=39100)
    nl_server = NanoLinkServer(config)
    
    # Start NanoLink in background
    import asyncio
    asyncio.create_task(nl_server.run_forever())
    yield
    # Cleanup
    await nl_server.stop()

app = FastAPI(lifespan=lifespan)

@app.get("/api/agents")
async def get_agents():
    return nl_server.get_connected_agents()

@app.get("/api/metrics")
async def get_metrics():
    return nl_server.get_all_metrics()
```

---

## Common Features | 通用功能

### Metrics Structure | 指标结构

All SDKs provide the same metrics structure:

所有 SDK 提供相同的指标结构：

| Field | Description | 字段 | 说明 |
|-------|-------------|------|------|
| `cpu.usage_percent` | Total CPU usage | `cpu.usage_percent` | CPU 总使用率 |
| `cpu.cores[]` | Per-core usage | `cpu.cores[]` | 每核使用率 |
| `memory.total` | Total memory | `memory.total` | 总内存 |
| `memory.used` | Used memory | `memory.used` | 已用内存 |
| `memory.used_percent` | Memory usage % | `memory.used_percent` | 内存使用率 |
| `disk[].mount_point` | Mount point | `disk[].mount_point` | 挂载点 |
| `disk[].used_percent` | Disk usage % | `disk[].used_percent` | 磁盘使用率 |
| `network[].rx_rate` | Receive rate | `network[].rx_rate` | 接收速率 |
| `network[].tx_rate` | Transmit rate | `network[].tx_rate` | 发送速率 |
| `gpu[].usage_percent` | GPU usage | `gpu[].usage_percent` | GPU 使用率 |
| `gpu[].memory_used` | VRAM used | `gpu[].memory_used` | 显存使用 |

### Token Authentication | Token 认证

Configure token in both server and agent:

在服务端和 Agent 同时配置 Token：

**Server:**
```java
// Java
NanoLinkServer.builder().token("secret-token").build()
```

**Agent:**
```yaml
servers:
  - host: server.example.com
    token: "secret-token"
```

### Dashboard Integration | Dashboard 集成

SDKs can serve the built-in Dashboard:

SDK 可以提供内置 Dashboard：

```java
// Java - use built-in dashboard
NanoLinkServer.builder()
    .staticFilesPath("/path/to/dashboard/dist")
    .build();
```

```go
// Go - use built-in dashboard
server := nanolink.NewServer(nanolink.Config{
    StaticFilesPath: "/path/to/dashboard/dist",
})
```

---

**Next**: [Server Deployment](Server-Deployment) | **下一步**: [服务端部署](Server-Deployment)
