---
status: 已完成
---

# 题目 C 状态空间

> [!info] 这一篇讲什么
> 状态空间：把系统内部的量（例如质量的位移和速度）也写进方程，方程的系数排成矩阵。
> 考得最多的是写状态方程、由状态方程求传递函数；状态反馈和观测器只考设计思路（文字题）。
> 绿色框里是英文考场答案，加粗的短语是得分要点。

## 题目一览

| 题型 | 考过的题 | 共几分 |
| --- | --- | --- |
| C1 写状态方程 | 2023 卷 Q3(b) 5 分；2024 卷 Q3(a) 7 分；2025 卷 Q3(a) 5 分、Q3(b)(i) 5 分 | 22 |
| C2 标准形与信号流图 | 2022 卷 Q2(b)(i) 5 分、(ii) 3 分、(iii) 3 分；Tutorial C Q2(a)(b)(c) | 11 |
| C3 由状态空间求传递函数 | 2023 卷 Q3(c) 7 分；2024 卷 Q3(b) 8 分；2025 卷 Q3(b)(ii) 5 分 | 20 |
| C4 极点配置与状态反馈 | 2022 卷 Q2(a) 5 分；Tutorial C Q1(a)(i)–(iv)；课件例题无人机降落 | 5 |
| C5 观测器与状态空间设计思路 | 2022 卷 Q2(c) 4 分；2024 卷 Q3(c) 5 分；Tutorial C Q1(b)；课件例题无人机导航 | 9 |
| C6 根轨迹与 Nyquist 判据 | Tutorial C Q2(d) | 0 |

Tutorial C 是课程的练习题，课件例题是讲课时用的例子，都不计入成绩。
同一道大题里，有几问放在别的题目篇：2023 卷 Q3(a) 画受力图在 [[题目 B 物理系统建模]]；2023 卷 Q3(d) 设计建议、2025 卷 Q3(b)(iii) 稳定性在 [[题目 A 反馈与稳定性]]。

## C1 写状态方程

考过 4 问：一问由运动方程写，三问由方框图写。

### 要用的知识

#### 状态方程和输出方程

**状态方程**（state equation）：把速度也当成一个未知量，运动方程就拆成几条一阶方程（二阶的拆成两条）。
每条左边是一个量的导数，也就是这个量变得有多快；右边只用这几个量此刻的值和输入。
	下面的小车拆出来是两条：位置变得多快 = 速度；速度变得多快 = 由此刻的位置、速度、外力算出的加速度。
拆好以后，系数正好排成几个矩阵；求传递函数、设计控制器，都在这些矩阵上算。

