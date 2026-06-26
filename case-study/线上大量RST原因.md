# 线上大量 RST 原因

## 什么是 RST

TCP RST = Reset，暴力断开连接，不经过四次挥手。

正常关：FIN → ACK → FIN → ACK
异常关：RST（直接断开）

---

## RST 产生的常见原因

### 1. 端口未监听

```
Client 连接一个没人监听的端口
→ Server 内核直接 RST
```

### 2. SYN 队列满

```
大量 SYN 攻击或请求 → backlog 满
→ 新 SYN 被丢弃或 RST
```

### 3. SO_LINGER

```go
// 设置了 SO_LINGER（linger time = 0）
// close() 时如果有未发送数据 → 直接 RST
```

### 4. 已关闭的连接收到数据

```
连接已关闭（四次挥手完成）
但还有数据延迟到达 → RST
```

### 5. 防火墙/负载均衡器

```
中间设备主动 RST：
- 健康检查失败
- Keep-Alive 超时
- 连接数限制
```

---

## 排查方法

```bash
# 统计 RST
netstat -s | grep reset

# 抓包看谁发的 RST
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-rst != 0'

# 实时监控
watch -n 1 'netstat -s | grep reset'
```
