---
status: 已完成
---

# 题目 B 物理系统建模

> [!info] 这一篇讲什么
> 看到一个机械装置、一个电路，怎样写出它的方程，再算出输出和输入的关系。
> 每一类题先把用到的知识讲清楚，再一步步做出来，不看讲义也能做题。
> 绿色框里的英文是考场答案，加粗的短语是得分要点，方框框住的是最后结果；绿色框里的中文只是说明，不用写。
> 2022–2025 四份卷里这些题合计 74 分（下表五行相加：40+9+17+5+3）。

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

弹簧的力只看两端位移之差，阻尼器的力只看两端速度之差：
![[B-I 只看两端之差.png]]
左半是 $k=200$ N/m 的弹簧：第二行两端都往右移 3 cm，长度没有变，力是零；第三行右端走了 5 cm、左端 3 cm，多走 2 cm，力是 $200\times0.02=4$ N。
右半是 $b=50$ N·s/m 的阻尼器：两端速度都是 0.3 m/s 时力是零；右端 0.5 m/s、左端 0.3 m/s，速度差 0.2 m/s，力是 $50\times0.2=10$ N。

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

第 3 步的假设随便取，方程都对。
实际情况和假设相反时，那个差是负数，力自动就反过来，方程不用改。
按第 3 步例子里的假设（自己比对方走得多），画出的弹簧力朝负方向，大小是 $k$×（自己 − 对方）。
写进方程是 $-k$×（自己 − 对方）$=k$×（对方 − 自己），和前面"弹簧对自己的力是 $k\times$（对方的位移 − 自己的位移）"是同一个式子；阻尼器也一样。

### 2023 卷 Q3(a)：竖直的质量-弹簧-阻尼（5 分）

> A linear mechanical system is shown in Figure Q3.
> An external force of $u(t)$ is applied to the system (i.e. on mass, $m$), where the corresponding displacement of the mass from the equilibrium position is $y(t)$.
> Note, the spring constant is $k$ and the viscous friction coefficient is $b$.
> (a) Draw a free body diagram and write down the equations of motion for the mass. [5]

左边是按卷面 Figure Q3 重画的装置，右边是要画的受力图：
![[答案 B 2023 卷 Q3a 受力图.png]]

**定正方向。** 题图里 $u(t)$ 和 $y(t)$ 都朝下，所以向下为正。

**数力。** 质量上面接弹簧，下面接阻尼器，还有外力 $u$，一共三个力。

**定方向。** 弹簧上端接着不动的支架，阻尼器下端接着地面，假设质量往下动：
- 上面的弹簧被拉长 $y$，把质量往上拉，$ky$ 向上。
- 下面的阻尼器被压短，阻碍质量往下走，把质量往上顶，$b\dot{y}$ 也向上。
	阻尼器另一端不动，阻尼力 $=b\times$（对方的速度 − 自己的速度）$=b(0-\dot{y})=-b\dot{y}$，朝负方向，就是向上。
	阻尼器装在下面，很容易错画成向下；它的另一头不动，阻尼力总和质量的速度方向相反。
- 外力 $u$ 向下。

**重力为什么不画？** 题目写明位移从平衡位置（equilibrium position）量起。
质量静止挂着的时候，速度是零，阻尼器不出力，重力全由弹簧托着：弹簧已经伸长了一段 $\delta$，拉力 $k\delta$ 正好等于重力，$k\delta=mg$。
往下再走 $y$，弹簧共伸长 $\delta+y$，拉力是 $k(\delta+y)$；减去重力 $mg=k\delta$，得 $k\delta+ky-k\delta=ky$。
所以只写多出来的 $ky$，重力不用再写；答案里要用一句话交代为什么不写重力。

**写方程。** 向下的力减去向上的力，等于质量乘加速度：
$$
m\ddot{y}=u-ky-b\dot{y}\quad\Longrightarrow\quad m\ddot{y}+b\dot{y}+ky=u
$$

> [!success] 考场答案
> ![[答案 B 2023 卷 Q3a 受力图.png]]
> 照上图右半画受力图，再写：
> - Take **downward as positive**, the direction of $u(t)$ and $y(t)$.
> - **Applied force $u(t)$, downward**.
> - **Spring force $ky$, upward**: when the mass moves down by $y$, the spring above it is stretched and pulls it back.
> - **Damper force $b\dot{y}$, upward**: it always opposes the velocity of the mass.
> - The displacement is measured from the **equilibrium position**, where the spring already balances the weight, so $mg$ does **not appear**.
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

算完核对两处：
- 看分母每一项的系数是不是都是正的。
	运动方程 $m\ddot{y}=u-ky-b\dot{y}$ 里，$m\ddot{y}$ 本来就在左边，$m$ 是正的。
	弹簧力、阻尼力都阻碍相对运动，在右边带负号，移到左边就是正的，所以 $b$、$k$ 前面也是正号。
	出现负号，说明有一个力被画成了推着质量走，就是箭头画反了。
- 拿传递函数在 $s=0$ 的值，和"输入一直不变、装置停下来以后，输出除以输入"比。
	传递函数在 $s=0$ 的值，是分子的常数项除以分母的常数项。
	装置停下来以后，各阶导数都是零，运动方程只剩不带导数的项。
	变换后的方程里，每个带 $s$ 的项都来自一个导数；令 $s=0$，这些项也都是零，剩下的式子正好就是停下来以后的方程。
	所以传递函数在 $s=0$ 的值，就是停下来以后输出除以输入，前提是装置最后停得下来。
	题目 A 的 A4 讲过：传递函数分母的每个根 $p$ 给输出带来一项 $e^{pt}$；所有根的实部都小于零，这些项都衰减到零，装置才停得下来。
	这里分母 $ms^{2}+bs+k$ 的三个系数都是正数，两个根的实部都小于零（题目 A 的 A4：二次式的系数都为正时，两个根的实部都为负），停得下来。
	传递函数在 $s=0$ 的值是 $\dfrac{1}{m\cdot0+b\cdot0+k}=\dfrac{1}{k}$。
	用恒力 $u$ 推着，停下来以后加速度、速度都是零，阻尼器不出力，合力是零。
	所以弹簧的力 $ky$ 和 $u$ 相等，$y=\dfrac{u}{k}$，比值也是 $\dfrac{1}{k}$，对得上。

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

和上面 2023 卷 Q3(a) 不同：那题有外力直接推质量，这里没有力直接推 $M_1$，输入是小车的位移 $x$。
小车往右走，靠弹簧和阻尼器把 $M_1$ 带着走。
弹簧的另一头接在小车上，小车也会动，所以弹簧的伸长是两个位移之差 $y-x$，不是 $y$。

**(i) $M_1$ 的受力图**
![[答案 B 2025 卷 Q2a 受力图.png]]
向右为正（$x$、$y$ 的箭头都朝右），假设 $M_1$ 比小车走得多，也走得快（$y>x$，$\dot{y}>\dot{x}$）；假设随便取，实际相反时差自动变成负数，方程不用改。
弹簧被拉长 $y-x$，阻尼器被拉开的速度是 $\dot{y}-\dot{x}$；两个元件都阻碍 $M_1$ 相对小车往右走，都把 $M_1$ 往左拉。
水平方向只有这两个力：没有外力推 $M_1$，题目也没提 $M_1$ 和小车之间的摩擦（(iv) 把它写成假设）。
竖直方向的重力和小车的支持力互相抵消，不画。

核对：换用 B1 开头的带符号式再定一次方向。
弹簧对 $M_1$ 的力是 $k\times$（对方的位移 − 自己的位移）$=k(x-y)$；按假设 $y>x$，这是负数，朝左。
阻尼器对 $M_1$ 的力是 $b(\dot{x}-\dot{y})$，按假设 $\dot{y}>\dot{x}$，也是负数，朝左；两个都和受力图一致。

> [!success] 考场答案 (i)，2 分
> 先画上图右半的受力图，再写：
> - Take **right as positive** and assume $M_1$ moves further and faster than the cart ($y>x$, $\dot{y}>\dot{x}$).
> 	The spring and the dashpot are then **being stretched**, and both **pull $M_1$ back to the left**.
> - **Spring force $k(y-x)$, to the left**.
> - **Dashpot force $b(\dot{y}-\dot{x})$, to the left**.
> - The weight and the normal reaction cancel, so only the horizontal forces are drawn.

**(ii) 微分方程**

两个力都朝负方向，所以都带负号：
$$
M_1\ddot{y}=-k(y-x)-b(\dot{y}-\dot{x})
$$
卷面 Figure 2a 上标着 $M_1=1$ kg，$k=1$ N/m，$b=1$ Ns/m，代进去：$\ddot{y}=-(y-x)-(\dot{y}-\dot{x})=-y+x-\dot{y}+\dot{x}$。
含 $y$ 的移到左边，含 $x$ 的留在右边：$\ddot{y}+\dot{y}+y=\dot{x}+x$。

核对：令 $x=0$（小车不动），方程变成 $\ddot{y}+\dot{y}+y=0$。
弹簧和阻尼器一端接墙、没有外力时，方程是 $M_1\ddot{y}+b\dot{y}+ky=0$（2023 卷 Q3(a) 的 $m\ddot{y}+b\dot{y}+ky=u$ 令 $u=0$），代入 $M_1=k=b=1$ 正是 $\ddot{y}+\dot{y}+y=0$，对得上。

> [!success] 考场答案 (ii)，2 分
> - **Newton's second law**: $M_1\ddot{y}=-k(y-x)-b(\dot{y}-\dot{x})$.
> - With $M_1=1$ kg, $k=1$ N/m and $b=1$ Ns/m: $\boxed{\ddot{y}+\dot{y}+y=\dot{x}+x}$.

**(iii) 传递函数**

