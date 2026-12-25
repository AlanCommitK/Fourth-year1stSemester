---
status: 已完成
---

# 题目 D 数字控制

> [!info] 这一篇讲什么
> 控制器换成计算机以后，计算机每隔一小段时间才读一次被控装置的输出、送出一次控制信号。
> 这一篇讲这样的回路怎样算、什么时候稳定。
> 绿色框里是英文考场答案，加粗的短语是得分要点。
> 四份卷每份都有一整道大题考这一部分。

## 题目一览

| 题型 | 考过的题 | 共几分 |
| --- | --- | --- |
| D1 数字控制的优点、约束与采样的影响 | 2024 卷 Q4(a) 6 分；2022 卷 Q4(a)(iii) 3 分；2023 卷 Q4(a) 4 分、Q4(d) 4 分；2025 卷 Q4(d) 2 分；Tutorial D Q1(a) | 19 |
| D2 零阶保持器加被控对象：求 G(z) | 2025 卷 Q4(a) 12 分；2023 卷 Q4(b) 8 分；2022 卷 Q4(a)(i) 6 分；Tutorial D Q1(b)(i)(ii) | 26 |
| D3 幂级数法求采样时间函数 | 2022 卷 Q4(a)(ii) 6 分；Tutorial D Q1(b)(iii) | 6 |
| D4 闭环传递函数 | 2023 卷 Q4(c) 4 分；2025 卷 Q4(c) 3 分 | 7 |
| D5 z 平面的零极点与稳定性 | 2022 卷 Q4(b) 5 分；2024 卷 Q4(c) 4 分；2025 卷 Q4(b) 3 分 | 12 |
| D6 双线性变换 | 2024 卷 Q4(b) 7 分、Q4(d) 3 分 | 10 |
| D7 稳定的采样周期与稳态误差 | Tutorial D Q1(b)(iv)(v) | 0 |

Tutorial D 是课程的练习题，没有分。

## D1 数字控制的优点、约束与采样的影响

四份卷每年都考，共 5 问 19 分，全是文字题：数字控制有什么优点，电压变成数之前为什么要先保持住，采样为什么影响闭环，采样率取高取低的后果，实现时有哪些约束。

### 要用的知识

#### 计算机在回路里做什么

以前的控制器是用运放、电阻、电容搭成的模拟电路，时时刻刻都在比较设定值（希望输出达到的值）和输出、算出控制信号。
现在换成一台计算机。
例如工业机器人的一个关节由电机带动，要转到指定的角度：输出是关节的转角，控制信号是送给电机的电压。
计算机两侧各加一个转换器：
- **模数转换器**（analog-to-digital converter，ADC）：把电压变成数，送进计算机。
- **数模转换器**（digital-to-analog converter，DAC）：把数变回电压，送给电机。

![[D-I 数字控制回路.png]]
- 浅蓝底里面是计算机：$\Sigma$ 是求和点，用设定值 $r(kT)$ 减去读到的输出 $y(kT)$；program 是程序，由这个差（误差）算出控制信号 $u(kT)$。
- $kT$ 是计算机第 $k$ 次读输出的时刻，相邻两次隔固定的时间 $T$。
	输出读回来、和设定值比较，这样的回路叫**闭环**（closed loop）。
- 浅蓝底外面是被控的装置：actuator 是执行器（这里是电机），process 是关节的转动，sensor 是传感器，量出转角。
- 蓝色虚线上走的是一个个数，隔一段时间才有一个，叫**数字信号**（digital signal）；灰色实线上走的是电压和角度，每一刻都有值，叫**模拟信号**（analog signal）。

计算机每隔一段固定的时间读一次输出、算一次、送出一次：
- 隔一段时间读一次，叫**采样**（sampling）；相邻两次采样隔开的时间叫**采样周期**（sampling period），记作 $T$。
	一个采样周期也叫一拍。
- 每秒采几次叫**采样率**（sampling rate），等于 $\dfrac{1}{T}$。

DAC 每拍只收到一个数，在收到下一个数以前，一直输出这个数对应的电压，所以送出去的 $u(t)$ 是一级一级的阶梯（图中橙线）。
这叫**零阶保持**（zero-order hold，ZOH）：两拍之间保持成一个常数（常数是零次多项式，所以叫零阶）。

### 2024 卷 Q4(a)：工业机器人用数字计算机的三个优点（6 分）

> In modern control systems, digital computers are often used in the loop instead of traditional analog systems.
> Consider the case of an industrial robot used in a manufacturing plant, and discuss 3 key advantages of using digital computer in the control loop. [6]

题目要结合**工业机器人**，**讨论**（discuss）计算机进回路的**三个主要优点**。
五条优点任选三条：

| 优点 | 理由 | 落到机器人上 |
| --- | --- | --- |
| 改起来容易（flexibility）（**要记住**） | 控制规律（怎样由误差算出控制信号）是程序，改程序或参数就行，不用动硬件 | 从焊接改做装配，或者要搬更重的零件，载入新的运动路线（trajectory）和新的增益（gains，控制器把误差放大的倍数） |
| 成本低（lower cost）（**要记住**） | 一台计算机轮流管很多个控制回路，代替许多台模拟控制器 | 工业机器人一般有六个关节，每个关节有位置环和速度环（环就是控制回路）；一台计算机全部管起来，还能协调各个关节 |
| 抗噪声，每次都一样（noise immunity and repeatability）（**要记住**） | 信号是二进制的数，噪声、温度漂移、元件老化几乎不影响 | 旁边的电机和焊机干扰很强，每次走的路线仍然相同，产品质量才稳定 |
| 能做复杂的算法（advanced algorithms） | 程序能查表、能判断、能同时算很多个量，模拟电路很难做 | 判断手臂有没有撞到东西（碰撞检测） |
| 能记录、能联网（data logging and networking） | 每次的读数都在内存里，可以保存，也可以通过网络发出去 | 记录运行数据，出了故障就报告 |

> [!example]- 为什么二进制的数不怕噪声
> ![[D-I 抗噪声.png]]
> 左图用电压的大小表示信号，原来是 3.2 V；叠上噪声以后，只看红线分不清原来是多少伏。
> 右图只分高、低两档：高于黄线（threshold，门限）读成 1，低于读成 0；噪声没有大到越过黄线，读出来的每一位都对。
> 模拟控制器的增益由电阻、电容的值决定，会随温度、年月漂移；计算机里的增益是存在内存里的数，不会变。

**要记住**：改起来容易（改程序）、成本低（一台计算机管多个回路）、抗噪声（信号是二进制的数）。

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

题目要两样：**简要说明数字控制的优点**，再用**框图**画出**计算机放在回路的哪里**。
优点：
- 控制规律是程序，改程序就行，不用动硬件（改起来容易）。
- 一台计算机管很多回路，代替许多台模拟控制器（成本低）。
- 信号是数，不怕噪声、漂移和老化（抗噪声）。

框图里计算机代替原来的控制器，放在被控对象前面（**要记住**）：
![[答案 D Tutorial D Q1a 计算机在回路里的位置.png]]
- $R$ 是设定值，$C$ 是输出。
- 从 $R$ 往右依次是：计算机（蓝色虚线框，里面是求和点 $\Sigma$ 和控制算法 control algorithm）、DAC 加保持（DAC + hold）、执行器（actuator）、被控对象（plant）。
- $C$ 经传感器（sensor）、ADC 送回求和点的减号端。
- 蓝线上走的是数，灰线上走的是模拟信号。

**要记住**：计算机（求和点加控制算法）代替原来的控制器，放在被控对象前面；计算机两头各一个转换器：DAC 加保持送出，ADC 读回。

> [!success] 考场答案
> - **Flexibility**: the control law is **software**, so it can be changed or upgraded **without changing the hardware**.
> - **Lower cost**: **one computer can control many loops** and replaces many analog controllers.
> - **Noise immunity**: signals are processed as **numbers**, so noise, drift and ageing of components have little effect.
> - **Position in the loop**: the computer **replaces the analog controller** in front of the plant and also **compares the output with the reference**; an **ADC** turns the measured output into numbers, and a **DAC with a hold** turns the computed numbers back into an analog control signal:
> ![[答案 D Tutorial D Q1a 计算机在回路里的位置.png]]

### 2022 卷 Q4(a)(iii)：数字化之前为什么要先保持（3 分）

> Why are samples held before being digitized by using a zero-order sample-and-hold (Z.O.H.)? [3]

