---
comments: true
---

# SSH、WireGuard 与 Noise

!!! abstract "一句话"

    **SSH 管远程登录，WireGuard 管 VPN，Noise 是搭握手协议的"乐高说明书"。** 三者代表了协议设计从"什么都能协商"走向"什么都不协商"的趋势。

## SSH：每天都在用的协议

### 连接时发生了什么

```mermaid
sequenceDiagram
    participant C as 客户端 ssh
    participant S as 服务器 sshd
    C->>S: 协商算法 + 临时公钥
    S->>C: 临时公钥 + 主机公钥 + 对握手的签名
    Note over C: 对照 known_hosts 核对主机公钥
    Note over C,S: 加密信道建立，下面开始认证用户
    C->>S: 我想用这把公钥登录
    S->>C: 可以，请证明你有私钥
    C->>S: 用私钥对「会话 ID + 请求」签名
    Note over S: 查 authorized_keys 并验签
    S->>C: 登录成功
```

两次认证，方向相反：

| | 谁证明自己 | 靠什么 | 信任从哪来 |
| --- | --- | --- | --- |
| **主机认证** | 服务器 | 主机密钥签名 | 首次连接时你敲的那个 `yes`（TOFU）|
| **用户认证** | 你 | 你的私钥签名 | 服务器上的 `authorized_keys` |

!!! info "TOFU：首次使用时信任"

    Trust On First Use：第一次连接时记下服务器公钥，以后每次比对。
    所以看到 `REMOTE HOST IDENTIFICATION HAS CHANGED` 警告时 **别急着删 known_hosts**，先确认服务器是不是真的重装了。

### 密钥怎么生成

```bash
# 推荐：Ed25519，短、快、安全
ssh-keygen -t ed25519 -C "you@example.com"

# 更安全：私钥存在 FIDO 硬件密钥里，登录时要摸一下
ssh-keygen -t ed25519-sk
```

机器多了以后，逐台维护 `authorized_keys` 很痛苦。**SSH 证书** 的做法是：让一个内部 CA 给用户和主机签发短期证书，服务器只需信任 CA 公钥。

### OpenSSH 的算法演进

<ul class="hc-timeline">
<li><b>8.2</b> 支持 FIDO 硬件密钥（<code>ed25519-sk</code> / <code>ecdsa-sk</code>）</li>
<li class="bad"><b>8.8</b> 默认禁用基于 SHA-1 的 <code>ssh-rsa</code> 签名</li>
<li class="new"><b>9.0</b> 默认使用后量子混合密钥交换 <code>sntrup761x25519</code></li>
<li class="new"><b>10.0</b> 默认密钥交换改为 <code>mlkem768x25519-sha256</code>（ML-KEM + X25519）</li>
</ul>

只要两端的 OpenSSH 够新，你的 SSH 连接的 **密钥交换已经抗量子**（防"先存后解"）；主机和用户认证用的签名仍是经典算法。

## WireGuard：做减法的 VPN

IPsec 和 OpenVPN 有成堆的配置项和算法组合。WireGuard 反其道而行：**一套算法，写死，不协商**。

<div class="hc-stats">
<div><b>~4000</b><span>行内核代码</span></div>
<div><b>1</b><span>套固定算法</span></div>
<div><b>1-RTT</b><span>握手</span></div>
<div><b>2020</b><span>进入 Linux 5.6 内核</span></div>
</div>

| 用途 | 算法 |
| --- | --- |
| 密钥交换 | Curve25519（[X25519](../asymmetric/x25519.md)） |
| 数据加密 | [ChaCha20-Poly1305](../symmetric/aead.md) |
| 哈希 | [BLAKE2s](../hashing/blake.md) |
| 密钥派生 | [HKDF](../hybrid/hkdf.md) |

```mermaid
flowchart LR
    A["没有算法协商"] --> B["没有降级攻击"]
    A --> C["代码极少<br/>容易审计"]
    D["算法出问题怎么办"] --> E["整体升级到新版本协议<br/>而不是加一个选项"]
```

每个对端只用一把 Curve25519 公钥标识，配置起来像 SSH 一样简单。还可以额外配一把预共享密钥（PSK），作为抵御量子计算机的保险。

## Noise：握手协议的乐高

WireGuard 的握手不是凭空设计的，它来自 **Noise 协议框架**：用固定的几块积木（DH、AEAD、哈希），按"模式"拼出握手。

模式名就是两个字母，分别描述 **发起方** 和 **响应方** 的长期公钥怎么处理：

| 字母 | 含义 |
| --- | --- |
| **N** | No：没有长期密钥（匿名） |
| **K** | Known：对方事先已经知道我的公钥 |
| **X** | Xmit：握手过程中把公钥（加密后）发给对方 |
| **I** | Immediate：第一条消息就把公钥发出去 |

| 模式 | 场景 | 谁在用 |
| --- | --- | --- |
| `NN` | 双方都匿名，只防被动窃听 | 测试、上层另有认证时 |
| `NK` | 客户端匿名，已知服务器公钥 | 类似"公钥固定"的 HTTPS |
| `XX` | 互相认证，公钥在握手中交换 | libp2p、WhatsApp 的客户端到服务器连接 |
| `XK` | 发起方已知响应方公钥，自己的公钥稍后发 | 闪电网络 Lightning |
| `IK` | 发起方已知响应方公钥，第一条消息就亮明身份 | **WireGuard** |

完整的协议名长这样：`Noise_IK_25519_ChaChaPoly_BLAKE2s`——模式和算法一目了然。WireGuard 实际用的是带预共享密钥的变体 `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`。

!!! question "什么时候该用 Noise？"

    通信双方都由你控制（自家 App、设备之间、P2P 网络），又不想引入证书和 CA 时。
    面向公众互联网的服务，还是老老实实用 [TLS 1.3](tls.md)。

!!! tip "最佳实践"

    - SSH 密钥用 **Ed25519**；高价值账号用 **FIDO 硬件密钥**（`ed25519-sk`）。
    - 服务器 **禁用口令登录**：`PasswordAuthentication no`，并禁止 root 直接口令登录。
    - 私钥设置口令短语并配合 `ssh-agent`；不要把私钥拷到服务器上，用 `ProxyJump` 跳转。
    - OpenSSH 保持更新，自然获得后量子密钥交换和 Terrapin 等漏洞的修复。
    - 新建 VPN / 内网互联优先考虑 **WireGuard**；自定义握手用 **Noise**，不要从零设计。

下一步：[Passkeys 与 WebAuthn](passkeys.md)
