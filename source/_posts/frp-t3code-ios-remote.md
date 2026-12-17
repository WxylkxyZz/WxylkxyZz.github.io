---
title: "用一个 frp 隧道把 T3 Code 接到 iPhone 上：从\"能连\"到\"配对成功\"中间隔着的五个坑"
date: 2026-12-17 10:30:00
categories:
  - "随笔"
tags:
  - "frp"
  - "T3 Code"
  - "iOS"
  - "远程开发"
aging: true
aging_days: 30
---

> 表面上只是把 `127.0.0.1:3773` 转发到公网。真正花时间的，是搞清楚 T3 Code 自己的鉴权到底怎么走——以及为什么一个"看不出问题"的 WebSocket 握手会让整条链路看起来是断的。

**环境**：Windows 10 IoT Enterprise LTSC 21H2 (10.0.19044) + frp 0.72.0（frpc 在 Windows / frps 在国内 VPS）+ T3 Code 0.1.14（Desktop，服务监听 `0.0.0.0:3773`）+ iPhone（App Store 版）
**最后更新**：2026-12-11

---

## 事情的起点

T3 Code 自带的 T3 Connect 用来远程连接体验不算好：要登录 T3 账号，走 Cloudflare 托管隧道，免费账户还有主机数量上限。我手上本来就有一台国内 VPS 在跑 frp，想着那就绕开 Connect，直接把自己的 T3 服务挂上去。

逻辑上很简单：

```
iPhone ──HTTP──> VPS:17773 ──frps──> frpc(Windows) ──> 127.0.0.1:3773(T3 Code)
```

frpc 的配置也就十来行，`localPort = 3773`、`remotePort = 17773`，健康检查打开，`systemctl` / 进程拉起来，公网访问一下首页 —— 200。

然后就卡住了。首页能开，但手机连不上；把流量在中间抓下来看，又好像都通了。下面是我把这句"连不上"拆开的全过程。**文中所有 IP、端口之外的凭据都用占位符代替，不涉及任何真实的 token 或密钥。**

---

## 坑 1：frp 只搬字节，鉴权是 T3 自己的事

第一反应是"隧道通了 = 能用了"。错。

访问 `GET /api/auth/session`，返回的不是"已登录"，而是：

```json
{
  "authenticated": false,
  "auth": {
    "policy": "remote-reachable",
    "bootstrapMethods": ["desktop-bootstrap", "one-time-token"],
    "sessionMethods": ["browser-session-cookie", "bearer-access-token", "dpop-access-token"],
    "sessionCookieName": "t3_session_3773"
  }
}
```

关键在 `"policy": "remote-reachable"`：**只要是从非本机地址过来的请求，T3 就要求凭据。** frp 把端口搬到了公网，非但不会让 T3 变宽松，反而正好触发了它的远程鉴权策略。

拿两个接口对比一下就很清楚：

| 请求 | 结果 |
|---|---|
| `GET /api/projects`（无凭据） | `401 EnvironmentAuthInvalidError / missing_credential` |
| `GET /api/projects`（带有效 cookie） | `200` |

所以接下来的问题不是"怎么让隧道通"，而是"怎么按 T3 的方式认证"。

---

## 坑 2：配对码不是 Bearer Token，得先"兑换"成 cookie

最直觉的做法是把配对码当 Bearer Token 塞进去：

```bash
curl -H "Authorization: Bearer <配对码>" https://<host>/api/projects
# 401
```

不通。去翻 T3 的源码（`apps/server/src/auth/http.ts`）才明白它的设计：配对码（pairing credential）是**一次性的引导凭据**，必须先兑换成一个会话，之后所有请求都靠那个会话 cookie 或后续签发的 bearer。

兑换接口是 `POST /api/auth/browser-session`，请求体的字段名是 `credential`：

```bash
curl -i -X POST "http://<host>:<port>/api/auth/browser-session" \
  -H "Content-Type: application/json" \
  --data '{"credential":"<配对码>"}'
```

返回 200，并且 `Set-Cookie`：

```
set-cookie: t3_session_3773=<...>; Path=/; Expires=...; HttpOnly; SameSite=Lax
```

拿到这个 cookie 再请求 `/api/projects`，200。**这里有个容易踩的细节**：配对码是一次性的，兑换成功后再兑换一次会返回 `invalid_credential`。所以调试时如果拿同一个码反复试，第二次开始永远是 401，很容易误判成"隧道坏了"。每次重新配对都要重新 `t3 auth pairing create` 生成新码。

另外注意 cookie 上**没有 `Secure` 标记**——因为这次请求是明文 HTTP。这一点在坑 4 会变成关键。