题目问**为什么 ADC 转换之前要先把采样值保持住**：转换要时间 → 期间电压会变、数不准 → 所以先保持住再转换（**要记住**）。
传感器的电压先采下来、保持成常数，再交给 ADC；这一步叫采样保持（sample-and-hold），保持的做法和 DAC 那头的[[#计算机在回路里做什么|零阶保持]]一样：把一个值保持成常数。
![[答案 D 2022 卷 Q4a 先保持再转换.png]]
黄色的一段是 ADC 的转换时间。
- 左图没有保持：转换期间电压还在变，红色箭头就是变了多少，得到的数说不清是哪一刻的电压。
- 右图先保持住：ADC 一直看到橙色的定值，得到的数就是 $kT$ 时刻的电压。

**要记住**：ADC 转换要时间；转换期间电压在变，得到的数说不清是哪一刻的；所以先保持成常数，转换完再放开。

> [!success] 考场答案
> - The **analog-to-digital converter (ADC) needs a finite time** to turn a voltage into a binary number.
> - If the **input kept changing during the conversion**, the number obtained would **not be the value at any definite instant**, so it would be in error.
> - The hold therefore **keeps the sampled value constant until the conversion is finished** (a zero-order hold keeps it for the whole period $T$), so each number **represents the signal exactly at the sampling instant** $t=kT$.

### 2023 卷 Q4(a)：采样为什么影响闭环性能（4 分）

> Sampling of data has an effect on the performance of a closed-loop system.
> Briefly explain why this is the case. [4]

题目问**为什么采样会影响闭环的性能**（briefly explain why）：
1. 计算机只在采样时刻看一次输出，两次之间没有新信息；两次之间来了扰动，也要等下一次采样才纠正（**要记住**）。
2. 保持让控制信号成了一级一级的阶梯，比每一刻都重新算的信号平均晚 $\dfrac{T}{2}$（**要记住**）：
![[答案 D 2023 卷 Q4a 保持带来的滞后.png]]
	黑线是每一刻都重新算的控制信号，橙线是保持住的阶梯；把各级的中点连起来（蓝虚线），就是黑线往右移了 $\dfrac{T}{2}$。
3. 信号晚到，回路里就多了**相位滞后**（phase lag）：图中蓝虚线比黑线整条晚 $\dfrac{T}{2}$，波峰、过零点都往后挪；正弦这样整条往后挪，就叫相位滞后。
	误差已经变小，控制信号还停在原来的大值上照旧推，就推过头。
	晚得越多，稳定裕度（stability margin，离失稳还有多远）越小，超调（冲过目标值的部分）和振荡越大；$T$ 太大时越摆越大，失稳（**要记住**）。
4. 所以闭环的性能和稳定性都随 $T$ 变，不只由被控对象和增益决定。
	输出离最后停住的值还差的那一段叫**偏差**；采样以后偏差每拍乘一个倍数，这个倍数就是数字回路的**极点**（closed-loop pole），它随 $T$ 变（**要记住**）。
	例：对象 $\dfrac{4}{s+2}$ 加零阶保持器和单位反馈（输出原样送回去和设定值相减），偏差从 1 开始：$T=0.1$ s 时倍数是 0.46，偏差 1、0.46、0.21……同号变小；$T=0.6$ s 时倍数是 $-1.10$，偏差 1、$-1.10$、1.21……每拍变号、越摆越大。

> [!example]- 一个关节的仿真，和一阶对象的推导（理解用，考场不写）
> 关节的传递函数（输出的变换除以输入的变换，见[[#拉普拉斯变换与传递函数|拉普拉斯变换与传递函数]]）取 $\dfrac{1}{s(s+3)}$，控制信号取误差的 9 倍，要它转到 1 rad，只改采样周期 $T$：
> ![[D-I 采样对闭环的影响.png]]
> 左图是 $T=0.4$ s 时的控制信号：灰线 $9e(t)$ 是每一刻都重新算的值，橙线是保持住的阶梯，粉色是两者的差（误差已经变小，阶梯还停在大值上）。
> 右图是输出：连续控制最高冲到 1.16（超调 16 %），$T=0.4$ s 冲到 1.51（超调 51 %），$T=1.4$ s 越摆越大。
> 一阶对象 $\dfrac{K}{s+a}$（$a>0$、$K>0$）加单位反馈（输出原样送回去和设定值相减）：连续时偏差按 $e^{-(a+K)t}$ 衰减，增益多大都稳定。
> 采样保持以后，一拍内 $u$ 不变，$y$ 离终值 $\dfrac{K}{a}u$ 的距离每拍乘 $e^{-aT}$，即 $y_{k+1}=e^{-aT}y_k+\dfrac{K}{a}\bigl(1-e^{-aT}\bigr)u_k$（$y_k$、$u_k$ 是第 $k$ 拍的值）。
> 单位反馈时 $u_k=r-y_k$，代进去，$y_k$ 前面的系数 $p=e^{-aT}-\dfrac{K}{a}\bigl(1-e^{-aT}\bigr)$ 就是偏差每拍乘的倍数。
> $K$ 越大 $p$ 越往负的方向走，$p<-1$ 时每拍变号、越摆越大，所以采样以后增益有上限；这个每拍乘的倍数就是数字回路的**极点**，它随 $T$ 变。

**要记住**：只在采样时刻有反馈；保持带来平均 $\dfrac{T}{2}$ 的延迟；相位滞后，稳定裕度变小；闭环极点随 $T$ 变。

> [!success] 考场答案
> - **Feedback acts only at the sampling instants** $t=kT$: between two samples the controller has **no new information**, so errors and disturbances are **not corrected until the next sample**.
> - The zero-order hold keeps the control signal **constant for a whole period**, so it is a **staircase that lags the continuous signal by about $T/2$ on average**.
> - This **delay adds phase lag** and **reduces the stability margin**: overshoot and oscillation increase, and the loop can become **unstable if $T$ is too long**.
> - The **closed-loop poles therefore depend on the sampling period $T$**, not only on the plant and the gain.

### 2023 卷 Q4(d)：采样率取高取低的后果（4 分）

> Evaluate the implications of selecting a higher or lower sampling rate on the system's performance, accuracy, and stability. [4]

题目点名三样：**响应**（performance）、**准确度**（accuracy）、**稳定性**（stability），采样率高、低各有什么后果，再给出取舍（evaluate）。
- **响应**：采样率高，$T$ 短，保持带来的延迟 $\dfrac{T}{2}$ 很小，回路几乎和连续控制一样；采样率低，延迟大，超调和振荡变大，扰动也要等很久才纠正（**要记住**）。
- **准确度**：采样率高，快的变化也跟得上；采样率低，两次采样之间的事看不到，低于信号最高频率的两倍时还会**混叠**（aliasing）：快的信号被看成慢的信号（**要记住**）。
	采样率太高也有代价：ADC 的读数要取整，每次取整的误差大小不变；采得越密，相邻两次读数的差越小，取整误差在这个差里占的比例越大；用这个差算变化率时，误差被放大。
	例：ADC 每档 0.01 V，每个读数取整最多差半档 0.005 V，两个读数相减最多差 0.01 V；信号每秒变 1 V 时，$T=0.1$ s 相邻读数差 0.1 V，误差最多占 10 %；$T=0.001$ s 相邻读数只差 0.001 V，误差可达它的 10 倍。
- **稳定性**：数字回路的极点就是偏差每拍乘的倍数，大小（复数时是模，即离原点的距离）小于 1，偏差才越乘越小、稳定（**要记住**）。
	大小小于 1 的点都落在以原点为圆心、半径为 1 的圆里，这个圆叫**单位圆**（unit circle），它所在的平面叫 $z$ 平面；采样率低，滞后大，极点会被推到圆外。
	下图每一格左边是极点的位置，右边是偏差每拍乘它以后的那串数：上排在圆里面，越乘越小；中排在圆上，大小不变；下排在圆外，越乘越大；左列正实数不振荡，中列负实数每拍变号，右列一对复数每拍转一个角度，也振荡：
	![[D-II 极点位置与序列.png]]
- **取舍**：采样率越高，一个周期里留给转换、运算、送出的时间越短，转换器和处理器就要更快、更贵，取整误差的影响也更大；所以够用就好：高于信号最高频率的两倍，再满足响应和稳定性的要求（**要记住**）。

同一个回路只改 $T$：被控对象 $\dfrac{4}{s+2}$ 加零阶保持器，输出原样送回去和设定值相减（这叫**单位反馈**，unity feedback）。
$T=0.1$ s 几乎和连续控制一样，$T=0.4$ s 来回振荡，$T=0.6$ s 越摆越大：
![[答案 D 采样周期不同的响应.png]]
圆点是每次采样读到的输出，灰虚线是连续控制的输出。
这个回路的闭环极点随 $T$ 从 1 沿实轴往左走（叉上方的数是 $T$，单位 s）：$T=0.1$ s 在 0.46，$T=0.4$ s 在 $-0.65$，$T=0.549$ s 到 $-1$（橙点），再大就出了单位圆：
![[答案 D Tutorial D Q1b 极点随采样周期移动.png|600]]

> [!example]- 极点怎样随 T 走出单位圆，混叠怎样发生（理解用，考场不写）
> 一阶对象 $\dfrac{K}{s+a}$ 加单位反馈，采样以后偏差每拍乘 $p=e^{-aT}-\dfrac{K}{a}(1-e^{-aT})$（推导见 [[#2023 卷 Q4(a)：采样为什么影响闭环性能（4 分）|2023 卷 Q4(a)]] 的折叠框）；上图 $K=4$、$a=2$，$p=3e^{-2T}-2$。
> $T=0.1$ s 时 $p=0.46$，偏差同号变小；$T=0.4$ s 时 $p=-0.65$，每拍变号、慢慢变小，来回振荡；$T=0.6$ s 时 $p=-1.10$，在圆外，越振越大。
> ![[D-I 混叠.png]]
> 上半幅每秒采 20 次，蓝点紧跟着 4 Hz 的正弦；下半幅每秒只采 5 次：两次采样隔 0.2 s，正弦走了 0.8 圈，和倒退 0.2 圈采到的点一样，蓝点全落在一条 1 Hz 的慢正弦（红虚线）上；所以采样率要高于信号最高频率的两倍。

**要记住**：采样率高：延迟 $\dfrac{T}{2}$ 小、跟得上快的变化、极点留在单位圆里，代价是硬件更快更贵、取整误差占比更大；采样率低：延迟大、会混叠、极点可能被推出圆外；采样率要高于信号最高频率的两倍。

> [!success] 考场答案
> - **Performance**: a **higher rate** (smaller $T$) makes the loop behave **almost like the continuous one**, because the hold delay $T/2$ is short; a **lower rate** gives a longer delay, so the response has **more overshoot and oscillation** and reacts late to disturbances.
> - **Accuracy**: a **higher rate follows fast changes** of the signal; a **lower rate loses what happens between samples**, and below **twice the highest signal frequency, aliasing** makes a fast signal look like a slow one; a very high rate makes the **rounding (quantization) error** relatively larger.
> - **Stability**: a **higher rate** adds little phase lag, so the closed-loop poles stay **inside the unit circle**; a **lower rate** can push them **outside, so the loop becomes unstable**.
> - **Overall**: a higher rate improves the response and stability **but costs more** (shorter time for computation, faster converters and processors, relatively larger rounding errors), so the rate should be **high enough to meet the specification, not as high as possible**.

### 2025 卷 Q4(d)：实现数字控制器的两个实际约束（2 分）

> State two practical constraints you must consider when implementing this digital controller in real hardware. [2]

题目要**两个实际约束**（state，写出来就行）。
this digital controller 是本大题 (a)–(c) 的回路：对象 $\dfrac{5}{s+2}$ 加零阶保持器，$T=0.1$ s（[[#2025 卷 Q4(a)：对象 5/(s+2)，T = 0.1 s（12 分）|2025 卷 Q4(a)]]）。
一个采样周期里，计算机要做完三件事：转换（ADC）、运算（compute）、送出（DAC）：
![[D-I 一个采样周期.png]]
四条约束任选两条：
- **运算时间**（computation time）：三件事要在一个 $T$ 里做完；从读数到送出的延迟（图中红色的 delay）让控制信号晚到，离不稳定更近（**要记住**）。
- **字长有限**（finite word length，quantization）：ADC、DAC 和处理器的数都只有有限位，读数、控制信号、增益都要取整，带来误差（**要记住**）。
	例：3 位的 ADC 只有 000～111 八档，每档是量程 $M$ 的八分之一；下图圆圈是真实值，方块是取整后的读数，红色短线就是取整误差：
	![[D-I 量化.png]]
- **输出有上限**（actuator saturation）：算出来的控制信号再大，DAC 和电机也只能给到最大值（**要记住**）。
- **抗混叠滤波**（anti-aliasing filter）：采样之前要先滤掉太快的信号，防止混叠（**要记住**）。

**要记住**：运算时间（三件事在一个 $T$ 里做完，延迟让控制信号晚到）、字长有限（取整误差）、输出有上限（饱和）、抗混叠滤波（采样前滤掉太快的信号）。

> [!success] 考场答案
> - **Computation time**: the ADC conversion, the control calculation and the DAC output must all be **finished within one sampling period** ($T=0.1$ s); any delay reduces the stability margin.
> - **Finite word length (quantization)**: the ADC, the DAC and the processor have a **limited number of bits**, so the measured signal, the control signal and the controller gain are **rounded**, which causes small errors.

> 讲义里的详细版：[[D-I 采样与 z 变换#1.2 换来的好处|换来的好处]]、[[D-I 采样与 z 变换#2.1 采样与保持|采样与保持]]、[[D-I 采样与 z 变换#2.5 采样为什么影响闭环|采样为什么影响闭环]]、[[D-I 采样与 z 变换#2.6 数字控制器的实际约束|数字控制器的实际约束]]、[[D-III 采样周期、增益与稳态误差#1.1 采样快慢各有什么代价|采样快慢各有什么代价]]。

## D2 零阶保持器加被控对象：求 G(z)

2022、2023、2025 三份卷考过，共 26 分，是这一篇分值最高的一类：已知被控对象的传递函数和采样周期 $T$，求计算机看到的传递函数 $G(z)$。

### 要用的知识

#### 拉普拉斯变换与传递函数

要用的只有三条：
- **传递函数**（transfer function）是零初始条件下，输出的拉普拉斯变换除以输入的拉普拉斯变换；小写字母是时间函数，大写字母是它的变换。
	拉普拉斯变换把时间函数 $f(t)$ 换成复变量 $s$ 的函数 $F(s)$，下文简称「变换」；例如 $e^{-2t}$ 换成 $\dfrac{1}{s+2}$。
- 两个方框一个接一个、前一个的输出直接是后一个的输入，叫**串联**（cascade），合起来的传递函数是两个相乘。
- **信号晚 $\tau$ 秒，变换就乘 $e^{-s\tau}$**。

> [!example]- 定义、例子和来历（理解用，考场不写）
> - **拉普拉斯变换**（Laplace transform）的定义是 $F(s)=\displaystyle\int_{0}^{\infty}f(t)\,e^{-st}\,\mathrm{d}t$；初始值为零时，时间函数求一次导，它的变换就乘一个 $s$。
> - 例：对象 $\dfrac{5}{s+2}$ 的输入是 $u$、输出是 $y$，$\dfrac{Y}{U}=\dfrac{5}{s+2}$；交叉相乘得 $(s+2)Y=5U$，换回时间就是微分方程 $\dot y+2y=5u$。分母是 $s$ 的一次式，叫**一阶**（first-order）；三道题的对象都写成 $\dfrac{K}{s+a}$。
> - 串联相乘：前一个是 $H_1$、后一个是 $H_2$ 时，$Y_1=H_1U$，$Y_2=H_2Y_1=H_2H_1U$。
> - 晚 $\tau$ 秒的信号是 $f(t-\tau)$，$t<\tau$ 时为零；代进定义，再令 $t'=t-\tau$，$e^{-s\tau}$ 和 $t'$ 无关，提到积分外面：
> $$
> \int_{\tau}^{\infty}f(t-\tau)\,e^{-st}\,\mathrm{d}t=\int_{0}^{\infty}f(t')\,e^{-s(t'+\tau)}\,\mathrm{d}t'=e^{-s\tau}F(s)
> $$

#### z 变换

计算机手里的信号是一串数：每隔 $T$ 采一个值，记作 $f(0),f(T),f(2T),\dots$。
把 $kT$ 时刻的值 $f(kT)$ 乘上 $z^{-k}$（$k=0,1,2,\dots$），再全部加起来，就是这串数的 **z 变换**（z-transform）：
$$
F(z)=f(0)+f(T)\,z^{-1}+f(2T)\,z^{-2}+\cdots
$$
![[D-I 标签与系数.png]]
蓝箭头是一个个采样值，下面一行是它们的 z 变换。
在这个式子里，$z^{-k}$ 像一个标签，意思是"第 $k$ 个采样时刻"，前面的系数就是这一刻的值。
$z$ 本身是一个复数变量。
	例：单位阶跃每拍的值都是 1，z 变换是 $1+z^{-1}+z^{-2}+\cdots$；这是公比为 $z^{-1}$ 的等比级数，$\lvert z\rvert>1$ 时求和得 $\dfrac{1}{1-z^{-1}}=\dfrac{z}{z-1}$，就是[[#卷末的变换表|卷末变换表]] $u(t)$ 那一行的 $F(z)$。

z 变换的两条性质：
- **乘 $z^{-1}$ 就是晚一拍**：整串晚一拍，原来 $kT$ 时刻的值挪到 $(k+1)T$，标签从 $z^{-k}$ 变成 $z^{-(k+1)}$，每一项都多乘了一个 $z^{-1}$。
	例：0、3、2、5 这串数的 z 变换是 $3z^{-1}+2z^{-2}+5z^{-3}$；整串晚一拍，成了 0、0、3、2、5，z 变换是 $3z^{-2}+2z^{-3}+5z^{-4}$，正好是原来的乘 $z^{-1}$。
	下图 iii 就是 0、3、2、5；ii 是 i 的阶跃整串晚两拍，前两拍补 0，每项多乘 $z^{-2}$：
	![[D-I 三个序列.png]]
- 两串数逐个相加，z 变换也相加；一串数都乘同一个常数，z 变换也乘这个常数。

#### 卷末的变换表

每份卷的最后一页都附着这张表（Table 1）：
![[真题 卷末变换表 Table 1.png|560]]
同一行的三栏说的是同一个信号：
- $f(t)$：时间函数，只看 $t\ge0$（表头的 causal 指 $t<0$ 时为零）。
- $F(s)$：它的拉普拉斯变换。
- $F(z)$：每隔 $T$ 采一个值（$t=kT$），这串数的 z 变换。

求 $G(z)$ 主要用到其中四行：

| $f(t)$ | $F(s)$ | $F(z)$ | $f(t)$ 是什么 |
| --- | --- | --- | --- |
| $\delta(t)$ | $1$ | $1$ | **冲激**（impulse）：$t=0$ 一个极窄、极高、面积为 1 的脉冲 |
| $\delta(t-kT)$ | $e^{-kTs}$ | $z^{-k}$ | 晚 $kT$ 秒的冲激 |
| $u(t)$ | $\dfrac{1}{s}$ | $\dfrac{z}{z-1}$ | **单位阶跃**（unit step），表里记作 $u(t)$：$t=0$ 从 0 跳到 1，以后一直是 1 |
| $e^{-at}$ | $\dfrac{1}{s+a}$ | $\dfrac{z}{z-e^{-aT}}$ | 每过 $T$ 秒乘一次 $e^{-aT}$ |

**$e^{-Ts}$ 可以直接换成 $z^{-1}$**：两者都表示晚一拍，也就是 $e^{-Ts}=z^{-1}$。
两边取倒数，就是 $z=e^{sT}$。

> [!example]- 冲激的 F(z) 为什么是 1（理解用，考场不写）
> 冲激极窄、极高，按"每隔 $T$ 采一个值"采不出一个确定的数。
> 所以约定它在 z 变换里代表"$t=0$ 这一拍有一个 1"，它的 $F(z)$ 是 1。

#### G(z) 是什么

只看从计算机送出数、到读回输出的这一段：
![[D-II 保持器加被控对象.png]]
- 两个开关是**采样开关**（sampler），每隔 $T$ 合上一下，只放过这一刻的值。
- 左边的开关每隔 $T$ 从 $r(t)$ 取一个值，得到 $r(kT)$：这一段的输入，就是计算机每拍送出的数（[[#计算机在回路里做什么|计算机在回路里做什么]] 那张回路图里的 $u(kT)$）。
- 橙色方框 hold 是零阶保持器，绿色方框 plant 是被控对象，传递函数是 $G_1(s)$。
- 右边的开关每隔 $T$ 读一次对象的输出 $y(t)$，得到 $y(kT)$。

读回来的数的 z 变换，除以送出去的数的 z 变换，叫**采样数据传递函数**（sampled-data transfer function），也叫数字传递函数、discrete-time transfer function：
$$
G(z)=\frac{Y(z)}{R(z)}
$$
上图紫色虚线框里的保持器、对象和右边的采样开关，合起来就用这一个 $G(z)$ 表示。

> [!example]- 为什么这个比值和送什么数无关
> 保持器和对象都是线性、时不变的：线性是输入相加，输出也相加（叠加原理）；时不变是输入晚多久，输出也晚多久，形状不变。
> 	对象的微分方程系数是常数，所以它线性、时不变；保持器只是把每个数保持一个周期，也是。
> 所以这个比值和送什么数无关：送出的任何一串数，都是一个个"晚 $k$ 拍、乘了 $r(kT)$ 的单个 1"加起来。
> 	单个 1 引起的读数的 z 变换记作 $H(z)$；晚 $k$ 拍、乘 $r(kT)$ 以后是 $r(kT)\,z^{-k}H(z)$，全部加起来是 $R(z)H(z)$，所以比值总是 $H(z)$。

#### 零阶保持器的传递函数

保持器的传递函数是 $\dfrac{1-e^{-Ts}}{s}$，题目都会给。

> [!example]- 保持器的传递函数怎样来
> ![[D-II 零阶保持器的冲激响应.png]]
> 1. 只在 $t=0$ 送一个 1，以后都送 0。
> 	开关只在这一瞬间放过去一个数。
> 	算的时候把这个数当作一支面积等于它的冲激，这是计算机和连续电路之间的约定写法；这里就是面积为 1 的 $\delta(t)$，变换是 1（表里 $\delta(t)$ 那一行）。
> 	它就是图中第一行左边的蓝箭头。
> 2. 保持器把这个 1 保持一拍，输出是高 1、宽 $T$ 的一块（第一行右边）。
> 3. 这一块等于从 0 开始的单位阶跃（第二行蓝线），减去晚 $T$ 秒的同一个阶跃（红线）。
> 	阶跃的变换是 $\dfrac{1}{s}$（表里 $u(t)$ 那一行），晚 $T$ 秒的再乘 $e^{-Ts}$，相减得 $\dfrac{1}{s}-\dfrac{e^{-Ts}}{s}=\dfrac{1-e^{-Ts}}{s}$。
> 4. 传递函数是输出的变换除以输入的变换；输入的变换是 1，所以保持器的传递函数就是 $\dfrac{1-e^{-Ts}}{s}$。

#### 求 G(z) 的公式

记号 $\mathcal{Z}\{F(s)\}$ 的意思是：先找出变换是 $F(s)$ 的时间函数，每隔 $T$ 采一个值，再求这串数的 z 变换。
	例：$\mathcal{Z}\left\{\dfrac{1}{s+2}\right\}$：变换是 $\dfrac{1}{s+2}$ 的时间函数是 $e^{-2t}$，每隔 $T$ 采得 $1,\ e^{-2T},\ e^{-4T},\dots$，这串数的 z 变换查表是 $\dfrac{z}{z-e^{-2T}}$。
变换表的一行，从 $F(s)$ 栏读到 $F(z)$ 栏，做的就是这件事。
$G(z)$ 的公式是（**要记住**）：
$$
\begin{aligned}
G(z)&=\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}-z^{-1}\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}=(1-z^{-1})\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}\\[6pt]
&=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}
\end{aligned}
$$
最后一步用的是 $1-z^{-1}=1-\dfrac{1}{z}=\dfrac{z-1}{z}$。

> [!example]- 公式怎样来：阶跃响应减去晚一拍的阶跃响应
> 还是只在 $t=0$ 送一个 1，以后都送 0：
> - 比值 $G(z)=\dfrac{Y(z)}{R(z)}$ 和送什么数无关，就用最简单的输入来求。
> 	送出去的这串数，z 变换是 1，所以读回来的那串数的 z 变换就是 $G(z)$。
> - 保持器送给对象的，是"阶跃减去晚 $T$ 秒的阶跃"。
> 	对象是线性的（微分方程 $\dot y+ay=Ku$ 每一项都是常数乘 $y$、$u$ 或导数），输入相减，输出也相减（叠加原理）。
> 	对象的系数不随时间变（时不变）。
> 	所以晚 $T$ 秒的阶跃激起的，就是晚 $T$ 秒的同一条**阶跃响应**（送进阶跃时的输出）。
> 	所以对象的输出，是阶跃响应减去晚 $T$ 秒的同一条阶跃响应。
> - 阶跃响应的变换，是阶跃的 $\dfrac{1}{s}$ 乘对象 $G_1(s)$，即 $\dfrac{G_1(s)}{s}$。
> 	这条曲线每隔 $T$ 采一个值，这串数的 z 变换记作 $\mathcal{Z}\left\{\dfrac{G_1(s)}{s}\right\}$。
> - 晚 $T$ 秒的那一条，采样值整串晚一拍，z 变换再乘 $z^{-1}$。
>
> 两串采样值相减，就是读回来的数；它的 z 变换就是 $G(z)$：
> $$
> G(z)=\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}-z^{-1}\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}=(1-z^{-1})\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}
> $$
>
> 以 $\dfrac{6}{s+3}$、$T=0.2$ s 为例，看这三条曲线：
> ![[D-II 一拍方波激起的响应.png]]
> - 左图：保持器送给对象的一块，高 1、宽 $T$。
> - 中图：蓝线是对象的阶跃响应，红线是晚 $T$ 秒的同一条；红点就是蓝点整串右移一格，所以 z 变换乘 $z^{-1}$。
> - 右图：绿线是中图的蓝线减红线，就是对象的输出；黑点是计算机读回来的数 0、0.902、0.495、0.272……，这串数的 z 变换就是 $G(z)$。
> 	$\dfrac{6}{s+3}$ 的阶跃响应是 $2(1-e^{-3t})$：$t=0.2$ s 读到 $2(1-e^{-0.6})=0.902$；$t=0.4$ s 读到 $2(1-e^{-1.2})-2(1-e^{-0.6})=2(e^{-0.6}-e^{-1.2})=0.495$；以后每拍乘 $e^{-0.6}=0.549$，得 0.272。

做题时直接从"保持器乘对象"出发：
![[答案 D 保持器加被控对象的拆法.png]]
- $R$ 是送进来的那串数的变换，$C$ 是对象输出 $y(t)$ 的变换。
- 保持器拆成两份：$\dfrac{1}{s}$ 归给对象，凑成 $\dfrac{G_1(s)}{s}$，拆部分分式、查表得 $\mathcal{Z}\left\{\dfrac{G_1(s)}{s}\right\}$；$1-e^{-Ts}$ 换成 $1-z^{-1}=\dfrac{z-1}{z}$。
- 两份相乘就是 $G(z)$。

花括号里的式子要先拆成部分分式、再逐项查表；能直接换成 $z$ 的，只有乘在外面、表示晚一拍的 $e^{-Ts}$（换成 $z^{-1}$）。

#### 部分分式与遮盖法

$\dfrac{G_1(s)}{s}$ 一般不在表里，要先拆成表里有的几项相加，这叫**部分分式**（partial fractions）。
以 $\dfrac{K}{s(s+a)}$ 为例，设
$$
\frac{K}{s(s+a)}=\frac{A}{s}+\frac{B}{s+a}
$$
用**遮盖法**（cover-up method）求系数：求哪个系数，就在左边遮住它的分母，剩下的部分代入让这个分母等于零的 $s$（**要记住**）。
- 求 $A$：遮住 $s$，剩 $\dfrac{K}{s+a}$，代入 $s=0$，$A=\dfrac{K}{a}$。
- 求 $B$：遮住 $s+a$，剩 $\dfrac{K}{s}$，代入 $s=-a$，$B=-\dfrac{K}{a}$。

> [!example]- 遮盖法为什么对（理解用，考场不写）
> 求 $A$：两边乘 $s$，得 $\dfrac{K}{s+a}=A+\dfrac{B\,s}{s+a}$；代入 $s=0$，$B$ 那一项是零，剩下 $A$。
> 求 $B$：两边乘 $s+a$，得 $\dfrac{K}{s}=\dfrac{A\,(s+a)}{s}+B$；代入 $s=-a$，$A$ 那一项是零，剩下 $B$。

拆开以后，各项分别查表再相加。

所以求 $G(z)$ 分六步（第 6 步只在题目给了 $T$ 的数值时做）：
1. **相乘**：保持器乘对象。
2. **提出**：$e^{-Ts}$ 是晚一拍，换成 $z^{-1}$；$1-e^{-Ts}$ 成了 $1-z^{-1}=\dfrac{z-1}{z}$，提到花括号外面。
3. **拆开**：花括号里拆成部分分式，用遮盖法求系数。
4. **查表**：逐项换成 $z$ 的式子。
5. **合并**：乘回 $\dfrac{z-1}{z}$，约分、通分。
6. **代入**：把 $T$ 的数值代进去。

### 2025 卷 Q4(a)：对象 5/(s+2)，T = 0.1 s（12 分）

> A continuous-time system is described by the transfer function:
> $$
> G_P(s)=\frac{5}{s+2}
> $$
> Using a Zero-Order Hold (ZOH) with a sampling period $T=0.1$ s, derive the discrete-time transfer function $G(z)$.
> Note that the transfer function of a ZOH is $(1-e^{-Ts})/s$. [12]

题目要保持器加对象的**数字传递函数** $G(z)$（derive，$T=0.1$ s）。

卷面上的 Figure Q4a：
![[真题 2025 卷 Figure Q4a.png]]
$R(s)$ 是输入，带叉的圆圈是求和点，开关旁的 $T$ 是采样周期，z.o.h 是零阶保持器，$G_P(s)$ 是对象，$C(s)$ 是输出。
求和点没有画反馈线，这一问求的是从开关到输出这一段的 $G(z)$。

**第 1 步，相乘。** 保持器和对象之间没有采样开关，是串联，传递函数相乘：
$$
\frac{1-e^{-Ts}}{s}\cdot\frac{5}{s+2}=(1-e^{-Ts})\cdot\frac{5}{s\,(s+2)}
$$
保持器分母里的 $s$ 归到对象那边，花括号里是 $\dfrac{5}{s(s+2)}$。

**第 2 步，提出。** $e^{-Ts}$ 是晚一拍，换成 $z^{-1}$；于是 $1-e^{-Ts}$ 成了 $1-z^{-1}=\dfrac{z-1}{z}$，提到花括号外面，剩下的放进花括号（**要记住**）：
$$
G(z)=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{5}{s\,(s+2)}\right\}
$$

**第 3 步，拆开。** 设 $\dfrac{5}{s(s+2)}=\dfrac{A}{s}+\dfrac{B}{s+2}$，用遮盖法：
- 求 $A$：遮住左边分母里的 $s$，剩下 $\dfrac{5}{s+2}$，代入 $s=0$，$A=\dfrac{5}{0+2}=2.5$。
- 求 $B$：遮住 $s+2$，剩下 $\dfrac{5}{s}$，代入 $s=-2$，$B=\dfrac{5}{-2}=-2.5$。

所以 $\dfrac{5}{s(s+2)}=\dfrac{2.5}{s}-\dfrac{2.5}{s+2}$。

**第 4 步，查表。** $u(t)$ 那一行 $\dfrac{1}{s}\to\dfrac{z}{z-1}$；$e^{-at}$ 那一行取 $a=2$，$\dfrac{1}{s+2}\to\dfrac{z}{z-e^{-2T}}$；两项都有 2.5，提到外面：
$$
\mathcal{Z}\left\{\frac{5}{s\,(s+2)}\right\}=2.5\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)
$$

**第 5 步，合并。** 乘 $\dfrac{z-1}{z}$：第一项 $\dfrac{z-1}{z}\cdot\dfrac{z}{z-1}=1$，第二项约掉 $z$，剩 $\dfrac{z-1}{z-e^{-2T}}$。
再把 1 写成 $\dfrac{z-e^{-2T}}{z-e^{-2T}}$，通分：
$$
G(z)=2.5\left(1-\frac{z-1}{z-e^{-2T}}\right)=2.5\cdot\frac{(z-e^{-2T})-(z-1)}{z-e^{-2T}}=\frac{2.5\,(1-e^{-2T})}{z-e^{-2T}}
$$
分子去括号：$(z-e^{-2T})-(z-1)=z-e^{-2T}-z+1=1-e^{-2T}$。

**第 6 步，代入 $T=0.1$ s。** $e^{-2T}=e^{-0.2}=0.818731$，$1-0.818731=0.181269$，$2.5\times0.181269=0.453173$。
都取四位小数：$G(z)=\dfrac{0.4532}{z-0.8187}$。

**要记住**：$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{G_1(s)}{s}\right\}$；遮盖法 $\dfrac{K}{s(s+a)}=\dfrac{K/a}{s}-\dfrac{K/a}{s+a}$。

> [!success] 考场答案
> **Step 1: cascade.** There is no sampler between the ZOH and the plant, so their transfer functions are multiplied in the $s$-domain:
> $$
> \frac{1-e^{-Ts}}{s}\cdot\frac{5}{s+2}=(1-e^{-Ts})\cdot\frac{5}{s(s+2)}
> $$
>
> **Step 2: take out the factor $1-e^{-Ts}$.** The delay $e^{-Ts}$ is one sampling period, i.e. $z^{-1}$ (since $z=e^{sT}$):
> $$
> G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{5}{s(s+2)}\right\}
> $$
>
> **Step 3: partial fractions** (cover-up method).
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
> **Step 6: substitute $T=0.1$ s.** $e^{-0.2}=0.818731$, so $1-e^{-0.2}=0.181269$ and $2.5\times0.181269=0.453173\approx0.4532$:
> $$
> \boxed{G(z)=\frac{0.4532}{z-0.8187}}
> $$

### 2022 卷 Q4(a)(i)：对象 1/(s+1)（6 分）

> Consider the digital system shown in Figure Q4a.
> $$
> Z.O.H.=\frac{(1-e^{-Ts})}{s}
> $$
> (i) For the cascade system of Z.O.H and $(s+1)^{-1}$, find the sampled-data transfer function, $G(z)$.
> Make sure that you show intermediate steps. [6]

题目要保持器加 $\dfrac{1}{s+1}$ 的**采样数据传递函数** $G(z)$：没有给 $T$ 的数值，答案里留着 $T$；要写中间步骤（show intermediate steps）。

卷面上的 Figure Q4a：
![[真题 2022 卷 Figure Q4a.png]]
(i) 只问保持器和 $(s+1)^{-1}$ 串成的这一段（cascade system），反馈不参与。

1. **相乘：** 保持器和对象之间没有采样开关，是串联，传递函数相乘：$\dfrac{1-e^{-Ts}}{s}\cdot\dfrac{1}{s+1}=(1-e^{-Ts})\cdot\dfrac{1}{s(s+1)}$。
2. **提出：** $e^{-Ts}$ 换成 $z^{-1}$，$1-z^{-1}=\dfrac{z-1}{z}$（**要记住**），剩下的放进花括号：$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{1}{s(s+1)}\right\}$。
3. **拆开**（遮盖法）：设 $\dfrac{1}{s(s+1)}=\dfrac{A}{s}+\dfrac{B}{s+1}$。遮住 $s$、代入 $s=0$，$A=\dfrac{1}{0+1}=1$；遮住 $s+1$、代入 $s=-1$，$B=\dfrac{1}{-1}=-1$。
	所以 $\dfrac{1}{s(s+1)}=\dfrac{1}{s}-\dfrac{1}{s+1}$。
4. **查表：** $u(t)$ 那一行 $\dfrac{1}{s}\to\dfrac{z}{z-1}$；$e^{-at}$ 那一行取 $a=1$，$\dfrac{1}{s+1}\to\dfrac{z}{z-e^{-T}}$；得 $\dfrac{z}{z-1}-\dfrac{z}{z-e^{-T}}$。
5. **合并：** 乘 $\dfrac{z-1}{z}$：第一项约成 1，第二项约掉 $z$，得 $1-\dfrac{z-1}{z-e^{-T}}$。
	把 1 写成 $\dfrac{z-e^{-T}}{z-e^{-T}}$ 通分，分子是 $(z-e^{-T})-(z-1)=z-e^{-T}-z+1=1-e^{-T}$。
	所以 $G(z)=\dfrac{1-e^{-T}}{z-e^{-T}}$。

**要记住**：$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{G_1(s)}{s}\right\}$；部分分式用遮盖法：求哪个系数，就遮住它的分母，代入让这个分母为零的 $s$。

