---
status: 已完成
---

# 题目 C 状态空间

> [!info] 这一篇讲什么
> 状态空间是描述系统的另一种办法：把系统内部的量也写进方程，再用矩阵表示。
> 考题主要有两样，写状态方程，由状态方程求传递函数。
> 每一类题先把用到的知识讲清楚，再一步步做出来，不看讲义也能做题。
> 绿色框里是英文考场答案，加粗的短语是得分要点。
> 四份卷里这些题合计 67 分。
> 题型按做题的先后排。

## 题目一览

| 题型 | 考过的题 | 共几分 |
| --- | --- | --- |
| C1 写状态方程 | 2023 卷 Q3(b) 5 分；2024 卷 Q3(a) 7 分；2025 卷 Q3(a) 5 分、Q3(b)(i) 5 分 | 22 |
| C2 标准形与信号流图 | 2022 卷 Q2(b)(i) 5 分、(ii) 3 分、(iii) 3 分；Tutorial C Q2(a)(b)(c) | 11 |
| C3 由状态空间求传递函数 | 2023 卷 Q3(c) 7 分；2024 卷 Q3(b) 8 分；2025 卷 Q3(b)(ii) 5 分 | 20 |
| C4 极点配置与状态反馈 | 2022 卷 Q2(a) 5 分；Tutorial C Q1(a)(i)–(iv)；课件例题无人机降落 | 5 |
| C5 观测器与状态空间设计思路 | 2022 卷 Q2(c) 4 分；2024 卷 Q3(c) 5 分；Tutorial C Q1(b)；课件例题无人机导航 | 9 |
| C6 根轨迹与 Nyquist 判据 | Tutorial C Q2(d) | 0 |

同一道大题里归到别的部分的小问：2023 卷 Q3(a) 画受力图在 [[题目 B 物理系统建模]]，2023 卷 Q3(d) 设计建议和 2025 卷 Q3(b)(iii) 稳定性在 [[题目 A 反馈与稳定性]]。

## C1 写状态方程

三份卷考过 4 问，共 22 分：一问从运动方程写，三问从方框图写。

### 状态是什么

一个质量块，知道它现在在哪里、走得多快，再知道接下来怎样推它，以后的运动就全都算得出来。
以前是怎样走到这里的，不用知道。

这样一组数叫系统的**状态**（state），其中的每一个叫**状态变量**（state variable）。
把它们竖着排成一列，记作 $\mathbf{x}$。

系统写成两条式子：
$$
\underbrace{\dot{\mathbf{x}}=A\mathbf{x}+Bu}_{\text{状态方程}},\qquad\underbrace{y=C\mathbf{x}+Du}_{\text{输出方程}}
$$
- **状态方程**（state equation）：每个状态变化得多快。
	左边是状态的导数，右边只有状态和输入。
- **输出方程**（output equation）：输出怎样由状态和输入算出来。

画成图，四个矩阵各管一条路：
![[C-I 状态空间结构图.png]]
- $A$（蓝）：状态影响自己接下来的变化。
- $B$（橙）：输入推动状态。
- $C$（绿）：状态变成输出。
- $D$（紫）：输入直接到输出。
	多数系统没有这条路，$D=0$，但答案里也要写出来。

### 2023 卷 Q3(b)：质量-弹簧-阻尼系统，由运动方程写状态方程（5 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (b) Write down the state equations and the output equation of the system. [5]

![[答案 C 2023 卷 Q3b 受力与状态.png]]
先写运动方程，这是 (a) 问的结果。
取向下为正：外力 $u$ 往下推，弹簧往上拉 $ky$，阻尼往上顶 $b\dot{y}$，合力等于质量乘加速度：
$$
m\ddot{y}=u-ky-b\dot{y}
$$
接着做四步。

**第 1 步，选状态。** 每个质量取两个，位移和速度：$x_1=y$，$x_2=\dot{y}$。

**第 2 步，写每个状态的导数。**
- 位移的导数就是速度：$\dot{x}_1=\dot{y}=x_2$。
	这一条没有任何参数，最容易漏写。它就是 $A$ 的第一行。
- 速度的导数是加速度 $\ddot{y}$，由运动方程得到。
	两边除以 $m$：
	$\ddot{y}=-\dfrac{k}{m}y-\dfrac{b}{m}\dot{y}+\dfrac{1}{m}u$。
	再把 $y$ 写成 $x_1$，$\dot{y}$ 写成 $x_2$：$\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$。

**第 3 步，写输出。** 输出是位移，$y=x_1$。

**第 4 步，填矩阵。** 第几条方程就填第几行，$x_1$ 的系数放第一列，$x_2$ 的系数放第二列，没有出现的填 0：
- $\dot{x}_1=0\,x_1+1\,x_2+0\,u$，所以 $A$ 的第一行是 $0,\ 1$，$B$ 的第一格是 0。
- $\dot{x}_2$ 的系数填进第二行。
- $y=1\,x_1+0\,x_2$，所以 $C=\begin{bmatrix}1&0\end{bmatrix}$，$D=0$。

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

其余三问都从方框图出发，图上有三种方框。

**增益**（方框里只有一个系数，例如 $\dfrac{b}{m}$、$k$）：信号经过它，就乘上这个系数。
它不产生状态。

**积分器**（画成 $\int$ 或 $\dfrac{1}{s}$）：输出是一个状态，它的导数就是进入方框的信号。

**一阶方框** $\dfrac{K}{s+a}$：输出 $x$ 也是一个状态。
把进入方框的信号记作 $v$，下图的三种画法是同一个方框：
![[C-II 一阶方框拆开.png]]
中间的画法把方框拆开了，里面有一个积分器，$x$ 就是积分器的输出。
右边的画法用小圆圈代表信号，意思相同。

写成式子是 $X=\dfrac{K}{s+a}V$。
两边乘 $s+a$，得 $sX+aX=KV$。
$sX$ 就是 $\dot{x}$，移项得：
$$
\dot{x}=-a\,x+K\,v
$$
记成一句话：**状态的导数，等于 $-a$ 乘自己，加上 $K$ 乘进来的信号。**

进来的信号来自求和点时，每一路都带着正负号写进去。

### 2024 卷 Q3(a)：由方框图写状态方程和输出方程（7 分）

> A block diagram of a mechanical system is shown in Figure 3.
> (a) Starting from the block diagram shown in Figure 3, obtain the state equation and output equation for the system. [7]

卷面上的 Figure 3：
![[真题 2024 卷 Figure 3.png]]

