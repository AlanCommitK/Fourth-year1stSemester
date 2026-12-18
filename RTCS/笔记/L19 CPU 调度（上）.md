---
chapter: L19
status: 已完成
---

# L19 CPU 调度（上）

> [!info] 这一讲讲什么
> 前面几讲讲 CPU 怎样做得更快。这一讲换一个问题：好几个程序都等着用 CPU，CPU 一次只能运行一个，先运行谁？
> 从"先来的先运行"讲起，看这样排有什么毛病，再一步步改出另外六种排法。
> 四份卷合计 24 分：3.1、3.2、6.1 各考过一次画图，3.1 还要算两个平均时间；4.2 考过"饥饿"是什么意思。
> 标着"没有考过"的折叠块可以跳过，不影响后面；Sample Question 和 Tutorial 的英文答案也折着。

## 1 下一个运行谁

### 1.1 CPU 调度器

一个程序启动以后、做完以前，叫一个**进程**（process），排着队、还没轮到运行的也算。
	例如同时开着浏览器和音乐播放器，内存里就有两个进程。
内存里同时放着好几个进程，CPU 一次只能运行其中一个。

只差 CPU 就能运行的进程排成一队，这一队叫**就绪队列**（ready queue）。
	"就绪"是说别的都准备好了，只差 CPU；正在等 I/O 的进程不在这一队里。
操作系统里有一段程序，专门从就绪队列里挑出下一个进程来运行，叫 **CPU 调度器**（CPU scheduler）。
	CPU 调度器只管**马上**由谁运行，所以也叫**短期调度器**（short-term scheduler）。

怎么挑下一个进程，这一讲有如图七种排法（scheduling algorithm，也叫调度算法）。
第一排看按什么挑，第二排再看进程运行到一半，操作系统会不会把 CPU 收回来：
![[L19 七种排法.png]]
蓝色的排法不收回 CPU，挑中的进程一直运行到做完；橙色的排法会收回 CPU；优先级调度两种做法都有。
后面各节就按这张图从左到右讲。

> [!note]- 没有考过：进程、线程、任务，以及任务的三个状态
> 调度器挑的可以是进程，也可以是线程（thread，一个进程里分出来的一条执行路线），统称**任务**（task）。
> 例如音乐播放器是一个进程，里面一个线程读文件，另一个线程放声音，两个线程用同一块内存。
> 同一个进程的几个线程共用内存，交换数据比几个进程之间容易。
> 
> 一个任务有三个状态：**就绪**（ready）只差 CPU，**运行**（running）正在用 CPU，**阻塞**（blocked，也叫等待 waiting）在等别的东西，例如 I/O。
> 下图是什么事会让任务换状态：
> ![[L19 任务的三个状态.png]]
> "分派"是调度器挑中这个任务，把 CPU 交过去；"抢占"是 CPU 被收回；"等待"是任务去等别的东西。
> "等到"是说任务等的东西来了。这时任务先回到就绪，不是马上运行；要是这个任务的优先级正好最高，一回到就绪就被挑中，图上就直接画成从阻塞到运行。

### 1.2 非抢占式与抢占式

上面那张图里，蓝色的排法不收回 CPU，叫非抢占式；橙色的排法会收回 CPU，叫抢占式。调度就分这两大类：

| | **非抢占式**（non-preemptive），也叫协作式（cooperative） | **抢占式**（preemptive） |
| --- | --- | --- |
| CPU 什么时候换给别的进程 | 正在运行的进程自己让出 CPU：做完了，或者要去等 I/O | 操作系统可以强行收回 CPU：分给进程的一小段时间（时间片）用完了，或者来了更该先运行的进程 |
| 好处 | 实现简单；切换少，开销小；同步问题少 | 响应快；公平，没有哪个进程能一直占着 CPU |
| 坏处 | 一个进程能一直占着 CPU，短的、急的进程只能等，要等多久没有保证 | 实现复杂；切换多，开销大；要处理同步问题 |

