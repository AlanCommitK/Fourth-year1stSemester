---
status: 已完成
---

# 题目 D 数字控制

> [!info] 这一篇讲什么
> 控制器换成计算机以后，每隔一小段时间才看一次输出、给一次控制信号。
> 这一篇讲这样的回路怎样算，什么时候稳定。
> 每一类题先把用到的知识讲清楚，再一步步做出来，不看讲义也能做题。
> 绿色框里是英文考场答案，加粗的短语是得分要点。
> 四份卷每年都有一整道大题，合计 80 分。
> 题型按做题的先后排。

## 题目一览

| 题型 | 考过的题 | 共几分 |
| --- | --- | --- |
| D1 数字控制的优点、约束与采样的影响 | 2024 卷 Q4(a) 6 分；2022 卷 Q4(a)(iii) 3 分；2023 卷 Q4(a) 4 分、Q4(d) 4 分；2025 卷 Q4(d) 2 分；Tutorial D Q1(a) | 19 |
| D2 零阶保持器加被控对象：求 G(z) | 2025 卷 Q4(a) 12 分；2023 卷 Q4(b) 8 分；2022 卷 Q4(a)(i) 6 分；Tutorial D Q1(b)(i)(ii) | 26 |
| D3 幂级数法求采样时间函数 | 2022 卷 Q4(a)(ii) 6 分；Tutorial D Q1(b)(iii) | 6 |
| D4 闭环传递函数 | 2023 卷 Q4(c) 4 分；2025 卷 Q4(c) 3 分 | 7 |
| D5 z 平面的零极点与稳定性 | 2022 卷 Q4(b) 5 分；2024 卷 Q4(c) 4 分、Q4(d) 3 分；2025 卷 Q4(b) 3 分 | 15 |
| D6 双线性变换 | 2024 卷 Q4(b) 7 分 | 7 |
| D7 稳定的采样周期与稳态误差 | Tutorial D Q1(b)(iv)(v) | 0 |

## D1 数字控制的优点、约束与采样的影响

四份卷每年都考，共 5 问 19 分，全是文字题：数字控制的优点，为什么先保持再转换，采样为什么影响闭环，采样率取高取低的后果，实现时的约束。

### 控制器换成计算机

机器人的关节由电机带动，控制器是一台计算机。
计算机只认识数，传感器送来的却是电压，电机要的也是电压。
所以两侧各加一个转换器：
- **模数转换器**（analog-to-digital converter，ADC）：把电压变成数，送进计算机。
- **数模转换器**（digital-to-analog converter，DAC）：把数变回电压，送给电机。

![[D-I 数字控制回路.png]]
浅蓝底里面是计算机，蓝色虚线上走的是一个个数，叫**数字信号**（digital signal）。
外面走的是电压和角度，每一刻都有值，叫**模拟信号**（analog signal）。

计算机每隔一段固定的时间读一次输出，算一次，送出去一次。
这段时间叫**采样周期**（sampling period），记作 $T$。
每秒读几次叫**采样率**（sampling rate），等于 $\dfrac{1}{T}$。

读数的时刻是 $t=0,\ T,\ 2T,\ \dots$，统一写成 $t=kT$。
图上的 $y(kT)$ 就是 $kT$ 时刻读到的数。

两次读数之间，计算机看不到输出。
送出去的信号也保持不变，画出来是一级一级的阶梯，这叫**零阶保持**（zero-order hold，ZOH）。

### 2024 卷 Q4(a)：工业机器人用数字计算机的三个优点（6 分）

> In modern control systems, digital computers are often used in the loop instead of traditional analog systems.
> Consider the case of an industrial robot used in a manufacturing plant, and discuss 3 key advantages of using digital computer in the control loop. [6]

6 分写三条，每条 2 分：优点和理由写一句，落到机器人上写一句。
只列三个名词，拿不满分。
优点一共有五条，答案用前三条：

| 优点 | 理由 | 落到机器人上 |
| --- | --- | --- |
| 改起来容易（flexibility） | 控制规律是程序，改几行就行，不用动硬件 | 从焊接改做装配，载入一组新的参数 |
| 成本低（lower cost） | 一台计算机轮流管很多个回路 | 六个关节，一台计算机全部管起来 |
| 抗噪声，每次都一样（noise immunity and repeatability） | 信号是数，噪声、温度、老化几乎不影响 | 旁边的焊机干扰很强，每次走的路线仍然相同 |
| 能做复杂的算法（advanced algorithms） | 程序能查表、能判断，模拟电路很难做 | 碰撞检测 |
| 能记录、能联网（data logging and networking） | 每次的读数都在内存里 | 记录数据，报告故障 |

第三条为什么成立，看两段叠了同样噪声的电压：
![[D-I 抗噪声.png]]
左图用电压的大小表示信号，叠上噪声以后，分不清原来是多少伏。
右图只分高、低两档，高是 1，低是 0。
噪声没有越过中间的黄线，读出来的 101101 每一位都对。

> [!success] 考场答案
> - **Advantage 1: flexibility.**
> 	The control law is **software**, so it is changed by **editing the program or its parameters, not by rebuilding the hardware**.
> 	On the robot: when the arm changes from welding to assembly, or has to lift a heavier part, a new trajectory and new gains are simply loaded.
> - **Advantage 2: lower cost, because one computer controls many loops.**
> 	**One computer is time-shared between many loops**, so it replaces many analog controllers.
> 	On the robot: each of the six joints needs its own position and speed loops; one computer closes all of them and coordinates the joints.
> - **Advantage 3: noise immunity and repeatability.**
> 	Signals are processed as **binary numbers**, so **electrical noise, temperature drift and ageing of components** hardly affect them.
> 	On the robot: motors and welders nearby cause strong interference, but the arm still **repeats the same path in every cycle**, so the product quality is consistent.

### Tutorial D Q1(a)：数字控制的优点与计算机在回路里的位置

> The use of digital computers in control systems yields several advantages over analog systems.
> Explain it briefly and show where the computer is typically placed in the control loop using a block diagram. [3]

优点写三条，每条一句：
- 控制规律是程序，改起来容易。
- 一台计算机能管很多个回路，成本低。
- 信号是数，不怕噪声。

图上，计算机代替原来的控制器，放在被控对象前面。
有两处不能画错：
- 一定要有 ADC 和 DAC。
	只画一个写着 computer 的方框，看不出数怎样接进模拟的回路。
- 求和点画在计算机里面，因为比较设定值和输出也由程序来做。

答案的图里，蓝线上走的是数，灰线上走的是模拟信号，也就是电压和角度。

> [!success] 考场答案
> - **Flexibility**: the control law is **software**, so it can be changed or upgraded **without changing the hardware**.
> - **Lower cost**: **one computer can control many loops** and replaces many analog controllers.
> - **Noise immunity**: signals are processed as **numbers**, so noise, drift and ageing of components have little effect.
> - **Position in the loop**: the computer **replaces the analog controller** in front of the plant, and the **comparison with the reference is also done inside the computer**.
> 	An **ADC** turns the measured output into numbers, and a **DAC with a hold** turns the computed numbers back into an analog control signal.
> - **Block diagram**:
> ![[答案 D Tutorial D Q1a 计算机在回路里的位置.png]]

### 2022 卷 Q4(a)(iii)：数字化之前为什么要先保持（3 分）

> Why are samples held before being digitized by using a zero-order sample-and-hold (Z.O.H.)? [3]

这一问说的是读进来的一侧：传感器的电压先采下来、保持住，再交给 ADC。

ADC 把电压变成数，要花一小段时间。
这段时间里电压变不变，结果不一样：
![[答案 D 2022 卷 Q4a 先保持再转换.png]]
黄色的一段是转换时间。
- 左图没有保持。
	转换期间电压还在变，红色箭头就是变了多少，得到的数说不清是哪一刻的电压。
- 右图先保持住。
	ADC 一直看到橙色的定值，得到的数就是 $kT$ 时刻的电压。

3 分写三句，连成一条因果：转换要花时间，期间电压会变、数就不准，所以先保持住再转换。
只写"保持是为了让信号稳定"，就缺了前两句。

