# sendfile

## 为什么学习这一章

sendfile 是 Linux 零拷贝的核心系统调用。理解它是理解 Nginx/Kafka 高性能的关键。

---

## sendfile 签名

```c
ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);
```

---

## 传统模式 vs sendfile

```
传统模式：
read(in_fd, buf, count);   // Disk → Kernel → User
write(out_fd, buf, count); // User → Kernel → NIC

sendfile 模式：
sendfile(out_fd, in_fd, offset, count); // Disk → Kernel → NIC
```

---

## sendfile + DMA Scatter/Gather

```
如果 NIC 支持 SG-DMA：

Disk → Read Buffer（DMA 拷贝）
     → 只传递文件描述符（不拷贝数据）
     → Socket Buffer 收集 Read Buffer 的指针
     → NIC 从 Read Buffer 直接读数据（DMA Gather）

真正的零拷贝！CPU 完全不碰数据。
```

---

## Go 中的零拷贝

```go
// Go 标准库的 io.Copy 支持 sendfile
// 当 src 是 *os.File, dst 是 *net.TCPConn 时自动使用

func proxyFile(conn net.Conn, filePath string) error {
    f, _ := os.Open(filePath)
    defer f.Close()
    _, err := io.Copy(conn, f)
    return err
}
// io.Copy 内部自动调用 sendfile
```

---

## 一页纸总结

sendfile = 文件描述符到文件描述符的直接传输。数据不经过用户态。
