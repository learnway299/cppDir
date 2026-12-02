# 01 - 断点下载

## 原理

HTTP 没有单独的续传命令。客户端记住已经写进磁盘的字节数 `n`，下次请求：

```
Range: bytes=n-
```

服务器同意，响应是 **206 Partial Content**，并带：

```
Content-Range: bytes n-total/total
```

正文从偏移 `n` 开始，客户端**追加**到已有文件。写完用 `Content-Range` 里的总长或单独的校验和核对。

常见的另外两种写法：`bytes=0-499` 取前 500 字节，`bytes=-500` 取最后 500 字节。续传只用第一种。一次请求多段范围会得到 `multipart/byteranges`，续传不要发这种请求，解析成本高，也容易把边界写进文件。

## 200、416 和 Accept-Ranges

**200** 表示服务器忽略了 Range，正文是整文件。追加到半截文件后面，文件就坏了。要么丢掉这次正文从头覆盖，要么中止并记一条日志。libcurl 的 `RESUME_FROM_LARGE`、WinHTTP、Qt 都不会替你做这个判断。

**416** 表示范围不合法。本地 `n` 已经不小于服务器上的长度时会看到它。先比较长度，文件其实下完了就停止，不要用同一个偏移无限重试。

响应头 `Accept-Ranges: none` 表示服务器不接受范围。有的服务器不写 `Accept-Ranges` 但仍然回 206，所以以这一次的状态码为准，不以 HEAD 的猜测为准。

## 文件在服务器上变了

只用本地长度续传，服务器如果替换了文件，前半段是旧的、后半段是新的。续传前加：

```
If-Range: "etag"
```

ETag 还对得上，服务器回 206。对不上，回 **200** 整文件。时间戳也可以放进 `If-Range`，精度比 ETag 差。

弱 ETag（`W/"..."`）不能用来保护一段范围。若校验器是弱的，放弃续传，整文件重下。`If-Match` 则是「对不上就 412，不要正文」，适合不想默默重下的接口。

## 压缩和并行

Range 作用在选中的那份表示上。服务器若还做 gzip，范围可能落在压缩字节上，本地无法按「原文第 n 字节」拼接。续传请求带 `Accept-Encoding: identity`，或服务器明确说 Range 针对未压缩内容。不要一边解压一边按压缩流的偏移续。

并行下载是多个 `bytes=start-end`，各自写到文件里的绝对偏移，不是都 append。段与段之间不能有洞，重叠部分必须一致。最后一段可能短于计划长度。任一小段失败就重下这一段，而不是整文件。

HEAD 里的 `Content-Length` 可以用来预分配。没有这个头（分块传输）时，长度以 GET 的 `Content-Range` 总长为准。HEAD 和 GET 不一致时信 GET。

## 各库落在哪

| 库 | 你要做什么 |
|----|------------|
| WinHTTP | 自己加 Range，读状态码，206 才追加 |
| NSURLSession 下载任务 | 系统的 resume data，不是你手写的头。DataTask 才自己设 Range |
| libcurl | `CURLOPT_RESUME_FROM_LARGE`，仍要检查 206 |
| Qt | 原始头里写 Range，在 Reply 里看状态码 |
| Beast / cpp-httplib / POCO | 能加头，206 的判断自己写 |

WebSocket 没有 Range。断线之后从应用层序号继续，不要说成 206。

## 面试题

**Q：为什么续传文件中间一段是乱的？**  
答：把 200 的全量正文追加到了旧文件上，或并行段写错了偏移。

**Q：If-Range 和 If-Match 的差别？**  
答：If-Range 在校验失败时退回整文件 200。If-Match 失败是 412，没有正文。
