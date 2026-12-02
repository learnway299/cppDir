# 03 - 一次 easy 传输

这一篇把「设置选项 → 阻塞执行 → 读结果」拆开。状态机的存在见 [02-architecture.md](02-architecture.md)，这里只关心应用和库之间的契约。

## 选项会留下来

`curl_easy_setopt` 在 `perform` 之前调用，返回 `CURLcode`。未知选项是 `CURLE_UNKNOWN_OPTION`，常见于头文件比 DLL 新。

选项跨多次 `perform` 仍然有效。句柄复用时如果上一次设置了 `CURLOPT_POSTFIELDS` 或一组 HTTP 头，下一次 GET 会把旧正文和旧头一起带上。每次请求显式覆盖 URL、方法、头和正文，或在两次之间 `curl_easy_reset`（记住它不清连接缓存）。

## 方法和正文

默认是 GET。几种设法和库的真实行为要分开：

| 目的 | 设置 | 原因 |
|------|------|------|
| POST 小正文 | `CURLOPT_POST`，再加 `POSTFIELDS` 和 `POSTFIELDSIZE` | 不设长度时，库按 C 字符串测长，正文里不能含有 NUL |
| POST 大正文或流 | `CURLOPT_POST`，`READFUNCTION`，`POSTFIELDSIZE_LARGE` | 读回调每次返回读到的字节，返回 0 表示结束 |
| PUT 文件 | `CURLOPT_UPLOAD`，`INFILESIZE_LARGE`，`READFUNCTION` | 上传走读回调，而不是把方法字符串改成 PUT 就结束 |
| 不要正文的 HEAD | `CURLOPT_NOBODY` | 只改方法字符串时，库仍按「会有正文」去读 |
| DELETE 等 | `CURLOPT_CUSTOMREQUEST` | **只替换请求行里的方法词**，不改变库对正文和重定向的处理 |

`CURLOPT_CUSTOMREQUEST` 设成 `"HEAD"` 却不设 `NOBODY`，库会继续等正文。设成 `"PUT"` 同时留着 POST 的正文指针，发出去的是带正文的 PUT，重定向时是否保留正文仍按原来的 POST 标志，不按这个字符串。

超过大约 1KB 的请求体，库会加上 `Expect: 100-continue`，并最多等 `CURLOPT_EXPECT_100_TIMEOUT_MS`（默认 1000 毫秒）才发正文。对端不认识这个头时，每次上传固定多一秒。去掉的办法是加一个空的 `Expect:` 头。

## 头

`curl_slist_append` 得到链表，设到 `CURLOPT_HTTPHEADER`。库还会自己加 `Host`、`Accept`、`User-Agent`（形如 `curl/x.y.z`）。覆盖就再提供同名头。关掉库自带的某个头，提供一个只有名字和冒号、没有值的项，例如 `Accept:`。

链表指针必须活过这次传输。传输结束后 `curl_slist_free_all`。

## 写回调

```
size_t write_callback(char *ptr, size_t size, size_t nmemb, void *userdata)
```

本次字节数是 `size * nmemb`。单次长度不超过 `CURL_MAX_WRITE_SIZE`（16KB 这一档），所以回调一定会被多次调用。返回值必须等于本次字节数。返回 0 或更短，传输以 `CURLE_WRITE_ERROR` 结束。

`ptr` 指向库的缓冲，回调返回后失效。追加到 `std::string` 或文件可以，把 `ptr` 存进队列留到以后再读不行。

正文到达回调之前，库已经做完这些事：从套接字读出字节、解析 HTTP、按 `Content-Encoding` 解压（如果开了 `CURLOPT_ACCEPT_ENCODING`）。回调看到的是解码后的正文，不是 TLS 记录，也不是 gzip 原文。因此线缆上的 `Content-Length` 可能是压缩后的长度，和回调累计的字节数不同。

暂停接收可以返回 `CURL_WRITEFUNC_PAUSE`，见 [07-pause-resume-ws.md](07-pause-resume-ws.md)。

