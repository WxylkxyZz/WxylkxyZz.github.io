---
title: 拆一台 Electron 应用的授权体系：Typora 1.14 激活机制剖析
date: 2026-01-01
private: true
tags: [逆向, Electron, asar, 授权模型, 笔记]
---

# 拆一台 Electron 应用的授权体系

> 这篇只记录分析过程与设计取舍，不附带私钥、不带成品工具。
> 目标不是「如何激活某个软件」，而是**一个只带公钥的客户端，凭什么能判定自己已被合法授权**——以及这个判定链在哪几处是软的。

<!--more-->

---

## 零、先立一个框架

任何本地授权体系，本质上是客户端在回答一个问题：**「我该不该相信自己已被授权？」**

这个问题有三种回答方式，决定了整个攻防的形态：

1. **服务端裁定**。客户端什么都不判断，每次启动把凭证丢给服务器，服务器说行就行。这种几乎没有本地突破口，除非你能伪造服务端。
2. **本地自决**。客户端自己拿着凭证和公钥/密钥/算法，本地算出结论。这种一定有突破口，因为**判断逻辑和判断依据都在你手上**。
3. **混合**。本地自决，但定期向服务器对账，对不上就撤销。

Typora 1.14 属于第三种，而且做了一层额外的自我保护：**它还会检查自己的程序文件有没有被改过**。

所以完整的判定链是三道关，缺一不可：

```
启动
 ├─ 关一：完整性自检      我自己的代码是原版吗？
 ├─ 关二：许可证验签      这张证是我们签发的吗？
 └─ 关三：网络续约对账    服务器认不认这张证？
```

三道关全过，才算已激活。任何一道不过，弹窗、水印、撤激活三选一。

**这就是全篇的骨架。** 后面每一章对应一道关，讲它怎么判断、软在哪里、以及为什么选择那种方式绕过而不是另一种。

---

## 一、关二先行：许可证是怎么验的

之所以先说关二，是因为它是整个体系的**根**。搞清楚验签模型，才知道「伪造一张证」到底可不可行。

### 1.1 一个关键的架构事实：客户端只有公钥

Typora 的许可证存放在注册表：

```
HKCU\Software\Typora\SLicense
```

值是字符串，形态是：

```
<base64 密文>#<类型>#<日期>
```

比如 `<一长串 base64>#1#11/3/2025`。

客户端启动后做的事，用伪代码写出来是这样：

```js
const blob = regGet("HKCU\\Software\\Typora", "SLicense");   // "<密文>#1#<date>"
const cipher = Buffer.from(blob.split("#")[0], "base64");
const plain  = crypto.publicDecrypt(BUILTIN_PUBLIC_KEY, cipher);  // ← 关键这一行
const lic    = JSON.parse(plain);
// 之后比对 lic.fingerprint 与本机指纹、lic.version 与当前版本、lic.date 等
```

注意这里用的是 **`publicDecrypt`**，不是 `verify`。

这两个 API 的区别，是整篇文章里最重要的一个技术点：

- `crypto.verify(algorithm, data, publicKey, signature)` —— 标准签名校验。签名是「数据 + 私钥」算出的**摘要签名**，公钥只能验，不能还原出原始数据。
- `crypto.publicDecrypt(key, buffer)` —— 用公钥**解密**一段「被私钥加密」的数据，能还原出完整明文。

也就是说，Typora 用的不是标准签名方案，而是最朴素的 **「私钥加密、公钥解密」**：

```
签发端：cipher = privateEncrypt(private.pem, JSON明文)
验证端：明文  = publicDecrypt(public.pem, cipher)
```

**这个设计的性质是：谁持有能解开的那个私钥，谁就能签发。** 而私钥在官方手里，客户端只内置公钥。

于是结论非常直接：

> 我要让客户端认可我签的证，不需要伪造官方私钥（RSA-2048 做不到），
> 我需要的是**让客户端改用另一把公钥来验**——那把公钥对应的私钥在我手上。

这不是「破解加密」，这是**替换信任锚**。两者的难度差了几个数量级。

### 1.2 自建一对密钥

```bash
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem
```

`private.pem` 留着签发，`public.pem` 的内容内联进钩子代码。就这两件事。

这里有个容易踩的细节：`privateEncrypt` 配 `RSA_PKCS1_PADDING` 时，**明文长度受限于密钥长度**。RSA-2048 加 PKCS#1 v1.5 填充，明文上限是 245 字节（256 - 11）。许可证那段 JSON 必须控制在这个体积内——邮箱、许可证号、指纹、机器 GUID、版本、日期，六个字段刚好塞得下。如果哪天加了字段撑破 245 字节，签名会直接抛错，这是设计时必须先算好的约束。

### 1.3 明文长什么样

签发的 JSON 结构（从验签后的比对逻辑能反推出来）：

```json
{
  "email":       "xxx@example.com",
  "license":     "XXXXXX-XXXXXX-XXXXXX-XXXXXX",
  "fingerprint": "A1b2C3d4E5",
  "deviceId":    "8f3a...-....-....-....-............",
  "version":     "1.14.10",
  "date":        "11/3/2025"
}
```

几个值得注意的地方：

- `deviceId` 是**明文 MachineGuid**，不是哈希。也就是说这张证里带着签发机器的原始标识。
- `fingerprint` 是从 MachineGuid 派生的短指纹，才是真正参与比对的字段。
- `date` 的格式是 `M/D/YYYY`，不是补零的 ISO 格式。这种手工拼的格式一旦搞错，验签能过但日期比对会出问题。
- `version` 是**读目标 asar 里的 `package.json` 动态取值**的，不是写死。这一点很关键，后面第六章展开。

### 1.4 指纹算法

从本机真实 MachineGuid 派生，不需要任何手工配置：

```js
function machineGuid() {
  // reg query HKLM\SOFTWARE\Microsoft\Cryptography /v MachineGuid
  const out = execFileSync("reg", ["query",
    "HKLM\\SOFTWARE\\Microsoft\\Cryptography", "/v", "MachineGuid"],
    { encoding: "utf8" });
  return out.match(/MachineGuid\s+REG_SZ\s+([0-9a-fA-F-]{36})/)[1];
}

function fingerprint(guid) {
  const h = crypto.createHash("sha256").update(guid + "typora").digest("base64");
  return h.slice(0, 10).replace(/[/=+-]/g, "a");
}
```

拆开看：

1. `sha256(guid + "typora")` —— 加了个固定盐 `typora`，防止有人拿公开的 MachineGuid 哈希表直接反查。
2. base64 后取**前 10 个字符**。
3. `replace(/[/=+-]/g, "a")` —— 把 base64 里可能出现的 `/ = + -` 全部替换成 `a`。

第 3 步是很有代表性的工程妥协：把 base64 的特殊字符压掉，让指纹变成纯粹 `[A-Za-z0-9]` 的短串，方便塞进注册表、URL、日志而不用转义。代价是**信息量损失**——原本 10 个字符约 60 bit，替换后出现碰撞的概率上升。但 10 位字符用作「同一台机器的软绑定」已经足够，官方显然不指望它抗穷举。

> 这个算法是我按代码行为复现的，不是从官方文档读来的。验证方式是：钩子里挂一层 `crypto.createHash` 观察，把客户端自己算指纹时的输入和输出都打出来，两边一比就确认了。

顺带记一下这个观察钩子，它是逆向期的通用技巧：

```js
const origCreateHash = crypto.createHash;
crypto.createHash = function () {
  const h = origCreateHash.apply(this, arguments);
  const parts = [];
  const u = h.update.bind(h);
  h.update = function (d) {
    try { parts.push(Buffer.isBuffer(d) ? d.toString("utf8") : String(d)); } catch (e) {}
    return u.apply(this, arguments);
  };
  const dg = h.digest.bind(h);
  h.digest = function () {
    const out = dg.apply(this, arguments);
    if (parts.indexOf("typora") !== -1) {          // ← 只打印带盐的那次，避免刷屏
      console.log("parts=", parts, "fp=", out.toString("base64"));
    }
    return out;
  };
  return h;
};
```

关键在 `parts.indexOf("typora") !== -1` 这个过滤。全局记录哈希调用会把日志淹没，只有带上那个盐的调用才是有价值的信号。

### 1.5 验签替换的具体实现

核心思路一句话：**内置公钥优先，失败才回退到本地公钥。**

