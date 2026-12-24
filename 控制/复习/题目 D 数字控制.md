---
status: 已完成
---

# 题目 D 数字控制

> [!info] 这一篇讲什么
> 控制器换成计算机以后，计算机每隔一小段时间才读一次被控装置的输出、送出一次控制信号。
> 这一篇讲这样的回路怎样算、什么时候稳定。
> 每一类题先把用到的知识讲清楚，再一步步做出来，不看讲义也能做题。
> 绿色框里是英文考场答案，加粗的短语是得分要点。
> 2022–2025 四份卷，每份都有一整道大题考这一部分，合计 80 分，各类的分数见下表。
> 各类题按学的先后排，后面的类型要用到前面的结果。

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
下面先讲计算机怎样接进回路。

### 控制器换成计算机

以前的控制器是用运放、电阻、电容搭成的模拟电路，时时刻刻都在比较设定值（希望输出达到的值）和输出、算出控制信号。
现在换成一台计算机。
例如工业机器人的一个关节由电机带动，要转到指定的角度：输出是关节的转角，控制信号是送给电机的电压。
计算机只认识数，传感器送来的却是电压，电机要的也是电压。
所以两侧各加一个转换器：
- **模数转换器**（analog-to-digital converter，ADC）：把电压变成数，送进计算机。
- **数模转换器**（digital-to-analog converter，DAC）：把数变回电压，送给电机。

![[D-I 数字控制回路.png]]
- 浅蓝底里面是计算机：$\Sigma$ 是求和点，用设定值 $r(kT)$ 减去读到的输出 $y(kT)$；program 是程序，由这个差（误差）算出控制信号 $u(kT)$。
- 浅蓝底外面是被控的装置：actuator 是执行器（这里是电机），process 是关节的转动，sensor 是传感器，量出转角。
- 蓝色虚线上走的是一个个数，隔一段时间才有一个，叫**数字信号**（digital signal）；灰色实线上走的是电压和角度，每一刻都有值，叫**模拟信号**（analog signal）。

读一次、算一次都要花时间，所以计算机不能时时刻刻读，只能每隔一段固定的时间读一次输出、算一次、送出去一次。
- 隔一段时间读一次，叫**采样**（sampling）；相邻两次采样隔开的时间叫**采样周期**（sampling period），记作 $T$。
	一个采样周期也叫一拍。
- 每秒采几次叫**采样率**（sampling rate），等于 $\dfrac{1}{T}$。
- 采样的时刻是 $t=0,\ T,\ 2T,\ \dots$，统一写成 $t=kT$；图上的 $y(kT)$ 就是 $kT$ 时刻读到的输出。

两次采样之间，计算机看不到输出。
DAC 每拍只收到一个数，在收到下一个数以前，一直输出这个数对应的电压，所以送出去的 $u(t)$ 是一级一级的阶梯（图中橙线）。
这叫**零阶保持**（zero-order hold，ZOH）：两拍之间保持成一个常数；常数是零次多项式，所以叫"零阶"。

### 2024 卷 Q4(a)：工业机器人用数字计算机的三个优点（6 分）

> In modern control systems, digital computers are often used in the loop instead of traditional analog systems.
> Consider the case of an industrial robot used in a manufacturing plant, and discuss 3 key advantages of using digital computer in the control loop. [6]

6 分写三条，可以按每条 2 分来写：优点和理由写一句，落到机器人上写一句。
只列三个名词，拿不满分。
课件列了五条优点，任选三条，下表把五条都列出来：

| 优点 | 理由 | 落到机器人上 |
| --- | --- | --- |
| 改起来容易（flexibility） | 控制规律（怎样由误差算出控制信号）是程序，改程序或参数就行，不用动硬件 | 从焊接改做装配，或者要搬更重的零件，载入新的运动路线（trajectory）和新的增益（gains，控制器把误差放大的倍数） |
| 成本低（lower cost） | 一台计算机轮流管很多个控制回路，代替许多台模拟控制器 | 工业机器人一般有六个关节，每个关节有管转角的位置环和管转速的速度环（环就是控制回路）；一台计算机全部管起来，还能协调各个关节 |
| 抗噪声，每次都一样（noise immunity and repeatability） | 信号是二进制的数，噪声、温度漂移、元件老化几乎不影响 | 旁边的电机和焊机干扰很强，每次走的路线仍然相同，产品质量才稳定 |
| 能做复杂的算法（advanced algorithms） | 程序能查表、能判断、能同时算很多个量，模拟电路很难做 | 判断手臂有没有撞到东西（碰撞检测） |
| 能记录、能联网（data logging and networking） | 每次的读数都在内存里，可以保存，也可以通过网络发出去 | 记录运行数据，出了故障就报告 |

"成本低"那一行的回路，指一个控制回路：读一个输出、和设定值比较、送出一个控制信号，绕成一圈。
一台计算机来得及轮流管很多个回路：每个回路每拍只算一次，算一次用的时间很短，一拍里剩下的时间就轮着算别的回路。

第三条为什么成立：计算机里的数是二进制，每一位只用高、低两档电压表示。
看两段叠了同样噪声的电压，黑色虚线是原来的电压，红线是叠上噪声以后的：
![[D-I 抗噪声.png]]
左图用电压的大小表示信号，原来是 3.2 V；叠上噪声以后，只看红线分不清原来是多少伏。
右图只分高、低两档：高于黄线（threshold，门限）读成 1，低于读成 0；噪声没有大到越过黄线，读出来的 101101 每一位都对。
温度漂移、元件老化也是同样的道理：模拟控制器的增益由电阻、电容的值决定（例如运放电路的放大倍数是两个电阻之比）。
温度、年月改变电阻、电容的值，增益就跟着变；计算机里的增益是存在内存里的数，不随温度和年月改变。

核对：题目要 3 key advantages，还要 discuss；答案三条，每条都有理由（为什么成立）和落到机器人上的一句（用在哪里）。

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

优点写三条，每条一句（理由见上一题的表）：
- 控制规律是程序，改起来容易。
- 一台计算机能管很多个回路，代替许多台模拟控制器，成本低。
- 信号是数，不怕噪声、漂移和老化。

再画框图，计算机代替原来的控制器，放在被控对象（要控制的装置）前面：
![[答案 D Tutorial D Q1a 计算机在回路里的位置.png]]
- $R$ 是设定值，$C$ 是输出；蓝色虚线框是计算机，里面的求和点和 control algorithm（控制算法）都由程序完成，蓝线上走的是数。
- 计算机外面：DAC 加保持（hold）把数变回电压，经过执行器（actuator）推动被控对象（plant）；传感器（sensor）量出输出，ADC 把它变成数送回计算机；灰线上走的是模拟信号。

有两处不能画错：
- 一定要有 ADC 和 DAC：只画一个写着 computer 的方框，看不出数怎样接进模拟的回路。
- 求和点画在计算机里面，因为比较设定值和输出也由程序来做。

核对：题目要 explain（优点）和 show … using a block diagram（框图）；答案前三条是优点，后面说明计算机的位置，并画出框图。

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
这里的保持和上面 DAC 那一侧的零阶保持做的是同一件事：DAC 收到下一个数以前一直输出同一个电压，这里也是把电压保持成常数，只是位置不同。
题目把读进来这一侧的电路叫 zero-order sample-and-hold，缩写也写成 Z.O.H.。

ADC 把电压变成数，要花一小段时间（转换时间）。
这段时间里电压变不变，结果不一样：
![[答案 D 2022 卷 Q4a 先保持再转换.png]]
黄色的一段是转换时间。
- 左图没有保持：转换期间电压还在变，红色箭头就是变了多少，得到的数说不清是哪一刻的电压。
- 右图先保持住：ADC 一直看到橙色的定值，得到的数就是 $kT$ 时刻的电压。

保持多久：至少要保持到转换结束；零阶保持器把这个值一直保持到下一次采样，也就是整整一个周期 $T$。
转换时间总比 $T$ 短（否则一拍里做不完），所以转换期间它一定不变。

3 分写三句，连成一条因果：转换要花时间，期间电压会变、数就不准，所以先保持住再转换。
只写"保持是为了让信号稳定"，就缺了前两句。

核对：答案三句对应这条因果：第一句转换要时间，第二句期间电压变、数不准，第三句先保持再转换。

> [!success] 考场答案
> - The **analog-to-digital converter (ADC) needs a finite time** to turn a voltage into a binary number.
> - If the **input kept changing during the conversion**, the number obtained would **not be the value at any definite instant**, so it would be in error.
> - The hold therefore **keeps the sampled value constant until the conversion is finished** (a zero-order hold keeps it constant for the whole period $T$), so each number **represents the signal exactly at the sampling instant** $t=kT$.

### 2023 卷 Q4(a)：采样为什么影响闭环性能（4 分）

> Sampling of data has an effect on the performance of a closed-loop system.
> Briefly explain why this is the case. [4]

闭环，是把输出送回来和设定值比较的回路，上面计算机接进去的就是闭环。

先看控制信号变成了什么样：
![[答案 D 2023 卷 Q4a 保持带来的滞后.png]]
黑线是每一刻都重新算的控制信号，橙线是每拍只算一次、保持住的阶梯。
- 每一级用的都是这一级开头时黑线的值：在这一级开头那一刻不晚，越往后越晚，到这一级结束时已经晚了 $T$；晚的时间从 0 均匀涨到 $T$，平均晚 $\dfrac{T}{2}$。
- 每一级的高度是黑线在这一级开头的值，这一级的中点在开头之后 $\dfrac{T}{2}$；把各级的中点连起来（蓝虚线），就是黑线往右移了 $\dfrac{T}{2}$。

晚了会怎样？
控制信号随误差变，误差大时控制信号大。
误差（设定值减输出）已经变小，控制信号还停在这一拍开头时的大值上，照旧用力推，就会推过头。

拿机器人的一个关节来试：输入是控制信号 $u$，输出是转角 $y$，传递函数取 $\dfrac{1}{s(s+3)}$（题目 A 的 A4：初始值为零时，输出的拉普拉斯变换除以输入的拉普拉斯变换）。
要它转到 1 rad，控制信号取误差的 9 倍。
别的都不变，只改采样周期 $T$，让计算机把控制信号和转角算出来：
![[D-I 采样对闭环的影响.png]]
左图是 $T=0.4$ s 时的控制信号 $u$。
开始时转角是 0，误差是 1，所以 $u$ 从 9 起步；灰线 $9e(t)$ 每一刻都更新（$e$ 是误差），橙线 held 每隔 $T$ 才更新一次。
浅红色是 1.2 s 以前两者之差：这段时间橙线比灰线大，多往前推。
1.2 s 以后（没有涂色）橙线在灰线下面，比灰线更负，又多往回拉。

右图是关节的转角 $y$，灰色点线是设定值 1，计算机算出曲线最高冲到多少：
- 黑线是连续控制（continuous），最高到 1.16，比 1 多 16 %。
- 橙线是 $T=0.4$ s，最高到 1.51，比 1 多 51 %。
- 红线是 $T=1.4$ s，越摆越大，停不下来，这就是失稳（不稳定）。

最高点比最后停住的值多出的百分比叫**超调**（overshoot）。

题目问 why，4 分写成一条因果链：
1. 计算机只在采样时刻看一次输出，两次之间没有新的信息；两次之间来了扰动（从外面闯进来的干扰），也要等到下一次采样才看得见、才纠正。
2. 控制信号保持不变，是一级一级的阶梯，平均晚 $\dfrac{T}{2}$。
3. 信号晚到，英文说成回路里多出 **phase lag**（相位滞后：正弦信号晚到一段时间，就是相位落后一个角度）。
	晚到的控制信号在输出已经冲过头以后还在往原方向推，推过头又引起反方向的推过头。
	晚得越多，每次推得越过，离失稳越近，也就是 stability margin（稳定裕度：系统离失稳还有多远）越小。
	结果是超调变大，振荡变多，$T$ 太大时越摆越大，就是失稳：上面仿真的 16 %（连续控制）、51 %（$T=0.4$ s）和 $T=1.4$ s 发散就是这样。
4. 所以闭环的性能和稳定性都和 $T$ 有关，不只由被控对象和增益决定。
	下面的例子会算出：采样以后，输出离停住的值的偏差每拍乘的倍数随 $T$ 改变。

答案最后举了一个例子：被控对象是 $\dfrac{K}{s+a}$（$a>0$、$K>0$，分母是一次式，叫一阶）。
	对应的方程是 $\dot{y}=-ay+Ku$：交叉相乘得 $(s+a)Y=KU$，题目 B 的 B1 说过，初始值为零时乘 $s$ 就是求导。
输出直接送回来和设定值 $r$ 相减（单位反馈，unity feedback），误差直接送给对象：$u=r-y$。
	没有单独的控制器，对象的放大倍数 $K$ 就是整个回路的增益。
- 连续控制时，代入 $u=r-y$：$\dot{y}=-ay+K(r-y)=-(a+K)\,y+Kr$。
	停住时 $\dot y=0$，$y=\dfrac{K}{a+K}r$；偏差 $d=y-\dfrac{K}{a+K}r$ 满足 $\dot d=-(a+K)d$，所以按 $e^{-(a+K)t}$ 变化。
	$a>0$、$K>0$ 时指数是负的，偏差一定衰减，所以增益多大都稳定。