> "抢占"（preempt）是把 CPU 从正在运行的进程手里抢过来；"协作"是说全靠每个进程自觉让出 CPU。
> 操作系统靠中断收回 CPU，主要是定时器中断（timer interrupt）：定时器每隔一小段时间打断一次正在运行的进程，CPU 转去运行操作系统，操作系统再决定下一个运行谁。
> "切换"是上下文切换（context switch）：存下旧进程的寄存器值，读回新进程的寄存器值。
> "同步"（synchronization）问题：一个进程把共用的数据改到一半，CPU 被收回，另一个进程就会读到改了一半的数据。所以共用的数据要另外加保护。

> [!example]- 英文答案（Sample Q1，和 Tutorial 4 Q1 同题：What is pre-emptive scheduling and non-preemptive scheduling? Briefly describe the pros and cons of the latter）
> the latter 指非抢占式。
> - **Preemptive scheduling**: the operating system **can forcibly interrupt a running process**, when its **time slice expires** or when a **higher-priority process becomes ready**, and give the CPU to another process. It is based on **timer interrupts**.
> - **Non-preemptive (cooperative) scheduling**: once a process has the CPU, it **keeps running until it completes or gives up the CPU voluntarily**, e.g. to wait for I/O.
> - **Pros of non-preemptive scheduling**: **simple to implement**; **few context switches**, so low overhead; **fewer synchronisation problems**, and less prone to deadlock.
> - **Cons**: one process can **monopolise the CPU**, so short or urgent processes have to wait; the **response time cannot be guaranteed**.
>
> 死锁（deadlock）是几个进程各占着一个资源，又都在等对方手里的资源，谁也走不下去。
> 非抢占式的进程占着资源去等 I/O 时，仍然可能死锁，所以写 less prone（不容易），不写 no deadlock。

### 1.3 分派程序

> [!note]- 没有考过：调度器挑好以后，谁把 CPU 交过去
> 把 CPU 交过去的是操作系统里的另一段程序，叫**分派程序**（dispatcher），做的就是上下文切换。
> 从停下一个进程到另一个进程开始运行，中间花的时间叫**分派延迟**（dispatch latency）。这段时间里 CPU 没有做有用的事，所以进程换得越勤，CPU 浪费的时间越多。

## 2 按先后排：先来先服务，以及两个平均时间怎么算

### 2.1 先来先服务（FCFS）

最容易想到的规则是排队：谁先到谁先运行，运行到做完再换下一个。这叫**先来先服务**（first-come, first-served, FCFS）。

例：P1 要运行 24，P2 要运行 3，P3 要运行 3（考题的表不写单位，这里也不写）。
三个进程几乎同时到达，到达时间都记作 0，但有先后。
图 (a) 是 P1 最先到，然后是 P2、P3；图 (b) 是 P2 最先到，然后是 P3、P1：
![[L19 先来先服务的两种次序.png]]
这种图叫**甘特图**（Gantt chart，Gantt 是人名），考试要画的就是它。
	一条横的时间线分成一段一段，每段写上这段时间里运行的是哪个进程，两段交界的地方标上时刻。

### 2.2 周转时间与等待时间怎么算

图 (a) 里，P2 只要运行 3，却等到 24 才开始，27 才做完。
要比较图 (a) 和图 (b) 哪种次序好，得把"等了多久""一共花了多久"算成数。
每个进程用到三个数：
- **到达时间**（arrival time）$A$：这个进程什么时候来排队，题目给；
- **执行时间**（burst time）$B$：这个进程一共要运行多久，题目给；
- **完成时间**（completion time）$C$：这个进程最后一段结束的时刻，从甘特图上读。

两个式子：
$$
\text{周转时间} = C - A, \qquad \text{等待时间} = (C - A) - B
$$
**周转时间**（turnaround time）：从到达到做完，一共多久。
	名字的意思：一件活交进来、做完交出去，算转了一圈（turn around）。
**等待时间**（waiting time）：在就绪队列里排队，一共多久。
	从到达到做完，除去运行的 $B$，剩下的时间都在排队。

图 (a) 用这两个式子算一遍：

| 进程  | 到达 $A$ | 执行 $B$ | 完成 $C$ | 周转 $C - A$ | 等待 $C - A - B$ |
| --- | ------ | ------ | ------ | ---------- | -------------- |
| P1  | 0      | 24     | 24     | 24         | 0              |
| P2  | 0      | 3      | 27     | 27         | 24             |
| P3  | 0      | 3      | 30     | 30         | 27             |

