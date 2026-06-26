# tcpdump

## 为什么学习这一章

服务器上没有 GUI。tcpdump 是命令行的 Wireshark。

---

## 基本用法

```bash
# 监听所有流量
sudo tcpdump -i eth0

# 只看 TCP 80 端口
sudo tcpdump -i eth0 tcp port 80

# 看指定主机
sudo tcpdump -i eth0 host 192.168.1.1

# 保存为 pcap 文件（可导入 Wireshark 分析）
sudo tcpdump -i eth0 -w capture.pcap
```

---

## 常用选项

```bash
-n     # 不解析域名（更快）
-vv    # 详细信息
-X     # 显示包内容（hex + ASCII）
-A     # 显示包内容（ASCII）
-c 10  # 只抓 10 个包
```

---

## 典型用例

```bash
# 抓 HTTP 请求
sudo tcpdump -A -i eth0 'tcp port 80 and (((ip[2:2] - ((ip[0]&0xf)<<2)) - ((tcp[12]&0xf0)>>2)) != 0)'

# 只抓 SYN 包
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'

# 抓 DNS 查询
sudo tcpdump -i eth0 udp port 53
```

---

## 一页纸总结

tcpdump = 命令行抓包神器。服务器排查问题必备。
