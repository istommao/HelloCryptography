---
comments: true
---

# 古典密码学

!!! abstract "一句话"

    古典密码只做两件事：**替换**（把字母换成别的字母）和 **置换**（打乱字母顺序）。它们今天全都不安全，但现代密码的核心思想都从这里来。

## 两种基本手法

```mermaid
flowchart LR
    P["明文 HELLO"] --> S["替换 Substitution<br/>换掉每个字母"]
    P --> T["置换 Transposition<br/>打乱字母位置"]
    S --> C1["KHOOR"]
    T --> C2["HLOEL"]
```

现代的 AES 仍然在重复这两件事——只不过对象从字母变成了比特，并且重复十几轮。

## 凯撒密码

规则只有一条：**每个字母在字母表上向后移动固定的位数**。移动几位，就是密钥。

![凯撒密码盘：外圈明文、内圈密文，偏移 3](../assets/figures/caesar-wheel.svg){ .hc-fig .small }

<p class="hc-cap">外圈是明文，内圈是密文。偏移 3 位：A→D，B→E，C→F……</p>

<div class="hc-blocks">
<span class="p">H</span><span class="p">E</span><span class="p">L</span><span class="p">L</span><span class="p">O</span><span class="op">→ 每个字母 +3 →</span><span class="c">K</span><span class="c">H</span><span class="c">O</span><span class="c">O</span><span class="c">R</span>
</div>

=== "Python"

    ```python
    import string

    ALPHABET = string.ascii_uppercase

    def caesar(text: str, shift: int) -> str:
        out = []
        for ch in text.upper():
            if ch in ALPHABET:
                out.append(ALPHABET[(ALPHABET.index(ch) + shift) % 26])
            else:
                out.append(ch)          # 空格、标点原样保留
        return "".join(out)

    cipher = caesar("HELLO CRYPTOGRAPHY", 3)
    print(cipher)                        # KHOOR FUBSWRJUDSKB
    print(caesar(cipher, -3))            # 解密：反方向移 3 位

    # 暴力破解：密钥只有 25 种，全试一遍
    for shift in range(1, 26):
        print(f"{shift:2d}  {caesar(cipher, -shift)}")
    ```

!!! danger "弱点：密钥太少"

    只有 25 种可能的偏移，手算几分钟就能全部试完。这种攻击叫 **暴力破解（Brute Force）**。

## 单表替换与频率分析

改进一下：不按固定位数移动，而是 **把字母表随机打乱**，每个字母对应一个固定的替身。

密钥数量一下变成 $26! \approx 4 \times 10^{26}$ 种，暴力破解行不通了。但它败给了统计学：

<div class="hc-stats">
<div><b>E 12.7%</b><span>英文中最常见</span></div>
<div><b>T 9.1%</b><span>第二</span></div>
<div><b>A 8.2%</b><span>第三</span></div>
<div><b>O 7.5%</b><span>第四</span></div>
<div><b>Z 0.07%</b><span>几乎不出现</span></div>
</div>

**每个明文字母永远变成同一个密文字母，所以频率原样保留了下来。**

<ol class="hc-steps">
<li>统计密文里每个符号出现的次数。</li>
<li>出现最多的符号，大概率是 E；其次可能是 T、A、O。</li>
<li>再利用常见组合（TH、HE、THE、双写 LL / EE）逐步猜出其余字母。</li>
</ol>

!!! info "9 世纪的发明"

    频率分析由阿拉伯学者 Al-Kindi 提出。这是第一个"不用试遍密钥"就能破解密码的方法——密码 **分析** 学由此诞生。

## 维吉尼亚密码

想抹平频率？那就 **让同一个字母每次变成不同的字母**。

维吉尼亚密码用一个单词当密钥，密钥的每个字母决定当前位置的偏移量（A=0，B=1，…），用完就从头循环：

| 明文 | A | T | T | A | C | K | A | T | D | A | W | N |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 密钥 | L | E | M | O | N | L | E | M | O | N | L | E |
| 密文 | **L** | X | F | **O** | P | V | **E** | F | R | **N** | H | R |

