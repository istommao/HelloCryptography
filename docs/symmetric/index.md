---
comments: true
---

# 对称密码学

!!! abstract "一句话"

    **加密和解密用同一把钥匙。** 速度快，适合加密大量数据。今天的主力是 `AES` 和 `ChaCha20`，并且要以 [AEAD](aead.md) 的方式使用。

## 一把钥匙，两头用

就像家门钥匙：锁门和开门是同一把。谁有钥匙，谁就能进屋。

```mermaid
flowchart LR
    P["明文<br/>Hello"] --> E(["加密"])
    K1["🔑 密钥 K"] --> E
    E --> C["密文<br/>8f3a…"]
    C --> D(["解密"])
    K2["🔑 同一把密钥 K"] --> D
    D --> P2["明文<br/>Hello"]
```

<div class="hc-stats">
<div><b>快</b><span>每秒可加密数 GB 数据</span></div>
<div><b>短</b><span>密钥只要 128 / 256 位</span></div>
<div><b>难</b><span>密钥怎么安全交给对方？</span></div>
</div>

## 两大流派：分组密码与流密码

<div class="grid cards" markdown>

-   :material-view-grid:{ .lg .middle } **分组密码（Block cipher）**

    ---

    将明文分成多个等长的块（block），使用确定的算法和对称密钥对每组分别加密解密。

    代表：**AES**、SM4、DES

-   :material-waves:{ .lg .middle } **流密码（Stream cipher）**

    ---

    用密钥生成一条源源不断的"密钥流"，明文与它逐位做异或（XOR），得到密文流。

    代表：**ChaCha20**、Salsa20、ZUC

</div>

分组密码：一块一块地加工。

<div class="hc-blocks">
<span class="p">P1</span><span class="p">P2</span><span class="p">P3</span><span class="op">→</span><span class="k">密钥 K</span><span class="op">→</span><span class="c">C1</span><span class="c">C2</span><span class="c">C3</span>
</div>

流密码：像拉链一样，一位对一位地异或。

<div class="hc-blocks">
<span class="p">明文流</span><span class="op">⊕</span><span class="k">密钥流</span><span class="op">=</span><span class="c">密文流</span>
</div>

| | 分组密码 | 流密码 |
| --- | --- | --- |
| 处理单位 | 固定大小的块（AES 为 16 字节） | 逐字节 / 逐位 |
| 需要填充？ | 视 [分组模式](modes.md) 而定 | 不需要 |
| 典型优势 | 有硬件指令时极快 | 纯软件就很快，实现简单 |
| 最怕什么 | 用错模式（如 ECB） | 密钥流重复使用 |

!!! info "界线没那么清晰"

    分组密码套上 CTR 模式，就变成了流密码。`AES-GCM` 的加密部分其实就是一个流密码。

## 算法地图

| 算法 | 类型 | 年份 | 状态 | 一句话 |
| --- | --- | --- | --- | --- |
| [**AES**](aes.md) | 分组 | 2001 | <span class="hc-tag ok">推荐</span> | 全球标准，CPU 自带加速指令 |
| [**ChaCha20**](chacha20.md) | 流 | 2008 | <span class="hc-tag ok">推荐</span> | 纯软件最快，移动端首选 |
| [SM4](../gm/sm4.md) | 分组 | 2006 | <span class="hc-tag new">合规场景</span> | 中国国家标准，国密合规时使用 |
| Camellia | 分组 | 2000 | <span class="hc-tag new">可用</span> | 日本设计，安全但用得少 |
| [Salsa20](salsa20.md) | 流 | 2005 | <span class="hc-tag new">可用</span> | ChaCha20 的前身，NaCl 中仍在使用 |
| [3DES](des.md) | 分组 | 1990 年代 | <span class="hc-tag warn">遗留</span> | DES 做三遍，慢且分组太小 |
| Blowfish | 分组 | 1993 | <span class="hc-tag warn">遗留</span> | 64 位分组，已不适合新系统 |
| IDEA | 分组 | 1991 | <span class="hc-tag warn">遗留</span> | 早期 PGP 使用，64 位分组 |
| RC5 | 分组 | 1994 | <span class="hc-tag warn">遗留</span> | 参数可变的老设计，基本无人使用 |
| [DES](des.md) | 分组 | 1977 | <span class="hc-tag bad">已破解</span> | 56 位密钥，可被暴力穷举 |
| RC4 | 流 | 1987 | <span class="hc-tag bad">已破解</span> | 密钥流有偏差，TLS 已明令禁用 |

!!! question "为什么 64 位分组的算法都成了「遗留」？"

    分组太小，加密几十 GB 数据后就会出现重复的密文块，从而泄露信息（Sweet32 攻击）。现代分组密码都用 128 位分组。

## 最大的难题：钥匙怎么送过去

对称密码又快又安全，但有一个绕不开的问题：**双方必须事先拥有同一把密钥**。

```mermaid
flowchart LR
    A["Alice<br/>有密钥 K"] -.->|"直接把 K 发过去？"| X{{"窃听者<br/>K 也被看到了"}}
    X -.-> B["Bob<br/>需要密钥 K"]
```

解决办法在后面的章节：

- [非对称密码学](../asymmetric/index.md)：用公钥 / 密钥交换，在公开信道上协商出共享密钥。
- [混合密码学](../hybrid/index.md)：非对称负责"送钥匙"，对称负责"干重活"。HTTPS 就是这么工作的。

## 本章路线

<div class="grid cards" markdown>

-   :material-swap-horizontal:{ .lg .middle } **XOR 与一次性密码本**

    ---

    所有对称密码的地基：异或运算。

    [:octicons-arrow-right-24: 前言](preface.md)

-   :material-history:{ .lg .middle } **DES 与 3DES**

    ---

    第一代标准，以及它是怎么被淘汰的。

    [:octicons-arrow-right-24: DES](des.md)

-   :material-shield-lock:{ .lg .middle } **AES**

    ---

    当今世界使用最广的分组密码。

    [:octicons-arrow-right-24: AES](aes.md)

-   :material-view-module:{ .lg .middle } **分组模式**

    ---

    ECB、CBC、CTR……同一个 AES，用法天差地别。

    [:octicons-arrow-right-24: 分组模式](modes.md)

-   :material-shield-check:{ .lg .middle } **认证加密 AEAD**

    ---

    加密 + 防篡改，现代对称加密的正确打开方式。

    [:octicons-arrow-right-24: AEAD](aead.md)

-   :material-flash:{ .lg .middle } **ChaCha20 家族**

    ---

    ChaCha20、XChaCha20、Salsa20、XSalsa20。

    [:octicons-arrow-right-24: ChaCha20](chacha20.md)

</div>

!!! tip "最佳实践"

    - 新项目只考虑两个算法：`AES-256`（配 GCM）或 `ChaCha20`（配 Poly1305）。
    - 永远通过 [AEAD](aead.md) 接口使用它们，不要只加密不认证。
    - 密钥用 [密码学安全的随机数](../random_numbers/intro.md) 生成，不要用口令直接当密钥。
    - 看到 DES、3DES、RC4、Blowfish：计划迁移，不要再新增使用。
    - 有国密合规要求时，用 [SM4](../gm/sm4.md)，同样要搭配认证模式。

下一步：[前言（XOR 与一次性密码本）](preface.md)
