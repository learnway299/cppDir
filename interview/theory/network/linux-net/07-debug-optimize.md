# 07 - 调试与优化

## 调试顺序

1. `getent hosts` 或在程序里打印 `getaddrinfo` 的结果，确认 IP。连错地址时，后面的证书错误是连带现象。
2. `ss -antp` 看是 `SYN-SENT`、`ESTAB`、`CLOSE-WAIT` 还是 `TIME-WAIT`。`CLOSE-WAIT` 看程序有没有 `close`。
3. `tcpdump host <ip>` 看 SYN 有没有出去、有没有 RST。
4. `openssl s_client -connect host:443 -servername host` 单独看证书、SNI 和协议版本。它默认的校验行为和你的进程不一定相同，以进程里的 `SSL_VERIFY_PEER` 为准。
5. `curl -v` 看 HTTP。curl 通而自写客户端不通，对比有没有打开校验、CA 路径和 SNI。
6. `strace -e trace=network -p` 看进程堵在 `connect`、`read` 还是 `epoll_wait`。

`SSLKEYLOGFILE` 可以让抓包解密 TLS。只在调试机上开。这个文件等于会话密钥。

错误队列和 `errno` 一起打。只打「SSL 失败」分不清 `WANT_READ`、主机名不匹配和系统的 `ECONNRESET`。

## 优化

边缘触发只有在读循环写对之后才有收益。否则用水平触发。写事件按需注册。

TLS 会话复用和 HTTP 连接复用是两层。只让 `SSL_CTX` 活得久、每个请求仍新建 TCP，握手的往返还在。HTTP 复用交给 libcurl 的连接缓存。

读写缓冲从 16–64 KB 做起点。过小则系统调用多，过大则并发连接时内存线性涨。长度头声明的帧如果超过上限，直接断开，不要按声明分配。

`TCP_NODELAY` 只给需要低延迟的小消息。文件传输保持 Nagle，或用更大的应用层缓冲一次写。

`TIME_WAIT` 多时合并请求、打开 keep-alive。`CLOSE_WAIT` 多时修关闭路径。不要用已经删除的 `tcp_tw_recycle`。

`TCP_USER_TIMEOUT` 配在「数据已经发出但 ACK 不回来」的链路上。空闲半开仍要 keepalive 或应用层心跳。

## 面试题

**Q：strace 显示堵在 read，tcpdump 没有新的包，说明什么？**  
答：对端没发数据。若业务认为已经超时，是应用层超时没接到这次 read 上。阻塞 read 不会因为你在另一个变量里记了截止时间就返回。改成非阻塞，用定时器关闭 fd。