^turnaround-waiting

平均等待时间是 $(0 + 24 + 27)/3 = 17$。
同样算图 (b)，P1、P2、P3 的等待时间是 6、0、3，平均只有 3。
三个进程没有变，只是把长的 P1 从最前面挪到了最后面。

短进程跟在长进程后面白等很久，叫**护航效应**（convoy effect），这是先来先服务的毛病。
	convoy 是车队：整队车都得跟着最慢的那辆车走。

### 2.3 五个指标

> [!note]- 没有考过：比较两种排法，一共看五个指标（scheduling criteria）
>
> | 指标 | 意思 | 希望大还是小 |
> | --- | --- | --- |
> | **CPU 利用率**（CPU utilization） | CPU 忙着的时间占多少 | 大 |
> | **吞吐量**（throughput） | 单位时间里做完几个进程 | 大 |
> | **周转时间**（turnaround time） | 从到达到做完，一共多久 | 小 |
> | **等待时间**（waiting time） | 在就绪队列里排队，一共多久 | 小 |
> | **响应时间**（response time） | 从提交请求到第一次有反应，多久 | 小 |
>
> 手算响应时间时，把第一次拿到 CPU 当作第一次有反应。
> 	和等待时间的区别：CPU 被抢走以后又排队的那一段，算进等待时间，不算进响应时间。
> 	例如一个进程在 0 到达，马上运行到 1，CPU 被抢走，到 10 才接着运行：响应时间是 0，等待时间是 9。
> 	讲实时系统时（L01）也有一个响应时间，要量到所有输出都可以用为止。题目问实时系统，用 L01 的定义；题目比较调度算法，用这里的定义。

## 3 按长短排：SJF 与 SRTF

### 3.1 最短作业优先（SJF）

短的排前面，大家等得少，那就每次都挑最短的。这叫**最短作业优先**（shortest-job-first, SJF），作业（job）在这里就是进程。
画图只看两条：
- **什么时候挑**：CPU 空出来的时候。挑中的进程一直运行到做完，中途不收回 CPU（非抢占式）。
- **按什么挑**：在**已经到达**的进程里，挑执行时间最短的。

^sjf-rule

优点：一组进程同时到达时，用 SJF 排，平均等待时间最小，所以说 SJF 是**最优的**（optimal）。
	排在前面的进程运行多久，后面每个进程就多等多久，所以前面的进程越短越好。
难处：要事先知道每个进程要运行多久。实际的系统只能估计，考题会直接给出执行时间。

> [!example]- 练一道：四个进程都在时刻 0 到达，算平均等待时间
> 执行时间是 P1 6、P2 8、P3 7、P4 3。
> 从短到长排：P4（0–3）→ P1（3–9）→ P3（9–16）→ P2（16–24）。
> P1 到 P4 的等待时间是 3、16、9、0，平均 $(3 + 16 + 9 + 0)/4 = 7$。

#### 真题现场：2023 卷 Q4(d) 非抢占式 SJF

> (d) Consider a set of processes arriving at a computer system with the following burst time requirements. Assume that **Non-Preemptive Shortest-Job-First (SJF)** scheduling is used.

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1      | 0            | 6          |
| P2      | 1            | 4          |
| P3      | 2            | 8          |
| P4      | 3            | 3          |

> (i) Calculate the **completion order** of these processes by providing a **Gantt chart** to illustrate the execution sequence. [8]
> (ii) Calculate the **average turnaround time** for all processes. [2]
> (iii) Calculate the **average waiting time** for all processes. [2]

**(i)** 一步一步排：
1. 时刻 0：只有 P1 到达，P1 一直运行到做完，0–6。
2. 时刻 6：P2、P3、P4 都已到达，执行时间是 4、8、3，挑最短的 P4，6–9。
3. 时刻 9：剩下 P2 和 P3，执行时间是 4、8，挑 P2，9–13。
4. 时刻 13：只剩 P3，13–21。
![[L19 2023 卷 Q4(d) 的甘特图.png]]

**(ii)(iii)** 从图上读出完成时间，列表算：

