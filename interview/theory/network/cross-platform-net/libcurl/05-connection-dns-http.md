# 05 - DNS、连接复用与 HTTP 版本

## DNS 缓存

解析结果放在 easy 或它所在的 multi 的 DNS 缓存里。默认保留 `CURLOPT_DNS_CACHE_TIMEOUT` 秒，默认 60。同一个主机在这一分钟里不会再次查询。

IP 已经变更、进程却还在连旧地址时，把这项调短，或用 `CURLOPT_RESOLVE` 放进一条 `host:port:ip`，也可以用 `-host:port` 删掉一条。只重启才恢复的故障，把 DNS 缓存和连接缓存一起算进去：缓存里的那条 TCP 还连着旧 IP，即使 DNS 已经更新。

Happy Eyeballs（RFC 8305）：同时有 A 和 AAAA 时，先尝试 IPv6，经过 `CURLOPT_HAPPY_EYEBALLS_TIMEOUT_MS`（默认 200 毫秒）再并行尝试 IPv4，谁先连上用谁。`CURLOPT_IPRESOLVE` 可以强制只用其中一种。IPv6 路由黑洞的环境里，这 200 毫秒就是每次新建连接的额外成本；路由正常时，它避免一个不可达的地址族把连接超时吃满。

解析失败是 `CURLE_COULDNT_RESOLVE_HOST`，还没到 TCP。日志里若没有对端 IP，先看这一段，而不是看证书。

## 一条连接能不能被下一个请求用

复用发生在「传输结束，协议处理器认为连接仍可用」的时候。HTTP/1.1 默认 keep-alive。响应带 `Connection: close`，或请求是 HTTP/1.0 且没有 keep-alive，这条连接用完就关。

能复用还要键一致：scheme、主机、端口、代理、用户名这一类身份，以及 TLS 相关选项。下面几项会迫使新连接：

| 选项 | 效果 |
|------|------|
| `CURLOPT_FRESH_CONNECT` | 这一次禁止复用 |
| `CURLOPT_FORBID_REUSE` | 这一次结束就关闭 |
| 换了客户端证书或校验开关 | 键不同，进另一个 bundle |
| NTLM / Negotiate | 认证绑在这条连接上，不能交给另一个身份 |

`CURLOPT_MAXCONNECTS` 默认 5，限制缓存里留下多少条。第 6 条空闲连接到来时，最老的空闲连接被关掉。高并发的 multi 要把这个值提高，否则刚放回缓存就被淘汰，HTTPS 仍在反复握手。

并行度是另外两个旋钮，默认 0 表示不额外限制：

- `CURLMOPT_MAX_HOST_CONNECTIONS`：同一主机同时多少条连接
- `CURLMOPT_MAX_TOTAL_CONNECTIONS`：这个 multi 一共多少条

HTTP/1.1 上一条连接同时只有一个响应，并行度等于连接数。把它设成几百，端口和内存先满。HTTP/2 用流来并行，连接数可以保持很小。

空闲太久：`CURLOPT_MAXAGE_CONN` 默认约 118 秒，更老的缓存项不再使用。NAT 若在 30 秒就拆掉映射，仍会碰到「第一次请求失败、立刻重试成功」。库对幂等的 GET 会在复用连接发送失败时换新连接再试。POST 不能靠这个自动重试，应用要有自己的幂等键。

长连接保活有两层。TCP keepalive 用 `CURLOPT_TCP_KEEPALIVE` 及空闲、间隔。HTTP/2 还可以 `CURLOPT_UPKEEP_INTERVAL_MS` 配合 `curl_easy_upkeep` 发协议层 ping。只开默认的 TCP keepalive，空闲阈值往往是小时级，短于中间设备。

## HTTP 版本怎么选

`CURLOPT_HTTP_VERSION`：

| 值 | 行为 |
|----|------|
| `CURL_HTTP_VERSION_NONE` | 库来选。HTTPS 且编译了 nghttp2 时，通过 ALPN 尝试 h2，失败则用 1.1 |
| `CURL_HTTP_VERSION_1_1` | 固定 1.1 |
| `CURL_HTTP_VERSION_2TLS` | 只在 TLS 上使用 h2 |
| `CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE` | 明文也直接用 h2c，对端必须同样预期，没有升级握手 |
| `CURL_HTTP_VERSION_3` / `3ONLY` | HTTP/3。前者允许退回，后者不退。二进制里要有 QUIC 后端 |

实际版本用 `CURLINFO_HTTP_VERSION` 读。编译选项开了，不代表这一次协商成功。

HTTP/2 的多路复用只出现在 **multi** 里：几个 easy 同时挂在同一个 multi 上，ALPN 得到 h2 之后，后到的传输可以作为新的流，而不是新的 TCP。`CURLOPT_PIPEWAIT` 让后到的请求稍等，搭上正在建立的那条 h2，避免同时撞出多条 TCP。

服务器的 `SETTINGS_MAX_CONCURRENT_STREAMS` 和 `CURLMOPT_MAX_CONCURRENT_STREAMS` 限制一条连接上的流数。流用尽且还允许更多连接时，库会再拨一条 TCP。

HTTP/1.1 的管道化（一个连接上同时塞进多个请求、按顺序收响应）已经在 7.65.0 移除。现在说 pipelining 就是过时文档。`PIPEWAIT` 服务的是 HTTP/2 复用，不是把管道化开回来。

HTTP/2 仍共享一条 TCP 的丢包恢复：一个流的丢包会拖住同一连接上的其他流。HTTP/3 换到 QUIC，流之间的丢包互不影响。很多发行版的 libcurl **没有**编进 HTTP/3。`CURL_VERSION_HTTP3` 不在 `features` 里时，把版本设成 3 也不会生效。

`Alt-Svc` 可以让后续请求改走 h3 或另一个端口。库要编译了相应支持，并用 `CURLOPT_ALTSVC` 给出缓存文件。第一次请求仍走原来的 URL。

## 压缩和长度

`CURLOPT_ACCEPT_ENCODING` 设成空字符串，表示「把库支持的编码都放进 `Accept-Encoding`，并自动解码」。写回调拿到的是解码后的正文。

这会影响断点。Range 作用在线上的那份表示上，gzip 之后字节偏移和原文偏移不是一回事。续传时用 `identity`，或不要一边解码一边按本地文件长度续。对照 [01-range-download.md](../../net-library-common/01-range-download.md)。

## 面试题

**Q：为什么复用句柄之后，延迟还是像每次都在握手？**  
答：先看是不是每次 `cleanup` 了 easy 或 multi。再看 `MAXCONNECTS` 是否仍是 5，把刚建好的连接淘汰了。最后看 TLS 选项或代理是不是每次不同，导致键不一致。

**Q：HTTP/2 开了，抓包仍是每请求一条 TCP？**  
答：每个请求单独 `easy_perform` 并在返回后销毁句柄，或者没有 `PIPEWAIT`、几个请求同时去连。多路复用要多个 easy 同时留在同一个 multi 上。

**Q：Happy Eyeballs 慢在哪？**  
答：IPv6 不可达时，要等默认 200 毫秒才启动 IPv4。这是连接阶段的固定成本，不是 DNS 超时。
