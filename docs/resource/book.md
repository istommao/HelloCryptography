---
comments: true
---

# 📚 密码学书籍

!!! abstract "一句话"

    先读一本 **故事书** 建立兴趣，再读一本 **图解 / 实战书** 学会正确使用，最后按需啃 **理论教材**。不必从头读到尾，带着问题翻最有效。

## 本书作者的入门两本

<div class="grid cards" markdown>

-   **现代密码学理论与实践**

    ---

    [![现代密码学理论与实践](book.assets/book2.jpeg){ width="220" }](https://book.douban.com/subject/1172109/){ target="_blank" }

    毛文波 著。从"教科书式密码"讲到"实际能用的密码"，偏理论，适合进阶。

-   **图解密码技术**

    ---

    [![图解密码技术](book.assets/book1.jpeg){ width="220" }](https://book.douban.com/subject/26265544/){ target="_blank" }

    结城浩 著。大量插图，零基础友好，中文读者最常见的第一本书。

</div>

## 阅读路线

```mermaid
flowchart LR
    A["兴趣<br/>《码书》"] --> B["入门<br/>《图解密码技术》"]
    B --> C["实战<br/>Real-World Cryptography<br/>Serious Cryptography"]
    C --> D["理论<br/>Boneh 与 Shoup<br/>Katz 与 Lindell"]
```

## 入门：先建立直觉

| 书名 | 作者 | 一句话推荐 |
| --- | --- | --- |
| 《码书》（The Code Book） | Simon Singh | 从古埃及到量子密码的密码史，像小说一样好读，不需要任何数学 |
| 《图解密码技术》 | 结城浩 | 一张图一个概念，把对称、公钥、哈希、签名、证书串起来 |
| Crypto 101 | Laurens Van Houtven | 免费电子书，面向程序员，从 XOR 一路讲到 TLS，可在 [crypto101.io](https://www.crypto101.io/){ target="_blank" } 下载 |

## 实战：学会"正确地用"

| 书名 | 作者 | 一句话推荐 |
| --- | --- | --- |
| 《深入浅出密码学》（Real-World Cryptography） | David Wong | 讲的是今天真正在用的东西：AEAD、TLS 1.3、Signal、后量子、零知识证明 |
| Serious Cryptography | Jean-Philippe Aumasson | 每章都有"哪里会出错"，兼顾原理与工程，第二版补充了后量子内容 |
| 《密码工程》（Cryptography Engineering） | Ferguson、Schneier、Kohno | 教你像工程师一样思考：系统怎么设计才不容易出事。部分算法选择已过时，思想不过时 |
| Understanding Cryptography | Christof Paar、Jan Pelzl | 配套有完整的公开课视频，讲解算法内部结构非常清楚 |

!!! info "两本《深入浅出密码学》"

    中文书名《深入浅出密码学》同时被用于 David Wong 的 Real-World Cryptography 和 Paar 的 Understanding Cryptography 的译本，购买时请看清原书名和作者。

## 理论：想知道"为什么安全"

| 书名 | 作者 | 一句话推荐 |
| --- | --- | --- |
| A Graduate Course in Applied Cryptography | Dan Boneh、Victor Shoup | 斯坦福教材，严谨又贴近实际，持续更新，可在 [toc.cryptobook.us](https://toc.cryptobook.us/){ target="_blank" } 免费阅读 |
| Introduction to Modern Cryptography | Jonathan Katz、Yehuda Lindell | 可证明安全的标准教材，定义、假设、证明三部曲 |
| 《密码编码学与网络安全》 | William Stallings | 经典大学教材，覆盖面广，适合当参考手册查阅 |
| 《现代密码学理论与实践》 | 毛文波 | 强调"教科书密码"与"实用密码"的差距 |

## 怎么读

<ol class="hc-steps">
<li><b>别从理论教材开始。</b>先知道密码学能做什么、哪里容易用错，再回头补数学。</li>
<li><b>边读边跑代码。</b>每学一个算法，用本书的示例或标准库亲手调用一次。</li>
<li><b>做题巩固。</b>配合 Cryptopals、CryptoHack 这类练习平台，亲手攻击一遍。</li>
<li><b>注意出版年份。</b>2015 年以前的书里，算法推荐（如 CBC、RSA 加密、SHA-1）多半已经过时。</li>
</ol>

!!! tip "最佳实践"

    - 时间有限只读一本：选 **Real-World Cryptography**。
    - 配套的课程与练习平台见 [密码学视频](video.md)，常用命令见 [工具箱](tools.md)。
    - 想打理论基础：选 **Boneh & Shoup**，免费而且最新。
    - 书里的"推荐算法"以出版时间为准，最新结论看本书的 [算法选择速查表](../best_practice/index.md)。
