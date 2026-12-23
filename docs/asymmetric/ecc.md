---
comments: true
---

# 椭圆曲线入门

!!! abstract "一句话"

    **椭圆曲线密码（ECC）用"曲线上的点"代替"大整数"来做公钥运算。** 同样的安全强度，密钥短得多、速度快得多，是今天公钥密码的主力。

!!! info "历史"

    1985 年，Neal Koblitz 和 Victor Miller 各自独立提出把椭圆曲线用于密码学。它真正普及是在 2000 年代之后。

## 曲线长什么样

椭圆曲线不是椭圆，而是满足下面这个方程的所有点：

$$
y^{2} = x^{3} + ax + b
$$

不同的 `a`、`b` 给出不同的曲线。密码学只关心一件事：**曲线上的点可以"相加"**。

## 点加法：画线、找交点、翻转

![椭圆曲线点加法：过 P、Q 的直线交曲线于第三点，关于 x 轴翻转得到 P+Q](../assets/figures/ecc-add.svg){ .hc-fig .small }

<ol class="hc-steps">
<li>过 <b>P</b> 和 <b>Q</b> 画一条直线。</li>
<li>这条直线会和曲线相交于<b>第三个点</b>。</li>
<li>把第三个点关于 x 轴<b>翻转</b>，得到的就是 <b>P + Q</b>。</li>
</ol>

如果 P 和 Q 是同一个点，就改用过 P 的 **切线**，结果记作 2P（倍点）。

## 标量乘法：ECC 的"单向门"

把同一个点 G 加自己 k 次，叫 **标量乘法**：

$$
K = kG = \underbrace{G + G + \cdots + G}_{k\ \text{个}}
$$

k 是个 256 位的巨大数字，不可能真的加那么多次。实际用 **倍点-相加（double-and-add）**，几百步就能算完：

<div class="hc-blocks">
<span class="k">k = 13</span><span class="op">=</span><span class="p">1101₂</span><span class="op">→</span><span class="c">13G = 8G + 4G + G</span>
</div>

不断倍点得到 G、2G、4G、8G，再把二进制位为 1 的那些加起来即可。

```mermaid
flowchart LR
    k["私钥 k<br/>一个随机数"] -->|"K = kG  很快"| K["公钥 K<br/>曲线上的一个点"]
    K -.->|"已知 K 和 G 求 k<br/>几乎不可能"| k
```

反方向的问题叫 **椭圆曲线离散对数问题（ECDLP）**，这就是 ECC 的安全基础。

| | 是什么 | 能公开吗 |
| --- | --- | :---: |
| 基点 G | 曲线标准里规定的起点 | ✅ |
| 私钥 k | 一个随机大整数 | ❌ |
| 公钥 K | 点 kG | ✅ |

## 为什么比 RSA 短这么多

对付 RSA 和有限域 DH 有"亚指数级"的快捷算法，对付椭圆曲线则没有已知捷径，所以密钥不用那么长。

<div class="hc-stats">
<div><b>256 位</b><span>ECC 密钥</span></div>
<div><b>≈</b><span>安全强度相当</span></div>
<div><b>3072 位</b><span>RSA 密钥</span></div>
<div><b>128 位</b><span>对应安全强度</span></div>
</div>

!!! info "实际用的是“离散的点”"

    上面的光滑曲线只是帮助理解。真实的 ECC 在 **有限域** 上运算：坐标都是整数，所有计算都对一个大素数 p 取模，图像是一堆看似随机的散点。加法公式完全一样。

## 常见曲线

| 曲线 | 状态 | 主要用途 |
| --- | --- | --- |
| **Curve25519** | <span class="hc-tag ok">推荐</span> | [X25519](x25519.md) 密钥交换、[Ed25519](ed25519.md) 签名 |
| **P-256**（secp256r1） | <span class="hc-tag ok">推荐</span> | TLS、证书、Passkeys，兼容性最好 |
| P-384 | <span class="hc-tag ok">可用</span> | 需要更高安全等级的政企场景 |
| Curve448 | <span class="hc-tag ok">可用</span> | X448 / Ed448，约 224 位安全强度 |
| secp256k1 | <span class="hc-tag new">特定领域</span> | 比特币、以太坊（见 [区块链中的密码学](../advanced/blockchain.md)） |
| SM2 曲线 | <span class="hc-tag new">国密</span> | 国内合规场景（见 [SM2](../gm/sm2.md)） |
| BLS12-381 | <span class="hc-tag new">前沿</span> | 支持"配对"运算，用于 BLS 签名与零知识证明 |

!!! info "三种曲线形式"

    - **Weierstrass**：$y^{2}=x^{3}+ax+b$，最通用，P-256、secp256k1 都是。
    - **Montgomery**：$y^{2}=x^{3}+Ax^{2}+x$，只用 x 坐标就能做密钥交换，X25519 用它。
    - **Edwards**：$x^{2}+y^{2}=1+dx^{2}y^{2}$ 一类，加法公式没有特殊情况，Ed25519 用它。

## 动手：一条玩具曲线

用很小的素数 17，把点加法和标量乘法写出来：

=== "Python"

    ```python
    # 仅供学习，生产环境请用成熟库
    # 曲线 y² = x³ + 2x + 2 (mod 17)，基点 G = (5, 1)，阶为 19
    P_MOD, A = 17, 2
    O = None  # 无穷远点（加法的"零"）

    def add(P, Q):
        if P is O: return Q
        if Q is O: return P
        (x1, y1), (x2, y2) = P, Q
        if x1 == x2 and (y1 + y2) % P_MOD == 0:
            return O                                           # P + (-P) = O
        if P == Q:
            k = (3 * x1 * x1 + A) * pow(2 * y1, -1, P_MOD)     # 切线斜率
        else:
            k = (y2 - y1) * pow(x2 - x1, -1, P_MOD)            # 连线斜率
        x3 = (k * k - x1 - x2) % P_MOD
        return (x3, (k * (x1 - x3) - y1) % P_MOD)

    def mul(k, P):                 # double-and-add
        R = O
        while k:
            if k & 1: R = add(R, P)
            P, k = add(P, P), k >> 1
        return R

    G = (5, 1)
    print(add(G, G))     # (6, 3)
    print(mul(7, G))     # (0, 6)
    assert mul(19, G) is O
    ```

!!! warning "常见坑"

    - **自己实现曲线运算**：上面的写法运行时间随私钥变化，会被 [时序攻击](../best_practice/side_channel.md) 利用。
    - **不校验对方的公钥**：收到的点必须确实在曲线上，否则可能泄露私钥（无效曲线攻击）。成熟库会替你检查。
    - **自己设计曲线参数**：只用标准曲线。

!!! tip "最佳实践"

    - 首选 **Curve25519**（X25519 / Ed25519）；要兼容或合规就选 **P-256**。
    - 永远使用成熟库的常数时间实现，不手写点运算。
    - 私钥必须来自 [密码学安全的随机数](../random_numbers/intro.md)。
    - 椭圆曲线同样挡不住量子计算机，长期规划见 [后量子密码学](../pqc/index.md)。

下一步：[ECDH 与 ECDSA](ecdsa.md)
