---
comments: true
---

# 分组模式

!!! abstract "一句话"

    **AES 一次只能加密 16 字节，"模式"规定了怎么用它加密任意长度的数据。** ECB 千万别用；CBC、CTR 只加密不防篡改；新代码请直接用 [AEAD](aead.md)（GCM = CTR + 认证）。

## 为什么需要模式

[AES](aes.md) 是分组密码：16 字节进，16 字节出。可现实中的数据是一封邮件、一张图片、一个 10 GB 的视频。

<div class="hc-blocks">
<span class="p">P1</span><span class="p">P2</span><span class="p">P3</span><span class="p">P4</span><span class="p">…</span><span class="op">→</span><span class="k">AES ？</span><span class="op">→</span><span class="c">C1</span><span class="c">C2</span><span class="c">C3</span><span class="c">C4</span><span class="c">…</span>
</div>

把数据切成一块块之后，**块与块之间怎么衔接**，就是"工作模式"（mode of operation）要解决的问题。

## ECB：最直观，也最危险

ECB（Electronic Codebook，电子密码本）：每一块单独加密，互不相干。

```mermaid
flowchart TD
    P1["P1"] --> E1["AES 加密"] --> C1["C1"]
    P2["P2"] --> E2["AES 加密"] --> C2["C2"]
    P3["P3"] --> E3["AES 加密"] --> C3["C3"]
```

问题在于：**相同的明文块，永远得到相同的密文块。** 数据里的"规律"原封不动地保留在密文里。

![同一张图用 ECB 与 CTR 加密：ECB 仍能看出轮廓](../assets/figures/ecb-penguin.svg){ .hc-fig }

<p class="hc-cap">左：原图；中：ECB 加密后轮廓依然可见；右：CTR 加密后是一片噪声</p>

=== "Python"

    ```python
    from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

    key = bytes(32)
    plaintext = b"YELLOW SUBMARINE" * 3          # 3 个完全相同的 16 字节分组

    enc = Cipher(algorithms.AES(key), modes.ECB()).encryptor()
    ct = enc.update(plaintext) + enc.finalize()

    for i in range(0, len(ct), 16):
        print(ct[i:i + 16].hex())                # 三行输出一模一样 -> 泄露了"明文有重复"
    ```

!!! danger "千万别用 ECB"

    很多库的"默认模式"恰恰就是 ECB（比如 Java 里只写 `AES`）。看到代码里没指定模式，就要警惕。

## CBC：把前一块"链"进来

CBC（Cipher Block Chaining，密码分组链接）：每块明文先与 **前一块密文** 异或，再加密。第一块没有"前一块"，就用一个随机的 **初始化向量 IV**。

```mermaid
flowchart LR
    IV["IV"] --> X1(("⊕"))
    P1["P1"] --> X1
    X1 --> E1["AES 加密"]
    E1 --> C1["C1"]
    C1 --> X2(("⊕"))
    P2["P2"] --> X2
    X2 --> E2["AES 加密"]
    E2 --> C2["C2"]
    C2 --> X3(("⊕"))
    P3["P3"] --> X3
    X3 --> E3["AES 加密"]
    E3 --> C3["C3"]
```

- **IV 必须随机且不可预测**，每条消息一个新的，和密文一起发送。
- 数据长度不是 16 的倍数时要 **填充**（PKCS#7：缺几个字节就补几个值为几的字节）。
- 加密只能串行，解密可以并行。

!!! warning "CBC 的著名陷阱：Padding Oracle"

    如果服务器在"填充不对"和"其他错误"时表现不同（报错信息、响应时间），攻击者就能利用这点差异，一个字节一个字节地把明文猜出来。

    根本原因：CBC **没有认证**，解密之前无法知道密文有没有被动过手脚。

## CTR：把分组密码变成流密码

CTR（Counter，计数器模式）：不直接加密明文，而是加密"Nonce + 计数器"，得到密钥流，再与明文异或。

```mermaid
flowchart TD
    N1["Nonce ‖ 计数器 1"] --> E1["AES 加密"] --> K1["密钥流 1"] --> X1(("⊕"))
    P1["P1"] --> X1 --> C1["C1"]
    N2["Nonce ‖ 计数器 2"] --> E2["AES 加密"] --> K2["密钥流 2"] --> X2(("⊕"))
    P2["P2"] --> X2 --> C2["C2"]
```

- 不需要填充，密文与明文等长。
- 每一块互相独立，**加解密都能并行**，还能随机访问任意位置。
- **同一把密钥下 Nonce 绝不能重复**：否则密钥流重复，等于 [两次本](preface.md)。
- 同样没有认证：攻击者翻转密文的某一位，明文对应的位也跟着翻转。

## 其他模式速览

| 模式 | 用途 | 说明 |
| --- | --- | --- |
| CFB / OFB | 老协议 | 早期把分组密码变成流密码的做法，已被 CTR 取代 |
| XTS | **磁盘加密** | BitLocker、FileVault、LUKS 在用；扇区大小固定、没地方放 Nonce 和 Tag 时的专用方案 |
| GCM | **通用首选** | CTR 加密 + GMAC 认证，属于 [AEAD](aead.md) |
| CCM | 物联网 | CTR 加密 + CBC-MAC 认证，蓝牙、Wi-Fi 在用 |

## 一张表看懂

| 模式 | 可并行 | 需要填充 | IV / Nonce 要求 | 防篡改 | 状态 |
| --- | :---: | :---: | --- | :---: | --- |
| ECB | ✅ | ✅ | 无 | ❌ | <span class="hc-tag bad">禁用</span> |
| CBC | 仅解密 | ✅ | 随机、不可预测 | ❌ | <span class="hc-tag warn">遗留</span> |
| CFB / OFB | CFB 仅解密 | ❌ | CFB 随机不可预测；OFB 不可重复 | ❌ | <span class="hc-tag warn">遗留</span> |
| CTR | ✅ | ❌ | 不可重复 | ❌ | <span class="hc-tag warn">需配 MAC</span> |
| XTS | ✅ | ❌ | 扇区号 | ❌ | <span class="hc-tag new">仅磁盘加密</span> |
| **GCM** | ✅ | ❌ | 不可重复 | ✅ | <span class="hc-tag ok">推荐</span> |

## 结论：直接用 AEAD

```mermaid
flowchart LR
    CTR["CTR 模式<br/>负责加密"] --> GCM(["GCM"])
    GMAC["GMAC<br/>负责认证"] --> GCM
    GCM --> OUT["密文 + Tag<br/>看不懂，也改不了"]
```

CBC、CTR 这些"裸"模式只解决了保密，没解决防篡改。自己再拼一个 [MAC](../mac/index.md) 上去，很容易拼错顺序或漏掉字段。

!!! tip "最佳实践"

    - 新代码一律用 [AEAD](aead.md)：`AES-256-GCM` 或 `ChaCha20-Poly1305`。
    - 代码审查时搜索 `ECB`，以及没有指定模式的 `AES` 调用。
    - 维护老系统里的 CBC：IV 每次随机生成，并采用"先加密、后 MAC"（Encrypt-then-MAC），MAC 要覆盖 IV 和密文。
    - CTR / GCM 的 Nonce 用计数器或足够长的随机数，绝不复用。
    - 磁盘 / 数据库文件的透明加密交给操作系统或专用方案（XTS），不要自己发明。

下一步：[认证加密 AEAD](aead.md)
