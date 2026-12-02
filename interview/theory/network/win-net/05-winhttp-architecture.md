# 05 - WinHTTP 的句柄与异步状态机

## 三层句柄

| 句柄 | 创建 | 持有什么 |
|------|------|----------|
| Session | `WinHttpOpen` | 代理策略、回调、默认超时、HTTP 协议开关。通常整个进程一个 |
| Connection | `WinHttpConnect` | 主机和端口。下面的请求复用通向该主机的连接 |
| Request | `WinHttpOpenRequest` | 方法、路径、头。一次 HTTP 消息一个 |

同步路径是 `WinHttpSendRequest` → `WinHttpReceiveResponse` → `WinHttpQueryHeaders` → 循环 `WinHttpReadData` 直到读到 0。调用线程会停住。UI 线程上这样写，界面就停。服务停止函数里若没有超时，会一直等。

每个请求都 `WinHttpOpen`，等于不要连接复用，TLS 每次完整握手。请求结束只关 Request。换主机才需要另一个 Connection。

## 异步只在打开 Session 时选定

`WINHTTP_FLAG_ASYNC` 传给 `WinHttpOpen`。之后不能把这个 Session 改成同步。同步 Session 上的调用会阻塞；异步 Session 上的 `SendRequest`、`ReceiveResponse`、`ReadData`、`WriteData` 立刻返回，结果在回调里。

回调用 `WinHttpSetStatusCallback` 注册，一般在发请求之前完成。`dwContext` 是应用指针，回调靠它找到请求对象，不靠线程局部存储。线程不固定，同一请求的通知按状态顺序到达，但可能换线程。上下文要活到 `HANDLE_CLOSING`。

## 状态机

应用负责推下一步。回调里做完这一步对应的那一个调用就返回，不要在回调里循环到整个响应结束。

```
RESOLVING_NAME → NAME_RESOLVED
CONNECTING_TO_SERVER → CONNECTED_TO_SERVER
SENDING_REQUEST → REQUEST_SENT → SENDREQUEST_COMPLETE
  → WinHttpReceiveResponse
HEADERS_AVAILABLE
  → WinHttpQueryHeaders，再 WinHttpReadData
READ_COMPLETE 且字节数 > 0
  → 处理这段，再 ReadData
READ_COMPLETE 且字节数为 0
  → 请求结束，关闭 Request
HANDLE_CLOSING
  → 释放上下文
```

中间还会看到 `INTERMEDIATE_RESPONSE`（100、以及认证用的 401）和 `REDIRECT`。认证或重定向之后，状态机回到发送。要限制回合数，否则对端一直 401 时会在回调里无限 `SendRequest`。

`REQUEST_ERROR` 里是 `WINHTTP_ASYNC_RESULT`：哪一个 API 失败，以及 `GetLastError` 那一类错误码。它不是 HTTP 状态码。HTTP 404 仍然会 `HEADERS_AVAILABLE`，状态码用 `WinHttpQueryHeaders` 读。

`DATA_AVAILABLE` 表示可以去读，不是正文已经在手里。正文在 `READ_COMPLETE` 的缓冲里。

## 缓冲和重入

`ReadData` / `WriteData` 的缓冲从调用起活到对应的完成通知。栈上分配、函数返回后完成才到，是释放后使用。

回调不是 UI 线程。不要在里面写磁盘、等锁或 `SendMessage` 到一个可能正等着网络线程的窗口。把字节拷走再投递。

在回调里调用**会等待同一请求**的同步式 WinHTTP 函数，可能重入或卡死。合法的写法是按状态推进一步：`SENDREQUEST_COMPLETE` 里调用 `ReceiveResponse`，然后立刻返回。

另一线程可以 `WinHttpCloseHandle` 用来取消。取消不是「回调不再来」。必须等到 `HANDLE_CLOSING` 再释放上下文。先关 Session 再关还在飞的 Request，关闭顺序会乱，仍以每个句柄的 `HANDLE_CLOSING` 为释放点。

## 超时

`WinHttpSetTimeouts` 四段，单位毫秒：

| 段 | 默认 | 含义 |
|----|------|------|
| 解析 | 0 | 0 表示不限。PAC 卡住时会停在这一段 |
| 连接 | 60000 | TCP 连接 |
| 发送 | 30000 | 发出请求 |
| 接收 | 30000 | **两次收到数据之间的空闲**，不是整文件的总时限 |

大文件一直有数据，接收超时不会触发。总时限用自己的计时器关闭句柄。解析超时设得很短、又走 WPAD 时，失败发生在还没有 HTTP 状态码的时候。日志要能分清是四段里的哪一段，异步路径上可以靠 `RESOLVING_NAME` 和 `CONNECTING_TO_SERVER` 是否出现过。

## 重定向、读取、协议

默认可跟随重定向，但默认策略拒绝从 HTTPS 降到 HTTP，见 [06-winhttp-proxy-auth-tls.md](06-winhttp-proxy-auth-tls.md)。需要把 302 交给业务时改重定向策略，自己读 `Location`。自动跟随会改变 POST 的方法，上传接口要显式规定。

响应体可能大于一次 `ReadData` 的缓冲。用几十 KB 循环读。按 `Content-Length` 一次分配，长度可以撒谎，大文件会把内存顶满。看到字节数 0 才是结束。

HTTP/2 在 Session 上打开协议标志。实际走到哪一版，在请求上查询 `WINHTTP_OPTION_HTTP_PROTOCOL_USED`。多路复用是库内部的，应用不要假设「一个 Connection 句柄等于一条 TCP 上只能有一个请求」在 HTTP/2 下仍成立；句柄层次不变，并行的是多个 Request。

同一服务器的连接数默认不按浏览器的 6 来封顶。自己用线程池同步打满一个主机时，要设 `WINHTTP_OPTION_MAX_CONNS_PER_SERVER`，否则对端和本机端口先满。

## 面试题

**Q：Session、Connection、Request 哪一个对应一条 TCP？**  
答：Connection 对主机和端口，HTTP/1.1 的复用发生在这一层。Request 是这一次 HTTP 消息。HTTP/2 打开后，多个 Request 可以共用更少的连接，但仍不要为每个请求新建 Session。

**Q：异步回调里能不能更新界面？**  
答：不能假设可以。回调线程不固定。把结果投递到 UI 线程。上下文保持到 `HANDLE_CLOSING`。

**Q：ReadData 返回 TRUE，数据在哪？**  
答：异步 Session 上，返回只说明读已经提交。字节在后来的 `READ_COMPLETE` 里。缓冲不能提前复用。