> [!success] 考场答案
> - The **analog-to-digital converter (ADC) needs a finite time** to turn a voltage into a binary number.
> - If the **input kept changing during the conversion**, the number obtained would **not be the value at any definite instant**, so it would be in error.
> - The hold therefore **keeps the sampled value constant until the conversion is finished** (zero-order: constant for the whole period $T$), so each number **represents the signal exactly at the sampling instant** $t=kT$.

### 2023 卷 Q4(a)：采样为什么影响闭环性能（4 分）

> Sampling of data has an effect on the performance of a closed-loop system.
> Briefly explain why this is the case. [4]

先看控制信号变成了什么样：
![[答案 D 2023 卷 Q4a 保持带来的滞后.png]]
黑线是本来想要的信号，橙线是保持以后的阶梯。
每一级用的都是这一级开始时的值：刚开始不晚，快结束时已经晚了 $T$，平均晚 $\dfrac{T}{2}$。
蓝虚线是阶梯的平均，正好是黑线往右移了 $\dfrac{T}{2}$。

晚了会怎样？
误差已经变小，控制信号还照旧用力推，就会推过头。

拿机器人的一个关节来试：要它转到 1，控制信号取误差的 9 倍，关节的传递函数是 $\dfrac{1}{s(s+3)}$。
别的都不变，只改采样周期 $T$，让计算机把控制信号和转角画出来：
![[D-I 采样对闭环的影响.png]]
左图是控制信号。
灰线每一刻都更新，橙线每隔 $T$ 才更新一次，浅红色是多推的部分。

右图是关节的转角，看曲线最高冲到多少：
- 黑线是连续控制，最高到 1.16，比 1 多 16 %。
- 橙线是 $T=0.4$ s，最高到 1.51，比 1 多 51 %。
- 红线是 $T=1.4$ s，越摆越大，停不下来，这就是失稳。

题目问 why，4 分写成一条因果链：
1. 计算机只在采样时刻看一次输出，两次之间没有新的信息。
2. 控制信号保持不变，平均晚 $\dfrac{T}{2}$。
3. 信号晚到，英文说成多出 **phase lag**（相位滞后）。
	系统离失稳还有多远，叫 stability margin（稳定裕度）。
	晚得越多，离失稳越近，所以超调变大，振荡变多，$T$ 太大时失稳。
4. 所以闭环极点的位置和 $T$ 有关，不只由对象和增益决定。

答案最后举了一个例子，对象是 $\dfrac{K}{s+a}$，输出直接送回来和设定值相减：
- 连续控制时，闭环极点是 $-(a+K)$，增益 $K$ 多大都在左半平面，所以一直稳定。
- 采样以后，一个 $T$ 之内控制信号不变。
	$K$ 太大，一次就推到设定值另一边更远的地方，下一次再推回来，越摆越大，所以 $K$ 有上限。

> [!success] 考场答案
> - **Feedback acts only at the sampling instants** $t=kT$: between two samples the controller has **no new information**, so errors and disturbances that appear there are **not corrected until the next sample**.
> - The zero-order hold keeps the control signal **constant for a whole period**, so the signal is a **staircase that lags the continuous signal by about $T/2$ on average**.
> - This **delay adds phase lag** to the loop and **reduces the stability margin**: overshoot and oscillation increase, and the closed loop can become **unstable if $T$ is too long**.
> - The **closed-loop poles therefore depend on the sampling period $T$**, not only on the plant and the gain.
> 	Example: a stable first-order plant $\frac{K}{s+a}$ ($a>0$) with unity feedback stays stable for every positive gain in continuous time, but once it is sampled and held the gain has an upper limit.

### 2023 卷 Q4(d)：采样率取高取低的后果（4 分）

> Evaluate the implications of selecting a higher or lower sampling rate on the system's performance, accuracy, and stability. [4]

题目点名三样，performance、accuracy、stability。
三样各写一条，每条写高、低两边。
Evaluate 要求给出判断，所以最后再写一条取舍。

**响应和稳定性。** 采样率低，$T$ 就大，控制信号晚得多，超调大，甚至失稳：
![[答案 D 采样周期不同的响应.png]]
三格是同一个回路：对象是 $\dfrac{4}{s+2}$，输出直接送回来和设定值 1 相减，只改 $T$。
圆点是每次读到的输出，灰虚线是连续控制的输出。
$T=0.1$ s 时两者很接近，$T=0.4$ s 时来回振荡，$T=0.6$ s 时越振越大。

写稳定性时要用到一句话：连续系统的极点全在左半平面才稳定，数字系统的极点全在**单位圆**里面才稳定。
	单位圆（unit circle）是以原点为圆心、半径为 1 的圆。
	$T$ 越大，极点越容易跑到圆外。

**准确度。** 采得太慢，快的信号会被看成慢的信号，这叫**混叠**（aliasing）：
![[D-I 混叠.png]]
两行的灰线是同一条 4 Hz 的正弦。
第一行每秒采 20 次，蓝点看得出原来的波形。
第二行每秒只采 5 次，蓝点全落在一条 1 Hz 的慢正弦上（红色虚线）。

要看出信号在来回变，每个来回至少要采到两次。
所以采样率至少要是信号最高频率的两倍，4 Hz 的信号每秒至少采 8 次。

**取舍。** 采样率也不是越高越好。
$T$ 越短，留给计算的时间越少，转换器和处理器就要更快、更贵。
采样率满足要求就够了。

> [!success] 考场答案
> - **Performance**: a **higher rate** (smaller $T$) makes the loop behave **almost like the continuous one**, because the hold delay $T/2$ is short and errors are corrected quickly.
> 	A **lower rate** gives a longer delay, so the response has **more overshoot and oscillation** and reacts late to disturbances.
> - **Accuracy**: a **higher rate follows fast changes** of the signal closely.
> 	A **lower rate loses what happens between samples**; below **twice the highest signal frequency, aliasing** makes a fast signal look like a slow one.
> - **Stability**: a **higher rate** adds little phase lag, so a loop that is stable in continuous time keeps its closed-loop poles **inside the unit circle**.
> 	A **lower rate** adds phase lag and can push the poles **outside the unit circle, so the loop becomes unstable**.
> - **Overall**: a higher rate improves all three, **but it costs more**: the computation must finish within a shorter $T$, and faster converters and processors are needed.
> 	The rate should be **high enough to meet the specification, not as high as possible**.

### 2025 卷 Q4(d)：实现数字控制器的两个实际约束（2 分）

> State two practical constraints you must consider when implementing this digital controller in real hardware. [2]

State 只要求写出来，每条一句：约束的名字，加上它限制了什么。

一个采样周期里，计算机要做完三件事：转换（ADC）、运算（compute）、送出（DAC）。
![[D-I 一个采样周期.png]]
常用的约束有四条，任选两条：
- **运算时间**（computation time）：三件事要在一个 $T$ 里做完。
	图中红色的 delay 是从读数到送出隔了多久，隔得越久，离不稳定越近。
- **字长有限**（finite word length）：每个数只有有限位，都要取整，带来误差。
- **输出有上限**（actuator saturation）：算出来的控制信号再大，电机也只能给到最大值。
- **抗混叠滤波**（anti-aliasing filter）：采样之前要先滤掉太快的信号，防止混叠。

题干写着 this digital controller，指的是同一道大题 (a) 问的系统。
(a) 问给了 $T=0.1$ s，答案带上这个数更贴题。

> [!success] 考场答案
> - **Computation time**: the ADC conversion, the control calculation and the DAC output must all be **finished within one sampling period** ($T=0.1$ s); any delay reduces the stability margin.
> - **Finite word length (quantization)**: the ADC, the DAC and the processor have a **limited number of bits**, so the measured signal, the control signal and the controller gain are **rounded**, which causes small errors.

