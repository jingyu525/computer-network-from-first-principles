# TCP Server

## Go TCP Server 最小实现

```go
package main

import (
    "bufio"
    "fmt"
    "net"
)

func main() {
    listener, err := net.Listen("tcp", ":8080")
    if err != nil {
        panic(err)
    }
    defer listener.Close()

    fmt.Println("TCP Server listening on :8080")

    for {
        conn, err := listener.Accept()
        if err != nil {
            fmt.Println("accept error:", err)
            continue
        }
        go handleConn(conn) // 一个连接一个 goroutine
    }
}

func handleConn(conn net.Conn) {
    defer conn.Close()
    scanner := bufio.NewScanner(conn)
    for scanner.Scan() {
        line := scanner.Text()
        fmt.Println("received:", line)
        conn.Write([]byte("echo: " + line + "\n"))
    }
}
```

---

## Go TCP Server 的优雅设计

```
listener.Accept()
  ↓ 返回 net.Conn
  ↓
go handleConn(conn)
  ↓
一个 goroutine 处理一个连接
→ 简洁、高效、自然
```

---

## 关键点

1. Go 的 goroutine 很轻量（~2KB），一万个连接 = 一万个 goroutine = 没问题
2. `net.Conn` 的 Read/Write 默认阻塞，goroutine 自动挂起
3. Go 运行时用 netpoller（基于 epoll/kqueue）高效调度

---

## 一页纸总结

Go TCP Server = 一个 accept 循环 + goroutine per connection。简洁即高效。
