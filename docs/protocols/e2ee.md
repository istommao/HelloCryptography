---
comments: true
---

# 端到端加密（Signal / MLS）

!!! abstract "一句话"

    **端到端加密（E2EE）= 只有聊天双方有密钥，连服务器都解不开。** Signal 协议的"双棘轮"是事实标准，群聊的新标准叫 MLS。

## 传输加密 vs 端到端加密

TLS 只保护 **你到服务器** 这一段，消息在服务器上是明文。E2EE 则是 **从你的设备到对方的设备** 全程密文。

```mermaid
flowchart LR
    subgraph T["传输加密 TLS"]
        A1["Alice"] -->|"密文"| S1["服务器<br/>👀 能看到明文"]
        S1 -->|"密文"| B1["Bob"]
    end
    subgraph E["端到端加密 E2EE"]
        A2["Alice"] -->|"密文"| S2["服务器<br/>🙈 只能转发密文"]
        S2 -->|"密文"| B2["Bob"]
    end
```

难点在于：聊天是 **异步** 的（对方可能离线），而且一聊就是好几年。协议要同时做到：

- 对方不在线也能发起加密会话；
- 某一刻密钥泄露，**以前** 的消息不受影响（前向保密）；
- 某一刻密钥泄露，**以后** 的消息能自动恢复安全（入侵后自愈）。

## Signal 协议的两大件

### ① 初始握手：X3DH → PQXDH

每个用户提前把一批公钥（"预密钥包"）上传到服务器。Alice 想联系离线的 Bob 时，取走 Bob 的预密钥包，做几次 [DH](../asymmetric/dh.md) 并混合结果，得到初始共享密钥。

```mermaid
sequenceDiagram
    participant A as Alice
    participant S as 服务器
    participant B as Bob（离线）
    B->>S: 提前上传：身份公钥 + 签名预密钥 + 一次性预密钥
    A->>S: 我要联系 Bob
    S->>A: Bob 的预密钥包
    Note over A: 多次 DH 混合 → 初始密钥 SK
    A->>S: 我的身份公钥 + 临时公钥 + 第一条密文
    S->>B: （Bob 上线后）转交
    Note over B: 同样的计算 → 相同的 SK
```

- **X3DH**（Extended Triple Diffie-Hellman）：最初的版本，基于 [X25519](../asymmetric/x25519.md)。
- **PQXDH**（2023）：在 X3DH 里再混入一个后量子 KEM（[ML-KEM](../pqc/ml_kem.md)），防"先存后破"。

### ② 双棘轮（Double Ratchet）

棘轮是一种 **只能往一个方向转** 的齿轮。握手之后，密钥就在两个棘轮的带动下不停向前滚：

```mermaid
flowchart TD
    RK["根密钥 Root Key"] -->|"每次收到对方新公钥<br/>做一次 DH"| DH["DH 棘轮<br/>换一条新的链"]
    DH --> CK["链密钥 Chain Key"]
    CK -->|"每发一条消息<br/>过一次 KDF"| CK2["下一个链密钥"]
    CK --> MK1["消息密钥 1<br/>用完即删"]
    CK2 --> MK2["消息密钥 2<br/>用完即删"]
```

| 棘轮 | 什么时候转 | 带来什么 |
| --- | --- | --- |
| **对称棘轮**（KDF 链） | 每发 / 收一条消息 | **前向保密**：旧消息密钥已删，偷到现在的密钥也推不回去 |
| **DH 棘轮** | 每次对话"换人说话" | **入侵后自愈**：混入新的 DH 结果，攻击者被重新甩开 |

### 后量子升级

<ul class="hc-timeline">
<li><b>2013</b> 双棘轮算法诞生（最初叫 Axolotl）</li>
<li><b>2016</b> WhatsApp 全量启用 Signal 协议</li>
<li class="new"><b>2023</b> Signal 上线 PQXDH：初始握手抗量子</li>
<li class="new"><b>2024</b> Apple iMessage 上线 PQ3：握手和后续换钥都抗量子</li>
<li class="new"><b>2025</b> Signal 加入后量子棘轮 SPQR，双棘轮升级为"三棘轮"</li>
</ul>

## 群聊：从 Sender Keys 到 MLS

两人聊天的办法直接搬到群里会很贵：N 个人的群，每次换密钥要操作 N 次。

<div class="grid cards" markdown>

-   :material-account-group:{ .lg .middle } **Sender Keys**

    ---

    每个成员生成一把"发送密钥"，通过两两加密的通道分发给其他人。简单，但有人退群时所有人都得重新分发。

-   :material-file-tree:{ .lg .middle } **MLS（RFC 9420，2023）**

    ---

    把成员排成一棵二叉树（TreeKEM）。更新密钥只需改动从叶子到根的一条路径，开销是 **对数级**，上万人的群也吃得消。

</div>

## 谁在用

| 协议 | 典型产品 |
| --- | --- |
| Signal 协议 | Signal、WhatsApp、Facebook Messenger、Google Messages（Android 之间的 RCS） |
| 双棘轮的独立实现（Olm / Megolm） | Matrix / Element |
| 自研 PQ3 | Apple iMessage |
| MLS | Cisco Webex、Wire、Discord 音视频通话、跨平台 RCS 加密（Android ↔ iPhone） |

## E2EE 管不到的地方

!!! warning "加密再强，也有软肋"

    - **身份验证**：服务器若偷偷换掉对方的公钥，就能当中间人。对策是核对 **安全码**，或依靠 **密钥透明（Key Transparency）** 让换钥行为公开可审计。
    - **云备份**：聊天记录若以明文备份上云，E2EE 等于白做。备份也要端到端加密。
    - **元数据**：谁和谁、什么时候、聊了多久，内容加密并不隐藏这些。
    - **端点安全**：手机被装了木马或被人拿到解锁的设备，协议无能为力。

!!! tip "最佳实践"

    - 做即时通讯 **不要自创协议**：用 `libsignal`，或基于 MLS 的成熟实现（如 OpenMLS）。
    - 三样东西缺一不可：**前向保密、入侵后自愈、身份验证手段**。
    - 备份、多设备同步、消息搜索这些"周边功能"同样要纳入端到端加密的设计。
    - 新系统直接采用带后量子保护的握手（PQXDH 一类的混合方案）。
    - 作为用户：重要联系人核对一次安全码，并开启加密备份。

下一步：[SSH、WireGuard 与 Noise](ssh_wireguard.md)
