---
status: 已完成
---

# 题目 D 数字控制

> [!info] 这篇怎么用
> 收的是 Part D（讲义 D-I、D-II、D-III）的题：2022–2025 四份期末卷 Q4 的全部小问，共 80 分，加上自测题（self-assessment）Tutorial D 的全部小问。
> 同一类题放在一节，节首写这类题考过哪几问、回讲义哪一节看、怎么答。
> 每道题先放英文原题和分值，再放考场答案；考场答案里加粗的短语是得分要点，答案后面的中文只补理由和易错点。

## 题目一览

| 题型 | 考过的题 | 共几分 | 回讲义哪一节看 |
| --- | --- | --- | --- |
| D1 数字控制的优点、约束与采样的影响 | 2024 卷 Q4(a) 6 分；2022 卷 Q4(a)(iii) 3 分；2023 卷 Q4(a) 4 分、Q4(d) 4 分；2025 卷 Q4(d) 2 分；Tutorial D Q1(a) | 19 | [[D-I 采样与 z 变换#1.2 换来的好处\|D-I 1.2]]、[[D-I 采样与 z 变换#2.1 采样与保持\|D-I 2.1]]、[[D-I 采样与 z 变换#2.4 从数字回到模拟：零阶保持\|D-I 2.4]]、[[D-III 采样周期、增益与稳态误差#1.1 采样快慢各有什么代价\|D-III 1.1]] |
| D2 零阶保持器加被控对象：求 G(z) | 2025 卷 Q4(a) 12 分；2023 卷 Q4(b) 8 分；2022 卷 Q4(a)(i) 6 分；Tutorial D Q1(b)(i)(ii) | 26 | [[D-II 数字传递函数与稳定性#3.1 公式与五个步骤\|D-II 3.1]]、[[D-II 数字传递函数与稳定性#3.2 一阶对象的一般结果\|D-II 3.2]] |
| D3 幂级数法求采样时间函数 | 2022 卷 Q4(a)(ii) 6 分；Tutorial D Q1(b)(iii) | 6 | [[D-I 采样与 z 变换#4.1 幂级数法：长除\|D-I 4.1]] |
| D4 闭环传递函数 | 2023 卷 Q4(c) 4 分；2025 卷 Q4(c) 3 分 | 7 | [[D-II 数字传递函数与稳定性#4.1 单位反馈的闭环传递函数\|D-II 4.1]] |
| D5 z 平面的零极点与稳定性 | 2022 卷 Q4(b) 5 分；2024 卷 Q4(c) 4 分、Q4(d) 3 分；2025 卷 Q4(b) 3 分 | 15 | [[D-II 数字传递函数与稳定性#5.1 s 平面怎样映到 z 平面\|D-II 5.1]]、[[D-II 数字传递函数与稳定性#5.2 判据与练习\|D-II 5.2]] |
| D6 双线性变换 | 2024 卷 Q4(b) 7 分 | 7 | [[D-II 数字传递函数与稳定性#6.3 把 G(z) 换回 G(s)\|D-II 6.3]] |
| D7 稳定的采样周期与稳态误差 | Tutorial D Q1(b)(iv)(v) | 0 | [[D-III 采样周期、增益与稳态误差#1.2 例：求稳定的采样周期范围\|D-III 1.2]]、[[D-III 采样周期、增益与稳态误差#3.2 三种输入与三个误差常数\|D-III 3.2]] |

## D1 数字控制的优点、约束与采样的影响

这类叙述题四份卷年年都考，共 5 问 19 分：用数字计算机的优点考过 2024 卷 Q4(a)，数字化之前为什么先保持考过 2022 卷 Q4(a)(iii)，采样为什么影响闭环考过 2023 卷 Q4(a)，采样率取高取低的后果考过 2023 卷 Q4(d)，实现时的实际约束考过 2025 卷 Q4(d)。
采样给回路带来滞后的原因回 [[D-I 采样与 z 变换#2.4 从数字回到模拟：零阶保持|D-I 2.4]] 看。

**怎么答**：
1. 先看分值定条数：2 分一条的题，每条写结论、原因、落到题目给的对象；1 分一条的题，每条写结论加原因。
2. 问优点：从五条里挑题目要的条数。
	五条是：改程序就能改控制规律（flexibility），一台计算机管多个回路所以便宜（lower cost），抗噪声而且每次动作都一样（noise immunity and repeatability），能做模拟电路做不出的复杂算法（advanced algorithms），能记录数据和联网（data logging and networking）。
3. 问采样的影响：写成一条不断的因果链。
	控制器只在采样时刻看一次输出 → 两次采样之间控制量保持不变 → 阶梯形的控制量平均晚半个采样周期 $T/2$ → 回路多出相位滞后（phase lag）→ 超调变大、稳定裕度（stability margin，离失稳还差多少）变小，$T$ 太大时可能失稳。
4. 问采样率（sampling rate，每秒采样的次数，等于 $1/T$）高低：题目点名 performance、accuracy、stability，就按这三个词各写一条，每条写高、低两边，最后一句给取舍。
5. 问实际约束：先写约束的名字，再写约束限制了什么；常用的有运算时间、有限字长、执行器限幅、抗混叠滤波。

### 2024 卷 Q4(a)：工业机器人用数字计算机的三个优点（6 分）

> In modern control systems, digital computers are often used in the loop instead of traditional analog systems.
> Consider the case of an industrial robot used in a manufacturing plant, and discuss 3 key advantages of using digital computer in the control loop. [6]

**考场答案**：
- **Advantage 1: flexibility.**
	The control law is **software**, so it is changed by **editing the program or its parameters, not by rebuilding the hardware**.
	On the robot: when the arm changes from welding to assembly, or has to lift a heavier part, a new trajectory and new gains are simply loaded.
- **Advantage 2: lower cost, because one computer controls many loops.**
	**One computer is time-shared between many loops**, so it replaces many analog controllers.
	On the robot: each of the six joints needs its own position and speed loops; one computer closes all of them and coordinates the joints.
- **Advantage 3: noise immunity and repeatability.**
	Signals are processed as **binary numbers**, so **electrical noise, temperature drift and ageing of components** hardly affect them.
	On the robot: motors and welders nearby cause strong interference, but the arm still **repeats the same path in every cycle**, so the product quality is consistent.

**说明**：
- 6 分按三条各 2 分准备：优点和理由写一句，机器人上的例子写一句；只列三个名词拿不满分。
- 可以替换的两条：**advanced algorithms**（inverse kinematics, adaptive control and collision detection are impractical with analog circuits）；**data logging and networking**（the robot records data, reports faults and communicates with other machines on the line）。

### 2022 卷 Q4(a)(iii)：数字化之前为什么要先保持（3 分）

> Why are samples held before being digitized by using a zero-order sample-and-hold (Z.O.H.)? [3]

**考场答案**：
- The **analog-to-digital converter (ADC) needs a finite time** to turn a voltage into a binary number.
- If the **input kept changing during the conversion**, the number obtained would **not be the value at any definite instant**, so it would be in error.
- The hold therefore **keeps the sampled value constant until the conversion is finished** (zero-order: constant for the whole period $T$), so each number **represents the signal exactly at the sampling instant** $t=kT$.

转换期间送进 ADC 的电压，没有保持和有保持时各是什么样子：
![[答案 D 2022 卷 Q4a 先保持再转换.png]]
黄色的一段是转换时间：左图没有保持，输入在这段时间里变了红色箭头那么多；右图有保持，ADC 一直看到橙色的定值，就是 $kT$ 时刻的值。

**说明**：
- 3 分是一条因果：转换要时间，时间里输入会变，所以先保持；只写"保持是为了让信号稳定"缺了第一环。

### 2023 卷 Q4(a)：采样为什么影响闭环性能（4 分）

> Sampling of data has an effect on the performance of a closed-loop system.
> Briefly explain why this is the case. [4]

**考场答案**：
- **Feedback acts only at the sampling instants** $t=kT$: between two samples the controller has **no new information**, so errors and disturbances that appear there are **not corrected until the next sample**.
- The zero-order hold keeps the control signal **constant for a whole period**, so the signal is a **staircase that lags the continuous signal by about $T/2$ on average**.
- This **delay adds phase lag** to the loop and **reduces the stability margin**: overshoot and oscillation increase, and the closed loop can become **unstable if $T$ is too long**.
- The **closed-loop poles therefore depend on the sampling period $T$**, not only on the plant and the gain.
	Example: a first-order plant with unity feedback is stable for every positive gain in continuous time, but once it is sampled and held the gain has an upper limit.

第二条说的滞后画出来是：
![[答案 D 2023 卷 Q4a 保持带来的滞后.png]]
黑线是连续信号，橙线是保持以后的阶梯，蓝虚线是阶梯的平均；蓝虚线整体比黑线晚 $T/2$，$T$ 越大晚得越多。

**说明**：
- 题目问 why，四句要连成因果：没有新信息，控制量保持不变，产生滞后，稳定性变差。

### 2023 卷 Q4(d)：采样率取高取低的后果（4 分）

> Evaluate the implications of selecting a higher or lower sampling rate on the system's performance, accuracy, and stability. [4]

**考场答案**：
- **Performance**: a **higher rate** (smaller $T$) makes the loop behave **almost like the continuous one**, because the hold delay $T/2$ is short and errors are corrected quickly.
	A **lower rate** gives a longer delay, so the response has **more overshoot and oscillation** and reacts late to disturbances.
- **Accuracy**: a **higher rate follows fast changes** of the signal closely.
	A **lower rate loses what happens between samples**; below **twice the highest signal frequency, aliasing** makes a fast signal look like a slow one.
- **Stability**: a **higher rate** adds little phase lag, so a loop that is stable in continuous time keeps its closed-loop poles **inside the unit circle**.
	A **lower rate** adds phase lag and can push the poles **outside the unit circle, so the loop becomes unstable**.
- **Overall**: a higher rate improves all three, **but it costs more**: the computation must finish within a shorter $T$, faster converters and processors are needed, and rounding errors (finite word length) matter more.
	The rate should be **high enough to meet the specification, not as high as possible**.

同一个对象 $\frac{4}{s+2}$、同样的单位反馈，只改 $T$，单位阶跃响应是：
![[答案 D 采样周期不同的闭环响应.png]]
圆点是采样时刻的输出，灰虚线是连续控制的响应：$T=0.1$ s 时两者很接近，$T=0.4$ s 时来回振荡，$T=0.6$ s 时越振越大。

**说明**：
- Evaluate 要有判断：三条对比以后一定写最后的取舍，只列"高好低坏"不完整。
- 想加一个具体数字，可以写图里的例子：for the plant $\frac{4}{s+2}$ with a zero-order hold and unity feedback, the closed-loop pole is $z=3e^{-2T}-2$, so the loop is stable only for $T<0.549$ s。

### 2025 卷 Q4(d)：实现数字控制器的两个实际约束（2 分）

> State two practical constraints you must consider when implementing this digital controller in real hardware. [2]

**考场答案**：
- **Computation time**: the ADC conversion, the control calculation and the DAC output must all be **finished within one sampling period** ($T=0.1$ s); any delay reduces the stability margin.
- **Finite word length (quantization)**: the ADC, the DAC and the processor have a **limited number of bits**, so signals and coefficients such as 0.8187 are **rounded**, which causes small errors.

**说明**：
- State 只要求写出来，每条一句；题干说 this digital controller，带上本题的数（$T=0.1$ s、系数 0.8187）更贴题。
- 可以替换的两条：**actuator saturation**（the DAC and actuator outputs are limited, so $K_P$ cannot be made arbitrarily large）；**anti-aliasing filter**（the sampling frequency is 10 Hz, so signals above 5 Hz must be filtered out before sampling）。

### Tutorial D Q1(a)：数字控制的优点与计算机在回路里的位置

> The use of digital computers in control systems yields several advantages over analog systems.
> Explain it briefly and show where the computer is typically placed in the control loop using a block diagram. [3]

**考场答案**：
- **Flexibility**: the control law is **software**, so it can be changed or upgraded **without changing the hardware**.
- **Lower cost**: **one computer can control many loops** and replaces many analog controllers.
- **Noise immunity**: signals are processed as **numbers**, so noise, drift and ageing of components have little effect.
- **Position in the loop**: the computer **replaces the analog controller, between the summing junction and the plant**.
	An **ADC** turns the measured output into numbers, and a **DAC with a hold** turns the computed numbers back into an analog control signal.
- **Block diagram**:
![[答案 D Tutorial D Q1a 计算机在回路里的位置.png]]

蓝线上走的是数，灰线上走的是连续的电压；求和点画在计算机里，因为比较由程序完成。

**说明**：
- 图上必须有 ADC 和 DAC：只画一个 computer 方框，看不出数字部分怎样接进模拟回路。

## D2 零阶保持器加被控对象：求 G(z)

这是 Part D 分值最高的一类，考过 3 问 26 分：2025 卷 Q4(a)（12 分）、2023 卷 Q4(b)（8 分）、2022 卷 Q4(a)(i)（6 分）；三道题的被控对象都是一阶的 $\frac{K}{s+a}$，只换数字。
五个步骤的来历回 [[D-II 数字传递函数与稳定性#3.1 公式与五个步骤|D-II 3.1]] 看。

零阶保持器（zero-order hold，Z.O.H.，把每个采样值保持一个周期 $T$ 的环节）拆成两半：
![[答案 D 保持器加被控对象的拆法.png]]
橙色一路是 $1-e^{-Ts}$：$e^{-Ts}$ 就是晚一个周期，换成 $z^{-1}$。
绿色一路是剩下的 $\frac1s$ 并进被控对象，做部分分式以后查表。
两路相乘得到 $G(z)$。

**怎么答**：
1. 写出保持器和被控对象的乘积：$(1-e^{-Ts})\cdot\frac{G_1(s)}{s}$，$G_1(s)$ 是被控对象。
	两个环节之间没有采样开关，所以先在 $s$ 域相乘，再整体做 $z$ 变换。
2. 把 $1-e^{-Ts}$ 提到 $\mathcal{Z}\{\ \}$ 外面，换成 $1-z^{-1}=\frac{z-1}{z}$。
3. 对 $\frac{G_1(s)}{s}$ 做部分分式（partial fractions）。
	求 $\frac1s$ 的系数：遮住分母里的 $s$，其余部分代 $s=0$；求 $\frac{1}{s+a}$ 的系数：遮住 $s+a$，其余部分代 $s=-a$。
4. 查卷末的 Table 1（拉普拉斯变换和 z 变换的对照表）：$\frac1s\to\frac{z}{z-1}$，$\frac{1}{s+a}\to\frac{z}{z-e^{-aT}}$。
5. 乘回 $\frac{z-1}{z}$，约掉 $z$ 和 $z-1$，合并成一个分式；题目给了 $T$ 的数值，最后才代入。
6. 核对两处：极点应当是 $e^{-aT}$；代 $z=1$ 应当得到 $G_1(0)$。
	一阶对象的结果总是 $\frac{K}{s+a}\to\frac{K}{a}\cdot\frac{1-e^{-aT}}{z-e^{-aT}}$，用来核对，不能代替步骤。

Table 1 印在每份卷的最后一页，这类题只用第三行 $\frac1s$ 和第六行 $\frac{1}{s+a}$：
![[真题 卷末变换表 Table 1.png|560]]
最后两行的 $F(z)$ 里 $\cos(bt)$、$\sin(bt)$ 是印刷错误，用到时要把 $t$ 换成 $T$。

> [!warning] 同一个字母 G，卷面上指的东西不同
> 2023 卷的 $G(s)$、2025 卷的 $G_P(s)$、Tutorial D 的 $G_1(s)$ 都只是被控对象，保持器要自己乘上去。
> Tutorial D 另外给的 $G(s)=(1-e^{-Ts})\frac{4}{(s+2)s}$ 已经乘过保持器，不要再乘一次。

### 2025 卷 Q4(a)：对象 5/(s+2)，T = 0.1 s（12 分）

> A continuous-time system is described by the transfer function:
> $$
> G_P(s)=\frac{5}{s+2}
> $$
> Using a Zero-Order Hold (ZOH) with a sampling period $T=0.1$ s, derive the discrete-time transfer function $G(z)$.
> Note that the transfer function of a ZOH is $(1-e^{-Ts})/s$. [12]

卷面上的 Figure Q4a：
![[真题 2025 卷 Figure Q4a.png]]

**考场答案**：
**Step 1: cascade.** There is no sampler between the ZOH and the plant, so they are multiplied in the $s$-domain:
$$
G(s)=\frac{1-e^{-Ts}}{s}\cdot\frac{5}{s+2}=(1-e^{-Ts})\cdot\frac{5}{s(s+2)}
$$

**Step 2: take out the factor $1-e^{-Ts}$.** Since $z=e^{Ts}$, the delay $e^{-Ts}$ becomes $z^{-1}$:
$$
G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}
$$

**Step 3: partial fractions.**
$$
\begin{aligned}
\frac{5}{s(s+2)}&=\frac{A}{s}+\frac{B}{s+2},\qquad A=\left.\frac{5}{s+2}\right|_{s=0}=2.5,\qquad B=\left.\frac{5}{s}\right|_{s=-2}=-2.5\\[6pt]
\frac{5}{s(s+2)}&=\frac{2.5}{s}-\frac{2.5}{s+2}
\end{aligned}
$$

**Step 4: $z$-transform from Table 1.** $\frac{1}{s}\to\frac{z}{z-1}$ and $\frac{1}{s+a}\to\frac{z}{z-e^{-aT}}$ with $a=2$:
$$
\mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}=2.5\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)
$$

**Step 5: multiply by $\frac{z-1}{z}$ and simplify.**
$$
\begin{aligned}
G(z)&=2.5\cdot\frac{z-1}{z}\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)\\[6pt]
&=2.5\left(1-\frac{z-1}{z-e^{-2T}}\right)=2.5\cdot\frac{(z-e^{-2T})-(z-1)}{z-e^{-2T}}\\[6pt]
&=\frac{2.5\,(1-e^{-2T})}{z-e^{-2T}}
\end{aligned}
$$

**Step 6: substitute $T=0.1$ s.** $e^{-2T}=e^{-0.2}=0.8187$ and $2.5\,(1-e^{-0.2})=2.5\times0.18127=0.4532$:
$$
\boxed{G(z)=\frac{0.4532}{z-0.8187}}
$$
**Check**: at $z=1$, $G(1)=\frac{0.4532}{1-0.8187}=2.5=G_P(0)$.

**说明**：
- 题目写 derive，分给推导过程：六步的式子都写出来，直接套一般结果会丢步骤分。
- Figure Q4a 没有画反馈线，(a) 求的就是从采样开关到输出的开环 $G(z)$；反馈到 (c) 才接上。
- 最容易错：漏掉保持器自带的 $\frac1s$，只对 $\frac{5}{s+2}$ 查表，得到 $\frac{5(z-1)}{z-0.8187}$；代 $z=1$ 得 0 而不是 2.5，核对一步就能发现。
- 另一种可接受的写法是用 $z^{-1}$ 表示：$G(z)=\frac{0.4532z^{-1}}{1-0.8187z^{-1}}$。

### 2023 卷 Q4(b)：对象 2/(s+a)，T 不给数值（8 分）

> Derive the sampled-data transfer function of the following continuous-time plant G(s).
> Use a zero-order hold (Z.O.H.) and assume sample time T to be known. [8]
> $$
> G(s)=\frac{2}{s+a}
> $$
> $$
> Z.O.H.=\frac{(1-e^{-Ts})}{s}
> $$

**考场答案**：
**Step 1: cascade of the hold and the plant.**
$$
\frac{1-e^{-Ts}}{s}\cdot\frac{2}{s+a}=(1-e^{-Ts})\cdot\frac{2}{s(s+a)}
$$

**Step 2: $e^{-Ts}$ is a delay of one period, i.e. $z^{-1}$.**
$$
G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{2}{s(s+a)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{2}{s(s+a)}\right\}
$$

**Step 3: partial fractions** ($a\neq0$).
$$
\frac{2}{s(s+a)}=\frac{A}{s}+\frac{B}{s+a},\qquad A=\left.\frac{2}{s+a}\right|_{s=0}=\frac{2}{a},\qquad B=\left.\frac{2}{s}\right|_{s=-a}=-\frac{2}{a}
$$

**Step 4: $z$-transform from Table 1.**
$$
\mathcal{Z}\left\{\frac{2}{s(s+a)}\right\}=\frac{2}{a}\left(\frac{z}{z-1}-\frac{z}{z-e^{-aT}}\right)
$$

**Step 5: multiply and simplify.**
$$
\begin{aligned}
G(z)&=\frac{2}{a}\cdot\frac{z-1}{z}\left(\frac{z}{z-1}-\frac{z}{z-e^{-aT}}\right)\\[6pt]
&=\frac{2}{a}\left(1-\frac{z-1}{z-e^{-aT}}\right)=\frac{2}{a}\cdot\frac{(z-e^{-aT})-(z-1)}{z-e^{-aT}}
\end{aligned}
$$
$$
\boxed{G(z)=\frac{2}{a}\cdot\frac{1-e^{-aT}}{z-e^{-aT}}}
$$

**说明**：
- 与 2025 卷 Q4(a) 同法；$a$ 和 $T$ 都没有数值，答案保留字母，$\frac2a$ 不要漏。
- 核对：代 $z=1$ 得 $\frac2a$，等于对象的 $G(0)$。

### 2022 卷 Q4(a)(i)：对象 1/(s+1)（6 分）

> Consider the digital system shown in Figure Q4a.
> $$
> Z.O.H.=\frac{(1-e^{-Ts})}{s}
> $$
> (i) For the cascade system of Z.O.H and $(s+1)^{-1}$, find the sampled-data transfer function, $G(z)$.
> Make sure that you show intermediate steps. [6]

卷面上的 Figure Q4a：
![[真题 2022 卷 Figure Q4a.png]]

**考场答案**：
**Step 1: cascade.**
$$
G(s)=\frac{1-e^{-Ts}}{s}\cdot\frac{1}{s+1}=(1-e^{-Ts})\cdot\frac{1}{s(s+1)}
$$

**Step 2: $e^{-Ts}\to z^{-1}$.**
$$
G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{1}{s(s+1)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{1}{s(s+1)}\right\}
$$

**Step 3: partial fractions, then Table 1 with $a=1$.**
$$
\frac{1}{s(s+1)}=\frac{1}{s}-\frac{1}{s+1}\quad\Rightarrow\quad\mathcal{Z}\left\{\frac{1}{s(s+1)}\right\}=\frac{z}{z-1}-\frac{z}{z-e^{-T}}
$$

**Step 4: multiply and simplify.**
$$
\begin{aligned}
G(z)&=\frac{z-1}{z}\left(\frac{z}{z-1}-\frac{z}{z-e^{-T}}\right)\\[6pt]
&=1-\frac{z-1}{z-e^{-T}}=\frac{(z-e^{-T})-(z-1)}{z-e^{-T}}
\end{aligned}
$$
$$
\boxed{G(z)=\frac{1-e^{-T}}{z-e^{-T}}}
$$

**说明**：
- Figure Q4a 画了反馈线，但 (i) 只问保持器和 $(s+1)^{-1}$ 的级联，反馈不参与。
- (i) 没有给 $T$ 的数值，答案留 $e^{-T}$；$T=0.5$ s 到 (ii) 才用。

### Tutorial D Q1(b)(i)(ii)：对象 4/(s+2)，再代 T = 0.4 s

> Consider the closed-loop system shown in Figure Q1.
> Assume: $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$
> i) Find $G(z)$ for $G_1(s)$ in cascade with a zero-order sample and hold (z.o.h.). [5]
> ii) Calculate the sampled-data transfer function, $G(z)$, if the sample time, $T$, is 0.4 second. [2]

Tutorial D 的 Figure Q1：
![[Tutorial D Figure Q1.png]]

**考场答案**：
(i) $G(s)$ already contains the hold, so $G_1(s)=\frac{4}{s+2}$ and
$$
G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}
$$
Partial fractions and Table 1:
$$
\frac{4}{s(s+2)}=\frac{2}{s}-\frac{2}{s+2}\quad\Rightarrow\quad\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}=2\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)
$$
Multiply and simplify:
$$
G(z)=2\left(1-\frac{z-1}{z-e^{-2T}}\right)=\frac{2\,(1-e^{-2T})}{z-e^{-2T}}
$$

(ii) For $T=0.4$ s, $e^{-2T}=e^{-0.8}=0.4493$ and $2\,(1-0.4493)=1.101$:
$$
\boxed{G(z)=\frac{1.101}{z-0.4493}}
$$

**说明**：
- 核对：代 $z=1$ 得 $\frac{1.101}{0.5507}=2.00$，等于 $G_1(0)=\frac42=2$。

## D3 幂级数法求采样时间函数

这类题考过 1 问 6 分：2022 卷 Q4(a)(ii)；Tutorial D Q1(b)(iii) 是同型的题。
长除为什么能得到每一拍的值，回 [[D-I 采样与 z 变换#4.1 幂级数法：长除|D-I 4.1]] 看。

**怎么答**：
1. 先把 $T$ 的数值代进 $G(z)$，分子、分母都按 $z$ 的降幂排。
2. 做长除（long division），每一轮三步：余式的首项除以 $z$，得到商的一项；这一项乘整个除数，写在余式下面；两行相减，得到新的余式。
3. 商写成 $z^{-1}$ 的幂级数（power series）。
	$z^{-k}$ 表示晚 $k$ 拍，所以 $z^{-k}$ 前的系数就是 $t=kT$ 时刻的值 $g(kT)$。
4. 写出采样时间函数（sampled-time function）$g^{*}(t)=\sum g(kT)\,\delta(t-kT)$，至少写四项，再补一句通式。
5. 核对：分母是 $z-p$ 时，相邻两项之比都等于极点 $p$；所有系数加起来等于 $G(1)$。

### 2022 卷 Q4(a)(ii)：T = 0.5 s 的长除（6 分）

> Consider the digital system shown in Figure Q4a.
> (ii) Find the sampled-time function of $G(z)$, when the sample time $T$ is 0.5 s, using the power series method. [6]

**考场答案**：
**Step 1: numbers.** From part (i), $G(z)=\frac{1-e^{-T}}{z-e^{-T}}$. For $T=0.5$ s, $e^{-0.5}=0.607$, so
$$
G(z)=\frac{0.393}{z-0.607}
$$

**Step 2: long division.**
$$
\begin{array}{r|lllll}
 & \phantom{+}0.393z^{-1} & +0.239z^{-2} & +0.145z^{-3} & +0.088z^{-4} & +\cdots \\
\hline
\rule{0pt}{2.7ex}z-0.607 & \phantom{+}0.393 & & & & \\
 & \phantom{+}0.393 & -0.239z^{-1} & & & \\
\hline
\rule{0pt}{2.7ex} & & \phantom{+}0.239z^{-1} & & & \\
 & & \phantom{+}0.239z^{-1} & -0.145z^{-2} & & \\
\hline
\rule{0pt}{2.7ex} & & & \phantom{+}0.145z^{-2} & & \\
 & & & \phantom{+}0.145z^{-2} & -0.088z^{-3} & \\
\hline
\rule{0pt}{2.7ex} & & & & \phantom{+}0.088z^{-3} & \cdots
\end{array}
$$

**Step 3: power series.**
$$
G(z)=0.393z^{-1}+0.239z^{-2}+0.145z^{-3}+0.088z^{-4}+0.053z^{-5}+\cdots
$$

**Step 4: sampled-time function.** The coefficient of $z^{-k}$ is the value at $t=kT$, with $T=0.5$ s:
$$
\begin{aligned}
g^{*}(t)={}&0.393\,\delta(t-0.5)+0.239\,\delta(t-1)+0.145\,\delta(t-1.5)\\
&+0.088\,\delta(t-2)+0.053\,\delta(t-2.5)+\cdots
\end{aligned}
$$
In general, $g(0)=0$ and $g(kT)=0.393\times0.607^{\,k-1}$ for $k\ge1$.

系数 0.393、0.239、0.145……的含义：在 $t=0$ 送进一个大小为 1 的采样值，然后每 0.5 s 看一次输出：
![[答案 D 2022 卷 Q4a 采样时间函数.png]]
左图是保持器的输出，1 保持 0.5 s 以后回到 0；右图绿线是对象的输出，先上升再衰减，蓝色火柴杆是每 0.5 s 看到的值，正好是长除得到的系数。

**说明**：
- 分子比分母低一次，商从 $z^{-1}$ 开始，所以 $g(0)=0$：输出比输入晚一拍。
- 竖式里每一行减完都只剩一项，所以每个新系数就是上一个系数乘 0.607。
- 所有系数相加等于 $G(1)=1$；前五项加起来是 0.918，后面的项越来越小。

### Tutorial D Q1(b)(iii)：T = 0.4 s 的长除

> iii) Find the sampled-time function, via power series, for the sampled-data transfer function obtained in part (ii). [4]

**考场答案**：
From part (ii), $G(z)=\frac{1.101}{z-0.4493}$. Long division:
$$
\begin{array}{r|lllll}
 & \phantom{+}1.101z^{-1} & +0.495z^{-2} & +0.222z^{-3} & +0.100z^{-4} & +\cdots \\
\hline
\rule{0pt}{2.7ex}z-0.4493 & \phantom{+}1.101 & & & & \\
 & \phantom{+}1.101 & -0.495z^{-1} & & & \\
\hline
\rule{0pt}{2.7ex} & & \phantom{+}0.495z^{-1} & & & \\
 & & \phantom{+}0.495z^{-1} & -0.222z^{-2} & & \\
\hline
\rule{0pt}{2.7ex} & & & \phantom{+}0.222z^{-2} & & \\
 & & & \phantom{+}0.222z^{-2} & -0.100z^{-3} & \\
\hline
\rule{0pt}{2.7ex} & & & & \phantom{+}0.100z^{-3} & \cdots
\end{array}
$$
$$
G(z)=1.101z^{-1}+0.495z^{-2}+0.222z^{-3}+0.100z^{-4}+0.045z^{-5}+\cdots
$$
With $T=0.4$ s, the coefficient of $z^{-k}$ is the value at $t=0.4k$:
$$
\begin{aligned}
g^{*}(t)={}&1.101\,\delta(t-0.4)+0.495\,\delta(t-0.8)+0.222\,\delta(t-1.2)\\
&+0.100\,\delta(t-1.6)+0.045\,\delta(t-2)+\cdots
\end{aligned}
$$
In general, $g(0)=0$ and $g(kT)=1.101\times0.4493^{\,k-1}$ for $k\ge1$.

**说明**：
- 与 2022 卷 Q4(a)(ii) 同法，每个新系数是上一个乘 0.4493；冲激的位置是 $0.4k$，不要写成 $k$。

## D4 闭环传递函数

这类题考过 2 问 7 分：2023 卷 Q4(c)（4 分）、2025 卷 Q4(c)（3 分）；两问都接在求 $G(z)$ 的小问后面，都是单位负反馈（unity negative feedback）。
公式的来历回 [[D-II 数字传递函数与稳定性#4.1 单位反馈的闭环传递函数|D-II 4.1]] 看。

**怎么答**：
1. 抄下前一小问求出的 $G(z)$，画出方框图：求和点、比例增益（有的话）、$G(z)$、反馈线。
2. 写公式：$G_{cl}(z)=\frac{K_PG(z)}{1+K_PG(z)}$；没有比例增益时 $K_P=1$。
3. 代入以后上下同乘 $G(z)$ 的分母：新分子是 $K_P$ 乘 $G(z)$ 的分子，新分母是 $G(z)$ 的分母加上新分子。
4. 合并常数项，写成一个分式。

### 2023 卷 Q4(c)：接上单位反馈，T = 1 s（4 分）

> Find the closed-loop sampled-data transfer function for the system in part (b).
> Assume a unity feedback configuration and the sample time as 1 s. [4]

**考场答案**：
From part (b) with $T=1$ s:
$$
G(z)=\frac{2}{a}\cdot\frac{1-e^{-a}}{z-e^{-a}}=\frac{2(1-e^{-a})}{a(z-e^{-a})}
$$
Block diagram with **unity negative feedback**:
![[答案 D 2023 卷 Q4c 闭环方框图.png]]
From the diagram, $C(z)=G(z)\,[R(z)-C(z)]$, so
$$
G_{cl}(z)=\frac{C(z)}{R(z)}=\frac{G(z)}{1+G(z)}
$$
Multiply the numerator and the denominator by $a(z-e^{-a})$:
$$
\boxed{G_{cl}(z)=\frac{2(1-e^{-a})}{a(z-e^{-a})+2(1-e^{-a})}=\frac{2(1-e^{-a})}{az+2-(a+2)e^{-a}}}
$$

**说明**：
- 分母的常数项这样合并：$-ae^{-a}+2-2e^{-a}=2-(a+2)e^{-a}$。
- $a$ 没有数值，答案就留 $a$；拿 $a=1$ 自查：开环是 $\frac{1.264}{z-0.368}$，闭环是 $\frac{1.264}{z+0.896}$，常数项正好是 $1.264-0.368$。

### 2025 卷 Q4(c)：比例增益 2 加单位反馈（3 分）

> For proportional gain, $K_P=2$, obtain the closed-loop transfer function in the z-domain when using unity feedback (i.e. negative feedback of the output). [3]

**考场答案**：
From part (a), $G(z)=\frac{0.4532}{z-0.8187}$. With the proportional gain and unity feedback the loop is:
![[答案 D 2025 卷 Q4c 闭环方框图.png]]
$$
\begin{aligned}
K_PG(z)&=\frac{2\times0.45317}{z-0.8187}=\frac{0.9063}{z-0.8187}\\[6pt]
G_{cl}(z)&=\frac{C(z)}{R(z)}=\frac{K_PG(z)}{1+K_PG(z)}=\frac{0.9063}{(z-0.8187)+0.9063}
\end{aligned}
$$
$$
\boxed{G_{cl}(z)=\frac{0.9063}{z+0.0876}}
$$
The closed-loop pole $z=-0.0876$ is inside the unit circle, so the closed loop is stable.

**说明**：
- $K_P$ 在分子、分母里都要出现；只乘分子是常见的错。
- 用四位小数 $2\times0.4532=0.9064$ 往下算，得到 $\frac{0.9064}{z+0.0877}$，末位差 1 是舍入，两种写法都对。

## D5 z 平面的零极点与稳定性

这类题考过 4 问 15 分：$s$ 平面的稳定区怎样映到 $z$ 平面，2022 卷 Q4(b)（5 分）和 2024 卷 Q4(c)（4 分）题干相同；对具体的 $G(z)$ 求零极点、判稳，考过 2025 卷 Q4(b)（3 分）和 2024 卷 Q4(d)（3 分）。
判稳的依据回 [[D-II 数字传递函数与稳定性#5.1 s 平面怎样映到 z 平面|D-II 5.1]] 看。

**怎么答**：
1. 映射题先写 $z=e^{sT}$，代入 $s=\sigma+j\omega$，得到 $\lvert z\rvert=e^{\sigma T}$。
2. 画两个并排的平面，按 $\sigma<0$、$\sigma=0$、$\sigma>0$ 三种情况各写一句对应到哪里。
3. 接着写判据：全部闭环极点都在单位圆（unit circle，以原点为圆心、半径为 1 的圆）内才稳定；再补一句 $T$ 会移动极点。
4. 求零极点：分母等于零的根是极点，分子等于零的根是零点；分子是常数就写"没有有限零点"。
5. 判稳：算每个极点的模，和 1 比；复数极点 $\alpha\pm j\beta$ 的模是 $\sqrt{\alpha^{2}+\beta^{2}}$。

> [!warning] z 平面上看模，不看实部的正负
> 误：$z=0.8187$ 的实部是正的，所以不稳定。
> 正：$\lvert0.8187\rvert<1$，在单位圆内，稳定；$z=-1.1$ 的实部是负的，却在单位圆外，不稳定。

### 2022 卷 Q4(b)（5 分）与 2024 卷 Q4(c)（4 分）：s 平面的稳定区映到 z 平面

> Each region of the s-plane can be mapped into a corresponding region on the z-plane.
> Show how the stable region in the s-plane is mapped to the z-plane, and discuss how this relates to digital system stability. [5]

**考场答案**：
- **Mapping**: $z=e^{sT}$, where $T$ is the sampling period.
	With $s=\sigma+j\omega$, $z=e^{\sigma T}e^{j\omega T}$, so $\lvert z\rvert=e^{\sigma T}$ and the angle of $z$ is $\omega T$.
- **Sketch**, with the stable regions labelled:
![[答案 D s 平面稳定区映到 z 平面.png]]

- **Left half of the $s$-plane** ($\sigma<0$, stable): $\lvert z\rvert<1$, so it maps to the **inside of the unit circle**.
- **Imaginary axis** ($\sigma=0$, marginal): $\lvert z\rvert=1$, so it maps **onto the unit circle**.
- **Right half of the $s$-plane** ($\sigma>0$, unstable): $\lvert z\rvert>1$, so it maps to the **outside of the unit circle**.
- **Digital stability**: because the stable half-plane becomes the inside of the unit circle, a digital system is **stable if all poles of its closed-loop transfer function lie inside the unit circle**, **unstable if any pole lies outside**, and marginally stable if simple poles lie on the circle and none outside.
	Reason: a pole at $z=p$ gives a term $p^{k}$ in the response, which dies away only if $\lvert p\rvert<1$.
- **Effect of $T$**: the coefficients of $G(z)$ contain $T$, so the closed-loop poles **move when the sampling period changes**; a loop that is stable for a small $T$ can become unstable for a large $T$.

**说明**：
- 图里同名的点一一对应：A、B 稳定，落在圆内；C 在虚轴上，落在圆周上；D 不稳定，落在圆外；$s=0$ 对应 $z=1$。
	考场上画两个平面，涂出稳定区，再标 A、C、D 三个点就够。
- 2024 卷是 4 分，最后一条（$T$ 的影响）可以省。

### 2025 卷 Q4(b)：求零极点并判稳（3 分）

> Determine the system's poles and zeros, and comment on its stability. [3]

**考场答案**：
- From part (a), $G(z)=\dfrac{0.4532}{z-0.8187}$.
- **Pole**: $z-0.8187=0$ gives **$z=0.8187$** ($=e^{-2T}$, from the plant pole $s=-2$).
- **Zeros**: the numerator is a constant, so there are **no finite zeros**.
- **Stability**: $\lvert z\rvert=0.8187<1$, so the pole lies **inside the unit circle** and the system is **stable**; the response decays as $0.8187^{k}$ without oscillation.

极点的位置和 $G(z)$ 的采样时间函数：
![[答案 D 2025 卷 Q4b 极点与响应.png]]
极点在圆内的正实轴上，所以序列每拍乘 0.8187，一路衰减到零，不变号。

**说明**：
- the system 指 (a) 求出的 $G(z)$，这时还没有接反馈；(c) 接上反馈以后，极点变成 $-0.0876$。

### 2024 卷 Q4(d)：判断 (b) 给的系统是否稳定（3 分）

> (b) You are given a discrete-time transfer function in the z-domain:
> $$
> G(z)=\frac{z-0.5}{z^2-1.2z+0.7}
> $$
> (d) Find the stability of the system discussed in part (b). [3]

**考场答案**：
- **Poles of $G(z)$**: $z^{2}-1.2z+0.7=0$, so $z=\dfrac{1.2\pm\sqrt{1.44-2.8}}{2}=0.6\pm j0.583$.
- **Magnitude**: $\lvert z\rvert=\sqrt{0.6^{2}+0.583^{2}}=\sqrt{0.7}=0.837<1$.
- **Both poles lie inside the unit circle, so the system is stable.**
- **Check in the $s$-plane**: the denominator of $G(s)$ found in part (b) is $2.9s^{2}+1.2s+2$, with roots $s=-0.207\pm j0.804$.
	Both have **negative real parts**, so the equivalent continuous-time system is **also stable**.

两个平面上的零极点：
![[答案 D 2024 卷 Q4 两个平面上的零极点.png]]
叉是极点，圈是零点；左图的蓝线是极点到原点的距离 0.837，比半径 1 短；右图的两个极点在左半平面，结论一致。

**说明**：
- 第一条路（求 $z$ 平面极点的模）已经够 3 分，而且不依赖 (b) 的计算；(b) 算错也不会连累 (d)。
- 二次项系数为 1 时，一对共轭极点的模的平方就是常数项：$\lvert z\rvert^{2}=0.7$，可以心算核对。

## D6 双线性变换

这类题考过 1 问 7 分：2024 卷 Q4(b)。
双线性变换（bilinear transformation，用一个分式把 $z$ 换成 $s$，单位圆内正好对应左半平面）的来历回 [[D-II 数字传递函数与稳定性#6.3 把 G(z) 换回 G(s)|D-II 6.3]] 看。

**怎么答**：
1. 把给定的式子上下同乘 2，化成 $z=\frac{2+s}{2-s}$，后面的计算不再带分数。
2. 分子、分母分开代入，各自通分：一次式的公分母是 $2-s$，二次式的公分母是 $(2-s)^{2}$。
3. 两式相除，约掉一个 $2-s$，剩下的一个 $2-s$ 留在分子上。
4. 展开、合并同类项，写成一个分式。
5. 核对：$s=0$ 对应 $z=1$，所以 $G(s)$ 在 $s=0$ 的值应当等于 $G(z)$ 在 $z=1$ 的值。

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

**考场答案**：
**Step 1: simplify the substitution** (multiply top and bottom by 2).
$$
z=\frac{1+s/2}{1-s/2}=\frac{2+s}{2-s}
$$

**Step 2: numerator.**
$$
z-0.5=\frac{(2+s)-0.5(2-s)}{2-s}=\frac{1+1.5s}{2-s}
$$

**Step 3: denominator**, over the common denominator $(2-s)^{2}$.
$$
z^{2}-1.2z+0.7=\frac{(2+s)^{2}-1.2(2+s)(2-s)+0.7(2-s)^{2}}{(2-s)^{2}}
$$
The three terms are $(2+s)^{2}=s^{2}+4s+4$, $\;-1.2(4-s^{2})=1.2s^{2}-4.8$ and $0.7(2-s)^{2}=0.7s^{2}-2.8s+2.8$, so
$$
z^{2}-1.2z+0.7=\frac{(1+1.2+0.7)s^{2}+(4-2.8)s+(4-4.8+2.8)}{(2-s)^{2}}=\frac{2.9s^{2}+1.2s+2}{(2-s)^{2}}
$$

**Step 4: divide; one factor $(2-s)$ cancels.**
$$
G(s)=\frac{1+1.5s}{2-s}\cdot\frac{(2-s)^{2}}{2.9s^{2}+1.2s+2}=\frac{(1+1.5s)(2-s)}{2.9s^{2}+1.2s+2}
$$

**Step 5: expand the numerator**, $(1+1.5s)(2-s)=2-s+3s-1.5s^{2}$.
$$
\boxed{G(s)=\frac{-1.5s^{2}+2s+2}{2.9s^{2}+1.2s+2}}
$$
**Check**: $s=0$ corresponds to $z=1$; $G(s)=\frac{2}{2}=1$ at $s=0$ and $G(z)=\frac{0.5}{0.5}=1$ at $z=1$.

变换前后的零极点：
![[答案 D 2024 卷 Q4 两个平面上的零极点.png]]
$z$ 平面的零点 0.5 换到 $s=-0.667$，一对极点换到左半平面；$s$ 平面多出的零点 $s=2$ 来自 Step 4 剩下的 $2-s$。

**说明**：
- 题目说 inverse，给的式子已经是"$z$ 等于 $s$ 的分式"，直接代入即可，不用先反解出 $s$。
- 最容易错两处：Step 3 的 $-1.2(4-s^{2})$ 展开后 $s^{2}$ 项是正的；Step 4 只约掉一个 $2-s$，不能把两个都约掉。
- 上下同除以 2.9 也对：$G(s)=\frac{-0.517s^{2}+0.690s+0.690}{s^{2}+0.414s+0.690}$。

## D7 稳定的采样周期与稳态误差

四份卷没有单独考过这类计算，Tutorial D 考过两问：Q1(b)(iv) 求让闭环稳定的 $T$ 的范围，(v) 求单位阶跃输入的稳态误差（steady-state error）。
$T$ 的范围怎样求回 [[D-III 采样周期、增益与稳态误差#1.2 例：求稳定的采样周期范围|D-III 1.2]] 看。

**怎么答**：
1. 写闭环特征方程（characteristic equation）$1+G(z)=0$，$T$ 保留字母，解出闭环极点，得到 $T$ 的函数。
2. 令极点的模小于 1；极点是实数时，写成 $-1<z<1$，两边分别解出 $T$。
3. 求稳态误差之前先说明闭环稳定，否则终值定理（final value theorem）不能用。
4. 阶跃输入：先算 $K_p=\lim_{z\to1}G(z)$，再代 $e(\infty)=\frac{1}{1+K_p}$。
	$K_p$ 是位置误差常数（position error constant），小写下标；2025 卷的 $K_P$ 是比例增益，两者不是一回事。

### Tutorial D Q1(b)(iv)(v)：稳定的采样周期范围与阶跃稳态误差

> Consider the closed-loop system shown in Figure Q1.
> Assume: $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$
> iv) Determine the range of sampling interval, $T$, that will make the system shown in Figure Q1 stable. [3]
> v) For the same system, find the steady-state error for a unit step input. [3]

Tutorial D 的 Figure Q1：
![[Tutorial D Figure Q1.png]]

**考场答案**：
(iv) From part (i), $G(z)=\frac{2(1-e^{-2T})}{z-e^{-2T}}$. The **characteristic equation** of the closed loop is $1+G(z)=0$:
$$
z-e^{-2T}+2(1-e^{-2T})=0\quad\Rightarrow\quad z=3e^{-2T}-2
$$
For **stability the pole must lie inside the unit circle**:
$$
-1<3e^{-2T}-2<1\quad\Rightarrow\quad\frac{1}{3}<e^{-2T}<1
$$
The right-hand side gives $T>0$; the left-hand side gives $2T<\ln3$. Therefore
$$
\boxed{0<T<\frac{\ln3}{2}=0.549\ \text{s}}
$$

(v) The loop must be stable, i.e. $0<T<0.549$ s. For a unit step, $R(z)=\frac{z}{z-1}$, and $E(z)=\frac{R(z)}{1+G(z)}$. By the **final value theorem**:
$$
\begin{aligned}
e(\infty)&=\lim_{z\to1}(1-z^{-1})E(z)=\lim_{z\to1}\frac{z-1}{z}\cdot\frac{1}{1+G(z)}\cdot\frac{z}{z-1}=\frac{1}{1+K_p}\\[6pt]
K_p&=\lim_{z\to1}G(z)=\frac{2(1-e^{-2T})}{1-e^{-2T}}=2
\end{aligned}
$$
$$
\boxed{e(\infty)=\frac{1}{1+2}=\frac{1}{3}\approx0.333}
$$
The error does not depend on $T$; the output settles at $\frac{2}{3}$.

$T$ 从 0 增大时闭环极点怎样移动：
![[答案 D Tutorial D Q1b 极点随采样周期移动.png|600]]
极点从 $z=1$ 出发沿实轴往左走，$T=0.549$ s 时到 $z=-1$，再大就出圆。

三个 $T$ 对应的单位阶跃响应：
![[答案 D 采样周期不同的闭环响应.png]]
前两个 $T$ 稳定，输出都停在 $\frac23$，离目标 1 差 $\frac13$，与 (v) 的结果一致；$T=0.6$ s 已经出界，输出发散。

**说明**：
- 极点取负值时输出每拍换一次方向，所以 $T=0.4$ s（极点 $-0.652$）的响应来回振荡着收敛。
- $T=0.6$ s 代进 (v) 的公式仍然得到 $\frac13$，但输出发散，算出的 $\frac13$ 没有意义；所以 (v) 的第一句要写稳定条件。
- 连续控制时闭环极点是 $s=-6$，一直稳定；$T$ 的上限完全是采样和保持的滞后带来的。
