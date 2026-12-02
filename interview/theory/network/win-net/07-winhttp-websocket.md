# 07 - WinHTTP 上的 WebSocket

## 概念

Windows 没有单独的 WebSocket 系统库。客户端是 WinHTTP 的升级：先发 HTTP，响应必须是 **101**，然后 `WinHttpWebSocketCompleteUpgrade` 得到新的 `HINTERNET`。帧格式见 [web-protocols-interview/05-websocket-protocol.md](../web-protocols-interview/05-websocket-protocol.md)。WinINet 没有这条路径。

## 顺序

1. Session 和 Connection 照常创建。异步与否仍由 Session 决定。
2. `WinHttpOpenRequest` 用 GET。HTTPS 仍带 `WINHTTP_FLAG_SECURE`。
3. `WinHttpSetOption(..., WINHTTP_OPTION_UPGRADE_TO_WEB_SOCKET)`。库会填 `Upgrade` 和相关头。
4. `WinHttpSendRequest` 和 `WinHttpReceiveResponse`。
5. 查询状态码。不是 101 就不要升级：401、302、407 或代理返回的 HTML 都还在 HTTP 层。
6. `WinHttpWebSocketCompleteUpgrade`。成功后 **关闭原来的 Request**。两个句柄同时用是未定义行为。之后的收发只用 WebSocket 句柄。
7. 接收要循环。一次完成不一定是一整条消息。
8. 结束用 `WinHttpWebSocketClose`，带关闭状态码和可选原因，再按关闭帧收完，最后关句柄。

代理必须允许 `CONNECT`（HTTPS）和 `Upgrade`。企业代理把升级换成 200 的拦截页时，状态码不是 101，升级函数会失败。先对同一 URL 看响应码，不要先改帧解析。

## 分片

`WinHttpWebSocketReceive` 的缓冲类型：

| 类型 | 含义 |
|------|------|
| `UTF8_MESSAGE` / `BINARY_MESSAGE` | 这一段就是完整消息，或分片的最后一段 |
| `UTF8_FRAGMENT` / `BINARY_FRAGMENT` | 还要继续收，才能拼成一条 |
| `CLOSE` | 对端开始关闭 |

异步 Session 上，调用返回只说明接收已提交。字节数和缓冲类型在完成回调里才有效，缓冲从提交活到那次完成。按片追加，直到类型不是 FRAGMENT，再交给业务。只处理第一次完成，长消息会被截断。

文本和二进制不要丢进同一个解析器。关闭帧不是业务消息，不要当成 UTF-8 去解析。

## 发送、心跳、关闭

同步句柄上不要两个线程同时 `Send` 和 `Receive`。异步路径保持一个未完成的接收，发送按完成顺序排队，和 IOCP 上一次只挂一个写是同一类约束。

`WinHttpWebSocketClose` 的状态码 1000 表示正常结束。调用之后还要再接收，直到看到关闭类型，然后 `WinHttpCloseHandle`。直接关句柄，对端看到的是 TCP 断开，重连逻辑会把它当成网络错误。

库可以处理协议层 Ping 的一部分。中间设备仍会因为没有业务数据而清连接。应用自己计时：多久没有完整消息就关闭并重连，重连要退避。失败回调里不要同步 tight loop 再 `SendRequest`。

## 面试题

**Q：升级失败但 TCP 是通的，怎么查？**  
答：把 HTTP 状态码打出来。不是 101 就还在 HTTP 层：认证、重定向或代理吃掉了 Upgrade。

**Q：CompleteUpgrade 之后旧的 Request 还要留着吗？**  
答：不要。升级成功就关闭 Request，只留 WebSocket 句柄。

**Q：为什么一条聊天消息只收到前几个字？**  
答：完成类型是 FRAGMENT，后面的片还没拼。要收到 MESSAGE 类型再交给界面。
