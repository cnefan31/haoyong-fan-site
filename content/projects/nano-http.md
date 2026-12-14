---
title: "NanoHttp"
description: "不依赖 ASP.NET Core 与 HttpListener 的 HTTP/1.1 服务器库：自建 Socket 传输加移植自 Kestrel 的解析器，支持 NativeAOT。"
technologies:
  - C#
  - .NET
  - NativeAOT
  - HTTP/1.1
  - Socket
featured: true
weight: 6
link: "https://github.com/cnefan31/nano-http"
---

对外能力与 NanoServer 对齐：路由、中间件、静态文件、JWT、CORS、限流、SSRF 防护、WebSocket、每请求 DI 作用域、通用主机集成。换掉的是底下的传输与解析——不再走 `HttpListener`，传输是自己写的 TCP Socket 加 `System.IO.Pipelines` 读泵，解析层移植自 Kestrel v10.0.0。

收益之一是 TLS 在跨平台上直接可用：`Listen(..., o => o.UseHttps(cert))`，不用在 Windows 上先 netsh 绑证书；HTTP/1.0、Host 头校验、Transfer-Encoding 判定也从「平台说了算」变成库内明确规则。

已发布到 NuGet：`NanoHttp`（核心）与 `NanoHttp.Server`（服务端），当前版本 1.0.0。

## 两个包

- **`NanoHttp`** —— 传输与解析。`NanoHttpServer` 负责监听、accept、TLS、优雅停机；`NanoRequest` / `NanoResponse` / `NanoHeaderCollection` 是请求响应模型；`Parsing/` 下是移植的 Kestrel `HttpParser` 与校验工具。只引用 `Microsoft.Extensions.Logging.Abstractions`。
- **`NanoHttp.Server`** —— 服务端层。`NanoWebServer` 提供路由、中间件管线、静态文件、鉴权、CORS、限流、WebSocket Hub、日志与 DI；`AddNanoServer` 走通用主机；`NanoServerOptions` 收全部开关。依赖 `NanoHttp` 加四个 Extensions 抽象包。

## 低层用法

```csharp
using NanoHttp;
using NanoHttp.Http;

await using var server = new NanoHttpServer();
server.Handler = (req, res) => res.WriteAsync("hello " + req.Path);
server.Listen(IPAddress.Loopback, 8090);
await server.StartAsync();
```

服务端层两种跑法都支持：通用主机模式下 `builder.Services.AddNanoServer(...)` 交给 DI 和宿主生命周期；不用主机的独立模式直接 `new NanoWebServer()` 后 `MapGet`、`UseJwtAuth`、`Listen`、`StartAsync`。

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

## 安全设计

- **解析层与 Kestrel 同源**：请求线校验、Content-Length 与 Transfer-Encoding 冲突判定、obs-fold 拒绝、chunked 畸形拒绝，都是移植的代码加上保留的 .NET Foundation 版权头。
- **Host 头必须唯一且语法合法**：HTTP/1.1 缺失回 400，重复回 400。
- **Transfer-Encoding 最终编码必须是 chunked**，否则 400；TE 与 CL 同时出现时以 TE 为准。
- **路径解码与点段折叠在解析层完成**，静态文件再做 `GetFullPath` 加根目录前缀校验。
- **未读完的请求体自动排空**，上限 `MaxDrainBytes`，超限直接关连接，不给请求走私留缝。
- **响应管理字段收口**：Content-Length、Transfer-Encoding、Connection、Date、Server 由连接层统一写出，处理器设不改。

## 性能

仓库里带 `tools/bench.sh`（分路径多轮中位数）、`tools/bench-ab.sh`（JIT 对 AOT）、`tools/bench-compare.sh`（与 NanoServer 同机交替 A/B）和 `tools/alloc-probe`（每请求分配字节数）。Apple M1 Pro、NativeAOT、回环，每轮 2000 请求、并发 50、3 轮中位数：

| 路径 | 默认访问日志 | 关访问日志 |
|---|---:|---:|
| `GET /api/health` | 66.7k req/s | 65.1k req/s |
| `GET /tiny.txt` | 18.7k | 39.8k |
| `GET /api/me`（JWT） | 20.2k | 66.9k |
| `GET /api/di`（DI 作用域） | 21.5k | 65.3k |
| `GET` 404 | 12.3k | 21.8k |

同机交替 A/B（两套 AOT 产物常驻，20000 请求 / 并发 100 / 5 轮，都开默认日志）：`/api/health` NanoServer 53.1k 对 NanoHttp 84.2k，**1.59x**；其余路径 1.07x–1.20x。

三点值得记：

- **瓶颈时常是访问日志而不是 HTTP 路径**。示例默认 NLog 同步写盘，开日志时 JWT 与 DI 路径只有 20k 出头，关掉后全部回到 65k 上下——补上这个对照，才没把日志成本误读成框架慢。
- **每请求分配从 2,854 B 降到 288 B**（-90%）。手段是对齐 Kestrel 的三件事：池化 async 状态机、已知头名驻留、per-request 缓冲全部改 `ArrayPool`。同期与 .NET 10 Kestrel 同机对照，吞吐持平或略高。
- **压测暴露过一个真缺陷**：客户端发 `Connection: close` 时，响应头仍写 `Connection: keep-alive`，对端把已关连接放回复用池，下一轮复用才失败。修法是记录请求的 keep-alive 决定并按它写响应头，补了三项回归测试。

## 测试台

`samples/NanoHttp.Sample` 同时是自测页：11 个分区，浏览器里一键跑完 **48 项自测**——30 条 HTTP 端点用例（含 401 / 404 / 405 / 400 失败路径）、1 条 WebSocket 回声、14 条协议级裸 socket 用例。

![NanoHttp 测试台：接口分区与 apiKey 换 JWT](/images/projects/nano-http/01-testbench.png)

![全量自测 48 项全部通过](/images/projects/nano-http/02-selftest.png)

协议级那 14 项是浏览器 `fetch` 造不出来的请求：缺 Host、重复 Host、非法 Host、HTTP/2.0、非法或重复 Content-Length、`Transfer-Encoding` 非 chunked、obs-fold、TLS 握手打明文端口、超长请求行 414、超大头总量 431、LF 行结束符、HTTP/1.0 无 Host 放行、自定义方法 405。做法是端点用裸 socket 回打本机监听端口，逐条断言状态码。

![协议级自测 14 项，裸 socket 回打本机端口](/images/projects/nano-http/03-protocol.png)

```bash
dotnet run --project samples/NanoHttp.Sample                  # 通用主机模式
dotnet run --project samples/NanoHttp.Sample -- --standalone  # 独立模式
./tools/security-test.sh 127.0.0.1 8091 nanohttp-sample-secret # 25 项安全回归
```

## 来源与许可

解析层的请求线、头解析与校验来自 [dotnet/aspnetcore](https://github.com/dotnet/aspnetcore)（Kestrel，tag v10.0.0，MIT），改动后的文件保留上游版权头并标注修改说明，清单见仓库 `NOTICE`。传输层、请求响应模型、服务端层与测试为独立实现。采用 MIT 许可证。

NuGet：[NanoHttp](https://www.nuget.org/packages/NanoHttp) · [NanoHttp.Server](https://www.nuget.org/packages/NanoHttp.Server)。仓库：[cnefan31/nano-http](https://github.com/cnefan31/nano-http)
