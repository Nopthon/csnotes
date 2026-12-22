# Lecture 9. One-Way Functions and Hard-Core Predicates

为什么要提 OWF？它的存在蕴含了 PRG、PRF、CCA 安全的对称加密方案和 MAC 等一系列对称密码原语的存在，地位太高了

## One-Way Function

单向函数 $f:\{0,1\}^*\to\{0,1\}^*$ 满足

- Easy to compute：给定输入 $x$，能够高效计算 $f(x)$

形式化的，存在一个多项式时间算法 $M_f$，对于任意输入 $x$：

$$
M_f(x)=f(x)
$$

- Hard to invert：给定输出 $f(x)$，难以高效寻找它的任何一个合法原像

形式化的，对于任意 PPT 攻击者 $A$，存在可忽略函数 $\operatorname{negl}$，使得

$$
\Pr_{x\leftarrow U_n}
\left[
A(1^n,f(x))\in f^{-1}(f(x))
\right]
\leq\operatorname{negl}(n)
$$

其中 $f^{-1}(y)=\{x':f(x')=y\}$ 表示输出 $y$ 的全部原像组成的集合，这个 $x\xleftarrow{\$}\{0,1\}^n$ 应当是随机选择的而不是刻意选择的高难值

### Invert Experiment

我们引入安全实验 Invert，记作 $\operatorname{Invert}_{A,f}(n)$

