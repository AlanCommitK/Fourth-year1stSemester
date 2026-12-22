---
chapter: 复习
status: 已完成
---

# IS 从题目入手

> [!info] 这一篇是什么
> 收了 2023、2024、2025 三份期末卷和模拟卷的全部小问，按题型分节：第 1–15 节对应 Q1、Q2，考前半（L1-2–L10）；第 16–26 节对应 Q3、Q4，考区块链（L11–L20）。
> 卷面三年相同：四题全做，每题 25 分，共 100 分，限时 2 小时，用英文作答；可以用不能存文字、不能画图的计算器；卷首要求图标注清楚、画得够大。
> 每道题依次是英文原题（逐字照录，方括号里是分值）、折起来的英文答案（只看加粗的字就能拼出得分点）、一行出处（链到讲这个知识点的讲义）；同一道题考过几次的只写一次，标题里列出各卷题号。
> 课程介绍说前 10 讲今年大改、考题也会跟着变，所以前半按今年的讲法作答，并按题型收了 Tutorial 1 的十个案例和今年的课堂练习（两样都没有分值），往年没考过的题型另开一节；课堂练习的答案以课上给的为准，案例附的示范解答有不少错，要点里逐一指出。

## 1 CIA 三属性的场景分析

考过：2023 Q1(a)(i)（8 分）、(ii)（7 分）。
题面写明可以不止一项受到攻击（more than one may apply），并要求 "analyse all aspects of CIA"：机密性、完整性、可用性三项各有结论和理由，包括没有受到攻击的那一项。

### 2023 Q1(a)(i)（8 分）

> Determine whether each of the followings are an attack on confidentiality, integrity, and/or availability (more than one may apply). Justify your answers. Justification should analyse all aspects of CIA.
> (i) Sam copies Mary’s lab report despite copying being strictly prohibited. [8]

> [!example]- 英文考场答案
> **Confidentiality — attacked (the main property).** Confidentiality means preserving authorised restrictions on access and disclosure.
> Copying is strictly prohibited, so Sam **reads and obtains Mary's report without authorisation**: this is an **unauthorised disclosure of information**.
> **Integrity — Mary's report is not attacked.** Integrity means guarding against improper modification or destruction; Sam only copies the report, so **Mary's file is not modified or destroyed**.
> **Integrity — the assessment records are attacked if Sam submits the copy.** The records would then say that **Sam produced work he did not produce**: false information enters the marking records, and the **authenticity** of Sam's submission is lost as well.
> **Availability — not attacked.** Availability means timely and reliable access to information; **Mary still has her report and can submit it on time**, because copying removes or blocks nothing.
> **Conclusion**: an attack on **confidentiality**, and on the **integrity of the assessment records** once the copy is submitted; **not** an attack on **availability**.
>
> 要点：完整性要分清对象。
> Mary 的文件没有被改动；被弄假的是"这份报告是谁做的"这条成绩记录。
> 辅导课的 CIA 归类练习 T01 里，John copies Mary's homework 和这一问几乎同题，答法相同：机密性为主，作业交上去以后，成绩记录的完整性也受损。

