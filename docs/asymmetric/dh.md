---
comments: true
---

# DH (Diffie-Hellman) 迪菲—赫尔曼密钥交换

!!! abstract "一句话"

    **两个人在大庭广众之下喊话，就能商量出一个只有他们知道的秘密。** 这个秘密随后被用作对称加密的密钥。

!!! info "历史"

    1976 年，Whitfield Diffie 和 Martin Hellman 发表《密码学的新方向》，公开了这套协议，公钥密码学由此诞生。

    Ralph Merkle 独立提出了"在公开信道上分发密钥"的想法，Hellman 本人也主张把它称为 Diffie–Hellman–Merkle 密钥交换。

## 直觉：混颜料

把"数学运算"想成"混颜料"：**混在一起很容易，想分离回去几乎不可能**。

![DH 密钥交换的颜料类比：公开颜色 + 各自的秘密颜色，最终得到相同的共享颜色](../assets/figures/dh-paint.svg){ .hc-fig }

<ol class="hc-steps">
<li>双方公开约定一种<b>公共颜色</b>。</li>
<li>各自挑一种<b>秘密颜色</b>，和公共颜色混合，把混合色寄给对方。</li>
<li>收到对方的混合色后，再掺入<b>自己的秘密颜色</b>。</li>
<li>两边得到完全相同的最终颜色——这就是共享密钥。</li>
</ol>

窃听者只看到公共颜色和两份混合色，调不出最终的颜色。

## 数学版：模幂运算

"混颜料"在数学上是 **模幂**：$g^{a} \bmod p$。正着算很快，反着求 $a$ 就是 [离散对数难题](../basics/hard_problems.md)。

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A,B: 公开参数 p = 23，g = 5
    Note over A: 秘密 a = 4
    Note over B: 秘密 b = 3
    A->>B: A = 5^4 mod 23 = 4
    B->>A: B = 5^3 mod 23 = 10
    Note over A: s = 10^4 mod 23 = 18
    Note over B: s = 4^3 mod 23 = 18
    Note over A,B: 共享秘密 s = 18
```

为什么两边结果一样？因为 $(g^{b})^{a} = (g^{a})^{b} = g^{ab}$。

| 谁 | 知道什么 |
| --- | --- |
| Alice | p、g、**a**、A、B → 能算出 s |
| Bob | p、g、**b**、A、B → 能算出 s |
| 窃听者 | p、g、A、B → 算不出 s |

=== "Python"

    ```python
    p, g = 23, 5          # 公开参数

    a = 4                 # Alice 的秘密
    A = pow(g, a, p)      # 4  -> 发给 Bob

    b = 3                 # Bob 的秘密
    B = pow(g, b, p)      # 10 -> 发给 Alice

    assert pow(B, a, p) == pow(A, b, p) == 18   # 双方算出同一个 s
    ```

!!! example "真实世界的数字"

    例子里 p 只有 23。实际使用时 p 至少 2048 位（600 多位十进制数），秘密 a、b 也是几百位的随机数。

## 致命弱点：中间人

DH 只保证"没人能偷听"，**不保证"对面是谁"**。

```mermaid
sequenceDiagram
    participant A as Alice
    participant M as 中间人 Mallory
    participant B as Bob
    A->>M: 公钥 A
    M->>B: 换成自己的公钥 M1
    B->>M: 公钥 B
    M->>A: 换成自己的公钥 M2
    Note over A,M: 密钥 1
    Note over M,B: 密钥 2
    Note over M: 两边的消息都能解开、偷看、再转发
```

所以 DH **必须配合身份认证**：用 [数字签名](../signature/index.md) 或 [证书](../signature/certificate.md) 证明"这个公钥确实是我的"。

## 临时密钥与前向保密

<div class="grid cards" markdown>

-   :material-key-chain:{ .lg .middle } **静态 DH**

    ---

    长期使用同一对密钥。私钥一旦泄露，过去录下的所有通信都能被解开。

-   :material-timer-sand:{ .lg .middle } **临时 DH（DHE / ECDHE）**

    ---

    每次会话生成新密钥对，用完即毁。即使长期私钥将来泄露，历史会话仍然安全。

</div>

后一种性质叫 **前向保密（Forward Secrecy）**。[TLS 1.3](../protocols/tls.md) 的证书握手只保留临时密钥交换，去掉了静态 RSA 和静态 DH。

## 参数怎么选

| 方案 | 状态 | 说明 |
| --- | --- | --- |
| **X25519**（椭圆曲线 DH） | <span class="hc-tag ok">推荐</span> | 32 字节公钥，快，不容易用错 |
| ECDH P-256 | <span class="hc-tag ok">推荐</span> | 兼容性最好 |
| 有限域 DH ≥ 2048 位 | <span class="hc-tag warn">遗留</span> | 使用标准群（RFC 7919），不要自己生成 p |
| 有限域 DH 1024 位及以下 | <span class="hc-tag bad">已淘汰</span> | 512 位已被 2015 年 Logjam 攻破；1024 位对国家级攻击者可行 |

!!! warning "Logjam 的教训"

    2015 年的 Logjam 攻击表明：512 位的 DH 可以被实时破解；而大量服务器共用同几个 1024 位素数，对资源充足的攻击者来说也已经不安全。

## 从 DH 到现代协议

DH 的思想是今天几乎所有安全协议的地基，只是换成了椭圆曲线版本：

- [X25519](x25519.md)：DH 的现代形态。
- [Signal 的 X3DH](../protocols/e2ee.md)：把多次 DH 组合起来，让离线的对方也能完成握手。
- [ML-KEM](../pqc/ml_kem.md)：抗量子的替代者，常和 X25519 混合使用。

!!! tip "最佳实践"

    - 今天要做密钥交换，直接用 **[X25519](x25519.md)**。
    - 必须用有限域 DH 时：≥ 2048 位，使用 RFC 7919 的标准群。
    - 永远对 DH 公钥做 **身份认证**，否则挡不住中间人。
    - 每次会话用 **临时密钥**，获得前向保密。
    - 共享秘密不要直接当密钥，先过 [HKDF](../hybrid/hkdf.md)。

下一步：[椭圆曲线入门](ecc.md)
