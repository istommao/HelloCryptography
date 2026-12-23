---
comments: true
---

# SM2

!!! abstract "一句话"

    **SM2 是国密的椭圆曲线公钥算法。** <span class="hc-tag new">合规场景</span> 一套标准包含签名、密钥交换、公钥加密三种功能，安全强度约 128 位，与 ECDSA / ECDH 同级。

## 一条曲线，三种用法

SM2 建立在一条 256 位素数域的 [椭圆曲线](../asymmetric/ecc.md) 上。和 NIST P-256 一样，它的安全性来自椭圆曲线离散对数难题。

<div class="grid cards" markdown>

-   :material-draw-pen:{ .lg .middle } **数字签名**

    ---

    私钥签名、公钥验签。对应国际上的 ECDSA。

-   :material-swap-horizontal:{ .lg .middle } **密钥交换**

    ---

    双方协商出共享密钥，并同时确认对方身份。对应 ECDH 一类协议。

-   :material-email-lock:{ .lg .middle } **公钥加密**

    ---

    用对方公钥加密一小段数据（通常是对称密钥）。对应 ECIES。

</div>

<div class="hc-stats">
<div><b>256</b><span>位私钥</span></div>
<div><b>64</b><span>字节签名（r, s）</span></div>
<div><b>≈128</b><span>位安全强度</span></div>
<div><b>RSA-3072</b><span>大致相当的强度</span></div>
</div>

## 签名：多了一个"用户标识"

SM2 签名与 ECDSA 最明显的区别：**先把签名者的身份信息揉进摘要里**。

```mermaid
flowchart LR
    ID["用户标识 ID"] --> Z(["SM3"])
    PUB["曲线参数 + 签名者公钥"] --> Z
    Z --> ZA["Z 值"]
    ZA --> H(["SM3"])
    M["消息 M"] --> H
    H --> E["摘要 e"]
    E --> S(["SM2 签名运算"])
    D["私钥 d + 随机数 k"] --> S
    S --> SIG["签名 r, s"]
```

<ol class="hc-steps">
<li>用 SM3 对"用户标识 ID、曲线参数、公钥"计算出 <b>Z 值</b>。</li>
<li>把 Z 值拼在消息前面，再做一次 SM3，得到摘要 e。</li>
<li>用私钥 d 和一次性随机数 k 对 e 签名，得到 (r, s)。</li>
</ol>

!!! info "默认 ID"

    没有特别约定时，ID 取默认值 `1234567812345678`。签名方和验签方的 ID **必须一致**，否则验签失败：这是对接时最常见的问题。

## 与 ECDSA 的不同

| | SM2 | ECDSA（P-256） |
| --- | --- | --- |
| 曲线 | SM2 推荐曲线 | NIST P-256 |
| 哈希 | [SM3](sm3.md) | SHA-256 |
| 签名前处理 | 先算 Z 值（含 ID 和公钥） | 直接对消息做哈希 |
| 签名公式 | 自己的一套 | 自己的一套，**两者不能互相验签** |
| 随机数 k | 每次必须随机且保密 | 同样如此 |
| 公钥加密 | 标准自带 | 需另用 ECIES |
| 抗量子 | ❌ | ❌ |

## 公钥加密：密文的三段结构

SM2 加密的输出由三部分组成：

<div class="hc-blocks">
<span class="k">C1<br/>临时公钥点</span><span class="x">C3<br/>SM3 校验值 32 字节</span><span class="c">C2<br/>密文，与明文等长</span>
</div>

- **C1**：加密方临时生成的一个曲线点，接收方用它和自己的私钥算出共享秘密。
- **C2**：明文与"由共享秘密派生的密钥流"异或的结果。
- **C3**：校验值，解密时用来检查数据是否被改动。

!!! warning "对接时的两个坑"

    - **顺序**：现行标准是 `C1‖C3‖C2`，早期实现是 `C1‖C2‖C3`。
    - **编码**：有的库输出原始字节拼接，有的（如 OpenSSL）输出 ASN.1 DER 结构。

    两边不一致就解不开，联调前先确认。

## 代码

OpenSSL（3.0 及以上）内置了 SM2。先确认支持情况：

```bash
openssl list -public-key-algorithms | grep -i sm2
```

=== "签名与验签"

    ```bash
    # 1. 生成 SM2 私钥，并导出公钥
    openssl genpkey -algorithm SM2 -out sm2_key.pem
    openssl pkey -in sm2_key.pem -pubout -out sm2_pub.pem

    # 2. 签名（杂凑算法用 SM3，显式写出默认 ID）
    echo -n "Hello Cryptography" > msg.txt
    openssl dgst -sm3 -sign sm2_key.pem \
        -sigopt distid:1234567812345678 -out msg.sig msg.txt

    # 3. 验签，成功输出 Verified OK
    openssl dgst -sm3 -verify sm2_pub.pem \
        -sigopt distid:1234567812345678 -signature msg.sig msg.txt
    ```

    OpenSSL 4.0 之前不写 `distid` 时用的是 **空 ID**，4.0 起才默认 `1234567812345678`。显式写出来，才能和 GmSSL、铜锁等实现互通。

=== "指定用户标识 ID"

    ```bash
    # 签名时显式指定 ID
    openssl pkeyutl -sign -rawin -digest sm3 -in msg.txt \
        -inkey sm2_key.pem -pkeyopt distid:1234567812345678 -out msg.sig

    # 验签时使用相同的 ID
    openssl pkeyutl -verify -rawin -digest sm3 -in msg.txt \
        -pubin -inkey sm2_pub.pem -pkeyopt distid:1234567812345678 -sigfile msg.sig
    ```

=== "公钥加密"

    ```bash
    # 用公钥加密（输出为 ASN.1 DER 格式）
    openssl pkeyutl -encrypt -pubin -inkey sm2_pub.pem -in msg.txt -out msg.enc

    # 用私钥解密
    openssl pkeyutl -decrypt -inkey sm2_key.pem -in msg.enc
    ```

!!! danger "千万别这么做"

    - **重复使用或泄露随机数 k**：和 ECDSA 一样，k 重复一次，私钥就能被直接算出来。
    - **用 SM2 直接加密大文件**：公钥加密又慢又有长度限制。正确做法是"数字信封"：SM2 加密一把随机的 SM4 密钥，SM4 加密数据。
    - **自己实现曲线运算**：很容易引入侧信道和边界条件漏洞。

!!! tip "最佳实践"

    - 使用成熟库（OpenSSL、GmSSL、铜锁，或通过认证的密码模块）。
    - 联调清单：ID 是否一致、密文是 `C1C3C2` 还是 `C1C2C3`、签名与密文是原始拼接还是 DER 编码、公钥是否带 `04` 前缀。
    - 加密数据走"SM2 + SM4"的 [混合加密](../hybrid/index.md) 思路。
    - SM2 与所有椭圆曲线算法一样不抗量子，长期保密的数据要关注 [后量子迁移](../pqc/index.md)。

下一步：[SM3](sm3.md)
