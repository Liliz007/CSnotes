# 0. 概述

{{< collapse summary="章节概览" >}}
![](image/2026-11-30-10-58-59.png)
{{< /collapse >}}


# 1. Def of Turing Machine

>图灵机定义、状态转移、配置、计算过程、机器组合

## 形式化定义及图示


{{< collapse summary="图灵机结构" >}}
![](image/2026-11-30-11-01-37.png)
{{< /collapse >}}


三个基本组成：
    - Tape：纸带，可以存data，右侧无限延伸
    - R/W head：读写头，读取当前格子，也可以修改当前格子的内容，并向左或向右移动。
    - Finite Control：根据当前状态和读到的符号，决定下一步操作。

形式化定义：

{{< collapse summary="形式化定义" >}}
![](image/2026-11-30-11-04-40.png)
{{< /collapse >}}

- 字母表不含左右箭头，因为这不是可读写的字符，而是决策出的下一步动作
- 转移函数：（当前状态，当前读到符号）->（新状态，读写头下一步动作）的映射
  - $\delta(q_0,a)=\delta(q_1,b)$：状态从q0变q1，把当前格子的a改写成b，读写头不移动
  - $\delta(q_0,a)=\delta(q_1,\rightarrow)$：同上，但当前格子不变，读写头右移一格
  - 约束：读到左端标记，下一步必须右移。不可修改也不可左移

图示：？？为啥这里既可以写又可以移动？？


{{< collapse summary="转移图" >}}
![](image/2026-11-30-11-18-28.png)
{{< /collapse >}}


停机情况：没有可执行的转移（下图）/进入H中的状态

{{< collapse summary="停机情况" >}}
![](image/2026-11-30-11-19-02.png)
![](image/2026-11-30-11-19-05.png)
{{< /collapse >}}

- 接受input str：在accept state halt
- 拒绝input str：
  - 在non-accept state halt
  - 机器进入一个无限循环

## Configuration，配置

需要记录一整条纸带的信息。（纸带是无限长的，但实际上，我们只讨论有限步计算，所以没用到的右侧远处统统记为空符号）


{{< collapse summary="配置表示" >}}
![](image/2026-11-30-11-28-17.png)
{{< /collapse >}}

- q是当前状态，▲x是head左端（包括head）内容，y是右端内容（默认讨论配置不以空符号结尾）
- 若$q∈H$，则此配置称为停机配置

上述记法可用下划线记法来简化：

{{< collapse summary="下划线记法" >}}
![](image/2026-11-30-11-32-45.png)
{{< /collapse >}}


有了配置，我们可以结合转移函数来形式化描述Turing Machine的一步计算过程了：


{{< collapse summary="一步计算" >}}
![](image/2026-11-30-11-44-04.png)
{{< /collapse >}}


同FA和PDA，有$\vdash_M^*$一步推导的自反传递闭包，$\vdash_M^n$表示推导n步

## hierarchical notation,层级记号

idea：把一些常用操作封装成小机器元(Basic Machines)，然后根据需要组合。

### Basic Machines，基本机器


{{< collapse summary="基本机器" >}}
![](image/2026-11-30-11-56-15.png)
{{< /collapse >}}


将basic machines连接起来时，要M1停机后，M2继承其纸带并使用自己的初始状态来启动

{{< collapse summary="组合示例一" >}}
![](image/2026-11-30-11-59-29.png)
{{< /collapse >}}



{{< collapse summary="组合示例二" >}}
![](image/2026-11-30-12-03-13.png)
{{< /collapse >}}



{{< collapse summary="组合示例三" >}}
![](image/2026-11-30-12-03-30.png)
{{< /collapse >}}



{{< collapse summary="读写示例" >}}
![](image/2026-11-30-12-03-51.png)
{{< /collapse >}}

- 先右移一格，若为空格就一直右移直到遇到非空格符号a，然后左移一格并写入a


{{< collapse summary="查找空格" >}}
![](image/2026-11-30-12-04-24.png)
{{< /collapse >}}