| 进程 | 到达 $A$ | 执行 $B$ | 完成 $C$ | 周转 $C - A$ | 等待 $C - A - B$ |
| --- | --- | --- | --- | --- | --- |
| P1 | 0 | 6 | 6 | 6 | 0 |
| P2 | 1 | 4 | 13 | 12 | 8 |
| P3 | 2 | 8 | 21 | 19 | 11 |
| P4 | 3 | 3 | 9 | 6 | 3 |

**考场答案**（(i) 还要画出上面的甘特图）：
- (i) Gantt chart: **P1 (0–6) → P4 (6–9) → P2 (9–13) → P3 (13–21)**. **Completion order: P1, P4, P2, P3**.
  At time 0 **only P1 has arrived**, so it runs to completion. At time 6, P2, P3 and P4 are all waiting, so the **shortest job runs first**: P4 (3), then P2 (4), then P3 (8).
- (ii) **Turnaround time = completion time − arrival time**. Average $= (6 + 12 + 19 + 6)/4 =$ **10.75**.
- (iii) **Waiting time = turnaround time − burst time**. Average $= (0 + 8 + 11 + 3)/4 =$ **5.5**.

> [!warning] 两个常见的错
> - 错：一上来就把四个进程从短到长排成 P4、P2、P1、P3。
>   对：时刻 0 只有 P1 到达，P4 要到时刻 3 才来，所以先运行的是 P1。
> - 错：时刻 1 P2 到达，P2 要 4，比 P1 剩下的 5 短，就停下 P1、换成 P2。
>   对：题目写明 Non-Preemptive，所以 P1 要运行到做完。

### 3.2 最短剩余时间优先（SRTF）

给 SJF 加上抢占（中途可以收回 CPU），就是**最短剩余时间优先**（shortest-remaining-time-first, SRTF），也叫 preemptive SJF。
	如果题目只写 SJF，或者写 non-preemptive SJF，仍按 3.1 节做。

和 SJF 比，两条规则都变了：

| | SJF | SRTF |
| --- | --- | --- |
| 什么时候挑 | CPU 空出来的时候 | 每当有进程**到达**，或者有进程**做完** |
| 按什么挑 | 执行时间最短的 | **剩余时间**（还要运行多久）最短的，正在运行的进程也一起比 |

还是 2023 卷那四个进程，图 (a) 用 SJF 排，图 (b) 用 SRTF 排：
![[L19 非抢占式 SJF 与 SRTF 的甘特图.png]]
差别从时刻 1 开始：P2 到达，P2 要 4，P1 还剩 5，P2 更短。
SJF 不收回 CPU，P1 一直运行到 6；SRTF 马上收回 CPU，换成 P2。

#### 真题现场：2025-26 卷 Q4(e)

> (e) Following table shows four processes with their arrival time and burst time.

| Process | Arrival Time | Burst Time |
| --- | --- | --- |
| P1 | 0 | 7 |
| P2 | 1 | 4 |
| P3 | 2 | 2 |
| P4 | 3 | 5 |

> Show the scheduling of all four tasks, using **pre-emptive shortest remaining time first** scheduling algorithm, through a scheduling **Gantt Chart**. [4]

每有一个进程到达或做完，就写一行，把每个进程还剩多少列出来比，剩得最短的运行：

| 时刻 | 发生了什么 | 每个进程还剩多少 | 谁运行 |
| --- | --- | --- | --- |
| 0 | P1 到达 | P1 7 | P1 |
| 1 | P2 到达 | P1 6，P2 4 | P2 抢占 P1 |
| 2 | P3 到达 | P1 6，P2 3，P3 2 | P3 抢占 P2 |
| 3 | P4 到达 | P1 6，P2 3，P3 1，P4 5 | P3 继续 |
| 4 | P3 做完 | P1 6，P2 3，P4 5 | P2 |
| 7 | P2 做完 | P1 6，P4 5 | P4 |
| 12 | P4 做完 | P1 6 | P1，到 18 做完 |

