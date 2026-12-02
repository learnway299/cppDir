# 04 - 缓存、Cookie、代理、ATS 与认证

这一篇是保护级别：ATS 在连接前拒绝什么、服务器信任能不能一律放行、Cookie 会不会串账号。

## 缓存

`useProtocolCachePolicy` 让 `Cache-Control` 和 `ETag` 决定要不要发条件请求。支付、账户、权限接口用 `reloadIgnoringLocalCacheData`，避免把上一份响应留在磁盘上。

ephemeral Session 不写磁盘缓存。default Session 会，而且 `URLCache` 可能是进程里共享的那一个。调试「怎么还是旧 JSON」时先换成不读缓存对照，再查是不是多个 Session 共用了同一份 `URLCache`。

## Cookie

共享的 `HTTPCookieStorage` 会把 Cookie 放进后续请求，也会写盘。多账号若共用 `sharedSession` 或同一个 default Session，登录态会串。按账号使用独立 Session 和独立存储，或自己写 `Cookie` 头并关掉 `HTTPShouldSetCookies`。

这和 Safari 现在的分区 Cookie 不是同一份存储。不要假设「用户在 Safari 登录了，NSURLSession 就登录了」。

接受策略（`HTTPCookieAcceptPolicy`）决定第三方响应的 Cookie 是否收下。放宽到全部接受，会把不该持久化的标识留下来。

## 代理

系统代理和 PAC 由加载系统处理。命令行 `curl` 不读同一套 GUI 代理时，会出现「终端通、App 不通」。对照时让 curl 使用同一个代理地址。

企业代理做 TLS 拦截时，根证书必须被系统钥匙串信任。只把 CA 文件放在 App 沙盒里，Session 不会自动拿它去建链，除非在认证挑战里自己把那份证书加进信任评估。

## ATS

ATS 默认要求 HTTPS 和足够新的 TLS。例外写在 `NSAppTransportSecurity`：全局放开、按域名例外、最低 TLS 版本、是否允许明文。面试时要说明这是发布策略。本地临时的 `NSAllowsArbitraryLoads` 不能留在生产。

ATS 失败的错误域是 URL 加载系统，码是 `NSURLErrorAppTransportSecurityRequiresSecureConnection`（-1022）。它发生在发 ClientHello 之前。证书主机名不匹配、过期、不受信任的根发生在握手之后，错误不同。不要都当成「SSL 错了」去关校验。

HTTPS 重定向到 HTTP 会同时碰到重定向回调和 ATS。默认不应当跟随这种降级。

## 认证挑战

`didReceiveChallenge` 先看 `protectionSpace.authenticationMethod`：

| 方法 | 要做什么 |
|------|----------|
| `NSURLAuthenticationMethodServerTrust` | 评估服务器证书。这是校验开关 |
| `NSURLAuthenticationMethodHTTPBasic` 等 | 源站要口令。看 `previousFailureCount`，失败过就停，避免死循环 |
| `NSURLAuthenticationMethodClientCertificate` | 从钥匙串取身份。守护进程读不到用户钥匙串里的私钥 |

处置：

| disposition | 含义 |
|-------------|------|
| `PerformDefaultHandling` | 按系统默认，该拒绝的拒绝 |
| `UseCredential` | 使用你提供的凭据或信任 |
| `CancelAuthenticationChallenge` | 取消这一次 |
| `RejectProtectionSpace` | 拒绝这一空间，让系统尝试别的 |

服务器信任失败时不要对所有挑战 `UseCredential`。那等于 `VERIFYPEER` 和主机名校验一起关掉。要钉扎时，在默认评估成功之后再比对公钥哈希，不匹配就取消。调试抓包工具的根只放在调试配置里。

客户端证书和 WinHTTP 服务账号是同一类部署问题：进程的身份能不能读到私钥。没有登录用户的守护进程要使用系统钥匙串里授权给它的身份，而不是当前开发者登录后能看见的那一张。

## 面试题

**Q：为什么换了账号仍看到上一份数据？**  
答：default Session 的磁盘缓存或共享 Cookie 还在。接口应禁止缓存，或按账号拆 Session 和 `HTTPCookieStorage`。

**Q：ATS 失败和证书失败怎么分？**  
答：ATS 在连接前按策略拒绝明文或弱 TLS，错误码 -1022，抓包可能没有 ClientHello。证书失败发生在握手的信任评估，在 `ServerTrust` 挑战里。不要用放行所有信任来「修好 ATS」。

**Q：Safari 能开，Session 报不受信任的根？**  
答：用户可能在登录钥匙串里信任了企业根，进程用的是另一套钥匙串。把根装到这个进程真正会搜索的位置，而不是在挑战里一律 `UseCredential`。
