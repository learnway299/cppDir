# 04 - 应用能看到的 TCP 行为

## 非阻塞 connect

`EINPROGRESS` 之后等可写，再读 `SO_ERROR`。为 0 才把这条 fd 交给 TLS 或应用协议。失败就 `close`，换 `getaddrinfo` 的下一个地址，每个地址有自己的截止时间。

Happy Eyeballs 一类策略（先 IPv6，短时间后再试 IPv4）不是内核自动做的。不实现时，一个黑洞地址族会吃掉整个连接超时。libcurl 有现成的超时和地址族策略，自研栈要自己写。

## TIME_WAIT 和 CLOSE_WAIT

主动关闭的一方在 `TIME_WAIT` 停留大约 2MSL，防止迟到的段被下一条连接收下。`ss` 里大量 `TIME_WAIT` 通常表示短连接太多，不是 fd 泄漏。fd 泄漏看 `/proc/<pid>/fd` 的数量。`SO_REUSEADDR` 让本机地址在 `TIME_WAIT` 期间能再次 `bind`，它不取消 `TIME_WAIT`。客户端短连接风暴的办法是连接复用。`tcp_tw_recycle` 在新内核里已经去掉，旧文档不要照做。

`CLOSE_WAIT` 堆积才是应用没关。对端已经关闭写端，本端 `read` 返回 0 之后必须 `close`。停在 `CLOSE_WAIT` 说明程序没走到 `close`，连接对象泄漏。把 `TIME_WAIT` 和 `CLOSE_WAIT` 都说成「端口不够」会修错地方。

## keepalive、用户超时、半开

默认 keepalive 要空闲很久才探测，发现不了「对端掉电、中间 NAT 还留着映射」。交互协议用较短的 `TCP_KEEPIDLE`、`TCP_KEEPINTVL`、`TCP_KEEPCNT`，或应用层心跳。

`TCP_USER_TIMEOUT` 限制已发送但尚未确认的数据可以挂多久。它和 `SO_SNDTIMEO`、和空闲探测是三件事：

| 机制 | 管什么 |
|------|--------|
| 应用自己的截止时间 | 这一次请求最多花多久，包括还在等业务数据 |
| `TCP_USER_TIMEOUT` | 已经写出、等 ACK 的数据 |
| keepalive | 连接完全空闲时，对端是否还在 |

只开默认 keepalive，半开连接可以挂到小时级。epoll 线程堵在阻塞 `read` 上时，这些选项也不会帮你把线程抽回来。非阻塞加定时器，到点就关闭 fd。

## 队列和拷贝

只增大 `listen` backlog 而不增大 `somaxconn`，也不加快 `accept`，握手队列仍会满。客户端超时，服务端 CPU 却不高。边缘触发的监听 fd 必须循环 `accept` 到 `EAGAIN`。

`sendfile` 能在内核里把文件送进套接字，少一次用户态拷贝。它不解决协议问题。HTTP 下载若已经用 libcurl，不需要自己再写 `sendfile`，除非在做静态文件服务器。

Nagle 和延迟 ACK 叠在一起时，小请求会多出一个往返量级的等待。交互协议才关 `TCP_NODELAY`。批量发送用更大的应用层缓冲一次写，而不是每几个字节关一次 Nagle。

## 面试题

**Q：TIME_WAIT 很多，要不要改系统参数先消掉？**  
答：先确认是不是短连接。消掉它会让旧连接的迟到包串进新连接。复用连接。若状态其实是 `CLOSE_WAIT`，那是程序没 `close`。

**Q：非阻塞 connect 返回 EINPROGRESS 之后怎么知道成功？**  
答：等可写，再读 `SO_ERROR`。为 0 才是连上。然后才开始 TLS。
