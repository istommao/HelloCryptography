---
comments: true
---

# 📖 术语表

!!! abstract "一句话"

    读到不认识的词，来这里查。按主题分成六组，每条一句话；想深入就点链接去对应章节。

```mermaid
flowchart LR
    A["基础"] --> B["对称密码"]
    A --> C["哈希与 MAC"]
    A --> D["公钥密码"]
    B --> E["协议与工程"]
    C --> E
    D --> E
    E --> F["后量子与前沿"]
```

## 基础

| 中文 | English | 一句话解释 |
| --- | --- | --- |
| 明文 | Plaintext | 加密之前、人能读懂的原始数据 |
| 密文 | Ciphertext | 加密之后、看起来像乱码的数据 |
| 密钥 | Key | 控制加解密的秘密数据；安全性全靠它保密，而不是靠算法保密 |
| 机密性 | Confidentiality | 没有密钥的人看不懂 |
| 完整性 | Integrity | 数据被改动能被发现 |
| 认证 | Authentication | 确认"对方是谁"或"消息来自谁" |
| 不可否认 | Non-repudiation | 签过名的人事后无法抵赖 |
| 安全强度 | Security level | 攻破所需的工作量，以比特计；128 位表示约 $2^{128}$ 次运算，见 [安全性如何衡量](../chapter_preface/security.md) |
| 熵 | Entropy | 不确定性的度量；密钥的熵越高越难猜 |
| 随机数生成器 | CSPRNG | 密码学安全的伪随机数生成器，输出不可预测，见 [随机数](../random_numbers/intro.md) |
| Nonce | Number used once | 只用一次的数，不必保密，但同一把密钥下不能重复 |
| 初始化向量 | IV | 让相同明文每次加密出不同密文的起始值，要求因模式而异 |
| 盐 | Salt | 混进哈希或密钥派生的随机值，让相同输入得到不同结果，防彩虹表 |
| 编码 | Encoding | Hex、Base64 等表示方式，**不是加密**，见 [字节与编码](../basics/encoding.md) |

## 对称密码

| 中文 | English | 一句话解释 |
| --- | --- | --- |
| 对称加密 | Symmetric encryption | 加密和解密用同一把密钥，见 [对称密码学](../symmetric/index.md) |
| 分组密码 | Block cipher | 一次处理固定长度一块数据的算法，如 [AES](../symmetric/aes.md) |
| 流密码 | Stream cipher | 生成密钥流与明文逐位异或的算法，如 [ChaCha20](../symmetric/chacha20.md) |
| 异或 | XOR | 相同为 0、不同为 1 的位运算，对称密码的基本操作 |
| 一次性密码本 | One-time pad | 密钥与明文等长且只用一次，理论上不可破，但不实用 |
| 分组模式 | Mode of operation | 用分组密码加密任意长度数据的方法，如 CBC、CTR、GCM，见 [分组模式](../symmetric/modes.md) |
| 填充 | Padding | 把数据补齐到分组长度整数倍；处理不当会引出填充预言攻击 |
| 认证加密 | AEAD | 同时保证机密性和完整性的加密，现代默认选择，见 [AEAD](../symmetric/aead.md) |
| 关联数据 | AAD | AEAD 中不加密但受完整性保护的数据 |
| 认证标签 | Tag | AEAD / MAC 输出的校验值，验证失败必须丢弃整条消息 |

## 哈希与 MAC

| 中文 | English | 一句话解释 |
| --- | --- | --- |
| 哈希函数 | Hash function | 把任意长度输入压成固定长度"指纹"的单向函数，见 [Hash 算法](../hashing/index.md) |
| 摘要 | Digest | 哈希函数的输出 |
| 碰撞 | Collision | 两个不同输入得到相同哈希值 |
| 原像攻击 | Preimage attack | 由哈希值反推出一个对应的输入 |
| 雪崩效应 | Avalanche effect | 输入改 1 位，输出约一半的位随之改变 |
| 长度扩展攻击 | Length extension | 已知 H(m) 和 m 的长度，即可算出 H(m ‖ 填充 ‖ 追加内容)；MD5、SHA-1、SHA-256、SHA-512 受影响，SHA-3、BLAKE2、SHA-512/256 不受影响 |
| 消息认证码 | MAC | 带密钥的"指纹"，同时验证完整性和来源，见 [消息认证码](../mac/index.md) |
| HMAC | HMAC | 用哈希函数构造 MAC 的标准方法，见 [HMAC](../mac/hmac.md) |
| 密钥派生函数 | KDF | 从一个秘密派生出一把或多把密钥，见 [密钥派生](../kdf/index.md) |
| 口令哈希 | Password hashing | 故意做得又慢又耗内存的哈希，用来存口令，如 Argon2，见 [口令哈希](../kdf/password_hashing.md) |
| Merkle 树 | Merkle tree | 把大量数据的哈希逐层两两合并成一个根，见 [Merkle 树](../hashing/merkle.md) |

## 公钥密码

