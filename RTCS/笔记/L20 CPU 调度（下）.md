---
chapter: L20
status: 已完成
---

# L20 CPU 调度（下）

> [!info] 这一讲讲什么
> 上一讲比较七种排法，看的是平均等多久。可是有些任务不能看平均：每一次都必须在规定的时间之前做完，迟一次就可能出事故。
> 这一讲回答两个问题：这样的任务怎样排先后，怎样在运行之前就知道每一次都来得及。
> 四份卷合计 32 分：3.1 到 3.4 共 17 分，3.5 的真题 8 分，4.2 和 4.3 的比较题 7 分。
> 标着"没有考过"的折叠块可以跳过，不影响后面；Sample Question 和 Tutorial 的英文答案也折着。

## 1 每一次都要按时

### 1.1 一辆车上的三个任务

自动驾驶汽车上有三个任务（task，就是上一讲的进程），共用一个 CPU。这是 2024-25 卷 Q1 的题目：
> You are tasked with designing a real-time system for an autonomous vehicle, where the **object detection** task must be completed within a strict deadline of **20 milliseconds** to avoid collision. The system uses **Rate Monotonic Scheduling (RMS)** to manage **three periodic tasks**, one of which is object detection.
> - Task A: Period = 10 ms, Execution time = 3 ms
> - Task B: Period = 20 ms, Execution time = 5 ms
> - Task C: Period = 30 ms, Execution time = 8 ms

B 就是目标检测（object detection）：B 每 20 毫秒来一次，正好是题目给的期限。
B 有一次没有在 20 毫秒之内做完，车就可能撞上去。
	这样的系统叫**硬实时系统**（hard real-time system），错过一次期限就算系统失效。
	看视频的软件错过一次期限，画面卡一下，只是效果变差，这样的系统叫**软实时系统**（soft real-time system）。

上一讲比的是平均等多久。
这里平均等的再短也没有用，因为一次都不能超过期限。所以要回答两个问题：
1. 三个任务怎样排先后（第 2 节）；
2. 怎样在车上路之前，就知道每个任务每一次都来得及（第 3 节）。

第 2、3 节都拿这三个任务来试。

### 1.2 周期、执行时间、截止期限

以目标检测 B 为例：
- **周期**（period）：任务隔多久来一次。B 是 20 毫秒。
	像 A、B、C 这样隔固定的时间来一次的任务，叫**周期任务**（periodic task）。
- **执行时间**（execution time）：任务每来一次，要运行多久。B 是 5 毫秒。
	这里取**最坏情况执行时间**（worst-case execution time, WCET），也就是最慢的那一次要运行多久，因为要保证的是每一次都按时。
- **截止期限**（deadline）：任务最晚什么时候要做完。题目没有另外给，就当作任务下一次来之前要做完，所以 B 每次来了以后，都要在 20 毫秒之内做完。

把 B 画在时间线上：
![[L20 一个周期任务的时间线.png]]
- 黑色向上的箭头是**释放**（release），也叫到达：任务又来了一次，从这一刻起才允许运行。B 在 0、20、40 各释放一次。
- 任务来一次要做的那一份活，叫一个**作业**（job）。作业 1 在 0 释放，先等 A 运行 3 毫秒，再从 3 运行到 8；作业 2 在 20 释放，也先等 A，再从 23 运行到 28。
	为什么让 A 先运行，2.2 节讲。
	上一讲"最短作业优先"里的作业，指的是整个进程，和这里的作业不是一个意思。
- 红色向下的箭头是截止期限：作业 1 要在 20 之前做完，作业 2 要在 40 之前做完。
	20、40 这样写成时刻的，叫**绝对截止期限**（absolute deadline）。

绝对截止期限这样算：**释放的时刻加上周期**。作业 2 在 20 释放，周期是 20，绝对截止期限就是 $20 + 20 = 40$。
	题目的表里如果另有一列 relative deadline（相对截止期限，从释放算起多久之内要做完），就加这一列的数，不加周期。

### 1.3 任务与应用的分类

> [!note]- 没有考过：任务分三类，周期、偶发、非周期
> A、B、C 隔固定的时间来一次，叫周期任务。有的任务不是这样，比如司机什么时候急刹车，谁也不知道。
> 按"下一次什么时候来，事先能知道多少"，任务分三类：
>
> | | 周期任务（periodic） | 偶发任务（sporadic） | 非周期任务（aperiodic） |
> | --- | --- | --- | --- |
> | 什么时候来 | 隔固定的时间来一次 | 时间不固定，但两次之间至少隔多久是知道的 | 时间不固定，隔多久也不知道 |
> | 例子 | 每秒读一次传感器 | 汽车紧急刹车 | 用户按键盘，网络上来了数据 |
> | 截止期限 | 通常是硬的，不能错过 | 硬的 | 可能没有；有也常是软的 |
> | 怎么排 | 按周期排 | 当作每隔最短的间隔就来一次，按周期任务排 | 先算接下这个任务，会不会害别的任务误期，不会才接（admission control）；或者趁别的任务不用 CPU 的时候做（slack stealing） |
>
> 紧急刹车为什么知道"至少隔多久"：踩下、松开、再踩下，总要花时间。
>
> 用英文写：
> - **Periodic**: released at **fixed intervals**, so highly predictable. Example: a sensor reading taken every second.
> - **Sporadic**: released at irregular times, but with a **known minimum time between arrivals**; it has a hard deadline. Example: an emergency brake in a car.
> - **Aperiodic**: released at irregular times with **no known minimum gap**, so unpredictable; it has no deadline or only a soft one. Example: user input, or a network interrupt.