**考场答案**：
![[L19 2025-26 卷 Q4(e) 的甘特图.png]]
- Gantt chart: **P1 (0–1) → P2 (1–2) → P3 (2–4) → P2 (4–7) → P4 (7–12) → P1 (12–18)**.
- Whenever a process **arrives or finishes**, the process with the **shortest remaining time** runs; a shorter new arrival **pre-empts** the running process.

> [!example]- 练一道：SRTF 再算平均等待时间
> P1 到 P4 的到达时间是 0、1、2、3，执行时间是 8、4、9、5。
> 排出来是 P1（0–1）→ P2（1–5）→ P4（5–10）→ P1（10–17）→ P3（17–26）。
> P1 被切成两段，完成时间读最后一段的结束时刻 17。
> P1 到 P4 的等待时间是 $17 - 0 - 8 = 9$、$5 - 1 - 4 = 0$、$26 - 2 - 9 = 15$、$10 - 3 - 5 = 2$，平均 $26/4 = 6.5$。

## 4 按重要程度排：优先级调度

### 4.1 优先级调度（PB）

SJF 和 SRTF 按长短排。
换成按重要程度排，就是**优先级调度**（priority-based scheduling, PB）。
每个进程带一个整数，叫**优先级数**（priority number）。
	**数越小，优先级越高**，题目没有另说就这样理解。
CPU 总是给优先级最高的进程，有两种做法：
- 非抢占式：CPU 空出来的时候，才挑优先级最高的进程来运行；
- 抢占式：来了优先级更高的进程，就从正在运行的进程手里收回 CPU，交给新来的进程。

例：五个进程都在时刻 0 到达。

| 进程 | 执行时间 | 优先级数 |
| --- | --- | --- |
| P1 | 10 | 3 |
| P2 | 1 | 1 |
| P3 | 2 | 4 |
| P4 | 1 | 5 |
| P5 | 5 | 2 |

按优先级数从小到大排：
![[L19 优先级调度的例子.png]]
P1 到 P5 的等待时间是 6、0、16、18、1，平均 $41/5 = 8.2$。
	五个进程同时到达，后来没有新进程，所以抢占式和非抢占式排出来一样。

### 4.2 饥饿与老化

**饥饿**（starvation）：一个就绪的进程一直轮不到 CPU，因为总有别的进程排在这个进程前面。
- 优先级调度里，饿着的是优先级低的进程：只要不断有优先级更高的进程到达，优先级低的进程就可能永远得不到执行。
- SJF 和 SRTF 里，饿着的是长进程：只要不断有更短的进程到达，长进程就一直往后推。

解决办法是**老化**（aging）：一个进程等得越久，就把这个进程的优先级提得越高，迟早会轮到这个进程。
	名字的意思：等待的时间像年龄一样越来越大。

#### 真题现场：2024-25 卷 Q4(d)(ii)

> (ii) What is the concept of "**starvation**" in CPU scheduling? Briefly describe it. [2]

**考场答案**：
- Starvation is when a **ready process waits indefinitely for the CPU**, because the scheduler **keeps choosing other processes** (e.g. higher-priority ones) ahead of it.
- Remedy: **aging**, i.e. gradually **raising the priority** of processes that have waited a long time.

## 5 轮流：轮转（RR）

前面四种排法都可能让一个进程等很久：先来先服务里，短进程要等长进程；SJF、SRTF、优先级调度里，有的进程会一直轮不到 CPU。

**轮转**（round robin, RR）不管长短，也不管重要不重要，大家轮流用 CPU：
- 每个进程一次最多运行一个**时间片**（time quantum，也叫 time slice，记作 $q$，通常是 10–100 毫秒）；
- 时间片用完，进程还没做完，CPU 就被收回，这个进程排到就绪队列的末尾，换队首的进程运行；
- 进程不到一个时间片就做完了，CPU 立刻交给队首的进程；
- 新到达的进程排到就绪队列的末尾，不打断正在运行的进程。

例：$q = 4$，还是 2.1 节的三个进程，都在时刻 0 到达，按 P1、P2、P3 排队，执行时间是 24、3、3：
![[L19 轮转的例子.png]]
时刻 10 以后只剩 P1。P1 每用完一个时间片就排到队尾，队里只有 P1 自己，于是接着运行。
	同一个进程连着用几个时间片，切开画、合成一段画，说的是同一回事。
