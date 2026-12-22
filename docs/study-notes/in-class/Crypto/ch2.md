# Lecture 2. Perfect Secrecy

大多数概率论基础不再描述，这里仅指出一个区分点：对于 $n$ 个随机变量 $X_1, X_2, \ldots, X_n$：

- 两两独立（Pairwise Independence）仅要求：对任意 $i \ne j$ 及任意取值 $x_i, x_j$，有

$$
\Pr[X_i = x_i \wedge X_j = x_j] = \Pr[X_i = x_i]\Pr[X_j = x_j]
$$

- 相互独立（Mutual Independence）要求：对任意取值 $x_1, x_2, \ldots, x_n$，有

$$
\Pr[X_1 = x_1 \wedge X_2 = x_2 \wedge \cdots \wedge X_n = x_n]
= \Pr[X_1 = x_1]\Pr[X_2 = x_2]\cdots \Pr[X_n = x_n]
$$

相互独立一定能推出两两独立，但两两独立不能推出相互独立，举个例子：独立均匀选取 $X, Y \in \{0,1\}$，令 $Z = X \oplus Y$，此时 $X, Y, Z$ 两两独立，但给定 $X, Y$ 后 $Z$ 完全确定，因此三者并不相互独立

## Encryption scheme

一个对称密钥加密方案可以表示为

$$
\Pi=(\operatorname{Gen},\operatorname{Enc},\operatorname{Dec})
$$

同时定义有限明文空间 $\mathcal M$（满足 $|\mathcal M| > 1$），有限密钥空间 $\mathcal K$，密文空间 $\mathcal C$

为了方便后续描述，我们定义明文随机变量为大写字母 $M$，密文随机变量为 $C$，对应的小写字母为具体的取值。其中 $\operatorname{Gen}$ 是概率算法，$\operatorname{Enc}$ 可以是概率或确定性算法，而 $\operatorname{Dec}$ 必须是确定性算法；在完美保密模型中，默认密钥 $K$ 与明文 $M$ 相互独立

具体的操作是：

$$
k\leftarrow\operatorname{Gen}
\\
c\leftarrow\operatorname{Enc}_k(m)
\\
m=\operatorname{Dec}_k(c)
$$

对于满足正确性的加密方案，我们要求

$$
\operatorname{Dec}_k(\operatorname{Enc}_k(m))=m
$$

## Perfectly Secret Encryption

我们希望一个好的加密具有**完美保密性**：在看到密文前后，攻击者认为明文是 $m$ 的概率不会改变；或者说，加密后得到的密文概率分布完全相同，与原文的选择无关

形式化的：对于加密方案 $\Pi=(Gen,Enc,Dec)$，如果对于任意明文概率分布、任意明文 $m\in\mathcal M$，以及满足 $\Pr[C=c]>0$ 的密文 $c$，均有

$$
\Pr[M=m\mid C=c]=\Pr[M=m]
$$

则称该加密方案满足完美保密性。同时它还有等价定义（与明文概率分布的选择无关）：当且仅当对任意两个明文 $m,m' \in \mathcal{M}$ 和任意密文 $c \in \mathcal{C}$，有

