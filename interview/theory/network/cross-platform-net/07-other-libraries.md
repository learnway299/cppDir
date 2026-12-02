# 07 - 其余常见库

这三套不够当成和 libcurl 并列的第二套栈。被问到时能说出它们站在哪一层即可。

## cpp-httplib

头文件库。`Client` 的 `Get` / `Post` 阻塞。`Server` 用线程处理连接，适合工具、测试桩、内网小服务。HTTPS 要在包含头文件之前定义 OpenSSL 相关宏，并自己链上 OpenSSL。

它能加 `Range` 头，不会替你处理 200 和 206 的差别。没有 multi 那种跨平台事件驱动，连接数上来之后线程数跟着涨。新项目的通用 HTTP 客户端仍优先 libcurl 或 Qt。

## POCO

`HTTPClientSession` 是阻塞的请求响应。复用发生在你反复使用同一个 session 对象的时候。HTTPS 用 `HTTPSClientSession`。WebSocket 是单独的类，构造时拿走已有的 session 和升级响应。

POCO 还带线程、XML、日志。工程已经在用这些组件时，用它的 Net 能少一个依赖。只为了发 REST 再引入整个 POCO，不如 libcurl。

## cpr

cpr 把 libcurl 的 easy 接口包成 C++。句柄、状态机和校验级别见 [libcurl/](libcurl/)。`cpr::Session` 持有 easy 句柄，复用 session 才有机会复用连接。一次函数调用式的 `cpr::Get` 用完即弃，行为就是一次完整的新传输。

它的异步大多是再开线程做 `perform`，不是 `curl_multi_socket_action`。TLS 能力等于你链进去的那份 libcurl，包括后端是 Schannel 还是 OpenSSL。面试里不要把 cpr 说成另一种协议栈。

## 怎么收口

| 库 | 面试里的一句话 |
|----|----------------|
| cpp-httplib | 阻塞、头文件、小服务 |
| POCO | 阻塞 session，适合已经依赖 POCO 的进程 |
| cpr | libcurl 的 C++ 外观，限制也来自 libcurl |

选型理由见 [08-practice.md](08-practice.md)。
