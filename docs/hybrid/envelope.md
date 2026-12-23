---
comments: true
---

# 信封加密

!!! abstract "一句话"

    **用一把"数据密钥"加密数据，再用一把"主密钥"加密这把数据密钥。** 像把信装进信封、再把信封钥匙锁进保险柜——这是云上保护数据的标准做法。

## 两层密钥

| 名字 | 全称 | 干什么 | 放在哪 |
| --- | --- | --- | --- |
| **DEK** | Data Encryption Key，数据加密密钥 | 加密真正的数据 | 加密后和数据存在一起 |
| **KEK** | Key Encryption Key，密钥加密密钥 | 只用来加密 DEK | 锁在 KMS / HSM 里，永不出门 |

```mermaid
flowchart LR
    D["明文数据"] --> E1(["AEAD 加密"])
    DEK["数据密钥 DEK<br/>每份数据随机生成"] --> E1
    E1 --> C["数据密文"]
    DEK --> E2(["包裹 Wrap"])
    KEK["主密钥 KEK<br/>在 KMS 里"] --> E2
    E2 --> W["加密后的 DEK"]
    C --> S[("一起存储")]
    W --> S
```

存下来的东西长这样：

<div class="hc-blocks">
<span>KEK 的 ID / 版本</span><span class="k">加密后的 DEK</span><span>nonce</span><span class="c">数据密文 + Tag</span>
</div>

解密时反过来：先请 KMS 用 KEK 解开 DEK，再用 DEK 解开数据，用完立刻把明文 DEK 从内存里丢掉。

## 为什么要绕这一圈

<div class="grid cards" markdown>

-   :material-database-arrow-up:{ .lg .middle } **大数据不必进 KMS**

    ---

    几个 GB 的文件在本地用 DEK 加密；送去 KMS 的只有几十字节的 DEK，又快又省钱。

-   :material-refresh:{ .lg .middle } **轮换很便宜**

    ---

    换主密钥时，只需把每个 DEK 重新包裹一遍，不用重新加密海量数据。

-   :material-clipboard-check:{ .lg .middle } **权限与审计集中**

    ---

    每一次解密都要经过 KMS：谁、在什么时间、解了哪把密钥，都有记录，随时可以收回权限。

-   :material-shield-half-full:{ .lg .middle } **泄露影响有限**

    ---

    每份数据一把 DEK。泄露一把，只影响那一份数据。

</div>

## 主密钥放在哪

```mermaid
flowchart TD
    APP["你的应用"] -->|"请求：生成 / 解开 DEK"| KMS["密钥管理服务 KMS<br/>鉴权 + 审计日志"]
    KMS --> HSM["硬件安全模块 HSM<br/>主密钥在硬件内，无法导出"]
```

| 方案 | 例子 |
| --- | --- |
| 云厂商 KMS | AWS KMS、Google Cloud KMS、Azure Key Vault、阿里云 KMS |
| 自建 | HashiCorp Vault（Transit 引擎） |
| 硬件 | HSM、TPM、手机的安全芯片 |

!!! info "同样的思路无处不在"

    - 文件加密工具 **age**：随机生成文件密钥加密内容，再为每个收件人分别包裹这把文件密钥。
    - 全盘加密、数据库透明加密、密码管理器，内部都是"主密钥包裹数据密钥"的结构。

## 代码

用本地的一把 KEK 模拟 KMS，演示完整流程：

=== "Python"

    ```python
    import os
    from cryptography.hazmat.primitives.ciphers.aead import AESGCM

    KEK_ID = b"kek-2026-01"                       # 密钥 ID / 版本
    kek = AESGCM(AESGCM.generate_key(256))        # 实际中 KEK 在 KMS / HSM 里，不出门

    def encrypt(plaintext: bytes) -> dict:
        dek = AESGCM.generate_key(256)            # 每份数据一把新的 DEK
        n1, n2 = os.urandom(12), os.urandom(12)
        return {
            "kek_id": KEK_ID,
            "wrapped_dek": n1 + kek.encrypt(n1, dek, KEK_ID),          # KEK 包裹 DEK
            "data": n2 + AESGCM(dek).encrypt(n2, plaintext, KEK_ID),   # DEK 加密数据
        }

    def decrypt(env: dict) -> bytes:
        w, d = env["wrapped_dek"], env["data"]
        dek = kek.decrypt(w[:12], w[12:], env["kek_id"])               # 先解开 DEK
        return AESGCM(dek).decrypt(d[:12], d[12:], env["kek_id"])      # 再解数据

    env = encrypt(b"Hello Cryptography")
    assert decrypt(env) == b"Hello Cryptography"
    ```

这里把 **密钥 ID 放进了 AAD**：密文一旦被挪到别的密钥版本或别的上下文下，解密就会失败。实际使用时还可以把租户 ID、记录 ID 等一并放进去。

!!! warning "常见坑"

    - **所有数据共用一把 DEK**：失去了隔离，也更容易撞上 AEAD 的用量上限。每个对象 / 每条记录一把。
    - **把明文 DEK 也存了下来**：只存"加密后的 DEK"。明文 DEK 只在内存里短暂存在。
    - **KEK 写在配置文件或环境变量里**：那就只是多绕了一圈，并没有更安全。KEK 应该待在 KMS / HSM 里。
    - **没记录 KEK 版本**：轮换之后就不知道该用哪一版解密了。
    - **忽略 KMS 的权限配置**：能调用解密接口的身份，等同于能读所有数据。

!!! tip "最佳实践"

    - 数据用 **AEAD**（AES-256-GCM）加密，DEK 每份数据随机生成。
    - KEK 放在 **KMS / HSM**，应用只拿到调用权限，拿不到密钥本身。
    - 密文里带上 **KEK ID 与版本**，并把上下文放进 AAD。
    - 定期轮换 KEK：新数据用新版本，旧 DEK 按需重新包裹。
    - 给 KMS 的解密权限设最小范围，并打开审计日志。

    更多内容见 [密钥管理](../best_practice/key_management.md)。