> [!success] 考场答案
> **Step 1: cascade of the hold and the plant.**
> $$
> \frac{1-e^{-Ts}}{s}\cdot\frac{1}{s+1}=(1-e^{-Ts})\cdot\frac{1}{s(s+1)}
> $$
>
> **Step 2: $e^{-Ts}\to z^{-1}$.**
> $$
> G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{1}{s(s+1)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{1}{s(s+1)}\right\}
> $$
>
> **Step 3: partial fractions.**
> $$
> \frac{1}{s(s+1)}=\frac{A}{s}+\frac{B}{s+1},\qquad A=\left.\frac{1}{s+1}\right|_{s=0}=1,\qquad B=\left.\frac{1}{s}\right|_{s=-1}=-1
> $$
>
> **Step 4: $z$-transform from Table 1** with $a=1$.
> $$
> \mathcal{Z}\left\{\frac{1}{s}-\frac{1}{s+1}\right\}=\frac{z}{z-1}-\frac{z}{z-e^{-T}}
> $$
>
> **Step 5: multiply and simplify.**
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

题目要保持器加对象 $\dfrac{2}{s+a}$ 的**数字传递函数** $G(z)$，$a$、$T$ 都没有数值，全程带着字母做：
1. **相乘：** $\dfrac{1-e^{-Ts}}{s}\cdot\dfrac{2}{s+a}=(1-e^{-Ts})\cdot\dfrac{2}{s(s+a)}$。
2. **提出：** $e^{-Ts}$ 换成 $z^{-1}$，$1-z^{-1}=\dfrac{z-1}{z}$，剩下的放进花括号：$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{2}{s(s+a)}\right\}$。
3. **拆开：** 设 $\dfrac{2}{s(s+a)}=\dfrac{A}{s}+\dfrac{B}{s+a}$。
	遮住 $s$、代入 $s=0$，$A=\dfrac{2}{0+a}=\dfrac{2}{a}$；遮住 $s+a$、代入 $s=-a$，$B=\dfrac{2}{-a}=-\dfrac{2}{a}$。
	把 $\dfrac{2}{a}$ 提到外面：$\dfrac{2}{s(s+a)}=\dfrac{2}{a}\left(\dfrac{1}{s}-\dfrac{1}{s+a}\right)$。
