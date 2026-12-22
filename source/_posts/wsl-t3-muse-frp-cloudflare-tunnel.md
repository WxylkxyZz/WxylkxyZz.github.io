---
title: 把 WSL2 里的 T3 Code 接到 Muse：FRP、Cloudflare Tunnel 与 IP 自动跟随
date: 2026-12-22 10:55:00
tags: [WSL2, T3 Code, FRP, Cloudflare Tunnel]
categories: [工具]
---

Windows 上的 T3 Code 已经通过 FRP 映射到了 VPS，Muse 也能正常通过 T3 配对链接连上。接下来想把 WSL2 里的另一个 T3 Code 也接给 Muse，听起来只是多映射一个端口，实际做下来踩到了几个典型问题：WSL IP 会变、`localhostForwarding=false`、FRP 成功但 VPS 端口不通、配对链接指向了错误的 localhost，以及公网明文传输。

最后我保留了两种入口：**FRP** 和 **Cloudflare Tunnel**。FRP 适合自己掌控 VPS 和端口；Cloudflare Tunnel 负责提供 HTTPS，并且不需要额外开放 VPS 入站端口。两者都可以连接到 Windows 上的 `127.0.0.1:3774`，再由 Windows 转发到 WSL 里的 T3 Code。

> 本文中的 VPS IP、域名、隧道 ID、配对码都用占位符表示。T3 配对链接等同于登录凭据，不要直接公开。

## 最终架构

Windows 上原有的 T3 Code 继续监听 `127.0.0.1:3773`，FRP 映射保持不变：

```text
Muse
  -> FRP 服务器:17773
  -> frps
  -> Windows frpc
  -> 127.0.0.1:3773
  -> Windows T3 Code
```

WSL2 里的 T3 Code 监听 `0.0.0.0:3774`。Windows 先用 `portproxy` 把本机的 `3774` 转发到 WSL 当前 IP：

```text
WSL T3 Code: 0.0.0.0:3774
        ^
        |
Windows portproxy: 127.0.0.1:3774 -> <WSL_IP>:3774
```

然后给 Muse 增加一条新的 FRP 入口：

```text
Muse
  -> FRP 服务器:17774
  -> frps
  -> Windows frpc
  -> 127.0.0.1:3774
  -> portproxy
  -> WSL T3 Code
```

同时增加一条 Cloudflare Tunnel 入口，直接复用 Windows 上的 `127.0.0.1:3774`：

```text
Muse
  -> https://t3-wsl.example.com
  -> Cloudflare 边缘
  -> Windows 上的 cloudflared
  -> 127.0.0.1:3774
  -> portproxy
  -> WSL T3 Code
```

这样原有 Windows T3 的 `3773 / 17773` 完全不需要动，WSL T3 使用独立的 `3774 / 17774` 或独立的 Cloudflare 域名。如果 Cloudflare Tunnel 已经满足需求，VPS 的 `17774` 甚至可以不放行。

## 1. 先确认监听和连通性

在 WSL 中查看 T3 是否真的监听在 IPv4 上：

```bash
ss -lntp
```

这里应该能看到类似：

```text
LISTEN 0 511 0.0.0.0:3774 0.0.0.0:* users:(("node-MainThread",...))
```

然后在 Windows 上分别测试：

```powershell
Test-NetConnection 127.0.0.1 -Port 3774
Test-NetConnection <WSL_IP> -Port 3774
```

如果 WSL IP 可以访问，但 Windows 的 `127.0.0.1:3774` 不通，不一定是 T3 有问题。WSL2 的 `.wslconfig` 里可能有：

```ini
[wsl2]
localhostForwarding=false
```

这时不要为了一个端口去改全局 WSL 网络设置。更稳妥的做法是只给 `3774` 加一条 Windows `portproxy`，避免影响已有的代理、Docker 和 WSL 桥接服务。

## 2. 给 frpc 增加 WSL 代理

保留原来的 `t3code` 代理，在 `frpc.toml` 里追加一个新的代理：

```toml
[[proxies]]
name = "t3code-wsl"
type = "tcp"
localIP = "127.0.0.1"
localPort = 3774
remotePort = 17774
```

修改前先备份，修改后先用配置文件校验，再重启服务：

```powershell
cp .\frpc.toml .\frpc.toml.bak
.\frpc.exe verify -c .\frpc.toml
Restart-Service frpc
```

日志里出现下面两行，说明 FRP 客户端已经接住了新代理：

```text
proxy added: [t3code t3code-wsl]
[t3code-wsl] start proxy success
```

这里有一个容易误判的地方：**`frpc` 显示 `start proxy success`，不代表公网一定可达。** 如果 VPS 的防火墙或云安全组只放行了 `17773`，那么 `17774` 仍然会超时。测试时要去掉本机代理，避免 HTTP 代理返回的 502 干扰判断：

```powershell
curl.exe --noproxy '*' -v http://<VPS_IP>:17774/api/auth/session
```

