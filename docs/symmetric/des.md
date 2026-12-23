---
comments: true
---

# DES 与 3DES

!!! abstract "一句话"

    **DES 是第一代加密标准，如今已被彻底淘汰。** <span class="hc-tag bad">已破解</span> 它的 56 位密钥可被暴力穷举；3DES <span class="hc-tag warn">遗留</span> 只是续命方案。新系统请直接用 [AES](aes.md)。

## DES 是什么

DES（Data Encryption Standard，数据加密标准）由 IBM 设计，1977 年成为美国联邦标准，统治了商用加密二十多年。

<div class="hc-stats">
<div><b>56</b><span>位密钥</span></div>
<div><b>64</b><span>位分组</span></div>
<div><b>16</b><span>轮 Feistel</span></div>
<div><b>2<sup>56</sup></b><span>约 7.2 亿亿种密钥</span></div>
</div>

问题就出在第一个数字：56 位在 1977 年算够用，到了 90 年代，就能被一台专用机器逐个试完了。

## Feistel 结构：DES 的精华

DES 把 64 位的分组切成左右两半，每一轮只"加工"其中一半：

```mermaid
flowchart TD
    L0["左半 L0<br/>32 位"] --> X(("⊕"))
    R0["右半 R0<br/>32 位"] --> F["轮函数 F"]
    K1["轮密钥 K1"] --> F
    F --> X
    R0 --> L1["新的左半 L1 = R0"]
    X --> R1["新的右半 R1 = L0 ⊕ F(R0, K1)"]
```

<ol class="hc-steps">
<li>右半边和轮密钥一起送进轮函数 F，得到一串"搅乱"的比特。</li>
<li>把结果异或到左半边上。</li>
<li>左右交换，进入下一轮。DES 一共做 16 轮。</li>
</ol>

!!! info "Feistel 结构的巧妙之处"

    解密时，只要把 16 个轮密钥 **倒序** 使用，同一套电路就能解密。

    轮函数 F 本身 **不需要可逆**，设计者可以放心地把它做得足够复杂。

## DES 是怎么倒下的

<ul class="hc-timeline">
<li><b>1977</b> DES 成为美国联邦标准，56 位密钥从一开始就有争议</li>
<li class="bad"><b>1997</b> 志愿者通过互联网联合计算，约三个月后首次公开破解一条 DES 密文</li>
<li class="bad"><b>1998</b> EFF 造出专用破解机 Deep Crack，约 56 小时穷举出密钥</li>
<li class="bad"><b>1999</b> Deep Crack 联合分布式计算，把时间缩短到约 22 小时</li>
<li><b>1999</b> 官方转而推荐 3DES，作为过渡方案</li>
<li class="new"><b>2001</b> AES 发布，正式接班</li>
<li class="bad"><b>2016</b> Sweet32 攻击：64 位分组在加密几十 GB 数据后会出现碰撞，3DES 也不再安全</li>
<li class="bad"><b>2024</b> NIST 不再允许用 3DES 加密新数据</li>
</ul>

## 3DES：把 DES 做三遍

思路很直接：密钥太短，那就多用几把。

```mermaid
flowchart LR
    P["明文"] --> E1["DES 加密<br/>K1"]
    E1 --> D["DES 解密<br/>K2"]
    D --> E2["DES 加密<br/>K3"]
    E2 --> C["密文"]
```

| | DES | 3DES | AES |
| --- | --- | --- | --- |
| 密钥长度 | 56 位 | 168 位（实际强度约 112 位） | 128 / 192 / 256 位 |
| 分组大小 | 64 位 | 64 位 | **128 位** |
| 速度 | 慢 | 更慢（三倍工作量） | 快，有硬件指令 |
| 状态 | <span class="hc-tag bad">已破解</span> | <span class="hc-tag warn">遗留</span> | <span class="hc-tag ok">推荐</span> |

!!! question "为什么是「加密-解密-加密」，而且是三遍不是两遍？"

    - 中间用"解密"：当 K1 = K2 = K3 时，3DES 就退化成普通 DES，方便与老设备兼容。
    - 只做两遍没用：**中间相遇攻击**（从两头同时穷举，在中间对答案）能让双重 DES 的强度几乎回到 56 位。

3DES 救得了密钥长度，却救不了 **64 位的分组**：这正是 Sweet32 攻击的突破口。

## 为什么今天还要学它

<div class="grid cards" markdown>

-   :material-puzzle:{ .lg .middle } **Feistel 思想还活着**

    ---

    [SM4](../gm/sm4.md)、Camellia、Blowfish 等算法都沿用或改造了 Feistel 结构。

-   :material-school:{ .lg .middle } **公开设计的起点**

    ---

    DES 是第一个算法细节完全公开的加密标准，现代密码分析学几乎是围绕它发展起来的。

-   :material-bank:{ .lg .middle } **老系统里还有它**

    ---

    银行卡、POS 机、老旧 VPN 中仍能见到 3DES。看到它，就该把迁移提上日程。

</div>

!!! danger "千万别这么做"

    - 在新系统里使用 DES 或 3DES。
    - 认为"3DES 有 168 位密钥，所以比 AES-128 更安全"。
    - 用 DES 的"弱密钥"（比如全 0）或把口令直接截成 8 字节当密钥。

!!! tip "最佳实践"

    - 新代码：直接用 [AES-GCM 或 ChaCha20-Poly1305](aead.md)。
    - 存量系统：清点所有 DES / 3DES 的使用点，制定迁移到 AES 的计划。
    - 迁移期间不得不用 3DES 时：三把密钥互不相同，并限制单个密钥加密的数据量。
    - 协议配置（TLS、SSH、IPsec）里关闭所有 `DES`、`3DES` 套件。

下一步：[什么是 AES](aes.md)
