---
title: 第七章 · 死锁
weight: 7
---

# 1. Deadlock Problem

def：

## 1.1 System Model

![](image/2026-11-26-15-29-05.png)

>instance，实例

# 1.2 Deadlock Characterization

发生deadlock的四个因素：（同时具备时，就可能死锁）
- Mutual Exclusion，互斥性：互斥才需要等。如果不互斥直接就用了
- Hold and Wait，拥有等待：持有一些资源，但还在等别的被占用的资源
- No preemption，非抢占：拿到资源必须是别人主动释放出来的。
- Circular wait，循环等待：进程之间存在一条等待的环路，等一圈

>以上条件是必要的，是否充分？

## 1.3 Resource-Allocation Graph,RAG


{{< collapse summary="定义：" >}}

![](image/2026-11-26-15-36-39.png)
{{< /collapse >}}

{{< collapse summary="图例：" >}}

![](image/2026-11-26-15-37-16.png)
{{< /collapse >}}


{{< collapse summary="示例：" >}}

![](image/2026-11-26-15-37-49.png)
{{< /collapse >}}

{{< collapse summary="有deadlock的情况：" >}}

![](image/2026-11-26-15-39-16.png)
- P3等R2，P2等P3（的R3），P1等P2（的R1）
{{< /collapse >}}

{{< collapse summary="有Circle但没有deadlock的情况：" >}}

![](image/2026-11-26-15-41-15.png)
- P2可以释放R1给P1
- P4也可以释放R2给P3
- 事实上：
  - 没有环路：必然没有deadlock
  - 有环路：
    - 每个src只有一个instance，会deadlock
    - 每个src有多个instance，可能deadlock

{{< /collapse >}}

# 4. Methods for Handling Deadlocks

三种方案：
- 预防产生deadlock
  - Prevention：运行前把产生条件破坏掉
  - Avoidance：在runtime采取措施避开deadlock
- 允许进入并从deadlock恢复
- 忽视风险，继续访问！（Unix

## 4.1 Deadlock Prevention (预防)

>主要想把之前说到的那四个条件破坏掉。和avoidance的区别是后者是保证safe state的

- Multual Exclusion
  - 共享资源不用互斥；非共享则必须互斥
- Hold and Wait：那么必须保证进程在请求新资源时，不持有其它任何资源
- No Preemption：？
- Circular Wait：规定访问序号严格递增（参见哲学家吃饭问题）

## 4.2 Deadlock Avoidance (避免)

进程都要遵从request-use-release的流程。

前提条件：
- 每个进程要事先声明可能需要的本资源数量最大值
- 算法动态检查当前资源分配状态，并保证不会形成circular wait
- 为系统维护一个state变量，统筹描述当前的资源分配情况和各进程的请求情况

### states

若分配给某进程一资源后，系统仍在safe state，就可以分配。

- safe state：若对系统中所有进程P1..Pn，存在一个运行顺序，使得前面的Pi运行完之后，资源仍能满足后续进程的运行。
  - 也就是说，所有资源是足够所有进程周转的
- unsafe state：不存在上面那样的sequence。（无法让所有进程完成运行）
  - 可能有几个进程还能运行
- Deadlock state：包含于unsafe state中。
  - 比unsafe更严格，当前所有进程都waiting了，无人能运行

![](image/2026-12-01-16-49-26.png)

每次分配都要计算一下会不会进入unsafe state。细小的分配差别都可能会导致state不同

### Avoidance算法

#### Single Instance,RAG

添加一种**claim edge（声明边）** ，表示进程可能会申请某资源，用虚线表示：

![](image/2026-12-01-17-01-27.png)

- 当释放某资源时，assignment edge应该变回claim edge

根据RAG，动态地判断系统safe or not：

![](image/2026-12-01-17-09-53.png)
- 目前没有deadlock，但是有其可能，所以是unsafe的
- 若P1真的request R2，就会出现deadlock。

允许分配的条件：把request edge变成assignment edge不会出现环路（不会进入unsafe state）

#### Multiple Instance,Banker

>逻辑上很像钱庄。如何维持其现金流能周转开？（拆东墙补西墙）

假设：
- 每个进程事先说明maximum use
- 每个进程发出request之后可能要wait（如果available不足的话）
- 若一个进程得到全部src，它必须在有限时间内能执行完毕

数学建模：
![](image/2026-12-01-17-17-23.png)
- Max：进程Pi需要Rj的最大值
- Allocation：进程Pi当前得到Rj的值
- Need：进程Pi还需要Rj的值
- Available：Rj还剩的instances个数

整个算法分成两层：
- 内层：Safety算法，判断当前状态safe or not。找出一个走得通的序列即可
- 外层：Resource-Request算法，调用内层的Safety算法

![](image/2026-12-01-17-20-57.png)

![](image/2026-12-01-17-23-51.png)

{{< collapse summary="例题" >}}
//待补充？？
{{< /collapse >}}

## 4.3 Deadlock Detection

- 允许进入Deadlock
- 主要是要检测当前是否deadlock
- 恢复的方法

### Single Instance

维护一个wait-for graph（从RAG推出的）

![](image/2026-12-01-17-45-27.png)
- 把中间的resource node去掉，直接画进程间的wait-for关系
- 现在，我们检查wait-for graph中是否存在环路。有环就是deadlock了

### Multiple Instance

依旧需要描述状态，还是用Available向量，Allocation和Request两个矩阵

![](image/2026-12-01-17-50-03.png)
- **Request矩阵和Need矩阵的区别：** 前者是已发出的请求量；Need是总共可能请求的资源数
  - 如果已经request了并且work矩阵无法满足其要求，这些进程就已经deadlock了。（见末尾例题）
- 算法：寻找能分配的进程，逐个满足之并回收其资源。走完所有可能性，若没有一条sequence可以使进程全部finish，就说明deadlock了
  - 其实还有可能是系统总资源不够，这个不算deadlock，但也能检测出来。总之这个检测能检测出来卡住，但不纯是deadlock

复杂度：$O(m \times n^2)$

多频繁检测？——根据deadlock可能发生的频率

## 4.4 Recovery from Deadlock 

### Process Termination

策略：
- 一次abort全部
- 每次abort一个，直到脱离卡死
  - 选择victim的策略？

### Resource Preemption

选择一个victim，回退到某一个safe state，从该状态重新启动进程

可能发生starvation——如果频繁选中一个victim

# Appendix:Priority Invertion

>火星探测车的案例

![](image/2026-12-03-15-13-02.png)

- High Priority的Task等待mutex锁

Solution:Priority Inheritance Protocol，优先级继承
- 低优先级进程持有高优先级进程所需资源时，令前者暂时获得后者的优先级，防止其被中优先级抢占

# 例题讲评

重点是Deadlock Avoidance

