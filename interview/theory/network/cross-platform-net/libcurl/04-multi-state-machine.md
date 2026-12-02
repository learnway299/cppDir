# 04 - multi 的状态机

## perform 在推进什么

`curl_multi_perform(multi, &running)` 把每个 easy 的状态机尽量向前推，直到下一步必须等网络或定时器。`running` 是还没完成的传输数。返回 `CURLM_OK` 不表示这些传输成功。

7.20.0 之后，`perform` 内部会把能做的步骤做完，不再要求应用在返回 `CURLM_CALL_MULTI_PERFORM` 时空转重试。网上旧示例里的 `while (perform == CURLM_CALL_MULTI_PERFORM)` 是那之前的写法。

单独一个线程、没有别的事件循环时，结构是：

```
multi_add_handle
循环：
  multi_perform
  multi_info_read 取出已经完成的
  若还有 running：multi_poll 等待，超时用毫秒
直到没有未完成的传输
```

`curl_multi_poll`（7.66 起）在等待期间若库内部又加入了套接字，能及时返回。更早的 `curl_multi_wait` 在这种情况下可能把整段超时睡完。新代码用 `poll`。

`curl_multi_fdset` 加 `select` 受 `FD_SETSIZE` 限制，Windows 上默认 64。连接一多就不适用。

## 完成队列

传输进入完成阶段后，结果放进队列。`curl_multi_info_read` 取出 `CURLMSG_DONE`，里面有 easy 指针和 `CURLcode`。队列里的消息被读走就没了，easy 本身还挂在 multi 上。

不 `curl_multi_remove_handle`，这个 easy 不会自己开始下一次传输。下一次要先摘下，改选项，再 `add_handle`。摘下之后，连接留在 multi 的缓存里，给别的 easy 用。

`running` 降到 0 只说明没有未完成的传输。multi 还活着，空闲连接就还在。把 multi `cleanup` 掉，缓存一起关。

## socket 回调才是嵌进 epoll 的方式

已有事件循环时，不要再 `multi_poll` 阻塞这个线程。让库声明它关心的套接字：

`CURLMOPT_SOCKETFUNCTION` 的参数是 easy、socket、需要的事件、应用指针，以及一个由库保存的「每个 socket 的用户指针」。事件是：

| 值 | 应用要做的事 |
|----|----------------|
| `CURL_POLL_IN` | 监视可读 |
| `CURL_POLL_OUT` | 监视可写 |
| `CURL_POLL_INOUT` | 两者 |
| `CURL_POLL_REMOVE` | 从 epoll / IOCP / kqueue 去掉 |

套接字就绪时调用：

```
curl_multi_socket_action(multi, sockfd, ev_bitmask, &running)
```

可读传 `CURL_CSELECT_IN`，可写传 `CURL_CSELECT_OUT`。

定时器只有一个，是所有传输里最近的那个截止时间（连接超时、低速超时、限速、`Expect: 100-continue`）。`CURLMOPT_TIMERFUNCTION` 给出毫秒数。`-1` 表示目前不需要定时器。`0` 表示立刻再推进一次。定时器到期时：

```
curl_multi_socket_action(multi, CURL_SOCKET_TIMEOUT, 0, &running)
```

`CURL_SOCKET_TIMEOUT` 不是某个真实套接字。漏了这一次调用，连接超时和限速都不会发生，因为库没有自己的线程去看表。

每次 `socket_action` 返回后都要清空 `info_read`。完成消息不会从套接字事件里单独冒出来。

## 一次 action 里会发生什么

`socket_action` 按当前状态执行。可能在同一次调用里：把「正在连接」推进到「TLS」，把「正在发送」推进到「正在读」，并对已经读全的那段正文调用写回调。回调是同步的，在 `socket_action` 返回之前执行。

HTTP/2 上一个套接字对应多个 easy。一次可读事件会依次调用几个写回调。不能假设「一个 fd 一次只服务一个请求」。

回调里面禁止再进入 `multi_perform`、`socket_action`，也禁止 `remove_handle` 或 `cleanup` 正在回调的那个 easy。需要停下来就暂停传输，把「请取消」记到应用状态里，等 `socket_action` 返回后再摘句柄。

## 排队和限速也是状态

`CURLMOPT_MAX_HOST_CONNECTIONS` 或总连接数已经用满时，新的 easy 停在排队阶段，不发起 DNS。表面上「add 了但没有 socket 回调」。等一条传输结束、连接名额空出来，调度器才把它放进解析或连接。应用侧再做一层队列可以，但要知道库内部已经有这一层。

`CURLOPT_MAX_RECV_SPEED_LARGE` 和 `MAX_SEND_SPEED_LARGE` 让状态机进入限速：这段时间不再读或写，只靠定时器醒来。只监视套接字、不处理 `TIMERFUNCTION`，限速会变成卡死。

## 和 IOCP 的差别

libcurl 的 multi 是**就绪**模型：套接字可读或可写时，库自己去 `recv` / `send`。它不是 Windows IOCP 那种「投递一块缓冲，完成时通知字节数」。

Windows 上要把 multi 嵌进 IOCP，常见做法是用套接字的可通知事件（或一个单独的等待线程）转换成「可以调用 `socket_action`」。不要在每个 IOCP 完成包里假设库已经把数据放进你的 OVERLAPPED 缓冲。数据只通过写回调交给应用。

## 面试题

**Q：multi_perform 返回 OK，某个请求却失败了，错误码在哪？**  
答：在 `curl_multi_info_read` 的 `CURLMSG_DONE.data.result`。multi 的返回值只描述调度调用本身。

**Q：为什么超时设了，连接却一直挂着？**  
答：用 `socket_action` 时，超时依赖 `TIMERFUNCTION`。定时器到期必须用 `CURL_SOCKET_TIMEOUT` 再调用一次。没有这次调用，库不会自己看时钟。

**Q：info_read 之后能不能直接改 URL 再 perform？**  
答：这个 easy 还在 multi 里。先 `remove_handle`，再改选项，再 `add_handle`。连接缓存留在 multi 上。
