---
comments: true
---

# 数字签名

!!! abstract "一句话"

    **私钥签名，公钥验证。** 数字签名能证明"这条消息确实出自某人，而且一个比特都没被改过"。软件更新、HTTPS 证书、区块链交易，背后都是它。

## 手写签名 vs 数字签名

| | 手写签名 | 数字签名 |
| --- | --- | --- |
| 和内容绑定吗 | 不绑定，可以剪下来贴到别处 | **绑定**，内容改一个比特就失效 |
| 能伪造吗 | 模仿笔迹即可 | 没有私钥就做不到 |
| 谁能验证 | 需要笔迹专家 | 任何拿到公钥的人，一行代码 |

## 它是怎么工作的

```mermaid
flowchart LR
    subgraph SG1["签名方"]
        M["消息"] --> H["哈希"]
        H --> S(["用私钥签名"])
        SK["私钥 🔑"] --> S
    end
    S --> SIG["签名"]
    subgraph SG2["验证方"]
        SIG --> V(["用公钥验证"])
        M2["收到的消息"] --> V
        PK["公钥 🔓"] --> V
        V --> R{"通过 / 拒绝"}
    end
```

- 先 [哈希](../hashing/index.md) 再签：无论消息多大，实际签的都是一个定长摘要。
- 签名 **不是加密**：消息本身仍然是明文，谁都能看。
- 方向和公钥加密相反：加密是"公钥锁、私钥开"，签名是"私钥签、公钥验"。

## 三个保证

<div class="grid cards" markdown>

-   :material-shield-check:{ .lg .middle } **完整性**

    ---

    消息在途中被改动，验签必定失败。

-   :material-account-check:{ .lg .middle } **身份认证**

    ---

    只有持有私钥的人才能产生这个签名。

-   :material-gavel:{ .lg .middle } **不可否认**

    ---

    签名者事后无法抵赖——因为只有他有私钥，而任何第三方都能验证。

</div>

## MAC 和签名有什么不同

两者都能防篡改，区别在于 **谁能生成、谁能验证**。

| | [消息认证码 MAC](../mac/index.md) | 数字签名 |
| --- | --- | --- |
| 密钥 | 双方共享同一把 | 私钥签、公钥验 |
| 谁能验证 | 只有持有密钥的人 | 任何人 |
| 不可否认 | ❌ 验证方自己也能伪造 | ✅ |
| 速度 | 非常快 | 慢得多 |
| 典型场景 | 两方之间的 API、会话数据 | 面向公众：软件发布、证书 |

## 算法怎么选

| 算法 | 状态 | 签名大小 | 说明 |
| --- | --- | --- | --- |
| **[Ed25519](../asymmetric/ed25519.md)** | <span class="hc-tag ok">推荐</span> | 64 字节 | 默认选择，确定性签名 |
| **[ECDSA P-256](../asymmetric/ecdsa.md)** | <span class="hc-tag ok">推荐</span> | 64 字节（DER 编码约 70~72） | 兼容性最好，注意随机数 |
| [RSA-PSS](../asymmetric/rsa.md) | <span class="hc-tag ok">可用</span> | 256 字节起 | 必须用 RSA 时的正确选择 |
| RSA PKCS#1 v1.5 | <span class="hc-tag warn">遗留</span> | 256 字节起 | 老系统大量在用，新系统别选 |
| DSA | <span class="hc-tag bad">已淘汰</span> | — | 已被标准移除 |
| [ML-DSA](../pqc/ml_dsa.md) | <span class="hc-tag new">前沿</span> | 2420 字节起 | 抗量子，2024 年成为 NIST 标准 |

## 签名用在哪

<div class="grid cards" markdown>

-   :material-package-down:{ .lg .middle } **软件更新与代码签名**

    ---

    操作系统、应用商店、包管理器在安装前验证发布者的签名。

-   :material-certificate:{ .lg .middle } **证书**

    ---

    CA 用签名为"这把公钥属于这个域名"作担保。[了解更多](certificate.md)

-   :material-file-sign:{ .lg .middle } **文档与合同**

    ---

    电子合同、PDF 签章、电子发票。

-   :material-link-variant:{ .lg .middle } **区块链交易**

    ---

    一笔转账就是一条被私钥签名的消息。[了解更多](../advanced/blockchain.md)

</div>

## 一个完整例子

=== "Python"

    ```python
    from cryptography.exceptions import InvalidSignature
    from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

    private_key = Ed25519PrivateKey.generate()
    public_key = private_key.public_key()        # 公钥可以公开分发

    # 把用途和版本一起签进去
    message = b"release-v1|app-2.3.1.tar.gz|sha256=9f86d081..."
    signature = private_key.sign(message)        # 64 字节

    try:
        public_key.verify(signature, message)
        print("签名有效")
    except InvalidSignature:
        print("签名无效，拒绝使用")
    ```

!!! warning "常见坑"

    - **以为签名能保密**：签名不加密。既要保密又要认证，需要签名与加密配合使用。
    - **签的内容太"裸"**：只签一个金额或一个 ID，签名就可能被挪到别的场景。把用途、接收方、版本一起签进去。
    - **没有防重放**：一条合法的"转账 100 元"可以被重复提交。加入序号、时间戳或一次性随机数。
    - **验签失败还继续处理**：验证不过，整条消息直接丢弃。
    - **不知道公钥从哪来**：签名只证明"和这把公钥配对"，公钥属于谁要靠 [证书与 PKI](pki.md) 解决。

!!! tip "最佳实践"

    - 默认用 **Ed25519**；要兼容或合规用 **ECDSA P-256**；必须用 RSA 就用 **RSA-PSS**。
    - 签名密钥和加密 / 密钥交换的密钥 **分开**。
    - 签完整的、带上下文的消息，并防重放。
    - 私钥放进 HSM、KMS 或系统密钥库，不要散落在代码仓库里。
    - 面向十年以上的长期签名，关注 [后量子签名](../pqc/ml_dsa.md)。

下一步：[证书与 X.509](certificate.md)