用一个例子看：质量 $m=2$ kg 的小车，左边接弹簧（$k=50$ N/m）和阻尼器（$b=6$ N·s/m），外力 $u$ 向右推它，要看的是位移 $y$（向右为正）：
![[答案 C 小车与受力图.png]]
$\dot{y}$ 是 $y$ 对时间求导（速度），$\ddot{y}$ 是求两次导（加速度）。
右边是受力图，$y$ 从弹簧不伸不缩的位置量起：弹簧伸长 $y$，往左拉车 $ky=50y$；阻尼器的阻力和速度成正比，往左 $b\dot{y}=6\dot{y}$；外力 $u$ 朝右。
质量乘加速度等于合力（[[题目 B 物理系统建模#画受力图、写运动方程|题目 B 的受力图与运动方程]]），得运动方程：
$$
2\ddot{y}=u-50y-6\dot{y}
$$

**第 1 步，选状态变量。**
只知道此刻的位置，算不出以后。
下图是两辆和上面一模一样的小车（$m=2$、$k=50$、$b=6$），画的是位移 $y$ 随时间的变化：两辆此刻都在 $y=0.1$ m，都不再推（$u=0$）；黑线那辆此刻速度为 0，蓝线那辆此刻以 1 m/s 往右走；以后的运动完全不同：
![[答案 C 只知道位置不够.png]]
位置、速度都知道了，运动方程就算得出此刻的加速度 $\ddot{y}=\dfrac{u-50y-6\dot{y}}{2}$；加速度定下速度接下来怎么变，速度定下位置接下来怎么变；再知道以后怎样推它，一小步一小步往下算，以后的运动就定了。
加速度随时算得出，所以只要记位置和速度两个数。
所以取两个**状态变量**（state variable）：$x_1=y$（位置），$x_2=\dot{y}$（速度）。
这两个数竖着排成一列，$\mathbf{x}=\begin{bmatrix}x_1\\x_2\end{bmatrix}$，叫**状态向量**（state vector）；$\mathbf{x}$ 用粗体，表示它是一列数；$x_1$、$x_2$ 每一个也简称一个状态。
推它的力 $u$ 是**输入**，要看的位移 $y$ 是**输出**。

**第 2 步，写每个状态变量的导数。**
- 位置的导数是速度：$\dot{x}_1=\dot{y}=x_2$。
- 速度的导数是加速度：$x_2=\dot{y}$，再求一次导，$\dot{x}_2=\ddot{y}$。
	运动方程两边除以 2：$\ddot{y}=0.5u-25y-3\dot{y}$。
	$y$ 换成 $x_1$，$\dot{y}$ 换成 $x_2$，按 $x_1$、$x_2$、$u$ 的顺序排：$\dot{x}_2=-25x_1-3x_2+0.5u$。

两条式子的右边只用此刻的 $x_1$、$x_2$ 和 $u$。
	例：此刻 $y=0.1$ m、$\dot{y}=0$、$u=0$，代进去 $\dot{x}_2=-25\times0.1=-2.5$ m/s²，车马上开始往左加速。

**第 3 步，写输出。** 要看的是位移：$y=x_1$。

第 2 步的两条叫**状态方程**，第 3 步这条叫**输出方程**（output equation）。

**第 4 步，排成矩阵。**
没出现的项补上系数 0，让每条都含 $x_1$、$x_2$、$u$ 三项；系数原样抄进下图右边的表，表里四块灰底就是 $A$、$B$、$C$、$D$ 四个矩阵：
![[答案 C 状态方程的四个矩阵.png]]
- 第几条式子就是第几行；$x_1$ 的系数在第一列，$x_2$ 的在第二列，$u$ 的单独放一列。
- 两条导数式里，$x_1$、$x_2$ 的系数是 $A$，$u$ 的系数是 $B$；输出式里，$x_1$、$x_2$ 的系数是 $C$，$u$ 的系数是 $D$。
- 考卷的叫法：$A$ 是 system matrix（系统矩阵），2025 卷也叫 state-matrix（状态矩阵），$B$ 是 input matrix（输入矩阵），$C$ 是 output matrix（输出矩阵），$D$ 是 feed-forward matrix（前馈矩阵）。

矩阵乘一列，是每一行和这一列对应的数相乘再相加。
所以下面的矩阵式乘开，正好变回三条式子；例如 $A$ 的第二行 $-25,\ -3$ 乘 $\mathbf{x}$，再加 $B$ 的第二格 $0.5$ 乘 $u$，得 $-25x_1-3x_2+0.5u$，就是 $\dot{x}_2$：
$$
\underbrace{\begin{bmatrix}\dot{x}_1\\\dot{x}_2\end{bmatrix}}_{\dot{\mathbf{x}}}=\underbrace{\begin{bmatrix}0&1\\-25&-3\end{bmatrix}}_{A}\underbrace{\begin{bmatrix}x_1\\x_2\end{bmatrix}}_{\mathbf{x}}+\underbrace{\begin{bmatrix}0\\0.5\end{bmatrix}}_{B}u,\qquad y=\underbrace{\begin{bmatrix}1&0\end{bmatrix}}_{C}\mathbf{x}+\underbrace{0}_{D}\,u
$$

任何系统都写成这两条（**要记住**）：
$$
\dot{\mathbf{x}}=A\mathbf{x}+Bu\ \ \text{（状态方程）},\qquad y=C\mathbf{x}+Du\ \ \text{（输出方程）}
$$
画成方框图：$u$ 经 $B$、$\mathbf{x}$ 经 $A$，在求和点加成 $\dot{\mathbf{x}}$；$\dot{\mathbf{x}}$ 经积分器得 $\mathbf{x}$；$\mathbf{x}$ 经 $C$、$u$ 经 $D$，加成 $y$。
	$D$ 让输入不经过状态、直接送到输出，所以叫前馈矩阵：
![[C-I 状态空间结构图.png]]
填矩阵的规则（**要记住**）：$\dot{x}_i$ 的方程填 $A$、$B$ 的第 $i$ 行，其中 $x_j$ 的系数填 $A$ 的第 $j$ 列，$u$ 的系数填 $B$；输出方程里 $x_j$ 的系数填 $C$ 的第 $j$ 列，$u$ 的系数是 $D$；没有出现的填 0。
本篇的题都是 $D=0$，答案里也写上 $D=0$。

#### 由方框图写状态方程

方框图怎样读，拿 2024 卷的 Figure 3 来看。
它画的就是上面那辆小车的运动方程 $m\ddot{y}=u-ky-b\dot{y}$（字母代替了 2、50、6）：$\dot{x}_2$ 是加速度，左边的积分器把它积成速度 $x_2$，右边的再积成位移 $x_1=y$；两个积分器的输出，正是第 1 步选的两个状态：
![[真题 2024 卷 Figure 3.png]]
- 箭头是信号走的方向：$u$ 从最左边进来，往右走。
- 方框把进来的信号乘上方框里的式子，再送出去：$u$ 进 $\dfrac{1}{m}$，出来是 $\dfrac{1}{m}u$。
- 圆圈是**求和点**（画成 $\Sigma$ 或带叉的圆），按每一路旁边的 $+$、$-$ 把几路信号相加：上面的圆圈收到左边来的 $\dfrac{1}{m}u$（$+$）和下面送上来的一路（$-$），相加的结果是 $\dot{x}_2$。
- 一条线分出两支，两支上是同一个信号：$x_2$ 一支往右进下一个 $\int$，一支往下进 $\dfrac{b}{m}$。

方框里的式子是传递函数：零初始条件下，**乘 $s$ 就是求导**，除以 $s$ 就是积分。

方框图上有三种方框（**要记住**）：
- **增益**（方框里只有一个常数）：输出不取作状态。
- **积分器**（画成 $\dfrac{1}{s}$ 或 $\int$）：输出是一个状态，进积分器的信号就是这个状态的导数。
- **一阶方框** $\dfrac{K}{s+a}$（$K$、$a$ 是常数）：输出 $x$ 是一个状态；进来的信号记作 $v$，方程是 $\dot{x}=-a\,x+K\,v$。
	来由：大写字母是信号的拉普拉斯变换，$X$ 对应 $x$，$V$ 对应 $v$；方框的意思是 $X=\dfrac{K}{s+a}V$；两边乘 $s+a$ 得 $sX+aX=KV$；$sX$ 换回时间是 $\dot{x}$（乘 $s$ 就是求导），得 $\dot{x}+a\,x=K\,v$；移项。

Figure 3 里，$\dfrac{1}{m}$、$\dfrac{b}{m}$、$\dfrac{k}{m}$ 是增益，两个 $\int$ 是积分器。

进方框的信号来自求和点时，每一路带着它的正负号写进 $v$。
	例：[[#2025 卷 Q3(b)(i)：k = 2 时的状态方程（5 分）|2025 卷 Figure 3b]] 里的方框 $\dfrac{1}{s+3}$（$K=1$、$a=3$），输出记作 $x_1$，进来的是求和点给的 $u-x_2$（$u$ 带 $+$，$x_2$ 带 $-$），所以 $\dot{x}_1=-3x_1+(u-x_2)$。
	$K\neq1$ 时 $K$ 乘整个 $v$：方框 $\dfrac{2}{s+5}$ 进来 $u-x_2$，$\dot{x}=-5x+2(u-x_2)$；分母是 $s-2$ 时 $a=-2$，$\dot{x}=2x+v$。

> [!example]- 为什么积分器、一阶方框的输出是状态，增益的不是（理解用，考场不写）
> 状态是知道了此刻的值、再知道以后的输入，就能算出以后的量；要算出以后，就得把过去累积下来的东西记住。
> 增益的输出只由这一刻的输入算出，不用记住过去；积分器要记住一直累积到现在的值。
> 一阶方框可以拆成：输入先乘 $K$，进一个积分器，积分器的输出再乘 $a$ 送回去减掉，就是 $\dot{x}=-a\,x+K\,v$：
> ![[C-II 一阶方框拆开.png]]
> 左边是一阶方框，中间是拆开的样子（积分器的输出 $x$ 就是状态），右边是同一件事的信号流图。

### 2023 卷 Q3(b)：质量-弹簧-阻尼系统，由运动方程写状态方程（5 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (b) Write down the state equations and the output equation of the system. [5]

卷面上的 Figure Q3：
![[真题 2023 卷 Figure Q3.png|180]]
前一问（受力图、运动方程）在 [[题目 B 物理系统建模#2023 卷 Q3(a)：竖直的质量-弹簧-阻尼（5 分）|题目 B 的 B1]] 里做，这里直接用它的运动方程：
$$
m\ddot{y}=u-ky-b\dot{y}
$$

题目要两样：**状态方程**（state equations）和**输出方程**（output equation）。
做法是四步：选状态 → 写每个状态的导数 → 写输出 → 填矩阵。

**第 1 步，选状态。** 一个质量取两个状态变量，位移和速度：$x_1=y$，$x_2=\dot{y}$（**要记住**）。

**第 2 步，写每个状态的导数。**
- 位移的导数就是速度：$\dot{x}_1=\dot{y}=x_2$（**要记住**）。
- 速度的导数是加速度 $\ddot{y}$，由运动方程 $m\ddot{y}=u-ky-b\dot{y}$ 得到。
	两边除以 $m$：$\ddot{y}=-\dfrac{k}{m}y-\dfrac{b}{m}\dot{y}+\dfrac{1}{m}u$。
	再把 $y$ 写成 $x_1$，$\dot{y}$ 写成 $x_2$：$\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$。

**第 3 步，写输出。** 题目说 $y(t)$ 是位移，输出就是位移：$y=x_1$。

**第 4 步，填矩阵。**
按[[#状态方程和输出方程|填矩阵的规则]]逐行填：第 $i$ 条方程填第 $i$ 行，$x_j$ 的系数填第 $j$ 列，$u$ 的系数进 $B$（输出方程里进 $D$），没有出现的填 0。
- $\dot{x}_1=0\,x_1+1\,x_2+0\,u$：$A$ 的第一行是 $0,\ 1$，$B$ 的第一格是 0。
- $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$：$A$ 的第二行是 $-\dfrac{k}{m},\ -\dfrac{b}{m}$，$B$ 的第二格是 $\dfrac{1}{m}$。
- $y=1\,x_1+0\,x_2+0\,u$：$C=\begin{bmatrix}1&0\end{bmatrix}$；输出方程里没有 $u$，所以 $D=0$。

合起来：
$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$

**要记住**：一个质量取位移、速度两个状态（$x_1=y$，$x_2=\dot{y}$）；$\dot{x}_1=x_2$；$\dot{x}_2$ 由运动方程两边除以 $m$ 得到。

> [!success] 考场答案
> - From part (a), the equation of motion is $m\ddot{y}+b\dot{y}+ky=u$, so $\ddot{y}=-\dfrac{k}{m}y-\dfrac{b}{m}\dot{y}+\dfrac{1}{m}u$.
> - **State variables**: $x_1=y$ (displacement) and $x_2=\dot{y}$ (velocity).
> - **State equations**: $\dot{x}_1=x_2$ and $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$.
> - **Output equation**: $y=x_1$.
>
> In **matrix form**:
> $$
> \begin{bmatrix}\dot{x}_1\\\dot{x}_2\end{bmatrix}=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix}u,\qquad y=\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+0\,u
> $$

### 2024 卷 Q3(a)：由方框图写状态方程和输出方程（7 分）

> A block diagram of a mechanical system is shown in Figure 3.
> (a) Starting from the block diagram shown in Figure 3, obtain the state equation and output equation for the system. [7]

卷面上的 Figure 3：
![[真题 2024 卷 Figure 3.png]]

题目要从方框图写出**状态方程**和**输出方程**；状态是两个积分器的输出 $x_1$、$x_2$。
做法：每次只看一个积分器，"进积分器的信号 = 它输出的导数"，把进来的信号沿着线往回读出来：
![[答案 C 2024 卷 Q3a 逐个积分器写方程.png|400]]
蓝色是正在写的积分器，橙色是送进它的信号。

1. 右边的积分器：进来的是 $x_2$，出来的是 $x_1$；进入积分器的信号是它输出的导数（**要记住**），所以 $\dot{x}_1=x_2$。
2. 左边的积分器：出来的是 $x_2$，进来的是上面那个求和点的输出。
	先写下面的求和点，两路都是加号：$\dfrac{b}{m}x_2+\dfrac{k}{m}x_1$。
	再写上面的求和点：$u$ 经过 $\dfrac{1}{m}$ 带加号，下面送上来的带减号。
	所以 $\dot{x}_2=\dfrac{1}{m}u-\left(\dfrac{b}{m}x_2+\dfrac{k}{m}x_1\right)$。
	展开是 $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$。
3. 输出：图上输出 $y$ 就是右边积分器的输出，$y=x_1$。

填矩阵：
- $\dot{x}_1=0\,x_1+1\,x_2+0\,u$：$A$ 的第一行 $0,\ 1$，$B$ 的第一格 0。
- $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$：$A$ 的第二行 $-\dfrac{k}{m},\ -\dfrac{b}{m}$，$B$ 的第二格 $\dfrac{1}{m}$。
- $y=1\,x_1+0\,x_2$：$C=\begin{bmatrix}1&0\end{bmatrix}$，$D=0$。

$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$

**要记住**：积分器的输出是状态，积分器的输入就是这个状态的导数。

> [!success] 考场答案
> - **State variables**: the **outputs of the two integrators**, $x_1=y$ and $x_2$, as marked in Figure 3.
> - **Right-hand integrator**: its input is $x_2$ and its output is $x_1$, so $\dot{x}_1=x_2$.
> - **Lower summing junction**: its output is $\dfrac{b}{m}x_2+\dfrac{k}{m}x_1$.
> - **Upper summing junction**: its output is $\dot{x}_2$, the input of the left-hand integrator, so
> 	$\dot{x}_2=\dfrac{1}{m}u-\left(\dfrac{b}{m}x_2+\dfrac{k}{m}x_1\right)=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$.
> - **Output**: $y=x_1$.
>
> The **state equation** is
> $$
> \begin{bmatrix}\dot{x}_1\\\dot{x}_2\end{bmatrix}=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix}u
> $$
> and the **output equation** is
> $$
> y=\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+0\,u
> $$

### 2025 卷 Q3(a)：三个状态的方框图（5 分）

> (a) Write down the state equations (state-matrix and output matrix) for the industrial automatic control system with the block diagram presented in Figure 3a, assuming that U is the input and Y is the output of the system. [5]

卷面上的 Figure 3a（图上输入标的是 $X$，题干说按 $U$ 处理）：
![[真题 2025 卷 Figure 3a.png]]

题目要由方框图写状态方程，点名要**状态矩阵**（state-matrix，$A$）和**输出矩阵**（output matrix，$C$）。
三个方框的输出 $x_1$、$x_2$、$x_3$ 是状态（$\dfrac{0.5}{s}$ 也算一阶方框：$a=0$、$K=0.5$）。
逐个方框写：$\dfrac{K}{s+a}$ 方框（$v$ 是进入方框的信号）一律写成 $\dot{x}=-a\,x+K\,v$（**要记住**）。
分母写成 $s+a$ 才读得出 $a$：$s+3$ 是 $a=3$；$s-2$ 是 $a=-2$，所以 $-a=+2$。
![[答案 C 2025 卷 Q3a 逐个方框写方程.png]]
蓝色是正在写的方框，橙色是送进它的信号。

| 方框 | 进来的信号 $v$ | $-a$ 与 $K$ | 方程 |
| --- | --- | --- | --- |
| $\dfrac{1}{s+3}$，输出 $x_1$ | $u-x_3$ | $-3$，$1$ | $\dot{x}_1=-3x_1+u-x_3$ |
| $\dfrac{0.5}{s}$，输出 $x_2$ | $x_1$ | $0$，$0.5$ | $\dot{x}_2=0.5x_1$ |
| $\dfrac{1}{s-2}$，输出 $x_3$ | $x_1+x_2$ | $+2$，$1$ | $\dot{x}_3=2x_3+x_1+x_2$ |

输出的求和点收到两路，都是加号：$y=x_2+x_3$。

最后填矩阵：
- $\dot{x}_1=-3x_1+0\,x_2-1\,x_3+1\,u$：$A$ 的第一行 $-3,\ 0,\ -1$，$B$ 的第一格 1。
- $\dot{x}_2=0.5x_1+0\,x_2+0\,x_3+0\,u$：$A$ 的第二行 $0.5,\ 0,\ 0$，$B$ 的第二格 0。
- $\dot{x}_3=1\,x_1+1\,x_2+2x_3+0\,u$：$A$ 的第三行 $1,\ 1,\ 2$，$B$ 的第三格 0。
- $y=0\,x_1+1\,x_2+1\,x_3+0\,u$：$C=\begin{bmatrix}0&1&1\end{bmatrix}$，$D=0$。

**要记住**：一阶方框 $\dfrac{K}{s+a}$，输入 $v$、输出 $x$：$\dot{x}=-a\,x+K\,v$。

> [!success] 考场答案
> - The input is labelled $X$ in Figure 3a; it is **taken as $U$**, as stated in the question.
> - **States**: $x_1$, $x_2$ and $x_3$ are the **outputs of the three blocks**, as marked in the figure.
> - Block $\dfrac{1}{s+3}$, input $U-X_3$: $(s+3)X_1=U-X_3$, so $\dot{x}_1=-3x_1-x_3+u$.
> - Block $\dfrac{0.5}{s}$, input $X_1$: $sX_2=0.5X_1$, so $\dot{x}_2=0.5x_1$.
> - Block $\dfrac{1}{s-2}$, input $X_1+X_2$: $(s-2)X_3=X_1+X_2$, so $\dot{x}_3=x_1+x_2+2x_3$.
> - **Output equation**: $y=x_2+x_3$.
>
> In **matrix form**, with **state matrix** $A$ and **output matrix** $C$:
> $$
> \begin{bmatrix}\dot{x}_1\\\dot{x}_2\\\dot{x}_3\end{bmatrix}=\underbrace{\begin{bmatrix}-3&0&-1\\0.5&0&0\\1&1&2\end{bmatrix}}_{A}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\underbrace{\begin{bmatrix}1\\0\\0\end{bmatrix}}_{B}u,\qquad y=\underbrace{\begin{bmatrix}0&1&1\end{bmatrix}}_{C}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix},\qquad D=0
> $$

### 2025 卷 Q3(b)(i)：k = 2 时的状态方程（5 分）

> (b) Given the tuneable control system shown in Figure 3b,
> (i) For tunning control gain $k=2$, write out the state-equations [5]

题目要 $k=2$ 时的**状态方程**；下一问 (ii) 要用 $C$ 求传递函数，所以输出方程和四个矩阵也一起写。

卷面上的 Figure 3b（$k$ 是可调增益）：
![[真题 2025 卷 Figure 3b.png]]
$k$ 是增益，不产生状态；两个一阶方框的输出 $x_1$、$x_2$ 是状态。

两个一阶方框照样用 $\dot{x}=-a\,x+K\,v$（**要记住**）：
- $\dfrac{1}{s+3}$：进来的是 $u-x_2$，$-a=-3$，$K=1$，所以 $\dot{x}_1=-3x_1+u-x_2$。
- $\dfrac{1}{s-2}$：进来的是 $x_1$，$-a=+2$，$K=1$，所以 $\dot{x}_2=2x_2+x_1$。
- 输出的求和点收到两路：$x_1$ 直接到，$x_2$ 经过增益 $k$ 到，所以 $y=x_1+k\,x_2=x_1+2x_2$。

下图蓝色是正在写的量，橙色是送进来的信号：
![[答案 C 2025 卷 Q3b 逐个方框写方程.png]]
图中第 4 格：行是 $\dot{x}_1$、$\dot{x}_2$、$y$，列是 $x_1$、$x_2$、$u$，四块灰底就是四个矩阵：
$$
A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=\begin{bmatrix}1&2\end{bmatrix},\quad D=0
$$
只在输出那一路上的增益，只进 $C$、不进 $A$（**要记住**）：这里 $k$ 不进任何方框的输入。

**要记住**：积分器和一阶方框 $\dfrac{K}{s+a}$ 的输出是状态，增益不产生状态；$\dfrac{K}{s+a}$：$\dot{x}=-a\,x+K\,v$；只在输出那一路上的增益只进 $C$。

> [!success] 考场答案
> - **States**: $x_1$ is the **output of $\dfrac{1}{s+3}$** and $x_2$ is the **output of $\dfrac{1}{s-2}$**, as marked in Figure 3b; the gain $k$ adds no state.
> - Block $\dfrac{1}{s+3}$, input $U-X_2$: $(s+3)X_1=U-X_2$, so $\dot{x}_1=-3x_1-x_2+u$.
> - Block $\dfrac{1}{s-2}$, input $X_1$: $(s-2)X_2=X_1$, so $\dot{x}_2=x_1+2x_2$.
> - **Output equation**: $y=x_1+k\,x_2=x_1+2x_2$ for $k=2$.
>
> In **matrix form**:
> $$
> \begin{bmatrix}\dot{x}_1\\\dot{x}_2\end{bmatrix}=\begin{bmatrix}-3&-1\\1&2\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+\begin{bmatrix}1\\0\end{bmatrix}u,\qquad y=\begin{bmatrix}1&2\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+0\,u
> $$

> 讲义里的详细版：[[C-I 状态空间模型#3.1 四个步骤|写状态方程的四个步骤]]、[[C-I 状态空间模型#3.2 例：弹簧-质量-阻尼|例：弹簧-质量-阻尼]]、[[C-II 信号流图与标准形#2.2 一阶方框|一阶方框]]、[[C-II 信号流图与标准形#2.3 例：带反馈的方框图|例：带反馈的方框图]]。

## C2 标准形与信号流图

2022 卷一道大题考了 3 问，共 11 分：题目给出一种规整写法的矩阵，要改写成另一种，再写出方程，画信号流图。

### 要用的知识

#### 相变量形与能控标准形

同一个传递函数可以写成好几套 $A$、$B$、$C$；考的是相变量形和能控标准形，矩阵里的数直接从传递函数的系数抄。
先把分母最高次的系数化成 1；三阶时写成 $\dfrac{Y}{U}=\dfrac{b_2s^{2}+b_1s+b_0}{s^{3}+a_2s^{2}+a_1s+a_0}$。

**相变量形**（phase-variable form）（**要记住**）：
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-a_0&-a_1&-a_2\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}b_0&b_1&b_2\end{bmatrix},\quad D=0
$$
- $A$ 的最后一行：分母系数从常数项抄起，全部变号；上面几行，每行只有对角线右边那一格是 1。
- $C$：分子系数从常数项抄起，不变号；分子缺哪一次，那一格填 0。
- $B$：只有最下面一格是 1。
- 分母几阶，就有几个状态：$x_1$ 和它的各阶导数（$x_2=\dot{x}_1$，$x_3=\ddot{x}_1$），这样取的状态叫**相变量**（phase variables）。

例：$\dfrac{3s^{2}+5s+24}{s^{3}+7s^{2}+14s+8}$ 的相变量形：
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-8&-14&-7\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}24&5&3\end{bmatrix},\quad D=0
$$

**能控标准形**（controller canonical form）（**要记住**）：状态还是这几个，只是编号倒过来（三阶时 $x_1$ 和 $x_3$ 对调）。
所以 $A$ 上下倒、再左右倒，$B$ 上下倒，$C$ 左右倒：
$$
A=\begin{bmatrix}-a_2&-a_1&-a_0\\1&0&0\\0&1&0\end{bmatrix},\quad B=\begin{bmatrix}1\\0\\0\end{bmatrix},\quad C=\begin{bmatrix}b_2&b_1&b_0\end{bmatrix},\quad D=0
$$
例：同一个传递函数的能控标准形是 $A=\begin{bmatrix}-7&-14&-8\\1&0&0\\0&1&0\end{bmatrix}$，$B=\begin{bmatrix}1\\0\\0\end{bmatrix}$，$C=\begin{bmatrix}3&5&24\end{bmatrix}$。
认法：变了号的分母系数在 $A$ 的最后一行是相变量形，在第一行是能控标准形。

#### 信号流图

**信号流图**（signal-flow graph）是方框图的简化画法：
- 每个信号画成一个小圆圈，叫**节点**（node）。
- 带箭头的线叫**支路**（branch），旁边的数叫**增益**（gain）：起点的信号乘这个数，送到终点；积分器画成增益为 $\dfrac{1}{s}$ 的支路。
- 一个节点的值，等于所有指向它的支路送来的量相加；从一个节点出去的每条支路，都拿到这个节点的值（**要记住**）。

下图左边是方框 $\dfrac{K}{s+a}$，中间是它拆成积分器加反馈的方框图，右边是同一件事的信号流图：方框变成支路，求和点变成节点 $\dot{x}$，反馈方框 $a$ 连同减号变成增益 $-a$ 的支路：
![[C-II 一阶方框拆开.png]]

照方程画：方程左边的量是一个节点，右边有几项，这个节点就收到几条支路。
	例：$\dot{x}_3=-8x_1-14x_2-7x_3+u$，节点 $\dot{x}_3$ 收到四条支路，从 $x_1$、$x_2$、$x_3$、$u$ 来，增益是 $-8$、$-14$、$-7$、1。

[[#相变量形与能控标准形|相变量形与能控标准形]]里那个例子画成信号流图，上面是相变量形，下面是能控标准形：
![[答案 C 两种标准形的信号流图.png]]
- 灰色：三个积分器连成一串。
- 蓝色：回到第一个节点的三条支路，增益是变了号的分母系数。
- 橙色：到 $y$ 的三条支路，增益是分子的系数。

两张图只差红字的编号：相变量形从右往左编，能控标准形从左往右编。

### 2022 卷 Q2(b)：能控标准形改写成相变量形，写方程，画信号流图（11 分）

> (b) A system can be represented in controller canonical form as shown below:
> $$
> \dot{\underline{x}}=\begin{bmatrix}-6&-4&-2\\1&0&0\\0&1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\begin{bmatrix}1\\0\\0\end{bmatrix}u,\qquad y=\begin{bmatrix}1&4&6\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}
> $$
> (i) Represent the system in phase-variable form. [5]
> (ii) Write down the state equations and the output equation of the system from (i). [3]
> (iii) Obtain a signal flow diagram corresponding to the phase-variable form from (i). [3]

卷面的 $\underline{x}$ 就是状态那一列 $\mathbf{x}$。
三问一条线：(i) 把能控标准形**改写成相变量形** → (ii) 由 (i) **写出状态方程和输出方程** → (iii) 照方程**画信号流图**。

#### (i) 改写成相变量形

两种写法用的是同一组状态，只是编号的方向相反，所以把行、列都倒过来就行（**要记住**）。
分两步写：
1. 改名：把 $x_1$ 改叫 $x_3$，$x_3$ 改叫 $x_1$，$x_2$ 不动，数字先不动。
2. 按 1、2、3 的次序重排方程和状态。
	原来的第 1 行写的是 $\dot{x}_1$ 的方程，改名以后它是 $\dot{x}_3$ 的方程，要挪到第 3 行，所以**行要倒过来**。
	原来的第 1 列是 $x_1$ 的系数，改名以后是 $x_3$ 的系数，要挪到第 3 列，所以**列也要倒过来**。
	$B$ 的每一格对应一条方程，跟着行倒，也就是上下倒。
	$C$ 的每一格对应一个状态，跟着列倒，也就是左右倒。

左边是题目给的能控标准形，右边是改写以后的相变量形，同一种颜色是同一条方程：
![[答案 C 2022 卷 Q2b 行列倒序.png]]
- 蓝色的第一行是 $\dot{x}_1$ 的方程，改名后是 $\dot{x}_3$ 的方程，搬到最后一行，行里的数字也左右倒过来，$-6,-4,-2$ 变成 $-2,-4,-6$。
- 绿色的第二行是 $\dot{x}_2=x_1$，改名后是 $\dot{x}_2=x_3$，还在第二行，1 从第一列挪到第三列：$0,0,1$。
- 橙色的第三行是 $\dot{x}_3=x_2$，改名后是 $\dot{x}_1=x_2$，挪到第一行：$0,1,0$。

$C$ 也跟着列左右倒：$\begin{bmatrix}1&4&6\end{bmatrix}$ 变成 $\begin{bmatrix}6&4&1\end{bmatrix}$。
输出方程里没有 $u$，所以 $D=0$。
结果是：
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-2&-4&-6\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}6&4&1\end{bmatrix},\quad D=0
$$

> [!success] 考场答案 (i)
> (i) The two forms use the same states **numbered in the opposite order**.
> **Step 1**: **renumber the states in reverse order** ($x_1\to x_3$, $x_2\to x_2$, $x_3\to x_1$):
> $$
> \begin{bmatrix}\dot{x}_3\\\dot{x}_2\\\dot{x}_1\end{bmatrix}=\begin{bmatrix}-6&-4&-2\\1&0&0\\0&1&0\end{bmatrix}\begin{bmatrix}x_3\\x_2\\x_1\end{bmatrix}+\begin{bmatrix}1\\0\\0\end{bmatrix}u,\qquad y=\begin{bmatrix}1&4&6\end{bmatrix}\begin{bmatrix}x_3\\x_2\\x_1\end{bmatrix}
> $$
> **Step 2**: **rearrange in ascending order**, i.e. reverse the rows and columns of $A$, the rows of $B$ and the columns of $C$. This gives the **phase-variable form**:
> $$
> \begin{bmatrix}\dot{x}_1\\\dot{x}_2\\\dot{x}_3\end{bmatrix}=\begin{bmatrix}0&1&0\\0&0&1\\-2&-4&-6\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\begin{bmatrix}0\\0\\1\end{bmatrix}u,\qquad y=\begin{bmatrix}6&4&1\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}
> $$

#### (ii) 写出方程

把 (i) 的相变量形按矩阵乘法一行一行展开：
- $A$ 第一行 $0,\ 1,\ 0$，$B$ 第一格 0：$\dot{x}_1=x_2$。
- $A$ 第二行 $0,\ 0,\ 1$，$B$ 第二格 0：$\dot{x}_2=x_3$。
- $A$ 第三行 $-2,\ -4,\ -6$，$B$ 第三格 1：$\dot{x}_3=-2x_1-4x_2-6x_3+u$。
- $C=\begin{bmatrix}6&4&1\end{bmatrix}$：$y=6x_1+4x_2+x_3$。

> [!success] 考场答案 (ii)
> (ii) Reading the matrices row by row:
> - **State equations**: $\dot{x}_1=x_2$, $\dot{x}_2=x_3$, $\dot{x}_3=-2x_1-4x_2-6x_3+u$.
> - **Output equation**: $y=6x_1+4x_2+x_3$.

#### (iii) 画信号流图

照 (ii) 的四条方程画。
每个信号一个节点：输入 $u$、$\dot{x}_3$、三个状态 $x_3$、$x_2$、$x_1$、输出 $y$；$\dot{x}_2$、$\dot{x}_1$ 不用另画，因为 $\dot{x}_2=x_3$、$\dot{x}_1=x_2$ 已经是节点。
分三步画：
![[答案 C 2022 卷 Q2b 信号流图.png]]
- 第 1 格：从左到右排好节点 $u$、$\dot{x}_3$、$x_3$、$x_2$、$x_1$、$y$。
	$u$ 到 $\dot{x}_3$ 画增益 1 的支路（$\dot{x}_3$ 的方程里 $u$ 的系数是 1）。
	$\dot{x}_3$ 积一次是 $x_3$，再积是 $x_2$（因为 $\dot{x}_2=x_3$），再积是 $x_1$（因为 $\dot{x}_1=x_2$），所以三条 $\dfrac{1}{s}$ 连成一串。
- 第 2 格：$\dot{x}_3$ 的方程除了 $u$，还有三项，再画从 $x_3$、$x_2$、$x_1$ 回到 $\dot{x}_3$ 的三条支路，增益依次是 $-6$、$-4$、$-2$。
- 第 3 格：$y$ 的方程有三项，画从 $x_3$、$x_2$、$x_1$ 到 $y$ 的三条支路，增益依次是 1、4、6。

**要记住**：能控标准形和相变量形的状态编号相反：$A$ 的行、列都倒过来，$B$ 上下倒，$C$ 左右倒。

> [!success] 考场答案 (iii)
> (iii) **Signal flow diagram** (to be drawn in the answer):
> ![[答案 C 2022 卷 Q2b 信号流图 完成.png]]

### Tutorial C Q2(a)(b)(c)：PD 控制闭环的相变量形与信号流图

> (a) Determine the open-loop transfer function for the system shown in Figure Q2 and hence obtain an expression for the closed-loop transfer function. [4]
> (b) Find the state-space representation in phase-variable form for the above closed-loop system.
> Assume $k_p=2$ and $k_d=1$. [9]
> (c) Draw a signal flow diagram for the above system, assuming phase-variable form. [3]

Tutorial C 的 Figure Q2：
![[Tutorial C Figure Q2.png]]

三问一条线：(a) **开环、闭环传递函数** → (b) 代数后写成**相变量形的状态空间** → (c) 画**信号流图**。

#### (a) 开环、闭环传递函数

- 第一个求和点出来的误差分成两路，一路过 $k_ds$、一路过 $k_p$，在第二个求和点相加：并联相加，合起来是 PD 控制器（比例-微分，proportional–derivative）$k_ds+k_p$。
- 它再和被控对象（plant，图里的 $\dfrac{s+1}{s^{3}+s^{2}+1}$）串联，相乘；在第一个求和点剪断反馈线，沿这一路相乘就是开环传递函数 $L$：
$$
L(s)=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}
$$
- 图上的输入记作 $R$（设定值），输出记作 $Y$。
- 反馈线上没有方框，在第一个求和点带减号，叫单位负反馈：进控制器的是 $R-Y$。
- 所以 $Y=L\,(R-Y)$；移项得 $(1+L)\,Y=L\,R$，闭环传递函数 $T=\dfrac{Y}{R}=\dfrac{L}{1+L}$。
	分子、分母同乘 $s^{3}+s^{2}+1$，再把 $(k_ds+k_p)(s+1)=k_ds^{2}+(k_d+k_p)s+k_p$ 加到分母上：
$$
T(s)=\frac{L}{1+L}=\frac{k_ds^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}
$$

#### (b) 相变量形

代入 $k_p=2$、$k_d=1$：分母里 $1+k_d=2$，$k_d+k_p=3$，$1+k_p=3$；分子是 $k_d=1$、$k_d+k_p=3$、$k_p=2$。
$$
T(s)=\frac{Y}{R}=\frac{s^{2}+3s+2}{s^{3}+2s^{2}+3s+3}
$$
写过程时拆成两级：先过分母，得到中间量 $X_1$；再过分子，得到 $Y$：
![[答案 C Tutorial C Q2b 拆成两级.png]]
	因为分子里有 $s$：直接交叉相乘再换回时间，右边会出现 $\dot{r}$、$\ddot{r}$，状态方程的右边只能有状态和输入，放不下。
	拆开以后，分母那一级的分子是 1，右边只剩 $r$；分子那一级的导数都落在 $x_1$ 上，而 $\dot{x}_1$、$\ddot{x}_1$ 就是状态 $x_2$、$x_3$，换得掉。
输入是设定值 $R$（希望输出达到的值），在状态方程里代替 $u$。
- 分母那一级：$X_1=\dfrac{1}{s^{3}+2s^{2}+3s+3}\,R$，即 $(s^{3}+2s^{2}+3s+3)X_1=R$。
	换回时间的函数：$\dddot{x}_1+2\ddot{x}_1+3\dot{x}_1+3x_1=r$。
- 取相变量 $x_1$，$x_2=\dot{x}_1$，$x_3=\ddot{x}_1$，三条状态方程：
	$\dot{x}_1=x_2$，$\dot{x}_2=x_3$；最高阶的 $\dddot{x}_1$ 就是 $\dot{x}_3$，移项得 $\dot{x}_3=-3x_1-3x_2-2x_3+r$。
- 分子那一级：$Y=(s^{2}+3s+2)X_1$，即 $y=\ddot{x}_1+3\dot{x}_1+2x_1=2x_1+3x_2+x_3$。

填矩阵（$r$ 的系数进 $B$）：
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-3&-3&-2\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}2&3&1\end{bmatrix},\quad D=0
$$

**要记住**：相变量形：$\dfrac{b_2s^{2}+b_1s+b_0}{s^{3}+a_2s^{2}+a_1s+a_0}$ 的 $A$ 最后一行是 $-a_0,\ -a_1,\ -a_2$，上面两行是 $0,1,0$ 和 $0,0,1$；$B$ 只有最下面一格是 1；$C=\begin{bmatrix}b_0&b_1&b_2\end{bmatrix}$。

#### (c) 信号流图

照 (b) 的方程画：
![[答案 C Tutorial C Q2c 信号流图.png]]
- 三个积分器排成一串，$\dot{x}_3\to x_3\to x_2\to x_1$；$r$ 到 $\dot{x}_3$ 是增益 1 的支路。
- $\dot{x}_3$ 还收到三条蓝色支路：从 $x_3$、$x_2$、$x_1$ 来的 $-2$、$-3$、$-3$。
- $y$ 收到三条绿色支路：从 $x_3$、$x_2$、$x_1$ 来的 $1$、$3$、$2$。

> [!success] 考场答案
> (a) The **open-loop** transfer function (feedback path cut) is $L(s)=\dfrac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}$. With **unity negative feedback**, $Y=L(R-Y)$, so the **closed-loop** transfer function is
> $$
> \begin{aligned}
> T(s)=\frac{L(s)}{1+L(s)}&=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1+(k_ds+k_p)(s+1)}\\
> &=\frac{k_ds^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}
> \end{aligned}
> $$
>
> (b) **Step 1**: substitute $k_p=2$ and $k_d=1$:
> $$
> T(s)=\frac{Y(s)}{R(s)}=\frac{s^{2}+3s+2}{s^{3}+2s^{2}+3s+3}
> $$
> **Step 2**: **separate the denominator and the numerator** with an intermediate variable $X_1(s)$:
> $$
> \frac{X_1(s)}{R(s)}=\frac{1}{s^{3}+2s^{2}+3s+3},\qquad Y(s)=(s^{2}+3s+2)\,X_1(s)
> $$
> **Step 3**: the denominator gives, with zero initial conditions, $\dddot{x}_1+2\ddot{x}_1+3\dot{x}_1+3x_1=r$.
> Choose the **phase variables** $x_1$, $x_2=\dot{x}_1$, $x_3=\ddot{x}_1$; the **state equations** are
> $$
> \dot{x}_1=x_2,\qquad \dot{x}_2=x_3,\qquad \dot{x}_3=-3x_1-3x_2-2x_3+r
> $$
> **Step 4**: the numerator gives the **output equation** $y=\ddot{x}_1+3\dot{x}_1+2x_1=2x_1+3x_2+x_3$.
> **Step 5**: in **matrix form**
> $$
> \begin{bmatrix}\dot{x}_1\\\dot{x}_2\\\dot{x}_3\end{bmatrix}=\begin{bmatrix}0&1&0\\0&0&1\\-3&-3&-2\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\begin{bmatrix}0\\0\\1\end{bmatrix}r,\qquad y=\begin{bmatrix}2&3&1\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+0\,r
> $$
>
> (c) **Signal flow diagram** (to be drawn in the answer):
> ![[答案 C Tutorial C Q2c 信号流图.png]]