$$
\Pr[C=c\mid M=m]
=
\Pr[C=c\mid M=m']
$$

---

我们给出几个计算应用：

- **单字母随机移位密码满足完美保密性**

显然

$$
\Pr[C=c\mid M=m]=\frac1{26}
$$

而

$$
\begin{aligned}
\Pr[C=c]
&=\sum_{m'\in\mathcal M}
\Pr[C=c\mid M=m']\Pr[M=m']\\
&=\frac1{26}\sum_{m'\in\mathcal M}\Pr[M=m']\\
&=\frac1{26}
\end{aligned}
$$

因此

$$
\begin{aligned}
\Pr[M=m\mid C=c]
&=\frac{\Pr[M=m]\Pr[C=c\mid M=m]}{\Pr[C=c]}\\
&=\frac{\Pr[M=m]\times\frac1{26}}{\frac1{26}}\\
&=\Pr[M=m]
\end{aligned}
$$

- **双字母随机移位密码不满足完美保密性**

正如之前提到的，这个加密方式保留了原文的特征结构（比如如果明文包含两个相同字母，则密文也一定包含两个相同字母）。具体的，我们给出计算结果

$$
\Pr[C=c\mid M=m]=
\begin{cases}
\dfrac1{26}, & c_1-c_2\equiv m_1-m_2\pmod{26},\\[6pt]
0, & \text{else}
\end{cases}
$$

根据等价定义，我们可以取两个不同的原文（具体构造略），使得上述式子的结果落向两个不同的分支，使得

$$
\Pr[C=c\mid M=m]
\ne
\Pr[C=c\mid M=m']
$$

- **完美保密的两个定义等价**

我们先从定义 2 推导出定义 1：假设对于任意 $m,m'$ 和满足 $\Pr[C=c]>0$ 的 $c$：

$$
\Pr[C=c\mid M=m]
=
\Pr[C=c\mid M=m']
$$

因为右侧与明文的具体取值无关，所以对于固定的 $c$，我们可以将共同的概率记为 $q_c$：

$$
\Pr[C=c\mid M=m]=q_c
$$

我们计算

$$
\begin{aligned}
\Pr[C=c]
&=\sum_{m'\in\mathcal M}\Pr[M=m']q_c\\
&=q_c\sum_{m'\in\mathcal M}\Pr[M=m']\\
&= q_c
\end{aligned}
$$

$$
\Pr[M=m\mid C=c] =
\frac{\Pr[M=m]\Pr[C=c\mid M=m]}{\Pr[C=c]} = \Pr[M=m]
$$

再从定义 1 推导出定义 2：对任意明文 $m\in\mathcal M$，以及满足 $\Pr[C=c]>0$ 的密文 $c$，均有

$$
\Pr[M=m\mid C=c]=\Pr[M=m]
$$

因为上述条件对于任意明文概率分布都成立，而最终证明式涉及两条不同明文，我们可以特殊构造两点分布：任意选择两条不同的明文 $m\ne m'$，构造（$0<a<1$）：

$$
\begin{align*}
\Pr[M=m] &= a
\\
\Pr[M=m'] &= 1-a
\\
\Pr[M = \text{其他}] &= 0
\end{align*}
$$

我们再次考虑贝叶斯公式

$$
\Pr[M=m\mid C=c]
=
\frac{\Pr[M=m]\Pr[C=c\mid M=m]}{\Pr[C=c]}
$$

若在该两点分布下 $\Pr[C=c]=0$，由于 $a, 1-a > 0$，由全概率公式立得 $\Pr[C=c \mid M=m] = \Pr[C=c \mid M=m'] = 0$，等式自然成立

当 $\Pr[C=c] > 0$ 时，代入定义 1，有

$$
\Pr[C=c]=\Pr[C=c\mid M=m]
$$

考虑全概率公式，并用上述等式代换左半部分

$$
\begin{aligned}
\Pr[C=c\mid M=m]
=&\;a\Pr[C=c\mid M=m]\\
&+(1-a)\Pr[C=c\mid M=m']
\end{aligned}
$$

移项消元即得

$$
\Pr[C=c\mid M=m]=\Pr[C=c\mid M=m']
$$

## Perfect Adversarial Indistinguishability

我们考虑一个安全游戏：攻击者选择两条信息 $m_0,m_1$，挑战者随机生成密钥 $k$，随机选择 $b\in\{0,1\}$（即随机选择 $m_0$ 或 $m_1$ 进行加密），令 $c=\operatorname{Enc}_k(m_b)$，由攻击者根据密文猜测 $b$ 的值，记作 $b'$

> 这个游戏被称为 IND-EAV，全称是 Indistinguishability under Eavesdropping（在窃听者存在下的不可区分性）

定义这样的游戏是完美不可区分的：对于任意攻击者 $A$，如果

$$
\Pr[\operatorname{PrivK}^{eav}_{A,\Pi}=1]=\frac12
$$

也就是说，这个加密方案能让攻击者不能通过某种猜测策略，来达到比随机猜测更好的结果

---

我们给出几个计算应用：

- **维吉尼亚密码不是完美不可区分的**

我们以维吉尼亚密码为例，明文 $m_0=xx,m_1=xy$，挑战密文 $c=c_1c_2$

攻击者在知道加密算法后，选择策略：如果两个密文字母不同，则猜明文是 $m_1$，否则猜明文是 $m_0$

密钥周期 $r$ 在 $\{1,2\}$ 等可能选取

对于 $b=0$：若密钥周期为 1，则 $c_1 = x+k,c_2=x+k,c_1=c_2$，攻击者根据策略一定会选择 $b'=0$，猜测正确；否则 $c_1 = x+k_1,c_2 = x + k_2$，由于 $k_1,k_2$ 是独立均匀的，因此只有 $1/26$ 的概率使得 $c_1=c_2$，因此猜测正确的概率为 $1/26$

对于 $b=1$：若密钥周期为 1，则 $c_1 = x+k,c_2=y+k,c_1\ne c_2$，攻击者根据策略一定会选择 $b'=1$，猜测正确；否则 $c_1 = x+k_1,c_2 = y + k_2$，由于 $k_1,k_2$ 是独立均匀的，因此只有 $25/26$ 的概率使得 $c_1\ne c_2$，因此猜测正确的概率为 $25/26$

因此

$$
\begin{aligned}
\Pr[\operatorname{PrivK}^{\mathrm{eav}}_{A,\Pi}=1]
&= \frac{1}{2}\Pr[\text{猜对}\mid b=0]
 + \frac{1}{2}\Pr[\text{猜对}\mid b=1] \\
&= \frac{1}{2}\left(\frac{1}{2}+\frac{1}{2}\cdot\frac{1}{26}\right)
 + \frac{1}{2}\left(1-\frac{1}{2}\cdot\frac{1}{26}\right) \\
&= 0.75 \ne 0.5
\end{aligned}
$$

攻击者可以通过特殊策略达到更高的猜对概率，因此算法不是完美不可区分的

- **完美保密性与完美不可区分性等价**

我们引入完美保密性的等价定义：对任意 $m_0,m_1\in\mathcal M$ 和任意满足 $\Pr[C=c]>0$ 的 $c\in\mathcal C$，有

$$
\Pr[C=c\mid M=m_0]
=
\Pr[C=c\mid M=m_1]
$$

对于这个安全游戏，根据全概率公式，考虑 $b$ 均匀随机

$$
\Pr[\operatorname{PrivK}^{eav}_{A,\Pi}=1]
=
\frac12\Pr[b'=0\mid b=0]
+
\frac12\Pr[b'=1\mid b=1]
$$

因此完美不可区分性则意味着

$$
\Pr[b'=0\mid b=0] + \Pr[b'=1\mid b=1] = 1
$$

我们先推导：完美保密 ⇒ 完美不可区分

根据完美保密性，攻击者观察到的密文分布，与挑战者选择的 $b$ 无关，因此

$$
\Pr[b'=0\mid b=0]
=
\Pr[b'=0\mid b=1]
$$

我们将上式记为 $p$，那么 $\Pr[b'=1\mid b=1]=1-p$

因此

$$
\begin{aligned}
\Pr[\operatorname{PrivK}^{eav}_{A,\Pi}=1]
&=\frac12p+\frac12(1-p)\\
&=\frac12p+\frac12-\frac12p\\
&=\frac12
\end{aligned}
$$

然后推导：完美不可区分 ⇒ 完美保密

既然对于任何的安全游戏情景都有完美不可区分性，为了将密文概率的差异转换成攻击者获胜概率的差异，我们不妨构造特殊的攻击者：指定一个密文 $c^{\ast}$，并选择任何两条明文 $m_0,m_1\in\mathcal M$，策略为：

$$
b'=
\begin{cases}
0,&c=c^*\\
1,&c\neq c^*
\end{cases}
$$

根据策略：

$$
\begin{align*}
\Pr[b'=0\mid b=0]
&=
\Pr[C=c^*\mid M=m_0]
\\
\Pr[b'=1\mid b=1]
&=
1-\Pr[C=c^*\mid M=m_1]
\end{align*}
$$

代入公式：$\Pr[\operatorname{PrivK}^{eav}_{A,\Pi}=1]=\frac12\Pr[b'=0\mid b=0]+\frac12\Pr[b'=1\mid b=1]$，得到

$$
\Pr[\operatorname{PrivK}^{eav}_{A,\Pi}=1]
=
\frac12+
\frac12\left(
\Pr[C=c^*\mid M=m_0]
-
\Pr[C=c^*\mid M=m_1]
\right) = \dfrac{1}{2}
$$

整理一下就有

$$
\Pr[C=c^*\mid M=m_0]
=
\Pr[C=c^*\mid M=m_1]
$$

由于 $m_0,m_1,c^*$ 都是任意选取的，这个等式对所有明文和密文都成立，因此加密方案满足完美保密性

## One-Time Pad

一次一密（One-Time Pad，简称 OTP）是一种能够实现完美保密性的加密方案

考虑二进制情景，固定消息长度为 $\ell$ 比特，明文空间 $\mathcal M=\{0,1\}^{\ell}$，密钥空间 $\mathcal K=\{0,1\}^{\ell}$，密文空间 $\mathcal C=\{0,1\}^{\ell}$，Gen 均匀随机生成 $\ell$ 比特密钥。加解密操作为

$$
C=M\oplus K
\\
M=C\oplus K
$$

根据 XOR 运算的可逆性，算法具有正确性

---

我们给出几个计算应用：

- **OTP 是完美保密的**

根据加密公式可知：$k=m\oplus c$，对于任何一组明文和密文，恰好存在一个对应的密钥，而

$$
\Pr[K=k]=\frac1{2^\ell}
$$

因此对任意 $m$

$$
\Pr[C=c\mid M=m]
=
\Pr[K=m\oplus c] =\frac1{2^\ell}
$$

任意取一对 $m,m'$，都满足完美保密的等价定义

$$
\Pr[C=c\mid M=m]
=
\Pr[C=c\mid M=m']
$$

- **OTP 的密钥不能重复使用（所以被称为一次一密），且仅抗唯密文攻击**

假设使用同一密钥 $K$ 加密两条信息得到 $C_1, C_2$，那么即使在唯密文攻击（COA）下，计算 $C_1 \oplus C_2 = M_1 \oplus M_2$ 也会直接暴露两条明文的异或关系；若攻击者再结合部分已知明文（如知道 $M_1$），便可直接恢复出 $M_2$

此外，OTP 只针对<u>唯密文攻击</u>具有安全性：在已知明文攻击（KPA）下，只要攻击者掌握哪怕一对明密文 $(M, C)$，就能直接计算出密钥 $K = M \oplus C$

- **OTP 的密钥长度必须和消息一样长**

后面会提到：密钥空间不能小于明文空间，否则它一定不是完美保密方案

## Limitation of PS

如果一个正确的加密方案满足完美保密性，那么：

$$
{|\mathcal K|\geq|\mathcal M|}
$$

给出证明：考虑明文在 $\mathcal{M}$ 上均匀分布

$$
\Pr[M=m]=\frac1{|\mathcal M|}>0
$$

选择一个实际可能出现的密文 $c$ 使得 $\Pr[C=c] > 0$，若方案完美保密，则

$$
\Pr[M=m\mid C=c]=\frac1{|\mathcal M|}>0
$$

因此，对于每一个可能的明文 $m$，都必须存在某个密钥 $k$，能够把密文 $c$ 正确解密为 $m$。而解密算法是确定性的，所以对于一个固定的密文 $c$，同一个密钥不可能同时解密出两个不同的明文

因此每一个不同的明文都需要至少一个不同的密钥，$|\mathcal K|\geq|\mathcal M|$

这个完美保密的必要条件告诉我们：不可能使用一个固定的短密钥，对任意长的消息实现信息论意义上的完美保密

## Shannon's Theorem

假设一个加密方案满足 $|\mathcal M|=|\mathcal C|=|\mathcal K|$，那么该方案完美保密，当且仅当同时满足以下两个条件：

- 每个密钥被生成的概率完全相同：$\Pr[K=k]=\frac1{|\mathcal K|}$
- 对于任意明文 $m$ 和任意密文 $c$，存在唯一的密钥 $k$，使加密算法输出 $c$

注意香农定理**仅在 $|\mathcal{M}| = |\mathcal{C}| = |\mathcal{K}|$ 时适用**

下面给出简要证明思路：

- **充分性（$\Leftarrow$）**：具体可参考 OTP 是完美保密的证明过程，利用上述两个条件对任意 $m, c$ 都有

$$
\Pr[C=c\mid M=m]=\frac1{|\mathcal K|}
$$

从而满足完美保密的等价条件

- **必要性（$\Rightarrow$）**：若方案完美保密，先对满足 $\Pr[C=c]>0$ 的密文 $c$（在均匀明文分布下可取到任意能生成的密文），由上一节 $|\mathcal K|\ge |\mathcal M|$ 的证明可知，每个 $m\in\mathcal M$ 至少对应一个不同的密钥 $k$ 使得 $\operatorname{Dec}_k(c)=m$。由于 $|\mathcal M|=|\mathcal K|$，由抽屉原理可知密钥与明文构成一一对应，因此对任意 $(m, c)$ 恰存在唯一的密钥 $k$ 使得 $\operatorname{Enc}_k(m)=c$

进一步的，固定任意密文 $c$ 并任取两个密钥 $k, k'\in\mathcal K$，由唯一性分别存在 $m, m'\in\mathcal M$ 使 $\operatorname{Enc}_k(m)=c$ 且 $\operatorname{Enc}_{k'}(m')=c$，代入完美保密的等价条件 $\Pr[C=c\mid M=m]=\Pr[C=c\mid M=m']$，即得 $\Pr[K=k]=\Pr[K=k']=\frac1{|\mathcal K|}$

