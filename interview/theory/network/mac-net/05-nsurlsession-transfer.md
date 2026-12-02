# 05 - 后台传输、续传与 WebSocket

## 后台 Session

`backgroundSessionConfigurationWithIdentifier` 把上传或下载交给系统进程。App 被挂起后文件传输还能继续。完成后系统唤醒 App，入口是 `application:handleEventsForBackgroundURLSession:completionHandler:`。

顺序是：

1. 用**同一个** identifier 把 Session 重建出来，并带上 delegate。重建才能接到系统已经在跑的任务。
2. 保存系统给的 completion handler。
3. 处理 delegate 里的完成、下载结束、错误。
4. 在 `urlSessionDidFinishEventsForBackgroundURLSession` 之后调用那个 completion handler，并且在主队列上调用。

漏掉最后一步，系统认为你没有处理完，之后的后台唤醒会变少。identifier 不稳定（带随机数或版本路径）时，重启后的 Session 接不到上次的任务，那些任务变成孤儿。

限制很硬：适合文件，不适合任意的内存 DataTask；请求的行为不能都按前台 Session 那样随意改。结束时先校验临时文件，再移动到用户可见的位置。临时文件会被系统清掉。

## 下载续传

DownloadTask 取消时用 `cancelByProducingResumeData`。这份数据是系统编码的状态，不是 `Range` 头，也不能交给 WinHTTP 或 libcurl。下次 `downloadTaskWithResumeData`。服务器不支持范围请求、或文件已经变了，resume data 会失败，只能整文件重下。

自己用 DataTask 时，设置 `Range: bytes=<本地已有长度>-`，在 `didReceiveResponse` 里看状态码。206 才追加。200 表示服务器给了整文件，丢掉这次 body 或覆盖写，不能 append。`If-Range` 见 [01-range-download.md](../net-library-common/01-range-download.md)。

UploadTask 不会因为你在本地把文件 seek 了，服务器就从那个偏移写。上传续传仍要服务端的偏移或分片协议。

## WebSocket

`NSURLSessionWebSocketTask` 从 Session 创建（macOS 10.15 起）。必须 `resume`。`send` 的 completion 表示栈收下了这一次发送，不表示对端应用已经处理。

`receive` 的 completion 只交付**一条**消息。处理完必须再次 `receive`。只挂一次就只收到第一条，连接看起来「通了但没后续」。这是这套 API 最常见的漏写。

关闭看 `closeCode`。正常关闭不要马上重连。网络错误用退避。`maximumMessageSize` 有上限，超过会失败。大文件走 DownloadTask，不要装进一条 WebSocket 消息。

可以主动 `sendPing`。中间 NAT 仍可能因为没有业务数据而清连接，应用层要有自己的空闲超时。Ping 的回调缺失时按掉线处理，而不是一直挂着旧任务。

重连前取消旧任务，同一时刻只保留一个未完成的 `resume`。失败回调里无条件新建任务，会在 DNS 失败时打成循环。

## 面试题

**Q：resume data 能不能存成 Range 头给 WinHTTP 用？**  
答：不能。它是 NSURLSession 的私有状态。跨平台续传保存字节偏移，用标准 Range，并检查 206。

**Q：WebSocket 为什么只收到一条消息？**  
答：每次 receive 的 completion 只交付一条。处理完必须再挂一次 receive。

**Q：后台下载完成后系统不再唤醒？**  
答：identifier 必须和创建时一致。上次唤醒时要在事件都交给 delegate 之后，于主队列调用系统给的 completion handler。
