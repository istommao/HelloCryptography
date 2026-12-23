---
comments: true
---

# 侧信道与常数时间

!!! abstract "一句话"

    **侧信道攻击不碰数学，只听"动静"：** 算了多久、耗了多少电、报了什么错。防御的核心是让这些动静 **与秘密无关**——也就是"常数时间"。

## 保险箱的比喻

破解保险箱不一定要算出密码。老手把耳朵贴上去，**听转盘的咔哒声** 就够了。

密码算法在真实机器上运行时，也会发出各种"咔哒声"：

<div class="grid cards" markdown>

-   :material-timer-outline:{ .lg .middle } **时间**

    ---

    运算耗时随密钥或明文变化。隔着网络都可能测得出来。

-   :material-memory:{ .lg .middle } **缓存**

    ---

    查表访问了哪一行，会在 CPU 缓存里留下痕迹，同机的其他进程可以探测。

-   :material-lightning-bolt:{ .lg .middle } **功耗**

    ---

    芯片处理 0 和 1 的耗电不同，示波器能看出密钥的比特。

-   :material-radio-tower:{ .lg .middle } **电磁 / 声音**

    ---

    功耗的"无线版"，不用接线，靠近设备即可采集。

-   :material-hammer:{ .lg .middle } **故障注入**

    ---

    用电压毛刺、激光让芯片算错一次，从错误结果反推密钥。

-   :material-message-alert:{ .lg .middle } **错误信息**

    ---

    "填充错误"和"MAC 错误"分开报，就足以让攻击者逐字节解密。

</div>

## 时序攻击：一个 `==` 引发的血案

服务器验证 MAC 时，如果用普通的逐字节比较，**遇到第一个不同的字节就会返回**：

```mermaid
flowchart LR
    A["比较第 1 字节"] -->|"相同"| B["比较第 2 字节"]
    B -->|"相同"| C["比较第 3 字节"]
    C -->|"相同"| D["……"]
    A -->|"不同：立刻返回"| X["❌ 拒绝"]
    B -->|"不同：立刻返回"| X
    C -->|"不同：立刻返回"| X
```

猜对的字节越多，比较走得越远，**响应就慢那么几纳秒**：

<div class="hc-blocks">
<span class="x">00</span><span>??</span><span>??</span><span>??</span><span class="op">→</span><span>最快：第 1 字节就错了</span>
</div>
<div class="hc-blocks">
<span class="c">a3</span><span class="x">00</span><span>??</span><span>??</span><span class="op">→</span><span>慢一点：第 1 字节猜对了</span>
</div>
<div class="hc-blocks">
<span class="c">a3</span><span class="c">7f</span><span class="x">00</span><span>??</span><span class="op">→</span><span>再慢一点：前 2 字节猜对了</span>
</div>

<div class="hc-stats">
<div><b>256<sup>32</sup></b><span>次：整体暴力猜 32 字节</span></div>
<div><b>256 × 32</b><span>次：逐字节猜（再乘上统计所需的重复次数）</span></div>
</div>

不可能的任务，变成了一个下午的事。

## 修复：常数时间比较

不管哪里不同，都 **比完全部字节** 再给结论：

=== "Python"

    ```python
    import hashlib
    import hmac

    key = b"k" * 32
    msg = b"amount=100"
    expected = hmac.new(key, msg, hashlib.sha256).digest()
    received = expected

    # ❌ expected == received   可能提前返回
    ok = hmac.compare_digest(expected, received)  # ✅ 常数时间
    print(ok)
    ```

