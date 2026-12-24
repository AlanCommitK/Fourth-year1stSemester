---
status: 已完成
---

# 题目 B 物理系统建模

> [!info] 这一篇讲什么
> 看到一个机械装置、一个电路，怎样写出它的方程，再算出输出和输入的关系。
> 每一类题先把用到的知识讲清楚，再一步步做出来，不看讲义也能做题。
> 绿色框里的英文是考场答案，加粗的短语是得分要点，方框框住的是最后结果；绿色框里的中文只是说明，不用写。
> 2022–2025 四份卷里这些题合计 74 分。

## 题目一览

| 题型 | 考过的题 | 共几分 |
| --- | --- | --- |
| B1 机械系统：受力图、运动方程与传递函数 | 2022 卷 Q3 20 分；2025 卷 Q2(a) 15 分；2023 卷 Q3(a) 5 分；Tutorial B Q2 | 40 |
| B2 电路的微分方程与传递函数 | 2024 卷 Q2(b)(i) 6 分、(ii) 3 分 | 9 |
| B3 运放电路 | 2023 卷 Q2(b)(i)–(v) 17 分；Tutorial B Q1 | 17 |
| B4 线性化 | 2025 卷 Q2(b) 5 分；课件的非线性电阻例题 | 5 |
| B5 建模的目的与系统辨识 | 2023 卷 Q2(a) 3 分；课件的呼吸机讨论题 | 3 |

## B1 机械系统：受力图、运动方程与传递函数

三份卷考过，共 40 分，是这一篇分值最高的一类。
题目给一张装置图，要做的有三样，按顺序讲：
- 画受力图：每个质量块受哪些力。
- 写运动方程：由牛顿第二定律写出的方程。
- 有的还要接着求传递函数：由运动方程算出输出怎样随输入变。

### 三种元件各出多大的力

这门课的平移机械题，装置再复杂，也只有三种元件。
先说记号：位移从静止时的位置量起；字母上面一个点表示对时间求一次导。
$x$ 是位移，$\dot{x}$ 是速度，$\ddot{x}$ 是加速度。
![[B-I 三种元件.png]]
图里 $x_2$、$x_1$ 是元件左、右两端各自的位移，向右为正。
橙色箭头 $f$ 是外界拉元件两端的力，两端都往外拉：弹簧被拉长，阻尼器的两端正在被拉开。
	弹簧、阻尼器当作没有质量。没有质量的东西合力必须是零，否则加速度无穷大，所以两端的力一样大、方向相反。
	质量那一格只有一个 $f$，它是作用在质量块上的合力。
- **弹簧**（spring）：力等于弹簧常数 $k$ 乘伸长的长度，伸长的长度就是两端位移之差 $x_1-x_2$；拉得越长，往回拉得越用力。
- **阻尼器**（damper，也叫 dashpot）：力等于阻尼系数 $b$ 乘两端的速度差 $\dot{x}_1-\dot{x}_2$。
	它像装满油的打气筒，拉得越快越费力，停住不动就没有力。
	两个面贴着滑动的**黏性摩擦**（viscous friction），力等于摩擦系数乘两个面的速度差，也按阻尼器算。
- **质量块**（mass）：合力等于它的质量 $m$ 乘加速度，$f=m\ddot{x}$，这就是**牛顿第二定律**（Newton's second law）。

弹簧的力只看两端位移之差，阻尼器的力只看两端速度之差：两端一起移、一样快，都不出力。
![[B-I 只看两端之差.png]]

写方程时要的是元件对所接物体的力，不是图里外界拉元件的力。
两者是作用力和反作用力（**牛顿第三定律**，Newton's third law），大小一样、方向相反：弹簧被拉长时，橙色箭头朝外，弹簧就把两端的物体往里拉；被压短时反过来，往外推。

把正在分析的质量块叫"自己"，元件另一头接着的叫"对方"。
弹簧和阻尼器总是阻碍两端的相对运动：
- 弹簧看位移：对方比自己多往正方向走，弹簧就把自己往正方向带。
- 阻尼器看速度：对方比自己更快地往正方向走，阻尼器就把自己往正方向带。

所以写进方程时，力的正负以正方向为准：
- 弹簧对自己的力是 $k\times$（对方的位移 − 自己的位移）。
- 阻尼器对自己的力是 $b\times$（对方的速度 − 自己的速度）。

括号里的差是负数时（自己比对方多走，或者走得快），力朝负方向，把自己往回拉；差是正数时，力朝正方向，把自己带过去。
对方是墙时，墙不动，位移、速度都是零：弹簧力是 $k(0-x)=-kx$，阻尼力是 $b(0-\dot{x})=-b\dot{x}$。

### 画受力图的四步

**受力图**（free-body diagram）是把一个质量块单独取出来，画出作用在它上面的所有力。

1. **定正方向**：和题图里位移的箭头一致；位移、速度、力都用这一个方向。
2. **数力**：质量块和周围有几处相连，就有几个力，再加上外力。
	重力和支持力另算：沿水平方向运动时，两者在竖直方向抵消，不画。
	沿竖直方向运动、位移从平衡位置量起时，也不画重力：静止时弹簧已经多伸长了一段，这一段的拉力正好等于重力，两者在方程里抵消。
3. **定每个力的方向**：先假设自己和对方谁走得多、谁走得快。
	例如假设自己比对方走得多，也走得快；对方是墙时，就是假设自己往正方向动。
	按"阻碍相对运动"画箭头，力的大小写成这个假设下是正数的那个差，也就是"自己 − 对方"。
4. **写牛顿第二定律**：正方向的力减去反方向的力，等于质量乘加速度。

第 3 步的假设随便取，方程都对：实际情况和假设相反时，那个差是负数，力自动就反过来。

### 2023 卷 Q3(a)：竖直的质量-弹簧-阻尼（5 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (a) Draw a free body diagram and write down the equations of motion for the mass. [5]

题目要两样：质量的**受力图**（free body diagram）和**运动方程**（equations of motion）。
按"画受力图的四步"做；题干说位移从平衡位置（equilibrium position）量起，就是告诉你不画重力，答案里要交代一句。

左边是按卷面 Figure Q3 重画的装置，右边是要画的受力图：
![[答案 B 2023 卷 Q3a 受力图.png]]

**定正方向。** 题图里 $u(t)$ 和 $y(t)$ 都朝下，所以向下为正。

**数力。** 质量上面接弹簧，下面接阻尼器，还有外力 $u$，一共三个力。

**定方向。** 弹簧上端接着不动的支架，阻尼器下端接着地面，假设质量往下动：
- 上面的弹簧被拉长 $y$，把质量往上拉，$ky$ 向上。
- 下面的阻尼器被压短，阻碍质量往下走，把质量往上顶，$b\dot{y}$ 也向上。
	阻尼器虽然装在下面，它的另一头不动，阻尼力总和质量的速度方向相反，所以也向上。
- 外力 $u$ 向下。

**重力为什么不画。** 静止挂着时弹簧已经伸长一段 $\delta$，拉力 $k\delta$ 正好托住重力 $mg$；再往下走 $y$，拉力是 $k(\delta+y)$，减去重力只剩 $ky$。

**写方程。** 向下的力减去向上的力，等于质量乘加速度：
$$
m\ddot{y}=u-ky-b\dot{y}\quad\Longrightarrow\quad m\ddot{y}+b\dot{y}+ky=u
$$

**要记住**：受力图四步——定正方向（和题图位移的箭头一致）→ 数力（连着几个元件就有几个力，再加外力）→ 定方向（假设质量往正方向动，弹簧、阻尼器的力都朝反方向）→ 牛顿第二定律；位移从平衡位置量起就不画重力，答案里交代一句。

> [!success] 考场答案
> ![[答案 B 2023 卷 Q3a 受力图.png]]
> 照上图右半画受力图，再写：
> - Take **downward as positive**; forces on $m$: **applied force $u(t)$, downward**; **spring force $ky$, upward**; **damper force $b\dot{y}$, upward** (it opposes the velocity).
> - $y$ is measured from the **equilibrium position**, where the spring already balances the weight, so $mg$ does **not appear**.
> - **Newton's second law**: $m\ddot{y}=u(t)-ky-b\dot{y}$, i.e. $\boxed{m\ddot{y}+b\dot{y}+ky=u(t)}$.

### 从运动方程到传递函数

2023 卷那题只问到运动方程；后面几题都要接着求传递函数，先拿这条方程讲方法。

**拉普拉斯变换**（Laplace transform）把随时间变的量 $y(t)$ 换成复数 $s$ 的函数 $Y(s)$，变换以后的量一般用大写字母，$u$ 的变换是 $U$：
$$
Y(s)=\int_{0}^{\infty}y(t)\,e^{-st}\,\mathrm{d}t
$$
由这个定义能推出两条性质：
- **线性**：和的变换等于变换的和，常数可以提到外面；积分本来就有这个性质。所以一条方程可以一项一项地换。
- **求导**：分部积分，$\displaystyle\int_0^\infty\dot{y}\,e^{-st}\,\mathrm{d}t=\Bigl[y\,e^{-st}\Bigr]_0^\infty+s\int_0^\infty y\,e^{-st}\,\mathrm{d}t=sY(s)-y(0)$。
	中括号代入上下限：$t\to\infty$ 时 $y\,e^{-st}\to0$（$s$ 的实部取得足够大，$e^{-st}$ 比 $y$ 衰减得快），$t=0$ 时是 $y(0)$，所以是 $0-y(0)$。
	所以 $\dot{y}$ 的变换是 $sY(s)-y(0)$；对 $\dot{y}$ 再用一次，$\ddot{y}$ 的变换是 $s\,\bigl(sY(s)-y(0)\bigr)-\dot{y}(0)=s^{2}Y(s)-s\,y(0)-\dot{y}(0)$。

装置从静止开始时，开始时的位移 $y(0)$、速度 $\dot{y}(0)$ 都是零，后面那些项都没有了：每求一次导，变换以后就只是乘一个 $s$，微分方程就变成代数式。
"从静止开始"叫**零初始条件**（zero initial conditions），答案里要写出来。
**传递函数**（transfer function）是零初始条件下，输出的变换除以输入的变换：这里外力 $u$ 是输入，位移 $y$ 是输出，传递函数是 $\dfrac{Y(s)}{U(s)}$。

把 $m\ddot{y}+b\dot{y}+ky=u$ 一项一项地换：$\ddot{y}$ 换成 $s^{2}Y$（求两次导，乘两次 $s$），$\dot{y}$ 换成 $sY$，$y$ 换成 $Y$，$u$ 换成 $U$：
$$
ms^{2}Y+bsY+kY=U
$$
左边提出 $Y$，再两边除以 $U$ 和 $ms^{2}+bs+k$：
$$
(ms^{2}+bs+k)\,Y(s)=U(s)\quad\Longrightarrow\quad\frac{Y(s)}{U(s)}=\frac{1}{ms^{2}+bs+k}
$$

**要记住**：零初始条件下，求一次导就乘一个 $s$；左边提出 $Y$、右边提出 $U$，相除。
	分母的系数都是正的：弹簧力、阻尼力都阻碍运动，移到左边都是正号。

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

六问一条线：(i) 画 $M_1$ 的**受力图** → (ii) 写**微分方程** → (iii) 求**传递函数** $Y/X$ → (iv) 说**用了什么假设**；(v)(vi) 加上外力和摩擦，**重画受力图**（$M_1$、$M_2$ 各一张）、**重写 $M_1$ 的方程**。
和 2023 卷 Q3(a) 不同：这里没有力直接推 $M_1$，输入是小车的位移 $x$，小车靠弹簧和阻尼器把 $M_1$ 带着走。
弹簧另一头接在会动的小车上，所以弹簧的伸长是两个位移之差 $y-x$，不是 $y$；这是全题的关键。
卷面图上标着 $M_1=1$ kg，$k=1$ N/m，$b=1$ Ns/m，方程里直接代数。

**(i) $M_1$ 的受力图**
![[答案 B 2025 卷 Q2a 受力图.png]]
向右为正（$x$、$y$ 的箭头都朝右），假设 $M_1$ 比小车走得多，也走得快（$y>x$，$\dot{y}>\dot{x}$）；假设随便取，实际相反时差自动变成负数，方程不用改。
弹簧被拉长 $y-x$，阻尼器被拉开的速度是 $\dot{y}-\dot{x}$；两个元件都阻碍 $M_1$ 相对小车往右走，都把 $M_1$ 往左拉。
水平方向只有这两个力：没有外力推 $M_1$，题目也没提 $M_1$ 和小车之间的摩擦（(iv) 把它写成假设）。
竖直方向的重力和小车的支持力互相抵消，不画。

> [!success] 考场答案 (i)
> 先画上图右半的受力图，再写：
> - Take **right as positive** and assume $y>x$, $\dot{y}>\dot{x}$: the spring and the dashpot are **stretched** and both **pull $M_1$ to the left**.
> - **Spring force $k(y-x)$, to the left**; **dashpot force $b(\dot{y}-\dot{x})$, to the left**.

**(ii) 微分方程**

两个力都朝负方向，所以都带负号：
$$
M_1\ddot{y}=-k(y-x)-b(\dot{y}-\dot{x})
$$
代入 $M_1=1$ kg，$k=1$ N/m，$b=1$ Ns/m：$\ddot{y}=-(y-x)-(\dot{y}-\dot{x})$。
含 $y$ 的移到左边，含 $x$ 的留在右边：$\ddot{y}+\dot{y}+y=\dot{x}+x$。

> [!success] 考场答案 (ii)
> - **Newton's second law**: $M_1\ddot{y}=-k(y-x)-b(\dot{y}-\dot{x})$.
> - With $M_1=1$ kg, $k=1$ N/m and $b=1$ Ns/m: $\boxed{\ddot{y}+\dot{y}+y=\dot{x}+x}$.

