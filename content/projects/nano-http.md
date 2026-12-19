---
title: "NanoHttp"
description: "面向 NativeAOT 的 .NET 10 服务端库家族：自建 Socket 传输加移植自 Kestrel 的解析，四个 NuGet 包覆盖 HTTP/1.1、Web 服务端、MCP 与 OPC UA。"
technologies:
  - C#
  - .NET
  - NativeAOT
  - HTTP/1.1
  - MCP
  - OPC UA
featured: true
weight: 6
link: "https://github.com/cnefan31/nano-http"
---

一个代码库、四个 NuGet 包。起点是把 NanoServer 的对外能力搬离 `HttpListener`：传输是自己写的 TCP Socket 加 `System.IO.Pipelines` 读泵，解析层移植自 Kestrel v10.0.0（MIT，文件保留 .NET Foundation 版权头）。上面长出 HTTP 服务端后，同一传输层又被复用去写了 MCP 服务端与 OPC UA 服务端。全库零反射，`dotnet publish -p:PublishAot=true` 零 IL 警告。

当前版本 **1.4.3**，四个包都已发布到 nuget.org（`NanoHttp`、`NanoHttp.Server`、`NanoHttp.Mcp`、`NanoHttp.OpcUa`，tag `v1.4.3`）。

## 四个包

- **`NanoHttp`** —— HTTP/1.1 协议核心。`NanoHttpServer` 管监听、accept、TLS、优雅停机；`NanoRequest` / `NanoResponse` / `NanoHeaderCollection` 是请求响应模型；`Parsing/` 下是移植的 Kestrel `HttpParser` 与校验工具。只引用 `Microsoft.Extensions.Logging.Abstractions`。
- **`NanoHttp.Server`** —— HTTP 应用服务器。`NanoWebServer` 提供路由、中间件管线、静态文件、JWT / Token 鉴权、CORS、限流、SSRF 防护、WebSocket Hub、每请求 DI 作用域、结构化访问日志与通用主机集成。
- **`NanoHttp.Mcp`** —— MCP（Model Context Protocol）服务端。JSON-RPC 2.0 手写 `Utf8JsonWriter`，tools / resources / prompts / 通知齐备；stdio 与 Streamable HTTP 两条传输；同时吃握手时代（2024-11-05 … 2025-11-25）与 2026-07-28 的无状态信封时代两代协议。
- **`NanoHttp.OpcUa`** —— OPC UA 服务端。手写 UA-TCP 二进制编解码，点位注册即生效，外部客户端可读、写、浏览、分页、订阅；自带标准地址空间（RootFolder → ObjectsFolder → Server / 你的点位）。

依赖关系：`NanoHttp.Server` → `NanoHttp`；`NanoHttp.Mcp` → `NanoHttp.Server` → `NanoHttp`；`NanoHttp.OpcUa` 只用 `NanoHttp` 的传输钩子与日志抽象，不依赖 HTTP 层。

## 版本一路

| 版本 | 主要变化 |
|---|---|
| 1.0.0 | 首个版本：传输 + 解析核心与 HTTP 服务端 |
| 1.1.0 | 四轮性能优化，每请求分配 2,854 B 降到 1 B；修 `Connection: close` 响应头缺陷 |
| 1.2.0 | 按审阅报告修 3 个高危、7 个中危，补 SECURITY.md 与 soak 工具 |
| 1.3.0 | 新增 `NanoHttp.Mcp` |
| 1.4.0 / 1.4.1 | 新增 `NanoHttp.OpcUa` 并做生产化加固（CHANGELOG 有记；没有对应 tag 与 NuGet 版本） |
| 1.4.2 | 新增三协议示例 `NanoHttp.Launcher`；补会话表、挂起队列、续传点等资源上限 |
| 1.4.3 | 修 OPC UA 用户名认证 `PolicyId` 错位；补生产部署指南与协议级安全回归脚本 |

## 低层用法

```csharp
using NanoHttp;
using NanoHttp.Http;

await using var server = new NanoHttpServer();
server.Handler = (req, res) => res.WriteAsync("hello " + req.Path);
server.Listen(IPAddress.Loopback, 8090);
await server.StartAsync();
```

服务端层两种跑法都支持：通用主机模式下 `builder.Services.AddNanoServer(...)` 交给 DI 和宿主生命周期；不用主机的独立模式直接 `new NanoWebServer()` 后 `MapGet`、`UseJwtAuth`、`Listen`、`StartAsync`。TLS 跨平台直接可用：`Listen(..., o => o.UseHttps(cert))`。

## MCP 与 OPC UA

