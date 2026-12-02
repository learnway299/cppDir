# libcurl 考察

libcurl 是跨平台的客户端传输库。考察按层往下：先分清它管哪一段，再看句柄架构，然后是 easy 的一次传输、multi 的状态机、连接如何复用，最后是校验级别、续传和线程。

协议本身见 [web-protocols-interview/](../../web-protocols-interview/)。断点、取消、复用的跨库对照见 [net-library-common/](../../net-library-common/)。cpr 只是这套 C API 的外壳，见 [07-other-libraries.md](../07-other-libraries.md)。

---

## 主题

| # | 文件 | 层次 | 内容 |
|---|------|------|------|
| 01 | [01-concepts.md](01-concepts.md) | 概念 | 边界、三种句柄、运行时能力 |
| 02 | [02-architecture.md](02-architecture.md) | 架构 | 对象关系、连接缓存、协议处理器 |
| 03 | [03-easy-transfer.md](03-easy-transfer.md) | 原理 | 一次传输的选项、回调和结果 |
| 04 | [04-multi-state-machine.md](04-multi-state-machine.md) | 原理 | 状态机，以及怎么嵌进事件循环 |
| 05 | [05-connection-dns-http.md](05-connection-dns-http.md) | 原理 | DNS、复用键、HTTP/2 与 HTTP/3 |
| 06 | [06-tls-proxy-auth.md](06-tls-proxy-auth.md) | 保护级别 | 证书校验、代理、认证、重定向 |
| 07 | [07-pause-resume-ws.md](07-pause-resume-ws.md) | 原理 | 暂停、断点、WebSocket |
| 08 | [08-threads-lifetime.md](08-threads-lifetime.md) | 原理 | 线程、share、默认值、销毁顺序 |
| 09 | [09-interview-qa.md](09-interview-qa.md) | 问答 | 追问题 |

## 路径

01 → 02 建立词汇。03 能写通一个请求。04、05 回答「为什么要复用句柄、multi 怎么驱动」。06 回答证书、代理和 401/407。07、08 是线上故障。09 用来自测能不能展开。
