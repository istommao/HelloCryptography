---
comments: true
---

# 秘密分享与门限签名

!!! abstract "一句话"

    **把一个秘密拆成 n 份，任意 t 份能还原，少一份都不行。** 它解决的是"钥匙交给谁都不放心"的问题；门限签名更进一步，让私钥从头到尾都不出现在任何一个地方。

## 问题：一把钥匙放哪儿？

- 只存一份 → 丢了就全完了（单点故障）。
- 多存几份 → 任何一份泄露都全完了。
- **(t, n) 门限**：分给 n 个人，至少 t 个人到场才能用。

<div class="hc-blocks">
<span class="k">秘密</span><span class="op">→</span><span class="p">份额 1</span><span class="p">份额 2</span><span class="p">份额 3</span><span class="p">份额 4</span><span class="p">份额 5</span><span class="op">→</span><span class="c">任意 3 份</span><span class="op">=</span><span class="k">秘密</span>
</div>

## Shamir 秘密分享

1979 年 Shamir 的方案只用到中学数学：

- **两点** 确定一条直线；
- **三点** 确定一条抛物线；
- **t 个点** 确定一条 t−1 次多项式曲线。

![Shamir 秘密分享：秘密是多项式在 y 轴上的截距，任意 3 个份额即可还原这条二次曲线](../assets/figures/shamir.svg){ .hc-fig .small }

<p class="hc-cap">(3, 5) 门限：曲线上取 5 个点当份额，任意 3 个就能画出整条曲线</p>

<ol class="hc-steps">
<li>把秘密当作曲线在 y 轴上的截距，也就是 f(0)。</li>
<li>随机挑其余系数，得到一条 t−1 次曲线。</li>
<li>在曲线上取 n 个点 (1, f(1))、(2, f(2))……分给 n 个人。</li>
<li>凑够 t 个点，用拉格朗日插值算回 f(0)。</li>
</ol>

!!! info "少一份，就什么都不知道"

    只有 t−1 个点时，经过它们的曲线有无数条，f(0) 可以是 **任何值**。这不是"很难算"，而是信息论意义上的"毫无线索"——量子计算机也没用。

## 代码

实际运算在有限域（模一个大素数）上进行，避免小数，也避免泄露大小关系。

=== "Python"

    ```python
    import secrets

    P = 2**127 - 1          # 一个大素数，所有运算都在模 P 下进行

    def split(secret, t, n):
        """拆成 n 份，任意 t 份可还原"""
        coeffs = [secret] + [secrets.randbelow(P) for _ in range(t - 1)]
        f = lambda x: sum(c * pow(x, i, P) for i, c in enumerate(coeffs)) % P
        return [(x, f(x)) for x in range(1, n + 1)]

    def recover(shares):
        """拉格朗日插值，求多项式在 x = 0 处的值"""
        secret = 0
        for xi, yi in shares:
            num = den = 1
            for xj, _ in shares:
                if xj != xi:
                    num = num * -xj % P
                    den = den * (xi - xj) % P
            secret = (secret + yi * num * pow(den, -1, P)) % P
        return secret

    shares = split(secret=20221225, t=3, n=5)
    print(recover(shares[:3]))                          # 20221225
    print(recover([shares[0], shares[2], shares[4]]))   # 20221225
    print(recover(shares[:2]))                          # 只有 2 份：一个毫无关系的数
    ```

仅供学习，生产环境请用成熟库。

## 用在哪里

<div class="grid cards" markdown>

-   :material-key-chain:{ .lg .middle } **根密钥备份**

    ---

    CA 根密钥、HSM 主密钥拆给多位管理员，放进不同的保险柜。

-   :material-safe:{ .lg .middle } **密钥管理系统解封**

    ---

    HashiCorp Vault 启动时需要若干位管理员各输入一份"解封密钥"。

-   :material-wallet:{ .lg .middle } **钱包恢复**

    ---

    把助记词拆给家人朋友，凑够几位才能恢复（社交恢复）。

</div>

## Shamir 的局限：还原时秘密会"合体"

用密钥的那一刻，完整的秘密必须出现在 **某一台机器的内存里**。那台机器被攻破，一切归零。

**门限签名**（Threshold Signature）解决这个问题：

```mermaid
flowchart LR
    subgraph S["私钥从不合体"]
        P1["参与方 1<br/>私钥份额"]
        P2["参与方 2<br/>私钥份额"]
        P3["参与方 3<br/>私钥份额"]
    end
    P1 -->|"部分签名"| AGG(["聚合"])
    P2 -->|"部分签名"| AGG
    P3 -.->|"不在线也没关系"| AGG
    AGG --> SIG["一个普通的签名<br/>验签者看不出区别"]
```

- 每人用自己的份额算出"部分签名"，合起来就是一个 **标准签名**。
- 连密钥生成都可以分布式完成（Distributed Key Generation，DKG），完整私钥 **从未存在过**。

主流方案：

| 方案 | 签名算法 | 特点 |
| --- | --- | --- |
| **FROST**（RFC 9591，2024） | Schnorr / Ed25519 | 两轮交互，简洁高效 |
| 门限 ECDSA | ECDSA | 协议复杂得多，但兼容比特币、以太坊等现有系统，是"MPC 钱包"的核心 |
| 门限 BLS | BLS | 天然可聚合，无需交互，见 [聚合签名](commitments.md) |

## 三种"多人共管"对比

| | 多重签名 | Shamir 秘密分享 | 门限签名 |
| --- | --- | --- | --- |
| 私钥 | 每人一把独立私钥 | 一把私钥拆成份额 | 一把私钥的份额，永不合体 |
| 最终签名 | 多个签名 | 还原后正常签一个 | 一个标准签名 |
| 验签方感知 | 能看出是多签 | 看不出 | 看不出 |
| 使用时的单点 | 无 | **有**（还原那一刻） | 无 |
| 实现难度 | 低 | 低 | 高 |

!!! tip "最佳实践"

    - **冷备份** 用 Shamir：门限常见取 2-of-3 或 3-of-5，份额分开存放在不同地点。
    - **在线签名** 用门限签名或多重签名，不要每次都把秘密还原出来。
    - 份额要配合 **完整性校验**，防止有人交回一份假的份额导致还原出错。
    - 门限协议细节很多，使用经过审计的实现，不要自己写。

下一步：[安全多方计算 MPC](mpc.md)