```csharp
var mcp = new McpServer(new McpServerInfo("my-server", "1.0.0"));
mcp.AddTool(new McpTool
{
    Name = "echo",
    Description = "回显 text 参数。",
    InputSchemaJson = """{"type":"object","properties":{"text":{"type":"string"}},"required":["text"]}""",
    Handler = ctx => ValueTask.FromResult(McpToolResult.Text(ctx.GetString("text") ?? "")),
});
await new McpStdioTransport(mcp).RunAsync();   // 或 McpHttpTransport.Map(web) 挂到 POST /mcp
```

```csharp
await using var opc = new OpcUaServer(new OpcUaServerOptions { Port = 4840, ApplicationUri = "urn:myapp:opcua" });
OpcUaNode process = opc.AddressSpace.AddObject("Process");
OpcUaNodeId tempId = OpcUaNodeId.String(1, "Temperature");
opc.AddressSpace.AddVariable("Temperature", OpcUaBuiltInType.Double, 21.5,
    writable: false, parent: process.NodeId, id: tempId);

await opc.StartAsync();
opc.UpdateValue(tempId, 23.7);      // 业务侧更新，外部客户端立刻读到
```

## 支持的 HTTP/1.1 行为

- keep-alive：HTTP/1.1 默认开启，HTTP/1.0 需显式请求
- 请求体：`Content-Length` 与 `Transfer-Encoding: chunked` 都支持
- `Expect: 100-continue`：只在首次读请求体时写出
- pipelining：同一连接按序处理
- HEAD / 204 / 304：不带响应体
- 响应长度：自动定长，长度未知时改 chunked
- HTTPS：`SslStream`，ALPN 只宣告 `http/1.1`
- WebSocket 升级：RFC 6455，用 BCL `WebSocket`
- 优雅停机：等 `drainTimeout`，再强关
- 请求体未读完自动排空，防请求走私
- 非法请求拒绝：400 / 408 / 413 / 414 / 431 / 505

默认限额（`NanoHttpLimits`，对齐 Kestrel 文档）也都在库里：请求行 8 KB、请求头总量 32 KB、头数量 100、请求体 30 MB、并发连接 1024、读头超时 30 s、keep-alive 空闲 130 s。超出直接回对应状态码，不是挂死或静默截断。

## 安全与生产

- **解析层与 Kestrel 同源**：请求线校验、Content-Length 与 Transfer-Encoding 冲突判定、obs-fold 拒绝、chunked 畸形拒绝，都是移植的代码加上保留的 .NET Foundation 版权头。
- **Host 头必须唯一且语法合法**：HTTP/1.1 缺失回 400，重复回 400。Transfer-Encoding 最终编码必须是 chunked，否则 400。
- **1.2.0 按审阅报告修完 3 高危 + 7 中危**：响应声明的 `Content-Length` 少写时废弃连接（否则是响应走私原语）；chunked 请求体也受 `MaxRequestBodySize` 约束；未读大请求体不再让连接死锁；另有响应头 CRLF 注入校验、WebSocket 升级守卫、HEAD / 304 长度规则、trailer 限额、多个 TE 头按逗号合并等。
- **OPC UA 侧**：Read / Write / Browse / 订阅必须带已激活会话的令牌；`C`→`F` 分块重组；`AccessLevel` 只读 1、可读写 3；`UserNameIdentityToken` 按 Part 4 顺序先读 `PolicyId`（1.4.3 修掉的错位）。
- **资源都有上限**：OPC UA 会话表 `MaxSessions` 256、挂起 Publish 队列 64、续传点 64、通道令牌会过期；MCP HTTP 会话表 1024，满则淘汰最久未用；握手超时 30 s。
- **回归脚本**：`tools/security-test.sh` 25 项 HTTP、`tools/mcp-security-test.sh` 22 项、`tools/opcua-security-test.sh` 8 项（`--auth` 跑加固配置 10 项）。`SECURITY.md` 记漏洞报告渠道与上游跟踪 SOP；`docs/DEPLOYMENT.md` 写生产前置动作——OPC UA 只支持 `SecurityPolicy#None`，对外必须前置 TLS 隧道，并把 `AllowAnonymous` 关掉、设 `IdleTimeoutMilliseconds`。

## 性能

Apple M1 Pro、.NET 10、NativeAOT、`hey`、回环：

| 路径 | 关访问日志 | 对 NanoServer 同机 A/B |
|---|---:|---:|
| `GET /api/health` | 90.0k – 101.2k req/s | 1.85x – 1.90x |
| `GET /tiny.txt` | 45.3k – 52k | 1.74x – 1.93x |
| `GET /api/me`（JWT） | 85.0k – 95.2k | 2.08x – 2.11x |
| `GET /api/di`（DI 作用域） | 86.8k – 93.7k | 2.07x – 2.10x |
| `GET` 404 | 22k – 25k | 1.16x |

