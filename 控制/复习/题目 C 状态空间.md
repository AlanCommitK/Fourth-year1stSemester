---
status: 已完成
---

# 题目 C 状态空间

> [!info] 这一篇讲什么
> 传递函数（题目 B 讲过：零初始条件下，输出的拉普拉斯变换除以输入的变换）只管输入怎样变成输出；状态空间（state space）把系统内部的量（例如质量的位移和速度）也写进方程，再把方程的系数排成矩阵。
> 考题主要是写状态方程（内部的量怎样变化的方程）、由状态方程求传递函数，也考状态反馈（用内部的量去控制）和观测器（估计测不到的内部量）的设计思路。
> 每一类题先把用到的知识讲清楚，再一步步做出来，不看讲义也能做题。
> 绿色框里是英文考场答案，加粗的短语是得分要点。
> 2022–2025 四份卷里，这一篇的题合计 67 分，是下表六类的分数相加。
> 各类题按学的先后排，后面的类型要用到前面的结果。

## 题目一览

| 题型 | 考过的题 | 共几分 |
| --- | --- | --- |
| C1 写状态方程 | 2023 卷 Q3(b) 5 分；2024 卷 Q3(a) 7 分；2025 卷 Q3(a) 5 分、Q3(b)(i) 5 分 | 22 |
| C2 标准形与信号流图 | 2022 卷 Q2(b)(i) 5 分、(ii) 3 分、(iii) 3 分；Tutorial C Q2(a)(b)(c) | 11 |
| C3 由状态空间求传递函数 | 2023 卷 Q3(c) 7 分；2024 卷 Q3(b) 8 分；2025 卷 Q3(b)(ii) 5 分 | 20 |
| C4 极点配置与状态反馈 | 2022 卷 Q2(a) 5 分；Tutorial C Q1(a)(i)–(iv)；课件例题无人机降落 | 5 |
| C5 观测器与状态空间设计思路 | 2022 卷 Q2(c) 4 分；2024 卷 Q3(c) 5 分；Tutorial C Q1(b)；课件例题无人机导航 | 9 |
| C6 根轨迹与 Nyquist 判据 | Tutorial C Q2(d) | 0 |

Tutorial C 是课程的练习题，课件例题是讲课时用的例子，都没有分。
同一道大题里，有几问放在别的题目篇：2023 卷 Q3(a) 画受力图在 [[题目 B 物理系统建模]]；2023 卷 Q3(d) 设计建议、2025 卷 Q3(b)(iii) 稳定性在 [[题目 A 反馈与稳定性]]。

## C1 写状态方程

三份卷考过 4 问，共 22 分：一问从运动方程（对质量用牛顿第二定律列出的方程）写，三问从方框图（用方框和箭头画出信号怎样传递的图）写。

### 状态是什么

一个质量块，知道它此刻的位置和速度，再知道以后怎样推它，以后的运动就全都算得出来。
质量块以前是怎样走到这里的，不用知道。

位置和速度这样一组数，叫系统的**状态**（state），其中的每一个叫**状态变量**（state variable），也常简称一个状态。
推它的力不算状态，它是从外面加进来的**输入**，记作 $u$；要观察的量（例如位置）是**输出**，记作 $y$。
状态变量竖着排成一列，记作 $\mathbf{x}$，例如 $\mathbf{x}=\begin{bmatrix}x_1\\x_2\end{bmatrix}$。

### 两条式子

字母上加一点表示对时间求导，例如 $\dot{x}_1$ 是 $x_1$ 的导数，$\dot{\mathbf{x}}$ 是每一格各自求导。
线性系统（方程里每一项都只是常数乘某个量，题目 B 的 B4）的方程，整理成只含一阶导数、选好状态以后，样子很整齐：
每个状态变量的导数，都是各个状态变量和输入各乘一个系数再相加；输出也是这样。
把这些系数排成矩阵，写状态空间模型就是写下面两条式子：
$$
\underbrace{\dot{\mathbf{x}}=A\mathbf{x}+Bu}_{\text{状态方程}},\qquad\underbrace{y=C\mathbf{x}+Du}_{\text{输出方程}}
$$
- **状态方程**（state equation）：每个状态变化得多快。
	左边是状态的导数，右边只有状态和输入。
- **输出方程**（output equation）：输出怎样由状态和输入算出来。

两个状态变量时，状态方程展开是 $\dot{x}_1=a_{11}x_1+a_{12}x_2+b_1u$、$\dot{x}_2=a_{21}x_1+a_{22}x_2+b_2u$。
	$A$ 的第 $i$ 行第 $j$ 格 $a_{ij}$ 是第 $i$ 条方程里 $x_j$ 的系数；$B$ 的第 $i$ 格 $b_i$ 是第 $i$ 条方程里 $u$ 的系数（这里的 $b_i$ 和阻尼系数 $b$ 不是一回事）。
	这就是矩阵乘一列的规则：$A$ 的第 $i$ 行和 $\mathbf{x}$ 这一列对应的数相乘再相加，$a_{i1}x_1+a_{i2}x_2$，就是结果的第 $i$ 格。

$A$、$B$、$C$、$D$ 是四个矩阵，里面填的是这两条方程的系数。
有 $n$ 个状态变量、一个输入 $u$、一个输出 $y$ 时，$A$ 是 $n\times n$（$n$ 行 $n$ 列），$B$ 是一列 $n$ 个数，$C$ 是一行 $n$ 个数，$D$ 是一个数。
	$A$ 也叫状态矩阵（state matrix），$C$ 也叫输出矩阵（output matrix），考题会用这两个名字。

### 2023 卷 Q3(b)：质量-弹簧-阻尼系统，由运动方程写状态方程（5 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (b) Write down the state equations and the output equation of the system. [5]

卷面上的 Figure Q3：
![[真题 2023 卷 Figure Q3.png|180]]

**先写运动方程。**
同一道大题的 (a) 问要求画受力图（free body diagram），这里把受力图直接画出来，再由它写运动方程：
![[答案 C 2023 卷 Q3b 受力与状态.png]]
左图是系统，右图是质量的受力图。
右图已经用了下面第 1 步要取的状态 $x_1=y$、$x_2=\dot{y}$：图上的 $kx_1$ 就是 $ky$，$bx_2$ 就是 $b\dot{y}$。
取向下为正，假设质量在平衡位置下方、正在往下动，这样每个力的方向都确定：
- 外力 $u$ 往下推。
- 上面的弹簧被拉长 $y$，往上拉；弹簧的力等于弹簧常数乘伸长量，是 $ky$。
- 下面的阻尼器（题里叫 viscous friction，系数 $b$ 就是阻尼系数）的力总是和运动方向相反：质量往下动，它就往上顶；大小等于阻尼系数乘速度，是 $b\dot{y}$。
- 重力不写：平衡时弹簧已经伸长了一段 $\delta$，$k\delta=mg$；再往下 $y$ 时弹簧的力是 $k(\delta+y)=k\delta+ky$，减去重力 $mg=k\delta$，正好剩 $ky$。
	所以 $y$ 从平衡位置量起时，弹簧的力只算 $ky$，重力也不再写。

往下的力减去往上的力，等于质量乘加速度：
$$
m\ddot{y}=u-ky-b\dot{y}
$$

**再写状态方程**，做四步。

**第 1 步，选状态。** 一个质量取两个状态变量，位移和速度（知道这两个，以后的运动就定了）：$x_1=y$，$x_2=\dot{y}$。
$x_1$、$x_2$ 就是状态那一列 $\mathbf{x}$ 的两格；受力图里的 $kx_1$、$bx_2$，用的就是这样取的 $x_1$、$x_2$。

**第 2 步，写每个状态的导数。**
- 位移的导数就是速度：$\dot{x}_1=\dot{y}=x_2$。
	这一条没有任何参数，最容易漏写。
- 速度的导数是加速度 $\ddot{y}$，由运动方程 $m\ddot{y}=u-ky-b\dot{y}$ 得到。
	两边除以 $m$：$\ddot{y}=-\dfrac{k}{m}y-\dfrac{b}{m}\dot{y}+\dfrac{1}{m}u$。
	再把 $y$ 写成 $x_1$，$\dot{y}$ 写成 $x_2$：$\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$。

**第 3 步，写输出。** 题目说 $y(t)$ 是位移，输出就是位移：$y=x_1$。

**第 4 步，填矩阵。**
照 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$ 填 $A$ 和 $B$：第几条方程就填 $A$ 的第几行；$x_1$ 的系数放第一列，$x_2$ 的系数放第二列；$u$ 的系数放进 $B$ 的同一行；没有出现的填 0。
照 $y=C\mathbf{x}+Du$ 填 $C$ 和 $D$：输出方程里 $x_1$、$x_2$ 的系数放进 $C$，$u$ 的系数是 $D$。
- $\dot{x}_1=0\,x_1+1\,x_2+0\,u$：$A$ 的第一行是 $0,\ 1$，$B$ 的第一格是 0。
- $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$：$A$ 的第二行是 $-\dfrac{k}{m},\ -\dfrac{b}{m}$，$B$ 的第二格是 $\dfrac{1}{m}$。
- $y=1\,x_1+0\,x_2+0\,u$：$C=\begin{bmatrix}1&0\end{bmatrix}$；输出方程里没有 $u$，所以 $D=0$。

合起来：
$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$

**核对**：把 $A$ 的第二行、$B$ 的第二格乘回去，得 $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$；两边乘 $m$，再把 $x_1$、$x_2$ 换回 $y$、$\dot{y}$，就是 $m\ddot{y}=u-ky-b\dot{y}$，和运动方程一样。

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

### 看着方框图写

其余三问都从方框图出发，先说方框图怎样读：
- 箭头是信号走的方向。
- 方框把进来的信号乘上方框里的式子，再送出去。
- 圆圈是**求和点**（画成 $\Sigma$，或者带叉的圆），把进来的几路信号相加；每一路旁边标的 $+$、$-$，表示这一路加进去还是减进去。
- 一条线分出两支，两支上是同一个信号；分叉的地方画一个黑点。

方框里写的是 $s$ 的式子，要先说 $s$。
**拉普拉斯变换**（Laplace transform）把时间的函数变成复数 $s$ 的函数，题目 B 的 B1 讲过定义：$Y(s)=\int_0^\infty y(t)\,e^{-st}\,\mathrm{d}t$。
变换以后的量用大写字母，例如 $x$ 的变换是 $X$。
零初始条件下（开始时各量都是零），**求导就变成乘 $s$**，积分就变成除以 $s$（题目 B 的 B1、B3 推过）。
方框里写的是这个方框的**传递函数**（transfer function）：零初始条件下，方框输出的变换除以输入的变换。
所以方框输出的变换 = 方框里的式子 × 输入的变换。

方框图上有三种方框：
- **增益**（方框里只有一个常数，例如 $\dfrac{b}{m}$、$k$）：信号乘上这个数。
	状态是知道了此刻的值、再知道以后的输入，就能算出以后的量（开头的定义）；要算出以后，就得把过去累积下来的东西记住。
	增益的输出只由这一刻的输入算出，不用记住过去，所以不是状态。
- **积分器**（画成 $\int$ 或 $\dfrac{1}{s}$）：输出是输入的积分，也就是说，进入方框的信号是输出的导数。
	积分器要记住一直累积到现在的值，所以**积分器的输出是一个状态**。
- **一阶方框** $\dfrac{K}{s+a}$（$K$、$a$ 是常数，分母是 $s$ 的一次式，所以叫一阶）：它可以拆成：输入先乘 $K$，进一个积分器，积分器的输出再乘 $a$ 送回去减掉（推导就在下面），**它的输出也是一个状态**。

一阶方框怎样写成状态方程：把进入方框的信号记作 $v$，输出记作 $x$（它是一个状态变量，不是整列 $\mathbf{x}$）。
1. 方框的意思是 $X=\dfrac{K}{s+a}V$。
2. 两边乘 $s+a$：$sX+aX=KV$。
3. 乘 $s$ 就是求导，换回时间的函数：$\dot{x}+a\,x=K\,v$。
4. 移项：
$$
\dot{x}=-a\,x+K\,v
$$
记成一句话：**状态的导数，等于 $-a$ 乘自己，加上 $K$ 乘进来的信号。**

把这条式子画出来，就是下图中间的画法，和左边的方框是同一个东西：
![[C-II 一阶方框拆开.png]]
- 中间：求和点收到两路，$Kv$ 带加号，$a\,x$ 带减号，加起来是 $\dot{x}$；$\dot{x}$ 经过积分器 $\dfrac{1}{s}$ 得到 $x$。
- 右边是同一张图的另一种画法，叫信号流图：圆点是信号，线旁边写的是乘的系数（$\dfrac{1}{s}$ 也算），进同一个点的几条线相加。
	中间图里带减号进求和点的 $a\,x$，在这里把负号并进系数，写成 $-a$。

进入方框的信号来自求和点时，每一路都带着正负号写进 $v$。

回头看状态空间的两条式子，画成方框图是这样，四个矩阵各管一条路：
![[C-I 状态空间结构图.png]]
- $A$（蓝）：现在的状态乘上 $A$，决定状态接下来怎样变。
- $B$（橙）：输入推动状态。
- $C$（绿）：状态变成输出。
- $D$（紫）：输入直接到输出。
	本篇的题都没有这条路，$D=0$；写全四个矩阵时，$D=0$ 也写上。

### 2024 卷 Q3(a)：由方框图写状态方程和输出方程（7 分）

> A block diagram of a mechanical system is shown in Figure 3.
> (a) Starting from the block diagram shown in Figure 3, obtain the state equation and output equation for the system. [7]

卷面上的 Figure 3：
![[真题 2024 卷 Figure 3.png]]

积分器的输出是状态；图上有两个积分器，所以有两个状态，名字 $x_1$、$x_2$ 卷面上已经标好。
每次只看一个积分器：
![[答案 C 2024 卷 Q3a 逐个积分器写方程.png]]
蓝色是正在写的积分器，橙色是送进它的信号。

1. 右边的积分器：进来的是 $x_2$，出来的是 $x_1$；进入积分器的信号是它输出的导数，所以 $\dot{x}_1=x_2$。
2. 左边的积分器：出来的是 $x_2$，进来的是上面那个求和点（原卷画成带叉的圆）的输出。
	先写下面的求和点，两路都是加号：$\dfrac{b}{m}x_2+\dfrac{k}{m}x_1$。
	再写上面的求和点：$u$ 经过 $\dfrac{1}{m}$ 带加号，下面送上来的带减号。
	所以 $\dot{x}_2=\dfrac{1}{m}u-\left(\dfrac{b}{m}x_2+\dfrac{k}{m}x_1\right)$。
	带着括号减进去，两项的符号就不会写错；展开是 $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$。
3. 输出：图上输出 $y$ 就是右边积分器的输出，$y=x_1$。

照 2023 卷那题第 4 步的规则填矩阵：第几条方程填 $A$ 的第几行，$x_1$、$x_2$ 的系数依次放第一、二列，$u$ 的系数进 $B$；输出方程的系数进 $C$ 和 $D$。
- $\dot{x}_1=0\,x_1+1\,x_2+0\,u$：$A$ 的第一行 $0,\ 1$，$B$ 的第一格 0。
- $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$：$A$ 的第二行 $-\dfrac{k}{m},\ -\dfrac{b}{m}$，$B$ 的第二格 $\dfrac{1}{m}$。
- $y=1\,x_1+0\,x_2$：$C=\begin{bmatrix}1&0\end{bmatrix}$，$D=0$。

$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$

**核对**：由状态方程倒推出运动方程，和 2023 卷 Q3(b) 的运动方程 $m\ddot{y}=u-ky-b\dot{y}$ 比。
Figure 3 里两个积分器串着，$x_1=y$，$x_2=\dot{x}_1=\dot{y}$，$\dot{x}_2=\ddot{y}$。
$\dot{x}_2$ 那条乘 $m$：$m\dot{x}_2=-kx_1-bx_2+u$，换回 $y$：$m\ddot{y}=u-ky-b\dot{y}$。
$k$ 那一项（弹簧）和位移方向相反，$b$ 那一项（阻尼）和速度方向相反，符号对。
和 2023 卷那条一样，说明 Figure 3 画的是同一种质量-弹簧-阻尼系统，四个矩阵也和那题一样。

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

每个一阶方框（$\dfrac{0.5}{s}$ 也算，它是 $a=0$、$K=0.5$ 的一阶方框）的输出是一个状态。
三个方框，三个状态，卷面上已经标好 $x_1$、$x_2$、$x_3$。
逐个方框写，每个方框都用上面"看着方框图写"推出的 $\dot{x}=-a\,x+K\,v$（$\dfrac{K}{s+a}$ 方框，$v$ 是进入方框的信号）。
分母写成 $s+a$ 才读得出 $a$：$s+3$ 是 $a=3$；$s-2$ 是 $a=-2$，所以 $-a=+2$。
![[答案 C 2025 卷 Q3a 逐个方框写方程.png]]
蓝色是正在写的方框，橙色是送进它的信号。

