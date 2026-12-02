# 08 - WinINet 只作对照

## 概念

WinINet 的调用形状和 WinHTTP 很像：`InternetOpen`、`InternetConnect`、`HttpOpenRequest`、`HttpSendRequest`。它面向交互式用户程序。代理、Cookie、缓存默认跟着当前用户的 Internet 设置。没有 `INTERNET_FLAG_NO_UI` 时，认证或代理失败可能弹出系统对话框。服务里没有人点这个对话框，调用就停住，直到超时。

微软的分工：服务和系统组件用 WinHTTP；需要和旧 IE 同一套用户状态的界面才碰 WinINet。新写的客户端不选它。

## 和 WinHTTP 的差别

| | WinINet | WinHTTP |
|--|---------|---------|
| 运行环境 | 交互用户会话 | 服务、Session 0 都可以 |
| 代理 | 用户配置，可能依赖对话框 | 显式代理或自动代理 API，不弹 UI |
| 连接数 | 对同一服务器有较小的默认上限，历史上常被说成 6 这一档 | 默认不按这个数封顶，用 `WINHTTP_OPTION_MAX_CONNS_PER_SERVER` 自己限制 |
| WebSocket | 没有升级 API | 有 |
| Cookie | 容易和当前用户的存储搅在一起 | 默认不维护浏览器那份 Cookie |
| 证书 | 用户存储 | 服务应使用计算机存储和显式客户端证书 |

同一进程里不要对同一次逻辑请求混用两套句柄。认证和代理状态不会共享，连接池也不会。

## 什么时候还会看见它

老的 MFC 或桌面控件，以及「必须读到用户在浏览器里已经登录的 Cookie」的遗留需求。后一种在现在的浏览器里经常不成立：Cookie 隔离和 SameSite 让 WinINet 读到的不是页面正在用的那一份。把 WinINet 当成「系统浏览器的网络栈」来同步登录态，会在新系统上时灵时不灵。

服务里出现 WinINet 的典型故障是：有的开发机双击能通，放进服务就超时或走错代理。应改成 WinHTTP，代理和证书写进服务自己的配置。见 [06-winhttp-proxy-auth-tls.md](06-winhttp-proxy-auth-tls.md)。

## 面试题

**Q：服务里用 WinINet 发 HTTPS 会怎样？**  
答：没有交互用户时，代理和缓存可能是空的，或属于错误的用户。缺少 `NO_UI` 时还可能在没人看的会话里等对话框。应改成 WinHTTP。

**Q：为什么「和 IE 共用 Cookie」不能当新设计？**  
答：WinINet 拿到的是旧用户态存储，不是当前浏览器进程里的分区 Cookie。登录态对不上，而且服务进程本来就不该读用户的浏览记录。
