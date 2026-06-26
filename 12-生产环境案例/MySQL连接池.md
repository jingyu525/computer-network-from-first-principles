# MySQL 连接池

## 为什么学习这一章

数据库连接为什么需要池？连接不够会怎样？本质是 TCP 连接的管理。

---

## MySQL 连接 = TCP 连接

```
mysql.Connect("host:3306") = TCP 三次握手 + 认证

每个连接：
- 客户端一个 Socket
- 服务端一个线程/goroutine
- 内存占用（读缓冲区 + 写缓冲区）
```

---

## 为什么需要连接池

```
每次新建连接：
→ TCP 三次握手（1 RTT）
→ MySQL 认证（1 RTT）
→ 建立新线程
→ ~几十ms 开销

连接池：
→ 已建立连接直接使用
→ ~0ms 开销
```

---

## 连接池配置关键参数

```
max_connections：最大连接数
min_idle：最小空闲连接
max_lifetime：连接最大存活时间
connection_timeout：等待可用连接的超时

设置太大 → 数据库扛不住
设置太小 → 请求排队等连接
```

---

## 常见问题

```
「too many connections」
→ 连接池太大 OR 连接泄漏

「连接超时」
→ 连接池空了，都在等
→ MySQL wait_timeout 导致连接被断开（8小时默认）
```

---

## 一页纸总结

MySQL 连接池 = TCP 连接复用。避免每次请求都做三次握手 + 认证。配置不好要么浪费，要么不够用。