| 方框 | 进来的信号 $v$ | $-a$ 与 $K$ | 方程 |
| --- | --- | --- | --- |
| $\dfrac{1}{s+3}$，输出 $x_1$ | $u-x_3$ | $-3$，$1$ | $\dot{x}_1=-3x_1+u-x_3$ |
| $\dfrac{0.5}{s}$，输出 $x_2$ | $x_1$ | $0$，$0.5$ | $\dot{x}_2=0.5x_1$ |
| $\dfrac{1}{s-2}$，输出 $x_3$ | $x_1+x_2$ | $+2$，$1$ | $\dot{x}_3=2x_3+x_1+x_2$ |

第三行最容易错：$-a=+2$，写成 $-2x_3$ 就错了。

输出的求和点收到两路，都是加号：$y=x_2+x_3$。

最后填矩阵：每条方程按 $x_1,x_2,x_3$ 的次序排好，没有的填 0；第几条方程填 $A$ 的第几行，$u$ 的系数进 $B$，输出方程的系数进 $C$，$u$ 在输出方程里的系数是 $D$。
- $\dot{x}_1=-3x_1+0\,x_2-1\,x_3+1\,u$：$A$ 的第一行 $-3,\ 0,\ -1$，$B$ 的第一格 1。
- $\dot{x}_2=0.5x_1+0\,x_2+0\,x_3+0\,u$：$A$ 的第二行 $0.5,\ 0,\ 0$，$B$ 的第二格 0。
- $\dot{x}_3=1\,x_1+1\,x_2+2x_3+0\,u$：$A$ 的第三行 $1,\ 1,\ 2$，$B$ 的第三格 0。
- $y=0\,x_1+1\,x_2+1\,x_3+0\,u$：$C=\begin{bmatrix}0&1&1\end{bmatrix}$，$D=0$。

题目说的 state-matrix 就是 $A$，output matrix 就是 $C$。

**核对**：$A$ 的对角线应当等于三个方框各自的极点（各自分母等于零的 $s$）。
前提是每个方框的输出都没有直接绕回这个方框自己的输入。
理由：第 $i$ 条方程里 $x_i$ 的系数，在第 $i$ 行第 $i$ 列，也就是对角线上。
	方框自己那一项是 $-a$ 乘自己的输出；进来的信号里又不含自己的输出，所以对角线就是 $-a$。方框的极点是 $s+a=0$ 的根，也是 $-a$。
	这里说的是单个方框的极点；整个系统的极点要在 C3 由传递函数求出，一般和对角线不同。
- 这一题三个方框进来的信号分别是 $u-x_3$、$x_1$、$x_1+x_2$，都不含自己的输出。
- 对角线是 $-3$、$0$、$2$；三个方框的极点是 $s+3=0$、$s=0$、$s-2=0$ 的根 $-3$、$0$、$2$，对得上。
- 对角线以外的数来自方框之间的连线：例如第一行第三列的 $-1$，是 $x_3$ 从左下角的方框出来、往上减进第一个求和点；第三行的两个 1，是 $x_1$、$x_2$ 加进第三个方框。

考场答案每个方框先写 $(s+a)X=K\times$（进来的信号的变换），再把乘 $s$ 换回求导，得 $\dot{x}+a\,x=K\,v$。
移项就是上表的方程，和一阶方框那四步推导是同一件事。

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

卷面上的 Figure 3b，$k$ 是可调增益，两个方框的输出卷面上已经标好 $x_1$、$x_2$：
![[真题 2025 卷 Figure 3b.png]]
按它重画的图如下，读起来更清楚：
![[答案 C 2025 卷 Figure 3b 重画.png]]

图上有三个方框，可是 $k$ 是增益，不产生状态，所以只有两个状态。
两个一阶方框照样用 $\dot{x}=-a\,x+K\,v$：
- $\dfrac{1}{s+3}$：进来的是 $u-x_2$，$-a=-3$，$K=1$，所以 $\dot{x}_1=-3x_1+u-x_2$。
- $\dfrac{1}{s-2}$：进来的是 $x_1$，$-a=+2$（和 2025 卷 Q3(a) 第三行一样，分母是 $s-2$），$K=1$，所以 $\dot{x}_2=2x_2+x_1$。
- 输出的求和点收到两路：$x_1$ 直接到，$x_2$ 经过增益 $k$ 到，所以 $y=x_1+k\,x_2=x_1+2x_2$。

下图把这三步画在前三格，蓝色是正在写的量，橙色是送进来的信号：
![[答案 C 2025 卷 Q3b 逐个方框写方程.png]]
第 4 格把三条方程的系数排成表：行是 $\dot{x}_1$、$\dot{x}_2$、$y$，列是 $x_1$、$x_2$、$u$，四块灰底就是四个矩阵：
$$
A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=\begin{bmatrix}1&2\end{bmatrix},\quad D=0
$$
有两个 2，来源不同：$A$ 里的 2 来自方框 $\dfrac{1}{s-2}$，$C$ 里的 2 是增益 $k$。

**核对**：两个方框的输出都没有直接绕回自己的输入（$x_1$ 进第二个方框，$x_2$ 进第一个）。
所以 $A$ 的对角线 $-3$ 和 $2$，正是两个方框各自的极点（$s+3=0$、$s-2=0$ 的根）。
	这是单个方框的极点；整个系统的极点要到 C3 求出传递函数才知道：C3 算出分母是 $s^{2}+s-5$，根是 $\dfrac{-1\pm\sqrt{21}}{2}\approx1.79$、$-2.79$，不是 $-3$、$2$。
再看 $k$：它只在输出那一路上，不进任何方框的输入，所以只出现在输出方程里（$C$ 的第二格），不进 $A$；矩阵里也正是这样。

考场答案每个方框也是先写 $(s+a)X=K\times$（进来的信号的变换），再换回求导、移项。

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
两种规整写法叫相变量形和能控标准形，下面先讲这两种写法和信号流图。

### 同一个系统，两种规整的写法

状态变量是我们自己选的。
同一个装置，选法不同，$A$、$B$、$C$ 就不同。
可是输入 $u$ 进去、输出 $y$ 出来，这个关系由装置本身决定，和内部的量怎样取名、怎样组合无关；所以传递函数（输出的变换除以输入的变换，C1）还是同一个。
有两种选法特别规整：$A$、$C$ 里的数，直接从传递函数分子、分母各次项的系数抄来。
下面拿一个例子，一步步写出第一种。

拿 $\dfrac{Y}{U}=\dfrac{3s^{2}+5s+24}{s^{3}+7s^{2}+14s+8}$ 来写状态方程。
交叉相乘得 $(s^{3}+7s^{2}+14s+8)Y=(3s^{2}+5s+24)U$。
零初始条件下，乘 $s$ 就是求一次导（C1），乘 $s^{2}$ 就是求两次导；右边换回时间的函数是 $3\ddot{u}+5\dot{u}+24u$，出现了输入的导数 $\ddot{u}$、$\dot{u}$。
状态方程的右边只能有状态和 $u$，放不下 $\ddot{u}$、$\dot{u}$。

办法是先拆成一前一后两个方框（两级），分母在前，分子在后，中间的信号叫 $X_1$（它的时间函数是 $x_1$）：
![[C-I 拆成两级.png]]
信号先乘第一个方框的式子，再乘第二个的（C1：输出的变换 = 方框里的式子 × 输入的变换），所以两个方框合起来的传递函数是两个式子相乘，还是原来的传递函数。

**分母那一级**：$X_1=\dfrac{1}{s^{3}+7s^{2}+14s+8}\,U$，交叉相乘得 $(s^{3}+7s^{2}+14s+8)X_1=U$。
$s$ 是求一次导，$s^{2}$ 是求两次，$s^{3}$ 是求三次，换回时间的函数是：
$$
\dddot{x}_1+7\ddot{x}_1+14\dot{x}_1+8x_1=u
$$
方程里最高求了三次导，叫三阶方程。
质量块的运动方程最高求两次导，要知道位置、速度两个值才算得出以后的运动；三阶方程同理，要知道 $x_1$、$\dot{x}_1$、$\ddot{x}_1$ 三个值。
所以取这三个作状态变量：$x_1$，$x_2=\dot{x}_1$，$x_3=\ddot{x}_1$。
这样选的状态叫**相变量**（phase variables），一个比一个多求一次导。
三条状态方程：
- $\dot{x}_1=x_2$（$x_2$ 就是 $\dot{x}_1$）。
- $\dot{x}_2=x_3$（$x_3$ 就是 $\ddot{x}_1=\dot{x}_2$）。
- $\dot{x}_3=\dddot{x}_1$，由上面的方程移项：$\dot{x}_3=-8x_1-14x_2-7x_3+u$。
	移项的时候，分母的系数全部变了号。

**分子那一级**：$Y=(3s^{2}+5s+24)X_1$，换回时间的函数是 $y=3\ddot{x}_1+5\dot{x}_1+24x_1=24x_1+5x_2+3x_3$。
分子的系数不用移项，不变号。
这一级只用到 $x_1$ 和它的导数，所以没有 $\dot{u}$、$\ddot{u}$ 的麻烦。

画成方框图，是三个积分器串成一排：
![[C-I 积分链 多项式分子.png]]
- 黑色：三个 $\dfrac{1}{s}$ 是积分器，$\dot{x}_3$ 积一次得 $x_3$，再积得 $x_2$，再积得 $x_1$，对应 $\dot{x}_2=x_3$、$\dot{x}_1=x_2$。
- 蓝色：$x_3$ 乘 $-7$、$x_2$ 乘 $-14$、$x_1$ 乘 $-8$，送回左边的求和点，和橙色的 $u$ 加起来就是 $\dot{x}_3$；这是变了号的分母系数。
- 绿色：$x_3$ 乘 3、$x_2$ 乘 5、$x_1$ 乘 24，在右边的求和点加起来就是 $y$；这是分子的系数。

按 C1 的办法填矩阵：第几条方程填 $A$ 的第几行，$x_1$、$x_2$、$x_3$ 的系数依次放第一、二、三列，$u$ 的系数进 $B$；输出方程的系数进 $C$；输出方程里没有 $u$，$D=0$。
这样选状态、填出来的矩阵叫**相变量形**（phase-variable form）：
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-8&-14&-7\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}24&5&3\end{bmatrix},\quad D=0
$$
**规则**：
- $A$ 的上面几行是固定的：每一行只有对角线右边那一格是 1，其余是 0；$B$ 只有最下面一格是 1。
- **分母的系数从常数项抄起、全部变号，填 $A$ 的最后一行；分子的系数从常数项抄起、不变号，填 $C$。**
- 分子缺哪一次，$C$ 的那一格就填 0：例如分母是三次、分子是 $s+4$，没有 $s^{2}$ 项，$C=\begin{bmatrix}4&1&0\end{bmatrix}$。
- 分母最高次的系数要是 1；不是 1 时（例如 $2s^{3}+\cdots$），先把分子、分母同除以它。
	不除的话，换回时间以后 $\dddot{x}_1$ 前面带着 2，移项以后整条方程还要再除以 2，系数就不能直接抄了。

另一种规整的写法，只是把状态的编号方向反过来。
再看三个积分器那张图，最右边的积分器输出是 $x_1$，往左依次是 $x_2$、$x_3$：
![[C-I 积分链 多项式分子.png|520]]
改成从左往右编号：最左边的叫 $x_1$，最右边的叫 $x_3$，$x_2$ 不变。
这等于把方程里的 $x_1$ 和 $x_3$ 对调：
- $\dot{x}_3=-8x_1-14x_2-7x_3+u$ 变成 $\dot{x}_1=-8x_3-14x_2-7x_1+u$，按 $x_1,x_2,x_3$ 的次序排是 $\dot{x}_1=-7x_1-14x_2-8x_3+u$。
- $\dot{x}_2=x_3$ 变成 $\dot{x}_2=x_1$。
- $\dot{x}_1=x_2$ 变成 $\dot{x}_3=x_2$。
- $y=24x_1+5x_2+3x_3$ 变成 $y=24x_3+5x_2+3x_1=3x_1+5x_2+24x_3$。

按 $x_1,x_2,x_3$ 的次序填进矩阵，就是**能控标准形**（controller canonical form；这是习惯叫法，记住它的样子就行）：
$$
A=\begin{bmatrix}-7&-14&-8\\1&0&0\\0&1&0\end{bmatrix},\quad B=\begin{bmatrix}1\\0\\0\end{bmatrix},\quad C=\begin{bmatrix}3&5&24\end{bmatrix},\quad D=0
$$
分母的系数变号以后跑到了 $A$ 的第一行，从 $s^{2}$ 的系数 7 抄起（$s^{3}$ 的系数 1 不抄）；分子的系数还在 $C$ 里，也从 $s^{2}$ 的系数 3 抄起。

两种写法读出的传递函数都是 $\dfrac{3s^{2}+5s+24}{s^{3}+7s^{2}+14s+8}$：能控标准形只是把状态的名字对调，输入、输出都没变。
认的时候看分母的系数（变了号的那一行）在哪里：在 $A$ 的最后一行，是相变量形；在第一行，是能控标准形。

### 信号流图怎样读，怎样画

**信号流图**（signal-flow graph）是方框图的简化画法，只有两样东西：
- **节点**（node）：小圆圈，代表一个信号。
- **支路**（branch）：带箭头的线，旁边写一个数或式子，叫这条支路的增益（gain）；意思是起点的信号乘这个增益，送到终点。
	这里的增益可以是式子，和 C1 方框图里"只有一个常数的方框叫增益"说法不同。
	积分器画成增益为 $\dfrac{1}{s}$ 的支路。

下图中间的节点 $V$ 收到左边三个节点送来的信号，又送给右边两个节点：
![[C-II 节点的规则.png]]
左边三个节点的值是 $R_1=2$、$R_2=1$、$R_3=3$。
一个节点的值，等于所有指向它的支路送来的量相加：$V=4\times2+(-5)\times1+2\times3=9$。
从它出去的支路不影响它自己，每一条都拿到同一个 9，再乘自己的增益：右边的 $Y_1=3\times9=27$，$Y_2=-2\times9=-18$。

所以一条方程对应一个节点：方程左边的量是这个节点，方程右边有几项，这个节点就收到几条支路。

### 2022 卷 Q2(b)：能控标准形改写成相变量形，写方程，画信号流图（11 分）

> (b) A system can be represented in controller canonical form as shown below:
> $$
> \dot{\underline{x}}=\begin{bmatrix}-6&-4&-2\\1&0&0\\0&1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\begin{bmatrix}1\\0\\0\end{bmatrix}u,\qquad y=\begin{bmatrix}1&4&6\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}
> $$
> (i) Represent the system in phase-variable form. [5]
> (ii) Write down the state equations and the output equation of the system from (i). [3]
> (iii) Obtain a signal flow diagram corresponding to the phase-variable form from (i). [3]

**(i) 改写成相变量形，5 分**

两种写法用的是同一组状态，只是编号的方向相反。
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

最容易漏的是 $C$：$\begin{bmatrix}1&4&6\end{bmatrix}$ 要变成 $\begin{bmatrix}6&4&1\end{bmatrix}$。
题目没有写 $D$，输出方程里没有 $u$，所以 $D=0$。
结果是：
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-2&-4&-6\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}6&4&1\end{bmatrix},\quad D=0
$$

**核对**：拿两种写法各自读出的传递函数比，应该一样。
- 从题目给的能控标准形读：$A$ 第一行 $-6,-4,-2$ 变号，是分母从 $s^{2}$ 项往下的系数 6、4、2，再加上 $s^{3}$ 的 1，分母是 $s^{3}+6s^{2}+4s+2$；$C$ 的 1、4、6 是分子从 $s^{2}$ 项往下的系数，分子是 $s^{2}+4s+6$。
- 从改写的相变量形读：$A$ 最后一行 $-2,-4,-6$ 变号，是分母从常数项往上的系数 2、4、6；$C$ 的 6、4、1 是分子从常数项往上的系数。
	读出来同样是 $\dfrac{s^{2}+4s+6}{s^{3}+6s^{2}+4s+2}$，对得上。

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
> **Check**: both forms give the **same transfer function**
> $$
> \frac{Y(s)}{U(s)}=\frac{s^{2}+4s+6}{s^{3}+6s^{2}+4s+2}
> $$

**(ii) 写出方程，3 分**