> 讲义里的详细版：[[D-I 采样与 z 变换#1.2 换来的好处|换来的好处]]、[[D-I 采样与 z 变换#2.1 采样与保持|采样与保持]]、[[D-I 采样与 z 变换#2.5 采样为什么影响闭环|采样为什么影响闭环]]、[[D-I 采样与 z 变换#2.6 数字控制器的实际约束|数字控制器的实际约束]]、[[D-III 采样周期、增益与稳态误差#1.1 采样快慢各有什么代价|采样快慢各有什么代价]]。

## D2 零阶保持器加被控对象：求 G(z)

三份卷考过，共 26 分，是 Part D 分值最高的一类。
三道题的被控对象都是一阶的 $\dfrac{K}{s+a}$，只换数字。

### 一串数怎样写成式子

连续的信号用拉普拉斯变换。
计算机手里的信号是一串数 $f(0),f(T),f(2T),\dots$，写法是 $f(kT)$ 乘 $z^{-k}$，再全部加起来：
$$
F(z)=f(0)+f(T)\,z^{-1}+f(2T)\,z^{-2}+\cdots
$$
这叫 **z 变换**（z-transform）。
![[D-I 标签与系数.png]]
$z^{-k}$ 像一个标签，意思是"第 $k$ 个采样时刻"，前面的系数就是这一刻的值。

乘一次 $z^{-1}$，每个标签都往后挪一位，所以**乘 $z^{-1}$ 就是晚一个周期**。
在拉普拉斯变换里，晚 $T$ 秒是乘 $e^{-Ts}$。
两种写法说的是同一件事，所以 $e^{-Ts}=z^{-1}$，也就是 $z=e^{sT}$。

常用信号的变换不用自己求，每份卷的最后一页都印着 Table 1：
![[真题 卷末变换表 Table 1.png|560]]
这类题只用两行：$\dfrac{1}{s}\to\dfrac{z}{z-1}$，$\dfrac{1}{s+a}\to\dfrac{z}{z-e^{-aT}}$。

### G(z) 是什么，怎样求

计算机每隔 $T$ 秒送出一个数。
保持器（hold）把这个数保持一个周期，送给被控对象 $G_1(s)$。
对象的输出也每隔 $T$ 秒读一次：
![[D-II 保持器加被控对象.png]]
图上的开关叫**采样开关**（sampler），每隔 $T$ 秒合上一下，取一个数。

计算机只看得到两串数：送进保持器的 $r(kT)$，读回来的 $y(kT)$。
$y(kT)$ 的 z 变换除以 $r(kT)$ 的 z 变换，就是 $G(z)$，叫**采样数据传递函数**（sampled-data transfer function），也叫 discrete-time transfer function。

保持器的传递函数是 $\dfrac{1-e^{-Ts}}{s}$，题目都会给。
	来历：从 0 跳到 1、以后一直保持的信号叫**阶跃**（step），变换是 $\dfrac{1}{s}$。
	送进一个 1，出来是高 1、宽 $T$ 的一块，等于一个阶跃减去晚 $T$ 秒的同一个阶跃，也就是 $\dfrac{1}{s}-\dfrac{e^{-Ts}}{s}$。

保持器乘上对象，拆成两半：
![[答案 D 保持器加被控对象的拆法.png]]
- 橙色的一半是 $1-e^{-Ts}$。
	$e^{-Ts}$ 就是 $z^{-1}$，所以直接换成 $1-z^{-1}=\dfrac{z-1}{z}$。
- 绿色的一半是剩下的 $\dfrac{1}{s}$ 乘对象，也就是 $\dfrac{G_1(s)}{s}$。
	先拆成几个简单的分式相加，这叫**部分分式**（partial fractions），再逐个查表。
	拆开、查表这两步合起来，记作 $\mathcal{Z}\{\ \}$。

两半相乘：
$$
G(z)=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}
$$

> [!warning] 花括号里的 s 不能直接换成 z
> 能直接换的只有 $e^{-Ts}$。
> 花括号里的 $\dfrac{G_1(s)}{s}$ 要先拆开，再逐项查表。

### 2025 卷 Q4(a)：对象 5/(s+2)，T = 0.1 s（12 分）

> A continuous-time system is described by the transfer function:
> $$
> G_P(s)=\frac{5}{s+2}
> $$
> Using a Zero-Order Hold (ZOH) with a sampling period $T=0.1$ s, derive the discrete-time transfer function $G(z)$.
> Note that the transfer function of a ZOH is $(1-e^{-Ts})/s$. [12]

卷面上的 Figure Q4a：
![[真题 2025 卷 Figure Q4a.png]]

图上没有反馈线，求的就是从采样开关到输出的这一段。
12 分给的是推导过程，每一步都要写出来。

**第 1 步，相乘。** 保持器和对象之间没有采样开关，可以直接相乘：
$$
\frac{1-e^{-Ts}}{s}\cdot\frac{5}{s+2}=(1-e^{-Ts})\cdot\frac{5}{s(s+2)}
$$
分母里单独的那个 $s$ 是保持器带来的，最容易漏。

**第 2 步，提出。** $1-e^{-Ts}$ 换成 $\dfrac{z-1}{z}$，剩下的放进花括号：
$$
G(z)=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}
$$

**第 3 步，拆开。** 设 $\dfrac{5}{s(s+2)}=\dfrac{A}{s}+\dfrac{B}{s+2}$，用遮盖法：
- 求 $A$：遮住 $s$，其余的代 $s=0$，$A=\dfrac{5}{0+2}=2.5$。
- 求 $B$：遮住 $s+2$，其余的代 $s=-2$，$B=\dfrac{5}{-2}=-2.5$。

**第 4 步，查表。** $\dfrac{1}{s}$ 换成 $\dfrac{z}{z-1}$；$\dfrac{1}{s+2}$ 里 $a=2$，换成 $\dfrac{z}{z-e^{-2T}}$：
$$
2.5\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)
$$

**第 5 步，合并。** 乘 $\dfrac{z-1}{z}$，第一项正好约成 1，第二项约掉 $z$，再通分：
$$
G(z)=2.5\left(1-\frac{z-1}{z-e^{-2T}}\right)=2.5\cdot\frac{(z-e^{-2T})-(z-1)}{z-e^{-2T}}=\frac{2.5\,(1-e^{-2T})}{z-e^{-2T}}
$$
分子上的两个 $z$ 抵消，只剩常数。

**第 6 步，代入 $T=0.1$ s。** $e^{-0.2}=0.818731$，$2.5\times(1-0.818731)=0.45317$。
都取四位小数，$G(z)=\dfrac{0.4532}{z-0.8187}$。

算完核对：代 $z=1$，$\dfrac{0.4532}{1-0.8187}=2.5$，应当等于对象代 $s=0$ 的值 $\dfrac{5}{2}=2.5$。
	代 $z=1$ 和代 $s=0$，算的是同一件事：一直送 1，输出最后停在多少。
	这和采不采样无关，所以两个数相等。
	第 1 步如果漏了保持器的 $\dfrac{1}{s}$，这里会得到 0，马上能发现。

> [!success] 考场答案
> **Step 1: cascade.** There is no sampler between the ZOH and the plant, so they are multiplied in the $s$-domain:
> $$
> G(s)=\frac{1-e^{-Ts}}{s}\cdot\frac{5}{s+2}=(1-e^{-Ts})\cdot\frac{5}{s(s+2)}
> $$
>
> **Step 2: take out the factor $1-e^{-Ts}$.** Since $z=e^{Ts}$, the delay $e^{-Ts}$ becomes $z^{-1}$:
> $$
> G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}
> $$
>
> **Step 3: partial fractions.**
> $$
> \begin{aligned}
> \frac{5}{s(s+2)}&=\frac{A}{s}+\frac{B}{s+2},\qquad A=\left.\frac{5}{s+2}\right|_{s=0}=2.5,\qquad B=\left.\frac{5}{s}\right|_{s=-2}=-2.5\\[6pt]
> \frac{5}{s(s+2)}&=\frac{2.5}{s}-\frac{2.5}{s+2}
> \end{aligned}
> $$
>
> **Step 4: $z$-transform from Table 1.** $\frac{1}{s}\to\frac{z}{z-1}$ and $\frac{1}{s+a}\to\frac{z}{z-e^{-aT}}$ with $a=2$:
> $$
> \mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}=2.5\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)
> $$
>
> **Step 5: multiply by $\frac{z-1}{z}$ and simplify.**
> $$
> \begin{aligned}
> G(z)&=2.5\cdot\frac{z-1}{z}\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)\\[6pt]
> &=2.5\left(1-\frac{z-1}{z-e^{-2T}}\right)=2.5\cdot\frac{(z-e^{-2T})-(z-1)}{z-e^{-2T}}\\[6pt]
> &=\frac{2.5\,(1-e^{-2T})}{z-e^{-2T}}
> \end{aligned}
> $$
>
> **Step 6: substitute $T=0.1$ s.** $e^{-2T}=e^{-0.2}=0.8187$ and $2.5\,(1-e^{-0.2})=2.5\times0.18127=0.4532$:
> $$
> \boxed{G(z)=\frac{0.4532}{z-0.8187}}
> $$
> **Check**: at $z=1$, $G(1)=\frac{0.4532}{1-0.8187}=2.5=G_P(0)$.

