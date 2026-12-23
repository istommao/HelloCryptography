---
comments: true
---

# HKDF

!!! abstract "一句话"

    HKDF 是 **基于 HMAC 的密钥派生函数**：把一份已经足够随机的秘密（比如密钥交换的结果）提纯，再扩展成任意多把用途各异的密钥。TLS 1.3、Signal、WireGuard 都靠它。

## 为什么需要它

> 对于大多数应用程序，密钥交换得到的 `shared_key` 应该先传给密钥派生函数。这样可以把附加信息混合进密钥、派生出多个密钥，并破坏可能存在的任何结构。

一句话：**DH 的输出是"原料"，不是"成品"。**

## 两步走：先提取，后扩展

HKDF（规范见 RFC 5869）分成两个阶段：

```mermaid
flowchart LR
    IKM["输入密钥材料 IKM<br/>如 DH 共享秘密"] --> EX(["① Extract<br/>提取"])
    SALT["salt"] --> EX
    EX --> PRK["伪随机密钥 PRK<br/>固定长度，均匀随机"]
    PRK --> EP(["② Expand<br/>扩展"])
    INFO["info<br/>用途标签"] --> EP
    EP --> OKM["输出密钥 OKM<br/>想要多长给多长"]
```

<ol class="hc-steps">
<li><b>Extract（提取）</b>：<code>PRK = HMAC(salt, IKM)</code>。把不均匀的输入"压"成一把均匀的密钥。</li>
<li><b>Expand（扩展）</b>：以 PRK 为密钥反复调用 HMAC，把 <code>info</code> 和计数器搅进去，输出所需长度。</li>
</ol>

## salt 与 info

| 参数 | 用在哪一步 | 作用 | 可以省略吗 | 需要保密吗 |
| --- | --- | --- | --- | :---: |
| `salt` | Extract | 帮助提纯；让同一输入在不同场合得到不同结果 | 可以（按全零处理），有随机盐更稳妥 | ❌ |
| `info` | Expand | **域分离**：区分用途、协议、版本 | 语法上可以，但强烈建议填 | ❌ |
| `length` | Expand | 输出字节数 | — | — |

同一份输入，`info` 不同，得到的密钥互不相关：

<div class="hc-blocks">
<span class="k">shared_key</span><span class="op">+</span><span>"… encryption"</span><span class="op">→</span><span class="c">加密密钥</span>
</div>
<div class="hc-blocks">
<span class="k">shared_key</span><span class="op">+</span><span>"… authentication"</span><span class="op">→</span><span class="c">认证密钥</span>
</div>

## 代码

X25519 密钥交换之后，用 HKDF 派生出两把用途不同的密钥：

=== "Python"

    ```python
    from cryptography.hazmat.primitives import hashes
    from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
    from cryptography.hazmat.primitives.kdf.hkdf import HKDF

    alice_private_key = X25519PrivateKey.generate()
    bob_private_key = X25519PrivateKey.generate()

    # 1. 密钥交换：得到 32 字节共享秘密（不要直接当密钥用）
    shared_key = alice_private_key.exchange(bob_private_key.public_key())

    # 2. HKDF：用不同的 info 派生出用途不同的密钥
    def derive(info: bytes) -> bytes:
        return HKDF(
            algorithm=hashes.SHA256(),
            length=32,
            salt=None,
            info=info,
        ).derive(shared_key)

    enc_key = derive(b"hello-crypto v1 encryption")
    mac_key = derive(b"hello-crypto v1 authentication")
    assert enc_key != mac_key
    ```

=== "JavaScript"

    ```js
    import { hkdfSync, randomBytes } from "node:crypto";

    const sharedKey = randomBytes(32);   // 假设这是 DH 算出的共享秘密
    const salt = Buffer.alloc(0);

    const encKey = Buffer.from(
      hkdfSync("sha256", sharedKey, salt, "hello-crypto v1 encryption", 32));
    const macKey = Buffer.from(
      hkdfSync("sha256", sharedKey, salt, "hello-crypto v1 authentication", 32));

    console.log(encKey.toString("hex"), macKey.toString("hex"));
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/hkdf" // Go 1.24+；更早版本用 golang.org/x/crypto/hkdf
        "crypto/rand"
        "crypto/sha256"
        "fmt"
    )

    func main() {
        sharedKey := make([]byte, 32) // 假设这是 DH 算出的共享秘密
        rand.Read(sharedKey)

        encKey, _ := hkdf.Key(sha256.New, sharedKey, nil, "hello-crypto v1 encryption", 32)
        macKey, _ := hkdf.Key(sha256.New, sharedKey, nil, "hello-crypto v1 authentication", 32)

        fmt.Printf("%x\n%x\n", encKey, macKey)
    }
    ```

## 谁在用

<div class="grid cards" markdown>

-   :material-lock-check:{ .lg .middle } **TLS 1.3**

    ---

    整个密钥调度就是一连串的 HKDF-Extract 和 HKDF-Expand。见 [TLS 1.3](../protocols/tls.md)。

-   :material-message-lock:{ .lg .middle } **Signal 协议**

    ---

    初始握手和之后每一步"棘轮"都用 HKDF 推导新密钥。见 [端到端加密](../protocols/e2ee.md)。

-   :material-vpn:{ .lg .middle } **WireGuard / Noise**

    ---

    握手中每混入一份新的 DH 结果，就过一次 HKDF。

-   :material-email-lock:{ .lg .middle } **HPKE**

    ---

    公钥加密标准里的密钥调度部分。见 [HPKE](hpke.md)。

</div>

!!! warning "常见坑"

    - **拿 HKDF 处理口令**：HKDF 很快，对口令毫无保护。口令请用 [Argon2id](../kdf/password_hashing.md)。
    - **`info` 留空或到处用同一个**：等于没做域分离，不同用途拿到了同一把密钥。
    - **把 salt 当成秘密**：它不需要保密，安全性不能指望它。
    - **输出要得太长**：单次最多输出 255 个哈希长度（SHA-256 下约 8 KB），正常用途远用不到。

!!! tip "最佳实践"

    - 密钥交换的结果 **一律先过 HKDF**。
    - 默认 `HKDF-SHA256`；`info` 写成"应用名 + 版本 + 用途"。
    - 需要几把密钥就调用几次（或一次取出再切分），每把只用于一件事。
    - 输入已经是均匀随机的主密钥时，可以跳过 Extract，只做 Expand。

下一步：[口令哈希](../kdf/password_hashing.md)
