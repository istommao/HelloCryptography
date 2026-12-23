---
comments: true
---

# 密码协议

!!! abstract "一句话"

    **算法是砖，协议是房子。** 砖再结实，房子盖歪了照样塌——现实中出事的往往不是 AES 或 RSA，而是把它们拼起来的方式。

## 从"原语"到"协议"

前面章节讲的哈希、AEAD、密钥交换、签名，都叫 **密码原语（primitive）**：每个只解决一个小问题。

**密码协议（protocol）** 规定的是：谁先说话、发什么、怎么验证、出错了怎么办。

```mermaid
flowchart LR
    subgraph P["原语 = 砖"]
        H["哈希"]
        A["AEAD"]
        X["密钥交换"]
        S["数字签名"]
        K["KDF"]
    end
    P --> R{{"协议 = 图纸<br/>消息顺序 + 校验规则"}}
    R --> T["TLS"]
    R --> G["Signal"]
    R --> W["WireGuard"]
    R --> O["……"]
```

## 一条安全信道要解决的五件事

不管是 TLS、SSH 还是 WireGuard，握手阶段做的事情几乎一样：

```mermaid
flowchart LR
    A["① 协商参数<br/>用哪个版本、哪套算法"] --> B["② 认证身份<br/>你真的是你吗"]
    B --> C["③ 协商密钥<br/>临时密钥交换"]
    C --> D["④ 保护数据<br/>AEAD 加密每条记录"]
    D --> E["⑤ 前向保密<br/>用完即焚"]
```

| 要解决的事 | 用到的积木 | 做错了会怎样 |
| --- | --- | --- |
| ① 协商参数 | 版本号、算法列表 | **降级攻击**：被诱导用上早该淘汰的算法 |
| ② 认证身份 | [证书](../signature/certificate.md)、[签名](../signature/index.md)、预置公钥 | **中间人攻击**：和冒牌货建立了"安全"连接 |
| ③ 协商密钥 | [X25519](../asymmetric/x25519.md)、[ML-KEM](../pqc/ml_kem.md)、[HKDF](../hybrid/hkdf.md) | 密钥可被推算或被第三方掌握 |
| ④ 保护数据 | [AEAD](../symmetric/aead.md) | 被窃听、篡改、重放、乱序 |
| ⑤ 前向保密 | 临时（ephemeral）密钥 | 长期私钥一旦泄露，历史流量全部解开 |

!!! info "前向保密（Forward Secrecy）"

    每次会话都用 **一次性的临时密钥** 做密钥交换，会话结束就销毁。
    这样即使服务器的长期私钥哪天被偷，攻击者也解不开以前录下的流量。

## 协议地图

<div class="grid cards" markdown>

-   :material-web:{ .lg .middle } **TLS 1.3**

    ---

    互联网的安全底座：HTTPS、邮件、API、QUIC 全靠它。

    [:octicons-arrow-right-24: TLS 1.3](tls.md)

-   :material-message-lock:{ .lg .middle } **端到端加密**

    ---

    连服务器都看不到内容：Signal 协议、双棘轮与群聊标准 MLS。

    [:octicons-arrow-right-24: Signal / MLS](e2ee.md)

-   :material-console:{ .lg .middle } **SSH、WireGuard 与 Noise**

    ---

    远程登录与 VPN：从"什么都能协商"到"什么都不协商"。

    [:octicons-arrow-right-24: SSH、WireGuard 与 Noise](ssh_wireguard.md)

-   :material-fingerprint:{ .lg .middle } **Passkeys 与 WebAuthn**

    ---

    用公钥签名取代口令，天然防钓鱼的登录方式。

    [:octicons-arrow-right-24: Passkeys](passkeys.md)

-   :material-ticket-confirmation:{ .lg .middle } **JWT 与 JOSE**

    ---

    无处不在的签名令牌，也是踩坑重灾区。

    [:octicons-arrow-right-24: JWT](jwt.md)

-   :material-form-textbox-password:{ .lg .middle } **PAKE**

    ---

    只凭一个口令就能安全握手，口令本身从不出门。

    [:octicons-arrow-right-24: SRP / OPAQUE](pake.md)

</div>

## 协议为什么比算法更容易出事

- **状态多**：握手有先后顺序，每一步都可能被跳过、重放、乱序。
- **要兼容**：为了照顾老客户端保留旧算法，就给了攻击者"降级"的机会。
- **参与方多**：客户端、服务器、中间盒、CA……每一方的实现都可能有 bug。
- **证明难**：TLS 1.3 是第一个在定稿前就被形式化工具（ProVerif、Tamarin）系统验证过的 TLS 版本。

想看这些问题在现实里长什么样，翻一翻 [著名漏洞复盘](../best_practice/attacks.md)。

!!! danger "不要自己设计协议"

    "先交换个公钥，再用 AES 加密发过去"——这种自创协议几乎一定漏掉重放、降级、身份绑定中的某一项。

    - 两台机器之间通信：直接用 **TLS 1.3**。
    - 需要自定义握手（嵌入式、P2P）：用 **Noise** 框架。
    - 只是想"用对方公钥加密一段数据"：用 [HPKE](../hybrid/hpke.md)。

!!! tip "最佳实践"

    - 先问"有没有现成协议能用"，答案几乎总是有。
    - 选 **协商空间小** 的协议和配置：能选的越少，能错的越少。
    - 必须具备 **前向保密** 和 **双向确认握手完整性**（握手记录被签名或 MAC）。
    - 2026 年新上的系统，密钥交换直接考虑 **后量子混合**（如 `X25519MLKEM768`）。
    - 协议库保持更新：大多数协议漏洞靠升级版本就能修掉。

下一步：[TLS 1.3](tls.md)