零初始条件下一项一项地变换（变换是线性的），求导换成乘 $s$，$x$ 的变换记作 $X$：$s^{2}Y+sY+Y=sX+X$。
左边提出 $Y$，右边提出 $X$：$(s^{2}+s+1)\,Y=(s+1)\,X$。
两边除以 $X$ 和 $s^{2}+s+1$：$\dfrac{Y}{X}=\dfrac{s+1}{s^{2}+s+1}$。
用字母写，(ii) 的方程 $M_1\ddot{y}=-k(y-x)-b(\dot{y}-\dot{x})$ 展开是 $M_1\ddot{y}=-ky+kx-b\dot{y}+b\dot{x}$，含 $y$ 的移到左边：$M_1\ddot{y}+b\dot{y}+ky=b\dot{x}+kx$。
变换得 $M_1s^{2}Y+bsY+kY=bsX+kX$，提出 $Y$、$X$：$(M_1s^{2}+bs+k)\,Y=(bs+k)\,X$，相除得 $\dfrac{Y}{X}=\dfrac{bs+k}{M_1s^{2}+bs+k}$。

核对：拿传递函数在 $s=0$ 的值，和"小车停稳以后，$M_1$ 的位移除以小车的位移"比较。
	"从运动方程到传递函数"那一小节讲过：令 $s=0$，变换后的方程正好就是停稳后的方程，所以两个比值应该一样。
传递函数在 $s=0$ 的值是 $\dfrac{0+1}{0+0+1}=1$。
分母 $s^{2}+s+1$ 的两个根是 $\dfrac{-1\pm\sqrt{1-4}}{2}=-0.5\pm j0.87$，实部为负，所以小车停在新位置以后，$M_1$ 最后也停下来。
停下来以后速度是零，阻尼器不出力；加速度也是零，$M_1$ 受的合力是零。
水平方向只有弹簧和阻尼器两个力，所以弹簧也不出力，长度回到原样。
所以 $y=x$，比值是 1，对得上。

> [!success] 考场答案 (iii)，4 分
> - **Laplace transform with zero initial conditions**:
> 	$s^{2}Y(s)+s\,Y(s)+Y(s)=s\,X(s)+X(s)$.
> - Collect terms: $(s^{2}+s+1)\,Y(s)=(s+1)\,X(s)$.
> - $\boxed{\dfrac{Y(s)}{X(s)}=\dfrac{s+1}{s^{2}+s+1}}$; in symbols it is $\dfrac{bs+k}{M_1s^{2}+bs+k}$.
> - **Check**: at $s=0$, $Y/X=1$, which agrees with the steady state: when the cart stops at a new position, $M_1$ finally moves by the same distance.

**(iv) 用了什么假设**

求传递函数时，把求导换成乘 $s$，用的就是零初始条件，这一条必写。
另外还默认了两条：$M_1$ 和小车之间没有摩擦；弹簧和阻尼器是线性的，弹簧力和伸长成正比，阻尼力和速度差成正比。

> [!success] 考场答案 (iv)，1 分
> - **All initial conditions are zero** (the cart and $M_1$ are at rest before the input is applied).
> 	The **friction between $M_1$ and the cart is neglected**, and the spring and dashpot are **linear**.

**(v) 加上外力和摩擦，画两张受力图**
![[答案 B 2025 卷 Q2a 受力图 加外力和摩擦.png]]
多了两样：向右的外力 $F=1$ N；$M_1$ 和小车台面之间的摩擦，系数 1 Ns/m，图上记作 $b_f$。
题目给的单位 Ns/m 是力除以速度，所以这个摩擦按黏性摩擦算，也就是按阻尼器算：力等于 $b_f$ 乘 $M_1$ 和台面的速度差。
题目还让小车有了质量，$M_2=1$ kg，所以小车也要画一张受力图。

先看 $M_1$，仍然假设 $M_1$ 比小车走得多、走得快：
- 外力 $F$ 向右。
- 弹簧力 $k(y-x)$、阻尼力 $b(\dot{y}-\dot{x})$ 照旧向左。
- 摩擦力：$M_1$ 的速度是 $\dot{y}$，台面跟着小车，速度是 $\dot{x}$，速度差 $\dot{y}-\dot{x}$；摩擦阻碍 $M_1$ 相对台面往右滑，$b_f(\dot{y}-\dot{x})$ 也向左。

再看小车 $M_2$：$M_1$ 受的弹簧力、阻尼力、摩擦力，小车都受到一个一样大、方向相反的力（外力 $F$ 只推 $M_1$）：
- 摩擦力：$M_1$ 和台面直接接触，作用力和反作用力大小相等、方向相反（牛顿第三定律），所以台面受 $b_f(\dot{y}-\dot{x})$，向右。
- 弹簧力和阻尼器的力：弹簧、阻尼器没有质量，两端的力一样大、方向相反。
	右端把 $M_1$ 往左拉，左端就把小车左边竖起的挡板往右拉，大小仍是 $k(y-x)$、$b(\dot{y}-\dot{x})$。
	最容易漏的就是这两个力：弹簧和阻尼器的左端接在小车的挡板上，所以小车也受力。

$x$ 仍然是输入：要让小车按 $x(t)$ 走，外界必须推着小车，这个推力记作 $f_x$，向右画在小车上。
题目没提小车和地面之间的摩擦，答案里写成假设：不考虑。

核对：$M_2$ 受的弹簧力、阻尼力、摩擦力，和 $M_1$ 受的弹簧力、阻尼力、摩擦力一一对应，大小一样、方向相反。

