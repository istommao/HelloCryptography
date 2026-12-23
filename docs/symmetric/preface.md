---
comments: true
---

# 前言：XOR 与一次性密码本

!!! abstract "一句话"

    **异或（XOR）是对称密码的地基。** 用"和明文一样长、只用一次的真随机密钥"做异或，就是理论上无法破解的一次性密码本；现代流密码则是它的实用版。

## XOR 异或

规则只有一条：**相同得 0，不同得 1。**

| A | B | A ⊕ B | 翻卡片理解 |
| :---: | :---: | :---: | --- |
| 0 | 0 | **0** | 卡片正面，不翻，还是正面 |
| 0 | 1 | **1** | 卡片正面，翻一次，变成反面 |
| 1 | 0 | **1** | 卡片反面，不翻，还是反面 |
| 1 | 1 | **0** | 卡片反面，翻一次，变回正面 |

!!! example "把 XOR 想象成翻卡片"

    假设 `0 表示正面`，`1 表示反面`。

    第二个数是"指令"：`1` 表示翻转，`0` 表示不动。

## 比特序列的 XOR

多个比特时，一位对一位，各算各的。还是翻卡片：指令是 1 的位置就翻。

![比特序列的 XOR](symmetric.assets/xor1.png){ .center }

## XOR 的三个好性质

<div class="grid cards" markdown>

-   :material-sync:{ .lg .middle } **自反**

    ---

    同一个数异或两次，等于没动：

    `A ⊕ K ⊕ K = A`

-   :material-swap-horizontal:{ .lg .middle } **可交换**

    ---

    顺序无所谓：

    `A ⊕ B = B ⊕ A`

-   :material-dice-multiple:{ .lg .middle } **随机性会"传染"**

    ---

    任何数据和 **真随机数** 异或，结果看起来也是真随机的。

</div>

第一条让"解密"成为可能，第三条让"保密"成为可能。

## 最简单的对称加密

加密：明文 ⊕ 密钥 = 密文。

<div class="hc-blocks">
<span class="p">明文 0110</span><span class="op">⊕</span><span class="k">密钥 1010</span><span class="op">=</span><span class="c">密文 1100</span>
</div>

解密：密文再 ⊕ 一次同样的密钥，又变回明文。

<div class="hc-blocks">
<span class="c">密文 1100</span><span class="op">⊕</span><span class="k">密钥 1010</span><span class="op">=</span><span class="p">明文 0110</span>
</div>

![最简易的对称加密与解密模型](symmetric.assets/symmetric.xor.model.png){ .center }

用翻卡片来理解：明文按"翻转规则"（密钥）翻一遍得到密文；密文按 **相同的规则** 再翻一遍，卡片就回到了原来的状态。

=== "Python"

    ```python
    import secrets

    def xor(data: bytes, key: bytes) -> bytes:
        return bytes(d ^ k for d, k in zip(data, key, strict=True))

    plaintext = "Hello 密码学".encode()
    key = secrets.token_bytes(len(plaintext))   # 与明文等长的随机密钥（来自 CSPRNG）

    ciphertext = xor(plaintext, key)            # 加密
    recovered = xor(ciphertext, key)            # 再异或一次 = 解密

    print(ciphertext.hex())
    print(recovered.decode())                   # Hello 密码学
    ```

## 一次性密码本（OTP）

上面这段代码的结构，就是大名鼎鼎的 **一次性密码本**（One-Time Pad）。严格的一次性密码本还要求密钥是真随机数。

1949 年，香农（Claude Shannon）证明了它具有 **完美保密性**：攻击者哪怕有无限算力，也无法从密文中得到任何关于明文的信息。

但前提是同时满足三个条件：

<ol class="hc-steps">
<li><b>真随机</b>：密钥的每一位都必须是真正随机的。</li>
<li><b>等长</b>：密钥至少和明文一样长。</li>
<li><b>只用一次</b>：用过的密钥立刻销毁，绝不重复使用。</li>
</ol>

!!! question "既然无法破解，为什么大家不用？"

    加密 1 GB 的文件，需要先安全地送过去 1 GB 的密钥。那为什么不直接把文件安全地送过去呢？

    OTP 只在极少数场景使用，比如冷战时期的外交"红色热线"。

## "两次本"的灾难

如果同一段密钥用了两次，会发生什么？

<div class="hc-blocks">
<span class="c">C1</span><span class="op">⊕</span><span class="c">C2</span><span class="op">=</span><span class="p">P1</span><span class="op">⊕</span><span class="k">K</span><span class="op">⊕</span><span class="p">P2</span><span class="op">⊕</span><span class="k">K</span><span class="op">=</span><span class="x">P1 ⊕ P2</span>
</div>

密钥被自己抵消了！攻击者拿到两段明文的异或，再结合语言规律，就能把两段明文都还原出来。

!!! info "真实案例：Venona 计划"

    二战期间，苏联的密码本印制部门为了赶工，把一些密码本页重复印了多份。美国情报机构抓住这些"两次本"，在随后的几十年里破译了数千份苏联情报电文。

## 从 OTP 到流密码

流密码的思路：**用一把短密钥，"伸展"出一条很长的、看起来随机的密钥流**，再拿它当一次性密码本用。

```mermaid
flowchart LR
    K["短密钥<br/>32 字节"] --> G(["密钥流生成器<br/>如 ChaCha20"])
    N["Nonce<br/>每条消息不同"] --> G
    G --> S["密钥流<br/>想要多长有多长"]
    S --> X(("⊕"))
    P["明文"] --> X
    X --> C["密文"]
```

| | 一次性密码本 | 流密码 |
| --- | --- | --- |
| 密钥长度 | 和明文一样长 | 固定 32 字节 |
| 安全性 | 完美保密（信息论安全） | 计算上安全（算力有限的攻击者破不了） |
| "只用一次" | 密钥只用一次 | **密钥 + Nonce 的组合** 只用一次 |

"两次本"的教训在流密码里依然成立：这就是 [Nonce 绝不能重复](aead.md) 的原因。

!!! tip "最佳实践"

    - XOR 本身不是加密算法，安全性完全取决于密钥流的质量。
    - 不要用"固定字符串循环异或"来"加密"，几分钟就能被破解。
    - 不要自己实现一次性密码本，现实中做不到它要求的三个条件。
    - 需要流密码时直接用 [ChaCha20-Poly1305](chacha20.md)，并保证 Nonce 不重复。
    - 密钥和 Nonce 一律来自 [密码学安全的随机数生成器](../random_numbers/intro.md)。

下一步：[DES 与 3DES](des.md)
