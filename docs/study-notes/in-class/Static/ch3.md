# Ch3. Data Flow Analysis - Applications

数据流分析（Data Flow Analysis, DFA）分析抽象后的数据在 CFG 图中的流动情况，具体的，我们采用安全近似（Safe-approximation）的方式进行分析——根据安全性需求选择过近似（Over-Approximation）还是欠近似（Under-Approximation）

我们将数据流分析分为两类：

- May Analysis（可能性分析）：采用过近似策略，输出可能为真的信息（$\cup$）
- Must Analysis（必然性分析）：采用欠近似策略，输出一定为真的信息（$\cap$）

---

我们令每个语句 $s$ / 基本块（BB）的入口前和出口后分别为一个程序点（Program Point），关联在每个程序点上的抽象状态为数据流值（Data-Flow Value / Fact）。所有可能的数据流值构成的集合叫 Domain（定义域）

我们记 $IN[s]$ 为语句 $s$ 执行前的数据流值；$OUT[s]$ 为语句 $s$ 执行后的数据流值。数据流分析的本质就是**为每个程序点找出一组满足两类约束的 IN / OUT 解**：

- 语句/语义的约束：基于转换函数，描述数据流过一条语句/一个基本块时如何变化
- 控制流约束：基于控制流交汇，描述多条控制流边交汇时怎么合并数据
  - 我们用 $\wedge$ 符号表示交汇，其含义由具体的数据流分析决定。一般的，如果数据流值是集合类型的话，可能性分析下， $\wedge$ 常定义为并集；必然性分析下， $\wedge$ 常定义为交集

---

考虑一个基本块 $B = \{s_1, s_2, \cdots, s_n\}$，块内相邻语句满足 $IN[s_{i+1}] = OUT[s_i]$，且 $IN[B] = IN[s_1],\;  OUT[B] = OUT[s_n]$

如果是正向分析，对于块内的状态转移，我们记

$$
OUT[B] = f_B(IN[B])
$$

其中 $f_B =  f_{s_n} ∘ … ∘ f_{s_1}$

对于 Control Flow 情形，我们记

$$
IN[B] = \bigwedge_{P \in \mathrm{pred}(B)} {OUT}[P]
$$

如果是逆向分析，对于块内的状态转移，我们记

$$
IN[B] = f_B(OUT[B])
$$

其中 $f_B =  f_{s_1} ∘ … ∘ f_{s_n}$

对于 Control Flow 情形，我们记

$$
OUT[B] = \bigwedge_{S \in \mathrm{succ}(B)} {IN}[S]
$$

目前我们忽略别名（默认每个变量名独立对应一块内存），不考虑方法调用

---

数据流分析有很多应用场景，以下给出一些典型的例子

## Reaching Definitions Analysis

在程序 $P$ 中，对变量 $v$ 的一个定义（Definition）指一条给 $v$ 赋值的语句

程序点 $p$ 处的**定义** $d$ 能到达（Reach）程序点 $q$，当且仅当存在至少一条从 $p$ 到 $q$ 的路径，在这条路径上 $v$ 没有被重新赋值覆盖

如果我们在 Entry 处，为所有的变量塞一个假定义 Dummy Definition，后续发现某个使用 $v$ 的点 $p$ 居然对假定义 $d$ 是可达的，说明存在一条路径从未给 $v$ 赋过值。此时我们判断：存在未定义就使用的变量。因此我们引入定义**可达性分析**：

- 数据抽象（Domain）为程序中所有定义集合 $D$ 的幂集 $2^D$，采用位向量存储，第 $i$ 位表示定义 $D_i$ 是可达的
- **方向与性质：Forward（正向）+ May Analysis（过近似，meet 操作取并集）**
- 语义约束：对于任意的定义语句 $D:v = ...$，它生成新定义 $D$ 并覆盖所有其他对 $v$ 的定义，因此放大到一个基本块中

$$
OUT[B] = gen_B \cup (IN[B] - kill_B)
$$

- 控制流约束：因为是过近似，所以

$$
IN[B] = \bigcup_{P \in \mathrm{pred}(B)} OUT[P]
$$

对应的算法为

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

这个算法是可以终止的，因为：

- 对于每个块 $B$，$gen_B$ 和 $kill_B$ 在整个分析中恒定不变
- 当新的 Fact 进入 $IN[B]$ 时，它要么被 kill，要么幸存后加入 $OUT[B]$
- 一旦一个元素被加入了 $OUT[B]$，因为 $kill_B$ 不变，所以它一直会留在 $OUT[B]$，对应的比特位只会发生 0 -> 1 而不会逆转
- $|D|$ 是有限的

以下是课件的手算示例

![image-20261217025923618](images/image-20261217025923618.png)

## Live Variables Analysis

程序点 $p$ 处的**变量** $v$ 是活（Live）的，当且仅当：

- 从 $p$ 出发存在至少一条路径会使用（use）变量 $v$
- 在 $v$ 被使用之前，$v$ 没有被重新定义

