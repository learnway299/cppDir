# 06 - 线程亲和与 QWebSocket

## 亲和

`QNetworkAccessManager` 是 `QObject`。它活在创建它的线程里，槽也在那个线程执行。那个线程必须跑着 `QEventLoop`。在 `std::thread` 里创建 manager、却不 `exec`，请求发出去，`finished` 永远没有机会运行，看起来像超时。

把网络挪出界面线程的做法：准备一个 `QThread`，manager `moveToThread` 到它上面，在该线程里 `exec`。界面用队列连接把「开始请求」投过去，把结果投回来。Reply 不要再 `moveToThread` 到第三处，读写仍留在 manager 那条线程。

从界面线程直接调用 worker 上 manager 的 `get` 是跨线程使用对象。用信号或 `QMetaObject::invokeMethod` 配队列连接。

## 假同步

在界面线程里用局部 `QEventLoop::exec` 把 `finished` 变成「阻塞返回」，循环会继续处理定时器、套接字和用户输入。槽可以重入。重入再发一次网络请求，状态机就叠在一起。界面线程上再拿一把工作线程也在等的锁，就是死锁。

要同步结果，在工作线程里阻塞，或一直保持异步。不要在 GUI 线程嵌事件循环冒充同步 API。

`abort` 必须发生在 manager 的线程。界面上的取消按钮用队列调用进去。`abort` 之后等 `finished`，再释放你挂在 Reply 上的上下文。

## QWebSocket

`QWebSocket` 同样要事件循环。`open` 之后等 `connected`。文本和二进制由两个信号给出，Qt 已经把分片组成消息，槽里拿到的是完整 payload，不是一帧。

心跳用 `ping`，等 `pong`。只依赖 TCP keepalive 发现不了「进程还在、应用已经不读」的半开。超时时间内没有 pong 就 `close` 并重连。

`error` 发生时连接可能已经 `disconnected`。重连要有退避，并且同一时刻只保留一个未完成的 `open`。失败槽里无条件 `open`，会在代理抖动时堆出大量握手。

TLS 失败走 `sslErrors`。处理和 `QNetworkReply` 一样，不能全部忽略。代理要单独设到 socket 上，它不自动继承某个 manager 的代理，除非你自己设。

服务端用 `QWebSocketServer`，接入后把每个 `QWebSocket` 留在有事件循环的线程。一个连接一个线程扩展不了。

关闭用带状态码的 `close`。析构前如果还有未发出的写，那些字节会丢。

## 面试题

**Q：工作线程里的 manager 没有任何回调？**  
答：线程没有事件循环，或对象被误用在另一个线程。先看 `thread()` 和有没有 `exec`。

**Q：QWebSocket 的 textMessageReceived 是一帧吗？**  
答：不是。是库组好的一条文本消息。帧和分片在库内部。

**Q：界面线程 QEventLoop::exec 等 Reply，为什么偶发卡死或重入？**  
答：嵌套循环会处理新的用户事件和其他网络事件。槽重入，或和同一线程上的锁交叉等待。
