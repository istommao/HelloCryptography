---
comments: true
---

# 伪随机数与 CSPRNG

!!! abstract "一句话"

    普通伪随机数 **看起来随机，但能被算出来**；密码学安全的伪随机数（CSPRNG）**看过再多输出也猜不到下一个**。写安全相关的代码，只能用后者。

## 伪随机数：一台确定的机器

伪随机数生成器（PRNG）本质上是一个公式：给定 **种子**，输出序列就完全确定。

```mermaid
flowchart LR
    S["种子 Seed"] --> ST["内部状态"]
    ST -->|"更新函数"| ST
    ST -->|"输出函数"| O["随机数 1, 2, 3, ..."]
```

同样的种子 → 同样的序列。这对游戏回放、科学模拟是优点，对密码学是灾难。

## 为什么普通 PRNG 不安全

### 线性同余法（LCG）

最古老的方法，一行公式：

$$
x_{n+1} = (a \cdot x_n + c) \bmod m
$$

输出就是状态本身。**看到一个输出，就能算出后面所有的输出。**

### 梅森旋转（Mersenne Twister）

Python 的 `random`、PHP 的 `mt_rand` 等都在用它。统计性质很好，周期长达 $2^{19937}-1$。

但它的内部状态只有 624 个 32 位整数，而且输出和状态之间可以反推：

<div class="hc-blocks">
<span class="p">观察 624 个连续输出</span><span class="op">→</span><span class="k">还原全部内部状态</span><span class="op">→</span><span class="x">预测之后每一个"随机数"</span>
</div>

!!! danger "统计上随机 ≠ 不可预测"

    这类算法能通过各种随机性测试，却挡不住一个会做逆运算的攻击者。它们从设计之初就不是为安全准备的。

## CSPRNG：用密码算法造随机数

CSPRNG（Cryptographically Secure PRNG）的思路：**把密码算法当搅拌机**，状态保密，输出无法反推。

| 构造 | 核心部件 | 谁在用 |
| --- | --- | --- |
| Hash_DRBG / HMAC_DRBG | SHA-2 / HMAC | NIST SP 800-90A 标准，很多合规场景 |
| CTR_DRBG | AES 计数器模式 | NIST SP 800-90A，有 AES 硬件时很快 |
| ChaCha20 类 | ChaCha 流密码 | Linux 内核、BSD 的 `arc4random` |

一个合格的 CSPRNG 还要保证两件事：

- **前向安全**：今天状态泄露，也推不出 *昨天* 输出过什么。
- **泄露后恢复**：持续混入新熵，*明天* 的输出重新变得不可预测。

## 向操作系统要随机数

你不需要自己选上面的构造，操作系统已经做好了：

| 系统 | 接口 |
| --- | --- |
| Linux | `getrandom()` 系统调用、`/dev/urandom` |
| macOS / BSD | `getentropy()`、`arc4random_buf()` |
| Windows | `BCryptGenRandom()` |

!!! info "/dev/random 还是 /dev/urandom？"

    用 `/dev/urandom`（或 `getrandom()`）。"`/dev/random` 更安全"是过时的说法：系统完成初始播种后，两者在现代内核里质量相同。

## 各语言：用哪个，别用哪个

| 语言 | ✅ 安全（CSPRNG） | ❌ 不安全（普通 PRNG） |
| --- | --- | --- |
| Python | `secrets`、`os.urandom()` | `random` |
| JavaScript | `crypto.getRandomValues()`、`crypto.randomUUID()` | `Math.random()` |
| Go | `crypto/rand` | `math/rand` |
| Java | `SecureRandom` | `java.util.Random`、`Math.random()` |
| Rust | `OsRng`、`getrandom` crate | `SmallRng` 等非密码学生成器 |
| PHP | `random_bytes()`、`random_int()` | `rand()`、`mt_rand()` |
| C# | `RandomNumberGenerator` | `System.Random` |
| C | `getrandom()`、`arc4random_buf()` | `rand()` |

## 代码

三件最常见的事：生成密钥、生成令牌、生成某个范围内的随机整数。

=== "Python"

    ```python
    import secrets

    key = secrets.token_bytes(32)        # 32 字节密钥
    token = secrets.token_urlsafe(32)    # URL 安全的 token（约 43 个字符）
    dice = secrets.randbelow(6) + 1      # 无偏的 1~6
    code = f"{secrets.randbelow(10**6):06d}"   # 6 位数字验证码

    print(key.hex(), token, dice, code)
    ```

=== "JavaScript"

    ```js
    import { randomBytes, randomInt, randomUUID } from "node:crypto";

    const key = randomBytes(32);                         // 32 字节密钥
    const token = randomBytes(32).toString("base64url"); // URL 安全的 token
    const dice = randomInt(1, 7);                        // 无偏的 1~6
    const id = randomUUID();                             // UUID v4

    // 浏览器里：crypto.getRandomValues(new Uint8Array(32))
    console.log(key.toString("hex"), token, dice, id);
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/rand"
        "encoding/base64"
        "fmt"
        "math/big"
    )

    func main() {
        key := make([]byte, 32) // 32 字节密钥
        rand.Read(key)

        token := base64.RawURLEncoding.EncodeToString(key) // URL 安全的 token

        n, _ := rand.Int(rand.Reader, big.NewInt(6)) // 无偏的 0~5
        dice := n.Int64() + 1

        fmt.Printf("%x %s %d\n", key, token, dice)
    }
    ```

!!! warning "取模偏差"

    想要 1~6 的随机数，别写 `随机字节 % 6`。256 不能被 6 整除，于是 0~3 出现的概率比 4、5 略高。

    用库提供的范围函数（`randbelow` / `randomInt` / `rand.Int`），它们内部会丢弃越界的值再重抽，结果才是均匀的。

!!! tip "最佳实践"

    - 密钥、Nonce、盐、令牌、验证码：**一律用上表左列的 API**。
    - 不要给 CSPRNG 手动设种子，也不要在它外面再套一层自己的"增强"。
    - 范围随机数用库函数，避免取模偏差。
    - 代码审查时搜一遍 `Math.random`、`random.`、`math/rand`，确认没有出现在安全相关的路径上。

下一步：[随机数翻车现场](pitfalls.md)
