---
comments: true
---

# 密码库怎么选

!!! abstract "一句话"

    **选库比选算法更重要。** 好的库替你做完了所有危险的决定，你只需要调用 `encrypt()`；差的库把十几个参数摆在你面前，等你选错。

## 选库三原则

<div class="grid cards" markdown>

-   :material-shield-check:{ .lg .middle } **高层、防误用的 API 优先**

    ---

    接口越简单越好：不让你选模式、不让你传 IV、不让你决定填充。

-   :material-update:{ .lg .middle } **活跃维护并经过审计**

    ---

    近期有发布、有安全公告流程、有第三方审计报告、被大项目广泛使用。

-   :material-tune:{ .lg .middle } **默认值就是安全的**

    ---

    不传任何可选参数时，得到的就是推荐配置，而不是为了兼容留下的旧算法。

</div>

## 两层 API：配方层与原语层

```mermaid
flowchart TD
    APP["你的业务代码"] --> R
    subgraph R["配方层 · 推荐"]
        R1["Fernet / secretbox / Tink Aead / age"]
    end
    R --> H
    subgraph H["原语层 · hazmat"]
        H1["AES、GCM、HKDF、X25519、Ed25519……"]
    end
    APP -.->|"只有在配方层不够用时<br/>并且你清楚自己在做什么"| H
```

| | 配方层（recipes） | 原语层（hazmat / primitives） |
| --- | --- | --- |
| 你要决定的事 | 几乎没有 | 算法、模式、nonce、填充、密钥长度…… |
| 容易犯的错 | 很少 | [常见错误](pitfalls.md) 里的大部分 |
| 例子 | `Fernet`、libsodium 的 `secretbox` / `box`、Tink 的 `Aead` | `cryptography.hazmat`、OpenSSL EVP、JCA 的 `Cipher` |

Python 的 `cryptography` 干脆把原语层命名为 **hazmat**（危险品）——名字本身就是警告。

=== "Python"

    ```python
    # 配方层：Fernet —— 没有 nonce、模式、填充可选，想用错都难
    from cryptography.fernet import Fernet

    key = Fernet.generate_key()
    f = Fernet(key)
    token = f.encrypt(b"Hello Cryptography")
    assert f.decrypt(token) == b"Hello Cryptography"
    ```

## 通用首选

| 库 | 定位 | 说明 |
| --- | --- | --- |
| **libsodium** | 跨语言的"防呆"密码库 | 接口极简，默认算法现代（X25519、Ed25519、XChaCha20-Poly1305、Argon2），几乎所有语言都有绑定 |
| **Google Tink** | 面向应用开发者的高层库 | 按"用途"而非算法提供接口，内置密钥轮换和 KMS 集成；支持 Java、Go、Python、C++ 等 |
| **age** | 文件加密工具与库 | 取代 GPG 做文件加密的现代选择，没有配置项 |

## 按语言选

| 语言 | <span class="hc-tag ok">推荐</span> | 说明 |
| --- | --- | --- |
| **Python** | `cryptography`、`PyNaCl`、`argon2-cffi` | `cryptography` 最全面；PyNaCl 是 libsodium 绑定；标准库的 `hashlib` / `hmac` / `secrets` 可直接用 |
| **JavaScript / TypeScript** | Web Crypto、`node:crypto`、noble 系列、libsodium.js | 浏览器和 Node 自带 Web Crypto；`@noble/curves`、`@noble/hashes`、`@noble/ciphers` 是经过审计的纯 JS 实现 |
| **Go** | 标准库 `crypto/*`、`golang.org/x/crypto` | 标准库质量很高；Go 1.24 起内置 `crypto/mlkem`、`crypto/hkdf`、`crypto/sha3` 等 |
| **Rust** | RustCrypto、`ring`、`aws-lc-rs`、`rustls` | RustCrypto 是纯 Rust 的算法集合；TLS 用 rustls |
| **Java / Kotlin** | JCA + Tink、Bouncy Castle | 直接用 JCA 容易选错参数，建议套一层 Tink；需要冷门算法或国密时用 Bouncy Castle |
| **C / C++** | OpenSSL 3.5+、BoringSSL、AWS-LC、libsodium | OpenSSL 3.5 起内置 ML-KEM、ML-DSA、SLH-DSA；想要简单就用 libsodium |
| **Swift** | CryptoKit | Apple 平台原生，接口设计得很现代 |
| **C# / .NET** | `System.Security.Cryptography` | 优先用平台自带的实现 |

!!! info "国密算法（SM2 / SM3 / SM4）"

    需要国密时，选明确支持并持续维护的库，例如 OpenSSL、铜锁（Tongsuo）、GmSSL、Bouncy Castle。详见 [国密算法](../gm/index.md)。

## 避免清单

| 库 / 做法 | 状态 | 问题 | 换成 |
| --- | --- | --- | --- |
| **PyCrypto** | <span class="hc-tag bad">停止维护</span> | 多年无更新，有未修复的漏洞 | `cryptography`，或接口兼容的 PyCryptodome |
| **crypto-js** | <span class="hc-tag bad">停止维护</span> | 作者已宣布不再开发；旧版本默认参数偏弱 | Web Crypto、noble 系列 |
| 自己实现的 AES / RSA / 哈希 | <span class="hc-tag bad">禁止</span> | 侧信道、边界条件几乎必然出错 | 任何成熟库 |
| 来路不明的小库 | <span class="hc-tag bad">避免</span> | 没人审计，甚至可能是投毒包 | 上面表格里的名字 |
| 网上搜来的"AES 工具类" | <span class="hc-tag bad">避免</span> | 常见 ECB、固定 IV、密钥直接用字符串 | 配方层 API |

!!! question "怎么判断一个库靠不靠谱？"

    看五件事：最近一次发布是什么时候？有没有安全公告和漏洞响应流程？有没有公开的审计报告？
    有没有大项目在用？文档里的示例是不是用的 AEAD 和安全随机数？

## 用库时的习惯

<ol class="hc-steps">
<li><b>先找配方层</b>：能用 <code>secretbox</code> / <code>Fernet</code> / Tink 解决，就不要碰原语。</li>
<li><b>读官方文档的示例</b>，不要从搜索结果或旧博客里复制代码。</li>
<li><b>锁定版本并及时升级</b>：密码库的安全更新要第一时间跟进。</li>
<li><b>不要包一层"公司内部加密工具类"再到处传</b>，除非有懂行的人维护它。</li>
<li><b>AI 生成的密码学代码同样要审</b>：对照「常见错误」一页，检查模式、nonce、随机数来源。</li>
</ol>

!!! tip "最佳实践"

    - 默认选择：**libsodium 或 Tink**；Python 用 `cryptography`，Go 用标准库，浏览器用 Web Crypto。
    - 优先 **配方层**，原语层只在必要时使用。
    - 远离停止维护的库（PyCrypto、crypto-js）和任何手写实现。
    - 依赖锁版本、开自动安全更新、关注所用库的安全公告。
    - 需要后量子算法时，确认库已实现 **正式标准版**（ML-KEM / ML-DSA），而不是早期草案版的 Kyber / Dilithium。

下一步：[学习资源](../resource/book.md)
