# Demo Guide | Demo 使用指南

This guide covers using NanoLink demo projects to quickly set up a monitoring server.

本指南介绍如何使用 NanoLink 示例项目快速搭建监控服务。

---

## Table of Contents | 目录

- [Available Demos | 可用示例](#available-demos--可用示例)
- [Spring Boot Demo](#spring-boot-demo)
- [Go Gin Demo](#go-gin-demo)
- [Python FastAPI Demo](#python-fastapi-demo)
- [API Reference | API 参考](#api-reference--api-参考)
- [Connecting Agents | 连接 Agent](#connecting-agents--连接-agent)

---

## Available Demos | 可用示例

| Demo | Language | Framework | 示例 | 语言 | 框架 |
|------|----------|-----------|------|------|------|
| [spring-boot](https://github.com/chenqi92/NanoLink/tree/main/demo/spring-boot) | Java | Spring Boot 3.x | spring-boot | Java | Spring Boot 3.x |
| [go-gin](https://github.com/chenqi92/NanoLink/tree/main/demo/go-gin) | Go | Gin | go-gin | Go | Gin |
| [python-fastapi](https://github.com/chenqi92/NanoLink/tree/main/demo/python-fastapi) | Python | FastAPI | python-fastapi | Python | FastAPI |

All demos provide:
- REST API for querying agents and metrics | 查询 Agent 和指标的 REST API
- Built-in NanoLink Dashboard | 内置 NanoLink Dashboard
- Command execution on remote agents | 远程 Agent 命令执行

---

## Spring Boot Demo

### Prerequisites | 前提条件

- Java 17+
- Maven 3.8+

### Quick Start | 快速开始

```bash
# 1. Build SDK first | 首先构建 SDK
cd sdk/java
mvn clean install

# 2. Run demo | 运行示例
cd ../../demo/spring-boot
mvn spring-boot:run
```

### Access Points | 访问地址

| Service | URL | 服务 | URL |
|---------|-----|------|-----|
| REST API | http://localhost:8080 | REST API | http://localhost:8080 |
| Dashboard | http://localhost:9100 | Dashboard | http://localhost:9100 |
| Actuator | http://localhost:8080/actuator | Actuator | http://localhost:8080/actuator |

### Configuration | 配置

Edit `src/main/resources/application.yml`:

编辑 `src/main/resources/application.yml`：

```yaml
nanolink:
  server:
    port: 9100           # Agent connection port
    grpc-port: 39100     # gRPC port
    dashboard:
      enabled: true      # Enable built-in dashboard
    token: "your-token"  # Auth token (empty = accept all)

# Spring configuration
server:
  port: 8080
```

### Project Structure | 项目结构

```
spring-boot/
├── src/main/java/io/nanolink/demo/
│   ├── NanoLinkDemoApplication.java    # Main entry
│   ├── config/
│   │   └── NanoLinkConfig.java         # Server config
│   ├── controller/
│   │   ├── MetricsController.java      # Metrics API
│   │   └── CommandController.java      # Command API
│   └── service/
│       └── MetricsService.java         # Metrics service
└── src/main/resources/
    └── application.yml
```

---

## Go Gin Demo

### Prerequisites | 前提条件

- Go 1.21+

### Quick Start | 快速开始

```bash
cd demo/go-gin
go mod download
go run main.go
```

### Access Points | 访问地址

| Service | URL |
|---------|-----|
| REST API | http://localhost:8080 |
| Dashboard | http://localhost:9100 |

### Configuration | 配置

Environment variables:

环境变量：

```bash
export NANOLINK_PORT=9100
export NANOLINK_GRPC_PORT=39100
export NANOLINK_TOKEN="your-token"
export HTTP_PORT=8080
```

### Code Example | 代码示例

```go
package main

import (
    "github.com/gin-gonic/gin"
    "github.com/chenqi92/NanoLink/sdk/go/nanolink"
)

func main() {
    // Start NanoLink
    nlServer := nanolink.NewServer(nanolink.Config{
        WsPort:   9100,
        GrpcPort: 39100,
    })
    go nlServer.Start()
    
    // Gin routes
    r := gin.Default()
    r.GET("/api/agents", func(c *gin.Context) {
        c.JSON(200, nlServer.GetConnectedAgents())
    })
    r.Run(":8080")
}
```

---

## Python FastAPI Demo

### Prerequisites | 前提条件

- Python 3.10+
- pip

### Quick Start | 快速开始

```bash
cd demo/python-fastapi
pip install -r requirements.txt
uvicorn main:app --reload
```

### Access Points | 访问地址

| Service | URL |
|---------|-----|
| REST API | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |
| Dashboard | http://localhost:9100 |

### Configuration | 配置

Edit `.env` or set environment variables:

编辑 `.env` 或设置环境变量：

```
NANOLINK_PORT=9100
NANOLINK_GRPC_PORT=39100
NANOLINK_TOKEN=your-token
```

### Code Example | 代码示例

```python
from fastapi import FastAPI
from nanolink import NanoLinkServer, ServerConfig

app = FastAPI()
nl_server = None

@app.on_event("startup")
async def startup():
    global nl_server
    config = ServerConfig(ws_port=9100, grpc_port=39100)
    nl_server = NanoLinkServer(config)
    asyncio.create_task(nl_server.run_forever())

@app.get("/api/agents")
async def get_agents():
    return nl_server.get_connected_agents()
```

---

## API Reference | API 参考

All demos provide similar REST APIs:

所有示例提供类似的 REST API：

### Agents

```bash
# List all connected agents | 列出所有已连接 Agent
GET /api/agents

# Response:
[
  {
    "id": "agent-001",
    "hostname": "web-server-1",
    "os": "linux",
    "connected_at": "2024-01-01T00:00:00Z"
  }
]
```

### Metrics

```bash
# Get all latest metrics | 获取所有最新指标
GET /api/metrics

# Get specific agent metrics | 获取特定 Agent 指标
GET /api/agents/{agentId}/metrics

# Get cluster summary | 获取集群概览
GET /api/summary

# Response:
{
  "totalAgents": 5,
  "onlineAgents": 5,
  "avgCpuUsage": 45.2,
  "avgMemoryUsage": 62.8
}
```

### Commands

```bash
# Restart a service | 重启服务
POST /api/commands/agents/{hostname}/service/restart
Content-Type: application/json
{
  "serviceName": "nginx"
}

# Kill a process | 杀死进程
POST /api/commands/agents/{hostname}/process/kill
Content-Type: application/json
{
  "pid": 1234
}

# Restart Docker container | 重启 Docker 容器
POST /api/commands/agents/{hostname}/docker/restart
Content-Type: application/json
{
  "containerName": "my-app"
}
```

---

## Connecting Agents | 连接 Agent

### Agent Configuration | Agent 配置

Configure your agent to connect to the demo server:

配置 Agent 连接到示例服务器：

```yaml
# /etc/nanolink/nanolink.yaml
servers:
  - host: localhost      # Demo server address
    port: 39100          # gRPC port
    token: ""            # Empty for default
    permission: 3        # Full access for demo
```

### Start Agent | 启动 Agent

```bash
# Linux/macOS
nanolink-agent -c /etc/nanolink/nanolink.yaml

# Or quick test
nanolink-agent --host localhost --port 39100 --permission 3
```

### Verify Connection | 验证连接

1. Check Dashboard at `http://localhost:9100` | 检查 Dashboard
2. Call API: `curl http://localhost:8080/api/agents` | 调用 API
3. Check agent logs | 检查 Agent 日志

---

## Extending Demos | 扩展示例

### Add Prometheus Metrics | 添加 Prometheus 指标

```java
// Spring Boot
@Bean
MeterRegistryCustomizer<MeterRegistry> metricsCommonTags(MetricsService service) {
    return registry -> {
        Gauge.builder("nanolink.agents.count", service::getAgentCount)
            .register(registry);
    };
}
```

### Add Database Storage | 添加数据库存储

```java
// Spring Boot with JPA
@Entity
public class MetricsRecord {
    @Id @GeneratedValue
    private Long id;
    private String agentId;
    private Instant timestamp;
    private double cpuUsage;
    private double memoryUsage;
}
```

### Add WebSocket Streaming | 添加 WebSocket 流

```java
// Spring Boot with STOMP
@MessageMapping("/metrics")
@SendTo("/topic/metrics")
public MetricsEvent handleMetrics(MetricsEvent event) {
    return event;
}
```

---

## Production Considerations | 生产环境注意事项

1. **Authentication**: Configure proper tokens | 配置正确的 Token
2. **TLS**: Enable HTTPS for secure connections | 启用 HTTPS
3. **Persistence**: Use time-series database | 使用时序数据库
4. **Scaling**: Use Redis for shared state | 使用 Redis 共享状态
5. **Monitoring**: Export metrics to Prometheus | 导出指标到 Prometheus

---

**Back to**: [Home](Home) | **返回**: [主页](Home)
