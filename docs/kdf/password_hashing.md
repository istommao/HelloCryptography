---
comments: true
---

# 口令哈希

!!! abstract "一句话"

    存口令不能用普通哈希，要用 **故意很慢、还很吃内存** 的专用算法。2026 年的默认答案是 `Argon2id`。

## 为什么 SHA-256(password) 不行

普通哈希的设计目标是 **快**。可对口令来说，快就是灾难：

<div class="hc-stats">
<div><b>上百亿次/秒</b><span>一块高端显卡算 SHA-256</span></div>
<div><b>不到 1 分钟</b><span>穷举所有 8 位小写字母口令</span></div>
<div><b>数以亿计</b><span>已泄露的真实口令可供字典攻击</span></div>
</div>

数据库一旦泄露，攻击者离线慢慢试，大部分用户的口令很快就会被还原。

## 三道防线

<div class="grid cards" markdown>

-   :material-shaker-outline:{ .lg .middle } **加盐 Salt**

    ---

    每个用户一份随机盐。相同的口令得到不同的哈希，预先算好的"彩虹表"作废，攻击者只能逐个用户去试。

-   :material-timer-sand:{ .lg .middle } **算得慢**

    ---

    把单次计算拉长到几十、几百毫秒。用户登录感觉不到，攻击者的速度却慢了好几个数量级。

-   :material-memory:{ .lg .middle } **吃内存**

    ---

    每次计算要占几十 MB 内存。显卡和专用芯片核多但内存少，并行优势被抹平。

</div>

## 注册与登录流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as 服务器
    participant D as 数据库
    Note over U,D: 注册
    U->>S: 口令（经 TLS 传输）
    S->>S: 生成随机盐，计算 Argon2id
    S->>D: 存储 参数 + 盐 + 哈希
    Note over U,D: 登录
    U->>S: 口令
    D->>S: 取出 参数 + 盐 + 哈希
    S->>S: 用同样的盐和参数重算并比较
    S-->>U: 一致则登录成功
```

数据库里 **没有口令本身**。存下来的是一个自描述的字符串：

```text
$argon2id$v=19$m=19456,t=2,p=1$ICOOmXFPnc20CatOJhcN3A$ZwA6p15qy9bEXiZg...
 └ 算法   └版本 └ 内存/次数/并行   └ 盐（Base64）         └ 哈希（Base64）