把 (i) 的相变量形按矩阵乘法（C1：矩阵的每一行乘这一列）一行一行展开：
- $A$ 第一行 $0,\ 1,\ 0$，$B$ 第一格 0：$\dot{x}_1=x_2$。
- $A$ 第二行 $0,\ 0,\ 1$，$B$ 第二格 0：$\dot{x}_2=x_3$。
- $A$ 第三行 $-2,\ -4,\ -6$，$B$ 第三格 1：$\dot{x}_3=-2x_1-4x_2-6x_3+u$。
- $C=\begin{bmatrix}6&4&1\end{bmatrix}$：$y=6x_1+4x_2+x_3$。

> [!success] 考场答案 (ii)
> (ii) Reading the matrices row by row:
> - **State equations**: $\dot{x}_1=x_2$, $\dot{x}_2=x_3$, $\dot{x}_3=-2x_1-4x_2-6x_3+u$.
> - **Output equation**: $y=6x_1+4x_2+x_3$.

**(iii) 画信号流图，3 分**

照 (ii) 的四条方程画。
每个信号一个节点：输入 $u$、$\dot{x}_3$、三个状态 $x_3$、$x_2$、$x_1$、输出 $y$；$\dot{x}_2$、$\dot{x}_1$ 不用另画，因为 $\dot{x}_2=x_3$、$\dot{x}_1=x_2$ 已经是节点。
两条有好几项的方程（$\dot{x}_3$ 和 $y$）各对应一个收好几条支路的节点。
分三步画：
![[答案 C 2022 卷 Q2b 信号流图.png]]
- 第 1 格：从左到右排好节点 $u$、$\dot{x}_3$、$x_3$、$x_2$、$x_1$、$y$。
	$u$ 到 $\dot{x}_3$ 画增益 1 的支路（$\dot{x}_3$ 的方程里 $u$ 的系数是 1）。
	$\dot{x}_3$ 积一次是 $x_3$，再积是 $x_2$（因为 $\dot{x}_2=x_3$），再积是 $x_1$（因为 $\dot{x}_1=x_2$），所以三条 $\dfrac{1}{s}$ 连成一串；$\dot{x}_1$、$\dot{x}_2$ 不用另画节点。
- 第 2 格：$\dot{x}_3$ 的方程除了 $u$，还有三项，再画从 $x_3$、$x_2$、$x_1$ 回到 $\dot{x}_3$ 的三条支路，增益依次是 $-6$、$-4$、$-2$。
	按 $x_1$、$x_2$、$x_3$ 的次序读，就是 $A$ 最后一行的 $-2,-4,-6$（图上蓝字标的 last row of $A$）；图上从左往右是 $x_3$、$x_2$、$x_1$，次序正好反过来。
- 第 3 格：$y$ 的方程有三项，画从 $x_3$、$x_2$、$x_1$ 到 $y$ 的三条支路，增益依次是 1、4、6；按 $x_1$、$x_2$、$x_3$ 的次序读，就是 $C=\begin{bmatrix}6&4&1\end{bmatrix}$（图上绿字标的 row of $C$）。

> [!success] 考场答案 (iii)
> (iii) **Signal flow diagram** (to be drawn in the answer):
> ![[答案 C 2022 卷 Q2b 信号流图 完成.png]]
>
> - **Integrators**: three $1/s$ branches in a row, $\dot{x}_3\to x_3\to x_2\to x_1$, with the input branch of gain $1$ from $u$ to $\dot{x}_3$.
> - **Feedback branches into $\dot{x}_3$**: $-6$ from $x_3$, $-4$ from $x_2$ and $-2$ from $x_1$ (the last row of $A$).
> - **Output branches** into $y$: $1$ from $x_3$, $4$ from $x_2$, $6$ from $x_1$ (the elements of $C$).

### Tutorial C Q2(a)(b)(c)：PD 控制闭环的相变量形与信号流图

> (a) Determine the open-loop transfer function for the system shown in Figure Q2 and hence obtain an expression for the closed-loop transfer function. [4]
> (b) Find the state-space representation in phase-variable form for the above closed-loop system.
> Assume $k_p=2$ and $k_d=1$. [9]
> (c) Draw a signal flow diagram for the above system, assuming phase-variable form. [3]

Tutorial C 的 Figure Q2：
![[Tutorial C Figure Q2.png]]

**先读图。**
最左边进来的是设定值（希望输出达到的值），记作 $r$；最右边出去的是输出 $y$。
第一个求和点把 $r$ 加进来、把 $y$ 减掉，差 $e=r-y$ 叫误差。
误差 $e$ 的变换是 $E$（变换以后用大写，C1），它分两路：
- 上路乘 $k_ds$：乘 $s$ 是求导，所以这一路按误差变化的快慢给出控制信号。
- 下路乘 $k_p$：按误差的大小给出控制信号。
- 两路在第二个求和点相加，得 $(k_ds+k_p)E$。

由误差算出送给被控对象（要控制的装置）的信号，这一部分叫**控制器**（controller）；这个控制器叫 PD 控制器，P 是比例（proportional），D 是微分（derivative，和矩阵 $D$ 不是一回事）。
控制器的输出再乘被控对象（要控制的那个装置）$\dfrac{s+1}{s^{3}+s^{2}+1}$，就得到 $Y$。
从输出 $Y$ 引回第一个求和点的那条线（Figure Q2 最下面那条）叫反馈线；它上面没有方框（增益是 1），又是在求和点减去，叫**单位负反馈**（unity negative feedback）。
这样把输出送回来比较的整个回路叫**闭环**（closed loop）。

**(a) 开环和闭环，4 分**

**开环传递函数**：把反馈线剪断，从误差 $E$ 走到输出 $Y$，一路上的式子相乘：
$$
L(s)=(k_ds+k_p)\cdot\frac{s+1}{s^{3}+s^{2}+1}=\frac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}
$$
**闭环传递函数**：接上反馈线，求 $\dfrac{Y}{R}$。
1. 开环的意思是 $Y=L\,E$；第一个求和点给出 $E=R-Y$。
2. 代进去：$Y=L\,(R-Y)=L\,R-L\,Y$；把 $L\,Y$ 移到左边：$Y+L\,Y=L\,R$，提出 $Y$：$Y\,(1+L)=L\,R$。
3. 闭环传递函数记作 $T(s)$：$T(s)=\dfrac{Y}{R}=\dfrac{L}{1+L}$。
4. 分子、分母同乘 $s^{3}+s^{2}+1$，把 $L$ 的分母消掉：$T(s)=\dfrac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1+(k_ds+k_p)(s+1)}$。
5. 展开 $(k_ds+k_p)(s+1)=k_ds^{2}+k_ds+k_ps+k_p=k_ds^{2}+(k_d+k_p)s+k_p$。
	分母是 $s^{3}+s^{2}+1+k_ds^{2}+(k_d+k_p)s+k_p$，同类项合并：
$$
T(s)=\frac{k_ds^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}
$$

**(b) 相变量形，9 分**

代入 $k_p=2$、$k_d=1$：分母里 $1+k_d=2$，$k_d+k_p=3$，$1+k_p=3$；分子是 $k_d=1$、$k_d+k_p=3$、$k_p=2$。
$$
T(s)=\frac{Y}{R}=\frac{s^{2}+3s+2}{s^{3}+2s^{2}+3s+3}
$$
9 分要写过程，办法和 C2 开头写相变量形一样，拆成两级：先过分母，得到中间量 $X_1$；再过分子，得到 $Y$。
这里的输入是设定值 $R$，它顶替了状态方程里 $u$ 的位置。
- 分母那一级：$X_1=\dfrac{1}{s^{3}+2s^{2}+3s+3}\,R$，即 $(s^{3}+2s^{2}+3s+3)X_1=R$。
	零初始条件下乘 $s$ 就是求导，换回时间的函数：$\dddot{x}_1+2\ddot{x}_1+3\dot{x}_1+3x_1=r$。
- 取相变量 $x_1$，$x_2=\dot{x}_1$，$x_3=\ddot{x}_1$，三条状态方程：
	$\dot{x}_1=x_2$，$\dot{x}_2=x_3$；最高阶的 $\dddot{x}_1$ 就是 $\dot{x}_3$，移项得 $\dot{x}_3=-3x_1-3x_2-2x_3+r$。
- 分子那一级：$Y=(s^{2}+3s+2)X_1$，即 $y=\ddot{x}_1+3\dot{x}_1+2x_1=2x_1+3x_2+x_3$。

填矩阵：第几条方程填 $A$ 的第几行，$x_1$、$x_2$、$x_3$ 的系数依次放第一、二、三列，$r$ 的系数进 $B$，输出方程的系数进 $C$：
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-3&-3&-2\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}2&3&1\end{bmatrix},\quad D=0
$$
$C$ 从常数项写起，是 $\begin{bmatrix}2&3&1\end{bmatrix}$。
照着分子的次序抄成 $\begin{bmatrix}1&3&2\end{bmatrix}$，是最常见的错。

**核对**：按相变量形的规则倒过来读，$A$ 最后一行 $-3,-3,-2$ 变号，是分母从常数项往上的系数 3、3、2，分母 $s^{3}+2s^{2}+3s+3$；$C$ 的 2、3、1 是分子 $s^{2}+3s+2$，和代入以后的 $T(s)$ 一样。

**(c) 信号流图，3 分**

照 (b) 的方程画，和 2022 卷 Q2(b)(iii) 的画法一样：
![[答案 C Tutorial C Q2c 信号流图.png]]
- 三个积分器排成一串，$\dot{x}_3\to x_3\to x_2\to x_1$；$r$ 到 $\dot{x}_3$ 是增益 1 的支路。
- $\dot{x}_3$ 还收到三条蓝色支路：从 $x_3$、$x_2$、$x_1$ 来的 $-2$、$-3$、$-3$；按 $x_1$、$x_2$、$x_3$ 的次序读是 $-3,-3,-2$，就是 $A$ 的最后一行。
- $y$ 收到三条绿色支路：从 $x_3$、$x_2$、$x_1$ 来的 $1$、$3$、$2$；按 $x_1$、$x_2$、$x_3$ 的次序读是 $2,3,1$，就是 $C$。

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
>
> Three $1/s$ branches in a row, $\dot{x}_3\to x_3\to x_2\to x_1$; an input branch of gain $1$ from $r$ to $\dot{x}_3$; **feedback branches** $-2$, $-3$, $-3$ from $x_3$, $x_2$, $x_1$ into $\dot{x}_3$ (the last row of $A$, which reads $-3$, $-3$, $-2$ from $x_1$ to $x_3$); **output branches** $1$, $3$, $2$ from $x_3$, $x_2$, $x_1$ into $y$ (the elements of $C$).

> 讲义里的详细版：[[C-II 信号流图与标准形#3.2 相变量形|相变量形]]、[[C-II 信号流图与标准形#3.3 能控标准形|能控标准形]]、[[C-II 信号流图与标准形#1.2 由状态方程画信号流图|由状态方程画信号流图]]。

## C3 由状态空间求传递函数

2023、2024、2025 三份卷都考过，共 20 分。
题干都给了公式 $G(s)=C(sI-A)^{-1}B+D$，要写的是每一步矩阵运算；公式里的单位矩阵 $I$、逆矩阵（右上角的 $-1$）和公式的来历，下面依次讲。
题干把 $A$、$B$、$C$、$D$、$I$ 依次叫 system matrix（就是 C1 的状态矩阵）、input matrix（输入矩阵）、output matrix（输出矩阵）、feed-forward matrix（前馈矩阵）、identity matrix（单位矩阵）。
下面依次讲：矩阵怎样相乘，公式从哪里来，二阶矩阵怎样求逆。

### 矩阵怎样相乘

矩阵相乘，是左边的一行去乘右边的一列：对应的数相乘，再相加；左边第 $i$ 行乘右边第 $j$ 列，得到结果第 $i$ 行第 $j$ 列的数。
所以左边矩阵的列数，要等于右边矩阵的行数。
- 方阵（行数等于列数的矩阵）乘一列，得一列（$m$、$p$ 都是任意的数，下标是第几行、第几列）：
$$
\begin{bmatrix}m_{11}&m_{12}\\m_{21}&m_{22}\end{bmatrix}\begin{bmatrix}p_1\\p_2\end{bmatrix}=\begin{bmatrix}m_{11}p_1+m_{12}p_2\\m_{21}p_1+m_{22}p_2\end{bmatrix}
$$
- 一行乘一列，得一个数（$q$ 也是任意的数）：$\begin{bmatrix}q_1&q_2\end{bmatrix}\begin{bmatrix}p_1\\p_2\end{bmatrix}=q_1p_1+q_2p_2$。
- 两个方阵相乘：结果第 $i$ 行第 $j$ 列的数，是左边第 $i$ 行乘右边第 $j$ 列。
- 一个数乘矩阵，是每一格都乘这个数，例如 $s\begin{bmatrix}1&0\\0&1\end{bmatrix}=\begin{bmatrix}s&0\\0&s\end{bmatrix}$。
- 两个矩阵相加减，是逐格加减，两者大小要相同；所以一个数和一个矩阵不能相减。
- 几个矩阵连乘，先乘哪两个都一样；可是左右的次序不能交换，一般 $PQ\neq QP$（$P$、$Q$ 是任意两个矩阵）。
- 一个数乘矩阵，是每一格都乘这个数；连乘里的数可以挪到最前面，不影响结果。

### 公式从哪里来

从 C1 的两条式子出发：状态方程 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$，输出方程 $y=C\mathbf{x}+Du$。
零初始条件下做拉普拉斯变换（C1：求导变成乘 $s$，变换以后用大写字母）。
一列量的变换，就是每一格各自变换；常数乘上去的、几项相加的，可以逐项变换（拉普拉斯变换是线性的）。
所以 $\mathbf{x}$ 的变换 $\mathbf{X}$ 也是一列，$A$、$B$、$C$、$D$ 是常数，原样留着：
$$
s\mathbf{X}=A\mathbf{X}+BU,\qquad Y=C\mathbf{X}+DU
$$
由第一条解出 $\mathbf{X}$，分四步：
1. 移项：$s\mathbf{X}-A\mathbf{X}=BU$。
2. 想把 $\mathbf{X}$ 提出来写成 $(s-A)\mathbf{X}$，可是 $s$ 是一个数，$A$ 是矩阵，不能相减。
	**单位矩阵**（identity matrix）$I$ 对角线上是 1，其余是 0；按矩阵乘法，它乘任何一列都不变，$I\mathbf{X}=\mathbf{X}$。
	例如二阶：$\begin{bmatrix}1&0\\0&1\end{bmatrix}\begin{bmatrix}p_1\\p_2\end{bmatrix}=\begin{bmatrix}1\cdot p_1+0\cdot p_2\\0\cdot p_1+1\cdot p_2\end{bmatrix}=\begin{bmatrix}p_1\\p_2\end{bmatrix}$。
	所以把 $s\mathbf{X}$ 写成 $sI\mathbf{X}$；$sI$ 是每一格都乘 $s$，对角线上是 $s$，和 $A$ 一样大，可以相减。
3. 现在是 $sI\mathbf{X}-A\mathbf{X}=BU$；两项右边都是 $\mathbf{X}$，矩阵也满足分配律 $P\mathbf{X}-Q\mathbf{X}=(P-Q)\mathbf{X}$，所以可以像数一样提出来：$(sI-A)\,\mathbf{X}=BU$。
4. 一个方阵 $M$ 的**逆矩阵**（inverse）写作 $M^{-1}$，它和 $M$ 相乘得 $I$，乘在左边、右边都一样：$M^{-1}M=MM^{-1}=I$。
	两边都从左边乘 $(sI-A)^{-1}$：左边是 $(sI-A)^{-1}(sI-A)\mathbf{X}=I\mathbf{X}=\mathbf{X}$，右边是 $(sI-A)^{-1}BU$，所以 $\mathbf{X}=(sI-A)^{-1}BU$。
	一定要乘在左边：$\mathbf{X}$ 在 $(sI-A)$ 的右边，逆矩阵从左边乘进来，才能和 $(sI-A)$ 挨在一起相乘得 $I$；矩阵相乘的左右不能交换。

再代进第二条：
$$
Y=C(sI-A)^{-1}BU+DU=\left[C(sI-A)^{-1}B+D\right]U
$$
$(sI-A)^{-1}$ 乘一列 $B$ 还是一列，一行 $C$ 再乘这一列是一个数，所以方括号里是一个数；两边除以 $U$，得到传递函数：
$$
G(s)=\frac{Y(s)}{U(s)}=C(sI-A)^{-1}B+D
$$

### 二阶矩阵怎样求逆

两个状态变量时，$sI-A$ 是 $2\times2$ 的矩阵，也叫二阶矩阵。
下面用一个一般的 $2\times2$ 矩阵 $M$ 来说，四个数写成 $m_{11}$、$m_{12}$、$m_{21}$、$m_{22}$（这里的 $m$ 只是记号，不是质量）；用的时候，$M$ 就是 $sI-A$。
$M$ 的逆矩阵是：
$$
M^{-1}=\begin{bmatrix}m_{11}&m_{12}\\m_{21}&m_{22}\end{bmatrix}^{-1}=\frac{1}{m_{11}m_{22}-m_{12}m_{21}}\begin{bmatrix}m_{22}&-m_{12}\\-m_{21}&m_{11}\end{bmatrix}
$$
- $m_{11}m_{22}-m_{12}m_{21}$ 叫**行列式**（determinant，记作 det）：左上乘右下，减去右上乘左下。
- 右边的矩阵叫**伴随矩阵**（adjoint matrix，记作 adj）：左上、右下的两个数对调（swap），另外两个变号（change sign）、位置不动。
- 行列式等于零时没法除，逆矩阵不存在。

验算：$M$ 乘伴随矩阵，按两个方阵相乘的规则逐格算，看是不是对角线上是行列式、其余是 0。
- 第 1 行乘第 1 列：$m_{11}m_{22}+m_{12}(-m_{21})=m_{11}m_{22}-m_{12}m_{21}$。
- 第 1 行乘第 2 列：$m_{11}(-m_{12})+m_{12}m_{11}=0$。
- 第 2 行乘第 1 列：$m_{21}m_{22}+m_{22}(-m_{21})=0$。
- 第 2 行乘第 2 列：$m_{21}(-m_{12})+m_{22}m_{11}=m_{11}m_{22}-m_{12}m_{21}$。

所以 $M$ 乘伴随矩阵，对角线上都是行列式，其余是 0；再除以行列式（数可以挪到连乘外面），正好是 $I$，公式对。
	伴随矩阵在左、$M$ 在右，同样逐格算：
	第 1 行乘第 1 列 $m_{22}m_{11}-m_{12}m_{21}$；第 1 行乘第 2 列 $m_{22}m_{12}-m_{12}m_{22}=0$；第 2 行乘第 1 列 $-m_{21}m_{11}+m_{11}m_{21}=0$；第 2 行乘第 2 列 $-m_{21}m_{12}+m_{11}m_{22}$。
	对角线又都是行列式，其余是 0，所以两边相乘都是 $I$。

公式里还要乘 $B$、乘 $C$。
逆矩阵前面的 $\dfrac{1}{\det}$ 是一个数，可以先放一边：先算伴随矩阵乘 $B$，再用 $C$ 去乘，最后除以行列式。
连乘里的数可以挪到最前面，矩阵连乘先乘哪两个都一样，所以这样算结果不变；分子、分母分开算，不容易乱。

### 2025 卷 Q3(b)(ii)：k = 2 时的传递函数（5 分）

> (ii) Starting from the state-space equations obtained in part b(i), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [5]

C1 里 b(i) 已经求出：
$$
A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=\begin{bmatrix}1&2\end{bmatrix},\quad D=0
$$
照公式算，六步：
1. **写 $sI-A$。** $sI=\begin{bmatrix}s&0\\0&s\end{bmatrix}$，逐格相减：
	$sI-A=\begin{bmatrix}s-(-3)&0-(-1)\\0-1&s-2\end{bmatrix}=\begin{bmatrix}s+3&1\\-1&s-2\end{bmatrix}$。
	对角线上是 $s$ 减原来的数，另外两个只变号。
2. **求行列式。** 左上乘右下，减去右上乘左下：$(s+3)(s-2)-(1)(-1)$。
	后面是减去一个负数，变成加 1，所以是 $s^{2}+s-6+1=s^{2}+s-5$。
3. **写伴随矩阵。** $s+3$ 和 $s-2$ 对调，$1$ 和 $-1$ 变号：$\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}$。

第 2、3 步画出来是这样，左边是行列式的两条对角线，右边是对调（蓝）、变号（橙）：
![[答案 C 二阶行列式与伴随矩阵.png]]

4. **写逆矩阵。** 伴随矩阵除以行列式：$(sI-A)^{-1}=\dfrac{1}{s^{2}+s-5}\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}$。
5. **乘 $B$。** 先把 $\dfrac{1}{s^{2}+s-5}$ 放一边，只算伴随矩阵乘 $B$：
	$\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}\begin{bmatrix}1\\0\end{bmatrix}=\begin{bmatrix}(s-2)\times1+(-1)\times0\\1\times1+(s+3)\times0\end{bmatrix}=\begin{bmatrix}s-2\\1\end{bmatrix}$。
	$B$ 只有第一格是 1，结果就是伴随矩阵的第一列。
