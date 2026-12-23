---
comments: true
---

# 困难问题

!!! abstract "一句话"

    公钥密码的安全不是"证明出来"的，而是 **押注** 在几个数学难题上：全世界最聪明的人研究了几十年，仍然找不到快速解法。

## 单向函数：正向容易，反向困难

**直觉**：把两桶颜料混在一起只要几秒；想把混好的颜料再分开，几乎不可能。

```mermaid
flowchart LR
    X["输入 x"] -->|"正向：毫秒级"| Y["输出 f(x)"]
    Y -.->|"反向：算到宇宙终结"| X
    Y ==>|"手握陷门 = 私钥：毫秒级"| X
```

| | 单向函数 | 陷门单向函数 |
| --- | --- | --- |
| 反向 | 谁都算不动 | 一般人算不动，**持有"陷门"的人轻松算出** |
| 用来做 | 哈希、口令存储 | 公钥加密、数字签名 |
| 例子 | SHA-256 | RSA（陷门 = 两个素因子） |

下面逐个看密码学实际押注的几个难题。

## 整数分解

**问题**：给你一个大数 $n = p \times q$（p、q 是两个大素数），求 p 和 q。

<div class="hc-blocks">
<span class="p">p = 1000003</span><span class="op">×</span><span class="p">q = 998244353</span><span class="op">→ 容易 →</span><span class="c">n = 998247347733059</span>
</div>
<div class="hc-blocks">
<span class="c">n = 998247347733059</span><span class="op">→ 困难 →</span><span class="x">p = ?　q = ?</span>
</div>

- **谁依赖它**：[RSA](../asymmetric/rsa.md)。
- **最好的经典攻击**：数域筛法（GNFS），耗时是 **亚指数级**——比暴力搜索快得多，所以 RSA 需要几千位的密钥。
- **公开纪录**：

<div class="hc-stats">
<div><b>896 位</b><span>目前公开分解的最大 RSA 数（270 个十进制数字）</span></div>
<div><b>2026 年</b><span>纪录在这一年被接连刷新</span></div>
<div><b>829 位</b><span>此前的纪录 RSA-250（2020 年）</span></div>
<div><b>≈ 2700 核·年</b><span>分解 RSA-250 消耗的计算量</span></div>
</div>

不到 900 位都要这么大代价，2048 位在经典计算机上仍然遥不可及——但纪录一直在往前走，1024 位已不再安全。

## 离散对数（DLP）

**问题**：已知素数 p、生成元 g 和 $y = g^x \bmod p$，求指数 x。

- 正向是 [模幂](math.md)，反复平方几千步就完成。
- 反向没有"取对数"的捷径：结果在圈里跳来跳去，毫无规律。

!!! example "小例子"

    $5^x \bmod 23 = 8$，x 是多少？只能一个个试：$5^1=5,\ 5^2=2,\ 5^3=10,\ \dots$，直到 $5^6 = 8$。

    把 23 换成一个 2048 位的素数，就试到天荒地老了。

- **谁依赖它**：[DH 密钥交换](../asymmetric/dh.md)、DSA、ElGamal。
- **最好的经典攻击**：同样是数域筛法的变体，亚指数级。所以 DH 的参数大小和 RSA 相当（2048 位起，推荐 3072 位）。

## 椭圆曲线离散对数（ECDLP）

**问题**：已知曲线上的基点 G 和点 $Q = k \cdot G$（把 G 自己加 k 次），求 k。

- 和上面是同一个问题，只是把"模 p 乘法的圈"换成了"[椭圆曲线](../asymmetric/ecc.md) 上的点"。
- 关键区别：椭圆曲线上 **没有数域筛法那样的捷径**，已知最好的通用攻击（Pollard rho）是 **指数级** 的，大约需要 $\sqrt{n}$ 步。

所以达到同样的 128 位安全：

<div class="hc-stats">
<div><b>3072 位</b><span>RSA / DH 需要的密钥</span></div>
<div><b>256 位</b><span>椭圆曲线需要的密钥</span></div>
<div><b>12 倍</b><span>体积差距</span></div>
</div>

- **谁依赖它**：[ECDH / ECDSA](../asymmetric/ecdsa.md)、[X25519](../asymmetric/x25519.md)、[Ed25519](../asymmetric/ed25519.md)、[SM2](../gm/sm2.md)。

## 格问题（LWE / SVP）

上面三个问题有一个共同的致命伤：**量子计算机上的 Shor 算法能高效解决它们**。于是密码学家转向了新的难题。

**格（Lattice）**：高维空间里规则排列的点阵。

