# 03 - 重叠 I/O 与完成端口

## 概念

重叠 I/O 把「发起读」和「读完成」拆开。`WSARecv` 若返回 `SOCKET_ERROR` 且 `WSAGetLastError` 为 `WSA_IO_PENDING`，操作已挂上，不是失败。完成后系统把结果放进完成端口。工作线程用 `GetQueuedCompletionStatus` 取走三样东西：传输字节数、完成键、`OVERLAPPED` 指针。

这是**完成**通知，不是 kqueue/epoll 的「现在可读」。字节已经写进你提交的那块缓冲。Asio 在 Windows 上最终也走这条路径。

## 架构

```
CreateIoCompletionPort(INVALID_HANDLE_VALUE) 创建端口
把已连接 socket 关联进去，完成键通常是连接对象
预先投递 WSARecv / AcceptEx
工作线程阻塞在 GetQueuedCompletionStatus
用 OVERLAPPED 找到这次 I/O 的缓冲，处理完再投递下一次
```

关联调用是 `CreateIoCompletionPort((HANDLE)socket, port, completionKey, 0)`。最后一个参数是同时允许运行的线程数，0 表示按处理器数量。把它设得很大，完成一到所有线程都会来抢同一把连接锁。

两类用户数据不要混：

| 数据 | 寿命 | 放什么 |
|------|------|--------|
| 每个连接 | 连接活着就在 | socket、对端地址、已收半包、写队列 |
| 每次 I/O | 从投递到完成包被处理完 | `OVERLAPPED`、这块缓冲、是读还是写 |

`OVERLAPPED` 必须活到完成处理函数结束。放在栈上、函数返回后操作仍未完成，完成时会写已释放的栈。缓冲同一条规则：完成前不能复用，不能放回池。

## 立刻完成也会进端口

套接字已经关联到完成端口时，`WSARecv` 即使返回 0（立刻成功），**默认仍会投递一个完成包**。若返回 0 时就地处理缓冲，完成线程又处理一次，同一块数据会被提交两遍，下一次投递也会重叠。

两条路只选一条：

- 无论返回 0 还是 `WSA_IO_PENDING`，都只在完成包里处理。返回 0 时什么也不做。
- 或对套接字 `SetFileCompletionNotificationModes(FILE_SKIP_COMPLETION_PORT_ON_SUCCESS)`，返回 0 就地处理，只有 `PENDING` 才等端口。失败的完成包仍然会来。

`GetQueuedCompletionStatus` 返回 FALSE 时看 `OVERLAPPED`：空指针且不是超时，才是端口本身坏了或句柄关了。非空则是**这一次 I/O** 失败，错误在 `GetLastError`。`CancelIoEx` 之后会看到 `ERROR_OPERATION_ABORTED`。对端重置常见 `ERROR_NETNAME_DELETED` 或 `ERROR_CONNECTION_ABORTED`。不能因为一次 FALSE 就退出整个工作线程。

读操作字节数为 0 且没有错误，表示对端正常关闭写端。从连接表摘掉，取消还挂着的写，等那些完成包再释放连接对象。

## 读写顺序

一条连接上可以同时挂一个读和一个写。多个 `WSASend` 同时打到同一 socket，完成顺序不保证等于提交顺序，业务帧会交错。写方向排队：没有未完成的写时才投递下一块。

读通常保持**一个**未完成的 `WSARecv`。完成里把字节放进连接的组帧缓冲，再立刻投递下一次。中间空档里到达的数据会留在内核缓冲，但应用的状态机已经假设「总有一次读挂着」。退出路径必须把这一次取消掉并等到完成。

工作线程里不要做磁盘和数据库。完成包只负责把字节搬走、再投递。慢处理占住线程，端口里的其他连接一起停。线程数按核数，而不是按连接数。

## AcceptEx 与 ConnectEx

这两个函数不在 `ws2_32` 的导入表里，用 `WSAIoctl(SIO_GET_EXTENSION_FUNCTION_POINTER)` 取出。

`AcceptEx` 预先投递若干接受操作。每个操作自带一个已创建、但尚未连接的套接字，以及一块缓冲。完成时缓冲前部可能带首包数据，本地地址和对端地址用 `GetAcceptExSockaddrs` 取出。随后 `setsockopt(SO_UPDATE_ACCEPT_CONTEXT)` 把监听套接字填进接受套接字，否则 `getpeername` 和部分选项不正常。接受套接字要单独关联到完成端口，监听套接字的关联不会继承过去。

预先投递的数量就是并发接入的窗口。用尽又没人补投，新连接停在内核队列里，客户端看到超时，工作线程却很闲。

`ConnectEx` 之前套接字必须先 `bind`（可以绑 `INADDR_ANY` 和端口 0）。完成之前不能 `send`。成功后 `SO_UPDATE_CONNECT_CONTEXT`，再设置某些选项或查询地址。连接超时靠自己的计时器加 `CancelIoEx`，阻塞模型的 `SO_SNDTIMEO` 在这里不起作用。

## 退出

对每个套接字 `CancelIoEx`，工作线程把取消完成包收完，连接对象在最后一次完成里释放，然后才 `closesocket`。先 `closesocket` 再丢掉完成包，缓冲无处归还。

叫醒阻塞在 `GetQueuedCompletionStatus` 的线程：向端口 `PostQueuedCompletionStatus` 一个约定的「停止」包（特殊完成键或特殊 `OVERLAPPED`）。停止包不是网络错误。

## 面试题

**Q：WSA_IO_PENDING 是失败吗？**  
答：不是。操作已提交，结果以后从完成端口来。缓冲和 `OVERLAPPED` 从这一刻起属于这次操作。

**Q：WSARecv 返回 0，还要等完成包吗？**  
答：默认要。立刻成功也会投递完成包。就地处理再等完成，会处理两次。要么只在完成包里处理，要么打开跳过成功完成通知的模式。

**Q：同一条连接能同时投递两个 WSASend 吗？**  
答：API 允许，完成顺序不保证是提交顺序。要保持消息顺序，就排队，一次只挂一个写。
