---
comments: true
---

# 同态加密 FHE

!!! abstract "一句话"

    **直接在密文上做计算，解密后的结果和在明文上算的一样。** 服务器全程"盲算"，看不到数据、也看不到结果。全同态加密（Fully Homomorphic Encryption）目前还慢，但进步很快。

## 它解决什么问题

把数据交给云端处理，通常得先解密——这一刻数据就暴露了。同态加密让云端 **永远不需要解密**：

```mermaid
flowchart LR
    C1["客户端<br/>加密 x"] -->|"密文 Enc(x)"| S(["云端<br/>在密文上计算 f"])
    S -->|"密文 Enc(f(x))"| C2["客户端<br/>解密得到 f(x)"]
```

<div class="hc-blocks">
<span class="c">Enc(3)</span><span class="op">⊞</span><span class="c">Enc(4)</span><span class="op">=</span><span class="c">Enc(7)</span><span class="op">　</span><span class="c">Enc(3)</span><span class="op">⊠</span><span class="c">Enc(4)</span><span class="op">=</span><span class="c">Enc(12)</span>
</div>

## 部分同态：其实早就有了

有些老算法天然支持 **一种** 运算：

| 算法 | 支持的运算 | 说明 |
| --- | --- | --- |
| 教科书 RSA | 乘法 | 密文相乘 = 明文相乘 |
| ElGamal | 乘法 | 同上 |
| Paillier（1999） | 加法 | 密文相乘 = 明文相加，常用于电子投票、联合统计 |

=== "Python"

    ```python
    # 教科书 RSA：n = 61 × 53，e·d ≡ 1 (mod φ(n))
    n, e, d = 3233, 17, 2753

    enc = lambda m: pow(m, e, n)
    dec = lambda c: pow(c, d, n)

    c1, c2 = enc(6), enc(7)
    c3 = c1 * c2 % n          # 云端只做密文相乘，不知道 6 和 7

    print(dec(c3))            # 42 —— 等于 6 × 7
    ```

!!! warning "这其实是教科书 RSA 的弱点"

    同态性意味着密文可以被"加工"（可塑性）。正因如此，实际使用 RSA 必须加 OAEP 填充，见 [RSA](../asymmetric/rsa.md)。

## 全同态：加法和乘法都要

同时支持加法和乘法，就能计算 **任意函数**。这个问题 1978 年被提出，悬了 30 年。

<ul class="hc-timeline">
<li><b>1978</b> Rivest 等人提出"隐私同态"的设想</li>
<li><b>2009</b> Gentry 给出第一个全同态方案，核心是"自举"</li>
<li><b>2011~</b> BGV、BFV 等第二代方案，效率大幅提升</li>
<li><b>2016~</b> TFHE（快速自举）、CKKS（近似计算）出现</li>
<li class="new"><b>现在</b> GPU / 专用芯片加速，开始进入产品</li>
</ul>

## 噪声：FHE 的核心矛盾

现代 FHE 都建立在 [格密码（LWE）](../pqc/lattice.md) 上：密文里藏着一点噪声。**每做一次运算，噪声就变大**，大到一定程度就解不出来了。

<div class="hc-blocks">
<span class="c">新鲜密文<br/>噪声 ▂</span><span class="op">→</span><span class="c">做加法<br/>噪声 ▃</span><span class="op">→</span><span class="k">做乘法<br/>噪声 ▆</span><span class="op">→</span><span class="x">再乘<br/>噪声 █ 解密失败</span>
</div>

**自举**（Bootstrapping）= 在密文状态下"运行一遍解密电路"，得到一份噪声被重置的新密文：

```mermaid
flowchart LR
    A["噪声快满的密文"] --> B(["自举<br/>同态地执行解密"])
    B --> C["噪声很小的新密文"]
    C --> D["继续计算"]
    D -->|"噪声又大了"| A
```

自举是 FHE 里最昂贵的操作，各方案的差别主要就在怎么处理它。

## 主流方案

| 方案 | 数据类型 | 特点 | 适合 |
| --- | --- | --- | --- |
| **BFV / BGV** | 精确整数 | 可批量打包，一次处理成千上万个数 | 数据库查询、隐私信息检索 |
| **CKKS** | 近似实数 | 允许微小误差，换来高效的浮点运算 | 机器学习推理、统计分析 |
| **TFHE** | 比特 / 小整数 | 自举极快，每个门后都可以刷新噪声 | 任意布尔逻辑、比较、查表 |

## 开源库

| 库 | 语言 | 支持方案 |
| --- | --- | --- |
| OpenFHE | C++ | BFV、BGV、CKKS、TFHE 等，功能最全 |
| Microsoft SEAL | C++ | BFV、BGV、CKKS |
| Zama TFHE-rs / Concrete | Rust / Python | TFHE，Concrete 可把 Python 程序编译成同态电路 |
| Lattigo | Go | BFV、BGV、CKKS |

## 落地场景

<div class="grid cards" markdown>

-   :material-phone-lock:{ .lg .middle } **隐私查询**

    ---

    Apple 在 iOS 18 的来电识别中使用同态加密：服务器帮你查号码，却不知道你查的是谁。

-   :material-brain:{ .lg .middle } **加密推理**

    ---

    把加密后的数据交给模型推理，服务方看不到输入，也看不到输出。

-   :material-chart-box:{ .lg .middle } **加密统计**

    ---

    对加密的医疗、金融数据做求和、均值、回归等分析。

</div>

## 四种"隐私计算"怎么选

| | FHE | [MPC](mpc.md) | TEE（可信硬件） | [ZKP](zkp.md) |
| --- | --- | --- | --- | --- |
| 保护什么 | 计算中的数据 | 各方的输入 | 计算中的数据 | 证明者的秘密 |
| 信任谁 | 只信数学 | 参与方不全串通 | 芯片厂商 | 只信数学 |
| 交互 | 一来一回 | 多轮通信 | 无需 | 一个证明 |
| 性能 | 慢 | 中等 | 接近明文 | 证明慢、验证快 |
| 成熟度 | <span class="hc-tag new">起步</span> | <span class="hc-tag ok">部分成熟</span> | <span class="hc-tag ok">广泛部署</span> | <span class="hc-tag ok">区块链中成熟</span> |

!!! warning "常见坑"

    - **FHE 不保证结果正确**：服务器可以算错或乱算，需要时得配合 ZKP 等手段验证。
    - **性能预期**：比明文计算慢几个数量级，密文也比明文大得多。
    - **参数选择复杂**：噪声预算、安全级别、精度相互牵制，交给库的推荐参数。
    - **CKKS 是近似的**：结果带微小误差，且解密结果不宜直接公开。

!!! tip "最佳实践"

    - 先确认问题是否真的需要 FHE：只算求和、交集，用 Paillier 或 PSI 更简单。
    - 用成熟的库和编译器（OpenFHE、SEAL、TFHE-rs / Concrete），不要自己实现。
    - 尽量降低计算的 **乘法深度**，这是成本的决定因素。
    - 好消息：FHE 基于格，本身就是抗量子的。

下一步：[承诺、盲签名与 VRF](commitments.md)