> [!example]- 英文答案（Tutorial 1 Q10：What are the categories of real time applications? Briefly explain their characteristics. Give examples）
> 这题是给整个应用分类，看应用里有多少是周期任务，从"全部都是周期任务"排到"几乎没有周期任务"：
> - **Purely cyclic**（纯周期）: **every task executes periodically**, and the demand for resources hardly changes from period to period. Example: digital controllers, real-time monitors.
> - **Mostly cyclic**（大部分周期）: **most tasks execute periodically**, but the system must also respond to some **external events**, such as fault recovery or external commands. Example: modern avionics, process control systems.
> - **Asynchronous, mostly predictable**（不按周期来，但大体可预测）: **most tasks are not periodic**; the time between executions, or the resources used, may vary a lot, but the variations have **bounded ranges or known statistics**. Example: audio and video streaming over a network.
> - **Asynchronous, unpredictable**（不按周期来，也不可预测）: the tasks react to **asynchronous events** and have **high run-time complexity**. Example: intelligent real-time control systems.

## 2 怎样排先后：RMS 与 EDF

### 2.1 先后不同，结果就不同

三个任务在时刻 0 同时释放，先运行谁？下图试了两种次序，红箭头是 A 的第一个截止期限 10：
![[L20 三个任务的两种先后次序.png]]
- 图 (a) 先 C，再 B，最后 A：A 到 16 才做完，过了截止期限 10。
- 图 (b) 先 A，再 B，最后 C：A 在 3 做完，B 在 8 做完。时刻 10，A 第二次释放，从 C 手里收回 CPU，运行到 13；C 接着运行到 19。三个任务都按时。

所以要给任务定优先级，用上一讲的抢占式优先级调度：
- 任何时刻，都在已经释放、还没做完的任务里，运行优先级最高的那个；
- 有优先级更高的任务释放，就从正在运行的任务手里收回 CPU，交给优先级更高的任务。


优先级按什么定，有两种办法：

| | 优先级按什么定 | 优先级什么时候定 |
| --- | --- | --- |
| **RMS** 速率单调调度 | 任务的**周期**：周期越短，优先级越高 | 运行之前就定好，以后不变 |
| **EDF** 最早截止期限优先 | 作业的**绝对截止期限**：截止期限越近，优先级越高 | 每当有作业释放或做完，就把还没做完的作业重新比一次 |

> [!example]- 英文答案（Sample Q1：What is the primary goal of both Scheduler and Dispatcher in real-time scheduling systems）
> 挑下一个任务的是调度器，把 CPU 交给挑中的任务的是分派程序，和上一讲一样。
> - **Scheduler**: it selects which ready task runs next. Its primary goals are to **maximise CPU utilisation**, **optimise system performance** and **ensure fairness** among competing tasks. In a real-time system, **every deadline must also be met**.
> - **Dispatcher**: it performs the **context switch**: it saves the state of the current task (registers, program counter) and loads the saved state of the new task. Its primary goal is to **actually switch the CPU** from one task's context to another's.

### 2.2 速率单调调度（RMS）

**速率单调调度**（rate monotonic scheduling, RMS）的规则是：**周期越短，优先级越高**。
	速率（rate）是单位时间里来几次，周期越短，速率越高；
	单调（monotonic）是说速率越高，优先级就越高，没有例外。 ^rms-rule

图中 (b) 用的就是 RMS：A、B、C 的周期是 10、20、30，所以优先级是 A 最高，B 其次，C 最低。
	这样定有道理：周期短的任务，下一次来得快，截止期限也近，等不起。

优先级在运行之前就定好，以后不变，这叫**固定优先级**（fixed priority），也叫静态优先级（static priority）。
	截止期限都等于周期时，RMS 是固定优先级的办法里最优的（optimal）：只要有一种固定的定法，能让一组周期任务每一次都按时，RMS 也能。

### 2.3 最早截止期限优先（EDF）

