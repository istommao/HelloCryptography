---
comments: true
---

# 国密算法

!!! abstract "一句话"

    **国密 = 中国国家密码管理局发布的一整套商用密码算法。** 有合规要求（金融、政务、关键基础设施等）时用它；它与国际算法一一对应，原理相通，学过前面的章节就能快速上手。

## 一张表认识国密家族

"SM" 是"商密"（商用密码）的拼音缩写。最常用的是 **SM2、SM3、SM4** 三件套。

| 国密算法 | 类型 | 对应的国际算法 | 用途 |
| --- | --- | --- | --- |
| [**SM2**](sm2.md) | 椭圆曲线公钥密码 | ECDSA / ECDH / ECIES | 数字签名、密钥交换、公钥加密 |
| [**SM3**](sm3.md) | 哈希函数 | SHA-256 | 摘要、签名前的杂凑、HMAC |
| [**SM4**](sm4.md) | 分组密码 | AES-128 | 数据加密 |
| [SM9](sm9_zuc.md) | 标识密码 | IBE / IBS | 直接用邮箱、手机号当公钥 |
| [ZUC](sm9_zuc.md) | 流密码 | SNOW 3G、AES-CTR | 4G / 5G 移动通信加密 |
| SM1、SM7 | 分组密码 | — | 算法不公开，只存在于芯片中 |

它们在一次安全通信里的分工，和国际算法完全一样：

```mermaid
flowchart LR
    A["SM2<br/>身份认证 + 协商密钥"] --> B["SM3<br/>摘要与密钥派生"]
    B --> C["SM4<br/>加密传输的数据"]
```

## 发展脉络

<ul class="hc-timeline">
<li><b>2006</b> SM4（当时叫 SMS4）随无线局域网标准公开</li>
<li><b>2010</b> SM2、SM3 发布</li>
<li><b>2011</b> ZUC 成为 4G LTE 的国际标准算法之一</li>
<li><b>2012</b> 一批密码行业标准（GM/T）集中发布</li>
<li><b>2016</b> SM9 发布；SM2、SM3、SM4 升级为国家标准（GB/T）</li>
<li class="new"><b>2020</b> 《中华人民共和国密码法》于 1 月 1 日施行</li>
<li class="new"><b>2021</b> RFC 8998 发布，TLS 1.3 有了国密套件</li>
</ul>

SM2、SM3、SM4、SM9、ZUC 的算法细节 **全部公开**，并已陆续被纳入 ISO/IEC 国际标准。

## 法规：什么时候必须用

《密码法》把密码分成三类：

<div class="grid cards" markdown>

-   :material-shield-lock:{ .lg .middle } **核心密码 / 普通密码**

    ---

    用于保护 **国家秘密**，由国家密码管理部门严格统一管理，与普通开发者无关。

-   :material-bank:{ .lg .middle } **商用密码**

    ---

    用于保护 **不属于国家秘密** 的信息。公民、法人和其他组织都可以依法使用，本章说的国密算法都属于这一类。

</div>

!!! info "合规场景"

    金融、政务、能源、电信等领域的关键信息系统，按规定需要使用商用密码，并通过安全性评估（俗称"密评"）。

    没有这类要求的普通互联网应用，可以自由选择国际算法或国密算法。

## 协议与实现

**协议层**：国密版的 HTTPS 有两条路线。

| 协议 | 说明 |
| --- | --- |
| TLCP（国密 TLS） | 国家标准的传输层密码协议，特点是 **双证书**：一张签名证书 + 一张加密证书 |
| TLS 1.3 国密套件 | RFC 8998 定义，如 `TLS_SM4_GCM_SM3`，沿用标准 TLS 1.3 的握手流程 |

**常用实现**：

<div class="grid cards" markdown>

-   :material-code-braces:{ .lg .middle } **OpenSSL**

    ---

    1.1.1 起内置 SM2 / SM3 / SM4，最容易获得。

-   :material-cube-outline:{ .lg .middle } **GmSSL**

    ---

    国内最早的开源国密工具箱，支持 TLCP 等国密协议。

-   :material-lock:{ .lg .middle } **铜锁 Tongsuo**

    ---

    OpenSSL 的国密增强分支，支持 TLCP 与 TLS 1.3 国密套件。

</div>

## 双栈：国际与国密并存

面向公众的服务，通常不会"二选一"，而是两套都支持，握手时自动协商：

```mermaid
flowchart TD
    C1["国密浏览器 / 专用客户端"] -->|"国密套件<br/>SM2 + SM4 + SM3"| S["服务器<br/>同时部署两套证书"]
    C2["普通浏览器"] -->|"国际套件<br/>ECDHE + AES-GCM + SHA-256"| S
```

这要求系统在设计时就做到 **算法可替换**（密码敏捷性）：算法名、密钥长度不要写死在业务代码里。

## 本章路线

<div class="grid cards" markdown>

-   :material-key-variant:{ .lg .middle } **SM2**

    ---

    椭圆曲线上的签名、密钥交换与加密。

    [:octicons-arrow-right-24: SM2](sm2.md)

-   :material-pound:{ .lg .middle } **SM3**

    ---

    256 位输出的哈希函数。

    [:octicons-arrow-right-24: SM3](sm3.md)

-   :material-view-grid:{ .lg .middle } **SM4**

    ---

    128 位的分组密码。

    [:octicons-arrow-right-24: SM4](sm4.md)

-   :material-radio-tower:{ .lg .middle } **SM9 与 ZUC**

    ---

    标识密码，以及移动通信里的流密码。

    [:octicons-arrow-right-24: SM9 与 ZUC](sm9_zuc.md)

</div>

!!! tip "最佳实践"

    - 先确认需求：有合规要求就用国密，没有则国际算法和国密都可以。
    - 国密算法的"用法规则"与国际算法相同：SM4 要配认证模式、SM2 签名的随机数不能重复、口令不能直接当密钥。
    - 使用成熟实现（OpenSSL、GmSSL、铜锁，或通过认证的密码模块），不要自己实现算法。
    - 合规项目里，算法实现和密码产品通常还需要相应的检测认证，提前和合规团队确认。
    - 架构上保持算法可替换，方便国际 / 国密双栈，以及将来迁移到 [后量子密码](../pqc/index.md)。

下一步：[SM2](sm2.md)
