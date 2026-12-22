# Ch4. Data Flow Analysis - Foundations

这一章的前半部分有较强的数学属性，对于面向考试来说，应该不考

可以从 Distributivity & MOP 开始看

## Explain DFA in math

回顾一个 Forward（正向）+ May Analysis（过近似）的数据流分析算法

```python
OUT[Entry] = ∅;                       	# 边界条件：入口前没有任何定义
for (each basic block B \ Entry)
	OUT[B] = ∅;                         # 初始化：默认全 0
while (changes to any OUT occur) {      # 只要还有任意一个 OUT[B] 发生改变就循环进行
    for (each basic block B \ Entry) {
        IN[B]  = ⋃_{P ∈ pred(B)} OUT[P];
        OUT[B] = gen_B ∪ (IN[B] - kill_B);
    }
}
```

迭代算法每轮都在更新 CFG 里 $k$ 个节点的 $OUT[n]$，我们可以把整个 CFG 的状态打包为一个 k-元组

$$
X = (OUT[n₁], OUT[n₂], …, OUT[nₖ]) ∈ V^k
$$

每一次对 CFG 的迭代，都可以抽象为一个函数 $F: V^k → V^k$，而算法的终止状态，对应到函数迭代到不动点

$$
X_{i+1} = F(X_i) = X_i
$$

我们需要讨论的是：

- 算法一定能停止吗？（对应函数的不动点一定存在吗？）
- 如果不动点不唯一，算法停止时所在的不动点是最好的吗？
- 迭代的轮数最坏为多少轮？

### Lattice

简单回顾离散数学：

偏序集为一个集合 + 二元关系 $(P, ⊑)$，满足自反性，反对称性和传递性，允许存在不可比的元素对

对偏序集 $(P, ⊑)$ 的任意子集 $S ⊆ P$，我们定义上界 $u$ 为满足 $∀x ∈ S, x ⊑ u$ 的元素，定义最小上界 $⊔S$ 满足对任意上界 $u$，都有 $⊔S ⊑ u$

对偏序集 $(P, ⊑)$ 的任意子集 $S ⊆ P$，我们定义下界 $l$ 为满足 $∀x ∈ S, l ⊑ x$ 的元素，定义最大下界 $⊓S$ 满足对任意下界 $l$，都有 $l⊑⊓S$

> 最小上界即 Join、最大下界即 Meet

如果 $S$ 只涉及两个元素，则 $a\sqcup b$ 为所有共同上界中最小的元素，$a\sqcap b$ 为所有共同下界中最大的元素。可以结合 Hasse 图去理解（图示 by Nanobanana）

![image-20261217125905374](images/image-20261217125905374.png)

---

给定偏序集 $(P,\sqsubseteq)$，如果 $\forall a,b\in P$ 都有

$$
a\sqcup b\quad\text{和}\quad a\sqcap b
$$

存在，那么称这个偏序集为一个格（Lattice）。格就是一种任意两个元素都能够进行 Join 和 Meet 运算的偏序集。更宽松地，如果仅符合 Join / Meet 中的一种性质，则我们称之为半格（Semilattice）

进一步的，如果对于格的任意子集 $S ⊆ P$ 都有 $⊔S$ 和 $⊓S$ 存在，则它是一个完全格（Complete Lattice）：

- 每个全格必有唯一最大元 $⊤ = ⊔P$ 和唯一最小元 $⊥= ⊓P$
- 每个非空有限格（Finite Lattice）必然是全格

---

格可以进行笛卡尔积运算，且笛卡尔积定义天生自带偏序关系，因此计算结果依旧是一个格。定义积格为若干个格的笛卡尔积

$$
L=L_1\times L_2\times\cdots\times L_n
$$

其偏序关系由逐个分量定义

$$
(x_1,\ldots,x_n)\sqsubseteq(y_1,\ldots,y_n) \quad \text{ iff. }\quad \forall i,\; x_i\sqsubseteq_i y_i
$$

其 Join/Meet 计算为

$$
\begin{aligned}
X\sqcup Y&=(x_1\sqcup y_1,\ldots,x_n\sqcup y_n)\\
X\sqcap Y&=(x_1\sqcap y_1,\ldots,x_n\sqcap y_n)
\end{aligned}
$$