- a：找到当前扫描格右侧的第一个空格
- c：找到当前扫描格右侧的第一个非空格

# 2. Computing with Turing Machine

>接受与拒绝、递归语言、可递归枚举语言、函数计算

接受与拒绝态：

{{< collapse summary="接受与拒绝" >}}
![](image/2026-11-30-16-53-59.png)
{{< /collapse >}}

- L中的字符串全都被M接受，L之外的字符串全都被M拒绝，则M和L是一一对应的关系。
- 此时说M判定了L
- 可被TM判定的L是递归语言/可判定语言

例子：

{{< collapse summary="判定示例" >}}
![](image/2026-11-30-16-56-38.png)
{{< /collapse >}}

- 如果数量不等，就无法把所有字符标记成d，拒绝

## Recursively Enumerable，递归可枚举语言

放宽判定要求：不要求L以外的字符串都被M拒绝（也就是说所有输入都必须停机），只是要求接受属于L的输入，即
$$
\omega ∈ L \leftrightarrow M\ halts\ on\ \omega
$$

称M半判定了L(semidecide)。这样的L就是RE，Recursively Enumerable Language

与递归语言的区别：

{{< collapse summary="语言对比" >}}
![](image/2026-11-30-17-02-36.png)
{{< /collapse >}}

  - 注意，RE我们并不关心停机配置，停了就行

**定理：** 所有递归语言都是 RE 语言，但 RE 语言不一定是递归语言。
  - 因为若M能判定L，那么可以把M改造成半判定版，把拒绝态都改成无限循环即可

{{< collapse summary="不停机记号" >}}
![](image/2026-11-30-17-08-30.png)
{{< /collapse >}}


## Recursive Language的性质

递归语言在并、交、补上封闭。

- 补封闭：只需交换M的y和n状态即可

{{< collapse summary="补封闭" >}}
![](image/2026-11-30-17-14-00.png)
{{< /collapse >}}


- 并/交：构造一个同时模拟两台TM的TM，对于并，接受态是两个TM的并；对于交，接受态是两个TM的交
？？这里怎么构造，看一下

## TM的用法

### Deciding Languages

判断某字符串w是否属于某语言

{{< collapse summary="语言判定" >}}
![](image/2026-11-30-17-16-54.png)
{{< /collapse >}}


### Computing Functions

{{< collapse summary="函数计算" >}}
![](image/2026-11-30-17-18-59.png)
{{< /collapse >}}

{{< collapse summary="输出示例" >}}
![](image/2026-11-30-17-21-15.png)
{{< /collapse >}}

- 读完输入w，纸带上剩下的那坨就是M(w)的输出
- 若对于f定义域中的所有输入，M(w)都等于f(w)，就说M computes function f
- 可计算函数也被叫做递归函数

## 一些例子

### The Copying Machine

### Left-Shifting Machine

### 计算自然数函数

>前面都是算字符串，其实也可以算数。



# 3. Extension

>如果给TM加一些buff，如多条纸带、双向无限纸带、多读写头、二维纸带等，它的能力如何变化？

**结论：这些扩展都不会增加图灵机的计算能力**

## 3.1 Multiple tapes

多带图灵机允许拥有 k 条纸带，每条纸带都有自己的读写头。

![](image/2026-12-08-10-37-19.png)

![](image/2026-12-08-10-39-38.png)

- 一次转移要根据所有k个纸带的输入决定
- 计算结束时，**第一条纸带的内容作为输出**

### 计算能力

**Theorem：k-Tape TM 的计算能力等于普通TM**

>计算能力等价：对相同输入，达到相同的停机状态和输出

下面我们想办法让单纸带TM模仿多纸带TM的行为：

把普通图灵机的纸带，概念上划分成 2k 条轨道。其中：
- k 条轨道用于记录原来 k 条纸带的内容；
- 另外 k 条轨道用于记录原来 k 个读写头的位置。

![](image/2026-12-08-10-50-11.png)

下面就以这个2纸带TM为例：

Phase1. 初始状态：