出处 [[L1-2 信息安全基础#^l12-cia|CIA 三属性]]；[[L1-2 信息安全基础#^l12-cia-steps|逐项判 C、I、A]]；[[L1-2 信息安全基础#^l12-extensions|CIA 之外的三种属性]]

### 2023 Q1(a)(ii)（7 分）

> Determine whether each of the followings are an attack on confidentiality, integrity, and/or availability (more than one may apply). Justify your answers. Justification should analyse all aspects of CIA.
> (ii) Paul crashes Linda's computer system using a distributed denial of services (DDoS) attack. [7]

> [!example]- 英文考场答案
> **Availability — attacked (the main property).** In a DDoS attack **many compromised machines (a botnet) flood Linda's system with traffic** until it **crashes**.
> Linda loses **timely and reliable access** to her system and information: a **denial of service**.
> **Integrity — only as a side effect.** The flood itself changes no stored data, but a **sudden crash can corrupt or destroy open or unsaved files**; if that happens, integrity (improper modification or destruction of information) is violated too.
> **Confidentiality — not attacked.** The attack only sends traffic to the system: **Paul does not read or obtain any of Linda's information**, so nothing is disclosed.
> **Conclusion**: mainly an attack on **availability**; on **integrity only if data is lost or corrupted** in the crash; **not** an attack on **confidentiality**.
>
> 要点：完整性是有条件的：洪泛本身不改数据，宕机才可能毁掉没存盘的文件。
> 机密性不受影响，因为攻击者只是在发流量，没有读到任何内容。

出处 [[L1-2 信息安全基础#^l12-cia|CIA 三属性]]；[[L1-2 信息安全基础#^l12-cia-steps|逐项判 C、I、A]]；[[L1-2 信息安全基础#^l12-cia-ddos|网店被 DDoS 的例子]]；[[L10 网络安全：威胁、攻击与防御#^l10-dos-capacity|拒绝服务]]

### 今年课堂练习：哪种属性受损

#### L1-2 Activity 2：六起事件各丢了哪种属性

> Which property was lost?
> For each incident, name the property that is PRIMARILY violated, then one that is violated as a consequence.
> Confidentiality · Integrity · Availability · Authenticity · Accountability · Non-repudiation
> 1. A grade spreadsheet is quietly altered so that one student's mark changes from 42 to 72.
> 2. The virtual learning environment is offline for three days during coursework deadline week.
> 3. An email from the Head of School's address asks Finance to pay an urgent invoice. It was not from him.
> 4. A misconfigured cloud storage bucket exposes 40,000 student records to anyone with the URL.
> 5. Everyone in the team logs in as “admin”. Nobody can establish who dropped the production database.
> 6. A supplier denies having submitted a purchase order. They did submit it, but there is no proof.
>
> One more: a laptop with full-disk encryption is stolen. It held the only copy of a PhD thesis. Which property was lost?

> [!example]- 英文答案
>
> | # | Primary | Knock-on | Why |
> | --- | --- | --- | --- |
> | 1 Grade altered 42 → 72 | **Integrity** | **Accountability** | Unauthorised modification; if no audit trail names the editor, accountability fails too |
> | 2 VLE offline for three days | **Availability** | — | Timely and reliable access denied; nothing was read or changed |
> | 3 Spoofed email from the Head of School | **Authenticity** | **Integrity** | The originator was not genuine (business email compromise); it works because we trust display names |
> | 4 Cloud bucket exposes 40,000 records | **Confidentiality** | **Privacy** | Unauthorised disclosure; a misconfiguration, not an attack |
> | 5 Shared admin account, unattributable deletion | **Accountability** | **Availability** | The action cannot be traced to an entity; the data loss is availability, the inability to say who is the deeper failure |
> | 6 Supplier denies a purchase order | **Non-repudiation** | **Integrity** | No cryptographic evidence binds the order to the sender, so the claim is unprovable |
>
> The stolen laptop: **availability was lost, not confidentiality**.
> Full-disk encryption did its job, so **confidentiality is intact**; what was lost is **the only copy of the thesis**, permanently.
> A control that solves one property may leave another unaddressed: **backups and encryption are not substitutes** for one another.
>
> 要点：第 4 行的连带属性，课上的答案写 privacy（隐私），不在题面列出的六种属性里；只许在这六种里选时，这一格写"—"。
> 被偷的笔记本看着像机密性的事，可是加密让数据读不出来，丢的是唯一的一份论文，也就是可用性。

出处 [[L1-2 信息安全基础#^l12-cia|CIA 三属性]]；[[L1-2 信息安全基础#^l12-extensions|CIA 之外的三种属性]]

#### L1-2 CIA 场景练习 Scenario C：水厂的远程控制系统

> Instructions: For each scenario, consider all three properties of the CIA triad. If a property is NOT compromised, say so and explain why. That earns marks too. Be specific: point to the event in the scenario that supports each judgement.
>
> Scenario C — Municipal water treatment plant
> A small town’s water treatment plant lets engineers log in remotely to its control system (SCADA) for out-of-hours maintenance. The remote-access software still uses the vendor’s default password. An attacker finds the system with an internet scanner and logs in. They raise the sodium hydroxide (lye) dosing setpoint to a dangerous level and change the operator dashboard so that it continues to display normal readings. They then change the operator account passwords, locking plant staff out of the control screens. An operator notices the unusual chemical smell during a site walk-round and switches the plant to manual control before any treated water leaves the facility. The plant’s configuration files and network diagrams were viewable to the attacker during the session.
> (i) Determine whether this is an attack on confidentiality, integrity and/or availability (more than one may apply). Justify your answers. Your justification should analyse all aspects of the CIA triad.
> (ii) Propose an appropriate security measure. Briefly explain how it protects the CIA property or properties you identified as compromised.

> [!example]- 英文答案
> **(i)**
> - **Integrity — attacked.** The attacker **raised the lye dosing setpoint** and **altered the operator dashboard** so that it shows false, normal readings: an **unauthorised modification** of the control data and of the information the operators rely on.
> - **Availability — attacked.** Changing the operator passwords **locked the staff out of the control screens**: authorised users lost **timely and reliable access** to the control system and had to fall back to manual control.
> - **Confidentiality — attacked.** The **configuration files and network diagrams were viewable** to an unauthorised person: an **unauthorised disclosure**, which also helps the attacker plan later attacks.
> - So all three properties are compromised; the **root cause** is the **vendor's default password** on a remote-access service reachable from the Internet.
>
> **(ii) Measure**: **remove the default credentials** and put remote access **behind a VPN with multi-factor authentication**, with unique, strong credentials for each engineer, enabled only when maintenance is needed.
> - It stops the **unauthorised login** that every compromise in (i) depended on, so it protects **integrity** (no one can change setpoints or the dashboard), **availability** (no one can lock the staff out) and **confidentiality** (no one can browse the files).
> - Logging every remote session and an independent alarm on dosing levels would **detect** a change even when the dashboard is falsified.
>
> 要点：这一题课上没有给答案，上面按 L1-2 的三步自己做：三种属性逐一判，每个判断指向场景里的一件事。
> 三种属性都受到攻击；(ii) 的措施针对三者共同的起点，即默认口令加上能从互联网直接登录。

出处 [[L1-2 信息安全基础#^l12-cia|CIA 三属性]]；[[L1-2 信息安全基础#^l12-cia-steps|逐项判 C、I、A]]；[[L1-2 信息安全基础#^l12-cia-portal|考试平台的例子]]

### 同源练习：T01 的其余情景

T01 是辅导课的一组 CIA 归类练习，七个情景共用一个题干，和 2023 Q1(a) 的题干几乎一样；其中 John 抄作业、Paul 让 Linda 的系统崩溃两个情景，2023 卷几乎原样考过，就是上面 (i)、(ii) 两问。
下面是另外五个：
> Classify each of the following as an attack on confidentiality, integrity, and/or availability (more than one may apply). Justify your answers.
> 1. Liza spoofs Julie's IP address to gain access to her computer.
> 2. Jena obtains Peter's credit card number and has the card company cancel the card and replace it with another card bearing a different account number.
> 3. Rosy registers the domain name "AddisonWesley.com" and refuses to let the publishing house buy or use it.
> 4. Gina forges Roger's signature on a deed.
> 5. Carol changes the amount of Angelo's check from \$100 to \$1,000.

> [!example]- 英文答案
> 1. **Integrity, then confidentiality.** Spoofing **forges the source address**, so the packets carry **false information about who sent them**: a masquerade, an attack on the **authenticity** of the origin, which counts under integrity.
>    Once in, Liza can **read Julie's files without authorisation** (confidentiality); availability is affected **only if** she deletes or locks something.
> 2. **Confidentiality, integrity and availability.** Peter's card number is **disclosed** to Jena (confidentiality); posing as Peter, she has the card company **change his account records** (integrity).
>    The card is **cancelled**, so Peter **cannot use it** until a new card reaches him (availability).
> 3. **Availability.** The publishing house **cannot use a resource it needs**, the domain carrying its own name (**cybersquatting**).
>    Nothing is read or changed, so **confidentiality and integrity are not attacked**.
> 4. **Integrity.** The deed now carries a **forged signature**, a **false record that Roger agreed** to it; its authenticity and non-repudiation fail with it.
>    Nothing is disclosed and nobody is blocked, so **confidentiality and availability are not attacked**.
> 5. **Integrity.** The amount on the check is **modified without authorisation**, from \$100 to \$1,000.
>    Nothing is disclosed and nobody is blocked, so **confidentiality and availability are not attacked**.
>
> 要点：答案每个情景都把三种属性判一遍，没受攻击的也给一句理由；完整性看的是哪一份数据被改了，或者成了假的。
> 第 1 题伪造源地址就是冒充，L1-2 把冒充归在真实性；只许在 C、I、A 里选时归进完整性，因为被弄假的是"这些包是谁发的"这条信息。
> 第 2 题三种属性都受影响，因为一个情景里有三个动作：拿到卡号，冒充 Peter 让发卡行改记录，旧卡被注销。

出处 [[L1-2 信息安全基础#^l12-cia|CIA 三属性]]；[[L1-2 信息安全基础#^l12-cia-steps|逐项判 C、I、A]]；[[L1-2 信息安全基础#^l12-extensions|CIA 之外的三种属性]]；[[L10 网络安全：威胁、攻击与防御#^l10-spoofing|IP 欺骗]]

## 2 威胁向量与风险评估

考过：模拟卷 Q1(a)（7 分）；2024 Q1(a)（8 + 8 + 4 分）；2025 Q1(a)（5 + 5 + 10 分）。
模拟卷的官方答案分三部分：定义、一个例子、识别方法，7 分落在这三样上。
2024 年题面要求每个判断都附简短理由（Justify each answer with short reasoning）；2025 年 (iii) 的 10 分要求自己定刻度、算出每个威胁的优先级，并逐条写理由。

### 模拟卷 Q1(a)（7 分）

> Briefly explain ‘threat vector’ with an example. How a threat vector can be identified? [7]

> [!example]- 英文考场答案
> **Definition.** A threat vector describes **where a threat originates (its source)** and **the path it takes to reach a target** (an asset).
> **Example.** An **e-mail sent from outside the organisation to an employee**, with an irresistible subject line and an **executable attachment that is a Trojan**; if the employee opens it, the Trojan **compromises the employee's computer**.
> Source: an external attacker; path: an e-mail attachment opened by the user; target: the employee's computer and the data reachable from it.
> **Identification.** **Create a threat vector table**: list the threats you are concerned about, with the **source** and the **target** of each, and the path between them.
> **Enumerate the threat sources systematically** so that none is missed: **external attackers**, **insiders** (malicious or careless), **third parties** (suppliers, contractors, cloud providers) and **accidents and natural events** (hardware failures, software bugs, power cuts, fire).
> For each source, ask which asset it can reach through which part of the **attack surface** (network, software, human).
> Then add **likelihood and impact** to each row to rank the threats.
>
> 要点：威胁向量由来源、路径、目标三段组成；只写"钓鱼邮件"是一个威胁，还不是一条威胁向量。

出处 [[L1-2 信息安全基础#^l12-threat-vector|威胁向量]]；[[L1-2 信息安全基础#^l12-tv-identify|怎样找全威胁向量]]

### 2024 Q1(a)(i)–(iii)（8 + 8 + 4 分）

> You have been appointed as the security analyst for the Chengdu Healthcare System (CHS). CHS stores sensitive patient health records in a cloud database. You were given your first assignment to assess potential threats and prioritise remediations. You carried out a thorough investigation and found the following threats/vulnerabilities:
> - Lack of encryption
> - No multi-factor authentication
> - Unpatched operating systems and software
> - Some employees share password with one another
>
> Answer the following questions (Justify each answer with short reasoning) [20]
> (i) For each identified threat/vulnerability, assess the risk level (high, medium, low). Provide justification [8]
> (ii) Assess their priority level with appropriate justification (critical, high, medium, low). [8]
> (iii) Create your strategy on remedying the threats/vulnerabilities and briefly discuss them. [4]

> [!example]- 英文考场答案
> **Scale.** Likelihood (L) and impact (I) are rated **High = 3, Medium = 2, Low = 1**, and **risk score $= L \times I$**, following $\text{risk} = P(\text{threat exploits vulnerability}) \times \text{cost of damage}$.
> Risk level: **High = 6–9, Medium = 3–4, Low = 1–2**.
> Priority: **Critical = 9, High = 6, Medium = 3–4, Low = 1–2**.
> **Order**: by **priority level** first; within a level, by **risk score**; equal scores, the **higher impact** first; equal impact too, the **cheaper and quicker fix** first.
> The asset is the patients' health records, which are highly sensitive and legally protected.
>
> **(i) Risk level**
>
> | Threat / vulnerability | Likelihood | Impact | Risk |
> | --- | --- | --- | --- |
> | Lack of encryption | Medium (2): the records are exposed **only after the database, a backup or the network link has been reached** | High (3): **every record is readable in plain text**; privacy-law breach and fines | **High (6)** |
> | No multi-factor authentication (MFA) | High (3): **passwords are phished, guessed or reused**, and the cloud login is reachable from the Internet | High (3): **one stolen password is a full, legitimate login** to the records | **High (9)** |
> | Unpatched OS and software | High (3): **known flaws are published and scanned for automatically**; the number-one initial access vector | High (3): **full control of the servers**, data theft or ransomware | **High (9)** |
> | Shared passwords | Medium (2): **needs a colleague to misuse the password, or the shared password to leak** | Medium (2): the users are already staff, but **no action can be traced to one person** (accountability lost) | **Medium (4)** |
>
> **(ii) Priority**
> - **Unpatched OS and software — Critical (9).** It can be exploited remotely by automated tools today, and **patching is a routine fix**.
> - **No MFA — Critical (9).** One stolen password opens the whole database; **enabling MFA blocks most credential attacks**.
>   These two have the same score and the same impact (High); **patching is cheaper and quicker** than rolling MFA out to every account, so **unpatched systems come first**, with MFA started straight after.
> - **Lack of encryption — High (6).** It does not let attackers in, but it **decides how much they get once they are in** (it reduces impact); it needs key-management planning, so it **follows the two entry points**.
> - **Shared passwords — Medium (4).** It is fixed with **individual accounts**, and the MFA roll-out forces one account per person anyway.
>
> **(iii) Remediation strategy** (in priority order)
> 1. **Patch management**: apply critical security patches at once, then on a fixed schedule with automatic updates and vulnerability scanning; isolate systems that cannot be patched yet.
> 2. **Enforce MFA** on every account, starting with remote, cloud-console and administrator accounts.
> 3. **Encrypt the records at rest** (database, disks, backups, e.g. with AES) **and in transit** (TLS); keep the keys in a separate key-management service with restricted access.
> 4. **End password sharing**: one account per person with least privilege, a password policy, staff training, and **audit logs** so that every access is traceable.
>
> 要点：等级没有唯一答案，得分靠每一格都有理由、全表用同一把尺子。
> 课程 Tutorial 1 的 Case 1（ACME 医院，在本节后面）几乎同题，多一项过期的杀毒软件；示范解答有三处判法和上面不同，上面都没有照搬：
> - 缺加密：示范判风险高、优先级 critical，理由是病人数据一泄露就违反医疗隐私法规（示范写的是 HIPAA），加密是别的防线失守后的最后一道。
>   按上面的刻度，排到 critical 要把可能性评成高；可是 L1-2 讲过，拿偷来的口令登录的人照样读得到加密存储的数据，所以上面把缺加密排在未打补丁、缺多因素认证这两个入口之后。
> - 未打补丁：示范判风险中、优先级中，理由是另有控制兜着；题面没写有别的控制，按 L1-2 的规则不能假设，所以上面的可能性、影响照样评高。
> - 共用口令：示范判风险高、优先级高；上面评中，因为要同事滥用口令或口令外泄才出事，用口令的人本来就是员工。

出处 [[L1-2 信息安全基础#^l12-register-rules|定优先级、排先后的规则]]；[[L1-2 信息安全基础#^l12-li-scale|可能性与影响的判据]]；[[L1-2 信息安全基础#^l12-priority-scale|刻度与优先级]]；[[L1-2 信息安全基础#^l12-remediation|补救降可能性还是降影响]]

### 2025 Q1(a)(i)–(iii)（5 + 5 + 10 分）

> MediSys is a healthcare technology company providing electronic health record (EHR) platforms to hospitals. Their system stores patient medical data, billing information, and integrates with third-party diagnostic tools. Consider the context and audited security event below.
>
> **Context**
> - **Employees**: Software engineers, medical researchers, support staff.
> - **Contractors**: Build machine learning models for patient diagnosis.
> - **Cloud provider**: Hosts the EHR system and billing services.
> - **Resellers**: Provide MediSys products to regional clinics.
> - **Attackers**: Target health data for ransom or sale.
>
> **Security Events**
> ✓ **Employee misconduct**: A data scientist downloaded proprietary machine learning models (intellectual property) to take to a competitor.
> ✓ **Cloud error**: Cloud provider accidentally deleted patient billing records and encrypted credit card info during migration.
> ✓ **Reseller breach**: Regional distributor’s portal hacked, exposing hospital payment data.
> ✓ **DDoS attack**: Hackers launched a denial-of-service attack against MediSys’ telehealth portal.
> ✓ **Software bug**: A faulty code patch in the diagnostic tool led to incorrect medical recommendations
>
> Create a table containing 6 columns with headings: source, threat, target/asset, threat likelihood, impact severity and risk priority. Answer the following questions:
> (i) Analyse the security incidents considering the given context and create a basic threat vector for each incident (populate the first 3 column of the table) [5]
> (ii) Assess the threat likelihood and impact severity. Assign a level (high medium or low) for each security incident (fill up column 4 and 5). [5]
> (iii) Set your own scale of risk priority level (very high, high, medium or low). Calculate the risk priority level for each of the threats in threat vector table (fill up column 6). Provide justification for each priority assignment. [10]

> [!example]- 英文考场答案
> **Scale for (iii).** Threat likelihood and impact severity are rated **High = 3, Medium = 2, Low = 1**, and **risk score $= \text{likelihood} \times \text{impact}$**.
> Risk priority: **Very high = 9, High = 6, Medium = 3–4, Low = 1–2**.
> **Order**: by **priority level** first; within a level, by **risk score**; equal scores, the **higher impact** first; equal impact too, the **cheaper and quicker fix** first.
>
> | Source | Threat | Target / asset | Threat likelihood | Impact severity | Risk priority |
> | --- | --- | --- | --- | --- | --- |
> | Employee (data scientist, insider) | Theft of intellectual property | Proprietary machine learning models | Medium | High | **High** ($2 \times 3 = 6$) |
> | Cloud provider (accidental) | Accidental deletion of data during migration | Patient billing records and encrypted card data | Low | High | **Medium** ($1 \times 3 = 3$) |
> | Reseller (third-party portal, hacked) | Unauthorised access to the portal, exposing data | Hospital payment data | High | High | **Very high** ($3 \times 3 = 9$) |
> | Attackers (external hackers) | Denial of service (DDoS) | Telehealth portal (its availability) | High | Medium | **High** ($3 \times 2 = 6$) |
> | Contractors (third-party developers of the diagnostic tool, accidental) | Faulty code patch giving wrong output | Diagnostic tool and its medical recommendations | High | High | **Very high** ($3 \times 3 = 9$) |
>
> **Justification** (likelihood; impact; priority):
> - **Software bug — Very high.** Likelihood High: a faulty patch **has already reached the live tool**, so the contractors' testing does not catch such errors, and patches are frequent.
>   Impact High: **wrong medical recommendations can harm patients** (an integrity failure that threatens patient safety).
>   Same score and same impact as the reseller breach, but **the fix is quicker and cheaper**: MediSys can **roll back the faulty patch at once** and require testing before the next one; so it **comes first**.
> - **Reseller breach — Very high.** Likelihood High: **third parties are involved in about half of all breaches**, and MediSys does not control the reseller's security.
>   Impact High: **hospital payment data is exposed**, leading to fraud, fines and loss of the hospitals' trust.
>   Its fix depends on **the reseller securing its own portal**, which MediSys can only demand and audit, so it **comes second**.
> - **Employee misconduct — High.** Likelihood Medium: it needs a malicious insider, but data scientists have **legitimate access** and models are easy to copy.
>   Impact High: **core intellectual property goes to a competitor**.
> - **DDoS attack — High.** Likelihood High: the portal is **Internet-facing and botnets are cheap to hire**.
>   Impact Medium: **availability is lost only temporarily**; no data is stolen or changed, and the service returns when the attack stops.
>   Same score (6) as employee misconduct but **lower impact**, so it comes **after** employee misconduct.
> - **Cloud error — Medium.** Likelihood Low: it is **accidental** and happens **only during infrequent migrations**.
>   Impact High: billing records may be lost and billing stops (the card data was encrypted, so it was not disclosed).
>
> 要点：来源一列取自题面 Context 列出的五类，一起事件对一类：员工、承包商、云服务商、经销商、攻击者。
> 题面说诊断工具是第三方的（integrates with third-party diagnostic tools），给病人诊断的机器学习模型又是承包商做的，所以软件缺陷的来源写承包商，不写自家的软件工程师。
> 刻度规定了乘积怎样对应四个等级，每一行都按它算；软件缺陷和经销商泄露同分、影响也相同，按补救便宜、见效快的在前排先后。

出处 [[L1-2 信息安全基础#^l12-threat-vector|威胁向量]]；[[L1-2 信息安全基础#^l12-li-scale|可能性与影响的判据]]；[[L1-2 信息安全基础#^l12-priority-scale|刻度与优先级]]；[[L1-2 信息安全基础#^l12-risk-example|学习平台的例子]]

### Tutorial 1 Case 1

> UseCase 1: Threat Modelling Scenario Focused On Security And Privacy Attacks
> You are the security analyst for the ACME Healthcare system. ACME stores sensitive patient health records in a cloud database. Your job is to assess potential threats and prioritize remediations.
> Identified Threats/Vulnerabilities:
> - Lack of encryption allows plaintext data exfiltration if the cloud database is breached.
> - No multi-factor authentication leaves accounts vulnerable to password attacks.
> - Unpatched operating systems and software increase exploit risks.
> - Employees sharing passwords leads to unauthorized access.
> - Outdated antivirus allows new malware strains to evade detection.
>
> For each identified threat/vulnerability, assess the risk level (high, medium, low) and priority (critical, high, medium, low).
> Justify each ranking with a short explanation.

> [!example]- 英文答案
> **Scale.** Likelihood (L) and impact (I) are rated **High = 3, Medium = 2, Low = 1**, and **risk score $= L \times I$**.
> Risk level: **High = 6–9, Medium = 3–4, Low = 1–2**.
> Priority: **Critical = 9, High = 6, Medium = 3–4, Low = 1–2**.
> **Order**: by priority level first; within a level, by risk score; equal scores, the **higher impact** first, then the **quicker and cheaper fix** first.
> **Assumption**: only the controls the scenario mentions exist; no other defence is assumed.
>
> | Threat / vulnerability | Likelihood | Impact | Risk level | Priority |
> | --- | --- | --- | --- | --- |
> | Unpatched OS and software | High | High | **High (9)** | **Critical** |
> | No multi-factor authentication | High | High | **High (9)** | **Critical** |
> | Outdated antivirus | Medium | High | **High (6)** | **High** |
> | Lack of encryption | Medium | High | **High (6)** | **High** |
> | Employees sharing passwords | Medium | Medium | **Medium (4)** | **Medium** |
>
> **Justification** (likelihood; impact; fix):
> - **Unpatched OS and software — Critical.** L High: published flaws are **scanned for and exploited automatically**.
>   I High: **control of the servers** means theft, alteration or ransomware of all the records.
>   Fix: **patch management** (reduces likelihood).
> - **No MFA — Critical.** L High: **password attacks** (phishing, guessing, reused passwords) are routine, and the cloud login is reachable from the Internet.
>   I High: **one stolen password is a full, legitimate login**, and the database serves that session **readable records**, encrypted at rest or not.
>   Same score and impact as unpatched systems, but **patching is cheaper and quicker** than rolling MFA out to every account, so No MFA comes **second** and is started straight after.
>   Fix: **MFA on every account** (reduces likelihood).
> - **Outdated antivirus — High.** L Medium: the malware must first be **delivered and run** on a staff machine, and the outdated antivirus still catches **older strains**.
>   I High: **undetected malware** on a machine that reaches the records can steal passwords or encrypt the data.
>   Same score and impact as lack of encryption, but its fix, **turning on signature updates**, is **quick and cheap**, so it comes **first**.
>   Behaviour-based endpoint protection follows, because signatures miss brand-new strains (both reduce likelihood).
> - **Lack of encryption — High.** L Medium: in the scenario's own words, data leaks only "**if the cloud database is breached**", so another failure must come first.
>   I High: every record is then **readable in plain text**, a breach of patient privacy and of the law.
>   Fix: **encryption at rest and in transit** (reduces impact, not likelihood); it needs key management, so it takes longer.
> - **Shared passwords — Medium.** L Medium: misuse needs a colleague to abuse the password or the shared password to leak.
>   I Medium: the users are already staff, but **no action can be traced to one person** (accountability is lost).
>   Fix: **individual accounts** and audit logs; the MFA roll-out forces one account per person anyway.
>
> 要点：和 2024 Q1(a) 几乎同题，多一项过期的杀毒软件，不问补救方案；刻度和前四项的判断与 2024 那一题一致，每行附一句修法，是为了说清优先级为什么这样排。
> 示范解答的错：五项只评了三项，漏了缺多因素认证和过期的杀毒软件；把共用口令的修法写成"改默认口令"，可员工之间共用口令和设备出厂的默认口令是两回事；说未打补丁有"其他控制"帮忙、所以只算中风险，没有依据，场景里提到的控制没有一项是完好的：没有加密，没有多因素认证，杀毒软件过期，口令还是共用的。
> 示范把缺加密排第一，理由是访问控制这类防线失效时加密还能兜底（even if other layers like access controls fail），这条理由不成立：有人用偷来的口令登录，访问控制就失效了，数据库照常把读得懂的数据交给他；存储加密和传输加密只在硬盘、备份或线路被人拿到时起作用。

出处 [[L1-2 信息安全基础#^l12-li-scale|可能性与影响的判据]]；[[L1-2 信息安全基础#^l12-priority-scale|刻度与优先级]]；[[L1-2 信息安全基础#^l12-register-rules|调级与排序的规则]]；[[L1-2 信息安全基础#^l12-remediation|补救降可能性还是降影响]]

### Tutorial 1 Case 2

> Case Study 2: For Assessing The CIA Triad In A Computer Security Model
> You are the head of IT security at a small company. You need to evaluate the confidentiality, integrity, and availability of the company's customer database according to the CIA triad model.
> The database contains customer names, addresses, phone numbers, credit card information, and purchase history. Access is currently restricted to database administrators and customer service staff. No encryption is used on the data. The database is backed up to tape weekly and stored offsite.
> Your options are:
> - Confidentiality:
>   - Low - No encryption of data
>   - Medium - Encrypt credit card data only
>   - High - Encrypt all sensitive customer data
> - Integrity:
>   - Low - No integrity checks on data
>   - Medium - Daily integrity checks on key data fields
>   - High - Real-time integrity monitoring and alerting
> - Availability:
>   - Low - Weekly offsite tape backups only
>   - Medium - Daily onsite backups, weekly offsite backups
>   - High - Real-time database replication to an alternate site
>
> You must choose a level for each component and justify your choices based on the company's specific situation, resources, and security priorities.
> After assigning levels, you must prioritize the components to guide security investment.

> [!example]- 英文答案
> **Situation.** A **small company** (limited budget) keeps **card data and personal data in clear**; access is limited to administrators and customer service, and the only other safeguard is a **weekly tape backup**, itself unencrypted and stored offsite.
> All three properties are at **Low** today.
>
> **Levels chosen**:
> - **Confidentiality — High: encrypt all sensitive customer data, backup tapes included.**
>   Card numbers, names, addresses and purchase history are **readable by anyone who gets a copy**: an attacker who reaches the database, a careless or malicious insider, or whoever finds a lost tape; Medium would leave the personal data exposed.
>   The card industry's rules (**PCI DSS**) require stored card numbers to be **unreadable**.
>   Encryption does **not** stop authorised users, so customer service staff should see only the **last four digits** of a card (**least privilege**).
> - **Integrity — Medium: daily integrity checks on key data fields.**
>   An improper change to an address or an order is **rarer and less harmful** than disclosure, and it can be corrected; real-time monitoring is **too costly for a small company**.
>   Daily checks also stop a **corrupted copy** from being backed up unnoticed.
> - **Availability — Medium: daily onsite backups, weekly offsite backups.**
>   With weekly tapes, a disk failure or ransomware can **lose up to a week of orders**; daily backups cut that to **one day**, and the offsite copy survives a fire or ransomware at the site.
>   **Backups decide how much data survives** a failure (everything up to the last backup); **replication keeps the service running** during the failure, which no backup does.
>   Some downtime while restoring is acceptable for this business, and replication **does not replace backups**: a deletion or a ransomware encryption is copied to the second site at once.
>
> **Priority for investment: 1 Confidentiality, 2 Availability, 3 Integrity.**
> The order follows **the largest risk under each property**, scored as likelihood × impact with High = 3, Medium = 2, Low = 1: card and personal data stored in clear, **Medium × High $= 2 \times 3 = 6$**; losing up to a week of orders, **Medium × Medium $= 2 \times 2 = 4$** (the loss is bounded by the backup interval, and nothing is disclosed); an unnoticed change to a record, **Low × Medium $= 1 \times 2 = 2$**.
> **Cost** helps decide **which level each property gets** (real-time integrity monitoring is too costly here); the **investment order follows the risks**, and cost would only break a tie.
>
> 要点：现状三项都在 Low；每一项选哪一档，看这一项面对的风险，也看公司负担得起哪一档；投资先后只按每一项下最大的那个风险排。
> 示范解答的问题：排投资先后拿"实时监控太贵"当理由，成本说明不了哪一项的风险更大；说每天在本地备份就有"良好的可用性"（good availability），言过其实：备份只决定数据能恢复到哪一天，从备份恢复期间服务照样停着，故障期间照常服务要靠冗余和复制；机密性的理由只说了卡号和购买记录，选的 High 档却是加密全部敏感数据，也没提异地磁带同样没有加密。

出处 [[L1-2 信息安全基础#^l12-cia|CIA 三属性]]；[[L1-2 信息安全基础#^l12-backup-replication|备份与冗余复制]]；[[L1-2 信息安全基础#^l12-risk-formula|风险公式]]；[[L1-2 信息安全基础#^l12-li-scale|可能性与影响的判据]]

### 今年课堂练习：给控制措施算账、攻击树、预算排序

#### L1-2 Activity 1：给一项控制措施定价

> Pricing a control
> The situation:
> - A research group keeps three years of unpublished experimental data on one lab PC.
> - If it is lost, re-running the work and missing a grant milestone costs £120,000.
> - Ransomware hits groups like this about once every two years.
>
> The formulas you need: SLE = single loss expectancy (£ per event); ARO = annualised rate of occurrence (events / year); $\text{ALE} = \text{SLE} \times \text{ARO}$; Net benefit of a control $= (\text{ALE before} - \text{ALE after}) - \text{annual cost}$.
> Three options are on the table:
> - A Nightly offsite backup: £4,000 / yr. Event still happens, but SLE drops to £15,000.
> - B Endpoint detection + 24/7 monitoring: £25,000 / yr. SLE unchanged; ARO drops to 0.1.
> - C Air-gap the machine completely: £2,000 / yr + £40,000 / yr lost collaboration. ARO drops to 0.05.
>
> Compute the ALE and net benefit for each. Choose one. Then write down ONE thing this calculation cannot see.

> [!example]- 英文答案
> **Baseline**: $\text{ALE} = 120{,}000 \times 0.5 = 60{,}000$ (£ per year); any control must beat that by more than it costs.
> For A: $\text{ALE after} = 15{,}000 \times 0.5 = 7{,}500$, net benefit $= (60{,}000 - 7{,}500) - 4{,}000 = 48{,}500$.
>
> | Option | SLE | ARO | ALE after | Risk reduced | Annual cost | Net benefit |
> | --- | --- | --- | --- | --- | --- | --- |
> | Do nothing | £120,000 | 0.5 | £60,000 | — | £0 | £0 |
> | A Backup | £15,000 | 0.5 | £7,500 | £52,500 | £4,000 | **+£48,500** |
> | B EDR + monitoring | £120,000 | 0.1 | £12,000 | £48,000 | £25,000 | +£23,000 |
> | C Air-gap | £120,000 | 0.05 | £6,000 | £54,000 | £42,000 | +£12,000 |
> | A + B | £15,000 | 0.1 | £1,500 | £58,500 | £29,000 | +£29,500 |
>
> **Choose A.** The cheapest control wins because it **attacks SLE, not ARO**: it makes the event **survivable rather than rarer**.
> A + B reduces risk the most and is still worse value: **more security is not automatically better security**.
> C is the trap: a small invoice hiding an **enormous operational cost** (£40,000 a year of lost collaboration).
> **What the calculation cannot see** (any one is enough):
> - **Every input is an estimate**: ARO = 0.5 is a guess dressed as a number.
> - **Regulatory fines, reputational damage** and duty of care to research participants are absent.
> - **Tail risk**: one catastrophic year is not the same as many average years.
> - **Backups never restored from are not backups**: controls must be tested, not bought.
>
> 要点：净收益是风险降下来的部分减去每年的花费；C 的花费要把合作受阻的 £40,000 算进去，一年是 £42,000。
> 题面只给了 A、B、C 三个方案，A + B 一行是课上答案加的对照。

出处 [[L1-2 信息安全基础#^l12-ale|SLE、ARO 与 ALE]]；[[L1-2 信息安全基础#^l12-ale-example|实验室电脑的例子]]

#### L1-2 Activity 3：给"截止前读到别人的作业"建攻击树

> Build an attack tree
> ROOT GOAL: read another student's coursework submission before the deadline.
> 1. At least three subgoals. Decompose the root before you think about any individual technique.
> 2. At least six leaves. Each leaf must be something a person could actually attempt on Thursday.
> 3. Label every node AND or OR. Be honest. If it is an AND, say why both parts are genuinely required.
> 4. Score each leaf 1–5 for difficulty. 1 = anyone could do it before lunch. 5 = needs skill, time and luck.
> 5. Mark the cheapest complete path. Add the scores along the path. Lowest total wins.

> [!example]- 英文答案
> One good answer; every node in it is an **OR** node (achieving any one child achieves the parent):
> ![[Q 攻击树.png|680]]
> (Circled numbers: difficulty scores; red: the two cheapest complete paths.)
> - **Three subgoals**: **compromise the account**, **compromise the storage**, **compromise the human**.
> - **Ten leaves with scores**: phish a login page 2, **reuse a password from a public breach 1**, shoulder-surf in the library 2, hijack a session on a shared PC 3; find a misconfigured shared folder 2, exploit a permissions error in the VLE 4, take an unencrypted USB backup 3; **"Can you check my draft?" swap 1**, ask a friend with tutor access 2, pay someone 3.
> - **Scoring**: an **OR node takes the minimum** of its children and an **AND node the sum**, so the root scores $\min(1, 2, 1) = 1$.
> - The cheapest paths are **the two scored 1**, and **neither is technical**.
>   Password reuse costs nothing because the credential is **looked up, not guessed**; the draft swap costs nothing because the victim **hands the file over willingly** and does not see it as an attack.
> - **Where to spend**: **unique passwords** and attention to the draft-swap request are worth more here than any technical control on the VLE.
>
> 要点：课上的答案自称"一种好答案"（one good answer），不是唯一答案；树里没有与节点，因为每个子目标任选一片叶子就能达成。
> 画了与节点的话（例如"拿到 U 盘"并且"破解 U 盘的口令"），这个节点的分是两个子节点相加。
> 课上答案最后一句的原文是 unique passwords and a culture where sharing drafts is normalised are worth more here than any technical control on the VLE；"把交换草稿当成平常事"和课上答案前一句"借草稿是代价最低的攻击"正好相反，像是漏了一个 not，所以上面写成留意借草稿的请求。

出处 [[L1-2 信息安全基础#^l12-attack-tree|攻击树的算法]]；[[L1-2 信息安全基础#^l12-attack-tree-example|读到一份文件的例子]]

#### L10 Activity 4：六项控制里选三项并排序

> Spend the budget
> A mid-sized company has been breached twice in two years — once by ransomware that spread from one laptop across a flat network, once by a payment redirected after a convincing email.
> The board has released a budget and asked for a plan. You may choose THREE of the six options below. Rank your three, and justify each in one sentence.
> - A: A next-generation firewall at the perimeter, replacing the existing one
> - B: Network segmentation, separating finance, research and general office
> - C: Phishing-resistant multi-factor authentication for all staff
> - D: An anomaly-based intrusion detection system with a monitoring contract
> - E: Offline, immutable backups with a quarterly restore test
> - F: A process rule: any change to supplier bank details is verified by phone by a second person
>
> Questions to ask yourselves: Which option addresses which of the two incidents? Which reduces the likelihood, and which reduces the impact? Which costs money, and which costs only a decision? If a third incident happens anyway, which of your three limits the damage most?
> Be ready to say which option you rejected most reluctantly, and why.

> [!example]- 英文答案
> **Choose B, E and F**, ranked in that order:
> 1. **B Segmentation.** It directly addresses what turned **one laptop into a company-wide incident**; it **reduces impact**, and it protects against **attacks nobody has thought of yet**, so it limits the damage most if a third incident happens.
> 2. **E Offline, restore-tested backups.** The **only control that reliably defeats ransomware after it has succeeded**; it **reduces impact**, and "restore-tested" is the operative word.
> 3. **F Out-of-band payment verification.** It **addresses the second incident completely**, **reduces likelihood**, and **costs nothing but a decision**; no technical control would have caught that email.
>
> - **C Phishing-resistant MFA: strong runner-up**, the most reluctant rejection; excellent value for most organisations, but it **does not stop incident two, which needed no stolen credential**.
> - **A New perimeter firewall: reject.** Both incidents **began inside or bypassed the perimeter**, so a boundary control addresses neither.
> - **D Anomaly IDS with monitoring: reject for now.** **Detection without containment** produces alerts about a spread you cannot stop; it is valuable later, once B exists.
>
> **Reasoning**: start from **what actually happened**, not from a product category; take some controls that reduce **likelihood** and some that reduce **impact**; prefer controls that work against attacks you have not imagined.
>
> 要点：课上的答案按 B、E、F 的次序列出选中的三项，上面照这个次序排名：两项降影响，一项降可能性。
> 最便宜的 F 一项就挡住了两起事件中的一起。

出处 [[L10 网络安全：威胁、攻击与防御#^l10-budget-questions|比较控制措施的四个问题]]；[[L10 网络安全：威胁、攻击与防御#^l10-likelihood-impact|降可能性还是降影响]]；[[L1-2 信息安全基础#^l12-remediation|补救]]

## 3 攻击的类型：主动攻击、病毒与蠕虫

考过：模拟卷 Q1(c)（7 分）、Q1(b)（4 分）。
模拟卷主动攻击一题的官方答案是三样：定义、一张图、一串例子。
病毒与蠕虫一题 4 分，官方答案只写了一个区别。

### 模拟卷 Q1(c)（7 分）

> Explain active attack with the aid of a diagram. Give some examples of active attacks. [7]

> [!example]- 英文考场答案
> **Definition.** An active attack **changes the data or harms the system**: the attacker (Darth) **modifies the data stream or creates a false stream**; Darth sits in the communication path, so the message that arrives is **not the message that was sent**.
> Active attacks threaten **integrity and availability** (and authenticity).
> They are **comparatively easy to detect** but **very hard to prevent absolutely**, so the strategy is to **detect, recover, and let detection deter**; passive attacks, by contrast, are prevented by encryption.
>
> The diagram shows Darth sitting on the path between Alice and Bob:
> ![[Q 主动攻击.png|560]]
> **① Darth captures** Alice's message, **② Darth sends** a message to Bob (forged, altered or replayed), and **③ is the normal path** from Alice to Bob, which Darth can also block (red: Darth's actions; dashed: the original traffic).
>
> **Examples**:
> - **Masquerade** (path ②): one entity **pretends to be another**, e.g. an e-mail that appears to come from the Head of School asking Finance to pay an invoice.
> - **Replay** (① capture, ② later): a valid data unit such as an authentication sequence is **captured and retransmitted later** to produce an unauthorised effect, e.g. gaining access.
> - **Modification of messages** (① and ②): part of a legitimate message is **altered, delayed or reordered**, e.g. the amount in a payment order is changed.
> - **Denial of service** (path ③): **normal use of a facility is prevented**, e.g. a botnet floods a web server until customers cannot reach it.
> - **Repudiation** (listed in some classifications): a party **falsely denies having sent or received a message**, e.g. a supplier denies having submitted a purchase order.
>
> 要点：官方答案的例子里还有 repudiation（抵赖：事后否认发过或收过消息），上面列在最后；今年 L1-2 按 X.800 列的具名主动攻击是前四种，抵赖在 STRIDE 里算一类威胁（对应不可否认性）。
> 前四种各写了一句定义加一个实例，并标出用到图上的哪条路径。
> 卷首要求图标注清楚（All graphs should be clearly labelled），图上每个元素都标了名字。

出处 [[L1-2 信息安全基础#^l12-passive-active|被动攻击与主动攻击]]；[[L1-2 信息安全基础#^l12-active-attacks|主动攻击的几种]]；[[L1-2 信息安全基础#^l12-stride|STRIDE 六类]]

### 模拟卷 Q1(b)（4 分）

> What is the difference between a virus and a worm? [4]

> [!example]- 英文考场答案
> - **Host**: a virus **attaches itself to a host file or program** and replicates by inserting copies of itself into other host code; a worm is a **standalone program that carries its own propagation code** and does not modify other host code.
> - **Trigger**: a virus **usually needs human action**: it spreads when a user **runs the infected host**; a worm **typically spreads across the network without any user action**, by exploiting flaws in network services.
> - **Speed**: therefore worm outbreaks are typically measured in **minutes**, virus outbreaks in **weeks**.
> - **Defence**: worm propagation is contained mainly by **patching and network segmentation**; viruses by **not running untrusted files** and by anti-malware scanning.
>
> 要点：两者都会自我复制，不自我复制的是木马（Trojan）；区别在要不要宿主、要不要用户动手。
> 要不要用户动手说的是通常的情形，两边都有例外：引导区病毒（藏在磁盘的启动扇区里）开机就自动运行，不等人打开文件；ILOVEYOU 这类群发邮件的蠕虫，要收件人打开附件才扩散。

出处 [[L10 网络安全：威胁、攻击与防御#^l10-propagation|传播方式]]；[[L10 网络安全：威胁、攻击与防御#^l10-virus-worm|病毒与蠕虫的区别]]；[[L1-2 信息安全基础#^l12-malware|恶意代码]]

### Tutorial 1 Case 9

> Use Case 9: Comparing Active And Passive Attacks In Information Security
> You are the security administrator for a large corporation. You have been tasked with assessing the risk of various attacks on your network and determining how to best defend against them.
> You have identified the following potential threats:
> - Passive Wiretapping - An attacker can tap into the company's network cables and monitor traffic. This allows them to intercept sensitive data in transit.
> - Port Scanning - An attacker scans open ports on the company's servers to determine what services are running and look for vulnerabilities.
> - SQL Injection - An attacker can inject malicious SQL code into input fields on the company's web application to gain access to the backend database.
> - Denial of Service - An attacker is flooding the company's web servers with garbage traffic to overwhelm them and take them offline.
> - Phishing - Emails impersonating the company's CEO are being sent to employees in an attempt to trick them into revealing their passwords.
>
> Consider factors like existing defences, the criticality of targeted systems, and attack complexity when making your decisions. There are no right or wrong answers, but be prepared to logically reason through your choices.

> [!example]- 英文答案
> **1. Passive or active.** A passive attack **only observes**; an active attack **modifies data, creates false data or disrupts** a system:
> - **Passive wiretapping — passive**: release of message contents, and traffic analysis even when the traffic is encrypted; it hits confidentiality.
> - **Port scanning — active reconnaissance**: it **sends probes to the servers** and can be **logged by an IDS**; it prepares later attacks but is **none of the four active attacks** (masquerade, replay, modification, denial of service) and does no damage by itself.
> - **SQL injection — active**: the attacker's input is **executed by the database**; it hits confidentiality and integrity.
> - **Denial of service — active**, the denial-of-service category; it hits availability.
> - **Phishing — active**, a **masquerade** as the CEO; it hits authenticity first, then confidentiality and integrity once passwords are stolen.
>
> **2. Risk.** Likelihood (L) and impact (I): High = 3, Medium = 2, Low = 1; **risk = L × I**: High 6–9, Medium 3–4, Low 1–2; equal scores, the higher impact first, then the cheaper and quicker fix.
> The three factors set the ratings: **attack complexity → likelihood**; **criticality of the targeted system → impact**; **existing defences**: the scenario names none, so **none is assumed**, and an assumed defence is stated together with the rating it changes.
>
> | Rank | Threat | L | I | Risk | Best defence (reduces) |
> | --- | --- | --- | --- | --- | --- |
> | 1 | Phishing | High: the emails **are being sent now**, and sending them is cheap | High: valid passwords open **internal systems** | **High (9)** | **Block the sender and warn staff at once**, then **phishing-resistant MFA**; out-of-band checks of unusual requests (L) |
> | 2 | SQL injection | High: the form is **Internet-facing and injectable**, and tools find such forms automatically | High: the **backend database** | **High (9)** | **Parameterised queries** (L); a least-privilege database account (I) |
> | 3 | Denial of service | High: the flood **is under way** | Medium: front-end web servers, a **temporary** loss; no data is read or changed | **High (6)** | **Upstream filtering and scrubbing**, spare capacity, rate limiting (L) |
> | 4 | Passive wiretapping | Low: it needs **physical access** to the cabling | High: **sensitive data in transit** | **Medium (3)** | **Encrypt the traffic** with TLS or a VPN (I); lock the wiring rooms (L) |
> | 5 | Port scanning | High: scans from the Internet never stop | Low: it reveals only **which services run** | **Medium (3)** | **Close unused ports** and patch the exposed services (L); log the scan sources |
>
> Phishing and SQL injection have the same score and impact; the first step against phishing, blocking the sender and warning staff, is **cheaper and quicker** than changing the web application's code, so **phishing comes first**.
> Wiretapping and port scanning also score the same; wiretapping has the **higher impact**, so it ranks above port scanning.
> **Existing defences change the ratings**: if all sensitive traffic is already encrypted, wiretapping's impact falls to Low and its risk to $1 \times 1 = 1$, Low.
>
> **3. Active against passive.** Passive attacks are **hard to detect** but can be **prevented** by encryption; active attacks are **easier to detect** but **hard to prevent absolutely**, so the strategy against them is to **detect and recover**, on top of preventive fixes such as those in the table.
> Here the active attacks rank highest: two are **already under way**, and SQL injection needs nothing more than a web form.
>
> 要点：答案先分被动、主动，再打分排序；题面列的三个因素各落在一处：攻击的难易定可能性，目标系统的重要程度定影响，已有防御写成明说的假设。
> 端口扫描是高 × 低 = 3 分，照刻度是中（示范评低）；要调低一级，得有题面写明的已有控制，这一题没有。
> 示范解答的错：把端口扫描算作被动攻击不对：扫描要向服务器发探测包，会被入侵检测系统记下，是主动的侦察，被动攻击只有消息内容泄露和流量分析两种；说缓解策略重在预防主动攻击（focus more on preventing active attacks），把两类攻击的对策说反了：主动攻击难以彻底防住，预防之外重在检测和恢复；靠预防（加密）就能挡住的是被动攻击。
> 示范的其他毛病：SQL 注入的首选修法是参数化查询，不是过滤输入；拒绝服务要"等访问控制修好"说不通，洪泛是容量问题；第二轮新添的"敏感流量都已加密"是题面没有的事实，只能写成假设，而且加密降的是影响，不是示范说的可能性。

出处 [[L1-2 信息安全基础#^l12-passive-active|被动攻击与主动攻击]]；[[L1-2 信息安全基础#^l12-port-scan|端口扫描的归类]]；[[L1-2 信息安全基础#^l12-register-rules|调级与排序的规则]]；[[L10 网络安全：威胁、攻击与防御#^l10-param-query|SQL 注入怎样修]]

### 今年课堂练习：恶意软件的传播与载荷

#### L10 Activity 1：六个案例各怎样传播、带什么载荷

> Classify the malware
> For each case, answer BOTH questions: how did it spread, and what was the payload? Some have more than one correct label.
> (a) A user opens an email attachment that looks like an invoice. It installs software that records their keystrokes.
> (b) A flaw in a file-sharing service lets code copy itself to every machine on the network within twenty minutes. No user does anything.
> (c) A free video-editing tool downloaded from a search advert works exactly as advertised, and also mines cryptocurrency.
> (d) Software installed on a server hides its own processes from the task manager and from antivirus scans.
> (e) Code spreads through the network automatically, then encrypts every file it can reach and demands payment.
> (f) A visit to a compromised news site exploits an out-of-date browser plug-in and installs a remote access tool.
>
> Then: which of these six would spread fastest across an organisation, and which single control would slow it most?

> [!example]- 英文答案
>
> | Case | Spreads | Payload | Note |
> | --- | --- | --- | --- |
> | (a) | **Trojan** | **Spyware / keylogger** | The user installed it, believing it was an invoice; no self-replication, so not a virus or a worm |
> | (b) | **Worm** | **None, propagation only** | No user action at all; it exploits a service flaw directly, which is why the timescale is minutes |
> | (c) | **Trojan** | **Cryptomining** | It does what it promised and something else; working as advertised is what makes a Trojan effective |
> | (d) | Already present | **Rootkit** | Not a propagation method; it conceals whatever else is there, which is why compromised machines can look clean |
> | (e) | **Worm** | **Ransomware** | Both labels are needed; this combination caused the largest and fastest incidents on record |
> | (f) | **Drive-by download** | **Remote access tool** | The user only visited a page; the vulnerability was in the plug-in, not in their judgement |
>
> Fastest to spread: **(b) and (e)**. Both are **worms** and neither **requires a user to do anything**: anything needing human action is limited by how fast humans act, a worm only by the network.
> The control that slows them most is **segmentation, not antivirus**: a worm cannot spread to a network it cannot reach.
>
> 要点：每个案例分两问作答：怎样进来（传播方式），进来以后做什么（载荷）；任何一种传播方式都能带任何一种载荷。
> (c)、(f) 的用户都没做不合理的事，管用的防御是应用白名单、补丁和最小权限，不是责怪用户。

出处 [[L10 网络安全：威胁、攻击与防御#^l10-propagation|传播方式]]；[[L10 网络安全：威胁、攻击与防御#^l10-payloads|载荷]]；[[L10 网络安全：威胁、攻击与防御#^l10-two-halves|传播与载荷分开防]]

## 4 安全设计原则

考过：往年卷没有考过这类题。
今年 L1-2 有一道课堂练习：给出六个真实的设计决定，问各违反哪条原则、怎样改；课上的答案每一行是原则名、一句为什么、一句改法。

### 今年课堂练习：违反了哪条设计原则

#### L1-2 Activity 4：六个设计决定各违反哪条原则

> Which principle was violated?
> Each is a real design decision. Name the principle it violates — and then say what the fix is.
> 1. A smart thermostat ships with every port open and the credentials admin / admin. Hardening it is left to the customer.
> 2. A firm invents its own encryption algorithm and refuses to publish it: “if nobody knows how it works, nobody can break it.”
> 3. Every developer holds permanent write access to the production database so that releases are never blocked.
> 4. The authorisation check runs at login. Afterwards the session is trusted for thirty days with no further checks.
> 5. The VPN needs eleven steps and a fourteen-character password changed monthly. Half the staff now tether to their phones.
> 6. A single 2-million-line appliance handles firewalling, antivirus, VPN, mail filtering and data-loss prevention. A bug in the mail filter grants root over all of it.
>
> Bonus: in the backup tool, clicking “Cancel” deletes the existing backup set. Which principle — and how much did that one cost?

> [!example]- 英文答案
>
> | # | Principle violated | Why | The fix |
> | --- | --- | --- | --- |
> | 1 | **Fail-safe defaults** | Access is granted by exclusion, not permission; security depends on a customer action that most customers never take | **Ship closed**: unique per-device credentials, forced change on first use, services off until enabled |
> | 2 | **Open design** | Strength rests on the algorithm staying secret; it will not, and unlike a key it cannot be rotated afterwards | **Use a published, peer-reviewed standard**; keep the key secret and nothing else |
> | 3 | **Least privilege** | Standing universal write access turns any one compromised laptop into total compromise of live data | Automated deployment pipelines; **time-limited, approved, audited** break-glass access for humans |
> | 4 | **Complete mediation** | The decision is cached for thirty days, so the system enforces yesterday's policy; revocation does nothing | **Re-check authorisation on every request**; short-lived tokens; re-authenticate for sensitive operations |
> | 5 | **Psychological acceptability** | The control is unusable, so it is bypassed; the organisation now has worse visibility than if it had done nothing | **Single sign-on with MFA**, long passphrases without forced rotation, a supported route for the awkward cases |
> | 6 | **Economy of mechanism** (also modularity and isolation) | Two million lines of privileged code in one trust domain | **Separate the functions into distinct trust domains**; drop privileges; isolate the parsers |
>
> **Bonus: least astonishment, and it is not a small failure**: one click on "Cancel" **destroys the existing backup set**. "Cancel" universally means "change nothing"; an interface where the intuitive action **destroys data** is a defect in the interface, not a training gap in the user.
> **None of the six is a cryptographic failure**: not one would have been prevented by a stronger cipher.
>
> 要点：第 2 行的开放设计在密码学里就是柯克霍夫原则：除了密钥，一切都可以公开。
> 第 6 行课上的答案另提模块化（modularity）和隔离（isolation），这两条属于讲义里折起来的 C 组。

出处 [[L1-2 信息安全基础#^l12-principles|四组设计原则]]；[[L1-2 信息安全基础#^l12-principles-table|九条原则的意思与例子]]；[[L1-2 信息安全基础#^l12-kerckhoffs|设计原则用在密码算法上]]

## 5 古典密码手算：Playfair 与换位

考过：模拟卷 Q1(d)（7 分）；2023 Q1(b)（8 + 2 分）；2024 Q1(b)（5 分）；2025 Q1(b)（5 分）。
2023 年 Playfair 解密一题 10 分，8 分给"逐步过程"，结果只占 2 分；模拟卷的官方答案写出矩阵、分组和密文。
换位两题各 5 分，一题加密、一题解密。

### 模拟卷 Q1(d)（7 分）

> Design a playfair cipher matrix for a given keyword ‘Chengdu’. Encrypt the following plaintext using this playfair cipher matrix: ‘My place is secure’ [7]

> [!example]- 英文考场答案
> **Matrix.** Write the keyword CHENGDU row by row (no letter repeats), then fill in the remaining letters in alphabetical order; **I and J share one cell**:
>
> | | | | | |
> | --- | --- | --- | --- | --- |
> | C | H | E | N | G |
> | D | U | A | B | F |
> | I/J | K | L | M | O |
> | P | Q | R | S | T |
> | V | W | X | Y | Z |
>
> **Pairs.** MYPLACEISSECURE → MY PL AC EI **SX** SE CU RE: the repeated letters SS fall in one pair, so they are **split with the filler X**.
> **Rules**:
> - **Same row**: each letter is replaced by the letter to its **right** (wrapping around).
> - **Same column**: each letter is replaced by the letter **below** it (wrapping around).
> - **Otherwise (rectangle)**: each letter is replaced by the letter in **its own row and the other letter's column**.
>
> | Pair | MY | PL | AC | EI | SX | SE | CU | RE |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | Case | column | rectangle | rectangle | rectangle | rectangle | rectangle | rectangle | column |
> | Cipher | SN | RI | DE | CL | RY | RN | HD | XA |
>
> Ciphertext: **SN RI DE CL RY RN HD XA**.
>
> 要点：矩形情形最容易把两个字母的结果写反：每个字母取它自己那一行上的那个角。

出处 [[L3 古典密码与密码分析#^l3-playfair-matrix|Playfair 造矩阵]]；[[L3 古典密码与密码分析#^l3-playfair-pairs|明文分组]]；[[L3 古典密码与密码分析#^l3-playfair-rules|Playfair 加密规则]]

### 2023 Q1(b)(i)(ii)（8 + 2 分）

> A hacker tries to intercept a communication which is encrypted using the playfair cipher. The message he found is as follows: “KQDVGYAGQWRXASBZNZ”. After several attempt, the hacker was also able to obtain the keyword used for the encryption: ‘product’.
> (i) Explain the step-by-step process by which the hacker can decipher the encrypted message. [8]
> (ii) Analyse the encrypted text and find the plain text. [2]

> [!example]- 英文考场答案
> **(i) Step-by-step process**
> 1. **Build the $5 \times 5$ matrix from the keyword**: write PRODUCT row by row (no letter repeats), then the remaining letters in alphabetical order, with **I and J in one cell**:
>
> | | | | | |
> | --- | --- | --- | --- | --- |
> | P | R | O | D | U |
> | C | T | A | B | E |
> | F | G | H | I/J | K |
> | L | M | N | Q | S |
> | V | W | X | Y | Z |
>
> 2. **Split the ciphertext into pairs**: KQ DV GY AG QW RX AS BZ NZ.
> 3. **Apply the decryption rules to each pair**, which reverse the encryption rules: **same row → the letter to the left**; **same column → the letter above** (both wrapping around); **otherwise (rectangle)** → the letter in **its own row and the other letter's column**, the same as in encryption.
> All nine pairs here are rectangles; for example K (row 3, column 5) and Q (row 4, column 4) give I and S:
>
> | Cipher pair | KQ | DV | GY | AG | QW | RX | AS | BZ | NZ |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | Rules give | IS | PY | IW | TH | MY | OW | EN | EY | SX |
>
> 4. **Join the decrypted pairs**, **remove the filler letters (X)** and split the text into words.
>
> **(ii)** Plain text: **"I SPY WITH MY OWN EYES"**.
> The rules give ISPYIWTHMYOWENEYSX, and the final **X is a filler**.
> Pairs 3, 7 and 8 come out as IW, EN and EY: in these three rectangle pairs the ciphertext lists the two letters in reverse order (encrypting WI, NE and YE gives YG, SA and ZB, not GY, AS and BZ), so they read **WI, NE, YE**.
>
> 要点：这道题的密文有三对写反了：按规则直接解出 IS PY IW TH MY OW EN EY SX；把 I SPY WITH MY OWN EYES 正向加密一遍，第 3、7、8 对应该是 YG、SA、ZB，卷上是 GY、AS、BZ，其余六对完全吻合。
> 所以 (ii) 的答案是 I SPY WITH MY OWN EYES。

出处 [[L3 古典密码与密码分析#^l3-playfair-matrix|Playfair 造矩阵]]；[[L3 古典密码与密码分析#^l3-playfair-rules|Playfair 加密规则]]；[[L3 古典密码与密码分析#^l3-playfair-dec-steps|Playfair 解密步骤]]

### 2024 Q1(b)（5 分）

> Using transposition technique with key ‘4312567’, produce the encrypted text for the given plain text: “attack postponed until two am” [5]

> [!example]- 英文考场答案
> 1. **Remove the spaces**: ATTACKPOSTPONEDUNTILTWOAM (25 letters).
> 2. The key has 7 digits, so **write the plaintext row by row under the key in 7 columns**; 25 letters leave 3 cells empty, which are **padded with the fillers X, Y, Z**:
>
> | 4 | 3 | 1 | 2 | 5 | 6 | 7 |
> | --- | --- | --- | --- | --- | --- | --- |
> | A | T | T | A | C | K | P |
> | O | S | T | P | O | N | E |
> | D | U | N | T | I | L | T |
> | W | O | A | M | X | Y | Z |
>
> 3. **Read the columns off in the order of the key digits**: the column under 1 first (TTNA), then 2 (APTM), 3 (TSUO), 4 (AODW), 5 (COIX), 6 (KNLY), 7 (PETZ).
> 4. Ciphertext: **TTNAAPTMTSUOAODWCOIXKNLYPETZ**.
>
> 要点：密钥数字说的是"这一列第几个被读出"，不是"第几列"。
> 补齐以后每一列一样长，解密时按长度切段就能排回去；不补齐也可以，后三列各少一个字母，密文是 TTNAAPTMTSUOAODWCOIKNLPET。

出处 [[L3 古典密码与密码分析#^l3-columnar-steps|列换位的加密步骤]]；[[L3 古典密码与密码分析#^l3-columnar-example|列换位加密的例子]]

### 2025 Q1(b)（5 分）

> You have received a message which was encrypted by transposition technique using the key: 3615247. Find the plain text. The encrypted message is: MIRSYTGACAINFOITITUYANMEDADONTENIRS [5]

> [!example]- 英文考场答案
> 1. The ciphertext has 35 letters and the key has 7 digits, so the grid has **7 columns and $35 / 7 = 5$ rows**.
> 2. Encryption read the columns out in key order, so **cut the ciphertext into 7 blocks of 5 letters**: 1 MIRSY, 2 TGACA, 3 INFOI, 4 TITUY, 5 ANMED, 6 ADONT, 7 ENIRS.
> 3. **Write block $k$ down the column whose key digit is $k$**:
>
> | 3 | 6 | 1 | 5 | 2 | 4 | 7 |
> | --- | --- | --- | --- | --- | --- | --- |
> | I | A | M | A | T | T | E |
> | N | D | I | N | G | I | N |
> | F | O | R | M | A | T | I |
> | O | N | S | E | C | U | R |
> | I | T | Y | D | A | Y | S |
>
> 4. **Read the grid row by row**: IAMATTENDINGINFORMATIONSECURITYDAYS.
> 5. Plain text: **"I AM ATTENDING INFORMATION SECURITY DAYS"**.
>
> 要点：解密先由密文长度 ÷ 密钥位数得到行数，再按密钥数字把每一段竖着填回对应的列。

出处 [[L3 古典密码与密码分析#^l3-columnar-decrypt|列换位的解密]]；[[L3 古典密码与密码分析#^l3-columnar-dec-example|列换位解密的例子]]

### 今年课堂练习：暴力破解、Vigenère、密钥流重用与栅栏

#### L3 Activity 1：暴力破解要多久

> What does brute force cost?
> Assume a machine that tests 1,000,000,000 = $10^9$ keys per second. One year ≈ $3.156 \times 10^7$ seconds.

| Cipher | Number of keys | Time to try them all |
| --- | --- | --- |
| Caesar cipher | 25 | |
| Monoalphabetic substitution | $26! \approx 4.03 \times 10^{26}$ | |
| DES (56-bit key) | $2^{56} \approx 7.21 \times 10^{16}$ | |
| AES (128-bit key) | $2^{128} \approx 3.40 \times 10^{38}$ | |

> Then answer this: which of these four is actually broken by brute force alone — and is there one on the list with an enormous key space that you would still not trust? Write down why.

> [!example]- 英文答案
> Time to try all keys = number of keys ÷ $10^9$ keys per second:
>
> | Cipher | Keys | Seconds | Time to try all keys | Broken by brute force? |
> | --- | --- | --- | --- | --- |
> | Caesar | 25 | $2.5 \times 10^{-8}$ | **25 nanoseconds** | **Yes, instantly** |
> | Monoalphabetic | $4.03 \times 10^{26}$ | $4.03 \times 10^{17}$ | **≈ 12.8 billion years** | **No, and yet it is broken** |
> | DES (56-bit) | $7.21 \times 10^{16}$ | $7.21 \times 10^{7}$ | **≈ 2.3 years** | **Yes** (hours, in parallel) |
> | AES (128-bit) | $3.40 \times 10^{38}$ | $3.40 \times 10^{29}$ | **≈ $1.1 \times 10^{22}$ years** | **No, not ever** |
>
> On average only **half the key space** need be tried, so every figure halves; that changes nothing about which row is which.
> Broken by brute force alone: **Caesar and DES**. DES fell in practice to dedicated hardware: **key length is a shelf life, not a property**.
> Enormous key space but still not trusted: **monoalphabetic substitution**. Its key space is ten orders of magnitude larger than DES, yet **frequency analysis** breaks it by hand, because it **preserves letter frequencies**.
> So a large key space is **necessary for security, but nowhere near sufficient**.
>
> 要点：秒换成年要除以 $3.156 \times 10^7$，例如单表代换 $4.03 \times 10^{17} \div 3.156 \times 10^{7} \approx 1.28 \times 10^{10}$ 年。
> AES-128 远在暴力破解够不着的地方，密钥每多一位，工作量就翻一倍。

出处 [[L3 古典密码与密码分析#^l3-brute-force|暴力破解]]；[[L3 古典密码与密码分析#^l3-brute-cost|全部试完要多久]]；[[L3 古典密码与密码分析#^l3-mono-keyspace|密钥空间大就安全吗（一）]]；[[L3 古典密码与密码分析#^l3-freq-steps|密钥空间大就安全吗（二）]]

#### L3 Activity 4：Vigenère 手算

> Vigenère by hand
> Key: K E Y, so the shifts are K = 10, E = 4, Y = 24, repeating.
> a=0 b=1 c=2 d=3 e=4 f=5 g=6 h=7 i=8 j=9 k=10 l=11 m=12 n=13 o=14 p=15 q=16 r=17 s=18 t=19 u=20 v=21 w=22 x=23 y=24 z=25
> (a) Encrypt: s e c u r i t y. Eight letters. Write the key above it first.
> (b) Decrypt: Q P Y C K M G. You have seen this ciphertext before — in Activity 2, part (c).
> (c) Count: keys of length 3. How many possible keys? Is that the real security level? One sentence.

> [!example]- 英文答案
> Encryption: $C = (p + k) \bmod 26$; decryption: $p = (C - k) \bmod 26$, with the key letters repeated over the text.
> **(a)** Encrypt "security" with key KEY:
>
> | Key | K | E | Y | K | E | Y | K | E |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | Shift $k$ | 10 | 4 | 24 | 10 | 4 | 24 | 10 | 4 |
> | Plain | s | e | c | u | r | i | t | y |
> | $p$ | 18 | 4 | 2 | 20 | 17 | 8 | 19 | 24 |
> | $(p + k) \bmod 26$ | 2 | 8 | 0 | 4 | 21 | 6 | 3 | 2 |
> | Cipher | C | I | A | E | V | G | D | C |
>
> Ciphertext: **CIAEVGDC** (for example s: $18 + 10 = 28$, $28 \bmod 26 = 2$ → C).
> **(b)** Decrypt "QPYCKMG" with key KEY:
>
> | Cipher | Q | P | Y | C | K | M | G |
> | --- | --- | --- | --- | --- | --- | --- | --- |
> | $C - k$ | $16 - 10$ | $15 - 4$ | $24 - 24$ | $2 - 10$ | $10 - 4$ | $12 - 24$ | $6 - 10$ |
> | $\bmod 26$ | 6 | 11 | 0 | 18 | 6 | 14 | 22 |
> | Plain | g | l | a | s | g | o | w |
>
> Plaintext: **GLASGOW**; the two g's became **two different ciphertext letters (Q and K)**, which is why no single Caesar shift produces QPYCKMG.
> **(c)** $26^3 =$ **17,576 keys**, but that is **not the security level**: 17,576 is trivial to search, and what protects Vigenère is that **the same plaintext letter maps to different ciphertext letters**, which is only as good as the key's ability to **avoid repeating in a detectable pattern**.
>
> 要点：差是负数时先加 26：C 那一位 $2 - 10 = -8$，$-8 + 26 = 18$，得 s。
> 题里说的 Activity 2 (c) 是凯撒手算那道练习：QPYCKMG 用 25 个凯撒密钥都解不出来。

出处 [[L3 古典密码与密码分析#^l3-vigenere|Vigenère 的加密与解密]]；[[L3 古典密码与密码分析#^l3-vigenere-example|Vigenère 的例子]]；[[L3 古典密码与密码分析#^l3-kasiski|关键词重复漏出周期]]

#### L3 Activity 5：一把密钥流用两次；栅栏密码

> Take-home: what key reuse costs
> The one-time pad is unbreakable only if the key is used once. This task shows what happens when it is not.
> 1. Two messages, one key. Suppose $p_1$ and $p_2$ are encrypted with the SAME keystream $k$, giving $c_1 = p_1 \oplus k$ and $c_2 = p_2 \oplus k$. Compute $c_1 \oplus c_2$ and simplify. What is the key doing in your answer?
> 2. What the attacker now has. Your result depends only on the two plaintexts. Explain in two sentences why this is catastrophic, and why it needs no computing power at all.
> 3. Name the failure. Which of the three one-time pad conditions was broken? Which of the security goals from Lecture 1 was lost?
> 4. Rail fence practice. Encrypt “information security” using a rail fence of depth 3. Then explain how an analyst could tell from the ciphertext alone that a transposition was used rather than a substitution.

> [!example]- 英文答案
> **1.**
> $$
> c_1 \oplus c_2 = (p_1 \oplus k) \oplus (p_2 \oplus k) = p_1 \oplus p_2 \oplus k \oplus k = p_1 \oplus p_2
> $$
> **The key cancels completely** ($k \oplus k = 0$): no key is left in the result.
> **2.** The attacker holds **the XOR of two plaintexts**: no key, no computing power and no cryptanalysis are needed.
> With **any guess about one message, or simply the statistics of English**, both messages can often be recovered by hand: the **two-time pad** failure.
> **3.** The condition broken is **"never reused"**; the other two were satisfied and it made no difference, because all three conditions must hold.
> The goal lost is **confidentiality**; no algorithm was broken, **the operational rule was**.
> **4.** Remove the space and write the letters down and up a zigzag over **3 rails**:
> - Rail 1: i, r, i, e, i
> - Rail 2: n, o, m, t, o, s, c, r, t
> - Rail 3: f, a, n, u, y
>
> Reading the rails in order gives the ciphertext **IRIEINOMTOSCRTFANUY**.
> **How to tell**: a transposition **changes the positions of the letters, not the letters**, so the ciphertext has **the letter frequencies of English** (many e, t, a, i, o, n) although it does not read; a substitution would change the frequency profile.
>
> 要点：第 1–3 问按 L4 开头讲评这道课后题时给的答案写；第 4 问课上没有给答案，按栅栏密码的写法自己做。
> 深度 3 的栅栏：字母依次落在第 1、2、3、2、1、2、3……行，写完再一行一行读出。

出处 [[L3 古典密码与密码分析#^l3-otp-conditions|一次一密的三个条件]]；[[L3 古典密码与密码分析#^l3-otp-reuse|一把密钥用了两次]]；[[L3 古典密码与密码分析#^l3-railfence|栅栏密码]]；[[L3 古典密码与密码分析#^l3-spot-transposition|怎样认出换位]]

## 6 分组密码的结构：代换表、非奇异变换、Feistel 的设计

考过：2023 Q2(a)（4 + 7 分）；2025 Q2(b)（8 分）；2024 Q2(c)（5 分）；2024 Q2(a)（7 分）；2025 Q2(a)（9 分）。
两道代换图的题都要求写出过程（Please show your working、step by step），2023 年 (i) 另有 4 分专问过程本身。
Feistel 两题：2024 年问全部参数与设计特征、再展开其中一个；2025 年指定轮数、F 函数、密钥编排三项，共 9 分。

### 2023 Q2(a)(i)(ii)（4 + 7 分）

> A substitution cipher for n = 4 is shown in Figure Q2.
> ![[Q 2023 Figure Q2.png|560]]
> Figure Q2: A general substitution cipher for n = 4.
> (i) Briefly explain the process by which you generated the cipher text. [4]
> (ii) Find the cipher text for a given plain text: “00000001001000110100010101100111”. Please show your working. [7]

> [!example]- 英文考场答案
> **(i) Process**
> - The plaintext is processed in **4-bit blocks**.
>   Each block enters the **4-to-16 decoder**, which **activates exactly one of its 16 output lines**: the line whose number equals the block's value (e.g. 0011 → line 3).
> - The 16 lines pass through the **fixed wiring in the middle, a permutation of the 16 lines**: each decoder output is connected to a different encoder input.
> - The **16-to-4 encoder** turns the active input line back into a **4-bit ciphertext block** (the line number in binary).
> - So every 4-bit block is replaced by a unique 4-bit block: a **reversible substitution, i.e. a lookup table with $2^4 = 16$ entries**; the wiring is the key, and there are $16!$ possible wirings.
>
> **(ii) Working**: split the 32 bits into eight 4-bit blocks and follow each one through Figure Q2.
>
> | Plaintext block | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | Decoder line | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
> | Encoder line | 14 | 4 | 13 | 1 | 2 | 15 | 11 | 8 |
> | Ciphertext block | 1110 | 0100 | 1101 | 0001 | 0010 | 1111 | 1011 | 1000 |
>
> Ciphertext: **11100100110100010010111110111000** (1110 0100 1101 0001 0010 1111 1011 1000; E4D12FB8 in hexadecimal).
>
> 要点：中间的连线就是整张代换表，每根线从上面的解码器编号读到下面的编码器编号。
> 这张图的整张表：0→14、1→4、2→13、3→1、4→2、5→15、6→11、7→8、8→3、9→10、10→6、11→12、12→5、13→9、14→0、15→7。
> 出处里讲义的接线图和代换表是另一种连法，只用来学读法，数字和这道题对不上。

出处 [[L4 分组密码与 DES#^l4-sub-steps|n = 4 代换的接线图]]；[[L4 分组密码与 DES#^l4-sub-table|读图成表]]

### 2025 Q2(b)（8 分）

> Figure Q2a demonstrates a substitution cipher for n = 4. For the given plaintext in hexadecimal number ABCDEF, find the ciphertext in hexadecimal number. Please show your working step by step. [8]
> ![[Q 2025 Figure Q2a.png|520]]
> Figure Q2a: A 4-bit substitution cipher.

> [!example]- 英文考场答案
> 1. **Split the plaintext into 4-bit blocks**: one hexadecimal digit is one block (A = 1010, B = 1011, …, F = 1111).
> 2. Each block **activates the decoder output line with the same value**: lines 10 to 15.
> 3. **Follow each line through the wiring** in Figure Q2a to the encoder input it is connected to.
> 4. The **encoder outputs that input's number as 4 bits**, which is converted back to hexadecimal.
>
> | Plaintext digit | A | B | C | D | E | F |
> | --- | --- | --- | --- | --- | --- | --- |
> | Binary | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
> | Decoder line | 10 | 11 | 12 | 13 | 14 | 15 |
> | Encoder line | 3 | 9 | 6 | 5 | 1 | 4 |
> | Ciphertext binary | 0011 | 1001 | 0110 | 0101 | 0001 | 0100 |
> | Ciphertext digit | 3 | 9 | 6 | 5 | 1 | 4 |
>
> Ciphertext = **396514** (hexadecimal).
>
> 要点：这张图的连线和 2023 年那张、讲义那张都不同，那两张表在这里都不适用；读线时最容易在交叉处跟错线。
> 这张图的整张表：0→11、1→7、2→14、3→8、4→0、5→15、6→12、7→2、8→13、9→10、10→3、11→9、12→6、13→5、14→1、15→4。

出处 [[L4 分组密码与 DES#^l4-sub-table|读图成表]]；[[L4 分组密码与 DES#^l4-sub-example|逐组查表]]

### 2024 Q2(c)（5 分）

> With the aid of an example for n=2, explain the concept of non-singular transformation in the context of block cipher. [5]

> [!example]- 英文考场答案
> - A block cipher maps an **$n$-bit plaintext block to an $n$-bit ciphertext block**.
>   For decryption to be possible the mapping must be **reversible (non-singular)**: **each plaintext block must map to a unique ciphertext block**, so the mapping is a permutation of the $2^n$ possible blocks.
> - **Example for $n = 2$**:
>
> | Plaintext | Non-singular (reversible) | Singular (irreversible) |
> | --- | --- | --- |
> | 00 | 11 | 11 |
> | 01 | 10 | 10 |
> | 10 | 00 | 01 |
> | 11 | 01 | 01 |
>
> - In the non-singular mapping **every ciphertext appears exactly once**, so decryption reads the table backwards: 11 → 00, 10 → 01, 00 → 10, 01 → 11.
> - In the singular mapping **ciphertext 01 could come from 10 or from 11**, so the receiver cannot decrypt: it is **not a cipher**.
> - For $n = 2$ there are $(2^2)! = 4! = 24$ non-singular mappings, and $(2^n)!$ in general.
>   The **ideal block cipher** uses an arbitrary non-singular mapping as its key, but one mapping takes $n \times 2^n$ bits to write down, so real ciphers only approximate it.
>
> 要点：例子是成对的：一张可逆、一张不可逆；不可逆那张里密文 01 对应两个明文，正是"非奇异"要排除的情况。

出处 [[L4 分组密码与 DES#^l4-ideal-key|理想分组密码的密钥有多大]]；[[L4 分组密码与 DES#^l4-nonsingular|非奇异变换]]

### 2024 Q2(a)（7 分）

> What are the key parameters and main design features that determines the quality of the Feistel network? Briefly discuss any one of them. [7]

> [!example]- 英文考场答案
> **Key parameters** (each one trades security against speed):
> - **Block size**: larger blocks mean greater security (more diffusion) but slower encryption; 64 bits was traditional, 128 bits is now standard.
> - **Key size**: larger keys mean greater resistance to brute force but may slow the cipher; 56 bits is no longer adequate, 128 bits is the minimum.
> - **Number of rounds**: one round gives inadequate security, more rounds give increasing security; 16 is typical.
> - **Subkey generation algorithm**: greater complexity makes cryptanalysis harder.
> - **Round function F**: greater complexity (non-linearity) gives greater resistance to cryptanalysis; F is the heart of the cipher.
>
> **Main design features**:
> - **Speed of execution** (fast software encryption/decryption): the cipher is usually embedded in applications, so it must run fast, and increasingly it must also resist side-channel leakage.
> - **Ease of analysis**: a cipher whose structure can be analysed clearly is easier to check for weaknesses, which gives confidence in its strength.
>
> **Discussion — number of rounds.** **The greater the number of rounds, the harder cryptanalysis becomes**, even with a relatively weak F.
> The criterion: choose enough rounds that **every known cryptanalytic attack** (e.g. differential cryptanalysis) **needs more effort than a brute-force key search**.
> DES uses 16 rounds because at 16 rounds differential cryptanalysis is harder than exhaustive search, while reduced-round versions are much easier to break; beyond that point **extra rounds only cost time**.
>
> 要点：题目问两类东西：参数五个，设计特征两个。
> 出处链到的讲义那张表列了六项，就是这里的五个参数，再加上第一条设计特征执行速度；第二条 ease of analysis（便于分析）是说结构清楚，弱点才查得出来，人们才敢信这个密码。
> 展开的一项选了轮数，讲轮数怎样影响安全，并配 DES 的实例。

出处 [[L4 分组密码与 DES#^l4-six-params|Feistel 的设计参数]]；[[L4 分组密码与 DES#^l4-rounds|轮数]]

### 2025 Q2(a)（9 分）

> Briefly discuss the impact of the following components on the security performance of a Feistel block cipher: Number of rounds, design of the function F and key scheduling. [9]

> [!example]- 英文考场答案
> **Number of rounds.**
> - One Feistel round gives inadequate security; **the greater the number of rounds, the more difficult cryptanalysis becomes**, even if F is relatively weak, because confusion and diffusion accumulate round by round.
> - The number of rounds is chosen so that **the best known attack** (differential or linear cryptanalysis) **needs more effort than a brute-force key search**: 16-round DES meets this, while a reduced-round version is dramatically easier to attack.
> - **Too few rounds** leave the cipher open to these attacks; **more rounds than needed only slow it down**, and the remaining weakness is then the key length.
>
> **Design of the function F.** F is the heart of a Feistel cipher and **provides the confusion**.
> - **Non-linearity**: if F were linear, the whole cipher would be a system of linear equations that could be solved directly.
> - **Strict avalanche criterion (SAC)**: changing one input bit changes each output bit with probability $1/2$.
> - **Bit independence criterion (BIC)**: output bits change independently of one another.
> - The S-boxes are chosen to **resist differential and linear cryptanalysis**.
> - F **does not need to be invertible**, because a Feistel round is undone by evaluating F forwards again, so F can be designed purely for strength.
>
> **Key scheduling.** The key schedule **derives one subkey per round from the master key**.
> - It must make it hard to **deduce the subkeys or work back to the master key**: **knowing one subkey must not reveal the master key or any other subkey**.
> - SAC and BIC should also hold **between master-key bits and subkey bits**.
> - A weak schedule produces **weak keys** (DES has four keys whose subkeys are all identical, so encrypting twice returns the plaintext) and invites **attacks through the key schedule**.
>
> 要点：9 分三项，每项都写了"起什么作用、设计不好会怎样"，各三点左右。

出处 [[L4 分组密码与 DES#^l4-rounds|轮数]]；[[L4 分组密码与 DES#^l4-f-design|F 函数的设计]]；[[L4 分组密码与 DES#^l4-keysched-design|密钥编排]]

### 今年课堂练习：混淆与扩散、Feistel 手算、改 DES

#### L4 Activity 2：六种操作各提供混淆还是扩散

> Confusion or diffusion?
> For each operation, decide whether it provides mainly CONFUSION, mainly DIFFUSION, or BOTH. One line of justification each.
> 1. XOR every bit of the block with a bit of the round key.
> 2. Permute the 64 bits of the block according to a fixed table.
> 3. Replace each 6-bit group with a 4-bit output from a fixed non-linear S-box.
> 4. Multiply the block, treated as a vector, by a fixed invertible matrix.
> 5. Add k successive plaintext letters together, modulo 26.
> 6. Derive each round key from the master key using rotations and a compression permutation.
>
> Then the harder question: a cipher built ONLY from operation 2, repeated many times — what does it fail to achieve, and which Lecture 2 cipher does it resemble?

> [!example]- 英文答案
>
> | # | Operation | Provides | Why |
> | --- | --- | --- | --- |
> | 1 | XOR block with round key | **Confusion** | It ties the ciphertext to the key, but **linearly**, so on its own it adds very little |
> | 2 | Fixed bit permutation | **Diffusion** | Bits are relocated, spreading influence across the block; no bit is combined with any other, so **no confusion at all** |
> | 3 | Non-linear S-box | **Confusion** | The defining confusion element; **non-linearity is essential**, since a linear S-box could be inverted by algebra |
> | 4 | Multiply by a matrix | **Diffusion** | Each output element becomes **a combination of many input elements**; this is what AES MixColumns does |
> | 5 | Sum k letters mod 26 | **Diffusion** | Shannon's own example: each output depends on k inputs, so the output distribution flattens |
> | 6 | Key schedule with rotations | **Confusion** | It **complicates the relationship between the master key** and what each round actually uses |
>
> The harder question: permutation alone gives **a transposition cipher**. A composition of permutations is just another permutation, however many times it is repeated.
> It **has diffusion and no confusion**: letter frequencies are **preserved perfectly**, and **the key never enters the calculation**.
> This is why every real block cipher **alternates substitution with permutation**: neither alone is a cipher.
>
> 要点：混淆（confusion）把密钥和密文之间的关系弄复杂，扩散（diffusion）把一位明文的影响摊到许多位密文上，判每一行就问这一步做的是哪件事。
> 题里的 Lecture 2 是本课讲义的 L3（古典密码）。

出处 [[L4 分组密码与 DES#^l4-conf-diff|混淆与扩散]]；[[L4 分组密码与 DES#^l4-ops|六种操作]]；[[L3 古典密码与密码分析#^l3-spot-transposition|从密文看出是哪类密码]]

#### L4 Activity 3：玩具 Feistel，手算两轮再撤销一轮

> Run a Feistel round by hand
> A toy Feistel cipher. Block = 8 bits, split into two 4-bit halves.
> $F(R, K) = (R \oplus K)$ rotated LEFT by one bit, within 4 bits; e.g. rotate left of 1011 is 0111.
> $LE_i = RE_{i-1}$, $RE_i = LE_{i-1} \oplus F(RE_{i-1}, K_i)$.
> Plaintext 1011 0110, so $L_0 = 1011$, $R_0 = 0110$. Round keys $K_1 = 1101$, $K_2 = 0011$.
> (a) Compute round 1. Give $L_1$ and $R_1$. Show $F(R_0, K_1)$ as a separate step.
> (b) Compute round 2. Give $L_2$ and $R_2$. This is the ciphertext, before any final swap.
> (c) Now undo round 2: from $L_2$, $R_2$ and $K_2$, recover $L_1$ and $R_1$. You may only use the same F. You may not invert it.
> Part (c) is the important one. It shows why F never needs to be reversible.

> [!example]- 英文答案
> **(a) Round 1**, $K_1 = 1101$:
> - $R_0 \oplus K_1 = 0110 \oplus 1101 = 1011$; rotate left: **$F = 0111$**.
> - **$L_1 = R_0 = 0110$**; **$R_1 = L_0 \oplus F = 1011 \oplus 0111 = 1100$**.
>
> **(b) Round 2**, $K_2 = 0011$:
> - $R_1 \oplus K_2 = 1100 \oplus 0011 = 1111$; rotate left: $F = 1111$.
> - **$L_2 = R_1 = 1100$**; **$R_2 = L_1 \oplus F = 0110 \oplus 1111 = 1001$**.
> - Ciphertext after two rounds: **1100 1001**.
>
> **(c) Undo round 2**:
> - **$R_1 = L_2 = 1100$**: round 2 hands $R_1$ over for free.
> - $F(R_1, K_2) = 1111$, **recomputed forwards, not inverted**.
> - **$L_1 = R_2 \oplus F = 1001 \oplus 1111 = 0110$**, which matches (a).
>
> **F never has to be reversible**: XOR is its own inverse, so the round undoes itself, and designers can make F as **non-linear and irreversible** as they like.
>
> 要点：撤销一轮靠两点：$L_2$ 就是 $R_1$，可以照原样正向重算 F；同一个值异或两次等于没有异或。

出处 [[L4 分组密码与 DES#^l4-feistel-eq|一轮的式子]]；[[L4 分组密码与 DES#^l4-feistel-toy|手算两轮]]；[[L4 分组密码与 DES#^l4-feistel-undo|撤销一轮]]

#### L4 Activity 4：对 DES 的四项修改与双重 DES

> Four proposed changes to DES
> A colleague proposes four modifications to DES. For each: does it meaningfully increase security? One sentence of justification.
> (A) Increase the number of rounds from 16 to 32. Costs twice the time. What does it buy?
> (B) Increase the key from 56 bits to 128 bits. Same algorithm, longer key.
> (C) Redesign F so that it is a reversible function. “Surely a reversible F is cleaner.”
> (D) Remove the initial permutation IP and its inverse. They are fixed, public, and key-independent.
>
> Then the group question: a fifth proposal is to encrypt twice with two different 56-bit keys. That looks like 112 bits of security. Is it? Discuss before you answer — the intuitive answer is wrong.

> [!example]- 英文答案
>
> | Proposal | Verdict | Why |
> | --- | --- | --- |
> | (A) 16 → 32 rounds | **Little gain** | Sixteen rounds already give **full avalanche** and resist known cryptanalysis; more rounds double the cost and **do nothing about the real weakness, the key** |
> | (B) 56 → 128-bit key | **Yes, the real fix** | The only proposal that addresses **what actually broke DES**: brute force goes from feasible to impossible |
> | (C) Make F reversible | **No benefit** | **F never needs an inverse**, since a Feistel round is undone by recomputing F forwards; requiring one only constrains the designer and may weaken F |
> | (D) Remove IP and $\text{IP}^{-1}$ | **No effect at all** | IP is **fixed, public and key-independent**, so it has no cryptographic significance |
>
> Double DES **does not give 112 bits of security**. It computes $C = E(K_2, E(K_1, P))$.
> **Meet-in-the-middle attack**: given one known plaintext–ciphertext pair, **encrypt P under all $2^{56}$ values of $K_1$ and store the results**; then **decrypt C under all $2^{56}$ values of $K_2$ and look for a match**; a match reveals both keys.
> The work is **about $2^{57}$ operations, not $2^{112}$**: double the effort of breaking single DES, not the square of it.
> This is why **3DES uses three encryptions**.
>
> 要点：中间相遇找到的候选密钥对，要再拿另一组明文、密文核对一次，排除碰巧对上的。

出处 [[L4 分组密码与 DES#^l4-four-changes|四项修改值不值]]；[[L4 分组密码与 DES#^l4-mitm|双重 DES]]；[[L4 分组密码与 DES#^l4-rounds|轮数]]

## 7 AES 的步骤与雪崩效应

考过：模拟卷 Q2(a)（4 分）、Q2(c)（7 分）；2023 Q2(b)、模拟卷 Q2(b)（各 4 分）。
模拟卷的官方答案：AddRoundKey 一题两句（运算是什么、按列怎样看）；ShiftRows 一题是四行各怎样移，加上移位后的矩阵；雪崩效应一题只有定义。
2023 年的雪崩题另问一句没有雪崩的风险。

### 模拟卷 Q2(a)（4 分）

> Explain the AddRoundKey transformation function for AES method. [4]

> [!example]- 英文考场答案
> - In AddRoundKey the 128 bits of the State are **bitwise XORed with the 128 bits of the round key**, byte by byte.
> - It can also be viewed **column-wise**: each 4-byte column of the State is XORed with **one 4-byte word of the round key** (round 1 uses the words $w_4$ to $w_7$).
> - It is the **only stage that uses the key**; SubBytes, ShiftRows and MixColumns are fixed and public.
>   It is applied **once before round 1 and at the end of every round**: 11 times in AES-128, using all 44 words of the expanded key.
> - It is **its own inverse** (XOR with the same round key undoes it).
>   On its own it would be a **Vernam cipher with a repeating key**; its strength comes from being **interleaved with the other three stages**.
>
> 要点：官方答案只写了逐位异或、按列看这两点；另两点说明 AddRoundKey 在哪里用、为什么单独用不安全。

出处 [[L5 AES#^l5-ark-def|AddRoundKey 做什么]]；[[L5 AES#^l5-ark|AddRoundKey 的性质]]；[[L5 AES#^l5-structure|AES-128 的整体结构]]

### 模拟卷 Q2(c)（7 分）

> Explain the process of **ShiftRows** and perform the **ShiftRows** operation on the following state matrix. [7]
> ![[Q 模拟卷 ShiftRows 状态矩阵.png|300]]

> [!example]- 英文考场答案
> **Process.** ShiftRows is a **permutation of the bytes within each row**: byte values do not change, only their positions.
> - Row 0: **not shifted**.
> - Row 1: **1-byte circular left shift**.
> - Row 2: **2-byte circular left shift**.
> - Row 3: **3-byte circular left shift**.
>
> Bytes pushed off the left re-enter on the right; for example row 1, EC 6E 4C 90, becomes 6E 4C 90 EC.
> **Why it is needed**: MixColumns mixes bytes only within a column, so ShiftRows **moves bytes between columns**; together they give **full diffusion after two rounds**.
> Without ShiftRows, AES would be four independent 32-bit ciphers.
> (InvShiftRows shifts to the right.)
>
> | Row (shift) | Column 0 | Column 1 | Column 2 | Column 3 |
> | --- | --- | --- | --- | --- |
> | Row 0 (none) | 87 | F2 | 4D | 97 |
> | Row 1 (left 1) | 6E | 4C | 90 | EC |
> | Row 2 (left 2) | 46 | E7 | 4A | C3 |
> | Row 3 (left 3) | A6 | 8C | D8 | 95 |
>
> 要点：方向是左移，第 0 行不动；左移 3 位等于右移 1 位。
> 原卷把这一问误印成第二个 (b)。

出处 [[L5 AES#^l5-state-rule|状态矩阵]]；[[L5 AES#^l5-shiftrows-rule|ShiftRows 怎么移]]；[[L5 AES#^l5-shiftrows-why|ShiftRows 的作用]]

### 雪崩效应（2023 Q2(b)、模拟卷 Q2(b)；各 4 分）

> What is the avalanche effect in Advanced Encryption Standard (AES)? Briefly discuss the risk of not having this effect in the AES design. [4]

上面是 2023 卷的原题；模拟卷 Q2(b) 只问定义：
> What is avalanche effect of an encryption algorithm? [4]

> [!example]- 英文考场答案
> **Definition (both papers).** The avalanche effect is a desirable property of any encryption algorithm: a **small change** in either the plaintext or the key should produce a **significant change in the ciphertext**.
> In particular, changing **one bit** of the plaintext or of the key should change **about half of the ciphertext bits** (about 64 of the 128 bits in AES), so the two ciphertexts look like unrelated random strings.
> It is the **measurable result of diffusion and confusion**.
> **In AES (2023).** A changed byte affects its whole column after **MixColumns**, and **ShiftRows** then spreads those bytes over four columns, so **after two rounds every output byte depends on every input byte**; ten rounds give a large margin.
> **Risk without it (2023).** **Similar plaintexts (or keys) would give similar ciphertexts**, so the ciphertext would leak the structure of the plaintext.
> An attacker could **encrypt guesses, compare and steer towards the answer**: exhaustive search becomes a **guided search**, and plaintext or key bits could be recovered a few at a time **without trying every key**.
> Avalanche is what leaves **brute force as the only option**.
>
> 要点：模拟卷只问定义，对应 Definition 那三句；2023 年另问的两部分对应 In AES、Risk without it 两段。

出处 [[L4 分组密码与 DES#^l4-avalanche|雪崩效应]]；[[L5 AES#^l5-diffusion|两轮扩散]]；[[L5 AES#^l5-avalanche-risk|缺了雪崩会怎样]]

### Tutorial 1 Case 8

> UseCase 8: Comparing The Shiftrows, Mixcolumns, And Addroundkey Transformations In AES Encryption
> You are designing an efficient implementation of the AES encryption algorithm for a new secure file storage system. As part of the AES round function, you need to evaluate three transformations:
> - ShiftRows
> - MixColumns
> - AddRoundKey
>
> You must analyze each transformation based on criteria such as:
> - Security level
> - Implementation complexity
> - Performance impact
> - Memory requirements

> [!example]- 英文答案
> **Premise.** Every AES round applies **all four transformations**, SubBytes, ShiftRows, MixColumns and AddRoundKey (the last round omits MixColumns), so **none of them can be chosen or dropped**; the list also leaves out **SubBytes, the only non-linear step**.
> Each transformation is therefore judged by **what it contributes and what it costs**:
>
> | Transformation | Security contribution | Implementation complexity | Performance impact | Memory |
> | --- | --- | --- | --- | --- |
> | ShiftRows | **Moves bytes between columns** (diffusion across columns); alone it is a public permutation with no security, but without it AES splits into **four independent 32-bit ciphers** | Very low: fixed byte moves | Negligible | None |
> | MixColumns | **Diffusion within a column**: one changed byte changes all four; with ShiftRows, **full diffusion after two rounds**; key-free and linear | Medium: multiplication in $\mathrm{GF}(2^8)$, done with shifts and XORs | The **most costly** step in software | None, or merged with the S-box into **four lookup tables of 1 KB** |
> | AddRoundKey | **The only step that uses the key**; alone it is a Vernam cipher with a repeated key | Very low: XOR | Negligible: one 128-bit XOR per round | Round keys: $11 \times 16 = 176$ bytes for AES-128 |
> | SubBytes (not listed) | **The only non-linear step** (confusion); without it AES is linear and **one known plaintext–ciphertext pair breaks it** | Low as a table lookup, but **hard to make constant-time** | Fast | A 256-byte S-box |
>
> **Security comes from the combination**: anyone can undo the three key-free steps, and AddRoundKey alone falls to one known pair; **interleaving them over 10 rounds** is what makes AES secure.
> **Priorities for a file storage system**: 1 **security** (all four steps exactly as specified, none removed for speed); 2 **performance** (large files); 3 **implementation complexity** (complex code risks **side-channel leaks**); 4 **memory** (a few kilobytes is no constraint).
> **Implementation choice**: use the processor's **AES instructions (AES-NI)**, which run each round in hardware, **fast and in constant time**; table-based software can leak the key through **cache timing**.
> Encrypt files in an **authenticated mode** (GCM), or whole disks in a sector mode (XTS).
>
> 要点：AES 每一轮四步都要做，示范从三步里"选出" MixColumns，这个前提不成立；答案先指出这一点、补上漏掉的 SubBytes，再按四个标准逐步评价每一步贡献什么、花多少。
> 示范解答的错：说 ShiftRows"安全等级高"不对，单独的 ShiftRows 只是公开的重排，谁都能倒回去，只有和 MixColumns 配合才起扩散的作用；把整个密码的安全归给 MixColumns 也不对，MixColumns 不带密钥，攻击者可以自己倒回去，安全来自四步交替、叠满 10 轮；结尾排的优先级（安全、实现简单、性能）和前面列的（安全、性能、实现复杂度、内存）对不上。

出处 [[L5 AES#^l5-four-steps|一轮的四步]]；[[L5 AES#^l5-remove-step|四步缺一步会怎样]]；[[L5 AES#^l5-shiftrows-why|ShiftRows 的作用]]；[[L5 AES#^l5-impl|AES 的实现]]

### 今年课堂练习：状态矩阵、MixColumns 手算、关于 AES 的四个说法

#### L5 Activity 1：排出状态矩阵，数轮数和字数

> Build the state
> Plaintext block, 16 bytes in hexadecimal, in order: 32 43 F6 A8 88 5A 30 8D 31 31 98 A2 E0 37 07 34
> Cipher key, 16 bytes: 2B 7E 15 16 28 AE D2 A6 AB F7 15 88 09 CF 4F 3C
> (a) Draw the 4 × 4 state matrix for the plaintext block. Remember: column-major. First four bytes go down the first column.
> (b) Draw the 4 × 4 matrix for the cipher key. Same layout. Its four columns are the words $w_0$ to $w_3$.
> (c) For AES-128: how many rounds, how many round keys, and how many 4-byte words in the expanded key? One round key is used before the first round, and one after each round.
> (d) Repeat (c) for AES-256. Fourteen rounds. Work out the rest.

> [!example]- 英文答案
> **(a)** Plaintext state, filled **column by column** (the first four bytes go down column 0):
>
> | | Col 0 | Col 1 | Col 2 | Col 3 |
> | --- | --- | --- | --- | --- |
> | Row 0 | 32 | 88 | 31 | E0 |
> | Row 1 | 43 | 5A | 31 | 37 |
> | Row 2 | F6 | 30 | 98 | 07 |
> | Row 3 | A8 | 8D | A2 | 34 |
>
> **(b)** Key state; its columns are the words $w_0$ to $w_3$:
>
> | | $w_0$ | $w_1$ | $w_2$ | $w_3$ |
> | --- | --- | --- | --- | --- |
> | Row 0 | 2B | 28 | AB | 09 |
> | Row 1 | 7E | AE | F7 | CF |
> | Row 2 | 15 | D2 | 15 | 4F |
> | Row 3 | 16 | A6 | 88 | 3C |
>
> **(c), (d)**
>
> | | Rounds | Round keys | Words |
> | --- | --- | --- | --- |
> | AES-128 | **10** | **11** | **44** |
> | AES-256 | **14** | **15** | **60** |
>
> $\text{words} = 4 \times (\text{rounds} + 1)$: one round key is added **before round 1** and one **after each round**, and each round key is **4 words**.
> **Check**: the top row of the plaintext state is **32 88 31 E0** (the 1st, 5th, 9th and 13th bytes); a top row of 32 43 F6 A8 means the rows were filled instead of the columns.
>
> 要点：这组明文和密钥是 AES 标准（FIPS 197）附录 B 的例子，后面的 SubBytes、ShiftRows、MixColumns 都接着这两个矩阵算。

出处 [[L5 AES#^l5-state-rule|按列填]]；[[L5 AES#^l5-params|三种密钥长度的参数]]；[[L5 AES#^l5-structure|一次加密的全貌]]

#### L5 Activity 3：手算一列 MixColumns

> One MixColumns column
> Take column 0 of your ShiftRows output from Activity 2: $s_0 = \text{D4}$, $s_1 = \text{BF}$, $s_2 = \text{5D}$, $s_3 = \text{30}$.
> $s'_0 = 2 \cdot s_0 \oplus 3 \cdot s_1 \oplus s_2 \oplus s_3$
> $s'_1 = s_0 \oplus 2 \cdot s_1 \oplus 3 \cdot s_2 \oplus s_3$
> $s'_2 = s_0 \oplus s_1 \oplus 2 \cdot s_2 \oplus 3 \cdot s_3$
> $s'_3 = 3 \cdot s_0 \oplus s_1 \oplus s_2 \oplus 2 \cdot s_3$
> Every product you need — already computed:

| byte | 2 · byte | 3 · byte |
| --- | --- | --- |
| D4 | B3 | 67 |
| BF | 65 | DA |
| 5D | BA | E7 |
| 30 | 60 | 50 |

> (a) Compute $s'_0 = 2 \cdot \text{D4} \oplus 3 \cdot \text{BF} \oplus \text{5D} \oplus \text{30}$. Four bytes XOR-ed together. Work in binary if it helps.
> (b) Compute the remaining three: $s'_1$, $s'_2$, $s'_3$. Same method, different coefficients. Watch which byte gets doubled.
> (c) Change $s_0$ from D4 to D5 and recompute $s'_0$ only. How many of the four output bytes would change in total? You do not have to compute them all — reason from the equations.

> [!example]- 英文答案
> **(a), (b)** Replace each product by its value from the table, then XOR the four bytes bit by bit (e.g. $\text{B3} \oplus \text{DA} = 1011\,0011 \oplus 1101\,1010 = 0110\,1001 = \text{69}$):
>
> | Output | Expression | Bytes to XOR | Result |
> | --- | --- | --- | --- |
> | $s'_0$ | $2 \cdot \text{D4} \oplus 3 \cdot \text{BF} \oplus \text{5D} \oplus \text{30}$ | $\text{B3} \oplus \text{DA} \oplus \text{5D} \oplus \text{30}$ | **04** |
> | $s'_1$ | $\text{D4} \oplus 2 \cdot \text{BF} \oplus 3 \cdot \text{5D} \oplus \text{30}$ | $\text{D4} \oplus \text{65} \oplus \text{E7} \oplus \text{30}$ | **66** |
> | $s'_2$ | $\text{D4} \oplus \text{BF} \oplus 2 \cdot \text{5D} \oplus 3 \cdot \text{30}$ | $\text{D4} \oplus \text{BF} \oplus \text{BA} \oplus \text{50}$ | **81** |
> | $s'_3$ | $3 \cdot \text{D4} \oplus \text{BF} \oplus \text{5D} \oplus 2 \cdot \text{30}$ | $\text{67} \oplus \text{BF} \oplus \text{5D} \oplus \text{60}$ | **E5** |
>
> The new column is **04 66 81 E5**.
> **(c) All four output bytes change.** **$s_0$ appears in every one of the four equations**, so altering a single input byte alters every output byte of that column: **one byte changed becomes four**.
> For example $2 \cdot \text{D5} = \text{B1}$, so $s'_0 = \text{B1} \oplus \text{DA} \oplus \text{5D} \oplus \text{30} = \text{06}$ instead of 04.
> ShiftRows then scatters those four bytes over four columns, and the next MixColumns mixes each into four more: **1 → 4 → 16 bytes**, so after two rounds every output byte depends on every input byte: the **avalanche effect**.
>
> 要点：$2 \cdot \text{D5}$：D5 左移一位时最高位溢出，要再异或 1B，得 B1；课上的答案只说四个字节全变，没有写出 06 这个数。
> 四个输出全变的理由不靠算：每个式子里都有 $s_0$，乘的系数 1、2、3 都不会把一个非零的改动变成 0。

出处 [[L5 AES#^l5-mixcolumns|一列乘一个固定矩阵]]；[[L5 AES#^l5-mc-steps|手算一列]]；[[L5 AES#^l5-mc-onebyte|改一个输入字节]]；[[L5 AES#^l5-diffusion|两轮扩散]]

#### L5 Activity 4：关于 AES 的四个说法

> Four claims about AES
> A colleague makes four claims. For each: true or false, and one sentence of justification.
> (A) “The final round omits MixColumns, so an attacker effectively gets a free round. That is a weakness.”
> (B) “AES-256 is twice as secure as AES-128, because the key is twice as long.”
> (C) “The S-box is a fixed public table, so an attacker can simply invert SubBytes and undo the encryption.”
> (D) “ShiftRows just moves bytes around without changing them, so removing it would only weaken AES slightly.”
>
> Then, as a group: AES-128 uses ten rounds and AES-256 uses fourteen. A longer key means more brute-force work, so why does it also need more rounds? Discuss before answering.

> [!example]- 英文答案
>
> | Claim | Verdict | Why |
> | --- | --- | --- |
> | (A) | **False** | MixColumns is **fixed, public and key-independent**; at the end of the cipher an attacker holding the ciphertext could simply undo it, so it **adds no security there**; removing it costs nothing and makes the inverse cipher tidier |
> | (B) | **False** | The key space goes from $2^{128}$ to $2^{256}$: **not twice as large but $2^{128}$ times larger**; both are far beyond brute force, so the choice is driven by **policy and longevity** |
> | (C) | **True, and useless** | Anyone can invert SubBytes (and ShiftRows and MixColumns), but **nobody can get past AddRoundKey without the key**; the keyless stages were never meant to provide secrecy |
> | (D) | **False, badly** | **MixColumns only mixes within a column**; without ShiftRows the four columns never interact, so AES becomes **four independent 32-bit ciphers**: a catastrophic weakening |
>
> **Why a longer key needs more rounds**: the round count is set by **resistance to cryptanalysis**, not by brute force: choose enough rounds that **the best known attack is worse than exhaustive search**.
> A longer key means a **longer key schedule**, which gives an attacker **more related key material**, and it **raises the bar** that cryptanalysis must beat; the extra rounds are a **safety margin against attacks on the key schedule**.
>
> 要点：C 说的是事实，可推不出"能解密"：攻击者能倒回去的只是不带密钥的 SubBytes、ShiftRows、MixColumns 三步。

出处 [[L5 AES#^l5-last-round|最后一轮的 MixColumns]]；[[L5 AES#^l5-interleave|四步缺一步会怎样]]；[[L5 AES#^l5-shiftrows-why|ShiftRows 的作用]]

## 8 分组密码的工作模式

考过：往年卷没有考过这类题。
今年 L6 有三道课堂练习：手算 ECB 与 CBC、按场景选模式、不用密钥改 CTR 的密文；课上的答案里，手算题写出每一块的结果，选模式的题每个系统写一个模式和一条决定性的理由。

### 今年课堂练习：ECB 与 CBC、选模式、改 CTR 的密文

#### L6 Activity 1：ECB 与 CBC 手算

> ECB against CBC, by hand
> A deliberately trivial toy cipher, so the arithmetic is easy: $E(x) = x \oplus K$, $K = 0011$.
> $P_1 = 1010$, $P_2 = 0110$, $P_3 = 1010$, $P_4 = 1100$. For CBC use IV = 0101. Note that $P_1$ and $P_3$ are the same block.
> (a) Encrypt all four blocks in ECB mode. $C_i = E(P_i)$. Four independent XORs.
> (b) Encrypt all four blocks in CBC mode. $C_i = E(P_i \oplus C_{i-1})$, and $C_0 = \text{IV}$. Work left to right.
> (c) Compare $C_1$ and $C_3$ in each mode. What does an eavesdropper learn from the ECB ciphertext that they do not learn from the CBC one? One sentence.

> [!example]- 英文答案
> **(a) ECB**, $C_i = P_i \oplus 0011$:
> - $C_1 = 1010 \oplus 0011 = 1001$
> - $C_2 = 0110 \oplus 0011 = 0101$
> - $C_3 = 1010 \oplus 0011 = 1001$
> - $C_4 = 1100 \oplus 0011 = 1111$
>
> **(b) CBC**, $C_0 = \text{IV} = 0101$:
> - $C_1 = E(1010 \oplus 0101) = E(1111) = 1100$
> - $C_2 = E(0110 \oplus 1100) = E(1010) = 1001$
> - $C_3 = E(1010 \oplus 1001) = E(0011) = 0000$
> - $C_4 = E(1100 \oplus 0000) = E(1100) = 1111$
>
> **(c)** In ECB **$C_1 = C_3 = 1001$**: the repetition in the plaintext is copied straight into the ciphertext; in CBC $C_1 = 1100$ and $C_3 = 0000$.
> From ECB the eavesdropper learns **that plaintext blocks 1 and 3 are identical, without decrypting anything**; CBC hides this because each block is first XORed with the previous ciphertext block.
> The cipher is identical in both: **the mode, not the cipher, decides what leaks**, and the same holds with AES.
>
> 要点：ECB 在同一把密钥下，同样的明文块总得同样的密文块；一整张图片、一整列数据里的结构就这样漏出来。

出处 [[L6 对称密码的安全使用#^l6-ecb-leak|ECB 泄露什么]]；[[L6 对称密码的安全使用#^l6-cbc-formula|CBC 的式子]]；[[L6 对称密码的安全使用#^l6-ecb-cbc-trace|ECB 与 CBC 的手算]]

#### L6 Activity 2：四个系统各选哪种模式

> Choose the mode
> Four systems. For each: which mode would you choose, and what is the single most important reason? One sentence each.
> (A) A 20 TB storage array. Any 4 KB sector must be readable and writable on its own, without touching the rest of the disk.
> (B) A TLS connection carrying banking instructions over the public internet.
> (C) A database column holding two-letter country codes for eight million customer records.
> (D) A firmware image broadcast to ten thousand devices. Devices must refuse to install it if it has been altered in transit.
>
> Then, as a group: which of the four would be MOST damaged by using ECB, and why? Rank them and be ready to defend the ranking.

> [!example]- 英文答案
>
> | System | Choose | The deciding reason |
> | --- | --- | --- |
> | (A) 20 TB array, per-sector access | **CTR-based** (in practice XTS) | **Random access** is a hard requirement: one sector must be decrypted and rewritten without the others, which CBC cannot do for writes |
> | (B) TLS carrying banking instructions | **GCM** | An active attacker can modify traffic, so the connection must **detect tampering**, which only an **authenticated mode** provides |
> | (C) Column of country codes | **GCM, unique nonce per row** | The value space is **tiny, about 200 codes**: any deterministic encryption lets an attacker match ciphertexts and rebuild the mapping by frequency, so encryption must be **randomised per row** |
> | (D) Firmware broadcast to devices | **GCM, or sign it** | The requirement is **integrity, not confidentiality**: devices must reject altered images, and the firmware may not even need to be secret |
>
> Most damaged by ECB: **(C)**. With about 200 possible plaintexts and eight million rows, an attacker sees **about 200 distinct ciphertexts**; sorting them by frequency and matching against population figures **decrypts the column without attacking AES**: frequency analysis applied to a modern database.
> The other three, ranked by what ECB itself gives away (equal plaintext blocks give equal ciphertext blocks): **(A)** next, since a disk holds many identical blocks (empty sectors, file headers); then **(B)**, whose instructions repeat fixed fields; **(D) last**, because the firmware need not be secret, and the protection it really needs, tamper detection, is missing from every unauthenticated mode, not only ECB.
>
> 要点：每一行的理由都是场景里卡住的那一条要求：A 是随机访问，B 和 D 是完整性，C 是明文的取值太少。
> 课上的答案只排出了受害最重的 C；A、B、D 的先后是按 ECB 本身多漏的东西排的，课上没有给。

出处 [[L6 对称密码的安全使用#^l6-modes-table|四种模式对照]]；[[L6 对称密码的安全使用#^l6-choose-mode|按场景选模式]]；[[L6 对称密码的安全使用#^l6-ecb-leak|ECB 泄露什么]]

#### L6 Activity 4：不用密钥改 CTR 的密文

> Change the message without the key
> A payment instruction is sent in CTR mode. Ciphertext = plaintext ⊕ keystream, byte by byte.

| plaintext | P | A | Y | (space) | B | O | B | (space) | 0 | 1 | 0 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ASCII | 50 | 41 | 59 | 20 | 42 | 4F | 42 | 20 | 30 | 31 | 30 | 30 |
| ciphertext | CC | 6F | 28 | 84 | 49 | 9C | 1A | 46 | A7 | 2E | 7A | D2 |

> You are the attacker. You can see and modify the ciphertext. You do NOT have the key or the keystream.
> (a) You want the amount to read 9100 instead of 0100. Which single ciphertext byte must you change? Count along. ASCII '0' = 30, '9' = 39.
> (b) Compute the XOR mask that turns '0' into '9', then apply it to that ciphertext byte. mask = old plaintext byte ⊕ desired plaintext byte.
> (c) Explain in one sentence why this works without knowing the keystream. Write out C ⊕ mask and simplify.

> [!example]- 英文答案
> **(a)** "PAY BOB " is eight characters, so the '0' of the amount is **byte 8** (counting from 0): the **ciphertext byte A7**.
> **(b)** $\text{mask} = \text{30} \oplus \text{39} = \text{09}$; new ciphertext byte $= \text{A7} \oplus \text{09} =$ **AE**.
> Changing that one byte from A7 to AE makes the receiver decrypt **PAY BOB 9100**; nothing else in the message is touched.
> **(c)**
> $$
> C' = C \oplus \text{mask} = (P \oplus ks) \oplus (P \oplus P') = P' \oplus ks
> $$
> **The keystream passes through untouched**, so the receiver decrypts to exactly the plaintext the attacker chose, and the attacker **never learns the keystream or the key**.
> It works because **XOR is linear**: any change to the ciphertext maps to a change the attacker can predict exactly in the plaintext; the fix is a **message authentication code (MAC)**, not a better cipher.
>
> 要点：$ks$ 是密钥流（keystream）；从 0 数起是第 8 个字节，从 1 数起是第 9 个，说的都是 A7 这一个字节。

出处 [[L6 对称密码的安全使用#^l6-tamper-ctr|CTR 的密文可以定点翻位]]；[[L6 对称密码的安全使用#^l6-ctr-flip|改金额的手算]]；[[L6 对称密码的安全使用#^l6-mac|消息认证码]]

## 9 伪随机数与随机性

考过：2024 Q2(b)（3 + 3 + 4 + 3 分）。
13 分里 6 分是两组手算，4 分是求周期并比较，3 分是怎样延长周期。

### 2024 Q2(b)(i)–(iv)（3 + 3 + 4 + 3 分）

> A linear congruential generator (LCG) is widely used random number generator, which is presented by the following equation, $X_{n+1} = (aX_n + c) \bmod m$, where symbols have the following meaning: [13]

| | | |
| --- | --- | --- |
| $m$ | the modulus | $m > 0$ |
| $a$ | the multiplier | $0 < a < m$ |
| $c$ | the increment | $0 \le c < m$ |
| $X_0$ | the starting value, or seed | $0 \le X_0 < m$ |

> (i) Find the first 9 random numbers for the values: a = 3, c = 0, m = 32, and $X_0$ = 1. [3]
> (ii) Repeat the above for a=5, while other values remain the same. [3]
> (iii) Find the periodicity in both the cases and compare their periodicities. [4]
> (iv) How can the periodicity of a LCG be improved? [3]

> [!example]- 英文考场答案
> **(i)** $a = 3$, $c = 0$, $m = 32$, $X_0 = 1$, so $X_{n+1} = 3X_n \bmod 32$:
> $X_1 = 3$, $X_2 = 9$, $X_3 = 27$, $X_4 = 81 \bmod 32 = 17$, $X_5 = 51 \bmod 32 = 19$, $X_6 = 57 \bmod 32 = 25$, $X_7 = 75 \bmod 32 = 11$, $X_8 = 33 \bmod 32 = 1$, $X_9 = 3$.
> First 9 numbers: **3, 9, 27, 17, 19, 25, 11, 1, 3**.
> **(ii)** $a = 5$, so $X_{n+1} = 5X_n \bmod 32$:
> $X_1 = 5$, $X_2 = 25$, $X_3 = 125 \bmod 32 = 29$, $X_4 = 145 \bmod 32 = 17$, $X_5 = 85 \bmod 32 = 21$, $X_6 = 105 \bmod 32 = 9$, $X_7 = 45 \bmod 32 = 13$, $X_8 = 65 \bmod 32 = 1$, $X_9 = 5$.
> First 9 numbers: **5, 25, 29, 17, 21, 9, 13, 1, 5**.
> **(iii) Periodicity.** In both cases **$X_8 = 1 = X_0$**, so from $X_9$ on the sequence repeats itself.
> The period is **8 for $a = 3$ and 8 for $a = 5$**: the two periods are **equal** (a longer period is better, because the sequence takes longer to repeat).
> Both sequences use **only 8 of the 32 possible values** (a quarter of $m$), far from the full period of 32; with $c = 0$ and $m = 32$ no multiplier gives a period longer than 8.
> **(iv) Improving the period.**
> - **Use a large modulus $m$**: the period can never exceed $m$, so $m$ is chosen close to the largest integer the computer handles (e.g. near $2^{31}$).
> - **Use a non-zero increment $c$ that meets the full-period conditions**: $c$ and $m$ share no common factor; $a - 1$ is divisible by every prime factor of $m$; $a - 1$ is divisible by 4 if $m$ is.
>   The period is then the full $m$: e.g. **$m = 32$, $a = 5$, $c = 1$ gives period 32**.
> - **If $c = 0$, make $m$ prime and choose $a$ as a primitive root of $m$**: the period is then $m - 1$ (only 0 is missing), e.g. **$m = 2^{31} - 1$ with $a = 7^5 = 16807$**.
>
> A long period alone does not make an LCG safe for keys: a few consecutive outputs reveal $a$, $c$ and $m$, so the whole sequence is predictable.
>
> 要点：题面说 $X_0$ 是种子（the starting value, or seed），生成出来的随机数从 $X_1$ 起，所以 9 个数取 $X_1$ 到 $X_9$；若把 $X_0$ 也算进去，9 个数是 1, 3, 9, 27, 17, 19, 25, 11, 1，周期不变。
> 比较周期的结论是"一样长"。

出处 [[L6 对称密码的安全使用#^l6-lcg-steps|LCG 的算法步骤]]；[[L6 对称密码的安全使用#^l6-lcg-period|周期]]；[[L6 对称密码的安全使用#^l6-lcg-c0-max|c = 0 时周期的上限]]；[[L6 对称密码的安全使用#^l6-lcg-improve|怎样让周期变长]]

### Tutorial 1 Case 6

> Use case 6: Comparing Linear Congruential Generators (Lcgs) And Blum Blum Shub (BBS) Generators For Random Bit Generation:
> You are designing a new secure messaging application that requires cryptographically strong random number generation. You are evaluating two options:
> 1. Linear Congruential Generator (LCG)
> 2. Blum Blum Shub (BBS) Generator
>
> You must select one of these two options and justify your choice based on factors such as security, performance, and ease of implementation.
> After selecting an option, prioritize factors like:
> 1. Security - The RNG must provide sufficient randomness and unpredictability for the encryption scheme.
> 2. Performance - The RNG should be efficient so that encryption/decryption speed meets latency requirements.
> 3. Ease of implementation - The RNG should not be overly complex to implement within time and budget constraints.

> [!example]- 英文答案
> **Choice: BBS.** Security is the first factor, and the LCG fails it.
> - **LCG**: $X_{n+1} = (aX_n + c) \bmod m$ is **linear**, so with $m$ known, **three consecutive outputs give $a$ and $c$**, and then **every earlier and later output**, including keys generated before the attacker started watching.
>   Its output can pass **all fifteen NIST statistical tests**, yet its **unpredictability is zero**; being **fast and trivial to implement** does not help once security fails.
> - **BBS**: choose two large primes $p \equiv q \equiv 3 \pmod 4$ and let $n = pq$; take a seed $s$ coprime to $n$; then $X_0 = s^2 \bmod n$, $X_i = X_{i-1}^2 \bmod n$, and **output the least significant bit** of each $X_i$ from $X_1$ on.
>   E.g. $p = 383$, $q = 503$, $n = 192649$, $s = 101355$: $X_0 = 20749$, $X_1 = 143135$, $X_2 = 177671$, $X_3 = 97048$, so the first output bits are 1, 1, 0.
> - **Security**: **predicting the next bit is as hard as factoring $n$**, so BBS is cryptographically secure as long as $p$, $q$ and the seed stay secret; the LCG has no such guarantee.
> - **Performance**: BBS does **one modular squaring of a 2048-bit number per output bit**, so it is **very slow**; that is tolerable for a few keys, not for bulk data.
> - **Ease of implementation**: BBS needs **large primes of the right form**, generated and kept secret, which is easy to get wrong.
> - **Priority**: **security > performance > ease of implementation**: a predictable generator makes **every key predictable, whatever its length**, and no speed or simplicity makes up for that.
> - **In practice neither is used**: the app calls the **operating system's CSPRNG**, seeded from the system's entropy source, which is secure, fast and already implemented.
>
> 要点：二选一时安全排第一，LCG 在这一项不及格，所以选 BBS；BBS 太慢，实际产品两个都不用，用操作系统的密码学安全伪随机数发生器。
> 示范解答的错：说 BBS 靠"分解大素数"（factorization of large primes）不对：素数没法再分解，BBS 难在把 $n=pq$ 分解回 $p$、$q$，生成时只做模平方；说 BBS 用"大的非对称密钥"也不对，BBS 没有公钥和私钥，要保密的是 $p$、$q$ 和种子；"基准测试表明 BBS 够快"没有依据，BBS 恰恰以慢出名，所谓"行业标准的 BBS 库"也站不住，主流操作系统和 NIST 的随机比特发生器标准都不用 BBS。

出处 [[L6 对称密码的安全使用#^l6-two-req|两项要求]]；[[L6 对称密码的安全使用#^l6-lcg-not-crypto|LCG 与生成密钥]]；[[L6 对称密码的安全使用#^l6-bbs|BBS 发生器]]；[[L6 对称密码的安全使用#^l6-csprng|种子从哪来]]

### Tutorial 1 Case 7

> Use Case Scenario Comparing True Random Number Generators (Trngs), Pseudorandom Number Generators (Prngs), And Pseudorandom Functions (Prfs):
> You are designing a cryptosystem for a new secure email service. It requires the generation of random keys and initialization vectors. You are evaluating using either a TRNG, PRNG, or PRF.
> The options are:
> - Hardware-based TRNG
> - Cryptographically secure PRNG (e.g. BBS, Fortuna)
> - Hash-based PRF (e.g. HMAC-SHA256)
>
> You must select one option and justify your decision based on factors like:
> - Unpredictability
> - Security strengths
> - Performance efficiency
> - Ease of implementation

> [!example]- 英文答案
> **Choice: the cryptographically secure PRNG, seeded from the operating system's entropy source**, which is itself fed by hardware noise, i.e. a TRNG.
> The three options are **not alternatives but three stages of one pipeline**: the **TRNG supplies a little true randomness as the seed**, the **CSPRNG expands it into as many keys and IVs as needed**, and a **PRF derives further keys from a secret that already exists**.
> - **Unpredictability**: a CSPRNG's output is unpredictable **as long as its seed is**, and a seed from the OS entropy pool is; a PRF is only as unpredictable as **the secret fed into it**, because it **creates no entropy**.
> - **Security strengths**: a vetted CSPRNG is **unpredictable by construction**, not merely random-looking; passing statistical tests proves nothing, since an LCG passes them too.
> - **Performance efficiency**: a key and an IV are only **tens of bytes per email**, so speed does not decide the choice; the CSPRNG produces bits fast, while a TRNG's raw output is **biased** and must be processed first, so it is used as the **seed**, not called for every key.
> - **Ease of implementation**: **call the operating system's generator** (e.g. getrandom() on Linux), never a language's ordinary random(), which is built for simulation.
> - **Where the other two go**: the TRNG is the **seed source**, not the bulk generator; a PRF such as HMAC-SHA256 **derives** separate keys from a session key, e.g. one for encryption and one for the MAC, rather than generating them.
>
> 要点：三个选项是一条流水线上的三环：真随机数发生器出种子，密码学安全伪随机数发生器批量生成密钥和 IV，伪随机函数从已有的秘密派生子密钥；只许选一个时，答案选密码学安全伪随机数发生器，并写出另两个各在哪一环。
> 示范解答的错：拿"PRF 慢"排除 PRF 站不住：每封邮件只要几十个字节的密钥和 IV，快慢无所谓；PRF 和 PRNG 一样不产生熵，都靠一个保密的种子，区别在用途：PRNG 从种子源源不断地产生新的比特，PRF 由一个已有的秘密加上下文（会话号、标签）派生出一个个独立的值，所以生成密钥和 IV 用 PRNG，从会话密钥分出子密钥用 PRF。
> 示范还说"密码原语引入随机性"，不对：确定性的算法造不出不可预测性，随机性只能来自种子；说 TRNG 要"昂贵的专用硬件"，与现状不符：处理器自带的随机数指令和操作系统的熵池都现成可用。

出处 [[L6 对称密码的安全使用#^l6-trng-prng-prf|三种机制]]；[[L6 对称密码的安全使用#^l6-trng-seeds-prng|TRNG 与 PRNG]]；[[L6 对称密码的安全使用#^l6-two-req|两项要求]]；[[L6 对称密码的安全使用#^l6-csprng|种子从哪来]]

### Tutorial 1 Case 5

> UseCase 5: evaluating random bit generation, stream ciphers, and the Feistel decryption algorithm:
> A data security solutions company that is designing a new encrypted messaging app needs to recommend cryptographic techniques to encrypt the message data. Your options are:
> - Random Bit Generation:
>   - Hardware-based true random number generator
>   - Cryptographically secure pseudo-random number generator
> - Stream Ciphers:
>   - RC4
>   - Salsa20
>   - AES in CTR mode
> - Feistel Decryption:
>   - Basic Feistel structure
>   - Optimized Feistel with 16 rounds
>
> You must choose one option from each category and assign a security-level justification:

> [!example]- 英文答案
> **Random bit generation: both together, a CSPRNG seeded by the hardware TRNG** through the operating system's entropy source; **security level High**.
> The TRNG alone is **slow and its raw output biased**, so it serves as the **seed source** rather than being called for every key and nonce; the CSPRNG alone is **deterministic**, only as unpredictable as its seed.
> If only one may be named: the **CSPRNG**, seeded by the operating system.
>
> **Stream cipher: AES in CTR mode, used inside AES-GCM**; on phones without AES hardware, **ChaCha20-Poly1305** (a variant of Salsa20 plus a MAC); **security level High**.
> - **CTR turns the AES block cipher into a stream cipher**: the keystream is $E(K, \text{nonce} \Vert i)$; AES is standard and hardware-accelerated; the **nonce must never repeat**.
> - **CTR alone gives confidentiality only**: an attacker can flip chosen bits of a message without the key, so a messaging app needs the **authentication tag of GCM** to detect tampering.
> - **RC4 is rejected**: its keystream has **statistical biases**, and it is **prohibited in TLS**; **Salsa20 is also secure**, so AES is preferred for standardisation and hardware support, not for strength.
>
> **Feistel decryption: not applicable to this design.** **AES is not a Feistel cipher** (it is a substitution–permutation network), and **CTR uses only the encryption direction** of AES: decryption recomputes the same keystream with $E$.
> If a Feistel cipher were used, decryption would be **the same algorithm with the subkeys in reverse order**; the number of rounds (16 in DES) is **fixed by the designer** so that every known attack costs more than brute force, not picked by the user between "basic" and "optimized".
>
> **Factors**: **security > performance > cost**: the message contents are the asset; performance comes from AES instructions or ChaCha20; the entropy source and these algorithms cost nothing extra.
>
> 要点：三类各选一项，第三类的前提不成立：第二类选定 AES-CTR 以后，整个设计里没有 Feistel 结构，CTR 解密也只用加密方向，所以答案在"Feistel 解密"一类写不适用，并给出理由。
> 示范解答的错：通篇没提完整性，CTR 只给机密性，消息应用必须能发现篡改，所以要放进 GCM；说 CTR "比 Salsa20 更受推荐"却不给理由，容易让人以为 Salsa20 不够安全：Salsa20 和它的变体 ChaCha20 同样安全，选 AES-CTR 是因为它是标准、有硬件加速；只选硬件真随机数发生器也不对，真随机源慢、原始输出有偏差，实际都拿它给伪随机数发生器播种。

出处 [[L6 对称密码的安全使用#^l6-trng-seeds-prng|TRNG 与 PRNG]]；[[L6 对称密码的安全使用#^l6-ctr-props|CTR 的性质]]；[[L5 AES#^l5-spn|AES 的结构]]；[[L4 分组密码与 DES#^l4-feistel-dec|Feistel 的解密]]

### 今年课堂练习：统计上随机与不可预测

#### L6 Activity 3：四个序列随机吗，LCG 能不能生成密钥

> Are these sequences random?
> For each sequence answer two separate questions: is it statistically UNIFORM? is it UNPREDICTABLE?
> (a) 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0
> (b) 0 0 0 1 1 1 0 0 0 1 1 1 0 0 0 1 1 1 0 0
> (c) 1 1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 0
> (d) 0 1 1 0 1 0 0 1 1 1 0 1 0 0 1 0 1 1 0 0
>
> Sequence (e) is not shown. It is the output of a linear congruential generator: $X_{n+1} = (a \cdot X_n + c) \bmod m$. It passes all fifteen NIST statistical tests.
> Would you use it to generate encryption keys? One sentence.

> [!example]- 英文答案
>
> | Sequence | Uniform? | Unpredictable? | Why |
> | --- | --- | --- | --- |
> | (a) 101010… | **Yes** | **No** | Exactly half ones: perfectly uniform, and every future bit can be named |
> | (b) 000111… | **Yes** | **No** | Uniform over the whole sequence, but a **period of six** is obvious after a dozen bits |
> | (c) ten 1s, then ten 0s | **Yes, overall** | **No** | Ten of each passes a simple frequency count, but it **fails a runs test** and is trivially predictable |
> | (d) 01101001… | **Yes** | **Cannot tell** | No visible pattern, but twenty bits is nowhere near enough evidence: **unpredictability cannot be established by looking** |
>
> **(e) No.** An attacker who observes **a few consecutive outputs can solve for $a$, $c$ and $m$**, then **reproduce the entire sequence in both directions**, including every key generated before they started watching: **excellent statistics, zero unpredictability**.
> LCGs are fine for **simulations** and disastrous for cryptography; a generator is judged by its **construction and seeding**, never by how random its output looks.
>
> 要点：每个序列两问分开答：统计上均匀，检验查得出来；不可预测，检验查不出来，只能看发生器是怎么造的、种子从哪来。

出处 [[L6 对称密码的安全使用#^l6-two-req|两项要求]]；[[L6 对称密码的安全使用#^l6-lcg-not-crypto|LCG 与生成密钥]]；[[L6 对称密码的安全使用#^l6-csprng|密码学安全的伪随机数发生器]]

## 10 公钥加密与解密

考过：2025 Q2(c)（8 分）；模拟卷 Q2(d)（10 分）。
模拟卷官方答案的图上五个元素各标 1 分：公钥环与从中取出的公钥、私钥、加密算法、传输的密文、解密输出；文字部分是四个步骤，卷面没有标分。

### 公钥加密的过程（2025 Q2(c) 8 分；模拟卷 Q2(d) 10 分）

> Explain the working principle of public key encryption process with the aid of a diagram [8]

上面是 2025 卷的原题；模拟卷 Q2(d) 问的是解密怎样才能正常工作：
> What are the essential steps for proper functioning of public key decryption algorithm? Explain with the aid of a diagram. [10]

> [!example]- 英文考场答案
> Public-key encryption uses **two mathematically related keys**: a **public key** ($PU$), which is **published**, and a **private key** ($PR$), **known only to its owner**.
> What one key encrypts, **only the other key of the pair can decrypt**; the decryption algorithm takes the **ciphertext and the matching private key** and produces the original plaintext.
>
> The diagram shows Bob sending a confidential message to Alice:
> ![[Q 公钥加密.png|640]]
> (Amber: Alice's public key, taken from Bob's public-key ring; purple: Alice's private key, which never leaves Alice.)
> **Essential steps**:
> 1. **Key generation**: each user **generates a key pair**; it must be **computationally infeasible to determine the private key from the public key**.
> 2. **Publication**: each user **places the public key in a public register** (or a certificate) and **keeps the private key secret**; each user keeps a **collection of other users' public keys** (a **public-key ring**).
> 3. **Encryption**: Bob takes **Alice's public key** $PU_a$ from his ring and computes $C = \mathrm{E}(PU_a, M)$, then transmits $C$.
> 4. **Decryption**: Alice uses **her own private key**: $M = \mathrm{D}(PR_a, C)$.
>    **No other recipient can decrypt**, because **only Alice knows** $PR_a$; recovering $M$ from $C$ and $PU_a$ must also be computationally infeasible.
>
> **Example (RSA, small numbers)**: Alice's public key $\{e, n\} = \{7, 187\}$ and private key $\{d, n\} = \{23, 187\}$.
> Bob encrypts $M = 88$: $C = 88^7 \bmod 187 = 11$; Alice decrypts: $M = 11^{23} \bmod 187 = 88$.
> **What it gives**: **confidentiality**, since anyone can encrypt to Alice but only Alice can read; it gives **no authentication of the sender**, because Alice's public key is available to everyone.
>
> 要点：谁发给谁可以换，加密用接收方的公钥、解密用接收方的私钥这一点不能换；把发送方的私钥画进加密框，就成了签名，给不了机密性。
> 图上的五个得分元素（公钥环与取出的公钥、私钥、加密算法、传输的密文、解密输出）都标了名字。

出处 [[L7 公钥密码#^l7-keypair|公钥与私钥]]；[[L7 公钥密码#^l7-pke-figure|公钥加密的图]]；[[L7 公钥密码#^l7-pke-steps|公钥加密的四步]]；[[L7 公钥密码#^l7-rsa-encdec|RSA 加密与解密]]

### 今年课堂练习：选哪把密钥、RSA 与 Diffie–Hellman 手算

#### L7 Activity 1：哪把密钥做哪件事

> Which key does which job?
> For each situation, name the key used. Four possible answers: Alice’s public, Alice’s private, Bob’s public, Bob’s private.
> 1. Alice wants to send a message that only Bob can read. Which key does she encrypt with?
> 2. Bob receives it. Which key does he decrypt with?
> 3. Alice wants everyone to be able to confirm a public statement came from her. Which key does she use?
> 4. A stranger wants to check that Alice really made that statement. Which key do they use?
> 5. Bob wants to reply so that only Alice can read it. Which key does he encrypt with?
> 6. Which of these four keys must NEVER leave its owner’s machine?
>
> Then, in one sentence: in question 3, does anyone need Alice’s permission to read the statement? Why does that matter?

> [!example]- 英文答案
>
> | # | Key used | Why |
> | --- | --- | --- |
> | 1 | **Bob's public** | Only the matching private key can undo it, and **only Bob has that** |
> | 2 | **Bob's private** | The other half of his pair; nobody else can perform this step |
> | 3 | **Alice's private** | **Only she can produce it**, so producing it is evidence that she did |
> | 4 | **Alice's public** | It is published, so **anyone at all can check**, which is exactly the point |
> | 5 | **Alice's public** | Same rule as 1, with the roles swapped |
> | 6 | **Both private keys** | A private key that has been transmitted is **no longer private**, and the whole pair must be replaced |
>
> Question 3: **no permission is needed**. Alice's public key is published, so **anybody can undo what her private key did**: **authentication mode gives no confidentiality**.
> That is not a flaw but **the requirement**: a signature everyone can check is only useful if everyone can check it.
> The public key is for **talking TO someone**; the private key is for **proving you ARE someone**.
>
> 要点：先问这一步要做的是"只让某人读"（用对方的公钥），还是"证明是我"（用自己的私钥），钥匙就定了。

出处 [[L7 公钥密码#^l7-auth-mode|认证模式]]；[[L7 公钥密码#^l7-which-key|哪把密钥做哪件事]]；[[L7 公钥密码#^l7-key-table|密钥用途表]]

#### L7 Activity 3：RSA 手算

> RSA by hand
> You are generating a key pair: $p = 5$, $q = 11$, public exponent $e = 3$.
> Everything here fits on one line of working. You computed one of the answers already, in Activity 2.
> (a) Compute $n$ and $\phi(n)$. $n = pq$ and $\phi(n) = (p-1)(q-1)$.
> (b) Compute the private exponent $d$. $d = e^{-1} \bmod \phi(n)$. You found this in Activity 2 part (f).
> (c) State the public key and the private key. Each is a pair of numbers.
> (d) Encrypt the message $M = 7$. $C = M^3 \bmod n$. You may compute $7^3$ in full — it is small.
> (e) Verify that decryption recovers 7. $M = C^d \bmod n$. Use square-and-multiply: write $d$ in binary first.
> Part (e) is the one that takes care. Everything before it is two minutes of arithmetic.

> [!example]- 英文答案
> **(a)** $n = 5 \times 11 = 55$; $\phi(n) = 4 \times 10 = 40$.
> **(b)** $d = 3^{-1} \bmod 40 = 27$; check: $3 \times 27 = 81 = 2 \times 40 + 1$.
> **(c)** **Public key $\{e, n\} = \{3, 55\}$; private key $\{d, n\} = \{27, 55\}$.**
> **(d)** $C = 7^3 \bmod 55$; $7^3 = 343 = 6 \times 55 + 13$, so **$C = 13$**.
> **(e)** $M = 13^{27} \bmod 55$, and **27 in binary is 11011**; read the bits from left to right, **square at every bit and multiply by 13 wherever the bit is 1**, reducing mod 55 each time:
>
> | Bit | Square | × 13 | Value |
> | --- | --- | --- | --- |
> | 1 | $1^2 = 1$ | $1 \times 13 = 13$ | 13 |
> | 1 | $13^2 = 169 \equiv 4$ | $4 \times 13 = 52$ | 52 |
> | 0 | $52^2 = 2704 \equiv 9$ | — | 9 |
> | 1 | $9^2 = 81 \equiv 26$ | $26 \times 13 = 338 \equiv 8$ | 8 |
> | 1 | $8^2 = 64 \equiv 9$ | $9 \times 13 = 117 \equiv 7$ | 7 |
>
> **$M = 7$**: the original message is recovered.
> **What stays secret**: anyone can encrypt knowing only $\{3, 55\}$; to decrypt they need $d = 27$, for that they need $\phi(55) = 40$, and for that they must **factor 55 into 5 and 11**; with a 2048-bit modulus nobody can.
>
> 要点：平方-乘每乘一次都先取模再往下算，例如 $169 = 3 \times 55 + 4$，第二步平方后是 4。
> 课上答案的第二步印成 $169 \equiv 24$、$\times 13 = 312 \equiv 52$；$169 \bmod 55 = 4$，$4 \times 13 = 52$ 才对，后面三步和结果 7 不受影响。
> 题里说的 Activity 2 是同一讲在 RSA 之前的一组模运算热身练习，其中 (f) 求 3 模 40 的逆，答案就是这里的 $d = 27$。

出处 [[L7 公钥密码#^l7-rsa-keygen|生成密钥对]]；[[L7 公钥密码#^l7-square-multiply|平方-乘]]；[[L7 公钥密码#^l7-rsa-encdec|RSA 加密与解密]]；[[L7 公钥密码#^l7-rsa-security|RSA 的安全靠什么]]

#### L7 Activity 4：Diffie–Hellman 手算

> Diffie–Hellman by hand
> Public parameters: $q = 23$, $\alpha = 5$. Reduce modulo 23 at every step. None of these numbers needs to get large.
> Alice’s secret $X_A = 6$; Bob’s secret $X_B = 15$.
> (a) Compute $Y_A = 5^6 \bmod 23$. Square and reduce: $5^2$, then $5^4$, then multiply.
> (b) Compute $Y_B = 5^{15} \bmod 23$. 15 = 1111 in binary.
> (c) As Alice, compute $K = Y_B^{\,6} \bmod 23$. As Bob, compute $K = Y_A^{\,15} \bmod 23$. Compare with your neighbour. You must agree.
> (d) List everything an eavesdropper has seen. What would they have to compute to find $K$? Be precise about which values crossed the wire.

> [!example]- 英文答案
> **(a)** $5^2 = 25 \equiv 2$, $5^4 \equiv 2^2 = 4$, $5^6 = 5^4 \times 5^2 \equiv 4 \times 2 = 8$, so **$Y_A = 8$**.
> **(b)** $5^8 \equiv 4^2 = 16$; $5^{15} = 5^8 \times 5^4 \times 5^2 \times 5 \equiv 16 \times 4 \times 2 \times 5 = 640 \equiv 19$, so **$Y_B = 19$**.
> **(c)** Alice: $K = 19^6 \bmod 23 = 2$; Bob: $K = 8^{15} \bmod 23 = 2$; directly, $5^{6 \times 15} = 5^{90} \equiv 2 \pmod{23}$.
> **The shared secret is $K = 2$**; in practice it would be a 2048-bit number, used to derive an AES key.
> **(d)** The eavesdropper has seen **$q = 23$, $\alpha = 5$, $Y_A = 8$ and $Y_B = 19$**: everything that crossed the wire.
> To find $K$ they must recover $X_A$ or $X_B$, i.e. **solve $5^x \equiv 8 \pmod{23}$ for $x$: the discrete logarithm problem**.
> With $q = 23$ that takes at most 22 trials; with a 2048-bit prime nobody can do it.
> **What is missing**: nothing in the protocol told Alice that she was talking to Bob, so unauthenticated Diffie–Hellman is open to a **man-in-the-middle attack**.
>
> 要点：$640 = 27 \times 23 + 19$；$19^6$ 可以这样算：$19^2 = 361 \equiv 16$，$19^4 \equiv 16^2 = 256 \equiv 3$，$19^6 \equiv 3 \times 16 = 48 \equiv 2$。

出处 [[L7 公钥密码#^l7-dh-protocol|DH 协议]]；[[L7 公钥密码#^l7-dh-example|DH 手算]]；[[L7 公钥密码#^l7-dlp|窃听者要解什么]]；[[L7 公钥密码#^l7-mitm|中间人攻击]]

## 11 按需求选加密算法

考过：往年卷没有考过这类题。
Tutorial 1 的 Case 3、4、10 都是这一类：给几种加密算法或加密技术，按场景的需求选一种并说明理由；Case 4 还要给选定的技术排实施因素，Case 10 要按四个标准逐个评价。
案例附的示范解答只写了结论和笼统的理由，几处事实也不对；下面的答案给每个选项配一条能核对的依据：密钥空间、已知的攻击、速度或密钥管理。

### Tutorial 1 Case 3

> Case Study 3: Data Confidentiality with Encryption Algorithms
> Introduction:
> In the domain of computer security, the CIA model (Confidentiality, Integrity, and Availability) plays a major role in safeguarding sensitive information from unauthorized access, tampering, and disclosure. This case study delves into a scenario where a company employ can use three encryption algorithms i.e. DES, AES, and RSA to ensure the confidentiality of their data. Explain which encryption algorithm is best suited to fulfil this purpose.
> Scenario:
> LaGuardia Enterprises, a global technology firm, handles a vast repository of proprietary research and development data. Concerned about the possibility of data breaches and unauthorized access, the company decided to implement encryption to guarantee the confidentiality of their critical information.
> Encryption Algorithms:
> - DES (Data Encryption Standard): DES is a symmetric encryption algorithm that uses a 56-bit key to encrypt and decrypt data. While it was widely used in the past, its relatively short key length makes it vulnerable to modern-day attacks like brute force. However, XYZ Enterprises still has legacy systems that use DES encryption.
> - AES (Advanced Encryption Standard): AES is a symmetric encryption algorithm known for its robust security and efficiency. It supports key lengths of 128, 192, or 256 bits, making it significantly more secure against brute-force attacks than DES. AES is widely considered the industry standard for data encryption.
> - RSA (Rivest-Shamir-Adleman): RSA is an asymmetric encryption algorithm that uses a pair of keys—a public key for encryption and a private key for decryption. It's commonly used for secure key exchange, digital signatures, and protecting sensitive data. RSA's security relies on the mathematical complexity of factoring large prime numbers.
>
> Question:
> Which encryption algorithm among DES, AES, and RSA is best suited to ensure the confidentiality of LaGuardia Enterprises' data, and why?

> [!example]- 英文答案
> **Choice: AES**, preferably **AES-256 in an authenticated mode such as GCM** for the data; **RSA only to protect the AES key**; the **legacy DES systems migrated to AES**.
> - **DES — rejected.** A 56-bit key gives $2^{56} \approx 7.2 \times 10^{16}$ keys: at $10^9$ keys per second one machine tries them all in about **2.3 years**, and many machines in parallel take **hours**; a dedicated machine found a DES key in 56 hours in 1998.
>   The algorithm was never broken: **its key is too short**.
> - **AES — selected.** Keys of 128, 192 or 256 bits: trying all $2^{128}$ AES-128 keys at the same rate takes about $1.1 \times 10^{22}$ years, and after more than 20 years of public analysis **no practical attack** is known; the best attack is only slightly faster than brute force.
>   AES is **fast in software and has hardware support**, which suits a **vast repository** of data.
> - **RSA — not for the data itself.** It is roughly **a thousand times slower** than AES, and one RSA operation encrypts only a block **shorter than the modulus**: with a 2048-bit key, OAEP padding and SHA-256, at most $256 - 2 \times 32 - 2 = 190$ **bytes**.
>   Its role is **hybrid encryption**: RSA encrypts the AES key, and AES encrypts the data.
>   Its security rests on **factoring $n = pq$, a product of two large primes**.
> - **Implementation**: an **authenticated mode** (GCM), never ECB, so that patterns do not leak and **tampering is detected**; keys kept **apart from the data** in a key-management service and rotated; the DES systems isolated and **migrated straight to AES**, since 3DES is no longer recommended for new systems.
>
> 要点：结论是 AES，答案还说清了 RSA 在这个系统里放在哪：数据量大，RSA 太慢，一次又只能加密不到一个模数长的一块，所以只用来加密 AES 的密钥；DES 败在密钥长度，遗留系统要迁走。
> 题面 DES 一条里的 XYZ Enterprises 指的也是 LaGuardia。
> 题面说 RSA 靠"分解大素数"（factoring large prime numbers），不对：素数不能再分解，RSA 难在把两个大素数的乘积 $n=pq$ 分解回去；示范解答只答到选哪一个，没提工作模式、密钥放在哪、遗留的 DES 系统怎么办。

出处 [[L3 古典密码与密码分析#^l3-brute-cost|全部试完要多久]]；[[L7 公钥密码#^l7-hybrid|实际系统里的公钥密码]]；[[L7 公钥密码#^l7-oaep-size|RSA-OAEP 一次能加密多少]]；[[L7 公钥密码#^l7-rsa-security|RSA 的安全靠什么]]

### Tutorial 1 Case 4

> Use Case 4: Assessing Classical Encryption Techniques And Ciphers:
> Kim is a security engineer for a software company. He needs to recommend encryption techniques to protect sensitive customer data in the new product under development. Given options are:
> Encryption Techniques:
> - Caesar Cipher
> - Transposition Cipher
> - Substitution Cipher
> - One-Time Pad
>
> Kim must choose an encryption technique and justify his choice based on the company's specific security needs and priorities.
> After selecting a technique, think about implementation factors:
> - Speed/Performance impact
> - Key management complexity
> - Cost of deployment
>
> Prioritize and rank these factors for the selected technique.
> Evaluate and select a cryptographic technique based on specific criteria and justify their decision to validate the understanding.
> Criteria:
> - Data is very sensitive customer information that requires strong encryption
> - A small amount of data (less than 1GB per day)
> - Encryption/decryption speed is important for user performance
> - Budget is limited

> [!example]- 英文答案
> **Requirements** (from the criteria): very sensitive customer data that needs **strong encryption**; **less than 1 GB a day**; **fast** encryption and decryption; a **limited budget**.
>
> | Technique | Verdict | Why |
> | --- | --- | --- |
> | Caesar cipher | **Rejected** | Only **25 keys**: a computer tries them all in nanoseconds, a person in minutes |
> | Transposition cipher | **Rejected** | Letters are only rearranged, so the ciphertext keeps **English letter frequencies**; an analyst recognises it and tries column orders |
> | Substitution cipher (monoalphabetic) | **Rejected** | $26! \approx 4 \times 10^{26}$ keys, yet **frequency analysis** breaks it by hand, because each letter always maps to the same letter |
> | One-time pad | **Perfect in theory, impractical here** | Unbreakable only if the key is **truly random, as long as the message and never reused**; that means generating and **securely delivering up to 1 GB of fresh random key every day** (about 365 GB a year) and storing it as carefully as the data; it gives **no integrity** |
>
> **Choice**: none of the four gives strong encryption at an acceptable cost, so the recommendation **goes beyond the list: AES in GCM mode**, which is strong, fast, cheap in software and detects tampering.
> For **AES-GCM** the three factors rank: 1 **key management** (the key must still be generated, shared, stored and rotated), 2 **speed** (fast, with hardware support), 3 **cost** (free, standard libraries).
> If one of the four must be chosen, it is the **one-time pad**, with the implementation factors ranked:
> 1. **Key management complexity** decides success or failure: a key used twice loses all security ($c_1 \oplus c_2 = p_1 \oplus p_2$), and generating and delivering a key as long as all the data is the hard part.
> 2. **Cost of deployment** follows from key management: random-key generation, secure delivery and storage all **grow with the volume of data**.
> 3. **Speed/performance impact** matters least: encryption is **one XOR per bit**.
>
> 要点：四个选项都满足不了 strong encryption：前三个早被破了，一次一密在这个产品里不现实；所以答案先明说跳出选项、选 AES，再按题意在四个里选一次一密，排三个实施因素。
> 需求取自案例后半给的四条 Criteria。
> 示范解答的错：说一次一密的密钥分发是"一次性的成本"（one-time cost of key distribution），自相矛盾：密钥和全部数据一样长、只能用一次，分发是跟着数据量一直花下去的成本；示范二说 AES"只用一把对称密钥，不需要复杂的密钥管理"也不对，对称密钥照样要生成、分发、保存、更换，双方先共享同一把密钥正是难题所在；示范二选了不在选项里的 AES，却没说为什么跳出选项。

出处 [[L3 古典密码与密码分析#^l3-brute-cost|全部试完要多久]]；[[L3 古典密码与密码分析#^l3-spot-transposition|怎样认出换位]]；[[L3 古典密码与密码分析#^l3-otp-conditions|一次一密的三个条件]]；[[L3 古典密码与密码分析#^l3-otp-impractical|一次一密的代价]]

### Tutorial 1 Case 10

> UseCase 10: Comparing Polyalphabetic Ciphers, The Vigenère Cipher, And The Vernam Cipher For Symmetric Encryption:
> You work for a startup developing a secure messaging app. You need to select a symmetric encryption algorithm to protect user messages. Your options are:
> - Polyalphabetic substitution cipher
> - Vigenère cipher
> - Vernam cipher (one-time pad)
>
> You must evaluate each option based on:
> - Security level
> - Implementation difficulty
> - Performance impact
> - Data size limitations

> [!example]- 英文答案
> **The options overlap.** The **Vigenère cipher is a polyalphabetic substitution cipher**, the best-known one; the **Vernam cipher** XORs the message with a keystream and is a **one-time pad only if the key is truly random, as long as the message and never reused**.
>
> | Option | Security level | Implementation difficulty | Performance impact | Data size limitations |
> | --- | --- | --- | --- | --- |
> | Polyalphabetic substitution | **Low**: the key repeats, so the **period leaks** (distances between repeated fragments, or the **index of coincidence**); each column then uses **one substitution alphabet**, broken by **frequency analysis** | Low | Fast | None; longer texts are easier to break |
> | Vigenère | **Low**: the same attack; a keyword of $m$ letters gives only $26^m$ keys and repeats every $m$ letters | Low | Fast | None; longer texts are easier to break |
> | Vernam (one-time pad) | **Perfect secrecy** if all three conditions hold; **no integrity** | XOR is trivial; **key management is very hard** | Fast: one XOR per bit | **One byte of key is used up per byte of message** |
>
> **Choice**: none of the three suits a messaging app.
> - The first two are **broken by hand**.
> - The one-time pad needs **as much pre-shared key as all future messages**: keys exchanged when a conversation starts **run out**, and then the users must meet again or **reuse** a key, and reuse cancels the key: $c_1 \oplus c_2 = p_1 \oplus p_2$.
> - It gives **no integrity**: an attacker who knows that four ciphertext bytes hide "DAWN" XORs them with the XOR of DAWN and NOON in ASCII, **0A 0E 18 00** (hexadecimal), and the receiver decrypts "NOON", all **without the key**.
>
> **Recommendation**: an **authenticated cipher** (AES-GCM or ChaCha20-Poly1305) with keys agreed by **authenticated Diffie–Hellman key exchange** (unauthenticated Diffie–Hellman is open to a man-in-the-middle).
> If one of the three must be chosen: **the Vernam cipher used as a one-time pad**, stating the three conditions and these costs.
>
> 要点：三个选项有包含关系：Vigenère 是多表代换的一种，Vernam 满足三个条件才是一次一密；答案先点破这一层，再按四个标准逐个评价，结论是三个都不适合聊天应用。
> 示范解答的错：说 Vigenère 是"密钥更长的改进"（an incremental improvement with a longer key）不对，Vigenère 本身就是多表代换，两者是包含关系；示范又说多表代换是"简单代换、容易实现"，把多表当成了单表；"开始聊天时在带外交换密钥"和一次一密冲突，这把密钥要和以后发的全部消息一样长，用完只能重用或再见一面；"完美保密"只在真随机、和消息一样长、只用一次三条都满足时成立，也不包括完整性。

出处 [[L3 古典密码与密码分析#^l3-kasiski|Kasiski 检验]]；[[L3 古典密码与密码分析#^l3-ioc|重合指数]]；[[L3 古典密码与密码分析#^l3-otp-conditions|一次一密的三个条件]]；[[L6 对称密码的安全使用#^l6-tamper-ctr|流密码与篡改]]

## 12 数字签名与证书

考过：往年卷没有考过这类题。
今年 L8 的课堂练习有三类：选机制和钥匙、手算签名与验证、按次序检查证书；课上的答案里，选机制的题每行写机制、生成和检验各用哪把钥匙、一句理由，检查证书的题每张写接受或拒绝，拒绝的写第一项不过的检查。

### 今年课堂练习：MAC 还是签名、手算签名、证书检查的次序

#### L8 Activity 1：用哪种机制、用谁的钥匙

> Which mechanism, and whose key?
> For each situation choose the mechanism — MAC or SIGNATURE — and name the exact key used to CREATE it and to CHECK it.
> Available keys: Alice’s public · Alice’s private · Bob’s public · Bob’s private · a key Alice and Bob share
> (a) Alice sends Bob a contract. If a dispute reaches court, a judge must be able to confirm Alice signed it.
> (b) Two servers in the same data centre, already sharing a key, need to detect corruption on a fast internal link.
> (c) Alice publishes a software update. Ten thousand devices, none of which she has ever met, must confirm it came from her.
> (d) Alice sends Bob a message that nobody else may read.
> (e) Alice sends Bob a message that nobody else may read, AND that Bob can later prove came from Alice.
> (f) A certificate authority states that a given public key belongs to bank.com.
>
> Item (e) needs two operations. Say which happens first, and why the order matters.

> [!example]- 英文答案
>
> | | Mechanism | Create with | Check with | Why |
> | --- | --- | --- | --- | --- |
> | (a) | **Signature** | **Alice's private** | **Alice's public** | A judge is a **third party**; only a signature is evidence to someone outside the pair |
> | (b) | **MAC** | **The shared key** | **The shared key** | The key already exists, **speed matters**, and nobody outside will ever need to verify |
> | (c) | **Signature** | **Alice's private** | **Alice's public** | Ten thousand verifiers with **no shared secret**; a MAC would need a key with each of them |
> | (d) | **Neither: encrypt** | **Bob's public** | **Bob's private** | **Confidentiality only**; you encrypt TO someone with THEIR public key |
> | (e) | **Sign, then encrypt** | **Alice's private, then Bob's public** | **Bob's private, then Alice's public** | **Sign the plaintext first**: signing the ciphertext would prove only that Alice saw the ciphertext, not that she meant its contents |
> | (f) | **Signature** | **The CA's private** | **The CA's public** | This is a **certificate**: everyone must be able to check it, and the CA must not be able to deny issuing it |
>
> **The rule that resolves every row**: to **PROVE** something about yourself, use **YOUR private key**; to **HIDE** something from everyone but one person, use **THEIR public key**.
> On (b): signatures are roughly a thousand times slower than MACs and solve a problem, **disputes with third parties**, that two servers under one owner do not have.
>
> 要点：MAC 的两端用同一把钥匙，算得出标签的不只发送方一个，所以说服不了第三方；要让第三方信服，只能用签名。

出处 [[L8 数字签名、证书与 PKI#^l8-why-mac-no-nr|MAC 与签名的差别]]；[[L8 数字签名、证书与 PKI#^l8-key-rule|选钥匙的规则]]；[[L8 数字签名、证书与 PKI#^l8-mac-or-sig|四种情形]]；[[L8 数字签名、证书与 PKI#^l8-sign-then-encrypt|签名与加密的先后]]

#### L8 Activity 2：手算签名与验证

> Sign and verify by hand
> Alice’s RSA key pair — the same one you built in Lecture 6, Activity 3: $n = 55$, public exponent $e = 3$, private exponent $d = 27$. 27 in binary is 11011 — use square-and-multiply, as in Lecture 6.
> The message digest is $H = 7$.
> (a) Compute Alice’s signature $S = H^d \bmod n = 7^{27} \bmod 55$. Square and reduce at every step. Do not compute $7^{27}$ in full.
> (b) Now verify it as Bob would: compute $S^e \bmod n = S^3 \bmod 55$. If it equals 7, the signature is valid.
> (c) An attacker changes the signature from $S$ to $S + 1$ and resends. Verify the forged value. What does Bob conclude? Compute $(S+1)^3 \bmod 55$ and compare with 7.
> (d) Bob wants to be sure Alice cannot deny signing. Which single fact makes that possible, in one sentence? Think about who could have produced $S$.

> [!example]- 英文答案
> **(a)** $27 = 11011$ in binary: square at every bit and multiply by 7 wherever the bit is 1, reducing mod 55:
>
> | Bit | Square | × 7 | Value |
> | --- | --- | --- | --- |
> | 1 | $1^2 = 1$ | $1 \times 7 = 7$ | 7 |
> | 1 | $7^2 = 49$ | $49 \times 7 = 343 \equiv 13$ | 13 |
> | 0 | $13^2 = 169 \equiv 4$ | — | 4 |
> | 1 | $4^2 = 16$ | $16 \times 7 = 112 \equiv 2$ | 2 |
> | 1 | $2^2 = 4$ | $4 \times 7 = 28$ | 28 |
>
> **$S = 28$.**
> **(b)** $28^3 = 21{,}952 = 399 \times 55 + 7$, so $S^3 \bmod 55 = 7$, which **matches the digest: the signature is valid**.
> **(c)** $S' = 29$: $29^3 \bmod 55 = 24 \neq 7$, so **Bob rejects the message**.
> He does not learn who tampered with it or why, **only that what he received is not what Alice signed**, which is exactly what integrity protection should tell him.
> **(d)** **Only Alice holds $d = 27$**; everyone else holds only $e = 3$, which can **check signatures but not create them**, so a value that verifies under $e$ could only have been produced by the holder of $d$.
> **Limits of the toy**: with $n = 55$ an attacker factors the modulus instantly and recovers $d$; real schemes sign a **padded digest**; and non-repudiation assumes **Alice's private key was never stolen**.
>
> 要点：题里说的 Lecture 6, Activity 3 是讲义 L7 的 RSA 手算，用的是同一对密钥 {3, 55} 和 {27, 55}。
> 签名用私钥 $d$、验证用公钥 $e$，和加密时用钥匙的次序正好反过来。

出处 [[L8 数字签名、证书与 PKI#^l8-rsa-sign|RSA 签名]]；[[L8 数字签名、证书与 PKI#^l8-sign-steps|手算签名]]；[[L8 数字签名、证书与 PKI#^l8-tamper|签名被改以后]]；[[L8 数字签名、证书与 PKI#^l8-nonrep|不可否认的前提]]

#### L8 练习单 Activity A、B：检查的次序与六张证书

> Activity A — Put the checks in order
> Each pair receives seven shuffled cards.

| Card | Check |
| --- | --- |
| P | Server proves it holds the private key (in the handshake) |
| Q | Certificate has not been revoked |
| R | Verify each signature using the issuer’s public key |
| S | The name typed by the user matches the Subject Alternative Name |
| T | The chain ends at a root in the trust store |
| U | Today is within the validity dates of every certificate |
| V | Certificates above the end entity have CA = TRUE |

> 1. Arrange the cards in the order a client performs them. Write the order as a 7-letter code.
> 2. Give one reason why R must come before S.
> 3. Give one reason why Q comes near the end.
>
> Activity B — Riverbank University portal
> Today is 10 March 2027. The client’s trust store holds Orion Root and Polaris Root only.

| # | Name requested | SAN | Valid from / to | Chain and other facts |
| --- | --- | --- | --- | --- |
| 1 | portal.riverbank-uni.test | `*.riverbank-uni.test` | 01 Sep 2026 / 31 Aug 2027 | Orion Issuing CA → Orion Root |
| 2 | lab.cs.riverbank-uni.test | `*.riverbank-uni.test` | 01 Sep 2026 / 31 Aug 2027 | Orion Issuing CA → Orion Root |
| 3 | portal.riverbank-uni.test | portal.riverbank-uni.test | 01 Apr 2027 / 31 Mar 2028 | Polaris Root |
| 4 | portal.riverbank-uni.test | portal.riverbank-uni.test | 01 Jan 2027 / 31 Dec 2027 | Signed by “Riverbank IT Dept”, whose certificate is from Orion Root with CA = FALSE |
| 5 | portal.riverbank-uni.test | portal.riverbank-uni.test | 01 Mar 2026 / 28 Feb 2027 | Riverbank Internal Root, self-signed, not in the trust store |
| 6 | portal.riverbank-uni.test | portal.riverbank-uni.test | 01 Jan 2027 / 31 Dec 2027 | Orion Root. Serial number is on Orion’s revocation list of 02 Mar 2027 |

> Task. For each certificate, decide ACCEPT or REJECT. If REJECT, write the first check that fails, using the order from Activity A.
> Follow-up (groups): for certificate 5, would installing Riverbank Internal Root into the trust store make it acceptable?

> [!example]- 英文答案
> **Activity A**
> 1. **R T U V S Q P**: signatures, trusted root, validity dates, CA = TRUE, name, revocation, possession of the private key.
> 2. **R before S**: until the signature is verified, **every field may have been written by an attacker**, so reading the name from an unverified certificate means nothing.
> 3. **Q near the end**: revocation **needs a network lookup, which is slow and can fail**, and there is no point doing it for a certificate that has already failed.
>
> R and T may be swapped, because real libraries build the chain and check signatures together, provided both come before U and Q is the last certificate check.
>
> **Activity B**
>
> | # | Decision | First failing check | Why |
> | --- | --- | --- | --- |
> | 1 | **Accept** | — | **A wildcard covers one label**, and "portal" is one label |
> | 2 | **Reject** | **Name** | A wildcard covers exactly one label; it does not match "lab.cs" |
> | 3 | **Reject** | **Validity** | **Not yet valid** (from 01 Apr 2027): is the server early, or is the client's clock wrong? |
> | 4 | **Reject** | **Basic Constraints** | A certificate with **CA = FALSE has issued another certificate** |
> | 5 | **Reject** | **Trusted root** | It is also expired, but **the chain check comes first**: this is the order trap |
> | 6 | **Reject** | **Revocation** | Every other check passes; only revocation catches it |
>
> **Follow-up: no.** Certificate 5 is **still expired** (28 Feb 2027): **fixing one check does not skip the others**.
>
> 要点：Activity B 问的是第一项不过的检查，所以按 Activity A 的次序逐项查，查到第一项不过就停。
> 第 5 张既不在信任库里，也已经过期；可信根排在有效期前面，所以写可信根。

出处 [[L8 数字签名、证书与 PKI#^l8-check-order|检查的次序]]；[[L8 数字签名、证书与 PKI#^l8-order-why|次序的道理]]；[[L8 数字签名、证书与 PKI#^l8-first-fail|第一项不过的检查]]；[[L8 数字签名、证书与 PKI#^l8-extensions|证书的扩展]]

## 13 安全协议的分析

考过：往年卷没有考过这类题。
今年 L9 的课堂练习：找重放漏洞、破 Needham–Schroeder、对出 TLS 的零件；课上的答案里，重放一题每个协议写会不会被重放、加哪种新鲜性机制、为什么是这一种，Needham–Schroeder 一题四问各两三句。

### 今年课堂练习：重放漏洞、Needham–Schroeder、TLS 的零件

#### L9 Activity 1：四个协议会不会被重放

> Find the replay flaw
> Four protocols. For each: is it vulnerable to replay? If so, which freshness mechanism would you add — nonce, timestamp or sequence number — and why that one?
> (A) A door lock. The fob transmits $\mathrm{E}(K, \text{“unlock”})$ and the lock opens if it decrypts correctly. [one-way, no return channel]
> (B) A login. Server sends a random value $R$; the client replies $\mathrm{MAC}(K, R)$. [two-way, no shared clock]
> (C) A sensor reports a reading once a minute: “sensor7”, temp, $\mathrm{MAC}(K, \text{temp})$. Readings may arrive out of order. [one-way, many messages]
> (D) A payment API. The client sends “pay £100 to Bob”, timestamp, $\mathrm{MAC}(K, \text{message} \parallel \text{timestamp})$. The server accepts anything within five minutes. [one-way, clocks are synchronised]
>
> Protocol D already has a freshness mechanism. Is it enough? If not, say exactly what an attacker can still do.

> [!example]- 英文答案
>
> | Protocol | Vulnerable? | Add | Why that one |
> | --- | --- | --- | --- |
> | (A) Door lock | **Yes, badly** | **Sequence number** | **No return channel**, so the lock cannot issue a challenge, and a fob has no reliable clock; a counter incremented on both sides is the only option: **rolling codes** |
> | (B) Login | **No** | Already correct | The server issues a **fresh random R** and accepts only a response tied to it; a recorded response is useless next time: **challenge–response** |
> | (C) Sensor | **Yes** | **Sequence number** | Out-of-order delivery rules out a strict counter check, so use a **sliding window**: accept numbers within a range and **reject any already seen** (as IPsec does) |
> | (D) Payment API | **Yes, within the window** | **Unique request ID** | The timestamp **bounds the attack to five minutes but does not prevent it**; add a per-request identifier that the server **records and refuses to accept twice** |
>
> **On D: a window is not a wall.** Inside the five minutes the attacker can **replay the payment repeatedly**, and the window cannot shrink to zero because clocks are never perfectly synchronised.
> **The pattern**: the **channel** decides the mechanism: if the verifier can speak first, use a **nonce**; if there is a trustworthy shared clock, a **timestamp** may do; if neither, keep state with a **counter**.
>
> 要点：新鲜性字段要放在 MAC 或加密的保护范围之内，不然攻击者把旧的时间戳、旧的编号改新就行。

出处 [[L9 实用安全协议#^l9-replay|重放攻击]]；[[L9 实用安全协议#^l9-fresh|三种新鲜性机制]]；[[L9 实用安全协议#^l9-fresh-choose|按信道选机制]]；[[L9 实用安全协议#^l9-fresh-examples|四个例子]]

#### L9 Activity 2：破 Needham–Schroeder

> Break Needham–Schroeder
> Recall the Needham–Schroeder symmetric-key protocol:
> (1) A→KDC: $ID_A$, $ID_B$, $N_1$
> (2) KDC→A: $\mathrm{E}(K_a, [K_s, ID_B, N_1, \mathrm{E}(K_b, [K_s, ID_A])])$
> (3) A→B: $\mathrm{E}(K_b, [K_s, ID_A])$
> (4) B→A: $\mathrm{E}(K_s, N_2)$
> (5) A→B: $\mathrm{E}(K_s, f(N_2))$
>
> An attacker, Darth, has recovered an OLD session key $K_s$ from a session that finished long ago. Perhaps it was written to a log, or the machine holding it was later compromised. He also recorded that session’s message 3: $\mathrm{E}(K_b, [K_s, ID_A])$. Alice’s and Bob’s long-term keys $K_a$ and $K_b$ are still secret. The KDC is honest. The cryptography is unbroken.
> (a) Darth now replays message 3 to Bob. What does Bob do when he receives it? Hint: look carefully at what message 3 contains, and what it does not.
> (b) Can Darth complete messages 4 and 5? Hint: he holds $K_s$. What do those two messages require?
> (c) What does Bob believe at the end, and what is actually true? (Two sentences.)
> (d) Name the missing property, and propose a fix. Hint: the answer is one word, and you met it in Part 1.

> [!example]- 英文答案
> **(a) Bob accepts it.** Message 3 contains **no nonce, no timestamp and no counter**: nothing ties it to the present.
> Bob decrypts it, sees a well-formed package encrypted under **his own long-term key**, and concludes that the KDC issued it and that Alice is starting a session; all of that was true, but long ago.
> **(b) Yes.** Bob sends $\mathrm{E}(K_s, N_2)$; **Darth holds $K_s$**, so he decrypts $N_2$ and returns $\mathrm{E}(K_s, f(N_2))$, and the protocol completes normally.
> **(c)** Bob believes he is in a **fresh session with Alice**, using a key only he, Alice and the KDC know.
> In fact he is in a **session with Darth, using a key Darth has held all along**; Alice is not involved and does not know the session exists.
> **(d)** The missing property is **freshness**. Messages 4 and 5 prove that whoever holds $K_s$ is present now, but **not that $K_s$ itself is new**: **$N_2$ authenticates the party, not the key**.
> **Fix**: put a **timestamp inside the package for Bob**, $\mathrm{E}(K_b, [K_s, ID_A, T])$, so Bob rejects anything issued outside an acceptable window.
> This is what **Kerberos** does, and why Kerberos needs **synchronised clocks**.
>
> 要点：这一攻击叫 Denning–Sacco 攻击；$T$ 必须放在用 $K_b$ 加密的那一包里面，放在外面 Darth 能随手改。

出处 [[L9 实用安全协议#^l9-ns|Needham–Schroeder 协议]]；[[L9 实用安全协议#^l9-ds|Needham–Schroeder 的漏洞]]；[[L9 实用安全协议#^l9-ds-fix|修补的办法]]；[[L9 实用安全协议#^l9-kerberos|Kerberos]]

#### L9 Activity 3：TLS 1.3 的每个零件来自哪一讲

> Where did each piece come from?
> Task: Each component of the TLS handshake was taught in an earlier lecture. Name the lecture and the concept for each one.
> Lectures: L4 AES · L5 Using symmetric crypto securely · L6 Public-key cryptography · L7 Signatures, certificates and PKI · L8 Security protocols
> For each part: Lecture · Concept · What job does it do in TLS?
> (a) The ephemeral public values exchanged in messages 1 and 2, and the shared secret both sides derive from them.
> (b) The certificate sent in message 3, and the chain the client validates it against.
> (c) The signature in message 4, made with the server’s private key.
> (d) AES-GCM, used for the application data once the handshake completes.
> (e) The Finished MACs in messages 5 and 6.
> (f) The requirement that a nonce or counter never repeats within a session.
>
> Reflection: Which single component stops a man-in-the-middle from replacing the server’s Diffie–Hellman value?

> [!example]- 英文答案
>
> | Part | Lecture (as numbered on the sheet) | Concept | Job in TLS |
> | --- | --- | --- | --- |
> | (a) | L6 Public-key cryptography | **Ephemeral Diffie–Hellman** key agreement | Agree a **fresh shared secret** that an eavesdropper cannot compute; being ephemeral gives **forward secrecy** |
> | (b) | L7 Signatures, certificates and PKI | **Certificate and chain validation** | Prove that **this public key belongs to this name** |
> | (c) | L7 Signatures, certificates and PKI | **Digital signature**: proof of possession of the private key | **Bind the certified identity to this key exchange** |
> | (d) | L4 AES and L5 Using symmetric crypto securely | **AES in GCM**, authenticated encryption | Encrypt the bulk data and **detect tampering** |
> | (e) | L5 Using symmetric crypto securely | **MAC** | Confirm that both sides derived **the same keys** and saw **the same handshake**, which stops downgrade attacks |
> | (f) | L5 Using symmetric crypto securely, and L8 Security protocols | **Nonce uniqueness; sequence numbers** | A repeated nonce breaks GCM; increasing numbers also **detect replayed or reordered records** |
>
> Reflection: **the signature in message 4**. It is made over the handshake, including the server's Diffie–Hellman value, with the private key of the certified server, so a replaced value would need a signature the attacker cannot make.
> The Finished MACs cannot do this: in a man-in-the-middle attack **Darth himself is the other end of the client's Diffie–Hellman exchange**, so he can compute valid Finished messages.
>
> 要点：这一题课上没有给答案，上面按讲义 L9 的零件对照表作答。
> 练习单上的讲次号比本课讲义小 1：单上的 L4 是讲义的 L5（AES），L5 是 L6，L6 是 L7，L7 是 L8，L8 是 L9。

出处 [[L9 实用安全协议#^l9-tls-hs|TLS 1.3 握手]]；[[L9 实用安全协议#^l9-tls-pieces|每个零件来自哪一讲]]；[[L9 实用安全协议#^l9-tls-key-piece|中间人与握手的零件]]；[[L9 实用安全协议#^l9-binding|原样转发证书的中间人]]

## 14 网络接入认证：EAP

考过：2023 Q2(c)（10 分）。
题面点名三方（EAP peer、EAP authenticator 和 RADIUS 认证服务器），要求借助图（with the aid of a diagram）说明三方之间怎样交换报文，图是答案的一部分。

### 2023 Q2(c)（10 分）

> The Extensible Authentication Protocol (EAP), defined in RFC 3748, acts as a framework for network access and authentication protocols. With the aid of a diagram briefly explain the operating process of EAP protocol exchanges among EAP peer, EAP authenticator, and authenticator server (RADIUS). [10]

> [!example]- 英文考场答案
> EAP is **not an authentication method but a framework**: a **generic transport for authentication exchanges**, into which many methods can be plugged (EAP-TLS, PEAP / EAP-TTLS, EAP-SIM / AKA).
> **Three roles**:
> - **EAP peer (supplicant)**: the client device that wants network access.
> - **EAP authenticator**: the access point or switch that **controls the port**; in **pass-through mode** it **relays EAP messages without needing to understand the method**, and **enforces the final decision**.
> - **Authentication server (RADIUS, Remote Authentication Dial-In User Service)**: **chooses the EAP method, verifies the peer's credentials and decides** whether to accept or reject.
>
> **Transport**: between peer and authenticator, EAP runs **directly over the link layer (EAPOL in IEEE 802.1X)**, and until authentication succeeds the port carries **only EAP traffic**; between authenticator and server, the **EAP messages are carried inside RADIUS packets**.
>
> The exchange in pass-through mode:
> ![[Q EAP 交互.png|600]]
> (Blue: EAP over LAN between peer and authenticator; green: EAP carried in RADIUS between authenticator and server.)
> **Exchange** (numbers as in the diagram):
> 1. The peer connects and may start with **EAPOL-Start**.
> 2. The authenticator sends **EAP-Request/Identity**.
> 3. The peer replies with **EAP-Response/Identity**.
> 4. The authenticator forwards it to the server in a **RADIUS Access-Request**.
> 5. The server selects the method and sends an **EAP-Request (a challenge) inside a RADIUS Access-Challenge**.
> 6. The authenticator relays the EAP-Request to the peer.
> 7. The peer answers with an **EAP-Response**.
> 8. The authenticator relays it in another Access-Request; **steps 5–8 repeat as many times as the method needs** (e.g. a whole TLS handshake for EAP-TLS).
> 9. If the credentials are verified, the server sends **RADIUS Access-Accept carrying EAP-Success** (with key material); otherwise **Access-Reject carrying EAP-Failure**.
> 10. The authenticator forwards **EAP-Success** to the peer and **opens (authorises) the port**; after a failure the port stays blocked.
>
> EAP uses four message types: **Request, Response, Success and Failure**.
> Because the authenticator only relays, **new authentication methods can be added** without changing any access point or switch; this is what "extensible" means.
>
> 要点：图里有三条竖线、两段封装（EAPOL 与 RADIUS）和成功后端口打开，每个元素都标了名字。

出处 [[L9 实用安全协议#^l9-eap-roles|EAP 交换的三方]]；[[L9 实用安全协议#^l9-eap|装进 EAP 的认证方法]]；[[L9 实用安全协议#^l9-eap-carriers|两段路上的封装]]；[[L9 实用安全协议#^l9-eap-flow|EAP 的消息交换]]

### 今年课堂练习：评估接入设计、谁读得到工资数据

#### L9 Activity 4：评估四个接入设计

> Evaluate four access designs
> Four network access designs. For each: name the most serious weakness, and say what you would change first.
> (A) A university library offers open wireless with no password. A captive portal asks users to accept terms before browsing.
> (B) A small company uses WPA2-Personal. All staff share one passphrase, printed on a card in the meeting room. It has not changed in four years.
> (C) A factory network uses 802.1X with EAP-TLS. Certificates were issued to every sensor at installation with ten-year validity, and there is no revocation.
> (D) A hospital admits any device that presents valid domain credentials, with no posture assessment, and places every device on one flat network.
>
> Then, as a group: rank the four by how much damage a single compromised device could do, and be ready to defend the ranking.

> [!example]- 英文答案
>
> | Design | Most serious weakness | Change first | Reasoning |
> | --- | --- | --- | --- |
> | (A) | **May be acceptable** | **Isolate the guest network** | There is no link-layer protection, but most traffic is HTTPS and open guest access is a legitimate design choice; the real requirement is that **guests cannot reach internal systems**, and a **captive portal is not access control**, only a terms-of-use notice |
> | (B) | **Shared, static passphrase** | **Move to WPA2/3-Enterprise** | One secret known to everyone who has ever visited, never rotated, with **no way to identify or revoke an individual**; capturing the handshake also allows an **offline dictionary attack**; per-user 802.1X credentials solve all of it |
> | (C) | **Ten-year certificates, no revocation** | **Shorten lifetimes, add revocation** | EAP-TLS is the strongest choice, but **key management undermines it**: a sensor taken from the factory floor yields a credential valid for a decade that cannot be withdrawn |
> | (D) | **No posture check, flat network** | **Segment, then add posture assessment** | Valid credentials on a compromised device get **access to everything**; authentication answers **who**, not **whether the device is safe** |
>
> Ranking: **D is the worst**: one infected laptop with legitimate credentials **reaches every system in the hospital**; in B and C a compromise yields **a credential**; in A the exposure is **bounded by isolation**.
> **Strong authentication with no segmentation** is a common and dangerous combination; evaluating a design means asking **what it must achieve**, not applying a checklist.
>
> 要点：A 未必算弱点：开放的访客网本身是正当的设计，关键在访客网做什么用、够得着什么。

出处 [[L9 实用安全协议#^l9-eval|四个接入设计]]；[[L9 实用安全协议#^l9-eval-lessons|按被攻破后的损害排序]]；[[L9 实用安全协议#^l9-nac-enforce|网络准入控制]]

#### L9 练习单 Activity E：只部署 802.1X，谁读得到工资数据

> The attacker’s view at Lotus Textiles
> Lotus Textiles has 802.1X on every office switch port. Nothing else has been added. Payroll data travels from staff PCs to a payroll server in the building, and to a cloud payroll service.
> For each attacker, vote YES or NO at the same time: can this attacker read payroll traffic? If YES, the group names one control that would stop it.

| # | Attacker |
| --- | --- |
| 1 | A visitor plugs a laptop into an empty socket in the meeting room. |
| 2 | A visitor puts a small hub between an employee’s PC and the wall socket. The employee’s PC has already authenticated. |
| 3 | Malware runs on an employee’s laptop, which has authenticated normally. It uses ARP poisoning (Lecture 9) to redirect a colleague’s traffic. |
| 4 | A contractor attaches a tap to the cable between the floor switch and the core switch in the wiring cupboard. |
| 5 | An attacker on the internet path between the office and the cloud payroll service. |

> [!example]- 英文答案
>
> | # | Can read? | Why | Control that stops it |
> | --- | --- | --- | --- |
> | 1 | **NO** | **The port stays closed until the device authenticates**; this is what 802.1X is for | Already stopped by 802.1X |
> | 2 | **YES** | The port opened for the PC, and frames from the hub are **carried in clear** | **MACsec on the access link** |
> | 3 | **YES** | The laptop is an **authorised device**: 802.1X checked it **once** and trusts it from then on | **TLS to the payroll server**, so redirected traffic is ciphertext; also segmentation and endpoint protection |
> | 4 | **YES** | 802.1X works **only at the edge port**; the uplink carries everything in clear | **MACsec on uplinks, or TLS end to end** |
> | 5 | **YES** | The traffic has **left the company network**, where 802.1X has no role | **TLS to the cloud service** |
>
> 802.1X **controls who can join the network**; it **does not encrypt the data** the devices send.
>
> 要点：表里 ARP 投毒标的 Lecture 9 是练习单自己的编号，讲义里 ARP 投毒在 L10。

出处 [[L9 实用安全协议#^l9-8021x-limits|几种机制各管什么]]；[[L10 网络安全：威胁、攻击与防御#^l10-arp-mitm|ARP 投毒]]

## 15 网络攻击与防御

考过：往年卷没有考过这类题。
L10 的课后任务说攻击与防御的配对表是 directly examinable material（可以直接考）；诊断事故一题，课上的答案每起事故写攻击名、丢掉的安全目标和一项最可能防住这起事故的改动。

### 今年课堂练习：攻击与防御配对、诊断四起事故

#### L10 课后任务 2：十个攻击的配对表

> Attack and defence pairs
> Produce a table of ten attacks from this lecture. For each: the property violated, the primary defence, and whether that defence reduces likelihood or impact. This is directly examinable material.

> [!example]- 英文答案
>
> | Attack | Property violated | Primary defence | Reduces |
> | --- | --- | --- | --- |
> | Worm propagation | **Availability** (and whatever the payload attacks) | **Patching**; **segmentation** | Patching: **likelihood**; segmentation: **impact** |
> | Ransomware | **Availability**, then confidentiality | **Offline, immutable, restore-tested backups** | **Impact** |
> | Session hijacking | **Authenticity** | **TLS everywhere** and tokens bound to the connection; short-lived tokens and re-authentication for sensitive actions | TLS and binding: **likelihood**; short lifetimes and re-authentication: **impact** |
> | Man-in-the-middle (ARP poisoning) | **Confidentiality**, then integrity | **TLS with correct certificate validation** | **Likelihood** |
> | DNS poisoning | **Authenticity** | **DNSSEC**, with certificate validation as a backstop | **Likelihood** |
> | DoS / DDoS | **Availability** | **Capacity and distribution**, upstream filtering and scrubbing, rate limiting, SYN cookies | **Likelihood** of the service being knocked out |
> | SQL injection | **Confidentiality** | **Parameterised queries** | **Likelihood** |
> | Cross-site scripting (XSS) | **Authenticity** | **Context-aware output encoding** and CSP; HttpOnly cookies | Encoding and CSP: **likelihood**; HttpOnly: **impact** |
> | Phishing / business email compromise | **Authenticity** | **Phishing-resistant MFA**; **out-of-band verification by a second person** | **Likelihood** |
> | Shared accounts / insider misuse | **Accountability** | **Individual accounts**; centralised, write-protected logs | **Impact**: incidents can be traced |
>
> **The rule**: a defence that acts **before the attack succeeds reduces likelihood**; one that acts **after it has succeeded reduces impact**.
> Most primary defences are **not cryptographic**: they are network design, session management, logging, backups and process.
>
> 要点：这一题课上没有给答案，表按讲义 L10 的攻击与防御配对表写；十个攻击任选，题目要每一行写三样：损害的属性、主要防御、降可能性还是降影响。

出处 [[L10 网络安全：威胁、攻击与防御#^l10-likelihood-impact|降可能性还是降影响]]；[[L10 网络安全：威胁、攻击与防御#^l10-attack-table|攻击与防御配对表]]

#### L10 Activity 3：诊断四起事故

> Diagnose four incidents
> For each incident: name the attack, name the security goal lost, and give the single change that would most likely have prevented it.
> (A) A finance officer receives an email from the Head of School’s address about an urgent invoice for a new supplier. The bank details differ from the ones on file. She pays it. No malware is found anywhere.
> (B) A student search page shows results as “You searched for: ‹term›”. An attacker sends a classmate a link containing a script in the search term. The classmate clicks it and their session is taken over.
> (C) A researcher’s laptop is compromised by an email attachment. Within four hours, files on six departmental servers are encrypted. Every user had a drive mapped to all six.
> (D) A reporting page builds its database query by pasting in a filter value from the URL. An attacker retrieves the entire student table.
>
> Then, as a group: which incident would be hardest to prevent, and what does that tell you about where to spend a limited budget?

> [!example]- 英文答案
>
> | Incident | Attack | Goal lost | Single best fix, and why |
> | --- | --- | --- | --- |
> | (A) | **Business email compromise** | **Authenticity** | **Out-of-band verification of any change to payment details, by a second person**; no technical control detects a well-written email asking someone to do their job |
> | (B) | **Reflected XSS** | **Authenticity** | **Encode output for its context**, so the search term is displayed rather than executed; HttpOnly cookies would also stop the session theft |
> | (C) | **Ransomware, spreading laterally** | **Availability** | **Segmentation and removal of universal drive mappings**: the mapped drives turned one laptop into six servers |
> | (D) | **SQL injection** | **Confidentiality** | **Parameterised queries**, which remove the possibility structurally rather than filtering for bad input |
>
> Hardest to prevent: **A**. B, C and D have clean technical fixes; in A **no software was exploited, no credential stolen and no malware run**, so the only effective defence is a **process**, not a product.
> **Where to spend**: the cheapest fixes are **the process control in A and the segmentation in C**; neither requires buying anything, and both would have prevented the two most damaging incidents.
>
> 要点：每起事故三问：攻击叫什么、丢了哪项安全目标、最该做的一项改动；安全目标从 L1-2 的六种属性里选。

出处 [[L10 网络安全：威胁、攻击与防御#^l10-injection|攻击代码和人（一）]]；[[L10 网络安全：威胁、攻击与防御#^l10-xss-csrf|攻击代码和人（二）]]；[[L10 网络安全：威胁、攻击与防御#^l10-social-why|攻击代码和人（三）]]；[[L10 网络安全：威胁、攻击与防御#^l10-segmentation|不靠算法的防御]]

## 16 区块链的基本组成

考过：区块、链、交易（2023 Q3(a)(i)、2024 Q3(a)(ii)、2025 Q3(a)(ii)，各 3 分）；区别于传统数据库的特征（2024 Q3(a)(i)、模拟卷 Q3(a)(ii)，各 3 分）；三种数据结构（2025 Q3(a)(i)，4 分）；三类节点（模拟卷 Q3(a)(i)，4 分）。
特征一题，模拟卷官方答案列了九个特征，任写三个，共 3 分；2024 年的动词是 Explain，题面要的是解释，不只是名字。
节点一题 4 分，官方答案是三类节点的名字，加一句"哪类节点能产生新交易"。

### 区块、链、交易（2023 Q3(a)(i)、2024 Q3(a)(ii)、2025 Q3(a)(ii)；各 3 分）

> Blockchain is one of the distributed ledger technologies that can be used to record data/transactions.
> (i) Explain the three key components of block, chain, and transactions, separately. [3]

上面是 2023 卷的原题；2024、2025 两卷的引导句不同，小问几乎一样：
- 2024 Q3(a)："As a distributed ledger technology, blockchain has been widely used to record data/transactions for various distributed systems."；(ii) 与 2023 的 (i) 一字不差。
- 2025 Q3(a)："Blockchain is one of the distributed ledger technologies to record data/transactions. Answer the questions below regarding this emerging technology."；(ii) 写作 "Explain the three key components block, chain and transactions, separately."

> [!example]- 英文考场答案
> - **Block**: the **basic component in which transactions are assembled**.
>   A block has a header (version, hash of the previous block, Merkle root, timestamp, hashing target and nonce) followed by the transactions.
> - **Chain**: the blocks are linked together: **each block stores the hash of the previous block**, which gives an ordered, append-only chain (usually linear; graphs or trees are also possible).
>   Changing any block changes its hash and **breaks every later link**, so **tampering is detected**.
> - **Transactions**: the **records stored in the blocks**, e.g. **cryptocurrency transfers**, property ownership, loans, birth, death and land records, tracking of goods.
>   Each transaction is **signed with the sender's private key**.
>
> 要点：3 分对三项，每项是"是什么"加一句"起什么作用"。
> 链那一项的得分点在"每块存前一块的哈希"，以及由此带来的"改一块，后面的链接全断"。

出处 [[L11 分布式账本与区块链导论#^l11-transaction|交易]]；[[L11 分布式账本与区块链导论#^l11-block|区块]]；[[L11 分布式账本与区块链导论#^l11-chain|链]]

### 2025 Q3(a)(i)（4 分）

> Blockchain is one of the distributed ledger technologies to record data/transactions. Answer the questions below regarding this emerging technology.
> (i) List **three** typical data structures and indicate which one should be the most common structure in blockchain systems. [4]

> [!example]- 英文考场答案
> - **Linear linked list of blocks**: each block links to one earlier block and is followed by at most one, so all blocks form a single line.
> - **Directed Acyclic Graph (DAG)**: a block can link to several earlier blocks and be followed by several; a new block can only link to blocks that already exist, so the links never form a cycle.
> - **Tree-like data structures**: each block links to one earlier block but can be followed by several, so the structure branches like a tree.
>
> The most common structure in blockchain systems is the **linear linked list of blocks** (a chain of blocks), e.g. Bitcoin.
>
> 要点：4 分对三个名字加最后一句判断。
> 题里的"树"（tree-like data structures）说的是块与块之间怎样连，和一个块内部把交易组织起来的 Merkle 树不是一回事。

出处 [[L11 分布式账本与区块链导论#^l11-structures|三种数据结构]]；[[L11 分布式账本与区块链导论#^l11-chain|链]]

### 区块链区别于传统数据库的特征（2024 Q3(a)(i)、模拟卷 Q3(a)(ii)；各 3 分）

> As a distributed ledger technology, blockchain has been widely used to record data/transactions for various distributed systems.
> (i) Explain the unique features of blockchain that distinguish it from traditional database systems. [3]

上面是 2024 卷的原题；模拟卷只要求列出三个：
> Blockchain is an emerging distributed ledger technology to record data/transactions. Please answer the below questions about the basics of this technology.
> (ii) Blockchain has some unique features that distinguish it from traditional database systems. List **any three** features of blockchain system. [3 marks]

> [!example]- 英文考场答案
> A traditional database is managed by a central entity (client–server), while a blockchain is a peer-to-peer distributed ledger.
> Three unique features:
> - **Decentralization**: **no central entity or intermediary** controls and validates the transactions; the nodes maintain the ledger together, so no trusted third party is needed.
> - **Immutability**: once a transaction is validated and added, it **cannot be changed or deleted**, whereas database records can be updated and deleted.
> - **Transparency**: **anyone can track the transaction history** (especially in a public blockchain), whereas in a database only the administrator sees all the records.
>
> Other features: availability (no single point of failure), pseudonymity, security (public/private keys, hashing, digital signatures), non-repudiation, auditability, and data tampering (tampering is detectable).
>
> 要点：模拟卷官方答案九个特征任写三个：Decentralization、Transparency、Immutability、Availability、Security、Data tampering、Pseudonymity、Non-repudiation、Auditability。
> Data tampering 字面是"数据篡改"，意思是篡改能被发现：每块存着前一块的哈希，改一块就对不上。

出处 [[L11 分布式账本与区块链导论#^l11-features|九个特征]]；[[L11 分布式账本与区块链导论#^l11-dlt-dbms|DLT 和传统数据库差在哪]]；[[L12 区块链系统概览#^l12-vs-db|区块链与数据库的六项对照]]

### 模拟卷 Q3(a)(i)（4 分）

> Blockchain is an emerging distributed ledger technology to record data/transactions. Please answer the below questions about the basics of this technology.
> (i) List **three** different nodes in blockchain system, and indicates which node can generate new transactions. [4 marks]

> [!example]- 英文考场答案
> - **Full node**: keeps a complete copy of the ledger locally, verifies transactions by itself and takes part in routing.
> - **Lightweight node**: keeps only the header of each block and asks other nodes when complete information is needed; it also takes part in routing.
> - **Miner node**: runs the consensus mechanism and creates and publishes new blocks.
>
> **Full nodes** and **lightweight nodes** can generate new transactions.
>
> 要点：官方答案是 "full node, lightweight node and miner node. Full node and lightweight node can generate new transactions."
> 官方答案按的是节点职能表：产生交易那一行，全节点、轻节点是 Yes，矿工节点不是。

出处 [[L13 区块链工作原理（上）#^l13-three-ways|节点的三种分法]]；[[L13 区块链工作原理（上）#^l13-node-table|节点职能表]]

## 17 区块链网络的分类与访问权限

考过：2023 Q3(a)(ii)（6 分）；2024 Q3(a)(iii)、模拟卷 Q3(a)(iii)（各 3 分）。
模拟卷官方答案三行，每类链一个标签，共 3 分。
2023 年同一知识点 6 分，题面先问按准入权限怎样分类，再问每一类的权限。

### 三类区块链的访问权限（2023 Q3(a)(ii) 6 分；2024 Q3(a)(iii)、模拟卷 Q3(a)(iii) 各 3 分）

> Blockchain is one of the distributed ledger technologies that can be used to record data/transactions.
> (ii) State how to categorise blockchain networks from the node access permission perspective and indicate their access permission for each category. [6]

上面是 2023 卷的原题；2024 卷和模拟卷只问三类各自的权限：
- 2024 Q3(a)：引导句 "As a distributed ledger technology, blockchain has been widely used to record data/transactions for various distributed systems."；(iii) "Explain the access permission respectively for public chains, private chains and consortium chains." [3]
- 模拟卷 Q3(a)：引导句 "Blockchain is an emerging distributed ledger technology to record data/transactions. Please answer the below questions about the basics of this technology."；(iii) "Explain the access permission respectively for public chain, private chain and consortium chain." [3 marks]

> [!example]- 英文考场答案
> From the node access permission perspective, blockchain networks are first divided into **permissionless** and **permissioned** blockchains:
> - **Permissionless**: **no permission is needed to join**, and node identities need not be known; the **public blockchain** is permissionless.
> - **Permissioned**: a node **needs permission to join**, and its **identity must be known**; permissioned blockchains are further divided into **private** and **consortium** blockchains.
>
> The two-level classification as a tree:
> ![[Q 区块链按准入权限分类.png|560]]
> (Blue: permissionless; amber: permissioned.)
>
> Access permission of each category:
> - **Public chain — permissionless**: **any node can join or leave** at any time and **any node can take part in mining**; completely decentralized (e.g. Bitcoin).
> - **Private chain — permissioned**: nodes join or leave **only with the permission of a central entity**, and **miners are selected a priori**; completely centralized.
> - **Consortium chain — permissioned**: nodes join or leave **with the permission of the consortium** of nodes, and **not all nodes can validate transactions**; partially centralized.
>
> 要点：3 分版只问三类的权限，三类各一行就是得分点。
> 6 分版比 3 分版多问了"按什么分"：先分 permissionless 与 permissioned 两大类，permissioned 再按谁来批准分成私有链和联盟链。

出处 [[L12 区块链系统概览#^l12-access|准入权限]]；[[L12 区块链系统概览#^l12-types|三类链各是什么样]]；[[L11 分布式账本与区块链导论#^l11-dlt-class|DLT 的两种分法]]

## 18 Merkle 树与系统分层

考过：2025 Q3(a)(iii)（3 分）、Q3(a)(iv)（4 分），都只考过一次。
Merkle 树一题问 functionalities（复数），3 分；六层一题 4 分，两问：说明六层，指出加密货币用不到哪一层。

### 2025 Q3(a)(iii)（3 分）

> Blockchain is one of the distributed ledger technologies to record data/transactions. Answer the questions below regarding this emerging technology.
> (iii) Explain the functionalities of using Merkle Tree in a blockchain system. [3]

> [!example]- 英文考场答案
> A Merkle tree is a **binary tree of hashes** built from the transactions in a block.
> Each leaf is the hash of one transaction, each non-leaf node is the hash of its two children combined, and the top hash, the **Merkle root**, is stored in the **block header**.
> The tree for a block with four transactions:
> ![[Q Merkle 树.png|560]]
> (Green: the Merkle root and its place in the block header; blue: the transactions; purple dashed boxes: the two sibling hashes that prove Tx3 is in the block.)
> - **One hash represents all the transactions**: the Merkle root stands for the whole set of transactions, so the hash link that protects the block header also protects every transaction.
> - **Quick integrity check**: if **any transaction is modified, the Merkle root changes**, so tampering inside the block is detected by comparing a single hash.
> - **Efficient check of one transaction**: to verify that a transaction is in a block, a node needs only the block header and the **sibling hashes on the path to the root** ($\log_2 n$ hashes for $n$ transactions), not the whole block.
>   This is why **lightweight nodes** can keep only block headers; e.g. Tx3 is checked with H4 and H12.
>
> 要点：三个作用对应 3 分。
> 第三条的做法：全节点给出路上的兄弟哈希，轻节点自己往上算到根，再和区块头里的 Merkle root 比；1024 笔交易只要 10 个哈希。

出处 [[L14 区块链工作原理（下）#^l14-merkle-build|Merkle 树的构造]]；[[L14 区块链工作原理（下）#^l14-merkle-uses|Merkle 树的作用]]

### 2025 Q3(a)(iv)（4 分）

> Blockchain is one of the distributed ledger technologies to record data/transactions. Answer the questions below regarding this emerging technology.
> (iv) Explain the six layers in a blockchain system, and indicate which layer is not necessary for the application of cryptocurrency. [4]

> [!example]- 英文考场答案
> From top to bottom:
> 1. **Application layer**: **interacts directly with the users**; applications such as wallets and DApps (decentralised applications) run over the client.
> 2. **Virtualization and smart contract layer**: **executes smart contracts** in virtual machines and **compiles the blockchain code**.
> 3. **Consensus layer**: **runs the consensus protocol** (e.g. PoW, PoS, PBFT) so that the P2P nodes **agree on the ledger**.
> 4. **Network and OS layer**: **manages the P2P network**: communication, **peer discovery and routing**.
> 5. **Data organization and topology layer**: **manages how the data are organised and linked**: **hashing, data storage and ordering, the Merkle tree**, cryptographic algorithms, side chains, sharding and off-chain storage.
> 6. **Hardware layer**: the **underlying hardware of the nodes (CPU, GPU)**, which **determines their performance**.
>
> The **virtualization and smart contract layer** is **not necessary for cryptocurrency**.
> A cryptocurrency only records and transfers coins, which needs no business logic; e.g. Bitcoin supports transactions only.
>
> 要点：4 分两问：六层各一句；指出加密货币用不到的那一层。
> 比特币属于"只支持交易"的平台；以太坊把业务逻辑以智能合约的形式放上链，才用得到虚拟化与智能合约层。

出处 [[L13 区块链工作原理（上）#^l13-layers|六层各管什么]]；[[L13 区块链工作原理（上）#^l13-crypto-layer|加密货币用不到的一层]]；[[L14 区块链工作原理（下）#^l14-platforms|三类平台]]

## 19 两类故障与容错所需的节点数

考过：崩溃故障与拜占庭攻击五次（2023 Q4(b)(i)、2024 Q4(b)(i)、2025 Q3(b)(i)、2025 Q4(a)(i) 各 2 分，模拟卷 Q3(b)(i) 4 分），2025 卷在 Q3、Q4 各考一遍；求节点数五次（2023 Q4(b)(ii)、2024 Q4(b)(ii)、2025 Q4(a)(ii)、模拟卷 Q3(b)(iv)、Q4(a)(iv)，各 3 分）。
模拟卷的评分：故障一题，每类名称 1 分、解释 1 分；节点数一题，写出节点总数满足的不等式并代入 2 分，算出合法节点数 1 分。
往年卷的节点数题都要求写推导（derivations should be provided），并把 legitimate nodes 加粗。

### 崩溃故障与拜占庭攻击（2023 Q4(b)(i)、2024 Q4(b)(i)、2025 Q3(b)(i)、2025 Q4(a)(i) 各 2 分；模拟卷 Q3(b)(i) 4 分）

> Blockchain has unique working principles to record data/transactions.
> (i) Explain respectively the crash-failure and Byzantine attacks. [2]

上面是 2023 卷的原题；2024 卷一处、2025 卷两处的小问与 2023 卷一字不差，只是引导句不同：
- 2024 Q4(b) 与 2025 Q4(a)："Practical Byzantine fault tolerance (PBFT) is typical consensus mechanism for distributed networks."
- 2025 Q3(b)："There are several consensus mechanisms deployed in blockchain systems."

模拟卷换了问法，分值也加倍：
> To resist attacks, blockchain has unique working principles for data/transactions management.
> (i) List and explain two typical failures occurred in a blockchain system. [4 marks]

> [!example]- 英文考场答案
> - **Crash failure**: the node **stops working properly**: it **cannot receive or transmit data** (e.g. it crashes or goes offline), but it **never sends false information**.
>   It happens to legitimate (honest) nodes.
> - **Byzantine attack (Byzantine failure)**: the node behaves **arbitrarily**: it can **send any false or conflicting information**, e.g. different values to different nodes.
>   It is typically caused by malicious or compromised nodes.
>
> 要点：模拟卷 4 分的评分是"名称 1 分 + 解释 1 分"各两次；2 分版没有评分细则，两类各一句解释。
> 两类故障的分界在"会不会说假话"：崩溃的节点只是不出声，拜占庭节点会撒谎，所以容忍拜占庭故障要的节点更多。
> 分界看节点做了什么，不看节点本来是不是诚实：诚实节点的软件出错、乱发消息，也算拜占庭故障。

出处 [[L15 区块链共识 I#^l15-failures|两类故障]]；[[L15 区块链共识 I#^l15-byz-harder|拜占庭故障更难对付]]

### 模拟卷 Q3(b)(iv)（3 分）

> To resist attacks, blockchain has unique working principles for data/transactions management.
> (iv) If there are 3 crash-failure nodes participating in a distributed consensus process, calculate the minimum number of legitimate nodes to achieve crash-failure tolerance (the derivation should be provided). [3 marks]

> [!example]- 英文考场答案
> Let $N$ be the total number of nodes and $f$ the number of crash-failure nodes.
> - A node can wait for at most $N-f$ replies, because $f$ nodes may never reply.
>   Any two such groups of $N-f$ replies must **share at least one node**, so that two decisions cannot conflict: $2(N-f)>N$, i.e. **$N\ge 2f+1$** (a majority of the nodes must work).
> - With $f=3$: **$N\ge 2\times 3+1=7$**.
> - **Minimum number of legitimate nodes** $=7-3=$ **4**.
>
> 要点：官方评分：写出 $N\ge 2\times 3+1=7$ 得 2 分，算出 $7-3=4$ 得 1 分。
> 题目问的是合法节点（legitimate nodes），答成总数 7 会丢 1 分。

出处 [[L16 区块链共识 II#^l16-quorum|法定人数]]；[[L16 区块链共识 II#^l16-2f1|容忍崩溃故障要几个节点]]；[[L16 区块链共识 II#^l16-crash3|3 个崩溃节点的例子]]

### 模拟卷 Q4(a)(iv)（3 分）

> Consensus is the key component of a blockchain system.
> (iv) If there are 3 Byzantine attackers participating in a distributed consensus process, calculate the minimum number of **legitimate nodes** to achieve Byzantine attack tolerance (**derivations** should be provided). [3 marks]

模拟卷的 Q4 只有 (a)、(c) 两部分：题号从 (a) 直接跳到 (c)，卷面没有 (b)。

> [!example]- 英文考场答案
> Let $N$ be the total number of nodes and $f$ the number of Byzantine attackers.
> - A node can wait for at most $N-f$ replies, because $f$ nodes may not reply.
>   Up to $f$ of these replies may come from Byzantine nodes, so the honest replies ($N-2f$) must **outnumber the faulty ones**: $N-2f>f$, i.e. **$N\ge 3f+1$** (the condition of PBFT).
> - With $f=3$: **$N\ge 3\times 3+1=10$**.
> - **Minimum number of legitimate nodes** $=10-3=$ **7**.
>
> 要点：官方评分：写出 $N\ge 3\times 3+1=10$ 得 2 分，算出 $10-3=7$ 得 1 分。
> 比崩溃故障多出的那个 $f$：拜占庭节点回了也可能说假话，所以等到的 $N-f$ 个回复里，诚实的要比作恶的多。

出处 [[L17 区块链共识 III#^l17-3f1|拜占庭故障要多少个节点]]；[[L17 区块链共识 III#^l17-count-steps|算节点数的步骤]]；[[L17 区块链共识 III#^l17-outnumber|只看一组票的读法]]

### 2023 Q4(b)(ii)（3 分）

> Blockchain has unique working principles to record data/transactions.
> (ii) When designing the Practical Byzantine fault tolerance (PBFT) mechanism for a distributed network with 2 Byzantine attackers, calculate the minimum number of **legitimate nodes** required to achieve Byzantine attack tolerance (**derivations** should be provided). [3]

> [!example]- 英文考场答案
> - PBFT tolerates $f$ Byzantine nodes among $N$ nodes only if **$N\ge 3f+1$**: among the $N-f$ replies a node can wait for, up to $f$ may be false, and the honest replies must outnumber them, $N-2f>f$.
> - With $f=2$: **$N\ge 3\times 2+1=7$**.
> - **Minimum number of legitimate nodes** $=7-2=$ **5**.

出处 [[L17 区块链共识 III#^l17-3f1|拜占庭故障要多少个节点]]；[[L17 区块链共识 III#^l17-count-steps|算节点数的步骤]]；[[L17 区块链共识 III#^l17-outnumber|只看一组票的读法]]；[[L17 区块链共识 III#^l17-f2|2 个攻击者的例子]]

### PBFT 网络里 3 个攻击者、6 个合法节点（2024 Q4(b)(ii)、2025 Q4(a)(ii)；各 3 分）

> Practical Byzantine fault tolerance (PBFT) is typical consensus mechanism for distributed networks.
> (ii) Consider a BPFT-based network with 3 Byzantine attackers, and 6 **legitimate nodes.** Analyse if this network can achieve Byzantine attack tolerance (**derivations** should be provided). [3]

上面是 2024 Q4(b)(ii) 的原题；2025 卷是 Q4(a)(ii)，引导句和小问与 2024 一字不差。
题面的 BPFT 是 PBFT 的笔误。

> [!example]- 英文考场答案
> - PBFT tolerates $f$ Byzantine nodes among $N$ nodes only if **$N\ge 3f+1$**: among the $N-f$ replies a node can wait for, up to $f$ may be false, and the honest replies must outnumber them, $N-2f>f$.
> - Here $f=3$, so **$N\ge 3\times 3+1=10$** nodes are needed.
> - The network has $N=3+6=9<10$, so it **cannot achieve Byzantine attack tolerance**.
>   With 9 nodes it tolerates at most $\lfloor (9-1)/3\rfloor=2$ attackers; it needs **at least 7 legitimate nodes**, one more than it has.
>
> 要点：cannot 这个结论靠不等式 $9<10$ 撑着；最后一句"至少要 7 个合法节点"把分析做完整。
> 9 个节点为什么不够：每一步最多等 6 个回复，两次表决的共同部分只有 $2\times 6-9=3$ 个节点，可能正好全是攻击者。

出处 [[L17 区块链共识 III#^l17-3f1|拜占庭故障要多少个节点]]；[[L17 区块链共识 III#^l17-nine|3 个攻击者、6 个合法节点的例子]]；[[L17 区块链共识 III#^l17-outnumber|只看一组票的读法]]

## 20 工作量证明

考过：主要思想与缺点（2023 Q3(b)(i)，3 分）；按算力求 x 四次（2023 Q3(b)(ii)、2024 Q3(b)(i)、2025 Q3(b)(ii)、模拟卷 Q4(a)(i)，各 3 分）；PoW 系统是否安全可信（2025 Q3(b)(iii)，3 分）；比特币为什么用 PoW（2024 Q3(b)(ii)，3 分）。
模拟卷求 x 一题三行各 1 分：写出获胜概率的式子、求出算力总和、求出 x。
2025 年的"是否安全可信"问的是上一小问算出来的那个系统，两问放在同一小节。

### 2023 Q3(b)(i)（3 分）

> The consensus mechanism is the key to blockchain systems reaching common agreements in a distributed network.
> (i) Explain the main idea of proof of work (PoW) consensus and indicate the key drawback of PoW. [3]

> [!example]- 英文考场答案
> - **Main idea**: miners **compete to solve a cryptographic puzzle**: they change the nonce and re-hash the block header again and again until the hash is **below a target set by the difficulty**.
>   The puzzle is hard to solve but easy to verify.
> - **The higher the hash rate, the higher the chance** of solving it first; the **winner adds its block** to the blockchain and **receives the reward**, and the other nodes verify the block.
> - **Key drawback**: PoW is **computationally expensive** and **consumes a huge amount of energy**.
>   Other drawbacks are double spending (finality is only probabilistic), forks and long latency.
>
> 要点：3 分里主要思想占两点（拼算力解谜题、赢家出块得奖励），缺点占一点。
> 答案取耗能大、计算昂贵作 key drawback：耗能直接来自"拼算力"的机制本身。

出处 [[L15 区块链共识 I#^l15-pow-idea|PoW 的主要思想]]；[[L15 区块链共识 I#^l15-pow-issues|PoW 的问题]]

### 模拟卷 Q4(a)(i)（3 分）

> Consensus is the key component of a blockchain system.
> (i) Consider a PoW-based blockchain system with five participating nodes (N1, N2, N3, N4), with computing power (hash rate) values $\phi_1=3$, $\phi_2=5$, $\phi_3=4$, and $\phi_4=x$. If the probability of winning the puzzle by N1 is 20%, calculate the value of x. [3 marks]

> [!example]- 英文考场答案
> In PoW, **winning probability = the node's hash rate ÷ the total hash rate**:
> $$
> P_{w_1}=\frac{\phi_1}{\phi_1+\phi_2+\phi_3+\phi_4}=20\%
> $$
> $$
> \phi_1+\phi_2+\phi_3+\phi_4=\frac{\phi_1}{0.2}=\frac{3}{0.2}=15
> $$
> $$
> x=\phi_4=15-(3+5+4)=3
> $$
> x = **3**; check: $3/(3+5+4+3)=3/15=20\%$.
>
> 要点：官方评分三行各 1 分，和上面三个式子一一对应。
> 题面写 five participating nodes，括号里却只列了 N1–N4，也只给了四个算力，按四个节点算；2025 年同样如此。

出处 [[L15 区块链共识 I#^l15-pow-prob|PoW 获胜概率]]；[[L15 区块链共识 I#^l15-pow-inverse|由概率反求算力]]

### 2024 Q3(b)(i)（3 分）

> Consensus mechanism is a key element in blockchain systems, ensuring common agreements can be made in a distributed network.
> (i) Consider a blockchain network with five participating nodes (N1, N2, ..., N5), computing power (hash rate), and values $\phi_1=2$, $\phi_2=5$, $\phi_3=6$, $\phi_4=3$ and $\phi_5=x$. Assuming a Proof of Work (PoW) is applied as the consensus mechanism, and the probability of winning the puzzle by N1 is 10%, calculate the value of x. [3]

> [!example]- 英文考场答案
> $$
> P_{w_1}=\frac{\phi_1}{\sum_{j=1}^{5}\phi_j}=\frac{2}{2+5+6+3+x}=10\%
> $$
> $$
> 16+x=\frac{2}{0.1}=20
> $$
> $$
> x=20-16=4
> $$
> x = **4**; check: $2/20=10\%$.

出处 [[L15 区块链共识 I#^l15-pow-prob|PoW 获胜概率]]；[[L15 区块链共识 I#^l15-pow-inverse|由概率反求算力]]

### 2025 Q3(b)(ii)(iii)（3 + 3 分）

> There are several consensus mechanisms deployed in blockchain systems.
> (ii) For the traditional PoW (Proof of Work) consensus mechanism, suppose a blockchain network with five participating miner nodes (N1, N2, N3, N4), with computing power (hash rate) values $\phi_1=2$, $\phi_2=5$, $\phi_3=2$ and $\phi_4=x$. If the probability of winning the mining process by N1 is 10%, calculate the value of x. [3]
> (iii) Please explain if the above PoW-based blockchain system is secure and trusted. [3]

> [!example]- 英文考场答案
> **(ii)** The question lists four nodes and four hash rates, so these four are taken as all the miners:
> $$
> P_{w_1}=\frac{2}{2+5+2+x}=10\%
> $$
> $$
> 9+x=\frac{2}{0.1}=20
> $$
> $$
> x=20-9=11
> $$
> x = **11**; check: $2/20=10\%$.
>
> **(iii)** The hash rates are 2, 5, 2 and 11, total 20, so **N4 holds $11/20=55\%$** of the total hash rate, **more than 50%** (N1 10%, N2 25%, N3 10%).
> - PoW is secure only while honest miners control the **majority of the hash rate**; it is **susceptible to the 51% attack**.
> - N4 alone can build a longer chain faster than all the other nodes together, so it can **rewrite recent blocks, double-spend** its coins, **exclude other nodes' transactions** and win most of the blocks and rewards.
> - Therefore the system is **not secure and not trusted**: it depends on the single node N4 behaving honestly, so it is effectively centralised.
>
> 要点：(iii) 的关键是先算 N4 的份额：55% 超过一半，正好落进 51% 攻击。
> 51% 攻击能改写最近的区块（双花）、排除别人的交易、拿走大部分区块和奖励，却伪造不了别人的交易，因为交易带着发起者的数字签名。

出处 [[L15 区块链共识 I#^l15-pow-prob|PoW 获胜概率]]；[[L15 区块链共识 I#^l15-pow-inverse|由概率反求算力]]；[[L15 区块链共识 I#^l15-pow-tolerance|PoW 的容错]]；[[L15 区块链共识 I#^l15-51-example|PoW 系统安不安全的例子]]

### 2023 Q3(b)(ii)（3 分）

> The consensus mechanism is the key to blockchain systems reaching common agreements in a distributed network.
> (ii) Consider a blockchain network with five participating nodes (N1, N2, ..., N5), computing power (hash rate), and values $\phi_1=2$, $\phi_2=5$, $\phi_3=6$, $\phi_4=3$ and $\phi_5=x$. If the probability of winning the puzzle by N1 is 20%, calculate the value of x. [3]

> [!example]- 英文考场答案
> $$
> P_{w_1}=\frac{2}{2+5+6+3+x}=20\%\ \Rightarrow\ 16+x=\frac{2}{0.2}=10\ \Rightarrow\ x=-6
> $$
> So x = **−6**, but a hash rate **cannot be negative**: the **given data are inconsistent**, because even with $x=0$, N1's winning probability is at most $2/16=12.5\%<20\%$.
> Both natural corrections give the same network: if the 20% is the winning probability of N5 (hash rate $x$), then $\frac{x}{16+x}=20\%$; if N1's probability is 10%, then $\frac{2}{16+x}=10\%$.
> Either way $16+x=20$, so x = **4**.
>
> 要点：按题给数据，N1 到 N4 的算力加起来已经是 16，N1 的概率最多 12.5%，凑不出 20%，所以答案先写出方程和 $x=-6$，再指出数据有误。
> 第二种读法有两个依据，得到同一个网络：20% 若是 N5（算力为 $x$ 的节点）的获胜概率，$x/(16+x)=20\%$；2024 卷原样沿用这五个算力，只把 N1 的概率改成 10%，$2/(16+x)=10\%$。
> 两式都得 $16+x=20$、$x=4$，这时 N1 正好占 10%，N5 正好占 20%。
> 两种读法都写了，"概率 = 自己的算力 ÷ 全网算力"和代入过程两边都有。

出处 [[L15 区块链共识 I#^l15-pow-prob|PoW 获胜概率]]；[[L15 区块链共识 I#^l15-pow-inverse|由概率反求算力]]

### 2024 Q3(b)(ii)（3 分）

> Consensus mechanism is a key element in blockchain systems, ensuring common agreements can be made in a distributed network.
> (ii) Analyse why the Bitcoin system exploits the PoW mechanism. [3]

> [!example]- 英文考场答案
> - **Open, permissionless network**: Bitcoin is a public blockchain; anyone can join or leave with a pseudonym, and there is **no trusted central authority**.
>   Voting by identities would not work, because an attacker could create many fake identities (**Sybil attack**).
>   PoW gives the right to add a block according to **computing power**, which cannot be faked, so it is **Sybil-resistant** and works without knowing who the nodes are or how many there are.
> - **Tamper resistance**: each block carries its PoW and the hash of the previous block, so changing a past block means **redoing the PoW of that block and all later blocks** faster than the rest of the network.
>   This is infeasible while honest miners hold the **majority of the hash rate**, so PoW tolerates Byzantine nodes.
> - **Incentive**: the winner is **rewarded with new BTC** (and fees), so miners are paid to contribute hash rate, and honest mining pays more than attacking.
>   The result is **easy to verify**: any node checks it with one hash computation.
>
> 要点：3 分对三点：开放网络里防 Sybil（不认身份、只认算力），篡改要重做之后所有块的工作量，挖矿奖励让人愿意出算力、结果一算就能验证。

出处 [[L15 区块链共识 I#^l15-bitcoin-pow|比特币为什么用 PoW]]；[[L15 区块链共识 I#^l15-pow-tolerance|PoW 的容错]]；[[L14 区块链工作原理（下）#^l14-bitcoin|比特币]]

## 21 权益证明

考过：PoS 为什么比 PoW 更适合物联网、PoS 的关键缺点（2023 Q3(b)(iii)、2024 Q3(b)(iii)，各 3 分）；解释 PoS、指出相对 PoW 最大的优势（2025 Q3(b)(iv)，3 分）；PoS 相对 PoW 的优点（模拟卷 Q4(a)(ii)，2 分）。
模拟卷官方答案两点，共 2 分。
三份往年卷的 PoS 题都紧跟在 PoW 题后面，问的都是两者的对比。

### PoS 为什么比 PoW 更适合物联网（2023 Q3(b)(iii)、2024 Q3(b)(iii)；各 3 分）

> Consensus mechanism is a key element in blockchain systems, ensuring common agreements can be made in a distributed network.
> (iii) According to the features of the Internet of Things (IoT) system, analyse why proof of stake (PoS) is more suitable to be applied to IoT compared with PoW. Indicate the key drawback of PoS. [3]

上面是 2024 卷的原题；2023 卷 Q3(b) 的引导句是 "The consensus mechanism is the key to blockchain systems reaching common agreements in a distributed network."，小问没有点明"按物联网的特点"：
> (iii) Why is proof of stake (PoS) more suitable to be applied to Internet of Things (IoT) system compared with PoW? Indicate the key drawback of PoS. [3]

> [!example]- 英文考场答案
> - **IoT features**: a huge number of low-cost devices with **limited battery energy, computing power and storage**, mostly on wireless links; many applications need low latency.
> - **PoW does not fit**: the winner must solve a hash puzzle, which is **computationally expensive, energy-hungry and slow**; IoT devices cannot afford it.
> - **PoS fits**: the block producer is selected **according to its stake** (e.g. the tokens it owns) **instead of its computing power**.
>   So PoS needs **much less energy and lower hardware requirements**; where each round's block is **confirmed by a vote** of selected nodes and never reverted, confirmation is also **faster** (one block generated per round).
> - **Key drawback of PoS**: the system can be **dominated by the largest stake holders**: more tokens → higher chance to win → more rewards → even more tokens, which leads towards centralisation and unfairness.
>
> 要点：3 分对三块：物联网的特点为什么排斥 PoW、PoS 为什么合适、PoS 的缺点。
> PoS 的问题共四条：大户主导；消息丢失和时延让节点拿不到最新账本；委员会成员之间消息不及时；奖励分配不公。
> 答案取第一条作 key drawback：大户主导直接来自"按权益抽签"这个机制本身。
> "确认更快"只对每轮投票确认的 PoS 成立：只按权益选出块者、分叉了仍靠最长链收拢的 PoS，照样要等后面接上几块。

出处 [[L15 区块链共识 I#^l15-pos-idea|PoS 的主要思想]]；[[L15 区块链共识 I#^l15-pos-adv|PoS 的优点]]；[[L15 区块链共识 I#^l15-pos-iot|PoS 与物联网]]；[[L15 区块链共识 I#^l15-pos-issues|PoS 的问题]]

### 2025 Q3(b)(iv)（3 分）

> There are several consensus mechanisms deployed in blockchain systems.
> (iv) Explain the consensus mechanism PoS (Proof of Stake) and indicate the biggest advantage of PoS over PoW. [3]

> [!example]- 英文考场答案
> - **PoS**: the node that creates (mines) the next block is selected **according to the amount of stake** it holds, e.g. the cryptocurrency or tokens it owns, **instead of its computing power**.
>   **The higher the stake, the higher the chance** of being selected; the selected node creates the block and the other nodes validate it.
>   Stakes are locked to secure the network in exchange for a reward.
> - **Biggest advantage over PoW**: **much lower energy consumption**, because there is **no computing race to solve hash puzzles**; ordinary hardware is enough.
>
> 要点：3 分里解释 PoS 占两点（按权益选出块者；权益越多，机会越大），最大优势占一点（耗能少）。

出处 [[L15 区块链共识 I#^l15-pos-idea|PoS 的主要思想]]；[[L15 区块链共识 I#^l15-pos-select|怎样选出出块者]]；[[L15 区块链共识 I#^l15-pos-adv|PoS 的优点]]

### 模拟卷 Q4(a)(ii)（2 分）

> Consensus is the key component of a blockchain system.
> (ii) Discuss the advantages of PoS over PoW. [2 marks]

> [!example]- 英文考场答案
> - **Less energy consumption**: PoS selects the block producer by stake, so nodes do not compete by computing hashes.
> - **Less computing resource (hardware) required**: winning does not depend on computing power, so no specialised mining hardware (ASICs, GPUs) is needed; a standard server is enough.
> - Also faster transaction confirmation where each round's block is confirmed by a vote, since one block is generated in each round.
>
> 要点：官方答案就是前两条。
> 第三条"确认更快"有前提：每一轮的块还要由选出的一批节点投票通过、通过了就不再撤销，确认才真的快；只按权益选出块者、分叉了仍靠最长链收拢的 PoS，照样要等后面接上几块。
> PoS 本身也不阻止分叉（forking is not automatically discouraged by PoS systems）：节点在两支上同时出块，几乎没有代价。

出处 [[L15 区块链共识 I#^l15-pos-adv|PoS 的优点]]；[[L15 区块链共识 I#^l15-pow-vs-pos|PoW 与 PoS 对照]]

## 22 共识机制的种类与性能

考过：列三种共识机制（模拟卷 Q3(b)(ii)，3 分）；怎样衡量共识机制的性能（2023 Q3(b)(iv)，3 分）；吞吐量与确认时间的计算（模拟卷 Q3(b)(iii)，3 分）。
模拟卷计算一题三步各 1 分：吞吐量的式子、吞吐量的结果、确认时间。

### 模拟卷 Q3(b)(ii)（3 分）

> To resist attacks, blockchain has unique working principles for data/transactions management.
> (ii) List **any three** consensus mechanisms used in blockchain systems. [3 marks]

> [!example]- 英文考场答案
> - **Proof of Work (PoW)**
> - **Proof of Stake (PoS)**
> - **Practical Byzantine Fault Tolerance (PBFT)**
>
> Others include Paxos and RAFT.
>
> 要点：官方答案 "PoW, PoS, RAFT, Paxos, PBFT, etc."，任写三个都给分。

出处 [[L15 区块链共识 I#^l15-mechanisms|常见共识机制]]；[[L17 区块链共识 III#^l17-compare|三种投票协议的对比]]

### 2023 Q3(b)(iv)（3 分）

> The consensus mechanism is the key to blockchain systems reaching common agreements in a distributed network.
> (iv) Explain how to measure the performance of a consensus mechanism (you should list the key performance metrics). [3]

> [!example]- 英文考场答案
> A consensus mechanism is measured by its **performance and scalability**, the key non-functional metrics:
> - **Transaction throughput**: the **number of transactions per second (Tx/s)** the network can process, given by the formula below.
> - **Block confirmation time**: how long a new block must wait before it is confirmed, **= the number of blocks to wait × the block time** (seconds).
> - **Scalability**: the ability to support an **increasing load of transactions** and an **increasing number of nodes**.
>
> The throughput formula:
> $$
> \text{Transaction Throughput}=\frac{\text{Block Size (Bytes)}}{\text{Transaction Size (Bytes)}\times\text{Block Time (s)}}
> $$
>
> 要点：3 分对三个指标。
> 吞吐量越大越好，确认时间越短越好；吞吐量式子的分母用出块时间（block time，平均多久出一块），不是确认时间。

出处 [[L15 区块链共识 I#^l15-metrics|共识的性能指标]]；[[L15 区块链共识 I#^l15-throughput|第一个指标怎样算]]；[[L15 区块链共识 I#^l15-confirm|第二个指标怎样算]]

### 模拟卷 Q3(b)(iii)（3 分）

> To resist attacks, blockchain has unique working principles for data/transactions management.
> (iii) Suppose a blockchain network has a block size of 6 MBytes, transaction size of 80 Bytes, Block time is 200 seconds and it requires to wait for 20 blocks to confirm any new block. Calculate the average block confirmation time and transaction per second (throughput) of this blockchain network. [3 marks]

> [!example]- 英文考场答案
> Taking 1 MB = $10^6$ bytes:
> $$
> \text{Transaction Throughput}=\frac{\text{Block Size}}{\text{Transaction Size}\times\text{Block Time}}=\frac{6\times10^6\ \text{Bytes}}{80\ \text{Bytes}\times200\ \text{s}}
> $$
> $$
> \text{Transaction Throughput}=\frac{6\times10^6}{1.6\times10^4}=375\ \text{Tx/s}
> $$
> $$
> \text{Average Confirmation Time}=20\times200\ \text{s}=4000\ \text{s}
> $$
> Throughput = **375 Tx/s**; average block confirmation time = **4000 s**.
>
> 要点：官方评分三步各 1 分；官方答案印的 37.5 Tx/s 少乘了一个 10，每块装 $6\times10^6\div80=75\,000$ 笔、每 200 s 一块，$75\,000\div200=375$ Tx/s。
> 1 MB 取 $10^6$ B；若取 $2^{20}$ B，结果是 393.2 Tx/s。
> 确认时间 4000 s 只说明新块要等多久才算确认，不进吞吐量的式子。

出处 [[L15 区块链共识 I#^l15-throughput|吞吐量]]；[[L15 区块链共识 I#^l15-confirm|确认时间]]

## 23 Paxos 与 RAFT

考过：Paxos 完整提案的三个要素（2023 Q4(a)(i)、2025 Q4(b)(ii)，各 3 分）；画图说明 Paxos 的部署过程三次（2023 Q4(a)(ii)、2024 Q4(a)(ii)、2025 Q4(b)(iii)，各 3 分）；Paxos 的主要过程（模拟卷 Q4(a)(iii)，5 分）；RAFT 的三种角色与能否抵抗拜占庭故障（模拟卷 Q4(a)(v)，4 分）。
RAFT 一题的官方评分是三个角色各 1 分，能否抵抗拜占庭故障的判断 1 分。
Paxos 5 分一题的官方答案只有一句 "refer to the slides in lecture 16"，没有分点。

### Paxos 完整提案的三个要素（2023 Q4(a)(i)、2025 Q4(b)(ii)；各 3 分）

> Paxos is a fundamental consensus mechanism in distributed systems to reach an agreement by using a broadcast mechanism.
> (i) Indicate the three elements of a full proposal in Paxos. [3]

上面是 2023 卷的原题；2025 卷把引导句并进了小问：
> There are several mechanisms to enhance the blockchain system performance.
> (ii) Paxos is a fundamental consensus mechanism in distributed systems to reach an agreement by using a broadcast way. Indicate the three elements of a full proposal in Paxos. [3]

> [!example]- 英文考场答案
> A full proposal is the accept message sent by the proposer in phase 2, of the form **accept(n, v)**:
> 1. **accept**: the request asking the acceptors to accept this proposal; it is sent only after a **majority of acceptors have promised** proposal number $n$ in phase 1.
> 2. **n, the proposal number**: **globally unique** and **greater than any number used before** by the proposer; it is the number the acceptors promised.
> 3. **v, the proposed value**: the **value of the highest-numbered proposal** reported in the promises, or the **proposer's own value** if no promise carried an accepted proposal.
>
> The full proposal is created by the **proposer**, accepted by a majority of the **acceptors**, and the decided value is passed to the **learners**.
>
> 要点：full proposal 就是第二阶段的 accept(n, v)，三个要素是消息本身 accept、提案编号 n、提案值 v。
> 最后一句把三种角色也带上：万一阅卷按"提出、接受、学习"三方给分，这一句也能拿到。

出处 [[L16 区块链共识 II#^l16-full-proposal|完整提案]]；[[L16 区块链共识 II#^l16-paxos-diagram|Paxos 的两个阶段]]；[[L16 区块链共识 II#^l16-paxos-roles|Paxos 的三种角色]]

### 画图说明 Paxos 的部署过程（2023 Q4(a)(ii)、2024 Q4(a)(ii)、2025 Q4(b)(iii)；各 3 分）

> Paxos is a fundamental consensus mechanism in distributed systems to reach an agreement by using a broadcast mechanism.
> (ii) Draw a diagram to explain the process of deploying Paxos. [3]

上面是 2023 卷的原题，三卷的小问一字不差。
2024 卷是 Q4(a)(ii)、2025 卷是 Q4(b)(iii)，两卷的引导句都是 "There are several mechanisms to enhance the blockchain system performance."；2025 卷里这一问紧跟在三要素那一问 Q4(b)(ii) 后面。

> [!example]- 英文考场答案
> The message flow with one proposer, three acceptors and two learners; each horizontal line is a node, and time runs to the right:
> ![[L16 Paxos 流程图.png|720]]
> (Blue arrows: the proposer's requests; green arrows: the acceptors' replies to the proposer; purple arrows: the acceptors notifying the learners.)
> The short bar marked **wait for majority** is the moment the proposer has replies from a **majority (2 of the 3 acceptors)**: it goes on from there whether or not acceptor 3 replies, even if acceptor 3 has crashed.
> - **Roles**: the **proposer** proposes a value, the **acceptors** vote on it, and the **learners** learn the decided value; with $2f+1$ acceptors, $f$ failures are tolerated.
> - **Phase 1, prepare**: the proposer sends **prepare(n)** to the acceptors; an acceptor that has not promised a higher number **promises to ignore proposals numbered below n** and replies **promise(n)**, attaching any proposal it has already accepted.
> - **Phase 2, accept**: after promises from a **majority**, the proposer sends **accept(n, v)**; each acceptor accepts it unless it has promised a higher number, and replies **accepted(n, v)**; the acceptors also send accepted(n, v) to the **learners**.
>   Once a **majority has accepted, v is decided**.
>
> 要点：图上的得分元素：三种角色各一条横线（Proposer、Acceptor 1–3、Learner 1–2）；两个阶段各一来一回两种消息，Phase 1 是 prepare(n) 和 promise(n)，Phase 2 是 accept(n, v) 和 accepted(n, v)，每个阶段都等到多数（wait for majority）；接受者把 accepted(n, v) 也发给学习者，多数接受者接受了 v，v 就定了（v decided）。
> learning 算在第二阶段里，图上单独画成一栏、标着 Learn (part of Phase 2)，只是为了看得清楚。

出处 [[L16 区块链共识 II#^l16-paxos-diagram|Paxos 的流程图]]；[[L16 区块链共识 II#^l16-prepare|第一阶段]]；[[L16 区块链共识 II#^l16-accept|第二阶段]]

### 模拟卷 Q4(a)(iii)（5 分）

> Consensus is the key component of a blockchain system.
> (iii) Paxos is a fundamental consensus mechanism in distributed systems to reach an agreement by using a broadcast way. Explain the main process of Paxos, including the nodes and phases. [5 marks]

> [!example]- 英文考场答案
> 1. **Main idea**: Paxos reaches consensus on one value under **unreliable communication**: messages may be delayed, lost, out of order or duplicated, but not corrupted; nodes may crash and restart but are **not Byzantine**.
>    **A majority represents the whole**: to tolerate $f$ faulty acceptors, **$2f+1$ acceptors** are needed.
> 2. **Nodes (roles)**: the **proposer** handles client requests and proposes values (an elected proposer acts as the single leader); the **acceptors** accept or reject proposals according to the rules; the **learners** learn the agreed value.
>    One process may play all three roles.
> 3. **Phase 1, prepare**: the proposer chooses a **unique proposal number n**, larger than any it has used, and sends **prepare(n)** to a majority (or all) of the acceptors.
>    An acceptor that has not promised a higher number **promises to ignore proposals below n**, records n and replies **promise(n)**, attaching any proposal it has already accepted.
>    On a timeout the proposer retries with a higher n.
> 4. **Phase 2, accept**: after promises from a **majority**, the proposer sends **accept(n, v)**, where v is the **value of the highest-numbered accepted proposal** reported in the promises, or its own value if there is none.
>    An acceptor replies **accepted(n, v)** unless it has promised a higher number.
> 5. **Decision and learning**: when a **majority of acceptors have accepted** (n, v), **v is decided** and consensus is reached; the acceptors send accepted(n, v) to all the **learners** (learning is part of phase 2).
>
> 要点：官方答案没有分点，五条按题面的 nodes、phases 拆开对应 5 分：主要思想、角色、第一阶段、第二阶段、决定与学习。
> "画图说明 Paxos 的部署过程"那题的流程图同样适用于这一题。

出处 [[L16 区块链共识 II#^l16-paxos-idea|Paxos 的主要思想与适用场景]]；[[L16 区块链共识 II#^l16-paxos-roles|Paxos 的三种角色]]；[[L16 区块链共识 II#^l16-prepare|第一阶段]]；[[L16 区块链共识 II#^l16-accept|第二阶段]]

### 模拟卷 Q4(a)(v)（4 分）

> Consensus is the key component of a blockchain system.
> (v) List the three roles that the nodes can take in the RAFT consensus mechanism and indicate if the RAFT can resist Byzantine attacks/failures. [4 marks]

> [!example]- 英文考场答案
> - **Leader**: receives client requests, manages the replication of the log and communicates with the followers.
> - **Follower**: passive; only responds to remote procedure calls (RPCs) and never initiates communication.
> - **Candidate**: a node that is trying to become the leader by requesting votes, after an election timeout.
>
> RAFT **cannot resist Byzantine attacks/failures**: it assumes no Byzantine failures and only tolerates crash failures ($N\ge 2f+1$).
> Followers accept the leader's log entries without checking them, so a malicious leader could send different logs to different followers.
>
> 要点：官方评分：三个角色各 1 分，cannot 1 分。
> 理由那两句不在评分里，写上是为了说明 cannot 从哪来。

出处 [[L16 区块链共识 II#^l16-raft-roles|RAFT 的三种角色]]；[[L16 区块链共识 II#^l16-raft-byz|RAFT 与拜占庭故障]]；[[L17 区块链共识 III#^l17-compare|三种投票协议的对比]]

## 24 分片与链下交易

考过：分片三次（2024 Q4(a)(i)、2025 Q4(b)(i)，各 3 分；模拟卷 Q3(b)(v)，2 分）；链下交易两次（2023 Q4(b)(iii)、2024 Q4(a)(iii)，各 3 分）。
模拟卷分片一题的官方答案列了三条，任写两条，一条 1 分。
链下交易两题都是两问：这种技术是什么、为什么能提高交易容量。

### 分片技术及其好处（2024 Q4(a)(i)、2025 Q4(b)(i) 各 3 分；模拟卷 Q3(b)(v) 2 分）

> There are several mechanisms to enhance the blockchain system performance.
> (i) Explain the technology of sharding and the key benefit of this technology. [3]

上面是 2025 卷的原题；另两卷只问优点：
- 2024 Q4(a)（引导句与 2025 Q4(b) 相同）："(i) Explain the advantages of sharding." [3]
- 模拟卷 Q3(b)：引导句 "To resist attacks, blockchain has unique working principles for data/transactions management."；(v) "Explain the advantages of sharing." [2 marks]（sharing 是 sharding 的笔误）

> [!example]- 英文考场答案
> - **Sharding**: the blockchain **nodes are divided into multiple groups (shards)**, and each shard handles a certain amount of the transactions **in parallel**, instead of every node processing every transaction.
> - **Key benefit, greater transaction capacity**: the shards **work in parallel**, so the total throughput grows roughly with the **number of shards**; this removes the transaction-capacity bottleneck.
> - **High scalability**: adding nodes creates more shards, so the capacity **grows with the network** instead of the network slowing down.
> - **Low cost**: each node **processes and stores only its own shard's transactions**, which reduces its computing, storage and communication cost.
>
> Issues that sharding must handle: how the nodes keep a copy of the complete ledger, and how different shards communicate with each other.
>
> 要点：2025 版问"是什么 + 关键好处"，对应前两条；2024 版 3 分问优点，对应后三条；模拟卷 2 分，任两条优点。
> 最后一句是分片带来的新问题，不属于优点。

出处 [[L14 区块链工作原理（下）#^l14-sharding|分片]]；[[L14 区块链工作原理（下）#^l14-sharding-adv|分片的好处与最关键的一条]]；[[L14 区块链工作原理（下）#^l14-sharding-issues|分片要解决的问题]]

### 链下交易（2023 Q4(b)(iii)、2024 Q4(a)(iii)；各 3 分）

> Blockchain has unique working principles to record data/transactions.
> (iii) Explain off-chain transaction technology and why it can increase the transaction capacity of blockchain systems. [3]

上面是 2023 卷的原题；2024 卷 Q4(a)(iii) 的引导句是 "There are several mechanisms to enhance the blockchain system performance."，小问写作 "Explain off-chain transaction technology and analyse why it can increase the transaction capacity of blockchain systems." [3]

> [!example]- 英文考场答案
> - **Off-chain transactions**: transactions are **offloaded** from the main blockchain **to a side chain** (or a payment channel) built on top of it.
>   They are processed there, and only the results, or only their **hashes**, are **recorded on the main chain**; the other data are stored off-chain.
> - **Why the capacity increases**: the main chain handles only a limited number of transactions per second, because of the **limited block size**, the **block time** and the **consensus** on every block.
>   Off-chain transactions **do not take main-chain block space** and **do not wait for main-chain consensus**, and many of them are **settled by one on-chain record**, so far more transactions are handled in total.
> - Storing only hashes on the main chain also **keeps the ledger small**, within the storage of lightweight nodes.
>
> 要点：3 分里"是什么"占一点，"为什么"占两点。
> "为什么"的落点：主链的吞吐量被块大小、出块间隔和每一块的共识卡住，链下的交易不占主链区块，也不等主链出块和共识。

出处 [[L14 区块链工作原理（下）#^l14-capacity|交易容量受什么限制]]；[[L14 区块链工作原理（下）#^l14-offchain|链下交易]]；[[L14 区块链工作原理（下）#^l14-offchain-hash|数据存在链外]]；[[L14 区块链工作原理（下）#^l14-offchain-why|链下交易为什么能提高交易容量]]

## 25 无线网络中的共识

考过：去中心化（分布式）无线网络为什么难达成共识、用哪种共识（2023 Q3(b)(v) 4 分，2024 Q3(b)(v) 5 分）；中心化无线网络能否用区块链增强数据安全和用户隐私（2024 Q3(b)(iv)，2 分）。
这几题没有官方答案。
去中心化一题是两问：为什么难（why），用哪种并说明理由（which … and explain why）；中心化一题问能不能（analyse if），2 分落在结论和理由上。

### 去中心化无线网络为什么难达成共识（2023 Q3(b)(v) 4 分；2024 Q3(b)(v) 5 分）

> Consensus mechanism is a key element in blockchain systems, ensuring common agreements can be made in a distributed network.
> (v) For a decentralised wireless network, why it is hard to make a consensus for the wireless nodes? Discuss which consensus mechanism can be used in such a network and explain why. [5]

上面是 2024 卷的原题；2023 卷 Q3(b) 的引导句是 "The consensus mechanism is the key to blockchain systems reaching common agreements in a distributed network."，(v) 是 4 分，问的是 distributed wireless network，"make a consensus" 写作 "make an agreement"：
> (v) For a distributed wireless network, why it is hard to make an agreement for the wireless nodes? Discuss which consensus mechanism can be used in such a network and explain why. [4]

> [!example]- 英文考场答案
> **Why it is hard**: consensus needs several rounds of messages that every node receives in time, and a decentralised wireless network cannot guarantee this:
> - **Unreliable wireless channels**: fading, interference and collisions cause **message loss, delay and disorder**, so some nodes keep an **outdated copy of the ledger** (synchronisation problem).
> - **Limited spectrum and bandwidth**: consensus messages compete with user data, so many messages mean **high communication overhead and latency**.
> - **Mobility and limited resources**: nodes **join and leave frequently**, so the majority keeps changing, and devices have **limited energy, computing power and storage**.
> - **No guarantee of honesty**: some nodes may lie about the channel state (**Byzantine faults**).
>
> **Which mechanism**: **RAFT** (or Paxos) when the nodes are trusted, because it is designed for **unreliable, asynchronous communication**, needs only a **majority** to respond, replaces a lost leader by **leader election**, and is **lightweight** (**no mining**, about $2(N-1)$ messages per entry).
> If malicious nodes are expected, **PBFT** ($N\ge 3f+1$) is used **only within small groups**, because its messages grow with $N^2$, e.g. RAFT inside each group **whose nodes trust each other** and PBFT among the group leaders; **PoW is not suitable** (too much energy, slow blocks, forks).
>
> 要点：没有官方答案，结论可以有几种，和"为什么难"对得上就说得通：节点可信、只防崩溃时用 RAFT 或 Paxos；要防作恶时用 PBFT，但只在节点少的小组里用；PoW 排除。
> 组内节点互相信任、组和组之间不放心时，可以组内用 RAFT、组间用 PBFT；D2D 缓存方案里的两层区块链（子链 RAFT、主链 PBFT）用的就是这种分层。

出处 [[L18 区块链赋能的认知无线电网络#^l18-why-hard|无中心的网络为什么难达成共识]]；[[L18 区块链赋能的认知无线电网络#^l18-consensus-compare|几种共识的对比]]；[[L18 区块链赋能的认知无线电网络#^l18-which-consensus|选哪种共识]]

### 2024 Q3(b)(iv)（2 分）

> Consensus mechanism is a key element in blockchain systems, ensuring common agreements can be made in a distributed network.
> (iv) For a centralised wireless network, analyse if blockchain technology can be used to enhance data security and user privacy. [2]

> [!example]- 英文考场答案
> **Yes, to some extent**: the operator's central server is a **single point of failure and of trust**.
> - **Data security**: a **permissioned blockchain** kept by several base stations makes data and access records **immutable, tamper-evident and auditable**.
> - **User privacy**: users appear under **pseudonyms** (addresses), and only authorised nodes can read the ledger.
>
> However, the operator still controls the network, so the gain is limited and the **communication, storage and computing overhead** must be weighed against it.
>
> 要点：2 分题，结论加理由。
> 中心化网络本来就有一个可信的中心，区块链带来的主要是记录改不了、可审计、不再单点失效，加上假名带来的隐私；去中心化这一好处有限，最后一句的限制让 analyse 两面都有。

出处 [[L18 区块链赋能的认知无线电网络#^l18-centralised|有中心的无线网络]]；[[L11 分布式账本与区块链导论#^l11-features|九个特征]]；[[L12 区块链系统概览#^l12-access|准入权限]]

## 26 认知无线电、频谱共享与其他应用

考过：频谱共享的好处（2023、2025，各 2 分）；主用户与次用户（2025，2 分）；授权与非授权频谱（模拟卷，2 分）；避免接入碰撞的好处（2024 3 分，模拟卷 2 分）；没有区块链为什么难建立可信环境（2023，2 分）；区块链用于认知无线电的难点（2023、2025、模拟卷，各 2 分）；部署区块链的代价（2024，3 分）；设计题（2023、2024、2025，各 5 分）；其他应用（模拟卷，2 分）。
以上小问都出自四份卷的 Q4(c)，引导句都是 "Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme."
模拟卷 Q4(c) 前三小问的官方答案按条给分，一条 1 分，(i)、(iii) 列出可选的条目，任写够数即可；(iv) 的官方答案只说凡是需要可信数据交换的分布式系统都算。
设计题三年都考，2024 年起题面多了两句：识别、评估风险，并说明怎样用风险管理流程减缓风险。

### 频谱共享的好处（2023 Q4(c)(i)、2025 Q4(c)(i)；各 2 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (i) Why is spectrum sharing promising in wireless networks? [2]

上面是 2023 卷的原题；2025 卷问 "(i) What is the main benefit of spectrum sharing?" [2]

> [!example]- 英文考场答案
> - Radio **spectrum is a scarce and expensive natural resource** and demand keeps growing, but it is **allocated statically**, so much **licensed spectrum is under-utilised** (its use varies with time and location).
> - **Spectrum sharing** (dynamic spectrum access through cognitive radio) lets **secondary users** use licensed bands **when the primary users are idle**, without harmful interference.
>   Main benefit: **much higher spectrum utilisation**, i.e. more users and more capacity from the same spectrum, without buying new bands.
>
> 要点：2 分两点：频谱稀缺，却因静态分配而闲置；共享让闲置的频谱用起来。
> 2025 问 main benefit，对应第二条的"提高频谱利用率"；第一条说明频谱为什么闲着。

出处 [[L18 区块链赋能的认知无线电网络#^l18-static|频谱的分配方式]]；[[L18 区块链赋能的认知无线电网络#^l18-sharing|动态频谱接入与频谱共享]]

### 2025 Q4(c)(ii)（2 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (ii) In cognitive radio, explain the difference between primary users and secondary users. [2]

> [!example]- 英文考场答案
> - **Primary users (PUs)** are the **licensed users**: they hold the right to the licensed spectrum and **have priority**; they use the band whenever they need it and must be protected from interference.
> - **Secondary users (SUs)**, the CR nodes, are **unlicensed**: they may use the licensed spectrum **only when the PUs are not using it**, **must not cause harmful interference** to the PUs, and **must leave the band when a PU arrives**.
>
> 要点：2 分对两点，区别的核心是优先权：主用户随时可用；次用户只能用主用户空着的时候，主用户一来就让出。

出处 [[L18 区块链赋能的认知无线电网络#^l18-pu-su|主用户与次用户]]；[[L18 区块链赋能的认知无线电网络#^l18-licensed|授权频谱与非授权频谱]]

### 模拟卷 Q4(c)(ii)（2 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (ii) Explain licensed spectrum and unlicensed spectrum in a wireless radio system. [2 marks]

> [!example]- 英文考场答案
> - **Licensed spectrum** is **managed by the government** and can **only be used by licensed users** who buy it, e.g. telecom operators, who then serve their customers.
>   In cognitive radio these are the primary users; secondary users may use the band only when it is idle.
> - **Unlicensed spectrum** can be **used free of charge by anyone** at any time, e.g. the ISM (Industrial, Scientific and Medical) band used by Wi-Fi.
>
> 要点：官方评分："licensed spectrum can only be used by licensed users [1 mark], unlicensed spectrum can be used by everyone in the system [1 mark]"。

出处 [[L18 区块链赋能的认知无线电网络#^l18-licensed|授权频谱与非授权频谱]]；[[L18 区块链赋能的认知无线电网络#^l18-pu-su|主用户与次用户]]

### 避免用户接入碰撞的好处（2024 Q4(c)(i) 3 分；模拟卷 Q4(c)(i) 2 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (i) Explain the benefits of avoiding user access collisions happening in a wireless communication network. [3]

上面是 2024 卷的原题；模拟卷写作 "(i) List the **any two** benefits of avoiding user access collisions happening in a wireless communication network." [2 marks]

> [!example]- 英文考场答案
> A collision happens when two users transmit on the same channel at the same time: the packets are lost and must be retransmitted.
> Avoiding collisions therefore brings these benefits:
> - **Reduces energy consumption**: no energy is wasted on lost packets and retransmissions.
> - **Improves spectrum utilisation and system throughput**: the channel is not occupied by transmissions that deliver nothing.
> - **Reduces latency**: packets get through the first time, without waiting for retransmission.
> - Also **improves the connectivity** of the system.
>
> 要点：模拟卷官方答案的条目：Improve system throughput、Improve spectrum utilization、Reduce latency、Reduce energy consumption、Improve the connectivity of the system，一条 1 分（官方答案里的 throughout 是 throughput 的笔误）。
> 2024 年 3 分对前三条。

出处 [[L18 区块链赋能的认知无线电网络#^l18-collision-benefits|避免碰撞的好处]]；[[L18 区块链赋能的认知无线电网络#^l18-four-steps|区块链避免碰撞的四步]]

### 2023 Q4(c)(ii)（2 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (ii) Why is establishing a trusted environment for spectrum sharing difficult without involving blockchain technology? [2]

> [!example]- 英文考场答案
> - Without blockchain, spectrum sharing relies on a **central entity** (spectrum regulator or broker) to **validate transactions and monitor spectrum access**.
>   Every user must **trust this third party**, every trade must **wait for its permission** (slow), and it is a **single point of failure** and a **target of DoS attacks**.
> - The users **do not trust each other** (PUs and SUs belong to different operators and owners).
>   Without an **immutable, shared ledger with non-repudiation**, the records of who used which channel and who paid can be **modified or denied**, so cheating, such as using spectrum without paying, cannot be proven.
>
> 要点：两点：靠中心实体（要信任它、慢、单点失效）；参与方互不信任，又没有改不了、赖不掉的共享记录。
> 反过来看，就是区块链给认知无线电的六项好处：没有中心实体、不可篡改、可用性、抗拒绝服务、不可否认、智能合约。

出处 [[L18 区块链赋能的认知无线电网络#^l18-no-trust|没有区块链，信任从哪来]]；[[L18 区块链赋能的认知无线电网络#^l18-how-helps|区块链能帮什么]]；[[L18 区块链赋能的认知无线电网络#^l18-six-benefits|六项好处]]

### 区块链用于认知无线电的难点（2023 Q4(c)(iii)、2025 Q4(c)(iii)、模拟卷 Q4(c)(iii)；各 2 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (iii) Why it is challenging to use blockchain technology in cognitive radio networks. [2]

上面是 2023 卷的原题；另两卷：
- 2025："(iii) Analyse the challenges of involving blockchain technology to establish a trusted spectrum-sharing and trading scheme." [2]
- 模拟卷："(iii) List **any two** challenges of using blockchain technology into cognitive radio networks." [2 marks]

> [!example]- 英文考场答案
> - **High communication overhead**: wireless channels **already have limited capacity**, yet transactions, blocks and consensus messages must be broadcast over them; new spectrum access methods may be needed.
> - **High memory overhead**: every node keeps a **local copy of the ledger**, but **mobile CR devices lack memory**.
> - **Ownership and management**: it is unclear **who owns and manages the ledger** (the spectrum broker?), **how nodes join and leave the network**, and **which consensus protocol** is feasible.
>   Mining-type consensus also consumes **high computing resources** on battery devices.
>
> 要点：模拟卷官方答案五条任两条，一条 1 分：High communication overhead、High memory overhead、High computing resource consumed、How nodes join and leave the blockchain network、The ownership of the ledger。

出处 [[L18 区块链赋能的认知无线电网络#^l18-governance|把区块链放进无线网的难处]]；[[L18 区块链赋能的认知无线电网络#^l18-overheads|部署区块链的代价]]

### 2024 Q4(c)(ii)（3 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (ii) Analyse the cost of deploying a blockchain system for spectrum sharing in wireless networks. [3]

> [!example]- 英文考场答案
> - **Communication cost**: every transaction, block and consensus message must be broadcast over the **limited wireless spectrum**, competing with user data; voting protocols such as PBFT exchange messages between every pair of nodes in the prepare and commit phases.
> - **Storage cost**: each full node keeps a **copy of the whole ledger, which keeps growing**; memory-limited mobile devices can hardly afford it.
> - **Computing and energy cost**: **signing and verifying** transactions and running the consensus, especially **PoW mining**, consume computing power and battery energy.
> - These costs also add **latency**: a spectrum lease takes effect only after consensus and confirmation, which slows down dynamic spectrum access.
>
> 要点：三种开销各 1 分（通信、存储、计算与能耗），和"区块链用于认知无线电的难点"那题的前三条是同一组。
> 时延是这三种开销的后果，作为补充。

出处 [[L18 区块链赋能的认知无线电网络#^l18-overheads|部署区块链的代价]]；[[L17 区块链共识 III#^l17-msg-count|一个请求要多少条消息]]

### 为认知无线电网络设计区块链系统（2023 Q4(c)(iv)、2024 Q4(c)(iii)、2025 Q4(c)(iv)；各 5 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (iv) Design a practical blockchain system for cognitive radio networks. (The participant nodes should be defined, and the consensus mechanism used should be explained, the smart contract should be discussed if needed, etc.) As part of your design, identify and evaluate the potential risks (uncertainties) that may arise in the system. Explain how you would use a risk management process to mitigate these risks. [5]

上面是 2025 卷的原题。
2024 卷 Q4(c)(iii) 只有标点和冠词不同：
> (iii) Design a practical blockchain system for cognitive radio networks. The participant nodes should be defined and the consensus mechanism used should be explained. Smart contract should be discussed if needed, etc. As part of your design, identify and evaluate the potential risks (uncertainties) that may arise in the system. Explain how you would use a risk management process to mitigate these risks. [5]

2023 卷 Q4(c)(iv) 没有风险那两句：
> (iv) Design a practical blockchain system for cognitive radio networks. The participant nodes should be defined and the consensus mechanism used should be explained. Smart contract should be discussed if needed, etc. [5]

> [!example]- 英文考场答案
> **System**: a **consortium (permissioned) blockchain** records the spectrum leases and payments between primary users (PUs) and secondary users (SUs), so spectrum is traded **without a central regulator or broker**.
> The system and the four steps of one spectrum lease:
> ![[Q 认知无线电区块链系统.png|640]]
> (Blue: validators; green: secondary users; amber: smart contract; grey: regulator and ledger; dashed grey arrows: certificates.)
> **Steps**: ① an SU sends a **signed request**; ② the validators run the **smart contract**; ③ they agree on a **new block by PBFT**; ④ the **allocation is broadcast**.
>
> **1. Participant nodes**: PU base stations are **full nodes and validators**; SUs are **lightweight nodes** that **sense idle channels**; a **regulator issues certificates** and **audits** the ledger.
>
> **2. Consensus: PBFT** among the **few, known** validators: the primary validator proposes a block (**pre-prepare**), then **prepare** and **commit** rounds follow, and the block is **final after $2f+1$ matching commits**, with no forks and **no mining**; PBFT **tolerates $f$ malicious validators when $N\ge 3f+1$**.
>
> **3. Smart contract**: **match** a request with an **idle channel**, hold a **deposit**, **pay the PU**, **record the lease**, **revoke** it **when the PU returns** and **penalise** violations.
>
> **4. Risks**, scored as **likelihood × impact** (each 1–3; 6–9 High, 3–4 Medium, 1–2 Low), with the main control after each arrow:
> - **a PU returns before consensus finishes**, so an SU interferes: $3\times3=9$, **High** → the SU **stops at once on sensing a PU**;
> - **false sensing reports or fake identities**: $2\times3=6$, **High** → **certificates and deposits**;
> - **privacy leakage** (where and when an SU used spectrum): $2\times2=4$, **Medium** → **pseudonyms**.
>
> **5. Risk management**, a cycle: **identify** → **assess** → **prioritise** (High first) → **mitigate**, i.e. **reduce the likelihood or the impact** to an **acceptable level** with the controls above → **monitor and review**.
>
> 要点：2023 版的题面对应第 1–3 部分；2024、2025 版题面多了风险两句，对应第 4、5 部分。
> 英文正文约 260 词（不算图例），照每分钟 20–25 词手写约 10–13 分钟，画图另算；四条风险的完整评估表、智能合约管的五件事在出处链到的讲义里。
> 认知无线电里最大的不确定性是主用户什么时候回来，所以第一条风险把"主用户突然回来"和共识的时延放在一起：次用户一感知到主用户就先停发，不等共识，账本事后再记。
> 风险 = 可能性 × 影响、把风险降到可接受的程度而不是降到零、控制措施分"降可能性"和"降影响"两类，这三条都出自前半讲风险的部分。

出处 [[L18 区块链赋能的认知无线电网络#^l18-design-nodes|设计：参与节点]]；[[L18 区块链赋能的认知无线电网络#^l18-design-contract|设计：智能合约]]；[[L18 区块链赋能的认知无线电网络#^l18-design-risks|设计：风险评估]]；[[L18 区块链赋能的认知无线电网络#^l18-risk-process|设计：风险管理流程]]

### 模拟卷 Q4(c)(iv)（2 分）

> Applying blockchain to wireless cognitive radio is promising to establish a trusted spectrum sharing scheme.
> (iv) List **any other two** potential blockchain-enabled applications. [2 marks]

> [!example]- 英文考场答案
> - **Connected and autonomous vehicles (safe driving)**: vehicles and roadside units share driving data that must not be tampered with; a blockchain with BFT-DPoS consensus (Byzantine fault tolerance-based delegated proof of stake) protects the data used to assess safe driving.
> - **D2D caching networks**: nearby devices cache popular content for each other and jointly train the caching model by **federated learning**; a two-layer blockchain (RAFT in the sub-chains, PBFT in the main chain) verifies and stores the model updates.
> - Also: **cryptocurrency**, **food supply chain** traceability, **smart grid**.
>
> 要点：官方答案："any distributed systems requiring trusted data exchange should be accepted, such as smart grid, autonomous driving, cryptocurrency, food supply chain system, etc."
> 题目说 other，指认知无线电以外的应用。

出处 [[L18 区块链赋能的认知无线电网络#^l18-other-apps|区块链的其他应用]]；[[L19 区块链应用：网联自动驾驶#^l19-challenges|L19 讲的应用]]；[[L20 区块链应用：D2D 缓存#^l20-steps|L20 讲的应用]]
