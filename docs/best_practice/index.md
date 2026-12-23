---
comments: true
---

# 算法选择速查表（2026）

!!! abstract "一句话"

    **不知道选什么，就照这张表抄。** 每一行都是当前业界共识的默认答案：不追新、不冷门、有成熟库。

## 我要做什么 → 用这个

| 我要…… | <span class="hc-tag ok">用这个</span> | <span class="hc-tag bad">别用</span> | 章节 |
| --- | --- | --- | --- |
| **加密数据**（对称） | AES-256-GCM<br/>ChaCha20-Poly1305<br/>XChaCha20-Poly1305 | ECB、裸 CBC / CTR、DES、3DES、RC4 | [AEAD](../symmetric/aead.md) |
| **算哈希 / 指纹** | SHA-256、SHA-512<br/>SHA-3、BLAKE2 / BLAKE3 | MD5、SHA-1 | [Hash](../hashing/index.md) |
| **防篡改**（有共享密钥） | HMAC-SHA256 | 自己拼 `hash(key + msg)` | [HMAC](../mac/hmac.md) |
| **存用户口令** | Argon2id<br/>（退而求其次：scrypt、bcrypt） | MD5 / SHA-256 直接哈希、明文、可逆加密 | [口令哈希](../kdf/password_hashing.md) |
| **从一把密钥派生多把** | HKDF-SHA256 | 直接截断、直接复用 | [HKDF](../hybrid/hkdf.md) |
| **密钥交换** | X25519<br/>后量子混合：X25519MLKEM768 | 静态 DH、1024 位 DH、RSA 密钥传输 | [X25519](../asymmetric/x25519.md)、[ML-KEM](../pqc/ml_kem.md) |
| **数字签名** | Ed25519<br/>ECDSA P-256（兼容）<br/>后量子：ML-DSA | RSA-1024、DSA、带 SHA-1 的签名 | [Ed25519](../asymmetric/ed25519.md)、[ECDSA](../asymmetric/ecdsa.md)、[ML-DSA](../pqc/ml_dsa.md) |
| **用公钥加密** | HPKE<br/>RSA-OAEP ≥3072 位（仅兼容） | RSA PKCS#1 v1.5 加密、"教科书 RSA" | [HPKE](../hybrid/hpke.md)、[RSA](../asymmetric/rsa.md) |
| **网络传输** | TLS 1.3（保留 TLS 1.2 兼容） | SSL、TLS 1.0 / 1.1、自创协议 | [TLS 1.3](../protocols/tls.md) |
| **生成随机数** | 操作系统 CSPRNG<br/>`secrets` / `crypto.getRandomValues` / `crypto/rand` | `Math.random`、`random`、时间戳 | [随机数](../random_numbers/intro.md) |
| **加密文件** | age | 自己写"AES 加密小工具"、zip 传统加密 | [工具箱](../resource/tools.md) |
| **全盘加密** | 系统自带：LUKS、BitLocker、FileVault（AES-XTS） | 自己实现 | [分组模式](../symmetric/modes.md) |
| **用户登录** | Passkeys（WebAuthn） | 只有口令、短信验证码当唯一因素 | [Passkeys](../protocols/passkeys.md) |
| **保管密钥** | KMS / HSM / 系统钥匙串 | 写进代码、提交到 Git | [密钥管理](key_management.md) |

## 三步决策

```mermaid
flowchart TD
    Q0{"数据要在网络上传？"} -->|"是，两端实时通信"| TLS["TLS 1.3<br/>别自己拼"]
    Q0 -->|"否，或要存储 / 离线传递"| Q1{"需要保密吗？"}
    Q1 -->|"只要防篡改"| Q2{"双方有共享密钥？"}
    Q2 -->|"有"| MAC["HMAC-SHA256"]
    Q2 -->|"没有，要让任何人可验证"| SIG["Ed25519 签名"]
    Q1 -->|"要保密"| Q3{"双方有共享密钥？"}
    Q3 -->|"有"| AEAD["AEAD<br/>AES-256-GCM / ChaCha20-Poly1305"]
    Q3 -->|"没有，只有对方公钥"| HPKE["HPKE / age"]
    Q3 -->|"只有一个口令"| PW["Argon2id 派生密钥<br/>再用 AEAD"]
```

## 安全强度：瞄准 128 位以上

<div class="hc-stats">
<div><b>≥128</b><span>位：今天的底线</span></div>
<div><b>256</b><span>位对称密钥：长期保密</span></div>
<div><b>混合</b><span>经典 + 后量子：密钥交换</span></div>
</div>

