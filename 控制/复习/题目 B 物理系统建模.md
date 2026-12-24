---
status: 已完成
---

# 题目 B 物理系统建模

> [!info] 这一篇讲什么
> 看到一个机械装置、一个电路，怎样写出方程，再求出传递函数。
> 每一类题先把用到的知识讲清楚，再一步步做出来，不看讲义也能做题。
> 绿色框里是英文考场答案，加粗的短语是得分要点，方框框住的是最后结果。
> 四份卷里这些题合计 74 分。
> 题型按讲解的先后排，B3 的运放要用到 B2 的阻抗。

## 题目一览

| 题型 | 考过的题 | 共几分 |
| --- | --- | --- |
| B1 机械系统：受力图、运动方程与传递函数 | 2022 卷 Q3 20 分；2025 卷 Q2(a) 15 分；2023 卷 Q3(a) 5 分；Tutorial B Q2 | 40 |
| B2 电路的微分方程与传递函数 | 2024 卷 Q2(b)(i) 6 分、(ii) 3 分 | 9 |
| B3 运放电路 | 2023 卷 Q2(b)(i)–(v) 17 分；Tutorial B Q1 | 17 |
| B4 线性化 | 2025 卷 Q2(b) 5 分；课件的非线性电阻例题 | 5 |
| B5 建模的目的与系统辨识 | 2023 卷 Q2(a) 3 分；课件的呼吸机讨论题 | 3 |

## B1 机械系统：受力图、运动方程与传递函数

三份卷考过，共 40 分，是 Part B 分值最高的一类。
题目给一张装置图，要三样东西：受力图，运动方程，传递函数。

### 三种元件各出多大的力

装置再复杂，也只有三种元件：
![[B-I 三种元件.png]]
- **弹簧**（spring）：力等于弹簧常数 $k$ 乘伸长的长度，拉得越长，往回拉得越用力。
- **阻尼器**（damper，也叫 dashpot）：力等于阻尼系数 $b$ 乘两端的速度差。
	它像装满油的打气筒，拉得越快越费力，停住不动就没有力。
	两个面贴着滑动的**黏性摩擦**（viscous friction），也按阻尼器算。
- **质量**（mass）：合力等于质量乘加速度，这就是**牛顿第二定律**（Newton's second law）。

> 字母上面一个点表示求一次导：$x$ 是位移，$\dot{x}$ 是速度，$\ddot{x}$ 是加速度。

弹簧和阻尼器的力，只看两端的差：
![[B-I 只看两端之差.png]]
第二行，弹簧两端都往右移 3 cm，长度没有变，力是零。
第三行，右端多走了 2 cm，才有力。

把正在分析的质量叫"自己"，元件另一头接着的叫"对方"。
所以弹簧力是 $k$ ×（自己的位移 − 对方的位移），阻尼力是 $b$ ×（自己的速度 − 对方的速度）。
对方是墙时，墙不动，就只剩 $kx$ 和 $b\dot{x}$。

### 画受力图的四步

**受力图**（free-body diagram）是把一个质量单独取出来，画出作用在它上面的所有力。

1. **定正方向**：和题图里位移的箭头一致。
2. **数力**：质量和周围有几处相连，就有几个力，再加上外力。
3. **定每个力的方向**：假设质量往正方向动，弹簧和阻尼器都会往回拉，所以箭头朝反方向。
4. **写牛顿第二定律**：正方向的力减去反方向的力，等于质量乘加速度。

第 3 步的假设不会出错。
质量实际往反方向动时，$x$ 或 $\dot{x}$ 是负数，力自动就反过来，方程不用改。

### 2023 卷 Q3(a)：竖直的质量-弹簧-阻尼（5 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (a) Draw a free body diagram and write down the equations of motion for the mass. [5]

左边是原图，右边是要画的受力图：
![[答案 B 2023 卷 Q3a 受力图.png]]

**定正方向。** 题图里 $u(t)$ 和 $y(t)$ 都朝下，所以向下为正。

**数力。** 质量上面接弹簧，下面接阻尼器，还有外力 $u$，一共三个力。

**定方向。** 假设质量往下动：
- 上面的弹簧被拉长 $y$，把质量往上拉，$ky$ 向上。
- 下面的阻尼器被压短，把质量往上顶，$b\dot{y}$ 也向上。
	阻尼器装在下面，很容易错画成向下。
	记住阻尼力总是和速度的方向相反。
- 外力 $u$ 向下。

**重力为什么不画？** 题目写明位移从平衡位置（equilibrium position）量起。
质量静止挂着的时候，弹簧已经伸长了一点，这一点拉力正好托住重力。
以后只看多出来的力，重力就不用再写。
答案里要用一句话交代。

**写方程。** 向下的力减去向上的力：
$$
m\ddot{y}=u-ky-b\dot{y}\quad\Longrightarrow\quad m\ddot{y}+b\dot{y}+ky=u
$$

> [!success] 考场答案
> 先画上图右半的受力图，再写：
> - Take **downward as positive**, the direction of $u(t)$ and $y(t)$.
> - **Applied force $u(t)$, downward**.
> - **Spring force $ky$, upward**: when the mass moves down by $y$, the spring above it is stretched and pulls it back.
> - **Damper force $b\dot{y}$, upward**: it always opposes the velocity of the mass.
> - The displacement is measured from the **equilibrium position**, where the spring already balances the weight, so $mg$ does **not appear**.
> - **Newton's second law**: $m\ddot{y}=u(t)-ky-b\dot{y}$, i.e. $\boxed{m\ddot{y}+b\dot{y}+ky=u(t)}$.

### 从运动方程到传递函数

**传递函数**（transfer function）是输出的拉普拉斯变换除以输入的拉普拉斯变换。
装置从静止开始时，每求一次导，变换以后就是乘一个 $s$。
"从静止开始"叫**零初始条件**（zero initial conditions），答案里要写出来。

刚才的方程里，$\ddot{y}$ 换成 $s^{2}Y$，$\dot{y}$ 换成 $sY$：
$$
(ms^{2}+bs+k)\,Y(s)=U(s)\quad\Longrightarrow\quad\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
$$

算完核对两处，很快：
- 分母每一项的系数都是正的。
	出现负号，就是有一支箭头画反了。
- 令 $s=0$，得到的是"输入一直不变，装置停下来以后"输出与输入之比。
	乘 $s$ 就是求导，停下来以后导数都是零。
	这里是 $\dfrac{1}{k}$：用恒力 $u$ 推着，最后弹簧伸长 $\dfrac{u}{k}$，对得上。

### 2025 卷 Q2(a)：小车上的弹簧-质量-阻尼（15 分）

> (a) A spring-mass-dashpot system is mounted on a massless cart as shown in Figure 2a.
> In this system, take $x(t)$ and $y(t)$ as the input and output displacements, respectively.
> (i) Draw a free-body diagram for mass, $M_1$. [2]
> (ii) Applying Newton's second law to the system, obtain a differential equation model for the system with mass $M_1$. [2]
> (iii) Hence, obtain the transfer function of the system, $Y(s)/X(s)$. [4]
> (iv) What assumption did you make in your above calculations? [1]
> (v) If a force of, $F$ = 1 N applied on $M_1$ (same direction as $y(t)$) and the friction between the system with $M_1$ and that with mass $M_2$ is 1 Ns/m, redraw the free-body diagram for mass, $M_1$.
> Now, take $M_2$ = 1 kg.
> Also, draw the same for $M_2$. [4]
> (vi) Obtain a differential equation model for the system with mass $M_1$. [2]

卷面上的 Figure 2a：
![[真题 2025 卷 Figure 2a.png]]

和上一题不同：这里没有力直接推 $M_1$，输入是小车的位移 $x$。
小车往右走，靠弹簧和阻尼器把 $M_1$ 带着走。
弹簧的另一头接在小车上，小车也会动，所以弹簧的伸长是两个位移之差 $y-x$，不是 $y$。