- 采样以后，一个周期 $T$ 之内 $u$ 不变，等于这一拍开头的 $r-y(kT)$。
	一阶对象在输入不变时，终值是 $\dfrac{K}{a}u$（令 $\dot y=0$ 得 $ay=Ku$）；$y$ 离终值的距离 $d$ 满足 $\dot d=-ad$，按 $e^{-at}$ 衰减，每过 $T$ 乘一次 $e^{-aT}$。
	写成式子：$y\bigl((k+1)T\bigr)-\dfrac{K}{a}u(kT)=e^{-aT}\Bigl[y(kT)-\dfrac{K}{a}u(kT)\Bigr]$。
	移项：$y\bigl((k+1)T\bigr)=e^{-aT}\,y(kT)+\dfrac{K}{a}\bigl(1-e^{-aT}\bigr)\,u(kT)$。
	代入 $u(kT)=r-y(kT)$：$y\bigl((k+1)T\bigr)=\Bigl[e^{-aT}-\dfrac{K}{a}\bigl(1-e^{-aT}\bigr)\Bigr]y(kT)+\dfrac{K}{a}\bigl(1-e^{-aT}\bigr)r$。
	停住的值也满足这条式子；两式相减，$r$ 那一项消掉：$y$ 离停住的值的偏差，每拍乘一次 $p=e^{-aT}-\dfrac{K}{a}\bigl(1-e^{-aT}\bigr)$。
	$aT>0$ 时 $e^{-aT}<1$，$K$ 前面的系数 $-\dfrac{1}{a}\bigl(1-e^{-aT}\bigr)$ 是负的，所以 $K$ 越大，$p$ 越往负的方向走。
	$p<-1$ 时，偏差每拍变号、绝对值变大，一拍就推到另一边更远的地方，越摆越大。
	所以采样以后 $K$ 有上限。
	这个每拍乘的倍数叫这个数字回路的**极点**，它还随 $T$ 变。

核对：题目问 why，答案前四条对应因果链的四环，第四条下面的例子说明采样以后增益有上限。

> [!success] 考场答案
> - **Feedback acts only at the sampling instants** $t=kT$: between two samples the controller has **no new information**, so errors and disturbances that appear there are **not corrected until the next sample**.
> - The zero-order hold keeps the control signal **constant for a whole period**, so the signal is a **staircase that lags the continuous signal by about $T/2$ on average**.
> - This **delay adds phase lag** to the loop and **reduces the stability margin**: overshoot and oscillation increase, and the closed loop can become **unstable if $T$ is too long**.
> - The **closed-loop poles therefore depend on the sampling period $T$**, not only on the plant and the gain.
> 	Example: a stable first-order plant $\frac{K}{s+a}$ ($a>0$) with unity feedback stays stable for every positive gain in continuous time, but once it is sampled and held the gain has an upper limit: the deviation of the output from its final value is multiplied by $p=e^{-aT}-\frac{K}{a}(1-e^{-aT})$ every period, and the output oscillates with growing amplitude once $p<-1$.

### 2023 卷 Q4(d)：采样率取高取低的后果（4 分）

> Evaluate the implications of selecting a higher or lower sampling rate on the system's performance, accuracy, and stability. [4]

题目点名三样：performance（响应）、accuracy（准确度）、stability（稳定性）。
三样各写一条，每条写高、低两边。
Evaluate 要求给出判断，所以最后再写一条取舍。

**响应。** 采样率高，$T$ 短，保持带来的平均延迟 $\dfrac{T}{2}$ 很小，误差很快就被纠正，回路几乎和连续控制一样。
采样率低，$T$ 长，延迟大，超调和振荡变大，扰动来了也要等很久才纠正：
![[答案 D 采样周期不同的响应.png]]
- 三格是同一个回路，只改 $T$：被控对象是 $\dfrac{4}{s+2}$，输出 $c(t)$ 直接送回来和设定值 1 相减，误差直接送给对象（增益是 1）。
- 圆点是每次采样读到的输出，灰虚线是连续控制的输出。
- $T=0.1$ s 时两者很接近，$T=0.4$ s 时来回振荡，$T=0.6$ s 时越振越大。
	$T=0.1$ s、0.4 s 两格的输出停在 $\dfrac{2}{3}$，不是 1（$T=0.6$ s 越振越大，停不住）；连续控制的灰虚线也停在 $\dfrac{2}{3}$，所以这个差和采样无关，原因如下。
	误差记作 $e(t)$（不是指数的底）；对象 $\dfrac{4}{s+2}$ 交叉相乘、乘 $s$ 换成求导，就是 $\dot{c}+2c=4e$。
	一直被送一个不变的 $e$，停稳以后 $\dot{c}=0$，只剩 $2c=4e$，$c=2e$。
	停稳时 $e=1-c$，所以 $c=2(1-c)=2-2c$，移项 $3c=2$，$c=\dfrac{2}{3}$。

**稳定性。** 上一题的例子给出了判据：采样以后，输出离停住的值的偏差每拍乘一次 $p$。
- 一般的数字回路，偏差可以拆成几串数相加，每一串每拍乘一个固定的倍数；这些倍数都叫数字回路的**极点**，可以是复数。
	为什么能这样拆，D5 用部分分式说明。
- $\lvert p\rvert<1$ 的那一串越乘越小，$\lvert p\rvert>1$ 的越乘越大，所以全部极点的模都小于 1 才稳定。
- 把极点画在复平面上，这个复平面习惯上叫 $z$ 平面。
	模小于 1，就是落在**单位圆**（unit circle，以原点为圆心、半径为 1 的圆）里面。
- 上图的回路是 $K=4$、$a=2$，$\dfrac{K}{a}=2$，代进上一题的 $p$：$p=e^{-2T}-2\bigl(1-e^{-2T}\bigr)=e^{-2T}-2+2e^{-2T}=3e^{-2T}-2$。
	$T=0.1$ s 时 $e^{-0.2}=0.8187$，$p=0.46$，正数、小于 1，偏差同号地一路变小，不振荡。
	$T=0.4$ s 时 $e^{-0.8}=0.4493$，$p=-0.65$，每拍变号、慢慢变小，所以来回振荡。
	$T=0.6$ s 时 $e^{-1.2}=0.3012$，$p=-1.10$，在圆外，越振越大。
- 采样率高时，$e^{-aT}\approx1-aT$，所以 $\dfrac{K}{a}\bigl(1-e^{-aT}\bigr)\approx\dfrac{K}{a}\cdot aT=KT$，上一题的 $p\approx1-aT-KT=1-(a+K)T\approx e^{-(a+K)T}$。
	连续控制时偏差按 $e^{-(a+K)t}$ 变，每隔 $T$ 正好乘 $e^{-(a+K)T}$：采样够快时，数字回路和连续回路每拍衰减得一样快。
	$a+K>0$ 时 $e^{-(a+K)T}<1$，所以连续时稳定的回路，采样够快时极点留在单位圆里面；采样率低，滞后大，极点可能被推到圆外。

**准确度。** 采样率高，信号变得快也跟得上。
采样率低，两次采样之间发生的事看不到；采得太慢，快的信号还会被看成慢的信号，这叫**混叠**（aliasing）：
![[D-I 混叠.png]]
两行的灰线是同一条 4 Hz 的正弦，每秒来回 4 次。
- 第一行每秒采 20 次，蓝点看得出原来的波形。
- 第二行每秒只采 5 次：两次采样隔 0.2 s，正弦走了 $4\times0.2=0.8$ 圈，和倒退 0.2 圈采到的点一样；每次差 0.2 圈，5 次差 1 圈，所以蓝点全落在一条 1 Hz 的慢正弦上（红色虚线）。

要看出信号在来回变，每个来回要采到一上一下两个点以上：频率是 $f$ 的正弦来回一次用 $\dfrac{1}{f}$ 秒，这段时间里采多于两次，采样率就要高于 $2\div\dfrac{1}{f}=2f$。
	正好 $2f$ 时，可能每次都采在正弦过零的点上，什么也看不出。
一个信号里常常有几种快慢不同的变化，要按其中最快的那个频率算：采样率要高于信号最高频率的两倍，4 Hz 的信号每秒要采多于 8 次。

**取舍。** 采样率也不是越高越好。
一个周期里，计算机要做完转换、运算、送出三件事；$T$ 越短，留给计算的时间越少，转换器和处理器就要更快、更贵。
所以采样率够用就好：高于信号最高频率的两倍，再满足响应和稳定性的要求即可，不必越高越好。

核对：题目点名的 performance、accuracy、stability 各有一条，每条都写了高、低两边；evaluate 对应最后一条取舍。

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

一个采样周期里，计算机要做完三件事：转换（ADC）、运算（compute）、送出（DAC）：
![[D-I 一个采样周期.png]]
做完三件事剩下的时间空闲（idle）；红色的 delay 是从读数到送出隔了多久。
课件列了四条约束，任选两条：
- **运算时间**（computation time）：三件事要在一个 $T$ 里做完；从读数到送出的 delay 和保持一样让控制信号晚到，隔得越久，离不稳定越近。
- **字长有限**（finite word length）：ADC、DAC 和处理器的数都只有有限位，读到的输出、算出的控制信号、程序里的增益都要取整，带来误差。
- **输出有上限**（actuator saturation）：算出来的控制信号再大，DAC 和电机也只能给到最大值。
- **抗混叠滤波**（anti-aliasing filter）：采样之前要先滤掉太快的信号，防止混叠。

题干写着 this digital controller，指的是同一道大题 (a) 问的系统：被控对象 $\dfrac{5}{s+2}$，零阶保持器，采样周期 $T=0.1$ s。
答案带上 $T=0.1$ s 更贴题。

核对：题目要 two constraints，答案两条，每条有约束的名字和它限制了什么；第二条的 quantization 就是上面"取整"的英文。

> [!success] 考场答案
> - **Computation time**: the ADC conversion, the control calculation and the DAC output must all be **finished within one sampling period** ($T=0.1$ s); any delay reduces the stability margin.
> - **Finite word length (quantization)**: the ADC, the DAC and the processor have a **limited number of bits**, so the measured signal, the control signal and the controller gain are **rounded**, which causes small errors.

> 讲义里的详细版：[[D-I 采样与 z 变换#1.2 换来的好处|换来的好处]]、[[D-I 采样与 z 变换#2.1 采样与保持|采样与保持]]、[[D-I 采样与 z 变换#2.5 采样为什么影响闭环|采样为什么影响闭环]]、[[D-I 采样与 z 变换#2.6 数字控制器的实际约束|数字控制器的实际约束]]、[[D-III 采样周期、增益与稳态误差#1.1 采样快慢各有什么代价|采样快慢各有什么代价]]。

## D2 零阶保持器加被控对象：求 G(z)

2022、2023、2025 三份卷考过，共 26 分，是这一篇分值最高的一类：已知被控对象的传递函数和采样周期 $T$，求计算机看到的传递函数 $G(z)$。
三道题的对象都是 $\dfrac{K}{s+a}$ 的样子，只是 $K$、$a$ 不同（2023 卷的 $a$ 留成字母）。
做这类题要用到：拉普拉斯变换和传递函数、z 变换、卷末的变换表、$G(z)$ 是什么、保持器的传递函数、$G(z)$ 的公式、部分分式。
下面依次讲。

### 拉普拉斯变换与传递函数

这两样在题目 A 的 A4 讲过，这里重说要用的几句。
- **拉普拉斯变换**（Laplace transform）把时间函数 $f(t)$ 变成复数 $s$ 的函数 $F(s)$，定义是 $F(s)=\displaystyle\int_{0}^{\infty}f(t)\,e^{-st}\,\mathrm{d}t$。
	小写字母是时间函数，对应的大写字母是它的变换：$y(t)$ 的变换是 $Y(s)$。
- 初始值为零时，时间函数求一次导，它的变换就乘一个 $s$。
	分部积分：$\displaystyle\int_0^\infty\dot f\,e^{-st}\,\mathrm{d}t=\bigl[f\,e^{-st}\bigr]_0^\infty+s\int_0^\infty f\,e^{-st}\,\mathrm{d}t=sF(s)-f(0)$，$f(0)=0$ 时就是 $sF(s)$。
- **传递函数**（transfer function）是输出的变换除以输入的变换，初始值（输出和它的各阶导数在 $t=0$ 的值）都取零。
	例：对象 $\dfrac{5}{s+2}$ 的输入是 $u$、输出是 $y$，$\dfrac{Y}{U}=\dfrac{5}{s+2}$；交叉相乘得 $(s+2)Y=5U$，即 $sY+2Y=5U$，换回时间就是微分方程 $\dot y+2y=5u$。
- 传递函数的分母是 $s$ 的一次式，叫**一阶**（first-order）。
	三道题的对象都写成 $\dfrac{K}{s+a}$，$K$ 和 $a$ 是常数。
- 方框图里一个方框代表一个传递函数。
	两个方框一个接一个，前一个的输出直接是后一个的输入，叫**串联**（cascade）。
	合起来的传递函数是两个相乘：前一个是 $H_1$、后一个是 $H_2$ 时，$Y_1=H_1U$，$Y_2=H_2Y_1=H_2H_1U$。

还要用到一条（推保持器的传递函数、后面换成 z 变换都靠它）：信号晚 $\tau$ 秒，变换就乘 $e^{-s\tau}$。
来历：晚 $\tau$ 秒的信号是 $f(t-\tau)$，$t<\tau$ 时为零。
把它代进定义（$t<\tau$ 时函数为零，积分从 $\tau$ 开始），再令 $t'=t-\tau$；$e^{-s(t'+\tau)}=e^{-s\tau}e^{-st'}$，$e^{-s\tau}$ 和 $t'$ 无关，提到积分外面：
$$
\int_{\tau}^{\infty}f(t-\tau)\,e^{-st}\,\mathrm{d}t=\int_{0}^{\infty}f(t')\,e^{-s(t'+\tau)}\,\mathrm{d}t'=e^{-s\tau}F(s)
$$

### 一串数的 z 变换

