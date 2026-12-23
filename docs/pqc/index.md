---
comments: true
---

# 量子威胁

!!! abstract "一句话"

    足够大的量子计算机能破解 RSA、DH 和椭圆曲线。它还没出现，但 **今天被录下的密文，将来会被解开**——所以迁移到后量子密码（PQC）现在就要开始。

## 两个量子算法，两种后果

<div class="grid cards" markdown>

-   :material-atom:{ .lg .middle } **Shor 算法（1994）**

    ---

    在多项式时间内解决 **大数分解** 和 **离散对数**。

    后果：RSA、DH、ECDH、ECDSA、Ed25519 **全部失效**，加长密钥也没用。

-   :material-magnify:{ .lg .middle } **Grover 算法（1996）**

    ---

    把暴力搜索的工作量 **开平方**：$2^{n}$ 次变成 $2^{n/2}$ 次。

    后果：对称密钥的强度 **减半**，把密钥加倍就能补回来。

</div>

一句话区分：**公钥密码要换算法，对称密码只要加长密钥。**

## 谁受影响

| 算法 | 用途 | 量子攻击 | 结论 | 对策 |
| --- | --- | --- | --- | --- |
| RSA | 加密、签名 | Shor | <span class="hc-tag bad">量子下可破</span> | 换 ML-KEM / ML-DSA |
| DH、ECDH、X25519 | 密钥交换 | Shor | <span class="hc-tag bad">量子下可破</span> | 换 ML-KEM（先混合） |
| ECDSA、Ed25519 | 签名 | Shor | <span class="hc-tag bad">量子下可破</span> | 换 ML-DSA / SLH-DSA |
| AES-128 | 对称加密 | Grover | <span class="hc-tag warn">被削弱</span> | 仍可用；长期保密升到 AES-256 |
| AES-256、ChaCha20 | 对称加密 | Grover | <span class="hc-tag ok">安全</span> | 继续用 |
| SHA-256、SHA-3 | 哈希 | Grover | <span class="hc-tag ok">安全</span> | 继续用，保守可选 SHA-384 |
| HMAC、HKDF、Argon2 | MAC、密钥派生 | Grover | <span class="hc-tag ok">安全</span> | 继续用 |

## 先存后解：为什么现在就要动

量子计算机还没来，但攻击 **已经开始了**。这叫"先存后解"（Harvest Now, Decrypt Later）。

```mermaid
flowchart LR
    A["今天<br/>录下加密流量"] --> B["存起来<br/>硬盘很便宜"]
    B --> C["若干年后<br/>量子计算机出现"]
    C --> D["破解当年的密钥交换<br/>读出全部明文 😱"]
```

要不要现在行动，算一道简单的不等式：

<div class="hc-blocks">
<span class="p">数据要保密的年数</span><span class="op">+</span><span class="k">迁移要花的年数</span><span class="op">&gt;</span><span class="x">量子计算机到来的年数</span><span class="op">→</span><span class="x">已经来不及了</span>
</div>

- **密钥交换最急**：过去的会话会被"补破"。
- **签名稍缓**：伪造签名必须等量子计算机真的出现，但证书和固件的更换周期很长。

## 量子计算机什么时候来？

没人能给出确切年份。

- 今天的量子计算机噪声很大，离破解 RSA-2048 还差好几个数量级。
- 主流估计集中在 **2030 年代**，也有更早或更晚的观点。
- 值得警惕的趋势：研究者对"破解所需量子比特数"的估算，几年间下降了一个数量级以上。

!!! question "想一想"

    你的系统里，有哪些数据 10 年后被解密仍然会造成损失？病历、身份信息、商业机密、国家机密……它们就是最先要保护的。

## NIST 标准化进程

<ul class="hc-timeline">
<li><b>2016</b> NIST 面向全球公开征集后量子算法</li>
<li><b>2022-07</b> 选定首批四个算法：Kyber、Dilithium、Falcon、SPHINCS+</li>
<li class="bad"><b>2022</b> 候选算法 Rainbow、SIKE 先后被经典计算机攻破</li>
<li><b>2024-08</b> 正式发布 FIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA）</li>
<li><b>2025-03</b> 选定 HQC 作为备用 KEM（基于编码，与格"不把鸡蛋放一个篮子"）</li>
<li class="new"><b>进行中</b> FN-DSA（Falcon，FIPS 206）、HQC 标准文本、更多签名算法的评选</li>
</ul>

## 五大数学家族

后量子算法换了一批"量子计算机也不擅长"的数学难题：

<div class="grid cards" markdown>

-   :material-grid:{ .lg .middle } **格（Lattice）** <span class="hc-tag ok">主力</span>

    ---

    ML-KEM、ML-DSA、FN-DSA。速度快、尺寸适中，是当前的主流选择。

    [:octicons-arrow-right-24: 格密码直觉](lattice.md)

-   :material-pound:{ .lg .middle } **哈希（Hash-based）** <span class="hc-tag ok">最保守</span>

    ---

    SLH-DSA、LMS、XMSS。只依赖哈希函数，签名较大。

    [:octicons-arrow-right-24: 哈希签名](hash_based.md)

-   :material-barcode:{ .lg .middle } **编码（Code-based）** <span class="hc-tag new">备用</span>

    ---

    HQC、Classic McEliece。基于纠错码译码难题，历史悠久，公钥或密文偏大。

-   :material-function-variant:{ .lg .middle } **多变量（Multivariate）** <span class="hc-tag warn">谨慎</span>

    ---

    解多元二次方程组。签名很短，但 Rainbow 在 2022 年被攻破，新方案仍在评估。

-   :material-map-marker-path:{ .lg .middle } **同源（Isogeny）** <span class="hc-tag warn">谨慎</span>

    ---

    椭圆曲线之间的映射。SIKE 在 2022 年被一台普通电脑约一小时攻破。

</div>

!!! warning "SIKE 的教训"

    SIKE 一路走到 NIST 第四轮，却被 **经典计算机** 攻破。新算法需要时间检验——这正是今天推荐"经典 + 后量子"[混合部署](migration.md) 的原因。

!!! info "后量子密码 ≠ 量子密码"

    - **后量子密码（PQC）**：跑在 **普通计算机** 上的新算法，能抵抗量子攻击。升级软件即可，是本章的主角。
    - **量子密钥分发（QKD）**：用量子物理现象分发密钥，需要专用光纤和设备，不能解决身份认证问题。

!!! tip "最佳实践"

    - 对称加密用 **AES-256 或 ChaCha20**，哈希用 SHA-256 以上——这部分已经是量子安全的。
    - 密钥交换尽快启用 **X25519 + ML-KEM-768 混合**，堵住"先存后解"。
    - 新系统设计时保留 **换算法的能力**（密码敏捷性），不要把算法写死。
    - 不要自己实现后量子算法，用已经支持它们的主流库。

下一步：[格密码直觉](lattice.md)
