---
comments: true
---

# ChaCha20

!!! abstract "一句话"

    **ChaCha20 是现代流密码的代表。** <span class="hc-tag ok">推荐</span> 只用加法、移位、异或三种运算，纯软件就很快，而且天然抗时序攻击。实际使用时搭配 Poly1305，即 `ChaCha20-Poly1305`。

## 它从哪来

2008 年，密码学家 Daniel J. Bernstein（DJB）在自己设计的 [Salsa20](salsa20.md) 基础上做了改进，让每一轮的"搅拌"效果更好，取名 ChaCha。

后缀 20 表示 **20 轮**。它的规范发布为 RFC 8439，成为 AES 之外的第二个主流选择。

<div class="grid cards" markdown>

-   :material-cellphone:{ .lg .middle } **TLS 1.3**

    ---

    `TLS_CHACHA20_POLY1305_SHA256`，没有 AES 硬件指令的设备上的首选套件。

-   :material-shield-lock:{ .lg .middle } **WireGuard**

    ---

    整个 VPN 协议只用这一种对称算法。

-   :material-key-variant:{ .lg .middle } **OpenSSH**

    ---

    默认优先的加密算法之一。

</div>

## ARX：只用三种运算

ChaCha20 的全部运算只有三种，合称 **ARX**：

<div class="hc-blocks">
<span class="p">Add<br/>32 位加法</span><span class="op">+</span><span class="k">Rotate<br/>循环移位</span><span class="op">+</span><span class="c">XOR<br/>异或</span>
</div>

- 没有 S 盒，**不查表**：执行时间与密钥无关，天然抗缓存时序攻击。
- 这三种运算任何 CPU 都有：从服务器到几块钱的单片机，都能跑得很快。
- 代码很短，容易写对，也容易审计。

## 状态：4×4 个 32 位字

ChaCha20 的内部状态是 16 个 32 位的字（共 64 字节），初始时这样填：

<div class="hc-blocks">
<span>常量</span><span>常量</span><span>常量</span><span>常量</span>
</div>
<div class="hc-blocks">
<span class="k">密钥</span><span class="k">密钥</span><span class="k">密钥</span><span class="k">密钥</span>
</div>
<div class="hc-blocks">
<span class="k">密钥</span><span class="k">密钥</span><span class="k">密钥</span><span class="k">密钥</span>
</div>
<div class="hc-blocks">
<span class="c">计数器</span><span class="p">Nonce</span><span class="p">Nonce</span><span class="p">Nonce</span>
</div>

| 部分 | 大小 | 说明 |
| --- | --- | --- |
| 常量 | 4 个字 | 固定字符串 `expand 32-byte k` |
| 密钥 | 8 个字 = 256 位 | 保密 |
| 计数器 | 1 个字 = 32 位 | 第几个 64 字节块，从 0 或 1 开始递增 |
| Nonce | 3 个字 = 96 位 | 每条消息一个，不能重复 |

## 搅拌 20 轮

核心操作叫 **四分之一轮**（quarter round），每次拿 4 个字 `a, b, c, d` 互相搅拌：

```text
a += b;  d ^= a;  d <<<= 16
c += d;  b ^= c;  b <<<= 12
a += b;  d ^= a;  d <<<= 8
c += d;  b ^= c;  b <<<= 7
```

<ol class="hc-steps">
<li><b>列轮</b>：对 4 列各做一次四分之一轮。</li>
<li><b>对角轮</b>：对 4 条对角线各做一次四分之一轮。</li>
<li>以上两步算 2 轮，重复 10 次，共 <b>20 轮</b>。</li>
<li>把搅拌结果与初始状态逐字相加，输出 64 字节密钥流。</li>
</ol>

计数器加 1，就能得到下一个 64 字节。于是：

```mermaid
flowchart LR
    K["密钥<br/>256 位"] --> S["4×4 状态"]
    N["Nonce<br/>96 位"] --> S
    CT["计数器<br/>0, 1, 2…"] --> S
    S --> R(["20 轮 ARX 搅拌"])
    R --> KS["密钥流<br/>每块 64 字节"]
    KS --> X(("⊕"))
    P["明文"] --> X
    X --> C["密文"]
```