| 中文 | English | 一句话解释 |
| --- | --- | --- |
| 公钥 / 私钥 | Public / Private key | 一对密钥：公钥可公开，私钥必须保密，见 [非对称密码学](../asymmetric/index.md) |
| 密钥交换 | Key exchange | 双方在公开信道上协商出共享密钥，如 [DH](../asymmetric/dh.md)、[X25519](../asymmetric/x25519.md) |
| 数字签名 | Digital signature | 用私钥生成、公钥验证的"电子印章"，见 [数字签名](../signature/index.md) |
| 椭圆曲线密码 | ECC | 基于椭圆曲线离散对数难题的公钥密码，密钥短、速度快，见 [椭圆曲线入门](../asymmetric/ecc.md) |
| 离散对数 | Discrete logarithm | 已知 $g^x$ 求 $x$ 的难题，DH 与 ECC 的安全基础，见 [困难问题](../basics/hard_problems.md) |
| 证书 | Certificate | 由 CA 签名的"公钥 + 身份"证明，见 [证书与 X.509](../signature/certificate.md) |
| 证书颁发机构 | CA | 负责核实身份并签发证书的机构 |
| 公钥基础设施 | PKI | 证书的签发、分发、吊销的整套体系，见 [PKI 与信任链](../signature/pki.md) |
| 密钥封装机制 | KEM | 用公钥"封装"出一把随机共享密钥的机制，后量子时代的密钥交换形式 |
| 混合加密 | Hybrid encryption | 公钥算法协商密钥 + 对称算法加密数据，见 [混合密码学](../hybrid/index.md) |
| 信封加密 | Envelope encryption | 用数据密钥加密数据，再用主密钥加密数据密钥，见 [信封加密](../hybrid/envelope.md) |

## 协议与工程

| 中文 | English | 一句话解释 |
| --- | --- | --- |
| 传输层安全 | TLS | 保护网络连接的协议，HTTPS 的基础，见 [TLS 1.3](../protocols/tls.md) |
| 握手 | Handshake | 连接建立时协商算法、交换密钥、验证身份的过程 |
| 前向保密 | Forward secrecy | 长期私钥日后泄露，也解不开过去的会话 |
| 端到端加密 | E2EE | 只有通信双方能解密，服务器也看不到，见 [端到端加密](../protocols/e2ee.md) |
| 中间人攻击 | MITM | 攻击者夹在双方之间，冒充彼此转发并篡改消息 |
| 重放攻击 | Replay attack | 把截获的合法消息原样再发一遍 |
| 降级攻击 | Downgrade attack | 诱使双方退回到更弱的协议版本或算法 |
| 口令认证密钥交换 | PAKE | 只凭口令完成认证并协商密钥，口令不离开本机，见 [PAKE](../protocols/pake.md) |
| 通行密钥 | Passkey | 用设备上的私钥签名来登录，取代口令，见 [Passkeys](../protocols/passkeys.md) |
| 侧信道 | Side channel | 通过耗时、功耗、缓存等"旁路"信息推断密钥，见 [侧信道](../best_practice/side_channel.md) |
| 常数时间 | Constant time | 执行时间不随秘密数据变化的实现方式 |
| 硬件安全模块 | HSM | 专门保管密钥并在内部完成运算的防篡改硬件 |
| 密钥管理服务 | KMS | 集中创建、存储、轮换、审计密钥的服务，见 [密钥管理](../best_practice/key_management.md) |
| 密钥轮换 | Key rotation | 定期更换密钥，限制单把密钥泄露的影响范围 |
| 国密 | SM series | 中国商用密码标准算法：SM2、SM3、SM4、SM9、ZUC，见 [国密算法](../gm/index.md) |

## 后量子与前沿

| 中文 | English | 一句话解释 |
| --- | --- | --- |
| 后量子密码 | PQC | 能抵抗量子计算机攻击、但运行在普通计算机上的算法，见 [量子威胁](../pqc/index.md) |
| 先存后解 | Harvest now, decrypt later | 现在录下密文，等量子计算机出现后再解密 |
| 格 | Lattice | 空间中规则排列的点；格上的难题是后量子密码的主力，见 [格密码直觉](../pqc/lattice.md) |
| 带错误学习 | LWE | 求解"带噪声的线性方程组"的难题 |
| ML-KEM / ML-DSA | ML-KEM / ML-DSA | NIST 标准化的后量子密钥封装与签名算法，见 [ML-KEM](../pqc/ml_kem.md)、[ML-DSA](../pqc/ml_dsa.md) |
| 密码敏捷性 | Crypto agility | 系统能方便地更换密码算法的能力，见 [迁移路线](../pqc/migration.md) |
| 秘密分享 | Secret sharing | 把秘密拆成多份，凑够门限才能还原，见 [秘密分享](../advanced/secret_sharing.md) |
| 门限签名 | Threshold signature | 多方合作生成一个签名，完整私钥从不出现 |
| 安全多方计算 | MPC | 多方联合计算而不泄露各自输入，见 [MPC](../advanced/mpc.md) |
| 零知识证明 | ZKP | 证明一个论断为真，却不泄露其他信息，见 [ZKP](../advanced/zkp.md) |
| 同态加密 | FHE | 直接在密文上进行计算，见 [FHE](../advanced/fhe.md) |
| 承诺 | Commitment | 先封存一个值、之后再公开，期间不可更改，见 [承诺](../advanced/commitments.md) |
| 可验证随机函数 | VRF | 输出看似随机、但附带可公开验证的证明 |
| 可信执行环境 | TEE | 由硬件隔离出的受保护运行环境 |

!!! tip "用法"

    - 页面右上角的 **搜索框** 支持中英文，比翻表格更快。
    - 发现缺了哪个词，欢迎在页面底部留言或提交 PR。
