---
comments: true
---

# SM4

!!! abstract "一句话"

    **SM4 是国密的分组密码，可以理解为"国密版 AES-128"。** <span class="hc-tag new">合规场景</span> 128 位分组、128 位密钥、32 轮。和 AES 一样，必须搭配模式使用，首选 `SM4-GCM`。

## 基本参数

<div class="hc-stats">
<div><b>128</b><span>位分组</span></div>
<div><b>128</b><span>位密钥</span></div>
<div><b>32</b><span>轮迭代</span></div>
</div>

SM4 原名 **SMS4**，最初是为中国的无线局域网标准 WAPI 设计的，2006 年公开算法细节。之后它成为国家标准，并被纳入 ISO/IEC 国际标准。

## 结构：非平衡 Feistel

SM4 把 128 位的分组看成 4 个 32 位的字。每一轮用其中 3 个字和轮密钥，算出一个 **新的字**：

```mermaid
flowchart LR
    X1["X1"] --> XOR1(("⊕"))
    X2["X2"] --> XOR1
    X3["X3"] --> XOR1
    RK["轮密钥 rk"] --> XOR1
    XOR1 --> T["T 变换<br/>S 盒替换 + 线性扩散"]
    T --> XOR2(("⊕"))
    X0["X0"] --> XOR2
    XOR2 --> X4["新的字 X4"]
```

然后窗口向右滑动一格，丢掉最老的字，进入下一轮：

<div class="hc-blocks">
<span class="x">X0</span><span class="p">X1</span><span class="p">X2</span><span class="p">X3</span><span class="op">→</span><span class="p">X1</span><span class="p">X2</span><span class="p">X3</span><span class="c">X4</span>
</div>

<ol class="hc-steps">
<li>重复 32 轮，依次算出 X4、X5……X35。</li>
<li>取最后 4 个字，<b>反序</b>输出，就是密文。</li>
<li>解密用完全相同的流程，只是把 32 个轮密钥<b>倒过来</b>用。</li>
</ol>

!!! info "为什么叫「非平衡」Feistel"

    [DES](../symmetric/des.md) 的 Feistel 是左右对半分，每轮加工一半。SM4 是 4 份里每轮只更新 1 份，所以需要更多轮数（32 轮）才能充分混合。

    好处和 DES 一样：加密、解密共用一套电路，硬件实现很省。

## SM4 与 AES-128

| | SM4 | AES-128 |
| --- | --- | --- |
| 分组 / 密钥 | 128 位 / 128 位 | 128 位 / 128 位 |
| 更长的密钥 | 没有 | 有 AES-192、AES-256 |
| 轮数 | 32 | 10 |
| 结构 | 非平衡 Feistel | 代换-置换网络（SPN） |
| 解密 | 同一流程，轮密钥倒序 | 需要各步骤的逆运算 |
| 硬件加速 | 部分较新的处理器提供专用指令 | AES-NI 等指令早已普及 |
| 已知实用攻击 | 无 | 无 |
| 标准 | 中国国家标准、ISO/IEC | FIPS 197 |

在没有专用指令的普通 CPU 上，SM4 通常比有硬件加速的 AES 慢不少，高吞吐场景要提前做性能评估。

## 同样需要"模式"

SM4 只是一块 16 字节进、16 字节出的积木。[分组模式](../symmetric/modes.md) 一章的所有结论对它同样成立：

| 用法 | 状态 | 说明 |
| --- | --- | --- |
| **SM4-GCM** | <span class="hc-tag ok">首选</span> | [认证加密](../symmetric/aead.md)，TLS 1.3 国密套件 `TLS_SM4_GCM_SM3` 即用它 |
| SM4-CCM | <span class="hc-tag new">可用</span> | 另一种认证加密，适合资源受限设备 |
| SM4-CBC + HMAC-SM3 | <span class="hc-tag warn">遗留</span> | 老协议常见；必须"先加密、后 MAC" |
| SM4-CTR / SM4-CBC（无认证） | <span class="hc-tag warn">不推荐</span> | 只保密，不防篡改 |
| SM4-ECB | <span class="hc-tag bad">禁用</span> | 会泄露明文的重复规律 |

## 代码

=== "Python"

    ```python
    import os
    from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

    key = os.urandom(16)                 # SM4 密钥固定 128 位
    nonce = os.urandom(12)               # 每次加密都重新生成
    aad = b"header"

    enc = Cipher(algorithms.SM4(key), modes.GCM(nonce)).encryptor()
    enc.authenticate_additional_data(aad)
    ct = enc.update(b"Hello Cryptography") + enc.finalize()
    tag = enc.tag                        # 16 字节认证标签

    dec = Cipher(algorithms.SM4(key), modes.GCM(nonce, tag)).decryptor()
    dec.authenticate_additional_data(aad)
    assert dec.update(ct) + dec.finalize() == b"Hello Cryptography"
    # 密文、aad 或 tag 被改动 -> finalize() 抛出 InvalidTag
    ```

存储或传输时，同样打包成 `nonce(12) ‖ 密文 ‖ tag(16)`。

!!! warning "常见坑"

    - **密钥长度**：SM4 只有 128 位密钥，传 32 字节会报错。不要把 AES-256 的密钥直接拿来用。
    - **Nonce 重复**：SM4-GCM 和 AES-GCM 一样，同一把密钥下 Nonce 重复就会出大事。
    - **默认模式**：有些库和老代码默认用 ECB 或 CBC，一定要显式指定模式。
    - **库的支持程度**：是否支持 SM4-GCM 取决于底层 OpenSSL 的版本，部署前在目标环境实测。

!!! tip "最佳实践"

    - 国密合规场景：数据加密用 `SM4-GCM`，密钥协商和签名用 [SM2](sm2.md)，哈希用 [SM3](sm3.md)。
    - Nonce、密钥管理、密钥轮换的规则与 AES-GCM 完全一致。
    - 不要自己实现 SM4（尤其是 S 盒查表，容易有时序侧信道），用成熟库或通过认证的密码模块。
    - 没有合规要求时，AES-256-GCM 或 ChaCha20-Poly1305 通常性能更好、生态更广。

下一步：[SM9 与 ZUC](sm9_zuc.md)
