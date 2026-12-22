# Ch6. Pointer Analysis - Introduction

我们从数据流分析逐渐过渡到指针分析

## From CHA to PA

CHA 仅利用类的继承关系和变量的声明类型暴力分析，并不分析变量实际上指向什么对象。所以它不够精确，会引入实际上不会被执行的调用目标

比如

```java
interface Number { int get(); }
class Zero implements Number { public int get() { return 0; } }
class One  implements Number { public int get() { return 1; } }
class Two  implements Number { public int get() { return 2; } }

void foo() {
    Number n = new One();
    int x = n.get();
}
```

$n$ 一定指向 `new One()`，然而分析调用点 `n.get()` 时，CHA 只看声明类型 Number 的继承树，得到

$$
Resolve(cs)=
\{Zero.get(),One.get(),Two.get()\}
$$

显然得到了两个不会被执行的目标，后续若进行过程间常量传播分析，精度会下降（$x$ 被理解为了 NAC 而不是 1）

因此我们需要引入指针分析来分析实际的指向关系：**Pointer Analysis 是一种用于计算指针可能指向哪些内存位置的静态分析技术**。输入为 Program，输出为程序中的指向关系

> 对于 Java 程序，对象引用就可以视为指针，即分析：一个变量或者对象字段可能指向哪些对象

我们使用 $pt(p)$ 表示指针 $p$ 的 Points-to Set（指向集合），比如

```java
A a = new A();    // o1
A b = a;          // 复制引用 only，所以不是新的对象 o2
A c = new A();    // o3
```

得到 $pt(a) = \{o_1\},\; pt(b) = \{o_1\},\; pt(c) = \{o_3\}$

指针分析是典型的 May-Analysis，因为它不能漏掉运行时指向的对象，因此维护的是一个指针可能指向哪些对象，比如

```JAVA
A a;

if (cond) {
    a = new A();    // o1
} else {
    a = new A();    // o2
}
```

对应的 $pt(a)=\{o_1,o_2\}$

---

指针分析也包含 Method Call，比如

```java
void foo() {
    A a = new A();    // o1
    B x = new B();    // o2
    a.setB(x);        // 这里同时包含了 Receiver 传递和 Argument 传递
                      // 其中调用者中的 a 被传递给被调用方法中的 this
                      // 调用者中的实参 x 被传递给被调用方法中的形参 b
    B y = a.getB();
}

class A {
    B b;

    void setB(B b) {
        this.b = b;
    }

    B getB() {
        return this.b;
    }
}
```

在分析时，不仅需要考虑变量指向对象，还需要考虑对象的字段指向其他对象

| 语句            | Update Points-to Set                          |
| --------------- | --------------------------------------------- |
| `a = new A()`   | $pt(a)=\{o_1\}$                               |
| `x = new B()`   | $pt(x)=\{o_2\}$                               |
| `a.setB(x)`     | $pt(setB.this)=\{o_1\}$，$pt(setB.b)=\{o_2\}$ |
| `this.b = b`    | $pt(o_1.b)=\{o_2\}$                           |
| `a.getB()`      | $pt(getB.this)=\{o_1\}$                       |
| `return this.b` | $pt(y)=\{o_2\}$                               |

## PA vs Alias Analysis

和 PA 类似的，有一个 Alias Analysis（别名分析）。前者分析一个指针可能指向哪些对象，后者分析两个指针是否可能指向同一个对象（同一块内存区域）

别名分析也是 May Analysis 的，换句话说：

$$
MayAlias(p,q)
\iff pt(p)\cap pt(q)\ne\varnothing
$$

只要交集非空，就可能存在别名

## Key Factors of PA

影响指针分析精度与效率的因素大概有四个维度

### Heap Abstraction

考虑一个涉及循环/递归的代码

```java
while (condition) {
    A a = new A();
}
```

由于循环与递归的存在，静态分析阶段通常无法为对象数量确定一个有限的上界，因为它的执行次数不固定。如果我们尝试为每一个运行时对象都建立一个独立的 Points-to Relation，那么状态空间可能会爆炸

因此我们需要堆抽象，将数量可能无界的具体对象抽象为有限数量的抽象对象

对于这门课的选择，我们将每一个对象分配点（Allocation Site）对应一个抽象对象，该分配点在运行时创建的所有具体对象都由这个抽象对象 $o_1$ 表示

$$
pt(a)=\{o_1\}
$$

Allocation-site Abstraction 只对相同分配点创建的对象合并

```java
1  A a = new A();
2  A b = new A();		// 即使对象类型完全相同也不能和上一条的对象合并
3  A c = a;				// 引用复制不需要创建新的抽象对象
```

