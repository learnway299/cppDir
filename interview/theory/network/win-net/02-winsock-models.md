# 02 - Winsock 的等待模型

## 概念

`socket / bind / listen / accept / connect / send / recv / closesocket` 是同步骨架。模型之间的差别是：**谁在等、通知的是「可读」还是「某次操作已经完成」。** 完成语义只属于重叠 I/O，见 [03-winsock-iocp.md](03-winsock-iocp.md)。这一篇的四个模型都是就绪通知或阻塞调用。

| 模型 | 等待方式 | 规模 |
|------|----------|------|
| 阻塞 | 线程卡在 `recv` | 连接少 |
| `select` | 一轮里问一批套接字是否可读可写 | 默认 `FD_SETSIZE` 为 64 |
| `WSAAsyncSelect` | 就绪时向窗口投递消息 | 和界面线程绑在一起 |
| `WSAEventSelect` | 每个套接字一个事件，`WSAWaitForMultipleEvents` | 一次最多 64 个事件 |

## 阻塞

调用不返回，直到数据到达、连接建立或出错。读半截应用帧时线程继续堵着，占用等于连接数。

没有单独的「取消这次 recv」函数。另一线程 `closesocket` 能让阻塞返回错误，但和仍在用的缓冲、另一线程的 `send` 交错，结果依赖时序。服务停机若无限等一个没有超时的 `recv`，进程退不掉。阻塞套接字可以用 `SO_RCVTIMEO` / `SO_SNDTIMEO` 给上限。这两个超时**不**作用于重叠操作。

`connect` 的阻塞时间可以很长。界面线程上调用它，窗口在失败返回之前不能绘制。

## select

`fd_set` 是位集合，每次调用都要从用户态整体传进内核，返回后再线性扫描哪一位被置上。Windows 实现里第一个参数 `nfds` **被忽略**，不像 POSIX 那样表示「最大 fd 加一」。集合里仍只能放套接字。

默认 `FD_SETSIZE` 是 64，它是编译期数组长度。调大之后每次 `select` 拷贝更多字节。它适合移植旧代码和几十个连接的工具，不适合作为新服务的模型。

`fd_set` 在返回后会被改写。下一轮必须重新 `FD_SET`，不能复用上一轮留下的集合。

## 窗口消息和事件

`WSAAsyncSelect` 把 `FD_READ`、`FD_WRITE`、`FD_ACCEPT`、`FD_CONNECT`、`FD_CLOSE` 变成窗口消息。界面过程里若做慢操作或再进入模态循环，网络消息一起停。

`FD_READ` 不会在你没调用 `recv` 的情况下反复投递。调用 `recv` 之后若缓冲里还有数据，才会再来一条。这和 `select` 的「只要还有数据，下次就仍可读」不同。只收到消息、不 `recv`，连接看起来永久沉默。`FD_WRITE` 在从「不可写」变成「可写」时通知一次，发送缓冲再次有空间才再来。第一次建立连接后也会有一次可写通知。不要在 `FD_WRITE` 里无条件 `send` 空业务数据，否则会和「可写边沿」搅在一起。

`WSAEventSelect` 的通知规则与之相同，等待对象换成事件。`WSAWaitForMultipleEvents` 一次最多 64 个。更多连接就要分组，复杂度已经接近多路复用，吞吐却不如完成端口。处理前用 `WSAEnumNetworkEvents` 看是哪一种网络事件，并清掉事件，否则 `Wait` 会立刻返回。

这两种就绪模型和重叠 I/O 不要挂在同一个套接字上。

## 非阻塞但不用完成端口

`ioctlsocket(FIONBIO)` 之后，`recv` 没有数据返回 `WSAEWOULDBLOCK`（10035）。这只表示「现在没有」，不是掉线。用 `while` 空转会把一个核打满。非阻塞必须配 `select`、事件或完成端口。

非阻塞 `connect` 返回 `WSAEWOULDBLOCK` 是正常的。等可写之后用 `getsockopt(SO_ERROR)` 看是不是 0。可写不等于成功，拒绝和超时都在 `SO_ERROR` 里。

## 面试题

**Q：为什么 Windows 服务很少用 select？**  
答：默认 64 个套接字，每次还要全量传入、返回后线性扫描。连接上去以后用重叠 I/O 和完成端口。

**Q：WSAEWOULDBLOCK 要不要当错误重连？**  
答：不要。它表示非阻塞操作此刻不能完成。继续等就绪事件。

**Q：收到 FD_READ 却只读了一次，为什么后来没有新消息？**  
答：没把这次 `recv` 做到 `WSAEWOULDBLOCK`。这种模型要在处理消息时把当前可读的数据读完，才会重新武装下一次通知。
