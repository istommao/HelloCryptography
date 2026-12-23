---
comments: true
---

# 非对称密码学

!!! abstract "一句话"

    **一对钥匙：公钥随便发，私钥自己藏。** 非对称密码学（也叫公钥密码学）解决了对称加密最头疼的问题——素不相识的两个人，怎么安全地建立信任和共享密钥。

## 公钥的直觉：信箱

把公钥想成 **信箱的投递口**，把私钥想成 **开信箱的钥匙**。

```mermaid
flowchart LR
    S["任何人"] -->|"用公钥投信 🔓"| M["信箱<br/>里面是密文"]
    M -->|"只有私钥能打开 🔑"| R["信箱主人"]
```

- 投递口对所有人开放：**公钥可以公开**，贴在网站上都行。
- 钥匙只有主人有：**私钥绝不外传**。
- 从公钥反推私钥，在数学上"做得到但算不完"（见 [困难问题](../basics/hard_problems.md)）。

## 三大用途

<div class="grid cards" markdown>

-   :material-handshake:{ .lg .middle } **密钥交换**

    ---

    双方在公开信道上"商量"出一把共享密钥，窃听者全程旁听也算不出来。

    [:octicons-arrow-right-24: DH](dh.md) · [X25519](x25519.md)

-   :material-draw:{ .lg .middle } **数字签名**

    ---

    私钥签名、公钥验证。证明"这确实是我发的，而且没被改过"。

    [:octicons-arrow-right-24: Ed25519](ed25519.md) · [数字签名](../signature/index.md)

-   :material-email-lock:{ .lg .middle } **公钥加密**

    ---

    用对方公钥加密，只有对方私钥能解。实际中只用来加密一把很短的对称密钥。

    [:octicons-arrow-right-24: RSA](rsa.md) · [HPKE](../hybrid/hpke.md)

</div>

## 算法地图

| 算法 | 用途 | 状态 | 说明 |
| --- | --- | --- | --- |
| **[X25519](x25519.md)** | 密钥交换 | <span class="hc-tag ok">推荐</span> | 快、密钥短、不容易用错 |
| **[Ed25519](ed25519.md)** | 签名 | <span class="hc-tag ok">推荐</span> | 确定性签名，躲开随机数的坑 |
| **[ECDH / ECDSA](ecdsa.md)**（P-256） | 密钥交换 / 签名 | <span class="hc-tag ok">推荐</span> | 兼容性最好，硬件与合规场景首选 |
| [RSA](rsa.md)（≥ 2048 位） | 签名 / 加密 | <span class="hc-tag warn">遗留</span> | 仍然到处都是，但又慢又大 |
| [有限域 DH](dh.md)（≥ 2048 位） | 密钥交换 | <span class="hc-tag warn">遗留</span> | 已被椭圆曲线版本取代 |
| DSA、RSA-1024 | — | <span class="hc-tag bad">已淘汰</span> | 不要再用 |
| [ML-KEM / ML-DSA](../pqc/index.md) | 密钥封装 / 签名 | <span class="hc-tag new">前沿</span> | 抗量子，2024 年成为 NIST 标准 |

!!! question "拿不准选哪个？"

    密钥交换用 **X25519**，签名用 **Ed25519**。只有在需要兼容老系统或满足特定合规要求时，才考虑 P-256 或 RSA。

## Curve25519 一家人

这三个名字经常一起出现，其实是"一条曲线，两种用法"：

```mermaid
flowchart TD
    C["Curve25519<br/>一条椭圆曲线<br/>2005 年 Daniel J. Bernstein 发布"]
    C -->|"蒙哥马利形式"| X["X25519<br/>密钥交换函数"]
    C -->|"等价的爱德华形式"| E["Ed25519<br/>数字签名算法"]
```

- **Curve25519** 是曲线本身，名字来自它的素数 $2^{255} - 19$。
- **X25519** 是在这条曲线上做 Diffie-Hellman 密钥交换的函数。
- **Ed25519** 是在与它等价的爱德华曲线上做的签名算法。

!!! info "蒙哥马利曲线"

    $$
    y^{2}=x^{3}+486662 x^{2}+x
    $$

    这就是 Curve25519 的方程。想先弄懂"曲线上的点怎么做运算"，看 [椭圆曲线入门](ecc.md)。

## 它很慢，所以从不单独上场

非对称运算比对称加密慢几个数量级，而且一次只能处理很短的数据。

所以真实系统里永远是 **搭配使用**：

```mermaid
flowchart LR
    A["非对称<br/>交换出一把会话密钥"] --> B["对称 AEAD<br/>加密全部数据"]
```

这就是 [混合密码学](../hybrid/index.md)，TLS、Signal、SSH 全是这个套路。

!!! warning "量子计算机的阴影"

    RSA、DH、椭圆曲线依赖的数学难题，都能被足够大的量子计算机用 **Shor 算法** 高效破解。

    这样的机器今天还不存在，但"现在截获、将来解密"的风险已经存在。应对方案见 [后量子密码学](../pqc/index.md)。

!!! tip "最佳实践"

    - 新系统：密钥交换用 **X25519**，签名用 **Ed25519**。
    - 需要 FIPS 或最广兼容性：**P-256**（ECDH / ECDSA）。
    - RSA 只为兼容保留，至少 2048 位，加密用 OAEP、签名用 PSS。
    - 非对称只负责"建立密钥"和"签名"，数据本身交给 [AEAD](../symmetric/aead.md)。
    - 长期保密的数据，现在就开始规划 [后量子迁移](../pqc/migration.md)。

下一步：[RSA](rsa.md)
