---
comments: true
---

# 认证加密 AEAD

!!! abstract "一句话"

    **AEAD = 加密 + 防篡改，一步到位。** 今天做对称加密，默认就该选它：`AES-256-GCM` 或 `ChaCha20-Poly1305`。

## 只加密，为什么不够？

加密只保证 **别人看不懂**，不保证 **别人改不了**。

```mermaid
flowchart LR
    A["Alice<br/>转账 100 元"] -->|"密文"| M{{"攻击者<br/>看不懂，但能翻转比特"}}
    M -->|"被改过的密文"| B["Bob<br/>解密出 900 元 😱"]
```

CTR、CBC 这些"裸"的 [分组模式](modes.md) 都有这个问题：密文被改，解密照样成功，只是结果错了。

历史上大量漏洞（Padding Oracle、POODLE、Lucky13……）都源于 **"先解密，后发现不对"**。

## AEAD 长什么样

AEAD（Authenticated Encryption with Associated Data，带关联数据的认证加密）把两件事打包成一个接口：

```mermaid
flowchart LR
    K["密钥 Key"] --> E
    N["随机数 Nonce"] --> E
    P["明文 Plaintext"] --> E
    A["关联数据 AAD"] --> E
    E(["AEAD 加密"]) --> C["密文 Ciphertext"]
    E --> T["认证标签 Tag<br/>16 字节"]
```

| 输入 | 保密？ | 防篡改？ | 说明 |
| --- | :---: | :---: | --- |
| 明文 | ✅ | ✅ | 真正要保护的内容 |
| 关联数据 AAD | ❌ | ✅ | 不加密但不能被改，比如用户 ID、协议头、版本号 |
| Nonce | ❌ | ✅ | 每条消息一个，**同一把密钥下绝不能重复** |

解密时先验标签，**标签不对就直接报错，一个字节明文都不吐**。

## 主流方案怎么选

| 方案 | 状态 | Nonce | 适合场景 |
| --- | --- | --- | --- |
| **AES-256-GCM** | <span class="hc-tag ok">推荐</span> | 96 位 | 有 AES 硬件指令的服务器 / PC，TLS 1.3 主力 |
| **ChaCha20-Poly1305** | <span class="hc-tag ok">推荐</span> | 96 位 | 手机、嵌入式等纯软件环境，天然抗时序攻击 |
| **XChaCha20-Poly1305** | <span class="hc-tag ok">推荐</span> | 192 位 | Nonce 想直接随机生成、不想操心计数器 |
| **AES-GCM-SIV** | <span class="hc-tag ok">推荐</span> | 96 位 | 担心 Nonce 可能重复（抗误用，RFC 8452） |
| AES-OCB3 | <span class="hc-tag new">可用</span> | ≤120 位 | 单趟完成，速度快，专利已放弃 |
| AEGIS-128L / 256 | <span class="hc-tag new">前沿</span> | 128 / 256 位 | 极致性能，2026 年发布为 RFC 10032 |
| Ascon-AEAD128 | <span class="hc-tag new">前沿</span> | 128 位 | 物联网小芯片，NIST 轻量级密码标准 |
| AES-CCM | <span class="hc-tag new">可用</span> | 56~104 位 | 蓝牙、Wi-Fi、物联网等受限设备协议在用；要过两趟，不如 GCM 快 |
| AES-CBC + HMAC | <span class="hc-tag warn">遗留</span> | 128 位 IV | 只在兼容老系统时用，且必须"先加密后 MAC" |

!!! question "拿不准选哪个？"

    用 libsodium 就选 `XChaCha20-Poly1305`；用标准库 / 云服务就选 `AES-256-GCM`。两个都对。

## Nonce：唯一的硬性规定

Nonce = <b>N</b>umber used <b>once</b>，只用一次的数。它不需要保密，但绝不能重复。

同一把密钥、同一个 Nonce 加密两条消息会怎样？

