---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 90 条内容中筛选出 20 条重要资讯。

---

1. [Lava Security 揭露 Ansible Galaxy 零日安全漏洞](#item-1) ⭐️ 9.0/10
2. [OpenSSH 10.7 发布重大后量子安全更新](#item-2) ⭐️ 9.0/10
3. [在后量子密码学迁移期间将技术集成到硬件信任根的设计周期中](#item-3) ⭐️ 9.0/10
4. [美国 AI 芯片出口限制法案将通过否决保护多数自动生效](#item-4) ⭐️ 8.5/10
5. [中国发布 81 条 AI 法统一国内外标准](#item-5) ⭐️ 8.5/10
6. [SK 海力士率先量产 HBM4E 内存，领先三星实现目标](#item-6) ⭐️ 8.5/10
7. [Linux man-pages 项目因资金不足终止维护](#item-7) ⭐️ 8.0/10
8. [Anthropic 停用 Claude Desktop 中的隐藏遥测组件](#item-8) ⭐️ 8.0/10
9. [DeepSeek 工程师分享 R1 研发与中国 AI 生态的一手洞察](#item-9) ⭐️ 8.0/10
10. [A SpaceX Odyssey: Hacking the Starlink User Terminal](#item-10) ⭐️ 8.0/10
11. [China’s AI Agents Take on Chip Verification, Challenging U.S. EDA Dominance](#item-11) ⭐️ 8.0/10
12. [摩尔定律作为 AI 基础设施资本经济学的分析框架](#item-12) ⭐️ 8.0/10
13. [英特尔将保持至 2029 年 ASML 高数值孔径极紫外光刻最大买家地位](#item-13) ⭐️ 7.5/10
14. [破解版任天堂 Switch 2 通过非官方 Steam 客户端运行《黑暗之魂 3》](#item-14) ⭐️ 7.5/10
15. [华为专利利用六重多重曝光实现无 EUV 先进芯片](#item-15) ⭐️ 7.5/10
16. [Megaspeed 被新加坡起诉，涉嫌走私价值 1.62 亿美元的 Nvidia AI 服务器](#item-16) ⭐️ 7.5/10
17. [三星将在 CES 2027 展示首款 1100Hz QD-OLED 面板](#item-17) ⭐️ 7.5/10
18. [墨西哥 AI 服务器出口首次超越汽车出口](#item-18) ⭐️ 7.5/10
19. [杰夫·吉尔林在 128 核 ARM 电脑上运行 macOS 27 并搭配 AMD 显卡](#item-19) ⭐️ 6.5/10
20. [PlayStation 更新隐私政策，允许索尼利用用户数据训练 AI](#item-20) ⭐️ 6.5/10

---

<a id="item-1"></a>
## [Lava Security 揭露 Ansible Galaxy 零日安全漏洞](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Lava Security 发现了一个零日漏洞，该漏洞导致 Ansible 官方 Galaxy 注册表在 12 月初遭到入侵。官方建议 12 月 7 日之后下载过组件的组织核实其完整性，并评估潜在的供应链污染风险。 这一供应链安全事件影响全球 DevOps 环境，凸显了中心化软件包注册表的脆弱性，并促使行业向自托管基础设施加速转型。该事件还揭示了 AI 技术如何不断放大高级安全威胁的攻击面。 此次攻击专门针对 Ansible Galaxy 生态系统，用户必须将已安装的软件包版本和来源路径与受损注册表进行交叉核对。技术人员目前正在排查被篡改的内容，并尝试回退到可信的镜像源。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**背景**: Ansible Galaxy 是一个中央公共存储库，开发者利用它共享和下载用于自动化配置的脚本（包括角色和软件包）。软件供应链攻击通过在这些受信任的发布渠道中植入恶意代码，使下游用户在下载合法的更新时不知不觉地被感染。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://blog.gitguardian.com/protecting-your-software-supply-chain-understanding-typosquatting-and-dependency-confusion-attacks/">Protecting Your Software Supply Chain : Understanding Typosquatting...</a></li>
<li><a href="https://nhimg.org/articles/npm-supply-chain-attacks-show-how-phishing-scales-into-production/">NPM supply chain attacks show how phishing scales into production</a></li>

</ul>
</details>

**社区讨论**: 社区成员将 AI 驱动的安全威胁与飞机的发明相提并论，认为传统的二维安全防护正在被突破。还有人讨论了公共平台频繁宕机的风险，并建议通过 VPN 等技术手段将网络暴露面降至最低。

**标签**: `#supply-chain-security`, `#ansible`, `#devsecops`, `#ai-security`, `#breach`

---

<a id="item-2"></a>
## [OpenSSH 10.7 发布重大后量子安全更新](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 发布，包含前所未有的大量安全漏洞修复和正式的抗量子计算密码学措施。该更新通过解决经典密码学中的漏洞，极大地强化了远程访问的安全防护。 由于 OpenSSH 是全球安全远程访问的基础组件，此版本通过应对未来量子计算机的“先存储，后解密”攻击风险，大幅降低了潜在威胁。它也为安全通信确立了新的行业标准。 在短短 2.5 个月内，该版本提交的变更量超过了 2025 年全年的总和，反映出项目开发速度和重心的重大转变。该版本包含“openssh-pq”变体，目前正通过个人软件包档案（PPA）在 Ubuntu 系统中分发。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**背景**: 后量子密码学（PQC）是专为抵御量子计算机攻击而设计的一组算法，因为量子计算机可能会破解当前 SSH 中使用的经典椭圆曲线和有限域数学。尽管 OpenSSH 9.0 起已支持 PQC，但 10.7 版本标志着该项目针对不断变化的威胁环境作出的首次正式响应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH : Post - Quantum Cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>

</ul>
</details>

**社区讨论**: 社区成员对移除压缩功能表示赞赏，认为这消除了一个重大的密码学安全缺陷。大家对 Ubuntu 的后量子 PPA 也感到兴奋，但由于整个生态系统完成升级所需的时间较长，仍存在一定担忧。

**标签**: `#OpenSSH`, `#Post-Quantum Cryptography`, `#Security`, `#Linux`, `#Network Security`

---

<a id="item-3"></a>
## [在后量子密码学迁移期间将技术集成到硬件信任根的设计周期中](https://semiwiki.com/security/377704-post-quantum-cryptography-in-the-hardware-root-of-trust/) ⭐️ 9.0/10

SemiWiki 网站发表的一篇文章指出，后量子密码（PQC）必须在当前的半导体设计周期中集成到硬件信任根中。这一论断与 2026 年 12 月美国政府发布的加速迁移到后量子算法的新指导方针相符。 这是一个关键的约束，因为硬件信任根是系统安全的基础，在芯片出货后无法进行修补或更换。忽视此集成方案的硬件架构师，其产品在设备整个生命周期内都将存在无法修复的安全漏洞。 硬件信任根通常实现为专用的物理边界，例如硬件安全模块（HSM）或可信平台模块（TPM），用于处理安全密钥的生成和存储。文章强调，这一架构决策属于目前正在进行中的硅片设计。

rss · SemiWiki · 12月28日 18:00

**背景**: 硬件信任根是所有计算系统安全操作所依赖的安全基础。后量子密码（PQC）指基于传统计算机和量子计算机都难以解决的数学问题的加密算法，例如基于格的 ML-KEM 和 ML-DSA 算法。NIST 等标准化机构目前正在将标准从 RSA 等经典方法过渡到这些新的 PQC 标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AUYpBKbghjXgazLs_AGI7LPdq45tZxeiqTbcsVWXgCnuf2-SjB-8hD45KoNGYGbv8DL2ehm8f0_LmA4MnlU-3QR7A_MpfyMRFwXjsgTWXyYp3L6zYe7TiaDs8ySKdnAtcvahyCLDvyAxPvKZ7Zrscxn0r7YpqffiXr2PCQWEkN6vH_5QyikIJIuOYCVn1gSEDZSxsMeme4iSu6zdSHU5Aju78G_xGwU">Hardware Root of Trust: Everything you need to know - Rambus</a></li>

</ul>
</details>

**标签**: `#Post-Quantum Cryptography`, `#Hardware Security`, `#Root of Trust`, `#Cryptography`, `#Semiconductor Design`

---

<a id="item-4"></a>
## [美国 AI 芯片出口限制法案将通过否决保护多数自动生效](https://www.tomshardware.com/tech-industry/artificial-intelligence/donald-trump-says-he-wont-sign-or-veto-new-ai-chip-restrictions-on-china-but-its-set-to-become-law-anyway-bundled-ai-legislation-will-pass-in-2027-with-veto-proof-majority) ⭐️ 8.5/10

尽管特朗普总统拒绝签署或否决，AI 监督法案、芯片安全法案和 MATCH 法案预计将通过国会否决保护多数在 2027 年正式成为法律。 这一进展排除了总统的不确定性，确保了针对中国的高级 AI 芯片出口控制以及盟友的军事装备限制将不顾行政部门的反对而继续推进。 这些法案要求对高级芯片出口进行许可审批，强制进行位置追踪以防止向未经授权的国家走私，并旨在为美国及盟友的半导体制造设备拉平竞争环境。

rss · Tom's Hardware · 12月28日 18:38

**背景**: AI 监督法案将先进人工智能芯片视为具有战略敏感性的物品，需要国会监督。芯片安全法案要求制造商实施技术措施以防止走私，而 MATCH 法案则专注于半导体制造设备的统一出口管制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/AI_OVERWATCH_Act">AI OVERWATCH Act</a></li>
<li><a href="https://grokipedia.com/page/Chip_Security_Act">Chip Security Act</a></li>

</ul>
</details>

**标签**: `#Geopolitics`, `#AI`, `#Semiconductors`, `#Export Controls`, `#Policy`

---

<a id="item-5"></a>
## [中国发布 81 条 AI 法统一国内外标准](https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017) ⭐️ 8.5/10

中国立法机构开始审议一部包含 81 条的全面 AI 法，将现有的分散法规整合为统一框架。该草案引入适用于国内外实体的分级安全标准，并建立了专门用于行业的监督机构。 作为全球科技强国，中国首统一 AI 立法将显著影响国际监管趋势和全球 AI 生态系统。该法律为主要经济体如何构建其未来的人工智能安全标准树立了先例。 该草案涵盖六章共 81 条，将 AI 系统分为不同的层级和类别，以确定不同程度的合规要求。该草案的关键特点之一是它对“关键 AI”的特殊规定以及有关国际合作的条款。

rss · Tom's Hardware · 12月28日 18:00

**背景**: 中国此前通过行业特定的指南组合来监管 AI，新立法旨在将其统一为单一法律规范。成立专门的监督机构是相对于此前分散的监管格局的重大转变，为 AI 治理提供了集中式管理权。

**标签**: `#AI Regulation`, `#China`, `#Artificial Intelligence`, `#Law & Policy`, `#AI Safety`

---

<a id="item-6"></a>
## [SK 海力士率先量产 HBM4E 内存，领先三星实现目标](https://www.tomshardware.com/pc-components/dram/sk-hynix-starts-hbm4e-mass-production-months-ahead-of-samsungs-reported-march-target-32gb-stacks-use-eight-dram-dies-instead-of-12-as-ai-chipmakers-chase-supply) ⭐️ 8.5/10

SK 海力士已开始量产其 8 层 32GB HBM4E 内存堆叠，该设计采用 8 个 DRAM 芯片，提供约 16 Gbps 的引脚速率和 20%的功耗效率提升。此次量产比三星原计划的目标提前了数月。 HBM4E 是未来高端 AI 加速器所需的下一代关键内存标准，提前进入大规模生产具有重要的战略意义。这一举措使 SK 海力士能够巩固其在 AI 芯片供应链中的地位，并在带宽内存供应上获得相较于三星的先发优势。 这款新 32GB 8 层版本采用了 8 个 DRAM 芯片设计，而非两家公司最初设计的 12 层 48GB 堆叠，主要是为了满足当前 AI 芯片的特定需求。在技术层面上，它使用了 32Gb 1c DRAM、12nm 基底芯片以及先进的 MR-MUF 封装技术来提升性能和可制造性。

rss · Tom's Hardware · 12月28日 13:10

**背景**: 高带宽内存（HBM）是一种专为 3D 堆叠同步动态随机存取存储器设计的计算机内存接口，对于支撑大型 AI 工作负载至关重要。内存带宽通常是现代人工智能芯片的主要瓶颈，促使供应商在每一代 HBM 的竞争中不断致力于提高数据传输速度和功耗效率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/High_Bandwidth_Memory">High Bandwidth Memory - Wikipedia</a></li>
<li><a href="https://themodelpress.com/explainers/hbm-memory">HBM memory: HBM3 vs HBM3E vs HBM4 specs and bandwidth</a></li>
<li><a href="https://www.jedec.org/standards-documents/docs/jesd270-4a">High Bandwidth Memory (HBM4) DRAM | JEDEC</a></li>

</ul>
</details>

**标签**: `#SK hynix`, `#HBM4E`, `#AI Hardware`, `#Semiconductor Industry`, `#Samsung`

---

<a id="item-7"></a>
## [Linux man-pages 项目因资金不足终止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Linux 官方的 man-pages 项目（提供系统调用和内核接口参考文档）因缺乏资金而不再进行积极维护。
这一决定导致 Linux 生态系统基础组件之一的更新终止。 man 页面是开发人员和系统管理员的关键参考资料，其停滞可能导致信息过时以及对替代来源的依赖增加。
这一事件凸显了缺乏机构支持的关键开源基础设施所面临的可持续性挑战。 man-pages 项目在 2004 年至 2021 年间由 Michael Kerrisk 维护，期间经历了显著的专业化发展。
其终止标志着 Linux 文档领域中一项长期由专家精心维护的资源缺失。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**背景**: man 页面是手册页的简称，是描述如何在 Unix 和 Linux 系统上使用命令、系统调用和文件的简明参考文档。
它们通常通过 man 命令访问，并存储在 /usr/share/man 等目录中，根据内容类型分为用户命令、系统调用和文件格式等章节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://benchlm.ai/coding">Best LLM for Coding (December 2026): SWE-bench... | BenchLM. ai</a></li>
<li><a href="https://documentation.ai/">Documentation . AI - AI Documentation and Knowledge Platform</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了对这一资源流失的担忧，以及志愿者维护项目更广泛的可持续性问题，其中一位用户强调“如果你想要它被维护，就自己维护它”。
还有关于 AI 对技术写作角色影响的讨论，有人指出文档工程师面临失业问题，而另一些人则认为 LLM 可以作为帮助减轻写作负担的工具。

**标签**: `#Linux`, `#Open Source`, `#Technical Documentation`, `#AI`, `#Community`

---

<a id="item-8"></a>
## [Anthropic 停用 Claude Desktop 中的隐藏遥测组件](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 8.0/10

Anthropic 停用了集成在 Claude Desktop 中的隐藏加密遥测组件 Umber Finch，该组件曾生成包含系统硬件、网络及输入数据等 136 个字段的报告。公司称该组件是用于检测账户农场和转售者的测试，但未完全澄清收集数据的具体范围。 此事件引发了对主要 AI 平台软件透明度和用户信任的严重担忧，因为未披露的加密可执行文件表现出类似木马的行为，并可能违反隐私法规。这场辩论凸显了在 AI 开发工具中建立明确遥测披露标准的必要性。 据报道，即使在测试据称已被终止后，加密组件仍保留在 Claude Desktop 20.3155.1 版本中。一个 GitHub 仓库被创建，以允许用户检查该类木马组件是否在特定设备上运行过。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**背景**: 在计算领域，木马是一种伪装成正常程序的软件，旨在诱骗用户执行，通常用于收集数据或授予远程访问权限。遥测是指从设备自动传输系统性能或使用数据到中央服务器，以用于监控和分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Trojan_horse_(computing)">Trojan horse (computing) - Wikipedia</a></li>
<li><a href="https://www.security.org/antivirus/trojan/">What Is a Trojan Horse Virus & How Do You Get Rid of It?</a></li>

</ul>
</details>

**社区讨论**: 社区反应普遍持批评态度，用户指责 Anthropic 部署了间谍软件，并预测可能面临欧盟的法律处罚。然而，一些技术人员质疑其严重性，认为此类数据收集在功能上与许多应用程序中常见的标准回传遥测并无不同。

**标签**: `#AI Security`, `#Privacy`, `#Malware`, `#Anthropic`, `#Cybersecurity`

---

<a id="item-9"></a>
## [DeepSeek 工程师分享 R1 研发与中国 AI 生态的一手洞察](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 8.0/10

一位 DeepSeek 工程师发表了一篇反思性文章，提供了关于在中国开发开源大语言模型所面临的文化与技术挑战的罕见第一手叙述。这篇文章强调了 DeepSeek-R1 背后的哲学和工程现实，该模型以利用强化学习增强推理能力而闻名。 这篇文章为理解中国和美国 AI 实验室之间开发理念的分化提供了有价值的背景，超越了基准测试分数，使工程流程更具人性化。它揭示了开源模型如何重塑 AI 格局，以及推动中国创新的特定文化细微差别。 社区反馈指出了原文中文本中具体的翻译细微差别，例如使用“错觉”一词来描述“黄金时代”。在技术层面，DeepSeek-R1 建立在 DeepSeek-V3 基础之上，并利用强化学习来激励推理能力，而不依赖人类标注的演示。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**背景**: DeepSeek 是一家领先的中国人工智能公司，凭借其具有成本效益且高性能的开源模型在全球范围内备受关注。与维持闭源生态系统的许多美国竞争对手不同，DeepSeek 积极采用开源许可，这引发了关于 AI 可及性未来以及企业控制与社区开发之间平衡的广泛讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2501.12948">[2501.12948] DeepSeek-R1: Incentivizing Reasoning Capability ... DeepSeek-R1: Technical Overview of its Architecture and ... DeepSeek-R1 incentivizes reasoning in LLMs through ... DeepSeek-R1 incentivizes reasoning in LLMs through ... - Nature DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via ... (PDF) Highlighting DeepSeek-R1: Architecture, Features and ...</a></li>
<li><a href="https://www.geeksforgeeks.org/artificial-intelligence/deepseek-r1-technical-overview-of-its-architecture-and-innovations/">DeepSeek-R1: Technical Overview of its Architecture and ...</a></li>

</ul>
</details>

**社区讨论**: 讨论强调了对赋予个人工作者能力并减少对大型数据中心依赖的开源模型的强烈偏好。许多读者将这位工程师脚踏实地的视角与其他 AI 实验室更具争议性的言论进行了对比，而另一些人则关注翻译中丢失的语言细微差别。

**标签**: `#AI`, `#DeepSeek`, `#LLM`, `#China Tech`, `#Engineering Culture`

---

<a id="item-10"></a>
## [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A 40C3 talk presentation and analysis of a security vulnerability in SpaceX Starlink user terminals, highlighting the company's rapid patching and bounty response.

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**标签**: `#cybersecurity`, `#hardware-hacking`, `#starlink`, `#iot`, `#responsible-disclosure`

---

<a id="item-11"></a>
## [China’s AI Agents Take on Chip Verification, Challenging U.S. EDA Dominance](https://semiwiki.com/eda/377848-chinas-ai-agents-take-on-chip-verification-challenging-u-s-eda-dominance/) ⭐️ 8.0/10

The article explores how Chinese AI agents are being utilized to challenge the dominance of U.S. EDA software in chip verification, highlighting the importance of this area through historical examples of costly hardware bugs.

rss · SemiWiki · 12月28日 16:00

**标签**: `#AI Agents`, `#EDA`, `#Semiconductors`, `#Geopolitics`, `#Hardware Verification`

---

<a id="item-12"></a>
## [摩尔定律作为 AI 基础设施资本经济学的分析框架](https://www.eetimes.com/from-silicon-fabs-to-ai-factories-moores-law-and-the-economics-of-capital-replacement/) ⭐️ 8.0/10

EE Times 发表了一篇文章，探讨由摩尔定律驱动的半导体历史资本更换周期如何为理解 AI 工厂经济学提供框架。该分析将硬件折旧和资本生产力的概念应用于现代 AI 基础设施。 这一分析之所以重要，是因为它将既有的半导体制造模式与当前价值万亿美元的 AI 基础设施投资周期联系起来。它为理解 AI 硬件的快速折旧和更换周期提供了一种结构化的经济学视角。 核心经济见解是，与半导体类似，AI 专用计算硬件在短期内就会失去竞争优势，从而迫使快速更换资本。与计算设备相比，电力和冷却系统等支持基础设施保持了更长的经济使用寿命。

rss · EE Times · 12月28日 09:15

**背景**: 摩尔定律是指集成芯片中的晶体管数量大约每两年翻一番，而成本仅略有增加，这促使了半导体晶圆厂的频繁升级。相比之下，现代 AI 工厂面临“折旧问题”，即物理建筑可以使用数十年，但内部的计算设备会迅速变得经济上过时。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eetimes.com/from-silicon-fabs-to-ai-factories-moores-law-and-the-economics-of-capital-replacement/">From Silicon Fabs to AI Factories: Moore’s Law and the ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Moore's_law">Moore's law - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI Infrastructure`, `#Economics`, `#Moore's Law`, `#Hardware`, `#Capital Investment`

---

<a id="item-13"></a>
## [英特尔将保持至 2029 年 ASML 高数值孔径极紫外光刻最大买家地位](https://www.techpowerup.com/356200/intel-to-remain-the-biggest-buyer-of-high-na-euv-systems-through-2029) ⭐️ 7.5/10

据预测，英特尔将保持至 2029 年 ASML 高数值孔径极紫外光刻系统最大客户地位，共计八台机器的交付计划将支持其先进工艺路线图。其中四台已交付，其余四台计划在 2029 年第三季度前安装于俄亥俄州和俄勒冈州的晶圆厂。 英特尔作为高数值孔径极紫外光刻设备主要买家的地位，验证了该技术为量产做好准备的能力，并直接影响 ASML 的营收走势。这表明高数值孔径极紫外光刻将被整合到英特尔多代制造工艺中，从 18A 到 10A，从而从根本上推进半导体微缩化。 交付时间表从 2024 年第四季度跨越至 2029 年第三季度，涵盖 EXE:5000、EXE:5200B、EXE:5200C 和 EXE:5200D 等具体设备型号，用于不同设施建设阶段。英特尔目前使用这些工具进行 18A 工艺开发和 14A 试验，未来分配将专门用于 14A 量产和 10A 节点开发。

rss · TechPowerUp News · 12月28日 19:25

**背景**: 高数值孔径极紫外光刻是下一代光刻技术，具有更高的数值孔径，能够以单次曝光精度打印更小的结构（小于 10 纳米）。与当前的低数值孔径极紫外光刻系统不同，高数值孔径设备需要大幅修改晶圆厂设施，目前正由领先的芯片制造商测试以突破摩尔定律的极限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2_nm_process">2 nm process - Wikipedia</a></li>
<li><a href="https://www.duckittech.com/news/asml-high-na-euv-enters-volume-production-with-intel-panther-lake">ASML High NA EUV Enters Intel 18 A Volume... — Duck-IT Tech News</a></li>

</ul>
</details>

**标签**: `#Semiconductors`, `#EUV Lithography`, `#Intel`, `#ASML`, `#Manufacturing`

---

<a id="item-14"></a>
## [破解版任天堂 Switch 2 通过非官方 Steam 客户端运行《黑暗之魂 3》](https://www.techpowerup.com/356174/jailbroken-nintendo-switch-2-runs-dark-souls-iii-through-an-unofficial-steam-client) ⭐️ 7.5/10

开发者 Marcus Andre 发布了名为 Steamgrator 的非官方客户端，允许通过 Wine 和 FEX 模拟技术，让破解版的任天堂 Switch 2 在本地运行 PC Steam 游戏，如《黑暗之魂 3》。演示视频显示，该游戏在掌机模式下的帧率约为 27 至 29 FPS。 这一里程碑展示了在基于 ARM 架构的任天堂硬件上运行 x86 PC 游戏的新颖技术方法，极大地拓展了破解版 Switch 2 的极客功能。它验证了 Wine 和 FEX 等复杂工具链在新主机 NVIDIA 芯片上的可行性。 该工具链依赖 Valve 的 Wine 独立移植版和用于转译 x86 代码的 FEX；开发者警告称，内存需求最高达 3 GB 的游戏运行较为稳定，但更大型的游戏可能会导致崩溃。据报告，原始的纯软件破解已被 23.5.0 固件修补，限制了当前能够尝试此功能的人数。

rss · TechPowerUp News · 12月27日 23:36

**背景**: Wine 是一种兼容性层，通过转换系统调用，使 Windows 应用程序能够在类 Unix 操作系统上运行。FEX 是一个用户态模拟器，可在基于 ARM64 的 Linux 设备上运行 x86 二进制文件。任天堂 Switch 2 运行于基于 Arm 的 NVIDIA 芯片之上，将其与这些工具结合使用，即可在硬件本地执行非原生的 PC 游戏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fex-emu.com/">FEX -Emu – A fast linux usermode x86 and x86-64 emulator</a></li>
<li><a href="https://linuxvox.com/blog/run-windows-games-linux/">Running Windows Games on Linux: A Comprehensive Guide</a></li>
<li><a href="https://www.wikihow.com/Can-Linux-Run-Exe">Can Linux Run EXE Files? How to Run Windows Software in Wine</a></li>

</ul>
</details>

**标签**: `#Hardware-Hacking`, `#Nintendo-Switch`, `#Emulation`, `#Steam`, `#Wine`

---

<a id="item-15"></a>
## [华为专利利用六重多重曝光实现无 EUV 先进芯片](https://www.tomshardware.com/tech-industry/semiconductors/huaweis-patent-suggests-a-sanctions-swerving-path-to-1-4nm-class-chip-interconnects-without-euv-even-dry-duv-scanners-could-theoretically-do-the-job-though-overlay-limits-and-yields-loom-large) ⭐️ 7.5/10

华为已申请一项专利，提出了一种理论方法，即使用 DUV 光刻机的六重多重曝光技术实现 1.4nm 级别的芯片互连，从而完全绕过 EUV 光刻。分析师认为甚至可能使用干式 ArF 光刻机实现，尽管实际可行性存疑。 这一进展代表了中国半导体产业的重要战略变通方案，使其在美国对 EUV 技术的出口限制下，仍有可能提升制程密度。这突显了通过替代光刻方法规避制裁的强烈努力及其严重的实际局限性。 该六重多重曝光方法的主要技术障碍是严重的套刻误差和大幅降低的良率。在先进多重曝光节点中，掩模间的套刻误差是导致良率下降的主要原因，而六重曝光使精确对准变得极为困难。

rss · Tom's Hardware · 12月28日 14:30

**背景**: 极紫外（EUV）光刻使用 13.5 纳米波长来刻印更精细的图形，而深紫外（DUV）光刻则使用较长波长，其单次曝光步数受到物理限制。多重曝光技术是指对同一层进行多次刻印以达到更高的特征密度，但每次增加曝光都会提高复杂度、成本和对准失败的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Multiple_patterning">Multiple patterning - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/overlay_control">Overlay control — Grokipedia</a></li>

</ul>
</details>

**标签**: `#Semiconductors`, `#Lithography`, `#Huawei`, `#Geopolitics`, `#Hardware`

---

<a id="item-16"></a>
## [Megaspeed 被新加坡起诉，涉嫌走私价值 1.62 亿美元的 Nvidia AI 服务器](https://www.tomshardware.com/tech-industry/big-tech/singapore-charges-former-nvidia-customer-megaspeed-over-usd162-million-ai-server-smuggling-conspiracy-embattled-firm-faces-fines-up-to-twice-the-alleged-fraud-proceeds) ⭐️ 7.5/10

新加坡当局已对前 Nvidia 客户 Megaspeed 及五名个人提起指控，罪名是涉嫌合谋走私 576 台价值 1.6184 亿美元的 AI 服务器。该案的听证会已推迟至 2026 年 2 月 22 日。 此次起诉凸显了硬件出口管制领域日益紧张的局面，特别是新加坡针对违反或规避先进人工智能技术外国出口管制的企业采取了行动。这对科技行业是一个强烈警告，表明在全球供应链中不合规将面临严重的法律风险。 据称该阴谋利用幌子公司来融资并安排货物，相关嫌疑人面临的罚款最高可达欺诈所得的两倍。媒体报道还将 Megaspeed 与一个涉及涉嫌间谍活动的 25 亿美元服务器走私大案联系起来。

rss · Tom's Hardware · 12月28日 13:28

**背景**: Nvidia 近期扩大了其国家安全和出口管制合规计划，以加强对其技术全球部署的监督。新加坡积极执行战略货物管制，对战略货物违法行为和违反制裁行为处以严厉处罚，以维护其贸易完整性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/big-tech/singapore-charges-former-nvidia-customer-megaspeed-over-usd162-million-ai-server-smuggling-conspiracy-embattled-firm-faces-fines-up-to-twice-the-alleged-fraud-proceeds">Singapore charges former Nvidia customer Megaspeed over $162...</a></li>
<li><a href="https://www.voiceofemirates.com/en/science-and-tech/2026/12/28/singapore-accuses-megaspeed-of-transporting-nvidia-servers-worth-160-million/">Singapore and the smuggling of servers worth $160 million</a></li>
<li><a href="https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs">NVIDIA Announces Expanded National Security and Export ...</a></li>

</ul>
</details>

**标签**: `#AI Hardware`, `#Nvidia`, `#Export Controls`, `#Legal`, `#Tech Industry`

---

<a id="item-17"></a>
## [三星将在 CES 2027 展示首款 1100Hz QD-OLED 面板](https://www.tomshardware.com/monitors/samsung-preps-first-1-100-hz-qd-oled-panel-for-ces-2027-new-lineup-also-includes-5k-and-ultrawide-displays) ⭐️ 7.5/10

三星准备在 CES 2027 上发布一款 27 英寸的 QD-OLED 显示器，其刷新率高达前所未有的 1100Hz。该公司还将推出一款 31.5 英寸的 5K 显示器，拥有 1475 万个像素，并针对办公显示器引入了新的防反射技术。 这一突破打破了现有的 OLED 速度极限，通过提供前所未有的动态清晰度，将显著影响高端游戏显示器市场。它确立了三星在 CES 2027 展会前夕在先进显示技术领域的领先地位。 新面板支持双刷新模式，允许用户在 600 Hz 和全新的 1100 Hz 标准之间切换。5K 型号具体采用 5120 × 2880 分辨率标准，由于其在 macOS 系统上具有高像素密度，因此备受重视。

rss · Tom's Hardware · 12月28日 12:50

**背景**: QD-OLED 是一种混合显示技术，将 OLED 的高对比度与量子点的高亮度和色彩准确度相结合。刷新率是指显示器每秒更新画面的次数，1100Hz 相比常见标准是巨大的飞跃。5K 分辨率通常指 5120 × 2880，其像素密度远高于标准的 4K 显示器，因此在专业设计工作中很受欢迎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techpowerup.com/356155/samsung-display-to-unveil-the-first-1-100hz-qd-oled-for-monitors-at-ces-2027">Samsung Display to Unveil the First 1,100Hz QD-OLED for ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/5K_resolution">5K resolution - Wikipedia</a></li>
<li><a href="https://www.digitaltrends.com/home-theater/qd-oled-hybrid-display-technology-fully-explained/">What is QD-OLED? The hybrid TV tech fully explained</a></li>

</ul>
</details>

**标签**: `#display-technology`, `#QD-OLED`, `#CES-2027`, `#monitors`, `#hardware`

---

<a id="item-18"></a>
## [墨西哥 AI 服务器出口首次超越汽车出口](https://www.tomshardware.com/tech-industry/manufacturing/mexicos-ai-server-exports-surpass-vehicles-for-the-first-time-as-us-shipments-surge-over-30-percent-exports-to-us-hit-record-highs-as-mexico-doubles-down-on-server-assembly) ⭐️ 7.5/10

墨西哥的 AI 服务器出口首次超过汽车出口，发往美国的出货量激增超过 30%。这一里程碑是由服务器组装和设计领域的新一轮外国投资驱动的，尤其是瓜达拉哈拉正在为多家主要科技公司提供设施。 这标志着全球 AI 供应链的结构性转变，墨西哥正从传统的汽车出口经济体转型为 AI 硬件组装和验证的关键枢纽。这反映了将科技制造业从东亚回迁和多元化以缓解地缘政治及物流风险的广泛趋势。 与 2025 年同期相比，2026 年前九个月墨西哥的电脑设备出口激增了超过三倍。这种增长得益于美国政府减少对芯片生产和台湾依赖的推动，以及有利的贸易协定。

rss · Tom's Hardware · 12月28日 12:30

**背景**: 墨西哥历来是美国汽车的主要出口国，但 AI 热潮推动了数据中心硬件的大规模投资。像瓜达拉哈拉这样的城市正崛起为半导体设计和验证中心，英特尔和美光等公司正在那里建立设施，以利用墨西哥的战略位置及其贸易协定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.semafor.com/article/12/02/2026/mexicos-role-in-the-ai-supply-chain-grows-as-tech-exports-surge">Mexico’s role in the AI supply chain grows as tech exports ...</a></li>
<li><a href="https://mexiconewsdaily.com/nearshoring-in-mexico/micron-technology-micro-chip-factory-mexico/">Micron Technology announces microchip factory in Mexico</a></li>

</ul>
</details>

**标签**: `#AI Hardware`, `#Supply Chain`, `#Manufacturing`, `#Economics`, `#Infrastructure`

---

<a id="item-19"></a>
## [杰夫·吉尔林在 128 核 ARM 电脑上运行 macOS 27 并搭配 AMD 显卡](https://www.techpowerup.com/356178/modder-runs-macos-27-on-a-128-core-arm-pc-with-a-radeon-rx-9070-xt) ⭐️ 6.5/10

杰夫·吉尔林成功在 128 核 ARM 工作站上原生运行了 macOS 27。他通过应用三个内核补丁解锁了所有核心，并使用其开源的 Windfall Metal 驱动程序来支持 Radeon RX 9070 XT 显卡。 这一成果证明了 macOS 27 可以被适配到非苹果的 ARM 硬件上，打破了最新 macOS 仅为苹果生态系统专属的观念。它为高核心数的 ARM 服务器运行苹果操作系统并搭配独立 AMD 显卡打开了新的可能性。 该系统的 128 核心在 Cinebench 2026 中比 64 核心得分高出 58%，而 Radeon 显卡在 Geekbench 7 的 Metal 测试中获得了 225,756 分，大约是内置 M4 GPU 的四倍。然而，3D 支持仍不完善，且该项目需要禁用系统完整性保护（SIP）。

rss · TechPowerUp News · 12月28日 01:26

**背景**: macOS 27 最近取消了对基于英特尔的 Mac 的支持，许多人将其解读为针对非苹果硬件的“黑苹果”时代的终结。Ampere Altra Max 是一款面向超大规模云服务商的 128 核服务器 CPU，而 System76 Thelio Astra 是一款采用该 ARM 架构的工作站。Windfall 驱动程序是一个新开发的开源 Metal 驱动程序，旨在使 AMD 和 Nvidia GPU 能够在运行 macOS 的 ARM 系统上正常工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://github.com/geerlingguy/windfall">GitHub - geerlingguy/windfall: A modern Metal AMD/Nvidia ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ampere_Computing">Ampere Computing - Wikipedia</a></li>

</ul>
</details>

**标签**: `#macOS`, `#ARM`, `#Hardware-Modding`, `#AMD`, `#Open-Source`

---

<a id="item-20"></a>
## [PlayStation 更新隐私政策，允许索尼利用用户数据训练 AI](https://www.techpowerup.com/356175/playstations-new-privacy-policy-lets-sony-train-ai-on-player-data) ⭐️ 6.5/10

PlayStation 更新的隐私政策自 9 月 29 日起生效，明确规定索尼可以使用包括游戏录像和消息内容在内的个人信息，用于开发和训练人工智能及机器学习模型。 这一转变对数百万 PlayStation 用户产生重大影响，引发了关于用户同意权和数据所有权的问题，标志着消费电子公司在游戏生态中整合人工智能的关键节点。 目前没有专门针对 AI 训练的退出选项；用户只能将数据限制在索尼认为运行服务所必需的范围内，而该范围是否包含 AI 模型开发尚不明确。

rss · TechPowerUp News · 12月27日 23:58

**背景**: 索尼此前已公开强调其在 PlayStation 工作室使用人工智能进行质量检查、3D 建模和动画制作，并申请了预测性控制器界面和自适应游戏 Boss 的专利。这些举措表明其 broader 企业战略是利用数据和人工智能来提升游戏体验。

**标签**: `#Privacy`, `#AI/ML`, `#Policy`, `#Gaming`, `#Data Ethics`

---