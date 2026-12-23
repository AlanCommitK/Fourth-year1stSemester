---
status: 已完成
---

# 题目 B 物理系统建模

> [!info] 这篇怎么用
> 学完讲义 B-I、B-II、B-III 以后，从题目出发复习：四份期末卷里出自 Part B 的小问（74 分），加上自测题（self-assessment）Tutorial B 和课件的两道练习，按题型分成五节。
> 每道题先放英文原题和分值，再放能照写在答卷上的英文考场答案；加粗的短语是得分要点，方框框住的是最后结果。
> 答案后面的中文说明只补理由和容易错的地方。
> 受力图里橙色是外力，蓝色是弹簧力，紫色是阻尼力和摩擦力；答卷上不用分颜色，每个力的方向和大小写对就行。

## 题目一览

| 题型 | 考过的题 | 共几分 | 回讲义哪一节看 |
| --- | --- | --- | --- |
| B1 机械系统：受力图、运动方程与传递函数 | 2022 卷 Q3 20 分；2025 卷 Q2(a) 15 分；2023 卷 Q3(a) 5 分；Tutorial B Q2 | 40 | [[B-I 机械系统的数学模型#3.2 受力图的四步\|B-I 3.2]]、[[B-I 机械系统的数学模型#4.1 推着小车走：支座激励\|B-I 4.1]]、[[B-I 机械系统的数学模型#4.2 没有质量的连接点\|B-I 4.2]]、[[B-I 机械系统的数学模型#5.2 按规律直接写方程\|B-I 5.2]] |
| B2 电路的微分方程与传递函数 | 2024 卷 Q2(b)(i) 6 分、(ii) 3 分 | 9 | [[B-II 电路与机电系统的数学模型#1.2 一个回路：RLC 串联\|B-II 1.2]] |
| B3 运放电路 | 2023 卷 Q2(b)(i)–(v) 17 分；Tutorial B Q1 | 17 | [[B-II 电路与机电系统的数学模型#3.2 反相接法\|B-II 3.2]]、[[B-II 电路与机电系统的数学模型#3.4 两级串联：用运放搭 PID\|B-II 3.4]]、[[B-II 电路与机电系统的数学模型#3.5 温度变了会怎样\|B-II 3.5]]、[[B-II 电路与机电系统的数学模型#2.1 步骤：流进等于流出\|B-II 2.1]] |
| B4 线性化 | 2025 卷 Q2(b) 5 分；课件的非线性电阻例题 | 5 | [[B-III 流体系统、齿轮与线性化#3.2 六个步骤\|B-III 3.2]]、[[B-III 流体系统、齿轮与线性化#3.3 例：含非线性电阻的电路\|B-III 3.3]] |
| B5 建模的目的与系统辨识 | 2023 卷 Q2(a) 3 分；课件的呼吸机讨论题 | 3 | [[B-I 机械系统的数学模型#1.2 系统辨识：从测量数据反推\|B-I 1.2]] |

## B1 机械系统：受力图、运动方程与传递函数

这类题三份卷考过，共 40 分：2022 卷 Q3 整题 20 分，2025 卷 Q2(a) 15 分，2023 卷 Q3(a) 5 分；Tutorial B Q2 是三个质量的同型题。
受力图（free-body diagram）的画法回 [[B-I 机械系统的数学模型#3.2 受力图的四步|B-I 3.2]] 看。

**怎么答**：
1. 定正方向：跟题图里位移箭头的方向一致，在受力图旁画一支标 + 的箭头。
2. 把一个质量（或一个连接点）单独画出来，数清有几个元件接在上面：每根弹簧、每个阻尼器、每个摩擦面各画一支箭头，再画外力。
3. 给每支箭头写大小、定方向：先假设元件的一端比另一端多走一点，弹簧力写"弹簧常数 ×（多走的一端 − 另一端）"；阻尼力和摩擦力的写法相同，只把位移换成速度。
	元件被拉长，就把质量往元件这一侧拉；元件被压短，就把质量往外推。
	假设反了不影响结果：箭头和括号里的差一起反向，方程不变。
4. 写牛顿第二定律（Newton's second law）：沿正方向的力相加，减去反方向的力，等于质量乘加速度；连接点没有质量，右边写 0。
	核对：把弹簧、阻尼、摩擦各项都移到加速度那一边，每一项都是"正的系数 ×（自己 − 对方）"，出现负系数就是有一支箭头画反了。
5. 求传递函数：先写一句 zero initial conditions，再把 $\dot{y}$ 换成 $sY$、$\ddot{y}$ 换成 $s^{2}Y$；有中间变量时，从项数最少的方程解出中间变量，代进另一条方程。
6. 核对传递函数：分母各项系数同号；$s=0$ 时的值要等于"输入保持不变、装置静止以后"的输出比输入。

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
A 点的位移 $x$ 是输入，B 点的位移 $y$ 是输出，C 点的位移 $z$ 是要消掉的中间变量；B、C 两点都没有质量。

**考场答案**：
(i) B 点的受力图（6 分）：
![[答案 B 2022 卷 Q3 受力图 B 点.png]]
左半是原图，彩色的三个元件接在 B 点上；右半是要画在答卷上的受力图，标 + 的箭头是正方向。
- Take **downward as positive** and assume A moves most and C least ($x>y>z$, $\dot{x}>\dot{y}>\dot{z}$), so every element between two points is **being compressed**.
- **Spring A–B**: **$2(x-y)$, downward** (it pushes B down).
- **Dashpot A–B**: **$1(\dot{x}-\dot{y})$, downward** (it also pushes B down).
- **Dashpot B–C**: **$1(\dot{y}-\dot{z})$, upward** (it resists the downward motion of B).

(ii) B 点的运动方程（2 分）：
- Point B has **no mass**, so the **forces at B balance** ($\sum F=0$):
	$2(x-y)+(\dot{x}-\dot{y})-(\dot{y}-\dot{z})=0$.
- Rearranged: $\boxed{\dot{x}+2x=2\dot{y}+2y-\dot{z}}$.

(iii) C 点的受力图和运动方程（5 分）：
![[答案 B 2022 卷 Q3 受力图 C 点.png]]
接在 C 点上的元件只有两个：B、C 之间的阻尼器，C 与地面之间的弹簧。
- **Dashpot B–C**: **$1(\dot{y}-\dot{z})$, downward**, equal and opposite to its force on B.
- **Spring C–ground**: **$1\cdot z$, upward**; its lower end is fixed, so its compression is $z$.
- Point C also has **no mass**, so the **forces balance**: $(\dot{y}-\dot{z})-z=0$, i.e. $\boxed{\dot{y}=\dot{z}+z}$.

(iv) 传递函数（7 分）：
- **Laplace transform with zero initial conditions**.
	At B: $(s+2)\,X(s)=(2s+2)\,Y(s)-s\,Z(s)$.
	At C: $s\,Y(s)=(s+1)\,Z(s)$.
- From C: $Z(s)=\dfrac{s}{s+1}\,Y(s)$.
- **Eliminate $Z(s)$** in the equation at B: $(s+2)\,X(s)=\left[2(s+1)-\dfrac{s^{2}}{s+1}\right]Y(s)$.
- Common denominator: $(s+2)\,X(s)=\dfrac{2(s+1)^{2}-s^{2}}{s+1}\,Y(s)=\dfrac{s^{2}+4s+2}{s+1}\,Y(s)$.
- $\boxed{\dfrac{Y(s)}{X(s)}=\dfrac{(s+1)(s+2)}{s^{2}+4s+2}=\dfrac{s^{2}+3s+2}{s^{2}+4s+2}}$
- **Check**: at $s=0$ the ratio is 1.
	For a constant $x$ the dashpots carry no force, so the 2 N/m spring carries no force either, and $y=x$.

**说明**：
- 牛顿第二定律右边是质量乘加速度，B、C 两点没有质量，右边就是 0；写出 $m\ddot{y}$ 是多出了题目没给的量。
	合力必须为零的理由回 [[B-I 机械系统的数学模型#4.2 没有质量的连接点|B-I 4.2]] 看。
- (i) 的 6 分按三个力准备，每个力写清方向和大小；最容易漏的是 B 下面的阻尼器对 B 的力。
- 另一种画法：假设 B 往下走得最多，三支箭头都朝上，大小写成 $2(y-x)$、$1(\dot{y}-\dot{x})$、$1(\dot{y}-\dot{z})$，三个力相加等于 0，与考场答案是同一条方程。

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
小车的位移 $x(t)$ 是输入，质量 $M_1$ 的位移 $y(t)$ 是输出，两个位移都从地面量起。

**考场答案**：
(i) $M_1$ 的受力图（2 分）：
![[答案 B 2025 卷 Q2a 受力图.png]]
左半是原图，右半是要画在答卷上的受力图；弹簧和阻尼器都接在 $M_1$ 的左边。
- Take **right as positive** and assume $M_1$ moves further and faster than the cart ($y>x$, $\dot{y}>\dot{x}$).
	The spring and the dashpot are then **being stretched**, and both **pull $M_1$ back to the left**.
- **Spring force $k(y-x)$, to the left**.
- **Dashpot force $b(\dot{y}-\dot{x})$, to the left**.
- The weight and the normal reaction cancel, so only the horizontal forces are drawn.

(ii) 微分方程（2 分）：
- **Newton's second law**: $M_1\ddot{y}=-k(y-x)-b(\dot{y}-\dot{x})$.
- With $M_1=1$ kg, $k=1$ N/m and $b=1$ Ns/m: $\boxed{\ddot{y}+\dot{y}+y=\dot{x}+x}$.

(iii) 传递函数（4 分）：
- **Laplace transform with zero initial conditions**:
	$s^{2}Y(s)+s\,Y(s)+Y(s)=s\,X(s)+X(s)$.
- Collect terms: $(s^{2}+s+1)\,Y(s)=(s+1)\,X(s)$.
- $\boxed{\dfrac{Y(s)}{X(s)}=\dfrac{s+1}{s^{2}+s+1}}$; in symbols it is $\dfrac{bs+k}{M_1s^{2}+bs+k}$.
- **Check**: at $s=0$ the ratio is 1; when the cart stops at a new position, $M_1$ finally moves by the same distance.

(iv) 假设（1 分）：
- **All initial conditions are zero** (the cart and $M_1$ are at rest before the input is applied).
	The **friction between $M_1$ and the cart is neglected**, and the spring and dashpot are **linear**.

(v) 加上外力和摩擦以后的两张受力图（4 分）：
![[答案 B 2025 卷 Q2a 受力图 加外力和摩擦.png]]
上半是改动后的装置，粗紫线是 $M_1$ 与小车台面之间的摩擦，系数记作 $b_f$；下半是要画在答卷上的两张受力图。
- **On $M_1$**: the **applied force $F=1$ N to the right**; the spring force $k(y-x)$, the dashpot force $b(\dot{y}-\dot{x})$ and the **friction force $b_f(\dot{y}-\dot{x})$**, all **to the left**.
	Here $b_f=1$ Ns/m is the friction coefficient between $M_1$ and $M_2$.
- **On $M_2$**: by **Newton's third law** the same three forces act in the **opposite direction**, so $k(y-x)$, $b(\dot{y}-\dot{x})$ and $b_f(\dot{y}-\dot{x})$ are all **to the right**.
- Assumptions: no external force acts on the cart itself, and the friction between the cart and the ground is neglected.

(vi) 新的微分方程（2 分）：
- **Newton's second law for $M_1$**: $M_1\ddot{y}=F-k(y-x)-b(\dot{y}-\dot{x})-b_f(\dot{y}-\dot{x})$.
- With the given values: $\boxed{\ddot{y}+2\dot{y}+y=2\dot{x}+x+1}$.

**说明**：
- (v) 的摩擦是在原有阻尼器之外新加的，两个系数都是 1，合起来 $\dot{y}$ 前面是 2；漏掉摩擦或漏掉阻尼器，都会错写成 $\ddot{y}+\dot{y}+y$。
- $M_2$ 的受力图最容易漏力：弹簧和阻尼器的左端接在小车的挡板上，$M_1$ 受到多大的向左的力，小车就受到多大的向右的力。
	核对：两个质量的方程相加，三对内力全部抵消，只剩 $M_1\ddot{y}+M_2\ddot{x}=F$。
- 题目没有交代 (v) 里小车是否仍被外力推着，考场答案按没有外力画，并写明这条假设。
	认为小车仍被推着时，在 $M_2$ 上加一支标 external force 的箭头即可，(vi) 的方程不变。
- 输入是支座位移时方程右边为什么同时有 $x$ 和 $\dot{x}$，回 [[B-I 机械系统的数学模型#4.1 推着小车走：支座激励|B-I 4.1]] 看。

### 2023 卷 Q3(a)：竖直的质量-弹簧-阻尼（5 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (a) Draw a free body diagram and write down the equations of motion for the mass. [5]

卷面上的 Figure Q3：
![[真题 2023 卷 Figure Q3.png]]

**考场答案**：
![[答案 B 2023 卷 Q3a 受力图.png]]
左半是原图，右半是要画在答卷上的受力图。
- Take **downward as positive**, the direction of $u(t)$ and $y(t)$.
- **Applied force $u(t)$, downward**.
- **Spring force $ky$, upward**: when the mass moves down by $y$, the spring above it is stretched and pulls it back.
- **Damper force $b\dot{y}$, upward**: it always opposes the velocity of the mass.
- The displacement is measured from the **equilibrium position**, where the spring already balances the weight, so $mg$ does **not appear**.
- **Newton's second law**: $m\ddot{y}=u(t)-ky-b\dot{y}$, i.e. $\boxed{m\ddot{y}+b\dot{y}+ky=u(t)}$.

**说明**：
- 阻尼器装在质量下面，阻尼力仍然朝上：质量往下走时阻尼器被压短，把质量往上顶；按安装位置把阻尼力画成向下是常见的错。
- 题目写明位移从平衡位置量起，答案里要有一句交代重力；重力怎样与弹簧的静伸长抵消，回 [[B-I 机械系统的数学模型#3.3 为什么不写重力|B-I 3.3]] 看。
- 同一张图的 (b)(c) 用状态空间求解，收在题目 C；(d) 提设计建议，收在题目 A。

### Tutorial B Q2(a)：三个质量，列方程不求解

> (a) Consider the translational mechanical system shown in Figure Q2a.
> (i) Write, but do not solve, the equations of motion for each mass in the system shown in Figure Q2a. [12]
> (ii) Now write the corresponding Laplace transform of the motion equation for each mass. [3]

Tutorial B 的 Figure Q2a：
![[Tutorial B Figure Q2a.png]]
$f_{v1}$、$f_{v2}$ 是 $M_1$、$M_2$ 与地面之间的摩擦系数，$f_{v3}$、$f_{v4}$ 是压在上面的 $M_3$ 与 $M_1$、$M_2$ 之间的摩擦系数。

**考场答案**：
(i) 三个质量各一张受力图、一条方程（12 分，每个质量按 4 分准备）：
- Take **right as positive**.
	A spring force depends on the **relative displacement** of its two ends, and a friction force on the **relative velocity** of the two surfaces.

**Mass $M_1$**，接着两根弹簧、两个摩擦面：
![[答案 B Tutorial B Q2a 受力图 M1.png]]
左半点亮的是接在 $M_1$ 上的元件，粗紫线是摩擦面；右半是受力图。
- $M_1\ddot{x}_1=-K_1x_1-K_2(x_1-x_2)-f_{v1}\dot{x}_1-f_{v3}(\dot{x}_1-\dot{x}_3)$
- $\boxed{M_1\ddot{x}_1+(f_{v1}+f_{v3})\dot{x}_1+(K_1+K_2)x_1-K_2x_2-f_{v3}\dot{x}_3=0}$

**Mass $M_2$**，接着一根弹簧、两个摩擦面，外力 $f(t)$ 也作用在 $M_2$ 上：
![[答案 B Tutorial B Q2a 受力图 M2.png]]
- $M_2\ddot{x}_2=f(t)-K_2(x_2-x_1)-f_{v2}\dot{x}_2-f_{v4}(\dot{x}_2-\dot{x}_3)$
- $\boxed{M_2\ddot{x}_2+(f_{v2}+f_{v4})\dot{x}_2+K_2x_2-K_2x_1-f_{v4}\dot{x}_3=f(t)}$

**Mass $M_3$**，只接着两个摩擦面：
![[答案 B Tutorial B Q2a 受力图 M3.png]]
- $M_3\ddot{x}_3=-f_{v3}(\dot{x}_3-\dot{x}_1)-f_{v4}(\dot{x}_3-\dot{x}_2)$
- $\boxed{M_3\ddot{x}_3+(f_{v3}+f_{v4})\dot{x}_3-f_{v3}\dot{x}_1-f_{v4}\dot{x}_2=0}$

(ii) **Laplace transform with zero initial conditions**（3 分）：
- $M_1$: $\left[M_1s^{2}+(f_{v1}+f_{v3})s+K_1+K_2\right]X_1(s)-K_2X_2(s)-f_{v3}s\,X_3(s)=0$
- $M_2$: $-K_2X_1(s)+\left[M_2s^{2}+(f_{v2}+f_{v4})s+K_2\right]X_2(s)-f_{v4}s\,X_3(s)=F(s)$
- $M_3$: $-f_{v3}s\,X_1(s)-f_{v4}s\,X_2(s)+\left[M_3s^{2}+(f_{v3}+f_{v4})s\right]X_3(s)=0$

**说明**：
- 规律：第 $i$ 条方程里，$X_i$ 的系数是 $M_is^{2}$ 加上接在 $M_i$ 上的所有元件（弹簧写 $K$，摩擦写 $f_vs$），全是正号；另外两个位移的系数是 $M_i$ 与对方之间的元件，带负号。
	按规律直接写方程的练习回 [[B-I 机械系统的数学模型#5.2 按规律直接写方程|B-I 5.2]] 看。
- 核对 (ii)：$M_1$ 方程里 $X_2$ 的系数与 $M_2$ 方程里 $X_1$ 的系数相同，都是 $-K_2$；$X_1$ 与 $X_3$、$X_2$ 与 $X_3$ 的系数也两两相同，不相同就是某个相对位移写错了。
- $M_3$ 没有接弹簧，$M_3$ 的方程里不出现 $K$，也没有单独的 $x_3$ 项。

### Tutorial B Q2(b)：去掉一个质量，求传递函数

> (b) If the system changed as shown in Figure Q2b, find the transfer function, $X_1(s)/F(s)$. [5]

Tutorial B 的 Figure Q2b：
![[Tutorial B Figure Q2b.png]]
与 Figure Q2a 相比，少了 $M_3$ 和 $M_3$ 下面的两个摩擦面 $f_{v3}$、$f_{v4}$。

**考场答案**：
- Without $M_3$, $f_{v3}$ and $f_{v4}$, the equations of part (a) become, with **zero initial conditions**:
	$M_1$: $(M_1s^{2}+f_{v1}s+K_1+K_2)\,X_1(s)=K_2X_2(s)$.
	$M_2$: $(M_2s^{2}+f_{v2}s+K_2)\,X_2(s)-K_2X_1(s)=F(s)$.
- From the first equation: $X_2(s)=\dfrac{M_1s^{2}+f_{v1}s+K_1+K_2}{K_2}\,X_1(s)$.
- **Substitute** into the second equation and multiply by $K_2$:
	$\left[(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}\right]X_1(s)=K_2F(s)$.
- $\boxed{\dfrac{X_1(s)}{F(s)}=\dfrac{K_2}{(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}}}$
- **Check**: at $s=0$ the ratio is $\dfrac{K_2}{(K_1+K_2)K_2-K_2^{2}}=\dfrac{1}{K_1}$: a constant force finally stretches the spring $K_1$ by $F/K_1$.

**说明**：
- 力作用在 $M_2$ 上，问的是 $M_1$ 的位移，要消去的是 $X_2$；从 $M_1$ 的方程解 $X_2$ 最省事，因为 $M_1$ 的方程右边没有外力。
- 题目没有要求展开分母，停在乘积形式即可。
	展开的结果是 $M_1M_2s^{4}+(M_1f_{v2}+M_2f_{v1})s^{3}+(M_1K_2+M_2K_1+M_2K_2+f_{v1}f_{v2})s^{2}$ $+\,(K_1f_{v2}+K_2f_{v1}+K_2f_{v2})s+K_1K_2$，常数项里的 $K_2^{2}$ 恰好消掉。

## B2 电路的微分方程与传递函数

这类题考过 2 问 9 分：2024 卷 Q2(b)(i) 列微分方程并写明假设，(ii) 求传递函数。
从一个回路写方程的做法回 [[B-II 电路与机电系统的数学模型#1.2 一个回路：RLC 串联|B-II 1.2]] 看。

**怎么答**：
1. 题目要求写假设时，第一行先写假设：元件理想且线性，输出端不接负载（所以流过各元件的是同一个电流）。
2. 在图上标出回路电流的方向，写出每个元件的电压：电感 $L\dfrac{\mathrm{d}i}{\mathrm{d}t}$，电阻 $Ri$，电容满足 $i=C\dfrac{\mathrm{d}V_o}{\mathrm{d}t}$。
3. 写基尔霍夫电压定律（Kirchhoff's voltage law，KVL）：输入电压等于沿回路各元件的电压之和。
4. 用电容的关系式把电流换成输出电压的导数，方程里只留输入电压和输出电压。
5. 求传递函数：写一句 zero initial conditions，逐项取拉普拉斯变换，解出输出比输入；再用阻抗（impedance）分压核对。

### 2024 卷 Q2(b)(i)(ii)：LRC 电路（9 分）

> (b) Figure 2 illustrates an inductor-resistor-capacitor (LRC) circuit driven by a voltage input $V_i(t)$.
> i.) For the electrical circuit illustrated in Figure 2, derive an ordinary differential equation that relates the output voltage to the inductance $L$, resistance $R$, capacitance $C$, and the applied voltage $V_i(t)$.
> Clearly state any assumptions made during the derivation. [6]
> ii.) Derive the transfer function for the circuit presented in Figure 2. [3]

按原卷 Figure 2 重画的电路，另外标出了回路电流和电感、电阻上的电压：
![[答案 B 2024 卷 Q2b 电路图.png]]

**考场答案**：
(i) 微分方程（6 分）：
- **Assumptions**: $L$, $R$ and $C$ are **ideal, linear and constant**; the voltage source is ideal; the **output is open-circuit (no load current)**, so the **same current $i(t)$** flows through $L$, $R$ and $C$.
- **Kirchhoff's voltage law**: $V_i(t)=L\dfrac{\mathrm{d}i}{\mathrm{d}t}+R\,i+V_o(t)$.
- **Capacitor current**: $i=C\dfrac{\mathrm{d}V_o}{\mathrm{d}t}$, so $\dfrac{\mathrm{d}i}{\mathrm{d}t}=C\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}$.
- **Substitute to eliminate $i$**: $\boxed{LC\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}+RC\dfrac{\mathrm{d}V_o}{\mathrm{d}t}+V_o=V_i(t)}$.

(ii) 传递函数（3 分）：
- **Laplace transform with zero initial conditions** (no initial capacitor voltage and no initial inductor current): $(LCs^{2}+RCs+1)\,V_o(s)=V_i(s)$.
- $\boxed{\dfrac{V_o(s)}{V_i(s)}=\dfrac{1}{LCs^{2}+RCs+1}}$
- **Check with impedances** (voltage divider): $\dfrac{1/(Cs)}{Ls+R+1/(Cs)}=\dfrac{1}{LCs^{2}+RCs+1}$.

**说明**：
- (i) 点名要假设，假设单独成一行；"输出端不接负载"最关键：接了负载，流过 $L$、$R$ 的电流有一部分流进负载，电容那一行 $i=C\dfrac{\mathrm{d}V_o}{\mathrm{d}t}$ 就不成立。
- 零初始条件是取拉普拉斯变换时才用的，写在 (ii)，不写在 (i)。
- 同一张图的 (iii) 求频率响应，收在题目 A。

## B3 运放电路

这类题考过 5 问 17 分，都在 2023 卷 Q2(b) 一道大题里；Tutorial B Q1 是中间多一个节点的同型题。
反相接法的推导回 [[B-II 电路与机电系统的数学模型#3.2 反相接法|B-II 3.2]] 看。

**怎么答**：
1. 先写理想运放（ideal op-amp）的两条：输入端不取电流（no input current）；有负反馈时两个输入端电压相等（virtual short），同相端接地时反相端就是 0 V（virtual earth，虚地）。
2. 每条支路写成阻抗：电阻是 $R$，电容是 $\dfrac{1}{Cs}$，串联相加。
3. 只有一条输入支路 $Z_1$ 和一条反馈支路 $Z_2$ 时，$\dfrac{E_o}{E_i}=-\dfrac{Z_2}{Z_1}$；答案里补一行来历：流过 $Z_1$ 的电流等于流过 $Z_2$ 的电流。
4. 两级相连时，两级的传递函数相乘。
5. 输入端和反相端之间多出节点时，对每个节点写"流进的电流之和 = 流出的电流之和"，再消去中间节点的电压。
6. 求时间响应：写出输入的变换（冲激 $1$，阶跃 $\dfrac{1}{s}$，斜坡 $\dfrac{1}{s^{2}}$），乘上传递函数，拆成卷末变换表里有的项，逐项反变换。
7. 核对：$s\to0$ 时电容相当于断开，算出剩下的电阻电路的增益，与传递函数在 $s=0$ 的值比较。
	反馈支路被电容断开时增益趋于无穷，对应传递函数在 $s=0$ 有极点。

### 2023 卷 Q2(b)：两级运放电路（17 分）

> (b) An operational amplifier circuit is shown in Figure Q2a.
> The op-amp is ideal and the input and output voltages for the circuit are $e_i$ and $e$ respectively.
> (i) Using the impedance approach, obtain the transfer function, $E(s)/E_i(s)$. [3]

卷面上的 Figure Q2a：
![[真题 2023 卷 Figure Q2a.png]]

> (ii) Figure Q2a is now expanded as shown in Figure Q2b.
> Obtain the transfer function for the new circuit.
> Assume both op-amps are ideal and the overall input/output voltages of the system are $e_i$ and $e_o$. [4]
> (iii) Obtain the time response of the system to a unit impulse input.
> Take $R_1$ = $R_4$ = 1 Ω; $R_2$ = $R_3$ = 2 Ω and $C_2$ = 1 F. [5]
> (iv) What conclusions can you make regarding the system's output for a unit ramp input, if you eliminate capacitor $C_2$ in part (iii). [3]
> (v) Evalaute how well the circuit shown in Figure Q2b performs in terms of temperature compensation when it operates over a range of temperatures. [2]

卷面上的 Figure Q2b：
![[真题 2023 卷 Figure Q2b.png]]

**考场答案**：
(i) 第一级的传递函数（3 分）：
![[答案 B 2023 卷 Q2b 第一级.png]]
橙色底是输入支路，蓝色底是反馈支路；两支红箭头是同一个电流 $i$，因为反相端不取电流。
- **Ideal op-amp**: **no current enters its inputs**, and the inverting input is a **virtual earth (0 V)** because the non-inverting input is grounded.
- **Impedances**: $Z_1=R_1$ and $Z_2=R_2+\dfrac{1}{C_2s}=\dfrac{R_2C_2s+1}{C_2s}$.
- The **same current** flows through $Z_1$ and $Z_2$: $\dfrac{E_i(s)-0}{Z_1}=\dfrac{0-E(s)}{Z_2}$.
- $\boxed{\dfrac{E(s)}{E_i(s)}=-\dfrac{Z_2}{Z_1}=-\dfrac{R_2C_2s+1}{R_1C_2s}}$

(ii) 两级合起来的传递函数（4 分）：
![[答案 B 2023 卷 Q2b 两级.png]]
橙色框是第一级，与 (i) 相同；蓝色框是新加的第二级。
- **Second stage** (inverting amplifier): $\dfrac{E_o(s)}{E(s)}=-\dfrac{R_4}{R_3}$.
- An ideal op-amp has **zero output impedance**, so the second stage does not load the first one and the **two transfer functions multiply**: $\dfrac{E_o}{E_i}=\dfrac{E_o}{E}\cdot\dfrac{E}{E_i}$.
- $\boxed{\dfrac{E_o(s)}{E_i(s)}=\dfrac{R_4\,(R_2C_2s+1)}{R_1R_3C_2s}}$ (the two minus signs cancel).
- It can be written as $\dfrac{R_2R_4}{R_1R_3}+\dfrac{R_4}{R_1R_3C_2}\cdot\dfrac{1}{s}$, i.e. a **proportional-plus-integral (PI) controller**.

(iii) 单位冲激响应（5 分）：
- **Substitute the values**: $\dfrac{E_o(s)}{E_i(s)}=\dfrac{1\times(2s+1)}{1\times2\times1\times s}=\dfrac{2s+1}{2s}=1+\dfrac{0.5}{s}$.
- **Unit impulse input**: $E_i(s)=1$, so $E_o(s)=1+\dfrac{0.5}{s}$.
- **Inverse Laplace transform**, term by term: $1\to\delta(t)$ and $\dfrac{0.5}{s}\to0.5\,u(t)$, where $u(t)$ is the unit step.
- $\boxed{e_o(t)=\delta(t)+0.5\,u(t)}$
- **Meaning**: an impulse at $t=0$, followed by a **constant 0.5 V** for $t>0$, because the **integral term holds** its value after the impulse has gone.

输入和输出画在下图，带箭头的竖线是冲激：
![[答案 B 2023 卷 Q2b 冲激响应.png]]

(iv) 去掉 $C_2$ 以后的斜坡响应（3 分）：
![[答案 B 2023 卷 Q2b 去掉 C2.png]]
红色导线的位置原来是 $C_2$。
- **Eliminating $C_2$** is taken as replacing it by a wire (short circuit), so $Z_2=R_2$.
	The circuit becomes a **pure gain**: $\dfrac{E_o(s)}{E_i(s)}=\dfrac{R_2R_4}{R_1R_3}=\dfrac{2\times1}{1\times2}=1$.
- **Unit ramp input**: $E_i(s)=\dfrac{1}{s^{2}}$, so $E_o(s)=\dfrac{1}{s^{2}}$ and $\boxed{e_o(t)=t}$.
- **Conclusion**: the output is **also a unit ramp, identical to the input**; there is **no integral action**, only proportional gain.
- **With $C_2$** (for comparison): $E_o(s)=\left(1+\dfrac{0.5}{s}\right)\dfrac{1}{s^{2}}=\dfrac{1}{s^{2}}+\dfrac{0.5}{s^{3}}$ and $\dfrac{1}{s^{3}}\to\dfrac{t^{2}}{2}$, so $e_o(t)=t+0.25t^{2}$.
	This output **grows quadratically** and moves away from the input.
	In practice both outputs stop growing when the op-amp **saturates** at its supply voltage.

两种情形的输出画在一起：
![[答案 B 2023 卷 Q2b 斜坡响应.png|520]]
$t=4$ s 时，没有 $C_2$ 的输出是 4 V，有 $C_2$ 的输出是 8 V。

(v) 温度补偿（2 分）：
![[真题 2023 卷 Figure Q2b.png|420]]
- **Good for the gain**: the proportional gain $\dfrac{R_2}{R_1}\cdot\dfrac{R_4}{R_3}$ contains only **resistor ratios**; if the resistors have the **same temperature coefficient**, their changes **cancel**.
- **Poor for the terms with $C_2$**: the integral gain $\dfrac{R_4}{R_3}\cdot\dfrac{1}{R_1C_2}$ and the zero $s=-\dfrac{1}{R_2C_2}$ depend on an **$RC$ product**, not a ratio, so they **drift with temperature**.
- **Overall**: the circuit is only **partly temperature-compensated**; matched resistors and a low-drift capacitor would improve it.

**说明**：
- (iii) 最容易漏 $\delta(t)$：$s$ 域的常数 1 反变换是冲激 $\delta(t)$，不是数值 1。
- (iv) 的 eliminate 按短接理解，答案开头要写明。
	若理解成把 $C_2$ 拆掉、留下断口，第一级运放就没有反馈，开环工作，输出顶在电源电压上，谈不上对斜坡的响应。
- (v) 的动词是 Evaluate，要有好的一面、差的一面和一句总评；只写"电阻之比抵消"是一半答案。
	电阻之比为什么不随温度变，回 [[B-II 电路与机电系统的数学模型#3.5 温度变了会怎样|B-II 3.5]] 看。

### Tutorial B Q1(a)：两个节点的运放电路

> (a) Consider the operational-amplifier circuit shown in Figure Q1.
> Assume both op-amps are ideal and the input/output voltages are $e_i$ and $e_o$.
> R1, R2 and R3 are resistors and C1 and C2 are capacitors.
> (i) State two characteristics of an ideal operational amplifier that can be used to simplify the analysis of this circuit. [1]
> (ii) Taking the voltage at node A as $e_A$, determine expressions for the currents $i_1$, $i_2$, $i_3$, $i_4$ and $i_5$ in terms of circuit variables. [7]
> (iii) Determine an expression for $e_A$ in terms of $R_2$, $C_2$ and $e_o$. [1]
> (iv) Derive the transfer function, $E_o(s)/E_i(s)$ of the operational-amplifier circuit shown in Figure Q1. [5]
> (v) Determine the transfer function when R1 = R2 = 100 kΩ, R3 = 1 MΩ, C1 = 10 μF and C2 = 5 μF. [1]

Tutorial B 的 Figure Q1：
![[Tutorial B Figure Q1.png]]
题干写 both op-amps，图里只有一个运放，按一个运放作答。

**考场答案**：
(i) 理想运放的两条特性（1 分）：
- **Infinite open-loop gain**: with negative feedback the two inputs are at the **same voltage**, so here $e_B=0$ (**virtual earth**).
- **Infinite input impedance**: **no current flows into the inputs**, so all of $i_4$ continues as $i_5$.

(ii) 五个电流（7 分）：
![[答案 B Tutorial B Q1 两个节点.png]]
橙色是节点 A 的四个电流，一个流进、三个流出；蓝色是节点 B，$i_4$ 流进、$i_5$ 流出。
- In the $s$-domain each current equals (**voltage at the tail of the arrow − voltage at its head**) divided by the **impedance**; here $e_B=0$.
- $i_1=\dfrac{e_i-e_A}{R_1}$
- $i_2=\dfrac{e_A-e_o}{R_3}$
- $i_3=C_1\dfrac{\mathrm{d}e_A}{\mathrm{d}t}$, in the $s$-domain $I_3=C_1s\,E_A$
- $i_4=\dfrac{e_A-e_B}{R_2}=\dfrac{e_A}{R_2}$
- $i_5=C_2\dfrac{\mathrm{d}(e_B-e_o)}{\mathrm{d}t}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$, in the $s$-domain $I_5=-C_2s\,E_o$

(iii) 用输出表示 $e_A$（1 分）：
- At **node B**, $i_4=i_5$: $\dfrac{e_A}{R_2}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$, so $\boxed{e_A=-R_2C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}}$, i.e. $E_A(s)=-R_2C_2s\,E_o(s)$.

(iv) 传递函数（5 分）：
- **Kirchhoff's current law at node A**, $i_1=i_2+i_3+i_4$, with **zero initial conditions**:
	$\dfrac{E_i-E_A}{R_1}=\dfrac{E_A-E_o}{R_3}+C_1s\,E_A+\dfrac{E_A}{R_2}$.
- Collect the terms in $E_A$: $\dfrac{E_i}{R_1}=\left(C_1s+\dfrac{1}{R_1}+\dfrac{1}{R_2}+\dfrac{1}{R_3}\right)E_A-\dfrac{E_o}{R_3}$.
- **Substitute** $E_A=-R_2C_2s\,E_o$:
	$\dfrac{E_i}{R_1}=-\left[R_2C_1C_2s^{2}+R_2C_2\left(\dfrac{1}{R_1}+\dfrac{1}{R_2}+\dfrac{1}{R_3}\right)s+\dfrac{1}{R_3}\right]E_o$.
- Multiply both sides by $R_1R_3$:
	$R_3E_i=-\left[R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1\right]E_o$.
- $\boxed{\dfrac{E_o(s)}{E_i(s)}=-\dfrac{R_3}{R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1}}$

(v) 代入数值（1 分）：
- $R_1R_2R_3C_1C_2=10^{5}\times10^{5}\times10^{6}\times10^{-5}\times5\times10^{-6}=5\times10^{5}$.
- $C_2(R_1R_2+R_1R_3+R_2R_3)=5\times10^{-6}\times(10^{10}+10^{11}+10^{11})=1.05\times10^{6}$.
- $\dfrac{E_o(s)}{E_i(s)}=-\dfrac{10^{6}}{5\times10^{5}s^{2}+1.05\times10^{6}s+10^{5}}$; divide by $5\times10^{5}$:
	$\boxed{\dfrac{E_o(s)}{E_i(s)}=-\dfrac{2}{s^{2}+2.1s+0.2}=-\dfrac{2}{(s+0.1)(s+2)}}$.

**说明**：
- (ii) 的电流方向按题图的箭头，一律写"箭尾电压 − 箭头电压"；$i_5$ 的箭尾是 0 V 的节点 B，所以带负号，漏掉负号后面全错。
- (iii) 只有 1 分，(iv) 却要靠 (iii) 的结果消元：节点 A 的方程里有 $E_i$、$E_A$、$E_o$ 三个量，代入 (iii) 以后只剩输入和输出。
- 核对 (iv)、(v)：$s=0$ 时两个电容都断开，$R_2$ 上没有电流，节点 A 也是 0 V，电路就是 $R_1$、$R_3$ 组成的反相放大器，增益 $-\dfrac{R_3}{R_1}=-10$；式子在 $s=0$ 的值是 $-\dfrac{2}{0.2}=-10$，两个数一致。
	对节点列方程的步骤回 [[B-II 电路与机电系统的数学模型#2.1 步骤：流进等于流出|B-II 2.1]] 看。

### Tutorial B Q1(b)(c)：实现时要考虑什么，电容是不是越大越好

> (b) What practical considerations should be taken into account if you were to implement the circuit described in part (a)? [3]
> (c) An engineer states:
> "Increasing capacitor values always improves system performance because it filters out more noise."
> Critically evaluate this statement using engineering reasoning. [2]

(b)(c) 说的是 (a) 的电路，数值是 $R_1=R_2=100$ kΩ、$R_3=1$ MΩ、$C_1=10$ μF、$C_2=5$ μF：
![[Tutorial B Figure Q1.png|420]]

**考场答案**：
(b) 三条，各 1 分：
- **Component tolerance and temperature drift**: the poles are set by $RC$ products, and 5–10 μF capacitors are often electrolytic (about ±20 %, polarised, leaky), so the real poles **move away from the design values**; use close-tolerance resistors and film capacitors.
- **Non-ideal op-amp**: **input bias current and offset voltage** give a DC error at the output, which is larger with resistors as high as 1 MΩ; the **finite bandwidth and slew rate** limit fast signals.
- **Output saturation**: the DC gain is $-10$, so the input must stay below about **one tenth of the supply voltage**; the supply should also be decoupled to keep noise out of the circuit.

(c) 先承认对的一半，再指出错的一半，最后下结论：
- **Partly true**: larger capacitors **lower the cut-off frequency**, so more high-frequency noise is removed.
- **Not always better**: the poles move towards the origin (doubling both $C_1$ and $C_2$ moves them from $-0.1$, $-2$ to $-0.05$, $-1$), so the **bandwidth falls and the response becomes slower**; inside a feedback loop the **extra phase lag reduces the stability margin**.
- **Conclusion**: the statement is **not valid in general**; the capacitor value is a **trade-off between noise rejection and speed**, chosen so that the cut-off frequency lies just above the signal bandwidth.

**说明**：
- (b) 的三条各落在本题的一个数值上：电容 5–10 μF、电阻 1 MΩ、增益 $-10$；只写泛泛的"注意噪声和精度"拿不满。
- (c) 的 critically evaluate 要写两面再下结论；极点离原点越近、响应越慢，回 [[A-II 系统响应与稳定性#4.6 用极点指导设计|A-II 4.6]] 看。

## B4 线性化

这类题考过 1 问 5 分：2025 卷 Q2(b) 解释线性化（linearisation）的含义并列出步骤；课件有一道按同样步骤求传递函数的例题。
六个步骤回 [[B-III 流体系统、齿轮与线性化#3.2 六个步骤|B-III 3.2]] 看。

**怎么答**：
1. 含义写一句完整的话：在工作点（operating point）附近，用切线代替曲线，得到只在小偏差内成立的线性模型。
2. 写式子 $\delta f\approx m\,\delta x$，$m$ 是曲线在工作点处的斜率；旁边画一张曲线加切线的小图。
3. 步骤按顺序写六条，顺序不能换：斜率要在工作点上算，所以找工作点排在线性化之前。
4. 计算题照六条逐条做：列非线性方程 → 令输入的小信号为零、导数为零，求工作点 → 写成工作点加小偏差 → 非线性项换成斜率乘小偏差，常数项两边抵消 → 取拉普拉斯变换 → 整理成输出比输入。

### 2025 卷 Q2(b)：线性化的含义与步骤（5 分）

> (b) Explain what is meant by linearisation of a non-linear system, summarising the steps, which need to be taken to linearise a nonlinear system. [5]

**考场答案**：
先写含义，旁边画一张小图：
![[答案 B 线性化 切线.png|480]]
黑线是非线性曲线，蓝线是工作点 A 处的切线；离 A 近的地方，两条线几乎重合。
- **Linearisation** is the **approximation of a nonlinear system by a linear model** that is valid for **small deviations about an operating point**: the nonlinear curve is **replaced by its tangent** at that point.
- $\delta f=f(x)-f(x_0)\approx m\,\delta x$, where $m=\left.\dfrac{\mathrm{d}f}{\mathrm{d}x}\right|_{x=x_0}$ is the **slope at the operating point** and $\delta x=x-x_0$.
- It is needed because **transfer functions** and the other linear methods apply only to **linear systems**.

**Steps**:
1. Write the **nonlinear differential equation** of the system.
2. Find the **steady-state operating point** (set all derivatives to zero).
3. Introduce **small deviations** about the operating point: $x=x_0+\delta x$.
4. **Linearise** the nonlinear terms: Taylor series about $x_0$, keeping only the **first-order term** (the slope).
5. Take the **Laplace transform** of the linearised equation with zero initial conditions.
6. **Rearrange** to obtain the **transfer function**.

**说明**：
- 含义那句话里 small deviations 和 operating point 两个短语都要出现，只写"把非线性变成线性"没有答到点上。
- 换一个工作点，斜率 $m$ 就变，要重新线性化；时间够时在答案末尾补一句限制：the model is only valid near $x_0$。

### 课件例题：含非线性电阻的电路

> Find the transfer function, $V_L(s)/V(s)$.
> Note, $v(t)$ is a small-signal source and nonlinear resistor $v-i$ relationship as $i_r=2e^{0.1v_r}$.

按课件的图重画的电路，右边是非线性电阻的电压-电流曲线：
![[答案 B 非线性电阻电路.png]]
1 H 的电感、非线性电阻 $r$、20 V 电池和小信号源 $v(t)$ 串成一个回路，电池推动电流的方向与 $i(t)$ 一致。
红点是工作点，蓝线是工作点处的切线。

**考场答案**：
1. **Nonlinear equation**: from $i=2e^{0.1v_r}$, $v_r=10\ln\dfrac{i}{2}$.
	**Kirchhoff's voltage law** with $L=1$ H: $v(t)+20=\dfrac{\mathrm{d}i}{\mathrm{d}t}+10\ln\dfrac{i}{2}$.
2. **Operating point**: set $v(t)=0$ and $\dfrac{\mathrm{d}i}{\mathrm{d}t}=0$, so $v_r=20$ V and $i_0=2e^{0.1\times20}=2e^{2}=14.78$ A.
3. **Small deviation**: $i=i_0+\delta i$, so $\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$.
4. **Linearise the resistor**: the slope at $i_0$ is $\left.\dfrac{\mathrm{d}v_r}{\mathrm{d}i}\right|_{i_0}=\dfrac{10}{i_0}=\dfrac{10}{14.78}=0.677$ V/A, so $v_r\approx20+0.677\,\delta i$.
	The 20 V terms cancel: $\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}+0.677\,\delta i=v(t)$.
5. **Laplace transform** with zero initial conditions: $(s+0.677)\,\delta I(s)=V(s)$.
6. **Output**: $v_L=L\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$, so $V_L(s)=s\,\delta I(s)$ and $\boxed{\dfrac{V_L(s)}{V(s)}=\dfrac{s}{s+0.677}}$.
	The result is valid only for **small $v(t)$**, i.e. for currents close to 14.78 A.

**说明**：
- 20 V 只用来定工作点，第 4 步两边抵消；最后的传递函数里还出现 20，就是漏了抵消。
- 核对斜率：直接对 $i=2e^{0.1v_r}$ 求导，$\dfrac{\mathrm{d}i}{\mathrm{d}v_r}=0.1\,i_0=1.478$ A/V，倒数是 0.677 V/A，与第 4 步一致。
	同一道题的逐步讲解回 [[B-III 流体系统、齿轮与线性化#3.3 例：含非线性电阻的电路|B-III 3.3]] 看。

## B5 建模的目的与系统辨识

这类题考过 1 问 3 分：2023 卷 Q2(a) 解释系统辨识（system identification）；课件有一道讨论题，问便携呼吸机里哪两个子系统应当建模。
系统辨识的例子回 [[B-I 机械系统的数学模型#1.2 系统辨识：从测量数据反推|B-I 1.2]] 看。

**怎么答**：
1. 解释系统辨识写三件事：是什么（由测得的输入输出数据建模型）、怎么做（加输入、记输出、选结构、调参数、验证）、什么时候用（机理太复杂或参数未知）。
2. "指出两个子系统并说明为什么"的题，每个子系统写三句：模型的输入和输出是什么，控制器设计拿模型做什么，对整机性能有什么好处。

### 2023 卷 Q2(a)：什么是系统辨识（3 分）

> (a) Briefly explain the term system identification. [3]

**考场答案**：
- **System identification** is the process of **building a mathematical model of a system from measured input–output data**, instead of deriving it from physical laws.
- **Procedure**: apply a **known test input** (for example a step), **record the output**, choose a **model structure** (for example first order), **estimate the parameters** that best fit the data, and **validate** the model with a second set of data.
- It is used when the **physics is too complex** or the **parameters are unknown**; the model is then used for simulation and controller design.

**说明**：
- 3 分对应三条：含义、步骤、用途；含义里最要紧的四个词是 measured input–output data。
- 步骤里最容易漏 validate：拿同一组数据拟合又拿同一组数据检验，看不出换一种输入以后模型还准不准。

### 课件讨论题：便携呼吸机里哪两个子系统应当建模

> A biomedical engineering company is developing a portable ventilator for use in emergency and remote healthcare environments.
> The ventilator must deliver precise airflow to a patient while maintaining reliable operation and efficient battery usage.
> Before developing a control system for the ventilator, engineers must create mathematical models of the system.
> Identify two subsystems that should be modelled mathematically and explain why modelling each subsystem is important for controller design and overall system performance.

**考场答案**：
![[答案 B 呼吸机的两个子系统.png]]
电池给电动机供电，电动机带动风机，把气流送进病人的气道和肺；电动机取用的电流反过来影响电池电压。
- **Subsystem 1: the electric motor and blower.**
	The model relates the **applied voltage** (input) to the **motor speed and airflow** (output).
	**Controller design**: this **transfer function** is needed to **choose the controller gains**, so that the airflow follows the required breathing pattern quickly, **without overshoot**, and the loop is **stable**.
	**Performance**: the response can be **simulated before hardware is built**, including disturbances such as a change in the patient's airway.
- **Subsystem 2: the battery.**
	The model relates the **current drawn** (input) to the **terminal voltage and state of charge** (outputs).
	**Controller design**: the battery voltage **falls as the battery discharges** and when the motor draws a large current, which **changes the loop gain**; the controller must compensate to keep the airflow accurate.
	**Performance**: the model **predicts the operating time**, so the power consumption can be reduced and a low-battery warning given in time.
- The two models are **coupled** (the motor current loads the battery, and the battery voltage drives the motor), so they should be simulated **together**.

**说明**：
- 题干的两个要求正好对应两个子系统：precise airflow 对应电动机和风机，efficient battery usage 对应电池。
- 换成"病人的气道和肺"也可以：模型的输入是气流，输出是肺内压力；气道阻力和肺的顺应性因人而异，控制器要按模型留出余量。
