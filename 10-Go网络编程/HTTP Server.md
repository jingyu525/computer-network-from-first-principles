# HTTP Server

## Go HTTP Server 最小实现

```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello from Go HTTP Server")
    })

    http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
        name := r.URL.Query().Get("name")
        fmt.Fprintf(w, "Hello, %s!", name)
    })

    http.ListenAndServe(":8080", nil)
}
```

---

## Go HTTP Server 底层架构

```
net/http 内部：

1. net.Listen("tcp", ":8080") 创建 listener
2. Accept 循环取连接
3. 每个连接 → goroutine
4. 解析 HTTP 请求（Request）
5. 路由匹配（DefaultServeMux or 自定义）
6. 调用 Handler
7. 写回 Response

→ 每个请求一个 goroutine
→ 无需线程池
→ 并发天然支持
```

---

## 生产级配置

```go
server := &http.Server{
    Addr:         ":8080",
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
    Handler:      mux,
}
server.ListenAndServe()
```

---

## 一页纸总结

Go HTTP Server = net/http 包自动处理 TCP + HTTP 解析。你只写 Handler。
