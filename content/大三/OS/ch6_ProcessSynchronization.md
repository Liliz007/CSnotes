---
title: 第六章 · 进程同步
weight: 6
---

# 1. Backgound

并发访问可能会造成共享数据的不一致性。

>eg：银行并发存取钱（数据库那时讲的例子）

* 不一致：指的是和业务逻辑的不一致
* 维护一致性：程序按规则有序执行

Serial vs. Serializable
* 串行：
* 可串行化：

## Intro:Producer vs. Consumer

{{< collapse summary="生产者与消费者" >}}
{{< tabs >}}
{{< tab "生产者" >}}
![](image/2026-11-17-16-36-06.png)
{{< /tab >}}
{{< tab "消费者" >}}
![](image/2026-11-17-16-36-25.png)
{{< /tab >}}
{{< tab "指令实现" >}}
![](image/2026-11-17-16-36-39.png)
{{< /tab >}}
{{< /tabs >}}
{{< /collapse >}}
* count++/--并不是原子操作，而是可以分为多条指令。
* 由于指令执行的顺序不同，count可能有4、5、6三种取值。（但合理的结果只有5）
* 这就是Race Condition，竞态条件

**“竞态条件”更严谨的定义：** 多个进程或线程同时访问、操作共享数据，最终结果取决于它们执行指令的先后顺序 这一情况
  * 注意，至少有一个是写操作。若多个都是只读，那其实也不影响一致性

# 2. the Critical-Section Problem，临界区问题

## 2.1 临界区模型

临界区的def：访问共享资源的代码段

{{< collapse summary="临界区模型" >}}
![](image/2026-11-17-16-44-10.png)
{{< /collapse >}}
* 其实任何代码都可以大致这样划分（从同步的角度）
* Entry/Exit部分：分别代表进入/退出前要做的动作

两种关系：
- 互斥：不允许同时访问
- 同步：要以一定顺序执行

## 2.2 对临界区的Solution

1. **Multual Exclusion（互斥）：** 当一个进程P在其临界区中运行时，其他进程不允许进入它们的临界区
2. **Progress（空闲让进）：** 当临界区空闲时，“选择一个等待临界区的进程P放进来”这一动作不能无限推迟
3. **Bounded Waiting（有限等待）：** 在一个进程提出进入其临界区的请求之后到准入之前，其他进程被允许进入其临界区的次数必有限。
   * 即，不许无限插队
4. （王道）Blocked Waiting（让权等待）：和忙等待相对。当一进程进不去临界区时，其应该让出CPU

# 3. Synchronization Software

### 三个反例算法

三个算法的特性对比：
{{< collapse summary="临界区算法反例" >}}
{{< tabs >}}
{{< tab "算法一：单标志法" >}}
设置一个共用变量turn，`turn=i`表示允许Pi进临界区
![](image/2026-11-17-16-55-27.png)
* Mutual Exlcusion：turn初值为0，下面两个进程分别为P0和P1.显然，它俩不可能同时进临界区
* Progress：不满足。若P0把turn置1后，P1一直不访问临界区，turn就一直为1，P0无法再次访问
  * 也就是说，它俩必须交替访问，不能一个人自己连续访问

{{< /tab >}}
{{< tab "算法二：双标志后检查法" >}}
设置一个共用数组flag[2]，flag[i]=1表示Pi想进入临界区。每次进入前先设置自己的flag并检查对方是否想进入，若想，则等待（谦让之）
![](image/2026-11-17-17-07-54.png)
- 解决了算法一的问题，不用交替访问
- Progress：不满足，解释如下：假设 Pi 和 Pj 几乎同时想进入临界区。

按照下面的顺序执行：
执行顺序|	Pi	|Pj
:-:|-|-
1	|flag[i] = true	
2	|	|flag[j] = true
3	|检查 flag[j]，发现为 true	
4	|	|检查 flag[i]，发现为 true
5	|一直等待	|一直等待