1. 挑战者随机生成 $x\xleftarrow{\$}\{0,1\}^n$，计算 $y=f(x)$
2. 将安全参数 $1^n,y$ 提供给攻击者 $A$
3. 攻击者输出一个原像 $x'$
4. 如果 $f(x')=y$，则攻击成功，实验输出 1，否则输出 0

对于任意 PPT 攻击者 $A$，若存在可忽略函数 $\operatorname{negl}$，使得

$$
\Pr[\operatorname{Invert}_{A,f}(n)=1]
\leq\operatorname{negl}(n)
$$

且 $f$ 可以在多项式时间内计算，那么称 $f$ 为 OWF

$f(x_1x_2\cdots x_n)=x_1x_2\cdots x_{n-1}$ 和 $f(x)=0^n$ 都不是 OWF，因为他们虽然几乎不能还原原始输入，但是找一个同样合法的原像非常容易（对于这两个例子分别构造 $x'=y\Vert0$ 和 $x'=0^n$）

## OWF Candidates

目前还没有从数学上无条件证明 OWF 存在，但是我们已经有一些被认为满足单向性的候选问题（OWF Candidates）

### Integer Factorization

对于两个具有相同 bit 长度的大素数 $p,q$，定义

$$
f_{\mathrm{mult}}(p,q)=p\cdot q
$$

计算乘积非常容易，但是通过乘积反推两个大素数，即 Integer Factorization（大整数分解问题），被认为是困难的

> 这也是 RSA 所涉及的困难问题之一

### Subset-Sum Problem

给定 $n$ 个公开的、具有相同 bit 长度的整数 $x_1,\ldots,x_n$，以及一个下标集合 $I\subseteq\{1,\ldots,n\}$，定义

$$
f_{\mathrm{ss}}(x_1,\ldots,x_n, I)=\left(x_1,\ldots,x_n,\ \sum_{i\in I}x_i\right)
$$

正向计算非常容易，而逆向需要根据给定的 $(x_1,\ldots,x_n)$ 与和 $y$，寻找任意一个满足下面条件的下标集合 $I'$

$$
\sum_{i\in I'}x_i=y
$$

Subset-Sum Problem 在最坏情况下是 NP-Complete 的，但这不意味着它一定具有构造 OWF 所要求的平均情况困难性。对于适当随机生成的高密度（每个整数的 bit 长度约等于整数个数 $n$） Subset-Sum 实例，目前将其作为 OWF 的候选问题

### Discrete Logarithm Problem

对于适当选取的素数 $p$ 及循环群的生成元 $g$，定义

$$
f_{p,g}(x)=g^x\bmod p
$$

我们可以使用快速模幂高效计算 $f_{p,g}(x)$，但是对于一个给定的 $y$，反过来寻找满足

$$
g^x\equiv y\pmod p
$$

的指数 $x$，就是 Discrete Logarithm Problem（DLP，离散对数问题）

## Hard-Core Predicate

我们之前定义了 OWF，但是 OWF 是不是一定会隐藏输入 $x$ 的所有信息？

假设 $g$ 是一个 OWF，我们将输入 $x$ 划分为等长的两部分 $x_1,x_2$，构造

$$
f(x_1\Vert x_2)=x_1\Vert g(x_2)
$$

显然 $f$ 也是一个 OWF，因为如果攻击者能够找到 $f(x_1\Vert x_2)$ 的原像，就可以从中得到 $g(x_2)$ 的原像，从而破坏 $g$ 的单向性

然而这个构造直接泄露了原始输入的一半信息 $x_1$。也就是说，OWF 只保证难以找到完整的合法原像，而不保证攻击者无法获取原始输入的部分信息

因此我们引入 Hard-Core Predicate（HCP，硬核谓词），用于描述一个函数所隐藏的 1-bit 信息。形式化的，一个函数 $hc:\{0,1\}^*\rightarrow\{0,1\}$ 是函数 $f$ 的 HCP，如果它满足：

- 给定 $x$，能够在多项式时间内计算 $hc(x)$
- 给定 $f(x)$，攻击者难以预测 $hc(x)$

形式化的，对于任意 PPT 攻击者 $A$，存在可忽略函数 $\operatorname{negl}$，使得

$$
\Pr_{x\leftarrow U_n}
[A(1^n,f(x))=hc(x)]
\leq
\frac12+\operatorname{negl}(n)
$$

### HCP of a NOT-OWF Function

一个函数即使不是 OWF 也可以具有 HCP。回顾之前提到的反例

$$
f(x_1\Vert\cdots\Vert x_n)
=x_1\Vert\cdots\Vert x_{n-1}
$$

我们定义

$$
hc(x)=x_n
$$

很明显，对于一个均匀随机的输入 $x$，攻击者仅通过 $f(x)$ 无法获知最后一个 bit 的信息，因此成功预测 $hc(x)$ 的概率为 $\frac12$。此时 $hc$ 是 $f$ 的 HCP，但 $f$ 不是 OWF

> 这依旧是因为 OWF 的判断标准是攻击者能否找到任意一个合法原像，而 HCP 的判断标准是攻击者能否预测原始输入的特定信息

### Constructing HCP

如何为一个 OWF 构造 HCP？

假设 $x=x_1\Vert\cdots\Vert x_n$，我们有一个很 Trivial 的尝试，即将 $x$ 的所有 bit 异或

$$
hc(x)=\bigoplus_{i=1}^n x_i
$$

但是这个构造是不保证安全的。假设 $g$ 是一个 OWF，我们完全可以构造另一个 OWF：

$$
f(x)=g(x)\Vert\left(\bigoplus_{i=1}^n x_i\right)
$$

此时攻击者只需要读取 $f(x)$ 的最后一个 bit，即可获得 $hc(x)$，因此这个 $hc$ 不是 $f$ 的 HCP

> 假设存在一个攻击者 $A$，能够以不可忽略的概率 $\varepsilon(n)$ 逆转 $f$
>
> 那么对于 $g(x)$，我们可以随机猜测一个 bit $b$，将 $g(x)\Vert b$ 提供给 $A$。当 $b=\bigoplus_{i=1}^n x_i$ 时，$A$ 所获得的就是一个合法的 $f(x)$，因此我们能够以至少 $\frac12\varepsilon(n)$ 的概率逆转 $g$
>
> 这与 $g$ 的单向性矛盾，因此额外泄露这一个 bit 不会破坏 $f$ 的单向性，$f$ 是一个 OWF

### Goldreich-Levin Theorem

既然直接将所有 bit 进行异或不行，那么我们可以考虑随机选择一部分 bit 进行异或

Goldreich-Levin Theorem 给出了一个通用构造：假设 $f$ 是一个 OWF，额外引入一个与 $x$ 等长的随机字符串 $r$（这个串是公开的，但是必须随机化），构造新的函数

$$
g(x,r)=(f(x),r)
$$

并定义

$$
hc(x,r)=\bigoplus_{i=1}^n x_i r_i
$$

其中 $x_ir_i$ 是两个 bit 的乘积，也可以理解为 AND 操作，因此 $hc(x,r)$ 就是 $x,r$ 在 $\mathbb F_2$ 上的内积

$$
hc(x,r)=\langle x,r\rangle\bmod2
$$

> 可以将 $r$ 理解为一个随机掩码，当 $r_i=1$ 时选择 $x_i$，否则不选择，最后将所有被选择的 bit 进行异或
>

可以证明，如果 $f$ 是 OWF，那么：

- $g(x,r)=(f(x),r)$ 也是 OWF
- $hc(x,r)=\bigoplus_{i=1}^n x_ir_i$ 是 $g$ 的 HCP

即使攻击者知道 $f(x)$ 以及随机掩码 $r$，也无法以不可忽略的优势预测这个内积的结果

> 对于任意 OWF $f$，我们可以构造一个具有 HCP 的新 OWF $g$。如果 $f$ 是 One-Way Permutation，那么构造得到的 $g$ 也是 One-Way Permutation
>
> Goldreich-Levin Theorem 并不蕴含任意 OWF 都可以直接使用上述 HCP

## Constructing PRGs with OWF

### One-Way Permutation

我们引入 One-Way Permutation（OWP，单向置换），即对于任意输入长度 $n$，函数

$$
f:\{0,1\}^n\rightarrow\{0,1\}^n
$$

既是一个 OWF，也是一个 Permutation（双射）。相比于普通的 OWF，OWP 有一个额外的性质：如果输入 $x$ 是均匀随机的，那么输出 $f(x)$ 也是均匀随机的

$$
f(U_n)\equiv U_n
$$

> 此处是两个分布完全相同，而不仅仅是计算不可区分

### Constructing PRG with Minimal Expansion

回顾之前提到的 PRG，我们需要将一个长度为 $n$ 的随机种子扩展成一个长度大于 $n$ 的伪随机字符串

Goldreich-Levin Theorem 给了我们一个额外的 bit 信息，这个 bit 在已知函数输出的情况下是难以预测的，因此可以利用这个性质构造一个只扩展 1-bit 的 PRG

假设 $f$ 是一个 OWP，$hc$ 是 $f$ 的 HCP，构造 $G(s)=f(s)\Vert hc(s)$，输出长度为 $l(n)=n+1$。可以证明，这个 $G$ 是一个安全的 PRG

> 假设存在一个 PPT 区分器 $D$，能够以不可忽略的优势区分 $f(s)\Vert hc(s)$ 和 $f(s)\Vert U_1$
>
> 记
>
> $$
> \begin{aligned}
> p_1&=\Pr[D(f(s)\Vert hc(s))=1]\\
> p_0&=\Pr[D(f(s)\Vert U_1)=1]
> \end{aligned}
> $$
>
> 我们构造一个用于预测 HCP 的攻击者 $A$，给定 $y=f(s)$，随机选择一个 bit $b$，并将 $y\Vert b$ 提供给区分器 $D$
>
> $$
> A(y)=
> \begin{cases}
> b&D(y\Vert b)=1\\
> 1-b&D(y\Vert b)=0
> \end{cases}
> $$
>
> 可以计算出攻击者预测成功的概率为
>
> $$
> \Pr[A(f(s))=hc(s)]
> =\frac12+(p_1-p_0)
> $$
>
> 如果 $p_1-p_0$ 为负，则反转攻击者的输出即可。因此只要区分优势 $|p_1-p_0|$ 不可忽略，我们就可以构造出一个以不可忽略的优势预测 HCP 的攻击者
>
> 这与 HCP 的定义矛盾，因此 $G$ 满足 Pseudorandomness

这个构造要求 $f$ 是 OWP 而不仅仅是 OWF，因为普通的 OWF 无法保证 $f(U_n)$ 是均匀随机的（$U_n$ 是随机种子），比如对于任意 OWF $g$，构造 $f(x)=0\Vert g(x)$，虽然 $f$ 依旧是 OWF，但是直接采用上述方式构造 PRG，会导致输出的第一个 bit 永远是 0，显然可以被区分

> 注：理论上仅凭一般的 OWF 同样能够构造出 PRG（即著名的 HILL 定理），只是构造方法远比这里基于 OWP 的构造复杂

### Increasing the Expansion Factor

上述构造只将 $n$-bit 的输入扩展为了 $(n+1)$-bit 的输出，显然我们希望得到更长的伪随机字符串

假设我们已经拥有一个安全的 PRG：

$$
G:\{0,1\}^n\rightarrow\{0,1\}^{n+1}
$$

一个很自然的想法是不断迭代这个 PRG，每次将输出的前 $n$ bit 作为下一轮的种子，并留下最后一个 bit 作为扩展出来的伪随机信息

具体的，令 $s_0=s$，依次计算 $s_i\Vert b_i=G(s_{i-1})$，其中 $|s_i|=n,|b_i|=1$。迭代 $t$ 次后输出 $\widehat G(s)=s_t\Vert b_1\Vert b_2\Vert\cdots\Vert b_t$，此时输出长度为 $n+t$，只要让 $t$ 为适当的多项式，就可以得到任意需要的多项式扩展长度

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 166" width="520" height="166" font-family="system-ui, -apple-system, sans-serif">
  <rect x="14" y="16" width="66" height="38" rx="6" fill="#d9a441" fill-opacity="0.12" stroke="#d9a441" stroke-opacity="0.85" stroke-width="1.5" />
  <g fill="#5c7cfa" fill-opacity="0.12" stroke="#5c7cfa" stroke-opacity="0.85" stroke-width="1.5">
    <rect x="110" y="16" width="46" height="38" rx="6" />
    <rect x="206" y="16" width="46" height="38" rx="6" />
    <rect x="370" y="16" width="46" height="38" rx="6" />
  </g>
  <g fill="#4caf50" fill-opacity="0.14" stroke="#4caf50" stroke-width="1.5">
    <rect x="446" y="16" width="60" height="38" rx="6" />
    <rect x="110" y="88" width="46" height="36" rx="6" />
    <rect x="206" y="88" width="46" height="36" rx="6" />
    <rect x="370" y="88" width="46" height="36" rx="6" />
  </g>
  <g fill="none" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
    <path d="M 80 35 H 109 M 103 31.5 L 109 35 L 103 38.5 M 156 35 H 205 M 199 31.5 L 205 35 L 199 38.5 M 252 35 H 291 M 285 31.5 L 291 35 L 285 38.5 M 323 35 H 369 M 363 31.5 L 369 35 L 363 38.5 M 416 35 H 445 M 439 31.5 L 445 35 L 439 38.5" />
    <path d="M 133 54 V 87 M 129.5 81 L 133 87 L 136.5 81 M 229 54 V 87 M 225.5 81 L 229 87 L 232.5 81 M 393 54 V 87 M 389.5 81 L 393 87 L 396.5 81" />
  </g>
  <g fill="currentColor" font-size="13" text-anchor="middle">
    <text x="47" y="33">s<tspan font-size="9.5" dy="2.5">0</tspan><tspan dy="-2.5"> = s</tspan></text>
    <text x="47" y="46" font-size="10.5" fill-opacity="0.78">n bit</text>
    <text x="133" y="40" font-size="15" font-weight="600">G</text>
    <text x="229" y="40" font-size="15" font-weight="600">G</text>
    <text x="393" y="40" font-size="15" font-weight="600">G</text>
    <text x="181" y="27" font-size="12" fill-opacity="0.85">s<tspan font-size="9" dy="2.5">1</tspan></text>
    <text x="271" y="27" font-size="12" fill-opacity="0.85">s<tspan font-size="9" dy="2.5">2</tspan></text>
    <text x="346" y="27" font-size="12" fill-opacity="0.85">s<tspan font-size="9" dy="2.5">t-1</tspan></text>
    <text x="307" y="39" font-size="16" fill-opacity="0.6">⋯</text>
    <text x="476" y="33" font-weight="600">s<tspan font-size="9.5" dy="2.5">t</tspan></text>
    <text x="476" y="46" font-size="10.5" fill-opacity="0.8">n bit</text>
    <text x="133" y="104" font-weight="600">b<tspan font-size="9.5" dy="2.5">1</tspan></text>
    <text x="133" y="117" font-size="10.5" fill-opacity="0.8">1 bit</text>
    <text x="229" y="104" font-weight="600">b<tspan font-size="9.5" dy="2.5">2</tspan></text>
    <text x="229" y="117" font-size="10.5" fill-opacity="0.8">1 bit</text>
    <text x="307" y="110" font-size="16" fill-opacity="0.6">⋯</text>
    <text x="393" y="104" font-weight="600">b<tspan font-size="9.5" dy="2.5">t</tspan></text>
    <text x="393" y="117" font-size="10.5" fill-opacity="0.8">1 bit</text>
  </g>
</svg>
</div>

（图中最终输出的内容是 $\hat{G}(s) = s_t \| b_1 \| \cdots \| b_t$，长度为 $n+t$）

可以通过之前学过的 Hybrid Argument 证明这个构造的安全性

> 定义 $H_i$ 为将前 $i$ 轮的 PRG 输出替换成独立的均匀随机字符串、剩余各轮正常调用 PRG 的混合实验
>
> - $H_0$：所有轮均正常调用 PRG，即 $\widehat G(U_n)$
> - $H_t$：所有轮的输出均被替换成随机字符串，即 $U_{n+t}$
>
> 相邻两个 Hybrid $H_i,H_{i+1}$ 的区别仅在于第 $i+1$ 轮使用的是真实 PRG 输出还是均匀随机字符串，而这一轮的输入种子均为均匀随机的
>
> 如果存在攻击者 $D$ 能够以不可忽略的优势 $\varepsilon(n)$ 区分 $H_0$ 与 $H_t$，由于 $t=t(n)$ 是多项式级别的，我们构造**单个**针对底层 PRG $G$ 的 PPT 区分器 $D'$：接收 $(n+1)$-bit 挑战串 $w$（来自 $G(U_n)$ 或 $U_{n+1}$），均匀随机选取 $i \xleftarrow{\$} \{0, \ldots, t-1\}$，前 $i$ 轮直接输出随机比特，第 $i+1$ 轮使用 $w$，后续各轮正常调用 $G$，最后交由 $D$ 判定。利用望远镜求和可知 $D'$ 的区分优势恰好为 $\varepsilon(n)/t(n)$，在 $t(n)$ 为多项式时仍然不可忽略，从而破坏底层 PRG 的安全性
>
> 因此 $\widehat G$ 也是一个安全的 PRG

综上，只要存在一个能够扩展 1-bit 的安全 PRG，就能够构造具有任意多项式扩展长度的安全 PRG
