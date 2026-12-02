# 05 - Qt Network

## 概念

`QNetworkAccessManager` 是连接池、代理、Cookie 和缓存的持有者。`QNetworkRequest` 描述这一次。`QNetworkReply` 是这一次的结果，用信号交正文和错误。

整个应用按身份保留少量 manager：同一套 Cookie 和连接复用就挂在它上面。每个请求 `new` 一个 manager，等于不要连接复用，也会把套接字耗尽。

## 信号

`readyRead`：有一段正文可读。大文件在这里 `readAll` 并写入磁盘，不要等 `finished` 再一次读出，否则整段响应留在内存里。

`finished`：成功和失败都会到。槽里读取 `HttpStatusCodeAttribute`，再看 `error()`。`QNetworkReply::NoError` 不能代替状态码。默认重定向策略是 **Manual**，302 会以「没有网络错误」结束，正文却是空的或是跳转页。要跟随跳转必须设置 `RedirectPolicy`，并限制协议，避免跳到意外 scheme。

4xx/5xx 多数会同时带上非 `NoError` 的 `NetworkError`，例如 404 常是 `ContentNotFoundError`。不同次版本对个别状态码的映射并不值得背。面试时的说法是：状态码和 `error()` 一起看。

`sslErrors` 里如果对所有错误调用 `ignoreSslErrors`，等于关掉校验。只忽略你能点名的那一条，例如已知的企业拦截证书，并且不要把这个忽略带到正式包。

Reply 用 `deleteLater`。在槽里裸 `delete` 可能还有别的槽要跑。忘记释放，每个请求泄漏一个 Reply 和它的缓冲。

## 容易漏的默认值

| 项 | 默认行为 | 结果 |
|----|----------|------|
| 重定向 | 不自动跟随 | 302 被当成结束 |
| 代理 | 往往是 `NoProxy`，不是系统代理 | 浏览器通、Qt 不通 |
| Cookie | 内存罐子，进程结束即丢 | 重启后又要登录 |
| HTTP/2 | 较新的 Qt 对 HTTPS 允许协商 | 不要假设永远是 HTTP/1.1 的 6 连接模型 |

系统代理用 `QNetworkProxyFactory::setUseSystemConfiguration(true)`，或在请求上显式设置。只在某一台开了 PAC 的办公电脑上失败时，先查这个，而不是改超时。

私有 CA 加进 `QSslConfiguration` 的 CA 列表，或加到默认配置。Qt 的 TLS 后端在 Windows 上可能是 Schannel 也可能是 OpenSSL，和「系统浏览器信任的根」不一定是同一份。

## 和业务的边界

Manager 不会解析 JSON，也不会做断点。`Range` 写在 `QNetworkRequest` 的原始头里，206 的判断在 `finished` 或响应头就绪的槽里。见 [01-range-download.md](../net-library-common/01-range-download.md)。

`abort` 用来取消。取消后仍会 `finished`，错误是 `OperationCanceledError`。在这之前不要销毁 manager。

## 面试题

**Q：为什么收到 302 但程序以为成功？**  
答：没打开跟随重定向。`error()` 为 NoError 只说明传输没失败，状态码仍是 302。

**Q：一个请求一个 QNetworkAccessManager 有什么问题？**  
答：连接池、Cookie、代理配置都在 manager 上。用完即弃就没有 keep-alive，对象数量也跟着请求涨。
