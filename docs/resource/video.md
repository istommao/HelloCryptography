---
comments: true
---

# 🎬 密码学视频

!!! abstract "一句话"

    看视频建立直觉，**做题** 才能真正学会。下面按"轻松入门 → 系统课程 → 动手练习"排列。

## 学习路线

```mermaid
flowchart LR
    A["轻松入门<br/>Khan / 3Blue1Brown"] --> B["系统课程<br/>Boneh / Paar"]
    B --> C["专题<br/>ZKP MOOC"]
    B --> D["动手练习<br/>Cryptopals / CryptoHack"]
```

## 轻松入门

### Khan Academy

- <a href="https://zh.khanacademy.org/computing/computer-science/cryptography/crypt/v/caesar-cipher"  target="_blank">Khan密码学</a>

### 可汗学院公开课 - 网易公开课

- <a href="https://open.163.com/newview/movie/free?pid=MFFC3ABMF&mid=MFFC3KUGG" target="_blank">密码学入门</a>

- <a href="https://open.163.com/newview/movie/courseintro?newurl=%2Fspecial%2FKhan%2Fmoderncryptography.html" target="_blank">可汗学院公开课：现代密码学</a>

- <a href="https://open.163.com/newview/movie/courseintro?newurl=MFFC3ABMF" target="_blank">密码学之旅</a>

### 科普频道

| 资源 | 语言 | 难度 | 看点 |
| --- | --- | --- | --- |
| <a href="https://www.3blue1brown.com/" target="_blank">3Blue1Brown</a> | 英语（多有中文字幕） | ⭐ | 用动画讲清"比特币到底怎么运作""256 位安全到底有多安全" |
| <a href="https://www.youtube.com/@Computerphile" target="_blank">Computerphile</a> | 英语 | ⭐~⭐⭐ | 密码学系列短片：AES、哈希、椭圆曲线、TLS、口令存储，一集一个话题 |

## 系统课程

| 课程 | 讲师 | 语言 | 难度 | 特点 |
| --- | --- | --- | --- | --- |
| <a href="https://www.coursera.org/learn/crypto" target="_blank">Cryptography I</a>（Coursera） | Dan Boneh | 英语 | ⭐⭐⭐ | 斯坦福经典课，重视"安全的定义"和常见误用，配套编程作业 |
| Introduction to Cryptography 讲座 | Christof Paar | 英语 | ⭐⭐ | 板书讲解算法内部结构，节奏慢、非常清楚，与教材 Understanding Cryptography 配套（YouTube 可搜到） |
| <a href="https://zk-learning.org/" target="_blank">ZKP MOOC</a> | Dan Boneh 等多位学者 | 英语 | ⭐⭐⭐⭐ | 系统讲解零知识证明：从交互式证明到 SNARK、STARK |

## 动手练习

<div class="grid cards" markdown>

-   :material-sword-cross:{ .lg .middle } **Cryptopals**

    ---

    一套循序渐进的挑战题：亲手攻破 ECB、CBC 填充、弱随机数、RSA 填充……做完就明白"为什么不能自己造密码"。

    [:octicons-arrow-right-24: cryptopals.com](https://cryptopals.com/){ target="_blank" }

-   :material-flag-checkered:{ .lg .middle } **CryptoHack**

    ---

    游戏化的在线练习平台，从编码、XOR 到椭圆曲线、格，带积分和排行榜，对新手友好。

    [:octicons-arrow-right-24: cryptohack.org](https://cryptohack.org/){ target="_blank" }

</div>

## 怎么学效率最高

<ol class="hc-steps">
<li>先看一两个科普视频，知道密码学在解决什么问题。</li>
<li>选 <b>一门</b> 系统课程跟完，不要同时开好几门。</li>
<li>每学完一章，去 Cryptopals 或 CryptoHack 做对应的题。</li>
<li>遇到概念不清，回到本书对应章节或术语表查一下。</li>
</ol>

!!! tip "最佳实践"

    - **攻击一遍才记得住**：亲手破解一次 ECB 或 Nonce 重用，比看十遍"不要这么做"都管用。
    - 视频里的算法推荐可能过时，最新结论以 [算法选择速查表](../best_practice/index.md) 为准。
    - 英语课程可以打开字幕并放慢速度，术语对照 [术语表](glossary.md)。