```js
const LOCAL_PUB = [
  "-----BEGIN PUBLIC KEY-----",
  "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAnkRYlvtnmf30WJN...",
  // ... 与 private.pem 配对的那把
  "-----END PUBLIC KEY-----",
].join("\n");

const origPubDec = crypto.publicDecrypt;
crypto.publicDecrypt = function (key, buffer) {
  try {
    return origPubDec.apply(this, arguments);        // ← 先走原路径
  } catch (e) {
    return origPubDec.call(this, LOCAL_PUB, buffer); // ← 失败了才换钥匙
  }
};
```

**为什么是「先试内置、失败回退」而不是「直接换掉钥匙」？**

因为这是我做的一个兼容性选择，而不是必须的做法。直接替换也能跑，但会带来两个副作用：

1. 如果哪天用户买了正版、或者程序内部有别的地方也用 `publicDecrypt` 处理别的数据，直接替换会把那条路径一起干掉。
2. 排查问题时，「原路径能用」意味着多一层保险：一旦回退逻辑本身写错，正版路径仍然活着，不至于把整个应用搞崩。

代价是每次验签都要先抛一次异常再走回退。异常在 V8 里不算贵，一次启动只触发一两次，完全可以接受。这是一种典型的「用一点性能换容错」的工程取舍。

到这里，关二就算过了：客户端能解开我签的证，字段比对全对，它认为「这是官方签发的」。

但紧接着问题来了——**它发现自己的代码被动过了。**

---

## 二、关一：完整性自检，以及为什么"改文件"这条路走不通

### 2.1 asar 是什么

Electron 的 `app.asar` 不是压缩包，是**归档 + 索引**的结构。它把所有源码文件按顺序拼在一个大文件里，前面放一份 JSON 头描述每个文件的偏移和长度。

结构可以这样拆：

```
┌──────────────────────────────────────┐
│ 0x00  uint32 LE = 4                  │  ← Pickle 载荷长度（固定 4）
├──────────────────────────────────────┤
│ 0x04  uint32 LE = headerBufLen       │  ← 头部 Pickle 的总长度
├──────────────────────────────────────┤
│ 0x08  headerBuf (长度 headerBufLen)  │
│        ├─ uint32 LE = jsonLen+...    │  ← Pickle 自身载荷长度
│        ├─ uint32 LE = jsonLen        │  ← 字符串长度
│        └─ jsonLen 字节的 UTF-8 JSON  │  ← 文件树
├──────────────────────────────────────┤
│ dataStart = 8 + headerBufLen         │  ← 数据区起点
│        ├─ 条目A  @ dataStart + off_A │
│        ├─ 条目B  @ dataStart + off_B │
│        └─ ...                        │
└──────────────────────────────────────┘
```

那个 JSON 是一棵树，目录是 `{"files": {...}}`，文件是叶子：

```json
{
  "files": {
    "package.json":    { "size": 1234, "offset": "0" },
    "launch.dist.js":  {
      "size": 1383,
      "offset": "1234",
      "integrity": {
        "algorithm": "SHA256",
        "hash": "3f2a...",
        "blocks": ["3f2a..."]
      }
    }
  }
}
```

**`integrity` 就是第一道自检。** Electron 在加载归档时会核对每个条目的哈希。你改了 `launch.dist.js` 的字节，哈希对不上，加载就会被拒。

### 2.2 重打包时必须在同一事务里做完的四件事

很多人第一次改 asar 会失败在「改了内容没改元数据」。实际上改一个文件会连锁影响四样东西：

**第一件：条目自身的哈希。**

```js
if (entry.integrity && entry.integrity.algorithm === "SHA256") {
  const h = require("crypto").createHash("sha256").update(newLaunch).digest("hex");
  entry.integrity.hash = h;
  entry.integrity.blocks = [h];
}
```

注意 `blocks` 也要一起改。`blocks` 是分块哈希数组，小文件通常只有一个块，所以是 `[整文件哈希]`。只改 `hash` 不改 `blocks`，某些版本的校验会用 `blocks` 而非 `hash`，照样失败。

**第二件：条目的 `size`。**

```js
entry.size = newLaunch.length;
```

看起来显然，但漏了它会得到一个「能加载、能跑，但尾部被截断」的怪现象——比直接报错难查得多。

**第三件：所有后续条目的 `offset`。**

这是最容易漏的一件，也是我第一次尝试时踩的坑。

数据区是**紧凑拼接**的：A 从 0 开始占 1383 字节，B 就从 1383 开始。你把 A 撑到 40000 字节，B 如果还指在 1383，就会**直接落在 A 的数据中间**——读出来的 B 是 A 的一段尾巴。程序可能报一个莫名其妙的语法错误，也可能静默读到垃圾。

正确做法是**按原始物理顺序重排，全部重算累加**：

```js
const ordered = ar.files.slice().sort((a, b) => Number(a.entry.offset) - Number(b.entry.offset));
let off = 0;
for (const f of ordered) {
  setFileEntry(ar.header, f.path).offset = String(off);
  off += f.data.length;
}
```

两个要点：

- **顺序按原 offset 排**，不是按文件名排。asar 的物理布局不保证和 JSON 里的键顺序一致，硬编码一个名字列表在某些构建上会错位。
- **offset 是字符串**（JSON 里是 `"1234"` 不是 `1234`），写回时必须 `String()`。写成数字会让部分 Electron 版本的解析走不通。

**第四件：写完自校验。**

工具里留了一个 `verify` 子命令，作用是把刚写出来的归档**重新读进来、再拼一遍、和原始字节逐字节比对**：

```js
const ar = readArchive(archive);
const { buf } = buildArchive(ar.header, ar.files);
const ok = buf.length === ar.raw.length && buf.equals(ar.raw);
```

这个自检的价值在于：**它把「拼接逻辑有 bug」和「逻辑本身不对称」区分开了。**

具体说，如果拿一个**完全没改过**的官方 asar 跑 `verify`，能拿到 `byteIdentical=true`，那就证明「读 → 拼」这条路径是无损的。此后所有差异都只可能来自我的修改，而不会来自工具本身。这个「用原版做基准自检」的套路，在二进制改写里几乎是必做的第一步——不做的话，你永远分不清是自己的补丁错了还是重打包器错了。

### 2.3 第二层自检：它真的会去读自己

上面这套处理的是 **Electron 加载器**的校验。但还有一个更麻烦的东西：**应用自己会去读自己的入口文件，再算一次哈希。**

这一层是纯 JavaScript 逻辑，运行在已经被我改过的那段代码之后。它长这样（伪代码）：

```js
const bytes = fs.readFileSync(entryPath);
const actual = sha256(bytes);
if (actual !== EXPECTED) { /* 报告篡改 */ }
```

如果我此时修改磁盘上的文件让它一致，就等于没有注入钩子——死循环。

**关键洞察在这里：**

> 我无法让磁盘上的文件同时是「原版」和「带钩子的版本」。
> 但我可以让**「读取这个文件的动作」永远返回原版**。

因为判断发生在读取之后、计算之前。而「读取」这个动作，可以被已经注入的代码接管。

### 2.4 fs 盾

实现就是把几个读文件入口全包一遍：

```js
function isSelf(p) {
  const s = typeof p === "string" ? p : String(p);
  return path.basename(s).replace(/\\/g, "/").toLowerCase() === "launch.dist.js";
}

function shieldResult(options) {
  const enc = (typeof options === "string") ? options
            : (options && options.encoding) ? options.encoding : null;
  return enc ? ORIG_SELF.toString(enc) : Buffer.from(ORIG_SELF);   // ← 按调用者期待的类型返回
}
```

`ORIG_SELF` 是**打包时内联进钩子的、完整的原始文件字节**（base64 存进 `__ORIG_B64__` 占位符，运行时 `Buffer.from(..., "base64")` 还原）。所以在注入的那一刻，原始字节就被永久带在了补丁里——不需要外部备份文件，不需要额外磁盘。

下面几个细节是这个实现里真正花时间的地方：

**细节一：按文件名匹配，不是按路径。**