=== "JavaScript"

    ```js
    import { createHmac, timingSafeEqual } from "node:crypto";

    const key = Buffer.alloc(32, "k");
    const expected = createHmac("sha256", key).update("amount=100").digest();
    const received = Buffer.from(expected);

    // ❌ expected.equals(received) / ===
    // 注意：两个 Buffer 长度必须相同，否则抛异常
    const ok = expected.length === received.length && timingSafeEqual(expected, received);
    console.log(ok);
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/hmac"
        "crypto/sha256"
        "crypto/subtle"
        "fmt"
    )

    func main() {
        key := make([]byte, 32)
        mac := hmac.New(sha256.New, key)
        mac.Write([]byte("amount=100"))
        expected := mac.Sum(nil)
        received := expected

        // ❌ bytes.Equal(expected, received)
        fmt.Println(hmac.Equal(expected, received))                       // ✅ 验 MAC 专用
        fmt.Println(subtle.ConstantTimeCompare(expected, received) == 1) // ✅ 通用
    }
    ```

## "常数时间"到底指什么

不是说"跑得一样快"，而是说 **执行路径和耗时不依赖秘密数据**。写密码实现时有三条禁忌：

| 禁忌 | 例子 | 泄露途径 |
| --- | --- | --- |
| 秘密决定 **分支** | `if key_bit == 1: 多做一次乘法` | 时间、功耗、分支预测 |
| 秘密决定 **内存地址** | 用密钥字节当下标查 S 盒表 | CPU 缓存 |
| 秘密参与 **变长指令** | 除法、取模，某些 CPU 上的乘法 | 时间 |

这也是 [ChaCha20](../symmetric/chacha20.md) 和 [Ed25519](../asymmetric/ed25519.md) 受欢迎的原因：它们在设计时就避开了查表和秘密相关的分支，**天然容易写成常数时间**。而 AES 的软件查表实现存在缓存侧信道，所以生产环境依赖 CPU 的 AES 硬件指令。

!!! warning "编译器不是你的盟友"

    你写的源码是常数时间的，**编译器优化后未必还是**。KyberSlash 就是一处普通的除法被编译成了耗时可变的指令。
    所以：别自己写，用那些经过专门审计和测试的库。

## 著名案例

<ul class="hc-timeline">
<li class="bad"><b>1996</b> Paul Kocher 发表时序攻击：测量耗时即可恢复 RSA / DH 私钥</li>
<li class="bad"><b>2013</b> Lucky13：TLS 的 CBC 校验存在微小时间差</li>
<li class="bad"><b>2018</b> Spectre / Meltdown：CPU 推测执行让缓存侧信道跨越隔离边界</li>
<li class="bad"><b>2019</b> Minerva、TPM-Fail：ECDSA 的 nonce 长度从签名耗时里漏出，足以恢复私钥</li>
<li class="bad"><b>2022</b> Hertzbleed：CPU 动态调频把功耗差异变成了可远程测量的时间差</li>
<li class="bad"><b>2023–24</b> KyberSlash：后量子算法 Kyber 的多个实现存在时序泄露</li>
<li class="bad"><b>2024</b> EUCLEAK：靠电磁侧信道从安全芯片中提取 ECDSA 私钥</li>
</ul>

## 错误信息也是侧信道

[Padding Oracle](attacks.md) 攻击不测时间，只看服务器 **报的是哪种错**：

```mermaid
flowchart LR
    C["被改动的密文"] --> S{"服务器解密"}
    S -->|"❌ 泄露细节"| E1["填充错误 / MAC 错误 / 格式错误<br/>三种不同的响应"]
    S -->|"✅ 统一出口"| E2["解密失败<br/>同一种响应，同样的耗时"]
```

对外永远只说"失败了"，细节只写进内部日志。

!!! tip "最佳实践"

    - **不要自己实现密码原语**，用经过审计、声明常数时间的库。
    - 比较 MAC、token、口令哈希等秘密值，一律用 **常数时间比较函数**。
    - 解密 / 验签失败时 **统一报错**，不区分原因，也不要提前返回。
    - 代码里一旦出现"由密钥决定的分支、查表、除法"，就要警惕。
    - 高价值密钥放进 **HSM / 安全芯片**；多租户环境注意 CPU 侧信道的系统补丁。

下一步：[密码库怎么选](libraries.md)