积格具有如下性质：

- 格的有限笛卡尔积仍然是格
- 完全格的积仍然是完全格
- 有限个有限格构成的积格仍然有限

### Monotonicity

对于格上的函数 $f:L\rightarrow L$，如果满足

$$
\forall x,y\in L,\quad
x\sqsubseteq y\Rightarrow f(x)\sqsubseteq f(y)
$$

那么称 $f$ 为一个单调函数（Monotonic Function），它不会破坏原有的序关系

现在回到数据流分析中经典的转移函数

$$
OUT[B] = gen_B \cup (IN[B] - kill_B)
$$

从集合的角度来说为

$$
f_B(X)=GEN_B\cup(X\setminus KILL_B)
$$

这个 $f_B$ 是单调的，因为对两个集合移除同样的元素（$KILL_B$）再添加相同的元素 $GEN_B$，集合包含关系是保持的：$X\subseteq Y\Rightarrow f_B(X)\subseteq f_B(Y)$

---

同理，Join 和 Meet 也是单调的，以 Join 为例，假设 $x\sqsubseteq y$，Join 操作满足 $y\sqsubseteq y\sqcup z,\; z\sqsubseteq y\sqcup z$，可以得到 $x\sqcup z\sqsubseteq y\sqcup z$

### Fixed-Point Theorem

给定一个有限全格 $(L, ⊑)$，如果函数 $f : L → L$ 是单调的，那么：

- 从 Bottom 开始不断应用 $f$，必然能够得到最小不动点

$$
\operatorname{lfp}(f)=f^k(\bot)
$$

- 从 Top 开始不断应用 $f$，必然能够得到最大不动点

$$
\operatorname{gfp}(f)=f^j(\top)
$$

其中 $k,j$ 是迭代达到稳定状态所需的次数

证明过程可以借助有限完全格的“有限”“完全”特性，以最小不动点为例，有

$$
\bot\sqsubseteq f(\bot)
\sqsubseteq f^2(\bot)
\sqsubseteq\cdots
f^k(\bot)=f^{k+1}(\bot)
\\
\operatorname{lfp}(f)=f^k(\bot)\sqsubseteq Y
$$

### Gathering Up

假设一个 CFG（Control Flow Graph，控制流图）有 $k$ 个节点，每个节点的 OUT 值属于一个格 $L$。将整个程序的分析结果表示为

$$
X=(OUT[n_1],OUT[n_2],\ldots,OUT[n_k])
$$

显然 $X \in L^k$ 是一个积格，数据流分析的每一轮迭代实际上都是应用一个全局函数 $F:L^k\rightarrow L^k$，这个函数包含 Transfer Function 和 Join / Meet 部分，它们都是单调的

对 CFG 图运行数据流分析迭代算法，即在积格上寻找某个单调函数的不动点。根据不动点定理，我们可以给出解释：

- 正向和逆向迭代总能在有限步内得到最小/最大的不动点
- 迭代轮数不超过 $k\times h$，其中 $h$ 是格的高度
  - $h(L^k)=k\cdot h(L)$

### May / Must Analysis

程序真实运行时所有可能行为的精确集合为 $T$，一个安全的分析结果 $A$ 应当满足：一定不会产生程序语义等检查的错误

数据流分析中格 $L$ 的每一个点 $A$ 都是一个分析结果，而所有安全的结果记为安全区（Safe Region）

May Analysis 分析某种性质是否<u>可能成立</u>，因此它的安全条件是过近似的 $T ⊑ A$，而 $T$ 及以上的位置是安全区

Must Analysis 分析某种性质是否<u>一定成立</u>，因此它的安全条件是欠近似的 $A ⊑ T$，而 $T$ 及以下的位置是安全区

判断一个场景的为 May / Must Analysis，可以结合它的极端情况进行判断：