## 头回调

`CURLOPT_HEADERFUNCTION` 会收到状态行和每一个头，行尾带 CRLF。中间过程也会进来：`100 Continue`、认证用的 `401`、重定向那一跳的头、以及可选的 trailer。不能把第一次看到的状态行当成最终结果。

最终状态码以传输结束后的 `CURLINFO_RESPONSE_CODE` 为准。头回调适合在正文开始前就拒绝这一次响应，例如发现不是 206 就返回错误，避免把整文件写进半截文件。

## 读回调和进度回调

上传的 `CURLOPT_READFUNCTION`：返回本次写入发送缓冲的字节数，0 表示数据结束，`CURL_READFUNC_ABORT` 中止传输，`CURL_READFUNC_PAUSE` 暂停发送。

`CURLOPT_XFERINFOFUNCTION` 用 `curl_off_t` 报告上传、下载的总量和已传输量。要收到它，必须把 `CURLOPT_NOPROGRESS` 设为 0。回调返回非 0，传输变成 `CURLE_ABORTED_BY_CALLBACK`。这是 `easy_perform` 的取消点：别的线程只改一个原子标志，进度回调里看到就返回非 0。别的线程直接 `curl_easy_setopt` 或 `cleanup` 这个句柄是数据竞争。

## 执行和读结果

`curl_easy_perform` 返回后，用 `curl_easy_getinfo` 取：

| 信息 | 用途 |
|------|------|
| `CURLINFO_RESPONSE_CODE` | HTTP 状态。和 `CURLE_OK` 分开看 |
| `CURLINFO_EFFECTIVE_URL` | 跟随重定向之后的 URL |
| `CURLINFO_PRIMARY_IP` / `OS_ERRNO` | 对端地址，以及底层系统错误 |
| `CURLINFO_HTTP_VERSION` | 实际走到的 HTTP 版本 |
| `NAMELOOKUP` / `CONNECT` / `APPCONNECT` / `STARTTRANSFER` / `TOTAL` 时间 | DNS、TCP、TLS、首字节、总时间 |
| `CURLINFO_SIZE_DOWNLOAD_T` 等带 `_T` 的项 | 64 位长度。不带 `_T` 的旧项在 Windows 上是 32 位 `long` |

`CURLOPT_ERRORBUFFER` 在失败时写入可读原因。库不保证每次 `perform` 前清空它。应用每次调用前把首字节写成 0，否则成功的请求旁边会留着上一次的错误句子。

`CURLOPT_FAILONERROR` 不能代替状态码。它不把 200 和 206 当失败。断点下载若服务器忽略了 Range，返回仍是 `CURLE_OK` 加状态 200。

## 一次完整路径

```
global_init（进程内一次）
  → easy_init
  → setopt：URL、超时、写回调、CA、协议
  → perform
  → 看 CURLcode，再 getinfo 状态码和对端 IP
  → 句柄保留，改 URL 后再 perform
  → 进程退出：easy_cleanup，再 global_cleanup
```

超时至少要设连接超时（`CURLOPT_CONNECTTIMEOUT_MS`）和「卡住」检测（`LOW_SPEED_LIMIT` + `LOW_SPEED_TIME`）。总超时 `CURLOPT_TIMEOUT_MS` 包含正文传输，大文件会被一个很短的总超时切断。默认总超时是 0，也就是一直等。

## 面试题

**Q：CUSTOMREQUEST 设成 PUT，和 CURLOPT_UPLOAD 有什么差别？**  
答：前者只改请求行里的单词。后者才按上传去调用读回调、处理长度和重绕。

**Q：写回调里能把 ptr 放进异步队列吗？**  
答：不能。返回之后缓冲会失效。要拷贝字节再投递。

**Q：perform 成功，文件却是错的，先查什么？**  
答：状态码是不是 200 而业务按 206 去追加，以及写回调累计的是解压后的正文还是原始字节。
