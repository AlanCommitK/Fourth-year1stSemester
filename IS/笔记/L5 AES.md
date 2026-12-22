---
chapter: L5
status: 已完成
---

# L5 AES

> [!info] 这一讲讲什么
> 上一讲的 DES 每轮只加工半个分组，56 位密钥、64 位分组也都不够用了；接替 DES 的 AES（Advanced Encryption Standard，高级加密标准）每一轮都对整个 128 位分组做四步变换。
> 这一讲拿同一块 16 字节的数据，先排成状态矩阵，再按数据经过的先后把四步逐一手算，然后看四步合起来怎样产生雪崩效应，最后看不用 Feistel 结构要付什么代价。
> 考过三问共 15 分：第 3 节 AddRoundKey 4 分、第 5 节 ShiftRows 7 分（都在模拟卷），8.1、8.2 AES 的雪崩效应与缺了雪崩的风险 4 分（2023 卷）。
> 标着"没有考过"的折叠块可以跳过，不影响后面。

## 1 为什么要换掉 DES

[[L4 分组密码与 DES|L4]] 的 DES（Data Encryption Standard，数据加密标准）分组 64 位、密钥 56 位，用 16 轮 Feistel 结构。
到 AES 出现时，DES 有四个问题：
1. **密钥太短**（L4 讲过）：56 位的密钥已经能被穷举（穷举，brute force：把可能的密钥逐个试）。
2. **分组太小**：64 位的分组只有 $2^{64}$ 种取值，同一把密钥加密到约 $2^{32}$ 个分组（约 34 GB）时，出现两个相同密文分组的机会已近四成；相同的密文分组会泄露对应明文之间的关系。
	道理和"23 个人里有两人同一天生日的机会过半"一样：取值有 $N$ 种时，随机取约 $\sqrt{N}$ 个就容易撞上。
3. **三重 DES 只是权宜之计**（L4 讲过）：三重 DES（Triple DES，3DES）把 DES 连做三遍，慢到三分之一，分组仍是 64 位。
4. **在软件里慢**：DES 有大量逐位的置换，在硬件里只是换几根导线，在通用处理器上却要一位一位地挪。

四个问题都不是算法本身被攻破（L4 讲过），而是密钥长度、分组长度和速度跟不上时代。
接替 DES 的算法叫 **AES**（Advanced Encryption Standard，高级加密标准）。

> [!note]- 没有考过：AES 是怎么选出来的
> AES 由公开竞赛选出：征集要求、每个候选算法的设计和设计理由、互相攻击的结果全部公开，经过几年的公开分析才定下来。
> 这样的公开竞赛，是把柯克霍夫原则（Kerckhoffs's principle：除了密钥，算法的一切都可以公开）做成了制度；DES 当年在封闭环境里设计，S 盒的设计准则多年保密，一直有人怀疑里面藏了后门。

## 2 AES 的骨架

### 2.1 分组永远是 128 位

AES 一次加密一个 128 位（16 字节）的分组。
加密要走好几轮，每一轮结束时都要混进一把**轮密钥**（round key，L4 里也叫子密钥，和分组一样是 128 位），第 1 轮开始之前还要先混进一把，所以轮密钥比轮数多一把。
所有轮密钥都由**主密钥**（master key，用户手里的那把密钥）算出来，算法叫密钥扩展；算出来的一长串叫扩展密钥，按**字**（word）来数，AES 里一个字是 4 个字节，即 32 位。
主密钥有三种长度，轮数随密钥长度变：

| | AES-128 | AES-192 | AES-256 |
| --- | --- | --- | --- |
| 主密钥（位 / 字节 / 字） | 128 / 16 / 4 | 192 / 24 / 6 | 256 / 32 / 8 |
| 分组（位 / 字节 / 字） | 128 / 16 / 4 | 128 / 16 / 4 | 128 / 16 / 4 |
| 轮数 | 10 | 12 | 14 |
| 轮密钥（把） | 11 | 13 | 15 |
| 扩展密钥（字 / 字节） | 44 / 176 | 52 / 208 | 60 / 240 |

^l5-params

表里只有密钥长度和轮数在变，分组永远是 128 位，所以 AES-256 的 256 说的是密钥。
扩展密钥的字数是 $4\times(\text{rounds}+1)$：一把轮密钥是 4 个字，AES-128 有 11 把，共 44 个字。

AES-256 的密钥比 AES-128 长一倍，要穷举的密钥数却是 $2^{256}/2^{128}=2^{128}\approx3.4\times10^{38}$ 倍，不是两倍；两种都远超穷举的能力，选哪种主要看政策要求和数据要保密多少年。

> [!note]- 没有考过：密钥更长，为什么轮数也要更多
> 抵挡穷举靠的是密钥长度；轮数防的是比穷举更快的分析方法。
> L4 讲过定轮数的准则：轮数要多到已知最好的攻击比穷举还费事。
> 密钥越长，这道门槛（穷举要试的次数）越高；同时扩展出来的轮密钥更多，攻击者能利用的、彼此相关的轮密钥也更多。
> 所以密钥加长，轮数也跟着加，才能留出同样的安全余量。

### 2.2 状态矩阵：16 个字节按列填

AES 的每一步都在一个 4×4 的字节矩阵上做，这个矩阵叫**状态**（state）。
	叫"状态"，是因为这个矩阵记的是加密做到当前这一步时数据的样子：每一步都在原地改写这个矩阵，做完最后一步，按列读出来就是密文。
本讲的字节一律写成两位十六进制数，一位十六进制正好是 4 位二进制，例如 95 就是 1001 0101。

输入的 16 个字节记作 $\text{in}_0,\text{in}_1,\dots,\text{in}_{15}$，**按列填**（column-major）进状态：前 4 个字节从上到下填第 0 列，接下来 4 个填第 1 列，依此类推（the first four bytes fill the first column, not the first row）。
全讲一直用同一块数据，明文的 16 个字节依次是 32 43 F6 A8 88 5A 30 8D 31 31 98 A2 E0 37 07 34：
![[L5 状态矩阵按列填.png|560]]
同一种颜色是同一组 4 个字节，也就是状态里的同一列；输入字节下面的小数字是序号。
记状态第 $r$ 行、第 $c$ 列的字节为 $s_{r,c}$（$r$、$c$ 都从 0 数到 3），按列填就是：
$$
s_{r,c}=\text{in}_{\,r+4c}
$$
^l5-state-rule

反过来，第 $n$ 个字节落在第 $n\bmod4$ 行、第 $\lfloor n/4\rfloor$ 列，例如 $\text{in}_6=\mathtt{30}$ 在第 2 行第 1 列。
	$\bmod$ 是取余数，$\lfloor\ \rfloor$ 是向下取整。
主密钥也按同样的办法排成 4×4 矩阵，密钥矩阵的四列就是四个字，记作 $w_0,w_1,w_2,w_3$。
例子用的主密钥是 2B 7E 15 16 28 AE D2 A6 AB F7 15 88 09 CF 4F 3C，所以 $w_0$ = 2B 7E 15 16，竖着放在密钥矩阵的第 0 列。