---

## 坑 3：WebSocket 握手返回 426，看着像隧道断了

会话 cookie 有了，`/api/projects` 也绿了，但 App 还是连不上实时通道。手动试一下 WebSocket：

```
GET /ws  (Upgrade: websocket, 带 cookie)
→ 426 Upgrade Required
```

426 这个状态码太有迷惑性了——它是"升级失败"，但原因是 T3 拒绝了这个**协议版本**。翻服务端代码（`hasCompatibleOrchestrationProtocol`）才发现，`/ws` 要求 query 里带协议版本：

```js
url.searchParams.get("orchestrationProtocol") === "2"
```

不带就返回：

```json
{ "code": "orchestration_protocol_incompatible",
  "message": "Update this client to one that supports orchestration protocol 2.",
  "orchestrationProtocolVersion": 2 }
```

带上 `?orchestrationProtocol=2` 再握手：

```
GET /ws?orchestrationProtocol=2  (带 cookie)
→ HTTP/1.1 101 Switching Protocols
```

成了。**教训**：排障时如果只看"426 不是 101"就下结论"反代把 WebSocket 掐了"，会白折腾很久。426 的响应体里其实写清楚了原因，只不过 curl 不带 body 时看不到。

顺带一提，这一路验证下来，frp 的 TCP 转发对 WebSocket 是**原生透明**的——不需要任何 HTTP 层的 Upgrade 配置，因为 frp 在 TCP 模式下根本不解析 HTTP。这和 Nginx/Caddy 反代要显式加 `Upgrade` / `Connection` 头完全是两回事。

---

## 坑 4：明文 HTTP 能跑，但代价是全程裸奔

链路通了，iPhone 也能连——因为 T3 的 iOS app 在 `Info.plist` 里设了 `NSAllowsArbitraryLoads = true`，允许任意 HTTP 明文加载。所以"能连"和"安全"是两件事。

明文的代价很具体：

- 配对码在 URL 的 `#token=` 里，会经过公网；
- 兑换出来的 `t3_session_3773` cookie 在明文请求头里；
- 所有 agent 指令、文件内容都在这条链路上走。

而修复的办法不是去改 T3，而是**在 T3 前面加一层 TLS 终结**。T3 服务端有个专门的处理（`src/requestUrl.ts`）：

```js
// honors X-Forwarded-Proto: https
// TLS-terminating proxies in front of the server (Tailscale Serve, tunnels) rely on it
const requestUrl = (request) =>
  toURL(request.headers["x-forwarded-proto"] === "https" &&
        request.protocol !== "https"
    ? request.modify({ protocol: "https" })
    : request);
```

也就是说，只要前面有一层代理传 `X-Forwarded-Proto: https`，T3 就会把 `t3_session_3773` 自动标成 `Secure`，不用改任何 T3 配置。

我的加固方案是 VPS 上用 Caddy 接 443，frps 只绑回环：

```toml
# frps.toml（VPS）
bindPort = 47000
auth.method = "token"
auth.token = "<换成强随机串>"

# 关键：代理端口只绑本机，公网只能经 Caddy 的 443 进来
proxyBindAddr = "127.0.0.1"
```

```
# Caddyfile
t3.example.com {
    reverse_proxy 127.0.0.1:17773
    # Caddy 默认转发 X-Forwarded-Proto: https
}
```

之后 `17773` 不再直接暴露公网，`47000`（frps 控制端口）也应该只放行自己的出口 IP。配对链接改成：

```bash
t3 auth pairing create --base-url https://t3.example.com --ttl 1h --label iphone
```

> 没域名又想加密的话，自签证书在 iOS 上要手动装描述文件信任，维护成本比上个域名还高，不划算。备案和证书这一步绕不开就绕不开。

---

## 坑 5：frpc 0.72 根本没有 Windows 服务模式

功能跑通了，剩一个运维问题：**重启后它不会自己起来。**

我检查了 HKLM/HKCU 的 Run 项、计划任务（含完整 XML）、服务列表、注册表服务项——全都没有 frpc 的痕迹。进程在 Session 0，父进程是 `svchost -k netsvcs`，是个手动拉起、后来变成孤儿的进程。

想当然地 `frpc install`：

```
Error: unknown command "install" for "frpc"
```

再看二进制，导入表里只有 `kernel32.dll`，没有 `golang.org/x/sys/windows/svc`，也没有 `svc.Run` ——**frp 官方发行版从来不带 Windows 服务功能**（那个 `StartServiceCtrlDispatcherW` 是 Go 运行时自带的，不是 frpc 在用）。所以必须靠外部包装器。

踩了两个包装器的坑：

