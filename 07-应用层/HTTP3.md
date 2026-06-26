# HTTP/3

## 为什么学习这一章

HTTP/2 仍然受 TCP 队头阻塞困扰。HTTP/3 换用 QUIC（基于 UDP）从根本上解决。

---

## 第一性原理

**如果可以扔掉 TCP，重新设计传输层，HTTP 会变成什么样？**

---

## 为什么需要 HTTP/3

```
HTTP/2 的问题：

TCP 连接 → 丢一个包 → TCP 必须按序递交
→ 后面的包全卡住（即使它们的数据完好）
→ 所有 HTTP Stream 都堵着

根本原因：TCP 的可靠+有序递交和 HTTP/2 的多路复用是矛盾的
```

---

## QUIC = HTTP/3 的传输层

```
不是 HTTP/2 over TCP
而是 HTTP/3 over QUIC over UDP
```

QUIC 的特性：

1. **0-RTT 握手**：已访问过的站点，立即发送数据
2. **无队头阻塞**：每个 Stream 独立，一个丢包不影响其他
3. **连接迁移**：切换 WiFi → 4G，连接不中断（不用重连）
4. **必加密**：QUIC 内置 TLS 1.3

---

## HTTP/3 vs HTTP/2 vs HTTP/1.1

```
HTTP/1.1：一条 TCP 一个请求 → 队头阻塞
HTTP/2：一条 TCP 多个 Stream → HTTP 层没阻塞，但 TCP 层有
HTTP/3：一条 QUIC 多个 Stream → 真正的无队头阻塞

              HTTP/3
  ┌─────────────────────────────────┐
  │  Stream 1  Stream 2  Stream 3  │
  ├─────────────────────────────────┤
  │            QUIC (UDP)           │
  ├─────────────────────────────────┤
  │          UDP / IP               │
  └─────────────────────────────────┘
```

---

## 当前采用情况

```
Google、YouTube、Facebook → 已启用 HTTP/3
Cloudflare → 默认支持
Nginx → 支持 QUIC（实验性）
Go → quic-go 库

HTTP/3 正在成为主流
```

---

## 面试题

**Q：HTTP/3 为什么用 UDP 而不是 TCP？**

★★★★★

**Q：QUIC 怎么解决 TCP 队头阻塞？**

★★★★☆

---

## 一页纸总结

HTTP/3 = 用 QUIC 换掉 TCP。真正多路复用 + 0-RTT + 连接迁移。
