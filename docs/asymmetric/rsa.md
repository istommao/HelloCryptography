---
comments: true
---

# RSA

!!! abstract "一句话"

    **RSA 是第一个实用的公钥算法，建立在"大数相乘容易、分解困难"之上。** 它至今无处不在，但又慢又大——新系统优先选椭圆曲线，RSA 主要为兼容而留。

## 一点历史

<ul class="hc-timeline">
<li><b>1973</b> 英国 GCHQ 的 Clifford Cocks 秘密发现了同样的方法，直到 1997 年才解密公开</li>
<li><b>1977</b> MIT 的 Rivest、Shamir、Adleman 公开发表，算法以三人姓氏首字母命名</li>
<li class="bad"><b>1998</b> Bleichenbacher 攻击：PKCS#1 v1.5 加密填充可被"试探"破解</li>
<li class="bad"><b>2017</b> ROBOT：同一个攻击在众多 TLS 服务器上重现</li>
<li><b>2020</b> 公开分解纪录 RSA-250（829 位）</li>
<li><b>2026</b> 纪录接连刷新，推进到 896 位（RSA-896）</li>
</ul>

## 核心思想

两个大素数相乘很快，但只给你乘积、让你找回那两个素数，就极其困难。

<div class="hc-blocks">
<span class="k">p</span><span class="op">×</span><span class="k">q</span><span class="op">=</span><span class="c">n</span><span class="op">容易</span>
</div>
<div class="hc-blocks">
<span class="c">n</span><span class="op">→</span><span class="x">p , q ?</span><span class="op">极难</span>
</div>

`n` 公开，`p`、`q` 保密。谁知道 `p` 和 `q`，谁就能算出私钥。

## 用小数字走一遍

```mermaid
flowchart TD
    A["选两个素数<br/>p = 61，q = 53"] --> B["n = p × q = 3233<br/>φ = 60 × 52 = 3120"]
    B --> C["选公钥指数 e = 17"]
    C --> D["算私钥指数 d = 2753<br/>满足 e × d mod φ = 1"]
    D --> E["公钥：n 和 e"]
    D --> F["私钥：d"]
```

加密和解密都只是一次 **模幂运算**：

| 步骤 | 公式 | 例子（m = 65） |
| --- | --- | --- |
| 加密 | $c = m^{e} \bmod n$ | $65^{17} \bmod 3233 = 2790$ |
| 解密 | $m = c^{d} \bmod n$ | $2790^{2753} \bmod 3233 = 65$ |

=== "Python"

    ```python
    p, q = 61, 53
    n = p * q                  # 3233，公开
    phi = (p - 1) * (q - 1)    # 3120，保密
    e = 17                     # 公钥指数，与 phi 互素
    d = pow(e, -1, phi)        # 2753，私钥指数：e·d ≡ 1 (mod phi)

    m = 65
    c = pow(m, e, n)           # 加密：2790
    assert pow(c, d, n) == m   # 解密：65
    ```

签名则反过来：用私钥 `d` 算、用公钥 `e` 验。

## "教科书 RSA"不能直接用

上面这个裸算法有两个致命问题：

<div class="grid cards" markdown>

-   :material-content-copy:{ .lg .middle } **确定性**

    ---

    同样的明文永远得到同样的密文。攻击者可以把猜测的明文加密后直接比对。

-   :material-puzzle-edit:{ .lg .middle } **可塑性**

    ---

    密文乘以 $2^{e}$，解密结果就变成原来的 2 倍。不知道明文，也能"定向篡改"。

</div>

解决办法是 **填充（padding）**：运算之前，先把消息和随机数按规则混合。

| 用途 | 该用 | 别用 |
| --- | --- | --- |
| 加密 | **OAEP** <span class="hc-tag ok">推荐</span> | PKCS#1 v1.5 加密 <span class="hc-tag bad">有攻击</span> |
| 签名 | **PSS** <span class="hc-tag ok">推荐</span> | PKCS#1 v1.5 签名 <span class="hc-tag warn">遗留</span> |

!!! danger "千万别这么做"

    - 不加填充直接 `pow(m, e, n)`。
    - 新系统里使用 PKCS#1 v1.5 **加密**：服务器只要泄露"填充对不对"这一个比特，攻击者就能一步步解出明文。