### 2022 卷 Q4(a)(i)：对象 1/(s+1)（6 分）

> Consider the digital system shown in Figure Q4a.
> $$
> Z.O.H.=\frac{(1-e^{-Ts})}{s}
> $$
> (i) For the cascade system of Z.O.H and $(s+1)^{-1}$, find the sampled-data transfer function, $G(z)$.
> Make sure that you show intermediate steps. [6]

卷面上的 Figure Q4a：
![[真题 2022 卷 Figure Q4a.png]]

图上画了反馈线，但 (i) 只问保持器和 $(s+1)^{-1}$ 这一段，反馈不参与。
$(s+1)^{-1}$ 就是 $\dfrac{1}{s+1}$。
题目没有给 $T$，答案里就留着 $e^{-T}$。

步骤还是相乘、提出、拆开、查表、合并。
相乘再提出，得 $\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{1}{s(s+1)}\right\}$，剩下三步：
- 拆开：$\dfrac{1}{s(s+1)}=\dfrac{A}{s}+\dfrac{B}{s+1}$，$A=\dfrac{1}{0+1}=1$，$B=\dfrac{1}{-1}=-1$。
- 查表：$\dfrac{z}{z-1}-\dfrac{z}{z-e^{-T}}$。
- 乘 $\dfrac{z-1}{z}$，合并：$1-\dfrac{z-1}{z-e^{-T}}=\dfrac{1-e^{-T}}{z-e^{-T}}$。

核对：代 $z=1$ 得 1，等于对象代 $s=0$ 的值 1。

> [!success] 考场答案
> **Step 1: cascade.**
> $$
> G(s)=\frac{1-e^{-Ts}}{s}\cdot\frac{1}{s+1}=(1-e^{-Ts})\cdot\frac{1}{s(s+1)}
> $$
>
> **Step 2: $e^{-Ts}\to z^{-1}$.**
> $$
> G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{1}{s(s+1)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{1}{s(s+1)}\right\}
> $$
>
> **Step 3: partial fractions, then Table 1 with $a=1$.**
> $$
> \frac{1}{s(s+1)}=\frac{1}{s}-\frac{1}{s+1}\quad\Rightarrow\quad\mathcal{Z}\left\{\frac{1}{s(s+1)}\right\}=\frac{z}{z-1}-\frac{z}{z-e^{-T}}
> $$
>
> **Step 4: multiply and simplify.**
> $$
> \begin{aligned}
> G(z)&=\frac{z-1}{z}\left(\frac{z}{z-1}-\frac{z}{z-e^{-T}}\right)\\[6pt]
> &=1-\frac{z-1}{z-e^{-T}}=\frac{(z-e^{-T})-(z-1)}{z-e^{-T}}
> \end{aligned}
> $$
> $$
> \boxed{G(z)=\frac{1-e^{-T}}{z-e^{-T}}}
> $$

### 2023 卷 Q4(b)：对象 2/(s+a)，T 不给数值（8 分）

> Derive the sampled-data transfer function of the following continuous-time plant G(s).
> Use a zero-order hold (Z.O.H.) and assume sample time T to be known. [8]
> $$
> G(s)=\frac{2}{s+a}
> $$
> $$
> Z.O.H.=\frac{(1-e^{-Ts})}{s}
> $$

$a$ 和 $T$ 都没有数值，全程带着字母做，步骤不变：
- 拆开：$A=\dfrac{2}{0+a}=\dfrac{2}{a}$，$B=\dfrac{2}{-a}=-\dfrac{2}{a}$。
	两个系数大小相同，提到括号外面。
- 查表：$\dfrac{2}{a}\left(\dfrac{z}{z-1}-\dfrac{z}{z-e^{-aT}}\right)$。
- 合并：$G(z)=\dfrac{2}{a}\cdot\dfrac{1-e^{-aT}}{z-e^{-aT}}$。
	最容易漏的是前面的 $\dfrac{2}{a}$。

这个结果换个字母，就是所有一阶对象的通式，可以记下来核对别的题：
$$
\frac{K}{s+a}\quad\longrightarrow\quad\frac{K}{a}\cdot\frac{1-e^{-aT}}{z-e^{-aT}}
$$
题目写着 derive 的时候，步骤还是要写全。

> [!success] 考场答案
> **Step 1: cascade of the hold and the plant.**
> $$
> \frac{1-e^{-Ts}}{s}\cdot\frac{2}{s+a}=(1-e^{-Ts})\cdot\frac{2}{s(s+a)}
> $$
>
> **Step 2: $e^{-Ts}$ is a delay of one period, i.e. $z^{-1}$.**
> $$
> G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{2}{s(s+a)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{2}{s(s+a)}\right\}
> $$
>
> **Step 3: partial fractions** ($a\neq0$).
> $$
> \frac{2}{s(s+a)}=\frac{A}{s}+\frac{B}{s+a},\qquad A=\left.\frac{2}{s+a}\right|_{s=0}=\frac{2}{a},\qquad B=\left.\frac{2}{s}\right|_{s=-a}=-\frac{2}{a}
> $$
>
> **Step 4: $z$-transform from Table 1.**
> $$
> \mathcal{Z}\left\{\frac{2}{s(s+a)}\right\}=\frac{2}{a}\left(\frac{z}{z-1}-\frac{z}{z-e^{-aT}}\right)
> $$
>
> **Step 5: multiply and simplify.**
> $$
> \begin{aligned}
> G(z)&=\frac{2}{a}\cdot\frac{z-1}{z}\left(\frac{z}{z-1}-\frac{z}{z-e^{-aT}}\right)\\[6pt]
> &=\frac{2}{a}\left(1-\frac{z-1}{z-e^{-aT}}\right)=\frac{2}{a}\cdot\frac{(z-e^{-aT})-(z-1)}{z-e^{-aT}}
> \end{aligned}
> $$
> $$
> \boxed{G(z)=\frac{2}{a}\cdot\frac{1-e^{-aT}}{z-e^{-aT}}}
> $$

### Tutorial D Q1(b)(i)(ii)：对象 4/(s+2)，再代 T = 0.4 s

> Consider the closed-loop system shown in Figure Q1.
> Assume: $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$
> i) Find $G(z)$ for $G_1(s)$ in cascade with a zero-order sample and hold (z.o.h.). [5]
> ii) Calculate the sampled-data transfer function, $G(z)$, if the sample time, $T$, is 0.4 second. [2]

Tutorial D 的 Figure Q1：
![[Tutorial D Figure Q1.png]]

题目给的 $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$ 已经带着保持器，不要再乘一次。
对象是 $G_1(s)=\dfrac{4}{s+2}$。
	同一个字母 $G$，各题指的不一样：2023 卷的 $G(s)$、2025 卷的 $G_P(s)$ 都只是对象，保持器要自己乘上去。

**(i)** 拆开是 $\dfrac{4}{s(s+2)}=\dfrac{2}{s}-\dfrac{2}{s+2}$，查表、合并，得 $\dfrac{2\,(1-e^{-2T})}{z-e^{-2T}}$。

**(ii)** $T=0.4$ s，$e^{-0.8}=0.4493$，$2\times(1-0.4493)=1.101$。
核对：代 $z=1$，$\dfrac{1.101}{0.5507}=2$，等于 $\dfrac{4}{2}$。

