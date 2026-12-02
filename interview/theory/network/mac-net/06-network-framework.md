# 06 - Network.framework

## 概念

`NWConnection` 是一条连接，`NWListener` 是监听。参数选择 TCP 或 UDP，以及是否 TLS。它解决的是「连接加上路径」，不是 HTTP。重定向、Cookie、缓存、后台文件、WebSocket 消息 API 都在 NSURLSession。用 `NWConnection` 写 HTTP 等于自己实现一个客户端。

状态机是这套 API 的核心。更新回调在你指定的队列上：

| 状态 | 含义 | 界面对待 |
|------|------|----------|
| preparing | 正在解析和连接 | 等待 |
| waiting | 当前路径不满足，例如没有 Wi-Fi 或需要 VPN。条件恢复后会继续 | 显示等待网络，不要当成服务器故障去重连风暴 |
| ready | 可以收发 | 开始协议 |
| failed | 这一次结束，看 `NWError` | 按错误决定是否退避重试 |
| cancelled | 调用方取消 | 释放缓冲 |

`waiting` 不是失败。BSD Socket 在没网时是 `connect` 失败，要自己重试。`NWConnection` 可以停在 `waiting`。原因用 `NWPathMonitor` 看：接口不可用、需要 VPN、被策略禁止。`failed` 才是这次尝试结束。

`NSURLSession` 的 `waitsForConnectivity` 是 HTTP 任务上的类似开关，默认不一定打开。不要把 Session 的一次失败自动说成 `waiting`。

## 收发

接收调用带上最小长度和最大长度。完成之后再投递下一次。没有挂着的 receive，到来的数据没有地方放，这和 IOCP 上保持一个 `WSARecv` 是同一类模式。

发送的缓冲必须活到发送完成。`cancel` 之后完成回调仍会来，错误表示已取消。在完成回调里释放，不要在 `cancel` 的下一行释放。

一条连接上的完成跑在你交给它的队列。队列里不要再做同步的长操作，否则这条连接的状态更新一起停。

## TLS

在参数里打开 TLS，并设置服务器名，SNI 和校验都用这个名字。默认校验保持打开。调试抓包要信任额外的根时，用单独的调试配置去改验证回调。在 `ready` 之前把校验整个拿掉，发布包会变成中间人窗口。

钉扎放在验证回调里：系统评估通过后再比公钥。不要用「验证回调什么都不做」表示成功。

## 和 Session 的边界

路径变化时，`NWConnection` 让你自己决定协议状态怎么迁移。HTTP 的重试、Cookie 和状态码仍应留在 Session。只有帧格式是自己的、或必须区分 `waiting` 和 `failed` 时才降到这一层。

## 面试题

**Q：waiting 和 failed 怎么影响界面？**  
答：waiting 显示「等待网络」，连接还在。failed 才是这一次结束，看错误决定退避或停。

**Q：什么时候从 Session 降到 NWConnection？**  
答：协议不是 HTTP，或必须在路径变化时保持自己的状态机。普通 JSON 留在 Session。

**Q：cancel 返回后能不能立刻释放发送缓冲？**  
答：不能。发送完成还会再进来一次。在那次完成里释放。