P1、P2、P3 的等待时间是 6、4、7，平均 $17/3 \approx 5.67$。

时间片的长短要合适：
- **太长**：每个进程在第一个时间片里就做完，结果和先来先服务一样；
- **太短**：CPU 总在换进程，时间都花在上下文切换（存下旧进程的寄存器值，读回新进程的寄存器值）上。所以 $q$ 要比一次上下文切换的时间长得多。

和 SJF 比，轮转的平均周转时间一般更长，但响应时间（从到达到第一次拿到 CPU）更短。
	队里有 $n$ 个进程，每个进程最多等 $(n - 1)q$ 就能第一次拿到 CPU。

> 一个进程的时间片刚用完，同一时刻又有新进程到达：题目没有规定时，常见的做法是新到的进程先排到队尾，刚用完时间片的进程再排到新到的进程后面。

> [!example]- 练一道：轮转，几个进程到达时间不同
> 用 2023 卷那四个进程：P1 到 P4 的到达时间是 0、1、2、3，执行时间是 6、4、8、3，时间片 $q = 2$。
> 时刻 2，P1 的时间片用完，P3 也正好到达。P2 早就在队里，P3 排到 P2 后面，P1 再排到 P3 后面，队列是 P2、P3、P1。
> 甘特图是 P1（0–2）→ P2（2–4）→ P3（4–6）→ P1（6–8）→ P4（8–10）→ P2（10–12）→ P3（12–14）→ P1（14–16）→ P4（16–17）→ P3（17–21）。
> P1 到 P4 的周转时间是 16、11、19、14，平均 15；等待时间是 10、7、11、11，平均 9.75。

## 6 先分队，再排：多级队列与多级反馈队列

### 6.1 多级队列（MLQ）

同一个系统里，有的进程要马上有反应，有的进程慢慢算就行，用同一种排法照顾不过来。

**多级队列**（multilevel queue, MLQ）按进程的类型或优先级，把进程分到几个队列里。
"多级"是说这几个队列的优先级有高有低。
	例如正在和人交互的程序放进优先级高的队列，在后台慢慢算的程序放进优先级低的队列。

规则有两层：
- **队列之间看优先级**：优先级高的队列里只要有进程，就先运行那里的进程。
  比如优先级低的队列里的进程正在运行时，优先级高的队列来了新进程，CPU 就被收回，交给新来的进程。
- **队列里面用自己的排法**：比如一个队列用轮转，另一个队列用先来先服务，定好以后不变。

#### 真题现场：2024-25 卷 Q4(d)(i)

> (d) CPU scheduling is the basis for multiprogrammed operating systems. Answer the flowing questions:
> (i) Consider the five processes listed in the table below for **multilevel queue scheduling**. **Queue 1 has a higher priority** than Queue 2. **Round Robin** scheduling (**Time Quantum = 2**) is used in **Queue 1**, while **FCFS** (First Come First Serve) is used in **Queue 2**. Plot a **Gantt chart** to show the sequence and execution times of the processes listed. [6]

| Process | Arrival Time | CPU Burst Time | Queue Number |
| --- | --- | --- | --- |
| P1 | 0 | 3 | 1 |
| P2 | 0 | 5 | 2 |
| P3 | 3 | 4 | 1 |
| P4 | 10 | 5 | 2 |
| P5 | 10 | 3 | 1 |

先按队列把进程分成两行，队列 1 有 P1、P3、P5，队列 2 有 P2、P4，再一步一步排：
1. 时刻 0：先运行队列 1 的 P1。
   时刻 2，P1 的时间片用完，排到队列 1 的队尾；队列 1 里只有 P1，所以 P1 接着运行，到 3 做完。
2. 时刻 3：P3 到达队列 1，用两个时间片，3–5、5–7，做完。
3. 时刻 7：队列 1 空了，轮到队列 2 的 P2。
4. 时刻 10：P5 到达队列 1，P2 才运行了 3，CPU 就被收回。P5 运行到 13 做完。
5. 时刻 13：队列 1 又空了，回到队列 2。P2 在时刻 0 到达，P4 在时刻 10 到达，先来先服务，所以先运行 P2 剩下的 2，到 15；再运行 P4，到 20。

