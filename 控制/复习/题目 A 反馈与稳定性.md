---
status: 已完成
---

# 题目 A 反馈与稳定性

> [!info] 这一篇讲什么
> 从 Part A 的考题出发，每一类题先把用到的知识讲清楚，再一步步做出来。
> 不看讲义，只看这一篇也能做题。
> 绿色框里是英文考场答案，可以直接照着写在卷上，加粗的短语是得分要点。
> 四份卷里这些题合计 99 分，题型按分值从高到低排。
> A8–A10 四份卷没有考过，只在 Tutorial A 里出现。

## 题目一览

| 题型 | 考过的题 | 共几分 |
| --- | --- | --- |
| A1 闭环方框图：认部件、标注、说明闭环怎样工作 | 2022 卷 Q1(b) 4 分；2025 卷 Q1(a) 4 分、Q1(b) 6 分；2023 卷 Q1(a)(i) 4 分、(ii) 6 分；2024 卷 Q1(a)(i) 4 分、(ii) 6 分 | 34 |
| A2 线性与时不变 | 2022 卷 Q1(a) 6 分、Q1(c) 6 分；2024 卷 Q2(a) 5 分 | 17 |
| A3 扰动与抗扰 | 2023 卷 Q1(b) 4 分；2025 卷 Q1(c) 6 分、Q1(d) 4 分；Tutorial A Q1(a)(i)(ii) | 14 |
| A4 零极点、稳定性与设计建议 | 2023 卷 Q1(c) 6 分、Q3(d) 3 分；2025 卷 Q3(b)(iii) 5 分 | 14 |
| A5 控制目标、跟踪、调节器与伺服系统 | 2022 卷 Q1(d) 4 分；2024 卷 Q1(b)(i) 3 分、(ii) 3 分 | 10 |
| A6 频率响应 | 2024 卷 Q2(b)(iii) 6 分 | 6 |
| A7 方框图化简：开环与闭环传递函数 | 2024 卷 Q1(c) 4 分；Tutorial A Q2(a)(b)、Q1(b)(i)(ii) | 4 |
| A8 Routh 阵列与稳定范围 | Tutorial A Q1(b)(iii)–(vi)、Q1(d)(i) | 0 |
| A9 微分控制 | Tutorial A Q1(c)(i)–(iii)、Q1(d)(ii) | 0 |
| A10 根轨迹 | Tutorial A Q2(c)、Q2(d)(i)(ii) | 0 |

## A1 闭环方框图：认部件、标注、说明闭环怎样工作

四份卷年年都考。
题目拿一个生活里的东西举例：空调、电熨斗、打游戏、智能灯。
要做两件事：认出回路里的部件，说清回路怎样自己纠正。

### 一个闭环里有什么

电熨斗要让底板保持在设定的温度。
它一刻不停地做这几件事：
1. 温度传感器量出底板现在多热。
2. 用设定的温度减去量到的温度，得到还差多少。
3. 温控器按照差多少，决定电热丝通不通电。
4. 电热丝通电发热，底板的温度就变了。
5. 回到第 1 步，再量一次。

把这几步画成图，就是**方框图**（block diagram）：
![[A-I 2025 卷 Q1a 标注答案.png]]

图里有四个方框，每个方框做一件事：

| 方框 | 做什么 | 在电熨斗里 |
| --- | --- | --- |
| **过程**（process） | 被控制的东西，要控制的量就是它的 | 底板，要控制的是底板的温度 |
| **执行器**（actuator） | 直接改变这个量 | 电热丝 |
| **传感器**（sensor） | 量出这个量现在是多少 | 温度传感器 |
| **控制器**（controller） | 看还差多少，决定执行器怎样动 | 温控器 |

方框之间的线是信号，有名字的一共五条：

| 信号 | 意思 | 在图上的位置 |
| --- | --- | --- |
| **设定值**（desired output，也叫 reference input） | 想要的值 | 从左边进圆圈，标 + |
| **实际输出**（actual output） | 现在的值 | 从过程出来 |
| **反馈**（feedback） | 传感器量到的值 | 从传感器回到圆圈，标 − |
| **误差信号**（error signal） | 设定值减去反馈，也就是还差多少 | 从圆圈出来 |
| **控制信号**（control signal） | 控制器给执行器的命令 | 从控制器到执行器 |

圆圈叫**求和点**（summing junction），在这里做一次减法。

传感器量出实际输出，送回圆圈，再决定下一步怎么做。
信号绕成了一圈，所以叫**闭环**（closed loop）。

量到的值在圆圈里是被减掉的。
底板太热，误差是负的，就少加热；底板太冷，误差是正的，就多加热。
总是往相反的方向纠正，所以叫**负反馈**（negative feedback）。

### 2022 卷 Q1(b)：室温控制，抄图标注（4 分）

> Consider the control system shown in Figure Q1b.
> Copy the above Figure Q1b into your answer book, labelling the desired output, actual output, process, feedback, error signal, sensor, actuator and control signal. [4]

卷面上的 Figure Q1b：
![[真题 2022 卷 Figure Q1b.png]]

方框里写的是东西的名字，没有写它是哪种部件，要自己认。
从"控制的是什么量"找起：
1. 控制的是室温。
	室温是房间的，所以 The room 是**过程**，从它出来的线是**实际输出**。
2. 谁直接让房间变热？
	Heating element，它是**执行器**。
3. 谁量室温？
	Temperature measurement，它是**传感器**。
	它送回圆圈的那条线是**反馈**。
4. 剩下的 Correction element, the switch 夹在圆圈和执行器中间，由误差决定通断，它就是控制器。
	进去的线是**误差信号**，出来的线是**控制信号**。
5. 最左边进圆圈、标 + 的线，是**设定值**。

八个名字就都有了。

常见的错是把 feedback 写进方框里。
反馈是一条线，标在传感器后面、回到圆圈的那一段旁边。

> [!success] 考场答案
> 先把 Figure Q1b 抄进答题本，再按下图标出八个名字：
> ![[A-I 2022 卷 Q1b 标注答案.png]]
> 图里加粗的八个名字是题目要求标的，灰色的 controller 题目没有要求，顺带标出。
> 八个名字各标在哪里：
> - **desired output**: the input arrow on the left, entering the summing junction with + (the set temperature).
> - **error signal**: the signal leaving the summing junction.
> - **control signal**: the signal from the correction element (the switch) to the heating element.
> - **actuator**: the heating element.
> - **process**: the room.
> - **actual output**: the output arrow on the right (the room temperature).
> - **sensor**: the temperature measurement block.
> - **feedback**: the measured temperature returned from the sensor to the summing junction.

### 2025 卷 Q1(a)(b)：电熨斗，抄图标注与闭环运行（10 分）

> (a) A control system of an automatic electric iron, which acts as a closed-loop system, is shown in Figure Q1a.
> Copy the above Figure Q1a into your answer book, labelling the control signal, desired output, process and actuator. [4]
> (b) Describe the closed-loop operation of the system shown in Figure Q1a. [6]

卷面上的 Figure Q1a：
![[真题 2025 卷 Figure Q1a.png]]

**(a) 标四个名字**，认法和上一题一样：
- 控制的是底板的温度，所以 sole plate of iron 是**过程**。
- electric coil 通电发热，直接改变底板的温度，是**执行器**。
- Temperature regulator 看误差决定通多少电，是控制器。
	它通往 electric coil 的线是**控制信号**。
- 最左边进圆圈、标 + 的线是**设定值**。

**(b) 说明闭环怎样运行**，办法是沿着回路走一圈。
每到一个部件写一句话，说它对哪个量做了什么：
1. 给定：人拨好想要的温度，送进圆圈。
2. 测量：传感器量出底板的实际温度，送回圆圈。
3. 比较：圆圈用想要的减去实际的，得到误差。
4. 决策：温控器由误差得出控制信号，太冷就多通电，太热就少通电。
5. 执行：电热丝发热，底板的温度改变。
6. 重复：再量，再比，温度就一直贴着设定值。
	碰到冷衣服，底板变凉，误差又出现，又自动补回来。

六步对应六句英文。
每一句都写出这个系统里的具体部件（regulator、coil、sole plate），不要只写 controller、actuator 这种通用的名字。

> [!success] 考场答案
> (a) 先把 Figure Q1a 抄进答题本，再按下图标出四个名字：
> ![[A-I 2025 卷 Q1a 标注答案.png]]
> 图里加粗的四个名字是题目要求标的，灰色的是顺带标出的。
> 四个名字各标在哪里：
> - **desired output**: the input arrow on the left, entering the summing junction with + (the set temperature).
> - **control signal**: the signal from the temperature regulator to the electric coil.
> - **actuator**: the electric coil.
> - **process**: the sole plate of the iron.
>
> (b) 沿回路走一圈，每一步写成一句：
> - The **desired temperature** is set (for example with the temperature dial) and enters the **summing junction** as the **desired output (reference input)**.
> - The **temperature sensor** measures the **actual temperature of the sole plate** and **feeds it back** to the summing junction.
> - The junction subtracts the measured temperature from the desired temperature to give the **error signal**.
> - The **temperature regulator (controller)** converts the error into a **control signal**: if the plate is too cold, the error is positive and the coil is switched on or its power is raised; if the plate is too hot, the coil is switched off or its power is lowered.
> - The **electric coil (actuator)** heats the **sole plate (process)**, so the **actual temperature** changes.
> - The loop repeats continuously, so the temperature is **held close to the desired value**; a **disturbance** such as cold fabric moves the temperature, appears as an error and is **corrected automatically**.
> 	This is **negative feedback**.

### 2023 卷 Q1(a)：键盘玩游戏，认部件、画方框图、说明闭环运行（10 分）

> A person is playing a video game on their laptop using the arrow keys on the keyboard.
> (i) The system above can be seen as a control system.
> Identify the controller, actuator, process and sensor for this system. [4]
> (ii) Draw a block diagram for the control system described and explain its closed-loop operation. [6]

这次没有图，只有一句话，部件要自己找。
依次问四个问题：
1. 控制的是什么量？屏幕上角色的位置。
	位置是角色的，所以**过程**是游戏里的角色。
2. 谁直接改变它？按方向键的手指，**执行器**。
3. 谁看出它现在在哪里？眼睛，**传感器**。
4. 谁决定下一步按哪个键？大脑，**控制器**。

四个部件找齐，方框图就照固定的样子画。
上面一排从左到右是圆圈、控制器、执行器、过程；传感器放在下面，接在从输出回到圆圈的路上：
![[A-I 2023 卷 Q1a 游戏的方框图.png]]

说明闭环运行，还是沿回路走那六步，每一步换成游戏里的东西：
心里有一个想去的位置，眼睛看角色现在在哪里，大脑比较两者并决定按哪个键，手指按键，角色移动，再看一眼。
走过头了，就按反方向的键，这就是负反馈。

部件的分法不止一种。
把整个键盘当执行器，或者把屏幕加眼睛当传感器，都说得通，答案里写清每个部件做了什么就行。

> [!success] 考场答案
> (i) 四个部件：
> - **Controller**: the player's **brain**, which compares where the character is with where it should be and decides which arrow key to press.
> - **Actuator**: the player's **fingers pressing the arrow keys**, which turn the decision into a movement command for the game.
> - **Process**: the **game character on the screen**, whose position the commands change.
> - **Sensor**: the player's **eyes**, which observe the actual position on the screen.
>
> (ii) 先画上面那张方框图，再写闭环运行：
> - The player has a **desired position** for the character, which is the **desired output (reference input)**.
> - The **eyes (sensor)** observe the **actual position** on the screen and **feed it back**.
> - The desired and actual positions are compared at the **summing junction** (in practice the brain makes this comparison) to give the **error**, and the **brain (controller)** decides which key to press and for how long (the **control signal**).
> - The **fingers and arrow keys (actuator)** send the command, and the **game character (process)** moves.
> - The new position is observed again and the **loop repeats until the error is close to zero**; if the character overshoots, the **opposite key** is pressed (**negative feedback**).
> - Because the **actual output is measured and fed back** to decide the next action, the system is **closed-loop**.

### 2024 卷 Q1(a)：智能灯，认部件、画方框图、说明闭环运行（10 分）

> A person is controlling a smart home lighting system using a smartphone app.
> (i) The system above can be seen as a control system.
> Identify the controller, actuator, process, and sensor for this system. [4]
> (ii) Describe its closed-loop operation.
> Support your answer with a block diagram. [6]