> [!success] 考场答案
> (i) $G(s)$ already contains the hold, so $G_1(s)=\frac{4}{s+2}$ and
> $$
> G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}
> $$
> Partial fractions and Table 1:
> $$
> \frac{4}{s(s+2)}=\frac{2}{s}-\frac{2}{s+2}\quad\Rightarrow\quad\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}=2\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)
> $$
> Multiply and simplify:
> $$
> G(z)=2\left(1-\frac{z-1}{z-e^{-2T}}\right)=\frac{2\,(1-e^{-2T})}{z-e^{-2T}}
> $$
>
> (ii) For $T=0.4$ s, $e^{-2T}=e^{-0.8}=0.4493$ and $2\,(1-0.4493)=1.101$:
> $$
> \boxed{G(z)=\frac{1.101}{z-0.4493}}
> $$

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#2.1 公式与五个步骤|公式与五个步骤]]、[[D-II 数字传递函数与稳定性#2.2 例：一阶对象|例：一阶对象]]。

## D3 幂级数法求采样时间函数

2022 卷考过 1 问，6 分：已知 $G(z)$，求每个采样时刻的值。

### 把分式除开，系数就是每一刻的值

在 $t=0$ 送进去一个 1，以后都送 0，这串输入的 z 变换就是 1。
输出的 z 变换等于 $G(z)$ 乘 1，就是 $G(z)$ 自己。
所以 $G(z)$ 也是一串带标签的数加起来的，$z^{-k}$ 前面的系数就是 $t=kT$ 时刻的输出。

写成分式，看不出每一刻的值。
把分式除开，就能一个一个读出来，这叫**幂级数法**（power series method）。

除开的办法是**长除**（long division），每一轮做三件事：
1. 被除数的第一项除以分母的第一项 $z$，得到商的一项。
	第一轮的被除数就是分子。
2. 商的这一项乘整个分母。
3. 相减，剩下的就是下一轮的被除数。

读出来的数写成时间的函数，叫**采样时间函数**（sampled-time function）：
$$
g^{*}(t)=g(0)\,\delta(t)+g(T)\,\delta(t-T)+g(2T)\,\delta(t-2T)+\cdots
$$
$\delta(t-kT)$ 是 $kT$ 时刻的一支冲激，意思是这个数出现在这一刻。
做题时，把 $z^{-k}$ 换成 $\delta(t-kT)$ 就行。

### 2022 卷 Q4(a)(ii)：T = 0.5 s 的长除（6 分）

> Consider the digital system shown in Figure Q4a.
> (ii) Find the sampled-time function of $G(z)$, when the sample time $T$ is 0.5 s, using the power series method. [6]

**第 1 步，代入数值。** (i) 的结果是 $\dfrac{1-e^{-T}}{z-e^{-T}}$。
$e^{-0.5}=0.607$，$1-0.607=0.393$，所以 $G(z)=\dfrac{0.393}{z-0.607}$。

**第 2 步，长除。**
- 第一轮：$0.393\div z=0.393z^{-1}$。
	乘分母得 $0.393-0.239z^{-1}$，相减剩 $0.239z^{-1}$。
- 第二轮：$0.239z^{-1}\div z=0.239z^{-2}$。
	乘分母得 $0.239z^{-1}-0.145z^{-2}$，相减剩 $0.145z^{-2}$。
- 后面两轮照样做，得到 $0.145z^{-3}$ 和 $0.088z^{-4}$。

检查的办法：每个新系数都是上一个乘 0.607，也就是分母里的那个数。

**第 3 步，读数。** $z^{-1}$ 前面是 0.393，所以 $t=0.5$ s 时是 0.393；$z^{-2}$ 前面是 0.239，所以 $t=1$ s 时是 0.239。
没有不带 $z$ 的项，所以 $g(0)=0$。

**第 4 步，写成时间函数。** 冲激的位置是 $0.5k$ 秒，不是 $k$ 秒。
至少写四项。

这一串数的意思，是在 $t=0$ 送进去一个 1，然后每 0.5 s 看一次输出：
![[答案 D 2022 卷 Q4a 采样时间函数.png]]
左图是保持器送给对象的信号，1 保持了 0.5 s。
右图的绿线是对象的输出，蓝点就是长除得到的系数。

> [!success] 考场答案
> **Step 1: numbers.** From part (i), $G(z)=\frac{1-e^{-T}}{z-e^{-T}}$. For $T=0.5$ s, $e^{-0.5}=0.607$, so
> $$
> G(z)=\frac{0.393}{z-0.607}
> $$
>
> **Step 2: long division.**
> $$
> \begin{array}{r|lllll}
>  & \phantom{+}0.393z^{-1} & +0.239z^{-2} & +0.145z^{-3} & +0.088z^{-4} & +\cdots \\
> \hline
> \rule{0pt}{2.7ex}z-0.607 & \phantom{+}0.393 & & & & \\
>  & \phantom{+}0.393 & -0.239z^{-1} & & & \\
> \hline
> \rule{0pt}{2.7ex} & & \phantom{+}0.239z^{-1} & & & \\
>  & & \phantom{+}0.239z^{-1} & -0.145z^{-2} & & \\
> \hline
> \rule{0pt}{2.7ex} & & & \phantom{+}0.145z^{-2} & & \\
>  & & & \phantom{+}0.145z^{-2} & -0.088z^{-3} & \\
> \hline
> \rule{0pt}{2.7ex} & & & & \phantom{+}0.088z^{-3} & \cdots
> \end{array}
> $$
>
> **Step 3: power series.**
> $$
> G(z)=0.393z^{-1}+0.239z^{-2}+0.145z^{-3}+0.088z^{-4}+0.053z^{-5}+\cdots
> $$
>
> **Step 4: sampled-time function.** The coefficient of $z^{-k}$ is the value at $t=kT$, with $T=0.5$ s:
> $$
> \begin{aligned}
> g^{*}(t)={}&0.393\,\delta(t-0.5)+0.239\,\delta(t-1)+0.145\,\delta(t-1.5)\\
> &+0.088\,\delta(t-2)+0.053\,\delta(t-2.5)+\cdots
> \end{aligned}
> $$
> In general, $g(0)=0$ and $g(kT)=0.393\times0.607^{\,k-1}$ for $k\ge1$.

### Tutorial D Q1(b)(iii)：T = 0.4 s 的长除

> iii) Find the sampled-time function, via power series, for the sampled-data transfer function obtained in part (ii). [4]

(ii) 的结果是 $G(z)=\dfrac{1.101}{z-0.4493}$，还是用长除，每一轮除以 $z$，乘分母，相减：
- 第一轮：$1.101\div z=1.101z^{-1}$，乘分母再相减，剩 $0.495z^{-1}$。
- 第二轮：$0.495z^{-1}\div z=0.495z^{-2}$，乘分母再相减，剩 $0.222z^{-2}$。
- 往后照样做，每个新系数都是上一个乘 0.4493，得到 0.222、0.100。

$T=0.4$ s，冲激的位置是 0.4、0.8、1.2、1.6 s。

> [!success] 考场答案
> From part (ii), $G(z)=\frac{1.101}{z-0.4493}$. Long division:
> $$
> \begin{array}{r|lllll}
>  & \phantom{+}1.101z^{-1} & +0.495z^{-2} & +0.222z^{-3} & +0.100z^{-4} & +\cdots \\
> \hline
> \rule{0pt}{2.7ex}z-0.4493 & \phantom{+}1.101 & & & & \\
>  & \phantom{+}1.101 & -0.495z^{-1} & & & \\
> \hline
> \rule{0pt}{2.7ex} & & \phantom{+}0.495z^{-1} & & & \\
>  & & \phantom{+}0.495z^{-1} & -0.222z^{-2} & & \\
> \hline
> \rule{0pt}{2.7ex} & & & \phantom{+}0.222z^{-2} & & \\
>  & & & \phantom{+}0.222z^{-2} & -0.100z^{-3} & \\
> \hline
> \rule{0pt}{2.7ex} & & & & \phantom{+}0.100z^{-3} & \cdots
> \end{array}
> $$
> $$
> G(z)=1.101z^{-1}+0.495z^{-2}+0.222z^{-3}+0.100z^{-4}+0.045z^{-5}+\cdots
> $$
> With $T=0.4$ s, the coefficient of $z^{-k}$ is the value at $t=0.4k$:
> $$
> \begin{aligned}
> g^{*}(t)={}&1.101\,\delta(t-0.4)+0.495\,\delta(t-0.8)+0.222\,\delta(t-1.2)\\
> &+0.100\,\delta(t-1.6)+0.045\,\delta(t-2)+\cdots
> \end{aligned}
> $$
> In general, $g(0)=0$ and $g(kT)=1.101\times0.4493^{\,k-1}$ for $k\ge1$.