`path.basename(s)` 之后比对。因为客户端可能用绝对路径、相对路径、带 `\\?\` 前缀的路径来读，甚至可能从 asar 内部虚拟路径读。只比文件名，覆盖面最广。

**细节二：返回类型必须跟着调用者的 `encoding` 走。**

```js
fs.readFileSync(p)                    → Buffer
fs.readFileSync(p, "utf8")            → string
fs.readFileSync(p, { encoding: "utf8" }) → string
```

三种形态，客户端都可能用。返回错了类型，客户端可能在 `.toString()` 上炸，或者在 `Buffer.concat` 上炸。所以要探测第二参数：是字符串就当编码用，是对象就看 `.encoding`。

**细节三：三个入口都要包，一个都不能少。**

```js
mod.readFileSync          // 同步
mod.readFile              // 回调式异步
mod.promises.readFile     // Promise 式异步
```

而且两个模块都要包：

```js
patchFs(fs, "fs");
try { patchFs(require("original-fs"), "original-fs"); } catch (e) {}
```

`original-fs` 是 Electron 提供的、绕过 asar 虚拟文件层的原生 fs。**如果客户端用的是 `original-fs` 而只包了 `fs`，盾就是纸的。** 这个细节不看文档很难想到，属于 Electron 逆向里必须记的一条。

**细节四：异步入口的两种返回值都要兼容。**

```js
mod.readFile = function (file, options, cb) {
  if (typeof options === "function") { cb = options; options = undefined; }  // readFile(p, cb)
  if (isSelf(file)) {
    const d = shieldResult(options);
    if (typeof cb === "function") { process.nextTick(() => cb(null, d)); return; }
    return Promise.resolve(d);                                                // 不传 cb 时返回 Promise
  }
  return o2(file, options, cb);
};
```

Node 的 `fs.readFile` 老版本只支持回调，新版本不传回调会返回 Promise。两种都要覆盖，而且回调必须 `process.nextTick` 异步触发——同步调用回调会让某些依赖时序的代码路径行为异常。

**这一步的心理转折点值得记下来：**

真正解决问题的不是「更强的加密」或「更隐蔽的对抗」，而是**把问题从「改变事实」换成了「改变观测」**。磁盘上的文件确实被改了（这是事实），但所有观测者都看到原版。当判断依据来自被篡改进程内部的观测时，一切观测都可以被重定向。

这个思路在后面关三还会再用一次，只是对象从 `fs` 换成了网络响应。

---

## 三、关三：网络续约，与「让真实响应赢下比赛」

### 3.1 它为什么会撤激活

前两关都过了，客户端此时的状态是：代码是原版（它以为），证是官方的（它以为）。按理说该结束了。

但它还有第三道关——**大约每 12 小时，向服务器对一次账**：

```
POST https://store.typora.io/api/client/renew
```

请求里带上本机的许可证。官方服务器用**自己的私钥对应的另一套逻辑**去校验这张证。关键点在于：

> 服务器校验用的是**官方私钥签发的记录**，而不是「能不能用公钥解开」。
> 服务器根本不理会证里的密文长什么样，它查的是自己的数据库里有没有这张证。

所以无论我的自签证明文写得多完美，服务器都会回：

```json
{"success": false}
```

客户端拿到 `success: false`，判定「续约失败」，然后做两件事：**撤销本地激活状态、弹出未激活提示**。

这就是为什么只做前两关不够——**第三天早上开机，激活就没了。**

### 3.2 三条可选路线，以及为什么选第三条

面对这个心跳，理论上三条路：

1. **改掉请求**。把续约请求的 URL 改掉，或者直接不发。问题是客户端通常对「请求失败」也有一套降级逻辑，往往就是当失败处理，照样撤激活。
2. **改掉判断**。找到解析响应的那段代码，把 `success` 的判断改成永远为真。问题是那是业务代码，位置深、调用链长、且随版本变动。
3. **改掉响应**。请求照发，但客户端从网络层拿到的是我构造的「成功」响应。

第三条路胜出的原因值得说清：**它的作用点在网络层，而不是业务层。**

网络层是稳定的（`net.request`、`https.request` 这些 API 十几年不变），业务层是易变的（每个版本都可能重写）。挂在网络层，意味着**不用关心客户端怎么解析、在哪里判断、判断几层**——只要它拿到的是成功，后面无论怎么校验都是成功。

这是整个方案里我最满意的一个设计决策：**选一个尽可能靠近边界、尽可能稳定的拦截点。**

### 3.3 一个糟的第一次尝试，和为什么它糟

最早的做法很直接：拦截 `net.request`，返回一个自己造的响应对象：

```js
const res = new EventEmitter();
res.statusCode = 200;
res.setEncoding = function () {};
setTimeout(() => { res.emit("data", payload); res.emit("end"); }, 4);
req.emit("response", res);
```

**失败。** 客户端不认。

仔细看才发现，客户端对这个响应对象检查的不止是 `data`/`end` 事件，还有：

- `res.statusCode` —— 这个有
- `res.statusMessage` —— 漏了
- `res.httpVersion` —— 漏了
- `res.complete` —— 漏了
- `res.headers` 和 **`res.rawHeaders`** —— 漏了
- `res.pause()` / `res.resume()` / `res.destroy()` —— 漏了

`rawHeaders` 这个字段最能说明问题：它是 `[key1, val1, key2, val2, ...]` 的**扁平数组**，和 `headers` 对象是冗余的两份数据。客户端读 `rawHeaders` 说明它是**直接解析 HTTP 语义**，而不是简单读一个 JSON。

也就是说：

> 客户端对「响应对象」的形状要求很严格，它要的是一个**看起来像真实 `IncomingMessage`** 的对象。
> 而手搓的对象，永远差几个字段。

这是我在这件事上学到的第一个教训：**伪造接口对象，成本远高于伪造它的内容。**

### 3.4 改变思路：让真实的响应赢

于是换了个方向，核心思路变成：

> **不去伪造响应对象。让真实的网络请求照常发出去、照常拿到真实的响应对象，
> 只把这个对象里的「数据」换掉。**

真实的 `IncomingMessage` 拥有全部正确字段（`statusMessage`、`httpVersion`、`rawHeaders`、`complete`……），因为它就是真的。我要做的只是让它吐出的 body 变成我的。

做法：**劫持 `res.on`**，把 `data` / `end` / `readable` 三类订阅转到一条「私有通道」上，由我自己 emit 我的 payload；而其他所有事件的订阅，原样透传给真实对象。

```js
function hijack(res, payload) {
  const priv = new EventEmitter();
  const realOn = res.on.bind(res);

  res.on = function (ev, fn) {
    if (ev === "data" || ev === "end" || ev === "readable") {
      priv.on(ev, fn);          // ← 客户端的监听改挂到这里
      return res;
    }
    return realOn(ev, fn);      // ← 其他事件照常走真实对象
  };
  res.addListener = res.on;

  // 真实 body 仍然要读掉，否则 socket 不会正常关闭
  realOn("data", function () {});
  realOn("end", function () {});
  realOn("error", function () {});

  setTimeout(() => { priv.emit("data", payload); priv.emit("end"); }, 4);
}
```

三个设计点逐一说：

**设计点一：只劫持三条事件，其余透传。**

`data`/`end`/`readable` 是「读 body」的全部途径。其余事件（`aborted`、`close`、`timeout`、`error`……）保持真实，这样客户端的连接管理逻辑完全不受影响。

**设计点二：必须把真实 body 读掉。**

```js
realOn("data", function () {});
realOn("end", function () {});
```

如果不读，真实响应会一直处于「未消费」状态，socket 缓冲区不释放，连接不会正常关闭，长时间运行会泄漏。挂三个空监听器，等于替客户端把这份数据排干。

**设计点三：`setTimeout(..., 4)` 而不是同步 emit。**

真实网络响应不会在你订阅的同一 tick 里就到达。如果同步 emit，某些代码路径（尤其是依赖 `nextTick` 顺序的）会看到不符合预期的时序。给 4ms 让它落到下一个宏任务，行为更接近真实。

**这三个点合起来，体现的是一个通用的原则：伪造应该只发生在必要的最小面上，其余一切保持真实。** 伪造越多，差异越多，被发现的概率越高。

### 3.5 「第一响应者赢」的竞争处理

还有一个更微妙的问题：**真实的请求已经发出去了，它随时可能回来。**

顺序可能有两种：

1. 我先挂了监听 → 真实响应随后到达 → 我应该把真实响应的对象换掉内容。
2. 真实响应先到（极快或本地缓存）→ 我才挂监听 → 我已经错过了。

所以需要一个「谁先到谁生效」的仲裁：

```js
let delivered = false;

const serve = function (res) {
  if (delivered) {
    // 第二次响应：把真实 body 排干，不要重复投递
    if (!res.__tyOffline) {
      res.on("data", function () {});
      res.on("end", function () {});
      res.on("error", function () {});
    }
    return false;
  }
  delivered = true;
  if (!res.__tyOffline) hijack(res, payload);
  return true;
};

const wrap = function (fn) {
  return function (res) {
    if (!serve(res)) return undefined;
    return fn.apply(this, arguments);
  };
};