6. **乘 $C$，加 $D$。** $\begin{bmatrix}1&2\end{bmatrix}\begin{bmatrix}s-2\\1\end{bmatrix}=1\times(s-2)+2\times1=s$，这是分子；分母是放在一边的行列式。
	$D=0$，不用再加。

所以 $G(s)=\dfrac{Y(s)}{U(s)}=\dfrac{s}{s^{2}+s-5}$。

**核对**：换一种算法，直接由状态方程消元，看结果是否一样。
b(i) 的方程是 $\dot{x}_1=-3x_1-x_2+u$，$\dot{x}_2=x_1+2x_2$，$y=x_1+2x_2$。
1. 零初始条件下变换：$sX_1=-3X_1-X_2+U$，$sX_2=X_1+2X_2$。
	移项：$sX_1+3X_1=-X_2+U$，$sX_2-2X_2=X_1$，即 $(s+3)X_1=-X_2+U$，$(s-2)X_2=X_1$。
2. 把 $X_1=(s-2)X_2$ 代进第一条：$(s+3)(s-2)X_2=-X_2+U$，移项得 $(s+3)(s-2)X_2+X_2=U$。
	$(s+3)(s-2)=s^{2}+s-6$，所以左边是 $(s^{2}+s-6)X_2+X_2=(s^{2}+s-5)X_2$，得 $(s^{2}+s-5)X_2=U$，$X_2=\dfrac{U}{s^{2}+s-5}$。
3. $X_1=(s-2)X_2=\dfrac{(s-2)U}{s^{2}+s-5}$，所以 $Y=X_1+2X_2=\dfrac{(s-2+2)U}{s^{2}+s-5}=\dfrac{sU}{s^{2}+s-5}$，和公式的结果一样。

> [!success] 考场答案
> From part b(i):
> $$
> A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=\begin{bmatrix}1&2\end{bmatrix},\quad D=0
> $$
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
> **Check**: eliminating $X_1$ and $X_2$ directly from the transformed state equations gives the same result.

> [!note]- 延伸：2025 卷 Q3(a) 的三阶系统怎样求传递函数
> 卷面没有问这一步；三个状态时，六步（写 $sI-A$、行列式、伴随矩阵、逆矩阵、乘 $B$、乘 $C$ 加 $D$）不变，只是伴随矩阵要一格一格地算。
> 矩阵里的每一个数，也叫一个元素（element）。
> - 某个元素的**代数余子式**（cofactor）：划掉它所在的一行一列，剩下的部分求行列式（三阶剩下 $2\times2$；二阶只剩一个数，它的行列式就是它自己），再乘符号 $(-1)^{\text{行号}+\text{列号}}$；第一行三个元素的符号依次是 $+$、$-$、$+$。
> - **伴随矩阵**：把每个元素换成它的代数余子式，再转置（第几行改成第几列）。
> 	用在二阶上：左上的代数余子式是 $m_{22}$，右上是 $-m_{21}$（右上在第 1 行第 2 列，符号是负），左下是 $-m_{12}$，右下是 $m_{11}$；转置把 $-m_{21}$ 换到左下、$-m_{12}$ 换到右上，正是上面"对调、变号"的伴随矩阵。
> - 逆矩阵仍然是伴随矩阵除以行列式，验算的办法和二阶一样：乘回去得 $I$。
> - 三阶行列式沿第一行展开：第一行每个元素乘它的代数余子式，再相加。
>
> C1 里 2025 卷 Q3(a) 的 $A=\begin{bmatrix}-3&0&-1\\0.5&0&0\\1&1&2\end{bmatrix}$，$B=\begin{bmatrix}1\\0\\0\end{bmatrix}$，$C=\begin{bmatrix}0&1&1\end{bmatrix}$，$D=0$。
> $sI-A$ 逐格相减，对角线上是 $s$ 减原来的数，其余变号：
> $$
> sI-A=\begin{bmatrix}s+3&0&1\\-0.5&s&0\\-1&-1&s-2\end{bmatrix}
> $$
> 三行三列乘一列，也是每一行去乘这一列；$B$ 只有第一格是 1，所以 $(sI-A)^{-1}B$ 就是逆矩阵的第一列。
> 伴随矩阵转置过，所以它的第一列，是 $sI-A$ 第一行三个元素的代数余子式，记作 $\Delta_{11}$、$\Delta_{12}$、$\Delta_{13}$。
> 下面两条竖线是行列式的另一种写法：
> $$
> \begin{aligned}
> \Delta_{11}&=+\begin{vmatrix}s&0\\-1&s-2\end{vmatrix}=s(s-2)-0\times(-1)=s(s-2)\\
> \Delta_{12}&=-\begin{vmatrix}-0.5&0\\-1&s-2\end{vmatrix}=-\bigl[(-0.5)(s-2)-0\times(-1)\bigr]=0.5(s-2)\\
> \Delta_{13}&=+\begin{vmatrix}-0.5&s\\-1&-1\end{vmatrix}=(-0.5)(-1)-s\times(-1)=s+0.5
> \end{aligned}
> $$
> 行列式沿第一行展开，第一行的三个元素是 $s+3$、$0$、$1$：
> $$
> \begin{aligned}
> \det(sI-A)&=(s+3)\,s(s-2)+0\times\Delta_{12}+1\times(s+0.5)\\
> &=s\,(s+3)(s-2)+s+0.5=s(s^{2}+s-6)+s+0.5\\
> &=s^{3}+s^{2}-6s+s+0.5=s^{3}+s^{2}-5s+0.5
> \end{aligned}
> $$
> 所以 $(sI-A)^{-1}B=\dfrac{1}{\det(sI-A)}\begin{bmatrix}\Delta_{11}\\\Delta_{12}\\\Delta_{13}\end{bmatrix}$。
> $C=\begin{bmatrix}0&1&1\end{bmatrix}$ 乘这一列，是 $0\cdot\Delta_{11}+1\cdot\Delta_{12}+1\cdot\Delta_{13}=\Delta_{12}+\Delta_{13}$，其中 $\Delta_{12}=0.5(s-2)=0.5s-1$；$D=0$：
> $$
> G(s)=\frac{\Delta_{12}+\Delta_{13}}{\det(sI-A)}=\frac{0.5s-1+s+0.5}{s^{3}+s^{2}-5s+0.5}=\frac{1.5s-0.5}{s^{3}+s^{2}-5s+0.5}
> $$
> 核对：计算机直接算 $C(sI-A)^{-1}B$，得 $\dfrac{3s-1}{2s^{3}+2s^{2}-10s+1}$，分子、分母同除以 2 就是这个结果。

### 2023 卷 Q3(c)：质量-弹簧-阻尼系统的传递函数（7 分）

> (c) Starting from the state-space equations obtained in part (b), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [7]

C1 里 (b) 问求出的四个矩阵是：
$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$
还是 2025 卷那题的六步，只是数字换成了字母：
1. **写 $sI-A$。** 逐格相减：$sI-A=\begin{bmatrix}s-0&0-1\\0-\left(-\frac{k}{m}\right)&s-\left(-\frac{b}{m}\right)\end{bmatrix}=\begin{bmatrix}s&-1\\\frac{k}{m}&s+\frac{b}{m}\end{bmatrix}$。
2. **求行列式。** 左上乘右下，减去右上乘左下：$s\left(s+\dfrac{b}{m}\right)-(-1)\left(\dfrac{k}{m}\right)=s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$，又是减去负数变成加。
3. **写伴随矩阵。** $s$ 和 $s+\dfrac{b}{m}$ 对调，$-1$ 和 $\dfrac{k}{m}$ 变号：$\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
4. **写逆矩阵。** 伴随矩阵除以行列式：$(sI-A)^{-1}=\dfrac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
5. **乘 $B$。** 先放下分母，伴随矩阵 $\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$ 乘 $B=\begin{bmatrix}0\\\frac{1}{m}\end{bmatrix}$：$\begin{bmatrix}\left(s+\frac{b}{m}\right)\times0+1\times\frac{1}{m}\\-\frac{k}{m}\times0+s\times\frac{1}{m}\end{bmatrix}=\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}$。
6. **乘 $C$，加 $D$。** $\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}=1\times\dfrac{1}{m}+0\times\dfrac{s}{m}=\dfrac{1}{m}$，这是分子；分母是放在一边的行列式；$D=0$，不用再加。

所以 $G(s)=\dfrac{Y(s)}{U(s)}=\dfrac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}$，分子、分母同乘 $m$，得 $\dfrac{1}{ms^{2}+bs+k}$。

**核对**：拿运动方程直接求出的传递函数来比。
C1 里的运动方程是 $m\ddot{y}=u-ky-b\dot{y}$，移项成 $m\ddot{y}+b\dot{y}+ky=u$。
零初始条件下变换，$\ddot{y}$ 变成 $s^{2}Y$，$\dot{y}$ 变成 $sY$：$ms^{2}Y+bsY+kY=U$，即 $(ms^{2}+bs+k)Y=U$，所以 $\dfrac{Y}{U}=\dfrac{1}{ms^{2}+bs+k}$，和公式的结果一样。

> [!success] 考场答案
> From part (b), with $x_1=y$ and $x_2=\dot{y}$:
> $$
> A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
> $$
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
> **Check**: with zero initial conditions, $m\ddot{y}+b\dot{y}+ky=u$ transforms to $(ms^{2}+bs+k)Y(s)=U(s)$, the same result.

### 2024 卷 Q3(b)：由方框图得到的状态方程求传递函数（8 分）

> (b) Starting from the state-space equations obtained in part (a), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [8]

C1 里 (a) 问由 Figure 3 求出的四个矩阵，和 2023 卷的一样：
$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$
所以六步和 2023 卷 Q3(c) 一样：
1. $sI-A=\begin{bmatrix}s&-1\\\frac{k}{m}&s+\frac{b}{m}\end{bmatrix}$（对角线上是 $s$ 减原来的数，另外两个变号）。
2. 行列式（左上乘右下，减去右上乘左下）：$s\left(s+\dfrac{b}{m}\right)-(-1)\left(\dfrac{k}{m}\right)=s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$。
3. 伴随矩阵：$s$ 和 $s+\dfrac{b}{m}$ 对调，$-1$ 和 $\dfrac{k}{m}$ 变号，得 $\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
4. 逆矩阵（伴随矩阵除以行列式）：$(sI-A)^{-1}=\dfrac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
5. 乘 $B$：先放下分母，伴随矩阵乘 $B=\begin{bmatrix}0\\\frac{1}{m}\end{bmatrix}$，得 $\begin{bmatrix}\left(s+\frac{b}{m}\right)\times0+1\times\frac{1}{m}\\-\frac{k}{m}\times0+s\times\frac{1}{m}\end{bmatrix}=\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}$。
6. 乘 $C$，加 $D$：$\begin{bmatrix}1&0\end{bmatrix}$ 乘这一列，得 $1\times\dfrac{1}{m}+0\times\dfrac{s}{m}=\dfrac{1}{m}$；$D=0$。
	把放下的分母放回来，$G(s)=\dfrac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}$；分子、分母同乘 $m$，得 $\dfrac{1}{ms^{2}+bs+k}$。

这一问 8 分，比 2023 卷同样的一问多 1 分；答案开头不妨多写一行公式的来历（由 $s\mathbf{X}=A\mathbf{X}+BU$ 解出 $\mathbf{X}=(sI-A)^{-1}BU$，代入 $Y=C\mathbf{X}+DU$），把推导写全。
题干写着 Starting from the state-space equations，主线必须走公式；沿方框图直接推出来的结果，只能放在最后当核对。

**核对**：不经过矩阵，直接把 Figure 3 上读出的方程变换，拿得到的传递函数和公式的结果比：
![[真题 2024 卷 Figure 3.png|420]]
C1 从这张图读出 $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$；右边的积分器给出 $x_2=\dot{x}_1$，输出 $y=x_1$，所以 $x_2=\dot{y}$。
变换后 $X_1=Y$，$X_2=sY$，$\dot{x}_2$ 变成 $s^{2}Y$：
$$
s^{2}Y=\frac{1}{m}U-\frac{b}{m}sY-\frac{k}{m}Y
$$
两边乘 $m$：$ms^{2}Y=U-bsY-kY$；移项：$ms^{2}Y+bsY+kY=U$，提出 $Y$：$(ms^{2}+bs+k)Y=U$，得 $\dfrac{Y}{U}=\dfrac{1}{ms^{2}+bs+k}$，和公式的结果一样。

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
> **Check** from Figure 3: with $x_1=y$ and $x_2=\dot{y}$, the equation for $\dot{x}_2$ transforms to $s^{2}Y=\dfrac{1}{m}U-\dfrac{b}{m}sY-\dfrac{k}{m}Y$, so $(ms^{2}+bs+k)Y=U$, the same result.