```

## 怎么选

| 算法 | 状态 | 起步参数 | 说明 |
| --- | --- | --- | --- |
| **Argon2id** | <span class="hc-tag ok">推荐</span> | 内存 19 MiB、迭代 2 次、并行 1；或 46 MiB、1 次、1 | 2015 年密码哈希竞赛冠军，RFC 9106 |
| **scrypt** | <span class="hc-tag ok">推荐</span> | N=2<sup>17</sup>、r=8、p=1 | 最早普及的内存困难算法 |
| bcrypt | <span class="hc-tag warn">可用</span> | cost ≥ 10 | 久经考验，但不吃内存；**输入超过 72 字节会被截断** |
| PBKDF2-HMAC-SHA256 | <span class="hc-tag warn">合规</span> | 60 万次迭代 | 只在需要 FIPS 合规时选，对显卡几乎不设防 |
| SHA-256 / MD5（加盐也一样） | <span class="hc-tag bad">别用</span> | — | 太快 |

上表参数参考 OWASP 的建议，是 **下限**。实际应在自己的服务器上把单次计算调到几十到几百毫秒，内存能给多少给多少。

!!! info "Argon2 的三个版本"

    - `Argon2d`：最抗显卡，但可能受侧信道攻击
    - `Argon2i`：抗侧信道，抗显卡稍弱
    - `Argon2id`：两者混合，**选它就对了**

## 代码

=== "Python"

    需要 `pip install argon2-cffi`：

    ```python
    from argon2 import PasswordHasher
    from argon2.exceptions import VerifyMismatchError

    ph = PasswordHasher(time_cost=2, memory_cost=19 * 1024, parallelism=1)  # 19 MiB

    # 注册：盐自动生成，参数和盐都编码在结果字符串里
    stored = ph.hash("correct horse battery staple")

    # 登录
    try:
        ph.verify(stored, "correct horse battery staple")
        if ph.check_needs_rehash(stored):       # 参数升级后，顺手重新哈希
            stored = ph.hash("correct horse battery staple")
    except VerifyMismatchError:
        print("口令错误")
    ```

    标准库自带 scrypt：

    ```python
    import hashlib
    import hmac
    import os

    salt = os.urandom(16)
    params = dict(n=2**17, r=8, p=1, maxmem=2**28, dklen=32)   # 约占 128 MiB 内存

    stored = hashlib.scrypt(b"correct horse battery staple", salt=salt, **params)

    # 登录：用同样的盐和参数重算，再常数时间比较
    attempt = hashlib.scrypt(b"correct horse battery staple", salt=salt, **params)
    print(hmac.compare_digest(stored, attempt))
    ```

=== "JavaScript"

    ```js
    import { randomBytes, scryptSync, timingSafeEqual } from "node:crypto";

    const salt = randomBytes(16);
    const params = { N: 2 ** 17, r: 8, p: 1, maxmem: 2 ** 28 };

    const stored = scryptSync("correct horse battery staple", salt, 32, params);

    // 登录：用同样的盐和参数重算，再常数时间比较
    const attempt = scryptSync("correct horse battery staple", salt, 32, params);
    console.log(timingSafeEqual(stored, attempt));
    ```

    线上服务请用异步的 `scrypt`，避免阻塞事件循环；Argon2 可用 `argon2` 等第三方包。

=== "Golang"

    ```go
    package main

    import (
        "crypto/rand"
        "crypto/subtle"
        "fmt"

        "golang.org/x/crypto/argon2"
    )

    func main() {
        password := []byte("correct horse battery staple")
        salt := make([]byte, 16)
        rand.Read(salt)

        // 参数：迭代 2 次，内存 19 MiB，并行 1，输出 32 字节
        stored := argon2.IDKey(password, salt, 2, 19*1024, 1, 32)

        // 登录：用同样的盐和参数重算，再常数时间比较
        attempt := argon2.IDKey(password, salt, 2, 19*1024, 1, 32)
        ok := subtle.ConstantTimeCompare(stored, attempt) == 1
        fmt.Printf("%x %v\n", stored, ok)
    }
    ```

## 进阶

### 胡椒 Pepper

盐和哈希存在一起，数据库泄露时一起丢。**胡椒** 是一把全站共用、存在数据库 **之外**（如 KMS / HSM）的密钥。

常见做法：对口令哈希的结果再做一次 HMAC 或加密。这样只偷到数据库的攻击者，连离线猜测都没法开始。

### 登录时自动升级

硬件越来越快，参数要逐年调高。但你手里没有用户的口令，没法批量重算。

办法是 **趁用户登录时升级**：验证通过后检查参数是否过时（`check_needs_rehash`），过时就用新参数重新哈希并存回去。

!!! warning "常见坑"

    - **bcrypt 的 72 字节上限**：超出部分被悄悄丢弃。把"用户名 + 口令"拼在一起喂给它，曾导致过真实的认证绕过事故。
    - **全站共用一个盐**：盐必须每个用户独立、随机生成，至少 16 字节。
    - **自己解析和比较哈希串**：用库的 `verify`，它会处理参数解析和常数时间比较。
    - **不限制口令最大长度**：超长输入会被用来消耗服务器资源，设一个宽松的上限即可。
    - **只靠哈希**：登录接口还要有限速和锁定策略。

!!! tip "最佳实践"

    - 新系统直接用 **Argon2id**，库的默认参数通常已经够好。
    - 盐随机、每用户独立；参数和盐随哈希一起存。
    - 登录时检查并升级过时的参数。
    - 有条件就加胡椒，密钥放在 KMS / HSM。
    - 更进一步：用 [Passkeys](../protocols/passkeys.md) 让用户彻底告别口令。
