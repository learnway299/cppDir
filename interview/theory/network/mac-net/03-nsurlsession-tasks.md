# 03 - NSURLSession 的任务模型

## 架构

`NSURLSessionConfiguration` 描述缓存、Cookie、蜂窝网络、超时、每个主机的连接上限。把它交给 `NSURLSession` 时，Session **复制**这份配置。之后再改原来的 configuration 对象，已经在跑的 Session 不会变。要新策略就新建 Session。

Session 是任务工厂和连接池。Task 才是一次传输。创建之后任务处于挂起，必须 `resume` 才会发 SYN。只创建不 `resume`，抓包里什么都没有，完成回调也不会来。

| 配置 | 磁盘缓存和 Cookie | 典型用途 |
|------|-------------------|----------|
| default | 持久存储，还可共用进程级 Cookie | 普通 API。多账号时不要无脑共用 |
| ephemeral | 只在内存，Session 释放就丢 | 不留登录态的请求 |
| background | 传输交给系统进程 | 文件上传下载，见传输篇 |

| 任务 | 数据放哪 |
|------|----------|
| DataTask | 内存。大文件会把进程顶掉 |
| UploadTask | 文件或流作为请求体 |
| DownloadTask | 临时文件，结束回调里再移动 |
| WebSocketTask | 一条一条的消息 |

`sharedSession` 使用共享的 Cookie 和缓存，并且没有 delegate。认证挑战、重定向决定、服务器信任都做不了自定义。需要这些回调时，自己创建带 delegate 的 Session。

## Delegate 队列

创建时传入 `delegateQueue`。传 `nil`，Session 建一个**串行**队列。传入并发队列，则回调可能重叠。更新 UI 必须再派发到主队列。

在回调里 `dispatch_sync` 到主队列，而主队列正在等这只回调（例如主线程用信号量等完成），就是死锁。主线程保持异步。要阻塞结果时，阻塞放在后台队列，不要嵌在主队列上。

带 completion handler 创建的任务，正文走 completion，不再走 `didReceiveData`。Session 级的认证挑战、重定向仍然可以进 delegate。需要「看到响应头再决定取消或改成下载」时，用 delegate 的 `didReceiveResponse`，返回允许、取消或变成下载。在这里看状态码，206 和 200 走不同的写文件路径。

## 状态与超时

任务会经过运行、取消、完成。`cancel` 之后仍会收到一次完成，错误是取消。用任务标识忽略迟到的成功，避免取消之后又把半截数据提交给界面。

`invalidateAndCancel` 取消所有任务并作废 Session，之后不能再 `dataTask`。`finishTasksAndInvalidate` 等已创建的任务结束再作废。用户退出登录用前者，并丢掉作废之后才到达的回调。只取消一次下载时，对那个 Task `cancel`，不要作废整个 Session。

`timeoutIntervalForRequest` 是两段数据之间允许的空闲，默认大约一分钟。大文件一直有字节进来，不会因为下了十分钟而触发它。整个资源的上限是 `timeoutIntervalForResource`，默认可以到数天。大文件要自己收紧资源超时，空闲超时则按业务的停顿容忍度。

`HTTPMaximumConnectionsPerHost` 在 HTTP/1.1 上限制并行连接，默认是个很小的个位数（文档里 macOS 常见为 6）。HTTP/2 协商成功后，多个任务复用更少的连接，这个数字不再等于 TCP 条数。每个请求 new 一个 Session，池是空的，HTTP/2 也复用不上。

`waitsForConnectivity` 打开时，暂时没有路径不会立刻失败，任务会等到网络回来。这和 `NWConnection` 的 `waiting` 是同一类产品行为，默认并不总是打开。没开时，断网就是一次完成回调里的错误，要自己重试。

## 重定向

delegate 的 `willPerformHTTPRedirection` 可以换请求或返回空表示拒绝。不实现时走默认跟随。上传的 POST 被 301/302/303 改成 GET 时，body 会丢。上传接口要在这个回调里规定是否跟随、是否保留方法。HTTPS 降到 HTTP 还会撞上 ATS。

## 面试题

**Q：completion 为什么不在主线程？**  
答：它跑在 Session 的 delegate 队列。传 nil 时那是库创建的串行队列。碰界面必须再派发。同步派发回正在等待的主队列会死锁。

**Q：任务创建了但没有包出去？**  
答：先看有没有 `resume`。其次看 ATS 是否在发之前就拒绝了明文 URL，那会在完成回调里失败，抓包没有 SYN。

**Q：改了 configuration 的超时为什么不生效？**  
答：Session 在创建时复制配置。要改的是创建之前的对象，或新建 Session。
