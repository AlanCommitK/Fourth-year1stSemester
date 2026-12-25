---
status: 已完成
---

# 题目 A 反馈与稳定性

> [!info] 这一篇讲什么
> 反馈控制：闭环由哪些部件组成、怎样工作，系统稳不稳、怎样改进。
> 一半是文字题（认部件、说明闭环、抗扰、线性），一半是计算题（零极点、频率响应、方框图化简、Routh 阵列）。
> 绿色框里的英文是考场答案，加粗的短语是得分要点；框里的中文只是说明，不用写。标注题的答案就是标好名字的图。
> A8–A10（Routh 阵列、微分控制、根轨迹）四份卷没有考过，只在 Tutorial A 里出现。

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

### 要用的知识

#### 闭环的部件和信号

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

图里有四个方框，每个方框做一件事（**要记住**）：

| 方框 | 做什么 | 在电熨斗里 |
| --- | --- | --- |
| **过程**（process） | 被控制的东西（这里的"过程"指被控制的装置或工序），要控制的量就是它的 | 底板，要控制的是底板的温度 |
| **执行器**（actuator） | 直接改变这个量 | 电热丝 |
| **传感器**（sensor） | 量出这个量现在是多少 | 温度传感器 |
| **控制器**（controller） | 看还差多少，决定执行器怎样动 | 温控器 |

再看一次这张图，这次看线：
![[A-I 2025 卷 Q1a 标注答案.png]]
图里的线是信号，标了名字的有五条，见下表（**要记住**）。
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
控制器（这里是温控器）总是往和偏离相反的方向纠正，所以叫**负反馈**（negative feedback）（**要记住**）。

#### 没见过的系统怎样认部件