双方都在等对方的flag变为false，双双卡死。
{{< /tab >}}
{{< tab "算法三：双标志先检查法" >}}
与算法二的区别就是改成先检查对方的flag再设置自己的flag。
![](image/2026-11-17-17-09-08.png)
Mutual不满足。若两个`while(flag[x])`近乎同时执行，此时两个都可以进临界区：
执行顺序|	Pi	|Pj
:-:|-|-
1	|while
2	|	|while
3	|flag[i]=TRUE|	
4	|	|flag[j]=TRUE
5	|进入临界区	|
6   |   |进入临界区

{{< /tab >}}
{{< /tabs >}}
{{< /collapse >}}

### Peterson算法

- 假设LOAD/STORE都是atomic的（也就是说，下面的赋值不会有竞态）；
- 结合上面算法一和算法二的思想，分别解决互斥和progress问题
  - turn表示当前是放谁进临界区，用来保证互斥
  - flag[i]=True表示i准备好进入临界区，用来保证Progress

Pi和Pj的代码：（两者是完全对称的）
{{< collapse summary="Peterson互斥协议" >}}
![](image/2026-11-17-17-14-03.png)
{{< /collapse >}}
* 互斥：满足，turn只能取一个值
* Progress：满足。因为用了两个量来做while，可以考察以下执行顺序：

执行顺序|	Pi	|Pj
:-:|-|-
1	|flag[i]=1|
2	|	|flag[j]=1
3	|turn = j |	
4	|	|turn = i
5	|while不满足，进入临界区| while(turn==i&&flag[i])
6   | flag[i] = 0|进入临界区
7   |...|...

若Pi的前三条全先于Pj执行，那么Pi的while中flag[j]=0，Pi就直接进临界区了。后面Pj把turn置成i，也刚好能防止自己进临界区。

* 有限等待：满足。因为先进临界区的那个退出之后把自己的flag置0，就防止自己再次进入，排队的那个进程就可以进临界区了。其实在这个双进程的例子中，最多等一轮就行了。

#### 存在的问题

处理器/编译器可能会把互不依赖的读写指令位置调换。见下图

{{< collapse summary="指令重排导致的竞态" >}}
![](image/2026-11-19-14-31-03.png)
{{< /collapse >}}

把flag赋值和turn赋值的顺序调换了，后面二者flag=true之后都可以进入临界区。导致不互斥了。

# 4. Synchronization Hardware

>通过硬件保证互斥性

## 4.1 关中断法

* 防止当前程序在临界区中被抢占，让它顺利执行完临界区。
  * 因为CPU只在中断时引起进程切换
* 缺点：
  * 对于多处理器来说，一个CPU关中断阻止不了其他CPU访问临界区、使用到同一份临界资源
  * corrupt：摧毁，崩溃

## 4.2 原子指令法

现代处理器：Specific Atomic hardware inst（特殊原子硬件指令）
* 有两类：
  * Test and Set：检查并set new value一个内存字
  * Swap：原子地交换两个内存字的内容

### TestAndSet(TAS)

{{< collapse summary="TestAndSet原子操作" >}}

```c
boolean TestAndSet (boolean *lock)  //lock init as false
 {
 boolean old = *lock;
 *lock = TRUE;
 return old:  //存放lock旧值
 }
```

{{< /collapse >}}

- lock表示当前资源的状况：
  - false，空闲，可以加锁后访问
  - true，占用，等待

那么，可以把这个想法用来做共享锁：

{{< collapse summary="TestAndSet自旋锁" >}}

```c
 while ( TestAndSet (&lock ))
    ; // do nothing
 
 // critical section
lock = FALSE; //解锁
 // remainder section 
```

{{< /collapse >}}

- 优点：lock是共享变量，适用于多处理器系统
* 缺点：
  * 不满足有限等待：可能饥饿。这里并没有措施防止TestAndSet被插队
  * 不满足让权等待：也即，是忙等待的，一直占用CPU循环执行`while(TestAndSet(&lock))`

### Swap

逻辑上跟TS一样，先把lock置1，再检查其旧值。同样，用来做共享锁：

{{< collapse summary="Swap锁" >}}

