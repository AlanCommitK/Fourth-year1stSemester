---
status: 已完成
---

# 题目 A 反馈与稳定性

> [!info] 这一篇讲什么
> 从课程 Part A（反馈控制与稳定性，讲义 A-I～A-III）的考题出发，每一类题先把用到的知识讲清楚，再一步步做出来。
> 不看讲义，只看这一篇也能做题。
> 绿色框里的英文是考场答案，可以照着写在卷上；框里的中文只是说明，不用写。
> 标注题例外：答案就是标好名字的图，框里逐条列出的英文只说明每个名字标在哪里，不用抄。
> 绿色框里加粗的是答案的要点短语：往年卷没有官方答案，这些是按题目问的逐点拟的。
> 正文里加粗的是新名词、题目要求标出的名字、小问的标题，以及要记住的结论。
> 2022–2025 四份卷里，这一篇的题合计 99 分，是下表 A1–A7 七行的分数相加：34+17+14+14+10+6+4。
> 题型按分数从高到低排。
> A8–A10（Routh 阵列、微分控制、根轨迹）四份卷没有考过，只在 Tutorial A（课程配套的习题）里出现。

## 题目一览

| 题型 | 考过的题 | 四份卷共几分 |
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
题目拿一个生活里的东西举例：室温控制、电熨斗、打游戏、智能灯。
要做的是三件事：认出系统里的部件；给方框图（把部件画成方框、用线连起来的图）标名字，或者自己画出方框图；说清系统怎样自己纠正。

### 一个闭环里有什么

电熨斗要让底板保持在设定的温度。
它一刻不停地做这几件事：
1. 温度传感器量出底板现在多热。
2. 温控器拿设定的温度减去量到的温度，得到还差多少。
3. 温控器按照差多少，决定电热丝通不通电、通多少电（简单的电熨斗只有通和断两种）。
4. 电热丝通电发热，底板的温度就变了。
5. 回到第 1 步，再量一次。

把这几步画成图，就是**方框图**（block diagram）。
下面这张是 2025 卷 Q1(a) 电熨斗的方框图，名字已经标好：
![[A-I 2025 卷 Q1a 标注答案.png]]
- 方框里的英文：Temperature regulator 是温控器，electric coil 是电热丝，sole plate of iron 是底板，Temperature sensor 是温度传感器。
- 第 1、3、4 步的传感器、温控器、电热丝各画成一个方框；被加热的底板也画成一个方框，它的温度就是要控制的量。
- 第 2 步的减法单独画成左边的圆圈。电熨斗里做减法的其实是温控器，方框图把这一步拆出来画，温控器的方框只管第 3 步。
- 第 5 步的"再量一次"，就是从底板出来、经过传感器、回到圆圈的那一圈线。

方框外面的字是部件和信号的名字。
2025 卷 Q1(a) 要求标出 control signal、desired output、process、actuator 四个，图里把这四个加粗，其余的名字是灰色。

图里有四个方框，每个方框做一件事：

| 方框 | 做什么 | 在电熨斗里 |
| --- | --- | --- |
| **过程**（process） | 被控制的东西（"过程"在这里不是"经过"的意思），要控制的量就是它的 | 底板，要控制的是底板的温度 |
| **执行器**（actuator） | 直接改变这个量 | 电热丝 |
| **传感器**（sensor） | 量出这个量现在是多少 | 温度传感器 |
| **控制器**（controller） | 看还差多少，决定执行器怎样动 | 温控器 |

再看一次这张图，这次看线：
![[A-I 2025 卷 Q1a 标注答案.png]]
图里的线是信号，标了名字的有五条，见下表。
另有两段线不另起名字：执行器到过程的那条线；从输出分叉、往下通到传感器的那一段，送的还是实际输出。

| 信号 | 意思 | 在图上的位置 |
| --- | --- | --- |
| **设定值**（desired output，也叫 reference input） | 想要的值；考题写 desired output（期望的输出），就是它 | 从左边进圆圈，标 + |
| **实际输出**（actual output） | 现在的值 | 从过程出来 |
| **反馈**（feedback） | 传感器量到的值 | 从传感器回到圆圈，标 − |
| **误差信号**（error signal） | 设定值减去反馈，也就是还差多少 | 从圆圈出来 |
| **控制信号**（control signal） | 控制器给执行器的命令 | 从控制器到执行器 |

圆圈叫**求和点**（summing junction）：设定值带 +，反馈带 −，两者相加，就是设定值减去反馈。
"反馈"有两个意思：表里指传感器送回圆圈的那条信号；说"负反馈""加反馈"时，指把输出测量出来、送回去和设定值比较的这种做法。

传感器量出实际输出，送回圆圈；控制器按比较的结果决定下一步怎么做。
信号绕成了一圈，所以叫**闭环**（closed loop）。

量到的值在圆圈里是被减掉的。
底板太热：量到的比设定的大，设定减量到是负数，误差是负的，温控器就少加热（断电或减小功率）。
底板太冷：量到的比设定的小，设定减量到是正数，误差是正的，温控器就多加热。
温控器总是往和偏离相反的方向纠正，所以叫**负反馈**（negative feedback）。

### 2022 卷 Q1(b)：室温控制，抄图标注（4 分）

> Consider the control system shown in Figure Q1b.
> Copy the above Figure Q1b into your answer book, labelling the desired output, actual output, process, feedback, error signal, sensor, actuator and control signal. [4]

卷面上的 Figure Q1b：
![[真题 2022 卷 Figure Q1b.png]]

方框里写的是东西的名字，没有写它是哪种部件，要自己认。
下面加粗的是题目要求标的八个名字；控制器题目没有要求，不加粗。
从"控制的是什么量"找起：
1. 控制的是室温：图里有 The room（房间）和 Temperature measurement（测温度）。
	室温是房间的，所以 The room 是**过程**，从它出来的线是**实际输出**。
2. 谁直接让房间变热？
	Heating element，它是**执行器**。
3. 谁量室温？
	Temperature measurement，它是**传感器**。
	它送回圆圈的那条线是**反馈**。
4. 剩下的 Correction element, the switch 夹在圆圈和执行器中间，由误差决定通断，它就是控制器。
	进去的线是**误差信号**，出来的线是**控制信号**。
5. 最左边进圆圈、标 + 的线，是**设定值**，题目叫它 desired output。

核对：拿题目列的八个英文名，逐个对上面 1–5 步认出的东西，再对一遍各自的定义：
- process、actual output 对第 1 步：要控制的量是谁的，谁就是过程；室温是房间的，所以过程是 The room，从它出来的室温是实际输出。
- actuator 对第 2 步：执行器直接改变要控制的量；Heating element 直接让房间变热。
- sensor、feedback 对第 3 步：传感器量出这个量，量到的值送回圆圈就是反馈；Temperature measurement 量室温，送回圆圈。
- error signal、control signal 对第 4 步：误差信号从圆圈出来、进控制器，控制信号是控制器给执行器的命令；开关由误差决定通断，进去的是误差，出来的是给加热器的命令。
- desired output 对第 5 步：设定值从左边进圆圈、标 +；图上就是最左边那条线。

八个都有位置，每个部件做的事也和定义对得上。

容易犯的错是把 feedback 写进方框里。
反馈是一条线，标在传感器后面、回到圆圈的那一段旁边。
原卷的圆圈画成带叉的圆，下面答案图画成 Σ，两种画法都是求和点。

> [!success] 考场答案
> 先把 Figure Q1b 抄进答题本，再按下图标出八个名字：
> ![[A-I 2022 卷 Q1b 标注答案.png]]
> 图里加粗的八个名字是题目要求标的，灰色的 controller 题目没有要求，顺带标出。
> 八个名字各标在哪里（标注题只要在图上标，这几行不用写在卷上）：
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

**(a) 标四个名字**，认法和上一题一样：先找控制的量，再找谁改变它、谁量它、谁决定。
- 控制的是底板的温度，sole plate of iron 就是底板，所以它是**过程**（要控制的量是谁的，谁就是过程）。
- electric coil 就是电热丝，通电发热，直接改变底板的温度，是**执行器**。
- Temperature regulator 就是温控器，看误差决定电热丝通断或通多少电，是控制器。
	它通往 electric coil 的线是**控制信号**。
- 最左边进圆圈、标 + 的线是**设定值**，题目叫它 desired output。

**(b) 说明闭环怎样运行**，办法是沿着回路走一圈。
每一步写一句话，说是谁、对哪个量做了什么：
1. 给定：人拨好想要的温度，送进圆圈。
2. 测量：传感器量出底板的实际温度，送回圆圈。
3. 比较：圆圈用设定的温度减去量到的温度，得到误差。
4. 决策：温控器由误差得出控制信号。太冷时量到的比设定的低，误差为正，就多通电；太热时误差为负，就少通电。
5. 执行：电热丝发热，底板的温度改变。
6. 重复：再量，再比，负反馈总往偏离的反方向纠正，温度就一直贴着设定值。
	碰到冷衣服，底板变凉，误差又出现，温控器就多通电，把温度补回来。
	冷衣服这种不受控制器支配、却会改变输出的东西，叫**扰动**（disturbance）。

考场答案照这六步各写一条英文，第六条带一句扰动的例子；最后加一条"这是负反馈"，一共七条。
写到部件时，写这个系统里的具体名字（regulator、coil、sole plate），再在括号里写通用的名字（controller、actuator、process）。

核对：
- (a) 拿题目要的四个名字对上面四条：control signal 是温控器到电热丝的线，desired output 是进圆圈、标 + 的线，process 是底板，actuator 是电热丝；四个都和"一个闭环里有什么"两张表的定义对得上。
- (b) 拿七条英文对六步：前五条各说一步是谁、对哪个量做了什么；第六条说回路重复，并用冷衣服说明扰动被纠正；第七条说这是负反馈。动词是 describe，只要文字，不用画图。

> [!success] 考场答案
> (a) 先把 Figure Q1a 抄进答题本，再按下图标出四个名字：
> ![[A-I 2025 卷 Q1a 标注答案.png]]
> 图里加粗的四个名字是题目要求标的，灰色的是顺带标出的。
> 四个名字各标在哪里（标注题只要在图上标，这几行不用写在卷上）：
> - **desired output**: the input arrow on the left, entering the summing junction with + (the set temperature).
> - **control signal**: the signal from the temperature regulator to the electric coil.
> - **actuator**: the electric coil.
> - **process**: the sole plate of the iron.
>
> (b) 沿回路走一圈，每一步写成一句：
> - The **desired temperature** is set (for example with the temperature dial) and enters the **summing junction** as the **desired output (reference input)**.
> - The **temperature sensor** measures the **actual temperature of the sole plate** and **feeds it back** to the summing junction.
> - The junction subtracts the measured temperature from the desired temperature to give the **error signal**.
> - The **temperature regulator (controller)** converts the error into a **control signal**: if the plate is too cold, the error is positive and the coil is switched on or its power is raised; if the plate is too hot, the error is negative and the coil is switched off or its power is lowered.
> - The **electric coil (actuator)** heats the **sole plate (process)**, so the **actual temperature** changes.
> - The loop repeats continuously, so the temperature is **held close to the desired value**.
> 	A **disturbance** such as cold fabric lowers the temperature; this appears as an error and is **corrected automatically**.
> - Because every correction **opposes the deviation**, this is **negative feedback**.

### 2023 卷 Q1(a)：键盘玩游戏，认部件、画方框图、说明闭环运行（10 分）

> A person is playing a video game on their laptop using the arrow keys on the keyboard.
> (i) The system above can be seen as a control system.
> Identify the controller, actuator, process and sensor for this system. [4]
> (ii) Draw a block diagram for the control system described and explain its closed-loop operation. [6]

这次没有图，只有一句话，部件要自己找。
依次问四个问题：
1. 控制的是什么量？题干没说，按玩游戏的目的，控制的是屏幕上角色的位置。
	位置是角色的，所以**过程**是游戏里的角色。
2. 谁直接改变它？按方向键的手指（连同方向键），**执行器**。
3. 谁看出它现在在哪里？眼睛，**传感器**。
4. 谁决定下一步按哪个键？大脑，**控制器**。

核对：拿题目要的四个部件，逐个对方框的定义：
- process：要控制的量是谁的，谁就是过程；位置是角色的，角色就是过程。
- actuator：执行器直接改变这个量；手指按键，直接让角色动。
- sensor：传感器量出这个量现在是多少；眼睛看出角色现在在哪里。
- controller：控制器看还差多少，决定执行器怎样动；大脑看还差多少，决定按哪个键。

四个都对得上。

四个部件找齐，方框图就照固定的样子画。
上面一排从左到右是圆圈、控制器、执行器、过程；传感器放在下面，接在从输出回到圆圈的路上。
五条线标上名字：desired output、error signal、control signal、actual output、feedback；圆圈旁边，设定值标 +，反馈标 −：
![[A-I 2023 卷 Q1a 游戏的方框图.png]]

说明闭环运行，还是沿回路走那六步（给定、测量、比较、决策、执行、重复），每一步换成游戏里的东西：
1. 给定：心里有一个想让角色去的位置，就是设定值。
2. 测量：眼睛看角色现在在哪里，这就是反馈。
3. 比较：大脑把想去的位置和看到的位置比一比，得到误差（方框图里画成圆圈）。
4. 决策：大脑决定按哪个键、按多久，这就是控制信号。
5. 执行：手指按方向键，角色移动。
6. 重复：再看一眼，直到误差接近零。走过头了，角色跑到想去的位置另一边，误差变号，就按反方向的键，这就是负反馈。

角色的位置被量出来、送回去决定下一步，所以是闭环。

核对 (ii)：方框图里五条线都标了名字，圆圈旁边有 + 和 −。
六步说明的前五步，各对得上图上的一处：给定对设定值那条线，测量对眼睛和反馈线，比较对圆圈，决策对大脑和控制信号，执行对手指和角色。
第六步说的是整圈回路一遍遍重复。

部件的分法不止一种。
把整个键盘当执行器，或者把屏幕加眼睛当传感器，都说得通。
判断的标准是方框的定义：执行器直接改变被控的量，传感器量它，控制器看还差多少、决定怎么动。
答案里写清每个部件做了什么就行。

> [!success] 考场答案
> (i) 四个部件：
> - **Controller**: the player's **brain**, which compares where the character is with where it should be and decides which arrow key to press.
> - **Actuator**: the player's **fingers pressing the arrow keys**, which turn the decision into a movement command for the game.
> - **Process**: the **game character on the screen**, whose position the commands change.
> - **Sensor**: the player's **eyes**, which observe the actual position on the screen.
>
> (ii) 方框图照这张画：
> ![[A-I 2023 卷 Q1a 游戏的方框图.png|480]]
> 闭环运行：
> - The player has a **desired position** for the character, which is the **desired output (reference input)**.
> - The **eyes (sensor)** observe the **actual position** on the screen and **feed it back**.
> - The desired and actual positions are compared at the **summing junction** (in practice the brain makes this comparison) to give the **error**.
> - The **brain (controller)** decides which key to press and for how long; this decision is the **control signal**.
> - The **fingers and arrow keys (actuator)** send the command, and the **game character (process)** moves.
> - The new position is observed again and the **loop repeats until the error is close to zero**; if the character overshoots, the **opposite key** is pressed (**negative feedback**).
> - Because the **actual output is measured and fed back** to decide the next action, the system is **closed-loop**.

### 2024 卷 Q1(a)：智能灯，认部件、画方框图、说明闭环运行（10 分）

> A person is controlling a smart home lighting system using a smartphone app.
> (i) The system above can be seen as a control system.
> Identify the controller, actuator, process, and sensor for this system. [4]
> (ii) Describe its closed-loop operation.
> Support your answer with a block diagram. [6]

做法还是那四个问题（控制什么量、谁直接改变它、谁量它、谁决定），但题干少说了两件事：谁量房间的亮度，谁来比较。
少了的东西，答案第一行用一句**假设**（assumption）补上：系统里有一个光线传感器，App 和家里的中枢会自动把亮度调到设定的值。
	中枢（hub）是管着家里各个智能设备的小盒子，手机 App 通过它给灯发命令，所以假设里要有它。

有了这句假设，四个问题就都有答案：
1. 控制的是房间的亮度，**过程**是被照亮的房间。
2. 直接改变亮度的是智能灯泡，连同它里面的调光器（dimmer，改变灯泡亮度的电路），**执行器**。
3. 量亮度的是光线传感器，**传感器**。
4. 比较亮度、发出调光命令的是 App 加中枢，**控制器**。

(ii) 的方框图照游戏那题的样子画：上面一排从左到右是圆圈、控制器、执行器、过程，传感器在下面、接在回到圆圈的路上；四个方框换成这四个部件。
红色箭头是**扰动**（disturbance，不受控制器支配、却会改变输出的东西）：日光照进来，房间会比设定的亮。
![[A-I 2024 卷 Q1a 智能灯的方框图.png]]
沿回路走六步：
1. 给定：用户在 App 里设定想要的亮度。
2. 测量：光线传感器量出房间的实际亮度，送回去比较。
3. 比较：中枢用设定的亮度减去量到的亮度，得到误差（方框图里这一步画成圆圈）。
4. 决策：中枢算出调光命令，这是控制信号。
5. 执行：灯泡和调光器改变发光，房间的亮度改变。
6. 重复：再量、再调。太亮就调暗，太暗就调亮，总往偏离的反方向纠正，这是负反馈，亮度保持在设定值。

亮度被量出来、送回去决定下一步，所以是闭环。

日光照进来时：传感器量到的亮度比设定的大，误差为负，中枢就把灯调暗，亮度又回到设定值。

核对：
- (i) 拿题目要的四个部件对方框的定义：
	房间的亮度是被控的量，房间是过程；灯泡和调光器直接改变亮度，是执行器。
	光线传感器量亮度，是传感器；App 加中枢比较、决定怎么调，是控制器。
- (ii) 方框图五条线都有名字；六步的前五步各对得上图上的一条线、一个圆圈或一个方框，第六步说的是整圈回路重复。
- 答案第一行写了假设，补上了题干没说的传感器和自动调节。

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
> (ii) 方框图照这张画：
> ![[A-I 2024 卷 Q1a 智能灯的方框图.png|480]]
> 闭环运行：
> - The user sets the **desired brightness** in the app, and it is sent to the hub as the **desired output (reference input)**.
> - The **light sensor** measures the **actual brightness** of the room and **feeds it back** to the hub.
> - The hub compares the desired and measured brightness (the summing junction in the diagram) to get the **error**.
> - The hub then computes a **control signal** (a dimming command).
> - The **smart bulb and dimmer (actuator)** change the light output, so the brightness of the **room (process)** changes.
> - The loop **repeats continuously**: if the room is too bright the light is dimmed, and if it is too dark the light is brightened, so the correction always opposes the deviation (**negative feedback**).
> - If a **disturbance** such as daylight makes the room brighter, the sensor detects it, a negative error appears, and the hub **dims the bulb to bring the brightness back** to the desired value.
> - Because the measured brightness is **fed back and used to adjust the bulb**, the system is **closed-loop**.

> [!note]- 另一种读法：人在回路里，用眼睛看亮度、用 App 调
> 题干说 a person is controlling，也可以把人放进回路。两种读法都说得通，考场上选一种，开头一句说明按哪种读。
> 正文按自动系统写：把 a person is controlling 读成"人在 App 里设定想要的亮度"，之后由系统自己量、自己调。
> 按人在回路里写也行，部件就和 2023 卷打游戏一样：传感器是眼睛，控制器是大脑，执行器是手连同它操作的 App 和灯泡。
> 人在回路里时，各个部件是：
> - 设定值：人想要的亮度。
> - 传感器：人的眼睛，看房间现在有多亮。
> - 控制器：人的大脑，比较想要的亮度和看到的亮度，决定怎么调。
> - 执行器：人的手、App 和智能灯泡。手在 App 上操作，App 把命令发给灯泡，灯泡改变发光。
> - 过程：被照亮的房间，实际输出是房间的亮度。
>
> 方框图的连法和正文那张一样，只是方框里换成这几个部件：
> ![[A-I 2024 卷 Q1a 智能灯 人在回路的方框图.png]]
> 红色箭头还是日光这个扰动：日光照进来，房间变亮，眼睛看到，就把灯调暗。
> 沿回路走六步：
> 1. 给定：人心里有一个想要的亮度。
> 2. 测量：眼睛看房间现在有多亮。
> 3. 比较：大脑比一比想要的和看到的，得到误差（方框图里画成圆圈）。
> 4. 决策：大脑决定把亮度调高还是调低、调多少，这是控制信号。
> 5. 执行：手在 App 上操作，灯泡改变发光，房间的亮度改变。
> 6. 重复：再看一眼。太亮就调低，太暗就调高，总往偏离的反方向纠正，这是负反馈。
>
> 亮度被眼睛量出来、送回大脑决定下一步，所以也是闭环。
> 核对：四个部件逐个对方框的定义（眼睛量亮度；大脑比较、决定；手、App 和灯泡直接改变亮度；房间是被控的），六步的前五步各对得上图上的一处，第六步是整圈回路重复。
> 按这种读法作答，开头先写一句说明读法：
> - **Interpretation**: the **person is part of the loop**; they judge the brightness by eye and adjust it with the app.
>
> (i) 四个部件：
> - **Controller**: the person's **brain**, which compares the desired brightness with the brightness seen and decides whether to make the light brighter or dimmer.
> - **Actuator**: the person's **hand, the app and the smart bulb** together; the hand operates the app, the app sends the command and the bulb changes its light output.
> - **Process**: the **room being lit**, whose brightness is the controlled output.
> - **Sensor**: the person's **eyes**, which observe the actual brightness of the room.
>
> (ii) 方框图照这张画：
> ![[A-I 2024 卷 Q1a 智能灯 人在回路的方框图.png|480]]
> 闭环运行：
> - The person has a **desired brightness** in mind, which is the **desired output (reference input)**.
> - The **eyes (sensor)** observe the **actual brightness** of the room and **feed it back**.
> - The **brain (controller)** compares the desired and observed brightness (the summing junction in the diagram) to get the **error**.
> - The brain then decides whether to make the light brighter or dimmer, and by how much; this decision is the **control signal**.
> - The person's **hand operates the app**, and the **smart bulb** changes its output (hand, app and bulb together are the **actuator**), so the brightness of the **room (process)** changes.
> - The person looks again and repeats until the error is close to zero: if the room is too bright the light is dimmed, and if it is too dim the light is brightened (**negative feedback**).
> - If **daylight (a disturbance)** makes the room brighter, the person sees it and dims the light, so the brightness returns to the desired value.
> - Because the **actual brightness is observed and fed back** to decide the next adjustment, the system is **closed-loop**.

### 换一个没见过的系统

四份卷换了四种东西，下一次很可能又是没见过的。
办法不变：四个问题（控制什么量、谁直接改变它、谁量它、谁决定）找部件，画图，沿回路走六步（给定、测量、比较、决策、执行、重复）。
下面几个可以拿来练手，先遮住右边四列自己认，四列的次序和四个问题一样：

