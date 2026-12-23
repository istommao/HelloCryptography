---
comments: true
---

# Merkle 树

!!! abstract "一句话"

    Merkle 树把一大堆数据 **层层哈希成一个根**。只要记住这 32 字节的根，就能用几个哈希证明"某条数据确实在里面"——Git、区块链、证书透明度都靠它。

## 长什么样

把每条数据各自哈希，再两两合并，一直合到只剩一个：

```mermaid
flowchart TD
    R["根 Root<br/>H(H12 + H34)"] --> H12["H12<br/>H(H1 + H2)"]
    R --> H34["H34<br/>H(H3 + H4)"]
    H12 --> H1["H1 = H(tx1)"]
    H12 --> H2["H2 = H(tx2)"]
    H34 --> H3["H3 = H(tx3)"]
    H34 --> H4["H4 = H(tx4)"]
```

- **叶子**：每条数据的哈希
- **内部节点**：两个孩子拼起来再哈希
- **根**：整棵树的"总指纹"

任何一条数据变了，它上方一路到根的哈希 **全都会变**。所以只要根没变，整批数据就一个字节都没变。

## 包含证明：只要 log₂n 个哈希

问题：我只知道根，怎么确认 `tx3` 在这棵树里？

不需要拿到全部数据。对方只要给出 **从 tx3 到根这条路上的"兄弟节点"**：

```mermaid
flowchart TD
    R["根 Root<br/>和我记住的一致吗？"] --> H12["H12<br/>对方提供"]
    R --> H34["H34<br/>自己算"]
    H34 --> H3["H3<br/>自己算"]
    H34 --> H4["H4<br/>对方提供"]
    H3 --> T["tx3<br/>待验证的数据"]
    style H12 stroke:#E8A33D,stroke-width:3px
    style H4 stroke:#E8A33D,stroke-width:3px
    style T stroke:#2AA996,stroke-width:3px
```

<ol class="hc-steps">
<li>自己算 <code>H3 = H(tx3)</code></li>
<li>用对方给的 <code>H4</code>，算 <code>H34 = H(H3 + H4)</code></li>
<li>用对方给的 <code>H12</code>，算 <code>Root = H(H12 + H34)</code></li>
<li>和自己记住的根比对，一致就证明 tx3 在树里</li>
</ol>

证明的大小只和 **树的高度** 有关：

<div class="hc-stats">
<div><b>4 条</b><span>数据 → 2 个哈希</span></div>
<div><b>100 万条</b><span>数据 → 20 个哈希</span></div>
<div><b>10 亿条</b><span>数据 → 30 个哈希（不到 1 KB）</span></div>
</div>

## 谁在用

<div class="grid cards" markdown>

-   :material-git:{ .lg .middle } **Git**

    ---

    文件、目录、提交层层哈希。一个提交 ID 就锁定了整个仓库的历史。

-   :material-bitcoin:{ .lg .middle } **比特币 / 以太坊**

    ---

    区块头只存交易的 Merkle 根。轻钱包不下载全部交易也能验证某笔交易。

-   :material-certificate:{ .lg .middle } **证书透明度 CT**

    ---

    所有签发的证书都进入只增不改的 Merkle 日志，CA 乱发证书会被发现。

-   :material-share-variant:{ .lg .middle } **BitTorrent / IPFS**

    ---

    从不可信的节点分块下载，每一块都能立刻校验。

-   :material-harddisk:{ .lg .middle } **ZFS 等文件系统**

    ---

    数据块校验和逐层向上汇总，静默损坏无处藏身。

-   :material-draw-pen:{ .lg .middle } **哈希签名**

    ---

    后量子签名 [SLH-DSA](../pqc/hash_based.md) 用 Merkle 树把大量一次性密钥汇成一个公钥。

</div>

## 两个容易踩的坑

!!! warning "叶子和内部节点要区分开"

    如果叶子和内部节点用同一种算法，攻击者可以把"两个哈希拼起来"冒充成一条数据，造出一棵 **根相同但内容不同** 的树。

    解决办法是域分离（RFC 6962 的做法）：

    - 叶子：`H(0x00 + 数据)`
    - 内部节点：`H(0x01 + 左 + 右)`

!!! warning "节点数是奇数时怎么办"

    简单地"把最后一个复制一份"会让不同的数据列表得到相同的根——比特币早期就因此出过漏洞。更稳妥的做法是让落单的节点直接升到上一层。

## 代码

下面是一个最小实现，仅供学习，生产环境请用成熟库。

=== "Python"

    ```python
    import hashlib

    def H(data: bytes) -> bytes:
        return hashlib.sha256(data).digest()

    def leaf(data):            # 叶子：前缀 0x00
        return H(b"\x00" + data)

    def node(left, right):     # 内部节点：前缀 0x01
        return H(b"\x01" + left + right)

    def build(items):
        """返回每一层的哈希：levels[0] 是叶子层，levels[-1][0] 是根"""
        level = [leaf(x) for x in items]
        levels = [level]
        while len(level) > 1:
            nxt = [node(level[i], level[i + 1]) for i in range(0, len(level) - 1, 2)]
            if len(level) % 2:             # 落单的节点直接升到上一层
                nxt.append(level[-1])
            level = nxt
            levels.append(level)
        return levels

    def prove(levels, index):
        """包含证明：从叶子到根，一路上的兄弟哈希"""
        proof = []
        for level in levels[:-1]:
            sibling = index ^ 1
            if sibling < len(level):
                proof.append(("L" if sibling < index else "R", level[sibling]))
            index //= 2
        return proof

    def verify(root, item, proof):
        h = leaf(item)
        for side, sibling in proof:
            h = node(sibling, h) if side == "L" else node(h, sibling)
        return h == root

    txs = [b"tx1", b"tx2", b"tx3", b"tx4"]
    levels = build(txs)
    root = levels[-1][0]

    proof = prove(levels, 2)               # 证明 tx3 在树里
    print(len(proof))                      # 2：只需要 H4 和 H12
    print(verify(root, b"tx3", proof))     # True
    print(verify(root, b"txX", proof))     # False
    ```

!!! tip "最佳实践"

    - 叶子与内部节点 **必须做域分离**。
    - 底层哈希用 SHA-256 或 BLAKE3，不要用 MD5 / SHA-1。
    - 根必须从 **可信渠道** 获得（区块头、签名、多方见证），否则证明毫无意义。
    - 需要对接现有生态时，直接按对应规范实现（如 RFC 6962），不要自创结构。

下一步：[消息认证码](../mac/index.md)
