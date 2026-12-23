---
comments: true
---

# 🧰 工具箱

!!! abstract "一句话"

    按"**我想做什么 → 用什么命令**"整理的速查表。日常够用的就三样：`openssl`（万能）、`ssh-keygen`（密钥与签名）、`age`（文件加密）。

## 该拿哪个工具

```mermaid
flowchart TD
    Q["我想……"] --> A["生成随机数 / 算哈希"]
    Q --> B["加密一个文件"]
    Q --> C["给文件签名"]
    Q --> D["看证书 / 查 TLS"]
    Q --> E["编码转换 / 快速试验"]
    A --> A1["openssl rand / dgst"]
    B --> B1["age"]
    C --> C1["ssh-keygen -Y 或 minisign"]
    D --> D1["openssl x509 / s_client<br/>testssl.sh"]
    E --> E1["CyberChef"]
```

!!! warning "先确认你的 openssl 是哪一个"

    macOS 自带的 `/usr/bin/openssl` 其实是 **LibreSSL**，版本较旧：不能用 `genpkey` 生成 Ed25519 密钥，没有 SHA-3，也没有后量子算法。

    ```bash
    openssl version          # 看到 LibreSSL 就说明是系统自带的
    brew install openssl     # 安装新版 OpenSSL，并确认它排在 PATH 前面
    ```

    下面的命令在 OpenSSL 3.5 及以上版本实测通过。

## 随机数

| 我想…… | 命令 |
| --- | --- |
| 生成 32 字节密钥（十六进制） | `openssl rand -hex 32` |
| 生成随机口令（Base64） | `openssl rand -base64 24` |
| 不依赖 openssl | `head -c 32 /dev/urandom | base64` |
| 在 Python 里 | `python3 -c "import secrets; print(secrets.token_urlsafe(32))"` |

## 哈希与 MAC

```bash
# 字符串的 SHA-256（注意 -n，否则会把换行符也算进去）
echo -n "Hello Cryptography" | openssl dgst -sha256
# SHA2-256(stdin)= c1b2a7351baf40d991b3a1d88e2e82c9036b92df830fb82ed70850b8d820d3b5

# SHA3-256
echo -n "Hello Cryptography" | openssl dgst -sha3-256

# 文件的 SHA-256（校验下载文件）
shasum -a 256 file.iso        # macOS
sha256sum file.iso            # Linux

# HMAC-SHA-256
echo -n "Hello Cryptography" | openssl dgst -sha256 -hmac "secret-key"
```

## 编码转换

| 我想…… | 命令 |
| --- | --- |
| 转 Base64 | `echo -n "Hello" | base64` |
| Base64 解码 | `echo "SGVsbG8=" | base64 -d` |
| 转十六进制 | `echo -n "Hello" | xxd -p` |
| 十六进制还原 | `echo "48656c6c6f" | xxd -r -p` |

## 生成密钥对

```bash
# Ed25519（签名）
openssl genpkey -algorithm ed25519 -out ed25519.pem
openssl pkey -in ed25519.pem -pubout -out ed25519.pub

# X25519（密钥交换）
openssl genpkey -algorithm x25519 -out x25519.pem

# 后量子：ML-KEM-768 / ML-DSA-65（OpenSSL 3.5+）
openssl genpkey -algorithm ML-KEM-768 -out mlkem.pem
openssl genpkey -algorithm ML-DSA-65  -out mldsa.pem

# SSH 密钥
ssh-keygen -t ed25519 -C "you@example.com"
ssh-keygen -lf ~/.ssh/id_ed25519.pub      # 查看指纹
```

## 签名与验签

=== "openssl"

    ```bash
    openssl pkeyutl -sign -inkey ed25519.pem -rawin -in msg.txt -out msg.sig
    openssl pkeyutl -verify -pubin -inkey ed25519.pub -rawin -in msg.txt -sigfile msg.sig
    # Signature Verified Successfully
    ```

=== "ssh-keygen"

    ```bash
    # 用现成的 SSH 密钥给文件签名，生成 msg.txt.sig
    ssh-keygen -Y sign -f ~/.ssh/id_ed25519 -n file msg.txt

    # 验证：allowed_signers 里每行是 "身份 公钥"
    echo "you@example.com $(cat ~/.ssh/id_ed25519.pub)" > allowed_signers
    ssh-keygen -Y verify -f allowed_signers -I you@example.com -n file -s msg.txt.sig < msg.txt
    ```