real.on = function (ev, fn) {
  if (ev === "response") return realOn(ev, wrap(fn));
  return realOn(ev, fn);
};
```

这套 `delivered` 标志的作用是保证**客户端只会被通知一次**。HTTP 客户端库对「一个请求收到两次 response」是没有防御的——第二次会让它的状态机错乱。

**注意 `wrap` 那个函数包装**：它不是在改 `fn`，而是在外面套一层，先做 `serve` 判定，决定这次还叫不叫原来的回调。这种「拦截点在回调外层而不是回调内部」的写法，好处是原回调完全不知道自己被包装了，任何对 `this`、`arguments` 的依赖都原样保留。

### 3.6 断网时的兜底

如果机器完全断网，真实请求根本不会回来。这时需要自己造一个。

但**造的不能太急**。原因前面说过：真实对象比伪造对象可靠（字段全）。所以在有网络的时候，**必须让真实响应有机会赢**。如果 100ms 就抢先返回一个假响应，那等于在有网时也走了伪造路径，白白丢掉真实性。

所以兜底延迟给到了 **8 秒**：

```js
setTimeout(function () {
  if (!delivered) {
    log("renew: no live response, serving offline success");
    real.emit("response", offlineRes(payload));
  }
}, 8000);
```

8 秒是个权衡结果：

- 太短（如 1 秒）→ 网络慢时误判为断网，走了伪造路径。
- 太长（如 30 秒）→ 用户点击后界面卡住太久。
- 8 秒 → 覆盖绝大多数正常网络的首包时间，同时用户能接受。

而这时才用到那个手搓的 `offlineRes` —— 它把 `statusMessage`、`httpVersion`、`complete`、`rawHeaders`、`pause`、`resume`、`destroy` 全补齐了。**它是兜底路径，允许不够完美，但必须字段齐全。**

### 3.7 挂在哪一层

最后一个实现细节：怎么让这个拦截生效。

不能只挂 `electron.net`——客户端可能用 `https`、`http`、`http2` 中的任意一个。所以同时挂三个，并且用 `Module._load` 做**运行时拦截**：

```js
const ol = Module._load;
Module._load = function (request) {
  const m = ol.apply(this, arguments);
  try { if (String(request) === "electron" && m && m.net) wrapNet(m.net); } catch (e) {}
  return m;
};
try { wrapNet(require("electron").net); } catch (e) {}
```

`Module._load` 是 Node 的模块加载入口。包住它，意味着**任何模块在任何时刻 `require("electron")`，拿到的都是已经被我处理过的对象**。这比「在启动时改一次引用」强，因为：

- 如果客户端在某个懒加载路径里重新 `require`，还拿得到处理过的版本。
- 某些 Electron 版本会给不同上下文返回不同的 `electron` 实例，只在入口改一次会漏。

`wrapNet` 里还加了个幂等标记：

```js
if (!net || net.__tyRenew || typeof net.request !== "function") return;
net.__tyRenew = true;
```

因为 `Module._load` 会被调用很多次，`electron` 可能被 `require` 几十次。没有这个标记，`net.request` 会被包上几十层，每次请求都过几十遍逻辑，性能和日志都会失控。

**这类「挂载点必须幂等」的问题，在 monkey-patch 里是高频陷阱。** 每次写 patch 都应该先问一句：这个包装函数会不会被执行两次。

---

## 四、把代码塞进去：注入的工程

前三关讲的是「改什么」，这一章讲「怎么安全地把改动写进去」。

### 4.1 为什么改 `launch.dist.js`

Electron 应用的启动流程是：主进程加载 `package.json` 的 `main` 字段指向的文件。

Typora 的这个入口是 `launch.dist.js`，它是 **`app.asar` 里第一个被执行的应用代码**。

选它有三个理由：

1. **足够早。** 在它之前只有 Electron 自己的 bootstrap，之后才是全部业务代码。在这里注入，能接管后续所有 `require`。
2. **足够稳定。** 入口文件名在大版本间通常不变，因为它写在 `package.json` 里，改它意味着改构建配置。
3. **有可靠的注入锚点。** 它以 `"use strict";` 开头——这是一个几乎必然存在的指令。

### 4.2 锚点的选择：`"use strict";` 之后

注入位置选在 `"use strict";` **之后**，而不是文件最前面。原因很实在：

```js
"use strict";
// ← 钩子插在这里
```

如果插在 `"use strict";` 之前，那行指令就不再是「文件里的第一条语句」，会失去严格模式。而钩子和原始代码的行为可能因此发生微妙变化。**插在它后面，两边都保住。**

拼接逻辑：

```js
const marker = '"use strict";';
const i = origText.indexOf(marker);
const patched = origText.slice(0, i + marker.length)
              + "\n" + hook + "\n"
              + origText.slice(i + marker.length);
```

`slice(0, i + marker.length)` —— 注意是 `i + marker.length`，把 marker 本身包含在前半段里。写成 `slice(0, i)` 会丢掉 marker，导致严格模式丢失，而语法检查发现不了这个问题（它是合法的 JS），只有运行时行为会变。

### 4.3 三道防线，防止「补丁套补丁」

注入最危险的情况是：**对一个已经被打过的 asar 再打一次。**

结果不是「重复注入」这么温和，而是镜像级灾难——第二遍会把第一遍的钩子当成「原始代码」再包一层，`ORIG_SELF` 变成一个带钩子的文件，自检立刻失效，而且可能再也回不去。

所以在注入前做三道门：

**门一：来源必须是「原版备份」。**

安装流程规定注入只从 `backup/app.asar.orig` 读取，而不是从当前已安装的 `app.asar` 读。物理上就切断了套补丁的可能。

**门二：内容特征检查。**

```js
if (origText.indexOf('"use strict";') !== 0)
  die("launch.dist.js does not start with \"use strict\"; - not a Typora 1.x entry file");

if (/typora_patch|__tyEntry|__ORIG_B64__/.test(origText))
  die("launch.dist.js already contains hook code - the archive is PATCHED, refusing to double-patch");

if (orig.length > 256 * 1024)
  die("launch.dist.js is " + orig.length + " bytes - unexpectedly large, refusing");
