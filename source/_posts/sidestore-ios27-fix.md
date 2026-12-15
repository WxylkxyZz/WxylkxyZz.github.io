---
title: "iOS 27.3 上 SideStore 登录 401/45063 怎么办：改一个标签，再让 Clash 回环续签"
date: 2026-12-15 10:32:00
categories:
  - "随笔"
tags:
  - "iOS"
  - "SideStore"
  - "LiveContainer"
  - "Clash"
  - "Mihomo"
aging: true
aging_days: 30
---

> 这是一次真实排障记录：SideStore 登录时反复报 `401` 和 `-45063`，好不容易登录成功，注册设备时又卡在 VPN 连接错误。最后发现，前面是请求头和旧身份不匹配，后面是本机配对服务没有回环通道。

**环境**：iPad12,1 · iOS 27.3 (24C65) · LiveContainer 3.8.15-Release · SideStore 0.7.0-20261206.542  
**安装方式**：iLoader（电脑侧装入 LiveContainer + SideStore 组合包）  
**记录时间**：2026-12

<!--more-->

## 问题现象

登录 SideStore 时一直失败，报错只有两种：

- `401`
- `-45063`

一开始我以为是网络或账号密码的问题，但换网络、反复重试都一样。后来确认，这两个错误其实是两个连续的坑：第一个卡在请求头，第二个卡在旧的 anisette 身份。

## 401 和 45063 分别是什么

苹果从 **2026-11-20** 起，在 GSA 边缘层拒绝 `X-MMe-Client-Info` 里的 `macOS;` 标签。

而 SideStore 默认的 Client Info 正好是：

```text
<MacBookPro18,3> <macOS;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
```

所以登录会直接返回 `401`。

把标签改掉之后，又可能出现 `45063`。这是因为 anisette 的 `adi.pb`——可以理解为这台“设备”在苹果那边注册的身份——还是用旧请求头签发的。请求头已经换了新名字，身份文件却还是旧的，两边对不上，于是继续报错。

还有一个容易踩的点：SideStore 会弹窗提示“修改 Anisette 配置会让当前 adi.pb 失效”，但它并不会自动帮你重置，**必须手动 Reset**。

## 修复顺序

下面的顺序不要乱。尤其是改 Client Info 和重置 `adi.pb`，少一步都可能继续报错。

### 1. 关闭 On-Device Anisette

进入：

```text
Settings → User Customizations → ANISETTE → On-Device Anisette
```

把它关闭。开着这个选项时，`401` 和 `45063` 很容易成对出现。

### 2. 更换 Anisette 服务器

进入：

```text
Settings → ADVANCED SETTINGS → Anisette Servers
```

选择 **SideStore (New)**，然后拉到最下面，关闭 **Enable Auto Rotation**。

### 3. 拉取新的 anisette 身份

进入：

```text
Settings → User Customizations → Anisette Client Configuration
```

拉到底部，执行 **Remote Server Sync → Fetch**，完成后点 **Save Overrides**。

如果 Fetch 超时，可以换 `mac-ani.jkcoxson.com`。2026 年 12 月初，`new.ani.sidestore.io` 曾经有波动。

### 4. 只改一个标签

还是在 Client Configuration 页面，找到 **X-Mme-Client-Info**。

把原来的：

```text
<MacBookPro18,3> <macOS;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
```

改成：

```text
<MacBookPro18,3> <Mac OS X;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
```

只把 `macOS;` 换成 `Mac OS X;`，其他字符不要动。改完点 **Save Overrides**。`User-Agent` 那一行不用改。

### 5. 重置 adi.pb

进入：

```text
Settings → User Customizations → Reset adi.pb
```

这里**必须勾选 “keep headers”**。如果不勾，就会恢复默认身份，前面改的 Client Info 也会被带回去，最后又回到 `401`。

### 6. 重启 SideStore，只登录一次

从后台彻底划掉 SideStore，重新打开，然后只点**一次** Sign in。

不要连点。连续尝试可能触发苹果限流，让问题变得更难判断。

## 登录过了，又卡在 VPN Connection Error

登录成功后，注册设备时又出现：

```text
Device Registration Error
VPN Connection Error: Socket(Custom { kind: UnexpectedEof, error: "early eof" })
Ensure LocalDevVPN is connected and running properly.
```