| 系统与控制的量 | Process | Actuator | Sensor | Controller |
| --- | --- | --- | --- | --- |
| 冰箱，冷藏室的温度 | refrigerator compartment | compressor | temperature sensor | thermostat |
| 汽车巡航，车速 | car | throttle and engine | speed sensor | cruise-control computer |
| 无人机定高，高度 | drone | motors and propellers | altitude sensor | flight controller |
| 人开车不偏出车道，车的位置 | car | hands and steering wheel | driver's eyes | driver's brain |
| 水箱自动补水，液位 | water tank | inlet valve | level sensor | level controller |
| 淋浴调水温，水温 | shower water | hand on the tap | skin | brain |

> [!example]- 每一行为什么这样认
> - 冰箱：压缩机（compressor）制冷，直接让冷藏室变凉，是执行器；温度传感器量冷藏室的温度；温控器（thermostat）拿量到的温度和设定的比，决定压缩机开还是停。
> - 汽车巡航：节气门（throttle）开大开小，发动机的出力跟着变，车速随之改变，所以节气门连同发动机是执行器；车速传感器量车速；巡航电脑比较车速，决定节气门开多大。
> - 无人机定高：电机带动螺旋桨，升力直接改变高度；高度传感器量高度；飞控比较高度，决定电机转多快。
> - 人开车不偏出车道：手转方向盘，直接改变车的位置；眼睛看车在车道里的位置；大脑比较，决定往哪边打方向。
> - 水箱自动补水：进水阀开大开小，直接改变液位；液位传感器量液位；液位控制器比较，决定阀门开多大。
> - 淋浴调水温：手转龙头，直接改变冷热水的比例，也就改变了水温；皮肤感觉水温；大脑比较，决定往哪边转。