四个明文 `A` 分别变成了 `L`、`O`、`E`、`N`，频率被打散了。

!!! danger "弱点：密钥在重复"

    密钥 `LEMON` 每 5 个字母循环一次。于是第 1、6、11… 个字母其实是 **同一个凯撒密码**。

    只要猜出密钥长度（Kasiski 的方法：找密文里重复片段的间距），就能拆成 5 个凯撒密码，逐个用频率分析破解。

    如果密钥 **和明文一样长、完全随机、只用一次** 呢？那就是无法破解的 [一次性密码本](../symmetric/preface.md)。

## 置换密码

置换密码不改字母，只 **打乱顺序**。最简单的是栅栏密码：把明文按"之"字形写成两行，再逐行读出。

<div class="hc-blocks">
<span class="p">H</span><span class="op">·</span><span class="p">L</span><span class="op">·</span><span class="p">O</span><span class="op">·</span><span class="p">O</span><span class="op">·</span><span class="p">L</span><span class="op">·</span>
</div>
<div class="hc-blocks">
<span class="op">·</span><span class="k">E</span><span class="op">·</span><span class="k">L</span><span class="op">·</span><span class="k">W</span><span class="op">·</span><span class="k">R</span><span class="op">·</span><span class="k">D</span>
</div>
<div class="hc-blocks">
<span>HELLOWORLD</span><span class="op">→</span><span class="c">HLOOL</span><span class="c">ELWRD</span>
</div>

字母频率完全没变（一看就知道是置换），多试几种排列方式就能还原。

## Enigma：古典密码的巅峰

Enigma 是一台机械版的"超级维吉尼亚"：每按一次键，转轮转动一格，**替换表随之改变**。

```mermaid
flowchart LR
    K["键盘<br/>按下 A"] --> PB["插线板"]
    PB --> R["三个转轮<br/>每次按键都会转动"]
    R --> RF["反射器"]
    RF --> R2["三个转轮<br/>原路返回"]
    R2 --> PB2["插线板"]
    PB2 --> L["灯板<br/>亮起 G"]
```

- 设置组合约 $1.6 \times 10^{20}$ 种，周期长到一条电报内不会重复。
- 结构性弱点：反射器导致 **字母永远不会加密成自己**。
- 使用上的弱点：电报开头格式固定（如天气预报），给了破译者"已知明文"。

故事见 [密码学历史](history.md)。

## 汇总

| 密码 | 类型 | 密钥空间 | 败给了 | 今天 |
| --- | --- | --- | --- | --- |
| 凯撒 | 单表替换 | 25 | 暴力破解 | <span class="hc-tag bad">已破解</span> |
| 随机单表替换 | 单表替换 | $26!$ | 频率分析 | <span class="hc-tag bad">已破解</span> |
| 维吉尼亚 | 多表替换 | $26^{n}$（n 为密钥长度） | 密钥周期 + 频率分析 | <span class="hc-tag bad">已破解</span> |
| 栅栏等 | 置换 | 很小 | 穷举排列 | <span class="hc-tag bad">已破解</span> |
| Enigma | 机械多表替换 | 约 $2^{67}$ | 结构弱点 + 已知明文 | <span class="hc-tag bad">已破解</span> |

!!! question "想一想"

    随机单表替换有 $2^{88}$ 种密钥，比 Enigma 还多，却更容易破。为什么？

    因为 **密钥空间大只是必要条件**。密文里只要残留明文的统计规律，攻击者就不需要去试密钥。

!!! tip "古典密码留下的教训"

    - **密钥空间要大**，大到暴力破解不现实（今天的标准是至少 $2^{128}$）。
    - **密文不能泄露明文的统计规律**——现代密码要求密文看起来和随机数无法区分。
    - **密钥不能重复使用**：维吉尼亚死于密钥循环，现代流密码死于 Nonce 重用，是同一个错误。
    - **别指望算法保密**：机器会被缴获，代码会被逆向。安全只能押在密钥上——这就是 [Kerckhoffs 原则](modern.md)。
    - 古典密码只用于学习和解谜游戏，**任何真实场景都不要用**。

下一步：[现代密码学](modern.md)