![](image/2026-12-08-10-57-44.png)
- 每格存一个四元组，表示纸带和读写头位置信息
- 一开始要把输入右移一格，这样才有俩位置可以放E和H
  ![](image/2026-12-08-10-59-04.png)
- E和H的内容就是图中那个四元组。具体来说：
  - $E=(\triangleright,0,\triangleright,0)$
  - $H=(\sqcup,1,\sqcup,1)$

Phase2. 读取并更新配置：

![](image/2026-12-08-11-03-28.png)
- 从左往右扫描，找到两个读写头位置，读入该处的两个字符
- 代入双纸带TM的转移规则，得到下一状态和读写头操作
- 据此移动两个虚拟读写头
- 注意，M'自己的真实读写头在右边第一个空格处

Phase3. 多纸带TM（M）停机时，模仿者M'的行为
- M'只保留第一条纸带和第一个读写头，其它忽略掉，这就转回了单纸带标准形式
- 进入M的停机状态

**时间复杂度：** 若M运行t步，对于输入x，M'的有效纸带长度最多为$|x|+t$，而M'每一步都要完整扫描该长度，故总开销为$O(t*(|x|+t))$
  - 可能有纸带的初始读写头在输入的末端，然后右移就会移出去。故要记$|x|+t$

这样看来，多纸带TM计算速度快一点，但计算能力并没有变强

## 3.2 Two-way Infinite Tape

允许纸带向两个方向无限延伸。

可以从原点对半分成两个纸带，如图：

![](image/2026-12-08-11-35-02.png)

![](image/2026-12-08-11-35-07.png)

然后就回到3.1讨论的内容。

## 3.3 Multiple Heads

多读写头读同一条纸带，头独立移动，也可以根据规则各自写入

把一条纸带划分成多个轨道：
- 一条轨道记录纸带内容；
- 其他轨道分别记录各个读写头的位置。

要模拟多读写头图灵机的一步：
1. 扫描纸带，找到各个读写头的位置，读取它们所看到的符号。
2. 根据这些符号计算下一步转移。
3. 再次扫描纸带，修改相应位置的符号，并更新各个读写头的位置。
因此，多读写头图灵机可以被多带图灵机模拟。把对多纸带的修改全部放到这唯一一条纸带上就行

## 3.4 Multi-dimensional Tape

![](image/2026-12-08-11-38-15.png)

# 4. Nondeterministic Turing Machine

>NTM、计算方式、NTM 与 TM 等价

上帝视角，可以同时探索所有可能的转移，只要能找到一条行得通的就行。计算路径是一颗树：

![](image/2026-12-08-11-44-29.png)

也就是说，NTM的接受条件：只要有一条路径进入接受态并停机。

## 4.1 Decides Languages/Computes Functions

**NTM半判定：** 对于任意$w∈L$，M存在一条接受w的计算路径

**NTM判定：**
- 如果 $w\in L$：至少一条路径接受，其他路径可以拒绝。
- 如果 $w\notin L$：所有路径都必须拒绝。
- 所有路径都必须停机。

**计算函数：** 假设有函数f

$$
f:\Sigma_0^*\rightarrow\Sigma_0^*
$$

我们希望NTM对输入w能给出对应的输出f(w)。由于是函数，必须只有一个结果，所以我们要求：
- 所有路径停机
- 所有路径的输出都为$f(w)$

## 4.2 NTM与TM等价

显然，NTM可以模拟TM，限制每个配置最多只有一个后继配置即可。下面我们讨论用TM模拟NTM

proof idea：按计算步数逐层搜索（BFS）

将每个配置下所有可能的转移编个号，1...r，那么，k步的转移可以表示为$i_1 i_2 ... i_k$ 这样一个序列。

接着，枚举步数，同步数下按字典序枚举序列。若这条序列到达拒绝态，或执行完仍未接受，就放弃当前，去检查下一个序列。

### 构造DTM 