> [!success] 考场答案 (v)，4 分
> ![[答案 B 2025 卷 Q2a 受力图 加外力和摩擦.png]]
> 照上图下半画两张受力图，再写：
> - **On $M_1$**: the **applied force $F=1$ N to the right**; the spring force $k(y-x)$, the dashpot force $b(\dot{y}-\dot{x})$ and the **friction force $b_f(\dot{y}-\dot{x})$**, all **to the left**.
> 	Here $b_f=1$ Ns/m is the friction coefficient between $M_1$ and $M_2$.
> - **On $M_2$**: the spring, dashpot and friction forces act in the **opposite direction** (Newton's third law for the friction; the massless spring and dashpot transmit equal and opposite forces), so $k(y-x)$, $b(\dot{y}-\dot{x})$ and $b_f(\dot{y}-\dot{x})$ are all **to the right**.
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

核对：小车不动（$x=0$）时，用 $F=1$ N 推 $M_1$。
停稳以后阻尼器、摩擦都不出力，弹簧的力 $ky$ 等于 $F$，$y=\dfrac{F}{k}=1$ m。
方程里令 $x=0$、各阶导数为零，得 $y=1$，对得上。
	方程左边 $\ddot{y}+2\dot{y}+y$ 变换后是 $(s^{2}+2s+1)Y$，分母 $s^{2}+2s+1=(s+1)^{2}$ 的根是 $-1$（重复两次）。
	重根给输出带来 $e^{-t}$ 和 $t\,e^{-t}$ 两项（题目 A 的 A4），都衰减到零，确实停得下来。

> [!success] 考场答案 (vi)，2 分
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

这道题没有质量块，只有 A、B、C 三个点。
A 的位移 $x$ 是输入，B 的位移 $y$ 是输出；C 的位移 $z$ 在 (i)(iii) 要用，但最后的传递函数里不要它，要消掉。

点没有质量：牛顿第二定律"合力 = 质量 × 加速度"里质量是 0，合力就是 0。
所以**作用在一个点上的力，加起来等于零**。

**(i) B 点的受力图**（取出来的是没有质量的点，画法和质量块一样：定正方向、数力、定方向、写力的平衡）
![[答案 B 2022 卷 Q3 受力图 B 点.png]]
B 点接着三个元件：上面有弹簧（2 N/m）和阻尼器（1 Ns/m），下面有阻尼器（1 Ns/m）。
向下为正：题图里 $x$、$y$、$z$ 的箭头都朝下。
假设 A 走得最多、也最快，B 其次，C 最少、最慢（$x>y>z$，$\dot{x}>\dot{y}>\dot{z}$），那么夹在两点之间的元件都被压短，往两头顶。
三个力按"阻碍相对运动"定方向，大小是系数乘差：
- A、B 之间的弹簧：A 比 B 多走 $x-y$，弹簧被压短 $x-y$，力是 $2(x-y)$；它阻碍 A、B 靠近，把 B 往下推。
- A、B 之间的阻尼器：A 比 B 快 $\dot{x}-\dot{y}$，力是 $1(\dot{x}-\dot{y})$，也把 B 往下推。
- B、C 之间的阻尼器：B 比 C 快 $\dot{y}-\dot{z}$，力是 $1(\dot{y}-\dot{z})$；它阻碍 B 相对 C 往下走，把 B 往上推。

题目要求标清每个力的大小（clearly showing the value of each force），三个力都要写出大小和方向。
最容易漏的是 B 下面那个阻尼器。

> [!success] 考场答案 (i)，6 分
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

> [!success] 考场答案 (ii)，2 分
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

> [!success] 考场答案 (iii)，5 分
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
	分子展开是 $(s+1)(s+2)=s^{2}+2s+s+2=s^{2}+3s+2$：$\dfrac{Y}{X}=\dfrac{(s+1)(s+2)}{s^{2}+4s+2}=\dfrac{s^{2}+3s+2}{s^{2}+4s+2}$。

核对：拿传递函数在 $s=0$ 的值，和"A 停稳以后，B 的位移除以 A 的位移"比较。
	"从运动方程到传递函数"那一小节讲过：令 $s=0$，变换后的 B、C 两条方程正好就是停稳后的方程，所以两个比值应该一样。
传递函数在 $s=0$ 的值是 $\dfrac{1\times2}{2}=1$。
分母 $s^{2}+4s+2$ 的两个根是 $\dfrac{-4\pm\sqrt{16-8}}{2}=-2\pm\sqrt{2}$，约 $-0.59$ 和 $-3.41$，都是负数。
所以 A 停在新位置以后，各点最后都停下来，速度都是零，两个阻尼器都不出力。
B 点接着上面的弹簧、上面的阻尼器、下面的阻尼器三个元件；两个阻尼器不出力，B 点受的力加起来又是零，A、B 之间那根 2 N/m 的弹簧也就不出力，长度回到原样。
所以 B 走得和 A 一样多，比值是 1，对得上。

> [!success] 考场答案 (iv)，7 分
> - **Laplace transform with zero initial conditions**.
> 	At B: $(s+2)\,X(s)=(2s+2)\,Y(s)-s\,Z(s)$.
> 	At C: $s\,Y(s)=(s+1)\,Z(s)$.
> - From C: $Z(s)=\dfrac{s}{s+1}\,Y(s)$.
> - **Eliminate $Z(s)$** in the equation at B: $(s+2)\,X(s)=\left[2(s+1)-\dfrac{s^{2}}{s+1}\right]Y(s)$.
> - Common denominator: $(s+2)\,X(s)=\dfrac{2(s+1)^{2}-s^{2}}{s+1}\,Y(s)=\dfrac{s^{2}+4s+2}{s+1}\,Y(s)$.
> - $\boxed{\dfrac{Y(s)}{X(s)}=\dfrac{(s+1)(s+2)}{s^{2}+4s+2}=\dfrac{s^{2}+3s+2}{s^{2}+4s+2}}$
> - **Check**: at $s=0$, $Y/X=1$, which agrees with the steady state for a constant $x$.
> 	When everything has stopped, all velocities are zero, so the dashpots carry no force; the forces at B balance, so the 2 N/m spring carries no force either, and $y=x$.

### Tutorial B Q2(a)：三个质量，列方程不求解

> (a) Consider the translational mechanical system shown in Figure Q2a.
> (i) Write, but do not solve, the equations of motion for each mass in the system shown in Figure Q2a. [12]
> (ii) Now write the corresponding Laplace transform of the motion equation for each mass. [3]

Tutorial B 的 Figure Q2a：
![[Tutorial B Figure Q2a.png]]
题目没有解释记号，看图上的画法：$K$ 标在弹簧旁边，是弹簧常数；$f_v$ 的箭头指着两个面接触的地方，是黏性摩擦系数（下标 v 是 viscous，黏性），按阻尼器算。
$M_3$ 压在 $M_1$ 和 $M_2$ 上面，$f_{v3}$、$f_{v4}$ 是它和下面两个质量之间的摩擦；$f_{v1}$、$f_{v2}$ 是 $M_1$、$M_2$ 和地面之间的摩擦。
正方向向右，四个箭头 $x_1$、$x_2$、$x_3$、$f(t)$ 都朝右。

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

写完看一眼符号：把括号展开、同类项合并以后，每条方程里自己的位移、速度前面的系数都是正的，对方的都是负的。
	例如 $M_1$ 那条展开是 $M_1\ddot{x}_1+K_1x_1+K_2x_1-K_2x_2+f_{v1}\dot{x}_1+f_{v3}\dot{x}_1-f_{v3}\dot{x}_3=0$，合并得 $M_1\ddot{x}_1+(f_{v1}+f_{v3})\dot{x}_1+(K_1+K_2)x_1-K_2x_2-f_{v3}\dot{x}_3=0$：$x_2$、$\dot{x}_3$ 前面是负的。
	$M_2$ 那条展开是 $M_2\ddot{x}_2+K_2x_2-K_2x_1+f_{v2}\dot{x}_2+f_{v4}\dot{x}_2-f_{v4}\dot{x}_3=f(t)$，合并得 $M_2\ddot{x}_2+(f_{v2}+f_{v4})\dot{x}_2+K_2x_2-K_2x_1-f_{v4}\dot{x}_3=f(t)$。
	$M_3$ 那条展开是 $M_3\ddot{x}_3+f_{v3}\dot{x}_3-f_{v3}\dot{x}_1+f_{v4}\dot{x}_3-f_{v4}\dot{x}_2=0$，合并得 $M_3\ddot{x}_3+(f_{v3}+f_{v4})\dot{x}_3-f_{v3}\dot{x}_1-f_{v4}\dot{x}_2=0$。
有一个不是这样，就是写错了。

题目只说写方程（write），但有 12 分、三个质量。
答案里每个质量先画受力图再写方程，每一项是哪个元件的力一目了然，也不容易漏。
受力图按"画受力图的四步"第 3 步的办法画：每张图各自假设自己比每个对方都走得多、走得快，元件的力就都朝负方向（$M_2$ 上的外力 $f(t)$ 照旧朝正方向）。
	画 $M_1$ 时假设 $\dot{x}_1>\dot{x}_3$（$M_1$、$M_3$ 之间只有摩擦，比的是速度），画 $M_3$ 时又假设 $\dot{x}_3>\dot{x}_1$，看起来矛盾，其实不要紧：第 3 步讲过，假设随便取，实际相反时差自动变成负数，方程照样对。
	每个元件力的大小是"系数 ×（自己 − 对方）"，和上面加粗的那句写法是同一回事。

**(ii) 变换。** 零初始条件下一项一项地变换：求导换成乘 $s$，$x_1$ 的变换记作 $X_1(s)$，$x_2$、$x_3$ 依此类推，$f(t)$ 的变换记作 $F(s)$。
直接拿上面合并好的三条方程来变换：
- $M_1$：$M_1\ddot{x}_1+(f_{v1}+f_{v3})\dot{x}_1+(K_1+K_2)x_1-K_2x_2-f_{v3}\dot{x}_3=0$ 变成 $M_1s^{2}X_1+(f_{v1}+f_{v3})sX_1+(K_1+K_2)X_1-K_2X_2-f_{v3}sX_3=0$。
	前三项都含 $X_1$，提出来：$\left[M_1s^{2}+(f_{v1}+f_{v3})s+K_1+K_2\right]X_1-K_2X_2-f_{v3}s\,X_3=0$。
- $M_2$：$M_2\ddot{x}_2+(f_{v2}+f_{v4})\dot{x}_2+K_2x_2-K_2x_1-f_{v4}\dot{x}_3=f(t)$ 变成 $M_2s^{2}X_2+(f_{v2}+f_{v4})sX_2+K_2X_2-K_2X_1-f_{v4}sX_3=F$。
	提出 $X_2$，按 $X_1$、$X_2$、$X_3$ 排好：$-K_2X_1+\left[M_2s^{2}+(f_{v2}+f_{v4})s+K_2\right]X_2-f_{v4}s\,X_3=F$。
- $M_3$：$M_3\ddot{x}_3+(f_{v3}+f_{v4})\dot{x}_3-f_{v3}\dot{x}_1-f_{v4}\dot{x}_2=0$ 变成 $M_3s^{2}X_3+(f_{v3}+f_{v4})sX_3-f_{v3}sX_1-f_{v4}sX_2=0$。
	提出 $X_3$，排好：$-f_{v3}s\,X_1-f_{v4}s\,X_2+\left[M_3s^{2}+(f_{v3}+f_{v4})s\right]X_3=0$。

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
> (ii) **Laplace transform with zero initial conditions**（3 分）：
> - $M_1$: $\left[M_1s^{2}+(f_{v1}+f_{v3})s+K_1+K_2\right]X_1(s)-K_2X_2(s)-f_{v3}s\,X_3(s)=0$
> - $M_2$: $-K_2X_1(s)+\left[M_2s^{2}+(f_{v2}+f_{v4})s+K_2\right]X_2(s)-f_{v4}s\,X_3(s)=F(s)$
> - $M_3$: $-f_{v3}s\,X_1(s)-f_{v4}s\,X_2(s)+\left[M_3s^{2}+(f_{v3}+f_{v4})s\right]X_3(s)=0$

### Tutorial B Q2(b)：去掉一个质量，求传递函数

> (b) If the system changed as shown in Figure Q2b, find the transfer function, $X_1(s)/F(s)$. [5]

Tutorial B 的 Figure Q2b：
![[Tutorial B Figure Q2b.png]]

少了 $M_3$，摩擦 $f_{v3}$、$f_{v4}$ 也跟着没了。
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

核对：拿传递函数在 $s=0$ 的值，和"恒力推着、装置停稳以后，$M_1$ 的位移除以力"比较。
	"从运动方程到传递函数"那一小节讲过：令 $s=0$，变换后的两条方程正好就是停稳后的方程，所以两者应该一样。
$s=0$ 时分母是 $(K_1+K_2)K_2-K_2^{2}=K_1K_2+K_2^{2}-K_2^{2}=K_1K_2$，比值是 $\dfrac{K_2}{K_1K_2}=\dfrac{1}{K_1}$。
用大小为 $F_0$ 的恒力推 $M_2$：$M_2$ 经弹簧 $K_2$、$M_1$、弹簧 $K_1$ 接到墙上，弹簧伸长到一定程度就能顶住恒力；摩擦把运动的能量变成热，晃动越来越小，最后停稳。
停稳以后速度都是零，摩擦都不出力。
$M_2$ 受力平衡，弹簧 $K_2$ 的力等于 $F_0$；弹簧没有质量，这个力原样传到 $M_1$ 上。
$M_1$ 也受力平衡，弹簧 $K_1$ 的力 $K_1x_1$（墙不动）也等于 $F_0$，所以 $x_1=\dfrac{F_0}{K_1}$，$\dfrac{x_1}{F_0}=\dfrac{1}{K_1}$，对得上。

> [!success] 考场答案
> - Without $M_3$, $f_{v3}$ and $f_{v4}$, the equations of part (a) become, with **zero initial conditions**:
> 	$M_1$: $(M_1s^{2}+f_{v1}s+K_1+K_2)\,X_1(s)=K_2X_2(s)$.
> 	$M_2$: $(M_2s^{2}+f_{v2}s+K_2)\,X_2(s)-K_2X_1(s)=F(s)$.
> - From the first equation: $X_2(s)=\dfrac{M_1s^{2}+f_{v1}s+K_1+K_2}{K_2}\,X_1(s)$.
> - **Substitute** into the second equation and multiply by $K_2$:
> 	$\left[(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}\right]X_1(s)=K_2F(s)$.
> - $\boxed{\dfrac{X_1(s)}{F(s)}=\dfrac{K_2}{(M_1s^{2}+f_{v1}s+K_1+K_2)(M_2s^{2}+f_{v2}s+K_2)-K_2^{2}}}$
> - **Check**: at $s=0$ the ratio is $\dfrac{K_2}{(K_1+K_2)K_2-K_2^{2}}=\dfrac{1}{K_1}$, which agrees with the steady state: a constant force $F_0$ is passed through $K_2$ to $M_1$ and finally stretches the spring $K_1$ by $x_1=F_0/K_1$.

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

**(i) 微分方程，6 分**

**先写假设。** 题目点名要写。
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

**(ii) 传递函数，3 分**

零初始条件，要的是一开始 $V_o=0$、$\dfrac{\mathrm{d}V_o}{\mathrm{d}t}=0$：B1 讲过，二阶导数的变换是 $s^{2}Y-s\,y(0)-\dot{y}(0)$，这两个初始值是零，求导才只剩乘 $s$。
电容的电压就是 $V_o$；$\dfrac{\mathrm{d}V_o}{\mathrm{d}t}=\dfrac{i}{C}$，而电感的电流就是回路电流 $i$。所以在电路里，零初始条件就是电容一开始没有电压、电感一开始没有电流。
一项一项地变换，求导换成乘 $s$：$LCs^{2}V_o(s)+RCs\,V_o(s)+V_o(s)=V_i(s)$。
提出 $V_o(s)$：$(LCs^{2}+RCs+1)\,V_o(s)=V_i(s)$；两边除以 $V_i(s)$ 和 $LCs^{2}+RCs+1$，得 $\dfrac{V_o(s)}{V_i(s)}=\dfrac{1}{LCs^{2}+RCs+1}$。

核对：换一种算法再求一遍，看两个结果是否相同。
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
分子、分母同乘 $Cs$，得 $\dfrac{1}{LCs^{2}+RCs+1}$，和上面由微分方程求出的一样。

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

> 原卷这一题还有 (iii)，求频率响应，在 [[题目 A 反馈与稳定性#A6 频率响应|题目 A 的频率响应]]。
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
	不接反馈，输出会一下顶到电源电压。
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

这道题先给一个运放电路，(ii) 再在它后面接上第二个：前一个的输出接到后一个的输入，首尾相接，每一个叫一**级**（stage）。

**(i) 第一级的传递函数，3 分**
![[答案 B 2023 卷 Q2b 第一级.png]]
对照三处，正是反相接法：输入 $e_i$ 经 $R_1$ 接到反相端；输出 $e$ 经 $R_2$、$C_2$ 接回反相端；同相端接地。
图里的 $Z_1$、$Z_2$ 就是公式 $\dfrac{V_o}{V_i}=-\dfrac{Z_f}{Z_i}$ 里的 $Z_i$、$Z_f$；$E_i$、$E$ 是 $e_i$、$e$ 的变换，对应公式里的 $V_i$、$V_o$。
电路里一条走电流的路叫一条**支路**（branch）：
- 输入那条支路只有 $R_1$，$Z_1=R_1$。
- 反馈那条支路是 $R_2$ 串 $C_2$，$Z_2=R_2+\dfrac{1}{C_2s}=\dfrac{R_2C_2s}{C_2s}+\dfrac{1}{C_2s}=\dfrac{R_2C_2s+1}{C_2s}$。

代进公式：$\dfrac{E}{E_i}=-\dfrac{Z_2}{Z_1}=-\dfrac{R_2C_2s+1}{C_2s}\cdot\dfrac{1}{R_1}=-\dfrac{R_2C_2s+1}{R_1C_2s}$。

核对：拿 $s$ 很大时的式子，和"电容相当于导线"的电路比。
	题目 A 的 A6 讲过：输入是正弦 $\sin\omega t$ 时，把 $s$ 换成 $j\omega$，$s$ 的大小就是角频率 $\omega$。
	输入变化越快，$\omega$ 越大，所以"$s$ 很大"就是输入变化很快。
	输出除以输入叫**增益**（gain）。
$s$ 很大时，电容的阻抗 $\dfrac{1}{C_2s}$ 趋于零，相当于一根导线，反馈支路只剩 $R_2$；套反相接法的公式，增益应该是 $-\dfrac{R_2}{R_1}$。
式子在 $s$ 很大时，分子里的 1 可以不计，趋于 $-\dfrac{R_2C_2s}{R_1C_2s}=-\dfrac{R_2}{R_1}$，对得上。

写答案时，两条规则（输入端不取电流、反相端是虚地）和"电流相等"各写一行，再写结果；只写一个公式、没有推导，容易丢分。

> [!success] 考场答案 (i)，3 分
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

**(ii) 两级合起来，4 分**
![[答案 B 2023 卷 Q2b 两级.png]]
第二级也是反相接法：输入 $e$ 经 $R_3$ 接反相端，输出 $e_o$ 经 $R_4$ 接回，同相端接地。
套反相接法的公式 $\dfrac{V_o}{V_i}=-\dfrac{Z_f}{Z_i}$，$Z_i=R_3$，$Z_f=R_4$，$\dfrac{E_o}{E}=-\dfrac{R_4}{R_3}$。

两级首尾相接，总的传递函数是两级相乘：
$$
\frac{E_o}{E_i}=\frac{E_o}{E}\cdot\frac{E}{E_i}=\left(-\frac{R_4}{R_3}\right)\left(-\frac{R_2C_2s+1}{R_1C_2s}\right)=\frac{R_4(R_2C_2s+1)}{R_1R_3C_2s}
$$
两个负号相乘抵消。
能直接相乘，是因为第一级的输出电压 $E$ 只由它自己的输入 $E_i$ 决定：推 $\dfrac{E}{E_i}=-\dfrac{Z_2}{Z_1}$ 时，只用到了第一级里面的电流，没用到后面接了什么。
	后面接上第二级，第二级的输入要从第一级的输出端取电流；这个电流由运放的输出端供给，不经过 $Z_1$、$Z_2$，所以 $E$ 不变。
	这用的是理想运放定义里的最后一条：**输出阻抗**（output impedance，从输出端看进运放里面的内阻）为零。
	内阻乘取走的电流就是输出端掉的电压；内阻是零，带上后面的电路（负载，load），输出电压也不掉。英文答案里写的就是这一条。

题目只要传递函数；把结果拆成两项，是为了看出这个电路是什么。
分子乘开，分成两个分式：$\dfrac{R_2R_4C_2s}{R_1R_3C_2s}+\dfrac{R_4}{R_1R_3C_2s}$，第一项约去 $C_2s$：
$$
\frac{R_4(R_2C_2s+1)}{R_1R_3C_2s}=\frac{R_2R_4}{R_1R_3}+\frac{R_4}{R_1R_3C_2}\cdot\frac{1}{s}
$$
输出的变换 = 传递函数 × 输入的变换（B1 传递函数的定义倒过来），所以输出也分成两份，一项对应一份：
- 第一项是常数：这一份输出的变换是常数乘输入的变换。
	变换是线性的，常数可以提到外面。
	所以变回时间（反过来由变换找出时间里的信号），这一份输出就是常数乘输入，叫**比例作用**（proportional）。
- 第二项是常数乘 $\dfrac{1}{s}$：乘 $s$ 是求导（B1），除以 $s$ 就是积分，这一份输出是常数乘输入的积分，叫**积分作用**（integral）。
	为什么除以 $s$ 就是积分：任取一个信号 $y$，记 $g(t)=\int_0^t y(\lambda)\,\mathrm{d}\lambda$（$\lambda$ 是积分用的变量），$g(0)=0$，$g$ 的导数是 $y$。
	按 B1 的求导性质，$\dot{g}$ 的变换是 $sG(s)-g(0)=sG(s)$，它就是 $Y(s)$，所以 $G(s)=\dfrac{Y(s)}{s}$。
比例加积分，叫 **PI 控制器**（proportional-integral controller）。
	PI 控制器用在闭环控制里（题目 A 的 A1：测出装置实际的输出，和想要的值比较，按差值调整）时，它的输入是误差：想要的值（设定值）减装置实际的输出。
	它按误差的大小和误差的累积一起，决定送给装置的控制信号。

核对：$s$ 很大时第二项消失，只剩比例 $\dfrac{R_2R_4}{R_1R_3}$，正是 (i) 核对出的 $-\dfrac{R_2}{R_1}$ 乘第二级的 $-\dfrac{R_4}{R_3}$，对得上。

> [!success] 考场答案 (ii)，4 分
> - **Second stage** (inverting amplifier): $\dfrac{E_o(s)}{E(s)}=-\dfrac{R_4}{R_3}$.
> - An ideal op-amp has **zero output impedance**, so the second stage does not load the first one and the **two transfer functions multiply**: $\dfrac{E_o}{E_i}=\dfrac{E_o}{E}\cdot\dfrac{E}{E_i}$.
> - $\boxed{\dfrac{E_o(s)}{E_i(s)}=\dfrac{R_4\,(R_2C_2s+1)}{R_1R_3C_2s}}$ (the two minus signs cancel).
> - It can be written as $\dfrac{R_2R_4}{R_1R_3}+\dfrac{R_4}{R_1R_3C_2}\cdot\dfrac{1}{s}$, i.e. a **proportional-plus-integral (PI) controller**.

> (iii) Obtain the time response of the system to a unit impulse input.
> Take $R_1$ = $R_4$ = 1 Ω; $R_2$ = $R_3$ = 2 Ω and $C_2$ = 1 F. [5]

**(iii) 单位冲激响应，5 分**

先认几个常见信号和它们的变换，(iii)、(iv) 和后面的 Tutorial B Q1、B5 都要用：

| 时间里的信号 | 是什么 | 变换 |
| --- | --- | --- |
| $\delta(t)$ | **单位冲激**（unit impulse）：时间极短、面积（对时间的积分）是 1 的一个脉冲 | $1$ |
| $u(t)$ | **单位阶跃**（unit step）：$t<0$ 时是 0，$t>0$ 时是 1 | $\dfrac{1}{s}$ |
| $t$ | **单位斜坡**（unit ramp）：从 0 起每秒升 1 | $\dfrac{1}{s^{2}}$ |
| $\dfrac{t^{2}}{2}$ | 斜坡再积分一次 | $\dfrac{1}{s^{3}}$ |
| $e^{-at}$ | 按指数衰减（$a>0$） | $\dfrac{1}{s+a}$ |

这几个变换都由 B1 的定义 $Y(s)=\int_0^\infty y(t)\,e^{-st}\,\mathrm{d}t$ 算出来：
- 冲激只在 $t=0$ 那一瞬间不为零，那一瞬间 $e^{-st}=e^{-s\cdot0}=1$，所以积分等于冲激的面积 1 乘 1，是 1。
- 阶跃：$t>0$ 时 $u(t)=1$，代进定义，$\displaystyle\int_0^\infty e^{-st}\,\mathrm{d}t=\Bigl[-\frac{e^{-st}}{s}\Bigr]_0^\infty=0-\Bigl(-\frac{1}{s}\Bigr)=\frac{1}{s}$（$s$ 的实部大于 0 时，$t\to\infty$ 那一端趋于 0）。
- 阶跃、斜坡、$\dfrac{t^{2}}{2}$ 这三行，一行比一行多积分一次：$\int_0^t1\,\mathrm{d}\lambda=t$，$\int_0^t\lambda\,\mathrm{d}\lambda=\dfrac{t^{2}}{2}$。
	每多积分一次，变换就多除一个 $s$，和上面"除以 $s$ 就是积分"一致。
- 指数：$\displaystyle\int_0^\infty e^{-at}e^{-st}\,\mathrm{d}t=\int_0^\infty e^{-(s+a)t}\,\mathrm{d}t=\frac{1}{s+a}$，和阶跃那个积分一样，只是 $s$ 换成了 $s+a$。

这里的 $u(t)$ 是单位阶跃，和 B1 里的外力 $u$ 不是一回事；$\delta(t)$ 是冲激，和 B1 里弹簧的静伸长 $\delta$ 也不是一回事；$e^{-at}$ 里的 $e$ 是自然常数，不是电压 $e$。

1. 代入数值（$R_4=1$，$R_2C_2=2\times1$，$R_1=1$，$R_3=2$，$C_2=1$）：$\dfrac{R_4(R_2C_2s+1)}{R_1R_3C_2s}=\dfrac{1\times(2s+1)}{1\times2\times1\times s}=\dfrac{2s+1}{2s}=\dfrac{2s}{2s}+\dfrac{1}{2s}=1+\dfrac{0.5}{s}$。
2. 单位冲激的变换是 1，输出的变换 = 传递函数 × 1，就是传递函数自己：$E_o(s)=1+\dfrac{0.5}{s}$。
3. 逐项变回时间：常数 1 对应冲激 $\delta(t)$；$\dfrac{0.5}{s}$ 对应 $0.5\,u(t)$，从 $t=0$ 起一直是 0.5。
	最容易漏的是 $\delta(t)$：变换以后的式子里的常数 1，变回来是一个冲激，不是数值 1。

画出来是这样，左边是输入，右边是输出：
![[答案 B 2023 卷 Q2b 冲激响应.png]]
$t=0$ 时那支箭头是冲激 $\delta(t)$：比例作用把输入的冲激按 1 倍照搬到输出。
以后停在 0.5 V，是积分作用：输入冲激的面积是 1，积分以后从 $t=0$ 起一直是 1，乘 0.5 就是 0.5 V。

核对：拿 (ii) 拆出的两个系数代入数值，比例系数 $\dfrac{R_2R_4}{R_1R_3}=\dfrac{2\times1}{1\times2}=1$，积分系数 $\dfrac{R_4}{R_1R_3C_2}=\dfrac{1}{1\times2\times1}=0.5$，和 $1+\dfrac{0.5}{s}$ 的两项一致。

> [!success] 考场答案 (iii)，5 分
> - **Substitute the values**: $\dfrac{E_o(s)}{E_i(s)}=\dfrac{1\times(2s+1)}{1\times2\times1\times s}=\dfrac{2s+1}{2s}=1+\dfrac{0.5}{s}$.
> - **Unit impulse input**: $E_i(s)=1$, so $E_o(s)=1+\dfrac{0.5}{s}$.
> - **Inverse Laplace transform**, term by term: $1\to\delta(t)$ and $\dfrac{0.5}{s}\to0.5\,u(t)$, where $u(t)$ is the unit step.
> - $\boxed{e_o(t)=\delta(t)+0.5\,u(t)}$
> - **Meaning**: an impulse at $t=0$, followed by a **constant 0.5 V** for $t>0$, because the **integral term holds** its value after the impulse has gone.

> (iv) What conclusions can you make regarding the system's output for a unit ramp input, if you eliminate capacitor $C_2$ in part (iii). [3]

**(iv) 去掉 $C_2$，输入单位斜坡，3 分**
![[答案 B 2023 卷 Q2b 去掉 C2.png]]
去掉 $C_2$，按"换成一根导线"理解（图里红色那段），反馈支路只剩 $R_2$；答案第一行写明这个理解。
	如果理解成断开，第一级就没有反馈了：两个输入端的电压差被放大无穷倍，输出一下顶到电源电压（讲规则时说过），题目就没有意义。

去掉 $C_2$ 以后，第一级的反馈支路只剩 $R_2$，套反相接法的公式 $-\dfrac{Z_f}{Z_i}$，$\dfrac{E}{E_i}=-\dfrac{R_2}{R_1}$；第二级不变，$-\dfrac{R_4}{R_3}$。
相乘：$\dfrac{R_2R_4}{R_1R_3}=\dfrac{2\times1}{1\times2}=1$（$R_1=R_4=1$ Ω，$R_2=R_3=2$ Ω，(iii) 给的数值）。
单位斜坡的变换是 $\dfrac{1}{s^{2}}$，输出的变换也是 $\dfrac{1}{s^{2}}$：输出和输入一模一样，也是单位斜坡，$e_o=t$。

题目问的是结论（conclusions），只写"输出是 $t$"不够；和有 $C_2$ 时比一比，才看得出 $C_2$ 起什么作用。
有 $C_2$ 时，(iii) 求出的传递函数是 $1+\dfrac{0.5}{s}$，输出的变换是 $\left(1+\dfrac{0.5}{s}\right)\dfrac{1}{s^{2}}=\dfrac{1}{s^{2}}+\dfrac{0.5}{s^{3}}$。
查 (iii) 的变换表，$\dfrac{1}{s^{3}}$ 对应 $\dfrac{t^{2}}{2}$；变换是线性的，常数 0.5 照搬，所以 $\dfrac{0.5}{s^{3}}$ 对应 $0.5\times\dfrac{t^{2}}{2}=0.25t^{2}$。
输出是 $t+0.25t^{2}$，增长得越来越快，离输入越来越远：
![[答案 B 2023 卷 Q2b 斜坡响应.png|520]]
橙线是去掉 $C_2$ 的 $t$，蓝线是有 $C_2$ 的 $t+0.25t^{2}$；$t=4$ s 时分别是 4 和 $4+0.25\times16=8$。
结论：去掉电容，积分作用就没有了，只剩比例，输出照样跟着输入。
实际电路里，两条线都不会无限升高：输出到了电源电压就上不去，叫**饱和**（saturation）。

核对：去掉 $C_2$ 后的增益 1，正是 (iii) 核对过的比例系数 1。
	去掉电容，积分作用没了，只剩比例作用，两者应该一样。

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
- 零点：让 (ii) 的传递函数 $\dfrac{R_4(R_2C_2s+1)}{R_1R_3C_2s}$ 的分子等于零的 $s$ 叫**零点**（zero）。
	$R_4$ 不是零，所以就是 $R_2C_2s+1=0$，$s=-\dfrac{1}{R_2C_2}$；里面也是乘积 $R_2C_2$，同样随温度漂移。
	零点也等于积分系数除以比例系数再取负号：$\dfrac{R_4}{R_1R_3C_2}\div\dfrac{R_2R_4}{R_1R_3}=\dfrac{R_4}{R_1R_3C_2}\cdot\dfrac{R_1R_3}{R_2R_4}=\dfrac{1}{R_2C_2}$。
	所以零点漂移，就是积分作用和比例作用之间的比例变了。

题目的动词是 evaluate，好的、差的都写，最后一句总评。
总评：只做到一部分温度补偿。
改进：比例系数靠电阻之比，换成温度系数（温度每升高 1 °C，数值变化的比例）相同的配对电阻。
	积分系数和零点里有 $R_1C_2$、$R_2C_2$，电阻本身和电容都要选随温度变化小的。

核对：(ii) 的传递函数由比例系数和积分系数两个数决定，零点是两者之比再取负号；三个都判断过是比值还是乘积，没有漏。
	分母里的 $s$ 让极点（分母等于零的 $s$）固定在 0，不含元件的数值，不受温度影响。

> [!success] 考场答案 (v)，2 分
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

几条支路接在一起的点叫**节点**（node）。要列电流方程的是图里标了字母的 A、B 两个。
	输出端不列：运放的输出端能供给需要的任何电流，在那里列电流方程，只会多出一个未知的电流。地是 0 V，也不用列。
节点 B 就在运放的反相端上，它前面还多了一个节点 A。
反相接法要求输入只经一个 $Z_i$ 进反相端、反相端只经一个 $Z_f$ 接回输出。
	这样流过 $Z_i$ 的电流才全部流过 $Z_f$。
这里输入电流到 A 点就分成三路：经 $C_1$ 到地、经 $R_3$ 到输出、经 $R_2$ 到反相端，不是这个样子，所以不能直接套 $-\dfrac{Z_f}{Z_i}$。
办法是**节点法**（node analysis），只用两句话：
- 流进一个节点的电流，等于流出这个节点的电流，这是**基尔霍夫电流定律**（Kirchhoff's current law，KCL）。
- 一条支路的电流，等于（箭尾的电压 − 箭头的电压）÷ 阻抗，电压都从地（0 V）量起。
	电容那一条也可以不用阻抗，直接用 $i=C\dfrac{\mathrm{d}v}{\mathrm{d}t}$，$v$ 是电容两端的电压差（箭尾那一端减箭头那一端）。
	变换以后两种写法一样：零初始条件下（电容一开始没有电压），$i=C\dfrac{\mathrm{d}v}{\mathrm{d}t}$ 变换成 $I=Cs\,V$；$V$ 除以电容的阻抗 $\dfrac{1}{Cs}$，也是 $V\div\dfrac{1}{Cs}=Cs\,V$。

![[答案 B Tutorial B Q1 两个节点.png]]
橙色是节点 A 的四个电流，$i_1$ 流进，$i_2$、$i_3$、$i_4$ 流出。
蓝色是节点 B，$i_4$ 流进，$i_5$ 流出；B 上还有一条路通进运放的反相端，那一路电流是零（输入端不取电流），所以只有这两个。

**(i)** 写理想运放的两条规则（题目叫 characteristics，特性）：
- 输入端的阻抗无穷大（infinite input impedance），所以输入端不取电流。
- 放大倍数无穷大，接成负反馈时两个输入端电压相等；这个电路里 $C_2$ 从输出接回反相端，就是负反馈。同相端接地，所以 $e_B=0$。
	英文答案里的 open-loop gain，是运放不接反馈时自己的放大倍数，和整个电路的增益（输出除以输入）不同。

**(ii)** 五个电流逐条套"箭尾减箭头，再除以阻抗"，节点 B 是虚地，$e_B=0$。
变换以后的量用大写（变换以后的式子叫写在 $s$ 域，s-domain）：$E_A$、$E_o$、$I_3$、$I_5$ 是 $e_A$、$e_o$、$i_3$、$i_5$ 的变换，下面变换时都取零初始条件。
- $i_1$：从输入经 $R_1$ 流到 A，$i_1=\dfrac{e_i-e_A}{R_1}$。
- $i_2$：从 A 经 $R_3$ 流到输出，$i_2=\dfrac{e_A-e_o}{R_3}$。
- $i_3$：从 A 经 $C_1$ 流到地，电容两端的电压是 $e_A-0$，$i_3=C_1\dfrac{\mathrm{d}e_A}{\mathrm{d}t}$，变换后 $I_3=C_1s\,E_A$。
- $i_4$：从 A 经 $R_2$ 流到 B，$i_4=\dfrac{e_A-e_B}{R_2}=\dfrac{e_A}{R_2}$。
- $i_5$：从 B 经 $C_2$ 流到输出，电容两端的电压是 $e_B-e_o=-e_o$，$i_5=C_2\dfrac{\mathrm{d}(e_B-e_o)}{\mathrm{d}t}=-C_2\dfrac{\mathrm{d}e_o}{\mathrm{d}t}$，变换后 $I_5=-C_2s\,E_o$。

$i_5$ 的箭尾是 0 V，箭头是 $e_o$，所以带负号；漏掉这个负号，后面全错。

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

核对：拿传递函数在 $s=0$ 的值，和"输入不变、电路停稳以后，输出除以输入"比较。
	B1"从运动方程到传递函数"那一小节讲过：令 $s=0$，变换后的式子正好就是停稳后的式子，所以两个比值应该一样。
	分母的两个根 $-0.1$、$-2$ 都是负数；题目 A 的 A4 讲过，每个根 $p$ 给输出带来一项 $e^{pt}$，这里是 $e^{-0.1t}$、$e^{-2t}$，都会衰减到零，电路最后停得下来。
停稳以后各处电压都不变，电容的电流 $C\dfrac{\mathrm{d}v}{\mathrm{d}t}$ 是零，电容相当于断开，$i_3$、$i_5$ 都是零。
	$s=0$ 时电容的阻抗 $\dfrac{1}{Cs}$ 是无穷大，说的是同一件事。
节点 B 上 $i_4=i_5=0$，$R_2$ 上没有电流，两端电压相等，$e_A=e_B=0$。
节点 A 上的 $i_1=i_2+i_3+i_4$ 只剩 $i_1=i_2$：$\dfrac{e_i-0}{R_1}=\dfrac{0-e_o}{R_3}$。
两边乘 $R_3$，得 $\dfrac{R_3}{R_1}e_i=-e_o$；再除以 $e_i$，得 $\dfrac{e_o}{e_i}=-\dfrac{R_3}{R_1}=-\dfrac{10^{6}}{10^{5}}=-10$。
(v) 的式子在 $s=0$ 时是 $-\dfrac{2}{0.2}=-10$，对得上。

> [!success] 考场答案
> (i) 理想运放的两条特性（1 分）：
> - **Infinite open-loop gain**: with negative feedback the two inputs are at the **same voltage**, so here $e_B=0$ (**virtual earth**).
> - **Infinite input impedance**: **no current flows into the inputs**, so all of $i_4$ continues as $i_5$.
>
> (ii) 五个电流（7 分）：
> - Each current equals (**voltage at the tail of the arrow − voltage at its head**) divided by the **impedance** (in the $s$-domain); here $e_B=0$.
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

这一题的电路就是 (a) 的电路，数值是 $R_1=R_2=100$ kΩ、$R_3=1$ MΩ、$C_1=10$ μF、$C_2=5$ μF：
![[答案 B Tutorial B Q1 两个节点.png|520]]
(v) 求出 $\dfrac{E_o}{E_i}=-\dfrac{2}{s^{2}+2.1s+0.2}=-\dfrac{2}{(s+0.1)(s+2)}$。
传递函数的分母等于零的 $s$ 叫**极点**（pole），这里是 $-0.1$ 和 $-2$。

**(b)** 题目问实际做这个电路时要考虑什么，写三条，每条都联系这个电路的具体数值。

第一条，电容的误差和温漂。
- 5 μF、10 μF 这么大的电容，常用的是**电解电容**（electrolytic capacitor）：体积小、价格低、容量大。
	但它的标称值（外壳上标的数值）可能差 ±20 %，数值随温度变，还有少量漏电。
	电解电容还分正负极，接反会坏；输入有正有负时，$C_2$ 两端的电压 $e_B-e_o=-e_o$、$C_1$ 两端的电压 $e_A$ 都可正可负，不适合用分正负极的电容。
- 极点由电阻、电容一起决定。(iv) 的分母是 $R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1$。
	除以 $R_1$（让常数项变成 1）：$R_2R_3C_1C_2s^{2}+C_2\left(R_2+R_3+\dfrac{R_2R_3}{R_1}\right)s+1$。
	$s^{2}$、$s$ 的系数都是电阻乘电容的组合；电容不准，极点就偏离设计时算出的 $-0.1$ 和 $-2$。
- 对策：极点由电阻、电容一起决定，两样都要选准的：误差小的电阻，和误差小、不分正负极、随温度变化小的薄膜电容（film capacitor）。

第二条，运放不理想，而电阻很大。
- 实际的运放输入端有一点点电流流进去，叫偏置电流（input bias current），记作 $I_b$。
	按节点法算它造成的误差：只看直流（各处不变），电容相当于断开，输入接地（$e_i=0$）。
	节点 B：$C_2$ 断开，流进运放的 $I_b$ 只能由 $R_2$ 供给，$i_4=\dfrac{e_A-e_B}{R_2}=I_b$；B 是虚地（$e_B=0$），所以 $e_A=I_bR_2$。
	节点 A 的电流方程是 $i_1=i_2+i_3+i_4$：$e_i=0$，$i_1=-\dfrac{e_A}{R_1}$；$i_2=\dfrac{e_A-e_o}{R_3}$；$C_1$ 断开，$i_3=0$；$i_4=I_b$。
	所以 $-\dfrac{e_A}{R_1}=\dfrac{e_A-e_o}{R_3}+I_b$；两边乘 $R_3$：$-\dfrac{R_3}{R_1}e_A=e_A-e_o+I_bR_3$。
	移项：$e_o=e_A\left(1+\dfrac{R_3}{R_1}\right)+I_bR_3$；代入 $e_A=I_bR_2$，得 $e_o=I_b\left(R_2+R_3+\dfrac{R_2R_3}{R_1}\right)$。
	数值：$R_2=0.1$ MΩ，$R_3=1$ MΩ，$\dfrac{R_2R_3}{R_1}=\dfrac{0.1\times1}{0.1}=1$ MΩ，所以 $e_o=I_b\times(0.1+1+1)\ \text{M}\Omega=I_b\times2.1\ \text{M}\Omega$。
	$R_2$、$R_3$ 越大，误差越大：例如 $I_b=100$ nA 时，输入为零，输出却有 $0.21$ V。
- 两个输入端之间也差一点点电压，叫失调电压（offset voltage），记作 $V_{os}$：反相端的电压是 $V_{os}$，不是 0。
	偏置电流的误差上一条单独算过，这里先不计偏置电流，只看失调电压；两种误差最后相加。
	同样只看直流、输入接地：$C_2$ 断开，输入端不取电流，$R_2$ 上没有电流，$e_A=V_{os}$。
	节点 A：$i_3=0$、$i_4=0$，只剩 $i_1=i_2$：$-\dfrac{V_{os}}{R_1}=\dfrac{V_{os}-e_o}{R_3}$。
	两边乘 $R_3$：$-\dfrac{R_3}{R_1}V_{os}=V_{os}-e_o$，移项得 $e_o=V_{os}\left(1+\dfrac{R_3}{R_1}\right)=11V_{os}$。
	这个倍数只由电阻之比决定，和电阻大小无关。

第三条，输出会饱和。
- $s=0$ 时输出除以输入叫**直流增益**（DC gain），就是上面核对出的 −10。
- 输入不变或变化很慢时，输出的大小是输入的 10 倍（符号相反）；输入超过电源电压的十分之一，输出就碰到电源电压，不能再变大，就是饱和。

**(c)** 那句话对一半。
先算两个电容都加倍（电容变大）以后，极点怎样变，对的一半、错的一半都要用。
看 (iv) 带字母的分母 $R_1R_2R_3C_1C_2s^{2}+C_2(R_1R_2+R_1R_3+R_2R_3)s+R_1$：
- $s^{2}$ 的系数里有 $C_1C_2$，变成 4 倍。
- $s$ 的系数里只有 $C_2$，变成 2 倍。
- 常数项 $R_1$ 不变。

(v) 的 $s^{2}+2.1s+0.2$，是带字母的分母代入数值、各项同除以 $5\times10^{5}$ 得到的；各项同除一个数，乘 4、乘 2 照样成立。
所以 $s^{2}$ 项乘 4、$s$ 项乘 2，成了 $4s^{2}+4.2s+0.2$。
除以 4（极点不变）得 $s^{2}+1.05s+0.05$；判别式 $1.05^{2}-4\times0.05=1.1025-0.2=0.9025$，开方 0.95，根是 $\dfrac{-1.05\pm0.95}{2}$，即 $-0.05$ 和 $-1$。
所以 $4s^{2}+4.2s+0.2=4(s+0.05)(s+1)$，极点移到 $-0.05$ 和 $-1$，都向 0 靠近了。

先看每个极点给输出带来什么（题目 A 的 A4 讲过，这里用这道题的数再走一遍）。
- 输出的变换拆成部分分式（几个简单分式相加），每个极点带来一项。
	例如传递函数里的 $\dfrac{1}{(s+0.1)(s+2)}$（输出的变换是它乘 $-2$ 再乘输入的变换）。
	遮盖法：遮住 $s+0.1$、代入 $s=-0.1$，得 $\dfrac{1}{-0.1+2}=\dfrac{1}{1.9}$；遮住 $s+2$、代入 $s=-2$，得 $\dfrac{1}{-2+0.1}=-\dfrac{1}{1.9}$。
	所以 $\dfrac{1}{(s+0.1)(s+2)}=\dfrac{1}{1.9}\left(\dfrac{1}{s+0.1}-\dfrac{1}{s+2}\right)$。
	右边通分：$\dfrac{1}{1.9}\cdot\dfrac{(s+2)-(s+0.1)}{(s+0.1)(s+2)}=\dfrac{1}{1.9}\cdot\dfrac{1.9}{(s+0.1)(s+2)}$，回到左边。
- 再查 B3 的表，$\dfrac{1}{s+a}$ 对应 $e^{-at}$：极点 $-0.1$ 带来 $e^{-0.1t}$，极点 $-2$ 带来 $e^{-2t}$。
- 电容加倍以后，极点 $-0.05$ 带来 $e^{-0.05t}$：极点越靠近 0，这一项衰减得越慢。

对的一半：滤噪声（叠在信号上的快速小抖动）更强。
- 输入不变（$s=0$）时，传递函数 $-\dfrac{2}{s^{2}+2.1s+0.2}$ 是 $-\dfrac{2}{0.2}=-10$，输入乘 −10 通过。
- 输入变化很快时，$s$ 很大（题目 A 的 A6：正弦输入时 $s$ 换成 $j\omega$，变化越快，$\omega$ 越大），分母里的 $s^{2}$ 占主导，整个式子趋于零，输入被大大削弱。
- 所以变化慢的（低频的）输入照样通过，变化快的（高频的）输入被削弱，这样的电路叫**低通**（low-pass）。
- 能通过的最快的变化（最高频率）叫**截止频率**（cut-off frequency），从零到截止频率的一段叫**带宽**（bandwidth）。
- 截止频率由离 0 最近的极点决定；下面说的 $s$ 的大小，就是角频率 $\omega$。
	拿因子 $s+0.1$ 看：$\omega$ 比 0.1 小很多时，它约等于 0.1，和 $\omega$ 无关；$\omega$ 比 0.1 大很多时，它的大小约等于 $\omega$，变化越快，分母越大，输出越小。
	所以转折发生在角频率约 0.1 rad/s 的地方。
	另一个因子 $s+2$ 在 $\omega$ 约 0.1 时约等于 2，基本不变，要到 $\omega$ 约 2 才转折；最先转折的是离 0 最近的 $-0.1$。
- 极点越靠近 0，转折越早，截止频率越低。电容加倍，极点从 $-0.1$ 移到 $-0.05$，截止频率降低，确实滤掉更多高频噪声。

错的一半：电路也变慢了。
- 极点从 $-0.1$ 移到 $-0.05$，$e^{-0.1t}$ 变成 $e^{-0.05t}$。
	$e^{-0.1t}$ 在 $0.1t=1$、即 $t=10$ s 时降到 $e^{-1}\approx0.37$；$e^{-0.05t}$ 要到 $t=20$ s。衰减到原来的 37 % 要的时间从 10 s 变成 20 s，电路的响应变慢。
- 这个电路放在一个控制系统的闭环里（例如当控制器），响应变慢，输出就更跟不上输入。
	输入是正弦时，输出的正弦比电容加倍以前晚到得更多，叫**相位落后**（phase lag，也叫滞后；题目 A 的 A6：输出比输入错开的角度叫相位）。
	原因：$s$ 换成 $j\omega$ 以后，$\dfrac{1}{j\omega+a}$ 的角是 $-\arctan\dfrac{\omega}{a}$；极点 $-a$ 越靠近 0，$a$ 越小，落后的角越大。
- 送回去的信号是过时的，纠正来晚了，容易冲过头、来回振荡；题目 A 的 A3、A9 讲过，回路里的滞后越多，越接近不稳定（越摆越大）。
	离不稳定还有多远，叫**稳定裕度**（stability margin）；滞后越多，裕度越小。

critically evaluate 就是两面都写，最后下结论：要在滤噪声和速度之间折中。
	截止频率选在有用信号的最高频率之上一点：再低，会把有用的信号也削掉；高得多，又滤不掉噪声。

核对：两个电容都加倍，分母的 $s^{2}$ 项乘 4、$s$ 项乘 2，相当于把原来分母里的 $s$ 换成 $2s$：$(2s)^{2}+2.1(2s)+0.2=4s^{2}+4.2s+0.2$。
	原来 $s=p$ 时分母为零，现在要 $2s=p$，即 $s=\dfrac{p}{2}$；所以新的极点应该是原来的一半，$-0.05$ 和 $-1$，对得上。

> [!success] 考场答案
> (b) 三条，各 1 分：
> - **Component tolerance and temperature drift**: the poles are set by $RC$ products, and 5–10 μF capacitors are often electrolytic (about ±20 %, polarised, leaky), so the real poles **move away from the design values** $-0.1$ and $-2$; use close-tolerance resistors and non-polarised film capacitors.
> - **Non-ideal op-amp**: the **input bias current** flowing through resistors as large as 1 MΩ gives a DC error at the output (here about $2.1\ \text{M}\Omega$ × bias current), and the **offset voltage** is amplified by about $1+R_3/R_1=11$.
> - **Output saturation**: the DC gain (the value at $s=0$) is $-10$, so the input must stay below about **one tenth of the supply voltage**.
>
> (c) 先承认对的一半，再指出错的一半，最后下结论：
> - **Partly true**: larger capacitors **lower the cut-off frequency**, so more high-frequency noise is removed.
> - **Not always better**: the poles move towards the origin (doubling both $C_1$ and $C_2$ moves them from $-0.1$, $-2$ to $-0.05$, $-1$), so the **bandwidth falls and the response becomes slower**.
> 	Inside a feedback loop the **extra phase lag** brings the loop **closer to instability** (it reduces the stability margin) and makes oscillation more likely.
> - **Conclusion**: the statement is **not valid in general**; the capacitor value is a **trade-off between noise rejection and speed**, chosen so that the cut-off frequency lies just above the highest frequency of the wanted signal.

> 讲义里的详细版：[[B-II 电路与机电系统的数学模型#3.2 反相接法|反相接法]]、[[B-II 电路与机电系统的数学模型#3.4 用运放搭 PID 控制器|用运放搭 PID 控制器]]、[[B-II 电路与机电系统的数学模型#3.5 PID 电路去掉一个电容|去掉一个电容]]、[[B-II 电路与机电系统的数学模型#3.6 温度变了会怎样|温度变了会怎样]]、[[B-II 电路与机电系统的数学模型#2.1 每个节点一条电流方程|节点法]]。

## B4 线性化

2025 卷考过 1 问，5 分：解释线性化的含义，列出步骤。

### 用切线代替曲线

求传递函数靠两件事：一项一项地做拉普拉斯变换（求导换成乘 $s$），再把输出的变换提出来、除以输入的变换（B1）。
方程的每一项都是"常数系数 × 变量（或它的导数）"时才做得到：这样的每一项变换以后是"系数 × $s$ 的几次方 × 变量的变换"，才能把变量的变换提出来。
	系数要是不随时间变的常数；等号右边单独的常数，例如 2025 卷 Q2(a)(vi) 的外力 1 N，当作一个不变的输入，不影响这一条。
这样的方程叫**线性**的。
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

题目要两样：含义和步骤。

**含义**写一句完整的话：在工作点附近、偏差很小时，用切线代替曲线，得到一个线性模型（模型就是描述系统的方程或传递函数）。
"在工作点附近"（operating point）和"偏差小"（small deviations）说的是同一个前提（偏差就是离工作点差多少），两个短语都要出现。
再写式子 $\delta f\approx m\,\delta x$ 和 $m$ 的算法，旁边画一张切线代替曲线的小图（答案框里那张）。
最后写为什么要这样做：传递函数这类方法只能用在线性系统上。

**步骤**是把"切线代替曲线"放进求传递函数的流程，一共六步，按先后记：
1. 列出系统的非线性微分方程（含有 $\ln i$、$\sin\theta$ 这样弯的项）。
2. 输入取工作时的定值（例如输入是只在 0 附近小幅变化的小信号时，取 0），再令方程里所有对时间的导数为零，求工作点。
	没有偏差、系统停在工作点时，各量不随时间变（稳态，steady state），对时间的导数就是零；这时求出的一组值，就是上面切线图里的工作点 A。
3. 把每个变量写成工作点加小偏差，例如 $x=x_0+\delta x$。
4. 用切线换掉弯的那一项：斜率是这一项对它的变量求导、再代入工作点的值。
	所以要先有工作点，才能做这一步。
	把 $\delta f=f(x)-f(x_0)$ 代进 $\delta f\approx m\,\delta x$，得 $f(x)-f(x_0)\approx m\,\delta x$，移项得 $f(x)\approx f(x_0)+m\,\delta x$。
	这就是泰勒级数（Taylor series）展开到一次项（first-order term），英文答案用这个说法。
5. 做拉普拉斯变换（零初始条件）。
6. 整理成传递函数，输入、输出都是偏差量。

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

按课件的电路重画如下，题目文字里没写的 1 H 电感和 20 V 电池都在电路图里：
![[答案 B 非线性电阻电路.png]]
左边：电感 1 H、非线性电阻 $r$、20 V 电池、小信号源 $v(t)$ 串成一圈，电流 $i(t)$ 顺时针流。
$v(t)$ 只在 0 附近小幅变化，叫小信号（small-signal）。
右边：电阻的电压 $v_r$ 随电流 $i$ 变化的曲线；红点是工作点，蓝线是切线，标出的 14.78 A、0.677 V/A 由下面第 2、4 步算出。

照上面的六步做一遍：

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

核对：拿传递函数在 $s=0$ 的值，和"小信号 $v$ 保持不变、电路停稳以后，电感电压除以 $v$"比较。
	B1"从运动方程到传递函数"那一小节讲过：令 $s=0$，变换后的式子正好就是停稳后的式子，所以两个比值应该一样。
	这里的方程是第 4 步得到的 $\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}+0.677\,\delta i=v$，输出是 $v_L=\dfrac{\mathrm{d}(\delta i)}{\mathrm{d}t}$；停稳以后导数为零，所以 $v_L=0$。
$s=0$ 时传递函数是 $\dfrac{0}{0+0.677}=0$。
传递函数的极点是 $-0.677$（题目 A 的 A4：极点 $p$ 给输出带来一项 $e^{pt}$），所以 $v$ 不变时，$e^{-0.677t}$ 那一项衰减到零，电流最后也不变。
电流不变，电感上的电压 $L\dfrac{\mathrm{d}i}{\mathrm{d}t}$ 是零，比值是 0，对得上。
另外，最后的式子里如果还有 20，就是第 4 步忘了抵消。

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

3 分写三句：是什么，怎么做，什么时候用。

怎么做，看还是那辆车的例子：
![[B-I 系统辨识.png]]
左边 estimation data 是用来定参数的一组数据，右边 validation data 是用来检验的另一组；上排橙线是输入的力 $f$，下排黑点 measured 是测到的车速，蓝线 model 是传递函数算出的车速。

左边：给车加 500 N 的力，记下车速。
车速先快后慢地升，最后停在一个值上。
分母是 $s$ 的一次式的传递函数（叫一阶系统）正是这个样子，所以选 $\dfrac{K}{\tau s+1}$：$K$ 叫增益（这里不是 B1 的弹簧常数），$\tau$ 叫时间常数。
	它和第一条路的 $\dfrac{1}{ms+b}$ 是同一种：分子、分母同除以 $b$，得 $\dfrac{1/b}{(m/b)s+1}$，就是 $K=\dfrac{1}{b}$、$\tau=\dfrac{m}{b}$。
	为什么是这个样子：恒力 500 N 是 500 倍的单位阶跃，变换是 $\dfrac{500}{s}$（B3 的表）。
	车速的变换是 $V=\dfrac{K}{\tau s+1}\cdot\dfrac{500}{s}$；$\tau s+1=\tau\,(s+1/\tau)$，分子、分母同除以 $\tau$，得 $V=\dfrac{500K/\tau}{s\,(s+1/\tau)}$。
	拆成部分分式：$\dfrac{1/\tau}{s\,(s+1/\tau)}=\dfrac{1}{s}-\dfrac{1}{s+1/\tau}$；右边通分是 $\dfrac{(s+1/\tau)-s}{s\,(s+1/\tau)}=\dfrac{1/\tau}{s\,(s+1/\tau)}$，回到左边。
	所以 $V=500K\left(\dfrac{1}{s}-\dfrac{1}{s+1/\tau}\right)$。
	查 B3 的表逐项变回时间：$\dfrac{1}{s}$ 对应 1，$\dfrac{1}{s+1/\tau}$ 对应 $e^{-t/\tau}$（表里的 $a$ 取 $\dfrac{1}{\tau}$），得 $v=500K\left(1-e^{-t/\tau}\right)$。
	开始时指数项变得快，车速升得快，越往后越慢，最后停在 $500K$。

$K$ 和 $\tau$ 就能从左边的曲线上读，读法画在下图里：
![[B-I 从数据读出 K 和时间常数.png|520]]
- 时间很长以后，$e^{-t/\tau}$ 变成零，车速停在 $500K$。
	黑点最后停在约 10 m/s（橙色虚线），所以 $K=\dfrac{10}{500}=0.02$。
- $t=\tau$ 时，$e^{-1}\approx0.37$，$1-e^{-1}\approx0.63$，车速约升到最后的 63 %，也就是 6.3 m/s。
	黑点升到 6.3 m/s 用了约 20 s（绿色虚线），所以 $\tau=20$ s。

再微调这两个数，直到蓝线穿过黑点，这一步叫**拟合**（fit）；常用的标准是让测到的点和蓝线之差的平方加起来最小。

验证用的是开头那张图的右边，再看一次：
![[B-I 系统辨识.png]]
右边：换一组没用过的输入再测一次（先 800 N，40 s 后降到 300 N），参数不改，蓝线仍然穿过黑点，说明模型可用。
这一步叫**验证**（validate），最容易漏写。
用同一组数据拟合，又用同一组数据检验，看不出模型换一种输入还准不准，所以要另一组数据。

> [!success] 考场答案
> - **System identification** is the process of **building a mathematical model of a system from measured input–output data**, instead of deriving it from physical laws.
> - **Procedure**: apply a **known test input** (for example a step), **record the output**, choose a **model structure** (for example first order), **estimate the parameters** that best fit the data, and **validate** the model with a second set of data.
> - It is used when the **physics is too complex** or the **parameters are unknown**; the model is then used for simulation and controller design.

### 课件讨论题：便携呼吸机里哪两个子系统应当建模

> A biomedical engineering company is developing a portable ventilator for use in emergency and remote healthcare environments.
> The ventilator must deliver precise airflow to a patient while maintaining reliable operation and efficient battery usage.
> Before developing a control system for the ventilator, engineers must create mathematical models of the system.
> Identify two subsystems that should be modelled mathematically and explain why modelling each subsystem is important for controller design and overall system performance.

题干给了三个要求：气流要准（precise airflow）、运行可靠（reliable operation）、电池要省（efficient battery usage）。
第一个和第三个正好对应两个子系统；运行可靠是对整台机器的要求，两个模型都为它服务：
- 气流要准 → 电动机和风机：气流是风机（blower，把空气吹进病人气道的扇叶）吹出来的，风机由电动机带着转。
- 电池要省 → 电池。

![[答案 B 呼吸机的两个子系统.png]]
图里电池给电动机电压 $v_b$，电动机从电池取电流 $i_a$；控制器发来的控制信号（control signal）决定电动机转多快；风机吹出气流 $q$，送进病人的气道和肺（airway, lungs）。
	控制信号通常定的是加到电动机上的电压占电池电压的比例（占空比）：电动机得到的电压 = 这个比例 × 电池电压 $v_b$。

每个子系统写三句：模型的输入、输出是什么；设计控制器时拿它做什么；对整台机器有什么好处。
- 电动机和风机：输入是加在电动机上的电压（控制信号乘电池电压得到的那个电压），输出是转速和气流。
	设计控制器时，有了这个模型（传递函数），就能按题目 A 的方法选控制器把误差放大的倍数（增益）。
	题目 A 的 A4：闭环极点的实部都为负才稳定，极点越靠左响应越快；A8：Routh 阵列不求根，由特征多项式的系数就能算出增益在什么范围内稳定。
	目标是让气流快速跟上要求的呼吸波形，不冲过头（超调，overshoot），整个控制系统也稳定（不越摆越大）。
	对整机：造实物之前就能仿真（simulation，用模型在计算机上算出响应）。
	仿真里可以加上病人气道变化这类扰动（disturbance，不受控制器支配、却会改变输出的东西）。
- 电池：输入是电动机取的电流，输出是端电压和剩余电量（state of charge）。
	设计控制器时：电池放电越多，或者电动机取的电流越大，电池电压就越低。
	电池有内阻，电流越大，内阻上降掉的电压越多。
	电池电压一降，同样的控制信号给电动机的电压就小，电动机转得慢一些，吹出的气流少一些。
	也就是气流对控制信号的比值变小了。
	整个回路的增益（从控制信号到气流、再回到控制器，绕一圈的放大倍数）跟着变小。
	回路增益变小，同样大的误差产生的纠正也变小，气流跟得慢，停稳后剩的误差也大（题目 A 的 A3：增益越大，扰动和误差压得越小）。
	所以控制器要把回路增益补回来（例如测出电池电压，电压低了就把控制信号调大），气流才准。
	对整机：用电池模型预测还能用多久，据此降低功耗，电量低时及时报警。

最后补一句两个子系统互相影响：电池有内阻，电动机取的电流越大，内阻上降掉的电压越多，端电压就越低；电池电压又决定电动机转多快，所以要放在一起仿真。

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