```

三条各自的意义：

- **第一条**确认这是预期格式。不是以 `"use strict";` 开头，说明版本差异大或文件已损坏。
- **第二条**直接扫描钩子的特征串：扩展模块名 `typora_patch`、钩子内部标记、以及占位符 `__ORIG_B64__`。任何命中都说明已被打过。
- **第三条**是体积上限。原版 1383 字节，注入后几十 KB。256KB 这个阈值足够宽（容忍未来版本变大），但能挡住「已经是补丁文件」的情况。

**门三：语法门。**

```js
new vm.Script(patched, { filename: "patched-launch.js" });
```

用 Node 的 `vm` 模块**编译但不执行**地检查语法。这一行的价值极高：

> 只要这行不抛错，就能保证「拼接出来的东西至少是合法 JS」。
> 一个语法错误如果进了 asar，后果是 Typora 完全无法启动——用户面对的是一台打不开的软件，而错误日志在 `%TEMP%` 里，很难定位。

`vm.Script` 只编译、不运行，所以是安全的（不会触发钩子里的任何逻辑）。`filename` 参数让报错时能显示一个有意义的文件名。

**这三道门加起来，构成一个「失败即停止」的防护。** 注意它们全都是「拒绝」而非「尝试修复」——在文件改写的场景里，拒绝永远比修复安全，因为修复的失败模式是不可预测的，而拒绝的失败模式是「什么都没变」。

### 4.4 一个可移植性的关键决定：原始字节内联

前面提到 fs 盾需要原始字节。怎么拿到？

有三条路：

1. 运行时去读 `backup/app.asar.orig` —— **不行**。这把工具箱的备份目录变成了运行时依赖，拷到别的机器上就没用了。
2. 运行时去读 `app.asar` —— **不行**。读到的就是被改过的版本，自检必挂。
3. **打包时把原始字节内联进钩子** —— 可行。

所以注入流程是：

```js
let hook = fs.readFileSync(hookPath, "utf8");
hook = hook.replace("__ORIG_B64__", orig.toString("base64"));
```

`entry_hook.js` 这个模板里留了一个占位符 `__ORIG_B64__`，注入时被替换成原始字节的 base64。

**这个决定的连锁收益很大：**

- 修补后的 `app.asar` 是**自包含**的——原始字节就在里面，不依赖任何外部文件。
- 备份文件只在「回滚」时需要，运行时完全不需要。
- 整个 resources 目录可以整体拷走，换机器照样工作。

代价是 asar 会变大（1383 字节 base64 后约 1.8KB，可以忽略）。

**这里有个设计模式值得记下：把不可再生的信息在「可以安全获取」的时刻固化进产物。** 注入时是唯一能拿到原始字节的时刻，过了这一刻它就永久丢失（除非有备份）。所以必须在这时把它带进产物，而不是指望运行时能重新找到。

### 4.5 为什么钩子代码写在磁盘上而不是全内联

最后说一个结构上的取舍。

有两个文件：

- `entry_hook.js` —— 被拼进 `launch.dist.js`，随 asar 一起分发。
- `patch_extra.js` —— 单独部署为 `resources/typora_patch.js`，在 asar 外面。

为什么把续约拦截那块（`patch_extra`）放在外面？

**核心原因是可迭代性。** 改 asar 里的东西，每次都要走完整流程：关进程 → 备份校验 → 注入 → 重打包 → 部署。一轮几分钟。而改外面那个 `.js` 文件，直接改、直接重启 Typora 就生效，几秒钟。

在调试期这是巨大的效率差异。等到逻辑稳定了，其实全内联也行——但既然已经工作了，就没有理由再动。

代价是**一个额外的部署文件和一次定位尝试**。定位方式是：

```js
const res = process.resourcesPath || __dirname || "";
const cand = [
  path.join(res, "typora_patch.js"),
  path.join(res, "app.asar.unpacked", "typora_patch.js"),
];
for (let i = 0; i < cand.length; i++) {
  try { require(cand[i]); return; } catch (e) {}
}
```

`process.resourcesPath` 是 Electron 提供的、指向 `resources` 目录的绝对路径。用它而不是 `__dirname`，是因为 `__dirname` 在 asar 内部会指向虚拟路径，`require` 真实文件会失败。

**这就是「不含任何绝对路径」达成的机制**——不是靠配置，是靠 Electron 自己提供的运行时路径变量。

如果找不到，写一条日志：

```js
require("fs").appendFileSync(
  (process.env.TEMP || ".") + "\\typora_re\\entry.log",
  "extension module not found under " + res + "\n"
);
```

这条日志很关键。它的存在意味着**「部署缺失」这个故障是可观测的**，而不是表现为「激活时好时坏」这种玄学问题。**任何静默失败的设计都是坏设计**，哪怕只是加一行日志。

---

## 五、那些「顺便处理」的细节，以及它们各自的重要性

前三关和注入是主干。但真正让方案稳定下来的，是一堆看起来琐碎的补丁。这一章逐个说，每个都说清「不做会怎样」。

### 5.1 试用期时钟：`IDate`

Typora 除了正式许可证，还有一条试用期线。它读注册表里的一个值记录「安装日期」：

```
HKCU\Software\Typora\IDate
```

如果试用期过了但没买，就进未激活状态。这个值是通过 `native-reg` 这个原生模块读的。

补丁很简单——不管读什么，都返回今天：

```js
function today() {
  const d = new Date();
  return d.getMonth() + 1 + "/" + d.getDate() + "/" + d.getFullYear();
}

if (typeof nr.getValue === "function") {
  const og = nr.getValue;
  nr.getValue = function (hkey, subKey, valueName, flags) {
    if (valueName === "IDate") return today();
    return og.apply(this, arguments);
  };
}
```

**为什么在已经有正式许可证的情况下还要管试用期？**

因为我不知道客户端的完整判定顺序。可能存在某条路径（比如某个特定面板、某个降级逻辑）走的是试用期判断而非许可证判断。两套都覆盖，就不需要猜哪套在生效。

**用一点冗余换掉一整个不确定区域**，这在逆向工程里常常是划算的。前提是这个冗余足够廉价（这里只是几行判断）。

注意还有一个细节：`native-reg` 同时提供 `getValue` 和 `getValueRaw` 两个 API。前者返回解好的值，后者返回**原始字节**。两个都要处理：

```js
function asRegSZ(s) {
  const b = Buffer.from(s + "\0", "ucs-2");   // UTF-16LE + 结尾 NUL
  b.type = 1;                                  // REG_SZ
  return b;
}
```

`ucs-2` 就是 UTF-16LE。注册表字符串结束要带 `\0`，`.type = 1` 标记为 `REG_SZ`。如果只包了 `getValue` 而客户端用的是 `getValueRaw`，补丁就完全无效——**这类「同一个功能有多个 API 入口」的情况，是 monkey-patch 最常见的漏点。**

### 5.2 保护许可证不被清空

这是一个容易被忽略但后果很严重的点。

客户端在续约失败时，除了撤激活，还会**把注册表里的许可证清掉**（写空值或删除）。一旦被清，就算续约拦截后来生效了，许可证也没了——必须重新签发。

所以必须先一步把「清空」这个动作挡掉：

```js
if (typeof nr.setValueSZ === "function") {
  const sv = nr.setValueSZ;
  nr.setValueSZ = function (hkey, valueName, value) {
    const vn = String(valueName == null ? "" : valueName);
    if (vn.indexOf("SLicense") >= 0 && (!value || String(value).length === 0)) {
      log("blocked SLicense wipe");
      return;                          // ← 静默丢弃
    }
    return sv.apply(this, arguments);
  };
}
if (typeof nr.deleteValue === "function") {
  const dv = nr.deleteValue;
  nr.deleteValue = function (hkey, valueName) {
    const vn = String(valueName == null ? "" : valueName);
    if (vn.indexOf("SLicense") >= 0) { log("blocked SLicense delete"); return; }
    return dv.apply(this, arguments);
  };
}
```

两个入口：**写空值**和**删除值**。两种都要挡。

但这样就够了吗？不够。

### 5.3 加固：只允许「像真的」许可证写进去

上面那个守卫有个漏洞：它只挡「空值」。如果客户端不是写空，而是**写一段别的东西**（比如把一个「已失效」标记写进去，或者写一个短字符串），就会被放行。

所以还有第二层加固——**校验写入内容是否像一个真实许可证**：

```js
function isRealLicense(s) {
  const t = String(s);
  const h = t.indexOf("#");
  const core = (h >= 0 ? t.slice(0, h) : t).replace(/\s+/g, "");
  return /^[A-Za-z0-9+/=]{200,}$/.test(core);
}
```

规则是：

1. 按 `#` 切开，取前半段（因为存储格式是 `<密文>#1#<日期>`）。
2. 去掉所有空白字符。
3. 要求「纯 base64 字符集，且长度至少 200」。

合法许可证的密文是 RSA-2048 的 256 字节 base64，长度 344 左右。200 这个下限留了余量，但足以挡掉任何「短标记」性质的写入。

然后把两个写入入口都套上：

```js
if (typeof nr.setValueSZ === "function") {
  const sv = nr.setValueSZ;
  nr.setValueSZ = function (hkey, valueName, value) {
    const vn = String(valueName == null ? "" : valueName);
    const s = value == null ? "" : String(value);
    if (vn.indexOf("SLicense") >= 0 && !isRealLicense(s)) {
      log("hardened guard: blocked SLicense write len=" + s.length
        + " head=" + s.slice(0, 56) + " tail=" + s.slice(-56));
      return;
    }
    return sv.apply(this, arguments);
  };
}
```

注意日志里记了 `len`、`head`、`tail`——**这是为了能事后判断「被挡下来的到底是什么」**。如果只记一句「blocked」，将来出问题完全无法定位。截取头尾各 56 字符，既不爆日志，又足够看出内容特征。

`setValue` 那个入口还要多做一步转换，因为它传的是原始字节：

```js
let s = "";
try { s = data ? data.toString("ucs-2").replace(/\0+$/, "") : ""; } catch (e) {}
```

`ucs-2` 解码 + 去掉尾部 NUL，还原成字符串再判断。

**这两层守卫的哲学是「白名单」而非「黑名单」：**

- 黑名单（挡空值、挡删除）—— 穷举攻击面，漏一个就失效。
- 白名单（只放行形如真实许可证的内容）—— 只要校验足够严，任何「不是合法许可证」的写入都被挡。

白名单更强，但风险在于**过于严格会挡住合法写入**。比如用户真的买了正版、程序自己写入新许可证时，如果格式判断错了就会被误挡。这里的 `200` 长度门槛和 base64 字符集判断都很宽松，合法许可证一定能过。**这是设计白名单时必须反复权衡的点：严到能挡住攻击，宽到不挡正常流程。**

### 5.4 弹窗抑制：一个必须精确区分的地方

