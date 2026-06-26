# TCP 连接

> 详见 [06-TCP与UDP/三次握手.md](../06-TCP与UDP/三次握手.md)

---

## 浏览器角度的 TCP 优化

```
连接复用（Keep-Alive）：
HTTP/1.1 默认启用，复用已有连接

并发连接：
浏览器对同一域名开 6 个并发连接

连接预建立：
<link rel="preconnect" href="https://api.example.com">
提前完成 TCP + TLS 握手
```

---

## 时间线

```
DNS           ─── 10-50ms
TCP 三次握手   ─── 1 RTT（10-50ms）
TLS 握手       ─── 1-2 RTT（50-200ms）
HTTP 请求      ─── 1 RTT（50-200ms）

总计首字节时间（TTFB）：100-500ms
```
