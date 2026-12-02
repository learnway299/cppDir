# 01 - 概念

## 它完成哪一段

libcurl 把一个 URL 变成一次传输：解析 URL、DNS、TCP 或 QUIC、代理隧道、TLS、HTTP 语义，再把正文交给回调。HTTP 语义包括重定向、认证质询、Cookie、内容编码、Range。应用不自己拼这些步骤。

它是 **C 库**，从 curl 命令行工具拆出来，两边共用同一套传输实现。C++ 工程直接调，或再包一层。cpr 的 `Session` 下面仍是 easy 句柄，能力不会超过链进去的那份 libcurl。

下面这些不在库里：

| 需要的能力 | 谁来做 |
|------------|--------|
| JSON、业务错误码 | 应用，在写回调或 `finished` 之后 |
| HTTP 服务端 | 另选库。libcurl 是客户端 |
| 系统 PAC / WPAD | Windows 上是 WinHTTP 的工作。libcurl 只接受已经算好的代理字符串 |
| 界面线程模型 | 应用。`curl_easy_perform` 会堵住调用它的线程 |
| 保证进程里只有一个连接池 | 应用要复用 multi 或 easy，库不会建进程级单例 |

和系统 API 的分工：POSIX Socket / Winsock 提供字节流，OpenSSL 提供记录层，libcurl 把它们收成「按 URL 传输」。Linux 上没有系统 HTTP 库，业务 HTTPS 的默认选择就是它。已有 Qt 事件循环时，界面请求可以用 `QNetworkAccessManager`，没有 Qt 时用 libcurl。

## 三种句柄

| 句柄 | 类型 | 一次做什么 |
|------|------|------------|
| easy | `CURL *` | 描述并执行**一次**传输。`curl_easy_perform` 阻塞到结束 |
| multi | `CURLM *` | 同时推进多个 easy。应用自己驱动，或把 socket 交给已有的 epoll / IOCP / kqueue |
| share | `CURLSH *` | 在句柄之间共享 DNS、TLS 会话、Cookie、连接缓存。跨线程时要配锁 |

easy 是面试里的最小单位。multi 是 easy 的调度器：`curl_easy_perform` 内部就是「只挂一个 easy 的 multi，然后阻塞等待」。先理解这句话，后面的状态机才对得上。

share 不是第四种传输方式。它只共享缓存。两个线程各跑各的 `perform`，又希望少做 DNS 和 TLS 握手时才用它。

还有一组 URL API（`curl_url`，7.62 起）只解析和改写 URL，不发起连接。它和传输句柄分开。重定向之后的最终 URL 用 `CURLINFO_EFFECTIVE_URL` 读，不必自己再解析一遍。

## 能力在编译期就定了

同一套 `curl_easy_setopt`，二进制里不一定有 HTTP/2、HTTP/3、某一款 TLS。HTTP/2 需要编译进 nghttp2，HTTP/3 需要 QUIC 后端，TLS 后端在编译时选定（OpenSSL、Schannel、GnuTLS、Secure Transport 等）。

运行时用 `curl_version_info(CURLVERSION_NOW)` 看三件事：

- `version_num`：编码是 `(major << 16) | (minor << 8) | patch`。7.86.0 就是 `0x075600`。头文件新、加载到的 DLL 旧时，以这个数为准。
- `ssl_version`：实际 TLS 后端的名字。
- `features`：是否带 `CURL_VERSION_HTTP2`、`CURL_VERSION_HTTP3`、`CURL_VERSION_ASYNCHDNS`、`CURL_VERSION_SSL`。`ASYNCHDNS` 只说明 DNS 不会把线程堵在 `getaddrinfo` 里，至于实现是线程解析器还是 c-ares，这个位区分不了。

`curl_version()` 打出来的一行字符串适合写进启动日志。官方 `curl.exe` 和进程里链的库经常不是同一次构建。

## 进程级初始化

`curl_global_init(CURL_GLOBAL_DEFAULT)` 准备 TLS 和（Windows 上）套接字库。在其他 curl 调用之前做一次。`curl_global_cleanup` 放在所有句柄销毁之后。

7.84.0 起 `curl_global_init` 本身是线程安全的（底层 TLS 库也要线程安全）。更早的版本必须在起线程之前、从主线程调用一次。把它放进每个请求的路径，会重复初始化，也会在旧版本上数据竞争。

## 几个默认值，概念层就要记住

这些默认值决定了「示例代码能跑、上线就挂」：

| 项 | 默认 | 含义 |
|----|------|------|
| `CURLOPT_TIMEOUT` | 0 | 整次传输**没有**总超时，对端不响应就一直等 |
| `CURLOPT_FOLLOWLOCATION` | 0 | 不跟随重定向 |
| `CURLOPT_SSL_VERIFYPEER` / `VERIFYHOST` | 开 | 校验证书链和主机名 |
| `CURLOPT_NOSIGNAL` | 0 | 允许库使用信号。多线程进程里应打开为 1 |
| `CURLOPT_MAXCONNECTS` | 5 | 这个句柄的连接缓存上限 |

超时和信号的细节在 [08-threads-lifetime.md](08-threads-lifetime.md)。校验级别在 [06-tls-proxy-auth.md](06-tls-proxy-auth.md)。

## 结果分两层

`CURLE_OK` 表示库把这次传输做完了。HTTP 404 同样可以是 `CURLE_OK`。状态码用 `CURLINFO_RESPONSE_CODE`。`CURLOPT_FAILONERROR` 把一部分 4xx/5xx 变成 `CURLE_HTTP_RETURNED_ERROR`，但 **200 和 206 都不会因此失败**，认证用的 401 中间响应也不该当成最终失败。业务判断以状态码为准。

## 面试题

**Q：libcurl 和 curl 命令是什么关系？**  
答：同一套传输实现。命令行是它的一个前端。查行为时可以用 `curl.exe -v` 对照，但要先确认两边的版本和 TLS 后端一致。

**Q：easy 和 multi 谁更底层？**  
答：multi 是调度器。easy 的阻塞 `perform` 是「单传输的 multi」。要嵌进已有事件循环，用 multi，而不是在 epoll 线程里 `perform`。

**Q：为什么头文件里有 WebSocket，运行却失败？**  
答：编译用的头比进程加载的 DLL 新。用 `version_num` 判断，7.86.0 之前没有 `curl_ws_recv`。
