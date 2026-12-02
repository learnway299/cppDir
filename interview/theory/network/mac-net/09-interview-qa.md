# 09 - macOS 网络库面试题

**Q1：NSURLSession、Network.framework、BSD Socket 怎么分？**  
答：Session 是 HTTP 客户端。Network.framework 是连接和路径。BSD Socket 加 kqueue 是套接字就绪通知。  
追问：kqueue 和 IOCP？前者告诉你可读，还要 `read`。后者是重叠读已经写入你的缓冲。

**Q2：为什么必须 resume？**  
答：新建任务是挂起的。不 resume 就不会发 SYN，完成回调也不会来。

**Q3：delegate 队列上能更新 UI 吗？**  
答：不能。传 nil 时队列是库建的串行队列。派发到主队列。同步派发回正在等你的主队列会死锁。

**Q4：改了 configuration 为什么不生效？**  
答：Session 创建时复制配置。运行中修改原来的对象不会影响已创建的 Session。

**Q5：请求超时但文件还在下？**  
答：`timeoutIntervalForRequest` 管的是空闲间隔。一直有数据就不会触发。总时长看 resource timeout。

**Q6：resume data 是什么？**  
答：DownloadTask 的私有续传状态。不是 `Range` 头，不能拿去给 libcurl 或 WinHTTP。跨平台用字节偏移和 206。

**Q7：WebSocket 只收到一条？**  
答：receive 的 completion 只交付一条，必须再次挂接收。`send` 的 completion 也只说明栈收下了，不是对端业务已处理。

**Q8：waiting 和 failed？**  
答：waiting 是路径暂时不行，连接还在等。failed 是这次结束。界面不要把 waiting 显示成服务器挂了。

**Q9：default Session 多账号串了？**  
答：共享 Cookie 和磁盘缓存。按账号拆 Session 和存储，或禁用自动 Cookie 并忽略本地缓存。Safari 的登录态不是这份存储。

**Q10：curl 通、App 不通？**  
答：先看错误码。-1022 是 ATS，发生在 ClientHello 之前。证书失败在 `ServerTrust` 挑战里。再对系统代理。不要用放行所有信任来对齐 curl。

**Q11：后台下载完成后不再唤醒？**  
答：identifier 要稳定。事件处理完后，在主队列调用系统给的 completion handler。

**Q12：写已关闭的套接字进程退出？**  
答：`SIGPIPE`。macOS 上对套接字设置 `SO_NOSIGPIPE`，让它返回 `EPIPE`。
