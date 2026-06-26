# RPC 为什么比 HTTP 快

## 为什么学习这一章

微服务通信用 RPC 还是 HTTP？这个问题本质上是网络协议的选择。

---

## HTTP/JSON vs RPC/Protobuf

| 维度 | HTTP + JSON | RPC + Protobuf |
|------|------------|----------------|
| 协议 | 文本 | 二进制 |
| 序列化 | JSON（大） | Protobuf（小） |
| 连接 | 每次新建/Keep-Alive | 长连接复用 |
| Header | 几百字节 | 几十字节 |
| 解析 | 字符串 | 直接映射结构体 |

---

## 为什么 RPC 更快

### 1. 序列化更小

```
{ "name": "Alice", "age": 25 }  →  JSON: 27 bytes
                                  Protobuf: ~8 bytes
```

### 2. 长连接复用

```
HTTP/1.1：Keep-Alive，但有队头阻塞
RPC：连接池，多路复用（类似 HTTP/2）
```

### 3. 二进制协议

```
不需要字符串解析
不需要 URL 解析
不需要 HTTP 状态码判断
```

---

## 实际性能对比

```
同机房 RTT ~0.1ms：

HTTP/JSON：序列化 + 解析 + HTTP 开销
RPC/Protobuf：极简序列化 + 直接反序列化

差距：2-10倍
```

---

## 一页纸总结

RPC 快在：二进制序列化 + 长连接复用 + 精简协议。本质是在 HTTP 基础上省掉了一切不必要的开销。
