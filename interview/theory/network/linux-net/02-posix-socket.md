# 02 - POSIX Socket 的生命周期

## 概念

`socket` 得到 fd。客户端 `connect`，服务端 `bind`、`listen`、`accept`。`accept` 返回的是新 fd，监听 fd 继续留着。关闭用 `close`。错误看 `errno`，必须在下一个可能失败的调用之前读走，因为会被覆盖。

创建时可以用 `SOCK_NONBLOCK` 和 `SOCK_CLOEXEC`，避免先创建再 `fcntl` 的窗口里把 fd 泄漏给子进程。`accept4` 同样能带上这两个标志。

`getaddrinfo` 可以返回多个地址。应该依次尝试，每个尝试有自己的超时。只使用第一个结果，会在 IPv6 不可达的网络上一直失败。`AI_ADDRCONFIG` 让解析结果跟本机实际有的地址族对齐，减少必然失败的那一族。

## 连接

非阻塞套接字上 `connect` 返回 -1 且 `errno == EINPROGRESS` 是正常的。等 epoll 报告可写，再用 `getsockopt(SO_ERROR)`。为 0 才是连上。可写包含失败：拒绝和超时都在 `SO_ERROR` 里。在它变成 0 之前发送，会得到 `ENOTCONN` 一类错误。

阻塞 `connect` 的超时不是一个所有内核版本都好用的 `SO_SNDTIMEO`。服务端路径用非阻塞加计时器，到点就 `close` 这个 fd。

## 读写

| 返回 | 含义 |
|------|------|
| `read` 大于 0 | 这么多字节。可能只是半帧 |
| `read` 返回 0 | 对端关闭了写端 |
| `read` 返回 -1，`EAGAIN` | 非阻塞，现在没有数据 |
| `ECONNRESET` | 对端 RST |
| `EINTR` | 被信号打断，可以重试 |
| `EPIPE` | 自己这一端在对端关闭之后还写。若没挡住 `SIGPIPE`，进程可能已经没了 |

`write` 返回的字节数可以小于请求。循环写完，或在非阻塞下把剩余放进发送队列，等可写。忽略短写会丢掉消息的后半段。`send(..., MSG_NOSIGNAL)` 避免这次写触发 `SIGPIPE`。

TCP 没有消息边界。长度头的半包留在连接对象里，长度要有上限。一次 `read` 凑不齐就等下一次可读。

## 选项

| 选项 | 作用 |
|------|------|
| `O_NONBLOCK` | 配合 epoll。阻塞的最后一次 `read` 会把事件线程停住 |
| `SO_RCVBUF` / `SO_SNDBUF` | 内核缓冲。越大越占内存，延迟也可能变大 |
| `SO_KEEPALIVE` | 打开探测。空闲、间隔、次数用 `TCP_KEEPIDLE`、`TCP_KEEPINTVL`、`TCP_KEEPCNT` |
| `TCP_USER_TIMEOUT` | 已发送但未确认的数据最多挂多久。和空闲探测不是同一个旋钮 |
| `TCP_NODELAY` | 关 Nagle。交互小包才需要 |
| `SO_REUSEADDR` | 处于 `TIME_WAIT` 的本地地址能再次 `bind` |
| `SO_REUSEPORT` | 多个套接字绑定同一端口，由内核分发。用于多进程接受连接 |
| `IPV6_V6ONLY` | 默认 0。监听 `::` 会接受 IPv4 映射 |

`listen` 的 backlog 太小，三次握手完成的连接堆在队列里然后被丢。还要看系统的 `somaxconn`。只增大应用的 backlog、不增大系统上限，队列仍满。症状是客户端偶发超时，进程自己的日志很闲。

`close` 一个还在别的线程里 `read` 的 fd，错误取决于时序。退出时先从 epoll 删掉，再关闭，并保证读线程不会再用这个号。fd 号会被新 `socket` 立刻复用，用错旧号会把数据写进新连接。

## 面试题

**Q：accept 返回的 fd 和 listen fd 是什么关系？**  
答：listen fd 只负责接入。accept 得到的新 fd 才是这条连接。关闭新 fd 不会关掉监听。

**Q：write 返回正数但小于长度，算成功吗？**  
答：只成功了一部分。必须继续写剩余字节，或把剩余放进发送队列等可写。

**Q：EINPROGRESS 之后怎样算连上？**  
答：等可写，再读 `SO_ERROR`。为 0 才成功。可写本身包含连接失败。
