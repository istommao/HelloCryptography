---
comments: true
---

# AES 代码

!!! abstract "一句话"

    实际写代码时，"AES 加密" = **AES-256-GCM**：每次生成新的 Nonce，把 `nonce ‖ 密文 ‖ tag` 打包在一起存储或传输。

## 密文长什么样

加密的输出不只是密文，还要带上解密所需的 Nonce 和防篡改的 Tag。最通用的打包格式：

<div class="hc-blocks">
<span class="k">Nonce<br/>12 字节</span><span class="c">密文 Ciphertext<br/>与明文等长</span><span class="x">Tag<br/>16 字节</span>
</div>

所以密文总是比明文长 **28 字节**。Nonce 和 Tag 都不需要保密。

```mermaid
flowchart LR
    P["明文"] --> E(["AES-256-GCM 加密"])
    K["密钥 32 字节"] --> E
    R["随机生成 Nonce"] --> E
    E --> B["打包<br/>nonce ‖ 密文 ‖ tag"]
    B --> S["拆包<br/>取出前 12 字节 nonce"]
    S --> D(["验证 tag 并解密"])
    K --> D
    D --> P2["明文<br/>或报错"]
```

## 完整示例

三种语言实现的是同一件事：`encrypt` 返回打包好的数据，`decrypt` 拆包、验证并解密。

=== "Python"

    ```bash title="安装 cryptography"
    pip install cryptography
    ```

    ```python
    import os
    from cryptography.hazmat.primitives.ciphers.aead import AESGCM

    NONCE_SIZE = 12

    def encrypt(key: bytes, plaintext: bytes, aad: bytes = b"") -> bytes:
        nonce = os.urandom(NONCE_SIZE)                 # 每次加密都重新生成
        ct = AESGCM(key).encrypt(nonce, plaintext, aad)
        return nonce + ct                              # nonce ‖ 密文 ‖ tag

    def decrypt(key: bytes, blob: bytes, aad: bytes = b"") -> bytes:
        nonce, ct = blob[:NONCE_SIZE], blob[NONCE_SIZE:]
        return AESGCM(key).decrypt(nonce, ct, aad)     # 被篡改会抛 InvalidTag

    key = AESGCM.generate_key(bit_length=256)
    blob = encrypt(key, "Hello 密码学".encode(), b"v1")
    print(decrypt(key, blob, b"v1").decode())          # Hello 密码学
    ```

=== "JavaScript"

    ```js
    // 浏览器与 Node.js 通用（Web Crypto API）
    const b64ToBytes = (b64) => Uint8Array.from(atob(b64), (c) => c.charCodeAt(0));
    const bytesToB64 = (bytes) => {
      let s = "";                                  // 分段拼接，避免大数组撑爆调用栈
      for (let i = 0; i < bytes.length; i += 0x8000)
        s += String.fromCharCode(...bytes.subarray(i, i + 0x8000));
      return btoa(s);
    };

    const importAesKey = (keyB64) =>
      crypto.subtle.importKey("raw", b64ToBytes(keyB64), "AES-GCM", false, ["encrypt", "decrypt"]);

    // 加密：返回 Base64( nonce ‖ 密文 ‖ tag )
    const aesGcmEncrypt = async (keyB64, text) => {
      const key = await importAesKey(keyB64);
      const iv = crypto.getRandomValues(new Uint8Array(12)); // 每次都重新生成
      const ct = await crypto.subtle.encrypt({ name: "AES-GCM", iv }, key, new TextEncoder().encode(text));
      return bytesToB64(new Uint8Array([...iv, ...new Uint8Array(ct)]));
    };

    // 解密：拆出 nonce，再验证并解密（被篡改会 reject）
    const aesGcmDecrypt = async (keyB64, blobB64) => {
      const key = await importAesKey(keyB64);
      const blob = b64ToBytes(blobB64);
      const pt = await crypto.subtle.decrypt({ name: "AES-GCM", iv: blob.slice(0, 12) }, key, blob.slice(12));
      return new TextDecoder().decode(pt);
    };

    const keyB64 = bytesToB64(crypto.getRandomValues(new Uint8Array(32))); // 256 位密钥
    const blob = await aesGcmEncrypt(keyB64, "Hello 密码学");
    console.log(await aesGcmDecrypt(keyB64, blob));
    ```