> [!warning] 最常见的错：按行填
> 错：把字节串从左往右沿着第 0 行写，第 0 行成了 32 43 F6 A8。
> 对：前 4 个字节填第 0 列。
> 填好以后自查：第 0 行应当是 $\text{in}_0,\text{in}_4,\text{in}_8,\text{in}_{12}$，即 32 88 31 E0。
> 状态排错了，后面每一步的算术照样做得下去、看着也都对，结果却全错；AES 题的答卷里，最常见的错就是这一处，按行移位的 ShiftRows 受影响最直接。

^l5-state

### 2.3 一轮里的四步各管什么

L4 讲过香农（Shannon）给分组密码定的两个目标：**扩散**（diffusion）让明文每一位的影响摊到很多密文位上，**混淆**（confusion）让密钥和密文的关系尽量复杂，靠非线性的代换。
AES 的每一轮由四步组成，每一步只做一件简单的事，合起来完成这两个目标：

| 步骤 | 做什么 | 改字节的值还是位置 | 作用 |
| --- | --- | --- | --- |
| **SubBytes**（字节代换） | 16 个字节各自查同一张表（S 盒），换成另一个字节 | 值 | 唯一的非线性步骤，提供混淆 |
| **ShiftRows**（行移位） | 第 $r$ 行循环左移 $r$ 个字节（左边移出的补到右边） | 位置 | 把字节搬到别的列，提供扩散 |
| **MixColumns**（列混合） | 每一列乘一个固定矩阵，一列的四个字节搅在一起 | 值 | 一列里每个字节都影响整列，提供扩散 |
| **AddRoundKey**（轮密钥加） | 状态和轮密钥逐位异或 | 值 | 唯一用到密钥的一步 |

^l5-four-steps

SubBytes 本身不带密钥，只提供非线性；SubBytes 和 AddRoundKey 一轮轮交替以后，密钥和密文的关系才变得复杂，表里说 SubBytes 提供混淆，就是这个意思。

**代换**（substitution）改字节的值、不改位置，**置换**（permutation）改位置、不改值，ShiftRows 就是一个置换。
	和 L3 古典密码里的代换密码（换字母）、换位密码（打乱字母顺序）是同样两件事，单位从字母换成了字节。

L4 的 Feistel 结构每轮把分组分成左右两半：右半送进轮函数 F，F 的输出异或到左半上，右半自己原样传下去，成为下一轮的左半。
AES 每一轮都对整个分组先代换、再换位和混合、再加轮密钥，这种结构叫**代换–置换网络**（substitution–permutation network，SPN）。
AES 不是 Feistel 结构（AES is a substitution–permutation network, not a Feistel cipher）。 ^l5-spn

### 2.4 一次加密的全貌

AES-128 加密一个分组的流程：
![[L5 AES-128 的总体结构.png|560]]
左边是数据经过的各步，右边的密钥扩展把主密钥算成 44 个字，每次 AddRoundKey 取其中 4 个作为这一次的轮密钥。
从上往下：
1. 明文排成状态以后，先和 $w_0$–$w_3$（就是主密钥本身）做一次 AddRoundKey。
2. 第 1 到第 9 轮，每轮依次做 SubBytes、ShiftRows、MixColumns、AddRoundKey 四步，第 $j$ 轮用 $w_{4j}$–$w_{4j+3}$。
3. 第 10 轮少了 MixColumns（图里的虚线框），只有三步。
4. 一共做 11 次 AddRoundKey，正好用完 44 个字；最后的状态按列读出来，就是密文。

^l5-structure

密钥要在第 1 轮之前先加一次：第 1 轮的前三步都不带密钥，谁都能把这三步倒回去，密钥不先加进来，第 1 轮就等于白做。
最后一轮为什么可以省掉 MixColumns，9.2 讲。

## 3 AddRoundKey：和轮密钥逐位异或

模拟卷 Q2(a) 考过这一节，4 分。

AddRoundKey 把状态的 128 位和轮密钥的 128 位逐位**异或**（bitwise XOR；XOR 是 exclusive OR，两位相同得 0，不同得 1）。
轮密钥也排成 4×4 矩阵，每一列是一个字，所以同一件事有两种看法：
- 按字节看：状态的每个字节，和轮密钥同一位置的字节异或（byte-level）；
- 按列看：状态的每一列 4 个字节，和轮密钥的一个字异或（column-wise：one State column XOR one round-key word）。

^l5-ark-def

例：第 1 轮之前那一次 AddRoundKey，轮密钥就是 $w_0$–$w_3$：
![[L5 AddRoundKey.png|560]]
蓝色的一列演示按列看：明文状态第 0 列 32 43 F6 A8 和 $w_0$ = 2B 7E 15 16 逐字节异或，得 19 3D E3 BE。
手算异或时，按十六进制位分开算最快，一位十六进制就是 4 位二进制：
$$
\mathtt{3}\oplus\mathtt{2}=0011\oplus0010=0001=\mathtt{1},\qquad
\mathtt{2}\oplus\mathtt{B}=0010\oplus1011=1001=\mathtt{9}
$$
所以 $\mathtt{32}\oplus\mathtt{2B}=\mathtt{19}$。

AddRoundKey 有下面四个性质：
- **唯一用到密钥的一步**（the only step that uses the key）：另外三步都是公开的固定运算。
- **自己就是自己的逆**（its own inverse）：$(s\oplus k)\oplus k=s$，用同一把轮密钥再做一次就撤销了，解密时不用另写一个逆运算。
- **计算量极小**：异或是一条指令，AES-128 每个分组做 11 次也不拖慢速度。
- **单独用不安全**：只做 AddRoundKey，就是 [[L3 古典密码与密码分析|L3]] 的 Vernam 密码（明文和密钥逐位异或），而且每个分组都用同一把密钥；拿到一对明文和密文，异或一下就得到密钥。
	AES 的强度来自夹在 AddRoundKey 前后的另外三步。

^l5-ark

## 4 SubBytes：查 S 盒

### 4.1 查表：高 4 位定行，低 4 位定列

**S 盒**（S-box，substitution box，代换盒）是一张 16×16 的字节表。
SubBytes 把状态的 16 个字节各自独立地换成表里的值：输入字节的高 4 位（左边那位十六进制数）是行号，低 4 位（右边那位）是列号。
例：19 查第 1 行、第 9 列，得 D4：
![[L5 S 盒.png|700]]
灰色的是第 1 行和第 9 列，两者交叉、加了框的格子就是 D4。
考试要求会查这张表，不要求会造。

对状态的 16 个字节逐个查表，就是 SubBytes。
接着第 3 节的结果做：
$$
\begin{bmatrix}\mathtt{19}&\mathtt{A0}&\mathtt{9A}&\mathtt{E9}\\ \mathtt{3D}&\mathtt{F4}&\mathtt{C6}&\mathtt{F8}\\ \mathtt{E3}&\mathtt{E2}&\mathtt{8D}&\mathtt{48}\\ \mathtt{BE}&\mathtt{2B}&\mathtt{2A}&\mathtt{08}\end{bmatrix}
\xrightarrow{\ \text{SubBytes}\ }
\begin{bmatrix}\mathtt{D4}&\mathtt{E0}&\mathtt{B8}&\mathtt{1E}\\ \mathtt{27}&\mathtt{BF}&\mathtt{B4}&\mathtt{41}\\ \mathtt{11}&\mathtt{98}&\mathtt{5D}&\mathtt{52}\\ \mathtt{AE}&\mathtt{F1}&\mathtt{E5}&\mathtt{30}\end{bmatrix}
$$
^l5-subbytes

