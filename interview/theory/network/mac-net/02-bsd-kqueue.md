# 02 - BSD Socket 与 kqueue

## 概念

调用是 POSIX：`socket`、`connect`、`read`、`write`、`close`，错误看 `errno`，而且要在下一个可能失败的调用之前读走。和 Linux 的差别主要在就绪通知：macOS 用 **kqueue**，不是 epoll，也不是 IOCP。

kqueue 通知「描述符现在可读或可写」。应用还要自己 `read`。IOCP 通知「那一次 `WSARecv` 已经完成、字节已经进你提交的缓冲」。移植时把 kqueue 的事件当成完成包，会在还没读的时候就释放缓冲，或漏掉必须执行的 `read`。

## 注册和触发

`kqueue()` 得到队列。`kevent` 既用于注册，也用于取出事件。读用 `EVFILT_READ`，写用 `EVFILT_WRITE`。

| 标志 | 行为 |
|------|------|
| `EV_ADD` | 加入过滤器 |
| `EV_DELETE` | 去掉 |
| `EV_CLEAR` | 边缘触发。状态变化时通知一次 |
| `EV_ONESHOT` | 触发一次后自动去掉，处理完要再加 |
| `EV_EOF` | 对端关闭了写端。`data` 仍可能大于 0，要先把剩余字节读走 |
| `EV_ERROR` | 过滤器本身失败，看 `data` 里的错误码 |

不加 `EV_CLEAR` 时，只要缓冲里还有数据，或发送缓冲还有空间，后续 `kevent` 还会返回这个 fd，接近水平触发。加了 `EV_CLEAR` 就必须把读做到 `EAGAIN`，把 `accept` 做到 `EAGAIN`。只读一次就返回，剩余数据留在内核里并且不再通知，连接表现为卡住。

`EVFILT_READ` 的 `data` 在套接字上是可读字节数的提示。它不能代替「读到 `EAGAIN`」：提示之后仍可能短读，也不能把它当成一条消息的长度。`EVFILT_WRITE` 的 `data` 是发送缓冲的空间。写过滤器在「可写」时会持续唤醒。只在队列里真有字节要发时注册，发完就 `EV_DELETE`，否则线程空转。

套接字设成非阻塞。`read` 返回 0 是对端关闭写端。返回 -1 且 `EAGAIN` 是现在没有数据。`ECONNRESET` 是 RST。`EINTR` 可以重试。

## 连接和信号

非阻塞 `connect` 返回 `EINPROGRESS` 是正常的。等可写，再用 `getsockopt(SO_ERROR)`。为 0 才是连上。可写本身包含「连接失败」这一种。

向已关闭的套接字 `write`，默认会收到 `SIGPIPE`，进程可能直接退出。macOS 上给套接字设置 `SO_NOSIGPIPE`，让它返回 `EPIPE`。不要假设 Linux 的 `MSG_NOSIGNAL` 在这里存在。

`getaddrinfo` 的结果要按超时逐个尝试。只连第一个 IPv6 地址，会在 IPv6 不可达的网络上一直失败。

TCP 仍要组帧。长度头放在连接对象里，不要假设一次 `read` 是一条消息。`shutdown(SHUT_WR)` 之后读到 0 再 `close`。

## 和调度器

GUI 进程可以把 `dispatch_source`（读、写）挂到一个自己的队列上，避免再写一条只为 `kevent` 阻塞的线程。语义仍是就绪通知：source 触发时还是要 `read`，并且在边缘模式下读到 `EAGAIN`。

无论哪一种，回调里不要做同步 DNS 和写大文件。一个慢回调占住队列，这条队列上的其他 fd 一起停。

## 面试题

**Q：kqueue 和 IOCP 的通知内容有何不同？**  
答：kqueue 告诉你 fd 可读，字节还在内核缓冲里。IOCP 告诉你某次重叠读已经写入你的缓冲。前者必须再 `read`。

**Q：加了 EV_CLEAR 之后连接卡住？**  
答：没有读到 `EAGAIN` 就离开了处理函数。边缘触发不会因为缓冲里还有数据而再次通知。

**Q：为什么写完一小段，进程却没了？**  
答：对端已关闭，`write` 触发了 `SIGPIPE`。套接字上设置 `SO_NOSIGPIPE`，把这种情况变成 `EPIPE`。