=== "Golang"

    ```go
    package main

    import (
        "crypto/aes"
        "crypto/cipher"
        "crypto/rand"
        "errors"
        "fmt"
    )

    func newGCM(key []byte) (cipher.AEAD, error) {
        block, err := aes.NewCipher(key) // 32 字节密钥 = AES-256
        if err != nil {
            return nil, err
        }
        return cipher.NewGCM(block)
    }

    // Encrypt 返回 nonce ‖ 密文 ‖ tag
    func Encrypt(key, plaintext, aad []byte) ([]byte, error) {
        aead, err := newGCM(key)
        if err != nil {
            return nil, err
        }
        nonce := make([]byte, aead.NonceSize())
        rand.Read(nonce) // 每次加密都重新生成
        return aead.Seal(nonce, nonce, plaintext, aad), nil
    }

    func Decrypt(key, blob, aad []byte) ([]byte, error) {
        aead, err := newGCM(key)
        if err != nil {
            return nil, err
        }
        if len(blob) < aead.NonceSize() {
            return nil, errors.New("ciphertext too short")
        }
        nonce, ct := blob[:aead.NonceSize()], blob[aead.NonceSize():]
        return aead.Open(nil, nonce, ct, aad) // 被篡改时返回 error
    }

    func main() {
        key := make([]byte, 32)
        rand.Read(key)

        blob, _ := Encrypt(key, []byte("Hello 密码学"), []byte("v1"))
        pt, err := Decrypt(key, blob, []byte("v1"))
        fmt.Println(string(pt), err)
    }
    ```

## 几个关键细节

| 问题 | 答案 |
| --- | --- |
| 密钥从哪来？ | 随机生成 32 字节，存进密钥管理服务或环境的密钥库；**不要写死在代码里** |
| 能直接拿口令当密钥吗？ | 不能。先用 [口令哈希](../kdf/password_hashing.md)（如 Argon2id）派生出 32 字节密钥 |
| Nonce 要保密吗？ | 不用，和密文放一起即可；但同一把密钥下 **不能重复** |
| AAD 传什么？ | 不加密但要防篡改的上下文：版本号、用户 ID、记录 ID 等 |
| 解密报错怎么办？ | 整条数据丢弃，不要尝试"修复"或返回部分结果 |
| 文本怎么传？ | 密文是二进制，放进 JSON / URL 前先做 Base64 编码 |

!!! danger "千万别这么做"

    - **用 ECB 模式**：相同的明文块会加密成相同的密文块，详见 [分组模式](modes.md)。
    - **固定 IV / Nonce**：把 Nonce 写成常量、或者放在类的构造函数里重复使用。GCM 下 Nonce 重复一次，认证密钥就可能泄露。
    - **用 `Math.random()` / `random.random()` 生成密钥或 Nonce**：它们不是密码学安全的随机数。
    - **自己拼 CBC + 校验和**：需要认证加密就直接用 GCM。

!!! tip "最佳实践"

    - 统一使用 `AES-256-GCM`，输出格式固定为 `nonce(12) ‖ 密文 ‖ tag(16)`。
    - Nonce 每次加密随机生成；同一把密钥加密的消息数很大（接近 $2^{32}$ 条）之前就要轮换密钥。
    - 给密文加一个版本前缀（如 `v1:`），将来换算法时可以平滑迁移。
    - 大文件不要一次性读入内存加密：切成固定大小的块分别做 AEAD，并把「块序号 + 是否最后一块」放进 Nonce 或 AAD，否则块可以被调换、删除、截断。更省事的做法是用 libsodium `secretstream`、Tink Streaming AEAD 或 age。
    - 更省心的选择：直接用 libsodium、Tink 这类高层库，它们已经替你打包好了格式。

下一步：[分组模式](modes.md)
