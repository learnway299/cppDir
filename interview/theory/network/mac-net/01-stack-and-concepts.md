# 01 - 三层 API

## 概念

| 层 | API | 对标 |
|----|-----|------|
| HTTP、缓存、Cookie、后台传输、WebSocket 任务 | NSURLSession | WinHTTP |
| 其下的 C 实现 | CFNetwork | 新代码不直接用，除非维护纯 C 的旧模块 |
| 连接、TLS、网络路径 | Network.framework（`NWConnection`） | 自定义 TCP，或要区分「没网」和「服务器拒绝」 |
| 套接字与就绪 | BSD Socket + kqueue | Winsock。通知的是可读可写，不是 IOCP 那种完成 |

NSURLSession 建立在 CFNetwork 上。业务选择 Session，而不是再包一层 `CFHTTPMessage`。直接用 CFNetwork 等于绕开缓存、ATS 和后台传输的现成策略，还要自己跟系统版本走。

## 怎么选

普通 REST、文件上传下载、系统代理和 ATS，用 NSURLSession。  
协议是自己的帧，或要在路径暂时不可用时挂起而不是立刻失败，用 `NWConnection`，状态机见 [06-network-framework.md](06-network-framework.md)。  
三端一份 C++ 时，核心用 libcurl 或 Qt，NSURLSession 只做 Apple 后端。不要在同一功能里两套一起发同一主机。

App Transport Security 是系统在连接前执行的策略，不是 Session 的传输 bug。明文 HTTP 被拒时，完成回调里是 ATS 的错误，抓包里可能还没有 ClientHello。先看 Info.plist，再看服务器。细节在 [04-nsurlsession-policy.md](04-nsurlsession-policy.md)。

## 线程模型

Session 的回调跑在创建时指定的 `delegateQueue` 上，默认不是主队列。kqueue 若自己开线程，读事件也在那条线程上。界面只接收已经派发回主队列的结果。主线程上不要 `connect` 一个会超时的 BSD 套接字，也不要调用旧的同步请求 API。

`IPV6_V6ONLY` 在 macOS 上默认关闭，一个 IPv6 通配监听可以接受 IPv4 映射。这和 Windows 默认只听 IPv6 相反。移植监听代码时要显式设置，不要依赖两端默认值。

## 面试题

**Q：macOS 上对标 WinHTTP 的是哪一个？**  
答：NSURLSession。BSD Socket 对标 Winsock。Network.framework 是带 TLS 和路径状态的连接，不是 HTTP 客户端。

**Q：CFNetwork 还要不要写进新代码？**  
答：不作为 HTTP 客户端来写。Session 已经包着它。留下的纯 C 模块才直接碰 CFNetwork。