**(iii) 传递函数**

hence 是说由 (ii) 的方程接着做：零初始条件下一项一项地变换，求导换成乘 $s$，$x$ 的变换记作 $X$：$s^{2}Y+sY+Y=sX+X$。
左边提出 $Y$，右边提出 $X$：$(s^{2}+s+1)\,Y=(s+1)\,X$，相除得 $\dfrac{Y}{X}=\dfrac{s+1}{s^{2}+s+1}$。
	输入在右边也带导数，所以分子不是常数，是 $s+1$。

> [!success] 考场答案 (iii)
> - **Laplace transform with zero initial conditions**:
> 	$s^{2}Y(s)+s\,Y(s)+Y(s)=s\,X(s)+X(s)$.
> - Collect terms: $(s^{2}+s+1)\,Y(s)=(s+1)\,X(s)$.
> - $\boxed{\dfrac{Y(s)}{X(s)}=\dfrac{s+1}{s^{2}+s+1}}$

**(iv) 用了什么假设**

写最要紧的一条：求传递函数时把求导换成乘 $s$，用的就是零初始条件。
再顺手补两条默认的：$M_1$ 和小车之间没有摩擦；弹簧和阻尼器是线性的。

> [!success] 考场答案 (iv)
> - **All initial conditions are zero** (the cart and $M_1$ are at rest before the input is applied).
> 	The **friction between $M_1$ and the cart is neglected**, and the spring and dashpot are **linear**.

**(v) 加上外力和摩擦，画两张受力图**
![[答案 B 2025 卷 Q2a 受力图 加外力和摩擦.png]]
题目加了三样东西，要重画受力图：向右的外力 $F=1$ N；$M_1$ 和小车台面之间的摩擦，系数 1 Ns/m，图上记作 $b_f$；小车有了质量 $M_2=1$ kg，所以要画两张受力图。
摩擦的单位 Ns/m 是力除以速度，按黏性摩擦算，也就是按阻尼器算：力等于 $b_f$ 乘 $M_1$ 和台面的速度差。

先看 $M_1$，仍然假设 $M_1$ 比小车走得多、走得快：
- 外力 $F$ 向右。
- 弹簧力 $k(y-x)$、阻尼力 $b(\dot{y}-\dot{x})$ 照旧向左。
- 摩擦力：$M_1$ 的速度是 $\dot{y}$，台面跟着小车，速度是 $\dot{x}$，速度差 $\dot{y}-\dot{x}$；摩擦阻碍 $M_1$ 相对台面往右滑，$b_f(\dot{y}-\dot{x})$ 也向左。

再看小车 $M_2$：$M_1$ 受的弹簧力、阻尼力、摩擦力，小车都受到一个一样大、方向相反的力（外力 $F$ 只推 $M_1$）：
- 摩擦力：$M_1$ 和台面直接接触，作用力和反作用力大小相等、方向相反（牛顿第三定律），所以台面受 $b_f(\dot{y}-\dot{x})$，向右。
- 弹簧力和阻尼器的力：弹簧、阻尼器没有质量，两端的力一样大、方向相反。
	右端把 $M_1$ 往左拉，左端就把小车左边竖起的挡板往右拉，大小仍是 $k(y-x)$、$b(\dot{y}-\dot{x})$。

$x$ 仍然是输入：要让小车按 $x(t)$ 走，外界必须推着小车，这个推力记作 $f_x$，向右画在小车上。
题目没提小车和地面之间的摩擦，答案里写成假设：不考虑。