**(i) $M_1$ 的受力图**
![[答案 B 2025 卷 Q2a 受力图.png]]
向右为正，假设 $M_1$ 比小车走得多，也走得快。
弹簧被拉长 $y-x$，阻尼器被拉开的速度是 $\dot{y}-\dot{x}$，两个都把 $M_1$ 往左拉。
水平方向只有这两个力。

> [!success] 考场答案 (i)，2 分
> 先画上图右半的受力图，再写：
> - Take **right as positive** and assume $M_1$ moves further and faster than the cart ($y>x$, $\dot{y}>\dot{x}$).
> 	The spring and the dashpot are then **being stretched**, and both **pull $M_1$ back to the left**.
> - **Spring force $k(y-x)$, to the left**.
> - **Dashpot force $b(\dot{y}-\dot{x})$, to the left**.
> - The weight and the normal reaction cancel, so only the horizontal forces are drawn.

**(ii) 微分方程**

两个力都朝反方向，所以都是负的：$M_1\ddot{y}=-k(y-x)-b(\dot{y}-\dot{x})$。
图上 $M_1=1$ kg，$k=1$ N/m，$b=1$ Ns/m，代进去，再把含 $y$ 的项移到左边，含 $x$ 的留在右边。

> [!success] 考场答案 (ii)，2 分
> - **Newton's second law**: $M_1\ddot{y}=-k(y-x)-b(\dot{y}-\dot{x})$.
> - With $M_1=1$ kg, $k=1$ N/m and $b=1$ Ns/m: $\boxed{\ddot{y}+\dot{y}+y=\dot{x}+x}$.

**(iii) 传递函数**

求导换成乘 $s$，左边提出 $Y$，右边提出 $X$，再相除。

核对：令 $s=0$ 得 1。
小车停在新位置以后，$M_1$ 最后也走了同样远，对得上。

> [!success] 考场答案 (iii)，4 分
> - **Laplace transform with zero initial conditions**:
> 	$s^{2}Y(s)+s\,Y(s)+Y(s)=s\,X(s)+X(s)$.
> - Collect terms: $(s^{2}+s+1)\,Y(s)=(s+1)\,X(s)$.
> - $\boxed{\dfrac{Y(s)}{X(s)}=\dfrac{s+1}{s^{2}+s+1}}$; in symbols it is $\dfrac{bs+k}{M_1s^{2}+bs+k}$.
> - **Check**: at $s=0$ the ratio is 1; when the cart stops at a new position, $M_1$ finally moves by the same distance.

**(iv) 用了什么假设**

求传递函数时，把求导换成乘 $s$，用的就是零初始条件，这一条必写。
另外还默认了 $M_1$ 和小车之间没有摩擦，元件是线性的。

> [!success] 考场答案 (iv)，1 分
> - **All initial conditions are zero** (the cart and $M_1$ are at rest before the input is applied).
> 	The **friction between $M_1$ and the cart is neglected**, and the spring and dashpot are **linear**.

**(v) 加上外力和摩擦，画两张受力图**
![[答案 B 2025 卷 Q2a 受力图 加外力和摩擦.png]]
多了两样：向右的外力 $F=1$ N；$M_1$ 和小车台面之间的摩擦，系数 1 Ns/m，图上记作 $b_f$。
题目还让小车有了质量，$M_2=1$ kg，所以小车也要画一张受力图。
	(vi) 只问 $M_1$ 的方程，用不到 $M_2$。

先看 $M_1$：外力向右；弹簧力、阻尼力照旧向左；摩擦力看两个面的速度差，也向左。

再看小车 $M_2$：作用力和反作用力大小相等、方向相反（Newton's third law）。
$M_1$ 受的弹簧力、阻尼力、摩擦力，小车都受到一份，全部反过来向右。
最容易漏的是弹簧力和阻尼力：它们的左端接在小车的挡板上，所以小车也受力。

> [!success] 考场答案 (v)，4 分
> 先画上图下半的两张受力图，再写：
> - **On $M_1$**: the **applied force $F=1$ N to the right**; the spring force $k(y-x)$, the dashpot force $b(\dot{y}-\dot{x})$ and the **friction force $b_f(\dot{y}-\dot{x})$**, all **to the left**.
> 	Here $b_f=1$ Ns/m is the friction coefficient between $M_1$ and $M_2$.
> - **On $M_2$**: by **Newton's third law** the same three forces act in the **opposite direction**, so $k(y-x)$, $b(\dot{y}-\dot{x})$ and $b_f(\dot{y}-\dot{x})$ are all **to the right**.
> - Assumptions: no external force acts on the cart itself, and the friction between the cart and the ground is neglected.

**(vi) 新的微分方程**

在 (ii) 的右边加上外力，再减去摩擦力。
阻尼器和摩擦的系数都是 1，合起来 $\dot{y}$ 前面是 2。

> [!success] 考场答案 (vi)，2 分
> - **Newton's second law for $M_1$**: $M_1\ddot{y}=F-k(y-x)-b(\dot{y}-\dot{x})-b_f(\dot{y}-\dot{x})$.
> - With the given values: $\boxed{\ddot{y}+2\dot{y}+y=2\dot{x}+x+1}$.

### 2022 卷 Q3：弹簧-阻尼悬架（20 分）

> An active suspension system can be developed using a spring-dashpot system as shown in Figure Q3.
> Spring constants are 2 N/m and 1 N/m, and viscous friction coefficients are each 1 Ns/m.
> Assume that displacements $x$, $y$, and $z$ are measured from their respective steady-state positions (A, B and C).
> (i) Draw a free body diagram at point B, clearly showing the value of each force in terms of $x$, $y$, and $z$. [6]
> (ii) Write down the equations of motion at point B. [2]
> (iii) Write down the equations of motion at point C following a similar approach as in parts (i) and (ii). [5]
> (iv) Obtain the transfer function, $Y(s)/X(s)$, assuming zero initial conditions. [7]

卷面上的 Figure Q3：
![[真题 2022 卷 Figure Q3.png]]

这道题没有质量块，只有 A、B、C 三个点。
A 的位移 $x$ 是输入，B 的位移 $y$ 是输出，C 的位移 $z$ 题目没有问，最后要消掉。

点没有质量，牛顿第二定律的右边是 $0$ 乘加速度，等于零。
所以**作用在一个点上的力，加起来等于零**。

**(i) B 点的受力图**
![[答案 B 2022 卷 Q3 受力图 B 点.png]]
B 点接着三个元件：上面有弹簧（2 N/m）和阻尼器（1 Ns/m），下面有阻尼器（1 Ns/m）。
向下为正。
假设 A 走得最多，B 其次，C 最少，那么夹在两点之间的元件都被压短，往两头顶：
- A、B 之间的弹簧被压短 $x-y$，把 B 往下顶，$2(x-y)$ 向下。
- A、B 之间的阻尼器也把 B 往下顶，$1(\dot{x}-\dot{y})$ 向下。
- B、C 之间的阻尼器把 B 往上顶，$1(\dot{y}-\dot{z})$ 向上。

6 分对应三个力，每个力写清大小和方向。
最容易漏的是 B 下面那个阻尼器。

> [!success] 考场答案 (i)，6 分
> 先画上图右半的受力图，再写：
> - Take **downward as positive** and assume A moves most and C least ($x>y>z$, $\dot{x}>\dot{y}>\dot{z}$), so every element between two points is **being compressed**.
> - **Spring A–B**: **$2(x-y)$, downward** (it pushes B down).
> - **Dashpot A–B**: **$1(\dot{x}-\dot{y})$, downward** (it also pushes B down).
> - **Dashpot B–C**: **$1(\dot{y}-\dot{z})$, upward** (it resists the downward motion of B).

**(ii) B 点的运动方程**

向下的减去向上的，等于零。
再把含 $x$ 的放左边，其余放右边，后面做变换更方便。