RMS 只看周期，不看谁更急。
看两个任务：T1 每 5 毫秒来一次，每次运行 2 毫秒；T2 每 7 毫秒来一次，每次运行 4 毫秒。
![[L20 同一组任务的 RMS 与 EDF.png]]
时刻 5，T1 第二次释放，这时 T2 还差 1 毫秒没做完：
- 图的上面一行用 RMS：T1 的周期短，优先级高，从 T2 手里收回 CPU，运行到 7。可是 T2 的截止期限就是 7，T2 剩下的 1 毫秒要到 7–8 才做（红框），误期了。
- 图的下面一行换一种排法：T1 的第二个作业，截止期限是 10；T2 的截止期限是 7，T2 更急。让 T2 先做完，两个任务就都来得及。

下面一行用的排法，就是**最早截止期限优先**（earliest deadline first, EDF），规则是：**哪个作业的绝对截止期限最近，就先运行哪个作业**。
- 每当有作业释放或做完，就把还没做完的作业重新比一次。
  新释放的作业截止期限更近，就从正在运行的作业手里收回 CPU。
	截止期限一样近时，先运行哪个都行。
- 同一个任务，每个作业的绝对截止期限都不同，所以任务之间谁先谁后会变，这叫**动态优先级**（dynamic priority）。
- EDF 在动态优先级的办法里是最优的：一组任务只要有任何一种办法能让每一次都按时，EDF 也能。

> EDF 也叫 earliest due date（EDD），又叫 Jackson's algorithm。

> [!example]- 练两道：各画一条 RMS、EDF 的时间线
> **RMS**：T1 执行时间 2、周期 5，T2 执行时间 3、周期 10，画 0–10。
> T1 周期短，优先级高。T1（0–2）→ T2（2–5）→ 时刻 5，T1 第二次释放，T1（5–7）→ 空闲（7–10）。
>
> **EDF**：T1 执行时间 1、周期 4，T2 执行时间 3、周期 6，画 0–12。
> 1. 时刻 0：T1 的截止期限是 4，T2 的截止期限是 6，先运行 T1（0–1），再运行 T2（1–4）。
> 2. 时刻 4：T1 第二次释放，运行 4–5。5–6 没有作业，CPU 空闲。
> 3. 时刻 6：T2 第二次释放，截止期限是 $6 + 6 = 12$，开始运行。
> 4. 时刻 8：T1 第三次释放，截止期限是 $8 + 4 = 12$，和 T2 一样近，先运行哪个都行。这里让 T2 运行到 9，T1 再运行 9–10。最后空闲 10–12。

## 3 怎样提前知道来得及

在运行之前，判断所有任务是不是每一次都能按时做完，叫**可调度性分析**（schedulability analysis）。
每一次都能按时，就说这组任务**排得下**，英文是 schedulable（可调度的）。

办法有三种，从省事到费事：
1. 算 CPU 利用率，看有没有超过一个界限，这个界限叫**上界**（3.1、3.2）；
2. 算每个任务最久要多久才做完（3.3）；
3. 把时间线画出来（3.5）。

先用第 1 种办法；第 1 种办法说不准，再用第 2 种或第 3 种。
	3.4 节讲的不是办法，是第 1 种办法说不准时，怎样改设计。

### 3.1 算 CPU 利用率

一个任务占用 CPU 的比例，是执行时间除以周期。A 每 10 毫秒运行 3 毫秒，占 $3/10$。
所有任务的比例加起来，就是 CPU 的总**利用率**（utilization）：
$$
U = \sum_{i=1}^{n} \frac{C_i}{T_i}
$$
^cpu-utilization

$C_i$ 是任务 $i$ 的执行时间，$T_i$ 是任务 $i$ 的周期，$n$ 是任务个数。
	上一讲的 $C$ 是完成时间，执行时间记作 $B$；这里的 $C$ 是执行时间（computation time 的首字母）。

#### 真题现场：2024-25 卷 Q1(c)

> c) Calculate the **total CPU utilization** when running these three tasks. [5]

**考场答案**：
- $U = \sum C_i/T_i$, where $C_i$ is the **execution time** and $T_i$ is the **period** of task $i$.
- $U = \dfrac{3}{10} + \dfrac{5}{20} + \dfrac{8}{30} = 0.300 + 0.250 + 0.267 =$ **0.817 (81.7%)**.
- Since $U < 1$, the CPU is **not overloaded**.

### 3.2 把利用率和上界比

$U > 1$，要做的活比时间还多，怎么排都排不下。
$U \le 1$ 就一定排得下吗？两种排法不一样：
- **EDF**：只要 $U \le 1$，就一定排得下。
- **RMS**：$U$ 不超过 $n(2^{1/n} - 1)$，才能保证排得下。$n$ 是任务个数。
	$n(2^{1/n} - 1)$ 就是 RMS 的上界（EDF 的上界是 1），英文叫 schedulability bound：要保证排得下，利用率最高能到这个数。

^rms-bound