整个 AES 只有这一张 S 盒：16 个字节、每一轮、三种密钥长度都用这一张，表里没有密钥。
S 盒也不保密：表里每个值都由一个公开的公式算出来，谁都能复算，没有地方藏后门。

### 4.2 四步里唯一的非线性步骤

L4 讲过**线性**（linear）的意思：每一位输出都只是若干位输入（再加上常数）的异或，例如重排位置、异或密钥；线性的操作叠多少层还是线性的，整个密码若是线性的，几对明文和密文就能列方程解出密钥。
检验一个变换 $f$ 是不是线性，看它对任意两个输入 $a$、$b$ 是否满足：
$$
f(a\oplus b)\oplus f(0)=f(a)\oplus f(b)
$$
$f(0)$ 是输入全 0 时的输出，加在左边是为了抵掉 $f$ 里的常数；没有常数时 $f(0)=0$，式子就是 $f(a\oplus b)=f(a)\oplus f(b)$。
	和信号与系统里的线性（叠加性）是同一个意思，只是"相加"换成了异或。
S 盒不满足这个式子：取 $a=\mathtt{01}$、$b=\mathtt{02}$，左边 $S(\mathtt{03})\oplus S(\mathtt{00})=\mathtt{7B}\oplus\mathtt{63}=\mathtt{18}$，右边 $S(\mathtt{01})\oplus S(\mathtt{02})=\mathtt{7C}\oplus\mathtt{77}=\mathtt{0B}$，两边不等，所以 SubBytes 是**非线性**的（non-linear）。
AES 的四步里只有 SubBytes 是非线性的：ShiftRows、MixColumns 满足 $f(a\oplus b)=f(a)\oplus f(b)$（讲到时会看到），AddRoundKey 是异或一个常数（轮密钥）。 ^l5-nonlinear

## 5 ShiftRows：第 r 行循环左移 r 个字节

模拟卷 Q2(c) 考过这一节，7 分：说明 ShiftRows 的过程，并对给出的状态做 ShiftRows。

### 5.1 怎么移

ShiftRows 只改字节的位置，不改字节的值，是一个置换。
规则只有一条，第 $r$ 行**循环左移**（circular left shift）$r$ 个字节（row r is rotated left by r bytes）：
- 第 0 行不动；
- 第 1 行左移 1 个字节；
- 第 2 行左移 2 个字节；
- 第 3 行左移 3 个字节。

^l5-shiftrows-rule

"循环"是说从左边移出去的字节，从右边补回来；第 3 行左移 3 个字节等于右移 1 个，这样想更快。
ShiftRows 移的是状态的行：输入若是一串 16 个字节，要先按列排成状态（2.2）。

例：接着用 SubBytes 的结果：
![[L5 ShiftRows.png|560]]
颜色表示字节在 ShiftRows 之前所在的列，蓝、绿、黄、紫依次是第 0、1、2、3 列。
逐行看：
- 第 0 行 D4 E0 B8 1E 不动；
- 第 1 行 27 BF B4 41 → BF B4 41 27，27 从左边移出，补到最右；
- 第 2 行 11 98 5D 52 → 5D 52 11 98，前两个字节移到后面；
- 第 3 行 AE F1 E5 30 → 30 AE F1 E5，相当于右移 1 个字节，30 补到最左。

^l5-shiftrows-example

移完以后，第 0 行的 4 个字节还在原位，另外 12 个字节都换了列：原来同在第 0 列的 D4、27、11、AE，分别到了第 0、3、2、1 列。

### 5.2 为什么少不了 ShiftRows

MixColumns（下一节）只在一列之内搅拌，SubBytes 和 AddRoundKey 都是一个字节一个字节地做，三步都不会让字节离开自己的列。
没有 ShiftRows，状态的每一列从头到尾只和自己打交道，AES 就拆成了 4 个并排、互不相干的 32 位分组密码。
32 位的分组只有 $2^{32}\approx4.3\times10^9$ 种取值：攻击者选 $2^{32}$ 个明文，让每一列把所有可能的取值都加密一遍，就能为每一列造好一张完整的"明文 → 密文"对照表，以后不用密钥也能解密。
ShiftRows 把每一列的 4 个字节送到 4 个不同的列，下一步的 MixColumns 就把来自不同列的字节搅在一起，四列由此连成一体。
	ShiftRows 只挪位置：两个状态先异或再一起挪，和各自挪好再异或，结果一样，所以 ShiftRows 满足 4.2 的线性。 ^l5-shiftrows-why

## 6 MixColumns：一列的四个字节搅在一起

SubBytes 一个字节一个字节地换值，ShiftRows 只挪位置，这两步都不会让一个字节的值影响别的字节；MixColumns 补上这一环，让一列的 4 个字节互相影响。

### 6.1 字节的加法和乘法：三条规则

MixColumns 要把字节乘 2、乘 3 再加起来。
字节不能按普通整数来乘：$2\times\mathtt{D4}=\mathtt{1A8}$，超出了一个字节；只留低 8 位也不行，$2\times\mathtt{00}$ 和 $2\times\mathtt{80}$ 都成了 00，两个不同的输入得到同一个输出，就再也倒不回去了。
AES 用的是另一套字节运算，结果总还是一个字节，而且每一步都能倒回去。
这套运算叫**有限域** $\mathrm{GF}(2^8)$（finite field，GF 是伽罗瓦域 Galois field 的缩写）：一共 $2^8=256$ 个元素，加减乘除（除以零以外）都能做。
考试要求会用下面三条规则，不要求推导有限域的理论。
这一节和下一节里，$\oplus$ 是异或，$\cdot$ 是 $\mathrm{GF}(2^8)$ 里的乘法：
1. **加法**：就是异或，没有进位，减法和加法是同一个运算。
	例：$\mathtt{57}\oplus\mathtt{83}=0101\,0111\oplus1000\,0011=1101\,0100=\mathtt{D4}$。
2. **乘 2**：左移一位，移出的那一位是 1 就再异或 1B。
	左移是整体往左挪一位、最右补 0、只留 8 位，移出的那一位就是原字节的最高位。
3. **乘 3**：乘 2 再异或原字节，$3\cdot a=(2\cdot a)\oplus a$，因为 $\mathtt{03}=\mathtt{02}\oplus\mathtt{01}$。

^l5-gf-rules

三个例子：
- $2\cdot\mathtt{57}$：57 = 0101 0111，最高位是 0，左移得 1010 1110 = AE，所以 $2\cdot\mathtt{57}=\mathtt{AE}$。
- $2\cdot\mathtt{D4}$：D4 = 1101 0100，最高位是 1，左移得 1010 1000 = A8，再异或 1B：$\mathtt{A8}\oplus\mathtt{1B}=\mathtt{B3}$。
- $3\cdot\mathtt{D4}=(2\cdot\mathtt{D4})\oplus\mathtt{D4}=\mathtt{B3}\oplus\mathtt{D4}=\mathtt{67}$。

