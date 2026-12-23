---
comments: true
---

# MD5

!!! abstract "一句话"

    MD5 曾是最流行的哈希算法，但 **抗碰撞性已被彻底攻破**。今天它只能当普通校验和用，任何安全场景都不要碰。

<div class="hc-stats">
<div><b>128</b><span>位输出（16 字节）</span></div>
<div><b>1992</b><span>年公开</span></div>
<div><b>几秒</b><span>笔记本造出碰撞</span></div>
</div>

## 它是什么

!!! info "Message-Digest Algorithm"

    MD5 消息摘要算法（MD5 Message-Digest Algorithm）由美国密码学家罗纳德·李维斯特（Ronald Linn Rivest）设计，于 `1992` 年公开，用以取代 MD4，规范见 RFC 1321。

    它可以产生一个 128 位（16 字节）的散列值，通常写成 32 个十六进制字符。

<span class="hc-tag bad">已破解</span> 结构上属于 Merkle–Damgård 构造：消息按 512 位分块，逐块压缩。

## 从流行到破解

<ul class="hc-timeline">
<li><b>1992</b> Rivest 发布 MD5（RFC 1321），迅速成为事实标准</li>
<li class="bad"><b>2004</b> 王小云团队公布 MD5 碰撞，震动密码学界</li>
<li class="bad"><b>2008</b> 研究者利用碰撞伪造出一张受浏览器信任的 CA 证书</li>
<li class="bad"><b>2012</b> Flame 恶意软件利用 MD5 碰撞伪造微软的代码签名</li>
<li><b>今天</b> 普通笔记本几秒钟就能生成一对碰撞</li>
</ul>

## 碰撞为什么致命

数字签名签的不是文件本身，而是文件的哈希。两份文件哈希相同，**签名就可以互换**。

```mermaid
flowchart LR
    A["无害的证书申请"] --> H(["MD5"])
    B["精心构造的<br/>恶意 CA 证书"] --> H
    H --> S["相同的 MD5 值"]
    S --> C["CA 对这个值签名"]
    C --> D["签名对恶意证书同样有效 😱"]
```

这正是 2008 年伪造 CA 证书和 2012 年 Flame 的手法。

## 现在还能用吗

| 场景 | 能用吗 | 说明 |
| --- | :---: | --- |
| 检测传输中的 **意外** 损坏 | ⚠️ | 能用，但有更快更好的选择 |
| 缓存键、去重（数据来源可信） | ⚠️ | 同上 |
| 数字签名、证书 | ❌ | 可被碰撞伪造 |
| 防 **恶意** 篡改的完整性校验 | ❌ | 攻击者能造出同哈希的文件 |
| 存储口令 | ❌ | 太快，见 [口令哈希](../kdf/password_hashing.md) |

!!! question "为什么下载站还在放 MD5？"

    多半是历史习惯。它只能防网络传输出错，防不了有人故意替换文件。认准 SHA-256。

## 代码

=== "Python"

    ```python
    import hashlib

    result = hashlib.md5("Hello Cryptography".encode())
    print(result.hexdigest())   # a66f551fec97316c7283d30bd04711d2
    ```

=== "JavaScript"

    ```js
    // Node.js 标准库
    import { createHash } from "node:crypto";
    console.log(createHash("md5").update("Hello Cryptography").digest("hex"));
    ```

    浏览器的 Web Crypto 不提供 MD5，需要第三方库：

    ```bash
    npm install js-md5
    ```

    ```js
    import { md5 } from 'js-md5';

    // 一步到位：md5('Message to hash');
    var hash = md5.create();
    hash.update('Message to hash');
    hash.hex();
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/md5"
        "fmt"
        "io"
    )

    func main() {
        h := md5.New()
        io.WriteString(h, "Hello Cryptography")
        fmt.Printf("%x", h.Sum(nil))
    }
    ```

## 换成什么

| 原来用 MD5 做 | 现在用 |
| --- | --- |
| 文件校验、签名、指纹 | [SHA-256](sha.md) |
| 追求速度的校验 / 去重 | [BLAKE3](blake.md) |
| 存口令 | [Argon2id](../kdf/password_hashing.md) |
| 接口签名 `MD5(key + data)` | [HMAC-SHA256](../mac/hmac.md) |

!!! tip "最佳实践"

    - 新代码里不要出现 MD5。
    - 老系统里看到 MD5，先判断：攻击者能不能控制输入？能，就必须换。
    - 迁移时让新旧算法并行一段时间，数据里带上算法标识，方便以后再升级。

下一步：[SHA-1 与 SHA-2](sha.md)
