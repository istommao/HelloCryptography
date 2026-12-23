---
comments: true
---

# 字节与编码

!!! abstract "一句话"

    密码算法只处理 **字节**。Hex、Base64、PEM 都只是把字节"写成可见字符"的方式——**编码不是加密，谁都能还原。**

## 一切都是字节

- **比特（bit）**：一个 0 或 1。
- **字节（byte）**：8 个比特，取值 0~255。

密钥、明文、密文、哈希值、签名……在密码学里统统是一串字节。

<div class="hc-stats">
<div><b>16 字节</b><span>128 位：AES 分组、AES-128 密钥</span></div>
<div><b>32 字节</b><span>256 位：SHA-256 输出、AES-256 密钥、X25519 公钥</span></div>
<div><b>64 字节</b><span>512 位：Ed25519 签名、SHA-512 输出</span></div>
</div>

## 文本要先变成字节

字符串不能直接加密，要先用 **UTF-8** 编码成字节：

<div class="hc-blocks">
<span class="p">"A"</span><span class="op">→</span><span class="c">41</span><span class="op">　　</span><span class="p">"你"</span><span class="op">→</span><span class="c">e4</span><span class="c">bd</span><span class="c">a0</span>
</div>

一个英文字母占 1 字节，一个汉字通常占 3 字节。

!!! warning "常见坑"

    同一段文字用 UTF-8 和 GBK 编码，得到的字节不同，**哈希值和签名也就完全不同**。跨语言、跨系统对接时，先约定好统一用 UTF-8。

## 把字节写出来：Hex 与 Base64

原始字节里有大量不可见字符，没法直接打印或放进 JSON，所以需要编码成文本。

```mermaid
flowchart LR
    T["文本<br/>Hi!"] -->|"UTF-8 编码"| B["字节<br/>48 69 21"]
    B -->|"Hex"| H["486921"]
    B -->|"Base64"| S["SGkh"]
    H -->|"解码"| B
    S -->|"解码"| B
```

**Hex（十六进制）**：每个字节写成 2 个字符（0-9、a-f）。

<div class="hc-blocks">
<span class="p">H</span><span class="p">i</span><span class="p">!</span><span class="op">→</span><span class="c">48</span><span class="c">69</span><span class="c">21</span>
</div>

**Base64**：每 3 个字节（24 比特）切成 4 组，每组 6 比特，对应 64 个可见字符中的一个。

<div class="hc-blocks">
<span class="p">01001000</span><span class="p">01101001</span><span class="p">00100001</span>
</div>
<div class="hc-blocks">
<span class="k">010010</span><span class="k">000110</span><span class="k">100100</span><span class="k">100001</span><span class="op">→</span><span class="c">S</span><span class="c">G</span><span class="c">k</span><span class="c">h</span>
</div>

字节数不是 3 的倍数时，末尾用 `=` 补齐：`Hello` → `SGVsbG8=`。

### 三种写法对比

| | Hex | Base64 | Base64URL |
| --- | --- | --- | --- |
| 字符集 | `0-9 a-f` | `A-Z a-z 0-9 + /` | `A-Z a-z 0-9 - _` |
| 体积膨胀 | 2 倍 | 约 1.33 倍 | 约 1.33 倍 |
| 填充 `=` | 无 | 有 | 通常省略 |
| 字节 `fb ff` 写成 | `fbff` | `+/8=` | `-_8` |
| 常见于 | 哈希值、调试输出 | 证书、邮件、JSON 里的二进制 | URL、JWT、文件名 |

!!! warning "常见坑"

    - 标准 Base64 里的 `+` `/` `=` 放进 URL 会出问题，URL 里请用 **Base64URL**。
    - Hex 不区分大小写，但 **比较前要统一大小写**；Base64 区分大小写。
    - 密钥长度要按 **解码后的字节数** 算：32 字节的密钥写成 Hex 是 64 个字符，写成 Base64 是 44 个字符。

## 编码不是加密

!!! danger "千万别这么做"

    ```text
    Authorization: Basic YWRtaW46MTIzNDU2
    ```

    这串字符看着像"加密过"，其实任何人都能一秒解码出 `admin:123456`。

    **编码没有密钥**，目的只是换一种写法；**加密必须有密钥**，没有密钥就还原不了。把口令或密钥做个 Base64 就存起来、传出去，等于明文。

| | 编码 Encoding | 加密 Encryption | 哈希 Hashing |
| --- | --- | --- | --- |
| 需要密钥？ | ❌ | ✅ | ❌ |
| 能还原？ | 任何人都能 | 只有持有密钥的人能 | 不能 |
| 目的 | 方便传输和显示 | 保密 | 生成"指纹" |
| 例子 | Hex、Base64、URL 编码 | AES、ChaCha20 | SHA-256 |

