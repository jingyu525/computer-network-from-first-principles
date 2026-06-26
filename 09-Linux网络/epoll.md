# epoll

## 为什么学习这一章

Nginx、Redis、Node.js 高性能的秘密就是 epoll。一万个并发连接，传统方式扛不住。

---

## 第一性原理

**如何高效地监控成千上万个 Socket，哪个有数据到了？**

---

## select/poll 的问题

```
select/poll：
1. 每次调用要把整个 fd 集合从用户态拷到内核态
2. 内核需要遍历所有 fd 查状态
3. 返回后用户还要遍历找哪些 fd 就绪

fd 数 ↑ → 开销 O(n) 增长
通常上限 1024（select）
```

---

## epoll 的改进

```
epoll：
1. epoll_create → 创建 epoll 实例（红黑树）
2. epoll_ctl → 注册 fd（只在添加/删除时做，不是每次）
3. epoll_wait → 只返回就绪的 fd 列表（O(1)）

核心区别：
不遍历全部 fd → 只关心就绪的
```

---

## epoll 事件触发模式

### LT（水平触发，默认）

```
缓冲区有数据 → 每次 epoll_wait 都通知

类似 select/poll 的行为
编程简单，不容易丢事件
```

### ET（边缘触发，高性能模式）

```
缓冲区从无到有 → 只通知一次

要求：读到 EAGAIN 才算读完
必须用非阻塞 I/O
性能更高，但容易漏处理
```

---

## epoll 性能数据

```
select：
  1000 个连接 → OK
  10000 个连接 → 慢

epoll：
  10000 个连接 → 秒级
  100000 个连接 → OK（C10K 问题解决）
```

Nginx 用 epoll 实现 C100K。

---

## 面试题

**Q：select、poll、epoll 的区别？**

★★★★★

**Q：epoll 的 LT 和 ET 触发模式有什么区别？**

★★★★☆

---

## 一页纸总结

epoll = 高效 I/O 多路复用。只关注就绪 fd，不遍历全部。Redis/Nginx 高性能的基础。