> [!success] 考场答案 (v)
> ![[答案 B 2025 卷 Q2a 受力图 加外力和摩擦.png]]
> 照上图下半画两张受力图，再写：
> - **On $M_1$**: the **applied force $F=1$ N to the right**; the spring force $k(y-x)$, the dashpot force $b(\dot{y}-\dot{x})$ and the **friction force $b_f(\dot{y}-\dot{x})$**, all **to the left**.
> 	Here $b_f=1$ Ns/m is the friction coefficient between $M_1$ and $M_2$.
> - **On $M_2$**: the same three forces act in the **opposite direction** (Newton's third law; the massless spring and dashpot pass on equal and opposite forces), so $k(y-x)$, $b(\dot{y}-\dot{x})$ and $b_f(\dot{y}-\dot{x})$ are all **to the right**.
> - The **driving force $f_x$** that makes the cart follow the input $x(t)$ also acts on $M_2$, to the right.
> - Assumption: the friction between the cart and the ground is neglected.

**(vi) 新的微分方程**

只要 $M_1$ 的方程，(v) 画的 $M_2$ 受力图这里用不到。
在 (ii) 的方程右边加上外力 $F$，再减去摩擦力：
$$
M_1\ddot{y}=F-k(y-x)-b(\dot{y}-\dot{x})-b_f(\dot{y}-\dot{x})
$$
代入卷面 Figure 2a 上的 $M_1=1$ kg、$k=1$ N/m、$b=1$ Ns/m 和题干的 $F=1$ N、$b_f=1$ Ns/m：$\ddot{y}=1-(y-x)-(\dot{y}-\dot{x})-(\dot{y}-\dot{x})=1-y+x-2\dot{y}+2\dot{x}$。
含 $y$ 的移到左边：$\ddot{y}+2\dot{y}+y=2\dot{x}+x+1$。
阻尼器和摩擦的系数都是 1，合起来 $\dot{y}$、$\dot{x}$ 前面都是 2；外力成了常数项 1。

**要记住**：输入是小车的位移 $x$ 时，弹簧的伸长、阻尼器和摩擦的速度差都写成"$M_1$ 减小车"（$y-x$、$\dot{y}-\dot{x}$），含 $x$ 的项留在等号右边，所以分子是 $s+1$；小车也要画受力图时，它受的弹簧力、阻尼力、摩擦力和 $M_1$ 受的一样大、方向相反，再加上让小车按 $x$ 走的推力。

> [!success] 考场答案 (vi)
> - **Newton's second law for $M_1$**: $M_1\ddot{y}=F-k(y-x)-b(\dot{y}-\dot{x})-b_f(\dot{y}-\dot{x})$.
> - With $M_1=1$ kg, $k=1$ N/m, $b=1$ Ns/m, $F=1$ N and $b_f=1$ Ns/m: $\boxed{\ddot{y}+2\dot{y}+y=2\dot{x}+x+1}$.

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

四问一条线：B 点**受力图**（每个力标出大小）→ B 点**运动方程** → C 点受力图和方程 → 零初始条件下求**传递函数** $Y/X$（消去 $z$）。
这道题没有质量块，只有 A、B、C 三个点：A 的位移 $x$ 是输入，B 的位移 $y$ 是输出，C 的位移 $z$ 是中间量，最后要消掉。
点没有质量：牛顿第二定律"合力 = 质量 × 加速度"里质量是 0，所以**作用在一个点上的力，加起来等于零**。
受力图要把每个力的大小和方向都写出来（clearly showing the value of each force）。

**(i) B 点的受力图**（取出来的是没有质量的点，画法和质量块一样：定正方向、数力、定方向、写力的平衡）
![[答案 B 2022 卷 Q3 受力图 B 点.png]]
B 点接着三个元件：上面有弹簧（2 N/m）和阻尼器（1 Ns/m），下面有阻尼器（1 Ns/m）。
向下为正：题图里 $x$、$y$、$z$ 的箭头都朝下。
假设 A 走得最多、也最快，B 其次，C 最少、最慢（$x>y>z$，$\dot{x}>\dot{y}>\dot{z}$），那么夹在两点之间的元件都被压短，往两头顶。
三个力按"阻碍相对运动"定方向，大小是系数乘差：
- A、B 之间的弹簧：A 比 B 多走 $x-y$，弹簧被压短 $x-y$，力是 $2(x-y)$；它阻碍 A、B 靠近，把 B 往下推。
- A、B 之间的阻尼器：A 比 B 快 $\dot{x}-\dot{y}$，力是 $1(\dot{x}-\dot{y})$，也把 B 往下推。
- B、C 之间的阻尼器：B 比 C 快 $\dot{y}-\dot{z}$，力是 $1(\dot{y}-\dot{z})$；它阻碍 B 相对 C 往下走，把 B 往上推。

> [!success] 考场答案 (i)
> ![[答案 B 2022 卷 Q3 受力图 B 点.png]]
> 照上图右半画受力图，再写：
> - Take **downward as positive** and assume A moves most and C least ($x>y>z$, $\dot{x}>\dot{y}>\dot{z}$), so every element between two points is **being compressed**.
> - **Spring A–B**: **$2(x-y)$, downward** (it pushes B down).
> - **Dashpot A–B**: **$1(\dot{x}-\dot{y})$, downward** (it also pushes B down).
> - **Dashpot B–C**: **$1(\dot{y}-\dot{z})$, upward** (it resists the motion of B relative to C).

**(ii) B 点的运动方程**

B 点没有质量，力加起来等于零；向下的两个力减去向上的一个：
$$
2(x-y)+(\dot{x}-\dot{y})-(\dot{y}-\dot{z})=0
$$
展开：$2x-2y+\dot{x}-\dot{y}-\dot{y}+\dot{z}=0$，即 $\dot{x}+2x-2\dot{y}-2y+\dot{z}=0$。
含输入 $x$ 的留在左边，其余移到右边：$\dot{x}+2x=2\dot{y}+2y-\dot{z}$。
	输入单独放在一边，(iv) 变换以后好提出 $X$。

> [!success] 考场答案 (ii)
> - Point B has **no mass**, so the **forces at B balance** ($\sum F=0$):
> 	$2(x-y)+(\dot{x}-\dot{y})-(\dot{y}-\dot{z})=0$.
> - Rearranged: $\boxed{\dot{x}+2x=2\dot{y}+2y-\dot{z}}$.

**(iii) C 点**
![[答案 B 2022 卷 Q3 受力图 C 点.png]]
C 点只接着两个元件；正方向、假设和 B 点一样：向下为正，B 比 C 走得快。
- 上面的阻尼器：B 比 C 快 $\dot{y}-\dot{z}$，阻尼器被压短，往两头顶，把 C 往下推，力是 $1(\dot{y}-\dot{z})$。
	阻尼器没有质量，两端的力一样大、方向相反（B1 开头讲过），所以这个力和它对 B 的力（(i) 里向上的 $1(\dot{y}-\dot{z})$）大小相等、方向相反。
- 下面的弹簧（1 N/m）另一头固定在地面：C 往下走 $z$，弹簧被压短 $z$，把 C 往上推，力是 $1\cdot z$。

C 点也没有质量，力加起来等于零：向下的减去向上的，$(\dot{y}-\dot{z})-z=0$，移项得 $\dot{y}=\dot{z}+z$。

> [!success] 考场答案 (iii)
> 先画上图右半的受力图，再写：
> - **Dashpot B–C**: **$1(\dot{y}-\dot{z})$, downward**, equal and opposite to its force on B.
> - **Spring C–ground**: **$1\cdot z$, upward**; its lower end is fixed, so its compression is $z$.
> - Point C also has **no mass**, so the **forces balance**: $(\dot{y}-\dot{z})-z=0$, i.e. $\boxed{\dot{y}=\dot{z}+z}$.

**(iv) 传递函数**

B、C 两条方程里有 $x$、$y$、$z$ 三个量，要的是 $Y$ 比 $X$，所以先变换，再消去 $Z$（大写是变换以后的量）。
	在时间里，C 点的方程 $\dot{y}=\dot{z}+z$ 解不出 $z$ 本身（$z$ 和 $\dot{z}$ 混在一起），要消掉就得再求导、再代回，很麻烦。
	变换以后成了代数式 $sY=(s+1)Z$，$Z$ 可以直接解出来、代进去。
1. 零初始条件下一项一项地变换，求导换成乘 $s$。
	B 点 $\dot{x}+2x=2\dot{y}+2y-\dot{z}$ 变成 $sX+2X=2sY+2Y-sZ$，即 $(s+2)X=2(s+1)Y-sZ$。
	C 点 $\dot{y}=\dot{z}+z$ 变成 $sY=sZ+Z$，即 $sY=(s+1)Z$。
2. C 点的方程项数少，先从它解出 $Z=\dfrac{s}{s+1}Y$。
3. 代进 B 点：$sZ=\dfrac{s^{2}}{s+1}Y$，所以 $(s+2)X=2(s+1)Y-\dfrac{s^{2}}{s+1}Y=\left[2(s+1)-\dfrac{s^{2}}{s+1}\right]Y$。
4. 通分：$2(s+1)-\dfrac{s^{2}}{s+1}=\dfrac{2(s+1)^{2}-s^{2}}{s+1}$，分子展开是 $2s^{2}+4s+2-s^{2}=s^{2}+4s+2$，所以 $(s+2)X=\dfrac{s^{2}+4s+2}{s+1}Y$。
5. 两边乘 $s+1$：$(s+1)(s+2)X=(s^{2}+4s+2)Y$；再除以 $X$ 和 $s^{2}+4s+2$。
	分子展开是 $(s+1)(s+2)=s^{2}+3s+2$：$\dfrac{Y}{X}=\dfrac{(s+1)(s+2)}{s^{2}+4s+2}=\dfrac{s^{2}+3s+2}{s^{2}+4s+2}$。

**要记住**：没有质量的点，力加起来等于零；多一个中间位移就多一条方程，变换成代数式以后从项数少的那条解出它、代进另一条。

> [!success] 考场答案 (iv)
> - **Laplace transform with zero initial conditions**.
> 	At B: $(s+2)\,X(s)=(2s+2)\,Y(s)-s\,Z(s)$.
> 	At C: $s\,Y(s)=(s+1)\,Z(s)$.
> - From C: $Z(s)=\dfrac{s}{s+1}\,Y(s)$.
> - **Eliminate $Z(s)$** in the equation at B: $(s+2)\,X(s)=\left[2(s+1)-\dfrac{s^{2}}{s+1}\right]Y(s)$.
> - Common denominator: $(s+2)\,X(s)=\dfrac{2(s+1)^{2}-s^{2}}{s+1}\,Y(s)=\dfrac{s^{2}+4s+2}{s+1}\,Y(s)$.
> - $\boxed{\dfrac{Y(s)}{X(s)}=\dfrac{(s+1)(s+2)}{s^{2}+4s+2}=\dfrac{s^{2}+3s+2}{s^{2}+4s+2}}$

### Tutorial B Q2(a)：三个质量，列方程不求解

> (a) Consider the translational mechanical system shown in Figure Q2a.
> (i) Write, but do not solve, the equations of motion for each mass in the system shown in Figure Q2a. [12]
> (ii) Now write the corresponding Laplace transform of the motion equation for each mass. [3]

Tutorial B 的 Figure Q2a：
![[Tutorial B Figure Q2a.png]]
题目没有解释记号，看图上的画法：$K$ 标在弹簧旁边，是弹簧常数；$f_v$ 的箭头指着两个面接触的地方，是黏性摩擦系数（下标 v 是 viscous，黏性），按阻尼器算。
$M_3$ 压在 $M_1$ 和 $M_2$ 上面，$f_{v3}$、$f_{v4}$ 是它和下面两个质量之间的摩擦；$f_{v1}$、$f_{v2}$ 是 $M_1$、$M_2$ 和地面之间的摩擦。
正方向向右，四个箭头 $x_1$、$x_2$、$x_3$、$f(t)$ 都朝右。

(i) 题目要**每个质量的运动方程**，只写不解（write, but do not solve）：三个质量各一张受力图、一条方程；(ii) 再把三条方程各做一次**拉普拉斯变换**。

质量多了，不用逐个想箭头，直接用 B1 开头的带符号式写："自己"是正在写方程的质量块，"对方"是元件另一头接着的东西，元件对自己的力是"系数 ×（对方 − 自己）"。
牛顿第二定律写成"质量 × 加速度 = 各力之和"，每个元件在等号右边贡献一项"系数 ×（对方 − 自己）"；移到左边，就变成"系数 ×（自己 − 对方）"。
外力不用移项，留在等号右边，和正方向相同就取正号。
所以每个质量一条方程：
**自己的质量 × 加速度，加上每个相连的元件一项"系数 ×（自己 − 对方）"，等于作用在自己身上的外力。**
	弹簧用位移之差，摩擦用速度之差。
	对方是墙或地面时，对方的位移、速度是零，括号里只剩自己那一项；例如 $M_1$ 的弹簧 $K_1$ 另一头接墙，这一项是 $K_1x_1$，不能丢。

以 $M_1$ 为例，数它和谁相连：
- 弹簧 $K_1$ 接墙，墙不动，$K_1x_1$。
- 弹簧 $K_2$ 接 $M_2$，$K_2(x_1-x_2)$。
- 摩擦 $f_{v1}$ 接地面，$f_{v1}\dot{x}_1$。
- 摩擦 $f_{v3}$ 接 $M_3$，$f_{v3}(\dot{x}_1-\dot{x}_3)$。

加起来，$M_1$ 上没有外力：$M_1\ddot{x}_1+K_1x_1+K_2(x_1-x_2)+f_{v1}\dot{x}_1+f_{v3}(\dot{x}_1-\dot{x}_3)=0$。

$M_2$ 接着弹簧 $K_2$（对方 $M_1$）、摩擦 $f_{v2}$（地面）、摩擦 $f_{v4}$（对方 $M_3$），外力 $f(t)$ 写在右边：
$M_2\ddot{x}_2+K_2(x_2-x_1)+f_{v2}\dot{x}_2+f_{v4}(\dot{x}_2-\dot{x}_3)=f(t)$。

$M_3$ 只接着两个摩擦面，$f_{v3}$（对方 $M_1$）和 $f_{v4}$（对方 $M_2$），上面没有外力，右边是 0：
$M_3\ddot{x}_3+f_{v3}(\dot{x}_3-\dot{x}_1)+f_{v4}(\dot{x}_3-\dot{x}_2)=0$。

把括号展开、同类项合并，就是答案里方框框住的写法；合并以后自己的位移、速度前面都是正号，对方的都是负号。

题目只说写方程（write），答案里每个质量还是先画受力图再写方程，每一项是哪个元件的力一目了然，也不容易漏。
每张图各自假设自己比每个对方都走得多、走得快，元件的力就都朝负方向（$M_2$ 上的外力 $f(t)$ 照旧朝正方向）。

**(ii) 变换。** 零初始条件下一项一项地变换：求导换成乘 $s$，$x_1$ 的变换记作 $X_1(s)$，$x_2$、$x_3$ 依此类推，$f(t)$ 的变换记作 $F(s)$。
三条方程合并同类项以后，逐条变换：
- $M_1$：$M_1\ddot{x}_1+(f_{v1}+f_{v3})\dot{x}_1+(K_1+K_2)x_1-K_2x_2-f_{v3}\dot{x}_3=0$ 变成 $M_1s^{2}X_1+(f_{v1}+f_{v3})sX_1+(K_1+K_2)X_1-K_2X_2-f_{v3}sX_3=0$。
	前三项都含 $X_1$，提出来：$\left[M_1s^{2}+(f_{v1}+f_{v3})s+K_1+K_2\right]X_1-K_2X_2-f_{v3}s\,X_3=0$。
- $M_2$：$M_2\ddot{x}_2+(f_{v2}+f_{v4})\dot{x}_2+K_2x_2-K_2x_1-f_{v4}\dot{x}_3=f(t)$ 变成 $M_2s^{2}X_2+(f_{v2}+f_{v4})sX_2+K_2X_2-K_2X_1-f_{v4}sX_3=F$。
	提出 $X_2$，按 $X_1$、$X_2$、$X_3$ 排好：$-K_2X_1+\left[M_2s^{2}+(f_{v2}+f_{v4})s+K_2\right]X_2-f_{v4}s\,X_3=F$。
- $M_3$：$M_3\ddot{x}_3+(f_{v3}+f_{v4})\dot{x}_3-f_{v3}\dot{x}_1-f_{v4}\dot{x}_2=0$ 变成 $M_3s^{2}X_3+(f_{v3}+f_{v4})sX_3-f_{v3}sX_1-f_{v4}sX_2=0$。
	提出 $X_3$，排好：$-f_{v3}s\,X_1-f_{v4}s\,X_2+\left[M_3s^{2}+(f_{v3}+f_{v4})s\right]X_3=0$。

**要记住**：先数每个质量和谁相连（弹簧、摩擦面、墙或地面），每个相连的元件写一项"系数 ×（自己 − 对方）"，弹簧用位移之差、摩擦用速度之差，接墙或地面时对方是零；变换时零初始条件，同一个 $X$ 的各项提出来合并。

> [!success] 考场答案
> (i) 三个质量各一张受力图、一条方程：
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
> (ii) **Laplace transform with zero initial conditions**：
> - $M_1$: $\left[M_1s^{2}+(f_{v1}+f_{v3})s+K_1+K_2\right]X_1(s)-K_2X_2(s)-f_{v3}s\,X_3(s)=0$
> - $M_2$: $-K_2X_1(s)+\left[M_2s^{2}+(f_{v2}+f_{v4})s+K_2\right]X_2(s)-f_{v4}s\,X_3(s)=F(s)$
> - $M_3$: $-f_{v3}s\,X_1(s)-f_{v4}s\,X_2(s)+\left[M_3s^{2}+(f_{v3}+f_{v4})s\right]X_3(s)=0$

### Tutorial B Q2(b)：去掉一个质量，求传递函数

> (b) If the system changed as shown in Figure Q2b, find the transfer function, $X_1(s)/F(s)$. [5]

Tutorial B 的 Figure Q2b：
![[Tutorial B Figure Q2b.png]]

题目要换了图以后的**传递函数** $X_1(s)/F(s)$。不用重新列方程：图上少了 $M_3$，摩擦 $f_{v3}$、$f_{v4}$ 也跟着没了，把 (a)(ii) 的结果里这几项去掉，再消去 $X_2$。
(a) 变换以后的 $M_1$、$M_2$ 两条是 $\left[M_1s^{2}+(f_{v1}+f_{v3})s+K_1+K_2\right]X_1-K_2X_2-f_{v3}s\,X_3=0$ 和 $-K_2X_1+\left[M_2s^{2}+(f_{v2}+f_{v4})s+K_2\right]X_2-f_{v4}s\,X_3=F$。
令 $f_{v3}=f_{v4}=0$，含 $X_3$ 的两项随之变成零：
- $M_1$：$(M_1s^{2}+f_{v1}s+K_1+K_2)\,X_1-K_2X_2=0$。
- $M_2$：$-K_2X_1+(M_2s^{2}+f_{v2}s+K_2)\,X_2=F$。

未知数是 $X_1$ 和 $X_2$；力作用在 $M_2$ 上，问的是 $X_1$，所以消去 $X_2$：
1. 从 $M_1$ 的方程解 $X_2$：它的右边是 0，没有 $F$，解出来最简单。
	移项得 $K_2X_2=(M_1s^{2}+f_{v1}s+K_1+K_2)X_1$，所以 $X_2=\dfrac{M_1s^{2}+f_{v1}s+K_1+K_2}{K_2}X_1$。
2. 代进 $M_2$ 的方程：$-K_2X_1+(M_2s^{2}+f_{v2}s+K_2)\dfrac{M_1s^{2}+f_{v1}s+K_1+K_2}{K_2}X_1=F$。
3. 两边乘 $K_2$：$-K_2^{2}X_1+(M_2s^{2}+f_{v2}s+K_2)(M_1s^{2}+f_{v1}s+K_1+K_2)X_1=K_2F$；提出 $X_1$：$\left[(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}\right]X_1=K_2F$。
4. 两边除以 $F$ 和方括号里的式子：
$$
\frac{X_1}{F}=\frac{K_2}{(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}}
$$
题目没有要求展开，写成乘积的形式就可以停。

**要记住**：多个质量时，每个质量一条"质量 × 加速度 + 每个元件一项系数 ×（自己 − 对方）= 外力"；求某个输出，就从右边为 0 的那条解出其余位移，代进有外力的那条。

> [!success] 考场答案
> - Without $M_3$, $f_{v3}$ and $f_{v4}$, the equations of part (a) become, with **zero initial conditions**:
> 	$M_1$: $(M_1s^{2}+f_{v1}s+K_1+K_2)\,X_1(s)=K_2X_2(s)$.
> 	$M_2$: $(M_2s^{2}+f_{v2}s+K_2)\,X_2(s)-K_2X_1(s)=F(s)$.
> - From the first equation: $X_2(s)=\dfrac{M_1s^{2}+f_{v1}s+K_1+K_2}{K_2}\,X_1(s)$.
> - **Substitute** into the second equation and multiply by $K_2$:
> 	$\left[(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}\right]X_1(s)=K_2F(s)$.
> - $\boxed{\dfrac{X_1(s)}{F(s)}=\dfrac{K_2}{(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}}}$

> 讲义里的详细版：[[B-I 机械系统的数学模型#3.2 画受力图、写方程的四个步骤|受力图的四个步骤]]、[[B-I 机械系统的数学模型#4.1 输入是位移：推着支座走|输入是位移：推着支座走]]、[[B-I 机械系统的数学模型#4.2 没有质量的接头|没有质量的接头]]、[[B-I 机械系统的数学模型#5.2 对着图直接写方程|对着图直接写方程]]。

## B2 电路的微分方程与传递函数

2024 卷考过 2 问，共 9 分：列微分方程并写明假设，求传递函数。

### 三种元件，一条定律

![[B-II 三种元件.png]]
图的上半是三种元件，红色是电流 $i$，蓝色是电压 $v$：
- **电阻**（resistor）：$v=Ri$，电压和电流成正比。
- **电感**（inductor）：$v=L\dfrac{\mathrm{d}i}{\mathrm{d}t}$，电流变得越快，电压越大（电流下降时电压是负的）。
- **电容**（capacitor）：$i=C\dfrac{\mathrm{d}v}{\mathrm{d}t}$，电压变得越快，电流越大。

图的下半给三个元件通同样的电流（红线：先升、再平、再降），画出各自的电压（蓝线）：
- 电阻的电压和电流一个样子。
- 电感的电压只在电流变化时有：电流上升时为正，平的时候为零，下降时为负。
- 电容的电压是电流一点点积累起来的，电流为正就一直升，电流降到零就停在那里。

**基尔霍夫电压定律**（Kirchhoff's voltage law，KVL）：沿一个闭合的回路（从一点出发沿导线回到原处）走一圈，电源给的电压等于各个元件的电压之和。
	各元件的电压都按电流流过的方向取：电流从哪一端流进，哪一端就是 +。

### 2024 卷 Q2(b)(i)(ii)：LRC 电路（9 分）

> (b) Figure 2 illustrates an inductor-resistor-capacitor (LRC) circuit driven by a voltage input $V_i(t)$.
> i.) For the electrical circuit illustrated in Figure 2, derive an ordinary differential equation that relates the output voltage to the inductance $L$, resistance $R$, capacitance $C$, and the applied voltage $V_i(t)$.
> Clearly state any assumptions made during the derivation. [6]
> ii.) Derive the transfer function for the circuit presented in Figure 2. [3]

卷面上的 Figure 2：
![[真题 2024 卷 Figure 2.png]]
两根竖箭头表示电压：左边 $V_i(t)$ 是加在电路上的输入电压，右边 $V_o(t)$ 是电容两端的输出电压。

按原卷重画的电路，标出了回路电流 $i$ 和电感、电阻的电压，电容的电压就是 $V_o$：
![[答案 B 2024 卷 Q2b 电路图.png]]

(i) 题目要**输出电压和输入电压之间的微分方程**，点名写明**假设**（clearly state any assumptions）：写假设、KVL、消去电流只留 $V_o$ 和 $V_i$；(ii) 要**传递函数**：零初始条件下变换、相除。

**(i) 微分方程**

**先写假设。**
最要紧的一条是输出端开路：输出端不接负载（不接别的东西），没有电流从输出端流走，所以同一个电流 $i$ 依次流过 $L$、$R$、$C$。
再写元件是理想的、线性的、定常的。
	理想指每个元件只有自己的作用，例如电感没有电阻、电容不漏电。
	线性指 $L$、$R$、$C$ 不随电流、电压变；定常指它们不随时间变。下面求导时才能把 $L$、$C$ 提到导数外面。
电压源也是理想的：它给出的电压就是 $V_i$，不随电流改变。

**再写 KVL。** 输入电压等于三个元件的电压相加，电容的电压就是输出 $V_o$。
题目把随时间变的电压写成大写 $V_i(t)$、$V_o(t)$；下面变换以后写成 $V_i(s)$、$V_o(s)$，用括号里的 $t$、$s$ 区分。
$$
V_i(t)=L\frac{\mathrm{d}i}{\mathrm{d}t}+Ri+V_o(t)
$$

**最后消去电流。** 题目要的是 $V_o$ 和 $V_i$ 的关系，方程里不能有 $i$。
电容的电压是 $V_o$，电流 $i=C\dfrac{\mathrm{d}V_o}{\mathrm{d}t}$；再求一次导，$\dfrac{\mathrm{d}i}{\mathrm{d}t}=C\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}$。
两个都代进 KVL：$V_i(t)=LC\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}+RC\dfrac{\mathrm{d}V_o}{\mathrm{d}t}+V_o(t)$，就只剩 $V_i$ 和 $V_o$。

