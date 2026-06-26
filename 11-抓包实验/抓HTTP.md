# 抓 HTTP

## 实验目标

看到完整的 HTTP 请求和响应。

---

## 实验步骤

```bash
# 1. 启动抓包
sudo tcpdump -i eth0 -w http.pcap

# 2. 发起一个简单的 HTTP 请求
curl http://localhost:8080
```

---

## 观察

```
GET / HTTP/1.1
Host: localhost:8080

200 OK
Content-Type: text/plain

<空行>
```

---

## 一页纸总结

HTTP 到底是什么？请求行 + 状态行 + 响应体。