**考场答案**（画最下面一行）：
![[L19 2024-25 卷 Q4(d)(i) 的甘特图.png]]
- Gantt chart: **P1 (0–3) → P3 (3–7) → P2 (7–10) → P5 (10–13) → P2 (13–15) → P4 (15–20)**.
- **Between queues**: a Queue 2 process runs **only when Queue 1 is empty**, and it is **pre-empted** when a process enters Queue 1 (P5 pre-empts P2 at time 10).
- **Inside Queue 2 (FCFS)**: P2 arrived before P4, so **P2 resumes first** at time 13.

> [!warning] 两个常见的错
> - 错：时刻 10 让 P2 一直运行到做完，理由是先来先服务不抢占。
>   对：先来先服务只管队列 2 里面的先后；P5 进了优先级更高的队列 1，P2 就要让出 CPU。
> - 错：时刻 2 P1 的时间片用完，就换成队列 2 的 P2。
>   对：P1 只是排到队列 1 的队尾；队列 1 空了，才轮到队列 2。

> [!example]- 练一道：四个进程分在两个队列，再算两个平均时间
> 规则和上面那道真题一样：队列 1 优先级高，用轮转，时间片为 2；队列 2 用先来先服务。
>
> | 进程 | 到达时间 | 执行时间 | 队列 |
> | --- | --- | --- | --- |
> | P1 | 0 | 4 | 1 |
> | P2 | 0 | 3 | 1 |
> | P3 | 0 | 8 | 2 |
> | P4 | 10 | 5 | 1 |
>
> ![[L19 多级队列的例子.png]]
> 甘特图是 P1（0–2）→ P2（2–4）→ P1（4–6）→ P2（6–7）→ P3（7–10）→ P4（10–15）→ P3（15–20）。
> P1 到 P4 的周转时间是 6、7、20、5，平均 9.5；等待时间是 2、4、12、0，平均 4.5。

### 6.2 多级反馈队列（MLFQ）

多级队列里，进程分到哪个队列就一直待在哪个队列。只要优先级高的队列不断来新进程，优先级低的队列里的进程就会饥饿（一直轮不到 CPU）。
**多级反馈队列**（multilevel feedback queue, MLFQ）让进程可以换队列：
- 用完时间片还没做完的进程，降到低一级的队列；
- 在低一级的队列里等得太久的进程，升到高一级的队列，这就是 4.2 节的老化。

"反馈"是说：看进程用 CPU 的表现，反过来调整这个进程的优先级。

例：三个队列，优先级从左到右越来越低，新来的进程先进 Q1：
![[L19 多级反馈队列.png]]
图里的 8 毫秒、16 毫秒是时间片。
一个要运行 30 毫秒的进程，在 Q1 运行 8，没做完，降到 Q2；在 Q2 再运行 16，还没做完，降到 Q3；剩下的 6 在 Q3 做完。
只要运行 5 毫秒的进程，在 Q1 里就做完了。
用这种办法，不用事先知道执行时间，也能让短进程先做完。

> [!note]- 没有考过：造一个多级反馈队列，要先定下五样
> 用上面的例子对着看：
> - 有几个队列：3 个。
> - 每个队列用什么排法：Q1、Q2 用轮转，时间片是 8 毫秒、16 毫秒；Q3 用先来先服务。
> - 什么时候让进程降一级：用完时间片还没做完的时候。
> - 什么时候让进程升一级：等得太久的时候，也就是老化。
> - 新进程到来时，先放进哪个队列：Q1。

> [!example]- 英文答案（Tutorial 2 Q27：为什么偏向最近少用 CPU 的程序，就是偏向 I/O-bound 的程序，又不会让 processor-bound 的程序永远得不到 CPU）
> I/O-bound（I/O 密集）的程序大部分时间在等 I/O，每次只用一小会儿 CPU；processor-bound（处理器密集）的程序一直在算。
> 题目说的是一种优先运行"最近用 CPU 少的程序"的调度算法。多级反馈队列就有这个效果：很少用完时间片的进程，一直留在优先级高的队列里。
> - **I/O-bound programs use relatively little processor time**, so they are **favoured** by the algorithm.
> - If a processor-bound process is denied the processor for long enough, it **has not used the processor in the recent past**, so the same algorithm **will then give it the processor**. It is **never permanently denied**.

