---
comments: true
---

# SM3

!!! abstract "一句话"

    **SM3 是国密的哈希函数，可以理解为"国密版 SHA-256"。** <span class="hc-tag new">合规场景</span> 输出 256 位，安全强度与 SHA-256 同级，目前没有已知的实用攻击。

## 基本参数

<div class="hc-stats">
<div><b>256</b><span>位输出（32 字节）</span></div>
<div><b>512</b><span>位消息分组</span></div>
<div><b>64</b><span>轮压缩</span></div>
<div><b>≈128</b><span>位抗碰撞强度</span></div>
</div>

SM3 于 2010 年发布，之后成为中国国家标准，并被纳入 ISO/IEC 国际标准。

## 结构：Merkle–Damgård

SM3 和 SHA-256 采用同一种经典结构：把消息切成 512 位的块，用 **压缩函数** 一块一块地"吃"进去。

```mermaid
flowchart LR
    IV["初始值 IV"] --> F1(["压缩函数"])
    B1["消息块 1"] --> F1
    F1 --> F2(["压缩函数"])
    B2["消息块 2"] --> F2
    F2 --> F3(["压缩函数"])
    B3["最后一块 + 填充"] --> F3
    F3 --> H["256 位摘要"]
```

<ol class="hc-steps">
<li><b>填充</b>：在消息末尾补一个 1、若干个 0 和消息长度，凑成 512 位的整数倍。</li>
<li><b>消息扩展</b>：每个 512 位的块扩展成 132 个字，供 64 轮使用。</li>
<li><b>迭代压缩</b>：8 个 32 位的状态字经过 64 轮搅拌，再与上一块的结果异或。</li>
<li>最后的状态就是 256 位摘要。</li>
</ol>

## SM3 与 SHA-256

| | SM3 | SHA-256 |
| --- | --- | --- |
| 输出长度 | 256 位 | 256 位 |
| 分组长度 | 512 位 | 512 位 |
| 轮数 | 64 | 64 |
| 结构 | Merkle–Damgård | Merkle–Damgård |
| 消息扩展 | 更复杂，每轮使用两个消息字 | 每轮使用一个消息字 |
| 长度扩展攻击 | 受影响，需要用 HMAC | 受影响，需要用 HMAC |
| 已知实用攻击 | 无 | 无 |
| 标准 | 中国国家标准、ISO/IEC | FIPS 180-4 |

两者设计思路相近、强度相当，但 **输出完全不同**，不能互相替代校验。

## 它用在哪

<div class="grid cards" markdown>

-   :material-draw-pen:{ .lg .middle } **SM2 签名**

    ---

    [SM2](sm2.md) 签名时用 SM3 计算 Z 值和消息摘要。

-   :material-shield-check:{ .lg .middle } **HMAC-SM3**

    ---

    带密钥的 [消息认证码](../mac/hmac.md)，用于接口签名、完整性校验。

-   :material-lock:{ .lg .middle } **国密 TLS**

    ---

    握手摘要与密钥派生，如套件 `TLS_SM4_GCM_SM3`。

</div>

## 代码

=== "Python"

    ```python
    from cryptography.hazmat.primitives import hashes, hmac

    # SM3 摘要
    digest = hashes.Hash(hashes.SM3())
    digest.update(b"Hello Cryptography")
    print(digest.finalize().hex())      # 64 个十六进制字符 = 256 位

    # HMAC-SM3：带密钥的消息认证码
    h = hmac.HMAC(b"secret-key-32-bytes-long-please!", hashes.SM3())
    h.update(b"Hello Cryptography")
    print(h.finalize().hex())
    ```

=== "命令行"

    ```bash
    # SM3 摘要
    echo -n "Hello Cryptography" | openssl dgst -sm3

    # HMAC-SM3
    echo -n "Hello Cryptography" | openssl dgst -sm3 -hmac "secret-key-32-bytes-long-please!"
    ```

`Hello Cryptography` 的 SM3 值：

```text
0b4ed87c65d5044df0f9623f931d4101a9dc6aaae84023c159f29409825aa9df
```

!!! info "Python 标准库"

    如果系统的 OpenSSL 支持 SM3，也可以直接写 `hashlib.new("sm3", data)`。但这取决于运行环境，`cryptography` 库更稳妥。

!!! warning "常见坑"

    - **用 `SM3(密钥 ‖ 消息)` 做认证**：会受长度扩展攻击，请用 HMAC-SM3。
    - **用 SM3 直接存储口令**：太快了，容易被暴力破解。口令要用专门的 [口令哈希](../kdf/password_hashing.md)。
    - **与 SHA-256 混用**：两端算法不一致时校验必然失败，接口文档里要写明。

!!! tip "最佳实践"

    - 国密合规场景：哈希用 SM3，消息认证用 HMAC-SM3，签名用 SM2 + SM3。
    - 没有合规要求时，SHA-256 与 SM3 都安全，按生态和性能选择即可。
    - 对接时用一个固定的测试向量（比如上面的值）先核对双方实现。

下一步：[SM4](sm4.md)