堆抽象存在精度损失

```java
A create() {
    return new A();    // o1
}

A a = create();
A b = create();
```

堆抽象下 $pt(a)=pt(b)=\{o_1\}$，但实际上 $a,b$ 属于两个不同的对象

### Context Sensitivity

上下文敏感性旨在判断，是否需要区分同一个方法的不同调用上下文

```java
A identity(A p) {
    return p;
}

void main() {
    A a = new A();       // o1
    A b = new A();       // o2

    A x = identity(a);  // cs1
    A y = identity(b);  // cs2
}
```

如果上下文不敏感的话，$pt(x)=pt(y)=\{o_1,o_2\}$，因为此时两个实参 $a,b$ 都传播给同一个形参 $p$，没有根据上下文进行额外的区分，而 $pt(p)=pt(a)\cup pt(b)=\{o_1,o_2\}$

引入上下文敏感后，我们可以使用 Call Site 作为上下文

$$
pt(cs_1:p)=\{o_1\},\; pt(cs_2:p)=\{o_2\}
$$

这样我们就可以区分 $pt(x)=\{o_1\},\; pt(y)=\{o_2\}$ 了

### Flow Sensitivity

之前所提到的所有数据流分析，都是 Flow-Sensitive 的，因为它们在每一个程序点维护不同的分析状态（比如 IN/OUT）

对于流敏感的指针分析，指向集合可以表示为 $pt_n(p)$，表示在程序点 $n$，指针 $p$ 可能指向的对象；相对的，流不敏感分析只把程序看作语句的集合，只维护一份全局的 Points-to Relations $pt(p)$

比如

```java
1  c = new C();		// pt(c) = {o1}
2  c.f = "x";       // pt(c) = {o1}    pt(o1.f) = x
3  s = c.f;         // pt(c) = {o1}    pt(o1.f) = x    pt(s) = x
4  c.f = "y";       // pt(c) = {o1}    pt(o1.f) = y    pt(s) = x
```

如果我们进行流不敏感分析的话，把所有的赋值都直接纳入计算 $pt(o_1.f)=\{\text{"x"},\text{"y"}\}$，因此 $pt(s)=\{\text{"x"},\text{"y"}\}$。显然精度是下降的，但是速度很快

**这门课选择 Flow-insensitive Analysis**，因为

- Flow-insensitive 的开销显著更小（不需要维护每个程序点的 Points-to Set）
- 能以显著更小的代价获取足够量的指向关系
- 常见的模型 Points-to Set 只增不减（以这门课为准）

### Analysis Scope

指针分析应该计算程序中所有指针的指向关系，还是只计算当前任务所需要的指向关系。Demand-driven 只分析可能对目标查询产生影响的变量及其依赖关系，分析量小，但是找出这部分影响代码需要额外的分析

这门课采用 Whole-program Analysis，即分析整个程序

## Statements about Pointer

既然我们选择了流不敏感分析，那么 if-else 之类的语句就不重要了（统一 May-Analysis）

现在我们只需要关注可能改变指向关系的语句。先从 Pointer 的类型开始分析：大致可以区分为“变量 + 实例字段”两类

| Pointer 类型 (in Java)              | 代码形式   | 分析中的表示 |
| ----------------------------------- | ---------- | ------------ |
| Local Variable                      | `x`        | $x$          |
| Static Field（可以看作全局变量）    | `C.f`      | $C.f$        |
| Instance Field                      | `x.f`      | $o_i.f$      |
| Array Element（可以规约为实例字段） | `array[i]` | $o_i.arr$    |

特别的，我们将数组的所有元素抽象成一个特殊字段 arr，而忽略数组下标，比如

```java
String[] array = new String[10];

array[0] = "x";
array[1] = "y";

String s = array[0];
```

就可以等价为

```java
array = new String[];

array.arr = "x";
array.arr = "y";

s = array.arr;
```

因此 $pt(s)=\{\text{"x"},\text{"y"}\}$。同样的，忽略下标的数组抽象会引入精度损失

---

有哪些语句会影响 Pointer？我们分为五类语句

| Kind   | Statement         | 含义         |
| ------ | ----------------- | ------------ |
| New    | `x = new T()`     | 创建对象     |
| Assign | `x = y`           | 复制引用     |
| Store  | `x.f = y`         | 写入对象字段 |
| Load   | `y = x.f`         | 读取对象字段 |
| Call   | `r = x.k(a, ...)` | 方法调用     |

即使是更复杂的语句，我们也可以通过转化为若干条 3AC，归约到上面五种类型
