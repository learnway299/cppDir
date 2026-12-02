# 10 - 跨平台网络库面试题

libcurl 的追问在 [libcurl/09-interview-qa.md](libcurl/09-interview-qa.md)。这里只保留选型。

**Q1：跨平台 HTTP 客户端怎么选？**  
答：没有 Qt 时用 libcurl。进程已经由 Qt 事件循环驱动，用 QNetworkAccessManager。长连接自研协议用 Asio，HTTP/WebSocket 再加 Beast。cpr 仍是 libcurl。

**Q2：CURLE_OK 和 HTTP 200 的差别？**  
答：前者是库完成了传输。状态码要 `CURLINFO_RESPONSE_CODE`。404 也可以是 CURLE_OK。

**Q3：easy 句柄能跨线程吗？**  
答：不能。一个线程使用，或只把 multi 放在一个线程里驱动。跨线程共享 DNS 和 TLS 会话用 share，并自己加锁。

**Q4：为什么官方 curl 能访问、链进去的 libcurl 不能？**  
答：TLS 后端不同，CA 来自系统证书库或 CA 文件。用 `curl_version` 对比。

**Q5：libcurl 从哪一版起有 WebSocket？**  
答：7.86 的 `curl_ws_send` / `curl_ws_recv`。要核对运行时的 DLL，不只是头文件。

**Q6：RESUME_FROM_LARGE 之后为什么文件损坏？**  
答：服务器回了 200 全量正文，写回调把它追加到了半截文件。206 才追加。

**Q7：io_context::run 立刻返回？**  
答：没有未完成操作，也没有 work guard。

**Q8：同一 socket 上重叠的 async_write？**  
答：不允许。用 strand 和发送队列串行化。

**Q9：Beast 会不会自动处理重定向和 Cookie？**  
答：不会。它解析和收发 HTTP/WebSocket。这些策略在 libcurl 或 Qt 里，或自己写。

**Q10：Qt 收到 302 却没有跟过去？**  
答：默认手动重定向。要设 RedirectPolicy。同时不能只看 `NoError`。

**Q11：为什么浏览器走代理、Qt 不走？**  
答：manager 默认常常不用系统代理。要打开系统代理配置或显式设置。

**Q12：QNetworkAccessManager 放在没有事件循环的 std::thread？**  
答：信号不会被投递，请求像挂死。线程需要 `exec`，对象有线程亲和。

**Q13：cpr 算不算和 libcurl 并列的库？**  
答：不算。它是 easy 接口的 C++ 包装，TLS 和连接复用的能力取决于那份 libcurl。

**Q14：取消异步操作后能不能马上释放缓冲？**  
答：不能。完成处理函数还会以 `operation_aborted`、`HANDLE_CLOSING` 或 Qt 的 `finished` 再进来一次。