4. **查表：** $u(t)$ 那一行 $\dfrac{1}{s}\to\dfrac{z}{z-1}$，$e^{-at}$ 那一行 $\dfrac{1}{s+a}\to\dfrac{z}{z-e^{-aT}}$，常数 $\dfrac{2}{a}$ 留在外面：$\mathcal{Z}\left\{\dfrac{2}{s(s+a)}\right\}=\dfrac{2}{a}\left(\dfrac{z}{z-1}-\dfrac{z}{z-e^{-aT}}\right)$。
5. **合并：** 乘 $\dfrac{z-1}{z}$：第一项约成 1，第二项约掉 $z$，得 $\dfrac{2}{a}\left(1-\dfrac{z-1}{z-e^{-aT}}\right)$。
	通分（公分母是 $z-e^{-aT}$，1 写成 $\dfrac{z-e^{-aT}}{z-e^{-aT}}$），分子是 $(z-e^{-aT})-(z-1)=z-e^{-aT}-z+1=1-e^{-aT}$。
	所以 $G(z)=\dfrac{2}{a}\cdot\dfrac{1-e^{-aT}}{z-e^{-aT}}$。

**要记住**：一阶对象 $\dfrac{K}{s+a}$（$a\neq0$）加零阶保持器，$G(z)=\dfrac{K}{a}\cdot\dfrac{1-e^{-aT}}{z-e^{-aT}}$。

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

题目要两样：(i) 保持器加 $G_1(s)$ 的 **$G(z)$**（带着 $T$）；(ii) 代 $T=0.4$ s 算出数值。

Tutorial D 的 Figure Q1：
![[Tutorial D Figure Q1.png]]
(i)(ii) 只求零阶保持器和 $G_1(s)$ 这一段，反馈不参与。

题目给的 $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$ 已经乘好了保持器：它正是保持器 $\dfrac{1-e^{-Ts}}{s}$ 乘 $\dfrac{4}{s+2}$。
所以对象是 $G_1(s)=\dfrac{4}{s+2}$，第 1 步（相乘）已经做完，从第 2 步（提出）做起。

#### (i) 保持器加 G₁(s) 的 G(z)

2. **提出：** $e^{-Ts}$ 换成 $z^{-1}$，$1-z^{-1}=\dfrac{z-1}{z}$（**要记住**），剩下的放进花括号：$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{4}{s(s+2)}\right\}$。
3. **拆开：** 设 $\dfrac{4}{s(s+2)}=\dfrac{A}{s}+\dfrac{B}{s+2}$。遮住 $s$、代入 $s=0$，$A=\dfrac{4}{0+2}=2$；遮住 $s+2$、代入 $s=-2$，$B=\dfrac{4}{-2}=-2$。
	所以 $\dfrac{4}{s(s+2)}=\dfrac{2}{s}-\dfrac{2}{s+2}$。
4. **查表：** $u(t)$ 那一行 $\dfrac{1}{s}\to\dfrac{z}{z-1}$，加上 $e^{-at}$ 那一行 $\dfrac{1}{s+a}\to\dfrac{z}{z-e^{-aT}}$ 取 $a=2$，公因子 2 提到外面，得 $2\left(\dfrac{z}{z-1}-\dfrac{z}{z-e^{-2T}}\right)$。
5. **合并：** 乘 $\dfrac{z-1}{z}$：第一项约成 1，第二项约掉 $z$，得 $2\left(1-\dfrac{z-1}{z-e^{-2T}}\right)$。
	通分（公分母是 $z-e^{-2T}$，1 写成 $\dfrac{z-e^{-2T}}{z-e^{-2T}}$），分子是 $(z-e^{-2T})-(z-1)=z-e^{-2T}-z+1=1-e^{-2T}$。
	所以 $G(z)=\dfrac{2\,(1-e^{-2T})}{z-e^{-2T}}$。

#### (ii) 代入 T = 0.4 s

代入 $T=0.4$ s：$2T=0.8$，$e^{-2T}=e^{-0.8}=0.449329$，$1-0.449329=0.550671$，分子是 $2\times0.550671=1.101342$。
取四位有效数字，$G(z)=\dfrac{1.101}{z-0.4493}$。

**要记住**：保持器 $\dfrac{1-e^{-Ts}}{s}$ 乘对象 $G_1(s)$ 时，$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{G_1(s)}{s}\right\}$。

> [!success] 考场答案
> (i) $G(s)$ already contains the hold: $G(s)=\frac{1-e^{-Ts}}{s}\cdot G_1(s)$ with $G_1(s)=\frac{4}{s+2}$. Hence
> $$
> G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}
> $$
> Partial fractions ($A=\frac{4}{0+2}=2$, $B=\frac{4}{-2}=-2$) and Table 1:
> $$
> \frac{4}{s(s+2)}=\frac{2}{s}-\frac{2}{s+2}\quad\Rightarrow\quad\mathcal{Z}\left\{\frac{4}{s(s+2)}\right\}=2\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)
> $$
> Multiply by $\frac{z-1}{z}$ and simplify:
> $$
> G(z)=2\left(1-\frac{z-1}{z-e^{-2T}}\right)=2\cdot\frac{(z-e^{-2T})-(z-1)}{z-e^{-2T}}=\frac{2\,(1-e^{-2T})}{z-e^{-2T}}
> $$
>
> (ii) For $T=0.4$ s, $e^{-2T}=e^{-0.8}=0.4493$ and $2\,(1-0.4493)=1.101$:
> $$
> \boxed{G(z)=\frac{1.101}{z-0.4493}}
> $$

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#2.1 公式与五个步骤|公式与五个步骤]]、[[D-II 数字传递函数与稳定性#2.2 例：一阶对象|例：一阶对象]]。

## D3 幂级数法求采样时间函数

2022 卷考过 1 问，6 分：已知 $G(z)$，求只在 $t=0$ 送进一个 1 时，每个采样时刻读回来的输出。

### 要用的知识

#### 幂级数展开：系数就是每一刻的值

只在 $t=0$ 送一个 1、以后都送 0 时，把 $G(z)$ 写成 $z^{-1}$、$z^{-2}$……的项相加，**$z^{-k}$ 前面的系数就是 $t=kT$ 时读回来的值**（**要记住**）。
例：保持器加对象 $\dfrac{1}{s+1}$，$T=0.5$ s。
左图：计算机只在 $t=0$ 送一个 1，保持器把它保持一拍；右图：对象的输出是绿线，每隔 0.5 s 读一次，读到 0、0.393、0.239、0.145……：
![[答案 D 2022 卷 Q4a 采样时间函数.png]]
这串数就是 $G(z)=\dfrac{0.393}{z-0.607}$ 写成 $0.393z^{-1}+0.239z^{-2}+0.145z^{-3}+\cdots$ 以后的系数。