<div class="hc-blocks">
<span class="c">C1</span><span class="op">⊕</span><span class="c">C2</span><span class="op">=</span><span class="p">P1</span><span class="op">⊕</span><span class="p">P2</span><span class="op">→</span><span class="x">明文关系泄露</span><span class="op">+</span><span class="x">认证密钥泄露，可任意伪造</span>
</div>

三种安全的 Nonce 用法：

<div class="grid cards" markdown>

-   :material-counter:{ .lg .middle } **计数器**

    ---

    每发一条 +1。最稳，但需要可靠地保存状态。TLS、WireGuard 都这么做。

-   :material-dice-multiple:{ .lg .middle } **随机 96 位**

    ---

    简单，但同一把密钥最多加密约 $2^{32}$ 条消息，之后要换密钥。

-   :material-arrow-expand-horizontal:{ .lg .middle } **随机 192 位**

    ---

    XChaCha20 的做法。空间足够大，随机生成几乎不可能撞上。

</div>

## 代码

=== "Python"

    ```python
    import os
    from cryptography.hazmat.primitives.ciphers.aead import AESGCM

    key = AESGCM.generate_key(bit_length=256)
    aead = AESGCM(key)        # 换成 ChaCha20Poly1305(key)，用法完全一样

    nonce = os.urandom(12)    # 每条消息一个新 nonce
    aad = b"user_id=42"       # 不加密、但防篡改
    ct = aead.encrypt(nonce, b"Hello Cryptography", aad)

    # 存储 / 传输：nonce + ct（ct 末尾已含 16 字节 tag）
    assert aead.decrypt(nonce, ct, aad) == b"Hello Cryptography"
    # 密文或 aad 被改动 -> 抛出 InvalidTag
    ```

=== "JavaScript"

    ```js
    const enc = new TextEncoder();
    const key = await crypto.subtle.generateKey(
      { name: "AES-GCM", length: 256 }, false, ["encrypt", "decrypt"]);

    const iv = crypto.getRandomValues(new Uint8Array(12));
    const additionalData = enc.encode("user_id=42");

    const ct = await crypto.subtle.encrypt(
      { name: "AES-GCM", iv, additionalData }, key, enc.encode("Hello Cryptography"));

    // 被篡改时 decrypt 会 reject（OperationError）
    const pt = await crypto.subtle.decrypt({ name: "AES-GCM", iv, additionalData }, key, ct);
    console.log(new TextDecoder().decode(pt));
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/aes"
        "crypto/cipher"
        "crypto/rand"
        "fmt"
    )

    func main() {
        key := make([]byte, 32)
        rand.Read(key)

        block, _ := aes.NewCipher(key)
        aead, _ := cipher.NewGCM(block)

        nonce := make([]byte, aead.NonceSize())
        rand.Read(nonce)
        aad := []byte("user_id=42")

        ct := aead.Seal(nil, nonce, []byte("Hello Cryptography"), aad)
        pt, err := aead.Open(nil, nonce, ct, aad) // 被篡改时 err != nil
        fmt.Println(string(pt), err)
    }
    ```

!!! warning "常见坑"

    - **Nonce 写死或重复**：最常见、也最致命。
    - **解密失败还继续用数据**：验证不过就整条丢弃。
    - **截短 Tag**：保持 16 字节，不要为了省空间砍到 4 或 8 字节。
    - **一把密钥加密太多数据**：GCM 单条消息上限约 64 GB；海量数据要分段并定期换密钥。

!!! tip "最佳实践"

    - 对称加密 **默认用 AEAD**，不要自己拼"加密 + MAC"。
    - 首选 `AES-256-GCM`（有硬件加速）或 `ChaCha20-Poly1305`（纯软件）。
    - Nonce 用计数器，或用 192 位随机（XChaCha20）；随机 96 位记得及时换密钥。
    - 把上下文（用户 ID、用途、版本）放进 AAD，防止密文被挪到别处使用。
    - 直接用成熟库：libsodium、Tink、`cryptography`、Web Crypto、Go 标准库。

下一步：[ChaCha20](chacha20.md)
