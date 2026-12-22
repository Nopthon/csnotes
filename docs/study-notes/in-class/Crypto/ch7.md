# Lecture 7. Message Authentication

一种密码达到了足够的保密性，但是在实际使用中，它不一定满足防篡改性。比如 OTP，攻击者可以通过攻击向量 $\Delta$，在截取密文后定向翻转数位，从而让解密者无法得到原始的原文，并且解密者并不能意识到密文被篡改

> 攻击者在不知道原始明文和密钥的情况下，可以通过修改密文，使解密得到的明文发生某种可预测的变化。我们称这个加密方案具有可延展性

## MAC

因此我们需要一个 Message Authentication Code，为每条信息附加只有接发双方可以正确生成的防伪标签 Tag。Tag 由消息 $m$ 和密钥 $k$ 通过 MAC 算法生成，并可以通过 $(k,m,t)$ 验证

形式化的，一个 MAC 方案由三个多项式算法组成，其中 $n$ 依旧是安全参数

$$
\Pi=(\operatorname{Gen},\operatorname{Mac},\operatorname{Vrfy})
$$

| 算法 | 输入    | 输出       | 作用         |
| ---- | ------- | ---------- | ------------ |
| Gen  | $1^n$   | $k$        | 生成密钥     |
| Mac  | $k,m$   | $t$        | 生成认证标签 |
| Vrfy | $k,m,t$ | $0$ 或 $1$ | 验证标签     |

Vrfy 必须是确定性的，并且满足 $\operatorname{Vrfy}_k
(m,\operatorname{Mac}_k(m))=1$

### Mac-forge

攻击者 $A$ 尝试在不知道 $k$ 的情况下伪造一条可以通过 MAC 验证的消息，它可以随意选择一条信息，向 Oracle 获取合法的 MAC 标签

如果攻击者最终可以提交这样的一对 $(m^*,t^*)$，满足：

- $\operatorname{Vrfy}_k(m^*,t^*)=1$
- $m^*$ 从未被查询过

那么攻击者攻击成功，记 $\operatorname{Mac\text{-}forge}_{A,\Pi}(n) = 1$

由此我们引入安全 MAC 的正式定义：对于任意 PPT Attacker $A$，都有

$$
\Pr[\operatorname{Mac\text{-}forge}_{A,\Pi}(n)=1]
\leq\operatorname{negl}(n)
$$

这被称为 EUF-CMA（选择消息攻击下的存在性不可伪造性）

此外，还有 Strong-MAC，它和安全 MAC 只有一个区别

- 攻击者提交的 $m^*$ 可以被查询过，只要攻击者提交的 $(m^{\ast}, t^{\ast})$ 没有被查询过即可。换句话说，如果攻击者找到了旧消息的新合法标签，也算攻击成功（这要求存在“一条信息有多个合法标签”）

比较显然地，如果采用下面的方式（规范验证）进行 verify

$$
\operatorname{Vrfy}_k(m,t)=
\begin{cases}
1 & t=\operatorname{Mac}_k(m)\\
0 & \text{otherwise}
\end{cases}
$$

那么每条消息只有一个合法标签，此时安全 MAC 一定也是 Strong MAC

### Replay Attack

注意到当前的 MAC 实现对于相同的 $(m,t)$ 给出相同的校验结果，因此攻击者可以进行 Replay Attack（重放攻击），向接收方重复发送被发送过的信息

解决方法包括：在消息中加入序列号 / 时间戳 / Nonce，标签由接收方记录并进行 Freshness 检查（足够新鲜且没有被重复使用）

## Constructing Secure MACs

回忆一下伪随机函数 PRF

$$
F_k:\{0,1\}^n\rightarrow\{0,1\}^n
$$

它满足

- 对于固定密钥和相同输入，输出始终相同
- 对于不知道密钥的 PPT Attacker，PRF 与真正的随机函数是计算不可区分的

所以有一个非常直接的 MAC 构造

$$
\begin{aligned}
\operatorname{Gen}(1^n)&:\quad k\xleftarrow{\$}\{0,1\}^n\\
\operatorname{Mac}_k(m)&:=F_k(m)\\
\operatorname{Vrfy}_k(m,t)&:=[t=F_k(m)]
\end{aligned}
$$

直接把 PRF 的输出作为消息的 Tag。可以通过规约证明证明它是 EUF-CMA 的

- Step 1: 如果将 $F_k$ 替换为真随机函数 $f$，则对于安全参数 $n$，标签有 $2^n$ 种可能性，且是独立随机均匀产生的

