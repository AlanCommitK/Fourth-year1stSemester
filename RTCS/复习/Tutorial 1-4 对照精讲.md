---
status: 已完成
---

# Tutorial 1-4 对照精讲

> [!info] 这份文件是什么
> 四份 tutorial（辅导习题）的逐题对照：英文题干、官方答案要点、核对结论、课件页码、回链笔记。课程手册（课件 L00 第 15 页）写明讲课、tutorial、实验练习的全部材料都在考试范围内（见 [[00 RTCS 课程信息与考情#4 期末考试形式|期末考试形式]]），老师在考前邮件里也要求做 tutorial 题。
> 材料是 `大学文件/RTCS/Tutorial/` 下的 Tutorial-1 到 Tutorial-4，各有 Questions 与 Solutions 两份 PDF；页脚的学年多数是 2024-2025，只有 T3、T4 的 Solutions 是 2023-2024。**四份都没有标分值**，所以下面的题干都不带分值。文中"课件 Lxx 第 n 页"指 `大学文件/RTCS/课件/` 下该讲 PDF 的页码。
>
> **核对结论的写法**：官方答案确实错了的四处，用"误 → 正"的警告框标出——[[#T2 Q7 电传打字机的五个寄存器|T2 Q7(a) 把 FGO 写成 FGI]]、[[#T2 Q22 块 I/O 指令快多少|T2 Q22 把 75% 叫加速比]]、[[#T3 Q15 一地址指令最多几条|T3 Q15 式子没取整]]、[[#T4 Q1 抢占式与非抢占式调度|T4 Q1 说非抢占式没有死锁]]；[[#T1 Q22 C5700000 按无符号与有符号读|T1 Q22(b)]] 官方按原码读，与 ARM 的补码约定口径不一，也用警告框标出。官方没错、只是不全或比课件少几条的，以"补充"给出写全的作答；其余写"官方答案无误"。判有误、口径不一或需要补充的每一处，都附课件页码或 Python 验算。
>
> **四份各覆盖哪几讲**（一题牵涉几讲时，按课件里讲这个概念的那一讲计；按讲汇总的表见 [[00 RTCS 课程信息与考情#6 考点落在哪一讲|考点落在哪一讲]]）
> - Tutorial 1（22 题）：L11 组成与体系结构（Q1）、L05 计算机部件（Q2、Q3）、L14 处理器的部件（Q4）、L01 实时与嵌入式（Q5–Q9）、L20 实时应用的四类（Q10，课件没讲，最接近的是 L20 第 8 页给单个任务分的类）、L15 提速技术（Q11）、L17 多核、MIC 与 GPGPU（Q12）、L03 性能（Q13–Q15，其中 Q13 课件没讲）、L02 数制（Q16–Q18、Q20–Q22）、L08 存储容量（Q19）；其中 Q1、Q2 课件没讲。
> - Tutorial 2（27 题）：L05 计算机部件（Q1、Q2）、L07 QPI 与 PCIe（Q3、Q4）、L06 互连（Q5(b)、Q6、Q8）、L08 存储（Q5(a)、Q9）、L14 的 PC 与 IR（Q5(c)）、L09 Cache（Q10–Q15）、L10 输入输出（Q7、Q16–Q23）、L04 操作系统（Q24–Q26）、L19 调度（Q27）。
> - Tutorial 3（20 题）：L11（Q1–Q3）、L12（Q4–Q6）、L13 寻址与指令格式（Q7–Q15）、L14 处理器与流水线（Q16–Q19）、L03 时钟（Q20）。
> - Tutorial 4（17 题）：L19 调度（Q1）、L20 实时调度（Q2、Q3）、L15 超标量（Q4–Q7）、L16 并行处理（Q8–Q13）、L17 多核（Q14–Q17）。
>
> **与四份往年卷几乎同题的**（往年卷在 `大学文件/RTCS/试卷/`，2022-23 至 2025-26）
> - T1 Q8 与 2022-23 Q1(a)(i) [2]、2024-25 Q1(a) [2]
> - T1 Q9 与 2022-23 Q1(a)(ii) [4]；与 2024-25 Q1(b) [6] 的前半句（后半句另要判断题干里的自动驾驶任务属于哪一类）
> - T2 Q7 与 2023-24 Q2(b) [4+4]（真卷的 (ii) 没有点名 IEN）
> - T2 Q14 与 2023-24 Q2(c) [6]（数据完全相同）
> - T2 Q17 与 2023-24 Q2(a) [2+2+2]
> - T3 Q1 与 2023-24 Q3(a)(i) [3]（真卷只要列出任意三个）
> - T4 Q2 里饥饿（starvation）那一半，与 2024-25 Q4(d)(ii) [2]
>
> 只是同型（考同一个点、数据或问法不同）或相关（同一个知识点、问的不是同一件事）的，在各题下注明。
>
> **就是课件上的原题的**（逐字对照过课件原页）
> - 一字不差：T1 Q5、Q6、Q8 是课件 L01 第 26、28、24 页的 Question 2、3、1；T1 Q16、Q18、Q20 是 L02 第 24、22、47 页的 Example-2、1、6；T2 Q1 是 L05 第 29 页的 Example Question；T4 Q1 是 L19 第 27 页的 Sample Question Q1。L01、L02、L05 在题目的下一页给了答案，L19 没有给。
> - 几乎同题：T1 Q9 对 L01 第 41 页的 Questions-4（课件问的是 two types）；T1 Q14 对 L03 第 24 页的 Processor Face-Off（数据相同，问法不同）；T3 Q1 对 L11 第 31 页 Sample Q1；T3 Q19 对 L14 第 39 页 Sample Q3。

## Tutorial 1

覆盖实时系统、数制与性能，外加几道计算机组成的概论题。

### T1 Q1 组成与体系结构

> **Q 1.** What, in general terms, is the distinction between computer organization and computer architecture?

**官方答案要点**
- Computer architecture: the attributes of a system visible to a programmer, i.e. those with a direct impact on the logical execution of a program — e.g. the instruction set, the number of bits used to represent data types, I/O mechanisms, techniques for addressing memory.
- Computer organization: the operational units and their interconnections that realize the architectural specifications — hardware details transparent to the programmer, e.g. control signals, interfaces between the computer and peripherals, the memory technology used.

**核对**：官方答案无误。一句话分开两者：体系结构是"程序员看得见、写程序要依赖的规定"，组成是"这些规定用什么硬件实现"。

**课件没讲**，笔记补在 [[L11 指令集的特征与功能（上）#1.2 指令集：唯一的约定面|L11 指令集：唯一的约定面]]。下面是我补的，依据是课程手册列的参考书 Stallings《Computer Organization and Architecture》（课件 L00 第 13 页；L13、L15、L17 第 2 页印的就是它第 10 版的封面），书中的章节号未核：
- 分辨两者的办法是问"换掉它，已有程序还能不能照跑"。有没有乘法指令，是体系结构问题；乘法指令用专门的乘法器做，还是反复调用加法器做，是组成问题——后者程序员看不见。
- 所以一个厂商可以出一整个系列：体系结构相同，同一套程序都能跑；组成不同，价格与速度不同。[[L11 指令集的特征与功能（上）#1.2 指令集：唯一的约定面|L11 说的"指令集是唯一的约定面"]]，讲的就是体系结构这一层。

### T1 Q2 结构与功能

> **Q 2.** What, in general terms, is the distinction between computer structure and computer function?

**官方答案要点**
- Structure: the way in which the components of a computer are interrelated.
- Function: the operation of each individual component as part of the structure.

**核对**：官方答案无误。结构看"部件怎样连在一起"，功能看"每个部件在这个结构里干什么"。

**课件没讲**，笔记补在 [[L05 计算机部件#3.1 顶层视图|L05 顶层视图]]。我补的（依据同上，章节号未核）：同一本书把计算机能做的事归成四种基本功能——数据处理（data processing）、数据存储（data storage）、数据传送（data movement）、控制（control），课件 L11 第 18 页给指令分的四类用的正是这四个名字（见 [[L11 指令集的特征与功能（上）#4.2 四个类别|L11 指令的四个类别]]）；结构则自顶向下拆成两层：整机的四个部件见 [[#T1 Q3 计算机的主要结构部件|T1 Q3 计算机的四个部件]]，CPU 的四个部件见 [[#T1 Q4 处理器的主要结构部件|T1 Q4 处理器的四个部件]]。

### T1 Q3 计算机的主要结构部件

> **Q 3.** List and briefly define the main structural components of a computer.

**官方答案要点**
- Central processing unit (CPU): controls the operation of the computer and performs its data processing functions; often simply called the processor.
- Main memory: stores data.
- I/O: moves data between the computer and its external environment.
- System interconnection: some mechanism that provides communication among CPU, main memory and I/O; commonly a system bus — a number of conducting wires to which all other components attach.

**核对**：官方答案无误。课件 L05 第 8 页的顶层视图画的是 CPU、主存、I/O 模块三块，由系统总线连起来，并写明主存每个单元里的二进制数既可以当指令也可以当数据；第四块"系统互连"是 L06 的主题，第 2 页说三类模块之间的通路合称互连结构（interconnection structure），第 8 页说最常见的互连是系统总线。

**笔记**：[[L05 计算机部件#3.1 顶层视图|L05 的顶层视图]]、[[L06 计算机互连#1 要连的是什么，为什么要连|L06 的互连结构]]。

### T1 Q4 处理器的主要结构部件

> **Q 4.** List and briefly define the main structural components of a processor.

**官方答案要点**
- Control unit: controls the operation of the CPU and hence the computer.
- Arithmetic and logic unit (ALU): performs the computer's data processing functions.
- Registers: provide storage internal to the CPU.
- CPU interconnection: some mechanism that provides communication among the control unit, ALU and registers.

**核对**：官方答案无误。课件 L14 第 5 页的简化图里，处理器只有控制单元、ALU、寄存器三样，对外接系统总线；第 6 页放大后，三者经内部 CPU 总线（internal CPU bus）相连，就是第四项 CPU interconnection。

**笔记**：[[L14 处理器结构与功能#1.2 处理器里有什么|L14 处理器里有什么]]。

### T1 Q5 嵌入式系统

> **Q 5.** What is an embedded system? Give examples.

**官方答案要点**
- A device with tightly coupled computing hardware and software designed to perform a dedicated function; usually encapsulated by the device it controls; often hidden from its users; usually a sub-system within a larger (embedding) system; several embedded systems can coexist in one embedding system.
- Examples: washing machine, iPhone, network router, TV, wireless phone.

**核对**：官方答案无误（原文 "mbedding" 是 embedding 的笔误）。这道题与课件 L01 第 26 页的 Question 2 一字不差；第 27 页老师的答案只有前两句（软硬件紧耦合、为专用功能而设计；通常封装在它控制的设备里）和同一串例子，其余几条要点出自第 18–19 页的定义。例子里的 iPhone 与 [[#T1 Q7 十个例子是不是嵌入式|T1 Q7 的十个判例]]中 (d) 的判据有张力：手机整机像 PDA 一样跑通用应用，按 (d) 的理由不算嵌入式；(e) 认可的是手机里控制射频的那颗处理器（这句是我推的）。

**笔记**：[[L01 实时系统#7 嵌入式系统|L01 嵌入式系统]]。同型：2023-24 Q1(a) [2] 问实时嵌入式与普通嵌入式的区别，见 [[L01 实时系统#7.2 实时嵌入式与普通嵌入式的区别|L01 两者的唯一差别]]。

### T1 Q6 嵌入式设计的四类考量

> **Q 6.** What are the main considerations for designing an embedded system in terms of environmental, performance, economic and consequential aspects?

**官方答案要点**：Environmental — size, power (heat), weight, radiation-hardened; Performance — responsiveness, predictability; Economic — cost, time-to-market; Consequential — safety, reliability, security.

**核对**：官方答案无误。这道题与课件 L01 第 28 页的 Question 3 一字不差，第 29 页的答案与官方逐项相同。性能一栏的"可预测性"是实时系统与通用计算的分水岭：要的是最坏情况有界，不是平均快。

**笔记**：[[L01 实时系统#7.3 设计嵌入式系统要考虑什么|L01 嵌入式设计的四类考量]]。

### T1 Q7 十个例子是不是嵌入式

> **Q 7.** For each of the following examples, determine whether this is an embedded system, explaining why or why not.
> a) Are programs that understand physics and/or hardware embedded? For example, one that uses finite-element methods to predict fluid flow over airplane wings?
> b) Is the internal microprocessor controlling a disk drive an example of an embedded system?
> c) I/O drivers control hardware, so does the presence of an I/O driver imply that the computer executing the driver is embedded.
> d) Is a PDA (Personal Digital Assistant) an embedded system?
> e) Is the microprocessor controlling a cell phone an embedded system?
> f) Are the computers in a big phased-array radar considered embedded? These radars are 10-story buildings with one to three 100-foot diameter radiating patches on the sloped sides of the building.
> g) Is a traditional flight management system (FMS) built into an airplane cockpit considered embedded?
> h) Are the computers in a hardware-in-the-loop (HIL) simulator embedded?
> i) Is the computer controlling a pacemaker in a person’s chest an embedded computer?
> j) Is the computer controlling fuel injection in an automobile engine embedded?

**官方答案要点**
- a) No — such programs are not an integral component of a larger system.
- b) Yes — the disk-drive firmware controls the head disk assembly (HDA) hardware, and is hard real-time.
- c) No — the computer running the driver may be a general-purpose computer that is not part of a larger system.
- d) No — PDAs parallel desktop systems running office applications; no special hardware is controlled.
- e) Yes — the phone's firmware controls the radio hardware.
- f) Yes — although they fill a computer room occupying almost a whole floor and may be hundreds of metres from the radar hardware, their software controls that hardware, so the computers are integral to a larger system.
- g) If the FMS is not connected to the avionics and only does logistics computations (which a laptop could do), it is clearly not embedded.
- h) Yes — hardware is controlled on both sides, in the simulator and in the unit under test.
- i) Yes — the "system" is the pacemaker together with the heart.
- j) Yes — part of a larger system (the engine), monitoring and controlling it through special hardware.

**核对**：(a)–(f)、(h)–(j) 官方答案无误；(g) 没有说错，但只说了不连航电时不算，没正面回答题目问的驾驶舱 FMS。

判据只有一条，就是课件 L01 第 18–19 页几条定义的共同点：嵌入式系统是硬件与软件紧耦合、为专用功能而生、并且藏在别的产品里的计算机。体积大小不构成判据（(f) 的计算机几乎占了一整层楼），离硬件多远不构成判据，装了驱动程序也不构成判据——每台 PC 都有驱动，(c) 说的就是这个。官方在 (a)(c)(f)(j) 用的都是这把尺子：是不是更大系统里控制硬件的组成部分。

> [!note] 补充：(g) 两种情形都写上
> **作答**：A traditional FMS built into the cockpit and connected to the avionics is embedded: it is an integral part of a larger system (the aircraft) and works with its navigation sensors, autopilot and displays. If the FMS is not connected to the avionics and only does logistics computations, a job a laptop could do, it is not embedded.
> 依据（我推的）：拿"是不是更大系统里控制硬件的组成部分"这把尺子量驾驶舱里连着航电的 FMS，答案是"是"；L01 第 18 页的定义之一就是"嵌入在更大产品里的信息处理系统"。FMS 与导航传感器、自动驾驶、座舱显示相连，这一点是我补的背景，课件里没有。

**笔记**：判据与这十个例子见 [[L01 实时系统#7 嵌入式系统|L01 嵌入式系统]]（课件只有判据，没有这些例子），每一个都用这条判据来判。

### T1 Q8 实时系统的定义

> **Q 8.** What is the definition for a real-time system?

**官方答案要点**：A real-time system is a system that responds within specified times — not necessarily fast, but it must meet its timing deadlines.

**核对**：官方答案无误。这道题与课件 L01 第 24 页的 Question 1 一字不差，第 25 页老师的答案是 "responds within specified time with logical correct output"，比官方多了"输出在逻辑上正确"半句；第 16 页三句定义里的第三句把这层说得最完整：逻辑正确性同时取决于输出的值和输出的及时性，迟到的正确结果也算不正确。

**作答**（英文，按 2 分的量）：A real-time system must respond within specified, bounded times; its correctness depends both on the logical result and on the time at which the result is produced. It need not be fast, but it must meet its deadlines.

几乎同题：2022-23 Q1(a)(i) "Explain what is meant by a real-time system." [2]；2024-25 Q1(a) "Define the term "real-time system."" [2]。

**笔记**：[[L01 实时系统#4 实时系统的定义|L01 实时系统的三句定义]]。

### T1 Q9 实时系统的类型

> **Q 9.** What are the types of real time system? Briefly explain their characteristics. Give examples?

**官方答案要点**
- Hard real-time: some deadlines are hard; late results may cause fatal flaws or catastrophic consequences; many are safety-critical; requires a means of validating that deadlines are always met.
- Soft real-time: timely completion is desired; late results can be useless, or still useful though degrading performance.
- Examples, in three unlabelled groups: (1) sensory data acquisition, data filtering and prediction, detection of critical conditions, data fusion and image processing, actuator servoing, low-level control of critical components, action planning for systems tightly interacting with the environment; (2) video playing, audio/video encoding and decoding, on-line image processing, sensory data transmission in distributed systems; (3) the command interpreter of the user interface, handling keyboard input, displaying messages on the screen, representation of system state variables.

**核对**：官方答案无误。它与课件 L01 第 42–43 页 Questions-4 的答案相同，而第 41 页那道题问的是 "two types"；本题题干没写几类，课件第 32 页列的是三类。

> [!note] 补充：题干没限两类，把第三类 firm 也写上
> 课件第 32 页按"错过截止期限的后果"分三类；第 33 页的例子表只有硬实时、软实时两栏，官方第一组例子在"硬实时"栏，第二、三组都在"软实时"栏。作答以第 32 页的三类为骨架，硬、软两类的要点用第 42 页的，例子按第 33 页标明归属：
> - Hard real-time: failing to meet even a single deadline may lead to complete or catastrophic system failure; some deadlines are hard, many such systems are safety-critical, and there must be a means to verify that deadlines are always met. Example: actuator servoing, detection of critical conditions.
> - Firm real-time: a few missed deadlines do not lead to total failure, but missing more than a few may lead to complete or catastrophic failure.
> - Soft real-time: missed deadlines degrade performance but do not destroy the system; timely completion is desired, and late results may be useless or still useful. Example: video playing, handling keyboard input.
>
> 往年卷问的都只是 hard 与 soft 的区别（2022-23、2024-25），那时写两类、各举一例。

几乎同题：2022-23 Q1(a)(ii) "Define the difference between hard real-time systems and soft real-time and give an example of each type." [4]；2024-25 Q1(b) [6] 的前半句。

**笔记**：[[L01 实时系统#5 硬实时、固实时、软实时|L01 三档与采分点]]。

### T1 Q10 实时应用的四类

> **Q 10.** What are the categories of real time applications? Briefly explain their characteristics. Give examples.

**官方答案要点**
- Purely cyclic: every task executes periodically; demands on computing, communication and storage do not vary significantly from period to period. Example: most digital controllers and real-time monitors.
- Mostly cyclic: most tasks execute periodically, but the system must also respond asynchronously to some external events (fault recovery, external commands). Example: modern avionics and process control systems.
- Asynchronous, mostly predictable: most tasks are not periodic; the time between consecutive executions, or the resource use per period, may vary a lot, but the variations have bounded ranges or known statistics.
- Asynchronous, unpredictable: applications that react to asynchronous events and have tasks with high run-time complexity. Example: intelligent real-time control systems.

**核对**：官方答案无误；第三类没给例子，题目要例子。我推的例子：audio/video streaming over a network — frames arrive at irregular moments, but the arrival rate and frame sizes have known statistics.

**课件没讲**这套分类（课件全文检索不到 purely / mostly cyclic），笔记把它补在 L20 任务三分的后面。相邻的是课件 L20 第 8 页的任务三分（周期、偶发、非周期，见 [[L20 CPU 调度（下）#2.2 周期任务、偶发任务、非周期任务|L20 的任务三分]]），那是给单个任务分类；这里是按整个应用里周期任务占多少来分。四类从上到下，周期性越来越弱，事先越来越难做调度分析（这句是我推的）。依据：官方答案本身。

### T1 Q11 当代处理器的提速技术

> **Q 11.** List and briefly define some of the techniques used in contemporary processors to increase speed.

**官方答案要点**
- Pipelining: the execution of an instruction involves multiple stages — fetching the instruction, decoding the opcode, fetching operands, performing a calculation, and so on.
- Branch prediction: the processor looks ahead in the fetched code and predicts which branches, or groups of instructions, are likely to be processed next.
- Superscalar execution: the ability to issue more than one instruction in every clock cycle.
- Data flow analysis: the processor analyses which instructions depend on each other's results to create an optimized schedule of instructions.
- Speculative execution: using branch prediction and data flow analysis, the processor executes instructions ahead of their actual appearance in the program, holding the results in temporary locations.

**核对**：五条都无误；流水线一条只写了"一条指令分成多段"，没写出它靠什么提速。

> [!note] 补充：流水线要写出"重叠"
> 光是分段，单条指令并不会变快；提速来自不同指令同时处在不同段。课件 L14 第 21 页的说法：流水线像装配线，新的输入从一端进来时，先前的输入还没从另一端出去。
> **作答**：Pipelining: instruction execution is divided into stages (fetch, decode, fetch operands, execute, …), and different instructions occupy different stages at the same time, so several instructions are processed concurrently.

**课件与笔记**：流水线在课件 L14 第 21 页，见 [[L14 处理器结构与功能#4 指令流水线|L14 指令流水线]]；转移预测在 L14 第 36 页与 L15 第 26–27 页，见 [[L14 处理器结构与功能#5.4 处理条件转移的五种办法|L14 处理条件转移的五种办法]] 与 [[L15 指令级并行#6 转移预测|L15 转移预测]]；超标量在 L15 第 3 页，见 [[L15 指令级并行#1.1 名字与定义|L15 超标量的定义]]；推测执行课件只在 L15 第 26 页提到一次（80486 推测地取转移目标指令），笔记在 [[L15 指令级并行#6 转移预测|L15 转移预测]]一节补了它与数据流分析的定义，[[L15 指令级并行#7 课件之外：2023 卷 Q4(a) 超标量处理的概念流程|L15 的重排与提交]]讲它为什么要先放临时存储。

**数据流分析（data flow analysis）课件没讲**，笔记补在 [[L15 指令级并行#6 转移预测|L15 转移预测]]一节；我补的：处理器分析各条指令之间谁要用谁的结果，也就是找出 [[L15 指令级并行#3.2 五种根本限制|L15 的真数据相关]]，据此让操作数已经就绪的指令先去执行，不死守程序顺序——这正是乱序发射要做的判断（课件 L15 第 21 页：指令窗口里的指令，只要没有冲突或相关挡着，就可以发射）。依据：官方答案本身与 L15 的相关、发射策略。

### T1 Q12 多核、MIC 与 GPGPU

> **Q 12.** Explain the differences among multicore systems, MICs, and GPGPUs.

**官方答案要点**
- Multicore: multiple processing units, called cores, on a single chip.
- Many integrated core (MIC): a chip containing a large number (50 or more) of cores.
- General-purpose computing on GPUs (GPGPU): a GPU designed to support a broad range of applications.

**核对**：三条定义无误，但题目问"区别"，官方只给了定义。

> [!note] 补充：题目问区别，把三者比出来
> **作答**：Multicore and MIC both place general-purpose processor cores on one chip; a multicore chip has a few to some tens of cores, while a MIC chip has 50 or more. A GPGPU instead uses a very large number of simple cores organised for SIMD, data-parallel work, and serves as a coprocessor for general (non-graphics) computing.
> 依据：前一句的对照由官方的"50 or more"推出（我推的）；GPGPU 一句依据课件 L18 第 4–5 页——GPU 用大规模并行的 SIMD 结构做数学运算，第三阶段起成为高度并行的 SIMD 协处理器。

**笔记**：多核见 [[L17 多核计算机#1.1 多核是什么|L17 多核是什么]]（课件 L17 第 3 页）；GPGPU 见 [[L18 通用图形处理器#1.3 GPU 架构走过的三个阶段|L18 GPU 的三个阶段]]。**MIC 课件没讲**，笔记补在 [[L17 多核计算机#1.1 多核是什么|L17 多核是什么]]，依据：官方答案。

### T1 Q13 基准程序应有的特性

> **Q 13.** List the desirable characteristics of a benchmark program.

**官方答案要点**：(1) written in a high-level language, so it is portable across different machines; (2) representative of a particular programming domain or paradigm (systems, numerical, commercial programming); (3) can be measured easily; (4) has wide distribution.

**核对**：官方答案无误。

**课件没讲**这张清单：课件 L03 只在第 4 页说要讲基准测试（benchmarking），第 30–40 页讲怎样把多个基准程序的结果合成一个数，没讲基准程序本身要满足什么。笔记把四个特性补在 [[L03 性能#6 多个基准程序：三种均值该用哪一个|L03 讲多个基准程序那一节]]的开头。第 1、2、4 条的道理（我推的）：用高级语言写，不同指令集的机器才能跑同一份程序，比的才是"同一件事要多久"（[[L03 性能#4.3 MIPS 为什么不能跨指令集比|MIPS 不能跨指令集比]]说的正是反面）；有代表性，结果才能推到同类应用上；分发广，各家才能在同一套程序上比。第 3 条照官方答案的原意，就是容易测量。依据：官方答案。

### T1 Q14 两台机器谁更快

> **Q 14.** Suppose we have two implementations of the same instruction set architecture. Computer A has a clock cycle time of 250 ps and a CPI of 2.0 for some program, and computer B has a clock cycle time of 500 ps and a CPI of 1.2 for the same program. Which computer is faster for this program and by how much?

**官方答案要点**：Both execute the same number of instructions I. CPU time_A = I × 2.0 × 250 ps = 500I ps; CPU time_B = I × 1.2 × 500 ps = 600I ps. A is faster; performance_A / performance_B = 600I / 500I = 1.2, so A is 1.2 times as fast as B.

**核对**：官方答案无误（已用 Python 验算）。同一套指令集、同一个程序，指令条数才能约掉；问"快多少倍"用慢的时间除以快的时间。B 的 CPI 更低却更慢，因为它的时钟周期是 A 的两倍。

**笔记**：[[L03 性能#5 直接比两台机器：比的是时间之比|L03 比的是时间之比]]。课件 L03 第 24–26 页的 Processor Face-Off 用的就是这两台机器（几乎同题）；第 26 页多问一句：B 的 CPI 降 30% 后结论变不变——CPI 降到 0.84，B 每条指令 420 ps，比 A 的 500 ps 快，结论反过来（已用 Python 验算）。同型：2025-26 Q1(d)(ii) [4]，由 CPI 与主频算执行时间。

### T1 Q15 两段代码的指令数与 CPI

> **Q 15.** A compiler designer is trying to decide between two code sequences for a particular computer. The hardware designers have supplied the following facts:
>
> | | CPI for class A | CPI for class B | CPI for class C |
> | --- | --- | --- | --- |
> | CPI | 1 | 2 | 3 |
>
> For a particular high-level language statement, the compiler writer is considering two code sequences that require the following instruction counts:
>
> | Code sequence | Count of class A | Count of class B | Count of class C |
> | --- | --- | --- | --- |
> | 1 | 2 | 1 | 2 |
> | 2 | 4 | 1 | 1 |
>
> Which code sequence executes the most instructions? Which will be faster? What is the CPI for each sequence?

（原题这部分是一张截图，两张表的表头是合并单元格，这里拆成了单行表头。）

**官方答案要点**：Sequence 1 executes 2 + 1 + 2 = 5 instructions, sequence 2 executes 4 + 1 + 1 = 6 (so sequence 2 executes more). CPU clock cycles = Σ(CPIᵢ × Cᵢ): sequence 1 = 2×1 + 1×2 + 2×3 = 10 cycles; sequence 2 = 4×1 + 1×2 + 1×3 = 9 cycles, so sequence 2 is faster even though it executes one more instruction. CPI₁ = 10/5 = 2.0; CPI₂ = 9/6 = 1.5.

**核对**：官方答案无误（已用 Python 验算）。同一台机器、时钟相同，周期数少的就快，快 10/9 ≈ 1.11 倍。和 Q14 是同一个道理：只看指令数或只看 CPI 都判断不了快慢，要看总时间。

同型：2022-23 Q1(c) [3]、2025-26 Q1(d)(i) [3]，都按各类指令的比例或条数加权求平均 CPI。

**笔记**：[[L03 性能#3.1 CPI：按出现比例加权的平均周期数|L03 的 CPI 公式]]（课件 L03 第 13 页；式 (2) 用的就是各类指令的条数）。

### T1 Q16 512 的 16 位补码

> **Q 16.** Convert $512_{10}$ to a 16-bit two’s complement binary number.

**官方答案要点**：0000 0010 0000 0000. （答案页上另列了一行 1111 1110 0000 0000，即 −512 的补码，旁边用红字注明 wrong answer，并提醒补码同时用来表示正数和负数。）

**核对**：官方答案无误。正数的补码就是它本身的二进制：$512 = 2^9$，从第 0 位数起的第 9 位为 1。这道题与课件 L02 第 24 页的 Example-2 一字不差，第 25 页的答案相同；第 26 页的 Example-3 把 +512 与 −512 并排列出。

**笔记**：[[L02 数制#3.4 补码：用取模的方式划|L02 补码]]（例 2、例 3 在这一节的折叠里）。

### T1 Q17 负 1023 的 16 位补码

> **Q 17.** Convert $-1023_{10}$ to a 16-bit two’s complement binary number.

**官方答案要点**：1111 1100 0000 0001. （答案页上另列了一行 0000 0011 1111 1111，即 +1023，旁边用红字注明 wrong answer。）

**核对**：官方答案无误。先把 1023 写满 16 位 `0000 0011 1111 1111`，取反得 `1111 1100 0000 0000`，加一得 `1111 1100 0000 0001`，即 0xFC01 $= 2^{16} - 1023 = 64513$（已用 Python 验算）。

**笔记**：[[L02 数制#3.4 补码：用取模的方式划|L02 补码]]、[[L02 数制#3.6 位宽陷阱：补码的值离不开位宽|L02 先扩位宽再取反加一]]（课件 L02 第 18 页取反加一，第 20 页先补足位宽）。

### T1 Q18 32 位位串转十六进制与十进制

> **Q 18.** What hexadecimal number does the binary number $00000000000000000000000000110111_2$ represent? What decimal number does it represent?

**官方答案要点**：Hex 37 (0011 0111); decimal 55 = 2⁵ + 2⁴ + 2² + 2¹ + 2⁰ = 32 + 16 + 4 + 2 + 1.

**核对**：官方答案无误。这道题与课件 L02 第 22 页的 Example-1 一字不差，第 23 页的答案相同。四位一组，只有低 8 位非零。

**笔记**：[[L02 数制#2.1 十六进制：唯一的理由是 16 是 2 的幂|L02 十六进制]]（例 1 在这一节的折叠里）。

### T1 Q19 16 位地址与 32 位数据的存储器容量

> **Q 19.** If a memory has a 16-bit address bus and a 32-bit data bus, what is the size of the memory in bytes.

**官方答案要点**：A 32-bit data bus is 4 bytes wide; a 16-bit address bus addresses 64K words; so the largest memory is 64K × 4 = 256 KB.

**核对**：在"每个地址选中一个 32 位字"的前提下无误；题目没说按什么编址，官方也没写出这个前提。

> [!note] 补充：先写编址假设，再乘 4
> 课件 L08 第 7 页：有的系统可寻址单位是字，也有很多系统按字节编址；地址位数 $A$ 与可寻址单位数 $N$ 的关系是 $2^A = N$。数据总线的宽度只决定一次搬几位（L06 第 16 页），不决定一个地址对应几个字节。官方按字编址得 256 KB，与 L06 第 17 页"把所要那个字的地址放上地址线"的说法一致。
> **作答**：Assuming each address selects one 32-bit word (word-addressable memory): 2¹⁶ words × 4 bytes = 262,144 bytes = 256 KB. If the memory were byte-addressable, the same 16-bit address would reach only 2¹⁶ = 65,536 bytes = 64 KB.

**笔记**：[[L08 存储技术#1.3 传输单位，以及与它纠缠的两个概念|L08 的 2ᴬ = N]]、[[L06 计算机互连#2.3 三组线各自决定什么|L06 地址线与数据线各决定什么]]。

### T1 Q20 ASCII 序列 41 52 4D

> **Q 20.** What does the ASCII hex sequence 41 52 4D represent?

**官方答案要点**：ARM — A (41₁₆), R (52₁₆), M (4D₁₆).

**核对**：官方答案无误。这道题与课件 L02 第 47 页的 Example-6 一字不差，第 48 页的答案相同；ASCII 表在第 41 页。以 'A' = 0x41 为锚：0x52 比它大 17，是第 18 个字母 R；0x4D 大 12，是第 13 个字母 M。

**笔记**：[[L02 数制#5.1 ASCII：把结构编进编码里|L02 ASCII]]。

### T1 Q21 32 位整数的范围

> **Q 21.** What is the numerical range for a 32-bit
> a) signed integer,
> b) unsigned integer?

**官方答案要点**：a) −2³¹ to +2³¹ − 1; b) 0 to +2³² − 1.

**核对**：官方答案无误，与课件 L02 第 16 页的通式一致。具体数是 −2,147,483,648 至 2,147,483,647，以及 0 至 4,294,967,295。补码的负数比正数多一个，因为零占掉一个编码后剩下奇数个。

**笔记**：[[L02 数制#3.5 范围为什么两端不对称|L02 范围为什么两端不对称]]。

### T1 Q22 C5700000 按无符号与有符号读

> **Q 22.** The memory content of ARM register R0 shows an unsigned integer with the following value:
> $\mathrm{C5700000}_{16}$
> a) If it is an unsigned integer number, what is its decimal value?
> b) If it is a signed integer number, what is its decimal value?

**官方答案要点**：a) C×16⁷ + 5×16⁶ + 7×16⁵ = 3,312,451,584. b) −(4×16⁷ + 5×16⁶ + 7×16⁵) = −1,164,967,936.

**核对**：(a) 官方答案无误；(b) 官方用的是原码读法，与 ARM 的补码约定不一致。

> [!warning] 口径不一：(b) 官方按原码读，ARM 的有符号数是补码
> **官方**：−(4×16⁷ + 5×16⁶ + 7×16⁵) = −1,164,967,936。这是原码（sign and magnitude）读法：最高位当符号，其余 31 位当幅值；最高的十六进制位 C = 1100，去掉符号位剩 0100 = 4。课件 L02 第 15 页把 10100111₂ 标成 signed −39，用的也是这种读法（按补码应是 −89）。
> **补码**：课件 L12 第 6 页写明 ARM 对字节、半字、字三种数据都按二进制补码解释有符号数，L02 第 16 页也写明 signed number 指补码。按补码，值是 3,312,451,584 − 2³² = −982,515,712；验算：0xC5700000 取反得 0x3A8FFFFF，加一得 0x3A900000 = 982,515,712。
> **作答**：R0 is an ARM word, and ARM interprets signed integers in two's complement, so the value is 3,312,451,584 − 2³² = 3,312,451,584 − 4,294,967,296 = −982,515,712. (Read as sign-and-magnitude, as in the official solution, it would be −1,164,967,936.)
> 补码是题目所说的 ARM 寄存器的实际约定，所以主答案写补码；括号里那一句交代了官方的读法。两种读法都已用 Python 算过。

**笔记**：[[L02 数制#3.7 位串的意义由解释规则给定|L02 位串的意义由解释规则给定]]、[[L12 指令集的特征与功能（下）#2.3 有符号、无符号，以及浮点|L12 ARM 的有符号数用补码]]。

## Tutorial 2

覆盖计算机部件、互连、存储与 Cache、输入输出，以及操作系统概述。

### T2 Q1 指令指定的功能类别

> **Q 1.** What general categories of functions are specified by computer instructions?

**官方答案要点**：Processor-memory (data transferred between processor and memory); Processor-I/O (data transferred to or from a peripheral via an I/O module); Data processing (arithmetic or logic operations on data); Control (the sequence of execution is altered).

**核对**：官方答案无误。这道题与课件 L05 第 29 页的 Example Question 一字不差，第 30 页的答案与官方逐字相同；第 13 页的 Action Categories 是同一张清单。前两类都是搬数据，但课件把内存和 I/O 分开列，不合并成"数据传送"。

**笔记**：[[L05 计算机部件#4.2 指令能做的事只有四类|L05 指令能做的事只有四类]]。同型：2022-23 Q3(c) [6] 问算术、数据存储、控制三类指令的区别，2025-26 Q3(a) [3] 要写出任意三类指令类型；这两题用的是课件 L11 第 18 页的四类（数据处理、数据存储、数据传送、控制，见 [[L11 指令集的特征与功能（上）#4.2 四个类别|L11 的四个类别]]）。

### T2 Q2 指令执行的七个状态

> **Q 2.** List and briefly define the possible states that define an instruction execution.

**官方答案要点**：Instruction address calculation (iac) — determine the address of the next instruction; Instruction fetch (if) — read the instruction from memory into the processor; Instruction operation decoding (iod) — determine the operation and the operands; Operand address calculation (oac) — determine the address of an operand in memory or available via I/O; Operand fetch (of) — fetch the operand from memory or I/O; Data operation (do) — perform the operation; Operand store (os) — write the result into memory or out to I/O.

**核对**：官方答案无误，与课件 L05 第 18 页七个状态的说明逐条相同（第 17 页是状态图）。第 18 页另强调一句：一个具体的指令周期里，有的状态可能为空（寄存器之间的加法没有 oac 和 of），有的可能走不止一次（多个操作数或多个结果）。

**笔记**：[[L05 计算机部件#4.4 把循环画成状态图|L05 指令周期状态图]]。

### T2 Q3 QPI 的协议层

> **Q 3.** List and briefly define the QPI protocol layers.

**官方答案要点**：Physical — the wires and the circuitry/logic for transmitting and receiving 1s and 0s; unit of transfer is the 20-bit Phit. Link — reliable transmission and flow control; unit is the 80-bit Flit. Routing — the framework for directing packets through the fabric. Protocol — the high-level rules for exchanging packets between devices; a packet is an integral number of Flits.

**核对**：官方答案无误，与课件 L07 第 8 页的四条说明相同。课件另有两点：第 11 页说 80 位的 Flit 是 72 位净荷加 8 位 CRC；第 9 页说链路也可以降到半宽或四分之一宽工作，所以"1 Flit = 4 Phit"（80 ÷ 20）只在满宽时成立。

**笔记**：[[L07 通信与互连#3.2 四层协议，三级传输单位|L07 QPI 四层协议]]。

### T2 Q4 PCIe 的协议层

> **Q 4.** List and briefly define the PCIe protocol layers.

**官方答案要点**：Physical — the wires and the circuitry/logic for transmitting and receiving 1s and 0s. Data link — reliable transmission and flow control; its packets are Data Link Layer Packets (DLLPs). Transaction — generates and consumes the packets that implement load/store data transfers and manages their flow control between the two ends of a link; its packets are Transaction Layer Packets (TLPs).

**核对**：官方答案无误，与课件 L07 第 17 页的三条说明相同。与 QPI 对照：PCIe 只有三层，没有独立的路由层。

**笔记**：[[L07 通信与互连#4.3 三层协议|L07 PCIe 三层协议]]。

### T2 Q5 32 位微处理器的地址、总线与寄存器

> **Q 5.** Consider a hypothetical 32-bit microprocessor having 32-bit instructions composed of two fields: the first byte contains the opcode and the remainder the immediate operand or an operand address.
> a) What is the maximum directly addressable memory capacity (in bytes)?
> b) Discuss the impact on the system speed if the microprocessor bus has:
> 1\) 32-bit local address bus and a 16-bit local data bus, or
> 2\) 16-bit local address bus and a 16-bit local data bus.
> c) How many bits are needed for the program counter and the instruction register?

**官方答案要点**
- a) 2²⁴ = 16 MB.
- b) (1) The whole 32-bit address is transferred at once and decoded in memory, but with a 16-bit data bus a 32-bit instruction or operand needs 2 bus cycles. (2) 16 address lines cannot reach the whole memory, so a more complex memory interface must latch the address in two parts (e.g. first half selects a "row", second half a "column"); on top of this two-step addressing, each 32-bit instruction or operand still needs 2 cycles.
- c) The PC needs at least 24 bits (typically 32, matching a 32-bit external address bus, unless segment registers are used). The IR needs 32 bits to hold the whole instruction, or 8 bits if it holds only the opcode.

**核对**：官方答案无误。(a) 地址字段 32 − 8 = 24 位，题目问的是字节数，官方按字节编址算出 $2^{24}$ 字节（$2^A = N$，课件 L08 第 7 页）；这和 [[#T1 Q19 16 位地址与 32 位数据的存储器容量|T1 Q19 的容量题]]官方默认按字编址正好相反。(b)(2) 的"先送行、再送列"，就是课件 L08 第 24 页那块 16 Mbit DRAM 用 RAS、CAS 分两拍送地址的做法。(c) PC 与 IR 的定义见课件 L14 第 11 页。

**笔记**：(a) 见 [[L08 存储技术#1.3 传输单位，以及与它纠缠的两个概念|L08 的 2ᴬ = N]]；(b) 见 [[L06 计算机互连#2.3 三组线各自决定什么|L06 地址线与数据线]]、[[L08 存储技术#4.3 一块 16 Mbit DRAM 长什么样|L08 地址分两拍复用]]；(c) 见 [[L14 处理器结构与功能#2.4 控制与状态寄存器：四个必不可少的|L14 的 PC 与 IR]]。

### T2 Q6 加宽数据总线还是加倍时钟

> **Q 6.** Consider a 32-bit microprocessor, with a 16-bit external data bus, driven by an 8-MHz input clock. Assume that this microprocessor has a bus cycle whose minimum duration equals four input clock cycles. What is the maximum data transfer rate across the bus that this microprocessor can sustain, in bytes/sec? To increase its performance, would it be better to make its external data bus 32 bits or to double the external clock frequency supplied to the microprocessor? State any other assumptions you make, and explain.
> Hint: Determine the number of bytes that can be transferred per bus cycle.

**官方答案要点**：Clock cycle = 1/8 MHz = 125 ns; bus cycle = 4 × 125 ns = 500 ns; 2 bytes per 500 ns → 4 MB/s. Doubling the frequency may require a new chip technology (assuming each instruction keeps the same number of clock cycles) and memory chips roughly twice as fast; doubling the data bus needs wider on-chip bus drivers/latches, modified bus control logic, and a memory "wordlength" doubled to 32 bits.

**核对**：4 MB/s 无误；第二问只罗列了两条路各自的代价，没有算出改完以后的速率，也没有下结论。

> [!note] 补充：把两种改法的速率算出来，再按假设下结论
> 官方列的两条代价正是比较的依据；题目要求写明假设。
> **作答**：Both changes double the peak rate to 8 MB/s: a 32-bit bus moves 4 bytes per 500 ns bus cycle; a 16-MHz clock shortens the bus cycle to 250 ns, still moving 2 bytes. Assuming the memory cannot be made faster, the 32-bit bus is the better choice: it needs memory with a 32-bit word but no faster chips, and each 32-bit instruction or operand then takes one bus cycle instead of two. Doubling the clock pays off only if the memory and the chip technology can run twice as fast — in that case it also speeds up internal processing.
> 依据：传输率 = 每个总线周期搬的字节数 ÷ 总线周期时长，两种改法都是 8 MB/s（已用 Python 验算）；数据线宽度决定一次搬几位（课件 L06 第 16 页），$\tau = 1/f$（L03 第 11 页）。哪种更好取决于假设，这段结论是我推的。

**笔记**：[[L06 计算机互连#2.3 三组线各自决定什么|L06 数据线宽度决定一次搬几位]]、[[L03 性能#2.1 时钟从哪来，三个名字各指什么|L03 τ = 1/f]]；笔记与课件都没有这道算例。

### T2 Q7 电传打字机的五个寄存器

> **Q 7.** Consider a computer system that contains an I/O module controlling a simple keyboard/printer teletype. The following registers are contained in the processor and connected directly to the system bus:
> INPR: Input Register, 8 bits
> OUTR: Output Register, 8 bits
> FGI: Input Flag, 1 bit
> FGO: Output Flag, 1 bit
> IEN: Interrupt Enable, 1 bit
> Keystroke input from the teletype and printer output to the teletype are controlled by the I/O module. The teletype is able to encode an alphanumeric symbol to an 8-bit word and decode an 8-bit word into an alphanumeric symbol.
> a) Describe how the processor, using the first four registers listed in this problem, can achieve I/O with the teletype.
> b) Describe how the function can be performed more efficiently by also employing IEN.

**官方答案要点**
- a) Input: INPR accepts data from the teletype only when FGI = 0; when data arrive they are stored in INPR and FGI is set to 1; the CPU periodically checks FGI, and if FGI = 1 it moves INPR to the accumulator (AC) and clears FGI. Output: the CPU checks FGO; if FGO = 0 it waits; if FGO = 1 it moves AC to OUTR and clears FGO; "the Teletype sets FGI to 1 after the word is printed".
- b) Polling is wasteful because the CPU is much faster than the teletype; with interrupts, the teletype interrupts the CPU whenever it is ready to accept or send data; IEN is set by the CPU under program control.

**核对**：(a) 最后一句写错了一个标志位；(b) 无误但偏简。

> [!warning] 误 → 正：打印完置 1 的是 FGO，不是 FGI
> **误**：The Teletype sets FGI to 1 after the word is printed.
> **正**：After the word has been printed, the I/O module sets FGO to 1, telling the CPU that OUTR may be loaded again.
> 理由：课件 L10 没有讲这组寄存器（全文检索不到 FGI、FGO、teletype），依据是题干与官方答案自己。题干定义 FGO 是输出标志；官方 (a) 的前半段写明处理器只在 FGO = 1 时写 OUTR、写完把 FGO 清 0。照原句，打印完置的是 FGI，FGO 就再也回不到 1，输出方向卡死，处理器还会以为来了新的键入字符。按两种写法各模拟一遍握手（Python）：照原句只打出第一个字符，并多读一次并不存在的键入；改成 FGO 后全部打出。笔记里同一道真题的流程也按 FGO 写。

(b) 的**作答**（英文，按课件 L10 第 23–24 页的中断驱动 I/O 流程）：Set IEN = 1 to switch to interrupt-driven I/O: the I/O module interrupts the CPU whenever FGI or FGO becomes 1; at the end of the current instruction the CPU saves the context (PC and registers), runs an ISR that performs the single transfer, then restores the context and resumes. The CPU no longer busy-waits on the flags and can run other programs meanwhile.

几乎同题：2023-24 Q2(b)(i)(ii) [4+4]。

**笔记**：[[L10 输入输出#6.4 真题现场：2023 卷 Q2(b) 用五个寄存器做 I/O|L10 用五个寄存器做 I/O]]。

### T2 Q8 8 位与 16 位数据总线

> **Q 8.** Consider two microprocessors having 8- and 16-bit-wide external data buses, respectively. The two processors are identical otherwise and their bus cycles take just as long.
> a) Suppose all instructions and operands are two bytes long. By what factor do the maximum data transfer rates differ?
> b) Repeat assuming that half of the operands and instructions are one byte long.

**官方答案要点**：a) In one bus cycle the 8-bit processor transfers one byte and the 16-bit processor two bytes, so the 16-bit one has twice the transfer rate. b) Take 100 transfers, 50 of one byte and 50 of two bytes: the 8-bit processor needs 50 + 2×50 = 150 bus cycles, the 16-bit one 50 + 50 = 100, so the rates differ by a factor of 1.5.

**核对**：官方答案无误（已用 Python 验算）。(b) 的关键：16 位总线搬一个 1 字节的数仍占一整个总线周期，多出的 8 位闲着，所以差距从 2 倍缩到 1.5 倍。

**笔记**：[[L06 计算机互连#2.3 三组线各自决定什么|L06 数据线宽度]]（课件 L06 第 16 页）；笔记与课件都没有这道算例。

### T2 Q9 三种访问方式

> **Q 9.** What are the differences among sequential access, direct access, and random access?

**官方答案要点**：Sequential — memory organised in records; access must follow a specific linear sequence. Direct — each block or record has a unique address based on physical location; access reaches the general vicinity directly, then searches, counts or waits sequentially to reach the final location. Random — each addressable location has a unique, physically wired-in addressing mechanism; access time is constant and independent of previous accesses.

**核对**：官方答案无误，与课件 L08 第 8–9 页的定义相同。课件第 10 页还有第四种"相联访问"（按内容而不是按地址取），本题没问。

**笔记**：[[L08 存储技术#1.4 四种访问方式|L08 四种访问方式]]。

### T2 Q10 三种映射方式

> **Q 10.** What are the differences among direct mapping, associative mapping, and set-associative mapping?

**官方答案要点**：Direct mapping maps each block of main memory into only one possible cache line. Associative mapping lets a block be loaded into any line. Set-associative mapping divides the cache into sets of lines; a block can go into any line of one particular set.

**核对**：官方答案无误，与课件 L09 第 15–16、24 页相同。三者其实是同一个参数——每组行数 k——的三种取值：k = 1 即直接映射，整个 Cache 只有一个组即全相联。

**笔记**：[[L09 高速缓存#5.2 直接映射（direct）|L09 直接映射]]、[[L09 高速缓存#5.3 全相联（associative）|L09 全相联]]、[[L09 高速缓存#5.4 组相联（set associative）|L09 组相联]]。

### T2 Q11 直接映射的三个字段

> **Q 11.** For a direct-mapped cache, a main memory address is viewed as consisting of three fields. List and define the three fields.

**官方答案要点**：A word field identifies a word or byte within a block; the remaining bits specify a block and split into a line field (which cache line) and a tag field (which of the blocks that can map to that line).

**核对**：官方答案无误。地址自高到低是 Tag | Line | Word（课件 L09 第 17、19 页）。

**笔记**：[[L09 高速缓存#5.2 直接映射（direct）|L09 直接映射]]。

### T2 Q12 全相联的两个字段

> **Q 12.** For an associative cache, a main memory address is viewed as consisting of two fields. List and define the two fields.

**官方答案要点**：A tag field uniquely identifies a block of main memory; a word field identifies a word or byte within the block.

**核对**：官方答案无误（课件 L09 第 16、23 页）。没有行号字段，因为块不固定去哪一行，所以判断命中要同时比对每一行的标记。

**笔记**：[[L09 高速缓存#5.3 全相联（associative）|L09 全相联]]。

### T2 Q13 组相联的三个字段

> **Q 13.** For a set-associative cache, a main memory address is viewed as consisting of three fields. List and define the three fields.

**官方答案要点**：A word field identifies a word or byte within a block; the remaining bits specify a block and split into a set field (which set) and a tag field (which of the blocks that can map to that set).

**核对**：官方答案无误。地址自高到低是 Tag | Set | Word（课件 L09 第 24–27 页）。

**笔记**：[[L09 高速缓存#5.4 组相联（set associative）|L09 组相联]]。

### T2 Q14 二路组相联的地址格式

> **Q 14.** A two-way set-associative cache has lines of 16 bytes and a total size of 8 kB. The 64-MB main memory is byte addressable. Show the format of main memory addresses.

**官方答案要点**：8 KB / 16 B = 512 lines → 256 sets of 2 lines → 8 set bits. 64 MB needs a 26-bit address; 64 MB / 16 B = 2²² blocks, so set + tag = 22 bits → tag = 14 bits; word = 4 bits. Format: TAG 14 | SET 8 | WORD 4.

**核对**：官方答案无误，各字段的式子见课件 L09 第 27 页。两道自查：14 + 8 + 4 = 26；$2 \times 2^{8+4} = 8192$ 字节 = 8 kB。

几乎同题：2023-24 Q2(c) [6]（题干是 "Calculate and show the configuration of designed main memory addresses"）。同型：2025-26 Q2(c) [6+2]，二路组相联、16 KB、块 32 字节、主存 16 MB、24 位地址；按同样四步是 512 行、256 组，划分 Tag 11 | Set 8 | Offset 5（我算的，已用 Python 验算）。

**笔记**：[[L09 高速缓存#5.6 真题现场：2023 卷 Q2(c)|L09 2023 卷 Q2(c) 的真题现场]]。

### T2 Q15 直接映射的地址划分与定位

> **Q 15.** Consider a machine with a byte addressable main memory of 216 bytes and block size of 8 bytes. Assume that a direct mapped cache consisting of 32 lines is used with this machine.
> a) How is a 16-bit memory address divided into tag, line number, and byte number?
> b) Into what line would bytes with each of the following addresses be stored?
> 0001 0001 0001 1011
> 1100 0011 0011 0100
> 1101 0000 0001 1101
> 1010 1010 1010 1010
> c) Suppose the byte with address 0001 1010 0001 1010 is stored in the cache. What are the addresses of the other bytes stored along with it?
> d) How many total bytes of memory can be stored in the cache?
> e) Why is the tag also stored in the cache?

（PDF 原文就印作 "216 bytes"，上标丢了；按 (a) 的 16 位地址，应为 2¹⁶ 字节。）

**官方答案要点**：a) 8 leftmost bits = tag, 5 middle bits = line number, 3 rightmost bits = byte number. b) slot 3; slot 6; slot 3; slot 21. c) 0001 1010 0001 1000 through 0001 1010 0001 1111. d) 256 bytes. e) Two items with different memory addresses can be stored in the same place in the cache; the tag distinguishes between them.

**核对**：官方答案无误（逐问用 Python 验算）。"slot"就是行。推导：(a) 块 8 字节 → 3 位；32 行 → 5 位；16 − 3 − 5 = 8 位标记。(b) 取中间 5 位：`00011` = 3、`00110` = 6、`00011` = 3、`10101` = 21；第一个和第三个地址落在同一行，标记不同（`00010001` 与 `11010000`），这正是 (e) 要说的。(c) 同一块的 8 个字节只差最低 3 位，换成 000 到 111 即可。(d) 32 × 8 = 256 字节。

**笔记**：[[L09 高速缓存#5.2 直接映射（direct）|L09 直接映射]]、[[L09 高速缓存#5.5 三张 Summary 合成一张表|L09 三种映射的公式表]]（课件 L09 第 17–19 页）；为什么要存标记，见 [[L09 高速缓存#5.1 为什么必须有映射|L09 为什么必须有映射]]（课件 L09 第 15 页：行远少于块，一行要轮流装不同的块）与 [[L08 存储技术#3.2 Cache/主存结构|L08 Cache/主存结构]]。

### T2 Q16 外部设备的三大类

> **Q 16.** List three broad classifications of external, or peripheral, devices.

**官方答案要点**：Human readable — suitable for communicating with the computer user; Machine readable — for communicating with equipment; Communication — for communicating with remote devices.

**核对**：官方答案无误，与课件 L10 第 6 页相同。那一页给的例子：视频显示终端与打印机；磁盘、磁带、传感器与执行器；远程终端或另一台计算机。

**笔记**：[[L10 输入输出#2.1 三类外部设备|L10 三类外部设备]]。

### T2 Q17 三种 I/O 技术

> **Q 17.** List and briefly define three techniques for performing I/O.

**官方答案要点**：Programmed I/O — the processor issues an I/O command on behalf of a process to an I/O module; the process then busy-waits for the operation to complete. Interrupt-driven I/O — the processor issues the command, continues executing subsequent instructions, and is interrupted by the I/O module when it has finished (the subsequent instructions may belong to the same process; otherwise the process is suspended and other work is done). DMA — a DMA module controls data exchange between main memory and an I/O module; the processor requests a block transfer and is interrupted only after the whole block has been transferred.

**核对**：官方答案无误，与课件 L10 第 15 页的三条定义一致。第 16 页的 2×2 表把三者的区别压成两个问题：传送经不经过处理器，用不用中断。

几乎同题：2023-24 Q2(a) [2+2+2]。相关：2024-25 Q2(a)(i) [4] 问 DMA 是什么、为什么对实时系统重要，前一半就是本题的 DMA 定义。

**笔记**：[[L10 输入输出#5.1 课件的 2×2 定位表|L10 三种 I/O 技术]]。

### T2 Q18 内存映射 I/O 与独立编址 I/O

> **Q 18.** 7.5 What is the difference between memory-mapped I/O and isolated I/O?

（题号后面的 "7.5" PDF 原文就印着，应是教材的习题编号，这是我推的。）

**官方答案要点**：Memory-mapped I/O: a single address space for memory locations and I/O devices; the processor treats the status and data registers of I/O modules as memory locations and uses the same machine instructions for both. Isolated I/O: a command specifies whether the address refers to memory or to an I/O device; the full range of addresses may be available for both.

**核对**：官方答案无误。课件 L10 第 20–21 页还多两点：内存映射只需要一根读线、一根写线，没有专门的 I/O 指令，可用的访存指令很多；独立编址需要 I/O 或内存选择线，有专门的 I/O 指令但条数有限。

**笔记**：[[L10 输入输出#6.2 两种编址方式|L10 两种编址方式]]。

### T2 Q19 识别发出中断的设备

> **Q 19.** When a device interrupt occurs, how does the processor determine which device issued the interrupt?

**官方答案要点**：Four general categories of techniques: multiple interrupt lines; software poll; daisy chain (hardware poll, vectored); bus arbitration (vectored).

**核对**：官方答案无误，只列了名字。各一句（课件 L10 第 28–29 页）：多条中断线靠线本身区分，但一条线上仍可能挂多个模块；软件轮询由中断服务程序逐个问各模块，费时间；菊花链让中断应答依次串过各模块，发出请求的模块送回一个向量（它的地址或唯一标识），处理器据此直接找到它的服务程序；总线仲裁要求模块先取得总线控制权再发中断请求，应答后由它把向量放上数据线。

**笔记**：[[L10 输入输出#7.5 设备识别：四类技术|L10 设备识别的四类技术]]。

### T2 Q20 Intel 8088 的端口数

> **Q 20.** On a typical microprocessor, a distinct I/O address is used to refer to the I/O data registers and a distinct address for the control and status registers in an I/O controller for a given device. Such registers are referred to as ports. In the Intel 8088, two I/O instruction formats are used. In one format, the 8-bit opcode specifies an I/O operation; this is followed by an 8-bit port address. Other I/O opcodes imply that the port address is in the 16-bit DX register. How many ports can the 8088 address in each I/O addressing mode?

**官方答案要点**：First mode: 2⁸ = 256 ports (typically allowing 128 devices); since the opcode specifies input or output, addresses can be reused, giving 256 input and 256 output port addresses. Second mode: 2¹⁶ = 64K port addresses.

**核对**：官方答案无误。"128 devices"的前提是每个设备占两个端口（数据一个、控制与状态一个），正是题干第一句的设定。n 位端口地址能区分 $2^n$ 个端口，和地址线宽度决定能寻址多少单元是同一个算法。

**笔记**：原理见 [[L06 计算机互连#2.3 三组线各自决定什么|L06 地址线也用来寻址 I/O 端口]]（课件 L06 第 17 页）、[[L10 输入输出#6.1 I/O 指令与地址|L10 I/O 指令与地址]]（课件 L10 第 20 页）；8088 的两种格式笔记与课件都没讲。

### T2 Q21 Zilog Z8000 的端口数

> **Q 21.** A similar instruction format is used in the Zilog Z8000 microprocessor family. In this case, there is a direct port addressing capability, in which a 16-bit port address is part of the instruction, and an indirect port addressing capability, in which the instruction references one of the 16-bit general purpose registers, which contains the port address. How many ports can the Z8000 address in each I/O addressing mode?

**官方答案要点**：Direct mode: 2¹⁶ = 64K ports. Indirect mode: the port address is in a 16-bit register, so again 2¹⁶ = 64K ports.

**核对**：官方答案无误。两种方式的端口地址都是 16 位，能区分的端口数相同；区别只在地址写在指令里，还是放在寄存器里——对应课件 L13 第 7、10 页的直接寻址与寄存器间接寻址。

**笔记**：原理同 [[#T2 Q20 Intel 8088 的端口数|T2 Q20 的 8088 端口数]]，见 [[L10 输入输出#6.1 I/O 指令与地址|L10 I/O 指令与地址]]；两种寻址见 [[L13 寻址方式与指令格式#3.2 七种逐个过|L13 七种寻址方式]]。

### T2 Q22 块 I/O 指令快多少

> **Q 22.** Consider a microprocessor that has a block I/O transfer instruction such as that found on the Z8000. Following its first execution, such an instruction takes five clock cycles to re- execute. However, if we employ a nonblocking I/O instruction, it takes a total of 20 clock cycles for fetching and execution. Calculate the increase in speed with the block I/O instruction when transferring blocks of 128 bytes.

**官方答案要点**：Non-block I/O: 20 × 128 = 2560 clock cycles. Block I/O: 5 × 128 = 640 clock cycles (ignoring the one-time fetch of the iterative instruction and its operands). "The speedup is (2560 − 640)/2560 = 0.75, or 75%."

**核对**：两个周期数无误；"speedup = 75%"把执行时间减少的比例当成了加速比。

> [!warning] 误 → 正：75% 是时间少了多少，不是快了多少
> **误**：Speedup = (2560 − 640)/2560 = 75%.
> **正**：The transfer time drops by (2560 − 640)/2560 = 75%; the speedup is 2560/640 = 4, i.e. the block I/O instruction makes the transfer 4 times as fast (a 300% increase in speed). If the first execution of the block instruction is counted at the full 20 cycles: 20 + 127 × 5 = 655 cycles, speedup ≈ 3.91.
> 理由：课件 L17 第 6 页给的加速比是旧时间除以新时间（单处理器的时间 ÷ N 个处理器的时间），第 8 页的例题把结果写成 "Speed up = 2.6 Times"；[[#T1 Q14 两台机器谁更快|T1 Q14]] 的官方答案也用"性能之比等于时间之比的倒数"。"时间减少 75%"与"快到 4 倍"说的是同一件事，75% 本身不能叫 speedup。三个数都已用 Python 验算。题干里的 "nonblocking" 指一次只搬一个字节的普通 I/O 指令，即"非块传送"，不是操作系统里的非阻塞 I/O（这句是我推的）。

同型：2022-23 Q2(d)(iii) [4]，配上 Z8000 那样的块传送指令后，中断服务程序搬每个字节从 8 μs 降到 2 μs。

**笔记**：[[L17 多核计算机#2.1 定律|L17 加速比的定义]]、[[L03 性能#5 直接比两台机器：比的是时间之比|L03 时间之比与性能之比]]、[[L10 输入输出#7.7 真题现场：2022 卷 Q2(d) 处理器占用率三连问|L10 2022 卷的块传送指令]]。

### T2 Q23 I/O 控制模块的寄存器个数

> **Q 23.** A system is based on an 8-bit microprocessor and has two I/O devices. The I/O controllers for this system use separate control and status registers. Both devices handle data on a 1-byte-at-a-time basis. The first device has two status lines and three control lines. The second device has three status lines and four control lines.
> a) How many 8-bit I/O control module registers do we need for status reading and control of each device?
> b) What is the total number of needed control module registers given that the first device is an output-only device?
> c) How many distinct addresses are needed to control the two devices?

**官方答案要点**：a) Each device needs one output port (from the processor's view) for commands and one input port for status. b) The first device needs only one data port; the second needs an input data port and an output data port; with one command and one status port per device, the total is seven. c) Seven.

**核对**：官方答案无误。(a) 的数字是每个设备 2 个：2 或 3 根状态线都装得进一个 8 位状态寄存器，3 或 4 根控制线都装得进一个 8 位控制寄存器。(b) 设备一是控制、状态、输出数据共 3 个，设备二是控制、状态、输入数据、输出数据共 4 个，合计 7。(c) 每个寄存器一个地址，共 7 个。题干特意说控制与状态寄存器分开，是和课件 L10 第 13 页说的"状态寄存器也可以兼作控制寄存器"区别开（第 22 页的例子里，地址 517 读出是状态、写入是命令）。

**笔记**：[[L10 输入输出#3.1 框图|L10 I/O 模块的框图]]（课件 L10 第 12–13 页：数据寄存器与状态/控制寄存器；控制多个设备的模块有唯一的一组地址）；这类数寄存器的题笔记与课件都没有。

### T2 Q24 什么是操作系统

> **Q 24.** What is an operating system?

**官方答案要点**：The operating system is the software that controls the execution of programs on a processor and manages the processor's resources.

**核对**：官方答案无误。课件 L04 第 4 页的说法是"管理其他所有程序的那个程序"，第 19 页说它也是资源管理者；第 5 页列的职责，笔记归成当界面、管资源、做管制三组。

**笔记**：[[L04 操作系统概述#1 操作系统是什么|L04 操作系统是什么]]。

### T2 Q25 操作系统的关键服务

> **Q 25.** List and briefly define the key services provided by an OS?

**官方答案要点**：Program creation (editors, debuggers and other aids); Program execution (load instructions and data into memory, initialise I/O devices and files, prepare other resources); Access to I/O devices ("each I/O device requires its own peculiar set of instructions or control signals"); Controlled access to files (account for the device and the file format on the storage medium); System access (control access to the system and its resources on shared or public systems); Error detection and response ("a variety of errors can occur while a computer system is running"); Accounting (collect usage statistics, monitor performance parameters such as response time).

**核对**：七项名目无误；其中两项只写了难处，没写 OS 做了什么。

> [!note] 补充：这两项把"OS 做了什么"写出来
> **作答**：Access to I/O devices: each device needs its own peculiar instructions or control signals; the OS hides these details behind a uniform interface, so programs access devices with simple reads and writes. / Error detection and response: the OS detects errors (hardware faults, memory errors, software errors such as arithmetic overflow or illegal memory access) and responds so as to clear the error with the least impact on running applications.
> 依据：课件 L04 第 9 页"OS 替你铺管道"（把琐碎的硬件抽象掉）、第 13 页"处理与外部设备之间的输入输出"、第 14 页"把运行状态与发生的错误通知应用或用户"、第 19 页"控制应用与 I/O 设备的执行，避免出错与误用"；列举的错误取自课件 L05 第 19 页的中断类别（程序中断、硬件故障）。

**课件没有**这张七项清单。课件 L04 第 13–14 页的 OS Services 是另一张六条的清单（两张清单笔记都写在 [[L04 操作系统概述#1 操作系统是什么|L04 操作系统是什么]]一节的末尾）：决定多任务的运行次序与时长，管理多个应用对内存的共享，处理与外部设备之间的输入输出，把运行状态与错误通知应用或用户，接管批处理作业（如打印），在多处理器上把程序分开运行。两张清单重合的主要是 I/O 与出错处理两项。相关笔记：[[L04 操作系统概述#3 抽象：操作系统在给硬件铺管道|L04 抽象]]、[[L04 操作系统概述#5 操作系统由哪些部件组成|L04 操作系统的部件]]、[[L05 计算机部件#5.2 四类中断|L05 四类中断]]。

### T2 Q26 进程与程序的区别

> **Q 26.** What is the difference between a process and a program?

**官方答案要点**：A process is a program in execution, together with all the state information required for execution.

**核对**：官方答案无误，但只写了进程这一半。

> [!note] 补充：问区别，两边对照着写
> **作答**：A program is a passive set of instructions stored on disk. A process is a program in execution: the program plus its execution context — its memory state (code, data, heap, stack), the CPU state (PC, SP and other registers) and the OS state, kept in its PCB. One program can run as several processes at the same time.
> 依据：课件 L04 第 43 页的两句定义（program 指存在磁盘上的指令，process 是带执行现场的程序）与执行现场的三部分；"同一个程序可以同时有多个进程"出自第 22 页；PCB 在第 44 页。

**笔记**：[[L04 操作系统概述#8.3 程序、进程、任务、线程|L04 程序、进程、任务、线程]]。

### T2 Q27 偏向近期少用 CPU 的调度

> **Q 27.** An I/O-bound program is one that, if run alone, would spend more time waiting for I/O than using the processor. A processor-bound program is the opposite. Suppose a short-term scheduling algorithm favors those programs that have used little processor time in the recent past. Explain why this algorithm favors I/O-bound programs and yet does not permanently deny processor time to processor-bound programs.

**官方答案要点**：I/O-bound programs use relatively little processor time and are therefore favoured. But if a processor-bound process is denied the processor long enough, it has used no processor time in the recent past, so the same algorithm will then grant it the processor; it is never permanently denied.

**核对**：官方答案无误。关键在 recent past：算法只看最近一段，被冷落的进程那段时间用 CPU 的记录是零，于是它的优先级自然回升，效果与老化相同。

**课件没讲** I/O 密集与处理器密集这对概念，笔记补在 [[L19 CPU 调度（上）#4.7 多级反馈队列（MLFQ）|L19 多级反馈队列]]一节。相关的有 [[L19 CPU 调度（上）#1.1 CPU 调度器|L19 短期调度器]]（课件 L19 第 3 页）；[[L19 CPU 调度（上）#4.7 多级反馈队列（MLFQ）|L19 多级反馈队列]] 让用完时间片的进程降级（第 24 页），I/O 密集的进程很少用完时间片，所以留在高优先级队列；防饥饿的 [[L19 CPU 调度（上）#4.4 优先级调度（PB）|L19 老化]]（第 17 页）。这两处对应是我推的。

## Tutorial 3

覆盖指令集、寻址方式与指令格式、处理器与流水线。

### T3 Q1 机器指令的要素

> **Q 1.** What are the typical elements of a machine instruction?

**官方答案要点**：The opcode, which specifies the operation to be performed; the source and destination operand references, which specify the input and output locations; and a next instruction reference, which is usually implicit.

**核对**：官方答案无误；课件 L11 第 8–9 页拆成四个：操作码、源操作数引用、结果操作数引用、下一条指令引用。第 31 页的 Sample Q1 与本题几乎同题："There are four common elements of machine instruction. What are these elements."

几乎同题：2023-24 Q3(a)(i) "There are four common elements of machine instruction. List any three of these elements." [3]。

**笔记**：[[L11 指令集的特征与功能（上）#2.1 四个要素|L11 四个要素]]、[[L11 指令集的特征与功能（上）#2.4 真题现场：2023 卷 Q3(a)(i) 指令的要素|L11 的真题现场]]。

### T3 Q2 指令集的五个设计议题

> **Q 2.** List and briefly explain five important instruction set design issues.

**官方答案要点**：Operation repertoire (how many and which operations, how complex); Data types; Instruction format (length in bits, number of addresses, field sizes); Registers (how many can be referenced, and their use); Addressing (the mode or modes by which an operand's address is specified).

**核对**：官方答案无误，与课件 L11 第 23 页五项相同。

**笔记**：[[L11 指令集的特征与功能（上）#6 设计一套指令集，要定哪五件事|L11 指令集设计的五件事]]。

### T3 Q3 IRA 码与压缩十进制

> **Q 3.** What is the relationship between the IRA character code and the packed decimal representation?

**官方答案要点**：For the IRA bit pattern 011XXXX, the digits 0 through 9 are represented by their binary equivalents, 0000 through 1001, in the rightmost 4 bits — the same code as packed decimal.

**核对**：官方答案无误。数字字符 '0'–'9' 的 IRA 码是 0x30–0x39（课件 L02 第 41 页的 ASCII 表；L11 第 28 页说 IRA 在美国就叫 ASCII，每个字符 7 位），低 4 位正好是这个数字在压缩十进制里的 4 位编码（L11 第 27 页）；所以把数字字符变成压缩十进制的一位，只要去掉高 3 位（与上 0x0F），两位这样的数字拼成一个字节（后半句是我推的）。

**笔记**：两半分别在 [[L11 指令集的特征与功能（上）#7.2 十进制为什么还要单独留一套|L11 压缩十进制]] 与 [[L11 指令集的特征与功能（上）#7.3 字符：IRA 与 ASCII|L11 IRA]]；两者的关系课件没有直接讲，笔记在 7.3 节讲开了：数字字符的低 4 位就是压缩十进制码。

### T3 Q4 算术移位与逻辑移位

> **Q 4.** What is the difference between an arithmetic shift and a logical shift?

**官方答案要点**：Logical shift: the bits are shifted left or right; the bit shifted out at one end is lost and a 0 is shifted in at the other. Arithmetic shift: treats the data as a signed integer and does not shift the sign bit; a right arithmetic shift replicates the sign bit into the position to its right; a left arithmetic shift performs a logical left shift on all bits but the sign bit, which is retained.

**核对**：官方答案无误，与课件 L12 第 17–18 页的定义一致，包括算术左移时符号位保持不变这一条。

同型：2023-24 Q3(a)(iii) [4]、2024-25 Q3(a)(iii) [5]，都给 10100110 算具体结果。

**笔记**：[[L12 指令集的特征与功能（下）#6.2 三种移位与旋转，区别在哪|L12 三种移位与旋转]]。

### T3 Q5 为什么需要转移控制指令

> **Q 5.** Why are transfer of control instructions needed?

**官方答案要点**：(1) Instructions must be executed many times — processing a table or list needs a loop, one sequence executed repeatedly; (2) virtually all programs involve decision making — do one thing if one condition holds, another otherwise; (3) a large program is hard to write correctly, so it helps to break the task into smaller pieces worked on one at a time.

**核对**：官方答案无误。三条对应课件 L12 第 24 页说的三种用途：循环、做判断、调用函数；第三条就是第 28 页过程调用的"模块化"理由。

**笔记**：[[L12 指令集的特征与功能（下）#8.1 三种办法|L12 转移控制]]、[[L12 指令集的特征与功能（下）#8.4 过程调用，以及返回地址放哪|L12 过程调用的两个理由]]。

### T3 Q6 大端与小端

> **Q 6.** What is the difference between big endian and little endian?

**官方答案要点**：Big-endian: a multibyte value is stored with its most significant byte at the lowest address. Little-endian: the most significant byte at the highest address.

**核对**：官方答案无误。ARM 由程序状态寄存器的 E 位选：E = 0 小端，E = 1 大端（课件 L12 第 7–8 页）。

**笔记**：[[L12 指令集的特征与功能（下）#2.4 同一个值，四个字节谁排在低地址|L12 大小端]]。

### T3 Q7 后变址与前变址

> **Q 7.** What is the difference between postindexing and preindexing?

**官方答案要点**：Both combine indirect addressing and indexing. With preindexing, the indexing is performed before the indirection; with postindexing, after the indirection.

**核对**：官方答案无误；但课件里同名的是 ARM 的另一个概念，容易串。

**课件没讲**这个通用定义，笔记补在 [[L13 寻址方式与指令格式#4.3 变址寻址|L13 变址寻址]]。把官方说的先后顺序套到课件 L13 的两个式子上——间接寻址 $\mathrm{EA} = (A)$（第 8 页）、变址 $\mathrm{EA} = A + (R)$（第 11、14 页）——就得到有效地址（我推的）：
- postindexing：$\mathrm{EA} = (A) + (R)$。先间接：按地址字段 $A$ 去内存取出一个地址；再变址：加上变址寄存器的内容。
- preindexing：$\mathrm{EA} = (A + (R))$。先变址：把 $A$ 与寄存器内容相加；再间接：算出的位置里装的才是操作数的地址。

> [!warning] 误 → 正：用 ARM 的前变址、后变址来答这道题
> **误**：答成"preindex 先把偏移加到基址寄存器再访存并写回，postindex 先用基址寄存器访存、再用偏移更新它"。
> **正**：本题问的是间接与变址合用时谁先谁后：postindexing $\mathrm{EA} = (A) + (R)$，preindexing $\mathrm{EA} = (A + (R))$。ARM 的 pre-index / post-index 里没有间接这一步，说的是偏移在访存之前还是之后加到基址寄存器上（课件 L13 第 18–19 页；第 19 页的标题印成了 Preindex，内容是后变址）。两者只是命名思路相同：变址做在关键一步之前，还是之后（这句是我推的）。

**笔记**：ARM 的同名概念见 [[L13 寻址方式与指令格式#5.1 Load/Store：偏移、前变址、后变址|L13 偏移、前变址、后变址]]；间接与变址各自的定义见 [[L13 寻址方式与指令格式#3.2 七种逐个过|L13 七种寻址方式]]、[[L13 寻址方式与指令格式#4.3 变址寻址|L13 变址寻址]]。

### T3 Q8 决定地址位用法的因素

> **Q 8.** What facts go into determining the use of the addressing bits of an instruction?

**官方答案要点**：Number of addressing modes (explicit modes need mode bits); number of operands (each operand may need its own mode indicator); register versus memory (the more operands in registers, the fewer bits needed); number of register sets (a functional split needs fewer bits for a fixed number of registers); address range (limited by address bits, hence displacement addressing); address granularity (word or byte addressing — byte addressing needs more bits for the same memory).

**核对**：官方答案无误，与课件 L13 第 25 页的六个因素逐项相同。

**笔记**：[[L13 寻址方式与指令格式#6.2 位怎么分：六个相互牵连的因素|L13 六个相互牵连的因素]]。

### T3 Q9 变长指令格式的利弊

> **Q 9.** What are the advantages and disadvantages of using a variable-length Instruction format?

**官方答案要点**：Advantages: easy to provide a large repertoire of opcodes with different opcode lengths; more flexible addressing, with various combinations of register and memory references plus addressing modes. Disadvantage: increased complexity of the CPU.

**核对**：官方答案无误。课件 L13 第 28 页把复杂在哪说成两条：处理器要动态判定指令边界，译码更复杂；事先不知道下一条有多长，只能每次取足最长指令的长度。优点那边，课件还多一条：能短则短，省内存。

**笔记**：[[L13 寻址方式与指令格式#6.4 变长指令：灵活的代价|L13 变长指令]]。

### T3 Q10 地址字段为 14 时操作数在哪

> **Q 10.** An address field in an instruction contains decimal value 14. Where is the corresponding operand located for:
> a) immediate addressing?
> b) direct addressing?
> c) indirect addressing?
> d) register addressing?
> e) e. register indirect addressing?

**官方答案要点**：a) the address field itself; b) memory location 14; c) the memory location whose address is in memory location 14; d) register 14; e) the memory location whose address is in register 14.

**核对**：官方答案无误。对应的公式依次是（课件 L13 第 16 页的汇总表）：立即，操作数 = A；直接，EA = A；间接，EA = (A)；寄存器，EA = R；寄存器间接，EA = (R)。(a) 的意思是操作数就是 14 本身，写在指令里。

同型：2023-24 Q3(a)(iv) [6]、2024-25 Q3(a)(iv) [3]、2025-26 Q3(c) [2+6+2]（2025-26 的两张图正是间接与寄存器间接）。

**笔记**：[[L13 寻址方式与指令格式#3.2 七种逐个过|L13 七种寻址方式]]、[[L13 寻址方式与指令格式#3.5 动手算一遍：同一组数据，六种方式各取到什么|L13 六种方式各取到什么]]。

### T3 Q11 PC 相对转移的地址字段

> **Q 11.** A PC- relative mode branch instruction is stored in memory at address $620_{10}$. The branch is made to location $530_{10}$. The address field in the instruction is 10 bits long. What is the binary value in the instruction?

**官方答案要点**：(PC + 1) + relative address = effective address; relative address = −621 + 530 = −91; in two's complement: 1110100101.

**核对**：官方答案无误（−91 的 10 位补码是 1110100101，即 0x3A5，已用 Python 验算）。两个前提：执行这条转移时 PC 已指向下一条指令 621；一条指令占一个可寻址单位。课件 L13 第 12 页的相对寻址正是"把下一条指令的地址加上地址字段"。

**笔记**：[[L13 寻址方式与指令格式#4.1 相对寻址|L13 相对寻址]]；补码见 [[L02 数制#3.4 补码：用取模的方式划|L02 补码]]。

### T3 Q12 间接寻址指令访存几次

> **Q 12.** How many times does the processor need to refer to memory when it fetches and executes an indirect-address-mode instruction if the instruction is:
> a) a computation requiring a single operand;
> b) a branch?

**官方答案要点**：a) 3 times: fetch instruction; fetch operand reference; fetch operand. b) 2 times: fetch instruction; fetch operand reference and load it into the PC.

**核对**：官方答案无误。(b) 少一次，因为转移指令的"操作数"就是目标地址：从内存取出这个地址、装进 PC，这条指令就执行完了；目标处那条指令是下一个指令周期的取指，不算在这一条里（这段解释是我推的）。

**笔记**：间接寻址取操作数要两次访存见 [[L13 寻址方式与指令格式#3.2 七种逐个过|L13 间接寻址]]（课件 L13 第 8 页），多出的那一次就是 [[L14 处理器结构与功能#3.1 四个阶段|L14 的间接周期]]（课件 L14 第 19 页）；转移指令那一半课件没讲，笔记补在 L13 间接寻址那一项，解释见本题的核对。

### T3 Q13 没有间接寻址时怎样取操作数

> **Q 13.** The IBM 370 does not provide indirect addressing. Assume that the address of an operand is in main memory. How would you access the operand?

**官方答案要点**：Load the address into a register, then use displacement addressing with a displacement of 0.

**核对**：官方答案无误。两条指令：先把内存里存着的那个地址装进某个寄存器；再用位移寻址、位移取 0，于是 $\mathrm{EA} = 0 + (R) = (R)$，等同于寄存器间接。代价是多一条指令、占用一个寄存器（这段展开是我推的）。

**课件没讲**"缺一种寻址方式时怎样用别的凑出来"，笔记补在 [[L13 寻址方式与指令格式#3.2 七种逐个过|L13 七种寻址方式]]的末尾；用到的两种方式（课件 L13 第 10–11 页）也在那一节。

### T3 Q14 32 位指令不如 16 位有用两倍

> **Q 14.** Justify the assertion that a 32-bit instruction is probably much less than twice as useful as a 16-bit instruction.

**官方答案要点**：The 32-bit length yields only incremental improvements; the 16-bit length can already include the most useful operations and addressing modes, so relatively we do not get twice as much "utility".

**核对**：官方答案无误。

课件只有一句相关的：L13 第 24 页说指令长度最明显的取舍，是"想要强大的指令集"与"要省空间"之间的权衡。我推的展开：多出的 16 位主要换来更多操作码和更大的地址范围，可最常用的操作与寻址方式在 16 位里已经装得下，新增的多是用得少的；代价却实打实翻倍——程序占的内存、取指占的总线带宽都是两倍。笔记补在 [[L13 寻址方式与指令格式#6.1 指令长度被什么牵制|L13 指令长度被什么牵制]]。

### T3 Q15 一地址指令最多几条

> **Q 15.** Assume an instruction set that uses a fixed 16-bit instruction length. Operand specifiers are 6 bits in length. There are K two-operand instructions and L zero-operand instructions. What is the maximum number of one-operand instructions that can be supported?

**官方答案要点**：Let X be the number of one-address instructions. Feasibility requires $K \times 2^6 \times 2^6 + X \times 2^6 + L = 2^{16}$, so $X = (2^{16} - K \times 2^6 \times 2^6 - L)/2^6$. Check: with K = L = 0, $X = 2^{16}/2^6 = 2^{10}$, as expected for 10 opcode bits and 6 address bits.

**核对**：思路无误；式子只在 L 是 64 的倍数时给出整数。

这种分法课件里有现成的例子：L13 第 29 页的 PDP-11 指令通常 16 位长，格式 1 是 4 位操作码加两个 6 位的源、目的字段，格式 5 是 10 位操作码加一个 6 位字段，格式 8 是 16 位全是操作码——正好对应本题的两地址、一地址、零地址指令。操作数少的指令把省下的操作数位拿去当操作码，这种做法常叫扩展操作码（expanding opcode），这个名字课件没有用，是我补的。

> [!warning] 误 → 正：最大条数要向下取整
> **误**：直接写 $X = (2^{16} - 2^{12}K - L)/2^{6}$。例如 K = 0、L = 1 时它等于 1023.98，条数不可能是小数。
> **正**：Each two-operand instruction uses 2¹² codes, each one-operand instruction 2⁶ codes, each zero-operand instruction 1 code, so 2¹²K + 2⁶X + L ≤ 2¹⁶. Zero-operand opcodes must be grouped under 10-bit prefixes, 64 per prefix, so they occupy ⌈L/64⌉ prefixes. Hence X_max = 2¹⁰ − 2⁶K − ⌈L/2⁶⌉, which equals the official expression rounded down.
> 理由：一条一地址指令独占一整组 64 个编码；零地址指令要凑满整组才能共用一个 10 位前缀，凑不满的那一组照样占掉一个前缀。用 Python 验算两层：两个缩小的模型上穷举全部合法的操作码分配（共 210 组 (K, L)），以及本题参数下 K、L 的全部 557,073 组取值，结果都与这个式子一致（K = 0、L = 1 时是 1023；K = 10、L = 100 时是 382）。

**笔记**：PDP-11 格式 1、5、8 与扩展操作码的计数见 [[L13 寻址方式与指令格式#6.3 四台机器，四个答案|L13 四台机器，四个答案]]；字段宽度决定种数见 [[L11 指令集的特征与功能（上）#3.1 比特层：字段宽度决定了这台机器的上限|L11 字段宽度是硬约束]]。

### T3 Q16 处理器寄存器的两种角色

> **Q 16.** What general roles are performed by processor registers?

**官方答案要点**：User-visible registers — let the machine- or assembly-language programmer minimise main-memory references by optimising register use. Control and status registers — used by the control unit to control the operation of the CPU and by privileged OS programs to control the execution of programs.

**核对**：官方答案无误，与课件 L14 第 7 页相同。

**笔记**：[[L14 处理器结构与功能#2.1 两种角色|L14 寄存器的两种角色]]。

### T3 Q17 条件码的作用

> **Q 17.** What is the function of condition codes?

**官方答案要点**：Condition codes are bits set by the CPU hardware as the result of operations (e.g. positive, negative, zero, overflow); besides storing the result, the operation sets a condition code, which a later conditional branch can test.

**核对**：官方答案无误，定义与课件 L14 第 9 页相同。ARM 的 N、Z、C、V 四个标志就是条件码（L12 第 31 页）。按 L14 第 10 页，它的好处是减少了需要的 COMPARE 与 TEST 指令，代价之一是流水线里要专门同步。

**笔记**：[[L14 处理器结构与功能#2.2 用户可见寄存器：四类|L14 用户可见寄存器]]、[[L14 处理器结构与功能#2.3 条件码的利与弊|L14 条件码的利与弊]]、[[L12 指令集的特征与功能（下）#9.1 四个标志|L12 ARM 的四个标志]]。

### T3 Q18 两段流水为什么减不了一半

> **Q 18.** Why is a two-stage instruction pipeline unlikely to cut the instruction cycle time in half, compared with the use of no pipeline?

**官方答案要点**：(1) Execution generally takes longer than fetch (it reads and stores operands and performs the operation), so the fetch stage may have to wait before it can empty its buffer. (2) A conditional branch makes the next instruction's address unknown, so fetch must wait for it from the execute stage, and execute may then wait while that instruction is fetched.

**核对**：官方答案无误。两条正是课件 L14 第 22 页两段流水展开图上的两个 Wait 自环和那条 New address 回箭头：两段不等长时快的等慢的；遇到转移，预取的那条要作废、重新取。

**笔记**：[[L14 处理器结构与功能#4.1 装配线的想法，以及两段流水|L14 两段流水]]。

### T3 Q19 流水线怎样处理条件转移

> **Q 19.** List and briefly explain various ways in which an instruction pipeline can deal with conditional branch instructions.

**官方答案要点**：Multiple streams (replicate the initial pipeline stages and fetch both paths); Prefetch branch target (prefetch the target as well as the next sequential instruction); Loop buffer (a small, very fast memory in the fetch stage holding the n most recently fetched instructions; check it for the target first); Branch prediction (predict whether the branch is taken and fetch accordingly); Delayed branch (rearrange instructions automatically so branches occur later than actually desired).

**核对**：官方答案无误，与课件 L14 第 35–36 页的五种逐项相同。第 39 页的 Sample Q3 与本题几乎同题："What are common approaches for dealing with conditional branches? Explain each method briefly."

**笔记**：[[L14 处理器结构与功能#5.4 处理条件转移的五种办法|L14 处理条件转移的五种办法]]。

### T3 Q20 5 GHz 的时钟周期

> **Q 20.** A microprocessor is clocked at a rate of 5 GHz.
> a) How long is a clock cycle?
> b) What is the duration of a particular type of machine instruction consisting of three clock cycles?

**官方答案要点**：a) 0.2 ns; b) 0.6 ns.

**核对**：官方答案无误：$\tau = 1/f = 1/(5 \times 10^9)$ s = 0.2 ns（课件 L03 第 11 页），三个周期 0.6 ns。

**笔记**：[[L03 性能#2.1 时钟从哪来，三个名字各指什么|L03 τ = 1/f]]。

## Tutorial 4

覆盖调度、超标量、并行处理与多核。

### T4 Q1 抢占式与非抢占式调度

> **Q 1.** What is pre-emptive scheduling and non-preemptive scheduling? Briefly describe the pros and cons of the latter.

**官方答案要点**
- Pre-emptive scheduling is based on timer interrupts: the OS may interrupt a running thread and move it to the ready state at will (usually when something more important arrives) or when it exceeds its time allocation.
- Non-preemptive scheduling: once running, a thread continues until it completes or voluntarily gives up the CPU.
- Cons of non-preemptive: a thread may monopolise the CPU, so all threads must cooperate; the response time of each thread cannot be guaranteed. Pros: minimum "contact" (context) switching, and "does not face deadlock problem".

**核对**：定义与缺点无误；优点最后一句说过了头，另有一处笔误（contact 应为 context）。

> [!warning] 误 → 正：非抢占式并不能免于死锁
> **误**：Non-preemptive scheduling does not face the deadlock problem.
> **正**：Non-preemptive scheduling is simple to implement and has fewer context switches and fewer synchronization problems, because a task is never switched out at an arbitrary point in its code. It does not by itself prevent deadlock: a task may block (e.g. wait for I/O or for another lock) while holding a resource, and two such tasks can wait for each other forever.
> 理由：课件 L20 第 13 页的死锁是"每个进程都占着一个资源，又在等别的进程占着的资源"，与 CPU 会不会被抢走无关；L19 第 4 页写明，非抢占式下进程进入等待状态（例如做 I/O）时也会让出 CPU，带着资源去等，就能形成那个互相等的圈。用 Python 按非抢占式模拟两个任务（A 占住 R1 后去做 I/O、让出 CPU，B 占住 R2 再去要 R1，A 回来再要 R2），两者确实互相等死。官方那句只在单处理器、任务持有资源期间从不让出 CPU 的条件下成立（这句是我推的）。

这道题与课件 L19 第 27 页的 Sample Question Q1 一字不差，课件没给答案。非抢占式的优缺点按课件第 4、5 页整理：优点是实现简单（第 4 页），切换少、同步问题少（第 5 页说抢占式难在同步与上下文切换）；缺点是一个任务能长期独占 CPU，急的、短的任务只能等，响应性与公平性差、响应时间没有保证（第 5 页说抢占式的好处正是没有哪个进程能长期独占 CPU）。

**笔记**：[[L19 CPU 调度（上）#1.2 非抢占式与抢占式|L19 两种调度方式]]、[[L19 CPU 调度（上）#1.3 Sample Question 第一问：非抢占式调度的优缺点|L19 Sample Q1 的答案]]。

### T4 Q2 死锁与饥饿

> **Q 2.** Briefly explain the terms deadlock and starvation. What is/are their difference(s)?

**官方答案要点**
- Deadlock: a number of concurrent processes all become blocked, each unable to proceed without a resource another holds, and none able to release the resources it holds.
- Starvation: a process is never given a resource it needs (including CPU time), even though the resource repeatedly becomes available, because it is always allocated to another (higher-priority) waiting process.
- Difference: in deadlock no progress is possible because the resources are never released; with starvation the system makes progress overall, at the expense of the process or processes that keep missing out.

**核对**：官方答案无误。一句话分开：死锁是谁都走不动、资源永远空不出来；饥饿是资源时常空出来，只是总轮不到某一个。饥饿的治法是老化（aging）：等得越久，优先级越高（课件 L19 第 17 页；饥饿的说法见第 15、17 页，死锁的定义见 L20 第 13 页）。

几乎同题：2024-25 Q4(d)(ii) "What is the concept of "starvation" in CPU scheduling? Briefly describe it." [2]，只问饥饿这一半。

**笔记**：死锁见 [[L20 CPU 调度（下）#3.2 死锁，以及互斥量与信号量|L20 死锁]]；饥饿与老化见 [[L19 CPU 调度（上）#4.3 最短剩余时间优先（SRTF）|L19 SRTF 的饥饿]]、[[L19 CPU 调度（上）#4.4 优先级调度（PB）|L19 优先级调度与老化]]。

### T4 Q3 四个周期任务用 EDF 调度

> **Q 3.** Our periodic real-time tasks as shown in Table below are to be run on a uniprocessor:
> a) Arrange these tasks using Earliest Deadline First (EDF).
> b) Determine whether the tasks can be schedule using EDF.
>
> | Task | Processing Time (ms) | Period (ms) | Deadline (ms) |
> | --- | --- | --- | --- |
> | T1 | 25 | 150 | 150 |
> | T2 | 7 | 40 | 40 |
> | T3 | 10 | 60 | 60 |
> | T4 | 10 | 30 | 30 |

（开头的 "Our" 按上下文应是 "Four"。）

**官方答案要点**：a) EDF schedules first the task whose deadline is earliest; reordered by decreasing priority: T4 (10, 30, 30), T2 (7, 40, 40), T3 (10, 60, 60), T1 (25, 150, 150). b) U = 10/30 + 7/40 + 10/60 + 25/150 = 0.333 + 0.175 + 0.1667 + 0.1667 = 0.842; "the sufficiency condition is given by U ≤ 1"; 0.84 ≤ 1, so the set is schedulable under EDF.

**核对**：官方答案无误（$U = 101/120 \approx 0.842$，已用 Python 验算；(b) 在答案页上是一张截图，数字已重新看图核过）。有两点可以写得更准。

> [!note] 补充：EDF 的优先级随时间变；U ≤ 1 是课件给的检验
> (a) 的次序只在 t = 0 成立：课件 L20 第 28 页写明 EDF 按绝对截止期限定优先级，优先级在运行中变化。
> **(a) 作答**：EDF assigns priorities dynamically, by absolute deadline. At t = 0 all four tasks are released together, so the order is T4 (deadline 30), T2 (40), T3 (60), T1 (150). After that, each new job's absolute deadline (its release time plus its period) decides its priority, so the order changes over time — e.g. at t = 30 the second job of T4 (deadline 60) pre-empts T1 (deadline 150).
>
> (b) 课件 L20 第 25 页把 $U \le 1$ 叫 EDF 的 test of schedulability，第 27 页说利用率不超过 100% 就没有任务误期。官方说它是充分条件，没错；在独立周期任务、截止期限等于周期、单处理器的前提下，它也是必要条件：$U > 1$ 时要做的活比时间还多，谁也排不下（这半句是我补的，见 [[L20 CPU 调度（下）#7.2 Sample Question 第二问：两条利用率不等式|L20 两条利用率不等式]]）。
> **(b) 作答**：U = 10/30 + 7/40 + 10/60 + 25/150 = 101/120 ≈ 0.842 ≤ 1, so the task set is schedulable under EDF.
> 用 Python 按 EDF 把超周期 600 ms 逐毫秒排了一遍，没有作业误期，空闲 95 ms，正好等于 $600 \times (1 - 101/120)$。
>
> > [!example]- 理解用、非作答：EDF 的前 150 ms，以及换成 RMS 会怎样
> > 0–150 ms 的 EDF 排法（截止期限相同时，先释放的先执行）：
> > T4（0–10）→ T2（10–17）→ T3（17–27）→ T1（27–30）→ T4（30–40）→ T2（40–47）→ T1（47–60）→ T4（60–70）→ T3（70–80）→ T2（80–87）→ T1（87–90）→ T4（90–100）→ T1（100–106）→ 空闲（106–120）→ T4（120–130）→ T2（130–137）→ T3（137–147）→ 空闲（147–150）。
> > T1 的第一个作业被切成四段（27–30、47–60、87–90、100–106），合计 25 ms，在 106 完成，早于截止期限 150。
> > 同一组任务用 RMS：4 个任务的利用率上界是 $4(2^{1/4} - 1) \approx 0.757$，而 $U \approx 0.842$ 超过了它，利用率检验下不了结论。按 L20 那道真题用过的响应时间分析算，四个任务的最坏情况响应时间是 T4 10、T2 17、T3 27、T1 106，都不超过各自的周期，所以 RMS 也排得下（已用 Python 验算）。

同型：2022-23 Q4(c) [3+3+5]（RMS 与 EDF 的比较、利用率、画 RMS 调度）、2024-25 Q1(c)(d)(e) [5+3+4]（利用率与 RMS 上界）、2025-26 Q4(f) [4]（EDF 相对 RMS 的优点）；课件 L20 第 31 页的 Sample Q2 问的是 RMS 与 EDF 的利用率不等式。

**笔记**：[[L20 CPU 调度（下）#6.1 规则与可调度性检验|L20 EDF 的规则与检验]]、[[L20 CPU 调度（下）#7.2 Sample Question 第二问：两条利用率不等式|L20 两条利用率不等式]]；响应时间分析在 [[L20 CPU 调度（下）#8.3 (iii) RMS 调度|L20 2022 卷 RMS 调度]] 末尾的折叠里。

### T4 Q4 超标量的本质特征

> **Q 4.** What is the essential characteristic of the superscalar approach to processor design?

**官方答案要点**：A superscalar processor uses multiple independent instruction pipelines; each pipeline has multiple stages and so handles several instructions at a time; the multiple pipelines add a new level of parallelism, so multiple streams of instructions are processed at a time.

**核对**：官方答案无误。课件 L15 第 3–4 页的说法：有多个功能部件、每个本身是一条流水线，能在不同流水线里独立、并发地执行指令，还可以进一步不按程序顺序执行。

**笔记**：[[L15 指令级并行#1.1 名字与定义|L15 超标量的定义]]、[[L15 指令级并行#1.2 标量组织与超标量组织|L15 标量与超标量组织]]。

### T4 Q5 超标量与超流水线的区别

> **Q 5.** What is the difference between the superscalar and superpipelined approaches?

**官方答案要点**：Superpipelining exploits the fact that many pipeline stages perform tasks that need less than half a clock cycle; a doubled internal clock speed allows two tasks in one external clock cycle.

**核对**：官方答案无误，与课件 L15 第 6 页逐字相同，但只写了超流水线一边。

> [!note] 补充：问区别，把超标量一边也写上
> **作答**：Superscalar replicates the pipeline: several instructions are issued and executed in parallel in each clock cycle, using multiple pipelined functional units (parallelism in space). Superpipelining deepens the pipeline: many stages need less than half a clock cycle, so each stage's work is split into two non-overlapping halves; with a doubled internal clock, two stages complete per external clock cycle and a new instruction can start every half cycle (parallelism in time).
> 依据：课件 L15 第 3–4 页（超标量有多个各自流水化的功能部件，指令在不同流水线里独立、并发地执行）与第 7–9 页（三种方式画在同一张图上：普通流水线每个时钟周期发射一条；2 度超流水线每个时钟周期做完两段，每段拆成两个半周期；2 度超标量每一段并行做两份）。

相关：2024-25 Q3(b)(ii)(iii) [5+1] 要画 3 度超标量的时序、算省了几个周期，用的是课件第 7–9 页那张对比图的画法。

**笔记**：[[L15 指令级并行#2.1 超流水线|L15 超流水线]]、[[L15 指令级并行#2.2 三种方式放在一张图里|L15 三种方式的对比]]。

### T4 Q6 五种相关的定义

> **Q 6.** Briefly define the following terms:
> - True data dependency
> - Procedural dependency
> - Resource conflicts
> - Output dependency
> - Antidependency.

**官方答案要点**：True data dependency — a second instruction needs data produced by the first. Procedural dependency — the instructions following a branch (taken or not) depend on it and cannot execute until the branch has executed. Resource conflict — two or more instructions compete for the same resource at the same time. Output dependency — two instructions update the same register, so the later one must update later. Antidependency — a second instruction destroys a value that the first instruction uses.

**核对**：官方答案无误，与课件 L15 第 10–13 页的五种根本限制相同；其中三种"相关"就是课件 L14 第 33–34 页的写后读、读后写、写后写。课件 L15 第 29 页的 Sample Q1 问的也是这几种限制（同型）。

同型：2023-24 Q3(c)(i)(ii) [1+1]、2024-25 Q3(b)(i) [4]、2025-26 Q4(a)(b) [4+4]，都考数据相关或数据冒险。

**笔记**：[[L15 指令级并行#3.2 五种根本限制|L15 五种根本限制]]、[[L14 处理器结构与功能#5.2 三种数据冒险|L14 三种数据冒险]]。

### T4 Q7 超标量处理器组织的关键要素

> **Q 7.** What are the key elements of a superscalar processor organization?

**官方答案要点**：(1) Instruction fetch strategies that fetch multiple instructions at once, often predicting the outcomes of conditional branches and fetching beyond them (multiple fetch and decode stages, branch prediction logic). (2) Logic for determining true dependencies involving register values, and mechanisms for communicating these values to where they are needed during execution. (3) Mechanisms for initiating, or issuing, multiple instructions in parallel. (4) Resources for parallel execution — multiple pipelined functional units and memory hierarchies able to service multiple memory references at once. (5) Mechanisms for committing the process state in correct order.

**核对**：官方答案无误。

**课件没讲**这张五要素清单（课件 L15 只分散讲了转移预测、发射策略、指令窗口、寄存器重命名，第 15–27 页），笔记把它补在五个过程之后。与它大体对得上的，是 [[L15 指令级并行#7 课件之外：2023 卷 Q4(a) 超标量处理的概念流程|L15 按教材整理的五个过程]]：取指与转移预测对要素 1；派发（查相关、重命名、送进指令窗口）对要素 2 的前半（判定真数据相关），要素 2 的后半（执行时把寄存器值送到需要处）落在执行；发射对要素 3，执行对要素 4，重排与提交对要素 5。要素说的是"硬件里要有什么"，过程说的是"指令依次经过什么"，是同一张图的两种读法（这个对应是我推的）。

相关：2023-24 Q4(a) [6]、2024-25 Q4(a) [5] 问的是超标量处理的概念流程，也就是笔记 L15 第 7 节那五个过程。

### T4 Q8 三种计算机系统组织

> **Q 8.** List and briefly define three types of computer system organization.

**官方答案要点**：SISD — a single processor executes a single instruction stream on data stored in a single memory. SIMD — a single machine instruction controls the simultaneous, lockstep execution of a number of processing elements, each with its own data memory, so each instruction operates on a different data set in each processor. MIMD — a set of processors simultaneously execute different instruction sequences on different data sets.

**核对**：官方答案无误。课件 L16 第 4–5 页列的是四类，官方略去的第四类是 MISD（课件注明它没有商业实现）；第 32 页的 Sample Q1 问的就是四类。

同型：2023-24 Q4(b) [3]，四类里任列三类。

**笔记**：[[L16 并行处理#1.1 按指令流与数据流分四类|L16 四类并行处理器]]、[[L16 并行处理#1.4 真题现场：2023 卷 Q4(b) 四类并行处理器|L16 的真题现场]]。

### T4 Q9 SMP 的特征

> **Q 9.** What are the chief characteristics of an SMP?

**官方答案要点**：(1) Two or more similar processors of comparable capability. (2) They share the same main memory and I/O facilities, interconnected by a bus or other internal connection, so memory access time is about the same for each processor. (3) All processors share access to I/O devices, through the same or different channels. (4) All processors can perform the same functions (hence "symmetric"). (5) The system is controlled by an integrated operating system that provides interaction between processors and their programs at the job, task, file and data-element levels.

**核对**：官方答案无误，与课件 L16 第 8 页五条相同（原文第 2 条前多印了一个 "2."）。

**笔记**：[[L16 并行处理#2.1 五个特征|L16 SMP 的五个特征]]。

### T4 Q10 SMP 相比单处理器的优点

> **Q 10.** What are some of the potential advantages of an SMP compared with a uniprocessor?

**官方答案要点**：Performance (work that can be done partly in parallel runs faster); Availability (failure of one processor does not halt the machine; it continues at reduced performance); Incremental growth (add a processor to enhance performance); Scaling (vendors offer a range of products by the number of processors).

**核对**：官方答案无误，与课件 L16 第 9–10 页相同。

**笔记**：[[L16 并行处理#2.2 相比单处理器的四个潜在优点|L16 四个潜在优点]]。

### T4 Q11 SMP 的操作系统设计问题

> **Q 11.** What are some of the key OS design issues for an SMP?

**官方答案要点**：Simultaneous concurrent processes (OS routines must be reentrant; OS tables and structures must be managed to avoid deadlock or invalid operations); Scheduling (any processor may schedule, so conflicts must be avoided; ready processes are assigned to available processors); Synchronization (shared address spaces and I/O resources need mutual exclusion and event ordering); Memory management (all uniprocessor issues, plus exploiting hardware parallelism and coordinating paging across processors); Reliability and fault tolerance (graceful degradation when a processor fails; the OS must recognise the loss and restructure its tables).

**核对**：官方答案无误，与课件 L16 第 17–19 页五条相同。原文 "IS code" 应为 "OS code"；"as is discussed in Chapter 8" 指的是教材的章节号（我推的）。

**笔记**：[[L16 并行处理#3 多处理器操作系统的设计考虑|L16 多处理器操作系统的设计考虑]]。

### T4 Q12 软件与硬件缓存一致性方案

> **Q 12.** What is the difference between software and hardware cache coherent schemes?

**官方答案要点**：Software schemes avoid extra hardware circuitry and logic by relying on the compiler and operating system to deal with the problem; in hardware schemes, the cache coherence logic is implemented in hardware.

**核对**：官方答案无误，课件 L16 第 22 页的第一句就是官方软件办法那一句。课件还补了细节：软件办法把检测开销从运行时移到编译时，或者标记出不能安全缓存的数据（太保守），或者找出共享变量可以安全缓存的时段（第 22 页）；硬件办法分目录协议与监听协议两类（第 23 页）。

**笔记**：[[L16 并行处理#4.2 软件办法|L16 软件办法]]、[[L16 并行处理#4.3 硬件办法：目录协议与监听协议|L16 两类硬件协议]]。

### T4 Q13 两级 Cache 上的 MESI

> **Q 13.** Consider an SMP with both L1 and L2 caches using the MESI protocol. One of four states is associated with each line in the L2 cache. Are all four states also needed for each line in the L1 cache? If so, why? If not, explain which state or states can be eliminated.

**官方答案要点**：If the L1 cache uses a write-through policy (as on the S/390 described in the textbook's Section 17.2), the L1 cache does not need to know the M state. If the L1 cache uses write-back, a full MESI protocol is needed between L1 and L2.

**核对**：官方答案无误。

**课件没讲**两级 Cache 上的 MESI，L16 第 29–30 页只讲了单级；笔记补在 [[L16 并行处理#4.6 MESI：写作废协议给每一行标四种状态|L16 MESI]] 一节末尾。L16 第 21 页对写直达的定义是每次写都同时写进主存，主存因此总是有效。把这条定义里的主存换成 L1 下面的 L2，就得出官方答案的道理（这一推广与下面的解释是我推的）：L1 写直达到 L2 时，L1 里任何一行都不会比 L2 里的新，"修改"态在 L1 用不上，由 L2 代表这一对 Cache 去监听总线、记 M、E、S、I；L1 若是写回，它可能持有比 L2 更新的数据，就得自己分清这一行改没改过、别处有没有副本，四种状态都要。相关：[[L16 并行处理#4.6 MESI：写作废协议给每一行标四种状态|L16 MESI]]、[[L09 高速缓存#7.3 两种策略|L09 写直达与写回]]。

相关：2024-25 Q4(b) [2+2+2] 考的是单级 MESI 的状态表（课件 L16 第 30 页）：哪两态别的 Cache 不能有副本、哪两态主存是有效的、哪两态写这一行不上总线。

### T4 Q14 流水线、超标量与同时多线程

> **Q 14.** Summarize the differences among simple instruction pipelining, superscalar, and simultaneous multithreading.

**官方答案要点**：Pipelining — instructions pass through a pipeline of stages, so while one instruction is in one stage another is in another stage. Superscalar — multiple pipelines are built by replicating execution resources, enabling parallel execution of instructions in parallel pipelines as long as hazards are avoided. SMT — register banks are replicated so that multiple threads can share the pipeline resources.

**核对**：官方答案无误。课件 L17 第 4 页的框图里：超标量只有一个程序计数器、一套寄存器；SMT 有 n 个程序计数器、n 套寄存器，几个线程的指令一起送进同一组执行单元。

**笔记**：[[L17 多核计算机#1.2 三步变化：流水线、超标量、同时多线程|L17 三步变化]]。

### T4 Q15 能随核数扩展吞吐的应用

> **Q 15.** List some examples of applications that benefit directly from the ability to scale throughput with the number of cores.

**官方答案要点**：Multi-threaded native applications (a small number of highly threaded processes; e.g. Lotus Domino, Siebel CRM); Multi-process applications (many single-threaded processes; e.g. Oracle database, SAP, PeopleSoft); Java applications (the language and the JVM are multithreaded; e.g. Java application servers, Tomcat, all J2EE-based applications); Multi-instance applications (run several instances in parallel, with virtualization if isolation is needed).

**核对**：官方答案无误（题目问的是 some examples）；课件 L17 第 12 页列的是五类，多一类数据库管理系统，排在第一。

> [!note] 补充：按课件写全五类
> **作答**：Database management systems; multi-threaded native applications (thread-level parallelism); multi-process applications (process-level parallelism); Java applications; multi-instance applications (application-level parallelism).
> 官方只把 Oracle 数据库当成多进程应用的一个例子；括号里的三种并行层次是课件第 12 页的原话。

**笔记**：[[L17 多核计算机#3.1 哪些应用能用好多核|L17 哪些应用能用好多核]]。

### T4 Q16 多核组织的主要设计变量

> **Q 16.** At a top level, what are the main design variables in a multicore organization?

**官方答案要点**：The number of core processors on the chip; the number of levels of cache memory; the amount of cache memory that is shared.

**核对**：三条无误，但不全：课件 L17 第 13 页列的是五个变量，那一页开头 "At a top level of description, the main variables in a multicore organization are as follows" 与本题题干几乎一样。

> [!note] 补充：按课件写全五个变量
> **作答**：The number of core processors on the chip; the number of levels of cache memory; how cache memory is shared among cores; whether simultaneous multithreading (SMT) is employed; the types of cores.
> 官方的三条对应其中前三条；第三条课件的说法是"怎样共享"，官方写成"共享多少"。

**笔记**：[[L17 多核计算机#3.2 多核组织的五个变量|L17 多核组织的五个变量]]。

### T4 Q17 共享 L2 的优点

> **Q 17.** List some advantages of a shared L2 cache among cores compared to separate dedicated L2 caches for each core.

**官方答案要点**：(1) Constructive interference can reduce overall miss rates: a block brought in by a thread on one core is already in the shared cache when a thread on another core needs it soon after. (2) Data shared by several cores is not replicated at the shared cache level. (3) With proper replacement algorithms, the share of cache each core gets is dynamic, so threads with less locality can use more cache. (4) Interprocessor communication is easy, via shared memory locations. (5) A shared L2 confines the cache coherency problem to the L1 level.

**核对**：官方答案无误。

**课件没讲**这五条：课件 L17 第 14–17 页只画了四种 Cache 组织的框图、各举一个实例，没有比利弊；笔记补在 [[L17 多核计算机#3.3 四种 Cache 组织|L17 四种 Cache 组织]]。官方五条本身已经带着理由；压成一句（我推的）：共享的 L2 让一个核取进来的块别的核接着就能命中，同一份数据只存一份、容量按需分配，核之间经 L2 交换数据，要保持一致的只剩各核私有的 L1。

相关：2024-25 Q4(c)(i) [4] 要画图比较独占 L1 与共享 L2 两种组织（课件 L17 第 14、16 页的框图）。

## tutorial 考到、课件没讲或讲得不够的点

"课件"一列写课件里有没有这一点：有就写页码，这些点按课件口径讲；没有的，各题下标了"我补的"或"我推的"及依据。"笔记补在"一列是笔记里讲这一点的小节。

| 考点 | 题 | 课件 | 笔记补在 |
| --- | --- | --- | --- |
| 组成与体系结构之分 | [[#T1 Q1 组成与体系结构\|T1 Q1]] | 无；参考书 Stallings 见 L00 第 13 页 | [[L11 指令集的特征与功能（上）#1.2 指令集：唯一的约定面\|L11 指令集：唯一的约定面]] |
| 结构与功能之分 | [[#T1 Q2 结构与功能\|T1 Q2]] | 无；四种功能的名字见 L11 第 18 页 | [[L05 计算机部件#3.1 顶层视图\|L05 顶层视图]] |
| 是不是嵌入式的十个判例 | [[#T1 Q7 十个例子是不是嵌入式\|T1 Q7]] | 判据在 L01 第 18–19 页，没有判例 | [[L01 实时系统#7 嵌入式系统\|L01 嵌入式系统]]的折叠框 |
| 实时应用的四类 | [[#T1 Q10 实时应用的四类\|T1 Q10]] | 无 | [[L20 CPU 调度（下）#2.2 周期任务、偶发任务、非周期任务\|L20 任务三分之后]] |
| 数据流分析；推测执行 | [[#T1 Q11 当代处理器的提速技术\|T1 Q11]] | 前者无；后者只在 L15 第 26 页提到推测地取转移目标 | [[L15 指令级并行#6 转移预测\|L15 转移预测]] |
| MIC | [[#T1 Q12 多核、MIC 与 GPGPU\|T1 Q12]] | 无 | [[L17 多核计算机#1.1 多核是什么\|L17 多核是什么]] |
| 基准程序应有的四个特性 | [[#T1 Q13 基准程序应有的特性\|T1 Q13]] | 无；L03 第 4 页只说要讲基准测试 | [[L03 性能#6 多个基准程序：三种均值该用哪一个\|L03 基准程序的四个特性]] |
| 操作系统的七项服务 | [[#T2 Q25 操作系统的关键服务\|T2 Q25]] | 这七项无；L04 第 13–14 页另有六条 OS Services | [[L04 操作系统概述#1 操作系统是什么\|L04 操作系统是什么]]，两张清单都在 |
| I/O 密集与处理器密集 | [[#T2 Q27 偏向近期少用 CPU 的调度\|T2 Q27]] | 无 | [[L19 CPU 调度（上）#4.7 多级反馈队列（MLFQ）\|L19 多级反馈队列]] |
| IRA 码与压缩十进制的关系 | [[#T3 Q3 IRA 码与压缩十进制\|T3 Q3]] | 两半分别在 L11 第 27、28 页，关系没讲 | [[L11 指令集的特征与功能（上）#7.3 字符：IRA 与 ASCII\|L11 字符：IRA 与 ASCII]] |
| 前变址、后变址的通用定义 | [[#T3 Q7 后变址与前变址\|T3 Q7]] | 无；ARM 的同名概念在 L13 第 18–19 页 | [[L13 寻址方式与指令格式#4.3 变址寻址\|L13 变址寻址]]，与 ARM 的对照在 [[L13 寻址方式与指令格式#5.1 Load/Store：偏移、前变址、后变址\|L13 的 ARM Load/Store]] |
| 间接寻址的转移指令访存几次 | [[#T3 Q12 间接寻址指令访存几次\|T3 Q12]] | 只有取操作数的情形（L13 第 8 页） | [[L13 寻址方式与指令格式#3.2 七种逐个过\|L13 间接寻址一项]] |
| 没有间接寻址时怎样取操作数 | [[#T3 Q13 没有间接寻址时怎样取操作数\|T3 Q13]] | 无 | [[L13 寻址方式与指令格式#3.2 七种逐个过\|L13 七种寻址方式的末尾]] |
| 32 位指令不如 16 位有用两倍 | [[#T3 Q14 32 位指令不如 16 位有用两倍\|T3 Q14]] | 只有 L13 第 24 页一句取舍 | [[L13 寻址方式与指令格式#6.1 指令长度被什么牵制\|L13 指令长度被什么牵制]] |
| 扩展操作码与条数计算 | [[#T3 Q15 一地址指令最多几条\|T3 Q15]] | L13 第 29 页 PDP-11 的格式 1、5、8 就是这种分法 | [[L13 寻址方式与指令格式#6.3 四台机器，四个答案\|L13 的 PDP-11]] |
| 超标量处理器组织的五个要素 | [[#T4 Q7 超标量处理器组织的关键要素\|T4 Q7]] | 无 | [[L15 指令级并行#7 课件之外：2023 卷 Q4(a) 超标量处理的概念流程\|L15 五个过程之后]] |
| 两级 Cache 上的 MESI | [[#T4 Q13 两级 Cache 上的 MESI\|T4 Q13]] | 只有单级 MESI（L16 第 29–30 页） | [[L16 并行处理#4.6 MESI：写作废协议给每一行标四种状态\|L16 MESI 一节末尾]] |
| 共享 L2 相对独占 L2 的优点 | [[#T4 Q17 共享 L2 的优点\|T4 Q17]] | 只有框图（L17 第 14–17 页） | [[L17 多核计算机#3.3 四种 Cache 组织\|L17 四种 Cache 组织]] |
