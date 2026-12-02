# 04 - Beast 的 HTTP 与 WebSocket

## 位置

Beast 使用 Asio 的 socket 或 `ssl::stream`，自己做 HTTP 解析和 WebSocket 帧。它不提供 libcurl 那种重定向、Cookie 罐子和代理自动配置。这些要写，或只在你完全控制服务端协议时用 Beast。

TLS 时先在 `ssl::stream` 上完成客户端握手，再在同一条流上做 HTTP 或 WebSocket 握手。顺序反了，对端收到的是明文 HTTP 打进 TLS 端口。

## HTTP

请求和响应是带 body 类型的消息。`string_body` 适合小 JSON。文件用 `file_body`，避免整文件进内存。流式用 `buffer_body` 或自己写 body 类型。

读的一侧用 `flat_buffer` 加 `response_parser`。解析器要设 body 上限。不设上限时，一个声称超大 `Content-Length` 的响应会把进程内存打满。

`http::async_read` 在消息完整时完成。头先到、正文还在路上是解析器内部的事，完成处理函数里不要假设「只到了头」。写请求用 `http::async_write`，写也遵守 Asio 的「同一时间只有一个写」。

持久连接要看响应的 `keep_alive()`。对端带 `Connection: close` 时，这次读完必须丢掉 TCP，不能把下一条请求写进一个已经半关的套接字。HTTP/1.1 管道化（一个连接上同时飞多个请求）不要做，中间一个响应慢，后面的全部堵上，错误时也难以对齐。

状态码、`Range`、分块都在消息对象里，Beast 不会自动续传，也不会因为 4xx 抛异常。业务自己看 `result()`。

## WebSocket

`websocket::stream` 包在 TCP 或 SSL 流外面。`async_handshake` 发升级请求。失败时先看 HTTP 状态：401、302、407 都还在 HTTP 世界，不是帧错误。

握手成功后，读循环一次只挂一个 `async_read`。完成里看 `got_text` / `got_binary`，处理完再读。Beast 可以把分片帧组成完整消息，也可以让你自己看分片。默认按消息交付即可。

Ping 要回复 Pong。使用控制帧回调时，你接过了控制帧，就要自己回，或转给库的默认处理。只打印日志不回 Pong，对端会认为连接已死。

关闭走 `async_close`，等关闭握手的完成处理函数，再关底层 socket。直接关 TCP，对端看到的是异常断开。

空闲超时设在 WebSocket 流的 suggested timeout 上，或设在 `get_lowest_layer` 的定时器上。只给 TCP 设 `SO_RCVTIMEO` 不会取消已经挂起的 `async_read`。

## 面试题

**Q：Beast 和 libcurl 怎么选？**  
答：现成的 HTTP 客户端能力（代理、重定向、Cookie、断点）用 libcurl。已经在用 Asio、协议又是自己的或只是一个 WebSocket 服务，用 Beast。

**Q：WebSocket 握手失败，该看帧还是看 HTTP？**  
答：升级完成前都是 HTTP。先看状态码和 `Location`、代理 407。101 之后才是帧。

**Q：为什么读回调重入把缓冲写坏了？**  
答：完成处理函数里又发起了读，同时旧缓冲还在用。一条流上保持一个未完成的读，缓冲活到这次完成。
