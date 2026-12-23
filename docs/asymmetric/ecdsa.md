---
comments: true
---

# ECDH 与 ECDSA

!!! abstract "一句话"

    **ECDH 是椭圆曲线版的 DH 密钥交换，ECDSA 是椭圆曲线版的数字签名。** 搭配 P-256 曲线，它们是兼容性最好的一对组合；但 ECDSA 对随机数极其敏感，用错一次私钥就没了。

## ECDH：换了一种"混颜料"

思路和 [DH](dh.md) 完全一样，只是把"模幂"换成了 [椭圆曲线](ecc.md) 上的"标量乘法"。

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A: 私钥 a，公钥 A = aG
    Note over B: 私钥 b，公钥 B = bG
    A->>B: 公钥 A
    B->>A: 公钥 B
    Note over A: 共享点 S = aB
    Note over B: 共享点 S = bA
    Note over A,B: aB = bA = abG，取 S 的 x 坐标再过 KDF
```

和 DH 一样，ECDH 本身 **不认证身份**，需要签名或证书配合。

## ECDSA：签名与验签

设私钥为 $d$，公钥为 $Q = dG$，曲线的阶为 $n$。

```mermaid
flowchart LR
    M["消息 m"] --> H["哈希<br/>e = H(m)"]
    H --> S(["签名"])
    K["一次性随机数 k"] --> S
    D["私钥 d"] --> S
    S --> SIG["签名 (r, s)"]
```

1. 算消息哈希 $e = H(m)$。
2. 生成一次性随机数 $k$，算点 $R = kG$，取它的 x 坐标作为 $r$。
3. 算 $s = k^{-1}(e + r \cdot d) \bmod n$。
4. 签名就是一对数 $(r, s)$。

验签的人用公钥 $Q$ 重新算出一个点，检查它的 x 坐标是否等于 $r$。

## 随机数 k 是命门

ECDSA 每次签名都需要一个全新的、不可预测的 $k$。这是它最危险的地方。

<div class="hc-blocks">
<span class="k">同一个 k</span><span class="op">+</span><span class="p">两条不同消息</span><span class="op">→</span><span class="x">两条简单方程</span><span class="op">→</span><span class="x">解出私钥 d</span>
</div>

| k 出了什么问题 | 后果 | 真实案例 |
| --- | --- | --- |
| 重复使用 | 两个签名即可算出私钥 | 2010 年索尼 PS3：固件签名的 k 是固定值；2013 年 Android 随机数缺陷导致比特币被盗 |
| 可预测 | 一个签名即可算出私钥 | 随机数生成器有缺陷或熵不足的设备 |
| 只是略有偏差 | 收集足够多签名后可算出私钥 | 2024 年 PuTTY 的 P-521 密钥漏洞 |

!!! tip "解药：确定性 k"

    RFC 6979 规定用"私钥 + 消息哈希"经 HMAC 推导出 $k$：同样的输入永远得到同样的 $k$，完全不依赖签名时的随机数质量。

    [Ed25519](ed25519.md) 则从设计上就是确定性的，这是推荐它的重要原因。

## 签名可塑性

如果 $(r, s)$ 是合法签名，那么 $(r, n - s)$ **也是** 合法签名。

对大多数应用这无伤大雅，但如果你把"签名的字节"当作唯一 ID（比如交易哈希），就会出问题。比特币等系统因此强制要求使用较小的那个 $s$（low-s）。

## P-256 还是 secp256k1

| | P-256（secp256r1） | secp256k1 |
| --- | --- | --- |
| 制定者 | NIST | SECG |
| 特点 | 参数由种子生成 | 参数极简：$y^{2}=x^{3}+7$ |
| 主要用途 | TLS、证书、Passkeys、政企合规 | 比特币、以太坊 |
| 库支持 | 几乎所有标准库和硬件 | 需要专门的库（如 libsecp256k1） |

两者安全强度相当（约 128 位）。**不做区块链就用 P-256。**

## 代码

=== "Python"

    ```python
    from cryptography.hazmat.primitives import hashes
    from cryptography.hazmat.primitives.asymmetric import ec
    from cryptography.hazmat.primitives.kdf.hkdf import HKDF

    # ---- ECDH：密钥交换 ----
    alice = ec.generate_private_key(ec.SECP256R1())
    bob = ec.generate_private_key(ec.SECP256R1())

    s1 = alice.exchange(ec.ECDH(), bob.public_key())   # 双方只交换公钥
    s2 = bob.exchange(ec.ECDH(), alice.public_key())
    assert s1 == s2

    key = HKDF(algorithm=hashes.SHA256(), length=32,   # 共享秘密先过 HKDF
               salt=None, info=b"demo v1 session key").derive(s1)

    # ---- ECDSA：签名与验签 ----
    msg = b"Hello Cryptography"
    alg = ec.ECDSA(hashes.SHA256(), deterministic_signing=True)   # RFC 6979
    sig = alice.sign(msg, alg)                    # DER 编码的 (r, s)
    alice.public_key().verify(sig, msg, alg)      # 失败抛 InvalidSignature
    ```

=== "Golang"

    ```go
    package main

    import (
        "bytes"
        "crypto/ecdh"
        "crypto/ecdsa"
        "crypto/elliptic"
        "crypto/hkdf"
        "crypto/rand"
        "crypto/sha256"
        "fmt"
    )

    func main() {
        // ECDH：P-256 密钥交换 + HKDF（Go 1.24+ 标准库自带 crypto/hkdf）
        alice, _ := ecdh.P256().GenerateKey(rand.Reader)
        bob, _ := ecdh.P256().GenerateKey(rand.Reader)
        s1, _ := alice.ECDH(bob.PublicKey())
        s2, _ := bob.ECDH(alice.PublicKey())
        key, _ := hkdf.Key(sha256.New, s1, nil, "demo v1 session key", 32)
        fmt.Println(bytes.Equal(s1, s2), len(key))

        // ECDSA：P-256 签名与验签
        priv, _ := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
        digest := sha256.Sum256([]byte("Hello Cryptography"))
        sig, _ := ecdsa.SignASN1(rand.Reader, priv, digest[:])
        fmt.Println(ecdsa.VerifyASN1(&priv.PublicKey, digest[:], sig))
    }
    ```

!!! warning "常见坑"

    - **自己生成 k**：永远不要。让库来做，并优先启用确定性签名。
    - **ECDH 的结果直接当密钥**：先过 [HKDF](../hybrid/hkdf.md)。
    - **签名编码搞混**：ECDSA 签名有 DER 和"r‖s 定长拼接"两种格式，JWT、WebAuthn、TLS 用的不一样，对接时先确认。
    - **同一把密钥既做 ECDH 又做 ECDSA**：分开，各用一对。

!!! tip "最佳实践"

    - 新项目能选就选 **[X25519](x25519.md) + [Ed25519](ed25519.md)**。
    - 需要 FIPS 认证、硬件支持或最广兼容性：**P-256**（ECDH + ECDSA，哈希用 SHA-256）。
    - ECDSA 尽量用 **RFC 6979 确定性签名**。
    - ECDH 每次会话用临时密钥，获得前向保密。

下一步：[X25519](x25519.md)
