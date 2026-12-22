# Ch5. Interprocedural Analysis

过程内分析（Intraprocedural Analysis）以单个函数为分析单位，只考虑该函数内部的控制流和数据流，不去深入分析被调用函数的内部实现

比如常量传播分析：

```c
void main() {
    int a = 10;
    int b = foo(a);
    int c = b + 2;
}
```

由于我们不关心 `foo` 的实现，所以进行一轮过程内分析后，$b,c = NAC$

然而，如果 `foo` return 的结果是一个常数（比如 `return a + 1`），那么 $b,c$ 的分析结果也应该是常数

由此引入过程间分析：它允许数据流跨越函数边界，考虑调用者（Caller）与被调用者（Callee）之间的信息传播。具体的，我们通过调用边（Call Edge）与返回边（Return Edge）进行跨函数的数据传递

## Call Graph

调用图（Call Graph）是从程序中每个调用点（Call Site, cs）指向其可能目标方法（Target Method / Callee）的有向边集合，用来表示程序中不同方法之间的调用关系

![image-20261217190026792](images/image-20261217190026792.png)

对于 Java 静态分析，根据效率的从高到低 / 精度的从低到高，依次有下面的构造方法

- CHA（Class Hierarchy Analysis，类层次结构分析）
- RTA（Rapid Type Analysis）
- VTA（Variable Type Analysis）
- Pointer Analysis（k-CFA，指针分析）

**接下来的讲解皆围绕 CHA**，之后的课中会讲解指针分析；其他两种略去

---

Ch2 提到，对于 Java Method Call，共有三种经典的类型

- `invokestatic` 调用编译期确定的静态方法
- `invokespecial` 调用编译期确定的构造 `<init>`、`private`、`super.xxx()` 方法
- `invokevirtual` / `invokeinterface` 调用运行期动态分派的普通实例方法（及接口方法）

前两者编译时确定，因此它的目标数量唯一；后者（虚调用）因为涉及多态，它的目标数量可能超过一，因此构建调用图的真正难点在于处理多态的 Virtual call

```java
class A {
    void foo() {}
}

class B extends A {
    void foo() {}
}

class C extends A {
    void foo() {}
}

A a = condition ? new B() : new C();

a.foo();		// 它调用的是 B 还是 C？
```

### Dispatch

对于下面的实例方法

```java
class C {
    T foo(P p, Q q, R r) { ... }
}
```

上述方法的签名 $m$ 为 `<C: T foo(P, Q, R)>`，无歧义时可写成 `C.foo(P, Q, R)` 其中：

- `C` 是类名
- `T` 是返回类型
- `(P, Q, R)` 是形参类型
  - 返回类型和形参类型共同组成一个方法的描述符
- `foo` 是方法名

对于某个形如 `o.foo()` 的调用点，记接收对象（$o$ 实际指向的对象）的类型 Receiver Object 为 $c$，方法签名为 $m$。运行时决定虚调用 `o.foo(...)` 执行哪个方法由 $c, m$ 共同决定，定义在运行时刻解析调用点所调用的目标方法的过程为**方法派发（Method Dispatch）**，记为

