# Lecture 8. Hash Functions and Applications

PRG 把一个较短的随机种子扩展成较长的伪随机字符串，而哈希函数将较长的字符串转换为较短的定长字符串，称为 Digest（摘要）

形式化的，一个哈希函数由两个算法组成：

$$
\Pi=(\operatorname{Gen},H)
$$

| 算法 | 输入  | 输出                                                       |
| ---- | ----- | ---------------------------------------------------------- |
| Gen  | $1^n$ | 哈希函数的参数 $s$                                         |
| H    | $s,x$ | 固定长度的摘要 $H^s(x):\{0,1\}^*\rightarrow\{0,1\}^{l(n)}$ |

这里参数 $s$ 公开，因为哈希函数的目标是已知参数的情况下依旧满足 Collision Resistance（抗碰撞性），而不是什么保密性。实际的哈希函数（比如 SHA-256）通常没有需要单独生成的 $s$

如果一个哈希函数只能接受固定长度的输入，并且输入比输出更长，称它为 Compression Function（压缩函数）

## Collision Resistance

哈希碰撞即给定一个哈希函数 $H$，存在两条不同的消息 $x,x'$ 满足：

$$
x\neq x'\ \land\ H(x)=H(x')
$$

对于一个安全的密码学哈希函数，哈希碰撞也是一定存在的，因为输入域通常远大于输出域。从密码学角度来说，抗碰撞性指的是任意的 PPT Attacker 无法以不可忽略的概率找到碰撞

### Hash-coll

我们引入安全实验 Hash-coll，记作 $\operatorname{Hash\text{-}coll}_{A,\Pi}(n)$

1. 挑战者运行 $\operatorname{Gen}(1^n)$，得到 $s$。
2. 将 $s$ 直接提供给攻击者 $A$。
3. 攻击者输出两个字符串 $x,x'$。
4. 如果同时满足 $\begin{cases}x\neq x'\\H^s(x)=H^s(x')\end{cases}$，则攻击成功，实验输出 1，否则输出 0

对于任意 PPT 攻击者 $A$，若存在可忽略函数 $\operatorname{negl}$，使得

$$
\Pr[\operatorname{Hash\text{-}coll}_{A,\Pi}(n)=1]
\leq\operatorname{negl}(n)
$$

那么我们称该哈希函数具有 Collision Resistance

> 事实上，总共有三种级别的 Resistance
>
> - Collision Resistance 是最强的抗性，攻击者只需要寻找任意满足碰撞条件的 $x,x'$
> - Second-Preimage Resistance 稍弱，攻击者得到一个指定消息 $x$，需要寻找另一个不同的消息 $x'$ 进行碰撞
> - Preimage Resistance 最弱，攻击者得到一个目标哈希值 $y$，需要寻找任意的消息 $x$ 满足 $H(x)=y$
>
> 这门课中提到的碰撞都指的是 Collision Resistance

## Merkle-Damgård Transform

Ch7 中提到如何利用固定长度的 MAC 构造支持任意长度消息的 MAC，对于哈希函数也是如此：如何利用固定长度的 Compression Function 构造支持任意长度输入的 Hash Function

我们引入 MD Transform：假设我们拥有一个抗碰撞的压缩函数

$$
h^s:\{0,1\}^{a+b}\rightarrow\{0,1\}^a
$$

其中我们将输入分为两部分：$a$-bit 的内部状态 $z_{i-1}$ + $b$-bit 的消息分组 $x_i$，这就类似于 CBC-MAC 的链式计算构造 $z_i=h^s(z_{i-1}\Vert x_i)$

具体的，我们进行下面的步骤：

- 分块与填充：对于输入 $x$，长度为 $L$（要求 $L < 2^b$，以确保长度值能装入一个 $b$-bit 分组），先补零到分组长度 $b$ 的整数倍，然后划分为 $B=\left\lceil\frac{L}{b}\right\rceil$ 个分组。额外添加一个存储原始消息长度 $L$ 的分组在输入最后面，得到

$$
x_1\Vert x_2\Vert\cdots\Vert x_B(\operatorname{pad(0)})\Vert \operatorname{encode}_b(L)
$$

> 比如以 $b=4$ 为例，$x=101101001$（长度 $L=9$）会被填充为 $1011\Vert0100\Vert1000\Vert1001$
>
> 注意到长度信息这次被作为后缀添加，而不是和 CBC-MAC 一样的前缀