3 个任务时，RMS 的上界是 0.780，结论分成几段（横轴是利用率 $U$）：
![[L20 利用率落在哪一段.png]]
RMS 中间那一段"说不准"：$U$ 超过 0.780、但不超过 1，RMS 可能排得下，也可能排不下，要再查，也就是算每个任务最久要多久才做完，或者把时间线画出来。
	同样是说不准，汽车的三个任务 $U \approx 0.817$，后面会算出用 RMS 排得下；2.3 节那两个任务 $U \approx 0.971$，用 RMS 就误期了。

拿 $U$ 和上界比，叫**利用率检验**（utilization test）。
两种排法的检验，性质也不一样：
- RMS 的检验只是**充分条件**（sufficient condition）：满足了，一定排得下；不满足，光凭这条检验下不了结论。
- EDF 的检验既充分又必要（necessary and sufficient）：满足了，一定排得下；不满足，一定排不下。

RMS 的上界只和任务个数有关，任务越多，上界越低：

| 任务个数 | 1 | 2 | 3 | 4 | 5 | 趋于无穷 |
| --- | --- | --- | --- | --- | --- | --- |
| 上界 | 1 | 0.828 | 0.780 | 0.757 | 0.743 | $\ln 2 \approx 0.693$ |

> 用 RMS 的上界来判断，叫**速率单调分析**（rate-monotonic analysis, RMA）。
> 两条检验都有前提：任务都是周期任务，互相不等待，截止期限等于周期，可以抢占，切换花的时间不计。

#### 真题现场：2024-25 卷 Q1(d)

> d) Calculate the **schedulability bound** when using Rate Monotonic Scheduling (RMS) to manage these three periodic tasks? [3]

**考场答案**：
- For $n$ periodic tasks, the RMS bound is $U_L = n(2^{1/n} - 1)$.
- With $n = 3$: $U_L = 3 \times (2^{1/3} - 1) = 3 \times 0.2599 =$ **0.780 (78.0%)**.
- If $U \le U_L$, RMS is **guaranteed** to meet all deadlines. This is a **sufficient condition**, not a necessary one.

> [!example]- 练一道：利用率没有超过上界
> P1 执行时间 1、周期 8，P2 执行时间 2、周期 5，P3 执行时间 2、周期 10。
> $U = \dfrac{1}{8} + \dfrac{2}{5} + \dfrac{2}{10} = 0.725$，3 个任务的上界是 0.780。
> $0.725 \le 0.780$，用 RMS 一定排得下，不用再查。

> [!example]- 练一道：利用率超过了上界，画出来发现 RMS 排不下
> 2.3 节的两个任务：T1 执行时间 2、周期 5，T2 执行时间 4、周期 7。用 RMS 排得下吗？用 EDF 呢？
> - $U = \dfrac{2}{5} + \dfrac{4}{7} \approx$ **0.971**. This is above the RMS bound for two tasks (0.828) but below 1, so the RMS test gives **no answer**, and the schedule must be checked.
> - **RMS**: T1 0–2, T2 2–5, T1 5–7. At time 7, T2 has run for only 3 of its 4 ms and **misses its deadline**, so the tasks are **not schedulable under RMS**.
> - **EDF**: $U \le 1$, so the tasks are **schedulable under EDF**.

> [!example]- 英文答案（Tutorial 4 Q3：a) Arrange these tasks using Earliest Deadline First (EDF). b) Determine whether the tasks can be scheduled using EDF）
> 四个任务的执行时间和周期是 T1（25，150）、T2（7，40）、T3（10，60）、T4（10，30），截止期限等于周期。
> - (a) EDF runs the task with the **earliest absolute deadline** first. At time 0 all tasks are released together, so the order is **T4 (30), T2 (40), T3 (60), T1 (150)**. The order changes later, because every new job has a new deadline.
> - (b) $U = \dfrac{25}{150} + \dfrac{7}{40} + \dfrac{10}{60} + \dfrac{10}{30} \approx$ **0.842 ≤ 1**, so the tasks **can be scheduled** using EDF.

### 3.3 说不准时，算最坏情况响应时间

汽车的 $U \approx 0.817$，超过了 RMS 的上界 0.780，要一个任务一个任务地查。
查的是：一个任务从释放到做完，最久要多久。这叫**最坏情况响应时间**（worst-case response time, WCRT）。
WCRT 不超过截止期限，这个任务就每一次都按时。
	上一讲的响应时间只量到第一次拿到 CPU；这里量到做完，排队等的时间也算在内。

拿目标检测 B 来算：
1. **谁会耽误 B**：只有优先级更高的 A。C 的优先级比 B 低，B 一释放，就能从 C 手里收回 CPU。
2. **B 什么时候等得最久**：A 和 B 同时释放的时候。
	A 早一点释放，B 来的时候 A 已经做掉一部分；A 晚一点释放，最多也只是打断 B 3 毫秒。
3. **这时 B 什么时候做完**：A 先运行 0–3，B 再运行 3–8，在 8 做完。A 第二次释放要到 10，已经耽误不到 B。
![[L20 三个任务按 RMS 排.png]]

^wcrt-steps

