# 10 - 调试与优化

## 先分层

| 现象 | 先看 |
|------|------|
| 域名失败 | Winsock 的解析错误，或 WinHTTP 停在 `RESOLVING_NAME`。`nslookup` 对照。PAC 失败也在这一段 |
| TCP 失败 | 10061 拒绝、10060 超时。`Test-NetConnection`、`netstat -ano` |
| TLS 失败 | `SECURE_FAILURE` 的状态位，而不是一个笼统的 SSL 错误。对照浏览器和 `curl.exe -v` |
| HTTP 4xx/5xx | 状态码和 `Via`。407 是代理，401 是源站 |
| 只有本程序失败 | 代理来源、计算机存储还是用户存储、是不是同步调用把 UI 卡成了「没响应」 |
| 升级 WebSocket 失败 | 状态码是不是 101 |

`netsh winhttp show proxy` 看的是 WinHTTP 自己的代理设置，不等于当前用户在设置界面里填的那一份。服务走错代理时，这两处经常不一致。

Wireshark 能证明 SYN 有没有离开机器。HTTPS 看不到明文是正常的。要看头，用 curl 的 `-v` 或 WinHTTP 跟踪日志。不要为了看包把 `SECURITY_FLAG_IGNORE_*` 留在发布配置里。

跟踪日志里能看到代理 URL、解析和连接分段。对比同一 URL 的 curl。curl 若是 Schannel 构建，证书库才和 WinHTTP 接近；OpenSSL 构建的 curl 能通，不能证明 WinHTTP 的根证书没问题。

## 优化

**复用。** 进程级 Session，按主机保留 Connection，请求结束只关 Request。抓包里后续请求不再有完整 TLS 握手，才算复用上了。

**并发上限。** 默认可对单服务器开很多连接。线程池同步下载要设 `WINHTTP_OPTION_MAX_CONNS_PER_SERVER`。HTTP/2 打开后，并行度来自流而不是更多 TCP。

**读写大小。** `ReadData` 用几十 KB 循环。不要按声称的 `Content-Length` 一次分配。

**IOCP。** 线程数保持在核数附近。缓冲和 `OVERLAPPED` 做池，但池的归还必须发生在完成处理之后。立刻成功的 `WSARecv` 不要就地处理再等完成包，否则池里的同一块会被两次归还。

**Nagle。** 只有交互式小包才关 `TCP_NODELAY`。下载和日志批量发送不要关。

**超时。** 四段超时分开配置。接收超时不是总下载时限。总时限用计时器关闭句柄。解析超时要给 PAC 留余地。

**双栈。** Windows 上 `IPV6_V6ONLY` 默认开启。只绑 IPv6 时，IPv4 客户端会被拒绝，看起来像「服务没启动」。

## 面试题

**Q：怎样证明慢在代理而不是源站？**  
答：一次不走代理，一次走明确的代理地址，比较 `CONNECTING_TO_SERVER` 之前的耗时。日志里的代理主机和业务主机不是同一个。407 只来自代理。