**(ii) 传递函数**

零初始条件，要的是一开始 $V_o=0$、$\dfrac{\mathrm{d}V_o}{\mathrm{d}t}=0$：B1 讲过，二阶导数的变换是 $s^{2}Y-s\,y(0)-\dot{y}(0)$，这两个初始值是零，求导才只剩乘 $s$。
电容的电压就是 $V_o$；$\dfrac{\mathrm{d}V_o}{\mathrm{d}t}=\dfrac{i}{C}$，而电感的电流就是回路电流 $i$。所以在电路里，零初始条件就是电容一开始没有电压、电感一开始没有电流。
一项一项地变换，求导换成乘 $s$：$LCs^{2}V_o(s)+RCs\,V_o(s)+V_o(s)=V_i(s)$。
提出 $V_o(s)$：$(LCs^{2}+RCs+1)\,V_o(s)=V_i(s)$；两边除以 $V_i(s)$ 和 $LCs^{2}+RCs+1$，得 $\dfrac{V_o(s)}{V_i(s)}=\dfrac{1}{LCs^{2}+RCs+1}$。

**另一种求法：阻抗分压。** 不列微分方程，直接在变换以后算；B3 的运放电路也要用阻抗。
把每个元件都看成电阻（$V(s)$、$I(s)$ 是元件电压、电流的变换）：
- 电感：$v=L\dfrac{\mathrm{d}i}{\mathrm{d}t}$ 变换以后是 $V(s)=Ls\,I(s)$，和电阻的 $V=RI$ 一个样子，相当于一个"电阻"，只是它的值 $Ls$ 随 $s$ 变。
- 电容：$i=C\dfrac{\mathrm{d}v}{\mathrm{d}t}$ 变换以后是 $I(s)=Cs\,V(s)$，即 $V(s)=\dfrac{1}{Cs}\,I(s)$，相当于值是 $\dfrac{1}{Cs}$ 的"电阻"。

$R$、$Ls$、$\dfrac{1}{Cs}$ 都叫**阻抗**（impedance）；几个元件串联，总阻抗是各自相加，和电阻串联一样。
![[B-II RLC 分压.png|560]]
图里 $Z_1=Ls+R$ 是电感和电阻的阻抗之和，$Z_2=\dfrac{1}{Cs}$ 是电容的阻抗；输出端开路，流出去的电流是 0 A，同一个电流 $I(s)$ 流过 $Z_1$ 和 $Z_2$。
串联的元件按阻抗分电压，叫**分压**（voltage divider）：
- 同一个电流 $I(s)$，$Z_2$ 上的电压是 $V_o(s)=Z_2I(s)$，总电压是 $V_i(s)=(Z_1+Z_2)I(s)$。
- 两式相除，$I(s)$ 约掉，$\dfrac{V_o(s)}{V_i(s)}=\dfrac{Z_2}{Z_1+Z_2}$：各占的比例等于自己的阻抗除以总阻抗。
输出是电容那一份：$\dfrac{V_o(s)}{V_i(s)}=\dfrac{1/(Cs)}{Ls+R+1/(Cs)}$。
分子、分母同乘 $Cs$，得 $\dfrac{1}{LCs^{2}+RCs+1}$，结果相同。

**要记住**：电路题先写假设（输出开路、元件理想线性），再 KVL，最后用 $i=C\dfrac{\mathrm{d}V_o}{\mathrm{d}t}$ 消去电流；求传递函数也可以直接按阻抗分压写。

> [!success] 考场答案
> (i) 微分方程：
> - **Assumptions**: $L$, $R$ and $C$ are **ideal, linear and constant**; the voltage source is ideal; the **output is open-circuit (no load current)**, so the **same current $i(t)$** flows through $L$, $R$ and $C$.
> - **Kirchhoff's voltage law**: $V_i(t)=L\dfrac{\mathrm{d}i}{\mathrm{d}t}+R\,i+V_o(t)$.
> - **Capacitor current**: $i=C\dfrac{\mathrm{d}V_o}{\mathrm{d}t}$, so $\dfrac{\mathrm{d}i}{\mathrm{d}t}=C\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}$.
> - **Substitute to eliminate $i$**: $\boxed{LC\dfrac{\mathrm{d}^{2}V_o}{\mathrm{d}t^{2}}+RC\dfrac{\mathrm{d}V_o}{\mathrm{d}t}+V_o=V_i(t)}$.
>
> (ii) 传递函数：
> - **Laplace transform with zero initial conditions** (no initial capacitor voltage and no initial inductor current): $(LCs^{2}+RCs+1)\,V_o(s)=V_i(s)$.
> - $\boxed{\dfrac{V_o(s)}{V_i(s)}=\dfrac{1}{LCs^{2}+RCs+1}}$