- 链式压缩：选取固定的初始状态 IV（$z_0=0^a$），依次计算 $z_i=h^s(z_{i-1}\Vert x_i)$，输出 $H^s(x)=z_{B+1}$

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 562 146" width="562" height="146" font-family="system-ui, -apple-system, sans-serif">
  <g fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5">
    <rect x="66" y="14" width="68" height="32" rx="6" />
    <rect x="250" y="14" width="92" height="32" rx="6" />
    <rect x="68" y="84" width="64" height="40" rx="6" />
    <rect x="264" y="84" width="64" height="40" rx="6" />
    <rect x="384" y="84" width="64" height="40" rx="6" />
  </g>
  <rect x="370" y="14" width="92" height="32" rx="6" fill="#5c7cfa" fill-opacity="0.12" stroke="#5c7cfa" stroke-opacity="0.85" stroke-width="1.5" />
  <rect x="476" y="84" width="76" height="40" rx="6" fill="#4caf50" fill-opacity="0.14" stroke="#4caf50" stroke-width="1.5" />
  <g fill="none" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
    <path d="M 100 46 V 83 M 96 77 L 100 83 L 104 77 M 296 46 V 83 M 292 77 L 296 83 L 300 77 M 416 46 V 83 M 412 77 L 416 83 L 420 77" />
    <path d="M 14 104 H 67 M 61 100 L 67 104 L 61 108 M 132 104 H 178 M 172 100 L 178 104 L 172 108 M 218 104 H 263 M 257 100 L 263 104 L 257 108 M 328 104 H 383 M 377 100 L 383 104 L 377 108 M 448 104 H 475 M 469 100 L 475 104 L 469 108" />
  </g>
  <g fill="currentColor" font-size="13" text-anchor="middle">
    <text x="100" y="34">x<tspan font-size="9.5" dy="3">1</tspan></text>
    <text x="198" y="34" font-size="16" fill-opacity="0.6">⋯</text>
    <text x="296" y="34">x<tspan font-size="9.5" dy="3">B</tspan><tspan dy="-3"> (pad 0)</tspan></text>
    <text x="416" y="34">encode<tspan font-size="9.5" dy="3">b</tspan><tspan dy="-3">(L)</tspan></text>
    <text x="100" y="109" font-size="15" font-weight="600">h<tspan font-size="10.5" dy="-5">s</tspan></text>
    <text x="296" y="109" font-size="15" font-weight="600">h<tspan font-size="10.5" dy="-5">s</tspan></text>
    <text x="416" y="109" font-size="15" font-weight="600">h<tspan font-size="10.5" dy="-5">s</tspan></text>
    <text x="198" y="108" font-size="16" fill-opacity="0.6">⋯</text>
    <text x="38" y="95" font-size="12" fill-opacity="0.85">IV</text>
    <text x="38" y="121" font-size="11.5" fill-opacity="0.75">z<tspan font-size="8.5" dy="2.5">0</tspan><tspan dy="-2.5"> = 0</tspan><tspan font-size="8.5" dy="-4.5">a</tspan></text>
    <text x="154" y="95" font-size="12" fill-opacity="0.85">z<tspan font-size="9" dy="2.5">1</tspan></text>
    <text x="239" y="95" font-size="12" fill-opacity="0.85">z<tspan font-size="9" dy="2.5">B-1</tspan></text>
    <text x="355" y="95" font-size="12" fill-opacity="0.85">z<tspan font-size="9" dy="2.5">B</tspan></text>
    <text x="514" y="102" font-size="13" font-weight="600">H<tspan font-size="9.5" dy="-4">s</tspan><tspan dy="4">(x)</tspan></text>
    <text x="514" y="117" font-size="11.5" fill-opacity="0.85">= z<tspan font-size="8.5" dy="2.5">B+1</tspan></text>
  </g>
</svg>
</div>

> 这和 CBC-MAC 的操作很像

可以证明：如果压缩函数是抗碰撞的，那么通过 Merkle-Damgård Transform 构造出的哈希函数 $H^s$ 也是抗碰撞的。我们使用归约证明：假设存在一个攻击者 $A$，能够找到整个哈希函数的碰撞