> 讲义里的详细版：[[A-I 控制系统导论#3.1 每个方框、每条线的名字|每个方框、每条线的名字]]、[[A-I 控制系统导论#3.2 从一段文字里找部件|从一段文字里找部件]]、[[A-I 控制系统导论#3.3 说明闭环怎样运行|说明闭环怎样运行]]。

## A2 线性与时不变

两份卷考过 3 问，共 17 分：说出线性时不变（LTI）系统的两条特性，证明一个方程不是线性的，解释什么叫线性关系。

### 什么叫线性

把系统看成一台机器：送进一个输入 $x$，出来一个输出 $y$，写成 $y=T[x]$（$T$ 代表这台机器对输入做的事）。
例如弹簧，$x$ 是挂上去的重量，$y$ 是伸长的长度，$y=x/k$，$k$ 表示弹簧有多硬。

**线性**（linear）是指下面两件事都成立：
- **可加性**（additivity）：两个输入加在一起送进去，输出正好是各自的输出相加，$T[x_1+x_2]=T[x_1]+T[x_2]$。
- **齐次性**（homogeneity）：输入变成 $c$ 倍（$c$ 是任意常数），输出也正好变成 $c$ 倍，$T[cx]=c\,T[x]$。

两条合起来叫**叠加原理**（superposition）。
两条也可以合成一条式子（$c_1$、$c_2$ 是任意常数）。
先用可加性拆开：$T[c_1x_1+c_2x_2]=T[c_1x_1]+T[c_2x_2]$。
再用齐次性提出常数，右边变成 $c_1T[x_1]+c_2T[x_2]$，所以 $T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$。
用弹簧看最清楚：
![[A-II 弹簧的叠加.png|640]]
第二、三根弹簧分别只挂重物 $x_1$、$x_2$，伸长 $y_1$、$y_2$。
第四根同时挂 $x_1$ 和 $x_2$，伸长正好是 $y_1+y_2$，这是可加性。
第五根挂两个 $x_1$，挂的重量是第二根的 2 倍，伸长也是 2 倍（$2y_1$），这是齐次性在 $c=2$ 时的样子；齐次性要求任何倍数都这样，例如只挂半个 $x_1$，伸长就是 $y_1/2$。

齐次性里取 $c=0$：$T[0\cdot x]=0\cdot T[x]=0$，也就是 $T[0]=0$。
所以有一个很快的检查：
**输入为零时，输出必须为零。做不到，就一定不是线性的。**

反过来不一定：输入为零时输出为零，也可能不是线性的。
例如 $y=x^{2}$：$x=0$ 时 $y=0$，通过了这个检查；可是输入加倍时 $(2x)^{2}=4x^{2}$，输出变成 4 倍，不是齐次性要的 2 倍，所以不是线性的。

### 什么叫时不变

**时不变**（time-invariant）是指系统自己的参数（例如弹簧有多硬）不随时间改变。
参数不变，今天和明天对同一个输入的反应就一样，所以同一个输入晚一会儿送进去，输出的样子不变，只是也晚这么久。
写成式子：输入 $x(t)$ 得到 $y(t)$，输入 $x(t-t_0)$ 就得到 $y(t-t_0)$，$t_0$ 是晚的那段时间。

系统用微分方程描述时，看方程的系数就能判断：系数都是常数，参数不随时间变，就是时不变；系数里有 $t$，就是时变。
- $\dot{y}+3y=x$，系数 3 是常数，时不变。
	字母上面一个点，表示求一次导。
- $y=t\,x$，系数是 $t$，过一会儿就变大了，叫**时变**（time-varying），像一台放大倍数随时间变大的放大器。
	它仍是线性的：$t(x_1+x_2)=tx_1+tx_2$，$t(cx)=c\,tx$。

既线性又时不变的系统，叫 **LTI 系统**（linear time-invariant system）。

### LTI 系统有什么好处

LTI 系统只要试一次，就能算出任何输入对应的输出。
试的办法是敲它一下，记下它怎样动。
敲的这一下叫**单位冲激**（unit impulse）：时间极短，总量（输入对时间的积分）是 1。
得到的输出叫**冲激响应**（impulse response），记作 $h(t)$。

换成别的输入，也能用 $h(t)$ 拼出输出（图里的输入写作 $u$，就是这里的 $x$）：
![[A-II 卷积的三步.png]]
1. 图 ①：把输入切成很窄的小段，每一小段都当成敲一下，只是这一下的总量不是 1，而是这一小段的面积。
	$\tau$ 时刻的一小段宽 $\Delta\tau$、高 $u(\tau)$，相当于总量为 $u(\tau)\Delta\tau$ 的一下。
2. 图 ②：每一下引起的响应，形状都是 $h(t)$，只是晚一些、大一些或小一些。
	$\tau$ 时刻那一下引起的是 $u(\tau)\Delta\tau\,h(t-\tau)$：形状是 $h$，晚了 $\tau$，大小乘 $u(\tau)\Delta\tau$。
3. 图 ③：全部加起来，就是总的输出，$y(t)=\sum u(\tau)\Delta\tau\,h(t-\tau)$。

"晚一些"用的是时不变，"大一些""加起来"用的是线性，所以时不变和线性缺一不可。

小段越切越窄，求和就变成积分，叫**卷积**（convolution）：$y(t)=\int_{-\infty}^{\infty}x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$。
	积分从 $-\infty$ 到 $\infty$，就是把所有时刻的小段都加上。

### 2022 卷 Q1(a)：LTI 系统的两条特性（6 分）

> Describe two characteristics of linear time-invariant (LTI) systems with appropriate examples or/and equations. [6]

两条特性就写线性和时不变。
6 分分给两条，每一条都写全三样：说法、式子、例子。
课件讲 LTI 系统时，列的两条是叠加原理和卷积；最后再补一句卷积，两种理解都照顾到。

卷积的例子用 $\dot{y}+3y=x$，先求它的冲激响应 $h(t)$。
敲一下，就是 $x$ 取单位冲激。
方程两边在敲的这一瞬间积分：$\dot{y}$ 的积分是 $y$ 跳了多少；$3y$ 来不及积出东西；$x$ 的积分是 1。
两边的积分相等：$y$ 跳了多少 $+\,0=1$，所以 $y$ 跳了 1。
敲之前系统静止，$y=0$；所以敲完这一瞬间，$y$ 从 0 跳到 1。
此后没有输入，$x=0$，方程变成 $\dot{y}=-3y$：变化率和自己成正比、方向相反，解是 $y=Ce^{-3t}$。
	代回验证：$\dot{y}=-3Ce^{-3t}=-3y$。
敲完时 $y=1$，把这一刻记作 $t=0$：代入 $y=Ce^{-3t}$，$y(0)=Ce^{0}=C=1$。
所以 $h(t)=e^{-3t}$（$t\ge0$；敲之前 $h(t)=0$）。

核对：
- 拿题目要求对答案：两条特性（linearity、time invariance）各有说法、式子、例子三样，卷积那一条也有式子和例子。
- $h(t)=e^{-3t}$ 代回方程：$t>0$ 时没有输入，$\dot{y}+3y=-3e^{-3t}+3e^{-3t}=0$，等于右边的 $x=0$；$t=0$ 时 $h(0)=e^{0}=1$，和敲完跳到 1 对得上。

> [!success] 考场答案
> - **Characteristic 1: linearity (superposition).**
> 	The response to a **sum of inputs** is the **sum of the individual responses** (**additivity**), and **scaling the input scales the output by the same factor** (**homogeneity**): writing the output for an input $x$ as $T[x]$, $T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$.
> 	Example: a spring whose extension $y=x/k$ is proportional to the applied force $x$ ($k$ is the spring stiffness); a counter-example is $y=x^{2}$.
> - **Characteristic 2: time invariance.**
> 	The system's **parameters do not change with time**, so a **delayed input produces the same output, delayed by the same amount**: if $x(t)\to y(t)$, then $x(t-t_0)\to y(t-t_0)$.
> 	Example: $\dot{y}+3y=x$ has **constant coefficients**, so it is time-invariant; an amplifier whose amplification grows with time, $y(t)=t\,x(t)$, is linear but **time-varying**.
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

先认输入和输出：$x$ 是外面给的，是输入；$y$ 是算出来的，是输出；$a$ 是常数。
$\dot{x}$ 就是题目的 $\dfrac{\mathrm{d}x}{\mathrm{d}t}$（字母上一个点表示求一次导）。

快速看一眼：线性系统输入为零时，输出必须为零（"什么叫线性"一节的快速检查）。
$x=0$ 时 $\dot{x}=0$，$y=0\cdot0+a=a$，只要 $a\neq0$ 就不是零，所以一定不是线性的。
不过题目要写出过程，还点名要查齐次性，所以把齐次性和可加性都代进去算一遍。

**查齐次性。** 把方程里的每个 $x$ 都换成 $cx$（$c$ 是任意常数），得到的输出记作 $y_c$。
第一项是 $x$ 乘 $\dot{x}$，两个因子各变成 $c$ 倍，乘起来是 $c^{2}$ 倍：
$$
y_c=(cx)\cdot\frac{\mathrm{d}(cx)}{\mathrm{d}t}+a=c^{2}\,x\dot{x}+a
$$
齐次性如果成立，得到的应该是原输出的 $c$ 倍：
$$
c\,y=c\,(x\dot{x}+a)=c\,x\dot{x}+c\,a
$$
两个式子对着看：第一项一个是 $c^{2}$ 倍，一个是 $c$ 倍；第二项一个是 $a$，一个是 $c\,a$。
两式相减：$c^{2}x\dot{x}+a-c\,x\dot{x}-c\,a=c\,x\dot{x}(c-1)-a(c-1)=(c-1)(c\,x\dot{x}-a)$。
只有 $c=1$（输入没变），或者恰好 $c\,x\dot{x}=a$ 时才是零；一般不是零，所以齐次性不成立。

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
- 常数 $a\neq0$ 时，输入为零还有输出。

最后代一组数验证，也可以写进答案：拿"输入变成 3 倍以后的输出"和"原输出的 3 倍"比。
取 $a=4$，$x=t$（所以 $\dot{x}=1$），$c=3$：
- 输入换成 $3t$，它的导数是 3，输出是 $3t\times3+4=9t+4$，$t=1$ 时是 13。
- 原输出是 $t\times1+4=t+4$，$t=1$ 时是 5，3 倍是 15。
- $13\ne15$，齐次性确实不成立。

> [!success] 考场答案
> - Writing the output for an input $x$ as $T[x]$, a linear system must satisfy **superposition**: **homogeneity** $T[cx]=c\,T[x]$ and **additivity** $T[x_1+x_2]=T[x_1]+T[x_2]$.
> 	Take $x$ as the input, $y$ as the output and $a$ as a constant; $\dot{x}$ denotes $dx/dt$.
> - **Homogeneity**: for the input $cx$ the output is $y_c=(cx)\dfrac{d(cx)}{dt}+a=c^{2}x\dot{x}+a$, but $c\,y=c\,x\dot{x}+c\,a$.
> 	Their difference is $y_c-c\,y=(c-1)(c\,x\dot{x}-a)\neq0$ in general, so the system is **not homogeneous**.
> - **Additivity**: for the input $x_1+x_2$ the output is $x_1\dot{x}_1+x_2\dot{x}_2+x_1\dot{x}_2+x_2\dot{x}_1+a$, with the **cross terms** $x_1\dot{x}_2+x_2\dot{x}_1$ and a single $a$.
> 	But $T[x_1]+T[x_2]=x_1\dot{x}_1+x_2\dot{x}_2+2a$, so the system is **not additive**.
> - Therefore the system is **non-linear**: the **product term** $x\,dx/dt$ is quadratic in the input, and the **constant** $a$ (when $a\neq0$) gives a non-zero output for zero input.
> - **Numerical check**: with $a=4$, $x=t$ and $c=3$, the output for $cx=3t$ is $9t+4=13$ at $t=1$, but $c\,y=3(t+4)=15$ at $t=1$; $13\neq15$, confirming that **homogeneity fails**.

### 2024 卷 Q2(a)：用 y = dx/dt 说明线性关系（5 分）

> Describe what it means for a system to have a linear relationship between its input and output.
> Illustrate your explanation using the example function $y=\dot{x}$. [5]

这次的 $y=\dot{x}$ 是线性的，要做的是验证两条都成立：
- 可加性 $T[x_1+x_2]=T[x_1]+T[x_2]$：和的导数等于导数的和，成立。
- 齐次性 $T[cx]=c\,T[x]$：常数可以提到导数外面，成立。

题目要两件事：说明线性关系是什么意思（describe），再用 $y=\dot{x}$ 举例说明（illustrate）。
所以分三步写，前两步各答一件，第三步用一组数验算：
1. 写线性的定义，也就是可加性、齐次性两条式子。
2. 把 $y=\dot{x}$ 代进去，逐条验证。
3. 用一组数验算：取 $x_1=t^{2}$、$x_2=3t$。
	可加性：分开求导，$\dot{x}_1=2t$，$\dot{x}_2=3$，导数的和是 $2t+3$；先加再求导，$\dfrac{\mathrm{d}}{\mathrm{d}t}(t^{2}+3t)=2t+3$；两者相等。
	齐次性：$x_1$ 乘 4 以后的导数 $\dfrac{\mathrm{d}}{\mathrm{d}t}(4t^{2})=8t$，导数乘 4 是 $4\times2t=8t$，相等。

只写一句"求导是线性运算"，既没有写定义，也没有验证，答不到 describe 和 illustrate 两个要求。

> [!success] 考场答案
> - Writing the output for an input $x$ as $T[x]$, a system is **linear** if it satisfies the **principle of superposition**: **additivity**, $T[x_1+x_2]=T[x_1]+T[x_2]$, and **homogeneity (scaling)**, $T[cx]=c\,T[x]$ for any constant $c$.
> 	Together: $T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$.
> - For $y=\dot{x}$: **additivity** holds because $\dfrac{d}{dt}(x_1+x_2)=\dot{x}_1+\dot{x}_2$, and **homogeneity** holds because $\dfrac{d}{dt}(cx)=c\,\dot{x}$.
> 	Hence $y=\dot{x}$ is **linear**.
> - **Numerical check**: $x_1=t^{2}$ and $x_2=3t$ give $\dot{x}_1+\dot{x}_2=2t+3$, and $\dfrac{d}{dt}(t^{2}+3t)=2t+3$; scaling $x_1$ by 4 gives $\dfrac{d}{dt}(4t^{2})=8t=4\times2t$.

> 讲义里的详细版：[[A-II 系统响应与稳定性#2.1 线性：叠加原理|线性：叠加原理]]、[[A-II 系统响应与稳定性#2.2 检验一个方程是不是线性|检验一个方程是不是线性]]、[[A-II 系统响应与稳定性#2.3 时不变|时不变]]。

## A3 扰动与抗扰

两份卷考过 3 问，共 14 分：解释抗扰并举例，说出电熨斗的两个扰动，提一种减小扰动影响的办法。

### 扰动是什么，闭环怎样对付它

**扰动**（disturbance）不受控制器支配，却会把输出推离设定值（想要的值）。
开窗让室温下降，上坡让车速下降，开窗和上坡就是扰动。
扰动可以来自系统外面（开窗），也可以来自系统里面（暖气片积了灰，同样的功率送出的热量变少）。

闭环不需要知道扰动是什么。
扰动一来，输出就偏了；传感器量得到，误差（设定值减去量到的值）就出现了；控制器照着误差去纠正。

所以**抗扰**（disturbance rejection）的意思是：扰动来了，输出仍能留在设定值附近，偏得少，回得快。

下图是一间屋子的室温，70 分钟时开了窗：
![[A-I 室温控制典型响应.png]]
黑线是用功率能连续调的暖气（modulating control）时的室温，灰线是用只会全开、全关的暖气（on-off control）时的室温，虚线是设定值 $r=22$ °C。
	overshoot 指刚开始升温时冲过设定值的一段，recovery 指开窗以后回到设定值的一段。
看黑线：开窗以后室温掉了一截，暖气开大，大约 20 分钟以后回到 22 °C。
这一段就是抗扰。

### 2023 卷 Q1(b)：解释抗扰并举例（4 分）

> Explain what is meant by disturbance rejection in a control system.
> Illustrate your answer with an appropriate example. [4]

先写定义，再举一个例子，各占一半。
例子要把整条链写出来：开窗（扰动）→ 室温下降 → 传感器量到 → 误差变大（设定值减量到的值，室温降了，误差变成正的）→ 控制器加大暖气 → 室温回到设定值。
题目要用例子说明抗扰，所以例子要一直写到室温回到设定值；只写"开窗是扰动"，没有说明系统怎样抵抗它。

核对：题目两个动词，explain 对答案第一条的定义，illustrate 对开窗的例子；例子的三句对上面整条链：开窗和室温下降，传感器量到、误差变正、加大暖气，室温回到设定值。

> [!success] 考场答案
> - **Disturbance rejection** is the ability of a control system to **keep the output at (or close to) the desired value despite disturbances**, which are unwanted internal or external influences, not chosen by the controller, that push the output away from that value.
> - **Example: a room thermostat.**
> 	Opening a window lets cold air in (the **disturbance**), so the room temperature falls.
> 	The **sensor detects the drop**, the **error** (setpoint minus measured temperature) becomes positive, and the controller **increases the heater power**.
> 	The room temperature **returns to (or close to) the setpoint**, so the effect of the disturbance is rejected.

### 2025 卷 Q1(c)：电熨斗的两个扰动（6 分）

> What potential disturbances can affect the temperature control performance of an automatic electric iron?
> State two such disturbances and explain how they might impact its operation? [6]

找扰动，问两个问题：
- 什么会多带走或多送来热量？
	冷的、湿的衣服会吸走热量，底板变凉。
- 什么会改变电热丝的功率？
	电源电压忽高忽低，功率跟着变。

一个扰动 3 分，写三件事：扰动是什么；底板的温度往哪边偏，衣服会怎样；温控器怎样纠正。
- 冷衣服：底板降到设定值以下，衣服熨不平；温控器让电热丝通电更久或加大功率，补回散失的热量。
- 电压波动：功率跟着变，温度偏高或偏低；太高会烫坏衣服，太低熨不平；温控器调节功率或通电时间，把温度拉回来。

别的扰动也可以答：房间冷或者有风（low ambient temperature or draughts），散热变快；喷蒸汽（steam），带走热量。

核对：题目要 state two（说出两个）和 explain how they impact（说明影响）；答案的两个扰动各有三句：是什么，温度往哪边偏、对衣服有什么影响，温控器怎样纠正。

> [!success] 考场答案
> - **Disturbance 1: cold or damp fabric.**
> 	It **draws heat away from the sole plate**, so the plate temperature **falls below the set value** and the fabric is not ironed properly.
> 	The sensor detects the drop, so the regulator keeps the coil on for longer (or raises its power) until the loss is made up.
> - **Disturbance 2: supply-voltage fluctuation.**
> 	The **power of the electric coil changes with the voltage**, so the plate temperature **moves above or below the set value**; too high a temperature can **scorch the fabric**, and too low a temperature gives **poor ironing**.
> 	The sensor detects the change in temperature, and the regulator **adjusts the coil's power or on-time** to bring it back.

### 2025 卷 Q1(d)：减小扰动影响的设计方法（4 分）

> Suggest a suitable control system design approach to minimise the impact of disturbances affecting the temperature control performance of an electric iron, and briefly explain how it compensates for them. [4]

电熨斗本来就是闭环，所以要写的是怎样让闭环更好地抵抗扰动。
思路：任何扰动都会让温度偏离、出现误差，控制器照着误差改变电热丝的功率，把温度往回拉。
拉回多少、多快，看控制器怎样设计。
办法有三种，图里用 ①②③ 标出各改在哪里：
![[A-I 前馈与反馈.png|620]]
图里 $r$ 是设定值，$e$ 是误差，$u$ 是送给执行器的控制信号，$y$ 是输出，$w$ 是扰动。
第二个圆圈（两个 +）把控制器的输出和前馈方框（办法 ③，直接按扰动补偿）的输出相加，和就是 $u$；没有前馈时，$u$ 就是控制器的输出。

**① 加大控制器的增益。** 控制器的增益（gain）是控制器的输出除以它的输入（误差）。
增益越大，同样的误差引起的纠正越强，底板偏得越少。
偏得少多少，可以算出来。

每个方框都有增益：方框的输出除以输入。
停稳以后（扰动来了一段时间，各个量都不再变化），把每个方框都当成一个固定的倍数；沿回路走一圈（控制器、执行器、过程、传感器），各方框的增益相乘，叫**回路增益**（loop gain）$L$。
设定值不变，只看偏差：没有反馈时，扰动会让输出偏 $d$；加上反馈以后，输出实际偏了 $\Delta y$。
	这里的 $d$、$\Delta y$ 是偏了多少，不是图里的 $w$、$y$ 本身。
各方框都是固定倍数，系统是线性的，几部分造成的偏差可以分开算再相加（A2 的叠加原理：几个输入一起作用的结果，等于各自单独作用的结果相加）：
- 扰动造成的偏差是 $d$。
- 偏差 $\Delta y$ 被传感器量到，绕回路一圈放大 $L$ 倍，在左边带 − 的圆圈处被减掉。所以反馈造成的偏差是 $-L\,\Delta y$。

两部分相加，$\Delta y=d-L\,\Delta y$。
移项，$\Delta y+L\,\Delta y=d$，$\Delta y\,(1+L)=d$，所以 $\Delta y=\dfrac{d}{1+L}$。
控制器的增益是 $L$ 里的一个因子：增益越大，$L$ 越大，$\Delta y$ 越小。

增益也不能太大。
回路里的东西都要一点时间才反应过来：电热丝要先把底板烧热，传感器才量得到。
增益太大时，等量到的温度回到设定值，电热丝已经多加了很多热，温度冲过头，然后来回振荡。
再大，每次冲过头以后反方向的纠正也更猛，下一次冲得比上一次还远。
振荡越摆越大，温度再也回不到设定值，这是**不稳定**（unstable）的一种。
$\Delta y=\dfrac{d}{1+L}$ 只管停稳以后，没算这段反应的时间，所以看不出增益的上限。

**② 加积分作用**（integral action），也改在控制器里，用来消掉只按误差大小通电时总会留下的一点误差。
保温要一直通电，因为底板一直在向空气散热。
控制器如果只按误差的大小通电，误差变成零，电就断了；断了电，底板又变凉，误差又出现。
所以温度只能停在比设定值低一点的地方，这一点误差刚好让通的电够补上散热。
停稳以后仍然差的这一点，叫**稳态误差**（steady-state error）。

扰动一直在（例如一直熨冷衣服）时也是这样，会留下稳态误差。
积分作用把误差累加起来，按累加的总量通电。
只要还差一点，总量就继续增加，通的电跟着增加，直到误差是零。
误差到零以后，总量不再增加，但也不归零，所以电照样通着，刚好补上散热；只按误差大小通电做不到这一点。

**③ 加前馈**（feedforward）：直接量出扰动，不等它影响输出就先补偿。
电源电压能直接测到，电压一变就马上补偿，不等底板变凉。
	图里扰动 $w$ 进的是过程（底板）；电压波动改变的其实是执行器（电热丝）的功率，补偿的道理一样：量到扰动，提前补上。

控制器按它用了哪几种作用，有三个名字。① 调的是比例作用的增益，② 就是下面的 I，③ 前馈是控制器以外另加的一条路，不算在这三个名字里：
- 只按误差的大小决定控制信号，叫**比例作用**（proportional action，P），这样的控制器叫 **P 控制器**。
- 加上积分作用（I），叫 **PI 控制器**。
- 再加**微分作用**（derivative action，D），叫 **PID 控制器**。
	微分作用按误差变化的快慢决定控制信号：误差减小得快时，提前减小纠正，免得冲过头，用来压住振荡。

答案里先写反馈加 PI 或 PID，再说增益和积分各起什么作用，最后补一句前馈。

核对：
- 拿 $\Delta y=\dfrac{d}{1+L}$ 看两头：$L=0$（没有反馈）时 $\Delta y=d$，扰动造成多少偏差就留多少；$L$ 很大时 $\Delta y$ 接近 0。和"增益越大，偏得越少"一致。
- 题目两个动词：suggest 对答案第一条（反馈加 PI 或 PID），briefly explain 对后三条（怎样抵消扰动）。

> [!success] 考场答案
> - Use **feedback (closed-loop) control with a PI or PID controller** acting on the **error** between the set and the measured sole-plate temperature.
> - Any disturbance that moves the temperature produces an **error**; the controller **changes the coil power to reduce the error**, so the temperature is pulled back towards the set value.
> - A **higher controller gain** (within the limit set by stability) **reduces the effect of a disturbance** on the temperature, and **integral action removes the steady-state error** left by a constant disturbance such as a cold load.
> - A **feedforward** term can be added: a measurable disturbance such as a supply-voltage change is **compensated as soon as it occurs**, before the temperature is affected.

### Tutorial A Q1(a)：恒温器的抗扰，以及完美抗扰为什么还不够

> A room thermostat is used to maintain a comfortable indoor temperature despite changes in occupancy and weather conditions.
> (a) (i) Explain the concept of disturbance rejection in the context of a room thermostat.
> Provide two examples of disturbances and discuss how the control system responds to them. [3]
> (ii) A thermostat that perfectly rejects disturbances may still be considered unsatisfactory by occupants.
> Explain why this might occur and suggest one improvement to the control strategy. [2]

(i) 和 2023 卷 Q1(b) 一样，只是要两个扰动：先写抗扰的定义（扰动来了，输出仍能留在设定值附近），再举例写出整条链。
	整条链是：扰动 → 室温变化 → 传感器量到 → 误差出现 → 控制器纠正 → 回到设定值。
两个扰动挑方向相反的：一个让室温下降（室外降温），一个让室温上升（屋里人变多，或者阳光照进来）。
这样正好说明误差可正可负，纠正也有两个方向。
	误差 $e$ 等于设定值 $r$ 减去量到的室温；传感器准确时，量到的就是室温 $y$，所以 $e=r-y$。
	室温降了，$e$ 为正，加大暖气；室温升了，$e$ 为负，减小或关掉暖气。
还可以补一句定量的，前提是控制器不是一开一关，而是按误差的大小连续调节。
这时停稳以后，反馈把扰动造成的偏差缩小到原来的 $\dfrac{1}{1+L}$。
	这是 2025 卷 Q1(d) 推出的：$L$ 是回路增益（沿回路各方框的增益相乘），没有反馈时偏 $d$，有反馈时只偏 $\dfrac{d}{1+L}$。
	一开一关的控制器只有全开、全关两档，不是一个固定的倍数，这个式子用不上。

(ii) 问：抗扰做得很完美，住户为什么还不满意？
抗扰只管一个数，就是传感器量到的室温。
人觉得舒不舒服，不只看这个数。

第一个原因是暖气怎样开关。
题干没说暖气是哪一种，这里按开关式写（家用恒温器常见这种），答案里要写明这个假设。
下面再放一次 A3 开头那张室温图：
![[A-I 室温控制典型响应.png]]
- 灰线是开关式：暖气一会儿全开，一会儿全关，室温在 21～23 °C 之间来回摆。
- 70 分钟开窗以后，灰线仍然在 22 °C 上下摆，整体只低了约 0.3 °C：开关式一偏冷就全功率加热，开窗这个扰动几乎被抵消掉，这就是题目说的抗扰做得很好。
- 留下的摆动是开关本身造成的，不是扰动造成的；室温忽高忽低，暖气开关时有响声，送热风的暖气还会一阵热一阵凉，住户会觉得不舒服。

第二个原因是有些东西量不到：恒温器的传感器只量空气温度，湿度、冷墙、穿堂风都量不到。

改进只要写一项：把开关式换成连续调节的 PI 控制，就是图里黑线那种功率能连续调的暖气。
暖气的功率平滑地变，就没有一开一关的摆动和响声。
用 PI 而不是只用 P：只按误差大小调，室温会停在比设定值低一点的地方（A3 的稳态误差），积分作用把这一点消掉。
代价是扰动来时室温会先掉一截再回来：图上黑线开窗后掉了约 1.2 °C，约 20 分钟才回到 22 °C；增益调大一些掉得少一些（A3 的 ①），但不能大到来回振荡。

核对：题目五个要求逐个对答案：explain（抗扰的定义）、two examples（例 1、例 2）、discuss（每个例子怎样纠正，再加 $1+L$ 一句）、explain why（开关式的摆动、量不到舒适度）、suggest one improvement（PI 连续调节）。

> [!success] 考场答案
> (i) 抗扰的含义、两个扰动和系统的响应：
> - **Disturbance rejection** means that the thermostat loop **keeps the room temperature at the setpoint despite disturbances**, i.e. inputs that the controller does not choose, such as the weather or the number of occupants.
> - **Example 1: a drop in the outdoor temperature** (or an open window) increases the heat loss.
> 	The temperature **falls**, the **error $e=r-y$** (setpoint $r$ minus measured temperature $y$) **becomes positive**, and the controller **increases the heating** until the temperature returns to the setpoint.
> - **Example 2: more occupants** (or direct sunlight) add heat.
> 	The temperature **rises**, the error becomes negative, and the controller **reduces or switches off the heating**.
> - The loop does not need to know the cause: any disturbance shows up as a **change in the measured temperature**, and **feedback** corrects it.
> - If the controller adjusts the heating **in proportion to the error** (rather than switching it on and off), the steady-state effect of a constant disturbance on the temperature is **reduced by the factor $1+L$**, where $L$ is the loop gain.
>
> (ii) 不满意的原因和一项改进：
> - Disturbance rejection only constrains the **measured air temperature**, not how comfortable the room feels or how the heater behaves.
> - Assuming **on–off control** (the question does not say which heater is used), the heater **switches on and off frequently**: the average temperature stays at the setpoint, but the temperature **swings around it**, and the occupants notice **noise and alternating hot and cool air**.
> - The sensor also **does not capture comfort**, such as humidity, cold walls and windows, and draughts.
> - **Improvement**: use **continuous (PI) control** that **modulates the heating power smoothly** instead of switching on and off, which removes the frequent switching and the temperature swings it causes; the **integral action** keeps the temperature at the setpoint, and the gains are tuned so that the room still **recovers quickly** after a disturbance.

> 讲义里的详细版：[[A-I 控制系统导论#4.1 扰动从哪里来|扰动从哪里来]]、[[A-I 控制系统导论#4.2 抗扰|抗扰]]、[[A-I 控制系统导论#4.4 把扰动的影响压得更小|把扰动的影响压得更小]]。

## A4 零极点、稳定性与设计建议

两份卷考过 3 问，共 14 分：画零极点图并判稳，给质量-弹簧-阻尼系统提设计建议，判断增益增大时系统稳不稳。

### 极点决定系统稳不稳

判断系统稳不稳，要先写出它的传递函数，再看传递函数的极点；写传递函数要用拉普拉斯变换。
**拉普拉斯变换**（Laplace transform）把随时间变的量 $y(t)$ 换成复数 $s$ 的函数 $Y(s)$，变换以后的量写成大写字母：
$$
Y(s)=\int_{0}^{\infty}y(t)\,e^{-st}\,\mathrm{d}t
$$
由这个定义能推出下面要用的三件事：
- **求导变成乘 $s$**：$\dot{y}$ 的变换是 $sY(s)-y(0)$；初始值为零时就是 $sY(s)$。
	分部积分：$\displaystyle\int_{0}^{\infty}\dot{y}\,e^{-st}\,\mathrm{d}t=\Bigl[y\,e^{-st}\Bigr]_{0}^{\infty}+s\int_{0}^{\infty}y\,e^{-st}\,\mathrm{d}t=-y(0)+sY(s)$（$t\to\infty$ 时 $y\,e^{-st}\to0$）。
- **单位冲激的变换是 1**：冲激只在 $t=0$ 那一瞬间有、总量是 1，积分只取到 $e^{-s\cdot0}=1$。
- **$e^{pt}$ 的变换是 $\dfrac{1}{s-p}$**：$\displaystyle\int_{0}^{\infty}e^{pt}e^{-st}\,\mathrm{d}t=\int_{0}^{\infty}e^{-(s-p)t}\,\mathrm{d}t=\frac{1}{s-p}$（$s$ 的实部大于 $p$ 的实部时积分收敛）。
	反过来，$\dfrac{1}{s-p}$ 变回时间就是 $e^{pt}$。

**传递函数**（transfer function）$H(s)$ 是初始值为零时，输出的拉普拉斯变换除以输入的拉普拉斯变换。
常系数的线性微分方程，每一项都是常数乘输出或输入的某一阶导数。
系统能用这种方程描述时，传递函数是一个分式：
- 初始值都取零，求 $n$ 次导就把"求导变成乘 $s$"连用 $n$ 次，变成乘 $s^{n}$；所以每一项变换以后都是常数乘 $s$ 的几次方，再乘 $Y$ 或 $X$。
- 输出的各项合起来是"$s$ 的多项式乘 $Y$"，输入的各项合起来是"$s$ 的多项式乘 $X$"。
- 两边相除，$H(s)=\dfrac{Y}{X}$ 的分子、分母都是 $s$ 的多项式。

分式有两种特别的 $s$：
- 让分子等于零的 $s$，叫**零点**（zero）。
- 让分母等于零的 $s$，叫**极点**（pole）。

判断稳不稳，看系统自己怎样动：系统原来静止，敲它一下（A2 的单位冲激，时间极短、总量是 1），看输出最后回不回到零。
回到零，叫**稳定**（stable）。
敲一下的输出，变换以后正好是 $H(s)$：传递函数的定义倒过来用，输出的变换等于 $H(s)$ 乘输入的变换，而冲激的变换是 1。
把 $H(s)$ 拆成**部分分式**（partial fractions，几个简单的分式相加）：分子的次数比分母低、极点不重复时，每个极点 $p$ 对应一项 $\dfrac{A}{s-p}$，$A$ 是一个常数。
	例如 $\dfrac{1}{(s+1)(s+2)}=\dfrac{1}{s+1}-\dfrac{1}{s+2}$：右边通分，$\dfrac{(s+2)-(s+1)}{(s+1)(s+2)}=\dfrac{1}{(s+1)(s+2)}$，回到左边。
	极点重复时，还会多出 $\dfrac{A}{(s-p)^{2}}$ 这样的项，它变回时间是 $t\,e^{pt}$（分部积分可得 $\int_{0}^{\infty}t\,e^{pt}e^{-st}\,\mathrm{d}t=\dfrac{1}{(s-p)^{2}}$）。
	$p$ 的实部小于零时，$e^{pt}$ 变小得比 $t$ 变大得快，这一项最后仍是零；$p$ 的实部等于零时，$e^{pt}$ 不变小，乘上 $t$ 就越来越大。
$\dfrac{1}{s-p}$ 变回时间是 $e^{pt}$，所以输出里有一项 $A\,e^{pt}$：
- 极点是 $-2$，就有一项 $e^{-2t}$，很快变成零。
- 极点是 $2$，就有一项 $e^{2t}$，越来越大。
- 极点是一对共轭复数 $\sigma\pm j\omega$：两个极点各出一项，$e^{(\sigma+j\omega)t}=e^{\sigma t}e^{j\omega t}$，而 $e^{j\omega t}=\cos\omega t+j\sin\omega t$。
	$H(s)$ 的系数都是实数，所以两项的系数也互为共轭，相加以后虚部抵消。
	剩下 $e^{\sigma t}$ 乘 $\cos\omega t$ 和 $\sin\omega t$ 的组合，这个组合仍是一个角频率为 $\omega$ 的正弦。
	$\omega$ 是**角频率**（angular frequency），每秒转过的弧度；每秒振荡 $\dfrac{\omega}{2\pi}$ 次。
	所以输出按 $e^{\sigma t}$ 变小或变大，同时来回振荡。

把极点画在平面上，横轴是实部，竖轴是虚部，这个平面叫 $s$ 平面。
极点在哪里，输出就是什么样子：
![[A-II 极点位置与冲激响应.png]]
图里每一行是一种位置，stable 是稳定，marginal 是临界，unstable 是不稳定。
左两列是一个实数极点（real pole），右两列是一对共轭复数极点（complex pair）；灰虚线是包络 $\pm e^{\sigma t}$，振荡被它夹着。
- 极点的实部小于零，在**左半平面**（left half-plane）：这一项越来越小。
- 实部等于零，在虚轴上：这一项不变小，也不变大（极点重复时例外：上面的 $t\,e^{pt}$ 越来越大）。
- 实部大于零，在**右半平面**（right half-plane）：这一项越来越大。

所以**所有极点都在左半平面，系统才稳定**：敲一下以后，输出最后回到零。
只要有一个极点在右半平面，就不稳定：不管它带来的是一直变大的 $e^{2t}$，还是越摆越大的振荡。
极点在虚轴上、而且不重复，叫**临界稳定**（marginally stable），不算稳定：极点是 0 时，那一项是一个不变的常数；极点是 $\pm j\omega$ 时，输出一直等幅地晃。
虚轴上的极点重复时，那一项是 $t\,e^{pt}$，越来越大，就是不稳定。
零点只改变每一项前面的系数 $A$，不改变 $e^{pt}$ 本身，所以和稳不稳没有关系。
零点碰巧和某个极点重合时，分子、分母里的这个因子约掉，那一项从这个输出里消失。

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
图里 LHP、RHP 是左、右半平面（left / right half-plane）的缩写。

**第 4 步，判稳。** 判据是所有极点都在左半平面（实部小于零）才稳定。
三个极点的实部是 $-2$、$-1$、$-1$，都小于零，都在左半平面，所以稳定。
零点不影响稳不稳：零点只改变每一项的系数，不改变 $e^{pt}$。
结论里要写出每个极点的实部，只写一个 stable 不够。

核对：把求出的根代回各自的因子。
- $s=-2$：$s+2=0$。
- $s=-1+j$：$(-1+j)^{2}=1-2j+j^{2}=-2j$，所以 $s^{2}+2s+2=-2j+(-2+2j)+2=0$；$-1-j$ 是它的共轭，也满足（多项式的系数都是实数，复数根总是共轭成对出现）。
- 零点 $-1$、$-3$ 分别让 $s+1$、$s+3$ 等于零。

> [!success] 考场答案
> - **Zeros** (roots of the numerator): $s=-1$ and $s=-3$.
> - **Poles** (roots of the denominator): $s=-2$ and $s=-1\pm j$, from $s^{2}+2s+2=(s+1)^{2}+1=0$.
> - **Pole-zero diagram** (real and imaginary axes with a scale): **zeros ○** at $-1$ and $-3$ on the real axis, **poles ×** at $-2$ on the real axis and at $-1\pm j$.
> ![[A-II 2023 卷 Q1c 零极点图.png|400]]
> - **All poles lie in the left half of the $s$-plane** (real parts $-2$, $-1$, $-1$), so the system is **stable**; the zeros do not affect stability.

### 质量、弹簧、阻尼各管什么

2023 卷 Q3(d) 的对象，是一个用弹簧和阻尼器连着的质量块，卷面上的 Figure Q3 是这样的：
![[真题 2023 卷 Figure Q3.png|220]]
先看这三个零件怎样影响运动。

图里质量块竖着挂，质量记作 $m$，离开平衡位置的距离记作 $y$（向下为正）。
	质量块还受重力。在平衡位置，弹簧已经伸长了一段，拉力正好托住重力；$y$ 从平衡位置量起，重力和这一段伸长的拉力就抵消了。
除此以外，它受三个力：
- 外力 $u$ 向下推。
- 弹簧往回拉，拉力是 $ky$（胡克定律：拉力和伸长成正比）。
	$k$ 是弹簧有多硬。
- 阻尼器往回拖，拖力是 $b\dot{y}$（$\dot{y}$ 是速度，字母上一个点表示求一次导）。
	$b$ 是阻尼系数。
	阻尼器像装满油的打气筒，动得越快，往回拖得越用力。

质量乘加速度等于合力，$m\ddot{y}=u-ky-b\dot{y}$（$\ddot{y}$ 是加速度，两个点表示求两次导），移项得 $m\ddot{y}+b\dot{y}+ky=u$。

求传递函数，两边做拉普拉斯变换。
初始位置和速度都是零时，每求一次导换成乘一个 $s$：$ms^{2}Y+bsY+kY=U$。
提出 $Y$，$(ms^{2}+bs+k)\,Y=U$：
$$
G(s)=\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
$$

看它动得好不好，用**阶跃输入**（step input）来试：推力突然加上，以后不变。
质量块最后停下来的位置，叫终值。
冲过终值的部分，叫**超调**（overshoot），常用它占终值的百分比表示。
	A3 室温图里的 overshoot 是冲过设定值的一段；输出最后停在设定值时，终值就是设定值，两种说法一样。

分母是 $s$ 的二次式，这样的系统叫二阶系统。
分母各项系数都是正数时，二阶系统的分母都能写成统一的样子 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$，用两个参数 $\zeta$、$\omega_n$ 描述。
质量块的分母 $ms^{2}+bs+k$ 先除以 $m$（分子也除以 $m$，极点不变），得 $s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$，和统一的样子逐项对照：
- $\omega_n^{2}=\dfrac{k}{m}$，所以 $\omega_n=\sqrt{\dfrac{k}{m}}$。
- $2\zeta\omega_n=\dfrac{b}{m}$，所以 $\zeta=\dfrac{b}{2m\omega_n}=\dfrac{b}{2m\sqrt{k/m}}=\dfrac{b}{2\sqrt{mk}}$（因为 $m\sqrt{k/m}=\sqrt{mk}$）。

两个参数各管一件事。
用求根公式解 $s^{2}+2\zeta\omega_ns+\omega_n^{2}=0$：
$$
s=\frac{-2\zeta\omega_n\pm\sqrt{4\zeta^{2}\omega_n^{2}-4\omega_n^{2}}}{2}=-\zeta\omega_n\pm\omega_n\sqrt{\zeta^{2}-1}
$$
根号里提出 $4\omega_n^{2}$：$\sqrt{4\omega_n^{2}(\zeta^{2}-1)}=2\omega_n\sqrt{\zeta^{2}-1}$，和前面的 $-2\zeta\omega_n$ 一起除以 2，就是等号右边。
$0<\zeta<1$ 时根号里是负数，两个极点是一对共轭复数，$s=-\zeta\omega_n\pm j\,\omega_n\sqrt{1-\zeta^{2}}$：
- $\omega_n$ 是**无阻尼自然频率**（undamped natural frequency），管快慢。
	极点到原点的距离是 $\sqrt{(\zeta\omega_n)^{2}+\omega_n^{2}(1-\zeta^{2})}=\sqrt{\zeta^{2}\omega_n^{2}+\omega_n^{2}-\zeta^{2}\omega_n^{2}}=\omega_n$。
	$\zeta$ 不变时，$\omega_n$ 越大，极点的实部、虚部按同一比例变大，衰减和振荡都越快。
	叫"无阻尼"，是因为 $\zeta=0$（没有阻尼）时极点是 $\pm j\omega_n$，系统按角频率 $\omega_n$ 一直振荡。
- $\zeta$ 是**阻尼比**（damping ratio），管冲过头多少。
	$\omega_n$ 不变时，$\zeta$ 越小，实部 $-\zeta\omega_n$ 的绝对值越小，虚部越大，振荡得多、衰减得慢，冲过头越多。

冲过头多少可以算出来。
阶跃响应的振荡部分是 $e^{-\zeta\omega_nt}$ 乘一个正弦，正弦的角频率是极点的虚部 $\omega_n\sqrt{1-\zeta^{2}}$。
从 0 开始，过半个周期，即 $t_p=\dfrac{\pi}{\omega_n\sqrt{1-\zeta^{2}}}$，输出到达第一个峰。
第一个峰冲过终值的比例记作 $M_p$。
它正好等于 $e^{-\zeta\omega_nt}$ 在 $t_p$ 这一刻的值。
把 $t_p$ 代进指数，$\omega_n$ 约掉：$\zeta\omega_n\cdot\dfrac{\pi}{\omega_n\sqrt{1-\zeta^{2}}}=\dfrac{\pi\zeta}{\sqrt{1-\zeta^{2}}}$，所以
$$
M_p=e^{-\zeta\omega_nt_p}=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}\qquad(0<\zeta<1)
$$

> [!example]- 为什么峰在半个周期处，峰值又正好是 e 的这一次方
> 1. 把终值当作 1：用统一的样子 $H(s)=\dfrac{\omega_n^{2}}{s^{2}+2\zeta\omega_ns+\omega_n^{2}}$，对应的方程是 $\ddot{y}+2\zeta\omega_n\dot{y}+\omega_n^{2}y=\omega_n^{2}u$。阶跃输入 $u=1$，停稳以后 $\dot{y}$、$\ddot{y}$ 都是零，只剩 $\omega_n^{2}y=\omega_n^{2}$，终值 $y=1$。
> 2. 记 $a=\zeta\omega_n$，$\omega_d=\omega_n\sqrt{1-\zeta^{2}}$。$a^{2}+\omega_d^{2}=\zeta^{2}\omega_n^{2}+\omega_n^{2}-\zeta^{2}\omega_n^{2}=\omega_n^{2}$，所以 $(s+a)^{2}+\omega_d^{2}=s^{2}+2as+a^{2}+\omega_d^{2}=s^{2}+2\zeta\omega_ns+\omega_n^{2}$，分母可以写成 $(s+a)^{2}+\omega_d^{2}$。
> 3. 要用两个变换，都由 $e^{pt}$ 的变换 $\dfrac{1}{s-p}$ 取 $p=-a\pm j\omega_d$ 得到（用到 $e^{j\theta}+e^{-j\theta}=2\cos\theta$，$e^{j\theta}-e^{-j\theta}=2j\sin\theta$）：
> 	两项相加再除以 2，$e^{-at}\cos\omega_dt$ 的变换是 $\dfrac{1}{2}\Bigl(\dfrac{1}{s+a-j\omega_d}+\dfrac{1}{s+a+j\omega_d}\Bigr)=\dfrac{s+a}{(s+a)^{2}+\omega_d^{2}}$。
> 	两项相减再除以 $2j$，$e^{-at}\sin\omega_dt$ 的变换是 $\dfrac{1}{2j}\Bigl(\dfrac{1}{s+a-j\omega_d}-\dfrac{1}{s+a+j\omega_d}\Bigr)=\dfrac{\omega_d}{(s+a)^{2}+\omega_d^{2}}$。
> 4. 阶跃输入是常数 1，即 $e^{pt}$ 取 $p=0$，变换是 $\dfrac{1}{s}$；输出 $Y=\dfrac{\omega_n^{2}}{s\,[(s+a)^{2}+\omega_d^{2}]}$。拆成部分分式：
> 	$Y=\dfrac{1}{s}-\dfrac{s+2a}{(s+a)^{2}+\omega_d^{2}}=\dfrac{1}{s}-\dfrac{s+a}{(s+a)^{2}+\omega_d^{2}}-\dfrac{a}{\omega_d}\cdot\dfrac{\omega_d}{(s+a)^{2}+\omega_d^{2}}$。
> 	核对拆法：前两项通分，分子是 $(s+a)^{2}+\omega_d^{2}-s(s+2a)=a^{2}+\omega_d^{2}=\omega_n^{2}$，回到原式。
> 5. 按第 3 步变回时间：$y(t)=1-e^{-at}\Bigl(\cos\omega_dt+\dfrac{a}{\omega_d}\sin\omega_dt\Bigr)$。
> 6. 求导找峰：$\dot{y}=e^{-at}\Bigl(a\cos\omega_dt+\dfrac{a^{2}}{\omega_d}\sin\omega_dt+\omega_d\sin\omega_dt-a\cos\omega_dt\Bigr)=\dfrac{\omega_n^{2}}{\omega_d}e^{-at}\sin\omega_dt$。
> 	$0<t<\dfrac{\pi}{\omega_d}$ 时 $\dot{y}>0$，输出一直上升；过了 $\dfrac{\pi}{\omega_d}$，$\dot{y}<0$，开始下降。所以第一个峰在 $t_p=\dfrac{\pi}{\omega_d}$，正好是半个周期。
> 7. 代入 $t_p$：$\cos\pi=-1$，$\sin\pi=0$，$y(t_p)=1+e^{-at_p}$，冲过终值 1 的比例就是 $e^{-at_p}=e^{-\zeta\omega_nt_p}$。
> 8. 第 5 步括号里的 $\cos\omega_dt+\dfrac{a}{\omega_d}\sin\omega_dt$ 可以合成一个正弦，振幅是 $\sqrt{1+\dfrac{a^{2}}{\omega_d^{2}}}=\dfrac{\sqrt{\omega_d^{2}+a^{2}}}{\omega_d}=\dfrac{\omega_n}{\omega_d}=\dfrac{1}{\sqrt{1-\zeta^{2}}}$；所以真正夹住阶跃响应的线是 $1\pm\dfrac{e^{-at}}{\sqrt{1-\zeta^{2}}}$。

常取 $\zeta\approx0.7$：$\sqrt{1-0.49}=0.714$，指数是 $-\pi\times0.7/0.714=-3.08$，$e^{-3.08}=0.046$，超调是终值的 4.6 %。
超调已经很小，上升又不太慢，是"升得快"和"冲得少"之间的折中。
$\zeta$ 再大，超调更小，但阻尼器拖得更用力，上升（从 0 升到终值附近）变慢：$\omega_n=5$ 时，升到终值的 90 %，$\zeta=0.7$ 约要 0.53 s，$\zeta=1$ 约要 0.78 s（计算机算的阶跃响应）。
$\zeta\ge1$ 时，根号里的 $\zeta^{2}-1\ge0$，两个极点都是实数，响应里没有正弦，不再振荡。

两个系统对比着看：黑线 $\omega_n=5$、$\zeta=0.7$；蓝线 $m$、$b$ 不变，换了更硬的弹簧，$\omega_n=10$、$\zeta=0.35$。
![[A-II 二阶极点与阶跃响应.png]]
左图是极点，虚线圆的半径就是 $\omega_n$；两对极点的实部都是 $-\zeta\omega_n$：$5\times0.7=3.5$，$10\times0.35=3.5$，都是 $-3.5$。
右图是对阶跃输入的输出（除以终值）。
两条灰虚线是 $1\pm e^{-3.5t}$，画的是衰减的快慢：两条曲线离 1 的偏差都按 $e^{-3.5t}$ 缩小，所以收拢得一样快。
	真正夹住曲线的线，还要乘一个和 $\zeta$ 有关的常数 $\dfrac{1}{\sqrt{1-\zeta^{2}}}$（上面折叠框的第 8 步）。所以曲线可以稍微越出灰虚线，黑线开头一段就在下面那条虚线的下方。
	$t_p$ 是到达第一个峰的时间；$t_s$ 是进入终值 ±2 % 的绿色带、不再出来的时间，叫停稳时间。

黑线 $\zeta=0.7$，几乎不冲过头。
蓝线：$k$ 变成 4 倍，$\sqrt{4}=2$，所以 $\omega_n=\sqrt{k/m}$ 加倍，图上蓝线升得更快；可是 $\zeta=\dfrac{b}{2\sqrt{mk}}$ 变成一半，降到 0.35。
代进 $M_p=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}$：$\sqrt{1-0.35^{2}}=0.937$，指数是 $-\pi\times0.35/0.937=-1.17$，$e^{-1.17}=0.31$，冲过头 31 %。

### 2023 卷 Q3(d)：质量-弹簧-阻尼系统的设计建议（3 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (d) Provide recommendations for designing the system shown in Figure Q3 with desired stability and response characteristics. [3]

卷面上的 Figure Q3：
![[真题 2023 卷 Figure Q3.png|220]]

这道题的 (a)–(c) 问是由图写运动方程、求传递函数，结果就是上面推的 $G(s)=\dfrac{1}{ms^{2}+bs+k}$：图里 $u$ 向下推，$y$ 从平衡位置量起，重力已经和弹簧的静伸长抵消。
3 分写三条，每条管一件事：
- **稳定**：分母除以 $m$ 是 $s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$，两个极点之积是常数项 $\dfrac{k}{m}$，之和是一次项系数取负号 $-\dfrac{b}{m}$。
	$m$、$b$、$k$ 都取正数时，积为正，两根同号，或者是一对共轭复数。
	同号的两个实根，和为负，所以都是负数；共轭复数的和等于实部的 2 倍，和为负，所以实部是负的。两种情况，两个极点都在左半平面。
	阻尼不能省：$b=0$ 时分母是 $ms^{2}+k$，令它为零，$s^{2}=-\dfrac{k}{m}$，极点 $s=\pm j\sqrt{k/m}$ 在虚轴上，质量块会一直等幅地晃下去。
- **快慢和超调**：弹簧硬一些、质量轻一些，$\omega_n=\sqrt{k/m}$ 变大，反应变快。
	弹簧变硬，$\zeta=\dfrac{b}{2\sqrt{mk}}$ 会变小，冲得更高，所以阻尼要跟着加大。
	由 $\zeta=\dfrac{b}{2\sqrt{mk}}$ 解出 $b=2\zeta\sqrt{mk}$：要保持 $\zeta\approx0.7$，$b=1.4\sqrt{mk}$，$b$ 要和 $\sqrt{k}$ 一起增大。
	阻尼要跟着加大这一点最容易漏。
- **停在哪里**：恒力 $F_0$ 推着，运动方程 $m\ddot{y}+b\dot{y}+ky=u$ 里 $u=F_0$；停下来以后速度、加速度都是零，只剩 $ky=F_0$，所以停在 $F_0/k$。
	如果 $m$、$b$、$k$ 都改不了，就加反馈控制：量出位置 $y$ 和速度 $\dot{y}$，推力取 $u=K_p(r-y)-K_d\dot{y}$（$r$ 是想要的位置，$K_p$、$K_d$ 是控制器的两个增益）。
	代进运动方程：$m\ddot{y}+b\dot{y}+ky=K_pr-K_py-K_d\dot{y}$，含 $y$ 的项移到左边，得 $m\ddot{y}+(b+K_d)\dot{y}+(k+K_p)y=K_pr$。
	两边做拉普拉斯变换（初始值为零），$\dfrac{Y}{R}=\dfrac{K_p}{ms^{2}+(b+K_d)s+(k+K_p)}$；加了反馈以后，传递函数的分母（闭环的分母）是 $ms^{2}+(b+K_d)s+(k+K_p)$。
	$K_p$ 相当于加硬弹簧，$K_d$ 相当于加大阻尼。和统一的样子对照：$\omega_n=\sqrt{\dfrac{k+K_p}{m}}$，$\zeta=\dfrac{b+K_d}{2\sqrt{m(k+K_p)}}$。两个一起选，就能把闭环极点（加了反馈以后的极点）放到 $\zeta\approx0.7$、$\omega_n$ 合适的位置。
	只用 $K_p$ 不够：$\zeta=\dfrac{b}{2\sqrt{m(k+K_p)}}$ 反而变小，冲得更高。

核对：
- 拿 $b=2\zeta\sqrt{mk}$ 验一组数：$m=1$、$k=4$、要 $\zeta=0.7$，得 $b=2\times0.7\times2=2.8$；代回 $\zeta=\dfrac{2.8}{2\sqrt{1\times4}}=0.7$，对上了。
- 三条对题目的两个要求：第一条管 stability，第二、三条管 response characteristics。

> [!success] 考场答案
> - **Stability**: with $G(s)=\dfrac{1}{ms^{2}+bs+k}$, both poles lie in the **left half-plane** when **$m$, $b$ and $k$ are all positive**.
> 	With $b=0$ the poles are on the imaginary axis and the mass **oscillates without decay**, so **damping must be included**.
> - **Response**: the **natural frequency** $\omega_n=\sqrt{k/m}$ sets the speed, so a **stiffer spring or a lighter mass** gives a **faster response**.
> 	The **damping ratio** $\zeta=\dfrac{b}{2\sqrt{mk}}$ sets the overshoot: choose $b$ for **$\zeta\approx0.7$** (about 4.6 % overshoot); a stiffer spring lowers $\zeta$, so **$b$ must grow with $\sqrt{k}$**.
> - **Steady state and control**: a constant force $F_0$ gives a final deflection $F_0/k$, so $k$ also sets the static deflection.
> 	If $m$, $b$ and $k$ cannot be changed, use **feedback control** of position and velocity, $u=K_p(r-y)-K_d\dot{y}$: the closed-loop denominator becomes $ms^{2}+(b+K_d)s+(k+K_p)$, so the **closed-loop poles can be placed** at the desired $\omega_n$ and $\zeta\approx0.7$.

### 2025 卷 Q3(b)(iii)：增益 k 从 0 增到 10 时的稳定性（5 分）

> Given the tuneable control system shown in Figure 3b,
> (iii) Comment on the stability of the system for tuneable control system as the control gain $k$ is increased from 0 to 10. [5]

按原卷 Figure 3b 重画的方框图：
![[A-II 2025 卷 Q3b 方框图.png]]

这里的 $k$ 是题目说的控制增益（control gain），也就是方框 $k$ 把输入放大的倍数，不是上一题的弹簧系数。
看到"可调增益"，容易以为调 $k$ 就能改变稳不稳。
先求从 $u$（整个系统的输入）到 $y$ 的传递函数，看 $k$ 出现在哪里。

求传递函数，就是把方框一个一个合并，主要用三条规则：
![[A-II 方框图三条规则.png|520]]
$G_1$、$G_2$、$G$、$H$ 都是方框的传递函数；信号经过一个方框，它的变换就乘上这个方框的传递函数（传递函数的定义倒过来用）。
- 首尾相接（串联）的相乘：信号先乘 $G_1$ 再乘 $G_2$，等于乘 $G_1G_2$。
- 并排（并联）的相加：两路分别乘 $G_1$、$G_2$ 再相加，等于乘 $G_1+G_2$。
- 一去一回的负反馈合成 $\dfrac{G}{1+GH}$，$G$ 是去的路上的方框，$H$ 是回来的路上的方框，$R$ 是这个回路的输入。
	输出 $Y=G(R-HY)=GR-GHY$，移项 $Y+GHY=GR$，提出 $Y$ 得 $Y(1+GH)=GR$，所以 $\dfrac{Y}{R}=\dfrac{G}{1+GH}$。
	这里的 $G$、$H$ 只是去路、回路上的方框，和上一题质量块的 $G(s)$、2023 卷 Q1(c) 的 $H(s)$ 不是一回事：那两个是整个系统的传递函数。

每合并一次，图就重画一次。

**第 1 步，黄色框里是一个负反馈，合成一个方框。**
![[A-II 2025 卷 Q3b 化简 1.png|620]]
从 $u$ 走到 $x_1$，经过 $\dfrac{1}{s+3}$；从 $x_1$ 回到求和点，经过 $\dfrac{1}{s-2}$。
代入 $\dfrac{G}{1+GH}$，$G=\dfrac{1}{s+3}$，$H=\dfrac{1}{s-2}$，分子、分母同乘 $(s+3)(s-2)$。
其中 $(s+3)(s-2)=s^{2}-2s+3s-6=s^{2}+s-6$，加 1 得 $s^{2}+s-5$：
$$
\frac{X_1}{U}=\frac{\dfrac{1}{s+3}}{1+\dfrac{1}{(s+3)(s-2)}}=\frac{s-2}{(s+3)(s-2)+1}=\frac{s-2}{s^{2}+s-5}
$$
**第 2 步，蓝色框里是并联，相加。**
![[A-II 2025 卷 Q3b 化简 2.png|620]]
从 $x_1$ 到 $y$ 有两条路：上面一条直接过去，等于乘 1；下面一条经过 $\dfrac{1}{s-2}$ 和 $k$，乘 $\dfrac{k}{s-2}$。
	原图里，下面一条路从 $x_2$ 出发；$x_2$ 是 $x_1$ 经过 $\dfrac{1}{s-2}$ 得到的（$X_2=\dfrac{1}{s-2}X_1$）。
	黄色框合并以后，$x_1$ 经过 $\dfrac{1}{s-2}$ 的那一段已经包进黄色方框里。
	所以重画时，让下面一条路从 $x_1$ 出发、先经过 $\dfrac{1}{s-2}$，得到的还是 $x_2$（图里 $x_2$ 标在这个方框后面），结果一样。
	一条线分成两条的那个点叫**分支点**（branch point）；这一步叫挪分支点，不在上面三条规则里。
两条路相加，通分：
$$
1+\frac{k}{s-2}=\frac{s-2}{s-2}+\frac{k}{s-2}=\frac{s-2+k}{s-2}
$$

**第 3 步，剩下两个方框串联，相乘。**
![[A-II 2025 卷 Q3b 化简 3.png|620]]
$s-2$ 上下约掉：
$$
\frac{Y}{U}=\frac{s-2}{s^{2}+s-5}\cdot\frac{s-2+k}{s-2}=\frac{s-2+k}{s^{2}+s-5}
$$
约分会把 $s-2$ 从式子里拿掉；如果系统里某个信号的分母含 $s-2$，约掉以后就看不到这个极点了。
所以约掉以前先查一下，系统里有没有哪个信号含 $s=2$ 这个极点：
- 第一个求和点（原图里 $u$ 进去的那个圆圈）出来的信号记作 $E_1$，$E_1=U-X_2$。
	$X_2=\dfrac{1}{s-2}X_1=\dfrac{1}{s-2}\cdot\dfrac{s-2}{s^{2}+s-5}U=\dfrac{U}{s^{2}+s-5}$。
	所以 $E_1=U-\dfrac{U}{s^{2}+s-5}=\dfrac{s^{2}+s-5-1}{s^{2}+s-5}U=\dfrac{s^{2}+s-6}{s^{2}+s-5}U$。
- $X_1=\dfrac{s-2}{s^{2}+s-5}U$，$Y=\dfrac{s-2+k}{s^{2}+s-5}U$。

每个信号的分母都只有 $s^{2}+s-5$，没有 $s-2$，所以约掉 $s-2$ 不会藏起哪个极点。

分母里没有 $k$。
分母 $s^{2}+s-5$ 是系统里每个信号共同的分母，叫**特征多项式**（characteristic polynomial），它的根就是系统的极点。
	输出的传递函数分子、分母没有约掉公因子时，它的分母就是特征多项式；约掉了公因子，就要回到每个信号去找。
$k$ 只在分子里，只能移动零点：零点由 $s-2+k=0$ 得 $s=2-k$，$k$ 从 0 到 10，零点从 2 移到 $-8$。
极点是分母的根，$k$ 怎样调都不动。
第 1 步的图里也看得出来：$k$ 接在黄色框的外面，信号经过 $k$ 就去了输出，不再绕回来。
![[A-II 2025 卷 Q3b 化简 1.png|420]]

**第 4 步，求极点。** 令分母 $s^{2}+s-5=0$，用求根公式：$s=\dfrac{-1\pm\sqrt{1+20}}{2}=\dfrac{-1\pm4.58}{2}$，即 $1.79$ 和 $-2.79$。
$1.79$ 在右半平面（这个极点带来的 $e^{1.79t}$ 越来越大），所以 $k$ 从 0 调到 10，系统一直不稳定。

核对：两根代回 $s^{2}+s-5$，$1.79^{2}+1.79-5=3.20+1.79-5\approx0$，$(-2.79)^{2}-2.79-5=7.78-2.79-5\approx0$；两根之和 $-1$ 等于一次项系数取负号，之积 $1.79\times(-2.79)\approx-5$ 等于常数项。

还有一个陷阱。
令零点 $2-k$ 等于极点 $\dfrac{-1+\sqrt{21}}{2}$，得 $k=2-\dfrac{-1+\sqrt{21}}{2}=\dfrac{4+1-\sqrt{21}}{2}=\dfrac{5-\sqrt{21}}{2}\approx0.21$。
分母可以分解成 $s^{2}+s-5=(s-1.79)(s+2.79)$，这时分子也是 $s-1.79$，约掉以后 $\dfrac{Y}{U}=\dfrac{1}{s+2.79}$，看上去是稳定的。
可是 $X_1=\dfrac{s-2}{s^{2}+s-5}\,U$，$X_2=\dfrac{1}{s^{2}+s-5}\,U$，分母里都还有 $1.79$ 这个极点。
输出 $y=x_1+k\,x_2$（图里 $y$ 是 $x_1$ 和 $k\,x_2$ 相加），$Y=\dfrac{s-2+k}{s^{2}+s-5}U$；$k\approx0.21$ 时分子正好是 $s-1.79$，和分母里的 $s-1.79$ 约掉，$Y$ 里就没有 $\dfrac{1}{s-1.79}$ 这一项，$e^{1.79t}$ 不出现在 $y$ 里。
方框里面的 $x_1$、$x_2$ 含 $e^{1.79t}$，一直在变大，只是在输出 $y$ 里正好抵消。
这种里面发散、输出看不出来的情形叫**内部不稳定**（internally unstable），$e^{1.79t}$ 这一项叫一个模态（mode）。
	第 3 步约掉 $s-2$ 时查过，系统里没有哪个信号含 $s=2$ 这个极点，约掉没有藏起什么。
	这里约掉的 1.79 却是黄色框那个内回路的极点，$x_1$、$x_2$ 里都有它。
	内回路就是 $u$ 进去、经过 $\dfrac{1}{s+3}$、再经 $\dfrac{1}{s-2}$ 绕回来的那一圈。
判断稳不稳，要看系统里所有信号的分母（这里都是 $s^{2}+s-5$），不能只看输出 $y$ 约分以后剩下的分母。

> [!success] 考场答案
> - The inner loop is a **negative feedback loop** with forward block $\dfrac{1}{s+3}$ and feedback block $\dfrac{1}{s-2}$:
> 	$\dfrac{X_1}{U}=\dfrac{\frac{1}{s+3}}{1+\frac{1}{(s+3)(s-2)}}=\dfrac{s-2}{s^{2}+s-5}$.
> - From $x_1$ to $y$ there are two **parallel** paths, $1$ and $\dfrac{k}{s-2}$, so $\dfrac{Y}{X_1}=\dfrac{s-2+k}{s-2}$ and the **transfer function** is $\dfrac{Y}{U}=\dfrac{s+k-2}{s^{2}+s-5}$.
> - The **denominator** $s^{2}+s-5$ (the **characteristic polynomial**) **does not contain $k$**: the gain $k$ lies **outside the feedback loop** and only moves the **zero** at $s=2-k$.
> - The **poles** are $s=\dfrac{-1\pm\sqrt{21}}{2}$, i.e. $1.79$ and $-2.79$, so **one pole is in the right half-plane**.
> - Hence the system is **unstable for every value of $k$ from 0 to 10**: increasing $k$ only moves the zero from $s=2$ to $s=-8$ and **cannot stabilise** the system.
> - **Remark**: at $k=\dfrac{5-\sqrt{21}}{2}\approx0.21$ the zero $s=2-k$ **cancels the unstable pole** and $\dfrac{Y}{U}$ reduces to $\dfrac{1}{s+2.79}$.
> 	The unstable mode $e^{1.79t}$ is **still present in $x_1$ and $x_2$** (it cannot be seen in $y$), so the system remains **internally unstable**.

> 讲义里的详细版：[[A-II 系统响应与稳定性#4.4 画零极点图并判稳|画零极点图并判稳]]、[[A-II 系统响应与稳定性#4.7 用极点指导设计|用极点指导设计]]、[[A-II 系统响应与稳定性#6.5 增益挪不动极点的情形|增益挪不动极点的情形]]。

## A5 控制目标、跟踪、调节器与伺服系统

两份卷考过 3 问，共 10 分，都是用自己的话说清概念，再配一个例子。

### 四条要求，两类系统

控制系统做得好不好，看四条，英文说法答题时可以直接用：
- **稳定性**（stability）：敲一下以后输出最后回到零，也就是 A4 的判据，所有极点都在左半平面。
	The system must be **stable at all times**.
- **跟踪**（tracking）：输出跟着参考输入走，参考输入就是 A1 里的设定值。
	The output must **follow the reference input** as closely as possible.
- **抗扰**（disturbance rejection）：扰动来了，输出也偏得很少。
	The output must be **as insensitive as possible to disturbances**.
- **鲁棒性**（robustness）：模型（描述系统的方程或传递函数）不完全准、系统用久了有变化，前三条仍然成立。
	These goals must **still be met when the model is not completely accurate**.

按参考输入变不变，控制系统分成两类：

| | **调节器**（regulator） | **伺服系统**（servo system） |
| --- | --- | --- |
| 参考输入 | 固定不变，或者很少改 | 一直在变 |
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

核对：题目要 key difference 和 an example for each：答案第一条写区别（参考输入变不变、主要任务是什么），第二、三条各一个例子，例子里都点明了参考输入变不变。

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
红色箭头是前车的速度，它不受本车的控制器支配，却会改变车距，所以对车距来说是扰动。

**(i) 控制目标和反馈。** 先写控制目标，再走一圈：雷达（或摄像头）量实际距离，和安全距离比较得到误差，控制器算出油门或刹车的命令，车速改变，距离跟着改变。
距离太小就减速，太大就加速，总往偏离的反方向纠正。

**(ii) 跟踪。** 跟踪的意思是输出一直贴住参考输入。
这一题可以从两层看：
- 车距：自适应巡航要求的安全距离一般随车速变（按"保持几秒的车程"来定），车越快，要留的距离越长。所以参考输入在变，实际距离要跟着它变。
- 车速：两车距离每秒的变化 = 前车速度 − 本车速度；要让距离不变，本车速度必须等于前车速度。前车速度一直在变，本车速度就得跟着它变。

对车距来说，前车速度的变化是扰动；对本车的车速来说，前车速度是它要跟上的目标。

再写前车突然减速的例子，按先后写成一条链：
前车减速 → 两车靠近 → 雷达量到距离小于安全距离 → 控制器减油门或刹车 → 本车减速 → 距离回到安全距离，此后按前车的新速度走。

核对：题目 (i) 两个要求，identify 对控制目标（保持安全车距），explain 对雷达量、比较、控制器、执行器、再量的一圈；(ii) 两个要求，describe 对两层跟踪，example 对前车减速的整条链。

> [!success] 考场答案
> (i) 控制目标和反馈：
> - **Control objective**: to **keep a safe following distance** from the vehicle ahead; the safe distance is the **desired output (reference input)** and the actual distance is the controlled output.
> - A **radar (or camera) sensor measures the actual distance** and feeds it back; the controller **compares it with the desired distance** to get the **error** and computes a **throttle or brake command**.
> - The **engine and brakes (actuators)** change the car's speed, which changes the distance; the distance is measured again, so the loop **keeps correcting the error**: if the gap is too small the car slows down, and if it is too large the car speeds up.
>
> (ii) 跟踪和前车减速：
> - **Tracking** means that the **output follows the reference input as closely as possible**.
> 	In adaptive cruise control (ACC) the reference input is the **desired (safe) following distance** and the output is the **actual distance to the vehicle ahead**.
> - The desired distance usually **increases with speed**, so the reference itself changes and the actual distance must follow it.
> - The distance can only be held if the car **matches the speed of the vehicle ahead**, so the car's speed must **track the lead vehicle's speed**, which changes with time.
> - **Example**: when the vehicle in front suddenly slows down, the **radar measures the gap shrinking** below the desired distance, the controller **reduces the throttle or applies the brakes**, and the car **decelerates until the gap returns to the desired distance**.
> 	It then keeps pace with the slower vehicle.

> 讲义里的详细版：[[A-II 系统响应与稳定性#1.2 调节器与伺服系统|调节器与伺服系统]]、[[A-II 系统响应与稳定性#1.3 例：自适应巡航|例：自适应巡航]]。

## A6 频率响应

2024 卷考过 1 问，6 分：求 LRC 电路（电感 $L$、电阻 $R$、电容 $C$ 串联）频率响应的幅值和相位。
这一节的 $L$、$R$ 指电感和电阻，和 A3 的回路增益 $L$、A4 方框图规则里的输入 $R$ 无关。

### 频率响应是什么

给一个线性时不变、稳定的系统（A2、A4）送一个正弦输入，等它平稳下来，输出也是同样频率的正弦。
输出和输入只有两处不同：振幅变了，时间上错开了一点：
![[A-II 正弦输入的稳态输出.png]]
图里的系统是 $H(s)=\dfrac{1}{s+1}$；左边灰线是输入，彩色线是输出，右边两幅先不看。
- 上面一幅输入的角频率是 1 rad/s，一个周期是 $\dfrac{2\pi}{1}=6.28$ s；输出小一点、晚一点。
- 下面一幅是 10 rad/s，一个周期是 $\dfrac{2\pi}{10}=0.628$ s（看横轴的刻度）；输出更小，晚的时间占一个周期的比例也更大。

两处不同各用一个数表示：
- 输出的振幅是输入的几倍，叫**幅值**（magnitude）。
- 输出比输入超前多少度，叫**相位**（phase）：错开的时间除以周期，再乘 $360^{\circ}$；输出落后时，相位是负的。
	图里两幅的输出都落后，相位是 $-45^{\circ}$ 和 $-84.3^{\circ}$。

两个数都随角频率变化，怎样变化就叫**频率响应**（frequency response）。

### 怎样算：把 s 换成 jω

求法只有一句话：**把传递函数里的 $s$ 换成 $j\omega$**，得到一个复数 $H(j\omega)$；它的模就是幅值，它的角就是相位。
$j$ 是虚数单位（$j^{2}=-1$），$\omega$ 是输入正弦的角频率（rad/s）。

为什么这样算，分三步看。

**第 1 步，用 $e^{j\omega t}$ 代替正弦。** 欧拉公式 $e^{j\omega t}=\cos\omega t+j\sin\omega t$（A4 讲复数极点时用过；那里的 $\omega$ 是极点的虚部，这里的 $\omega$ 是输入正弦的角频率），$\cos\omega t$ 是 $e^{j\omega t}$ 的实部。
系统是线性的：输入 $\cos\omega t+j\sin\omega t$ 的输出，等于 $\cos\omega t$ 的输出加上 $j$ 乘 $\sin\omega t$ 的输出（卷积 $y=\int x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$ 里的倍数 $j$ 也能提出来）。
冲激响应 $h(t)$ 是实数，这两个输出都是实数，所以 $\cos\omega t$ 的输出就是总输出的实部：先算输入 $e^{j\omega t}$ 的输出，最后取实部就行。

**第 2 步，输入 $e^{st}$ 时，输出是 $H(s)\,e^{st}$。** A2 的卷积是 $y(t)=\int x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$。
把积分变量换成 $\tau'=t-\tau$：$\mathrm{d}\tau=-\mathrm{d}\tau'$，上下限跟着对调，负号和对调抵消。
敲之前系统不动，$h$ 在负的时刻是零，所以从 0 积起，得 $y(t)=\int_{0}^{\infty}h(\tau')\,x(t-\tau')\,\mathrm{d}\tau'$。
代入 $x(t-\tau')=e^{s(t-\tau')}=e^{st}e^{-s\tau'}$；$e^{st}$ 和积分变量无关，提到外面：
$$
y(t)=e^{st}\int_{0}^{\infty}h(\tau')\,e^{-s\tau'}\,\mathrm{d}\tau'=H(s)\,e^{st}
$$
后一个积分正是冲激响应的拉普拉斯变换（A4 的定义 $Y(s)=\int_{0}^{\infty}y(t)\,e^{-st}\,\mathrm{d}t$）；冲激的变换是 1，冲激响应的变换就是传递函数 $H(s)$。
输入如果从 $t=0$ 才开始，输出里还多出系统自己的 $e^{pt}$ 项；系统稳定，极点都在左半平面，这些项慢慢变成零，剩下的就是 $H(s)\,e^{st}$。

**第 3 步，取 $s=j\omega$。** $H(j\omega)$ 是一个复数，写成"模 × $e^{j\cdot\text{角}}$"，即 $\lvert H\rvert e^{j\angle H}$。
输出是 $\lvert H\rvert e^{j\angle H}\,e^{j\omega t}=\lvert H\rvert e^{j(\omega t+\angle H)}$，取实部是 $\lvert H\rvert\cos(\omega t+\angle H)$。
和输入 $\cos\omega t$ 比：振幅乘了 $\lvert H\rvert$，就是幅值；角度多了 $\angle H$，就是相位。
	$\cos(\omega t+\angle H)$ 比 $\cos\omega t$ 提前 $\angle H/\omega$ 秒，占一个周期 $2\pi/\omega$ 的 $\angle H/2\pi$，乘 $360^{\circ}$ 正好是 $\angle H$ 换成度数，和上面相位的定义一致。

复数 $a+jb$（$a$ 是实部，$b$ 是虚部）画在平面上是一个点，它的角是从正实轴转到这个点的方向：
- 模是 $\sqrt{a^{2}+b^{2}}$。
- $a>0$ 时，角是 $\arctan\dfrac{b}{a}$（$b$ 为负时角也为负）。
- $a=0$ 时，$b>0$ 角是 $90^{\circ}$，$b<0$ 角是 $-90^{\circ}$。
- $a<0$、$b>0$ 时，角是 $180^{\circ}-\arctan\dfrac{b}{\lvert a\rvert}$；$a<0$、$b=0$ 时，角是 $180^{\circ}$。

分式的模是分子的模除以分母的模，分式的角是分子的角减去分母的角。
拿开头那张图的系统 $H(s)=\dfrac{1}{s+1}$ 试一下，先取 $\omega=1$：$H(j1)=\dfrac{1}{1+j}$。
分母 $1+j$ 的模是 $\sqrt{1^{2}+1^{2}}=\sqrt{2}$，角是 $\arctan1=45^{\circ}$；分子 1 的模是 1，角是 $0^{\circ}$。
所以幅值是 $\dfrac{1}{\sqrt{2}}=0.707$，相位是 $0^{\circ}-45^{\circ}=-45^{\circ}$。
再取 $\omega=10$：$H(j10)=\dfrac{1}{1+10j}$，幅值 $\dfrac{1}{\sqrt{1+100}}=0.0995$，相位 $0^{\circ}-\arctan10=-84.3^{\circ}$。
再看一次开头那张图：
![[A-II 正弦输入的稳态输出.png]]
左边两幅量出来的振幅和错开的角度，正是这两组数。
右边两幅画的是 $\dfrac{1}{s+1}$ 的频率响应：横轴是角频率 $\omega$，用对数刻度（每一大格大 10 倍）；上面一条是幅值 $\lvert H(j\omega)\rvert$，下面一条是相位 $\varphi(\omega)$。
	两条线上的圆点，就是上面算的两组数。

### 2024 卷 Q2(b)(iii)：LRC 电路的频率响应（6 分）

> Figure 2 illustrates an inductor-resistor-capacitor (LRC) circuit driven by a voltage input $V_i(t)$.
> iii.) Determine the frequency response of the system in terms of magnitude and phase. [6]

按原卷 Figure 2 重画的电路，输出是电容两端的电压：
![[A-II RLC 电路图.png|560]]

这道题的 i、ii 两问是由电路求传递函数，过程简单回顾一下：
- 电容两端的电压是输出，随时间变的电压记作小写 $v_o$（图里写作 $V_o(t)$）；电容的电流等于电容乘它两端电压的变化率，$i=C\dot{v}_o$。
- 沿回路，电源电压等于三个元件的电压之和；电感两端的电压等于电感乘电流的变化率，所以 $v_i=L\dot{i}+Ri+v_o=LC\ddot{v}_o+RC\dot{v}_o+v_o$。
- 两边做拉普拉斯变换（初始值为零，每求一次导乘一个 $s$，变换以后写成大写），$V_i=(LCs^{2}+RCs+1)\,V_o$，所以 $H(s)=\dfrac{V_o}{V_i}=\dfrac{1}{LCs^{2}+RCs+1}$。

**第 1 步，代入 $s=j\omega$。** $s^{2}=(j\omega)^{2}=-\omega^{2}$，所以 $LCs^{2}+1$ 变成 $1-LC\omega^{2}$，是实部；$RCs$ 变成 $jRC\omega$，虚部是 $RC\omega$：
$$
H(j\omega)=\frac{1}{(1-LC\omega^{2})+jRC\omega}
$$

**第 2 步，求幅值。** 分子的模是 1，分母的模是实部平方加虚部平方，再开根号：
$$
\lvert H(j\omega)\rvert=\frac{1}{\sqrt{(1-LC\omega^{2})^{2}+(RC\omega)^{2}}}
$$

**第 3 步，求相位。** 分子是 1，角是 $0^{\circ}$，所以相位等于分母的角取负号。
分母的虚部 $RC\omega$ 总是正的，实部 $1-LC\omega^{2}$ 却会变号。
分界在 $LC\omega^{2}=1$：$\omega^{2}=\dfrac{1}{LC}$，$\omega$ 取正值，$\omega=\dfrac{1}{\sqrt{LC}}$。
所以要分三段写，对应复数 $a+jb$ 的角的三种情形：$a>0$ 时 $\arctan\dfrac{b}{a}$，$a=0$ 时 $90^{\circ}$，$a<0$ 时 $180^{\circ}-\arctan\dfrac{b}{\lvert a\rvert}$。
	英文答案里相位记作 $\varphi(\omega)$，$\tan^{-1}$ 就是 arctan。

| 频率 | 分母的实部 | 相位 |
| --- | --- | --- |
| $\omega<\dfrac{1}{\sqrt{LC}}$ | 正 | $-\arctan\dfrac{RC\omega}{1-LC\omega^{2}}$ |
| $\omega=\dfrac{1}{\sqrt{LC}}$ | 0 | $-90^{\circ}$ |
| $\omega>\dfrac{1}{\sqrt{LC}}$ | 负 | $-180^{\circ}+\arctan\dfrac{RC\omega}{LC\omega^{2}-1}$ |

第三段这样来：实部为负时，分母的角是 $180^{\circ}-\arctan\dfrac{RC\omega}{\lvert1-LC\omega^{2}\rvert}$，而 $\lvert1-LC\omega^{2}\rvert=LC\omega^{2}-1$；取负号，得 $-180^{\circ}+\arctan\dfrac{RC\omega}{LC\omega^{2}-1}$。
最容易错的就是第三段：实部变负以后还用第一段的公式 $-\arctan\dfrac{RC\omega}{1-LC\omega^{2}}$。
	arctan 里的分母是负数，算出负角 $-\arctan\dfrac{RC\omega}{LC\omega^{2}-1}$，前面再取负号，成了正的相位 $+\arctan\dfrac{RC\omega}{LC\omega^{2}-1}$。
	正确值是 $-180^{\circ}+\arctan\dfrac{RC\omega}{LC\omega^{2}-1}$，两者正好差 $180^{\circ}$。

**第 4 步，核对：看两头和中间。** 拿算出的式子和电路的道理对一对；两头和中间的值，答案的最后一条也要写上。
幅值是 $\dfrac{1}{\sqrt{(1-LC\omega^{2})^{2}+(RC\omega)^{2}}}$：
- 频率很低，$\omega\to0$：幅值 $\dfrac{1}{\sqrt{1+0}}=1$，相位 $-\arctan0=0^{\circ}$，信号原样通过。
	低频时电容像断开，没有电流，电阻、电感上都没有电压，输出等于输入，对得上。
- 频率很高，$\omega\to\infty$：根号里趋向无穷，幅值趋向 0；第三段 arctan 里分子是 $\omega$ 的一次、分母是二次，比值趋向 0，相位趋向 $-180^{\circ}$，信号传不过去。
	高频时电容像短路，输出电压趋向零，对得上。

中间 $\omega=\dfrac{1}{\sqrt{LC}}$ 处，分母 $(1-LC\omega^{2})+jRC\omega$ 的实部是零，只剩虚部 $RC\omega=\dfrac{RC}{\sqrt{LC}}$。
所以幅值是 $\dfrac{\sqrt{LC}}{RC}=\dfrac{1}{R}\cdot\dfrac{\sqrt{LC}}{C}=\dfrac{1}{R}\sqrt{\dfrac{L}{C}}$（$C=\sqrt{C^{2}}$，所以 $\dfrac{\sqrt{LC}}{C}=\sqrt{\dfrac{LC}{C^{2}}}=\sqrt{\dfrac{L}{C}}$），相位是 $-90^{\circ}$。
- 拿相位和两头比：$-90^{\circ}$ 正好在低频的 $0^{\circ}$ 和高频的 $-180^{\circ}$ 中间。
- 拿幅值和电路比：$R$ 越小，这里的幅值越大；电阻小、耗掉的能量少，电感和电容来回交换能量（叫谐振，resonance），输出电压就被放大，对得上。

低频通过、高频通不过，叫**低通**（low-pass）系统：
![[A-II RLC 电路的频率响应.png|540]]
图里 $\omega_n=\dfrac{1}{\sqrt{LC}}$：传递函数的分母 $LCs^{2}+RCs+1$ 除以 $LC$ 是 $s^{2}+\dfrac{R}{L}s+\dfrac{1}{LC}$，和 A4 的二阶统一式 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$ 对照，$\omega_n^{2}=\dfrac{1}{LC}$，开方得 $\omega_n=\dfrac{1}{\sqrt{LC}}$。
图里取 $L=2$ mH、$C=5$ μF、$R=10$ Ω：$\omega_n=\dfrac{1}{\sqrt{2\times10^{-3}\times5\times10^{-6}}}=10^{4}$ rad/s，$\dfrac{1}{R}\sqrt{\dfrac{L}{C}}=\dfrac{1}{10}\sqrt{400}=2$。
所以 $\omega_n$ 处幅值是 2，中间鼓起来，比 1 还大；最高点 2.07 在 $\omega_n$ 稍左一点。
$R$ 越小，鼓得越高；两头不变，仍然是低通。

> [!success] 考场答案
> - From part ii, $H(s)=\dfrac{V_o(s)}{V_i(s)}=\dfrac{1}{LCs^{2}+RCs+1}$.
> 	**Frequency response**: put $s=j\omega$, so $H(j\omega)=\dfrac{1}{(1-LC\omega^{2})+jRC\omega}$.
> - **Magnitude**: $\lvert H(j\omega)\rvert=\dfrac{1}{\sqrt{(1-LC\omega^{2})^{2}+(RC\omega)^{2}}}$.
> - **Phase**: $\varphi(\omega)=-\tan^{-1}\dfrac{RC\omega}{1-LC\omega^{2}}$ for $\omega<\dfrac{1}{\sqrt{LC}}$, $\varphi=-90^{\circ}$ at $\omega=\dfrac{1}{\sqrt{LC}}$, and $\varphi(\omega)=-180^{\circ}+\tan^{-1}\dfrac{RC\omega}{LC\omega^{2}-1}$ for $\omega>\dfrac{1}{\sqrt{LC}}$.
> - **Limits**: $\lvert H\rvert\to1$ and $\varphi\to0^{\circ}$ as $\omega\to0$; $\lvert H\rvert=\dfrac{1}{R}\sqrt{\dfrac{L}{C}}$ and $\varphi=-90^{\circ}$ at $\omega=\dfrac{1}{\sqrt{LC}}$; $\lvert H\rvert\to0$ and $\varphi\to-180^{\circ}$ as $\omega\to\infty$.
> 	The circuit is a **low-pass** system.

> 讲义里的详细版：[[A-II 系统响应与稳定性#7.2 把 H(s) 里的 s 换成 jω，算出频率响应|把 H(s) 里的 s 换成 jω，算出频率响应]]、[[A-II 系统响应与稳定性#7.3 例：RLC 电路|例：RLC 电路]]。

## A7 方框图化简：开环与闭环传递函数

2024 卷考过 1 问，4 分。
Tutorial A 用和 2024 卷同一张图又问了一遍，另外还有一道比例控制（控制器只乘一个增益）加单位负反馈（输出直接送回来和设定值相减）的题。

### 三条化简规则

方框里写的是传递函数；输出的变换等于传递函数乘输入的变换（A4 的定义倒过来），所以变换以后的信号经过方框就乘上它。
几个方框可以合成一个：
![[A-II 方框图三条规则.png|640]]
- **串联**（series）：一个接一个经过。信号 $X$ 先乘 $G_1$ 再乘 $G_2$，得 $G_1G_2X$，相乘。
- **并联**（parallel）：同一个信号 $X$ 分头经过 $G_1$、$G_2$，再加起来：$G_1X+G_2X=(G_1+G_2)X$，相加。
- **负反馈**（negative feedback）：去的路上有方框 $G$，回来的路上有方框 $H$，合成 $\dfrac{G}{1+GH}$。
	分子是走到输出经过的方框，分母是 1 加上"绕一圈经过的方框的乘积"。
	这里的 $H$ 是回来路上的方框，和 A4、A6 里的 $H(s)$（整个系统的传递函数）不是一回事。

第三条是这样来的。
设这个回路输入的变换是 $R$，输出的变换是 $Y$（这里的 $R$ 不是 A6 的电阻）。
$Y$ 经过回来路上的 $H$，在圆圈处被减掉，圆圈出来的是 $R-HY$，乘上 $G$ 就是输出：
$$
Y=G\,(R-HY)=GR-GHY
$$
把 $GHY$ 移到左边，$Y+GHY=GR$；提出 $Y$，$(1+GH)\,Y=GR$；两边除以 $(1+GH)\,R$，就得到 $\dfrac{Y}{R}=\dfrac{G}{1+GH}$。

题目问开环传递函数、闭环传递函数，要先分清各走哪一段：
![[A-II 剪断回路.png]]
- **前向传递函数**（forward transfer function，左图）：从圆圈走到输出，经过的方框相乘，是 $G$。
- **开环传递函数**（open-loop transfer function，中图）：在反馈线回到圆圈以前剪断，从圆圈走到剪断的地方，经过的方框全部相乘，是 $GH$。
	开环说的是回路没有接上，$H$ 那段路照样要走，所以 $H$ 也要乘进去。
- **闭环传递函数**（closed-loop transfer function，右图）：回路接上以后，从 $R$ 到 $Y$，是 $\dfrac{G}{1+GH}$。

下面 2024 卷 Q1(c)、Tutorial A 的两道题让你写开环传递函数。
这几道题回来的路上都没有方框，输出直接送回来减掉，相当于 $H=1$，叫**单位负反馈**（unity negative feedback）：
![[A-II 单位负反馈.png|640]]
这时 $GH$ 就等于 $G$，开环传递函数就是去的路上的方框，几个方框时相乘。
它记作 $L(s)$，这里的 $L$ 不是 A6 的电感。
	$L$ 和 A3 的回路增益是同一个意思：绕回路一圈，经过的方框乘起来。
把 $G$ 换成 $L$、$H=1$ 代进 $\dfrac{G}{1+GH}$，闭环传递函数就是 $T(s)=\dfrac{L(s)}{1+L(s)}$。
	这里的 $T$ 是闭环传递函数，和 A2 的 $T[x]$ 不是一回事。

### 2024 卷 Q1(c)：PD 控制回路的开环与闭环传递函数（4 分）

> Determine the open-loop transfer function (i.e. transfer function excluding the unity feedback) for the system shown in Figure 1 and hence obtain an expression for the closed-loop transfer function (i.e. including the unity feedback). [4]

卷面上的 Figure 1：
![[真题 2024 卷 Figure 1.png]]

按原卷重画的图，上半张是原样，下半张是把两个控制器方框并起来以后的样子：
![[A-II 2024 卷 Q1c 方框图.png]]
- $r$ 是设定值，$e$ 是误差，$y$ 是输出，下半张的 $u$ 是控制信号。
- $k_ds$ 是微分作用（D）：乘 $s$ 就是求导，按误差变化的快慢决定控制信号。
- $k_p$ 是比例作用（P）：按误差的大小决定控制信号。
- 两样加起来，$k_ds+k_p$ 叫 PD 控制器；A3 讲过这两种作用。

分三步化简。

**第 1 步，开环。** 误差分两路，一路经过 $k_ds$，一路经过 $k_p$，再加起来，是并联，合成 $k_ds+k_p$。
后面接着被控对象（plant，就是 A1 里的过程），是串联，相乘：
$$
L(s)=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}
$$

**第 2 步，闭环。** 代入 $T=\dfrac{L}{1+L}$，得 $T=\dfrac{\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}}{1+\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}}$；分子、分母同乘 $s^{3}+s^{2}+1$，分子、分母里的分式就没有了：
$$
T(s)=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1+(k_ds+k_p)(s+1)}
$$

**第 3 步，展开合并。** $(k_ds+k_p)(s+1)=k_ds^{2}+k_ds+k_ps+k_p=k_ds^{2}+(k_d+k_p)s+k_p$。
加到分母上是 $s^{3}+s^{2}+1+k_ds^{2}+(k_d+k_p)s+k_p$，同次幂合在一起：
$$
T(s)=\frac{k_ds^{2}+(k_d+k_p)\,s+k_p}{s^{3}+(1+k_d)\,s^{2}+(k_d+k_p)\,s+(1+k_p)}
$$

怕展开错，就代一组数核对：拿"先算 $L$、再算 $\dfrac{L}{1+L}$"和"直接代进展开式"比。
取 $k_d=3$，$k_p=5$，$s=0.5$：
- $k_ds+k_p=3\times0.5+5=6.5$，$s+1=1.5$，$s^{3}+s^{2}+1=0.125+0.25+1=1.375$。
	$L=\dfrac{6.5\times1.5}{1.375}=7.091$，$\dfrac{L}{1+L}=\dfrac{7.091}{8.091}=0.8764$。
- 展开式的分子 $3\times0.25+8\times0.5+5=9.75$，分母 $0.125+4\times0.25+8\times0.5+6=11.125$，相除也是 0.8764。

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
- **标注**：从左边进第一个圆圈、标 + 的是设定值（desired output，记作 $r$）；被控对象的输出是实际输出（actual output，记作 $y$），它被送回第一个圆圈。
	第一个圆圈出来的是误差 $e=r-y$。
	$k_ds$ 是微分作用：乘 $s$ 就是求导，它按误差变化的快慢决定控制信号；$k_p$ 是比例作用：按误差的大小决定控制信号。
	第二个圆圈把两路加起来，出来的是控制信号 $u$，送给被控对象（plant）。
- **控制算法**（control algorithm）：控制器怎样由误差算出控制信号。
	这里是误差乘 $k_p$，加上误差的导数乘 $k_d$，写成 $u=k_pe+k_d\dfrac{\mathrm{d}e}{\mathrm{d}t}$，叫 PD 控制。

核对：题目要的六个名字，逐个对上面的标注：desired output 是进第一个圆圈、标 + 的 $r$；actual output 是被控对象出来的 $y$；control signal 是第二个圆圈出来的 $u$；plant 是被控对象；proportional action、derivative action 是 $k_p$、$k_ds$ 两个方框。
控制算法里 $e$ 的系数是 $k_p$、$\dfrac{\mathrm{d}e}{\mathrm{d}t}$ 的系数是 $k_d$，和图上两个方框对得上。

(b) 和 2024 卷 Q1(c) 一模一样：两路并联合成 $k_ds+k_p$，和被控对象串联，得开环 $L(s)=\dfrac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}$。
再代入 $\dfrac{L}{1+L}$，分子、分母同乘 $s^{3}+s^{2}+1$，得 $T=\dfrac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1+(k_ds+k_p)(s+1)}$。
展开 $(k_ds+k_p)(s+1)=k_ds^{2}+(k_d+k_p)s+k_p$，加到分母上、同次幂合并，得闭环：
$$
T(s)=\frac{k_ds^{2}+(k_d+k_p)\,s+k_p}{s^{3}+(1+k_d)\,s^{2}+(k_d+k_p)\,s+(1+k_p)}
$$

> [!success] 考场答案
> (a) 先把 Figure Q2a 抄进答题本，按下图标出六个名字，再写控制算法：
> ![[Tutorial A Q2a 标注答案.png]]
> 六个名字各标在哪里（标注题只要在图上标，这几行不用写在卷上）：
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
题干只说 unity feedback，按负反馈理解（控制系统里的反馈默认是负反馈）。

控制器只有一个增益 $K$，和被控对象串联，相乘就是开环传递函数：$L(s)=K\,G_P(s)=\dfrac{K(s+1)}{s(s^{2}+5s-6)}$。
闭环还是代入 $\dfrac{L}{1+L}$（单位负反馈），分子、分母同乘 $s(s^{2}+5s-6)$：$T=\dfrac{K(s+1)}{s(s^{2}+5s-6)+K(s+1)}$。

分母展开时看清 $s$ 的系数：$s(s^{2}+5s-6)=s^{3}+5s^{2}-6s$，$K(s+1)=Ks+K$，合起来是 $s^{3}+5s^{2}+(K-6)s+K$。
这个分母 A8 判稳还要用，$s$ 的系数抄错，判稳就跟着错。

核对：
- 令 $K=0$，相当于没有控制器、回路断开，闭环的分母应该变回开环的分母 $s(s^{2}+5s-6)=s^{3}+5s^{2}-6s$，对得上。
- 整条分母代一组数验：$K=1$、$s=1$ 时，$s(s^{2}+5s-6)+K(s+1)=1\times0+2=2$，展开式 $1+5+(1-6)+1=2$，一样。

> [!success] 考场答案
> - (i) $L(s)=K\,G_P(s)=\dfrac{K(s+1)}{s\,(s^{2}+5s-6)}=\dfrac{K(s+1)}{s\,(s+6)(s-1)}$.
> - (ii) For **unity negative feedback**, $T(s)=\dfrac{L(s)}{1+L(s)}=\dfrac{K(s+1)}{s\,(s^{2}+5s-6)+K(s+1)}=\dfrac{K(s+1)}{s^{3}+5s^{2}+(K-6)\,s+K}$.

> 讲义里的详细版：[[A-II 系统响应与稳定性#5.1 三条化简规则|三条化简规则]]、[[A-II 系统响应与稳定性#5.2 例：带 PD 控制器的回路|例：带 PD 控制器的回路]]。

## A8 Routh 阵列与稳定范围

四份卷没有考过，Tutorial A 考过。

### 不求根，也能判稳

闭环稳不稳，看闭环极点（A4：系统里每个信号共同的分母的根；闭环传递函数的分子、分母没有约掉公因子时，就是它的分母的根）：全部在左半平面才稳定；有根在右半平面就不稳定；有根在虚轴上是临界稳定，也不算稳定。
三次、四次的式子手算求根很麻烦，**Routh 判据**（Routh stability criterion）只用加减乘除就能判断。

先认两个名字。A4 说过，系统里每个信号共同的分母叫**特征多项式**（characteristic polynomial）；闭环传递函数的分子、分母没有公因子可约时，它就是闭环传递函数的分母。
令特征多项式等于零，就是**特征方程**（characteristic equation）。

以某个闭环的分母 $s^{4}+2s^{3}+3s^{2}+4s+5$ 为例，列一张表，叫 **Routh 阵列**（Routh array）。
每一行的行名按 $s$ 的次数从最高次往下标：$s^{4}$ 行、$s^{3}$ 行……$s^{0}$ 行：
![[A-II Routh 阵列的填法.png]]
- ① 前两行抄系数，隔一个抄一个：$s^{4}$ 行是 $1,3,5$（从最高次起第 1、3、5 个系数），$s^{3}$ 行是 $2,4$。
- ② 往下每个数用它上面两行来算。
	取上面两行的第 1 列（上一行的叫左上，下一行的叫左下），和要填位置右边那一列（右上、右下）。
	算"左下乘右上，减去左上乘右下，再除以左下"：$s^{2}$ 行第一个数，左上 1、左下 2、右上 3、右下 4，得 $\dfrac{2\times3-1\times4}{2}=1$。
- ③ 同一行往右，右边那一列换成第 3 列，没有数的地方当作 0：$\dfrac{2\times5-1\times0}{2}=5$。
- ④ 照样填到 $s^{0}$ 行。
	$s^{1}$ 行用 $s^{3}$、$s^{2}$ 两行：$\dfrac{1\times4-2\times5}{1}=-6$；它右边那个数，上面两行右边都没有数，是 0。
	$s^{0}$ 行用 $s^{2}$、$s^{1}$ 两行：$\dfrac{(-6)\times5-1\times0}{-6}=5$。

填完只看第一列：**全部大于零，系统就稳定；第一列从上往下，相邻两个数符号相反算变号一次，变几次号，右半平面就有几个根**。
这个例子的第一列是 $1,2,1,-6,5$，变号两次，有两个根在右半平面，不稳定。
图右边的 sign change 是变号，2 roots in RHP 是右半平面有两个根。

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

A7 最后一题（Tutorial A Q1(b)(ii)）求出的闭环分母是 $s^{3}+5s^{2}+(K-6)s+K$。

**(iii)** 令分母等于零，就是特征方程。
特征方程也可以写成 $1+L(s)=0$：开环 $L(s)=\dfrac{K(s+1)}{s(s^{2}+5s-6)}$（A7），$1+L=0$ 两边乘 $s(s^{2}+5s-6)$，得 $s(s^{2}+5s-6)+K(s+1)=0$；展开是 $s^{3}+5s^{2}-6s+Ks+K=s^{3}+5s^{2}+(K-6)s+K=0$，就是同一个式子。

**(iv)** 列阵列，$K$ 当成普通的数往下算。
前两行抄系数，隔一个抄一个：系数从最高次起是 $1,\ 5,\ K-6,\ K$，第 1、3 个放 $s^{3}$ 行，第 2、4 个放 $s^{2}$ 行。
所以 $s^{3}$ 行是 $1,\ K-6$，$s^{2}$ 行是 $5,\ K$。
往下每个数按"左下乘右上，减去左上乘右下，再除以左下"算。
左上、左下是上面两行的第 1 列，右上、右下是要填位置右边那一列：
- $s^{1}$ 行第一个数：$\dfrac{5(K-6)-1\times K}{5}=\dfrac{5K-30-K}{5}=\dfrac{4K-30}{5}$；第二个数是 0（右边没有数）。
- $s^{0}$ 行用 $s^{2}$、$s^{1}$ 两行：$\dfrac{\frac{4K-30}{5}\times K-5\times0}{\frac{4K-30}{5}}$，$K\neq7.5$ 时约掉 $\dfrac{4K-30}{5}$，得 $K$。

**(v)** 让第一列全部大于零：$1$ 和 $5$ 本来是正的；$\dfrac{4K-30}{5}>0$，即 $4K>30$，$K>7.5$；$s^{0}$ 行要求 $K>0$，已经包含在 $K>7.5$ 里。
所以 $K>7.5$ 时稳定。

核对：代两个 $K$，用计算器解出三个闭环极点，看实部。
- $K=8$：$-4.92$、$-0.038\pm j1.274$，实部都小于零，稳定。
- $K=7$：$-5.07$、$0.037\pm j1.174$，有一对实部大于零，不稳定。

和 $K>7.5$ 对得上。

增益太小反而不稳定：被控对象的分母 $s(s^{2}+5s-6)=s(s+6)(s-1)$ 有一个根在 $s=1$，在右半平面，被控对象自己就不稳定。
	开环 $L=KG_P$ 只多乘一个常数 $K$，分母不变，所以这几个根也是开环的极点，叫开环极点。
闭环极点随 $K$ 移动（下面的极点都是把 $K$ 代进 $s^{3}+5s^{2}+(K-6)s+K=0$，用计算器解出来的）。
$K=0$ 时，闭环的分母 $s^{3}+5s^{2}+(K-6)s+K$ 变成 $s^{3}+5s^{2}-6s=s(s^{2}+5s-6)$，就是开环的分母，闭环极点就是开环极点 0、$-6$、1。
$K$ 增大，从 0 和 1 出发的两个极点在右半平面里相向走、碰头，再分成一对复数。
	例如 $K=0.5$ 时是 0.10 和 0.84，$K=5$ 时是 $0.18\pm j0.95$。
$K$ 超过 7.5，这一对才越过虚轴，进入左半平面。

**(vi)** 先看稳定的边界 $K=7.5$。
$K=7.5$ 代进 $\dfrac{4K-30}{5}$ 得 0，$s^{1}$ 行全是零。
这时取它上面的 $s^{2}$ 行（5 和 7.5），写回多项式。
行名是 $s^{2}$，第一个数就是 $s^{2}$ 的系数；往右每一个数降两次方，第二个数是 $s^{0}$ 的系数。
得 $5s^{2}+7.5$，叫**辅助多项式**（auxiliary polynomial）。
$5s^{2}+7.5=5(s^{2}+1.5)$。
$K=7.5$ 时特征多项式是 $s^{3}+5s^{2}+1.5s+7.5$，两项两项分组提公因式：$s^{3}+1.5s=s(s^{2}+1.5)$，$5s^{2}+7.5=5(s^{2}+1.5)$，所以它等于 $(s+5)(s^{2}+1.5)$。
所以特征多项式含有 $s^{2}+1.5$ 这个因式，辅助多项式的两个根也是闭环极点。
令 $5s^{2}+7.5=0$：$s^{2}=-1.5$，$s=\pm j\sqrt{1.5}=\pm j1.225$。
这对极点正好在虚轴上（实部为零），输出等幅振荡（A4：极点在虚轴上，振荡的幅度不增也不减），角频率是虚部 1.225 rad/s（A4）。
第三个极点来自另一个因式 $s+5$，是 $-5$，在左半平面，很快衰减，不影响等幅振荡的结论。

再看闭环极点（闭环分母的根）怎样随 $K$ 移动：
![[答案 A 极点位置与阶跃响应.png]]
左图：× 是 $K=0$ 时的闭环极点，也就是开环极点 0、$-6$、1；○ 是零点 $-1$（开环 $L$ 和闭环 $T$ 的分子都是 $K(s+1)$，零点相同）；蓝线是 $K$ 从 0 增大时闭环极点走的路线；绿底是左半平面，红底是右半平面。
右图是阶跃响应，这里先只看左图。
从 0 和 1 出发的两个极点先沿实轴相向走，在 0 和 1 之间碰头，再分成上下一对，往左上、左下弯过去；橙色的两个点是 $K=7.5$，就是上面求出的 $\pm j1.225$。

再看 $K$ 离开 7.5 以后：
- $K$ 比 7.5 小一点（例如 $K=7$，这对极点是 $0.037\pm j1.174$），这对极点沿蓝线进入右半平面，越摆越大。
- $K$ 比 7.5 大（$K=8$ 时是 $-0.038\pm j1.274$，$K=20$ 时是 $-1.21\pm j2.51$），极点在左半平面，离虚轴越远，振荡衰减得越快。
- $K$ 非常大（$K=750$ 时是 $-1.99\pm j27.1$），左图的两条蓝线几乎竖直往上下走，实部停在 $-2$ 附近，虚部却一直变大。
	为什么停在 $-2$：特征方程写成 $s^{3}+5s^{2}-6s+K(s+1)=0$，两边除以 $K$，得 $\dfrac{s^{3}+5s^{2}-6s}{K}+(s+1)=0$；$K$ 很大时第一项很小（$s$ 不大时），所以有一个根靠近 $-1$。
	三个根记作 $q_1$、$q_2$、$q_3$，展开 $(s-q_1)(s-q_2)(s-q_3)=s^{3}-(q_1+q_2+q_3)s^{2}+\cdots$；和特征多项式 $s^{3}+5s^{2}+\cdots$ 比，$-(q_1+q_2+q_3)=5$，三个根之和是 $-5$。
	剩下那一对的实部之和约 $-5-(-1)=-4$，各约 $-2$。
	实部停住、虚部变大，阻尼比跟着怎样变？A4 里二阶系统的极点是 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$：实部的绝对值 $\zeta\omega_n$ 是离虚轴的距离，模 $\omega_n$ 是离原点的距离，相除就是阻尼比 $\zeta$。
	这个三阶系统多出来的那个根靠近零点 $-1$，分子里的 $s+1$ 和分母里的这个因子几乎约掉。
	A4 说过，零点和极点重合时，那一项从输出里消失；所以输出主要由那一对复数极点决定，照二阶的办法读它的阻尼比。
	实部不动、虚部变大，离虚轴不变、离原点越来越远，阻尼比越来越小。
	衰减快慢由实部决定（A4），实部不动，停稳的时间就短不下去；虚部是振荡的角频率，越来越大，同样的时间里摆的次数越来越多。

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
> 	The **lower bound** exists because the plant is open-loop unstable (pole at $s=+1$): the two closed-loop poles that start from the open-loop poles at $s=0$ and $s=+1$ must be pulled into the left half-plane by enough gain; there is **no upper limit**, because both conditions hold for every $K>7.5$.
> - (vi) The stability limit here is a **lower** bound, $K=7.5$.
> 	At this value the $s^{1}$ row is zero, and the auxiliary polynomial $5s^{2}+7.5=0$ gives a **pair of poles on the imaginary axis** at $\pm j1.225$: a **sustained oscillation** at 1.225 rad/s.
> 	For $K$ just below 7.5 this pair moves into the **right half-plane** (e.g. $0.037\pm j1.174$ at $K=7$), so the transient becomes an **oscillation with growing amplitude**.
> 	For $K>7.5$ the system stays stable and the pair moves away from the imaginary axis (from $-0.04\pm j1.27$ at $K=8$ to $-1.21\pm j2.51$ at $K=20$), so the oscillation **decays faster**.
> 	For very large $K$ (e.g. $-1.99\pm j27.1$ at $K=750$) the **real part levels off near $-2$** while the **imaginary part keeps growing**, so the damping falls and the response **rings more without settling much faster**.

### Tutorial A Q1(d)(i)：把 K 取成 100 倍是否明智

> (d) The system is required to operate safely in an industrial process where sustained oscillations are unacceptable.
> (i) A design engineer proposes selecting K as minimum 100 times the value obtained in part (b).
> Critically evaluate whether this is a sensible design choice. [2]

(b) 问的回路，闭环分母是 $s^{3}+5s^{2}+(K-6)s+K$，由 Routh 阵列求出 $K>7.5$ 才稳定。
100 倍就是 $K=750$，比 7.5 大，所以稳定（按模型算是稳定的，叫名义上稳定，nominally stable）。
但稳定不等于好用，看右图的红线（图例里的蓝线 PD 是 (d)(ii) 要用的，先不看）：
![[答案 A 极点位置与阶跃响应.png]]
- 最高冲到约 1.82（终值是 1），也就是冲过头约 82 %；之后来回摆，冲出终值 2 % 以上的峰有九个左右。
- 计算机算出的停稳时间（进到终值的 ±2 % 以内、不再出来）是 2.0 s。
	绿线 $K=20$ 同样算出是 3.9 s：$K$ 加到 $750\div20=37.5$ 倍，停稳的时间只短了一半。
	绿线也冲到约 1.78，可冲出 2 % 以上的峰只有两个；红线有九个左右。
	题目说持续不衰减的振荡（sustained oscillations）不能接受。
	红线的振荡虽然在衰减，但阻尼很小，摆九次左右才停，已经很接近持续振荡。

从极点也看得出来。
把 $K=750$ 代进闭环分母 $s^{3}+5s^{2}+744s+750$，用计算器解出三个极点：$-1.99\pm j27.1$ 和 $-1.01$。
	实数极点 $-1.01$ 紧挨着零点 $-1$。
	闭环 $T=\dfrac{750(s+1)}{s^{3}+5s^{2}+744s+750}$ 的分子里有 $s+1$。
	部分分式里 $\dfrac{A}{s-p}$ 的系数这样求：两边乘 $s-p$，再令 $s=p$，右边只剩 $A$。
	左边剩下分子除以其余因子，在 $s=p$ 取值；所以 $A$ 正比于分子在 $s=p$ 的值。
	这个实数极点更准是 $-1.0136$，分子的 $s+1$ 在这里只有 $-0.0136$。
	所以阶跃响应里 $e^{-1.01t}$ 这一项的系数只有约 0.014（计算机算的）；那对复数极点两项合起来的振幅约 1。
	所以输出主要由那对复数极点决定，叫主导极点（dominant poles）。
- 虚部就是振荡的角频率，27 rad/s，很快。
- 阻尼比用上一题 (vi) 的算法，离虚轴的距离除以离原点的距离：$\zeta=\dfrac{1.99}{\sqrt{1.99^{2}+27.1^{2}}}=\dfrac{1.99}{27.17}\approx0.073$，很小。
	A4 的超调公式是对没有零点的二阶系统推的；这里输出主要由主导极点决定，可以近似地套用。
	代进 $M_p=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}$：$e^{-\pi\times0.073/0.997}=e^{-0.23}=0.79$，约 79 %，和红线冲过头的约 82 % 接近；差的一点是因为这不是纯粹的二阶系统，还有零点 $-1$ 和实数极点 $-1.01$。

增益太大还有三个坏处：
- 传感器量到的值里夹杂着随机的小抖动，叫**噪声**（noise）。噪声和输出一起在圆圈处被减，误差里就带着噪声，再乘上 $K$，被放大。
- 同样的误差，控制器要的出力是 $K$ 倍，执行器的出力很快到了上限，叫**饱和**（saturation）。
	饱和以后，执行器的输入再大，它的输出也不再涨，相当于执行器的增益（它的输出除以输入）变小。
	相当于回路里多乘了一个小于 1 的倍数，等效的 $K$ 变小，往不稳定的 $K<7.5$ 那边靠。这是近似的说法，饱和本身不是线性的。
- 真实装置里有模型没写进去的快速振动（例如机械结构的共振）。增益大，闭环本身就振得快（$K=750$ 时 27 rad/s），对快速的变化反应很猛；共振的频率在附近时，就会被激起来，甚至让系统不稳定。

结论是不明智。
想压住振荡，要改控制器的结构（补偿，compensation），例如加微分作用（A3、A7 讲过：按误差变化的快慢出力）。

> [!success] 考场答案
> - The proposal gives $K\ge100\times7.5=750$.
> 	Routh gives stability for every $K>7.5$ with **no upper limit**, so the design is **nominally stable**.
> - But at $K=750$ the dominant closed-loop poles are $-1.99\pm j27.1$, so $\zeta=\dfrac{1.99}{\sqrt{1.99^{2}+27.1^{2}}}\approx0.07$.
> 	The step response **rings at about 27 rad/s** with an **overshoot of about 80 %**; the oscillation decays, but it is **far too lightly damped** for a process where sustained oscillations are unacceptable.
> - The improvement in speed is small: the real part of the poles has **levelled off near $-2$**, so the 2 % settling time only falls from about 3.9 s at $K=20$ to about 2.0 s.
> - High gain also **amplifies sensor noise**, which enters through the feedback and is multiplied by $K$.
> - It drives the actuator into **saturation**; with this open-loop-unstable plant, saturation lowers the effective gain towards the unstable region $K<7.5$.
> - It also excites **unmodelled high-frequency dynamics**, such as structural resonances.
> - **Conclusion**: **not sensible**; the oscillation should be removed by **compensation** (part (ii)), not by brute-force gain.

> 讲义里的详细版：[[A-II 系统响应与稳定性#6.2 列阵列|列阵列]]、[[A-II 系统响应与稳定性#6.3 增益取多大才稳定|增益取多大才稳定]]。

## A9 微分控制

四份卷没有考过，Tutorial A 考过。

### 微分作用好在哪里，坏在哪里

**微分作用**（derivative action）按误差变化的快慢决定控制信号：控制信号 $u$ 里加上一项 $k_d\,\dfrac{\mathrm{d}e}{\mathrm{d}t}$（$e$ 是误差，$k_d$ 是微分作用的增益）。
误差 $e=r-y$（$y$ 是输出）；设定值 $r$ 不变时，$\dfrac{\mathrm{d}e}{\mathrm{d}t}=-\dfrac{\mathrm{d}y}{\mathrm{d}t}$。
输出快速升向设定值，误差就快速变小，$\dfrac{\mathrm{d}e}{\mathrm{d}t}<0$，微分这一项是负的，控制信号比只用比例作用时小。
所以输出冲得越快，微分作用越早收力，像开车快到停止线时先踩刹车，能压住振荡，减小超调。

坏处也来自求导：
- **放大噪声。** 传感器的读数带着很快的小抖动，叫噪声；误差等于 $r$ 减去量到的值，噪声就进了误差。
	抖得越快，求导以后越大：角频率为 $\omega$ 的抖动 $\sin\omega t$，求导是 $\omega\cos\omega t$，振幅乘了 $\omega$。执行器就跟着乱动，磨损加快，甚至打到出力的上限（饱和）。
- **做不出来。** 纯微分的传递函数是 $k_ds$；按 A6 的求法把 $s$ 换成 $j\omega$，得 $k_dj\omega$，幅值是 $k_d\omega$：频率越高，放大得越多，没有上限。
	分子的次数是 1，分母是常数 1、次数是 0，分子的次数比分母高，这样的传递函数叫 improper（非正则）。
	真实的电路、执行器都只能放大到有限的倍数。纯微分要"频率越高放大越多、没有上限"，所以造不出来。
	只能再乘一个**滤波**（filter）$\dfrac{1}{1+\tau s}$，把很快的变化滤掉，变成 $\dfrac{k_ds}{1+\tau s}$，$\tau$ 是一段很短的时间，叫时间常数（time constant）。
	频率很高时 $\lvert j\omega\tau\rvert=\omega\tau$ 远大于 1，分母 $1+j\omega\tau\approx j\omega\tau$，$\dfrac{k_dj\omega}{j\omega\tau}=\dfrac{k_d}{\tau}$，放大有了上限。
	分母的根 $s=-\dfrac{1}{\tau}$ 是加上去的一个极点，叫滤波极点（filter pole）。
	它带来相位落后：按 A6 分式的角的算法，$\dfrac{1}{1+j\omega\tau}$ 的角是 $0^{\circ}-\arctan(\omega\tau)$，是负的。微分作用的好处正是让控制信号提前：$k_dj\omega$ 的角是 $90^{\circ}$，控制信号比误差超前，叫相位超前（phase lead）。滤波的这点落后抵掉一部分超前，好处打了折扣。
- **微分冲击**（derivative kick）。
	设定值突然一跳，误差也一跳。
	阶跃求导，在跳的那一瞬间是一个冲激（极窄极高、总量等于跳的高度）。所以控制信号里出现一个很大的尖峰，全部送给了执行器。

消除微分冲击有一个简单的办法：不对误差求导，只对输出求导。
$e=r-y$，所以 $\dfrac{\mathrm{d}e}{\mathrm{d}t}=\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}$。
尖峰来自 $\dfrac{\mathrm{d}r}{\mathrm{d}t}$。
输出 $y$ 不会跳：被控对象要一段时间才动起来，$y$ 是连续变化的，$\dfrac{\mathrm{d}y}{\mathrm{d}t}$ 没有尖峰。
所以去掉 $\dfrac{\mathrm{d}r}{\mathrm{d}t}$ 这一项，只留 $-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$，尖峰就没有了。

下图是一个例子：被控对象 $\dfrac{1}{s(s+1)}$，设定值在 0.5 s 从 0 跳到 1。
左图（derivative on error，对误差求导）的控制器是 $u=4e+2\dfrac{\mathrm{d}e}{\mathrm{d}t}$，比例加微分；微分那一项乘了滤波 $\dfrac{1}{1+0.02s}$（$\tau=0.02$ s）。
右图（derivative on output，只对输出求导）把微分那一项换成 $-2\dfrac{\mathrm{d}y}{\mathrm{d}t}$，其余不变：
![[答案 A 微分冲击.png]]
左图对误差求导，$u$ 冲出一个尖峰，高约 $4+\dfrac{k_d}{\tau}=4+\dfrac{2}{0.02}=104$，超出了图的上边。
	尖峰的高度这样来：误差跳 1，微分那一项的输出是 $\dfrac{k_ds}{1+\tau s}\cdot\dfrac{1}{s}=\dfrac{k_d}{1+\tau s}=\dfrac{k_d/\tau}{s+1/\tau}$，变回时间是 $\dfrac{k_d}{\tau}e^{-t/\tau}$：跳的那一刻是 $\dfrac{k_d}{\tau}=100$，再按 $e^{-t/0.02}$ 很快落下来；比例那一项是 $4\times1=4$。
右图只对输出求导，尖峰没有了。
	右图的 $u$ 在 0.5 s 仍然跳到 4：那是比例作用 $k_pe$，$k_p=4$，误差从 0 跳到 1，$4\times1=4$；跳的那一刻 $y$ 还没动，$-2\dfrac{\mathrm{d}y}{\mathrm{d}t}=0$。
两边的 $y$ 最后都升到设定值 1，但右边升得慢一些。
图上 $y$ 被纵轴压得很扁，看不清；按仿真的数据，$y$ 升到 0.9 的时刻（横轴读数），左边约 1.2 s，右边约 1.9 s。
去掉的那个尖峰本来会猛推一下，这是只对输出求导的代价。

### Tutorial A Q1(c)：微分控制的缺点与微分冲击

> (c) Derivative control is often introduced to improve transient performance.
> (i) Discuss two disadvantages of derivative control in practical systems. [2]
> (ii) Sudden changes in the reference input can produce large derivative spikes ("derivative kick").
> Explain how the controller structure can be modified to eliminate this effect. [2]
> (iii) Briefly explain the impact of this modification on disturbance rejection performance. [1]

(i) 两个缺点写放大噪声（求导把很快的抖动放大）和做不出纯微分（要加滤波极点，带来相位落后）。

(ii) 先说明尖峰从哪里来：$u=k_pe+k_d\dfrac{\mathrm{d}e}{\mathrm{d}t}$，$\dfrac{\mathrm{d}e}{\mathrm{d}t}=\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}$，设定值一跳，$\dfrac{\mathrm{d}r}{\mathrm{d}t}$ 是一个冲激。
再写改法：只对输出求导，$u=k_pe-k_d\dfrac{\mathrm{d}y}{\mathrm{d}t}$。

(iii) 问只对输出求导以后，抗扰有没有变差。
扰动从被控对象那里进入回路，抗扰的时候设定值不变，$\dfrac{\mathrm{d}r}{\mathrm{d}t}=0$。
改之前和改之后的两个控制信号并排看：
- 改之前：$u=k_pe+k_d\dfrac{\mathrm{d}e}{\mathrm{d}t}=k_pe+k_d\Big(\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}\Big)=k_pe-k_d\dfrac{\mathrm{d}y}{\mathrm{d}t}$。
- 改之后：$u=k_pe-k_d\dfrac{\mathrm{d}y}{\mathrm{d}t}$。

比例那一项两边一样，微分那一项也一样，所以 $u$ 完全一样，抗扰没有变差。
从扰动到输出的传递函数（扰动单独作用时，输出的变换除以扰动的变换）也就没变；只有设定值变化时的响应变平顺了。

核对：题目三个要求逐个对答案：(i) discuss two disadvantages，答案两条各有原因和后果；(ii) explain how，答案先写尖峰的来历，再写改法；(iii) briefly explain the impact，答案写没有影响和理由。

> [!success] 考场答案
> (i) 两个缺点：
> - **It amplifies high-frequency noise.**
> 	The derivative term has frequency response $k_d\,j\omega$, whose **magnitude $k_d\omega$ grows in proportion to frequency**; measurement noise is mostly high-frequency, so it is **amplified and passed to the actuator**, causing erratic actuator motion (chattering), wear and possibly saturation.
> - **Pure derivative action cannot be built.**
> 	The derivative term $D(s)=k_d s$ has a numerator of higher order than its denominator (**improper**), so a practical controller adds a **filter pole**, $\dfrac{k_d s}{1+\tau s}$ with a small time constant $\tau$; the filter adds **phase lag**, which cancels part of the phase lead that the derivative action is meant to provide.
>
> (ii) 改法：
> - With $u=k_p e+k_d\,\dfrac{\mathrm{d}e}{\mathrm{d}t}$ and $e=r-y$, $\dfrac{\mathrm{d}e}{\mathrm{d}t}=\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}$; a **step in $r$** makes $\dfrac{\mathrm{d}r}{\mathrm{d}t}$ an **impulse**, so $u$ contains a **large spike** (derivative kick).
> - **Modification**: apply the derivative action to the **measured output only**, not to the error (**derivative on measurement**, i.e. derivative on output): $u=k_p e-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$.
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
加微分作用正好。
原来的控制器是比例增益 $K$（A8 的回路，被控对象 $G_P(s)=\dfrac{s+1}{s(s^{2}+5s-6)}$，单位负反馈），加上微分作用变成 $K(1+T_ds)=K+KT_d\,s$。
	也就是比例增益 $k_p=K$、微分增益 $k_d=KT_d$；$T_d$ 叫微分时间。
	控制器的分子 $1+T_ds$ 让开环多了一个零点 $s=-\dfrac{1}{T_d}$。

**稳定鲁棒性**（stability robustness）：模型有误差、回路里多了模型没写进去的东西，系统仍然稳定。
设定值不变时 $\dfrac{\mathrm{d}e}{\mathrm{d}t}=-\dfrac{\mathrm{d}y}{\mathrm{d}t}$，所以微分作用就是按输出变化的速度往回拉。
这和 A4 质量—弹簧—阻尼系统里阻尼器按速度往回拖一样，相当于给回路加了阻尼。
A4 里阻尼加大，阻尼比 $\zeta=\dfrac{b}{2\sqrt{mk}}$ 变大，振荡就少。
下面的数只是帮助理解，题目说不用另外计算，考场上不写：
- 以 $K=750$、$T_d=0.5$ 为例。单位负反馈 $T=\dfrac{L}{1+L}$，分子、分母同乘开环的分母，闭环的分母就是开环的分母加开环的分子：$s(s^{2}+5s-6)+750(1+0.5s)(s+1)$。
	$750(1+0.5s)(s+1)=750(0.5s^{2}+1.5s+1)=375s^{2}+1125s+750$，加上 $s^{3}+5s^{2}-6s$，得 $s^{3}+380s^{2}+1119s+750$。
- 用计算器解出三个极点：$-377$、$-1.93$、$-1.03$，全是实数，没有虚部，就不振荡（A4：实数极点带来的是 $e^{pt}$，没有正弦）。
- 开环零点是 $-2$（$1+0.5s=0$，控制器的）和 $-1$（被控对象的 $s+1$）。
	$K$ 很大时闭环极点靠近开环零点，道理和 A8 里"有一个根靠近 $-1$"一样：闭环的分母除以 $K$，剩下的主要是开环的分子。
	只用比例控制时，三个极点是 $-1.99\pm j27.1$ 和 $-1.01$；加了微分作用，变成 $-377$、$-1.93$、$-1.03$。
	那对振荡的复数极点没有了，换成两个实数极点：一个很远（$-377$，衰减极快），一个在新零点 $-2$ 旁边（$-1.93$）；实数极点 $-1.03$ 仍然紧挨着零点 $-1$。

只用比例控制时，那对复数极点的阻尼比只有 0.07，离不稳定很近。
回路里只要多一点模型没写进去的滞后（信号晚一点才起作用），就会把它推过虚轴。
例如传感器有 0.01 s 的反应时间：量到的值要约 0.01 s 才跟上真实值，像 A6 的 $\dfrac{1}{s+1}$ 那样让信号落后，回来的路上多乘一个 $\dfrac{1}{1+0.01s}$。
	比例控制 $K=750$ 时，闭环的分母变成 $(1+0.01s)\,s(s^{2}+5s-6)+750(s+1)=0.01s^{4}+1.05s^{3}+4.94s^{2}+744s+750$。
	计算机解出四个极点：$1.42\pm j26.3$、$-106.8$、$-1.01$；那对复数极点跑进了右半平面，不稳定。
加了微分作用以后，同样多乘 $\dfrac{1}{1+0.01s}$，分母是 $0.01s^{4}+1.05s^{3}+379.94s^{2}+1119s+750$，四个极点 $-51.0\pm j187.3$、$-1.94$、$-1.03$ 都在左半平面。
	滞后加到 0.05 s，四个极点是 $-11.0\pm j86.1$、$-1.94$、$-1.03$，也都在左半平面。
多了模型没写进去的滞后仍然稳定，稳定鲁棒性就好。

**抗扰。**
阻尼够了，同样不振荡的前提下，增益可以开得更大（受噪声和执行器饱和的限制，不能无限大）。
A3 的 $\dfrac{d}{1+L}$ 在这里套不上：那个式子要每个方框停稳后是固定的倍数、没有反馈时偏一个有限的 $d$；这个被控对象有极点 0 和 1，没有反馈时输出根本停不下来。
直接看一个例子（只帮助理解，不写进答案）：恒定的扰动 $w$ 加在被控对象的输入上，和控制信号相加。
	从 $w$ 到 $y$，去的路上是 $G_P$，绕回来的一圈是控制器 $C$ 乘 $G_P$，按 A7 的负反馈公式是 $\dfrac{G_P}{1+C\,G_P}$；分子、分母同乘 $s(s^{2}+5s-6)$，得 $\dfrac{s+1}{s(s^{2}+5s-6)+C(s)\,(s+1)}$。
	停稳以后各个导数都是零，每个 $s$ 对应一次求导，所以 $s$ 都取 0：得 $\dfrac{1}{0+C(0)\times1}=\dfrac{1}{K}$，比例控制和 PD 控制在 $s=0$ 时都是 $K$。
	所以输出停在偏了扰动的 $\dfrac{1}{K}$ 的地方：增益越大，偏得越少。
加了微分作用，扰动来了以后输出也不再来回摆，很快停下。

下图只看右边：红线是比例控制 $K=750$，蓝线是同样的增益加上微分作用（$T_d=0.5$）；左图是比例控制时闭环极点随 $K$ 走的路线（A8 看过），和这里无关：
![[答案 A 极点位置与阶跃响应.png]]
计算机算出，红线超调约 82 %，蓝线只有 0.56 %，几乎看不出冲过头。
	蓝线的极点全是实数，还冲过头 0.56 %，是因为零点 $-2$、$-1$ 和极点 $-1.93$、$-1.03$ 没有完全约掉，留下一点点影响。

答案里还用到 phase lead（相位超前），说的是同一个改动在正弦输入下的样子：
	PD 控制器 $K(1+T_ds)$ 代 $s=j\omega$，角是 $\arctan(\omega T_d)$，是正的：频率越高，超前越多，最多接近 $90^{\circ}$（纯求导让正弦提前 $90^{\circ}$，$\dfrac{\mathrm{d}}{\mathrm{d}t}\sin\omega t=\omega\sin(\omega t+90^{\circ})$）。
	这个被控对象让信号落后（A6：$\dfrac{1}{s+1}$ 这样的方框让输出落后；它的分母比分子高两次，频率高时落后接近 $180^{\circ}$），回来路上的传感器也让信号落后。
	绕回路一圈落后到 $180^{\circ}$ 时，送回来的信号正好反了号。
	这个频率上回路放大的倍数如果还不小于 1，送回来的信号就不再减小偏差，反而加大偏差（叫正反馈），越摆越大。
	超前抵消了一部分落后，离这个 $180^{\circ}$ 远一些，所以更稳。
lead compensator（超前补偿器）是加了滤波、造得出来的 PD 控制器。

核对：题目要 propose 和 justify 一项改动，而且要同时改善 stability robustness 和 disturbance rejection：答案第一条是改动，第二条管稳定鲁棒性，第三条管抗扰，没有写计算。

> [!success] 考场答案
> - **Modification**: add **derivative (phase-lead) action**, i.e. replace the P controller with a **PD controller** $K(1+T_d s)$ (derivative time $T_d$) or a **lead compensator**.
> - **Justification**: the derivative term acts like a **damper** on the output, and the extra **zero pulls the closed-loop poles to the left, towards the real axis**, so they get **more damping** and the oscillation is removed.
> 	The loop therefore tolerates **unmodelled lag and model errors** much better, which is **stability robustness**.
> - With the extra damping a **higher gain** can be used **without oscillation**; a higher gain makes the loop **correct a disturbance more strongly** (a smaller deviation), and the well-damped poles let the output **settle without ringing**, so **disturbance rejection also improves**.

> 讲义里的详细版：[[A-II 系统响应与稳定性#5.2 例：带 PD 控制器的回路|例：带 PD 控制器的回路]]、[[A-III 增益、根轨迹与系统特性#6 加一个零点，把根轨迹往左拉|加一个零点，把根轨迹往左拉]]。

## A10 根轨迹

四份卷没有考过，Tutorial A 考过两道：说出根轨迹的定义和性质；判断一个点在不在根轨迹上，再求根轨迹在实轴上的两个特殊点。

### 根轨迹是什么

控制器的增益 $K$ 从零增大到无穷，闭环极点（闭环传递函数分母的根）在 $s$ 平面上走出的路线，叫**根轨迹**（root locus）。
	$s$ 平面在 A4 画过：横轴是实部，竖轴是虚部。
画根轨迹是为了选 $K$：一眼就能看出 $K$ 调大以后，系统会变快、变得更振荡，还是失去稳定。
	依据是 A4 的结论：极点离虚轴越远，衰减越快；虚部越大，振荡越快；跑进右半平面，就不稳定。
	输出从开始变化到停稳之前的这一段叫**暂态响应**（transient response），快慢和振荡说的都是它。

以 A8 的回路为例：控制器是增益 $K$，被控对象 $G_P(s)=\dfrac{s+1}{s(s^{2}+5s-6)}$，单位负反馈。
A7 讲过，单位负反馈时开环传递函数就是控制器和被控对象两个方框相乘：$L(s)=KG_P(s)=\dfrac{K(s+1)}{s(s^{2}+5s-6)}$。
分母分解：$s^{2}+5s-6=(s-1)(s+6)$，所以分母是 $s(s-1)(s+6)$。
根轨迹用开环的零点和极点来画：
- **开环极点**：让开环的分母等于零的 $s$，图上画 ×，这里是 $0$、$1$、$-6$。
- **开环零点**：让开环的分子等于零的 $s$，图上画 ○，这里是 $-1$。

下图左边的蓝线就是这个回路的根轨迹：
![[答案 A 极点位置与阶跃响应.png]]
左图里，橙点和蓝点标出 $K=7.5$、20、50 时那一对复数闭环极点的位置；第三个闭环极点在实轴上，图里没标。
绿底是左半平面，红底是右半平面；右图是 A8 用过的阶跃响应，这里不用。

蓝线怎样从 × 走出来，看闭环的分母。
单位负反馈时闭环是 $T=\dfrac{L}{1+L}$（A7），分子分母同乘开环的分母 $s(s-1)(s+6)$：
$$
T(s)=\frac{K(s+1)}{s(s-1)(s+6)+K(s+1)}
$$
闭环的分母就是开环的分母加开环的分子（这里的分子含 $K$）：$s(s-1)(s+6)+K(s+1)$。
- $K=0$ 时只剩开环的分母，所以三个闭环极点从三个 × 出发。
- $K$ 很大时，把闭环的分母除以 $K$，得 $\dfrac{s(s-1)(s+6)}{K}+(s+1)$；$s$ 不大时第一项很小，所以有一个闭环极点靠近 $-1$，走到 ○。
	图上是从 $-6$ 出发的那一个，沿实轴往右走到 $-1$。
- 另外两个从 0、1 出发，在 0 和 1 之间碰头，再分成上下一对，走向无穷远。
	A8 算过，这一对的实部停在 $-2$ 附近。

### 哪些点在根轨迹上

任意指一个点 $s$，想知道它会不会是某个 $K$ 的闭环极点，不用求根，看两个条件就行。

一般的负反馈回路，去的路上是增益 $K$ 乘被控对象 $G(s)$，回来的路上是方框 $H(s)$，单位负反馈时 $H=1$。
	这里的 $H(s)$ 是回来路上的方框，和 A7 的 $H$ 一样，不是 A4、A6 里整个系统的传递函数。
	这里把 $K$ 单独提出来，$G$ 只算被控对象；A7 里的 $G$ 是去的路上全部方框，含控制器，两处不同。
开环传递函数是 $KGH$。
A7 的负反馈公式 $\dfrac{G}{1+GH}$ 里，去的路记作 $G$；这里去的路是 $KG$，代进去，闭环 $T=\dfrac{KG}{1+KGH}$，分母是 $1+KGH$。
闭环极点让分母等于零：$1+KGH=0$，就是特征方程（A8），也就是 $KGH=-1$。
	这和上一节"开环的分母加开环的分子"是同一件事：把 $GH$ 写成 $\dfrac{N}{D}$（$N$ 是开环的分子，$D$ 是开环的分母），$1+K\dfrac{N}{D}=0$ 两边乘 $D$，得 $D+KN=0$。

两个复数相等，模要相等，角也要相等；角相差 $360^{\circ}$ 的整数倍是同一个方向，也算相等。
$-1$ 的模是 1，角是 $180^{\circ}$。
给 $180^{\circ}$ 加减 $360^{\circ}$ 的整数倍，得 $\pm180^{\circ}$、$\pm540^{\circ}$……，都是 $180^{\circ}$ 的奇数倍。
于是 $KGH=-1$ 拆成两个条件（$\angle$ 表示角）：
- **相角条件**（angle condition）：$\angle GH=180^{\circ}(2k+1)$，$k$ 取整数 $0,\pm1,\pm2,\dots$（小写 $k$ 只是计数，和增益 $K$ 不同），这个点才在根轨迹上。
	$K$ 是正数，乘正数不改变角，所以只看 $GH$。
- **幅值条件**（magnitude condition）：$K\lvert GH\rvert=1$，所以在根轨迹上的点，对应的增益是 $K=\dfrac{1}{\lvert GH\rvert}$。

先用相角条件判断在不在，在了才用幅值条件算 $K$。

### Tutorial A Q2(c)：根轨迹的定义与关键性质

> (c) What is meant by a root locus?
> Briefly explain key characteristics of the root locus. [4]

4 分，写定义加几条性质。
下面前五条性质都从前面两节推得出来；最后的几个特殊点答题时点到即可。
记号沿用上一节：开环写成 $K\dfrac{N}{D}$，闭环的分母是 $D+KN$。
	开环极点有 $n$ 个（$D$ 的次数），开环零点有 $m$ 个（$N$ 的次数）。
	$m\le n$：能造出来的系统，分子的次数不高于分母（A9 讲过分子次数高的 improper 造不出来）。
- **起点和终点**：从开环极点出发（$K=0$），走到开环零点（$K\to\infty$）；零点比极点少时，多出来的 $n-m$ 条走向无穷远。
	$K=0$ 时 $D+KN$ 只剩 $D$，根就是开环极点。
	$K$ 很大时除以 $K$，$\dfrac{D}{K}+N$ 只剩 $N$，根趋向开环零点。
	零点只有 $m$ 个；另外 $n-m$ 个根，只有 $s$ 很大时 $\dfrac{D}{K}$ 才不能忽略，所以它们跑向无穷远。
- **分支数**：有几个开环极点，就有几条分支（branch，一个闭环极点走出的一条线）。
	$D+KN$ 的次数和 $D$ 一样，都是 $n$，所以闭环极点有 $n$ 个。
- **上下对称**：$D+KN$ 的系数都是实数，复数根总是成对出现（$a+jb$ 和 $a-jb$）。
- **实轴上的段**：实轴上的一段，如果这一段右边的实数开环零点和开环极点一共是奇数个，这一段就属于根轨迹。
	在这一段上取一点 $\sigma$，用相角条件看。
	$GH$ 可以写成一个正的常数乘 $\dfrac{(s-z_1)(s-z_2)\cdots}{(s-p_1)(s-p_2)\cdots}$（$z_i$ 是开环零点，$p_j$ 是开环极点），常数不改变角。
	因子 $\sigma-z$ 是从零点 $z$ 画到 $\sigma$ 的箭头：复数相减，就是从 $z$ 指向 $\sigma$。它的角是这个箭头和正实轴的夹角；极点同样。
	乘积的角是各因子的角相加，分式的角是分子的角减分母的角（A6）。所以 $\angle GH$ 是各零点箭头的角相加，减去各极点箭头的角。
	$\sigma$ 左边的零点、极点画到 $\sigma$ 的箭头指向右，角是 $0^{\circ}$；右边的指向左，角是 $180^{\circ}$；一对共轭复数的两个角一正一负，互相抵消。
	于是 $\angle GH$ 等于 $180^{\circ}$ 乘右边零点的个数、减 $180^{\circ}$ 乘右边极点的个数。
	$+180^{\circ}$ 和 $-180^{\circ}$ 是同一个方向，把每个 $-180^{\circ}$ 换成 $+180^{\circ}$，角就是 $180^{\circ}$ 乘右边的总数；总数是奇数时，$\angle GH$ 正好是 $180^{\circ}$ 的奇数倍。
	A8 的回路：$-6$ 到 $-1$ 之间，右边有 $-1$、0、1 三个，属于；0 到 1 之间，右边只有 1，属于；$-1$ 到 0 之间，右边有 0、1 两个，不属于。
- **渐近线**：走向无穷远的 $n-m$ 条分支，会越来越贴近 $n-m$ 条直线，叫**渐近线**（asymptote）。
	角：$s$ 走得很远时，从每个开环零点、极点画到 $s$ 的箭头几乎同一个方向，角都约是 $\theta$。
	$\angle GH$ 约是 $m\theta-n\theta=-(n-m)\theta$，相角条件要它是 $180^{\circ}$ 的奇数倍：$-(n-m)\theta=180^{\circ}(2k+1)$，所以 $\theta=-\dfrac{180^{\circ}(2k+1)}{n-m}$。
	$k$ 取遍所有整数时，前面的负号只是把角的次序倒过来，得到的一组方向一样，所以写成 $\theta=\dfrac{180^{\circ}(2k+1)}{n-m}$。
	出发点：渐近线都从实轴上同一点 $\sigma_a=\dfrac{\sum p_j-\sum z_i}{n-m}$ 出发，$p_j$ 是开环极点，$z_i$ 是开环零点。
	$\sigma_a$ 的来历和 A8 一样，看极点之和（A8：$s^{n-1}$ 项的系数取负号，就是所有根之和）。
	$n-m\ge2$ 时，$N$ 的次数比 $D$ 至少低 2，$D+KN$ 的 $s^{n-1}$ 项只来自 $D$。
	$D$ 的最高次系数取成 1（不是 1 时先除掉），所以闭环极点之和总等于开环极点之和 $\sum p_j$，不随 $K$ 变。
	$K$ 很大时，$m$ 个闭环极点靠近开环零点，和约是 $\sum z_i$；剩下 $n-m$ 个的和约是 $\sum p_j-\sum z_i$，平均位置就是 $\sigma_a$。
	这 $n-m$ 个沿渐近线往外走，渐近线的方向均匀地分布在一圈上，$n-m$ 个方向的单位箭头加起来是零。
	所以这 $n-m$ 个极点离渐近线公共起点的位移加起来也约是零，它们的平均位置就是这个公共起点，也就是 $\sigma_a$。
- **几个特殊点**，答题时点到即可。
	分支在实轴上碰头、离开实轴的点叫**分离点**（breakaway point），从实轴外回到实轴的点叫**会合点**（break-in point）；A8 回路里从 0、1 出发的两个极点在 0 和 1 之间碰头，那里就是分离点。
	根轨迹和虚轴的交点：闭环极点在虚轴上，输出等幅振荡，这时的 $K$ 是稳定与不稳定的分界，叫**临界增益**（critical gain）。
	A8 用 Routh 阵列求过：$K=7.5$，振荡的角频率 1.225 rad/s。
	从复数开环极点出发的分支，出发时的方向和正实轴的夹角叫**出射角**（angle of departure），也用相角条件求。

拿 A8 的回路算一遍渐近线：极点是 $-6$、$0$、$1$，零点是 $-1$，$n-m=3-1=2$，有两条渐近线。
角是 $\dfrac{180^{\circ}(2k+1)}{2}$：$k=0$ 得 $90^{\circ}$，$k=-1$ 得 $-90^{\circ}$。
出发点是 $\sigma_a=\dfrac{(-6+0+1)-(-1)}{3-1}=\dfrac{-5+1}{2}=\dfrac{-4}{2}=-2$。
两条渐近线合成过 $-2$ 的一条竖线。
所以 $K$ 很大时，走向无穷远的那两个闭环极点实部停在 $-2$ 附近，和 A8 用极点之和算出来的一样。

> [!success] 考场答案
> - **Definition**: the root locus is the **path traced in the $s$-plane by the closed-loop poles**, i.e. the roots of the characteristic equation $1+KG(s)H(s)=0$ ($G$ is the plant, $H$ the feedback path), as a parameter (usually the **gain $K$**) **varies from 0 to $\infty$**.
> 	It shows how stability and the transient response change with the gain.
> - **Branches**: the number of branches equals the number of **open-loop poles $n$**; each branch **starts at an open-loop pole** ($K=0$) and **ends at an open-loop zero or at infinity** ($K\to\infty$).
> - **Symmetry**: the locus is **symmetric about the real axis**, because complex roots occur in conjugate pairs.
> - **Real axis**: a point on the real axis lies on the locus if the **number of real poles and zeros to its right is odd**.
> - **Asymptotes**: with $m$ open-loop zeros, $n-m$ branches go to infinity along asymptotes at angles $\dfrac{180^{\circ}(2k+1)}{n-m}$ ($k=0,\pm1,\dots$), which start from $\sigma_a=\dfrac{\sum p_j-\sum z_i}{n-m}$ on the real axis ($p_j$ are the open-loop poles, $z_i$ the open-loop zeros).
> - **Angle and magnitude conditions**: a point $s$ is on the locus if $\angle G(s)H(s)=180^{\circ}(2k+1)$; the gain there is $K=\dfrac{1}{\lvert G(s)H(s)\rvert}$.
> - **Special points**: **breakaway and break-in points** on the real axis, **imaginary-axis crossings** (critical gain and oscillation frequency) and **angles of departure** from complex poles.

### Tutorial A Q2(d)：判点与分离点

> (d) Consider the below system shown in Figure Q2d.
> i.) Find whether the point, s = -1+j1 is on the root locus of the above system. [4]
> ii.) For the same system, find the break-in/breakaway point of the root locus without using differentiation. [4]

Tutorial A 的 Figure Q2d：
![[Tutorial A Figure Q2d.png]]
单位负反馈，$H=1$，开环传递函数就是方框里的式子（A7）：$\dfrac{K(s+1)(s+2)}{(s+3)(s+4)}$。
$K$ 提出来以后，$G=\dfrac{(s+1)(s+2)}{(s+3)(s+4)}$；开环零点是 $-1$、$-2$，开环极点是 $-3$、$-4$。

**(i) 判断 $s=-1+j1$ 在不在根轨迹上。**
用相角条件：$\angle GH$ 要是 $180^{\circ}$ 的奇数倍。
乘积的角是各因子的角相加，分式的角是分子的角减分母的角（A6），所以：
$$
\angle GH=\angle(s+1)+\angle(s+2)-\angle(s+3)-\angle(s+4)
$$
先求每个因子的角。
因子 $s+3=s-(-3)$，就是从极点 $-3$ 画到 $s$ 的箭头，箭头和正实轴的夹角就是它的角。
下图红色箭头从极点 × 出发，绿色箭头从零点 ○ 出发：
![[答案 A 判点的四个向量.png]]

| 因子 | 从哪里画到 $s$ | 箭头（$s$ 减起点） | 角 |
| --- | --- | --- | --- |
| $s+1$ | 零点 $-1$ | $j1$ | $90^{\circ}$ |
| $s+2$ | 零点 $-2$ | $1+j1$ | $45^{\circ}$ |
| $s+3$ | 极点 $-3$ | $2+j1$ | $\arctan\dfrac{1}{2}=26.57^{\circ}$ |
| $s+4$ | 极点 $-4$ | $3+j1$ | $\arctan\dfrac{1}{3}=18.43^{\circ}$ |

零点的角相加，再减去极点的角：$90^{\circ}+45^{\circ}-26.57^{\circ}-18.43^{\circ}=90^{\circ}$。
$90^{\circ}$ 不是 $180^{\circ}$ 的奇数倍，所以不在根轨迹上。
到这里就结束：没有哪个 $K$ 能让闭环极点落在这一点，幅值条件用不上。

**(ii) 不用求导，求分离点和会合点。**
整条根轨迹是下图的蓝线：
![[答案 A 根轨迹 Q2d.png|560]]
橙色方块是 (i) 的 $-1+j1$，不在蓝线上，和 (i) 的结论一致。
两个黑色菱形就是要求的两个点（(c) 里定义过）：
- **分离点**：从 $-4$、$-3$ 两个 × 出发的两个闭环极点沿实轴相向走，碰头以后离开实轴，碰头的位置。
- **会合点**：这两个极点绕到实轴外，再回到实轴的位置；回来以后分头走向 $-2$、$-1$ 两个 ○。

先用 (c) 的实轴规则（这一段右边的实数开环零点、极点一共奇数个，这一段就属于根轨迹），核对图上蓝线在实轴上的部分：
- $-4$ 到 $-3$ 之间，右边有 $-3$、$-2$、$-1$ 三个，奇数，属于。
- $-3$ 到 $-2$ 之间，右边有 $-2$、$-1$ 两个，不属于。
- $-2$ 到 $-1$ 之间，右边只有 $-1$，属于。

分离点在 $-4$ 到 $-3$ 这一段上，会合点在 $-2$ 到 $-1$ 这一段上。
怎样定出位置：在实轴上用幅值条件，看 $K$ 随位置 $\sigma$ 怎样变，$K=\dfrac{1}{\lvert GH\rvert}=\dfrac{\lvert\sigma+3\rvert\,\lvert\sigma+4\rvert}{\lvert\sigma+1\rvert\,\lvert\sigma+2\rvert}$。
- $-4$ 到 $-3$ 这一段，两头是极点，$K=0$，中间 $K$ 先增后减。
	同一个 $K$ 在这一段上对应两个位置，就是两个闭环极点；$K$ 增大，两个位置相互靠近，增大到这一段的最大值时重合，再大就离开实轴。
	所以分离点是这一段上 $K$ 最大的点。
- $-2$ 到 $-1$ 这一段，两头是零点，$K$ 是无穷大，中间有一个最小值。
	$K$ 增大到这个最小值时，两个极点回到实轴，再大就分头走向两头的零点。
	所以会合点是这一段上 $K$ 最小的点。

最大、最小的地方，$K$ 对 $\sigma$ 的导数是零；$\ln K$ 随 $K$ 一起增减，导数也在同一处为零。
取 $\ln$ 是因为乘除变成加减，好求导：$\ln K=\ln\lvert\sigma+3\rvert+\ln\lvert\sigma+4\rvert-\ln\lvert\sigma+1\rvert-\ln\lvert\sigma+2\rvert$。
$\ln\lvert\sigma-a\rvert$ 对 $\sigma$ 的导数是 $\dfrac{1}{\sigma-a}$，所以导数是 $\dfrac{1}{\sigma+3}+\dfrac{1}{\sigma+4}-\dfrac{1}{\sigma+1}-\dfrac{1}{\sigma+2}$。
令它为零，移项：
$$
\frac{1}{\sigma+1}+\frac{1}{\sigma+2}=\frac{1}{\sigma+3}+\frac{1}{\sigma+4}
$$
一般的写法是每个零点一项、加起来，等于每个极点一项、加起来：
$$
\sum_i\frac{1}{\sigma-z_i}=\sum_j\frac{1}{\sigma-p_j}
$$
$z_i$ 是开环零点，$p_j$ 是开环极点。
这条公式是求导推出来的，但它本身是根轨迹的一条现成规则：考场上直接写出来、代数解方程，答案里就没有求导这一步，满足题目 without using differentiation（不用求导）的要求。
另一种不求导的办法是在这一段上取几个 $\sigma$ 算 $K$，找 $K$ 最大（分离点）或最小（会合点）的位置，结果一样，只是慢。

解 $\dfrac{1}{\sigma+1}+\dfrac{1}{\sigma+2}=\dfrac{1}{\sigma+3}+\dfrac{1}{\sigma+4}$。
两边各自通分，左边分子是 $(\sigma+2)+(\sigma+1)=2\sigma+3$，右边分子是 $(\sigma+4)+(\sigma+3)=2\sigma+7$：
$$
\frac{2\sigma+3}{(\sigma+1)(\sigma+2)}=\frac{2\sigma+7}{(\sigma+3)(\sigma+4)}
$$
交叉相乘：$(2\sigma+3)(\sigma+3)(\sigma+4)=(2\sigma+7)(\sigma+1)(\sigma+2)$。
$(\sigma+3)(\sigma+4)=\sigma^{2}+7\sigma+12$，$(\sigma+1)(\sigma+2)=\sigma^{2}+3\sigma+2$，两边展开：
- 左边 $(2\sigma+3)(\sigma^{2}+7\sigma+12)=2\sigma^{3}+14\sigma^{2}+24\sigma+3\sigma^{2}+21\sigma+36=2\sigma^{3}+17\sigma^{2}+45\sigma+36$。
- 右边 $(2\sigma+7)(\sigma^{2}+3\sigma+2)=2\sigma^{3}+6\sigma^{2}+4\sigma+7\sigma^{2}+21\sigma+14=2\sigma^{3}+13\sigma^{2}+25\sigma+14$。

$$
2\sigma^{3}+17\sigma^{2}+45\sigma+36=2\sigma^{3}+13\sigma^{2}+25\sigma+14
$$
移项，$\sigma^{3}$ 消掉，其余逐项相减：$17-13=4$，$45-25=20$，$36-14=22$，得 $4\sigma^{2}+20\sigma+22=0$，除以 2 得 $2\sigma^{2}+10\sigma+11=0$。
求根公式：$\sigma=\dfrac{-10\pm\sqrt{10^{2}-4\times2\times11}}{2\times2}=\dfrac{-10\pm\sqrt{12}}{4}$；$\sqrt{12}=2\sqrt{3}$，分子分母同除以 2，得 $\dfrac{-5\pm\sqrt{3}}{2}$，即 $-3.366$ 和 $-1.634$。

最后分清哪个是哪个：
- $-3.366$ 在 $-4$ 到 $-3$ 这一段，是分离点。
- $-1.634$ 在 $-2$ 到 $-1$ 这一段，是会合点。

核对：
- 代回 $\dfrac{1}{\sigma+1}+\dfrac{1}{\sigma+2}=\dfrac{1}{\sigma+3}+\dfrac{1}{\sigma+4}$：
	$\sigma=-3.366$ 时，左边 $\dfrac{1}{-2.366}+\dfrac{1}{-1.366}=-1.155$，右边 $\dfrac{1}{-0.366}+\dfrac{1}{0.634}=-1.155$，相等。
	$\sigma=-1.634$ 时，左边 $\dfrac{1}{-0.634}+\dfrac{1}{0.366}=1.155$，右边 $\dfrac{1}{1.366}+\dfrac{1}{2.366}=1.155$，也相等。
- 算两点的 $K$，用 $K=\dfrac{1}{\lvert GH\rvert}$，$\lvert GH\rvert=\dfrac{\lvert\sigma+1\rvert\,\lvert\sigma+2\rvert}{\lvert\sigma+3\rvert\,\lvert\sigma+4\rvert}$：
	分离点 $\sigma=-3.366$：$\lvert GH\rvert=\dfrac{2.366\times1.366}{0.366\times0.634}=13.93$，$K=\dfrac{1}{13.93}=0.0718$。
	会合点 $\sigma=-1.634$：$\lvert GH\rvert=\dfrac{0.634\times0.366}{1.366\times2.366}=0.0718$，$K=\dfrac{1}{0.0718}=13.93$。
	分离点的 $K$ 小、会合点的 $K$ 大：$K$ 增大时先分离、后会合，次序对得上。

> [!success] 考场答案
> (i) 判点：
> - Open-loop zeros $-1$, $-2$ and poles $-3$, $-4$; draw the vector from each zero and pole to $s=-1+j1$.
> - The angles of the four vectors are:
>
> | Factor | From | Vector | Angle |
> | --- | --- | --- | --- |
> | $s+1$ | zero $-1$ | $j1$ | $90^{\circ}$ |
> | $s+2$ | zero $-2$ | $1+j1$ | $45^{\circ}$ |
> | $s+3$ | pole $-3$ | $2+j1$ | $26.57^{\circ}$ |
> | $s+4$ | pole $-4$ | $3+j1$ | $18.43^{\circ}$ |
>
> - $\angle G(s)H(s)$ = angles of the zeros $-$ angles of the poles $=90^{\circ}+45^{\circ}-26.57^{\circ}-18.43^{\circ}=90^{\circ}$.
> - $90^{\circ}$ is **not an odd multiple of $180^{\circ}$**, so the **angle condition fails**: $s=-1+j1$ is **not on the root locus**, and no $K>0$ places a closed-loop pole there.
>
> (ii) 分离点与会合点：
> - Without differentiation, use $\sum\dfrac{1}{\sigma-z_i}=\sum\dfrac{1}{\sigma-p_j}$, where $\sigma$ is a point on the real axis, $z_i$ the open-loop zeros and $p_j$ the open-loop poles: $\dfrac{1}{\sigma+1}+\dfrac{1}{\sigma+2}=\dfrac{1}{\sigma+3}+\dfrac{1}{\sigma+4}$.
> - Combining each side: $\dfrac{2\sigma+3}{(\sigma+1)(\sigma+2)}=\dfrac{2\sigma+7}{(\sigma+3)(\sigma+4)}$.
> 	Cross-multiplying: $(2\sigma+3)(\sigma^{2}+7\sigma+12)=(2\sigma+7)(\sigma^{2}+3\sigma+2)$, i.e. $2\sigma^{3}+17\sigma^{2}+45\sigma+36=2\sigma^{3}+13\sigma^{2}+25\sigma+14$.
> 	The $\sigma^{3}$ terms cancel, leaving $4\sigma^{2}+20\sigma+22=0$, i.e. $2\sigma^{2}+10\sigma+11=0$, so $\sigma=\dfrac{-5\pm\sqrt{3}}{2}$: $\sigma_1=-3.366$ and $\sigma_2=-1.634$.
> - The **real-axis segments** of the locus are $[-4,-3]$ and $[-2,-1]$, where an odd number of real poles and zeros lies to the right; both roots lie on these segments.
> - $\sigma_1=-3.366$ lies between the poles $-4$ and $-3$: it is the **breakaway point**, where the branches from $-3$ and $-4$ meet and leave the real axis, with $K=\dfrac{1}{\lvert G(\sigma_1)H(\sigma_1)\rvert}=0.0718$.
> - $\sigma_2=-1.634$ lies between the zeros $-2$ and $-1$: it is the **break-in point**, where the complex branches return to the real axis before moving to the zeros $-1$ and $-2$, with $K=13.93$.

> 讲义里的详细版：[[A-III 增益、根轨迹与系统特性#2.2 起点是开环极点，终点是开环零点|起点是开环极点，终点是开环零点]]、[[A-III 增益、根轨迹与系统特性#3.3 例：判断两个点|例：判断两个点]]、[[A-III 增益、根轨迹与系统特性#3.4 实轴上哪些段属于根轨迹|实轴上哪些段属于根轨迹]]、[[A-III 增益、根轨迹与系统特性#4.1 分离点与会合点|分离点与会合点]]。