> 讲义里的详细版：[[D-I 采样与 z 变换#4.1 幂级数法：长除|幂级数法：长除]]。

## D4 闭环传递函数

两份卷考过 2 问，共 7 分，都接在求 $G(z)$ 的后面：把输出送回来，求整个回路的传递函数。

### 接上反馈

输出直接送回来和设定值相减，中间没有别的方框，叫**单位负反馈**（unity negative feedback）：
![[答案 D 2025 卷 Q4c 闭环方框图.png]]
图上 $R$ 是设定值，$C$ 是输出，$E$ 是误差。
$K_P$ 是**比例增益**（proportional gain），误差先乘它，再送给 $G(z)$。

照着图写两句：$E=R-C$，$C=K_PG\,E$。
第一句代进第二句，得 $C=K_PG\,(R-C)$。
含 $C$ 的移到左边，得 $C\,(1+K_PG)=K_PG\,R$，所以：
$$
G_{cl}(z)=\frac{C(z)}{R(z)}=\frac{K_PG(z)}{1+K_PG(z)}
$$
没有比例增益时，$K_P=1$。

$G(z)$ 自己也是分式，代进去会分式套分式。
分子、分母同乘 $G(z)$ 的分母，就变成一条好记的规则：
- 新分子 = $K_P$ 乘原来的分子。
- 新分母 = 原来的分母加上新分子。

### 2025 卷 Q4(c)：比例增益 2 加单位反馈（3 分）

> For proportional gain, $K_P=2$, obtain the closed-loop transfer function in the z-domain when using unity feedback (i.e. negative feedback of the output). [3]

(a) 问求出 $G(z)=\dfrac{0.4532}{z-0.8187}$，照规则写：
- 新分子：(a) 问的 0.4532 多留一位是 0.45317，$2\times0.45317=0.9063$。
	直接用 $2\times0.4532=0.9064$ 往下算，末位差 1，也算对。
- 新分母：$z-0.8187+0.9063=z+0.0876$。

$K_P$ 在分子、分母里都要出现，只乘分子是常见的错。

> [!success] 考场答案
> From part (a), $G(z)=\frac{0.4532}{z-0.8187}$. With the proportional gain and **unity negative feedback**:
> $$
> \begin{aligned}
> K_PG(z)&=\frac{2\times0.45317}{z-0.8187}=\frac{0.9063}{z-0.8187}\\[6pt]
> G_{cl}(z)&=\frac{C(z)}{R(z)}=\frac{K_PG(z)}{1+K_PG(z)}=\frac{0.9063}{(z-0.8187)+0.9063}
> \end{aligned}
> $$
> $$
> \boxed{G_{cl}(z)=\frac{0.9063}{z+0.0876}}
> $$

### 2023 卷 Q4(c)：接上单位反馈，T = 1 s（4 分）

> Find the closed-loop sampled-data transfer function for the system in part (b).
> Assume a unity feedback configuration and the sample time as 1 s. [4]

(b) 问的结果代入 $T=1$，得 $G(z)=\dfrac{2(1-e^{-a})}{a\,(z-e^{-a})}$。
没有比例增益，$K_P=1$：
- 新分子：$2(1-e^{-a})$。
- 新分母：$a(z-e^{-a})+2(1-e^{-a})$，乘开合并，得 $az+2-(a+2)e^{-a}$。

$a$ 没有数值，答案就留着 $a$。

想核对，就取 $a=1$。
开环是 $\dfrac{1.264}{z-0.368}$，照规则，闭环的分母是 $z-0.368+1.264=z+0.896$。
代进上面的式子，常数项是 $2-3\times0.368=0.896$，一样。

> [!success] 考场答案
> From part (b) with $T=1$ s:
> $$
> G(z)=\frac{2}{a}\cdot\frac{1-e^{-a}}{z-e^{-a}}=\frac{2(1-e^{-a})}{a(z-e^{-a})}
> $$
> Block diagram with **unity negative feedback**:
> ![[答案 D 2023 卷 Q4c 闭环方框图.png]]
> From the diagram, $C(z)=G(z)\,[R(z)-C(z)]$, so
> $$
> G_{cl}(z)=\frac{C(z)}{R(z)}=\frac{G(z)}{1+G(z)}
> $$
> Multiply the numerator and the denominator by $a(z-e^{-a})$:
> $$
> \boxed{G_{cl}(z)=\frac{2(1-e^{-a})}{a(z-e^{-a})+2(1-e^{-a})}=\frac{2(1-e^{-a})}{az+2-(a+2)e^{-a}}}
> $$

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#3.1 单位反馈的闭环传递函数|单位反馈的闭环传递函数]]。

## D5 z 平面的零极点与稳定性

三份卷考过 4 问，共 15 分：两问说明稳定区怎样从 $s$ 平面搬到 $z$ 平面，两问对具体的 $G(z)$ 求零极点、判断稳定。

### 稳定区搬到了单位圆里面

连续系统的极点都在 $s$ 平面的左半边，系统就稳定。
采样以后看的是 $z$，两者的关系是 $z=e^{sT}$。
把 $s=\sigma+j\omega$ 代进去：
$$
z=e^{\sigma T}\,e^{j\omega T},\qquad\lvert z\rvert=e^{\sigma T}
$$
$e^{j\omega T}$ 的大小总是 1，只决定方向。
所以 $z$ 离原点多远，只看实部 $\sigma$：
- $\sigma<0$，左半平面：$\lvert z\rvert<1$，在半径为 1 的圆里面。
- $\sigma=0$，虚轴：$\lvert z\rvert=1$，正好在圆上。
- $\sigma>0$，右半平面：$\lvert z\rvert>1$，在圆外面。

这个以原点为圆心、半径为 1 的圆叫**单位圆**（unit circle）：
![[D-II 虚轴绕成单位圆.png]]
绿色是稳定区，红色是不稳定区。
左图的虚轴绕成了右图的单位圆。
沿虚轴从 ① 往上走到 ③，右图就从 $z=1$ 出发，逆时针走过上半圈。

**所以数字系统稳定的条件是：所有极点都在单位圆内。**
从响应也看得出来。
D3 的长除里，分母是 $z-0.607$，每个新系数都是上一个乘 0.607。
换成极点 $p$ 也一样：分母是 $z-p$，输出每过一个周期乘一次 $p$。
所以 $\lvert p\rvert<1$ 越乘越小，$\lvert p\rvert>1$ 越乘越大。

> [!warning] 看离原点多远，不看正负
> 误：$z=0.8187$ 是正的，所以不稳定。
> 正：$0.8187$ 在单位圆内，稳定；$-1.1$ 是负的，却在圆外，不稳定。

### 2022 卷 Q4(b)（5 分）与 2024 卷 Q4(c)（4 分）：s 平面的稳定区映到 z 平面

> Each region of the s-plane can be mapped into a corresponding region on the z-plane.
> Show how the stable region in the s-plane is mapped to the z-plane, and discuss how this relates to digital system stability. [5]

照上面讲的次序写：
1. 写出 $z=e^{sT}$ 和 $\lvert z\rvert=e^{\sigma T}$。
2. 画两个平面，涂出稳定区。
3. 左半平面、虚轴、右半平面各写一句，对应到哪里。
4. 写出稳定的条件，再写理由。
	极点正好在圆上是**临界稳定**（marginally stable），前提是这些极点不重复（simple poles）。
5. 补一条 $T$ 的影响。
	$G(z)$ 的系数里有 $T$，$T$ 一变，闭环极点就跟着移动。
	$T$ 小的时候稳定，$T$ 大了可能出圆。

答案的图里，同名的点一一对应：A、B 在左半平面，落在圆内；C 在虚轴上，落在圆上；D 在右半平面，落在圆外。
考场上标 A、C、D 三个点就够。

2024 卷只有 4 分，第 5 条可以省。

> [!success] 考场答案
> - **Mapping**: $z=e^{sT}$, where $T$ is the sampling period.
> 	With $s=\sigma+j\omega$, $z=e^{\sigma T}e^{j\omega T}$, so $\lvert z\rvert=e^{\sigma T}$ and the angle of $z$ is $\omega T$.
> - **Sketch**, with the stable regions labelled:
> ![[答案 D s 平面稳定区映到 z 平面.png]]
>
> - **Left half of the $s$-plane** ($\sigma<0$, stable): $\lvert z\rvert<1$, so it maps to the **inside of the unit circle**.
> - **Imaginary axis** ($\sigma=0$, marginal): $\lvert z\rvert=1$, so it maps **onto the unit circle**.
> - **Right half of the $s$-plane** ($\sigma>0$, unstable): $\lvert z\rvert>1$, so it maps to the **outside of the unit circle**.
> - **Digital stability**: because the stable half-plane becomes the inside of the unit circle, a digital system is **stable if all poles of its closed-loop transfer function lie inside the unit circle**, **unstable if any pole lies outside**, and marginally stable if simple poles lie on the circle and none outside.
> 	Reason: a pole at $z=p$ gives a term $p^{k}$ in the response, which dies away only if $\lvert p\rvert<1$.
> - **Effect of $T$**: the coefficients of $G(z)$ contain $T$, so the closed-loop poles **move when the sampling period changes**; a loop that is stable for a small $T$ can become unstable for a large $T$.

### 2025 卷 Q4(b)：求零极点并判稳（3 分）

> Determine the system's poles and zeros, and comment on its stability. [3]

the system 指 (a) 求出的 $G(z)=\dfrac{0.4532}{z-0.8187}$，这时还没有接反馈。
三样各 1 分：
- **极点**（pole）：让分母等于零的 $z$，就是 $0.8187$。
- **零点**（zero）：让分子等于零的 $z$。
	分子是常数，不会等于零，所以没有零点，英文写 no finite zeros。
- **稳定性**：$0.8187<1$，在单位圆内，稳定。

![[答案 D 2025 卷 Q4b 极点与响应.png]]
右图是送进去一个 1 以后，每个采样时刻的输出。
每过一个周期乘一次 0.8187，慢慢变成零。

> [!success] 考场答案
> - From part (a), $G(z)=\dfrac{0.4532}{z-0.8187}$.
> - **Pole**: $z-0.8187=0$ gives **$z=0.8187$** ($=e^{-2T}$, from the plant pole $s=-2$).
> - **Zeros**: the numerator is a constant, so there are **no finite zeros**.
> - **Stability**: $\lvert z\rvert=0.8187<1$, so the pole lies **inside the unit circle** and the system is **stable**; the response decays as $0.8187^{k}$ without oscillation.

### 2024 卷 Q4(d)：判断 (b) 给的系统是否稳定（3 分）

> (b) You are given a discrete-time transfer function in the z-domain:
> $$
> G(z)=\frac{z-0.5}{z^2-1.2z+0.7}
> $$
> (d) Find the stability of the system discussed in part (b). [3]

直接看 $G(z)$ 的极点，不用等 (b) 算出来。
1. 令分母等于零，用求根公式：$z=\dfrac{1.2\pm\sqrt{1.2^{2}-4\times0.7}}{2}=\dfrac{1.2\pm\sqrt{-1.36}}{2}=0.6\pm j0.583$。
2. 复数离原点的距离：$\sqrt{0.6^{2}+0.583^{2}}=\sqrt{0.7}=0.837$。
3. $0.837<1$，两个极点都在单位圆内，稳定。

心算就能核对：一对共轭极点相乘，等于分母的常数项 0.7，所以离原点都是 $\sqrt{0.7}$。

(b) 问把 $G(z)$ 换成了 $G(s)$，分母是 $2.9s^{2}+1.2s+2$，它的根是 $-0.207\pm j0.804$。
所以还可以到 $s$ 平面再看一次：
![[答案 D 2024 卷 Q4 两个平面上的零极点.png]]
叉是极点，圈是零点。
右图两个极点都在左半平面，结论也是稳定。

> [!success] 考场答案
> - **Poles of $G(z)$**: $z^{2}-1.2z+0.7=0$, so $z=\dfrac{1.2\pm\sqrt{1.44-2.8}}{2}=0.6\pm j0.583$.
> - **Magnitude**: $\lvert z\rvert=\sqrt{0.6^{2}+0.583^{2}}=\sqrt{0.7}=0.837<1$.
> - **Both poles lie inside the unit circle, so the system is stable.**
> - **Check in the $s$-plane**: the denominator of $G(s)$ found in part (b) is $2.9s^{2}+1.2s+2$, with roots $s=-0.207\pm j0.804$.
> 	Both have **negative real parts**, so the equivalent continuous-time system is **also stable**.

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#4.1 s 平面怎样映到 z 平面|s 平面怎样映到 z 平面]]、[[D-II 数字传递函数与稳定性#4.2 判稳：看极点离原点多远|判稳：看极点离原点多远]]。

## D6 双线性变换

2024 卷考过 1 问，7 分：把 $G(z)$ 换回 $G(s)$。

### 用一个分式代替指数

$z$ 和 $s$ 的准确关系是 $z=e^{sT}$。
代进 $G(z)$，到处都是指数，化不成分式。
所以用一个分式来近似。
$x$ 很小时 $e^{x}\approx1+x$，分子、分母各用一次：
$$
z=e^{sT}=\frac{e^{sT/2}}{e^{-sT/2}}\approx\frac{1+sT/2}{1-sT/2}
$$
这叫**双线性变换**（bilinear transformation）。
$T=1$ 时，就是题目给的 $z=\dfrac{1+s/2}{1-s/2}$。

极点的位置只是近似，但稳不稳不会变：单位圆内的极点，换过来正好在左半平面。
	原因：$T=1$ 时 $\lvert z\rvert=\dfrac{\lvert2+s\rvert}{\lvert2-s\rvert}$，分子是 $s$ 到 $-2$ 的距离，分母是 $s$ 到 $2$ 的距离。
	$s$ 在左半平面，离 $-2$ 更近，所以 $\lvert z\rvert<1$，反过来也成立。

### 2024 卷 Q4(b)：用给定的变换把 G(z) 换成 G(s)（7 分）

> You are given a discrete-time transfer function in the z-domain:
> $$
> G(z)=\frac{z-0.5}{z^2-1.2z+0.7}
> $$
> Use the inverse bilinear transformation to convert this digital transfer function to its equivalent continuous-time transfer function in the s-plane.
> The bilinear transformation is given by:
> $$
> z=\frac{(1+s/2)}{(1-s/2)}
> $$
> [7]

题目写 inverse，但给的式子已经是"$z$ 等于多少"，直接代进去就行，不用先解出 $s$。
后面全是通分和展开。

**第 1 步，去掉小分式。** 分子、分母同乘 2，$z=\dfrac{2+s}{2-s}$。

**第 2 步，代入分子。** 公分母是 $2-s$：
$$
z-0.5=\frac{(2+s)-0.5(2-s)}{2-s}=\frac{1+1.5s}{2-s}
$$

**第 3 步，代入分母。** 有 $z^{2}$，所以公分母是 $(2-s)^{2}$。
$z$ 那一项上下多乘一个 $2-s$，常数 0.7 上下多乘 $(2-s)^{2}$。
分子上的三项分别展开：
- $(2+s)^{2}=s^{2}+4s+4$
- $-1.2(2+s)(2-s)=-1.2(4-s^{2})=1.2s^{2}-4.8$，$s^{2}$ 的系数是正的，容易错
- $0.7(2-s)^{2}=0.7s^{2}-2.8s+2.8$

三项相加：$s^{2}$ 的系数是 $1+1.2+0.7=2.9$，$s$ 的系数是 $4-2.8=1.2$，常数是 $4-4.8+2.8=2$。

**第 4 步，相除。** 第 2 步的结果下面有一个 $2-s$，第 3 步的结果下面有两个，约掉一个，还剩一个留在分子上：
$$
G(s)=\frac{(1+1.5s)(2-s)}{2.9s^{2}+1.2s+2}
$$

**第 5 步，展开分子。** $(1+1.5s)(2-s)=2-s+3s-1.5s^{2}=-1.5s^{2}+2s+2$。

核对：$s=0$ 对应 $z=1$。
$G(s)$ 代 $s=0$ 得 $\dfrac{2}{2}=1$，$G(z)$ 代 $z=1$ 得 $\dfrac{0.5}{0.5}=1$，相同。

变换前后的零点、极点放在一起看：
![[答案 D 2024 卷 Q4 两个平面上的零极点.png]]
叉是极点，圈是零点。
左图的两个极点在单位圆内，换过去就在左半平面。
右图多出一个零点 $s=2$，来自第 4 步剩下的 $2-s$。

> [!success] 考场答案
> **Step 1: simplify the substitution** (multiply top and bottom by 2).
> $$
> z=\frac{1+s/2}{1-s/2}=\frac{2+s}{2-s}
> $$
>
> **Step 2: numerator.**
> $$
> z-0.5=\frac{(2+s)-0.5(2-s)}{2-s}=\frac{1+1.5s}{2-s}
> $$
>
> **Step 3: denominator**, over the common denominator $(2-s)^{2}$.
> $$
> z^{2}-1.2z+0.7=\frac{(2+s)^{2}-1.2(2+s)(2-s)+0.7(2-s)^{2}}{(2-s)^{2}}
> $$
> The three terms are $(2+s)^{2}=s^{2}+4s+4$, $\;-1.2(4-s^{2})=1.2s^{2}-4.8$ and $0.7(2-s)^{2}=0.7s^{2}-2.8s+2.8$, so
> $$
> \begin{aligned}
> z^{2}-1.2z+0.7&=\frac{(1+1.2+0.7)s^{2}+(4-2.8)s+(4-4.8+2.8)}{(2-s)^{2}}\\[4pt]
> &=\frac{2.9s^{2}+1.2s+2}{(2-s)^{2}}
> \end{aligned}
> $$
>
> **Step 4: divide; one factor $(2-s)$ cancels.**
> $$
> G(s)=\frac{1+1.5s}{2-s}\cdot\frac{(2-s)^{2}}{2.9s^{2}+1.2s+2}=\frac{(1+1.5s)(2-s)}{2.9s^{2}+1.2s+2}
> $$
>
> **Step 5: expand the numerator**, $(1+1.5s)(2-s)=2-s+3s-1.5s^{2}$.
> $$
> \boxed{G(s)=\frac{-1.5s^{2}+2s+2}{2.9s^{2}+1.2s+2}}
> $$
> **Check**: $s=0$ corresponds to $z=1$; $G(s)=\frac{2}{2}=1$ at $s=0$ and $G(z)=\frac{0.5}{0.5}=1$ at $z=1$.

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#5.3 把 G(z) 换回 G(s)|把 G(z) 换回 G(s)]]。

## D7 稳定的采样周期与稳态误差

四份卷没有单独考过。
Tutorial D 考过两问：$T$ 在什么范围内闭环稳定，阶跃输入的稳态误差是多少。

### 采样周期有上限

闭环极点是**特征方程**（characteristic equation）$1+G(z)=0$ 的根。
$G(z)$ 里有 $T$，所以极点随 $T$ 移动。
$T$ 太大，极点就跑出单位圆。
先求出极点，再要求极点在圆内，就得到 $T$ 的范围。

### 稳态误差

输出停稳以后，离设定值还差多少，叫**稳态误差**（steady-state error）。

闭环里 $E=R-C$，$C=G\,E$，合起来得 $E(z)=\dfrac{R(z)}{1+G(z)}$。
误差最后停在多少，用**终值定理**（final value theorem）求：
$$
e(\infty)=\lim_{z\to1}\,(1-z^{-1})\,E(z)
$$
设定值是单位阶跃（unit step，从 0 跳到 1，以后一直是 1）时，查 Table 1 得 $R(z)=\dfrac{z}{z-1}$。
它正好和 $1-z^{-1}=\dfrac{z-1}{z}$ 约掉，只剩：
$$
e(\infty)=\frac{1}{1+K_p},\qquad K_p=\lim_{z\to1}G(z)
$$
$K_p$ 叫**位置误差常数**（position error constant），就是 $G(z)$ 代 $z=1$ 的值，和比例增益 $K_P$ 不是一回事。

用之前先确认闭环稳定。
闭环不稳定时，误差越来越大，公式照样算得出一个数，但没有意义。

### Tutorial D Q1(b)(iv)(v)：稳定的采样周期范围与阶跃稳态误差

> Consider the closed-loop system shown in Figure Q1.
> Assume: $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$
> iv) Determine the range of sampling interval, $T$, that will make the system shown in Figure Q1 stable. [3]
> v) For the same system, find the steady-state error for a unit step input. [3]

