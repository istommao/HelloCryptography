---
comments: true
---

# PAKE（SRP / OPAQUE）

!!! abstract "一句话"

    **PAKE 让双方只凭一个口令就协商出强密钥，而口令本身从不出门。** 你家 Wi-Fi 的 WPA3 就在用它；网站登录的最新方案叫 OPAQUE。

## 普通口令登录的问题

即使有 TLS，你输入的口令还是会 **以明文形态到达服务器**，再由服务器做哈希比对。

```mermaid
flowchart LR
    U["用户<br/>输入口令"] -->|"TLS 加密通道"| S["服务器<br/>解密后看到明文口令"]
    S --> H["计算哈希并比对"]
    S -.->|"日志、内存、被入侵的进程"| X["口令泄露 😱"]
```

风险点：

- 服务器被入侵或日志写错，明文口令直接暴露（大公司也出过这种事故）。
- TLS 被中间人（假证书、企业代理）拆开时，口令一览无余。
- 钓鱼网站照样能收走口令。

## PAKE 的想法

PAKE（Password-Authenticated Key Exchange，口令认证密钥交换）：

> 把口令"揉进"密钥交换里。口令对了，双方得到同一把会话密钥；口令不对，什么都得不到。

<div class="grid cards" markdown>

-   :material-eye-off:{ .lg .middle } **口令不上线**

    ---

    网络上传的只是和口令相关的"盲化"数值，看不出口令。

-   :material-shield-lock:{ .lg .middle } **窃听者无法离线爆破**

    ---

    录下全部流量也没法在本地一个个试口令。

-   :material-numeric-1-circle:{ .lg .middle } **在线每次只能猜一个**

    ---

    攻击者只能老老实实连上来猜，每次握手验证一个候选，很容易被限流。

-   :material-handshake:{ .lg .middle } **顺带双向认证**

    ---

    握手成功说明 **双方** 都知道口令（或其验证数据），服务器也被认证了。

</div>

## 两大类

| | 对称 PAKE（Balanced） | 非对称 PAKE（Augmented，aPAKE） |
| --- | --- | --- |
| 双方存什么 | 都持有口令本身 | 客户端记口令，服务器只存 **验证数据** |
| 服务器被拖库 | 口令直接泄露 | 攻击者还得离线爆破 |
| 典型场景 | 设备配对、Wi-Fi | 网站 / App 登录 |

常见协议：

| 协议 | 类型 | 状态 | 用在哪 |
| --- | --- | --- | --- |
| **SRP** | 非对称 | <span class="hc-tag warn">老牌</span> | 1998 年提出，Apple、1Password 等长期使用 |
| **Dragonfly / SAE** | 对称 | <span class="hc-tag new">在用</span> | WPA3 Wi-Fi 的握手 |
| **SPAKE2 / SPAKE2+** | 对称 / 非对称 | <span class="hc-tag new">在用</span> | 设备配对，如智能家居标准 Matter |
| **CPace** | 对称 | <span class="hc-tag ok">推荐</span> | IETF CFRG 选出的对称 PAKE |
| **OPAQUE** | 非对称 | <span class="hc-tag ok">推荐</span> | IETF CFRG 选出的非对称 PAKE（RFC 9807） |

## OPAQUE：服务器从不见口令

SRP 等老方案有个弱点：**盐是公开发给客户端的**。攻击者可以提前针对某个用户算好字典表，一旦拖库立刻查表（预计算攻击）。

OPAQUE 用一个叫 **OPRF**（不经意伪随机函数）的工具堵上了这个洞：

- 客户端把口令 **盲化** 后发给服务器；
- 服务器用自己的密钥算一下，**但不知道算的是什么**；
- 客户端去盲，得到一把只有"口令对 + 服务器参与"才能算出的强密钥。

### 注册

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    Note over C: 口令 pw → 盲化
    C->>S: 盲化后的口令
    Note over S: 用该用户专属的 OPRF 密钥计算
    S->>C: 计算结果
    Note over C: 去盲 + 口令拉伸（如 Argon2） → 强密钥 rwd
    Note over C: 用 rwd 封装自己的长期密钥 → 信封
    C->>S: 信封 + 客户端公钥
    Note over S: 保存：OPRF 密钥、信封、客户端公钥
```

### 登录

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: 盲化后的口令 + 临时公钥
    S->>C: OPRF 结果 + 信封 + 临时公钥
    Note over C: 去盲 → rwd → 打开信封，取回长期密钥
    Note over C,S: 用长期密钥 + 临时密钥做带认证的密钥交换
    C->>S: 确认消息
    Note over C,S: 双方得到相同的会话密钥
```

口令错了会怎样？`rwd` 算出来就是错的，**信封打不开**，握手无法完成。

服务器被拖库会怎样？攻击者拿到的数据 **必须从零开始** 逐个口令爆破，没法提前准备。

## 都用在哪

<div class="grid cards" markdown>

-   :material-wifi:{ .lg .middle } **WPA3 Wi-Fi**

    ---

    用 SAE 取代 WPA2 的预共享密钥握手。抓到握手包也无法离线爆破 Wi-Fi 密码。

-   :material-devices:{ .lg .middle } **设备配对**

    ---

    扫码、输入 6 位配对码：短短的数字通过 PAKE 变成强密钥。

-   :material-cloud-lock:{ .lg .middle } **加密备份的口令保护**

    ---

    用口令（或 PIN）保护端到端加密备份的密钥，服务器配合硬件限制尝试次数。

-   :material-login:{ .lg .middle } **零知识登录**

    ---

    密码管理器一类产品：服务商从设计上就无法得知你的主口令。

</div>

!!! warning "PAKE 不是万能的"

    - **弱口令还是弱**：PAKE 只是逼攻击者"在线猜"，服务器必须配合限流和锁定。
    - **实现很讲究**：WPA3 刚推出时就被发现时序侧信道（Dragonblood）。务必用常数时间的成熟实现。
    - **防不了键盘记录**：口令在客户端输入的那一刻仍可能被木马偷走。

!!! tip "最佳实践"

    - 做网站登录的优先级：**[Passkeys](passkeys.md) ＞ 口令 + [Argon2id](../kdf/password_hashing.md) + TLS ＞ 自己上 PAKE**。
    - 确实需要"服务器不能见到口令"（密码管理器、加密备份）时，选 **OPAQUE**。
    - 设备配对、短码配网选 **CPace** 或 **SPAKE2+**。
    - 新项目不要再选 SRP；已有的 SRP 系统至少使用 2048 位以上的群和现代哈希。
    - 一律使用成熟库，不要照着论文自己写。

下一步：[算法选择速查表](../best_practice/index.md)
