# Wireshark

## 为什么学习这一章

纸上得来终觉浅。Wireshark 让你亲眼看到每一个 TCP 包、每一层协议头。

---

## 安装

```bash
# macOS
brew install wireshark

# Ubuntu
sudo apt install wireshark

# 或下载 GUI：https://www.wireshark.org/
```

---

## 基本使用

```
1. 选择网卡（如 en0、lo0）
2. 开始抓包
3. 过滤：
   - tcp → 只看 TCP
   - http → 只看 HTTP
   - tcp.port == 443 → 只看 HTTPS
   - ip.addr == 192.168.1.1 → 只看特定 IP
4. 点击包 → 查看各层解析
```

---

## 常用过滤

```
tcp.flags.syn == 1          # 只看 SYN
tcp.flags.fin == 1          # 只看 FIN
tcp.flags.reset == 1        # 只看 RST
http.request                # HTTP 请求
http.response               # HTTP 响应
dns                         # DNS 查询
```

---

## 一页纸总结

Wireshark = 网络学习的显微镜。每学一个协议，抓个包看看。