| 安全强度 | 对称 | 哈希（抗碰撞） | RSA / DH | 椭圆曲线 | 结论 |
| --- | --- | --- | --- | --- | --- |
| ~80 位 | — | SHA-1 | 1024 | 160 | <span class="hc-tag bad">已淘汰</span> |
| ~112 位 | 3DES（已禁止用于加密） | SHA-224 | 2048 | P-224 | <span class="hc-tag warn">存量可用，别新上</span> |
| **~128 位** | AES-128 | SHA-256 | 3072 | P-256、X25519、Ed25519 | <span class="hc-tag ok">默认</span> |
| ~192 位 | AES-192 | SHA-384 | 7680 | P-384 | <span class="hc-tag ok">高要求</span> |
| ~256 位 | AES-256 | SHA-512 | 15360 | P-521 | <span class="hc-tag ok">长期保密</span> |

!!! info "量子计算机改变了什么"

    - **RSA、DH、椭圆曲线**：会被 Shor 算法彻底攻破，密钥再长也没用 → 换成后量子算法。
    - **对称加密和哈希**：只被 Grover 算法削弱一些 → AES-128、SHA-256 仍可继续用；长期保密或有合规要求时选 AES-256、SHA-384。
    - 攻击者现在就可以 **先把密文存下来，等以后再破**。所以需要保密十年以上的数据，密钥交换应尽早换成混合方案。

    时间表与做法见 [后量子迁移路线](../pqc/migration.md)；强度是怎么算出来的见 [安全性如何衡量](../chapter_preface/security.md)。

## 已淘汰清单

看到下面这些，就该排期替换了：

| 算法 / 协议 | 状态 | 问题 | 换成 |
| --- | --- | --- | --- |
| [MD5](../hashing/md5.md) | <span class="hc-tag bad">已破解</span> | 几秒钟就能造出碰撞 | SHA-256 |
| [SHA-1](../hashing/sha.md) | <span class="hc-tag bad">已破解</span> | 2017 年出现实际碰撞 | SHA-256 |
| [DES / 3DES](../symmetric/des.md) | <span class="hc-tag bad">已淘汰</span> | 密钥太短；64 位分组有 Sweet32 | AES-GCM |
| RC4 | <span class="hc-tag bad">已破解</span> | 密钥流有统计偏差 | ChaCha20-Poly1305 |
| [ECB 模式](../symmetric/modes.md) | <span class="hc-tag bad">禁用</span> | 相同明文块 → 相同密文块 | AEAD |
| RSA-1024、DH-1024 | <span class="hc-tag bad">已淘汰</span> | 只有约 80 位强度 | X25519 / RSA-3072 |
| RSA PKCS#1 v1.5 加密 | <span class="hc-tag bad">禁用</span> | Bleichenbacher 填充预言机 | HPKE / RSA-OAEP |
| DSA | <span class="hc-tag bad">已淘汰</span> | 已从新版标准中移除 | Ed25519 |
| SSL、TLS 1.0 / 1.1 | <span class="hc-tag bad">已废弃</span> | POODLE、BEAST 等 | TLS 1.3 |
| 自创算法 / 自创协议 | <span class="hc-tag bad">禁用</span> | 没人审过 = 没人知道哪里错 | 标准算法 + 成熟库 |

## 五条黄金法则

<div class="grid cards" markdown>

-   :material-numeric-1-circle:{ .lg .middle } **不要自创**

    ---

    不发明算法，不设计协议，不手写实现。用标准的、被广泛审计过的。

-   :material-numeric-2-circle:{ .lg .middle } **加密必须带认证**

    ---

    对称加密一律用 AEAD。没有完整性保护的密文迟早出事。

-   :material-numeric-3-circle:{ .lg .middle } **随机数只找操作系统要**

    ---

    密钥、nonce、盐、token，全部来自系统 CSPRNG。

-   :material-numeric-4-circle:{ .lg .middle } **密钥比算法更重要**

    ---

    算法是公开的，安全全靠密钥。花在 [密钥管理](key_management.md) 上的精力应该最多。

-   :material-numeric-5-circle:{ .lg .middle } **留好升级的口子**

    ---

    密文里带上版本号和密钥 ID。算法会老、密钥会泄露，能平滑更换才叫安全。

</div>

!!! tip "最佳实践"

    - 把这张表当默认值；想偏离它，先说清楚理由。
    - 优先用 **高层库**（libsodium、Tink、age），它们已经替你做了这些选择，见 [密码库怎么选](libraries.md)。
    - 新系统密钥交换直接上 **后量子混合**；存量系统先盘点"哪里用了 RSA / ECC"。
    - 上线前对照 [常见错误](pitfalls.md) 自查一遍。

下一步：[常见错误](pitfalls.md)