图上有两个积分器，所以有两个状态，名字已经标好。
每次只看一个积分器：
![[答案 C 2024 卷 Q3a 逐个积分器写方程.png|520]]
蓝色是正在写的积分器，橙色是送进它的信号。

1. 右边的积分器：进来的是 $x_2$，出来的是 $x_1$，所以 $\dot{x}_1=x_2$。
2. 左边的积分器：出来的是 $x_2$，进来的是上面那个圆圈的输出。
	先写下面的圆圈，两路都是加号：$\dfrac{b}{m}x_2+\dfrac{k}{m}x_1$。
	再写上面的圆圈，$u$ 经过 $\dfrac{1}{m}$ 带加号，下面送上来的带减号：$\dot{x}_2=\dfrac{1}{m}u-\left(\dfrac{b}{m}x_2+\dfrac{k}{m}x_1\right)$。
	带着括号减进去，两项的符号就不会写错。
3. 输出：$y=x_1$。

写完会发现，这张图画的就是上一题的质量-弹簧-阻尼系统，四个矩阵一模一样。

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

三个方框，三个状态，逐个写：
![[答案 C 2025 卷 Q3a 逐个方框写方程.png]]

| 方框 | 进来的信号 | $-a$ 与 $K$ | 方程 |
| --- | --- | --- | --- |
| $\dfrac{1}{s+3}$，输出 $x_1$ | $u-x_3$ | $-3$，$1$ | $\dot{x}_1=-3x_1+u-x_3$ |
| $\dfrac{0.5}{s}$，输出 $x_2$ | $x_1$ | $0$，$0.5$ | $\dot{x}_2=0.5x_1$ |
| $\dfrac{1}{s-2}$，输出 $x_3$ | $x_1+x_2$ | $+2$，$1$ | $\dot{x}_3=2x_3+x_1+x_2$ |

第三行最容易错。
分母是 $s-2$，也就是 $a=-2$，所以 $-a=+2$，写成 $-2x_3$ 就错了。

输出的圆圈收到两路，都是加号：$y=x_2+x_3$。

最后填矩阵。
先把每条方程按 $x_1,x_2,x_3$ 的次序排好，没有的填 0，例如 $\dot{x}_1=-3x_1+0\,x_2-1\,x_3+1\,u$，就是 $A$ 的第一行 $-3,\ 0,\ -1$ 和 $B$ 的第一格 1。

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

按原卷 Figure 3b 重画的方框图，$k$ 是可调增益：
![[答案 C 2025 卷 Figure 3b 重画.png|520]]

两个方框，两个状态：
- $\dfrac{1}{s+3}$，进来的是 $u-x_2$：$\dot{x}_1=-3x_1+u-x_2$。
- $\dfrac{1}{s-2}$，进来的是 $x_1$：$\dot{x}_2=2x_2+x_1$。
- 输出收到两路，$x_1$ 直接到，$x_2$ 经过增益 $k$ 到：$y=x_1+k\,x_2=x_1+2x_2$。

第 4 格把三条方程的系数排成表，四块灰底就是四个矩阵：
![[答案 C 2025 卷 Q3b 逐个方框写方程.png]]
有两个 2，来源不同：$A$ 里的 2 来自方框 $\dfrac{1}{s-2}$，$C$ 里的 2 是增益 $k$。

> [!success] 考场答案
> - **States**: $x_1$ is the **output of $\dfrac{1}{s+3}$** and $x_2$ is the **output of $\dfrac{1}{s-2}$**, as marked in the figure.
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

2022 卷一道大题考了 3 问，共 11 分：把能控标准形改写成相变量形，写出方程，画信号流图。

### 同一个系统，两种规整的写法

状态变量是人选的。
选法不同，$A$、$B$、$C$ 就不同，传递函数却一样。
有两种选法特别规整，数字直接从传递函数抄来。

拿 $\dfrac{Y}{U}=\dfrac{3s^{2}+5s+24}{s^{3}+7s^{2}+14s+8}$ 来做。
先拆成两级，分母在前，分子在后，中间的信号叫 $X_1$：
![[C-I 拆成两级.png]]

**分母那一级**：$(s^{3}+7s^{2}+14s+8)X_1=U$。
乘 $s$ 就是求导，写回来是 $\dddot{x}_1+7\ddot{x}_1+14\dot{x}_1+8x_1=u$。
取 $x_2=\dot{x}_1$，$x_3=\ddot{x}_1$，那么 $\dddot{x}_1$ 就是 $\dot{x}_3$，其余几项移到右边：$\dot{x}_3=-8x_1-14x_2-7x_3+u$。
移项的时候，分母的系数全部变了号。

**分子那一级**：$Y=(3s^{2}+5s+24)X_1$，写回来是 $y=24x_1+5x_2+3x_3$。
分子的系数不用移项，不变号。

画出来是三个积分器串成一排，蓝色的反馈来自分母，绿色的输出来自分子：
![[C-I 积分链 多项式分子.png]]

写成矩阵，叫**相变量形**（phase-variable form）：
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-8&-14&-7\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}24&5&3\end{bmatrix},\quad D=0
$$
**规则：分母的系数从常数项抄起、全部变号，填 $A$ 的最后一行；分子的系数从常数项抄起、不变号，填 $C$。**
分子缺哪一次，$C$ 的那一格就填 0。
分母最高次的系数不是 1 时，先把分子、分母同除以它。

三个积分器的那张图里，最右边的状态是 $x_1$，往左依次是 $x_2$、$x_3$。
把编号反过来，最左边的叫 $x_1$，最右边的叫 $x_3$，就得到**能控标准形**（controller canonical form）：
$$
A=\begin{bmatrix}-7&-14&-8\\1&0&0\\0&1&0\end{bmatrix},\quad B=\begin{bmatrix}1\\0\\0\end{bmatrix},\quad C=\begin{bmatrix}3&5&24\end{bmatrix},\quad D=0
$$
分母的系数跑到了 $A$ 的第一行，分子的系数还在 $C$ 里，都从高次抄起。

认的时候只看一眼：系数在最后一行，是相变量形；在第一行，是能控标准形。

### 信号流图怎样读，怎样画

**信号流图**（signal-flow graph）只有两样东西：
- **节点**（node）：小圆圈，代表一个信号。
- **支路**（branch）：带箭头的线，旁边写着增益，意思是起点的信号乘增益，送到终点。

![[C-II 节点的规则.png|560]]
一个节点的值，等于所有指向它的支路送来的量相加：$V=4\times2-5\times1+2\times3=9$。
从它出去的支路不影响它自己，每一条都拿到同一个 9，再乘自己的增益：$27$ 和 $-18$。