计算机手里的信号是一串数：每隔 $T$ 采一个值，记作 $f(0),f(T),f(2T),\dots$。
把 $kT$ 时刻的值 $f(kT)$ 乘上 $z^{-k}$（$k=0,1,2,\dots$），再全部加起来，就是这串数的 **z 变换**（z-transform）：
$$
F(z)=f(0)+f(T)\,z^{-1}+f(2T)\,z^{-2}+\cdots
$$
![[D-I 标签与系数.png]]
蓝箭头是一个个采样值，下面一行是它们的 z 变换。
在这个式子里，$z^{-k}$ 像一个标签，意思是"第 $k$ 个采样时刻"，前面的系数就是这一刻的值。
$z$ 本身是一个复数变量，也可以代数值进去算。
	这里的 $F(z)$ 是采样值的 z 变换，和拉普拉斯变换 $F(s)$ 不是同一个式子，只是同一个信号用了同一个字母。

从这个定义直接看得出三条：
- **乘 $z^{-1}$ 就是晚一拍。** $f(kT)\,z^{-k}$ 乘 $z^{-1}$ 变成 $f(kT)\,z^{-(k+1)}$：原来标在第 $k$ 个采样时刻的值，改标在第 $k+1$ 个。
	反过来，乘 $z$ 就是早一拍；$t=0$ 的值早一拍会落到 $t=-T$，用的时候要先确认它是 0。
- 两串数逐个相加，z 变换也相加；一串数都乘同一个常数，z 变换也乘这个常数。
- 只在 $t=0$ 有一个 1、以后都是 0 的一串数，z 变换就是 1。

### 卷末的变换表

每份卷的最后一页都附着这张表（Table 1）：
![[真题 卷末变换表 Table 1.png|560]]
同一行的三栏说的是同一个信号：
- $f(t)$：时间函数，只看 $t\ge0$（表头的 causal 指 $t<0$ 时为零）。
- $F(s)$：它的拉普拉斯变换。
- $F(z)$：每隔 $T$ 采一个值（$t=kT$），这串数的 z 变换。

求 $G(z)$ 主要用到其中四行，是原表的第 1、2、3、6 行（下面按内容称呼，比如"$e^{-at}$ 那一行"，考场上照内容去找；2023 卷 $a=0$ 的特殊情形还要用第 4 行）：

| $f(t)$ | $F(s)$ | $F(z)$ | $f(t)$ 是什么 |
| --- | --- | --- | --- |
| $\delta(t)$ | $1$ | $1$ | **冲激**（impulse）：$t=0$ 一个极窄、极高、面积为 1 的脉冲 |
| $\delta(t-kT)$ | $e^{-kTs}$ | $z^{-k}$ | 晚 $kT$ 秒的冲激 |
| $u(t)$ | $\dfrac{1}{s}$ | $\dfrac{z}{z-1}$ | **单位阶跃**（unit step）：$t=0$ 从 0 跳到 1，以后一直是 1（表里的 $u(t)$ 指它，不是控制信号） |
| $e^{-at}$ | $\dfrac{1}{s+a}$ | $\dfrac{z}{z-e^{-aT}}$ | 每过 $T$ 秒乘一次 $e^{-aT}$ |

冲激极窄、极高，按"每隔 $T$ 采一个值"采不出一个确定的数。
所以约定它在 z 变换里代表"$t=0$ 这一拍有一个 1"，它的 $F(z)$ 是 1。
$\delta(t-kT)$ 那一行把两种"晚"连了起来：晚 $kT$ 秒，在 $F(s)$ 栏是乘 $e^{-kTs}$，在 $F(z)$ 栏是乘 $z^{-k}$。
取 $k=1$，$e^{-Ts}$ 和 $z^{-1}$ 都表示晚一拍，所以 **$e^{-Ts}$ 可以直接换成 $z^{-1}$**；两边取倒数，就是 $z=e^{sT}$。

### G(z) 是什么

只看从计算机送出数、到读回输出的这一段：
![[D-II 保持器加被控对象.png]]
- 两个开关是**采样开关**（sampler），每隔 $T$ 合上一下，只放过这一刻的值。
- 左边开关后面的 $r(kT)$ 是计算机每拍送出的数，也就是 D1 回路图里的 $u(kT)$；求 $G(z)$ 时，$r$ 只指送出去的数，不是设定值。
	图上把这串数画成从一个连续信号 $r(t)$ 上采下来的样子。
- 橙色方框 hold 是零阶保持器，绿色方框 plant 是被控对象，传递函数是 $G_1(s)$。
- 右边的开关每隔 $T$ 读一次对象的输出 $y(t)$，得到 $y(kT)$。

计算机只看得到两串数：送出去的 $r(kT)$ 和读回来的 $y(kT)$。
读回来的数的 z 变换，除以送出去的数的 z 变换，叫**采样数据传递函数**（sampled-data transfer function），也叫数字传递函数、discrete-time transfer function：
$$
G(z)=\frac{Y(z)}{R(z)}
$$
上图紫色虚线框里的保持器、对象和右边的采样开关，合起来就用这一个 $G(z)$ 表示；$G(z)$ 只描述读回来的那串数，不管两次采样之间的输出。
保持器和对象都是线性、时不变的：线性是输入相加，输出也相加（题目 A 的 A2 叠加原理）；时不变是输入晚多久，输出也晚多久，形状不变。
	对象的微分方程系数是常数，所以它线性、时不变；保持器只是把每个数保持一个周期，也是。
所以这个比值和送什么数无关：送出的任何一串数，都是一个个"晚 $k$ 拍、乘了 $r(kT)$ 的单个 1"加起来。
	单个 1 引起的读数的 z 变换记作 $H(z)$；晚 $k$ 拍、乘 $r(kT)$ 以后是 $r(kT)\,z^{-k}H(z)$，全部加起来是 $R(z)H(z)$，所以比值总是 $H(z)$。
反过来，读回来的数的 z 变换等于 $G(z)$ 乘送出去的数的 z 变换。

### 保持器的传递函数

保持器的传递函数是 $\dfrac{1-e^{-Ts}}{s}$，题目都会给；来历是下面四步，推 $G(z)$ 的公式时要用到第 3 步"阶跃减去晚 $T$ 秒的阶跃"：
![[D-II 零阶保持器的冲激响应.png]]
1. 只在 $t=0$ 送一个 1，以后都送 0。
	开关只在这一瞬间放过去一个数。
	算的时候把这个数当作一支面积等于它的冲激，这是计算机和连续电路之间的约定写法；这里就是面积为 1 的 $\delta(t)$，变换是 1（表里 $\delta(t)$ 那一行）。
	它就是图中第一行左边的蓝箭头。
2. 保持器把这个 1 保持一拍，输出是高 1、宽 $T$ 的一块（第一行右边）。
3. 这一块等于从 0 开始的单位阶跃（第二行蓝线），减去晚 $T$ 秒的同一个阶跃（红线）。
	阶跃的变换是 $\dfrac{1}{s}$（表里 $u(t)$ 那一行），晚 $T$ 秒的再乘 $e^{-Ts}$，相减得 $\dfrac{1}{s}-\dfrac{e^{-Ts}}{s}=\dfrac{1-e^{-Ts}}{s}$。
4. 传递函数是输出的变换除以输入的变换；输入的变换是 1，所以保持器的传递函数就是 $\dfrac{1-e^{-Ts}}{s}$。

### 求 G(z) 的公式

还是只在 $t=0$ 送一个 1，以后都送 0：
- 比值 $G(z)=\dfrac{Y(z)}{R(z)}$ 和送什么数无关，就用最简单的输入来求。
	送出去的这串数，z 变换是 1，所以读回来的那串数的 z 变换就是 $G(z)$。
- 保持器送给对象的，是"阶跃减去晚 $T$ 秒的阶跃"。
	对象是线性的（微分方程 $\dot y+ay=Ku$ 每一项都是常数乘 $y$、$u$ 或导数），输入相减，输出也相减（题目 A 的 A2 叠加原理）。
	对象的系数不随时间变（时不变）。
	所以晚 $T$ 秒的阶跃激起的，就是晚 $T$ 秒的同一条**阶跃响应**（送进阶跃时的输出）。
	所以对象的输出，是阶跃响应减去晚 $T$ 秒的同一条阶跃响应。
- 阶跃响应的变换，是阶跃的 $\dfrac{1}{s}$ 乘对象 $G_1(s)$，即 $\dfrac{G_1(s)}{s}$。
	这条曲线每隔 $T$ 采一个值，这串数的 z 变换记作 $\mathcal{Z}\left\{\dfrac{G_1(s)}{s}\right\}$。
- 晚 $T$ 秒的那一条，采样值整串晚一拍，z 变换再乘 $z^{-1}$。

记号 $\mathcal{Z}\{F(s)\}$ 的意思是：先找出变换是 $F(s)$ 的时间函数，每隔 $T$ 采一个值，再求这串数的 z 变换。
变换表的一行，从 $F(s)$ 栏读到 $F(z)$ 栏，做的就是这件事。

两串采样值相减，就是读回来的数；它的 z 变换就是 $G(z)$：
$$
\begin{aligned}
G(z)&=\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}-z^{-1}\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}=(1-z^{-1})\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}\\[6pt]
&=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{G_1(s)}{s}\right\}
\end{aligned}
$$
最后一步用的是 $1-z^{-1}=1-\dfrac{1}{z}=\dfrac{z-1}{z}$。

以 $\dfrac{6}{s+3}$、$T=0.2$ s 为例，看这三条曲线：
![[D-II 一拍方波激起的响应.png]]
- 左图：保持器送给对象的一块，高 1、宽 $T$。
- 中图：蓝线是对象的阶跃响应，红线是晚 $T$ 秒的同一条；红点就是蓝点整串右移一格，所以 z 变换乘 $z^{-1}$。
- 右图：绿线是中图的蓝线减红线，就是对象的输出；黑点是计算机读回来的数 0、0.902、0.495、0.272……，这串数的 z 变换就是 $G(z)$。
	$\dfrac{6}{s+3}$ 的阶跃响应是 $2(1-e^{-3t})$：$t=0.2$ s 读到 $2(1-e^{-0.6})=0.902$；$t=0.4$ s 读到 $2(1-e^{-1.2})-2(1-e^{-0.6})=2(e^{-0.6}-e^{-1.2})=0.495$；以后每拍乘 $e^{-0.6}=0.549$，得 0.272。

考场答案的写法是直接从"保持器乘对象"出发，结果相同：
![[答案 D 保持器加被控对象的拆法.png]]
- 上排：采样开关后面串联保持器 $(1-e^{-Ts})\cdot\dfrac{1}{s}$ 和对象 $G_1(s)$；$R$ 是送进来的那串数的变换，$C$ 是对象输出的变换（对象的输出就是上面的 $y$）。
- 左下（橙色）：$1-e^{-Ts}$ 只含"晚一拍"，$e^{-Ts}$ 直接换成 $z^{-1}$，得 $1-z^{-1}=\dfrac{z-1}{z}$。
- 右下（绿色）：剩下的 $\dfrac{1}{s}$ 和 $G_1(s)$ 合成 $\dfrac{G_1(s)}{s}$，先拆成几个简单分式相加（部分分式，partial fractions），再查 Table 1，得 $\mathcal{Z}\left\{\dfrac{G_1(s)}{s}\right\}$。
- 两半相乘，就是 $G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{G_1(s)}{s}\right\}$。

> [!warning] 花括号里的 s 不能换成 z
> 误：把 $\dfrac{G_1(s)}{s}$ 里的 $s$ 直接换成 $z$ 的式子。
> 正：能直接换的只有表示"晚一拍"的 $e^{-Ts}$：它乘在外面，只是把整串采样值往后挪一拍。
> 花括号里的式子要先求出时间函数、再采样，不能拿 $z=e^{sT}$ 去换。
> 例如 $\dfrac{1}{s}$ 的采样值是 1、1、1……，z 变换是 $\dfrac{z}{z-1}$。
> 由 $z=e^{sT}$ 取对数得 $sT=\ln z$，$s=\dfrac{\ln z}{T}$；代进 $\dfrac{1}{s}$，却得到 $\dfrac{T}{\ln z}$，两者不同。
> 所以花括号里的式子要先拆开，再逐项在表里从 $F(s)$ 栏读到 $F(z)$ 栏。

### 拆成部分分式：遮盖法

$\dfrac{G_1(s)}{s}$ 一般不在表里，要先拆成表里有的几项相加，这叫**部分分式**（partial fractions，题目 A 的 A4 用过）。
三道题拆的都是 $\dfrac{K}{s(s+a)}$，设
$$
\frac{K}{s(s+a)}=\frac{A}{s}+\frac{B}{s+a}
$$
- 求 $A$：两边乘 $s$，得 $\dfrac{K}{s+a}=A+\dfrac{B\,s}{s+a}$；代入 $s=0$，$B$ 那一项是零，所以 $A=\dfrac{K}{a}$。
- 求 $B$：两边乘 $s+a$，得 $\dfrac{K}{s}=\dfrac{A\,(s+a)}{s}+B$；代入 $s=-a$，$A$ 那一项是零，所以 $B=-\dfrac{K}{a}$。

这两步可以简写成**遮盖法**（cover-up method）：求哪个系数，就在左边遮住它的分母，剩下的部分代入让这个分母等于零的 $s$。
拆开以后，各项分别查表再相加：z 变换可以逐项相加，常数可以提到外面。

所以求 $G(z)$ 分五步：**相乘**（保持器乘对象）、**提出**（$1-e^{-Ts}$ 换成 $\dfrac{z-1}{z}$ 提到外面）、**拆开**、**查表**、**合并**（乘回 $\dfrac{z-1}{z}$，约分、通分）；给了 $T$ 的数值，再加第 6 步代入。

### 2025 卷 Q4(a)：对象 5/(s+2)，T = 0.1 s（12 分）

