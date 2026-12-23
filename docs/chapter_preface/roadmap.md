---
comments: true
---

# 学习路线图

!!! abstract "一句话"

    密码学像搭积木：先认识 **积木**（哈希、对称、非对称），再学怎么 **拼**（AEAD、签名、密钥交换），最后看别人拼好的 **房子**（TLS、Signal）。

## 全书结构

```mermaid
flowchart TD
    subgraph L0["第 0 层 · 入门"]
        A1["密码学简介"] --> A2["基础知识"]
    end
    subgraph L1["第 1 层 · 积木（原语）"]
        B1["随机数"]
        B2["Hash 算法"]
        B3["对称密码"]
        B4["非对称密码"]
    end
    subgraph L2["第 2 层 · 组合（方案）"]
        C1["MAC"]
        C2["AEAD"]
        C3["密钥派生与口令"]
        C4["数字签名与 PKI"]
        C5["混合加密"]
    end
    subgraph L3["第 3 层 · 房子（协议）"]
        D1["TLS 1.3"]
        D2["端到端加密"]
        D3["SSH / WireGuard / Passkeys"]
    end
    subgraph L4["第 4 层 · 前沿"]
        E1["后量子密码"]
        E2["ZKP / MPC / FHE"]
    end
    L0 --> L1 --> L2 --> L3 --> L4
```

## 三条阅读路线

选一条最贴近你目标的走，不必从头读到尾。

<div class="grid cards" markdown>

-   :material-lightning-bolt:{ .lg .middle } **路线 A · 我只想把代码写对**

    ---

    适合：手头有加密需求的开发者（约 1 小时）

    1. [算法选择速查表](../best_practice/index.md)
    2. [认证加密 AEAD](../symmetric/aead.md)
    3. [口令哈希](../kdf/password_hashing.md)
    4. [随机数](../random_numbers/pseudo_random.md)
    5. [常见错误](../best_practice/pitfalls.md)
    6. [密码库怎么选](../best_practice/libraries.md)

-   :material-school:{ .lg .middle } **路线 B · 我想系统学一遍**

    ---

    适合：想真正理解原理的同学（按目录顺序）

    1. [密码学简介](index.md) → [基础知识](../basics/index.md)
    2. [随机数](../random_numbers/intro.md) → [Hash](../hashing/index.md) → [MAC](../mac/index.md)
    3. [对称密码](../symmetric/index.md) → [密钥派生](../kdf/index.md)
    4. [非对称密码](../asymmetric/index.md) → [签名与 PKI](../signature/index.md)
    5. [混合加密](../hybrid/index.md) → [密码协议](../protocols/index.md)

-   :material-atom:{ .lg .middle } **路线 C · 我想了解前沿**

    ---

    适合：已有基础，关心接下来十年

    1. [量子威胁](../pqc/index.md) → [ML-KEM](../pqc/ml_kem.md)
    2. [迁移路线](../pqc/migration.md)
    3. [零知识证明](../advanced/zkp.md)
    4. [同态加密](../advanced/fhe.md)
    5. [安全多方计算](../advanced/mpc.md)

</div>

## 带着问题找答案

| 我想知道…… | 去这里 |
| --- | --- |
| 用户密码该怎么存？ | [口令哈希](../kdf/password_hashing.md) |
| 加密一段数据用什么算法？ | [认证加密 AEAD](../symmetric/aead.md) |
| HTTPS 的小锁背后发生了什么？ | [TLS 1.3](../protocols/tls.md)、[证书与 X.509](../signature/certificate.md) |
| Signal / WhatsApp 的端到端加密是怎么回事？ | [端到端加密](../protocols/e2ee.md) |
| 为什么大家都说 MD5 不能用了？ | [MD5](../hashing/md5.md)、[Hash 概览](../hashing/index.md) |
| RSA 和椭圆曲线选哪个？ | [非对称概览](../asymmetric/index.md)、[椭圆曲线入门](../asymmetric/ecc.md) |
| 量子计算机会破解一切吗？ | [量子威胁](../pqc/index.md) |
| 密钥应该放在哪里？ | [密钥管理](../best_practice/key_management.md) |
| 无密码登录（Passkey）是什么原理？ | [Passkeys 与 WebAuthn](../protocols/passkeys.md) |
| 项目有国密合规要求怎么办？ | [国密算法](../gm/index.md) |
| 某个名词看不懂？ | [术语表](../resource/glossary.md) |

## 每一页怎么读

<ol class="hc-steps">
<li><b>一句话</b>：页首先给结论，赶时间看这一句就够。</li>
<li><b>看图</b>：流程图和插图讲清「它是怎么运转的」。</li>
<li><b>跑代码</b>：切换 Python / JavaScript / Golang 选项卡，复制运行。</li>
<li><b>记最佳实践</b>：页尾的绿色提示框，是可以直接照做的清单。</li>
</ol>

页面里的彩色小标签表示一个算法今天的状态：

<span class="hc-tag ok">推荐</span> 放心用　<span class="hc-tag warn">遗留</span> 仅为兼容旧系统　<span class="hc-tag bad">已破解</span> 不要再用　<span class="hc-tag new">前沿</span> 新标准或研究热点

!!! tip "最佳实践"

    - 第一遍 **只看图和结论**，跳过公式，先建立整体印象。
    - 第二遍把代码跑起来，改一改参数，看看会发生什么。
    - 真正落地时，回到 [算法选择速查表](../best_practice/index.md) 对照检查。

下一步：[密码学简介](index.md)
