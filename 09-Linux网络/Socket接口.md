# Socket 接口

## 为什么学习这一章

理解操作系统内核如何暴露网络功能给应用程序。

---

## 第一性原理

**Socket 是用户态和内核态网络协议栈之间的接口。**

---

## Socket 本质

```
每个 Socket 在内核中对应：
- 一个文件描述符（fd）
- 一个发送缓冲区
- 一个接收缓冲区
- 协议控制块（PCB）

Socket = fd + 缓冲区 + 协议状态
```

---

## Socket 系统调用

```c
int socket(int domain, int type, int protocol);
int bind(int sockfd, struct sockaddr *addr, int addrlen);
int listen(int sockfd, int backlog);
int accept(int sockfd, struct sockaddr *addr, int *addrlen);
int connect(int sockfd, struct sockaddr *addr, int addrlen);

ssize_t read(int fd, void *buf, size_t count);
ssize_t write(int fd, const void *buf, size_t count);

int close(int fd);
```

backlog 参数 = SYN 队列 + Accept 队列大小。

---

## 内核中的接收路径

```
NIC 收到数据
  ↓ 硬中断
网卡驱动 → sk_buff
  ↓ 软中断（NET_RX_SOFTIRQ）
IP 层处理
  ↓
TCP 层处理 → TCP 接收缓冲区
  ↓
Socket 层 → 唤醒等待的进程
  ↓
read() 返回数据
```

---

## 面试题

**Q：listen 的 backlog 参数是什么意思？**

★★★★☆

---

## 一页纸总结

Socket = 内核暴露的文件接口。read/write 操作网络，内核默默处理所有协议细节。
