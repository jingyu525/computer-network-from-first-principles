# Socket

## 为什么学习这一章

Socket 是应用程序和 TCP/IP 协议栈之间的**接口**。你在代码中 `socket()` → `bind()` → `listen()` → `accept()`，就是在操作它。

---

## 第一性原理

**应用程序如何告诉操作系统「我要收发网络数据」？**

---

## Socket 是什么

Socket = IP 地址 + 端口号，是进程间网络通信的端点。

```
Socket = IP:Port

例如：192.168.1.5:8080
```

---

## Socket 本质 = 文件描述符

```
Linux 中，一切皆文件。

Socket 也是一个 fd（file descriptor）

你可以对 Socket 做：
- read()  → 接收数据
- write() → 发送数据
- close() → 关闭连接
```

这就是「用文件操作接口做网络编程」的精妙设计。

---

## TCP Socket 流程

```
Server                          Client
  │                               │
  socket()                     socket()
  │                               │
  bind()                          │
  │                               │
  listen()                        │
  │                               │
  accept() ◄───────────────── connect()
  │                               │
  read()  ◄───────────────── write()
  │                               │
  write() ─────────────────► read()
  │                               │
  close()                      close()
```

---

## 端口号

```
16 位无符号整数 → 0 ~ 65535

知名端口：0~1023（HTTP=80, HTTPS=443, DNS=53, SSH=22）
注册端口：1024~49151
动态端口：49152~65535（客户端临时端口）
```

---

## 面试题

**Q：Socket 是什么？**

★★★★★

答：内核提供的网络编程接口，本质是一个文件描述符。

---

## 一页纸总结

Socket = 内核暴露给应用的网络 API。用「读文件」的方式做网络编程。