这次就是 `frpc` 日志正常，但 VPS 直连 `17774` 超时，最后确认还需要在 VPS 侧放行 TCP `17774`。

## 3. 用 portproxy 接管 WSL IP 变化

WSL2 的 IP 可能在重启后变化，所以不能让 `frpc.toml` 写死 `<WSL_IP>`。让 `frpc` 永远转发到稳定的 Windows 回环地址，再由 `portproxy` 跟随 WSL IP：

```powershell
netsh interface portproxy add v4tov4 `
  listenaddress=127.0.0.1 listenport=3774 `
  connectaddress=<WSL_IP> connectport=3774
```

查询当前规则：

```powershell
netsh interface portproxy show v4tov4
```

为了让这条规则自动跟随 WSL 重启，我加了一个 Windows 计划任务，每分钟检查一次 WSL 的 `eth0` IPv4；只有 IP 变化时才更新 `portproxy`。几个细节很重要：

- 先用 `wsl.exe --list --running` 判断 WSL 是否在运行，不要在 WSL 已停止时为了查 IP 把它唤醒。
- 用 `ip -4 -o addr show dev eth0` 只取 IPv4，不要解析整段 `ip addr` 输出。
- 监听地址只绑定 `127.0.0.1`，不要额外开放局域网端口。
- 计划任务要以最高权限运行，因为 `netsh interface portproxy` 需要管理员权限。
- **高权限计划任务不要执行普通用户可写的脚本。** 脚本应放在 `C:\ProgramData\T3WslProxy` 这类位置，并收紧 ACL：SYSTEM/Administrators 完全控制，普通用户只读和执行。

一个最小化的同步逻辑大概是这样：

```powershell
$running = (& wsl.exe --list --running 2>$null | Out-String) -replace "`0", ''
if ($running -notmatch 'Ubuntu-24\.04') { exit 0 }

$addr = & wsl.exe -d Ubuntu-24.04 -- ip -4 -o addr show dev eth0 |
  Out-String
$ip = [regex]::Match($addr, '\binet\s+(\d+\.\d+\.\d+\.\d+)/').Groups[1].Value

$show = & netsh.exe interface portproxy show v4tov4 | Out-String
$pattern = '(?m)^\s*127\.0\.0\.1\s+3774\s+(\S+)\s+3774\s*$'
$current = [regex]::Match($show, $pattern).Groups[1].Value

if ($current -eq $ip) { exit 0 }

if ($current) {
  & netsh.exe interface portproxy set v4tov4 `
    listenaddress=127.0.0.1 listenport=3774 `
    connectaddress=$ip connectport=3774
} else {
  & netsh.exe interface portproxy add v4tov4 `
    listenaddress=127.0.0.1 listenport=3774 `
    connectaddress=$ip connectport=3774
}
```

这样以后 WSL 重启导致 IP 变化时，只需要自动更新 `portproxy`，`frpc.toml` 不需要改，`frpc` 也不需要重启。

## 4. 接入 Cloudflare Tunnel

FRP 的 TCP 隧道只负责搬字节，不提供 TLS。直接使用 `http://<VPS_IP>:17774` 时，配对凭据、会话 Cookie、终端输出和文件内容都可能以明文经过公网。

我同时使用了 Cloudflare Tunnel，让 Muse 通过 HTTPS 域名访问 WSL T3。因为 Windows 上已经有 `127.0.0.1:3774` 的 `portproxy`，Cloudflare Tunnel 可以直接指向它，不需要让隧道感知 WSL IP。

### 快速验证

```powershell
cloudflared tunnel --url http://127.0.0.1:3774
```

它会输出一个临时的 `*.trycloudflare.com` 地址，适合验证链路，但不适合长期使用，因为地址不固定。

### 长期使用：Named Tunnel

长期使用时，给自己的域名建命名隧道。配置文件类似：

```yaml
tunnel: <TUNNEL_ID>
credentials-file: C:\Users\<USER>\.cloudflared\<TUNNEL_ID>.json

ingress:
  - hostname: t3-wsl.example.com
    service: http://127.0.0.1:3774
  - service: http_status:404
```

把域名解析到隧道，然后运行：

```powershell
cloudflared tunnel route dns t3-wsl t3-wsl.example.com
cloudflared tunnel run t3-wsl
```

确认稳定后，可以把它注册成 Windows 服务或后台任务随系统启动。注意不要把 Cloudflare API Token、隧道 JSON 凭据或 `.cloudflared` 目录提交到 Git。

如果用的是 **T3 Connect 自带的 cloudflared**，要区分一下：那是 T3 Connect 的托管 relay，不是自己部署的 Cloudflare Tunnel。本文的目标是 Muse 通过 T3 配对链接连接，所以用命名隧道暴露 `http://127.0.0.1:3774` 更直接，也更容易控制域名和 TLS。