这是整个方案里最容易做错、也最能体现「理解业务」的一个点。

Typora 有一个 HTML 文件：`license.html`。它承担**两种完全不同的角色**：

1. **未激活催激活弹窗**。参数里有 `needLicense=true` 或 `hasActivated=false`。
2. **用户主动打开的许可证信息页**。通过「帮助 → 我的许可证…」打开，参数是 `ecp=...&dayRemains=...` 之类。

**如果按文件名拦，两个都会被拦。** 结果就是：不弹窗了，但用户点「我的许可证」也没有任何反应——像是一个坏掉的功能，体验上比弹窗还糟。

正确做法是**只按查询参数拦第一种**：

```js
if (typeof url === "string" && /license\.html|welcome\.html/i.test(url)) {
  const wantsLicense = /needLicense=true/i.test(url) || /hasActivated=false/i.test(url);
  if (wantsLicense || /welcome\.html/i.test(url)) {
    log("blocked panel loadURL: " + url.slice(0, 140));
    panelWins.add(this);            // ← 记住这个窗口
    try { this.hide(); } catch (e) {}
    try { this.setSkipTaskbar(true); } catch (e) {}
    return Promise.resolve();
  }
  log("allowed license panel: " + url.slice(0, 140));
}
```

几个实现要点：

**要点一：不只是「不加载」，还要「不显示」。**

如果只 `return` 不调用原 `loadURL`，窗口对象还是被创建了——一个空白窗口会闪一下。所以要 `this.hide()` 加 `setSkipTaskbar(true)`，把它彻底藏起来，连任务栏都不留。

**要点二：`panelWins` 弱引用集合，挡住后续的 `show`。**

窗口创建后可能还有别的地方调 `show()` 或 `focus()`。所以：

```js
panelWins.add(this);   // 在 loadURL 里标记

if (typeof bp.show === "function") {
  const osh = bp.show;
  bp.show = function () {
    if (panelWins.has(this)) { log("blocked panel show"); return; }
    return osh.apply(this, arguments);
  };
}
if (typeof bp.focus === "function") {
  const of = bp.focus;
  bp.focus = function () {
    if (panelWins.has(this)) return;
    return of.apply(this, arguments);
  };
}
```

用 `WeakSet` 而不是数组或 `Set`，是因为窗口对象会被回收。强引用集合会阻止 GC，长期运行会内存泄漏。**用 `WeakSet` 是这类「标记已处理对象」的场景的标准做法。**

**要点三：`loadURL` 返回 `Promise.resolve()` 而不是 `undefined`。**

`loadURL` 的返回值是 Promise，调用方可能会 `.then()`。返回 `undefined` 会在某条路径上抛「Cannot read property then of undefined」。**伪造返回值时，返回值类型必须和原 API 一致。**

**要点四：`welcome.html` 一律拦。**

欢迎页没有「用户主动打开」这个场景，所以可以直接按文件名拦。这类「只有一种角色」的文件不需要精细区分。

### 5.5 水印拦截

新版有时会在编辑器里注入「UNREGISTERED」水印。拦截的方式是包住往渲染进程注入内容的几个 API：

```js
["executeJavaScript", "executeJavaScriptInIsolatedWorld"].forEach(function (m) {
  if (typeof wc[m] !== "function") return;
  const o = wc[m];
  wc[m] = function (code) {
    if (wm(code)) { log("blocked watermark via " + m); return Promise.resolve(""); }
    return o.apply(this, arguments);
  };
});
```

`wm` 是内容判断：

```js
function wm(v) {
  try {
    if (typeof v === "string")
      return v.indexOf("UNREGISTERED") >= 0 || v.indexOf("hasLicense = false") >= 0;
    if (v && typeof v === "object") {
      const s = JSON.stringify(v);
      return s.indexOf("UNREGISTERED") >= 0 || s.indexOf("hasLicense") >= 0;
    }
  } catch (e) {}
  return false;
}
```

同时还有 `insertCSS`（水印可能是 CSS 伪元素）和 `webContents.send`（水印可能通过 IPC 传）：

```js
if (typeof wc.insertCSS === "function") {
  const oc = wc.insertCSS;
  wc.insertCSS = function (css) {
    if (wm(css)) { log("blocked watermark css"); return Promise.resolve(""); }
    return oc.apply(this, arguments);
  };
}
if (typeof wc.send === "function") {
  const os = wc.send;
  wc.send = function (ch) {
    const a = Array.prototype.slice.call(arguments, 1);
    for (let i = 0; i < a.length; i++) {
      if (wm(a[i])) { log("blocked watermark ipc " + ch); return; }
    }
    return os.apply(this, arguments);
  };
}
```

`send` 那个要注意：它在**所有参数**上做检查，而不是只看第一个。因为 `send(channel, ...args)` 的 payload 可能在任何位置。

**这一节的通用经验：UI 层面的「状态显示」往往分散在多个注入点（JS 注入、CSS 注入、IPC 推送）。只堵一个，水印会从另一个方向冒出来。** 要按「数据流向渲染进程的所有途径」去梳理。

### 5.6 钩子的安装时机问题

最后说一个纯工程问题：**钩子什么时候能装上？**

`launch.dist.js` 被执行时，`electron` 模块可能还不可用（主进程刚起，`app` 还没 ready）。所以安装要能重试：

```js
if (!installBrowserHooks()) {
  let n = 0;
  const t = setInterval(function () {
    n++;
    if (installBrowserHooks() || n > 80) clearInterval(t);
  }, 250);
}
```

`250ms × 80 = 20 秒` 的重试窗口。三个设计点：

- **`installBrowserHooks` 返回布尔值**，装成功才停止重试。
- **上限 80 次**，避免无限轮询。20 秒足够覆盖启动慢的机器。
- **幂等**：函数内部有 `browserHooked` 标记，重复调用直接返回 `true`。

```js
let browserHooked = false;
function installBrowserHooks() {
  if (browserHooked) return true;
  // ... 安装逻辑
  if (ok) { browserHooked = true; log("browser hooks installed"); }
  return ok;
}
```

**「有上限的重试 + 幂等 + 布尔返回」这个三件套，是所有「等依赖就绪再打补丁」场景的模板。** 少了任何一项都会出问题：没上限会死循环，没幂等会重复包装，没布尔返回就不知道什么时候该停。

---

## 六、全流程串起来

前面各章是分块讲的，这一章按实际执行顺序走一遍。

### 6.1 安装序列

```
TyporaPatcher.ps1 -Install
 │
 ├─ 1. 提权（非管理员则自重启）
 │
 ├─ 2. 定位 resources 目录
 │     参数 → LOCALAPPDATA\Programs\Typora\resources → Program Files\Typora\resources
 │     → Program Files (x86)\Typora\resources → 从运行中的进程反推
 │
 ├─ 3. 关闭 Typora，并确认进程数归零
 │     （5 秒等待 + 复查，不归零则报错退出）
 │
 ├─ 4. Ensure-Backup
 │     a. 若 backup\app.asar.orig 存在：
 │        ├─ 读它的版本号
 │        ├─ 与当前已装版本比对
 │        └─ 版本一致且未打补丁 → 直接复用
 │     b. 否则重新备份（前提：当前 asar 必须是纯净的）
 │        └─ 当前已是补丁版且无备份 → 拒绝，提示重装官方版
 │
 ├─ 5. gen_entry.js --asar <备份> --hook entry_hook.js --out build/launch.dist.patched.js
 │     a. 抽出原始 launch.dist.js
 │     b. 三道检查（开头是 "use strict"; / 无钩子特征 / 体积合理）
 │     c. 把原始字节 base64 填进 __ORIG_B64__
 │     d. 拼接到 "use strict"; 之后
 │     e. vm.Script 语法门
 │
 ├─ 6. asar_pack.js inject <备份> <build/app.asar.patched> <patched.js> replace
 │     a. 解析备份的头部与全部条目
 │     b. 替换 launch.dist.js 内容
 │     c. 更新 size、integrity.hash、integrity.blocks
 │     d. 按原物理顺序重算所有 offset
 │     e. 写出新归档
 │
 ├─ 7. 部署
 │     ├─ build/app.asar.patched → resources/app.asar
 │     └─ tools/patch_extra.js   → resources/typora_patch.js
 │
 ├─ 8. 签发许可证
 │     ├─ 读 HKCU\Software\Typora\SLicense，长度 > 300 则跳过
 │     └─ 否则 gen_license.js：
 │          读本机 MachineGuid → 算指纹 → 从备份读版本号 → 签 JSON → 写注册表
 │
 └─ 9. 可选启动 Typora
```

