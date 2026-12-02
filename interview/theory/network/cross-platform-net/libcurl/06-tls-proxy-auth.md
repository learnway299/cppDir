# 06 - 校验级别、代理、认证、重定向

这一篇是保护级别：证书验到哪一层、凭据会不会跟着重定向送出去、代理和源站谁在要密码。

## TLS 在状态机的哪一步

TCP 连上之后，若 URL 是 `https://`，状态机进入协议连接：TLS 后端握手、发送 SNI（用主机名，不是 IP）、ALPN 协商 HTTP 版本，然后才发送 HTTP 请求。`CURLINFO_APPCONNECT` 是 TLS 完成的时间点。它和 `CONNECT`（TCP 完成）之间的空隙就是握手和校验。

SNI 和主机名校验用的是 URL 里的主机名。连 IP 又指望证书通过，除非证书里真有这个 IP，否则主机名校验失败。

## 两个开关是两层保护

| 选项 | 默认 | 关掉之后 |
|------|------|----------|
| `CURLOPT_SSL_VERIFYPEER` | 1 | 不验证证书链。谁都能拿一张自己签的证书完成握手 |
| `CURLOPT_SSL_VERIFYHOST` | 2 | 不核对证书名字是不是这个主机。链是某个可信 CA 签的即可，可以是别的域名 |

两个都开，才同时满足「签发者可信」和「名字就是要访问的主机」。只开链校验，攻击者用同一 CA 签给其他域名的证书就能通过。只开主机名，自签一张带正确名字的证书也能通过。

`VERIFYHOST` 只使用 0 或 2。值 1 是早已废掉的弱语义，现行版本里 `setopt` 会失败。调试可以临时关掉，发布配置不能跟着关。速度上的差别不是优化项。

协议版本用 `CURLOPT_SSLVERSION` 把下限放到 TLS 1.2。不要为了一台旧设备把整个进程降到 TLS 1.0。上限也可以设，用来回避有问题的 TLS 1.3 实现，这是例外而不是默认策略。

## CA 从哪来，取决于后端

| 后端 | 信任锚 |
|------|--------|
| Schannel | Windows 证书库，企业根默认可见 |
| Secure Transport | macOS 钥匙串 |
| OpenSSL、GnuTLS、mbedTLS 等 | `CURLOPT_CAINFO` 的 CA 包，或编译时写死的路径。Windows 上这条路径经常是空的 |

所以「用了 libcurl」并不等于「和浏览器信任同一套根」。`curl.exe` 若是 Schannel 构建，能打开内网站点；vcpkg 里的 OpenSSL 构建则要求你带上 `cacert.pem`，或在 7.71 及以后对 OpenSSL 使用 `CURLSSLOPT_NATIVE_CA`（编译时要打开）去读系统证书库。

启动日志里打出 `curl_version_info` 的 `ssl_version`。两边后端不同，就不要用一边的成功证明另一边的证书配置。

Schannel 还会做吊销检查。企业网络访问不了 CRL 时，握手失败信息里常有 revocation。`CURLSSLOPT_NO_REVOKE` 能让这一次构建继续工作，代价是少了一层检查。OpenSSL 构建默认不做同样的吊销查询，于是出现「换一种 TLS 后端就好了」。先确认是吊销失败，再决定要不要关，而不是改成全部 `VERIFYPEER 0`。

公钥钉扎用 `CURLOPT_PINNEDPUBLICKEY`，值是 `sha256//` 加 base64，或一个公钥文件。钉的是公钥，证书到期换证只要密钥不变就不用改客户端。钉整张证书会在正常换证那天让所有客户端失败。钉扎失败是 `CURLE_SSL_PINNEDPUBKEYNOTMATCH`。

客户端证书用 `CURLOPT_SSLCERT`、`CURLOPT_SSLKEY` 和口令。不同客户端证书的连接不能互相复用。

会话恢复默认开着（会话 ID 缓存）。share 的 `CURL_LOCK_DATA_SSL_SESSION` 让多个 easy 共用这批会话，省掉完整握手。这是 TLS 会话复用，和 HTTP 连接复用不是一层：只有会话、没有那条 TCP，仍要三次握手再做简短握手。

## 代理

没设置 `CURLOPT_PROXY` 时，库读取环境变量 `http_proxy`、`https_proxy`、`all_proxy`、`no_proxy`。服务进程往往没有这些变量，而开发机的 shell 里有，于是只有服务失败。显式设置代理，或显式设成空字符串表示不用环境变量。

库认小写的 `http_proxy`。它故意不把大写的 `HTTP_PROXY` 当作代理：CGI 里攻击者可以用请求头把同名环境变量塞进来（httpoxy）。

