---
comments: true
---

# ML-KEM (Kyber)

!!! abstract "一句话"

    **ML-KEM 是后量子时代的"密钥交换"标准**（FIPS 203，原名 CRYSTALS-Kyber）。默认选 `ML-KEM-768`，并和 X25519 混合使用。

## KEM：换一种方式协商密钥

DH 是双方"各出一半"。KEM（Key Encapsulation Mechanism，密钥封装机制）则是 **一方把密钥装进保险箱寄给另一方**。

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over B: KeyGen 生成 公钥 ek 和 私钥 dk
    B->>A: 公钥 ek
    Note over A: Encaps 用 ek 得到 共享密钥 K 和 密文 c
    A->>B: 密文 c
    Note over B: Decaps 用 dk 和 c 还原出 K
    Note over A,B: 双方得到相同的 32 字节共享密钥 K
```

| 操作 | 谁来做 | 输入 | 输出 |
| --- | --- | --- | --- |
| KeyGen | 接收方 | 随机数 | 封装密钥 ek（公钥）、解封装密钥 dk（私钥） |
| Encaps | 发送方 | ek | 共享密钥 K、密文 c |
| Decaps | 接收方 | dk、c | 共享密钥 K |

共享密钥 K 接下来交给 [HKDF](../hybrid/hkdf.md) 派生会话密钥，再用 [AEAD](../symmetric/aead.md) 加密数据。

## 三档参数

| 参数集 | 安全类别 | 大致相当于 | 公钥 | 密文 | 共享密钥 |
| --- | :---: | --- | ---: | ---: | ---: |
| ML-KEM-512 | 1 | AES-128 | 800 B | 768 B | 32 B |
| **ML-KEM-768** <span class="hc-tag ok">默认</span> | 3 | AES-192 | 1184 B | 1088 B | 32 B |
| ML-KEM-1024 | 5 | AES-256 | 1568 B | 1568 B | 32 B |

底层是 [Module-LWE](lattice.md)：名字里的 768 = 3 个多项式 × 每个 256 个系数。

## 快，但是大

<div class="hc-stats">
<div><b>32 B</b><span>X25519 公钥</span></div>
<div><b>1184 B</b><span>ML-KEM-768 公钥</span></div>
<div><b>1088 B</b><span>ML-KEM-768 密文</span></div>
<div><b>≈ 37×</b><span>体积增长</span></div>
</div>

- **速度**：密钥生成、封装、解封装都很快，通常不慢于 X25519。
- **尺寸**：一次握手多出约 2 KB。对网页无感，对物联网小包协议需要评估。

## 混合模式：X25519MLKEM768

新算法还年轻，所以今天的主流做法是 **两把锁一起上**：

```mermaid
flowchart LR
    X["X25519<br/>经典 ECDH"] -->|"共享密钥 1"| K
    M["ML-KEM-768<br/>后量子 KEM"] -->|"共享密钥 2"| K
    K(["拼接后送入 KDF"]) --> S["会话密钥"]
```

只要 **其中任何一个** 没被攻破，会话密钥就是安全的：

- ML-KEM 将来发现漏洞 → 还有 X25519 兜底；
- 量子计算机出现 → 还有 ML-KEM 兜底。

## 已经在哪里用了

<div class="grid cards" markdown>

-   :material-web:{ .lg .middle } **浏览器与 CDN**

    ---

    Chrome、Firefox 等主流浏览器与 Cloudflare 已默认在 [TLS 1.3](../protocols/tls.md) 中启用 `X25519MLKEM768`。

-   :material-server-security:{ .lg .middle } **OpenSSL 3.5+**

    ---

    原生支持 ML-KEM、ML-DSA、SLH-DSA，TLS 默认提供混合密钥交换。

-   :material-language-go:{ .lg .middle } **Go 1.24+**

    ---

    标准库新增 `crypto/mlkem`，`crypto/tls` 默认启用混合密钥交换。

-   :material-console:{ .lg .middle } **OpenSSH 10**

    ---

    默认密钥交换改为 `mlkem768x25519-sha256`。

-   :material-message-lock:{ .lg .middle } **Signal**

    ---

    PQXDH 协议在初始握手里加入后量子 KEM，详见 [端到端加密](../protocols/e2ee.md)。

-   :material-apple:{ .lg .middle } **iMessage**

    ---

    PQ3 协议在建立会话和后续换钥时都使用后量子 KEM。

</div>

想亲眼看看？用较新的 OpenSSL 连一个支持的网站：

```bash
openssl s_client -connect cloudflare.com:443 -brief </dev/null
# ...
# Negotiated TLS1.3 group: X25519MLKEM768
```

## 代码

=== "Python"

    ```python
    from cryptography.hazmat.primitives.asymmetric.mlkem import MLKEM768PrivateKey

    # Bob：生成密钥对，公开"封装密钥"
    bob_private = MLKEM768PrivateKey.generate()
    bob_public = bob_private.public_key()

    # Alice：用 Bob 的公钥封装，得到共享密钥 + 密文
    shared_alice, ciphertext = bob_public.encapsulate()

    # Bob：用私钥解封装，得到同一个共享密钥
    shared_bob = bob_private.decapsulate(ciphertext)

    assert shared_alice == shared_bob
    print(len(bob_public.public_bytes_raw()), len(ciphertext), len(shared_bob))
    # 1184 1088 32
    ```

=== "Golang"

    ```go
    package main

    import (
        "bytes"
        "crypto/mlkem"
        "fmt"
    )

    func main() {
        // Bob：生成密钥对，把封装密钥（公钥）发给 Alice
        dk, _ := mlkem.GenerateKey768()
        ek := dk.EncapsulationKey().Bytes() // 1184 字节

        // Alice：用公钥"封装"，得到共享密钥和密文
        pub, _ := mlkem.NewEncapsulationKey768(ek)
        sharedA, ct := pub.Encapsulate() // ct 1088 字节

        // Bob：用私钥"解封装"，得到同一个共享密钥
        sharedB, _ := dk.Decapsulate(ct)

        fmt.Println(bytes.Equal(sharedA, sharedB)) // true
    }
    ```

Python 示例需要较新版本的 `cryptography`（本书用 51 实测），Go 示例需要 Go 1.24 以上。

!!! warning "常见坑"

    - **密文被改，解封装不会报错**：ML-KEM 会返回一个随机的"假密钥"（隐式拒绝）。后续 AEAD 解密失败才是出错信号。
    - **把 KEM 当公钥加密用**：KEM 只负责送出一把随机密钥，真正的数据要再用 AEAD 加密，完整做法见 [HPKE](../hybrid/hpke.md)。
    - **还在用标准化之前的 Kyber**：它和最终的 ML-KEM 不兼容，升级库版本。
    - **直接把共享密钥当会话密钥**：先过一遍 KDF，并把双方公钥、密文等上下文一起绑定进去。

!!! tip "最佳实践"

    - 默认选 **ML-KEM-768**；需要最高等级（如 CNSA 2.0）再选 ML-KEM-1024。
    - 与 X25519 **混合使用**，TLS 里就是 `X25519MLKEM768`。
    - 大多数人不需要直接调 ML-KEM：把 TLS 库、OpenSSH 升到新版本，它就自动生效了。
    - 临时密钥用完即弃，保持 [前向保密](../protocols/tls.md)。

下一步：[ML-DSA 与 FN-DSA](ml_dsa.md)