> [!example]- 为什么系数就是读回来的值（理解用，考场不写）
> $G(z)$ 是保持器加对象这一段：读回来的数的 z 变换等于 $G(z)$ 乘送出去的数的 z 变换。
> 只在 $t=0$ 送一个 1、以后都送 0，送出去的这串数 z 变换是 1，所以读回来的那串数的 z 变换就等于 $G(z)$。
> 读回来的那串数的 z 变换是 $y(0)+y(T)\,z^{-1}+y(2T)\,z^{-2}+\cdots$，逐项对照，$z^{-k}$ 前面的系数就是 $y(kT)$。

把 $G(z)$ 化成按 $z^{-1}$ 的幂次一项一项排下去的和（这样的和叫幂级数，power series），就能一个一个读出来，这叫**幂级数法**（power series method）。

化的办法是**长除**（long division），做法像多项式除法。
一直除下去，商里会出现 $z^{-1}$、$z^{-2}$……的项。
被除的式子叫被除数，第一轮的被除数是 $G(z)$ 的分子；除式是 $G(z)$ 的分母，这类题的分母都以 $z$ 开头，如 $z-0.607$。
每一轮做三件事：
1. 被除数的第一项除以分母的第一项 $z$，得到商的一项。
2. 商的这一项乘整个分母。
3. 被除数减去这个乘积，剩下的就是下一轮的被除数。

商一项一项写下来，就是展开式。

> [!example]- 为什么长除出来的商就是展开式的前几项
> 每一轮做完，都有"已得的商 × 分母 + 余下的被除数 = 原来的分子"。
> 两边除以分母：$G(z)$ = 已得的商 + 余下的被除数 ÷ 分母。
> 余下的被除数是 $c\,z^{-k}$ 这样一项，除以以 $z$ 开头的分母，得到的从 $z^{-(k+1)}$ 起，只影响后面的项；所以已得的商就是 $G(z)$ 展开式的前几项。

#### 采样时间函数

读出来的数，最后要写成时间的函数，叫**采样时间函数**（sampled-time function）：
$$
g^{*}(t)=g(0)\,\delta(t)+g(T)\,\delta(t-T)+g(2T)\,\delta(t-2T)+\cdots
$$
- $g(kT)$ 是第 $k$ 个采样时刻读回来的值，也就是 $z^{-k}$ 前面的系数；$g$ 右上角的星号表示这是采样以后的信号。
- $\delta(t-kT)$ 是 $kT$ 时刻的一支冲激。
	下图每支蓝箭头画在 $kT$ 处，高度是这一刻的值，就是下面一行 $z^{-k}$ 前面的系数；每支箭头写成「这一刻的值乘 $\delta(t-kT)$」，全部加起来就是采样时间函数（图里的 $f$ 就是这里的 $g$）：
	![[D-I 标签与系数.png]]
- 写法：把展开式里的 $z^{-k}$ 逐项换成 $\delta(t-kT)$：卷末变换表 $\delta(t-kT)$ 那一行，$F(z)$ 栏正是 $z^{-k}$。

### 2022 卷 Q4(a)(ii)：T = 0.5 s 的长除（6 分）

> Consider the digital system shown in Figure Q4a.
> (ii) Find the sampled-time function of $G(z)$, when the sample time $T$ is 0.5 s, using the power series method. [6]

题目要 $T=0.5$ s 时 $G(z)$ 的**采样时间函数**，点名用**幂级数法**（power series method）：翻译过来，就是把 $G(z)$ 长除成 $z^{-1}$、$z^{-2}$…… 的和，再把每个 $z^{-k}$ 换成 $\delta(t-kT)$。

卷面上的 Figure Q4a，$G(z)$ 指保持器和 $\dfrac{1}{s+1}$ 这一段：
![[真题 2022 卷 Figure Q4a.png]]

