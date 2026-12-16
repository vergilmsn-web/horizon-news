---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 95 条内容中筛选出 20 条重要资讯。

---

1. [预印本声称椭圆曲线离散对数问题存在亚指数时间算法](#item-1) ⭐️ 9.0/10
2. [2025 年 Q3 数据中心组件成本同比暴涨 202%](#item-2) ⭐️ 9.0/10
3. [英伟达暂停向中国大陆出口四款专业显卡](#item-3) ⭐️ 8.5/10
4. [AI agents at Anthropic now outnumber employees 8 to 1](#item-4) ⭐️ 8.5/10
5. [China's DeepSeek trained its newest AI on Huawei’s Ascend 950DT alongside Nvidia GPUs](#item-5) ⭐️ 8.5/10
6. [Researcher releases iOS zero-day after no response from Apple](#item-6) ⭐️ 8.0/10
7. [AI attack tools are making margin calls on tech debt](#item-7) ⭐️ 8.0/10
8. [Comma.ai 发布 OpenPilot 1.0，采用端到端驾驶系统](#item-8) ⭐️ 8.0/10
9. [TSMC 在 IEDM 2026 上通过设计工艺协同优化提升 2nm SRAM 性能](#item-9) ⭐️ 8.0/10
10. [无电池光伏边缘视觉限制的工程分析](#item-10) ⭐️ 8.0/10
11. [博通因 OpenAI 推理需求扩展定制 AI 芯片市场](#item-11) ⭐️ 8.0/10
12. [2026 CXL 现状：Meta 投产，无认证交换机](#item-12) ⭐️ 7.5/10
13. [三星提前 48GB HBM4E 量产至 2027 年 3 月](#item-13) ⭐️ 7.5/10
14. [Rtings discovers TV firmware mentioning their name, used to cheat during testing (video)](#item-14) ⭐️ 7.0/10
15. [Gemini Decision 2](#item-15) ⭐️ 7.0/10
16. [Way faster lossless compression with LLMs](#item-16) ⭐️ 7.0/10
17. [AMD 详述 Radeon RX 7000 vBIOS 更新背后的安全漏洞](#item-17) ⭐️ 6.5/10
18. [Windows 11 26H2 可能是最后一个支持传统 BIOS 模式的版本](#item-18) ⭐️ 6.5/10
19. [受 AI 硬件短缺影响，Backblaze 被迫采购 96%的 20TB 以上硬盘](#item-19) ⭐️ 6.5/10
20. [爱好者使用大语言模型预测神秘的俄罗斯 UVB-76 广播](#item-20) ⭐️ 6.5/10

---

<a id="item-1"></a>
## [预印本声称椭圆曲线离散对数问题存在亚指数时间算法](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026) ⭐️ 9.0/10

Kaiyi Zhang 的一份争议性预印本声称能以 L[1/2]时间（即亚指数时间）解决椭圆曲线离散对数问题。目前该论文正面临社区对其来源的审查，因为其明确标注未经历传统的人工同行评审。 如果椭圆曲线离散对数问题的亚指数时间算法得到证实，将彻底破坏现代椭圆曲线密码学，迫使行业立即且大规模迁移至后量子密码标准。此事件是对密码学社区区分具有革命性的数学与不可行的'银河系级'算法能力的重大考验。 按照现有表述，特定的时间界 L[1/2, c=√12]使该攻击在现实曲线中目前不可行，其与现有算法的交叉点位于任何可计算能力的极限之外。专家们还在调查这项工作究竟是 AI 生成的，还是属于一类全新的算法。

hackernews · vedanshbhartia · 12月16日 03:48 · [社区讨论](https://news.ycombinator.com/item?id=50914594)

**背景**: 椭圆曲线离散对数问题（ECDLP）是保护大多数现代公钥密码协议的密码学假设。针对 ECDLP 的标准时间复杂度算法通常需要指数级时间，这使得当前的密码系统安全；然而，亚指数的 L[1/2]时间复杂度在理论上是打破系统的潜在威胁。在计算复杂性理论中，'银河系级算法'指那些时间复杂度极其庞大、在现实中完全无法执行但理论上存在的算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3187">A Subexponential Time Algorithm for Elliptic Curve Discrete ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者对该论文当前构成实际威胁持高度怀疑态度，指出其参数在现实中不可行，但同时对 AI 辅助数学研究的快速加速感到警惕。社区正在积极辩论该论文来源的可信度，有人认为其博士导师的背书增加了可信度，而另一些人则指出如此快的进度凸显了加速采用后量子密码技术的必要性。

**标签**: `#cryptography`, `#elliptic-curve`, `#discrete-logarithm`, `#theoretical-cs`, `#preprint`

---

<a id="item-2"></a>
## [2025 年 Q3 数据中心组件成本同比暴涨 202%](https://www.electronicsweekly.com/news/business/q3-datacentre-component-cost-up-202-yoy-2026-12/) ⭐️ 9.0/10

第三季度数据中心半导体和组件收入同比上升 202%，主要驱动力是 DRAM 价格上涨六倍和存储价格上涨四倍。 这种剧烈的飙升标志着 AI 基础设施和云服务成本结构的重大转变，直接影响部署大语言模型（LLM）的经济性。 收入增长主要归因于价格的急剧上涨，而非仅仅是销量的增加，内存和存储部门占成本增长的大部分。

rss · Electronics Weekly · 12月16日 06:08

**背景**: 近年来，AI 工作负载的迅速扩展对高带宽内存（HBM）和大容量存储产生了不可满足的需求，其速度超过了主要芯片制造商的供应能力。因此，DRAM 和 NAND 闪存等通用组件的价格飙升，导致数据中心运营商的总体资本支出随之上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://inf.news/en/digital/6209a7c8ef380f293e4f903df3285fd0.html">Mobile phone price hikes are coming suddenly, should you buy now or...</a></li>
<li><a href="https://hyperpc.ru/blog/gaming-pc/dram-market-crisis">Кризис DRAM 2025 –2026: почему дорожает оперативная память...</a></li>

</ul>
</details>

**标签**: `#Hardware`, `#Semiconductors`, `#Datacenters`, `#Cost Analysis`, `#AI Infrastructure`

---

<a id="item-3"></a>
## [英伟达暂停向中国大陆出口四款专业显卡](https://www.techpowerup.com/355841/nvidia-halts-rtx-pro-5500-and-rtx-pro-6000d-shipments-to-china) ⭐️ 8.5/10

英伟达为遵守最新的美国出口管制规定，已暂停向中国大陆出口 L20、RTX PRO 5000、RTX PRO 5500 以及 RTX PRO 6000D 四款 GPU。此举影响了专业工作站领域，其中包括 9 月才刚刚上市的 RTX PRO 5500。 这一进展极大地限制了中国获取高端专业硬件的渠道，直接影响了依赖英伟达软件栈进行小型模型训练和推理的 AI 实验室及企业。这凸显了美国出口管制快速纳入了基于 Blackwell 架构的新 GPU，使芯片行业的地缘政治和技术格局更加紧张。 RTX PRO 5500 采用 GB202 芯片，拥有 21,760 个 CUDA 核心，数量与消费级 RTX 5090 相同，但配备了 84 GB 的 GDDR7 显存，通过 416 位内存总线提供约 1,398 GB/s 的带宽。目前尚无迹象表明这些被禁运的 GPU 何时能恢复出口。

rss · TechPowerUp News · 12月15日 17:13

**背景**: 美国出口管制限制先进半导体向中国出口，旨在维持技术领先优势并防止其用于军事目的。英伟达 GB202 芯片基于 Blackwell 微架构，采用 5 纳米工艺制造，具有巨大的芯片面积和极高的晶体管数量。GDDR7 内存技术相比上一代 GDDR6 提供更高的带宽，对于高性能计算和专业可视化工作负载至关重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techpowerup.com/gpu-specs/nvidia-gb202.g1072">NVIDIA GB 202 GPU Specs | TechPowerUp GPU Database</a></li>
<li><a href="https://www.partitionwizard.com/news/gddr6-vs-gddr6x-vs-gddr7.html">GDDR 6 vs GDDR 6 X vs GDDR 7 : Differences Between Them</a></li>
<li><a href="https://www.foreignaffairs.com/interviews/gina-raimondo-taming-chinas-tech-power">Interview With Gina Raimondo: Taming China ’s Tech Power</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#Export Controls`, `#GPU Hardware`, `#China Market`, `#Geopolitics`

---

<a id="item-4"></a>
## [AI agents at Anthropic now outnumber employees 8 to 1](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-agents-at-anthropic-now-outnumber-employees-8-to-1-companys-43-000-agent-workforce-finishes-multi-year-projects-in-months-and-generates-99-percent-of-internal-messages) ⭐️ 8.5/10

Anthropic's internal AI agent workforce has grown to outnumber its human employees by 8-to-1, dramatically accelerating project timelines and generating the vast majority of internal communications.

rss · Tom's Hardware · 12月15日 17:05

**标签**: `#AI Agents`, `#Anthropic`, `#Enterprise AI`, `#Automation`, `#Future of Work`

---

<a id="item-5"></a>
## [China's DeepSeek trained its newest AI on Huawei’s Ascend 950DT alongside Nvidia GPUs](https://www.tomshardware.com/tech-industry/artificial-intelligence/deepseek-trained-its-newest-v4-1-flash-on-huaweis-ascend-950dt-alongside-nvidia-gpus-in-its-own-tests-the-model-now-writes-ascend-kernels-that-run-about-3-57x-faster-than-its-predecessor) ⭐️ 8.5/10

DeepSeek's V4.1-Flash model was jointly trained on Nvidia and Huawei Ascend 950DT GPUs, achieving significant performance improvements in kernel execution speed.

rss · Tom's Hardware · 12月15日 11:05

**标签**: `#DeepSeek`, `#Huawei Ascend`, `#AI Hardware`, `#China Tech`, `#GPU Training`

---

<a id="item-6"></a>
## [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

A researcher publicly disclosed an iOS zero-day vulnerability allowing unauthorized data exfiltration between apps, sparking debate about Apple's responsiveness to security reports.

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**标签**: `#iOS`, `#Security`, `#Vulnerability`, `#Apple`, `#Zero-day`

---

<a id="item-7"></a>
## [AI attack tools are making margin calls on tech debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 8.0/10

AI-driven attack tools are significantly increasing the security burden, creating a 'margin call' on technical debt because defensive responses remain largely manual and slow compared to automated adversaries.

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**标签**: `#AI Security`, `#Cybersecurity`, `#Technical Debt`, `#Automation`, `#Threat Modeling`

---

<a id="item-8"></a>
## [Comma.ai 发布 OpenPilot 1.0，采用端到端驾驶系统](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai 正式发布了 OpenPilot 1.0，这是其开源自动驾驶项目的重要里程碑。新版本采用基于 1000 万分钟人类驾驶数据学习而成的端到端驾驶模型。 此次发布标志着消费级自动驾驶向现代端到端 AI 架构的重大转变，推动了开源项目在技术上的边界。它也凸显了训练数据可扩展性与现实世界部署安全记录之间持续存在的争议。 该系统依赖于包含 1000 万分钟人类驾驶数据的数据集，一些专家认为这可能不足以覆盖罕见的边缘情况。此外，该项目因其安全记录受到审查，报告称其历史上至少涉及两起事故和三名遇难者。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**背景**: OpenPilot 是 Comma.ai 开发的一个流行的开源项目，为数百万辆汽车提供高级驾驶辅助功能，如自动车道保持和自适应巡航控制。与传统基于规则的系统不同，端到端学习使用深度神经网络将传感器输入直接映射为驾驶指令，模拟人类学习驾驶的方式。

**社区讨论**: 社区反响褒贬不一，长期用户称赞该硬件带来的生活质量改善，而其他人则对系统的安全记录以及训练数据不足表示严重担忧。部分用户建议采用替代用例，例如作为新手司机的驾驶教练，而非完全自动驾驶。

**标签**: `#Autonomous Driving`, `#AI/ML`, `#Comma.ai`, `#End-to-End Learning`, `#Open Source`

---

<a id="item-9"></a>
## [TSMC 在 IEDM 2026 上通过设计工艺协同优化提升 2nm SRAM 性能](https://semiwiki.com/semiconductor-manufacturers/tsmc/377550-how-tsmc-boosted-2-nm-sram-cell-current-by-7-without-sacrificing-yield/) ⭐️ 8.0/10

TSMC 在 IEDM 2026 上展示了其 2 纳米纳米片 SRAM 的成功优化，在保持良率的同时，将位单元电流提高了 7%，并将最大工作电压提升了超过 100 mV。 这一优化对高性能计算和 AI 芯片设计具有重要现实意义，因为它在提升先进制程下内存密度和速度时，避免了良率下降的问题。 这些性能提升是通过设计工艺协同优化（DTCO）实现的，该方法结合了特定的工艺变更与优化的 SRAM 布局设计。

rss · SemiWiki · 12月15日 18:00

**背景**: 随着晶体管制程缩小到 2 纳米节点，由于短沟道效应等物理限制，维持 SRAM 的稳定性和电流驱动能力变得极具挑战性。设计工艺协同优化（DTCO）是一种协作方法，它使芯片架构师和工艺工程师在设计的早期阶段紧密合作，以确保电路布局能够充分利用底层制造工艺的优势。

**标签**: `#TSMC`, `#2nm`, `#SRAM`, `#IEDM`, `#DTCO`

---

<a id="item-10"></a>
## [无电池光伏边缘视觉限制的工程分析](https://www.eetimes.com/where-battery-free-edge-vision-works-and-where-the-physics-fails/) ⭐️ 8.0/10

《电子工程时代》的分析考察了光伏供电的边缘视觉节点所面临的物理限制，确定了无电池视觉系统在实际场景中可行的区域，以及能量收集受限失效的区域。 此分析阐明了低功耗自主 AI 硬件在实验室基准与实际部署之间的关键差距，指导工程师设计避免能量耗竭的现实系统。 研究强调，尽管基于 NPU 的推理在毫焦耳级别高效，但实际建筑环境中系统的总能耗超过了光伏收集器通常提供的能量，导致在低光照或高功耗状态下失效。

rss · EE Times · 12月16日 06:40

**背景**: 无电池边缘视觉是指完全由采集的能量（如室内光伏）供电的 AI 摄像机节点，而非使用电池。NPU（神经处理单元）加速机器学习推理，使其具备毫焦耳级别的效率。然而，维持恒定“始终开启”的状态以流式传输或监控数据需要稳定的能量，而物理太阳能电池在阴影或昏暗光照下通常无法提供这种能量。

**标签**: `#Edge AI`, `#Embedded Systems`, `#Energy Harvesting`, `#Computer Vision`

---

<a id="item-11"></a>
## [博通因 OpenAI 推理需求扩展定制 AI 芯片市场](https://www.eetimes.com/broadcom-bets-on-a-bigger-market-for-custom-ai-chips/) ⭐️ 8.0/10

博通正扩大其在定制 AI 加速器芯片领域的专注度，特别针对日益增长的推理工作负载市场。这一战略转变以 OpenAI 的 Jalapeño 项目这一联合芯片计划为标志。 随着推理工作负载预计在 2027 年前主导 AI 算力需求，博通转向专用硅芯片的做法可能会改变与通用 GPU 的竞争格局。此举验证了主要 AI 公司向垂直整合转型的趋势。 OpenAI 的 Jalapeño 芯片专为推理设计，成本显著低于通用替代方案，并计划于年底前进入数据中心。博通充当生产合作伙伴，而 Google 和 Anthropic 等客户则提供针对特定模型优化的自有架构。

rss · EE Times · 12月15日 23:00

**背景**: 推理是指运行训练好的 AI 模型以产生输出的过程，与训练阶段不同。虽然通用 GPU 功能强大，但定制专用集成电路（ASIC）在特定推理任务中提供更优越的效率和性价比。大型科技公司正越来越多地构建自有芯片，以减少对外部硬件供应商的依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vncmac.com/en/blog/2026-openai-jalapeno-chip-broadcom-inference-nvidia-2026.html">OpenAI Jalapeño Chip : 50% Cheaper Inference | VNCMac</a></li>
<li><a href="https://in.tradingview.com/news/zacks:1672ce5c6094b:0-broadcom-avgo-thrives-in-custom-ai-explosion/">Broadcom (AVGO) Thrives in Custom AI Explosion — TradingView...</a></li>
<li><a href="https://themeridiem.com/ai-machine-learning/2026/04/06/custom-ai-chips-cross-into-strategic-necessity-as-broadcom-expands-deals">Custom AI Chips Cross Into Strategic Necessity as Broadcom ...</a></li>

</ul>
</details>

**标签**: `#AI Hardware`, `#Broadcom`, `#Custom Silicon`, `#Inference`, `#Semiconductors`

---

<a id="item-12"></a>
## [2026 CXL 现状：Meta 投产，无认证交换机](https://www.tomshardware.com/pc-components/dram/the-cxl-state-of-play-in-2026-ddr4-returns-to-servers-no-certified-switches-yet-and-memory-pooling-limited-to-one-confirmed-deployment) ⭐️ 7.5/10

2026 年报告显示，Meta 已部署 CXL 内存扩展，Microsoft 处于预览阶段，阿里云则提供有限发布的池化内存服务。报告还指出，经过认证的 CXL 交换机尚未可用，且 DDR4 正在重返服务器市场。 该更新阐明了 CXL 在行业中的实际成熟度，强调内存池化目前仍局限于特定数据库用例，而非通用基础设施。这为评估新内存互连标准采用的数据中心架构师提供了关键参考。 目前，阿里云使用 PolarDB for MySQL 的实现是唯一的具名生产级 CXL 内存池化案例，运行在 CXL 2.0 交换机之上。认证交换机的缺失表明多主机内存共享基础设施仍处于开发阶段。

rss · Tom's Hardware · 12月15日 22:11

**背景**: CXL（计算快速链接）是一种基于 PCIe 的开放互连标准，允许处理器、内存设备和加速器之间共享内存。虽然 CXL 1.1 仅支持内存扩展，但 CXL 2.0 引入了内存池化和交换功能，实现了更灵活的数据中心内存管理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://computeexpresslink.org/">Homepage - Compute Express Link</a></li>
<li><a href="https://www.talospace.com/2022/07/cxl-is-going-to-eat-omis-lunch.html">CXL is going to eat OMI's lunch</a></li>

</ul>
</details>

**标签**: `#CXL`, `#Memory`, `#Data Centers`, `#Hardware`, `#Infrastructure`

---

<a id="item-13"></a>
## [三星提前 48GB HBM4E 量产至 2027 年 3 月](https://www.tomshardware.com/pc-components/dram/samsung-reportedly-fast-tracks-48gb-hbm4e-to-march-2027-second-straight-head-start-over-sk-hynix-despite-nvidias-reported-rubin-ultra-cuts) ⭐️ 7.5/10

据报道，三星已将其 48GB HBM4E 内存芯片的量产时间提前至 2027 年 3 月。这一决定使该公司比原计划提前了大约三个月。 这一战略举措使三星在高频宽内存市场上领先于 SK 海力士。由于英伟达 Rubin Ultra 芯片需求发生变化的报道，此举可能对英伟达的供应链及更广泛的 AI 基础设施规划产生重大影响。 新的 48GB 堆栈额定速度高达 16 Gbps，超过了 HBM4 每引脚 11.7 Gbps 的性能。这些芯片代表了从先前 36GB 最大堆栈密度上的显著提升。

rss · Tom's Hardware · 12月15日 11:35

**背景**: 高带宽内存（HBM）是先进 AI 处理器中使用的一种关键技术，它通过垂直堆叠多个内存裸片来实现比标准 DDR 内存高得多的数据带宽。随着 AI 工作负载的增长，对 HBM4E 等更高容量 HBM 芯片的需求正在增加，这使得生产时机成为三星和 SK 海力士等制造商之间的关键竞争因素。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/dram/samsung-reportedly-fast-tracks-48gb-hbm4e-to-march-2027-second-straight-head-start-over-sk-hynix-despite-nvidias-reported-rubin-ultra-cuts">Samsung reportedly fast-tracks 48 GB HBM 4E to... | Tom's Hardware</a></li>
<li><a href="https://infofortech.com/rambus-targets-ai-memory-bottlenecks-with-new-hbm4e-controller-ip/">Rambus targets AI memory bottlenecks with new HBM 4 E controller IP...</a></li>

</ul>
</details>

**标签**: `#Hardware`, `#Memory`, `#AI-Infrastructure`, `#Supply-Chain`, `#Samsung`

---

<a id="item-14"></a>
## [Rtings discovers TV firmware mentioning their name, used to cheat during testing (video)](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings discovered that TV manufacturers, including LG, included hidden firmware routines specifically designed to manipulate test results for judder and brightness, prompting a discussion on benchmark integrity and potential fraud in consumer electronics.

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**标签**: `#consumer-electronics`, `#benchmarking`, `#integrity`, `#LG`, `#TV`

---

<a id="item-15"></a>
## [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 7.0/10

Google releases Gemini Decision 2, a specialized model that the Hacker News community tests on niche tasks like Latin grammar analysis and coin identification, highlighting its strong performance on out-of-distribution problems compared to other models.

hackernews · ravenical · 12月15日 22:07 · [社区讨论](https://news.ycombinator.com/item?id=50911482)

**标签**: `#AI-Models`, `#Google`, `#Gemini`, `#NLP`, `#Evaluation`

---

<a id="item-16"></a>
## [Way faster lossless compression with LLMs](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/) ⭐️ 7.0/10

This article demonstrates that using a lightweight LLM combined with arithmetic coding can achieve faster lossless compression than traditional methods, sparking a detailed community debate on the practicality and fair comparison of LLM-based compression techniques.

hackernews · fzliu · 12月16日 01:42 · [社区讨论](https://news.ycombinator.com/item?id=50913660)

**标签**: `#Compression`, `#LLM`, `#Algorithms`, `#Systems`

---

<a id="item-17"></a>
## [AMD 详述 Radeon RX 7000 vBIOS 更新背后的安全漏洞](https://www.techpowerup.com/355850/amd-details-security-flaws-behind-radeon-rx-7000-vbios-updates) ⭐️ 6.5/10

AMD 公开披露了 Radeon RX 7000 GPU 的安全漏洞详情，包括视频引导加载程序中的关键输入验证漏洞以及安全处理器中的相关问题。

rss · TechPowerUp News · 12月15日 21:31

**标签**: `#AMD`, `#GPU Security`, `#Vulnerability Disclosure`, `#Radeon RX 7000`, `#Firmware`

---

<a id="item-18"></a>
## [Windows 11 26H2 可能是最后一个支持传统 BIOS 模式的版本](https://www.techpowerup.com/355843/windows-11-26h2-could-be-the-last-version-to-run-in-legacy-bios-mode) ⭐️ 6.5/10

微软宣布 Windows 11 26H2 将是最后一个支持传统 BIOS 启动的版本，下一代 Windows 11 和 Windows Server 将彻底移除传统引导组件。这意味着未来版本将严格要求使用 UEFI 启动，并停止支持 Hyper-V 第一代虚拟机及兼容性支持模块 (CSM)。 此举将影响大量仍依赖传统 BIOS 启动的旧硬件和传统虚拟化环境，迫使用户升级其硬件或固件以支持 UEFI。这代表了针对旧技术的重大清理工作，旨在通过强制使用支持安全启动 (Secure Boot) 的现代 UEFI 系统来提升系统安全性。 这一变更将率先出现在 2026 年 1 月初的 Windows Insider 预览版中，但目前尚未公布最终纯 UEFI 版本的官方发布日期。与以往用户可以绕过 UEFI 要求的版本不同，这次用于传统 BIOS 的启动代码将被彻底移除，使得任何绕过方法均永久失效。

rss · TechPowerUp News · 12月15日 20:09

**背景**: UEFI (统一可扩展固件接口) 是取代传统 BIOS 的现代标准，旨在提供更安全和灵活的启动环境。传统 BIOS 系统通过现代主板上的兼容性支持模块 (CSM) 进行引导，该模块用于模拟旧的 BIOS 环境。Hyper-V 第一代是微软虚拟化软件中较旧的虚拟机类型，用于模拟传统 BIOS，而第二代则原生以 UEFI 模式启动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vinchin.com/vm-tips/hyper-v-vm-generation-1-or-2.html">Hyper - V Generation 1 vs . Generation 2 : What’s the... | Vinchin Backup</a></li>
<li><a href="https://www.wikihow.com/Csm-Support">What is CSM Support , and Should it Be Enabled or Disabled?</a></li>
<li><a href="https://www.cloudspress.com/bios-vs-uefi-what-is-the-difference-between-bios-and-uefi/">BIOS vs UEFI : Key Differences , GPT, Secure Boot , and Windows 11</a></li>

</ul>
</details>

**标签**: `#Windows 11`, `#UEFI`, `#Legacy BIOS`, `#Microsoft`, `#Virtualization`

---

<a id="item-19"></a>
## [受 AI 硬件短缺影响，Backblaze 被迫采购 96%的 20TB 以上硬盘](https://www.tomshardware.com/pc-components/storage/cloud-backup-firm-backblaze-forced-into-buying-hefty-20tb-hdds-by-ai-fuelled-hardware-shortages-96-percent-of-its-17-320-were-20tb-or-larger-in-q3) ⭐️ 6.5/10

云存储公司 Backblaze 报告称，AI 引发的硬件短缺迫使其在第三季度采购的硬盘中有 96% 为 20TB 或更大容量。 这表明 AI 数据中心扩张已对企业和消费级存储供应链产生实质影响，从而影响到主要云提供商的定价和采购策略。 Backblaze 表示，他们原本也在向更大容量的硬盘过渡，但短缺情况超出了最初的采购计划。

rss · Tom's Hardware · 12月16日 10:46

**背景**: Backblaze 是一家使用大量硬盘进行数据备份的云存储公司。AI 基础设施的快速增长推高了对大容量存储的需求，导致市场上硬盘短缺。

**标签**: `#hardware-shortage`, `#storage`, `#ai-impact`, `#supply-chain`, `#backblaze`

---

<a id="item-20"></a>
## [爱好者使用大语言模型预测神秘的俄罗斯 UVB-76 广播](https://www.tomshardware.com/tech-industry/artificial-intelligence/hobbyist-cracks-predicting-russian-cold-war-era-doomsday-radio-using-ai-llms-absorbed-3-759-logged-messages-and-1986-soviet-manual-but-message-meanings-remain-obscured) ⭐️ 6.5/10

一名国防技术专家利用基于 3759 条历史记录和 1986 年苏联手册训练的大语言模型，尝试预测俄罗斯 UVB-76 电台的广播。 这展示了 AI 在低数据、模糊的信号情报环境中进行模式识别的创造性应用。 尽管 AI 模型吸收了海量的历史数据和手册，但 UVB-76 广播的实际含义仍然完全成谜。

rss · Tom's Hardware · 12月15日 15:03

**背景**: UVB-76 常被称为“末日广播”，是俄罗斯的一个电台，自冷战时期起以播放持续且神秘的等幅正弦波而闻名。

**标签**: `#LLM`, `#Signal Intelligence`, `#UVB-76`, `#Applied AI`, `#Cybersecurity`

---