Tutorial D 的 Figure Q1：
![[Tutorial D Figure Q1.png]]

**(iv)** (i) 问求出 $G(z)=\dfrac{2\,(1-e^{-2T})}{z-e^{-2T}}$。
闭环的分母是原来的分母加上分子，令它等于零：$z-e^{-2T}+2(1-e^{-2T})=0$，解出 $z=3e^{-2T}-2$。
极点是实数，在圆内就是 $-1<3e^{-2T}-2<1$。
三边都加 2，再除以 3，得 $\dfrac{1}{3}<e^{-2T}<1$：
- 右边 $e^{-2T}<1$，只要 $T>0$。
- 左边 $e^{-2T}>\dfrac{1}{3}$，取对数得 $-2T>-\ln3$，所以 $T<\dfrac{\ln3}{2}=0.549$ s。

$T$ 从 0 增大时，极点这样走：
![[答案 D Tutorial D Q1b 极点随采样周期移动.png|600]]
从 $z=1$ 出发，沿实轴往左，$T=0.549$ s 时到 $-1$，再大就出圆了。

**(v)** $G(z)$ 代 $z=1$，$K_p=\dfrac{2(1-e^{-2T})}{1-e^{-2T}}=2$，所以 $e(\infty)=\dfrac{1}{1+2}=\dfrac{1}{3}$。
答案的第一句先写闭环稳定的条件，再代公式。