```c
while (true) {
  key = TRUE;
  while ( key == TRUE)  //若换到了锁的FALSE值，就表示它上锁成功了
    Swap (&lock, &key );
 
      // critical section
  lock = FALSE; //解锁
      // remainder section 
 }
```

{{< /collapse >}}

同样，也是没法防止饥饿，并且不满足让权等待

### compare_and_swap(CAS)

{{< collapse summary="compare-and-swap指令" >}}

```c
int compare_and_swap(int *value, int expected, int new_value) 
{ int temp = *value; 
  if (*value == expected) 
    *value = new_value; 
  return temp; 
} 
```

{{< /collapse >}}

这个也算是TestAndSet。查看temp值就可以知道之前的value，即上锁状态。见下方：

{{< collapse summary="CAS自旋锁" >}}

```c
while (true)
{ 
  while (compare_and_swap(&lock, 0, 1) != 0) 
    ; /* do nothing */ 
  
    /* critical section */ 
  lock = 0; 
    /* remainder section */ 
  } 
```

{{< /collapse >}}

但是它也无法解决饥饿问题。能解决饥饿问题的扩展方案如下：

{{< collapse summary="有限等待锁" >}}

```c
while (true) { 
  waiting[i] = true; 
  key = 1; 
  while (waiting[i] && key == 1) 
    key = compare_and_swap(&lock,0,1); 
  waiting[i] = false; 
    /* critical section */ 
  j = (i + 1) % n; 
  while ((j != i) && !waiting[j]) 
    j = (j + 1) % n; 
  if (j == i) 
    lock = 0; 
  else 
    waiting[j] = false; /* remainder section */ }
```

{{< /collapse >}}

# 5. Mutex Locks，互斥锁

OS提供的更方便的接口：加锁/解锁
* 进入临界区之前获取锁（若获取失败就卡住，不断循环等待锁释放
* 离开后释放锁
* 每个互斥锁有一个`available`变量，标识其是否可用

上锁/解锁的`acquire()`和`release()`都是原子的。其过程大致如下
```c
aquire(){
  while(!available) //busywaiting
    ;
  available = false;  //上锁
}
release(){
  available = true;
}
```

由于循环等待的特性，这种锁又叫Spinlock（自旋锁）
- 缺点：对单处理器而言浪费了CPU时间。
  - 对多处理器而言，一个线程在一个CPU自旋不影响其他人，还可以接受
- 好处：不用上下文切换。若上锁时间很短（等待时间很短），那么自旋开销比Block和Awake小多了

代码示意：但是acquire要用之前的原子指令来实现。（其实就弄一下available就行了）
{{< collapse summary="互斥锁原子版" >}}

```c
acquire() {
while (TestAndSet(&available));

}
release() {
available = true;
}
```

{{< /collapse >}}

# 6. Semaphores，信号量

>一种更通用的同步工具

## 6.1 概述&建模

Semaphore，信号量：使用整数，可以表示可用资源的数量，更灵活
* 对于可能有竞态的进程，它们要共享信号量。

对信号量的两个原子操作wait()（P操作）和signal()（V操作）

### 整型信号量

{{< collapse summary="整型信号量" >}}

```c
wait(S) {
    while (S <= 0)  //没有可用资源
        ;  // no-op
    S--;  //申请走一个资源
}

signal(S) {
    S++;  //释放一个资源
}
```

{{< /collapse >}}

下面，把S的值限制为0和1，就是Binary semaphore（也就相当于mutex lock）。见下例：

{{< collapse summary="二元信号量" >}}

```c
Semaphore S; //init as 1
wait(S);
  Critical Section
signal(S);
```

{{< /collapse >}}

整型信号量是需要忙等的信号量。wait中若信号量值<=0就一直循环等待。

### 记录型信号量

- 解决了让权等待问题。
- 信号量除了要记录资源数量以外，还要记录block的进程

{{< collapse summary="信号量阻塞实现" >}}

![](image/2026-11-19-15-41-35.png)
- 信号量定义如下：
```c
typedef struct{
  int value;
  struct process *L;
}semaphore;

- 相应的，带有block和awake的wait和signal实现如下
```c
wait (S){ 
  value--;  //大家都是先--，所以value能到负数
  if (value < 0) { 
  // add this process to waiting queue 
  block(); 
    } }

