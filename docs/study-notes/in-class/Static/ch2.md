# Ch2. Intermediate Representation

程序的中间表示（IR）是编译器前端在词法、语法、语义分析的基础上生成的、介于源代码与目标代码之间的代码层。它通常与源语言无关，以便后端优化和代码生成复用

![compiler](images/compiler.568f088c.jpg)

静态分析的工作就位于 IR 这一层，既可以进行 Bug 相关的分析，又可以进行机器无关优化

???+ question "Why not AST?"

    有这么一段代码 `do i = i + 1; while (a[i] < v);`，在 AST 上，它的表现为
    
    ```
         do-while
         /      \
       body      <
        |       / \
      assign  [ ]  v
      /   \   / \
     i     + a   i
          /   \
         i     1
    ```
    
    而对于三地址形式的 IR，它的指令内容如下
    
    ```asm
    i = i + 1
    t1 = a[i]
    if t1 < v goto 1
    ```
    
    后者语言无关，表示紧凑统一，并且通过 `goto` 语句**显式包含了控制流信息**，因此我们采用 IR 作为静态分析的样本

## 3AC

最常用的 IR 表示为三地址码：

$$
a = x \text{ op } y
$$

每条 3AC 指令里最多出现 3 个地址（包括变量名、常量名、Label 等），常见的 3AC 形式包括

```asm
x = y binary_op z
x = unary_op y
x = y
goto L
if x goto L
if x relational_op y goto L
```

### Examples

这里给出一些 Java -> 3AC 的转换例，主要对于课程实验更有帮助，理论学习可以简单略过

#### Do-while

Java 源码：

```java
int[] arr = new int[10];
int i = 0;
do {
    i = i + 1;
} while (arr[i] < 10);
```

对应的 3AC 码

```java
int %intconst0, i, %intconst1, temp$4;
int[] arr;
[0@L4] %intconst0 = 10;						// 第 0 条 IR 指令，对应 Java 源码的第 4 行
											// Tai-e 将常量也统一赋给临时变量
[1@L4] arr = newarray int[%intconst0];
[2@L5] i = 0;
[3@L6] nop;									// No Operation，主要用于 goto 语句作为锚点
[4@L7] %intconst1 = 1;
[5@L7] i = i + %intconst1;
[6@L7] nop;
[7@L8] temp$4 = arr[i];
[8@L8] if (temp$4 < %intconst0) goto 3;
[9@L8] goto 10;
[10@L8] nop;
[11@L8] return;
```

#### Method Call

Java 源码：

```java
MethodCall3AC mc = new MethodCall3AC();
String result = mc.foo("hello", "world");
```

对应的 3AC 码

```java
[0@L9] temp$0 = new nju.sa.examples.MethodCall3AC;
[1@L9] invokespecial temp$0.<nju.sa.examples.MethodCall3AC: void <init>()>();
[2@L9] mc = temp$0;
[3@L10] %stringconst0 = "hello";
[4@L10] %stringconst1 = "world";
[5@L10] temp$1 = invokevirtual mc.<nju.sa.examples.MethodCall3AC:
java.lang.String foo(java.lang.String,java.lang.String)>(%stringconst0,
                                                         %stringconst1);
[6@L10] result = temp$1;
[7@L10] return;
```

注意到：

- new 一个对象会先单纯的开辟空间，然后 `invokespecial` 负责调用构造函数初始化对象
- Method Signature 的格式为 `<类全限定名: 返回值类型 方法名(参数1类型, 参数2类型, ...)>`
- JVM 有四种经典的方法调用指令
  - `invokestatic` 调用编译期确定的静态方法
  - `invokespecial` 调用编译期确定的构造 `<init>`、`private`、`super.xxx()` 方法
  - `invokevirtual` 调用运行期动态分派的绝大多数普通实例方法
  - `invokeinterface` 调用运行期动态分派的接口方法

#### Class

Java 源码：

```java
public class Class3AC {
    public static double pi = 3.14;
    public static void main(String[] args) { }
}
```

对应的 3AC 码

```java
public class nju.sa.examples.Class3AC extends java.lang.Object {
    public static double pi;
	
    // 自动生成的实例构造方法
    public void <init>() {
        [0@L2] invokespecial %this.<java.lang.Object: void <init>()>();
        [1@L2] return;
    }

    public static void main(java.lang.String[] r0) {
        [0@L6] return;
    }
	
    // 类静态初始化方法
    static void <clinit>() {
        double %doubleconst0;
        [0@L3] %doubleconst0 = 3.14;
        [1@L3] <nju.sa.examples.Class3AC: double pi> = %doubleconst0;
        [2@L3] return;
    }
}
```

## SSA

现代编译器几乎都采用静态单赋值（Static Single Assignment, SSA），即：在静态代码里，每个变量只能被赋值（定义）恰好一次。每次遇到赋值，就给左边起一个全新的带下标名字，并把新名字传给后面用到它的语句

如果遇到 if-else 分支汇合，则需要借助 φ-function 进行合并操作，效果大概是：

$$
x_3 = \phi(x_1, x_2) = \begin{cases}
x_1, & \text{if true}\\
x_2, & \text{otherwise}
\end{cases}
$$

```c
if (e)
    x₀ = 0;
else
    x₁ = 1;
x₂ = φ(x₀, x₁);   // 如果从 true 分支来就取 x₀，否则取 x₁
y = x₂ + 7;
```

SSA 的优点是：将控制流信息间接编码进了唯一的变量名里，并且 Def-Use 关系（链）非常明确

缺点是会引入大量的变量名和 φ 函数，并且需要通过额外的指令消除 φ 函数

## Control Flow Analysis

控制流分析的核心是：将 3AC 指令序列转换为控制流图 CFG

![image-20261216224732294](images/image-20261216224732294.png)

CFG 的节点通常不是单条指令，我们定义满足以下两个条件的最长连续 3AC 指令序列为基本块（Basic Block, BB）

1. 单入口：控制流只能从第一条指令进入
2. 单出口：控制流只能从最后一条指令离开

简单来说，基本块内部的控制流是顺序执行的，不会在中间跳入/跳出

### Find BBs

如何从 3AC 中切分基本块？我们需要先找出每个基本块的首条指令 Leader：

- 程序的第 1 条指令是 Leader
- 任何跳转指令的目标指令（Target）是 Leader
- 任何跳转指令紧接着的下一条指令是 Leader

两个 Leader 之间的所有指令，就是前一个 Leader 下的基本块

### Build CFG

在切割成 BBs 后，我们把每个块当作图的节点，进行有向图的连接。我们连接 $A\to B$，当且仅当

- $A$ 的最后一条指令为“跳转至 $B$ 的第一条指令”（即无条件跳转/有条件跳转）
- $B$ 在 3AC 中紧跟在 $A$ 后面，且 $A$ 的最后一条指令不是 `goto`

![image-20261217012058764](images/image-20261217012058764.png)

最后，我们通常加上两个虚拟节点 Entry 和 Exit，分别对 CFG 的首尾相连
