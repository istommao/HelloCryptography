---
comments: true
---

# 哈希签名 (SLH-DSA)

!!! abstract "一句话"

    **只靠哈希函数就能做数字签名。** 不依赖任何新的数学难题，所以它是最保守的后量子签名；代价是签名很大。标准是 FIPS 205 的 `SLH-DSA`。

## 为什么说它"最保守"

- 格、编码这些难题还年轻，将来可能出现新攻击。
- 哈希函数被研究了几十年，量子计算机对它也只有开平方级别的加速。
- 只要 **SHA-2 / SHA-3 还安全，哈希签名就安全**。

## Lamport 一次性签名

1979 年 Lamport 提出的方案，简单到可以口述：

```mermaid
flowchart LR
    SK["私钥<br/>256 对随机数 (s0, s1)"] -->|"逐个哈希"| PK["公钥<br/>256 对哈希值"]
    M["消息的哈希<br/>1 0 1 1 …"] --> SIG
    SK --> SIG["签名<br/>第 i 位是 0 就公开 s0<br/>是 1 就公开 s1"]
    SIG -->|"哈希后与公钥比对"| V["验证通过 ✅"]
```

以消息哈希的前 4 位 `1 0 1 1` 为例：

| 第 i 位 | 比特 | 签名里公开 | 继续保密 |
| :---: | :---: | :---: | :---: |
| 1 | 1 | 第 1 对的 s1 | s0 |
| 2 | 0 | 第 2 对的 s0 | s1 |
| 3 | 1 | 第 3 对的 s1 | s0 |
| 4 | 1 | 第 4 对的 s1 | s0 |

伪造签名需要从哈希值反推出原像——这正是哈希函数保证做不到的事。

=== "Python"

    ```python
    import hashlib, secrets

    H = lambda b: hashlib.sha256(b).digest()

    # 密钥生成：256 个比特位 × 2 个秘密；公钥是它们的哈希
    sk = [[secrets.token_bytes(32), secrets.token_bytes(32)] for _ in range(256)]
    pk = [[H(a), H(b)] for a, b in sk]

    def bits(msg):
        d = int.from_bytes(H(msg), "big")
        return [(d >> i) & 1 for i in range(256)]

    def sign(msg):                       # 每一位揭示对应的那个秘密
        return [sk[i][bit] for i, bit in enumerate(bits(msg))]

    def verify(msg, sig):                # 哈希一下，和公钥对上即可
        return all(H(sig[i]) == pk[i][bit] for i, bit in enumerate(bits(msg)))

    sig = sign(b"Hello Cryptography")
    print(verify(b"Hello Cryptography", sig))    # True
    print(verify(b"Hello Cryptography!", sig))   # False
    print(len(sig) * 32, "字节的签名")            # 8192
    ```

!!! danger "一把钥匙只能签一次"

    每签一条消息就公开一半秘密。同一把私钥签两条不同的消息，攻击者就能拼凑出别的合法签名。上面的代码仅供学习。

## 从"签一次"到"签很多次"

办法：一次生成很多把一次性密钥，用 [Merkle 树](../hashing/merkle.md) 把它们的公钥聚合成 **一个根**。

```mermaid
flowchart TD
    R["树根 = 长期公钥"] --> N1["H12"]
    R --> N2["H34"]
    N1 --> L1["一次性公钥 1"]
    N1 --> L2["一次性公钥 2"]
    N2 --> L3["一次性公钥 3"]
    N2 --> L4["一次性公钥 4"]
```

每次签名 = 一次性签名 + 这把钥匙到树根的 **认证路径**。验证者只需要知道树根。

## 有状态 vs 无状态

<div class="grid cards" markdown>

-   :material-counter:{ .lg .middle } **有状态：LMS / XMSS**

    ---

    必须记住"用到第几把钥匙了"。签名小（约 1~3 KB）、速度快。

    标准：RFC 8554、RFC 8391、NIST SP 800-208。

-   :material-infinity:{ .lg .middle } **无状态：SLH-DSA**

    ---

    用超大的多层树 + 随机选叶子，不需要记状态。签名大、签名慢。

    标准：FIPS 205（原名 SPHINCS+）。

</div>

!!! danger "有状态方案：状态绝不能复用"

    虚拟机快照回滚、备份恢复、多机共用同一把私钥，都可能让同一把一次性钥匙被用两次——安全性直接归零。LMS / XMSS 的私钥应当放在 HSM 里，由硬件管理计数器。

## SLH-DSA 参数一览

名字里的 `s` = small（签名小、签名慢），`f` = fast（签名快、签名大）。

| 参数集 | 安全类别 | 公钥 | 签名 |
| --- | :---: | ---: | ---: |
| SLH-DSA-128s | 1 | 32 B | 7856 B |
| SLH-DSA-128f | 1 | 32 B | 17088 B |
| SLH-DSA-256s | 5 | 64 B | 29792 B |
| SLH-DSA-256f | 5 | 64 B | 49856 B |

每档都有 SHA-2 和 SHAKE 两种哈希可选。验签比较快，签名则比 ML-DSA 慢得多。

## 怎么选

| 方案 | 签名大小 | 需要管理状态 | 适合 |
| --- | --- | :---: | --- |
| [ML-DSA](ml_dsa.md) | 2~5 KB | 否 | 通用场景，默认选择 |
| LMS / XMSS | 1~3 KB | **是** | 固件 / 启动链签名，签名次数可预估，有 HSM |
| SLH-DSA | 8~50 KB | 否 | 根 CA、长期归档、对格心存疑虑时的"保险" |

!!! tip "最佳实践"

    - 日常签名用 ML-DSA；**"签得少、要管几十年"** 的场景考虑哈希签名。
    - 固件签名：有 HSM 管状态选 **LMS / XMSS**（CNSA 2.0 的指定方案），否则选 SLH-DSA。
    - 永远不要导出、复制或回滚有状态签名的私钥。
    - 选 SLH-DSA 时先确认协议能容纳几十 KB 的签名。

下一步：[迁移路线](migration.md)
