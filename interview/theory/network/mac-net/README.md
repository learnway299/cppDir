# macOS 网络库考察

底座是 **BSD Socket**，就绪通知用 **kqueue**。系统 HTTP 客户端是 **NSURLSession**。**Network.framework** 管连接和路径，不替代 Session。

协议见 [web-protocols-interview/](../web-protocols-interview/)。续传和排障见 [net-library-common/](../net-library-common/)。

---

## 主题

| # | 文件 | 层次 | 内容 |
|---|------|------|------|
| 01 | [01-stack-and-concepts.md](01-stack-and-concepts.md) | 概念 | 三层分别负责什么 |
| 02 | [02-bsd-kqueue.md](02-bsd-kqueue.md) | 原理 | 套接字、kqueue、与 IOCP 的差别 |
| 03 | [03-nsurlsession-tasks.md](03-nsurlsession-tasks.md) | 架构 | 会话、任务、delegate 队列 |
| 04 | [04-nsurlsession-policy.md](04-nsurlsession-policy.md) | 保护级别 | 缓存、Cookie、ATS、证书、认证 |
| 05 | [05-nsurlsession-transfer.md](05-nsurlsession-transfer.md) | 原理 | 后台传输、续传、WebSocket |
| 06 | [06-network-framework.md](06-network-framework.md) | 架构 | NWConnection 的状态机 |
| 07 | [07-practice.md](07-practice.md) | 实践 | 放进 App |
| 08 | [08-debug-optimize.md](08-debug-optimize.md) | 调试 | 诊断与复用 |
| 09 | [09-interview-qa.md](09-interview-qa.md) | 问答 | 追问题 |

## 路径

01 选对层。02 只在自研 TCP 时深挖。HTTP 从 03 读到 05，保护级别在 04。06 用来回答「它为什么不是 HTTP 客户端」。