## 密钥多长才够

| 密钥长度 | 安全强度 | 状态 |
| --- | --- | --- |
| 1024 位 | 约 80 位 | <span class="hc-tag bad">已淘汰</span> |
| 2048 位 | 约 112 位 | <span class="hc-tag warn">最低要求</span> |
| 3072 位 | 约 128 位 | <span class="hc-tag ok">推荐</span> |
| 4096 位 | 更高 | <span class="hc-tag ok">可用</span>，但明显更慢 |

公钥指数 `e` 固定用 **65537**，不要自己发明。

## 为什么说它"又慢又大"

达到同样的约 128 位安全强度：

<div class="hc-stats">
<div><b>384 B</b><span>RSA-3072 公钥</span></div>
<div><b>384 B</b><span>RSA-3072 签名</span></div>
<div><b>32 B</b><span>Ed25519 公钥</span></div>
<div><b>64 B</b><span>Ed25519 签名</span></div>
</div>

- 生成密钥要找大素数，慢。
- 私钥运算（签名、解密）比椭圆曲线慢很多；只有验签比较快。
- 密钥长度每提升一档，速度都会明显下降。

## 代码

=== "Python"

    ```python
    from cryptography.hazmat.primitives import hashes
    from cryptography.hazmat.primitives.asymmetric import padding, rsa

    private_key = rsa.generate_private_key(public_exponent=65537, key_size=3072)
    public_key = private_key.public_key()

    # 签名：RSA-PSS
    pss = padding.PSS(mgf=padding.MGF1(hashes.SHA256()),
                      salt_length=padding.PSS.DIGEST_LENGTH)
    sig = private_key.sign(b"Hello Cryptography", pss, hashes.SHA256())
    public_key.verify(sig, b"Hello Cryptography", pss, hashes.SHA256())  # 失败抛 InvalidSignature

    # 加密：RSA-OAEP（只适合加密很短的数据，比如一把对称密钥）
    oaep = padding.OAEP(mgf=padding.MGF1(hashes.SHA256()),
                        algorithm=hashes.SHA256(), label=None)
    ct = public_key.encrypt(b"a 32-byte session key ...", oaep)
    assert private_key.decrypt(ct, oaep) == b"a 32-byte session key ..."
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto"
        "crypto/rand"
        "crypto/rsa"
        "crypto/sha256"
        "fmt"
    )

    func main() {
        priv, _ := rsa.GenerateKey(rand.Reader, 3072)
        pub := &priv.PublicKey

        // 签名：RSA-PSS
        digest := sha256.Sum256([]byte("Hello Cryptography"))
        sig, _ := rsa.SignPSS(rand.Reader, priv, crypto.SHA256, digest[:], nil)
        fmt.Println("verify:", rsa.VerifyPSS(pub, crypto.SHA256, digest[:], sig, nil) == nil)

        // 加密：RSA-OAEP
        ct, _ := rsa.EncryptOAEP(sha256.New(), rand.Reader, pub, []byte("session key"), nil)
        pt, _ := rsa.DecryptOAEP(sha256.New(), rand.Reader, priv, ct, nil)
        fmt.Println(string(pt))
    }
    ```

!!! warning "常见坑"

    - **想用 RSA 加密大文件**：做不到。RSA 只加密一把对称密钥，数据交给 AEAD（见 [混合密码学](../hybrid/index.md)）。
    - **同一把密钥既签名又加密**：分开，各用一对。
    - **自己生成素数、自己实现模幂**：随机数质量和时序侧信道都是坑，交给库。

!!! tip "最佳实践"

    - 新系统优先 [Ed25519](ed25519.md) / [X25519](x25519.md)；RSA 主要用于兼容。
    - 必须用 RSA 时：**≥ 2048 位**（建议 3072），`e = 65537`。
    - 加密用 **OAEP**，签名用 **PSS**，哈希用 SHA-256 及以上。
    - RSA 没有前向保密：密钥交换请用临时的 (EC)DH，RSA 只负责签名认证。
    - RSA 会被量子计算机的 Shor 算法攻破，长期保密数据要考虑 [后量子方案](../pqc/index.md)。

下一步：[DH 密钥交换](dh.md)