构造DTM，记为M'。给它开三条纸带：
- 纸带1：存原始输入w
- 纸带2：模拟NTM的纸带。下面做转移的时候从这儿读。
  - 每次做新尝试的时候把1的数据copy到2（防止从2失败的配置继续）
- 纸带3：保存当前尝试的编号序列

```
Tape 1 = 原始输入 w
Tape 3 = ε  （初始走0步）

while true:

    将 Tape 1 复制到 Tape 2

    根据 Tape 3 的编号序列
    在 Tape 2 上模拟 NTM

    if 模拟过程中到达接受状态:
        M' 接受并停机

    else:
        Tape 3 生成下一条选择序列
```


# 5. Grammars

前面我们已经知道：
- DFA/NFA 对应正则语言；
- PDA 对应上下文无关语言；
- 图灵机能够识别更广泛的语言。
那么自然会产生一个问题：有没有一种文法，能够生成所有图灵机可以识别的语言？

## 5.1 无限制文法（Unresitricted Grammar）

CFG的产生式规则中，左边必须是一个终结符。而UG中，左边可以是任何含非终结符的字符串。（这时，可以根据上下文决定能否替换）

形式化定义：
![](image/2026-12-08-23-14-56.png)
![](image/2026-12-08-23-15-28.png)

例子：用无限制文法生成$a^n b^n c^n$

![](image/2026-12-08-23-20-35.png)
![](image/2026-12-08-23-20-48.png)
![](image/2026-12-08-23-21-33.png)
![](image/2026-12-08-23-21-39.png)

## 5.2 Grammar与TM等价

定理：一个语言能够被某个无限制文法生成，当且仅当它是递归可枚举语言（RE）

**方向一：$L(G) \rightarrow RE$**，即G生成的语言一定是RE（存在一个NTM可以半判定它）

![](image/2026-12-09-14-01-40.png)

构造一个NTM，尝试从S开始推输入字符串w。使用两个tape:
- tape1：保存输入w
- tape2：尝试推导出w。初始内容为S

每一步，NTM非确定地探索$|R|+1$种选择：要么尝试R中的产生式，要么检查当前字符串是否等于w。只要有一条路径能推导出来就行了。

这样，所有G能生成的字符串一定能被NTM接受，也就是NTM半判定了L(G)

> 回顾：判定与半判定。接受条件的比较

![](image/2026-12-09-15-10-58.png)

**方向二：$RE \rightarrow L(G)$**，即任意一台NTM（记为M），其半判定的语言L(M)，能被一个文法G生成。$（L(M)=L(G)）$

![](image/2026-12-09-14-02-45.png)

idea：让G模拟M的反向计算过程。因为M的计算是从一个输入字符串w开始，推到接受配置；而G希望从接受配置出发，得出字符串。下面构造的G的规则跟M逐条对应但相反。

按如图方式把当前配置编码为字符串，可以同时记录读写头位置和current state.

接着，对于M中的转移：
- 改写：$\delta(q,a)=(b,p)$，为G创建规则$bp→aq$
- 移动读写头：$\delta(q,a)=(p,→)$，假设对于$aqc→acp$，为G创建规则$acp→aqc$。（直接往回移并把状态变回去即可）
- 由于$(h,\sqcup) $ 是最终配置，所以有G中应把它作为起始配置，放在开始符号S之后：$S → \triangleright \sqcup h \triangleleft$
- 逆向推导到TM初始配置时，配置应为$\triangleright\sqcup sw\triangleleft$ ，要让G得到初始字符串，还要消掉空格和两个边界符号。所以定义如下规则：
  - $\triangleright\sqcup s → \epsilon$
  - $\triangleleft → \epsilon $

全过程：

![](image/2026-12-09-14-27-06.png)

## 5.3 Recursive Functions 和 Recursive Languages

### Recursive Functions（递归函数）

如果函数f(x)，存在一台TM，对于任意输入x都能在有限步内停机并输出f(x)，就说f(x)是递归函数/可计算函数。

>这里的递归跟递归调用没啥关系，是可计算的意思

### Recursive Languages（递归语言）

