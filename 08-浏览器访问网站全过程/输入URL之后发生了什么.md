# 输入 URL 之后发生了什么

## 为什么学习这一章

这是网络知识的「期末大考」。把前面所有知识点串成一条完整链路。

---

## 第一性原理

**一次完整的 Web 请求，数据经历了哪些环节？每一个环节在解决什么问题？**

---

## 完整链路

```
1. URL 解析
   https://www.baidu.com/s?wd=网络

2. DNS 解析
   www.baidu.com → 110.242.68.66

3. TCP 连接（三次握手）
   Client → Server: SYN
   Client ← Server: SYN+ACK
   Client → Server: ACK

4. TLS 握手
   协商加密套件、交换密钥、验证证书

5. HTTP 请求
   GET /s?wd=网络 HTTP/1.1
   Host: www.baidu.com

6. 服务器处理
   负载均衡 → 后端服务 → 查询 → 组装响应

7. HTTP 响应
   HTTP/1.1 200 OK
   Content-Type: text/html

8. 浏览器渲染
   解析 HTML → 构建 DOM → 构建 CSSOM → 渲染树 → 布局 → 绘制

9. TCP 关闭（四次挥手）
```

---

## 数据包视角

```
应用层： HTTP GET 请求
  ↓
传输层： TCP Segment（端口 443）
  ↓
网络层： IP Packet（目标 110.242.68.66）
  ↓
链路层： Ethernet Frame（下一跳 MAC）
  ↓
物理层： 电信号/光信号
  ↓ ... 经过 N 个路由器 ...
  ↓
物理层： 光信号/电信号
  ↓
链路层： Ethernet Frame
  ↓
网络层： IP Packet
  ↓
传输层： TCP Segment
  ↓
应用层： HTTP GET 请求 → 百度服务器处理
```

---

## 各环节耗时分析

```
DNS 解析：    ~10-50ms
TCP 连接：    ~10-50ms（1 RTT）
TLS 握手：    ~50-200ms（1-2 RTT）
HTTP 请求响应：~50-200ms
浏览器渲染：  ~50-500ms

总计：        ~200ms-1s
```

---

## Chrome DevTools 验证

```
打开 Network 面板：
→ Queueing：排队时间
→ Stalled：等待连接
→ DNS Lookup：DNS 解析
→ Initial Connection：TCP + TLS
→ Request Sent → Waiting → Content Download
```

---

## 面试题

**Q：浏览器输入 URL 后发生了什么？**

★★★★★（必考）

这道题可以讲 5 分钟也可以讲半小时。考官考察你知识的深度和广度。

---

## 一页纸总结

URL→DNS→TCP→TLS→HTTP→Server→Render。每一步都在解决一个具体问题。
