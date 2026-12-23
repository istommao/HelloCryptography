---
comments: true
---

# PKI 与信任链

!!! abstract "一句话"

    **PKI（公钥基础设施）是让"证书可信"的一整套制度**：谁能签发、怎么签发、出了事怎么撤销、谁来监督。技术只占一半，另一半是规则和审计。

## 谁在参与

```mermaid
flowchart LR
    CA["证书颁发机构 CA<br/>核实身份、签发证书"]
    SUB["订户<br/>网站 / 服务"]
    RP["依赖方<br/>浏览器 / 客户端"]
    TS["信任库<br/>系统与浏览器预装的根证书"]
    SUB -->|"申请证书"| CA
    CA -->|"签发证书"| SUB
    SUB -->|"握手时出示证书"| RP
    TS -->|"决定信任哪些 CA"| RP
```

- **CA** 的权力来自被收进 **信任库**。
- 信任库由操作系统和浏览器厂商维护：Apple、Google、Microsoft、Mozilla。
- CA 必须遵守行业组织 CA/B 论坛制定的规则并接受审计，否则会被"踢出去"。

## ACME：证书签发自动化

过去申请证书要填表、付费、等邮件。2015 年起 Let's Encrypt 提供免费证书，并推动了 ACME 协议标准化，一切变成了全自动：

```mermaid
sequenceDiagram
    participant C as ACME 客户端
    participant CA as CA
    C->>CA: 我要 example.com 的证书
    CA->>C: 证明你控制这个域名（挑战）
    Note over C: 在网站或 DNS 上放置指定内容
    CA->>C: 验证通过
    C->>CA: 提交证书签名请求 CSR
    CA->>C: 签发证书
    Note over C: 到期前自动重复以上流程
```

今天绝大多数网站的 HTTPS 证书都是这样自动签发和续期的。

## 吊销：PKI 最难的问题

私钥泄露了，证书却还没过期，怎么办？这个问题折腾了业界二十多年：

| 方案 | 做法 | 问题 |
| --- | --- | --- |
| **CRL** 吊销列表 | CA 定期发布"作废名单" | 名单越来越大，更新不及时 |
| **OCSP** 在线查询 | 每次访问都问 CA 一次 | 慢、泄露用户访问了哪些网站、CA 宕机怎么办 |
| **OCSP Stapling** | 服务器代查，把结果随握手一起出示 | 需要服务器正确配置，部署率不理想 |
| **短有效期证书** | 证书只活几天，泄露了也很快自然失效 | 必须完全自动化 |

行业的答案越来越明确：**与其费力吊销，不如让证书活得短**。

- Let's Encrypt 在 2025 年停止了 OCSP 服务，并在 2026 年初正式开放有效期约 6 天的短期证书（可选）。
- 浏览器改用厂商汇总、压缩后推送的吊销数据，不再逐个在线查询。

## 证书有效期越来越短

CA/B 论坛已通过决议，分阶段缩短公网 TLS 证书的最长有效期：

<div class="hc-stats">
<div><b>398 天</b><span>此前</span></div>
<div><b>200 天</b><span>2026 年 3 月起</span></div>
<div><b>100 天</b><span>2027 年 3 月起</span></div>
<div><b>47 天</b><span>2029 年 3 月起</span></div>
</div>

!!! warning "结论：必须自动化"

    47 天的证书意味着大约每月续一次。任何还靠"日历提醒 + 手工上传"的流程都撑不下去。

## 证书透明度（CT）

CA 要是签错了、或被黑客利用签发了假证书，谁能发现？

**证书透明度（Certificate Transparency）** 要求每张证书都登记到公开的、只能追加的日志里：

```mermaid
flowchart LR
    CA["CA 签发证书"] --> LOG["公开的 CT 日志<br/>基于 Merkle 树，只能追加"]
    LOG --> SCT["返回登记凭证 SCT"]
    SCT --> B["浏览器<br/>没有 SCT 的证书不认"]
    LOG --> MON["域名所有者 / 监控服务<br/>发现冒名签发的证书"]
```

- 日志用 [Merkle 树](../hashing/merkle.md) 保证记录无法被偷偷删改。
- 你可以订阅自己域名的 CT 监控：有人签发了你域名的证书，你会第一时间知道。

## 信任崩塌的时刻

<ul class="hc-timeline">
<li class="bad"><b>2011</b> 荷兰 CA DigiNotar 被入侵，攻击者签发了数百张假证书（包括 google.com），该 CA 被全面移除并破产</li>
<li><b>2013</b> 证书透明度（CT）规范发布，随后逐步成为浏览器的强制要求</li>
<li><b>2015</b> Let's Encrypt 上线，HTTPS 开始普及</li>
<li class="bad"><b>2017</b> 因多年违规签发，主流浏览器宣布逐步不再信任 Symantec 旗下的证书，至 2018 年完成</li>
<li class="bad"><b>2024</b> 因持续的合规问题，Chrome 等宣布不再信任 Entrust 新签发的证书</li>
<li class="new"><b>2025</b> CA/B 论坛通过 47 天有效期路线图</li>
</ul>

教训：**信任库里任何一个 CA 出问题，都能危及所有网站**。CT 和严格的规则就是为此而生。

## 私有 PKI 与 mTLS

公网 PKI 之外，企业内部通常自己当 CA：

<div class="grid cards" markdown>

-   :material-swap-horizontal-bold:{ .lg .middle } **mTLS 双向认证**

    ---

    不只是客户端验证服务器，服务器也验证客户端的证书。微服务之间、零信任网络常用。

-   :material-office-building-cog:{ .lg .middle } **私有 CA**

    ---

    自建根证书，只在内部设备上信任。可用 step-ca、Vault PKI、云厂商的私有 CA 服务。

</div>

内部证书可以签得很短（几小时到几天），完全靠自动化轮换。

## 后量子时代的挑战

一次 TLS 握手要传输好几个签名和公钥。换成抗量子的 [ML-DSA](../pqc/ml_dsa.md) 后，体积会大出一两个数量级：

<div class="hc-stats">
<div><b>64 B</b><span>ECDSA P-256 签名</span></div>
<div><b>2420 B</b><span>ML-DSA-44 签名</span></div>
<div><b>约 65 B</b><span>P-256 公钥</span></div>
<div><b>1312 B</b><span>ML-DSA-44 公钥</span></div>
</div>

所以业界一边先完成密钥交换的后量子迁移，一边在研究体积更小的证书新方案。详见 [迁移路线](../pqc/migration.md)。

!!! tip "最佳实践"

    - 证书签发与续期 **全自动**（ACME），把"证书过期"从事故清单里划掉。
    - 订阅自己域名的 **CT 监控**。
    - 用 DNS 的 CAA 记录限定"哪些 CA 可以为我的域名签发证书"。
    - 内部服务用 **私有 CA + 短有效期证书**，不要把内部系统暴露给公网 PKI。
    - 不要依赖吊销来兜底：缩短有效期、保护好私钥才是根本。

下一步：[混合密码学](../hybrid/index.md)