$$
\Pr[\operatorname{Mac\text{-}forge}_{A,\widetilde{\Pi}}(n)=1] = p_{\mathrm{ideal}}
\leq 2^{-n}
$$

后者是一个可忽略函数，满足 EUF-CMA 的定义

- Step 2: 将 $f$ 替换回 $F_k$。根据定义，任何 PPT 攻击者都不能以不可忽略的优势区分 PRF 和真正的随机函数。换言之，给出两个实验，一个使用 $f$，一个使用 $F_k$，攻击者能够区分出这两个实验的额外优势是 $\operatorname{negl}(n)$ 的

$$
|p_{\mathrm{real}}-p_{\mathrm{ideal}}|\leq\operatorname{negl}(n)
$$

因此

$$
\begin{aligned}
p_{\mathrm{real}}
&\leq p_{\mathrm{ideal}}+\operatorname{negl}(n)\\
&\leq 2^{-n}+\operatorname{negl}(n)
\end{aligned}
$$

这个 MAC 算法是安全的

> 如果需要具体的 PRF 区分器 $D$ 的构造思路：
>
> 1. $D$ 得到一个未知类型的函数 Oracle $O$，它可能是 PRF，也可能是真正的随机函数
> 2. $D$ 运行 MAC 攻击者 $A$
> 3. 当 $A$ 查询消息 $m$ 的标签时，$D$ 查询 $O(m)$ 并将结果返回给 $A$
> 4. 当 $A$ 提交伪造结果 $(m^*,t^*)$ 时，$D$ 检查消息是否是新的，以及 $O(m^*)=t^*$ 是否成立
> 5. 若伪造成功，则输出 1，否则输出 0
>
> 区分器 $D$ 的区分优势等于两个 MAC 实验的伪造成功概率之差

### Domain Extension

上述构造中的 $\operatorname{Mac}_k(m)=F_k(m)$，而 PRF 的输入长度是固定的，因此它只能认证固定长度的消息

对于更长的消息和固定的 PRF，我们需要对消息进行处理（比如分块）才能进行计算。下面给出三种**不安全的构造**，以及对应的攻击方式

- Trial 1：对每个消息块分别计算 $t_i=\operatorname{Mac}_k(m_i)$，输出 $t=t_1\Vert t_2\Vert\cdots\Vert t_d$

采用 Block Reordering Attack（块重排攻击）。我们只要按照分块大小对 $m,t$ 进行块重排即可

> 比如：攻击者向 Oracle 提交任意 $m=m_1\Vert m_2$，得到 $t=t_1\Vert t_2$，则 $(m_2\Vert m_1,\;t_2\Vert t_1)$ 就是一个可用于攻击的构造

被攻击的原因很显然：MAC 没有认证每个消息块所在的位置

- Trial 2：在 Trial 1 的基础上，加入位置编码 $t_i=\operatorname{Mac}_k(i\Vert m_i)$，输出 $t=t_1\Vert t_2\Vert\cdots\Vert t_d$

采用 Truncation Attack（截断攻击），即直接把分块的后面部分删去

> 比如：攻击者向 Oracle 提交任意 $m=m_1\Vert m_2$，得到 $t=t_1\Vert t_2$，则 $(m_1,\;t_1)$ 就是一个可用于攻击的构造

被攻击的原因也很显然：MAC 没有认证原始消息的总长度

- Trial 3：在 Trial 2 的基础上，加入消息总长度（总块数 $d$）$t_i=\operatorname{Mac}_k(d\Vert i\Vert m_i)$，输出 $t=t_1\Vert t_2\Vert\cdots\Vert t_d$

采用 Mix-and-Match Attack（混合拼接攻击），获取两组<u>等长</u>有效的 $(m,t)$ 对后，各取一段拼成新的攻击组

> 比如：攻击者向 Oracle 提交任意不同 $m=m_1\Vert m_2,\; m'=m'_1\Vert m'_2$，得到 $t=t_1\Vert t_2,\;t'=t_1'\Vert t_2'$，则 $(m^*=m_1\Vert m'_2,\;t^*=t_1\Vert t'_2)$ 就是一个可用于攻击的构造

被攻击的原因依旧显然：MAC 没有将每个分组与其所属的完整消息绑定

### CBC-MAC

由此我们引入 CBC-MAC

> 回顾：CBC（Cipher Block Chaining）通过将上一分组的密文与当前明文异或，再输入分组密码，使不同分组之间产生关联