比如

```c
a = 1;	// 'a' is Dead
a = 2;	// 'a' is Live
b = a;	// 'a' is Used
```

因为第一行的 `a = 1` 在被使用前就被重新覆盖了，所以这个程序点处的 $a$ 是 Dead 的。因此我们引入**活跃变量分析**

显然，分析一个变量是否是活的，看的是后续的程序有没有使用它，并且只要存在任意的路径使用，就应该判定为 Live。因此**方向与性质：Backward（逆向）+ May Analysis（过近似）**

- 语义约束：对于某个基本块，它包含一些在 $B$ 中被使用之前未被重新定义的变量集合 $use_B$，以及在 $B$ 中被定义/赋值的变量集合 $def_B$（会 kill 掉 BB 外的 Live 变量）

$$
IN[B] = use_B \cup (OUT[B] - def_B)
$$

- 控制流约束：因为是过近似，所以

$$
OUT[B] = \bigcup_{S \in \mathrm{succ}(B)} IN[S]
$$

对应的算法为

```python
IN[Exit] = ∅;
for (each basic block B \ Exit)
    IN[B] = ∅;
while (changes to any IN occur) {
    for (each basic block B \ Exit) {
        OUT[B] = ⋃_{S ∈ succ(B)} IN[S];
        IN[B]  = use_B ∪ (OUT[B] - def_B);
    }
}
```

这个算法是可以终止的，原理与 Reaching Definitions Analysis 的算法大致相同

以下是课件的手算示例

![image-20261217111958122](images/image-20261217111958122.png)

## Available Expressions Analysis

**表达式** $x \text{ op } y$ 在程序点 $p$ 是可用的（Available），当且仅当

- 从 Entry 到 $p$ 的<u>每一条路径</u>都必须经过对 $x \text{ op } y$ 的计算
- 在最后一次计算 $x \text{ op } y$ 之后，操作数 $x$ 和 $y$ 都没有被重新定义

可用表达式常用于全局公共子表达式消除（CSE），复用已计算的结果避免重复求值。例如：

```c
a = e16 * x;
if (...) {
    x = ...;        // 重新定义了 x，kill 掉 e16 * x
    b = e16 * x;    // 重新计算并生成 e16 * x
}
c = e16 * x;        // 两条路径均已计算且未重定义，此处 e16 * x 可用，可直接复用
```

为了保证优化安全，宁可漏掉优化也绝不能错误复用，因此必须要求所有路径都可用，**方向与性质：Forward（正向）+ Must Analysis（欠近似，meet 操作取交集）**

- 数据抽象（Domain）：程序中所有表达式集合 $E$ 的幂集 $2^E$，同样可用位向量表示
- 语义约束：记 $gen_B$ 为块 $B$ 中计算且之后未重定义其操作数的表达式集合，$kill_B$ 为程序中所有包含被 $B$ 重定义变量的表达式集合（注意形如 `x = x + 1` 的语句会立刻 kill 掉 `x + 1`，不在 $gen_B$ 中）

$$
OUT[B] = gen_B \cup (IN[B] - kill_B)
$$

- 控制流约束：因为是欠近似，所以

$$
IN[B] = \bigcap_{P \in \mathrm{pred}(B)} OUT[P]
$$

对应的算法为

```python
OUT[Entry] = ∅;                         # 边界条件：入口前未计算任何表达式
for (each basic block B \ Entry)
    OUT[B] = U;                         # 初始化为全集 U（全 1）
while (changes to any OUT occur) {
    for (each basic block B \ Entry) {
        IN[B]  = ⋂_{P ∈ pred(B)} OUT[P];
        OUT[B] = gen_B ∪ (IN[B] - kill_B);
    }
}
```

注意非 Entry 块初始化为全集 $U$ 而不是空集，因为控制流交汇取交集 $\cap$，若初始化为 $\emptyset$，循环回边会导致所有与之交汇的块被 $\emptyset$ 直接清空

以下是课件的手算示例

![image-20261217114806413](images/image-20261217114806413.png)

## Summary

| 维度 | Reaching Definitions | Live Variables | Available Expressions |
| --- | --- | --- | --- |
| Domain | $2^D$（定义集） | $2^V$（变量集） | $2^E$（表达式集） |
| Direction | Forward | Backward | Forward |
| May / Must | May | May | Must |
| Boundary | $OUT[\text{Entry}] = \emptyset$ | $IN[\text{Exit}] = \emptyset$ | $OUT[\text{Entry}] = \emptyset$ |
| Initialization | $OUT[B] = \emptyset$ | $IN[B] = \emptyset$ | $OUT[B] = U$ |
| Transfer | $OUT[B] = gen_B \cup (IN[B] - kill_B)$ | $IN[B] = use_B \cup (OUT[B] - def_B)$ | $OUT[B] = gen_B \cup (IN[B] - kill_B)$ |
| Meet ($\wedge$) | $\bigcup$ | $\bigcup$ | $\bigcap$ |