做法还是那四个问题，但题干少说了两件事：谁量亮度，谁来比较。
少了的东西，答案第一行用一句**假设**（assumption）补上：系统里有一个光线传感器，App 和家里的中枢会自动把亮度调到设定的值。
	中枢（hub）是管着家里各个智能设备的小盒子，手机 App 通过它发命令。

有了这句假设，四个问题就都有答案：
1. 控制的是房间的亮度，**过程**是被照亮的房间。
2. 直接改变亮度的是灯泡和调光器，**执行器**。
3. 量亮度的是光线传感器，**传感器**。
4. 比较亮度、发出调光命令的是 App 加中枢，**控制器**。

![[A-I 2024 卷 Q1a 智能灯的方框图.png]]
红色箭头是**扰动**（disturbance）：日光照进来，房间比设定的亮。
传感器量到以后，中枢把灯调暗，亮度又回到设定值。

> [!success] 考场答案
> 先写假设：
> - **Assumption**: the system has a **light sensor**, and the **app with its smart-home hub** automatically keeps the room at the brightness the user sets.
>
> (i) 四个部件：
> - **Controller**: the **smartphone app with the smart-home hub**, which holds the desired brightness set by the user, receives the measured brightness from the light sensor, and works out the dimming command.
> - **Actuator**: the **smart bulb and dimmer**, which change the light output.
> - **Process**: the **room being lit**, whose brightness is the controlled output.
> - **Sensor**: the **light sensor**, which measures the actual brightness.
>
> (ii) 先画上面那张方框图，再写闭环运行：
> - The user sets the **desired brightness** in the app, and it is sent to the hub as the **desired output (reference input)**.
> - The **light sensor** measures the **actual brightness** of the room and **feeds it back** to the hub.
> - The hub compares the desired and measured brightness (the summing junction in the diagram) to get the **error**, and computes a **control signal** (a dimming command).
> - The **smart bulb and dimmer (actuator)** change the light output, so the brightness of the **room (process)** changes.
> - If a **disturbance** such as daylight changes the brightness, the sensor detects it, an error appears, and the hub **adjusts the bulb to bring the brightness back** to the desired value.
> - Because the measured brightness is **fed back and used to adjust the bulb**, the system is **closed-loop**.

> [!note]- 另一种读法：人在回路里，用眼睛看亮度、用 App 调
> 题干说 a person is controlling，也可以把人放进回路，各个角色是：
> - 设定值：人想要的亮度。
> - 传感器：人的眼睛，看房间现在有多亮。
> - 控制器：人的大脑，比较想要的亮度和看到的亮度，决定怎么调。
> - 执行器：App 加智能灯，App 把调节命令发给灯，灯改变发光。
> - 过程：被照亮的房间，实际输出是房间的亮度。
>
> 方框图的连接方式不变，方框里的名字换成列出的这几个角色。
> 按这种读法作答，开头先写一句说明读法：
> - **Interpretation**: the **person is part of the loop**; they judge the brightness by eye and adjust it with the app.
>
> (i) 四个部件：
> - **Controller**: the person's **brain**, which compares the desired brightness with the brightness seen and decides how to change the setting.
> - **Actuator**: the **app and the smart lights**: the app sends the command and the lights change their output.
> - **Process**: the **room being lit**, whose brightness is the controlled output.
> - **Sensor**: the person's **eyes**, which observe the actual brightness of the room.
>
> (ii) 闭环运行：
> - The person has a **desired brightness** in mind, which is the **desired output (reference input)**.
> - The **eyes (sensor)** observe the **actual brightness** of the room and **feed it back**.
> - The **brain (controller)** compares the desired and observed brightness (the summing junction in the diagram) to get the **error**, and decides how to change the setting (the **control signal**).
> - The person operates the **app**, and the **smart lights (actuator)** change their output, so the brightness of the **room (process)** changes.
> - The person looks again and repeats until the error is close to zero: if the room is too bright the setting is lowered, and if it is too dim the setting is raised (**negative feedback**).
> - Because the **actual brightness is observed and fed back** to decide the next adjustment, the system is **closed-loop**.

### 换一个没见过的系统

四份卷换了四种东西，下一次很可能又是没见过的。
办法不变：四个问题找部件，画图，沿回路走六步。
下面几个可以拿来练手，先遮住右边四列自己认：

| 系统与控制的量 | Sensor | Controller | Actuator | Process |
| --- | --- | --- | --- | --- |
| 冰箱，冷藏室的温度 | temperature sensor | thermostat | compressor | refrigerator compartment |
| 汽车巡航，车速 | speed sensor | cruise-control computer | engine throttle | car |
| 无人机定高，高度 | altitude sensor | flight controller | motors and propellers | drone |
| 人开车不偏出车道，车的位置 | driver's eyes | driver's brain | hands and steering wheel | car |
| 水箱自动补水，液位 | level sensor | level controller | inlet valve | water tank |
| 淋浴调水温，水温 | skin | brain | hand on the tap | shower water |

