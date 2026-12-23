---
comments: true
---

# XChaCha20

!!! abstract "一句话"

    **XChaCha20 = Nonce 加长到 192 位的 ChaCha20。** <span class="hc-tag ok">推荐</span> Nonce 可以放心地随机生成，不用维护计数器，也不用担心撞车。常用形式是 `XChaCha20-Poly1305`。

## 96 位 Nonce 的烦恼

[ChaCha20](chacha20.md) 的 Nonce 是 96 位。用计数器当然没问题，但很多场景并不方便保存计数器：

- 多台服务器共用一把密钥，各自加密。
- 进程重启后，计数器记到哪了？
- 离线设备、备份恢复之后状态回退。

最省事的办法是 **每次随机生成 Nonce**。可 96 位的随机数，加密的消息足够多之后，就有不可忽视的概率撞上（生日悖论）。

<div class="hc-stats">
<div><b>96 位</b><span>随机 Nonce：约 2<sup>32</sup> 条消息后应换密钥</span></div>
<div><b>192 位</b><span>随机 Nonce：约 2<sup>80</sup> 条消息都安全</span></div>
</div>

$2^{32}$ 大约是 43 亿，对繁忙的服务来说并不遥远；$2^{80}$ 则是一个现实中永远用不完的数字。

## 它是怎么加长的

XChaCha20 没有改动 ChaCha20 本身，而是在前面加了一步"派生子密钥"：

<div class="hc-blocks">
<span class="k">Nonce 前 16 字节<br/>用于派生子密钥</span><span class="p">Nonce 后 8 字节<br/>交给 ChaCha20</span>
</div>

```mermaid
flowchart LR
    K["密钥<br/>32 字节"] --> H(["HChaCha20"])
    N1["Nonce 前 16 字节"] --> H
    H --> SK["子密钥<br/>32 字节"]
    SK --> C(["ChaCha20-Poly1305"])
    N2["Nonce 后 8 字节<br/>前面补 4 个零字节"] --> C
    P["明文 + AAD"] --> C
    C --> O["密文 + Tag"]
```

<ol class="hc-steps">
<li><b>HChaCha20</b>：把密钥和 Nonce 的前 16 字节放进 ChaCha20 的状态里搅拌 20 轮，取出 32 字节作为<b>子密钥</b>。</li>
<li>用子密钥和 Nonce 的后 8 字节，跑标准的 ChaCha20-Poly1305。</li>
</ol>

可以这样理解：**每条消息都先换了一把专属的子密钥**。即使后 8 字节碰巧相同，子密钥不同，密钥流也不同。

## 对比

| | ChaCha20-Poly1305 | XChaCha20-Poly1305 |
| --- | --- | --- |
| Nonce 长度 | 12 字节（96 位） | **24 字节（192 位）** |
| 随机 Nonce | 需要限制消息数量 | 放心用 |
| 额外开销 | 无 | 多一次 HChaCha20，几乎可忽略 |
| 密文膨胀 | 12 + 16 = 28 字节 | 24 + 16 = 40 字节 |
| 标准化 | RFC 8439 | 只有一份已过期的 IRTF 草案，靠 libsodium 等实现成为事实标准 |
| 典型使用者 | TLS 1.3、WireGuard、SSH | libsodium、PASETO |

!!! info "事实标准"

    XChaCha20-Poly1305 虽然还没有正式的 RFC，但已被 libsodium、Go `x/crypto`、Rust 生态等主流库实现，也是 libsodium 文档推荐的通用 AEAD。

    如果你的系统必须符合 FIPS 等合规要求，或者要与 TLS 对接，请用 `AES-256-GCM`。

## 代码

=== "Python"

    ```bash title="安装 PyNaCl（libsodium 的 Python 绑定）"
    pip install pynacl
    ```

    ```python
    import nacl.utils
    from nacl.bindings import (
        crypto_aead_xchacha20poly1305_ietf_encrypt as encrypt,
        crypto_aead_xchacha20poly1305_ietf_decrypt as decrypt,
        crypto_aead_xchacha20poly1305_ietf_KEYBYTES as KEYBYTES,
        crypto_aead_xchacha20poly1305_ietf_NPUBBYTES as NONCEBYTES,
    )

    key = nacl.utils.random(KEYBYTES)          # 32 字节
    nonce = nacl.utils.random(NONCEBYTES)      # 24 字节，直接随机即可
    aad = b"header"

    ct = encrypt(b"Hello Cryptography", aad, nonce, key)
    assert decrypt(ct, aad, nonce, key) == b"Hello Cryptography"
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
        key := make([]byte, chacha20poly1305.KeySize)
        rand.Read(key)

        aead, _ := chacha20poly1305.NewX(key) // NewX = XChaCha20-Poly1305

        nonce := make([]byte, aead.NonceSize()) // 24 字节，直接随机
        rand.Read(nonce)

        // 把 nonce 拼在密文前面，一起存储 / 传输
        blob := aead.Seal(nonce, nonce, []byte("Hello Cryptography"), nil)

        pt, err := aead.Open(nil, blob[:aead.NonceSize()], blob[aead.NonceSize():], nil)
        fmt.Println(string(pt), err)
    }
    ```

!!! warning "常见坑"

    - **"随机"必须是密码学安全的随机**：用 `os.urandom`、`crypto/rand`、`nacl.utils.random`，不要用普通的 `random`。
    - **Nonce 长度别搞错**：XChaCha20 是 24 字节，传 12 字节的库调用的是普通 ChaCha20。
    - **别忘了带上 Nonce**：它不保密，和密文拼在一起保存即可。

!!! tip "最佳实践"

    - 没有合规限制、又想"无脑安全"时，选 `XChaCha20-Poly1305` + 随机 24 字节 Nonce。
    - 输出格式固定为 `nonce(24) ‖ 密文 ‖ tag(16)`。
    - 多台机器、多个进程共用密钥的场景特别适合它：无需协调计数器。
    - 优先使用 libsodium 系的高层接口：`secretstream` 会替你管理 Nonce；`secretbox` 在 C / Go 里仍要自己传入随机 24 字节 Nonce（PyNaCl 等封装会自动生成）。

下一步：[Salsa20](salsa20.md)