所以一条方程对应一个节点：方程右边有几项，这个节点就收到几条支路。

### 2022 卷 Q2(b)：能控标准形改写成相变量形，写方程，画信号流图（11 分）

> (b) A system can be represented in controller canonical form as shown below:
> $$
> \dot{\underline{x}}=\begin{bmatrix}-6&-4&-2\\1&0&0\\0&1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\begin{bmatrix}1\\0\\0\end{bmatrix}u,\qquad y=\begin{bmatrix}1&4&6\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}
> $$
> (i) Represent the system in phase-variable form. [5]
> (ii) Write down the state equations and the output equation of the system from (i). [3]
> (iii) Obtain a signal flow diagram corresponding to the phase-variable form from (i). [3]

**(i) 改写成相变量形，5 分**

两种写法只差编号的方向。
分两步写：
1. 把 $x_1$ 改叫 $x_3$，$x_3$ 改叫 $x_1$，$x_2$ 不动，数字先不动。
2. 再按 1、2、3 的次序排好。
	行要倒过来，列也要倒过来。

![[答案 C 2022 卷 Q2b 行列倒序.png]]
同一种颜色是同一行。
蓝色的第一行搬到最后一行，行里的数字也左右倒过来，$-6,-4,-2$ 变成 $-2,-4,-6$。

$B$ 上下倒，$C$ 左右倒。
最容易漏的是 $C$，$\begin{bmatrix}1&4&6\end{bmatrix}$ 要变成 $\begin{bmatrix}6&4&1\end{bmatrix}$。

核对：两种写法读出来的传递函数应该一样。
能控标准形的编号是反的，系数要从高次往低次读。
分母的系数是 6、4、2，分子的系数是 1、4、6，传递函数是 $\dfrac{s^{2}+4s+6}{s^{3}+6s^{2}+4s+2}$。
再按规则由它写相变量形，和倒出来的结果相同。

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
> G(s)=\frac{Y(s)}{U(s)}=\frac{s^{2}+4s+6}{s^{3}+6s^{2}+4s+2}
> $$

**(ii) 写出方程，3 分**

一行一行读。
第一行 $0,\ 1,\ 0$ 就是 $\dot{x}_1=x_2$，第二行就是 $\dot{x}_2=x_3$，第三行有三个数，再加上 $u$。

> [!success] 考场答案 (ii)
> (ii) Reading the matrices row by row:
> - **State equations**: $\dot{x}_1=x_2$, $\dot{x}_2=x_3$, $\dot{x}_3=-2x_1-4x_2-6x_3+u$.
> - **Output equation**: $y=6x_1+4x_2+x_3$.

**(iii) 画信号流图，3 分**
![[答案 C 2022 卷 Q2b 信号流图.png]]
分三步画，第 3 格是完整的图：
- ① 从左到右排好节点 $u$、$\dot{x}_3$、$x_3$、$x_2$、$x_1$、$y$，三条 $\dfrac{1}{s}$ 连起来。
	$\dot{x}_1$、$\dot{x}_2$ 不用另画，因为 $\dot{x}_1=x_2$，$\dot{x}_2=x_3$。
- ② $\dot{x}_3$ 的方程右边有四项，所以收到四条支路：从 $u$ 来的 1，从 $x_3$、$x_2$、$x_1$ 来的 $-6$、$-4$、$-2$。
- ③ $y$ 的方程有三项，收到三条支路：从 $x_3$、$x_2$、$x_1$ 来的 $1$、$4$、$6$。

> [!success] 考场答案 (iii)
> (iii) 画上图第 3 格的信号流图，再写：
> - **Integrators**: three $1/s$ branches in a row, $\dot{x}_3\to x_3\to x_2\to x_1$.
> - **Branches into $\dot{x}_3$**: the input branch with gain $1$ from $u$, and the **feedback branches** $-6$ from $x_3$, $-4$ from $x_2$ and $-2$ from $x_1$.
> - **Output branches** into $y$: $1$ from $x_3$, $4$ from $x_2$, $6$ from $x_1$.

### Tutorial C Q2(a)(b)(c)：PD 控制闭环的相变量形与信号流图

> (a) Determine the open-loop transfer function for the system shown in Figure Q2 and hence obtain an expression for the closed-loop transfer function. [4]
> (b) Find the state-space representation in phase-variable form for the above closed-loop system.
> Assume $k_p=2$ and $k_d=1$. [9]
> (c) Draw a signal flow diagram for the above system, assuming phase-variable form. [3]

Tutorial C 的 Figure Q2：
![[Tutorial C Figure Q2.png]]

