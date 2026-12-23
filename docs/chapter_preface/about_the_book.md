---
comments: true
---

# 关于本书

!!! abstract "一句话"

    一本 **图文并茂、代码能跑、结论能直接用** 的密码学入门书：从凯撒密码一路讲到后量子密码。

## 为什么写这本书

从事互联网行业，或多或少会遇到密码学问题：实现一个加密功能、给接口加个签名、存用户口令……

看过一些书、学过一些视频，把自己的积累总结出来，方便以后回顾复习；如果能帮到别人，幸甚。

## 适合谁读

<div class="grid cards" markdown>

-   :material-code-braces:{ .lg .middle } **写代码的人**

    ---

    会任意一门编程语言即可。不需要数学背景，用到的数学在 [基础知识](../basics/index.md) 里现学。

-   :material-help-circle-outline:{ .lg .middle } **"知道要加密，但不知道选啥"的人**

    ---

    每页结尾都有 **最佳实践**，直接告诉你 2026 年该用什么、别用什么。

-   :material-school-outline:{ .lg .middle } **想系统入门的人**

    ---

    按 [学习路线图](roadmap.md) 从头读到尾，就是一门完整的入门课。

</div>

## 每一页长什么样

全书的页面都按同一个节奏展开，读熟一页就读熟了全书：

```mermaid
flowchart LR
    A["一句话<br/>这是什么、该不该用"] --> B["图解<br/>直觉与原理"]
    B --> C["代码<br/>正确用法"]
    C --> D["最佳实践<br/>照着做就行"]
```

赶时间？只看开头的 **一句话** 和结尾的 **最佳实践**。

## 状态标签

算法会"过期"。书里用四种标签标出每个算法今天的处境：

| 标签 | 含义 | 例子 |
| --- | --- | --- |
| <span class="hc-tag ok">推荐</span> | 新项目放心用 | AES-256-GCM、Ed25519、Argon2id |
| <span class="hc-tag warn">遗留</span> | 还没被攻破，但只该为了兼容老系统而用 | 3DES、AES-CBC + HMAC |
| <span class="hc-tag bad">已破解</span> | 存在实际攻击，不要再用 | MD5、SHA-1、DES |
| <span class="hc-tag new">前沿</span> | 新标准或仍在标准化，值得关注 | ML-KEM、AEGIS、全同态加密 |

## 登场人物

密码学的例子里总是这几位老朋友：

| 角色 | 身份 | 能做什么 |
| --- | --- | --- |
| **Alice** | 发送方 | 想给 Bob 发一条秘密消息 |
| **Bob** | 接收方 | 想确认消息真的来自 Alice |
| **Eve** | 窃听者（Eavesdropper） | 只能偷看线路上的数据 |
| **Mallory** | 主动攻击者（Malicious） | 能拦截、篡改、伪造、重放消息 |

```mermaid
flowchart LR
    A["Alice"] -->|"消息"| N(("不可信的网络"))
    N -->|"消息"| B["Bob"]
    E["Eve<br/>偷看"] -.-> N
    M["Mallory<br/>篡改"] -.-> N
```

## 代码环境

书里的示例尽量同时给出三种语言，都只依赖最主流的库：

=== "Python"

    ```bash
    pip install cryptography
    ```

    哈希、HMAC、随机数用标准库（`hashlib` / `hmac` / `secrets`），其余用 [cryptography](https://cryptography.io/)。

=== "JavaScript"

    Node.js 20+ 和现代浏览器都自带 Web Crypto，无需安装：

    ```js
    const digest = await crypto.subtle.digest("SHA-256", new TextEncoder().encode("Hello"));
    ```

=== "Golang"

    绝大多数示例只用标准库 `crypto/...`，少数用官方扩展库：

    ```bash
    go get golang.org/x/crypto
    ```

!!! warning "示例代码 ≠ 生产代码"

    示例为了突出重点，省略了错误处理和密钥存储。书里"手写算法"的片段都只为讲原理，**生产环境请用成熟的库**。

## 一起参与

发现错误、想补充别的语言实现、或者有更好的图解思路，都欢迎到 [GitHub](https://github.com/istommao/HelloCryptography) 提 Issue 或 PR 👏

每页底部也有评论区，可以直接提问和讨论。

!!! tip "阅读建议"

    - 第一次读：顺着 [学习路线图](roadmap.md) 走，数学看不懂先跳过，不影响后面。
    - 带着问题来：直接翻 [算法选择速查表](../best_practice/index.md)。
    - 代码一定要亲手跑一遍，改改参数，看看会发生什么。
    - 记住一条铁律：**不要自己发明密码算法，也尽量不要自己实现**。

下一步：[学习路线图](roadmap.md)
