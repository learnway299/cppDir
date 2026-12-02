# 08 - 调试与优化

## 调试

| 手段 | 看什么 |
|------|--------|
| `curl -v` | 同一 URL 是否也失败。终端可能没走 GUI 代理，要显式加代理再比 |
| Console，`CFNETWORK_DIAGNOSTICS` | 加载系统走到代理、缓存还是 TLS |
| Instruments 的网络模板 | 重复请求、慢 DNS、是否协商了 HTTP/2 |
| `nettop` | 有没有连接、流量是否还在涨 |
| `tcpdump` | SYN 是否发出。HTTPS 没有明文是正常的 |
| `URLSessionTaskMetrics` | 解析、连接、TLS、首字节。慢在解析就不要去改 JSON |

错误先看域和码。-1022 是 ATS，发生在握手前。服务器信任在认证挑战里。取消是另一条错误。合成一个「网络失败」会让这三件事无法分开。

证书钉扎之后，Proxyman 一类工具会失败，因为它们的根不在钉扎集合里。这是钉扎生效。调试用单独开关，不要在信任回调里永久放行。

kqueue 卡住时看过滤器有没有 `EV_CLEAR`、读有没有做到 `EAGAIN`、写事件是不是忘了删除。`EV_EOF` 且 `data` 仍大于 0 时，先读完再关闭。

## 优化

一个 Session 上挂很多任务，让 HTTP/2 复用连接。每个请求 new 一个 Session，等于短连接，TLS 每次完整握手。

`HTTPMaximumConnectionsPerHost` 只在 HTTP/1.1 上大致等于并行 TCP 数。协商到 HTTP/2 之后，用任务指标确认版本，而不是把这个数调到几百。

大响应用 DownloadTask 写磁盘。DataTask 把全部字节放进内存，大文件会把进程杀掉。

缓存按接口设。静态资源可以用协议缓存，账户数据用忽略本地缓存。

WebSocket 的 receive 必须一直重新挂上。写过滤器只在有数据时注册。

后台传输不要拿来做小而频繁的 JSON。那是前台 DataTask 的工作。后台适合大文件，并且要处理唤醒和 completion handler。

## 面试题

**Q：curl 通、App 不通，第一步看什么？**  
答：完成回调的错误域。-1022 查 ATS。信任挑战查证书放在哪个钥匙串。两者都不是时，再对一下 GUI 代理和 curl 是否用了同一条代理。