> 讲义里的详细版：[[C-III 状态反馈与观测器#1.2 二阶系统：六步|二阶系统：六步]]、[[C-III 状态反馈与观测器#1.3 三阶系统|三阶系统]]。

## C4 极点配置与状态反馈

2022 卷考过 1 问，5 分：画图说明怎样把每个状态变量乘上增益送回输入端（状态反馈），让整个回路的极点落到指定的位置。
Tutorial C 和课件各有一道完整的计算题。
下面依次讲：极点为什么要紧，状态反馈怎样改极点，反馈的增益怎样求，想要的极点怎样定。

### 极点决定响应

**极点**（pole）是让传递函数分母等于零的 $s$，**零点**（zero）是让分子等于零的 $s$。
$s$ 可以是复数 $\sigma+j\omega$（$j^{2}=-1$），所以极点也可以是复数。
极点画在 $s$ 平面上：横轴是实部，纵轴是虚部；纵轴也叫虚轴。

每个极点 $p$ 在输出里对应一项 $e^{pt}$，所以极点的位置决定了响应（输入变化以后输出的样子）：
- 来历：传递函数 $\dfrac{1}{s-p}$，送进一个冲激（时间极短、面积是 1 的脉冲，变换是 1，题目 B 的 B3），输出的变换 = 传递函数 × 输入的变换 = $\dfrac{1}{s-p}$。
	题目 B 的 B3 由定义算过 $e^{-at}$ 的变换是 $\dfrac{1}{s+a}$；取 $a=-p$，$\dfrac{1}{s-p}$ 变回时间就是 $e^{pt}$。
	有几个极点时，把传递函数拆成部分分式（几个简单分式相加，题目 A 的 A4）。
	每一项分别变回时间（变换是线性的），每个极点各给出一项 $e^{pt}$。
	极点重复时还会多出 $t\,e^{pt}$ 这样的项（题目 A 的 A4）；实部为负时，它同样衰减到零。
- $p=\sigma+j\omega$ 时，$e^{pt}=e^{\sigma t}(\cos\omega t+j\sin\omega t)$：大小只由实部 $\sigma$ 决定，虚部 $\omega$ 带来正弦、余弦，也就是振荡。
- 实部是负的，这一项越来越小；实部越负，也就是离虚轴越远，衰减得越快。
- 实部是正的，这一项越来越大，输出停不下来，系统**不稳定**。
- 实部是零（极点正好在虚轴上），这一项不衰减。
	**稳定**指不加输入时，响应里每一项最后都衰减到零（题目 A 的 A4）。
	所以稳定要求极点都在虚轴左边（左半平面）。
- 有虚部，这一项会振荡；传递函数的系数都是实数，所以复数极点总是共轭成对（$\sigma\pm j\omega$）。
	衰减快慢看实部的大小 $\lvert\sigma\rvert$，振荡快慢看虚部 $\omega$：$\omega$ 比 $\lvert\sigma\rvert$ 大得越多，衰减掉之前振荡的次数越多，冲过终值也越多（题目 A 的 A4）。

把输出或状态送回输入端，和设定值（希望输出达到的值，记作 $r$）比较，叫**反馈**；接了反馈以后的整个系统叫**闭环**，它的极点叫**闭环极点**。
控制器是根据比较的结果算出控制信号 $u$ 的部分；设计控制器的一个基本办法，是把闭环极点放到想要的位置，这叫**极点配置**（pole placement）。

只把输出 $y$ 送回来（$u=k(r-y)$），只有一个增益 $k$ 可以调。
闭环传递函数是 $\dfrac{kG}{1+kG}$（题目 A 的 A7）；$G$ 写成 $\dfrac{N}{M}$（分子、分母都是 $s$ 的多项式），闭环的分母是 $M+kN$。
$k$ 一变，分母的好几个系数一起变，所有闭环极点都跟着移动：$k$ 从 0 变大时，各个闭环极点沿一组固定的曲线走（这组曲线叫根轨迹，题目 A 的 A10）。
一个数只能挑曲线上的一处，不能把好几个极点分别放到想要的位置。

### 把每个状态都送回输入端

把每个状态都送回输入端，每个状态配一个增益，这叫**状态反馈**（state feedback）：
![[C-III 状态反馈 2 加上 K.png]]
$r$ 是参考输入，也就是希望输出跟上的设定值；蓝线把状态 $\mathbf{x}$ 引出来，乘 $K$ 以后从 $r$ 里减掉：
$$
u=r-K\mathbf{x},\qquad K=\begin{bmatrix}k_1&k_2&\cdots&k_n\end{bmatrix}
$$
$K$ 是一行、$\mathbf{x}$ 是一列，$K\mathbf{x}=k_1x_1+k_2x_2+\dots+k_nx_n$。

把 $u$ 代进状态方程 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$，拆开括号，合并含 $\mathbf{x}$ 的两项：
$$
\dot{\mathbf{x}}=A\mathbf{x}+B(r-K\mathbf{x})=A\mathbf{x}-BK\mathbf{x}+Br=(A-BK)\mathbf{x}+Br
$$
和原来的方程比，$A$ 换成了 $A-BK$，输入换成了 $r$。
$B(K\mathbf{x})$ 可以先算 $BK$ 再乘 $\mathbf{x}$（连乘先乘哪两个都一样，C3）。
$BK$ 是一列乘一行，得到一个方阵：第 $i$ 行第 $j$ 格是 $B$ 的第 $i$ 个数乘 $K$ 的第 $j$ 个数。
例如三阶、$B=\begin{bmatrix}0\\0\\1\end{bmatrix}$ 时，$BK=\begin{bmatrix}0&0&0\\0&0&0\\k_1&k_2&k_3\end{bmatrix}$，只有最后一行不是零。

C3 的传递函数是 $G(s)=C(sI-A)^{-1}B+D$，逆矩阵是伴随矩阵除以行列式，所以分母是 $\det(sI-A)$，极点是 $\det(sI-A)=0$ 的根。
	有时伴随矩阵乘上 $B$、$C$ 以后，分子和 $\det(sI-A)$ 会约掉一个因子，约掉的根就不出现在传递函数里，从传递函数上看不见它。
	下面说的极点，都指 $\det(sI-A)=0$ 的根；没有约掉时，它们就是传递函数的极点。
现在 $A$ 换成了 $A-BK$，$sI-(A-BK)=sI-A+BK$，所以闭环极点是 $\det(sI-A+BK)=0$ 的根，这些根也叫 $A-BK$ 的**特征值**（eigenvalue）。
$\det(sI-A+BK)$ 叫闭环的**特征多项式**（characteristic polynomial），令它等于零叫**特征方程**（characteristic equation）。
系统有 $n$ 个状态，这个行列式是 $s$ 的 $n$ 次多项式，有 $n$ 个根，就是 $n$ 个闭环极点。

### 增益怎样求

先把被控对象（要控制的那个装置）写成 C2 的相变量形。
以三阶为例，被控对象传递函数的分母是 $s^{3}+a_2s^{2}+a_1s+a_0$：
- 按 C2 的规则，分母的系数从常数项抄起、变号，填 $A$ 的最后一行：$-a_0,\ -a_1,\ -a_2$；$B$ 只有最下面一格是 1；分子的系数填 $C$。
- 所以最后一条方程是 $\dot{x}_3=-a_0x_1-a_1x_2-a_2x_3+u$。

再把 $u=r-k_1x_1-k_2x_2-k_3x_3$ 代进去，同一个状态的两项合并：
$$
\dot{x}_3=-(a_0+k_1)x_1-(a_1+k_2)x_2-(a_2+k_3)x_3+r
$$
画成信号流图来看，每个增益加在哪里一目了然。
先看加上增益的样子：灰色是原来的 $-a_0$、$-a_1$、$-a_2$，直接回到 $\dot{x}_3$；蓝色是加上的 $-k_1$、$-k_2$、$-k_3$，先回到 $u$，再经过增益 1 到 $\dot{x}_3$：
![[C-III 极点配置信号流图 1 加上 K.png]]
蓝色支路先乘 $-k_3$ 到 $u$，再乘 1 到 $\dot{x}_3$，串起来增益相乘，是 $-k_3\times1=-k_3$。
它和灰色支路都从 $x_3$ 出发、都到 $\dot{x}_3$，并起来增益相加：$-a_2-k_3=-(a_2+k_3)$；$x_1$、$x_2$ 两路也一样合并，$r$ 原来经 $u$ 乘 1 进 $\dot{x}_3$，合并后直接进 $\dot{x}_3$：
![[C-III 极点配置信号流图 2 合并系数.png]]
每个增益正好加在一个系数上，这就是先写相变量形的原因。
合并以后还是相变量形，$A-BK$ 的最后一行是 $-(a_0+k_1)$、$-(a_1+k_2)$、$-(a_2+k_3)$。
按 C2 的规则倒过来读（变号，从常数项往上），闭环的特征多项式是：
$$
\det(sI-A+BK)=s^{3}+(a_2+k_3)s^{2}+(a_1+k_2)s+(a_0+k_1)
$$
再选定三个想要的极点 $p_1$、$p_2$、$p_3$。
每个极点写成一个因子 $(s-p)$，三个因子乘开，得到想要的多项式 $s^{3}+d_2s^{2}+d_1s+d_0$。
两个多项式同次幂的系数相等：$a_2+k_3=d_2$，$a_1+k_2=d_1$，$a_0+k_1=d_0$，所以
$$
k_1=d_0-a_0,\qquad k_2=d_1-a_1,\qquad k_3=d_2-a_2
$$
$k_1$ 配常数项，$k_3$ 配 $s^{2}$ 项，不要配反。

$n$ 阶也一样：特征多项式是 $s^{n}+(a_{n-1}+k_n)s^{n-1}+\dots+(a_1+k_2)s+(a_0+k_1)$，除了最高次项有 $n$ 个系数；$K$ 正好有 $n$ 个增益，各管一个，所以 $n$ 个极点都能放到想要的位置。

前提是系统**能控**（controllable）：用输入 $u$ 能把每一个状态变量都推到想要的值。
上面的推导先把对象写成相变量形：$u$ 直接进 $\dot{x}_3$，$x_3$ 经积分器推动 $x_2$，$x_2$ 再推动 $x_1$，三个状态都在 $u$ 的影响链上；而且上面已经算出，$K$ 能把三个极点放到任意位置。
由传递函数写出的相变量形总是能控的；不能控的那一部分，在传递函数里被约掉了，看不见。
例如对象里另有一个状态 $w$，满足 $\dot{w}=-2w$，和 $u$ 无关：$w$ 怎样变只由它自己决定，它带来的 $e^{-2t}$ 那一项，$K$ 取什么都改不了。
	这个 $-2$ 是 $\det(sI-A)=0$ 的根，可在传递函数里正好约掉；只看传递函数，看不出它。

状态反馈只改 $A$ 的最后一行，$C$ 不变，分子就不变，所以**闭环的零点和被控对象一样**。

### 想要的极点怎样定

性能要求通常给两个数，都说的是输入突然从 0 变到一个常数（阶跃）以后的输出：
- **超调**（overshoot）：输出冲得最高时，比终值（最后停住的值）多出百分之几。
- **调节时间**（settling time）$T_s$：从开始到输出进入终值上下 2 % 以内、不再出来所用的时间。

三阶以上的系统，如果其余的极点离虚轴远得多，或者紧挨着零点、被零点抵消，响应主要由离虚轴最近的一对极点决定。
所以想要的极点先照二阶系统的公式定这一对。
没有零点的二阶系统，分母统一写成 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$：$\zeta$ 叫阻尼比，$\omega_n$ 叫自然频率，单位 rad/s（弧度每秒）。
$\zeta<1$ 时，由求根公式，两个根是：
$$
\begin{aligned}
s&=\frac{-2\zeta\omega_n\pm\sqrt{4\zeta^{2}\omega_n^{2}-4\omega_n^{2}}}{2}=\frac{-2\zeta\omega_n\pm\sqrt{4\omega_n^{2}(\zeta^{2}-1)}}{2}\\
&=\frac{-2\zeta\omega_n\pm2\omega_n\sqrt{\zeta^{2}-1}}{2}=-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}
\end{aligned}
$$
最后一步：$\zeta<1$ 时 $\zeta^{2}-1$ 是负数，$\sqrt{\zeta^{2}-1}=j\sqrt{1-\zeta^{2}}$。
由这对根看两个参数的意思：
- $\zeta=0$ 时根是 $\pm j\omega_n$，只振荡、不衰减，振荡的角频率就是 $\omega_n$。
- 虚部和实部的大小之比是 $\dfrac{\sqrt{1-\zeta^{2}}}{\zeta}$，$\zeta$ 越大，这个比越小，衰减掉之前振荡得越少，越不振荡。

超调和调节时间各对应一条公式，题目常把反过来用的形式直接给出：
- 超调写成小数 $OS$（例如 10 % 写成 0.1）：$\zeta=\dfrac{-\ln OS}{\sqrt{\pi^{2}+\ln^{2}OS}}$。
	来历：题目 A 的 A4 推过，没有零点的二阶系统（$0<\zeta<1$），超调 $OS=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}$。
	两边取对数：$\ln OS=-\dfrac{\pi\zeta}{\sqrt{1-\zeta^{2}}}$；平方：$\ln^{2}OS=\dfrac{\pi^{2}\zeta^{2}}{1-\zeta^{2}}$。
	去分母：$\ln^{2}OS\,(1-\zeta^{2})=\pi^{2}\zeta^{2}$；展开是 $\ln^{2}OS-\zeta^{2}\ln^{2}OS=\pi^{2}\zeta^{2}$，移项、提出 $\zeta^{2}$：$\ln^{2}OS=\zeta^{2}(\pi^{2}+\ln^{2}OS)$。
	两边除以 $\pi^{2}+\ln^{2}OS$：$\zeta^{2}=\dfrac{\ln^{2}OS}{\pi^{2}+\ln^{2}OS}$。
	开方；$0<OS<1$，$\ln OS$ 是负数，取 $\zeta=\dfrac{-\ln OS}{\sqrt{\pi^{2}+\ln^{2}OS}}$，保证 $\zeta$ 为正。
- 调节时间：$\omega_n=\dfrac{4}{\zeta T_s}$。
	来历：主导极点的实部是 $-\zeta\omega_n$，所以响应里振荡的那一项，振幅大约按 $e^{-\zeta\omega_nt}$ 衰减。
	阶跃从 0 出发，一开始离终值差一个终值，所以振荡项一开始的振幅大约就是终值；$e^{-4}\approx0.018$，所以 $t=\dfrac{4}{\zeta\omega_n}$ 时，振幅约降到终值的 2 % 附近；取 $T_s\approx\dfrac{4}{\zeta\omega_n}$（这是近似公式），移项得 $\omega_n=\dfrac{4}{\zeta T_s}$。

定极点分三步：
1. 由超调求 $\zeta$，由调节时间求 $\omega_n$。
2. 代进 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$，得到一对极点，因子是 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$。
	这一对离虚轴最近，衰减得最慢，响应主要由它们决定，叫**主导极点**（dominant poles）。
3. 三阶还要第三个极点，有两种放法：
	- 放远：离虚轴的距离（实部的大小）取主导极点的 5～10 倍（经验上的取法）；它对应的 $e^{pt}$ 衰减得快得多，很快消失，几乎不影响响应。
	- 放在零点旁边：零点靠近一个极点时，这个极点那一项在响应里的系数很小，两者几乎抵消。
		理由：部分分式里极点 $p$ 那一项的系数，等于把传递函数两边乘 $(s-p)$、再令 $s=p$（题目 A 讲过，叫遮盖法）。
		分子里有因子 $(s-z)$，代进去是 $p-z$，$z$ 离 $p$ 越近，系数越小。
		零点又去不掉：状态反馈改不了零点（"增益怎样求"那一小节：$C$ 不变，分子不变），只能拿一个极点去抵消它。
		零点 $z$ 离虚轴近时会加大超调。$z<0$（零点在左半平面）时，分子 $s-z=-z\left(1-\dfrac{s}{z}\right)$，常数 $-z$ 并进增益，剩下 $1-\dfrac{s}{z}=1+\dfrac{s}{\lvert z\rvert}$。
		乘 $s$ 是求导，所以输出比没有这个零点时，多出一项"没有零点时的输出的导数除以 $\lvert z\rvert$"；上升时导数为正，$\lvert z\rvert$ 越小这一项越大，输出被推得更高。
		所以把第三个极点放在零点旁边，把零点的作用抵消掉。