$$
Dispatch(c,m)=
\begin{cases}
m',&c\text{ 包含 } m'\\
Dispatch(c',m),&\text{otherwise}
\end{cases}
$$

其中 $c'$ 是 $c$ 的父类，$m'$ 是与 $m$ 具有相同方法名和 Descriptor 的非抽象方法

为了方便理解举个例子：

```java
class A {
    void foo() {}
}

class B extends A {}

class C extends B {
    void foo() {}
}

// A o = getObj();
// o.foo();
```

有：

- $Dispatch(A,A.foo())=A.foo()$，因为 $A$ 自己实现了 `foo`
- $Dispatch(B,A.foo())=A.foo()$，因为 $B$ 自己没有实现 `foo`，于是向父类 $A$ 查找
- $Dispatch(C,A.foo())=C.foo()$，因为 $C$ 自己实现了 `foo`

???+ question "为什么都是 $Dispatch(\_,A.foo())$？"

    因为 `m` 记录的是调用点上编译期能确定的方法签名，代码 `A o = getObj();` 声明写的是 $A$，所以就是 $A.foo()$；$c$ 才是编译器真正跑到 `o.foo()` 这一行时应该动态变化的类
    
    至于为什么要保留编译期确定的 $A$ 写成 $A.foo()$ 而不是直接写成 $foo()$，一方面这符合方法签名的完整格式 `<A: void foo()>`，另一方面也标明了静态分析枚举子类的起点（如 CHA 中从 `A` 开始遍历 `A` 及其所有子类）

## CHA

CHA（Class Hierarchy Analysis，类层次分析）是一种仅依赖类的继承结构和变量声明类型来确定可能调用目标的静态分析方法

考虑这样的语句

```java
A a = ...;
a.foo();
```

静态分析器可能无法知道 `a` 实际指向哪一个对象，因此 CHA 保守认为：声明类型为 A 的变量，可能指向 A 或 A 的任意直接、间接子类的对象（不管数据流、控制流之类）

因此我们定义 Resolve 算法

$$
Resolve(cs)=
\bigcup_{c'\in Subtypes(A)}
\{Dispatch(c',m)\}
$$

代码表示为

```asm
Resolve(cs):
        T = {}
        m = method signature at cs
        if cs is a static call:
            T = { m }
            
        if cs is a special call:
            c^m = class type of m
            T = { Dispatch(c^m, m) }        # not return {m}
            
        if cs is a virtual call:
            c = declared type of receiver variable at cs
            foreach c' that is a subclass of c or c itself:  # 含直接和间接子类
                add Dispatch(c', m) to T
                
        return T
```

---

我们以下面的模型为例描述 CHA Resolve 的过程

```java
class A {
    void foo() {}
}

class B extends A {}

class C extends B {
    void foo() {}
}

class D extends B {
    void foo() {}
}
```

对应的类继承树是

<div align="center">

```mermaid
flowchart BT
    A["<b>A</b><br/>foo()"]
    B["<b>B</b><br/>继承 A.foo()"]
    C["<b>C</b><br/>foo()"]
    D["<b>D</b><br/>foo()"]

    B --> A
    C --> B
    D --> B
```

</div>

依旧以 `A obj = ...; obj.foo()` 为例，CHA 解析的过程是

- 声明类型是 $A$，因此 $m = A.foo()$
- $A$ 及其所有直接、间接子类包括 $Subtypes(A) = \{A, B, C, D\}$
- 因此我们把 $Subtypes(A)$ 的元素依次作为 $c$ 带入 $Dispatch(c, m)$ 去计算，最终 Resolve 去重的结果为 $\{A.foo(), C.foo(), D.foo()\}$

## Call Graph Construction

Resolve 算法以一种非常暴力的方式解析单个调用点，我们依旧需要一个算法去构建整个程序的 Call Graph，并且得到所有的可抵达方法 Reachable Methods

依旧采用 Worklist 优化，大致流程为

- 从入口方法开始分析（通常为 main 方法）
- 对于每个可达的方法 $m$ ，通过 CHA 解析 $m$ 中的每个调用点 $cs$ 的目标方法，即 $Resolve(cs)$
- 对解析出的每个目标方法 $m' ∈ Resolve(cs)$，将调用边 $cs → m'$ 加入 $CG$，并将 $m'$ 加入 Worklist 作为待处理的可达方法
- 重复上述过程直到 Worklist 为空，最终返回 $CG$

???+ warning "关于 Resolver 算法的二次提醒"

    - invokestatic 直接在编译期确定唯一目标，因此不需要再使用 Dispatch
    - `if (...)` 之类的控制流一定会被认为“可能跳转”，因此 if 内的调用点也要解析

```asm
BuildCallGraph(m_entry) {
    Worklist = {m_entry};               # 待处理的方法
    CG = ∅;                             # Call Graph
    RM = ∅;                             # Reachable Methods

    while (Worklist ≠ ∅) {
        Pick and remove m from Worklist;

        if (m ∉ RM) {
            RM = RM ∪ {m};

            for (each call site cs in m) {
                T = Resolve(cs);

                for (each target method m' ∈ T) {
                    CG = CG ∪ {cs → m'};
                    Worklist = Worklist ∪ {m'};
                }
            }
        }
    }

    return CG;
}
```

我们依旧举个例子

```java
class A {
    static void main() {
        A.foo();		// cs1 
    }
    
    static void foo() {
        A a = new A();
        a.bar();        // cs2
    }
    
    void bar() {
        C c = new C();
        c.bar();        // cs3
    }
}

class B extends A {
    void bar() { }
}

class C extends A {
    void bar() {
        if (...) {
            A.foo();     // cs4
        }
    }
    
    void m() { }
}
```

手算的做法步骤是：

- 调用点标号，分析类继承关系
  - $Subtypes(A) = \{A, B, C\}$、$Subtypes(B) = \{B\}$、$Subtypes(C) = \{C\}$
- 因为是手算，可以提前计算好每个调用点的调用类型和 Resolve 结果

| Call Site | 所属方法 | 调用语句  | 调用类型 |
| --------- | -------- | --------- | -------- |
| cs1       | A.main() | `A.foo()` | Static   |
| cs2       | A.foo()  | `a.bar()` | Virtual  |
| cs3       | A.bar()  | `c.bar()` | Virtual  |
| cs4       | C.bar()  | `A.foo()` | Static   |

**cs1：** Static Call，直接得到目标方法

$$
Resolve(cs_1)=\{A.foo()\}
$$

**cs2：** Virtual Call，Receiver 的声明类型为 A，因此枚举 $Subtypes(A)$

$$
\begin{aligned}
Dispatch(A,A.bar())&=A.bar()\\
Dispatch(B,A.bar())&=B.bar()\\
Dispatch(C,A.bar())&=C.bar()
\end{aligned}
$$

因此：

$$
Resolve(cs_2)=\{A.bar(),B.bar(),C.bar()\}
$$

**cs3：** Virtual Call，Receiver 的声明类型为 C。

$$
Dispatch(C,C.bar())=C.bar()
$$

因此：

$$
Resolve(cs_3)=\{C.bar()\}
$$

**cs4：** Static Call，直接得到目标方法。

$$
Resolve(cs_4)=\{A.foo()\}
$$

最终得到 Resolve 结果表（略）

- 初始化：

    $$
    \begin{aligned}
    Worklist&=\{A.main()\}\\
    CG&=\varnothing\\
    RM&=\varnothing
    \end{aligned}
    $$

然后进行 Worklist 算法，按照 FIFO 顺序取出方法并去重

| Step | 取出的方法          | 新增 CG 边                | Worklist（更新后）  |
| ---- | ------------------- | ------------------------- | ------------------- |
| 0    | —                   | —                         | A.main              |
| 1    | A.main              | cs1 → A.foo               | A.foo               |
| 2    | A.foo               | cs2 → A.bar, B.bar, C.bar | A.bar, B.bar, C.bar |
| 3    | A.bar               | cs3 → C.bar               | B.bar, C.bar        |
| 4    | B.bar               | 无                        | C.bar               |
| 5    | C.bar               | cs4 → A.foo               | A.foo               |
| 6    | A.foo（已在 RM 中） | 无                        | ∅                   |

最后得到的 Call Graph 为

$$
CG=
\left\{
\begin{aligned}
&cs_1\rightarrow A.foo(),\\
&cs_2\rightarrow A.bar(),\\
&cs_2\rightarrow B.bar(),\\
&cs_2\rightarrow C.bar(),\\
&cs_3\rightarrow C.bar(),\\
&cs_4\rightarrow A.foo()
\end{aligned}
\right\}
$$

可达方法 RM 为

$$
RM=
\left\{
\begin{aligned}
&A.main(),A.foo(),\\
&A.bar(),B.bar(),C.bar()
\end{aligned}
\right\}
$$

顺便绘制完整的 Call Graph：

<div align="center">

```mermaid
flowchart TD
    A_main("A.main()")
    A_foo("A.foo()")
    A_bar("A.bar()")
    B_bar("B.bar()")
    C_bar("C.bar()")

    A_main -->|"cs1"| A_foo
    A_foo -->|"cs2"| A_bar
    A_foo -->|"cs2"| B_bar
    A_foo -->|"cs2"| C_bar
    A_bar -->|"cs3"| C_bar
    C_bar -->|"cs4"| A_foo

    classDef nodeStyle stroke:#3d9986,stroke-width:1.5px,color:#ffffff
    class A_main,A_foo,A_bar,B_bar,C_bar nodeStyle

    linkStyle 0,1,2,3,4 stroke:#6c7d96,stroke-width:2px
    linkStyle 5 stroke:#d9822b,stroke-width:2px,color:#d9822b

```

</div>

最后我们会发现存在一个不可达的方法（Unreachable Method） `C.m()` ，那么这个方法中的代码就是死代码（Dead Code）

## ICFG

现在我们可以完整的分析过程间控制流了，它包含：

- CFG Edges
- 调用边（Call Edges）以及对应的返回边（Return Edges）

我们称之为过程间控制流图（Interprocedural Control Flow Graph，ICFG）

![icfg-eg](images/icfg-eg.5d2f836d.png)

注意到我们依旧保留了 CFG Edges 中，从调用点到返回点的边（Call-to-return Edges），因为有一些信息没必要进入方法体内部，而可以直接从外部传递。这些边为子过程不需要用到的外部状态提供了一条传播的捷径

### Interprocedural Data-Flow Analysis

有了完整的 ICFG，我们可以对完整的程序进行数据流分析了

在之前的过程内数据流分析中，我们只有 Node Transfer Function：

$$
OUT[n]=F_n(IN[n])
$$
现在我们需要引入 Edge Transfer Function，记为 $G_{p,n}$
$$
IN[n]=\sqcap_{p\in pred(n)}
G_{p,n}(OUT[p])
$$

将过程内与过程间数据流分析做对比：

| 维度     | Intraprocedural | Interprocedural                 |
| -------- | --------------- | ------------------------------- |
| 程序表示 | CFG             | ICFG = CFGs + Call/Return Edges |
| 转移函数 | Node Transfer   | Node Transfer + Edge Transfer   |

### Interprocedural Constant Propagation

以过程间常量传播为例，完整的 Node Transfer 与 Edge Transfer 规则如下：

- Node Transfer
  - **Call Node**：恒等函数（Identity），直接将 $IN$ 传递到 $OUT$，不在此处将左值变量设为 $NAC$，而是交给 Edge Transfer 处理
  - **Other Nodes**：与过程内常量传播完全相同
- Edge Transfer
  - **Normal Edge**：恒等函数（Identity），原样传递
  - **Call Edge**：传递实参值给被调方法的形参（如 $x = val(a)$）
  - **Return Edge**：传递被调方法的返回值给调用点的左值变量（如 $b = val(y)$）
  - **Call-to-return Edge**：Kill 掉调用点的左值变量（LHS），将其余局部变量原样传递给返回点

---

以下面的代码为例：

```java
static void main() {
    int a, b, c;
    a = 6;
    b = addOne(a);
    c = b - 3;
    b = ten();
    c = a * b;
}

static int addOne(int x) {
    int y = x + 1;
    return y;
}

static int ten() {
    return 10;
}
```

分析流程的关键点：

1. 执行 `b = addOne(a)` 时：
   - **Call Edge** 将实参 $a=6$ 传入 `addOne`，得到 $x=6 \rightarrow y=7$
   - **Return Edge** 将返回值 $y=7$ 赋给左值，传回 $b=7$
   - **Call-to-return Edge** 直接将局部变量 $a=6$ 传给下一句 `c = b - 3`；两者在 `c = b - 3` 处汇合得到 $\{a=6, b=7\}$，进而算出 $c=4$
2. 执行 `b = ten()` 时：
   - **Return Edge** 从 `ten()` 传回新值 $b=10$
   - **Call-to-return Edge** 必须 **kill 掉旧的 $b=7$**，只将 $\{a=6, c=4\}$ 传给 `c = a * b`，最终汇合得到 $\{a=6, b=10, c=4\}$，算出 $c=60$

???+ warning "为什么 Call-to-return Edge 必须 Kill 左值变量？"

    在 `b = ten()` 处，旧状态中已经存在 $b=7$。如果 Call-to-return Edge 不 kill 掉 $b$，就会把旧值 $b=7$ 直接传到 `c = a * b` 的 $IN$，与 Return Edge 传回的新值 $b=10$ 做 Meet：
    
    $$
    7 \sqcap 10 = NAC
    $$
    
    从而导致 $b$ 被自己的旧值污染成 $NAC$
