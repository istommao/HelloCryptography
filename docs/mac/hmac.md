---
comments: true
---

# HMAC

!!! abstract "一句话"

    HMAC 是 **用哈希函数做 MAC 的标准方法**：把密钥和消息按固定套路哈希两遍。`HMAC-SHA256` 是最通用的消息认证方案，API 签名、JWT、动态口令背后都是它。

## 为什么不能直接 H(key + msg)

最直观的想法：把密钥拼在消息前面，一起哈希。

<div class="hc-blocks">
<span class="k">key</span><span class="p">amount=100</span><span class="op">→</span><span>SHA-256</span><span class="op">→</span><span class="c">tag</span>
</div>

问题在于 SHA-256 这类哈希的输出 **就是它的内部状态**（见 [长度扩展攻击](../hashing/sha.md)）。攻击者拿到 `tag` 后，可以接着往下算：

<div class="hc-blocks">
<span class="k">key</span><span class="p">amount=100</span><span>填充</span><span class="x">&amp;to=mallory</span><span class="op">→</span><span class="x">合法的新 tag，全程不需要 key</span>
</div>

!!! example "真实案例"

    2009 年，研究者就用这个办法伪造了 Flickr 的 API 签名——它当时用的正是 `MD5(secret + 参数)`。

## HMAC 的结构

HMAC 的解法是 **哈希两层**：内层的结果不直接暴露，而是再包一层带密钥的哈希。

```mermaid
flowchart LR
    K["密钥 K"] --> X1["K ⊕ ipad"]
    K --> X2["K ⊕ opad"]
    X1 --> H1(["内层哈希"])
    M["消息"] --> H1
    H1 --> H2(["外层哈希"])
    X2 --> H2
    H2 --> T["HMAC 标签"]
```

$$
\text{HMAC}(K, m) = H\big((K \oplus opad) \,\Vert\, H((K \oplus ipad) \,\Vert\, m)\big)
$$

- `ipad`、`opad` 是两个固定常数（`0x36`、`0x5c` 重复），让内外两层用上"不同的密钥"。
- 攻击者看到的是外层输出，无法从它继续扩展内层。

HMAC 发表于 1996 年，规范见 RFC 2104，至今没有实质性攻击。

## 代码

=== "Python"

    ```python
    import hashlib
    import hmac
    import secrets

    key = secrets.token_bytes(32)
    msg = b"amount=100&to=bob"

    tag = hmac.new(key, msg, hashlib.sha256).digest()      # 发送方：计算标签

    expected = hmac.new(key, msg, hashlib.sha256).digest() # 接收方：重新计算
    ok = hmac.compare_digest(tag, expected)                # 常数时间比较，别用 ==
    print(tag.hex(), ok)
    ```

=== "JavaScript"

    ```js
    import { createHmac, randomBytes, timingSafeEqual } from "node:crypto";

    const key = randomBytes(32);
    const msg = "amount=100&to=bob";

    const tag = createHmac("sha256", key).update(msg).digest();      // 发送方

    const expected = createHmac("sha256", key).update(msg).digest(); // 接收方
    const ok = tag.length === expected.length && timingSafeEqual(tag, expected);
    console.log(tag.toString("hex"), ok);
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/hmac"
        "crypto/rand"
        "crypto/sha256"
        "fmt"
    )

    func main() {
        key := make([]byte, 32)
        rand.Read(key)
        msg := []byte("amount=100&to=bob")

        mac := hmac.New(sha256.New, key) // 发送方
        mac.Write(msg)
        tag := mac.Sum(nil)

        mac2 := hmac.New(sha256.New, key) // 接收方
        mac2.Write(msg)
        ok := hmac.Equal(tag, mac2.Sum(nil)) // 常数时间比较

        fmt.Printf("%x %v\n", tag, ok)
    }
    ```

## 谁在用

<div class="grid cards" markdown>

-   :material-api:{ .lg .middle } **API 与 Webhook 签名**

    ---

    云厂商的请求签名、支付和代码托管平台的 Webhook 回调，都是对请求内容算 HMAC-SHA256。

-   :material-card-account-details:{ .lg .middle } **JWT 的 HS256**

    ---

    `HS256` 就是 HMAC-SHA256，见 [JWT 与 JOSE](../protocols/jwt.md)。

-   :material-cellphone-key:{ .lg .middle } **TOTP 动态口令**

    ---

    验证器 App 里每 30 秒变一次的 6 位数字：对当前时间算 HMAC，再截取几位。

-   :material-key-chain:{ .lg .middle } **密钥派生的底座**

    ---

    [HKDF](../hybrid/hkdf.md)、PBKDF2 内部都是反复调用 HMAC。

</div>

## 密钥与参数

| 项目 | 建议 |
| --- | --- |
| 哈希函数 | SHA-256（默认）；SHA-512 也可以 |
| 密钥 | **至少 32 字节**，用 [CSPRNG](../random_numbers/pseudo_random.md) 生成 |
| 标签长度 | 完整输出；确需截短也不要低于 16 字节 |
| 比较方式 | 常数时间比较 |

!!! warning "常见坑"

    - **拿口令当密钥**：口令熵太低，先过 [口令哈希 / KDF](../kdf/index.md) 再用。
    - **签名范围不全**：只签了请求体，没签时间戳、路径、方法，攻击者就能挪用或重放。
    - **字段拼接有歧义**：`"ab" + "c"` 和 `"a" + "bc"` 拼出来一样。字段之间要有明确分隔或长度前缀。
    - **用 `==` 比较标签**：会泄露时间信息。

!!! question "HMAC-MD5、HMAC-SHA1 还安全吗？"

    HMAC 不依赖底层哈希的抗碰撞性，所以它们目前没有实际可行的攻击。但新系统没有理由再选它们，直接用 HMAC-SHA256。

!!! tip "最佳实践"

    - 默认选 `HMAC-SHA256`，密钥 32 字节随机。
    - 把时间戳 / 序号一并签进去，并在服务端校验有效期，防重放。
    - 验证用常数时间比较；验证失败只返回"失败"，不透露原因。
    - 一把密钥只用于一个用途；需要多把就用 [HKDF](../hybrid/hkdf.md) 派生。

下一步：[Poly1305 / CMAC / KMAC](others.md)
