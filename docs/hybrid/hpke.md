---
comments: true
---

# HPKE

!!! abstract "一句话"

    **HPKE（Hybrid Public Key Encryption，混合公钥加密）是"拿着对方公钥，加密一段数据"的现代标准答案。** 它把 KEM、KDF、AEAD 三样东西按固定方式组装好，你不用再自己拼。

!!! info "背景"

    过去大家各自发明"ECIES"变体，互不兼容，细节上频频出错。2022 年发布的 RFC 9180 把这件事统一了下来。

## 三件套

HPKE 的一个"套件"由三个部分组成，各选一个算法：

| 部件 | 作用 | 推荐选择 |
| --- | --- | --- |
| **KEM** | 用对方公钥产生共享秘密 | DHKEM(X25519, HKDF-SHA256) |
| **KDF** | 从共享秘密派生密钥 | HKDF-SHA256 |
| **AEAD** | 加密数据 | ChaCha20-Poly1305 或 AES-128-GCM |

!!! question "拿不准选哪个？"

    `X25519 + HKDF-SHA256 + ChaCha20-Poly1305`（或 AES-128-GCM）。这是部署最广的组合。

## 工作流程

```mermaid
sequenceDiagram
    participant S as 发送方
    participant R as 接收方
    Note over R: 长期密钥对，公钥已公开
    Note over S: 1. 生成临时密钥对
    Note over S: 2. 临时私钥 + 接收方公钥 → 共享秘密
    Note over S: 3. KDF（共享秘密，info）→ 密钥与 nonce
    Note over S: 4. AEAD 加密明文
    S->>R: enc（临时公钥）+ 密文
    Note over R: 1. 自己的私钥 + enc → 同一个共享秘密
    Note over R: 2. 同样的 KDF → 同样的密钥
    Note over R: 3. AEAD 解密并验证
```

发出去的东西只有两段：

<div class="hc-blocks">
<span class="k">enc：临时公钥，32 字节</span><span class="c">AEAD 密文</span><span class="c">Tag，16 字节</span>
</div>

- 每次加密都用 **新的临时密钥**，所以同样的明文每次密文都不同。
- `info` 参数把密钥和"用途"绑定：换一个用途，密钥就完全不同。
- 发送方 **不需要** 有自己的长期密钥——只要有对方公钥就能加密。

## 四种模式

| 模式 | 发送方要提供 | 接收方能确认 |
| --- | --- | --- |
| **Base** | 只要对方公钥 | 无（任何人都能发） |
| **PSK** | + 一个预共享密钥 | 发送方知道这个预共享密钥 |
| **Auth** | + 自己的私钥 | 发送方持有某把私钥 |
| **AuthPSK** | 两者都要 | 以上两点 |

绝大多数场景用 **Base** 模式；需要认证发送方时，通常在外面再加一层签名。

## 谁在用

<div class="grid cards" markdown>

-   :material-incognito:{ .lg .middle } **TLS ECH**

    ---

    Encrypted Client Hello：把你访问的域名也加密起来，不让网络路径上的人看到。

-   :material-account-group:{ .lg .middle } **MLS**

    ---

    群聊端到端加密标准，用 HPKE 给群成员分发密钥。[了解更多](../protocols/e2ee.md)

-   :material-eye-off:{ .lg .middle } **Oblivious HTTP**

    ---

    通过中继转发加密请求，让服务器不知道"谁"在访问。

</div>

## 代码

=== "Python"

    ```python
    from cryptography.hazmat.primitives import hpke
    from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey

    suite = hpke.Suite(hpke.KEM.X25519, hpke.KDF.HKDF_SHA256,
                       hpke.AEAD.CHACHA20_POLY1305)

    # 接收方：长期密钥对，公钥可以公开发布
    recipient_private = X25519PrivateKey.generate()
    recipient_public = recipient_private.public_key()

    # 发送方：只需要对方公钥。info 用来绑定用途，双方必须一致
    info = b"demo v1 file encryption"
    ciphertext = suite.encrypt(b"Hello Cryptography", recipient_public, info=info)

    # ciphertext = 封装的临时公钥 enc（32 字节）+ AEAD 密文（含 16 字节 tag）
    assert suite.decrypt(ciphertext, recipient_private, info=info) == b"Hello Cryptography"
    ```

!!! info "库的支持情况"

    上面用的是 Python `cryptography` 较新版本自带的 `hpke` 模块（旧版本没有，需要升级）。其他语言可以找各自的 HPKE 实现，例如 Go 的 `crypto/hpke`（新版本标准库）或 Rust 的 `hpke` crate，使用前确认它实现的是 RFC 9180。

!!! warning "常见坑"

    - **以为 Base 模式能认证发送方**：不能。任何人拿到公钥都能加密，需要认证就加签名或用 Auth 模式。
    - **没有前向保密**：接收方的长期私钥一旦泄露，过去所有发给他的密文都能被解开。需要前向保密请用交互式协议（如 TLS、Signal）。
    - **`info` 留空或到处一样**：把应用名、用途、版本写进去，防止密文被跨场景挪用。
    - **自己重新发明 ECIES**：KDF 输入漏掉临时公钥、nonce 处理不当，都是历史上反复出现的错误。

## 后量子版本

HPKE 的结构是模块化的：把 KEM 换成抗量子的就行。

<div class="hc-blocks">
<span class="x">DHKEM(X25519)</span><span class="op">→</span><span class="c">X25519 + ML-KEM-768 混合 KEM</span>
</div>

相关标准正在推进，新版本的密码库里已经能看到这类混合 KEM 选项。详见 [ML-KEM](../pqc/ml_kem.md)。

!!! tip "最佳实践"

    - "给某个公钥加密一段数据"——直接用 **HPKE**，不要自己拼 ECIES。
    - 套件选 `X25519 + HKDF-SHA256 + ChaCha20-Poly1305 / AES-128-GCM`。
    - `info` 写清用途；有额外上下文放进 AAD。
    - 需要认证发送方：外加 [签名](../signature/index.md)。
    - 只想加密文件给别人？直接用 **age** 这类成品工具。

下一步：[信封加密](envelope.md)