$$
x\neq x',\qquad H^s(x)=H^s(x')
$$

那么利用这个攻击者 $A$，可以构造攻击者 $D$ 对压缩函数 $h^s$ 碰撞，从而引出抗碰撞性的矛盾：

- 两条消息长度不同

$|x|\neq |x'|$，则 $L\neq L'$，这两个消息的计算结果为

$$
\begin{aligned}
H^s(x)&=h^s(z_B\Vert L)\\
H^s(x')&=h^s(z'_{B'}\Vert L')
\end{aligned}
$$

既然攻击者 $A$ 找到的碰撞使得 $h^s(z_B\Vert L)=h^s(z'_{B'}\Vert L')$，而 $z_B\Vert L\neq z'_{B'}\Vert L'$ 显然成立，那么就存在攻击者 $D$ 使用 $(z_B\Vert L,\ z'_{B'}\Vert L')$ 对 $h^s$ 实现了碰撞。这与抗碰撞性矛盾

- 两条消息长度相同

此时我们不敢保证 $z_B\Vert L\neq z'_{B'}\Vert L'$ 成立了。如果它成立（须有 $z_B\neq z'_B$），就也可以用 $(z_B\Vert L,\ z'_{B'}\Vert L')$ 对 $h^s$ 实现碰撞攻击

如果 $z_B = z'_B$，那我们就得从后向前检查第 $i$ 轮的输入了。假设我们已经检查到了第 $i$ 轮，并且知道 $z_i=z'_i$，那么

$$
h^s(z_{i-1}\Vert x_i)
=
h^s(z'_{i-1}\Vert x'_i)
$$

如果 $z_{i-1}\Vert x_i\neq z'_{i-1}\Vert x'_i$，则存在攻击者 $D$ 使用 $(z_{i-1}\Vert x_i,\ z_{i-1}'\Vert x_i')$ 对 $h^s$ 实现了碰撞。否则就继续向前找第 $i-1$ 轮

> 容易证明一定存在某一轮 $i^*$ 发生碰撞，否则推到第一轮时一定会出现 $x=x'$（基于两条消息长度相同的预设），这与 $x\neq x'$ 矛盾

因此，无论两条消息的长度是否相同，只要攻击者 $A$ 成功找到 $H^s$ 的碰撞，攻击者 $D$ 就能够找到 $h^s$ 的碰撞。而计算和比较全部中间状态只需要多项式时间，因此 $D$ 也是 PPT 攻击者，有

$$
\Pr[\operatorname{Hash\text{-}coll}_{D,h}(n)=1]
\geq
\Pr[\operatorname{Hash\text{-}coll}_{A,H}(n)=1]
$$

因此，Merkle-Damgård Transform 保持抗碰撞性

> 回顾一下，Merkle-Damgård Transform 将长度编码放在后面，为抗碰撞性证明提供不同长度时的直接归约。它会受到长度扩展攻击（后面会提到攻击方式），因此没有 CBC-MAC 那样的不可伪造性

## Hash-and-MAC

回顾 Ch7，我们用 PRF 构造定长 MAC $\operatorname{Mac}_k(m)=F_k(m)$

对于变长信息，我们首先考虑的是 CBC-MAC。事实上我们也可以利用哈希函数，先把任意长度的消息压缩成固定长度的摘要，再对这个摘要计算 MAC。我们称之为 Hash-and-MAC

形式化的，假设我们拥有：

- 一个支持 $l(n)$-bit 消息的安全 MAC
- 一个输出长度为 $l(n)$ 的抗碰撞哈希函数 $H^s$

构造新的 MAC 方案：

$$
\Pi'=(\operatorname{Gen}',
\operatorname{Mac}',\operatorname{Vrfy}')
$$

其中

$$
\begin{aligned}
\operatorname{Gen}'(1^n)&:\quad
k'\gets(k,s)\\
\operatorname{Mac}'_{(k,s)}(m)&:=
\operatorname{Mac}_k(H^s(m))\\
\operatorname{Vrfy}'_{(k,s)}(m,t)&:=
\operatorname{Vrfy}_k(H^s(m),t)
\end{aligned}
$$

其中 $k$ 是秘密 MAC 密钥，$s$ 通过哈希函数的密钥生成算法生成并且可以公开