**第 1 步，代入数值。** (i) 问求出 $G(z)=\dfrac{1-e^{-T}}{z-e^{-T}}$（[[#2022 卷 Q4(a)(i)：对象 1/(s+1)（6 分）|2022 卷 Q4(a)(i)]]）。
$T=0.5$ s：$e^{-0.5}=0.606531$，取 0.607；$1-0.606531=0.393469$，取 0.393。
所以 $G(z)=\dfrac{0.393}{z-0.607}$。

**第 2 步，长除。**
- 第一轮：$0.393\div z=0.393z^{-1}$。
	乘分母：$0.393z^{-1}(z-0.607)=0.393-0.239z^{-1}$（$0.393\times0.607=0.2386$）。
	相减：$0.393-(0.393-0.239z^{-1})=0.239z^{-1}$。
- 第二轮：$0.239z^{-1}\div z=0.239z^{-2}$。
	乘分母得 $0.239z^{-1}-0.145z^{-2}$（$0.239\times0.607=0.1451$），相减剩 $0.145z^{-2}$。
- 第三轮：商 $0.145z^{-3}$，乘分母得 $0.145z^{-2}-0.088z^{-3}$（$0.145\times0.607=0.0880$），相减剩 $0.088z^{-3}$。
- 第四轮：商 $0.088z^{-4}$，乘分母得 $0.088z^{-3}-0.053z^{-4}$（$0.088\times0.607=0.0534$），相减剩 $0.053z^{-4}$。
- 第五轮：商 $0.053z^{-5}$。

**第 3 步，写出幂级数、读数**（$z^{-k}$ 的系数就是 $t=kT$ 时的值，**要记住**）。
各轮的商连起来：$G(z)=0.393z^{-1}+0.239z^{-2}+0.145z^{-3}+0.088z^{-4}+0.053z^{-5}+\cdots$。
$T=0.5$ s，$z^{-k}$ 对应 $t=0.5k$ 秒；展开式里没有不带 $z$ 的项，所以 $g(0)=0$。
下一项的系数总是上一项乘 0.607；0.607 是让分母 $z-0.607$ 等于零的 $z$，叫 $G(z)$ 的**极点**（pole）。
$G(z)=\dfrac{b}{z-p}$ 时，$g(kT)=b\,p^{\,k-1}$（$k\ge1$）（**要记住**）。
这里 $g(kT)=0.393\times0.607^{\,k-1}$。
考场答案写到第 5 项加「$\cdots$」，再写出这个通项：后面每一项都由它给出。

**第 4 步，写成时间函数**：$z^{-k}$ 换成 $\delta(t-kT)$（变换表 $\delta(t-kT)$ 那一行）；这里 $T=0.5$ s，换成 $\delta(t-0.5k)$。
右图的蓝色竖线就是这一串：$t=0.5k$ 秒处一支冲激，大小是 $g(kT)$：
![[答案 D 2022 卷 Q4a 采样时间函数.png]]
写成式子：
$$
\begin{aligned}
g^{*}(t)={}&0.393\,\delta(t-0.5)+0.239\,\delta(t-1)+0.145\,\delta(t-1.5)\\
&+0.088\,\delta(t-2)+0.053\,\delta(t-2.5)+\cdots
\end{aligned}
$$

**要记住**：$G(z)$ 长除成 $z^{-1}$ 的幂级数，$z^{-k}$ 的系数就是 $g(kT)$；$G(z)=\dfrac{b}{z-p}$ 时 $g(kT)=b\,p^{\,k-1}$。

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
> **Step 3: power series.** Each new coefficient is the previous one times 0.607:
> $$
> G(z)=0.393z^{-1}+0.239z^{-2}+0.145z^{-3}+0.088z^{-4}+0.053z^{-5}+\cdots
> $$
>
> **Step 4: sampled-time function.** The coefficient of $z^{-k}$ is the value at $t=kT$, with $T=0.5$ s, so each $z^{-k}$ is replaced by $\delta(t-0.5k)$:
> $$
> \begin{aligned}
> g^{*}(t)={}&0.393\,\delta(t-0.5)+0.239\,\delta(t-1)+0.145\,\delta(t-1.5)\\
> &+0.088\,\delta(t-2)+0.053\,\delta(t-2.5)+\cdots
> \end{aligned}
> $$
> In general, $g(0)=0$ and $g(kT)=0.393\times0.607^{\,k-1}$ for $k\ge1$.

### Tutorial D Q1(b)(iii)：T = 0.4 s 的长除

> iii) Find the sampled-time function, via power series, for the sampled-data transfer function obtained in part (ii). [4]

题目要 (ii) 求出的 $G(z)$ 的**采样时间函数**，用幂级数法：把 $G(z)$ 长除成 $z^{-1}$、$z^{-2}$…… 的和，再把每个 $z^{-k}$ 换成 $\delta(t-kT)$。
(ii) 的结果是 $G(z)=\dfrac{1.101}{z-0.4493}$（[[#Tutorial D Q1(b)(i)(ii)：对象 4/(s+2)，再代 T = 0.4 s|Tutorial D Q1(b)(ii)]]），长除：
- 第一轮：商 $1.101z^{-1}$；乘分母得 $1.101-0.495z^{-1}$（$1.101\times0.4493=0.4947$）；相减剩 $0.495z^{-1}$。
- 第二轮：商 $0.495z^{-2}$；乘分母得 $0.495z^{-1}-0.222z^{-2}$（$0.495\times0.4493=0.2224$）；相减剩 $0.222z^{-2}$。
- 第三轮：商 $0.222z^{-3}$；乘分母得 $0.222z^{-2}-0.100z^{-3}$（$0.222\times0.4493=0.0997$）；相减剩 $0.100z^{-3}$。
- 第四轮：商 $0.100z^{-4}$；乘分母得 $0.100z^{-3}-0.045z^{-4}$（$0.100\times0.4493=0.0449$）；相减剩 $0.045z^{-4}$。
- 第五轮：商 $0.045z^{-5}$。

各轮的商连起来：$G(z)=1.101z^{-1}+0.495z^{-2}+0.222z^{-3}+0.100z^{-4}+0.045z^{-5}+\cdots$。
没有不带 $z$ 的项，所以 $g(0)=0$；每个系数都是上一个乘极点 0.4493，$g(kT)=1.101\times0.4493^{\,k-1}$（$k\ge1$）。
$z^{-k}$ 换成 $\delta(t-kT)$（变换表 $\delta(t-kT)$ 那一行），这里 $T=0.4$ s，换成 $\delta(t-0.4k)$：
$$
\begin{aligned}
g^{*}(t)={}&1.101\,\delta(t-0.4)+0.495\,\delta(t-0.8)+0.222\,\delta(t-1.2)\\
&+0.100\,\delta(t-1.6)+0.045\,\delta(t-2)+\cdots
\end{aligned}
$$

**要记住**：$z^{-k}$ 的系数就是 $g(kT)$；$G(z)=\dfrac{b}{z-p}$ 时 $g(kT)=b\,p^{\,k-1}$。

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
> Each new coefficient is the previous one times 0.4493:
> $$
> G(z)=1.101z^{-1}+0.495z^{-2}+0.222z^{-3}+0.100z^{-4}+0.045z^{-5}+\cdots
> $$
> With $T=0.4$ s, the coefficient of $z^{-k}$ is the value at $t=0.4k$, so each $z^{-k}$ is replaced by $\delta(t-0.4k)$:
> $$
> \begin{aligned}
> g^{*}(t)={}&1.101\,\delta(t-0.4)+0.495\,\delta(t-0.8)+0.222\,\delta(t-1.2)\\
> &+0.100\,\delta(t-1.6)+0.045\,\delta(t-2)+\cdots
> \end{aligned}
> $$
> In general, $g(0)=0$ and $g(kT)=1.101\times0.4493^{\,k-1}$ for $k\ge1$.

> 讲义里的详细版：[[D-I 采样与 z 变换#4.1 幂级数法：长除|幂级数法：长除]]。

## D4 闭环传递函数

2023、2025 两份卷考过 2 问，共 7 分，都接在求 $G(z)$ 的后面：把输出送回来，求整个回路的传递函数。

### 要用的知识

#### 单位负反馈的闭环传递函数

把输出送回来，和设定值（希望输出达到的值）相减，差叫**误差**（error），再用误差去控制被控对象。
输出原样送回来相减，送回来的路上没有方框，叫**单位负反馈**（unity negative feedback）。
2025 卷 Q4(c) 的回路：
![[答案 D 2025 卷 Q4c 闭环方框图.png]]
- $R(z)$、$E(z)$、$C(z)$ 分别是设定值、误差、输出那三串数的 z 变换，下面简写成 $R$、$E$、$C$。
- $\Sigma$ 是求和点：$R$ 进来是加，从右边绕回来的 $C$ 是减。
- $K_P$ 是**比例增益**（proportional gain）：误差先乘它，再送进 $G(z)$。

- 求和点：$E=R-C$。
- 前向的路（图上从误差 $E$ 到输出 $C$ 的那一段）：误差先乘 $K_P$，得到送进 $G(z)$ 的那串数 $K_PE$；读回来的数的 z 变换等于 $G(z)$ 乘送进去的数的 z 变换，所以 $C=G\cdot K_PE=K_PG\,E$。

第一句代进第二句：$C=K_PG\,(R-C)=K_PG\,R-K_PG\,C$。
含 $C$ 的移到左边：$C+K_PG\,C=K_PG\,R$，即 $C\,(1+K_PG)=K_PG\,R$。
两边除以 $R$ 和 $1+K_PG$，得到**闭环传递函数**（closed-loop transfer function），记作 $G_{cl}(z)$，cl 是 closed loop（**要记住**）：
$$
G_{cl}(z)=\frac{C(z)}{R(z)}=\frac{K_PG(z)}{1+K_PG(z)}
$$
没有比例增益时，$K_P=1$。
没接反馈的 $G(z)$ 叫**开环传递函数**（open-loop transfer function）。

设开环 $G(z)=\dfrac{N}{D}$，$N$ 是分子，$D$ 是分母；分子、分母同乘 $D$：
$$
G_{cl}=\frac{K_P\,N/D}{1+K_P\,N/D}=\frac{K_P\,N}{D+K_P\,N}
$$
分子乘 $D$ 得 $K_PN$；分母乘开，$\left(1+\dfrac{K_PN}{D}\right)D=D+K_PN$。所以（**要记住**）：
- 闭环的分子 = $K_P$ 乘开环的分子。
- 闭环的分母 = 开环的分母加上闭环的分子。

$G(z)$ 分母的根叫极点，读回来的数每拍乘的就是它。
所以闭环的极点，就是让闭环分母 $D+K_PN=0$ 的 $z$；两边除以 $D$，也就是让 $1+K_PG(z)=0$ 的 $z$。
$1+K_PG(z)=0$ 叫闭环的**特征方程**（characteristic equation）。

### 2025 卷 Q4(c)：比例增益 2 加单位反馈（3 分）

> For proportional gain, $K_P=2$, obtain the closed-loop transfer function in the z-domain when using unity feedback (i.e. negative feedback of the output). [3]

题目要 $K_P=2$、单位负反馈时的**闭环传递函数**：套 $G_{cl}=\dfrac{K_PN}{D+K_PN}$（**要记住**），代入数值化简。
(a) 问求出 $G(z)=\dfrac{0.4532}{z-0.8187}$（[[#2025 卷 Q4(a)：对象 5/(s+2)，T = 0.1 s（12 分）|2025 卷 Q4(a)]]），开环分子 $N=0.4532$，分母 $D=z-0.8187$：
- 闭环分子：先乘再取整，少一次舍入误差：用 (a) 问第 6 步没取整的 0.453173，$K_PN=2\times0.453173=0.906346$，取 0.9063（直接用 0.4532 会得 0.9064）。
- 闭环分母：$D+K_PN=z-0.8187+0.9063=z+0.0876$。

所以 $G_{cl}(z)=\dfrac{0.9063}{z+0.0876}$。

**要记住**：$G_{cl}=\dfrac{K_PG}{1+K_PG}$；$G=\dfrac{N}{D}$ 时 $G_{cl}=\dfrac{K_PN}{D+K_PN}$。

> [!success] 考场答案
> From part (a), $G(z)=\frac{0.4532}{z-0.8187}$. With the proportional gain and **unity negative feedback**, $E=R-C$ and $C=K_PG\,E$ ($R$, $E$, $C$ are the $z$-transforms of the setpoint, the error and the output). Substituting, $C=K_PG\,(R-C)$, so $C\,(1+K_PG)=K_PG\,R$ and
> $$
> G_{cl}(z)=\frac{C(z)}{R(z)}=\frac{K_PG(z)}{1+K_PG(z)}
> $$
> With $K_PG(z)=\frac{2\times0.45317}{z-0.8187}=\frac{0.9063}{z-0.8187}$, multiply the numerator and the denominator by $(z-0.8187)$:
> $$
> G_{cl}(z)=\frac{0.9063}{(z-0.8187)+0.9063}
> $$
> $$
> \boxed{G_{cl}(z)=\frac{0.9063}{z+0.0876}}
> $$

### 2023 卷 Q4(c)：接上单位反馈，T = 1 s（4 分）

> Find the closed-loop sampled-data transfer function for the system in part (b).
> Assume a unity feedback configuration and the sample time as 1 s. [4]

题目要 (b) 那个系统在 $T=1$ s、单位负反馈时的**闭环传递函数**：先代 $T=1$，再套"闭环分母 = 开环分母 + 闭环分子"（**要记住**）；这里 $K_P=1$，闭环分子就是开环分子，$a$ 留着。
(b) 问的对象是 $\dfrac{2}{s+a}$，结果是 $G(z)=\dfrac{2}{a}\cdot\dfrac{1-e^{-aT}}{z-e^{-aT}}$（[[#2023 卷 Q4(b)：对象 2/(s+a)，T 不给数值（8 分）|2023 卷 Q4(b)]]）。
代入 $T=1$，得 $\dfrac{2}{a}\cdot\dfrac{1-e^{-a}}{z-e^{-a}}$；再把 $\dfrac{2}{a}$ 并进分式：$G(z)=\dfrac{2(1-e^{-a})}{a\,(z-e^{-a})}$。
没有比例增益，$K_P=1$；开环分子 $N=2(1-e^{-a})$，分母 $D=a(z-e^{-a})$：
- 闭环分子：$N=2(1-e^{-a})$。
- 闭环分母：$D+N=a(z-e^{-a})+2(1-e^{-a})$。
	乘开是 $az-ae^{-a}+2-2e^{-a}$；含 $e^{-a}$ 的两项合并，得 $az+2-(a+2)e^{-a}$。

所以闭环传递函数是 $G_{cl}(z)=\dfrac{2(1-e^{-a})}{az+2-(a+2)e^{-a}}$。
题目没给回路图，所以考场答案先画出单位负反馈的方框图，由图写出 $C=G\,(R-C)$，再得 $G_{cl}=\dfrac{G}{1+G}$ 和化简：
![[答案 D 2023 卷 Q4c 闭环方框图.png]]

**要记住**：$G_{cl}=\dfrac{G}{1+G}$；$G=\dfrac{N}{D}$ 时 $G_{cl}=\dfrac{N}{D+N}$。

> [!success] 考场答案
> From part (b) with $T=1$ s:
> $$
> G(z)=\frac{2}{a}\cdot\frac{1-e^{-a}}{z-e^{-a}}=\frac{2(1-e^{-a})}{a(z-e^{-a})}
> $$
> **Block diagram** with **unity negative feedback**:
> ![[答案 D 2023 卷 Q4c 闭环方框图.png]]
> From the diagram, $C(z)=G(z)\,[R(z)-C(z)]$, so $C(z)\,[1+G(z)]=G(z)\,R(z)$ and
> $$
> G_{cl}(z)=\frac{C(z)}{R(z)}=\frac{G(z)}{1+G(z)}
> $$
> Multiply the numerator and the denominator by $a(z-e^{-a})$:
> $$
> \boxed{G_{cl}(z)=\frac{2(1-e^{-a})}{a(z-e^{-a})+2(1-e^{-a})}=\frac{2(1-e^{-a})}{az+2-(a+2)e^{-a}}}
> $$

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#3.1 单位反馈的闭环传递函数|单位反馈的闭环传递函数]]。

## D5 z 平面的零极点与稳定性

2022、2024、2025 三份卷考过 3 问，共 12 分：两问说明 s 平面的稳定区怎样映到 z 平面、和数字系统的稳定性有什么关系，一问对具体的 $G(z)$ 求零极点、判断稳不稳。

### 要用的知识

#### 极点、零点和 z 平面

$G(z)$ 的分母等于零的 $z$ 叫**极点**（pole），分子等于零的 $z$ 叫**零点**（zero）（**要记住**）。

极点可以是复数，比如 $0.6\pm j0.583$，$j^{2}=-1$。
把复数画在平面上，横轴是实部，竖轴是虚部，这叫 **z 平面**（z-plane）。
复数 $z=x+jy$ 离原点的距离是 $\lvert z\rvert=\sqrt{x^{2}+y^{2}}$，叫它的模（magnitude）（**要记住**）。

#### 判稳：极点都在单位圆里面

极点 $p$ 让读回来的数每拍乘一次 $p$：
- $\lvert p\rvert<1$：越乘越小，最后是零，**稳定**（stable）。
- $\lvert p\rvert>1$：越乘越大，**不稳定**（unstable）。
- $\lvert p\rvert=1$：大小不变，既不消失也不变大，叫**临界稳定**（marginally stable）。
- $p$ 是正数，每个数同号，不振荡；$p$ 是负数，每拍变一次号，正负交替，就是振荡（**要记住**）。

下图每一格左边是极点的位置：黄圈是离原点的距离为 1 的点连成的圆，叫**单位圆**（unit circle），圆里面（浅绿）就是 $\lvert p\rvert<1$；右边是读回来的那串数：
![[D-II 极点位置与序列.png]]
- 三行：极点在圆里面越乘越小；在圆上大小不变；在圆外越乘越大。
- 三列：正实数极点不振荡；负实数极点每拍变号；一对复数极点每拍转一个角度，也振荡。

**所以数字系统稳定的条件是：所有极点都在单位圆里面。**（**要记住**）
圆外有极点，不稳定；圆上有极点、不重复，其余都在圆里面，是临界稳定。
判一个系统，看它自己的传递函数：没接反馈看 $G(z)$，接了反馈看闭环传递函数 $G_{cl}(z)$。

> [!example]- 为什么每拍乘 p，几个极点时为什么这样判，圆上的重极点为什么不行（理解用，考场不写）
> 看一个系统稳不稳：只在 $t=0$ 送一个 1，看读回来的那串数最后会不会变成零。
> 一个极点时 $G(z)=\dfrac{b}{z-p}$，长除：第一轮商 $bz^{-1}$，乘分母得 $b-bpz^{-1}$，相减剩 $bpz^{-1}$；第二轮商 $bpz^{-2}$……读回来的是 $0,\ b,\ bp,\ bp^{2},\ \dots$（$k=0$ 读到 0，$k=1$ 读到 $b$），从 $k=1$ 起每拍乘一次 $p$。
> 极点不重复、分子次数比分母低时，$G(z)$ 可以拆成部分分式 $\dfrac{b_1}{z-p_1}+\dfrac{b_2}{z-p_2}+\cdots$（拆法和 s 的一样，用遮盖法）。
> 每一项各给出一串 $0,\ b_i,\ b_ip_i,\ b_ip_i^{2},\dots$；z 变换可以逐项相加，所以读回来的是这几串的和。
> 只有每个 $\lvert p_i\rvert$ 都小于 1，和才会变成零。
> 极点是复数时也一样：$\lvert p^{k}\rvert=\lvert p\rvert^{k}$，大小只看 $\lvert p\rvert$。
> 分母的系数都是实数，复数极点总是共轭成对出现（$x\pm jy$），两项的系数也共轭，两串相加是实数；每乘一次还转过一个角度，所以会振荡。
> 临界稳定还要求单位圆上（离原点的距离等于 1）的极点不重复（simple poles）：圆上有两个相同的极点时，读回来的数按 $k$ 越来越大。
> 例如 $\dfrac{1}{(z-1)^{2}}$：长除 $1\div(z^{2}-2z+1)$，第一轮商 $z^{-2}$、剩 $2z^{-1}-z^{-2}$；第二轮商 $2z^{-3}$、剩 $3z^{-2}-2z^{-3}$；第三轮商 $3z^{-4}$……读回来的是 $0,0,1,2,3,\dots$。

#### s 平面的稳定区映到 z 平面

把 $s$ 画在平面上，横轴是实部，竖轴是虚部，叫 **s 平面**（s-plane）。
连续系统稳定的条件是所有极点都在 s 平面的左半边。
s 平面和 z 平面的关系是 $z=e^{sT}$。
	保持器加对象的 $G(z)$，极点就是对象的极点 $p$ 映过去的 $z=e^{pT}$（例如 $\dfrac{5}{s+2}$ 的 $s=-2$ 映到 $e^{-2T}$）；接了反馈的闭环极点，要从特征方程 $1+K_PG(z)=0$ 解。

把 $s=\sigma+j\omega$ 代进去，$\sigma$ 是实部，$\omega$ 是虚部：
$$
z=e^{\sigma T}\,e^{j\omega T},\qquad\lvert z\rvert=e^{\sigma T},\qquad z\ \text{的角}=\omega T
$$
$e^{j\omega T}=\cos\omega T+j\sin\omega T$，模是 1（$\cos^{2}+\sin^{2}=1$），只管方向；所以 $z$ 离原点多远，只看 $\sigma$：
- $\sigma<0$（左半平面）：$\lvert z\rvert<1$，在单位圆里面。
- $\sigma=0$（虚轴）：$\lvert z\rvert=1$，正好在圆上。
- $\sigma>0$（右半平面）：$\lvert z\rvert>1$，在圆外面。

左边 s 平面上的点映到右边 z 平面上同名的点（叉是极点）：原点映到 $z=1$；负实轴上的 A 进了圆内的正实轴；左半边的一对复数 B 进了圆内，仍是一对复数；虚轴上的 C 落在圆上；正实轴上的 D 在圆外、1 的右边：
![[答案 D s 平面稳定区映到 z 平面.png]]

> [!example]- 虚轴怎样绕成单位圆（理解用，考场不写）
> ![[D-II 虚轴绕成单位圆.png]]
> 绿色是稳定区，红色是不稳定区。
> 左图虚轴上的橙线（$\omega$ 从 $-\pi/T$ 到 $\pi/T$，角 $\omega T$ 从 $-\pi$ 到 $\pi$，正好一整圈）绕成了右图的单位圆：
> - ① 在原点，$\omega=0$，映到 $z=1$。
> - 往上走，$\omega$ 变大，$z$ 的角 $\omega T$ 跟着变大，$z$ 沿圆逆时针走：② 是 $\omega=\dfrac{\pi}{2T}$，角 90°；③ 是 $\omega=\dfrac{\pi}{T}$，角 180°，即 $z=-1$。
> - ④ 是 $\omega=-\dfrac{\pi}{2T}$，角 $-90°$。
>
> $\omega$ 每增加 $\dfrac{2\pi}{T}$，$z$ 就多绕一整圈，所以无限长的虚轴在圆上绕了无数圈；图上只画了一圈。

s 平面的稳定区（左半边）正好映到单位圆里面。

#### 采样周期 T 移动闭环极点

$G(z)$ 的系数里有 $T$，所以闭环极点会随 $T$ 移动：$T$ 小的时候稳定，$T$ 大了，极点可能被推出单位圆。
例：对象 $\dfrac{10}{s+1}$ 加零阶保持器、单位负反馈：$T$ 增大，闭环极点沿实轴往左走，$T=0.0953$ s 到原点，$T=0.2007$ s 到 $-1$。
右边四幅是 ①～④ 四个 $T$ 的阶跃响应（蓝点是读回来的数，灰线是连续控制，橙虚线是设定值 1）：① 不振荡；②③ 在圆里面，来回振荡、慢慢变小；④ $T=0.22$ s 出了圆，越摆越大：
![[D-III 极点随采样周期移动.png]]

> [!example]- 例：2025 卷的回路，T 取 0.1、0.2、0.25 s（理解用，考场不写）
> 拿[[#2025 卷 Q4(c)：比例增益 2 加单位反馈（3 分）|2025 卷 Q4(c)]] 的闭环（$K_P=2$、单位负反馈）来看，$T$ 先不代数值：
> - 开环 $G(z)=\dfrac{2.5(1-e^{-2T})}{z-e^{-2T}}$（[[#2025 卷 Q4(a)：对象 5/(s+2)，T = 0.1 s（12 分）|2025 卷 Q4(a)]]），$K_P=2$。
> - $K_P$ 乘开环分子：$2\times2.5(1-e^{-2T})=5(1-e^{-2T})$。
> - 闭环分母 = 开环分母 + $K_P$ 乘开环分子 $=z-e^{-2T}+5(1-e^{-2T})=z-e^{-2T}+5-5e^{-2T}=z+5-6e^{-2T}$。
> 	令它为零，闭环极点是 $z=6e^{-2T}-5$。
>
> 取几个 $T$：
> - $T=0.1$ s：$e^{-0.2}=0.818731$，$z=6\times0.818731-5=-0.0876$，在圆里面。
> - $T=0.2$ s：$e^{-0.4}=0.6703$，$z=6\times0.6703-5=-0.978$，快到圆上了。
> - $T=0.25$ s：$e^{-0.5}=0.6065$，$z=6\times0.6065-5=-1.361$，出了圆，闭环不稳定。

### 2022 卷 Q4(b)（5 分）与 2024 卷 Q4(c)（4 分）：s 平面的稳定区映到 z 平面

> Each region of the s-plane can be mapped into a corresponding region on the z-plane.
> Show how the stable region in the s-plane is mapped to the z-plane, and discuss how this relates to digital system stability. [5]（2024 卷为 [4]）

题目要两样：show，写出映射并画图；discuss，说清它和数字系统稳定性的关系。
1. $z=e^{sT}$，代入 $s=\sigma+j\omega$，得 $\lvert z\rvert=e^{\sigma T}$，$z$ 的角是 $\omega T$（**要记住**）。
2. 画图：左边画 s 平面，左半边标 stable（$\sigma<0$）、右半边标 unstable（$\sigma>0$）；右边画 z 平面和单位圆，圆内标 stable（$\lvert z\rvert<1$）、圆外标 unstable（$\lvert z\rvert>1$）；两图之间画箭头，写 $z=e^{sT}$。
3. 左半平面、虚轴、右半平面分别映到圆内、圆上、圆外（**要记住**）。
4. 数字系统稳定的条件：所有极点都在单位圆里面；理由是极点 $p$ 让响应每拍乘一次 $p$，$\lvert p\rvert<1$ 才会消失；圆上的极点不重复、圆外没有极点时是临界稳定（**要记住**）。
5. $T$ 的影响：$G(z)$ 的系数里有 $T$，闭环极点随 $T$ 移动，$T$ 大了可能出圆（**要记住**）。


**要记住**：$z=e^{sT}$，$\lvert z\rvert=e^{\sigma T}$，$z$ 的角 $=\omega T$：左半平面映到圆内，虚轴映到圆上，右半平面映到圆外；所有极点在单位圆里面才稳定；$T$ 会移动闭环极点。

> [!success] 考场答案
> - **Mapping**: $z=e^{sT}$, where $T$ is the sampling period.
> 	With $s=\sigma+j\omega$, $z=e^{\sigma T}e^{j\omega T}$, so $\lvert z\rvert=e^{\sigma T}$ and the angle of $z$ is $\omega T$.
> - **Sketch**, with the stable regions labelled:
> ![[答案 D s 平面稳定区映到 z 平面.png]]
>
> - **Left half of the $s$-plane** ($\sigma<0$, stable): $\lvert z\rvert<1$, so it maps to the **inside of the unit circle**.
> - **Imaginary axis** ($\sigma=0$, marginal): $\lvert z\rvert=1$, so it maps **onto the unit circle**.
> - **Right half of the $s$-plane** ($\sigma>0$, unstable): $\lvert z\rvert>1$, so it maps to the **outside of the unit circle**.
> - **Digital stability**: consistent with this mapping, a digital system is **stable if all poles of its transfer function (the closed-loop one when feedback is applied) lie inside the unit circle**, **unstable if any pole lies outside**, and marginally stable if simple poles lie on the circle and none outside.
> 	Reason: a pole at $z=p$ gives a term $p^{k}$ in the response to a single unit pulse, which dies away only if $\lvert p\rvert<1$.
> - **Effect of $T$**: the coefficients of $G(z)$ contain $T$, so the closed-loop poles **move when the sampling period changes**; a loop that is stable for a small $T$ can become unstable for a large $T$.

### 2025 卷 Q4(b)：求零极点并判稳（3 分）

> Determine the system's poles and zeros, and comment on its stability. [3]

题目要这个系统的**极点、零点**，再说**稳不稳**。
the system 指 (a) 问求出的 $G(z)=\dfrac{0.4532}{z-0.8187}$（[[#2025 卷 Q4(a)：对象 5/(s+2)，T = 0.1 s（12 分）|2025 卷 Q4(a)]]），这时还没有接反馈，所以看它自己的极点。
- **极点**：令分母等于零（**要记住**）：$z-0.8187=0$，得 $z=0.8187$；它就是 $e^{-2T}=e^{-0.2}$，对象 $\dfrac{5}{s+2}$ 的极点 $s=-2$ 按 $z=e^{pT}$ 映过来的点。
- **零点**：分子是常数时，没有有限的零点（**要记住**）：这里分子是 0.4532，$z$ 取任何有限的数，分子都不等于零；只有 $z$ 趋于无穷大时 $G(z)$ 才趋于 0，所以说「没有有限的零点」。
- **稳定性**：极点都在单位圆里面才稳定（**要记住**）；$\lvert0.8187\rvert<1$，稳定。
	正的实数极点不振荡（**要记住**）：读回来的数每拍乘 0.8187，都是正的，一路变小。

![[答案 D 2025 卷 Q4b 极点与响应.png]]
左图是 z 平面，叉是极点。
右图是只在 $t=0$ 送一个 1 时读回来的数。

**要记住**：分母为零得极点，分子为零得零点（分子是常数时没有有限零点）；所有极点的模小于 1 就稳定；正的实数极点不振荡。

> [!success] 考场答案
> - From part (a), $G(z)=\dfrac{0.4532}{z-0.8187}$.
> - **Pole**: $z-0.8187=0$ gives **$z=0.8187$** ($=e^{-2T}$, from the plant pole $s=-2$).
> - **Zeros**: the numerator is a constant, so there are **no finite zeros**.
> - **Stability**: $\lvert z\rvert=0.8187<1$, so the pole lies **inside the unit circle** and the system is **stable**; the response to a single unit pulse decays as $0.8187^{k}$ without oscillation, because the pole is positive and real.

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#4.1 s 平面怎样映到 z 平面|s 平面怎样映到 z 平面]]、[[D-II 数字传递函数与稳定性#4.2 判稳：看极点离原点多远|判稳：看极点离原点多远]]。

## D6 双线性变换

2024 卷考过 2 问，共 10 分：先用双线性变换把 $G(z)$ 换成 s 的传递函数，再判断这个系统稳不稳。

### 要用的知识

#### 双线性变换

用 $s$ 的一个分式来近似 $z=e^{sT}$，这叫**双线性变换**（bilinear transformation，分子、分母都是 $s$ 的一次式）：
$$
z\approx\frac{1+sT/2}{1-sT/2}
$$

> [!example]- 这个分式怎样来（理解用，考场不写）
> $x$ 很小时，$e^{x}\approx1+x$（$e^{x}$ 在 $x=0$ 处的切线；$x$ 是复数时，"很小"指它的模很小）。
> 先把 $e^{sT}$ 拆成上下两半，再各用一次，上面 $x=\dfrac{sT}{2}$，下面 $x=-\dfrac{sT}{2}$：
> $$
> z=e^{sT}=\frac{e^{sT/2}}{e^{-sT/2}}\approx\frac{1+sT/2}{1-sT/2}
> $$
> $T$ 越小，$\dfrac{sT}{2}$ 越小，近似越准。

把双线性变换代进 $G(z)$，换出来的 s 的传递函数记作 $G(s)$，叫**等效连续传递函数**（equivalent continuous-time transfer function）。

双线性变换**不改变稳不稳**：$G(z)$ 在单位圆里面的极点，换过去正好在 s 的左半平面；所以换成 $G(s)$ 以后，照连续系统判稳，结论不变（**要记住**）。
例：下图左边 $G(z)$ 的两个极点 $0.7\pm j0.3$ 在单位圆里面。
	$z=\dfrac{1+s/2}{1-s/2}$ 是 $T=1$ s 的双线性变换；反解：两边乘 $1-\dfrac{s}{2}$，得 $z-\dfrac{zs}{2}=1+\dfrac{s}{2}$，移项 $z-1=\dfrac{s}{2}(z+1)$，所以 $s=\dfrac{2(z-1)}{z+1}$。
	代入 $z=0.7+j0.3$：$s=\dfrac{2(-0.3+j0.3)}{1.7+j0.3}$，分子、分母同乘 $1.7-j0.3$，得 $\dfrac{-0.84+j1.2}{2.98}=-0.282+j0.403$，在左半平面。
	零点 0.3 换到 $\dfrac{2(0.3-1)}{0.3+1}=-1.077$；分母是 $z$ 的二次式、分子是一次式，代换以后分母多带的一个 $(2-s)$ 留在分子上，多出零点 $s=2$（零点不影响稳不稳）：
![[D-II 双线性变换换回 s 平面.png]]

> [!example]- 为什么单位圆里面正好换到左半平面
> **稳不稳不会变。** $z=\dfrac{1+sT/2}{1-sT/2}$ 上下同乘 $\dfrac{2}{T}$，记 $\beta=\dfrac{2}{T}$（$\beta>0$），$z=\dfrac{\beta+s}{\beta-s}$。
> 分母 $\lvert\beta-s\rvert=\lvert s-\beta\rvert$（差一个负号，模不变），所以
> $$
> \lvert z\rvert=\frac{\lvert s+\beta\rvert}{\lvert s-\beta\rvert}=\frac{s\ \text{到}\ {-\beta}\ \text{的距离}}{s\ \text{到}\ \beta\ \text{的距离}}
> $$
> $\lvert z\rvert$ 和 1 比，就是比这两个距离：$\lvert z\rvert=1$ 时 $s$ 到 $-\beta$、$\beta$ 一样远，一样远的点连成 $-\beta$ 和 $\beta$ 的中垂线，就是虚轴。
> $s$ 在左半平面，离 $-\beta$ 比离 $\beta$ 近，所以 $\lvert z\rvert<1$；反过来，$\lvert z\rvert<1$ 说明 $s$ 离 $-\beta$ 比离 $\beta$ 近，$s$ 就在左半平面。
> 把 $z=\dfrac{\beta+s}{\beta-s}$ 代进 $G(z)$，上下同乘 $\beta-s$ 的若干次方通分，就得到 $s$ 的传递函数，记作 $G(s)$。
> 	$G(z)$ 分母的每个因式 $z-p$，代换后是 $\dfrac{(\beta+s)-p(\beta-s)}{\beta-s}$；它的分子为零的 $s$，正是极点 $p$ 按 $z=\dfrac{\beta+s}{\beta-s}$ 换过去的点。
> 	所以 $G(s)$ 的极点一个对一个地来自 $G(z)$ 的极点，不会多出别的。
> 	分母比分子高几次，通分后分子上就多出几个 $\beta-s$，在 $s=\beta$ 处多出零点；零点不影响稳不稳。
> 所以 $G(z)$ 在单位圆里面的极点，换过去正好在左半平面，判稳的结论不变。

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

题目要用给定的双线性变换，把 $G(z)$ **换成 s 的传递函数** $G(s)$：inverse 是说从 $z$ 换回 $s$；给的式子已经是"$z$ 等于多少"，直接代进 $G(z)$ 就行，不用先解出 $s$。

**第 1 步，化简代换式。** 分子、分母同乘 2，去掉里面的 $\dfrac{s}{2}$：$z=\dfrac{2+s}{2-s}$。

**第 2 步，代入 $G(z)$ 的分子 $z-0.5$。** 公分母是 $2-s$：
$$
z-0.5=\frac{(2+s)-0.5(2-s)}{2-s}=\frac{2+s-1+0.5s}{2-s}=\frac{1+1.5s}{2-s}
$$

**第 3 步，代入 $G(z)$ 的分母 $z^{2}-1.2z+0.7$。** 有 $z^{2}$，公分母是 $(2-s)^{2}$：$-1.2z$ 那一项分子、分母都多乘一个 $2-s$，常数 0.7 分子、分母都乘 $(2-s)^{2}$：
$$
z^{2}-1.2z+0.7=\frac{(2+s)^{2}-1.2(2+s)(2-s)+0.7(2-s)^{2}}{(2-s)^{2}}
$$
这个分式的分子有三项，分别展开：
- $(2+s)^{2}=s^{2}+4s+4$。
- $-1.2(2+s)(2-s)=-1.2(4-s^{2})=1.2s^{2}-4.8$。
- $(2-s)^{2}=s^{2}-4s+4$，所以 $0.7(2-s)^{2}=0.7s^{2}-2.8s+2.8$。

三项相加：$s^{2}$ 的系数是 $1+1.2+0.7=2.9$，$s$ 的系数是 $4-2.8=1.2$，常数是 $4-4.8+2.8=2$：
$$
z^{2}-1.2z+0.7=\frac{2.9s^{2}+1.2s+2}{(2-s)^{2}}
$$

**第 4 步，相除。** 除以一个分式，就是乘它的倒数：
$$
G(s)=\frac{1+1.5s}{2-s}\cdot\frac{(2-s)^{2}}{2.9s^{2}+1.2s+2}=\frac{(1+1.5s)(2-s)}{2.9s^{2}+1.2s+2}
$$
第 2 步的结果下面有一个 $2-s$，第 3 步的结果下面有两个，约掉一个，还剩一个在分子上。

**第 5 步，展开分子。** $(1+1.5s)(2-s)=2-s+3s-1.5s^{2}=-1.5s^{2}+2s+2$，所以
$$
G(s)=\frac{-1.5s^{2}+2s+2}{2.9s^{2}+1.2s+2}
$$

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

### 2024 卷 Q4(d)：判断 (b) 给的系统是否稳定（3 分）

> (d) Find the stability of the system discussed in part (b). [3]

题目问 (b) 那个系统**稳不稳**：$G(z)=\dfrac{z-0.5}{z^{2}-1.2z+0.7}$ 没有接反馈，看它自己的极点在不在单位圆里面。

1. 令分母 $z^{2}-1.2z+0.7=0$，用求根公式：$z=\dfrac{1.2\pm\sqrt{1.2^{2}-4\times0.7}}{2}=\dfrac{1.2\pm\sqrt{1.44-2.8}}{2}=\dfrac{1.2\pm\sqrt{-1.36}}{2}$。
	$\sqrt{-1.36}=j\sqrt{1.36}=j1.166$，所以 $z=\dfrac{1.2\pm j1.166}{2}=0.6\pm j0.583$。
2. 离原点的距离（复数 $x\pm jy$ 的模是 $\sqrt{x^{2}+y^{2}}$，**要记住**）：$\lvert z\rvert=\sqrt{0.6^{2}+0.583^{2}}=\sqrt{0.36+0.34}=\sqrt{0.7}=0.837$。
3. 极点都在单位圆里面才稳定（**要记住**）：$0.837<1$，两个极点都在圆里面，稳定。
4. 也可以看 (b) 换出的 $G(s)$：分母 $2.9s^{2}+1.2s+2=0$，$s=\dfrac{-1.2\pm\sqrt{1.44-23.2}}{5.8}=-0.207\pm j0.804$，在左半平面，同样稳定；双线性变换不改变稳不稳（**要记住**）。

下图叉是极点，圈是零点；绿底是稳定区，红底是不稳定区：
![[答案 D 2024 卷 Q4 两个平面上的零极点.png]]
- 左图 z 平面：两个极点 $0.6\pm j0.583$，蓝线是它们离原点的距离 0.837，在单位圆里面；零点是分子 $z-0.5$ 等于零的 $z=0.5$。
- 右图 s 平面：两个极点 $-0.207\pm j0.804$ 在左半平面；零点 $s=-0.667$ 是 $z=0.5$ 换过来的，零点 $s=2$ 来自 (b) 第 4 步留在分子上的 $2-s$；稳不稳只看极点。

**要记住**：所有极点的模小于 1 才稳定；复数极点 $x\pm jy$ 的模是 $\sqrt{x^{2}+y^{2}}$；双线性变换不改变稳不稳。

> [!success] 考场答案
> - **Poles of $G(z)$**: $z^{2}-1.2z+0.7=0$, so $z=\dfrac{1.2\pm\sqrt{1.44-2.8}}{2}=0.6\pm j0.583$.
> - **Magnitude**: $\lvert z\rvert=\sqrt{0.6^{2}+0.583^{2}}=\sqrt{0.7}=0.837<1$.
> - **Both poles lie inside the unit circle, so the system is stable.**
> 	Equivalently, the poles of $G(s)$ from (b) are $-0.207\pm j0.804$, in the left half-plane.

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#5.3 把 G(z) 换回 G(s)|把 G(z) 换回 G(s)]]、[[D-II 数字传递函数与稳定性#4.2 判稳：看极点离原点多远|判稳：看极点离原点多远]]。

## D7 稳定的采样周期与稳态误差

四份卷没有单独考过。
Tutorial D 练习过两问：$T$ 在什么范围内闭环稳定，阶跃输入的稳态误差（停稳以后设定值和输出还差多少）是多少。

### 要用的知识

#### 采样周期的上限

单位负反馈回路（误差乘比例增益 $K_P$ 再送进 $G(z)$）的闭环极点，是特征方程 $1+K_PG(z)=0$ 的根。
先把闭环极点写成 $T$ 的式子，再要求它在单位圆里面，就得到 $T$ 的范围。

#### 稳态误差与终值定理

输出停稳以后，离设定值还差多少，叫**稳态误差**（steady-state error）。

单位负反馈、$K_P=1$ 的回路里，$E=R-C$，$C=G\,E$。
把 $C=G\,E$ 代进 $E=R-C$：$E=R-G\,E$，移项 $E+G\,E=R$，即 $E\,(1+G)=R$，所以
$$
E(z)=\frac{R(z)}{1+G(z)}
$$
误差那串数记作 $e(kT)$，它最后停在 $e(\infty)$。

误差最后停在多少，用**终值定理**（final value theorem）求（**要记住**）：
$$
e(\infty)=\lim_{z\to1}\,(1-z^{-1})\,E(z)
$$

> [!example]- 终值定理怎样来
> 1. $(1-z^{-1})E(z)=E(z)-z^{-1}E(z)$，是误差那串数减去晚一拍的同一串（乘 $z^{-1}$ 是晚一拍）。
> 	晚一拍的那串在 $t=0$ 是 $e(-T)$，开始以前误差算作 0；所以相减得到的第 $k$ 个数是每拍的变化量 $e(kT)-e\big((k-1)T\big)$，第 0 个是 $e(0)$。
> 2. 把所有变化量加起来：$e(0)+[e(T)-e(0)]+[e(2T)-e(T)]+\cdots$，中间都抵消，剩下最后停住的值 $e(\infty)$。
> 3. 一个 z 变换里令 $z=1$，每个 $z^{-k}$ 都是 1，得到的就是所有系数之和；所以把 $(1-z^{-1})E(z)$ 的 $z$ 取到 1，就是 $e(\infty)$。
> 	写成 $\lim_{z\to1}$，是因为化简以前直接代 $z=1$ 常常是 $\dfrac{0}{0}$，要先约分再取 1。

设定值是单位阶跃时，查变换表的 $u(t)$ 一行，$R(z)=\dfrac{z}{z-1}$。
$1-z^{-1}=\dfrac{z-1}{z}$，正好和它约掉：
$$
e(\infty)=\lim_{z\to1}\frac{z-1}{z}\cdot\frac{1}{1+G(z)}\cdot\frac{z}{z-1}=\lim_{z\to1}\frac{1}{1+G(z)}=\frac{1}{1+K_p},\qquad K_p=\lim_{z\to1}G(z)
$$
$K_p$ 叫**位置误差常数**（position error constant），是 $z\to1$ 时 $G(z)$ 的极限；$G(z)$ 在 $z=1$ 没有极点时，就是 $G(z)$ 代 $z=1$ 的值（**要记住**）。
	比例增益记作 $K_P$（下标大写，这里 $K_P=1$）；位置误差常数记作 $K_p$（下标小写）。

用终值定理之前，先确认闭环稳定（**要记住**）：闭环不稳定时误差不会停住，没有终值，公式算出来的数没有意义。

### Tutorial D Q1(b)(iv)(v)：稳定的采样周期范围与阶跃稳态误差

> Consider the closed-loop system shown in Figure Q1.
> Assume: $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$
> iv) Determine the range of sampling interval, $T$, that will make the system shown in Figure Q1 stable. [3]
> v) For the same system, find the steady-state error for a unit step input. [3]

题目要两样：(iv) **采样周期 $T$ 取多大闭环才稳定**，就是要闭环极点在单位圆里面，解出 $T$ 的范围；(v) **单位阶跃输入的稳态误差**，用终值定理。

Tutorial D 的 Figure Q1：
![[Tutorial D Figure Q1.png]]
输出 $C$ 原样送回求和点相减，前向的路上没有增益方框，所以是单位负反馈、$K_P=1$。
开环用 (i) 问的结果（[[#Tutorial D Q1(b)(i)(ii)：对象 4/(s+2)，再代 T = 0.4 s|Tutorial D Q1(b)(i)]]）：$G(z)=\dfrac{2\,(1-e^{-2T})}{z-e^{-2T}}$。

#### (iv) 闭环稳定时 T 的范围

特征方程 $1+G(z)=0$，两边乘 $z-e^{-2T}$：
$$
z-e^{-2T}+2\,(1-e^{-2T})=0
$$
展开是 $z-e^{-2T}+2-2e^{-2T}=0$，移项合并：$z=e^{-2T}-2+2e^{-2T}=3e^{-2T}-2$。
极点是实数；实数极点在单位圆里面，就是在 $-1$ 和 1 之间（**要记住**），所以 $-1<3e^{-2T}-2<1$：
- 三边都加 2：$1<3e^{-2T}<3$；再除以 3：$\dfrac{1}{3}<e^{-2T}<1$。
- 右边 $e^{-2T}<1$：只要 $T>0$。
- 左边 $e^{-2T}>\dfrac{1}{3}$：两边取自然对数，$-2T>\ln\dfrac{1}{3}=-\ln3$；两边除以 $-2$，不等号反过来，所以 $T<\dfrac{\ln3}{2}=0.549$ s。

所以 $0<T<0.549$ s。

$T$ 从 0 增大时，极点这样走：
![[答案 D Tutorial D Q1b 极点随采样周期移动.png|600]]
- 蓝箭头是 $T$ 增大时极点走的方向。
- 叉是几个 $T$ 的极点，叉上方的数是这个 $T$（单位 s）。
- 橙点是 $T=0.549$ s 时的极点 $-1$。
- 两头的空心圈 $z=1$ 和 $z=-2$ 是 $T=0$ 和 $T$ 无穷大时的位置，$T$ 取不到这两个值，所以画成空心。

#### (v) 单位阶跃输入的稳态误差

先说前提：用终值定理之前先确认闭环稳定（**要记住**），即 $0<T<0.549$ s。
$e(\infty)=\dfrac{1}{1+K_p}$，$K_p=G(1)$（**要记住**）：$K_p=G(1)=\dfrac{2\,(1-e^{-2T})}{1-e^{-2T}}=2$，$T$ 约掉了；所以只要闭环稳定，$e(\infty)=\dfrac{1}{1+2}=\dfrac{1}{3}$，和 $T$ 无关，输出停在 $1-\dfrac{1}{3}=\dfrac{2}{3}$。
下图 $T=0.1$ s、0.4 s 都在 $0<T<0.549$ s 里，输出都停在 $\dfrac{2}{3}$，误差 $\dfrac{1}{3}$；$T=0.6$ s 时极点 $-1.10$ 在圆外，输出越摆越大、停不住，终值定理不能用：
![[答案 D 采样周期不同的闭环响应.png]]

**要记住**：实数闭环极点在 $-1$ 和 1 之间才稳定；单位阶跃、单位反馈时 $e(\infty)=\dfrac{1}{1+K_p}$，$K_p=\lim_{z\to1}G(z)$；用终值定理之前先确认闭环稳定。

> [!success] 考场答案
> (iv) From part (i), $G(z)=\frac{2(1-e^{-2T})}{z-e^{-2T}}$. The **characteristic equation** of the closed loop is $1+G(z)=0$; multiplying by $(z-e^{-2T})$:
> $$
> z-e^{-2T}+2(1-e^{-2T})=0\quad\Rightarrow\quad z=3e^{-2T}-2
> $$
> For **stability the pole must lie inside the unit circle**:
> $$
> -1<3e^{-2T}-2<1\quad\Rightarrow\quad\frac{1}{3}<e^{-2T}<1
> $$
> The inequality $e^{-2T}<1$ gives $T>0$; the inequality $e^{-2T}>\frac{1}{3}$ gives $2T<\ln3$. Therefore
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
> The error does not depend on $T$ (as long as the loop is stable); the output settles at $\frac{2}{3}$.

> 讲义里的详细版：[[D-III 采样周期、增益与稳态误差#1.2 例：求稳定的采样周期范围|例：求稳定的采样周期范围]]、[[D-III 采样周期、增益与稳态误差#3.2 三种输入与三个误差常数|三种输入与三个误差常数]]。