> A continuous-time system is described by the transfer function:
> $$
> G_P(s)=\frac{5}{s+2}
> $$
> Using a Zero-Order Hold (ZOH) with a sampling period $T=0.1$ s, derive the discrete-time transfer function $G(z)$.
> Note that the transfer function of a ZOH is $(1-e^{-Ts})/s$. [12]

卷面上的 Figure Q4a：
![[真题 2025 卷 Figure Q4a.png]]
$R(s)$ 是输入，带叉的圆圈是求和点，开关旁的 $T$ 是采样周期，z.o.h 是零阶保持器，$G_P(s)$ 是对象，$C(s)$ 是输出。
	进求和点的是连续信号 $r(t)$，图上写成它的变换 $R(s)$。
	开关把 $r(t)$ 采成一串数，就是 $G(z)$ 定义里送出去的那串数。
求和点只有 $R$ 一条线进来，没有画反馈线，所以这一问求的是从开关到输出这一段的 $G(z)$；输出 $C$ 按每隔 $T$ 读一次来算，和 $G(z)$ 的定义一样。
12 分给的是推导，每一步都要写出结果。

**第 1 步，相乘。** 保持器和对象之间没有采样开关，是串联，传递函数相乘：
$$
\frac{1-e^{-Ts}}{s}\cdot\frac{5}{s+2}=(1-e^{-Ts})\cdot\frac{5}{s\,(s+2)}
$$
保持器分母里的 $s$ 归到了对象那边，这个 $s$ 最容易漏。

**第 2 步，提出。** $1-e^{-Ts}$ 换成 $\dfrac{z-1}{z}$，剩下的放进花括号：
$$
G(z)=\frac{z-1}{z}\,\mathcal{Z}\left\{\frac{5}{s\,(s+2)}\right\}
$$

**第 3 步，拆开。** 设 $\dfrac{5}{s(s+2)}=\dfrac{A}{s}+\dfrac{B}{s+2}$，用遮盖法：
- 求 $A$：遮住左边分母里的 $s$，剩下 $\dfrac{5}{s+2}$，代入 $s=0$，$A=\dfrac{5}{0+2}=2.5$。
- 求 $B$：遮住 $s+2$，剩下 $\dfrac{5}{s}$，代入 $s=-2$，$B=\dfrac{5}{-2}=-2.5$。

所以 $\dfrac{5}{s(s+2)}=\dfrac{2.5}{s}-\dfrac{2.5}{s+2}$。

**第 4 步，查表。** $u(t)$ 那一行（原表第 3 行）$\dfrac{1}{s}\to\dfrac{z}{z-1}$；$e^{-at}$ 那一行（原表第 6 行）取 $a=2$，$\dfrac{1}{s+2}\to\dfrac{z}{z-e^{-2T}}$；两项都有 2.5，提到外面：
$$
\mathcal{Z}\left\{\frac{5}{s\,(s+2)}\right\}=2.5\left(\frac{z}{z-1}-\frac{z}{z-e^{-2T}}\right)
$$

**第 5 步，合并。** 乘 $\dfrac{z-1}{z}$：第一项 $\dfrac{z-1}{z}\cdot\dfrac{z}{z-1}=1$，第二项约掉 $z$，剩 $\dfrac{z-1}{z-e^{-2T}}$。
再把 1 写成 $\dfrac{z-e^{-2T}}{z-e^{-2T}}$，通分：
$$
G(z)=2.5\left(1-\frac{z-1}{z-e^{-2T}}\right)=2.5\cdot\frac{(z-e^{-2T})-(z-1)}{z-e^{-2T}}=\frac{2.5\,(1-e^{-2T})}{z-e^{-2T}}
$$
分子去括号：$(z-e^{-2T})-(z-1)=z-e^{-2T}-z+1=1-e^{-2T}$，两个 $z$ 抵消，只剩常数。

**第 6 步，代入 $T=0.1$ s。** $e^{-2T}=e^{-0.2}=0.818731$，$1-0.818731=0.181269$，$2.5\times0.181269=0.453173$。
都取四位小数：$G(z)=\dfrac{0.4532}{z-0.8187}$。

**核对一：一直送 1，对象最后停住的输出，和 $G(z)$ 算出的最后停住的数应当相同。**
读回来的数就是对象的输出，所以两者必须一样：
- 对象这边：一直送 1，保持器送给对象的就是一直为 1 的信号。
	对象 $\dfrac{5}{s+2}$ 就是 $\dot y+2y=5u$（$u$ 是送给对象的信号）；它是稳定的（不加输入时 $\dot y=-2y$，$y$ 按 $e^{-2t}$ 衰减），停住时 $\dot y=0$，$u=1$，所以 $2y=5$，$y=2.5$，正是对象代入 $s=0$ 的值 $G_P(0)$。
- $G(z)$ 这边：由 $G(z)=\dfrac{Y}{R}$ 得 $(z-0.8187)\,Y=0.4532\,R$，即 $zY-0.8187\,Y=0.4532\,R$。
	乘 $z$ 是早一拍：$zY(z)=y(T)+y(2T)z^{-1}+\cdots$，$z^{-k}$ 前是 $y\big((k+1)T\big)$（一开始对象静止，$y(0)=0$，早一拍不会多出一项）。
	两边同一个 $z^{-k}$ 前的系数相等，所以上面的等式说的是每一拍都有 $y\big((k+1)T\big)-0.8187\,y(kT)=0.4532\,r(kT)$。
	这条递推里输出每拍乘 0.8187，这个倍数就是 $G(z)$ 的极点；它小于 1，这串数会停住；停住时每拍的输出都是同一个数 $c$，$r$ 一直是 1：$(1-0.8187)\,c=0.1813\,c=0.4532$，$c\approx2.5$，正是把 $z=1$ 代进 $G(z)$ 的值 $G(1)$。
- 两个数都是 2.5，对上了。

第 1 步要是漏了保持器的 $\dfrac{1}{s}$，花括号里就是 $\dfrac{5}{s+2}$，查表是 $\dfrac{5z}{z-e^{-2T}}$；乘 $\dfrac{z-1}{z}$、约掉 $z$，得 $\dfrac{5\,(z-1)}{z-0.8187}$，代入 $z=1$ 是 0，不等于 2.5，马上就能发现。

**核对二：拿对象的极点代进 $z=e^{sT}$，和 $G(z)$ 的极点比。**
对象（连续系统）的极点，是让它的分母 $s+2$ 等于零的 $s=-2$（题目 A 的 A4 的定义）；代进 $z=e^{sT}$，得 $e^{-2\times0.1}=0.8187$。
$G(z)$ 的分母 $z-0.8187$ 等于零，极点也是 0.8187，对得上。
	原因：$G(z)$ 的分母来自 $\dfrac{1}{s+2}$ 那一项，它的采样值每拍乘一次 $e^{-2T}$；另一项 $\dfrac{z}{z-1}$ 的分母 $z-1$ 被 $\dfrac{z-1}{z}$ 约掉了。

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
> **Check**: $G(1)=\frac{0.4532}{1-0.8187}\approx2.5=G_P(0)$, so a constant input gives the same final output as the continuous plant; the pole of $G(z)$, $z=e^{-2T}=0.8187$, is the plant pole $s=-2$ mapped by $z=e^{sT}$.

### 2022 卷 Q4(a)(i)：对象 1/(s+1)（6 分）

> Consider the digital system shown in Figure Q4a.
> $$
> Z.O.H.=\frac{(1-e^{-Ts})}{s}
> $$
> (i) For the cascade system of Z.O.H and $(s+1)^{-1}$, find the sampled-data transfer function, $G(z)$.
> Make sure that you show intermediate steps. [6]

卷面上的 Figure Q4a：
![[真题 2022 卷 Figure Q4a.png]]
这张图画了反馈线：输出 $C$ 从右边绕回求和点，前面是减号。
(i) 只问保持器和 $(s+1)^{-1}$ 串成的这一段（cascade system），反馈不参与；输出 $C$ 按每隔 $T$ 读一次来算。
$(s+1)^{-1}$ 就是 $\dfrac{1}{s+1}$。
题目没有给 $T$ 的数值，答案里留着 $T$。
题目要求写出中间步骤（show intermediate steps），所以 $A$、$B$ 怎样求出来也要写。

照五步做：
1. **相乘：** 保持器和对象之间没有采样开关，是串联，传递函数相乘：$\dfrac{1-e^{-Ts}}{s}\cdot\dfrac{1}{s+1}=(1-e^{-Ts})\cdot\dfrac{1}{s(s+1)}$。
2. **提出：** $e^{-Ts}$ 换成 $z^{-1}$，$1-z^{-1}=\dfrac{z-1}{z}$，剩下的放进花括号：$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{1}{s(s+1)}\right\}$。
3. **拆开：** 设 $\dfrac{1}{s(s+1)}=\dfrac{A}{s}+\dfrac{B}{s+1}$。遮住 $s$、代入 $s=0$，$A=\dfrac{1}{0+1}=1$；遮住 $s+1$、代入 $s=-1$，$B=\dfrac{1}{-1}=-1$。
	所以 $\dfrac{1}{s(s+1)}=\dfrac{1}{s}-\dfrac{1}{s+1}$。
4. **查表：** $u(t)$ 那一行 $\dfrac{1}{s}\to\dfrac{z}{z-1}$；$e^{-at}$ 那一行（原表第 6 行）取 $a=1$，$\dfrac{1}{s+1}\to\dfrac{z}{z-e^{-T}}$；得 $\dfrac{z}{z-1}-\dfrac{z}{z-e^{-T}}$。
5. **合并：** 乘 $\dfrac{z-1}{z}$：第一项约成 1，第二项约掉 $z$，得 $1-\dfrac{z-1}{z-e^{-T}}$。
	把 1 写成 $\dfrac{z-e^{-T}}{z-e^{-T}}$ 通分，分子是 $(z-e^{-T})-(z-1)=z-e^{-T}-z+1=1-e^{-T}$。
	所以 $G(z)=\dfrac{1-e^{-T}}{z-e^{-T}}$。

核对，办法同 2025 卷那题，比停住的值和极点：
- 一直送 1：对象 $\dfrac{1}{s+1}$ 就是 $\dot y+y=u$，停住时 $\dot y=0$、$u=1$，所以 $y=1$，就是 $G_1(0)=\dfrac{1}{0+1}=1$。
	$T>0$ 时极点 $e^{-T}<1$，$G(z)$ 的读数会停住，停在把 $z=1$ 代进去的值 $\dfrac{1-e^{-T}}{1-e^{-T}}=1$，相等。
- 极点：对象的极点是让 $s+1=0$ 的 $s=-1$，代进 $z=e^{sT}$ 得 $e^{-T}$，正是 $G(z)$ 分母 $z-e^{-T}$ 的根。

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

$a$ 和 $T$ 都没有数值，全程带着字母做，还是五步：
1. **相乘：** $\dfrac{1-e^{-Ts}}{s}\cdot\dfrac{2}{s+a}=(1-e^{-Ts})\cdot\dfrac{2}{s(s+a)}$。
2. **提出：** $e^{-Ts}$ 换成 $z^{-1}$，$1-z^{-1}=\dfrac{z-1}{z}$，剩下的放进花括号：$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{2}{s(s+a)}\right\}$。
	题目把对象记作 $G(s)$；这里的 $G(z)$ 是保持器加对象的采样数据传递函数，不是把 $G(s)$ 里的 $s$ 换掉。
3. **拆开：** 设 $\dfrac{2}{s(s+a)}=\dfrac{A}{s}+\dfrac{B}{s+a}$。
	遮住 $s$、代入 $s=0$，$A=\dfrac{2}{0+a}=\dfrac{2}{a}$；遮住 $s+a$、代入 $s=-a$，$B=\dfrac{2}{-a}=-\dfrac{2}{a}$。
	这里要求 $a\neq0$：$a=0$ 时 $A$ 的分母是零，对象变成 $\dfrac{2}{s}$，花括号里是 $\dfrac{2}{s^{2}}$，不用拆。
	这时直接查原表第 4 行 $\dfrac{1}{s^{2}}\to\dfrac{Tz}{(z-1)^{2}}$，再乘 $\dfrac{z-1}{z}$，得 $G(z)=\dfrac{2T}{z-1}$。
	回到 $a\neq0$：两个系数只差一个负号，把 $\dfrac{2}{a}$ 提到外面：$\dfrac{2}{s(s+a)}=\dfrac{2}{a}\left(\dfrac{1}{s}-\dfrac{1}{s+a}\right)$。
4. **查表：** $u(t)$ 那一行 $\dfrac{1}{s}\to\dfrac{z}{z-1}$，$e^{-at}$ 那一行 $\dfrac{1}{s+a}\to\dfrac{z}{z-e^{-aT}}$，常数 $\dfrac{2}{a}$ 留在外面：$\mathcal{Z}\left\{\dfrac{2}{s(s+a)}\right\}=\dfrac{2}{a}\left(\dfrac{z}{z-1}-\dfrac{z}{z-e^{-aT}}\right)$。
5. **合并：** 乘 $\dfrac{z-1}{z}$：第一项约成 1，第二项约掉 $z$，得 $\dfrac{2}{a}\left(1-\dfrac{z-1}{z-e^{-aT}}\right)$。
	通分（公分母是 $z-e^{-aT}$，1 写成 $\dfrac{z-e^{-aT}}{z-e^{-aT}}$），分子是 $(z-e^{-aT})-(z-1)=z-e^{-aT}-z+1=1-e^{-aT}$。
	所以 $G(z)=\dfrac{2}{a}\cdot\dfrac{1-e^{-aT}}{z-e^{-aT}}$，最容易漏的是前面的 $\dfrac{2}{a}$。