> 讲义里的详细版：[[B-II 电路与机电系统的数学模型#1.2 例：RLC 串联电路|例：RLC 串联电路]]。

## B3 运放电路

2023 卷一道运算放大器（简称运放）的大题考了 5 问，共 17 分。
Tutorial B 还有一道运放题，电路的接法和 2023 卷那道不同，解法也不同。

### 理想运放的两条规则

**运算放大器**（operational amplifier，op-amp，简称运放）画成一个三角形：左边两个输入端，标 + 的叫同相端，标 − 的叫反相端；右边的尖角是输出端。
它把同相端减反相端的电压差放大极多倍（几万到几十万倍），送到输出端。
运放靠电源供电，输出电压不会超出电源电压（例如 ±15 V）。

**理想运放**是把放大倍数和输入端的阻抗（从输入端看进运放里面，相当于一个电阻）都当作无穷大。
	还把输出端的内阻当作零。
接成**负反馈**（输出经过元件接回反相端）时，用下面两条规则就能算出输出电压：
- **输入端不取电流**（no input current）。
	原因：输入端的阻抗极大，电流进不去。
- **两个输入端的电压相等**（virtual short）。
	原因：输出 = 放大倍数 × 两端之差，所以两端之差 = 输出 ÷ 放大倍数；输出只有几伏，除以几十万，差几乎是零。
	这要靠负反馈：反相端的电压一升高，差（同相端减反相端）就变小，输出跟着降低，经反馈又把反相端拉低，差回到零附近；反相端电压降低时也一样往回拉。
	不接反馈，输出马上达到电源电压，不能再变大。
	电路里的"地"是 0 V 的参考点。同相端接地时，反相端也是 0 V，叫**虚地**（virtual earth）。

### 反相接法，一个公式

输入电压 $V_i$ 经过阻抗 $Z_i$ 接到反相端，输出电压 $V_o$ 经过阻抗 $Z_f$ 接回反相端，同相端接地，叫**反相接法**（inverting）。
这里的 $V_i$、$V_o$ 都是变换以后的量（B2 的阻抗只在变换以后才能这样用）：
![[B-II 反相接法.png]]
$Z$ 是阻抗（B2 讲过）：电阻是 $R$，电容是 $\dfrac{1}{Cs}$，电感是 $Ls$，串联就相加。
阻抗的意思就是"电压差 = 阻抗 × 电流"，所以流过一个阻抗的电流 = 两端电压之差 ÷ 阻抗。
	电流按箭头的方向流：从箭尾那一端流到箭头那一端。差写成"箭尾那一端的电压 − 箭头那一端的电压"，算出来是正数，电流就真的朝箭头方向流。
图左半里电流记作 $I$，它从输入流到反相端，再全部流过 $Z_f$ 到输出：
1. 反相端是 0 V（虚地），所以流过 $Z_i$ 的电流是 $\dfrac{V_i-0}{Z_i}$。
2. 反相端不取电流，这个电流只能全部流过 $Z_f$；它从反相端流向输出端，所以也等于 $\dfrac{0-V_o}{Z_f}$。
3. 两个相等：$\dfrac{V_i}{Z_i}=-\dfrac{V_o}{Z_f}$。两边乘 $Z_f$，得 $\dfrac{Z_f}{Z_i}V_i=-V_o$；两边乘 $-1$、再除以 $V_i$：
$$
\frac{V_o}{V_i}=-\frac{Z_f}{Z_i}
$$

图的右半是一个数值例子，再看一次：
![[B-II 反相接法.png]]
两个阻抗都用电阻，$R_f=3R_i$，输入 2 V。
	横轴是沿电流走过的电阻，$R_f$ 那段是 $R_i$ 的 3 倍长；纵轴是电压。
电压从 2 V 沿 $R_i$ 降到 0 V（反相端），再沿 $R_f$ 降到 −6 V（输出）。
同一个电流流过两个电阻，电阻是 3 倍，降得也是 3 倍：$-6=-3\times2$，和公式 $-\dfrac{Z_f}{Z_i}=-3$ 一致。

### 2023 卷 Q2(b)：两级运放电路（17 分）

> (b) An operational amplifier circuit is shown in Figure Q2a.
> The op-amp is ideal and the input and output voltages for the circuit are $e_i$ and $e$ respectively.
> (i) Using the impedance approach, obtain the transfer function, $E(s)/E_i(s)$. [3]

卷面上的 Figure Q2a：
![[真题 2023 卷 Figure Q2a.png]]
图里两个运放电路首尾相接：前一个的输出接到后一个的输入，每一个叫一**级**（stage）。

五问一条线：(i) 用阻抗法求第一级的**传递函数** → (ii) 接上第二级，求**整个电路的传递函数** → (iii) 代数，求**单位冲激响应** → (iv) 去掉 $C_2$，说**斜坡输入下的输出**有什么结论 → (v) **评价温度补偿**。
(i) 点名 using the impedance approach：用反相接法的公式 $-\dfrac{Z_f}{Z_i}$，答案里写出两条规则和"电流相等"这一步，再得到公式。

**(i) 第一级的传递函数**
![[答案 B 2023 卷 Q2b 第一级.png]]
对照三处，正是反相接法：输入 $e_i$ 经 $R_1$ 接到反相端；输出 $e$ 经 $R_2$、$C_2$ 接回反相端；同相端接地。
图里的 $Z_1$、$Z_2$ 就是公式 $\dfrac{V_o}{V_i}=-\dfrac{Z_f}{Z_i}$ 里的 $Z_i$、$Z_f$；$E_i$、$E$ 是 $e_i$、$e$ 的变换，对应公式里的 $V_i$、$V_o$。
电路里一条走电流的路叫一条**支路**（branch）：
- 输入那条支路只有 $R_1$，$Z_1=R_1$。
- 反馈那条支路是 $R_2$ 串 $C_2$，$Z_2=R_2+\dfrac{1}{C_2s}=\dfrac{R_2C_2s}{C_2s}+\dfrac{1}{C_2s}=\dfrac{R_2C_2s+1}{C_2s}$。

代进公式：$\dfrac{E}{E_i}=-\dfrac{Z_2}{Z_1}=-\dfrac{R_2C_2s+1}{C_2s}\cdot\dfrac{1}{R_1}=-\dfrac{R_2C_2s+1}{R_1C_2s}$。

> [!success] 考场答案 (i)
> - **Ideal op-amp**: **no current enters its inputs**.
> - The inverting (−) input is a **virtual earth (0 V)**, because the non-inverting (+) input is grounded and the two inputs are at the same voltage.
> - **Impedances**: $Z_1=R_1$ and $Z_2=R_2+\dfrac{1}{C_2s}=\dfrac{R_2C_2s+1}{C_2s}$.
> - The **same current** flows through $Z_1$ and $Z_2$: $\dfrac{E_i(s)-0}{Z_1}=\dfrac{0-E(s)}{Z_2}$.
> - $\boxed{\dfrac{E(s)}{E_i(s)}=-\dfrac{Z_2}{Z_1}=-\dfrac{R_2C_2s+1}{R_1C_2s}}$

> (ii) Figure Q2a is now expanded as shown in Figure Q2b.
> Obtain the transfer function for the new circuit.
> Assume both op-amps are ideal and the overall input/output voltages of the system are $e_i$ and $e_o$. [4]

卷面上的 Figure Q2b：
![[真题 2023 卷 Figure Q2b.png]]

**(ii) 两级合起来**

(ii) 要**接上第二级以后的传递函数**：第二级还是反相接法，求出它，和 (i) 相乘；为什么能直接相乘，答案要说一句（理想运放输出阻抗为零）。
![[答案 B 2023 卷 Q2b 两级.png]]
第二级也是反相接法：输入 $e$ 经 $R_3$ 接反相端，输出 $e_o$ 经 $R_4$ 接回，同相端接地。
套反相接法的公式 $\dfrac{V_o}{V_i}=-\dfrac{Z_f}{Z_i}$，$Z_i=R_3$，$Z_f=R_4$，$\dfrac{E_o}{E}=-\dfrac{R_4}{R_3}$。

两级首尾相接，总的传递函数是两级相乘：
$$
\frac{E_o}{E_i}=\frac{E_o}{E}\cdot\frac{E}{E_i}=\left(-\frac{R_4}{R_3}\right)\left(-\frac{R_2C_2s+1}{R_1C_2s}\right)=\frac{R_4(R_2C_2s+1)}{R_1R_3C_2s}
$$
两个负号相乘抵消。
能直接相乘，是因为理想运放的**输出阻抗**（output impedance，从输出端看进运放里面的内阻）为零：第二级从第一级输出端取的电流由运放供给，不经过 $Z_1$、$Z_2$，第一级的输出 $E$ 不变（叫不受负载影响，no loading）。

结果拆成两项，看出这个电路是什么（答案最后一行写上）：
$$
\frac{R_4(R_2C_2s+1)}{R_1R_3C_2s}=\frac{R_2R_4}{R_1R_3}+\frac{R_4}{R_1R_3C_2}\cdot\frac{1}{s}
$$
- 第一项是常数：输出是常数乘输入，叫**比例作用**（proportional）。
- 第二项是常数乘 $\dfrac{1}{s}$：乘 $s$ 是求导（B1），除以 $s$ 就是积分，输出是常数乘输入的积分，叫**积分作用**（integral）。

比例加积分，叫 **PI 控制器**（proportional-integral controller）。

> [!success] 考场答案 (ii)
> - **Second stage** (inverting amplifier): $\dfrac{E_o(s)}{E(s)}=-\dfrac{R_4}{R_3}$.
> - An ideal op-amp has **zero output impedance**, so the second stage does not load the first one and the **two transfer functions multiply**: $\dfrac{E_o}{E_i}=\dfrac{E_o}{E}\cdot\dfrac{E}{E_i}$.
> - $\boxed{\dfrac{E_o(s)}{E_i(s)}=\dfrac{R_4\,(R_2C_2s+1)}{R_1R_3C_2s}}$ (the two minus signs cancel).
> - It can be written as $\dfrac{R_2R_4}{R_1R_3}+\dfrac{R_4}{R_1R_3C_2}\cdot\dfrac{1}{s}$, i.e. a **proportional-plus-integral (PI) controller**.

> (iii) Obtain the time response of the system to a unit impulse input.
> Take $R_1$ = $R_4$ = 1 Ω; $R_2$ = $R_3$ = 2 Ω and $C_2$ = 1 F. [5]

**(iii) 单位冲激响应**

(iii) 要**单位冲激输入下的时间响应**（time response），也就是输出随时间怎样变：代数 → 乘输入的变换 → 查表变回时间。

几个常见信号和它们的变换，(iii)、(iv) 和后面的 Tutorial B Q1、B5 都要用：

| 时间里的信号 | 是什么 | 变换 |
| --- | --- | --- |
| $\delta(t)$ | **单位冲激**（unit impulse）：时间极短、面积（对时间的积分）是 1 的一个脉冲 | $1$ |
| $u(t)$ | **单位阶跃**（unit step）：$t<0$ 时是 0，$t>0$ 时是 1 | $\dfrac{1}{s}$ |
| $t$ | **单位斜坡**（unit ramp）：从 0 起每秒升 1 | $\dfrac{1}{s^{2}}$ |
| $\dfrac{t^{2}}{2}$ | 斜坡再积分一次 | $\dfrac{1}{s^{3}}$ |
| $e^{-at}$ | 按指数衰减（$a>0$） | $\dfrac{1}{s+a}$ |

阶跃、斜坡、$\dfrac{t^{2}}{2}$ 一行比一行多积分一次，变换就多除一个 $s$（除以 $s$ 就是积分）。
这里的 $u(t)$ 是单位阶跃，不是 B1 的外力 $u$；$e^{-at}$ 里的 $e$ 是自然常数，不是电压 $e$。

> [!example]- 这几个变换由定义算出来
> 定义 $Y(s)=\int_0^\infty y(t)\,e^{-st}\,\mathrm{d}t$（B1）：
> - 冲激只在 $t=0$ 那一瞬间不为零，那一瞬间 $e^{-st}=1$，积分等于冲激的面积 1。
> - 阶跃：$\displaystyle\int_0^\infty e^{-st}\,\mathrm{d}t=\Bigl[-\frac{e^{-st}}{s}\Bigr]_0^\infty=\frac{1}{s}$（$s$ 的实部大于 0 时，$t\to\infty$ 那一端趋于 0）。
> - 指数：$\displaystyle\int_0^\infty e^{-(s+a)t}\,\mathrm{d}t=\frac{1}{s+a}$，和阶跃那个积分一样，只是 $s$ 换成了 $s+a$。

1. 代入数值（$R_4=1$，$R_2C_2=2\times1$，$R_1=1$，$R_3=2$，$C_2=1$）：$\dfrac{R_4(R_2C_2s+1)}{R_1R_3C_2s}=\dfrac{1\times(2s+1)}{1\times2\times1\times s}=\dfrac{2s+1}{2s}=\dfrac{2s}{2s}+\dfrac{1}{2s}=1+\dfrac{0.5}{s}$。
2. 单位冲激的变换是 1，输出的变换 = 传递函数 × 1，就是传递函数自己：$E_o(s)=1+\dfrac{0.5}{s}$。
3. 逐项变回时间：常数 1 对应冲激 $\delta(t)$；$\dfrac{0.5}{s}$ 对应 $0.5\,u(t)$，从 $t=0$ 起一直是 0.5。
	答案里要写出 $\delta(t)$：变换以后的常数 1，变回时间是一个冲激。

画出来是这样，左边是输入，右边是输出：
![[答案 B 2023 卷 Q2b 冲激响应.png]]
$t=0$ 时那支箭头是冲激 $\delta(t)$：比例作用把输入的冲激按 1 倍照搬到输出。
以后停在 0.5 V，是积分作用：输入冲激的面积是 1，积分以后从 $t=0$ 起一直是 1，乘 0.5 就是 0.5 V。

> [!success] 考场答案 (iii)
> - **Substitute the values**: $\dfrac{E_o(s)}{E_i(s)}=\dfrac{1\times(2s+1)}{1\times2\times1\times s}=\dfrac{2s+1}{2s}=1+\dfrac{0.5}{s}$.
> - **Unit impulse input**: $E_i(s)=1$, so $E_o(s)=1+\dfrac{0.5}{s}$.
> - **Inverse Laplace transform**, term by term: $1\to\delta(t)$ and $\dfrac{0.5}{s}\to0.5\,u(t)$, where $u(t)$ is the unit step.
> - $\boxed{e_o(t)=\delta(t)+0.5\,u(t)}$
> - **Meaning**: an impulse at $t=0$, followed by a **constant 0.5 V** for $t>0$, because the **integral term holds** its value after the impulse has gone.

> (iv) What conclusions can you make regarding the system's output for a unit ramp input, if you eliminate capacitor $C_2$ in part (iii). [3]

**(iv) 去掉 $C_2$，输入单位斜坡**

(iv) 问去掉 $C_2$ 以后、**输入单位斜坡时的输出**有什么**结论**（conclusions），要答：新传递函数、斜坡输入下的输出、它说明了什么（积分作用没了）。
![[答案 B 2023 卷 Q2b 去掉 C2.png]]
去掉 $C_2$，按"换成一根导线"理解（图里红色那段），反馈支路只剩 $R_2$；答案第一行写明这个理解。
	如果理解成断开，第一级就没有反馈了：两个输入端的电压差被放大无穷倍，输出马上达到电源电压，题目就没有意义。

套反相接法的公式 $-\dfrac{Z_f}{Z_i}$：第一级 $\dfrac{E}{E_i}=-\dfrac{R_2}{R_1}$；第二级不变，$-\dfrac{R_4}{R_3}$。
相乘：$\dfrac{R_2R_4}{R_1R_3}=\dfrac{2\times1}{1\times2}=1$（$R_1=R_4=1$ Ω，$R_2=R_3=2$ Ω，(iii) 给的数值）。
单位斜坡的变换是 $\dfrac{1}{s^{2}}$，输出的变换也是 $\dfrac{1}{s^{2}}$：输出和输入一模一样，也是单位斜坡，$e_o=t$。

再和有 $C_2$ 时比一句，说明 $C_2$ 起什么作用。
有 $C_2$ 时传递函数是 $1+\dfrac{0.5}{s}$，输出的变换是 $\dfrac{1}{s^{2}}+\dfrac{0.5}{s^{3}}$，查表变回是 $t+0.25t^{2}$，越来越快地离开输入：
![[答案 B 2023 卷 Q2b 斜坡响应.png|520]]
橙线是去掉 $C_2$ 的 $t$，蓝线是有 $C_2$ 的 $t+0.25t^{2}$。
结论：去掉电容，积分作用就没有了，只剩比例，输出照样跟着输入。

> [!success] 考场答案 (iv)
> - **Eliminating $C_2$** is taken as replacing it by a wire (short circuit), so $Z_2=R_2$.
> 	The circuit becomes a **pure gain**: $\dfrac{E_o(s)}{E_i(s)}=\dfrac{R_2R_4}{R_1R_3}=\dfrac{2\times1}{1\times2}=1$.
> - **Unit ramp input**: $E_i(s)=\dfrac{1}{s^{2}}$, so $E_o(s)=\dfrac{1}{s^{2}}$ and $\boxed{e_o(t)=t}$.
> - **Conclusion**: the output is **also a unit ramp, identical to the input**; there is **no integral action**, only proportional gain.
> - With $C_2$ the output would be $t+0.25t^{2}$, **growing quadratically** away from the input; removing $C_2$ removes the integral action.

> (v) Evalaute how well the circuit shown in Figure Q2b performs in terms of temperature compensation when it operates over a range of temperatures. [2]

**(v) 温度补偿**

(v) 要**评价**（evaluate）电路在一段温度范围里的**温度补偿**做得怎样：好、坏都写，最后一句总评。
**温度补偿**（temperature compensation）是说温度变了，电路的性能基本不变。
温度一变，电阻和电容的数值都会漂移，所以逐项看 (ii) 的传递函数 $\dfrac{R_4(R_2C_2s+1)}{R_1R_3C_2s}=\dfrac{R_2R_4}{R_1R_3}+\dfrac{R_4}{R_1R_3C_2}\cdot\dfrac{1}{s}$ 受不受影响：
![[B-II 温度与电阻之比.png]]
图里蓝色的 $R_1$、$R_2$ 是一对，紫色的 $R_3$、$R_4$ 是一对，红色是 $C_2$。
- 比例系数（比例那一项的系数，也叫比例增益）$\dfrac{R_2R_4}{R_1R_3}=\dfrac{R_2}{R_1}\cdot\dfrac{R_4}{R_3}$，只有两对电阻各自的比。
	同样材料的两个电阻，升温以后变大同样的倍数 $\alpha$，一除就抵消：$\dfrac{\alpha R_2}{\alpha R_1}=\dfrac{R_2}{R_1}$。
	这是好的一面。
- 积分系数（积分那一项的系数，也叫积分增益）$\dfrac{R_4}{R_1R_3C_2}=\dfrac{R_4}{R_3}\cdot\dfrac{1}{R_1C_2}$：$\dfrac{R_4}{R_3}$ 是一对电阻的比，抵消；剩下的 $R_1C_2$ 是电阻乘电容。
	电阻和电容是不同的元件，升温时变化的倍数不同：电阻变 $\alpha$ 倍，电容变 $\beta$ 倍，乘积 $R_1C_2$ 变 $\alpha\beta$ 倍。
	没有一个同样变化的量来除掉它，所以积分系数会随温度漂移。
	这是差的一面。
- 零点（分子等于零的 $s$）$s=-\dfrac{1}{R_2C_2}$，里面也是乘积 $R_2C_2$，同样随温度漂移。

总评：只做到一部分温度补偿；改进是用温度系数相同的配对电阻，电容也选随温度变化小的。

**要记住**：反相接法 $-\dfrac{Z_f}{Z_i}$，几级首尾相接就相乘；温度补偿看系数是"同类元件之比"（抵消）还是"电阻乘电容"（漂移）。

> [!success] 考场答案 (v)
> - **Good for the gain**: the proportional gain $\dfrac{R_2}{R_1}\cdot\dfrac{R_4}{R_3}$ contains only **resistor ratios**; if the resistors have the **same temperature coefficient**, their changes **cancel**.
> - **Poor for the terms with $C_2$**: the integral gain $\dfrac{R_4}{R_3}\cdot\dfrac{1}{R_1C_2}$ and the zero $s=-\dfrac{1}{R_2C_2}$ depend on an **$RC$ product**, not a ratio, so they **drift with temperature**.
> - **Overall**: the circuit is only **partly temperature-compensated**; matched, low-drift resistors and a low-drift capacitor would improve it.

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

五问一条线：(i) 理想运放的**两条特性** → (ii) **五个电流**的表达式 → (iii) B 点的电流相等，得 **$e_A$** → (iv) A 点的电流相等，代入 $e_A$，得**传递函数** → (v) **代入数值**。
(ii) 五个电流每个写一行；题目给出 A 点的电压 $e_A$，是提示列 A、B 两点的电流方程。
不能直接套反相接法的 $-\dfrac{Z_f}{Z_i}$：输入电流到 A 点就分成三路（经 $C_1$ 到地、经 $R_3$ 到输出、经 $R_2$ 到反相端），流过输入支路的电流不再全部流过反馈支路。

几条支路接在一起的点叫**节点**（node），要列电流方程的是图里标了字母的 A、B 两个（输出端、地不用列）。
**节点法**（node analysis）只用两句话：
- 流进一个节点的电流，等于流出这个节点的电流，这是**基尔霍夫电流定律**（Kirchhoff's current law，KCL）。
- 一条支路的电流，等于（箭尾的电压 − 箭头的电压）÷ 阻抗，电压都从地（0 V）量起。
	电容那一条也可以不用阻抗，直接用 $i=C\dfrac{\mathrm{d}v}{\mathrm{d}t}$，$v$ 是电容两端的电压差（箭尾那一端减箭头那一端）。
	变换以后两种写法一样：零初始条件下（电容一开始没有电压），$i=C\dfrac{\mathrm{d}v}{\mathrm{d}t}$ 变换成 $I=Cs\,V$；$V$ 除以电容的阻抗 $\dfrac{1}{Cs}$，也是 $V\div\dfrac{1}{Cs}=Cs\,V$。

![[答案 B Tutorial B Q1 两个节点.png]]
橙色是节点 A 的四个电流，$i_1$ 流进，$i_2$、$i_3$、$i_4$ 流出。
蓝色是节点 B，$i_4$ 流进，$i_5$ 流出；B 上还有一条路通进运放的反相端，那一路电流是零（输入端不取电流），所以只有这两个。

**(i)** 写理想运放的两条规则（题目叫 characteristics，特性）：
- 输入端的阻抗无穷大（infinite input impedance），所以输入端不取电流。
- 放大倍数无穷大，接成负反馈时两个输入端电压相等；这个电路里 $C_2$ 从输出接回反相端，就是负反馈。同相端接地，所以反相端 B 点的电压 $e_B=0$。
	这个放大倍数英文叫 open-loop gain（开环增益），是运放不接反馈时自己的放大倍数，和整个电路的增益（输出除以输入）不同。

**(ii)** 五个电流逐条套"箭尾减箭头，再除以阻抗"，节点 B 是虚地，$e_B=0$。
变换以后的量用大写（变换以后的式子叫写在 $s$ 域，s-domain）：$E_A$、$E_o$、$I_3$、$I_5$ 是 $e_A$、$e_o$、$i_3$、$i_5$ 的变换，下面变换时都取零初始条件。
- $i_1$：从输入经 $R_1$ 流到 A，$i_1=\dfrac{e_i-e_A}{R_1}$。
- $i_2$：从 A 经 $R_3$ 流到输出，$i_2=\dfrac{e_A-e_o}{R_3}$。
- $i_3$：从 A 经 $C_1$ 流到地，电容两端的电压是 $e_A-0$，$i_3=C_1\dfrac{\mathrm{d}e_A}{\mathrm{d}t}$，变换后 $I_3=C_1s\,E_A$。
- $i_4$：从 A 经 $R_2$ 流到 B，$i_4=\dfrac{e_A-e_B}{R_2}=\dfrac{e_A}{R_2}$。
- $i_5$：从 B 经 $C_2$ 流到输出，电容两端的电压是 $e_B-e_o=-e_o$，$i_5=C_2\dfrac{\mathrm{d}(e_B-e_o)}{\mathrm{d}t}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$，变换后 $I_5=-C_2s\,E_o$。

$i_5$ 的箭尾是 0 V，箭头是 $e_o$，所以带负号。

**(iii)** 节点 B 上，$i_4$ 流进、$i_5$ 流出，两个相等，$i_4=i_5$：$\dfrac{e_A}{R_2}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$，两边乘 $R_2$：$e_A=-R_2C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$，变换后 $E_A=-R_2C_2s\,E_o$。

**(iv)** 节点 A 上，$i_1$ 流进，$i_2$、$i_3$、$i_4$ 流出，$i_1=i_2+i_3+i_4$。
零初始条件下变换（大写 $E_i$ 是 $e_i$ 的变换）：
$$
\frac{E_i-E_A}{R_1}=\frac{E_A-E_o}{R_3}+C_1s\,E_A+\frac{E_A}{R_2}
$$
两个分数拆开：$\dfrac{E_i}{R_1}-\dfrac{E_A}{R_1}=\dfrac{E_A}{R_3}-\dfrac{E_o}{R_3}+C_1s\,E_A+\dfrac{E_A}{R_2}$。
把 $-\dfrac{E_A}{R_1}$ 移到右边：$\dfrac{E_i}{R_1}=\dfrac{E_A}{R_3}-\dfrac{E_o}{R_3}+C_1s\,E_A+\dfrac{E_A}{R_2}+\dfrac{E_A}{R_1}$。
含 $E_A$ 的四项合在一起，含 $E_o$ 的单独写：$\dfrac{E_i}{R_1}=\left(C_1s+\dfrac{1}{R_1}+\dfrac{1}{R_2}+\dfrac{1}{R_3}\right)E_A-\dfrac{E_o}{R_3}$。
代入 (iii) 的 $E_A=-R_2C_2s\,E_o$：
$$
\frac{E_i}{R_1}=\left(C_1s+\frac{1}{R_1}+\frac{1}{R_2}+\frac{1}{R_3}\right)(-R_2C_2s)\,E_o-\frac{E_o}{R_3}
$$
括号乘开：$C_1s\times R_2C_2s=R_2C_1C_2s^{2}$，其余三项乘 $R_2C_2s$；再把 $-E_o$ 提到外面，只剩输入和输出：
$$
\frac{E_i}{R_1}=-\left[R_2C_1C_2s^{2}+R_2C_2\left(\frac{1}{R_1}+\frac{1}{R_2}+\frac{1}{R_3}\right)s+\frac{1}{R_3}\right]E_o
$$
两边乘 $R_1R_3$，去掉分母里的电阻：
- 左边：$R_1R_3\cdot\dfrac{E_i}{R_1}=R_3E_i$，$R_1$ 约去。
- $s^{2}$ 项：$R_1R_3\cdot R_2C_1C_2=R_1R_2R_3C_1C_2$。
- $s$ 项：$R_1R_3\cdot R_2C_2=R_1R_2R_3C_2$，再分别乘括号里的 $\dfrac{1}{R_1}$、$\dfrac{1}{R_2}$、$\dfrac{1}{R_3}$，得 $C_2R_2R_3+C_2R_1R_3+C_2R_1R_2$。
	按下标排成 $C_2(R_1R_2+R_1R_3+R_2R_3)$。
- 常数项：$R_1R_3\cdot\dfrac{1}{R_3}=R_1$。

$$
R_3E_i=-\left[R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1\right]E_o
$$
两边除以 $E_i$ 和方括号里的式子：
$$
\frac{E_o}{E_i}=-\frac{R_3}{R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1}
$$

**(v)** 代入 $R_1=R_2=10^{5}$ Ω，$R_3=10^{6}$ Ω，$C_1=10^{-5}$ F，$C_2=5\times10^{-6}$ F：
- $s^{2}$ 的系数：$10^{5}\times10^{5}\times10^{6}\times10^{-5}\times5\times10^{-6}=5\times10^{5+5+6-5-6}=5\times10^{5}$。
- $s$ 的系数：$R_1R_2+R_1R_3+R_2R_3=10^{10}+10^{11}+10^{11}=2.1\times10^{11}$，乘 $C_2$ 得 $2.1\times10^{11}\times5\times10^{-6}=10.5\times10^{5}=1.05\times10^{6}$。
- 常数项 $R_1=10^{5}$，分子 $R_3=10^{6}$。

代入后是 $-\dfrac{10^{6}}{5\times10^{5}s^{2}+1.05\times10^{6}s+10^{5}}$。
分子、分母同除以 $5\times10^{5}$，让 $s^{2}$ 的系数变成 1：$10^{6}\div(5\times10^{5})=2$，$1.05\times10^{6}\div(5\times10^{5})=2.1$，$10^{5}\div(5\times10^{5})=0.2$，得 $-\dfrac{2}{s^{2}+2.1s+0.2}$。
分母再写成乘积，下面 Tutorial B Q1(b)(c) 要用到它的两个根。
用求根公式：$2.1^{2}-4\times0.2=4.41-0.8=3.61$，$\sqrt{3.61}=1.9$，根是 $\dfrac{-2.1\pm1.9}{2}$，即 $-0.1$ 和 $-2$，所以分母是 $(s+0.1)(s+2)$。

**要记住**：输入电流在节点上分了岔，就不能套 $-\dfrac{Z_f}{Z_i}$，改用节点法：每个节点"流进 = 流出"，电流 =（箭尾电压 − 箭头电压）÷ 阻抗；先用离运放近的节点 B 解出中间电压，再代进节点 A。

> [!success] 考场答案
> (i) 理想运放的两条特性：
> - **Infinite open-loop gain**: with negative feedback the two inputs are at the **same voltage**, so here $e_B=0$ (**virtual earth**).
> - **Infinite input impedance**: **no current flows into the inputs**, so all of $i_4$ continues as $i_5$.
>
> (ii) 五个电流：
> - Each current equals (**voltage at the tail of the arrow − voltage at its head**) divided by the **impedance** (in the $s$-domain); here $e_B=0$.
> - $i_1=\dfrac{e_i-e_A}{R_1}$
> - $i_2=\dfrac{e_A-e_o}{R_3}$
> - $i_3=C_1\dfrac{\mathrm{d}e_A}{\mathrm{d}t}$, in the $s$-domain $I_3=C_1s\,E_A$
> - $i_4=\dfrac{e_A-e_B}{R_2}=\dfrac{e_A}{R_2}$
> - $i_5=C_2\dfrac{\mathrm{d}(e_B-e_o)}{\mathrm{d}t}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$, in the $s$-domain $I_5=-C_2s\,E_o$
>
> (iii) 用输出表示 $e_A$：
> - At **node B**, $i_4=i_5$: $\dfrac{e_A}{R_2}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$, so $\boxed{e_A=-R_2C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}}$, i.e. $E_A(s)=-R_2C_2s\,E_o(s)$.
>
> (iv) 传递函数：
> - **Kirchhoff's current law at node A**, $i_1=i_2+i_3+i_4$, with **zero initial conditions**:
> 	$\dfrac{E_i-E_A}{R_1}=\dfrac{E_A-E_o}{R_3}+C_1s\,E_A+\dfrac{E_A}{R_2}$.
> - Collect the terms in $E_A$: $\dfrac{E_i}{R_1}=\left(C_1s+\dfrac{1}{R_1}+\dfrac{1}{R_2}+\dfrac{1}{R_3}\right)E_A-\dfrac{E_o}{R_3}$.
> - **Substitute** $E_A=-R_2C_2s\,E_o$:
> 	$\dfrac{E_i}{R_1}=-\left[R_2C_1C_2s^{2}+R_2C_2\left(\dfrac{1}{R_1}+\dfrac{1}{R_2}+\dfrac{1}{R_3}\right)s+\dfrac{1}{R_3}\right]E_o$.
> - Multiply both sides by $R_1R_3$:
> 	$R_3E_i=-\left[R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1\right]E_o$.
> - $\boxed{\dfrac{E_o(s)}{E_i(s)}=-\dfrac{R_3}{R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1}}$
>
> (v) 代入数值：
> - $R_1R_2R_3C_1C_2=10^{5}\times10^{5}\times10^{6}\times10^{-5}\times5\times10^{-6}=5\times10^{5}$.
> - $C_2(R_1R_2+R_1R_3+R_2R_3)=5\times10^{-6}\times(10^{10}+10^{11}+10^{11})=1.05\times10^{6}$.
> - $\dfrac{E_o(s)}{E_i(s)}=-\dfrac{10^{6}}{5\times10^{5}s^{2}+1.05\times10^{6}s+10^{5}}$; divide by $5\times10^{5}$:
> 	$\boxed{\dfrac{E_o(s)}{E_i(s)}=-\dfrac{2}{s^{2}+2.1s+0.2}=-\dfrac{2}{(s+0.1)(s+2)}}$.

### Tutorial B Q1(b)(c)：实现时要考虑什么，电容是不是越大越好

> (b) What practical considerations should be taken into account if you were to implement the circuit described in part (a)? [3]
> (c) An engineer states:
> "Increasing capacitor values always improves system performance because it filters out more noise."
> Critically evaluate this statement using engineering reasoning. [2]

这一题的电路就是 (a) 的电路，数值是 $R_1=R_2=100$ kΩ、$R_3=1$ MΩ、$C_1=10$ μF、$C_2=5$ μF：
![[答案 B Tutorial B Q1 两个节点.png|520]]
(a)(v) 求出 $\dfrac{E_o}{E_i}=-\dfrac{2}{s^{2}+2.1s+0.2}=-\dfrac{2}{(s+0.1)(s+2)}$，极点（分母等于零的 $s$）是 $-0.1$ 和 $-2$。

**(b)** 问**实际做这个电路时要考虑什么**（practical considerations）：写三条，每条联系这个电路的数值：元件不准、运放不理想、输出饱和。
- **元件的误差和温漂。** 5 μF、10 μF 这么大的电容，常用电解电容（electrolytic capacitor）：标称值可能差 ±20 %，随温度变，还分正负极；极点由电阻乘电容决定，电容不准，极点就偏离 $-0.1$、$-2$。
	对策：用误差小的电阻和不分正负极、温漂小的薄膜电容（film capacitor）。
- **运放不理想，而电阻很大。** 实际的运放输入端有一点点电流流进去，叫偏置电流（input bias current，$I_b$），流过 MΩ 级的电阻，在输出端造成约 $I_b\times2.1$ MΩ 的误差（$2.1$ MΩ $=R_2+R_3+\dfrac{R_2R_3}{R_1}$；$I_b=100$ nA 时约 0.21 V）。
	两个输入端之间也差一点电压，叫失调电压（offset voltage，$V_{os}$），被放大约 $1+\dfrac{R_3}{R_1}=11$ 倍。
- **输出饱和。** $s=0$ 时的增益（直流增益，DC gain）是 $-\dfrac{2}{0.2}=-10$：输入超过电源电压的十分之一，输出就碰到电源电压，不能再变大。

> [!example]- 偏置电流、失调电压造成的输出误差怎样算
> 只看直流（各处不变），电容相当于断开；输入接地，$e_i=0$。
> - 偏置电流：节点 B 上 $C_2$ 断开，流进运放的 $I_b$ 只能由 $R_2$ 供给，$\dfrac{e_A-0}{R_2}=I_b$，$e_A=I_bR_2$。
> 	节点 A：$-\dfrac{e_A}{R_1}=\dfrac{e_A-e_o}{R_3}+I_b$，解出 $e_o=I_b\left(R_2+R_3+\dfrac{R_2R_3}{R_1}\right)=I_b\times(0.1+1+1)$ MΩ $=I_b\times2.1$ MΩ。
> - 失调电压（不计偏置电流）：反相端的电压是 $V_{os}$，$R_2$ 上没有电流，$e_A=V_{os}$；节点 A 只剩 $-\dfrac{V_{os}}{R_1}=\dfrac{V_{os}-e_o}{R_3}$，得 $e_o=V_{os}\left(1+\dfrac{R_3}{R_1}\right)=11V_{os}$。

**(c)** 要 **critically evaluate** 工程师那句话（电容越大越好，因为滤掉更多噪声）：先说对的一半，再说错的一半，最后下结论。
- **对的一半**：这个电路是低通（low-pass）：变化慢的输入照样通过，变化快的被削弱；能通过的最快变化由离 0 最近的极点决定（截止频率，cut-off frequency）。
	电容变大，极点向 0 靠近（两个电容都加倍，极点从 $-0.1$、$-2$ 移到 $-0.05$、$-1$），截止频率降低，确实滤掉更多高频噪声。
- **错的一半**：极点越靠近 0，响应衰减越慢：极点 $-a$ 在响应里对应一项 $e^{-at}$（B3 的变换表 $\dfrac{1}{s+a}\to e^{-at}$），$e^{-0.1t}$ 降到 37 %（$e^{-1}\approx0.37$）要 10 s，$e^{-0.05t}$ 要 20 s。
	能通过的频率范围（到截止频率为止）叫带宽（bandwidth），它变窄，响应就变慢。
	这个电路放进闭环（输出送回去和设定值比较的回路）里，输出更晚跟上，叫相位落后（phase lag），离不稳定更近（稳定裕度，stability margin，变小），容易振荡。
- **结论**：不是越大越好，要在滤噪声和速度之间折中，截止频率选在有用信号的最高频率之上一点。

> [!example]- 两个电容加倍，极点怎样变
> (a)(iv) 带字母的分母 $R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1$：$s^{2}$ 的系数里有 $C_1C_2$，乘 4；$s$ 的系数里只有 $C_2$，乘 2；常数项不变。
> 所以 $s^{2}+2.1s+0.2$ 变成 $4s^{2}+4.2s+0.2=4(s+0.05)(s+1)$，极点移到 $-0.05$ 和 $-1$。

**要记住**：实现问题按"元件不准、运放不理想、输出饱和"三条写；"电容越大越好"这类说法，先认对的一面（滤噪），再指出代价（变慢、相位落后、裕度变小）。

> [!success] 考场答案
> (b)
> - **Component tolerance and temperature drift**: the poles are set by $RC$ products, and 5–10 μF capacitors are often electrolytic (about ±20 %, polarised, leaky), so the real poles **move away from the design values** $-0.1$ and $-2$; use close-tolerance resistors and non-polarised film capacitors.
> - **Non-ideal op-amp**: the **input bias current** through resistors as large as 1 MΩ gives a DC output error (about $2.1\ \text{M}\Omega$ × bias current), and the **offset voltage** is amplified by about $1+R_3/R_1=11$.
> - **Output saturation**: the DC gain is $-10$, so the input must stay below about **one tenth of the supply voltage**.
>
> (c)
> - **Partly true**: larger capacitors **lower the cut-off frequency**, so more high-frequency noise is removed.
> - **Not always better**: the poles move towards the origin (doubling both capacitors moves them from $-0.1$, $-2$ to $-0.05$, $-1$), so the **bandwidth falls and the response is slower**; in a feedback loop the **extra phase lag** reduces the stability margin and makes oscillation more likely.
> - **Conclusion**: a **trade-off between noise rejection and speed**; choose the cut-off just above the highest frequency of the wanted signal.

> 讲义里的详细版：[[B-II 电路与机电系统的数学模型#3.2 反相接法|反相接法]]、[[B-II 电路与机电系统的数学模型#3.4 用运放搭 PID 控制器|用运放搭 PID 控制器]]、[[B-II 电路与机电系统的数学模型#3.5 PID 电路去掉一个电容|去掉一个电容]]、[[B-II 电路与机电系统的数学模型#3.6 温度变了会怎样|温度变了会怎样]]、[[B-II 电路与机电系统的数学模型#2.1 每个节点一条电流方程|节点法]]。

## B4 线性化

2025 卷考过 1 问，5 分：解释线性化的含义，列出步骤。

### 用切线代替曲线

求传递函数靠两件事：一项一项地做拉普拉斯变换（求导换成乘 $s$），再把输出的变换提出来、除以输入的变换（B1）。
方程的每一项都是"常数系数 × 变量（或它的导数）"时才做得到：这样的每一项变换以后是"系数 × $s$ 的几次方 × 变量的变换"，才能把变量的变换提出来。
	系数要是不随时间变的常数；等号右边单独的常数，例如 2025 卷 Q2(a)(vi) 的外力 1 N，当作一个不变的输入，不影响这一条。
这样的方程是**线性**（linear）、**时不变**（time-invariant）的：每一项是系数乘变量，是线性；系数不随时间变，是时不变（题目 A 的 A2）；传递函数只对这样的方程成立。
有 $y^{2}$、$\ln i$、$\sin\theta$ 这样的项时就不行（$i$ 是电流，$\theta$ 是角度，例如单摆的摆角）。
	这些项是变量乘变量，或者变量放在函数里面，变换以后不是某个变换的倍数，提不出来，就求不出传递函数。
这样的方程叫**非线性**的。
真实的元件大多是非线性的：例如弹簧拉得太长时，力不再和伸长成正比，力对伸长画出来是一条弯的曲线。

好在系统工作时，输入、输出一般只在某个数值附近小幅变化，对应到那条曲线上，只在一个点附近活动。
把这条曲线在这个点附近的一小段放大看，几乎就是直线：
![[B-III 放大镜.png]]
图里黑线是曲线 $f(x)$（横轴是输入 $x$，纵轴是输出 $f(x)$），A 是那个点，蓝线是曲线在 A 点的切线。
	这里的 $f$、$x$ 是一般的函数和输入，不是 B1 的力和位移。
三格是同一条曲线，每一格把上一格的方框放大；放大到 25 倍，黑色的曲线和蓝色的切线已经分不开。

所以让非线性方程也能求传递函数的办法是：用**切线**代替曲线，这叫**线性化**（linearisation）。
![[B-III 切线与偏差坐标.png]]
图里横轴 input 是输入 $x$，纵轴 output 是输出 $f(x)$；蓝线 tangent 是切线，红色 error 是切线和曲线之差。
从 A 出发的两根蓝色坐标轴 $\delta x$、$\delta f$，是以 A 为原点的偏差坐标，量的是离 A 差多少。
- 系统平时工作时、各个量都不变的那一点叫**工作点**（operating point），图中的 A，横坐标是 $x_0$。
- 以后只看离工作点差多少：输入差 $\delta x=x-x_0$，输出差 $\delta f=f(x)-f(x_0)$，叫**小偏差**（small deviations）。
	这里的 $\delta$ 读作"偏差"，和 B1 弹簧的静伸长 $\delta$、B3 的冲激 $\delta(t)$ 都不是一回事。
- 切线的斜率是 $f$ 对 $x$ 的导数在 $x_0$ 处的值，$m=\left.\dfrac{\mathrm{d}f}{\mathrm{d}x}\right|_{x=x_0}$（这里的 $m$ 是斜率，不是质量）。
	沿切线走 $\delta x$，升高 $m\,\delta x$；曲线升高 $\delta f$，两者只差那段红色的误差。
	所以 $\delta f\approx m\,\delta x$，成了"系数 × 变量"的样子。

红色的误差离工作点越远越大，所以线性化只在偏差小的时候才准。

### 2025 卷 Q2(b)：线性化的含义与步骤（5 分）

> (b) Explain what is meant by linearisation of a non-linear system, summarising the steps, which need to be taken to linearise a nonlinear system. [5]

题目要两样：线性化的**含义**（what is meant by）和**步骤**（summarising the steps）。

**含义**写一句完整的话：在工作点附近、偏差很小时，用切线代替曲线，得到一个线性模型（模型就是描述系统的方程或传递函数）。
"在工作点附近"（operating point）和"偏差小"（small deviations）说的是同一个前提（偏差就是离工作点差多少），两个短语都要出现。
再写式子 $\delta f\approx m\,\delta x$ 和 $m$ 的算法，旁边画一张切线代替曲线的小图（答案框里那张）。
最后写为什么要这样做：传递函数这类方法只能用在线性系统上。

**步骤**是把"切线代替曲线"放进求传递函数的流程，一共六步，按先后记：
1. 列出系统的非线性微分方程（含有 $\ln i$、$\sin\theta$ 这样弯的项）。
2. 输入取工作时的定值（例如输入是只在 0 附近小幅变化的小信号时，取 0），再令方程里所有对时间的导数为零，求工作点。
	没有偏差、系统停在工作点时，各量不随时间变（稳态，steady state），对时间的导数就是零；这时求出的一组值就是工作点，切线就画在这一点上。
3. 把每个变量写成工作点加小偏差，例如 $x=x_0+\delta x$。
4. 用切线换掉弯的那一项：斜率是这一项对它的变量求导、再代入工作点的值。
	所以要先有工作点，才能做这一步。
	把 $\delta f=f(x)-f(x_0)$ 代进 $\delta f\approx m\,\delta x$，得 $f(x)-f(x_0)\approx m\,\delta x$，移项得 $f(x)\approx f(x_0)+m\,\delta x$。
	这就是泰勒级数（Taylor series）展开到一次项（first-order term），英文答案用这个说法。
5. 做拉普拉斯变换（零初始条件）。
6. 整理成传递函数，输入、输出都是偏差量。

**要记住**：线性化 = 工作点附近、小偏差、切线代替曲线；步骤是"非线性方程 → 工作点（导数为零）→ 写成偏差 → 泰勒一次项 → 变换 → 传递函数"。

> [!success] 考场答案
> 先写含义，旁边画一张小图：
> ![[答案 B 线性化 切线.png|480]]
> - **Linearisation** is the **approximation of a nonlinear system by a linear model** that is valid for **small deviations about an operating point**: the nonlinear curve is **replaced by its tangent** at that point.
> - $\delta f=f(x)-f(x_0)\approx m\,\delta x$, where $m=\left.\dfrac{\mathrm{d}f}{\mathrm{d}x}\right|_{x=x_0}$ is the **slope at the operating point** and $\delta x=x-x_0$.
> - It is needed because **transfer functions** and the other linear methods apply only to **linear systems**.
>
> **Steps**:
> 1. Write the **nonlinear differential equation** of the system.
> 2. Find the **steady-state operating point**: hold the input at its operating value and set all derivatives to zero.
> 3. Introduce **small deviations** about the operating point: $x=x_0+\delta x$.
> 4. **Linearise** the nonlinear terms: Taylor series about $x_0$, keeping terms **up to first order**, $f(x)\approx f(x_0)+m\,\delta x$.
> 5. Take the **Laplace transform** of the linearised equation with zero initial conditions.
> 6. **Rearrange** to obtain the **transfer function**.

### 课件例题：含非线性电阻的电路

> Find the transfer function, $V_L(s)/V(s)$.
> Note, $v(t)$ is a small-signal source and nonlinear resistor $v-i$ relationship as $i_r=2e^{0.1v_r}$.

题目要**小信号下的传递函数** $V_L(s)/V(s)$，电路里有非线性电阻：按线性化的六步做（列方程 → 求工作点 → 写成小偏差 → 换成切线 → 变换 → 写传递函数）；电路图里的 20 V 电池定工作点，小信号 $v$ 是偏差。

按课件的电路重画如下，题目文字里没写的 1 H 电感和 20 V 电池都在电路图里：
![[答案 B 非线性电阻电路.png]]
左边：电感 1 H、非线性电阻 $r$、20 V 电池、小信号源 $v(t)$ 串成一圈，电流 $i(t)$ 顺时针流。
$v(t)$ 只在 0 附近小幅变化，叫小信号（small-signal）。
右边：电阻的电压 $v_r$ 随电流 $i$ 变化的曲线；红点是工作点，蓝线是切线，标出的 14.78 A、0.677 V/A 由下面第 2、4 步算出。

**第 1 步，列方程。**
图里的电流 $i$ 就是题目的 $i_r$：几个元件串在一个回路里，流过的是同一个电流。
电阻的关系是 $i=2e^{0.1v_r}$，反过来写成电压：两边除以 2 再取对数，$0.1v_r=\ln\dfrac{i}{2}$，$v_r=10\ln\dfrac{i}{2}$。
沿回路一圈用 KVL（B2：电源给的电压等于各元件的电压之和）。
	电源推电流从它的 + 端流出；看图上电池和信号源的正负极，两者都把电流往顺时针方向推，所以相加。
	另外两个元件是电感（电压 $L\dfrac{\mathrm{d}i}{\mathrm{d}t}$，B2）和电阻（电压 $v_r$）：
$$
v+20=L\frac{\mathrm{d}i}{\mathrm{d}t}+v_r,\qquad L=1\ \text{H}
$$

**第 2 步，求工作点。** 没有小信号，$v=0$；电流不变，$\dfrac{\mathrm{d}i}{\mathrm{d}t}=0$。
方程只剩 $20=v_r$，即 $v_r=20$ V；代进 $i=2e^{0.1v_r}$，电流是 $i_0=2e^{0.1\times20}=2e^{2}=2\times7.389=14.78$ A。

**第 3 步，写成小偏差。** $i=i_0+\delta i$。
$i_0$ 是常数，求导以后没有了，所以 $\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$。
	$v$ 的工作点是 0，它本身就是偏差；$v_r$ 下一步用切线换掉。

**第 4 步，换成切线。**
$v_r=10\ln\dfrac{i}{2}=10\ln i-10\ln2$，对 $i$ 求导是 $\dfrac{10}{i}$；在工作点上是 $\dfrac{10}{14.78}=0.677$ V/A。
按 $\delta f\approx m\,\delta x$，这里 $f$ 是 $v_r$，$x$ 是 $i$，$f(x_0)$ 是工作点的 $v_r=20$，所以 $\delta f=v_r-20$：$v_r-20\approx0.677\,\delta i$，即 $v_r\approx20+0.677\,\delta i$。
代回方程：$v+20=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}+20+0.677\,\delta i$，两边的 20 正好抵消，剩下 $v=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}+0.677\,\delta i$。

**第 5 步，变换。** 零初始条件下一项一项地变换，求导换成乘 $s$（B1）；$\delta I(s)$ 是 $\delta i$ 的变换，$V(s)$ 是 $v$ 的变换：$V(s)=s\,\delta I(s)+0.677\,\delta I(s)$，即 $(s+0.677)\,\delta I(s)=V(s)$。

**第 6 步，写传递函数。** 输出是电感的电压：$v_L=L\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$（$L=1$），变换是 $V_L(s)=s\,\delta I(s)$。
	工作点上电流不变，电感电压是 0，所以 $v_L$ 本身就是偏差，符合第 6 步"输入、输出都是偏差量"的要求。
把第 5 步的 $\delta I(s)=\dfrac{V(s)}{s+0.677}$ 代进去：$V_L(s)=\dfrac{s}{s+0.677}V(s)$，所以 $\dfrac{V_L(s)}{V(s)}=\dfrac{s}{s+0.677}$。
这个结果只在 $v$ 很小、电流在 14.78 A 附近时成立。

**要记住**：工作点令小信号为零、导数为零；切线的斜率是非线性关系对它的变量求导、代入工作点（这里 $\dfrac{\mathrm{d}v_r}{\mathrm{d}i}=\dfrac{10}{i_0}$）；代回方程以后，工作点上的常数（20 V）两边抵消，剩下的全是偏差量，再变换。

> [!success] 考场答案
> 1. **Nonlinear equation**: the loop current $i$ is the resistor current $i_r$; from $i=2e^{0.1v_r}$, $v_r=10\ln\dfrac{i}{2}$.
> 	**Kirchhoff's voltage law** with $L=1$ H: $v(t)+20=\dfrac{\mathrm{d}i}{\mathrm{d}t}+10\ln\dfrac{i}{2}$.
> 2. **Operating point**: set $v(t)=0$ and $\dfrac{\mathrm{d}i}{\mathrm{d}t}=0$, so $v_r=20$ V and $i_0=2e^{0.1\times20}=2e^{2}=14.78$ A.
> 3. **Small deviation**: $i=i_0+\delta i$, so $\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$.
> 4. **Linearise the resistor**: the slope at $i_0$ is $\left.\dfrac{\mathrm{d}v_r}{\mathrm{d}i}\right|_{i_0}=\dfrac{10}{i_0}=\dfrac{10}{14.78}=0.677$ V/A, so $v_r\approx20+0.677\,\delta i$.
> 	The 20 V terms cancel: $\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}+0.677\,\delta i=v(t)$.
> 5. **Laplace transform** with zero initial conditions: $(s+0.677)\,\delta I(s)=V(s)$.
> 6. **Output**: $v_L=L\dfrac{\mathrm{d}i}{\mathrm{d}t}=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$, so $V_L(s)=s\,\delta I(s)=\dfrac{s}{s+0.677}V(s)$ and $\boxed{\dfrac{V_L(s)}{V(s)}=\dfrac{s}{s+0.677}}$.
> 	The result is valid only for **small $v(t)$**, i.e. for currents close to 14.78 A.

