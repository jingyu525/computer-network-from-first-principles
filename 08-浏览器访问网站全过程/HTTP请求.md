# HTTP 请求

> 详见 [07-应用层/HTTP1.1.md](../07-应用层/HTTP1.1.md)

---

## 一个典型的请求时间线

```
Request:
  GET /s?wd=网络 HTTP/1.1
  Host: www.baidu.com
  User-Agent: ...
  Accept: text/html
  Cookie: ...

Response:
  HTTP/1.1 200 OK
  Content-Type: text/html; charset=utf-8
  Content-Length: 45678
  Cache-Control: max-age=3600
  Set-Cookie: ...

  <html>...
```

---

## 浏览器 Resource Timing

```javascript
performance.getEntriesByType('resource')[0]

→ {
    dnsLookup: 12ms,
    tcpConnect: 23ms,
    tlsHandshake: 56ms,
    requestStart: 0.2ms,
    responseStart: 89ms,
    responseEnd: 234ms
  }
```