> [!warning] 乘 2 的两个常见错
> 错：看左移以后的最高位，决定要不要异或 1B；对：看移出去的那一位，也就是原字节的最高位。
> 错：不管移出去的是什么都异或 1B；对：移出去的是 1 才异或 1B，是 0 就不异或。

> [!note]- 没有考过：1B 是从哪来的
> 把字节的 8 位当成一个多项式的系数，例如 57 = 0101 0111 对应 $x^6+x^4+x^2+x+1$；系数只有 0 和 1，按模 2 相加（$1+1=0$），正好是异或。
> 乘 2 就是乘 $x$，每一项升一次，正好是左移一位；原字节最高位是 1 时，左移会冒出一个 $x^8$ 项。
> AES 规定所有结果都对 $m(x)=x^8+x^4+x^3+x+1$ 取余（$m(x)$ 不能分解成两个更低次多项式的乘积，地位像整数里的质数），取余时 $x^8$ 换成 $x^4+x^3+x+1$，写成二进制就是 0001 1011 = 1B。

> [!note]- 没有考过：S 盒的表是怎么算出来的
> 在 $\mathrm{GF}(2^8)$ 里，每个非零字节 $a$ 都恰好有一个字节 $b$ 使 $a\cdot b=\mathtt{01}$，$b$ 叫 $a$ 的乘法逆元，例如 $\mathtt{95}\cdot\mathtt{8A}=\mathtt{01}$。
> S 盒的每一项分两步算：先求输入字节的乘法逆元（00 没有逆元，就取 00），再做一次固定的仿射变换（把 8 个位按固定规则异或组合，再异或常数 63）。
> 求逆这一步提供非线性；仿射这一步让表里没有输出等于输入的项，例如 $S(\mathtt{00})=\mathtt{63}$。

### 6.2 一列乘一个固定矩阵

MixColumns 对状态的每一列分别做。
一列从上到下的 4 个字节是 $s_{0,c},s_{1,c},s_{2,c},s_{3,c}$，下面省掉列号，写成 $s_0,s_1,s_2,s_3$。
把这一列看成一个向量，乘一个固定的矩阵，乘法和加法都按 6.1 的规则：
$$
\begin{bmatrix}s'_0\\ s'_1\\ s'_2\\ s'_3\end{bmatrix}
=
\begin{bmatrix}\mathtt{02}&\mathtt{03}&\mathtt{01}&\mathtt{01}\\ \mathtt{01}&\mathtt{02}&\mathtt{03}&\mathtt{01}\\ \mathtt{01}&\mathtt{01}&\mathtt{02}&\mathtt{03}\\ \mathtt{03}&\mathtt{01}&\mathtt{01}&\mathtt{02}\end{bmatrix}
\begin{bmatrix}s_0\\ s_1\\ s_2\\ s_3\end{bmatrix}
$$
逐行展开，就是手算时用的四个式子：
$$
\begin{aligned}
s'_0&=2\cdot s_0\oplus3\cdot s_1\oplus s_2\oplus s_3\\
s'_1&=s_0\oplus2\cdot s_1\oplus3\cdot s_2\oplus s_3\\
s'_2&=s_0\oplus s_1\oplus2\cdot s_2\oplus3\cdot s_3\\
s'_3&=3\cdot s_0\oplus s_1\oplus s_2\oplus2\cdot s_3
\end{aligned}
$$
^l5-mixcolumns

记法：矩阵第一行是 02 03 01 01，下面每一行是上一行循环右移一格；所以第 $i$ 个输出里，$s_i$ 乘 2，$s_{i+1}$ 乘 3，另外两个字节乘 1（下标超过 3 就绕回 0）。
4 列用的是同一个矩阵，每一轮也都一样，矩阵是公开的。
	MixColumns 只有乘常数和异或，满足 4.2 的 $f(a\oplus b)=f(a)\oplus f(b)$。

### 6.3 手算一列

例：取 ShiftRows 结果的第 0 列，$(s_0,s_1,s_2,s_3)=(\mathtt{D4},\mathtt{BF},\mathtt{5D},\mathtt{30})$。

第一步，先把每个字节的 2 倍、3 倍算好：

| 字节 | 二进制 | 左移一位 | 移出的位 | 2 倍 | 3 倍（2 倍异或字节本身） |
| --- | --- | --- | --- | --- | --- |
| D4 | 1101 0100 | 1010 1000 = A8 | 1，再异或 1B | B3 | 67 |
| BF | 1011 1111 | 0111 1110 = 7E | 1，再异或 1B | 65 | DA |
| 5D | 0101 1101 | 1011 1010 = BA | 0 | BA | E7 |
| 30 | 0011 0000 | 0110 0000 = 60 | 0 | 60 | 50 |

^l5-mc-double

第二步，代进 6.2 的四个式子：
$$
\begin{aligned}
s'_0&=2\cdot\mathtt{D4}\oplus3\cdot\mathtt{BF}\oplus\mathtt{5D}\oplus\mathtt{30}=\mathtt{B3}\oplus\mathtt{DA}\oplus\mathtt{5D}\oplus\mathtt{30}=\mathtt{04}\\
s'_1&=\mathtt{D4}\oplus2\cdot\mathtt{BF}\oplus3\cdot\mathtt{5D}\oplus\mathtt{30}=\mathtt{D4}\oplus\mathtt{65}\oplus\mathtt{E7}\oplus\mathtt{30}=\mathtt{66}\\
s'_2&=\mathtt{D4}\oplus\mathtt{BF}\oplus2\cdot\mathtt{5D}\oplus3\cdot\mathtt{30}=\mathtt{D4}\oplus\mathtt{BF}\oplus\mathtt{BA}\oplus\mathtt{50}=\mathtt{81}\\
s'_3&=3\cdot\mathtt{D4}\oplus\mathtt{BF}\oplus\mathtt{5D}\oplus2\cdot\mathtt{30}=\mathtt{67}\oplus\mathtt{BF}\oplus\mathtt{5D}\oplus\mathtt{60}=\mathtt{E5}
\end{aligned}
$$
四个字节的异或，两两往下做。
以 $s'_0$ 为例：$\mathtt{B3}\oplus\mathtt{DA}=\mathtt{69}$，$\mathtt{69}\oplus\mathtt{5D}=\mathtt{34}$，$\mathtt{34}\oplus\mathtt{30}=\mathtt{04}$。
	另外三行的中间结果：$s'_1$ 依次是 B1、56、66，$s'_2$ 依次是 6B、D1、81，$s'_3$ 依次是 D8、85、E5。
这一列算出来是 04 66 81 E5。 ^l5-mc-steps

自查：四个式子里，每一行恰好一个字节乘 2、一个乘 3、两个乘 1，乘 2 的位置沿对角线往下走。

另外三列同样算，整个状态变成：
$$
\begin{bmatrix}\mathtt{D4}&\mathtt{E0}&\mathtt{B8}&\mathtt{1E}\\ \mathtt{BF}&\mathtt{B4}&\mathtt{41}&\mathtt{27}\\ \mathtt{5D}&\mathtt{52}&\mathtt{11}&\mathtt{98}\\ \mathtt{30}&\mathtt{AE}&\mathtt{F1}&\mathtt{E5}\end{bmatrix}
\xrightarrow{\ \text{MixColumns}\ }
\begin{bmatrix}\mathtt{04}&\mathtt{E0}&\mathtt{48}&\mathtt{28}\\ \mathtt{66}&\mathtt{CB}&\mathtt{F8}&\mathtt{06}\\ \mathtt{81}&\mathtt{19}&\mathtt{D3}&\mathtt{26}\\ \mathtt{E5}&\mathtt{9A}&\mathtt{7A}&\mathtt{4C}\end{bmatrix}
$$