- **NSSM 2.24**：在没有交互终端/标准输入被重定向的环境里会挂住不返回（我在脚本里调它，直接卡到超时）。不是不能用，但在自动化脚本里很别扭。
- **WinSW 2.12**：单文件 exe，读同名 XML 配置，`install / start / stop / status` 行为干净，日志滚动和失败重启都能在 XML 里声明。最后用的它。

`frpc-service.xml` 的核心：

```xml
<service>
  <id>frpc</id>
  <name>frp client (T3 Code relay)</name>
  <executable>D:\Software\frp\frpc.exe</executable>
  <arguments>-c "D:\Software\frp\frpc.toml"</arguments>
  <startmode>Automatic</startmode>

  <onfailure action="restart" delay="10 sec"/>
  <onfailure action="restart" delay="30 sec"/>
  <resetfailure>1 hour</resetfailure>

  <logpath>D:\Software\frp\logs</logpath>
  <log mode="roll-by-size">
    <sizeThreshold>10240</sizeThreshold>
    <keepFiles>8</keepFiles>
  </log>
</service>
```

安装（管理员）：

```powershell
.\frpc-service.exe install
sc config frpc start= auto
sc failure frpc reset= 3600 actions= restart/10000/restart/30000
.\frpc-service.exe start
```

验证方式是**真的 stop 一次再 start**，而不是只看"现在是 RUNNING"：

```
sc query frpc → STOPPED
sc query frpc → RUNNING
公网 :17773 → HTTP 200
frpc 日志 → login to server success / [t3code] start proxy success
```

---

## 附：iPhone 上还有个小陷阱

想省事直接点配对链接自动填好？App Store 版会**故意忽略**深链预填。源码里：

```js
// apps/mobile/src/features/connection/devAutoConnect.ts
export const pairingLinksAllowed = () =>
  __DEV__ || process.env.EXPO_PUBLIC_T3_BEHAVIOR_PROBE === "1";
```

注释写得很直白：生产构建忽略这个标志，"a link can never pair with an attacker-chosen host"。所以商店版只能**扫码**或**手动填 host + code**，指望 `t3code://pair?pairingUrl=...` 一点击就配好是不行的。

手动填的时候，host 一栏填 `IP:端口` 或域名即可（域名默认走 https，IP 字面量默认走 http），配对码填另一栏。

还有一个部署限制：T3 的 `/pair` 路由在解析时会把 `pathname` 归一成 `/`，所以**不要把服务部署在子路径**（比如 `example.com/t3/`），否则配对页和后续路由都会错乱。

---

## 最终形态与验证

| 检查项 | 结果 |
|---|---|
| 公网首页 | `200`，平均 ~160ms |
| `/pair` 页面 | `200` |
| 配对兑换 `POST /api/auth/browser-session` | `200` + `t3_session_3773` |
| `/api/projects` 无 cookie | `401 missing_credential` |
| `/api/projects` 有 cookie | `200` |
| `/ws?orchestrationProtocol=2` 有 cookie | `101 Switching Protocols` |
| frpc 服务 | `AUTO_START`，`LocalSystem`，失败自动重启 |
| 服务 stop→start 一轮 | 隧道恢复 200 |

---

## 复盘：真正省时间的是"别信表象"

1. **隧道通 ≠ 应用可用。** frp 只搬字节，鉴权、协议版本、cookie 安全属性都是应用层自己的事。每层都要单独验证。
2. **426 不是"反代坏了"。** 先读响应体。`orchestration_protocol_incompatible` 直接告诉你要带 `orchestrationProtocol=2`。
3. **配对码是一次性的引导凭据，不是长期 token。** 它要兑换成会话；调试时反复用同一个码只会得到 `invalid_credential`。
4. **cookie 的 `Secure` 取决于服务端"看到的"协议**，所以 TLS 终结层一定要传 `X-Forwarded-Proto`——T3 专门为此写了处理，说明这是预期用法。
5. **frp 官方没有 Windows 服务模式，别去翻 `install` 子命令。** 用 WinSW 包一层，并且用 stop→start 真实验证，而不是看当前状态。
6. **明文能跑，但别长期将就。** iOS 的 ATS 放开了让你能连，不代表这条链路上的 token 就该裸奔。

整个方案的"能用"只花了十几分钟，"搞清楚为什么有时候能用有时候不能"花了大半天。而后者才是下次出问题时真正能救命的部分。

> 补充：纯 frp 直连没有 T3 Connect 的后台推送和 Live Activities——App 被系统挂起后就收不到 agent 完成通知。要推送还是得让手机和主机都登录 Connect。这是"绕开 Connect"必须接受的代价。
