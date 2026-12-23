---
comments: true
hide:
  - footer
---

<div class="hc-hero" markdown>

<h1 align="center"> 《 Hello，密码学 》 </h1>

<p align="center"> 图文并茂、能运行、可讨论的<br/>密码学入门教程 </p>

<p align="center" class="hc-hero-sub"> 从凯撒密码到后量子密码，一本书看懂「数据是怎么被保护的」 </p>

<p align="center" markdown>
[开始阅读](chapter_preface/about_the_book.md){ .md-button .md-button--primary }
[算法速查表](best_practice/index.md){ .md-button }
</p>

</div>

---

<div class="grid cards" markdown>

-   :material-image-multiple:{ .lg .middle } **图解优先**

    ---

    每个概念先看图再看字。流程图、时序图、手绘插图，把抽象的数学变成看得见的过程。

-   :material-code-braces:{ .lg .middle } **代码可运行**

    ---

    Python、JavaScript、Go 三种语言，只演示「正确用法」，复制就能跑。

-   :material-shield-check:{ .lg .middle } **紧跟最佳实践**

    ---

    每页结尾都有可直接照做的建议：该用什么、别用什么，覆盖到后量子时代。

</div>

## 全书地图

```mermaid
flowchart LR
    A["入门<br/>历史 · 概念 · 基础"] --> B["积木<br/>随机数 · 哈希 · 对称 · 非对称"]
    B --> C["组合<br/>MAC · AEAD · KDF · 签名 · 混合加密"]
    C --> D["协议<br/>TLS · Signal · SSH · Passkeys"]
    D --> E["前沿<br/>后量子 · 零知识 · 同态加密"]
    C --> F["落地<br/>最佳实践 · 密钥管理"]
```

<div class="grid cards" markdown>

-   :material-history:{ .lg .middle } **密码学简介**

    ---

    两千年攻防史，以及现代密码学到底在保护什么。

    [:octicons-arrow-right-24: 从这里开始](chapter_preface/index.md)

-   :material-calculator-variant:{ .lg .middle } **基础知识**

    ---

    字节与编码、模运算、困难问题，够用就好。

    [:octicons-arrow-right-24: 补基础](basics/index.md)

-   :material-dice-multiple:{ .lg .middle } **随机数**

    ---

    一切密钥的源头，也是最容易翻车的地方。

    [:octicons-arrow-right-24: 随机数](random_numbers/intro.md)

-   :material-fingerprint:{ .lg .middle } **Hash 算法**

    ---

    数据的指纹：SHA-2、SHA-3、BLAKE3 与 Merkle 树。

    [:octicons-arrow-right-24: 哈希](hashing/index.md)

-   :material-check-decagram:{ .lg .middle } **消息认证码**

    ---

    有没有被改过？是不是你发的？HMAC 来回答。

    [:octicons-arrow-right-24: MAC](mac/index.md)

-   :material-lock:{ .lg .middle } **对称密码学**

    ---

    AES、ChaCha20、分组模式，以及今天的默认选择 AEAD。

    [:octicons-arrow-right-24: 对称加密](symmetric/index.md)

-   :material-form-textbox-password:{ .lg .middle } **密钥派生与口令**

    ---

    HKDF 派生密钥，Argon2id 保存口令。

    [:octicons-arrow-right-24: KDF](kdf/index.md)

-   :material-key-variant:{ .lg .middle } **非对称密码学**

    ---

    RSA、Diffie-Hellman、椭圆曲线、X25519 与 Ed25519。

    [:octicons-arrow-right-24: 公钥密码](asymmetric/index.md)

-   :material-certificate:{ .lg .middle } **数字签名与 PKI**

    ---

    签名、证书、信任链：凭什么相信这把公钥？

    [:octicons-arrow-right-24: 签名与证书](signature/index.md)

-   :material-vector-combine:{ .lg .middle } **混合密码学**

    ---

    公钥协商密钥 + 对称加密数据：HPKE 与信封加密。

    [:octicons-arrow-right-24: 混合加密](hybrid/index.md)

-   :material-handshake:{ .lg .middle } **密码协议**

    ---

    TLS 1.3、端到端加密、SSH、WireGuard、Passkeys、JWT。

    [:octicons-arrow-right-24: 协议](protocols/index.md)

-   :material-atom:{ .lg .middle } **后量子密码学**

    ---

    量子计算机来了怎么办：ML-KEM、ML-DSA 与迁移路线。

    [:octicons-arrow-right-24: 后量子](pqc/index.md)

-   :material-flask:{ .lg .middle } **前沿密码学**

    ---

    秘密分享、多方计算、零知识证明、同态加密。

    [:octicons-arrow-right-24: 前沿](advanced/index.md)

-   :material-flag-variant:{ .lg .middle } **国密算法**

    ---

    SM2、SM3、SM4、SM9 与 ZUC，和国际算法逐一对照。

    [:octicons-arrow-right-24: 国密](gm/index.md)

-   :material-rocket-launch:{ .lg .middle } **最佳实践**

    ---

    算法速查表、常见错误、著名漏洞复盘、密钥管理。

    [:octicons-arrow-right-24: 直接看结论](best_practice/index.md)

-   :material-book-open-variant:{ .lg .middle } **学习资源**

    ---

    书籍、视频、工具箱与术语表。

    [:octicons-arrow-right-24: 资源](resource/book.md)

</div>

!!! tip "时间紧？只看这三页"

    [算法选择速查表](best_practice/index.md) → [认证加密 AEAD](symmetric/aead.md) → [常见错误](best_practice/pitfalls.md)

## 致谢

灵感来源于开源项目《Hello, 算法》[krahets/hello-algo](https://www.hello-algo.com/)。

内容有误或想补充其他语言的实现？欢迎到 [GitHub](https://github.com/istommao/HelloCryptography) 提 Issue 或 PR。
