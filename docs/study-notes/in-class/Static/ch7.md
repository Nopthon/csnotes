# Ch7. Pointer Analysis - Foundations

我们已经了解了指针分析的 What & Why，并且简单构造了抽象

这一讲主要分析的是 How，即如何形式化的描述指针分析，并进一步设计求解 Points-to Set 的算法

## Rules

在进行指针分析之前，我们需要设计数学模型：

- $V$ ~ Variables，变量集合
- $F$ ~ Fields，字段集合
- $O$ ~ Objects，抽象对象集合（进行了堆抽象）

比如

```java
class A {
    A f;
    A g;
}

void main() {
    A x = new A();    // o1
    A y = new A();    // o2
    A z = x;
    x.f = y;
}
```

$$
V=\{x,y,z\}
\\
F=\{f,g\}
\\
O=\{o_1,o_2\}
$$

为了描述不同分配点下各自的字段，我们用笛卡尔积表示抽象对象的实例字段

$$
o_i.f\in O\times F
$$

最终，我们可以完整的表示 Pointer 集合

$$
Pointer = \underbrace{V\vphantom{(}}_{\text{Variables}} \cup \underbrace{(O \times F)}_{\text{Instance Fields}}
$$

<div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 390" style="width: 100%; max-width: 680px; height: auto; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;">
  <rect x="10" y="10" width="660" height="370" rx="18" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="2"/>
  <text x="340" y="52" text-anchor="middle" fill="currentColor" font-size="28" font-weight="500">Pointer</text>
  <rect x="34" y="76" width="224" height="278" rx="16" fill="#3b63f5" fill-opacity="0.06" stroke="#3b63f5" stroke-width="2"/>
  <text x="146" y="118" text-anchor="middle" fill="#3b63f5" font-size="26" font-weight="500">V</text>
  <g fill="#3b63f5" fill-opacity="0.1" stroke="#3b63f5" stroke-opacity="0.7" stroke-width="1.8">
    <rect x="78" y="144" width="136" height="50" rx="10"/>
    <rect x="78" y="210" width="136" height="50" rx="10"/>
    <rect x="78" y="276" width="136" height="50" rx="10"/>
  </g>
  <g fill="currentColor" font-size="24" text-anchor="middle">
    <text x="146" y="177">x</text>
    <text x="146" y="243">y</text>
    <text x="146" y="309">z</text>
  </g>
  <rect x="280" y="76" width="366" height="278" rx="16" fill="#2d8f82" fill-opacity="0.06" stroke="#2d8f82" stroke-width="2"/>
  <text x="463" y="118" text-anchor="middle" fill="#2d8f82" font-size="26" font-weight="500">O × F</text>
  <g fill="#2d8f82" fill-opacity="0.1" stroke="#2d8f82" stroke-opacity="0.7" stroke-width="1.8">
    <rect x="304" y="150" width="146" height="72" rx="10"/>
    <rect x="476" y="150" width="146" height="72" rx="10"/>
    <rect x="304" y="244" width="146" height="72" rx="10"/>
    <rect x="476" y="244" width="146" height="72" rx="10"/>
  </g>
  <g fill="currentColor" font-size="24" text-anchor="middle">
    <text x="377" y="194">o<tspan dy="5" font-size="16">1</tspan><tspan dy="-5">.f</tspan></text>
    <text x="549" y="194">o<tspan dy="5" font-size="16">1</tspan><tspan dy="-5">.g</tspan></text>
    <text x="377" y="288">o<tspan dy="5" font-size="16">2</tspan><tspan dy="-5">.f</tspan></text>
    <text x="549" y="288">o<tspan dy="5" font-size="16">2</tspan><tspan dy="-5">.g</tspan></text>
  </g>
</svg>
</div>

---

接下来是 Points-to Relations，由于一个指针可能指向的对象有多个，因此我们引入幂集（即抽象对象集合 $O$，及其所有子集的集合，包括空集）

$$
\mathcal P(O)=\{S\mid S\subseteq O\}
$$

对应的定义为

$$
pt:Pointer\to\mathcal P(O)
$$

说白了就是 Pointer -> Points-to Set 的映射关系可能是一对多的

---

回顾五类涉及指针的语句

| Kind   | Statement         | 含义         |
| ------ | ----------------- | ------------ |
| New    | `x = new T()`     | 创建对象     |
| Assign | `x = y`           | 复制引用     |
| Store  | `x.f = y`         | 写入对象字段 |
| Load   | `y = x.f`         | 读取对象字段 |
| Call   | `r = x.k(a, ...)` | 方法调用     |

我们先假设整个程序只有一个方法，不考虑 Call

???+ tip "我们使用 Inference Rules 描述语句对 Points-to Relations 的影响"

    $$
    \frac{\text{Premises}}{\text{Conclusion}}
    $$
    
    即：如果横线上方的所有前提条件 Premises 成立，则下面的结果 Conclusion 可推导。即逻辑蕴含

- New 语句 `x = new T();`

其推导规则为

$$
\frac{}{o_i\in pt(x)}
$$

无条件得到结论

更新为 $pt(x)\gets pt(x)\cup\{o_i\}$

- Assign 语句 `x = y;`

其推导规则为

$$
\frac{o_i\in pt(y)}
{o_i\in pt(x)}
$$

对于 $y$ 可能指向的任意抽象对象 $o_i$，$x$ 也可能指向该对象，即 $pt(y)\subseteq pt(x)$

更新为 $pt(x)\gets pt(x)\cup pt(y)$

- Store 语句 `x.f = y`

其推导规则为

$$
\frac{o_i\in pt(x),\quad o_j\in pt(y)}
{o_j\in pt(o_i.f)}
$$

相当于 $\forall o_i\in pt(x),\; pt(y)\subseteq pt(o_i.f)$，我们找到 $x$ 可能指向的所有对象，然后把 $y$ 的指向信息传播给这些对象的字段

更新为 $\forall o_i\in pt(x),\;
pt(o_i.f)\gets pt(o_i.f)\cup pt(y)$

??? example "例如"

    如果
    
    $$
    pt(x)=\{o_1,o_2\},\quad pt(y)=\{o_3,o_4\}
    $$
    
    那么 `x.f = y` 分别更新：
    
    $$
    \begin{aligned}
    pt(o_1.f)&\gets pt(o_1.f)\cup\{o_3,o_4\}\\
    pt(o_2.f)&\gets pt(o_2.f)\cup\{o_3,o_4\}
    \end{aligned}
    $$

- Load 语句 `y = x.f`

其推导规则为

$$
\dfrac{o_i\in pt(x),\,o_j\in pt(o_i.f)}{o_j\in pt(y)}
$$

相当于 $\forall o_i\in pt(x):pt(o_i.f)\subseteq pt(y)$，我们找到 $x$ 可能指向的所有对象，读取字段 $f$，然后全部合并给 $y$

更新为 $\forall o_i\in pt(x),\;
pt(y)\gets pt(y)\cup pt(o_i.f)$

??? example "例如"

    如果
    
    $$
    \begin{aligned}
    pt(x)&=\{o_1,o_2\}\\
    pt(o_1.f)&=\{o_3\}\\
    pt(o_2.f)&=\{o_4,o_5\}
    \end{aligned}
    $$
    
    那么 `y = x.f` 更新：
    
    $$
    \begin{aligned}
    pt(y)&\gets pt(y)\cup pt(o_1.f)\cup pt(o_2.f)\\
    &=pt(y)\cup\{o_3,o_4,o_5\}
    \end{aligned}
    $$

???+ success "如果你看迷糊了"

    Assign / Store / Load 都是把等号右侧（展开后所有指针）指向的对象，全部加到等号左侧（展开后每一个指针）的指向集合
    
    没那么高级

## Pointer Flow Graph

类比 CFG，我们引入 PFG

刚刚的总结中我们已经发现了，所有的传播规则都可以表示为

$$
pt(dst)\gets pt(dst)\cup pt(src)
$$

的形式。因此，我们可以将所有 Pointer 抽象为图中的节点，将 Points-to Information 的传播关系抽象为有向边，开始建图。这就是 PFG 图

我们将 PFG 符号表示为 $PFG=(N,E)$，其中 $N=Pointer=V\cup(O\times F)$ 表示点，$E\subseteq N\times N$ 表示边

对于任意的一条边 $x\to y$，表示指向包含约束 $pt(x)\subseteq pt(y)$（不是指针）

???+ warning "Point-to Graph 才是描述 Pointer 指向哪些 Object 的，PFG 描述的是 Pointer 之间的信息传播关系"

    换句话说 PFG 的节点只可能是 Pointer 不可能是 Object

---

PFG Edge Construction 是非常明确的：

- New 语句 `x = new T();`，更新为 $pt(x)\gets pt(x)\cup\{o_i\}$

对应到 PFG 新增一个点 $x$（准确来说是初始化节点的指向信息，因为节点 $N=Pointer$ 是确定的）

- Assign 语句 `x = y;`，更新为 $pt(x)\gets pt(x)\cup pt(y)$

对应到 PFG 新增一条边 $y\to x$

- Store 语句 `x.f = y`，更新为 $\forall o_i\in pt(x),\;
    pt(o_i.f)\gets pt(o_i.f)\cup pt(y)$

对应到 $x$ 的所有对象 $o_i$ 都新增一条边 $y\to o_i.f$

- Load 语句 `y = x.f`，更新为 $\forall o_i\in pt(x),\;
    pt(y)\gets pt(y)\cup pt(o_i.f)$

对应到 $x$ 的所有对象 $o_i$ 都新增一条边 $o_i.f \to y$

## Dynamic Construction of PFG

注意到 Store / Load 的传播关系必须依赖当前已经获得的 Points-to Set，这就体现出了 PFG 和 CFG 的一个区别：

- CFG 的结构可以在数据流分析前确定
- PFG 的结构需要随着指针分析的进行同步确定
    - 所以有这样的关系

<div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" style="width: 100%; max-width: 600px; height: auto; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;">
  <defs>
    <marker id="arrow-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#4f74ff"/>
    </marker>
    <marker id="arrow-teal" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#2d8f82"/>
    </marker>
  </defs>
  <rect x="30" y="65" width="180" height="90" rx="14" fill="#3b63f5" fill-opacity="0.07" stroke="#4f74ff" stroke-width="2"/>
  <text x="120" y="106" text-anchor="middle" fill="currentColor" font-size="22" font-weight="500">Points-to Sets</text>
  <text x="120" y="132" text-anchor="middle" fill="currentColor" fill-opacity="0.7" font-size="14">指向集</text>
  <rect x="390" y="65" width="180" height="90" rx="14" fill="#2d8f82" fill-opacity="0.07" stroke="#2d8f82" stroke-width="2"/>
  <text x="480" y="106" text-anchor="middle" fill="currentColor" font-size="22" font-weight="500">PFG</text>
  <text x="480" y="132" text-anchor="middle" fill="currentColor" fill-opacity="0.7" font-size="14">传播图</text>
  <path d="M 120 65 L 120 42 Q 120 34 128 34 L 472 34 Q 480 34 480 42 L 480 58" fill="none" stroke="#4f74ff" stroke-width="2.2" marker-end="url(#arrow-blue)"/>
  <text x="300" y="24" text-anchor="middle" fill="#4f74ff" font-size="16" font-weight="500">发现新边</text>
  <path d="M 480 155 L 480 178 Q 480 186 472 186 L 128 186 Q 120 186 120 178 L 120 162" fill="none" stroke="#2d8f82" stroke-width="2.2" marker-end="url(#arrow-teal)"/>
  <text x="300" y="209" text-anchor="middle" fill="#2d8f82" font-size="16" font-weight="500">传播指向集</text>
</svg>
</div>

直到二者均不再发生变化，达到 Fixed Point，分析才可能是完成的

## Algorithm for PA

接下来到了最核心的部分：借助 Worklist 进行优化，我们先直接给出完整的指针分析算法，并在接下来的讲解中对每一步进行详细的分析

```java
Solve(m_entry) {
    WL = [];
    PFG = ∅;
    CG = ∅;
    RM = ∅;
    S = ∅;

    for (each pointer p ∈ Pointer)
        pt(p) = ∅;

    AddReachable(m_entry);

    while (WL ≠ ∅) {
        Pick and remove ⟨n, pts⟩ from WL;

        Δ = pts - pt(n);
        Propagate(n, Δ);

        if (n represents a variable x) {
            for (each o_i ∈ Δ) {

                # Store
                for (each x.f = y ∈ S)
                    AddEdge(y, o_i.f);

                # Load
                for (each y = x.f ∈ S)
                    AddEdge(o_i.f, y);

                # Call
                ProcessCall(x, o_i);
            }
        }
    }

    return (pt, CG);
}
```