> 讲义里的详细版：[[C-II 信号流图与标准形#3.2 相变量形|相变量形]]、[[C-II 信号流图与标准形#3.3 能控标准形|能控标准形]]、[[C-II 信号流图与标准形#1.2 由状态方程画信号流图|由状态方程画信号流图]]。

## C3 由状态空间求传递函数

2023、2024、2025 三份卷都考过，共 20 分。
题干都给了公式 $G(s)=C(sI-A)^{-1}B+D$。
题干把 $A$、$B$、$C$、$D$、$I$ 依次叫 system matrix（系统矩阵）、input matrix（输入矩阵）、output matrix（输出矩阵）、feed-forward matrix（前馈矩阵）、identity matrix（单位矩阵）。

### 要用的知识

#### 矩阵乘法

左边第 $i$ 行乘右边第 $j$ 列（对应的数相乘再相加），得到结果第 $i$ 行第 $j$ 列的数：
$$
\begin{bmatrix}1&2\\3&4\end{bmatrix}\begin{bmatrix}5\\6\end{bmatrix}=\begin{bmatrix}1\times5+2\times6\\3\times5+4\times6\end{bmatrix}=\begin{bmatrix}17\\39\end{bmatrix},\qquad \begin{bmatrix}1&2\end{bmatrix}\begin{bmatrix}5\\6\end{bmatrix}=1\times5+2\times6=17
$$
- 数乘矩阵是每一格都乘这个数；矩阵相加减是逐格加减。
- 几个矩阵连乘，左右的次序不能交换；连乘里的数可以挪到最前面。

#### 传递函数的公式

$G(s)=C(sI-A)^{-1}B+D$，题干会给。
- $I$ 是**单位矩阵**（identity matrix）：对角线上是 1，其余是 0；$sI$ 就是对角线上为 $s$。
- $(sI-A)^{-1}$ 是 $sI-A$ 的**逆矩阵**（inverse），二阶的求法见[[#二阶矩阵求逆|二阶矩阵求逆]]。

题目的动词是 derive，考场答案开头先写一句来由（**要记住**）：零初始条件下对状态方程做拉普拉斯变换，$s\mathbf{X}=A\mathbf{X}+BU$，得 $\mathbf{X}=(sI-A)^{-1}BU$，再代进 $Y=C\mathbf{X}+DU$。

#### 二阶矩阵求逆

公式（**要记住**）：
$$
\begin{bmatrix}m_{11}&m_{12}\\m_{21}&m_{22}\end{bmatrix}^{-1}=\frac{1}{m_{11}m_{22}-m_{12}m_{21}}\begin{bmatrix}m_{22}&-m_{12}\\-m_{21}&m_{11}\end{bmatrix}
$$
- 分母 $m_{11}m_{22}-m_{12}m_{21}$ 叫**行列式**（determinant，记作 det）：左上乘右下，减去右上乘左下。
- 右边的矩阵叫**伴随矩阵**（adjoint matrix，记作 adj）：左上、右下两个数对调，另外两个变号。

例：$sI-A=\begin{bmatrix}s+3&1\\-1&s-2\end{bmatrix}$（[[#2025 卷 Q3(b)(ii)：k = 2 时的传递函数（5 分）|2025 卷 Q3(b)(ii)]]）：
![[答案 C 二阶行列式与伴随矩阵.png]]
算 $G(s)$ 时，先算 adj 乘 $B$，再用 $C$ 乘，最后除以 det。

### 2025 卷 Q3(b)(ii)：k = 2 时的传递函数（5 分）

> (ii) Starting from the state-space equations obtained in part b(i), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [5]

[[#2025 卷 Q3(b)(i)：k = 2 时的状态方程（5 分）|C1 的 2025 卷 Q3(b)(i)]] 求出：
$$
A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=\begin{bmatrix}1&2\end{bmatrix},\quad D=0
$$

题目要由 (i) 的状态方程**求传递函数**，照题干给的公式 $C(sI-A)^{-1}B+D$ 算，六步：
1. **写 $sI-A$。** $sI=\begin{bmatrix}s&0\\0&s\end{bmatrix}$，逐格相减：
	$sI-A=\begin{bmatrix}s-(-3)&0-(-1)\\0-1&s-2\end{bmatrix}=\begin{bmatrix}s+3&1\\-1&s-2\end{bmatrix}$。
	对角线上是 $s$ 减原来的数，另外两个只变号（**要记住**）。
2. **求行列式。** 左上乘右下，减去右上乘左下：$(s+3)(s-2)-(1)(-1)$。
	展开：$(s+3)(s-2)+1=s^{2}+s-6+1=s^{2}+s-5$。
3. **写伴随矩阵**（对角线上两个对调，另外两个变号，**要记住**）。$s+3$ 和 $s-2$ 对调，$1$ 和 $-1$ 变号：$\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}$。
4. **写逆矩阵。** 伴随矩阵除以行列式：$(sI-A)^{-1}=\dfrac{1}{s^{2}+s-5}\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}$。
5. **乘 $B$。** 先把 $\dfrac{1}{s^{2}+s-5}$ 放一边，只算伴随矩阵乘 $B$：
	$\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}\begin{bmatrix}1\\0\end{bmatrix}=\begin{bmatrix}(s-2)\times1+(-1)\times0\\1\times1+(s+3)\times0\end{bmatrix}=\begin{bmatrix}s-2\\1\end{bmatrix}$。
6. **乘 $C$，加 $D$。** $\begin{bmatrix}1&2\end{bmatrix}\begin{bmatrix}s-2\\1\end{bmatrix}=1\times(s-2)+2\times1=s$，这是分子；分母是放在一边的行列式。
	$D=0$，不用再加。

所以 $G(s)=\dfrac{Y(s)}{U(s)}=\dfrac{s}{s^{2}+s-5}$。

**要记住**：$\begin{bmatrix}m_{11}&m_{12}\\m_{21}&m_{22}\end{bmatrix}^{-1}=\dfrac{1}{m_{11}m_{22}-m_{12}m_{21}}\begin{bmatrix}m_{22}&-m_{12}\\-m_{21}&m_{11}\end{bmatrix}$。

> [!success] 考场答案
> From part b(i):
> $$
> A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=\begin{bmatrix}1&2\end{bmatrix},\quad D=0
> $$
> With zero initial conditions, $s\mathbf{X}=A\mathbf{X}+BU$ gives $\mathbf{X}=(sI-A)^{-1}BU$, and $Y=C\mathbf{X}+DU$, so $G(s)=C(sI-A)^{-1}B+D$.
> **Step 1**: form $sI-A$:
> $$
> sI-A=\begin{bmatrix}s+3&1\\-1&s-2\end{bmatrix}
> $$
> **Step 2**: find the **determinant**:
> $$
> \det(sI-A)=(s+3)(s-2)-(1)(-1)=s^{2}+s-6+1=s^{2}+s-5
> $$
> **Step 3**: write the **adjoint matrix** (swap the main-diagonal elements, change the signs of the other two):
> $$
> \operatorname{adj}(sI-A)=\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}
> $$
> **Step 4**: write the **inverse** (adjoint matrix over determinant):
> $$
> (sI-A)^{-1}=\frac{1}{s^{2}+s-5}\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}
> $$
> **Step 5**: **multiply by $B$**:
> $$
> (sI-A)^{-1}B=\frac{1}{s^{2}+s-5}\begin{bmatrix}s-2\\1\end{bmatrix}
> $$
> **Step 6**: **multiply by $C$ and add $D=0$**:
> $$
> G(s)=\frac{Y(s)}{U(s)}=C(sI-A)^{-1}B+D=\frac{1\cdot(s-2)+2\cdot1}{s^{2}+s-5}=\frac{s}{s^{2}+s-5}
> $$

### 2023 卷 Q3(c)：质量-弹簧-阻尼系统的传递函数（7 分）

> (c) Starting from the state-space equations obtained in part (b), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [7]

题目要从 (b) 的状态方程出发，用题干给的公式 $C(sI-A)^{-1}B+D$ **推出传递函数** $Y(s)/U(s)$。
(b) 问（[[#2023 卷 Q3(b)：质量-弹簧-阻尼系统，由运动方程写状态方程（5 分）|C1 的 2023 卷 Q3(b)]]）求出的四个矩阵是：
$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$
按六步算：
1. **写 $sI-A$。** 逐格相减：$sI-A=\begin{bmatrix}s-0&0-1\\0-\left(-\frac{k}{m}\right)&s-\left(-\frac{b}{m}\right)\end{bmatrix}=\begin{bmatrix}s&-1\\\frac{k}{m}&s+\frac{b}{m}\end{bmatrix}$。
2. **求行列式。** 左上乘右下，减去右上乘左下：$s\left(s+\dfrac{b}{m}\right)-(-1)\left(\dfrac{k}{m}\right)=s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$。
3. **写伴随矩阵**（对角线上两个对调，另外两个变号，**要记住**）。$s$ 和 $s+\dfrac{b}{m}$ 对调，$-1$ 和 $\dfrac{k}{m}$ 变号：$\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
4. **写逆矩阵。** 伴随矩阵除以行列式：$(sI-A)^{-1}=\dfrac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
5. **乘 $B$。** 先放下分母，伴随矩阵 $\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$ 乘 $B=\begin{bmatrix}0\\\frac{1}{m}\end{bmatrix}$：$\begin{bmatrix}\left(s+\frac{b}{m}\right)\times0+1\times\frac{1}{m}\\-\frac{k}{m}\times0+s\times\frac{1}{m}\end{bmatrix}=\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}$。
6. **乘 $C$，加 $D$。** $\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}=1\times\dfrac{1}{m}+0\times\dfrac{s}{m}=\dfrac{1}{m}$，这是分子；分母是放在一边的行列式；$D=0$，不用再加。

所以 $G(s)=\dfrac{Y(s)}{U(s)}=\dfrac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}$，分子、分母同乘 $m$，得 $\dfrac{1}{ms^{2}+bs+k}$。

**要记住**：传递函数的分母是 $\det(sI-A)$；$\begin{bmatrix}m_{11}&m_{12}\\m_{21}&m_{22}\end{bmatrix}^{-1}=\dfrac{1}{m_{11}m_{22}-m_{12}m_{21}}\begin{bmatrix}m_{22}&-m_{12}\\-m_{21}&m_{11}\end{bmatrix}$。

> [!success] 考场答案
> From part (b), with $x_1=y$ and $x_2=\dot{y}$:
> $$
> A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
> $$
> With zero initial conditions, $s\mathbf{X}=A\mathbf{X}+BU$ gives $\mathbf{X}=(sI-A)^{-1}BU$, and $Y=C\mathbf{X}+DU$, so $G(s)=C(sI-A)^{-1}B+D$.
> **Step 1**: form $sI-A$:
> $$
> sI-A=\begin{bmatrix}s&0\\0&s\end{bmatrix}-\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix}=\begin{bmatrix}s&-1\\[6pt]\dfrac{k}{m}&s+\dfrac{b}{m}\end{bmatrix}
> $$
> **Step 2**: find the **determinant**:
> $$
> \det(sI-A)=s\left(s+\frac{b}{m}\right)-(-1)\left(\frac{k}{m}\right)=s^{2}+\frac{b}{m}s+\frac{k}{m}
> $$
> **Step 3**: find the **adjoint matrix** (swap the main-diagonal elements, change the signs of the other two):
> $$
> \operatorname{adj}(sI-A)=\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}
> $$
> **Step 4**: write the **inverse**:
> $$
> (sI-A)^{-1}=\frac{\operatorname{adj}(sI-A)}{\det(sI-A)}=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}
> $$
> **Step 5**: **multiply by $B$**:
> $$
> (sI-A)^{-1}B=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix}=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}
> $$
> **Step 6**: **multiply by $C$ and add $D$**:
> $$
> G(s)=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}+0=\frac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}
> $$
> Multiplying the numerator and denominator by $m$ gives the **transfer function**
> $$
> G(s)=\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
> $$

