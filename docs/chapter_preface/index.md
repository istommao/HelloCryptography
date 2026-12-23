---
comments: true
---

# 密码学简介 Cryptography

!!! abstract "一句话"

    密码学研究的是：**在有敌人的环境里，怎样安全地存储和传递信息。** 它不只是"加密"，还包括防篡改、验身份、防抵赖。

## 名字的由来

密码学（Cryptography）一词源于希腊语：

<div class="hc-blocks">
<span class="p">kryptós 隐藏的</span><span class="op">+</span><span class="p">gráphein 书写</span><span class="op">=</span><span class="c">Cryptography 隐秘的书写</span>
</div>

!!! info "密码 ≠ 口令"

    登录时输入的"密码"其实是 **口令（Password）**。密码学里的"密码"指的是 **加密算法（Cipher）**。本书会严格区分这两个词。

## 四大目标

古人只关心"别人看不懂"。今天的密码学要同时解决四个问题：

<div class="grid cards" markdown>

-   :material-eye-off-outline:{ .lg .middle } **机密性 Confidentiality**

    ---

    只有授权的人能看懂内容。

    工具：[对称加密](../symmetric/index.md)、[非对称加密](../asymmetric/index.md)

-   :material-shield-check-outline:{ .lg .middle } **完整性 Integrity**

    ---

    内容被改动（哪怕一个比特）都能被发现。

    工具：[哈希](../hashing/index.md)、[消息认证码](../mac/index.md)

-   :material-account-check-outline:{ .lg .middle } **身份认证 Authentication**

    ---

    确认对面真的是他声称的那个人。

    工具：[消息认证码](../mac/index.md)、[数字签名](../signature/index.md)、[证书](../signature/certificate.md)

-   :material-file-sign:{ .lg .middle } **不可否认 Non-repudiation**

    ---

    发过的消息、签过的字，事后赖不掉。

    工具：[数字签名](../signature/index.md)

</div>

## 密码学全家福

所有内容可以分成三层：底层的 **原语** 像砖块，组合成 **方案**，再搭成我们每天在用的 **协议**。

```mermaid
flowchart LR
    subgraph P["① 原语：砖块"]
        R["随机数"]
        H["哈希函数"]
        S["对称密码"]
        A["非对称密码"]
    end
    subgraph C["② 方案：预制件"]
        MAC["消息认证码 MAC"]
        AEAD["认证加密 AEAD"]
        SIG["数字签名"]
        KEX["密钥交换"]
    end
    subgraph T["③ 协议：房子"]
        TLS["TLS 1.3"]
        E2E["Signal / MLS"]
        SSH["SSH / WireGuard"]
    end
    P --> C --> T
```

浏览器地址栏里的小锁 🔒，背后就是这三层在同时工作。

## 古典 vs 现代

密码学可分为 **古典密码学** 和 **现代密码学**，分水岭大约在 20 世纪 40~70 年代。

| | 古典密码学 | 现代密码学 |
| --- | --- | --- |
| 时间 | 几千年前 ~ 二战 | 1949 年至今 |
| 操作对象 | 字母 | 比特 |
| 目标 | 只管保密 | 保密 + 完整性 + 认证 + 不可否认 + …… |
| 安全靠什么 | 算法保密、设计者的巧思 | 算法公开，**只有密钥保密** |
| 怎么知道安全 | "还没人破" | 数学定义 + 困难问题 + 公开分析 |
| 代表 | 凯撒、维吉尼亚、Enigma | AES、RSA、椭圆曲线、SHA-2 |
| 今天还能用吗 | <span class="hc-tag bad">已破解</span> 只适合学习 | <span class="hc-tag ok">推荐</span> |

!!! quote "维基百科对现代密码学的描述"

    现代密码学不只关注信息 **保密** 问题，还同时涉及信息 **完整性** 验证（消息验证码）、信息发布的 **不可抵赖性**（数字签名），以及在分布式计算中产生的来源于内部和外部的攻击的所有信息安全问题。

## 本章内容

<div class="grid cards" markdown>

-   :material-timeline-clock-outline:{ .lg .middle } **密码学历史**

    ---

    从斯巴达密码棒到后量子标准，一条时间线看完。

    [:octicons-arrow-right-24: 开始阅读](history.md)

-   :material-alphabetical-variant:{ .lg .middle } **古典密码学**

    ---

    凯撒、维吉尼亚、Enigma，以及它们为什么都被破了。

    [:octicons-arrow-right-24: 开始阅读](classic.md)

-   :material-atom:{ .lg .middle } **现代密码学**

    ---

    Kerckhoffs 原则、混淆与扩散、对称与非对称。

    [:octicons-arrow-right-24: 开始阅读](modern.md)

-   :material-speedometer:{ .lg .middle } **安全性如何衡量**

    ---

    "128 位安全"到底是什么意思？

    [:octicons-arrow-right-24: 开始阅读](security.md)

</div>

!!! tip "记住这几点"

    - 密码学 = 机密性 + 完整性 + 身份认证 + 不可否认，**加密只是其中四分之一**。
    - 现代密码学的算法全部公开，安全只靠密钥。
    - 日常开发用的是"方案"和"协议"层（AEAD、TLS），很少需要直接碰原语。
    - 古典密码只用来学习思想，任何场合都不要实际使用。

下一步：[密码学历史](history.md)
