# 09 - libcurl 面试题

每题先给能说完的答案，再留一个追问里要展开的点。细节在 01 到 08。

**Q1：libcurl 处在哪一层？**  
答：客户端传输库。它做 URL、DNS、TCP/QUIC、代理、TLS 和 HTTP 语义，正文交给回调。它不是 HTTP 服务器，也不执行 PAC。  
追问：和 WinHTTP 怎么选？Windows 服务可以只写 WinHTTP。三端一份代码用 libcurl，代理脚本要自己算好再设 `CURLOPT_PROXY`。

**Q2：easy 和 multi 的关系？**  
答：multi 是状态机调度器。`curl_easy_perform` 是内部挂一个 easy 的阻塞 multi。嵌事件循环用 `SOCKETFUNCTION` 和 `TIMERFUNCTION`。  
追问：`CURLM_OK` 是不是 HTTP 成功？不是。传输结果在 `info_read` 的 `data.result`，HTTP 状态还要 `CURLINFO_RESPONSE_CODE`。

**Q3：为什么必须复用句柄？**  
答：连接缓存、DNS 缓存、TLS 会话在 easy 或 multi 上。`cleanup` 就全部关掉。多个 easy 要共享 TCP，得挂在同一个 multi 上。  
追问：`curl_easy_reset` 会断开连接吗？不会。它清选项，留下连接和 DNS。

**Q4：写回调的契约？**  
答：可能多次调用，每次最多约 16KB，返回值必须等于本次字节数，指针在返回后失效。短返回值是 `CURLE_WRITE_ERROR`。  
追问：看到的正文是不是线上的字节？开了 `ACCEPT_ENCODING` 之后是解码后的。`Content-Length` 可能是压缩长度。

**Q5：默认超时是多少？**  
答：总超时默认 0，表示一直等。连接超时默认 300 秒。卡死的连接用低速限制。大文件不要只靠一个很短的总超时。  
追问：用 socket 接口时超时不生效？定时器回调到期后要用 `CURL_SOCKET_TIMEOUT` 调用 `socket_action`。库没有自己的计时线程。

**Q6：HTTP/2 为什么没有复用上？**  
答：多路复用发生在同一个 multi 上同时存在的多个 easy 之间，并且 ALPN 得到 h2。每个请求单独 `perform` 再销毁句柄，永远是一条新 TCP。`PIPEWAIT` 用来搭上正在建立的那条 h2。  
追问：和 HTTP/1.1 管道化的差别？管道化已在 7.65.0 移除。h2 是交错的流。h2 仍共享一条 TCP 的丢包；h3 才换 QUIC。很多构建没有 HTTP/3。

**Q7：校验能关到什么程度？**  
答：`VERIFYPEER` 管证书链，`VERIFYHOST` 用 2 管主机名。两层都开才是默认保护级别。`VERIFYHOST` 的 1 在现行版本里会设置失败。  
追问：curl.exe 能访问、程序不能？对比 `ssl_version`。Schannel 用系统证书库并做吊销检查，OpenSSL 构建要自己的 CA 包。不要用关掉校验来对齐两边。

**Q8：代理和 401、407？**  
答：库不跑 PAC，只认 `CURLOPT_PROXY` 和环境变量里的小写 `http_proxy`。407 用代理账号，401 用源站认证。SOCKS5 要主机名那一种才在代理侧解析，避免本机 DNS。  
追问：HTTPS 经 HTTP 代理时对端看到什么？代理只处理 `CONNECT`，TLS 在隧道里做到源站。代理自己的证书用另一组 PROXY_CA 选项。

**Q9：重定向会怎样改请求？**  
答：默认不跟随。跟随之后 301/302/303 把 POST 改成 GET，307/308 保留方法和正文。凭据默认不带到另一台主机。重定向的 scheme 用 `REDIR_PROTOCOLS_STR` 限制。  
追问：为什么上传接口在 302 之后变成了 GET？因为没设 `POSTREDIR`。

**Q10：断点下载库帮你做了哪一半？**  
答：`RESUME_FROM_LARGE` 只负责加上 `Range`。206 才可以追加。200 的正文仍会进入写回调。416 是 `CURLE_RANGE_ERROR`。超过 2GB 不能用 32 位的 `RESUME_FROM`。  
追问：上传呢？重试用 `SEEKFUNCTION` 把文件拨回偏移。服务器认不认这个偏移，看它的响应，不看本地 seek 是否成功。

**Q11：WebSocket 怎么启用？**  
答：运行时版本不低于 7.86.0，URL 用 `ws` 或 `wss`，`CONNECT_ONLY` 设为 2，`perform` 成功后再 `curl_ws_recv` / `curl_ws_send`。`CURLE_AGAIN` 表示现在没有数据。分片看 `CURLWS_CONT`。  
追问：1 和 2 的差别？1 在 TCP/TLS 后就返回，没有升级。101 之前的失败按 HTTP 状态码排。

**Q12：多线程怎么用才对？**  
答：一个线程拥有 multi 和它的 easy。跨线程只共享带锁的 DNS 和 TLS 会话。`NOSIGNAL` 设为 1。取消用原子标志加进度回调，或在驱动线程里摘句柄。  
追问：7.84 之前还要注意什么？`curl_global_init` 不是线程安全的，要在起线程之前调用一次。

**Q13：连接数默认是浏览器那种每主机 6 条吗？**  
答：不是。缓存上限 `MAXCONNECTS` 默认 5。每主机并行和总并行的 multi 选项默认不限制。HTTP/1.1 的并行度等于你允许的连接数。  
追问：空闲连接偶发第一次失败？中间设备拆了映射。幂等 GET 会换连接重试。把 `MAXAGE_CONN` 降到低于 NAT 超时，或做协议层 upkeep。

**Q14：cpr 能避开这些限制吗？**  
答：不能。它是 easy 接口的 C++ 包装。TLS 后端、超时默认值和连接缓存的规则都来自那份 libcurl。`Get()` 这种用完即弃的调用不会留下连接。
