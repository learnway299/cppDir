# 08 - Linux 网络库面试题

**Q1：Linux 的系统 HTTP 库是什么？**  
答：没有。Socket 是 POSIX，TLS 常用 OpenSSL，HTTP 用 libcurl 或项目已有的 Qt / Beast。  
追问：OpenSSL 示例为什么谁都能连上？默认 `SSL_VERIFY_NONE`。要自己开 `SSL_VERIFY_PEER`、加载 CA，并用 `SSL_set1_host` 核对主机名。SNI 不是主机名校验。

**Q2：epoll 边缘触发的正确读法？**  
答：非阻塞，循环读到 `EAGAIN`。`accept` 同样循环。只读一次会丢掉后续通知。  
追问：和 IOCP 的差别？epoll 只通知可读，字节还在内核。IOCP 的完成包表示字节已经在你提交的缓冲里。

**Q3：水平触发一直唤醒同一个 fd？**  
答：还有数据没读完，或写事件一直注册着。读到空，或暂时去掉写兴趣。

**Q4：EINPROGRESS 之后如何确认连接成功？**  
答：等可写，读 `SO_ERROR`，为 0 才成功。然后才做 TLS。

**Q5：TIME_WAIT 和 CLOSE_WAIT？**  
答：`TIME_WAIT` 是主动关闭方的正常状态，短连接太多就复用。`CLOSE_WAIT` 是对端已经关了，本端还没 `close`，要修泄漏。

**Q6：SSL_ERROR_WANT_READ 和 WANT_WRITE？**  
答：保持同一个 SSL 对象，按错误等读或等写，然后重试刚才那次 `SSL_read` 或 `SSL_connect`。不要换成另一个函数，也不要新建 SSL。

**Q7：CA 校验通过还要做什么？**  
答：核对主机名，并发送 SNI。只做 SNI 仍会接受同一 CA 签给别的域名的证书。

**Q8：read 返回 0 和 ECONNRESET？**  
答：0 是正常关闭写端，走干净关闭。`ECONNRESET` 是 RST。`EPIPE` 是自己还在写一个已经关掉的套接字，同时还要防 `SIGPIPE`。

**Q9：EMFILE 时客户端超时，旧连接仍在？**  
答：进程 fd 用尽，`accept` 失败。查 `ulimit` 和没关的 fd。`CLOSE_WAIT` 多就是没关。

**Q10：select 为什么不用于高并发？**  
答：每次全量拷贝 fd 集合，还有 `FD_SETSIZE`。epoll 的兴趣列表在内核，`epoll_wait` 只返回就绪的那些。

**Q11：keepalive 能代替请求超时吗？**  
答：不能。keepalive 管空闲连接是否还活着，默认间隔很长。`TCP_USER_TIMEOUT` 管已发送未确认的数据。请求的总时限在应用自己的定时器里。
