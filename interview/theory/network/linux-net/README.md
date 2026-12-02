# Linux 网络库考察

系统 API 是 **POSIX Socket**。高并发用 **epoll**。TLS 用 **OpenSSL** 或 **GnuTLS**。没有官方 HTTP 库，HTTP 见 [cross-platform-net/libcurl/](../cross-platform-net/libcurl/)。

---

## 主题

| # | 文件 | 层次 | 内容 |
|---|------|------|------|
| 01 | [01-stack-and-concepts.md](01-stack-and-concepts.md) | 概念 | 内核、C 库、TLS、HTTP 的边界 |
| 02 | [02-posix-socket.md](02-posix-socket.md) | 原理 | 连接生命周期、短写、选项 |
| 03 | [03-epoll.md](03-epoll.md) | 原理 | 水平触发、边缘触发、线程 |
| 04 | [04-tcp-behavior.md](04-tcp-behavior.md) | 原理 | 非阻塞 connect、TIME_WAIT、CLOSE_WAIT |
| 05 | [05-openssl.md](05-openssl.md) | 保护级别 | 默认不校验、WANT_READ、主机名 |
| 06 | [06-practice.md](06-practice.md) | 实践 | 进程和容器里怎么用 |
| 07 | [07-debug-optimize.md](07-debug-optimize.md) | 调试 | ss、strace、s_client |
| 08 | [08-interview-qa.md](08-interview-qa.md) | 问答 | 追问题 |

## 路径

01 确认 Linux 没有系统 HTTP 库。02 到 04 是套接字和 epoll。05 是裸 OpenSSL 的校验级别，业务 HTTPS 仍交给 libcurl。
