# TCP 为什么导致 RT 变高

## 场景

```
服务 A 调用服务 B → P99 延迟 50ms

排查：B 服务处理只要 1ms
问：其余 49ms 花在哪？
```

---

## 可能的原因

### 1. TCP 重传

```
网络丢包 → TCP 超时重传（RTO 通常 200ms+）
→ 快重传（3 个重复 ACK，至少等 1 RTT）

查看重传率：
netstat -s | grep retrans
```

### 2. NAGLE 算法 + Delayed ACK

```
Nagle：凑满 MSS 才发
Delayed ACK：等 40ms 再 ACK

两者同时启用：
→ 小包发送延迟 40-200ms

解决：TCP_NODELAY
```

### 3. 连接池等待

```
连接池耗尽 → 等前面的请求释放连接
→ 阻塞在连接获取上

视连接池大小和 max_wait 配置
```

### 4. TCP 拥塞控制

```
网络拥塞 → cwnd 降低
→ 窗口变小 → 发送变慢
→ 即使 B 处理快，A 发过去也慢
```

---

## 排查方法

```bash
# 看 TCP 重传统计
watch -n 1 'netstat -s | grep retrans'

# 看具体连接状态
ss -tiepm

# 看 RTT 和 cwnd
ss -ti
```
