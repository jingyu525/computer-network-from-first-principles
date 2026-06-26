# net 包

## 为什么学习这一章

Go 的 `net` 包是对 Socket 的优雅封装。用几十行代码就能写高性能网络服务器。

---

## 核心接口

```go
// 监听 TCP
listener, _ := net.Listen("tcp", ":8080")
conn, _ := listener.Accept()

// 连接 TCP
conn, _ := net.Dial("tcp", "example.com:80")

// 读写
conn.Read(buf)
conn.Write(data)

// UDP
conn, _ := net.ListenUDP("udp", addr)
conn.ReadFromUDP(buf)
conn.WriteTo(data, addr)
```

---

## 关键理解

- `net.Conn` 是一个接口，TCP/UDP/Unix Socket 都实现它
- Go 的 Conn 自动支持 deadline（超时机制）
- `net.Dialer` 可以控制连接超时、本地地址等

---

## 一页纸总结

Go net 包 = 简洁的 Socket 封装。Listen + Accept + Read + Write。
