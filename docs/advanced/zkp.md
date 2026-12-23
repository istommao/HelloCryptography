---
comments: true
---

# 零知识证明 ZKP

!!! abstract "一句话"

    **让别人相信"我知道一个秘密"或"这段计算是对的"，却不透露秘密本身。** 零知识证明（Zero-Knowledge Proof）是区块链扩容和隐私凭证背后的核心技术。

## 阿里巴巴的洞穴

一个环形洞穴，深处有一扇要念咒语才能打开的门。Peggy 想向 Victor 证明她知道咒语，但不想说出来。

```mermaid
flowchart TD
    E["洞口<br/>Victor 在这里等"] --> A["通道 A"]
    E --> B["通道 B"]
    A --- D{{"魔法门<br/>需要咒语"}}
    B --- D
```

<ol class="hc-steps">
<li>Peggy 随机走进 A 或 B，Victor 没看见她走了哪边。</li>
<li>Victor 走到洞口，随机喊："从 A 出来！"或"从 B 出来！"</li>
<li>Peggy 知道咒语，就总能从指定的一边出来；不知道，只有一半机会蒙对。</li>
<li>重复 20 次，全靠蒙对的概率不到百万分之一。</li>
</ol>

Victor 确信了 Peggy 知道咒语，但 **对咒语本身一无所知**。

## 三个性质

<div class="grid cards" markdown>

-   :material-check-circle:{ .lg .middle } **完备性**

    ---

    说的是真话，诚实的证明者 **一定能** 说服验证者。

-   :material-shield-check:{ .lg .middle } **可靠性**

    ---

    说的是假话，作弊者 **几乎不可能** 骗过验证者。

-   :material-eye-off:{ .lg .middle } **零知识**

    ---

    验证者除了"这是真的"之外，**学不到任何额外信息**。

</div>

## 最小的真实例子：Schnorr 证明

证明"我知道公钥 $y = g^x$ 对应的私钥 $x$"，三步完成：

```mermaid
sequenceDiagram
    participant P as 证明者 Peggy
    participant V as 验证者 Victor
    Note over P: 选随机数 k
    P->>V: 承诺 R = g^k
    V->>P: 挑战 c（随机数）
    P->>V: 响应 s = k + c·x
    Note over V: 检查 g^s 是否等于 R · y^c
```

- 随机数 $k$ 把私钥 $x$ "遮住"了，所以 $s$ 不泄露 $x$。
- 不知道 $x$ 的人，无法对随机的挑战 $c$ 给出正确的 $s$。

## 从交互到非交互：Fiat–Shamir 变换

来回对话不方便。办法：**用哈希函数代替验证者出题**，挑战 $c = H(\text{公开信息}, R)$。

证明者自己就能生成完整证明，任何人随时可以验证。给 Schnorr 证明绑上一条消息，就得到了 **Schnorr 签名**——Ed25519 正是这个思路。

=== "Python"

    ```python
    import hashlib, secrets

    # 玩具群：p = 2q + 1，g 生成阶为 q 的子群
    p, q, g = 2039, 1019, 4

    x = secrets.randbelow(q)        # 私钥（要证明"我知道 x"）
    y = pow(g, x, p)                # 公钥

    # 证明：承诺 -> 挑战（用哈希代替验证者，Fiat–Shamir）-> 响应
    k = secrets.randbelow(q)
    R = pow(g, k, p)
    c = int.from_bytes(hashlib.sha256(f"{g}{y}{R}".encode()).digest(), "big") % q
    s = (k + c * x) % q

    # 验证：g^s == R · y^c，全程没有出现 x
    print(pow(g, s, p) == R * pow(y, c, p) % p)    # True
    ```

玩具参数，仅供学习。

## 证明任意计算：zk-SNARK 与 zk-STARK

现代 ZKP 能证明"我正确执行了某个程序"，而且证明很短、验证很快。

```mermaid
flowchart LR
    A["程序 / 计算"] --> B["转成电路<br/>或约束系统"]
    B --> C(["证明者<br/>生成证明（慢）"])
    C --> D["简短的证明"]
    D --> E(["验证者<br/>毫秒级验证"])
```

| | zk-SNARK | zk-STARK |
| --- | --- | --- |
| 证明大小 | 很小（几百字节级） | 较大（几十到几百 KB） |
| 验证速度 | 很快 | 快 |
| 可信设置 | 多数需要（Groth16 每个电路一次，PLONK 通用一次） | **不需要**（透明） |
| 底层假设 | 椭圆曲线配对等 | 只依赖哈希函数 |
| 抗量子 | <span class="hc-tag bad">否</span> | <span class="hc-tag ok">普遍认为是</span> |
| 代表 | Groth16（2016）、PLONK（2019） | STARK（2018） |

!!! info "什么是可信设置"

    一些 SNARK 需要预先生成一组公共参数，生成过程中的"有毒废料"必须销毁，否则有人能伪造证明。实践中用多方仪式来做：只要有一位参与者诚实地销毁了自己的那部分，结果就是安全的。

## zkVM：不用再手写电路

早期写 ZKP 要把逻辑手工翻译成电路，门槛极高。

**zkVM**（如 RISC Zero、SP1）让你用 Rust 等普通语言写程序，由虚拟机负责生成"这段程序确实这样执行了"的证明。zkEVM 则是专门证明以太坊交易执行的版本。

## 应用

<div class="grid cards" markdown>

-   :material-incognito:{ .lg .middle } **隐私转账**

    ---

    Zcash：证明"这笔交易合法、没有双花"，但隐藏金额和收付款人。

-   :material-layers-triple:{ .lg .middle } **区块链扩容（Rollup）**

    ---

    把上千笔交易在链下执行，只把一个证明放上以太坊主网验证。

-   :material-card-account-details:{ .lg .middle } **匿名凭证**

    ---

    证明"我已满 18 岁""我持有合法证件"，而不出示证件上的其他信息。

-   :material-calculator-variant:{ .lg .middle } **可验证计算**

    ---

    把重计算外包给不可信的服务器，只需验证一个小证明就能确认结果正确。

</div>

!!! warning "局限与风险"

    - **证明生成很贵**：比直接执行慢几个数量级，通常需要 GPU 或专用硬件加速。
    - **电路 bug**：约束少写一条，就可能让攻击者伪造证明，而且极难发现。
    - **零知识不是默认的**：很多"ZK Rollup"只用了简洁性来扩容，并不隐藏数据。
    - **可信设置**：参与方必须真的销毁了秘密。

!!! tip "最佳实践"

    - 分清你要的是 **隐私**（零知识）还是 **压缩验证**（简洁性），两者选型不同。
    - 优先用成熟的证明系统和 zkVM，不要自创协议。
    - 电路和约束必须经过 **专门的安全审计**，普通代码审计不够。
    - 需要长期安全性时，倾向基于哈希的透明方案（STARK 一脉）。

下一步：[同态加密 FHE](fhe.md)
