---
comments: true
---

# 密钥派生与口令

!!! abstract "一句话"

    密钥派生函数（KDF，Key Derivation Function）把 **"一份秘密"加工成"合适的密钥"**。输入是高熵的随机秘密，用 `HKDF`；输入是人记的口令，用 `Argon2id`。两条路千万别走混。

## 为什么不能直接拿来当密钥

<div class="grid cards" markdown>

-   :material-blur:{ .lg .middle } **不够均匀**

    ---

    DH 密钥交换算出的共享秘密带有数学结构，并不是每一位都均匀随机。

-   :material-key-chain:{ .lg .middle } **不够多**

    ---

    一次握手只得到一份秘密，但加密、认证、两个方向……需要好几把密钥。

-   :material-form-textbox-password:{ .lg .middle } **不够强**

    ---

    人能记住的口令只有二三十位熵，直接当 256 位密钥用就是自欺欺人。

</div>

## 两类输入，两条路

```mermaid
flowchart TD
    Q{"手里的秘密是什么？"}
    Q -->|"高熵<br/>DH 共享秘密 / 随机主密钥"| H(["HKDF<br/>快，几次哈希"])
    Q -->|"低熵<br/>人记的口令"| A(["Argon2id / scrypt<br/>故意慢，吃内存"])
    H --> K1["加密密钥"]
    H --> K2["认证密钥"]
    H --> K3["更多子密钥"]
    A --> S["存进数据库的口令哈希"]
    A --> K4["由口令派生的加密密钥"]
```

| | 基于密钥的 KDF | 基于口令的 KDF |
| --- | --- | --- |
| 输入 | 已经足够随机的秘密 | 低熵口令 |
| 目标 | 提纯、扩展、分离用途 | 让每次猜测都很贵 |
| 速度 | 越快越好 | **越慢越好**（在可接受范围内） |
| 代表 | [HKDF](../hybrid/hkdf.md) | [Argon2id](password_hashing.md) |
| 用反了会怎样 | 白白浪费算力 | 口令被 GPU 秒破 |

## 域分离：一钥一用

同一把密钥用在两个地方，一处的弱点就可能连累另一处。正确做法是从主密钥 **派生** 出多把互不相关的子密钥，每把只做一件事。

派生时用不同的"标签"（`info`）来区分用途：

<div class="hc-blocks">
<span class="k">主密钥</span><span class="op">+</span><span>"v1 加密"</span><span class="op">→</span><span class="c">加密密钥</span>
</div>
<div class="hc-blocks">
<span class="k">主密钥</span><span class="op">+</span><span>"v1 认证"</span><span class="op">→</span><span class="c">认证密钥</span>
</div>
<div class="hc-blocks">
<span class="k">主密钥</span><span class="op">+</span><span>"v1 用户 42"</span><span class="op">→</span><span class="c">用户 42 的专属密钥</span>
</div>

- 标签不同 → 子密钥互相独立，泄露一把不影响其他。
- 标签里写上 **应用名、版本、用途**，将来升级算法也不会撞车。
- 只需要安全保管一把主密钥（见 [密钥管理](../best_practice/key_management.md)）。

## 怎么选

| 场景 | 方案 | 状态 |
| --- | --- | --- |
| 密钥交换后派生会话密钥 | [HKDF-SHA256](../hybrid/hkdf.md) | <span class="hc-tag ok">推荐</span> |
| 从主密钥派生多把子密钥 | HKDF，或 [BLAKE3](../hashing/blake.md) 的 `derive_key` | <span class="hc-tag ok">推荐</span> |
| 已在使用 SHA-3 的系统 | [KMAC / cSHAKE](../hashing/sha3.md) | <span class="hc-tag ok">推荐</span> |
| 存储用户口令 | [Argon2id](password_hashing.md) | <span class="hc-tag ok">推荐</span> |
| 口令 → 加密密钥（磁盘加密、密码管理器） | Argon2id / scrypt | <span class="hc-tag ok">推荐</span> |
| 需要 FIPS 合规的口令场景 | PBKDF2-HMAC-SHA256 | <span class="hc-tag warn">合规</span> |
| `SHA-256(秘密 + "标签")` 之类的自制方案 | — | <span class="hc-tag bad">别用</span> |

!!! question "口令既要登录验证，又要加密数据？"

    用 Argon2id 从口令算出一把主密钥，再用 HKDF 配不同标签派生出"验证用"和"加密用"两把子密钥。慢的事只做一次，后面都是快的。

!!! tip "最佳实践"

    - 先判断输入是 **高熵秘密** 还是 **口令**，再选 KDF。
    - DH / ECDH 的输出 **必须过 KDF**，不能直接当密钥。
    - 一把密钥只做一件事；多用途就派生，标签写清楚。
    - 不要自己发明"哈希拼接"式的派生方案。

下一步：[HKDF](../hybrid/hkdf.md)
