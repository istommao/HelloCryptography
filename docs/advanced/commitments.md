---
comments: true
---

# 承诺、盲签名与 VRF

!!! abstract "一句话"

    这一页是几块 **协议积木**：承诺 = 密封的信封；盲签名 = 看不见内容的签名；VRF = 人人可验证的"抽签"；聚合签名 = 把一堆签名压成一个。它们很少单独出现，却藏在很多隐私协议里。

## 承诺：密码学的"密封信封"

承诺（Commitment）分两步：先 **封存**，后 **打开**。

<div class="grid cards" markdown>

-   :material-eye-off:{ .lg .middle } **隐藏性（Hiding）**

    ---

    信封没打开之前，别人看不出里面写了什么。

-   :material-lock:{ .lg .middle } **绑定性（Binding）**

    ---

    信封封上之后，你自己也改不了里面的内容。

</div>

最简单的做法：**哈希承诺** $c = H(r \,\Vert\, m)$，其中 $r$ 是随机数。

### 例子：网上玩石头剪刀布

谁先出谁吃亏。用承诺就公平了：

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A: 选「石头」并生成随机数 r
    A->>B: 承诺 c = H(r ‖ 石头)
    B->>A: 我出「剪刀」
    A->>B: 打开 r 和「石头」
    Note over B: 重新计算哈希并与 c 比对
```

=== "Python"

    ```python
    import hashlib, hmac, secrets

    def commit(message: bytes):
        r = secrets.token_bytes(32)                    # 随机数保证"隐藏"
        c = hashlib.sha256(r + message).digest()       # 哈希保证"绑定"
        return c, r                                    # c 公开，r 先自己留着

    def open_commitment(c, r, message):
        return hmac.compare_digest(c, hashlib.sha256(r + message).digest())

    # Alice 先出拳，但只把承诺发给 Bob
    c, r = commit("石头".encode())

    # Bob 出拳后，Alice 再公开 (r, 消息)，Bob 验证她没有偷偷改
    print(open_commitment(c, r, "石头".encode()))   # True
    print(open_commitment(c, r, "布".encode()))     # False
    ```

!!! warning "随机数不能省"

    直接用 $H(m)$ 当承诺是不行的：选项只有石头、剪刀、布三种，对方把三个哈希都算一遍就知道你出了什么。

!!! info "Pedersen 承诺"

    形如 $c = g^m h^r$ 的承诺有个神奇的性质：两个承诺相乘，等于对"两个数之和"的承诺（加法同态）。它让"金额保密但能验证收支平衡"成为可能，是隐私交易和 [零知识证明](zkp.md) 的常用积木。

## 盲签名：看不见内容的签名

1982 年 Chaum 提出。类比：把文件和 **复写纸** 一起装进信封，签名者在信封外面签字，字迹透过复写纸印在文件上。

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as 签名者
    Note over U: 把消息 m「致盲」
    U->>S: 盲化后的消息
    Note over S: 确认用户有资格后签名
    S->>U: 盲签名
    Note over U: 「去盲」后得到对 m 的正常签名
```

- 签名者 **不知道** 自己签的是什么内容。
- 日后看到这个签名，也 **无法关联** 到是给谁签的。

应用：

| 场景 | 作用 |
| --- | --- |
| Privacy Pass（RFC 9576~9578） | 通过一次人机验证后领取匿名令牌，之后凭令牌免验证，网站无法追踪你 |
| 匿名电子现金、电子投票 | 银行 / 选举机构认可其有效性，却不知道具体是哪一张 |

标准化的方案是 RSA 盲签名（RFC 9474）。

## VRF：可验证的随机数

可验证随机函数（Verifiable Random Function，RFC 9381）= **带证明的哈希**：

```mermaid
flowchart LR
    SK["私钥"] --> F(["VRF"])
    X["输入 x"] --> F
    F --> Y["输出 y<br/>看起来完全随机"]
    F --> P["证明 π"]
    Y --> V(["任何人用公钥验证"])
    P --> V
```

| 性质 | 含义 |
| --- | --- |
| 只有私钥持有者能算 | 别人无法提前预测输出 |
| 输出唯一 | 持有者也不能挑一个对自己有利的结果 |
| 人人可验证 | 凭公钥和证明就能确认"这个随机数没造假" |

用途：区块链里 **抽签选出块者**（Algorand、Cardano 等）、链上随机数、防止枚举的目录查询。

!!! info "它的亲戚 OPRF"

    不经意伪随机函数（OPRF，RFC 9497）：服务器用自己的密钥帮你算一个值，却看不到你的输入。它是 [OPAQUE](../protocols/pake.md) 和 Privacy Pass 的底座。

## 聚合签名：把一堆签名压成一个

<div class="hc-blocks">
<span class="p">签名 1</span><span class="p">签名 2</span><span class="p">…</span><span class="p">签名 N</span><span class="op">→</span><span class="c">1 个聚合签名</span>
</div>

| 方案 | 特点 | 用在哪 |
| --- | --- | --- |
| **BLS** | 任意多个签名直接相加成一个，无需交互 | 以太坊共识层：海量验证者的签名被聚合成少量几个 |
| **Schnorr 多签（MuSig2）** | 多人合作生成一个普通的 Schnorr 签名 | 比特币 Taproot：多签交易看起来和单签一样 |

想让"多人共管一把私钥"，见 [门限签名](secret_sharing.md)。

## 汇总

| 工具 | 一句话 | 典型应用 |
| --- | --- | --- |
| 哈希承诺 | 先封存、后打开 | 公平出拳、掷硬币、拍卖出价 |
| Pedersen 承诺 | 可以做加法的承诺 | 隐私交易、零知识证明 |
| 盲签名 | 签名者看不到内容 | Privacy Pass、匿名令牌 |
| VRF | 可验证的随机输出 | 区块链抽签、链上随机数 |
| OPRF | 服务器帮算但看不到输入 | OPAQUE、泄露口令检查 |
| BLS 聚合签名 | N 个签名压成 1 个 | 以太坊共识 |
| MuSig2 | 多人合签一个 Schnorr 签名 | 比特币 Taproot |

!!! tip "最佳实践"

    - 哈希承诺：随机数至少 **32 字节**，每次重新生成，用安全的哈希（SHA-256 / BLAKE2）。
    - 承诺里绑定 **上下文**（会话 ID、参与者），防止被挪到别的场合重放。
    - 盲签名、VRF、OPRF 都有 RFC 和成熟实现，照着标准用，不要自己拼。
    - BLS 聚合要防"恶意公钥攻击"：要求每个公钥附带"私钥持有证明"。

下一步：[区块链中的密码学](blockchain.md)