=== "minisign"

    ```bash
    # 需要另行安装；专做一件事的极简签名工具
    minisign -G                               # 生成密钥对
    minisign -Sm release.tar.gz               # 签名
    minisign -Vm release.tar.gz -p minisign.pub   # 验签
    ```

Git 提交也可以直接用 SSH 密钥签名，不再需要 GPG。

## 加密文件：用 age

`openssl enc` **不支持 AEAD**（执行 `-aes-256-gcm` 会直接报错），用它加密的文件无法发现篡改。加密文件请用 [age](https://github.com/FiloSottile/age){ target="_blank" }：

```bash
# 需要另行安装：brew install age
age-keygen -o key.txt                          # 生成密钥，公钥形如 age1...
age -r age1ql3z7hjy... -o secret.age secret.txt    # 用对方公钥加密
age -d -i key.txt -o secret.txt secret.age     # 用自己私钥解密

age -p -o secret.age secret.txt                # 或者：用口令加密
age -R ~/.ssh/id_ed25519.pub -o secret.age secret.txt   # 或者：直接用 SSH 公钥
```

age 内部是 X25519 + ChaCha20-Poly1305，没有可配置项，也就没有配错的可能。

!!! info "GPG 呢？"

    GPG 功能强大但历史包袱重、选项多、容易用错。只在对方要求时使用；新场景加密用 age，签名用 minisign 或 SSH 签名。

## 证书与 TLS

```bash
# 查看证书文件
openssl x509 -in cert.pem -noout -subject -issuer -dates -fingerprint -sha256
openssl x509 -in cert.pem -noout -text         # 全部细节

# 连接服务器，查看协商结果
openssl s_client -connect cloudflare.com:443 -brief </dev/null
# Protocol version: TLSv1.3
# Ciphersuite: TLS_AES_256_GCM_SHA384
# Negotiated TLS1.3 group: X25519MLKEM768

# 查看线上证书的有效期
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -subject -dates

# 生成自签名证书（仅测试用）
openssl req -x509 -newkey ed25519 -nodes -keyout key.pem -out cert.pem \
  -days 30 -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"
```

| 工具 | 用途 |
| --- | --- |
| mkcert | 一条命令生成 **本机信任** 的开发证书：`mkcert -install && mkcert localhost` |
| step（step-cli） | 证书申请、查看、搭建私有 CA 的现代命令行工具 |
| testssl.sh | 全面体检服务器的 TLS 配置：`testssl.sh example.com` |
| SSL Labs | Qualys 的在线检测服务，给公网站点的 TLS 配置打分 |
| Wireshark | 抓包看 TLS 握手的每一条消息，学协议的最佳方式 |

## 在线瑞士军刀：CyberChef

[CyberChef](https://gchq.github.io/CyberChef/){ target="_blank" } 把编码、哈希、加解密做成可拖拽的"配方"，适合快速试验和教学。

!!! danger "不要把真实的密钥、口令粘贴到任何在线工具里"

    CyberChef 在浏览器本地运行，但养成习惯：生产环境的秘密只在自己的机器上处理。

## 速查总表

| 我想…… | 用什么 |
| --- | --- |
| 生成密钥 / 随机口令 | `openssl rand` |
| 校验下载文件 | `shasum -a 256` / `sha256sum` |
| 加密文件发给别人 | `age` |
| 给发布包签名 | `minisign` / `ssh-keygen -Y sign` |
| 登录服务器 | `ssh-keygen -t ed25519` |
| 本地 HTTPS 开发 | `mkcert` |
| 检查网站 TLS | `openssl s_client` / `testssl.sh` / SSL Labs |
| 研究编码和算法 | CyberChef |

!!! tip "最佳实践"

    - 命令行里 **不要把密钥写在参数上**（会进 shell 历史和进程列表），用文件或环境变量传递。
    - 私钥文件权限设为 `600`；SSH 私钥加口令保护。
    - 加密文件用 age，不要用 `openssl enc` 或带口令的 zip。
    - 定期用 testssl.sh 或 SSL Labs 检查公网服务，关闭 TLS 1.0 / 1.1 和弱套件。
    - 写脚本前先跑 `openssl version`，确认不是老旧的 LibreSSL。
