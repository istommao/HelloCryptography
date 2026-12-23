---
comments: true
---

# Passkeys 与 WebAuthn

!!! abstract "一句话"

    **Passkey（通行密钥）= 用一对公私钥代替口令登录。** 服务器只存公钥，私钥永不离开你的设备，而且天然防钓鱼。2026 年做登录，首选它。

## 口令到底哪里不行

<div class="grid cards" markdown>

-   :material-hook:{ .lg .middle } **会被钓鱼**

    ---

    假网站长得一模一样，你亲手把口令（和短信验证码）交了出去。

-   :material-content-copy:{ .lg .middle } **会被撞库**

    ---

    一个口令到处用，一家网站泄露，处处失守。

-   :material-database-alert:{ .lg .middle } **会被拖库**

    ---

    服务器存着口令哈希，泄露后弱口令会被离线爆破。

</div>

根本原因：口令是一个 **双方都知道的秘密**，每次登录都要把它交出去。

## 换个思路：签名代替口令

```mermaid
flowchart LR
    subgraph D["你的设备 · 认证器"]
        SK["私钥<br/>指纹 / 面容 / PIN 解锁后才能用"]
    end
    subgraph W["网站 · 依赖方 RP"]
        PK["公钥<br/>泄露了也没用"]
    end
    W -->|"① 随机挑战 challenge"| D
    D -->|"② 用私钥签名"| W
```

- **每个网站一对独立的密钥**，互不关联，也就没有"撞库"。
- 服务器上只有公钥，**拖库也拿不到能登录的东西**。
- 指纹、面容只是在本地解锁私钥，**生物特征不会上传**。

三个角色：

| 角色 | 是谁 | 干什么 |
| --- | --- | --- |
| **认证器**（Authenticator） | 手机、电脑的安全芯片、YubiKey、密码管理器 | 生成并保管私钥，负责签名 |
| **浏览器 / 系统** | Chrome、Safari、iOS、Android…… | 传话，并 **如实填入当前网站的域名** |
| **依赖方**（Relying Party） | 网站服务器 | 保存公钥，发挑战，验签名 |

WebAuthn 是浏览器和网站之间的 API（W3C 标准），加上认证器协议 CTAP，合称 **FIDO2**。

## 注册

```mermaid
sequenceDiagram
    participant A as 认证器
    participant B as 浏览器
    participant S as 网站 RP
    S->>B: 随机挑战 + 网站信息 + 用户信息
    B->>A: 创建凭据（附带真实域名）
    Note over A: 用户验证：指纹 / 面容 / PIN
    Note over A: 为该域名生成一对新密钥
    A->>B: 公钥 + 凭据 ID
    B->>S: 公钥 + 凭据 ID
    Note over S: 校验后保存公钥
```

## 登录

```mermaid
sequenceDiagram
    participant A as 认证器
    participant B as 浏览器
    participant S as 网站 RP
    S->>B: 随机挑战
    B->>A: 请签名（附带真实域名）
    Note over A: 域名对得上才找得到这把私钥
    Note over A: 用户验证：指纹 / 面容 / PIN
    A->>B: 签名（覆盖挑战 + 域名 + 计数器）
    B->>S: 签名
    Note over S: 用保存的公钥验签
```

!!! example "为什么钓鱼网站拿它没办法"

    你在 `examp1e.com`（假站）上，浏览器告诉认证器的域名就是 `examp1e.com`。
    认证器里只有 `example.com` 的密钥——**根本找不到可用的凭据**。就算签了，签名里绑着假域名，真网站也不认。

    域名是 **浏览器填的，不是人眼看的**，所以骗得了人，骗不了协议。

## 两种通行密钥

| | 同步通行密钥 | 设备绑定通行密钥 |
| --- | --- | --- |
| 私钥在哪 | 端到端加密后随账号同步（iCloud 钥匙串、Google 密码管理器、1Password 等） | 锁死在一个硬件里（YubiKey、TPM、安全芯片） |
| 换手机 | 自动跟过来 | 需要重新注册 |
| 丢设备 | 不怕，其他设备还有 | 要有备用密钥 |
| 适合 | 普通用户、绝大多数网站 | 管理员、高价值账号、合规要求高的场景 |

签名算法由网站和认证器协商，常见三种：

| 算法 | 说明 | 状态 |
| --- | --- | --- |
| **ES256** | [ECDSA](../asymmetric/ecdsa.md) P-256 + SHA-256，所有认证器都支持 | <span class="hc-tag ok">推荐</span> |
| **EdDSA** | [Ed25519](../asymmetric/ed25519.md) | <span class="hc-tag ok">推荐</span> |
| **RS256** | RSA PKCS#1 v1.5，Windows Hello 等老硬件需要 | <span class="hc-tag warn">兼容</span> |

## 和其他登录方式比一比

| 方式 | 防钓鱼 | 防拖库 | 防撞库 | 体验 |
| --- | :---: | :---: | :---: | --- |
| 口令 | ❌ | ❌ | ❌ | 要记、要输 |
| 口令 + 短信验证码 | ❌ | 部分 | ✅ | 等短信，还可能被 SIM 劫持 |
| 口令 + TOTP 动态码 | ❌ | 部分 | ✅ | 打开 App 抄 6 位数 |
| **Passkey** | ✅ | ✅ | ✅ | 按一下指纹 |

## 服务端要验证什么

<ol class="hc-steps">
<li><b>challenge</b>：必须是本次会话刚发出去的那个随机数，且只能用一次。</li>
<li><b>origin</b>：浏览器上报的来源必须是你自己的域名。</li>
<li><b>rpIdHash</b>：认证器数据里的域名哈希必须和你的 RP ID 一致。</li>
<li><b>标志位</b>：用户在场（UP）、用户已验证（UV）是否满足你的要求。</li>
<li><b>签名</b>：用注册时保存的公钥验签。</li>
<li><b>签名计数器</b>：如果认证器提供了计数器，出现回退可能意味着凭据被克隆。</li>
</ol>

这些细节很容易写漏，**请用成熟库**：SimpleWebAuthn（JS）、py_webauthn（Python）、go-webauthn（Go）、webauthn4j（Java）等。

!!! warning "常见坑"

    - **challenge 复用或不校验**：签名就能被重放。
    - **账号恢复流程太弱**：Passkey 再强，"忘记密钥？发个邮件链接"就成了新的突破口。
    - **只允许注册一把**：鼓励用户至少绑两把（比如手机 + 硬件密钥）。

!!! tip "最佳实践"

    - 新项目直接支持 Passkey 登录，口令作为过渡而不是终点。
    - 服务端用成熟的 WebAuthn 库，不要自己解析 CBOR 和验签。
    - 算法列表把 `ES256`、`EdDSA` 放前面，`RS256` 仅作兼容。
    - 管理员等高权限账号要求设备绑定的硬件密钥。
    - 认真设计账号恢复和多设备管理——它们才是整套方案的短板。

下一步：[JWT 与 JOSE](jwt.md)