### 2022 卷 Q2(a)：用状态反馈配置闭环极点的一般做法（5 分）

> Use an appropriate diagram to briefly describe the general design approach to place pole locations of a closed-loop system in state-space notation. [5]

先画图，再写步骤。
图上要有四样东西：参考输入 $r$；被控对象里的 $A$、$B$、$C$ 和积分器；从状态 $\mathbf{x}$ 引出的反馈线；增益 $K$。
反馈线要从 $\mathbf{x}$ 引出，从 $y$ 引出就不是状态反馈了。
![[答案 C 2022 卷 Q2a 状态反馈结构图.png]]

步骤按上面"增益怎样求"那一小节的做法，分五步写：
1. 把被控对象写成相变量形。
2. 每个状态（相变量）乘一个增益，送回输入端：$u=r-K\mathbf{x}$。
3. 写出闭环的特征方程 $\det(sI-A+BK)=0$，即 $s^{n}+(a_{n-1}+k_n)s^{n-1}+\dots+(a_0+k_1)=0$。
4. 由超调、调节时间定出想要的极点，乘开得到想要的特征方程 $s^{n}+d_{n-1}s^{n-1}+\dots+d_0=0$。
5. 两个方程同次幂的系数相等，求出增益：$k_{i+1}=d_i-a_i$。

最后补一句前提：系统要**能控**，也就是输入能把每一个状态变量都推到想要的值；否则有的极点 $K$ 改不了。

> [!success] 考场答案
> **Diagram** (state feedback around the plant; the feedback is taken from the states $\mathbf{x}$, not from $y$):
> ![[答案 C 2022 卷 Q2a 状态反馈结构图.png]]
>
> The design steps:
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

**(i) 加状态反馈以后的特征多项式，3 分**

1. 分母乘开：$(s+1)(s+3)=s^{2}+4s+3$，再乘 $(s+5)$：$s^{3}+5s^{2}+4s^{2}+20s+3s+15=s^{3}+9s^{2}+23s+15$，所以 $a_2=9$，$a_1=23$，$a_0=15$。
2. 写相变量形：$A$ 的最后一行是 $-15,\ -23,\ -9$，上面两行是固定的 $0,1,0$ 和 $0,0,1$；$B$ 只有最下面一格是 1；分子只有常数 8，所以 $C=\begin{bmatrix}8&0&0\end{bmatrix}$。
3. 加状态反馈 $u=r-k_1x_1-k_2x_2-k_3x_3$，$A-BK$ 的最后一行变成 $-(15+k_1)$、$-(23+k_2)$、$-(9+k_3)$。
	画成信号流图，就是"增益怎样求"里第一张流图把 $a_0$、$a_1$、$a_2$ 换成 15、23、9（考场答案里画了这张图，$y$ 那一路的增益是分子 8）。
4. 倒过来读，特征多项式是 $s^{3}+(9+k_3)s^{2}+(23+k_2)s+(15+k_1)$。

**(ii) 主导极点，6 分**

后面要平方，还要和第三个极点相乘，中间结果多留几位，误差才不会放大。
1. 超调 10 % 写成 0.1，$\ln0.1=-2.302585$；$\zeta$ 公式分子里的负号把它变成正的 2.302585。
2. 根号里：$\pi^{2}+2.302585^{2}=9.869604+5.301898=15.171502$，开方得 3.895061。
3. $\zeta=\dfrac{2.302585}{3.895061}=0.59116$，$\omega_n=\dfrac{4}{1\times0.59116}=6.7664$ rad/s。
4. 实部 $-\zeta\omega_n=-0.59116\times6.7664=-4$（正好是 $-\dfrac{4}{T_s}$）。
5. 虚部 $\omega_n\sqrt{1-\zeta^{2}}$：$\sqrt{1-0.59116^{2}}=\sqrt{0.65053}=0.80655$，$6.7664\times0.80655=5.457$。

所以主导极点是 $-4\pm j5.457$。

**(iii) 第三个极点和想要的特征多项式，3 分**

1. 主导极点离虚轴是 4，第三个极点放到 10 倍远：$10\times(-4)=-40$。
2. 主导极点的因子 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$：$2\zeta\omega_n=2\times4=8$，$\omega_n^{2}=6.7664^{2}=45.784$，所以是 $s^{2}+8s+45.784$。
3. 再乘 $(s+40)$：$s^{3}+8s^{2}+45.784s+40s^{2}+320s+1831.36=s^{3}+48s^{2}+365.784s+1831.36$。
	取一位小数，约为 $s^{3}+48s^{2}+365.8s+1831.4$。

**(iv) 增益，2 分**

和 (i) 的特征多项式同次幂对系数，每个增益等于想要的减去原来的：
- $s^{2}$ 项：$9+k_3=48$，$k_3=39$。
- $s$ 项：$23+k_2=365.8$，$k_2=342.8$。
- 常数项：$15+k_1=1831.4$，$k_1=1816.4$。

所以 $K=\begin{bmatrix}1816.4&342.8&39\end{bmatrix}$；次序最容易写反，$k_1$ 配常数项，$k_3$ 配 $s^{2}$ 项。

**核对**：拿加反馈以后的阶跃响应，和两个要求比：
![[答案 C Tutorial C Q1a 极点与阶跃响应.png]]
- 左图：灰叉是原来的极点 $-1$、$-3$、$-5$，蓝叉是加反馈以后的 $-4\pm j5.457$ 和 $-40$（图上取两位小数）。
- 右图：纵轴是输出除以各自的终值（所以终值都是 1），灰带是终值的上下 2 %，两条虚线是要求的 10 % 和 1 s。
	题目 B 的 B1 说过：输入不变、停稳以后，输出除以输入就是传递函数在 $s=0$ 的值。
	蓝线实际的终值只有 $r$ 的 0.44 %：闭环传递函数是 $\dfrac{8}{s^{3}+48s^{2}+365.8s+1831.4}$（状态反馈不改分子），$s=0$ 时是 $8\div1831.4\approx0.0044$。
	这个差叫稳态误差；这里只核对超调和调节时间，所以先把输出除以终值，只看形状。
	灰线没有反馈，4.5 s 才进灰带。
	蓝线加了反馈，计算机算出最高超调 9.8 %，0.90 s 进灰带，两个要求都满足。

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

要求的是状态反馈的增益 $K$，照 2022 卷 Q2(a) 列的五步做；和 Tutorial 那道题比，只有两处不一样：
- 分母 $s(s+1)(s+4)$ 没有常数项，$a_0=0$，所以 $k_1$ 就等于想要的常数项。
- 第三个极点题目指定为 $-5.1$，不是放远：零点是 $20(s+5)=0$ 的根 $-5$，$-5.1$ 紧挨着它，两者抵消。

逐步算：
1. **写相变量形。** 分母 $s(s+1)(s+4)=s(s^{2}+5s+4)=s^{3}+5s^{2}+4s$，$a_2=5$，$a_1=4$，$a_0=0$；分子 $20(s+5)=20s+100$。
	$A$ 的最后一行是 $0,\ -4,\ -5$，$B$ 只有最下面一格是 1，$C=\begin{bmatrix}100&20&0\end{bmatrix}$（分子从常数项抄起）。
2. **加状态反馈。** 特征多项式是 $s^{3}+(5+k_3)s^{2}+(4+k_2)s+(0+k_1)$。
3. **由要求定主导极点。** 用 $\zeta=\dfrac{-\ln OS}{\sqrt{\pi^{2}+\ln^{2}OS}}$ 和 $\omega_n=\dfrac{4}{\zeta T_s}$。
	超调 9.5 % 写成 0.095，$\ln0.095=-2.3539$；$\pi^{2}+2.3539^{2}=9.8696+5.5408=15.4104$，开方得 3.9256。
	$\zeta=\dfrac{2.3539}{3.9256}=0.5996$，取 0.6；$\omega_n=\dfrac{4}{0.74\times0.6}=9.009$ rad/s，取 9。
	这道课件例题取整齐的数，是为了后面好算：对没有零点的二阶系统，$\zeta$ 取得比 0.5996 略大，超调只会更小；$\omega_n$ 差 0.1 %，几乎不影响调节时间。
	这道题还有零点和第三个极点，不是纯二阶，实际超调要算了才知道。
	实部 $-\zeta\omega_n=-0.6\times9=-5.4$；$\sqrt{1-0.6^{2}}=\sqrt{0.64}=0.8$，虚部 $\omega_n\sqrt{1-\zeta^{2}}=9\times0.8=7.2$；主导极点 $-5.4\pm j7.2$。
	因子是 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$：$2\times0.6\times9=10.8$，$9^{2}=81$，所以是 $s^{2}+10.8s+81$。
4. **乘开。** 再乘 $(s+5.1)$：$s^{3}+10.8s^{2}+81s+5.1s^{2}+55.08s+413.1=s^{3}+15.9s^{2}+136.08s+413.1$。
5. **对系数。** $k_3=15.9-5=10.9$，$k_2=136.08-4=132.08$，$k_1=413.1-0=413.1$。

**核对**：拿闭环的阶跃响应和两个要求比：
![[答案 C 无人机降落 极点与阶跃响应.png]]
- 左图：灰叉是被控对象的极点 0、$-1$、$-4$，黑圈是零点 $-5$，蓝叉是闭环极点 $-5.4\pm j7.2$ 和 $-5.1$；$-5.1$ 几乎压在零点上，两者抵消。
- 右图：纵轴是输出除以终值，灰带是终值的上下 2 %，虚线是要求的 0.74 s。
	实际的终值是 $r$ 的 24 %：闭环传递函数在 $s=0$ 时（停稳以后，题目 B 的 B1）是 $100\div413.1\approx0.24$。
	灰线只把输出送回来（$u=r-y$），来回荡很久。
	蓝线是状态反馈，计算机算出超调 10.1 %，0.66 s 进灰带：调节时间满足，超调比 9.5 % 略多一点，核对没有完全通过。
	原因在第三个极点：闭环传递函数是 $\dfrac{20(s+5)}{(s+5.1)(s^{2}+10.8s+81)}$（状态反馈不改分子）。
	要是第三个极点正好放在 $-5$，$(s+5)$ 完全约掉，就剩纯二阶的 $\zeta=0.6$，按题目 A 的 A4 的公式 $OS=e^{-\pi\zeta/\sqrt{1-\zeta^{2}}}$，超调是 $e^{-\pi\times0.6/0.8}=9.48$ %，满足要求；$-5.1$ 和 $-5$ 差 0.1，零点没被完全抵消，超调多了约 0.6 个百分点。
	题目指定了 $-5.1$，答案照题目做；要压到 9.5 % 以内，可以把第三个极点放得更靠近 $-5$。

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
下面先讲观测器和可观测性。

### 测不到的状态，算出来

状态反馈要用到每一个状态，可是有的状态没有传感器，或者测不准。
例如无人机的位置能测，速度测不准。

办法是在计算机里放一份被控对象的**模型**：用同样的 $A$、$B$、$C$ 写成的两条式子（C1 的 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$、$y=C\mathbf{x}$）。
计算机每隔一小段时间 $\Delta t$，按状态方程算出导数，再用"新值 = 旧值 + 导数 × $\Delta t$"把模型的状态往前推一步。
模型和真实系统（被控对象本身）收到同样的输入 $u$，同时运行；模型里的状态随时读得到，写作 $\hat{\mathbf{x}}$，叫估计值。

真实的初始状态不知道，模型只能从猜的值出发，一开始就会错。
所以还要比较两边的输出：$y$ 是真的；$\hat{y}=C\hat{\mathbf{x}}$ 是模型算的（C5 的题 $D$ 都是 0）。
两者的差 $y-\hat{y}$ 乘增益 $L$，送回模型去调整 $\hat{\mathbf{x}}$；这里的 $L$ 是一列增益，和 C2 里开环传递函数 $L(s)$ 不是一回事：
![[C-III 观测器 3 加上 L.png]]
绿框是真实系统（plant）；紫框里是一份同样的模型（$B$、积分器、$A$、$C$），再加上红线这一路纠正。
紫框里的求和点收到三路，加起来就是 $\hat{\mathbf{x}}$ 的导数：
$$
\dot{\hat{\mathbf{x}}}=A\hat{\mathbf{x}}+Bu+L(y-\hat{y})
$$
$y-\hat{y}$ 是一个数，要加到 $n$ 个状态的导数上，所以 $L=\begin{bmatrix}l_1&l_2&\cdots&l_n\end{bmatrix}^{T}$ 是一列（右上角的 $T$ 表示把一行竖成一列）。
模型加上这一路纠正，合起来叫**观测器**（observer，也叫 estimator），就是图中的紫框。

### 误差为什么会消失

**估计误差**是 $\mathbf{e}=\mathbf{x}-\hat{\mathbf{x}}$，也是一列；这里粗体的 $\mathbf{e}$ 是估计误差，不是 C2 里的 $e=r-y$，也不是指数的底。
它的导数是 $\dot{\mathbf{e}}=\dot{\mathbf{x}}-\dot{\hat{\mathbf{x}}}$。
真实系统是 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$，观测器是 $\dot{\hat{\mathbf{x}}}=A\hat{\mathbf{x}}+Bu+L(y-\hat{y})$，两条方程相减，$Bu$ 抵消：
$$
\dot{\mathbf{e}}=A\mathbf{x}-A\hat{\mathbf{x}}-L(y-\hat{y})=A(\mathbf{x}-\hat{\mathbf{x}})-L(y-\hat{y})=A\mathbf{e}-L(y-\hat{y})
$$
输出的差是 $y-\hat{y}=C\mathbf{x}-C\hat{\mathbf{x}}=C\mathbf{e}$，代进去：
$$
\dot{\mathbf{e}}=A\mathbf{e}-LC\,\mathbf{e}=(A-LC)\,\mathbf{e}
$$
$LC$ 是一列乘一行，和 C4 的 $BK$ 一样是方阵，所以能和 $A$ 相减。
这条方程没有输入，样子和 C4 里去掉 $r$ 的 $\dot{\mathbf{x}}=(A-BK)\mathbf{x}$ 一样，$A-LC$ 顶替了 $A-BK$。
误差怎样变，照 C3 的办法算：
- 变换：$s\mathbf{E}-\mathbf{e}(0)=(A-LC)\mathbf{E}$，这里 $\mathbf{e}(0)$ 是开始时的误差。
	初始值不为零，求导变成"乘 $s$ 再减初始值"：题目 B 的 B1 用分部积分推过，$\dot{y}$ 的变换是 $sY(s)-y(0)$。
- 移项：$s\mathbf{E}-(A-LC)\mathbf{E}=\mathbf{e}(0)$；把 $s\mathbf{E}$ 写成 $sI\mathbf{E}$，提出 $\mathbf{E}$：$\left[sI-(A-LC)\right]\mathbf{E}=\mathbf{e}(0)$。
	两边左乘逆矩阵，$\mathbf{E}=\left[sI-(A-LC)\right]^{-1}\mathbf{e}(0)$，逆矩阵的分母是 $\det(sI-A+LC)$。
- 所以误差里的每一项是 $e^{pt}$（重根时还有 $t\,e^{pt}$），$p$ 是 $\det(sI-A+LC)=0$ 的根（C4：每个极点对应一项 $e^{pt}$）。

这些根叫 $A-LC$ 的特征值，也叫**观测器极点**。
它们都在左半平面（实部为负）时，每一项都衰减到零，误差就自己变成零，和输入 $u$ 无关。
所以设计观测器，就是选 $L$，让 $\det(sI-A+LC)=0$ 的根落在左半平面里想要的位置。

### 例：轨道上的小车

用一个例子算一次 $L$。
一辆 1 kg 的小车，推力是 $u$，摩擦力是速度的 0.5 倍；状态是位置 $x_1$、速度 $x_2$。
牛顿第二定律：$1\times\dot{x}_2=u-0.5x_2$；再加上 $\dot{x}_1=x_2$。
只有位置能测到，$y=x_1$。
把两个观测器极点都放在 $-5$，求 $L$：
1. 写矩阵：两条方程排成 $\dot{x}_1=0\,x_1+1\,x_2+0\,u$、$\dot{x}_2=0\,x_1-0.5x_2+1\,u$，所以 $A=\begin{bmatrix}0&1\\0&-0.5\end{bmatrix}$，$C=\begin{bmatrix}1&0\end{bmatrix}$，$L=\begin{bmatrix}l_1\\l_2\end{bmatrix}$。
2. $sI-A=\begin{bmatrix}s&-1\\0&s+0.5\end{bmatrix}$。
	$LC=\begin{bmatrix}l_1\\l_2\end{bmatrix}\begin{bmatrix}1&0\end{bmatrix}=\begin{bmatrix}l_1&0\\l_2&0\end{bmatrix}$（第 $i$ 行第 $j$ 格是 $l_i$ 乘 $C$ 的第 $j$ 个数）。
	两者相加：$sI-A+LC=\begin{bmatrix}s+l_1&-1\\l_2&s+0.5\end{bmatrix}$。
