# 06 - 代理、认证、证书与重定向

这一篇是保护级别：校验能关哪些位、自动登录会把凭据送到哪、重定向能不能从 HTTPS 掉到 HTTP。

## 代理

服务进程没有当前用户的代理对话框。`WinHttpGetIEProxyConfigForCurrentUser` 在 Session 0 里经常失败，因为没有那个用户的配置文件。

| 方式 | 行为 |
|------|------|
| `WINHTTP_ACCESS_TYPE_AUTOMATIC_PROXY` | 按系统代理，含 PAC。Windows 8.1 以后的 `WinHttpOpen` 才有 |
| `WinHttpGetProxyForUrl` | 自己提供 PAC 地址或允许 WPAD。脚本慢时耗在解析超时，还没有 HTTP 状态码 |
| 显式 `WINHTTP_PROXY_INFO` | 配置文件里写死。服务最容易预测 |

WPAD 会做额外的 DNS。解析超时设得很短时，所有请求都失败在连上源站之前。用「不走代理」和「写死代理地址」各打一次同一 URL，能把 PAC 从源站故障里分出来。

`407` 是代理要认证，`401` 是源站要认证。`WinHttpSetCredentials` 的目标参数分别是 `WINHTTP_AUTH_TARGET_PROXY` 和 `WINHTTP_AUTH_TARGET_SERVER`。设反了会一直 407 或一直 401。

WinHTTP 会执行 PAC。这是它和 libcurl 的差别：libcurl 只接受已经算好的代理字符串。

## 认证回合

方案包括 Basic、Digest、NTLM、Negotiate。收到 401/407 后用 `WinHttpQueryAuthSchemes` 看服务器要什么，再设置凭据并重新 `SendRequest`。异步状态机会再次进入发送完成。回合要有上限。

Negotiate 走 Kerberos 或回落 NTLM。服务账号没有委托、或不在域里时，浏览器能过、服务不能过。这是账号配置，不是把方案改成 Basic 就能等价替换。

Basic 只是编码，不是加密，只允许在 HTTPS 上。不要在日志里打 `Authorization`。

自动登录由 `WINHTTP_OPTION_AUTOLOGON_POLICY` 控制，这是保护级别：

| 级别 | 行为 |
|------|------|
| HIGH | 不自动带当前用户的登录 |
| MEDIUM | 默认。只对内网目标自动登录 |
| LOW | 对任意主机自动登录。凭据可能送到不该去的服务器 |

生产保持 MEDIUM 或 HIGH。用 LOW 来「修复」外网 401，等于把集成认证扩到所有目标。

NTLM 绑在连接上。这条连接不能交给另一个身份复用。

## 证书

HTTPS 使用 `WINHTTP_FLAG_SECURE`。握手失败走 `WINHTTP_CALLBACK_STATUS_SECURE_FAILURE`，状态位分开说原因：

| 位 | 含义 |
|----|------|
| `CERT_CN_INVALID` | 主机名不匹配 |
| `CERT_DATE_INVALID` | 不在有效期 |
| `INVALID_CA` / unknown CA | 根不受信任 |
| `CERT_REV_FAILED` / `CERT_REVOKED` | 吊销检查失败或已吊销 |
| `CERT_WRONG_USAGE` | 用法不适合做服务器认证 |

对应的 `SECURITY_FLAG_IGNORE_*` 会关掉这一层。全部忽略等于允许中间人。只允许调试开关，默认不能编进发布配置。企业私有 CA 装进**计算机**证书存储。服务账号读用户存储里的根，结果和「这台机器的浏览器能开」不一致。

客户端证书用 `WINHTTP_OPTION_CLIENT_CERT_CONTEXT`。服务器要求证书而没设置时，错误是 12044。异步路径上在这次失败之后设上证书再重发。私钥的 ACL 必须包含服务账号，否则存储里看得见证书，握手仍然失败。

协议下限用 `WINHTTP_OPTION_SECURE_PROTOCOLS`，保留 TLS 1.2 及以上。不要为了一台旧设备把 SSL 3.0 打开到整个 Session。

吊销检查失败和「不受信任的根」不是同一种处理。前者可能是 CRL 分发点不可达，关掉全部校验会连根错误一起放过。

## 重定向

`WINHTTP_OPTION_REDIRECT_POLICY`：

| 策略 | 行为 |
|------|------|
| `DISALLOW_HTTPS_TO_HTTP` | 默认。允许多数重定向，拒绝从 HTTPS 降到明文 |
| `NEVER` | 不跟随。自己读 3xx 和 `Location` |
| `ALWAYS` | 连降级到 HTTP 也跟随。保护级别低于默认 |

上传接口不要假设 301/302 仍是 POST。需要把重定向交给业务时用 `NEVER`，在应用里决定方法和正文。凭据不要在跟随到另一台主机时继续自动带上。自动登录保持默认级别，就是为了限制这件事。

## 面试题

**Q：浏览器能开，WinHTTP 超时，先查什么？**  
答：先查代理。服务没有交互用户的 PAC。对照不走代理和显式代理。确认是 407、解析超时，还是源站的连接超时。

**Q：为什么不能默认忽略证书错误？**  
答：`SECURITY_FLAG_IGNORE_*` 按位关掉主机名、有效期、根和用法。全开之后路径上的任何代理都能解密。生产环境修的是 CA、主机名和吊销可达性。

**Q：AUTOLOGON LOW 和 MEDIUM 差在哪？**  
答：MEDIUM 只对内网自动带当前用户。LOW 对任意目标自动登录，认证范围被放大。