- 比如 Live Variables 活跃变量分析，我们允许假设所有的变量是 Live 的，绝对安全且毫无作用（Safe but Useless）；但是绝对不能将 Live 判定成 Dead 的，否则会误判为可覆盖。它是 May Analysis 场景
- 比如 Available Expressions 可用表达式，我们允许假设所有的表达式都不是可用的，不进行任何的表达式优化，绝对安全且毫无作用（Safe but Useless）；但是绝对不能将不可用表达式看作可用的，否则会复用脏数据。它是 Must Analysis 场景

![image-20261217151152493](images/image-20261217151152493.png)

从 Unsafe 的一端出发迭代，进入安全区后离 Truth 越近的不动点就是我们最期望得到的结果。这大概可以解答数据流分析的一些问题

> 满足不动点定理，算出来的最小/最大不动点不一定落在安全区。因为转移函数和控制流合并函数的设计也必须符合语义安全近似（Soundness）

## Distributivity & MOP

MOP 是一个相对迭代算法不同的思想，它先分别分析从 Entry 到目标节点的每一条路径，然后再合并所有路径的结果

对于一条完整的程序路径 $P=s_1\rightarrow s_2\rightarrow\cdots\rightarrow s_n$，它对应的 Transfer Function 是各个函数的复合 $F_P=f_{s_n}\circ\cdots\circ f_{s_2}\circ f_{s_1}$。MOP 会对所有路径的分析结果进行 Join 或 Meet

以下面的程序为例（采用 Join 运算）

![image-20261217152631526](images/image-20261217152631526.png)

迭代算法

$$
IN[s_4] = f_{s_3}\Big(f_{s_1}(OUT[entry]) \sqcup f_{s_2}(OUT[entry]) \Big)
$$

而 MOP 会考虑

$$
MOP[s_4] = f_{s_3}\big(f_{s_1}(OUT[entry])\big) \sqcup f_{s_3}\big(f_{s_2}(OUT[entry])\big)
$$

简单来说，迭代算法计算 $F(x\sqcup y)$，MOP 计算 $F(x)\sqcup F(y)$

---

如果函数 $F$ 满足

$$
F(x\sqcup y)=F(x)\sqcup F(y)
$$

则称 $F$ 对 Join 运算具有分配性（Meet 同理）

对于不具备分配性的函数，我们有

$$
F(x)\sqcup F(y)\sqsubseteq F(x\sqcup y)
\\
F(x\sqcap y)\sqsubseteq F(x)\sqcap F(y)
$$

分配性包含在单调性中，是一个更强的结论

---

我们发现：MOP 算法得到的结果精度是一定不低于迭代算法的，当转移函数满足分配性时，两者能够达到相同的精度

可以证明： Ch3 中提到的所有位向量问题都满足分配性，迭代算法都可以达到 MOP 同等的精度

## Constant Propagation

常量传播分析是一个例外，它的转移函数不满足分配性

给定一个程序点 $p$，我们需要判断变量 $x$ 此时是否保证恒等于一个常量（这样就可以进行常量的折叠优化）

回顾 Ch1 的内容：对于一个变量，它可以被抽象成一个格结构

```mermaid
flowchart TD
    UNDEF("UNDEF (⊤)")
    NAC("NAC (⊥)")

    dotsL["..."]
    m2(("-2"))
    m1(("-1"))
    z(("0"))
    p1(("1"))
    p2(("2"))
    dotsR["..."]

    UNDEF ~~~ dotsL
    UNDEF --- m2
    UNDEF --- m1
    UNDEF --- z
    UNDEF --- p1
    UNDEF --- p2
    UNDEF ~~~ dotsR

    dotsL ~~~ NAC
    m2 --- NAC
    m1 --- NAC
    z --- NAC
    p1 --- NAC
    p2 --- NAC
    dotsR ~~~ NAC

    classDef top fill:#111833,stroke:#3b5bdb,stroke-width:2px,color:#ffffff;
    classDef bottom fill:#2b1808,stroke:#d97724,stroke-width:2px,color:#ffffff;
    classDef num fill:#171c2b,stroke:#5c6b8a,stroke-width:1.5px,color:#ffffff;
    classDef dots fill:none,stroke:none,stroke-width:0px;

    class UNDEF top;
    class NAC bottom;
    class m2,m1,z,p1,p2 num;
    class dotsL,dotsR dots;
```

