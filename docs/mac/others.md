---
comments: true
---

# Poly1305 / CMAC / KMAC

!!! abstract "一句话"

    HMAC 之外还有几种常见的 MAC：**Poly1305 和 GMAC 极快，但 Poly1305 的密钥只能用一次、GMAC 的 Nonce 不能重复，通常藏在 AEAD 里**；CMAC 基于 AES，适合硬件；KMAC 基于 SHA-3，功能最灵活。

## 一张表看全

| 算法 | 基于 | 标签 | 密钥能否复用 | 典型位置 |
| --- | --- | :---: | :---: | --- |
| [HMAC](hmac.md) | 哈希函数 | 32 字节 | ✅ | 通用 |
| **Poly1305** | 多项式求值 | 16 字节 | ❌ 一次性 | ChaCha20-Poly1305 |
| **GMAC** | 有限域乘法 | 16 字节 | ❌ 每次需新 Nonce | AES-GCM |
| **CMAC** | AES 分组密码 | 16 字节 | ✅ | 嵌入式、智能卡、支付 |
| **KMAC** | Keccak（SHA-3） | 任意 | ✅ | 新协议、合规场景 |
| BLAKE2 / BLAKE3 带密钥 | 哈希函数 | 可调 | ✅ | 高性能软件 |
| SipHash | ARX 小函数 | 8 字节 | ✅ | 哈希表防攻击 |

## Poly1305：快，但只能用一次

Poly1305 把消息看成一个多项式的系数，在密钥指定的"点"上求值。运算只有加法和乘法，所以 **非常快**。

代价是：**同一把密钥认证两条消息，密钥就会被解出来。**

所以它从不单独出场，而是和流密码搭档——每条消息都由 [ChaCha20](../symmetric/chacha20.md) 现场生成一把一次性密钥：

```mermaid
flowchart LR
    K["长期密钥 K"] --> C(["ChaCha20"])
    N["Nonce<br/>每条消息不同"] --> C
    C -->|"第 0 块密钥流"| OTK["一次性<br/>Poly1305 密钥"]
    C -->|"第 1 块起"| ENC["加密明文<br/>得到密文"]
    OTK --> P(["Poly1305"])
    ENC --> P
    P --> T["16 字节 Tag"]
```

这就是 [AEAD](../symmetric/aead.md) 里的 `ChaCha20-Poly1305`。

## GMAC：GCM 的认证部分

GMAC 就是 **AES-GCM 去掉加密、只留认证** 的那一半，原理和 Poly1305 类似，只是运算换到了二进制有限域里，能用 CPU 的无进位乘法指令加速。

它同样脆弱：**同一把密钥下 Nonce 重复一次，认证密钥就泄露**，之后攻击者可以随意伪造。

!!! danger "一次性 MAC 的铁律"

    Poly1305、GMAC 的"密钥 + Nonce"组合 **绝不能复用**。

    不要单独调用它们。用现成的 AEAD 接口，让库来处理一次性密钥的派生。

## CMAC：只有 AES 也能做 MAC

有些芯片只带 AES 硬件，没有哈希电路。CMAC 让你 **只用 AES 就能做消息认证**。

```mermaid
flowchart LR
    M1["消息块 1"] --> E1(["AES"])
    E1 --> X2["⊕"]
    M2["消息块 2"] --> X2
    X2 --> E2(["AES"])
    E2 --> X3["⊕"]
    M3["最后一块<br/>⊕ 子密钥"] --> X3
    X3 --> E3(["AES"])
    E3 --> T["Tag"]
```

- 结构是 CBC 链，但 **最后一块额外混入一把子密钥**。
- 朴素的 CBC-MAC 在消息长度可变时能被伪造；CMAC 修好了这个问题。
- 规范：NIST SP 800-38B。

## KMAC：海绵结构自带的 MAC

[SHA-3](../hashing/sha3.md) 没有长度扩展问题，所以不需要 HMAC 那样套两层——**直接把密钥吸进海绵** 就是安全的 MAC。

| 特性 | 说明 |
| --- | --- |
| 版本 | KMAC128、KMAC256 |
| 输出长度 | 任意，且长度本身参与计算（不同长度的输出互不相关） |
| 定制字符串 | 内置的域分离标签 |
| 规范 | NIST SP 800-185 |

## SipHash：不是给消息认证用的

SipHash 的输出只有 64 位，定位是 **保护哈希表**：让攻击者无法预先构造一大批哈希冲突的键来拖垮服务（HashDoS）。

Python、Rust 等语言的字典 / HashMap 默认都用它。但 64 位标签太短，**不要拿它当通用 MAC**。

## 代码

=== "Python"

    ```python
    import os
    from cryptography.hazmat.primitives import cmac, poly1305
    from cryptography.hazmat.primitives.ciphers import algorithms

    msg = b"Hello Cryptography"

    # CMAC：密钥可以长期复用
    key = os.urandom(32)
    c = cmac.CMAC(algorithms.AES(key))
    c.update(msg)
    tag = c.finalize()                      # 16 字节

    v = cmac.CMAC(algorithms.AES(key))
    v.update(msg)
    v.verify(tag)                           # 不匹配会抛 InvalidSignature

    # Poly1305：一把密钥只能认证一条消息！
    otk = os.urandom(32)                    # one-time key
    tag2 = poly1305.Poly1305.generate_tag(otk, msg)
    poly1305.Poly1305.verify_tag(otk, msg, tag2)
    ```

    KMAC 可以用 `pip install pycryptodome`：

    ```python
    from Crypto.Hash import KMAC256

    mac = KMAC256.new(key=b"k" * 32, mac_len=32, custom=b"hello-crypto")
    mac.update(b"Hello Cryptography")
    print(mac.hexdigest())
    ```

## 怎么选

```mermaid
flowchart TD
    Q1{"需要同时加密吗？"}
    Q1 -->|"是"| A1["用 AEAD<br/>Poly1305 / GMAC 已在里面"]
    Q1 -->|"否"| Q2{"运行环境？"}
    Q2 -->|"通用软件"| A2["HMAC-SHA256"]
    Q2 -->|"只有 AES 硬件"| A3["AES-CMAC"]
    Q2 -->|"已在用 SHA-3"| A4["KMAC256"]
    Q2 -->|"追求极致速度"| A5["BLAKE3 带密钥模式"]
```

!!! tip "最佳实践"

    - 拿不准就用 `HMAC-SHA256`，永远不会错。
    - Poly1305、GMAC **只通过 AEAD 使用**，不要单独调用。
    - CMAC 用于受限硬件；KMAC 用于已经采用 SHA-3 的系统。
    - SipHash 只用于哈希表，不用于消息认证。
    - 无论哪种，验证时都用库提供的 `verify`，不要自己比较字节。

下一步：[密钥派生与口令](../kdf/index.md)
