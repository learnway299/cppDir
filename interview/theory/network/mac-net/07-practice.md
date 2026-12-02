# 07 - 放进 App

## 主线程

Session 回调不在主线程。UI 和 AppKit 调用派发回主队列。不要在主线程同步等待任务，也不要在主线程 `connect` 一个会超时的 BSD 套接字。kqueue 或 `dispatch_source` 的队列同样不要用来弹界面。

delegate 队列传 nil 时是串行的。把 JSON 解析和写数据库都堆在这条队列上，同一个 Session 的其他任务会被拖住。解析可以再丢到自己的队列，但要拷贝完 `Data` 再离开回调，因为缓冲的寿命只覆盖这次回调。

## 账号和生命周期

一个账号一个 Session，配独立的 Cookie 存储和缓存，避免串号。用户退出时 `invalidateAndCancel`，丢掉之后才到达的回调。窗口关闭时取消属于这个窗口的任务。DownloadTask 若要续传，用 `cancelByProducingResumeData` 把数据存起来。直接作废整个 Session 会丢掉所有账号任务，不适合「只取消这一次下载」。

Configuration 在创建 Session 时被复制。运行中改超时要新建 Session，或在创建前设好。

## 后台

后台传输的 identifier 和 App 的唤醒入口一起设计。identifier 稳定，唤醒时用它重建 Session。系统给的 completion handler 存起来，在 `urlSessionDidFinishEventsForBackgroundURLSession` 之后于主队列调用。文件下载完先校验再移动。临时文件不要留给用户当最终结果。

## WebSocket 重连

失败回调里不要同步创建新任务并立刻 `resume`。DNS 和 4xx 会打成循环。记录 `closeCode` 和错误域：正常关闭不重连，网络类错误指数退避，认证类停下来。同一时刻只有一个未完成的连接。receive 链在新任务上重新挂上。

## 和 C++ 核心

跨平台核心不要直接保存 `NSURLSessionTask`。Apple 后端把取消、状态码、已写字节和错误域翻译成自己的类型。ATS 和钥匙串只存在于这个后端的配置里。