**(a)** 和 2024 卷 Q1(c) 是同一道题。
两路并联相加得 $k_ds+k_p$，和被控对象相乘就是开环 $L$。
闭环是 $\dfrac{L}{1+L}$，分子、分母同乘 $s^{3}+s^{2}+1$ 再展开。
	逐步的过程在 [[题目 A 反馈与稳定性#2024 卷 Q1(c)：PD 控制回路的开环与闭环传递函数（4 分）|题目 A 的 2024 卷 Q1(c)]]。

**(b)** 代入 $k_p=2$、$k_d=1$，得 $\dfrac{s^{2}+3s+2}{s^{3}+2s^{2}+3s+3}$，再写相变量形。
9 分要写过程，办法是拆成两级：先过分母，得到中间量 $x_1$；再过分子，得到 $y$。
- 分母那一级：$(s^{3}+2s^{2}+3s+3)X_1=R$，也就是 $\dddot{x}_1+2\ddot{x}_1+3\dot{x}_1+3x_1=r$。
	取 $x_2=\dot{x}_1$，$x_3=\ddot{x}_1$，最高阶的那一项就是 $\dot{x}_3$，移项得 $\dot{x}_3=-3x_1-3x_2-2x_3+r$。
- 分子那一级：$Y=(s^{2}+3s+2)X_1$，也就是 $y=\ddot{x}_1+3\dot{x}_1+2x_1=x_3+3x_2+2x_1$。

$C$ 从常数项写起，是 $\begin{bmatrix}2&3&1\end{bmatrix}$。
照着分子的次序抄成 $\begin{bmatrix}1&3&2\end{bmatrix}$，是最常见的错。

**(c)** 照着 (b) 的方程画：
- 三个积分器排成一串，$\dot{x}_3\to x_3\to x_2\to x_1$。
- $\dot{x}_3$ 收到四条支路：从 $r$ 来的 1，从 $x_3$、$x_2$、$x_1$ 来的 $-2$、$-3$、$-3$。
- $y$ 收到三条支路：从 $x_3$、$x_2$、$x_1$ 来的 $1$、$3$、$2$。

> [!success] 考场答案
> (a) The **open-loop** transfer function is $L(s)=\dfrac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}$; with **unity negative feedback** the **closed-loop** transfer function is
> $$
> T(s)=\frac{L(s)}{1+L(s)}=\frac{k_ds^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}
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
> (c) **Signal flow diagram**: three $1/s$ branches in a row, the last row of $A$ fed back into $\dot{x}_3$, the elements of $C$ fed forward to $y$:
> ![[答案 C Tutorial C Q2c 信号流图.png]]

> 讲义里的详细版：[[C-II 信号流图与标准形#3.2 相变量形|相变量形]]、[[C-II 信号流图与标准形#3.3 能控标准形|能控标准形]]、[[C-II 信号流图与标准形#1.2 由状态方程画信号流图|由状态方程画信号流图]]。

## C3 由状态空间求传递函数

三份卷考过，共 20 分。
题干里都给了公式 $C(sI-A)^{-1}B+D$，要写的是每一步矩阵运算。

### 公式从哪里来

状态方程和输出方程做拉普拉斯变换，从静止开始，求导换成乘 $s$：
$$
s\mathbf{X}=A\mathbf{X}+BU,\qquad Y=C\mathbf{X}+DU
$$
从第一条解出 $\mathbf{X}$。
$s$ 是数，$A$ 是矩阵，不能直接相减，所以把 $s$ 写成 $sI$。
$I$ 是**单位矩阵**（identity matrix），对角线上是 1，其余是 0：
$$
(sI-A)\,\mathbf{X}=BU\quad\Longrightarrow\quad\mathbf{X}=(sI-A)^{-1}BU
$$
代进第二条，两边除以 $U$，就得到 $G(s)=C(sI-A)^{-1}B+D$。

### 二阶矩阵怎样求逆

$$
\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}=\frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}
$$
- $ad-bc$ 叫**行列式**（determinant）：左上到右下的两个数相乘，减去右上到左下的两个数相乘。
- 右边的矩阵叫**伴随矩阵**（adjoint matrix）：左上、右下的两个数对调，另外两个变号、位置不动。

拿 2025 卷的矩阵看一遍：
![[答案 C 二阶行列式与伴随矩阵.png|640]]

矩阵相乘，是左边的一行去乘右边的一列，对应的数相乘再相加：
$$
\begin{bmatrix}p&q\\r&t\end{bmatrix}\begin{bmatrix}b_1\\b_2\end{bmatrix}=\begin{bmatrix}pb_1+qb_2\\rb_1+tb_2\end{bmatrix}
$$

### 2025 卷 Q3(b)(ii)：k = 2 时的传递函数（5 分）

> (ii) Starting from the state-space equations obtained in part b(i), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [5]

b(i) 已经求出 $A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix}$，$B=\begin{bmatrix}1\\0\end{bmatrix}$，$C=\begin{bmatrix}1&2\end{bmatrix}$，$D=0$。

1. **写 $sI-A$。** 对角线上是 $s$ 减去原来的数：$s-(-3)=s+3$，$s-2$。
	另外两个只变号：$-1$ 变成 $1$，$1$ 变成 $-1$。
2. **求行列式。** $(s+3)(s-2)-(1)(-1)$。
	后面是减去一个负数，变成加 1，所以是 $s^{2}+s-6+1=s^{2}+s-5$。
3. **写伴随矩阵。** $s+3$ 和 $s-2$ 对调，$1$ 和 $-1$ 变号，得 $\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}$。
4. **写逆矩阵。** 伴随矩阵除以行列式。
5. **乘 $B$。** 行列式留作分母，先只算分子。
	$B$ 只有第一格是 1，结果就是伴随矩阵的第一列，$\begin{bmatrix}s-2\\1\end{bmatrix}$。
6. **乘 $C$，加 $D$。** 分子是 $1\times(s-2)+2\times1=s$。
	$D=0$，不用再加。

所以 $G(s)=\dfrac{s}{s^{2}+s-5}$。

代一个数核对。
取 $s=1$，公式给出 $\dfrac{1}{1+1-5}=-\dfrac{1}{3}$。
再沿方框图算：$X_1=\dfrac{U-X_2}{1+3}$，$X_2=\dfrac{X_1}{1-2}=-X_1$。
解得 $X_1=\dfrac{U}{3}$，$X_2=-\dfrac{U}{3}$，所以 $Y=X_1+2X_2=-\dfrac{U}{3}$，和公式一样。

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
> **Step 3**: write the **inverse** (adjoint matrix over determinant):
> $$
> (sI-A)^{-1}=\frac{1}{s^{2}+s-5}\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}
> $$
> **Step 4**: **multiply by $B$**, then by $C$, and add $D=0$:
> $$
> (sI-A)^{-1}B=\frac{1}{s^{2}+s-5}\begin{bmatrix}s-2\\1\end{bmatrix},\qquad C(sI-A)^{-1}B+D=\frac{1\cdot(s-2)+2\cdot1}{s^{2}+s-5}
> $$
> Hence the **transfer function** is
> $$
> G(s)=\frac{Y(s)}{U(s)}=\frac{s}{s^{2}+s-5}
> $$

> [!note]- 延伸：2025 卷 Q3(a) 的三阶系统怎样求传递函数
> 卷面没有问这一步；三个状态时步骤不变，只是逆矩阵要用代数余子式（cofactor）算。
> 四个矩阵取自 2025 卷 Q3(a)：
> $$
> sI-A=\begin{bmatrix}s+3&0&1\\-0.5&s&0\\-1&-1&s-2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\\0\end{bmatrix},\quad C=\begin{bmatrix}0&1&1\end{bmatrix},\quad D=0
> $$
> $B$ 只有第一个元素不为零，$(sI-A)^{-1}B$ 就是逆矩阵的第一列。
> 伴随矩阵是代数余子式排好以后再转置，行列对调，所以这一列用的是 $sI-A$ 第一行的三个代数余子式，记作 $\Delta_{11}$、$\Delta_{12}$、$\Delta_{13}$：
> $$
> \begin{aligned}
> \Delta_{11}&=\begin{vmatrix}s&0\\-1&s-2\end{vmatrix}=s(s-2)\\
> \Delta_{12}&=-\begin{vmatrix}-0.5&0\\-1&s-2\end{vmatrix}=0.5(s-2)\\
> \Delta_{13}&=\begin{vmatrix}-0.5&s\\-1&-1\end{vmatrix}=s+0.5
> \end{aligned}
> $$
> 行列式沿第一行展开，第一行的三个元素是 $s+3$、$0$、$1$：
> $$
> \det(sI-A)=(s+3)\,s(s-2)+0+1\cdot(s+0.5)=s^{3}+s^{2}-5s+0.5
> $$
> $C=[0\ \ 1\ \ 1]$ 把第二个、第三个余子式相加：
> $$
> G(s)=\frac{\Delta_{12}+\Delta_{13}}{\det(sI-A)}=\frac{0.5(s-2)+(s+0.5)}{s^{3}+s^{2}-5s+0.5}=\frac{1.5s-0.5}{s^{3}+s^{2}-5s+0.5}
> $$

