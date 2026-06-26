# HTTP/2

## 为什么学习这一章

HTTP/1.1 有队头阻塞问题。HTTP/2 用多路复用 + 二进制帧解决了它。

---

## 第一性原理

**如何在一条 TCP 连接上并行传输多个 HTTP 请求/响应？**

---

## HTTP/1.1 的问题

```
连接数限制（6个/域名）
队头阻塞
Header 重复传输（每次请求都带 Cookie）
文本协议解析慢
```

---

## HTTP/2 的改进

### 1. 二进制分帧

```
HTTP/1.1：文本协议
HTTP/2：二进制协议

请求 → 切分成 Frame
→ 每个 Frame 带 Stream ID
→ Frame 可以交错发送
```

### 2. 多路复用

```
一条 TCP 连接，多个 Stream 同时传输：

Stream 1: GET /index.html ────────
Stream 3: GET /style.css  ────
Stream 5: GET /app.js     ──────────

→ 不用排队，并行响应
```

### 3. Header 压缩（HPACK）

```
用静态表 + 动态表 + Huffman 编码

第一次：method: GET（完整发送）
后续：  method: GET（只发索引号）

→ 大幅减少冗余
```

### 4. Server Push

```
Client 请求 index.html
Server 主动推送 style.css 和 app.js
（不用等 Client 再请求）
```

---

## HTTP/2 的局限：TCP 队头阻塞

```
多路复用在 TCP 上：
→ TCP 丢一个包
→ 后面的包全部等重传
→ 所有 Stream 都卡住

这层队头阻塞在 TCP 层，HTTP/2 解决不了
→ HTTP/3 换用 QUIC（UDP）
```

---

## 面试题

**Q：HTTP/2 相比 HTTP/1.1 有哪些改进？**

★★★★★

**Q：HTTP/2 的队头阻塞和 HTTP/1.1 的队头阻塞有什么区别？**

★★★★★

---

## 一页纸总结

HTTP/2 = 多路复用 + 二进制帧 + Header 压缩。但 TCP 队头阻塞仍在 → HTTP/3。
