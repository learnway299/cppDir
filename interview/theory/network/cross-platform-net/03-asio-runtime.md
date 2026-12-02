# 03 - Asio 的运行时

## 概念

Boost.Asio（或独立版 Asio）是异步 I/O 运行时，不是 HTTP 库。HTTP 和 WebSocket 在它上面由 Beast 完成。自研的 TCP 协议也可以直接用 Asio，不再套 HTTP。

`io_context` 是队列加循环。`run` 在当前线程执行已经就绪的完成处理函数。队列里没有「工作」时 `run` 返回。只 `post` 过一次、又没有未完成的 socket 操作，循环会立刻退出，后面的定时器也没人跑。用 `executor_work_guard` 把 `run` 撑住，直到明确 `reset` 这个 guard。

## 线程模型

一个 `io_context` 可以只在一个线程 `run`，处理函数天然串行。也可以让线程池里每个线程都 `run`，这时处理函数会并行。

socket 不是线程安全的。同一条连接上不能有两个线程同时 `async_read`。做法是每条连接一个 **strand**：投递到 strand 的函数按顺序执行。锁也能用，但容易在处理函数里再去等锁，把池子堵死。

处理函数里禁止同步等待网络、磁盘或另一把要由本池子才能释放的锁。一个慢处理函数占住一个 `run` 线程。池子大小等于核数时，几个这样的函数就会让所有连接停住。

## 读写

`async_read_some` 返回已经就绪的任意一段。`async_read` 是组合操作，凑满你给的缓冲区才完成。TCP 没有消息边界，用长度头时，先读固定头，再按长度读正文。这两次都是异步的，中间不要阻塞。

同一条 socket 上，前一个 `async_read` 没完成就不能再发一个。写也一样：`async_write` 未完成时再写，行为是未定义的。应用自己排队，前一个写的完成处理函数里再发队列中的下一个。

`async_connect` 配合解析器的结果列表，按地址依次尝试。不要在 `run` 线程里调用同步的 `resolve`。

## 取消和生命周期

超时用 `steady_timer`。到点后 `cancel` socket，未完成的读写以 `operation_aborted` 结束。这个错误表示你取消的，不是对端重置。对端重置是 `connection_reset`，正常关写端在读操作上常是 `eof`。

取消不是「处理函数不会再来」。取消之后完成处理函数仍会跑一次。缓冲、`shared_ptr` 控制块要活到那一次。在 `cancel` 的下一行就 `delete` 连接对象，是释放后使用。

从别的线程关连接：把 `cancel` `post` 到这条连接的 strand 上，不要直接在随机线程里操作 socket。

`post` 保证排队。`dispatch` 在「已经跑在目标执行器上」时会就地调用，处理函数里 `dispatch` 同一条链可能重入，把状态机写乱。

## 面试题

**Q：run 为什么马上返回？**  
答：没有未完成的异步操作，也没有 work guard。循环认为无事可做。

**Q：两个线程同时给一个 socket 发 async_write 会怎样？**  
答：未定义。写必须串行，用 strand 加应用层发送队列。

**Q：operation_aborted 要不要当掉线重连？**  
答：这是本地取消。重连与否看是谁取消的。对端断开看 eof 或 connection_reset。
