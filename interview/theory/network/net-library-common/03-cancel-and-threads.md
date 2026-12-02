# 03 - 取消与线程

## 取消之后还会再进一次回调

各库的取消都是「让未完成的操作结束」，不是把回调从队列里拿掉。

| 库 | 怎么取消 | 结束时长什么样 |
|----|----------|----------------|
| WinHTTP | 另一线程可以 `WinHttpCloseHandle` | 等到 `HANDLE_CLOSING` 再释放上下文 |
| libcurl easy | 进度回调里返回非 0，或只在驱动 multi 的那个线程上摘掉句柄 | `CURLE_ABORTED_BY_CALLBACK` 或这次 multi 消息结束 |
| Asio / Beast | 在 strand 上 `cancel` | 完成函数收到 `operation_aborted` |
| NSURLSession | `cancel`，下载可 `cancelByProducingResumeData` | `didCompleteWithError`，resume data 不是 Range 头 |
| Qt | 在 manager 所在线程 `abort` | `finished`，错误为 `OperationCanceledError` |

在取消的下一行释放缓冲区，完成回调仍会写入，这是释放后使用。对象的生命周期覆盖「最后一次回调」。

## 谁可以碰这个对象

libcurl 的 easy 句柄、Asio 的 socket、Qt 的 manager 都不是随便跨线程调用的。WinHTTP 允许用关闭句柄来打断，但读写仍然按它的回调线程来。

界面线程只负责点击。真正的 `abort`、`curl_multi_socket_action`、`io_context::run` 在网络线程。界面用队列把「请取消」投递过去。在回调里 `join` 网络线程，而回调就跑在网络线程上，会死锁。

Qt 若在界面线程嵌一个 `QEventLoop` 等待 `finished`，循环会处理新的点击和别的请求，槽重入。工作线程里同步等待可以，界面线程保持异步。

## 取消和业务状态

取消要把「写到一半的文件」标成未完成，不能当成配置已经更新。下载任务若还要续传，先记下已经落盘的长度，再取消在途的那一次读。

幂等的 GET 可以在取消后立刻重试。POST 取消时，请求可能已经到达服务器。没有幂等键就不要自动再 POST 一次，否则会下一单两次。

超时和用户取消在日志里分开。都记成「网络失败」时，无法判断该重试还是该停。

## 面试题

**Q：CloseHandle / abort / cancel 返回之后，为什么不能马上 delete 上下文？**  
答：完成通知还在路上。等到 HANDLE_CLOSING、operation_aborted 的处理函数或 Qt 的 finished。

**Q：两个线程同时 curl_easy_perform 同一个句柄？**  
答：不允许。句柄只属于驱动它的那个线程。
