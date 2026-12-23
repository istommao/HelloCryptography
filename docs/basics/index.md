---
comments: true
---

# 基础知识

!!! abstract "一句话"

    读懂后面的章节只需要三样东西：**会看字节和编码、懂一点"钟表算术"、知道密码学把安全押在哪些难题上。** 这一章用三页讲完。

## 为什么需要这一章

打开任何一篇密码学文档，你都会马上撞上这些东西：

```mermaid
flowchart LR
    Q1["这串 Base64 / Hex<br/>是什么？"] --> A1["字节与编码"]
    Q2["mod p 是什么？<br/>群、有限域又是什么？"] --> A2["数学基础"]
    Q3["凭什么说<br/>RSA 是安全的？"] --> A3["困难问题"]
```

它们不难，但没人讲清楚的话会一路卡住。先花半小时扫清障碍。

## 三页内容

<div class="grid cards" markdown>

-   :material-code-brackets:{ .lg .middle } **字节与编码**

    ---

    密码算法只认字节。Hex、Base64、PEM 都只是字节的"写法"。

    **重点：编码不是加密。**

    [:octicons-arrow-right-24: 开始阅读](encoding.md)

-   :material-clock-outline:{ .lg .middle } **数学基础**

    ---

    模运算、模幂、群、有限域——每个概念一句直觉加一个小例子，不做证明。

    [:octicons-arrow-right-24: 开始阅读](math.md)

-   :material-lock-question:{ .lg .middle } **困难问题**

    ---

    整数分解、离散对数、格问题。所有公钥密码都建立在"大家都解不动的问题"之上。

    [:octicons-arrow-right-24: 开始阅读](hard_problems.md)

</div>

## 哪些章节用得上

| 基础知识 | 后面在哪里用到 |
| --- | --- |
| 字节、Hex、Base64 | 全书所有代码示例 |
| PEM / DER | [证书与 X.509](../signature/certificate.md)、密钥文件 |
| 模运算、模幂 | [RSA](../asymmetric/rsa.md)、[DH](../asymmetric/dh.md) |
| 群、生成元 | [DH](../asymmetric/dh.md)、[椭圆曲线](../asymmetric/ecc.md) |
| 有限域 GF(2⁸) | [AES](../symmetric/aes.md) |
| 困难问题 | 整个 [非对称密码学](../asymmetric/index.md) 与 [后量子密码学](../pqc/index.md) |

!!! question "数学不好怎么办？"

    完全没关系。**数学看不懂可以先跳过**，直接读后面的章节。

    对称加密、哈希、MAC、AEAD 几乎不需要数学；用到的时候再翻回来查，效果反而更好。

!!! tip "阅读建议"

    - [字节与编码](encoding.md) 建议所有人都读，十分钟，立刻用得上。
    - [数学基础](math.md) 读到"模幂"就足够看懂 RSA 和 DH 了。
    - [困难问题](hard_problems.md) 只看最后的汇总表也行。
    - 遇到例子就打开 Python 敲一遍：`pow(5, 4, 23)` 比任何解释都直观。

下一步：[字节与编码](encoding.md)
