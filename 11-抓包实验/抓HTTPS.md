# 抓 HTTPS

## 实验目标

观察 TLS 握手过程。HTTPS 数据是加密的，但 TLS 握手本身是可见的。

---

## 实验步骤

```bash
sudo tcpdump -i eth0 -w https.pcap 'host www.baidu.com'
curl https://www.baidu.com
```

---

## Wireshark 观察

```
Client Hello       → 支持的加密套件
Server Hello       → 选定的加密套件
Certificate        → 服务端证书
Server Key Exchange
Server Hello Done
Client Key Exchange
Change Cipher Spec → 以后都是加密的
Encrypted Data     → 无法看到内容
```

---

## 关键点

- [ ] Client Hello 里的 SNI 字段（服务端用这个选证书）
- [ ] Server Hello 里的证书信息
- [ ] Change Cipher Spec 之后全加密
- [ ] 对比 TLS 1.2 和 TLS 1.3 的握手次数

---

## 一页纸总结

HTTPS 抓包看 TLS 握手。握手完后全加密，看不到内容。