> 讲义里的详细版：[[B-III 流体系统、齿轮与线性化#3.2 六个步骤：以单摆为例|六个步骤：以单摆为例]]、[[B-III 流体系统、齿轮与线性化#3.3 例：含非线性电阻的电路|例：含非线性电阻的电路]]。

## B5 建模的目的与系统辨识

2023 卷考过 1 问，3 分：解释系统辨识。

### 得到模型的两条路

![[B-I 建模的两条路.png]]
图里左边是一辆车，力 $f$ 推着它，速度是 $v$（这里的 $f$、$v$ 是力和车速）；得到它的传递函数 $G(s)=\dfrac{V(s)}{F(s)}$ 有两条路：
- 上面一条，由物理定律推：阻力按黏性摩擦算，和速度成正比，是 $bv$（$b$ 是阻力系数）；牛顿第二定律是 $m\dot{v}=f-bv$（$m$ 是质量），移项得 $m\dot{v}+bv=f$。
	零初始条件下（车从静止开始）变换：$msV+bV=F$，提出 $V$ 得 $(ms+b)V=F$，相除得 $G(s)=\dfrac{1}{ms+b}$。
	知道装置由哪些部件组成，逐个写方程；B1 到 B4 都是这样做的。
- 下面一条，由实验数据反推：给装置一个输入，记下输出（黑点），找一个传递函数，让它算出的曲线（蓝线）和测到的对得上。

第二条路就叫**系统辨识**（system identification）。
物理过程太复杂，或者参数查不到时，就用它。

图的最右边是建模的目的。
有了 $G(s)$，不用先造实物，就能：
- 预测输出（prediction）：输出的变换 = $G(s)$ × 输入的变换，再变回时间。
- 比较几种方案（comparison）。
- 设计控制器（design）：控制器是按误差（设定值减实际的输出）决定怎样驱动装置的那一部分（题目 A 的 A1 讲过）。

### 2023 卷 Q2(a)：什么是系统辨识（3 分）

> (a) Briefly explain the term system identification. [3]

题目要**简要解释系统辨识**（briefly explain）：写三句，是什么，怎么做（选模型、拟合、验证），什么时候用。

怎么做，接着看那辆车（力 $f$ 推着它，速度是 $v$）：
![[B-I 系统辨识.png]]
左边 estimation data 是用来定参数的一组数据，右边 validation data 是用来检验的另一组；上排橙线是输入的力 $f$，下排黑点 measured 是测到的车速，蓝线 model 是传递函数算出的车速。
- **选模型。** 左边给车加 500 N 的力，记下车速：车速先快后慢地升，最后停在一个值上。
	分母是 $s$ 的一次式的传递函数（叫一阶系统）正是这个样子，所以选 $\dfrac{K}{\tau s+1}$：$K$ 叫增益（这里不是 B1 的弹簧常数），$\tau$ 叫时间常数。
- **拟合**（fit）。调 $K$、$\tau$，直到蓝线穿过左边的黑点；常用的标准是让测到的点和蓝线之差的平方加起来最小。
- **验证**（validate）。右边换一组没用过的输入再测一次（先 800 N，40 s 后降到 300 N），参数不改，蓝线仍然穿过黑点：模型对没用过的输入也准，才说明它可用。

> [!example]- K 和 τ 怎样从左边的曲线上读出来
> 一阶模型对 500 N 恒力的响应是 $v=500K\left(1-e^{-t/\tau}\right)$。
> 	恒力 500 N 是 500 倍的单位阶跃，变换是 $\dfrac{500}{s}$（B3 的表）；车速的变换是 $V=\dfrac{K}{\tau s+1}\cdot\dfrac{500}{s}=500K\left(\dfrac{1}{s}-\dfrac{1}{s+1/\tau}\right)$。
> 	查 B3 的表逐项变回时间：$\dfrac{1}{s}$ 对应 1，$\dfrac{1}{s+1/\tau}$ 对应 $e^{-t/\tau}$。
> ![[B-I 从数据读出 K 和时间常数.png|520]]
> - 时间很长以后，$e^{-t/\tau}$ 变成零，车速停在 $500K$：黑点最后停在约 10 m/s（橙色虚线），所以 $K=\dfrac{10}{500}=0.02$。
> - $t=\tau$ 时，$1-e^{-1}\approx0.63$，车速约升到最后的 63 %，也就是 6.3 m/s：黑点升到 6.3 m/s 用了约 20 s（绿色虚线），所以 $\tau=20$ s。
> - 这两个数再微调，让蓝线穿过黑点，就是拟合。
> 这个模型和第一条路推出的 $\dfrac{1}{ms+b}$ 是同一种：分子、分母同除以 $b$，$K=\dfrac{1}{b}$、$\tau=\dfrac{m}{b}$。

**要记住**：系统辨识 = 由测到的输入、输出数据建模；做法是"加已知输入 → 记录输出 → 选模型结构 → 拟合参数 → 另一组数据验证"。

> [!success] 考场答案
> - **System identification** is the process of **building a mathematical model of a system from measured input–output data**, instead of deriving it from physical laws.
> - **Procedure**: apply a **known test input** (for example a step), **record the output**, choose a **model structure** (for example first order), **estimate the parameters** that best fit the data, and **validate** the model with a second set of data.
> - It is used when the **physics is too complex** or the **parameters are unknown**; the model is then used for simulation and controller design.

### 课件讨论题：便携呼吸机里哪两个子系统应当建模

> A biomedical engineering company is developing a portable ventilator for use in emergency and remote healthcare environments.
> The ventilator must deliver precise airflow to a patient while maintaining reliable operation and efficient battery usage.
> Before developing a control system for the ventilator, engineers must create mathematical models of the system.
> Identify two subsystems that should be modelled mathematically and explain why modelling each subsystem is important for controller design and overall system performance.

题目要**两个应当建模的子系统**，并说明**建模为什么对控制器设计和整机性能重要**。题干给了三个要求：气流要准（precise airflow）、运行可靠（reliable operation）、电池要省（efficient battery usage）。
第一个和第三个正好对应两个子系统；运行可靠是对整台机器的要求，两个模型都为它服务：
- 气流要准 → 电动机和风机：气流是风机（blower，把空气吹进病人气道的扇叶）吹出来的，风机由电动机带着转。
- 电池要省 → 电池。

![[答案 B 呼吸机的两个子系统.png]]
图里电池给电动机电压 $v_b$，电动机从电池取电流 $i_a$；控制器发来的控制信号（control signal）决定电动机转多快；风机吹出气流 $q$，送进病人的气道和肺（airway, lungs）。
	控制信号通常定的是加到电动机上的电压占电池电压的比例（占空比）：电动机得到的电压 = 这个比例 × 电池电压 $v_b$。

每个子系统写三句：模型的输入、输出是什么；设计控制器时拿它做什么；对整台机器有什么好处。
- 电动机和风机：输入是加在电动机上的电压，输出是转速和气流。
	有了它的传递函数，才能选控制器的增益，让气流快速跟上呼吸波形、不冲过头、回路稳定；造实物之前还能仿真（simulation），加上病人气道变化这类扰动试一试。
- 电池：输入是电动机取的电流，输出是端电压和剩余电量（state of charge）。
	电池放电或电流大时端电压下降，同样的控制信号给电动机的电压变小，从控制信号到气流的放大倍数跟着变小，气流就不准；控制器要把它补回来（例如测出电池电压，电压低了就把控制信号调大）。
	用电池模型还能预测还能用多久，据此降低功耗、及时报警。

最后补一句两个子系统互相影响：电动机取的电流拉低电池电压，电池电压又决定电动机转多快，所以要放在一起仿真。

**要记住**：子系统按题干的要求找——气流要准对应电动机和风机，电池要省对应电池；每个写三句（输入和输出、拿它设计控制器做什么、对整机的好处），最后一句写两者互相影响、要一起仿真。

> [!success] 考场答案
> - **Subsystem 1: the electric motor and blower.**
> 	The model relates the **voltage applied to the motor** (input: the control signal times the battery voltage) to the **motor speed and airflow** (output).
> 	**Controller design**: this **transfer function** is needed to **choose the controller gains**, so that the airflow follows the required breathing pattern quickly, **without overshoot**, and the loop is **stable**.
> 	**Performance**: the response can be **simulated before hardware is built**, including disturbances such as a change in the patient's airway.
> - **Subsystem 2: the battery.**
> 	The model relates the **current drawn** (input) to the **terminal voltage and state of charge** (outputs).
> 	**Controller design**: the battery voltage **falls as the battery discharges** and when the motor draws a large current, which **changes the loop gain**; the controller must compensate to keep the airflow accurate.
> 	**Performance**: the model **predicts the operating time**, so the power consumption can be reduced and a low-battery warning given in time.
> - The two models are **coupled** (the motor current loads the battery, and the battery voltage drives the motor), so they should be simulated **together**.

> 讲义里的详细版：[[B-I 机械系统的数学模型#6 系统辨识：用实验数据反推模型|系统辨识：用实验数据反推模型]]、[[B-III 流体系统、齿轮与线性化#1.4 呼吸机给肺充气|呼吸机给肺充气]]。