看三个 $T$ 的阶跃响应：
![[答案 D 采样周期不同的闭环响应.png]]
前两个稳定，输出都停在 $\dfrac{2}{3}$，离 1 差 $\dfrac{1}{3}$，和 (v) 的结果一致。
第三个 $T=0.6$ s，超过了 0.549 s，越振越大。

> [!success] 考场答案
> (iv) From part (i), $G(z)=\frac{2(1-e^{-2T})}{z-e^{-2T}}$. The **characteristic equation** of the closed loop is $1+G(z)=0$:
> $$
> z-e^{-2T}+2(1-e^{-2T})=0\quad\Rightarrow\quad z=3e^{-2T}-2
> $$
> For **stability the pole must lie inside the unit circle**:
> $$
> -1<3e^{-2T}-2<1\quad\Rightarrow\quad\frac{1}{3}<e^{-2T}<1
> $$
> The right-hand side gives $T>0$; the left-hand side gives $2T<\ln3$. Therefore
> $$
> \boxed{0<T<\frac{\ln3}{2}=0.549\ \text{s}}
> $$
>
> (v) The loop must be stable, i.e. $0<T<0.549$ s. For a unit step, $R(z)=\frac{z}{z-1}$, and $E(z)=\frac{R(z)}{1+G(z)}$. By the **final value theorem**:
> $$
> \begin{aligned}
> e(\infty)&=\lim_{z\to1}(1-z^{-1})E(z)=\lim_{z\to1}\frac{z-1}{z}\cdot\frac{1}{1+G(z)}\cdot\frac{z}{z-1}=\frac{1}{1+K_p}\\[6pt]
> K_p&=\lim_{z\to1}G(z)=\frac{2(1-e^{-2T})}{1-e^{-2T}}=2
> \end{aligned}
> $$
> $$
> \boxed{e(\infty)=\frac{1}{1+2}=\frac{1}{3}\approx0.333}
> $$
> The error does not depend on $T$; the output settles at $\frac{2}{3}$.

> 讲义里的详细版：[[D-III 采样周期、增益与稳态误差#1.2 例：求稳定的采样周期范围|例：求稳定的采样周期范围]]、[[D-III 采样周期、增益与稳态误差#3.2 三种输入与三个误差常数|三种输入与三个误差常数]]。
