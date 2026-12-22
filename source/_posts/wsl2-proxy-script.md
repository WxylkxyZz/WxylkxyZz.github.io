---
title: WSL2 代理一键同步：一个小脚本搞定 Shell 和 Docker
date: 2026-12-22 10:00:00
tags:
  - WSL2
  - Docker
  - 代理
  - Shell
categories:
  - 工具
---

WSL2 用 NAT 模式时有个老问题：宿主机 IP 每次重启都可能变，代理地址写死在 `.bashrc` 里，过几天就失效。更麻烦的是，Shell 里设好了代理，Docker 拉镜像还是走不通，因为 Docker 客户端和守护进程各有一套代理配置。

我写了个小脚本 `set-proxy.sh`，source 一下，三处一起同步。

## 它做了什么

1. **自动探测宿主机 IP**：在 WSL2 里读默认路由的网关地址，那就是 Windows 宿主机；不在 WSL 里就回退到 `127.0.0.1`。
2. **设置 Shell 代理变量**：`http_proxy`、`https_proxy`、`all_proxy` 大小写各一份，`no_proxy` 排除 localhost 和宿主机 IP。
3. **同步 Docker 客户端配置**：用 Python 改 `~/.docker/config.json` 的 `proxies.default`，保留原有其他配置，原子写入不怕写一半。
4. **同步 Docker 守护进程**：写 systemd drop-in `/etc/systemd/system/docker.service.d/http-proxy.conf`，内容没变就不重启 Docker；需要 sudo 时用 `sudo -n`，没缓存凭据就只警告不卡住，Shell 代理照常生效。

## 用法

```bash
source ~/set-proxy.sh          # 默认 http://宿主机IP:7890
source ~/set-proxy.sh 1080     # 指定端口
source ~/set-proxy.sh 7890 socks5  # 指定协议
```

注意要 `source`，不能直接执行，否则环境变量只在子进程里生效。

放进 `.bashrc` 每次开终端自动同步：

```bash
source ~/set-proxy.sh
```

如果 Docker 守护进程提示 sudo 未缓存，先 `sudo -v` 再 source 一次即可；之后 IP 不变时脚本不会重复重启 Docker。

## 几个细节

- Docker 客户端配置用临时文件 + `os.replace` 原子替换，改坏配置的概率低；原配置解析失败时只警告，不覆盖。
- 守护进程 drop-in 先和现有文件比对，相同直接跳过，避免每次开终端都重启 Docker。
- `no_proxy` 里带上宿主机 IP，访问宿主机上的服务不绕代理。

一个脚本，三处代理，再也不用手动改 IP 了。
