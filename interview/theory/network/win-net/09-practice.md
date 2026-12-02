# 09 - 放进真实进程

## UI 进程

同步 `WinHttpSendRequest` 或阻塞 `recv` 放在窗口线程，界面在返回前不能拖动。两种做法：

- 工作线程里同步调用，结果用 `PostMessage` 回窗口。线程必须能被超时或关闭句柄打断。窗口销毁后不能再碰 HWND，工作线程要能发现窗口已经不在。
- Session 用异步标志，回调里只拷贝字节，再投递到窗口。上下文活到 `HANDLE_CLOSING`。

不要在窗口过程里等工作者，同时工作者用 `SendMessage` 等窗口过程。两条路互相等，就是死锁。`PostMessage` 才是通知，不是取返回值的手段。

一个进程一个 WinHTTP Session。按主机保留 Connection。不要把 `HINTERNET` 交到界面代码里。

## 服务进程

没有桌面，也没有「当前用户」的代理对话框。代理用显式配置或服务身份下真正可用的自动代理。客户端证书放在计算机存储，私钥 ACL 包含服务账号。自动登录不要设成 LOW 来凑合外网接口。

服务停止时要取消还在进行的请求。异步句柄可以关，然后等回调结束再退出线程。阻塞调用依赖超时。停止函数里无限等一个没有超时的 `ReceiveResponse`，服务控制管理器会认为进程无响应。

Winsock 侧对每个套接字 `CancelIoEx`，把完成包收完再释放缓冲。先 `closesocket` 并丢掉完成队列，是停机时的泄漏和偶发崩溃。

## 取消和半包

用户点取消时，已写进文件的长度要记下来，续传见 [01-range-download.md](../net-library-common/01-range-download.md)。取消之后那一次 `ReadData` 的缓冲仍要留到完成或 `HANDLE_CLOSING`。

自定义协议的半包留在连接对象里。`CancelIoEx` 的完成错误是 `ERROR_OPERATION_ABORTED`，在这条完成里释放 `OVERLAPPED`，不要在取消函数返回的下一行 `delete`。

幂等的 GET 可以再来。POST 取消时请求可能已经到达服务器。没有幂等键就不要自动再 POST 一次。

## 和跨平台边界

业务模块只依赖自己的 `HttpClient` 和 `TcpConnection`。Windows 后端是 WinHTTP 和 IOCP。接口上暴露取消、超时、状态码和已传输字节数。保护级别（校验、自动登录、重定向）放在后端配置里，不要让每个调用点各自 `SECURITY_FLAG_IGNORE_*`。

同一功能不要同时用 WinHTTP 和 libcurl 打同一台主机。证书存储和代理来源不同，排障时无法用一份日志解释。