所以 B 的最坏情况响应时间是 $3 + 5 = 8$ 毫秒，不超过 20 毫秒，每一次都来得及。
	从同一张图上读出，A 的最坏情况响应时间是 3 毫秒，C 是 19 毫秒，也都按时。
	所有任务同时释放时，每个任务的第一个作业等得最久。所以只想知道排不排得下，画到每个任务的第一个作业都做完，就够了。

> WCRT 和前面的 WCET（最坏情况执行时间）只差一个字母：B 的 WCET 是 5，只算占用 CPU 的时间；B 的 WCRT 是 8，还加上等 A 的 3。

#### 真题现场：2024-25 卷 Q1(e)

> e) Can the **object detection** task in the given system be completed **without missing its deadline**? If yes, justify your answer with a clear explanation. If not, give reason. [4]

**考场答案**：
- **Yes.** Object detection is **Task B**, because its period of 20 ms equals the required deadline.
- $U = 0.817 > 0.780$, so the RMS utilization test gives **no guarantee**. However, the test is only a **sufficient condition**: exceeding the bound **does not mean that a deadline will be missed**.
- Under RMS, a shorter period means a higher priority (A > B > C), so **only Task A can delay Task B**. In the **worst case**, A and B are released together: A runs 0–3 ms, then B runs 3–8 ms. So the **worst-case response time of B is 8 ms ≤ 20 ms**, and B always meets its deadline.

> [!warning] 最容易错的一步：看到超过上界，就答 No
> 超过上界，只说明利用率检验下不了结论，不说明任务会误期。

### 3.4 改设计，让检验也通过

现在的设计其实已经都按时（3.3 节查过），只是 $U$ 超过了上界，检验给不出保证。
检验比的是 $U = \sum C_i/T_i$ 和上界，所以有下表四种改法，前三种让 $U$ 变小，最后一种让上界变高。
目标检测 B 的期限是题目定死的，所以下面不动 B，拿 C 来改：

| 改什么 | 怎么改 | 改完以后 |
| --- | --- | --- |
| C 的执行时间 | 优化 C 的程序，从 8 毫秒减到 6 毫秒 | $U = 0.3 + 0.25 + 0.2 = 0.75 \le 0.780$ |
| C 的周期 | 如果应用允许，从 30 毫秒拉长到 40 毫秒 | $U = 0.3 + 0.25 + 0.2 = 0.75 \le 0.780$ |
| 处理器 | 换一个快到 1.05 倍的处理器，三个执行时间一起变短 | $U = 0.817 / 1.05 \approx 0.778 \le 0.780$ |
| 排法 | 不用 RMS，改用 EDF，上界变成 1 | $U = 0.817 \le 1$ |

^redesign-options

#### 真题现场：2024-25 卷 Q1(f)

> f) **Redesign or optimize** the system so that **all tasks meet their deadlines**. [5]

**考场答案**：
- The worst-case response times under RMS are A 3 ms ≤ 10 ms, B 8 ms ≤ 20 ms and C 19 ms ≤ 30 ms, so the tasks already meet their deadlines. But $U = 0.817$ exceeds the RMS bound 0.780, so the test gives **no guarantee**. Any one of these changes gives a **guaranteed** design:
- **Reduce the execution time**: optimise Task C from 8 ms to 6 ms: $U = \dfrac{3}{10} + \dfrac{5}{20} + \dfrac{6}{30} = 0.75 \le 0.780$.
- **Lengthen the period**: if the application allows, change the period of Task C from 30 ms to 40 ms: $U = \dfrac{3}{10} + \dfrac{5}{20} + \dfrac{8}{40} = 0.75 \le 0.780$.
- **Use a faster processor**: a processor 1.05 times as fast gives $U = 0.817 / 1.05 \approx 0.778 \le 0.780$.
- **Switch to EDF**: the bound becomes 1, and $0.817 \le 1$.

### 3.5 画时间线

第 3 种办法，是把时间线（也就是上一讲的甘特图）一直画下去，看每个作业是不是都按时。
画到什么时候为止？画到所有周期的**最小公倍数**。
	到了那一刻，前面的作业都做完了，所有任务又同时释放，情形和时刻 0 一样，后面只是重复。
从 0 到最小公倍数的这一段，叫**超周期**（hyperperiod）。例如汽车的三个周期是 10、20、30，超周期是 60。 ^hyperperiod

#### 真题现场：2022 卷 Q4(c)(ii)(iii) 四个周期任务

> (c) Consider the problem of scheduling the following sets of tasks (assume that **all tasks arrive at time 0**).
>
> Table Q4(c)

| Task | Period | Execution Time |
| --- | --- | --- |
| A | 20 | 5 |
| B | 60 | 10 |
| C | 40 | 10 |
| D | 30 | 5 |

> (ii) What is the **utilization** of a single processor running the tasks? [3]
> (iii) Find an **RMS schedule** for the tasks. [5]