> 讲义里的详细版：[[A-I 控制系统导论#3.1 每个方框、每条线的名字|每个方框、每条线的名字]]、[[A-I 控制系统导论#3.2 从一段文字里找部件|从一段文字里找部件]]、[[A-I 控制系统导论#3.3 说明闭环怎样运行|说明闭环怎样运行]]。

## A2 线性与时不变

两份卷考过 3 问，共 17 分：说出线性时不变（LTI）系统的两条特性，证明一个方程不是线性的，解释什么叫线性关系。

### 什么叫线性

把系统看成一台机器：送进一个输入 $x$，出来一个输出 $y$，写成 $y=T[x]$。
例如弹簧，$x$ 是挂上去的重量，$y$ 是伸长的长度，$y=x/k$，$k$ 表示弹簧有多硬。

**线性**（linear）是指下面两件事都成立：
- **可加性**（additivity）：两个输入加在一起送进去，输出正好是各自的输出相加，$T[x_1+x_2]=T[x_1]+T[x_2]$。
- **齐次性**（homogeneity）：输入变成 $c$ 倍，输出也正好变成 $c$ 倍，$T[cx]=c\,T[x]$。

两条合起来叫**叠加原理**（superposition）。
用弹簧看最清楚：
![[A-II 弹簧的叠加.png|640]]
第四根弹簧同时挂两个重物，伸长的长度正好是 $y_1+y_2$，这是可加性。
第五根弹簧的重量加倍，伸长也加倍，这是齐次性。

齐次性里取 $c=0$，得到 $T[0]=0$。
所以有一个很快的检查：
**输入为零时，输出必须为零。做不到，就一定不是线性的。**

### 什么叫时不变

**时不变**（time-invariant）是指系统自己的特性不随时间改变。
同一个输入晚一会儿送进去，输出的样子不变，只是也晚这么久。
写成式子：输入 $x(t)$ 得到 $y(t)$，输入 $x(t-t_0)$ 就得到 $y(t-t_0)$。

看方程的系数就能判断：
- $\dot{y}+3y=x$，系数 3 是常数，时不变。
	字母上面一个点，表示求一次导。
- $y=t\,x$，系数是 $t$，过一会儿就变大了，叫**时变**（time-varying）。

既线性又时不变的系统，叫 **LTI 系统**（linear time-invariant system）。

### LTI 系统有什么好处

LTI 系统只要试一次，就能算出任何输入对应的输出。
试的办法是敲它一下，记下它怎样动。
敲的这一下叫**单位冲激**（unit impulse），得到的输出叫**冲激响应**（impulse response），记作 $h(t)$。

换成别的输入，也能用 $h(t)$ 拼出输出（图里的输入写作 $u$）：
![[A-II 卷积的三步.png]]
1. 图 ①：把输入切成很窄的小段，每一小段都当成敲一下。
2. 图 ②：每一下引起的响应，形状都是 $h(t)$，只是晚一些、大一些或小一些。
3. 图 ③：全部加起来，就是总的输出。

"晚一些"用的是时不变，"大一些""加起来"用的是线性，所以两条缺一不可。

图 ③ 的加法写成积分，叫**卷积**（convolution）：$y(t)=\int_{-\infty}^{\infty}x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$。
	$\tau$ 是敲下每一小段的时刻。

### 2022 卷 Q1(a)：LTI 系统的两条特性（6 分）

> Describe two characteristics of linear time-invariant (LTI) systems with appropriate examples or/and equations. [6]

两条特性就写线性和时不变。
6 分分给两条，每一条都写全三样：说法、式子、例子。
课件讲 LTI 系统时，列的两条是叠加原理和卷积。
所以最后再补一句卷积，按哪种办法给分都不丢。

卷积的例子用 $\dot{y}+3y=x$。
敲一下，$y$ 从 0 跳到 1。
此后没有输入，$\dot{y}=-3y$，解出来是 $y=e^{-3t}$，这就是 $h(t)$。

> [!success] 考场答案
> - **Characteristic 1: linearity (superposition).**
> 	The response to a **sum of inputs** is the **sum of the individual responses** (**additivity**), and **scaling the input scales the output by the same factor** (**homogeneity**): $T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$.
> 	Example: a spring whose extension $y=x/k$ is proportional to the applied force $x$; a counter-example is $y=x^{2}$.
> - **Characteristic 2: time invariance.**
> 	The system's **parameters do not change with time**, so a **delayed input produces the same output, delayed by the same amount**: if $x(t)\to y(t)$, then $x(t-t_0)\to y(t-t_0)$.
> 	Example: $\dot{y}+3y=x$ has **constant coefficients**, so it is time-invariant; an amplifier whose gain grows with time, $y(t)=t\,x(t)$, is linear but **time-varying**.
> - **Consequence: convolution.**
> 	Together the two properties mean that the response to **any input** is the **convolution of the input with the unit impulse response** $h(t)$: $y(t)=\int_{-\infty}^{\infty}x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$.
> 	Example: for $\dot{y}+3y=x$, $h(t)=e^{-3t}$ for $t\ge0$, so the output for any input can be calculated from $h(t)$.

### 2022 卷 Q1(c)：y = x·dx/dt + a，证明非线性并检验齐次性（6 分）

> A system is modelled by the differential equation:
> $$
> y = x\frac{dx}{dt} + a
> $$
> Show that the system is non-linear.
> Also, check the homogeneity of the system. [6]

先认输入和输出：$x$ 是外面给的，是输入；$y$ 是算出来的，是输出。

快速看一眼：$x=0$ 时 $y=a$，不是零，所以一定不是线性的。
不过题目要写出过程，还点名要查齐次性，所以把齐次性和可加性都代进去算一遍。

**查齐次性。** 把方程里的每个 $x$ 都换成 $cx$。
第一项是 $x$ 乘 $\dot{x}$，两个因子各变成 $c$ 倍，乘起来是 $c^{2}$ 倍：
$$
y_c=(cx)\cdot\frac{\mathrm{d}(cx)}{\mathrm{d}t}+a=c^{2}\,x\dot{x}+a
$$
系统如果是线性的，得到的应该是原输出的 $c$ 倍：
$$
c\,y=c\,(x\dot{x}+a)=c\,x\dot{x}+c\,a
$$
两个式子对着看：第一项一个是 $c^{2}$ 倍，一个是 $c$ 倍；第二项一个是 $a$，一个是 $c\,a$。
两式相减，$c^{2}x\dot{x}+a-c\,x\dot{x}-c\,a=(c-1)(c\,x\dot{x}-a)$，一般不是零，所以齐次性不成立。

**查可加性。** 把 $x$ 换成 $x_1+x_2$，乘开：
$$
(x_1+x_2)(\dot{x}_1+\dot{x}_2)+a=x_1\dot{x}_1+x_2\dot{x}_2+\underbrace{x_1\dot{x}_2+x_2\dot{x}_1}_{\text{交叉项}}+a
$$
再把两个输出分开算，然后相加：
$$
(x_1\dot{x}_1+a)+(x_2\dot{x}_2+a)=x_1\dot{x}_1+x_2\dot{x}_2+2a
$$
第一个式子多出两个交叉项，第二个式子多出一个 $a$。
不相等，可加性也不成立。

所以系统是**非线性**（non-linear）的，原因有两个：
- $x\dot{x}$ 是输入乘输入的导数，输入变成 $c$ 倍，这一项变成 $c^{2}$ 倍。
- 常数 $a$ 让输入为零时还有输出。

最后代一组数验证，也可以写进答案。
取 $a=4$，$x=t$，$c=3$，看 $t=1$ 这一刻：
- 输入换成 $3t$，输出是 $3t\times3+4=9t+4=13$。
- 原输出是 $t\times1+4=5$，3 倍是 15。
- $13\ne15$，齐次性确实不成立。

> [!success] 考场答案
> - A linear system must satisfy **superposition**: **homogeneity** $T[cx]=c\,T[x]$ and **additivity** $T[x_1+x_2]=T[x_1]+T[x_2]$.
> 	Take $x$ as the input and $y$ as the output.
> - **Homogeneity**: for the input $cx$ the output is $y_c=(cx)\dfrac{d(cx)}{dt}+a=c^{2}x\dot{x}+a$, but $c\,y=c\,x\dot{x}+c\,a$.
> 	Their difference is $y_c-c\,y=(c-1)(c\,x\dot{x}-a)\neq0$ in general, so the system is **not homogeneous**.
> - **Additivity**: for the input $x_1+x_2$ the output is $x_1\dot{x}_1+x_2\dot{x}_2+x_1\dot{x}_2+x_2\dot{x}_1+a$, with the **cross terms** $x_1\dot{x}_2+x_2\dot{x}_1$ and a single $a$.
> 	But $T[x_1]+T[x_2]=x_1\dot{x}_1+x_2\dot{x}_2+2a$, so the system is **not additive**.
> - Therefore the system is **non-linear**: the **product term** $x\,dx/dt$ is quadratic in the input, and the **constant** $a$ gives a non-zero output for zero input.
> - **Numerical check**: with $a=4$, $x=t$ and $c=3$, the output for $cx=3t$ is $9t+4=13$ at $t=1$, but $c\,y=3(t+4)=15$ at $t=1$.

### 2024 卷 Q2(a)：用 y = dx/dt 说明线性关系（5 分）

> Describe what it means for a system to have a linear relationship between its input and output.
> Illustrate your explanation using the example function $y=\dot{x}$. [5]

这次的 $y=\dot{x}$ 是线性的，要做的是验证两条都成立：
- 可加性 $T[x_1+x_2]=T[x_1]+T[x_2]$：和的导数等于导数的和，成立。
- 齐次性 $T[cx]=c\,T[x]$：常数可以提到导数外面，成立。

题目问的是 what it means，所以分三步写：
1. 写线性的定义，也就是两条式子。
2. 把 $y=\dot{x}$ 代进去，逐条验证。
3. 用一组数验算。

只写一句"求导是线性运算"，不够 5 分。

> [!success] 考场答案
> - A system is **linear** if it satisfies the **principle of superposition**: **additivity**, $T[x_1+x_2]=T[x_1]+T[x_2]$, and **homogeneity (scaling)**, $T[cx]=c\,T[x]$ for any constant $c$.
> 	Together: $T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$.
> - For $y=\dot{x}$: **additivity** holds because $\dfrac{d}{dt}(x_1+x_2)=\dot{x}_1+\dot{x}_2$, and **homogeneity** holds because $\dfrac{d}{dt}(cx)=c\,\dot{x}$.
> 	Hence $y=\dot{x}$ is **linear**.
> - **Numerical check**: $x_1=t^{2}$ and $x_2=3t$ give $\dot{x}_1+\dot{x}_2=2t+3$, and $\dfrac{d}{dt}(t^{2}+3t)=2t+3$; scaling $x_1$ by 4 gives $\dfrac{d}{dt}(4t^{2})=8t=4\times2t$.

> 讲义里的详细版：[[A-II 系统响应与稳定性#2.1 线性：叠加原理|线性：叠加原理]]、[[A-II 系统响应与稳定性#2.2 检验一个方程是不是线性|检验一个方程是不是线性]]、[[A-II 系统响应与稳定性#2.3 时不变|时不变]]。

## A3 扰动与抗扰

两份卷考过 3 问，共 14 分：解释抗扰并举例，说出电熨斗的两个扰动，提一种减小扰动影响的办法。

### 扰动是什么，闭环怎样对付它

**扰动**（disturbance）不受控制器支配，却会把输出推离设定值。
开窗让室温下降，上坡让车速下降，开窗和上坡就是扰动。

闭环不需要知道扰动是什么。
扰动一来，输出就偏了；传感器量得到，误差就出现了；控制器照着误差去纠正。

所以**抗扰**（disturbance rejection）的意思是：扰动来了，输出仍能留在设定值附近，偏得少，回得快。

下图是一间屋子的室温，70 分钟时开了窗：
![[A-I 室温控制典型响应.png]]
黑线是功率能连续调的暖气，灰线是只会全开、全关的暖气。
看黑线：开窗以后室温掉了一截，暖气开大，大约 20 分钟以后回到 22 °C。
这一段就是抗扰。

### 2023 卷 Q1(b)：解释抗扰并举例（4 分）

> Explain what is meant by disturbance rejection in a control system.
> Illustrate your answer with an appropriate example. [4]

先写定义，再举一个例子，各占一半。
例子要把整条链写出来：开窗（扰动）→ 室温下降 → 传感器量到 → 误差变大 → 控制器加大暖气 → 室温回到设定值。
只写"开窗是扰动"，后面怎样纠正没有写，例子的分就拿不全。

> [!success] 考场答案
> - **Disturbance rejection** is the ability of a control system to **keep the output at (or close to) the desired value despite disturbances**, which are unwanted internal or external inputs that push the output away from that value.
> - **Example: a room thermostat.**
> 	Opening a window lets cold air in (the **disturbance**), so the room temperature falls.
> - The **sensor detects the drop**, the **error** becomes positive, and the controller **increases the heater power**.
> - The room temperature **returns to (or close to) the setpoint**, so the effect of the disturbance is rejected.

### 2025 卷 Q1(c)：电熨斗的两个扰动（6 分）

> What potential disturbances can affect the temperature control performance of an automatic electric iron?
> State two such disturbances and explain how they might impact its operation? [6]

找扰动，问两个问题：
- 什么会多带走或多送来热量？
	冷的、湿的衣服会吸走热量，底板变凉。
- 什么会改变电热丝的功率？
	电源电压忽高忽低，功率跟着变。

一个扰动 3 分，写三件事：扰动是什么；底板的温度往哪边偏，衣服会怎样；温控器怎样纠正。

别的扰动也可以答：房间冷或者有风（low ambient temperature or draughts），散热变快；喷蒸汽（steam），带走热量。

> [!success] 考场答案
> - **Disturbance 1: cold or damp fabric.**
> 	It **draws heat away from the sole plate**, so the plate temperature **falls below the set value** and the fabric is not ironed properly.
> 	The sensor detects the drop, so the regulator keeps the coil on for longer (or raises its power) until the loss is made up.
> - **Disturbance 2: supply-voltage fluctuation.**
> 	The **power of the electric coil changes with the voltage**, so the plate temperature **moves above or below the set value**; too high a temperature can **scorch the fabric**, and too low a temperature gives **poor ironing**.
> 	The regulator detects the change in temperature and **adjusts the coil's power or on-time** to bring it back.

### 2025 卷 Q1(d)：减小扰动影响的设计方法（4 分）

> Suggest a suitable control system design approach to minimise the impact of disturbances affecting the temperature control performance of an electric iron, and briefly explain how it compensates for them. [4]

电熨斗本来就是闭环，所以要写的是怎样把闭环做得更强。
办法有三种，图里用 ①②③ 标出各改在哪里：
![[A-I 前馈与反馈.png|620]]
图里 $r$ 是设定值，$e$ 是误差，$u$ 是控制信号，$y$ 是输出，$w$ 是扰动。

**① 加大控制器的增益。** 增益（gain）是输出除以输入。
增益越大，同样的误差引起的纠正越强，底板偏得越少。

能少偏多少，可以算出来。
沿回路走一圈，各方框的增益相乘，叫**回路增益**（loop gain）$L$。
扰动本来让输出偏 $d$；加上反馈，输出偏了 $Y$，反馈就减掉 $LY$。
所以 $Y=d-LY$，解出来是 $Y=\dfrac{d}{1+L}$。

增益也不能太大，太大会来回振荡，甚至不稳定。

**② 加积分作用**（integral action）。
保温要一直通电。
控制器如果只按误差的大小通电，误差变成零，电就断了，所以总要差一点。
停稳以后仍然差的这一点，叫**稳态误差**（steady-state error）。

积分作用把误差累加起来。
只要还差一点，通电就继续增加，直到误差是零。

**③ 加前馈**（feedforward）。
电源电压能直接测到，电压一变就马上补偿，不等底板变凉。

三个名字：
- 按误差的大小出力，叫比例作用（proportional action，P）。
- 加上积分作用（I），叫 PI 控制器。
- 再加微分作用（derivative action，D），叫 PID 控制器。
	微分作用按误差变化的快慢出力，用来压住振荡。

答案里先写反馈加 PI 或 PID，再说增益和积分各起什么作用，最后补一句前馈。

> [!success] 考场答案
> - Use **feedback (closed-loop) control with a PI or PID controller** acting on the **error** between the set and the measured sole-plate temperature.
> - Any disturbance that moves the temperature produces an **error**; the controller **changes the coil power to cancel it**, so the temperature returns to the set value.
> - A **higher controller gain** (within the limit set by stability) **reduces the effect of a disturbance** on the temperature, and **integral action removes the steady-state error** left by a constant disturbance such as a cold load.
> - A **feedforward** term can be added: a measurable disturbance such as a supply-voltage change is **compensated as soon as it occurs**, before the temperature is affected.

### Tutorial A Q1(a)：恒温器的抗扰，以及完美抗扰为什么还不够

> A room thermostat is used to maintain a comfortable indoor temperature despite changes in occupancy and weather conditions.
> (a) (i) Explain the concept of disturbance rejection in the context of a room thermostat.
> Provide two examples of disturbances and discuss how the control system responds to them. [3]
> (ii) A thermostat that perfectly rejects disturbances may still be considered unsatisfactory by occupants.
> Explain why this might occur and suggest one improvement to the control strategy. [2]

(i) 和 2023 卷那道题一样，只是要两个扰动。
挑一个让室温下降的（室外降温），一个让室温上升的（屋里人变多），正好说明误差可正可负，纠正也有两个方向。

(ii) 问：抗扰做得很完美，住户为什么还不满意？
抗扰只管一个数，就是传感器量到的室温。
人觉得舒不舒服，不只看这个数：
- 开关式的暖气一会儿全开，一会儿全关，有响声，风也一阵热一阵凉。
- 湿度、冷墙、穿堂风，温控器都量不到。

改进只要写一项：把开关式换成连续调节的 PI 控制，暖气的功率平滑地变。

> [!success] 考场答案
> (i) 抗扰的含义、两个扰动和系统的响应：
> - **Disturbance rejection** means that the thermostat loop **keeps the room temperature at the setpoint despite disturbances**, i.e. inputs that the controller does not choose, such as the weather or the number of occupants.
> - **Example 1: a drop in the outdoor temperature** (or an open window) increases the heat loss.
> 	The temperature **falls**, the **error $e=r-y$ becomes positive**, and the controller **increases the heating** until the temperature returns to the setpoint.
> - **Example 2: more occupants** (or direct sunlight) add heat.
> 	The temperature **rises**, the error becomes negative, and the controller **reduces or switches off the heating**.
> - The loop does not need to know the cause: any disturbance shows up as a **change in the measured temperature**, and **feedback** corrects it; its effect on the output is reduced by the factor $1+L$, where $L$ is the loop gain.
>
> (ii) 不满意的原因和一项改进：
> - Disturbance rejection only constrains the **measured air temperature**, not how comfortable the room feels or how the heater behaves.
> - With **on–off control** the heater **switches on and off frequently**, so even when disturbances are rejected the occupants notice **noise and alternating hot and cool air**; the sensor also **does not capture comfort**, such as humidity, cold walls and windows, and draughts.
> - **Improvement**: use **continuous (PI) control** that **modulates the heating power smoothly** instead of switching on and off, which removes the switching ripple.

> 讲义里的详细版：[[A-I 控制系统导论#4.1 扰动从哪里来|扰动从哪里来]]、[[A-I 控制系统导论#4.2 抗扰|抗扰]]、[[A-I 控制系统导论#4.4 把扰动的影响压得更小|把扰动的影响压得更小]]。

## A4 零极点、稳定性与设计建议

两份卷考过 3 问，共 14 分：画零极点图并判稳，给质量-弹簧-阻尼系统提设计建议，判断增益增大时系统稳不稳。

### 极点决定系统稳不稳

**传递函数**（transfer function）$H(s)$ 是输出的拉普拉斯变换除以输入的拉普拉斯变换。
它是一个分式，分子、分母都是 $s$ 的多项式：
- 让分子等于零的 $s$，叫**零点**（zero）。
- 让分母等于零的 $s$，叫**极点**（pole）。

敲系统一下，看它自己怎样动。
传递函数能拆成几个简单的分式相加，每个极点 $p$ 对应一个 $\dfrac{1}{s-p}$，变回时间就是一项 $e^{pt}$：
- 极点是 $-2$，就有一项 $e^{-2t}$，很快变成零。
- 极点是 $2$，就有一项 $e^{2t}$，越来越大。
- 极点是一对复数 $\sigma\pm j\omega$，输出就按 $e^{\sigma t}$ 变小或变大，同时以频率 $\omega$ 来回振荡。

把极点画在平面上，横轴是实部，竖轴是虚部，这个平面叫 $s$ 平面。
极点在哪里，输出就是什么样子：
![[A-II 极点位置与冲激响应.png]]
- 实部小于零，在**左半平面**（left half-plane）：越来越小。
- 实部等于零，在虚轴上：不变小，也不变大。
- 实部大于零，在**右半平面**（right half-plane）：越来越大。

所以**所有极点都在左半平面，系统才稳定**（stable）。
零点只改变每一项有多大，和稳不稳没有关系。

### 2023 卷 Q1(c)：画零极点图并判稳（6 分）

> Draw the pole-zero diagram for the following transfer function.
> Also, determine the stability of the system. [6]
> $$
> H(s)=\frac{(s+1)(s+3)}{(s+2)(s^2+2s+2)}
> $$

**第 1 步，求零点。** 分子等于零：$(s+1)(s+3)=0$，零点是 $-1$ 和 $-3$。

**第 2 步，求极点。** 分母等于零，分两个因子看：
- $s+2=0$，得 $s=-2$。
- $s^{2}+2s+2=0$，配方：$s^{2}+2s+2=(s^{2}+2s+1)+1=(s+1)^{2}+1$。
	所以 $(s+1)^{2}=-1$，开方得 $s+1=\pm j$，$s=-1\pm j$。

**第 3 步，画图。** 横轴是实轴，竖轴是虚轴，都标上刻度。
零点画 ○，极点画 ×，复数极点上下对称：
![[A-II 2023 卷 Q1c 零极点图.png|560]]

**第 4 步，判稳。** 三个极点的实部是 $-2$、$-1$、$-1$，都小于零，都在左半平面，所以稳定。
结论里要写出每个极点的实部，只写一个 stable 不够。

> [!success] 考场答案
> - **Zeros** (roots of the numerator): $s=-1$ and $s=-3$.
> - **Poles** (roots of the denominator): $s=-2$ and $s=-1\pm j$, from $s^{2}+2s+2=(s+1)^{2}+1=0$.
> - **Pole-zero diagram** (real and imaginary axes with a scale): **zeros ○** at $-1$ and $-3$ on the real axis, **poles ×** at $-2$ on the real axis and at $-1\pm j$.
> - **All poles lie in the left half of the $s$-plane** (real parts $-2$, $-1$, $-1$), so the system is **stable**; the zeros do not affect stability.

### 质量、弹簧、阻尼各管什么

2023 卷 Q3(d) 的对象，是一个用弹簧和阻尼器连着的质量块。
先看这三个零件怎样影响运动。

质量块离开平衡位置的距离记作 $y$。
它受三个力：
- 外力 $u$ 往前推。
- 弹簧往回拉，拉力是 $ky$。
	$k$ 是弹簧有多硬。
- 阻尼器往回拖，拖力是 $b\dot{y}$。
	$b$ 是阻尼系数。
	阻尼器像装满油的打气筒，动得越快，往回拖得越用力。

质量乘加速度等于合力，$m\ddot{y}=u-ky-b\dot{y}$，移项得 $m\ddot{y}+b\dot{y}+ky=u$。

求传递函数时，每求一次导换成乘一个 $s$，变换以后的量写成大写字母，所以 $(ms^{2}+bs+k)\,Y=U$：
$$
G(s)=\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
$$

看它动得好不好，用**阶跃输入**（step input）来试：推力突然加上，以后不变。
质量块最后停在的位置，叫终值。
冲过终值的部分，叫**超调**（overshoot）。

分母是 $s$ 的二次式，这样的系统叫二阶系统。
二阶系统的分母都写成统一的样子 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$，两个参数各管一件事：
- $\omega_n$ 是**无阻尼自然频率**（undamped natural frequency），管快慢。
	$\omega_n$ 越大，动得越快。
- $\zeta$ 是**阻尼比**（damping ratio），管冲过头多少。
	$\zeta$ 越小，超调越大，大小由 $M_p=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}$ 算。
	常取 $\zeta\approx0.7$，代进去超调是 4.6 %；$\zeta$ 再大，上升就慢了。

两个系统对比着看：
![[A-II 二阶极点与阶跃响应.png]]
左图是极点，极点到原点的距离就是 $\omega_n$。
右图是对阶跃输入的输出，$M_p$ 就是超调。
两对极点的实部都是 $-3.5$，所以两条曲线收拢得一样快，灰虚线画的就是这个速度。

黑线 $\zeta=0.7$，几乎不冲过头。
蓝线换了更硬的弹簧，$\omega_n$ 变大，上升更快；但 $\zeta$ 降到 0.35，代进 $M_p$ 的公式，冲过头 31 %。

再把 $ms^{2}+bs+k$ 除以 $m$，得 $s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$，和统一的样子逐项对照：
- $\omega_n^{2}=\dfrac{k}{m}$，所以 $\omega_n=\sqrt{\dfrac{k}{m}}$。
- $2\zeta\omega_n=\dfrac{b}{m}$，所以 $\zeta=\dfrac{b}{2m\omega_n}=\dfrac{b}{2\sqrt{mk}}$。

### 2023 卷 Q3(d)：质量-弹簧-阻尼系统的设计建议（3 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (d) Provide recommendations for designing the system shown in Figure Q3 with desired stability and response characteristics. [3]

卷面上的 Figure Q3：
![[真题 2023 卷 Figure Q3.png|220]]

(a)–(c) 已经求出 $G(s)=\dfrac{1}{ms^{2}+bs+k}$。
3 分写三条，每条管一件事：
- **稳定**：$m$、$b$、$k$ 都取正数，两个极点就都在左半平面。
	阻尼不能省，$b=0$ 时会一直晃下去。
- **快慢和超调**：弹簧硬一些、质量轻一些，$\omega_n=\sqrt{k/m}$ 变大，反应变快。
	弹簧变硬，$\zeta=\dfrac{b}{2\sqrt{mk}}$ 会变小，冲得更高，所以阻尼要跟着加大，保持 $\zeta\approx0.7$。
	这一句最容易漏。
- **停在哪里**：恒力 $F_0$ 推着，停下来以后弹簧的拉力 $ky$ 正好等于 $F_0$，所以停在 $F_0/k$。
	如果 $m$、$b$、$k$ 都改不了，就加反馈，把极点挪到想要的位置。

> [!success] 考场答案
> - **Stability**: with $G(s)=\dfrac{1}{ms^{2}+bs+k}$, both poles lie in the **left half-plane** when **$m$, $b$ and $k$ are all positive**.
> 	With $b=0$ the poles are on the imaginary axis and the mass **oscillates without decay**, so **damping must be included**.
> - **Response**: the **natural frequency** $\omega_n=\sqrt{k/m}$ sets the speed, so a **stiffer spring or a lighter mass** gives a **faster response**.
> 	The **damping ratio** $\zeta=\dfrac{b}{2\sqrt{mk}}$ sets the overshoot: choose $b$ for **$\zeta\approx0.7$** (about 4.6 % overshoot); a stiffer spring lowers $\zeta$, so **$b$ must grow with $\sqrt{k}$**.
> - **Steady state and control**: a constant force $F_0$ gives a final deflection $F_0/k$, so $k$ also sets the static deflection.
> 	If $m$, $b$ and $k$ cannot be changed, use **feedback control to place the closed-loop poles** at the desired positions.

### 2025 卷 Q3(b)(iii)：增益 k 从 0 增到 10 时的稳定性（5 分）

> Given the tuneable control system shown in Figure 3b,
> (iii) Comment on the stability of the system for tuneable control system as the control gain $k$ is increased from 0 to 10. [5]

按原卷 Figure 3b 重画的方框图：
![[A-II 2025 卷 Q3b 方框图.png]]

看到"可调增益"，不要急着说调大就能稳。
先求传递函数，看 $k$ 出现在哪里。

求传递函数，就是把方框一个一个合并，只用三条规则：
![[A-II 方框图三条规则.png|520]]
- 首尾相接的相乘，并排的相加。
- 一去一回的负反馈合成 $\dfrac{G}{1+GH}$，$G$ 是去的路上的方框，$H$ 是回来的路上的方框。

每合并一次，图就重画一次。

**第 1 步，黄色框里是一个负反馈，合成一个方框。**
![[A-II 2025 卷 Q3b 化简 1.png|620]]
从 $u$ 走到 $x_1$，经过 $\dfrac{1}{s+3}$；从 $x_1$ 回到求和点，经过 $\dfrac{1}{s-2}$。
代入 $\dfrac{G}{1+GH}$，$G=\dfrac{1}{s+3}$，$H=\dfrac{1}{s-2}$，分子、分母同乘 $(s+3)(s-2)$：
$$
\frac{X_1}{U}=\frac{\dfrac{1}{s+3}}{1+\dfrac{1}{(s+3)(s-2)}}=\frac{s-2}{(s+3)(s-2)+1}=\frac{s-2}{s^{2}+s-5}
$$
这里不能用 $\dfrac{L}{1+L}$，那个公式只用于回来的路上没有方框的情形。

**第 2 步，蓝色框里是并联，相加。**
![[A-II 2025 卷 Q3b 化简 2.png|620]]
从 $x_1$ 到 $y$ 有两条路：上面一条直接过去，等于乘 1；下面一条经过 $\dfrac{1}{s-2}$ 和 $k$，乘 $\dfrac{k}{s-2}$。
两条路相加：
$$
1+\frac{k}{s-2}=\frac{s-2+k}{s-2}
$$

**第 3 步，剩下两个方框串联，相乘。**
![[A-II 2025 卷 Q3b 化简 3.png|620]]
$s-2$ 上下约掉：
$$
\frac{Y}{U}=\frac{s-2}{s^{2}+s-5}\cdot\frac{s-2+k}{s-2}=\frac{s-2+k}{s^{2}+s-5}
$$

分母里没有 $k$。
$k$ 只在分子里，只能移动零点；极点是分母的根，$k$ 怎样调都不动。
第 1 步的图里也看得出来：$k$ 接在黄色框的外面，信号经过 $k$ 就去了输出，不再绕回来。

**第 4 步，求极点。** $s=\dfrac{-1\pm\sqrt{1+20}}{2}$，即 $1.79$ 和 $-2.79$。
$1.79$ 在右半平面，所以 $k$ 从 0 调到 10，系统一直不稳定。

还有一个陷阱。
$k\approx0.21$ 时，零点 $2-k$ 正好也是 $1.79$，把不稳定的极点约掉，分式看上去是稳定的。
可是 $X_1=\dfrac{s-2}{s^{2}+s-5}\,U$，分母里还有 $1.79$ 这个极点。
方框里面的 $x_2$、$x_1$ 仍然在变大，只是在输出 $y$ 里正好抵消。
判断稳不稳，要看约分以前的分母。

> [!success] 考场答案
> - The inner loop is a **negative feedback loop** with forward block $\dfrac{1}{s+3}$ and feedback block $\dfrac{1}{s-2}$:
> 	$\dfrac{X_1}{U}=\dfrac{\frac{1}{s+3}}{1+\frac{1}{(s+3)(s-2)}}=\dfrac{s-2}{s^{2}+s-5}$.
> - From $x_1$ to $y$ there are two **parallel** paths, $1$ and $\dfrac{k}{s-2}$, so $\dfrac{Y}{X_1}=\dfrac{s-2+k}{s-2}$ and the **transfer function** is $H(s)=\dfrac{Y}{U}=\dfrac{s+k-2}{s^{2}+s-5}$.
> - The **denominator** $s^{2}+s-5$ (the **characteristic polynomial**) **does not contain $k$**: the gain $k$ lies **outside the feedback loop** and only moves the **zero** at $s=2-k$.
> - The **poles** are $s=\dfrac{-1\pm\sqrt{21}}{2}$, i.e. $1.79$ and $-2.79$, so **one pole is in the right half-plane**.
> - Hence the system is **unstable for every value of $k$ from 0 to 10**: increasing $k$ only moves the zero from $s=2$ to $s=-8$ and **cannot stabilise** the system.
> - **Remark**: at $k=\dfrac{5-\sqrt{21}}{2}\approx0.21$ the zero $s=2-k$ **cancels the unstable pole** and $H(s)$ reduces to $\dfrac{1}{s+2.79}$.
> 	The unstable mode $e^{1.79t}$ is **still present in $x_1$ and $x_2$** (it cannot be seen in $y$), so the system remains **internally unstable**.

> 讲义里的详细版：[[A-II 系统响应与稳定性#4.4 画零极点图并判稳|画零极点图并判稳]]、[[A-II 系统响应与稳定性#4.7 用极点指导设计|用极点指导设计]]、[[A-II 系统响应与稳定性#6.5 增益挪不动极点的情形|增益挪不动极点的情形]]。

## A5 控制目标、跟踪、调节器与伺服系统

两份卷考过 3 问，共 10 分，都是用自己的话说清概念，再配一个例子。

### 四条要求，两类系统

控制系统做得好不好，看四条，英文说法答题时可以直接用：
- **稳定性**（stability）：输出不会越摆越大。
	The system must be **stable at all times**.
- **跟踪**（tracking）：输出跟着参考输入走，参考输入就是 A1 里的设定值。
	The output must **follow the reference input** as closely as possible.
- **抗扰**（disturbance rejection）：扰动来了，输出也偏得很少。
	The output must be **as insensitive as possible to disturbances**.
- **鲁棒性**（robustness）：模型不完全准、系统用久了有变化，前三条仍然成立。
	These goals must **still be met when the model is not completely accurate**.

按参考输入变不变，控制系统分成两类：

| | **调节器**（regulator） | **伺服系统**（servo system） |
| --- | --- | --- |
| 参考输入 | 固定不变 | 一直在变 |
| 主要任务 | 抗扰：扰动来了，输出还留在原来的值上 | 跟踪：参考输入变到哪里，输出就跟到哪里 |
| 例子 | 恒温器，设定温度一直是 22 °C | 雷达天线，一直对准飞行中的飞机 |

### 2022 卷 Q1(d)：调节器与伺服系统（4 分）

> Describe the key difference between regulators and servo systems, giving an example for each. [4]

区别只有一句话：参考输入变不变。
把这句写清，再说各自的主要任务，最后各举一个例子。
例子里要点明参考输入：恒温器的设定温度不变，机械臂要跟着变化的指令走。

举例要挑任务单一的系统。
巡航控制两种任务都有：平时抗扰，改设定车速时要跟踪。
拿它举例，反而说不清。

> [!success] 考场答案
> - **Key difference**: a **regulator** keeps the output at a **constant (or rarely changed) desired value**, so its main task is **disturbance rejection**; a **servo system** makes the output **follow a time-varying reference input**, so its main task is **tracking**.
> - **Example of a regulator**: a **room thermostat** holds the temperature at the set value (the reference is fixed) while an open window or a change in the weather acts as a disturbance.
> - **Example of a servo system**: a **robot arm** (or a **radar antenna**) whose position must **follow a moving command**; the reference changes with time and the output has to track it.

### 2024 卷 Q1(b)：自适应巡航的控制目标与跟踪（6 分）

> In modern vehicles equipped with adaptive cruise control, the system automatically adjusts the car's speed to maintain a safe following distance from the vehicle ahead.
> (i) Identify the control objective in this system and explain how the system achieves this objective using feedback control. [3]
> (ii) Describe how the concept of "tracking" applies to this system, and provide an example of how the system might respond if the vehicle in front suddenly slows down. [3]

先认清控制的是哪个量。
题干说 adjusts the car's speed to maintain a safe following distance：目的是**保持车距**，调车速只是手段。
控制目标如果写成"保持设定车速"，第一句就错了。

回路画出来是这样：
![[答案 A 自适应巡航.png]]
输出是两车的实际距离，雷达负责测量，参考输入是要求的安全距离。
红色箭头是前车的速度。
对车距来说，它是扰动；对本车的车速来说，它是要跟上的目标。

**(i) 控制目标和反馈。** 先写控制目标，再走一圈：雷达量实际距离，和安全距离比较得到误差，控制器算出油门或刹车的命令，车速改变，距离跟着改变。

**(ii) 跟踪。** 跟踪的意思是输出一直贴住参考输入，在这里就是实际距离贴住安全距离。
前车的速度一直在变，要让距离不变，本车的速度就得跟着前车变。

再写前车突然减速的例子，按先后写成一条链：
前车减速 → 两车靠近 → 雷达量到距离小于安全距离 → 控制器减油门或刹车 → 本车减速 → 距离回到安全距离，此后按前车的新速度走。

> [!success] 考场答案
> (i) 控制目标和反馈：
> - **Control objective**: to **keep a safe following distance** from the vehicle ahead; the safe distance is the **desired output (reference input)** and the actual distance is the controlled output.
> - A **radar (or camera) sensor measures the actual distance** and feeds it back; the controller **compares it with the desired distance** to get the **error** and computes a **throttle or brake command**.
> - The **engine and brakes (actuators)** change the car's speed, which changes the distance; the distance is measured again, so the loop **keeps correcting the error**: if the gap is too small the car slows down, and if it is too large the car speeds up.
>
> (ii) 跟踪和前车减速：
> - **Tracking** means that the **output follows the reference input as closely as possible**.
> 	In adaptive cruise control (ACC) the reference input is the **desired (safe) following distance** and the output is the **actual distance to the vehicle ahead**.
> - The distance can only be held if the car **matches the speed of the vehicle ahead**: the **lead vehicle's speed acts as a time-varying reference** that the car's speed must **track**.
> - **Example**: when the vehicle in front suddenly slows down, the **radar measures the gap shrinking** below the desired distance, the controller **reduces the throttle or applies the brakes**, and the car **decelerates until the gap returns to the desired distance**.
> 	It then keeps pace with the slower vehicle.

> 讲义里的详细版：[[A-II 系统响应与稳定性#1.2 调节器与伺服系统|调节器与伺服系统]]、[[A-II 系统响应与稳定性#1.3 例：自适应巡航|例：自适应巡航]]。

## A6 频率响应

2024 卷考过 1 问，6 分：求 LRC 电路的幅值和相位。

### 频率响应是什么

给系统送一个正弦输入，等它平稳下来，输出也是同样频率的正弦，只有两处不同：振幅变了，时间上落后了。
![[A-II 正弦输入的稳态输出.png]]
左边灰线是输入，彩色线是输出。
上面一幅变化慢，输出小一点、晚一点；下面一幅快 10 倍（看横轴的刻度），输出又小又晚。

- 输出的振幅是输入的几倍，叫**幅值**（magnitude）。
- 输出比输入提前多少度，叫**相位**（phase），一个周期算 $360^{\circ}$。
	落后就是负的。

两个数都随频率变化，怎样变化就叫**频率响应**（frequency response）。
图的右边画的就是频率响应：上面一条是幅值，下面一条是相位。

求法只有一句话：**把传递函数里的 $s$ 换成 $j\omega$**，得到一个复数 $H(j\omega)$。
它的模就是幅值，它的角就是相位。
	原因：正弦只振荡，不变大也不变小，对应的 $s$ 实部是零，正好是 $j\omega$。

复数 $a+jb$（$b>0$）的模和角这样算：
- 模是 $\sqrt{a^{2}+b^{2}}$。
- $a>0$ 时，角是 $\arctan\dfrac{b}{a}$。
- $a=0$ 时，角是 $90^{\circ}$。
- $a<0$ 时，角是 $180^{\circ}-\arctan\dfrac{b}{\lvert a\rvert}$。

分式的模是分子的模除以分母的模，分式的角是分子的角减去分母的角。

### 2024 卷 Q2(b)(iii)：LRC 电路的频率响应（6 分）

> Figure 2 illustrates an inductor-resistor-capacitor (LRC) circuit driven by a voltage input $V_i(t)$.
> iii.) Determine the frequency response of the system in terms of magnitude and phase. [6]

按原卷 Figure 2 重画的电路，输出是电容两端的电压：
![[A-II RLC 电路图.png|560]]

前两问已经求出传递函数 $H(s)=\dfrac{1}{LCs^{2}+RCs+1}$，过程在 [[题目 B 物理系统建模#B2 电路的微分方程与传递函数|题目 B 的 B2]]。

**第 1 步，代入 $s=j\omega$。** $s^{2}=(j\omega)^{2}=-\omega^{2}$，所以 $LCs^{2}+1$ 变成 $1-LC\omega^{2}$，是实部；$RCs$ 变成 $jRC\omega$，是虚部：
$$
H(j\omega)=\frac{1}{(1-LC\omega^{2})+jRC\omega}
$$

**第 2 步，求幅值。** 分子的模是 1，分母的模是实部平方加虚部平方，再开根号：
$$
\lvert H(j\omega)\rvert=\frac{1}{\sqrt{(1-LC\omega^{2})^{2}+(RC\omega)^{2}}}
$$

**第 3 步，求相位。** 分子是 1，角是 $0^{\circ}$，所以相位等于分母的角取负号。
分母的虚部 $RC\omega$ 总是正的，实部 $1-LC\omega^{2}$ 却会变号。
分界在 $LC\omega^{2}=1$，也就是 $\omega=\dfrac{1}{\sqrt{LC}}$，所以要分三段写：

| 频率 | 分母的实部 | 相位 |
| --- | --- | --- |
| $\omega<\dfrac{1}{\sqrt{LC}}$ | 正 | $-\arctan\dfrac{RC\omega}{1-LC\omega^{2}}$ |
| $\omega=\dfrac{1}{\sqrt{LC}}$ | 0 | $-90^{\circ}$ |
| $\omega>\dfrac{1}{\sqrt{LC}}$ | 负 | $-180^{\circ}+\arctan\dfrac{RC\omega}{LC\omega^{2}-1}$ |

最容易错的是第三段。
实部变负以后还用第一段的公式，会算出正的相位，差了 $180^{\circ}$。

**第 4 步，说出它是什么样的系统。**
先看两头：
- 频率很低，$\omega\to0$：幅值是 1，相位是 $0^{\circ}$，信号原样通过。
- 频率很高，$\omega\to\infty$：幅值趋向 0，相位趋向 $-180^{\circ}$，信号传不过去。

中间 $\omega=\dfrac{1}{\sqrt{LC}}$ 处，分母的实部是零，只剩虚部 $RC\omega=\dfrac{RC}{\sqrt{LC}}$，所以幅值是 $\dfrac{\sqrt{LC}}{RC}=\dfrac{1}{R}\sqrt{\dfrac{L}{C}}$，相位是 $-90^{\circ}$。

低频通过、高频通不过，叫**低通**（low-pass）系统：
![[A-II RLC 电路的频率响应.png|540]]
图里 $\omega_n=\dfrac{1}{\sqrt{LC}}$，所取的数值使 $\dfrac{1}{R}\sqrt{\dfrac{L}{C}}=2$，所以中间鼓起来，比 1 还大。
$R$ 越小，鼓得越高；两头不变，仍然是低通。

> [!success] 考场答案
> - From (ii), $H(s)=\dfrac{V_o(s)}{V_i(s)}=\dfrac{1}{LCs^{2}+RCs+1}$.
> 	**Frequency response**: put $s=j\omega$, so $H(j\omega)=\dfrac{1}{(1-LC\omega^{2})+jRC\omega}$.
> - **Magnitude**: $\lvert H(j\omega)\rvert=\dfrac{1}{\sqrt{(1-LC\omega^{2})^{2}+(RC\omega)^{2}}}$.
> - **Phase**: $\varphi(\omega)=-\tan^{-1}\dfrac{RC\omega}{1-LC\omega^{2}}$ for $\omega<\dfrac{1}{\sqrt{LC}}$, $\varphi=-90^{\circ}$ at $\omega=\dfrac{1}{\sqrt{LC}}$, and $\varphi(\omega)=-180^{\circ}+\tan^{-1}\dfrac{RC\omega}{LC\omega^{2}-1}$ for $\omega>\dfrac{1}{\sqrt{LC}}$.
> - **Limits**: $\lvert H\rvert\to1$ and $\varphi\to0^{\circ}$ as $\omega\to0$; $\lvert H\rvert=\dfrac{1}{R}\sqrt{\dfrac{L}{C}}$ and $\varphi=-90^{\circ}$ at $\omega=\dfrac{1}{\sqrt{LC}}$; $\lvert H\rvert\to0$ and $\varphi\to-180^{\circ}$ as $\omega\to\infty$.
> 	The circuit is a **low-pass** system.

> 讲义里的详细版：[[A-II 系统响应与稳定性#7.2 把 H(s) 里的 s 换成 jω，算出频率响应|把 H(s) 里的 s 换成 jω，算出频率响应]]、[[A-II 系统响应与稳定性#7.3 例：RLC 电路|例：RLC 电路]]。

## A7 方框图化简：开环与闭环传递函数

2024 卷考过 1 问，4 分。
Tutorial A 用同一张图又问了一遍，另外还有一道比例控制的。

### 三条化简规则

方框里写的是传递函数，信号经过方框就乘上它。
几个方框可以合成一个：
![[A-II 方框图三条规则.png|640]]
- **串联**（series）：一个接一个经过，相乘。
- **并联**（parallel）：同一个信号分头经过，再加起来，相加。
- **负反馈**（negative feedback）：去的路上有方框 $G$，回来的路上有方框 $H$，合成 $\dfrac{G}{1+GH}$。
	分子是走到输出经过的方框，分母是 1 加上绕一圈经过的方框。

第三条是这样来的。
圆圈出来的是 $R-HY$，乘上 $G$ 就是输出：
$$
Y=G\,(R-HY)=GR-GHY
$$
把 $GHY$ 移到左边，$(1+GH)\,Y=GR$，两边除以 $(1+GH)\,R$，就得到 $\dfrac{Y}{R}=\dfrac{G}{1+GH}$。

题目问开环传递函数、闭环传递函数，要先分清各走哪一段：
![[A-II 剪断回路.png]]
- **前向传递函数**（forward transfer function，左图）：从圆圈走到输出，经过的方框相乘，是 $G$。
- **开环传递函数**（open-loop transfer function，中图）：在反馈线回到圆圈以前剪断，从圆圈走到剪断的地方，经过的方框全部相乘，是 $GH$。
	开环说的是回路没有接上，不是不算反馈那条路，所以 $H$ 也要乘进去。
- **闭环传递函数**（closed-loop transfer function，右图）：回路接上以后，从 $R$ 到 $Y$，是 $\dfrac{G}{1+GH}$。

让你写开环传递函数的几道题，回来的路上都没有方框，输出直接送回来减掉，$H=1$，叫**单位负反馈**（unity negative feedback）：
![[A-II 单位负反馈.png|640]]
这时 $GH$ 就等于 $G$，所以开环传递函数就是上面那一排方框相乘，记作 $L(s)$。
闭环传递函数就是 $T(s)=\dfrac{L(s)}{1+L(s)}$。

### 2024 卷 Q1(c)：PD 控制回路的开环与闭环传递函数（4 分）

> Determine the open-loop transfer function (i.e. transfer function excluding the unity feedback) for the system shown in Figure 1 and hence obtain an expression for the closed-loop transfer function (i.e. including the unity feedback). [4]

卷面上的 Figure 1：
![[真题 2024 卷 Figure 1.png]]

分两步化简：
![[A-II 2024 卷 Q1c 方框图.png]]

**第 1 步，开环。** 误差分两路，一路经过 $k_ds$，一路经过 $k_p$，再加起来，是并联，合成 $k_ds+k_p$。
后面接着被控对象（plant，就是 A1 里的过程），是串联，相乘：
$$
L(s)=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}
$$

**第 2 步，闭环。** 代入 $T=\dfrac{L}{1+L}$，分子、分母同乘 $s^{3}+s^{2}+1$，小分式就没有了：
$$
T(s)=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1+(k_ds+k_p)(s+1)}
$$

**第 3 步，展开合并。** $(k_ds+k_p)(s+1)=k_ds^{2}+(k_d+k_p)s+k_p$，加到分母上，同次幂合在一起：
$$
T(s)=\frac{k_ds^{2}+(k_d+k_p)\,s+k_p}{s^{3}+(1+k_d)\,s^{2}+(k_d+k_p)\,s+(1+k_p)}
$$

怕展开错，就代一组数核对。
取 $k_d=3$，$k_p=5$，$s=0.5$：
$L=\dfrac{6.5\times1.5}{1.375}=7.091$，$\dfrac{L}{1+L}=0.8764$；展开式的分子是 9.75，分母是 11.125，相除也是 0.8764。

> [!success] 考场答案
> - The two **parallel** paths $k_d s$ and $k_p$ are added, giving the controller $k_d s+k_p$ (a **PD controller**).
> - In **series** with the plant, the **open-loop transfer function** is $L(s)=\dfrac{(k_d s+k_p)(s+1)}{s^{3}+s^{2}+1}$.
> - For **unity negative feedback**, $Y=L\,(R-Y)$, so the **closed-loop transfer function** is $T(s)=\dfrac{Y(s)}{R(s)}=\dfrac{L(s)}{1+L(s)}$.
> - Substituting and multiplying the numerator and denominator by $s^{3}+s^{2}+1$:
> 	$T(s)=\dfrac{(k_d s+k_p)(s+1)}{s^{3}+s^{2}+1+(k_d s+k_p)(s+1)}=\dfrac{k_d s^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}$.

### Tutorial A Q2(a)(b)：同一张图的标注、控制算法与传递函数

> (a) Consider the control system shown in Figure Q2a.
> Copy it into your answer book, labelling the actual output, control signal, desired output, plant, proportional action and derivative action.
> Also write down the control algorithm. [4]
> (b) Determine the open-loop transfer function for the system shown in Figure Q2a and hence obtain an expression for the closed-loop transfer function. [4]

Tutorial A 的 Figure Q2a，和 2024 卷是同一张图：
![[Tutorial A Figure Q2a.png]]

(a) 多了两样要写的东西：
- **标注**：第一个圆圈出来的是误差。
	$k_ds$ 是微分作用，因为乘 $s$ 就是求导；$k_p$ 是比例作用。
	第二个圆圈把两路加起来，出来的是控制信号，送给被控对象（plant）。
- **控制算法**（control algorithm）：控制器怎样由误差算出控制信号。
	这里是误差乘 $k_p$，加上误差的导数乘 $k_d$，叫 PD 控制。

(b) 和 2024 卷 Q1(c) 一模一样。

> [!success] 考场答案
> (a) 先把 Figure Q2a 抄进答题本，标出六个名字，再写控制算法：
> - **Desired output** $r(t)$: the input entering the **first summing junction** (marked +); the signal leaving this junction is the **error** $e=r-y$.
> - **Derivative action**: the **$k_d s$ block**; **proportional action**: the **$k_p$ block**; both act on $e$ in parallel.
> - **Control signal** $u(t)$: the output of the **second summing junction**, which drives the plant.
> - **Plant**: the block $\dfrac{s+1}{s^{3}+s^{2}+1}$; **actual output** $y(t)$: the plant output, which is **fed back** to the first summing junction.
> - **Control algorithm (PD control)**: $u(t)=k_p\,e(t)+k_d\,\dfrac{\mathrm{d}e(t)}{\mathrm{d}t}$, with $e(t)=r(t)-y(t)$.
>
> (b) 与 2024 卷 Q1(c) 同一张图、同一问：
> - **Open-loop transfer function**: the two parallel paths add to $k_d s+k_p$, in series with the plant, so $L(s)=\dfrac{(k_d s+k_p)(s+1)}{s^{3}+s^{2}+1}$.
> - **Closed-loop transfer function** (unity negative feedback, $Y=L\,(R-Y)$): $T(s)=\dfrac{L(s)}{1+L(s)}=\dfrac{k_d s^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}$.

### Tutorial A Q1(b)(i)(ii)：比例控制加单位负反馈的传递函数

> Consider a unity feedback control system consists of:
> - a proportional controller with gain K;
> - a plant with transfer function $G_P(s)=\dfrac{s+1}{(s^{2}+5s-6)s}$
>
> For this system, determine:
> (i) The open loop transfer function. [1]
> (ii) The closed loop transfer function. [1]

题目描述的回路画出来是这样：
![[答案 A 单位反馈回路.png|520]]

图里的分母已经分解：$s^{2}+5s-6=(s+6)(s-1)$。

控制器只有一个增益 $K$，和被控对象串联，相乘就是开环传递函数。
闭环还是代入 $\dfrac{L}{1+L}$，分子、分母同乘 $s(s^{2}+5s-6)$。

分母展开时看清 $s$ 的系数：$s(s^{2}+5s-6)$ 给出 $-6s$，$K(s+1)$ 给出 $Ks$，合起来是 $(K-6)s$。
这里抄错，A8 里判稳就跟着错。

> [!success] 考场答案
> - (i) $L(s)=K\,G_P(s)=\dfrac{K(s+1)}{s\,(s^{2}+5s-6)}=\dfrac{K(s+1)}{s\,(s+6)(s-1)}$.
> - (ii) For **unity negative feedback**, $T(s)=\dfrac{L(s)}{1+L(s)}=\dfrac{K(s+1)}{s\,(s^{2}+5s-6)+K(s+1)}=\dfrac{K(s+1)}{s^{3}+5s^{2}+(K-6)\,s+K}$.

> 讲义里的详细版：[[A-II 系统响应与稳定性#5.1 三条化简规则|三条化简规则]]、[[A-II 系统响应与稳定性#5.2 例：带 PD 控制器的回路|例：带 PD 控制器的回路]]。

## A8 Routh 阵列与稳定范围

四份卷没有单独考过，Tutorial A 考过。

### 不求根，也能判稳

闭环稳不稳，看闭环传递函数的分母有没有根在右半平面。
三次、四次的式子手算求根很麻烦，**Routh 判据**（Routh stability criterion）只用加减乘除就能判断。

先认两个名字：闭环的分母叫**特征多项式**（characteristic polynomial），令它等于零就是**特征方程**（characteristic equation）。

以 $s^{4}+2s^{3}+3s^{2}+4s+5$ 为例，列一张表，叫 **Routh 阵列**（Routh array）：
![[A-II Routh 阵列的填法.png]]
- ① 前两行抄系数，隔一个抄一个：$1,3,5$ 和 $2,4$。
- ② 往下每个数用它上面两行来算：左下乘右上，减去左上乘右下，再除以左下。
	$s^{2}$ 行第一个数是 $\dfrac{2\times3-1\times4}{2}=1$。
- ③ 同一行往右，换成第 1、3 列，没有数的地方当作 0：$\dfrac{2\times5-1\times0}{2}=5$。
- ④ 照样填到 $s^{0}$ 行：$s^{1}$ 行是 $\dfrac{1\times4-2\times5}{1}=-6$，$s^{0}$ 行是 $\dfrac{(-6)\times5-1\times0}{-6}=5$。

填完只看第一列：**全部大于零，系统就稳定；变几次号，右半平面就有几个根**。
这个例子的第一列是 $1,2,1,-6,5$，变号两次，有两个根在右半平面，不稳定。

### Tutorial A Q1(b)(iii)–(vi)：特征方程、Routh 阵列与 K 的稳定范围

> Consider a unity feedback control system consists of:
> - a proportional controller with gain K;
> - a plant with transfer function $G_P(s)=\dfrac{s+1}{(s^{2}+5s-6)s}$
>
> For this system, determine:
> (iii) The characteristics equation for the system. [1]
> (iv) The Routh array. [2]
> (v) The range of values of K for which the system is stable. [1]
> (vi) Predict how increasing K beyond the stability limit would affect the transient response of the system.
> Justify your answer by referring to pole locations and system behaviour. [1]

(ii) 求出的闭环分母是 $s^{3}+5s^{2}+(K-6)s+K$。

**(iii)** 令分母等于零，就是特征方程。

**(iv)** 列阵列，$K$ 当成普通的数往下算。
前两行抄系数：$1,\ K-6$ 和 $5,\ K$。
$s^{1}$ 行第一个数是 $\dfrac{5(K-6)-1\times K}{5}=\dfrac{4K-30}{5}$，$s^{0}$ 行是 $K$。

**(v)** 让第一列全部大于零：$\dfrac{4K-30}{5}>0$ 得 $K>7.5$；$K>0$ 已经包含在里面。
所以 $K>7.5$ 时稳定。

增益太小反而不稳定，是因为被控对象有一个极点在 $1$，自己就不稳定，要靠足够大的增益把它拉回左半平面。

**(vi)** 看闭环极点怎样随 $K$ 移动：
![[答案 A 极点位置与阶跃响应.png]]
左图黄色的两个点是 $K=7.5$，一对极点正好在虚轴上，输出等幅振荡。

振荡的频率由阵列求。
$K=7.5$ 时 $s^{1}$ 行是零，$s^{2}$ 行是 5 和 7.5，分别是 $s^{2}$ 和 $s^{0}$ 的系数。
写回多项式是 $5s^{2}+7.5$，叫**辅助多项式**（auxiliary polynomial）。
令它等于零，得 $s=\pm j1.225$，频率是 1.225 rad/s。

再看 $K$ 离开 7.5 以后：
- $K$ 比 7.5 小一点，这对极点进入右半平面，越摆越大。
- $K$ 比 7.5 大，极点在左半平面，振荡会消失。
- $K$ 非常大，左图的两条蓝线几乎竖直往上下走，越来越贴近实部是 $-2$ 的竖线，虚部却一直变大。
	所以振得越来越快，却不会更早停下。

答案里举的几个极点，是把 $K$ 代进 $s^{3}+5s^{2}+(K-6)s+K=0$，用计算器解出来的。

题干说 increasing K beyond the stability limit，是把 7.5 当成上限。
这道题的 7.5 是下限：$K$ 增大反而稳定，降到 7.5 以下才不稳定。
答案先点明这一点，再把两个方向都写出来。

> [!success] 考场答案
> - (iii) The **characteristic equation** is the **denominator of $T(s)$ set to zero** (equivalently $1+L(s)=0$): $s^{3}+5s^{2}+(K-6)\,s+K=0$.
> - (iv) The **Routh array**, built from the coefficients $1,\ 5,\ K-6,\ K$:
>
> | Row | Column 1 | Column 2 |
> | --- | --- | --- |
> | $s^{3}$ | $1$ | $K-6$ |
> | $s^{2}$ | $5$ | $K$ |
> | $s^{1}$ | $\dfrac{5(K-6)-1\times K}{5}=\dfrac{4K-30}{5}$ | $0$ |
> | $s^{0}$ | $K$ | |
>
> - (v) The system is stable when **all elements of the first column are positive**: $\dfrac{4K-30}{5}>0$ gives $K>7.5$, and the $s^{0}$ row gives $K>0$.
> 	Hence the system is **stable for $K>7.5$**.
> 	The **lower bound** exists because the open-loop pole at $s=+1$ must be pulled into the left half-plane by enough gain; there is **no upper limit**, because both conditions hold for every $K>7.5$.
> - (vi) The stability limit here is a **lower** bound, $K=7.5$.
> 	At this value the $s^{1}$ row is zero, and the auxiliary polynomial $5s^{2}+7.5=0$ gives a **pair of poles on the imaginary axis** at $\pm j1.225$: a **sustained oscillation** at 1.225 rad/s.
> 	For $K$ just below 7.5 this pair moves into the **right half-plane** (e.g. $0.037\pm j1.174$ at $K=7$), so the transient becomes an **oscillation with growing amplitude**.
> 	For $K>7.5$ the system stays stable and the pair moves away from the imaginary axis (from $-0.04\pm j1.27$ at $K=8$ to $-1.21\pm j2.51$ at $K=20$), so the oscillation **decays faster**.
> 	For very large $K$ (e.g. $-1.99\pm j27.1$ at $K=750$) the **real part saturates near $-2$** while the **imaginary part keeps growing**, so the damping falls and the response **rings more without settling much faster**.

### Tutorial A Q1(d)(i)：把 K 取成 100 倍是否明智

> (d) The system is required to operate safely in an industrial process where sustained oscillations are unacceptable.
> (i) A design engineer proposes selecting K as minimum 100 times the value obtained in part (b).
> Critically evaluate whether this is a sensible design choice. [2]

(b) 问的回路，闭环分母是 $s^{3}+5s^{2}+(K-6)s+K$，由 Routh 阵列求出 $K>7.5$ 才稳定。
100 倍就是 $K=750$，比 7.5 大，所以稳定。
但稳定不等于好用，看右图的红线：
![[答案 A 极点位置与阶跃响应.png]]
- 最高冲到约 1.8，也就是冲过头约 80 %，然后来回振荡很多次。
- 约 2 s 才停稳，也就是进到终值的 ±2 % 以内、不再出来。
	绿线 $K=20$ 要约 3.9 s：$K$ 加到 37.5 倍，停稳的时间只短了一半。

从极点也看得出来。
把 $K=750$ 代进闭环分母，用计算器解出一对极点 $-1.99\pm j27.1$：
- 虚部就是振荡的频率，27 rad/s，很快。
- 阻尼比等于极点离虚轴的距离除以离原点的距离，$\zeta=\dfrac{1.99}{\sqrt{1.99^{2}+27.1^{2}}}\approx0.07$，很小，所以冲得高、停得慢。

增益太大还有三个坏处：
- 传感器的噪声也被放大。
- 执行器的出力到了上限，叫**饱和**（saturation）。
	饱和以后等于增益变小，又往不稳定的 $K<7.5$ 靠。
- 真实装置里有模型没写进去的快速振动，会被激起来。

结论是不明智。
想压住振荡，要改控制器的结构，例如加微分作用。

> [!success] 考场答案
> - The proposal gives $K\ge100\times7.5=750$.
> 	Routh gives stability for every $K>7.5$ with **no upper limit**, so the design is **nominally stable**.
> - But at $K=750$ the dominant closed-loop poles are $-1.99\pm j27.1$, so $\zeta=\dfrac{1.99}{\sqrt{1.99^{2}+27.1^{2}}}\approx0.07$.
> 	The step response **rings at about 27 rad/s** with an **overshoot of about 80 %**; the oscillation decays, but it is **far too lightly damped** for a process where sustained oscillations are unacceptable.
> - The speed gain is small: the real part of the poles has **saturated near $-2$**, so the 2 % settling time only falls from about 3.9 s at $K=20$ to about 2.0 s.
> - High gain also **amplifies sensor noise**, drives the actuator into **saturation** (with this open-loop-unstable plant, saturation lowers the effective gain towards the unstable region $K<7.5$), and excites **unmodelled high-frequency dynamics**.
> - **Conclusion**: **not sensible**; the oscillation should be removed by **compensation** (part (ii)), not by brute-force gain.

> 讲义里的详细版：[[A-II 系统响应与稳定性#6.2 列阵列|列阵列]]、[[A-II 系统响应与稳定性#6.3 增益取多大才稳定|增益取多大才稳定]]。

## A9 微分控制

四份卷没有考过，Tutorial A 考过。

### 微分作用好在哪里，坏在哪里

**微分作用**（derivative action）按误差变化的快慢出力，$u=k_d\,\dfrac{\mathrm{d}e}{\mathrm{d}t}$。
误差正在快速变小，说明输出冲得很快，微分作用就提前收力，像开车快到停止线时先踩刹车。
所以能压住振荡，减小超调。

坏处也来自求导：
- **放大噪声。** 传感器的读数带着很快的小抖动。
	抖得越快，求导以后越大，执行器就跟着乱动。
- **做不出来。** 纯微分的传递函数是 $k_ds$，分子的次数比分母高：频率越高，放大得越多，没有上限，造不出这样的电路。
	只能再加一个滤波（filter），把太快的信号挡住，变成 $\dfrac{k_ds}{1+\tau s}$，$\tau$ 是一段很短的时间。
	滤波又带来一点滞后。
- **微分冲击**（derivative kick）。
	设定值突然一跳，误差也一跳，求导得到一个很大的尖峰，全部送给了执行器。

消除微分冲击有一个简单的办法：不对误差求导，只对输出求导。
$e=r-y$，所以 $\dfrac{\mathrm{d}e}{\mathrm{d}t}=\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}$。
尖峰来自 $\dfrac{\mathrm{d}r}{\mathrm{d}t}$，去掉这一项，只留 $-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$，尖峰就没有了：
![[答案 A 微分冲击.png]]
左图对误差求导，$u$ 冲出一个尖峰。
右图只对输出求导，尖峰没有了，$y$ 照样升到设定值。
	右图的 $u$ 在 0.5 s 仍然跳到 4，那是比例作用 $k_pe$ 跟着误差跳了一下。

### Tutorial A Q1(c)：微分控制的缺点与微分冲击

> (c) Derivative control is often introduced to improve transient performance.
> (i) Discuss two disadvantages of derivative control in practical systems. [2]
> (ii) Sudden changes in the reference input can produce large derivative spikes ("derivative kick").
> Explain how the controller structure can be modified to eliminate this effect. [2]
> (iii) Briefly explain the impact of this modification on disturbance rejection performance. [1]

(i) 两个缺点写放大噪声和做不出纯微分。

(ii) 按上面的办法写：先说明尖峰从哪里来，再写改成只对输出求导。

(iii) 问这样改以后，抗扰有没有变差。
没有变差。抗扰的时候设定值不变，$\dfrac{\mathrm{d}r}{\mathrm{d}t}=0$，改之前和改之后算出来的 $u$ 完全一样。

> [!success] 考场答案
> (i) 两个缺点：
> - **It amplifies high-frequency noise.**
> 	The derivative term has frequency response $k_d\,j\omega$, whose **magnitude $k_d\omega$ grows in proportion to frequency**; measurement noise is mostly high-frequency, so it is **amplified and passed to the actuator**, causing chattering, wear and possibly saturation.
> - **Pure derivative action cannot be built.**
> 	$D(s)=k_d s$ has a numerator of higher order than its denominator (**improper**), so a practical controller adds a **filter pole**, $\dfrac{k_d s}{1+\tau s}$; the filter adds **phase lag** and so gives up part of the benefit of the derivative action.
>
> (ii) 改法：
> - With $u=k_p e+k_d\,\dfrac{\mathrm{d}e}{\mathrm{d}t}$ and $e=r-y$, $\dfrac{\mathrm{d}e}{\mathrm{d}t}=\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}$; a **step in $r$** makes $\dfrac{\mathrm{d}r}{\mathrm{d}t}$ an **impulse**, so $u$ contains a **large spike** (derivative kick).
> - **Modification**: apply the derivative action to the **measured output only**, not to the error (**derivative-on-measurement**): $u=k_p e-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$.
> 	The term $\dfrac{\mathrm{d}r}{\mathrm{d}t}$ disappears, so a **reference step no longer produces a spike**, while the derivative still **damps the motion of the output**.
>
> (iii) 对抗扰的影响：
> - **No impact.**
> 	A disturbance enters through the plant, and while it is being rejected the reference is constant, so $\dfrac{\mathrm{d}r}{\mathrm{d}t}=0$ and $-k_d\dfrac{\mathrm{d}y}{\mathrm{d}t}=k_d\dfrac{\mathrm{d}e}{\mathrm{d}t}$.
> 	The **disturbance-to-output transfer function is unchanged**; only the **response to reference changes** becomes smoother.

### Tutorial A Q1(d)(ii)：同时改善稳定鲁棒性与抗扰的改动

> (d) The system is required to operate safely in an industrial process where sustained oscillations are unacceptable.
> (ii) Without performing additional calculations, propose and justify one modification to the controller or plant that would improve both stability robustness and disturbance rejection. [1]

要一项改动，同时换来两样好处。
加微分作用正好：
- 控制器变成 $K(1+T_ds)$，多了一个零点，把闭环极点往左拉，振荡就被压住了。
	系统离不稳定更远，增益有点变化也不怕，这是稳定鲁棒性。
- 不容易振荡了，增益就可以再开大。
	扰动本来让输出偏 $d$，加上反馈只偏 $\dfrac{d}{1+L}$。
	回路增益 $L$ 越大，偏得越少，这是抗扰。

下图右边，红线是 $K=750$，蓝线是同样的增益加上微分作用，超调从 82 % 降到 1 % 以下：
![[答案 A 极点位置与阶跃响应.png]]

答案里的 phase lead（相位超前）是同一件事的另一种说法：求导让正弦提前 $90^{\circ}$，抵消了回路里的一部分滞后。
lead compensator（超前补偿器）是加了滤波、造得出来的 PD 控制器。

> [!success] 考场答案
> - **Modification**: add **derivative (phase-lead) action**, i.e. replace the P controller with a **PD controller** $K(1+T_d s)$ (derivative time $T_d$) or a **lead compensator**.
> - **Justification**: the extra **zero pulls the closed-loop poles to the left**, so they get **more damping**.
> 	The loop therefore tolerates gain changes and unmodelled lag better, which is **stability robustness**.
> - With the extra damping a **higher loop gain** can be used **without oscillation**, and disturbances are reduced by the factor $1+L$, so **disturbance rejection also improves**.

> 讲义里的详细版：[[A-II 系统响应与稳定性#5.2 例：带 PD 控制器的回路|例：带 PD 控制器的回路]]、[[A-III 增益、根轨迹与系统特性#6 加一个零点，把根轨迹往左拉|加一个零点，把根轨迹往左拉]]。

## A10 根轨迹

四份卷没有考过，Tutorial A 考过：说出根轨迹的定义和性质，判断一个点在不在上面，求分离点和会合点。

### 根轨迹是什么

增益 $K$ 从零增大到无穷，闭环极点在 $s$ 平面上走出的路线，叫**根轨迹**（root locus）。
画根轨迹是为了选 $K$：一眼就能看出 $K$ 调大以后，系统会变快、变得更振荡，还是失去稳定。

以 A8 里的回路为例，沿回路绕一圈，各方框相乘是 $\dfrac{K(s+1)}{s(s-1)(s+6)}$，这叫**开环传递函数**。
先认两种记号：
- **开环极点**：让开环的分母等于零的 $s$，图上画 ×，这里是 $0$、$1$、$-6$。
- **开环零点**：让开环的分子等于零的 $s$，图上画 ○，这里是 $-1$。

下图左边的蓝线就是这个回路的根轨迹：
![[答案 A 极点位置与阶跃响应.png]]
闭环的分母等于开环的分母加分子，$s(s-1)(s+6)+K(s+1)$。
$K=0$ 时只剩开环的分母，所以三个闭环极点从三个 × 出发。
$K$ 增大以后，一个走到 ○，另外两个走向无穷远。

### 哪些点在根轨迹上

任意指一个点 $s$，想知道它会不会是某个 $K$ 的闭环极点，不用求根，看两个条件就行。

开环传递函数写成 $KG(s)H(s)$，$G$ 是被控对象，$H$ 是反馈那条路上的方框，单位负反馈时 $H=1$。
闭环传递函数的分母是 $1+KGH$，闭环极点让分母等于零，也就是 $KGH=-1$。

右边的 $-1$ 是一个复数，模是 1，角是 $180^{\circ}$。
两个复数相等，角和模都要相等，于是得到两个条件：
- **相角条件**（angle condition）：$\angle GH$ 是 $180^{\circ}$ 的奇数倍，这个点才在根轨迹上。
	$K$ 是正数，不改变角，所以只看 $GH$。
- **幅值条件**（magnitude condition）：在根轨迹上的点，对应的增益是 $K=\dfrac{1}{\lvert GH\rvert}$。

先用相角条件判断在不在，在了才用幅值条件算 $K$。

### Tutorial A Q2(c)：根轨迹的定义与关键性质

> (c) What is meant by a root locus?
> Briefly explain key characteristics of the root locus. [4]

4 分，写定义加几条性质。
性质按"从哪里走到哪里"记：
- 从开环极点出发（$K=0$），走到开环零点（$K\to\infty$）。
	零点不够，剩下的走向无穷远。
- 有几个开环极点，就有几条分支。
- 上下对称，因为复数根总是成对出现。
- 实轴上的一段，右边的实数零点和极点一共是奇数个，就属于根轨迹。
- 走向无穷远的分支会越来越贴近几条直线，叫**渐近线**（asymptote）。
	渐近线都从实轴上的 $\sigma_a$ 出发。
	$\sigma_a$ 等于极点之和减零点之和，再除以极点数减零点数。

拿 $\dfrac{K(s+1)}{s(s-1)(s+6)}$ 算一遍：极点是 $-6$、$0$、$1$，零点是 $-1$，$\sigma_a=\dfrac{(-6+0+1)-(-1)}{3-1}=-2$。
两条渐近线的角是 $\pm90^{\circ}$，合成过 $-2$ 的一条竖线，所以 $K$ 很大时，极点的实部停在 $-2$ 附近。

> [!success] 考场答案
> - **Definition**: the root locus is the **path traced in the $s$-plane by the closed-loop poles**, i.e. the roots of the characteristic equation $1+KG(s)H(s)=0$, as a parameter (usually the **gain $K$**) **varies from 0 to $\infty$**.
> 	It shows how stability and the transient response change with the gain.
> - **Branches**: the number of branches equals the number of **open-loop poles $n$**; each branch **starts at an open-loop pole** ($K=0$) and **ends at an open-loop zero or at infinity** ($K\to\infty$).
> - **Symmetry**: the locus is **symmetric about the real axis**, because complex roots occur in conjugate pairs.
> - **Real axis**: a point on the real axis lies on the locus if the **number of real poles and zeros to its right is odd**.
> - **Asymptotes**: with $m$ open-loop zeros, $n-m$ branches go to infinity along asymptotes at angles $\dfrac{180^{\circ}(2k+1)}{n-m}$, which start from $\sigma_a=\dfrac{\sum p_j-\sum z_i}{n-m}$ on the real axis.
> - **Angle and magnitude conditions**: a point $s$ is on the locus if $\angle G(s)H(s)=180^{\circ}(2k+1)$; the gain there is $K=\dfrac{1}{\lvert G(s)H(s)\rvert}$.
> - **Special points**: **breakaway and break-in points** on the real axis, **imaginary-axis crossings** (critical gain and oscillation frequency) and **angles of departure** from complex poles.

### Tutorial A Q2(d)：判点与分离点

> (d) Consider the below system shown in Figure Q2d.
> i.) Find whether the point, s = -1+j1 is on the root locus of the above system. [4]
> ii.) For the same system, find the break-in/breakaway point of the root locus without using differentiation. [4]

Tutorial A 的 Figure Q2d：
![[Tutorial A Figure Q2d.png]]
开环传递函数是 $\dfrac{K(s+1)(s+2)}{(s+3)(s+4)}$，零点 $-1$、$-2$，极点 $-3$、$-4$。

**(i) 判断 $s=-1+j1$ 在不在根轨迹上。**
用相角条件，先求每个因子的角。
因子 $s+3=s-(-3)$，就是从极点 $-3$ 画到 $s$ 的箭头，箭头和正实轴的夹角就是它的角：
![[答案 A 判点的四个向量.png]]

| 因子 | 从哪里画到 $s$ | 箭头 | 角 |
| --- | --- | --- | --- |
| $s+1$ | 零点 $-1$ | $j1$ | $90^{\circ}$ |
| $s+2$ | 零点 $-2$ | $1+j1$ | $45^{\circ}$ |
| $s+3$ | 极点 $-3$ | $2+j1$ | $\arctan\dfrac{1}{2}=26.57^{\circ}$ |
| $s+4$ | 极点 $-4$ | $3+j1$ | $\arctan\dfrac{1}{3}=18.43^{\circ}$ |

零点的角相加，再减去极点的角：$90^{\circ}+45^{\circ}-26.57^{\circ}-18.43^{\circ}=90^{\circ}$。
$90^{\circ}$ 不是 $180^{\circ}$ 的奇数倍，所以不在根轨迹上。
到这里就结束，不要再算 $K$。

**(ii) 不用求导，求分离点和会合点。**
先看要找的是哪两个点：
- **分离点**（breakaway point）：两个闭环极点从两个 × 出发，在实轴上相遇，然后离开实轴，相遇的位置就是分离点。
- **会合点**（break-in point）：两个闭环极点从实轴外回到实轴的位置，此后分别走向两个 ○。

沿实轴看，$K$ 在分离点最大，在会合点最小，所以在这两个点上，$\ln K$ 的导数是零。
把这个导数写出来，就是一条现成的公式，考场上直接用，不用求导：
$$
\sum_i\frac{1}{\sigma-z_i}=\sum_j\frac{1}{\sigma-p_j}
$$
$\sigma$ 是要求的位置，$z_i$ 是开环零点，$p_j$ 是开环极点，所以左边每个零点一项，右边每个极点一项。
零点是 $-1$、$-2$，极点是 $-3$、$-4$，代进去：
$$
\frac{1}{\sigma+1}+\frac{1}{\sigma+2}=\frac{1}{\sigma+3}+\frac{1}{\sigma+4}
$$
两边各自通分：
$$
\frac{2\sigma+3}{(\sigma+1)(\sigma+2)}=\frac{2\sigma+7}{(\sigma+3)(\sigma+4)}
$$
交叉相乘，两边展开：
$$
2\sigma^{3}+17\sigma^{2}+45\sigma+36=2\sigma^{3}+13\sigma^{2}+25\sigma+14
$$
移项得 $4\sigma^{2}+20\sigma+22=0$，除以 2 得 $2\sigma^{2}+10\sigma+11=0$，解出 $\sigma=-3.366$ 和 $-1.634$。

最后分清哪个是哪个：
- $-3.366$ 在两个极点 $-4$、$-3$ 之间。
	两条分支从极点出发，在这里相遇，再离开实轴，是分离点。
- $-1.634$ 在两个零点 $-2$、$-1$ 之间。
	两条分支回到实轴，再分头走向两个零点，是会合点。

整条根轨迹画出来，两问的结论都看得见：
![[答案 A 根轨迹 Q2d.png|560]]
黄色方块是 $-1+j1$，不在蓝线上；两个黑色菱形是分离点和会合点。

> [!success] 考场答案
> (i) 判点：
> - Open-loop zeros $-1$, $-2$ and poles $-3$, $-4$; draw the vector from each zero and pole to $s=-1+j1$.
> - The lengths and angles of the four vectors are:
>
> | Vector | From | $s$ minus start | Length | Angle |
> | --- | --- | --- | --- | --- |
> | $s+1$ | zero $-1$ | $j1$ | $1$ | $90^{\circ}$ |
> | $s+2$ | zero $-2$ | $1+j1$ | $1.414$ | $45^{\circ}$ |
> | $s+3$ | pole $-3$ | $2+j1$ | $2.236$ | $26.57^{\circ}$ |
> | $s+4$ | pole $-4$ | $3+j1$ | $3.162$ | $18.43^{\circ}$ |
>
> - $\angle G(s)H(s)=90^{\circ}+45^{\circ}-26.57^{\circ}-18.43^{\circ}=90^{\circ}$.
> - $90^{\circ}$ is **not an odd multiple of $180^{\circ}$**, so the **angle condition fails**: $s=-1+j1$ is **not on the root locus**, and no $K>0$ places a closed-loop pole there.
>
> (ii) 分离点与会合点：
> - Without differentiation, use $\sum\dfrac{1}{\sigma-z_i}=\sum\dfrac{1}{\sigma-p_j}$: $\dfrac{1}{\sigma+1}+\dfrac{1}{\sigma+2}=\dfrac{1}{\sigma+3}+\dfrac{1}{\sigma+4}$.
> - Combining each side: $\dfrac{2\sigma+3}{(\sigma+1)(\sigma+2)}=\dfrac{2\sigma+7}{(\sigma+3)(\sigma+4)}$.
> 	Cross-multiplying: $(2\sigma+3)(\sigma^{2}+7\sigma+12)=(2\sigma+7)(\sigma^{2}+3\sigma+2)$, i.e. $2\sigma^{3}+17\sigma^{2}+45\sigma+36=2\sigma^{3}+13\sigma^{2}+25\sigma+14$.
> 	The $\sigma^{3}$ terms cancel, leaving $4\sigma^{2}+20\sigma+22=0$, i.e. $2\sigma^{2}+10\sigma+11=0$, so $\sigma=\dfrac{-5\pm\sqrt{3}}{2}$: $\sigma_1=-3.366$ and $\sigma_2=-1.634$.
> - The **real-axis segments** of the locus are $[-4,-3]$ and $[-2,-1]$, where an odd number of real poles and zeros lies to the right; both roots lie on these segments.
> - $\sigma_1=-3.366$ lies between the poles $-4$ and $-3$: it is the **breakaway point**, where the branches from $-3$ and $-4$ meet and leave the real axis, with $K=\dfrac{1}{\lvert G(\sigma_1)H(\sigma_1)\rvert}=0.0718$.
> - $\sigma_2=-1.634$ lies between the zeros $-2$ and $-1$: it is the **break-in point**, where the complex branches return to the real axis before moving to the zeros $-1$ and $-2$, with $K=13.93$.

> 讲义里的详细版：[[A-III 增益、根轨迹与系统特性#2.2 起点是开环极点，终点是开环零点|起点是开环极点，终点是开环零点]]、[[A-III 增益、根轨迹与系统特性#3.3 例：判断两个点|例：判断两个点]]、[[A-III 增益、根轨迹与系统特性#3.4 实轴上哪些段属于根轨迹|实轴上哪些段属于根轨迹]]、[[A-III 增益、根轨迹与系统特性#4.1 分离点与会合点|分离点与会合点]]。
