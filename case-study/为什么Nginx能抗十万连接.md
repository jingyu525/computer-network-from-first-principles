# 为什么 Nginx 能抗十万连接

> 详见 [12-生产环境案例/Nginx负载均衡.md](../12-生产环境案例/Nginx负载均衡.md)

核心：epoll + 非阻塞 I/O + sendfile + Worker 进程模型。每个 Worker 是轻量级的事件循环引擎。