语言L是递归语言/可判定语言，如果存在一台图灵机M：

$$
\begin{cases}
w\in L &\Rightarrow M\text{ accepts }w\\
w\notin L &\Rightarrow M\text{ rejects }w
\end{cases}
$$

>注意这里任何输入都停机。

这里，对于DTM/NTM，判定/半判定，RL和RE进行一个串：

![](image/2026-12-09-16-41-00.png)

- RL是能被某台TM（不管确不确定）判定，RE是能被某台TM（不管确不确定）半判定
- 判定：$w \in L$，接受并停机；$w \notin L$，拒绝并停机
- 半判定：$w \in L$，接受并停机。（其它没要求）

# 6. Numerical Functions（数值函数）

## 6.1 Primitive recursive functions（原始递归函数）

**由基本函数通过复合/原始递归得到的函数。当然，也包括全部基本函数。**

### 基本函数

#### Zero function，零函数

对于任意 $\k\geq 0$，定义一个 k 元零函数：

$$zero_k(n_1,\ldots,n_k)=0$$

也就是说，不管输入什么，输出永远是 0。甚至可以没有输入，但输出0

#### Successor function，后继函数

是定义在自然数集上的函数：

$$succ(n)=n+1$$

#### Projection function，投影函数

取出一个k元函数的某一位：

$$P_i^k(x_1,x_2,...,x_k)=x_i$$

也记为identity function：

$$id_{k,j}(x_1,x_2,...,x_k)=x_j$$

### 构造方式

两种方式，composition and recursive

composition就是普通的函数复合操作。如$f(n) = succ(succ(n))$

**原始递归：**

假设有k元函数g和k+2元函数h：

$$g:\mathbb N^k\rightarrow\mathbb N \

h:\mathbb N^{k+2}\rightarrow\mathbb N
$$

那么可以根据g和h定义一个k+1元函数$f：N^{k+1} → N$

$$
f(n_1,n_2,...,n_k,0) = g(n_1,n_2,...,n_k)，初始条件

f(n_1,...,n_k,m+1) = h(n_1,...,n_k,m,f(n_1,...,n_k,m)) ，递归条件。 注意h的最后一个参数用来接收上一轮f的结果
$$

那么，对于函数add(n,m)=n+m，就可以按如下组合；

- 1元函数：$g(n) = id_{1,1}=n$
- 2元函数：$f(m,n)$，也就是我们想构造的$add(m,n)$
- 3元函数：$h(m,n,y)$

初始条件：add(n,0)=g(n)=n

递归条件：add(n,m+1) = h(n,m,add(n,m)) = n+m+1.

那么，我们知道add(n,m)=n+m，add(n,m+1)=succ(add(n+m))。所以，h可以定义为：$h(n,m,y) = succ(y) = succ(id_{3,3}(n,m,y))$

### 常见的PR构造

截断减法：`~`，结果不能小于0
![](image/2026-12-09-15-56-33.png)

定义一个前驱函数predecessor（就是当前值-1，到0取0）。满足我们的截断要求。

```
3~5:
3~0=3
3~1=2
3~2=1
3~3=0
3~4=0
3~5=0
```

## 6.2 Primitive Recursive Predicates（原始递归谓词）

def：就是只有1和0两种取值的PR函数。（布尔函数说是）

![](image/2026-12-09-16-03-38.png)

PR谓词的逻辑运算：

![](image/2026-12-09-16-04-46.png)

>disjuntion，析取（或）；conjunction，合取（与）

分段函数：p相当于一个条件。满足的取g，不满足取h

![](image/2026-12-09-16-13-13.png)

除法和取余：
![](image/2026-12-09-16-14-16.png)
- 很容易观察出规律，就是根据上一个余数和除数的关系判断一下即可

提取某一位的函数digit(m,n,p)：其中n是被提取者，m是低位开始的第m位（从0开始），p是进制

![](image/2026-12-09-16-34-14.png)

其中$p↑m$就是$p^m$.

还有一些例子，复习时看。

