# HTTPS 握手

> 详见 [07-应用层/TLS.md](../07-应用层/TLS.md)

---

## TLS 握手时间线

```
TLS 1.2：2-RTT
TLS 1.3：1-RTT（或 0-RTT 恢复）

优化：
- Session Resumption（会话恢复，跳过握手）
- OCSP Stapling（省去证书验证往返）
```