核对，取 $a>0$：对象 $\dot y+ay=2u$ 不加输入时 $y$ 按 $e^{-at}$ 衰减，对象稳定，输出才会停住。
- 一直送 1：对象停住时 $\dot y=0$、$u=1$，所以 $ay=2$，$y=\dfrac{2}{a}$，就是对象代入 $s=0$ 的值。
	$G(z)$ 停在把 $z=1$ 代进去的值（2025 卷核对一推过：停住时每拍的输出相同）：$\dfrac{2}{a}\cdot\dfrac{1-e^{-aT}}{1-e^{-aT}}=\dfrac{2}{a}$，相等。
- 极点：对象的极点是让分母 $s+a$ 等于零的 $s=-a$，代进 $z=e^{sT}$ 得 $e^{-aT}$，正是 $G(z)$ 分母的根。

把对象和结果里的 2 都换成 $K$，就得到 $\dfrac{K}{s+a}$（$a\neq0$）这类一阶对象的通式：
$$
\frac{K}{s+a}\quad\longrightarrow\quad\frac{K}{a}\cdot\frac{1-e^{-aT}}{z-e^{-aT}}
$$
箭头的意思是：对象 $\dfrac{K}{s+a}$ 加上零阶保持器以后，$G(z)$ 是右边的式子。
前两题都对得上：2025 卷 $K=5$、$a=2$，$\dfrac{K}{a}=2.5$，得 $\dfrac{2.5\,(1-e^{-2T})}{z-e^{-2T}}$，和那题的结果一样；2022 卷 $K=1$、$a=1$，得 $\dfrac{1-e^{-T}}{z-e^{-T}}$，也一样。
通式只用来核对；题目写 derive，五步都要写出来。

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
和 2022 卷的图一样，输出 $C$ 绕回求和点相减；(i)(ii) 只求零阶保持器和 $G_1(s)$ 这一段，反馈不参与，输出按每隔 $T$ 读一次来算。

题目给的 $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$ 已经乘好了保持器：它正是保持器 $\dfrac{1-e^{-Ts}}{s}$ 乘 $\dfrac{4}{s+2}$。
所以对象是 $G_1(s)=\dfrac{4}{s+2}$，第 1 步（相乘）已经做完，从第 2 步（提出）做起，不要再乘一次保持器。
	这几道题里字母 $G$ 的用法不同：2023 卷的 $G(s)$ 是对象，2025 卷的对象叫 $G_P(s)$，这里的 $G(s)$ 是保持器乘对象。
	所以每题先看清给的式子里有没有 $1-e^{-Ts}$：有，保持器就已经乘好了。

**(i)** 从第 2 步做到第 5 步：
2. **提出：** $e^{-Ts}$ 换成 $z^{-1}$，$1-z^{-1}=\dfrac{z-1}{z}$，剩下的放进花括号：$G(z)=\dfrac{z-1}{z}\,\mathcal{Z}\left\{\dfrac{4}{s(s+2)}\right\}$。
3. **拆开：** 设 $\dfrac{4}{s(s+2)}=\dfrac{A}{s}+\dfrac{B}{s+2}$。遮住 $s$、代入 $s=0$，$A=\dfrac{4}{0+2}=2$；遮住 $s+2$、代入 $s=-2$，$B=\dfrac{4}{-2}=-2$。
	所以 $\dfrac{4}{s(s+2)}=\dfrac{2}{s}-\dfrac{2}{s+2}$。
4. **查表：** $u(t)$ 那一行 $\dfrac{1}{s}\to\dfrac{z}{z-1}$，加上 $e^{-at}$ 那一行（原表第 6 行）$\dfrac{1}{s+a}\to\dfrac{z}{z-e^{-aT}}$ 取 $a=2$，公因子 2 提到外面，得 $2\left(\dfrac{z}{z-1}-\dfrac{z}{z-e^{-2T}}\right)$。
5. **合并：** 乘 $\dfrac{z-1}{z}$：第一项约成 1，第二项约掉 $z$，得 $2\left(1-\dfrac{z-1}{z-e^{-2T}}\right)$。
	通分（公分母是 $z-e^{-2T}$，1 写成 $\dfrac{z-e^{-2T}}{z-e^{-2T}}$），分子是 $(z-e^{-2T})-(z-1)=z-e^{-2T}-z+1=1-e^{-2T}$。
	所以 $G(z)=\dfrac{2\,(1-e^{-2T})}{z-e^{-2T}}$。

**(ii)** 代入 $T=0.4$ s：$2T=0.8$，$e^{-2T}=e^{-0.8}=0.449329$，$1-0.449329=0.550671$，分子是 $2\times0.550671=1.101342$。
取四位有效数字，$G(z)=\dfrac{1.101}{z-0.4493}$。

核对，办法同 2025 卷那题，比停住的值和极点：
- 一直送 1：对象 $\dot y+2y=4u$ 停住时 $\dot y=0$、$u=1$，所以 $2y=4$，$y=2$，就是 $G_1(0)=\dfrac{4}{0+2}=2$；$G(z)$ 停在把 $z=1$ 代进去的值 $\dfrac{1.101342}{1-0.449329}=2$，相等。
- 极点：对象的极点是让 $s+2=0$ 的 $s=-2$，代进 $z=e^{sT}$，$e^{-2\times0.4}=e^{-0.8}=0.4493$，正是 $G(z)$ 分母的根。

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

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#2.1 公式与五个步骤|公式与五个步骤]]、[[D-II 数字传递函数与稳定性#2.2 例：一阶对象|例：一阶对象]]、[[D-II 数字传递函数与稳定性#2.3 算完核对两处|算完核对两处]]。

## D3 幂级数法求采样时间函数

2022 卷考过 1 问，6 分：已知 $G(z)$，求只在 $t=0$ 送进一个 1 时，每个采样时刻读回来的输出。
Tutorial D 也有一问同样的题。

### 把 G(z) 展开，系数就是每一刻的值

D2 讲过：$G(z)$ 是保持器加对象这一段，读回来的数的 z 变换等于 $G(z)$ 乘送出去的数的 z 变换。
只在 $t=0$ 送一个 1、以后都送 0，送出去的这串数 z 变换是 1，所以读回来的那串数的 z 变换就等于 $G(z)$。
读回来的那串数的 z 变换是 $y(0)+y(T)\,z^{-1}+y(2T)\,z^{-2}+\cdots$。
所以把 $G(z)$ 写成 $z^{-1}$、$z^{-2}$……的项相加以后，$z^{-k}$ 前面的系数就是 $t=kT$ 时读回来的值。

$G(z)$ 写成分式，看不出每一刻的值。
把分式化成按 $z^{-1}$ 的幂次一项一项排下去的和，就能一个一个读出来，这叫**幂级数法**（power series method）。
	按幂次排下去的无穷多项之和，叫幂级数（power series）。

化的办法是**长除**（long division），做法像多项式除法。
普通的多项式除法，余式的次数低于除式时就停；这里不停，一直除下去，商里出现 $z^{-1}$、$z^{-2}$……的项。
被除的式子叫被除数，第一轮的被除数是 $G(z)$ 的分子；除式是 $G(z)$ 的分母，这类题的分母都以 $z$ 开头，如 $z-0.607$。
每一轮做三件事：
1. 被除数的第一项除以分母的第一项 $z$，得到商的一项。
2. 商的这一项乘整个分母。
3. 被除数减去这个乘积，剩下的就是下一轮的被除数。

商一项一项写下来，就是展开式。
	每一轮做完，都有"已得的商 × 分母 + 余下的被除数 = 原来的分子"。
	两边除以分母：$G(z)$ = 已得的商 + 余下的被除数 ÷ 分母。
	余下的被除数是 $c\,z^{-k}$ 这样一项，除以以 $z$ 开头的分母，得到的从 $z^{-(k+1)}$ 起，只影响后面的项；所以已得的商就是 $G(z)$ 展开式的前几项。

### 写成采样时间函数

读出来的数，最后要写成时间的函数，叫**采样时间函数**（sampled-time function）：
$$
g^{*}(t)=g(0)\,\delta(t)+g(T)\,\delta(t-T)+g(2T)\,\delta(t-2T)+\cdots
$$
- $g(kT)$ 是第 $k$ 个采样时刻读回来的值，也就是 $z^{-k}$ 前面的系数；$g$ 右上角的星号表示这是采样以后的信号。
- $\delta(t-kT)$ 是 $kT$ 时刻的一支冲激（D2 变换表里 $\delta(t-kT)$ 那一行）；乘上 $g(kT)$，冲激的面积就是 $g(kT)$，代表这一刻读到的值是 $g(kT)$（D2 讲过的约定：一个数写成面积等于它的冲激）。
- 变换表里 $\delta(t-kT)$ 那一行，$z^{-k}$ 和 $\delta(t-kT)$ 是同一个信号；z 变换又可以逐项相加、常数可以提出，所以把展开式里的 $z^{-k}$ 逐项换成 $\delta(t-kT)$ 就行。

### 2022 卷 Q4(a)(ii)：T = 0.5 s 的长除（6 分）

> Consider the digital system shown in Figure Q4a.
> (ii) Find the sampled-time function of $G(z)$, when the sample time $T$ is 0.5 s, using the power series method. [6]

卷面上的 Figure Q4a 还是这一张，$G(z)$ 指保持器和 $\dfrac{1}{s+1}$ 这一段：
![[真题 2022 卷 Figure Q4a.png]]

**第 1 步，代入数值。** (i) 问求出 $G(z)=\dfrac{1-e^{-T}}{z-e^{-T}}$（D2 的 2022 卷 Q4(a)(i)）。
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

每一轮里，商的这一项乘分母的 $z$，正好消掉被除数。
商的这一项乘分母的 $-0.607$，得到一个负的项；被除数减去这个负的项，留下的正好是商的这一项乘 0.607，成为下一轮的被除数。
所以下一项的系数总是上一项乘 0.607：$g(2T)=0.393\times0.607$，$g(3T)=0.393\times0.607^{2}$……通式是 $g(kT)=0.393\times0.607^{\,k-1}$（$k\ge1$）。

**第 3 步，读数。** $T=0.5$ s，$z^{-k}$ 对应 $t=0.5k$ 秒。
$z^{-1}$ 前面是 0.393，所以 $t=0.5$ s 时是 0.393；$z^{-2}$ 前面是 0.239，所以 $t=1$ s 时是 0.239；后面依此类推。
展开式里没有不带 $z$ 的项，所以 $g(0)=0$。

**第 4 步，写成时间函数。** 把 $z^{-k}$ 换成 $\delta(t-0.5k)$：
$$
\begin{aligned}
g^{*}(t)={}&0.393\,\delta(t-0.5)+0.239\,\delta(t-1)+0.145\,\delta(t-1.5)\\
&+0.088\,\delta(t-2)+0.053\,\delta(t-2.5)+\cdots
\end{aligned}
$$
冲激的位置是 $0.5k$ 秒，不是 $k$ 秒。
写出前五项，再写通式，后面的每一项就都确定了。

**核对：拿对象输出在 $t=0.5k$ 秒的值，和长除的系数比。**
![[答案 D 2022 卷 Q4a 采样时间函数.png]]
左图是保持器送给对象的信号：1 保持了 0.5 s。
右图的绿线是对象的输出 $c(t)$，蓝点是每 0.5 s 读一次的值。
- $0\le t\le0.5$ s：对象收到的是 1，和单位阶跃一样（0.5 s 以后才不同）。
	输出只取决于已经收到的输入，所以这一段的输出就是阶跃响应，拉普拉斯变换是 $\dfrac{1}{s}\cdot\dfrac{1}{s+1}$。
	遮盖法：遮住 $s$ 代入 $s=0$ 得 1，遮住 $s+1$ 代入 $s=-1$ 得 $-1$，即 $\dfrac{1}{s}-\dfrac{1}{s+1}$。
	查变换表的 $f(t)$ 栏：$\dfrac{1}{s}\to1$，$\dfrac{1}{s+a}\to e^{-at}$ 取 $a=1$，所以 $c(t)=1-e^{-t}$。
	$t=0.5$ s 时 $c=1-e^{-0.5}=0.393$，和 $g(T)$ 一样。
- $t>0.5$ s：输入变回 0。对象 $\dfrac{1}{s+1}$ 就是 $\dot c+c=u$（这里 $u$ 是送给对象的信号），这时 $\dot c=-c$，$c$ 按 $e^{-t}$ 衰减。
	输出不会跳（变化率 $\dot c$ 有限，$c$ 只能连续变），从 0.393 接着走：$c=0.393\,e^{-(t-0.5)}$，每过 0.5 s 乘一次 $e^{-0.5}=0.607$。
	所以 $t=1$ s 时输出是 $0.393\times0.607=0.239$，$t=1.5$ s 时是 $0.239\times0.607=0.145$，和长除的系数一样。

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

(ii) 的结果是 $G(z)=\dfrac{1.101}{z-0.4493}$（D2 的 Tutorial D Q1(b)），还是每一轮除以 $z$、乘分母、相减：
- 第一轮：商 $1.101z^{-1}$；乘分母得 $1.101-0.495z^{-1}$（$1.101\times0.4493=0.4947$）；相减剩 $0.495z^{-1}$。
- 第二轮：商 $0.495z^{-2}$；乘分母得 $0.495z^{-1}-0.222z^{-2}$（$0.495\times0.4493=0.2224$）；相减剩 $0.222z^{-2}$。
- 第三轮：商 $0.222z^{-3}$；乘分母得 $0.222z^{-2}-0.100z^{-3}$（$0.222\times0.4493=0.0997$）；相减剩 $0.100z^{-3}$。
- 第四轮：商 $0.100z^{-4}$；乘分母得 $0.100z^{-3}-0.045z^{-4}$（$0.100\times0.4493=0.0449$）；相减剩 $0.045z^{-4}$。
- 第五轮：商 $0.045z^{-5}$。