3. 行列式（左上乘右下，减去右上乘左下）：$(s+l_1)(s+0.5)-(-1)\times l_2=s^{2}+0.5s+l_1s+0.5l_1+l_2=s^{2}+(l_1+0.5)\,s+(0.5l_1+l_2)$。
4. 想要的多项式：$(s+5)^{2}=s^{2}+10s+25$。
5. 对系数：$l_1+0.5=10$，$l_1=9.5$；$0.5l_1+l_2=25$，$l_2=25-0.5\times9.5=20.25$。

用这组 $L=\begin{bmatrix}9.5\\20.25\end{bmatrix}$ 试一次：小车从 2 m 处以 1 m/s 出发，模型从零开始猜；推力 $u$ 是一段事先给定、随时间变化的力，真实小车和模型用同一个 $u$。
黑线是真值，紫色虚线是估计值；上排是位置，下排是速度；左边不加 $L$，右边加 $L$：
![[C-III 估计值追上真值.png]]
左边没有 $L$，模型自己跑，位置一直差几米，对不上；右边有 $L$，1.5 s 以内两条线就重合了。

**观测器极点放多快。**
装了观测器以后，控制器（状态反馈）用的是估计值 $\hat{\mathbf{x}}$，估计值要先准。
所以观测器极点一般比控制器的极点（C4 的 $A-BK$ 的特征值）快 5～10 倍，也就是离虚轴的距离是控制器极点的 5～10 倍；这是经验上的取法。
再快就不好了：极点越远，$L$ 越大，$y$ 里的测量噪声也乘上 $L$，估计值跟着抖。
	例如上面的小车，把两个极点放到 $-60$：$(s+60)^{2}=s^{2}+120s+3600$。
	照样对系数：$l_1+0.5=120$，$l_1=119.5$；$0.5l_1+l_2=3600$，$l_2=3600-0.5\times119.5=3540.25$，比极点放在 $-5$ 时大一百多倍。
	噪声进到估计值里有多大，按 $\hat{\mathbf{X}}=(sI-A+LC)^{-1}L\,N$（$N$ 是测量噪声的变换，由观测器的方程得到）用计算机算：
	位置读数里混进幅值 1 cm 的快速抖动，最坏时速度估计值跟着抖约 0.3 m/s；极点在 $-5$ 时只抖约 0.02 m/s。

### 可观测性

观测器只靠输出 $y$ 来纠正。
某个状态如果从来不影响 $y$，它错了也看不出来，就没有办法纠正。
例如小车只装了速度计：两辆车速度一样，一辆在 1 m 处，一辆在 5 m 处，读数完全相同，分不出位置。

所以要先问系统**可不可观测**（observability）：由一段有限时间内的输入和输出，能不能唯一地求出开始那一刻（记作 $t_0$）的状态 $\mathbf{x}(t_0)$。
能，就是可观测的。
	知道了初始状态和输入，状态方程就能推出以后每一刻的状态，所以只问初始状态。

检验的办法：未知数是 $\mathbf{x}$ 的 $n$ 个数，要 $n$ 条方程才解得出；$y$ 只给一条，就再求导，每求一次导多一条。
1. $y=C\mathbf{x}$ 是一条方程。
2. 求一次导：$\dot{y}=C\dot{\mathbf{x}}=C(A\mathbf{x}+Bu)=CA\mathbf{x}+CBu$；$u$ 是已知的，移到左边，$\mathbf{x}$ 的系数是 $CA$。
3. 再求一次导：$\ddot{y}=CA\dot{\mathbf{x}}+CB\dot{u}=CA(A\mathbf{x}+Bu)+CB\dot{u}=CA^{2}\mathbf{x}+CABu+CB\dot{u}$（$A^{2}$ 是 $A$ 乘 $A$）；$u$ 和它的导数已知，移到左边，$\mathbf{x}$ 的系数是 $CA^{2}$。
	一直求到 $CA^{n-1}$，共 $n$ 条方程，正好够 $n$ 个未知数；再往下求导得到的行，能由前面 $n$ 行各乘一个系数再相加得到，不会多出新信息（线性代数可以证明，考试直接用）。
4. 要解出 $n$ 个状态变量，这 $n$ 条方程要互相独立（没有一条能由别的几条各乘一个系数再相加得到）。
	把 $C$、$CA$、…、$CA^{n-1}$ 一行一行叠成**可观测性矩阵**，互相独立的行数叫它的秩（rank）；秩等于 $n$，叫满秩（full rank），就可观测。
	二阶时，可观测性矩阵是 $2\times2$：两行互相独立（一行不是另一行的倍数），就是它的行列式不为零；反过来，行列式是零，两行就成倍数。

用小车试：$A=\begin{bmatrix}0&1\\0&-0.5\end{bmatrix}$，一行乘矩阵，是这一行分别去乘矩阵的每一列。
- 只测位置，$C=\begin{bmatrix}1&0\end{bmatrix}$：$CA=\begin{bmatrix}1\times0+0\times0&1\times1+0\times(-0.5)\end{bmatrix}=\begin{bmatrix}0&1\end{bmatrix}$；叠起来是 $\begin{bmatrix}1&0\\0&1\end{bmatrix}$，行列式是 1，可观测。
- 只测速度，$C=\begin{bmatrix}0&1\end{bmatrix}$：$CA=\begin{bmatrix}0\times0+1\times0&0\times1+1\times(-0.5)\end{bmatrix}=\begin{bmatrix}0&-0.5\end{bmatrix}$；叠起来是 $\begin{bmatrix}0&1\\0&-0.5\end{bmatrix}$，行列式是 $0\times(-0.5)-1\times0=0$，不可观测。

可观测时，$L$ 能把 $A-LC$ 的特征值放到任意位置；这和 C4 里"能控时，$K$ 能把 $A-BK$ 的特征值放到任意位置"正好对应（线性代数可以证明，考试里直接用）。
所以要按要求设计观测器，系统必须可观测。

### 2022 卷 Q2(c)：可观测性的定义与观测器的用途（4 分）

> Define the concept of observability and explain how observers are used in the context of control system design. [4]

4 分写四条，先写可观测性，再写观测器：
1. 可观测性的定义。
	三个短语不能少：有限时间，由输入和输出，唯一求出初始状态。
	再补一句检验的办法：可观测性矩阵（$C$、$CA$、…、$CA^{n-1}$ 叠成）满秩（full rank），即秩等于状态变量的个数 $n$。
2. 为什么需要观测器：状态反馈要用每个状态，有的测不到（没有传感器、太贵、太吵）。
3. 观测器怎样工作：模型和真实系统并排运行，收到同样的 $u$；输出的差值乘 $L$ 送回来纠正；误差满足 $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$，观测器极点在左半平面时误差衰减到零。
4. 用在哪里：控制器改用估计值，$u=r-K\hat{\mathbf{x}}$；观测器极点比控制器快 5～10 倍；要能这样放极点，系统必须可观测。

整个结构可以画这张图：上面是真实系统，中间紫色是观测器，下面蓝色是用估计值的状态反馈：
![[答案 C 2022 卷 Q2c 观测器与状态反馈.png]]

> [!success] 考场答案
> - **Observability**: a system is **observable** if its **initial state** $\mathbf{x}(t_0)$ **can be determined uniquely from the input $u(t)$ and the output $y(t)$ measured over a finite time interval**.
> 	The test is that the observability matrix, with rows $C,\ CA,\ \dots,\ CA^{n-1}$, has **full rank $n$**.
> - **Why observers are needed**: state feedback $u=r-K\mathbf{x}$ needs every state, but some states **cannot be measured** (no sensor, too costly or too noisy).
> - **How an observer works**: it is a **model of the plant that runs in parallel with the plant** and receives the same input $u$; the **output error $y-\hat{y}$ is fed back through a gain $L$** to correct it:
> 	$\dot{\hat{\mathbf{x}}}=A\hat{\mathbf{x}}+Bu+L(y-\hat{y})$, so the error $\mathbf{e}=\mathbf{x}-\hat{\mathbf{x}}$ obeys $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$ and **decays to zero** when $L$ places the eigenvalues of $A-LC$ in the left half-plane.
> - **Use in design**: the controller uses the **estimated states**, $u=r-K\hat{\mathbf{x}}$; the observer poles are placed about **5–10 times faster** than the controller poles, which is possible only if the plant is **observable**.

### Tutorial C Q1(b)：状态空间方法怎样用于控制系统设计

> (b) How can state-space methods be used for control system design? [6]

6 分写六条，次序就是一次设计从头到尾的次序：
1. **建模**：由物理方程或传递函数写出 $A$、$B$、$C$、$D$。
	状态方程直接是时间的微分方程，不用变换到 $s$，所以叫时域模型（time-domain model），内部的状态也看得见。
	$u$、$y$ 还可以各是一列，也就是几个输入、几个输出（multiple-input multiple-output，MIMO），这时 $B$、$C$、$D$ 也变成多列、多行的矩阵。
	传递函数一次只描述一个输入到一个输出。本篇的计算题都是一个输入、一个输出；2024 卷 Q3(c) 的电动车有车速、功率两个输出，只问思路。
2. **分析**：$A$ 的特征值（$\det(sI-A)=0$ 的根，C3、C4）就是对象的极点，都在左半平面才稳定；再查能控（输入能把每个状态变量推到想要的值）、可观测（由输入和输出能求出初始状态）。
3. **把要求换成极点**：由超调、调节时间定出想要的闭环极点（C4）。
4. **设计状态反馈 $K$**：$u=r-K\mathbf{x}$，系统矩阵（system matrix，就是状态矩阵 $A$）变成 $A-BK$，对系数求出 $K$，所有极点都能放到想要的位置。
5. **加观测器**：有测不到的状态，就用观测器由 $u$、$y$ 估计，极点比控制器快 5～10 倍，控制器改用 $u=r-K\hat{\mathbf{x}}$。
6. **仿真，再调整**：在计算机上算出响应，看三样：
	- 响应满不满足要求。
	- 稳态误差（steady-state error）：输出最后停住的值和设定值的差。
		$u=r-K\mathbf{x}$ 代进 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$，得 $\dot{\mathbf{x}}=(A-BK)\mathbf{x}+Br$；$r$ 不变、闭环稳定时会停稳，$\dot{\mathbf{x}}=0$，即 $(A-BK)\mathbf{x}=-Br$；解出 $\mathbf{x}$，再算 $y=C\mathbf{x}$，$y$ 是 $r$ 的某个倍数，一般不是 1，差就是稳态误差。
		这个倍数就是闭环传递函数在 $s=0$ 的值：Tutorial C Q1(a) 那道是 $8\div1831.4\approx0.0044$，无人机降落那道是 $100\div413.1\approx0.24$，都差得很远。
		最简单的补法是把 $r$ 先乘一个系数再送进去，系数取这个倍数的倒数；可对象的参数一变，这个系数就不准。
		更可靠的是在控制器里加积分作用（integral action）：把误差 $r-y$ 积起来，作为一个新的状态送回去；误差不为零，积分器的输出就一直变，直到误差为零才停。
	- 控制量（control effort）：$u$ 有多大；电机给不出无限大的力，$u$ 越大也越费电。
	不满足，就回去调整极点。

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

题目没有给数据，只问思路。
5 分写五步，按一次设计的次序，每一步都落到电动车上。
和 Tutorial C Q1(b) 那六条比：开头多一步"选状态"，"把要求换成极点"并进第 4 步，"加观测器"和"仿真"并成第 5 步。
1. **选状态、输入、输出。**
	状态取车速 $v$、电机电流 $i$、电池电量 $q$（state of charge，电池里还剩多少电）。
	输入 $u$ 是控制器送给电机驱动器的命令，驱动器照它给电机加电压；不计驱动器自己的动态，电机电压就等于 $u$。
	$u$ 正的是驱动；负的是再生制动（regenerative braking），电机反过来发电给电池充电。
	输出取车速 $v$ 和能耗：能耗用电池输出的功率 $P$ 衡量，$P$ = 电池电压 × 电流，电池电压和电流都有传感器，相乘就是 $P$。
	驱动器把电池的电压变成电机电压 $u$；忽略它的损耗，两边功率相等：$V_b\,i_b=u\,i$（$V_b$、$i_b$ 是电池的电压、电流）。
	所以电池电流 $i_b=\dfrac{u\,i}{V_b}$，一般不等于电机电流 $i$；电池功率 $P=V_b\,i_b=u\,i$。
	电量 $q$ 是还剩多少电，功率 $P$ 是每秒用掉多少能量，两者不是一回事。
	一个模型有几个输出，正是状态空间适合这道题的原因。
2. **建模。**
	- 车身用牛顿第二定律：电机的推力和电流成正比（$k_t\,i$），推力减去风阻、坡道的阻力，等于质量乘加速度，$m\dot{v}=k_t\,i-F_{\text{风阻}}-F_{\text{坡道}}$。
	- 电机写电路方程：电压 = 电感上的压降 $L_m\dfrac{\mathrm{d}i}{\mathrm{d}t}$ + 电阻上的压降 $R\,i$ + 反电动势 $k_e v$。
		反电动势是电机转动时自己产生的反向电压，转得越快越大；模型里取它和转速成正比，转速又和车速成正比，所以写成 $k_e v$。
		方程里有 $\dfrac{\mathrm{d}i}{\mathrm{d}t}$：要知道电流以后怎样变，得先知道此刻的电流，所以电流是一个状态。
	- 电池写放电方程：电量减少的快慢等于电池电流，$\dot{q}=-i_b=-\dfrac{u\,i}{V_b}$（这里 $q$ 按电荷量算；换成百分比只差一个比例系数）；电池电压 $V_b$ 随电量变，电量越少，电压越低。
	- 状态方程、输出方程的右边只能是状态和输入的一次式（线性）；风阻（在状态方程里）和车速的平方成正比，$\dot{q}$ 里有 $u$ 乘 $i$，$P=u\,i$（在输出方程里）也是乘积，都不是一次式。
		所以在平时的工作点（平时的车速、电流、电量）附近把它们**线性化**（linearise）：用切线代替曲线（两个变量时是切平面），状态、输入、输出都改成离工作点的偏差（题目 B 的 B4）。
	- 最后写成 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$，$y=C\mathbf{x}+Du$；这里 $y$ 是车速、功率两个输出排成的一列，$C$ 有两行；坡道阻力是扰动，另外写成一项加在状态方程里。
3. **查能控、可观测。**
	能控：输入能把每个状态变量推到想要的值。
	可观测：由测得的车速、功率和输入，能唯一求出所有状态。
	电量 $q$ 不影响车速和电流，只影响电池电压；输出里有功率 $P$（含电池电压），$q$ 才看得出来。要是只测车速和电流，就估计不出电量。
4. **设计 $K$。** 这一步是关键，因为两个目标互相冲突：车速跟得越紧，电流越大，越耗电。
5. **补观测器，仿真，调整。**
	电量没有传感器能直接测，用观测器由 $u$、$v$、$P$ 估计；控制器用估计值，$u=r-K\hat{\mathbf{x}}$。
	用一段有上坡、有风的行驶过程仿真，看电流有没有超过电机允许的最大值、电池功率有没有超过电池能给的最大值，再调整。

第 4 步的两个目标怎样兼顾？
常用的办法是 **LQR**（linear quadratic regulator，线性二次型调节器），它是最优控制（optimal control）里最常用的一种：把要压小的几样东西按权重加成一个总代价，由计算机求出让总代价最小的 $K$。
考场答案里的总代价是：
$$
J=\int\left[w_1(v-v_{ref})^{2}+w_2\,i^{2}+\rho\,u^{2}\right]dt
$$
- $v_{ref}$ 是设定的车速，$v-v_{ref}$ 是车速误差；电流 $i$、驱动命令 $u$ 越大，越耗电。
- 取平方，正负偏差都算成正的代价，偏得越多罚得越重；对时间积分，是把整段行驶的代价加起来。
- $w_1$ 是车速误差的权重，$w_2$、$\rho$ 是耗电的两个权重（分别对电流和驱动命令）。
	看重车速，就加大 $w_1$；看重省电，就加大 $w_2$ 或 $\rho$。

不写 LQR 也可以，第 4 步改写成极点配置：极点越快（离虚轴越远），想要的多项式系数 $d_i$ 越大，增益 $k_{i+1}=d_i-a_i$（C4）也越大。
	把各个极点取负，$d_i$ 就是这些数相加、两两相乘再相加、三个相乘（三阶时）得到的；极点离虚轴越远，这些数越大。
