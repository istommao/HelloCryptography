---
comments: true
---

# ML-DSA 与 FN-DSA

!!! abstract "一句话"

    **ML-DSA 是后量子时代的通用数字签名**（FIPS 204，原名 CRYSTALS-Dilithium）。FN-DSA（Falcon）签名更小但更难实现。通用场景默认选 `ML-DSA-65`。

## 后量子签名三兄弟

<div class="grid cards" markdown>

-   :material-file-sign:{ .lg .middle } **ML-DSA** <span class="hc-tag ok">默认</span>

    ---

    基于格（Module-LWE）。速度快、实现简单，签名约 2~5 KB。

-   :material-feather:{ .lg .middle } **FN-DSA** <span class="hc-tag new">推进中</span>

    ---

    基于 NTRU 格。签名不到 1 KB，但实现难度高。

-   :material-pound:{ .lg .middle } **SLH-DSA** <span class="hc-tag ok">最保守</span>

    ---

    只依赖哈希函数。签名 8~50 KB，见 [哈希签名](hash_based.md)。

</div>

## ML-DSA 怎么工作

思路和 Schnorr 签名（Ed25519 的祖先）一脉相承：**承诺 → 挑战 → 响应**，只是把椭圆曲线换成了 [格](lattice.md)。

多出来的关键一步叫 **Fiat–Shamir with Aborts**（带中止的 Fiat–Shamir）：

```mermaid
flowchart TD
    A["选一个随机掩码 y"] --> B["计算承诺 w = A·y"]
    B --> C["挑战 c = Hash 消息与 w"]
    C --> D["响应 z = y + c·s<br/>s 是私钥"]
    D --> E{"z 会不会<br/>泄露私钥的形状？"}
    E -->|"会"| A
    E -->|"不会"| F["输出签名 c 和 z"]
```

一句话直觉：**如果这次的响应可能暴露私钥的蛛丝马迹，就扔掉重来**。平均重试几次就能成功，使用者完全无感。

## 三档参数

| 参数集 | 安全类别 | 公钥 | 签名 |
| --- | :---: | ---: | ---: |
| ML-DSA-44 | 2 | 1312 B | 2420 B |
| **ML-DSA-65** <span class="hc-tag ok">默认</span> | 3 | 1952 B | 3309 B |
| ML-DSA-87 | 5 | 2592 B | 4627 B |

## FN-DSA（Falcon）：小而难

- **优点**：Falcon-512 公钥约 897 字节、签名约 666 字节，是格签名里最紧凑的。
- **难点**：签名时要做 **浮点数高斯采样**，很难写成常数时间，容易引入 [侧信道](../best_practice/side_channel.md) 漏洞。
- **定位**：验签方多、签名方少且受控的场景，例如证书链；标准编号为 FIPS 206，仍在推进中。

## 尺寸对比

| 算法 | 类型 | 公钥 | 签名 | 特点 |
| --- | --- | ---: | ---: | --- |
| Ed25519 | 椭圆曲线 | 32 B | 64 B | <span class="hc-tag bad">量子下可破</span> |
| ML-DSA-65 | 格 | 1952 B | 3309 B | <span class="hc-tag ok">通用首选</span> |
| FN-DSA-512 | 格 | 897 B | ≈ 666 B | <span class="hc-tag new">小但难实现</span> |
| SLH-DSA-128s | 哈希 | 32 B | 7856 B | <span class="hc-tag ok">最保守，签名慢</span> |

<div class="hc-stats">
<div><b>64 B</b><span>Ed25519 签名</span></div>
<div><b>3309 B</b><span>ML-DSA-65 签名</span></div>
<div><b>≈ 52×</b><span>体积增长</span></div>
</div>

## 对证书和 TLS 的影响

一次 TLS 握手里有好几个签名和公钥（证书链、握手签名、证书透明度凭证）。

- 全部换成 ML-DSA，握手会 **多出十几 KB**，慢网络下延迟明显。
- 所以业界的节奏是：**先迁移密钥交换（[ML-KEM](ml_kem.md)），签名稍后**。
- 同时在探索给证书"瘦身"的新设计，例如 Merkle Tree Certificates。

## 代码

=== "Python"

    ```python
    from cryptography.exceptions import InvalidSignature
    from cryptography.hazmat.primitives.asymmetric.mldsa import MLDSA65PrivateKey

    private_key = MLDSA65PrivateKey.generate()
    public_key = private_key.public_key()

    message = b"Hello Cryptography"
    signature = private_key.sign(message)

    public_key.verify(signature, message)      # 通过则无事发生
    print(len(public_key.public_bytes_raw()), len(signature))   # 1952 3309

    try:
        public_key.verify(signature, b"Hello Cryptography!")
    except InvalidSignature:
        print("消息被改动，验签失败")
    ```

=== "OpenSSL"

    ```bash
    # 需要 OpenSSL 3.5 以上
    openssl genpkey -algorithm ML-DSA-65 -out mldsa.pem
    openssl pkey -in mldsa.pem -pubout -out mldsa.pub

    openssl pkeyutl -sign   -inkey mldsa.pem -in msg.txt -out msg.sig
    openssl pkeyutl -verify -pubin -inkey mldsa.pub -in msg.txt -sigfile msg.sig
    ```

Python 示例需要较新版本的 `cryptography`（本书用 51 实测）。

!!! warning "常见坑"

    - **用了标准化之前的 Dilithium**：与最终的 ML-DSA 不兼容。
    - **自己实现 FN-DSA**：浮点采样极易出侧信道问题，只用经过审计的实现。
    - **忽略尺寸**：把签名塞进二维码、区块链交易、UDP 单包之前先算一算放不放得下。

!!! tip "最佳实践"

    - 通用场景默认 **ML-DSA-65**；最高等级选 ML-DSA-87。
    - 过渡期可用 **混合（复合）签名**：Ed25519 / ECDSA + ML-DSA，两个都验过才算通过。
    - 固件、根证书等"签一次用几十年"的场景，考虑更保守的 [SLH-DSA 或 LMS](hash_based.md)。
    - 签名迁移没有"先存后解"那么急，但证书体系更换周期长，**现在就要开始规划**。

下一步：[哈希签名 (SLH-DSA)](hash_based.md)
