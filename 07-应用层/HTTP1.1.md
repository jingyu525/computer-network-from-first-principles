# HTTP/1.1

## 为什么学习这一章

HTTP 是互联网上最重要的应用层协议。REST API、微服务调用、CDN 都基于它。

---

## 第一性原理

**如何在客户端和服务器之间传输超文本（网页）+ 各种资源？**

---

## HTTP 请求格式

```
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive

（空行分隔，HTTP Body 在空行后）
```

---

## HTTP 响应格式

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234
Connection: keep-alive

<html>...</html>
```

---

## HTTP 方法

| 方法 | 语义 | 幂等 |
|------|------|------|
| GET | 获取资源 | ✓ |
| POST | 创建资源 | ✗ |
| PUT | 替换资源 | ✓ |
| DELETE | 删除资源 | ✓ |
| PATCH | 部分更新 | ✗ |
| HEAD | 获取头信息 | ✓ |

---

## 状态码

```
2xx：成功
  200 OK
  201 Created
  204 No Content

3xx：重定向
  301 永久重定向
  302 临时重定向
  304 Not Modified（缓存）

4xx：客户端错误
  400 Bad Request
  401 Unauthorized
  403 Forbidden
  404 Not Found

5xx：服务端错误
  500 Internal Server Error
  502 Bad Gateway
  503 Service Unavailable
  504 Gateway Timeout
```

---

## Keep-Alive（持久连接）

```
HTTP/1.0：每请求一个新 TCP 连接
HTTP/1.1：默认 Keep-Alive，复用连接

省掉握手开销 → 大幅提升性能
```

---

## HTTP/1.1 的局限：队头阻塞

```
在一个 TCP 连接上：
请求1 → 响应1 处理慢
请求2 → 必须等响应1完成
请求3 → 必须等响应2完成

→ 队头阻塞（Head-of-Line Blocking）

解决：
- 浏览器开 6 个并发连接
- HTTP/2 多路复用
```

---

## 面试题

**Q：GET 和 POST 的区别？**

★★★★★

**Q：HTTP 状态码 301、302、304 的区别？**

★★★★☆

**Q：HTTP/1.1 的队头阻塞问题？**

★★★★★

---

## 一页纸总结

HTTP/1.1 = 请求-响应模型 + 文本协议 + Keep-Alive 持久连接。简单但存在队头阻塞。