延迟 P50 0.6–0.9 ms、P99 2.0–6.0 ms。每请求分配从 2,854 B 一路降到 288 B、再降到 1 B（仅 Host 头；4 头加 JSON 256 B、20 头 1,281 B），手段是对齐 Kestrel 的池化 async 状态机、已知头名驻留、同值头与 target 复用。

MCP 与 OPC UA 的实测：AOT 产物 122 KB，`hey -z 10s -c 50` POST `/mcp` 94,512 req/s 全 200，32 线程 × 500 次并发 `tools/call` 零错配；OPC UA 单连接顺序 `Read` 20.9k req/s（48 µs 一次），10 节点批量读到 157.7k values/s，16 连接合计 91.1k req/s。

10 分钟 soak（约 76 M 请求）：吞吐中位 126.9k req/s、波动 2.3%、零错误；workingSet 30 MB 封顶，gen2 每 40 s 一次，GC 暂停占墙钟 0.91%。

## 测试台与示例

`samples/NanoHttp.Sample` 同时是自测页：11 个分区，浏览器里一键跑完 **48 项自测**——30 条 HTTP 端点用例（含 401 / 404 / 405 / 400 失败路径）、1 条 WebSocket 回声、14 条协议级裸 socket 用例。

![NanoHttp 测试台：接口分区与 apiKey 换 JWT](/images/projects/nano-http/01-testbench.png)

![全量自测 48 项全部通过](/images/projects/nano-http/02-selftest.png)

协议级那 14 项是浏览器 `fetch` 造不出来的请求：缺 Host、重复 Host、非法 Host、HTTP/2.0、非法或重复 Content-Length、`Transfer-Encoding` 非 chunked、obs-fold、TLS 握手打明文端口、超长请求行 414、超大头总量 431、LF 行结束符、HTTP/1.0 无 Host 放行、自定义方法 405。做法是端点用裸 socket 回打本机监听端口，逐条断言状态码。

![协议级自测 14 项，裸 socket 回打本机端口](/images/projects/nano-http/03-protocol.png)

1.3.0 起又多了三个示例，各自带 `--selftest`：`NanoHttp.Mcp.Sample` 21 项、`NanoHttp.OpcUa.Sample` 20 项、`NanoHttp.Launcher` 28 项。Launcher 是一个主机、三个协议、一个依赖注入容器、一份数据：HTTP 8095（含 `/mcp`）与 OPC UA 4841 共用同一个 `DeviceState` 单例，任一协议写入，另外两个协议立刻读到。

![NanoHttp.Launcher：三协议主机，点位表、设备事件、后台任务](/images/projects/nano-http/04-launcher.png)

xUnit 三条：`NanoHttp.Tests` 61 项、`NanoHttp.Mcp.Tests` 37 项、`NanoHttp.OpcUa.Tests` 146 项。覆盖率：OPC UA 行 90.7% / 分支 76.1%，MCP 行 74.8% / 分支 66.6%。外部验证用官方 python `mcp` SDK 1.26.0 与 2.3.0（stdio 与 Streamable HTTP）、asyncua 2.2.0（含订阅与 150 KB 分块读写）。

```bash
dotnet run --project samples/NanoHttp.Sample                  # 通用主机模式，8091
dotnet run --project samples/NanoHttp.Launcher                # HTTP 8095 + MCP + OPC UA 4841
./tools/security-test.sh 127.0.0.1 8091 nanohttp-sample-secret # 25 项 HTTP 安全回归
./tools/mcp-security-test.sh 127.0.0.1 8092                   # 22 项
./tools/opcua-security-test.sh 127.0.0.1 4841                  # 8 项，--auth 10 项
```

## 来源与许可

解析层的请求线、头解析与校验来自 [dotnet/aspnetcore](https://github.com/dotnet/aspnetcore)（Kestrel，tag v10.0.0，MIT），改动后的文件保留上游版权头并标注修改说明，清单见仓库 `NOTICE`。传输层、请求响应模型、服务端层、MCP 与 OPC UA 两个协议库及测试为独立实现。采用 MIT 许可证。

NuGet：[NanoHttp](https://www.nuget.org/packages/NanoHttp) · [NanoHttp.Server](https://www.nuget.org/packages/NanoHttp.Server) · [NanoHttp.Mcp](https://www.nuget.org/packages/NanoHttp.Mcp) · [NanoHttp.OpcUa](https://www.nuget.org/packages/NanoHttp.OpcUa)。仓库：[cnefan31/nano-http](https://github.com/cnefan31/nano-http)