这说明 SideStore 找不到 `10.7.0.1:49152` 上的本机配对服务。

正常方案是装 LocalDevVPN，但 iOS 同时只允许一个 VPN。我的日常代理已经占了 VPN 位置，所以不能再靠 LocalDevVPN 解决。

### 让 Clash 内核把 10.7.0.1 反射回本机

如果用的是 mihomo 内核客户端，例如 Clash Mi、FlClash、Clash Verge，或者支持 JS 覆写的 Stash 类客户端，可以在覆写里加入：

```js
function main(config) {
  if (!config.tun) config.tun = {};
  var lb = config.tun["loopback-address"];
  if (!Array.isArray(lb)) lb = [];
  if (lb.indexOf("10.7.0.1") === -1) lb.push("10.7.0.1");
  config.tun["loopback-address"] = lb;

  if (!Array.isArray(config.rules)) config.rules = [];
  if (!config.rules.some(r => String(r).includes("10.7.0.1/32"))) {
    config.rules.unshift("IP-CIDR,10.7.0.1/32,DIRECT,no-resolve");
  }
  return config;
}
```

几个要点：

1. **TUN 模式必须开**。只走 HTTP 代理端口，不会经过这个回环通道。
2. 改完覆写后，要**断开 VPN 再重连**，隧道参数才会生效。
3. 只加 `IP-CIDR ... DIRECT` 规则不够。那只是让流量不走代理，包仍然会往路由方向发；没有隧道反射，最后还是 connection refused。
4. 如果配置里有 `route-address` 收窄范围，或者 `route-exclude-address` 包含 `10.0.0.0/8`，需要额外放行 `10.7.0.1/32`。
5. mihomo 上游目前只反射 **TCP**，而 SideStore 走的正是 TCP 49152，所以够用。

### SideStore 侧设置

进入：

```text
Settings → Connection Config
```

不要用 Local VPN 模式。Remote Endpoint 填 `10.7.0.1`，Remote Pairing Port 留空。

然后看 **Health Check**：Pairing File 应该是 Verified，设备应该是 Reachable。

## App 到底装在哪

这套组合里，SideStore 和 LiveContainer 的分工要分清：

- **SideStore**：只负责给 LiveContainer 本身续签，也就是 My Apps 里那条 LC+SS。
- **LiveContainer**：日常装 App 的地方。导入的 IPA 共用 LiveContainer 的签名，不占免费账号的 App ID 名额。免费账号 7 天只有 10 个 App ID，最多 3 个 App。

所以每周只需要刷新 SideStore 里的 LiveContainer 那一条，LiveContainer 里的 App 会跟着续命。

前提是已经在 LiveContainer 里做过：

```text
Settings → Import Certificate from SideStore
```

按钮变成 Remove Certificate，才算导入成功。

## 排错清单

| 现象 | 原因 | 处理 |
|---|---|---|
| 401 | Client Info 还是 `macOS;` | 改成 `Mac OS X;`，然后 Save Overrides |
| 45063 | `adi.pb` 是旧请求头签发的 | Reset adi.pb，并勾选 keep headers，然后重启 |
| 503 / 22411 | 用了 Pixel 7 或 Xcode 的 Client Info | 换回 `<MacBookPro…> <Mac OS X;…> <com.apple.AuthKit/1 (com.apple.akd/1.0)>` |
| early eof | 没有回环通道 | Clash 设置 `loopback-address: 10.7.0.1`，开启 TUN 并重连 VPN |
| 对端 IP 不可达 | 客户端太旧，不认识 loopback 键 | 升级客户端，或换支持 loopback 的客户端 |
| 刷新中断 | LocalDevVPN/回环没连，或不在 Wi-Fi | 连 Wi-Fi，确认 VPN 已连接，再重试 |

## 总结

这次排障可以压缩成三句话：

> `401` 是请求头标签问题，`45063` 是旧身份没有重签；两个一起改，才能过登录。  
> 过了登录还有 `10.7.0.1` 回环问题，让 Clash 的 TUN 反射它，就不需要 LocalDevVPN。  
> App 全装 LiveContainer，每周只刷 SideStore 里的 LiveContainer 一条。

这只是我在 iOS 27.3 和当时版本组合下的一次经验。SideStore、anisette 服务器和苹果的校验规则都可能继续变化，如果之后版本已经修复了默认 Client Info，就不一定还需要手动改。