每个系数都是上一个乘 0.4493，通式是 $g(kT)=1.101\times0.4493^{\,k-1}$（$k\ge1$）；没有不带 $z$ 的项，$g(0)=0$。
$T=0.4$ s，$z^{-k}$ 换成 $\delta(t-0.4k)$，冲激的位置是 0.4、0.8、1.2、1.6、2.0 s：
$$
\begin{aligned}
g^{*}(t)={}&1.101\,\delta(t-0.4)+0.495\,\delta(t-0.8)+0.222\,\delta(t-1.2)\\
&+0.100\,\delta(t-1.6)+0.045\,\delta(t-2)+\cdots
\end{aligned}
$$

核对：拿对象输出在 $t=0.4k$ 秒的值，和长除的系数比。对象是 $\dfrac{4}{s+2}$（D2 那题由题给的 $G(s)$ 读出来的 $G_1(s)$）。
- $0\le t\le0.4$ s：对象收到 1，和单位阶跃一样；输出只取决于已经收到的输入，所以这一段是阶跃响应，拉普拉斯变换是 $\dfrac{1}{s}\cdot\dfrac{4}{s+2}=\dfrac{4}{s(s+2)}$。
	遮盖法：$A=\dfrac{4}{0+2}=2$，$B=\dfrac{4}{-2}=-2$，所以是 $\dfrac{2}{s}-\dfrac{2}{s+2}$。
	查表（$\dfrac{1}{s}\to1$，$\dfrac{1}{s+a}\to e^{-at}$ 取 $a=2$）变回时间是 $2-2e^{-2t}=2(1-e^{-2t})$。
	$t=0.4$ s 时 $e^{-2\times0.4}=e^{-0.8}=0.4493$，输出是 $2\times(1-0.4493)=1.101$，和第一个系数一样。
- 以后输入是 0：对象 $\dfrac{4}{s+2}$ 就是 $\dot c+2c=4u$（$c$ 是对象的输出，$u$ 是送给它的信号），这时 $\dot c+2c=0$。
	输出不会跳，从 1.101 接着走：$c=1.101\,e^{-2(t-0.4)}$，每过 0.4 s 乘一次 $e^{-0.8}=0.4493$，和后面的系数一样。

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

### 接上单位负反馈

D1 讲过闭环：把输出送回来，和设定值（希望输出达到的值）相减，差叫**误差**（error），再用误差去控制被控对象。
输出原样送回来相减，送回来的路上没有方框，叫**单位负反馈**（unity negative feedback）。
下面是 2025 卷 Q4(c) 的回路，图上的 $K_P=2$ 是那一问给的数，$G(z)$ 是 D2 求出的 $\dfrac{0.4532}{z-0.8187}$：
![[答案 D 2025 卷 Q4c 闭环方框图.png]]
- $R(z)$、$E(z)$、$C(z)$ 分别是设定值、误差、输出那三串数的 z 变换，下面简写成 $R$、$E$、$C$。
	D2 求 $G(z)$ 时，$R$ 指送进 $G(z)$ 的那串数；这里 $R$ 是设定值，送进 $G(z)$ 的是 $K_P$ 乘误差。
- $\Sigma$ 是求和点：$R$ 进来是加，从右边绕回来的 $C$ 是减。
- $K_P$ 是**比例增益**（proportional gain）：误差先乘它，再送进 $G(z)$。

照着图写两句：
- 求和点：$E=R-C$。
- 前向的路（图上从误差 $E$ 到输出 $C$ 的那一段）：误差先乘 $K_P$，得到送进 $G(z)$ 的那串数 $K_PE$；D2 讲过，读回来的数的 z 变换等于 $G(z)$ 乘送进去的数的 z 变换，所以 $C=G\cdot K_PE=K_PG\,E$。

第一句代进第二句：$C=K_PG\,(R-C)=K_PG\,R-K_PG\,C$。
含 $C$ 的移到左边：$C+K_PG\,C=K_PG\,R$，即 $C\,(1+K_PG)=K_PG\,R$。
两边除以 $R$ 和 $1+K_PG$，得到**闭环传递函数**（closed-loop transfer function），记作 $G_{cl}(z)$，cl 是 closed loop：
$$
G_{cl}(z)=\frac{C(z)}{R(z)}=\frac{K_PG(z)}{1+K_PG(z)}
$$
题目 A 的 A7 里连续系统的负反馈公式是 $\dfrac{G}{1+GH}$；这里回来的路上没有方框（$H=1$），前向是 $K_PG$，形式一样，只是换成了 z 变换。
没有比例增益时，$K_P=1$。
没接反馈的 $G(z)$ 叫**开环传递函数**（open-loop transfer function）。
	有比例增益时，也有书把 $K_PG(z)$ 叫开环传递函数；下面说的"开环的分子、分母"指 $G(z)$ 的。

$G(z)$ 自己也是分式，代进去会分式套分式。
设开环 $G(z)=\dfrac{N}{D}$，$N$ 是分子，$D$ 是分母；分子、分母同乘 $D$：
$$
G_{cl}=\frac{K_P\,N/D}{1+K_P\,N/D}=\frac{K_P\,N}{D+K_P\,N}
$$
分子乘 $D$ 得 $K_PN$；分母乘开，$\left(1+\dfrac{K_PN}{D}\right)D=D+K_PN$。所以：
- 闭环的分子 = $K_P$ 乘开环的分子。
- 闭环的分母 = 开环的分母加上闭环的分子。

D2 的核对二已经看到：$G(z)$ 分母的根，就是读回来的数每拍乘的倍数，也就是极点。
所以闭环的极点，就是让闭环分母 $D+K_PN=0$ 的 $z$；两边除以 $D$，也就是让 $1+K_PG(z)=0$ 的 $z$。
$1+K_PG(z)=0$ 叫闭环的**特征方程**（characteristic equation）。

### 2025 卷 Q4(c)：比例增益 2 加单位反馈（3 分）

> For proportional gain, $K_P=2$, obtain the closed-loop transfer function in the z-domain when using unity feedback (i.e. negative feedback of the output). [3]

(a) 问求出 $G(z)=\dfrac{0.4532}{z-0.8187}$（D2），开环分子 $N=0.4532$，分母 $D=z-0.8187$：
- 闭环分子：$K_PN=2\times0.453173=0.906346$，取 0.9063。
	0.453173 是 D2 第 6 步没取整的分子；用取整后的 $2\times0.4532=0.9064$，末位差 1，只是四舍五入的先后不同。
- 闭环分母：$D+K_PN=z-0.8187+0.9063=z+0.0876$。

所以 $G_{cl}(z)=\dfrac{0.9063}{z+0.0876}$。
$K_P$ 在分子、分母里都要出现，只乘分子是常见的错。

核对：代 $z=1$，化简前后应当相等。
- 化简后：$\dfrac{0.9063}{1+0.0876}=0.8333$。
- 化简前：$G(1)=2.5$（D2 的核对一），$\dfrac{K_PG(1)}{1+K_PG(1)}=\dfrac{2\times2.5}{1+2\times2.5}=\dfrac{5}{6}=0.8333$，一样。

> [!success] 考场答案
> From part (a), $G(z)=\frac{0.4532}{z-0.8187}$. With the proportional gain and **unity negative feedback**, $E=R-C$ and $C=K_PG\,E$ ($R$, $E$, $C$ are the $z$-transforms of the setpoint, the error and the output). Substituting, $C=K_PG\,(R-C)$, so $C\,(1+K_PG)=K_PG\,R$ and
> $$
> G_{cl}(z)=\frac{C(z)}{R(z)}=\frac{K_PG(z)}{1+K_PG(z)}
> $$
> Multiply the numerator and the denominator by $(z-0.8187)$:
> $$
> \begin{aligned}
> K_PG(z)&=\frac{2\times0.45317}{z-0.8187}=\frac{0.9063}{z-0.8187}\\[6pt]
> G_{cl}(z)&=\frac{0.9063}{(z-0.8187)+0.9063}
> \end{aligned}
> $$
> $$
> \boxed{G_{cl}(z)=\frac{0.9063}{z+0.0876}}
> $$

### 2023 卷 Q4(c)：接上单位反馈，T = 1 s（4 分）

> Find the closed-loop sampled-data transfer function for the system in part (b).
> Assume a unity feedback configuration and the sample time as 1 s. [4]

(b) 问的对象是 $\dfrac{2}{s+a}$，结果是 $G(z)=\dfrac{2}{a}\cdot\dfrac{1-e^{-aT}}{z-e^{-aT}}$（D2）。
代入 $T=1$，得 $\dfrac{2}{a}\cdot\dfrac{1-e^{-a}}{z-e^{-a}}$；再把 $\dfrac{2}{a}$ 并进分式：$G(z)=\dfrac{2(1-e^{-a})}{a\,(z-e^{-a})}$。
没有比例增益，$K_P=1$；开环分子 $N=2(1-e^{-a})$，分母 $D=a(z-e^{-a})$：
- 闭环分子：$N=2(1-e^{-a})$。
- 闭环分母：$D+N=a(z-e^{-a})+2(1-e^{-a})$。
	乘开是 $az-ae^{-a}+2-2e^{-a}$；含 $e^{-a}$ 的两项合并，得 $az+2-(a+2)e^{-a}$。

$a$ 没有数值，答案就留着 $a$。
答案里画的回路如下，$G(z)$ 方框里是代入 $T=1$ 后的式子，送回来的路上没有方框：
![[答案 D 2023 卷 Q4c 闭环方框图.png]]

核对乘开、合并这一步：拿"代入数值以后直接算的闭环分母"和"上面化好的式子"比。
	取 $a=3$：$a=1$ 时 $az$ 和 $z$ 分不开；$a=2$ 时 $a+2$、$2a$、$a^{2}$ 都是 4，合并错了也查不出。
	$e^{-3}=0.0498$。
- 直接用数：开环分子 $N=2\times(1-0.0498)=1.9004$，分母 $D=3(z-0.0498)=3z-0.1494$，闭环分母 $D+N=3z+1.7510$。
- 用上面的式子：$az+2-(a+2)e^{-a}=3z+2-5\times0.0498=3z+2-0.2490=3z+1.7510$，一样。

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

### 极点、零点和 z 平面

$G(z)$ 的分母等于零的 $z$ 叫**极点**（pole），分子等于零的 $z$ 叫**零点**（zero）。
	连续系统也是这样定义的：题目 A 的 A4 里，传递函数分母等于零的 $s$ 是极点。
例：$G(z)=\dfrac{0.4532}{z-0.8187}$ 的极点是 $z=0.8187$。

极点可以是复数，比如 $0.6\pm j0.583$，$j^{2}=-1$。
把复数画在平面上，横轴是实部，竖轴是虚部，这叫 **z 平面**（z-plane）。
复数 $z=x+jy$ 离原点的距离是 $\lvert z\rvert=\sqrt{x^{2}+y^{2}}$，叫它的模（magnitude）。

### 判稳：极点都在单位圆里面

看一个系统稳不稳：只在 $t=0$ 送一个 1，看读回来的那串数最后会不会变成零。
- **一个极点**：$G(z)=\dfrac{b}{z-p}$。
	长除：第一轮商 $bz^{-1}$，乘分母得 $b-bpz^{-1}$，相减剩 $bpz^{-1}$；第二轮商 $bpz^{-2}$……
	所以读回来的是 $0,\ b,\ bp,\ bp^{2},\ \dots$（$k=0$ 读到 0，$k=1$ 读到 $b$），从 $k=1$ 起每拍乘一次 $p$；D3 的两道长除就是 $p=0.607$、$p=0.4493$ 的例子。
	$\lvert p\rvert<1$：越乘越小，最后是零，**稳定**（stable）。
	$\lvert p\rvert>1$：越乘越大，**不稳定**（unstable）。
	$\lvert p\rvert=1$：大小不变，既不消失也不变大，叫**临界稳定**（marginally stable）。
	$p$ 是正数，每个数同号，不振荡（$0<p<1$ 时一路变小）；$p$ 是负数，每拍变一次号，正负交替，就是振荡。
- **几个极点**：极点不重复、分子次数比分母低时，$G(z)$ 可以拆成部分分式 $\dfrac{b_1}{z-p_1}+\dfrac{b_2}{z-p_2}+\cdots$（拆法和 s 的一样，用遮盖法）。
	每一项各给出一串 $0,\ b_i,\ b_ip_i,\ b_ip_i^{2},\dots$；z 变换可以逐项相加，所以读回来的是这几串的和。
	只有每个 $\lvert p_i\rvert$ 都小于 1，和才会变成零。
	极点是复数时也一样：$\lvert p^{k}\rvert=\lvert p\rvert^{k}$，大小只看 $\lvert p\rvert$。
	分母的系数都是实数，复数极点总是共轭成对出现（$x\pm jy$），两项的系数也共轭，两串相加是实数；每乘一次还转过一个角度，所以会振荡。
	临界稳定还要求单位圆上（离原点的距离等于 1）的极点不重复（simple poles）：圆上有两个相同的极点时，读回来的数按 $k$ 越来越大。
	例如 $\dfrac{1}{(z-1)^{2}}$：长除 $1\div(z^{2}-2z+1)$，第一轮商 $z^{-2}$、剩 $2z^{-1}-z^{-2}$；第二轮商 $2z^{-3}$、剩 $3z^{-2}-2z^{-3}$；第三轮商 $3z^{-4}$……读回来的是 $0,0,1,2,3,\dots$。

离原点的距离为 1 的点连成一个圆，叫**单位圆**（unit circle）。
**所以数字系统稳定的条件是：所有极点都在单位圆里面。**
判一个系统，看它自己的传递函数：没接反馈看 $G(z)$，接了反馈看闭环传递函数 $G_{cl}(z)$（D4）。