### 2023 卷 Q3(c)：质量-弹簧-阻尼系统的传递函数（7 分）

> (c) Starting from the state-space equations obtained in part (b), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [7]

(b) 问求出的四个矩阵是 $A=\begin{bmatrix}0&1\\-\frac{k}{m}&-\frac{b}{m}\end{bmatrix}$，$B=\begin{bmatrix}0\\\frac{1}{m}\end{bmatrix}$，$C=\begin{bmatrix}1&0\end{bmatrix}$，$D=0$。

还是那六步，只是数字换成了字母：
1. $sI-A=\begin{bmatrix}s&-1\\\frac{k}{m}&s+\frac{b}{m}\end{bmatrix}$。
2. 行列式是 $s\left(s+\dfrac{b}{m}\right)-(-1)\left(\dfrac{k}{m}\right)=s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$，又是减去负数变成加。
3. 伴随矩阵：$s$ 和 $s+\dfrac{b}{m}$ 对调，$-1$ 和 $\dfrac{k}{m}$ 变号，得 $\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$。
4. 逆矩阵是伴随矩阵除以行列式。
5. 乘 $B$：$B$ 的第一格是 0，第二格是 $\dfrac{1}{m}$，所以得到第二列乘 $\dfrac{1}{m}$，也就是 $\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}$。
6. 乘 $C$：$C=\begin{bmatrix}1&0\end{bmatrix}$ 只取第一格，分子是 $\dfrac{1}{m}$，$D=0$。

所以 $G(s)=\dfrac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}$，分子、分母同乘 $m$，得 $\dfrac{1}{ms^{2}+bs+k}$。

最后用运动方程核对：$m\ddot{y}+b\dot{y}+ky=u$ 直接变换，也是 $\dfrac{1}{ms^{2}+bs+k}$。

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

(a) 问求出的四个矩阵是 $A=\begin{bmatrix}0&1\\-\frac{k}{m}&-\frac{b}{m}\end{bmatrix}$，$B=\begin{bmatrix}0\\\frac{1}{m}\end{bmatrix}$，$C=\begin{bmatrix}1&0\end{bmatrix}$，$D=0$，和 2023 卷的一样。
所以算法也一样：
1. $sI-A=\begin{bmatrix}s&-1\\\frac{k}{m}&s+\frac{b}{m}\end{bmatrix}$，行列式是 $s^{2}+\dfrac{b}{m}s+\dfrac{k}{m}$。
2. 伴随矩阵是 $\begin{bmatrix}s+\frac{b}{m}&1\\-\frac{k}{m}&s\end{bmatrix}$，除以行列式就是逆矩阵。
3. 乘 $B$ 得 $\begin{bmatrix}\frac{1}{m}\\\frac{s}{m}\end{bmatrix}$，再乘 $C$ 只取第一格，分子是 $\dfrac{1}{m}$。
4. 分子、分母同乘 $m$，得 $\dfrac{1}{ms^{2}+bs+k}$。

8 分，比 2023 卷多 1 分，所以答案开头多写一行公式的来历。
题干写着 Starting from the state-space equations，主线必须走公式；沿方框图直接推出来的结果，只能放在最后当核对。

> [!success] 考场答案
> From part (a):
> $$
> A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
> $$
> With zero initial conditions, $s\mathbf{X}=A\mathbf{X}+BU$ gives $\mathbf{X}=(sI-A)^{-1}BU$, and $Y=C\mathbf{X}+DU$, so $G(s)=C(sI-A)^{-1}B+D$.
> **Step 1**: form $sI-A$ and its **determinant**:
> $$
> sI-A=\begin{bmatrix}s&-1\\[6pt]\dfrac{k}{m}&s+\dfrac{b}{m}\end{bmatrix},\qquad \det(sI-A)=s\left(s+\frac{b}{m}\right)+\frac{k}{m}=s^{2}+\frac{b}{m}s+\frac{k}{m}
> $$
> **Step 2**: the **inverse** is the **adjoint matrix** divided by the determinant:
> $$
> (sI-A)^{-1}=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}
> $$
> **Step 3**: **multiply by $B$**:
> $$
> (sI-A)^{-1}B=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}
> $$
> **Step 4**: **multiply by $C$ and add $D=0$**:
> $$
> G(s)=\begin{bmatrix}1&0\end{bmatrix}\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}+0=\frac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}=\frac{1}{ms^{2}+bs+k}
> $$
> **Check** from Figure 3: $s^{2}Y=\dfrac{1}{m}U-\dfrac{b}{m}sY-\dfrac{k}{m}Y$, so $(ms^{2}+bs+k)Y=U$, the same result.