Basic CBC-MAC 是最基本的。设消息被划分为 $l$ 个长度为 $n$ 的分组：$m=m_1\Vert m_2\Vert\cdots\Vert m_l$

初始化一个全零变量 $t_0=0^n$，依次计算 $t_i=F_k(t_{i-1}\oplus m_i)$，最后输出 $t=t_l$

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 250" width="460" height="250" font-family="system-ui, -apple-system, sans-serif">
  <g fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5">
    <rect x="55" y="12" width="90" height="32" rx="6" />
    <rect x="205" y="12" width="90" height="32" rx="6" />
    <rect x="355" y="12" width="90" height="32" rx="6" />
    <rect x="55" y="122" width="90" height="36" rx="6" />
    <rect x="205" y="122" width="90" height="36" rx="6" />
    <rect x="355" y="122" width="90" height="36" rx="6" />
    <circle cx="100" cy="84" r="12" />
    <circle cx="250" cy="84" r="12" />
    <circle cx="400" cy="84" r="12" />
  </g>
  <rect x="355" y="204" width="90" height="34" rx="6" fill="#4caf50" fill-opacity="0.14" stroke="#4caf50" stroke-width="1.5" />
  <g fill="none" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
    <path d="M 88 84 H 112 M 100 72 V 96 M 238 84 H 262 M 250 72 V 96 M 388 84 H 412 M 400 72 V 96" />
    <path d="M 100 44 V 72 M 100 96 V 122 M 250 44 V 72 M 250 96 V 122 M 400 44 V 72 M 400 96 V 122 M 400 158 V 204" />
    <path d="M 16 84 H 88" />
    <path d="M 100 158 V 184 H 175 V 84 H 237 M 231 80 L 237 84 L 231 88" />
    <path d="M 250 158 V 184 H 325 V 84 H 387 M 381 80 L 387 84 L 381 88" />
  </g>
  <g fill="currentColor" font-size="13.5" text-anchor="middle">
    <text x="100" y="33">m1</text>
    <text x="250" y="33">m2</text>
    <text x="400" y="33">m3</text>
    <text x="100" y="145" font-size="15" font-weight="600">F<tspan font-size="10.5" dy="3">k</tspan></text>
    <text x="250" y="145" font-size="15" font-weight="600">F<tspan font-size="10.5" dy="3">k</tspan></text>
    <text x="400" y="145" font-size="15" font-weight="600">F<tspan font-size="10.5" dy="3">k</tspan></text>
    <text x="400" y="226">Tag = t<tspan font-size="10" dy="3">3</tspan></text>
    <text x="20" y="75" font-size="13" text-anchor="start">0<tspan font-size="9.5" dy="-5">n</tspan></text>
    <text x="118" y="177" font-size="13">t1</text>
    <text x="268" y="177" font-size="13">t2</text>
    <text x="416" y="185" font-size="13">t3</text>
  </g>
</svg>
</div>
注意到和 CBC 加密相比，CBC-MAC 使用了全零 IV。如果我们真的使用随机的 IV，并且从 $t_1=F_k(IV\oplus m_1)$ 开始计算，那么攻击者可以同时修改 IV 和第一个消息块

$$
\begin{aligned}
IV'&=IV\oplus\Delta\\
m'_1&=m_1\oplus\Delta
\end{aligned}
$$

那么 $IV'\oplus m'_1=IV\oplus\Delta\oplus m_1\oplus\Delta=IV\oplus m_1$，导致 PRF 的输入不变化，这导致 MAC 算法可被攻击

同时，CBC-MAC 与 CBC 加密的另一个关键区别在于：CBC-MAC 只能输出最后一个分组 $t_l$

> 以两个分组全部输出为例：攻击者只需查询任意消息 $m_1\Vert m_2$ 获得 $(t_1,t_2)$，然后构造新消息 $m^* = m_1 \Vert (t_1 \oplus m_1)$，其第 2 轮输入恰好为 $t_1 \oplus (t_1 \oplus m_1) = m_1$，输出仍是 $t_1$，从而仅用 1 次查询即可伪造出合法标签对 $(m^*, (t_1, t_1))$

可以证明：如果 $F$ 是一个安全的 PRF，那么 Basic CBC-MAC 对于具有相同固定分组数的消息是安全的

#### Improvement

