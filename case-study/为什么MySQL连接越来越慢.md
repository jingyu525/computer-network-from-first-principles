# 为什么 MySQL 连接越来越慢

## 现象

```
应用启动时：MySQL 查询 2ms
运行一小时后：MySQL 查询 50ms
重启应用：又变回 2ms
```

---

## 根因分析

### 1. TCP 连接状态恶化

```
连接池 → TCP 连接保持活跃
但长时间运行 → 可能有半死连接（对端已关闭，客户端不知道）

→ 查询时拿到死连接
→ TCP 超时（RTO）
→ 重试 → 延迟增加
```

### 2. 排查方法

```bash
# 看 MySQL 当前连接状态
SHOW PROCESSLIST;

# 看客户端连接状态
ss -tanp | grep 3306

# 看是否有 TIME_WAIT 堆积
ss -tan state time-wait | wc -l
```

### 3. 解决方案

```
- 连接池 max_lifetime：定期回收旧连接
- connection_test_query：借出前验证连接
- TCP Keep-Alive：系统层面检测死连接
- MySQL wait_timeout 调长：避免服务端主动断开
```
