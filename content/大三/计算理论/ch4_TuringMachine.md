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

## 3.2 Two-way Infinite Tape

## 3.3 Multiple Heads

## 3.4 Multi-dimensional Tape

# 4. Nondeterministic Turing Machine

>非确定性图灵机、计算分支、NTM 与标准 TM 等价

# 5. Grammars

>无限制文法、文法与图灵机的等价性