> [!example]- 练一道：第 1 列 E0 B4 52 AE
> 先算 2 倍、3 倍：
>
> | 字节 | 二进制 | 左移一位 | 移出的位 | 2 倍 | 3 倍 |
> | --- | --- | --- | --- | --- | --- |
> | E0 | 1110 0000 | 1100 0000 = C0 | 1，再异或 1B | DB | 3B |
> | B4 | 1011 0100 | 0110 1000 = 68 | 1，再异或 1B | 73 | C7 |
> | 52 | 0101 0010 | 1010 0100 = A4 | 0 | A4 | F6 |
> | AE | 1010 1110 | 0101 1100 = 5C | 1，再异或 1B | 47 | E9 |
>
> 再代进四个式子：
> - $s'_0=\mathtt{DB}\oplus\mathtt{C7}\oplus\mathtt{52}\oplus\mathtt{AE}$，两两异或依次得 1C、4E、E0；
> - $s'_1=\mathtt{E0}\oplus\mathtt{73}\oplus\mathtt{F6}\oplus\mathtt{AE}$，依次得 93、65、CB；
> - $s'_2=\mathtt{E0}\oplus\mathtt{B4}\oplus\mathtt{A4}\oplus\mathtt{E9}$，依次得 54、F0、19；
> - $s'_3=\mathtt{3B}\oplus\mathtt{B4}\oplus\mathtt{52}\oplus\mathtt{47}$，依次得 8F、DD、9A。
>
> 输出 E0 CB 19 9A，和上面整个状态的第 1 列一致；$s'_0$ 恰好等于输入的 E0，是巧合。

### 6.4 改一个输入字节，四个输出全变

把 6.3 算过的这一列（D4 BF 5D 30）的 $s_0$ 从 D4 改成 D5，其余不变，重算：$2\cdot\mathtt{D5}=\mathtt{B1}$，$3\cdot\mathtt{D5}=\mathtt{64}$，新的输出列是 06 67 80 E6；和原来的 04 66 81 E5 相比，四个字节全变了。
不用全算也看得出来：$s_0$ 出现在全部四个式子里，系数依次是 02、01、01、03，没有一个是 00。
MixColumns 是线性的，所以两次输出的差，就是输入的差 $\Delta=\mathtt{D4}\oplus\mathtt{D5}=\mathtt{01}$ 经过这四个系数：四个输出依次变了 $2\cdot\Delta$、$\Delta$、$\Delta$、$3\cdot\Delta$，即 02、01、01、03。
	核对：$\mathtt{04}\oplus\mathtt{06}=\mathtt{02}$，$\mathtt{66}\oplus\mathtt{67}=\mathtt{01}$，$\mathtt{81}\oplus\mathtt{80}=\mathtt{01}$，$\mathtt{E5}\oplus\mathtt{E6}=\mathtt{03}$。
$\mathrm{GF}(2^8)$ 里两个非零字节相乘，结果一定不是 00（乘一个非零常数总能再除回去，不会把非零字节变成 00），所以四个输出都变。 ^l5-mc-onebyte

矩阵为什么是 02 03 01 01：系数只用 01、02、03，乘起来只要移位和异或，算得快。
系数又不能全取 01：那样四个输出都是 $s_0\oplus s_1\oplus s_2\oplus s_3$，一模一样，倒不回去，例如 12 34 56 78 和 34 12 56 78 都会变成 08 08 08 08。
02 03 01 01 既能倒回去，又保证一列里改任意一个字节，四个输出全变。 ^l5-mc-why

一列里改 1 个字节，整列都变；这个改动怎样传遍整个状态，第 8 节接着追。

## 7 第 1 轮收尾：轮密钥从哪来

### 7.1 密钥扩展：4 个字扩成 44 个

AES-128 要 11 把轮密钥，共 44 个字（一个字 4 个字节），主密钥（用户给的 128 位密钥）只有 4 个字 $w_0$–$w_3$。
**密钥扩展**（key expansion）从 $w_4$ 起一个接一个地往后算，直到 $w_{43}$，规则是：
$$
w_i=\begin{cases}
w_{i-4}\oplus w_{i-1}, & i\bmod4\neq0\\[2pt]
w_{i-4}\oplus g(w_{i-1}), & i\bmod4=0
\end{cases}
$$
^l5-key-expansion

每个新字只用到两个旧字：紧挨着的前一个字 $w_{i-1}$，和往前数第 4 个字 $w_{i-4}$（上一把轮密钥里同一位置的字）。
算每把轮密钥的第一个字（$i=4,8,\dots,40$）时，前一个字 $w_{i-1}$ 要先过一个函数 $g$ 再参与异或；另外三个字只做异或。
第 1 把轮密钥 $w_4$–$w_7$ 是这样算的：
![[L5 密钥扩展.png|700]]
圆圈里的加号是异或；上一行是主密钥的四个字，下一行是算出来的四个字，颜色相同的两个字，在两把轮密钥里处在同一列。
$w_4$ 前面紧挨着的字是 $w_3$，所以 $w_3$ 要先过 $g$。

> [!note]- 没有考过：AES-192、AES-256 的密钥扩展
> 密钥扩展的规则随密钥长度变：AES-192、AES-256 的主密钥有 6 个、8 个字，规则里的 4 都换成 6、8。
> 例如 AES-192 是 $w_i=w_{i-6}\oplus w_{i-1}$，$i$ 是 6 的倍数时把 $w_{i-1}$ 换成 $g(w_{i-1})$。
> AES-256 另在 $i\bmod8=4$ 时，先把 $w_{i-1}$ 的 4 个字节各查一次 S 盒再异或。

### 7.2 g 函数：算出 w4

$g$ 对一个字（4 个字节）做三步：
1. **RotWord**（字循环）：4 个字节循环左移 1 个字节。
2. **SubWord**（字代换）：4 个字节各查一次 S 盒（4.1 那张表）。
3. **异或轮常量**（round constant，Rcon）：$\text{Rcon}[j]=[\text{RC}[j],\mathtt{00},\mathtt{00},\mathtt{00}]$，$j=i/4$；轮常量只有第一个字节 $\text{RC}[j]$ 不是 00，所以只改第一个字节。

^l5-g

$\text{RC}[1]$ 到 $\text{RC}[10]$ 依次是 01 02 04 08 10 20 40 80 1B 36，每一项都是前一项在 $\mathrm{GF}(2^8)$ 里乘 2；80 乘 2 时移出的位是 1，所以 80 后面一项是 1B。

例：用 2.2 的主密钥算 $w_4$：

| 步骤 | 4 个字节 |
| --- | --- |
| $w_3$ | 09 CF 4F 3C |
| RotWord | CF 4F 3C 09 |
| SubWord | 8A 84 EB 01 |
| 异或 $\text{Rcon}[1]$ = 01 00 00 00 | 8B 84 EB 01 |
| 异或 $w_0$ = 2B 7E 15 16，得 $w_4$ | A0 FA FE 17 |

