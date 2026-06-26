# 计算机网络：第一性原理

> Computer Network From First Principles

**目标：**

不用背协议。
不用死记 OSI 七层。

只回答一个问题：

**数据，是如何从一台计算机，到达另一台计算机的？**

---

## 阅读时间

约 **1 天**

---

## 适合人群

- ✓ Golang
- ✓ Java
- ✓ 后端工程师
- ✓ 分布式开发
- ✓ 校招面试
- ✓ AI 工程师

---

## 主线

> **比特（Bit）→ 电信号 → 帧（Frame）→ IP 包（Packet）→ TCP 段（Segment）→ Socket → HTTP → 浏览器 → 分布式系统**

不是按传统教材去介绍协议，而是**沿着一份数据包的一生**来组织内容。

---

## 目录

| 章节 | 内容 |
|------|------|
| [00-学习路线](./00-学习路线/) | 一天学习路线、知识地图 |
| [01-网络到底是什么](./01-网络到底是什么/) | 为什么需要网络、第一性原理、信息如何表示 |
| [02-物理层](./02-物理层/) | 电信号如何传输、网线/光纤/WiFi、编码方式 |
| [03-数据链路层](./03-数据链路层/) | Frame 是什么、Ethernet、MAC 地址、交换机 |
| [04-IP网络层](./04-IP网络层/) | 为什么需要 IP、IPv4、IPv6、CIDR、NAT、ARP、ICMP |
| [05-路由](./05-路由/) | Router 是什么、路由表、路由算法、Internet 如何组成 |
| [06-TCP与UDP](./06-TCP与UDP/) | TCP 生命周期、三次握手、四次挥手、滑动窗口、流量控制、拥塞控制、超时重传、UDP |
| [07-应用层](./07-应用层/) | Socket、DNS、HTTP/1.1、HTTPS、TLS、HTTP/2、HTTP/3、WebSocket |
| [08-浏览器访问网站全过程](./08-浏览器访问网站全过程/) | 输入 URL 之后发生了什么、浏览器缓存、DNS 解析、TCP 连接、HTTPS 握手、HTTP 请求 |
| [09-Linux网络](./09-Linux网络/) | Socket 接口、epoll、IO 多路复用、零拷贝、sendfile |
| [10-Go网络编程](./10-Go网络编程/) | net 包、TCP Server、HTTP Server、Goroutine 模型 |
| [11-抓包实验](./11-抓包实验/) | Wireshark、tcpdump、抓 TCP、抓 HTTP、抓 HTTPS |
| [12-生产环境案例](./12-生产环境案例/) | RPC 为什么快、MySQL 连接池、Redis 网络模型、Nginx 负载均衡、CDN |
| [13-面试题](./13-面试题/) | 高频面试题、场景题、系统设计 |
| [14-实验代码](./14-实验代码/) | tcp-demo、udp-demo、http-demo、websocket-demo |

---

## 代码

所有 Demo 用 Go，每个不超过 200 行，重点讲原理。详见 [`code/`](./code/)。

## 实验

边学边验证，用 Wireshark 和 tcpdump 抓包。详见 [`experiments/`](./experiments/)。

## 案例分析

真实生产环境中的网络问题。详见 [`case-study/`](./case-study/)。

## 面试

按协议分类的面试题。详见 [`interview/`](./interview/)。

---

## 知识地图总览

```
                网络
                  │
        数据如何发送？
                  │
      ┌──────────────┐
      │              │
   怎么传         发给谁
 Physical          IP
      │              │
      └──────┬───────┘
             │
         TCP 可靠吗？
             │
        HTTP 如何通信？
             │
     浏览器访问网站全过程
             │
     Linux Socket
             │
        Go net 包
             │
      分布式 / RPC / K8s
```

---

## 关联项目

本仓库属于「第一性原理」系列：

- **计算机网络：第一性原理** ← 你在这里
- MySQL：第一性原理
- Redis：第一性原理
- Go：第一性原理
- 操作系统：第一性原理

---

## License

MIT
