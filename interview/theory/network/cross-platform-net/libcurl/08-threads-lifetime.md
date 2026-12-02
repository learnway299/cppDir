# 08 - 线程、共享与生命周期

## 谁可以碰哪一个句柄

| 对象 | 规则 |
|------|------|
| easy | 同一时刻只由一个线程使用，包括 `setopt`、`perform`、`getinfo`、`pause` |
| multi | 只由驱动它的那个线程调用 `perform`、`socket_action`、`info_read`、`add`、`remove` |
| 回调 | 跑在驱动线程里，位于 `perform` 或 `socket_action` 的调用栈上 |
| share | 可以挂到多个线程的 easy 上，但必须提供加锁和解锁回调 |

从界面线程调用 `curl_easy_perform`，界面就停在这次传输上。正确的做法是一个网络线程驱动一个 multi，界面只投递「加入这个 easy」或「请取消」。投递用队列，由网络线程去 `add_handle`。不要把 easy 指针交给线程池里任意一个空闲线程各调一次 `perform`。

取消：界面线程把原子标志设上。进度回调（`NOPROGRESS` 为 0）看见标志就返回非 0，得到 `CURLE_ABORTED_BY_CALLBACK`。或者网络线程在 `socket_action` 之外 `remove_handle`。在写回调里 `remove_handle` 或 `cleanup` 会破坏状态机。

另一个线程在 `perform` 进行中调用 `curl_easy_getinfo` 同样不行。要进度，就在进度回调里拷贝数字，或等传输结束。

## 信号

`CURLOPT_NOSIGNAL` 默认是 0。没有异步 DNS 时，库可能用 `alarm` 这一类进程级信号给解析做超时。多线程程序里信号会打到错误的线程，表现为随机的崩溃或 `EINTR`。

凡是被多个线程链接的 libcurl，把 `NOSIGNAL` 设为 1。异步解析器（`CURL_VERSION_ASYNCHDNS`）下，DNS 不再依赖这个信号，但库仍建议多线程时打开 `NOSIGNAL`。打开之后，阻塞式 DNS 的超时不再靠信号，所以更应该确认构建里有异步解析，而不是退回 `getaddrinfo` 一直堵着。

## share 共享哪一层

```
curl_share_init
  → LOCKFUNC / UNLOCKFUNC
  → CURLSHOPT_SHARE：DNS、SSL_SESSION、COOKIE、CONNECT 按需打开
  → 每个 easy 上 CURLOPT_SHARE
```

锁回调会说明这次锁的是哪一类数据（DNS、Cookie 等）。用一把粗锁包住整个 share 最容易写对。不设锁就让两个线程同时 `perform` 共享的句柄，缓存会坏。

常见、也稳妥的共享是 **DNS** 和 **SSL_SESSION**：各线程少做解析和完整握手。Cookie 共享等于这些线程共用登录态，只有业务上确实是同一用户才开。

`CURL_LOCK_DATA_CONNECT` 能把连接缓存放进 share。同一条 TCP 仍不能被两个线程同时读写。多个传输真正并行，应放在**一个** multi、一个驱动线程里，而不是每个线程一个 easy 再共享连接。连接共享还要求这些 easy 不要再各自加进不同的 multi 去抢同一条连接。

share 的销毁在所有 easy 都不再引用它之后。

OpenSSL 1.1 之前需要应用设置加密库的锁；1.1 起 OpenSSL 自己处理。新代码若仍在初始化 OpenSSL 锁，先看链的是哪一版，避免和 libcurl 内部的初始化各做一遍。

## 销毁顺序

```
进行中的传输：取消，并等到完成消息或 perform 返回
  → remove_handle
  → easy_cleanup
  → multi_cleanup     此时才关闭空闲连接，并收回解析线程
  → share_cleanup
  → global_cleanup    此时进程里不能再有任何 curl 对象
```

在写回调里 `easy_cleanup`，返回到库里时句柄已经没了。`multi_cleanup` 时还有 easy 没摘下，那些 easy 不能再使用。`global_cleanup` 之后再 `easy_init`，行为是未定义的，除非再次 `global_init`。