^l5-w4

最后一行逐字节：$\mathtt{8B}\oplus\mathtt{2B}=\mathtt{A0}$，$\mathtt{84}\oplus\mathtt{7E}=\mathtt{FA}$，$\mathtt{EB}\oplus\mathtt{15}=\mathtt{FE}$，$\mathtt{01}\oplus\mathtt{16}=\mathtt{17}$。
接下来三个字不经过 $g$，只做异或：$w_5=w_1\oplus w_4$ = 88 54 2C B1，$w_6=w_2\oplus w_5$ = 23 A3 39 39，$w_7=w_3\oplus w_6$ = 2A 6C 76 05。

为什么要有 $g$：没有 $g$，每个字都只是两个旧字的异或，整个密钥扩展是线性的；知道一把轮密钥，或者凑够一些零散的轮密钥位，列线性方程就能解出主密钥和其余轮密钥，这正是 L4 的密钥编排准则（从一个子密钥推出主密钥、推出别的子密钥都要尽量难）要防的事。
$g$ 的三步各管一件事：
- SubWord 加入非线性，轮密钥和主密钥之间不再只是异或关系，线性方程列不出来；
- RotWord 让一个字里的 4 个字节换位置，不然 4 个字节位置各算各的，每个字的第 0 个字节只和别的字的第 0 个字节打交道；
- Rcon 每一轮不同，让每一轮生成轮密钥的方式各不相同。
	例如去掉 Rcon，一把 16 个字节全相同的主密钥，扩展出来的 44 个字，每个字的 4 个字节也都相同；L4 里 DES 的弱密钥（让各轮子密钥都相同的几把密钥），也是密钥编排太规整带来的。

^l5-g-why

> [!note]- 没有考过：知道一把轮密钥，能倒推出主密钥吗
> 能。
> 把规则 $w_i=w_{i-4}\oplus X$（$X$ 是 $w_{i-1}$ 或 $g(w_{i-1})$）两边同时异或 $X$，得 $w_{i-4}=w_i\oplus X$；$g$ 是公开的函数，$X$ 总算得出来。
> 例如由 $w_4$–$w_7$ 往回算：$w_3=w_7\oplus w_6$，$w_2=w_6\oplus w_5$，$w_1=w_5\oplus w_4$，$w_0=w_4\oplus g(w_3)$，正好回到主密钥。
> 所以 AES-128 的任意一把完整的轮密钥，都能推出全部轮密钥和主密钥，有没有 $g$ 都一样：一把轮密钥有 128 位，和主密钥一样长，密钥扩展的每一步又都能倒回去。
> $g$ 挡住的是"用零散的轮密钥位列线性方程推出密钥"这条路；L4 准则里"从一个子密钥推出主密钥要尽量难"，对一整把 128 位的轮密钥，AES-128 做不到。
> 正文按"没有 $g$ 就推得出来"讲 $g$ 的作用，因为零散的轮密钥位确实只有在 $g$ 面前才推不动；这里补上 $g$ 挡不住的情形。

### 7.3 第 1 轮的最后一步

把 $w_4$–$w_7$ 竖着排成四列，就是第 1 轮的轮密钥，和 MixColumns 的结果做 AddRoundKey：
$$
\begin{bmatrix}\mathtt{04}&\mathtt{E0}&\mathtt{48}&\mathtt{28}\\ \mathtt{66}&\mathtt{CB}&\mathtt{F8}&\mathtt{06}\\ \mathtt{81}&\mathtt{19}&\mathtt{D3}&\mathtt{26}\\ \mathtt{E5}&\mathtt{9A}&\mathtt{7A}&\mathtt{4C}\end{bmatrix}
\oplus
\begin{bmatrix}\mathtt{A0}&\mathtt{88}&\mathtt{23}&\mathtt{2A}\\ \mathtt{FA}&\mathtt{54}&\mathtt{A3}&\mathtt{6C}\\ \mathtt{FE}&\mathtt{2C}&\mathtt{39}&\mathtt{76}\\ \mathtt{17}&\mathtt{B1}&\mathtt{39}&\mathtt{05}\end{bmatrix}
=
\begin{bmatrix}\mathtt{A4}&\mathtt{68}&\mathtt{6B}&\mathtt{02}\\ \mathtt{9C}&\mathtt{9F}&\mathtt{5B}&\mathtt{6A}\\ \mathtt{7F}&\mathtt{35}&\mathtt{EA}&\mathtt{50}\\ \mathtt{F2}&\mathtt{2B}&\mathtt{43}&\mathtt{49}\end{bmatrix}
$$
例如左上角 $\mathtt{04}\oplus\mathtt{A0}=\mathtt{A4}$。
到这里，这块数据先和 $w_0$–$w_3$ 做了一次 AddRoundKey，又走完了第 1 轮的 SubBytes → ShiftRows → MixColumns → AddRoundKey。
第 2 到第 9 轮把同样的四步再走 8 遍，第 10 轮不做 MixColumns，最后得到的密文是 39 25 84 1D 02 DC 09 FB DC 11 85 97 19 6A 0B 32。 ^l5-round1

## 8 四步合起来：AES 的雪崩效应

2023 卷 Q2(b) 考过 8.1、8.2，4 分：AES 的雪崩效应是什么，缺了雪崩效应有什么风险。

### 8.1 一个字节的改动，两轮传遍整个状态

**雪崩效应**（avalanche effect）在 [[L4 分组密码与 DES|L4]] 讲过：明文或密钥只改 1 位，密文应当有大约一半的位跟着变，两份密文看上去毫不相干（one-bit change in plaintext or key → about half of the ciphertext bits change）。 ^l5-avalanche-def

AES 怎样做到，可以追踪一个字节的改动。
把明文的 $\text{in}_0$（状态的左上角）改一下，密钥不变，两份明文各加密一遍，比较每一步之后哪些字节不同：
![[L5 两轮扩散到整个状态.png|700]]
红色是两份状态不同的字节；第一个格子是起点，后三个格子依次是下面第 3、5、6 步之后的样子。
1. 第一次 AddRoundKey：两份用的是同一把轮密钥，不同的仍只有左上角这 1 个字节。
2. 第 1 轮 SubBytes：仍是这 1 个字节，但变成什么、变了哪几位由 S 盒决定，没有规律；接着 ShiftRows 把这个字节留在第 0 行原位。
3. 第 1 轮 MixColumns：这个字节所在的整列 4 个字节都变（6.4）。
4. 第 1 轮 AddRoundKey、第 2 轮 SubBytes：两份用的是同一把轮密钥、同一张 S 盒，都一个字节一个字节地做，不同的仍是这一列的 4 个字节。
5. 第 2 轮 ShiftRows：这 4 个字节分在 4 个不同的行，左移的格数各不相同，于是落进 4 个不同的列。
6. 第 2 轮 MixColumns：4 列各有一个字节不同，每一列整列都变，16 个字节全不同。

^l5-diffusion

