# 01 - 三套 API 的位置

## 概念

Windows 没有叫 WebHTTP 的库。和 HTTP 对标的系统客户端是 **WinHTTP**（`winhttp.dll`）。TCP/UDP 的系统 API 是 **Winsock 2**（`ws2_32.dll`）。**WinINet**（`wininet.dll`）是更早的、跟着当前用户 Internet 设置走的 API。

```
业务代码
  ├─ WinHTTP          HTTP/HTTPS、代理（含 PAC）、证书、WebSocket 升级
  ├─ WinINet          旧桌面程序，共享用户的代理、缓存，可能弹出 UI
  └─ Winsock          自己的 TCP/UDP 帧
        └─ 系统 TCP/IP
```

一次 HTTPS 如果走 WinHTTP，应用看不到 `WSASend`。WinHTTP 内部仍使用套接字，但句柄类型是 `HINTERNET`，不是 `SOCKET`。不能 `closesocket`，也不能绑到完成端口上。要原始字节流就直接开 Winsock。

WebSocket 不是第三套 DLL。它是 WinHTTP 在 HTTP 101 之后交给 `HINTERNET` 的升级句柄。WinINet 没有对等接口。

## 怎么选

| 需求 | 用 |
|------|-----|
| 自定义二进制、游戏、长连接协议 | Winsock。连接一多用完成端口，不要一连接一线程 |
| 服务、计划任务、要可预期代理的 HTTP | WinHTTP |
| 必须和旧 IE 用户态完全一致的遗留界面 | WinINet，只维护 |
| Windows / macOS / Linux 同一套代码 | libcurl 或 Qt。WinHTTP 只作 Windows 后端 |

HTTP/2 仍是 WinHTTP 的选项（`WINHTTP_OPTION_ENABLE_HTTP_PROTOCOL` 加 `WINHTTP_PROTOCOL_FLAG_HTTP2`），不是另一个库。没打开时就是 HTTP/1.1。打开之后多路复用发生在 WinHTTP 内部，应用仍按请求句柄收发。

## 初始化与错误码

Winsock 在进程里调用 `WSAStartup(MAKEWORD(2, 2), ...)`，结束时 `WSACleanup`，次数配对。版本协商失败就不该继续 `socket`。WinHTTP **不要求**调用方先 `WSAStartup`。

两套错误码不通：

| API | 失败时看 |
|-----|----------|
| `socket` / `WSARecv` 的同步失败 | `WSAGetLastError`。`INVALID_SOCKET`、`SOCKET_ERROR` 只说明失败，码在后面 |
| 重叠 I/O 已经进完成端口 | 完成包里的错误，常见 `ERROR_OPERATION_ABORTED`、`ERROR_NETNAME_DELETED` |
| WinHTTP 同步调用 | `GetLastError`，码在 12000 段，例如客户端证书缺失是 `ERROR_WINHTTP_CLIENT_AUTH_CERT_NEEDED`（12044） |
| WinHTTP 异步 | 回调里的 `WINHTTP_ASYNC_RESULT`，同时有「哪一个 API 失败」和错误码 |

把 Winsock 的 10060 和 WinHTTP 的超时混成一个日志字段，排障时无法判断是 TCP 没连上还是 HTTP 层在等响应头。

## 句柄不是套接字

`SOCKET` 在 Windows 上是指针宽度的无符号整数，`INVALID_SOCKET` 是全 1 的位型。它可以被转换成 `HANDLE` 关联到完成端口，但很多内核对象 API 对它没有意义。`HINTERNET` 完全是另一套表。关闭函数、取消函数、能投递的操作都不通用。

Session、Connection、Request 三层是 WinHTTP 的架构，见 [05-winhttp-architecture.md](05-winhttp-architecture.md)。代理和证书能关到哪一层，见 [06-winhttp-proxy-auth-tls.md](06-winhttp-proxy-auth-tls.md)。

## 面试题

**Q：系统网络库是不是 WinHTTP？**  
答：WinHTTP 只覆盖 HTTP 客户端。传输层是 Winsock。WebSocket 是 WinHTTP 的升级，不是独立库。

**Q：能不能把 WinHTTP 的句柄当 SOCKET 用？**  
答：不能。类型、关闭函数和完成通知都不同。要原始字节流就直接开 Winsock。

**Q：服务里要不要先 WSAStartup 再调 WinHTTP？**  
答：WinHTTP 不依赖调用方的 `WSAStartup`。同一进程若另外使用了 Winsock，那部分自己配对初始化和清理。