`curl_global_init` 在 7.84.0 之前不是线程安全的。每个请求都 init/cleanup 全局状态，既慢也会和仍在进行的传输冲突。进程级一次即可。

## 默认值造成的线上问题

| 默认 | 现象 | 改什么 |
|------|------|--------|
| 总超时 0 | 对端黑洞时线程永远停在 `perform` | `TIMEOUT_MS`，或低速限制。大文件不要只用很短的总超时 |
| 连接超时默认 300 秒 | 路由黑洞时一个请求占着线程五分钟 | `CONNECTTIMEOUT_MS` 收到业务能接受的秒级 |
| `NOSIGNAL` 0 | 多线程随机信号问题 | 设为 1，并使用异步 DNS |
| 不跟随重定向 | 302 且正文为空，`CURLE_OK` | 按 [06-tls-proxy-auth.md](06-tls-proxy-auth.md) 打开跟随并限制协议 |
| `MAXCONNECTS` 5 | 连接刚进缓存就被关掉 | multi 上调高 |
| `Expect: 100-continue` | 每次上传多约 1 秒 | 加空的 `Expect:` 头 |
| User-Agent 是 `curl/版本` | 个别站点拒绝非浏览器 | 设成产品自己的 UA |
| 错误缓冲不自动清空 | 日志里的失败原因是上一次的 | `perform` 前把缓冲首字节写成 0 |

低速限制的含义是：连续 `LOW_SPEED_TIME` 秒内，速度都低于 `LOW_SPEED_LIMIT` 字节/秒，才超时。它适合「连接还在但不再有数据」。总超时适合「这一次最多花多久」，大文件会碰到它，即使数据一直在走。

## 超过 2GB

Windows 的 `long` 是 32 位。长度、偏移、`getinfo` 里不带 `_T` 的旧字段都会截断。使用 `curl_off_t` 和这些选项：

- `CURLOPT_INFILESIZE_LARGE`、`POSTFIELDSIZE_LARGE`
- `CURLOPT_RESUME_FROM_LARGE`
- `CURLINFO_SIZE_DOWNLOAD_T`、`CONTENT_LENGTH_DOWNLOAD_T`
- `CURLOPT_MAXFILESIZE_LARGE`

官方构建的 `curl_off_t` 是 64 位。自己编译时若关掉了大文件支持，这些 `_LARGE` 选项也救不了。日志里打一次 `sizeof(curl_off_t)` 就能确认。

## 版本和日志

进程启动时记录 `version`、`version_num`、`ssl_version`、`features`。现场的 DLL 和编译机的头文件不一致时，这行日志是第一依据。

`CURLOPT_DEBUGFUNCTION` 比 `VERBOSE` 更适合嵌进产品：`CURLINFO_TEXT` 是库的说明，`HEADER_IN` / `HEADER_OUT` 是明文头，`DATA_IN` / `DATA_OUT` 是明文正文，`SSL_DATA_*` 是加密前后的 TLS 记录。生产日志默认不要打开 `DATA` 和 `Authorization`、Cookie。排障包可以按开关打开头和 `TEXT`。

分阶段时间用来把「慢」落到 DNS、TCP、TLS 或首字节。对照 [09-debug-optimize.md](../09-debug-optimize.md)。

## 面试题

**Q：用锁把 easy 包起来，是不是就可以多线程 perform？**  
答：锁能避免同时进入，但回调仍在持锁的那个线程里。若回调再去等另一把要由别的线程释放、而那个线程又在等这把锁的资源，就死锁。设计目标是一个线程拥有句柄，而不是给句柄加锁后谁都能调用。

**Q：请求线程池里每个任务 easy_init / perform / cleanup，瓶颈在哪？**  
答：连接缓存随 cleanup 消失，HTTPS 每次完整握手。全局 init 若也放进任务，还会重复初始化。应使用长寿命的 multi，任务只负责把 easy 交进去。

**Q：为什么只有 Windows 上大文件续传会从文件中间一段开始错？**  
答：用了 32 位的 `RESUME_FROM` 或 `long` 长度，高 32 位被截掉。改成 `_LARGE` 和 `curl_off_t`。