两轮以后，每个输出字节都受每个输入字节影响，这叫**完全扩散**（full diffusion）。
SubBytes 让改动变得没有规律（非线性），ShiftRows 和 MixColumns 把改动摊到整个状态（扩散），三步一起造成雪崩。
按位数：翻 1 位明文或密钥，第 2 轮后两份状态就有约 64 位不同，即一半，以后一直在 64 位上下。
	DES 是 Feistel 结构，每轮只加工半个分组，要好几轮才扩散开；AES 每轮都加工整个分组，扩散快得多。 ^l5-avalanche

### 8.2 缺了雪崩会怎样

L4 讲过没有雪崩的后果：相似的明文得到相似的密文（similar plaintexts → similar ciphertexts）。
落到 AES 上，风险有下面三种：
- **密文泄露明文**：两份密文哪里相同、哪里不同，透露出两份明文哪里相同、哪里不同，攻击者可以像 L3 破古典密码那样数频率、做统计分析。
- **密钥可以一点点逼近**（L4 讲过）：攻击者猜一把密钥加密已知的明文，和真密文比一比，离得越近说明猜得越对，于是一位一位地调整，用不着把 $2^{128}$ 把密钥全试一遍（a guided search instead of exhaustive search）。
- **可以各个击破**：改动传不开，密码就分成几块互不相干的小密码，每一块单独攻击要容易得多，例如没有 ShiftRows 的 AES 拆成 4 个独立的 32 位密码（5.2）。

^l5-avalanche-risk

### 8.3 四步缺一步会怎样

逐一去掉四步中的一步，后果如下：

| 去掉 | 后果 |
| --- | --- |
| SubBytes | 剩下三步都是线性的（AddRoundKey 带一个常数），整个密码成了 $C=T(P)\oplus K'$：$T$ 是公开的线性变换，$K'$ 由轮密钥决定；一对已知的明文和密文就能算出 $K'=C\oplus T(P)$，此后任何密文都能直接解开，轮数再多也没用 |
| ShiftRows | 各列互不交流，AES 拆成 4 个独立的 32 位密码，可以逐列造对照表（5.2） |
| MixColumns | 每个输出字节只受一个输入字节影响，AES 拆成 16 个独立的字节代换，每个位置只有 256 种取值，和 L3 的单表代换（每个字母固定换成另一个字母）一样可以逐个破 |
| AddRoundKey | 没有密钥，另外三步都是公开的固定运算，谁都能倒回去 |

^l5-remove-step

前三行都会让雪崩失效：随机试 1500 次、翻明文 1 位，去掉 SubBytes、ShiftRows、MixColumns 中的一步，密文平均只变约 6、16、4 位，远不到 64 位。
去掉 SubBytes 那一行的式子这样来：线性变换之间夹着异或常数，合起来仍是一个线性变换再异或一个常数，例如 $T_2\bigl(T_1(x)\oplus k_1\bigr)\oplus k_2=T_2\bigl(T_1(x)\bigr)\oplus\bigl(T_2(k_1)\oplus k_2\bigr)$。

反过来，四步单拿出来也都不是密码：不带密钥的三步谁都能倒回去（S 盒公开，SubBytes 也一样），AddRoundKey 单独用，一对明文和密文异或一下就得到密钥。
但密文的最后一步就是 AddRoundKey：不知道轮密钥，就撤销不了这次 AddRoundKey，更撤销不了排在 AddRoundKey 之前的那些公开步骤。
两类步骤一轮轮交替、叠满 10 轮，才是一个至今没人破得了的密码。 ^l5-interleave

## 9 不用 Feistel 结构的代价

### 9.1 解密要把四步逐个倒回去

L4 的 Feistel 结构里，轮函数 F 的输出只是异或到左半上：解密时同一个算法、子密钥倒过来用一遍就抵消了，F 本身不必能倒回去。
AES 每一轮都直接改写整个分组，没有这份便宜：解密时每一步都要单独求逆，轮密钥倒着用，先用 $w_{40}$–$w_{43}$，最后用 $w_0$–$w_3$：

| 加密的一步 | 解密用的逆步骤 | 怎么做 |
| --- | --- | --- |
| SubBytes | InvSubBytes | 查另一张表：逆 S 盒，把 D4 查回 19 |
| ShiftRows | InvShiftRows | 第 $r$ 行循环右移 $r$ 个字节 |
| MixColumns | InvMixColumns | 乘逆矩阵，系数是 0E、0B、0D、09；例如把 04 66 81 E5 变回 D4 BF 5D 30 |
| AddRoundKey | AddRoundKey | 自己就是自己的逆，用同一把轮密钥再做一次 |

^l5-inverse

所以 AES 要另写一个**逆密码**（inverse cipher），代价有下面三条：
- 每一步本身必须能倒回去，这条要求限制了设计；DES 的 F 想设计成什么样都行。
- 要实现、测试两套算法，代码更多，芯片面积更大。
- 解密比加密慢：InvMixColumns 的系数比 01、02、03 大，例如乘 0E 要连做三次乘 2 再异或几项。
	AES 有意偏向加密：下一讲的工作模式（把分组密码用在长消息上的办法）里，好几种在加密和解密两个方向都只用 AES 的加密。

换来的是：每轮加工整个分组，两轮就完全扩散（每个输出字节都受每个输入字节影响），AES-128 只要 10 轮，DES 要 16 轮（a separate inverse cipher, in exchange for faster diffusion and fewer rounds）。
和 DES 比，AES 还按字节运算、在软件里快，分组也从 64 位加到了 128 位。 ^l5-not-feistel

> [!note]- 没有考过：等价逆密码
> 直接倒着做，解密是先用 $w_{40}$–$w_{43}$ 做一次 AddRoundKey，再一轮轮做 InvShiftRows → InvSubBytes → AddRoundKey → InvMixColumns（最后一轮不做 InvMixColumns），一轮里四步的先后和加密不同。
> 把次序调换，可以让解密和加密的结构完全一样，每轮都是 InvSubBytes → InvShiftRows → InvMixColumns → AddRoundKey，代价是中间几把轮密钥要先做一次 InvMixColumns。
> 一块硬件既要加密又要解密时，这样排可以共用结构。
> 这种排法叫等价逆密码（equivalent inverse cipher）。

### 9.2 最后一轮为什么不要 MixColumns

MixColumns 是公开的、不带密钥、能倒回去的线性运算。
假如最后一轮也做 MixColumns，密文就是 $C=\text{MC}(x)\oplus K$，其中 $x$ 是最后一轮 ShiftRows 的输出，$K$ 是最后一把轮密钥，MC 表示 MixColumns。
攻击者拿到密文，自己做一次 InvMixColumns，由线性（先异或再变换，等于分别变换再异或）得 $\text{InvMC}(C)=x\oplus\text{InvMC}(K)$：面对的还是一个最后一轮没有 MixColumns 的密码，只是最后一把轮密钥换成了另一个同样未知的值。
所以最后一轮的 MixColumns 不增加任何安全性；去掉 MixColumns 省一步计算，还让解密的步骤和加密对得更整齐。 ^l5-last-round

