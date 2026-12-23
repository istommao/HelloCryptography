---
comments: true
---

# JWT 与 JOSE

!!! abstract "一句话"

    **JWT 是一张带签名的"小纸条"：内容谁都能看，但改不了。** 它简单好用，也是踩坑重灾区——验证时一定要 **写死算法**。

## 长什么样

一个 JWT（JSON Web Token）由三段 Base64URL 文本组成，用 `.` 连接：

<div class="hc-blocks">
<span class="p">Header<br/>eyJhbGciOiJFZERTQSJ9</span><span class="op">.</span><span class="k">Payload<br/>eyJzdWIiOiJ1c2VyLTQyIn0</span><span class="op">.</span><span class="c">Signature<br/>mJ3x…7Qw</span>
</div>

| 段 | 解码后 | 作用 |
| --- | --- | --- |
| **Header** | `{"alg":"EdDSA"}` | 声明签名算法 |
| **Payload** | `{"sub":"user-42"}` | 声明（claims）：谁、发给谁、何时过期 |
| **Signature** | 二进制签名 | 对前两段的签名或 MAC |

!!! danger "Payload 不是加密的"

    Base64URL 只是 **编码**，任何人都能解开看。**不要把口令、身份证号、密钥放进 JWT。**
    JWT 保证的是"没被改过"，不是"别人看不到"。

## JOSE 全家桶

JWT 属于一组叫 JOSE（JSON Object Signing and Encryption）的标准：

```mermaid
flowchart TD
    J["JOSE"] --> JWS["JWS<br/>签名：防篡改"]
    J --> JWE["JWE<br/>加密：防偷看"]
    J --> JWK["JWK<br/>密钥的 JSON 表示"]
    J --> JWA["JWA<br/>算法名称表"]
    JWS --> JWT["JWT<br/>约定了 iss、sub、aud、exp 等字段"]
    JWE --> JWT
```

平时说的 JWT，99% 指的是 **JWS 格式的 JWT**：只签名，不加密。

## 一次完整的流程

```mermaid
sequenceDiagram
    participant U as 客户端
    participant A as 认证服务
    participant R as 业务 API
    U->>A: 登录
    A->>U: JWT（用私钥签名）
    U->>R: 请求头里带上 Bearer JWT
    Note over R: 用公钥验签 + 检查 exp、iss、aud
    R->>U: 响应
```

好处：业务 API 只要有公钥就能验证，**不用每次去问认证服务**。

## 算法怎么选

| `alg` | 是什么 | 状态 | 说明 |
| --- | --- | --- | --- |
| **EdDSA** | [Ed25519](../asymmetric/ed25519.md) 签名 | <span class="hc-tag ok">推荐</span> | 快、签名短、不易用错；RFC 9864 起新标识是 `Ed25519`，多数库目前仍只认 `EdDSA` |
| **ES256** | [ECDSA](../asymmetric/ecdsa.md) P-256 | <span class="hc-tag ok">推荐</span> | 兼容性最好的非对称选项 |
| RS256 / PS256 | [RSA](../asymmetric/rsa.md) 签名 | <span class="hc-tag new">可用</span> | 规范下限 2048 位，新密钥建议 3072 位；签名较长 |
| HS256 | [HMAC](../mac/hmac.md)-SHA256 | <span class="hc-tag warn">受限</span> | 签发和验证是 **同一方** 时才用；密钥须为 ≥32 字节随机数 |
| none | 不签名 | <span class="hc-tag bad">禁用</span> | 等于谁都能伪造 |

## 经典漏洞

<div class="grid cards" markdown>

-   :material-close-octagon:{ .lg .middle } **`alg: none`**

    ---

    攻击者把 Header 改成 `none`、删掉签名。有的库看到 `none` 就真的不验了。

-   :material-swap-horizontal:{ .lg .middle } **算法混淆 RS256 → HS256**

    ---

    把 `alg` 改成 HS256，再用 **公开的 RSA 公钥** 当 HMAC 密钥算一个 MAC。服务端若按 Header 选算法，就验过了。

-   :material-key-alert:{ .lg .middle } **弱 HMAC 密钥**

    ---

    密钥是 `secret`、`123456` 这类字符串时，拿到任意一个 token 就能离线爆破出密钥。

-   :material-clock-alert:{ .lg .middle } **不校验 exp / aud / iss**

    ---

    过期的 token 照用；发给 A 服务的 token 拿去访问 B 服务。

-   :material-link-variant-off:{ .lg .middle } **kid / jku 注入**

    ---

    Header 里的密钥 ID 被拿去拼 SQL 或文件路径；`jku` 指向攻击者自己的公钥地址。

-   :material-timer-sand:{ .lg .middle } **无法吊销**

    ---

    token 泄露后，在过期之前一直有效。有效期设成 30 天就等于 30 天的裸奔窗口。

</div>

前两个漏洞的共同根源：**让攻击者提供的 Header 决定了用什么算法验证。**

## 代码

=== "Python"

    ```python
    import time
    import jwt  # pip install "pyjwt[crypto]"
    from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

    private_key = Ed25519PrivateKey.generate()
    public_key = private_key.public_key()

    now = int(time.time())
    claims = {"iss": "https://auth.example.com", "aud": "api", "sub": "user-42",
              "iat": now, "exp": now + 300}             # 5 分钟有效
    token = jwt.encode(claims, private_key, algorithm="EdDSA")

    payload = jwt.decode(
        token, public_key,
        algorithms=["EdDSA"],                 # 白名单：绝不信任 token 自带的 alg
        audience="api",
        issuer="https://auth.example.com",
        options={"require": ["exp", "iss", "aud"]},
    )
    print(payload["sub"])
    ```

## 什么时候不该用 JWT

```mermaid
flowchart TD
    Q1{"只是自家网站的<br/>登录会话？"} -->|"是"| S["服务端 Session + Cookie<br/>更简单，随时可吊销"]
    Q1 -->|"否"| Q2{"需要多个服务<br/>各自独立验证？"}
    Q2 -->|"是"| J["JWT：短有效期 + 非对称签名"]
    Q2 -->|"否"| O["随机不透明 token<br/>服务端查表"]
```

- JWT 的优势是 **无状态、跨服务验证**；代价是 **难吊销**。
- 想要 JWT 的便利又不想要算法选择的坑，可以看看 **PASETO**：每个版本只绑定一套算法，没有 `alg` 字段可改。

!!! tip "最佳实践"

    - 验证时 **固定算法白名单**（如只接受 `EdDSA`），永远不要按 Header 里的 `alg` 来选。
    - 访问令牌 **有效期要短**（几分钟到一小时），配合刷新令牌。
    - 必验 `exp`、`iss`、`aud`；不同用途的 token 用不同的密钥或 `aud`。
    - 敏感信息不进 Payload；需要保密就用 JWE 或干脆只放一个 ID。
    - 用维护良好的库并保持更新，这些要点在 RFC 8725（JWT 最佳实践）里都有。

下一步：[PAKE](pake.md)
