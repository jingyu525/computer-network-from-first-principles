# Nginx 负载均衡

## 为什么学习这一章

Nginx 为什么能抗 10 万并发连接？它的网络模型设计是经典案例。

---

## Nginx 架构

```
Master 进程
  │
  ├── Worker 1 (epoll + 事件驱动)
  ├── Worker 2 (epoll + 事件驱动)
  ├── Worker 3 (epoll + 事件驱动)
  └── Worker N (epoll + 事件驱动)

每个 Worker 单线程，处理数千连接
```

---

## 为什么能抗 10 万连接

| 技术 | 作用 |
|------|------|
| epoll | 高效事件通知 |
| 非阻塞 I/O | 不等，来了再处理 |
| sendfile | 零拷贝发文件 |
| 连接复用（upstream keepalive） | 省握手 |
| Worker 进程绑定 CPU | 减少上下文切换 |

---

## 反向代理 vs 正向代理

```
正向代理：Client → Proxy → Internet
（客户端知道代理的存在）

反向代理：Client → Nginx → Backend Server
（客户端不知道后端的存在）
```

---

## 负载均衡算法

```
round-robin     → 轮询
least_conn      → 最少连接（推荐）
ip_hash         → IP 哈希（会话保持）
random          → 随机
```

---

## 常见问题

```
502 Bad Gateway → Nginx 连不上后端

排查：
1. netstat -an | grep TIME_WAIT（Nginx 端）
2. 后端连接数是否耗尽
3. 后端是否存活
```

---

## 一页纸总结

Nginx = Master-Worker + epoll + 非阻塞。每个 Worker 都是小而精的事件循环引擎。