> [!warning] 看离原点多远，不看正负
> 误：极点是负数才稳定（连续系统的习惯是看实部的正负）。
> 正：z 平面上看的是离原点多远：$-0.5$ 在单位圆里面，稳定；$1.1$ 和 $-1.1$ 都在圆外面，不稳定。

### s 平面的稳定区映到 z 平面

把 $s$ 画在平面上，横轴是实部，竖轴是虚部，叫 **s 平面**（s-plane）。
题目 A 的 A4 讲过：连续系统的极点 $p$ 给出 $e^{pt}$，实部为负才衰减；所以连续系统稳定的条件是所有极点都在 s 平面的左半边。
s 平面和 z 平面的关系是 $z=e^{sT}$（D2：$e^{-Ts}$ 和 $z^{-1}$ 都表示晚一拍）。
	极点也按这个关系映过去：连续系统的响应里，由极点 $p$ 来的那一项是 $e^{pt}$（题目 A 的 A4），每隔 $T$ 采一次，就是每拍乘一次 $e^{pT}$。
	D2 变换表里 $e^{-at}$ 那一行正是这样：$\dfrac{1}{s+a}$ 的极点是 $-a$，$\dfrac{z}{z-e^{-aT}}$ 的极点是 $e^{-aT}$；2025 卷那题 $T=0.1$ s，$s=-2$ 就映到 $e^{-2T}=0.8187$。

把 $s=\sigma+j\omega$ 代进去，$\sigma$ 是实部，$\omega$ 是虚部：
$$
z=e^{\sigma T}\,e^{j\omega T},\qquad\lvert z\rvert=e^{\sigma T},\qquad z\ \text{的角}=\omega T
$$
$e^{j\omega T}=\cos\omega T+j\sin\omega T$，模是 $\sqrt{\cos^{2}\omega T+\sin^{2}\omega T}=1$，只管方向。
所以 $z$ 离原点多远，只看 $\sigma$：
- $\sigma<0$（左半平面）：$\lvert z\rvert<1$，在单位圆里面。
- $\sigma=0$（虚轴）：$\lvert z\rvert=1$，正好在圆上。
- $\sigma>0$（右半平面）：$\lvert z\rvert>1$，在圆外面。

![[D-II 虚轴绕成单位圆.png]]
绿色是稳定区，红色是不稳定区。
左图虚轴上的橙线（$\omega$ 从 $-\pi/T$ 到 $\pi/T$，角 $\omega T$ 从 $-\pi$ 到 $\pi$，正好一整圈）绕成了右图的单位圆：
- ① 在原点，$\omega=0$，映到 $z=1$。
- 往上走，$\omega$ 变大，$z$ 的角 $\omega T$ 跟着变大，$z$ 沿圆逆时针走：② 是 $\omega=\dfrac{\pi}{2T}$，角 90°；③ 是 $\omega=\dfrac{\pi}{T}$，角 180°，即 $z=-1$。
- ④ 是 $\omega=-\dfrac{\pi}{2T}$，角 $-90°$。

$\omega$ 每增加 $\dfrac{2\pi}{T}$，$z$ 就多绕一整圈，所以无限长的虚轴在圆上绕了无数圈；图上只画了一圈。
s 平面的稳定区（左半边）正好映到单位圆里面，和上面从响应得出的判稳条件一致。

### 采样周期 T 也会移动闭环极点

$G(z)$ 的系数里有 $T$，所以闭环极点会随 $T$ 移动。
拿 D4 的 2025 卷闭环来看，$T$ 先不代数值：
- 开环 $G(z)=\dfrac{2.5(1-e^{-2T})}{z-e^{-2T}}$（D2 第 5 步），$K_P=2$。
- $K_P$ 乘开环分子：$2\times2.5(1-e^{-2T})=5(1-e^{-2T})$。
- 闭环分母 = 开环分母 + $K_P$ 乘开环分子 $=z-e^{-2T}+5(1-e^{-2T})=z-e^{-2T}+5-5e^{-2T}=z+5-6e^{-2T}$。
	令它为零，闭环极点是 $z=6e^{-2T}-5$。

取几个 $T$：
- $T=0.1$ s：$e^{-0.2}=0.8187$，$z=6\times0.8187-5=-0.0878$，在圆里面。
	用四位的 0.8187 再乘 6，末位会差；用 $e^{-0.2}=0.818731$ 算是 $-0.0876$，正是 D4 算出的 $z+0.0876$ 的根。
- $T=0.2$ s：$e^{-0.4}=0.6703$，$z=6\times0.6703-5=-0.978$，快到圆上了。
- $T=0.25$ s：$e^{-0.5}=0.6065$，$z=6\times0.6065-5=-1.361$，出了圆，闭环不稳定。

所以 $T$ 小的时候稳定，$T$ 大了，极点可能被推出单位圆。

### 2022 卷 Q4(b)（5 分）与 2024 卷 Q4(c)（4 分）：s 平面的稳定区映到 z 平面

两份卷的原题一字不差，只是分值不同：
> Each region of the s-plane can be mapped into a corresponding region on the z-plane.
> Show how the stable region in the s-plane is mapped to the z-plane, and discuss how this relates to digital system stability. [5]（2024 卷为 [4]）

题目要两样：show，写出映射并画图；discuss，说清它和数字系统稳定性的关系。
按五条写：
1. 写出 $z=e^{sT}$，代入 $s=\sigma+j\omega$，得 $\lvert z\rvert=e^{\sigma T}$，$z$ 的角是 $\omega T$。
2. 画两个平面，涂出稳定区；在 s 平面上取几个点，标出它们映到哪里。
3. 左半平面、虚轴、右半平面各写一句，分别对应圆内、圆上、圆外。
4. 写出数字系统稳定的条件，再写理由：极点 $p$ 让响应每拍乘一次 $p$，$\lvert p\rvert<1$ 才会消失；圆上的极点不重复、圆外没有极点时是临界稳定。
5. 写出 $T$ 的影响：$G(z)$ 的系数里有 $T$，闭环极点随 $T$ 移动，$T$ 大了可能出圆。

答案里的图是这样的（字母只是点的名字，和前面的输出 $C$、分母 $D$ 无关）：
![[答案 D s 平面稳定区映到 z 平面.png]]
同一个字母的点一一对应：
- A 在负实轴上，映到圆内的正实轴上：负的实数 $s=\sigma$（$\sigma<0$）映到 $e^{\sigma T}$，在 0 和 1 之间。
- B 是左半平面的一对共轭极点，映到圆内的一对。
- C 在虚轴上，映到圆上。
- D 在正实轴上（$s=\sigma$，$\sigma>0$），映到圆外的正实轴上：$e^{\sigma T}>1$。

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
> - **Points on the sketch**: A on the negative real axis maps inside the circle on the positive real axis; the left-half-plane pair B maps to a pair inside the circle; C on the imaginary axis maps onto the circle; D on the positive real axis maps outside the circle.
> - **Effect of $T$**: the coefficients of $G(z)$ contain $T$, so the closed-loop poles **move when the sampling period changes**; a loop that is stable for a small $T$ can become unstable for a large $T$.

### 2025 卷 Q4(b)：求零极点并判稳（3 分）

> Determine the system's poles and zeros, and comment on its stability. [3]

the system 指 (a) 问求出的 $G(z)=\dfrac{0.4532}{z-0.8187}$（D2），这时还没有接反馈，所以看它自己的极点。
题目问三样：
- **极点**：令分母 $z-0.8187=0$，得 $z=0.8187$。
	它是对象 $\dfrac{5}{s+2}$ 的极点 $s=-2$ 按 $z=e^{sT}$ 映过来的，$T=0.1$ s，$e^{-2T}=e^{-0.2}=0.8187$（D2 的核对二）。
- **零点**：分子是常数 0.4532，$z$ 取任何有限的数，分子都不等于零，所以没有零点。
	英文写 no finite zeros：$z$ 趋于无穷大时 $G(z)$ 趋于零，有的书把这算作无穷远处的零点，所以加上 finite（有限的）。
- **稳定性**：$\lvert0.8187\rvert<1$，极点在单位圆里面，稳定。
	极点是正数，读回来的数每拍乘 0.8187，都是正的，一路变小，不振荡。

![[答案 D 2025 卷 Q4b 极点与响应.png]]
左图是 z 平面，叉是极点，在单位圆里面、靠近 1 的地方。
右图是只在 $t=0$ 送一个 1 时读回来的数：$k=0$ 读到 0，$k=1$ 读到分子 0.4532，以后每拍乘一次 0.8187（上面"一个极点"那段长除的规律），即 $g(kT)=0.4532\times0.8187^{\,k-1}$（$k\ge1$），慢慢变成零。

> [!success] 考场答案
> - From part (a), $G(z)=\dfrac{0.4532}{z-0.8187}$.
> - **Pole**: $z-0.8187=0$ gives **$z=0.8187$** ($=e^{-2T}$, from the plant pole $s=-2$).
> - **Zeros**: the numerator is a constant, so there are **no finite zeros**.
> - **Stability**: $\lvert z\rvert=0.8187<1$, so the pole lies **inside the unit circle** and the system is **stable**; the response to a single unit pulse decays as $0.8187^{k}$ without oscillation, because the pole is positive and real.

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#4.1 s 平面怎样映到 z 平面|s 平面怎样映到 z 平面]]、[[D-II 数字传递函数与稳定性#4.2 判稳：看极点离原点多远|判稳：看极点离原点多远]]。

## D6 双线性变换

2024 卷考过 2 问，共 10 分：先用双线性变换把 $G(z)$ 换成 s 的传递函数，再判断这个系统稳不稳。

### 用一个分式代替指数

$G(z)$ 换成 s 的传递函数以后，就能用连续系统的办法分析：看极点在不在左半平面（题目 A 的 A4：连续系统的极点实部全为负才稳定）。
$z$ 和 $s$ 的准确关系是 $z=e^{sT}$（D2）。
把它代进 $G(z)$，式子里到处是 $e^{sT}$，不是 $s$ 的多项式相除，没法照多项式求根。
所以用一个 $s$ 的分式来近似 $e^{sT}$。

$x$ 很小时，$e^{x}\approx1+x$（$e^{x}$ 在 $x=0$ 处的切线；$x$ 是复数时，"很小"指它的模很小）。
先把 $e^{sT}$ 拆成上下两半，再各用一次，上面 $x=\dfrac{sT}{2}$，下面 $x=-\dfrac{sT}{2}$：
$$
z=e^{sT}=\frac{e^{sT/2}}{e^{-sT/2}}\approx\frac{1+sT/2}{1-sT/2}
$$
这叫**双线性变换**（bilinear transformation），因为分子、分母都是 $s$ 的一次式。
$T$ 越小，$\dfrac{sT}{2}$ 越小，近似越准。
$T=1$ 时，就是 2024 卷给的 $z=\dfrac{1+s/2}{1-s/2}$。
	不直接用 $e^{sT}\approx1+sT$，是因为那样左半平面的点换过去不一定在单位圆里面：例如 $T=1$、$s=-3$ 在左半平面，$1+sT=-2$ 却在圆外。
	拆成两半以后，单位圆里面和左半平面正好一一对应，证明如下。

**稳不稳不会变。** $z=\dfrac{1+sT/2}{1-sT/2}$ 上下同乘 $\dfrac{2}{T}$，记 $\beta=\dfrac{2}{T}$（$\beta>0$），$z=\dfrac{\beta+s}{\beta-s}$。
分母 $\lvert\beta-s\rvert=\lvert s-\beta\rvert$（差一个负号，模不变），所以
$$
\lvert z\rvert=\frac{\lvert s+\beta\rvert}{\lvert s-\beta\rvert}=\frac{s\ \text{到}\ {-\beta}\ \text{的距离}}{s\ \text{到}\ \beta\ \text{的距离}}
$$
$\lvert z\rvert$ 和 1 比，就是比这两个距离：$\lvert z\rvert=1$ 时 $s$ 到 $-\beta$、$\beta$ 一样远，一样远的点连成 $-\beta$ 和 $\beta$ 的中垂线，就是虚轴。
$s$ 在左半平面，离 $-\beta$ 比离 $\beta$ 近，所以 $\lvert z\rvert<1$；反过来，$\lvert z\rvert<1$ 说明 $s$ 离 $-\beta$ 比离 $\beta$ 近，$s$ 就在左半平面。
把 $z=\dfrac{\beta+s}{\beta-s}$ 代进 $G(z)$，上下同乘 $\beta-s$ 的若干次方通分，就得到 $s$ 的传递函数，记作 $G(s)$。
	$G(z)$ 分母的每个因式 $z-p$，代换后是 $\dfrac{(\beta+s)-p(\beta-s)}{\beta-s}$；它的分子为零的 $s$，正是极点 $p$ 按上面的关系换过去的点。
	所以 $G(s)$ 的极点一个对一个地来自 $G(z)$ 的极点，不会多出别的。
	分母比分子高几次，通分后分子上就多出几个 $\beta-s$，在 $s=\beta$ 处多出零点；零点不影响稳不稳。
所以 $G(z)$ 在单位圆里面的极点，换过去正好在左半平面，判稳的结论不变。

把双线性变换代进 $G(z)$ 换出来的 $G(s)$ 叫**等效连续传递函数**（equivalent continuous-time transfer function）：它只是一个近似的连续模型，不对应哪一个真实的被控对象。
	这里的 $G(s)$ 和 D2 那几道题里的 $G(s)$（对象，或者保持器乘对象）不是一回事。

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

题目写 inverse，是说从 $z$ 换回 $s$（把连续的 $G(s)$ 换成 $G(z)$ 算正向）；给的式子已经是"$z$ 等于多少"，直接代进 $G(z)$ 就行，不用先解出 $s$。
后面全是通分和展开，分五步。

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
- $-1.2(2+s)(2-s)=-1.2(4-s^{2})=1.2s^{2}-4.8$，$s^{2}$ 的系数是正的，容易错。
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