几处值得单独说明：

**步骤 4 的设计是「备份随版本迁移」。** Typora 自动更新后，已装版本变了，备份还是旧版本。此时如果直接用旧备份注入，注入出来的 asar 是**旧版本的代码**，装到新版本上会直接崩（文件不匹配）。

所以 `Ensure-Backup` 的逻辑是：

```powershell
$curVer = Read-AsarVersion $cur
if (Test-Path $bk) {
  $bkVer = Read-AsarVersion $bk
  if ($bkVer -eq $curVer -and (Test-LaunchPristine $bk)) {
    # 版本一致且备份纯净 → 复用
    return $bk
  }
  # 版本不符 → 打日志，然后重新备份
}
```

`Test-LaunchPristine` 的判断：

```powershell
return ($t.StartsWith('"use strict";') -and -not $t.Contains("typora_patch") -and -not $t.Contains("__ORIG_B64__"))
```

**这里有个隐含的重要保证：回滚永远回到「与当前版本一致的官方状态」。** 因为备份总是跟着版本走，不会出现「回滚到 1.14.8，但装着 1.14.10」的情况。

**步骤 5c 是整个流程里最关键的一步。** 它把原始字节固化进产物，同时它是唯一一次能拿到「干净原始字节」的机会。此刻之后，这个信息就只能从备份里再取。

**步骤 8 的跳过条件（长度 > 300）也值得说。** 为什么不每次都重签？

因为重签会改变许可证里的 `date`（改成今天）。如果每次安装都重签，那「安装日期」这个字段就失去意义了——虽然对这个方案无害，但它会让诊断变得混乱（日志里看到的日期永远是今天，没法判断这张证是什么时候签的）。

用「已有就跳过」的策略，许可证签发时间保持稳定，只在缺失或明显无效（长度不足）时补签。**这是一个「不必要就不动」的原则——改动越少，可解释性越好。**

### 6.2 运行时序列

Typora 启动后的执行顺序：

```
Typora.exe
 └─ Electron 加载 app.asar
     └─ 加载 launch.dist.js
         ├─ "use strict";
         ├─ 【注入的钩子开始执行】
         │   ├─ 装 fs 盾（fs + original-fs）
         │   ├─ 装 createHash 观察钩子
         │   ├─ 装 publicDecrypt 回退逻辑
         │   ├─ 装 native-reg 的 IDate 钩子
         │   ├─ 装 native-reg 的许可证擦除守卫
         │   ├─ 装 native-reg 的许可证写入加固
         │   ├─ 装网络观察（https / http / http2 / electron.net / fetch）
         │   ├─ 装响应体抓取
         │   ├─ 尝试装 browser hooks（失败则 250ms × 80 重试）
         │   └─ require(resources/typora_patch.js)
         │       └─ 装续约拦截（electron.net + 模块 _load 拦截）
         │
         ├─ 【原始 launch.dist.js 代码继续执行】
         ├─ ... 业务初始化 ...
         │   ├─ 读注册表 SLicense → publicDecrypt（内置失败→本地成功）
         │   ├─ 比对 fingerprint / version / date
         │   ├─ 读 IDate → 恒为今天
         │   └─ 读 launch.dist.js 算哈希 → fs 盾返回原始字节 → 一致
         │
         └─ （12 小时后）续约请求 → typora_patch.js 拦截
             ├─ 有网：真实响应到达 → 内容换成成功
             └─ 断网：8 秒后本地造成功响应
```

**这个顺序图解释了三件事：**

1. **为什么钩子必须在文件最前面。** 后续所有代码（包括自检、验签）都依赖钩子已经装好的前提。晚一步就全盘失效。
2. **为什么 fs 盾必须在业务代码读文件之前装。** 这是唯一的时间窗口。
3. **为什么续约拦截可以晚装。** 它只在 12 小时后才用得上，虽然仍在启动时装上最保险。

---

## 七、验证方法

一个靠猜的方案是不可信的。这一章讲怎么确认每一环都真的在工作。

### 7.1 分层验证：从「文件层面」到「行为层面」

**第一层：文件层面（不需要启动 Typora）。**

```powershell
powershell -ExecutionPolicy Bypass -File TyporaPatcher.ps1 -NoGui -Status
```

它输出的四项：

```
app.asar       : 1048576 字节, v1.14.10     ← 归档能正常解析、版本读对
已打补丁       : True                        ← 入口确实变了
typora_patch.js: True                        ← 扩展模块部署到位
SLicense       : len=356 tail=#1#11/3/2025   ← 许可证已写入，尾部日期格式正确
```

`tail` 那 14 个字符特别有诊断价值：`#1#11/3/2025` 这个形态一旦不对，说明存储格式有问题。

**第二层：加载层面（`asar_pack.js verify`）。**

```bash
node tools/asar_pack.js verify backup/app.asar.orig
# 期望：rebuilt=... original=... byteIdentical=true
```

这一条**只对原始备份做**，作用是证明「读→拼」路径无损。它是所有后续改动的基准。如果这一步不是 `true`，说明重打包工具本身有问题，后面的一切都不可信。

**第三层：运行时层面（诊断日志）。**

```
%TEMP%\typora_re\entry.log
```

这份日志是整个方案的可观测性核心。按启动顺序应该出现：

```
=== entry hook boot pid=12345 ===
pristine bytes: 1383
fs shield on fs
fs shield on original-fs
createHash hook on
publicDecrypt hook on
native-reg hooked
license-wipe guard installed
hardened license guard installed
net observer on https
network observer ready
browser hooks installed
=== entry hook ready ===
patch_extra loaded
renew interceptor installed
```

**这就是「按预期顺序检查」的方法。** 每一项缺失都能指向具体故障：

| 缺失项 | 指向的问题 |
|---|---|
| `=== entry hook boot ===` 整条没有 | 钩子没进 asar，注入失败 |
| `fs shield on original-fs` 缺失 | `original-fs` require 失败，自检可能不过 |
| `publicDecrypt hook on` 缺失 | crypto 模块不可用，验签会失败 |
| `native-reg hooked` 缺失 | 原生模块没加载，IDate 补丁无效 |
| `patch_extra loaded` 缺失 | 扩展模块没部署到 resources |
| `renew interceptor installed` 缺失 | `electron.net` 不可用，续约没拦上 |

### 7.2 关键路径的专项验证

**验签路径**，日志里应该看到：

```
publicDecrypt bufLen=344
builtin key failed (error:04099079:rsa routines:RSA_padding_check_PKCS1_type_2:pkcs decoding error) - trying local key
local key ok: {"email":"...","license":"...","fingerprint":"...","deviceId":"...","version":"1.14.10","date":"11/3/2025"}
```

三行合起来说明：

1. 客户端确实拿 344 字节的密文去解密了（对应 RSA-2048）。
2. 内置公钥失败——**这是预期的**，因为证是我签的。
3. 本地公钥成功，且解出的 JSON 字段齐全。

**如果第一行就没有**，说明客户端根本没调 `publicDecrypt`，可能是版本差异，验签方式变了。

**如果第三行的 JSON 字段不完整**，说明签发的明文结构不对，要回去比对。

**自检路径**，日志里应该看到：

```
shield readFileSync
```

出现了就说明客户端读入口文件时被盾接住了。**如果完全没有这一行**，说明客户端没做这层自检（或者用了别的读文件 API），这不是问题，但要知道。

**指纹路径**，日志里应该看到：

```
FINGERPRINT parts=["8f3a...-....-....-....-............","typora"] fp=A1b2C3d4E5
```

这一行是验证「我对指纹算法的理解是否正确」的直接证据。`parts` 里应该是 `[MachineGuid, "typora"]` 两个元素，`fp` 应该是 10 位。**如果 `parts` 的内容和预期不符，说明比对逻辑不同，需要重新推导。**

**续约路径**，日志里应该看到：

```
RENEW intercepted, blob=344
```

以及后续的响应处理。`blob=344` 说明正确读到了许可证密文并放进了成功响应里。

**如果看到**：

```
renew: no live response, serving offline success
```

说明走了断网兜底。**偶发出现是正常的**（网络抖动），但每次启动都出现，说明网络层拦截干扰了真实请求，需要检查。

### 7.3 行为层面的验收

技术日志都对，但最终要落到用户能感知的行为上。四条：