**(ii)** 每个任务用执行时间除以周期，再加起来，得 $5/6 \approx 0.833$。
	4 个任务的上界是 0.757，$0.833 > 0.757$，检验说不准，所以 (iii) 要画出来看。

**(iii)** 分三步：
1. **定优先级**：周期越短越高，A（20）> D（30）> C（40）> B（60）。
2. **定画多长**：20、30、40、60 的最小公倍数是 120，画 0–120。
3. **一段一段排**：每个时刻，在已经释放、还没做完的作业里，运行优先级最高的；优先级更高的任务一释放，就从正在运行的作业手里收回 CPU。
	例如时刻 20，A 释放，运行 20–25；25 轮到 B；时刻 30，D 释放，D 的优先级比 B 高，收回 CPU，运行到 35；B 再运行剩下的 5，到 40 做完。

^rms-drawing-steps

下图上面四行各是一个任务，向上的箭头是这个任务的释放；最下面一行把四行合起来，就是要画的时间线：
![[L20 2022 卷 Q4(c) 的 RMS 调度.png]]

**考场答案**（(iii) 要画出图上最下面那一行）：
- (ii) $U = \dfrac{5}{20} + \dfrac{10}{60} + \dfrac{10}{40} + \dfrac{5}{30} = \dfrac{5}{6} \approx$ **0.833 (83.3%)**.
- (iii) **Priorities** (shorter period = higher priority): **A > D > C > B**. The **hyperperiod** is the least common multiple of 20, 30, 40 and 60, i.e. **120**.
  Schedule: A 0–5, D 5–10, C 10–20, A 20–25, B 25–30, **D 30–35 (pre-empts B)**, B 35–40, A 40–45, C 45–55, idle 55–60, A 60–65, D 65–70, B 70–80, A 80–85, C 85–90, **D 90–95 (pre-empts C)**, C 95–100, A 100–105, idle 105–120.
  **All jobs meet their deadlines.**

#### 同一张表，改用 EDF 排

四份卷没有考过画 EDF 的时间线。和画 RMS 比，只改两步：
- 第 1 步不定优先级，改成算每个作业的绝对截止期限：释放的时刻加上周期。
- 第 3 步改成：每当有作业释放或做完，就在已经释放、还没做完的作业里，运行绝对截止期限最近的。

排出来，只有两处和 RMS 不一样：
- 时刻 30，D 释放，D 的绝对截止期限是 $30 + 30 = 60$；正在运行的 B 也是 60。一样近，B 不用让出 CPU，一直运行到 35，D 再运行 35–40。
- 时刻 90，D 释放，D 的绝对截止期限是 $90 + 30 = 120$；正在运行的 C 也是 120。C 一直运行到 95，D 再运行 95–100。

> [!note]- 没有考过：不画图，用式子算出 B 的最坏情况响应时间
> 3.3 节里，汽车的 B 只会被 A 耽误，心算就行。2022 卷的 B 周期最长，优先级最低，A、D、C 都会耽误 B，而且会来好几次，就用一个式子算：
>
> $$
> R_i = C_i + \sum_{j} \left\lceil \frac{R_i}{T_j} \right\rceil C_j
> $$
>
> $R_i$ 是任务 $i$ 的最坏情况响应时间，$j$ 取遍所有优先级比任务 $i$ 高的任务；$\lceil R_i/T_j \rceil$ 是从 0 到 $R_i$ 这段时间里，任务 $j$ 释放了几次。
> $\lceil\ \rceil$ 是向上取整：$35/20 = 1.75$，取 2，因为任务 A 在 0 和 20 各释放一次。
> 式子两边都有 $R_i$，所以先猜一个数代进右边，算出新的数，再代进去，直到不变。
> 先猜四个任务各运行一次，$R = 10 + 5 + 5 + 10 = 30$：
> - 30 之内，A 释放 2 次，D 释放 1 次（正好在 30 的那一次不算），C 释放 1 次：$R = 10 + 10 + 5 + 10 = 35$；
> - 35 之内，A 释放 2 次，D 释放 2 次，C 释放 1 次：$R = 10 + 10 + 10 + 10 = 40$；
> - 40 之内，A 释放 2 次，D 释放 2 次，C 释放 1 次：$R = 40$，不再变化。
>
> B 的最坏情况响应时间是 40，不超过周期 60，和图上 B 的第一个作业在 40 做完一致。

## 4 RMS 与 EDF 比较

### 4.1 比较表

