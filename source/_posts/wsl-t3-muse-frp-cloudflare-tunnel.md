---
title: 把 WSL2 里的 T3 Code 接到 Muse
date: 2026-12-22 10:55:00
tags: [WSL2, T3 Code, FRP, Cloudflare Tunnel]
categories: [工具]
---

Windows 上的 T3 Code 已经接给 Muse 了，再把 WSL2 里的另一个接进来，看着只是多映射一个端口，实际踩了四个坑：WSL IP 会变、`localhostForwarding=false`、FRP 成功但公网不通、配对链接指向 localhost。

最后留了两条入口：FRP 和 Cloudflare Tunnel。前者自己掌控 VPS，后者给 HTTPS 且不用开入站端口。两条都落到 Windows 的 `127.0.0.1:3774`，再转发进 WSL。

> IP、域名、配对码均为占位符。配对链接等于登录凭据，别公开。

## 架构

Windows T3 不动，继续 `3773 → FRP 17773`。WSL T3 监听 `0.0.0.0:3774`，Windows 用 portproxy 把 `127.0.0.1:3774` 转到 WSL 当前 IP。FRP 新增 `17774 → 127.0.0.1:3774`，Cloudflare Tunnel 直接指 `http://127.0.0.1:3774`。Tunnel 够用时，VPS 的 17774 甚至可以不开。

## 坑一：localhostForwarding 关了

WSL 里 `ss -lntp` 确认监听 `0.0.0.0:3774`，Windows 上测 WSL IP 通、`127.0.0.1:3774` 不通，多半是 `.wslconfig` 里 `localhostForwarding=false`。别为一个端口改全局网络，只加一条 portproxy：

```powershell
netsh interface portproxy add v4tov4 listenaddress=127.0.0.1 listenport=3774 connectaddress=<WSL_IP> connectport=3774
```

## 坑二：WSL IP 会变

frpc 写死 WSL IP 迟早失效。让 frpc 永远指稳定的 `127.0.0.1:3774`，动态 IP 交给 portproxy，再加个每分钟跑的计划任务跟随：WSL 没运行时别为了查 IP 把它唤醒；只取 eth0 的 IPv4；IP 没变就不动规则；脚本放 `C:\ProgramData` 并收紧 ACL，高权限任务执行用户可写脚本是提权洞。

frpc 追加代理：

```toml
[[proxies]]
name = "t3code-wsl"
type = "tcp"
localIP = "127.0.0.1"
localPort = 3774
remotePort = 17774
```

## 坑三：frpc 成功 ≠ 公网可达

日志 `start proxy success` 只说明客户端接住了。VPS 安全组没放行 17774，公网照样超时。验证要绕过本机代理：`curl.exe --noproxy '*' http://<VPS_IP>:17774/api/auth/session`，超时就去查防火墙，别继续改 frpc。

## 坑四：配对链接的 base-url

`--base-url` 必须是 Muse 能访问的公网地址，写 WSL 的 localhost 生成的链接拿到手也连不上：

```bash
t3 auth pairing create --base-url https://t3-wsl.example.com --ttl 1h --label muse
```

配对码一次性、短 TTL，别截图别提交；泄露了用 `t3 auth pairing list` 找到 revoke。

## 为什么还要 Tunnel

FRP 的 TCP 隧道不加密，配对凭据、Cookie、终端输出明文过公网。Cloudflare Tunnel 给 HTTPS 域名，指向已有的 `127.0.0.1:3774` 即可，不感知 WSL IP。临时验证用 `cloudflared tunnel --url http://127.0.0.1:3774`，长期用命名隧道绑自己的域名，凭据 JSON 别进 Git。

## 坑五：计划任务别闪窗、别用 BootTrigger

`powershell.exe -WindowStyle Hidden` 仍会闪黑框：控制台先创建再隐藏。改用无控制台的 `wscript.exe` + VBS，`WScript.Shell.Run(..., 0, True)` 窗口模式 0，计划任务动作 `wscript.exe //B //NoLogo run-hidden.vbs`。

自启动也别用 BootTrigger：WSL 发行版按 Windows 用户注册，SYSTEM 会话看不到。用 LogonTrigger 登录后跑一次，再加每分钟重复触发，`StartWhenAvailable` 防错过；frpc 注册服务 Automatic。T3 本身也要有登录启动项，否则只同步了 portproxy，后端没起照样连不上。

## 验证顺序

先 Windows 本地 curl 3774，响应 Cookie 带 `t3_session_3774` 才说明到了 WSL 那个；再确认 3773 仍是 `t3_session_3773` 没被覆盖；然后公网测 17774；最后看计划任务 `LastTaskResult` 为 0、portproxy 目标 IP 与 WSL eth0 一致。

一句话：固定回环地址做锚点，动态 IP 收敛到一个小同步任务，公网入口优先 HTTPS，配对链接写对 base-url。