> [!note]- 没有考过：AES 为什么至今可靠
> 对完整的 AES-128，已知最好的攻击也只比穷举略快，完全不实用，原因有三：
> 1. S 盒的非线性强，对差分分析（看输入的差怎样一轮轮传到输出的差）和线性分析（找输入、输出、密钥的位之间近似成立的异或关系）有可证明的抵抗力；L4 讲过，这是分组密码最主要的两类分析方法。
> 2. 两轮就完全扩散，10 轮留了很大余量。
> 3. S 盒怎么造、矩阵的系数、轮数，每一个设计选择都在采用之前公开论证、公开接受全世界的攻击。
>
> 现实中 AES 出问题，从来不是数学被攻破，而是实现和用法出错：侧信道（side channel：不攻算法本身，而是测量运行时间、功耗这类泄露出来的物理量）、密钥管理，以及用错工作模式（把分组密码用在长消息上的办法，下一讲讲）。

> [!note]- 没有考过：AES 在软件和硬件里怎样实现
> 软件里的 SubBytes 就是查表：S 盒是内存里一张 256 字节的表，输入字节当下标。
> MixColumns 在软件里最费时，每个字节都要在 $\mathrm{GF}(2^8)$ 里乘 2、乘 3；常见的提速办法，是预先把 SubBytes 和 MixColumns 合进 4 张 **T 表**（T-table）：
> - 字节 $x$ 在一列的第 0 行时，先变成 $S(x)$，再给这一列的 4 个输出字节分别贡献 $2\cdot S(x)$、$S(x)$、$S(x)$、$3\cdot S(x)$（6.2 的四个式子里 $s_0$ 的系数 02、01、01、03）；把 $x$ 的 256 种取值各自的这 4 个字节先算好存起来，就是一张 256 项、每项 4 字节的表，1 KB。
> - 字节在第 1、2、3 行时，系数的次序跟着轮换，各用一张，共 4 张、4 KB；ShiftRows 不用单独做，取字节时直接到移位以后的位置去取。
> - 于是一轮里每个输出列，就是 4 次查表的结果和一个轮密钥字异或在一起；一轮查 16 次表，再做一些异或，不用再算 $\mathrm{GF}(2^8)$ 的乘法（第 10 轮没有 MixColumns，直接查 S 盒）。
>
> 轮密钥通常一次算好、存起来反复用：AES-128 是 11 把 × 16 字节 = 176 字节（2.1 的表）。
>
> 查表快，却会泄露密钥。
> 处理器里有一块小而快的**缓存**（cache），存着最近读过的内存，按行管理，一行常见 64 字节；要读的数据在缓存里就快，不在就要去内存取，慢得多。
> 第 1 轮查表的下标是明文字节与密钥字节的异或 $p_i\oplus k_i$；一行缓存装 T 表的 16 项，读的是哪一行，正好由下标的高 4 位决定。
> 攻击者在同一台机器上运行另一个程序，测出 AES 读过哪些缓存行（或者远程反复测加密花的时间），知道 $p_i$，就推出 $k_i$ 的高 4 位；再对第 2 轮做同样的分析，能拿到整把密钥。
> 这叫**缓存计时攻击**（cache-timing attack），是侧信道攻击（不攻算法，测运行时间、功耗这类泄露出来的物理量）的一种：AES 的数学没被攻破，泄露的是实现。
>
> 防法是让运行时间和读内存的位置都与密钥、数据无关，叫**恒定时间**（constant-time）实现。
> 查表做不到恒定时间：下标本身就是由密钥算出来的；软件里要恒定时间，就不能查 S 盒，只能用逻辑运算一步步算出 S 盒的值，通常比查表慢。
> 现在主流的处理器都带专门做 AES 的指令，例如 **AES-NI**（AES New Instructions）：一条指令做完一整轮的 SubBytes、ShiftRows、MixColumns、AddRoundKey，比软件快约一个数量级，又是恒定时间，查表带来的缓存计时问题也一起消失。

^l5-impl

## 本讲速记

- **为什么换掉 DES**：密钥 56 位能被穷举，分组 64 位太小（加密几十 GB 就可能撞出相同的密文分组），3DES 慢，逐位置换在软件里慢；四条都不是算法本身被攻破。
- **参数与流程**：分组永远是 128 位，AES-128、192、256 分别走 10、12、14 轮。AES-128 先和主密钥做一次 AddRoundKey，第 1–9 轮依次做 SubBytes → ShiftRows → MixColumns → AddRoundKey，第 10 轮没有 MixColumns（MixColumns 公开、不带密钥、线性，放在最后不加安全性：攻击者自己做一次 InvMixColumns，就等于面对一个没有这次 MixColumns 的密码）；一共 11 把轮密钥、44 个字（一个字 4 字节）。
- **状态**：16 个字节按列填成 4×4 矩阵，$s_{r,c}=\text{in}_{r+4c}$；按行填是 AES 题最常见的错。
- **AddRoundKey**：状态和轮密钥的 128 位逐位异或，也可以看成每一列异或轮密钥的一个字；唯一用到密钥的一步，自己是自己的逆，单独用就是重复使用密钥的 Vernam 密码。
- **SubBytes**：每个字节查 S 盒，高 4 位定行、低 4 位定列（19 → D4）；四步里唯一的非线性步骤。
- **ShiftRows**：第 0 行不动，第 1、2、3 行循环左移 1、2、3 个字节，只改位置；没有 ShiftRows，AES 就拆成 4 个独立的 32 位密码。
- **MixColumns**：每一列乘固定矩阵（第一行 02 03 01 01，往下每行循环右移一格），系数小所以算得快，又能倒回去、改一个字节整列都变。字节相加是异或；乘 2 是左移一位，移出的位是 1 就再异或 1B；乘 3 是乘 2 再异或原字节。例：D4 BF 5D 30 → 04 66 81 E5。
- **密钥扩展**：$w_i=w_{i-4}\oplus w_{i-1}$，$i$ 是 4 的倍数时把 $w_{i-1}$ 换成 $g(w_{i-1})$；$g$ 三步：RotWord（4 个字节循环左移 1 个）、SubWord（每个字节查 S 盒）、异或轮常量 Rcon（只改第一个字节，每轮不同）；例 $w_4$ = A0 FA FE 17。没有 $g$，密钥扩展是线性的。
- **雪崩**：明文改 1 个字节，第 1 轮后 4 个字节不同，第 2 轮后 16 个，约一半的位变。缺了雪崩：相似明文给出相似密文，密钥能一点点逼近，密码会被拆成小块各个击破。
- **四步缺一步**：缺 SubBytes，整个密码是线性的，一对明文和密文就能解开；缺 ShiftRows，拆成 4 个独立的 32 位密码；缺 MixColumns，拆成 16 个独立的字节代换；缺 AddRoundKey，没有密钥。四步单独都不是密码，交替叠满 10 轮才是。
- **不是 Feistel 的代价**：解密要逐步求逆（逆 S 盒、循环右移、系数 0E 0B 0D 09 的逆矩阵，AddRoundKey 自逆），解密更慢，要实现两套算法；换来两轮完全扩散、轮数少。

---

下一讲 [[L6 对称密码的安全使用]]：AES 一次只加密 128 位，消息更长时怎样一块块地加密（工作模式）才不泄露规律，以及随机数、防篡改和密钥管理。

浏览器版（配状态矩阵、一轮四步、S 盒、$\mathrm{GF}(2^8)$ 乘法、MixColumns、密钥扩展的逐步演示）：[HTML/L5 AES.html](HTML/L5%20AES.html)
