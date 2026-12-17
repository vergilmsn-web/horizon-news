---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 96 条内容中筛选出 20 条重要资讯。

---

1. [Linux privilege escalation on every kernel from v4.20](#item-1) ⭐️ 9.0/10
2. [Tapping Don't Allow did not stop an app from accessing camera in iOS](#item-2) ⭐️ 9.0/10
3. [IEDM 2026 Highlights in Advanced Logic, Memory, and 3D Integration](#item-3) ⭐️ 9.0/10
4. [TSMC chooses Brazos, Texas for $22.6bn fab-site](#item-4) ⭐️ 9.0/10
5. [海光 DCU-4G 性能媲美 GB300，但能效低 6 倍](#item-5) ⭐️ 8.5/10
6. [谷歌发布支持实时语音交互的 Gemini Live 模型](#item-6) ⭐️ 8.0/10
7. [Redis 确认安全漏洞，8.4 兆数据遭窃取](#item-7) ⭐️ 8.0/10
8. [Synopsys 推出 Sentaurus II 连接晶体管物理与封装仿真](#item-8) ⭐️ 8.0/10
9. [意法半导体扩大与亚马逊多年期磷化铟供应合作](#item-9) ⭐️ 8.0/10
10. [Microchip implementing NSA PQC strategy](#item-10) ⭐️ 8.0/10
11. [Q3 datacentre component cost up 202% YoY](#item-11) ⭐️ 8.0/10
12. [EA Is Headed for Savvy Entertainment Under Saudi Arabia's PIF](#item-12) ⭐️ 7.5/10
13. [Toronto passes 1-year ban on AI data centers following concerns about electricity bills, noise, among others](#item-13) ⭐️ 7.5/10
14. [加州警方追回价值两亿美元的被盗英伟达芯片拖车](#item-14) ⭐️ 7.5/10
15. [OEM 将于 2027 年使用重植球封装二手内存生产 5000 万部新手机](#item-15) ⭐️ 7.5/10
16. [悉尼研究者利用阳光和镓提取 95%的废弃物金属](#item-16) ⭐️ 7.5/10
17. [美光 5X00 SSD 因 16 位计数器溢出导致严重性能降级](#item-17) ⭐️ 7.5/10
18. [Backblaze 报告第三季度 96% 的硬盘机群为 20TB 或更大](#item-18) ⭐️ 7.5/10
19. [加拿大通过 C-22 法案，强制数字服务开放后门](#item-19) ⭐️ 7.0/10
20. [The end of Anna's Archive](#item-20) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Linux privilege escalation on every kernel from v4.20](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

A severe Linux privilege escalation vulnerability affecting kernels v4.20 and above has been identified, with proof-of-concept code allowing root access and container escapes, currently mitigated only by disabling the TLS kernel module.

hackernews · MarcScott · 12月17日 00:04 · [社区讨论](https://news.ycombinator.com/item?id=50928210)

**标签**: `#Linux Security`, `#CVE`, `#Kernel Vulnerability`, `#Privilege Escalation`, `#Container Security`

---

<a id="item-2"></a>
## [Tapping Don't Allow did not stop an app from accessing camera in iOS](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 9.0/10

A security researcher demonstrates a Critical iOS vulnerability where user permission settings could be bypassed to access the camera, leading to a patch in recent iOS versions and sparking debate on hardware vs. software camera enforcement.

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**标签**: `#iOS`, `#Security`, `#CVE`, `#Privacy`, `#Mobile`

---

<a id="item-3"></a>
## [IEDM 2026 Highlights in Advanced Logic, Memory, and 3D Integration](https://semiwiki.com/events/377500-iedm-2026-highlights-in-advanced-logic-memory-and-3d-integration/) ⭐️ 9.0/10

The article summarizes key research highlights from the 72nd IEDM, focusing on advancements in logic scaling, memory bandwidth, 3D integration, and power delivery.

rss · SemiWiki · 12月16日 18:00

**标签**: `#Semiconductors`, `#3D Integration`, `#Advanced Logic`, `#Memory`, `#IEDM`

---

<a id="item-4"></a>
## [TSMC chooses Brazos, Texas for $22.6bn fab-site](https://www.electronicsweekly.com/news/business/tsmc-chooses-brazos-texas-for-22-6bn-fab-site-2026-12/) ⭐️ 9.0/10

TSMC has announced the selection of Brazos, Texas for a new $22.6 billion semiconductor manufacturing campus.

rss · Electronics Weekly · 12月16日 06:16

**标签**: `#semiconductors`, `#tsmc`, `#manufacturing`, `#supply-chain`, `#investment`

---

<a id="item-5"></a>
## [海光 DCU-4G 性能媲美 GB300，但能效低 6 倍](https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations) ⭐️ 8.5/10

海光发布了其 DCU-4G AI 加速器，采用 2900 亿晶体管的 chiplet 架构，性能达到英伟达 GB300 的 60%至 70%。该芯片配备 288GB HBM3E 内存，且功耗高达 3,000W。 这一进展代表了中国国产 AI 硬件生态系统在美国出口管制下与科技巨头竞争的关键一步。它凸显了行业的转变：能效成为主要瓶颈，因为 DCU-4G 为了实现稍逊一筹的性能，其功耗几乎是竞争对手的两倍。 在 FP4 运算中，英伟达的单位瓦特性能领先海光 6.49 倍。为了管理 3,000W 的功耗，DCU-4G 依赖于先进的金刚石冷却技术，并且是专为高密度超级节点集群设计的。

rss · Tom's Hardware · 12月16日 17:37

**背景**: 英伟达的 GB300 是基于 Blackwell Ultra 架构的旗舰加速器，它确立了计算密度和内存带宽的新基准。在 AI 硬件设计中，更高的 TDP 需要更先进的冷却和电力基础设施，这会显著增加数据中心的总体拥有成本。所谓的“超级节点”架构允许多个芯片作为一个高吞吐量的单一单元运行，这是现代大规模训练集群的标准方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/trump-said-china-will-have-a-very-good-chip-pretty-soon-hygons-new-3000w-dcu-4g-matches-nvidia-b300s-288gb-hbm3e-with-60-of-its-compute/">Hygon DCU - 4 G AI Chip: 60% NVIDIA B300 Speed, 288GB HBM3E</a></li>
<li><a href="https://www.scmp.com/tech/tech-war/article/3377362/chinas-hygon-unveil-new-gpu-rivals-international-mainstream-products">China’s Hygon to unveil new GPU that rivals ‘international mainstream...</a></li>

</ul>
</details>

**标签**: `#AI Hardware`, `#NVIDIA Competition`, `#Hygon`, `#Power Efficiency`, `#GPU Accelerators`

---

<a id="item-6"></a>
## [谷歌发布支持实时语音交互的 Gemini Live 模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 8.0/10

谷歌发布了 Gemini Live 1 和 Gemini Live Duplex 1，实现了全双工语音交互和带有即时反馈的实时屏幕共享。这些新功能可通过 WebRTC 和 WebSocket API 访问，包括支持异步工具调用和 Google 搜索引用的实时交互 API。 此次发布是实时 AI 智能体的重要里程碑，实现了类似人与人之间自然交流的中断式语音对话。它使开发者能够升级生产环境的语音智能体，并构建具备即时环境反馈和工具集成交互性的应用程序。 开发者可以使用“gemini-live-duplex-1”模型进行开发（支持异步工具调用），或使用“gemini-live-1”升级现有智能体。早期测试发现了一些问题，例如 UI 中的音频滞后现象（文字转录领先于实际语音），以及在未使用耳机而使用扬声器时可能出现的音频反馈回路。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**背景**: 全双工通信允许 AI 在说话的同时听取，且不受中断，相较于以往基于回合制的语音模型是重大改进。WebRTC 是一个开放标准，支持在网页浏览器内实现音频和视频等实时通信功能。将这些技术与 AI 结合，使得智能体能够对视觉和听觉输入做出即时反应。

**社区讨论**: 用户反馈褒贬不一，部分人称赞了功能，而另一些人则注意到明显的音频延迟以及由于麦克风反馈回路导致 Gemini“自言自语”的有趣问题。社区对谷歌的 rapid 进展感到兴奋，认为此次发布连同其他新模型都是该公司从“沉睡的巨人”中苏醒来的证据。

**标签**: `#Gemini`, `#Real-time AI`, `#Voice Agents`, `#WebRTC`, `#Google AI`

---

<a id="item-7"></a>
## [Redis 确认安全漏洞，8.4 兆数据遭窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 8.0/10

Redis 已确认发生了一起安全漏洞事件，其中 26 个客户数据库中的 8.4 兆备份数据被窃取。该公司于 2026 年 12 月 20 日披露了该事件，并提供了关于被破坏资产的详细信息。 该漏洞凸显了云基础设施中数据窃取的日益严峻威胁，并引发了关于 API 权限颗粒度的关键问题。它提醒开发者实施更严格的访问控制，并重新评估其对托管服务的依赖程度。 被窃取的数据量具体标注为 8.4 兆，这一相对较小的数量引发了关于 API 令牌是否应包含数据数量限制的讨论。该事件影响了来自 26 个不同客户数据库的备份。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**背景**: Redis 是一个开源的内存数据结构存储，通常用作数据库、缓存和消息代理。数据窃取是指从计算机系统向外部目的地未授权地传输信息，这是现代网络攻击中常见的目标。

**社区讨论**: 社区成员称赞 Redis 在事件处理中展现出的透明度，并将其与其他大型科技公司进行了有利的对比。讨论的一个重要部分是关于引入新权限维度的需求，例如通过数据量限制访问令牌，以防止未授权的批量下载。

**标签**: `#Security`, `#Incident-Response`, `#Redis`, `#API-Design`, `#DevOps`

---

<a id="item-8"></a>
## [Synopsys 推出 Sentaurus II 连接晶体管物理与封装仿真](https://semiwiki.com/eda/synopsys/377394-synopsys-sentaurus-ii-links-transistor-physics-with-package-simulation/) ⭐️ 8.0/10

Synopsys 于 12 月 10 日宣布推出 Sentaurus II，这是一款新的 TCAD 平台，将半导体工艺和器件仿真器与 Ansys 多物理场分析集成在一起。此次发布还引入了 GPU 加速和 AI 辅助工作流，将晶体管级物理与封装级仿真连接起来。 这种集成通过统一原本孤立的器件和封装仿真任务，显著加速了晶圆厂和 IDM 的研发工作流。它帮助工程师更高效地优化复杂 AI 芯片和先进节点设计中的性能、功耗和可靠性。 该平台将 Synopsys 现有的 Sentaurus 仿真器与 Ansys 的多物理场功能配对，实现热、电、机械相互作用的耦合分析。它依赖 GPU 加速和智能体 AI 来扩展设计探索并加速复杂多变量问题的收敛。

rss · SemiWiki · 12月16日 14:00

**背景**: TCAD（技术计算机辅助设计）是 EDA 的一个分支，用于建模半导体制造和器件操作。传统上，器件物理和封装工程在单独的工具中进行仿真，这使得难以捕捉现代高功耗芯片中出现的耦合效应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Technology_CAD">Technology CAD - Wikipedia</a></li>
<li><a href="https://siliconsemiconductor.net/article/126120/Synopsys_launches_AI-enhanced_TCAD_platform_for_semiconductor_RandD">Synopsys launches AI-enhanced... - Silicon Semiconductor News</a></li>
<li><a href="https://semiwiki.com/eda/ansys-inc/301274-ansys-multiphysics-platform/">Ansys Multiphysics Platform - Read more on SemiWiki</a></li>

</ul>
</details>

**标签**: `#EDA`, `#Semiconductor`, `#TCAD`, `#Synopsys`, `#AI-in-EDA`

---

<a id="item-9"></a>
## [意法半导体扩大与亚马逊多年期磷化铟供应合作](https://www.electronicsweekly.com/news/business/st-extends-inp-supply-deal-with-aws-2026-12/) ⭐️ 8.0/10

ST 宣布与 Amazon Web Services (AWS)达成第二份多年期、数十亿美元的商务合作协议，为 AWS 的光学互连技术平台供应磷化铟（InP）。这一合作延续了双方此前的协议，扩大了其战略合作范围。 该合作意义重大，因为 InP 是高速光学互连的关键基础，而光学互连正在成为 AI 和高性能计算（HPC）数据中心的瓶颈。数十亿美元的供应协议确保了 AWS 能够建设用于可扩展、高性能计算所需的光子基础设施。 该协议针对云和 AI 数据中心的光学引擎，这些引擎集成了 InP 激光技术、硅光子和先进封装技术。承诺的规模反映了光学网络行业对 InP 供应的迫切需求和当前的供应受限状况。

rss · Electronics Weekly · 12月16日 09:01

**背景**: 磷化铟是一种 III-V 族化合物半导体，用于制造高速激光器和光电探测器，因为它能在光纤损耗极低的波长下产生光，而标准硅材料则不具备此特性。随着 AI 数据中心的扩张，光纤价格已翻了三倍，InP 甚至受到出口管制的影响，使其成为关键的供应链组件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/08/06/news-inp-shortage-emerges-as-ai-optical-interconnect-bottleneck/">[News] InP Shortage Emerges as AI Optical Interconnect Bottleneck</a></li>
<li><a href="https://en.wikipedia.org/wiki/Indium_phosphide">Indium phosphide - Wikipedia</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#optical_interconnects`, `#aws`, `#datacenter`, `#supply_chain`

---

<a id="item-10"></a>
## [Microchip implementing NSA PQC strategy](https://www.electronicsweekly.com/news/business/microchip-implementing-nsa-pqc-strategy-2026-12/) ⭐️ 8.0/10

Microchip Technology is actively implementing post-quantum cryptography solutions to help customers comply with the US NSA's accelerated transition strategy.

rss · Electronics Weekly · 12月16日 06:12

**标签**: `#Post-Quantum Cryptography`, `#Security`, `#Hardware`, `#Compliance`, `#NSA`

---

<a id="item-11"></a>
## [Q3 datacentre component cost up 202% YoY](https://www.electronicsweekly.com/news/business/q3-datacentre-component-cost-up-202-yoy-2026-12/) ⭐️ 8.0/10

Q3 datacenter semiconductor and component revenue rose 202% year-over-year, driven primarily by a sixfold increase in DRAM prices and a fourfold increase in storage revenue.

rss · Electronics Weekly · 12月16日 06:08

**标签**: `#Datacenter`, `#Hardware`, `#Supply Chain`, `#Economics`

---

<a id="item-12"></a>
## [EA Is Headed for Savvy Entertainment Under Saudi Arabia's PIF](https://www.techpowerup.com/355891/ea-is-headed-for-savvy-entertainment-under-saudi-arabias-pif) ⭐️ 7.5/10

Saudi Arabia's PIF is proposing to reorganize Savvy Entertainment to include Electronic Arts, Scopely, and ESL FACEIT Group under a new unified structure.

rss · TechPowerUp News · 12月16日 23:35

**标签**: `#Gaming Industry`, `#M&A`, `#Saudi Arabia`, `#Electronic Arts`, `#Business`

---

<a id="item-13"></a>
## [Toronto passes 1-year ban on AI data centers following concerns about electricity bills, noise, among others](https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium) ⭐️ 7.5/10

Toronto city council passed a 22-2 vote to impose a one-year moratorium on new data centers over 54,000 square feet, citing concerns about electricity costs and noise.

rss · Tom's Hardware · 12月16日 20:00

**标签**: `#AI-Data-Centers`, `#Regulation`, `#Urban-Policy`, `#Infrastructure`, `#Energy`

---

<a id="item-14"></a>
## [加州警方追回价值两亿美元的被盗英伟达芯片拖车](https://www.tomshardware.com/pc-components/gpus/two-stolen-trailers-containing-usd200-million-in-nvidia-chips-recovered-in-california-police-say-investigation-is-ongoing-two-arrested-after-tractor-trailer-reported-on-freeway-pulled-over) ⭐️ 7.5/10

加州警方成功追回两辆装有价值约 2 亿美元英伟达芯片的被盗拖车，两名嫌疑人已被逮捕，当局表示调查正在进行中，未来可能会有更多逮捕行动。 这一高价值事件凸显了在人工智能硬件需求极高的时期，半导体供应链中存在的安全漏洞，强调了加强物流运输安全以保护昂贵电子元件的必要性。 追回过程涉及警方从安大略省追踪一辆牵引拖车，随后发现了另一辆装满英伟达硬件的拖车，目前调查正在积极开展中，警方暗示可能会有更多嫌疑人被捕。

rss · Tom's Hardware · 12月16日 16:03

**背景**: 英伟达芯片是数据中⼼和⼈⼯智能系统的关键组件，因此成为有组织的犯罪活动针对的对象。半导体运输通常通过长途卡车进⾏，由于硬件在黑市上的转售价值极⾼，这些运输⽅式容易遭受盗窃和货物篡改。

**标签**: `#Nvidia`, `#Supply Chain`, `#Security`, `#Hardware`, `#News`

---

<a id="item-15"></a>
## [OEM 将于 2027 年使用重植球封装二手内存生产 5000 万部新手机](https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments) ⭐️ 7.5/10

智能手机原始设备制造商 (OEM) 正在将越来越多的重植球封装二手 DRAM 芯片用于 2027 年的 5000 万部新手机中。这种从旧设备中回收并重新焊接内存的做法激增了 150%，占全球智能手机出货量的 4.9%。 供应链实践的这种转变意义重大，它反映了在内存成本上升和人工智能驱动的半导体产能重新分配压力下，制造标准的重大改变。这对购买预算设备的消费者而言，可能会带来潜在的产品可靠性问题。 重植球封装内存源自交易价格为 10 至 60 美元的二手智能手机主板，这些主板在经过分类、清洁、测试以及更换焊球后才进入市场。这一趋势主要面向入门级智能手机市场，以帮助制造商抵消供应链限制。

rss · Tom's Hardware · 12月16日 11:55

**背景**: DRAM 重植球（Reballing）是一种将二手内存芯片从废弃电子设备中移除并准备重新使用的工艺，主要通过重新焊接连接芯片与电路板的小型焊球来实现。由于全球半导体制造产能永久性地向人工智能基础设施转移，导致消费级设备供应紧张和价格上涨，这种做法变得越来越普遍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://counterpointresearch.com/en/insights/refurbished-memory-to-power-over-50-million-smartphones-in-2027">Refurbished Memory to Power Over 50 Million Smartphones in</a></li>
<li><a href="https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments">Smartphone makers are melting used RAM off... | Tom's Hardware</a></li>

</ul>
</details>

**标签**: `#Hardware`, `#Supply Chain`, `#Mobile`, `#Manufacturing`, `#DRAM`

---

<a id="item-16"></a>
## [悉尼研究者利用阳光和镓提取 95%的废弃物金属](https://www.tomshardware.com/tech-industry/sunlight-based-method-extracts-up-to-95-percent-of-gold-and-precious-metals-from-e-waste-new-method-uses-gallium-water-and-sunlight-ditches-toxic-cyanide-and-high-heat-furnaces) ⭐️ 7.5/10

悉尼大学的研究人员开发了一种创新的提取工艺，利用液态镓和阳光从电子废弃物中回收高达 95%的贵金属。这种方法消除了对高温熔炉和有毒氰化物的需求。 这一可持续冶金突破降低了电子废物回收的环境毒性和能源消耗，直接解决了关键的工业痛点。它通过提供从废弃电子设备中回收关键金属的更清洁替代方案，促进了循环经济。 该过程涉及将液态镓和水放入反应器中以吸收阳光，无需传统的苛刻处理即可实现高纯度。虽然 Tom's Hardware 文章引用了 95%的提取率，但其他报道指出该工艺可以回收特定金属（如黄金）的纯度高达 99.8%。

rss · Tom's Hardware · 12月16日 11:30

**背景**: 电子废弃物中含有黄金、白银和铂等有价值的金属，但传统的回收方法通常依赖有毒的氰化物溶液和高温冶炼，造成严重污染。镓是一种通用的金属，常用于半导体和电子产品，使其成为现代技术和可再生能源基础设施的关键材料。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://interestingengineering.com/energy/liquid-gallium-sunlight-precious-metal-recovery-e-waste">E - waste recycling process recovers precious metals at 99.8% purity</a></li>
<li><a href="https://en.wikipedia.org/wiki/Gold_cyanidation">Gold cyanidation - Wikipedia</a></li>

</ul>
</details>

**标签**: `#E-waste`, `#Sustainable Technology`, `#Materials Science`, `#Green Energy`, `#Metallurgy`

---

<a id="item-17"></a>
## [美光 5X00 SSD 因 16 位计数器溢出导致严重性能降级](https://www.tomshardware.com/pc-components/ssds/micron-5x00-ssds-throttle-to-1-mb-s-after-65-535-hours-due-to-a-16-bit-counter-bug-continuous-debug-logging-clogs-controller-resources) ⭐️ 7.5/10

美光 5X00 系列 SSD 存在一个 16 位计数器 bug，导致设备在运行约 65,535 小时后性能严重降级至 1 MB/s，必须升级固件才能解决问题。 这一严重的可靠性缺陷影响了企业和服务器存储系统，对在长期部署中运行这些 SSD 的组织构成了重大的运营风险，尤其是当数据完整性和吞吐量至关重要时。 具体的技术根本原因是 16 位定时器发生整数溢出，将最大连续运行时间限制在约 7.5 年，之后便会触发性能降级。

rss · Tom's Hardware · 12月16日 11:05

**背景**: 美光 5X00 是一款企业级固态硬盘（SSD）系列，广泛用于数据中心和服务器环境。在嵌入式系统中，使用对于长时间运行而言过小的数据类型作为计数器，是导致多年稳定运行后突然出现硬件故障的常见“溢出”bug 来源。

**标签**: `#Hardware`, `#SSD`, `#Storage`, `#Firmware`, `#Bug`

---

<a id="item-18"></a>
## [Backblaze 报告第三季度 96% 的硬盘机群为 20TB 或更大](https://www.tomshardware.com/pc-components/storage/cloud-backup-firm-backblaze-forced-into-buying-hefty-20tb-hdds-by-ai-fuelled-hardware-shortages-96-percent-of-its-17-320-were-20tb-or-larger-in-q3) ⭐️ 7.5/10

云存储提供商 Backblaze 披露，由 AI 驱动的硬件短缺迫使其采购大容量硬盘，导致其第三季度 17,320 块硬盘组成的机群中，96% 的型号在 20TB 或更大。 这种转变表明，AI 数据中心的需求正在显著收紧全球 HDD 供应链，迫使大规模备份提供商在不利的市场条件下接受更高容量的硬盘。这对系统架构师来说是一个重要的早期预警，表明云基础设施的批量存储成本和供应正变得越来越受限。 96% 的机群为 20TB 或更大的数据点凸显了备份市场中 14-16TB 硬盘的快速淘汰，尽管 Backblaze 指出即便没有短缺，他们本计划向更大容量转移。该公司分析了 36 万多块硬盘，并报告了 1.30% 的年化故障率，表明即便平均硬盘容量攀升，可靠性仍保持稳定。

rss · Tom's Hardware · 12月16日 10:46

**背景**: Backblaze 是一家主要的云备份公司，它以发布季度硬盘机群可靠性数据而闻名，是企业存储工程的关键基准。AI 数据中心需要大量的高速存储，这导致了对企业级硬盘（HDD）和固态硬盘（SSD）需求的激增，从而引发了全球硬件短缺，价格不断上涨，预订等待时间也随之增加。这种紧张的市场状况意味着，标准的商用或大容量硬盘正被分流至高优先级的 AI 工作负载，使得备份和归档提供商的选择越来越少。

**标签**: `#Storage`, `#AI Infrastructure`, `#Hardware Shortage`, `#Backblaze`, `#HDD`

---

<a id="item-19"></a>
## [加拿大通过 C-22 法案，强制数字服务开放后门](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

加拿大通过了 C-22 法案，该法案强制数字服务无需司法授权即可实施监控功能，导致 Windscribe 等公司停止在加拿大的业务。 该立法在加密服务中创建了安全后门，导致公司撤离，并引发对国家安全隐患和个人隐私权利的担忧。 该法案允许在未经法庭许可的情况下秘密追踪用户位置、联系人和应用使用情况，时间最长可达六个月，立法机构中所有反对党均对此表示反对。

hackernews · slopinthebag · 12月16日 23:44

**背景**: C-22 法案是加拿大的一项法律，要求数字服务在产品中构建监控工具。此类强制要求常存在争议，因为它会创建可能被恶意行为者利用的安全后门。加拿大的立法程序包括众议院和参议院的辩论，重大法案可能依据《权利与自由宪章》在法庭上受到质疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.le-vpn.com/canada-bill-c-22-lawful-access-vpn/">Canada Bill C - 22 Explained: Lawful Access and VPNs | Le VPN</a></li>
<li><a href="https://www.virtru.com/blog/privacy/backdoors">The Illusion of Secure Backdoors : Lessons from China’s Hack on AT...</a></li>

</ul>
</details>

**社区讨论**: 用户对该立法表示不满，并敦促联系国会议员。技术社区强调了强制访问带来的安全风险，引用了针对美国电信公司的“咸飓风”网络攻击案例，并指出《加拿大权利与自由宪章》第 8 条可作为质疑该法案的法律依据。

**标签**: `#cybersecurity`, `#legislation`, `#privacy`, `#Canada`, `#backdoors`

---

<a id="item-20"></a>
## [The end of Anna's Archive](https://annas-archive.gl/) ⭐️ 7.0/10

The Hacker News community discusses the shutdown of Anna's Archive, reflecting on its importance as an alternative resource for researchers and the public, while debating the sustainability of informal knowledge-sharing systems.

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**标签**: `#academic-research`, `#open-access`, `#data-archiving`, `#censorship`, `#community-discussion`

---