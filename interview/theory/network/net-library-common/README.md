# 网络库通用考察

这几篇不绑定某一个库：断点下载、上传续传、取消和线程、连接复用、库这一层的排查。

协议细节见 [web-protocols-interview/](../web-protocols-interview/)。用户机器上的 DNS、代理和防火墙见 [08-network-troubleshooting.md](../web-protocols-interview/08-network-troubleshooting.md)。各系统 API 见 [win-net/](../win-net/)、[mac-net/](../mac-net/)、[linux-net/](../linux-net/)，跨平台库见 [cross-platform-net/](../cross-platform-net/)。

---

## 主题

| # | 文件 | 内容 |
|---|------|------|
| 01 | [01-range-download.md](01-range-download.md) | Range、206、If-Range |
| 02 | [02-upload-resume.md](02-upload-resume.md) | 偏移、tus、分片上传 |
| 03 | [03-cancel-and-threads.md](03-cancel-and-threads.md) | 取消之后完成回调还会来 |
| 04 | [04-connection-reuse.md](04-connection-reuse.md) | keep-alive、HTTP/2、空闲被掐 |
| 05 | [05-troubleshooting.md](05-troubleshooting.md) | 从路由到库 API 的顺序 |
