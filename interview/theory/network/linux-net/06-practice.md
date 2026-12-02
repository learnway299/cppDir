# 06 - 放进进程

## 分层联调

先让明文 TCP 的 `connect` 和一行自定义帧走通，再套 TLS，再把 HTTP 交给 libcurl。三层同时写，失败时无法知道是 `ECONNREFUSED`、证书还是 404。

TLS 那一层先确认不是默认的 `SSL_VERIFY_NONE`。能握手不代表校验开着。

容器里在同一个网络命名空间用 `curl` 对照。宿主机通、容器不通，先看 DNS 配置和默认路由。

## 描述符和线程

每个连接一个线程会在几千连接时把栈耗尽。用 epoll，线程数接近核数。同一条连接只由一个线程读，避免字节交错。边缘触发时，读到 `EAGAIN` 发生在这个线程里，不要把「还没读完的 fd」交给别的线程。

`ulimit -n` 和 `fs.file-max` 都要大于连接数加日志、epoll、管道。耗尽时 `accept` 返回 `EMFILE`，新客户端超时，旧连接还活着。先看 `/proc/<pid>/fd`，不要先把超时改长。

`CLOSE_WAIT` 变多是没 `close`。`TIME_WAIT` 变多是短连接。处理不一样，见 [04-tcp-behavior.md](04-tcp-behavior.md)。

## 库的选择

业务 HTTP 不在这一目录实现。进程里已经有 Qt，就用 Qt Network。已有 Asio，就用 Beast。否则 libcurl。不要为了同一个主机再手写一份 OpenSSL HTTP。

自研协议才自己管 epoll 和帧。HTTP 的重定向、代理和连接池用 libcurl 已经做完的那份。

## 关闭

进程退出前对还在握手或传输的 `SSL` 做 `SSL_shutdown`，它也可能 `WANT_READ`。事件线程要能被 `eventfd` 叫醒并走完关闭，不能 `pthread_cancel` 停在系统调用里的线程然后泄漏 `SSL`。

fd 先从 epoll 删除再 `close`。关闭之后不要把这个号码留在连接对象里继续投递写队列。