`no_proxy` 是逗号分隔的主机后缀，不是 PAC。libcurl **不执行** WPAD / PAC 脚本。Windows 桌面程序若要「跟系统代理走」，先用系统 API 算出代理字符串，再设到 `CURLOPT_PROXY`。这一步 WinHTTP 是内置的，libcurl 不是。

类型用 `CURLOPT_PROXYTYPE`：

| 类型 | DNS 在哪 | 后续 |
|------|----------|------|
| HTTP 代理，目标是 `http://` | 代理看见完整 URL | 请求行使用绝对形式 |
| HTTP 代理，目标是 `https://` | 代理只看见 `CONNECT host:443` | 隧道里再做一次到源站的 TLS |
| HTTPS 代理 | 先和代理做 TLS | 隧道里再到源站 TLS，两段证书都要验 |
| `CURLPROXY_SOCKS5` | 本机解析，把 IP 交给代理 | DNS 泄漏到本机解析器 |
| `CURLPROXY_SOCKS5_HOSTNAME` | 把主机名交给代理解析 | 本机不查询目标 DNS |

代理自己的 TLS 用 `CURLOPT_PROXY_CAINFO` 和 `CURLOPT_PROXY_SSL_VERIFYPEER`，和源站的 CA 分开。407 是代理要身份，用 `CURLOPT_PROXYUSERNAME` 和 `CURLOPT_PROXYAUTH`。401 是源站要身份。两个都失败时，日志里要写出是哪一个状态码。

## 认证

`CURLOPT_HTTPAUTH` 是位掩码：`BASIC`、`DIGEST`、`NTLM`、`NEGOTIATE`、`BEARER`。`CURLAUTH_ANY` 让库挑选，可能落在 Basic 上，把口令以可逆的方式发到网上。明确知道服务端要哪一种，就只开那一种。

过程是多轮的。第一轮请求不带凭据或带着上一轮的方案，服务器回 401 和 `WWW-Authenticate`，库在同一条传输里再发。头回调会看到这张 401，最终 `RESPONSE_CODE` 才是第二轮的结果。

NTLM 和 Negotiate 绑在连接上。这条连接不能放回「任意用户」的池子。换用户名就要新连接。自己另外塞一个 `Authorization` 头，同时又开 `HTTPAUTH`，两套机制会打架。Bearer 要么交给库的认证选项，要么只自己带头，不要两套一起用。

`.netrc` 用 `CURLOPT_NETRC`。它会从文件读口令，部署时要知道这个文件的位置和权限。

## 重定向的保护

默认不跟随。打开 `CURLOPT_FOLLOWLOCATION` 之后：

| 状态 | 默认对方法和正文 |
|------|------------------|
| 301、302、303 | POST 改成 GET，正文丢掉 |
| 307、308 | 方法和正文保留 |

上传接口若必须在 301/302 上仍用 POST，设置 `CURLOPT_POSTREDIR` 的对应位。不要假设所有 30x 都保持 POST。

`CURLOPT_MAXREDIRS` 默认 30。超过是 `CURLE_TOO_MANY_REDIRECTS`。

凭据默认不会在重定向到**另一台主机**时继续发送。`CURLOPT_UNRESTRICTED_AUTH` 打开后会送，等价于把口令交给 `Location` 指到的任何主机。保持关闭。

协议也要收紧。`CURLOPT_PROTOCOLS_STR` 限制这一次允许的 scheme，`CURLOPT_REDIR_PROTOCOLS_STR` 限制重定向可以跳去的 scheme。历史上曾出现跳到 `file://` 读取本地文件的问题，所以重定向允许的协议集合比直接请求更窄。新代码用 `_STR` 这一组；旧的位掩码接口已经过时。

每次重定向都是状态机再跑一轮发送和接收，可能换一条连接。`CURLINFO_REDIRECT_COUNT` 和 `EFFECTIVE_URL` 告诉你最后停在哪。

## 面试题

**Q：VERIFYPEER 开了，为什么还会连到假站点？**  
答：主机名校验是 `VERIFYHOST`。链可信只说明 CA 签过这张证书，不说明名字匹配。两个都要开。

**Q：同样的代码，OpenSSL 构建成功，Schannel 构建失败？**  
答：信任锚和吊销检查不同。Schannel 用系统证书库并可能因 CRL 失败。看 `ssl_version` 和错误原文，不要把两边都改成不校验。

**Q：浏览器走公司代理，libcurl 不走？**  
答：库不跑 PAC。它只读环境变量或 `CURLOPT_PROXY`。系统代理要自己算好再设进去。407 和 401 要分开看。