增益大，同样大的状态偏差下 $u$ 越大，电流越大，越耗电；所以选刚好满足车速要求的极点。

结构画出来是这样：
![[答案 C 2024 卷 Q3c 电动车控制结构.png]]
- 绿框是车身、电机、电池合成的被控对象，状态是 $v$、$i$、$q$；橙框 motor drive 是电机驱动器，照控制器送来的命令 $u$ 给电机加电压。
- 红箭头是坡道和风，属于扰动：从外面闯进来、没人想要的输入。
- 右边两个输出是测得的车速 speed 和能耗 energy use（电池功率 $P$）。
- 紫框是观测器，由 $u$ 和这两个输出估计 $v$、$i$、$q$（车速虽然测得到，观测器也一起给出它的估计值，$K$ 直接用三个估计值）；蓝框 $K$ 用估计值算出 $K\hat{\mathbf{x}}$，从设定车速里减掉。

> [!success] 考场答案
> 1. **Define the states, input and outputs.**
> 	States: vehicle **speed** $v$, motor **current** $i$ and battery **state of charge** $q$; input $u$: the **motor drive command** (driving or regenerative braking); outputs: the **speed** and the **energy use** (battery power $P$ = battery voltage × current).
> 	One model with **several outputs** is why state space suits this problem.
> 2. **Build the model**: Newton's second law for the vehicle ($m\dot{v}=k_ti-F_{\text{drag}}-F_{\text{slope}}$), the motor circuit equation ($u=L_m\,\mathrm{d}i/\mathrm{d}t+Ri+k_ev$) and the battery discharge equation ($\dot{q}=-i_b$, where the battery current is $i_b=ui/V_b$ if the drive losses are ignored, and the battery voltage $V_b$ depends on $q$); **linearise** the drag and the power about the cruising point, and write $\dot{\mathbf{x}}=A\mathbf{x}+Bu$, $y=C\mathbf{x}+Du$.
> 3. **Check controllability and observability**: the input must be able to drive every state, and every state must be found from the measurements; $q$ affects the measured power through the battery voltage, so it can be estimated.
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

要求的是观测器增益 $L$。
求 $L$ 和 C4 求 $K$ 是同一套办法：写出含 $L$ 的特征多项式，和想要的对系数。
C4 先写相变量形，是为了让 $K$ 的每个数各管特征多项式的一个系数。
求 $L$ 时，要让 $L$ 的每个数各管一个系数，就先写成另一种标准形。
	相变量形里，$LC$ 改的那几格不全在放系数的那一行，一个 $l$ 会同时进好几个系数，搅在一起。
	下面的能观标准形里 $C=\begin{bmatrix}1&0&0\end{bmatrix}$，$LC$ 只改 $A$ 的第一列，而第一列正是放特征多项式系数的那一列，所以每个 $l$ 正好加在一个系数上。

**第 1 步，写成能观标准形**（observer canonical form，"能观"就是可观测）。
能观标准形是 C2 能控标准形的转置（行变成列）：$A$ 转置，$B$ 和 $C$ 互换并转置。
转置不改变传递函数：$C(sI-A)^{-1}B$ 是一个数，一个数转置还是它自己，转置以后正好是新的 $C$、$A$、$B$ 按同样的公式相乘。
所以照能控标准形的规则转过来填：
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
观测器极点是 $\det(sI-A+LC)=0$ 的根（"误差为什么会消失"那一小节）。
$L=\begin{bmatrix}l_1\\l_2\\l_3\end{bmatrix}$。
$LC$ 是一列乘一行，$C$ 只有第一个数是 1，所以 $LC$ 只有第一列不是零，正好和 $A$ 第一列的分母系数加在一起：
$$
A-LC=\begin{bmatrix}-8&1&0\\-17&0&1\\-10&0&0\end{bmatrix}-\begin{bmatrix}l_1&0&0\\l_2&0&0\\l_3&0&0\end{bmatrix}=\begin{bmatrix}-(8+l_1)&1&0\\-(17+l_2)&0&1\\-(10+l_3)&0&0\end{bmatrix}
$$
$sI-(A-LC)=\begin{bmatrix}s+8+l_1&-1&0\\17+l_2&s&-1\\10+l_3&0&s\end{bmatrix}$，沿第一行求行列式（每个元素乘划掉它所在行、列剩下的 $2\times2$ 行列式，符号依次 $+$、$-$、$+$）：
- 第 1 个元素 $s+8+l_1$，剩下 $s\cdot s-(-1)\times0=s^{2}$。
- 第 2 个元素 $-1$，剩下 $(17+l_2)s-(-1)(10+l_3)=(17+l_2)s+(10+l_3)$；$-1$ 再乘符号 $-$ 得 $+1$。
- 第 3 个元素是 0。

加起来：$(s+8+l_1)s^{2}+(17+l_2)s+(10+l_3)=s^{3}+(8+l_1)s^{2}+(17+l_2)s+(10+l_3)$。
$A-LC$ 的第一列变号，正好是特征多项式从 $s^{2}$ 项往下的系数。

**第 3 步，定观测器的极点。**
控制回路的特征方程 $s^{2}+2s+5=0$，根是 $\dfrac{-2\pm\sqrt{4-20}}{2}=\dfrac{-2\pm\sqrt{-16}}{2}=\dfrac{-2\pm j4}{2}=-1\pm j2$，这就是控制器的主导极点。
快 10 倍：实部、虚部都乘 10，得 $-10\pm j20$。
	这样每个极点沿着它和原点的连线拉远 10 倍：离虚轴的距离是 10 倍，连线的角度不变。
	极点 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$ 到原点的距离是 $\sqrt{(\zeta\omega_n)^{2}+\omega_n^{2}(1-\zeta^{2})}=\sqrt{\omega_n^{2}\zeta^{2}+\omega_n^{2}-\omega_n^{2}\zeta^{2}}=\omega_n$。
	它和负实轴的夹角 $\theta$ 满足 $\cos\theta=\dfrac{\zeta\omega_n}{\omega_n}=\zeta$；角度不变，阻尼比 $\zeta$ 就不变，只是 $\omega_n$ 变成 10 倍。
$s=-10\pm j20$ 时 $s+10=\pm j20$，$(s+10)^{2}=(\pm j20)^{2}=-400$，即 $(s+10)^{2}+400=0$。
所以这一对的因子是 $(s+10)^{2}+400=s^{2}+20s+100+400=s^{2}+20s+500$。
	只把系数 2 和 5 各乘 10，写成 $s^{2}+20s+50$，是常见的错。
	两个极点 $p_1$、$p_2$ 的因子乘开：$(s-p_1)(s-p_2)=s^{2}-(p_1+p_2)s+p_1p_2$。
	一次项是两个极点相加再变号：$(-10+j20)+(-10-j20)=-20$，虚部抵消，变号得 20，是原来 2 的 10 倍。
	常数项是两个极点相乘：$(-10+j20)(-10-j20)=(-10)^{2}-(j20)^{2}=100+400=500$，是原来 5 的 100 倍。

第三个极点：题目要求取主导极点实部的 10 倍；这里的主导极点是观测器的这一对 $-10\pm j20$，所以是 $10\times(-10)=-100$。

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

次序和 $K$ 相反：$l_1$ 配 $s^{2}$ 项，$l_3$ 配常数项（C4 的 $K$ 是 $k_1$ 配常数项）。

**核对**：把 $l_1$、$l_2$、$l_3$ 填回第 2 步的 $s^{3}+(8+l_1)s^{2}+(17+l_2)s+(10+l_3)$，特征多项式是 $s^{3}+120s^{2}+2500s+50000$。
代入 $s=-100$：$-1000000+120\times10000-2500\times100+50000=-1000000+1200000-250000+50000=0$，$-100$ 确实是根。
再除掉 $(s+100)$，剩下 $s^{2}+20s+500$，根是 $-10\pm j20$，三个极点都对上。

把控制器的极点和观测器的极点画在一起，看观测器快了多少：
![[答案 C 无人机导航 观测器极点.png]]
蓝叉是控制器的主导极点 $-1\pm j2$，紫叉是观测器的极点 $-10\pm j20$ 和 $-100$，离虚轴都远得多。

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

### 两张图各画什么

这一节的 $K$ 是回路里的一个可调增益，只是一个数，就是 C4 开头只反馈输出时的那个 $k$，不是状态反馈的那一行 $K$。
回路是这样的：误差 $E$ 经过增益 $K$ 和方框 $G(s)$ 得到输出 $Y$，$Y$ 经过反馈通道的方框 $H(s)$ 送回求和点，从设定值 $R$ 里减掉。
这一节的 $G(s)$ 只是回路里的一个方框，$E$ 是求和点出来的信号 $R-HY$。

两种方法都想知道：增益 $K$ 调大，闭环会不会失去稳定。
- **开环传递函数**：把回路在求和点处剪断，沿回路走一圈，经过的方框全部相乘，是 $KG(s)H(s)$。
	单位反馈时 $H=1$，它就是 C2 里"从误差走到输出"的开环传递函数 $L(s)$。
- **闭环传递函数**：$Y=KG\,E$，$E=R-HY$，代进去 $Y=KG(R-HY)$，移项得 $Y(1+KGH)=KG\,R$，所以 $\dfrac{Y}{R}=\dfrac{KG}{1+KGH}$（A-II 5.1 的负反馈规则）。
- 闭环极点是闭环传递函数分母等于零的 $s$。
	把 $KGH$ 写成 $\dfrac{N}{M}$（分子、分母都是 $s$ 的多项式），分子、分母同乘 $M$，闭环的分母变成 $M+N=M\,(1+KGH)$；所以闭环极点就是让 $1+KGH=0$ 的 $s$，即 $KGH=-1$。
	$1+KGH=0$ 叫特征方程，和 C4 的 $\det(sI-A+BK)=0$ 说的是同一件事：都是闭环传递函数的分母等于零。
- C4 说过，极点都在左半平面才稳定，所以虚轴是稳定的边界：闭环极点正好在虚轴上，叫临界稳定，再往右就不稳定。

下图的例子是 $KG(s)H(s)=\dfrac{K}{(s+1)^{4}}$；开环传递函数分母等于零的 $s$ 叫开环极点，这里分母在 $-1$ 有四重根，所以四个开环极点都在 $-1$：
![[答案 C Tutorial C Q2d 根轨迹与 Nyquist 图.png]]
- **根轨迹**（root locus，左图）：画闭环极点随 $K$ 走过的路线，彩色的点是 $K=2$、$4$、$8$ 时的位置。
	闭环极点满足 $1+\dfrac{K}{(s+1)^{4}}=0$，两边乘 $(s+1)^{4}$、移项，得 $(s+1)^{4}=-K$。
	所以 $s+1$ 是 $-K$ 的四个四次方根：$-K$ 的大小是 $K$、角度是 $180^{\circ}$，四次方根的大小都是 $K^{1/4}$，角度是 $\dfrac{180^{\circ}+360^{\circ}\times\text{整数}}{4}$，即 $45^{\circ}$、$135^{\circ}$、$-45^{\circ}$、$-135^{\circ}$。
	所以四个极点从 $-1$ 出发，沿四条 $45^{\circ}$ 的斜线往外走，就是图上的两条交叉直线。
- **Nyquist 图**（右图）：把 $s=j\omega$ 代进开环传递函数，$\omega$ 从 0 增大到无穷，算出来的复数连成一条曲线（实线）。
	虚线是 $\omega$ 取负数的那一半，和实线关于实轴对称；两段合起来是一条闭合曲线，才谈得上"圈住"某个点。

闭环极点在虚轴上的 $K$ 可以算出来：令 $s=j\omega$，$KGH=-1$ 要求幅值是 1、角度是 $\pm180^{\circ}$。
1. 角度：分母 $(j\omega+1)^{4}$ 的角度是 $4\arctan\omega$，$KGH$ 的角度是它的相反数 $-4\arctan\omega$，要等于 $-180^{\circ}$，所以 $\arctan\omega=45^{\circ}$，$\omega=1$ rad/s。
	$-4\arctan\omega$ 也可以等于 $-540^{\circ}$ 吗？$\omega>0$ 时 $\arctan\omega<90^{\circ}$，$4\arctan\omega<360^{\circ}$，所以 $4\arctan\omega$ 只能是 $180^{\circ}$，不可能是 $540^{\circ}$。
2. 幅值：$\omega=1$ 时 $\lvert j+1\rvert^{4}=(\sqrt{2})^{4}=4$，$\dfrac{K}{4}=1$，所以 $K=4$。

所以 $K=4$ 时，根轨迹碰到虚轴（左图橙点在 $\pm j$ 上）；$0<K<4$ 时闭环稳定。
用斜线核对：$K=4$ 时 $K^{1/4}=\sqrt{2}$，往 $45^{\circ}$ 方向走 $\sqrt{2}$，$s=-1+\sqrt{2}(\cos45^{\circ}+j\sin45^{\circ})=-1+\sqrt{2}\left(\dfrac{\sqrt{2}}{2}+j\dfrac{\sqrt{2}}{2}\right)=-1+1+j=j$，正好在虚轴上。

开环极点都在左半平面时（这个例子就是），Nyquist 图这样判断稳不稳：
![[答案 C Tutorial C Q2d 根轨迹与 Nyquist 图.png]]
- 右图的曲线没有把 $-1$ 圈在里面，闭环稳定，图中 $K=2$ 是这样。
- 曲线正好穿过 $-1$，到了稳定的边界，这里也是 $K=4$。
- 曲线把 $-1$ 圈在里面，闭环不稳定，图中 $K=8$ 是这样。

这条规则叫 Nyquist 判据（Nyquist criterion），来自复变函数里的辐角原理，课程只要求会用，不要求推导。
它和根轨迹的结论对得上：曲线穿过 $-1$，说明有一个 $s=j\omega$ 满足 $KGH=-1$，也就是闭环极点正好在虚轴上。
上面算出两件事都发生在 $K=4$、$\omega=1$ rad/s。

### Tutorial C Q2(d)：根轨迹与 Nyquist 判据的相同点

> (d) Explain briefly the similarities between the Root locus technique and Nyquist criterion. [4]

4 分写四条：
- 都从开环传递函数 $KGH$ 出发，判断闭环稳不稳定，不用把闭环的特征多项式分解。
- 都用同一个特征方程 $1+KGH=0$，即 $KGH=-1$：幅值是 1，角度是 $180^{\circ}$ 的奇数倍，写成 $180^{\circ}(2n+1)$（$n$ 是整数，和状态的个数无关）。
- 都是作图的办法，看增益 $K$ 的影响，能给出稳定的范围。
	上面 $\dfrac{K}{(s+1)^{4}}$ 的例子里，根轨迹在 $K=4$、$\omega=1$ rad/s 穿过虚轴，Nyquist 图也在同样的 $K$、$\omega$ 穿过 $-1$；$K>0$ 时，稳定的范围是 $0<K<4$。
- 都能看出离不稳定还有多远，叫相对稳定性（relative stability），所以都用来选 $K$，或者设计补偿器（compensator，加进回路里改善性能的环节，例如 PD 控制器）。
	根轨迹看极点离虚轴多远。
	Nyquist 图看曲线离 $-1$ 多远，量出来就是两个裕度。
	增益裕度（gain margin）：增益再放大几倍，曲线就穿过 $-1$；例如 $K=2$ 时还能放大 $4\div2=2$ 倍。
	相位裕度（phase margin）：曲线在幅值为 1 的地方，角度离 $-180^{\circ}$ 还差多少。

> [!success] 考场答案
> - **Same information**: both use the **open-loop transfer function** $KG(s)H(s)$ to find the **stability of the closed loop**, without factorising the closed-loop characteristic polynomial.
> - **Same equation**: both are based on the **characteristic equation** $1+KG(s)H(s)=0$, i.e. $KG(s)H(s)=-1$: **magnitude 1 and angle $180^{\circ}(2n+1)$**, with $n$ an integer.
> - **Same use**: both are **graphical methods** that show the **effect of the gain $K$** and give the **range of $K$ for stability**.
> 	The root locus **crosses the imaginary axis** at the same $K$ and $\omega$ for which the Nyquist plot **passes through the point $-1$**; e.g. $K=4$, $\omega=1$ rad/s for $KG(s)H(s)=\dfrac{K}{(s+1)^{4}}$.
> - **Relative stability**: both show **how close the system is to instability** (distance of the poles from the imaginary axis; distance of the Nyquist plot from $-1$, i.e. gain and phase margins), so both are used to **choose $K$ or design a compensator**.

> 讲义里的详细版：[[A-III 增益、根轨迹与系统特性#4.3 穿过虚轴：临界增益与振荡频率|穿过虚轴：临界增益与振荡频率]]。