| 比什么 | RMS | EDF |
| --- | --- | --- |
| 优先级按什么定 | 任务的周期，越短越高 | 作业的绝对截止期限，越近越高 |
| 优先级什么时候定 | 运行之前定好，以后不变（固定优先级） | 每个作业释放或做完时重新算（动态优先级） |
| 怎样检验排不排得下 | $U \le n(2^{1/n} - 1)$，任务多时约 69%；只是充分条件 | $U \le 1$；既充分又必要 |
| 在什么范围里最优 | 固定优先级的办法里最优 | 任何办法排得下的，EDF 都排得下 |
| 怎样抢占 | 周期更短的任务一释放，就收回 CPU | 截止期限更近的作业一释放，就收回 CPU |
| 运行时的开销 | 小，优先级只算一次 | 大，优先级要一直重算 |
| 过载（$U > 1$）时怎样 | 可预测：先误期的是优先级低的任务 | 不可预测：谁误期说不准，可能一个接一个误期 |
| 主要用在哪里 | 商用的实时操作系统，因为简单、行为确定 | 更高级或学术性的系统，为了把 CPU 用满 |

> EDF 过载时为什么会一个接一个误期：已经迟了的作业，截止期限最早，仍然排在最前面占着 CPU，把后面本来来得及的作业也拖迟。这叫**多米诺效应**（domino effect）。

### 4.2 真题现场：2025-26 卷 Q4(f) EDF 比 RMS 好在哪里

> (f) Earliest deadline first scheduling algorithm is used in real time operating system implementation, what are its **advantages over rate monotonic scheduling algorithm**. [4]

**考场答案**：
- **Higher CPU utilization**: EDF meets all deadlines as long as $U \le 1$, so the CPU can be used **up to 100%**. RMS only guarantees $U \le n(2^{1/n} - 1)$, about **69%** for many tasks.
- **Optimality**: if a task set can be scheduled by **any** algorithm, it can be scheduled by EDF. RMS is optimal **only among fixed-priority** algorithms.
- **Simple and exact test**: for EDF, $U \le 1$ is both **necessary and sufficient**. The RMS bound is only sufficient; when it is exceeded, further analysis is needed.
- **Flexibility**: EDF can handle **periodic, aperiodic and sporadic tasks**, because it only looks at deadlines. RMS needs fixed periods.

> aperiodic、sporadic 是不按固定周期来的任务，例如用户按键盘、汽车紧急刹车。

### 4.3 真题现场：2022 卷 Q4(c)(i) 从实现角度比较

> (i) From an **implementation perspective**, what are the **advantages/disadvantages** of an RMS vs an EDF scheduler? [3]

从实现角度看，比的是三样：调度器好不好写，运行时**多花**多少 CPU 时间，过载时能不能预料谁会误期。
RMS 这三样都好，代价是能保证的利用率低；EDF 正好反过来。

**考场答案**：
- **RMS, advantages**: priorities are **fixed at design time**, so it is **simple to implement**, has **low run-time overhead**, and is **predictable under overload** (low-priority tasks miss their deadlines first).
- **RMS, disadvantage**: **lower guaranteed CPU utilization**, $U \le n(2^{1/n} - 1)$, about 69% for many tasks.
- **EDF** is the opposite: it can use the CPU **up to 100%**, but it must **recompute priorities** whenever a job arrives or completes, so it is **more complex to implement**, its **run-time overhead is higher**, and it is **unpredictable under overload**.

### 4.4 Sample Question 第二问：两条利用率不等式

> [!example]- 英文答案（Sample Q2：Compare Rate-Monotonic vs Earliest Deadline First schedulability regarding utilization inequality formula）
> - **RMS**: $U = \sum C_i/T_i \le n(2^{1/n} - 1)$. The bound **falls from 1 towards $\ln 2 \approx 0.693$** as the number of tasks grows. It is **only a sufficient condition**: if $U$ is above the bound, the test gives no answer, and the schedule has to be checked in another way.
> - **EDF**: $U = \sum C_i/T_i \le 1$, **whatever the number of tasks**. It is **both necessary and sufficient**, so the CPU can be used up to 100%.
> - **Comparison**: a task set with $n(2^{1/n} - 1) < U \le 1$ is **guaranteed schedulable by EDF, but not guaranteed by RMS**.
>
> 下图横轴是任务个数，蓝线是 RMS 的上界，橙线是 EDF 的上界；菱形是三组任务的利用率，"练习"是 3.2 节折叠块里的那组：
> ![[L20 RMS 与 EDF 的利用率界.png]]

## 5 资源、死锁与中断

前面的检验都假设任务互相不等待，切换不花时间。
真实的系统里，任务会争资源，也会被中断打断，都会推迟做完的时刻。

### 5.1 资源分配与资源预留

> [!note]- 没有考过：任务争资源怎么办
> 实时任务会争三样东西：CPU 时间、内存、I/O 设备。争不到就要等，等久了就误期。
> 所以资源要事先分配好，这叫**资源分配**（resource allocation）。
> 一种办法是**资源预留**（resource reservation）：给最要紧的任务留出一份 CPU 时间，别的任务再多，也不能占用留出来的这一份。例如每 20 毫秒里，总给目标检测留出 5 毫秒。

### 5.2 死锁，以及互斥量与信号量