- **最短向量问题（SVP）**：在格里找出离原点最近的非零格点。二维时一眼就能看出来，几百维时已知算法都要指数级时间。
- **带错误学习（LWE）**：解线性方程组本来很容易；但给每个方程都 **加一点小噪声**，求解就变得极其困难。

```mermaid
flowchart LR
    A["线性方程组<br/>A·s = b"] -->|"高斯消元"| B["轻松解出 s"]
    C["带噪声的方程组<br/>A·s + e = b"] -.->|"噪声让消元失效"| D["解不出 s"]
```

- **谁依赖它**：[ML-KEM](../pqc/ml_kem.md)、[ML-DSA](../pqc/ml_dsa.md)，以及 [全同态加密](../advanced/fhe.md)。
- **量子计算机**：目前没有已知的高效量子算法。直觉见 [格密码直觉](../pqc/lattice.md)。

## 哈希函数的单向性

哈希函数没有漂亮的数学结构，它的困难性来自 **"搅得足够乱"**：

- **原像问题**：给定哈希值 h，找出任何一个输入 m 使 $H(m)=h$。最好的办法就是猜，约 $2^n$ 次。
- **碰撞问题**：找出两个不同输入，哈希值相同。生日悖论使它只需约 $2^{n/2}$ 次。

这也是哈希输出要取 256 位以上的原因。

- **谁依赖它**：[哈希](../hashing/index.md)、[HMAC](../mac/hmac.md)、[口令哈希](../kdf/password_hashing.md)、[哈希签名 SLH-DSA](../pqc/hash_based.md)。
- **量子计算机**：Grover 算法只能做到开平方加速，把输出长度加倍即可应对。

## 汇总

| 困难问题 | 依赖它的算法 | 最优经典攻击 | 量子计算机能破吗 |
| --- | --- | --- | --- |
| 整数分解 | RSA | 亚指数级（数域筛法） | <span class="hc-tag bad">能</span> Shor 算法 |
| 离散对数 DLP | DH、DSA | 亚指数级（数域筛法） | <span class="hc-tag bad">能</span> Shor 算法 |
| 椭圆曲线离散对数 ECDLP | ECDH、ECDSA、X25519、Ed25519、SM2 | 指数级（约 $\sqrt{n}$ 步） | <span class="hc-tag bad">能</span> Shor 算法 |
| 格问题 LWE / SVP | ML-KEM、ML-DSA、FN-DSA、同态加密 | 指数级（格基约化） | <span class="hc-tag ok">目前不能</span> |
| 纠错码译码 | HQC、Classic McEliece | 指数级 | <span class="hc-tag ok">目前不能</span> |
| 哈希原像 / 碰撞 | SHA-2、SHA-3、HMAC、SLH-DSA | 暴力搜索 $2^n$ / 生日攻击 $2^{n/2}$ | <span class="hc-tag warn">仅被削弱</span> Grover 算法 |

## 动手感受一下

=== "Python"

    ```python
    import hashlib, time

    # 正向：乘法，瞬间完成
    p, q = 1000003, 998244353
    n = p * q
    print(n)                       # 998247347733059

    # 反向：分解，只能一个个试（数字小才行得通）
    def factor(n: int) -> int:
        f = 3
        while n % f:
            f += 2
        return f

    t = time.perf_counter()
    print(factor(n), f"{time.perf_counter() - t:.2f} 秒")

    # 正向：模幂一步到位；反向：离散对数只能穷举
    g, mod, x = 5, 1000003, 777777
    y = pow(g, x, mod)
    print(next(k for k in range(mod) if pow(g, k, mod) == y))   # 777777

    # 哈希：正向一步，反向没有比"猜"更好的办法
    print(hashlib.sha256(b"hello").hexdigest())
    ```

    把 `p`、`q` 各加几位数字再跑一次，感受一下"反向"的时间是怎么爆炸的。

!!! warning "这些都只是「假设」"

    没有人能 **证明** 这些问题真的难——那等于解决了 P ≠ NP 这类世纪难题。

    我们相信它们难，是因为无数人攻击了几十年都没成功。所以：**越老、被研究得越多的假设越可信**；新假设要经过多年公开分析才能托付。

!!! tip "记住这几点"

    - 密码学的安全建立在 **"大家都解不动的问题"** 之上，而不是"算法没人知道"。
    - 攻击算法越强，密钥就得越长：RSA 要 3072 位，椭圆曲线只要 256 位。
    - **分解、离散对数、椭圆曲线离散对数** 都会被量子计算机攻破，这三类算法必须逐步迁移。
    - **格问题和哈希** 是后量子时代的两大支柱。
    - 困难假设可能一夜失效，系统设计要留有 **更换算法** 的余地。

下一步：[随机数](../random_numbers/intro.md)
