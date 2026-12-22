---
chapter: 复习
status: 已完成
---

# IS 背诵清单

> [!info] 这一篇收什么
> 收考卷上要手写的文字题：定义、列举、对比、优缺点、"为什么"，按讲次排；每条是一行中文标题、几行英文要点、一行出处。
> 英文一句一行，加粗的是得分短语；画图题附一张能照着画的英文图。
> 标题下面一行写考过几次、各几分，标题前的 ★ 表示考过三次及以上；写"没有考过"的是今年各讲讲过、往年卷没有考的内容，前半今年大改，这类条目多在前半。
> 要手算的式子和步骤在《IS 公式与算法卡》，原题和完整的考场答案在《IS 从题目入手》。

## L1-2 信息安全基础

### CIA 三属性与场景分析

考过 2 次：2023 Q1(a)(i) 8 分、(ii) 7 分，同一题干下的两个场景；题面要求分析 CIA 的每一项（analyse all aspects of CIA），没受攻击的也要说理由。
- **Confidentiality** means preserving authorised restrictions on access and disclosure; it is lost when information is **disclosed without authorisation**.
- **Integrity** means guarding against improper modification or destruction; it is lost when information is **modified or destroyed without authorisation**.
- **Availability** means **timely and reliable access** to information; it is lost when **access is disrupted**.
- Copying a report one is not allowed to see is an **unauthorised disclosure**: **confidentiality is attacked**.
- Copying leaves **the original unmodified**, so the report's integrity is intact; submitting the copy as one's own makes **the assessment records false**, an attack on **the integrity of the records**; availability is not attacked, because **the owner still has the report**.
- A DDoS attack **compromises availability**; confidentiality is not attacked because **the attacker reads nothing**; integrity is attacked only if the crash **corrupts unsaved files**.