可以证明：如果底层 MAC 是安全的，且哈希函数具有抗碰撞性，那么 Hash-and-MAC 是一个支持任意长度消息的安全 MAC

> 设 $Q$ 为攻击者查询过的消息集合。假设攻击者成功伪造了 $(m^*,t^*)$，其中 $m^*\notin Q$，且
>
> $$
> \operatorname{Vrfy}_k(H^s(m^*),t^*)=1
> $$
>
> 分两种情况：
>
> - 若哈希摘要是旧的，存在 $m\in Q$，使 $H^s(m^*)=H^s(m)$，则由于 $m^*\neq m$，攻击者找到了哈希碰撞，违反哈希函数的抗碰撞性
> - 否则哈希摘要是新的，$H^s(m^*)$ 是底层 MAC 从未认证过的输入，因此 $(H^s(m^*),t^*)$ 构成一次 MAC 伪造，违反底层 MAC 的安全性（EUF-CMA）
>
> 两种事件的发生概率均可忽略，因此 Hash-and-MAC 的伪造成功概率也可忽略

### Try to build MAC from Hash

刚才的 Hash-and-MAC 仍然需要一个独立的 MAC 算法，是否可以不借助 MAC 原语（即不借助独立的底层 MAC）只使用一个哈希函数和一个秘密密钥构造 Safe MAC？

我们有两个 Trivial 的构造：

- Trial 1：$\operatorname{MAC}_k(m) = H(k \Vert m)$

采用了 Merkle-Damgård 结构，会受到长度扩展攻击：假设攻击者知道消息 $m$、它的标签 $t = H(k \Vert m)$ 以及密钥长度 $\vert{}k\vert{}$（但不知道 $k$ 的内容）：