> [!success] 考场答案 (ii)，2 分
> - Point B has **no mass**, so the **forces at B balance** ($\sum F=0$):
> 	$2(x-y)+(\dot{x}-\dot{y})-(\dot{y}-\dot{z})=0$.
> - Rearranged: $\boxed{\dot{x}+2x=2\dot{y}+2y-\dot{z}}$.

**(iii) C 点**
![[答案 B 2022 卷 Q3 受力图 C 点.png]]
C 点只接着两个元件：上面的阻尼器把 C 往下顶；下面的弹簧（1 N/m）另一头固定在地面，被压短 $z$，把 C 往上顶。

> [!success] 考场答案 (iii)，5 分
> 先画上图右半的受力图，再写：
> - **Dashpot B–C**: **$1(\dot{y}-\dot{z})$, downward**, equal and opposite to its force on B.
> - **Spring C–ground**: **$1\cdot z$, upward**; its lower end is fixed, so its compression is $z$.
> - Point C also has **no mass**, so the **forces balance**: $(\dot{y}-\dot{z})-z=0$, i.e. $\boxed{\dot{y}=\dot{z}+z}$.

**(iv) 传递函数**

两条方程里有 $X$、$Y$、$Z$ 三个量，要的是 $Y$ 比 $X$，所以消去 $Z$：
1. 两条方程都做变换。
2. C 点的方程项数少，先从这里解出 $Z=\dfrac{s}{s+1}Y$。
3. 代进 B 点的方程 $(s+2)X=2(s+1)Y-sZ$，$Z$ 就没有了，$Y$ 前面是 $2(s+1)-\dfrac{s^{2}}{s+1}$。
4. 通分：$2(s+1)-\dfrac{s^{2}}{s+1}=\dfrac{2(s+1)^{2}-s^{2}}{s+1}$，分子展开是 $2s^{2}+4s+2-s^{2}=s^{2}+4s+2$。
5. 相除，得到 $\dfrac{Y}{X}$。

核对：令 $s=0$ 得 $\dfrac{1\times2}{2}=1$。
A 停在新位置以后，没有东西在动，两个阻尼器都不出力。
B 点受的力加起来是零，所以弹簧也不出力，长度不变，B 走得和 A 一样多。

> [!success] 考场答案 (iv)，7 分
> - **Laplace transform with zero initial conditions**.
> 	At B: $(s+2)\,X(s)=(2s+2)\,Y(s)-s\,Z(s)$.
> 	At C: $s\,Y(s)=(s+1)\,Z(s)$.
> - From C: $Z(s)=\dfrac{s}{s+1}\,Y(s)$.
> - **Eliminate $Z(s)$** in the equation at B: $(s+2)\,X(s)=\left[2(s+1)-\dfrac{s^{2}}{s+1}\right]Y(s)$.
> - Common denominator: $(s+2)\,X(s)=\dfrac{2(s+1)^{2}-s^{2}}{s+1}\,Y(s)=\dfrac{s^{2}+4s+2}{s+1}\,Y(s)$.
> - $\boxed{\dfrac{Y(s)}{X(s)}=\dfrac{(s+1)(s+2)}{s^{2}+4s+2}=\dfrac{s^{2}+3s+2}{s^{2}+4s+2}}$
> - **Check**: at $s=0$ the ratio is 1.
> 	For a constant $x$ the dashpots carry no force, so the 2 N/m spring carries no force either, and $y=x$.

### Tutorial B Q2(a)：三个质量，列方程不求解

> (a) Consider the translational mechanical system shown in Figure Q2a.
> (i) Write, but do not solve, the equations of motion for each mass in the system shown in Figure Q2a. [12]
> (ii) Now write the corresponding Laplace transform of the motion equation for each mass. [3]

Tutorial B 的 Figure Q2a：
![[Tutorial B Figure Q2a.png]]
$K$ 是弹簧常数，$f_v$ 是摩擦系数。
$M_3$ 压在 $M_1$ 和 $M_2$ 上面，$f_{v3}$、$f_{v4}$ 是它和下面两个质量之间的摩擦。

质量多了，就用一条规律来写。
每个质量一条方程：
**自己的质量 × 加速度，加上每个相连的元件一项"系数 ×（自己 − 对方）"，等于作用在自己身上的外力。**

以 $M_1$ 为例，数它和谁相连：
- 弹簧 $K_1$ 接墙，墙不动，$K_1x_1$。
- 弹簧 $K_2$ 接 $M_2$，$K_2(x_1-x_2)$。
- 摩擦 $f_{v1}$ 接地面，$f_{v1}\dot{x}_1$。
- 摩擦 $f_{v3}$ 接 $M_3$，$f_{v3}(\dot{x}_1-\dot{x}_3)$。

加起来：$M_1\ddot{x}_1+K_1x_1+K_2(x_1-x_2)+f_{v1}\dot{x}_1+f_{v3}(\dot{x}_1-\dot{x}_3)=0$。
$M_2$、$M_3$ 照样写，外力 $f(t)$ 作用在 $M_2$ 上，写在 $M_2$ 那条方程的右边。

核对：每条方程里，自己的系数都是正的，对方的系数都是负的。

> [!success] 考场答案
> (i) 三个质量各一张受力图、一条方程（12 分，每个质量按 4 分准备）：
> - Take **right as positive**.
> 	A spring force depends on the **relative displacement** of its two ends, and a friction force on the **relative velocity** of the two surfaces.
>
> **Mass $M_1$**，接着两根弹簧、两个摩擦面：
> ![[答案 B Tutorial B Q2a 受力图 M1.png]]
> 左半点亮的是接在 $M_1$ 上的元件，粗紫线是摩擦面；右半是受力图。
> - $M_1\ddot{x}_1=-K_1x_1-K_2(x_1-x_2)-f_{v1}\dot{x}_1-f_{v3}(\dot{x}_1-\dot{x}_3)$
> - $\boxed{M_1\ddot{x}_1+(f_{v1}+f_{v3})\dot{x}_1+(K_1+K_2)x_1-K_2x_2-f_{v3}\dot{x}_3=0}$
>
> **Mass $M_2$**，接着一根弹簧、两个摩擦面，外力 $f(t)$ 也作用在 $M_2$ 上：
> ![[答案 B Tutorial B Q2a 受力图 M2.png]]
> - $M_2\ddot{x}_2=f(t)-K_2(x_2-x_1)-f_{v2}\dot{x}_2-f_{v4}(\dot{x}_2-\dot{x}_3)$
> - $\boxed{M_2\ddot{x}_2+(f_{v2}+f_{v4})\dot{x}_2+K_2x_2-K_2x_1-f_{v4}\dot{x}_3=f(t)}$
>
> **Mass $M_3$**，只接着两个摩擦面：
> ![[答案 B Tutorial B Q2a 受力图 M3.png]]
> - $M_3\ddot{x}_3=-f_{v3}(\dot{x}_3-\dot{x}_1)-f_{v4}(\dot{x}_3-\dot{x}_2)$
> - $\boxed{M_3\ddot{x}_3+(f_{v3}+f_{v4})\dot{x}_3-f_{v3}\dot{x}_1-f_{v4}\dot{x}_2=0}$
>
> (ii) **Laplace transform with zero initial conditions**（3 分）：
> - $M_1$: $\left[M_1s^{2}+(f_{v1}+f_{v3})s+K_1+K_2\right]X_1(s)-K_2X_2(s)-f_{v3}s\,X_3(s)=0$
> - $M_2$: $-K_2X_1(s)+\left[M_2s^{2}+(f_{v2}+f_{v4})s+K_2\right]X_2(s)-f_{v4}s\,X_3(s)=F(s)$
> - $M_3$: $-f_{v3}s\,X_1(s)-f_{v4}s\,X_2(s)+\left[M_3s^{2}+(f_{v3}+f_{v4})s\right]X_3(s)=0$

### Tutorial B Q2(b)：去掉一个质量，求传递函数

> (b) If the system changed as shown in Figure Q2b, find the transfer function, $X_1(s)/F(s)$. [5]