> [!example]- 没有考过：死锁是什么，和饥饿有什么区别（Tutorial 4 Q2：Briefly explain the terms deadlock and starvation. What is/are their difference(s)?）
> 进程 1 已经占着打印机，还要扫描仪；进程 2 已经占着扫描仪，还要打印机。两个进程都不放手，就永远等下去，这叫**死锁**（deadlock）。
> 下图的资源 1 是打印机，资源 2 是扫描仪，四个箭头连成一圈：
> ![[L20 死锁的圈.png]]
> 饥饿（starvation，上一讲讲过）不一样：资源一次次空出来，只是每次都给了别的进程，总轮不到饿着的那个进程。
> - **Deadlock**: a set of processes are all **blocked**, because **each holds a resource and waits for a resource held by another** process. None of them can proceed or release its resource.
> - **Starvation**: a process is **never given the resource it needs** (including CPU time), although the resource repeatedly becomes available, because it is **always allocated to other processes** (e.g. higher-priority ones).
> - **Difference**: in deadlock **no process makes progress**, because the resources are never released. In starvation **the system as a whole makes progress**, but one process keeps missing out.

> [!note]- 没有考过：互斥量与信号量
> 几个进程，或者一个进程里的几个线程，要用同一样东西，就要规定谁先用、谁等着，这叫**同步**（synchronization）。操作系统提供两种工具：
> - **互斥量**（mutex）像试衣间的锁：进去锁上，出来打开，一次只进一个人，谁锁的谁打开。
>   名字是 mutual exclusion（互相排斥）的缩写：一个线程在用，别的线程就不能用。
> - **信号量**（semaphore）像停车场门口的数字牌：写着还剩几个车位，进一辆减一，出一辆加一，减到 0 就在门口等。
>   名字的意思是信号：数字加一，等于告诉门口在等的车，有空位了。
>
> | | 互斥量（mutex） | 信号量（semaphore） |
> | --- | --- | --- |
> | 管几份资源 | 一份，例如一块共用的内存 | 一组，例如六个缓冲区 |
> | 记着什么 | 锁着、没锁着两种状态 | 一个计数器：还剩几份资源 |
> | 谁能放开 | 加锁的那个线程 | 任何线程都可以把计数器加一 |
>
> 用英文写：
> - A **mutex** is a **locking mechanism**: only **one thread** can access the resource at a time, and the thread that locks it must unlock it.
> - A **semaphore** is a **signalling mechanism**: a **counter** controls access to a **pool of resources**, and any thread can signal (increment) it.

### 5.3 抢占与中断处理

> [!note]- 没有考过：中断延迟
> 抢占让紧急的任务不用等，截止期限严格时离不开抢占。
> **中断**（interrupt）也会打断正在运行的任务，让 CPU 先去处理更急的事。
> 中断来了，CPU 不能马上开始处理：先要弄清是哪一种中断，再做上下文切换（存下旧任务的寄存器值），然后才运行**中断服务程序**（interrupt service routine, ISR）。
> 从中断到来，到中断服务程序开始运行，这一段叫**中断延迟**（interrupt latency）。实时系统要求中断延迟有上限，不然说不准最晚什么时候有反应。

## 本讲速记

- **RMS**：周期越短，优先级越高，运行之前定好。**EDF**：绝对截止期限越近，优先级越高，一直重新比。两种都是抢占式的。
- **利用率**：$U = \sum C_i/T_i$，执行时间除以周期，再加起来。
- **RMS 的上界**：$n(2^{1/n} - 1)$，1 到 4 个任务依次是 1、0.828、0.780、0.757，任务很多时是 0.693。$U$ 不超过上界，一定排得下；超过上界、但不超过 1，说不准，要算每个任务的最坏情况响应时间，或者画时间线；超过 1，一定排不下。
- **EDF 的上界**：1。不超过 1 一定排得下，超过 1 一定排不下。
- **画 RMS 时间线**：定优先级；画到所有周期的最小公倍数；优先级高的任务一释放，就从正在运行的作业手里收回 CPU；看每个作业是不是都在下一次释放之前做完。
- **画 EDF 时间线**：算每个作业的绝对截止期限，等于释放的时刻加上周期；每当有作业释放或做完，就运行绝对截止期限最近的作业。
- **2024-25 卷**：$U = 0.817 > 0.780$；B 只会被 A 耽误，最久 8 毫秒做完，能按时。改设计：缩短执行时间、拉长周期、换更快的处理器、改用 EDF。
- **2022 卷**：$U = 0.833$；优先级 A > D > C > B；画 0–120，全部按时。
- **RMS 与 EDF**：RMS 简单、开销小、过载时可预测，但利用率低；EDF 能把 CPU 用到 100%，也更灵活，但开销大、过载时不可预测。

---

这是本课的最后一讲。

浏览器版（配 RMS 与 EDF 调度计算器）：[HTML/L20 CPU 调度（下）.html](HTML/L20%20CPU%20调度（下）.html)
