# UDP

## 为什么学习这一章

TCP 不是万能的。DNS、音视频、游戏、QUIC 都用 UDP。

---

## 第一性原理

**如果不需要可靠性，传输层还能有多简单？**

---

## UDP 是什么

UDP = User Datagram Protocol（用户数据报协议）

```
TCP：面向连接、可靠、有序、有流控
UDP：无连接、不可靠、无序、无流控
```

---

## UDP 包头（只有 8 字节！）

```
 0      7 8     15 16    23 24    31
+--------+--------+--------+--------+
|     Source Port  |   Dest Port    |
+--------+--------+--------+--------+
|     Length       |    Checksum    |
+--------+--------+--------+--------+
|                                   |
|             data                  |
|                                   |
+-----------------------------------+
```

和 TCP 20 字节头部对比，UDP 极其精简。

---

## UDP 的优势

1. **低开销**：8 字节头部 vs TCP 20 字节
2. **低延迟**：不等连接建立，直接发
3. **无队头阻塞**：每个数据报独立，丢一个不影响其他
4. **灵活**：应用层可以自己控制可靠性和顺序

---

## UDP 适用场景

| 场景 | 为什么用 UDP |
|------|------------|
| DNS | 一个包搞定，不需要连接 |
| 音视频通话 | 丢几个包没事，延迟更重要 |
| 在线游戏 | 实时性 > 可靠性 |
| DHCP | 客户端还没 IP，不能用 TCP |
| QUIC / HTTP/3 | 在 UDP 上实现可靠传输，绕过 TCP 队头阻塞 |
| NTP | 简单请求响应 |

---

## Go 代码

```go
// UDP Server
addr, _ := net.ResolveUDPAddr("udp", ":8080")
conn, _ := net.ListenUDP("udp", addr)
defer conn.Close()

buf := make([]byte, 1024)
n, client, _ := conn.ReadFromUDP(buf)
conn.WriteTo([]byte("ACK"), client)

// UDP Client
conn, _ := net.Dial("udp", "127.0.0.1:8080")
conn.Write([]byte("hello"))
```

---

## 面试题

**Q：TCP 和 UDP 的区别？**

★★★★★

**Q：什么场景用 UDP 而不是 TCP？**

★★★★★

**Q：HTTP/3 为什么用 UDP？**

★★★★☆

---

## 一页纸总结

UDP = TCP 的对立面。不保证、不连接、不流控，但快、小、灵活。适合实时和内置可靠性的场景。
