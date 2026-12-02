# 07 - 暂停、断点、WebSocket

## 暂停是状态机上的停靠

接收太快、应用来不及写磁盘时，在写回调里返回 `CURL_WRITEFUNC_PAUSE`，或在驱动线程上调用 `curl_easy_pause(easy, CURLPAUSE_RECV)`。发送侧用 `CURLPAUSE_SEND` 或读回调返回 `CURL_READFUNC_PAUSE`。`CURLPAUSE_ALL` 两边都停。`CURLPAUSE_CONT` 恢复。

暂停之后库不再从这路读，TCP 接收窗口最终变满，对端停发。状态机留在传输阶段，不进入完成。

恢复必须发生在驱动这个句柄的线程上。`pause(CONT)` 之后还要再推一次状态机（`curl_multi_socket_action` 或 `perform`），已经停在库缓冲里的数据才会继续进写回调。只改暂停标志、不再次进入 multi，传输看起来不再动，套接字上也没有新的事件。

回调栈里不要 `cleanup`。取消的安全时机是：进度回调返回非 0，或 `socket_action` 返回之后再 `remove_handle`。

## 下载续传库实际做了什么

`CURLOPT_RESUME_FROM_LARGE` 把起点设成字节偏移 `N`。对 HTTP，库的实现是加上 `Range: bytes=N-`，然后把响应正文原样送给写回调。

它不做的事：

- 不因为状态码是 200 就丢弃正文。200 表示服务器没按范围返回，正文是整文件。写回调若追加到本地半截文件上，文件损坏。
- 不因为 `FAILONERROR` 拒绝 200。那个选项只管一部分 4xx/5xx。
- 不核对 `If-Range`。ETag 要自己放进头里。

头回调里读到状态行不是 206，就返回非期望长度，让这次传输以写错误结束，或在应用里丢弃这一次正文并改为覆盖写。416 时库返回 `CURLE_RANGE_ERROR`：偏移已经越界。先比较本地长度和服务器长度，文件其实完整就停止，不要用同一偏移重试。

Windows 上 `long` 是 32 位。超过 2GB 必须用 `RESUME_FROM_LARGE` 和 `curl_off_t`。`RESUME_FROM` 会把高位截掉，请求范围变成一个小偏移，服务器按那个小范围返回，本地再按大文件去追加。

并行分段下载时，每一段是一次传输，带自己的 `bytes=start-end`，写到文件的绝对偏移。`RESUME_FROM_LARGE` 适合「从本地已有长度继续」这一种，不代替多段并发。

压缩打开时，回调字节和 Range 偏移不在同一表示上。续传请求不要同时用自动解压。原理见 [01-range-download.md](../../net-library-common/01-range-download.md)。

## 上传重绕

连接在正文发到一半时断了，库若重试，需要把输入拨回某个偏移，于是调用 `CURLOPT_SEEKFUNCTION`。函数语义与 `fseek` 相同：偏移、起点、用户指针。

没有这个回调，且数据又不能重读，结果是 `CURLE_SEND_FAIL_REWIND`。从管道或生成器读数据时，要么提供能回到偏移的实现，要么禁止这条传输自动重试。

`SEEKFUNCTION` 只负责客户端文件位置。服务器是否按 `Content-Range` 或分片 ID 写入，要看响应。只 seek、不看服务器确认的偏移，会覆盖远端已有数据。见 [02-upload-resume.md](../../net-library-common/02-upload-resume.md)。

表单上传用 7.56 起的 `curl_mime_*`。每个 part 可以是内存、文件或回调。旧的 `curl_formadd` 不要写进新代码。

## WebSocket

7.86.0 起才有 `curl_ws_send` / `curl_ws_recv`。用 `version_num >= 0x075600` 判断运行时的库，不要只看编译头。

用法是 URL 用 `ws://` 或 `wss://`，`CURLOPT_CONNECT_ONLY` 设为 `2`（1 只表示 TCP/TLS 连上就返回，2 才继续做 HTTP 升级）。然后 `curl_easy_perform`。返回 `CURLE_OK` 表示升级完成，连接留着，之后改用 `curl_ws_*`。升级失败时，`RESPONSE_CODE` 仍是 HTTP 的 401、302、407 等。在收到 101 之前都按 HTTP 排障。

`curl_ws_recv` 没有数据时返回 `CURLE_AGAIN`。帧标志：

| 标志 | 含义 |
|------|------|
| `CURLWS_TEXT` / `CURLWS_BINARY` | 消息类型 |
| `CURLWS_CONT` | 分片还没结束，要拼到下一帧之后再交给业务 |
| `CURLWS_CLOSE` | 对端关闭。应回关闭帧再销毁句柄 |
| `CURLWS_PING` / `CURLWS_PONG` | 控制帧 |

`curl_ws_meta` 给出这一帧还剩多少字节、标志和偏移。库在不同小版本里对 PING 的自动回复并不一致，应用应能自己回 PONG，并有应用层超时。只依赖 TCP keepalive 发现不了「套接字还在、对端已经不读」的情况。

这套实现没有浏览器那种完整的扩展协商。permessage-deflate 不能假设可用。需要扩展和成熟的心跳时，用 Beast 或 Qt，帧格式见 [05-websocket-protocol.md](../../web-protocols-interview/05-websocket-protocol.md)。

挂在 multi 上时，`curl_ws_recv` 仍要在驱动线程调用，并且套接字可读时才有数据。它不会自己起线程。`CURLE_AGAIN` 之后等下一次可读事件，而不是空转调用。

关闭要发送 `CURLWS_CLOSE`，读到对端的关闭帧，再 `cleanup`。直接 `cleanup` 对端看到的是 TCP 断开。

## 面试题

**Q：pause(CONT) 之后回调不再进来？**  
答：恢复之后还要再调用一次 `socket_action` 或 `perform`，停在库缓冲里的数据才会送出。并且这一次调用要在驱动线程上。

**Q：RESUME_FROM_LARGE 已设置，文件仍损坏？**  
答：服务器回了 200。库把全量正文交给写回调。206 才可以追加。416 是 `CURLE_RANGE_ERROR`，不要当成「再试一次同样的偏移」。

**Q：CONNECT_ONLY 设成 1，为什么没有 WebSocket？**  
答：1 在 TCP/TLS 建立后就返回，没有 HTTP 升级。WebSocket 用 2，并且版本不低于 7.86.0。
