---
title: "使用 Clash Verge Rev 让多个浏览器环境走不同节点"
date: 2026-12-02 17:38:50
categories:
  - "随笔"
tags:
  - "Clash Verge Rev"
  - "代理"
  - "Mihomo"
aging: true
aging_days: 30
---

## 一、问题背景

在使用多开浏览器或多个独立浏览器环境时，经常会遇到一个问题：

> 虽然创建了多个浏览器环境，但所有环境的公网 IP 都一样。

原因通常是所有浏览器都使用了同一个 Clash 本地代理端口，例如：

```text
127.0.0.1:7890
```

Clash 的这个端口只有一个当前出口节点，因此所有浏览器最终都会从同一个节点访问网站。

<!--more-->

想要实现：

```text
浏览器 A → 日本节点
浏览器 B → 美国节点
浏览器 C → 新加坡节点
```

就需要为不同节点创建不同的本地代理端口。

## 二、SOCKS5 和 SS 节点的区别

刚开始容易把 SOCKS5 和 SS 混为一谈，但它们并不是完全同一层的概念。

### SOCKS5

SOCKS5 是一种代理连接协议，通常用于让浏览器或其他软件连接代理服务器。

例如：

```text
socks5://127.0.0.1:7891
```

### SS/Shadowsocks

SS 是一种加密代理协议，通常作为 Clash 中的远程节点类型使用。

一个 SS 节点可能包含：

```text
服务器地址
端口
密码
加密方式
```

实际连接关系是：

```text
浏览器
  ↓ SOCKS5
Clash 本地代理端口
  ↓ SS 加密连接
远程 SS 节点
  ↓
目标网站
```

因此可以简单理解为：

```text
SS：Clash 连接远程节点的方式
SOCKS5：浏览器连接本地 Clash 的方式
```

浏览器通常不直接连接 SS 节点，而是连接 Clash 暴露出来的 HTTP、SOCKS5 或 Mixed 端口。

## 三、Clash Verge Rev 的解决方案

Clash Verge Rev 使用 Mihomo 内核，支持通过 `listeners` 创建多个本地监听端口。每个监听端口可以固定连接到指定节点。

最终效果如下：

```text
127.0.0.1:17901 → 日本节点
127.0.0.1:17902 → 美国节点
127.0.0.1:17903 → 新加坡节点
```

## 四、配置 listeners

在 Clash Verge Rev 中，可以通过设置里的监听器功能配置，也可以使用扩展配置。较新版本将原来的 Merge 配置称为“扩展配置”。

配置示例：

```yaml
listeners:
  - name: browser-japan
    type: mixed
    listen: 127.0.0.1
    port: 17901
    proxy: "JP_Company"

  - name: browser-us
    type: mixed
    listen: 127.0.0.1
    port: 17902
    proxy: "美国-澜森"

  - name: browser-singapore
    type: mixed
    listen: 127.0.0.1
    port: 17903
    proxy: "新加坡节点"
```

### 参数说明

- `name`：监听器名称，可以自定义。
- `type: mixed`：Mixed 类型同时支持 HTTP 和 SOCKS5。Mihomo 文档说明，Mixed 端口可以接受 HTTP(S) 和 SOCKS5 连接。
- `listen: 127.0.0.1`：只允许本机访问，适合 Clash 和浏览器运行在同一台电脑上的情况。
- `port`：本地监听端口，每个监听器必须使用不同端口，并且端口不能被其他程序占用。
- `proxy`：指定这个本地端口实际连接的节点。这里的名称必须和 Clash Verge Rev 中的节点名称完全一致。

如果希望固定走某个节点，不要填写一个会自动切换的代理组，而应填写具体节点名称。

## 五、浏览器中的代理配置

配置完成后，不同浏览器环境分别使用不同的本地端口。

### 浏览器环境 A

```text
代理类型：SOCKS5
地址：127.0.0.1
端口：17901
```

### 浏览器环境 B

```text
代理类型：SOCKS5
地址：127.0.0.1
端口：17902
```

### 浏览器环境 C

```text
代理类型：SOCKS5
地址：127.0.0.1
端口：17903
```

因为 `type: mixed` 同时支持 HTTP 和 SOCKS5，所以也可以选择 HTTP 类型进行连接。

## 六、测试代理是否生效

可以使用 PowerShell 测试每个端口。

测试第一个端口：

```powershell
curl.exe --proxy socks5h://127.0.0.1:17901 https://api.ipify.org
```

测试第二个端口：

```powershell
curl.exe --proxy socks5h://127.0.0.1:17902 https://api.ipify.org
```

如果两个命令返回不同的公网 IP，说明两个端口已经成功连接到不同节点。

`socks5h` 中的 `h` 表示域名解析也通过代理完成，可以减少本地 DNS 泄漏问题。

## 七、遇到的典型错误

### 错误一：监听地址和测试地址不一致

例如配置中写的是：

```yaml
listen: 127.0.0.1
```

但是测试时填写：

```text
SOCKS5 192.168.1.103:17901
```

这会导致连接失败。

如果 Clash 和浏览器在同一台电脑上，应该使用：

```text
SOCKS5 127.0.0.1:17901
```

不能把 `127.0.0.1` 和局域网地址 `192.168.1.103` 混用。

### 错误二：节点名称不完全一致

例如实际节点叫：

```text
美国-澜森
```

但配置中写成：

```text
美国澜森
```

或者使用了不同的连接符，都可能导致节点匹配失败。

建议直接复制 Clash Verge Rev 中显示的节点名称，并使用引号：

```yaml
proxy: "美国-澜森"
```

### 错误三：多个监听器使用了同一个端口

下面这种配置是不正确的（两个监听器用了同一个端口）：

```yaml
listeners:
  - name: browser-japan
    port: 17901
  - name: browser-us
    port: 17901
```

每个监听器都要使用不同的端口：

```yaml
listeners:
  - name: browser-japan
    port: 17901
  - name: browser-us
    port: 17902
  - name: browser-singapore
    port: 17903
```

### 错误四：把控制端口当成代理端口

Clash 中可能存在：

```text
mixed-port
socks-port
external-controller
```

其中 `external-controller` 是控制 API 端口，不是给浏览器使用的代理端口。浏览器应该连接 `listeners` 创建的端口，或者 Clash 的 HTTP/SOCKS/Mixed 代理端口。

## 八、如果需要让局域网其他设备使用

如果浏览器运行在另一台电脑上，才需要使用局域网 IP，例如：

```text
192.168.1.103:17901
```

此时监听地址不能再使用：

```yaml
listen: 127.0.0.1
```

而应改为：

```yaml
listen: 0.0.0.0
```

同时需要允许局域网访问，并在 Windows 防火墙中放行对应端口。

但如果浏览器和 Clash 在同一台电脑上，建议始终使用：

```text
127.0.0.1
```

这样不会把代理端口暴露给局域网中的其他设备。

## 九、最终效果

配置完成后，整体结构如下：

```text
浏览器 A
  ↓ SOCKS5 127.0.0.1:17901
Clash Verge Rev
  ↓
日本节点
  ↓
目标网站
```

```text
浏览器 B
  ↓ SOCKS5 127.0.0.1:17902
Clash Verge Rev
  ↓
美国节点
  ↓
目标网站
```

```text
浏览器 C
  ↓ SOCKS5 127.0.0.1:17903
Clash Verge Rev
  ↓
新加坡节点
  ↓
目标网站
```

核心经验可以总结为：

> 一个本地代理端口通常对应一个当前出口。想让不同浏览器走不同节点，就需要创建多个本地监听端口，并把每个端口固定到不同的 Clash 节点。
