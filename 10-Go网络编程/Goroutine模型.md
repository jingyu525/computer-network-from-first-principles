# Goroutine 模型

## 为什么学习这一章

Go 的网络并发模型是「goroutine per connection」。为什么敢这么设计？

---

## Goroutine vs 线程

| 特性 | Thread | Goroutine |
|------|--------|-----------|
| 初始栈大小 | ~1MB | ~2KB |
| 创建/销毁开销 | 大 | 极小 |
| 上下文切换 | 内核态 | 用户态 |
| 调度器 | OS 调度 | Go 运行时（GMP） |
| 数量上限 | ~数千 | ~百万 |

---

## Go Netpoller

```
Go 使用 epoll/kqueue 做异步 I/O

但对外暴露的是同步阻塞接口：

conn.Read(buf)  // 看起来是阻塞的
                // 实际：goroutine 挂起，Go runtime 用 epoll 监听
                // 数据到了 → 唤醒 goroutine

→ 同步编程模型 + 异步 I/O 实现
```

---

## GMP 调度模型

```
G = Goroutine
M = Machine（OS 线程）
P = Processor（逻辑处理器，GOMAXPROCS 个）

当 G 在 IO 操作上阻塞：
→ M 和 G 分离
→ M 去执行其他 G
→ G 由 netpoller 等待
→ IO 就绪 → G 重新排队

→ 线程永不空等
```

---

## 一页纸总结

Go 的魔法 = goroutine（轻量）+ netpoller（异步 I/O）+ GMP（高效调度）。同步代码，异步性能。
