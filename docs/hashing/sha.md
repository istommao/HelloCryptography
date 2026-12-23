---
comments: true
---

# SHA-1 与 SHA-2

!!! abstract "一句话"

    SHA 是美国 NIST 发布的"安全哈希算法"系列。**SHA-1 已被攻破，必须淘汰；SHA-2（尤其是 SHA-256）至今安全，是全世界的默认选择。**

## SHA 家族

```mermaid
flowchart LR
    S1["SHA-1<br/>1995 · 160 位"] --> S2["SHA-2<br/>2001 · 224~512 位"]
    S2 --> S3["SHA-3<br/>2015 · 全新结构"]
    S1 -.- X["已破解"]
    S2 -.- Y["主力"]
    S3 -.- Z["备胎与补充"]
```

| 家族 | 状态 | 说明 |
| --- | --- | --- |
| SHA-1 | <span class="hc-tag bad">已破解</span> | 2017 年出现实际碰撞 |
| SHA-2 | <span class="hc-tag ok">推荐</span> | SHA-256、SHA-384、SHA-512 等，本页主角 |
| SHA-3 | <span class="hc-tag ok">推荐</span> | 结构不同，见 [SHA-3](sha3.md) |

## SHA-1：退场中

<ul class="hc-timeline">
<li><b>1995</b> SHA-1 发布，输出 160 位</li>
<li class="bad"><b>2005</b> 王小云团队提出理论攻击，碰撞不再需要 2<sup>80</sup> 次运算</li>
<li class="bad"><b>2017</b> Google 与 CWI 公布 SHAttered：两个内容不同、SHA-1 相同的 PDF</li>
<li class="bad"><b>2020</b> 选择前缀碰撞成为现实，伪造签名的门槛进一步降低</li>
<li><b>2030</b> NIST 要求在这一年年底前全面停用 SHA-1</li>
</ul>

!!! warning "还会在哪遇到 SHA-1"

    Git 的对象 ID（正在向 SHA-256 迁移）、老旧证书、TOTP 动态口令（用的是 HMAC-SHA1，暂时没有实际风险）。

    新设计一律不选 SHA-1。

## SHA-2：今天的主力

SHA-2 在 2001 年发布，是一组算法。名字里的数字就是输出位数。

| 算法 | 输出 | 分组大小 | 轮数 | 抗碰撞强度 | 长度扩展 |
| --- | :---: | :---: | :---: | :---: | --- |
| SHA-224 | 224 位 | 512 位 | 64 | 112 位 | 防护弱 |
| **SHA-256** | 256 位 | 512 位 | 64 | 128 位 | 受影响 |
| SHA-384 | 384 位 | 1024 位 | 80 | 192 位 | 不受影响 |
| **SHA-512** | 512 位 | 1024 位 | 80 | 256 位 | 受影响 |
| SHA-512/256 | 256 位 | 1024 位 | 80 | 128 位 | 不受影响 |

- **SHA-256 系**：内部用 32 位运算，新 CPU 有专门的硬件指令加速。
- **SHA-512 系**：内部用 64 位运算，在没有硬件指令的 64 位机器上反而更快。
- SHA-224、SHA-384、SHA-512/256 是换了初始值后 **截断输出** 的版本。

## 内部结构：Merkle–Damgård

消息被切成固定大小的块，像链条一样逐块"压缩"进内部状态：

```mermaid
flowchart LR
    IV["初始值 IV"] --> F1(["压缩函数"])
    M1["消息块 1"] --> F1
    F1 --> F2(["压缩函数"])
    M2["消息块 2"] --> F2
    F2 --> F3(["压缩函数"])
    M3["最后一块<br/>+ 填充 + 消息长度"] --> F3
    F3 --> H["哈希值"]
```

### 长度扩展攻击

注意最后一步：**输出的哈希值就是完整的内部状态**。

于是攻击者拿到 `H(秘密 + 消息)` 后，不需要知道秘密，就能接着往下算出 `H(秘密 + 消息 + 填充 + 追加内容)`。

- 受影响：SHA-256、SHA-512（以及 MD5、SHA-1）
- 不受影响：SHA-384、SHA-512/256（输出截掉了 128 / 256 位内部状态，攻击者无从续算）、SHA-3、BLAKE2/3

所以带密钥的场景要用 [HMAC](../mac/hmac.md)，不要自己拼接。

## 代码

=== "Python"

    ```python
    import hashlib

    result = hashlib.sha256("Hello Cryptography".encode()).hexdigest()
    print(result)
    # c1b2a7351baf40d991b3a1d88e2e82c9036b92df830fb82ed70850b8d820d3b5
    ```

=== "JavaScript"

    ```js
    // 浏览器与 Node.js 通用：Web Crypto
    const data = new TextEncoder().encode("Hello Cryptography");
    const digest = await crypto.subtle.digest("SHA-256", data);
    console.log(Buffer.from(digest).toString("hex")); // 浏览器里自行转十六进制
    ```

    也可以用第三方库：

    ```bash title="npm install"
    npm install js-sha256
    ```

    ```js
    import { sha256 } from 'js-sha256';

    var hash = sha256.create();
    hash.update("Hello Cryptography");
    hash.hex();
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/sha256"
        "fmt"
    )

    func main() {
        h := sha256.New()
        h.Write([]byte("Hello Cryptography"))
        fmt.Printf("%x", h.Sum(nil))
    }
    ```

大文件不要一次读进内存：三种语言都支持反复调用 `update` / `Write` 分块喂数据。

!!! tip "最佳实践"

    - **SHA-256 仍是默认选择**：TLS 证书、比特币、软件发布校验都在用。
    - 需要更高安全余量或 64 位平台追求速度：SHA-512 或 SHA-384。
    - 带密钥就用 HMAC；或者直接选不受长度扩展影响的 SHA-512/256、SHA-3。
    - 盘点系统里残留的 SHA-1，赶在 2030 年前迁移完。

下一步：[SHA-3 (Keccak)](sha3.md)
