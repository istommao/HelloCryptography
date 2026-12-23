---
comments: true
---

# Salsa20

!!! abstract "一句话"

    **Salsa20 是 ChaCha20 的前身。** <span class="hc-tag new">可用</span> 同样安全、同样是 ARX 设计，至今活跃在 NaCl / libsodium 和 scrypt 里。新项目一般直接选 [ChaCha20](chacha20.md)。

## 它从哪来

Salsa20 是一种流加密算法，由 Daniel J. Bernstein（DJB）于 2005 年设计，并提交给欧洲的流密码评选项目 **eSTREAM**。

<ul class="hc-timeline">
<li><b>2004</b> 欧洲启动 eSTREAM 项目，征集新一代流密码，以取代 RC4 等老算法</li>
<li><b>2005</b> DJB 提交 Salsa20</li>
<li class="new"><b>2008</b> eSTREAM 公布最终组合，Salsa20 入选"软件实现"组</li>
<li><b>2008</b> DJB 发布改进版 ChaCha，以及长 Nonce 版本 XSalsa20</li>
</ul>

## 工作方式

和 ChaCha20 一样：把密钥、Nonce、计数器填进一个 4×4 的状态，搅拌 20 轮，输出 64 字节密钥流，再与明文异或。

```mermaid
flowchart LR
    K["密钥<br/>256 位"] --> S["4×4 状态"]
    N["Nonce<br/>64 位"] --> S
    CT["计数器<br/>64 位"] --> S
    S --> R(["20 轮 ARX 搅拌"])
    R --> KS["密钥流"]
    KS --> X(("⊕"))
    P["明文"] --> X
    X --> C["密文"]
```

Salsa20 的初始状态里，4 个常量摆在 **对角线** 上：

<div class="hc-blocks">
<span>常量</span><span class="k">密钥</span><span class="k">密钥</span><span class="k">密钥</span>
</div>
<div class="hc-blocks">
<span class="k">密钥</span><span>常量</span><span class="p">Nonce</span><span class="p">Nonce</span>
</div>
<div class="hc-blocks">
<span class="c">计数器</span><span class="c">计数器</span><span>常量</span><span class="k">密钥</span>
</div>
<div class="hc-blocks">
<span class="k">密钥</span><span class="k">密钥</span><span class="k">密钥</span><span>常量</span>
</div>

## Salsa20 与 ChaCha20

ChaCha20 是同一位作者对 Salsa20 的"小改款"：安全思路不变，搅拌得更充分。

| | Salsa20 | ChaCha20 |
| --- | --- | --- |
| 发布 | 2005 | 2008 |
| 常量位置 | 对角线 | 第一行 |
| 一轮的结构 | 列轮 + 行轮 | 列轮 + 对角轮 |
| 四分之一轮 | 每个字更新 1 次 | 每个字更新 **2 次**，扩散更快 |
| Nonce / 计数器 | 64 位 / 64 位 | 96 位 / 32 位（IETF 版） |
| 标准化 | eSTREAM 推荐组合 | RFC 8439 |
| 主要使用者 | NaCl、libsodium、scrypt | TLS 1.3、WireGuard、SSH |

## 轮数变体

名字后面的数字就是轮数：

| 变体 | 轮数 | 说明 |
| --- | :---: | --- |
| **Salsa20/20** | 20 | 默认版本，通常直接叫 Salsa20 |
| Salsa20/12 | 12 | eSTREAM 最终入选的版本，更快 |
| Salsa20/8 | 8 | 最快，安全余量最小 |

目前公开的最好攻击只能攻破 8 轮左右的缩减版本，20 轮的 Salsa20 有充足的安全余量。

## 它今天在哪里

<div class="grid cards" markdown>

-   :material-cube-outline:{ .lg .middle } **NaCl / libsodium**

    ---

    `secretbox` = [XSalsa20](xsalsa20.md) + Poly1305，`box` 在此基础上再加 X25519 密钥交换。

-   :material-key:{ .lg .middle } **scrypt**

    ---

    [口令哈希](../kdf/password_hashing.md) 算法 scrypt 的内部，用 Salsa20/8 作为搅拌函数。

</div>

## 代码

下面是"裸"的 Salsa20：**只加密、不认证**，仅用于理解流密码的工作方式。

=== "Python"

    ```bash title="安装 PyCryptodome"
    pip install pycryptodome
    ```

    ```python
    from Crypto.Cipher import Salsa20
    from Crypto.Random import get_random_bytes

    key = get_random_bytes(32)
    cipher = Salsa20.new(key=key)             # 自动生成 8 字节随机 nonce
    ciphertext = cipher.encrypt(b"Hello Cryptography")

    # 解密：同样的 key + nonce，再生成一遍密钥流
    plain = Salsa20.new(key=key, nonce=cipher.nonce).decrypt(ciphertext)
    print(plain)
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/rand"
        "fmt"

        "golang.org/x/crypto/salsa20"
    )

    func main() {
        var key [32]byte
        rand.Read(key[:])
        nonce := make([]byte, 8) // 8 字节 = Salsa20，24 字节 = XSalsa20
        rand.Read(nonce)

        msg := []byte("Hello Cryptography")
        ct := make([]byte, len(msg))
        salsa20.XORKeyStream(ct, msg, nonce, &key) // 加密

        pt := make([]byte, len(ct))
        salsa20.XORKeyStream(pt, ct, nonce, &key) // 再异或一次 = 解密
        fmt.Println(string(pt))
    }
    ```

!!! warning "常见坑"

    - **64 位 Nonce 太短，不适合随机生成**：要么用计数器，要么换 [XSalsa20](xsalsa20.md)。
    - **裸用 Salsa20**：没有认证，密文可被篡改。实际请用 `secretbox`（XSalsa20-Poly1305）。

!!! tip "最佳实践"

    - 新项目：优先 `ChaCha20-Poly1305` 或 `XChaCha20-Poly1305`，标准更完善、支持更广。
    - 已经在用 NaCl / libsodium 的 `secretbox`：继续用，没有任何安全问题。
    - 不要自行选择 Salsa20/8、Salsa20/12 这类减轮版本。
    - 无论哪个版本，Nonce 都不能在同一把密钥下重复。

下一步：[XSalsa20](xsalsa20.md)
