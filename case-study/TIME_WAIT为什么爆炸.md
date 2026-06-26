# TIME_WAIT 为什么爆炸

## 现象

```bash
$ ss -tan state time-wait | wc -l
30000
```

---

## 原因

TIME_WAIT 出现在**主动关闭方**。

```
反向代理场景：
Client → Nginx → Backend

Nginx 收到 Client 的请求，转发给 Backend
Backend 处理完，谁先关？

如果 Nginx 主动关：
→ Nginx 上产生 TIME_WAIT
→ 大量短连接请求 → TIME_WAIT 堆积
```

---

## TIME_WAIT 的影响

```
每个 TIME_WAIT 占用一个本地端口（约 60 秒）

主动关闭方可用端口：65535 - 1024 = 64511

如果每秒新建 2000 个连接，都在 60 秒内关闭：
→ 120000 个 TIME_WAIT
→ 端口不够用
→ 新连接无法建立
```

---

## 解决方案

```
1. 连接复用（Keep-Alive）
   Nginx: keepalive 32; （和后端的长连接池）

2. 让服务端主动关闭
   Nginx: proxy_set_header Connection "";

3. 内核参数
   net.ipv4.tcp_tw_reuse = 1（复用 TIME_WAIT 连接）

4. 减少 TIME_WAIT 时间
   net.ipv4.tcp_fin_timeout 调整
```
