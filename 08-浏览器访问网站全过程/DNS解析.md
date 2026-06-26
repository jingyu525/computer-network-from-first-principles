# DNS 解析

> 详见 [07-应用层/DNS.md](../07-应用层/DNS.md)

---

## 浏览器角度的完整 DNS 流程

```
1. 浏览器 DNS 缓存（chrome://net-internals/#dns）
2. OS DNS 缓存
3. /etc/hosts
4. 本地 DNS 服务器（递归）
5. 根 → 顶级 → 权威
```

---

## Prefetch 优化

```html
<link rel="dns-prefetch" href="//api.example.com">
```

浏览器提前解析 DNS，省去后续请求的 DNS 时间。
