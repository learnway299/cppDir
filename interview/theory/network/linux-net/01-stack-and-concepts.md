# 01 - 分层

## 概念

| 层 | 谁 | 不负责什么 |
|----|----|------------|
| 系统调用 | 内核里的套接字、TCP、epoll | 不解析 HTTP，不完成 TLS |
| glibc | `socket`、`getaddrinfo`、`epoll_wait` 的用户态入口 | 不是另一套网络栈，也不是连接池 |
| OpenSSL / GnuTLS | 在已连接的 fd 上做 TLS | 默认甚至不替你做证书校验，见保护级别那一篇 |
| libcurl、Qt、Beast | HTTP 和 WebSocket | 不是内核的一部分 |

面试被问「Linux 的 WinHTTP」时，答案是没有。发 HTTPS 的工程选择是 libcurl，或进程里已经在用的 Qt / Beast。直接用 OpenSSL 写 HTTP，只适合在考 TLS 状态机，或嵌入式不能链 curl 的时候。

WebSocket 同样没有系统调用。升级和帧在用户态库里完成，底下仍是套接字加可选的 TLS。

DNS 可能是 glibc 读 `/etc/resolv.conf`，也可能是本机的解析服务。它仍只返回地址。解析成功不等于 TCP 端口开着，也不等于证书正确。

容器和宿主机各有网络命名空间。宿主机上 `curl` 通、容器里不通，先看这个容器的路由和 DNS，而不是先改 OpenSSL 选项。

## 和另外两端的默认值

`IPV6_V6ONLY` 在 Linux 上默认关闭：监听 `::` 可以接受 IPv4 映射连接。Windows 默认打开。移植监听代码要显式设置。

写已关闭的套接字，Linux 上用 `MSG_NOSIGNAL`，或忽略 `SIGPIPE`。macOS 用 `SO_NOSIGPIPE`。不处理时，进程会因为 `SIGPIPE` 退出。

## 面试题

**Q：glibc 算网络库吗？**  
答：它提供 POSIX API 和解析器入口，不提供 HTTP 客户端，也不提供完成端口。业务选型要再说 libcurl，或自研协议用 epoll。

**Q：为什么不能把 OpenSSL 的例子当成 HTTPS 客户端？**  
答：例子通常只演示握手。证书默认不校验，也没有重定向、连接池和代理。这些在 libcurl 里。