## 7 七种排法放在一起

拿到题先认出是哪一种排法，再看什么时候挑、按什么挑：

| 排法 | 什么时候挑下一个进程 | 按什么挑 | 毛病 |
| --- | --- | --- | --- |
| **FCFS** 先来先服务 | CPU 空出来 | 到达先后 | 护航效应：短进程跟在长进程后面白等 |
| **SJF** 最短作业优先 | CPU 空出来 | 执行时间最短 | 长进程可能饥饿；要事先知道执行时间 |
| **SRTF** 最短剩余时间优先 | 有进程到达，或有进程做完 | 剩余时间最短 | 长进程可能饥饿；要事先知道执行时间 |
| **PB** 优先级调度 | 非抢占式：CPU 空出来；抢占式：有进程到达，或有进程做完 | 优先级数最小 | 优先级低的进程可能饥饿，用老化解决 |
| **RR** 轮转 | 时间片用完，或进程做完 | 就绪队列的队首 | 时间片太长就成了先来先服务，太短则切换太多 |
| **MLQ** 多级队列 | 优先级高的队列来了进程，就收回 CPU；队列里面看自己的排法 | 先看队列的优先级，再看队列自己的排法 | 优先级低的队列里，进程可能饥饿 |
| **MLFQ** 多级反馈队列 | 和多级队列一样 | 和多级队列一样，但进程可以换队列 | 要先定的东西多：几个队列、时间片多长、什么时候升降 |

题目没有说清的地方，都照这三条做：
- 已经到达的进程都做完了，下一个进程还没到：CPU 空着，甘特图上这一段留空，写 idle。
- 几个进程比出来一样（执行时间、剩余时间或优先级数相同）：先到的进程先运行；到达时间也相同，就按表里从上到下的次序。
- 被收回 CPU 的进程，已经运行过的部分是作数的，所以下次轮到这个进程时，只运行剩下的部分。

## 本讲速记

- **两个式子**：周转时间 $= C - A$，等待时间 $= C - A - B$。进程被切成几段时，$C$ 读最后一段的结束时刻。
- **非抢占式 SJF**：CPU 空出来才挑，只在已经到达的进程里挑执行时间最短的，挑中就运行到做完。2023 卷：P1（0–6）→ P4（6–9）→ P2（9–13）→ P3（13–21），平均周转时间 10.75，平均等待时间 5.5。
- **SRTF**：每有进程到达或做完，就比一次剩余时间，剩得最短的运行。2025-26 卷：P1（0–1）→ P2（1–2）→ P3（2–4）→ P2（4–7）→ P4（7–12）→ P1（12–18）。
- **优先级调度**：优先级数最小的先运行。非抢占式等 CPU 空出来才挑；抢占式一来优先级更高的进程，就收回 CPU。
- **轮转**：每个进程一次最多运行一个时间片，没做完就排到队尾；新到的进程也排到队尾，不打断正在运行的进程。
- **多级队列**：队列之间按优先级抢占，队列里面用自己的排法；被收回 CPU 的进程回到先来先服务的队列，仍按到达先后排。2024-25 卷：P1（0–3）→ P3（3–7）→ P2（7–10）→ P5（10–13）→ P2（13–15）→ P4（15–20）。
- **饥饿**：就绪的进程一直轮不到 CPU，因为总有别的进程排在这个进程前面。解决办法是**老化**：等得越久，优先级提得越高。
- **非抢占式与抢占式**：非抢占式的进程自己让出 CPU，简单、切换少，但一个进程能一直占着 CPU；抢占式由操作系统收回 CPU，响应快、公平，但实现复杂、切换多。

---

下一讲 [[L20 CPU 调度（下）]]：任务（task，这里就是进程）必须赶在规定的时间之前做完时，怎样排先后，怎样在运行之前就证明每个任务每次都来得及。

浏览器版（配调度模拟器）：[HTML/L19 CPU 调度（上）.html](HTML/L19%20CPU%20调度（上）.html)