> 讲义里的详细版：[[C-III 状态反馈与观测器#1.2 二阶系统：六步|二阶系统：六步]]、[[C-III 状态反馈与观测器#1.3 三阶系统|三阶系统]]。

## C4 极点配置与状态反馈

2022 卷考过 1 问，5 分：画图说明怎样把闭环极点放到指定的位置。
Tutorial C 和课件各有一道完整的计算题。

### 把每个状态都送回来

**极点**（pole）是让传递函数分母等于零的 $s$。
系统稳不稳、快不快、会不会冲过头，都由它在平面上的位置决定。
所以设计控制器，就是把闭环极点放到想要的位置，这叫**极点配置**（pole placement）。

只把输出 $y$ 送回来，只有一个增益可以调，极点只能沿一条固定的路线走。

把每个状态都送回来，每个状态配一个增益，这叫**状态反馈**（state feedback）：
![[C-III 状态反馈 2 加上 K.png]]
$$
u=r-K\mathbf{x},\qquad K=\begin{bmatrix}k_1&k_2&\cdots&k_n\end{bmatrix}
$$
系统有 $n$ 个状态，就有 $n$ 个极点。
增益也是 $n$ 个，正好能把每个极点都放到想要的位置。

把 $u$ 代进 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$，合并含 $\mathbf{x}$ 的两项，得 $\dot{\mathbf{x}}=(A-BK)\mathbf{x}+Br$。
和原来的方程比，$A$ 换成了 $A-BK$。
原来的极点是 $\det(sI-A)=0$ 的根，所以闭环极点是 $\det(sI-A+BK)=0$ 的根。
这些根叫 $A-BK$ 的**特征值**（eigenvalue）。

### 增益怎样求

先把被控对象写成相变量形。
以三阶为例，分母是 $s^{3}+a_2s^{2}+a_1s+a_0$，最后一条方程是 $\dot{x}_3=-a_0x_1-a_1x_2-a_2x_3+u$。

再把 $u=r-k_1x_1-k_2x_2-k_3x_3$ 代进去，同一个状态的两项合并：
$$
\dot{x}_3=-(a_0+k_1)x_1-(a_1+k_2)x_2-(a_2+k_3)x_3+r
$$
每个增益正好加在一个系数上，这就是先写相变量形的原因。
![[C-III 极点配置信号流图 2 合并系数.png]]
闭环的分母是 $s^{3}+(a_2+k_3)s^{2}+(a_1+k_2)s+(a_0+k_1)$，叫**特征多项式**（characteristic polynomial）。

再由性能要求定出三个想要的极点。
每个极点 $p$ 写成一个因子 $(s-p)$，三个因子乘开，得到 $s^{3}+d_2s^{2}+d_1s+d_0$。
两个多项式同次幂的系数相等，一减就得到增益：$k_1=d_0-a_0$，$k_2=d_1-a_1$，$k_3=d_2-a_2$。

想要的极点这样定：
- 由**超调**（overshoot）求阻尼比 $\zeta$，再由**调节时间**（settling time）$T_s$ 求自然频率 $\omega_n=\dfrac{4}{\zeta T_s}$。
	求 $\zeta$ 和 $\omega_n$ 的公式，Tutorial 的题干都给了。
	调节时间是从开始到输出进入终值上下 2 % 以内、不再出来所用的时间。
- 把 $\zeta$ 和 $\omega_n$ 代进 $s^{2}+2\zeta\omega_ns+\omega_n^{2}=0$，解出一对极点 $-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$。
	响应主要由它们决定，叫**主导极点**（dominant poles）。
- 第三个极点离虚轴的距离，取主导极点的 5～10 倍。
	它带来的那一项很快消失，不影响响应。
	对象有零点时，也可以把第三个极点放在零点旁边，和零点抵消。

### 2022 卷 Q2(a)：用状态反馈配置闭环极点的一般做法（5 分）

> Use an appropriate diagram to briefly describe the general design approach to place pole locations of a closed-loop system in state-space notation. [5]

先画图，再写步骤。
图上要有四样东西：参考输入 $r$；被控对象里的 $A$、$B$、$C$ 和积分器；从状态 $\mathbf{x}$ 引出的反馈线；增益 $K$。
反馈线要从 $\mathbf{x}$ 引出，从 $y$ 引出就不是状态反馈了。

步骤就是上面讲的五步：写相变量形 → 每个状态乘一个增益送回来 → 写出闭环的特征多项式 → 由要求定出想要的极点 → 对系数求增益。
最后补一句前提：系统要**能控**（controllable），也就是输入能影响到每一个状态。

> [!success] 考场答案
> 先画结构图，再写设计步骤：
> ![[答案 C 2022 卷 Q2a 状态反馈结构图.png]]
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

**(i)** 分母乘开，$(s+1)(s+3)(s+5)=s^{3}+9s^{2}+23s+15$，所以 $a_2=9$，$a_1=23$，$a_0=15$。
每个增益加到对应的系数上：$s^{3}+(9+k_3)s^{2}+(23+k_2)s+(15+k_1)$。

**(ii)** 代公式。
超调 10 % 写成 0.1，$\ln0.1=-2.3026$，前面的负号把它变成正的：
- $\zeta=\dfrac{2.3026}{\sqrt{\pi^{2}+2.3026^{2}}}=0.591$，$\omega_n=\dfrac{4}{1\times0.591}=6.77$。
- 实部是 $-\zeta\omega_n=-4$，虚部是 $\omega_n\sqrt{1-\zeta^{2}}=5.458$，极点是 $-4\pm j5.458$。

中间结果多留几位，取 $\zeta=0.59116$，$\omega_n=6.7664$。
留得太少，$k_1$ 会差 2 左右。

**(iii)** 第三个极点放到 10 倍远：$-40$。
一对复数极点的因子是 $s^{2}+2\zeta\omega_ns+\omega_n^{2}$。
其中 $2\zeta\omega_n=8$，$\omega_n^{2}=6.7664^{2}=45.784$，所以是 $s^{2}+8s+45.784$。
再乘 $(s+40)$，得到想要的特征多项式 $s^{3}+48s^{2}+365.8s+1831.4$。

**(iv)** 对系数，每个增益等于想要的减去原来的。
次序最容易写反：$k_1$ 配常数项，$k_3$ 配 $s^{2}$ 项。

加反馈前后对比：
![[答案 C Tutorial C Q1a 极点与阶跃响应.png]]
左图灰叉是原来的极点，蓝叉是加反馈以后的。
右图灰线 4.5 s 才停稳，蓝线只用 0.9 s，超调 9.8 %，符合要求。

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
> \zeta=\frac{-\ln0.1}{\sqrt{\pi^{2}+\ln^{2}0.1}}=\frac{2.3026}{\sqrt{9.8696+5.3019}}=0.59116
> $$
> **Natural frequency** for $T_s=1$ s:
> $$
> \omega_n=\frac{4}{T_s\zeta}=\frac{4}{1\times0.59116}=6.7664\ \text{rad/s}
> $$
> **Dominant pole pair**:
> $$
> s=-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}=-4\pm j5.458
> $$
> which are the roots of $s^{2}+2\zeta\omega_ns+\omega_n^{2}=s^{2}+8s+45.784=0$.
>
> (iii) The **third pole** is at $s=10\times(-4)=-40$, so the **desired characteristic equation** is
> $$
> (s+40)(s^{2}+8s+45.784)=s^{3}+48s^{2}+365.8s+1831.4=0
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

和 Tutorial 那道题步骤相同，只有两处不一样：
- 分母是 $s(s+1)(s+4)=s^{3}+5s^{2}+4s$，没有常数项，$a_0=0$，所以 $k_1$ 就等于想要的常数项。
- 第三个极点题目指定为 $-5.1$，紧挨着零点 $-5$，不是放远。
	状态反馈不改变零点，只能把一个极点放到零点旁边，和零点抵消。

逐步算：
- 超调 9.5 %，得 $\zeta\approx0.6$，$\omega_n=\dfrac{4}{0.74\times0.6}\approx9$。
- 主导极点是 $-5.4\pm j7.2$，因子是 $s^{2}+10.8s+81$。
- 乘 $(s+5.1)$ 得 $s^{3}+15.9s^{2}+136.08s+413.1$，再对系数。

第三个极点如果照 10 倍远放到 $-54$，零点没有被抵消，超调会到 45.6 %。
放在 $-5.1$，超调在 10 % 左右。

![[答案 C 无人机降落 极点与阶跃响应.png]]
左图的圆圈是零点，蓝叉 $-5.1$ 几乎压在上面。
右图灰线只送回输出，来回荡很久；蓝线是状态反馈，很快停住。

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

> 讲义里的详细版：[[C-III 状态反馈与观测器#2.3 极点配置的五个步骤|极点配置的五个步骤]]、[[C-III 状态反馈与观测器#2.4 把要求翻译成极点|把要求翻译成极点]]、[[C-III 状态反馈与观测器#2.5 例：无人机降落|例：无人机降落]]。

## C5 观测器与状态空间设计思路

两份卷考过 2 问，共 9 分：可观测性的定义和观测器的用途，电动车同时调车速和能耗的设计思路。
Tutorial C 还问过状态空间设计的完整过程。

### 测不到的状态，算出来

状态反馈要用到每一个状态，可是有的状态没有传感器，或者测不准。
例如无人机的位置能测，速度测不准。

办法是在计算机里放一份系统的模型，和真实系统收到同样的输入 $u$，同时运行。
模型里的状态随时读得到，写作 $\hat{\mathbf{x}}$，叫估计值。

真实的初始状态不知道，模型一开始就会错。
所以还要比较两边的输出：$y$ 是真的，$\hat{y}$ 是模型算的，差值乘增益 $L$ 送回模型，把它往对的方向拉（图中红线）：
![[C-III 观测器 3 加上 L.png]]
$$
\dot{\hat{\mathbf{x}}}=A\hat{\mathbf{x}}+Bu+L(y-\hat{y})
$$
这套东西叫**观测器**（observer，也叫 estimator）。

看它有没有用：
![[C-III 估计值追上真值.png]]
黑线是真值，紫色虚线是估计值。
左边没有 $L$，位置一直对不上；右边有 $L$，1.5 s 以内就追上了。

估计误差 $\mathbf{e}=\mathbf{x}-\hat{\mathbf{x}}$ 为什么会消失？
把真实系统的方程减去观测器的方程，$Bu$ 抵消，$y-\hat{y}=C\mathbf{e}$，剩下：
$$
\dot{\mathbf{e}}=(A-LC)\,\mathbf{e}
$$
选 $L$ 把 $A-LC$ 的特征值都放在左半平面，误差就自己变成零。
这些特征值就是观测器的极点。

观测器的极点一般比控制器快 5～10 倍：控制器用的是估计值，估计值要先准。
再快就不好了，传感器的噪声也会被放大。

### 可观测性

观测器只靠输出来纠正。
某个状态如果从来不影响输出，就没有办法知道它。
例如只装了速度计，两辆车速度一样，一辆在 1 m 处，一辆在 5 m 处，读数完全相同，分不出位置。

所以要先问系统**可不可观测**（observability）：由一段有限时间内的输入和输出，能不能唯一地求出初始状态。
能，就是可观测的。

### 2022 卷 Q2(c)：可观测性的定义与观测器的用途（4 分）

> Define the concept of observability and explain how observers are used in the context of control system design. [4]

4 分写四条，先写可观测性，再写观测器：
1. 可观测性的定义。
	三个词不能少：有限时间，由输入和输出，唯一求出初始状态。
	再补一句检验的办法：把 $C$、$CA$、…、$CA^{n-1}$ 一行一行排成矩阵，它的秩（rank）等于状态的个数 $n$，系统就可观测。
2. 为什么需要观测器：状态反馈要用每个状态，有的测不到。
3. 观测器怎样工作：模型并排运行，输出的差值乘 $L$ 送回来纠正，误差变成零。
4. 用在哪里：控制器改用估计值，$u=r-K\hat{\mathbf{x}}$。

旁边可以画这张图：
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
1. 建模，写出 $A$、$B$、$C$、$D$。
	状态空间模型还可以有几个输入、几个输出（MIMO）。
2. 分析：$A$ 的特征值就是极点，看稳不稳定；再查能控、可观测。
3. 把超调、调节时间这些要求换成想要的极点。
4. 设计状态反馈 $K$。
5. 有测不到的状态，就加观测器。
6. 仿真，不满足要求就回去调整极点。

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
5 分写五步，次序和上一题一样，每一步都落到电动车上：
1. **选状态、输入、输出。** 状态取车速、电机电流、电池电量；输入是电机的驱动命令；输出是车速和耗电。
2. **建模。** 车身用牛顿第二定律，电机写电路方程，电池写放电方程。
	风阻和车速的平方成正比，不是线性的。
	在平时的车速附近用一条直线代替它，这叫**线性化**（linearise）。
	最后写成 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$。
3. **查能控、可观测。** 输入影响得到每个状态，测量看得出每个状态。
4. **设计 $K$。** 这一步是关键，因为两个目标互相冲突：车速跟得越紧，电流越大，越耗电。
5. **补观测器，仿真，调权重。** 电量不能直接测到，用观测器估计；用一段有上坡、有风的行驶过程仿真，再调整。

两个目标怎样兼顾？
常用的办法是 **LQR**（linear quadratic regulator）：给车速误差和耗电各定一个权重，加成一个总代价，求让总代价最小的 $K$。
看重车速，就加大车速的权重；看重省电，就加大耗电的权重。
答案里的 $J$ 就是总代价：$w_1$ 是车速误差的权重，$w_2$ 是电流的权重，$\rho$ 是驱动命令的权重。
电流和驱动命令越大，越耗电。

不写 LQR 也可以，第 4 步改写成极点配置：极点越快越耗电，所以选刚好满足车速要求的极点。

结构画出来是这样：
![[答案 C 2024 卷 Q3c 电动车控制结构.png]]

> [!success] 考场答案
> 1. **Define the states, input and outputs.**
> 	States: vehicle **speed** $v$, motor **current** $i$ and battery **state of charge** $q$; input $u$: the **motor drive command** (driving or regenerative braking); outputs: the **speed** and the **energy use** (battery power).
> 	One model with **several outputs** is why state space suits this problem.
> 2. **Build the model**: use Newton's second law for the vehicle, the motor circuit equation and the battery discharge equation, **linearise** them about the cruising speed, and write $\dot{\mathbf{x}}=A\mathbf{x}+Bu$, $y=C\mathbf{x}+Du$.
> 3. **Check controllability and observability**, so that the input can influence every state and every state can be found from the measurements.
> 4. **Design the state feedback** $u=r-K\mathbf{x}$: use **pole placement** to meet the speed specification, or **LQR (optimal control)** to **balance speed and energy**.
> 	LQR chooses $K$ to minimise $J=\int\left[w_1(v-v_{ref})^{2}+w_2i^{2}+\rho u^{2}\right]dt$: a larger $w_1$ gives tighter speed control, while a larger $w_2$ or $\rho$ saves battery energy.
> 5. **Estimate, simulate and tune**: use an **observer** to estimate states that are not measured directly (e.g. the state of charge), **simulate a driving cycle** with hills and wind, check the current and battery limits, and **adjust the weights** until both targets are met.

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

求 $L$ 和求 $K$ 是同一套办法：写出含 $L$ 的特征多项式，和想要的对系数。

**第 1 步，写成能观标准形**（observer canonical form）。
- 分母乘开是 $s^{3}+8s^{2}+17s+10$。
	系数从高次抄起、变号，$-8$、$-17$、$-10$ 就是 $A$ 的第一列。
	另外两列只有两个 1，都在主对角线右边一格。
- 分子的系数也从高次抄起，不变号，放在 $B$ 里。
	分子 $s+4$ 没有 $s^{2}$ 项，所以 $B$ 从上到下是 $0$、$1$、$4$。
- $C=\begin{bmatrix}1&0&0\end{bmatrix}$。
	这样 $LC$ 只占第一列，每个 $l$ 正好加在一个系数上。

**第 2 步，写特征多项式**：$s^{3}+(8+l_1)s^{2}+(17+l_2)s+(10+l_3)$。

**第 3 步，定观测器的极点。** 控制回路 $s^{2}+2s+5=0$ 的根是 $-1\pm j2$，快 10 倍就是实部、虚部都乘 10，$-10\pm j20$，对应 $s^{2}+20s+500$。
	只把系数 2 和 5 各乘 10，写成 $s^{2}+20s+50$，是常见的错。

第三个极点取主导极点实部的 10 倍，$10\times(-10)=-100$。

**第 4 步，乘开，对系数**：$(s+100)(s^{2}+20s+500)=s^{3}+120s^{2}+2500s+50000$。
次序和 $K$ 相反：$l_1$ 配 $s^{2}$ 项，$l_3$ 配常数项。

![[答案 C 无人机导航 观测器极点.png]]
蓝叉是控制器的极点，紫叉是观测器的极点。

> [!success] 考场答案
> **Step 1**: plant in **observer canonical form**. With $(s+1)(s+2)(s+5)=s^{3}+8s^{2}+17s+10$:
> $$
> A=\begin{bmatrix}-8&1&0\\-17&0&1\\-10&0&0\end{bmatrix},\quad B=\begin{bmatrix}0\\1\\4\end{bmatrix},\quad C=\begin{bmatrix}1&0&0\end{bmatrix}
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

两种方法都想知道：增益 $K$ 开大，闭环会不会失去稳定。
用的都是开环传递函数 $KG(s)H(s)$，闭环极点都满足 $KGH=-1$。

下图的例子是 $KG(s)H(s)=\dfrac{K}{(s+1)^{4}}$，分母在 $-1$ 有四重根，所以四个开环极点都在 $-1$：
![[答案 C Tutorial C Q2d 根轨迹与 Nyquist 图.png]]
- **根轨迹**（root locus，左图）：画闭环极点随 $K$ 走过的路线。
	极点碰到虚轴，就到了稳定的边界，这里是 $K=4$。
- **Nyquist 图**（右图）：把 $s=j\omega$ 代进开环传递函数，$\omega$ 从 0 增大到无穷，算出来的复数连成一条曲线。
	右图的实线就是这条曲线，虚线是它关于实轴的镜像。

开环极点都在左半平面时，Nyquist 图这样判断：
- 曲线没有把 $-1$ 圈在里面，闭环稳定，图中 $K=2$ 是这样。
- 曲线正好穿过 $-1$，到了稳定的边界，这里也是 $K=4$。
- 曲线把 $-1$ 圈在里面，闭环不稳定，图中 $K=8$ 是这样。

极点碰到虚轴，曲线穿过 $-1$，说的是同一件事。
曲线穿过 $-1$，说明有一个 $s=j\omega$ 满足 $KGH=-1$，也就是闭环极点正好在虚轴上。

### Tutorial C Q2(d)：根轨迹与 Nyquist 判据的相同点

> (d) Explain briefly the similarities between the Root locus technique and Nyquist criterion. [4]

4 分写四条：
- 都从开环传递函数出发。
- 都用同一个特征方程。
- 都看增益 $K$ 的影响，能给出稳定的范围。
- 都能看出离不稳定还有多远。
	根轨迹看极点离虚轴多远；Nyquist 图看曲线离 $-1$ 多远，量出来就是增益裕度（gain margin）和相位裕度（phase margin）。

> [!success] 考场答案
> - **Same information**: both use the **open-loop transfer function** $KG(s)H(s)$ to find the **stability of the closed loop**, without factorising the closed-loop characteristic polynomial.
> - **Same equation**: both are based on the **characteristic equation** $1+KG(s)H(s)=0$, i.e. $KG(s)H(s)=-1$: **magnitude 1 and angle $180^{\circ}(2k+1)$**.
> - **Same use**: both are **graphical methods** that show the **effect of the gain $K$** and give the **range of $K$ for stability**.
> 	The root locus **crosses the imaginary axis** at the same $K$ and $\omega$ for which the Nyquist plot **passes through the point $-1$**; e.g. $K=4$, $\omega=1$ rad/s for $KG(s)H(s)=\dfrac{K}{(s+1)^{4}}$.
> - **Relative stability**: both show **how close the system is to instability** (distance of the poles from the imaginary axis; distance of the Nyquist plot from $-1$, i.e. gain and phase margins), so both are used to **choose $K$ or design a compensator**.

> 讲义里的详细版：[[A-III 增益、根轨迹与系统特性#4.3 穿过虚轴：临界增益与振荡频率|穿过虚轴：临界增益与振荡频率]]。
