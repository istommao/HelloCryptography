---
comments: true
---

# SHA-3 (Keccak)

!!! abstract "一句话"

    SHA-3 是 NIST 通过公开竞赛选出的新一代哈希标准，**内部结构（海绵）与 SHA-2 完全不同**。它不是来取代 SHA-2 的，而是一个结构独立的备份，外加"想要多长输出就给多长"的新能力。

## 为什么要有 SHA-3

MD5 和 SHA-1 相继倒下，而 SHA-2 和它们是"同一个家族的结构"。万一哪天 SHA-2 也出问题怎么办？

<ul class="hc-timeline">
<li><b>2007</b> NIST 发起 SHA-3 公开竞赛，全球征集方案</li>
<li><b>2012</b> Keccak 从 5 个决赛算法中胜出</li>
<li><b>2015</b> 正式成为标准 FIPS 202</li>
<li class="new"><b>2024</b> 后量子标准 ML-KEM、ML-DSA 内部大量使用 SHAKE</li>
</ul>

Keccak 的设计者之一 Joan Daemen，也是 [AES](../symmetric/aes.md) 的设计者之一。

## 海绵结构

想象一块海绵：先把水 **吸** 进去，再按需要 **挤** 出来。

![海绵结构：先吸收消息块，再挤出任意长度输出](../assets/figures/sponge.svg){ .hc-fig }

<p class="hc-cap">状态分成两部分：速率 r 与外界交换数据，容量 c 永不外露</p>

<ol class="hc-steps">
<li><b>吸收</b>：每次取一块消息，异或进状态的 <code>r</code> 部分，然后用置换函数 <code>f</code> 把整个状态搅匀。</li>
<li><b>挤出</b>：从 <code>r</code> 部分读出一段作为输出；不够长就再搅一次、再读一段。</li>
</ol>

- 整个状态固定为 **1600 位**，`r + c = 1600`。
- **容量 `c` 决定安全强度**：`c` 越大越安全，但每轮吸收的数据越少、速度越慢。
- 输出只来自 `r`，`c` 始终藏在内部——所以 **天然没有长度扩展攻击**。

## 家族成员

| 函数 | 输出长度 | 容量 c | 抗碰撞强度 | 用途 |
| --- | :---: | :---: | :---: | --- |
| SHA3-224 | 224 位 | 448 | 112 位 | 很少用 |
| **SHA3-256** | 256 位 | 512 | 128 位 | SHA-256 的对位替代 |
| SHA3-384 | 384 位 | 768 | 192 位 | 高安全等级 |
| SHA3-512 | 512 位 | 1024 | 256 位 | 高安全等级 |
| **SHAKE128** | 任意 | 256 | 最高 128 位 | 可扩展输出函数 XOF |
| **SHAKE256** | 任意 | 512 | 最高 256 位 | 可扩展输出函数 XOF |

!!! info "XOF：可扩展输出函数"

    SHAKE 可以输出 **任意长度**：要 16 字节给 16 字节，要 1 MB 给 1 MB。

    适合做密钥派生、生成掩码、从种子展开出大量伪随机数据。

### 衍生函数

基于同一个置换，NIST 又标准化了一批"带功能"的函数（SP 800-185）：

| 函数 | 作用 |
| --- | --- |
| cSHAKE | 带"定制字符串"的 SHAKE，用于域分离 |
| KMAC | 带密钥的 MAC，见 [Poly1305 / CMAC / KMAC](../mac/others.md) |
| TupleHash | 对"多个字段"做无歧义的哈希 |
| ParallelHash | 可并行处理大数据 |

此外，Keccak 团队还设计了轮数减半的高速版本 TurboSHAKE / KangarooTwelve（RFC 9861）。它们是 IRTF 的信息性文档，**不是 NIST 标准**，有合规要求时别选。

## 和 SHA-2 怎么选

| | SHA-2 | SHA-3 |
| --- | --- | --- |
| 结构 | Merkle–Damgård | 海绵 |
| 长度扩展攻击 | SHA-256 / SHA-512 受影响 | 免疫 |
| 软件速度 | 快，且普遍有硬件指令 | 通常慢一些 |
| 硬件实现 | 好 | 很好，电路简洁 |
| 可变长输出 | 无 | SHAKE |
| 普及度 | 无处不在 | 逐步增加 |

**什么时候选 SHA-3：**

- 需要任意长度输出（XOF）
- 想要一个和 SHA-2 结构无关的算法做"双保险"
- 协议本身指定（后量子算法 [ML-KEM](../pqc/ml_kem.md)、[ML-DSA](../pqc/ml_dsa.md)）
- 想直接拿哈希当 MAC 用（KMAC），不想套 HMAC

其余情况，继续用 SHA-256 完全没问题。

!!! warning "以太坊的 Keccak-256 ≠ SHA3-256"

    以太坊采用的是标准化 **之前** 的 Keccak 版本，填充规则和最终的 FIPS 202 不同。两者对同一输入给出不同结果，别混用。

## 代码

=== "Python"

    ```python
    import hashlib

    msg = b"Hello Cryptography"
    print(hashlib.sha3_256(msg).hexdigest())
    # d2ed4e858ac1e23ffe6c550bf30a29f679bbcd0bcd023c4726f25e60669aa449

    # SHAKE256：参数是想要的输出字节数
    print(hashlib.shake_256(msg).hexdigest(64))
    ```

=== "JavaScript"

    ```js
    import { createHash } from "node:crypto";

    const msg = "Hello Cryptography";
    console.log(createHash("sha3-256").update(msg).digest("hex"));

    // SHAKE256：通过 outputLength 指定输出字节数
    console.log(createHash("shake256", { outputLength: 64 }).update(msg).digest("hex"));
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/sha3" // Go 1.24+ 进入标准库
        "fmt"
    )

    func main() {
        msg := []byte("Hello Cryptography")
        fmt.Printf("%x\n", sha3.Sum256(msg))

        // SHAKE256：想要多长读多长
        out := make([]byte, 64)
        h := sha3.NewSHAKE256()
        h.Write(msg)
        h.Read(out)
        fmt.Printf("%x\n", out)
    }
    ```

!!! tip "最佳实践"

    - SHA-3 与 SHA-2 **都安全**，按需求选，不必为了"新"而迁移。
    - 需要变长输出时用 SHAKE256，不要自己拿 SHA-256 循环拼接。
    - 同一个 SHAKE 用在多个用途时，用 cSHAKE 的定制字符串做域分离。
    - 和区块链打交道时，先确认对方说的是 Keccak-256 还是 SHA3-256。

下一步：[BLAKE2 / BLAKE3](blake.md)