### 2024 卷 Q3(b)：由方框图得到的状态方程求传递函数（8 分）

> (b) Starting from the state-space equations obtained in part (a), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [8]

题目要从 (a) 的状态方程出发，用题干给的公式 $C(sI-A)^{-1}B+D$ **推出传递函数**。
(a) 问（[[#2024 卷 Q3(a)：由方框图写状态方程和输出方程（7 分）|C1 的 2024 卷 Q3(a)]]）求出的四个矩阵：
$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$
按六步算：
1. **写 $sI-A$。** 对角线上是 $s$ 减原来的数，另外两个变号：$sI-A=\begin{bmatrix}s&-1\\\frac{k}{m}&s+\frac{b}{m}\end{bmatrix}$。
2. **求行列式。** 左上乘右下，减去右上乘左下：$s\left(s+\dfrac{b}{m}\right)+\dfrac{k}{m}=s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$。
3. **写伴随矩阵。** 对角线上两个对调，另外两个变号：$\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
4. **写逆矩阵。** 伴随矩阵除以行列式：$(sI-A)^{-1}=\dfrac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
5. **乘 $B$。** 先放下分母：$\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}\begin{bmatrix}0\\\frac{1}{m}\end{bmatrix}=\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}$。
6. **乘 $C$，加 $D$。** $\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}=\dfrac{1}{m}$，除以行列式，分子、分母同乘 $m$：$G(s)=\dfrac{1}{ms^{2}+bs+k}$。