1. 正常计算 $t = H(k \Vert m)$ 时，MD 会先把输入填充为 $M_{\text{pad}} = k \Vert m \Vert \operatorname{pad}(\vert{}k \Vert m\vert{})$，然后从 $\text{IV}$ 一路压缩得到状态 $t$
2. 攻击者任选一段想要追加的后缀 $m'$，直接把已知的 $t$ 当作新的初始状态，继续在本地运行公开的压缩函数 $h^s$，依次压入 $m'$ 和更新后的总长度块 $\operatorname{encode}_b(\vert{}M_{\text{pad}}\vert{} + \vert{}m'\vert{})$，得到新输出 $t^*$。
3. 此时 $t^*$ 恰好等于 $H\big(k \Vert m \Vert \operatorname{pad}(\vert{}k \Vert m\vert{}) \Vert m'\big)$，我们为 $m^*=m\Vert\operatorname{pad}(|k\Vert m|)\Vert m'$ 找到了合法标签

简单来说，哈希摘要暴露了内部链式状态，导致可以接着往后算，追加任意的后缀

- Trial 2：$\operatorname{MAC}_k(m) = H(m \Vert k)$

现在我们把将密钥放在末尾，可以避免上述直接的长度扩展攻击，但可能受到 Collision Attack：假设攻击者找到了两条不同的等长消息 $m_1,m_2$，满足 $H(m_1)=H(m_2)=z$。令 $M_1,M_2$ 分别为这两条消息完成填充后的结果，则根据 MD 的链式计算性质：

$$
\begin{aligned}
H(M_1\Vert k)&=H(M_2\Vert k)
\end{aligned}
$$

因为在处理密钥 $k$ 之前，两条消息的内部状态已经相同，后续的计算结果自然也相同。因此，攻击者只需要向 Oracle 查询 $M_1$ 的标签 $t$，即可利用 $(M_2,t)$ 完成伪造

## HMAC

HMAC（Hash-based Message Authentication Code）是一种直接利用哈希函数构造 MAC 的方式，公式为

$$
\operatorname{HMAC}_k(m) = H\Big((k \oplus \text{opad}) \Vert H\big((k \oplus \text{ipad}) \Vert m\big)\Big)
$$

其中 $\text{ipad}$（inner pad）和 $\text{opad}$（outer pad）是两个预先规定好的不同固定常量

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 310" width="340" height="310" font-family="system-ui, -apple-system, sans-serif">
  <rect x="64" y="8" width="104" height="30" rx="6" fill="#d9a441" fill-opacity="0.12" stroke="#d9a441" stroke-opacity="0.85" stroke-width="1.5" />
  <g fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5">
    <rect x="124" y="58" width="92" height="30" rx="6" />
    <rect x="16" y="166" width="92" height="30" rx="6" />
  </g>
  <g fill="#5c7cfa" fill-opacity="0.12" stroke="#5c7cfa" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="232" y="58" width="92" height="30" rx="6" />
    <rect x="124" y="108" width="200" height="38" rx="6" />
    <rect x="178" y="166" width="92" height="30" rx="6" />
  </g>
  <g fill="#4caf50" fill-opacity="0.12" stroke="#4caf50" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="16" y="216" width="254" height="38" rx="6" />
    <rect x="91" y="272" width="104" height="30" rx="6" />
  </g>
  <path d="M 116 38 V 48 M 62 165 V 48 H 170 V 57 M 58.5 160 L 62 165 L 65.5 160 M 166.5 52 L 170 57 L 173.5 52 M 170 88 V 107 M 166.5 102 L 170 107 L 173.5 102 M 278 88 V 107 M 274.5 102 L 278 107 L 281.5 102 M 224 146 V 165 M 220.5 160 L 224 165 L 227.5 160 M 62 196 V 215 M 58.5 210 L 62 215 L 65.5 210 M 224 196 V 215 M 220.5 210 L 224 215 L 227.5 210 M 143 254 V 271 M 139.5 266 L 143 271 L 146.5 266" fill="none" stroke="currentColor" stroke-opacity="0.65" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
  <g fill="currentColor" font-size="13" text-anchor="middle">
    <text x="116" y="28">秘密密钥 k</text>
    <text x="170" y="78">k ⊕ ipad</text>
    <text x="224" y="78" font-weight="600" fill-opacity="0.75">‖</text>
    <text x="278" y="78">消息 m</text>
    <text x="224" y="124" font-size="12.5" font-weight="600">Inner Hash</text>
    <text x="224" y="139" font-size="11" fill-opacity="0.82">H((k ⊕ ipad) ‖ m)</text>
    <text x="62" y="186">k ⊕ opad</text>
    <text x="143" y="186" font-weight="600" fill-opacity="0.75">‖</text>
    <text x="224" y="186">内部摘要 u</text>
    <text x="143" y="232" font-size="12.5" font-weight="600">Outer Hash</text>
    <text x="143" y="247" font-size="11" fill-opacity="0.82">H((k ⊕ opad) ‖ u)</text>
    <text x="143" y="292">最终 Tag t</text>
  </g>
</svg>
</div>

它能够阻挡 Length Extension Attack，因为相比 $t=H(k\Vert m)$ 向攻击者暴露了链式状态，$u=H((k\oplus ipad)\Vert m)$ 这个涉及 $m$ 的中间状态没有暴露，并且 $H\big((k \oplus \text{ipad}) \Vert m\big)$ 这个追加难以伪造

## Applications of Hash Functions

除了构造 MAC 之外，密码学哈希函数还有许多重要应用，包括

- Fingerprinting：利用哈希值标识数据
- Deduplication：利用哈希值识别重复数据
- Password Hashing：密码哈希存储
- Key Derivation：密钥派生
- Commitment Scheme：承诺方案
- Merkle Tree：高效验证数据完整性

### Merkle Tree

Merkle Tree（默克尔树）是一种利用哈希函数构造的树形数据结构，用于高效验证数据完整性。

假设我们将一个大文件划分为 $N$ 个数据分组，首先计算每个分组的哈希值 $h_i=H(m_i)$，作为树的叶子节点。然后不断将相邻两个节点的哈希值拼接，再计算哈希值作为父节点，最终得到 Root Hash

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 464 250" width="464" height="250" font-family="system-ui, -apple-system, sans-serif">
  <rect x="180" y="10" width="104" height="30" rx="6" fill="#4caf50" fill-opacity="0.14" stroke="#4caf50" stroke-width="1.5" />
  <g fill="#5c7cfa" fill-opacity="0.12" stroke="#5c7cfa" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="70" y="64" width="100" height="30" rx="6" />
    <rect x="294" y="64" width="100" height="30" rx="6" />
    <rect x="28" y="122" width="72" height="30" rx="6" />
    <rect x="140" y="122" width="72" height="30" rx="6" />
    <rect x="252" y="122" width="72" height="30" rx="6" />
    <rect x="364" y="122" width="72" height="30" rx="6" />
    <rect x="14" y="184" width="44" height="28" rx="6" />
    <rect x="70" y="184" width="44" height="28" rx="6" />
    <rect x="126" y="184" width="44" height="28" rx="6" />
    <rect x="182" y="184" width="44" height="28" rx="6" />
    <rect x="238" y="184" width="44" height="28" rx="6" />
    <rect x="294" y="184" width="44" height="28" rx="6" />
    <rect x="350" y="184" width="44" height="28" rx="6" />
    <rect x="406" y="184" width="44" height="28" rx="6" />
  </g>
  <g fill="none" stroke="currentColor" stroke-opacity="0.65" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
    <path d="M 232 40 L 120 64 M 232 40 L 344 64" />
    <path d="M 120 94 L 64 122 M 120 94 L 176 122 M 344 94 L 288 122 M 344 94 L 400 122" />
    <path d="M 64 152 L 36 184 M 64 152 L 92 184 M 176 152 L 148 184 M 176 152 L 204 184 M 288 152 L 260 184 M 288 152 L 316 184 M 400 152 L 372 184 M 400 152 L 428 184" />
    <path d="M 36 212 V 224 M 92 212 V 224 M 148 212 V 224 M 204 212 V 224 M 260 212 V 224 M 316 212 V 224 M 372 212 V 224 M 428 212 V 224" />
  </g>
  <g fill="currentColor" font-size="13" text-anchor="middle">
    <text x="232" y="30" font-size="14" font-weight="600">Root</text>
    <text x="120" y="83" font-size="13.5">h<tspan font-size="9.5" dy="3">1234</tspan></text>
    <text x="344" y="83" font-size="13.5">h<tspan font-size="9.5" dy="3">5678</tspan></text>
    <text x="64" y="141" font-size="13.5">h<tspan font-size="9.5" dy="3">12</tspan></text>
    <text x="176" y="141" font-size="13.5">h<tspan font-size="9.5" dy="3">34</tspan></text>
    <text x="288" y="141" font-size="13.5">h<tspan font-size="9.5" dy="3">56</tspan></text>
    <text x="400" y="141" font-size="13.5">h<tspan font-size="9.5" dy="3">78</tspan></text>
    <text x="36" y="202">h<tspan font-size="9.5" dy="2.5">1</tspan></text>
    <text x="92" y="202">h<tspan font-size="9.5" dy="2.5">2</tspan></text>
    <text x="148" y="202">h<tspan font-size="9.5" dy="2.5">3</tspan></text>
    <text x="204" y="202">h<tspan font-size="9.5" dy="2.5">4</tspan></text>
    <text x="260" y="202">h<tspan font-size="9.5" dy="2.5">5</tspan></text>
    <text x="316" y="202">h<tspan font-size="9.5" dy="2.5">6</tspan></text>
    <text x="372" y="202">h<tspan font-size="9.5" dy="2.5">7</tspan></text>
    <text x="428" y="202">h<tspan font-size="9.5" dy="2.5">8</tspan></text>
    <text x="36" y="239">m<tspan font-size="9.5" dy="2.5">1</tspan></text>
    <text x="92" y="239">m<tspan font-size="9.5" dy="2.5">2</tspan></text>
    <text x="148" y="239">m<tspan font-size="9.5" dy="2.5">3</tspan></text>
    <text x="204" y="239">m<tspan font-size="9.5" dy="2.5">4</tspan></text>
    <text x="260" y="239">m<tspan font-size="9.5" dy="2.5">5</tspan></text>
    <text x="316" y="239">m<tspan font-size="9.5" dy="2.5">6</tspan></text>
    <text x="372" y="239">m<tspan font-size="9.5" dy="2.5">7</tspan></text>
    <text x="428" y="239">m<tspan font-size="9.5" dy="2.5">8</tspan></text>
  </g>
</svg>
</div>

对于非叶节点，$h_{\mathrm{parent}}=H(h_{\mathrm{left}}\Vert h_{\mathrm{right}})$。如果需要验证某一个数据分组，不需要获取其他全部数据，只需要获取从该叶子节点到根节点路径上所有<u>兄弟节点</u>的哈希值，直到 Root。这些哈希值构成 Merkle Proof

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 464 274" width="464" height="274" font-family="system-ui, -apple-system, sans-serif">
  <g fill="currentColor" fill-opacity="0.05" stroke="currentColor" stroke-opacity="0.35" stroke-width="1.2">
    <rect x="252" y="122" width="72" height="30" rx="6" />
    <rect x="364" y="122" width="72" height="30" rx="6" />
    <rect x="14" y="184" width="44" height="28" rx="6" />
    <rect x="70" y="184" width="44" height="28" rx="6" />
    <rect x="238" y="184" width="44" height="28" rx="6" />
    <rect x="294" y="184" width="44" height="28" rx="6" />
    <rect x="350" y="184" width="44" height="28" rx="6" />
    <rect x="406" y="184" width="44" height="28" rx="6" />
  </g>
  <g fill="#4caf50" fill-opacity="0.14" stroke="#4caf50" stroke-width="1.5">
    <rect x="180" y="10" width="104" height="30" rx="6" />
    <rect x="70" y="64" width="100" height="30" rx="6" />
    <rect x="140" y="122" width="72" height="30" rx="6" />
    <rect x="126" y="184" width="44" height="28" rx="6" />
  </g>
  <g fill="#d9a441" fill-opacity="0.14" stroke="#d9a441" stroke-opacity="0.9" stroke-width="1.5">
    <rect x="294" y="64" width="100" height="30" rx="6" />
    <rect x="28" y="122" width="72" height="30" rx="6" />
    <rect x="182" y="184" width="44" height="28" rx="6" />
  </g>
  <g fill="none" stroke-linecap="round" stroke-linejoin="round">
    <path d="M 344 94 L 288 122 M 344 94 L 400 122 M 64 152 L 36 184 M 64 152 L 92 184 M 288 152 L 260 184 M 288 152 L 316 184 M 400 152 L 372 184 M 400 152 L 428 184" stroke="currentColor" stroke-opacity="0.22" stroke-width="1.2" />
    <path d="M 232 40 L 344 64 M 120 94 L 64 122 M 176 152 L 204 184" stroke="#d9a441" stroke-opacity="0.9" stroke-width="1.6" />
    <path d="M 232 40 L 120 64 M 120 94 L 176 122 M 176 152 L 148 184" stroke="#4caf50" stroke-width="2" />
  </g>
  <g fill="currentColor" font-size="13" text-anchor="middle">
    <text x="232" y="30" font-size="14" font-weight="600">Root</text>
    <text x="120" y="83" font-size="13.5">h<tspan font-size="9.5" dy="3">1234</tspan></text>
    <text x="344" y="83" font-size="13.5">h<tspan font-size="9.5" dy="3">5678</tspan></text>
    <text x="64" y="141" font-size="13.5">h<tspan font-size="9.5" dy="3">12</tspan></text>
    <text x="176" y="141" font-size="13.5">h<tspan font-size="9.5" dy="3">34</tspan></text>
    <text x="148" y="202">h<tspan font-size="9.5" dy="2.5">3</tspan></text>
    <text x="204" y="202">h<tspan font-size="9.5" dy="2.5">4</tspan></text>
    <text x="148" y="235" fill="#4caf50" font-weight="600">m<tspan font-size="9.5" dy="2.5">3</tspan></text>
  </g>
  <g fill="currentColor" fill-opacity="0.65" font-size="13" text-anchor="middle">
    <text x="288" y="141" font-size="13.5">h<tspan font-size="9.5" dy="3">56</tspan></text>
    <text x="400" y="141" font-size="13.5">h<tspan font-size="9.5" dy="3">78</tspan></text>
    <text x="36" y="202">h<tspan font-size="9.5" dy="2.5">1</tspan></text>
    <text x="92" y="202">h<tspan font-size="9.5" dy="2.5">2</tspan></text>
    <text x="260" y="202">h<tspan font-size="9.5" dy="2.5">5</tspan></text>
    <text x="316" y="202">h<tspan font-size="9.5" dy="2.5">6</tspan></text>
    <text x="372" y="202">h<tspan font-size="9.5" dy="2.5">7</tspan></text>
    <text x="428" y="202">h<tspan font-size="9.5" dy="2.5">8</tspan></text>
  </g>
  <g fill="currentColor" fill-opacity="0.45" font-size="13" text-anchor="middle">
    <text x="36" y="235">m<tspan font-size="9.5" dy="2.5">1</tspan></text>
    <text x="92" y="235">m<tspan font-size="9.5" dy="2.5">2</tspan></text>
    <text x="204" y="235">m<tspan font-size="9.5" dy="2.5">4</tspan></text>
    <text x="260" y="235">m<tspan font-size="9.5" dy="2.5">5</tspan></text>
    <text x="316" y="235">m<tspan font-size="9.5" dy="2.5">6</tspan></text>
    <text x="372" y="235">m<tspan font-size="9.5" dy="2.5">7</tspan></text>
    <text x="428" y="235">m<tspan font-size="9.5" dy="2.5">8</tspan></text>
  </g>
  <g font-size="12" fill="currentColor" fill-opacity="0.85">
    <circle cx="152" cy="257" r="4.5" fill="#4caf50" fill-opacity="1" />
    <text x="162" y="261">自行计算</text>
    <circle cx="234" cy="257" r="4.5" fill="#d9a441" fill-opacity="1" />
    <text x="244" y="261">Merkle Proof</text>
  </g>
</svg>
</div>


其安全性基于哈希函数的 Collision Resistance：对于固定的树结构和数据位置，如果攻击者修改数据，却仍然能够通过根哈希的验证，就必然能够找到某个节点的哈希碰撞

因此，对于具有 $N$ 个叶子节点的平衡二叉 Merkle Tree，只需要 $O(\log N)$ 大小的 Merkle Proof，以及 $O(\log N)$ 次哈希计算，即可验证一个数据分组

> Root Hash 的正确值必须是可信的，否则可以和数据一起伪造

## Birthday Attack

考虑一个攻击者想要暴力碰撞哈希函数，假设哈希函数为

$$
H:\{0,1\}^*\rightarrow\{0,1\}^l
$$

输出空间大小为 $N=2^l$，根据鸽巢原理，只需要计算 $2^l+1$ 个不同输入的哈希值，就 100% 可以找到碰撞

---

$\Theta(2^l)$ 还是太吃操作了，但是如果我们只需要部分概率找到碰撞，根据生日悖论，计算次数可以大幅减少

> 根据生日悖论，如果我们寻找的不是与某个指定的人生日相同的人，而是任意两个生日相同的人，那么在形成 $\binom q2=\frac{q(q-1)}2$ 对的情况下，存在碰撞的概率会很大

假设 $H$ 是一个理想随机函数，输出空间为 $N=2^l$

攻击者计算 $q$ 个互不相同的输入所对应的哈希值，所有哈希互不相同的概率为

$$
P_{\mathrm{no\ coll}}=
\prod_{i=0}^{q-1}\left(1-\frac{i}{N}\right)
$$

那么碰撞发生的概率可以近似为（当 $q$ 相对于 $N$ 较小时有 $1-x\approx e^{-x}$）

$$
\begin{aligned}
P_{\mathrm{no\ coll}}
&=\prod_{i=0}^{q-1}\left(1-\frac{i}{N}\right)
\approx\prod_{i=0}^{q-1}e^{-i/N}\\
&=e^{-\frac{1}{N}\sum_{i=0}^{q-1}i}=e^{-\frac{q(q-1)}{2N}}
\end{aligned}
$$

假设我们希望以 50% 概率找到碰撞 $1-e^{-\frac{q(q-1)}{2N}}
\approx\frac12$，可以解得 $q=\Theta(2^{l/2})$

因此 Birthday Attack 只需要约 $2^{l/2}$ 次哈希计算就能以显著概率找到碰撞。这也直接决定了：输出长度为 $l$-bit 的哈希函数，其抗碰撞安全强度最高只有 $l/2$ bit（例如要达到 128-bit 的抗碰撞安全强度，至少需要像 SHA-256 这样 256-bit 输出的哈希函数）

> 这是针对 Collision Attack 而言的。生日攻击只能降低寻找任意碰撞的复杂度，因为攻击者可以自由选择两个输入。对于另外两类安全性（Preimage Resistance 与 Second-Preimage Resistance），由于目标摘要或目标消息已固定，通用暴力攻击的复杂度依旧是 $\Theta(2^l)$
