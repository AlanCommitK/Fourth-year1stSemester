---
status: 已完成
---

# 题目 A 反馈与稳定性

> [!info] 这篇怎么用
> 收 Part A（讲义 A-I、A-II、A-III）的题：2022–2025 四份期末卷里的全部小问（99 分），加 Tutorial A 的全部小问。
> 同一类题放在一节，节首写考过哪几问、怎么答；题型按考过的分值从高到低排，Tutorial 的题不计分。
> 每道题先放英文原题和分值，再放考场答案；考场答案里加粗的短语是得分要点，后面的中文只补理由和易错点。

## 题目一览

| 题型 | 考过的题 | 共几分 | 回讲义哪一节看 |
| --- | --- | --- | --- |
| A1 闭环方框图：认部件、标注、说明闭环怎样工作 | 2022 卷 Q1(b) 4 分；2025 卷 Q1(a) 4 分、Q1(b) 6 分；2023 卷 Q1(a)(i) 4 分、(ii) 6 分；2024 卷 Q1(a)(i) 4 分、(ii) 6 分 | 34 | [[A-I 控制系统导论#3.1 部件和信号的名字\|A-I 3.1]]、[[A-I 控制系统导论#3.2 闭环怎样一圈圈地工作\|A-I 3.2]]、[[A-I 控制系统导论#3.3 例：人在回路里\|A-I 3.3]] |
| A2 线性与时不变 | 2022 卷 Q1(a) 6 分、Q1(c) 6 分；2024 卷 Q2(a) 5 分 | 17 | [[A-II 系统响应与稳定性#2.1 线性：叠加原理\|A-II 2.1]]、[[A-II 系统响应与稳定性#2.2 检验一个方程是不是线性\|A-II 2.2]]、[[A-II 系统响应与稳定性#2.3 时不变\|A-II 2.3]] |
| A3 扰动与抗扰 | 2023 卷 Q1(b) 4 分；2025 卷 Q1(c) 6 分、Q1(d) 4 分；Tutorial A Q1(a)(i)(ii) | 14 | [[A-I 控制系统导论#4.2 抗扰\|A-I 4.2]]、[[A-I 控制系统导论#4.3 电熨斗里的扰动\|A-I 4.3]]、[[A-I 控制系统导论#4.4 怎样把扰动的影响压小\|A-I 4.4]]、[[A-I 控制系统导论#4.5 恒温器的一次开窗\|A-I 4.5]] |
| A4 零极点、稳定性与设计建议 | 2023 卷 Q1(c) 6 分、Q3(d) 3 分；2025 卷 Q3(b)(iii) 5 分 | 14 | [[A-II 系统响应与稳定性#4.5 画零极点图并判稳\|A-II 4.5]]、[[A-II 系统响应与稳定性#4.6 用极点指导设计\|A-II 4.6]]、[[A-II 系统响应与稳定性#5.6 增益不进特征多项式的情形\|A-II 5.6]] |
| A5 控制目标、跟踪、调节器与伺服系统 | 2022 卷 Q1(d) 4 分；2024 卷 Q1(b)(i) 3 分、(ii) 3 分 | 10 | [[A-I 控制系统导论#3.4 控制目标\|A-I 3.4]]、[[A-II 系统响应与稳定性#1.2 调节器与伺服系统\|A-II 1.2]]、[[A-II 系统响应与稳定性#1.3 跟踪在自适应巡航里的表现\|A-II 1.3]] |
| A6 频率响应 | 2024 卷 Q2(b)(iii) 6 分 | 6 | [[A-II 系统响应与稳定性#6.2 幅值和相位怎么算\|A-II 6.2]]、[[A-II 系统响应与稳定性#例：RLC 电路的频率响应\|A-II 6.2 的 RLC 例]] |
| A7 方框图化简：开环与闭环传递函数 | 2024 卷 Q1(c) 4 分；Tutorial A Q2(a)(b)、Q1(b)(i)(ii) | 4 | [[A-II 系统响应与稳定性#3.4 方框图怎样化简\|A-II 3.4]] |
| A8 Routh 阵列与稳定范围 | Tutorial A Q1(b)(iii)–(vi)、Q1(d)(i) | 0 | [[A-II 系统响应与稳定性#5.3 阵列的构造\|A-II 5.3]]、[[A-II 系统响应与稳定性#5.5 带参数的稳定范围\|A-II 5.5]] |
| A9 微分控制 | Tutorial A Q1(c)(i)–(iii)、Q1(d)(ii) | 0 | [[A-II 系统响应与稳定性#3.4 方框图怎样化简\|A-II 3.4]]、[[A-III 增益、根轨迹与系统特性#7 加一个零点，轨迹往左弯\|A-III 7]] |
| A10 根轨迹 | Tutorial A Q2(c)、Q2(d)(i)(ii) | 0 | [[A-III 增益、根轨迹与系统特性#2.3 根轨迹\|A-III 2.3]]、[[A-III 增益、根轨迹与系统特性#4.2 用相角条件判一个点\|A-III 4.2]]、[[A-III 增益、根轨迹与系统特性#4.3 实轴上哪些段属于轨迹\|A-III 4.3]]、[[A-III 增益、根轨迹与系统特性#5.1 分离点与会合点\|A-III 5.1]] |

## A1 闭环方框图：认部件、标注、说明闭环怎样工作

这类题四份卷的 Q1 年年都考，共 7 问 34 分：照图标注考过 2022 卷 Q1(b)、2025 卷 Q1(a)，说明闭环（closed-loop）运行考过 2025 卷 Q1(b)，从一段文字里认部件、画方框图（block diagram）、说明闭环运行考过 2023 卷 Q1(a)、2024 卷 Q1(a)。
部件和信号的名字回 [[A-I 控制系统导论#3.1 部件和信号的名字|A-I 3.1]] 看。

**怎么答**：
1. 认方框：按每个方框在回路里做的事认四个部件。
	被控的量所属的对象是过程（process），直接改变这个量的是执行器（actuator），把这个量测出来的是传感器（sensor），根据测量值做决定的是控制器（controller）。
2. 认线：进入求和点（summing junction，方框图里的 Σ 或带叉的圆）、标 + 的线是设定值（desired output），从求和点出来的线是误差信号（error signal）。
	控制器到执行器的线是控制信号（control signal），过程之后的线是实际输出（actual output），传感器之后回到求和点的线是反馈（feedback）。
3. 只有文字没有图时，依次问"什么量被控制、谁直接改变它、谁把它测出来、谁据此做决定"，找出四个部件，再画方框图。
	题干没写出传感器或比较环节时，答案第一行先写一句 Assumption 补上。
4. 说明闭环运行时沿回路走一圈：给定、测量、比较、决策、执行、重复，每一步写清哪个部件对哪个量做了什么。
5. 最后一句点明回路是负反馈（negative feedback），并说明为什么是闭环：实际输出被测出来送回去，决定下一步的动作。

### 2022 卷 Q1(b)：室温控制，抄图标注（4 分）

> Consider the control system shown in Figure Q1b.
> Copy the above Figure Q1b into your answer book, labelling the desired output, actual output, process, feedback, error signal, sensor, actuator and control signal. [4]

卷面上的 Figure Q1b：
![[真题 2022 卷 Figure Q1b.png]]

**考场答案**：先把 Figure Q1b 抄进答题本，再按下图标出八个名字：
![[A-I 2022 卷 Q1b 标注答案.png]]
图里加粗的八个名字是题目要求标的，灰色的 controller 题目没有要求，顺带标出。
八个名字各标在哪里：
- **desired output**: the input arrow on the left, entering the summing junction with + (the set temperature).
- **error signal**: the signal leaving the summing junction.
- **control signal**: the signal from the correction element (the switch) to the heating element.
- **actuator**: the heating element.
- **process**: the room.
- **actual output**: the output arrow on the right (the room temperature).
- **sensor**: the temperature measurement block.
- **feedback**: the measured temperature returned from the sensor to the summing junction.

**说明**：
- 方框里的字要自己认成部件：Correction element, the switch 是控制器，Heating element 是执行器，The room 是过程，Temperature measurement 是传感器。
- 开关是控制器的依据：开关之前的线是 error signal，开关通往 Heating element 的线是 control signal，开关夹在两者之间，做的是"由误差决定通断"。
- sensor 标在方框旁，feedback 标在传感器之后、回到求和点的那段线旁；把 feedback 写进方框是常见的错。

### 2025 卷 Q1(a)(b)：电熨斗，抄图标注与闭环运行（10 分）

> (a) A control system of an automatic electric iron, which acts as a closed-loop system, is shown in Figure Q1a.
> Copy the above Figure Q1a into your answer book, labelling the control signal, desired output, process and actuator. [4]
> (b) Describe the closed-loop operation of the system shown in Figure Q1a. [6]

卷面上的 Figure Q1a：
![[真题 2025 卷 Figure Q1a.png]]

**考场答案**：
(a) 先把 Figure Q1a 抄进答题本，再按下图标出四个名字：
![[A-I 2025 卷 Q1a 标注答案.png]]
图里加粗的四个名字是题目要求标的，灰色的是顺带标出的。
四个名字各标在哪里：
- **desired output**: the input arrow on the left, entering the summing junction with + (the set temperature).
- **control signal**: the signal from the temperature regulator to the electric coil.
- **actuator**: the electric coil.
- **process**: the sole plate of the iron.

(b) 沿回路走一圈，每一步写成一句：
- The **desired temperature** is set (for example with the temperature dial) and enters the **summing junction** as the **desired output (reference input)**.
- The **temperature sensor** measures the **actual temperature of the sole plate** and **feeds it back** to the summing junction.
- The junction subtracts the measured temperature from the desired temperature to give the **error signal**.
- The **temperature regulator (controller)** converts the error into a **control signal**: if the plate is too cold, the error is positive and the coil is switched on or its power is raised; if the plate is too hot, the coil is switched off or its power is lowered.
- The **electric coil (actuator)** heats the **sole plate (process)**, so the **actual temperature** changes.
- The loop repeats continuously, so the temperature is **held close to the desired value**; a **disturbance** such as cold fabric moves the temperature, appears as an error and is **corrected automatically**.
	This is **negative feedback**.

**说明**：
- 方框里的字认成部件：Temperature regulator 根据误差决定通电多少，是控制器；electric coil 通电发热，是执行器；sole plate of iron 的温度是被控的量，是过程；Temperature sensor 是传感器。
- (b) 问的是 Figure Q1a 这个系统，六句里每一句都写出电熨斗的具体部件；六步的来由回 [[A-I 控制系统导论#3.2 闭环怎样一圈圈地工作|A-I 3.2]] 看。

### 2023 卷 Q1(a)：键盘玩游戏，认部件、画方框图、说明闭环运行（10 分）

> A person is playing a video game on their laptop using the arrow keys on the keyboard.
> (i) The system above can be seen as a control system.
> Identify the controller, actuator, process and sensor for this system. [4]
> (ii) Draw a block diagram for the control system described and explain its closed-loop operation. [6]

**考场答案**：
(i) 四个部件：
- **Controller**: the player's **brain**, which compares where the character is with where it should be and decides which arrow key to press.
- **Actuator**: the player's **fingers pressing the arrow keys**, which turn the decision into a movement command for the game.
- **Process**: the **game character on the screen**, whose position the commands change.
- **Sensor**: the player's **eyes**, which observe the actual position on the screen.

(ii) 先画方框图：
![[A-I 2023 卷 Q1a 游戏的方框图.png]]
再说明闭环运行：
- The player has a **desired position** for the character, which is the **desired output (reference input)**.
- The **eyes (sensor)** observe the **actual position** on the screen and **feed it back**.
- The desired and actual positions are compared at the **summing junction** (in practice the brain makes this comparison) to give the **error**, and the **brain (controller)** decides which key to press and for how long (the **control signal**).
- The **fingers and arrow keys (actuator)** send the command, and the **game character (process)** moves.
- The new position is observed again and the **loop repeats until the error is close to zero**; if the character overshoots, the **opposite key** is pressed (**negative feedback**).
- Because the **actual output is measured and fed back** to decide the next action, the system is **closed-loop**.

**说明**：
- 部件的划法不唯一：把屏幕加眼睛一起当传感器、把整个键盘当执行器、把整个游戏当过程，都说得通；答案里写明每个部件在回路里做什么，几种划法都自洽。
	划法的判断标准回 [[A-I 控制系统导论#3.3 例：人在回路里|A-I 3.3]] 看。
- 方框图把比较画成单独的 Σ，人玩游戏时比较由大脑完成；答案里用括号写明比较由大脑完成，方框图和文字就不矛盾。

### 2024 卷 Q1(a)：智能灯，认部件、画方框图、说明闭环运行（10 分）

> A person is controlling a smart home lighting system using a smartphone app.
> (i) The system above can be seen as a control system.
> Identify the controller, actuator, process, and sensor for this system. [4]
> (ii) Describe its closed-loop operation.
> Support your answer with a block diagram. [6]

**考场答案**：
题干没有写传感器，也没有写由谁比较，答案开头先写一句假设：
- **Assumption**: the system has a **light sensor**, and the **app with its smart-home hub** automatically keeps the room at the brightness the user sets.

(i) 四个部件：
- **Controller**: the **smartphone app with the smart-home hub**, which holds the desired brightness set by the user, receives the measured brightness from the light sensor, and works out the dimming command.
- **Actuator**: the **smart bulb and dimmer**, which change the light output.
- **Process**: the **room being lit**, whose brightness is the controlled output.
- **Sensor**: the **light sensor**, which measures the actual brightness.

(ii) 先画方框图：
![[A-I 2024 卷 Q1a 智能灯的方框图.png]]
红色箭头是扰动（disturbance）：日光让房间亮度偏离设定值。
再说明闭环运行：
- The user sets the **desired brightness** in the app, and it is sent to the hub as the **desired output (reference input)**.
- The **light sensor** measures the **actual brightness** of the room and **feeds it back** to the hub.
- The hub compares the desired and measured brightness (the summing junction in the diagram) to get the **error**, and computes a **control signal** (a dimming command).
- The **smart bulb and dimmer (actuator)** change the light output, so the **room brightness (process)** changes.
- If a **disturbance** such as daylight changes the brightness, the sensor detects it, an error appears, and the hub **adjusts the bulb to bring the brightness back** to the desired value.
- Because the measured brightness is **fed back and used to adjust the bulb**, the system is **closed-loop**.

**说明**：
- 考场答案按自动调光写，要加光传感器的假设；人在回路里的读法不用加假设，结构与 2023 卷玩游戏相同。
	两种读法都自洽，选一种写到底，不要在同一份答案里混用。

> [!note]- 另一种读法：人在回路里，用眼睛看亮度、用 App 调
> 题干说 a person is controlling，也可以把人放进回路，各个角色是：
> - 设定值：人想要的亮度。
> - 传感器：人的眼睛，看房间现在有多亮。
> - 控制器：人的大脑，比较想要的亮度和看到的亮度，决定怎么调。
> - 执行器：App 加智能灯，App 把调节命令发给灯，灯改变发光。
> - 过程：被照亮的房间，实际输出是房间的亮度。
>
> 方框图的连接方式不变，方框里的名字换成列出的这几个角色。
> 按这种读法作答，开头写明依据的是哪一种读法。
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
> - The person operates the **app**, and the **smart lights (actuator)** change their output, so the **room brightness (process)** changes.
> - The person looks again and repeats until the error is close to zero: if the room is too bright the setting is lowered, if too dim it is raised (**negative feedback**).
> - Because the **actual brightness is observed and fed back** to decide the next adjustment, the system is **closed-loop**.

## A2 线性与时不变

这类题考过 3 问 17 分：2022 卷 Q1(a) 描述线性时不变（linear time-invariant，LTI）系统的两条特性，2022 卷 Q1(c) 证明一个方程非线性（non-linear）并检验齐次性（homogeneity），2024 卷 Q2(a) 用 $y=\dot{x}$ 说明什么是线性关系。
检验一个方程是不是线性，做法回 [[A-II 系统响应与稳定性#2.2 检验一个方程是不是线性|A-II 2.2]] 看。

**怎么答**：
1. 先写定义：把系统记作 $y=T[x]$（输入 $x$ 经系统得到输出 $y$），线性（linear）就是满足叠加原理（superposition）。
	叠加原理含两条，两条都写成式子：可加性（additivity）$T[x_1+x_2]=T[x_1]+T[x_2]$，齐次性 $T[cx]=c\,T[x]$。
2. 拿到一个方程，先定输入和输出：外部给定的是输入，要解出的是输出；再用"输入为零时输出是否为零"快筛。
3. 证明非线性：把齐次性、可加性各代一遍，写出两边之差；再取一组具体的数，算出两边不相等，作为反例。
4. 证明线性：两条都从定义推出来（例如求导对和、对常数倍都成立），再用一组数验算。
5. 时不变：写出"输入延迟 $t_0$，输出也只延迟 $t_0$"的式子；对微分方程，看各项系数是不是常数，再给一个系数含 $t$ 的反例。

### 2022 卷 Q1(a)：LTI 系统的两条特性（6 分）

> Describe two characteristics of linear time-invariant (LTI) systems with appropriate examples or/and equations. [6]

**考场答案**：
- **Characteristic 1: linearity (superposition).**
	The response to a **sum of inputs** is the **sum of the individual responses** (**additivity**), and **scaling the input scales the output by the same factor** (**homogeneity**): $T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$.
	Example: a spring whose extension $y=x/k$ is proportional to the applied force $x$; a counter-example is $y=x^{2}$.
- **Characteristic 2: time invariance.**
	The system's **parameters do not change with time**, so a **delayed input produces the same output, delayed by the same amount**: if $x(t)\to y(t)$, then $x(t-t_0)\to y(t-t_0)$.
	Example: $\dot{y}+3y=x$ has **constant coefficients**, so it is time-invariant; an amplifier whose gain grows with time, $y(t)=t\,x(t)$, is linear but **time-varying**.

**说明**：
- 6 分按两条特性各 3 分准备：每条写出说法、式子、例子三样。
- 线性和时不变就是 LTI 名字里的两条；想多保一条，可以补卷积特性：
	**Convolution**: the output is the **convolution of the input with the impulse response**, $y(t)=\int_{-\infty}^{\infty}h(\tau)\,x(t-\tau)\,\mathrm{d}\tau$, so $h(t)$ **fully describes** the system.
	卷积怎样从线性和时不变推出来，回 [[A-II 系统响应与稳定性#3.1 冲激响应和卷积|A-II 3.1]] 看。

### 2022 卷 Q1(c)：y = x·dx/dt + a，证明非线性并检验齐次性（6 分）

> A system is modelled by the differential equation:
> $$
> y = x\frac{dx}{dt} + a
> $$
> Show that the system is non-linear.
> Also, check the homogeneity of the system. [6]

**考场答案**：
- A linear system must satisfy **superposition**: **homogeneity** $T[cx]=c\,T[x]$ and **additivity** $T[x_1+x_2]=T[x_1]+T[x_2]$.
	Take $x$ as the input and $y$ as the output.
- **Homogeneity**: for the input $cx$ the output is $y_c=(cx)\dfrac{d(cx)}{dt}+a=c^{2}x\dot{x}+a$, but $c\,y=c\,x\dot{x}+c\,a$.
	Their difference is $y_c-c\,y=(c-1)(c\,x\dot{x}-a)\neq0$ in general, so the system is **not homogeneous**.
- **Additivity**: for the input $x_1+x_2$ the output is $x_1\dot{x}_1+x_2\dot{x}_2+x_1\dot{x}_2+x_2\dot{x}_1+a$, with the **cross terms** $x_1\dot{x}_2+x_2\dot{x}_1$ and a single $a$.
	But $T[x_1]+T[x_2]=x_1\dot{x}_1+x_2\dot{x}_2+2a$, so the system is **not additive**.
- Therefore the system is **non-linear**: the **product term** $x\,dx/dt$ is quadratic in the input, and the **constant** $a$ gives a non-zero output for zero input.
- **Numerical check**: with $a=4$, $x=t$ and $c=3$, the output for $cx=3t$ is $9t+4=13$ at $t=1$, but $c\,y=3(t+4)=15$ at $t=1$.

**说明**：
- 证非线性只要一条不成立就够，但题目点名要检验齐次性，齐次性要单独写出推导和结论。
- 两边之差 $(c-1)(c\,x\dot{x}-a)$ 只在 $c=1$ 时恒为零，而齐次性要求对任意 $c$ 成立。
- $a=0$ 时常数项消失，乘积项 $x\dot{x}$ 仍让系统非线性：非线性有乘积项和常数两个来源，答案里两个都要点到。

### 2024 卷 Q2(a)：用 y = dx/dt 说明线性关系（5 分）

> Describe what it means for a system to have a linear relationship between its input and output.
> Illustrate your explanation using the example function $y=\dot{x}$. [5]

**考场答案**：
- A system is **linear** if it satisfies the **principle of superposition**: **additivity**, $T[x_1+x_2]=T[x_1]+T[x_2]$, and **homogeneity (scaling)**, $T[cx]=c\,T[x]$ for any constant $c$.
	Together: $T[c_1x_1+c_2x_2]=c_1T[x_1]+c_2T[x_2]$.
- For $y=\dot{x}$: **additivity** holds because $\dfrac{d}{dt}(x_1+x_2)=\dot{x}_1+\dot{x}_2$, and **homogeneity** holds because $\dfrac{d}{dt}(cx)=c\,\dot{x}$.
	Hence $y=\dot{x}$ is **linear**.
- **Numerical check**: $x_1=t^{2}$ and $x_2=3t$ give $\dot{x}_1+\dot{x}_2=2t+3$, and $\dfrac{d}{dt}(t^{2}+3t)=2t+3$; scaling $x_1$ by 4 gives $\dfrac{d}{dt}(4t^{2})=8t=4\times2t$.

**说明**：
- Describe what it means 要的是定义：可加性、齐次性两条写成式子，再落到 $y=\dot{x}$ 上逐条验证；只写一句"求导是线性运算"不够。
- 输入为零时输出为零（零的导数是零），$y=\dot{x}$ 通过快筛；2022 卷 Q1(c) 的方程有常数 $a$，过不了快筛。
	$y=x^{2}$、$y=x+5$、$y=\int_{0}^{t}x(\tau)\,\mathrm{d}\tau$ 等几种关系线性与否的对照，回 [[A-II 系统响应与稳定性#2.1 线性：叠加原理|A-II 2.1]] 看。

## A3 扰动与抗扰

这类题考过 3 问 14 分：2023 卷 Q1(b) 解释抗扰（disturbance rejection）并举例，2025 卷 Q1(c) 说出电熨斗的两个扰动和它们的影响，2025 卷 Q1(d) 提一种减小扰动影响的设计方法；Tutorial A Q1(a) 拿恒温器（thermostat）问同一件事，还问完美抗扰为什么仍可能让住户不满意。
抗扰的含义回 [[A-I 控制系统导论#4.2 抗扰|A-I 4.2]] 看。

**怎么答**：
1. 定义抗扰：出现扰动时，输出仍保持在设定值附近，偏离小、恢复快。
	扰动是控制器不能选择、会把输出推离设定值的输入，可以来自外部，也可以来自内部。
2. 举例时写全一条因果链：扰动是什么，输出往哪边偏，传感器测到偏差以后控制器怎样调整，输出怎样回到设定值附近。
3. 找扰动问两件事：什么改变了过程的热量（或能量）收支，什么改变了执行器的输出；每个扰动都写出它对输出的影响和对使用的后果。
4. 压小扰动的影响以反馈为主，常写三种办法：
	- 加大回路增益（loop gain，信号绕回路一圈、沿途各方框增益的乘积），受稳定性限制，不能无限加大。
	- 加积分作用（integral action），消除常值扰动留下的静差（steady-state error，输出稳定以后仍残留的误差）。
	- 能测到的扰动再加前馈（feedforward），在扰动影响输出之前就补偿。
5. 点明闭环不需要知道扰动的原因，只看测得的误差；要定量时写"扰动在输出上的残留被 $1+L$ 除，$L$ 是回路增益"。

### 2023 卷 Q1(b)：解释抗扰并举例（4 分）

> Explain what is meant by disturbance rejection in a control system.
> Illustrate your answer with an appropriate example. [4]

**考场答案**：
- **Disturbance rejection** is the ability of a control system to **keep the output at (or close to) the desired value despite disturbances**, which are unwanted internal or external inputs that push the output away.
- **Example: a room thermostat.**
	Opening a window lets cold air in (the **disturbance**), so the room temperature falls.
- The **sensor detects the drop**, the **error** becomes positive, and the controller **increases the heater power**.
- The room temperature **returns to (or close to) the setpoint**, so the effect of the disturbance is rejected.

**说明**：
- 定义和例子各占一半篇幅：例子要写完扰动、偏离、测到、纠正这条因果链，只说"开窗是扰动"不够。

### 2025 卷 Q1(c)：电熨斗的两个扰动（6 分）

> What potential disturbances can affect the temperature control performance of an automatic electric iron?
> State two such disturbances and explain how they might impact its operation? [6]

**考场答案**：
- **Disturbance 1: cold or damp fabric.**
	It **draws heat away from the sole plate**, so the plate temperature **falls below the set value** and the fabric is not ironed properly.
	The sensor detects the drop, so the regulator keeps the coil on for longer (or raises its power) until the loss is made up.
- **Disturbance 2: supply-voltage fluctuation.**
	The **power of the electric coil changes with the voltage**, so the plate temperature **moves above or below the set value**; too high a temperature can **scorch the fabric**, too low a temperature gives **poor ironing**.
	The regulator detects the change in temperature and **adjusts the coil's power or on-time** to bring it back.

**说明**：
- 每个扰动写三件事：扰动是什么，怎样改变底板温度，对熨烫的后果和控制器怎样纠正。
- 另外可答的扰动：室温低或有风（low ambient temperature or draughts），散热变快；蒸汽或喷水（steam or water spray），带走热量；影响和控制器的反应与考场答案里的两条同类。
	两类扰动的来源回 [[A-I 控制系统导论#4.3 电熨斗里的扰动|A-I 4.3]] 看。

### 2025 卷 Q1(d)：减小扰动影响的设计方法（4 分）

> Suggest a suitable control system design approach to minimise the impact of disturbances affecting the temperature control performance of an electric iron, and briefly explain how it compensates for them. [4]

**考场答案**：
- Use **feedback (closed-loop) control with a PI or PID controller** acting on the measured sole-plate temperature.
- Any disturbance that moves the temperature produces an **error**; the controller **changes the coil power to cancel it**, so the temperature returns to the set value.
- A **higher controller gain** (within the limit set by stability) **reduces the effect of a disturbance** on the temperature, and **integral action removes the steady-state error** left by a constant disturbance such as a cold load.
- A **feedforward** term can be added: a measurable disturbance such as a supply-voltage change is **compensated as soon as it occurs**, before the temperature is affected.

**说明**：
- 电熨斗本来就是闭环，答案的重点是把闭环的抗扰能力做大；前馈只能补偿测得到、影响已知的扰动，所以放在最后作补充。
- PI 控制器（proportional-integral controller）是比例作用（proportional action）加积分作用，PID 控制器（proportional-integral-derivative controller）再加微分作用（derivative action）。
	三种控制作用各做什么，回 [[A-I 控制系统导论#4.4 怎样把扰动的影响压小|A-I 4.4]] 看。

### Tutorial A Q1(a)：恒温器的抗扰，以及完美抗扰为什么还不够

> A room thermostat is used to maintain a comfortable indoor temperature despite changes in occupancy and weather conditions.
> (a) (i) Explain the concept of disturbance rejection in the context of a room thermostat.
> Provide two examples of disturbances and discuss how the control system responds to them. [3]
> (ii) A thermostat that perfectly rejects disturbances may still be considered unsatisfactory by occupants.
> Explain why this might occur and suggest one improvement to the control strategy. [2]

**考场答案**：
(i) 抗扰的含义、两个扰动和系统的响应：
- **Disturbance rejection** means that the thermostat loop **keeps the room temperature at the setpoint despite disturbances**, i.e. inputs that the controller does not choose, such as the weather or the number of occupants.
- **Example 1: a drop in the outdoor temperature** (or an open window) increases the heat loss.
	The temperature **falls**, the **error $e=r-y$ becomes positive**, and the controller **increases the heating** until the temperature returns to the setpoint.
- **Example 2: more occupants** (or direct sunlight) add heat.
	The temperature **rises**, the error becomes negative, and the controller **reduces or switches off the heating**.
- The loop does not need to know the cause: any disturbance shows up as a **change in the measured temperature**, and **feedback** corrects it; its effect on the output is reduced by the factor $1+L$, where $L$ is the loop gain.

(ii) 不满意的原因和一项改进：
- Disturbance rejection only constrains the **measured air temperature**, not how comfortable the room feels or how the heater behaves.
- With **on–off control** the heater **switches frequently**, so the occupants notice **noise and temperature swings** around the setpoint; the sensor also **does not capture comfort**, such as humidity, cold walls and windows, and draughts.
- **Improvement**: use **continuous (PI) control** that **modulates the heating power smoothly** instead of switching on and off, which removes the switching ripple.

**说明**：
- (ii) 只要一项改进；另一项可答的改进是室外温度前馈（feedforward from an outdoor temperature sensor）：直接测室外温度，在室温变化之前就调整供热。
- 开关式控制让室温在设定值上下起伏，连续调节稳稳停在设定值上，两条曲线的对比回 [[A-I 控制系统导论#4.5 恒温器的一次开窗|A-I 4.5]] 看。

## A4 零极点、稳定性与设计建议

这类题考过 3 问 14 分：2023 卷 Q1(c) 画零极点图（pole-zero diagram）并判稳，2023 卷 Q3(d) 给质量-弹簧-阻尼系统（mass-spring-damper system）提设计建议，2025 卷 Q3(b)(iii) 判断增益 $k$ 从 0 增到 10 时系统稳不稳。
稳定的判据回 [[A-II 系统响应与稳定性#4.2 稳定性的判据|A-II 4.2]] 看。

**怎么答**：
1. 分子、分母分别因式分解：分子的根是零点（zero），分母的根是极点（pole）；二次因子配方求复数根。
2. 画零极点图：画实轴和虚轴并标刻度，零点画 ○，极点画 ×，复数极点上下对称成对画。
3. 判稳只看极点：全部极点在左半平面（left half-plane，实部小于零）才稳定，写出每个极点的实部作为依据；零点不影响稳定性。
4. 题目里有可调参数时，先看参数在不在分母里：不在，参数只移动零点，极点不动，稳不稳与参数无关。
5. 零点和极点约掉时，判稳看约分以前的分母：被约掉的极点对应的运动仍在系统内部。
6. 设计建议从极点出发：参数取正保证稳定；无阻尼自然频率（undamped natural frequency）$\omega_n$ 管快慢，阻尼比（damping ratio）$\zeta$ 管超调（overshoot），常取 $\zeta\approx0.7$（超调约 4.6%）；参数改不了时，用反馈把闭环极点放到想要的位置，叫极点配置（pole placement）。

### 2023 卷 Q1(c)：画零极点图并判稳（6 分）

> Draw the pole-zero diagram for the following transfer function.
> Also, determine the stability of the system. [6]
> $$
> H(s)=\frac{(s+1)(s+3)}{(s+2)(s^2+2s+2)}
> $$

**考场答案**：
- **Zeros** (roots of the numerator): $s=-1$ and $s=-3$.
- **Poles** (roots of the denominator): $s=-2$ and $s=-1\pm j$, from $s^{2}+2s+2=(s+1)^{2}+1=0$.
- **Pole-zero diagram** (real and imaginary axes with a scale): **zeros ○** at $-1$ and $-3$ on the real axis, **poles ×** at $-2$ on the real axis and at $-1\pm j$.
- **All poles lie in the left half of the $s$-plane** (real parts $-2$, $-1$, $-1$), so the system is **stable**; the zeros do not affect stability.

零极点图画出来是这样：
![[A-II 2023 卷 Q1c 零极点图.png]]
○ 是零点，× 是极点；绿色底是左半平面，红色底是右半平面（right half-plane）。

**说明**：
- 零点 $-1$ 和复数极点 $-1\pm j$ 的实部相同，但不是同一个点，两者不相消；零点在哪里都不影响稳定性。
- 结论要写出判据（极点全在左半平面）和每个极点的实部，只写一个 stable 不够。
	画零极点图的步骤回 [[A-II 系统响应与稳定性#4.5 画零极点图并判稳|A-II 4.5]] 看。

### 2023 卷 Q3(d)：质量-弹簧-阻尼系统的设计建议（3 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (d) Provide recommendations for designing the system shown in Figure Q3 with desired stability and response characteristics. [3]

卷面上的 Figure Q3：
![[真题 2023 卷 Figure Q3.png|220]]
(d) 用到 (a)–(c) 求出的运动方程和传递函数（transfer function）：
$$
m\ddot{y}+b\dot{y}+ky=u,\qquad G(s)=\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
$$
分母除以 $m$ 后与二阶标准形（standard second-order form）$s^{2}+2\zeta\omega_n s+\omega_n^{2}$ 对照，得 $\omega_n=\sqrt{k/m}$，$\zeta=\dfrac{b}{2\sqrt{mk}}$。

**考场答案**：
- **Stability**: with $G(s)=\dfrac{1}{ms^{2}+bs+k}$, both poles lie in the **left half-plane** when **$m$, $b$ and $k$ are all positive**.
	With $b=0$ the poles are on the imaginary axis and the mass **oscillates without decay**, so **damping must be included**.
- **Response**: the **natural frequency** $\omega_n=\sqrt{k/m}$ sets the speed, so a **stiffer spring or a lighter mass** gives a **faster response**.
	The **damping ratio** $\zeta=\dfrac{b}{2\sqrt{mk}}$ sets the overshoot: choose $b$ for **$\zeta\approx0.7$** (about 4.6 % overshoot); a stiffer spring lowers $\zeta$, so **$b$ must grow with $\sqrt{k}$**.
- **Steady state and control**: a constant force $F_0$ gives a final deflection $F_0/k$, so $k$ also sets the static deflection.
	If $m$, $b$ and $k$ cannot be changed, use **feedback control to place the closed-loop poles** at the desired positions.

**说明**：
- 三条建议分别对应稳定、快慢与超调、稳态和参数改不了时怎么办，每条都落到 $m$、$b$、$k$ 怎么取。
- 最容易漏的一条：弹簧换硬以后 $\zeta$ 变小、超调变大，阻尼 $b$ 要跟着加大。
	"弹簧换硬要加大阻尼"的推论和一组换弹簧的数值例回 [[A-II 系统响应与稳定性#4.6 用极点指导设计|A-II 4.6]] 看。

### 2025 卷 Q3(b)(iii)：增益 k 从 0 增到 10 时的稳定性（5 分）

> Given the tuneable control system shown in Figure 3b,
> (iii) Comment on the stability of the system for tuneable control system as the control gain $k$ is increased from 0 to 10. [5]

按原卷 Figure 3b 重画的方框图：
![[A-II 2025 卷 Q3b 方框图.png]]
蓝色方框是可调增益 $k$，灰色方框是系统本身的环节。
(i)(ii) 两问用状态空间（state-space）方法求传递函数；(iii) 沿方框图直接列方程也能求出含 $k$ 的传递函数，结果相同。

**考场答案**：
- From the block diagram, $X_1=\dfrac{U-X_2}{s+3}$, $X_2=\dfrac{X_1}{s-2}$ and $Y=X_1+k\,X_2$, so the **transfer function** is $H(s)=\dfrac{s+k-2}{s^{2}+s-5}$.
- The **characteristic polynomial** $s^{2}+s-5$ **does not contain $k$**: the gain $k$ lies **outside the feedback loop** and only moves the **zero** at $s=2-k$.
- The **poles** are $s=\dfrac{-1\pm\sqrt{21}}{2}$, i.e. $1.79$ and $-2.79$, so **one pole is in the right half-plane**.
	In the Routh array the first column $1,\ 1,\ -5$ has **one sign change**; the negative coefficient $-5$ already violates the necessary condition.
- Hence the system is **unstable for every value of $k$ from 0 to 10**: increasing $k$ only moves the zero from $s=2$ to $s=-8$ and **cannot stabilise** the system.
- **Remark**: at $k=\dfrac{5-\sqrt{21}}{2}\approx0.21$ the zero $s=2-k$ **cancels the unstable pole** and $H(s)$ reduces to $\dfrac{1}{s+2.79}$.
	The unstable mode $e^{1.79t}$ is **still present in $x_1$ and $x_2$** (it cannot be seen in $y$), so the system remains **internally unstable**.

**说明**：
- 易错：看到"可调增益"就以为调大能稳；先看 $k$ 在不在特征多项式（characteristic polynomial）里，不在就挪不动极点。
- Remark 一条防的错是：$k\approx0.21$ 时只看约分以后的 $H(s)$，会得出"稳定"的结论；判稳要看约分以前的分母。
	逐步推导和 Routh 表回 [[A-II 系统响应与稳定性#5.6 增益不进特征多项式的情形|A-II 5.6]] 看。

## A5 控制目标、跟踪、调节器与伺服系统

这类题考过 3 问 10 分：2022 卷 Q1(d) 说出调节器（regulator）与伺服系统（servo system）的区别并各举一例，2024 卷 Q1(b)(i) 说出自适应巡航（adaptive cruise control）的控制目标（control objective）和反馈怎样达到它，2024 卷 Q1(b)(ii) 说明跟踪（tracking）在自适应巡航里的含义和前车突然减速时的反应。
两类系统的区别回 [[A-II 系统响应与稳定性#1.2 调节器与伺服系统|A-II 1.2]] 看。

**怎么答**：
1. 控制目标就是设定值规定的事：写清回路要把哪个量保持在什么值，并点明这个值是参考输入（reference input）。
2. 说反馈怎样达到目标：测量、比较、调整三步，落到具体的传感器、控制器、执行器上，最后点明回路一直重复。
3. 跟踪先写定义，输出尽可能贴住参考输入；再指出这个系统里参考输入和输出各是什么、参考为什么随时间变。
4. 回答"系统会怎样反应"按因果链写：测到什么变化，控制器做什么，执行器怎样动，输出最后回到哪里。
5. 调节器与伺服系统的区别只落在参考输入变不变。
	调节器的参考输入是常值，主要任务是抗扰；伺服系统的参考输入随时间变，主要任务是跟踪；两个例子都要点明参考输入。

四条验收标准是稳定性、跟踪、抗扰和鲁棒性（robustness），英文说法如下，问到控制目标、跟踪、抗扰时可以直接套用：
- **Stability**: the system must be **stable at all times**.
- **Tracking**: the output must **follow the reference input** as closely as possible.
- **Disturbance rejection**: the output must be **as insensitive as possible to disturbances**.
- **Robustness**: the above goals must **still be met when the model is not completely accurate** or the system changes over time.

### 2022 卷 Q1(d)：调节器与伺服系统（4 分）

> Describe the key difference between regulators and servo systems, giving an example for each. [4]

**考场答案**：
- **Key difference**: a **regulator** keeps the output at a **constant (or rarely changed) desired value**, so its main task is **disturbance rejection**; a **servo system** makes the output **follow a time-varying reference input**, so its main task is **tracking**.
- **Example of a regulator**: a **room thermostat** holds the temperature at the set value (the reference is fixed) while an open window or a change in the weather acts as a disturbance.
- **Example of a servo system**: a **robot arm** (or a **radar antenna**) whose position must **follow a moving command**; the reference changes with time and the output has to track it.

**说明**：
- 2025 卷 Figure Q1a 的方框 Temperature regulator 里也有 regulator，那里指控制器这个部件；本题的 regulator 指一类系统，两者不要混。
- 一个系统常常两种任务都有：定速巡航平时是调节器，驾驶员改设定车速时要跟踪新的设定值；举例时挑任务单一的系统，区别更清楚。

### 2024 卷 Q1(b)：自适应巡航的控制目标与跟踪（6 分）

> In modern vehicles equipped with adaptive cruise control, the system automatically adjusts the car's speed to maintain a safe following distance from the vehicle ahead.
> (i) Identify the control objective in this system and explain how the system achieves this objective using feedback control. [3]
> (ii) Describe how the concept of "tracking" applies to this system, and provide an example of how the system might respond if the vehicle in front suddenly slows down. [3]

**考场答案**：
(i) 控制目标和反馈，整个回路是这样：
![[答案 A 自适应巡航.png]]
- **Control objective**: to **keep a safe following distance** from the vehicle ahead; the safe distance is the **desired output (reference input)** and the actual distance is the controlled output.
- A **radar (or camera) sensor measures the actual distance** and feeds it back; the controller **compares it with the desired distance** to get the **error** and computes a **throttle or brake command**.
- The **engine and brakes (actuators)** change the car's speed, which changes the distance; the distance is measured again, so the loop **keeps correcting the error**: if the gap is too small the car slows down, if it is too large the car speeds up.

(ii) 跟踪和前车减速：
- **Tracking** means that the **output follows the reference input as closely as possible**.
	In adaptive cruise control (ACC) the reference input is the **desired (safe) following distance** and the output is the **actual distance to the vehicle ahead**.
- The distance can only be held if the car **matches the speed of the vehicle ahead**: the **lead vehicle's speed acts as a time-varying reference** that the car's speed must **track**.
- **Example**: when the vehicle in front suddenly slows down, the **radar measures the gap shrinking** below the desired distance, the controller **reduces the throttle or applies the brakes**, and the car **decelerates until the gap returns to the desired distance**.
	It then keeps pace with the slower vehicle.

**说明**：
- 自适应巡航被控制的量是车距，车速只是调节车距的手段；(i) 写成"保持设定车速"就把被控的量答错了。
- 前车减速既能看成扰动（把车距推离要求的值），也能看成本车速度要跟踪的参考，两种看法下回路做的事相同；(ii) 问的是跟踪，按跟踪写。
	两种看法的对照回 [[A-II 系统响应与稳定性#1.3 跟踪在自适应巡航里的表现|A-II 1.3]] 看。

## A6 频率响应

这类题考过 1 问 6 分：2024 卷 Q2(b)(iii) 求 LRC 电路频率响应（frequency response）的幅值（magnitude）和相位（phase）。
幅值和相位的算法回 [[A-II 系统响应与稳定性#6.2 幅值和相位怎么算|A-II 6.2]] 看。

**怎么答**：
1. 写出传递函数，把 $s$ 换成 $j\omega$，分子、分母各化成"实部加 $j$ 乘虚部"。
2. 幅值：分子的模除以分母的模。
3. 相位：分子的角减去分母的角；分母的实部会变负时，按象限取角（$\operatorname{atan2}$），或在实部变号的频率两侧分段写出。
4. 写出 $\omega\to0$、$\omega=\omega_n$、$\omega\to\infty$ 三处的幅值和相位，说明系统让低频通过还是让高频通过。

### 2024 卷 Q2(b)(iii)：LRC 电路的频率响应（6 分）

> Figure 2 illustrates an inductor-resistor-capacitor (LRC) circuit driven by a voltage input $V_i(t)$.
> iii.) Determine the frequency response of the system in terms of magnitude and phase. [6]

按原卷 Figure 2 重画的电路：
![[A-II RLC 电路图.png]]
水平的小箭头标回路电流 $i$ 的方向。
(iii) 用到 (i)(ii) 求出的微分方程和传递函数（元件理想、输出端不接负载、初始条件为零）：
$$
LC\,\ddot{V}_o+RC\,\dot{V}_o+V_o=V_i,\qquad H(s)=\frac{V_o(s)}{V_i(s)}=\frac{1}{LCs^{2}+RCs+1}
$$
两式来自电压定律 $V_i=L\dot{i}+Ri+V_o$ 和电容的电压电流关系 $i=C\dot{V}_o$。

**考场答案**：
- From (ii), $H(s)=\dfrac{V_o(s)}{V_i(s)}=\dfrac{1}{LCs^{2}+RCs+1}$.
	**Frequency response**: put $s=j\omega$, so $H(j\omega)=\dfrac{1}{(1-LC\omega^{2})+jRC\omega}$.
- **Magnitude**: $\lvert H(j\omega)\rvert=\dfrac{1}{\sqrt{(1-LC\omega^{2})^{2}+(RC\omega)^{2}}}$.
- **Phase**: $\varphi(\omega)=-\tan^{-1}\dfrac{RC\omega}{1-LC\omega^{2}}$ for $\omega<\dfrac{1}{\sqrt{LC}}$, $\varphi=-90^{\circ}$ at $\omega=\dfrac{1}{\sqrt{LC}}$, and $\varphi(\omega)=-180^{\circ}+\tan^{-1}\dfrac{RC\omega}{LC\omega^{2}-1}$ for $\omega>\dfrac{1}{\sqrt{LC}}$.
- **Limits**: $\lvert H\rvert\to1$ and $\varphi\to0^{\circ}$ as $\omega\to0$; $\lvert H\rvert=\dfrac{1}{R}\sqrt{\dfrac{L}{C}}$ and $\varphi=-90^{\circ}$ at $\omega=\dfrac{1}{\sqrt{LC}}$; $\lvert H\rvert\to0$ and $\varphi\to-180^{\circ}$ as $\omega\to\infty$.
	The circuit is a **low-pass** system.

**说明**：
- 相位最容易错：$\omega$ 越过 $1/\sqrt{LC}$ 以后分母的实部变负，还套 $-\tan^{-1}\dfrac{RC\omega}{1-LC\omega^{2}}$ 会算出正的相位，差了 $180^{\circ}$；按分段式或 $\operatorname{atan2}$ 写才对。
- 本题的 $L$、$R$、$C$ 是电感、电阻、电容的数值，与开环传递函数（open-loop transfer function）$L(s)$、参考输入 $R$ 不是同一个量。
- $\omega_n=1/\sqrt{LC}$ 就是二阶标准形的无阻尼自然频率；取一组元件值画出的幅值、相位曲线回 [[A-II 系统响应与稳定性#例：RLC 电路的频率响应|A-II 6.2 的 RLC 例]] 看。

## A7 方框图化简：开环与闭环传递函数

这类题考过 1 问 4 分：2024 卷 Q1(c) 由方框图求开环传递函数，再求闭环传递函数（closed-loop transfer function）；Tutorial A Q2(a)(b) 用同一张图，多问各部分的名字和控制算法（control algorithm），Tutorial A Q1(b)(i)(ii) 是比例控制器（proportional controller）加单位负反馈（unity negative feedback）。
化简规则回 [[A-II 系统响应与稳定性#3.4 方框图怎样化简|A-II 3.4]] 看。

**怎么答**：
1. 并联的方框相加，串联的方框相乘，把求和点之后到输出的部分化成开环传递函数 $L(s)$。
2. 单位负反馈（输出不经方框直接回到求和点相减）下，答案里先写 $Y=L\,(R-Y)$，再解出闭环传递函数 $T(s)=\dfrac{L(s)}{1+L(s)}$。
3. 代入以后分子、分母同乘 $L(s)$ 的分母，化成两个多项式之比，按 $s$ 的幂次合并。
4. 取一组数分别代入 $\dfrac{L}{1+L}$ 和化简结果，两个数相等，说明展开没有错。
5. 标注题按位置认信号：进入第一个求和点、标 + 的是设定值，第二个求和点的输出是控制信号，被控对象（plant）的输出是实际输出。

### 2024 卷 Q1(c)：PD 控制回路的开环与闭环传递函数（4 分）

> Determine the open-loop transfer function (i.e. transfer function excluding the unity feedback) for the system shown in Figure 1 and hence obtain an expression for the closed-loop transfer function (i.e. including the unity feedback). [4]

卷面上的 Figure 1：
![[真题 2024 卷 Figure 1.png]]

**考场答案**：
- The two **parallel** paths $k_d s$ and $k_p$ are added, giving the controller $k_d s+k_p$ (a **PD controller**).
- In **series** with the plant, the **open-loop transfer function** is $L(s)=\dfrac{(k_d s+k_p)(s+1)}{s^{3}+s^{2}+1}$.
- For **unity negative feedback**, $Y=L\,(R-Y)$, so the **closed-loop transfer function** is $T(s)=\dfrac{Y(s)}{R(s)}=\dfrac{L(s)}{1+L(s)}$.
- Substituting and multiplying the numerator and denominator by $s^{3}+s^{2}+1$:
	$T(s)=\dfrac{(k_d s+k_p)(s+1)}{s^{3}+s^{2}+1+(k_d s+k_p)(s+1)}=\dfrac{k_d s^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}$.

化简分两步，上半是 Figure 1，下半是两路并联合成一个方框以后：
![[A-II 2024 卷 Q1c 方框图.png]]
蓝色方框是控制器，灰色方框是被控对象；括线标出 $L(s)$ 包含的部分。

**说明**：
- PD 控制器（proportional-derivative controller）就是比例作用 $k_p$ 与微分作用 $k_d s$ 并联相加。
- 考场上取一组数核对展开：$k_d=3$、$k_p=5$、$s=0.5$ 时 $L=7.091$，$\dfrac{L}{1+L}=0.8764$；展开式的分子是 $9.75$、分母是 $11.125$，相除也是 $0.8764$。

### Tutorial A Q2(a)(b)：同一张图的标注、控制算法与传递函数

> (a) Consider the control system shown in Figure Q2a.
> Copy it into your answer book, labelling the actual output, control signal, desired output, plant, proportional action and derivative action.
> Also write down the control algorithm. [4]
> (b) Determine the open-loop transfer function for the system shown in Figure Q2a and hence obtain an expression for the closed-loop transfer function. [4]

Tutorial A 的 Figure Q2a：
![[Tutorial A Figure Q2a.png]]

**考场答案**：
(a) 先把 Figure Q2a 抄进答题本，标出六个名字，再写控制算法：
- **Desired output** $r(t)$: the input entering the **first summing junction** (marked +); the signal leaving this junction is the **error** $e=r-y$.
- **Derivative action**: the **$k_d s$ block**; **proportional action**: the **$k_p$ block**; both act on $e$ in parallel.
- **Control signal** $u(t)$: the output of the **second summing junction**, which drives the plant.
- **Plant**: the block $\dfrac{s+1}{s^{3}+s^{2}+1}$; **actual output** $y(t)$: the plant output, which is **fed back** to the first summing junction.
- **Control algorithm (PD control)**: $u(t)=k_p\,e(t)+k_d\,\dfrac{\mathrm{d}e(t)}{\mathrm{d}t}$, with $e(t)=r(t)-y(t)$.

(b) 与 2024 卷 Q1(c) 同图同问，数字一个没改，答案照写 2024 卷 Q1(c) 的四条。

**说明**：
- 控制算法是控制器由误差算出控制信号的规则；PD 控制在 $s$ 域里就是控制器 $k_p+k_d s$，求一次导数对应乘一个 $s$。
- Figure Q2a 的被控对象开环不稳定（open-loop unstable）：分母 $s^{3}+s^{2}+1$ 的根是 $-1.466$ 和 $0.233\pm j0.793$，有一对在右半平面。
	把 (b) 的闭环分母列成 Routh 阵列（Routh array），第一列全正的条件是 $1+k_d>0$、$1+k_p>0$ 和 $k_d\,(1+k_d+k_p)>1$。
	$k_d=0$ 时最后一个条件变成 $0>1$，$k_p$ 取多少都不稳定：Figure Q2a 的回路离不开微分作用。

### Tutorial A Q1(b)(i)(ii)：比例控制加单位负反馈的传递函数

> Consider a unity feedback control system consists of:
> - a proportional controller with gain K;
> - a plant with transfer function $G_P(s)=\dfrac{s+1}{(s^{2}+5s-6)s}$
>
> For this system, determine:
> (i) The open loop transfer function. [1]
> (ii) The closed loop transfer function. [1]

题目描述的回路画出来是这样：
![[答案 A 单位反馈回路.png]]

**考场答案**：
- (i) $L(s)=K\,G_P(s)=\dfrac{K(s+1)}{s\,(s^{2}+5s-6)}=\dfrac{K(s+1)}{s\,(s+6)(s-1)}$.
- (ii) For **unity negative feedback**, $T(s)=\dfrac{L(s)}{1+L(s)}=\dfrac{K(s+1)}{s\,(s^{2}+5s-6)+K(s+1)}=\dfrac{K(s+1)}{s^{3}+5s^{2}+(K-6)\,s+K}$.

**说明**：
- 先把被控对象的分母因式分解：$s^{2}+5s-6=(s+6)(s-1)$，开环极点是 $0$、$-6$、$+1$。
	$+1$ 在右半平面，被控对象自己不稳定，闭环要靠足够大的 $K$ 才能稳定。
- 闭环分母展开时，$s(s^{2}+5s-6)$ 给出 $s^{3}+5s^{2}-6s$，$K(s+1)$ 给出 $Ks+K$，$s$ 的系数合成 $K-6$；$K-6$ 抄错，后面的 Routh 阵列全错。
	整道题从传递函数到稳定范围的推导，回 [[A-II 系统响应与稳定性#5.5 带参数的稳定范围|A-II 5.5]] 看。

## A8 Routh 阵列与稳定范围

四份卷没有单独考过这类题，Tutorial A 考过：Q1(b)(iii)–(vi) 写特征方程（characteristic equation）、列 Routh 阵列、求 $K$ 的稳定范围并预测越界以后的暂态（transient），Q1(d)(i) 评价把 $K$ 取成 100 倍的提议。
带参数的稳定范围怎样求，回 [[A-II 系统响应与稳定性#5.5 带参数的稳定范围|A-II 5.5]] 看。

**怎么答**：
1. 特征方程是闭环传递函数的分母等于零，等价于 $1+L(s)=0$。
2. 列 Routh 阵列：前两行隔一个取一个系数，往下每个元素是"交叉相乘再相减，除以上一行的第一个元素"。
3. 第一列全部大于零才稳定；含 $K$ 时让第一列每个元素大于零，取这些不等式的公共部分。
4. 范围的端点是临界增益（critical gain）：这时某一行整行为零，用它上面一行写出辅助多项式（auxiliary polynomial），解出虚轴上的一对极点 $\pm j\omega$，$\omega$ 就是等幅振荡（sustained oscillation）的角频率。
5. 预测暂态（输出稳定下来以前的变化过程）时引用极点位置：实部决定衰减快慢，虚部决定振荡频率。
	复数极点 $\sigma\pm j\omega_d$ 的阻尼比是 $\zeta=\dfrac{\lvert\sigma\rvert}{\sqrt{\sigma^{2}+\omega_d^{2}}}$，即极点实部的绝对值占极点到原点距离的比例。
6. 先看被控对象有没有右半平面极点：有的话，稳定范围可能只有下界，增大 $K$ 反而更稳。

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

题目描述的回路和 (ii) 求出的闭环传递函数：
![[答案 A 单位反馈回路.png|520]]
$$
T(s)=\frac{K(s+1)}{s^{3}+5s^{2}+(K-6)\,s+K}
$$

**考场答案**：
- (iii) The **characteristic equation** is the **denominator of $T(s)$ set to zero** (equivalently $1+L(s)=0$): $s^{3}+5s^{2}+(K-6)\,s+K=0$.
- (iv) The **Routh array**, built from the coefficients $1,\ 5,\ K-6,\ K$:

| Row | Column 1 | Column 2 |
| --- | --- | --- |
| $s^{3}$ | $1$ | $K-6$ |
| $s^{2}$ | $5$ | $K$ |
| $s^{1}$ | $\dfrac{5(K-6)-1\times K}{5}=\dfrac{4K-30}{5}$ | $0$ |
| $s^{0}$ | $K$ | |

- (v) The system is stable when **all elements of the first column are positive**: $\dfrac{4K-30}{5}>0$ gives $K>7.5$, and the $s^{0}$ row gives $K>0$.
	Hence the system is **stable for $K>7.5$**.
	The **lower bound** exists because the open-loop pole at $s=+1$ must be pulled into the left half-plane by enough gain; there is **no upper limit**, because both conditions hold for every $K>7.5$.
- (vi) The stability limit here is a **lower** bound, $K=7.5$.
	At this value the $s^{1}$ row is zero, and the auxiliary polynomial $5s^{2}+7.5=0$ gives a **pair of poles on the imaginary axis** at $\pm j1.225$: a **sustained oscillation** at 1.225 rad/s.
	For $K<7.5$ this pair moves into the **right half-plane** (e.g. $0.037\pm j1.174$ at $K=7$), so the transient becomes an **oscillation with growing amplitude**.
	For $K>7.5$ the system stays stable and the pair moves away from the imaginary axis (from $-0.04\pm j1.27$ at $K=8$ to $-1.21\pm j2.51$ at $K=20$), so the oscillation **decays faster**.
	For very large $K$ (e.g. $-1.99\pm j27.1$ at $K=750$) the **real part saturates near $-2$** while the **imaginary part keeps growing**, so the damping falls and the response **rings more without settling much faster**.

**说明**：
- 极点随 $K$ 怎样移动、三种控制器的阶跃响应，看这张图：
	![[答案 A 极点位置与阶跃响应.png]]
	左图琥珀色的点是 $K=7.5$ 时在虚轴上的一对极点，$K$ 再大，极点进入左半平面，沿 $\mathrm{Re}\,s=-2$ 附近的竖线往上下走。
- (vi) 的题干默认"增大 $K$ 会越过稳定界"，本题恰好相反：稳定界是下界，越界是 $K$ 降到 7.5 以下；答案两头都写，并点明界限是下界。
- $K$ 很大时复数极点的实部趋向 $-2$ 的原因：三个闭环极点之和恒等于 $s^{2}$ 系数的相反数 $-5$；$K\to\infty$ 时实数极点趋向闭环零点 $-1$，剩下一对极点的实部之和趋向 $-4$，每个趋向 $-2$。

### Tutorial A Q1(d)(i)：把 K 取成 100 倍是否明智

> (d) The system is required to operate safely in an industrial process where sustained oscillations are unacceptable.
> (i) A design engineer proposes selecting K as minimum 100 times the value obtained in part (b).
> Critically evaluate whether this is a sensible design choice. [2]

**考场答案**：
- The proposal gives $K\ge100\times7.5=750$.
	Routh gives stability for every $K>7.5$ with **no upper limit**, so the design is **nominally stable**.
- But at $K=750$ the dominant closed-loop poles are $-1.99\pm j27.1$, so $\zeta=\dfrac{1.99}{\sqrt{1.99^{2}+27.1^{2}}}\approx0.07$.
	The step response **rings at about 27 rad/s** with an **overshoot of about 80 %**, which is the **oscillatory behaviour the process forbids**.
- The speed gain is small: the real part of the poles has **saturated near $-2$**, so the 2 % settling time only falls from about 3.9 s at $K=20$ to about 2.0 s.
- High gain also **amplifies sensor noise**, drives the actuator into **saturation** (with this open-loop-unstable plant, saturation lowers the effective gain towards the unstable region $K<7.5$), and excites **unmodelled high-frequency dynamics**.
- **Conclusion**: **not sensible**; the oscillation should be removed by **compensation** (part (ii)), not by brute-force gain.

**说明**：
- 对照极点位置和阶跃响应：
	![[答案 A 极点位置与阶跃响应.png]]
	右图红线是 $K=750$：升得快，但以约 27 rad/s 振荡，超调 82%；绿线是 $K=20$；蓝线是下一问的 PD 改法。
- 2% 调节时间（settling time）是阶跃响应（step response）进入终值 $\pm2\%$ 范围、此后不再出来所需的时间。
	下表是单位阶跃（unit step）输入下的数值仿真结果：

| $K$ | 闭环极点 | 复数极点对的 $\zeta$ | 超调 | 2% 调节时间 |
| --- | --- | --- | --- | --- |
| A8 | $-4.92$，$-0.038\pm j1.27$ | 0.03 | 145% | 113 s |
| A20 | $-2.58$，$-1.21\pm j2.51$ | 0.43 | 78% | 3.9 s |
| A50 | $-1.27$，$-1.86\pm j5.98$ | 0.30 | 64% | 2.6 s |
| A750 | $-1.01$，$-1.99\pm j27.1$ | 0.073 | 82% | 2.0 s |

- 超调公式 $M_p=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}$ 只对没有零点的二阶系统成立。
	$K=20$、50 时按公式超调只有 22%、38%，仿真却是 78%、64%，多出来的部分来自闭环零点 $-1$。
	$K=750$ 时公式给 79%，仿真是 82%，两者接近：实数极点 $-1.01$ 几乎被闭环零点 $-1$ 抵消（阶跃响应里 $e^{-1.01t}$ 这一项的系数只有 0.014），响应由那对复数极点主导。
- $K$ 超过约 100 以后，调节时间停在 2 s 左右，复数极点对的 $\zeta$ 却继续变小（$K=100$ 时 0.21，$K=750$ 时 0.073），超调从 66% 涨到 82%。
	增益的收益到头、代价继续增加，与 [[A-III 增益、根轨迹与系统特性#3.2 例：无人机定高|A-III 3.2]] 的无人机是同一个现象；只调 $K$ 压不住振荡，要改控制器的结构。

## A9 微分控制

四份卷没有考过这类题，Tutorial A 考过：Q1(c)(i)–(iii) 微分控制（derivative control）的两个缺点、微分冲击（derivative kick）怎样消除、消除办法对抗扰的影响，Q1(d)(ii) 提一项同时改善稳定鲁棒性（stability robustness）和抗扰的改动。
微分作用和 PD 控制器回 [[A-II 系统响应与稳定性#3.4 方框图怎样化简|A-II 3.4]] 看。

**怎么答**：
1. 先写出微分作用的式子 $u=k_d\,\dfrac{\mathrm{d}e}{\mathrm{d}t}$（$s$ 域里是乘 $k_d s$），缺点和改法都从这个式子推出来。
2. 缺点从两头说：对噪声，微分环节的幅值 $k_d\omega$ 与频率成正比，高频的测量噪声被放大后送到执行器；对实现，纯微分的分子次数高于分母，做不出来，要加滤波极点（filter pole）。
3. 微分冲击：$e=r-y$，参考输入阶跃时 $\dfrac{\mathrm{d}r}{\mathrm{d}t}$ 是冲激（impulse），控制信号出现尖峰；改法是只对输出求导，$u=k_p e-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$。
4. 判断"只对输出求导"这个改动对抗扰的影响：分析扰动时参考输入不变，$\dfrac{\mathrm{d}r}{\mathrm{d}t}=0$，两种接法算出的控制信号相同，所以抗扰不变。
5. 提改动时说清机理：加微分作用，也就是相位超前（phase lead）作用，闭环极点的阻尼变大，回路更经得起增益变化和额外的滞后；阻尼够了才能把回路增益开大，抗扰随之变好。

### Tutorial A Q1(c)：微分控制的缺点与微分冲击

> (c) Derivative control is often introduced to improve transient performance.
> (i) Discuss two disadvantages of derivative control in practical systems. [2]
> (ii) Sudden changes in the reference input can produce large derivative spikes ("derivative kick").
> Explain how the controller structure can be modified to eliminate this effect. [2]
> (iii) Briefly explain the impact of this modification on disturbance rejection performance. [1]

**考场答案**：
(i) 两个缺点：
- **It amplifies high-frequency noise.**
	The derivative term has frequency response $k_d\,j\omega$, whose **magnitude $k_d\omega$ grows in proportion to frequency**; measurement noise is mostly high-frequency, so it is **amplified and passed to the actuator**, causing chattering, wear and possibly saturation.
- **Pure derivative action cannot be built.**
	$D(s)=k_d s$ has a numerator of higher order than its denominator (**improper**), so a practical controller adds a **filter pole**, $\dfrac{k_d s}{1+\tau s}$; the filter adds **phase lag** and so gives up part of the benefit of the derivative action.

(ii) 改法：
- With $u=k_p e+k_d\,\dfrac{\mathrm{d}e}{\mathrm{d}t}$ and $e=r-y$, $\dfrac{\mathrm{d}e}{\mathrm{d}t}=\dfrac{\mathrm{d}r}{\mathrm{d}t}-\dfrac{\mathrm{d}y}{\mathrm{d}t}$; a **step in $r$** makes $\dfrac{\mathrm{d}r}{\mathrm{d}t}$ an **impulse**, so $u$ contains a **large spike** (derivative kick).
- **Modification**: apply the derivative action to the **measured output only**, not to the error (**derivative-on-measurement**): $u=k_p e-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$.
	The term $\dfrac{\mathrm{d}r}{\mathrm{d}t}$ disappears, so a **reference step no longer produces a spike**, while the derivative still **damps the motion of the output**.

(iii) 对抗扰的影响：
- **No impact.**
	A disturbance enters through the plant, and while it is being rejected the reference is constant, so $\dfrac{\mathrm{d}r}{\mathrm{d}t}=0$ and $-k_d\dfrac{\mathrm{d}y}{\mathrm{d}t}=k_d\dfrac{\mathrm{d}e}{\mathrm{d}t}$.
	The **disturbance-to-output transfer function is unchanged**; only the **response to reference changes** becomes smoother.

**说明**：
- (i) 另外常被列为缺点的两条：微分对静差没有帮助（误差不变时微分作用为零）；数字实现时对采样周期和量化噪声敏感。
- 微分冲击画出来是这样，参考输入在 $t=0.5$ s 阶跃：
	![[答案 A 微分冲击.png]]
	左图对误差求导，$u$ 在阶跃的一瞬间冲出一个尖峰；右图只对输出求导，尖峰消失，$y$ 照样平稳上升。
- $\tau$ 是滤波时间常数：频率高于 $1/\tau$ 以后，$\dfrac{k_d s}{1+\tau s}$ 的幅值停在 $k_d/\tau$ 附近，不再随频率增大，噪声也就不再被越放越大。
	幅值随频率怎样变的算法回 [[A-II 系统响应与稳定性#6.2 幅值和相位怎么算|A-II 6.2]] 看。
- 负号来自 $e=r-y$：$-k_d\,\dfrac{\mathrm{d}y}{\mathrm{d}t}$ 就是原来 $k_d\,\dfrac{\mathrm{d}e}{\mathrm{d}t}$ 里含 $y$ 的那一项，微分作用的方向没有变。
- 完整的 PID 控制器把微分移到测量支路，常写作 PI-D 结构；本题的控制器只有 P 和 D，叫 derivative-on-measurement 更准确。

### Tutorial A Q1(d)(ii)：同时改善稳定鲁棒性与抗扰的改动

> (d) The system is required to operate safely in an industrial process where sustained oscillations are unacceptable.
> (ii) Without performing additional calculations, propose and justify one modification to the controller or plant that would improve both stability robustness and disturbance rejection. [1]

**考场答案**：
- **Modification**: add **derivative (phase-lead) action**, i.e. replace the P controller with a **PD controller** $K(1+T_d s)$ (derivative time $T_d$) or a **lead compensator**.
- **Justification**: the extra **zero pulls the root-locus branches to the left**, so the closed-loop poles get **more damping**; in frequency terms, the lead adds phase near the gain-crossover frequency and **increases the phase margin**.
	The loop therefore tolerates gain changes and unmodelled lag better, which is **stability robustness**.
- With the extra damping a **higher loop gain** can be used **without oscillation**, and disturbances are reduced by the factor $1+L$, so **disturbance rejection also improves**.

**说明**：
- 超前校正器（lead compensator）是传递函数形如 $\dfrac{s+a}{s+b}$（$0<a<b$）的串联环节：零点 $-a$ 比极点 $-b$ 更靠近原点，能在一段频率上给回路补进正的相位。
- 相位裕度（phase margin）：在回路增益的幅值等于 1 的那个频率上，回路相位比 $-180^{\circ}$ 多出的度数；多出得越多，回路越经得起额外的滞后，闭环极点的阻尼也越大。
- 改动前后的阶跃响应对比（右图），红线是 $K=750$ 的纯比例控制，蓝线是加了微分作用以后：
	![[答案 A 极点位置与阶跃响应.png]]
- 验算：$K=750$ 的纯比例回路，相位裕度只有约 $8^{\circ}$；换成零点在 $-2$ 的 PD 控制器 $750\,(1+0.5s)$，相位裕度约 $90^{\circ}$，阶跃超调从 82% 降到 1% 以下。
- 另一种可答的改动从被控对象下手：设法在机械或工艺上去掉 $s=+1$ 这个右半平面极点，任何 $K>0$ 都能稳定，稳定裕度和抗扰同时变好。
	加一个零点为什么把根轨迹（root locus）往左拉，回 [[A-III 增益、根轨迹与系统特性#7 加一个零点，轨迹往左弯|A-III 7]] 看。

## A10 根轨迹

四份卷没有考过这类题，Tutorial A 考过：Q2(c) 根轨迹的定义与关键性质，Q2(d)(i) 判断一个点在不在根轨迹上，Q2(d)(ii) 不用求导求分离点（breakaway point）与会合点（break-in point）。
相角条件（angle condition）和幅值条件（magnitude condition）回 [[A-III 增益、根轨迹与系统特性#4.1 把特征方程拆成模与角|A-III 4.1]] 看。

**怎么答**：
1. 定义根轨迹：增益 $K$ 从 0 增到 $\infty$ 时，闭环极点（特征方程 $1+KG(s)H(s)=0$ 的根，$KG(s)H(s)$ 是开环传递函数）在 $s$ 平面上走过的路径。
2. 性质按条写：分支数，起点与终点，关于实轴对称，实轴上哪些段属于轨迹，渐近线（asymptote），相角条件与幅值条件，轨迹上的特殊点。
3. 判一个点：从每个零点、极点向这个点画向量，$\angle GH$ 等于零点向量的相角之和减去极点向量的相角之和；是 $180^{\circ}$ 的奇数倍才在轨迹上，不是就到此为止，不必再算 $K$。
4. 求分离点与会合点：用倒数和公式 $\sum\dfrac{1}{\sigma-z_i}=\sum\dfrac{1}{\sigma-p_j}$（$z_i$、$p_j$ 是开环零点、极点的位置），通分化成多项式方程求根；再用实轴规则筛掉不在轨迹上的根；最后用幅值条件求对应的 $K$。
5. 分清两种点：两个极点之间的是分离点，两条分支在这里相遇后离开实轴；两个零点之间的是会合点，复数分支在这里回到实轴后分开。

### Tutorial A Q2(c)：根轨迹的定义与关键性质

> (c) What is meant by a root locus?
> Briefly explain key characteristics of the root locus. [4]

**考场答案**：
- **Definition**: the root locus is the **path traced in the $s$-plane by the closed-loop poles**, i.e. the roots of the characteristic equation $1+KG(s)H(s)=0$, as a parameter (usually the **gain $K$**) **varies from 0 to $\infty$**.
	It shows how stability and the transient response change with the gain.
- **Branches**: the number of branches equals the number of **open-loop poles $n$**; each branch **starts at an open-loop pole** ($K=0$) and **ends at an open-loop zero or at infinity** ($K\to\infty$).
- **Symmetry**: the locus is **symmetric about the real axis**, because complex roots occur in conjugate pairs.
- **Real axis**: a point on the real axis lies on the locus if the **number of real poles and zeros to its right is odd**.
- **Asymptotes**: with $m$ open-loop zeros, $n-m$ branches go to infinity along asymptotes at angles $\dfrac{180^{\circ}(2k+1)}{n-m}$, which start from $\sigma_a=\dfrac{\sum p_j-\sum z_i}{n-m}$ on the real axis.
- **Angle and magnitude conditions**: a point $s$ is on the locus if $\angle G(s)H(s)=180^{\circ}(2k+1)$; the gain there is $K=\dfrac{1}{\lvert G(s)H(s)\rvert}$.
- **Special points**: **breakaway and break-in points** on the real axis, **imaginary-axis crossings** (critical gain and oscillation frequency) and **angles of departure** from complex poles.

**说明**：
- 分支数、起点与终点、对称三条直接从特征方程得出；实轴规则、渐近线、出射角（angle of departure）都是把相角条件用在特殊位置的结果；记住这几条都出自相角条件，各条性质就不必死背。
	三条基本性质的来由回 [[A-III 增益、根轨迹与系统特性#2.3 根轨迹|A-III 2.3]] 看。

### Tutorial A Q2(d)：判点与分离点

> (d) Consider the below system shown in Figure Q2d.
> i.) Find whether the point, s = -1+j1 is on the root locus of the above system. [4]
> ii.) For the same system, find the break-in/breakaway point of the root locus without using differentiation. [4]

Tutorial A 的 Figure Q2d：
![[Tutorial A Figure Q2d.png]]
开环传递函数是 $\dfrac{K(s+1)(s+2)}{(s+3)(s+4)}$：开环零点 $-1$、$-2$，开环极点 $-3$、$-4$。

**考场答案**：
(i) 判点：
- Open-loop zeros $-1$, $-2$ and poles $-3$, $-4$; draw the vector from each zero and pole to $s=-1+j1$:
	![[答案 A 判点的四个向量.png]]
- The lengths and angles of the four vectors are:

| Vector | From | $s$ minus start | Length | Angle |
| --- | --- | --- | --- | --- |
| $s+1$ | zero $-1$ | $j1$ | $1$ | $90^{\circ}$ |
| $s+2$ | zero $-2$ | $1+j1$ | $1.414$ | $45^{\circ}$ |
| $s+3$ | pole $-3$ | $2+j1$ | $2.236$ | $26.57^{\circ}$ |
| $s+4$ | pole $-4$ | $3+j1$ | $3.162$ | $18.43^{\circ}$ |

- $\angle G(s)H(s)=90^{\circ}+45^{\circ}-26.57^{\circ}-18.43^{\circ}=90^{\circ}$.
- $90^{\circ}$ is **not an odd multiple of $180^{\circ}$**, so the **angle condition fails**: $s=-1+j1$ is **not on the root locus**, and no $K>0$ places a closed-loop pole there.

(ii) 分离点与会合点：
- Without differentiation, use $\sum\dfrac{1}{\sigma-z_i}=\sum\dfrac{1}{\sigma-p_j}$: $\dfrac{1}{\sigma+1}+\dfrac{1}{\sigma+2}=\dfrac{1}{\sigma+3}+\dfrac{1}{\sigma+4}$.
- Combining each side: $\dfrac{2\sigma+3}{(\sigma+1)(\sigma+2)}=\dfrac{2\sigma+7}{(\sigma+3)(\sigma+4)}$.
	Cross-multiplying gives $4\sigma^{2}+20\sigma+22=0$, i.e. $2\sigma^{2}+10\sigma+11=0$, so $\sigma=\dfrac{-5\pm\sqrt{3}}{2}$: $\sigma_1=-3.366$ and $\sigma_2=-1.634$.
- The **real-axis segments** of the locus are $[-4,-3]$ and $[-2,-1]$, where an odd number of real poles and zeros lies to the right; both roots lie on these segments.
- $\sigma_1=-3.366$ lies between the poles $-4$ and $-3$: it is the **breakaway point**, where the branches from $-3$ and $-4$ meet and leave the real axis, with $K=\dfrac{1}{\lvert G(\sigma_1)H(\sigma_1)\rvert}=0.0718$.
- $\sigma_2=-1.634$ lies between the zeros $-2$ and $-1$: it is the **break-in point**, where the complex branches return to the real axis before moving to the zeros $-1$ and $-2$, with $K=13.93$.

整条根轨迹画出来，两个小问的结论都看得见：
![[答案 A 根轨迹 Q2d.png|560]]
琥珀色方块是 $s=-1+j1$，不在蓝色的根轨迹上；两个黑色菱形是分离点 $-3.366$ 和会合点 $-1.634$。

**说明**：
- (i) 算出的 $\lvert G(s)H(s)\rvert=0.2$ 会给出一个"$K=5$"，但相角条件已经不成立，这个数不对应任何闭环极点；写进答案，显得没分清两个条件的分工。
- (ii) 两个根都要保留，并说清哪个是分离点、哪个是会合点。
	拿不准时取两点之间的一个 $K$ 核对：$K=1$ 时闭环极点是 $-2.5\pm j0.866$，确实是一对复数，说明两条分支在 $-3.366$ 离开实轴、在 $-1.634$ 回到实轴。
	倒数和公式的来由回 [[A-III 增益、根轨迹与系统特性#5.1 分离点与会合点|A-III 5.1]] 看。