**要记住**：质量-弹簧-阻尼系统的传递函数是 $\dfrac{1}{ms^{2}+bs+k}$。

> [!success] 考场答案
> From part (a):
> $$
> A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
> $$
> With zero initial conditions, $s\mathbf{X}=A\mathbf{X}+BU$ gives $\mathbf{X}=(sI-A)^{-1}BU$, and $Y=C\mathbf{X}+DU$, so $G(s)=C(sI-A)^{-1}B+D$.
> **Step 1**: form $sI-A$:
> $$
> sI-A=\begin{bmatrix}s&-1\\[6pt]\dfrac{k}{m}&s+\dfrac{b}{m}\end{bmatrix}
> $$
> **Step 2**: find the **determinant**:
> $$
> \det(sI-A)=s\left(s+\frac{b}{m}\right)-(-1)\frac{k}{m}=s^{2}+\frac{b}{m}s+\frac{k}{m}
> $$
> **Step 3**: find the **adjoint matrix** (swap the main-diagonal elements, change the signs of the other two):
> $$
> \operatorname{adj}(sI-A)=\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}
> $$
> **Step 4**: the **inverse** is the adjoint matrix divided by the determinant:
> $$
> (sI-A)^{-1}=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}
> $$
> **Step 5**: **multiply by $B$**:
> $$
> (sI-A)^{-1}B=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}
> $$
> **Step 6**: **multiply by $C$ and add $D=0$**:
> $$
> G(s)=\begin{bmatrix}1&0\end{bmatrix}\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}+0=\frac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}=\frac{1}{ms^{2}+bs+k}
> $$

> 讲义里的详细版：[[C-III 状态反馈与观测器#1.2 二阶系统：六步|二阶系统：六步]]、[[C-III 状态反馈与观测器#1.3 三阶系统|三阶系统]]。

## C4 极点配置与状态反馈

2022 卷考过 1 问，5 分：画图说明怎样把每个状态变量乘上增益送回输入端（状态反馈），让整个回路的极点落到指定的位置。
Tutorial C 和课件各有一道完整的计算题。

### 要用的知识

#### 状态反馈

**极点**（pole）是让传递函数分母为零的 $s$；极点都在 $s$ 平面虚轴的左边（实部为负），系统才稳定，实部越负衰减越快。

**状态反馈**（state feedback）：每个状态乘一个增益，送回输入端（**要记住**）：
$$
u=r-K\mathbf{x},\qquad K=\begin{bmatrix}k_1&k_2&\cdots&k_n\end{bmatrix}
$$
![[C-III 状态反馈 2 加上 K.png]]
蓝线把状态 $\mathbf{x}$ 引出来，乘 $K$ 以后从参考输入 $r$ 里减掉。
代进状态方程得 $\dot{\mathbf{x}}=(A-BK)\mathbf{x}+Br$；闭环极点是特征方程 $\det(sI-A+BK)=0$ 的根（**要记住**）。
选 $K$ 把闭环极点放到想要的位置，叫**极点配置**（pole placement）。

#### 求反馈增益

被控对象写成相变量形、分母是 $s^{3}+a_2s^{2}+a_1s+a_0$ 时，每个增益正好加在一个系数上（**要记住**）：
$$
\det(sI-A+BK)=s^{3}+(a_2+k_3)s^{2}+(a_1+k_2)s+(a_0+k_1)
$$
求增益分两步：
1. 想要的极点每个写成一个因子 $(s-p)$，乘开得 $s^{3}+d_2s^{2}+d_1s+d_0$。
	例：想要 $-1$、$-2$、$-3$：$(s+1)(s+2)(s+3)=s^{3}+6s^{2}+11s+6$。
2. 同次幂的系数相等：$k_1=d_0-a_0$，$k_2=d_1-a_1$，$k_3=d_2-a_2$（**要记住**）。

- $n$ 个增益管 $n$ 个系数，$n$ 个极点都能放到想要的位置；前提是系统**能控**（controllable）：输入能把每个状态都推到想要的值（**要记住**）。
- 状态反馈改不了零点：闭环的零点和被控对象一样。

#### 由超调和调节时间定极点

想要的极点由阶跃响应的两个指标定，公式由 Tutorial 题干给（$\zeta$、$\omega_n$ 见[[题目 A 反馈与稳定性#二阶系统：自然频率与阻尼比|题目 A 的二阶系统]]）：
1. **超调**（overshoot，输出冲过终值的百分比，写成小数 $OS$）定阻尼比：$\zeta=\dfrac{-\ln OS}{\sqrt{\pi^{2}+\ln^{2}OS}}$。
2. **调节时间**（settling time，进入终值 ±2 % 以内、不再出来的时间）$T_s$ 定 $\omega_n=\dfrac{4}{\zeta T_s}$。
3. 一对**主导极点**（dominant poles）是 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$，因子是 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$。
4. 三阶还要第三个极点：放远（实部取主导极点的 5～10 倍），或放在零点旁边（例如零点 $-5$、极点 $-5.1$），它对响应几乎没有影响。

### 2022 卷 Q2(a)：用状态反馈配置闭环极点的一般做法（5 分）

> Use an appropriate diagram to briefly describe the general design approach to place pole locations of a closed-loop system in state-space notation. [5]

题目要**用图说明**（appropriate diagram）**状态空间里配置闭环极点的一般做法**（general design approach）：一张图，加上步骤。
图里画出：被控对象（绿框，里面是 $B$、积分器、$A$、$C$）；从状态 $\mathbf{x}$ 引出的蓝色反馈线，乘增益 $K$ 以后从参考输入 $r$ 里减掉：
![[答案 C 2022 卷 Q2a 状态反馈结构图.png]]

步骤分五步写：
1. 把被控对象写成相变量形，它的分母记作 $s^{n}+a_{n-1}s^{n-1}+\dots+a_1s+a_0$。
2. 每个状态（相变量）乘一个增益，送回输入端：$u=r-K\mathbf{x}$（**要记住**）。
3. 写出闭环的特征方程 $\det(sI-A+BK)=0$，即 $s^{n}+(a_{n-1}+k_n)s^{n-1}+\dots+(a_0+k_1)=0$（**要记住**）。
4. 由超调、调节时间定出想要的极点，乘开得到想要的特征方程 $s^{n}+d_{n-1}s^{n-1}+\dots+d_0=0$。
5. 两个方程同次幂的系数相等，求出增益：$k_{i+1}=d_i-a_i$（**要记住**）。

前提：系统要**能控**（controllable），也就是输入能把每一个状态变量都推到想要的值（**要记住**）。

**要记住**：$u=r-K\mathbf{x}$，闭环特征方程 $\det(sI-A+BK)=0$；相变量形时 $k_{i+1}=d_i-a_i$；前提是能控。

> [!success] 考场答案
> **Diagram** (state feedback around the plant; the feedback is taken from the states $\mathbf{x}$, not from $y$):
> ![[答案 C 2022 卷 Q2a 状态反馈结构图.png]]
>
> - **State feedback**: **every state variable is fed back to the input through its own gain**, $u=r-K\mathbf{x}$ with $K=[k_1\ k_2\ \cdots\ k_n]$.
> - **Closed loop**: substituting $u$ into $\dot{\mathbf{x}}=A\mathbf{x}+Bu$ gives $\dot{\mathbf{x}}=(A-BK)\mathbf{x}+Br$, so the closed-loop poles are the **eigenvalues of $A-BK$**.
> - **Design steps**:
> 	1. Represent the plant in **phase-variable form**.
> 	2. Feed back each phase variable to the input through a gain $k_i$.
> 	3. Find the **closed-loop characteristic equation** $\det(sI-A+BK)=0$, i.e. $s^{n}+(a_{n-1}+k_n)s^{n-1}+\dots+(a_0+k_1)=0$.
> 	4. Choose the **desired closed-loop poles** from the specification (overshoot, settling time) and write the **desired characteristic equation** $s^{n}+d_{n-1}s^{n-1}+\dots+d_0=0$.
> 	5. **Equate the coefficients** of the two equations to find the gains, $k_{i+1}=d_i-a_i$.
> - With $n$ gains for $n$ coefficients, **all $n$ poles can be placed** at the chosen positions, provided that the plant is **controllable**.

### Tutorial C Q1(a)：超调 10%、调节时间 1 s 的极点配置

> (a) Consider below the open-loop plant:
> $$
> G(s)=\frac{8}{(s+1)(s+3)(s+5)}
> $$
> It is required to design a controller to yield a 10% overshoot and a 1 second settling time.
> i) Obtain the characteristic polynomial of the plant with the feedback of each state variable. [3]
> ii) Find the dominant pole pair of the desired characteristics equation.
> Damping ratio, $\zeta$ and natural frequency $\omega_n$ can be obtained from:
> $$
> \zeta=\frac{-\ln(OS\%/100)}{\sqrt{\pi^{2}+\ln^{2}(OS\%/100)}},\qquad \omega_n=\frac{4}{T_s\zeta}
> $$
> where $OS$ is the overshoot and $T_s$ is the settling time. [6]
> iii) Place the third pole 10 times as far from the imaginary axis as the dominant pole pair and obtain the desired characteristics equation of the system. [3]
> iv) Hence estimate the gain values for the design. [2]

四问依次是：(i) 每个状态都反馈以后的**特征多项式** → (ii) 由超调、调节时间定**主导极点** → (iii) 放第三个极点、乘开得**想要的特征方程** → (iv) 两边对系数求**增益**。

#### (i) 加状态反馈以后的特征多项式

1. 分母乘开：$(s+1)(s+3)=s^{2}+4s+3$，再乘 $(s+5)$：$s^{3}+5s^{2}+4s^{2}+20s+3s+15=s^{3}+9s^{2}+23s+15$，所以 $a_2=9$，$a_1=23$，$a_0=15$。
2. 写相变量形：$A$ 的最后一行是 $-15,\ -23,\ -9$，上面两行是固定的 $0,1,0$ 和 $0,0,1$；$B$ 只有最下面一格是 1；分子只有常数 8，所以 $C=\begin{bmatrix}8&0&0\end{bmatrix}$。
3. 加状态反馈 $u=r-k_1x_1-k_2x_2-k_3x_3$，$A-BK$ 的最后一行变成 $-(15+k_1)$、$-(23+k_2)$、$-(9+k_3)$。
	考场答案里这一步要画成信号流图，如下图：灰色的 $-9$、$-23$、$-15$ 从 $x_3$、$x_2$、$x_1$ 回到 $\dot{x}_3$，是原来的分母系数；蓝色的 $-k_3$、$-k_2$、$-k_1$ 从 $x_3$、$x_2$、$x_1$ 回到 $u$，是加上的反馈；$r$ 经 1 到 $u$、再经 1 到 $\dot{x}_3$，三个 $\dfrac{1}{s}$ 把 $\dot{x}_3$ 依次积成 $x_3$、$x_2$、$x_1$；$x_1$ 乘 8 到 $y$：
	![[答案 C Tutorial C Q1a 带状态反馈的信号流图.png]]
4. 最后一行的数变号，从左到右依次是常数项、$s$ 项、$s^{2}$ 项的系数，所以特征多项式是 $s^{3}+(9+k_3)s^{2}+(23+k_2)s+(15+k_1)$。

#### (ii) 主导极点

1. 超调 10 % 写成 0.1，$-\ln0.1=2.302585$。
2. 根号里：$\pi^{2}+2.302585^{2}=9.869604+5.301898=15.171502$，开方得 3.895061。
3. $\zeta=\dfrac{2.302585}{3.895061}=0.59116$，$\omega_n=\dfrac{4}{1\times0.59116}=6.7664$ rad/s。
4. 主导极点是 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$；实部 $-\zeta\omega_n=-0.59116\times6.7664=-4$。
5. 虚部 $\omega_n\sqrt{1-\zeta^{2}}$：$\sqrt{1-0.59116^{2}}=\sqrt{0.65053}=0.80655$，$6.7664\times0.80655=5.457$。

所以主导极点是 $-4\pm j5.457$。

#### (iii) 第三个极点和想要的特征多项式

1. 主导极点离虚轴是 4，第三个极点放到 10 倍远：$10\times(-4)=-40$。
	下图左边蓝叉是想要的三个极点，灰叉是被控对象原来的 $-1$、$-3$、$-5$；右边蓝线是配好增益以后的阶跃响应，灰线是不加反馈时的响应，纵轴是输出除以最后停住的值：超调约 10 %，1 s 以内停稳：
	![[答案 C Tutorial C Q1a 极点与阶跃响应.png]]
2. 主导极点的因子是 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$：$2\zeta\omega_n=2\times4=8$，$\omega_n^{2}=6.7664^{2}=45.784$，所以是 $s^{2}+8s+45.784$。
3. 再乘 $(s+40)$：$s^{3}+8s^{2}+45.784s+40s^{2}+320s+1831.36=s^{3}+48s^{2}+365.784s+1831.36$。
	取一位小数，约为 $s^{3}+48s^{2}+365.8s+1831.4$。

#### (iv) 增益

和 (i) 的特征多项式同次幂对系数，每个增益等于想要的减去原来的（**要记住**）：
- $s^{2}$ 项：$9+k_3=48$，$k_3=39$。
- $s$ 项：$23+k_2=365.8$，$k_2=342.8$。
- 常数项：$15+k_1=1831.4$，$k_1=1816.4$。

所以 $K=\begin{bmatrix}1816.4&342.8&39\end{bmatrix}$。

**要记住**：主导极点 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$，因子 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$；同次幂对系数，增益 = 想要的系数 − 原来的系数，$k_1$ 配常数项。