## ChaCha20 还是 AES？

| | AES-256-GCM | ChaCha20-Poly1305 |
| --- | --- | --- |
| 类型 | 分组密码 + GCM 模式 | 流密码 + Poly1305 |
| 有 AES 硬件指令时 | **更快** | 快 |
| 纯软件环境 | 慢，且易有时序侧信道 | **更快，常数时间** |
| 密钥 / Nonce | 256 位 / 96 位 | 256 位 / 96 位 |
| 单条消息上限 | 约 64 GB | 约 256 GB |
| FIPS 合规 | ✅ | ❌ 不在 FIPS 批准算法之列 |
| 安全性 | 都没有已知的实用攻击 | 都没有已知的实用攻击 |

!!! question "一句话怎么选？"

    服务器、PC 用哪个都行；手机、嵌入式、需要"到处都能跑得一样快"时选 ChaCha20-Poly1305。TLS 会自动协商，你不用操心。

## 代码

单独的 ChaCha20 只加密、不防篡改。实际使用永远是 [AEAD](aead.md) 形式：**ChaCha20-Poly1305**（[Poly1305](../mac/others.md) 负责认证）。

=== "Python"

    ```python
    import os
    from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305

    key = ChaCha20Poly1305.generate_key()       # 32 字节
    aead = ChaCha20Poly1305(key)

    nonce = os.urandom(12)                      # 96 位，同一把密钥下不能重复
    aad = b"header"
    ct = aead.encrypt(nonce, b"Hello Cryptography", aad)

    assert aead.decrypt(nonce, ct, aad) == b"Hello Cryptography"
    ```

=== "JavaScript"

    ```js
    // Node.js
    import { createCipheriv, createDecipheriv, randomBytes } from "node:crypto";

    const key = randomBytes(32);
    const nonce = randomBytes(12);
    const aad = Buffer.from("header");

    const cipher = createCipheriv("chacha20-poly1305", key, nonce, { authTagLength: 16 });
    cipher.setAAD(aad);
    const ct = Buffer.concat([cipher.update("Hello Cryptography"), cipher.final()]);
    const tag = cipher.getAuthTag();

    const decipher = createDecipheriv("chacha20-poly1305", key, nonce, { authTagLength: 16 });
    decipher.setAAD(aad);
    decipher.setAuthTag(tag);
    const pt = Buffer.concat([decipher.update(ct), decipher.final()]); // 被篡改会抛异常
    console.log(pt.toString());
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/rand"
        "fmt"

        "golang.org/x/crypto/chacha20poly1305"
    )

    func main() {
        key := make([]byte, chacha20poly1305.KeySize) // 32 字节
        rand.Read(key)

        aead, _ := chacha20poly1305.New(key)

        nonce := make([]byte, aead.NonceSize()) // 12 字节
        rand.Read(nonce)
        aad := []byte("header")

        ct := aead.Seal(nil, nonce, []byte("Hello Cryptography"), aad)
        pt, err := aead.Open(nil, nonce, ct, aad) // 被篡改时 err != nil
        fmt.Println(string(pt), err)
    }
    ```

!!! warning "常见坑"

    - **Nonce 重复**：和所有流密码一样，同一把密钥 + 同一个 Nonce 会产生同一条密钥流。
    - **只用 ChaCha20 不加 Poly1305**：密文可以被随意翻转比特。
    - **混淆两个版本**：DJB 原版是 64 位 Nonce + 64 位计数器；IETF 版（RFC 8439）是 96 位 Nonce + 32 位计数器。库之间互通时要确认用的是同一版。

!!! tip "最佳实践"

    - 始终使用 `ChaCha20-Poly1305` 这个整体，不要单独调用 ChaCha20。
    - 密钥 32 字节随机生成；Nonce 用计数器最稳妥。
    - 想直接用随机 Nonce 又不想算次数？换成 [XChaCha20-Poly1305](xchacha20.md)。
    - 不要使用减少轮数的 ChaCha8 / ChaCha12，除非协议明确规定。

下一步：[XChaCha20](xchacha20.md)
