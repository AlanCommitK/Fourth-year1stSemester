---
status: 已完成
---

# RTCS 闭卷练习

> [!info] 怎么用
> 四份卷里要算、要画、要写程序的题，主要的类型各放一道。只露题目，答案折在题目下面。
> 前 9 类考过两份卷以上，按 1 分约 1.2 分钟算，一共约 80 分钟。

## 考过两份卷以上的

### 1 浮点数

2025-26 卷 Q1(c)，6 分，约 7 分钟。

> c) The onboard sensors generate data over a large numerical range. The onboard processor converts the sensor data into the **IEEE-754 single-precision** floating-point standard before processing. One of the values received from a sensor is **–45.5625₁₀**. Represent this number in IEEE-754 single-precision floating-point format. **Show all steps clearly** to receive full marks. [6]

> [!example]- 答案
> 1. **Sign**: the number is negative, so S = **1**.
> 2. **Binary magnitude**.
>    45 ÷ 2 = 22 r 1, 22 ÷ 2 = 11 r 0, 11 ÷ 2 = 5 r 1, 5 ÷ 2 = 2 r 1, 2 ÷ 2 = 1 r 0, 1 ÷ 2 = 0 r 1. Read the remainders from last to first: 45 = 101101₂.
>    0.5625 × 2 = 1.125 → 1, 0.125 × 2 = 0.25 → 0, 0.25 × 2 = 0.5 → 0, 0.5 × 2 = 1 → 1. So 0.5625 = 0.1001₂.
>    45.5625 = **101101.1001₂**.
> 3. **Normalise**: 101101.1001₂ = **1.011011001₂ × 2⁵**, so e = 5.
> 4. **Biased exponent**: E = 5 + 127 = 132 = 128 + 4 = **10000100₂**.
> 5. **Mantissa**: drop the leading 1 and pad with zeros to 23 bits: **01101100100000000000000**.
>
> Result: **1 10000100 01101100100000000000000**, which is C2364000 in hex.
>
> 容易错的三处：
> - 把负数取成补码。正负只由 S 表示，其余按绝对值写；
> - 阶码写成 5。要写 5 + 127 = 132；
> - 把小数点前面的那个 1 也写进尾数。那个 1 不存。

