---
comments: true
---

# 混合密码学

!!! abstract "一句话"

    **非对称负责"送钥匙"，对称负责"锁数据"。** 两者各取所长，这就是混合密码学——你每天用的 HTTPS、聊天软件、文件加密，全是这个套路。

## 为什么要"混合"

<div class="grid cards" markdown>

-   :material-lightning-bolt:{ .lg .middle } **对称加密**

    ---

    ✅ 极快，数据再大也不怕

    ❌ 双方得先有同一把密钥——怎么安全地送过去？

-   :material-key-chain:{ .lg .middle } **非对称加密**

    ---

    ✅ 公钥可以公开，解决了密钥分发

    ❌ 慢几个数量级，一次只能处理很短的数据

</div>

把两者接起来，缺点正好互相抵消。

## 标准结构：KEM + DEM

```mermaid
flowchart LR
    PK["对方公钥"] --> KEM(["KEM<br/>密钥封装"])
    KEM --> ENC["封装结果 enc<br/>随密文一起发送"]
    KEM --> SS["共享秘密"]
    SS --> KDF(["KDF<br/>密钥派生"])
    KDF --> K["对称密钥"]
    K --> AEAD(["AEAD 加密"])
    P["任意大小的明文"] --> AEAD
    AEAD --> C["密文"]
```

- **KEM（Key Encapsulation Mechanism，密钥封装机制）**：用对方公钥"变出"一个共享秘密，并附带一段只有对方私钥能解开的封装结果。
- **KDF**：把共享秘密整理成合格的密钥，见 [HKDF](hkdf.md)。
- **DEM（Data Encapsulation Mechanism）**：就是 [AEAD](../symmetric/aead.md)，负责真正加密数据。

接收方做相反的事：用私钥解封装得到同一个共享秘密，派生出同一把对称密钥，再解密。

## KEM 的三个接口

| 接口 | 谁调用 | 输入 → 输出 |
| --- | --- | --- |
| `KeyGen()` | 接收方 | → 公钥、私钥 |
| `Encaps(公钥)` | 发送方 | → 封装结果 `enc`、共享秘密 |
| `Decaps(私钥, enc)` | 接收方 | → 同一个共享秘密 |

!!! info "DH 也可以当 KEM 用"

    发送方临时生成一对 [X25519](../asymmetric/x25519.md) 密钥：临时公钥就是 `enc`，DH 的结果就是共享秘密。抗量子的 [ML-KEM](../pqc/ml_kem.md) 则天生就是这套接口。

## 身边的例子

<div class="grid cards" markdown>

-   :material-web:{ .lg .middle } **TLS**

    ---

    握手用 X25519（+ ML-KEM）协商密钥，之后全部流量用 AES-GCM 或 ChaCha20-Poly1305。

    [:octicons-arrow-right-24: TLS 1.3](../protocols/tls.md)

-   :material-file-lock:{ .lg .middle } **文件加密：PGP、age**

    ---

    随机生成一把文件密钥加密内容，再用每个收件人的公钥分别加密这把文件密钥。

-   :material-email-seal:{ .lg .middle } **HPKE**

    ---

    把"给某个公钥加密一段数据"做成了标准件。

    [:octicons-arrow-right-24: HPKE](hpke.md)

-   :material-cloud-lock:{ .lg .middle } **信封加密**

    ---

    云上加密数据的标准做法：数据密钥加密数据，主密钥加密数据密钥。

    [:octicons-arrow-right-24: 信封加密](envelope.md)

-   :material-message-lock:{ .lg .middle } **Signal**

    ---

    多次 DH 建立会话，再用对称"棘轮"不断更新密钥。

    [:octicons-arrow-right-24: 端到端加密](../protocols/e2ee.md)

</div>

## "混合"的第二层意思

近几年你会频繁看到另一种"混合"（hybrid）：**经典算法 + 后量子算法一起用**。

<div class="hc-blocks">
<span class="p">X25519</span><span class="op">+</span><span class="c">ML-KEM-768</span><span class="op">→</span><span>KDF</span><span class="op">→</span><span class="k">会话密钥</span>
</div>

- 后量子算法还很新，万一将来发现漏洞，还有经典算法兜底。
- 经典算法挡不住量子计算机，由后量子算法兜底。
- 两者只要有一个没被攻破，密钥就是安全的。

详见 [后量子迁移路线](../pqc/migration.md)。

## 本章内容

<div class="grid cards" markdown>

-   :material-source-branch:{ .lg .middle } **HKDF**

    ---

    把共享秘密变成一把或多把合格的密钥。

    [:octicons-arrow-right-24: HKDF](hkdf.md)

-   :material-email-seal:{ .lg .middle } **HPKE**

    ---

    公钥加密的现代标准（RFC 9180）。

    [:octicons-arrow-right-24: HPKE](hpke.md)

-   :material-cloud-lock:{ .lg .middle } **信封加密**

    ---

    KMS 与数据密钥的配合方式。

    [:octicons-arrow-right-24: 信封加密](envelope.md)

</div>

!!! tip "最佳实践"

    - 不要用 RSA 或椭圆曲线直接加密业务数据，永远走"KEM + KDF + AEAD"。
    - 能用现成标准就别自己拼：公钥加密用 **HPKE**，文件加密用 **age**，通信用 **TLS 1.3**。
    - 共享秘密一定先过 **KDF**，并把用途写进 `info`。
    - 新设计直接考虑 **X25519 + ML-KEM** 的混合密钥交换。

下一步：[HPKE](hpke.md)
