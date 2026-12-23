---
comments: true
---

# TLS 1.3

!!! abstract "一句话"

    **TLS 是浏览器地址栏那把"小锁"背后的协议。** TLS 1.3 把握手压到一个来回，并删光了所有不安全的老选项——今天只应启用 TLS 1.3 和 TLS 1.2。

## 从 SSL 到 TLS 1.3

<ul class="hc-timeline">
<li class="bad"><b>1995</b> SSL 2.0：Netscape 发布，漏洞很多</li>
<li class="bad"><b>1996</b> SSL 3.0：重新设计，后来倒在 POODLE 攻击下</li>
<li class="bad"><b>1999</b> TLS 1.0：交给 IETF 标准化并改名</li>
<li class="bad"><b>2006</b> TLS 1.1：修补 CBC 的 IV 问题</li>
<li><b>2008</b> TLS 1.2：引入 AEAD 与 SHA-256，至今仍可用</li>
<li><b>2018</b> TLS 1.3（RFC 8446）：十年来最大的一次重写</li>
<li class="bad"><b>2021</b> TLS 1.0 / 1.1 被正式废弃（RFC 8996）</li>
<li class="new"><b>2024 起</b> 后量子混合密钥交换开始成为默认</li>
</ul>

## 握手：一个来回搞定

TLS 1.3 的客户端 **不等服务器回答，直接把密钥交换的公钥带上**。于是一个来回（1-RTT）后就能发加密数据。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: ClientHello（支持的算法 + key_share 公钥）
    S->>C: ServerHello（选定的算法 + key_share 公钥）
    Note over C,S: 双方算出共享密钥，此后全部加密
    S->>C: 证书 Certificate
    S->>C: CertificateVerify（用证书私钥对握手记录签名）
    S->>C: Finished（握手记录的 MAC）
    C->>S: Finished
    C->>S: 应用数据（HTTP 请求）
    S->>C: 应用数据（HTTP 响应）
```

三个关键点：

- **证书也是加密传输的**，旁观者看不到你访问的站点证书。
- **CertificateVerify** 证明服务器真的持有证书私钥。
- **Finished** 让双方确认：整个握手过程没被人动过手脚（防降级）。

## 用到了哪些积木

| 握手里的任务 | 用的积木 | 本书章节 |
| --- | --- | --- |
| 协商密钥 | X25519 / P-256 临时密钥交换 | [X25519](../asymmetric/x25519.md)、[ECDH](../asymmetric/ecdsa.md) |
| 认证服务器 | 证书 + 数字签名 | [证书与 X.509](../signature/certificate.md)、[PKI](../signature/pki.md) |
| 派生会话密钥 | HKDF | [HKDF](../hybrid/hkdf.md) |
| 保护数据 | AEAD | [认证加密 AEAD](../symmetric/aead.md) |

## 比 TLS 1.2 少了什么

TLS 1.3 最大的贡献是 **做减法**：

| 被删掉的 | 为什么删 |
| --- | --- |
| RSA 密钥传输 | 没有前向保密，还有 Bleichenbacher 攻击 |
| 静态 DH | 没有前向保密 |
| CBC 模式套件 | Padding Oracle、BEAST、Lucky13 的根源 |
| RC4、3DES、MD5、SHA-1 | 算法本身已不安全 |
| 压缩 | CRIME 攻击 |
| 重协商 | 复杂且出过多次漏洞 |

结果：TLS 1.2 时代先后注册过几百个密码套件，**TLS 1.3 只剩 5 个**，全部是 AEAD：

<div class="hc-blocks">
<span class="c">TLS_AES_128_GCM_SHA256</span>
<span class="c">TLS_AES_256_GCM_SHA384</span>
<span class="c">TLS_CHACHA20_POLY1305_SHA256</span>
<span>TLS_AES_128_CCM_SHA256</span>
<span>TLS_AES_128_CCM_8_SHA256</span>
</div>

<p class="hc-cap">前三个是主流；后两个主要用于物联网设备</p>

## 进阶特性

<div class="grid cards" markdown>

-   :material-flash:{ .lg .middle } **0-RTT 会话恢复**

    ---

    老客户重连时可在第一个包里就带数据。代价：这部分数据 **可被重放**，只能用于幂等请求（如 GET）。

-   :material-atom:{ .lg .middle } **后量子混合密钥交换**

    ---

    `X25519MLKEM768` = X25519 + [ML-KEM](../pqc/ml_kem.md)。主流浏览器、Cloudflare、OpenSSL 3.5、Go 1.24 等已默认启用。

-   :material-eye-off:{ .lg .middle } **ECH**

    ---

    Encrypted Client Hello：把 ClientHello 里的域名（SNI）也加密，旁观者不知道你访问哪个站。

-   :material-rocket-launch:{ .lg .middle } **QUIC / HTTP/3**

    ---

    QUIC 把 TLS 1.3 握手直接内置进传输层，连接建立更快，且只支持 TLS 1.3。

</div>

## 代码

=== "Python"

    ```python
    import socket
    import ssl

    host = "www.python.org"
    ctx = ssl.create_default_context()            # 默认校验证书和主机名
    ctx.minimum_version = ssl.TLSVersion.TLSv1_2  # 拒绝 TLS 1.0 / 1.1

    with socket.create_connection((host, 443), timeout=5) as sock:
        with ctx.wrap_socket(sock, server_hostname=host) as tls:
            print(tls.version())      # TLSv1.3
            print(tls.cipher()[0])    # 例如 TLS_AES_128_GCM_SHA256
    ```

=== "命令行"

    ```bash
    # 查看协商出的版本、套件和密钥交换组
    openssl s_client -connect www.python.org:443 -tls1_3 -brief </dev/null
    # Protocol version: TLSv1.3
    # Ciphersuite: TLS_AES_128_GCM_SHA256
    # Negotiated TLS1.3 group: X25519MLKEM768   <- 后量子混合

    # curl 查看协议版本
    curl -sv -o /dev/null https://www.python.org 2>&1 | grep -i "SSL connection"
    ```

!!! warning "常见坑"

    - **关闭证书校验**（`verify=False`、`InsecureSkipVerify`）：等于没有 TLS，中间人随便冒充。
    - **证书过期**：用 ACME（如 Let's Encrypt）自动续期，别靠人记。
    - **为兼容老客户端保留 TLS 1.0 / 1.1 或 CBC 套件**：降级攻击的入口。
    - **对 0-RTT 数据做非幂等操作**：转账请求被重放一次就是事故。

!!! tip "最佳实践"

    - 服务端 **只开 TLS 1.3 + TLS 1.2**，1.2 只保留 ECDHE + AEAD 套件。
    - 配置别手写，用 **Mozilla SSL Configuration Generator** 生成，用 SSL Labs 之类的工具体检。
    - 开启 **HSTS**，证书用 ACME **自动签发与续期**。
    - 客户端永远校验证书和主机名；内部服务用私有 CA 或 mTLS，而不是关校验。
    - 升级到支持 `X25519MLKEM768` 的 TLS 库，尽早启用后量子混合密钥交换。

下一步：[端到端加密](e2ee.md)
