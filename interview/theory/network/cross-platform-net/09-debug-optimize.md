# 09 - 调试与优化

## 调试

libcurl 把 `CURLOPT_VERBOSE` 送到调试回调，不要直接打到 GUI 进程的标准输出。对照官方 `curl.exe -v`。两边一个成功一个失败时，比 TLS 后端、代理环境变量和 CA 路径。服务进程经常没有 `https_proxy`，而你在终端里导出过。

分阶段时间：`NAMELOOKUP`、`CONNECT`、`APPCONNECT`（TLS 完成）、`STARTTRANSFER`、`TOTAL`。慢在 `NAMELOOKUP` 是 DNS。`CONNECT` 到 `APPCONNECT` 之间长是 TLS 或对端证书校验。`STARTTRANSFER` 之后才是正文。

Qt 用日志规则打开 `qt.network.ssl`。Asio / Beast 在完成处理函数里记录 `error_code` 的值和类别，`operation_aborted`、`eof`、`connection_reset` 不要合成一个「网络错误」。

抓包只帮助确认 SYN 和 TLS ClientHello 有没有离开本机。HTTPS 的正文默认看不见。解密要用调试机上的密钥日志，不能开在用户版本里。

用户机器上的代理、DNS、防火墙，先按 [web-protocols-interview/08-network-troubleshooting.md](../web-protocols-interview/08-network-troubleshooting.md) 分层，再用 [库这一层的顺序](../net-library-common/05-troubleshooting.md)。

## 优化

连接复用是第一项。复用 easy 句柄或 multi，复用 Qt 的 manager，Beast 在 `keep_alive()` 为真时保留 socket。优化 socket 缓冲之前，先确认没有「每次请求新建栈对象」。

同一主机的并行下载：HTTP/1.1 下每条连接同时只跑一个响应，并行度等于连接数。HTTP/2 用一条连接上的多个流，减少握手和端口占用。libcurl 要 multi 加 HTTP/2。Qt 由后端协商。不要为了加速把连接数加到几百，端口和内存先耗尽。

DNS 缓存让短请求不再每次查询。主机的 IP 会变，缓存时间过长会打到已下线的地址。出现「只有重启进程才好」时，把这类缓存列进怀疑对象。

小请求密集时打开 TCP_NODELAY 的收益有限，库一般已经为 HTTP 处理过。先用分阶段时间证明慢在哪一段，再改选项。

`CURLOPT_SSL_VERIFYPEER` 关掉会让握手变快，也会让中间人变成「性能优化」。不能留在发布配置里。

## 面试题

**Q：日志里 TOTAL 很久，CONNECT 很短，说明什么？**  
答：TCP 已经连上。时间花在 TLS 之后，例如等响应头（服务端慢）或传正文。再看 `STARTTRANSFER` 把这两段分开。