Tutorial B 的 Figure Q2b：
![[Tutorial B Figure Q2b.png]]

少了 $M_3$，剩两条方程，未知数是 $X_1$ 和 $X_2$。
力作用在 $M_2$ 上，问的是 $X_1$，所以消去 $X_2$。
从 $M_1$ 的方程解 $X_2$ 最省事，因为它的右边没有外力。
代进 $M_2$ 的方程，两边乘 $K_2$，再相除。
题目没有要求展开，写成乘积的形式就可以停。

> [!success] 考场答案
> - Without $M_3$, $f_{v3}$ and $f_{v4}$, the equations of part (a) become, with **zero initial conditions**:
> 	$M_1$: $(M_1s^{2}+f_{v1}s+K_1+K_2)\,X_1(s)=K_2X_2(s)$.
> 	$M_2$: $(M_2s^{2}+f_{v2}s+K_2)\,X_2(s)-K_2X_1(s)=F(s)$.
> - From the first equation: $X_2(s)=\dfrac{M_1s^{2}+f_{v1}s+K_1+K_2}{K_2}\,X_1(s)$.
> - **Substitute** into the second equation and multiply by $K_2$:
> 	$\left[(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}\right]X_1(s)=K_2F(s)$.
> - $\boxed{\dfrac{X_1(s)}{F(s)}=\dfrac{K_2}{(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}}}$
> - **Check**: at $s=0$ the ratio is $\dfrac{K_2}{(K_1+K_2)K_2-K_2^{2}}=\dfrac{1}{K_1}$: a constant force finally stretches the spring $K_1$ by $F/K_1$.

> 讲义里的详细版：[[B-I 机械系统的数学模型#3.2 画受力图、写方程的四个步骤|受力图的四个步骤]]、[[B-I 机械系统的数学模型#4.1 输入是位移：推着支座走|输入是位移：推着支座走]]、[[B-I 机械系统的数学模型#4.2 没有质量的接头|没有质量的接头]]、[[B-I 机械系统的数学模型#5.2 对着图直接写方程|对着图直接写方程]]。

## B2 电路的微分方程与传递函数

2024 卷考过 2 问，共 9 分：列微分方程并写明假设，求传递函数。

### 三种元件，一条定律

![[B-II 三种元件.png]]
红色是电流，蓝色是电压：
- **电阻**（resistor）：$v=Ri$，电压和电流成正比。
- **电感**（inductor）：$v=L\dfrac{\mathrm{d}i}{\mathrm{d}t}$，电流变得越快，电压越高。
- **电容**（capacitor）：$i=C\dfrac{\mathrm{d}v}{\mathrm{d}t}$，电压变得越快，电流越大。

**基尔霍夫电压定律**（Kirchhoff's voltage law，KVL）：沿回路走一圈，电源的电压等于各个元件的电压之和。

### 2024 卷 Q2(b)(i)(ii)：LRC 电路（9 分）

> (b) Figure 2 illustrates an inductor-resistor-capacitor (LRC) circuit driven by a voltage input $V_i(t)$.
> i.) For the electrical circuit illustrated in Figure 2, derive an ordinary differential equation that relates the output voltage to the inductance $L$, resistance $R$, capacitance $C$, and the applied voltage $V_i(t)$.
> Clearly state any assumptions made during the derivation. [6]
> ii.) Derive the transfer function for the circuit presented in Figure 2. [3]

按原卷 Figure 2 重画的电路，标出了回路电流和各元件的电压：
![[答案 B 2024 卷 Q2b 电路图.png]]

**(i) 微分方程，6 分**

**先写假设。** 题目点名要写。
最要紧的一条是输出端不接负载：没有电流从输出端流走，同一个电流 $i$ 才会依次流过 $L$、$R$、$C$。
再写元件是理想的，数值不变。

**再写 KVL。** 输入电压等于三个元件的电压相加，电容的电压就是输出 $V_o$：$V_i=L\dfrac{\mathrm{d}i}{\mathrm{d}t}+Ri+V_o$。

**最后消去电流。** 题目要的是 $V_o$ 和 $V_i$ 的关系，方程里不能有 $i$。
用电容的关系，$i=C\dfrac{\mathrm{d}V_o}{\mathrm{d}t}$，再求一次导，$\dfrac{\mathrm{d}i}{\mathrm{d}t}=C\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}$，代进去就只剩 $V_i$ 和 $V_o$。

**(ii) 传递函数，3 分**

写一句零初始条件，求导换成乘 $s$，提出 $V_o$，再相除。

有一个很快的核对办法，把每个元件都看成电阻：
- 电感：$v=L\dfrac{\mathrm{d}i}{\mathrm{d}t}$ 变换以后是 $V=Ls\,I$，和 $V=RI$ 一个样子，相当于大小是 $Ls$ 的电阻。
- 电容：$i=C\dfrac{\mathrm{d}v}{\mathrm{d}t}$ 变换以后是 $V=\dfrac{1}{Cs}\,I$，相当于大小是 $\dfrac{1}{Cs}$ 的电阻。

$R$、$Ls$、$\dfrac{1}{Cs}$ 都叫**阻抗**（impedance）：
![[B-II RLC 分压.png|560]]
这个电路就是分压：输出占的比例，是电容的阻抗除以总阻抗。
分子、分母同乘 $Cs$，得 $\dfrac{1}{LCs^{2}+RCs+1}$，和由微分方程求出来的一样。

> [!success] 考场答案
> (i) 微分方程（6 分）：
> - **Assumptions**: $L$, $R$ and $C$ are **ideal, linear and constant**; the voltage source is ideal; the **output is open-circuit (no load current)**, so the **same current $i(t)$** flows through $L$, $R$ and $C$.
> - **Kirchhoff's voltage law**: $V_i(t)=L\dfrac{\mathrm{d}i}{\mathrm{d}t}+R\,i+V_o(t)$.
> - **Capacitor current**: $i=C\dfrac{\mathrm{d}V_o}{\mathrm{d}t}$, so $\dfrac{\mathrm{d}i}{\mathrm{d}t}=C\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}$.
> - **Substitute to eliminate $i$**: $\boxed{LC\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}+RC\dfrac{\mathrm{d}V_o}{\mathrm{d}t}+V_o=V_i(t)}$.
>
> (ii) 传递函数（3 分）：
> - **Laplace transform with zero initial conditions** (no initial capacitor voltage and no initial inductor current): $(LCs^{2}+RCs+1)\,V_o(s)=V_i(s)$.
> - $\boxed{\dfrac{V_o(s)}{V_i(s)}=\dfrac{1}{LCs^{2}+RCs+1}}$
> - **Check with impedances** (voltage divider): $\dfrac{1/(Cs)}{Ls+R+1/(Cs)}=\dfrac{1}{LCs^{2}+RCs+1}$.

