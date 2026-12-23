---
comments: true
---

# 密码学历史

!!! abstract "一句话"

    密码学的历史就是一场持续几千年的 **攻防赛**：有人造锁，就有人开锁；锁被打开，就逼出更好的锁。

## 四个时代

```mermaid
flowchart LR
    A["古典时代<br/>纸和笔<br/>~ 19 世纪"] --> B["机械时代<br/>转轮机器<br/>1900 ~ 1945"]
    B --> C["现代密码学诞生<br/>数学与计算机<br/>1949 ~ 1990"]
    C --> D["互联网与后量子<br/>全民加密<br/>1991 ~ 今天"]
```

时间线上的颜色：🟢 新发明　🔴 被攻破　🟣 前沿进展

## 古典时代：纸和笔

<ul class="hc-timeline">
<li><b>约前 5 世纪</b> 斯巴达人用 <strong>密码棒（Scytale）</strong>：把皮带缠在木棍上书写，木棍粗细就是"密钥"。</li>
<li><b>前 1 世纪</b> <strong>凯撒密码</strong>：每个字母向后移 3 位，凯撒用它传递军令。</li>
<li class="bad"><b>9 世纪</b> 阿拉伯学者 Al-Kindi 发明 <strong>频率分析</strong>，所有单表替换密码从此不再安全。</li>
<li><b>1467</b> Alberti 设计 <strong>密码盘</strong>，开创"多表替换"思路。</li>
<li><b>16 世纪</b> <strong>维吉尼亚密码</strong> 成型，此后近三百年被称为"不可破译的密码"。</li>
<li class="bad"><b>1863</b> Kasiski 公开破解维吉尼亚密码的通用方法。</li>
<li><b>1883</b> <strong>Kerckhoffs 原则</strong>：系统即使落入敌手，只要密钥没泄露就应当安全。</li>
</ul>

!!! info "小故事：频率分析"

    Al-Kindi 发现：一门语言里每个字母出现的频率是稳定的。密文里出现最多的符号，大概率对应最常用的字母。

    这是历史上第一次用 **统计学** 破解密码，详见 [古典密码学](classic.md)。

## 机械时代：机器上场

<ul class="hc-timeline">
<li class="bad"><b>1917</b> 英国破译 <strong>Zimmermann 电报</strong>，直接促成美国参加一战。</li>
<li><b>1917</b> Vernam 发明电传加密，随后演化为 <strong>一次性密码本</strong>——唯一被证明"绝对安全"的密码。</li>
<li><b>1918</b> Scherbius 为 <strong>Enigma</strong> 转轮密码机申请专利，后被德军大规模采用。</li>
<li class="bad"><b>1932</b> 波兰数学家 Rejewski 用群论首次破解 Enigma。</li>
<li class="bad"><b>二战期间</b> 图灵在布莱切利园设计 <strong>Bombe</strong> 机器，批量破译 Enigma。</li>
</ul>

!!! info "小故事：Enigma 为什么会输"

    Enigma 的设置组合是天文数字，德军因此坚信它不可破。

    但它有一个结构性弱点：**一个字母永远不会被加密成它自己**。再加上操作员的习惯（固定格式的天气预报、重复的开头），盟军找到了突破口。

    教训：密钥空间大 ≠ 安全；**人的使用方式** 也是系统的一部分。

## 现代密码学诞生：数学接管

<ul class="hc-timeline">
<li><b>1949</b> Shannon 发表《保密系统的通信理论》，密码学从"手艺"变成"科学"。</li>
<li><b>1970 ~ 1974</b> 英国 GCHQ 的 Ellis、Cocks、Williamson 秘密发现公钥密码，直到 1997 年才解密。</li>
<li><b>1976</b> Diffie 和 Hellman 发表 <strong>DH 密钥交换</strong>，公钥密码学公开诞生。</li>
<li><b>1977</b> <strong>DES</strong> 成为美国标准；同年 Rivest、Shamir、Adleman 发明 <strong>RSA</strong>。</li>
<li><b>1985</b> Koblitz 和 Miller 各自独立提出 <strong>椭圆曲线密码（ECC）</strong>。</li>
</ul>

!!! quote "Diffie & Hellman, 1976"

    "We stand today on the brink of a revolution in cryptography."（我们正站在一场密码学革命的边缘。）

    在此之前，两个人想加密通信，必须先见面交换密钥。DH 第一次让 **素未谋面的两个人，在公开的线路上商量出一把只有彼此知道的密钥**。

## 互联网与后量子时代：全民加密

<ul class="hc-timeline">
<li><b>1991</b> Zimmermann 发布 <strong>PGP</strong>，普通人第一次用上强加密。</li>
<li class="new"><b>1994</b> <strong>Shor 算法</strong>：理论上，量子计算机可以破解 RSA 和椭圆曲线。</li>
<li><b>1995</b> 网景发布 <strong>SSL</strong>，网页开始加密，后来演化为 TLS。</li>
<li class="bad"><b>1998</b> EFF 造出专用机器"Deep Crack"，56 小时暴力破解 DES。</li>
<li><b>2001</b> <strong>AES</strong> 经公开竞赛选出，取代 DES，沿用至今。</li>
<li class="bad"><b>2004</b> 王小云宣布找到 <strong>MD5 碰撞</strong>，震动学界。</li>
<li><b>2008</b> 比特币白皮书发表，哈希与数字签名撑起了区块链。</li>
<li class="new"><b>2009</b> Gentry 构造出第一个 <strong>全同态加密</strong> 方案：不解密也能计算。</li>
<li><b>2013</b> 斯诺登事件曝光大规模监听，推动全网 HTTPS 和端到端加密。</li>
<li class="bad"><b>2017</b> Google 与 CWI 公布 <strong>SHA-1 实际碰撞</strong>（SHAttered）。</li>
<li><b>2018</b> <strong>TLS 1.3</strong> 发布：更快、更简洁，砍掉所有老旧算法。</li>
<li class="new"><b>2024</b> NIST 发布首批 <strong>后量子密码标准</strong>：FIPS 203 / 204 / 205。</li>
</ul>

## 规律：攻防螺旋

回看整条时间线，同一个剧本在反复上演：

```mermaid
flowchart LR
    A["新密码出现<br/>被认为牢不可破"] --> B["被广泛使用"]
    B --> C["新的分析方法<br/>或更强的算力"]
    C --> D["密码被攻破"]
    D --> E["设计更强的密码"]
    E --> A
```

| 被攻破的 | 撑了多久 | 败给了什么 |
| --- | --- | --- |
| 单表替换 | 近千年 | 统计学（频率分析） |
| 维吉尼亚 | 约三百年 | 发现密钥的周期性 |
| Enigma | 十几年 | 数学 + 机器 + 人为失误 |
| DES | 约二十年 | 算力增长（56 位密钥太短） |
| MD5 / SHA-1 | 十几到二十年 | 更精巧的数学分析 |
| RSA / ECC | 还在服役 | 未来的量子计算机？ |

!!! tip "历史教给我们的"

    - **没有永远安全的算法**。系统要设计成"能换算法"（密码敏捷性）。
    - **公开的算法才值得信任**：AES、SHA-3、后量子标准都是全球公开竞赛、多年围攻后选出来的。
    - **破解往往来自使用方式**，而不是算法本身——Enigma 如此，今天的 Nonce 重用也如此。
    - 算法出现理论弱点时就该开始迁移，**不要等到被实际攻破**。
    - 下一轮换代已经开始：[后量子密码学](../pqc/index.md)。

下一步：[古典密码学](classic.md)
