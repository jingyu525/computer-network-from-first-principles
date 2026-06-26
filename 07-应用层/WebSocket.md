# WebSocket

## 为什么学习这一章

HTTP 是请求-响应模型，服务器不能主动推。WebSocket 实现了全双工通信。

---

## 第一性原理

**如何让浏览器和服务器之间维持一个持久、双向的通信通道？**

---

## HTTP 的问题

```
HTTP 请求-响应：

Client → 请求 → Server
Client ← 响应 ← Server

Server 不能主动发消息给 Client
```

轮询的代价：

```
短轮询：每隔 1 秒发一个 HTTP 请求（浪费）
长轮询：发请求后服务端挂起，有数据再响应（连接保持）
```

都不优雅。

---

## WebSocket 原理

```
1. HTTP Upgrade
   Client: GET /chat HTTP/1.1
           Upgrade: websocket
           Connection: Upgrade

2. 握手
   Server: HTTP/1.1 101 Switching Protocols
           Upgrade: websocket

3. 双向通信
   Client ←───→ Server（全双工，随意收发）
```

握手用 HTTP，之后换成 WebSocket 协议。

---

## WebSocket 帧格式

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |           (16/64)             |
|N|V|V|V|       |S|             |                               |
+-+-+-+-+-------+-+-------------+-------------------------------+
```

---

## WebSocket 应用场景

- 聊天应用（微信网页版）
- 实时行情（股票、加密货币）
- 协作编辑（Google Docs）
- 在线游戏
- 消息推送

---

## 面试题

**Q：WebSocket 和 HTTP 的关系？**

★★★★☆

**Q：WebSocket 的握手过程？**

★★★★☆

---

## 一页纸总结

WebSocket = HTTP 握手 + 全双工通信。不再等请求，双方随时发。
