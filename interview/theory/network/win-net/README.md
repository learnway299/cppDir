# Windows 网络库考察

Windows 上分两层：**Winsock** 管 TCP/UDP，**WinHTTP** 管 HTTP/HTTPS 和在其上的 WebSocket。**WinINet** 只作对照。

协议本身见 [web-protocols-interview/](../web-protocols-interview/)。续传、取消、连接复用、排障见 [net-library-common/](../net-library-common/)。跨平台客户端见 [cross-platform-net/libcurl/](../cross-platform-net/libcurl/)。

---

## 主题

| # | 文件 | 层次 | 内容 |
|---|------|------|------|
| 01 | [01-stack-and-concepts.md](01-stack-and-concepts.md) | 概念 | 三套 API、错误码、初始化 |
| 02 | [02-winsock-models.md](02-winsock-models.md) | 架构 | 阻塞、select、窗口消息、事件 |
| 03 | [03-winsock-iocp.md](03-winsock-iocp.md) | 原理 | 完成包、缓冲寿命、AcceptEx |
| 04 | [04-winsock-tcp.md](04-winsock-tcp.md) | 原理 | 组帧、选项、双栈、错误码 |
| 05 | [05-winhttp-architecture.md](05-winhttp-architecture.md) | 原理 | 句柄、异步状态机、复用 |
| 06 | [06-winhttp-proxy-auth-tls.md](06-winhttp-proxy-auth-tls.md) | 保护级别 | 代理、认证、证书、重定向 |
| 07 | [07-winhttp-websocket.md](07-winhttp-websocket.md) | 原理 | 升级、分片、关闭 |
| 08 | [08-wininet.md](08-wininet.md) | 对照 | 为何新代码不用 WinINet |
| 09 | [09-practice.md](09-practice.md) | 实践 | UI 进程与服务进程 |
| 10 | [10-debug-optimize.md](10-debug-optimize.md) | 调试 | 日志、抓包、复用与超时 |
| 11 | [11-interview-qa.md](11-interview-qa.md) | 问答 | 追问题 |

## 路径

01 建立词汇。02、03 把等待模型和完成端口分开。04 是 TCP 上一定会问的选项。05、06 是 WinHTTP 的状态机和保护级别。07 只在问到 WebSocket 时展开。
