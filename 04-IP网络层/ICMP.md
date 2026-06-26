# ICMP

## 为什么学习这一章

ping 和 traceroute 是每个工程师的日常工具。它们的底层就是 ICMP。

---

## 第一性原理

**如何在 IP 层传递控制信息（错误报告、网络诊断）？**

---

## 为什么会出现 ICMP

IP 是「尽力而为」的，发出去就不管了。

但实际中：
- 目标不可达怎么办？
- TTL 超时怎么办？
- 需要通知发送方！

ICMP = Internet Control Message Protocol（互联网控制消息协议）

它是 IP 的「信使」，封装在 IP 包里面。

---

## 常见 ICMP 类型

| 类型 | 含义 | 场景 |
|------|------|------|
| 0 | Echo Reply | ping 的响应 |
| 3 | Destination Unreachable | 不可达 |
| 5 | Redirect | 更好的路由 |
| 8 | Echo Request | ping 的请求 |
| 11 | Time Exceeded | TTL 耗尽（traceroute 核心） |

---

## Ping 原理

```
1. A 发送 ICMP Echo Request 给 B
2. B 收到后回复 ICMP Echo Reply 给 A
3. A 计算 RTT（往返时间）
```

---

## Traceroute 原理

```
1. 发送 TTL=1 的 UDP 包 → 第一跳路由器返回 ICMP Time Exceeded
2. 发送 TTL=2 → 第二跳路由器返回 ICMP Time Exceeded
3. ...
4. 直到到达目标
```

---

## 面试题

**Q：ping 基于什么协议？用的端口号是多少？**

★★★★★

答：ICMP。**没有端口号**，ICMP 是网络层协议，端口是传输层的概念。

**Q：traceroute 的原理是什么？**

★★★★★

---

## 一页纸总结

ICMP = IP 层的「错误消息」和「诊断工具」。ping 'n' traceroute 的基础。
