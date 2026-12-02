# 跨平台网络库考察

同一份业务要在 Windows、macOS、Linux 上发 HTTP。系统 API 各写一套时，代理、证书和连接复用会分叉。这里只展开三套主流库：**libcurl**、**Boost.Asio + Beast**、**Qt Network**。cpp-httplib、POCO、cpr 作对照。

协议见 [web-protocols-interview/](../web-protocols-interview/)。系统 API 见 [win-net/](../win-net/)、[mac-net/](../mac-net/)、[linux-net/](../linux-net/)。续传、取消、复用、排障见 [net-library-common/](../net-library-common/)。

---

## 主题

| # | 文件 | 内容 |
|---|------|------|
| — | [libcurl/](libcurl/) | libcurl：概念、架构、状态机、校验级别（9） |
| 03 | [03-asio-runtime.md](03-asio-runtime.md) | io_context、strand、取消 |
| 04 | [04-beast-http-websocket.md](04-beast-http-websocket.md) | HTTP 解析与 WebSocket 流 |
| 05 | [05-qt-network.md](05-qt-network.md) | QNetworkAccessManager 与 Reply |
| 06 | [06-qt-thread-websocket.md](06-qt-thread-websocket.md) | 线程亲和、QWebSocket |
| 07 | [07-other-libraries.md](07-other-libraries.md) | httplib、POCO、cpr |
| 08 | [08-practice.md](08-practice.md) | 一个功能只留一套栈 |
| 09 | [09-debug-optimize.md](09-debug-optimize.md) | verbose、耗时分段、复用 |
| 10 | [10-interview-qa.md](10-interview-qa.md) | 面试题 |

## 路径

先定选型。libcurl 从 [libcurl/01-concepts.md](libcurl/01-concepts.md) 读到 09。自研协议读 03–04，Qt 进程读 05–06。07 只在被问到时用。
