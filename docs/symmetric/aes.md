---
comments: true
---

# 什么是 AES

!!! abstract "一句话"

    **AES 是当今世界使用最广的对称加密算法。** <span class="hc-tag ok">推荐</span> 公开二十多年没有实用攻击，CPU 自带加速指令。但它只是一块"积木"，要搭配 [模式](modes.md) 才能用，首选 [AES-GCM](aead.md)。

## 从一场公开竞赛说起

高级加密标准（Advanced Encryption Standard，AES）原名 **Rijndael**，由两位比利时密码学家 `Joan Daemen` 和 `Vincent Rijmen` 设计。

<ul class="hc-timeline">
<li><b>1997</b> DES 已显老态，NIST 面向全球公开征集新一代加密标准</li>
<li><b>1998</b> 15 个候选算法入围，全世界的密码学家开始公开"互相攻击"</li>
<li><b>1999</b> 决出 5 个决赛算法：Rijndael、Serpent、Twofish、RC6、MARS</li>
<li><b>2000</b> Rijndael 胜出：安全、快、实现简单</li>
<li class="new"><b>2001</b> NIST 正式发布 AES 标准（FIPS 197）</li>
</ul>

!!! info "Rijndael 与 AES 的区别"

    Rijndael 是一系列具有不同密钥和块大小的密码。对于 AES，NIST 只选择了其中三个成员：块大小固定为 128 位，密钥长度为 128、192 或 256 位。

## 三种规格

| 名称 | 密钥长度 | 分组大小 | 轮数 | 说明 |
| --- | :---: | :---: | :---: | --- |
| AES-128 | 128 位 | 128 位 | 10 | 足够安全，速度最快 |
| AES-192 | 192 位 | 128 位 | 12 | 很少使用 |
| **AES-256** | 256 位 | 128 位 | 14 | 安全余量最大，抗量子，**推荐** |

密钥越长，轮数越多，速度略慢（AES-256 比 AES-128 慢约四成），但对绝大多数应用可以忽略。

## 状态：一个 4×4 的字节方阵

AES 每次处理 16 个字节。它把这 16 个字节按列摆成一个 4×4 的方阵，叫做 **状态**（state）：

<div class="hc-blocks">
<span class="p">b0</span><span class="p">b4</span><span class="p">b8</span><span class="p">b12</span>
</div>
<div class="hc-blocks">
<span class="p">b1</span><span class="p">b5</span><span class="p">b9</span><span class="p">b13</span>
</div>
<div class="hc-blocks">
<span class="p">b2</span><span class="p">b6</span><span class="p">b10</span><span class="p">b14</span>
</div>
<div class="hc-blocks">
<span class="p">b3</span><span class="p">b7</span><span class="p">b11</span><span class="p">b15</span>
</div>

接下来所有操作，都是在反复"揉搓"这个方阵。

## 一轮里的四个动作

![AES 一轮：SubBytes → ShiftRows → MixColumns → AddRoundKey](../assets/figures/aes-round.svg){ .hc-fig }

| 步骤 | 做了什么 | 目的 |
| --- | --- | --- |
| **SubBytes** 字节替换 | 每个字节查 S 盒，换成另一个字节 | **混淆**：让密文与密钥的关系变得非线性 |
| **ShiftRows** 行移位 | 第 0~3 行分别循环左移 0~3 格 | **扩散**：把一列的字节分散到各列 |
| **MixColumns** 列混合 | 每一列的 4 个字节做一次矩阵乘法 | **扩散**：一个字节的变化影响整列 |
| **AddRoundKey** 轮密钥加 | 状态与本轮的轮密钥做 XOR | **注入密钥**：没有密钥就无法逆推 |

!!! example "混淆 + 扩散"

    这是香农提出的两条设计原则。想象揉面：SubBytes 是"加料"，ShiftRows 和 MixColumns 是"揉匀"。

    只需两轮，明文中一个比特的变化就会扩散到全部 16 个字节。

## 整体流程

```mermaid
flowchart TD
    P["明文<br/>16 字节"] --> A0["AddRoundKey<br/>初始轮密钥加"]
    A0 --> R["完整轮 × N-1<br/>SubBytes → ShiftRows → MixColumns → AddRoundKey"]
    R --> F["最后一轮<br/>SubBytes → ShiftRows → AddRoundKey<br/>没有 MixColumns"]
    F --> C["密文<br/>16 字节"]
    K["密钥"] --> KS["密钥扩展"]
    KS -->|"N+1 个轮密钥"| A0
    KS --> R
    KS --> F
```

- N 是总轮数：AES-128 为 10，AES-256 为 14。
- **密钥扩展**（Key Schedule）把一把主密钥"伸展"成 N+1 个轮密钥，每轮用一个。
- 解密就是把每一步反过来做：逆 S 盒、反向移位、逆列混合。

## 为什么这么快：硬件加速

2010 年前后，Intel 和 AMD 的 CPU 加入了 **AES-NI** 指令集：一条指令完成一整轮 AES。ARM 处理器（包括手机和 Apple Silicon）也有类似的加密扩展。

<div class="hc-stats">
<div><b>GB/s</b><span>单核 AES-GCM 的量级</span></div>
<div><b>1 条</b><span>指令完成一轮</span></div>
<div><b>常数时间</b><span>不查表，抗缓存时序攻击</span></div>
</div>

没有硬件指令的设备上（老手机、小型单片机），纯软件 AES 较慢且容易有时序侧信道，这时 [ChaCha20](chacha20.md) 是更好的选择。

## 安全现状

| 威胁 | 现状 |
| --- | --- |
| 暴力穷举 | $2^{128}$ 种密钥，用尽地球上所有算力也试不完 |
| 密码分析 | 公开二十多年，最好的攻击只比穷举快一点点，毫无实际意义 |
| 量子计算机 | Grover 算法让强度"减半"：AES-256 仍有约 128 位的强度，足够安全 |
| 侧信道 | 真正的风险点：用了查表的软件实现可能泄露密钥，所以要用成熟库 |

!!! warning "AES 只是「分组密码」，不能直接拿来用"

    AES 本身只会把 **16 个字节** 变成另外 16 个字节。

    - 数据超过 16 字节怎么办？→ 需要 [分组模式](modes.md)
    - 怎么防止密文被篡改？→ 需要 [认证加密 AEAD](aead.md)

    现实中说"用 AES 加密"，正确的意思应该是"用 **AES-GCM** 加密"。

!!! tip "最佳实践"

    - 默认选 `AES-256-GCM`；AES-128 也安全，但 256 位留足了余量（包括应对量子计算）。
    - 不要自己实现 AES，用系统 / 语言自带的库，它们会自动使用硬件指令。
    - 永远不要用 ECB 模式，也不要只加密不认证。
    - 密钥必须是随机生成的 16 / 32 字节，口令要先经过 [口令哈希](../kdf/password_hashing.md) 才能变成密钥。
    - 运行环境没有 AES 硬件指令时，改用 `ChaCha20-Poly1305`。

下一步：[AES 代码](aes_code.md)