核对：取一对对应的点，$s$ 和由它算出的 $z=\dfrac{2+s}{2-s}$，分别代进 $G(s)$ 和 $G(z)$，值应当相等（$G(s)$ 就是把这个 $z$ 代进 $G(z)$ 得来的）。
- $s=0$ 对应 $z=\dfrac{2+0}{2-0}=1$：$G(s)=\dfrac{2}{2}=1$，$G(z)=\dfrac{1-0.5}{1-1.2+0.7}=\dfrac{0.5}{0.5}=1$，相同。
- $s=0$ 只查得出常数项，再取 $s=1$，对应 $z=\dfrac{3}{1}=3$：$G(s)=\dfrac{-1.5+2+2}{2.9+1.2+2}=\dfrac{2.5}{6.1}$，$G(z)=\dfrac{3-0.5}{9-3.6+0.7}=\dfrac{2.5}{6.1}$，也相同。

变换前后的零点、极点放在一起看：
![[答案 D 2024 卷 Q4 两个平面上的零极点.png]]
叉是极点，圈是零点；绿底是稳定区，红底是不稳定区。
- 左图 z 平面：两个极点是 $z^{2}-1.2z+0.7=0$ 的根，$z=\dfrac{1.2\pm\sqrt{1.44-2.8}}{2}=\dfrac{1.2\pm j1.166}{2}=0.6\pm j0.583$。
	蓝线是它们离原点的距离 $\sqrt{0.6^{2}+0.583^{2}}=\sqrt{0.36+0.34}=\sqrt{0.7}=0.837$，在单位圆里面。
	零点是分子 $z-0.5$ 等于零的 $z=0.5$。
- 右图 s 平面：两个极点是 $2.9s^{2}+1.2s+2=0$ 的根，$s=\dfrac{-1.2\pm\sqrt{1.44-23.2}}{5.8}=\dfrac{-1.2\pm j4.665}{5.8}=-0.207\pm j0.804$，在左半平面。
- 右图有两个零点：$1+1.5s=0$ 得 $s=-0.667$，就是 $z=0.5$ 换过来的（代进 $z=\dfrac{2+s}{2-s}$：$\dfrac{4/3}{8/3}=0.5$）；$2-s=0$ 得 $s=2$，是第 4 步约分后留在分子上的那个 $2-s$ 带来的。
	零点 $s=2$ 落在右半平面，但零点不影响稳不稳（题目 A 的 A4），稳不稳只看极点。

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

(b) 给的系统是 $G(z)=\dfrac{z-0.5}{z^{2}-1.2z+0.7}$，没有接反馈，看它自己的极点。
可以在 z 平面判，也可以拿上一问的 $G(s)$ 到 s 平面判，两种结论一定相同（上面证明过，双线性变换不改变稳不稳）。

**在 z 平面判：**
1. 令分母 $z^{2}-1.2z+0.7=0$，用求根公式：$z=\dfrac{1.2\pm\sqrt{1.2^{2}-4\times0.7}}{2}=\dfrac{1.2\pm\sqrt{1.44-2.8}}{2}=\dfrac{1.2\pm\sqrt{-1.36}}{2}$。
	$\sqrt{-1.36}=j\sqrt{1.36}=j1.166$，所以 $z=\dfrac{1.2\pm j1.166}{2}=0.6\pm j0.583$。
2. 离原点的距离：$\lvert z\rvert=\sqrt{0.6^{2}+0.583^{2}}=\sqrt{0.36+0.34}=\sqrt{0.7}=0.837$。
3. $0.837<1$，两个极点都在单位圆里面，稳定。

心算核对：一对共轭复数 $z$、$\bar z$ 相乘等于 $\lvert z\rvert^{2}$；两根之积又等于分母的常数项 0.7（$z^{2}$ 的系数是 1），所以 $\lvert z\rvert^{2}=0.7$，$\lvert z\rvert=\sqrt{0.7}$，和第 2 步一样。

**在 s 平面判：** 令 $G(s)$ 的分母 $2.9s^{2}+1.2s+2=0$，$1.2^{2}-4\times2.9\times2=1.44-23.2=-21.76$：
$$
\begin{aligned}
s&=\frac{-1.2\pm\sqrt{1.2^{2}-4\times2.9\times2}}{2\times2.9}=\frac{-1.2\pm\sqrt{-21.76}}{5.8}\\[6pt]
&=\frac{-1.2\pm j4.665}{5.8}=-0.207\pm j0.804
\end{aligned}
$$
实部是负的，两个极点都在左半平面，也是稳定（上一问图中右图的两个叉）。

> [!success] 考场答案
> - **Poles of $G(z)$**: $z^{2}-1.2z+0.7=0$, so $z=\dfrac{1.2\pm\sqrt{1.44-2.8}}{2}=0.6\pm j0.583$.
> - **Magnitude**: $\lvert z\rvert=\sqrt{0.6^{2}+0.583^{2}}=\sqrt{0.7}=0.837<1$.
> - **Both poles lie inside the unit circle, so the system is stable.**
> - **Check in the $s$-plane**: the denominator of $G(s)$ found in part (b) is $2.9s^{2}+1.2s+2$, with roots $s=-0.207\pm j0.804$.
> 	Both have **negative real parts**, so the equivalent continuous-time system is **also stable**.

> 讲义里的详细版：[[D-II 数字传递函数与稳定性#5.3 把 G(z) 换回 G(s)|把 G(z) 换回 G(s)]]、[[D-II 数字传递函数与稳定性#4.2 判稳：看极点离原点多远|判稳：看极点离原点多远]]。

## D7 稳定的采样周期与稳态误差

四份卷没有单独考过。
Tutorial D 练习过两问：$T$ 在什么范围内闭环稳定，阶跃输入的稳态误差（停稳以后设定值和输出还差多少）是多少。

### 采样周期有上限

D4 的单位负反馈回路（误差乘比例增益 $K_P$ 再送进 $G(z)$），闭环的极点是特征方程 $1+K_PG(z)=0$ 的根。
$G(z)$ 里有 $T$，所以极点随 $T$ 移动；D5 的例子（2025 卷的 $G(z)$，$K_P=2$）里，$T$ 从 0.1 s 增大到 0.25 s，极点从 $-0.088$ 走到了 $-1.361$，出了圆。
所以先把闭环极点写成 $T$ 的式子，再要求它在单位圆里面（D5：闭环极点都在单位圆里面才稳定），就得到 $T$ 的范围。

### 稳态误差

输出停稳以后，离设定值还差多少，叫**稳态误差**（steady-state error）。

单位负反馈、$K_P=1$ 的回路里，$E=R-C$；送进 $G(z)$ 的就是误差，读回来的数的 z 变换等于 $G(z)$ 乘送进去的数的 z 变换（D2），所以 $C=G\,E$（D4）。
把 $C=G\,E$ 代进 $E=R-C$：$E=R-G\,E$，移项 $E+G\,E=R$，即 $E\,(1+G)=R$，所以
$$
E(z)=\frac{R(z)}{1+G(z)}
$$
误差那串数记作 $e(kT)$，它最后停在 $e(\infty)$；这里的小写 $e$ 是误差，不是指数的底。

误差最后停在多少，用**终值定理**（final value theorem）求：
$$
e(\infty)=\lim_{z\to1}\,(1-z^{-1})\,E(z)
$$
来历分三步：
1. $(1-z^{-1})E(z)=E(z)-z^{-1}E(z)$，是误差那串数减去晚一拍的同一串（D2：乘 $z^{-1}$ 是晚一拍）。
	晚一拍的那串在 $t=0$ 是 $e(-T)$，开始以前误差算作 0；所以相减得到的第 $k$ 个数是每拍的变化量 $e(kT)-e\big((k-1)T\big)$，第 0 个是 $e(0)$。
2. 把所有变化量加起来：$e(0)+[e(T)-e(0)]+[e(2T)-e(T)]+\cdots$，中间都抵消，剩下最后停住的值 $e(\infty)$。
3. 一个 z 变换里令 $z=1$，每个 $z^{-k}$ 都是 1，得到的就是所有系数之和；所以把 $(1-z^{-1})E(z)$ 的 $z$ 取到 1，就是 $e(\infty)$。
	写成 $\lim_{z\to1}$，是因为化简以前直接代 $z=1$ 常常是 $\dfrac{0}{0}$，要先约分再取 1。

设定值是单位阶跃时，查变换表的 $u(t)$ 一行，$R(z)=\dfrac{z}{z-1}$。
$1-z^{-1}=\dfrac{z-1}{z}$，正好和它约掉：
$$
e(\infty)=\lim_{z\to1}\frac{z-1}{z}\cdot\frac{1}{1+G(z)}\cdot\frac{z}{z-1}=\lim_{z\to1}\frac{1}{1+G(z)}=\frac{1}{1+K_p},\qquad K_p=\lim_{z\to1}G(z)
$$
$K_p$ 叫**位置误差常数**（position error constant），是 $z\to1$ 时 $G(z)$ 的极限；$G(z)$ 在 $z=1$ 没有极点时，就是 $G(z)$ 代 $z=1$ 的值。
	它和比例增益 $K_P$ 只差下标的大小写，不是一回事；写的时候注明是哪一个。

用终值定理之前，先确认闭环稳定。
$E(z)=\dfrac{R(z)}{1+G(z)}$ 的分母 $1+G(z)$ 等于零的地方，就是闭环极点（D4 的特征方程）。
闭环有极点在圆外时，误差那串数里有一串越乘越大，停不下来；公式照样算得出一个数，但这个数没有意义。

### Tutorial D Q1(b)(iv)(v)：稳定的采样周期范围与阶跃稳态误差

> Consider the closed-loop system shown in Figure Q1.
> Assume: $G(s)=(1-e^{-Ts})\dfrac{4}{(s+2)s}$
> iv) Determine the range of sampling interval, $T$, that will make the system shown in Figure Q1 stable. [3]
> v) For the same system, find the steady-state error for a unit step input. [3]

Tutorial D 的 Figure Q1：
![[Tutorial D Figure Q1.png]]
输出 $C$ 原样送回求和点相减，前向的路上没有增益方框，所以是单位负反馈、$K_P=1$。
开环用 (i) 问的结果（D2 的 Tutorial D Q1(b)）：$G(z)=\dfrac{2\,(1-e^{-2T})}{z-e^{-2T}}$。

**(iv)** 特征方程 $1+G(z)=0$，两边乘 $z-e^{-2T}$：
$$
z-e^{-2T}+2\,(1-e^{-2T})=0
$$
也就是"闭环分母 = 开环分母 + $K_P$ 乘开环分子"等于零（D4，这里 $K_P=1$）。
展开是 $z-e^{-2T}+2-2e^{-2T}=0$，移项合并：$z=e^{-2T}-2+2e^{-2T}=3e^{-2T}-2$。
极点是实数，在单位圆里面就是 $-1<3e^{-2T}-2<1$：
- 三边都加 2：$1<3e^{-2T}<3$；再除以 3：$\dfrac{1}{3}<e^{-2T}<1$。
- 右边 $e^{-2T}<1$：只要 $T>0$。
- 左边 $e^{-2T}>\dfrac{1}{3}$：两边取自然对数，$-2T>\ln\dfrac{1}{3}=-\ln3$；两边除以 $-2$，不等号反过来，所以 $T<\dfrac{\ln3}{2}=0.549$ s。

所以 $0<T<0.549$ s。

$T$ 从 0 增大时，极点这样走：
![[答案 D Tutorial D Q1b 极点随采样周期移动.png|600]]
- $T=0$ 时 $z=3-2=1$；$T$ 增大，$e^{-2T}$ 变小，极点沿实轴往左走（蓝箭头）。
- 叉是几个 $T$ 的极点，比如 $T=0.1$ s 时 $e^{-0.2}=0.8187$，极点在 $3\times0.8187-2=0.46$。
- $T=0.549$ s 时到 $-1$（橙点），再大就出了圆，如 $T=0.7$ s 时 $3e^{-1.4}-2=3\times0.2466-2=-1.26$。
- $T$ 趋于无穷大时，$e^{-2T}$ 趋于零，极点趋于 $-2$。
- 两头的空心圈 $z=1$ 和 $z=-2$ 不是零点，是 $T=0$ 和 $T$ 无穷大时的位置，$T$ 取不到这两个值，所以画成空心。

**(v)** 先说前提：闭环要稳定，即 $0<T<0.549$ s。
$K_p=G(1)=\dfrac{2\,(1-e^{-2T})}{1-e^{-2T}}=2$，所以 $e(\infty)=\dfrac{1}{1+2}=\dfrac{1}{3}$。
$K_p$ 里的 $T$ 约掉了，所以只要闭环稳定，稳态误差和 $T$ 无关；输出最后停在 $1-\dfrac{1}{3}=\dfrac{2}{3}$。

核对：看三个 $T$ 的阶跃响应。
![[答案 D 采样周期不同的闭环响应.png]]
- 纵轴 $c(t)$ 是输出，圆点是每次采样读到的输出，圆点之间的曲线是两次采样之间对象的输出，灰虚线是连续控制时的输出。
- 每格标题里是这个 $T$ 的闭环极点 $3e^{-2T}-2$：$T=0.4$ s 时 $3e^{-0.8}-2=3\times0.4493-2=-0.65$，$T=0.6$ s 时 $3e^{-1.2}-2=3\times0.3012-2=-1.10$。
- $T=0.1$ s 和 $T=0.4$ s 两格稳定，输出都停在 $\dfrac{2}{3}$，离设定值 1 差 $\dfrac{1}{3}$，和 (v) 的结果一致。
- $T=0.6$ s 超过了 0.549 s，极点 $-1.10$ 在圆外，越振越大。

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