出处 [[L1-2 信息安全基础#^l12-cia|CIA 三属性]]；[[L1-2 信息安全基础#^l12-cia-steps|逐项判 C、I、A]]；[[L1-2 信息安全基础#^l12-cia-ddos|网店被 DDoS]]

### 备份与冗余复制

没有考过；Tutorial 1 的案例 2（客户数据库的 CIA 定级）用到。
- **Backups give recoverability**: they decide **to which point in time** the data can be restored after an incident.
- **Redundancy and replication give availability**: a second system, or a copy kept continuously in step, **keeps the service running during a failure**.
- **Replication does not replace backups**: an accidental deletion or a **ransomware encryption is copied to the replica at once**, so both copies are lost.

出处 [[L1-2 信息安全基础#^l12-backup-replication|备份与复制]]

### CIA 之外的三种属性

没有考过；2023 Q1(a)(i) 的答案用到真实性。
- **Authenticity**: the message or identity is **genuine**, really coming from the claimed source; it is lost when someone is **impersonated**.
- **Accountability**: every action can be **traced to the person who did it**; it is lost when, for example, a whole team **shares one admin account**.
- **Non-repudiation**: the sender or receiver **cannot later deny** sending or receiving a message; it is provided by **digital signatures** with **trusted timestamps**.

出处 [[L1-2 信息安全基础#^l12-extensions|另外三种属性]]

### 被动攻击与主动攻击（配图）

考过 1 次：模拟卷 Q1(c) 7 分，借助图解释主动攻击并举例；官方答案的例子另列了抵赖（repudiation）。
- **Passive attack**: the attacker only **eavesdrops on or monitors** the transmission to **obtain information**; it threatens **confidentiality**.
- Passive attacks are **very hard to detect** but can be **prevented by encryption**; the two types are **release of message contents** and **traffic analysis**.
- Encryption does not stop traffic analysis: who talks to whom, how often and how much are still visible.
- **Active attack**: the attacker **modifies the data stream or creates a false stream**, so the message that arrives is **not the message that was sent**; it threatens **integrity and availability**, and masquerade also threatens authenticity.
- Active attacks are **easy to detect** but **very hard to prevent absolutely**, so the strategy is to **detect and recover**; detection also deters.
- The four active attacks:
	- **Masquerade** (path ②): one entity **pretends to be another**, e.g. an e-mail that appears to come from the Head of School asking Finance to pay.
	- **Replay** (① capture, ② later): a valid data unit is **captured and retransmitted later** to produce an unauthorised effect, e.g. a captured login.
	- **Modification of messages** (① and ②): part of a legitimate message is **altered, delayed or reordered**, e.g. the payee of a payment order is changed.
	- **Denial of service** (path ③): **normal use of a facility is prevented**, e.g. a botnet floods a web server.

照着画的图：
![[Q 主动攻击.png|520]]
① 是 Darth 截下 Alice 的消息，② 是 Darth 发给 Bob 的消息，③ 是 Alice 到 Bob 的正常路径；红色是 Darth 的动作，虚线是原来的通信。

出处 [[L1-2 信息安全基础#^l12-passive-active|被动与主动攻击对照]]；[[L1-2 信息安全基础#^l12-passive-attacks|被动攻击两种]]；[[L1-2 信息安全基础#^l12-active-attacks|主动攻击四种]]

### 端口扫描算哪一类攻击

没有考过；Tutorial 1 的案例 9 要先把五种攻击分成被动、主动。
- **Port scanning** sends **probe packets** to a server's ports to find which services are listening and where the weaknesses are, usually **before an attack**.
- It is **active, not passive**: it **transmits to the target** and can be **logged by an intrusion detection system (IDS)**, while a passive attack only listens.
- It is **active reconnaissance**: it is **none of the four active attacks** (masquerade, replay, modification, denial of service) and does no damage by itself.

出处 [[L1-2 信息安全基础#^l12-port-scan|端口扫描的归类]]

### STRIDE

没有考过。
- STRIDE asks, for every component of a design, **which property an attacker could break**.
- **S**poofing → authenticity; **T**ampering → integrity; **R**epudiation → non-repudiation.
- **I**nformation disclosure → confidentiality; **D**enial of service → availability; **E**levation of privilege → authorisation.

出处 [[L1-2 信息安全基础#^l12-stride|STRIDE]]

### 六个词与风险公式

没有直接考过；2024、2025 Q1(a) 的风险评估都建在这几个词上。
- **Asset**: something valuable that is worth protecting.
- **Threat**: something that could go wrong and cause harm.
- **Vulnerability**: a weakness that allows a threat to succeed.
- **Exploit**: the concrete way of using the weakness.
- **Risk** $=P(\text{threat exploits vulnerability})\times\text{cost of damage}$; a threat with no matching vulnerability gives no risk.
- **Control**: something deployed to reduce risk; risk is reduced to an **acceptable level**, **never to zero**.

出处 [[L1-2 信息安全基础#^l12-six-words|六个词]]；[[L1-2 信息安全基础#^l12-risk-formula|风险公式]]

### 威胁向量：定义、例子、怎样找全

考过 2 次：模拟卷 Q1(a) 7 分；2025 Q1(a)(i) 5 分，为五个事件各写一条威胁向量。
- **Definition**: a threat vector describes **where a threat originates (its source)** and **the path it takes to reach a target** (an asset).
- **Example**: an **e-mail sent from outside the organisation to an employee**, with an irresistible subject line and an **executable attachment that is a Trojan**; opening it **compromises the employee's computer**.
	Source: an external attacker; path: the attachment opened by the user; target: the employee's computer and the internal network behind it.
- **Identification**: **create a threat vector table** listing the threats, with the **source** and **target** of each and the path between them.
- **Enumerate the sources systematically**: external attackers, insiders (malicious or careless), third parties (suppliers, contractors, cloud providers) and accidents (failures, errors, fire).
- For each source, ask which part of the **attack surface** (network, software, people) it can reach, then add **likelihood and impact** to rank the threats.

出处 [[L1-2 信息安全基础#^l12-threat-vector|威胁向量]]；[[L1-2 信息安全基础#^l12-tv-identify|怎样找全威胁向量]]

### ★ 风险评估：可能性、影响与优先级的理由

考过 4 次：2024 Q1(a)(i) 风险等级 8 分、(ii) 优先级 8 分；2025 Q1(a)(ii) 可能性与影响 5 分、(iii) 自定刻度算优先级 10 分；两年的题面都要求每个判断附理由。
- **Scale**: likelihood and impact are rated **High = 3, Medium = 2, Low = 1**, and **risk score = likelihood × impact** (only 1, 2, 3, 4, 6 or 9).
- **Risk level**: **6–9 = high, 3–4 = medium, 1–2 = low**; **risk priority**: **9 = very high (critical), 6 = high, 3–4 = medium, 1–2 = low**.
- **Likelihood is high** when the attack **is already happening**, or the weakness is **Internet-facing and found by automated tools**; **low** when it needs **rare conditions** (physical access) or **an effective control already exists**.
- **Impact is high** when **large amounts of sensitive data** are exposed or changed, a **critical service is down for long**, or there are **legal or safety** consequences; **medium** when the damage is **local and recoverable**.
- **Risk level** answers how dangerous a threat is; **risk priority** answers what to fix first.

出处 [[L1-2 信息安全基础#^l12-li-scale|高中低怎样定]]；[[L1-2 信息安全基础#^l12-priority-scale|风险分换成等级]]；[[L1-2 信息安全基础#^l12-risk-example|学习平台的例子]]

### 风险登记册的几条规则

没有单独考过；2024 Q1(a)(ii)、2025 Q1(a)(iii) 排优先级、逐条说理时用到。
- The priority **follows the risk score by default** and moves **one level only with a stated reason**.
- **Up** if the fix also lowers other threats (the threat is an **entry point** for them) or the fix **costs almost nothing**; **down** if the scenario says **an existing control already holds the threat down**, unless that control was already counted in the rating.
- **Order**: by **priority level**, then by **risk score**; equal scores, **the higher impact first**; equal impact too, **the cheaper, quicker fix first**.
- Ratings rest **only on the scenario**: a defence it does not mention is **not assumed**; an assumption is **stated together with the rating it changes**, e.g. "if the data were encrypted at rest, the impact of a stolen disk would be low".

出处 [[L1-2 信息安全基础#^l12-register-rules|登记册的几条规则]]；[[L1-2 信息安全基础#^l12-priority-scale|风险分换成等级]]

### 补救：降可能性还是降影响

考过 1 次：2024 Q1(a)(iii) 4 分。
- Remediation follows **the priority order**; each control **reduces either likelihood or impact**.
- Controls acting **before the attack succeeds reduce likelihood**: **patching**, **multi-factor authentication (MFA)**, staff training, **rate limiting**.
- Controls acting **after it succeeds reduce impact**: **backups**, **encryption at rest**, **audit logs**.
- **Encryption at rest does not replace MFA**: a user who logs in with a stolen password is handed readable data.
- Example strategy: **patch management** first, then **MFA on every account**, **encryption of the records at rest and in transit** with separately stored keys, and **one account per person** with audit logs.

出处 [[L1-2 信息安全基础#^l12-remediation|第四步补救]]；[[L10 网络安全：威胁、攻击与防御#^l10-likelihood-impact|降可能性还是降影响]]

### 安全服务与安全机制

没有考过。
- A **security service** is a **guarantee** the system provides (what is protected); a **security mechanism** is the **technique** that implements it (how).
- **An attack is countered by a service, which is implemented by one or more mechanisms.**
- Six services: **authentication**, **access control**, **data confidentiality**, **data integrity**, **non-repudiation**, **availability**.
- **Authentication** is the process of verifying an identity; **authenticity** is the property of being genuine; **authorisation** decides what an identified user may do.

出处 [[L1-2 信息安全基础#^l12-x800|服务与机制]]；[[L1-2 信息安全基础#^l12-services|六项安全服务]]

### 十三条设计原则

没有考过；课堂练习做过：给六个设计决定，各找出违反的原则。
- Simplicity and safe failure: **economy of mechanism** (small, simple design), **fail-safe defaults** (deny by default), **complete mediation** (check every access).
- Secrecy and power: **open design** (only the key is secret), **separation of privilege** (several conditions to gain access), **least privilege** (minimum rights for the minimum time), **least common mechanism** (minimise shared components).
- Containment: **isolation**, **encapsulation**, **modularity**, **layering**.
- People: **psychological acceptability** (security that gets in the way is bypassed), **least astonishment** (behave as users expect).
- Most real breaches come from **violating these principles**, not from broken cryptography.

出处 [[L1-2 信息安全基础#^l12-principles|四组原则]]；[[L1-2 信息安全基础#^l12-principles-table|九条原则与违反的例子]]

### 柯克霍夫原则

没有考过。
- **Kerckhoffs's principle**: a cryptosystem should be secure **even if everything about it except the key is public**.
- Reasons: a secret known to many **does not stay secret**; a leaked algorithm **cannot be changed**, but a key **can be replaced at once**; an unreviewed design is **untested, not proven strong**.

出处 [[L1-2 信息安全基础#^l12-kerckhoffs|柯克霍夫原则]]

## L3 古典密码与密码分析

### 对称密码的五个组成部分与两个前提

没有考过。
- A symmetric cipher has five ingredients: **plaintext**, **encryption algorithm**, **secret key**, **ciphertext** $Y=E(K,X)$ and **decryption algorithm** $X=D(K,Y)$.
- First requirement, **a strong encryption algorithm**: an opponent who knows the algorithm and has ciphertext cannot recover the plaintext or the key.
- Second requirement: **the key must be obtained and kept securely**: whoever has the key reads all traffic encrypted with it.

出处 [[L3 古典密码与密码分析#^l3-five-parts|五个组成部分]]；[[L3 古典密码与密码分析#^l3-two-requirements|两个前提]]

### 四种攻击模型；两种安全

没有考过。
- **Ciphertext only**: the attacker has the algorithm and ciphertext, always realistic and the weakest position.
- **Known plaintext**: plus some plaintext–ciphertext pairs under the same key, e.g. predictable message headers.
- **Chosen plaintext**: plus the ciphertexts of plaintexts the attacker chooses; **chosen ciphertext**: plus the plaintexts of ciphertexts the attacker chooses.
- A cipher is judged by **the strongest attack it resists**; modern ciphers must resist chosen-ciphertext attacks.
- **Unconditionally secure**: the ciphertext **does not contain enough information to determine the plaintext uniquely**, whatever the attacker's resources; only the **one-time pad** achieves it.
- **Computationally secure**: **the cost of breaking exceeds the value** of the information, or **the time to break exceeds its useful lifetime**; every practical cipher is only computationally secure.

出处 [[L3 古典密码与密码分析#^l3-attack-models|四种攻击模型]]；[[L3 古典密码与密码分析#^l3-secure-defs|两种安全]]

### 凯撒与单表代换为什么能破

没有考过。
- Caesar is broken by brute force because **the algorithm is known**, there are **only 25 keys**, and **the plaintext language is known**, so the right key is recognised.
- A monoalphabetic cipher has $26!\approx4\times10^{26}$ keys, yet falls to **frequency analysis**: each plaintext letter always becomes the same ciphertext letter, so **letter frequencies survive** in the ciphertext.
- A **large key space is necessary but not sufficient**.
- Frequency attack: **count** the letters, **guess** that the most common are e, t, a, **confirm** with the repeated trigram "the", **grow** by completing partial words.

出处 [[L3 古典密码与密码分析#^l3-caesar-weak|凯撒能破的三个条件]]；[[L3 古典密码与密码分析#^l3-mono-keyspace|单表代换]]；[[L3 古典密码与密码分析#^l3-freq-steps|频率攻击四步]]

### Playfair 与 Vigenère 强在哪、为什么还能破

没有考过；Playfair 的手算考过 3 次，Vigenère 的手算是课堂练习。
- Playfair encrypts **two letters at a time**: there are $26\times26=676$ digrams, so statistics are harder to build and the frequency distribution is **much flatter**.
- But **much of the language structure survives**: digram frequencies are not uniform, so **a few hundred letters of ciphertext** are enough to break it.
- Vigenère is a **polyalphabetic substitution**: it rotates through several Caesar ciphers chosen by the keyword, so one plaintext letter becomes different ciphertext letters.
- Its weakness is that **the keyword repeats**: repeated ciphertext fragments lie a **multiple of the period** apart, the period splits the ciphertext into Caesar ciphers, and each falls to frequency analysis.

出处 [[L3 古典密码与密码分析#^l3-playfair-strength|Playfair 为什么还能破]]；[[L3 古典密码与密码分析#^l3-kasiski|破 Vigenère 的四步]]

### 一次一密：条件、为什么破不了、为什么几乎不用

没有考过。
- The **one-time pad** combines the plaintext with a key that is **truly random**, **as long as the message**, and **never reused**.
- It is **unconditionally secure**: for any candidate plaintext of the same length there is a key giving the ciphertext, so the ciphertext **carries no information** about the plaintext.
- It is **rarely used**: large amounts of **truly random key are hard to generate**, and **distributing a key as long as every message** needs the very secure channel it was meant to replace.
- **Reusing the key is fatal**: $c_1\oplus c_2=p_1\oplus p_2$, the key cancels out and both plaintexts can be recovered.

出处 [[L3 古典密码与密码分析#^l3-otp-conditions|三个条件]]；[[L3 古典密码与密码分析#^l3-otp-why|为什么破不了]]；[[L3 古典密码与密码分析#^l3-otp-impractical|为什么几乎不用]]；[[L3 古典密码与密码分析#^l3-otp-reuse|一把密钥用两次]]

### 怎样认出换位；隐写术与加密

没有考过。
- Transposition only **rearranges letters**, so the ciphertext keeps **the letter frequencies of English**: English-like frequencies but unreadable means transposition; non-English frequencies mean substitution.
- **Double transposition** (applying it twice) breaks up the regular spacing that a single transposition leaves.
- **Steganography hides the existence of a message**; encryption makes the message **unreadable**.
- Steganography's drawbacks: **high overhead** to hide little information, and once the method is discovered it is **useless**, since there is no key to change.
- Its advantage: it **does not reveal that secret communication is taking place**; the two can be combined by encrypting first and then hiding.

出处 [[L3 古典密码与密码分析#^l3-spot-transposition|认出换位]]；[[L3 古典密码与密码分析#^l3-double|双重换位]]；[[L3 古典密码与密码分析#^l3-stego|隐写术的优缺点]]

## L4 分组密码与 DES

### 非奇异变换（n = 2 的例子）

考过 1 次：2024 Q2(c) 5 分。
- A block cipher maps an **$n$-bit plaintext block to an $n$-bit ciphertext block**.
- For decryption to be possible the mapping must be **reversible (non-singular)**: **each plaintext block maps to a unique ciphertext block**, a permutation of the $2^n$ blocks.
- Example for $n=2$: 00→11, 01→10, 10→00, 11→01 is non-singular, since **every ciphertext appears exactly once** and decryption reads the table backwards.
- Mapping both 10 and 11 to 01 is **singular**: **ciphertext 01 could come from 10 or 11**, so it cannot be decrypted.
- There are $(2^n)!$ non-singular mappings, $4!=24$ for $n=2$.
- The **ideal block cipher** uses an arbitrary non-singular mapping as its key, but the key takes **$n\times2^n$ bits**, so real ciphers only **approximate** it.

出处 [[L4 分组密码与 DES#^l4-nonsingular|非奇异变换]]；[[L4 分组密码与 DES#^l4-ideal-key|理想分组密码的密钥]]

### 扩散与混淆

没有直接考过；雪崩效应、F 函数两题的答案都用到。
- **Diffusion**: each plaintext bit affects **many ciphertext bits**, hiding the statistical relationship **between plaintext and ciphertext**.
- **Confusion**: makes the relationship **between the key and the ciphertext as complex as possible**, through **non-linear substitution (S-boxes)** that involves the key.
- Both are needed and are **repeated over many rounds**; the repeated operation must be **non-linear**, because a linear cipher is a set of linear equations solvable from a few plaintext–ciphertext pairs.

出处 [[L4 分组密码与 DES#^l4-conf-diff|扩散与混淆]]

### 雪崩效应与没有它的风险

考过 2 次：2023 Q2(b)、模拟卷 Q2(b)，各 4 分；2023 年问的是 AES 的雪崩效应，另问没有它的风险。
- The **avalanche effect**: a **small change** in the plaintext or the key produces a **significant change in the ciphertext**.
- Changing **one bit** of the plaintext or key changes **about half of the ciphertext bits** (about 32 of 64 in DES, 64 of 128 in AES), so the two ciphertexts look **unrelated**.
- It is the **measurable result of diffusion and confusion**.
- **In AES**, a changed byte spreads over its whole column in **MixColumns**, and **ShiftRows** then moves those bytes into four columns, so **after two rounds every output byte depends on every input byte**.
- **Without it**, **similar plaintexts give similar ciphertexts**, so the ciphertext leaks the plaintext's structure.
- An attacker could **encrypt guesses, compare and steer** towards the key: exhaustive search becomes a **guided search**, and brute force is no longer the only option.

出处 [[L4 分组密码与 DES#^l4-avalanche|雪崩效应]]；[[L4 分组密码与 DES#^l4-no-avalanche|没有雪崩会怎样]]；[[L5 AES#^l5-avalanche|AES 两轮完全扩散]]；[[L5 AES#^l5-avalanche-risk|AES 缺了雪崩的风险]]

### Feistel 密码的设计参数与设计特征

考过 1 次：2024 Q2(a) 7 分，列出参数与设计特征，再展开其中一个。
- **Block size**: larger means **greater security** (more diffusion) but slower; 128 bits is now standard.
- **Key size**: larger means **more resistance to brute force** but may be slower; 56 bits is no longer adequate, 128 is the minimum.
- **Number of rounds**: one round is inadequate; **more rounds give more security**; 16 is typical.
- **Subkey generation algorithm**: **greater complexity makes cryptanalysis harder**.
- **Round function F**: **greater complexity (non-linearity)** gives greater resistance to cryptanalysis.
- Design features: **fast software encryption/decryption** without side-channel leakage, and **ease of analysis**, since a clearly analysable design inspires confidence.

出处 [[L4 分组密码与 DES#^l4-six-params|六个参数]]

### 轮数、F 函数、密钥编排对安全的影响

考过 1 次：2025 Q2(a) 9 分；2024 Q2(a) 展开一项时也可以选轮数。
- **Number of rounds**: **the more rounds, the harder cryptanalysis becomes**, even with a weak F.
	Choose enough rounds that **every known attack needs more effort than brute-force key search**: on 16-round DES, differential cryptanalysis needs about $2^{55.1}$ operations against $2^{55}$ for brute force.
	Beyond that point **extra rounds only cost time**, while too few rounds leave the cipher open to these attacks.
- **Function F**, the heart of the cipher, provides **confusion**:
	- **non-linear**, otherwise the whole cipher is solvable as linear equations;
	- **strict avalanche criterion (SAC)**: changing one input bit changes each output bit with probability 1/2;
	- **bit independence criterion (BIC)**: output bits change independently of one another;
	- S-boxes chosen to **resist differential and linear cryptanalysis**;
	- F **need not be invertible**, because a Feistel round is undone by computing F forwards again.
- **Key schedule**, which derives **one subkey per round** from the master key:
	- it must be hard to **deduce the subkeys or work back to the master key**;
	- **SAC and BIC also hold between key bits and subkey bits**;
	- **no weak keys**: DES has 4 keys whose 16 subkeys are identical, so encrypting twice returns the plaintext.

出处 [[L4 分组密码与 DES#^l4-rounds|轮数]]；[[L4 分组密码与 DES#^l4-f-design|F 的四条准则]]；[[L4 分组密码与 DES#^l4-keysched-design|密钥编排]]；[[L4 分组密码与 DES#^l4-feistel-undo|F 不必可逆]]

### 怎样改进 DES：双重 DES、三重 DES

没有考过；课堂练习做过：四种改法各值不值。
- The real weakness of DES is its **56-bit key**; only a **longer key** fixes it.
- More rounds (16 → 32) barely help, an invertible F brings nothing, and removing IP and $\text{IP}^{-1}$ changes nothing, since they are **fixed, public and keyless**.
- **Double DES** $C=E(K_2,E(K_1,P))$ looks like 112 bits but falls to the **meet-in-the-middle attack**: about $2^{57}$ operations with a $2^{56}$-entry table, **only one bit more than DES**.
- **Triple DES** uses **encrypt–decrypt–encrypt**: with three equal keys it reduces to single DES (**backward compatibility**), and it gives about **112-bit security**.

出处 [[L4 分组密码与 DES#^l4-four-changes|四项修改]]；[[L4 分组密码与 DES#^l4-mitm|中间相遇攻击]]；[[L4 分组密码与 DES#^l4-3des|三重 DES]]

## L5 AES

### AddRoundKey

考过 1 次：模拟卷 Q2(a) 4 分。
- The 128 bits of the State are **bitwise XORed with the 128 bits of the round key**.
- Viewed **column-wise**, each 4-byte column of the State is XORed with **one word of the round key**; it can also be viewed byte by byte.
- It is the **only step that uses the key**; the other three steps are fixed and public.
- It is applied **once before round 1 and at the end of every round** (11 times in AES-128), and it is **its own inverse**.
- On its own it would be a **Vernam cipher with a repeating key**; its strength comes from being **interleaved with the other three steps**.

出处 [[L5 AES#^l5-ark-def|逐位异或，按列看]]；[[L5 AES#^l5-ark|AddRoundKey 的四个性质]]

### ShiftRows 的过程与作用

考过 1 次：模拟卷 Q2(c) 7 分，说明过程，再对给出的状态做一次。
- ShiftRows is a **permutation of the bytes within each row**: byte values do not change, only their positions.
- **Row 0 is not shifted; row 1 is shifted 1 byte left, row 2 by 2 bytes, row 3 by 3 bytes**, circularly (bytes pushed off the left re-enter on the right).
- **Why it is needed**: MixColumns mixes bytes only within a column, so ShiftRows **moves bytes between columns**; without it AES would be **four independent 32-bit ciphers**.
- **InvShiftRows** shifts to the right.

出处 [[L5 AES#^l5-shiftrows-rule|第 r 行左移 r 个字节]]；[[L5 AES#^l5-shiftrows-why|为什么少不了 ShiftRows]]

### 一轮四步各管什么

没有考过。
- **SubBytes**: each byte is replaced through the **S-box**, the **only non-linear step**, providing **confusion**.
- **ShiftRows**: row $r$ is rotated left by $r$ bytes, spreading bytes **across columns** (diffusion).
- **MixColumns**: each column is multiplied by a fixed matrix over GF($2^8$), so every byte affects **the whole column** (diffusion).
- **AddRoundKey**: XOR with the round key, the **only step using the key**.
- AES is a **substitution–permutation network (SPN)**, not a Feistel cipher: every round processes **the whole 128-bit block**.

出处 [[L5 AES#^l5-four-steps|四步各管什么]]；[[L5 AES#^l5-spn|代换–置换网络]]

### 关于 AES 的四个说法；四步缺一步会怎样

没有考过；课堂练习做过：评四个说法对不对。
- "The last round omits MixColumns, which is a weakness": **false**; MixColumns is **public, keyless and linear**, so a final one would **add no security**, as an attacker just applies InvMixColumns.
- "AES-256 is twice as secure as AES-128": **false**; brute force is $2^{256}/2^{128}=2^{128}$ **times** harder.
- "The S-box is public, so SubBytes can be reversed to decrypt": the keyless steps are invertible, but **the ciphertext ends with AddRoundKey**, which cannot be undone **without the round key**.
- "Removing ShiftRows only weakens AES slightly": **false**; AES splits into **four independent 32-bit ciphers**, each breakable by a full codebook.
- **Without SubBytes** the cipher is **linear**, broken by one plaintext–ciphertext pair; **without MixColumns** it splits into **16 independent byte substitutions**; **without AddRoundKey** there is **no key**.
- No step is a cipher on its own; **interleaving** them over 10 rounds is what makes AES strong.

出处 [[L5 AES#^l5-last-round|最后一轮为什么不要 MixColumns]]；[[L5 AES#^l5-params|三种密钥长度]]；[[L5 AES#^l5-remove-step|四步缺一步]]；[[L5 AES#^l5-interleave|四步单独都不是密码]]

### AES 不用 Feistel 结构的代价

没有考过。
- AES is not a Feistel cipher, so decryption needs a **separate inverse cipher**: InvSubBytes, InvShiftRows, InvMixColumns (coefficients 0E, 0B, 0D, 09) and AddRoundKey, with the round keys in reverse order.
- Costs: **every step must be invertible**, **two algorithms** must be implemented, and **decryption is slower**.
- Gain: processing the whole block every round gives **full diffusion after two rounds**, so AES-128 needs **only 10 rounds**, against 16 for DES.

出处 [[L5 AES#^l5-inverse|解密的四个逆步骤]]；[[L5 AES#^l5-not-feistel|换来了什么]]

## L6 对称密码的安全使用

### ECB 泄露什么；加密的总原则

没有考过。
- **ECB** encrypts every block independently, so it is **deterministic**: **identical plaintext blocks give identical ciphertext blocks**.
- An observer learns **which blocks are identical**, **whether a message repeats an earlier one**, and much **structure** (e.g. the outline of an image); blocks can also be **reordered or deleted** undetected.
- ECB is acceptable only for **a single random block**, e.g. encrypting a key.
- **Encryption should be randomised**: the same plaintext encrypted twice must give **different ciphertexts**.

出处 [[L6 对称密码的安全使用#^l6-ecb-leak|ECB 泄露什么]]；[[L6 对称密码的安全使用#^l6-randomised|加密必须随机化]]

### CBC 与 CTR 的性质；IV 与 nonce

没有考过。
- **CBC**: each plaintext block is **XORed with the previous ciphertext block** before encryption, starting from an **IV**.
- CBC **hides repetition**, makes each ciphertext block **depend on all earlier plaintext**, **cannot encrypt in parallel** (decryption can), **needs padding**, and a bit error **garbles one block and flips the same bit of the next**.
- The CBC **IV must be unpredictable** (random), but it is **not secret** and is sent with the ciphertext.
- **CTR** encrypts **nonce‖counter** to get a keystream and XORs it with the plaintext: **fully parallelisable**, **random access**, **no padding**, keystream **precomputable**, **no error propagation and no integrity**.
- The CTR **nonce must never repeat** under one key, otherwise the keystream repeats and $C\oplus C'=P\oplus P'$.

出处 [[L6 对称密码的安全使用#^l6-cbc-props|CBC 的五个性质]]；[[L6 对称密码的安全使用#^l6-ctr-props|CTR 的五个性质]]；[[L6 对称密码的安全使用#^l6-iv-vs-nonce|IV 与 nonce]]

### 加密能不能防篡改；MAC

没有考过。
- **Encryption is not integrity**: in CTR, XORing the ciphertext with $\Delta$ **XORs the plaintext with the same $\Delta$**, without the key; in CBC, changing block $i$ **garbles block $i$ and precisely changes block $i+1$**.
- A **message authentication code (MAC)** is a tag computed with a shared key; the receiver recomputes it and **rejects** any mismatch.
- A MAC must satisfy three properties: **no other message with the same tag can be found**; tags are **uniformly distributed**; the tag **depends equally on every part of the message**.
- **A MAC is not a signature**: both parties hold the key, so it gives integrity and authenticity but **no non-repudiation**.
- **A MAC hides nothing**: the message itself must still be encrypted for confidentiality.

出处 [[L6 对称密码的安全使用#^l6-tamper-ctr|CTR 里改密文]]；[[L6 对称密码的安全使用#^l6-mac-props|MAC 的三条性质]]；[[L6 对称密码的安全使用#^l6-mac-not-sig|MAC 不是签名]]

### 认证加密：MAC 与加密谁先谁后；GCM

没有考过。
- **Encrypt-then-MAC** is correct: the MAC covers the **ciphertext**, and the receiver **verifies the tag before decrypting**, so tampered messages are rejected first.
- **MAC-then-encrypt** forces the receiver to **decrypt unauthenticated data first**, which allows **padding-oracle attacks**.
- **GCM** (Galois/Counter Mode) is the default **authenticated encryption**: CTR encryption plus a **tag computed over the ciphertext**; parallelisable, hardware-accelerated, and it also authenticates **associated data** such as packet headers.
- **Reusing a GCM nonce** loses **both confidentiality and integrity**: the keystream repeats, and the authentication key can be recovered to forge tags.

出处 [[L6 对称密码的安全使用#^l6-etm|两种拼法]]；[[L6 对称密码的安全使用#^l6-gcm|GCM]]；[[L6 对称密码的安全使用#^l6-gcm-nonce|GCM 的 nonce 重复]]

### 按场景选模式

没有考过；按老师的说法，今年的场景题就是这种形式：给场景、选方案、一句话说理。
- Of ECB, CBC, CTR and GCM, **only GCM detects tampering**; **ECB does not hide repeated blocks**; CBC needs an **unpredictable IV** and padding; CTR and GCM need a **never-repeated nonce** and allow parallel encryption and random access.
- **Disk storage where any sector must be read alone**: a **CTR-based mode**, because **random access** is required.
- **Banking commands over the Internet**: **GCM**, because the attacker can modify traffic and **tampering must be detected**.
- **A database column with few values** (e.g. country codes): **GCM with a unique nonce per row**, because deterministic encryption would be broken by **frequency analysis**.
- **Firmware sent to many devices**: **GCM or a digital signature**, because what matters is **integrity**, not secrecy.

出处 [[L6 对称密码的安全使用#^l6-modes-table|四种模式对照]]；[[L6 对称密码的安全使用#^l6-choose-mode|按场景选模式]]

### TRNG、PRNG、PRF；随机与不可预测

没有考过；课堂练习做过：判断几个序列是否随机。
- **TRNG** (true random number generator): an unpredictable **physical source** such as thermal noise; **slow** and biased.
- **PRNG** (pseudorandom number generator): a **deterministic algorithm** expanding a **seed**; fast, but **only as secure as the seed**.
- **PRF** (pseudorandom function): derives **many independent-looking values from one secret** plus context, e.g. session keys.
- Two requirements: **randomness** (uniformity and independence, checkable by statistical tests) and **unpredictability** (forward and backward, **not checkable by tests**: it depends on how the sequence is generated).

出处 [[L6 对称密码的安全使用#^l6-trng-prng-prf|三种机制]]；[[L6 对称密码的安全使用#^l6-two-req|两项要求]]

### TRNG、CSPRNG、PRF 怎样配合；只能选一个时选什么

没有考过；Tutorial 1 的案例 7 要在三者中选一个。
- TRNG, CSPRNG and PRF are **three stages of one pipeline, not alternatives**.
- The **TRNG** (the operating system's entropy source) supplies a little true randomness as the **seed**, because algorithms cannot create unpredictability.
- The **CSPRNG** expands the seed into **as many keys, IVs and nonces as needed**, because physical sources are far too slow.
- A **PRF** **derives** separate subkeys, e.g. one for encryption and one for the MAC, **from a secret that already exists**, such as a session key; it needs a secret input and **creates no entropy**.
- If only one is allowed, it is the **CSPRNG seeded from the operating system's entropy source**: the TRNG is its seed source, and a PRF derives keys from what it produces; a language's ordinary random() is built for simulation, not for keys.

出处 [[L6 对称密码的安全使用#^l6-trng-prng-prf|三种机制的分工]]；[[L6 对称密码的安全使用#^l6-trng-seeds-prng|TRNG 给 PRNG 播种]]；[[L6 对称密码的安全使用#^l6-csprng|该用 CSPRNG]]

### 怎样让 LCG 的周期变长

考过 1 次：2024 Q2(b)(iv) 3 分。
- **Use a large modulus $m$**: the period can never exceed $m$, so $m$ is chosen close to the computer's word size, e.g. near $2^{31}$.
- **Use a non-zero increment $c$ that meets the full-period conditions**: $c$ and $m$ are **relatively prime**; $a-1$ is **divisible by every prime factor of $m$**; $a-1$ is **divisible by 4 if $m$ is**.
	The period is then the **full $m$**: e.g. $m=32$, $a=5$, $c=1$ gives period 32.
- **If $c=0$, make $m$ prime and choose $a$ as a primitive root of $m$**: the period is then $m-1$, e.g. $m=2^{31}-1$, $a=7^5=16807$.
- A long period alone does not make an LCG safe for keys: **a few outputs reveal $a$, $c$ and $m$**.

出处 [[L6 对称密码的安全使用#^l6-lcg-improve|三种办法]]

### LCG 为什么不能生成密钥

没有考过。
- An LCG is **completely predictable**: knowing $m$, **three consecutive outputs give $a$ and $c$**, and then every past and future output.
- Its output may pass all 15 NIST statistical tests, but its **unpredictability is zero**: fine for **simulation**, never for keys.
- **The seed matters as much as the algorithm**: a clock-based seed can be guessed by trying values near that time.
- Keys must come from a **cryptographically secure PRNG (CSPRNG) seeded from the operating system's entropy pool**.

出处 [[L6 对称密码的安全使用#^l6-lcg-not-crypto|统计再好也不行]]；[[L6 对称密码的安全使用#^l6-csprng|该用 CSPRNG]]

### 密钥层级、密钥轮换、密钥在哪里泄露

没有考过。
- **Key hierarchy**: **master key** (kept in dedicated hardware, protects other keys) → **key-encrypting keys (KEK)** → **session keys** → **data keys**; one leaked key **contains the damage** to its own scope (isolation).
- **Key rotation**, four reasons: **limit the damage** of a leak; **limit the material available to an attacker**; **keys leak slowly** (backups, logs, staff); you must be **able to do it in an emergency**.
- Keys leak through **ordinary mistakes**: hard-coded in source, in configuration files or environment variables, in logs and crash dumps, generated with weak entropy, kept long after use.
- **Look at the keys before you look at the algorithm.**

出处 [[L6 对称密码的安全使用#^l6-key-hierarchy|密钥层级]]；[[L6 对称密码的安全使用#^l6-key-expire|密钥为什么要过期]]；[[L6 对称密码的安全使用#^l6-key-leak|在哪里泄露]]

### 六条规则

没有考过。
- **Never use ECB**, except for a single random block.
- **Use authenticated encryption**, GCM by default.
- **Never reuse a nonce under one key**.
- **Use the operating system's random generator**, never a clock seed.
- **Encryption is not integrity**: tamper detection needs a MAC or authenticated encryption.
- **Manage the keys**: hierarchy, lifetime, rotation, never in version control.

出处 [[L6 对称密码的安全使用#^l6-six-rules|六条规则]]

## L7 公钥密码

### 对称密码解决不了的两件事

没有考过。
- **Key distribution**: the key must first reach the other party over a **secure channel**; if such a channel existed it could carry the message itself, and strangers have none.
- **Digital signatures (non-repudiation)**: with a shared key either party could have produced a MAC, so a third party **cannot tell who wrote the message**.
- Both problems come from **one key held by two people**; public-key cryptography gives each user **a key pair, one public and one private**.

出处 [[L7 公钥密码#^l7-two-problems|两个问题]]

### 公钥加密的工作原理（配图）

考过 2 次：2025 Q2(c) 8 分；模拟卷 Q2(d) 10 分，问公钥解密正常工作的基本步骤。
- Public-key encryption uses **two mathematically related keys**: a **public key**, which is **published**, and a **private key**, **known only to its owner**.
- What one key encrypts, **only the other key of the pair can decrypt**, and it must be **computationally infeasible to determine the private key from the public key**.

1. **Key generation**: each user **generates a key pair**.
2. **Publication**: each user **places the public key in a public register** and **keeps the private key secret**; each user keeps a **public-key ring** of other users' public keys.
3. **Encryption**: Bob takes **Alice's public key** $PU_a$ from his ring and computes $C=\mathrm{E}(PU_a,M)$, then transmits $C$.
4. **Decryption**: Alice uses **her own private key**, $M=\mathrm{D}(PR_a,C)$; **no one else can decrypt**, because **only Alice knows $PR_a$**.

- The decryption algorithm takes **the ciphertext and the matching private key** and produces the original plaintext.
- It gives **confidentiality**, but **no authentication of the sender**, since Alice's public key is available to everyone.

照着画的图：
![[Q 公钥加密.png|620]]
琥珀色是 Bob 从公钥环里取出的 Alice 的公钥，紫色是只有 Alice 有的私钥；模拟卷在公钥环、加密算法、传输的密文、私钥、解密输出五处各给 1 分。

出处 [[L7 公钥密码#^l7-keypair|公钥与私钥]]；[[L7 公钥密码#^l7-pke-steps|公钥加密的四步]]；[[L7 公钥密码#^l7-pke-why|为什么只有 Alice 解得开]]；[[L7 公钥密码#^l7-decrypt-alg|解密算法做什么]]

### 认证模式；哪把密钥做哪件事

没有考过；课堂练习做过：六件事各用哪把密钥。
- **Authentication mode**: Alice transforms a message with **her private key**, and anyone checks it with **her public key**.
- **Only Alice could have produced it**, so it gives **authenticity and non-repudiation**, but **no secrecy**.
- **Ask what you are trying to achieve**: to let **only one person read**, use **that person's public key**; to let **everyone verify it came from me**, use **my private key**.
- Public keys are for **talking to someone**; private keys are for **proving you are someone**; **private keys never leave their owner**.

出处 [[L7 公钥密码#^l7-auth-mode|认证模式]]；[[L7 公钥密码#^l7-which-key|按目的选密钥]]；[[L7 公钥密码#^l7-key-table|六件事各用哪把]]

### RSA 为什么安全；直接用 RSA 的三个问题

没有考过。
- RSA is a **trapdoor one-way function**: multiplying two large primes is easy, **factoring $n=pq$ is hard**, and the primes are the trapdoor.
- An attacker with $\{e,n\}$ must **factor $n$** to get $\phi(n)$ and then $d$; for a 2048-bit $n$ this is infeasible, but **not proven** hard.
- Key sizes: **2048 bits is the minimum**, 3072 for long-term protection; 128-bit AES is about as strong as **3072-bit RSA**.
- **Deterministic**: the same plaintext always gives the same ciphertext, so a few possible messages can be guessed by encrypting each; fix: **randomised padding (OAEP)**.
- **Slow**: fix: **hybrid encryption**.
- **Side channels**: timing reveals $d$; fix: **constant-time implementations** and **blinding**.

出处 [[L7 公钥密码#^l7-trapdoor|单向陷门函数]]；[[L7 公钥密码#^l7-rsa-security|RSA 为什么安全]]；[[L7 公钥密码#^l7-textbook-rsa|直接用 RSA 的三个问题]]

### Diffie–Hellman 与中间人攻击

没有考过。
- DH is a **key agreement** protocol: it **encrypts nothing**; both parties end with the same secret $K$, which an eavesdropper cannot compute.
- An eavesdropper sees $q$, $\alpha$, $Y_A$, $Y_B$ and must solve the **discrete logarithm problem**: find $X$ from $\alpha^X\bmod q$.
- **Unauthenticated DH falls to a man-in-the-middle**: Darth replaces $Y_A$ and $Y_B$ with his own value and **agrees one key with each side**, then decrypts, reads and re-encrypts.
- Why: **a received number does not say who computed it**; DH **authenticates nobody**, and Darth never solves a discrete logarithm.
- Fix: **authenticate the exchanged values** with the private key, which raises the next question: **whose public key is it?**

出处 [[L7 公钥密码#^l7-dh-idea|密钥协商]]；[[L7 公钥密码#^l7-dlp|离散对数]]；[[L7 公钥密码#^l7-mitm-why|DH 为什么挡不住]]；[[L7 公钥密码#^l7-mitm-fix|修复]]

### 混合加密；对称与公钥的分工

没有考过。
- Public-key operations are about **a thousand times slower**, so real systems use **hybrid encryption**: **agree or transport one key** with DH or RSA, **derive symmetric keys**, and **encrypt all data with AES**, e.g. in GCM.
- Symmetric cryptography: one shared key, fast, 128-bit keys, used for **bulk data**; public-key cryptography: a key pair, slow, 3072-bit RSA/DH or 256-bit ECC for the same strength, used for **key distribution and signatures**.
- Public-key cryptography is **not more secure** than symmetric; security depends on key length.
- **ECC** gives the same strength with **much shorter keys**; a large **quantum computer** would break RSA, DH and ECC, while symmetric ciphers such as AES are **far less affected**, so **post-quantum** algorithms are being adopted now.

出处 [[L7 公钥密码#^l7-hybrid|混合加密]]；[[L7 公钥密码#^l7-sym-vs-pk|两类密码对照]]；[[L7 公钥密码#^l7-ecc|椭圆曲线]]；[[L7 公钥密码#^l7-quantum|量子计算]]

### 按需求选密码算法：怎样排除、怎样选定

没有考过；Tutorial 1 的案例 3、4、10 都是按需求选算法的题。
- A justified choice starts from the **requirements**: how much data, stored or sent, how long it must stay secret, whether **tampering must be detected**.
- Each option is **eliminated with a checkable reason**: its **key space and brute-force time**, a **known faster attack** (frequency analysis, the Kasiski examination), or being **unable to handle bulk data**.
- The choice names **the requirements it meets**; if **no option qualifies**, the choice **goes beyond the options** and says why.
- The design also states the **mode of operation** (e.g. GCM, not ECB), **key management** (generation, distribution, storage, rotation, destruction, needed for a symmetric key too) and **integrity**, since encryption alone does not detect tampering.
- DES, AES or RSA for bulk data: **AES-256 in GCM** for the data; **RSA only to wrap the AES key**, since one 2048-bit RSA-OAEP operation carries **at most 190 bytes**; **DES** (a 56-bit key) migrated straight to AES; RSA rests on factoring **$n=pq$, a product of two large primes**, not on "factoring primes".
- Caesar, transposition, monoalphabetic substitution or one-time pad: the first three are **broken by hand**; the one-time pad needs **truly random key as long as all the data**, a **recurring** delivery cost, and gives **no integrity**; so the choice **goes beyond the list** to AES-GCM.

出处 [[L3 古典密码与密码分析#^l3-brute-cost|四种密码试遍要多久]]；[[L3 古典密码与密码分析#^l3-otp-impractical|一次一密为什么几乎不用]]；[[L6 对称密码的安全使用#^l6-six-rules|六条规则]]；[[L7 公钥密码#^l7-hybrid|混合加密]]；[[L7 公钥密码#^l7-oaep-size|RSA-OAEP 一次能加密多少]]；[[L7 公钥密码#^l7-rsa-security|RSA 为什么安全]]

## L8 数字签名、证书与 PKI

### 数字签名的四个性质；MAC 为什么给不了不可否认性

没有考过。
- A **digital signature** is computed with the signer's **private key** and verified with the signer's **public key**.
- It gives **authenticity** (who signed), **integrity** (any change fails verification), **non-repudiation** (only the signer could have signed) and **public verifiability** (anyone with the public key, including a judge, can check).
- **A MAC cannot give non-repudiation**: both parties hold the same key, so **either could have produced the tag**, and a third party cannot tell which.
- A signature can: **only the signer has the private key**, and the public key can **verify but not create** signatures.

出处 [[L8 数字签名、证书与 PKI#^l8-four-props|四个性质]]；[[L8 数字签名、证书与 PKI#^l8-mac-vs-sig|MAC 与签名对照]]；[[L8 数字签名、证书与 PKI#^l8-why-mac-no-nr|差别出在钥匙]]

### 为什么签摘要；哈希函数的三个性质

没有考过。
- The signer signs the **hash (digest)** $H=h(M)$, not the message, for three reasons:
	- **speed**: signing a 32-byte digest instead of gigabytes;
	- **size**: RSA can only sign numbers smaller than $n$;
	- **security**: it prevents **algebraic forgery**, where an attacker picks a signature $S$ and computes $S^e$ to get a valid pair.
- **Preimage resistance**: given a digest, no message producing it can be found.
- **Second-preimage resistance**: given a message, no other message with the same digest can be found, so a signed document cannot be swapped.
- **Collision resistance**: no two messages with the same digest can be found, otherwise a signer can be tricked into signing a harmless twin of a harmful document.

出处 [[L8 数字签名、证书与 PKI#^l8-why-digest|为什么签摘要]]；[[L8 数字签名、证书与 PKI#^l8-forgery|代数伪造]]；[[L8 数字签名、证书与 PKI#^l8-hash-props|哈希的三个性质]]

### 用 MAC 还是签名、用谁的钥匙；签名与加密的先后

没有考过；课堂练习做过：五个场景各用哪种机制、哪把钥匙。
- Rule: **to prove something about yourself, use your own private key**; **to hide content from everyone but one person, use that person's public key**.
- Use a **signature** to convince a **third party**, or when there are **many verifiers** without shared keys.
- Use a **MAC** when two parties already **share a key** and only need fast tamper detection; use **encryption** with the recipient's public key when only secrecy is needed.
- For secrecy plus provable origin, **sign, then encrypt**: sign the plaintext with your private key, then encrypt both with the recipient's public key; a signature on the ciphertext only proves you saw the ciphertext.
- Signing is **not** "encrypting with the private key" in general (that is only true for RSA), a signature **does not hide** the message, and you sign with **your own** private key.

出处 [[L8 数字签名、证书与 PKI#^l8-key-rule|一条规则]]；[[L8 数字签名、证书与 PKI#^l8-mac-or-sig|四种情形]]；[[L8 数字签名、证书与 PKI#^l8-sign-then-encrypt|先签名再加密]]；[[L8 数字签名、证书与 PKI#^l8-myths|三个误解]]

### 验得过签名还缺什么；分发公钥的三种办法

没有考过。
- A public key is just a number: verification only proves a signature came from **the matching private key**, not **who owns it**, so a man in the middle can **substitute his own public key** and no operation fails.
- What is missing is the **binding between a public key and an identity**; trusting a new key needs an already trusted key (the **bootstrapping problem**).
- **Direct exchange** (compare fingerprints): truly secure but does not scale.
- **Public directory**: simple, but must be online, is a single target, and needs a trusted channel to reach it.
- **Certificates**: a trusted authority signs "this key belongs to this name"; they are verified offline and scale.

出处 [[L8 数字签名、证书与 PKI#^l8-binding|缺的是绑定]]；[[L8 数字签名、证书与 PKI#^l8-bootstrap|信任起点]]；[[L8 数字签名、证书与 PKI#^l8-distribute|三种分发办法]]

### 证书：签发五步与 X.509 字段

没有考过；课堂练习做过：除名字和公钥外，证书还要哪些字段、各防什么。
- A **certificate** is a statement **signed by a CA** binding a **name to a public key**.
- Issuance: the subject **generates a key pair**, applies to the CA and **proves domain control**, the **CA signs** the record with its private key, the subject presents the certificate, and the browser **verifies the CA's signature** with a pre-installed CA public key.
- Key fields: **serial number** (to name it for revocation), **issuer** (whose key verifies it), **validity period** (so a stolen key does not stay valid forever), **subject** and **subject public key**, **extensions**, and the **CA's signature over all fields**.
- Extensions: **Subject Alternative Name** (the domain list browsers check), **Basic Constraints** (the CA flag: whether it may issue certificates), **Key Usage**.
- Certificates are **public**; the private key is never in them.

出处 [[L8 数字签名、证书与 PKI#^l8-cert-steps|签发五步]]；[[L8 数字签名、证书与 PKI#^l8-x509-fields|X.509 字段]]；[[L8 数字签名、证书与 PKI#^l8-extensions|三个扩展]]

### 信任链与浏览器的检查次序

没有考过；今年课堂练习做过"按次序检查证书、指出第一项不过的检查"。
- **Chain of trust**: end-entity certificate → intermediate CA → **self-signed root** in the browser's **trust store**; each link is verified with **the public key in the certificate above it**.
- Checks in order: **1 signature chain**, **2 trusted root**, **3 validity dates**, **4 Basic Constraints** (CA = TRUE above the end entity), **5 name match** (the domain is in the SAN list), **6 revocation status**, **7 possession of the private key** (the server signs in the handshake).
- **Signatures come first**, because unverified fields may be forged; **revocation is the last certificate check**, since it needs a network lookup; **possession** checks the server, not the file.
- **Possession is the most forgotten check**: a copied certificate passes every other check.
- The **first failing check** is the first in this order; the scope shows who must fix it: one user failing on all sites points to **that user's computer** (e.g. its clock); all users failing on one site points to **that site**.

出处 [[L8 数字签名、证书与 PKI#^l8-chain-verify|逐级验签]]；[[L8 数字签名、证书与 PKI#^l8-checks|八项检查]]；[[L8 数字签名、证书与 PKI#^l8-check-order|检查的次序]]；[[L8 数字签名、证书与 PKI#^l8-possession|持有私钥]]；[[L8 数字签名、证书与 PKI#^l8-diagnose|该谁来修]]

### 吊销、过期，PKI 怎样失败

没有考过。
- Revocation: **CRL** (a signed list, downloaded periodically; grows and goes stale), **OCSP** (a live query; fresh, but an extra lookup and a privacy leak), **OCSP stapling** (the server attaches a recent signed status; today's practice).
- Most browsers **soft-fail**: if revocation cannot be checked they accept, so an attacker who **blocks the check** defeats revocation.
- Most certificate incidents are **expiry**, a loss of **availability**; the answer is **short lifetimes with fully automated renewal**.
- **Mis-issuance**: CA compromise, validation failure, insider or coercion, sub-CA delegation; the certificate is perfect but the binding is false.
- **Weakest link**: browsers trust hundreds of roots, **any of which can sign for any domain**.
- Defences: **Certificate Transparency** (public append-only logs make mis-issuance visible), **short lifetimes**, **CAA records** (a domain names its allowed CAs), **automated issuance**, **trust-store governance**.

出处 [[L8 数字签名、证书与 PKI#^l8-revocation|三种吊销机制]]；[[L8 数字签名、证书与 PKI#^l8-soft-fail|软失败]]；[[L8 数字签名、证书与 PKI#^l8-expiry|过期]]；[[L8 数字签名、证书与 PKI#^l8-misissue|误发]]；[[L8 数字签名、证书与 PKI#^l8-protect|现在靠什么保护]]

## L9 实用安全协议

### 协议的四个问题；重放与三种新鲜性机制

没有考过；课堂练习做过：四个例子各会不会被重放、该加哪种机制。
- Every protocol must answer: **who am I talking to** (authentication), **is this message new** (freshness), **was it changed** (integrity), **can others read it** (confidentiality).
- A **replay attack** resends a recorded valid message unchanged; **encryption and MACs do not stop it**, because nothing is altered.
- **Nonce**: the verifier sends a fresh random number that the reply must contain; no clock needed, but one extra round trip.
- **Timestamp**: the sender includes the time and old messages are rejected; one message suffices, but clocks must be synchronised and replay is possible inside the window.
- **Sequence number**: both sides number the messages; cheap, and it also detects deletion and reordering, but state must be kept.
- Choose by the channel: **nonce** if the verifier can speak first, **timestamp** if there is a trusted common clock, otherwise **sequence numbers** (e.g. rolling codes in car keys); the freshness field must be **inside the MAC or encryption**.

出处 [[L9 实用安全协议#^l9-four-questions|四个问题]]；[[L9 实用安全协议#^l9-replay|重放攻击]]；[[L9 实用安全协议#^l9-fresh|三种新鲜性机制]]；[[L9 实用安全协议#^l9-fresh-choose|按信道选]]

### 挑战–应答与反射攻击

没有考过。
- **Challenge–response**: the verifier sends a nonce $N$ and the prover returns $\mathrm{MAC}(K,N)$.
- **Reflection attack**: in mutual authentication, Darth **reflects a challenge back to its sender** in a second session and uses the answer; every MAC is correct.
- Fix: make the two directions differ, by including **the sender's identity** in the MAC or using **a different key for each direction**.

出处 [[L9 实用安全协议#^l9-cr|挑战–应答]]；[[L9 实用安全协议#^l9-reflect|反射攻击]]

### Needham–Schroeder、Denning–Sacco 攻击与 Kerberos

没有考过；课堂练习做过：攻破 Needham–Schroeder。
- With a **key distribution centre (KDC)**, each user shares one long-term key with the KDC, $n$ keys instead of $n(n-1)/2$, and the KDC issues a **session key** for each conversation.
- **Needham–Schroeder's flaw**: the package forwarded to Bob, $E(K_b,[K_s,\mathrm{ID}_A])$, has **no freshness**.
- **Denning–Sacco attack**: an attacker holding an **old session key** replays that old package to Bob and completes the last two messages; they prove someone **holds $K_s$ now**, not that **$K_s$ is new**.
- Fix: put a **timestamp inside the package encrypted for Bob**, at the cost of synchronised clocks.
- **Kerberos** adds timestamps and splits the KDC into an **authentication server** and a **ticket-granting server**: the user logs in once and uses **tickets** for services (**single sign-on**), and the password never crosses the network.

出处 [[L9 实用安全协议#^l9-ns|Needham–Schroeder]]；[[L9 实用安全协议#^l9-ds|Denning–Sacco 攻击]]；[[L9 实用安全协议#^l9-ds-fix|修法]]；[[L9 实用安全协议#^l9-kerberos|Kerberos]]

### TLS 1.3：零件、绑定、给什么不给什么

没有考过；课堂练习做过：TLS 的每个零件来自哪一讲。
- TLS combines **ephemeral Diffie–Hellman** (a fresh shared secret and forward secrecy), **certificates** (the key belongs to the name), a **signature over the handshake transcript** (CertificateVerify), **AES-GCM** for the data, and **Finished MACs** (same keys, same transcript).
- The essential **binding**: the server **signs the key exchange with its certificate's private key**; without it a man in the middle simply **forwards the real certificate** and runs DH with each side.
- Signatures and MACs over the whole transcript stop **downgrade attacks**.
- TLS gives **server authentication, confidentiality, integrity and forward secrecy**; it does **not** give client authentication by default, protection on the endpoints, honesty of the website, or privacy of **metadata**.
- **Forward secrecy**: stealing the server's long-term private key later **does not decrypt past recorded sessions**, because ephemeral DH values are deleted after each handshake.

出处 [[L9 实用安全协议#^l9-tls-pieces|零件来自哪一讲]]；[[L9 实用安全协议#^l9-binding|绑定]]；[[L9 实用安全协议#^l9-tls-scope|给什么不给什么]]；[[L9 实用安全协议#^l9-fs|前向保密]]

### 网络准入控制与 802.1X

没有考过。
- **Network access control (NAC)**: the **access requestor** asks, the **policy server** decides, the **network access server** enforces.
- Authentication asks who you are; **posture assessment** asks whether it is safe to let you in, and non-compliant devices go to a **quarantine segment**.
- **IEEE 802.1X** works at the **link layer**: until authentication succeeds, the port **passes only authentication messages**.
- Its roles are the **supplicant** (the device), the **authenticator** (the switch or access point, controlling the port) and the **authentication server** (usually RADIUS, deciding).

出处 [[L9 实用安全协议#^l9-nac|NAC 的三个组成部分]]；[[L9 实用安全协议#^l9-nac-enforce|姿态评估与执行]]；[[L9 实用安全协议#^l9-8021x|802.1X]]

### EAP 的三方交互（配图）

考过 1 次：2023 Q2(c) 10 分，借助图说明 EAP 在 peer、authenticator、RADIUS 服务器之间的交换。
- EAP is **not an authentication method but a framework**: a **generic transport for authentication exchanges** into which methods are plugged (**EAP-TLS**, **PEAP / EAP-TTLS**, **EAP-SIM / AKA**).
- **EAP peer (supplicant)**: the client device that wants network access.
- **EAP authenticator**: the access point or switch that **controls the port**; in **pass-through mode** it **relays EAP messages without understanding the method**, then **enforces the decision**.
- **Authentication server (RADIUS)**: **chooses the method, verifies the credentials and decides**.
- **Transport**: **EAPOL (EAP over LAN, IEEE 802.1X)** between peer and authenticator, with **only EAP traffic allowed** until success; **EAP inside RADIUS packets** between authenticator and server.

The exchange, numbered as in the diagram:
1. The peer connects and may send **EAPOL-Start**.
2. The authenticator sends **EAP-Request/Identity**.
3. The peer replies **EAP-Response/Identity**.
4. The authenticator forwards it in a **RADIUS Access-Request**.
5. The server chooses the method and returns an **EAP-Request inside an Access-Challenge**.
6. The authenticator relays the EAP-Request to the peer.
7. The peer answers with an **EAP-Response**.
8. The authenticator relays it in another Access-Request; **steps 5–8 repeat as the method needs**.
9. If the credentials are verified, the server sends **Access-Accept carrying EAP-Success**; otherwise **Access-Reject carrying EAP-Failure**.
10. The authenticator forwards **EAP-Success** and **opens (authorises) the port**; after a failure the port stays closed.

- EAP has four message types: **Request, Response, Success, Failure**; because the authenticator only relays, **new methods need no change to access points**, which is what "extensible" means.

照着画的图：
![[Q EAP 交互.png|560]]
蓝色是 peer 与 authenticator 之间的 EAPOL，绿色是 authenticator 与服务器之间装在 RADIUS 里的 EAP；5 到 8 按认证方法的需要重复。

出处 [[L9 实用安全协议#^l9-eap|EAP 是框架]]；[[L9 实用安全协议#^l9-eap-roles|三方]]；[[L9 实用安全协议#^l9-eap-carriers|两段路的装法]]；[[L9 实用安全协议#^l9-eap-flow|十步交换]]；[[L9 实用安全协议#^l9-eap-fail|失败时]]

### 无线安全与评估一个接入设计

没有考过；课堂练习做过：评估四种接入设计。
- **WEP**: RC4 with a **24-bit IV** and one shared, never-changed key; IVs repeat within hours, so keystreams repeat and the key is recovered from minutes of traffic.
- **WPA2**: AES-CCMP with session keys from a **four-way handshake**; sound, but a captured handshake allows **offline password guessing**.
- **WPA3**: a **password-authenticated key exchange** with forward secrecy; every guess needs a live exchange.
- **802.1X controls who connects**, checked once at connection; it does **not encrypt** the traffic: that needs **MACsec** on wired links, **WPA3-Enterprise** on Wi-Fi, or **TLS** end to end.
- Authentication answers **who you are**, not whether the device is safe or how far a compromise spreads; **strong authentication on a flat network** is common and dangerous, and **segmentation** limits the damage.

出处 [[L9 实用安全协议#^l9-wifi|WEP、WPA2、WPA3]]；[[L9 实用安全协议#^l9-8021x-limits|802.1X 管什么]]；[[L9 实用安全协议#^l9-eval|评估接入设计]]；[[L9 实用安全协议#^l9-eval-lessons|三条结论]]

## L10 网络安全：威胁、攻击与防御

### 密码学管不到的攻击

没有考过。
- Cryptography cannot stop **malware on the endpoint** (it reads data before encryption), **stolen credentials** (a real login passes every check), **insiders**, **unpatched internal services**, or **denial of service** (TLS gives no availability).

出处 [[L10 网络安全：威胁、攻击与防御#^l10-crypto-limits|五种情况]]

### 病毒与蠕虫的区别

考过 1 次：模拟卷 Q1(b) 4 分。
- **Host**: a virus **attaches itself to a host file or program** and inserts copies of itself into other hosts; a worm is a **standalone program carrying its own propagation code**.
- **Trigger**: a virus spreads only when **its infected host is run**, so it **usually needs human action**; a worm **usually spreads across the network without any user action**, exploiting **vulnerable services**.
- These are the typical cases, not the definition: a boot-sector virus runs automatically at start-up, and a mass-mailing worm (e.g. ILOVEYOU) spreads only when users open the attachment.
- **Speed**: worm outbreaks are typically measured in **minutes**, virus outbreaks in **weeks**.
- **Defence**: worms are contained by **patching and network segmentation**; viruses by **not running untrusted files** and anti-malware scanning.
- **Both self-replicate**; a **Trojan** does not: it **disguises itself** as something the user wants and is installed by the user.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-virus-worm|病毒与蠕虫]]；[[L10 网络安全：威胁、攻击与防御#^l10-propagation|传播方式的三个判据]]

### 恶意软件的载荷；勒索软件五步

没有考过；课堂练习做过：六个案例各判传播方式和载荷。
- Separate **propagation** (virus, worm, Trojan, drive-by download) from **payload** (ransomware, spyware or keylogger, botnet client, rootkit, wiper); any propagation can carry any payload.
- Spread is stopped by **segmentation and patching**; damage is limited by **backups and least privilege**.
- Ransomware: **initial access** → **establish and escalate** → **move laterally** → **exfiltrate** (double extortion) → **destroy backups, then encrypt**.
- Its defences are not cryptographic: **patch** exposed services, **least privilege**, **segmentation**, **offline or immutable, tested backups**.
- Backups do not undo **exfiltration**, and paying the ransom neither removes the leak threat nor closes the entry point.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-payloads|五种载荷]]；[[L10 网络安全：威胁、攻击与防御#^l10-two-halves|扩散与损失分开防]]；[[L10 网络安全：威胁、攻击与防御#^l10-ransomware-stages|勒索软件五步]]；[[L10 网络安全：威胁、攻击与防御#^l10-ransomware-defences|四项防御]]

### 冒充地址、会话劫持、中间人、DNS 投毒

没有考过。
- **IP spoofing** (a forged source address) is stopped by **ingress and egress filtering**; **MAC spoofing** by **802.1X**, so MAC filtering is not a real control.
- **Session hijacking**: stealing a **session token** (cookie) takes over a logged-in session, bypassing passwords and MFA; defences: **TLS everywhere**, tokens **bound to the connection**, **short-lived tokens**, **re-authentication** for sensitive actions.
- **Man in the middle** (e.g. after **ARP poisoning**) is solved by **certificate-authenticated TLS** with correct certificate checking.
- **DNS poisoning**: forged replies poison the **resolver's cache** and send users to the attacker; defences: **DNSSEC** (signed records), with certificate checks as a backstop.
- ARP and DNS poisoning attack the **lookup mechanism**, which assumes nobody lies.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-spoofing|IP 与 MAC 欺骗]]；[[L10 网络安全：威胁、攻击与防御#^l10-session-hijack|会话劫持]]；[[L10 网络安全：威胁、攻击与防御#^l10-arp-mitm|中间人]]；[[L10 网络安全：威胁、攻击与防御#^l10-dns-poison|DNS 投毒]]

### 拒绝服务

没有考过。
- DoS attacks **availability**, which is a **capacity** property; cryptography cannot create bandwidth.
- Types: **volumetric** (fills the bandwidth), **protocol** (e.g. a **SYN flood** exhausting connection state), **application** (cheap requests that are expensive to serve; hardest to distinguish).
- **DDoS** floods from a **botnet** of thousands of sources at once, so blocking one address does not help.
- Defences: **capacity and distribution**, **upstream filtering and scrubbing**, **rate limiting**, **SYN cookies**.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-dos-capacity|可用性是容量问题]]；[[L10 网络安全：威胁、攻击与防御#^l10-dos-types|三类]]；[[L10 网络安全：威胁、攻击与防御#^l10-dos-defences|防御]]

### 直接型与反射型 DDoS

没有考过。
- **Direct DDoS**: the bots send traffic **straight to the victim**, with **their own or spoofed** source addresses; the victim sees the bots or the forged addresses.
- **Reflected DDoS**: the bots send requests to **innocent servers (reflectors)** with **the victim's address as the source**, and the reflectors **reply to the victim**; spoofing is **required**, and the victim sees only normal servers, which can be neither traced to the attacker nor simply blocked.
- When the replies are **much larger than the requests**, a reflected attack is also an **amplification** attack: the victim receives the attacker's traffic multiplied by reply size ÷ request size.
- The botnet is often run in **two layers**: the attacker commands a few **master zombies**, which command many **slave zombies**; the extra layer makes the attacker harder to trace.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-ddos-direct|直接型与反射型]]；[[L10 网络安全：威胁、攻击与防御#^l10-ddos-amplification|反射放大]]

### 注入、XSS 与 CSRF

没有考过。
- **SQL injection**: untrusted input is **concatenated into a query** and executed as code; the fix is **parameterised queries**, which send code and data separately, a structural fix.
- **Filtering dangerous characters is a denylist** that always misses some encoding.
- **XSS** (cross-site scripting): the attacker's script runs **in other users' browsers as your site**, stored or reflected; it abuses **the user's trust in the site**.
- **CSRF** (cross-site request forgery): the victim's browser sends a request to your site **with the existing session cookie**; it abuses **the site's trust in the browser**.
- CSRF defences: **anti-CSRF tokens**, **SameSite cookies**, **re-authentication** for sensitive actions.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-injection|SQL 注入]]；[[L10 网络安全：威胁、攻击与防御#^l10-param-query|参数化查询]]；[[L10 网络安全：威胁、攻击与防御#^l10-xss-csrf|XSS 与 CSRF]]；[[L10 网络安全：威胁、攻击与防御#^l10-xss-csrf-trust|方向相反的信任]]

### 社会工程

没有考过。
- Forms: **phishing**, **spear phishing**, **business email compromise**, **pretexting**, **baiting and quid pro quo**.
- Technical controls fail because social engineering makes **legitimate people use legitimate credentials**; it exploits **authority, urgency, helpfulness, familiarity and fear**.
- Defences: **phishing-resistant MFA**, **out-of-band verification** of payment changes by a second person, filtering, and a culture where mistakes are **reported safely and quickly**.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-social-forms|五种手法]]；[[L10 网络安全：威胁、攻击与防御#^l10-social-why|为什么技术挡不住]]；[[L10 网络安全：威胁、攻击与防御#^l10-social-defences|管用的防御]]

### 防火墙、DMZ、入侵检测

没有考过。
- Firewall types: **packet filter** (addresses and ports, no state), **stateful inspection** (tracks connections), **application-layer proxy** (understands the protocol, inspects content), **next-generation firewall** (adds application and user identification and threat intelligence).
- **Placement matters more than type**: a perimeter firewall cannot see traffic between internal machines; public servers go in a **DMZ** between two firewalls, unable to reach the internal network.
- An **IDS** watches and **alerts**; an **IPS** sits inline and **blocks**, so its mistakes cause outages.
- **Signature-based** detection is accurate for known attacks but blind to new ones; **anomaly-based** detection catches new attacks with many more **false positives**.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-firewall-types|四种防火墙]]；[[L10 网络安全：威胁、攻击与防御#^l10-dmz|位置与 DMZ]]；[[L10 网络安全：威胁、攻击与防御#^l10-ids-ips|IDS 与 IPS]]

### 分段、零信任、事件响应

没有考过。
- **Segmentation**, the isolation principle applied to networks, is the most effective single control against **lateral movement**.
- **Zero trust**: network location grants no trust; **verify explicitly**, **least privilege**, **assume breach**.
- **Incident response**: **prepare**, **detect**, **contain**, **eradicate**, **recover**, **learn**; most of the work happens **before** the incident.
- **Logs** provide accountability and must be **centralised and write-protected**.

出处 [[L10 网络安全：威胁、攻击与防御#^l10-segmentation|分段]]；[[L10 网络安全：威胁、攻击与防御#^l10-zero-trust|零信任]]；[[L10 网络安全：威胁、攻击与防御#^l10-ir-phases|事件响应六步]]；[[L10 网络安全：威胁、攻击与防御#^l10-logging|日志]]

### 攻击与防御配对表

没有考过；课堂练习和课后题都围绕这张表：每种攻击损害什么、主要防御、降的是可能性还是影响。

| Attack | Harms | Main defence | Reduces |
| --- | --- | --- | --- |
| Worm spread | depends on the payload; also floods the network | patching; segmentation | patching: likelihood; segmentation: impact |
| Ransomware | availability, then confidentiality | offline, immutable, tested backups | impact |
| IP spoofing | authenticity | ingress and egress filtering | likelihood |
| MAC spoofing | authenticity | 802.1X | likelihood |
| Session hijacking | authenticity | TLS everywhere, tokens bound to the connection; short-lived tokens, re-authentication | first two: likelihood; last two: impact |
| Man in the middle (ARP poisoning) | confidentiality, then integrity | certificate-authenticated TLS, checked correctly | likelihood |
| DNS poisoning | authenticity | DNSSEC; certificate checks | likelihood |
| DoS / DDoS | availability | capacity and distribution, upstream scrubbing, rate limiting, SYN cookies | likelihood |
| SQL injection | confidentiality | parameterised queries | likelihood |
| XSS | authenticity | output encoding, CSP; HttpOnly cookies | first two: likelihood; HttpOnly: impact |
| CSRF | authenticity | anti-CSRF tokens, SameSite | likelihood |
| Phishing, business email compromise | authenticity | phishing-resistant MFA; out-of-band check by a second person | likelihood |
| Shared accounts, insiders | accountability | individual accounts; centralised, write-protected logs | impact |

出处 [[L10 网络安全：威胁、攻击与防御#^l10-attack-table|攻击与防御配对]]；[[L10 网络安全：威胁、攻击与防御#^l10-budget-questions|钱有限时先买什么]]

## L11 分布式账本与区块链导论

### ★ 区块、链、交易

考过 3 次：2023 Q3(a)(i)、2024 Q3(a)(ii)、2025 Q3(a)(ii)，各 3 分。
- **Block**: the **basic component in which transactions are assembled**; a header (hash of the previous block, timestamp, nonce, Merkle root) followed by the transactions.
- **Chain**: the blocks are linked because **each block stores the hash of the previous block**, giving an ordered, **append-only** chain.
- Changing any block changes its hash and **breaks every later link**, so **tampering is detected**.
- **Transactions**: the **records stored in the blocks**, e.g. **cryptocurrency transfers**, property ownership, loans, birth, death and land records, tracking of goods.
- Each transaction is **signed with the sender's private key**.

出处 [[L11 分布式账本与区块链导论#^l11-block|区块]]；[[L11 分布式账本与区块链导论#^l11-chain|链]]；[[L11 分布式账本与区块链导论#^l11-transaction|交易]]；[[L11 分布式账本与区块链导论#^l11-tamper|改一块后面全对不上]]

### 三种数据结构

考过 1 次：2025 Q3(a)(i) 4 分。
- **Linear linked list of blocks**: each block links to one earlier block and is followed by at most one, so all blocks form a single line.
- **Directed acyclic graph (DAG)**: a block can link to several earlier blocks and be followed by several, with no cycles.
- **Tree-like data structure**: each block links to one earlier block but can be followed by several, so the structure branches.
- The **most common structure in blockchain systems is the linear linked list of blocks**, e.g. Bitcoin.

出处 [[L11 分布式账本与区块链导论#^l11-structures|三种数据结构]]

### 区块链区别于传统数据库的特征

考过 2 次：2024 Q3(a)(i)、模拟卷 Q3(a)(ii)，各 3 分。
- A traditional database is managed by **a central entity (client–server)**; a blockchain is a **peer-to-peer distributed ledger** in which **every node keeps a copy** and **consensus** decides the content.
- **Decentralization**: **no central entity or intermediary** controls and validates transactions.
- **Immutability**: once validated and added, a transaction **cannot be changed or deleted**, whereas database records can be updated and deleted.
- **Transparency**: **anyone can track the transaction history**, especially in a public blockchain.
- Other features: **availability** (no single point of failure), **pseudonymity**, **security** (public/private keys, hashing, digital signatures, encryption), **non-repudiation**, **auditability**, **data tampering** (tampering is detectable).

出处 [[L11 分布式账本与区块链导论#^l11-dlt-dbms|DLT 与数据库对照]]；[[L11 分布式账本与区块链导论#^l11-features|九个特征]]；[[L11 分布式账本与区块链导论#^l11-feat-control|去中心化与可用性]]；[[L11 分布式账本与区块链导论#^l11-feat-trust|不可篡改与防篡改]]

### 分布式与去中心化；区块链的定义

没有考过。
- **Distributed** is about **where** the ledger is stored (on many computers); **decentralised** is about **who decides** (no central entity).
- A blockchain is a data structure that is **read only once written**, where **new data can only be appended at the end**, so it is **highly immutable**.
- Its **key feature**: it **completely eliminates the role of a trusted third party**.

出处 [[L11 分布式账本与区块链导论#^l11-dist-decent|分布式与去中心化]]；[[L11 分布式账本与区块链导论#^l11-definition|区块链的定义]]；[[L11 分布式账本与区块链导论#^l11-key-feature|关键特征]]

## L12 区块链系统概览

### ★ 按准入权限分类：三类链的访问权限

考过 3 次：2023 Q3(a)(ii) 6 分，问怎样分类、各类的权限；2024 Q3(a)(iii)、模拟卷 Q3(a)(iii)，各 3 分，只问三类的权限。
- From the node access permission perspective, blockchain networks are **permissionless** (**no permission needed to join**; identities need not be known) or **permissioned** (**permission needed to join**; identities must be known).
- Permissioned blockchains are further divided into **private** and **consortium** blockchains.
- **Public chain — permissionless**: **any node can join or leave at any time** and **any node can take part in mining**; completely decentralized (e.g. Bitcoin).
- **Private chain — permissioned**: nodes join or leave **only with the permission of a central entity**, and **miners are selected a priori**; completely centralized.
- **Consortium chain — permissioned**: nodes join or leave **with the permission of the consortium of nodes**, and **not all nodes can validate transactions**; partially centralized.

出处 [[L12 区块链系统概览#^l12-access|准入权限]]；[[L12 区块链系统概览#^l12-types|三类链各是什么样]]；[[L12 区块链系统概览#^l12-identity|节点身份]]

### 公有链的问题；开放与封闭的取舍

没有考过。
- **Limited block size** leads to **limited transactions per second** (Bitcoin fewer than 10, Ethereum fewer than 50).
- **Scalability**: more nodes slow block propagation and validation and enlarge the ledger.
- **Energy consumption**: PoW mining wastes huge amounts of energy.
- **Pseudonymity**: an address linked to a person exposes all of that person's transactions (**privacy attacks**), and malicious nodes can hide behind addresses (e.g. **double spending**).
- Public chains need **no trusted party** but are slow and energy-hungry; private chains are fast and confidential but everyone must **trust the central entity**; consortium chains sit in between.

出处 [[L12 区块链系统概览#^l12-issues|公有链的五个问题]]；[[L12 区块链系统概览#^l12-tradeoff|开放与封闭的取舍]]

### 区块链与传统数据库：维护方式与六项对照

没有考过。
- Maintenance: a **centralised database** (one trusted entity) resembles a **private chain**; a **distributed database** (designated nodes) resembles a **consortium chain**; a **public chain** is maintained by **all nodes collectively**.
- **Public verifiability**: anyone can **verify the state of the system at any time** and trace any transaction, because every peer holds the ledger.
- Six things a blockchain needs and a database does not: **hashing**, **public/private keys**, **sequence of records**, **consensus**, **immutability**, **ledger dissemination**.
- Together they give **trust and public availability** without a trusted third party.

出处 [[L12 区块链系统概览#^l12-maintain|维护方式]]；[[L12 区块链系统概览#^l12-verify|公开可验证]]；[[L12 区块链系统概览#^l12-vs-db|六项对照]]；[[L12 区块链系统概览#^l12-trust|信任与公开可得]]

## L13 区块链工作原理（上）

### 三类节点；哪类能产生交易

考过 1 次：模拟卷 Q3(a)(i) 4 分。
- **Full node**: keeps a **complete copy of the ledger** locally, **verifies transactions by itself** and takes part in **routing**.
- **Lightweight node**: keeps **only the header of each block** and asks other nodes when complete information is needed; it also takes part in routing.
- **Miner node**: **runs the consensus mechanism** and **creates and publishes new blocks**; the most powerful nodes, which can change the state of the blockchain.
- **Full nodes and lightweight nodes can generate new transactions**.
- The other two classifications: **leader** (creates blocks) and **validator** (validates blocks); **sender** (creates and signs transactions with its private key) and **receiver**.

出处 [[L13 区块链工作原理（上）#^l13-three-ways|三种分法]]；[[L13 区块链工作原理（上）#^l13-node-table|节点职能表]]；[[L13 区块链工作原理（上）#^l13-full|全节点]]；[[L13 区块链工作原理（上）#^l13-light|轻节点]]；[[L13 区块链工作原理（上）#^l13-miner|矿工节点]]

### 六层架构；加密货币用不到哪一层

考过 1 次：2025 Q3(a)(iv) 4 分。

From top to bottom:
1. **Application layer**: interacts directly with users; wallets, DApps (decentralised applications) and cryptocurrencies run on the client.
2. **Virtualization and smart contract layer**: executes smart contracts in virtual machines and compiles blockchain code.
3. **Consensus layer**: runs the consensus protocol (e.g. PoW, PoS, PBFT) so the P2P nodes agree on the ledger.
4. **Network and OS layer**: manages the P2P network: communication, peer discovery, routing.
5. **Data organization and topology layer**: hashing, data storage and ordering, Merkle trees, cryptographic algorithms, side chains, sharding, off-chain storage.
6. **Hardware layer**: the nodes' hardware (CPU, GPU), which sets their performance.

- The **virtualization and smart contract layer is not necessary for cryptocurrency**: a transfer needs no business logic, e.g. Bitcoin supports transactions only.

出处 [[L13 区块链工作原理（上）#^l13-layers|六层各管什么]]；[[L13 区块链工作原理（上）#^l13-crypto-layer|加密货币用不到的一层]]

### 一笔交易怎样写进每个节点的账本

没有考过。
- **Into the pool**: the user creates an account (key pair), creates and **signs a transaction**, broadcasts it, the validating nodes **check the signature, the balance and double spending**, and valid transactions enter the **transaction pool**.
- **Into a block**: miners gather transactions into a block with the previous block's hash, **mine** it, the block is **validated**, and the winning miner **adds it to the chain**.
- **Accepted by all**: the block is **broadcast**, every node adds it to its local copy (**block confirmation**), and it becomes part of the global blockchain (**block published**).

出处 [[L13 区块链工作原理（上）#^l13-steps-tx|交易进池]]；[[L13 区块链工作原理（上）#^l13-steps-block|打包出块]]；[[L13 区块链工作原理（上）#^l13-steps-publish|全网接受]]

## L14 区块链工作原理（下）

### 区块的组成与哈希指针

没有考过。
- A block has an **outer header** (block size and identification), a **block header** (version, **parent block hash**, **Merkle root**, **timestamp**, **hashing target**, **nonce**) and a **block body** (transaction counter and transactions).
- The parent block hash is a **hash pointer**: it **points to the previous block** and lets anyone **verify the integrity of the chain**.

出处 [[L14 区块链工作原理（下）#^l14-block-parts|区块的三部分]]；[[L14 区块链工作原理（下）#^l14-header|区块头六项]]；[[L14 区块链工作原理（下）#^l14-hash-pointer|哈希指针]]

### Merkle 树的作用

考过 1 次：2025 Q3(a)(iii) 3 分。
- A Merkle tree is a **binary tree of hashes** built from a block's transactions: each leaf is the hash of one transaction, each parent is the hash of its two children, and the **Merkle root** is stored in the **block header**.
- **One hash represents all the transactions**, so the hash link that protects the block header also protects every transaction.
- **Quick integrity check**: if **any transaction is modified, the Merkle root changes**, so tampering is detected by comparing a single hash.
- **Efficient check of one transaction**: a node needs only the block header and the **sibling hashes on the path to the root** ($\log_2 n$ hashes for $n$ transactions), not the whole block, which is why **lightweight nodes** can keep only headers.

出处 [[L14 区块链工作原理（下）#^l14-merkle-build|Merkle 树怎样建]]；[[L14 区块链工作原理（下）#^l14-merkle-uses|三个作用]]；[[L14 区块链工作原理（下）#^l14-merkle-proof|轻节点怎样核对]]

### 治理、平台与两类智能合约

没有考过。
- Governance: a public chain is owned by no one and anyone may modify the ledger; a consortium chain is run by several companies; a private chain by a single organisation; permissioned chains restrict who writes and offer more confidentiality.
- **Bitcoin**: permissionless, **transactions only**, PoW; **Ethereum**: permissionless, **smart contracts** executed on the **Ethereum Virtual Machine (EVM)**, now PoS.
- **Deterministic smart contracts** depend **only on on-chain data**; **non-deterministic** ones depend on **external data**, e.g. flight-delay insurance.

出处 [[L14 区块链工作原理（下）#^l14-governance|治理]]；[[L14 区块链工作原理（下）#^l14-platforms|三类平台]]；[[L14 区块链工作原理（下）#^l14-contract-types|两类智能合约]]

### 可扩展性与提高交易容量的五条

没有考过。
- Scalability has three aspects: **more nodes** (slower propagation and validation), **more transactions** (queues in the pool), **a growing ledger** (storage).
- Ways to increase transaction capacity: **more transactions per block**, **efficient and fast consensus algorithms**, **shorter block intervals**, **off-chain transactions**, **sharding**.

出处 [[L14 区块链工作原理（下）#^l14-scalability|三个方面]]；[[L14 区块链工作原理（下）#^l14-capacity|五条办法]]

### ★ 分片

考过 3 次：2024 Q4(a)(i)、2025 Q4(b)(i)，各 3 分；模拟卷 Q3(b)(v) 2 分，题面印作 sharing。
- **Sharding**: the blockchain **nodes are divided into multiple groups (shards)**, and each shard handles a certain amount of the transactions **in parallel**, instead of every node processing every transaction.
- **Key benefit, greater transaction capacity**: the shards work in parallel, so total throughput grows roughly with **the number of shards**, removing the transaction-capacity bottleneck.
- **High scalability**: adding nodes creates more shards, so capacity **grows with the network** instead of the network slowing down.
- **Low cost**: each node **processes and stores only its own shard's transactions**, reducing its computing, storage and communication cost.
- Issues to handle: **how the complete ledger is kept**, and **how different shards communicate** with each other.

出处 [[L14 区块链工作原理（下）#^l14-sharding|分片]]；[[L14 区块链工作原理（下）#^l14-sharding-adv|三个好处]]；[[L14 区块链工作原理（下）#^l14-sharding-issues|要解决的问题]]

### 链下交易

考过 2 次：2023 Q4(b)(iii)、2024 Q4(a)(iii)，各 3 分。
- **Off-chain transactions** are **offloaded from the main blockchain to a side chain** or a payment channel built on top of it; only the results, or only their **hashes**, are **recorded on the main chain**.
- **Side chain**: a separate chain beside the main chain; coins locked on the main chain are released on the side chain.
- **Payment channel**: two parties lock coins once and exchange signed balances off-chain, so many payments need only two on-chain records.
- **Why capacity increases**: the main chain is limited by **block size, block time and consensus**; off-chain transactions **do not take main-chain block space**, **do not wait for main-chain consensus**, and **many are settled by one on-chain record**.
- Storing only hashes on the main chain also **keeps the ledger small** enough for lightweight nodes.

出处 [[L14 区块链工作原理（下）#^l14-capacity|交易容量受什么限制]]；[[L14 区块链工作原理（下）#^l14-offchain|链下交易]]；[[L14 区块链工作原理（下）#^l14-offchain-ways|两种做法]]；[[L14 区块链工作原理（下）#^l14-offchain-why|为什么能提高容量]]

## L15 区块链共识 I

### ★ 崩溃故障与拜占庭故障

考过 5 次：2023 Q4(b)(i)、2024 Q4(b)(i)、2025 Q3(b)(i)、2025 Q4(a)(i)，各 2 分；模拟卷 Q3(b)(i) 4 分，问两类典型故障。
- **Crash failure**: the node **stops working properly**: it **cannot receive or transmit data** (e.g. it crashes or goes offline), but it **never sends false information**; it happens to legitimate nodes, e.g. through a power or network failure.
- **Byzantine failure (Byzantine attack)**: the node behaves **arbitrarily**: it can **send any false or conflicting information**, e.g. different values to different nodes; it is typically caused by malicious or compromised nodes.
- The two are told apart by **behaviour**: an honest node whose faulty software sends wrong messages is also a Byzantine failure.
- Byzantine failures are **harder to tolerate**, because a lying node must be outvoted: tolerating $f$ of them needs $N\ge3f+1$ nodes instead of $N\ge2f+1$.

出处 [[L15 区块链共识 I#^l15-failures|两类故障]]；[[L15 区块链共识 I#^l15-byz-harder|拜占庭故障更难对付]]

### 公有链为什么不能按人头投票；列出共识机制

考过 1 次：模拟卷 Q3(b)(ii) 3 分，任列三种共识机制。
- In a public chain anyone can create many fake identities (a **Sybil attack**), so one vote per identity cannot work.
- The right to add a block is tied to a resource that cannot be faked: **computing power (PoW)** or **stake (PoS)**.
- Permissioned networks with known members can **vote**: **Paxos** and **RAFT** tolerate crash failures, **PBFT** tolerates Byzantine failures.
- Consensus mechanisms: **Proof of Work (PoW)**, **Proof of Stake (PoS)**, **Practical Byzantine Fault Tolerance (PBFT)**, **Paxos**, **RAFT**.

出处 [[L15 区块链共识 I#^l15-sybil|按资源抽签]]；[[L15 区块链共识 I#^l15-mechanisms|常见共识机制]]

### PoW 的主要思想与关键缺点

考过 1 次：2023 Q3(b)(i) 3 分。
- **Main idea**: miners **compete to solve a cryptographic puzzle**: they change the **nonce** and re-hash the block header until the hash is **below the target** set by the difficulty; it is **hard to solve but easy to verify**.
- **The higher the hash rate, the higher the chance** of solving it first; the **winner adds its block** and **receives the reward**, and the other nodes verify it.
- **Key drawback**: PoW is **computationally expensive** and **consumes a huge amount of energy**.
- Other issues: **double spending** (finality is only probabilistic), **forks**, **long latency** (Bitcoin waits about 6 blocks, about one hour).

出处 [[L15 区块链共识 I#^l15-pow-idea|主要思想]]；[[L15 区块链共识 I#^l15-pow-issues|PoW 的四个问题]]

### 分叉、最长链与终局性

没有考过。
- Two miners may solve the puzzle almost together, so the chain **forks**; nodes follow the **longest chain rule**, and blocks on the abandoned branch return their transactions to the pool.
- PoW gives only **probabilistic finality**: the more blocks follow a block, the less likely it is to be abandoned, which is why confirmation waits for several blocks.

出处 [[L15 区块链共识 I#^l15-fork|分叉]]；[[L15 区块链共识 I#^l15-longest-chain|最长链规则]]；[[L15 区块链共识 I#^l15-finality|终局性]]

### 算力过半的 PoW 系统安不安全

考过 1 次：2025 Q3(b)(iii) 3 分，问上一小问算出的系统是否安全可信。
- PoW is secure only while **honest miners control the majority of the hash rate**; it is **susceptible to the 51% attack**.
- A node with **more than 50% of the hash rate** can **rewrite recent blocks and double-spend**, **exclude other nodes' transactions**, and **win most blocks and rewards**; it cannot forge others' transactions, which are signed.
- If one node holds more than half of the hash rate (e.g. 11 of 20, i.e. 55%), the system is **not secure and not trusted**: it depends on that single node, so it is effectively centralised.
- PoW's fault tolerance: **Byzantine-tolerant with an honest majority of hash rate**, **Sybil-resistant**, and the **difficulty** makes attacks costly.

出处 [[L15 区块链共识 I#^l15-majority|追不追得上]]；[[L15 区块链共识 I#^l15-51|51% 攻击]]；[[L15 区块链共识 I#^l15-51-example|算力过半的例子]]；[[L15 区块链共识 I#^l15-pow-tolerance|PoW 的容错]]

### 比特币为什么用 PoW

考过 1 次：2024 Q3(b)(ii) 3 分。
- **Open, permissionless network**: Bitcoin has no trusted authority and anyone joins with a pseudonym, so voting by identity would fall to a **Sybil attack**; PoW counts **computing power**, which cannot be faked.
- **Tamper resistance**: changing a past block means **redoing the PoW of that block and all later blocks** faster than the rest of the network, which is infeasible while **honest miners hold the majority of the hash rate**.
- **Incentive and easy verification**: the winner is **rewarded with new BTC** and fees, so miners contribute hash rate, and any node verifies the result with **one hash computation**.

出处 [[L15 区块链共识 I#^l15-bitcoin-pow|比特币为什么用 PoW]]；[[L14 区块链工作原理（下）#^l14-bitcoin|比特币]]

### ★ PoS：是什么、优点、为什么适合物联网、缺点

考过 4 次：2023 Q3(b)(iii)、2024 Q3(b)(iii)，各 3 分，问为什么比 PoW 更适合物联网、PoS 的关键缺点；2025 Q3(b)(iv) 3 分，问 PoS 是什么、比 PoW 最大的优势；模拟卷 Q4(a)(ii) 2 分，问 PoS 比 PoW 的优点。
- **PoS**: the block producer is selected **according to the amount of stake** it holds (cryptocurrency or tokens) **instead of its computing power**; **the higher the stake, the higher the chance**.
- PoW miners **compete to solve puzzles**; in PoS **an algorithm selects the winner based on its stake**, and stakes are **locked** in exchange for a reward.
- **Biggest advantage: much lower energy consumption**, because there is **no computing race** to solve hash puzzles.
- **Lower hardware requirements**: winning does not depend on computing power, so a standard server is enough.
- **Faster confirmation**: one block is generated in each round, with no race to solve a puzzle; this holds when each round's block is **voted through and then final**, while a PoS chain that still settles forks by the longest chain must wait several blocks.
- **IoT features**: huge numbers of devices with **limited battery energy, computing power and storage**, mostly **wireless**, often needing **low latency**; PoW is **too expensive, energy-hungry and slow** for them, and PoS fits.
- **Key drawback**: **dominance by the largest stake holders**: more tokens → higher chance to win → more rewards → more tokens, leading to **centralisation**.
- Other issues: **message loss and delay** (synchronisation problem), **communication among committee members**, **fair reward and incentivisation**.
- **Forking is not automatically discouraged by PoS**: unlike PoW, producing blocks on two branches costs almost nothing.

出处 [[L15 区块链共识 I#^l15-pos-idea|按权益选出块者]]；[[L15 区块链共识 I#^l15-pos-select|怎样选出赢家]]；[[L15 区块链共识 I#^l15-pos-adv|PoS 的优点]]；[[L15 区块链共识 I#^l15-pos-iot|为什么适合物联网]]；[[L15 区块链共识 I#^l15-pos-issues|PoS 的问题]]

### 怎样衡量共识的性能

考过 1 次：2023 Q3(b)(iv) 3 分。
- A consensus mechanism is measured by **non-functional metrics**: **performance** and **scalability**.
- **Transaction throughput**: the **number of transactions per second (Tx/s)** = block size ÷ (transaction size × block time).
- **Block confirmation time**: how long a new block must wait before it is confirmed = **number of blocks to wait × block time**.
- **Scalability**: supporting an **increasing load of transactions** and an **increasing number of nodes**.

出处 [[L15 区块链共识 I#^l15-metrics|性能与可扩展性]]；[[L15 区块链共识 I#^l15-throughput|吞吐量]]；[[L15 区块链共识 I#^l15-confirm|确认时间]]

## L16 区块链共识 II

### ★ Paxos 的角色与两个阶段（配图）

考过 4 次：画图说明部署过程 2023 Q4(a)(ii)、2024 Q4(a)(ii)、2025 Q4(b)(iii)，各 3 分；说明主要过程（节点与阶段）模拟卷 Q4(a)(iii) 5 分。
- **Main idea**: Paxos reaches consensus on one value over **unreliable communication**: messages may be delayed, lost, out of order or duplicated, but **not corrupted**; nodes may crash and restart but are **not Byzantine**.
- **A majority represents the whole**: to tolerate $f$ faulty acceptors, **$2f+1$ acceptors** are needed.
- **Roles**: the **proposer** handles client requests and proposes values (an elected proposer acts as the single leader); the **acceptors** accept or reject proposals by the rules; the **learners** learn the agreed value; one process may play all three roles.
- **Phase 1, prepare**: the proposer chooses a **unique proposal number n**, larger than any it has used, and sends **prepare(n)**; an acceptor for which n is **higher than any number it has promised** **promises to ignore proposals below n** and replies **promise(n)**, attaching the highest-numbered proposal it has accepted, if any.
- **Phase 2, accept**: after promises from a **majority**, the proposer sends **accept(n, v)**, where v is **the value of the highest-numbered accepted proposal** reported, or its own value if there is none; an acceptor replies **accepted(n, v)** unless it has promised a higher number.
- **Decision and learning**: once a **majority of acceptors have accepted, v is decided**; the acceptors send accepted(n, v) to the **learners**, and learning is part of phase 2.
- On a timeout the proposer **retries with a higher n**.

照着画的图：
![[L16 Paxos 流程图.png|760]]
蓝色箭头是提案者发出的请求，绿色箭头是接受者回给提案者的答复，紫色箭头是接受者通知学习者。
竖的短线标着 wait for majority，是提案者收到多数（3 个里的 2 个）回复的时刻：到这里就可以往下走，接受者 3 的回复来不来都行，接受者 3 崩溃了也一样。

出处 [[L16 区块链共识 II#^l16-paxos-idea|主要思想与适用场景]]；[[L16 区块链共识 II#^l16-paxos-roles|三种角色]]；[[L16 区块链共识 II#^l16-paxos-diagram|Paxos 流程图]]；[[L16 区块链共识 II#^l16-prepare|第一阶段]]；[[L16 区块链共识 II#^l16-accept|第二阶段]]

### Paxos 完整提案的三个要素

考过 2 次：2023 Q4(a)(i)、2025 Q4(b)(ii)，各 3 分。
- A full proposal is the phase-2 message **accept(n, v)**, with three elements:
	- **accept**: the request asking the acceptors to accept the proposal, sent only after **a majority of acceptors have promised n**;
	- **n, the proposal number**: **globally unique** and **greater than any number the proposer has used before**;
	- **v, the proposed value**: **the value of the highest-numbered proposal** reported in the promises, or the proposer's own value if none was reported.
- The full proposal is created by the **proposer**, accepted by a majority of the **acceptors**, and the decided value is passed to the **learners**.

出处 [[L16 区块链共识 II#^l16-full-proposal|完整提案的三个要素]]；[[L16 区块链共识 II#^l16-paxos-number|提案编号]]

### RAFT：三种角色；能不能抵抗拜占庭故障

考过 1 次：模拟卷 Q4(a)(v) 4 分。
- **Leader**: receives client requests, **manages log replication** and communicates with the followers.
- **Follower**: **passive**; only responds to remote procedure calls (RPCs) and never initiates communication.
- **Candidate**: a node **trying to become the leader by requesting votes**, after an **election timeout**.
- **RAFT cannot resist Byzantine attacks/failures**: it assumes no Byzantine nodes and tolerates only **crash failures** ($N\ge2f+1$).
- **Followers accept the leader's entries without checking them**, so a malicious leader could send different logs to different followers.
- Leader election: a follower that misses the leader's **heartbeats** becomes a candidate, starts a new **term**, votes for itself and requests votes; a **majority** makes it leader, and **one vote per term** with **randomised timeouts** keeps one leader per term.
- Log replication: the leader appends the command and sends **AppendEntries**; an entry is **committed once a majority** of nodes has stored it.

出处 [[L16 区块链共识 II#^l16-raft-roles|三种角色]]；[[L16 区块链共识 II#^l16-raft-byz|不能抵抗拜占庭故障]]；[[L16 区块链共识 II#^l16-raft-election|选主]]；[[L16 区块链共识 II#^l16-raft-log|日志复制]]

## L17 区块链共识 III

### PBFT：角色、五段消息、两轮投票的作用

没有考过；PBFT 要几个节点的计算考过 4 次。
- **PBFT** (Practical Byzantine Fault Tolerance) tolerates $f$ Byzantine nodes as long as **$N\ge3f+1$**; it votes by node, so it suits **permissioned networks with known members**, e.g. consortium chains.
- Replicas are the **primary** (leader, orders requests) and the **backups**; the sub-protocols are **normal operation**, **view change** (replace a faulty primary) and **checkpointing** (discard old messages).
- Normal operation: **request** → **pre-prepare** (the primary assigns a sequence number) → **prepare** (a replica is prepared after $2f+1$ matching messages) → **commit** (it executes after $2f+1$ matching commits) → **reply** (the client accepts **$f+1$ matching replies**).
- **Prepare** stops a lying primary from giving **one sequence number to two requests**; **commit** makes the agreed order **survive a change of primary**.
- Its messages grow with **$N^2$**, so PBFT suits **small groups**.

出处 [[L17 区块链共识 III#^l17-pbft-idea|PBFT 用在哪里]]；[[L17 区块链共识 III#^l17-roles|副本与主节点]]；[[L17 区块链共识 III#^l17-phases|五段消息]]；[[L17 区块链共识 III#^l17-two-rounds|两轮各管什么]]

### Paxos、RAFT、PBFT 的对照与怎样选

没有考过。
- **Paxos and RAFT** tolerate **crash failures**: $2f+1$ nodes, a majority quorum, messages growing with $N$, no signatures.
- **PBFT** tolerates **Byzantine failures**: $3f+1$ nodes, a $2f+1$ quorum, messages growing with $N^2$, signed messages.
- Choose by the nodes: a public chain uses **PoW or PoS**; known, trusted members use **RAFT or Paxos**; known members that may be malicious use **PBFT** with few nodes.
- In bandwidth-limited networks, a layered design runs **RAFT inside each group and PBFT among the group leaders**.

出处 [[L17 区块链共识 III#^l17-compare|三种协议对照]]；[[L17 区块链共识 III#^l17-raft-byz|RAFT 防不了拜占庭]]；[[L17 区块链共识 III#^l17-choose|怎样选]]

## L18 区块链赋能的认知无线电网络

### 授权与非授权频谱；主用户与次用户

考过 2 次：2025 Q4(c)(ii) 主用户与次用户、模拟卷 Q4(c)(ii) 授权与非授权频谱，各 2 分。
- **Licensed spectrum** is **managed by the government** and can **only be used by licensed users** who buy it, e.g. telecom operators; it is protected from other transmitters.
- **Unlicensed spectrum** can be **used free of charge by anyone at any time**, e.g. the ISM band used by Wi-Fi, with no protection from interference.
- **Primary users (PUs)** are the **licensed users**: they **have priority** and use the band whenever they need it.
- **Secondary users (SUs)**, the cognitive radio devices, are **unlicensed**: they use licensed spectrum **only when PUs are not using it**, **must not cause harmful interference**, and **must leave the band when a PU arrives**.

出处 [[L18 区块链赋能的认知无线电网络#^l18-licensed|授权与非授权频谱]]；[[L18 区块链赋能的认知无线电网络#^l18-pu-su|主用户与次用户]]

### 频谱共享的好处

考过 2 次：2023 Q4(c)(i)、2025 Q4(c)(i)，各 2 分。
- Radio **spectrum is a scarce and expensive natural resource** and demand keeps growing, but it is **allocated statically**, so much **licensed spectrum is under-utilised**, since its use varies with time and location.
- **Spectrum sharing** (dynamic spectrum access through cognitive radio) lets SUs use licensed bands **when the PUs are idle**; the main benefit is **much higher spectrum utilisation**, serving more users without buying new spectrum.

出处 [[L18 区块链赋能的认知无线电网络#^l18-static|静态分配]]；[[L18 区块链赋能的认知无线电网络#^l18-sharing|频谱共享的好处]]

### 避免接入碰撞的好处

考过 2 次：2024 Q4(c)(i) 3 分；模拟卷 Q4(c)(i) 2 分，任写两条。
- A collision loses both packets and forces **retransmission**, wasting energy, spectrum and time, so avoiding collisions:
	- **improves system throughput**;
	- **improves spectrum utilisation**;
	- **reduces latency**;
	- **reduces energy consumption**;
	- **improves the connectivity** of the system.
- Blockchain avoids collisions in four steps: **local consensus** within each SU group on channel allocation, **broadcast** to all SUs, other SUs **do not use those resources**, so **collision-free access** works with channel hopping.

出处 [[L18 区块链赋能的认知无线电网络#^l18-collision-benefits|避免碰撞的好处]]；[[L18 区块链赋能的认知无线电网络#^l18-four-steps|区块链避免碰撞的四步]]

### 没有区块链为什么难建立可信环境；区块链能帮什么

考过 1 次：2023 Q4(c)(ii) 2 分。
- Without blockchain, spectrum sharing relies on a **central entity** (regulator or broker) to validate transactions and monitor access: everyone must **trust it**, trades **wait for its permission**, and it is a **single point of failure** and a **DoS target**.
- The users **do not trust each other**, and without an **immutable, shared ledger with non-repudiation**, records of who used which channel and who paid can be **modified or denied**.
- Blockchain helps through **joint verification and validation**, **no central-authority node**, and **robustness against single-point failures**.
- Six benefits: **no central entity**, **immutability**, **availability**, **DoS resilience**, **non-repudiation**, **smart contract integration**.

出处 [[L18 区块链赋能的认知无线电网络#^l18-no-trust|没有区块链，信任从哪来]]；[[L18 区块链赋能的认知无线电网络#^l18-how-helps|用共识代替中心]]；[[L18 区块链赋能的认知无线电网络#^l18-six-benefits|六项好处]]

### ★ 区块链用于认知无线电的难点与部署代价

考过 4 次：难点 2023 Q4(c)(iii)、2025 Q4(c)(iii)、模拟卷 Q4(c)(iii)，各 2 分；部署代价 2024 Q4(c)(ii) 3 分。
- **High communication overhead**: wireless channels **already have limited capacity**, yet transactions, blocks and consensus messages must be broadcast over them, competing with user data.
- **High memory (storage) overhead**: every node keeps a **growing copy of the ledger**, but **mobile devices lack memory**.
- **High computing and energy cost**: signing, verifying and running consensus, especially **PoW mining**, drain battery devices.
- **Management**: **who owns the ledger** (a spectrum broker would be a centre again), **how nodes join and leave**, and **which consensus protocol** to use.
- These costs also add **latency**: a spectrum lease takes effect only after consensus.

出处 [[L18 区块链赋能的认知无线电网络#^l18-governance|怎样管]]；[[L18 区块链赋能的认知无线电网络#^l18-overheads|部署的代价]]

### 有中心的无线网络能否用区块链增强安全与隐私

考过 1 次：2024 Q3(b)(iv) 2 分。
- **Yes, to some extent**: a **permissioned blockchain** kept by several base stations makes data and logs **immutable, tamper-evident and auditable**, removing the **single point of failure and of trust**.
- **User privacy**: users appear under **pseudonyms** instead of real names, only authorised nodes read the ledger, and sensitive data are encrypted before going on chain.
- **Limitation**: one operator still controls the network, in effect a private chain, so the gain from decentralisation is small, and the **communication, storage and computing overheads** remain.

出处 [[L18 区块链赋能的认知无线电网络#^l18-centralised|有中心的网络]]

### 无中心的无线网络为什么难达成共识、用哪种

考过 2 次：2023 Q3(b)(v) 4 分、2024 Q3(b)(v) 5 分。
- **Why it is hard**: **unreliable wireless channels** (loss, delay and disorder leave nodes with outdated ledgers), **limited bandwidth** (consensus messages compete with data), **mobility** (participants and the majority keep changing), **limited energy, computing and storage**, and possible **malicious nodes**.
- **RAFT** (or Paxos) when the nodes are trusted: designed for **unreliable, asynchronous communication**, needs only a **majority**, replaces a lost leader by **election**, and is **lightweight**, with about $2(N-1)$ messages per entry and no mining.
- If malicious nodes are expected, **PBFT** ($N\ge3f+1$) **only within small groups**, because its messages grow with $N^2$, e.g. RAFT inside each group and PBFT among the group leaders.
- **PoW is not suitable**: too much computation and energy, slow blocks and forks.

出处 [[L18 区块链赋能的认知无线电网络#^l18-why-hard|为什么难达成共识]]；[[L18 区块链赋能的认知无线电网络#^l18-consensus-compare|几种共识对照]]；[[L18 区块链赋能的认知无线电网络#^l18-which-consensus|选哪种]]

### ★ 为认知无线电网络设计区块链系统

考过 3 次：2023 Q4(c)(iv)、2024 Q4(c)(iii)、2025 Q4(c)(iv)，各 5 分；2024 年起题面另要求识别、评估风险，并说明怎样用风险管理流程减缓。
- **System**: a **consortium (permissioned) blockchain** recording spectrum availability, leases and payments, so spectrum is shared and traded **without a central regulator approving every trade**.
- **Participant nodes**: **PU base stations** (operators) are **full nodes and validators**; **SUs** (CR devices) are **lightweight nodes** that **sense idle channels** and send **signed** requests and payments; the **regulator** issues **certificates** for joining and audits.
- **Consensus**: **PBFT among the few, known validators**, tolerating $f$ malicious validators when $N\ge3f+1$ (4 validators tolerate 1); blocks are **final without forks** and **no mining** is needed; SU groups reach **local consensus** for collision-free access.
- **Smart contract**: **match** an SU's request with an idle channel, lock a **deposit** and **pay** the PU, **record the lease**, **revoke** it when it expires or **the PU returns**, and **penalise** interference or non-payment.
- **Risks**, rated by likelihood × impact: **a PU returning before consensus finishes** (high, high: the SU stops at once on sensing; transmit power limits), **false sensing reports or fake identities** (certificates, cooperative sensing, PBFT, deposits), **privacy leakage** (pseudonyms, restricted reading, encryption), **device overhead** (SUs as lightweight nodes).
- **Risk management process**: **identify** assets, threats and vulnerabilities → **assess** likelihood × impact → **prioritise** → **mitigate**, reducing likelihood or impact **to an acceptable level, never to zero** → **monitor and review**, repeating when nodes or threats change.

出处 [[L18 区块链赋能的认知无线电网络#^l18-design-nodes|参与节点]]；[[L18 区块链赋能的认知无线电网络#^l18-design-consensus|共识]]；[[L18 区块链赋能的认知无线电网络#^l18-design-contract|智能合约]]；[[L18 区块链赋能的认知无线电网络#^l18-design-risks|风险表]]；[[L18 区块链赋能的认知无线电网络#^l18-risk-process|风险管理流程]]

### 区块链的其他应用

考过 1 次：模拟卷 Q4(c)(iv) 2 分，再列两个认知无线电以外的应用。
- Any **distributed system requiring trusted data exchange**: **cryptocurrency**, **food supply chain** traceability, **smart grid** (peer-to-peer energy trading), **connected and autonomous vehicles** (tamper-proof driving data), **D2D caching** (blockchain-verified federated learning).

出处 [[L18 区块链赋能的认知无线电网络#^l18-other-apps|其他应用]]

## L19 区块链应用：网联自动驾驶

### BEST 与 BFT-DPoS

没有考过。
- Connected and autonomous vehicle networks face **driving safety**, **data security and privacy**, **limited vehicle capability** and **centralised network management**; BEST answers with a **blockchain at the roadside units (edge)** and **AI risk assessment in the cloud**.
- **DPoS** (delegated proof of stake): stake holders **vote for a few delegates**, which take turns producing blocks.
- **BFT-DPoS**: the producer broadcasts a signed block once, and the block is valid and irreversible with **more than 2/3 of the validators' signatures**.
- Why BFT-DPoS: PoW is too slow and energy-hungry, RAFT does not stop malicious RSUs, and PBFT's messages grow with $N^2$; BFT-DPoS **tolerates Byzantine nodes** with about $2(N-1)$ messages and fast blocks.

出处 [[L19 区块链应用：网联自动驾驶#^l19-challenges|CAV 网络的麻烦]]；[[L19 区块链应用：网联自动驾驶#^l19-dpos|DPoS]]；[[L19 区块链应用：网联自动驾驶#^l19-round|一轮共识的五步]]；[[L19 区块链应用：网联自动驾驶#^l19-why|为什么选 BFT-DPoS]]

## L20 区块链应用：D2D 缓存

### 联邦学习与两层区块链

没有考过。
- **Federated learning** exchanges **learning models rather than raw data**, protecting privacy, but cannot ensure the models are **delivered, honest and correctly aggregated**.
- **Sub-chains** inside each cluster run **RAFT**: the elected leader aggregates the area model, messages grow only with $N$, and crash and omission faults are tolerated.
- The **main chain** among the cluster leaders runs **PBFT**: it tolerates malicious leaders, and it is affordable because there are few leaders.
- Byzantine faults are still resisted: false local models are caught by the leaders' checks, and false area models by PBFT among the leaders.

出处 [[L20 区块链应用：D2D 缓存#^l20-fl|联邦学习]]；[[L20 区块链应用：D2D 缓存#^l20-gaps|联邦学习还缺什么]]；[[L20 区块链应用：D2D 缓存#^l20-raft|子链为什么用 RAFT]]；[[L20 区块链应用：D2D 缓存#^l20-pbft|主链为什么用 PBFT]]；[[L20 区块链应用：D2D 缓存#^l20-byz|拜占庭故障靠什么挡]]