有了 Cloudflare Tunnel 之后，公网入口可以统一为：

```text
https://t3-wsl.example.com
```

这样就不必为了 Muse 去开放 VPS 的 `17774`；FRP 入口可以保留作备用，或者继续只服务原有的 Windows T3。

## 5. 生成正确的 Muse 配对链接

T3 的配对链接不是简单地拿一个网址就能连。`--base-url` 必须是 Muse 实际能够访问的公网地址，而不是 WSL 里的 `127.0.0.1:3774`。

使用 Cloudflare Tunnel 时：

```bash
t3 auth pairing create \
  --base-url https://t3-wsl.example.com \
  --ttl 1h \
  --label muse
```

使用 FRP 时：

```bash
t3 auth pairing create \
  --base-url http://<VPS_IP>:17774 \
  --ttl 1h \
  --label muse
```

如果 FRP 前面已经加了 HTTPS 反向代理，就把 `--base-url` 换成对应的 `https://` 域名。然后把命令输出的 `/pair#token=...` 链接粘贴到 Muse 里。

几个安全注意点：

- 配对码是一次性凭据，不要反复拿同一个码调试；失效后重新生成。
- 用较短的 `--ttl`，例如 `1h`，不要长期保留永久配对码。
- 不要截图、发群或提交带 `#token=` 的完整配对链接。
- 如果链接泄露，用 `t3 auth pairing list` 找到对应令牌并 `revoke`。
- 云隧道和 FRP 都建议限制访问来源；如果走 Cloudflare，可以再加 Cloudflare Access 做一层身份校验。

## 6. 验证清单

配置完成后，我会按下面顺序验证，而不是只看服务是否启动：

### Windows 到 WSL

```powershell
curl.exe --noproxy '*' http://127.0.0.1:3774/api/auth/session
```

返回 `200`，并且响应里的会话 Cookie 带有 `t3_session_3774`，说明确实到了 WSL T3，不是原来的 Windows T3。

### 原有 Windows T3 未受影响

```powershell
curl.exe --noproxy '*' http://127.0.0.1:3773/api/auth/session
```

仍返回 `200` 和 `t3_session_3773`，说明原入口没有被新规则覆盖。

### FRP 与 VPS

查看 frpc 日志，确认 `t3code-wsl` 已经 `start proxy success`。然后绕过本机代理直接测试公网端口：

```powershell
curl.exe --noproxy '*' -o NUL -w "%{http_code}`n" `
  http://<VPS_IP>:17774/api/auth/session
```

如果这里超时，去检查 VPS 的云安全组和系统防火墙，而不是继续改本机 `frpc.toml`。

### 自动同步任务

```powershell
Get-ScheduledTask -TaskName 'T3 WSL PortProxy Sync'
Get-ScheduledTaskInfo -TaskName 'T3 WSL PortProxy Sync'
netsh interface portproxy show v4tov4
```

确认 `LastTaskResult` 为 `0`，并且 `portproxy` 的目标 IP 与当前 WSL `eth0` 一致。

### 其他服务保持正常

如果机器上还有 WSL 代理脚本或其他 WSL/Windows 桥接服务，要单独确认它们没有被改动：

```bash
systemctl is-active <原有桥接服务>
ss -lntp | grep ':3425'
```

这次方案只新增 `3774` 的 `frpc` 代理、`portproxy` 和对应同步任务，没有修改 `.wslconfig`、`set-proxy.sh` 或其他桥接服务。

## 踩坑总结

1. **`frpc` 成功不等于公网可达。** 客户端日志正常后，还要从公网侧绕过本机代理测试，VPS 防火墙是常见遗漏项。
2. **不要让 `frpc` 直接追 WSL IP。** Windows 回环地址保持固定，把动态 IP 的问题收敛到 `portproxy` 和一个小同步任务里。
3. **`localhostForwarding=false` 时别急着改全局配置。** 只针对目标端口做转发，风险更小。
4. **高权限计划任务必须执行受保护脚本。** 脚本放在普通用户可写目录，会形成持久化提权风险；放在 `ProgramData` 并限制 ACL 才合理。
5. **T3 配对链接需要正确的 `--base-url`。** 内网地址生成的链接，Muse 拿到手也连不上。
6. **FRP TCP 不加密，Cloudflare Tunnel 提供更合适的 HTTPS 入口。** 如果不想开放 VPS 端口，Cloudflare Tunnel 基本可以独立满足 Muse 的需求。
7. **隧道只是传输层，鉴权仍然是 T3 自己的配对流程。** 隧道通、首页返回 200，不代表已经完成配对；最终要看 Muse 能否用一次性配对链接建立会话。

最终效果是：原有的 Windows T3 入口保持不变，WSL2 里的 T3 通过独立端口和 Cloudflare HTTPS 域名接入 Muse；WSL 重启换 IP 时，Windows 会自动更新 `portproxy`，不需要再改 FRP 配置。