1. **「帮助 → 我的许可证…」能打开，并显示已激活信息。** 这是最关键的一条——它同时验证了「弹窗被精确拦截」和「许可证页被正确放行」两个相反的动作。
2. **没有任何催激活弹窗**，冷启动、热重启各试几次。
3. **状态稳定**，隔几个小时（跨过 12 小时续约点）再打开还是激活状态。这一条验证续约拦截。
4. **断网状态下也能保持激活**，拔网线重启验证兜底路径。

**这四条覆盖的是「三条关 + 弹窗策略」的组合行为，而不是单点。** 任何一条挂了，都能从上一节的日志里定位。

---

## 八、这个方案的性质，以及它的边界

最后一章，说说这个方案的定位。这部分比技术细节更值得写下来。

### 8.1 它不是「破解加密」

整个过程里，**没有一次尝试破解 RSA-2048，没有一次尝试提取官方私钥，没有一次尝试伪造服务器的签名。**

做的全是：

- 用自建密钥对，把**信任锚**（验签用的公钥）换掉。
- 在**观测点**（读文件、收网络响应）上做重定向。
- 在**判定点**（弹窗参数、注册表写入）上做过滤。

这些都是**结构层面的替换**，不是密码学层面的攻破。

这个区分很重要，因为它决定了难度的量级。RSA-2048 的私钥在当前算力下不可提取。但「客户端用什么公钥验签」这个事实，是一行配置，改它不需要任何算力。

**大多数本地授权的软肋不在密码学，而在于「判断依据和判断逻辑都在攻击者可控的进程里」。** 这是架构问题，不是实现问题。用再强的算法也救不回来。

### 8.2 它有效的前提条件

这套方法能成立，依赖三个前提。任何一个不成立，整套失效：

**前提一：验签的信任锚可以在运行时被替换。**

它成立，是因为验签走的是 `crypto.publicDecrypt`，而 `crypto` 是普通 JS 模块，可以被 require 拦截和包装。

如果验签发生在**原生代码里**（C++ 插件、Electron 的内置校验），JS 层就碰不到，这套办法直接失效。

**前提二：自检发生在被改代码之后。**

它成立，是因为完整性自检是 JavaScript 逻辑，在被注入的 `launch.dist.js` 之后执行。

如果 Electron 启用了 **asar integrity 熔断**（在 bootstrap 阶段就校验整个 asar，任何改动直接拒绝启动），那么我的 JS 一行都执行不到，fs 盾也就没有机会装上。

**这一条是这套方案最脆弱的环节**，因为它是「上游决定」而非「这个应用的决定」。一旦官方打开这个开关，前面的所有工作全部作废。

**前提三：续约请求走的是可拦截的网络 API。**

它成立，是因为走 `electron.net` / `https`，都是 JS 可包装的模块。

如果改用原生 HTTP 客户端（如 Rust/C++ 写的网络层），或者走独立进程，就碰不到。

### 8.3 它对版本变化的脆弱点

`1.14.x` 内部通用，但换大版本这些地方会对不上：

| 脆弱点 | 具体值 | 变了会怎样 |
|---|---|---|
| 入口文件名 | `launch.dist.js` | 注入目标找不到 |
| 入口开头 | `"use strict";` | 语法门拒绝 |
| 验签 API | `crypto.publicDecrypt` | 钩子挂不上 |
| 许可证位置 | `HKCU\Software\Typora\SLicense` | 读不到、写不进 |
| 注册表模块 | `native-reg` | 所有注册表钩子失效 |
| 续约域名 | `store.typora.io`、`typoraio.cn` | 拦截不命中 |
| 弹窗参数 | `needLicense`、`hasActivated` | 要么全拦要么不拦 |
| 试用日期键 | `IDate` | 试用期逻辑不受控 |

**这是一个必须明确承认的事实：方案绑定的不是「Typora」这个抽象的产品，而是「Typora 1.14.x 这个具体的实现」。** 抽象的策略是通用的，具体的脚本不是。

### 8.4 已知的、未修的小缺陷

诚实记录几个留在代码里没有处理的问题，因为它们不影响主路径，但会影响可维护性：

**缺陷一：续约成功响应里的版本号是写死的。**

```js
const body = {
  success: true,
  type: 1,
  v: "win|1.14.10",        // ← 写死
  ...
};
```

而许可证签发那边是动态读版本号的。两者不一致。

目前 1.14.x 能过，说明客户端拿这个字段做的比对不严格（或者根本不比）。但如果某个版本开始严格比对 `v` 字段，这里会先断。

**修法**：把版本号从 `process` 或 `app.getVersion()` 动态取。留着的理由是「现在能跑，改它有引入新问题的风险」。

**缺陷二：重打包只支持根目录平铺的 asar。**

`buildArchive` 里这样取条目：

```js
const offsets = files.map((f) => ({
  path: f.path,
  off: Number(header.files[stripSlash(f.path)].offset),
  data: f.data,
}));
```

`header.files[stripSlash(f.path)]` 直接按根级键取。而 `readArchive` 的 `walk` 是递归的，会进子目录。

Typora 的 asar 恰好只有根级条目，所以能用。一旦出现嵌套目录，这里会拿到 `undefined` 然后崩。

**修法**：写一个和 `walk` 对称的 `setByPath`，逐级下行。留着的理由同上——当前目标用不到。

**缺陷三：诊断日志无限增长。**

所有日志都是 `appendFileSync`，从不轮转：

```js
fs.appendFileSync(LOG, "[" + new Date().toISOString() + "] " + m + "\n");
```

每次启动写十几行，长期使用会累积到几 MB。功能上无害（只是文本文件），但不优雅。

**修法**：启动时检查文件大小，超过 1MB 就重命名或截断。留着的理由是「删掉 `%TEMP%\typora_re` 就行，成本极低」。

**这三条共性：都是「能用但不够好」的地方，而不是「会出错」的地方。** 记录它们的意义在于：如果将来要接手维护，知道哪些坑已经踩过、哪些是主动留下而不是疏忽。

### 8.5 从这件事里带走的通用认知

最后收一下，这段经历里真正可迁移的部分：

**一、先问「判断依据从哪来」，而不是「怎么绕过判断」。**

每次遇到授权、限流、风控这类问题，第一件事是画流程图：谁在读什么、在哪里判断、判断结果影响什么。绕过判断永远是下策（脆弱、易变），改判断依据才是上策（稳定、少改）。

**二、观测点比事实更容易改变。**

磁盘上的文件是「事实」，读它的动作是「观测」。事实难以同时满足两个矛盾的要求（既是原版又是补丁版），但观测可以。

这个思路适用范围远超授权：任何「我需要让 A 看到 X，让 B 看到 Y」的场景，都可以在观测层做文章。

**三、伪造的成本和真实性的面积成正比。**

手搓一个 `IncomingMessage` 要补十几个字段还漏，而「用真实的响应对象、只换 body」几乎零成本。

**所以永远优先考虑「借用真实、只改一处」，而不是「完整重建」**。这条在接口 mock、协议模拟、系统兼容层里全都成立。

**四、挂载点必须幂等，必须有上限，必须能报告失败。**

`Module._load` 会被调几十次，`setInterval` 要有次数上限，`installBrowserHooks` 要返回布尔值。这三样缺一个，patch 就会在某个边缘场景变成性能问题或静默失效。

**五、把不可再生的信息固化进产物。**

注入时是唯一能拿到干净原始字节的时刻。错过它就永久丢失。任何「一次性的、不可重新获取的」信息，都必须在能安全拿到的那一刻写进产物，而不是指望运行时能找到。

**六、静默失败是最坏的失败。**

缺失扩展模块要写日志、被挡下来的写入要记下头尾、每项安装都要有一行「installed」。这些日志不占什么成本，但决定了出问题时你是「五分钟定位」还是「一整天猜测」。

---

## 尾声

写这篇的目的不是留下一个工具，而是留下**一条推理链路**：

> 一个只带公钥的客户端，凭什么判定自己已被授权？
> → 因为它解密后比对字段。
> → 谁控制那把公钥，谁就控制谁能签发。
> → 那它为什么不自己检查代码？
> → 它检查了，但检查发生在我的代码之后。
> → 那它为什么不向服务器对账？
> → 它对了，但对账走的是我能拦截的网络 API。
> → 那怎么把代码安全地塞进去？
> → 在原版备份上做，加三道门，失败即停止。

每一环都是「它防了什么 → 它为什么防不住 → 我该在哪一层动手」。这条链路在换一个软件、换一个平台之后依然成立，只需重新填一遍具体值。

具体的脚本会随版本失效。这条推理方式不会。
