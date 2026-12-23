# HelloCryptography
Hello Cryptography

- CN: https://hello-crypto.cn/


一本图文并茂、能运行、可讨论的密码学入门教程：从古典密码到后量子密码。

## 内容

| 章节 | 内容 |
| --- | --- |
| 密码学简介 / 基础知识 | 历史、古典密码、安全性衡量、编码、数学基础、困难问题 |
| 随机数 / Hash / MAC | CSPRNG、SHA-2、SHA-3、BLAKE3、Merkle 树、HMAC |
| 对称密码学 | AES、分组模式、AEAD、ChaCha20 / XChaCha20、Salsa20 |
| 密钥派生与口令 | HKDF、Argon2id、scrypt、bcrypt、PBKDF2 |
| 非对称密码学 | RSA、Diffie-Hellman、椭圆曲线、ECDSA、X25519、Ed25519 |
| 数字签名与 PKI / 混合密码学 | 证书、信任链、HPKE、信封加密 |
| 密码协议 | TLS 1.3、Signal / MLS、SSH、WireGuard、Passkeys、JWT、PAKE |
| 后量子密码学 | ML-KEM、ML-DSA、SLH-DSA、迁移路线 |
| 前沿密码学 | 秘密分享、MPC、零知识证明、同态加密 |
| 国密算法 | SM2、SM3、SM4、SM9、ZUC |
| 最佳实践 | 算法选择速查表、常见错误、著名漏洞复盘、密钥管理 |

## 本地预览

```bash
pip install mkdocs-material
mkdocs serve
```

推送到 `main` 分支后，GitHub Actions 会自动构建并发布站点。


![screenshot](/assets/screenshot.png)


## License

The texts, codes, images, photos, and videos in this repository are licensed under [CC BY-NC-SA-4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
