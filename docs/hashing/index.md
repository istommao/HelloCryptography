---
comments: true
---

# Hash 算法

!!! abstract "一句话"

    哈希函数给任意数据算出一个 **固定长度的"指纹"**：数据变一点，指纹就面目全非；只看指纹，推不回数据。新项目默认用 `SHA-256`。

## 数据的指纹

```mermaid
flowchart LR
    A["一个字节"] --> H(["哈希函数<br/>SHA-256"])
    B["一本小说"] --> H
    C["一部 4K 电影"] --> H
    H --> D["固定 256 位<br/>2cf24dba5fb0a30e..."]
```

- **任意长度输入，固定长度输出**
- **确定性**：同样的输入永远得到同样的输出
- **没有密钥**：任何人都能算
- **单向**：算过去容易，反过来不行

## 三大安全性质

<div class="grid cards" markdown>

-   :material-arrow-u-left-top:{ .lg .middle } **抗原像**

    ---

    给你指纹 `h`，找不到任何 `m` 使得 `H(m) = h`。

    也叫"单向性"。

-   :material-content-copy:{ .lg .middle } **抗第二原像**

    ---

    给你一份文件 `m1`，找不到另一份 `m2` 有相同指纹。

    防止"偷梁换柱"。

-   :material-call-merge:{ .lg .middle } **抗碰撞**

    ---

    找不到 **任意** 两份不同的数据有相同指纹。

    最难守住，也最先被攻破。

</div>

## 雪崩效应

输入只改一个字符，输出大约有一半的比特会翻转——而且是哪一半完全无法预料。

![雪崩效应：输入只差一个字符，SHA-256 输出约一半比特翻转](../assets/figures/avalanche.svg){ .hc-fig }

<p class="hc-cap">"hello" 与 "hellp" 的 SHA-256：256 位里有 131 位不同</p>

```python
import hashlib

a = hashlib.sha256(b"hello").hexdigest()
b = hashlib.sha256(b"hellp").hexdigest()
diff = bin(int(a, 16) ^ int(b, 16)).count("1")
print(diff)   # 131，约占 256 位的一半
```

## 生日攻击：强度要打对折

一个班 23 个人，有两人同一天生日的概率就超过 50%。找碰撞也是同样的道理：不需要试遍所有可能。

<div class="hc-stats">
<div><b>n 位</b><span>输出长度</span></div>
<div><b>2<sup>n</sup></b><span>找原像的工作量</span></div>
<div><b>2<sup>n/2</sup></b><span>找碰撞的工作量</span></div>
</div>

所以 **128 位的 MD5 只有 64 位抗碰撞强度**，即使算法本身没有缺陷也不够用。要达到 128 位安全，输出至少 256 位。

## 三种内部构造

| 构造 | 思路 | 代表 |
| --- | --- | --- |
| **Merkle–Damgård** | 把消息切块，像链条一样逐块压缩 | MD5、SHA-1、[SHA-2](sha.md) |
| **海绵（Sponge）** | 先把消息"吸"进一个大状态，再"挤"出结果 | [SHA-3](sha3.md) |
| **树形** | 分块各自哈希，再两两合并，可并行 | [BLAKE3](blake.md) |

## 怎么选

| 算法 | 输出 | 状态 | 说明 |
| --- | --- | --- | --- |
| **SHA-256** | 256 位 | <span class="hc-tag ok">推荐</span> | 默认选择，到处都支持，有硬件加速 |
| **SHA-512** | 512 位 | <span class="hc-tag ok">推荐</span> | 没有 SHA 硬件指令的 64 位 CPU 上比 SHA-256 快 |
| **SHA3-256** | 256 位 | <span class="hc-tag ok">推荐</span> | 结构完全不同的"备胎"，无长度扩展问题 |
| **BLAKE2b** | 最长 512 位 | <span class="hc-tag ok">推荐</span> | 软件实现很快，自带密钥模式 |
| **BLAKE3** | 默认 256 位 | <span class="hc-tag ok">推荐</span> | 极快、可并行；尚不是 NIST 标准 |
| [SM3](../gm/sm3.md) | 256 位 | <span class="hc-tag ok">国密</span> | 国内合规场景使用 |
| [RIPEMD-160](ripemd.md) | 160 位 | <span class="hc-tag warn">遗留</span> | 只在比特币地址等老设计里出现 |
| [SHA-1](sha.md) | 160 位 | <span class="hc-tag bad">已破解</span> | 2017 年出现实际碰撞 |
| [MD5](md5.md) | 128 位 | <span class="hc-tag bad">已破解</span> | 笔记本上几秒就能造出碰撞 |

## 哈希用在哪

- **完整性校验**：下载文件后核对 SHA-256
- **数字签名**：先哈希，再对指纹签名（见 [数字签名](../signature/index.md)）
- **消息认证码**：[HMAC](../mac/hmac.md) 的底座
- **内容寻址**：Git 用哈希给每个对象命名
- **[Merkle 树](merkle.md)**：区块链、证书透明度
- **密钥派生**：[HKDF](../hybrid/hkdf.md)
- **承诺**：先公布指纹，之后再揭晓内容

!!! warning "两个常见误用"

    - **直接存口令**：`SHA-256(password)` 太快了，GPU 每秒能试上百亿次。请用专门的 [口令哈希](../kdf/password_hashing.md)。
    - **直接当 MAC**：`SHA-256(key + message)` 会被长度扩展攻击伪造。请用 [HMAC](../mac/hmac.md)。

!!! tip "最佳实践"

    - 新项目默认 `SHA-256`；想快选 `BLAKE2b` / `BLAKE3`；想要不同结构选 `SHA3-256`。
    - **MD5、SHA-1 不要再用于任何安全用途**。
    - 输出至少 256 位，不要随意截短。
    - 口令用 Argon2id，认证用 HMAC——哈希函数本身不是万能的。

下一步：[MD5](md5.md)
