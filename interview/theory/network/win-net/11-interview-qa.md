# 11 - Windows 网络库面试题

每题先给能说完的答案。追问展开在对应篇里。

**Q1：Winsock、WinHTTP、WinINet 怎么分工？**  
答：Winsock 是 TCP/UDP。WinHTTP 是服务向的 HTTP/HTTPS，WebSocket 是它的升级。WinINet 跟着用户配置，还可能弹 UI，只适合旧的交互程序。  
追问：服务里 WinINet 为什么会挂死？没有 `NO_UI` 时可能在无人会话里等对话框，代理也可能是空的。

**Q2：IOCP 取到的是什么？**  
答：一次重叠操作的结果：字节数、完成键、`OVERLAPPED`。不是「套接字可读」。  
追问：`WSARecv` 返回 0 还要等完成包吗？默认要。就地处理再等完成会处理两次。

**Q3：WSA_IO_PENDING 之后缓冲能不能复用？**  
答：不能，直到对应的完成包被处理完。`CancelIoEx` 之后完成仍会来，错误是 `ERROR_OPERATION_ABORTED`。

**Q4：TCP 粘包怎么处理？**  
答：长度头或分隔符。半包留在连接对象里。长度要有上限。这不是 Winsock 的 bug。

**Q5：10060 和 10061？**  
答：10060 超时，更像丢包或防火墙。10061 端口明确拒绝，路由是通的。

**Q6：WinHTTP 异步的下一步谁来调用？**  
答：回调按状态推进一步。`SENDREQUEST_COMPLETE` 里 `ReceiveResponse`，头到了再 `ReadData`，读到 0 再关 Request。`HANDLE_CLOSING` 里释放上下文。  
追问：404 会不会变成 `REQUEST_ERROR`？不会。那是传输失败。404 在头里。

**Q7：401 和 407？**  
答：401 是源站，407 是代理。`WinHttpSetCredentials` 的目标不要设反。自动登录默认只对内网，不要用 LOW 扩到所有主机。

**Q8：证书忽略标志有什么问题？**  
答：它们按位关掉主机名、日期、根和用法。全忽略等于允许中间人。吊销失败和不受信任的根要分开看。

**Q9：WebSocket 升级成功的标志？**  
答：HTTP 101，然后 `CompleteUpgrade`，关闭旧 Request。接收要拼到非 FRAGMENT 为止。

**Q10：怎样确认连接真的复用了？**  
答：同一 Session、同一主机上连续请求，后续不再做完整 TLS 握手。每个请求都 `WinHttpOpen` 则每次都有握手。HTTP/2 是否生效看 `WINHTTP_OPTION_HTTP_PROTOCOL_USED`。

**Q11：Windows 上只监听 IPv6 通不了 IPv4？**  
答：`IPV6_V6ONLY` 默认是 1，和 Linux 相反。要双栈就显式关掉，或再听一个 IPv4 套接字。

**Q12：select 为什么不适合做服务？**  
答：默认 64 个套接字，每次全量扫描。Windows 上 `nfds` 参数还被忽略。高并发用完成端口。