分组数必须是相同的，否则假设允许不同的消息长度为不同的分组，先查询只有一个分组的信息得到 $(m,t)$，然后构造包含两个分组的新信息 $m^*=m\Vert(m\oplus t)$，即可用 $(m^\ast,t)$ 进行攻击

有什么允许变长消息长度的改进方法？假设消息长度是分组长度 $n$ 的整数倍，给出两种：

- 在消息**开头**额外添加消息长度的消息块

即把 $m'=|m|\Vert m$ 作为实际的输入交给 CBC-MAC 算法。注意到 CBC-MAC 算法是从前往后链式得到的，而将消息长度放在开头，能够使编码后的消息集合具有 Prefix-free 性质，即任意一条合法编码后的消息都不是另一条合法编码后的消息的真前缀。因此，攻击者无法直接将一条合法编码消息作为另一条合法编码消息的前缀，实施 Basic CBC-MAC 的延长攻击

> $|m|$ 不能放在末尾，否则将一条已经完成认证的编码消息作为另一条消息的前缀时，其前缀计算结果（CBC 链的前面部分）是完全相同的。此时攻击者就可以设计攻击了：
>
> 任选两个不同的单分组消息 $a,b$，向 Oracle 查询对应的标签 $u,v$，其中把长度 $L_1$ 编码进了消息尾端。任选一个长度为 $n$ 的分组 $x$，构造
>
> $$
> M=a\Vert L_1\Vert(u\oplus x),\quad
> M'=b\Vert L_1\Vert(v\oplus x)
> $$
>
> 可以算出，它们在处理第三个分组时的计算结果分别为
>
> $$
> \begin{aligned}
> F_k(u\oplus(u\oplus x))&=F_k(x)\\
> F_k(v\oplus(v\oplus x))&=F_k(x)
> \end{aligned}
> $$
>
> 由于两条消息的长度相同，在末尾加入相同的长度编码 $L_3$ 后，它们的最终标签均为 $F_k(F_k(x)\oplus L_3)$
>
> 因此只需要向 Oracle 查询 $M$ 得到标签 $t$，即可用 $(M',t)$ 进行伪造。这一构造的基础基于 CBC 链式计算的前缀性质，以及异或运算的消去性质

- 用额外的**独立密钥**对 CBC-MAC 的结果进行一次 PRF 运算，只输出 PRF 处理后的结果

即独立均匀选取 $k_1, k_2 \in \{0,1\}^n$，先计算 $t = \operatorname{CBC\text{-}MAC}_{k_1}(m)$，再输出 $\hat t = F_{k_2}(t)$（注意 $k_1$ 与 $k_2$ 必须相互独立，不能复用同一密钥，否则如 $F_k(F_k(m)) = \operatorname{CBC\text{-}MAC}_k(m\Vert 0^n)$ 仍可被攻击）

之前攻击 Basic CBC-MAC 的关键在于攻击者能够获得内部状态 $t$，进而利用异或抵消这个状态。在使用独立密钥 $k_2$ 对 $t$ 进行随机化后，攻击者就不能用原方法进行攻击

可以证明这种构造具有变长消息认证的安全性

## CCA Security

话说我们刚刚提到的 MAC 似乎没有涉及加密，此处我们将加密和 MAC 融合。

让我们从攻击模型开始设计。我们之前提到过两种攻击模型

- EAV（Eavesdropping Attack）：攻击者可以窃听挑战密文
- CPA（Chosen-Plaintext Attack）：攻击者还可以任意选择明文，向加密用 Oracle 获得对应的密文

现在我们引入更困难的攻击模型

- CCA（Chosen-Ciphertext Attack）：攻击者不仅可以访问加密 Oracle，还可以访问解密 Oracle，只要不向解密 Oracle 查询挑战密文本身就是允许的

显然 $\text{CCA Security}\Rightarrow\text{CPA Security}\Rightarrow\text{EAV Security}$

> 以 $\operatorname{Enc}_k(m)=(r,F_k(r)\oplus m),\;\operatorname{Dec}_k(r,s)=F_k(r)\oplus s$ 的 CPA 安全加密方案为例，攻击者可以构造任意非零的异或向量 $\Delta$ 施加于 $c$，通过解密 Oracle 得到解密结果后再异或一次 $\Delta$，即可恢复原文
>
> 它和 MAC 一样都需要预防篡改

形式化地，对于 $\operatorname{PrivK}^{\mathrm{cca}}_{A,\Pi}(n)$ 实验：

1. 挑战者生成密钥 $k$
2. 攻击者可以访问 $\operatorname{Enc}_k(\cdot)$ 和 $\operatorname{Dec}_k(\cdot)$
3. 攻击者提交两条等长消息 $m_0,m_1$
4. 挑战者随机选择 $b\in\{0,1\}$，返回挑战密文 $c^*=\operatorname{Enc}_k(m_b)$
5. 攻击者继续访问两个 Oracle，但不能请求解密 $c^*$
6. 攻击者输出猜测 $b'$。如果 $b'=b$，攻击成功

若对于任意 PPT 攻击者 $A$，存在可忽略函数 $\operatorname{negl}$，使得

$$
\Pr[\operatorname{PrivK}^{\mathrm{cca}}_{A,\Pi}(n)=1]
\leq \frac12+\operatorname{negl}(n)
$$

那么它满足 CCA 安全。CCA 安全蕴含不可延展性（定义可参考笔记开头）

## Unforgeability

CCA 安全性解决的是一种更强攻击模型下的机密性问题，不过似乎缺少了保护性相关的内容。因此我们再引入一个安全实验：Enc-Forge 实验

1. 挑战者运行 $\operatorname{Gen}(1^n)$，生成秘密密钥 $k$
2. 攻击者获得加密 Oracle $\operatorname{Enc}_k(\cdot)$ 的访问权限，可以查询任意明文
3. 记所有查询过的明文组成的集合为 $Q$
4. 攻击者最终提交一个密文 $c^*$
5. 挑战者计算 $m^*=\operatorname{Dec}_k(c^*)$

如果 $\begin{cases}m^*\neq\bot\\m^*\notin Q\end{cases}$，则攻击成功（$\bot$ 表示解密失败或拒绝接受密文）

对于任意 PPT 攻击者 $A$，如果存在可忽略函数，使得：

$$
\Pr[\operatorname{Enc\text{-}Forge}_{A,\Pi}(n)=1]
\leq\operatorname{negl}(n)
$$

那么称该加密方案具有 Unforgeability（不可伪造性）

> Mac-forge 的攻击者目标是伪造新消息的合法标签
>
> Enc-forge 的攻击者目标是构造能解密出新消息的合法密文

## Authenticated Encryption

CCA Security 关注机密性，Unforgeability 关注完整性

如果一个私钥方案同时满足这两个性质，那么我们称这个方案是一个 Authenticated Encryption Scheme

如何构建实际的算法？假设我们有两个算法：

- 一个 CPA-secure Encryption，记为 $\Pi_E$
- 一个 Strongly Secure MAC，记为 $\Pi_M$

我们尝试用这两个算法组合得到 AE 的算法。如何组合？我们有三种尝试

- Trial 1：我们同时对明文 $m$ 进行不同密钥的加密和认证，给出 $(c,t)$。接收方先解密 $c$ 得到 $m$，然后验证 $\operatorname{Vrfy}_{k_M}(m,t)$

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 232" width="660" height="232" font-family="system-ui, -apple-system, sans-serif">
  <line x1="330" y1="12" x2="330" y2="220" stroke="currentColor" stroke-opacity="0.2" stroke-width="1" stroke-dasharray="4 4" />
  <g fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5">
    <rect x="115" y="46" width="90" height="32" rx="6" />
    <rect x="445" y="190" width="110" height="32" rx="6" />
  </g>
  <g fill="#5c7cfa" fill-opacity="0.12" stroke="#5c7cfa" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="25" y="104" width="110" height="40" rx="6" />
    <rect x="45" y="166" width="114" height="34" rx="6" />
    <rect x="385" y="28" width="114" height="32" rx="6" />
    <rect x="387" y="76" width="110" height="38" rx="6" />
  </g>
  <g fill="#4caf50" fill-opacity="0.12" stroke="#4caf50" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="185" y="104" width="110" height="40" rx="6" />
    <rect x="161" y="166" width="114" height="34" rx="6" />
    <rect x="501" y="28" width="114" height="32" rx="6" />
    <rect x="385" y="134" width="230" height="38" rx="6" />
  </g>
  <path d="M 160 78 V 90 M 80 104 V 90 H 240 V 104 M 80 144 V 166 M 240 144 V 166 M 442 60 V 76 M 442 114 V 134 M 558 60 V 134 M 500 172 V 190" fill="none" stroke="currentColor" stroke-opacity="0.65" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
  <g fill="currentColor" font-size="14" text-anchor="middle">
    <text x="160" y="18" font-size="12" fill-opacity="0.55">加密</text>
    <text x="500" y="18" font-size="12" fill-opacity="0.55">解密</text>
    <text x="160" y="67">明文 m</text>
    <text x="80" y="121" font-size="13" font-weight="600">Encrypt</text>
    <text x="80" y="136" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">E</tspan></text>
    <text x="240" y="121" font-size="13" font-weight="600">MAC</text>
    <text x="240" y="136" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">M</tspan></text>
    <text x="102" y="188">密文 c</text>
    <text x="218" y="188">标签 t</text>
    <text x="442" y="49">密文 c</text>
    <text x="558" y="49">标签 t</text>
    <text x="442" y="92" font-size="13" font-weight="600">Decrypt</text>
    <text x="442" y="107" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">E</tspan></text>
    <text x="432" y="128" font-size="12" fill-opacity="0.8">m</text>
    <text x="568" y="128" font-size="12" fill-opacity="0.8">t</text>
    <text x="500" y="150" font-size="13" font-weight="600">Verify</text>
    <text x="500" y="165" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">M</tspan></text>
    <text x="500" y="211">明文 m / ⊥</text>
  </g>
</svg>
</div>

显然它是不保证安全的，因为 MAC 完全不管机密性，直接对明文 $m$ 算 MAC 并明文发送 $t$，会通过 $t$ 泄露 $m$ 的信息

> 我们证明它不满足 CPA-Secure：攻击者 $\mathcal A$ 选择两个不同的等长明文 $m_0,m_1$，使用 Encryption Oracle 对 $m_0$ 进行加密得到 $(c_0,t_0)$，此时的 $t_0=\operatorname{Mac}_{k_M}(m_0)$
>
> 提交挑战消息 $(m_0,m_1)$，Challenger 随机选择 $b\in\{0,1\}$，返回 $(c^*,t^*)\gets\operatorname{Enc}'_k(m_b)$
>
> 攻击者根据 $b'= \begin{cases}0 & t^*=t_0\\1 & t^*\ne t_0\end{cases}$，由于常见 MAC 是确定性的（$b=0$ 时 $t^* = t_0$ 一定成立），所以猜测成功的概率是不小于 $1-\operatorname{negl}(n)$ 的
>
> 因此它更不可能是 CCA-secure 的

- Trial 2：我们先对明文认证，再把明文和认证标签一起加密，给出 $c$。接收方先解密 $c$ 得到 $m\Vert t$，然后验证 $\operatorname{Vrfy}_{k_M}(m,t)$

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 238" width="660" height="238" font-family="system-ui, -apple-system, sans-serif">
  <line x1="330" y1="12" x2="330" y2="226" stroke="currentColor" stroke-opacity="0.2" stroke-width="1" stroke-dasharray="4 4" />
  <g fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5">
    <rect x="115" y="28" width="90" height="32" rx="6" />
    <rect x="445" y="198" width="110" height="32" rx="6" />
  </g>
  <g fill="#4caf50" fill-opacity="0.12" stroke="#4caf50" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="175" y="80" width="110" height="38" rx="6" />
    <rect x="385" y="142" width="230" height="38" rx="6" />
  </g>
  <g fill="#5c7cfa" fill-opacity="0.12" stroke="#5c7cfa" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="45" y="142" width="230" height="38" rx="6" />
    <rect x="105" y="198" width="110" height="32" rx="6" />
    <rect x="445" y="28" width="110" height="32" rx="6" />
    <rect x="385" y="80" width="230" height="38" rx="6" />
  </g>
  <path d="M 160 60 V 70 M 90 142 V 70 H 230 V 80 M 230 118 V 142 M 160 180 V 198 M 500 60 V 80 M 430 118 V 142 M 570 118 V 142 M 500 180 V 198" fill="none" stroke="currentColor" stroke-opacity="0.65" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
  <g fill="currentColor" font-size="14" text-anchor="middle">
    <text x="160" y="18" font-size="12" fill-opacity="0.55">加密</text>
    <text x="500" y="18" font-size="12" fill-opacity="0.55">解密</text>
    <text x="160" y="49">明文 m</text>
    <text x="230" y="96" font-size="13" font-weight="600">MAC</text>
    <text x="230" y="111" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">M</tspan></text>
    <text x="80" y="134" font-size="12" fill-opacity="0.8">m</text>
    <text x="240" y="134" font-size="12" fill-opacity="0.8">t</text>
    <text x="160" y="158" font-size="13" font-weight="600">Encrypt</text>
    <text x="160" y="173" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">E</tspan></text>
    <text x="160" y="219">密文 c</text>
    <text x="500" y="49">密文 c</text>
    <text x="500" y="96" font-size="13" font-weight="600">Decrypt</text>
    <text x="500" y="111" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">E</tspan></text>
    <text x="420" y="134" font-size="12" fill-opacity="0.8">m</text>
    <text x="580" y="134" font-size="12" fill-opacity="0.8">t</text>
    <text x="500" y="158" font-size="13" font-weight="600">Verify</text>
    <text x="500" y="173" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">M</tspan></text>
    <text x="500" y="219">明文 m / ⊥</text>
  </g>
</svg>
</div>

它也是不保证安全的，因为 MAC 值认证了明文没有认证密文

> 我们证明它不一定满足 CCA-Secure：假设有一个 CPA-secure Encryption 方案 \(\Pi_E\)，我们对其进行改造，在加密生成的密文末尾附加一个 bit $0$，而解密时忽略最后一个 bit
>
> $$
> \widehat{\operatorname{Enc}}_k(m)
> =\operatorname{Enc}_k(m)\Vert 0 \qquad \widehat{\operatorname{Dec}}_k(c\Vert x)
> =\operatorname{Dec}_k(c)
> $$
>
> 显然，改造后的 Encryption 仍然是 CPA-secure 的，因为附加的 bit 不会泄露任何明文信息。现在引入一个攻击者 $\mathcal A$ 选择两个不同的等长明文 $m_0,m_1$，提交挑战消息 $(m_0,m_1)$，Challenger 随机选择 $b\in\{0,1\}$，返回挑战密文 $c^*=\operatorname{Enc}_{k_E}(m_b\Vert t_b)\Vert 0$
>
> 其中 $t_b=\operatorname{Mac}_{k_M}(m_b)$。攻击者翻转挑战密文的最后一个 bit，得到
>
> $$
> c'=\operatorname{Enc}_{k_E}(m_b\Vert t_b)\Vert 1
> $$
>
> 由于 $c'\neq c^*$，攻击者可以将 $c'$ 提交给 Decryption Oracle。由于解密算法忽略最后一个 bit，解密得到的仍然是 $m_b\Vert t_b$，因此 MAC 验证必然通过，Decryption Oracle 返回 $m_b$
>
> 攻击者通过比较返回的明文和 $m_0,m_1$，即可确定 $b$，因此猜测成功的概率为 $1$
>
> 所以该方案不满足 CCA-Secure，其攻击核心在于没有关心密文的认证

- Trial 3：我们先对明文加密，然后对密文计算 MAC，给出 $(c, t)$。接收方先验证 $\operatorname{Vrfy}_{k_M}(c,t)$，验证通过时再解密 $c$ 得到 $m$



<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 242" width="660" height="242" font-family="system-ui, -apple-system, sans-serif">
  <line x1="330" y1="12" x2="330" y2="230" stroke="currentColor" stroke-opacity="0.2" stroke-width="1" stroke-dasharray="4 4" />
  <g fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5">
    <rect x="115" y="28" width="90" height="32" rx="6" />
    <rect x="392" y="200" width="100" height="34" rx="6" />
    <rect x="523" y="200" width="70" height="34" rx="6" />
  </g>
  <g fill="#5c7cfa" fill-opacity="0.12" stroke="#5c7cfa" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="105" y="76" width="110" height="38" rx="6" />
    <rect x="45" y="200" width="114" height="34" rx="6" />
    <rect x="385" y="28" width="114" height="32" rx="6" />
    <rect x="387" y="142" width="110" height="38" rx="6" />
  </g>
  <g fill="#4caf50" fill-opacity="0.12" stroke="#4caf50" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="163" y="142" width="110" height="38" rx="6" />
    <rect x="161" y="200" width="114" height="34" rx="6" />
    <rect x="501" y="28" width="114" height="32" rx="6" />
    <rect x="503" y="76" width="110" height="38" rx="6" />
  </g>
  <path d="M 160 60 V 76 M 160 114 V 128 M 102 200 V 128 H 218 V 142 M 218 180 V 200 M 442 60 V 142 M 442 95 H 502 M 496 91 L 502 95 L 496 99 M 558 60 V 76 M 558 114 V 200 M 558 161 H 498 M 504 157 L 498 161 L 504 165 M 442 180 V 200" fill="none" stroke="currentColor" stroke-opacity="0.65" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
  <g fill="currentColor" font-size="14" text-anchor="middle">
    <text x="160" y="18" font-size="12" fill-opacity="0.55">加密</text>
    <text x="500" y="18" font-size="12" fill-opacity="0.55">解密</text>
    <text x="160" y="49">明文 m</text>
    <text x="160" y="92" font-size="13" font-weight="600">Encrypt</text>
    <text x="160" y="107" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">E</tspan></text>
    <text x="92" y="165" font-size="12" fill-opacity="0.8">c</text>
    <text x="218" y="158" font-size="13" font-weight="600">MAC</text>
    <text x="218" y="173" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">M</tspan></text>
    <text x="102" y="222">密文 c</text>
    <text x="218" y="222">标签 t</text>
    <text x="442" y="49">密文 c</text>
    <text x="558" y="49">标签 t</text>
    <text x="472" y="89" font-size="12" fill-opacity="0.8">c</text>
    <text x="558" y="92" font-size="13" font-weight="600">Verify</text>
    <text x="558" y="107" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">M</tspan></text>
    <text x="528" y="155" font-size="12" fill-opacity="0.8">✓</text>
    <text x="569" y="185" font-size="12" fill-opacity="0.8">✗</text>
    <text x="442" y="158" font-size="13" font-weight="600">Decrypt</text>
    <text x="442" y="173" font-size="11.5" fill-opacity="0.85">k<tspan font-size="9" dy="2">E</tspan></text>
    <text x="442" y="222">明文 m</text>
    <text x="558" y="222">⊥</text>
  </g>
</svg>
</div>

它是保证安全的，我们发现最关键的因素在于：这个方案先进行 MAC 验证，后进行解密。攻击者修改密文之后，如果不能伪造新的合法 MAC 标签，接收方不执行解密算法

我们称这个方案为 Encrypt-then-Authenticate（EtA）

> **证明 Unforgeability**
>
> 假设攻击者能够赢得 `Enc-Forge` 实验，伪造出一个合法密文 $(c^*,t^*)$，则必有 $\operatorname{Vrfy}_{k_M}(c^*,t^*)=1$ 且解密出的明文 $m^* = \operatorname{Dec}_{k_E}(c^*) \notin Q$。注意到若 $c^*$ 是此前 Encryption Oracle 返回过的旧密文，即便攻击者为它伪造了新的合法标签 $t'\ne t_i$，解密出来的仍是旧明文 $m_i \in Q$，并不算伪造成功；因此 $c^*$ 必然是此前从未被认证过的新密文，直接违反底层 MAC 的普通安全性（EUF-CMA）
>
> 因此，攻击者成功伪造密文的概率是 negligible 的
>
> **证明 CCA Security**
>
> 考虑攻击者对 Decryption Oracle 的查询：
>
> - 若查询之前由 Encryption Oracle 输出的 $(c_i, t_i)$，则返回攻击者已知的对应明文 $m_i$，不提供新信息
> - 若查询挑战密文本身 $(c^*, t^*)$，则实验禁止该查询
> - 若查询任何未出现过的 $(c', t')$（包括与挑战密文相同的 $c^*$ 配上新标签 $t' \ne t^*$），由于底层 MAC 满足 **Strong Unforgeability（Strong MAC）**，验证通过的概率仅为 negligible，因此几乎必然返回 $\bot$
>
> 这里**必须依赖 Strong MAC**：如果 MAC 不是强安全的，攻击者在收到挑战密文 $(c^*, t^*)$ 后，就能为同一个 $c^*$ 伪造出一个新的合法标签 $t'\ne t^*$；由于 $(c^*, t') \ne (c^*, t^*)$ 不违反 CCA 查询限制，直接发给 Decryption Oracle 就能直接套出 $m_b$
>
> 在 Strong MAC 的保证下，规约可以用历史加密记录表来模拟 Decryption Oracle（查表命中返回对应明文，否则一律返回 $\bot$），且模拟过程不需要加密密钥 $k_E$。若存在攻击者能以不可忽略的优势破坏 EtA 的 CCA Security，则可以自行生成 MAC 密钥 $k_M$，利用底层 CPA Encryption Oracle 和上述模拟的 Decryption Oracle，构造一个破坏底层 CPA Security 的攻击者，矛盾
>
> 因此，EtA 满足 CCA Security 和 Unforgeability，是一个 Authenticated Encryption Scheme

AES-GCM 就是一个具体的 AE 方案，使用 Counter Mode 进行加密，使用 Galois 域运算进行认证（略）

