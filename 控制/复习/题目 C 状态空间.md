---
status: 已完成
---

# 题目 C 状态空间

> [!info] 这篇怎么用
> 收 Part C（讲义 C-I、C-II、C-III）的题：2022–2025 四份期末卷里的全部小问（67 分），加 Tutorial C 的全部小问和课件里的两道无人机设计例题。
> 同一类题放在一节，节首写考过哪几问、怎么答；题型按做题的先后排，Tutorial 和课件的题不计分。
> 每道题先放英文原题和分值，再放考场答案；考场答案里加粗的短语是得分要点，后面的中文只补理由和易错点。

## 题目一览

| 题型 | 考过的题 | 共几分 | 回讲义哪一节看 |
| --- | --- | --- | --- |
| C1 写状态方程 | 2023 卷 Q3(b) 5 分；2024 卷 Q3(a) 7 分；2025 卷 Q3(a) 5 分、Q3(b)(i) 5 分 | 22 | [[C-I 状态空间模型#4.1 四步\|C-I 4.1]]、[[C-I 状态空间模型#4.2 例：弹簧-质量-阻尼\|C-I 4.2]]、[[C-II 信号流图与标准形#2.1 规则：积分器的输出是状态，输入是导数\|C-II 2.1]]、[[C-II 信号流图与标准形#2.2 一阶方框怎样拆\|C-II 2.2]] |
| C2 标准形与信号流图 | 2022 卷 Q2(b)(i) 5 分、(ii) 3 分、(iii) 3 分；Tutorial C Q2(a)(b)(c) | 11 | [[C-I 状态空间模型#5.2 分子是多项式\|C-I 5.2]]、[[C-II 信号流图与标准形#1.2 由状态方程画信号流图\|C-II 1.2]]、[[C-II 信号流图与标准形#3.2 相变量形\|C-II 3.2]]、[[C-II 信号流图与标准形#3.3 能控标准形\|C-II 3.3]] |
| C3 由状态空间求传递函数 | 2023 卷 Q3(c) 7 分；2024 卷 Q3(b) 8 分；2025 卷 Q3(b)(ii) 5 分 | 20 | [[C-III 状态反馈与观测器#1.1 公式与来历\|C-III 1.1]]、[[C-III 状态反馈与观测器#1.2 二阶逆矩阵与例子\|C-III 1.2]]、[[C-III 状态反馈与观测器#1.3 三阶怎么算\|C-III 1.3]] |
| C4 极点配置与状态反馈 | 2022 卷 Q2(a) 5 分；Tutorial C Q1(a)(i)–(iv)、Q1(b)；课件例题无人机降落 | 5 | [[C-III 状态反馈与观测器#2.1 把所有状态都送回输入端\|C-III 2.1]]、[[C-III 状态反馈与观测器#3.1 五个步骤\|C-III 3.1]]、[[C-III 状态反馈与观测器#3.2 把指标翻译成极点\|C-III 3.2]]、[[C-III 状态反馈与观测器#3.3 例：无人机降落\|C-III 3.3]] |
| C5 观测器与状态空间设计思路 | 2022 卷 Q2(c) 4 分；2024 卷 Q3(c) 5 分；课件例题无人机导航 | 9 | [[C-III 状态反馈与观测器#4.2 照着模型算一份，再用输出的偏差纠正\|C-III 4.2]]、[[C-III 状态反馈与观测器#4.4 可观测性\|C-III 4.4]]、[[C-III 状态反馈与观测器#4.5 例：无人机导航\|C-III 4.5]]、[[C-III 状态反馈与观测器#5.2 一个设计题的一般思路\|C-III 5.2]] |
| C6 根轨迹与 Nyquist 判据 | Tutorial C Q2(d) | 0 | [[A-III 增益、根轨迹与系统特性#2.3 根轨迹\|A-III 2.3]]、[[A-III 增益、根轨迹与系统特性#5.2 虚轴穿越：找临界增益与振荡频率\|A-III 5.2]] |

同一道大题里归到别的部分的小问：2023 卷 Q3(a) 画受力图在 [[题目 B 物理系统建模]]，2023 卷 Q3(d) 设计建议和 2025 卷 Q3(b)(iii) 稳定性在 [[题目 A 反馈与稳定性]]。

## C1 写状态方程

这类题考过 4 问 22 分：2023 卷 Q3(b) 从运动方程（equation of motion）写状态方程（state equation）和输出方程（output equation）；2024 卷 Q3(a)、2025 卷 Q3(a)、2025 卷 Q3(b)(i) 从方框图（block diagram）写。
方框图怎样一个方框一个方框地写，回 [[C-II 信号流图与标准形#2.2 一阶方框怎样拆|C-II 2.2]] 看。

**怎么答**：
1. 定状态变量（state variable）。
	从运动方程出发，取位移和速度：$x_1=y$，$x_2=\dot{y}$。
	从方框图出发，取每个积分器、每个一阶方框的输出；卷面上已经标了 $x_1$、$x_2$，就照用卷面的编号。
2. 给每个状态写一条导数方程，等号右边只留状态和输入 $u$。
	运动方程：把最高阶导数单独留在左边，两边除以质量。
	积分器（画成 ∫ 或 $\frac{1}{s}$）：输出的导数等于输入。
	一阶方框 $\frac{K}{s+a}$：由 $(s+a)X=K\times$ 方框的输入，得 $\dot{x}=-ax+K\times$ 方框的输入。
3. 方框的输入来自求和点（summing junction）时，把进入求和点的每一路连同正负号都写进导数方程。
4. 写输出方程：看 $y$ 由哪几路信号相加。
5. 收成矩阵 $\dot{\mathbf{x}}=A\mathbf{x}+Bu$、$y=C\mathbf{x}+Du$，四个矩阵都写出来，$D=0$ 也写。
	第几条导数方程的系数就放在 $A$ 的第几行；$x_1$ 的系数在第一列，$x_2$ 的系数在第二列。

### 2023 卷 Q3(b)：质量-弹簧-阻尼系统，由运动方程写状态方程（5 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (b) Write down the state equations and the output equation of the system. [5]

卷面上的 Figure Q3：
![[真题 2023 卷 Figure Q3.png|170]]

(b) 接着 (a) 的运动方程往下写；把质量单独取出来，受力和两个状态是这样：
![[答案 C 2023 卷 Q3b 受力与状态.png]]
向下为正：外力 $u$ 往下推，弹簧往上拉 $kx_1$，阻尼往上顶 $bx_2$，三个力的合力等于 $m\dot{x}_2$。

**考场答案**：
- From part (a), the equation of motion is $m\ddot{y}+b\dot{y}+ky=u$, so $\ddot{y}=-\dfrac{k}{m}y-\dfrac{b}{m}\dot{y}+\dfrac{1}{m}u$.
- **State variables**: $x_1=y$ (displacement) and $x_2=\dot{y}$ (velocity).
- **State equations**: $\dot{x}_1=x_2$ and $\dot{x}_2=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$.
- **Output equation**: $y=x_1$.

In **matrix form**:
$$
\begin{bmatrix}\dot{x}_1\\\dot{x}_2\end{bmatrix}=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix}u,\qquad y=\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+0\,u
$$

**说明**：
- 两个状态对应两个储能元件：弹簧存的能量由位移决定，质量存的能量由速度决定。
- $\dot{x}_1=x_2$ 最容易漏写：这条方程不含任何参数，却是 $A$ 的第一行。
- $A$ 的第二行有两个负号，因为弹簧力和阻尼力都与运动方向相反；移项时写错一个符号，(c) 的传递函数会跟着错。
	状态为什么这样选，回 [[C-I 状态空间模型#4.2 例：弹簧-质量-阻尼|C-I 4.2]] 看。

### 2024 卷 Q3(a)：由方框图写状态方程和输出方程（7 分）

> A block diagram of a mechanical system is shown in Figure 3.
> (a) Starting from the block diagram shown in Figure 3, obtain the state equation and output equation for the system. [7]

卷面上的 Figure 3：
![[真题 2024 卷 Figure 3.png]]

**考场答案**：
- **State variables**: the **outputs of the two integrators**, $x_1=y$ and $x_2$, as marked in Figure 3.
- **Right-hand integrator**: its input is $x_2$ and its output is $x_1$, so $\dot{x}_1=x_2$.
- **Lower summing junction**: its output is $\dfrac{b}{m}x_2+\dfrac{k}{m}x_1$.
- **Upper summing junction**: its output is $\dot{x}_2$, the input of the left-hand integrator, so
	$\dot{x}_2=\dfrac{1}{m}u-\left(\dfrac{b}{m}x_2+\dfrac{k}{m}x_1\right)=-\dfrac{k}{m}x_1-\dfrac{b}{m}x_2+\dfrac{1}{m}u$.
- **Output**: $y=x_1$.

The **state equation** is
$$
\begin{bmatrix}\dot{x}_1\\\dot{x}_2\end{bmatrix}=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix}u
$$
and the **output equation** is
$$
y=\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+0\,u
$$

两条导数方程各从图上的哪几条线来：
![[答案 C 2024 卷 Q3a 逐个积分器写方程.png|520]]
蓝色是正在写的积分器，橙色是送进这个积分器的全部信号。

**说明**：
- 这张方框图画的就是 2023 卷 Q3 的质量-弹簧-阻尼系统：$x_1$ 是位移，$x_2$ 是速度，所以两份卷的 $A$、$B$、$C$、$D$ 完全相同。
- 负号只在上面的求和点出现一次，下面的求和点两路都是加号。
	先写下面求和点的输出，再带着括号减进上面的求和点，两项的符号就不会写错。

### 2025 卷 Q3(a)：三个状态的方框图（5 分）

> (a) Write down the state equations (state-matrix and output matrix) for the industrial automatic control system with the block diagram presented in Figure 3a, assuming that U is the input and Y is the output of the system. [5]

卷面上的 Figure 3a：
![[真题 2025 卷 Figure 3a.png]]

**考场答案**：
- The input is labelled $X$ in Figure 3a; it is **taken as $U$**, as stated in the question.
- **States**: $x_1$, $x_2$ and $x_3$ are the **outputs of the three blocks**, as marked in the figure.
- Block $\dfrac{1}{s+3}$, input $U-X_3$: $(s+3)X_1=U-X_3$, so $\dot{x}_1=-3x_1-x_3+u$.
- Block $\dfrac{0.5}{s}$, input $X_1$: $sX_2=0.5X_1$, so $\dot{x}_2=0.5x_1$.
- Block $\dfrac{1}{s-2}$, input $X_1+X_2$: $(s-2)X_3=X_1+X_2$, so $\dot{x}_3=x_1+x_2+2x_3$.
- **Output equation**: $y=x_2+x_3$.

In **matrix form**, with **state matrix** $A$ and **output matrix** $C$:
$$
\begin{bmatrix}\dot{x}_1\\\dot{x}_2\\\dot{x}_3\end{bmatrix}=\underbrace{\begin{bmatrix}-3&0&-1\\0.5&0&0\\1&1&2\end{bmatrix}}_{A}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\underbrace{\begin{bmatrix}1\\0\\0\end{bmatrix}}_{B}u,\qquad y=\underbrace{\begin{bmatrix}0&1&1\end{bmatrix}}_{C}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix},\qquad D=0
$$

四条方程各从图上的哪几条线来：
![[答案 C 2025 卷 Q3a 逐个方框写方程.png]]
蓝色是正在写的方框，和这个方框自己的分母带来的项；橙色是送进这个方框的信号。

**说明**：
- $\dfrac{1}{s-2}$ 的分母是减号，移项以后 $\dot{x}_3$ 里出现的是 $+2x_3$；写成 $-2x_3$ 是最常见的错。
- $x_3$ 有两个去处：送回左边的求和点带负号，沿底部长线送到输出的求和点带正号。

四条方程的系数排成一张表，四个矩阵直接读出，用来检查有没有放错位置：
$$
\begin{array}{c|ccc|c}
&x_1&x_2&x_3&u\\\hline
\dot{x}_1&-3&0&-1&1\\
\dot{x}_2&0.5&0&0&0\\
\dot{x}_3&1&1&2&0\\\hline
y&0&1&1&0
\end{array}
$$
左上角是 $A$，右上角是 $B$，左下角是 $C$，右下角是 $D$。

### 2025 卷 Q3(b)(i)：k = 2 时的状态方程（5 分）

> (b) Given the tuneable control system shown in Figure 3b,
> (i) For tunning control gain $k=2$, write out the state-equations [5]

按原卷 Figure 3b 重画的方框图：
![[答案 C 2025 卷 Figure 3b 重画.png|520]]
这道题的 $k$ 是可调增益，不是弹簧常数。

**考场答案**：
- **States**: $x_1$ is the **output of $\dfrac{1}{s+3}$** and $x_2$ is the **output of $\dfrac{1}{s-2}$**, as marked in the figure.
- Block $\dfrac{1}{s+3}$, input $U-X_2$: $(s+3)X_1=U-X_2$, so $\dot{x}_1=-3x_1-x_2+u$.
- Block $\dfrac{1}{s-2}$, input $X_1$: $(s-2)X_2=X_1$, so $\dot{x}_2=x_1+2x_2$.
- **Output equation**: $y=x_1+k\,x_2=x_1+2x_2$ for $k=2$.

In **matrix form**:
$$
\begin{bmatrix}\dot{x}_1\\\dot{x}_2\end{bmatrix}=\begin{bmatrix}-3&-1\\1&2\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+\begin{bmatrix}1\\0\end{bmatrix}u,\qquad y=\begin{bmatrix}1&2\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}+0\,u
$$

三条方程各从图上的哪几条线来，四个矩阵怎样从系数表读出：
![[答案 C 2025 卷 Q3b 逐个方框写方程.png]]
第 1～3 格里，蓝色是正在写的方框和这个方框自己的分母带来的项，橙色是送进这个方框的信号。
第 4 格把三条方程的系数按行排好，四块灰底就是 $A$、$B$、$C$、$D$。

**说明**：
- 两个 2 的来源不同：$A$ 里的 2 来自方框 $\dfrac{1}{s-2}$，$C$ 里的 2 来自增益 $k=2$。
- $k$ 在反馈回路外面，只进 $C$，不进 $A$；(iii) 问 $k$ 从 0 增到 10 的稳定性，依据就是这一点，答案在 [[题目 A 反馈与稳定性#2025 卷 Q3(b)(iii)：增益 k 从 0 增到 10 时的稳定性（5 分）|题目 A 的 2025 卷 Q3(b)(iii)]]。

## C2 标准形与信号流图

这类题考过 3 问 11 分，都在 2022 卷 Q2(b)：把能控标准形（controller canonical form）改写成相变量形（phase-variable form），写出方程，画信号流图（signal flow diagram）；Tutorial C Q2(a)(b)(c) 从闭环方框图出发，写相变量形、画信号流图。
两种形怎样互换，回 [[C-II 信号流图与标准形#3.3 能控标准形|C-II 3.3]] 看。

**怎么答**：
1. 认形，看分母系数在 $A$ 的哪一行（两种形的分母系数都变了号）。
	能控标准形：系数在第一行，$B$ 的 1 在最上面。
	相变量形：系数在最后一行，$B$ 的 1 在最下面。
2. 互换：把状态倒着编号（三阶就是 $x_1$ 与 $x_3$ 对调，$x_2$ 不动），再按 1、2、3 的次序重排；$A$ 的行和列、$B$ 的行、$C$ 的列都倒过来。
3. 从传递函数写相变量形：分母首项系数先化成 1；分母系数从常数项起依次变号，填 $A$ 的最后一行；分子系数从常数项起依次填进 $C$。
4. 画信号流图：一排节点从左到右是 $u$、$\dot{x}_3$、$x_3$、$x_2$、$x_1$、$y$，中间三条支路是 $\frac{1}{s}$；$A$ 最后一行的三个数画成回到 $\dot{x}_3$ 的反馈支路，$C$ 的三个数画成通向 $y$ 的支路。

### 2022 卷 Q2(b)：能控标准形改写成相变量形，写方程，画信号流图（11 分）

> (b) A system can be represented in controller canonical form as shown below:
> $$
> \dot{\underline{x}}=\begin{bmatrix}-6&-4&-2\\1&0&0\\0&1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\begin{bmatrix}1\\0\\0\end{bmatrix}u,\qquad y=\begin{bmatrix}1&4&6\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}
> $$
> (i) Represent the system in phase-variable form. [5]
> (ii) Write down the state equations and the output equation of the system from (i). [3]
> (iii) Obtain a signal flow diagram corresponding to the phase-variable form from (i). [3]

**考场答案**：
(i) The two forms use the same states **numbered in the opposite order**.
**Step 1**: **renumber the states in reverse order** ($x_1\to x_3$, $x_2\to x_2$, $x_3\to x_1$):
$$
\begin{bmatrix}\dot{x}_3\\\dot{x}_2\\\dot{x}_1\end{bmatrix}=\begin{bmatrix}-6&-4&-2\\1&0&0\\0&1&0\end{bmatrix}\begin{bmatrix}x_3\\x_2\\x_1\end{bmatrix}+\begin{bmatrix}1\\0\\0\end{bmatrix}u,\qquad y=\begin{bmatrix}1&4&6\end{bmatrix}\begin{bmatrix}x_3\\x_2\\x_1\end{bmatrix}
$$
**Step 2**: **rearrange in ascending order**, i.e. reverse the rows and columns of $A$, the rows of $B$ and the columns of $C$. This gives the **phase-variable form**:
$$
\begin{bmatrix}\dot{x}_1\\\dot{x}_2\\\dot{x}_3\end{bmatrix}=\begin{bmatrix}0&1&0\\0&0&1\\-2&-4&-6\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\begin{bmatrix}0\\0\\1\end{bmatrix}u,\qquad y=\begin{bmatrix}6&4&1\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}
$$
**Check**: both forms give the **same transfer function**
$$
G(s)=\frac{Y(s)}{U(s)}=\frac{s^{2}+4s+6}{s^{3}+6s^{2}+4s+2}
$$

行和列各倒一次，每个数字搬到哪里：
![[答案 C 2022 卷 Q2b 行列倒序.png]]
同一种颜色是同一行：原来的第一行搬到最后一行，行里的数字也左右倒过来。

(ii) Reading the matrices row by row:
- **State equations**: $\dot{x}_1=x_2$, $\dot{x}_2=x_3$, $\dot{x}_3=-2x_1-4x_2-6x_3+u$.
- **Output equation**: $y=6x_1+4x_2+x_3$.

(iii) 分三步画，第 3 格就是要画在答卷上的完整的图：
![[答案 C 2022 卷 Q2b 信号流图.png]]
- **Integrators**: three $1/s$ branches in a row, $\dot{x}_3\to x_3\to x_2\to x_1$.
- **Feedback branches** into $\dot{x}_3$: $-6$ from $x_3$, $-4$ from $x_2$, $-2$ from $x_1$, and $1$ from the input $u$.
- **Output branches** into $y$: $1$ from $x_3$, $4$ from $x_2$, $6$ from $x_1$.

**说明**：
- 最容易漏的是 $C$：只倒 $A$、$B$，把 $C$ 留成 $[1\ \ 4\ \ 6]$，分子就变成 $6s^{2}+4s+1$，与原系统不同。
- 核对用的传递函数怎样读：能控标准形的 $A$ 第一行变号，得分母 $s^{3}$ 之后的系数 6、4、2；$C$ 是分子的系数 1、4、6；两组系数都按降幂排。
	先读出传递函数，再由传递函数写相变量形，也能得到 (i) 的结果。
- $\dot{x}_1$ 和 $\dot{x}_2$ 不用另画节点：$\dot{x}_1=x_2$，$\dot{x}_2=x_3$，左边积分器的输出直接就是右边积分器的输入。

### Tutorial C Q2(a)(b)(c)：PD 控制闭环的相变量形与信号流图

> (a) Determine the open-loop transfer function for the system shown in Figure Q2 and hence obtain an expression for the closed-loop transfer function. [4]
> (b) Find the state-space representation in phase-variable form for the above closed-loop system.
> Assume $k_p=2$ and $k_d=1$. [9]
> (c) Draw a signal flow diagram for the above system, assuming phase-variable form. [3]

Tutorial C 的 Figure Q2：
![[Tutorial C Figure Q2.png]]

**考场答案**：
(a) The **open-loop** transfer function is $L(s)=\dfrac{(k_ds+k_p)(s+1)}{s^{3}+s^{2}+1}$; with **unity negative feedback** the **closed-loop** transfer function is
$$
T(s)=\frac{L(s)}{1+L(s)}=\frac{k_ds^{2}+(k_d+k_p)s+k_p}{s^{3}+(1+k_d)s^{2}+(k_d+k_p)s+(1+k_p)}
$$

(b) **Step 1**: substitute $k_p=2$ and $k_d=1$:
$$
T(s)=\frac{Y(s)}{R(s)}=\frac{s^{2}+3s+2}{s^{3}+2s^{2}+3s+3}
$$
**Step 2**: **separate the denominator and the numerator** with an intermediate variable $X_1(s)$:
$$
\frac{X_1(s)}{R(s)}=\frac{1}{s^{3}+2s^{2}+3s+3},\qquad Y(s)=(s^{2}+3s+2)\,X_1(s)
$$
**Step 3**: the denominator gives, with zero initial conditions, $\dddot{x}_1+2\ddot{x}_1+3\dot{x}_1+3x_1=r$.
Choose the **phase variables** $x_1$, $x_2=\dot{x}_1$, $x_3=\ddot{x}_1$; the **state equations** are
$$
\dot{x}_1=x_2,\qquad \dot{x}_2=x_3,\qquad \dot{x}_3=-3x_1-3x_2-2x_3+r
$$
**Step 4**: the numerator gives the **output equation** $y=\ddot{x}_1+3\dot{x}_1+2x_1=2x_1+3x_2+x_3$.
**Step 5**: in **matrix form**
$$
\begin{bmatrix}\dot{x}_1\\\dot{x}_2\\\dot{x}_3\end{bmatrix}=\begin{bmatrix}0&1&0\\0&0&1\\-3&-3&-2\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+\begin{bmatrix}0\\0\\1\end{bmatrix}r,\qquad y=\begin{bmatrix}2&3&1\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}+0\,r
$$

(c) **Signal flow diagram**: three $1/s$ branches in a row, the last row of $A$ fed back into $\dot{x}_3$, the elements of $C$ fed forward to $y$:
![[答案 C Tutorial C Q2c 信号流图.png]]

**说明**：
- (a) 与 2024 卷 Q1(c) 同图同问，逐步的写法在 [[题目 A 反馈与稳定性#2024 卷 Q1(c)：PD 控制回路的开环与闭环传递函数（4 分）|题目 A 的 2024 卷 Q1(c)]]。
- $C$ 从常数项写起，是 $[2\ \ 3\ \ 1]$；照着分子 $s^{2}+3s+2$ 的次序抄成 $[1\ \ 3\ \ 2]$ 是最常见的错。
- 核对 (b)：$C$ 的三个数依次乘 $1$、$s$、$s^{2}$ 再相加，得分子 $2+3s+s^{2}$；$A$ 最后一行变号，依次乘 $1$、$s$、$s^{2}$，再加上 $s^{3}$，得分母 $3+3s+2s^{2}+s^{3}$。
- 分子次数比分母低，所以 $D=0$。

## C3 由状态空间求传递函数

这类题考过 3 问 20 分：2023 卷 Q3(c)、2024 卷 Q3(b)、2025 卷 Q3(b)(ii)；三份卷都在题干里给出公式 $C(sI-A)^{-1}B+D$，要写的是每一步矩阵运算。
二阶逆矩阵的算法回 [[C-III 状态反馈与观测器#1.2 二阶逆矩阵与例子|C-III 1.2]] 看。

**怎么答**：
1. 抄出上一问的 $A$、$B$、$C$、$D$。
2. 写 $sI-A$：对角线上是 $s$ 减去 $A$ 的对角元素，其余元素变号。
3. 求行列式（determinant）$\det(sI-A)$：二阶是主对角线两数相乘，减去副对角线两数相乘；得到的多项式就是传递函数的分母。
4. 写伴随矩阵（adjoint matrix）$\operatorname{adj}(sI-A)$：二阶是主对角线两个元素对调，副对角线两个元素变号。
5. 写逆矩阵：伴随矩阵除以行列式。
6. 先乘 $B$ 得到一列，再乘 $C$ 得到一个式子，最后加 $D$，化简。
7. 核对：对运动方程做拉普拉斯变换，或沿方框图列方程，结果应当相同。

第 3、4 步拿 2025 卷 Q3(b)(ii) 的 $sI-A$ 演示：
![[答案 C 二阶行列式与伴随矩阵.png|640]]
蓝色是主对角线：求行列式时相乘，求伴随矩阵时对调。
橙色是副对角线：求行列式时乘积要减掉，求伴随矩阵时变号、位置不动。

### 2023 卷 Q3(c)：质量-弹簧-阻尼系统的传递函数（7 分）

> (c) Starting from the state-space equations obtained in part (b), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [7]

(b) 里的系统、状态和受力：
![[答案 C 2023 卷 Q3b 受力与状态.png|560]]

**考场答案**：
From part (b), with $x_1=y$ and $x_2=\dot{y}$:
$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$
**Step 1**: form $sI-A$:
$$
sI-A=\begin{bmatrix}s&0\\0&s\end{bmatrix}-\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix}=\begin{bmatrix}s&-1\\[6pt]\dfrac{k}{m}&s+\dfrac{b}{m}\end{bmatrix}
$$
**Step 2**: find the **determinant**:
$$
\det(sI-A)=s\left(s+\frac{b}{m}\right)-(-1)\left(\frac{k}{m}\right)=s^{2}+\frac{b}{m}s+\frac{k}{m}
$$
**Step 3**: find the **adjoint matrix** (swap the main-diagonal elements, change the signs of the other two):
$$
\operatorname{adj}(sI-A)=\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}
$$
**Step 4**: write the **inverse**:
$$
(sI-A)^{-1}=\frac{\operatorname{adj}(sI-A)}{\det(sI-A)}=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}
$$
**Step 5**: **multiply by $B$**:
$$
(sI-A)^{-1}B=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix}=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}
$$
**Step 6**: **multiply by $C$ and add $D$**:
$$
G(s)=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}1&0\end{bmatrix}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}+0=\frac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}
$$
Multiplying the numerator and denominator by $m$ gives the **transfer function**
$$
G(s)=\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
$$
**Check**: with zero initial conditions, $m\ddot{y}+b\dot{y}+ky=u$ transforms to $(ms^{2}+bs+k)Y(s)=U(s)$, the same result.

**说明**：
- 第 2 步最容易丢负号：副对角线两数相乘是 $(-1)\left(\frac{k}{m}\right)$，减去一个负数变成加，常数项是 $+\frac{k}{m}$。
- $C=[1\ \ 0]$ 只取第一行，$B$ 只有第二个元素不为零，所以真正用到的只是伴随矩阵右上角的 1；答卷上仍把整个伴随矩阵写出来，步骤才完整。

### 2024 卷 Q3(b)：由方框图得到的状态方程求传递函数（8 分）

> (b) Starting from the state-space equations obtained in part (a), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [8]

(a) 用的 Figure 3：
![[真题 2024 卷 Figure 3.png|480]]

**考场答案**：
From part (a):
$$
A=\begin{bmatrix}0&1\\[6pt]-\dfrac{k}{m}&-\dfrac{b}{m}\end{bmatrix},\quad B=\begin{bmatrix}0\\[6pt]\dfrac{1}{m}\end{bmatrix},\quad C=\begin{bmatrix}1&0\end{bmatrix},\quad D=0
$$
With zero initial conditions, $s\mathbf{X}=A\mathbf{X}+BU$ gives $\mathbf{X}=(sI-A)^{-1}BU$, and $Y=C\mathbf{X}+DU$, so $G(s)=C(sI-A)^{-1}B+D$.
**Step 1**: form $sI-A$ and its **determinant**:
$$
sI-A=\begin{bmatrix}s&-1\\[6pt]\dfrac{k}{m}&s+\dfrac{b}{m}\end{bmatrix},\qquad \det(sI-A)=s\left(s+\frac{b}{m}\right)+\frac{k}{m}=s^{2}+\frac{b}{m}s+\frac{k}{m}
$$
**Step 2**: the **inverse** is the **adjoint matrix** divided by the determinant:
$$
(sI-A)^{-1}=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}s+\dfrac{b}{m}&1\\[6pt]-\dfrac{k}{m}&s\end{bmatrix}
$$
**Step 3**: **multiply by $B$**:
$$
(sI-A)^{-1}B=\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}
$$
**Step 4**: **multiply by $C$ and add $D=0$**:
$$
G(s)=\begin{bmatrix}1&0\end{bmatrix}\frac{1}{s^{2}+\frac{b}{m}s+\frac{k}{m}}\begin{bmatrix}\dfrac{1}{m}\\[6pt]\dfrac{s}{m}\end{bmatrix}+0=\frac{\frac{1}{m}}{s^{2}+\frac{b}{m}s+\frac{k}{m}}=\frac{1}{ms^{2}+bs+k}
$$
**Check** from Figure 3: $s^{2}Y=\dfrac{1}{m}U-\dfrac{b}{m}sY-\dfrac{k}{m}Y$, so $(ms^{2}+bs+k)Y=U$, the same result.

**说明**：
- 四个矩阵和 2023 卷 Q3(c) 完全相同，步骤也相同。
- 题干写 Starting from the state-space equations，主线必须走 $C(sI-A)^{-1}B+D$；沿方框图直接推只能当核对，写在最后一行。

### 2025 卷 Q3(b)(ii)：k = 2 时的传递函数（5 分）

> (ii) Starting from the state-space equations obtained in part b(i), derive the transfer function for the system.
> Note, that the transfer function is $C(sI-A)^{-1}B+D$, where A, B, C, D and I are the system, input, output, feed-forward and identity matrices, respectively. [5]

b(i) 用的 Figure 3b（按原卷重画，$k=2$）：
![[答案 C 2025 卷 Figure 3b 重画.png|420]]

**考场答案**：
From part b(i):
$$
A=\begin{bmatrix}-3&-1\\1&2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=\begin{bmatrix}1&2\end{bmatrix},\quad D=0
$$
**Step 1**: form $sI-A$:
$$
sI-A=\begin{bmatrix}s+3&1\\-1&s-2\end{bmatrix}
$$
**Step 2**: find the **determinant**:
$$
\det(sI-A)=(s+3)(s-2)-(1)(-1)=s^{2}+s-6+1=s^{2}+s-5
$$
**Step 3**: write the **inverse** (adjoint matrix over determinant):
$$
(sI-A)^{-1}=\frac{1}{s^{2}+s-5}\begin{bmatrix}s-2&-1\\1&s+3\end{bmatrix}
$$
**Step 4**: **multiply by $B$**, then by $C$, and add $D=0$:
$$
(sI-A)^{-1}B=\frac{1}{s^{2}+s-5}\begin{bmatrix}s-2\\1\end{bmatrix},\qquad C(sI-A)^{-1}B+D=\frac{1\cdot(s-2)+2\cdot1}{s^{2}+s-5}
$$
Hence the **transfer function** is
$$
G(s)=\frac{Y(s)}{U(s)}=\frac{s}{s^{2}+s-5}
$$

**说明**：
- 四个元素都要变号再配 $s$：$A$ 的 $-3$ 变成 $s+3$，$-1$ 变成 $1$，$1$ 变成 $-1$，$2$ 变成 $s-2$。
- 取 $s=1$ 核对：公式给出 $G(1)=\dfrac{1}{1+1-5}=-\dfrac{1}{3}$。
	沿 Figure 3b 算，$X_1=\dfrac{U-X_2}{4}$，$X_2=-X_1$，解得 $X_1=\dfrac{U}{3}$、$X_2=-\dfrac{U}{3}$，$Y=X_1+2X_2=-\dfrac{U}{3}$，两个结果相同。
- 分母的根是 $1.79$ 和 $-2.79$，有一个在右半平面，所以这个系统不稳定，(iii) 接着问的就是稳定性。

> [!note]- 延伸：2025 卷 Q3(a) 的三阶系统怎样求传递函数
> 卷面没有问这一步；三个状态时步骤不变，只是逆矩阵要用代数余子式（cofactor）算。
> 四个矩阵取自 2025 卷 Q3(a)：
> $$
> sI-A=\begin{bmatrix}s+3&0&1\\-0.5&s&0\\-1&-1&s-2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\\0\end{bmatrix},\quad C=\begin{bmatrix}0&1&1\end{bmatrix},\quad D=0
> $$
> $B$ 只有第一个元素不为零，$(sI-A)^{-1}B$ 就是逆矩阵的第一列，只要算第一行的三个代数余子式，记作 $\Delta_{11}$、$\Delta_{12}$、$\Delta_{13}$：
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

## C4 极点配置与状态反馈

这类题考过 1 问 5 分：2022 卷 Q2(a) 画图说明怎样把闭环极点放到指定位置，即极点配置（pole placement）；Tutorial C Q1(a) 和课件的无人机降落是同一套做法的完整计算，Tutorial C Q1(b) 问状态空间方法怎样用于设计。
五个步骤的来由回 [[C-III 状态反馈与观测器#3.1 五个步骤|C-III 3.1]] 看。

**怎么答**（以三阶为例）：
1. 把被控对象（plant）写成相变量形，分母 $s^{3}+a_2s^{2}+a_1s+a_0$ 的系数变号，填进 $A$ 的最后一行。
2. 加状态反馈（state feedback）$u=r-K\mathbf{x}$，闭环的特征多项式（characteristic polynomial）直接写成 $s^{3}+(a_2+k_3)s^{2}+(a_1+k_2)s+(a_0+k_1)$。
3. 由超调（overshoot）求阻尼比 $\zeta$，由调节时间（settling time）求 $\omega_n$，得到主导极点（dominant poles）$-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}$。
4. 定第三个极点：放到主导极点实部的 5～10 倍远，或者贴着零点放；三个因式乘开，得到期望的 $s^{3}+d_2s^{2}+d_1s+d_0$。
5. 同次幂的系数相等：$k_1=d_0-a_0$，$k_2=d_1-a_1$，$k_3=d_2-a_2$。
6. 只问思路时，先画带 $K$ 的结构图，再把第 1～5 步各写成一句。

### 2022 卷 Q2(a)：用状态反馈配置闭环极点的一般做法（5 分）

> Use an appropriate diagram to briefly describe the general design approach to place pole locations of a closed-loop system in state-space notation. [5]

**考场答案**：先画结构图，再写设计步骤：
![[答案 C 2022 卷 Q2a 状态反馈结构图.png]]
- **State feedback**: **every state variable is fed back to the input through its own gain**, $u=r-K\mathbf{x}$ with $K=[k_1\ k_2\ \cdots\ k_n]$.
- **Closed loop**: substituting $u$ into $\dot{\mathbf{x}}=A\mathbf{x}+Bu$ gives $\dot{\mathbf{x}}=(A-BK)\mathbf{x}+Br$, so the closed-loop poles are the **eigenvalues of $A-BK$**.
- **Design steps**:
	1. Represent the plant in **phase-variable form**.
	2. Feed back each phase variable to the input through a gain $k_i$.
	3. Find the **closed-loop characteristic equation** $\det(sI-A+BK)=0$, i.e. $s^{n}+(a_{n-1}+k_n)s^{n-1}+\dots+(a_0+k_1)=0$.
	4. Choose the **desired closed-loop poles** from the specification (overshoot, settling time) and write the **desired characteristic equation** $s^{n}+d_{n-1}s^{n-1}+\dots+d_0=0$.
	5. **Equate the coefficients** of the two equations to find the gains, $k_{i+1}=d_i-a_i$.
- With $n$ gains for $n$ coefficients, **all $n$ poles can be placed** at the chosen positions, provided that the plant is **controllable**.

**说明**：
- 图里要有四样东西：参考输入 $r$、被控对象内部的 $A$、$B$、$C$ 和积分器、从状态 $\mathbf{x}$ 引出的反馈线、增益 $K$。
	反馈线从 $\mathbf{x}$ 引出才是状态反馈；从 $y$ 引出就成了输出反馈，只有一个增益可调，极点只能沿根轨迹移动。
- 能控（controllable）的意思是输入能推动每一个状态；有推不动的状态，对应的极点就搬不动。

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

**考场答案**：
(i) Expanding, $(s+1)(s+3)(s+5)=s^{3}+9s^{2}+23s+15$, so in **phase-variable form**
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-15&-23&-9\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}8&0&0\end{bmatrix},\quad D=0
$$
Each state is fed back to the input, $u=r-k_1x_1-k_2x_2-k_3x_3$:
![[答案 C Tutorial C Q1a 带状态反馈的信号流图.png]]
so only the **last row** of the system matrix changes:
$$
A-BK=\begin{bmatrix}0&1&0\\0&0&1\\-(15+k_1)&-(23+k_2)&-(9+k_3)\end{bmatrix}
$$
The **characteristic polynomial** is
$$
\det(sI-A+BK)=s^{3}+(9+k_3)s^{2}+(23+k_2)s+(15+k_1)
$$

(ii) **Damping ratio** for 10% overshoot:
$$
\zeta=\frac{-\ln0.1}{\sqrt{\pi^{2}+\ln^{2}0.1}}=\frac{2.3026}{\sqrt{9.8696+5.3019}}=0.59116
$$
**Natural frequency** for $T_s=1$ s:
$$
\omega_n=\frac{4}{T_s\zeta}=\frac{4}{1\times0.59116}=6.7664\ \text{rad/s}
$$
**Dominant pole pair**:
$$
s=-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}=-4\pm j5.458
$$
which are the roots of $s^{2}+2\zeta\omega_ns+\omega_n^{2}=s^{2}+8s+45.784=0$.

(iii) The **third pole** is at $s=10\times(-4)=-40$, so the **desired characteristic equation** is
$$
(s+40)(s^{2}+8s+45.784)=s^{3}+48s^{2}+365.8s+1831.4=0
$$

(iv) **Equating the coefficients** with (i):
- $s^{2}$: $9+k_3=48$, so $k_3=39$.
- $s^{1}$: $23+k_2=365.8$, so $k_2=342.8$.
- $s^{0}$: $15+k_1=1831.4$, so $k_1=1816.4$.

Hence $K=[k_1\ \ k_2\ \ k_3]=[1816.4\ \ 342.8\ \ 39]$.

极点搬动前后的位置，和加反馈前后的阶跃响应：
![[答案 C Tutorial C Q1a 极点与阶跃响应.png]]
左图灰叉是原来的三个极点，蓝叉是反馈以后的极点，第三个极点离虚轴 40，是主导极点的 10 倍。
右图灰线（不加反馈）要 4.5 s 才稳定，蓝线（加状态反馈）0.9 s 就稳定，超调 9.8%；两条曲线都已除以各自的终值。

**说明**：
- 增益的次序最容易写反：$k_1$ 配常数项，$k_3$ 配 $s^{2}$ 项。
- 第三个极点放到 10 倍远，对应的指数衰减快 10 倍，很快消失，响应由主导极点决定，用二阶公式算出的 $\zeta$、$\omega_n$ 才管用。
- (ii) 的中间结果留五位有效数字；$\omega_n$ 只留 6.77 的话，$k_1$ 会差 2 左右。
- 状态反馈只管极点，不管终值：$r=1$ 时 $y$ 的终值是 $\dfrac{8}{1831.4}=0.0044$；要让 $y$ 跟上 $r$，参考输入先乘 $\dfrac{1831.4}{8}=228.9$。

### Tutorial C Q1(b)：状态空间方法怎样用于控制系统设计

> (b) How can state-space methods be used for control system design? [6]

**考场答案**：
- **Model the plant**: write it as $\dot{\mathbf{x}}=A\mathbf{x}+Bu$, $y=C\mathbf{x}+Du$, from the physical equations or from the transfer function.
	This **time-domain model** shows the **internal states** and handles **multiple-input, multiple-output (MIMO)** systems.
- **Analyse it**: the **eigenvalues of $A$ are the poles**, so they give the stability; check **controllability** and **observability**.
- **Translate the specification** (overshoot, settling time) into **desired closed-loop pole locations**.
- **Design state feedback** $u=r-K\mathbf{x}$: the system matrix becomes $A-BK$, and $K$ is found by **equating the coefficients** of its characteristic polynomial with the desired one, so **all the poles can be placed**.
- **Design an observer** if some states cannot be measured: it estimates them from $u$ and $y$, with poles **5–10 times faster** than the controller poles, and the controller uses $u=r-K\hat{\mathbf{x}}$.
- **Simulate and refine**: check the response, the **steady-state error** (add a reference gain or integral action) and the **control effort**, then adjust the poles.

**说明**：
- 6 分按六条各 1 分准备，次序就是一次设计从头到尾的次序。
- 要多写一句优点时，与根轨迹对比：输出反馈只有一个增益，极点只能沿根轨迹走；状态反馈有 $n$ 个增益，$n$ 个极点都能定。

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

**考场答案**：
**Step 1**: plant in **phase-variable form**. With $s(s+1)(s+4)=s^{3}+5s^{2}+4s$ and $20(s+5)=20s+100$:
$$
A=\begin{bmatrix}0&1&0\\0&0&1\\0&-4&-5\end{bmatrix},\quad B=\begin{bmatrix}0\\0\\1\end{bmatrix},\quad C=\begin{bmatrix}100&20&0\end{bmatrix},\quad D=0
$$
**Step 2**: **feed back each state**, $u=r-K\mathbf{x}$. The **closed-loop characteristic equation** is
$$
s^{3}+(5+k_3)s^{2}+(4+k_2)s+k_1=0
$$
**Step 3**: **dominant poles** from the specification:
$$
\zeta=\frac{-\ln0.095}{\sqrt{\pi^{2}+\ln^{2}0.095}}=\frac{2.3539}{3.9256}\approx0.6,\qquad \omega_n=\frac{4}{T_s\zeta}=\frac{4}{0.74\times0.6}\approx9\ \text{rad/s}
$$
$s=-\zeta\omega_n\pm j\omega_n\sqrt{1-\zeta^{2}}=-5.4\pm j7.2$, i.e. $s^{2}+10.8s+81=0$.
**Step 4**: the **third pole** is at $-5.1$, next to the zero at $-5$, so that it **nearly cancels the zero**. The **desired characteristic equation** is
$$
(s+5.1)(s^{2}+10.8s+81)=s^{3}+15.9s^{2}+136.08s+413.1=0
$$
**Step 5**: **equate the coefficients**: $k_3=15.9-5=10.9$, $k_2=136.08-4=132.08$, $k_1=413.1-0=413.1$, so
$$
K=\begin{bmatrix}413.1&132.08&10.9\end{bmatrix}
$$

反馈以后的极点，和阶跃响应的对比：
![[答案 C 无人机降落 极点与阶跃响应.png]]
左图的圆圈是零点 $-5$，蓝叉 $-5.1$ 几乎压在零点上。
右图灰线只把输出接回输入（$u=r-y$），极点在 $-0.22\pm j4.68$，高度来回摆；蓝线用状态反馈，超调 10.1%，0.66 s 稳定。

**说明**：
- 第三个极点不再放到 10 倍远，因为这个对象有零点 $-5$，而状态反馈搬不动零点。
	第三个极点若放在 $-54$，零点 $-5$ 会把超调推到 45.6%；放在 $-5.1$，极点与零点的作用几乎抵消，超调回到 10% 左右。
- 被控对象含积分环节 $\frac{1}{s}$，分母常数项 $a_0=0$，所以 $k_1$ 就等于期望的常数项。
- $C$ 不参与求 $K$；写 $C$ 时，分子 $20s+100$ 的系数从常数项写起，是 $[100\ \ 20\ \ 0]$。

## C5 观测器与状态空间设计思路

这类题考过 2 问 9 分：2022 卷 Q2(c) 定义可观测性（observability）、说明观测器（observer）的用途，2024 卷 Q3(c) 说明电动车同时调车速和能耗的设计思路；课件的无人机导航是观测器增益的完整计算。
观测器的结构回 [[C-III 状态反馈与观测器#4.2 照着模型算一份，再用输出的偏差纠正|C-III 4.2]] 看。

**怎么答**：
1. 问可观测性：先写定义（由一段有限时间内的输入和输出，能唯一求出初始状态），再写判别方法（可观测性矩阵满秩）。
2. 问观测器的用途：依次写为什么需要、观测器怎样算出估计值、误差怎样消失、估计值拿去做什么。
3. 问设计思路：依次写选状态和输入输出、建模、查能控与能观、设计 $K$、补观测器并仿真，每一步都写到题目给的对象上。
4. 求观测器增益 $L$：被控对象写成能观标准形（observer canonical form），$A-LC$ 的第一列是 $-(a_2+l_1)$、$-(a_1+l_2)$、$-(a_0+l_3)$，与期望的特征多项式对系数。

### 2022 卷 Q2(c)：可观测性的定义与观测器的用途（4 分）

> Define the concept of observability and explain how observers are used in the context of control system design. [4]

**考场答案**：
- **Observability**: a system is **observable** if its **initial state** $\mathbf{x}(t_0)$ **can be determined uniquely from the input $u(t)$ and the output $y(t)$ measured over a finite time interval**.
	The test is that the observability matrix, with rows $C,\ CA,\ \dots,\ CA^{n-1}$, has **full rank $n$**.
- **Why observers are needed**: state feedback $u=r-K\mathbf{x}$ needs every state, but some states **cannot be measured** (no sensor, too costly or too noisy).
- **How an observer works**: it is a **model of the plant that runs in parallel with the plant** and receives the same input $u$; the **output error $y-\hat{y}$ is fed back through a gain $L$** to correct it:
	$\dot{\hat{\mathbf{x}}}=A\hat{\mathbf{x}}+Bu+L(y-\hat{y})$, so the error $\mathbf{e}=\mathbf{x}-\hat{\mathbf{x}}$ obeys $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$ and **decays to zero**.
- **Use in design**: the controller uses the **estimated states**, $u=r-K\hat{\mathbf{x}}$; the observer poles are placed about **5–10 times faster** than the controller poles, which is possible only if the plant is **observable**.

可以在答案旁边画出这张图：
![[答案 C 2022 卷 Q2c 观测器与状态反馈.png]]
绿色是真实的被控对象，紫色是观测器和纠正用的 $L$，蓝色是用估计值做的状态反馈。

**说明**：
- 定义里三个词缺一不可：有限时间、由输入和输出、唯一求出初始状态；只写"状态能被测量"不对，能直接测到就不需要观测器了。
- 这里的 $L$ 是观测器增益，与开环传递函数 $L(s)$ 只是同一个字母。
	看得见和看不见的状态各长什么样，回 [[C-III 状态反馈与观测器#4.4 可观测性|C-III 4.4]] 看。

### 2024 卷 Q3(c)：电动车同时调车速和电池能耗的设计思路（5 分）

> You are tasked with designing a state-space control system for an electric vehicle (EV) that must simultaneously regulate both the vehicle's speed and battery energy consumption.
> Explain your approach to solving this. [5]

**考场答案**：
1. **Define the states, input and outputs.**
	States: vehicle **speed** $v$, motor **current** $i$ and battery **state of charge** $q$; input $u$: the **motor drive command** (driving or regenerative braking); outputs: the **speed** and the **energy use** (battery power).
	One model with **several outputs** is why state space suits this problem.
2. **Build the model**: use Newton's second law for the vehicle, the motor circuit equation and the battery discharge equation, **linearise** them about the cruising speed, and write $\dot{\mathbf{x}}=A\mathbf{x}+Bu$, $y=C\mathbf{x}+Du$.
3. **Check controllability and observability**, so that the input can influence every state and every state can be found from the measurements.
4. **Design the state feedback** $u=r-K\mathbf{x}$: use **pole placement** to meet the speed specification, or **LQR (optimal control)** to **balance speed and energy**.
	LQR chooses $K$ to minimise $J=\int\left[q_1(v-v_{ref})^{2}+q_2i^{2}+\rho u^{2}\right]dt$: a larger $q_1$ gives tighter speed control, larger $q_2$ and $\rho$ save battery energy.
5. **Estimate, simulate and tune**: use an **observer** to estimate states that are not measured directly (e.g. the state of charge), **simulate a driving cycle** with hills and wind, check the current and battery limits, and **adjust the weights** until both targets are met.

整体结构可以画成这样，放在答案旁边：
![[答案 C 2024 卷 Q3c 电动车控制结构.png]]

**说明**：
- 这道题的关键是两个目标互相冲突：跟车速跟得越紧，电机电流越大，耗电越多；答案里要写出怎样取舍，也就是第 4 条的权重。
- LQR 是线性二次型调节器（linear quadratic regulator）：把车速误差和耗电各乘一个权重加成一个总代价，再求使总代价最小的 $K$。
- 不写 LQR 也可以：第 4 条只写极点配置，再补一句"极点放得越快，控制量越大、越耗电，所以在满足车速指标的前提下选较慢的极点"：
	Faster poles need a larger control effort and more battery energy, so choose the **slowest poles that still meet the speed specification**.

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

**考场答案**：
**Step 1**: plant in **observer canonical form**. With $(s+1)(s+2)(s+5)=s^{3}+8s^{2}+17s+10$:
$$
A=\begin{bmatrix}-8&1&0\\-17&0&1\\-10&0&0\end{bmatrix},\quad B=\begin{bmatrix}0\\1\\4\end{bmatrix},\quad C=\begin{bmatrix}1&0&0\end{bmatrix}
$$
**Step 2**: the estimation error obeys $\dot{\mathbf{e}}=(A-LC)\mathbf{e}$, with
$$
A-LC=\begin{bmatrix}-(8+l_1)&1&0\\-(17+l_2)&0&1\\-(10+l_3)&0&0\end{bmatrix}
$$
so the **observer characteristic equation** is $s^{3}+(8+l_1)s^{2}+(17+l_2)s+(10+l_3)=0$.
**Step 3**: **desired observer poles**. The controlled loop $s^{2}+2s+5=0$ has poles $-1\pm j2$; **10 times faster** means $-10\pm j20$, i.e. $s^{2}+20s+500=0$.
The **third pole** is at $10\times(-10)=-100$.
**Step 4**: the **desired characteristic equation** is
$$
(s+100)(s^{2}+20s+500)=s^{3}+120s^{2}+2500s+50000=0
$$
**Step 5**: **equate the coefficients**: $l_1=120-8=112$, $l_2=2500-17=2483$, $l_3=50000-10=49990$, so
$$
L=\begin{bmatrix}112\\2483\\49990\end{bmatrix}
$$

控制器极点与观测器极点的位置：
![[答案 C 无人机导航 观测器极点.png]]
蓝叉是控制器的极点，紫叉是观测器的极点；"快 10 倍"就是沿同一条射线把极点推到离原点 10 倍远，阻尼比不变。

**说明**：
- $s^{2}+20s+500$ 也可以直接换元得到：把 $s^{2}+2s+5=0$ 里的 $s$ 换成 $\frac{s}{10}$，两边乘 100。
	只把系数 2 和 5 各乘 10 写成 $s^{2}+20s+50$，是常见的错。
- 用能观标准形，是因为 $C=[1\ \ 0\ \ 0]$ 让 $LC$ 只占第一列，每个 $l_i$ 只改特征多项式的一个系数；$B$ 不参与求 $L$。
- $L$ 的数值很大，测量噪声也会跟着放大，所以观测器一般只取快 5～10 倍，不再往上加。

## C6 根轨迹与 Nyquist 判据

这类题四份卷没有考过，只有 Tutorial C Q2(d) 一问：根轨迹（root locus）与 Nyquist 判据（Nyquist criterion）有哪些相同点。
根轨迹怎样穿过虚轴，回 [[A-III 增益、根轨迹与系统特性#5.2 虚轴穿越：找临界增益与振荡频率|A-III 5.2]] 看。

**怎么答**：题目只问相同点，4 分写四条：都从开环传递函数出发，都用同一个特征方程，都看增益 $K$ 的影响，都能看出离不稳定还有多远。

### Tutorial C Q2(d)：根轨迹与 Nyquist 判据的相同点

> (d) Explain briefly the similarities between the Root locus technique and Nyquist criterion. [4]

**考场答案**：
- **Same information**: both use the **open-loop transfer function** $KG(s)H(s)$ to find the **stability of the closed loop**, without factorising the closed-loop characteristic polynomial.
- **Same equation**: both are based on the **characteristic equation** $1+KG(s)H(s)=0$, i.e. $KG(s)H(s)=-1$: **magnitude 1 and angle $180^{\circ}(2k+1)$**.
- **Same use**: both are **graphical methods** that show the **effect of the gain $K$** and give the **range of $K$ for stability**.
	The root locus **crosses the imaginary axis** at the same $K$ and $\omega$ for which the Nyquist plot **passes through the point $-1$**; e.g. $K=4$, $\omega=1$ rad/s for $KG(s)H(s)=\dfrac{K}{(s+1)^{4}}$.
- **Relative stability**: both show **how close the system is to instability** (distance of the poles from the imaginary axis; distance of the Nyquist plot from $-1$, i.e. gain and phase margins), so both are used to **choose $K$ or design a compensator**.

答案里的例子 $KG(s)H(s)=\dfrac{K}{(s+1)^{4}}$，两种方法各画一张图，同一个 $K$ 用同一种颜色：
![[答案 C Tutorial C Q2d 根轨迹与 Nyquist 图.png]]
左图是根轨迹：$K=2$ 时闭环极点都在左半平面，$K=4$ 时有一对极点正好落在虚轴的 $\pm j$ 上，$K=8$ 时这一对极点进了右半平面。
右图是 Nyquist 图：$K=2$ 的曲线没有绕到 $-1$，$K=4$ 的曲线正好穿过 $-1$，$K=8$ 的曲线把 $-1$ 包了进去。

**说明**：
- Nyquist 图的画法：把 $s=j\omega$ 代进开环传递函数，$\omega$ 从 0 增大到无穷，算出的复数在平面上走出一条曲线（右图的实线），虚线是实线关于实轴的镜像。
- Nyquist 判据的读法：开环极点全在左半平面时，曲线不绕 $-1$，闭环就稳定；绕了 $-1$，闭环就不稳定。
- 为什么盯着 $-1$：曲线穿过 $-1$，说明有一个 $s=j\omega$ 满足 $KG(s)H(s)=-1$，也就是满足特征方程，闭环极点正好落在虚轴上；根轨迹看到的是同一件事。
- 心算核对例子：$s=j$ 时 $(1+j)^{4}=(\sqrt{2})^{4}\angle180^{\circ}=-4$，所以 $K=4$ 时 $\dfrac{K}{(s+1)^{4}}=-1$。