> [!success] 考场答案
> (i) Expanding, $(s+1)(s+3)(s+5)=s^{3}+9s^{2}+23s+15$, so in **phase-variable form**
> $$
> A=\begin{bmatrix}0&1&0\\0&0&1\\-15&-23&-9\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}8&0&0\end{bmatrix},\quad D=0
> $$
> Each state is fed back to the input, $u=r-k_1x_1-k_2x_2-k_3x_3$:
> ![[答案 C Tutorial C Q1a 带状态反馈的信号流图.png]]
> so only the **last row** of the system matrix changes:
> $$
> A-BK=\begin{bmatrix}0&1&0\\0&0&1\\-(15+k_1)&-(23+k_2)&-(9+k_3)\end{bmatrix}
> $$
> The **characteristic polynomial** is
> $$
> \det(sI-A+BK)=s^{3}+(9+k_3)s^{2}+(23+k_2)s+(15+k_1)
> $$
>
> (ii) **Damping ratio** for 10% overshoot:
> $$
> \zeta=\frac{-\ln0.1}{\sqrt{\pi^{2}+\ln^{2}0.1}}=\frac{2.302585}{\sqrt{9.869604+5.301898}}=0.59116
> $$
> **Natural frequency** for $T_s=1$ s:
> $$
> \omega_n=\frac{4}{T_s\zeta}=\frac{4}{1\times0.59116}=6.7664\ \text{rad/s}
> $$
> **Dominant pole pair**:
> $$
> s=-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}=-4\pm j5.457
> $$
> which are the roots of $s^{2}+2\zeta\omega_ns+\omega_n^{2}=s^{2}+8s+45.784=0$.
>
> (iii) The **third pole** is at $s=10\times(-4)=-40$, so the **desired characteristic equation** is
> $$
> \begin{aligned}
> (s+40)(s^{2}+8s+45.784)&=s^{3}+48s^{2}+365.784s+1831.36\\
> &\approx s^{3}+48s^{2}+365.8s+1831.4=0
> \end{aligned}
> $$
>
> (iv) **Equating the coefficients** with (i):
> - $s^{2}$: $9+k_3=48$, so $k_3=39$.
> - $s^{1}$: $23+k_2=365.8$, so $k_2=342.8$.
> - $s^{0}$: $15+k_1=1831.4$, so $k_1=1816.4$.
>
> Hence $K=[k_1\ \ k_2\ \ k_3]=[1816.4\ \ 342.8\ \ 39]$.

### 课件例题：无人机降落的状态反馈（极点配置）

> An autonomous drone must descend and land on a charging station.
> The controller must ensure that the altitude responds quickly while avoiding excessive overshoot that could cause a hard landing or instability.
> System function:
> $$
> G(s)=\frac{20(s+5)}{s(s+1)(s+4)}
> $$
> Design Requirements
> - Settling time = 0.74 s → rapid response to landing commands
> - Overshoot = 9.5% → limits altitude fluctuations during touchdown
> - State feedback gains are designed using pole placement
> - Desired pole locations are selected from the performance requirements
> - Assume one of the pole to be −5.1 along with the open loop poles

题目要**状态反馈的增益** $K$，按极点配置的五步做；有两处要注意：
- 分母 $s(s+1)(s+4)$ 没有常数项，$a_0=0$，所以 $k_1$ 就等于想要的常数项。
- 第三个极点题目指定为 $-5.1$：零点是 $20(s+5)=0$ 的根 $-5$，$-5.1$ 紧挨着它，两者几乎抵消。

逐步算：
1. **写相变量形。** 分母 $s(s+1)(s+4)=s(s^{2}+5s+4)=s^{3}+5s^{2}+4s$，$a_2=5$，$a_1=4$，$a_0=0$；分子 $20(s+5)=20s+100$。
	$A$ 的最后一行是 $0,\ -4,\ -5$，$B$ 只有最下面一格是 1，$C=\begin{bmatrix}100&20&0\end{bmatrix}$（分子从常数项抄起）。
2. **加状态反馈。** 特征多项式是 $s^{3}+(5+k_3)s^{2}+(4+k_2)s+(0+k_1)$。
3. **由要求定主导极点。** 用 $\zeta=\dfrac{-\ln OS}{\sqrt{\pi^{2}+\ln^{2}OS}}$ 和 $\omega_n=\dfrac{4}{\zeta T_s}$。
	超调 9.5 % 写成 0.095，$\ln0.095=-2.3539$；$\pi^{2}+2.3539^{2}=9.8696+5.5408=15.4104$，开方得 3.9256。
	$\zeta=\dfrac{2.3539}{3.9256}=0.5996$，取 0.6；$\omega_n=\dfrac{4}{0.74\times0.6}=9.009$ rad/s，取 9。
	实部 $-\zeta\omega_n=-0.6\times9=-5.4$；$\sqrt{1-0.6^{2}}=\sqrt{0.64}=0.8$，虚部 $\omega_n\sqrt{1-\zeta^{2}}=9\times0.8=7.2$；主导极点 $-5.4\pm j7.2$。
	因子是 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$：$2\times0.6\times9=10.8$，$9^{2}=81$，所以是 $s^{2}+10.8s+81$。
4. **乘开。** 再乘 $(s+5.1)$：$s^{3}+10.8s^{2}+81s+5.1s^{2}+55.08s+413.1=s^{3}+15.9s^{2}+136.08s+413.1$。
5. **对系数。** $k_3=15.9-5=10.9$，$k_2=136.08-4=132.08$，$k_1=413.1-0=413.1$。

**要记住**：增益 = 想要的系数 − 原来的系数；分母没有常数项时 $a_0=0$，$k_1$ 就等于想要的常数项；第三个极点放在零点旁，和零点几乎抵消。

> [!success] 考场答案
> **Step 1**: plant in **phase-variable form**. With $s(s+1)(s+4)=s^{3}+5s^{2}+4s$ and $20(s+5)=20s+100$:
> $$
> A=\begin{bmatrix}0&1&0\\0&0&1\\0&-4&-5\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}100&20&0\end{bmatrix},\quad D=0
> $$
> **Step 2**: **feed back each state**, $u=r-K\mathbf{x}$. The **closed-loop characteristic equation** is
> $$
> s^{3}+(5+k_3)s^{2}+(4+k_2)s+k_1=0
> $$
> **Step 3**: **dominant poles** from the specification:
> $$
> \zeta=\frac{-\ln0.095}{\sqrt{\pi^{2}+\ln^{2}0.095}}=\frac{2.3539}{3.9256}\approx0.6,\qquad \omega_n=\frac{4}{T_s\zeta}=\frac{4}{0.74\times0.6}\approx9\ \text{rad/s}
> $$
> $s=-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}=-5.4\pm j7.2$, i.e. $s^{2}+10.8s+81=0$.
> **Step 4**: the **third pole** is at $-5.1$, next to the zero at $-5$, so that it **nearly cancels the zero**. The **desired characteristic equation** is
> $$
> (s+5.1)(s^{2}+10.8s+81)=s^{3}+15.9s^{2}+136.08s+413.1=0
> $$
> **Step 5**: **equate the coefficients**: $k_3=15.9-5=10.9$, $k_2=136.08-4=132.08$, $k_1=413.1-0=413.1$, so
> $$
> K=\begin{bmatrix}413.1&132.08&10.9\end{bmatrix}
> $$