## 字节序：大端与小端

一个多字节的整数，先写高位还是先写低位？

<div class="hc-blocks">
<span>0x12345678</span><span class="op">→</span><span class="op">大端</span><span class="p">12</span><span class="p">34</span><span class="p">56</span><span class="p">78</span><span class="op">　</span><span class="op">小端</span><span class="k">78</span><span class="k">56</span><span class="k">34</span><span class="k">12</span>
</div>

- **大端（Big-Endian）**：高位在前，和人写数字的习惯一样。SHA-2、网络协议、RSA 大整数使用。
- **小端（Little-Endian）**：低位在前。ChaCha20、X25519、Ed25519 使用。

平时用库不用操心；自己实现算法或对接测试向量时，结果对不上先查字节序。

## PEM、DER 与 ASN.1

密钥和证书文件常长这样：

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAFgaQvu4QTG8vBRz32VNxFWBSYNmqPQPKkKnnWmHdy1M=
-----END PUBLIC KEY-----
```

它其实是三层套娃：

```mermaid
flowchart LR
    A["ASN.1<br/>描述数据结构<br/>算法 + 公钥字节"] -->|"按规则序列化"| D["DER<br/>二进制字节"]
    D -->|"Base64 + 首尾标记行"| P["PEM<br/>可以复制粘贴的文本"]
```

| 名称 | 是什么 | 常见扩展名 |
| --- | --- | --- |
| **ASN.1** | 一种描述结构的语言，类似"二进制世界的 JSON Schema" | — |
| **DER** | ASN.1 的一种确定性二进制编码 | `.der` `.cer` |
| **PEM** | DER 做 Base64，再加 `-----BEGIN …-----` 首尾行 | `.pem` `.crt` `.key` |

`BEGIN` 后面的文字说明了内容类型：`PUBLIC KEY`、`PRIVATE KEY`、`CERTIFICATE` 等。更多见 [证书与 X.509](../signature/certificate.md)。

!!! danger "PEM 不等于受保护"

    `-----BEGIN PRIVATE KEY-----` 里的私钥只是 Base64 编码，**没有加密**。私钥文件要靠文件权限、口令加密或密钥管理系统来保护。

## 代码

=== "Python"

    ```python
    import base64

    data = "你好, Crypto".encode("utf-8")     # 文本 -> 字节

    hex_str = data.hex()                       # 字节 -> Hex
    b64_str = base64.b64encode(data).decode()  # 字节 -> Base64
    url_str = base64.urlsafe_b64encode(data).decode()
    print(hex_str, b64_str, url_str, sep="\n")

    # 反向：还原出一模一样的字节
    assert bytes.fromhex(hex_str) == data
    assert base64.b64decode(b64_str) == data
    print(data.decode("utf-8"))                # 字节 -> 文本

    # 字节 <-> 大整数（注意字节序）
    print(int.from_bytes(b"\x12\x34", "big"))     # 4660
    print(int.from_bytes(b"\x12\x34", "little"))  # 13330
    ```

=== "JavaScript"

    ```js
    // Node.js
    const data = new TextEncoder().encode("你好, Crypto");   // 文本 -> 字节

    const buf = Buffer.from(data);
    const hex = buf.toString("hex");            // 字节 -> Hex
    const b64 = buf.toString("base64");         // 字节 -> Base64
    const b64url = buf.toString("base64url");   // 字节 -> Base64URL
    console.log(hex, b64, b64url);

    // 反向：还原字节，再解码成文本
    const back = Buffer.from(b64, "base64");
    console.log(new TextDecoder().decode(back));
    console.log(Buffer.from(hex, "hex").equals(buf));  // true
    ```

=== "Golang"

    ```go
    package main

    import (
        "encoding/base64"
        "encoding/hex"
        "fmt"
    )

    func main() {
        data := []byte("你好, Crypto") // 文本 -> 字节（Go 字符串本身就是 UTF-8）

        hexStr := hex.EncodeToString(data)
        b64Str := base64.StdEncoding.EncodeToString(data)
        urlStr := base64.RawURLEncoding.EncodeToString(data) // 无填充的 Base64URL
        fmt.Println(hexStr, b64Str, urlStr)

        // 反向：还原字节
        raw, _ := hex.DecodeString(hexStr)
        fmt.Println(string(raw))
    }
    ```

!!! tip "最佳实践"

    - 脑子里时刻分清三件事：**文本、字节、字节的文本写法**（Hex / Base64）。
    - 文本一律先用 **UTF-8** 转成字节再做密码运算。
    - 密钥、Nonce、密文在程序内部用字节保存，只在 **存储和传输的边界** 才编码。
    - 放进 URL、JWT、文件名时用 **Base64URL**。
    - 永远不要把 Base64 / Hex 当成保护手段。

下一步：[数学基础](math.md)