Signal (S){ 
  value++; 
  if (value <= 0) //必然有进程在等
  { 
    // remove a process P from the waiting queue 
    wakeup(P); 
    } }

```
{{< /collapse >}}

## 6.2 应用

### 同步

>同步：一系列事情按一个规定的时序发生。

PV操作实现同步：
- 某个行为会提供某资源，就在此行为后V这个资源
- 某个行为要用到这种资源，就在用之前P它

{{< collapse summary="信号量同步顺序" >}}
{{< tabs >}}
{{< tab "例一" >}}
![](image/2026-11-19-15-29-59.png)
* 本例中，S要初始化为0。若为正数，则S2就可以先运行
* 推广到多个指令的时序保证也是一样的，见quiz例题：
![](image/2026-11-26-14-29-34.png)
* X同时挟制B和C的运行；Y挟制C的运行
{{< /tab >}}
{{< tab "例二" >}}
![](image/2026-11-19-15-32-55.png)
* 情况一：一个信号量即可
* 情况二：四个不同信号量。但选择房间的策略，或许仍应商榷（搞不好会利用率降低）
{{< /tab >}}
{{< /tabs >}}
{{< /collapse >}}

要点：
- **注意：信号量本身也是临界资源。** 因此，wait和signal内部也要包装成临界区（防止同时访问）。
  - 单核可关中断，多核可用acquire和release。
- 使用Sleep Lock时，acquire和release的时间可以非常短，因为不耗费真正的等待时间。
- 通常用于context switch开销远小于等待时间的场景。
  - 总之，Sleep Lock和Spin Lock的优劣刚好相反。

{{< collapse summary="结合Sleep Lock实现让权等待和Spinlock短期并发访问信号量的实现：" >}}

```c
wait(S){
  aquire(&S->lock);

  S->value--;
  if(S->value<0)
  {
    add this process to S.L

    release(&S->lock);
    block();
  }
  else{
    release(&S->lock);  //访问信号量完毕
  }
}

signal(S)
{
  aquire(&S->lock);
  
  S->value++;
  if(S->value<=0)
  {
    remove a P from S.L

    release(&S->lock);  //先释放，免得wakeup立马触发调度，并且还访问同一把锁然后卡死
    wakeup(P);
  }
  else{
    release(&S->lock);
  }
}
```

只是一个示例，下面的PPT会把lock作为参数传给sleep（也就是这里的block），感觉也可以
{{< /collapse >}}

### 补充

{{< collapse summary="PPT1" >}}
![](image/2026-11-24-17-34-11.png)

![](image/2026-11-24-17-34-30.png)
- 若没有在Sleep，wakeup就不会生效。也就是说，wakeup不能发生在sleep之前
{{< /collapse >}}

{{< collapse summary="PPT2" >}}
![](image/2026-11-24-17-36-02.png)
- 会造成deadlock
  - 因为sleep的时候上了锁，而wakeup又要申请锁，它就要一直等待前者释放锁
  - 而sleep又要等count++
{{< /collapse >}}

{{< collapse summary="PPT3" >}}
![](image/2026-11-24-17-38-10.png)
- 把锁作为参数传给sleep，让它先解锁再入睡
- 这里先wakeup再release是怎么个事儿？？
{{< /collapse >}}

## 6.3 Deadlock and Starvation

![](image/2026-11-24-17-41-25.png)

# 7. Classic Problems of Synchronization

## 7.1 Bounded-Buffer Problem

生产者-消费者共享Buffer管理问题

![](image/2026-11-24-17-45-03.png)

{{< collapse summary="生产者" >}}
```c
while (true) { 
    // produce an item 
  wait (empty); 
  wait (mutex); 
    // add the item to the buffer 
  signal (mutex); 
  signal (full); 
  }
```
{{< /collapse >}}

{{< collapse summary="消费者" >}}
```c
while (true) { 
  wait (full); 
  wait (mutex); 
    // remove an item from buffer 
  signal (mutex); 
  signal (empty); 
    // consume the removed item 
  }