> 讲义里的详细版：[[C-III 状态反馈与观测器#2.3 把要求翻译成极点|把要求翻译成极点]]、[[C-III 状态反馈与观测器#2.4 极点配置的五个步骤|极点配置的五个步骤]]、[[C-III 状态反馈与观测器#2.5 例：无人机降落|例：无人机降落]]。

## C5 观测器与状态空间设计思路

两份卷考过 2 问，共 9 分：2022 卷问可观测性的定义和观测器的用途，2024 卷问电动车同时调车速和能耗的设计思路。
Tutorial C 还问过状态空间设计的完整过程。

### 要用的知识

#### 观测器

状态反馈 $u=r-K\mathbf{x}$ 要用每一个状态，可是有的状态测不到（没有传感器、太贵、噪声太大）。
**观测器**（observer，也叫 estimator）（**要记住**）：计算机里放一份被控对象的模型，和真实系统收到同样的 $u$ 一起运行，模型里的状态 $\hat{\mathbf{x}}$ 就是估计值；再把输出的差 $y-\hat{y}$ 乘增益 $L$ 送回模型去纠正：
$$
\dot{\hat{\mathbf{x}}}=A\hat{\mathbf{x}}+Bu+L(y-\hat{y}),\qquad \hat{y}=C\hat{\mathbf{x}}
$$
![[C-III 观测器 3 加上 L.png]]
绿框是真实系统，紫框是观测器，红线是纠正的那一路。
- 估计误差 $\mathbf{e}=\mathbf{x}-\hat{\mathbf{x}}$ 满足 $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$（**要记住**）：选 $L$，让 $\det(sI-A+LC)=0$ 的根（叫**观测器极点**）都在左半平面，误差就衰减到零。
- 控制器改用估计值：$u=r-K\hat{\mathbf{x}}$。
- 观测器极点一般比控制器的极点快 5～10 倍（**要记住**）：误差先消失，控制器用 $\hat{\mathbf{x}}$ 才和用真值一样；再快，$L$ 太大，测量噪声被放大。

#### 可观测性

**可观测**（observable）（**要记住**）：由一段有限时间内的输入和输出，能唯一地求出开始那一刻的状态 $\mathbf{x}(t_0)$。
- 检验：可观测性矩阵 $\begin{bmatrix}C\\CA\\\vdots\\CA^{n-1}\end{bmatrix}$ 满秩（秩等于状态个数 $n$）；二阶时就是 $\begin{bmatrix}C\\CA\end{bmatrix}$ 的行列式不为零。
- 例：小车只测速度，$y=x_2$；两辆车速度都是 2.0 m/s、一辆在 1 m、一辆在 5 m，读数完全一样，分不出位置，不可观测：
	![[C-III 不可观测的小车.png]]
- 系统可观测，$L$ 才能把观测器极点放到任意位置。

### 2022 卷 Q2(c)：可观测性的定义与观测器的用途（4 分）

> Define the concept of observability and explain how observers are used in the context of control system design. [4]

题目要两样：**定义可观测性**（define），**说明观测器怎样用在控制系统设计里**（explain how）：
1. 可观测性的定义。
	定义里要有：有限时间，由输入和输出，唯一求出初始状态（**要记住**）。
	检验：可观测性矩阵（$C$、$CA$、…、$CA^{n-1}$ 叠成）满秩（full rank），即秩等于状态变量的个数 $n$。
2. 为什么需要观测器：状态反馈要用每个状态，有的测不到（没有传感器、传感器太贵、噪声太大）。
3. 观测器怎样工作：模型和真实系统并排运行，收到同样的 $u$；输出的差值乘 $L$ 送回来纠正；误差满足 $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$，观测器极点在左半平面时误差衰减到零（**要记住**）。
4. 用在哪里：控制器改用估计值，$u=r-K\hat{\mathbf{x}}$；观测器极点比控制器快 5～10 倍；要能这样放极点，系统必须可观测（**要记住**）。

上面是真实系统，中间紫色是观测器，下面蓝色是用估计值的状态反馈：
![[答案 C 2022 卷 Q2c 观测器与状态反馈.png]]

**要记住**：可观测：在有限时间内，由输入和输出唯一求出初始状态；观测器误差 $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$，控制器改用 $u=r-K\hat{\mathbf{x}}$，观测器极点比控制器快 5～10 倍。

> [!success] 考场答案
> - **Observability**: a system is **observable** if its **initial state** $\mathbf{x}(t_0)$ **can be determined uniquely from the input $u(t)$ and the output $y(t)$ measured over a finite time interval**.
> 	The test is that the observability matrix, with rows $C,\ CA,\ \dots,\ CA^{n-1}$, has **full rank $n$**.
> - **Why observers are needed**: state feedback $u=r-K\mathbf{x}$ needs every state, but some states **cannot be measured** (no sensor, too costly or too noisy).
> - **How an observer works**: it is a **model of the plant that runs in parallel with the plant** and receives the same input $u$; the **output error $y-\hat{y}$ is fed back through a gain $L$** to correct it:
> 	$\dot{\hat{\mathbf{x}}}=A\hat{\mathbf{x}}+Bu+L(y-\hat{y})$, so the error $\mathbf{e}=\mathbf{x}-\hat{\mathbf{x}}$ obeys $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$ and **decays to zero** when $L$ places the eigenvalues of $A-LC$ in the left half-plane.
> - **Use in design**: the controller uses the **estimated states**, $u=r-K\hat{\mathbf{x}}$; the observer poles are placed about **5–10 times faster** than the controller poles, which is possible only if the plant is **observable**.

### Tutorial C Q1(b)：状态空间方法怎样用于控制系统设计

> (b) How can state-space methods be used for control system design? [6]

题目问**怎样用状态空间方法设计控制系统**：
1. **建模**：由物理方程或传递函数写出 $A$、$B$、$C$、$D$。
	状态方程是时域模型（time-domain model），内部的状态也看得见。
	$u$、$y$ 还可以各是一列，也就是几个输入、几个输出（multiple-input multiple-output，MIMO）。
	传递函数一次只描述一个输入到一个输出。
2. **分析**：$A$ 的特征值（$\det(sI-A)=0$ 的根）就是对象的极点，都在左半平面才稳定；再查能控（输入能把每个状态变量推到想要的值）、可观测（见[[#可观测性|可观测性]]）。
3. **把要求换成极点**：由超调、调节时间定出想要的闭环极点。
4. **设计状态反馈 $K$**：$u=r-K\mathbf{x}$，系统矩阵变成 $A-BK$；把 $\det(sI-A+BK)$ 和想要的特征多项式同次幂对系数，求出 $K$（做法见[[#求反馈增益|求反馈增益]]），所有极点都能放到想要的位置。
5. **加观测器**：有测不到的状态，就用观测器由 $u$、$y$ 估计，极点比控制器快 5～10 倍，控制器改用 $u=r-K\hat{\mathbf{x}}$。
6. **仿真，再调整**：在计算机上算出响应，看三样：
	- 响应满不满足要求。
	- 稳态误差（steady-state error）：输出最后停住的值和设定值的差。
		状态反馈只管极点，停稳后输出一般不等于设定值；例如 Tutorial C Q1(a) 加了 $K$ 以后闭环是 $\dfrac{8}{s^{3}+48s^{2}+365.8s+1831.4}$，$r$ 是单位阶跃时 $y$ 最后停在 $\dfrac{8}{1831.4}\approx0.0044$；补法是给 $r$ 乘一个系数（这里约 229），或者在控制器里加积分作用（integral action）。
	- 控制量（control effort）：$u$ 有多大。
	不满足，就回去调整极点。

**要记住**：建模 → 分析（极点、能控、可观测）→ 要求换成极点 → 设计 $K$ → 加观测器 → 仿真调整。

> [!success] 考场答案
> - **Model the plant**: write it as $\dot{\mathbf{x}}=A\mathbf{x}+Bu$, $y=C\mathbf{x}+Du$, from the physical equations or from the transfer function.
> 	This **time-domain model** shows the **internal states** and handles **multiple-input, multiple-output (MIMO)** systems.
> - **Analyse it**: the **eigenvalues of $A$ are the poles**, so they give the stability; check **controllability** and **observability**.
> - **Translate the specification** (overshoot, settling time) into **desired closed-loop pole locations**.
> - **Design state feedback** $u=r-K\mathbf{x}$: the system matrix becomes $A-BK$, and $K$ is found by **equating the coefficients** of its characteristic polynomial with the desired one, so **all the poles can be placed**.
> - **Design an observer** if some states cannot be measured: it estimates them from $u$ and $y$, with poles **5–10 times faster** than the controller poles, and the controller uses $u=r-K\hat{\mathbf{x}}$.
> - **Simulate and refine**: check the response, the **steady-state error** (integral action can remove it) and the **control effort** (how large $u$ becomes), then adjust the poles.

### 2024 卷 Q3(c)：电动车同时调车速和电池能耗的设计思路（5 分）

> You are tasked with designing a state-space control system for an electric vehicle (EV) that must simultaneously regulate both the vehicle's speed and battery energy consumption.
> Explain your approach to solving this. [5]

题目要**给电动车设计状态空间控制、同时调车速和电池能耗的思路**（explain your approach），没有给数据；关键词是 simultaneously regulate both：两个输出、两个互相冲突的目标。
1. **选状态、输入、输出。**
	状态取车速 $v$、电机电流 $i$、电池电量 $q$（state of charge，电池里还剩多少电）（**要记住**）。
	输入 $u$ 是控制器送给电机驱动器的命令，驱动器照它给电机加电压，电机电压就等于 $u$。
	$u$ 正的是驱动；负的是再生制动（regenerative braking），电机反过来发电给电池充电。
	输出取车速 $v$ 和能耗：能耗用电池输出的功率 $P=V_b\,i_b$ 衡量（$V_b$、$i_b$ 是电池的电压、电流，都有传感器，相乘就是 $P$）（**要记住**）。
	驱动器把电池的电压变成电机电压 $u$；忽略它的损耗，两边功率相等：$V_b\,i_b=u\,i$。
	所以电池电流 $i_b=\dfrac{u\,i}{V_b}$，电池功率 $P=u\,i$。
	测得的电池电压 $V_b$ 也当作一个输出：它随电量变，电量越少，电压越低；第 3 步要靠它看出 $q$。
	一个模型有几个输出，正是状态空间适合这道题的原因。
2. **建模。**
	- 车身用牛顿第二定律：电机的推力和电流成正比（$k_t\,i$），推力减去风阻、坡道的阻力，等于质量乘加速度，$m\dot{v}=k_t\,i-F_{\text{风阻}}-F_{\text{坡道}}$。
	- 电机写电路方程：电机电压 $u$ = 电感上的压降 $L_m\dfrac{\mathrm{d}i}{\mathrm{d}t}$ + 电阻上的压降 $R\,i$ + 反电动势 $k_e v$。
		反电动势是电机转动时自己产生的反向电压，和车速成正比，写成 $k_e v$。
	- 电池写放电方程：电量减少的快慢等于电池电流，$\dot{q}=-i_b=-\dfrac{u\,i}{V_b}$；电池电压 $V_b$ 随电量变，电量越少，电压越低。
	- 风阻和车速的平方成正比，$\dot{q}$ 和 $P$ 里有乘积 $u\,i$，都不是状态和输入的一次式。
		所以在平时的工作点（平时的车速、电流、电量）附近把它们**线性化**（linearise）（**要记住**）：用切线代替曲线（[[题目 B 物理系统建模#线性化：用切线代替曲线|题目 B 的线性化]]），例如车速在 20 m/s 附近，$v^{2}\approx400+40\,(v-20)$，右边是 $v$ 的一次式。
	- 最后写成 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$，$y=C\mathbf{x}+Du$；$y$ 是车速、功率、电池电压三个输出排成的一列；坡道阻力是扰动，另外写成一项加在状态方程里。
3. **查能控、可观测。**
	能控：输入能把每个状态变量推到想要的值。
	可观测：由测得的输出和输入，能唯一求出所有状态。
	电量 $q$ 不影响车速和电流，功率 $P=u\,i$ 里也没有 $q$；$q$ 只影响电池电压 $V_b$。所以 $V_b$ 要当作输出，$q$ 才看得出来；只测车速和功率，估计不出电量。
4. **设计 $K$。** 两个目标互相冲突：车速跟得越紧，电流越大，越耗电。

兼顾两个目标，常用 **LQR**（linear quadratic regulator，线性二次型调节器），它是最优控制（optimal control）里最常用的一种：把要压小的几样东西按权重加成一个总代价，由计算机求出让总代价最小的 $K$（**要记住**）。
总代价是：
$$
J=\int\left[w_1(v-v_{ref})^{2}+w_2\,i^{2}+\rho\,u^{2}\right]dt
$$
- 每一项取平方：正负偏差都算成代价，偏得越多罚得越重；对时间积分：把整段行驶的代价加起来。
- $v_{ref}$ 是设定的车速，$v-v_{ref}$ 是车速误差；电流 $i$、驱动命令 $u$ 越大，越耗电。
- $w_1$ 是车速误差的权重，$w_2$、$\rho$ 是耗电的两个权重（分别对电流和驱动命令）。
	看重车速，就加大 $w_1$；看重省电，就加大 $w_2$ 或 $\rho$。

也可以用极点配置：极点越快，增益 $K$ 越大，越耗电，所以选刚好满足车速要求的极点。

5. **补观测器，仿真，调整。**
	电量没有传感器能直接测，用观测器由 $u$ 和测得的 $v$、$P$、$V_b$ 估计；控制器用估计值，$u=r-K\hat{\mathbf{x}}$。
	用一段有上坡、有风的行驶过程仿真，看电流有没有超过电机允许的最大值、电池功率有没有超过电池能给的最大值，再调整。

整个系统的结构：
![[答案 C 2024 卷 Q3c 电动车控制结构.png]]
- 绿框是车身、电机、电池合成的被控对象，状态是 $v$、$i$、$q$；橙框 motor drive 是电机驱动器，照控制器送来的命令 $u$ 给电机加电压。
- 红箭头是坡道和风，属于扰动：从外面闯进来、没人想要的输入。
- 右边三路是测得的车速 speed、能耗 energy use（电池功率 $P$）和电池电压 battery voltage $V_b$，三路都送进观测器（电量 $q$ 要靠 $V_b$ 看出来）。
- 紫框是观测器，由 $u$ 和测量（车速，电池的 $V_b$、$i_b$）估计 $v$、$i$、$q$；蓝框 $K$ 用估计值算出 $K\hat{\mathbf{x}}$，从设定车速里减掉。

**要记住**：状态：车速、电流、电量；输出：车速、功率、电池电压；建模（牛顿第二定律、电机电路、电池放电，乘积和平方项在工作点线性化）→ 查能控、可观测 → 设计 $K$（LQR 用权重在车速和耗电之间折中）→ 观测器估计电量 → 仿真调整。

> [!success] 考场答案
> 1. **Define the states, input and outputs.**
> 	States: vehicle **speed** $v$, motor **current** $i$ and battery **state of charge** $q$; input $u$: the **motor drive command** (driving or regenerative braking); outputs: the **speed** and the **energy use** (battery power $P=V_bi_b$); the **battery voltage $V_b$**, which falls as $q$ falls, is also measured.
> 	One model with **several outputs** is why state space suits this problem.
> 2. **Build the model**: Newton's second law for the vehicle ($m\dot{v}=k_ti-F_{\text{drag}}-F_{\text{slope}}$), the motor circuit equation ($u=L_m\,\mathrm{d}i/\mathrm{d}t+Ri+k_ev$) and the battery discharge equation ($\dot{q}=-i_b$, where the battery current is $i_b=ui/V_b$ if the drive losses are ignored, and the battery voltage $V_b$ depends on $q$); **linearise** the drag and the power about the cruising point, and write $\dot{\mathbf{x}}=A\mathbf{x}+Bu$, $y=C\mathbf{x}+Du$.
> 3. **Check controllability and observability**: the input must be able to drive every state, and every state must be found from the measurements; $q$ does not affect $v$, $i$ or $P=ui$, but it changes the **measured battery voltage $V_b$**, so with $V_b$ as an output $q$ is observable and can be estimated.
> 4. **Design the state feedback** $u=r-K\mathbf{x}$ (in practice with the estimate $\hat{\mathbf{x}}$ from step 5): use **pole placement** to meet the speed specification, or **LQR (optimal control)** to **balance speed and energy**.
> 	LQR chooses $K$ to minimise $J=\int\left[w_1(v-v_{ref})^{2}+w_2i^{2}+\rho u^{2}\right]dt$: a larger $w_1$ gives tighter speed control, while a larger $w_2$ or $\rho$ saves battery energy.
> 5. **Estimate, simulate and tune**: use an **observer** to estimate the states that are not measured directly (e.g. the state of charge), **simulate a driving cycle** with hills and wind, check the current and battery limits, and **adjust the weights** until both targets are met.

### 课件例题：无人机导航的观测器设计

> An autonomous drone uses a state-feedback controller to maintain stable flight.
> While position can be measured directly using GPS and onboard sensors, some internal states such as velocity estimates may not be available with sufficient accuracy or frequency.
> An observer is therefore used to estimate these states in real time.
> To ensure accurate control, the observer must estimate the states much faster than the closed-loop controller dynamics.
> $$
> G(s)=\frac{(s+4)}{(s+1)(s+2)(s+5)}
> $$
> Design Objective: the corresponding observer will respond 10 times faster than the controlled loop design which consist with a characteristic equation of $s^{2}+2s+5$.
> Assume the third pole of the desired characteristic equation to be 10 times the real part of the dominant second-order poles.

题目要**观测器增益** $L$，观测器要比控制回路快 10 倍：写出含 $L$ 的特征多项式，和想要的对系数。

**第 1 步，写成能观标准形**（observer canonical form，"能观"就是可观测）。
选它是因为它的 $C=\begin{bmatrix}1&0&0\end{bmatrix}$，$LC$ 只有第一列不是零，特征多项式的每个系数只多出一个 $l_i$，对系数就能直接解出 $L$。
能观标准形是[[#相变量形与能控标准形|能控标准形]]的转置（行变成列）：$A$ 转置，$B$ 和 $C$ 互换并转置。
下图是另一个例子 $\dfrac{s^{2}+7s+2}{s^{3}+9s^{2}+26s+24}$：同一种颜色的数，转置前后是同一组：
![[C-II 能控与能观互为转置.png]]
照这个规则转过来填：
- 分母乘开：$(s+1)(s+2)=s^{2}+3s+2$，再乘 $(s+5)$：$s^{3}+5s^{2}+3s^{2}+15s+2s+10=s^{3}+8s^{2}+17s+10$。
- 能控标准形里，变了号的分母系数在 $A$ 的第一行；转置以后在第一列：从 $s^{2}$ 项抄起，$-8$、$-17$、$-10$。
	能控标准形 $A$ 第二、三行的 1（第 2 行第 1 格、第 3 行第 2 格），转置以后在第 1 行第 2 格、第 2 行第 3 格，其余是 0。
- 能控标准形里，分子的系数在 $C$；转置以后放进 $B$，也从 $s^{2}$ 项抄起，不变号。
	分子 $s+4$ 没有 $s^{2}$ 项，所以 $B$ 从上到下是 $0$、$1$、$4$。
- 能控标准形的 $B=\begin{bmatrix}1&0&0\end{bmatrix}^{T}$，转置以后 $C=\begin{bmatrix}1&0&0\end{bmatrix}$；$D=0$。

$$
A=\begin{bmatrix}-8&1&0\\-17&0&1\\-10&0&0\end{bmatrix},\quad B=\begin{bmatrix}0\\1\\4\end{bmatrix},\quad C=\begin{bmatrix}1&0&0\end{bmatrix},\quad D=0
$$

**第 2 步，写含 $L$ 的特征多项式。**
观测器极点是 $\det(sI-A+LC)=0$ 的根。
$L=\begin{bmatrix}l_1\\l_2\\l_3\end{bmatrix}$。
$LC$ 是一列乘一行，$C$ 只有第一个数是 1，所以 $LC$ 只有第一列不是零：
$$
A-LC=\begin{bmatrix}-8&1&0\\-17&0&1\\-10&0&0\end{bmatrix}-\begin{bmatrix}l_1&0&0\\l_2&0&0\\l_3&0&0\end{bmatrix}=\begin{bmatrix}-(8+l_1)&1&0\\-(17+l_2)&0&1\\-(10+l_3)&0&0\end{bmatrix}
$$
$sI-(A-LC)=\begin{bmatrix}s+8+l_1&-1&0\\17+l_2&s&-1\\10+l_3&0&s\end{bmatrix}$，沿第一行求行列式（矩阵里的每个数叫元素；每个元素乘划掉它所在行、列剩下的 $2\times2$ 行列式，符号依次 $+$、$-$、$+$）：
- 第 1 个元素 $s+8+l_1$，划掉第 1 行、第 1 列，剩下 $\begin{vmatrix}s&-1\\0&s\end{vmatrix}=s\cdot s-(-1)\times0=s^{2}$。
- 第 2 个元素 $-1$，划掉第 1 行、第 2 列，剩下 $\begin{vmatrix}17+l_2&-1\\10+l_3&s\end{vmatrix}=(17+l_2)s-(-1)(10+l_3)=(17+l_2)s+(10+l_3)$；$-1$ 再乘符号 $-$ 得 $+1$。
- 第 3 个元素是 0。

加起来：$(s+8+l_1)s^{2}+(17+l_2)s+(10+l_3)=s^{3}+(8+l_1)s^{2}+(17+l_2)s+(10+l_3)$。
$A-LC$ 的第一列变号，正好是特征多项式从 $s^{2}$ 项往下的系数（**要记住**）。

**第 3 步，定观测器的极点。**
控制回路的特征方程 $s^{2}+2s+5=0$，根是 $\dfrac{-2\pm\sqrt{4-20}}{2}=\dfrac{-2\pm\sqrt{-16}}{2}=\dfrac{-2\pm j4}{2}=-1\pm j2$，这就是控制器的主导极点（离虚轴最近、衰减最慢、决定响应快慢的那一对，见[[#由超调和调节时间定极点|由超调和调节时间定极点]]）。
快 10 倍，是整个响应在时间上压缩到 $\dfrac{1}{10}$：每一项 $e^{pt}$ 变成 $e^{p\cdot10t}=e^{(10p)t}$，等于极点 $p$ 整个乘 10，所以实部、虚部都乘 10，得 $-10\pm j20$。
$s=-10\pm j20$ 时 $s+10=\pm j20$，$(s+10)^{2}=(\pm j20)^{2}=-400$，即 $(s+10)^{2}+400=0$。
所以这一对的因子是 $(s+10)^{2}+400=s^{2}+20s+100+400=s^{2}+20s+500$。
	规律：一对极点 $p_1$、$p_2$ 的因子是 $(s-p_1)(s-p_2)=s^{2}-(p_1+p_2)s+p_1p_2$；两个极点都乘 $N$，一次项乘 $N$，常数项乘 $N^{2}$：这里 $2\times10=20$，$5\times10^{2}=500$。

第三个极点：题目里的 desired characteristic equation 是观测器自己的三阶特征方程，在它里面离虚轴最近、衰减最慢的一对是刚定的 $-10\pm j20$，它们就是这里说的主导极点；第三个极点取它们实部的 10 倍，$10\times(-10)=-100$。
控制器的极点和观测器的极点画在一起：
![[答案 C 无人机导航 观测器极点.png]]
蓝叉是控制器的主导极点 $-1\pm j2$，紫叉是观测器的极点 $-10\pm j20$ 和 $-100$。

**第 4 步，乘开，对系数。**
$$
\begin{aligned}
(s+100)(s^{2}+20s+500)&=s^{3}+20s^{2}+500s+100s^{2}+2000s+50000\\
&=s^{3}+120s^{2}+2500s+50000
\end{aligned}
$$
和第 2 步的特征多项式同次幂相等：
- $s^{2}$ 项：$8+l_1=120$，$l_1=112$。
- $s$ 项：$17+l_2=2500$，$l_2=2483$。
- 常数项：$10+l_3=50000$，$l_3=49990$。

次序：$l_1$ 配 $s^{2}$ 项，$l_3$ 配常数项（**要记住**）。

**要记住**：能观标准形 $C=\begin{bmatrix}1&0&0\end{bmatrix}$，$L$ 只出现在 $A-LC$ 的第一列；极点快 $N$ 倍：实部、虚部都乘 $N$，二次因子的一次项乘 $N$、常数项乘 $N^{2}$。

> [!success] 考场答案
> **Step 1**: plant in **observer canonical form**. With $(s+1)(s+2)(s+5)=s^{3}+8s^{2}+17s+10$:
> $$
> A=\begin{bmatrix}-8&1&0\\-17&0&1\\-10&0&0\end{bmatrix},\quad B=\begin{bmatrix}0\\1\\4\end{bmatrix},\quad C=\begin{bmatrix}1&0&0\end{bmatrix},\quad D=0
> $$
> **Step 2**: the estimation error obeys $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$, with
> $$
> A-LC=\begin{bmatrix}-(8+l_1)&1&0\\-(17+l_2)&0&1\\-(10+l_3)&0&0\end{bmatrix}
> $$
> so the **observer characteristic equation** is $s^{3}+(8+l_1)s^{2}+(17+l_2)s+(10+l_3)=0$.
> **Step 3**: **desired observer poles**. The controlled loop $s^{2}+2s+5=0$ has poles $-1\pm j2$; **10 times faster** means $-10\pm j20$, i.e. $s^{2}+20s+500=0$.
> The **third pole** is at $10\times(-10)=-100$.
> **Step 4**: the **desired characteristic equation** is
> $$
> (s+100)(s^{2}+20s+500)=s^{3}+120s^{2}+2500s+50000=0
> $$
> **Step 5**: **equate the coefficients**: $l_1=120-8=112$, $l_2=2500-17=2483$, $l_3=50000-10=49990$, so
> $$
> L=\begin{bmatrix}112\\2483\\49990\end{bmatrix}
> $$

> 讲义里的详细版：[[C-III 状态反馈与观测器#3.2 三步搭出观测器|三步搭出观测器]]、[[C-III 状态反馈与观测器#3.4 可观测性|可观测性]]、[[C-III 状态反馈与观测器#3.5 例：无人机导航|例：无人机导航]]、[[C-III 状态反馈与观测器#4.2 设计题的一般思路|设计题的一般思路]]。

## C6 根轨迹与 Nyquist 判据

四份卷没有考过，只有 Tutorial C 问过一次：两种方法有哪些相同点。

### 要用的知识

#### 根轨迹与 Nyquist 图

根轨迹和 Nyquist 图都是看增益调大时闭环会不会失稳的图；这一节的 $K$ 是回路里的一个可调增益。
回路：误差 $E$ 经过增益 $K$ 和方框 $G(s)$ 得到输出 $Y$，$Y$ 经过反馈通道的方框 $H(s)$ 送回求和点，从设定值 $R$ 里减掉；下图中间是在求和点处剪断的开环 $KGH$，右边是闭环 $\dfrac{KG}{1+KGH}$：
![[A-III 剪断回路.png]]
- **开环传递函数**：把回路在求和点处剪断，沿回路走一圈，经过的方框全部相乘，是 $KG(s)H(s)$。
- **闭环传递函数**是 $\dfrac{KG}{1+KGH}$，闭环极点就是让 $1+KGH=0$ 的 $s$，即 $KGH=-1$；$1+KGH=0$ 叫特征方程。
- 虚轴是稳定的边界。

两种方法都从开环 $KGH$ 出发，看增益 $K$ 调大时闭环会不会失去稳定：
- **根轨迹**（root locus）：画闭环极点随 $K$ 走过的路线；路线穿过虚轴时的 $K$ 是稳定的边界。
- **Nyquist 图**：把 $s=j\omega$ 代进开环 $KGH$，$\omega$ 从 0 增大到无穷，每个 $\omega$ 算出一个复数，按实部、虚部画成一个点，连成一条曲线。
	例：$\dfrac{4}{(s+1)^{4}}$ 在 $\omega=0$ 是 4；$\omega=1$ 时 $(1+j)^{4}=(2j)^{2}=-4$，得 $\dfrac{4}{-4}=-1$；$\omega\to\infty$ 时趋向原点。
	开环极点（开环 $KGH$ 分母等于零的 $s$）都在左半平面时：把 $\omega$ 取负数的那一半（和这条曲线关于实轴对称）也画上，合成一条闭合曲线；它不把 $-1$ 圈在里面，闭环就稳定；曲线正好穿过 $-1$，是稳定的边界；这条规则叫 Nyquist 判据（Nyquist criterion）。

> [!example]- 用 K/(s+1)⁴ 把两张图都画一次（理解用，考场不写）
> 下图的例子是 $KG(s)H(s)=\dfrac{K}{(s+1)^{4}}$；开环传递函数分母等于零的 $s$ 叫开环极点，这里分母在 $-1$ 有四重根，所以四个开环极点都在 $-1$：
> ![[答案 C Tutorial C Q2d 根轨迹与 Nyquist 图.png]]
> - **根轨迹**（root locus，左图）：画闭环极点随 $K$ 走过的路线，彩色的点是 $K=2$、$4$、$8$ 时的位置。
> 	闭环极点满足 $1+\dfrac{K}{(s+1)^{4}}=0$，两边乘 $(s+1)^{4}$、移项，得 $(s+1)^{4}=-K$。
> 	所以 $s+1$ 是 $-K$ 的四个四次方根：$-K$ 的大小是 $K$、角度是 $180^{\circ}$，四次方根的大小都是 $K^{1/4}$，角度是 $\dfrac{180^{\circ}+360^{\circ}\times\text{整数}}{4}$，即 $45^{\circ}$、$135^{\circ}$、$-45^{\circ}$、$-135^{\circ}$。
> 	所以四个极点从 $-1$ 出发，沿四条 $45^{\circ}$ 的斜线往外走，就是图上的两条交叉直线。
> - **Nyquist 图**（右图）：把 $s=j\omega$ 代进开环传递函数，$\omega$ 从 0 增大到无穷，算出来的复数连成一条曲线（实线）。
> 	虚线是 $\omega$ 取负数的那一半，和实线关于实轴对称；两段合起来是一条闭合曲线，才谈得上"圈住"某个点。
>
> 闭环极点在虚轴上的 $K$ 可以算出来：令 $s=j\omega$，$KGH=-1$ 要求幅值是 1、角度是 $\pm180^{\circ}$。
> 1. 角度：分母 $(j\omega+1)^{4}$ 的角度是 $4\arctan\omega$，$KGH$ 的角度是它的相反数 $-4\arctan\omega$，要等于 $-180^{\circ}$，所以 $\arctan\omega=45^{\circ}$，$\omega=1$ rad/s。
> 2. 幅值：$\omega=1$ 时 $\lvert j+1\rvert^{4}=(\sqrt{2})^{4}=4$，$\dfrac{K}{4}=1$，所以 $K=4$。
>
> 所以 $K=4$ 时，根轨迹碰到虚轴（左图橙点在 $\pm j$ 上）；$0<K<4$ 时闭环稳定。
>
> 开环极点都在左半平面时（这个例子就是），Nyquist 图这样判断稳不稳：
> - 右图的曲线没有把 $-1$ 圈在里面，闭环稳定，图中 $K=2$ 是这样。
> - 曲线正好穿过 $-1$，到了稳定的边界，这里也是 $K=4$。
> - 曲线把 $-1$ 圈在里面，闭环不稳定，图中 $K=8$ 是这样。
>
> 曲线穿过 $-1$，就是有一个 $s=j\omega$ 满足 $KGH=-1$，也就是闭环极点正好在虚轴上；所以 Nyquist 图穿过 $-1$ 和根轨迹穿过虚轴，发生在同一个 $K$（$K=4$）、同一个 $\omega$（$\omega=1$ rad/s）。

### Tutorial C Q2(d)：根轨迹与 Nyquist 判据的相同点

> (d) Explain briefly the similarities between the Root locus technique and Nyquist criterion. [4]

题目只问根轨迹和 Nyquist 判据的**相同点**（similarities），下面四条每条的第一行都**要记住**：
- 都从开环传递函数 $KGH$ 出发，判断闭环稳不稳定，不用把闭环的特征多项式分解。
- 都用同一个特征方程 $1+KGH=0$，即 $KGH=-1$：幅值是 1，角度是 $180^{\circ}$ 的奇数倍，写成 $180^{\circ}(2n+1)$（$n$ 是整数）。
	$-1$ 在负实轴上、长度是 1，从正实轴转 $180^{\circ}$、$-180^{\circ}$ 或 $540^{\circ}$ 都到它，所以是奇数倍：
![[A-III 负一的长度和角.png]]
- 都是作图的办法，看增益 $K$ 的影响，能给出稳定的范围。
	以 $\dfrac{K}{(s+1)^{4}}$ 为例，根轨迹在 $K=4$、$\omega=1$ rad/s 穿过虚轴，Nyquist 图也在同样的 $K$、$\omega$ 穿过 $-1$；$K>0$ 时，稳定的范围是 $0<K<4$。
- 都能看出离不稳定还有多远，叫相对稳定性（relative stability），所以都用来选 $K$，或者设计补偿器（compensator，加进回路里改善性能的环节，例如 PD 控制器）。
	根轨迹看极点离虚轴多远。
	Nyquist 图看曲线离 $-1$ 多远，量出来就是两个裕度。
	增益裕度（gain margin）：增益再放大几倍，曲线就穿过 $-1$。
	相位裕度（phase margin）：曲线在幅值为 1 的地方，角度离 $-180^{\circ}$ 还差多少。
	例：$\dfrac{2}{(s+1)^{4}}$ 在 $\omega=1$ 穿过负实轴，那一点是 $\dfrac{2}{-4}=-0.5$，增益再放大 2 倍才到 $-1$，增益裕度是 2；幅值为 1 时 $(1+\omega^{2})^{2}=2$，$\omega\approx0.644$ rad/s，角度是 $-4\arctan0.644\approx-131^{\circ}$，相位裕度约 $49^{\circ}$。

**要记住**：都从开环 $KGH$ 判闭环；都基于 $1+KGH=0$（幅值 1、角度 $180^{\circ}$ 的奇数倍）；都看 $K$ 的影响、给出稳定范围；都能看相对稳定性，用来选 $K$、设计补偿器。

> [!success] 考场答案
> - **Same information**: both use the **open-loop transfer function** $KG(s)H(s)$ to find the **stability of the closed loop**, without factorising the closed-loop characteristic polynomial.
> - **Same equation**: both are based on the **characteristic equation** $1+KG(s)H(s)=0$, i.e. $KG(s)H(s)=-1$: **magnitude 1 and angle $180^{\circ}(2n+1)$**, with $n$ an integer.
> - **Same use**: both are **graphical methods** that show the **effect of the gain $K$** and give the **range of $K$ for stability**.
> 	The root locus **crosses the imaginary axis** at the same $K$ and $\omega$ for which the Nyquist plot **passes through the point $-1$**; e.g. $K=4$, $\omega=1$ rad/s for $KG(s)H(s)=\dfrac{K}{(s+1)^{4}}$.
> - **Relative stability**: both show **how close the system is to instability** (distance of the poles from the imaginary axis; distance of the Nyquist plot from $-1$, i.e. gain and phase margins), so both are used to **choose $K$ or design a compensator**.

> 讲义里的详细版：[[A-III 增益、根轨迹与系统特性#4.3 穿过虚轴：临界增益与振荡频率|穿过虚轴：临界增益与振荡频率]]。
