# 02 - 架构

## 对象怎么套在一起

```
进程
  curl_global_init          初始化 TLS、套接字
  CURLSH  share             可选。DNS、TLS 会话、Cookie、连接
  CURLM   multi             连接缓存、socket/timer 回调、一组 easy
    CURL  easy              选项、回调、当前传输进行到哪一步
      connection            一条 TCP/QUIC。上面可能有多路 HTTP/2 流
        protocol handler    HTTP、FTP、SMTP……各自的请求和读取
```

一次 HTTP 请求在架构上是：easy 保存「要做什么」，multi 推动「做到哪了」，connection 持有套接字，HTTP 协议处理器负责请求行、头、正文和连接是否还能复用。

easy 加进 multi 之后，连接缓存以 **multi** 为准。多个 easy 挂在同一个 multi 上，才能共用已经建好的 TCP。easy 单独 `perform`、用完就 `cleanup`，缓存随句柄消失。

`curl_easy_duphandle` 复制选项，不复制连接、DNS 和 Cookie。`curl_easy_reset` 把选项恢复成默认，但**留下**活连接、DNS 缓存、TLS 会话缓存、Cookie 和已设置的 share。复用句柄时，reset 不会帮你「断开再来」；它只会清掉上一次的 URL 和回调设置。

## easy 是单传输的 multi

`curl_easy_perform` 的实现路径是：拿一个内部 multi，挂上这个 easy，循环「推进状态机 → 等待 socket 或超时」，直到进入完成。所以 easy 没有另一套传输。阻塞感来自这次循环不把控制权还给应用。

由此得到三个直接后果：

1. `perform` 返回之前，调用线程不能再去驱动别的连接。
2. 写回调、头回调、进度回调都发生在这个线程里，而且发生在 `perform` 的栈里面。回调里再调用 `curl_easy_perform` 会重入。
3. multi 接口要讲的状态机，就是 `perform` 已经在用的那一台。差别只是谁调用 `curl_multi_socket_action` 或 `curl_multi_perform`。

## 状态机在架构里的位置

每个 easy 在 multi 里有一个状态。不同小版本的枚举名会增减，阶段是稳定的：

| 阶段 | 状态机在做什么 | 阻塞点 |
|------|----------------|--------|
| 排队 | 连接数已经到上限，传输还没开始 | 等别的传输让出连接 |
| 解析 | 查 DNS，结果进 DNS 缓存 | 解析线程或 c-ares |
| 连接 | 非阻塞 `connect` | 套接字可写 |
| 隧道 | 经 HTTP 代理访问 HTTPS 时发 `CONNECT` | 代理返回 200 |
| 协议连接 | TLS 握手，ALPN 选择 h2 或 http/1.1 | TLS 后端要读或要写 |
| 发送 | 写出请求头和正文；可能先等 `100 Continue` | 套接字可写 |
| 传输 | 读响应头和正文，调用写回调 | 套接字可读 |
| 限速 | 达到 `MAX_RECV_SPEED` / `MAX_SEND_SPEED` | 定时器 |
| 收尾 | 决定这条连接放回缓存还是关闭 | 不再等网络 |
| 完成 | 结果放进完成队列，等 `curl_multi_info_read` | 等应用来取 |

`curl_multi_perform` 的返回值 `CURLM_OK` 只表示「调度器这次调用没坏」。某个传输失败，记录在那个 easy 的完成消息里，类型是 `CURLcode`。两套错误码不要混用。

完整的驱动方式在 [04-multi-state-machine.md](04-multi-state-machine.md)。

## 连接缓存

缓存的键不是「主机名字符串」这么简单。能放进同一个 bundle、从而复用的连接，要同时满足：协议、主机、端口、代理、以及影响 TLS 的那些选项（校验开关、客户端证书、HTTP 版本约束）。差一项就是另一条连接。

bundle 里每条 connection 要么正被某个传输占用，要么空闲。HTTP/1.1 上一条连接同时只服务一个传输。HTTP/2 上一条 connection 可以挂多个流，每个流对应一个 easy。

缓存有上限。`CURLOPT_MAXCONNECTS` 默认 5，超出时关掉最老的空闲连接。这是句柄内部的缓存大小，不是「同一主机最多 6 条」那种浏览器限制。并行上限要另外用 `CURLMOPT_MAX_HOST_CONNECTIONS` 和 `CURLMOPT_MAX_TOTAL_CONNECTIONS`。详见 [05-connection-dns-http.md](05-connection-dns-http.md)。

空闲连接还会变陈旧。`CURLOPT_MAXAGE_CONN` 默认大约 118 秒，超过就不再拿去复用。中间设备往往更早丢掉空闲 TCP。复用失败时，库对幂等请求会换一条连接再试一次。

## 协议处理器

multi 的状态机与具体协议无关。HTTP、FTP、SMTP 各自注册一组操作：怎么发请求、怎么读响应、连接能不能放回缓存。所以同一个 multi 可以同时跑一个 HTTPS 和一个别的 scheme。

面试里把范围收在 HTTP 上即可。需要记住的结构是：重定向并不是「在回调里再 new 一个请求」，而是同一个 easy 在状态机里再进入一轮发送和传输，URL 换成 `Location`。跟随与否、方法和正文保不保留，是这个 easy 上的选项，见 [06-tls-proxy-auth.md](06-tls-proxy-auth.md)。

## 解析器

官方构建默认用**线程解析器**：DNS 在辅助线程里做，multi 线程还能推进其他传输。c-ares 是另一种异步实现，要在编译时链上。两者都会让 `features` 带上 `CURL_VERSION_ASYNCHDNS`。

没有这个能力时，解析退回阻塞的 `getaddrinfo`，整个 multi 在这一次解析期间停住。多线程再加上默认的信号超时，还会碰到 [08-threads-lifetime.md](08-threads-lifetime.md) 里的 `CURLOPT_NOSIGNAL`。

## 内存属于谁

libcurl 为了少一次拷贝，很多指针选项只保存指针：

| 选项 | 谁持有内存 | 要活到什么时候 |
|------|------------|----------------|
| `CURLOPT_HTTPHEADER` 的 `curl_slist` | 应用 | 这次 `perform` 结束。库不复制链表 |
| `CURLOPT_POSTFIELDS` | 应用 | 传输结束。需要库复制时用 `CURLOPT_COPYPOSTFIELDS` |
| `CURLOPT_ERRORBUFFER` | 应用，至少 `CURL_ERROR_SIZE`（256）字节 | 句柄还可能写它的整段时间 |
| 写回调看到的指针 | 库的接收缓冲 | 回调返回之后就失效。要留下就拷走 |

`curl_slist_free_all` 在传输还没结束时调用，是释放后使用。每个请求都 `append` 又不释放，是泄漏。

## 面试题

**Q：连接池在 easy 上还是在 multi 上？**  
答：单独使用的 easy 自带一份缓存。加进 multi 之后，缓存在 multi 上，同 multi 的其他 easy 可以复用。`easy_cleanup` 会关掉还挂在这个 easy 上的缓存。

**Q：reset 之后为什么还是复用了上一次的 TCP？**  
答：`curl_easy_reset` 清的是选项，留下活连接和 DNS。要新连接用 `CURLOPT_FRESH_CONNECT`，或 `cleanup` 再 `init`。

**Q：perform 返回 CURLM 的错误码吗？**  
答：不。`curl_easy_perform` 返回 `CURLcode`。`curl_multi_perform` 返回 `CURLMcode`。传输失败写在 `curl_multi_info_read` 的 `data.result` 里。
