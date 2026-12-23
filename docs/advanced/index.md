---
comments: true
---

# 前沿密码学

!!! abstract "一句话"

    传统密码学保护 **存储中** 和 **传输中** 的数据；前沿密码学要解决的是：**数据在被使用、被计算的时候，怎么继续保密**——也就是"数据可用不可见"。

## 三类新能力

```mermaid
flowchart TD
    Q["想解决什么问题？"] --> A["计算时也不暴露数据"]
    Q --> B["证明一件事，但不泄露细节"]
    Q --> C["不把信任押在一个人身上"]
    A --> A1["同态加密 FHE"]
    A --> A2["安全多方计算 MPC"]
    B --> B1["零知识证明 ZKP"]
    B --> B2["承诺 / 盲签名 / VRF"]
    C --> C1["秘密分享"]
    C --> C2["门限签名"]
```

## 技术地图

<div class="grid cards" markdown>

-   :material-puzzle:{ .lg .middle } **秘密分享与门限签名** <span class="hc-tag ok">成熟</span>

    ---

    把一把密钥拆给多人保管，凑够人数才能用；门限签名更进一步，私钥从不"合体"。

    [:octicons-arrow-right-24: 了解更多](secret_sharing.md)

-   :material-account-group:{ .lg .middle } **安全多方计算 MPC** <span class="hc-tag new">前沿</span>

    ---

    几方一起算出结果，但谁也看不到别人的输入。

    [:octicons-arrow-right-24: 了解更多](mpc.md)

-   :material-eye-off:{ .lg .middle } **零知识证明 ZKP** <span class="hc-tag new">前沿</span>

    ---

    证明"我知道答案"或"这段计算是对的"，却不透露答案本身。

    [:octicons-arrow-right-24: 了解更多](zkp.md)

-   :material-cloud-lock:{ .lg .middle } **同态加密 FHE** <span class="hc-tag new">前沿</span>

    ---

    直接在密文上做计算，服务器全程"盲算"。

    [:octicons-arrow-right-24: 了解更多](fhe.md)

-   :material-email-seal:{ .lg .middle } **承诺、盲签名与 VRF** <span class="hc-tag ok">成熟</span>

    ---

    密封信封、看不见内容的签名、可验证的随机数——协议里的小积木。

    [:octicons-arrow-right-24: 了解更多](commitments.md)

-   :material-link-variant:{ .lg .middle } **区块链中的密码学** <span class="hc-tag ok">成熟</span>

    ---

    哈希、签名、Merkle 树怎样拼出一个去中心化账本。

    [:octicons-arrow-right-24: 了解更多](blockchain.md)

</div>

## 一张表看懂区别

| 技术 | 一句话 | 信任假设 | 性能 | 典型落地 |
| --- | --- | --- | --- | --- |
| 秘密分享 | 拆开保管，凑齐还原 | 不超过门限的人串通 | 很快 | 根密钥备份 |
| 门限签名 | 多人合作签名，私钥不合体 | 同上 | 快 | MPC 钱包、CA 密钥保护 |
| MPC | 联合计算，互不泄露输入 | 参与方不全部串通 | 中等，通信量大 | 联合统计、隐私求交 |
| ZKP | 证明而不泄露 | 数学假设（部分方案需可信设置） | 证明慢、验证快 | 区块链扩容、匿名凭证 |
| FHE | 在密文上计算 | 只信数学 | 慢，进步很快 | 隐私查询、加密推理 |

!!! info "和可信执行环境（TEE）是什么关系"

    TEE（如 Intel SGX / TDX、AMD SEV、ARM TrustZone）用 **硬件隔离** 来保护计算中的数据，速度接近明文，但要信任芯片厂商并承受侧信道风险。密码学方案只信任数学，速度更慢。实际系统常常把两者组合起来用。

!!! tip "最佳实践"

    - 先问一句：**普通的加密 + 访问控制能不能解决？** 能就别上前沿技术。
    - 需要"多人共管一把钥匙"：直接用成熟的秘密分享或门限签名。
    - MPC / ZKP / FHE 请使用成熟的开源框架，不要从论文开始自己实现。
    - 这些技术的安全性高度依赖 **实现和参数**，上线前务必经过专业审计。

下一步：[秘密分享与门限签名](secret_sharing.md)
