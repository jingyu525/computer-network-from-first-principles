# 抓 TCP

## 实验目标

亲眼看到三次握手和四次挥手。

---

## 实验步骤

### 1. 启动抓包

```bash
sudo tcpdump -i lo0 -nn 'tcp port 8080' -w tcp-capture.pcap
```

### 2. 启动 Server

```go
// 一个简单的 TCP Echo Server
```

### 3. 启动 Client，连接并关闭

### 4. 用 Wireshark 打开 pcap 文件

观察：

```
SYN      → Seq=0, Flags=0x002
SYN+ACK  → Seq=0, Ack=1, Flags=0x012
ACK      → Seq=1, Ack=1, Flags=0x010
...
FIN      → Flags=0x001
ACK
FIN
ACK
```

---

## 要看到的关键点

- [ ] 三次握手：SYN → SYN+ACK → ACK
- [ ] Seq 号递增
- [ ] Ack 号确认
- [ ] 四次挥手：FIN → ACK → FIN → ACK
- [ ] TIME-WAIT 状态（netstat 查看）

---

## 一页纸总结

抓 TCP 三次握手和四次挥手，看 Seq/Ack 变化。
