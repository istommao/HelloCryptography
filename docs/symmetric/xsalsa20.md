---
comments: true
---

# XSalsa20

!!! abstract "一句话"

    **XSalsa20 = Nonce 加长到 192 位的 Salsa20。** <span class="hc-tag new">可用</span> 它是 NaCl / libsodium 里 `secretbox` 的核心：`XSalsa20-Poly1305`，一个"随机 Nonce 也安全"的认证加密。

## 为什么要加长 Nonce

XSalsa20 是基于 [Salsa20](salsa20.md) 的流密码算法，但是拥有更长的 Nonce：Salsa20 的 Nonce 为 64 位，而 XSalsa20 使用 192 位。

<div class="hc-stats">
<div><b>64 位</b><span>Salsa20：随机生成很快会撞，只能用计数器</span></div>
<div><b>192 位</b><span>XSalsa20：随机生成，放心使用</span></div>
</div>

有了 192 位的 Nonce，使用者不必再维护计数器：每条消息随机取 24 字节即可。

## 它是怎么做到的

思路和 [XChaCha20](xchacha20.md) 完全一样（准确地说，是 XChaCha20 学的它）：

```mermaid
flowchart LR
    K["密钥<br/>32 字节"] --> H(["HSalsa20"])
    N1["Nonce 前 16 字节"] --> H
    H --> SK["子密钥<br/>32 字节"]
    SK --> C(["Salsa20"])
    N2["Nonce 后 8 字节"] --> C
    C --> KS["密钥流"]
```

<ol class="hc-steps">
<li><b>HSalsa20</b>：用密钥和 Nonce 的前 16 字节，派生出一把 32 字节的<b>子密钥</b>。</li>
<li>用子密钥和 Nonce 的后 8 字节，跑标准的 Salsa20，得到密钥流。</li>
</ol>

DJB 在论文中证明：只要 Salsa20 是安全的，这样扩展出来的 XSalsa20 也是安全的。

## secretbox：最容易用对的加密接口

NaCl（读作 "salt"）是 DJB 等人设计的密码库，理念是 **"不给使用者犯错的机会"**。它的对称加密接口 `secretbox` 就是：

<div class="hc-blocks">
<span class="p">XSalsa20<br/>加密</span><span class="op">+</span><span class="c">Poly1305<br/>认证</span><span class="op">=</span><span class="k">secretbox</span>
</div>

输出格式：

<div class="hc-blocks">
<span class="k">Nonce<br/>24 字节</span><span class="x">Tag<br/>16 字节</span><span class="c">密文<br/>与明文等长</span>
</div>

## 代码

=== "Python"

    ```bash title="安装 PyNaCl"
    pip install pynacl
    ```

    ```python
    import nacl.secret
    import nacl.utils

    key = nacl.utils.random(nacl.secret.SecretBox.KEY_SIZE)   # 32 字节
    box = nacl.secret.SecretBox(key)

    # 不传 nonce：自动生成 24 字节随机 nonce，并拼在密文前面
    encrypted = box.encrypt(b"Hello Cryptography")

    assert box.decrypt(encrypted) == b"Hello Cryptography"
    print(len(encrypted.nonce))    # 24
    # 密文被改动 -> 抛出 nacl.exceptions.CryptoError
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/rand"
        "fmt"

        "golang.org/x/crypto/nacl/secretbox"
    )

    func main() {
        var key [32]byte
        rand.Read(key[:])

        var nonce [24]byte // 24 字节，直接随机
        rand.Read(nonce[:])

        // 把 nonce 拼在密文前面
        box := secretbox.Seal(nonce[:], []byte("Hello Cryptography"), &nonce, &key)

        var n [24]byte
        copy(n[:], box[:24])
        pt, ok := secretbox.Open(nil, box[24:], &n, &key) // 被篡改时 ok == false
        fmt.Println(string(pt), ok)
    }
    ```

## XSalsa20-Poly1305 还是 XChaCha20-Poly1305？

| | XSalsa20-Poly1305 | XChaCha20-Poly1305 |
| --- | --- | --- |
| 接口 | `secretbox` | `aead_xchacha20poly1305` |
| Nonce | 192 位 | 192 位 |
| 关联数据 AAD | ❌ 不支持 | ✅ 支持 |
| 底层 | Salsa20 | ChaCha20（扩散略快） |
| 安全性 | 无已知实用攻击 | 无已知实用攻击 |
| 适合 | 已有 NaCl 生态、只需加密一段数据 | 新项目，需要绑定上下文（AAD） |

!!! question "该选哪个？"

    两个都安全。已经在用 `secretbox` 就继续用；新项目、或者需要 AAD，选 [XChaCha20-Poly1305](xchacha20.md)。

!!! tip "最佳实践"

    - 直接用 `secretbox` 这样的高层接口，不要单独调用 XSalsa20 流密码。
    - Nonce 每次随机生成 24 字节，或者交给库自动生成。
    - `secretbox` 不支持 AAD：需要把用户 ID、版本号等上下文一并认证时，改用 XChaCha20-Poly1305。
    - 密钥必须是 32 字节的随机数；来自口令时先经过 [口令哈希](../kdf/password_hashing.md)。

下一步：[密钥派生与口令](../kdf/index.md)