四份卷换了四种东西，下一次很可能又是没见过的。
办法不变：四个问题（控制什么量、谁直接改变它、谁量它、谁决定）找部件，画图，沿回路走六步：给定（设定值从哪来）、测量（传感器量输出）、比较（设定值减反馈得误差）、决策（控制器定命令）、执行（执行器改变过程）、重复（一圈一圈纠正下去）；每步怎么写，见[[#(b) 说明闭环怎样运行|电熨斗那题的 (b)]]。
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

### 2022 卷 Q1(b)：室温控制，抄图标注（4 分）

> Consider the control system shown in Figure Q1b.
> Copy the above Figure Q1b into your answer book, labelling the desired output, actual output, process, feedback, error signal, sensor, actuator and control signal. [4]

卷面上的 Figure Q1b：
![[真题 2022 卷 Figure Q1b.png]]

题目要把图抄进答题本，在图上标出题干列的八个名字（设定值、实际输出、过程、反馈、误差信号、传感器、执行器、控制信号）。
方框里写的是东西的名字，没有写它是哪种部件，要自己认。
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
5. 最左边进圆圈、标 + 的线，是**设定值**，题目叫它 desired output（**要记住**）。

反馈是一条线，标在传感器后面、回到圆圈的那一段旁边（**要记住**）。
带叉的圆和 Σ 都表示求和点。

**要记住**：过程是被控制的量所在，执行器直接改变它，传感器量它，控制器按误差决定；进圆圈、标 + 的是设定值，圆圈出来是误差信号，控制器出来是控制信号，过程出来是实际输出，传感器回到圆圈是反馈。

> [!success] 考场答案
> ![[A-I 2022 卷 Q1b 标注答案.png]]

### 2025 卷 Q1(a)(b)：电熨斗，抄图标注与闭环运行（10 分）

> (a) A control system of an automatic electric iron, which acts as a closed-loop system, is shown in Figure Q1a.
> Copy the above Figure Q1a into your answer book, labelling the control signal, desired output, process and actuator. [4]
> (b) Describe the closed-loop operation of the system shown in Figure Q1a. [6]

卷面上的 Figure Q1a：
![[真题 2025 卷 Figure Q1a.png]]

题目要两样：(a) 把图抄下来，标出控制信号、设定值、过程、执行器四个名字；(b) 说明闭环怎样运行。

#### (a) 标四个名字

先找控制的量，再找谁改变它、谁量它、谁决定。
- 控制的是底板的温度，sole plate of iron 就是底板，所以它是**过程**（要控制的量是谁的，谁就是过程）。
- electric coil 就是电热丝，通电发热，直接改变底板的温度，是**执行器**。
- Temperature regulator 就是温控器，看误差决定电热丝通断或通多少电，是控制器。
	它通往 electric coil 的线是**控制信号**。
- 最左边进圆圈、标 + 的线是**设定值**，题目叫它 desired output。

#### (b) 说明闭环怎样运行

办法是沿着回路走一圈。
每一步说清是谁、对哪个量做了什么（**要记住**）：
1. 给定：人拨好想要的温度，送进圆圈。
2. 测量：传感器量出底板的实际温度，送回圆圈。
3. 比较：圆圈用设定的温度减去量到的温度，得到误差。
4. 决策：温控器由误差得出控制信号。太冷时量到的比设定的低，误差为正，就多通电；太热时误差为负，就少通电。
5. 执行：电热丝发热，底板的温度改变。
6. 重复：再量，再比，负反馈总往偏离的反方向纠正（**要记住**），温度就一直贴着设定值。
	碰到冷衣服，底板变凉，误差又出现，温控器就多通电，把温度补回来。
	冷衣服这种不受控制器支配、却会改变输出的东西，叫**扰动**（disturbance）。

写到部件时，写这个系统里的具体名字（regulator、coil、sole plate），再在括号里写通用的名字（controller、actuator、process）。

**要记住**：闭环运行：给定 → 测量 → 比较 → 决策 → 执行 → 重复；负反馈总往偏离的反方向纠正。

> [!success] 考场答案
> (a)
> ![[A-I 2025 卷 Q1a 标注答案.png]]
>
> (b)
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

题目要两样：(i) 指出控制器、执行器、过程、传感器各是什么；(ii) 画方框图，再说明闭环怎样运行。
题干只有一句话，没有图，部件要自己找。

#### (i) 认四个部件

依次问四个问题：
1. 控制的是什么量？题干没说，按玩游戏的目的，控制的是屏幕上角色的位置。
	位置是角色的，所以**过程**是游戏里的角色。
2. 谁直接改变它？按方向键的手指（连同方向键），**执行器**。
3. 谁看出它现在在哪里？眼睛，**传感器**。
4. 谁决定下一步按哪个键？大脑，**控制器**。

部件的分法不止一种。
把整个键盘当执行器，或者把屏幕加眼睛当传感器，都说得通。
判断的标准是方框的定义：执行器直接改变被控的量，传感器量它，控制器看还差多少、决定怎么动。
答案里写清每个部件做了什么就行。

#### (ii) 画方框图，说明闭环怎样运行

四个部件找齐，方框图就照固定的样子画。
上面一排从左到右是圆圈、控制器、执行器、过程；传感器放在下面，接在从输出回到圆圈的路上。
五条线标上名字：desired output、error signal、control signal、actual output、feedback；圆圈旁边，设定值标 +，反馈标 −（**要记住**）：
![[A-I 2023 卷 Q1a 游戏的方框图.png]]

说明闭环运行，还是沿回路走那六步（给定、测量、比较、决策、执行、重复），每一步换成游戏里的东西（**要记住**）：
1. 给定：心里有一个想让角色去的位置，就是设定值。
2. 测量：眼睛看角色现在在哪里，这就是反馈。
3. 比较：大脑把想去的位置和看到的位置比一比，得到误差（方框图里画成圆圈）。
4. 决策：大脑决定按哪个键、按多久，这就是控制信号。
5. 执行：手指按方向键，角色移动。
6. 重复：再看一眼，直到误差接近零。走过头了，角色跑到想去的位置另一边，误差变号，就按反方向的键，这就是负反馈。

角色的位置被量出来、送回去决定下一步，所以是闭环。

**要记住**：方框图：上面一排圆圈 → 控制器 → 执行器 → 过程，传感器在下面、接回圆圈；设定值标 +，反馈标 −；闭环运行：给定 → 测量 → 比较 → 决策 → 执行 → 重复。

> [!success] 考场答案
> (i) 四个部件：
> - **Controller**: the player's **brain**, which compares where the character is with where it should be and decides which arrow key to press.
> - **Actuator**: the player's **fingers pressing the arrow keys**, which turn the decision into a movement command for the game.
> - **Process**: the **game character on the screen**, whose position the commands change.
> - **Sensor**: the player's **eyes**, which observe the actual position on the screen.
>
> (ii)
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

题目要两样：(i) 认出控制器、执行器、过程、传感器；(ii) 说明闭环怎样运行，配方框图。

#### (i) 先写假设，再认四个部件

做法是问四个问题（控制什么量、谁直接改变它、谁量它、谁决定），但题干少说了两件事：谁量房间的亮度，谁来比较。
少了的东西，答案第一行用一句**假设**（assumption）补上：系统里有一个光线传感器，App 和家里的中枢会自动把亮度调到设定的值。
	中枢（hub）是管着家里各个智能设备的小盒子，手机 App 通过它给灯发命令，所以假设里要有它。

有了这句假设，四个问题就都有答案：
1. 控制的是房间的亮度，**过程**是被照亮的房间。
2. 直接改变亮度的是智能灯泡，连同它里面的调光器（dimmer，改变灯泡亮度的电路），**执行器**。
3. 量亮度的是光线传感器，**传感器**。
4. 比较亮度、发出调光命令的是 App 加中枢，**控制器**。

#### (ii) 说明闭环怎样运行，配方框图

方框图按固定的样子画（**要记住**）：上面一排从左到右是圆圈、控制器、执行器、过程，传感器在下面、接在回到圆圈的路上；四个方框换成这四个部件。
红色箭头是**扰动**（disturbance）：不受控制器支配、却会改变输出的东西（**要记住**）。
	这里是日光：日光照进来，房间会比设定的亮。
![[A-I 2024 卷 Q1a 智能灯的方框图.png]]
沿回路走六步（**要记住**）：
1. 给定：用户在 App 里设定想要的亮度。
2. 测量：光线传感器量出房间的实际亮度，送回去比较。
3. 比较：中枢用设定的亮度减去量到的亮度，得到误差（方框图里这一步画成圆圈）。
4. 决策：中枢算出调光命令，这是控制信号。
5. 执行：灯泡和调光器改变发光，房间的亮度改变。
6. 重复：再量、再调。太亮就调暗，太暗就调亮，总往偏离的反方向纠正，这是负反馈，亮度保持在设定值。

亮度被量出来、送回去决定下一步，所以是闭环。

日光照进来时：传感器量到的亮度比设定的大，误差为负，中枢就把灯调暗，亮度又回到设定值。

**要记住**：四个部件：过程、执行器、传感器、控制器；闭环运行：给定 → 测量 → 比较 → 决策 → 执行 → 重复；扰动：不受控制器支配、却会改变输出的东西。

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
> (ii)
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
> 题干说 a person is controlling，也可以把人放进回路：认法和[[#2023 卷 Q1(a)：键盘玩游戏，认部件、画方框图、说明闭环运行（10 分）|2023 卷打游戏]]一样，眼睛是传感器、大脑是控制器，不用补传感器的假设。
> 两种读法都说得通，考场上选一种，开头一句说明按哪种读；按自动系统读时，第一行先写假设。
> 正文按自动系统写：把 a person is controlling 读成"人在 App 里设定想要的亮度"，之后由系统自己量、自己调。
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
> 按这种读法作答，开头先写一句说明读法：
> - **Interpretation**: the **person is part of the loop**; they judge the brightness by eye and adjust it with the app.
>
> (i) 四个部件：
> - **Controller**: the person's **brain**, which compares the desired brightness with the brightness seen and decides whether to make the light brighter or dimmer.
> - **Actuator**: the person's **hand, the app and the smart bulb** together; the hand operates the app, the app sends the command and the bulb changes its light output.
> - **Process**: the **room being lit**, whose brightness is the controlled output.
> - **Sensor**: the person's **eyes**, which observe the actual brightness of the room.
>
> (ii)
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

## A2 线性与时不变

两份卷考过 3 问，共 17 分：说出线性时不变（LTI）系统的两条特性，证明一个方程不是线性的，解释什么叫线性关系。

### 要用的知识

#### 线性

把系统看成一台机器：送进一个输入 $x$，出来一个输出 $y$，写成 $y=T[x]$（$T$ 代表这台机器对输入做的事）。
例如弹簧，$x$ 是挂上去的重量，$y$ 是伸长的长度，$y=x/k$，$k$ 表示弹簧有多硬。

**线性**（linear）是指下面两件事都成立：
- **可加性**（additivity）：两个输入加在一起送进去，输出正好是各自的输出相加，$T[x_1+x_2]=T[x_1]+T[x_2]$（**要记住**）。
- **齐次性**（homogeneity）：输入变成 $c$ 倍（$c$ 是任意常数），输出也正好变成 $c$ 倍，$T[cx]=c\,T[x]$（**要记住**）。

两条合起来叫**叠加原理**（superposition）。
两条也可以合成一条式子：$T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$（$c_1$、$c_2$ 是任意常数；先用可加性拆开，再用齐次性提出常数）。

用弹簧看这两条：
![[A-II 弹簧的叠加.png|640]]
第二、三根弹簧分别只挂重物 $x_1$、$x_2$，伸长 $y_1$、$y_2$。
第四根同时挂 $x_1$ 和 $x_2$，伸长正好是 $y_1+y_2$，这是可加性。
第五根挂两个 $x_1$，挂的重量是第二根的 2 倍，伸长也是 2 倍（$2y_1$），这是齐次性在 $c=2$ 时的样子；齐次性要求任何倍数都这样，例如只挂半个 $x_1$，伸长就是 $y_1/2$。

齐次性里取 $c=0$：$T[0\cdot x]=0\cdot T[x]=0$，也就是 $T[0]=0$。
所以有一个很快的检查：
**输入为零时，输出必须为零。做不到，就一定不是线性的。**

反过来不一定：输入为零时输出为零，也可能不是线性的。
例如 $y=x^{2}$：$x=0$ 时 $y=0$，通过了这个检查；可是输入加倍时 $(2x)^{2}=4x^{2}$，输出变成 4 倍，不是齐次性要的 2 倍，所以不是线性的。

#### 时不变

**时不变**（time-invariant）是指系统自己的参数（例如弹簧有多硬）不随时间改变。
参数不变，今天和明天对同一个输入的反应就一样，所以同一个输入晚一会儿送进去，输出的样子不变，只是也晚这么久。
写成式子：输入 $x(t)$ 得到 $y(t)$，输入 $x(t-t_0)$ 就得到 $y(t-t_0)$，$t_0$ 是晚的那段时间（**要记住**）。
下图左边是同一个输入晚 $t_0$ 送进去（虚线），右边是输出：样子不变，也晚 $t_0$：
![[答案 A 时不变 晚送就晚出.png]]

系统用微分方程描述时，看方程的系数就能判断：系数都是常数，参数不随时间变，就是时不变；系数里有 $t$，就是时变。
- $\dot{y}+3y=x$，系数 3 是常数，时不变。
	字母上面一个点，表示求一次导。
- $y=t\,x$，系数是 $t$，过一会儿就变大了，叫**时变**（time-varying），像一台放大倍数随时间变大的放大器。
	它仍是线性的：$t(x_1+x_2)=tx_1+tx_2$，$t(cx)=c\,tx$。

既线性又时不变的系统，叫 **LTI 系统**（linear time-invariant system）。

#### LTI 系统与卷积

LTI 系统只要试一次，就能算出任何输入对应的输出。
试的办法是敲它一下，记下它怎样动。
敲的这一下叫**单位冲激**（unit impulse）：时间极短，总量（输入对时间的积分）是 1。
下图左边三个矩形（图里把输入写作 $u$）：宽 1 高 1、宽 0.5 高 2、宽 0.2 高 5，面积都是 1；越窄越高，窄到时间几乎为零，就是单位冲激；右边是敲完以后系统的输出（这里画的是一个会来回摆的系统）：
![[A-II 单位冲激.png|600]]
得到的输出叫**冲激响应**（impulse response），记作 $h(t)$。

换成别的输入 $x(t)$，也能用 $h(t)$ 拼出输出：把输入切成很窄的小段，每一小段当成敲一下，各自引起一个晚一些、大一些或小一些的 $h$，再全部加起来。

下图是这三步（图里把输入写作 $u$）：
![[A-II 卷积的三步.png]]
1. 图 ①：把输入切成很窄的小段，每一小段都当成敲一下，这一下的总量等于这一小段的面积。
	$\tau$ 时刻的一小段宽 $\Delta\tau$、高 $x(\tau)$，相当于总量为 $x(\tau)\Delta\tau$ 的一下。
2. 图 ②：每一下引起的响应，形状都是 $h(t)$，只是晚一些、大一些或小一些。
	$\tau$ 时刻那一下引起的是 $x(\tau)\Delta\tau\,h(t-\tau)$：形状是 $h$，晚了 $\tau$，大小乘 $x(\tau)\Delta\tau$。
3. 图 ③：全部加起来，就是总的输出，$y(t)=\sum x(\tau)\Delta\tau\,h(t-\tau)$。

"晚一些"用的是时不变，"大一些""加起来"用的是线性，所以时不变和线性缺一不可。

小段越切越窄，求和就变成积分，叫**卷积**（convolution）：$y(t)=\int_{-\infty}^{\infty}x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$（**要记住**）。
	$\tau$ 是某一小段所在的时刻，$x(\tau)\,\mathrm{d}\tau$ 是这一小段的总量，$h(t-\tau)$ 是它引起的、晚了 $\tau$ 的冲激响应；积分从 $-\infty$ 到 $\infty$，就是把所有时刻的小段都加上。

### 2022 卷 Q1(a)：LTI 系统的两条特性（6 分）

> Describe two characteristics of linear time-invariant (LTI) systems with appropriate examples or/and equations. [6]

题目要 LTI 系统的**两条特性**，配例子或式子：线性和时不变，各写说法、式子、例子；最后补一句两条合起来得出的卷积（**要记住**）。

卷积的例子用 $\dot{y}+3y=x$：它的冲激响应是 $h(t)=e^{-3t}$（$t\ge0$）。
	用它算一次：输入单位阶跃（$t\ge0$ 时 $x=1$），$\tau<0$ 时没有输入；$\tau>t$ 时 $t-\tau<0$，还没敲，$h(t-\tau)=0$；所以只积 0 到 $t$：$y(t)=\displaystyle\int_0^t e^{-3(t-\tau)}\,\mathrm{d}\tau=\dfrac{1-e^{-3t}}{3}$，从 0 慢慢升到 $\dfrac{1}{3}$。

> [!example]- 冲激响应怎样求（理解用，考场不写）
> 敲一下，就是 $x$ 取单位冲激。
> 方程两边在敲的这一瞬间积分：$\dot{y}$ 的积分是 $y$ 跳了多少；$3y$ 来不及积出东西；$x$ 的积分是 1。
> 两边的积分相等：$y$ 跳了多少 $+\,0=1$，所以 $y$ 跳了 1。
> 敲之前系统静止，$y=0$；所以敲完这一瞬间，$y$ 从 0 跳到 1。
> 此后没有输入，$x=0$，方程变成 $\dot{y}=-3y$：变化率和自己成正比、方向相反，解是 $y=Ce^{-3t}$。
> 敲完时 $y=1$，把这一刻记作 $t=0$：代入 $y=Ce^{-3t}$，$y(0)=Ce^{0}=C=1$。
> 所以 $h(t)=e^{-3t}$（$t\ge0$；敲之前 $h(t)=0$）。

**要记住**：线性：可加性 $T[x_1+x_2]=T[x_1]+T[x_2]$，齐次性 $T[cx]=c\,T[x]$；时不变：输入 $x(t-t_0)$ 得 $y(t-t_0)$；卷积 $y(t)=\int x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$。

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

题目要两件事：证明系统**非线性**（show），再单独**检验齐次性**（check the homogeneity）。
先认输入和输出：$x$ 是外面给的，是输入；$y$ 是算出来的，是输出；$a$ 是常数。
$\dot{x}$ 就是题目的 $\dfrac{\mathrm{d}x}{\mathrm{d}t}$（字母上一个点表示求一次导）。

快速看一眼：线性系统输入为零时，输出必须为零（[[#线性|线性]]：齐次性里取 $c=0$，得 $T[0]=0$）。
$x=0$ 时 $\dot{x}=0$，$y=0\cdot0+a=a$，只要 $a\neq0$ 就不是零，所以一定不是线性的。
不过题目要写出过程，还点名要查齐次性，所以把齐次性和可加性都代进去算一遍。

**查齐次性。** 把方程里的每个 $x$ 都换成 $cx$（$c$ 是任意常数），方程里本来就有的常数（这里的 $a$）不跟着换，得到的输出记作 $y_c$（**要记住**）。
第一项是 $x$ 乘 $\dot{x}$：$x$ 变成 $cx$；常数能提到导数外面，$\dfrac{\mathrm{d}(cx)}{\mathrm{d}t}=c\dot{x}$，所以 $\dot{x}$ 也变成 $c$ 倍；两个因子乘起来是 $c^{2}$ 倍：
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

**查可加性。** 把 $x$ 换成 $x_1+x_2$，乘开（**要记住**）：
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

**要记住**：齐次性 $T[cx]=c\,T[x]$，可加性 $T[x_1+x_2]=T[x_1]+T[x_2]$；输入乘输入（如 $x\dot{x}$）会变成 $c^{2}$ 倍，常数项让零输入也有输出，都破坏线性。

> [!success] 考场答案
> - Writing the output for an input $x$ as $T[x]$, a linear system must satisfy **superposition**: **homogeneity** $T[cx]=c\,T[x]$ and **additivity** $T[x_1+x_2]=T[x_1]+T[x_2]$.
> 	Take $x$ as the input, $y$ as the output and $a$ as a constant; $\dot{x}$ denotes $dx/dt$.
> - **Homogeneity**: for the input $cx$ the output is $y_c=(cx)\dfrac{d(cx)}{dt}+a=c^{2}x\dot{x}+a$, but $c\,y=c\,x\dot{x}+c\,a$.
> 	Their difference is $y_c-c\,y=(c-1)(c\,x\dot{x}-a)\neq0$ in general, so the system is **not homogeneous**.
> - **Additivity**: for the input $x_1+x_2$ the output is $x_1\dot{x}_1+x_2\dot{x}_2+x_1\dot{x}_2+x_2\dot{x}_1+a$, with the **cross terms** $x_1\dot{x}_2+x_2\dot{x}_1$ and a single $a$.
> 	But $T[x_1]+T[x_2]=x_1\dot{x}_1+x_2\dot{x}_2+2a$, so the system is **not additive**.
> - Therefore the system is **non-linear**: the **product term** $x\,dx/dt$ is quadratic in the input, and the **constant** $a$ (when $a\neq0$) gives a non-zero output for zero input.

### 2024 卷 Q2(a)：用 y = dx/dt 说明线性关系（5 分）

> Describe what it means for a system to have a linear relationship between its input and output.
> Illustrate your explanation using the example function $y=\dot{x}$. [5]

题目要两件事：说明线性关系是什么意思（describe），再用 $y=\dot{x}$ 举例说明（illustrate）。
所以分两步写，各答一件：
1. 写线性的定义，也就是可加性、齐次性两条式子（**要记住**）。
2. 对 $y=\dot{x}$，$T[x]=\dot{x}$，代进去：$T[x_1+x_2]=\dfrac{\mathrm{d}(x_1+x_2)}{\mathrm{d}t}=\dot{x}_1+\dot{x}_2=T[x_1]+T[x_2]$，$T[cx]=\dfrac{\mathrm{d}(cx)}{\mathrm{d}t}=c\,\dot{x}=c\,T[x]$；两条都成立，所以 $y=\dot{x}$ 是线性的，靠的是：
	可加性 $T[x_1+x_2]=T[x_1]+T[x_2]$：和的导数等于导数的和（**要记住**）。
	齐次性 $T[cx]=c\,T[x]$：常数可以提到导数外面（**要记住**）。

**要记住**：可加性 $T[x_1+x_2]=T[x_1]+T[x_2]$，齐次性 $T[cx]=c\,T[x]$；和的导数等于导数的和，常数能提到导数外面。

> [!success] 考场答案
> - Writing the output for an input $x$ as $T[x]$, a system is **linear** if it satisfies the **principle of superposition**: **additivity**, $T[x_1+x_2]=T[x_1]+T[x_2]$, and **homogeneity (scaling)**, $T[cx]=c\,T[x]$ for any constant $c$.
> 	Together: $T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$.
> - For $y=\dot{x}$: **additivity** holds because $\dfrac{d}{dt}(x_1+x_2)=\dot{x}_1+\dot{x}_2$, and **homogeneity** holds because $\dfrac{d}{dt}(cx)=c\,\dot{x}$.
> 	Hence $y=\dot{x}$ is **linear**.

> 讲义里的详细版：[[A-II 系统响应与稳定性#2.1 线性：叠加原理|线性：叠加原理]]、[[A-II 系统响应与稳定性#2.2 检验一个方程是不是线性|检验一个方程是不是线性]]、[[A-II 系统响应与稳定性#2.3 时不变|时不变]]。

## A3 扰动与抗扰

两份卷考过 3 问，共 14 分：解释抗扰并举例，说出电熨斗的两个扰动，提一种减小扰动影响的办法。

### 要用的知识

#### 扰动与抗扰

**扰动**（disturbance）不受控制器支配，却会把输出推离设定值（想要的值）。
开窗让室温下降，上坡让车速下降，开窗和上坡就是扰动。
扰动可以来自系统外面（开窗），也可以来自系统里面（暖气片积了灰，同样的功率送出的热量变少）。

闭环不需要知道扰动是什么。
扰动一来，输出就偏了；传感器量得到，误差（设定值减去量到的值）就出现了；控制器照着误差去纠正。

所以**抗扰**（disturbance rejection）的意思是：扰动来了，输出仍能留在设定值附近，偏得少，回得快（**要记住**）。

下图是一间屋子的室温，70 分钟时开了窗：
![[A-I 室温控制典型响应.png]]
黑线是用功率能连续调的暖气（modulating control）时的室温，灰线是用只会全开、全关的暖气（on-off control）时的室温，虚线是设定值 $r=22$ °C。
	overshoot 指刚开始升温时冲过设定值的一段，recovery 指开窗以后回到设定值的一段。
看黑线：开窗以后室温掉了一截，暖气开大，大约 20 分钟以后回到 22 °C。
这一段就是抗扰。

### 2023 卷 Q1(b)：解释抗扰并举例（4 分）

> Explain what is meant by disturbance rejection in a control system.
> Illustrate your answer with an appropriate example. [4]

题目要两样：**解释抗扰是什么**（explain what is meant by），再**举一个例子**说明（illustrate）。
例子要把整条链写出来，一直写到输出回到设定值，才说明了系统怎样抵抗扰动（**要记住**）。
以室温为例：开窗（扰动）→ 室温下降 → 传感器量到 → 误差变大（设定值减量到的值，室温降了，误差变成正的）→ 控制器加大暖气 → 室温回到设定值。

**要记住**：抗扰：扰动来了，输出仍留在设定值附近；扰动 → 输出偏离 → 传感器量到 → 误差 → 控制器纠正 → 回到设定值。

> [!success] 考场答案
> - **Disturbance rejection** is the ability of a control system to **keep the output at (or close to) the desired value despite disturbances**, which are unwanted internal or external influences, not chosen by the controller, that push the output away from that value.
> - **Example: a room thermostat.**
> 	Opening a window lets cold air in (the **disturbance**), so the room temperature falls.
> 	The **sensor detects the drop**, the **error** (setpoint minus measured temperature) becomes positive, and the controller **increases the heater power**.
> 	The room temperature **returns to (or close to) the setpoint**, so the effect of the disturbance is rejected.

### 2025 卷 Q1(c)：电熨斗的两个扰动（6 分）

> What potential disturbances can affect the temperature control performance of an automatic electric iron?
> State two such disturbances and explain how they might impact its operation? [6]

题目要**两个扰动**，并说明各自怎样影响熨烫（state two… and explain how they might impact）。

找扰动，问两个问题：
- 什么会多带走或多送来热量？
	冷的、湿的衣服会吸走热量，底板变凉。
- 什么会改变电热丝的功率？
	电源电压忽高忽低，功率跟着变。

每个扰动写三件事（**要记住**）：扰动是什么；输出往哪边偏、带来什么后果；控制器怎样纠正。
- 冷衣服：底板降到设定值以下，衣服熨不平；温控器让电热丝通电更久或加大功率，补回散失的热量。
- 电压波动：功率跟着变，温度偏高或偏低；太高会烫坏衣服，太低熨不平；温控器调节功率或通电时间，把温度拉回来。

别的扰动也可以答：房间冷或者有风（low ambient temperature or draughts），散热变快；喷蒸汽（steam），带走热量。

**要记住**：每个扰动写三件事：是什么、输出往哪边偏、控制器怎样纠正。

> [!success] 考场答案
> - **Disturbance 1: cold or damp fabric.**
> 	It **draws heat away from the sole plate**, so the plate temperature **falls below the set value** and the fabric is not ironed properly.
> 	The sensor detects the drop, so the regulator keeps the coil on for longer (or raises its power) until the loss is made up.
> - **Disturbance 2: supply-voltage fluctuation.**
> 	The **power of the electric coil changes with the voltage**, so the plate temperature **moves above or below the set value**; too high a temperature can **scorch the fabric**, and too low a temperature gives **poor ironing**.
> 	The sensor detects the change in temperature, and the regulator **adjusts the coil's power or on-time** to bring it back.

### 2025 卷 Q1(d)：减小扰动影响的设计方法（4 分）

> Suggest a suitable control system design approach to minimise the impact of disturbances affecting the temperature control performance of an electric iron, and briefly explain how it compensates for them. [4]

题目要一种**减小扰动影响的控制设计方法**（suggest a design approach）。
电熨斗本来就是闭环，所以要写的是怎样让闭环更好地抵抗扰动。
思路：任何扰动都会让温度偏离、出现误差，控制器照着误差改变电热丝的功率，把温度往回拉。
拉回多少、多快，看控制器怎样设计。
办法有三种，图里用 ①②③ 标出各改在哪里：
![[A-I 前馈与反馈.png|620]]
图里 $r$ 是设定值，$e$ 是误差，$u$ 是送给执行器的控制信号，$y$ 是输出，$w$ 是扰动。
第二个圆圈（两个 +）把控制器的输出和前馈方框（办法 ③，直接按扰动补偿）的输出相加，和就是 $u$；没有前馈时，$u$ 就是控制器的输出。

**① 加大控制器的增益。** 控制器的增益（gain）是控制器的输出除以它的输入（误差）（**要记住**）。
增益越大，同样的误差引起的纠正越强，底板偏得越少。
偏得少多少，可以算出来。

每个方框都有增益：方框的输出除以输入。
停稳以后（扰动来了一段时间，各个量都不再变化），把每个方框都当成一个固定的倍数；沿回路走一圈（控制器、执行器、过程、传感器），各方框的增益相乘，叫**回路增益**（loop gain）$L$。
	例：控制器差 1 °C 多给 50 W（增益 50 W/°C），电热丝给多少电就发多少热（增益 1），底板每多得 1 W、停稳后高 0.2 °C（增益 0.2 °C/W），传感器量多少报多少（增益 1），所以 $L=50\times1\times0.2\times1=10$。
设定值不变，只看偏差：没有反馈时，扰动会让输出偏 $d$；加上反馈以后，输出实际偏了 $\Delta y$。
各方框都是固定倍数，系统是线性的，几部分造成的偏差可以分开算再相加（叠加原理：几个输入一起作用的结果，等于各自单独作用的结果相加）：
- 扰动造成的偏差是 $d$。
- 偏差 $\Delta y$ 被传感器量到，绕回路一圈放大 $L$ 倍，在左边带 − 的圆圈处被减掉。所以反馈造成的偏差是 $-L\,\Delta y$。

两部分相加，$\Delta y=d-L\,\Delta y$。
移项，$\Delta y+L\,\Delta y=d$，$\Delta y\,(1+L)=d$，所以 $\Delta y=\dfrac{d}{1+L}$（**要记住**）。
	接着 $L=10$ 的例子：冷衣服带走 110 W，没有反馈时底板降 $110\times0.2=22$ °C（$d=-22$ °C），加上反馈只降 $\dfrac{22}{1+10}=2$ °C；控制器增益加到 3 倍，$L=30$，只降 $\dfrac{22}{31}\approx0.7$ °C。
控制器的增益是 $L$ 里的一个因子：增益越大，$L$ 越大，$\Delta y$ 越小。

增益也不能太大。
回路里的东西都要一点时间才反应过来：电热丝要先把底板烧热，传感器才量得到。
增益太大时，等量到的温度回到设定值，电热丝已经多加了很多热，温度冲过头，然后来回振荡。
再大，每次冲过头以后反方向的纠正也更猛，下一次冲得比上一次还远。
	洗澡调水温是同一回事：下图上面是龙头的位置，下面是花洒出来的水温，水温总比龙头晚 3 秒；水冷就把龙头拧到偏热，3 秒后觉出烫，又拧到更偏冷，每次都拧过头，水温越摆越大：
	![[A-I 洗澡水温来回摆.png|600]]
振荡越摆越大，温度再也回不到设定值，这是**不稳定**（unstable）的一种。
$\Delta y=\dfrac{d}{1+L}$ 只管停稳以后，没算这段反应的时间，所以看不出增益的上限。

**② 加积分作用**（integral action），也改在控制器里，用来消掉只按误差大小通电时总会留下的一点误差（**要记住**）。
保温要一直通电，因为底板一直在向空气散热。
控制器如果只按误差的大小通电，误差变成零，电就断了；断了电，底板又变凉，误差又出现。
所以温度只能停在比设定值低一点的地方，这一点误差刚好让通的电够补上散热。
	例：底板在设定温度时要一直补约 600 W 的散热。控制器差 1 °C 给 50 W，停稳时差约 11 °C：这时给出约 550 W，正好等于凉了 11 °C 以后的散热；增益加到 200 W/°C，只差约 3 °C，但不会是 0。
停稳以后仍然差的这一点，叫**稳态误差**（steady-state error）。

扰动一直在（例如一直熨冷衣服）时也是这样，会留下稳态误差。
积分作用把误差累加起来，按累加的总量通电。
只要还差一点，总量就继续增加，通的电跟着增加，直到误差是零。
误差到零以后，总量不再增加，但也不归零，所以电照样通着，刚好补上散热；只按误差大小通电做不到这一点。
	例：每秒把误差加进总量一次，误差依次是 4、2、1、0、0 °C，总量依次是 4、6、7、7、7；误差到 0 以后总量停在 7，按 7 算出的功率照样通着，刚好补上散热。

**③ 加前馈**（feedforward）：直接量出扰动，不等它影响输出就先补偿（**要记住**）。
电源电压能直接测到，电压一变就马上补偿，不等底板变凉。

控制器按它用了哪几种作用，有三个名字：
- 只按误差的大小决定控制信号，叫**比例作用**（proportional action，P），这样的控制器叫 **P 控制器**。
- 加上积分作用（I），叫 **PI 控制器**。
- 再加**微分作用**（derivative action，D），叫 **PID 控制器**。
	微分作用按误差变化的快慢决定控制信号：误差减小得快时，提前减小纠正，免得冲过头，用来压住振荡。

① 调的就是比例作用的增益，② 就是 I；③ 前馈是控制器以外另加的一条路，不算在这三个名字里。
答案里先写反馈加 PI 或 PID，再说增益和积分各起什么作用，最后补一句前馈。

**要记住**：加大控制器增益（停稳后的偏差 $\dfrac{d}{1+L}$，太大会振荡）；加积分作用（消掉稳态误差）；加前馈（量到扰动直接补偿）。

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

题目要两问：(i) 结合恒温器**解释抗扰**，举**两个扰动**，说明系统怎样响应；(ii) 抗扰做得完美，住户为什么还**不满意**，再提**一项改进**。
#### (i) 抗扰的含义、两个扰动和系统怎样响应

先写抗扰的定义（扰动来了，输出仍能留在设定值附近），再举例写出整条链（**要记住**）。
	整条链是：扰动 → 室温变化 → 传感器量到 → 误差出现 → 控制器纠正 → 回到设定值。
两个扰动挑方向相反的：一个让室温下降（室外降温），一个让室温上升（屋里人变多，或者阳光照进来）。
这样正好说明误差可正可负，纠正也有两个方向。
	误差 $e$ 等于设定值 $r$ 减去量到的室温；传感器准确时，量到的就是室温 $y$，所以 $e=r-y$。
	室温降了，$e$ 为正，加大暖气；室温升了，$e$ 为负，减小或关掉暖气。

#### (ii) 抗扰完美，住户为什么还不满意，以及一项改进

抗扰只管一个数，就是传感器量到的室温。
人觉得舒不舒服，不只看这个数。

第一个原因是暖气怎样开关。
题干没说暖气是哪一种，这里按开关式写（家用恒温器常见这种），答案里要写明这个假设。
下面再放一次[[#扰动与抗扰|扰动与抗扰]]里那张室温图：
![[A-I 室温控制典型响应.png]]
- 灰线是开关式：暖气一会儿全开，一会儿全关，室温在 21～23 °C 之间来回摆。
- 70 分钟开窗以后，灰线仍然在 22 °C 上下摆，整体只低了约 0.3 °C：开关式一偏冷就全功率加热，开窗这个扰动几乎被抵消掉，这就是题目说的抗扰做得很好。
- 留下的摆动是开关本身造成的：暖气只有全开、全关两档，全开时送进的热比散掉的多，室温一直升；全关时只散不送，室温一直降；没有刚好补上散热的那一档，所以开关式控制总会留下来回的摆动（**要记住**）。
	室温忽高忽低，暖气开关时有响声，送热风的暖气还会一阵热一阵凉，住户会觉得不舒服。

第二个原因是有些东西量不到：恒温器的传感器只量空气温度，湿度、冷墙、穿堂风都量不到。

改进：把开关式换成连续调节的 PI 控制，就是图里黑线那种功率能连续调的暖气。
暖气的功率平滑地变，就没有一开一关的摆动和响声。
用 PI（比例加积分）：只按误差大小调时，误差为零暖气就关，可屋子一直在散热，所以室温会停在比设定值低一点的地方，靠这点误差让暖气开着（稳态误差）；积分作用把这一点消掉（**要记住**）。
代价是扰动来时室温会先掉一截再回来：图上黑线开窗后掉了约 1.2 °C，约 20 分钟才回到 22 °C；增益调大一些掉得少一些，但不能大到来回振荡。

**要记住**：抗扰：扰动来了，输出仍留在设定值附近；抗扰只管量到的室温，舒适还受开关式带来的摆动、量不到的湿度和冷墙影响；改进：换成连续调节的 PI 控制。

> [!success] 考场答案
> (i) 抗扰的含义、两个扰动和系统的响应：
> - **Disturbance rejection** means that the thermostat loop **keeps the room temperature at the setpoint despite disturbances**, i.e. inputs that the controller does not choose, such as the weather or the number of occupants.
> - **Example 1: a drop in the outdoor temperature** (or an open window) increases the heat loss.
> 	The temperature **falls**, the **error $e=r-y$** (setpoint $r$ minus measured temperature $y$) **becomes positive**, and the controller **increases the heating** until the temperature returns to the setpoint.
> - **Example 2: more occupants** (or direct sunlight) add heat.
> 	The temperature **rises**, the error becomes negative, and the controller **reduces or switches off the heating**.
> - The loop does not need to know the cause: any disturbance shows up as a **change in the measured temperature**, and **feedback** corrects it.
>
> (ii) 不满意的原因和一项改进：
> - Disturbance rejection only constrains the **measured air temperature**, not how comfortable the room feels or how the heater behaves.
> - Assuming **on–off control** (the question does not say which heater is used), the heater **switches on and off frequently**: the average temperature stays at the setpoint, but the temperature **swings around it**, and the occupants notice **noise and alternating hot and cool air**.
> - The sensor also **does not capture comfort**, such as humidity, cold walls and windows, and draughts.
> - **Improvement**: use **continuous (PI) control** that **modulates the heating power smoothly** instead of switching on and off, which removes the frequent switching and the temperature swings it causes; the **integral action** keeps the temperature at the setpoint, and the gains are tuned so that the room still **recovers quickly** after a disturbance.

> 讲义里的详细版：[[A-I 控制系统导论#4.1 扰动从哪里来|扰动从哪里来]]、[[A-I 控制系统导论#4.2 抗扰|抗扰]]、[[A-I 控制系统导论#4.4 把扰动的影响压得更小|把扰动的影响压得更小]]。

## A4 零极点、稳定性与设计建议

两份卷考过 3 问，共 14 分：画零极点图并判稳，给质量-弹簧-阻尼系统提设计建议，判断增益增大时系统稳不稳。

### 要用的知识

#### 零点、极点与稳定

**传递函数**（transfer function）$H(s)$ 是初始值为零时，输出的拉普拉斯变换（Laplace transform）除以输入的变换；系统能用常系数线性微分方程描述时，$H(s)$ 的分子、分母都是 $s$ 的多项式。
- 让分子等于零的 $s$，叫**零点**（zero）（**要记住**）。
- 让分母等于零的 $s$，叫**极点**（pole）（**要记住**）。

系统原来静止，敲它一下（单位冲激：时间极短、总量是 1），输出最后回到零，叫**稳定**（stable）。
每个极点 $p$ 在输出里带来一项 $e^{pt}$；一对共轭复数极点 $\sigma\pm j\omega$ 带来一项按 $e^{\sigma t}$ 变小或变大、同时以角频率 $\omega$ 振荡的正弦。

把极点画在平面上，横轴是实部，竖轴是虚部，这个平面叫 $s$ 平面。
极点在哪里，输出就是什么样子：
![[A-II 极点位置与冲激响应.png]]
图里每一行是一种位置，stable 是稳定，marginal 是临界，unstable 是不稳定。
左两列是一个实数极点（real pole），右两列是一对共轭复数极点（complex pair）；灰虚线是包络 $\pm e^{\sigma t}$，振荡被它夹着。
- 极点的实部小于零，在**左半平面**（left half-plane）：这一项越来越小。
- 实部等于零，在虚轴上：这一项不变小，也不变大。
- 实部大于零，在**右半平面**（right half-plane）：这一项越来越大。

所以**所有极点都在左半平面，系统才稳定**：敲一下以后，输出最后回到零（**要记住**）。
只要有一个极点在右半平面，就不稳定：不管它带来的是一直变大的 $e^{2t}$，还是越摆越大的振荡。
极点在虚轴上、而且不重复，叫**临界稳定**（marginally stable），不算稳定：极点是 0 时，那一项是一个不变的常数；极点是 $\pm j\omega$ 时，输出一直等幅地晃。
虚轴上的极点重复（同一个极点出现两次，分母里同一个因子出现两回）时，那一项是 $t\,e^{pt}$，越来越大，就是不稳定。
	例：$\dfrac{1}{s^{2}}$ 在 0 有两个极点，敲一下的输出是 $t$；$\dfrac{1}{(s^{2}+9)^{2}}$ 在 $j3$、$-j3$ 各有两个极点，输出里有 $t\cos3t$，越摆越大；$\dfrac{1}{s^{2}+9}$ 的 $\pm j3$ 各只有一个，不算重复。
零点只改变每一项前面的系数，不改变 $e^{pt}$ 本身，所以和稳不稳没有关系。
	例：$\dfrac{1}{(s+1)(s+2)}=\dfrac{1}{s+1}-\dfrac{1}{s+2}$，敲一下的输出是 $e^{-t}-e^{-2t}$；分子乘上 $s+3$（多一个零点 $-3$），$\dfrac{s+3}{(s+1)(s+2)}=\dfrac{2}{s+1}-\dfrac{1}{s+2}$，输出是 $2e^{-t}-e^{-2t}$：还是 $e^{-t}$、$e^{-2t}$ 这两项，只是 $e^{-t}$ 前面的系数从 1 变成 2。
零点碰巧和某个极点重合时，分子、分母里的这个因子约掉，那一项从这个输出里消失。

> [!example]- 为什么每个极点带来一项 e^(pt)（理解用，考场不写）
> **拉普拉斯变换**（Laplace transform）把随时间变的量 $y(t)$ 换成复数 $s$ 的函数 $Y(s)$，变换以后的量写成大写字母：
> $$
> Y(s)=\int_{0}^{\infty}y(t)\,e^{-st}\,\mathrm{d}t
> $$
> 由这个定义能推出三件事：
> - **求导变成乘 $s$**：$\dot{y}$ 的变换是 $sY(s)-y(0)$；初始值为零时就是 $sY(s)$。
> 	分部积分：$\displaystyle\int_{0}^{\infty}\dot{y}\,e^{-st}\,\mathrm{d}t=\Bigl[y\,e^{-st}\Bigr]_{0}^{\infty}+s\int_{0}^{\infty}y\,e^{-st}\,\mathrm{d}t=-y(0)+sY(s)$（$t\to\infty$ 时 $y\,e^{-st}\to0$）。
> - **单位冲激的变换是 1**：冲激只在 $t=0$ 那一瞬间有、总量是 1，积分只取到 $e^{-s\cdot0}=1$。
> - **$e^{pt}$ 的变换是 $\dfrac{1}{s-p}$**：$\displaystyle\int_{0}^{\infty}e^{pt}e^{-st}\,\mathrm{d}t=\int_{0}^{\infty}e^{-(s-p)t}\,\mathrm{d}t=\frac{1}{s-p}$（$s$ 的实部大于 $p$ 的实部时积分收敛）。
> 	反过来，$\dfrac{1}{s-p}$ 变回时间就是 $e^{pt}$。
>
> 常系数的线性微分方程，每一项都是常数乘输出或输入的某一阶导数。
> 系统能用这种方程描述时，传递函数是一个分式：
> - 初始值都取零，求 $n$ 次导就把"求导变成乘 $s$"连用 $n$ 次，变成乘 $s^{n}$；所以每一项变换以后都是常数乘 $s$ 的几次方，再乘 $Y$ 或 $X$。
> - 输出的各项合起来是"$s$ 的多项式乘 $Y$"，输入的各项合起来是"$s$ 的多项式乘 $X$"。
> - 两边相除，$H(s)=\dfrac{Y}{X}$ 的分子、分母都是 $s$ 的多项式。
>
> 敲一下的输出，变换以后正好是 $H(s)$：传递函数的定义倒过来用，输出的变换等于 $H(s)$ 乘输入的变换，而冲激的变换是 1。
> 把 $H(s)$ 拆成**部分分式**（partial fractions，几个简单的分式相加）：分子的次数比分母低、极点不重复时，每个极点 $p$ 对应一项 $\dfrac{A}{s-p}$，$A$ 是一个常数。
> 	例如 $\dfrac{1}{(s+1)(s+2)}=\dfrac{1}{s+1}-\dfrac{1}{s+2}$：右边通分，$\dfrac{(s+2)-(s+1)}{(s+1)(s+2)}=\dfrac{1}{(s+1)(s+2)}$，回到左边。
> 	极点重复时，还会多出 $\dfrac{A}{(s-p)^{2}}$ 这样的项，它变回时间是 $t\,e^{pt}$（分部积分可得 $\int_{0}^{\infty}t\,e^{pt}e^{-st}\,\mathrm{d}t=\dfrac{1}{(s-p)^{2}}$）。
> 	$p$ 的实部小于零时，$e^{pt}$ 变小得比 $t$ 变大得快，这一项最后仍是零；$p$ 的实部等于零时，$e^{pt}$ 不变小，乘上 $t$ 就越来越大。
> $\dfrac{1}{s-p}$ 变回时间是 $e^{pt}$，所以输出里有一项 $A\,e^{pt}$：
> - 极点是 $-2$，就有一项 $e^{-2t}$，很快变成零。
> - 极点是 $2$，就有一项 $e^{2t}$，越来越大。
> - 极点是一对共轭复数 $\sigma\pm j\omega$：两个极点各出一项，$e^{(\sigma+j\omega)t}=e^{\sigma t}e^{j\omega t}$，而 $e^{j\omega t}=\cos\omega t+j\sin\omega t$。
> 	$H(s)$ 的系数都是实数，所以两项的系数也互为共轭，相加以后虚部抵消。
> 	剩下 $e^{\sigma t}$ 乘 $\cos\omega t$ 和 $\sin\omega t$ 的组合，这个组合仍是一个角频率为 $\omega$ 的正弦。
> 	$\omega$ 是**角频率**（angular frequency），每秒转过的弧度；每秒振荡 $\dfrac{\omega}{2\pi}$ 次。
> 	所以输出按 $e^{\sigma t}$ 变小或变大，同时来回振荡。

#### 二阶系统：自然频率与阻尼比

质量块 $m$ 用弹簧（弹簧常数 $k$）和阻尼器（阻尼系数 $b$）连着，外力 $u$ 推它，位移 $y$ 从平衡位置量起、向下为正（2023 卷 Figure Q3）：
![[真题 2023 卷 Figure Q3.png|220]]
运动方程是 $m\ddot{y}+b\dot{y}+ky=u$，传递函数是
$$
G(s)=\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
$$

分母是 $s$ 的二次式，叫二阶系统。
分母除以 $m$ 得 $s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$，和统一的样子 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$ 逐项对照：$\omega_n^{2}=\dfrac{k}{m}$，$2\zeta\omega_n=\dfrac{b}{m}$，解出：
- $\omega_n=\sqrt{\dfrac{k}{m}}$，叫**无阻尼自然频率**（undamped natural frequency），管快慢：$\omega_n$ 越大，响应越快（**要记住**）。
- $\zeta=\dfrac{b}{2\sqrt{mk}}$，叫**阻尼比**（damping ratio），管**超调**（overshoot）：$\zeta$ 越小，冲过头越多（**要记住**）。
	超调是推力突然加上、以后不变（阶跃输入）时，输出冲过终值（最后停下来的值）的部分，常用占终值的百分比表示。

$0<\zeta<1$ 时，两个极点是 $-\zeta\omega_n\pm j\,\omega_n\sqrt{1-\zeta^{2}}$，超调是
$$
M_p=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}
$$
- 常取 $\zeta\approx0.7$，超调是 4.6 %；$\zeta$ 再大，超调更小，但阻尼器拖得更用力、上升变慢（$\omega_n=5$ 时升到终值的 90 %：$\zeta=0.7$ 约 0.53 s，$\zeta=1$ 约 0.78 s），所以 0.7 是升得快和冲得少之间的折中。
- $\zeta\ge1$ 时两个极点都是实数，不再振荡。
- 弹簧变硬（$k$ 变成 4 倍）：$\omega_n$ 加倍，升得更快；$\zeta$ 减半，超调变大。
	例：$m=1$、$b=7$、$k=25$ 时 $\omega_n=\sqrt{25}=5$，$\zeta=\dfrac{7}{2\sqrt{25}}=0.7$；$k$ 变成 100：$\omega_n=10$，$\zeta=\dfrac{7}{2\sqrt{100}}=0.35$，超调升到 31 %。
	下图黑线是 $k=25$，蓝线是 $k=100$；左图是极点，虚线圆的半径就是 $\omega_n$，两对极点的实部都是 $-\zeta\omega_n=-3.5$（$5\times0.7=10\times0.35=3.5$）；右图是阶跃输入时的输出（除以终值），$t_p$ 是到达第一个峰的时间，$t_s$ 是进入终值 ±2 % 的绿色带、不再出来的时间：
	![[A-II 二阶极点与阶跃响应.png]]

> [!example]- 两个参数的公式怎样来，超调公式怎样来（理解用，考场不写）
> Figure Q3 里质量块竖着挂，质量记作 $m$，离开平衡位置的距离记作 $y$（向下为正）。
> 	质量块还受重力。在平衡位置，弹簧已经伸长了一段，拉力正好托住重力；$y$ 从平衡位置量起，重力和这一段伸长的拉力就抵消了。
> 除此以外，它受三个力：
> - 外力 $u$ 向下推。
> - 弹簧往回拉，拉力是 $ky$（胡克定律：拉力和伸长成正比）。
> 	$k$ 是弹簧有多硬。
> - 阻尼器往回顶，力是 $b\dot{y}$（$\dot{y}$ 是速度，字母上一个点表示求一次导）。
> 	$b$ 是阻尼系数。
> 	阻尼器像装满油的打气筒，动得越快，往回顶得越用力。
>
> 质量乘加速度等于合力，$m\ddot{y}=u-ky-b\dot{y}$（$\ddot{y}$ 是加速度，两个点表示求两次导），移项得 $m\ddot{y}+b\dot{y}+ky=u$。
>
> 求传递函数，两边做拉普拉斯变换。
> 初始位置和速度都是零时，每求一次导换成乘一个 $s$：$ms^{2}Y+bsY+kY=U$。
> 提出 $Y$，$(ms^{2}+bs+k)\,Y=U$：
> $$
> G(s)=\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
> $$
>
> 分母是 $s$ 的二次式，这样的系统叫二阶系统。
> 分母各项系数都是正数时，二阶系统的分母都能写成统一的样子 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$，用两个参数 $\zeta$、$\omega_n$ 描述。
> 质量块的分母 $ms^{2}+bs+k$ 先除以 $m$（分子也除以 $m$，极点不变），得 $s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$，和统一的样子逐项对照：
> - $\omega_n^{2}=\dfrac{k}{m}$，所以 $\omega_n=\sqrt{\dfrac{k}{m}}$。
> - $2\zeta\omega_n=\dfrac{b}{m}$，所以 $\zeta=\dfrac{b}{2m\omega_n}=\dfrac{b}{2m\sqrt{k/m}}=\dfrac{b}{2\sqrt{mk}}$（因为 $m\sqrt{k/m}=\sqrt{mk}$）。
>
> 两个参数各管一件事。
> 用求根公式解 $s^{2}+2\zeta\omega_ns+\omega_n^{2}=0$：
> $$
> s=\frac{-2\zeta\omega_n\pm\sqrt{4\zeta^{2}\omega_n^{2}-4\omega_n^{2}}}{2}=-\zeta\omega_n\pm\omega_n\sqrt{\zeta^{2}-1}
> $$
> 	根号里提出 $4\omega_n^{2}$：$\sqrt{4\omega_n^{2}(\zeta^{2}-1)}=2\omega_n\sqrt{\zeta^{2}-1}$，和前面的 $-2\zeta\omega_n$ 一起除以 2，就是等号右边。
> $0<\zeta<1$ 时根号里是负数，两个极点是一对共轭复数，$s=-\zeta\omega_n\pm j\,\omega_n\sqrt{1-\zeta^{2}}$：
>
> - $\omega_n$ 是**无阻尼自然频率**（undamped natural frequency），管快慢。
> 	极点到原点的距离是 $\sqrt{(\zeta\omega_n)^{2}+\omega_n^{2}(1-\zeta^{2})}=\sqrt{\zeta^{2}\omega_n^{2}+\omega_n^{2}-\zeta^{2}\omega_n^{2}}=\omega_n$。
> 	$\zeta$ 不变时，$\omega_n$ 越大，极点的实部、虚部按同一比例变大，衰减和振荡都越快。
> 	叫"无阻尼"，是因为 $\zeta=0$（没有阻尼）时极点是 $\pm j\omega_n$，系统按角频率 $\omega_n$ 一直振荡。
> - $\zeta$ 是**阻尼比**（damping ratio），管冲过头多少。
> 	$\omega_n$ 不变时，$\zeta$ 越小，实部 $-\zeta\omega_n$ 的绝对值越小，虚部越大，振荡得多、衰减得慢，冲过头越多。
>
> 冲过头多少可以算出来。
> 阶跃响应的振荡部分是 $e^{-\zeta\omega_nt}$ 乘一个正弦，正弦的角频率是极点的虚部 $\omega_n\sqrt{1-\zeta^{2}}$。
> 从 0 开始，过半个周期，即 $t_p=\dfrac{\pi}{\omega_n\sqrt{1-\zeta^{2}}}$，输出到达第一个峰。
> 第一个峰冲过终值的比例记作 $M_p$。
> 它正好等于 $e^{-\zeta\omega_nt}$ 在 $t_p$ 这一刻的值。
> 把 $t_p$ 代进指数，$\omega_n$ 约掉：$\zeta\omega_n\cdot\dfrac{\pi}{\omega_n\sqrt{1-\zeta^{2}}}=\dfrac{\pi\zeta}{\sqrt{1-\zeta^{2}}}$，所以
> $$
> M_p=e^{-\zeta\omega_nt_p}=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}\qquad(0<\zeta<1)
> $$
>
> > [!example]- 为什么峰在半个周期处，峰值又正好是 e 的这一次方
> > 1. 把终值当作 1：用统一的样子 $H(s)=\dfrac{\omega_n^{2}}{s^{2}+2\zeta\omega_ns+\omega_n^{2}}$，对应的方程是 $\ddot{y}+2\zeta\omega_n\dot{y}+\omega_n^{2}y=\omega_n^{2}u$。阶跃输入 $u=1$，停稳以后 $\dot{y}$、$\ddot{y}$ 都是零，只剩 $\omega_n^{2}y=\omega_n^{2}$，终值 $y=1$。
> > 2. 记 $a=\zeta\omega_n$，$\omega_d=\omega_n\sqrt{1-\zeta^{2}}$。$a^{2}+\omega_d^{2}=\zeta^{2}\omega_n^{2}+\omega_n^{2}-\zeta^{2}\omega_n^{2}=\omega_n^{2}$，所以 $(s+a)^{2}+\omega_d^{2}=s^{2}+2as+a^{2}+\omega_d^{2}=s^{2}+2\zeta\omega_ns+\omega_n^{2}$，分母可以写成 $(s+a)^{2}+\omega_d^{2}$。
> > 3. 要用两个变换，都由 $e^{pt}$ 的变换 $\dfrac{1}{s-p}$ 取 $p=-a\pm j\omega_d$ 得到（用到 $e^{j\theta}+e^{-j\theta}=2\cos\theta$，$e^{j\theta}-e^{-j\theta}=2j\sin\theta$）：
> > 	两项相加再除以 2，$e^{-at}\cos\omega_dt$ 的变换是 $\dfrac{1}{2}\Bigl(\dfrac{1}{s+a-j\omega_d}+\dfrac{1}{s+a+j\omega_d}\Bigr)=\dfrac{s+a}{(s+a)^{2}+\omega_d^{2}}$。
> > 	两项相减再除以 $2j$，$e^{-at}\sin\omega_dt$ 的变换是 $\dfrac{1}{2j}\Bigl(\dfrac{1}{s+a-j\omega_d}-\dfrac{1}{s+a+j\omega_d}\Bigr)=\dfrac{\omega_d}{(s+a)^{2}+\omega_d^{2}}$。
> > 4. 阶跃输入是常数 1，即 $e^{pt}$ 取 $p=0$，变换是 $\dfrac{1}{s}$；输出 $Y=\dfrac{\omega_n^{2}}{s\,[(s+a)^{2}+\omega_d^{2}]}$。拆成部分分式：
> > 	$Y=\dfrac{1}{s}-\dfrac{s+2a}{(s+a)^{2}+\omega_d^{2}}=\dfrac{1}{s}-\dfrac{s+a}{(s+a)^{2}+\omega_d^{2}}-\dfrac{a}{\omega_d}\cdot\dfrac{\omega_d}{(s+a)^{2}+\omega_d^{2}}$。
> > 5. 按第 3 步变回时间：$y(t)=1-e^{-at}\Bigl(\cos\omega_dt+\dfrac{a}{\omega_d}\sin\omega_dt\Bigr)$。
> > 6. 求导找峰：$\dot{y}=e^{-at}\Bigl(a\cos\omega_dt+\dfrac{a^{2}}{\omega_d}\sin\omega_dt+\omega_d\sin\omega_dt-a\cos\omega_dt\Bigr)=\dfrac{\omega_n^{2}}{\omega_d}e^{-at}\sin\omega_dt$。
> > 	$0<t<\dfrac{\pi}{\omega_d}$ 时 $\dot{y}>0$，输出一直上升；过了 $\dfrac{\pi}{\omega_d}$，$\dot{y}<0$，开始下降。所以第一个峰在 $t_p=\dfrac{\pi}{\omega_d}$，正好是半个周期。
> > 7. 代入 $t_p$：$\cos\pi=-1$，$\sin\pi=0$，$y(t_p)=1+e^{-at_p}$，冲过终值 1 的比例就是 $e^{-at_p}=e^{-\zeta\omega_nt_p}$。
>
> 常取 $\zeta\approx0.7$：$\sqrt{1-0.49}=0.714$，指数是 $-\pi\times0.7/0.714=-3.08$，$e^{-3.08}=0.046$，超调是终值的 4.6 %。
> 超调已经很小，上升又不太慢，是"升得快"和"冲得少"之间的折中。
> $\zeta\ge1$ 时，根号里的 $\zeta^{2}-1\ge0$，两个极点都是实数，响应里没有正弦，不再振荡。
>
> $k$ 变成 4 倍，$\sqrt{4}=2$，所以 $\omega_n=\sqrt{k/m}$ 加倍，升得更快；可是 $\zeta=\dfrac{b}{2\sqrt{mk}}$ 变成一半，降到 0.35。
> 代进 $M_p=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}$：$\sqrt{1-0.35^{2}}=0.937$，指数是 $-\pi\times0.35/0.937=-1.17$，$e^{-1.17}=0.31$，冲过头 31 %。

### 2023 卷 Q1(c)：画零极点图并判稳（6 分）

> Draw the pole-zero diagram for the following transfer function.
> Also, determine the stability of the system. [6]
> $$H(s)=\frac{(s+1)(s+3)}{(s+2)(s^2+2s+2)}$$

题目要两样：**零极点图**（pole-zero diagram：实轴、虚轴带刻度，零点画 ○，极点画 ×），和系统**稳不稳**加理由（**要记住**）。

**第 1 步，求零点。** 分子等于零：$(s+1)(s+3)=0$，零点是 $-1$ 和 $-3$。

**第 2 步，求极点。** 分母等于零，分两个因子看：
- $s+2=0$，得 $s=-2$。
- $s^{2}+2s+2=0$，配方：$s^{2}+2s+2=(s^{2}+2s+1)+1=(s+1)^{2}+1$。
	所以 $(s+1)^{2}=-1$，开方得 $s+1=\pm j$，$s=-1\pm j$。

**第 3 步，画图。** 横轴是实轴，竖轴是虚轴，都标上刻度。
零点画 ○，极点画 ×，复数极点上下对称：
![[A-II 2023 卷 Q1c 零极点图.png|560]]
图里 LHP、RHP 是左、右半平面（left / right half-plane）的缩写。

**第 4 步，判稳。** 判据是所有极点都在左半平面（实部小于零）才稳定（**要记住**）。
三个极点的实部是 $-2$、$-1$、$-1$，都小于零，都在左半平面，所以稳定。
零点不影响稳不稳：零点只改变每一项的系数，不改变 $e^{pt}$。
结论里写出每个极点的实部。

**要记住**：分子为零得零点，分母为零得极点；○ 是零点，× 是极点；极点的实部全小于零才稳定。

> [!success] 考场答案
> - **Zeros** (roots of the numerator): $s=-1$ and $s=-3$.
> - **Poles** (roots of the denominator): $s=-2$ and $s=-1\pm j$, from $s^{2}+2s+2=(s+1)^{2}+1=0$.
> - **Pole-zero diagram** (real and imaginary axes with a scale): **zeros ○** at $-1$ and $-3$ on the real axis, **poles ×** at $-2$ on the real axis and at $-1\pm j$.
> ![[A-II 2023 卷 Q1c 零极点图.png|400]]
> - **All poles lie in the left half of the $s$-plane** (real parts $-2$, $-1$, $-1$), so the system is **stable**; the zeros do not affect stability.

### 2023 卷 Q3(d)：质量-弹簧-阻尼系统的设计建议（3 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (d) Provide recommendations for designing the system shown in Figure Q3 with desired stability and response characteristics. [3]

卷面上的 Figure Q3：
![[真题 2023 卷 Figure Q3.png|220]]

题目要**设计建议**（recommendations），让系统**稳定**、**响应好**（desired stability and response characteristics）。
翻译过来就是：$m$、$b$、$k$ 怎样取，极点才在左半平面（稳定），$\omega_n$、$\zeta$ 才合适（快、冲得少）；写三条建议，一条管稳定，两条管响应的快慢和超调。
(c) 在 [[题目 C 状态空间#2023 卷 Q3(c)：质量-弹簧-阻尼系统的传递函数（7 分）|题目 C 的 C3]] 里求出传递函数 $G(s)=\dfrac{1}{ms^{2}+bs+k}$；对照 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$，$\omega_n=\sqrt{k/m}$，$\zeta=\dfrac{b}{2\sqrt{mk}}$。

**三条建议：**
1. **稳定**：$m$、$b$、$k$ 都取正数，两个极点就都在左半平面。
	理由：分母除以 $m$ 后是 $s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$，两根之和是 $-\dfrac{b}{m}<0$，之积是 $\dfrac{k}{m}>0$（根与系数的关系）；两根是共轭复数时，实部是和的一半，为负；两根是实数时，积为正说明同号，和为负说明都是负数。
	阻尼不能没有：$b=0$ 时极点是 $\pm j\sqrt{k/m}$，在虚轴上，质量块一直晃。
2. **快慢**：$\omega_n=\sqrt{k/m}$ 管快慢，弹簧硬一点、质量轻一点，响应就快（**要记住**）。
3. **超调**：$\zeta$ 管冲过头多少，取 $\zeta\approx0.7$（超调约 4.6 %）。
	弹簧变硬时 $\zeta=\dfrac{b}{2\sqrt{mk}}$ 变小、冲得更高，所以 $b$ 要跟着 $\sqrt{k}$ 加大（**要记住**）。

**要记住**：$\omega_n=\sqrt{k/m}$（管快慢），$\zeta=\dfrac{b}{2\sqrt{mk}}$（管超调）；加硬弹簧 $\zeta$ 变小，阻尼要一起加。

> [!success] 考场答案
> - **Stability**: $G(s)=\dfrac{1}{ms^{2}+bs+k}$ has both poles in the **left half-plane** when $m$, $b$ and $k$ are all positive; **damping must be included** ($b>0$), otherwise the mass oscillates without decay.
> - **Speed**: the natural frequency $\omega_n=\sqrt{k/m}$, so a **stiffer spring or a lighter mass** gives a faster response.
> - **Overshoot**: the damping ratio $\zeta=\dfrac{b}{2\sqrt{mk}}$; choose $b$ for **$\zeta\approx0.7$** (about 5 % overshoot), and **increase $b$ with $\sqrt{k}$** when the spring is made stiffer.

### 2025 卷 Q3(b)(iii)：增益 k 从 0 增到 10 时的稳定性（5 分）

> (b) Given the tuneable control system shown in Figure 3b,
> (iii) Comment on the stability of the system for tuneable control system as the control gain $k$ is increased from 0 to 10. [5]

Figure 3b 的方框图：
![[A-II 2025 卷 Q3b 方框图.png]]

前两问在题目 C 里做：[[题目 C 状态空间#2025 卷 Q3(b)(i)：k = 2 时的状态方程（5 分）|(i) 写 k = 2 时的状态方程]]，[[题目 C 状态空间#2025 卷 Q3(b)(ii)：k = 2 时的传递函数（5 分）|(ii) 由状态方程求传递函数]]；这里直接用结果：
- (i)（$k$ 先保留字母，不代入 2）$\dot{x}_1=-3x_1-x_2+u$，$\dot{x}_2=x_1+2x_2$，$y=x_1+k\,x_2$，所以 $A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix}$，$B=\begin{bmatrix}1\\0\end{bmatrix}$（$u$ 只进 $\dot{x}_1$），$C=\begin{bmatrix}1&k\end{bmatrix}$，$D=0$。
- (ii) $sI-A=\begin{bmatrix}s+3&1\\-1&s-2\end{bmatrix}$，$\det(sI-A)=(s+3)(s-2)-(1)(-1)=s^{2}+s-5$；伴随矩阵是对角线上两个数对调、另两个数变号（下图），再除以行列式：
	![[答案 C 二阶行列式与伴随矩阵.png]]
	$(sI-A)^{-1}B=\dfrac{1}{s^{2}+s-5}\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}\begin{bmatrix}1\\0\end{bmatrix}=\dfrac{1}{s^{2}+s-5}\begin{bmatrix}s-2\\1\end{bmatrix}$，再用 $C=\begin{bmatrix}1&k\end{bmatrix}$ 去乘，得 $\dfrac{Y}{U}=\dfrac{(s-2)+k\cdot1}{s^{2}+s-5}=\dfrac{s+k-2}{s^{2}+s-5}$（$k=2$ 时就是 $\dfrac{s}{s^{2}+s-5}$）。

题目问 **$k$ 从 0 调到 10 的过程中系统稳不稳**（comment on the stability）。稳不稳只看极点（极点全在左半平面才稳定，见[[#零点、极点与稳定|零点、极点与稳定]]），所以要答两件事：极点随不随 $k$ 变；极点在哪里。

**第 1 步，极点和 $k$ 无关。** 状态方程 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$、$y=C\mathbf{x}$ 里，$A$ 管两个状态怎样互相推动，$C$ 只管输出怎样从状态读出来；传递函数的分母是 $\det(sI-A)$（[[题目 C 状态空间#2025 卷 Q3(b)(ii)：k = 2 时的传递函数（5 分）|题目 C 的 2025 卷 Q3(b)(ii)]]），极点是它的根。
增益只在 $C$ 里、不在 $A$ 里，就不进分母 $\det(sI-A)$，不改变极点（**要记住**）。
这里 $k$ 只在 $C$ 里，分母 $s^{2}+s-5$ 里没有 $k$。
	$k$ 只出现在分子里，只移动零点 $s=2-k$：$k$ 从 0 到 10，零点从 2 移到 $-8$。
	图上看：$k$ 接在那一圈负反馈的外面，信号过了 $k$ 就去输出，不再绕回来。
	(ii) 没做出来也能直接由图算分母：下图橙框里是这一圈负反馈，从 $u$ 到 $x_1$；$k$ 那一路在框外：
	![[A-II 2025 卷 Q3b 化简 1.png]]
	去的路上是 $G=\dfrac{1}{s+3}$，回来的路上是 $H=\dfrac{1}{s-2}$，所以 $\dfrac{X_1}{U}=\dfrac{G}{1+GH}$（[[#方框图化简的三条规则|方框图化简的三条规则]]），分子、分母同乘 $(s+3)(s-2)$ 得 $\dfrac{s-2}{s^{2}+s-5}$。
	$k$ 那一路：$Y=X_1+k\,X_2$，$X_2=\dfrac{X_1}{s-2}$，所以 $\dfrac{Y}{X_1}=\dfrac{s-2+k}{s-2}$；两段串起来（下图），$\dfrac{Y}{U}=\dfrac{s-2}{s^{2}+s-5}\cdot\dfrac{s-2+k}{s-2}=\dfrac{s+k-2}{s^{2}+s-5}$，分母还是 $s^{2}+s-5$：
	![[A-II 2025 卷 Q3b 化简 3.png]]

**第 2 步，求极点。** $s^{2}+s-5=0$，$s=\dfrac{-1\pm\sqrt{1+20}}{2}=\dfrac{-1\pm4.58}{2}$，即 $1.79$ 和 $-2.79$。

**第 3 步，结论。** 极点 1.79 在右半平面，而且 $k$ 动不了它：$k$ 从 0 到 10，系统一直不稳定。

**$k\approx0.21$ 时输出里看不出不稳定，系统仍然不稳定。**
$k=\dfrac{5-\sqrt{21}}{2}\approx0.21$ 时，零点 $2-k$ 正好等于极点 1.79，$\dfrac{Y}{U}$ 约成 $\dfrac{1}{s+2.79}$，看上去稳定。
可是两个状态里仍有 1.79 这个极点：由图，$X_1=\dfrac{U-X_2}{s+3}$、$X_2=\dfrac{X_1}{s-2}$，联立解得 $X_1=\dfrac{s-2}{s^{2}+s-5}U$、$X_2=\dfrac{1}{s^{2}+s-5}U$。
$e^{1.79t}$ 在方框里面一直变大，只是在 $y$ 里抵消了，叫**内部不稳定**（internally unstable）。

**要记住**：只在 $C$ 里的增益只改变零点，不改变极点，所以不改变稳不稳。

> [!success] 考场答案
> - From (i), $A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix}$ does **not depend on $k$**; $k$ appears only in $C=\begin{bmatrix}1&k\end{bmatrix}$, so $\dfrac{Y}{U}=\dfrac{s+k-2}{s^{2}+s-5}$.
> - The poles are the roots of $\det(sI-A)=s^{2}+s-5=0$: $s=\dfrac{-1\pm\sqrt{21}}{2}$, i.e. $1.79$ and $-2.79$, **the same for every $k$**.
> - One pole is in the **right half-plane**, so the system is **unstable for all $k$ from 0 to 10**: $k$ lies outside the feedback loop and only moves the **zero** $s=2-k$ (from 2 to $-8$), so it cannot stabilise the system.
> 	At $k\approx0.21$ the zero $2-k$ cancels the pole 1.79 in $Y/U$, but the states still contain $e^{1.79t}$: the system is still **internally unstable**.

## A5 控制目标、跟踪、调节器与伺服系统

两份卷考过 3 问，共 10 分，都是用自己的话说清概念，再配一个例子。

### 要用的知识

#### 四条要求；调节器与伺服系统

控制系统做得好不好，看四条，英文说法答题时可以直接用：
- **稳定性**（stability）：敲一下以后输出最后回到零，也就是所有极点都在左半平面。
	The system must be **stable at all times**.
- **跟踪**（tracking）：输出跟着参考输入走，参考输入就是设定值。
	The output must **follow the reference input** as closely as possible.
- **抗扰**（disturbance rejection）：扰动来了，输出也偏得很少。
	The output must be **as insensitive as possible to disturbances**.
- **鲁棒性**（robustness）：模型（描述系统的方程或传递函数）不完全准、系统用久了有变化，前三条仍然成立。
	These goals must **still be met when the model is not completely accurate**.

按参考输入变不变，控制系统分成两类（**要记住**）：

| | **调节器**（regulator） | **伺服系统**（servo system） |
| --- | --- | --- |
| 参考输入 | 固定不变，或者很少改 | 一直在变 |
| 主要任务 | 抗扰：扰动来了，输出还留在原来的值上 | 跟踪：参考输入变到哪里，输出就跟到哪里 |
| 例子 | 恒温器，设定温度一直是 22 °C | 雷达天线，一直对准飞行中的飞机 |

### 2022 卷 Q1(d)：调节器与伺服系统（4 分）

> Describe the key difference between regulators and servo systems, giving an example for each. [4]

题目要两样：调节器和伺服系统的**关键区别**（key difference），再**各举一个例子**（an example for each）。
区别就一句话：参考输入变不变。由它带出各自的主要任务：参考不变的主要是抗扰，一直变的主要是跟踪（**要记住**）。
例子挑任务单一的，并在例子里点明参考输入变不变。

**要记住**：参考输入不变：调节器（regulator），主要任务是抗扰；参考输入一直变：伺服系统（servo），主要任务是跟踪。

> [!success] 考场答案
> - **Regulator**: the **reference input is constant** (or rarely changed); its main task is **disturbance rejection**, keeping the output at the set value.
> - **Servo system**: the **reference input changes with time**; its main task is **tracking**, making the output follow the reference.
> - **Regulator example**: a **room thermostat** holding the temperature at a fixed set value although a window is opened.
> - **Servo example**: a **radar antenna** that keeps pointing at a **moving aircraft**.

### 2024 卷 Q1(b)：自适应巡航的控制目标与跟踪（6 分）

> In modern vehicles equipped with adaptive cruise control, the system automatically adjusts the car's speed to maintain a safe following distance from the vehicle ahead.
> (i) Identify the control objective in this system and explain how the system achieves this objective using feedback control. [3]
> (ii) Describe how the concept of "tracking" applies to this system, and provide an example of how the system might respond if the vehicle in front suddenly slows down. [3]

(i) 问**控制目标**是什么、**反馈怎样实现它**；(ii) 问**跟踪**在这个系统里指什么，再举**前车突然减速**时系统怎样反应的例子。
回路画出来是这样：
![[答案 A 自适应巡航.png]]
输出是实际车距，雷达测量，参考输入是安全车距。
前车速度（红色箭头）不归本车控制，却会改变车距，对车距来说是扰动。

#### (i) 控制目标，以及反馈怎样实现它

控制目标写目的、不写手段：题干里写了 adjusts the car's speed to maintain a safe following distance，目的是**保持安全车距**，调车速只是手段。
先写目标，再按闭环的顺序走一圈：测量 → 和参考比较得误差 → 控制器给命令 → 执行器改变输出 → 再测量（**要记住**）。
在这辆车上就是：雷达量实际距离 → 和安全距离比较得误差 → 控制器给油门或刹车命令 → 车速变，距离跟着变 → 再量。
距离太小就减速，太大就加速。

#### (ii) 跟踪，以及前车突然减速时怎样反应

跟踪就是输出一直贴住参考输入，要点出"要跟的东西在变"（**要记住**）：前车速度一直在变，本车车速得跟着它变，车距才能保持在安全值上。
	从车距回路看，前车速度是扰动；把本车车速当成要控制的量，前车速度就是它要跟的参考。
	安全车距一般还随车速增大，所以参考输入本身也在变。
例子按因果先后写成一条链：前车减速 → 距离变小 → 雷达量到 → 减油门或刹车 → 本车减速 → 距离回到安全值，之后按前车的新速度走。
	例：下图上面橙线是前车车速，$t=4$ s 起 2 s 内从 25 m/s 减到 15 m/s；蓝线是本车车速，晚一点、平滑地也降到 15 m/s，中间短暂低于 15 m/s，把拉近的车距让出来。
	下面绿线是车距：前车一减速就变小，最小约 33 m；本车减速以后，车距又回到安全车距 40 m：
	![[答案 A 2024 卷 Q1b 前车减速时的跟踪.png]]

**要记住**：反馈按闭环的顺序走一圈：测量 → 和参考比较得误差 → 控制器给命令 → 执行器改变输出 → 再测量；跟踪：输出一直贴住变化的参考输入。

> [!success] 考场答案
> (i)
> - **Control objective**: keep a **safe following distance** from the vehicle ahead; the desired distance is the reference input and the actual distance is the output.
> - A **radar sensor measures the actual distance**; the controller **compares it with the desired distance** and uses the **error** to command the **throttle or brakes**.
> - The speed changes, the distance changes and is measured again, so the loop **keeps correcting the error**: too close, slow down; too far, speed up.
>
> (ii)
> - **Tracking** means the output **follows a changing reference**: the car's speed must **track the speed of the vehicle ahead**, so that the actual distance follows the desired distance (which also grows with speed).
> - **Example**: the vehicle in front slows down, the **radar measures the gap shrinking**, the controller **reduces the throttle or brakes**, and the car **decelerates until the gap returns to the safe distance**, then follows at the new speed.

> 讲义里的详细版：[[A-II 系统响应与稳定性#1.2 调节器与伺服系统|调节器与伺服系统]]、[[A-II 系统响应与稳定性#1.3 例：自适应巡航|例：自适应巡航]]。

## A6 频率响应

2024 卷考过 1 问，6 分：求 LRC 电路（电感 $L$、电阻 $R$、电容 $C$ 串联）频率响应的幅值和相位。

### 要用的知识

#### 频率响应

给一个线性时不变（[[#LTI 系统与卷积|LTI]]）、稳定（极点都在左半平面）的系统送一个正弦输入，等它平稳下来，输出也是同样频率的正弦。
输出和输入只有两处不同：振幅变了，时间上错开了一点：
![[A-II 正弦输入的稳态输出.png]]
图里的系统是 $H(s)=\dfrac{1}{s+1}$；左边灰线是输入，彩色线是输出。
- 上面一幅输入的角频率是 1 rad/s，一个周期是 $\dfrac{2\pi}{1}=6.28$ s；输出小一点、晚一点。
- 下面一幅是 10 rad/s，一个周期是 $\dfrac{2\pi}{10}=0.628$ s（看横轴的刻度）；输出更小，晚的时间占一个周期的比例也更大。

两处不同各用一个数表示：
- 输出的振幅是输入的几倍，叫**幅值**（magnitude）。
- 输出比输入超前多少度，叫**相位**（phase）：错开的时间除以周期，再乘 $360^{\circ}$；输出落后时，相位是负的。
	图里两幅的输出都落后，相位是 $-45^{\circ}$ 和 $-84.3^{\circ}$。
	例：系统 $\dfrac{1}{s+1}$、$\omega=1$ rad/s：周期 $\dfrac{2\pi}{1}=6.28$ s，输出晚 0.785 s（八分之一个周期），$\dfrac{0.785}{6.28}\times360^{\circ}=45^{\circ}$，输出落后，相位是 $-45^{\circ}$。

两个数都随角频率变化，怎样变化就叫**频率响应**（frequency response）。
图右边两幅画的就是它：横轴是角频率 $\omega$（对数刻度，每一大格大 10 倍），上面是幅值，下面是相位。

#### 求频率响应：s 换成 jω

求法只有一句话：**把传递函数里的 $s$ 换成 $j\omega$**，得到一个复数 $H(j\omega)$；它的模（把复数画成平面上的点，到原点的距离）就是幅值，它的角（从正实轴转到这个点的角度）就是相位（**要记住**）。
$j$ 是虚数单位（$j^{2}=-1$），$\omega$ 是输入正弦的角频率（rad/s）。

> [!example]- 为什么把 s 换成 jω 就得到幅值和相位
> **第 1 步，用 $e^{j\omega t}$ 代替正弦。** 欧拉公式 $e^{j\omega t}=\cos\omega t+j\sin\omega t$（[[#零点、极点与稳定|零点、极点与稳定]]讲复数极点时用过；那里的 $\omega$ 是极点的虚部，这里的 $\omega$ 是输入正弦的角频率），$\cos\omega t$ 是 $e^{j\omega t}$ 的实部。
> 系统是线性的：输入 $\cos\omega t+j\sin\omega t$ 的输出，等于 $\cos\omega t$ 的输出加上 $j$ 乘 $\sin\omega t$ 的输出（卷积 $y=\int x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$ 里的倍数 $j$ 也能提出来）。
> 冲激响应 $h(t)$ 是实数，这两个输出都是实数，所以 $\cos\omega t$ 的输出就是总输出的实部：先算输入 $e^{j\omega t}$ 的输出，最后取实部就行。
>
> **第 2 步，输入 $e^{st}$ 时，输出是 $H(s)\,e^{st}$。** 卷积是 $y(t)=\int x(\tau)\,h(t-\tau)\,\mathrm{d}\tau$。
> 把积分变量换成 $\tau'=t-\tau$：$\mathrm{d}\tau=-\mathrm{d}\tau'$，上下限跟着对调，负号和对调抵消。
> 敲之前系统不动，$h$ 在负的时刻是零，所以从 0 积起，得 $y(t)=\int_{0}^{\infty}h(\tau')\,x(t-\tau')\,\mathrm{d}\tau'$。
> 代入 $x(t-\tau')=e^{s(t-\tau')}=e^{st}e^{-s\tau'}$；$e^{st}$ 和积分变量无关，提到外面：
> $$
> y(t)=e^{st}\int_{0}^{\infty}h(\tau')\,e^{-s\tau'}\,\mathrm{d}\tau'=H(s)\,e^{st}
> $$
> 后一个积分正是冲激响应的拉普拉斯变换（拉普拉斯变换的定义 $Y(s)=\int_{0}^{\infty}y(t)\,e^{-st}\,\mathrm{d}t$）；冲激的变换是 1，冲激响应的变换就是传递函数 $H(s)$。
> 输入如果从 $t=0$ 才开始，输出里还多出系统自己的 $e^{pt}$ 项；系统稳定，极点都在左半平面，这些项慢慢变成零，剩下的就是 $H(s)\,e^{st}$。
>
> **第 3 步，取 $s=j\omega$。** $H(j\omega)$ 是一个复数，写成"模 × $e^{j\cdot\text{角}}$"，即 $\lvert H\rvert e^{j\angle H}$。
> 输出是 $\lvert H\rvert e^{j\angle H}\,e^{j\omega t}=\lvert H\rvert e^{j(\omega t+\angle H)}$，取实部是 $\lvert H\rvert\cos(\omega t+\angle H)$。
> 和输入 $\cos\omega t$ 比：振幅乘了 $\lvert H\rvert$，就是幅值；角度多了 $\angle H$，就是相位。
> 	$\cos(\omega t+\angle H)$ 比 $\cos\omega t$ 提前 $\angle H/\omega$ 秒，占一个周期 $2\pi/\omega$ 的 $\angle H/2\pi$，乘 $360^{\circ}$ 正好是 $\angle H$ 换成度数，和相位的定义（错开的时间除以周期，再乘 $360^{\circ}$）一致。

复数 $a+jb$（$a$ 是实部，$b$ 是虚部）画在平面上是一个点：它的**模**是到原点的距离 $\sqrt{a^{2}+b^{2}}$，它的**角**是从正实轴转到这个点的角度。
例：$3+j2$（左图）的模是 $\sqrt{3^{2}+2^{2}}=\sqrt{13}$，角是 $\arctan\dfrac{2}{3}=33.7^{\circ}$；$-3+j2$（右图）的模也是 $\sqrt{13}$，点在左半边，角是 $180^{\circ}-33.7^{\circ}=146.3^{\circ}$：
![[A-II 复数的模和角.png]]
角按点落在哪里来算，求相位全靠这张表，**要记住**：

| 点在哪里 | 角 |
| --- | --- |
| $a>0$（右半边） | $\arctan\dfrac{b}{a}$（$b$ 为负时角也为负） |
| $a=0$，$b>0$ 或 $b<0$（虚轴上） | $90^{\circ}$ 或 $-90^{\circ}$ |
| $a<0$，$b=0$（负实轴上） | $180^{\circ}$ |
| $a<0$，$b>0$（第二象限） | $180^{\circ}-\arctan\dfrac{b}{\lvert a\rvert}$ |
| $a<0$，$b<0$（第三象限） | $-180^{\circ}+\arctan\dfrac{\lvert b\rvert}{\lvert a\rvert}$ |

分式的模是分子的模除以分母的模，分式的角是分子的角减去分母的角（**要记住**）。
拿 $H(s)=\dfrac{1}{s+1}$ 试一下，取 $\omega=1$：$H(j1)=\dfrac{1}{1+j}$。
分母 $1+j$：实部 1 为正，模是 $\sqrt{1^{2}+1^{2}}=\sqrt{2}$，角是 $\arctan\dfrac{1}{1}=45^{\circ}$；分子 1 的模是 1，角是 $0^{\circ}$。
所以幅值是 $\dfrac{1}{\sqrt{2}}=0.707$，相位是 $0^{\circ}-45^{\circ}=-45^{\circ}$：输出的振幅是输入的 0.707 倍，落后 $45^{\circ}$。
	$\omega=10$ 时，幅值 $\dfrac{1}{\sqrt{1+100}}=0.0995$，相位 $-\arctan10=-84.3^{\circ}$：频率越高，输出越小、落后越多。

### 2024 卷 Q2(b)(iii)：LRC 电路的频率响应（6 分）

> (b) Figure 2 illustrates an inductor-resistor-capacitor (LRC) circuit driven by a voltage input $V_i(t)$.
> iii.) Determine the frequency response of the system in terms of magnitude and phase. [6]

卷面上的 Figure 2，$V_o(t)$ 是电容两端的电压：
![[真题 2024 卷 Figure 2.png]]
前两问（列微分方程、求传递函数）在 [[题目 B 物理系统建模#2024 卷 Q2(b)(i)(ii)：LRC 电路（9 分）|题目 B 的 B2]] 里做，这里直接用 (ii) 的结果：
$$
H(s)=\frac{V_o(s)}{V_i(s)}=\frac{1}{LCs^{2}+RCs+1}
$$

题目要这个电路的**频率响应**，点名用**幅值和相位**（in terms of magnitude and phase）表示：答出 $\lvert H(j\omega)\rvert$ 和 $\varphi(\omega)$ 两个式子。
做法：把 $s$ 换成 $j\omega$，分母整理成"实部 + j 虚部"，幅值取模，相位取角（**要记住**）。
这题的坑在相位：分母的实部 $1-LC\omega^{2}$ 会变号，相位要分段写。

**第 1 步，代入 $s=j\omega$。** $s^{2}=(j\omega)^{2}=-\omega^{2}$，所以 $LCs^{2}+1$ 变成实部 $1-LC\omega^{2}$，$RCs$ 变成虚部 $RC\omega$：
$$
H(j\omega)=\frac{1}{(1-LC\omega^{2})+jRC\omega}
$$

**第 2 步，幅值。** 分子的模是 1，分母的模是实部平方加虚部平方，再开根号：
$$
\lvert H(j\omega)\rvert=\frac{1}{\sqrt{(1-LC\omega^{2})^{2}+(RC\omega)^{2}}}
$$

**第 3 步，相位。** 相位是分子的角减去分母的角；分子是 1，角是 $0^{\circ}$，所以相位就是"分母的角"取负号。
分母 $(1-LC\omega^{2})+jRC\omega$ 是一个复数：实部 $1-LC\omega^{2}$，虚部 $RC\omega$。
虚部总是正的，点在上半平面；角取多少要看实部的正负，而实部在 $LC\omega^{2}=1$，即 $\omega=\dfrac{1}{\sqrt{LC}}$ 处由正变负，所以分三段：
- $\omega<\dfrac{1}{\sqrt{LC}}$：实部为正，角是 $\arctan\dfrac{\text{虚部}}{\text{实部}}=\arctan\dfrac{RC\omega}{1-LC\omega^{2}}$；相位是 $-\arctan\dfrac{RC\omega}{1-LC\omega^{2}}$。
- $\omega=\dfrac{1}{\sqrt{LC}}$：实部为零、虚部为正，角是 $90^{\circ}$；相位是 $-90^{\circ}$。
- $\omega>\dfrac{1}{\sqrt{LC}}$：实部为负、虚部为正（第二象限），角是 $180^{\circ}-\arctan\dfrac{\text{虚部}}{\lvert\text{实部}\rvert}=180^{\circ}-\arctan\dfrac{RC\omega}{LC\omega^{2}-1}$；相位是 $-180^{\circ}+\arctan\dfrac{RC\omega}{LC\omega^{2}-1}$。
	第二象限的角在 $90^{\circ}$ 到 $180^{\circ}$ 之间，所以这一段的相位在 $-90^{\circ}$ 到 $-180^{\circ}$ 之间。

带一组数走一遍（$L=2$ mH、$C=5$ μF、$R=10$ Ω，$\dfrac{1}{\sqrt{LC}}=10^{4}$ rad/s）：
- $\omega=5000$：分母是 $0.75+j0.25$，在第一象限，相位 $-\arctan\dfrac{0.25}{0.75}=-18.4^{\circ}$。
- $\omega=10^{4}$：分母是 $j0.5$，在正虚轴上，相位 $-90^{\circ}$。
- $\omega=20000$：分母是 $-3+j1$，在第二象限，相位 $-180^{\circ}+\arctan\dfrac{1}{3}=-161.6^{\circ}$。

下图上面是幅值，下面是相位，横轴是角频率（对数刻度）；竖点线是 $\omega=10^{4}$ rad/s（图里记作 $\omega_n$），相位在这里是 $-90^{\circ}$，幅值鼓到约 2：
![[A-II RLC 电路的频率响应.png|540]]

**第 4 步，看两头的值，说明它是低通：**
- $\omega\to0$：幅值 1，相位 $0^{\circ}$，信号原样通过。
- $\omega\to\infty$：分母约等于 $-LC\omega^{2}$，越来越大，幅值趋向 0；第三段里 $\dfrac{RC\omega}{LC\omega^{2}-1}\approx\dfrac{R}{L\omega}\to0$，$\arctan$ 那一项趋向 0，相位趋向 $-180^{\circ}$，信号传不过去。

低频通过、高频通不过，叫**低通**（low-pass）系统。

**要记住**：$s\to j\omega$；幅值 $=\dfrac{\lvert\text{分子}\rvert}{\lvert\text{分母}\rvert}$，相位 $=$ 分子的角 $-$ 分母的角；$a+jb$（$b>0$）的角：$a>0$ 时 $\arctan\dfrac{b}{a}$，$a=0$ 时 $90^{\circ}$，$a<0$ 时 $180^{\circ}-\arctan\dfrac{b}{\lvert a\rvert}$。

> [!example]- 取一组数画出来：中间鼓起，两头低通
> ![[A-II RLC 电路的频率响应.png|540]]
> 图里 $\omega_n=\dfrac{1}{\sqrt{LC}}$：分母 $LCs^{2}+RCs+1$ 除以 $LC$ 是 $s^{2}+\dfrac{R}{L}s+\dfrac{1}{LC}$，和二阶系统的统一写法 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$ 对照，$\omega_n^{2}=\dfrac{1}{LC}$。
> $\omega=\omega_n$ 时分母只剩虚部 $RC\omega_n$，幅值是 $\dfrac{1}{RC\omega_n}=\dfrac{1}{R}\sqrt{\dfrac{L}{C}}$，相位 $-90^{\circ}$。
> 图里取 $L=2$ mH、$C=5$ μF、$R=10$ Ω：$\omega_n=\dfrac{1}{\sqrt{2\times10^{-3}\times5\times10^{-6}}}=10^{4}$ rad/s，$\omega_n$ 处幅值是 $\dfrac{1}{10}\sqrt{400}=2$，比 1 还大；最高点 2.07 在 $\omega_n$ 稍左一点。
> $R$ 越小，中间鼓得越高，叫谐振（resonance）；两头不变，仍然是低通。

> [!success] 考场答案
> - From (ii), $H(s)=\dfrac{1}{LCs^{2}+RCs+1}$; put $s=j\omega$: $H(j\omega)=\dfrac{1}{(1-LC\omega^{2})+jRC\omega}$.
> - **Magnitude**: $\lvert H(j\omega)\rvert=\dfrac{1}{\sqrt{(1-LC\omega^{2})^{2}+(RC\omega)^{2}}}$.
> - **Phase**: $\varphi(\omega)=-\tan^{-1}\dfrac{RC\omega}{1-LC\omega^{2}}$ for $\omega<\dfrac{1}{\sqrt{LC}}$; $\varphi=-90^{\circ}$ at $\omega=\dfrac{1}{\sqrt{LC}}$; $\varphi(\omega)=-180^{\circ}+\tan^{-1}\dfrac{RC\omega}{LC\omega^{2}-1}$ for $\omega>\dfrac{1}{\sqrt{LC}}$.
> - **Low-pass**: $\lvert H\rvert\to1$, $\varphi\to0^{\circ}$ as $\omega\to0$; $\lvert H\rvert\to0$, $\varphi\to-180^{\circ}$ as $\omega\to\infty$.

> 讲义里的详细版：[[A-II 系统响应与稳定性#7.2 把 H(s) 里的 s 换成 jω，算出频率响应|把 H(s) 里的 s 换成 jω，算出频率响应]]、[[A-II 系统响应与稳定性#7.3 例：RLC 电路|例：RLC 电路]]。

## A7 方框图化简：开环与闭环传递函数

2024 卷考过 1 问，4 分。
Tutorial A 用和 2024 卷同一张图又问了一遍，另外还有一道比例控制（控制器只乘一个增益）加单位负反馈（输出直接送回来和设定值相减）的题。

### 要用的知识

#### 方框图化简的三条规则

方框里写的是传递函数；输出的变换等于传递函数乘输入的变换（传递函数的定义倒过来），所以变换以后的信号经过方框就乘上它。
几个方框可以合成一个：
![[A-II 方框图三条规则.png|640]]
- **串联**（series）：一个接一个经过。信号 $X$ 先乘 $G_1$ 再乘 $G_2$，得 $G_1G_2X$，相乘。
- **并联**（parallel）：同一个信号 $X$ 分头经过 $G_1$、$G_2$，再加起来：$G_1X+G_2X=(G_1+G_2)X$，相加。
- **负反馈**（negative feedback）：去的路上有方框 $G$，回来的路上有方框 $H$（反馈通路的传递函数），合成 $\dfrac{G}{1+GH}$。
	分子是走到输出经过的方框，分母是 1 加上"绕一圈经过的方框的乘积"。

> [!example]- 负反馈公式怎样来（理解用，考场不写）
> 设回路输入的变换是 $R$，输出的变换是 $Y$。
> $Y$ 经过 $H$ 回到圆圈被减掉，圆圈出来的是 $R-HY$，乘上 $G$ 就是输出：
> $$
> Y=G\,(R-HY)
> $$
> 移项得 $(1+GH)\,Y=GR$，所以 $\dfrac{Y}{R}=\dfrac{G}{1+GH}$。

题目问开环、闭环传递函数，要先分清各走哪一段：
![[A-II 剪断回路.png]]
- **前向传递函数**（forward transfer function，左图）：从圆圈走到输出，经过的方框相乘，是 $G$。
- **开环传递函数**（open-loop transfer function，中图）：在反馈线回到圆圈以前剪断，从圆圈走到剪断的地方，经过的方框全部相乘，是 $GH$。
	开环说的是回路没有接上，$H$ 那段路照样要走，所以 $H$ 也要乘进去。
- **闭环传递函数**（closed-loop transfer function，右图）：回路接上以后，从 $R$ 到 $Y$，是 $\dfrac{G}{1+GH}$。

回来的路上没有方框、输出直接送回来减掉时，相当于 $H=1$，叫**单位负反馈**（unity negative feedback）：
![[A-II 单位负反馈.png|640]]
这时开环传递函数就是去的路上的方框（几个方框时相乘），记作 $L(s)$。
把 $G$ 换成 $L$、$H=1$ 代进 $\dfrac{G}{1+GH}$，闭环传递函数就是 $T(s)=\dfrac{L(s)}{1+L(s)}$。

### 2024 卷 Q1(c)：PD 控制回路的开环与闭环传递函数（4 分）

> Determine the open-loop transfer function (i.e. transfer function excluding the unity feedback) for the system shown in Figure 1 and hence obtain an expression for the closed-loop transfer function (i.e. including the unity feedback). [4]

上半张是卷面的 Figure 1，下半张是把两个控制器方框并起来以后的样子：
![[A-II 2024 卷 Q1c 方框图.png]]
$r$ 是设定值，$e$ 是误差，$y$ 是输出；$k_ds$ 是微分作用（D），$k_p$ 是比例作用（P），两样加起来叫 PD 控制器；下半张的 $u$ 是控制信号。

题目要两个式子：**开环传递函数**（题目注明不算单位反馈）和由它得出的**闭环传递函数**（算上单位反馈）。
hence 是说闭环要由开环得出：单位负反馈，直接套 $T=\dfrac{L}{1+L}$（**要记住**）。
所以先看图认结构：$k_ds$、$k_p$ 接在同一个误差上、出来再相加，是并联；后面接被控对象（plant，也叫过程，图里的 $\dfrac{s+1}{s^{3}+s^{2}+1}$），是串联。

**第 1 步，开环。** 并联相加，得 $k_ds+k_p$；再和被控对象串联，相乘：
$$
L(s)=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}
$$

**第 2 步，闭环。** 代入 $T=\dfrac{L}{1+L}$，分子、分母同乘 $s^{3}+s^{2}+1$，把分式里的分式去掉：
$$
T(s)=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1+(k_ds+k_p)(s+1)}
$$

**第 3 步，展开合并。** $(k_ds+k_p)(s+1)=k_ds^{2}+(k_d+k_p)s+k_p$，加到分母上、同次幂合在一起：
$$
T(s)=\frac{k_ds^{2}+(k_d+k_p)\,s+k_p}{s^{3}+(1+k_d)\,s^{2}+(k_d+k_p)\,s+(1+k_p)}
$$

**要记住**：并联相加，串联相乘；单位负反馈闭环 $T=\dfrac{L}{1+L}$。

> [!success] 考场答案
> - The parallel paths $k_d s$ and $k_p$ add to the **PD controller** $k_d s+k_p$, which is **in series** with the plant, so the **open-loop transfer function** is $L(s)=\dfrac{(k_d s+k_p)(s+1)}{s^{3}+s^{2}+1}$.
> - With **unity negative feedback**, $Y=L\,(R-Y)$, so the **closed-loop transfer function** is $T(s)=\dfrac{L(s)}{1+L(s)}=\dfrac{(k_d s+k_p)(s+1)}{s^{3}+s^{2}+1+(k_d s+k_p)(s+1)}$.
> - Expanding: $T(s)=\dfrac{k_d s^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}$.

### Tutorial A Q2(a)(b)：同一张图的标注、控制算法与传递函数

> (a) Consider the control system shown in Figure Q2a.
> Copy it into your answer book, labelling the actual output, control signal, desired output, plant, proportional action and derivative action.
> Also write down the control algorithm. [4]
> (b) Determine the open-loop transfer function for the system shown in Figure Q2a and hence obtain an expression for the closed-loop transfer function. [4]

Tutorial A 的 Figure Q2a：
![[Tutorial A Figure Q2a.png]]

(a) 要在图上**标六个名字**，再写**控制算法**（control algorithm，控制器怎样由误差算出控制信号）。
(b) 要**开环、闭环两个传递函数**。

#### (a) 标注

六个名字按信号走的顺序找。
- 从左边进第一个圆圈、标 + 的是设定值（desired output，$r$）；第一个圆圈出来的是误差 $e=r-y$。
- 误差分两路：$k_ds$ 是微分作用（derivative action），$k_p$ 是比例作用（proportional action）。
- 第二个圆圈把两路加起来，出来的是控制信号（control signal，$u$），送进被控对象（plant）。
- 被控对象出来的是实际输出（actual output，$y$），送回第一个圆圈。

#### (a) 写控制算法

比例作用是误差乘 $k_p$，微分作用是误差的导数乘 $k_d$（乘 $s$ 就是求导），两项相加（**要记住**）。

#### (b) 开环、闭环传递函数

PD 控制器的两路 $k_ds$、$k_p$ 并联相加，再和被控对象串联相乘，得开环传递函数；单位负反馈时闭环是 $T=\dfrac{L}{1+L}$（推导见 [[#2024 卷 Q1(c)：PD 控制回路的开环与闭环传递函数（4 分）|2024 卷 Q1(c)]]）：
$$
L(s)=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1},\qquad T(s)=\frac{k_ds^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}
$$

**要记住**：设定值 → 误差 → 微分作用、比例作用 → 控制信号 → 被控对象 → 实际输出；PD 控制算法 $u=k_pe+k_d\dfrac{\mathrm{d}e}{\mathrm{d}t}$。

> [!success] 考场答案
> (a)
> ![[Tutorial A Q2a 标注答案.png]]
> - **Control algorithm (PD control)**: $u(t)=k_p\,e(t)+k_d\,\dfrac{\mathrm{d}e(t)}{\mathrm{d}t}$, with $e(t)=r(t)-y(t)$.
>
> (b)
> - **Open-loop**: $L(s)=\dfrac{(k_d s+k_p)(s+1)}{s^{3}+s^{2}+1}$ (parallel $k_d s+k_p$ in series with the plant).
> - **Closed-loop** (unity negative feedback): $T(s)=\dfrac{L(s)}{1+L(s)}=\dfrac{k_d s^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}$.

### Tutorial A Q1(b)(i)(ii)：比例控制加单位负反馈的传递函数

> Consider a unity feedback control system consists of:
> - a proportional controller with gain K;
> - a plant with transfer function $G_P(s)=\dfrac{s+1}{(s^{2}+5s-6)s}$
>
> For this system, determine:
> (i) The open loop transfer function. [1]
> (ii) The closed loop transfer function. [1]

题目描述的回路画出来是这样（图里把 $s^{2}+5s-6$ 分解成了 $(s+6)(s-1)$）：
![[答案 A 单位反馈回路.png|520]]

题目要**开环**、**闭环**两个传递函数，写出式子就行。
题干只说 unity feedback，按负反馈理解（控制系统里的反馈默认是负反馈）。

#### (i) 开环传递函数

控制器只乘一个增益 $K$，和被控对象串联，相乘就是开环：$L(s)=K\,G_P(s)$（**要记住**）。

#### (ii) 闭环传递函数

闭环代入 $\dfrac{L}{1+L}$；$L=\dfrac{N}{D}$ 时就是 $\dfrac{N}{D+N}$（**要记住**），这里分子、分母同乘 $s(s^{2}+5s-6)$。
分母展开时看清 $s$ 的系数：$s(s^{2}+5s-6)=s^{3}+5s^{2}-6s$，加上 $K(s+1)=Ks+K$，合起来是 $s^{3}+5s^{2}+(K-6)s+K$。

**要记住**：串联相乘得开环 $L$；单位负反馈闭环 $\dfrac{L}{1+L}$；$L=\dfrac{N}{D}$ 时闭环 $=\dfrac{N}{D+N}$。

> [!success] 考场答案
> - (i) $L(s)=K\,G_P(s)=\dfrac{K(s+1)}{s\,(s^{2}+5s-6)}$.
> - (ii) For **unity negative feedback**, $T(s)=\dfrac{L(s)}{1+L(s)}=\dfrac{K(s+1)}{s^{3}+5s^{2}+(K-6)\,s+K}$.

> 讲义里的详细版：[[A-II 系统响应与稳定性#5.1 三条化简规则|三条化简规则]]、[[A-II 系统响应与稳定性#5.2 例：带 PD 控制器的回路|例：带 PD 控制器的回路]]。

## A8 Routh 阵列与稳定范围

四份卷没有考过，Tutorial A 考过。

### 要用的知识

#### Routh 阵列

闭环稳不稳，看闭环极点，也就是闭环传递函数分母的根：全部在左半平面才稳定；有根在右半平面或虚轴上，都不算稳定。
	极点 $p$ 在输出里留下一项 $e^{pt}$：下图每一行是一种位置：左边两幅是一个实数极点和它的那一项，右边两幅是一对复数极点和它们的那一项；实部为负，越来越小（左半平面，稳定）；实部为零，不增不减（虚轴）；实部为正，越来越大（右半平面，不稳定）；复数极点的虚部让这一项振荡：
	![[A-II 极点位置与冲激响应.png]]
三次、四次的分母手算求根很麻烦，**Routh 判据**（Routh stability criterion）只用加减乘除就能判断。
闭环的分母叫**特征多项式**（characteristic polynomial），令它等于零就是**特征方程**（characteristic equation）。

以分母 $s^{4}+2s^{3}+3s^{2}+4s+5$ 为例，列一张表，叫 **Routh 阵列**（Routh array），每一行的行名按 $s$ 的次数从最高次往下标：
![[A-II Routh 阵列的填法.png]]
- ① 前两行抄系数，隔一个抄一个：$s^{4}$ 行是 $1,3,5$（从最高次起第 1、3、5 个系数），$s^{3}$ 行是 $2,4$。
- ② 往下每个数用它上面两行来算。
	取上面两行的第 1 列（上一行的叫左上，下一行的叫左下），和要填位置右边那一列（右上、右下）。
	算"左下乘右上，减去左上乘右下，再除以左下"（**要记住**）：$s^{2}$ 行第一个数，左上 1、左下 2、右上 3、右下 4，得 $\dfrac{2\times3-1\times4}{2}=1$。
- ③ 同一行往右，右边那一列换成第 3 列，没有数的地方当作 0：$\dfrac{2\times5-1\times0}{2}=5$。
- ④ 照样填到 $s^{0}$ 行：$s^{1}$ 行是 $\dfrac{1\times4-2\times5}{1}=-6$，$s^{0}$ 行是 $\dfrac{(-6)\times5-1\times0}{-6}=5$。

填完只看第一列：**全部大于零，系统就稳定；第一列从上往下，相邻两个数符号相反算变号一次，变几次号，右半平面就有几个根**（**要记住**）。
这个例子的第一列是 $1,2,1,-6,5$，变号两次（图右边的 sign change），有两个根在右半平面，不稳定。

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

前两问 (i)(ii)（开环、闭环传递函数）在 [[#Tutorial A Q1(b)(i)(ii)：比例控制加单位负反馈的传递函数|Tutorial A Q1(b)(i)(ii)]] 里做，闭环的结果是 $T(s)=\dfrac{K(s+1)}{s^{3}+5s^{2}+(K-6)\,s+K}$，这里直接用它的分母。

四问一步接一步：(iii) 写**特征方程** → (iv) 列 **Routh 阵列** → (v) 求**稳定时 $K$ 的范围** → (vi) **预测 $K$ 越过稳定界限后暂态响应怎么变**，用极点位置说明理由（暂态响应，transient response：输出从开始变化到停稳之前的这一段，快慢和振荡说的都是它）。
(vi) 有个坑：题目默认界限是上限（increasing K beyond the stability limit），这题算出来却是下限，答案先点明这一点。

#### (iii) 特征方程

令闭环分母等于零：$s^{3}+5s^{2}+(K-6)s+K=0$。
	也就是 $1+L(s)=0$ 两边乘开环的分母 $s(s^{2}+5s-6)$。

#### (iv) Routh 阵列

系数从最高次起是 $1,\ 5,\ K-6,\ K$，隔一个抄一个：$s^{3}$ 行是 $1,\ K-6$，$s^{2}$ 行是 $5,\ K$。
$K$ 当成普通的数，按"左下乘右上，减去左上乘右下，再除以左下"往下算：
- $s^{1}$ 行：$\dfrac{5(K-6)-1\times K}{5}=\dfrac{4K-30}{5}$；右边没有数，第二个数是 0。
- $s^{0}$ 行：$\dfrac{\frac{4K-30}{5}\times K-5\times0}{\frac{4K-30}{5}}=K$。

#### (v) 闭环稳定时 K 的范围

第一列 $1,\ 5,\ \dfrac{4K-30}{5},\ K$ 全部大于零：$\dfrac{4K-30}{5}>0$ 得 $K>7.5$；$K>0$ 已经包含在里面。
所以 $K>7.5$ 时稳定，没有上限。
	增益太小反而不稳定，是因为被控对象自己不稳定：它的分母 $s(s+6)(s-1)$ 有一个根 $s=1$ 在右半平面，要靠足够大的 $K$ 把闭环极点拉回左半平面。

#### (vi) K 越过稳定界限后暂态响应怎么变

先看界限 $K=7.5$ 上极点在哪。
这时 $s^{1}$ 行的第一个数 $\dfrac{4K-30}{5}=0$，第二个数本来就是 0，整行全是零，往下除不下去。
整行全是零时，改用它上面那一行写回多项式，叫**辅助多项式**（auxiliary polynomial）：第一个数是这一行那个次方的系数，往右每次降两次方（**要记住**）。
	下图左边是带 $K$ 的阵列，右边是 $K=7.5$ 时：$s^{1}$ 行变成 0、0（红框），用它上面的 $s^{2}$ 行（黄框）写辅助多项式：
	![[A-II 整行为零.png]]
这里是 $s^{2}$ 行（5 和 7.5），得 $5s^{2}+7.5$。
	它的根也是闭环极点：$K=7.5$ 时特征多项式 $s^{3}+5s^{2}+1.5s+7.5=(s+5)(s^{2}+1.5)$，含有 $s^{2}+1.5$ 这个因式。
令 $5s^{2}+7.5=0$，$s=\pm j1.225$：一对极点在虚轴上，输出等幅振荡，角频率 1.225 rad/s；第三个极点 $-5$ 很快衰减，不影响结论。

再看极点怎样随 $K$ 走：
![[A-II 极点随 K 移动.png]]
左图：× 是 $K=0$ 时的闭环极点（就是开环极点 0、$-6$、1），○ 是零点 $-1$，蓝线是 $K$ 增大时闭环极点走的路线；红点、橙方块、绿点是 $K=3$、7.5、20 时的闭环极点，右边是这三个 $K$ 的阶跃响应。
- $K$ 比 7.5 小（$K=7$ 时这对极点是 $0.037\pm j1.174$，$K=3$ 时 $0.314\pm j0.659$）：进入右半平面，振荡越摆越大，不稳定（右上 $K=3$ 那幅）。
	$K$ 再小下去，这对极点会在 0 和 1 之间回到实轴上，两个都在右半平面，输出不振荡、一直变大，仍然不稳定。
- $K$ 比 7.5 大（$K=8$ 时 $-0.038\pm j1.274$，$K=20$ 时 $-1.21\pm j2.51$）：进入左半平面，离虚轴越远，振荡衰减得越快（右下 $K=20$ 那幅）。
- $K$ 非常大（$K=750$ 时 $-1.99\pm j27.1$）：实部停在 $-2$ 附近，虚部一直变大，阻尼比（[[#二阶系统：自然频率与阻尼比|二阶系统]]里的 $\zeta$，越小冲过头越多）变小，摆得更多，停稳却快不了多少。

**要记住**：Routh 阵列往下每个数 $=\dfrac{\text{左下}\times\text{右上}-\text{左上}\times\text{右下}}{\text{左下}}$；第一列全部大于零才稳定；$K$ 取在界限上时 $s^{1}$ 行全是零，用 $s^{2}$ 行写辅助多项式，它的根是虚轴上的那对极点，虚部是振荡的角频率。

> [!example]- 为什么 K 很大时实部停在 −2，阻尼比变小
> 特征方程写成 $s^{3}+5s^{2}-6s+K(s+1)=0$，两边除以 $K$：$\dfrac{s^{3}+5s^{2}-6s}{K}+(s+1)=0$；$K$ 很大时第一项很小，所以有一个根靠近 $-1$。
> 三个根之和等于 $s^{2}$ 系数的相反数 $-5$（展开 $(s-q_1)(s-q_2)(s-q_3)$ 对比可得），剩下那一对的实部之和约 $-5-(-1)=-4$，各约 $-2$。
> 靠近 $-1$ 的那个极点和零点 $-1$ 几乎约掉，输出主要由那一对复数极点决定，可以照二阶的办法读阻尼比：$\zeta$ 等于离虚轴的距离除以离原点的距离（二阶极点是 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$）。
> 实部不动、虚部变大，离原点越来越远，$\zeta$ 越来越小；衰减快慢由实部决定，实部不动，停稳的时间就短不下去。

> [!success] 考场答案
> - (iii) **Characteristic equation** (denominator of $T(s)$, i.e. $1+L(s)=0$): $s^{3}+5s^{2}+(K-6)\,s+K=0$.
> - (iv) **Routh array** from the coefficients $1,\ 5,\ K-6,\ K$:
>
> | Row | Column 1 | Column 2 |
> | --- | --- | --- |
> | $s^{3}$ | $1$ | $K-6$ |
> | $s^{2}$ | $5$ | $K$ |
> | $s^{1}$ | $\dfrac{5(K-6)-1\times K}{5}=\dfrac{4K-30}{5}$ | $0$ |
> | $s^{0}$ | $K$ | |
>
> - (v) Stable when **all first-column elements are positive**: $\dfrac{4K-30}{5}>0$ and $K>0$, so **$K>7.5$** (no upper limit; the plant itself is unstable, pole at $s=+1$).
> - (vi) Here the limit $K=7.5$ is a **lower** bound: at $K=7.5$ the auxiliary polynomial $5s^{2}+7.5=0$ gives **poles on the imaginary axis** at $\pm j1.22$, a **sustained oscillation**.
> 	**Increasing $K$** above 7.5 moves this pair into the **left half-plane**, so the oscillation **decays** (faster as $K$ grows); for very large $K$ the real part levels off near $-2$ while the imaginary part grows, so the **damping falls** and the response rings more.
> 	Below 7.5 the system is **unstable**: the pair is in the **right half-plane** (just below 7.5 it is complex and the oscillation **grows**).

### Tutorial A Q1(d)(i)：把 K 取成 100 倍是否明智

> (d) The system is required to operate safely in an industrial process where sustained oscillations are unacceptable.
> (i) A design engineer proposes selecting K as minimum 100 times the value obtained in part (b).
> Critically evaluate whether this is a sensible design choice. [2]

题目问把 **$K$ 取成 (b) 结果的 100 倍以上**合不合理，要 **critically evaluate**：好处一句、坏处一句，再下结论。
The system 是 (b) 的那个：比例控制器 $K$ 加单位负反馈，被控对象 $G_P(s)=\dfrac{s+1}{(s^{2}+5s-6)s}$。
(b) 问在 [[#Tutorial A Q1(b)(iii)–(vi)：特征方程、Routh 阵列与 K 的稳定范围|Tutorial A Q1(b)(iii)–(vi)]] 里做，Routh 阵列求出：$K>7.5$ 时闭环稳定。
所以 the value obtained in part (b) 是稳定界限 $K=7.5$，工程师要的 $K$ 至少是 $100\times7.5=750$。
题干的关键条件是 sustained oscillations are unacceptable，所以要看 $K=750$ 时振不振。
右图红线是 $K=750$ 的阶跃响应；蓝线是加了微分作用的 PD 控制 $750(1+0.5s)$，就是下面结论里说的改控制器结构：
![[答案 A 极点位置与阶跃响应.png]]
- 好处：(b) 求出 $K>7.5$ 都稳定，750 当然稳定（按模型算是稳定的，叫名义上稳定，nominally stable）。
- 坏处：$K=750$ 时特征方程是 $s^{3}+5s^{2}+744s+750=0$，用计算器解出三个闭环极点 $-1.99\pm j27.1$ 和 $-1.01$。
	手算也能估：$K$ 很大时一个根贴近零点 $-1$；三根之和等于 $s^{2}$ 系数的相反数 $-5$，另外一对的和就是 $-4$，写成 $-2\pm jb$；$s$ 的系数 744 是根两两相乘之和：$-1$ 乘那一对的和 $-4$ 得 4，那一对相乘 $(-2+jb)(-2-jb)=4+b^{2}$，所以 $4+4+b^{2}=744$，得 $b\approx27.1$。
	实数极点 $-1.01$ 和零点 $-1$ 几乎重合、几乎约掉（它那一项的系数只有约 0.014），所以输出主要由那对复数极点决定，叫主导极点（dominant poles）。
	阻尼比等于极点离虚轴的距离除以离原点的距离（[[#二阶系统：自然频率与阻尼比|二阶系统]]的极点是 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$）：$\zeta=\dfrac{1.99}{\sqrt{1.99^{2}+27.1^{2}}}\approx0.07$，很小。
	下图是[[#二阶系统：自然频率与阻尼比|二阶系统]]里 $k=25$、$k=100$ 的那个例子：左边极点到原点的线段长是 $\omega_n$，到虚轴的水平距离是 $\zeta\omega_n$（虚线 $-\zeta\omega_n=-3.5$），相除得 $\zeta$；实部不变、离原点越远，$\zeta$ 越小（0.7 变 0.35），右图超调越大（4.6 % 变 31 %）。本题的极点也是这样：$K$ 加大，实部停在 $-2$ 附近，离原点越来越远。
	![[A-II 二阶极点与阶跃响应.png]]
	超调用[[#二阶系统：自然频率与阻尼比|二阶系统]]的公式 $M_p=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}$ 算：$\zeta\approx0.073$ 得约 79 %。
	振荡的角频率就是虚部 27 rad/s，周期 $\dfrac{2\pi}{27}\approx0.23$ s，要 2 s 左右才停稳，来回摆八九次，已经很接近持续振荡。
	衰减快慢看实部，实部停在 $-2$ 附近：$K$ 从 20 加到 750，停稳（进入终值 ±2 % 以内）的时间只从约 3.9 s（$K=20$）缩到约 2.0 s（$K=750$）。
- 再加实际装置的问题：传感器读数里的噪声（noise）跟着进了误差，控制信号是 $K$ 乘误差，增益越大，送给执行器的噪声也越大；执行器的出力很快到上限，叫饱和（saturation）（**要记住**）。
	饱和以后执行器出力不再涨，相当于回路里等效的 $K$ 变小，往不稳定的 $K<7.5$ 那边靠。
- 结论：不明智；压振荡要改控制器的结构（补偿，compensation），例如加微分作用。

**要记住**：稳定只是底线；增益太大：阻尼比变小、振荡和超调变大，放大噪声，执行器饱和。

> [!example]- 为什么只看那一对复数极点：实数极点 −1.01 几乎被零点 −1 约掉
> $K=750$ 时闭环 $T=\dfrac{750(s+1)}{s^{3}+5s^{2}+744s+750}$，三个极点是 $-1.99\pm j27.1$ 和 $-1.0136$。
> 部分分式里 $\dfrac{A}{s-p}$ 的系数正比于分子在 $s=p$ 的值；分子的 $s+1$ 在 $-1.0136$ 处只有 $-0.0136$，所以 $e^{-1.01t}$ 这一项的系数只有约 0.014，那对复数极点两项的振幅约 1。

> [!success] 考场答案
> - $K\ge100\times7.5=750$ is **nominally stable**, since Routh gives stability for every $K>7.5$.
> - But the dominant poles $-1.99\pm j27.1$ give $\zeta\approx0.07$: about **80 % overshoot** and a **lightly damped oscillation at about 27 rad/s**, close to the sustained oscillation the process cannot accept; settling is hardly faster (real part stuck near $-2$).
> - High gain also **amplifies sensor noise** and drives the actuator into **saturation**, which lowers the effective gain towards the unstable region $K<7.5$.
> - **Not sensible**: reduce the oscillation with **compensation** (e.g. derivative action), not by brute-force gain.

> 讲义里的详细版：[[A-II 系统响应与稳定性#6.2 列阵列|列阵列]]、[[A-II 系统响应与稳定性#6.3 增益取多大才稳定|增益取多大才稳定]]。

## A9 微分控制

四份卷没有考过，Tutorial A 考过。

### 要用的知识

#### 微分作用的好处与缺点

**微分作用**（derivative action）按误差变化的快慢决定控制信号：控制信号 $u$ 里加上一项 $k_d\,\dfrac{\mathrm{d}e}{\mathrm{d}t}$（$e=r-y$ 是误差，$k_d$ 是微分作用的增益）。
设定值 $r$ 不变时 $\dfrac{\mathrm{d}e}{\mathrm{d}t}=-\dfrac{\mathrm{d}y}{\mathrm{d}t}$：输出快速升向设定值，微分这一项是负的，控制信号提前收力。
像开车快到停止线时先踩刹车，它给回路加了阻尼，能压住振荡、减小超调。
	下图是 [[#Tutorial A Q1(d)(i)：把 K 取成 100 倍是否明智|Tutorial A Q1(d)(i)]] 的回路（对象 $\dfrac{s+1}{s(s^{2}+5s-6)}$，单位负反馈）：右边红线只用比例控制 $K=750$，超调约 80 %，来回摆很多次；蓝线加了微分作用 $750(1+0.5s)$，几乎不超调就停稳：
	![[答案 A 极点位置与阶跃响应.png]]

坏处都来自求导：
- **放大噪声。** 传感器读数里很快的小抖动（噪声）会进入误差；$\sin\omega t$ 求导是 $\omega\cos\omega t$，抖得越快放大越多，执行器跟着乱动，磨损加快；出力还可能达到最大值、不能再增加，叫饱和（saturation）（**要记住**）。
	例：读数里混进幅值 0.01、角频率 1000 rad/s 的噪声 $0.01\sin1000t$，求导得 $10\cos1000t$，幅值从 0.01 变成 10，放大 1000 倍；角频率 1 rad/s 的正常信号求导只乘 1。
- **做不出来。** 纯微分 $k_ds$ 的分子次数比分母高（叫 improper，非正则），把 $s$ 换成 $j\omega$，幅值 $k_d\omega$ 随频率无限变大，真实的电路、执行器做不到。
	只能再乘一个**滤波**（filter）$\dfrac{1}{1+\tau s}$（$\tau$ 是很短的时间常数），变成 $\dfrac{k_ds}{1+\tau s}$，高频时放大倍数停在 $\dfrac{k_d}{\tau}$。
	多出的极点 $s=-\dfrac{1}{\tau}$ 叫滤波极点（filter pole），让输出的波形比输入晚一点，叫相位落后（晚 $\arctan\omega\tau$）。
	微分的好处正是提前：$\sin\omega t$ 求导得 $\omega\cos\omega t$，波峰提前四分之一周期（相位超前 $90^{\circ}$），就是提前收力；滤波的落后抵掉一部分这种提前。
- **微分冲击**（derivative kick）。设定值突然一跳，误差也一跳；阶跃求导是一个冲激，控制信号里冒出一个很大的尖峰，全部送给执行器。
	例：设定值在 0.01 s 内从 0 升到 1，这 0.01 s 里 $\dfrac{\mathrm{d}r}{\mathrm{d}t}=100$，$k_d=2$ 时微分那一项就是 200；升得越快这个数越大，一瞬间跳上去，就是又高又窄的冲激。

消除微分冲击的办法：不对误差求导，只对输出求导（**要记住**）。
$\dfrac{\mathrm{d}e}{\mathrm{d}t}=\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}$，尖峰来自 $\dfrac{\mathrm{d}r}{\mathrm{d}t}$；输出 $y$ 是连续变化的，$\dfrac{\mathrm{d}y}{\mathrm{d}t}$ 没有尖峰。
所以微分那一项换成 $-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$，尖峰就没有了：
![[答案 A 微分冲击.png]]
左图对误差求导（derivative on error），设定值在 0.5 s 从 0 跳到 1，$u$ 冲出一个尖峰，超出了图的上边；右图只对输出求导（derivative on output），尖峰没有了。
	右图的 $u$ 在 0.5 s 仍然跳到 4，那是比例作用（图里的比例增益是 4，误差跳 1）；代价是 $y$ 升得慢一些。

> [!example]- 图里的控制器和尖峰的高度
> 被控对象 $\dfrac{1}{s(s+1)}$；左图 $u=4e+2\dfrac{\mathrm{d}e}{\mathrm{d}t}$，微分那一项乘了滤波 $\dfrac{1}{1+0.02s}$；右图把微分那一项换成 $-2\dfrac{\mathrm{d}y}{\mathrm{d}t}$，其余不变。
> 误差跳 1，微分那一项的输出是 $\dfrac{k_ds}{1+\tau s}\cdot\dfrac{1}{s}=\dfrac{k_d/\tau}{s+1/\tau}$，变回时间是 $\dfrac{k_d}{\tau}e^{-t/\tau}$：跳的那一刻是 $\dfrac{2}{0.02}=100$，加上比例那一项的 4，尖峰高约 104。

### Tutorial A Q1(c)：微分控制的缺点与微分冲击

> (c) Derivative control is often introduced to improve transient performance.
> (i) Discuss two disadvantages of derivative control in practical systems. [2]
> (ii) Sudden changes in the reference input can produce large derivative spikes ("derivative kick").
> Explain how the controller structure can be modified to eliminate this effect. [2]
> (iii) Briefly explain the impact of this modification on disturbance rejection performance. [1]

题目问三件事：(i) 微分控制在实际系统里的**两个缺点**；(ii) 怎样改控制器结构**消除微分冲击**；(iii) 这个改动对**抗扰**（disturbance rejection：扰动来了，输出仍留在设定值附近，见[[#扰动与抗扰|扰动与抗扰]]）的影响。

#### (i) 微分控制的两个缺点

两个缺点：放大噪声；纯微分做不出来，要加滤波极点（**要记住**）。

#### (ii) 改控制器结构，消除微分冲击

先说尖峰从哪来（$\dfrac{\mathrm{d}r}{\mathrm{d}t}$ 是冲激），再写改法（只对输出求导）（**要记住**）。

#### (iii) 这个改动对抗扰的影响

没有影响。
理由：扰动从被控对象那里进入回路，抗扰时设定值不变，$\dfrac{\mathrm{d}r}{\mathrm{d}t}=0$。
所以改之前的 $k_d\dfrac{\mathrm{d}e}{\mathrm{d}t}=k_d\Big(\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}\Big)=-k_d\dfrac{\mathrm{d}y}{\mathrm{d}t}$，和改之后一样，控制信号完全相同。

**要记住**：微分的缺点：放大噪声、做不出纯微分、设定值突变时产生冲击（来自 $\dfrac{\mathrm{d}r}{\mathrm{d}t}$）；只对输出求导就消掉冲击，抗扰不变。

> [!success] 考场答案
> (i)
> - **Noise amplification**: the derivative gain $k_d\omega$ **grows with frequency**, so high-frequency measurement noise is amplified and sent to the actuator (chattering, wear, saturation).
> - **Not realisable as a pure derivative**: $k_d s$ is improper, so a **filter pole** is added, $\dfrac{k_d s}{1+\tau s}$; the filter adds **phase lag**, reducing the benefit of the derivative action.
>
> (ii)
> - With $e=r-y$, $\dfrac{\mathrm{d}e}{\mathrm{d}t}=\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}$; a **step in $r$** makes $\dfrac{\mathrm{d}r}{\mathrm{d}t}$ an **impulse**, which gives the spike in $u$.
> - **Modification**: apply the derivative to the **measured output only** (derivative on measurement): $u=k_p e-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$, so a reference step no longer produces a spike, while the damping of the output is kept.
>
> (iii)
> - **No impact**: while rejecting a disturbance the reference is constant, $\dfrac{\mathrm{d}r}{\mathrm{d}t}=0$, so $-k_d\dfrac{\mathrm{d}y}{\mathrm{d}t}=k_d\dfrac{\mathrm{d}e}{\mathrm{d}t}$ and the **disturbance response is unchanged**; only the response to reference changes becomes smoother.

### Tutorial A Q1(d)(ii)：同时改善稳定鲁棒性与抗扰的改动

> (d) The system is required to operate safely in an industrial process where sustained oscillations are unacceptable.
> (ii) Without performing additional calculations, propose and justify one modification to the controller or plant that would improve both stability robustness and disturbance rejection. [1]

题目要**一项改动**（改控制器或对象都行），同时改善**稳定鲁棒性**和**抗扰**，并说明理由，不用计算（without performing additional calculations）：说一个改动，再用一句理由同时管两样。
The system 还是 (b) 的那个：比例控制器 $K$ 加单位负反馈，被控对象 $G_P(s)=\dfrac{s+1}{(s^{2}+5s-6)s}$。
(d)(i) 在 [[#Tutorial A Q1(d)(i)：把 K 取成 100 倍是否明智|Tutorial A Q1(d)(i)]] 里做，得出：只靠加大比例增益不行，$K=750$ 时闭环极点 $-1.99\pm j27.1$，阻尼比约 0.07，要来回摆很多次才停。
所以要的改动是**加微分作用**，把比例控制 $K$ 换成 PD 控制 $K(1+T_ds)$（展开是 $K+KT_ds$，就是 $k_p+k_ds$ 取 $k_p=K$、$k_d=KT_d$；$T_d=\dfrac{k_d}{k_p}$ 叫微分时间）（**要记住**）。
- **稳定鲁棒性**（stability robustness：模型有误差、回路里多了模型没写进去的滞后，仍然稳定）：微分作用按输出变化的速度往回拉，相当于加阻尼（和[[#二阶系统：自然频率与阻尼比|二阶系统]]里加大阻尼器 $b$ 让 $\zeta=\dfrac{b}{2\sqrt{mk}}$ 变大一样），振荡被压住。
	回路里多一点滞后，反应晚一拍，阻尼比会掉一些；阻尼比本来就大，离 0（极点到了虚轴上、等幅振荡）还远，掉一些也不会失稳。
- **抗扰**：阻尼够了，增益可以开得更大而不振荡；增益越大，扰动造成的偏差越小，输出也不再来回摆。

**要记住**：加微分作用（PD 控制）：阻尼加大 → 更稳 → 可用更大增益 → 抗扰更好。

> [!example]- 拿 K = 750、Td = 0.5 算一下（理解用，考场不写）
> - 闭环的分母是开环的分母加开环的分子：$s(s^{2}+5s-6)+750(1+0.5s)(s+1)=s^{3}+380s^{2}+1119s+750$，极点 $-377$、$-1.93$、$-1.03$，全是实数，不振荡；只用比例控制时是 $-1.99\pm j27.1$ 和 $-1.01$。
> - 回路里多一个 0.01 s 的传感器滞后 $\dfrac{1}{1+0.01s}$：比例控制的极点变成 $1.42\pm j26.3$、$-106.8$、$-1.01$，跑进右半平面；PD 控制的是 $-51.0\pm j187.3$、$-1.94$、$-1.03$，仍然稳定。
> - 恒定扰动加在被控对象的输入上，停稳后输出偏 $\dfrac{1}{K}$ 倍的扰动（从扰动到输出是 $\dfrac{G_P}{1+CG_P}$，令 $s=0$，PD 和 P 在 $s=0$ 都等于 $K$），所以增益越大偏得越少。
> - 阶跃响应：比例控制超调约 82 %，加微分作用后只有 0.56 %（下图右边，红线是比例控制，蓝线是 PD）。
>
> ![[答案 A 极点位置与阶跃响应.png]]

> [!success] 考场答案
> - **Modification**: add **derivative (phase-lead) action**, i.e. use a **PD controller** $K(1+T_d s)$.
> - **Justification**: the derivative term adds **damping**, so the loop tolerates **model errors and unmodelled lag** (**better stability robustness**); with the extra damping a **higher gain** can be used **without oscillation**, so disturbances are corrected more strongly (**better disturbance rejection**).

> 讲义里的详细版：[[A-II 系统响应与稳定性#5.2 例：带 PD 控制器的回路|例：带 PD 控制器的回路]]、[[A-III 增益、根轨迹与系统特性#6 加一个零点，把根轨迹往左拉|加一个零点，把根轨迹往左拉]]。

## A10 根轨迹

四份卷没有考过，Tutorial A 考过两道：说出根轨迹的定义和性质；判断一个点在不在根轨迹上，再求根轨迹在实轴上的两个特殊点。

### 要用的知识

#### 根轨迹

控制器的增益 $K$ 从零增大到无穷，闭环极点（闭环传递函数分母的根）在 $s$ 平面上走出的路线，叫**根轨迹**（root locus）（**要记住**）。
画它是为了选 $K$：一眼看出 $K$ 调大以后，系统会变快、更振荡，还是失去稳定。
	依据是极点的位置：极点离虚轴越远，衰减越快；虚部越大，振荡越快；跑进右半平面，就不稳定。
	输出从开始变化到停稳之前的这一段叫**暂态响应**（transient response），快慢和振荡说的都是它。

根轨迹用开环的零点和极点来画。以 [[#Tutorial A Q1(b)(iii)–(vi)：特征方程、Routh 阵列与 K 的稳定范围|Tutorial A Q1(b)]] 的回路为例，开环 $L(s)=\dfrac{K(s+1)}{s(s-1)(s+6)}$（$s^{2}+5s-6=(s-1)(s+6)$）：
- **开环极点**：让开环的分母等于零的 $s$，图上画 ×，这里是 $0$、$1$、$-6$。
- **开环零点**：让开环的分子等于零的 $s$，图上画 ○，这里是 $-1$。

> [!example]- 例：这个回路的根轨迹怎样走（理解用，考场不写）
> 下图左边的蓝线就是这个回路的根轨迹，橙点和蓝点是 $K=7.5$、20、50 时那一对复数闭环极点（右图这里不用）：
> ![[答案 A 极点位置与阶跃响应.png]]
> 蓝线怎样走，看闭环的分母：单位负反馈 $T=\dfrac{L}{1+L}$，分子、分母同乘开环的分母，闭环的分母就是"开环的分母加开环的分子"：$s(s-1)(s+6)+K(s+1)$。
> - $K=0$ 时只剩开环的分母，三个闭环极点从三个 × 出发。
> - $K$ 很大时除以 $K$，剩下的主要是 $s+1$，有一个闭环极点走到 ○：图上是从 $-6$ 出发、沿实轴往右走到 $-1$ 的那一个。
> - 另外两个从 0、1 出发，在两点之间碰头，再分成上下一对，走向无穷远；[[#(vi) K 越过稳定界限后暂态响应怎么变|Tutorial A Q1(b)(vi)]] 算过，这一对的实部停在 $-2$ 附近。

#### 相角条件与幅值条件

任意指一个点 $s$，想知道它会不会是某个 $K$ 的闭环极点，不用求根，看两个条件就行。
记号：去的路上是增益 $K$ 乘被控对象 $G(s)$，回来的路上是方框 $H(s)$（单位负反馈时 $H=1$），开环是 $KGH$。
闭环是 $\dfrac{KG}{1+KGH}$（负反馈公式），闭环极点让分母为零：$1+KGH=0$，即 $KGH=-1$。
$-1$ 的模是 1，角是 $180^{\circ}$（加减 $360^{\circ}$ 的整数倍是同一个方向，都是 $180^{\circ}$ 的奇数倍）：
	$-1$ 是从原点指向左、长 1 的箭头；从正实轴逆时针转 $180^{\circ}$、顺时针转 $180^{\circ}$（即 $-180^{\circ}$）、逆时针转一圈半（$540^{\circ}$），都停在这个方向：
	![[A-III 负一的长度和角.png]]

于是拆成两个条件（$\angle$ 表示角）：
- **相角条件**（angle condition）：$\angle GH=180^{\circ}(2k+1)$，$k=0,\pm1,\pm2,\dots$，这个点才在根轨迹上；$K$ 是正数，乘正数不改变角（**要记住**）。
- **幅值条件**（magnitude condition）：$K\lvert GH\rvert=1$，在根轨迹上的点对应的增益是 $K=\dfrac{1}{\lvert GH\rvert}$。

先用相角条件判断在不在，在了才用幅值条件算 $K$。
$\angle GH$ 这样算：$GH$ 写成一个正的常数乘 $\dfrac{(s-z_1)(s-z_2)\cdots}{(s-p_1)(s-p_2)\cdots}$（$z_i$ 是开环零点，$p_j$ 是开环极点），因子 $s-z$ 就是从零点 $z$ 画到 $s$ 的箭头。
	例：零点 $-1$、点 $s=-3+j4$，$s-(-1)=-2+j4$，就是从 $-1$ 画到 $s$ 的箭头：往左 2、往上 4，长 $\sqrt{2^{2}+4^{2}}=4.47$；它朝左上，角是 $180^{\circ}-\arctan\dfrac{4}{2}=116.57^{\circ}$：
	![[A-III 一支箭头.png|300]]
所以 $\angle GH$ 等于各零点箭头的角相加，减去各极点箭头的角（分式的角是分子的角减分母的角）。

例：开环 $\dfrac{K}{s(s+10)}$、点 $s=-5+j5$：
![[A-III 判点 无人机.png|380]]
- 相角：从极点 0、$-10$ 画来的箭头角是 $135^{\circ}$、$45^{\circ}$，$\angle GH=-135^{\circ}-45^{\circ}=-180^{\circ}$，在根轨迹上。
- 幅值：两支箭头长都是 $\sqrt{50}$，$\lvert GH\rvert=\dfrac{1}{\sqrt{50}\times\sqrt{50}}=\dfrac{1}{50}$，所以 $K=\dfrac{1}{\lvert GH\rvert}=50$。

### Tutorial A Q2(c)：根轨迹的定义与关键性质

> (c) What is meant by a root locus?
> Briefly explain key characteristics of the root locus. [4]

题目问根轨迹**是什么**，再**简要说明关键性质**（briefly explain key characteristics）。
记号：开环写成 $K\dfrac{N}{D}$（开环极点 $n$ 个，是 $D$ 的根；开环零点 $m$ 个，是 $N$ 的根），闭环的分母是 $D+KN$。
- **起点和终点**：$K=0$ 时只剩 $D$，从开环极点出发；$K\to\infty$ 时除以 $K$ 只剩 $N$，走到开环零点；多出的 $n-m$ 条走向无穷远（**要记住**）。
- **分支数**：$D+KN$ 是 $n$ 次，有 $n$ 个闭环极点，就有 $n$ 条分支（branch，一个闭环极点走出的一条线）（**要记住**）。
- **上下对称**：$D+KN$ 的系数都是实数，复数根成对出现（$a\pm jb$）（**要记住**）。
- **实轴上的段**：一段右边的实数开环零点、极点一共奇数个，这一段就属于根轨迹（**要记住**）。
	原因：右边的零点、极点画到这一段的箭头指向左，角是 $180^{\circ}$；左边的指向右，角是 $0^{\circ}$；一对共轭复数的两个角抵消。右边总数是奇数，$\angle GH$ 才是 $180^{\circ}$ 的奇数倍。
	下图上面测试点 $s$ 在极点 $-10$ 和 0 之间：0 在右边、箭头指向左是 $180^{\circ}$，$-10$ 在左边、箭头指向右是 $0^{\circ}$，$-0^{\circ}-180^{\circ}=-180^{\circ}$，在根轨迹上；下面 $s$ 在两个极点左边，两支箭头都指向左，$-180^{\circ}-180^{\circ}=-360^{\circ}$，不在：
	![[A-III 实轴规则.png]]
- **渐近线**（asymptote）：走向无穷远的 $n-m$ 条分支，越来越贴近 $n-m$ 条直线：都从实轴上 $\sigma_a=\dfrac{\sum p_j-\sum z_i}{n-m}$ 出发，角是 $\dfrac{180^{\circ}(2k+1)}{n-m}$，$k=0,1,\dots,n-m-1$，正好 $n-m$ 个角（**要记住**）。
	例：开环 $\dfrac{K(s+1)}{s(s-1)(s+6)}$ 的 $n-m=3-1=2$，角是 $\pm90^{\circ}$，$\sigma_a=\dfrac{(-6+0+1)-(-1)}{2}=-2$：两条渐近线合成过 $-2$ 的竖线，所以那一对极点的实部停在 $-2$ 附近。
	下图是 $n-m$ 取 1～4 时渐近线的方向：一条朝 $180^{\circ}$；两条朝 $\pm90^{\circ}$（本例）；三条朝 $60^{\circ}$、$180^{\circ}$、$-60^{\circ}$；四条朝 $\pm45^{\circ}$、$\pm135^{\circ}$；红色的伸进右半平面：
	![[A-III 渐近线的方向.png]]
- **几个特殊点**：分离点（breakaway point）是分支在实轴上碰头后离开实轴的点，会合点（break-in point）是分支从实轴外回到实轴的点。
	和虚轴的交点：这时的 $K$ 是**临界增益**（critical gain；开环 $\dfrac{K(s+1)}{s(s-1)(s+6)}$ 的临界增益是 $K=7.5$）。

**要记住**：根轨迹：$K$ 从 0 到 ∞ 时闭环极点走的路线；从开环极点出发，走到开环零点或无穷远；$n$ 条分支；关于实轴对称；实轴上一段右边的零点、极点共奇数个，这一段在根轨迹上；渐近线 $\sigma_a=\dfrac{\sum p_j-\sum z_i}{n-m}$，角 $\dfrac{180^{\circ}(2k+1)}{n-m}$。

> [!example]- 渐近线的角和出发点是怎么来的
> 角：$s$ 走得很远时，从每个开环零点、极点画到 $s$ 的箭头几乎同一个方向，角都约是 $\theta$；$\angle GH\approx m\theta-n\theta=-(n-m)\theta$，相角条件要它是 $180^{\circ}$ 的奇数倍，所以 $\theta=\dfrac{180^{\circ}(2k+1)}{n-m}$（$k$ 取遍整数时，正负号只是把次序倒过来）。
> 出发点：$n-m\ge2$ 时，$D+KN$ 的 $s^{n-1}$ 项只来自 $D$（$D$ 的最高次系数取成 1），所以闭环极点之和总等于开环极点之和 $\sum p_j$，不随 $K$ 变（$s^{n-1}$ 项的系数取负号就是所有根之和）。
> $K$ 很大时，$m$ 个闭环极点靠近开环零点，和约是 $\sum z_i$；剩下 $n-m$ 个沿均匀分布的方向往外走，位移加起来约是零，它们的平均位置 $\dfrac{\sum p_j-\sum z_i}{n-m}$ 就是渐近线的公共起点。

> [!success] 考场答案
> - **Definition**: the root locus is the **path of the closed-loop poles** in the $s$-plane, i.e. the roots of $1+KG(s)H(s)=0$, as the **gain $K$ varies from 0 to $\infty$**; it shows how stability and the transient response change with $K$ (the open loop $KGH$ has $n$ poles $p_j$ and $m$ zeros $z_i$).
> - **Start and end**: there are $n$ branches (one per **open-loop pole**); each **starts at an open-loop pole** ($K=0$) and **ends at an open-loop zero or at infinity** ($K\to\infty$).
> - **Symmetry**: the locus is **symmetric about the real axis** (complex poles occur in conjugate pairs).
> - **Real axis**: a real-axis point is on the locus if the **number of real poles and zeros to its right is odd**.
> - **Asymptotes**: the $n-m$ branches going to infinity follow asymptotes at angles $\dfrac{180^{\circ}(2k+1)}{n-m}$ from $\sigma_a=\dfrac{\sum p_j-\sum z_i}{n-m}$; other features are **breakaway/break-in points** and **imaginary-axis crossings** (critical gain).

### Tutorial A Q2(d)：判点与分离点

> (d) Consider the below system shown in Figure Q2d.
> i.) Find whether the point, s = -1+j1 is on the root locus of the above system. [4]
> ii.) For the same system, find the break-in/breakaway point of the root locus without using differentiation. [4]

Tutorial A 的 Figure Q2d：
![[Tutorial A Figure Q2d.png]]
单位负反馈，$H=1$，开环就是方框里的式子：$\dfrac{K(s+1)(s+2)}{(s+3)(s+4)}$。
$K$ 提出来以后 $G=\dfrac{(s+1)(s+2)}{(s+3)(s+4)}$：开环零点 $-1$、$-2$，开环极点 $-3$、$-4$。

#### (i) 判断一个点在不在根轨迹上

问一个点**在不在根轨迹上**，就是查相角条件：$\angle GH$ 是不是 $180^{\circ}$ 的奇数倍；写出每个箭头的角和总角，再下结论（**要记住**）。
这里的点是 $s=-1+j1$。
因子 $s+3=s-(-3)$ 就是从极点 $-3$ 画到 $s$ 的箭头，它的角就是箭头和正实轴的夹角。
下图红色箭头从极点 × 出发，绿色箭头从零点 ○ 出发：
![[答案 A 判点的四个向量.png]]

| 因子 | 从哪里画到 $s$ | 箭头（$s$ 减起点） | 角 |
| --- | --- | --- | --- |
| $s+1$ | 零点 $-1$ | $j1$ | $90^{\circ}$ |
| $s+2$ | 零点 $-2$ | $1+j1$ | $45^{\circ}$ |
| $s+3$ | 极点 $-3$ | $2+j1$ | $\arctan\dfrac{1}{2}=26.57^{\circ}$ |
| $s+4$ | 极点 $-4$ | $3+j1$ | $\arctan\dfrac{1}{3}=18.43^{\circ}$ |

零点的角相加，再减去极点的角：$90^{\circ}+45^{\circ}-26.57^{\circ}-18.43^{\circ}=90^{\circ}$，不是 $180^{\circ}$ 的奇数倍，所以不在根轨迹上。
不在就到此为止，幅值条件用不上。

#### (ii) 不求导找分离点、会合点

要实轴上的**分离点和会合点**，限定**不用求导**（without using differentiation）。
先用实轴规则定它们在哪一段，再用一条现成的规则列方程，代数解出来。

整条根轨迹是下图的蓝线，两个黑色菱形就是要求的点（橙色方块是 (i) 的 $-1+j1$，不在蓝线上）：
![[答案 A 根轨迹 Q2d.png|560]]
**第 1 步，定段。** 实轴上右边的零点、极点一共奇数个的段属于根轨迹：
- $-4$ 到 $-3$ 之间，右边有 $-3$、$-2$、$-1$ 三个，属于；两头都是极点，从两个 × 出发的极点相向走、碰头后离开实轴，这里有**分离点**。
- $-3$ 到 $-2$ 之间，右边有两个，不属于。
- $-2$ 到 $-1$ 之间，右边只有 $-1$，属于；两头都是零点，两个极点从实轴外回到这里、再分头走向两个 ○，这里有**会合点**。

**第 2 步，列方程。** 分离点、会合点满足：每个零点一项加起来，等于每个极点一项加起来（$\sigma$ 是实轴上的点）（**要记住**）：
$$
\sum_i\frac{1}{\sigma-z_i}=\sum_j\frac{1}{\sigma-p_j}
\qquad\Longrightarrow\qquad
\frac{1}{\sigma+1}+\frac{1}{\sigma+2}=\frac{1}{\sigma+3}+\frac{1}{\sigma+4}
$$
这条规则里没有求导：考场上直接写出来、代数求解，就满足题目"不用求导"的限制。

> [!example]- 这条规则的来历
> 实轴上的点 $\sigma$ 在根轨迹上时，$1+K\dfrac{N(\sigma)}{D(\sigma)}=0$，所以 $K=-\dfrac{D(\sigma)}{N(\sigma)}$；这题 $N=(\sigma+1)(\sigma+2)$，$D=(\sigma+3)(\sigma+4)$。
> $-4$ 到 $-3$ 这段：两头 $D=0$，$K=0$；中间 $K$ 为正，先增大再减小，分离点是这段上 $K$ 最大的点。
> $-2$ 到 $-1$ 这段：两头 $N=0$，$K$ 趋于无穷；中间 $K$ 先减小再增大，会合点是这段上 $K$ 最小的点。
> 最大、最小的地方，$K$ 对 $\sigma$ 的导数为零：$\Bigl(-\dfrac{D}{N}\Bigr)'=-\dfrac{D'N-DN'}{N^{2}}=0$，即 $\dfrac{D'}{D}=\dfrac{N'}{N}$。
> $D'=(\sigma+4)+(\sigma+3)$，所以 $\dfrac{D'}{D}=\dfrac{1}{\sigma+3}+\dfrac{1}{\sigma+4}$；同样 $\dfrac{N'}{N}=\dfrac{1}{\sigma+1}+\dfrac{1}{\sigma+2}$；两者相等，就是第 2 步的方程。

**第 3 步，解方程。** 两边各自通分：$\dfrac{2\sigma+3}{(\sigma+1)(\sigma+2)}=\dfrac{2\sigma+7}{(\sigma+3)(\sigma+4)}$。
交叉相乘，$(\sigma+3)(\sigma+4)=\sigma^{2}+7\sigma+12$，$(\sigma+1)(\sigma+2)=\sigma^{2}+3\sigma+2$：
- 左边 $(2\sigma+3)(\sigma^{2}+7\sigma+12)=2\sigma^{3}+17\sigma^{2}+45\sigma+36$。
- 右边 $(2\sigma+7)(\sigma^{2}+3\sigma+2)=2\sigma^{3}+13\sigma^{2}+25\sigma+14$。

$\sigma^{3}$ 消掉，移项得 $4\sigma^{2}+20\sigma+22=0$，即 $2\sigma^{2}+10\sigma+11=0$。
求根公式：$\sigma=\dfrac{-10\pm\sqrt{100-88}}{4}=\dfrac{-5\pm\sqrt{3}}{2}$，即 $-3.366$ 和 $-1.634$。

**第 4 步，对号入座。** $-3.366$ 在 $-4$ 到 $-3$ 之间，是分离点；$-1.634$ 在 $-2$ 到 $-1$ 之间，是会合点。

**要记住**：相角条件：零点箭头的角之和 − 极点箭头的角之和 $=180^{\circ}(2k+1)$；分离点、会合点：$\sum\dfrac{1}{\sigma-z_i}=\sum\dfrac{1}{\sigma-p_j}$。

> [!success] 考场答案
> (i)
> - Open-loop zeros $-1$, $-2$ and poles $-3$, $-4$; the vectors from them to $s=-1+j1$ are:
>
> | Factor | From | Vector | Angle |
> | --- | --- | --- | --- |
> | $s+1$ | zero $-1$ | $j1$ | $90^{\circ}$ |
> | $s+2$ | zero $-2$ | $1+j1$ | $45^{\circ}$ |
> | $s+3$ | pole $-3$ | $2+j1$ | $26.57^{\circ}$ |
> | $s+4$ | pole $-4$ | $3+j1$ | $18.43^{\circ}$ |
>
> - $\angle G(s)H(s)=90^{\circ}+45^{\circ}-26.57^{\circ}-18.43^{\circ}=90^{\circ}$, **not an odd multiple of $180^{\circ}$**, so the **angle condition fails**: $s=-1+j1$ is **not on the root locus**.
>
> (ii)
> - Real-axis segments of the locus: $[-4,-3]$ (between two poles: **breakaway**) and $[-2,-1]$ (between two zeros: **break-in**).
> - Without differentiation, use $\sum\dfrac{1}{\sigma-z_i}=\sum\dfrac{1}{\sigma-p_j}$: $\dfrac{1}{\sigma+1}+\dfrac{1}{\sigma+2}=\dfrac{1}{\sigma+3}+\dfrac{1}{\sigma+4}$, so $\dfrac{2\sigma+3}{(\sigma+1)(\sigma+2)}=\dfrac{2\sigma+7}{(\sigma+3)(\sigma+4)}$.
> - Cross-multiplying: $2\sigma^{3}+17\sigma^{2}+45\sigma+36=2\sigma^{3}+13\sigma^{2}+25\sigma+14$, i.e. $2\sigma^{2}+10\sigma+11=0$, so $\sigma=\dfrac{-5\pm\sqrt{3}}{2}$.
> - **Breakaway point** $\sigma=-3.366$ (on $[-4,-3]$); **break-in point** $\sigma=-1.634$ (on $[-2,-1]$).

> 讲义里的详细版：[[A-III 增益、根轨迹与系统特性#2.2 起点是开环极点，终点是开环零点|起点是开环极点，终点是开环零点]]、[[A-III 增益、根轨迹与系统特性#3.3 例：判断两个点|例：判断两个点]]、[[A-III 增益、根轨迹与系统特性#3.4 实轴上哪些段属于根轨迹|实轴上哪些段属于根轨迹]]、[[A-III 增益、根轨迹与系统特性#4.1 分离点与会合点|分离点与会合点]]。
