---
comments: true
---

# 消息认证码 MAC

!!! abstract "一句话"

    MAC（Message Authentication Code）是 **带密钥的指纹**：只有持有密钥的人才能算出来、验得过。它回答两个问题——"消息被改过吗？""是不是自己人发的？"

## 哈希不够，为什么？

哈希没有密钥，**谁都能算**。攻击者改了消息，顺手把哈希也重算一遍就行了。

```mermaid
flowchart LR
    A["Alice<br/>消息 + 哈希"] --> M{{"攻击者<br/>改消息，重算哈希"}}
    M --> B["Bob<br/>哈希对得上 😱"]
```

MAC 把一把 **共享密钥** 搅进了计算。攻击者没有密钥，就算不出新的标签。

## 工作流程

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A,B: 事先共享密钥 K
    A->>A: tag = MAC(K, 消息)
    A->>B: 发送 消息 + tag
    B->>B: 重新计算 MAC(K, 消息)
    Note over B: 与收到的 tag 一致 → 接受<br/>不一致 → 整条丢弃
```

## 哈希 vs MAC vs 数字签名

| | 哈希 | MAC | [数字签名](../signature/index.md) |
| --- | :---: | :---: | :---: |
| 密钥 | 无 | 双方共享一把 | 私钥签，公钥验 |
| 发现意外损坏 | ✅ | ✅ | ✅ |
| 防恶意篡改 | ❌ | ✅ | ✅ |
| 确认发送方 | ❌ | ✅ 持有密钥的人 | ✅ 持有私钥的人 |
| 不可否认（能向第三方证明） | ❌ | ❌ | ✅ |
| 速度 | 快 | 快 | 慢 |

!!! question "MAC 为什么不能'不可否认'？"

    因为 Bob 也有同一把密钥，他自己就能造出一模一样的标签。所以 MAC 只能让 **双方互相** 确认，没法拿去给法官看。

## 两个必须知道的细节

### 防重放

MAC 只保证消息没被改，不保证它没被 **重复发送**。攻击者把"转账 100 元"原样重发十遍，每一遍标签都是对的。

解决办法：把下面之一放进被认证的消息里，接收方负责检查。

<div class="grid cards" markdown>

-   :material-counter:{ .lg .middle } **计数器**

    ---

    每条消息序号 +1，收到旧序号就拒绝。

-   :material-clock-outline:{ .lg .middle } **时间戳**

    ---

    超过几分钟的消息直接丢弃。

-   :material-dice-multiple:{ .lg .middle } **Nonce**

    ---

    一次性随机数，服务端记录用过的值。

</div>

### 常数时间比较

验证标签时，**不要用 `==`**。普通比较遇到第一个不同的字节就返回，攻击者可以通过响应时间一个字节一个字节地猜出正确标签。

| 语言 | 正确的比较函数 |
| --- | --- |
| Python | `hmac.compare_digest(a, b)` |
| Node.js | `crypto.timingSafeEqual(a, b)` |
| Go | `hmac.Equal(a, b)` |

## 怎么选

| 算法 | 状态 | 说明 |
| --- | --- | --- |
| [**HMAC-SHA256**](hmac.md) | <span class="hc-tag ok">推荐</span> | 通用默认选择，到处都有 |
| [KMAC256](others.md) | <span class="hc-tag ok">推荐</span> | 基于 SHA-3，可变长输出 |
| [BLAKE2 / BLAKE3 带密钥模式](../hashing/blake.md) | <span class="hc-tag ok">推荐</span> | 软件里最快 |
| [AES-CMAC](others.md) | <span class="hc-tag ok">可用</span> | 只有 AES 硬件的嵌入式设备 |
| [Poly1305 / GMAC](others.md) | <span class="hc-tag ok">AEAD 内部</span> | 极快，但 Poly1305 的密钥只能用一次、GMAC 的 Nonce 不能重复，不要单独使用 |
| CBC-MAC | <span class="hc-tag warn">遗留</span> | 变长消息下不安全 |
| `H(key + msg)` | <span class="hc-tag bad">别用</span> | 长度扩展攻击，见 [HMAC](hmac.md) |

标签长度保持 **至少 16 字节（128 位）**。

## 既要加密又要认证？

不要自己把"加密"和"MAC"拼在一起——顺序、密钥、覆盖范围，每一处都容易出错。

直接用 [认证加密 AEAD](../symmetric/aead.md)，它已经把两件事正确地打包好了。

!!! tip "最佳实践"

    - 只需要防篡改：`HMAC-SHA256`，密钥 32 字节随机。
    - 需要加密：直接用 AEAD，不要手工组合。
    - 验证一律用 **常数时间比较**。
    - 把计数器或时间戳放进消息里，防重放。
    - MAC 密钥和加密密钥 **分开**，一把密钥只做一件事。

下一步：[HMAC](hmac.md)
