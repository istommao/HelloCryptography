---
comments: true
---

# 常见错误

!!! abstract "一句话"

    **密码学很少输在数学上，几乎都输在"用法"上。** 下面 15 个错误覆盖了绝大多数真实事故，上线前逐条对照。

## 问题出在哪一层

```mermaid
flowchart TD
    A["算法的数学<br/>极少出事"] --> B["协议设计<br/>偶尔出事"]
    B --> C["库的实现<br/>时有发生"]
    C --> D["你的用法和配置<br/>天天出事 👈 本页"]
```

## 设计上的错

| # | ❌ 别这样 | ✅ 应该 | 为什么 |
| --- | --- | --- | --- |
| 1 | 自创算法、自创协议 | 用标准算法和成熟协议（TLS、HPKE、Noise） | "我自己破不了"不等于安全，没人审过才是最大的风险 |
| 2 | 只加密，不认证 | 用 [AEAD](../symmetric/aead.md) | 密文能被悄悄篡改，还会引出填充预言机 |
| 3 | 一把密钥到处用 | 用 [HKDF](../hybrid/hkdf.md) 按用途派生 | 加密和签名共用密钥，可能互相拆台 |
| 4 | 把 Base64、Hex、混淆当加密 | 编码是编码，加密是加密 | 没有密钥的"加密"任何人都能还原 |
| 5 | 先压缩再加密含秘密的数据 | 秘密与攻击者可控内容不要一起压缩 | 密文长度会泄露内容（CRIME / BREACH） |

!!! example "错误 4 的现场"

    ```python
    import base64
    base64.b64encode(b"password=hunter2")   # b'cGFzc3dvcmQ9aHVudGVyMg=='
    # 看着像密文，其实一行命令就解开：echo cGFz... | base64 -d
    ```

## 密钥上的错

| # | ❌ 别这样 | ✅ 应该 | 为什么 |
| --- | --- | --- | --- |
| 6 | 密钥硬编码、提交到 Git | 放 KMS / 秘密管理服务，运行时注入 | Git 历史删不干净，反编译一搜就有 |
| 7 | 密钥和密文放在一起 | 密钥单独存放，用 [信封加密](../hybrid/envelope.md) | 等于把钥匙挂在锁上 |
| 8 | 从不轮换密钥 | 定期轮换，密文带密钥版本号 | 泄露了都不知道，而且一泄露就是全部历史 |

更多细节见 [密钥管理](key_management.md)。

## 代码里的错

### 9. 用 ECB 模式

相同的明文块会变成相同的密文块，数据的"轮廓"原样保留。

```python
# ❌ ECB：很多库的默认值或示例代码
Cipher(algorithms.AES(key), modes.ECB())

# ✅ AEAD
nonce = os.urandom(12)
ct = nonce + AESGCM(key).encrypt(nonce, data, aad)
```

### 10. Nonce / IV 写死或重复

同一把密钥下 nonce 重复，GCM 和 ChaCha20-Poly1305 会直接崩盘。

```python
# ❌ 固定 nonce
nonce = b"\x00" * 12

# ✅ 每条消息一个新 nonce（或用计数器）
nonce = os.urandom(12)
```

### 11. 用快速哈希存口令

MD5、SHA-256 都太快了，一块显卡每秒能试几十亿个口令。

```python
# ❌ 快速哈希，加了盐也不够
hashlib.sha256(salt + password).hexdigest()

# ✅ 专门的口令哈希：又慢又吃内存
from argon2 import PasswordHasher
ph = PasswordHasher()
stored = ph.hash(password)
ph.verify(stored, password)
```

### 12. 用普通随机数生成密钥或 token

`random`、`Math.random()`、时间戳都是 **可预测** 的。

```python
# ❌ 可预测
token = "".join(random.choices(string.ascii_letters, k=32))

# ✅ 密码学安全
token = secrets.token_urlsafe(32)
```

### 13. 用 `==` 比较 MAC 或 token

普通比较遇到第一个不同的字节就返回，响应时间会泄露"猜对了几个字节"。

```python
# ❌ 提前返回
if tag == expected: ...

# ✅ 常数时间比较
if hmac.compare_digest(tag, expected): ...
```

原理见 [侧信道与常数时间](side_channel.md)。

### 14. 关闭证书校验

"测试环境证书报错，先关掉"——然后就一路带上了生产。

```python
# ❌ 等于没有 TLS，谁都能当中间人
requests.get(url, verify=False)

# ✅ 默认就会校验；内部 CA 用 verify="/path/to/ca.pem"
requests.get(url)
```

### 15. 吞掉解密错误继续执行

验证失败说明数据 **被改过或密钥不对**，此时拿到的任何内容都不可信。

```python
# ❌ 出错了返回空串，假装没事
try:
    data = aead.decrypt(nonce, ct, aad)
except Exception:
    data = b""

# ✅ 整条丢弃，对外只给一个统一的错误
try:
    data = aead.decrypt(nonce, ct, aad)
except InvalidTag:
    raise ValueError("decryption failed") from None
```

## 自查清单

- [ ] 没有自创算法 / 协议，没有手写的密码原语
- [ ] 对称加密全部是 AEAD，没有 ECB 和裸 CBC / CTR
- [ ] Nonce 不重复：随机或计数器，绝不写死
- [ ] 口令用 Argon2id（或 scrypt / bcrypt）存储
- [ ] 密钥、token、盐来自系统 CSPRNG
- [ ] 秘密值比较用常数时间函数
- [ ] TLS 证书校验全程开启
- [ ] 代码和 Git 历史里没有密钥（跑一遍 gitleaks）
- [ ] 密钥有轮换方案，密文带版本号
- [ ] 解密 / 验签失败时整条拒绝，不泄露细节

!!! tip "最佳实践"

    - 最有效的一招：**用高层库**（libsodium、Tink、Fernet、age），上面大半错误根本没机会犯。
    - 把这份清单放进代码评审模板，涉及密码学的改动必须有人对着过一遍。
    - 在 CI 里加上密钥扫描和静态检查（如 Semgrep、Bandit 的密码学规则）。
    - 想知道这些错误在现实中造成过什么后果，看 [著名漏洞复盘](attacks.md)。

下一步：[著名漏洞复盘](attacks.md)
