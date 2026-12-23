---
comments: true
---

# BLAKE2 / BLAKE3

!!! abstract "一句话"

    BLAKE 家族是 **"又快又安全"** 的现代哈希：BLAKE2 比 MD5 还快却和 SHA-3 一样安全，BLAKE3 靠树形结构把多核和 SIMD 吃满。不受合规限制时，它们是很好的选择。

## 家族简史

```mermaid
flowchart LR
    A["ChaCha<br/>流密码的核心运算"] --> B["BLAKE<br/>SHA-3 决赛选手"]
    B --> C["BLAKE2<br/>2012 · 更快更简洁"]
    C --> D["BLAKE3<br/>2020 · 树形并行"]
```

- **BLAKE**：SHA-3 竞赛的 5 个决赛算法之一，核心运算借鉴了 [ChaCha20](../symmetric/chacha20.md)。
- **BLAKE2**：赛后的精简提速版，规范见 RFC 7693。
- **BLAKE3**：进一步减少轮数，并把整体结构换成 Merkle 树。

## BLAKE2

两个主要版本，按平台选：

| 版本 | 面向 | 最长输出 | 典型使用者 |
| --- | --- | :---: | --- |
| **BLAKE2b** | 64 位平台 | 64 字节 | Argon2、libsodium 的 `generichash` |
| **BLAKE2s** | 8~32 位平台 | 32 字节 | WireGuard |

它把很多"以前要另外搭"的功能直接做成了参数：

<div class="grid cards" markdown>

-   :material-key-variant:{ .lg .middle } **key**

    ---

    传入密钥就变成 MAC，不需要再套 HMAC。

-   :material-shaker-outline:{ .lg .middle } **salt**

    ---

    随机化哈希，同一输入在不同盐下结果不同。

-   :material-tag-text:{ .lg .middle } **personalization**

    ---

    给不同用途打上标签，实现域分离。

-   :material-ruler:{ .lg .middle } **digest_size**

    ---

    直接指定输出长度，而不是事后截断。

</div>

## BLAKE3

BLAKE3 把输入切成 1 KiB 的小块，各自独立哈希，再像 [Merkle 树](merkle.md) 一样两两合并：

```mermaid
flowchart TD
    R["根 → 输出"] --> P1["父节点"]
    R --> P2["父节点"]
    P1 --> C1["块 1"]
    P1 --> C2["块 2"]
    P2 --> C3["块 3"]
    P2 --> C4["块 4"]
```

- **可并行**：各个块互不依赖，多核 + SIMD 一起上，大文件速度可达每秒数 GB。
- **可验证的流式传输**：只下载文件的一部分，也能校验这一部分。
- **一个算法，三种模式**：

| 模式 | 作用 | 相当于 |
| --- | --- | --- |
| `hash` | 普通哈希 | SHA-256 |
| `keyed_hash` | 带 32 字节密钥 | HMAC |
| `derive_key` | 从主密钥派生子密钥 | HKDF |

- **XOF**：输出想要多长有多长，默认 32 字节。

## 横向对比

| | SHA-256 | SHA3-256 | BLAKE2b | BLAKE3 |
| --- | --- | --- | --- | --- |
| 软件速度 | 中（有硬件指令则快） | 较慢 | 快 | 极快 |
| 多核并行 | ❌ | ❌ | 需专门变体 | ✅ 内置 |
| 长度扩展攻击 | 受影响 | 免疫 | 免疫 | 免疫 |
| 自带密钥模式 | ❌ | KMAC | ✅ | ✅ |
| 任意长度输出 | ❌ | SHAKE | 最长 64 字节 | ✅ |
| 标准化 | NIST | NIST | RFC 7693 | 暂无正式标准 |

!!! warning "合规提醒"

    BLAKE2 / BLAKE3 **不在 NIST 批准的算法清单里**。需要 FIPS 等合规认证的系统，请用 SHA-2 或 SHA-3。

## 代码

=== "Python"

    ```python
    import hashlib

    msg = b"Hello Cryptography"

    # 普通哈希，直接指定 32 字节输出
    print(hashlib.blake2b(msg, digest_size=32).hexdigest())

    # 带密钥 + 用途标签：当 MAC 用
    key = b"k" * 32   # 演示用，实际请用随机密钥
    mac = hashlib.blake2b(msg, digest_size=32, key=key, person=b"hello-crypto-v1")
    print(mac.hexdigest())
    ```

    BLAKE3 需要安装第三方包 `pip install blake3`：

    ```python
    from blake3 import blake3

    msg = b"Hello Cryptography"
    print(blake3(msg).hexdigest())                   # 普通哈希，默认 32 字节
    print(blake3(msg).hexdigest(length=64))          # XOF：想要多长给多长
    print(blake3(msg, key=b"k" * 32).hexdigest())    # 带密钥模式
    print(blake3(b"input key material",
                 derive_key_context="hello-crypto 2026 file-key").hexdigest())
    ```

=== "JavaScript"

    ```js
    import { createHash } from "node:crypto";

    const msg = "Hello Cryptography";
    console.log(createHash("blake2b512").update(msg).digest("hex")); // 64 字节输出
    console.log(createHash("blake2s256").update(msg).digest("hex")); // 32 字节输出
    ```

=== "Golang"

    ```go
    package main

    import (
        "fmt"

        "golang.org/x/crypto/blake2b"
    )

    func main() {
        msg := []byte("Hello Cryptography")
        fmt.Printf("%x\n", blake2b.Sum256(msg))

        key := make([]byte, 32) // 演示用，实际请用随机密钥
        mac, _ := blake2b.New256(key)
        mac.Write(msg)
        fmt.Printf("%x\n", mac.Sum(nil))
    }
    ```

!!! tip "最佳实践"

    - 大文件校验、内容寻址、去重：`BLAKE3` 是速度首选。
    - 想要内置密钥 / 标签功能、又希望有 RFC 可引用：`BLAKE2b`。
    - 需要合规或最大兼容性：留在 `SHA-256`。
    - 再快也 **不能拿来存口令**——口令哈希要的恰恰是"慢"，见 [口令哈希](../kdf/password_hashing.md)。

下一步：[RIPEMD](ripemd.md)
