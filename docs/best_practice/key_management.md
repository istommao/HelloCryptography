---
comments: true
---

# 密钥管理

!!! abstract "一句话"

    **算法是公开的，安全全压在密钥上。** 选对算法只要五分钟，管好密钥是一辈子的事：放哪、谁能用、多久换、丢了怎么办。

## 密钥的一生

```mermaid
flowchart LR
    G["① 生成<br/>系统 CSPRNG"] --> D["② 分发<br/>安全通道 / 密钥交换"]
    D --> S["③ 存储<br/>KMS / HSM / 钥匙串"]
    S --> U["④ 使用<br/>最小权限 + 审计"]
    U --> R["⑤ 轮换<br/>定期换新"]
    R --> S
    U --> V["⑥ 吊销<br/>泄露时立即停用"]
    V --> X["⑦ 销毁<br/>彻底删除"]
```

每个环节各有一条铁律：

| 环节 | 铁律 |
| --- | --- |
| 生成 | 只用 [系统 CSPRNG](../random_numbers/intro.md)，或直接在 KMS / HSM 内部生成 |
| 分发 | 密钥不走聊天软件、邮件、工单 |
| 存储 | 密钥和它保护的数据 **分开放** |
| 使用 | 谁在什么时候用了哪把密钥，要有日志 |
| 轮换 | 轮换必须是日常操作，而不是"出事了才第一次做" |
| 吊销 | 提前准备好流程，泄露当天能在一小时内完成 |
| 销毁 | 包括备份、日志、旧机器上的副本 |

## 密钥放哪

从上到下，越来越危险：

| 位置 | 评价 | 说明 |
| --- | --- | --- |
| **HSM / 云 KMS** | <span class="hc-tag ok">推荐</span> | 密钥不出硬件边界，应用只能"请它加解密"，自带审计和权限 |
| **TPM / Secure Enclave / 系统钥匙串** | <span class="hc-tag ok">推荐</span> | 终端设备上的首选：Keychain、Android Keystore、DPAPI |
| **秘密管理服务** | <span class="hc-tag ok">推荐</span> | Vault、云 Secrets Manager；或用 SOPS + age 把加密后的配置放进 Git |
| 环境变量 | <span class="hc-tag warn">勉强</span> | 会出现在进程列表、崩溃转储、调试日志里；只作为注入的最后一跳 |
| 配置文件（明文） | <span class="hc-tag bad">禁止</span> | 备份、镜像、运维拷贝都会带走它 |
| 源代码 / Git 仓库 | <span class="hc-tag bad">禁止</span> | 历史记录删不干净，仓库一公开就全网可搜 |

!!! danger "已经提交到 Git 的密钥"

    **删掉那次提交不算完事。** 只要推送过，就当它已经泄露：先轮换密钥，再清理历史。
    用 gitleaks、trufflehog 之类的工具在提交前和 CI 里自动扫描。

## 密钥分层与信封加密

不要让一把主密钥直接加密所有数据。分成两层：

```mermaid
flowchart TD
    KEK["主密钥 KEK<br/>锁在 KMS / HSM 里，永不导出"] -->|"加密"| DEK1["数据密钥 DEK 1"]
    KEK -->|"加密"| DEK2["数据密钥 DEK 2"]
    KEK -->|"加密"| DEK3["数据密钥 DEK 3"]
    DEK1 -->|"加密"| D1["文件 A"]
    DEK2 -->|"加密"| D2["文件 B"]
    DEK3 -->|"加密"| D3["数据库记录"]
```

- 每份数据用一把随机的 **数据密钥（DEK）**，在本地用 AEAD 加密，速度快。
- DEK 再被 **主密钥（KEK）** 加密，和密文存在一起。
- 轮换主密钥时，只需重新加密一堆很小的 DEK，不用动海量数据。

细节见 [信封加密](../hybrid/envelope.md)。

## 一钥一用

同一把密钥既拿来加密、又拿来算 MAC、还拿来派生别的东西，迟早出问题。

做法：保管 **一把主密钥**，用 [HKDF](../hybrid/hkdf.md) 按用途派生子密钥，`info` 参数写清楚用途：

<div class="hc-blocks">
<span class="k">主密钥</span><span class="op">→ HKDF →</span><span class="c">app/v1/encrypt</span><span class="c">app/v1/mac</span><span class="c">app/v1/session-token</span>
</div>

子密钥之间互相独立：泄露一把，推不出其他的，更推不回主密钥。

## 轮换与密码敏捷性

要想平滑换密钥、换算法，密文必须 **自己说明自己是怎么加密的**：

<div class="hc-blocks">
<span>version</span><span class="k">key_id</span><span class="p">nonce</span><span class="c">ciphertext</span><span class="c">tag</span>
</div>

<p class="hc-cap">一个带版本和密钥 ID 的密文格式</p>

<ol class="hc-steps">
<li>生成新密钥，分配新的 <code>key_id</code>。</li>
<li>新数据一律用新密钥加密；旧密钥只用于解密。</li>
<li>后台任务把旧数据逐步重新加密（或在下次读取时顺手做）。</li>
<li>确认没有旧 <code>key_id</code> 的密文后，销毁旧密钥。</li>
</ol>

这种"随时能换"的能力叫 **密码敏捷性（crypto agility）**。它也是 [后量子迁移](../pqc/migration.md) 的前提。

| 密钥类型 | 建议的轮换节奏 |
| --- | --- |
| 会话密钥 | 每次连接都是新的 |
| 数据密钥 DEK | 每个对象一把，或按数据量 / 时间滚动 |
| 主密钥 KEK | 一年左右，开启 KMS 自动轮换 |
| API 密钥、访问令牌 | 越短越好，能用短期凭证就别用长期密钥 |
| TLS 证书 | 自动续期，有效期正在全行业缩短 |

## 备份与分割

主密钥丢了，数据就永远打不开了；可备份多了，泄露面又变大。

- 备份密钥本身也要加密，且存放在 **另一个信任域**（另一个账号、离线介质）。
- 特别关键的根密钥可以用 [Shamir 秘密分享](../advanced/secret_sharing.md) 拆成多份，例如 5 人中任意 3 人到场才能恢复。
- 定期演练恢复：**没恢复成功过的备份不算备份**。

## 泄露了怎么办

<ol class="hc-steps">
<li><b>止血</b>：立刻吊销 / 停用泄露的密钥，签发新密钥。</li>
<li><b>评估</b>：查审计日志，这把密钥从何时起可能被别人使用？保护了哪些数据？</li>
<li><b>补救</b>：重新加密受影响的数据；让相关会话、令牌、证书全部失效。</li>
<li><b>通知</b>：按法规和合同要求告知受影响的用户与监管方。</li>
<li><b>复盘</b>：密钥是怎么漏出去的？把这条路堵死。</li>
</ol>

!!! tip "最佳实践"

    - 密钥进 **KMS / HSM / 系统钥匙串**，绝不进代码和 Git。
    - 用 **信封加密** 分层，用 **HKDF** 做到一钥一用。
    - 密文格式带 **版本号 + 密钥 ID**，把轮换做成自动化的日常任务。
    - 权限最小化 + 全量审计日志：能用密钥的人和服务越少越好。
    - 写好并演练 **泄露应急预案** 和 **备份恢复流程**。

下一步：[侧信道与常数时间](side_channel.md)