出处：L02 [[L02 数制#^ieee754-steps|写成浮点数的五步]]、[[L02 数制#^ieee754-fields|32 位怎么分]]、[[L02 数制#小数：乘 2 取整，正着读|小数怎么写成二进制]]。

### 2 平均 CPI、MIPS、执行时间

2025-26 卷 Q1(d)，13 分，约 16 分钟。

> d) A set of instruction classes from the onboard **2.5 GHz** processor is listed in Table Q1. A benchmark workload runs on this processor with the following instruction classes:

| Instruction Class | Instruction Count (10⁶) | CPI |
| --- | --- | --- |
| Integer arithmetic | 10 | 1 |
| Floating point | 5 | 4 |
| Load/Store | 6 | 3 |
| Branch | 2 | 5 |

> (i) Compute the **average CPI**. [3]
> (ii) Calculate the **MIPS rate** and the **execution time**. [4]
> (iii) Suppose a compiler optimization **reduces floating-point instructions by 40%** but **increases branch instructions by 20%**. Recompute the new average CPI and execution time. [4]
> (iv) **Comment on the trade-off** proposed in part (iii), and suggest if compiler optimization should be adapted or not. [2]

> [!example]- 答案
> **(i)** Total instructions = 10 + 5 + 6 + 2 = 23 × 10⁶.
> Total cycles = 10 × 1 + 5 × 4 + 6 × 3 + 2 × 5 = 58 × 10⁶.
> Average CPI = 58 / 23 = **2.52**.
>
> **(ii)** MIPS = f / (CPI × 10⁶) = (2.5 × 10⁹) / (2.5217 × 10⁶) = **991.4 MIPS**.
> Execution time = total cycles / f = (58 × 10⁶) / (2.5 × 10⁹) = **23.2 ms**.
>
> **(iii)** Floating point: 5 × 0.6 = 3 × 10⁶. Branch: 2 × 1.2 = 2.4 × 10⁶. The other counts do not change.
> Total instructions = 10 + 3 + 6 + 2.4 = 21.4 × 10⁶.
> Total cycles = 10 × 1 + 3 × 4 + 6 × 3 + 2.4 × 5 = 52 × 10⁶.
> New average CPI = 52 / 21.4 = **2.43**.
> New execution time = (52 × 10⁶) / (2.5 × 10⁹) = **20.8 ms**.
>
> **(iv)**
> - Fewer floating-point instructions **save 8 × 10⁶ cycles**; more branches **cost 2 × 10⁶ cycles**.
> - **Adopt it**: the execution time falls from 23.2 to 20.8 ms. But **re-check the worst case**, because extra branches make the timing less predictable.
>
> 容易错：把四个 CPI 直接平均，得 3.25。各类指令的条数不同，要按条数加权。

出处：L03 [[L03 性能#^avg-cpi|平均 CPI]]、[[L03 性能#^mips|MIPS]]、[[L03 性能#^exec-time|执行时间]]、[[L03 性能#^compiler-tradeoff|编译优化划不划算]]。

### 3 Cache 地址划分

2025-26 卷 Q2(c)，8 分，约 10 分钟。

> c) The developed system uses a **two-way set associative** cache of size **16 KB** with a **block size of 32 bytes**. The main memory is **16 MB** and **byte-addressable**.
> (i) Show the division of a 24-bit memory address into **tag, set index, and block offset**. [6]
> (ii) **How many sets** are in the cache? [2]

> [!example]- 答案
> **(i)**
> 1. Block offset: 32 bytes = 2⁵, so **5 bits**.
> 2. Lines = 16 KB / 32 B = 2¹⁴ / 2⁵ = 2⁹ = 512. Two lines per set, so sets = 512 / 2 = 256 = 2⁸, and the set index is **8 bits**.
> 3. Address: 16 MB = 2²⁴ bytes, so 24 bits.
> 4. Tag = 24 − 8 − 5 = **11 bits**.
>
> | Tag | Set index | Block offset |
> | --- | --- | --- |
> | 11 bits (23–13) | 8 bits (12–5) | 5 bits (4–0) |
>
> **(ii)** Sets = 512 lines / 2 ways = **256**.
>
> 容易错：把 512 行当成 512 组，组号写成 9 位。每组有 2 行，组数是行数的一半。

出处：L09 [[L09 高速缓存#^cache-address-steps|四步算各段几位]]、[[L09 高速缓存#^set-and-way|几路与几组]]；L08 [[L08 存储技术#^address-bits|地址一共几位]]。

### 4 DMA 传送时间

2025-26 卷 Q2(d)，5 分，约 6 分钟。

> d) Assume an I/O device requires 200 μs to transfer a block of **1 KB** using programmed I/O. If the same device uses **DMA with a bus speed of 20 MB/s**, calculate the **transfer time**. [5]

> [!example]- 答案
> - Take **1 KB = 1024 bytes** and **20 MB/s = 20 × 10⁶ bytes/s**. Set-up and interrupt overheads are not given, so they are ignored.
> - **Transfer time = data size / bus speed** = 1024 / (20 × 10⁶) = **51.2 μs**.
> - Compared with 200 μs for programmed I/O, DMA is about **3.9 times faster**.
>
> 1 KB 按 1000 字节算，得 50 μs；写明取法就行。

出处：L10 [[L10 输入输出#^dma-time|传送时间的式子]]、[[L10 输入输出#^kb-mb|KB 和 MB 怎么取]]。

### 5 一地址程序

2024-25 卷 Q3(a)(i)，4 分，约 5 分钟。

> (i) Consider the following high-level language instruction: $X = \dfrac{X + Y}{Z}$
> Assume a **one-address** instruction architecture, while a second address implicit and named **accumulator (AC)**, determine required machine instructions to compute the above equation. [4]

> [!example]- 答案
> ```
> LOAD X     ; AC ← X
> ADD  Y     ; AC ← AC + Y
> DIV  Z     ; AC ← AC / Z
> STOR X     ; X  ← AC
> ```
>
> 一地址指令只写一个地址，另一个操作数和结果都在 AC 里：先把 X 装进 AC，最后把 AC 存回 X。

出处：L11 [[L11 指令集的特征与功能（上）#^address-forms|四种地址数]]、[[L11 指令集的特征与功能（上）#^move-instructions|搬数据的指令]]。

### 6 移位与旋转

2024-25 卷 Q3(a)(iii)，5 分，约 6 分钟。

> (iii) Many processors support various shifting and rotating operations, including logical shift, arithmetic shift, and rotate, in addition to bitwise logical operations. Employ the relevant operations for the given input data **10100110** to determine the results of the following operations. [5]
> - **Logical Left Shift** by 2 positions
> - **Logical Right Shift** by 3 positions
> - **Arithmetic Right Shift** by 2 positions
> - **Rotate Left** by 2 positions
> - **Rotate Right** by 1 position

> [!example]- 答案
> | Operation | Result | How |
> | --- | --- | --- |
> | Logical left shift by 2 | `10011000` | `10` is lost on the left, `00` enters on the right |
> | Logical right shift by 3 | `00010100` | `110` is lost on the right, `000` enters on the left |
> | Arithmetic right shift by 2 | `11101001` | the sign bit `1` is copied into the 2 empty positions on the left |
> | Rotate left by 2 | `10011010` | `10` leaves on the left and comes back on the right |
> | Rotate right by 1 | `01010011` | `0` leaves on the right and comes back on the left |
>
> 检查：旋转不丢位，1 的个数不变，原来有 4 个 1，转完还是 4 个。

出处：L12 [[L12 指令集的特征与功能（下）#^shift-table|三种做法对照]]、[[L12 指令集的特征与功能（下）#^arithmetic-shift|算术移位]]、[[L12 指令集的特征与功能（下）#^shift-check|做完怎么自查]]。

### 7 加速比

2022 卷 Q4(b)，8 分，约 10 分钟。

> (b) An application program is executed on a **nine-computer cluster**. A benchmark program took time T on this cluster. Further, it was found that **25% of T** was the time in which the application was running **simultaneously on all nine computers**. For the remaining time, the application had to run on a single computer.
> (i) Calculate the **effective speedup** under the aforementioned condition as compared to executing the program on a single computer. Also, calculate the **percentage of code that has been parallelized** (programmed or compiled so as to use the cluster mode) in the preceding program. [6]
> (ii) Suppose that we are able to effectively use **17 computers rather than 9 computers** on the parallelized portion of the code. Calculate the effective speedup that is achieved. [2]

> [!example]- 答案
> **(i)** On a single computer, the **parallel part** takes 9 × 0.25T = 2.25T and the **serial part** takes 0.75T, so the total time is 3T.
> **Effective speedup** = 3T / T = **3**.
> **Parallelized code** = 2.25T / 3T = **75%**.
>
> **(ii)** With $f = 0.75$ and $N = 17$:
> $$
> \text{Speedup} = \frac{1}{(1 - 0.75) + 0.75/17} = \mathbf{3.4}
> $$
>
> 容易错：把 25% 直接当成 $f$。25% 是在集群上的时间比例；$f$ 要按一台计算机上的总时间 3T 算。

出处：L17 [[L17 多核计算机#^cluster-fraction|题目给的是哪种比例]]、[[L17 多核计算机#^cluster-steps|换算的四步]]、[[L17 多核计算机#^amdahl|Amdahl 定律]]。

### 8 甘特图

2023 卷 Q4(d)，12 分，约 14 分钟。

> (d) Consider a set of processes arriving at a computer system with the following burst time requirements. Assume that **Non-Preemptive Shortest-Job-First (SJF)** scheduling is used.

| Process | Arrival Time | Burst Time |
| --- | --- | --- |
| P1 | 0 | 6 |
| P2 | 1 | 4 |
| P3 | 2 | 8 |
| P4 | 3 | 3 |

> (i) Calculate the **completion order** of these processes by providing a **Gantt chart** to illustrate the execution sequence. [8]
> (ii) Calculate the **average turnaround time** for all processes. [2]
> (iii) Calculate the **average waiting time** for all processes. [2]

> [!example]- 答案
> **(i)**
> ![[L19 2023 卷 Q4(d) 的甘特图.png]]
> Completion order: **P1, P4, P2, P3**.
> At time 0 **only P1 has arrived**, so it runs to completion. At time 6, P2, P3 and P4 are waiting, so the **shortest job runs first**: P4 (3), then P2 (4), then P3 (8).
>
> | Process | Arrival | Burst | Completion | Turnaround | Waiting |
> | --- | --- | --- | --- | --- | --- |
> | P1 | 0 | 6 | 6 | 6 | 0 |
> | P2 | 1 | 4 | 13 | 12 | 8 |
> | P3 | 2 | 8 | 21 | 19 | 11 |
> | P4 | 3 | 3 | 9 | 6 | 3 |
>
> **(ii)** **Turnaround time = completion − arrival**. Average = (6 + 12 + 19 + 6) / 4 = **10.75**.
> **(iii)** **Waiting time = turnaround − burst**. Average = (0 + 8 + 11 + 3) / 4 = **5.5**.
>
> 容易错：时刻 1 P2 到达，就停下 P1 换成 P2。题目写明 Non-Preemptive，P1 要运行到做完。

出处：L19 [[L19 CPU 调度（上）#^sjf-rule|SJF 怎么挑]]、[[L19 CPU 调度（上）#^turnaround-waiting|周转时间与等待时间]]。

### 9 利用率与 RMS 时间线

2022 卷 Q4(c)(ii)(iii)，8 分，约 10 分钟。

> (c) Consider the problem of scheduling the following sets of tasks (assume that **all tasks arrive at time 0**).

| Task | Period | Execution Time |
| --- | --- | --- |
| A | 20 | 5 |
| B | 60 | 10 |
| C | 40 | 10 |
| D | 30 | 5 |

> (ii) What is the **utilization** of a single processor running the tasks? [3]
> (iii) Find an **RMS schedule** for the tasks. [5]

> [!example]- 答案
> **(ii)** $U = \dfrac{5}{20} + \dfrac{10}{60} + \dfrac{10}{40} + \dfrac{5}{30} = \dfrac{5}{6} \approx$ **0.833 (83.3%)**.
>
> **(iii)** **Priorities** (shorter period = higher priority): **A > D > C > B**. 
> The **hyperperiod** is the least common multiple of 20, 30, 40 and 60, i.e. **120**.
> ![[L20 2022 卷 Q4(c) 的 RMS 调度.png]]
> 卷上画最下面那一行就够，时刻标清楚：
> A 0–5, D 5–10, C 10–20, A 20–25, B 25–30, **D 30–35 (pre-empts B)**, B 35–40, A 40–45, C 45–55, idle 55–60, A 60–65, D 65–70, B 70–80, A 80–85, C 85–90, **D 90–95 (pre-empts C)**, C 95–100, A 100–105, idle 105–120.
> **All jobs meet their deadlines.**

出处：L20 [[L20 CPU 调度（下）#^cpu-utilization|CPU 利用率]]、[[L20 CPU 调度（下）#^rms-rule|RMS 的规则]]、[[L20 CPU 调度（下）#^rms-drawing-steps|三步画时间线]]、[[L20 CPU 调度（下）#^hyperperiod|画多长]]。

## 其余的

### 10 两级 Cache 的平均访存时间

2024-25 卷 Q2(b)(ii)(iii)，12 分，约 14 分钟。

> b) The CPU in this health monitoring system has a two-level cache hierarchy. The **L1** cache has an access time of **1 cycle**, while the **L2** cache has an access time of **5 cycles**. The **main memory** access time is **100 cycles**. The miss rate for the L1 cache is **10%**, and the miss rate for the L2 cache (on an L1 miss) is **20%**. The system is executing instructions at a clock speed of **2 GHz**.
> ii) Calculate the **average memory access time (AMAT)**. [6]
> iii) If the system executes **500 million** memory access instructions, how much time (in seconds) will the CPU spend on memory access? [6]

> [!example]- 答案
> **ii)** AMAT = L1 time + L1 miss rate × (L2 time + L2 miss rate × memory time)
> = 1 + 0.10 × (5 + 0.20 × 100) = 1 + 0.10 × 25 = **3.5 cycles**.
> One cycle at 2 GHz is 0.5 ns, so AMAT = 3.5 × 0.5 = **1.75 ns**.
>
> **iii)** Time = 500 × 10⁶ × 1.75 ns = **0.875 s**.
>
> 容易错：把 20% 当成全部访问的比例。20% 只算在 L1 没命中的那 10% 上，真正去主存的是 0.1 × 0.2 = 2%。

出处：L09 [[L09 高速缓存#^amat-two-level|两级 Cache 的式子]]、[[L09 高速缓存#^amat-count|拿 100 次访存来数]]、[[L09 高速缓存#^local-miss-rate|第二级的缺失率按谁算]]。

### 11 中断占掉多少 CPU 时间

2022 卷 Q2(d)，12 分，约 14 分钟。

> (d) Consider a system employing **interrupt-driven I/O** for a particular device that transfers data at an average of **8 KB/s** on a continuous basis.
> (i) Assume that interrupt processing takes about **100 μs** (i.e., the time to jump to the interrupt service routine (ISR), execute it, and return to the main program). Determine what **fraction of processor time** is consumed by this I/O device if it **interrupts for every byte**. [4]
> (ii) Now assume that the device has **two 16-byte buffers** and interrupts the processor **when one of the buffers is full**. Naturally, interrupt processing takes longer because the ISR must transfer 16 bytes. While executing the ISR, the processor takes about **8 μs for the transfer of each byte**. Determine what fraction of processor time is consumed by this I/O device in this case. [4]
> (iii) Now assume that the processor is equipped with a **block transfer I/O instruction** such as that found on the Z8000. This permits the associated ISR to transfer **each byte of a block in only 2 μs**. Determine what fraction of processor time is consumed by this I/O device in this case. [4]

> [!example]- 答案
> Take 8 KB/s = 8000 bytes/s. 三问都是：每秒中断几次 × 每次花多久。
>
> **(i)** One interrupt per byte: 8000 interrupts per second. Fraction = 8000 × 100 μs = 0.8 = **80%**.
>
> **(ii)** One interrupt per 16 bytes: 8000 / 16 = 500 interrupts per second. The 100 μs **already includes the first byte**, so each interrupt takes 100 + 15 × 8 = 220 μs. Fraction = 500 × 220 μs = 0.11 = **11%**.
>
> **(iii)** Each byte takes 2 μs instead of 8 μs, which saves 16 × 6 = 96 μs: 220 − 96 = 124 μs. Fraction = 500 × 124 μs = 0.062 = **6.2%**.
>
> 容易错：(ii) 加 16 个字节。100 μs 里已经搬了第 1 个字节，只多出 15 个。
>
> 8 KB/s 按 8192 字节算，得 81.9%、11.3%、6.3%；写明取法就行。

出处：L10 [[L10 输入输出#^cpu-fraction|占用率的式子]]、[[L10 输入输出#^isr-cost|每次中断要多久]]。

### 12 算术平均与几何平均

2023 卷 Q1(c)，12 分，约 14 分钟。

> (c) In computer organization, performance refers to the speed and efficiency at which a computer system can execute tasks and process data. The following table shows the **execution times, in seconds**, for two different benchmark programs on three different machines A, B, and C.

| Benchmark | A (sec) | B (sec) | C (sec) |
| --- | --- | --- | --- |
| 1 | 20 | 10 | 40 |
| 2 | 40 | 80 | 20 |

> (i) **Suggest a matrix** that can be used to measure and compare these computer systems' performance. **Justify** your selection. [4]
> (ii) Compute the **arithmetic means** value for each system using first **A as the reference** machine and then using **B as the reference** machine. Which machine is the **slowest** based on these two calculations? Based on the calculations and results found, comment if this approach is **realistic or misleading**. [2+1+1]
> (iii) Now, compute the **geometric means** value for each system using first A as the reference machine and then using B as the reference machine. Which machine is the slowest based on these two calculations? Based on the calculations and results found, comment if this approach is realistic or misleading. [2+1+1]

> [!example]- 答案
> 题目里的 matrix 应该是 metric（指标）。
>
> **(i)** Use the **total execution time**: A = 60 s, B = 90 s, C = 60 s, so **B is the slowest**. It is **what the user actually waits for**, it already includes **instruction count, CPI and clock rate**, and it **needs no reference machine**.
>
> **(ii)** Divide each time by the reference machine's time on the same benchmark, then take the arithmetic mean. **The larger the mean, the slower the machine.**
> - Reference A: A = 1, B = (0.5 + 2) / 2 = **1.25**, C = (2 + 0.5) / 2 = **1.25**.
> - Reference B: A = (2 + 0.5) / 2 = **1.25**, B = 1, C = (4 + 0.25) / 2 = **2.125**.
> - Slowest: B and C (equal) with reference A; **C** with reference B.
> - **Misleading**: the ranking **changes with the reference machine**.
>
> 反过来写成"参考机的时间除以本机的时间"也可以，几个平均数不变，但数越大越快：以 A 为参考，最慢的是 A；以 B 为参考，最慢的是 B。结论仍是 misleading。所以卷上先写明谁除以谁。
>
> **(iii)** Take the geometric mean of the same ratios.
> - Reference A: A = 1, B = √(0.5 × 2) = **1**, C = √(2 × 0.5) = **1**.
> - Reference B: A = √(2 × 0.5) = **1**, B = 1, C = √(4 × 0.25) = **1**.
> - Slowest: none, **all three are equal**.
> - **Realistic**: the result **does not change with the reference machine**. It compares relative speed only; in total time B is still the slowest.

出处：L03 [[L03 性能#^reference-machine|拿一台机器当参考]]、[[L03 性能#^am-conflict|换一台参考机以后]]、[[L03 性能#^geo-mean|几何平均]]、[[L03 性能#^ratio-direction|谁除以谁]]。

### 13 嵌套过程调用

2025-26 卷 Q3(b)，12 分，约 14 分钟。

> (b) Figure Q3-a shows the **use of procedures** to construct a program. The main memory stores the machine code of the procedures. On the left side of Figure Q3-a, **addresses** of the main memory are shown in hexadecimal format.
> (i) **How many procedures** are there apart from main program and **how many times** each of these procedures have been called? [4]
> (ii) After the execution of instruction at address **6020** what value will be **moved to stack** and from which address **next instruction** will be fetched? [2]
> (iii) **At least how many times** the instruction will be fetched from address **9000**? [2]
> (iv) Give at least one address of the instruction that will be fetched to execute after execution of the instruction at address **A000**. [2]
> (v) At what address the control will be transferred once **return** instruction is executed at address **8FFF**. [2]

![[2025-26 Q3-a 过程调用.png|360]]

> [!example]- 答案
> - **(i)** **Two procedures**. Proc1 is called **once** (at 6020); Proc2 is called **twice** (at 8030 and 8050, both inside Proc1).
> - **(ii)** **6022**, the address of the instruction after the CALL, is moved to the stack. The next instruction is fetched from **8000**, the start of Proc1.
> - **(iii)** **At least 2 times**, because Proc2 starts at 9000 and is called twice.
> - **(iv)** **8032** (after the first call) or **8052** (after the second call).
> - **(v)** **6022**, in the main program.
>
> 栈的变化（右边是栈顶）：
>
> | 执行 | 栈里剩下 | 下一条从哪里取 |
> | --- | --- | --- |
> | 6020 CALL Proc1 | 6022 | 8000 |
> | 8030 CALL Proc2 | 6022，8032 | 9000 |
> | A000 RETURN | 6022 | 8032 |
> | 8050 CALL Proc2 | 6022，8052 | 9000 |
> | A000 RETURN | 6022 | 8052 |
> | 8FFF RETURN | 空 | 6022 |
>
> 容易错：把 CALL 自己的地址 6020 当成进栈的值。进栈的是 CALL 后面那条指令的地址 6022。

出处：L12 [[L12 指令集的特征与功能（下）#^call-steps|调用做什么]]、[[L12 指令集的特征与功能（下）#^return-step|返回做什么]]、[[L12 指令集的特征与功能（下）#^call-stack-table|栈里怎么变]]。

### 14 写信号的宽度与等待态

2022 卷 Q2(c)，7 分，约 8 分钟。

> (c) The memory writes timing of a microprocessor specified by its manufacturer is the **width of the Write signal** that can be determined by **T-50**, where T is the **clock period in ns**.
> (i) What **width** should we expect for the Write signal if the bus clocking rate is **5 MHz**? [3]
> (ii) The data sheet for the microprocessor specifies that the data remain valid for **20 ns after the falling edge** of the Write signal. What is the **total duration of valid data** presentation to memory? [2]
> (iii) **How many wait states** should we insert if memory requires valid data presentation for **at least 190 ns**? [2]

> [!example]- 答案
> - **(i)** T = 1 / (5 MHz) = **200 ns**, so the width is 200 − 50 = **150 ns**.
> - **(ii)** 150 + 20 = **170 ns**.
> - **(iii)** The memory needs 190 − 170 = **20 ns more**. Each wait state adds **one full clock period** (200 ns), so **one wait state** is enough; the data are then valid for 370 ns.
>
> 容易错：只加 20 ns。等待态只能一整拍一整拍地加。

出处：L06 [[L06 计算机互连#^write-width|信号的宽度]]、[[L06 计算机互连#^wait-state|等待态是什么]]、[[L06 计算机互连#^wait-state-count|等待态怎么数]]。

### 15 超标量的时序图

2024-25 卷 Q3(b)(ii)(iii)，6 分，约 7 分钟。

> (ii) Figure Q3(c) illustrates the operation of an ordinary **4-stage pipeline** processor Draw a plot that shows the operation of successive instructions over time, for a **superscalar machine with a degree of 3** instruction-level parallelism. [5]
> (iii) Using the superscalar processor, compare it with the base pipelined processor. **How many clock cycles can be saved** for completing **10 successive instructions** shown in Figure Q3(a)? [1]

原卷的图是普通 4 段流水线：IFetch、Decode、Execute、WriteBack 各占 1 个周期，每个周期进 1 条指令，画了 10 条，第 13 个周期末做完。

> [!example]- 答案
> **(ii)** IF = instruction fetch, D = decode, EX = execute, WB = write back. **Three instructions start in every cycle**:
> ![[L15 3 度超标量的时序.png|560]]
>
> **(iii)** Base pipeline: 4 + 10 − 1 = **13 cycles**. Superscalar: 10 instructions form 4 groups, 4 + 4 − 1 = **7 cycles**. Saved: 13 − 7 = **6 cycles**.
>
> 容易错：漏掉最后一组。10 条指令分成 3、3、3、1 四组，最后一组只有一条。

出处：L15 [[L15 指令级并行#^superscalar-degree|几度是什么意思]]、[[L15 指令级并行#^cycle-count|周期数怎么数]]。

### 16 轮询了几次

2023 卷 Q2(d)，5 分，约 6 分钟。

> (d) A particular system is controlled by an operator through commands entered from a keyboard. The average number of commands entered in an **8-hour** interval is **60**.
> (i) In the current design, the processor **scans the keyboard every 100 ms**. How many times will the keyboard be checked in an 8-hour period? [2]
> (ii) As an embedded system engineer, do you think the approach used in part d(i) is the **optimum method** for this system? If your answer is Yes, justify. If your answer is No, propose a better approach (s). [3]

> [!example]- 答案
> - **(i)** 8 h = 8 × 3600 = 28 800 s, and 28 800 / 0.1 = **288 000 times**.
> - **(ii)** **No.** Only 60 of the 288 000 checks find a command (about 0.02%), so **nearly all of them are wasted**. A better approach is **interrupt-driven I/O**: the keyboard interrupts the processor when a command is entered, so the processor is involved **only 60 times** and is **free for other tasks**.

出处：L10 [[L10 输入输出#^polling|轮询怎么做]]、[[L10 输入输出#^three-io|三种 I/O 办法]]。

### 17 两条指令的冒险与时序图

2025-26 卷 Q4(b)，4 分，约 5 分钟。

> (b) Considering a processor having 5-pipleine stages of fetch (**FI**), decode (**DI**), fetch operand (**FO**), execute (**EI**) and write output (**WO**) and running following instructions:
> `ADD A_reg,B_reg` (This instruction adds A and B reg and store result in A reg)
> `SUB C_reg,A_reg` (This instruction subtracts A and C reg and store result in C reg)
> Tell **which data hazard** will occur and **how it will be addressed**. **Draw a diagram** showing execution of instructions in 5-pipeline stages in different clock cycles. [4]

> [!example]- 答案
> - Hazard: **read after write (RAW)**. ADD writes A_reg in its WO stage (cycle 5), but SUB would read it in its FO stage in cycle 4, **before the new value is written**.
> - SUB **stalls for two clock cycles**, so its FO moves from cycle 4 to cycle 6. **Forwarding** ADD's result from its EI stage straight to SUB's EI stage can remove the stall.
>
> | Clock cycle | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | ADD | FI | DI | FO | EI | WO | | | |
> | SUB | | FI | DI | stall | stall | FO | EI | WO |

出处：L14 [[L14 处理器结构与功能#^data-hazard|数据冒险是什么]]、[[L14 处理器结构与功能#^hazard-table|三种数据冒险]]、[[L14 处理器结构与功能#^stall-steps|时序图怎么画]]。

### 18 二次方程的一、二、三地址程序

2022 卷 Q3(a)，15 分，约 18 分钟。地址程序这一类三份卷都考过，这是最大的一道。

> (a) Given the quadratic equation **Y = Ax² + Bx + C**, write out instructions to compute Y using: [15]
> (Hint you can write Ax as A∗x, and Ax² as A∗x∗x where ∗ implies multiplication)
> (i) **One-address** instructions,
> (ii) **Two-address** instructions,
> (iii) **Three-address** instructions,

> [!example]- 答案
> X 是变量 x 所在的位置，T 是临时位置。
>
> **(i) One-address**, 9 instructions:
> ```
> LOAD X       ; AC ← x
> MPY  X       ; AC ← x × x
> MPY  A       ; AC ← A × x²
> STOR T       ; T  ← AC
> LOAD B       ; AC ← B
> MPY  X       ; AC ← B × x
> ADD  T       ; AC ← Bx + Ax²
> ADD  C       ; AC ← AC + C
> STOR Y       ; Y  ← AC
> ```
>
> **(ii) Two-address**, 7 instructions:
> ```
> MOVE T, X    ; T ← x
> MPY  T, X    ; T ← x × x
> MPY  T, A    ; T ← A × x²
> MOVE Y, B    ; Y ← B
> MPY  Y, X    ; Y ← B × x
> ADD  Y, T    ; Y ← Bx + Ax²
> ADD  Y, C    ; Y ← Y + C
> ```
>
> **(iii) Three-address**, 5 instructions:
> ```
> MPY  T, X, X ; T ← x × x
> MPY  T, A, T ; T ← A × x²
> MPY  Y, B, X ; Y ← B × x
> ADD  Y, Y, T ; Y ← Bx + Ax²
> ADD  Y, Y, C ; Y ← Y + C
> ```
>
> 写完代小数字检查：A = 2、B = 3、C = 4、x = 5 时，Y 应当是 50 + 15 + 4 = 69。

出处：L11 [[L11 指令集的特征与功能（上）#^address-forms|四种地址数]]、[[L11 指令集的特征与功能（上）#^move-instructions|搬数据的指令]]、[[L11 指令集的特征与功能（上）#3.3 从简单的算式写起：2023 卷 Q3(a)(ii)、2024-25 卷 Q3(a)(i)|同一个算式的三种写法]]。

### 19 汽车上的三个任务

2024-25 卷 Q1(c)–(f)，17 分，约 20 分钟。

> You are tasked with designing a real-time system for an autonomous vehicle, where the **object detection** task must be completed within a strict deadline of **20 milliseconds** to avoid collision. The system uses **Rate Monotonic Scheduling (RMS)** to manage **three periodic tasks**, one of which is object detection.
> - Task A: Period = 10 ms, Execution time = 3 ms
> - Task B: Period = 20 ms, Execution time = 5 ms
> - Task C: Period = 30 ms, Execution time = 8 ms
>
> c) Calculate the **total CPU utilization** when running these three tasks. [5]
> d) Calculate the **schedulability bound** when using Rate Monotonic Scheduling (RMS) to manage these three periodic tasks? [3]
> e) Can the **object detection** task in the given system be completed without missing its deadline? If yes, justify your answer with a clear explanation. If not, give reason. [4]
> f) **Redesign or optimize** the system so that all tasks meet their deadlines. [5]

> [!example]- 答案
> **c)** $U = \dfrac{3}{10} + \dfrac{5}{20} + \dfrac{8}{30} = 0.300 + 0.250 + 0.267 =$ **0.817 (81.7%)**.
>
> **d)** $U_L = n(2^{1/n} - 1) = 3 \times (2^{1/3} - 1) =$ **0.780 (78.0%)**.
>
> **e)** **Yes**.
> - Object detection is **Task B**, because its period equals the 20 ms deadline.
> - $U = 0.817$ is above 0.780, but the bound is **only a sufficient condition**, so this **does not prove a missed deadline**.
> - A shorter period means a higher priority, so **only Task A can delay Task B**. In the **worst case**, A and B are released together: A runs 0–3 ms, then B runs 3–8 ms. B needs at most **8 ms ≤ 20 ms**.
>
> **f)** The tasks already meet their deadlines, but the utilization test **cannot guarantee it**. Any one of these changes gives a guarantee:
> - **Reduce the execution time** of Task C from 8 ms to 6 ms: $U = 0.75 \le 0.780$.
> - **Lengthen the period** of Task C from 30 ms to 40 ms, if the application allows: $U = 0.75 \le 0.780$.
> - Use a **faster processor**, at least 1.05 times as fast: $U = 0.817/1.05 \approx 0.778 \le 0.780$.
> - **Switch to EDF**: the bound becomes 1, and $0.817 \le 1$.
>
> 容易错：(e) 看到 0.817 超过 0.780，就答 No。

出处：L20 [[L20 CPU 调度（下）#^cpu-utilization|CPU 利用率]]、[[L20 CPU 调度（下）#^rms-bound|RMS 的上界]]、[[L20 CPU 调度（下）#^wcrt-steps|一个任务最久要多久]]、[[L20 CPU 调度（下）#^redesign-options|改设计的四种改法]]。

### 20 画两种多核 Cache 组织

2024-25 卷 Q4(c)(i)，4 分，约 5 分钟。

> (c) A multicore processor, also known as a chip multiprocessor, combines two or more processing units (called cores) on a single piece of silicon (called a die). Answer the following question:
> (i) **Using a diagram**, schematically compare the general organization of multicore systems, focusing on **chip integration** and the **interaction of the L2 cache with other components** in both the "**Dedicated L1 Cache**" and "**Shared L2 Cache**" organizations. [4]

> [!example]- 答案
> ![[L17 独占 L1 与共享 L2.png]]
> - **Chip integration**: in both, every core has its own L1 instruction cache and L1 data cache on the chip. With **dedicated L1**, the **L2 is off-chip**; with **shared L2**, the **L2 is also on the chip**.
> - **Interaction of the L2 cache**: in both, all the cores share one L2. With dedicated L1, an L1 miss **goes over the external bus** to the off-chip L2; I/O is on the same bus, and main memory is behind the L2. With shared L2, an L1 miss is **served on the chip**, and the L2 connects the chip to main memory and I/O.
> - **Result**: shared L2 is **faster** on an L1 miss, and the external bus is left free for main memory and I/O.
>
> 容易错：两张图画得一样。要先画一个框当芯片，独占 L1 的 L2 在框外，共享 L2 的 L2 在框内。

出处：L17 [[L17 多核计算机#^four-cache-organisations|四种组织的图]]、[[L17 多核计算机#^dedicated-vs-shared|两种组织对照]]。