```
{{< /collapse >}}
>这里mutex信号量是用来保证同一时刻只有一人能访问buffer

练习：
![](image/2026-11-24-17-47-40.png)

## 7.2 Readers and Writers Problem

- readers：只读。可以多读者并发
- writers：只有一人能写

共享数据：
- 共享data set
- 信号量：
  - mutex：初值为1，保护readcount这个锁
  - wrt：初值为1，保证reader和writer的互斥
  - readcount：初值为0，记录当前正在读的reader数

其实可以把一堆readers看成一个writer，来进行读写互斥的实现；也可以说，把第一个reader当作一位领袖，其只能接纳自己的族人

writer process：使用互斥锁wrt
```c
while (true) 
{ 
  wait (wrt) ; 
  // writing is performed 
  signal (wrt) ; 
}
```

reader process：使用readcount实现共享
```c
while (true) 
{ 
  wait (mutex) ; 
  readcount ++ ; 
  if (readcount == 1) wait (wrt) ; //这个reader是一个组长
  signal (mutex) 

    reading is performed 

  wait (mutex) ; 
  readcount - - ; 
  if (readcount == 0) signal (wrt) ; 
  signal (mutex) ; 
}
```

## 7.3 Dining-Philosophers Problem，哲学家吃饭问题

![](image/2026-11-26-15-06-19.png)

- 防止死锁：统一规定先拿左手再拿右手

Philosopher i：
```c
While (true) 
{ 
  wait ( chopstick[i] ); //拿左手
  wait ( chopStick[ (i + 1) % 5] );  //拿右手

  // eat 

  signal ( chopstick[i] ); //放左手
  signal (chopstick[ (i + 1) % 5] );  //放右手

  // think 

  }
```

- 对面的人可以同时吃。这并不是只允许一个人访问rice的（如果想限为一个人的话直接放一把互斥锁得了
- 有死锁：所有人同时拿左手筷，等一圈
  - Solution1：先wait编号小的筷子，再wait编号大的筷子
    - 这样，圈末那个人会反着来，先拿右手筷再拿左手筷。这样等到圈末就能有人拿到一双了（图示：
  - Solution2：或者要求只有x个人能同时拿筷子。（增设一个count信号量）
  - Solution3：再或者，对奇偶编号的人做不同的拿筷顺序规定

# 8. 例题

## 8.1 quiz

![](image/2026-11-29-10-59-29.png)
![](image/2026-11-24-16-43-09.png)
- 故意用彼此的头尾互相覆盖
- 注意这里，load是每一轮for都要执行的。执行顺序应如下

P1|P2|说明
-|-|-
`ld r,total`|-
-|`ld r1,total`|
`inc r`|-|
`sd r,total`|-|
`ld r,total`|-|
`inc r`||
`sd r,total`||这里把`ld`,`inc`,`sd`重复48次。则总共inc了49次
-|`inc r1`|
-|`sd r1,total`|这里total又变为1.直接覆盖了P1那49次inc
`ld r,total`|-|P1读到total为1
-|（49次递增）|至此，P2已经做完了
`inc r`|
`sd r,total`||`total=2`

![](image/2026-11-29-10-50-36.png)
- proposed，假设的；insufficient，不够的
- 如果只有读和写是原子的，则可能在原子读`while(!available)`之后，原子写`available=false`之间上下文切换，导致两个都可以通过while的test

![](image/2026-11-29-10-55-56.png)
- 四个进程各做一个`wait()`，value=-2，有两个进程在等
- P0释放了一个，value=-1，还有一个进程在等
- Semaphore的值为负时，其绝对值代表有多少个进程在waiting queue中
- review：`wait()`的逻辑

```c
wait(S) {
    S->value--;              // 1. 先把信号量的值减 1
    if (S->value < 0) {      // 2. 如果减完后小于 0
        add this process to S->list; // 把当前进程加入等待队列
        block();             // 阻塞当前进程
    }
}
```

>做题注意看清楚进程号啊。。😓