> 这道题的 (iii) 问求频率响应，在 [[题目 A 反馈与稳定性#A6 频率响应|题目 A 的频率响应]]。
> 讲义里的详细版：[[B-II 电路与机电系统的数学模型#1.2 例：RLC 串联电路|例：RLC 串联电路]]。

## B3 运放电路

2023 卷一道大题考了 5 问，共 17 分。
Tutorial B 还有一道中间多一个节点的。

### 理想运放的两条规则

**运算放大器**（operational amplifier，op-amp，简称运放）有两个输入端，标 + 的叫同相端，标 − 的叫反相端。
它把两个输入端的电压差放大极多倍，再送到输出端。

理想运放接成负反馈（输出接回反相端）时，用两条规则就能算：
- **输入端不取电流**（no input current）。
	原因：输入端的阻抗极大，电流进不去。
- **两个输入端的电压相等**（virtual short）。
	同相端接地时，反相端也是 0 V，叫**虚地**（virtual earth）。
	原因：放大倍数极大，输出却只有几伏，两个输入端的差就只能几乎是零。

### 反相接法，一个公式

输入经过 $Z_i$ 接到反相端，输出经过 $Z_f$ 接回反相端，同相端接地，叫**反相接法**（inverting）：
![[B-II 反相接法.png]]
1. 反相端是 0 V，所以流过 $Z_i$ 的电流是 $\dfrac{V_i-0}{Z_i}$。
2. 反相端不取电流，这个电流只能全部流过 $Z_f$，所以它也等于 $\dfrac{0-V_o}{Z_f}$。
3. 两个相等，移项得：
$$
\frac{V_o}{V_i}=-\frac{Z_f}{Z_i}
$$

图的右半画的是沿路的电压，两个阻抗都用电阻：从 2 V 沿 $R_i$ 降到 0 V，再沿 $R_f$ 降到 −6 V。
电流相同，$R_f$ 是 $R_i$ 的 3 倍，降得也是 3 倍。

$Z$ 是阻抗：电阻是 $R$，电容是 $\dfrac{1}{Cs}$，串联就相加。

### 2023 卷 Q2(b)：两级运放电路（17 分）

> (b) An operational amplifier circuit is shown in Figure Q2a.
> The op-amp is ideal and the input and output voltages for the circuit are $e_i$ and $e$ respectively.
> (i) Using the impedance approach, obtain the transfer function, $E(s)/E_i(s)$. [3]

卷面上的 Figure Q2a：
![[真题 2023 卷 Figure Q2a.png]]

**(i) 第一级的传递函数，3 分**
![[答案 B 2023 卷 Q2b 第一级.png]]
就是反相接法。
输入支路只有 $R_1$，$Z_1=R_1$。
反馈支路是 $R_2$ 串 $C_2$，$Z_2=R_2+\dfrac{1}{C_2s}$，通分得 $\dfrac{R_2C_2s+1}{C_2s}$。
代进公式 $-\dfrac{Z_2}{Z_1}$。

写答案时，把两条规则和"电流相等"各写一行，不要直接甩出公式。

> [!success] 考场答案 (i)，3 分
> - **Ideal op-amp**: **no current enters its inputs**, and the inverting input is a **virtual earth (0 V)** because the non-inverting input is grounded.
> - **Impedances**: $Z_1=R_1$ and $Z_2=R_2+\dfrac{1}{C_2s}=\dfrac{R_2C_2s+1}{C_2s}$.
> - The **same current** flows through $Z_1$ and $Z_2$: $\dfrac{E_i(s)-0}{Z_1}=\dfrac{0-E(s)}{Z_2}$.
> - $\boxed{\dfrac{E(s)}{E_i(s)}=-\dfrac{Z_2}{Z_1}=-\dfrac{R_2C_2s+1}{R_1C_2s}}$

> (ii) Figure Q2a is now expanded as shown in Figure Q2b.
> Obtain the transfer function for the new circuit.
> Assume both op-amps are ideal and the overall input/output voltages of the system are $e_i$ and $e_o$. [4]

卷面上的 Figure Q2b：
![[真题 2023 卷 Figure Q2b.png]]

**(ii) 两级合起来，4 分**
![[答案 B 2023 卷 Q2b 两级.png]]
第二级也是反相接法，输入支路 $R_3$，反馈支路 $R_4$，传递函数是 $-\dfrac{R_4}{R_3}$。
两级首尾相接，传递函数相乘，两个负号抵消，得 $\dfrac{R_4(R_2C_2s+1)}{R_1R_3C_2s}$。
	能直接相乘，是因为理想运放的输出电压不受后面接什么东西影响。

把结果拆成两项，$\dfrac{R_2R_4}{R_1R_3}+\dfrac{R_4}{R_1R_3C_2}\cdot\dfrac{1}{s}$。
第一项是一个常数，叫比例；第二项乘 $\dfrac{1}{s}$，就是积分。
所以这个电路是一个 **PI 控制器**。

> [!success] 考场答案 (ii)，4 分
> - **Second stage** (inverting amplifier): $\dfrac{E_o(s)}{E(s)}=-\dfrac{R_4}{R_3}$.
> - An ideal op-amp has **zero output impedance**, so the second stage does not load the first one and the **two transfer functions multiply**: $\dfrac{E_o}{E_i}=\dfrac{E_o}{E}\cdot\dfrac{E}{E_i}$.
> - $\boxed{\dfrac{E_o(s)}{E_i(s)}=\dfrac{R_4\,(R_2C_2s+1)}{R_1R_3C_2s}}$ (the two minus signs cancel).
> - It can be written as $\dfrac{R_2R_4}{R_1R_3}+\dfrac{R_4}{R_1R_3C_2}\cdot\dfrac{1}{s}$, i.e. a **proportional-plus-integral (PI) controller**.

> (iii) Obtain the time response of the system to a unit impulse input.
> Take $R_1$ = $R_4$ = 1 Ω; $R_2$ = $R_3$ = 2 Ω and $C_2$ = 1 F. [5]

**(iii) 单位冲激响应，5 分**
1. 代入数值：$\dfrac{1\times(2s+1)}{1\times2\times1\times s}=\dfrac{2s+1}{2s}=1+\dfrac{0.5}{s}$。
2. **单位冲激**（unit impulse）的变换是 1，所以输出的变换就是传递函数自己。
3. 逐项变回时间：常数 1 对应冲激 $\delta(t)$；$\dfrac{0.5}{s}$ 对应 $0.5\,u(t)$，从 $t=0$ 起一直是 0.5。
	这里的 $u(t)$ 叫**单位阶跃**（unit step），$t<0$ 时是 0，$t>0$ 时是 1。
	最容易漏的是 $\delta(t)$：$s$ 的式子里的常数 1，变回来是一个冲激，不是数值 1。

画出来是这样：
![[答案 B 2023 卷 Q2b 冲激响应.png]]
$t=0$ 时跳一下，是比例作用把输入照搬到输出。
以后停在 0.5 V，是积分作用：单位冲激的面积是 1，积分以后一直是 1，乘 0.5 就是 0.5 V。

> [!success] 考场答案 (iii)，5 分
> - **Substitute the values**: $\dfrac{E_o(s)}{E_i(s)}=\dfrac{1\times(2s+1)}{1\times2\times1\times s}=\dfrac{2s+1}{2s}=1+\dfrac{0.5}{s}$.
> - **Unit impulse input**: $E_i(s)=1$, so $E_o(s)=1+\dfrac{0.5}{s}$.
> - **Inverse Laplace transform**, term by term: $1\to\delta(t)$ and $\dfrac{0.5}{s}\to0.5\,u(t)$, where $u(t)$ is the unit step.
> - $\boxed{e_o(t)=\delta(t)+0.5\,u(t)}$
> - **Meaning**: an impulse at $t=0$, followed by a **constant 0.5 V** for $t>0$, because the **integral term holds** its value after the impulse has gone.

> (iv) What conclusions can you make regarding the system's output for a unit ramp input, if you eliminate capacitor $C_2$ in part (iii). [3]

**(iv) 去掉 $C_2$，输入单位斜坡，3 分**
![[答案 B 2023 卷 Q2b 去掉 C2.png]]
去掉 $C_2$，按"换成一根导线"理解，反馈支路只剩 $R_2$。
答案第一行写明这个理解。
	如果理解成断开，运放就没有反馈了，输出一直停在电源电压上，题目没有意义。

**单位斜坡**（unit ramp）就是 $t$，变换是 $\dfrac{1}{s^{2}}$。
去掉 $C_2$ 以后，传递函数是 $\dfrac{R_2R_4}{R_1R_3}=\dfrac{2\times1}{1\times2}=1$。
输出和输入一模一样，也是单位斜坡，$e_o=t$。

题目问的是结论，所以和有 $C_2$ 时对比。
有 $C_2$ 时多一项 $\dfrac{0.5}{s}\cdot\dfrac{1}{s^{2}}=\dfrac{0.5}{s^{3}}$，变回来是 $0.25t^{2}$，输出越跑越快，离输入越来越远：
![[答案 B 2023 卷 Q2b 斜坡响应.png|520]]
结论：去掉电容，积分作用就没有了，只剩比例。

> [!success] 考场答案 (iv)，3 分
> - **Eliminating $C_2$** is taken as replacing it by a wire (short circuit), so $Z_2=R_2$.
> 	The circuit becomes a **pure gain**: $\dfrac{E_o(s)}{E_i(s)}=\dfrac{R_2R_4}{R_1R_3}=\dfrac{2\times1}{1\times2}=1$.
> - **Unit ramp input**: $E_i(s)=\dfrac{1}{s^{2}}$, so $E_o(s)=\dfrac{1}{s^{2}}$ and $\boxed{e_o(t)=t}$.
> - **Conclusion**: the output is **also a unit ramp, identical to the input**; there is **no integral action**, only proportional gain.
> - **With $C_2$** (for comparison): $E_o(s)=\left(1+\dfrac{0.5}{s}\right)\dfrac{1}{s^{2}}=\dfrac{1}{s^{2}}+\dfrac{0.5}{s^{3}}$ and $\dfrac{1}{s^{3}}\to\dfrac{t^{2}}{2}$, so $e_o(t)=t+0.25t^{2}$.
> 	This output **grows quadratically** and moves away from the input.
> 	In practice both outputs stop growing when the op-amp **saturates** at its supply voltage.

> (v) Evalaute how well the circuit shown in Figure Q2b performs in terms of temperature compensation when it operates over a range of temperatures. [2]

**(v) 温度补偿，2 分**
![[B-II 温度与电阻之比.png]]
**温度补偿**（temperature compensation）是说温度变了，电路的性能基本不变。
温度一变，电阻和电容的数值都会漂移，所以逐项看传递函数受不受影响：
- 比例增益 $\dfrac{R_2}{R_1}\cdot\dfrac{R_4}{R_3}$ 只有电阻之比。
	同样材料的两个电阻，升温以后变大同样的倍数，一除就抵消。
	这是好的一面。
- 积分增益里有 $R_1C_2$，零点 $-\dfrac{1}{R_2C_2}$ 里有 $R_2C_2$。
	两个都是乘积，不会抵消，会随温度漂移。
	这是差的一面。

题目的动词是 evaluate，好的、差的都写，最后一句总评。

> [!success] 考场答案 (v)，2 分
> - **Good for the gain**: the proportional gain $\dfrac{R_2}{R_1}\cdot\dfrac{R_4}{R_3}$ contains only **resistor ratios**; if the resistors have the **same temperature coefficient**, their changes **cancel**.
> - **Poor for the terms with $C_2$**: the integral gain $\dfrac{R_4}{R_3}\cdot\dfrac{1}{R_1C_2}$ and the zero $s=-\dfrac{1}{R_2C_2}$ depend on an **$RC$ product**, not a ratio, so they **drift with temperature**.
> - **Overall**: the circuit is only **partly temperature-compensated**; matched resistors and a low-drift capacitor would improve it.

### Tutorial B Q1(a)：两个节点的运放电路

> (a) Consider the operational-amplifier circuit shown in Figure Q1.
> Assume both op-amps are ideal and the input/output voltages are $e_i$ and $e_o$.
> R1, R2 and R3 are resistors and C1 and C2 are capacitors.
> (i) State two characteristics of an ideal operational amplifier that can be used to simplify the analysis of this circuit. [1]
> (ii) Taking the voltage at node A as $e_A$, determine expressions for the currents $i_1$, $i_2$, $i_3$, $i_4$ and $i_5$ in terms of circuit variables. [7]
> (iii) Determine an expression for $e_A$ in terms of $R_2$, $C_2$ and $e_o$. [1]
> (iv) Derive the transfer function, $E_o(s)/E_i(s)$ of the operational-amplifier circuit shown in Figure Q1. [5]
> (v) Determine the transfer function when R1 = R2 = 100 kΩ, R3 = 1 MΩ, C1 = 10 μF and C2 = 5 μF. [1]

Tutorial B 的 Figure Q1（题干写 both op-amps，图里只有一个运放，按一个作答）：
![[Tutorial B Figure Q1.png]]

反相端前面多了一个节点 A，不能直接套公式。
办法是**节点法**（node analysis），只用两句话：
- 流进一个节点的电流，等于流出这个节点的电流，这是**基尔霍夫电流定律**（Kirchhoff's current law，KCL）。
- 一条支路的电流，等于（箭尾的电压 − 箭头的电压）÷ 阻抗。

![[答案 B Tutorial B Q1 两个节点.png]]
橙色是节点 A 的四个电流，$i_1$ 流进，$i_2$、$i_3$、$i_4$ 流出。
蓝色是节点 B，$i_4$ 流进，$i_5$ 流出。

**(i)** 就写理想运放的两条规则。

**(ii)** 五个电流逐条套"箭尾减箭头，再除以阻抗"。
节点 B 是虚地，$e_B=0$。
$i_5$ 的箭尾是 0 V，箭头是 $e_o$，所以带负号。
漏掉这个负号，后面全错。

**(iii)** 节点 B 上 $i_4=i_5$，$\dfrac{e_A}{R_2}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$，乘 $R_2$ 就得到 $e_A$。

**(iv)** 节点 A 上 $i_1=i_2+i_3+i_4$，里面有 $E_i$、$E_A$、$E_o$ 三个量。
用 (iii) 的结果换掉 $E_A$，就只剩输入和输出。
最后两边同乘 $R_1R_3$，去掉小分式，再相除。

**(v)** 代入数值，分母的首项系数化成 1，再因式分解。

核对：$s=0$ 时电容都断开。
$C_2$ 断开，$R_2$ 里就没有电流，节点 A 也是 0 V，电路只剩 $R_1$ 和 $R_3$。
增益应该是 $-\dfrac{R_3}{R_1}=-10$；式子给出 $-\dfrac{2}{0.2}=-10$，对得上。

> [!success] 考场答案
> (i) 理想运放的两条特性（1 分）：
> - **Infinite open-loop gain**: with negative feedback the two inputs are at the **same voltage**, so here $e_B=0$ (**virtual earth**).
> - **Infinite input impedance**: **no current flows into the inputs**, so all of $i_4$ continues as $i_5$.
>
> (ii) 五个电流（7 分）：
> - In the $s$-domain each current equals (**voltage at the tail of the arrow − voltage at its head**) divided by the **impedance**; here $e_B=0$.
> - $i_1=\dfrac{e_i-e_A}{R_1}$
> - $i_2=\dfrac{e_A-e_o}{R_3}$
> - $i_3=C_1\dfrac{\mathrm{d}e_A}{\mathrm{d}t}$, in the $s$-domain $I_3=C_1s\,E_A$
> - $i_4=\dfrac{e_A-e_B}{R_2}=\dfrac{e_A}{R_2}$
> - $i_5=C_2\dfrac{\mathrm{d}(e_B-e_o)}{\mathrm{d}t}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$, in the $s$-domain $I_5=-C_2s\,E_o$
>
> (iii) 用输出表示 $e_A$（1 分）：
> - At **node B**, $i_4=i_5$: $\dfrac{e_A}{R_2}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$, so $\boxed{e_A=-R_2C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}}$, i.e. $E_A(s)=-R_2C_2s\,E_o(s)$.
>
> (iv) 传递函数（5 分）：
> - **Kirchhoff's current law at node A**, $i_1=i_2+i_3+i_4$, with **zero initial conditions**:
> 	$\dfrac{E_i-E_A}{R_1}=\dfrac{E_A-E_o}{R_3}+C_1s\,E_A+\dfrac{E_A}{R_2}$.
> - Collect the terms in $E_A$: $\dfrac{E_i}{R_1}=\left(C_1s+\dfrac{1}{R_1}+\dfrac{1}{R_2}+\dfrac{1}{R_3}\right)E_A-\dfrac{E_o}{R_3}$.
> - **Substitute** $E_A=-R_2C_2s\,E_o$:
> 	$\dfrac{E_i}{R_1}=-\left[R_2C_1C_2s^{2}+R_2C_2\left(\dfrac{1}{R_1}+\dfrac{1}{R_2}+\dfrac{1}{R_3}\right)s+\dfrac{1}{R_3}\right]E_o$.
> - Multiply both sides by $R_1R_3$:
> 	$R_3E_i=-\left[R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1\right]E_o$.
> - $\boxed{\dfrac{E_o(s)}{E_i(s)}=-\dfrac{R_3}{R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1}}$
>
> (v) 代入数值（1 分）：
> - $R_1R_2R_3C_1C_2=10^{5}\times10^{5}\times10^{6}\times10^{-5}\times5\times10^{-6}=5\times10^{5}$.
> - $C_2(R_1R_2+R_1R_3+R_2R_3)=5\times10^{-6}\times(10^{10}+10^{11}+10^{11})=1.05\times10^{6}$.
> - $\dfrac{E_o(s)}{E_i(s)}=-\dfrac{10^{6}}{5\times10^{5}s^{2}+1.05\times10^{6}s+10^{5}}$; divide by $5\times10^{5}$:
> 	$\boxed{\dfrac{E_o(s)}{E_i(s)}=-\dfrac{2}{s^{2}+2.1s+0.2}=-\dfrac{2}{(s+0.1)(s+2)}}$.

### Tutorial B Q1(b)(c)：实现时要考虑什么，电容是不是越大越好

> (b) What practical considerations should be taken into account if you were to implement the circuit described in part (a)? [3]
> (c) An engineer states:
> "Increasing capacitor values always improves system performance because it filters out more noise."
> Critically evaluate this statement using engineering reasoning. [2]

**(b)** 三条，每条都落在这个电路的数值上：
- 电容 5–10 μF 偏大，多半是电解电容，误差大，数值还随温度变。
- 电阻 1 MΩ 很大。
	运放输入端实际上有一点点电流（input bias current），流过大电阻就产生误差电压。
	两个输入端之间也差一点点电压（offset voltage），同样会带来误差。
- 增益是 10 倍，输入大一点，输出就碰到电源电压，再也上不去，叫**饱和**（saturation）。

**(c)** 那句话对一半。

对的一半：能通过的最高频率叫**截止频率**（cut-off frequency），从零到截止频率的一段叫**带宽**（bandwidth）。
电容越大，截止频率越低，确实滤掉更多高频噪声。

错的一半：电路也变慢了。
两个电容都加倍，极点从 $-0.1$、$-2$ 移到 $-0.05$、$-1$，$e^{pt}$ 变小得更慢。
放在反馈回路里还会多出滞后，更容易振荡。

critically evaluate 就是两面都写，最后下结论：要在滤噪声和速度之间折中。

> [!success] 考场答案
> (b) 三条，各 1 分：
> - **Component tolerance and temperature drift**: the poles are set by $RC$ products, and 5–10 μF capacitors are often electrolytic (about ±20 %, polarised, leaky), so the real poles **move away from the design values**; use close-tolerance resistors and film capacitors.
> - **Non-ideal op-amp**: **input bias current and offset voltage** give a DC error at the output, which is larger with resistors as high as 1 MΩ.
> - **Output saturation**: the DC gain is $-10$, so the input must stay below about **one tenth of the supply voltage**.
>
> (c) 先承认对的一半，再指出错的一半，最后下结论：
> - **Partly true**: larger capacitors **lower the cut-off frequency**, so more high-frequency noise is removed.
> - **Not always better**: the poles move towards the origin (doubling both $C_1$ and $C_2$ moves them from $-0.1$, $-2$ to $-0.05$, $-1$), so the **bandwidth falls and the response becomes slower**; inside a feedback loop the **extra phase lag reduces the stability margin**.
> - **Conclusion**: the statement is **not valid in general**; the capacitor value is a **trade-off between noise rejection and speed**, chosen so that the cut-off frequency lies just above the signal bandwidth.

> 讲义里的详细版：[[B-II 电路与机电系统的数学模型#3.2 反相接法|反相接法]]、[[B-II 电路与机电系统的数学模型#3.4 用运放搭 PID 控制器|用运放搭 PID 控制器]]、[[B-II 电路与机电系统的数学模型#3.5 PID 电路去掉一个电容|去掉一个电容]]、[[B-II 电路与机电系统的数学模型#3.6 温度变了会怎样|温度变了会怎样]]、[[B-II 电路与机电系统的数学模型#2.1 每个节点一条电流方程|节点法]]。

## B4 线性化

2025 卷考过 1 问，5 分：解释线性化的含义，列出步骤。

### 用切线代替曲线

传递函数只能用在线性系统上，也就是方程的每一项都是"系数 × 变量"。
真实的元件大多不是这样，力和位移、电压和电流的关系是一条弯的曲线。

好在系统平时只在某个位置附近小幅变化。
把曲线的一小段放大看，几乎就是直线：
![[B-III 放大镜.png]]
三格是同一条曲线，每一格把上一格的方框放大。
放大到 25 倍，黑色的曲线和蓝色的切线已经分不开。

所以办法是用**切线**代替曲线：
![[B-III 切线与偏差坐标.png]]
- 系统平时停在的位置叫**工作点**（operating point），图中的 A，横坐标是 $x_0$。
- 以后只看离工作点差多少，叫**小偏差**：$\delta x=x-x_0$，$\delta f=f(x)-f(x_0)$。
- 切线的斜率是 $m$，$\delta f\approx m\,\delta x$，又变回了"系数 × 变量"。

红色的一小段是误差，离工作点越远越大，所以线性化只在小偏差时才准。

### 2025 卷 Q2(b)：线性化的含义与步骤（5 分）

> (b) Explain what is meant by linearisation of a non-linear system, summarising the steps, which need to be taken to linearise a nonlinear system. [5]

题目要两样：含义和步骤。

**含义**写一句完整的话：在工作点附近、偏差很小时，用切线代替曲线，得到一个线性模型。
operating point 和 small deviations 两个短语都要出现。
再写式子 $\delta f\approx m\,\delta x$，旁边画一张小图。

**步骤**是六步，按先后记：
1. 列出非线性方程。
2. 令所有导数为零，求工作点。
	系统停住不动，导数就是零。
3. 写成工作点加小偏差，$x=x_0+\delta x$。
4. 用切线换掉弯的那一项，斜率在工作点上算。
	所以要先有工作点，才能做这一步。
5. 做拉普拉斯变换。
6. 整理成传递函数。

> [!success] 考场答案
> 先写含义，旁边画一张小图：
> ![[答案 B 线性化 切线.png|480]]
> - **Linearisation** is the **approximation of a nonlinear system by a linear model** that is valid for **small deviations about an operating point**: the nonlinear curve is **replaced by its tangent** at that point.
> - $\delta f=f(x)-f(x_0)\approx m\,\delta x$, where $m=\left.\dfrac{\mathrm{d}f}{\mathrm{d}x}\right|_{x=x_0}$ is the **slope at the operating point** and $\delta x=x-x_0$.
> - It is needed because **transfer functions** and the other linear methods apply only to **linear systems**.
>
> **Steps**:
> 1. Write the **nonlinear differential equation** of the system.
> 2. Find the **steady-state operating point** (set all derivatives to zero).
> 3. Introduce **small deviations** about the operating point: $x=x_0+\delta x$.
> 4. **Linearise** the nonlinear terms: Taylor series about $x_0$, keeping only the **first-order term** (the slope).
> 5. Take the **Laplace transform** of the linearised equation with zero initial conditions.
> 6. **Rearrange** to obtain the **transfer function**.

### 课件例题：含非线性电阻的电路

> Find the transfer function, $V_L(s)/V(s)$.
> Note, $v(t)$ is a small-signal source and nonlinear resistor $v-i$ relationship as $i_r=2e^{0.1v_r}$.

![[答案 B 非线性电阻电路.png]]
左边：电感 1 H、非线性电阻、20 V 电池、小信号源 $v(t)$ 串成一圈。
$v(t)$ 只在 0 附近小幅变化。
右边：电阻的曲线，红点是工作点，蓝线是切线。

照六步做一遍：

**第 1 步，列方程。** 电阻的关系是 $i=2e^{0.1v_r}$，反过来写成电压：两边除以 2 取对数，$0.1v_r=\ln\dfrac{i}{2}$，$v_r=10\ln\dfrac{i}{2}$。
沿回路一圈，电池和 $v$ 都推着电流往同一个方向走，所以相加：$v+20=L\dfrac{\mathrm{d}i}{\mathrm{d}t}+v_r$，$L=1$。

**第 2 步，求工作点。** 没有小信号，$v=0$；电流不变，导数是零。
剩下 $v_r=20$ V，电流是 $i_0=2e^{0.1\times20}=2e^{2}=14.78$ A。

**第 3 步，写成小偏差。** $i=i_0+\delta i$。
$i_0$ 是常数，求导以后没有了，所以 $\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$。

**第 4 步，换成切线。** $v_r=10\ln\dfrac{i}{2}$ 对 $i$ 求导是 $\dfrac{10}{i}$，在工作点上是 $\dfrac{10}{14.78}=0.677$，所以 $v_r\approx20+0.677\,\delta i$。
代回方程，两边的 20 正好抵消，剩下 $v=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}+0.677\,\delta i$。

**第 5 步，变换。** $(s+0.677)\,\delta I=V$。

**第 6 步，写传递函数。** 输出是电感的电压，$v_L=L\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$，变换是 $s\,\delta I$，所以 $\dfrac{V_L}{V}=\dfrac{s}{s+0.677}$。

最后的式子里如果还有 20，就是第 4 步忘了抵消。

> [!success] 考场答案
> 1. **Nonlinear equation**: from $i=2e^{0.1v_r}$, $v_r=10\ln\dfrac{i}{2}$.
> 	**Kirchhoff's voltage law** with $L=1$ H: $v(t)+20=\dfrac{\mathrm{d}i}{\mathrm{d}t}+10\ln\dfrac{i}{2}$.
> 2. **Operating point**: set $v(t)=0$ and $\dfrac{\mathrm{d}i}{\mathrm{d}t}=0$, so $v_r=20$ V and $i_0=2e^{0.1\times20}=2e^{2}=14.78$ A.
> 3. **Small deviation**: $i=i_0+\delta i$, so $\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$.
> 4. **Linearise the resistor**: the slope at $i_0$ is $\left.\dfrac{\mathrm{d}v_r}{\mathrm{d}i}\right|_{i_0}=\dfrac{10}{i_0}=\dfrac{10}{14.78}=0.677$ V/A, so $v_r\approx20+0.677\,\delta i$.
> 	The 20 V terms cancel: $\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}+0.677\,\delta i=v(t)$.
> 5. **Laplace transform** with zero initial conditions: $(s+0.677)\,\delta I(s)=V(s)$.
> 6. **Output**: $v_L=L\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$, so $V_L(s)=s\,\delta I(s)$ and $\boxed{\dfrac{V_L(s)}{V(s)}=\dfrac{s}{s+0.677}}$.
> 	The result is valid only for **small $v(t)$**, i.e. for currents close to 14.78 A.

> 讲义里的详细版：[[B-III 流体系统、齿轮与线性化#3.2 六个步骤：以单摆为例|六个步骤：以单摆为例]]、[[B-III 流体系统、齿轮与线性化#3.3 例：含非线性电阻的电路|例：含非线性电阻的电路]]。

## B5 建模的目的与系统辨识

2023 卷考过 1 问，3 分：解释系统辨识。

### 得到模型的两条路

![[B-I 建模的两条路.png]]
- 上面一条，由物理定律推。
	知道装置由哪些部件组成，逐个写方程。
	B1 到 B4 都是这样做的。
- 下面一条，由实验数据反推。
	给装置一个输入，记下输出，找一个传递函数，让算出来的曲线和测到的对得上。

第二条路就叫**系统辨识**（system identification）。
机理太复杂，或者参数查不到时，就用它。

图的最右边是建模的目的。
有了 $G(s)$，不用先造实物，就能预测输出（prediction）、比较几种方案（comparison）、设计控制器（design）。

### 2023 卷 Q2(a)：什么是系统辨识（3 分）

> (a) Briefly explain the term system identification. [3]

3 分写三句：是什么，怎么做，什么时候用。

怎么做，看这个例子：
![[B-I 系统辨识.png]]
左边：给车加 500 N 的力（橙线），记下车速（黑点）。
车速先快后慢地升，最后不变，这是一阶系统的样子，所以选一阶的传递函数 $\dfrac{K}{\tau s+1}$。
$K$ 和 $\tau$ 从曲线上读：
- 最后的车速是 $500K$。
- 升到最后车速的 63 % 所用的时间是 $\tau$，约 20 s。

再微调这两个数，直到蓝线穿过黑点。

右边：换一种没用过的输入再试一次，参数不改，蓝线仍然穿过黑点，说明模型可用。
这一步叫**验证**（validate），最容易漏写。
用同一组数据拟合，又用同一组数据检验，看不出模型换一种输入还准不准。

> [!success] 考场答案
> - **System identification** is the process of **building a mathematical model of a system from measured input–output data**, instead of deriving it from physical laws.
> - **Procedure**: apply a **known test input** (for example a step), **record the output**, choose a **model structure** (for example first order), **estimate the parameters** that best fit the data, and **validate** the model with a second set of data.
> - It is used when the **physics is too complex** or the **parameters are unknown**; the model is then used for simulation and controller design.

### 课件讨论题：便携呼吸机里哪两个子系统应当建模

> A biomedical engineering company is developing a portable ventilator for use in emergency and remote healthcare environments.
> The ventilator must deliver precise airflow to a patient while maintaining reliable operation and efficient battery usage.
> Before developing a control system for the ventilator, engineers must create mathematical models of the system.
> Identify two subsystems that should be modelled mathematically and explain why modelling each subsystem is important for controller design and overall system performance.

题干给了两个要求，正好对应两个子系统：
- 气流要准（precise airflow）→ 电动机和风机。
- 电池要省（efficient battery usage）→ 电池。

![[答案 B 呼吸机的两个子系统.png]]
每个子系统写三句：模型的输入、输出是什么；设计控制器时拿它做什么；对整台机器有什么好处。

电池电压一降，同样的控制信号只能让电动机转得慢一些。
这等于回路的增益变小了，控制器要补回来。

最后补一句两个子系统互相影响：电动机用的电流让电池电压下降，电池电压又决定电动机转多快，所以要放在一起仿真。

> [!success] 考场答案
> - **Subsystem 1: the electric motor and blower.**
> 	The model relates the **applied voltage** (input) to the **motor speed and airflow** (output).
> 	**Controller design**: this **transfer function** is needed to **choose the controller gains**, so that the airflow follows the required breathing pattern quickly, **without overshoot**, and the loop is **stable**.
> 	**Performance**: the response can be **simulated before hardware is built**, including disturbances such as a change in the patient's airway.
> - **Subsystem 2: the battery.**
> 	The model relates the **current drawn** (input) to the **terminal voltage and state of charge** (outputs).
> 	**Controller design**: the battery voltage **falls as the battery discharges** and when the motor draws a large current, which **changes the loop gain**; the controller must compensate to keep the airflow accurate.
> 	**Performance**: the model **predicts the operating time**, so the power consumption can be reduced and a low-battery warning given in time.
> - The two models are **coupled** (the motor current loads the battery, and the battery voltage drives the motor), so they should be simulated **together**.

> 讲义里的详细版：[[B-I 机械系统的数学模型#6 系统辨识：用实验数据反推模型|系统辨识：用实验数据反推模型]]、[[B-III 流体系统、齿轮与线性化#1.4 呼吸机给肺充气|呼吸机给肺充气]]。