它要么是尚未确定的 UNDEF、要么是一个确定的常量值、要么是一个无法被判定为常量的值（Not A Constant, NAC）。我们记为 $(x,\_)$，比如 $(x, NAC)$ 表示 $x$ 在这个程序点处是一个 NAC

为什么要这样定义一个格？我们给出格上的 Meet 运算法则：

$$
UNDEF\sqcap v=v
\\
NAC\sqcap v=NAC
\\
c_1\sqcap c_2=
\begin{cases}
c_1,&c_1=c_2\\
NAC,&c_1\ne c_2
\end{cases}
$$

这就形成了一个比较关系（可以带入一些值判断一下：NAC 一定是下界，抵达 NAC 的计算结果不会再往上升；UNDEF 一定是上界，只要与非 UNDEF 运算就不再是 UNDEF）。这个格还有一个性质：其高度 $h=2$，因此迭代保证终止

---

Transfer Function 的设计也类似。对于单条语句 $s$，我们有类似的

$$
OUT[s]=F_s(IN[s])
=gen\cup(IN[s]-\{(x,\_)\})
$$

其中 $\{(x,\_)\}$ 表示变量 $x$ 的所有旧值，减法操作即 kill 掉所有和 $x$ 有关的记录（因为要被 gen 函数更新了）

$gen$ 函数则需要根据语句 $s$ 的内容进行分类讨论：

- 常量赋值 $s: x =c$

那么 $gen=\{(x,c)\}$

- 变量赋值 $s: x = y$

那么 $gen=\{(x,val(y))\}$

- 二元运算赋值 $x = y \text{ op } z$

那么 $gen=\{(x,f(y,z))\}$，对运算的两个操作数进行分类讨论：

$$
f(y,z)=
\begin{cases}
val(y){\text{ op }}val(z)
& \text{两者均为常量}\\[5pt]
NAC
& \text{至少一个为 NAC}\\[5pt]
UNDEF
& \text{其他情况}
\end{cases}
$$

NAC 的优先级高于 UNDEF，这和上述格结构进行 Meet 计算是对应的

> 如果语句不涉及变量赋值，那么整个 $F_s$ 就是恒等函数

!!! warning "如果二元运算赋值存在除零错误，我们约定结果返回 UNDEF 而不是 NAC"

---

常量传播分析不满足分配性，可以随便举个例子，计算过程略

<div align="center">

```mermaid
flowchart TD
    Entry(["Entry"])
    L["a = 1<br/>b = 9"]
    R["a = 9<br/>b = 1"]
    Join["c = a + b"]

    Entry --> L
    Entry --> R
    L --> Join
    R --> Join

```

</div>

先 Meet，再 Transfer 的迭代算法会得到 $c = NAC$

先 Transfer，再 Meet 的 MOP 算法会得到 $c=10$

显然后者是更加准确的，同时也反例证明了其不具备分配性

## Worklist Algorithm

迭代算法是一个很朴素的算法，它在任意的节点发生变化时，就会从 Entry/Exit 开始重新迭代整个 CFG

以前向分析为例：通常来说，一个节点发生变化，通常只会直接影响它的后继节点。所以我们可以只把发生变化的节点的后继节点加入一个 Worklist，并在下一次分析时只从 Worklist 中的元素开始

```python
OUT[Entry] = ∅;                         # 边界条件：入口前没有任何定义
for (each basic block B \ Entry)
    OUT[B] = ∅;                         # 初始化：默认全 0

Worklist = all basic blocks \ Entry;    # 将所有非入口基本块加入工作列表

while (Worklist ≠ ∅) {
    Pick and remove B from Worklist;    # 从工作列表中取出并移除一个基本块

    old_OUT = OUT[B];                   # 保存更新前的 OUT[B]

    IN[B]  = ⋃_{P ∈ pred(B)} OUT[P];
    OUT[B] = gen_B ∪ (IN[B] - kill_B);

    if (old_OUT ≠ OUT[B]) {
        for (each S ∈ succ(B))
            Worklist = Worklist ∪ {S}; # 将 B 的所有后继节点加入工作列表
    }
}
```

核心步骤与朴素算法是一样的，仅仅是多了一个 Worklist 列表的外壳优化
