---
comments: true
---

# 证书与 X.509

!!! abstract "一句话"

    **证书 = 公钥 + 身份 + 权威机构的签名。** 它回答了公钥密码学里最要紧的问题："我怎么知道这把公钥真的是你的？"

## 问题从哪来

[数字签名](index.md) 和 [密钥交换](../asymmetric/dh.md) 都默认"你已经拿到了对方真正的公钥"。

可公钥是从网络上收到的，中间人完全可以把它换成自己的：

```mermaid
flowchart LR
    S["真正的网站"] -->|"公钥 A"| M{{"中间人<br/>换成自己的公钥 M"}}
    M -->|"公钥 M"| U["你的浏览器<br/>以为这就是网站的公钥"]
```

解决办法：找一个双方都信任的第三方，为"这把公钥属于这个身份"**签名担保**。这个第三方叫证书颁发机构（CA），担保书就是 **证书**。

## 证书里有什么

X.509 是证书的通用格式标准。一张证书大致长这样：

<div class="hc-blocks">
<span class="p">主体：example.com</span>
<span class="p">主体备用名 SAN：域名列表</span>
<span class="k">主体的公钥</span>
<span>有效期：起止时间</span>
<span>颁发者：某个 CA</span>
<span>序列号与扩展</span>
<span class="c">CA 的签名</span>
</div>

| 字段 | 作用 |
| --- | --- |
| 主体（Subject）/ SAN | 证书属于谁。浏览器只认 SAN 里的域名 |
| 公钥 | 被担保的那把公钥 |
| 有效期 | 过期即失效 |
| 颁发者（Issuer） | 谁签发的，用来找上一级证书 |
| 扩展 | 用途限制（能否签发下级证书、能否用于服务器认证等） |
| 签名 | CA 用自己的私钥对以上全部内容签名 |

## 证书链

CA 的根私钥极其宝贵，平时离线锁在保险柜里。日常签发由"中间 CA"完成，于是形成一条链：

```mermaid
flowchart TD
    R["根证书 Root CA<br/>自己给自己签名<br/>预装在系统 / 浏览器里"]
    I["中间证书 Intermediate CA"]
    L["叶子证书<br/>example.com"]
    R -->|"签发"| I
    I -->|"签发"| L
```

服务器在握手时把"叶子 + 中间证书"发过来，客户端用自己预装的根证书完成验证。

## 浏览器怎么验证一张证书

<ol class="hc-steps">
<li><b>域名对得上</b>：访问的域名在证书的 SAN 列表里。</li>
<li><b>在有效期内</b>：当前时间落在起止时间之间。</li>
<li><b>签名链完整</b>：逐级用上一级的公钥验证签名，一直追溯到本机信任的根证书。</li>
<li><b>没有被吊销</b>：通过吊销列表等机制检查（详见下一页）。</li>
<li><b>用途正确</b>：扩展里允许它用于服务器身份认证。</li>
<li><b>对方真的持有私钥</b>：TLS 握手中服务器要用私钥签名，证明证书不是抄来的。</li>
</ol>

任何一步失败，浏览器就会弹出那个熟悉的红色警告页。

## DV、OV、EV

| 类型 | CA 验证了什么 | 说明 |
| --- | --- | --- |
| **DV** 域名验证 | 你控制这个域名 | 全自动、免费，绝大多数网站用它 |
| **OV** 组织验证 | 域名 + 组织真实存在 | 需要人工审核材料 |
| **EV** 扩展验证 | 更严格的组织审查 | 浏览器已不再特殊展示 |

三者的 **加密强度完全相同**，区别只在"身份核实得多仔细"。

## PEM 与 DER

| 格式 | 样子 | 常见扩展名 |
| --- | --- | --- |
| **DER** | 二进制 | `.der` `.cer` |
| **PEM** | DER 做 Base64，再加上 `-----BEGIN CERTIFICATE-----` 头尾 | `.pem` `.crt` |

两者内容一样，只是编码不同（见 [字节与编码](../basics/encoding.md)）。

## 动手看一张证书

```bash
# 查看某个网站的证书：主体、颁发者、有效期
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# 查看本地证书文件的全部内容
openssl x509 -in cert.pem -text -noout
```

## 自签名证书

自己给自己签名的证书，没有任何 CA 担保。

- **适合**：本地开发、测试环境、内部系统（配合自建 CA）。
- **不适合**：面向公众的网站——浏览器不信任它。

=== "Python"

    ```python
    import datetime

    from cryptography import x509
    from cryptography.hazmat.primitives import serialization
    from cryptography.hazmat.primitives.asymmetric import ed25519
    from cryptography.x509.oid import NameOID

    key = ed25519.Ed25519PrivateKey.generate()
    name = x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, "localhost")])
    now = datetime.datetime.now(datetime.timezone.utc)

    cert = (
        x509.CertificateBuilder()
        .subject_name(name)
        .issuer_name(name)                      # 自签名：颁发者 = 自己
        .public_key(key.public_key())
        .serial_number(x509.random_serial_number())
        .not_valid_before(now)
        .not_valid_after(now + datetime.timedelta(days=30))
        .add_extension(x509.SubjectAlternativeName([x509.DNSName("localhost")]),
                       critical=False)
        .sign(key, algorithm=None)              # Ed25519 不需要另外指定哈希
    )

    print(cert.public_bytes(serialization.Encoding.PEM).decode())
    ```

!!! warning "常见坑"

    - **代码里关闭证书校验**（`verify=False`、`InsecureSkipVerify`）：等于把 HTTPS 降级成"加密但不知道对面是谁"。
    - **服务器漏配中间证书**：有的客户端能自动补全，有的直接报错。
    - **忘了续期**：证书过期是最常见的线上事故之一，必须自动化。
    - **私钥和证书一起提交到代码仓库**：证书可以公开，私钥绝对不行。

!!! tip "最佳实践"

    - 公网服务用 ACME 自动签发和续期（如 Let's Encrypt），不要手工操作。
    - 证书密钥优先选 **ECDSA P-256**，兼容性与性能兼顾。
    - 内部服务用自建 CA 签发，而不是到处使用互不相识的自签名证书。
    - 永远不要在生产代码里关闭证书校验。
    - 监控证书到期时间，提前告警。

下一步：[PKI 与信任链](pki.md)
