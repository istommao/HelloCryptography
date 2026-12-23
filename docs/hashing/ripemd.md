---
comments: true
---

# RIPEMD 算法

!!! abstract "一句话"

    RIPEMD-160 是一个来自欧洲学术界的 160 位哈希。它本身没有被实际攻破，但 **输出太短**，今天基本只活在比特币地址里。新项目不要选它。

<div class="hc-stats">
<div><b>160</b><span>位输出（20 字节）</span></div>
<div><b>1996</b><span>年发布</span></div>
<div><b>80</b><span>位抗碰撞强度</span></div>
</div>

## 来历

!!! info "历史"

    RIPEMD 是一种加密哈希函数，最初出自欧盟 RIPE 项目（1992 年）。原始版被发现弱点后，Hans Dobbertin 与鲁汶大学 COSIC 研究小组的 Antoon Bosselaers、Bart Preneel 于 1996 年发布了加强版 RIPEMD-160。

    它以 MD4 的设计原则为基础，表现与更有名的 SHA-1 类似。

RIPEMD-160 是对原始版 RIPEMD 的改进，同系列还有 128、256、320 位版本。

| 版本 | 输出 | 状态 |
| --- | :---: | --- |
| RIPEMD（原始版） | 128 位 | <span class="hc-tag bad">已破解</span> |
| RIPEMD-128 | 128 位 | <span class="hc-tag bad">太短</span> |
| **RIPEMD-160** | 160 位 | <span class="hc-tag warn">遗留</span> |
| RIPEMD-256 / 320 | 256 / 320 位 | <span class="hc-tag warn">罕见</span> 输出变长但安全强度没有相应提高 |

和出自政府机构的 SHA 系列不同，它完全来自 **公开的学术设计**，这也是早期一些项目选它的原因。

## 今天在哪还能见到：比特币地址

比特币把公钥变成地址时，连用了两个哈希，合称 `HASH160`：

```mermaid
flowchart LR
    PK["公钥<br/>33 字节"] --> S(["SHA-256"])
    S --> R(["RIPEMD-160"])
    R --> H["HASH160<br/>20 字节"]
    H --> A["加版本号与校验码<br/>编码成地址"]
```

- **为什么两层**：一般认为是让两种来源不同的算法串联以分散风险，同时得到更短的 160 位地址。
- **为什么 160 位**：地址更短，手抄、扫码都方便。

## 为什么不推荐

- **160 位输出 → 只有 80 位抗碰撞强度**，低于今天 128 位的基准线。
- 没有硬件加速，生态支持越来越少。
- 部分系统的 OpenSSL 3 已把它归入"legacy"，默认不加载。

## 代码

=== "Python"

    ```python
    import hashlib

    msg = b"Hello Cryptography"
    try:
        digest = hashlib.new("ripemd160", msg).hexdigest()
    except ValueError:
        # OpenSSL 3 默认不加载 legacy provider 时会走到这里
        from Crypto.Hash import RIPEMD160      # pip install pycryptodome
        digest = RIPEMD160.new(msg).hexdigest()

    print(digest)   # d44136f6107773a3c1507548f1fd4aba123cc428
    ```

    比特币的 HASH160：

    ```python
    import hashlib

    pubkey = bytes.fromhex(
        "0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798")
    h160 = hashlib.new("ripemd160", hashlib.sha256(pubkey).digest())
    print(h160.hexdigest())   # 751e76e8199196d454941c45d1b3a323f1433bd6
    ```

=== "JavaScript"

    ```js
    import { createHash } from "node:crypto";

    // 是否可用取决于 Node 所链接的 OpenSSL 配置
    console.log(createHash("ripemd160").update("Hello Cryptography").digest("hex"));
    ```

=== "Golang"

    ```go
    package main

    import (
        "fmt"

        "golang.org/x/crypto/ripemd160" // 已标记为 Deprecated，仅用于兼容
    )

    func main() {
        h := ripemd160.New()
        h.Write([]byte("Hello Cryptography"))
        fmt.Printf("%x\n", h.Sum(nil))
    }
    ```

!!! tip "最佳实践"

    - 新项目不选 RIPEMD，用 [SHA-256](sha.md) 或 [BLAKE2 / BLAKE3](blake.md)。
    - 只在需要兼容比特币等既有协议时使用。
    - 代码里做好"算法不可用"的兜底，别假设每台机器的 OpenSSL 都启用了它。

下一步：[Merkle 树](merkle.md)
