# 05 - OpenSSL 的状态机和校验级别

## 对象

`SSL_CTX` 是可复用的配置：CA、协议版本、校验回调、会话缓存。`SSL` 是一条连接。`SSL_set_fd` 把已经 `connect` 成功的 TCP fd 交进去。之后应用读的是 `SSL_read` 的明文，不是裸 `read`。

每个请求新建 `SSL_CTX` 等于不要会话复用，初始化也很贵。进程里保留上下文，每条连接只新建 `SSL`。

GnuTLS 的对象名字不同，结构一样：全局配置、每连接会话、底层发送函数。下面按 OpenSSL 说。业务上的 HTTPS 仍优先 libcurl，这一篇用来回答「裸库的握手和校验到底做了没有」。

## 默认不校验

`SSL_CTX_set_verify` 的默认模式是 **`SSL_VERIFY_NONE`**。不调用它，握手可以和任意证书完成，包括自签证书。libcurl 会替你打开校验。从网上的 OpenSSL 示例抄一个客户端，示例经常没打开。

保护级别要两层都做：

| 层 | 怎么打开 | 漏了会怎样 |
|----|----------|------------|
| 证书链 | `SSL_VERIFY_PEER`，并 `SSL_CTX_set_default_verify_paths` 或明确加载 CA | 任何证书都能握手 |
| 主机名 | `SSL_set1_host`（1.1.0 起），或校验参数里的主机名 | 同一 CA 签给别的域名的证书也能通过 |
| SNI | `SSL_set_tlsext_host_name` | 一台机器上多个证书时，对端可能给出错误的那张。SNI **不是**主机名校验 |

只做 SNI、不做 `SSL_set1_host`，是这道题最常见的漏法。链校验通过只说明签发者可信。

协议下限用 `SSL_CTX_set_min_proto_version(TLS1_2_VERSION)`。不要为了一台旧设备把整个上下文降到 TLS 1.0。

服务端才需要 `SSL_VERIFY_FAIL_IF_NO_PEER_CERT`。客户端漏写这一项没有关系，漏写 `SSL_VERIFY_PEER` 才有关系。

## WANT_READ 和 WANT_WRITE

非阻塞 fd 上，`SSL_connect`、`SSL_read`、`SSL_write` 都可能暂时完不成。返回值小于等于 0 时用 `SSL_get_error`，不要只看 `errno`。

| 错误 | 含义 |
|------|------|
| `SSL_ERROR_WANT_READ` | 需要更多入站记录。等可读，**用同一个 SSL 对象再调用刚才那个函数** |
| `SSL_ERROR_WANT_WRITE` | 握手或写需要先把数据送出去。等可写再调用同一个函数 |
| `SSL_ERROR_ZERO_RETURN` | 对端干净地关闭了 TLS |
| `SSL_ERROR_SYSCALL` | 看 `errno`。0 有时是对端直接关了 TCP |
| `SSL_ERROR_SSL` | 协议或证书失败。看错误队列 |

`SSL_read` 可以因为要先发出数据而返回 `WANT_WRITE`。epoll 按这次错误等读或等写，不能永远只等可读。等对了方向之后，重试的是 `SSL_read`，不要改成 `SSL_write`，也不要新建 `SSL`。新建会把已经发出的 ClientHello 状态丢掉，对端还停在半次握手上。

同一条 `SSL` 不要两个线程同时 `SSL_read` 和 `SSL_write`。OpenSSL 1.1 以后内部有锁，仍不保证一个 `SSL` 对象的并发调用。一条连接固定在一个事件线程上。

错误队列会留下来。处理完 `SSL_ERROR_SSL` 要把队列读空。下一次失败若没读空，日志里是上一回的原因。

## 会话和关闭

会话缓存挂在活得久的 `SSL_CTX` 上。同一台主机的下一条连接才能做简短握手。这是 TLS 会话复用，不是 HTTP 连接复用。没有留下那条 TCP，仍要三次握手。

`SSL_shutdown` 是双向的，可能第一次返回 `WANT_READ`，要等对端的 close_notify 再调用一次。不等待就 `close` fd，对端看到的是 RST 或截断，而不是干净关闭。强杀进程同样不会走这段。

## 和 HTTP 的边界

TLS 通了之后才是 HTTP 字节。重定向、分块、`Content-Length`、Cookie 和连接池都不是 OpenSSL 的工作。交给 libcurl。面试问「Linux 怎么请求 HTTPS」，工程答案是 libcurl。追问「为什么示例代码不校验证书」时，再答默认的 `SSL_VERIFY_NONE` 和主机名要单独设置。

## 面试题

**Q：SSL_read 返回 WANT_WRITE，epoll 该等什么？**  
答：等这个 fd 可写，然后再次 `SSL_read`。不要改成 `SSL_write`，也不要新建 SSL。

**Q：证书链通过了，为什么仍可能连错站点？**  
答：链只说明签发者可信。还要 `SSL_set1_host` 或等价的主机名检查。`SSL_set_tlsext_host_name` 只发送 SNI。

**Q：为什么同样的 OpenSSL 示例能连上任意服务器？**  
答：默认 `SSL_VERIFY_NONE`。示例没设置 `SSL_VERIFY_PEER` 和 CA。libcurl 默认会开校验。
