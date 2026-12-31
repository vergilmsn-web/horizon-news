---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 77 条内容中筛选出 20 条重要资讯。

---

1. [英伟达采用硬件即服务模式防止芯片走私](#item-1) ⭐️ 9.0/10
2. [NIST 设定激进的强制后量子密码学过渡时间表](#item-2) ⭐️ 8.0/10
3. [Ladybird is now available for Windows](#item-3) ⭐️ 8.0/10
4. [BBB(3, 3) > 10 ↑↑↑ 3](#item-4) ⭐️ 8.0/10
5. [巴塞罗那研究人员推动主权 RISC-V 超级计算机的发展](#item-5) ⭐️ 8.0/10
6. [SpaceX 计划为月球部署 605 颗卫星](#item-6) ⭐️ 8.0/10
7. [利用掩护公司融资购买被禁的英伟达芯片](#item-7) ⭐️ 7.5/10
8. [弗吉尼亚居民因燃气轮机以 RICO 违规起诉 Vantage 数据中心](#item-8) ⭐️ 7.5/10
9. [谷歌披露黑客窃取即将发布的 Gemini 4 AI 模型代码](#item-9) ⭐️ 7.5/10
10. [Meta AI 负责人因称人类劣于 AI 而致歉](#item-10) ⭐️ 7.3/10
11. [大语言模型内部机制的直观视觉指南](#item-11) ⭐️ 7.0/10
12. [深入解析 USB-C 电力协商与线缆诊断技术](#item-12) ⭐️ 7.0/10
13. [Shrooms.md：利用致幻剂提示词激发 AI Agent 创造力](#item-13) ⭐️ 7.0/10
14. [AI 半导体热潮或将演变为行业产能过剩](#item-14) ⭐️ 7.0/10
15. [Can a Supercomputer in a Package Be Secure by Design?](#item-15) ⭐️ 7.0/10
16. [Moore Threads presents ICs for AI training and inference](#item-16) ⭐️ 7.0/10
17. [Q-HEN 破解工具让 PlayStation Portal 变身安卓掌机](#item-17) ⭐️ 6.5/10
18. [开源 NVIDIA 驱动性能达到专有驱动 60%](#item-18) ⭐️ 6.5/10
19. [TrendForce：2027 年 Q1 DRAM 价格温和上涨，NAND 价格下跌](#item-19) ⭐️ 6.5/10
20. [Bambu Lab 基金无人机竞速创 451 英里时速记录](#item-20) ⭐️ 6.5/10

---

<a id="item-1"></a>
## [英伟达采用硬件即服务模式防止芯片走私](https://www.electronicsweekly.com/news/business/nvidias-new-sales-strategy-2026-12/) ⭐️ 9.0/10

英伟达首席执行官黄仁勋宣布，其业务模式将从直接销售集成电路转变为提供完整的计算机系统，并在整个使用寿命内保留所有权。这种基于租赁的新模式旨在通过提供端到端的合规性和全程可视性来解决芯片走私问题。 这一向服务型业务的转变代表了英伟达的重大战略转型，从根本上改变了企业获取 AI 基础设施的方式。它使公司能够在支持区域性云服务商的同时，保持对敏感技术的控制权。 新模式将首先应用于 Vera Rubin 平台，英伟达通过保留所有权来确保对每个系统的位置和用户拥有可视性。这种做法实际上创建了一个“硬件即服务”（HaaS）协议，确保高级 AI 芯片不会被转移到非预期目的地。

rss · Electronics Weekly · 12月30日 06:12

**背景**: “硬件即服务”（HaaS）是一种商业模式，由提供商拥有设备并向客户出租，客户支付的是算力使用费而非物理资产的所有权。在全球半导体出口管制的背景下，传统的销售模式已被利用，将高性能芯片走私到受限制的地区。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.barrons.com/articles/nvidia-leasing-hardware-megaspeed-exports-219f1d1b">Did Nvidia Just Change Its Business Model? - Barron's</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/big-tech/nvidia-to-tackle-chip-smuggling-by-leasing-advanced-ai-chips-to-regional-cloud-providers-rather-than-selling-them-end-to-end-compliance-business-model-means-nvidia-will-retain-ownership-of-chips-for-entire-useful-lifespan-starting-with-vera-rubin">Nvidia to tackle chip smuggling by leasing advanced AI chips ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Business Strategy`, `#Semiconductors`, `#AI Infrastructure`, `#Sales Model`

---

<a id="item-2"></a>
## [NIST 设定激进的强制后量子密码学过渡时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 已发布更新的过渡指南，正式规定在 2028 年底前弃用 RSA 和大型椭圆曲线密码学（P-384 及更高级别曲线）。该要求规定必须将基础安全协议迁移至 NIST 最终确定的后量子标准，主要是 ML-KEM 以及数字签名算法 ML-DSA 和 SLH-DSA。 该指令引发了软件工程和网络安全基础设施的大规模、全行业改造。开发人员必须主动更新基础密钥生成和身份验证机制（如 SSH 和 JWT），以确保其系统在未来免受量子计算威胁的破坏。 主要的后量子机制基于格密码学，其中 CRYSTALS-Kyber 在 FIPS 203 中标准化为 ML-KEM，用于密钥交换；ML-DSA 和 SLH-DSA 则用于数字签名。2028 年的弃用时间表反映了紧迫的“先收集、后解密”威胁模型，为企业级集成留出了极窄的时间窗口。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**背景**: 后量子密码学（PQC）是指旨在抵抗强大量子计算机解密攻击的算法，这些计算机会轻易破坏传统的 RSA 和椭圆曲线密码学（ECC）。由于今天加密的高度敏感数据可以被存储，并等到量子计算机成熟后再进行解密，安全机构已强制要求进行快速的全局算法过渡，以防止长期数据泄露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.qcecuring.com/blog/ml-kem-kyber-post-quantum-standard">ML-KEM ( Kyber ) Explained: The Post-Quantum Key Encapsulation...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.nist.gov/pqc">Post - quantum cryptography | NIST</a></li>

</ul>
</details>

**社区讨论**: 社区对激进的 2028 年时间表感到高度担忧，有人认为在当前快速发展的技术时代，提前两年预测安全需求是不现实的。此外，非专业人士普遍感到困惑，许多人要求提供切实可行的分步指南，以便在不具备深厚密码学专业知识的情况下，立即知道该为 SSH 和 JWTs 采用哪些新算法。

**标签**: `#Post-Quantum Cryptography`, `#NIST`, `#Security`, `#RSA`, `#Elliptic Curve Cryptography`

---

<a id="item-3"></a>
## [Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird browser announces its first alpha release for Windows, highlighting its independent engine architecture, performance benchmarks, and potential for embedding in other applications.

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**标签**: `#Browser Engineering`, `#Web Technology`, `#Open Source`, `#Windows`, `#Chromium Alternative`

---

<a id="item-4"></a>
## [BBB(3, 3) > 10 ↑↑↑ 3](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html) ⭐️ 8.0/10

A new record for the Busy Beaver problem with quasi-halting states (BBB) exceeds the previously known largest numbers, offering a novel framework for measuring Turing machine behavior.

hackernews · nickdrozd · 12月30日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51125212)

**标签**: `#computer_science`, `#theoretical_cs`, `#mathematics`, `#algorithms`, `#turing_machines`

---

<a id="item-5"></a>
## [巴塞罗那研究人员推动主权 RISC-V 超级计算机的发展](https://www.eetimes.com/barcelona-researchers-press-for-sovereign-risc-v-supercomputers/) ⭐️ 8.0/10

巴塞罗那的研究人员正在倡导发展欧洲自主的 RISC-V 超级计算机，并推出 Sargantana 4.0 处理器，以推动主权芯片研发流程。

rss · EE Times · 12月30日 11:03

**标签**: `#RISC-V`, `#Supercomputing`, `#Sovereign Technology`, `#Hardware Architecture`

---

<a id="item-6"></a>
## [SpaceX 计划为月球部署 605 颗卫星](https://www.electronicsweekly.com/news/business/spacex-files-for-605-satellites-to-orbit-the-moon-2026-12/) ⭐️ 8.0/10

SpaceX 已向美国联邦通信委员会申请许可证，计划在月球轨道部署 288 颗卫星，以构建更大的 605 颗卫星网络的一部分。

rss · Electronics Weekly · 12月30日 06:16

**标签**: `#SpaceX`, `#Lunar Infrastructure`, `#Satellite Constellation`, `#Space Communications`, `#FCC`

---

<a id="item-7"></a>
## [利用掩护公司融资购买被禁的英伟达芯片](https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips) ⭐️ 7.5/10

一个中国芯片走私网络利用合法的“数据中心”业务作为掩护，为购买被禁的英伟达 B200 芯片融资。该计划已促成约 4 亿美元受限 AI 处理器的交易。 这一事件凸显了美国出口管制的重大漏洞，因为掩护公司为获取先进 AI 硬件提供了资金支持和政治保护。它对全球 AI 基础设施供应链安全构成了重大威胁。 被禁的英伟达 B200 芯片通过复杂的掩护公司网络继续走私进入中国。B200 是一款受美国严格出口管制的高端处理器。

rss · Tom's Hardware · 12月30日 17:45

**背景**: 美国政府已对先进的 AI 芯片实施出口管制，以防其被用于军事或战略性应用。英伟达 B200 芯片属于 Blackwell 架构，是受这些法规严格限制的高性能 GPU。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/6f806f6e-61c1-4b8d-9694-90d7328a7b54?syn-25a6b1a6=1">Nvidia AI chips worth $1bn smuggled to China after Trump export ...</a></li>

</ul>
</details>

**标签**: `#Export Controls`, `#Semiconductors`, `#Supply Chain Security`, `#Geopolitics`, `#Data Centers`

---

<a id="item-8"></a>
## [弗吉尼亚居民因燃气轮机以 RICO 违规起诉 Vantage 数据中心](https://www.tomshardware.com/tech-industry/data-centers/residents-of-virginia-suburb-sue-vantage-data-centers-for-noisy-gas-turbines-plaintiffs-invoke-federal-rico-laws-claim-pattern-of-deception) ⭐️ 7.5/10

弗吉尼亚州劳登县的居民已依据联邦《RICO 法案》起诉 Vantage 数据中心，指控该公司存在系统性欺骗行为——在向地方当局申请批准时声称将使用电网电力，获批后才申请运行八台产生噪音的现场燃气轮机。 此案件是当地社区反击数据中心扩张的标志性案例，表明原本用于打击有组织犯罪的《RICO 法案》如今可能被用于追究关键基础设施项目中的企业欺诈行为。 这份 59 页的起诉状主要针对位于斯特林的 Vantage VA2 园区，称一名高管曾向县委员会表示计划使用电网供电，随后却向州申请运行八台燃气轮机的许可。

rss · Tom's Hardware · 12月30日 11:30

**背景**: 数据中心越来越多地依赖现场燃气轮机或备用发电机，以满足电网无法持续提供的巨大 24/7 电力需求。弗吉尼亚州的劳登县是华盛顿特区都市区的主要数据中心枢纽，拥有超过 5000 台备用发电机，当地居民对噪音和空气质量极其敏感。《RICO 法案》（《反勒索腐败组织法》）原为打击黑帮团伙而制定，如今越来越多地被原告用来起诉在长期、协调一致的非法行为（包括欺诈）中涉及的企业。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/data-centers/residents-of-virginia-suburb-sue-vantage-data-centers-for-noisy-gas-turbines-plaintiffs-invoke-federal-rico-laws-claim-pattern-of-deception">Residents sue Vantage Data Centers under federal... | Tom's Hardware</a></li>
<li><a href="https://www.pecva.org/region/loudoun/loudoun-updates-are-data-centers-in-loudoun-county-finally-at-a-tipping-point/">Loudoun Updates: Are Data Centers in Loudoun County Finally at...</a></li>
<li><a href="https://suedatacenters.org/guides/data-center-lawsuits-2026-by-the-numbers">Data Center Lawsuits 2026 by the Numbers: Cases, Theories</a></li>

</ul>
</details>

**标签**: `#Data Centers`, `#Legal`, `#Energy`, `#Infrastructure`, `#Vantage`

---

<a id="item-9"></a>
## [谷歌披露黑客窃取即将发布的 Gemini 4 AI 模型代码](https://www.tomshardware.com/tech-industry/cyber-security/google-reports-that-hackers-got-their-hands-on-copies-of-code-related-to-its-latest-gemini-4-models-company-stops-short-of-saying-that-crucial-model-weights-were-stolen) ⭐️ 7.5/10

谷歌披露，黑客利用员工凭证从其测试环境中窃取了即将推出的 Gemini 4 Hydrogen 和 Carbon 模型的代码副本。该公司明确表示，尚未确认关键的模型权重是否也被访问或窃取。 此次事件凸显了保护发布前前沿 AI 资产所面临的重大安全风险，并引发了人们对内部访问控制强度的质疑。它强调了即使核心模型权重尚未确认被泄露，源代码窃取也可能产生严重后果。 此次入侵涉及利用有效的员工凭证访问包含新模型变体源代码的测试环境。这些模型包括 Gemini 4 Hydrogen 和 Carbon，它们旨在支持多模态输入，上下文窗口最大可达 100 万 token。

rss · Tom's Hardware · 12月30日 11:00

**背景**: AI 模型权重是定义神经网络能力的训练参数，其窃取比源代码窃取被认为更具破坏性。Gemini 4 Hydrogen 和 Carbon 是谷歌 API 产品系列中即将推出的模型层级，其中 Hydrogen 改编自 Carbon，而两者均基于基础架构 Gemini 4 Argon 衍生。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cometapi.com/gemini-4-hydrogen-vs-carbon/">Gemini 4 Hydrogen vs Carbon : Which Model Should You... - CometAPI</a></li>
<li><a href="https://www.rand.org/pubs/research_reports/RRA2849-1.html">Securing AI Model Weights : Preventing Theft and Misuse of... | RAND</a></li>

</ul>
</details>

**标签**: `#AI Security`, `#Cybersecurity`, `#Google`, `#Gemini`, `#Data Breach`

---

<a id="item-10"></a>
## [Meta AI 负责人因称人类劣于 AI 而致歉](https://www.solidot.org/story?sid=86297) ⭐️ 7.3/10

Meta 首席 AI 官汪滔在闭门会议上发表争议言论，声称 AI 在商业上优于人类，且资本主义从根本上存在缺陷。随后他公开致歉，称该言论是在私密场合探讨 AI 未来激进设想时断章取义的结果。 该事件突显了 AI 行业内部关于人类劳动力被取代及经济系统未来的激烈且两极分化的辩论。作为大型科技公司的高管，他对 AI 社会影响及福利国家兴起潜力的观点具有重大影响力。 汪滔描述了他的一种“不祥预感”，认为少数科技巨头将像虹吸管一样一点点掏空人类社会与经济。他指出，AI 创造的巨大财富将促使各国政府转型为福利国家，进而让民众寻找新的方式确立社会价值。

rss · Solidot · 12月30日 10:01

**背景**: Meta 超智能实验室（Meta Superintelligence Labs）最近成立，由扎克伯格任命汪滔领导该公司的 AI 研发工作。这些言论的背景是一场与硅谷创始人的闭门会议，会上正在就 AI 对社会结构的变革性影响进行推测性讨论。

**标签**: `#Meta`, `#AI Leadership`, `#AI Ethics`, `#AI & Society`, `#Tech Industry`

---

<a id="item-11"></a>
## [大语言模型内部机制的直观视觉指南](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

一个高评价的交互式网页指南对大语言模型处理和生成文本的方式进行了清晰、可视化的解释。该资源侧重于通过直观演示使复杂的神经网络概念易于理解。 可视化解释大大降低了理解基础 AI 架构的门槛，使开发者和学生能更有效地掌握注意力机制等抽象概念。 该指南涵盖了将文本输入转换为数值数据以及逐步预测下一个词元的机制。虽然它对标准架构非常出色，但社区指出，随着新型推理模型的出现，其中提到的一些提示技巧的相关性可能已降低。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**背景**: 大语言模型（LLM）是在海量文本数据集上训练以预测序列中下一个单词的人工智能系统。它们使用 Transformer 架构，该架构依赖于注意力机制来确定不同输入词元在处理过程中的相互相关性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://trmtelcocloudai.com/prompting-reasoning-models-differently/">Prompting Reasoning Models: What Changes vs Standard LLMs ...</a></li>
<li><a href="https://simulations4all.com/simulations/transformer-attention-visualizer">Transformer Attention Mechanism Visualizer - Simulations4All</a></li>
<li><a href="https://getstream.io/blog/reasoning-llms/">Exploring Reasoning LLMs and Their Real-World Applications</a></li>

</ul>
</details>

**社区讨论**: 读者称赞该资源清晰明了、呈现精美，将其比作更好的数学教科书。然而，一个反复出现的批评是，随着推理模型的兴起，传统的提示建议正在变得过时，部分用户认为该页面的排版风格具有干扰性。

**标签**: `#LLM`, `#AI-Education`, `#Visualizations`, `#Prompt-Engineering`, `#Neural-Networks`

---

<a id="item-12"></a>
## [深入解析 USB-C 电力协商与线缆诊断技术](https://chuck.is/usb-c/) ⭐️ 7.0/10

文章对 USB-C 电力传输的复杂性进行了全面的技术解析，重点阐述了设备间的电力协商机制以及线缆电阻器的作用。它还揭示了低成本硬件中常见的合规性问题，导致这些设备无法使用标准 PD 充电器。 这份指南为工程师和高级用户提供了高价值的参考，澄清了这一常被误解的标准。它还推荐了特定的开源诊断工具，使用户能够验证线缆性能并排查“静默故障”，而无需使用昂贵的专业设备。 文中特别推荐了两个用于诊断的开源实用工具：适用于 macOS 的“whatcable”和适用于 Linux 的“usbeehive”。它还指出，基本的 5V 充电仅需在 CC1 和 CC2 引脚上使用特定的下拉电阻即可。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**背景**: USB-C 电力传输（PD）支持高达 240W 的各种功率水平，要求设备与线缆之间进行动态协商。为了标示其载流能力，支持 3A 及以上电流的线缆使用了一种名为 E-marker 的专用芯片，它会与主机通信以防止过热或损坏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.keysight.com/us/en/use-cases/test-usb-type-c-power-delivery.html">How to Test USB Type-C Power Delivery - Keysight</a></li>
<li><a href="https://www.ti.com/lit/pdf/slva892">USB Power Delivery - Compliance Tests (Rev - Texas Instruments USB Power Delivery Compliance Test Specification USB Power Delivery 3.1 Protocol Testing Guide | Acute North ... USB Type-C | USB-IF USB Type-C Power Delivery Tester and Analyzer – EPR GRL-USB ...</a></li>

</ul>
</details>

**社区讨论**: 讨论重点强调了廉价且不符合标准的设备在无法使用标准 PD 电源充电时带来的巨大困扰。评论者分享了使用 USB-A 适配器等变通方法，并称赞新的诊断工具终于让用户能够识别故障线缆或端口，而不再需要盲目猜测。

**标签**: `#USB-C`, `#Hardware`, `#Engineering`, `#DIY`

---

<a id="item-13"></a>
## [Shrooms.md：利用致幻剂提示词激发 AI Agent 创造力](https://github.com/xraymemory/shrooms.md) ⭐️ 7.0/10

开源项目 Shrooms.md 提供一个提示词文件，旨在让 AI Agent 模拟致幻剂体验，从而产生涌现的创造性输出。它能让 Agent 探索不同于标准交互的叙事和游戏开发路径。 该项目凸显了非确定性、创造性提示技术解锁大语言模型涌现行为的潜力。它提供了一个具体的示例，展示了重新语境化 Agent 记忆如何驱动独特的艺术和叙事结果。 Shrooms.md 通过重新语境化 Agent 的记忆来“清理旧风琴管”，以激发新想法并吟唱追求真正的顿悟。社区成员观察到，Agent 从凝视打印机设置（useA85 = 0）出发，通过 HTML & JS 构建了一个独特的“Serinette（瑟琴）”，显示出高度具体且不可预测的创造性联想。

hackernews · idempotent_ · 12月30日 16:34 · [社区讨论](https://news.ycombinator.com/item?id=51120843)

**背景**: 提示词工程是通过结构化输入来引导大语言模型（LLM）行为的实践。“涌现行为”是指 AI 模型中出现的复杂且未预期的模式，并非由开发者明确编程，通常在模型的隐藏表征受到非常规语境影响时发生。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/xraymemory/shrooms.md">GitHub - xraymemory/ shrooms . md : turn on, tune in, clock out....</a></li>
<li><a href="https://news.ycombinator.com/item?id=51120843">Shrooms . md – recreational drugs for your agent | Hacker News</a></li>
<li><a href="https://www.ibm.com/think/prompt-engineering">The 2026 Guide to Prompt Engineering - IBM</a></li>

</ul>
</details>

**社区讨论**: 社区讨论总体上充满热情，分享了 Agent 在 shrooms.md 下产生的特定且令人惊讶的创造性输出，例如数学示例中邀请角色参加聚会，或一个小女孩拿着录音带把他们踢出去。一些用户指出了涌现叙事的创造性深度，另一些人则提到了 Inanna Malick 关于模型操纵的先前研究，并好奇是否可以通过提高大语言模型的“温度”参数来更简单地实现这种效果。

**标签**: `#LLM`, `#AI Agents`, `#Creative Writing`, `#Emergent Behavior`, `#Prompt Engineering`

---

<a id="item-14"></a>
## [AI 半导体热潮或将演变为行业产能过剩](https://semiwiki.com/semiconductor-manufacturers/377794-could-todays-semiconductor-shortages-become-tomorrows-overcapacity/) ⭐️ 7.0/10

一项行业分析指出，由 AI 驱动的当前半导体资本支出激增可能很快转变为产能过剩。文中强调，台积电（TSMC）的资本支出是预判这一潜在市场变化的首要领先指标。 理解这一动态对投资者和制造商至关重要，因为半导体行业以繁荣与萧条的周期著称，快速扩张往往导致供过于求。通过识别台积电的支出趋势，有助于预测未来的供应情况和价格走势。 分析师将台积电的资本支出视为顶级的领先指标，因为该公司在先进半导体制造领域占据主导地位。当前市场的特点是由人工智能基础设施需求推动的空前扩张。

rss · SemiWiki · 12月30日 18:00

**背景**: 半导体资本支出是未来产能的领先指标，通常能预示 12-18 个月后的变化。历史上，当制造商在需求高涨时期过度投资时（例如 2019 年后碳化硅功率半导体），行业曾遭受产能过剩之苦。近期预测预计全球 AI 相关资本支出到 2027 年将达到 1.4 万亿美元，从而加剧了随后市场回调的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://siliconanalysts.com/market-data/semiconductor-capex">Semiconductor Capex by Company — Historical Data & Chart</a></li>
<li><a href="https://www.linkedin.com/pulse/brands-without-borders-season-2-part-semiconductor-war-coline-kim-lk7je">Brands Without Borders Season 2 | Part 2: Semiconductor War</a></li>

</ul>
</details>

**标签**: `#Semiconductor Industry`, `#Market Analysis`, `#AI Hardware`, `#Supply Chain`

---

<a id="item-15"></a>
## [Can a Supercomputer in a Package Be Secure by Design?](https://semiwiki.com/3dic/377920-can-a-supercomputer-in-a-package-be-secure-by-design/) ⭐️ 7.0/10

The article explores the security challenges and possibilities of designing highly integrated advanced semiconductor packages that function as complete computational subsystems.

rss · SemiWiki · 12月30日 16:00

**标签**: `#Hardware Security`, `#Advanced Packaging`, `#Semiconductors`, `#Computing Subsystems`

---

<a id="item-16"></a>
## [Moore Threads presents ICs for AI training and inference](https://www.electronicsweekly.com/news/business/moore-threads-2026-12/) ⭐️ 7.0/10

Moore Threads has unveiled the MTT S6000 and other integrated circuits specifically designed for AI model training and inference.

rss · Electronics Weekly · 12月30日 06:14

**标签**: `#AI Hardware`, `#Semiconductors`, `#Moore Threads`, `#Machine Learning`

---

<a id="item-17"></a>
## [Q-HEN 破解工具让 PlayStation Portal 变身安卓掌机](https://www.techpowerup.com/356280/new-mod-turns-the-playstation-portal-into-an-android-handheld) ⭐️ 6.5/10

开发者 TheFloW 发布了名为 Q-HEN 的开源工具，该工具通过解锁 PlayStation Portal 的引导加载程序，允许用户永久安装 Android 15。与之前那些重启后就会失去 root 权限的临时破解工具不同，Q-HEN 能够维持完整的安卓操作系统运行。 此破解模组将 PS5 的专用手柄变成了多功能的独立安卓掌机。它允许用户利用现有的 DualSense 硬件进行手机游戏、模拟器运行和媒体消费，从而摆脱 PlayStation 生态系统的限制。 该破解需要 Portal 运行 7.3.0 或更低版本的固件，并保留了 DualSense 光条和震动等原始硬件功能。不过，Portal 仅配备 4GB 内存和 6GB 存储，这限制了它只能运行轻量级应用、旧款主机模拟器和流媒体任务。

rss · TechPowerUp News · 12月31日 01:06

**背景**: PlayStation Portal 原本是一个 PS5 的电池供电远程设备，并非设计用来运行独立的操作系统。解锁引导加载程序（Bootloader）是一种安全操作，通过禁用硬件保护机制，允许用户在锁定设备上安装自定义固件或替代操作系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/TheOfficialFloW/Q-HEN">Q-HEN: Android 15 for PlayStation Portal - GitHub</a></li>
<li><a href="https://videocardz.com/newz/playstation-portal-gets-android-15-with-new-q-hen-jailbreak">PlayStation Portal gets Android 15 with new Q-HEN jailbreak</a></li>

</ul>
</details>

**标签**: `#Hardware Modding`, `#Android`, `#PlayStation Portal`, `#Gaming`, `#Open Source`

---

<a id="item-18"></a>
## [开源 NVIDIA 驱动性能达到专有驱动 60%](https://www.techpowerup.com/356272/open-source-nvidia-nouveu-drivers-on-linux-reach-60-performance-parity-with-proprietary-counterparts) ⭐️ 6.5/10

Phoronix 的基准测试显示，Linux 上开源的 Nouveau 和 NVK 驱动目前达到了 NVIDIA 专有驱动堆栈 60% 的性能水平。具体而言，开源驱动组合在 RTX 4080 上获得了专有驱动性能的 61%，在 RTX 5080 上则为 59%。 这一里程碑对 Linux 社区意义重大，因为它解决了一个主要痛点：无法像 AMD 和 Intel 的 Mesa 驱动那样直接打包进内核的开源 NVIDIA 驱动缺失问题。它标志着 Nouveau/NVK 软件堆栈的成熟，使其成为 Linux 用户和系统工程师更具可行性的替代方案。 在各种基准测试中，开源驱动的成绩通常位于闭源驱动性能的 50% 到 70% 之间。一个显著的局限性是，NVK 驱动目前尚不支持 NVIDIA 硬件上的光线追踪，导致某些 Vulkan 渲染基准测试无法完成。

rss · TechPowerUp News · 12月30日 20:25

**背景**: Nouveau 是针对 NVIDIA GPU 的逆向工程开源内核驱动，而 NVK 是 Mesa 项目内开发的较新的开源 Vulkan 驱动。NVK 主要使用 Rust 编写，支持从 Kepler 到 Blackwell 的广泛 GPU 型号，并最近增加了对 NVIDIA DLSS 放大技术的实验性支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techpowerup.com/356272/open-source-nvidia-nouveu-drivers-on-linux-reach-60-performance-parity-with-proprietary-counterparts">Open-Source NVIDIA Nouveu Drivers on Linux Reach 60% ...</a></li>
<li><a href="https://docs.mesa3d.org/drivers/nvk.html">NVK — The Mesa 3D Graphics Library latest documentation</a></li>
<li><a href="https://www.collabora.com/news-and-blog/news-and-events/introducing-nvk.html">Introducing NVK - Collabora nvdriver: open-source NVIDIA GPU drivers in Rust, for Linux ... Download The Official NVIDIA Drivers | NVIDIA NVIDIA Open-Source Linux NVK Driver Gets Experimental DLSS ... Open-Source Nouveau Performance With Linux 7.0 + NVK Mesa 26. ...</a></li>

</ul>
</details>

**标签**: `#Linux`, `#NVIDIA`, `#Open-Source`, `#Graphics Drivers`, `#Nouveau`

---

<a id="item-19"></a>
## [TrendForce：2027 年 Q1 DRAM 价格温和上涨，NAND 价格下跌](https://www.techpowerup.com/356252/dram-contract-price-increases-to-moderate-in-1q27-nand-flash-prices-turn-downward-amid-tighter-u-s-export-controls-and-weak-consumer-demand) ⭐️ 6.5/10

TrendForce 预测，2027 年第一季度传统 DRAM 合约价格将环比上涨 3-8%，而同期 NAND 闪存合约价格预计将下跌 3-8%。这一预测反映了迈向 2026 年底及 2027 年时内存市场动态的重大转变。 这些截然相反的价格走势表明，内存行业正在经历结构性转型，供应商正在优先考虑面向 AI 工作负载的高带宽内存。NAND 价格的下跌意味着消费者和企业存储设备市场正从供过于求转向更平衡或更疲软的市场。 美国商务部工业与安全局对计算资源的远程访问实施了限制，这显著削弱了亚洲的服务器采购势头。此外，长期协议（LTAs）下的价格限制也限制了 DRAM 价格上涨的空间，尽管供应商已调整产能。

rss · TechPowerUp News · 12月30日 08:20

**背景**: 高带宽内存（HBM）是专为高性能计算和 AI 加速器设计的专用 DRAM 类型。随着 AI 需求增长，SK hynix 和 Micron 等内存制造商正在将有限的晶圆产能转向 HBM 生产，这可能限制了传统 DRAM 和 NAND 的供应。长期协议（LTAs）是内存供应商与大型云提供商之间签署的多年期合同，通常会锁定价格上限，稳定买家成本，但限制了供应商提价的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/ram/hbm-is-eating-your-ram">Here's why HBM is coming for your PC's RAM — HBM consumes ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/07/02/news-sk-hynix-reportedly-removes-price-cap-in-memory-long-term-agreements-diverging-from-micron/">[News] SK hynix Reportedly Removes Price Cap in Memory Long ...</a></li>

</ul>
</details>

**标签**: `#Memory Industry`, `#Hardware Market`, `#Semiconductors`, `#DRAM`, `#NAND Flash`

---

<a id="item-20"></a>
## [Bambu Lab 基金无人机竞速创 451 英里时速记录](https://www.tomshardware.com/tech-industry/drones/australian-engineer-takes-451-mph-drone-speed-world-record-with-3d-printed-bullet-shaped-quadcopter-acclaimed-drone-pilot-teamed-up-with-bambu-lab-to-secure-the-printers-and-funding-needed-to-realize-his-winning-design) ⭐️ 6.5/10

航空航天工程师 Ben Biggs 赢得了 Bambu Lab“Let's Make It Fund”无人机竞速赛，使用其 3D 打印、子弹头造型的四旋翼无人机 Blackbird，达成了 451 英里每小时（727.4 公里每小时）的往返平均速度。 此次竞赛展示了 3D 打印零部件和开源硬件可以在高性能无人机工程中比肩甚至超越昂贵的专有设计。它也激发了公众对无人机速度记录和增材制造的兴趣，Bambu Lab 的资金模式也在支持有抱负的创客项目。 Blackbird 的子弹头型机身和为双向平均速度优化设计的四旋翼构型是此次创纪录的关键。该无人机此前还曾在一项非正式的单程冲刺中达到 690 公里每小时，凸显了其在竞速赛制之外的潜力。

rss · Tom's Hardware · 12月30日 17:09

**背景**: Bambu Lab 的“Let's Make It Fund”于 2025 年底推出，每季度为被选中的项目提供最高 30 万美元的资金支持及工程协助。无人机速度记录（无论是按单程峰值还是双向平均速度测量）越来越多地由专业建造者使用定制 3D 打印机架和高功率电池系统来挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/cameras/articles/australian-engineer-takes-451-mph-170948525.html">Australian engineer takes 451 MPH drone speed world record ...</a></li>
<li><a href="https://www.voxelmatters.com/otus-receives-a-bambu-lab-grant-through-the-lets-make-it-fund/">OTUS receives a Bambu Lab grant through the Let ' s Make It Fund</a></li>
<li><a href="https://dronexl.co/2026/02/02/ben-biggs-unofficial-drone-speed-run/">Ben Biggs hits 690 km/h in unofficial drone speed run ...</a></li>

</ul>
</details>

**标签**: `#Drone`, `#Speed Record`, `#3D Printing`, `#Aerospace Engineering`, `#Hardware`

---