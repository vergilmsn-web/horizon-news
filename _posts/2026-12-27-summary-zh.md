---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

> 从 47 条内容中筛选出 18 条重要资讯。

---

1. [英伟达计划转型为前沿 AI 模型公司](#item-1) ⭐️ 9.5/10
2. [研究者发布 37-38 步 SHA-512 实际碰撞攻击](#item-2) ⭐️ 8.0/10
3. [Asahi Linux Progress Linux 7.4](#item-3) ⭐️ 8.0/10
4. [Dav1d 1.6.0 Concorde](#item-4) ⭐️ 8.0/10
5. [（PR）三星显示将在 CES 2027 上发布首款 1,100Hz QD-OLED 显示器](#item-5) ⭐️ 7.5/10
6. [独立开发者在 RTX 4070 上实现 60 FPS 全神经光线追踪](#item-6) ⭐️ 7.5/10
7. [批评者警告 AI 实验室正在限制公众获取前沿模型的渠道](#item-7) ⭐️ 7.0/10
8. [英伟达 AI 芯片消耗全球 6%至 9%的 EUV 产能](#item-8) ⭐️ 7.0/10
9. [麻省理工学院媒体实验室的程序化花卉图案生成算法](#item-9) ⭐️ 7.0/10
10. [谷歌 DeepMind 限制 Gemini 进行密码分析](#item-10) ⭐️ 7.0/10
11. [史上最大规模荟萃分析揭示减少犯罪和暴力的有效策略](#item-11) ⭐️ 7.0/10
12. [MiniMax M4 使用中国 EDA 工具设计 55 纳米 AI 加速器](#item-12) ⭐️ 7.0/10
13. [微软 OneDrive 与 SharePoint 团队采用 AI 代理进行开发](#item-13) ⭐️ 6.5/10
14. [PS5 自制软件解锁正面 USB-C 接口的 DisplayPort 输出](#item-14) ⭐️ 6.5/10
15. [Asus server motherboard ditches onboard PCIe slots entirely for copper cables](#item-15) ⭐️ 6.5/10
16. [模组作者将 Xbox Series S 缩小为口袋级掌机，可运行《GTA 6》](#item-16) ⭐️ 6.5/10
17. [开发者将可启动的 Linux 和 Doom 打包进 4.1MB 的 PNG 图片](#item-17) ⭐️ 6.5/10
18. [日本三省堂将“gyurareru”选为 2026 年年度用语](#item-18) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [英伟达计划转型为前沿 AI 模型公司](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-plans-to-become-a-frontier-model-company-will-rent-out-ai-hardware-and-monitor-chips-for-decades-jensen-huang-eyes-massive-recurring-revenue-while-rivaling-top-customers) ⭐️ 9.5/10

英伟达正在转型为前沿 AI 模型公司，通过提供硬件租赁服务与云服务商竞争。该公司还将通过车队的追踪来监控其芯片，这一计划将延续数十年。 这一战略转变通过将芯片销售拓展为服务，创造了巨额的经常性收入。它正在 AI 基础设施市场中直接挑战亚马逊云服务（AWS）及主要的 AI 实验室。 车队智能（Fleet Intelligence）追踪程序要求东南亚等地区的云服务商监控芯片部署以获得合作伙伴资格。英伟达专注于出租硬件的策略使其能够控制 AI 生态系统，而不仅仅是提供芯片供应。

rss · Tom's Hardware · 12月27日 14:00

**背景**: 前沿模型代表了性能最高、处于最尖端水平的 AI 系统，通常需要运行在大规模分布式机器集群上。传统上，英伟达等芯片制造商将 GPU 出售给云服务商，再由云服务商将算力租赁给终端用户。通过向产业链上游扩展，英伟达正在与它自己的客户展开直接竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/glossary/frontier-models/">What Are Frontier AI Models and How They Work - NVIDIA</a></li>
<li><a href="https://decryptingtech.com/frontier-models/ai-chip-system-architecture/">AI-chip system architecture - decryptingtech</a></li>
<li><a href="https://www.narumiai.com/research/jensens-13-billion-tollbooth-why-nvidia-just-bought-the-ai-commons">Jensen’ s $13 Billion Tollbooth: Why Nvidia Just... - Narumi AI Research</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI Hardware`, `#Frontier Models`, `#Cloud Computing`, `#AI Industry Strategy`

---

<a id="item-2"></a>
## [研究者发布 37-38 步 SHA-512 实际碰撞攻击](https://eprint.iacr.org/2026/3595) ⭐️ 8.0/10

研究人员提出了针对 37 轮和 38 轮缩减版 SHA-512 的实际碰撞攻击，并证明寻找 38 轮碰撞的开销已降至 2^53.58 次运算。 这一进展缩小了 SHA-512 的安全余量，引发了密码学界关于需要更大安全参数以及人工智能如何加速密码分析工作的广泛讨论。 这些攻击仅针对缩减步数版本（37 至 38 步），并未攻破完整的 80 步 SHA-512 算法；但相关方法也被证明适用于 38 至 39 步的 SHA-256。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**背景**: SHA-512 是由美国国家标准与技术研究院（NIST）标准化的加密哈希函数，使用 80 个处理步骤生成 512 位摘要。碰撞攻击是指寻找两个不同的输入并使其产生相同的哈希值，这会削弱数字签名和完整性校验的安全性。研究人员通常通过分析缩减轮数版本来衡量针对理论攻击的安全余量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512</a></li>
<li><a href="https://en.wikipedia.org/wiki/SHA-2">SHA-2 - Wikipedia</a></li>
<li><a href="https://tools.town/learn/security/sha-512/">SHA-512 Hash Explained — 128-Character Output & Strongest SHA ...</a></li>

</ul>
</details>

**社区讨论**: 尽管部分用户对攻击的快速进展表示担忧，特别是人工智能在加速密码分析方面的作用，但也有用户澄清完整的 80 步 SHA-512 依然安全，且 25 年来未曾被攻破。一个普遍的观点是提倡“最大化加密参数”，通过使用更大的密钥和内部状态来维持稳健的安全余量。

**标签**: `#cryptography`, `#hash-functions`, `#security-research`, `#ai-cryptanalysis`, `#sha-512`

---

<a id="item-3"></a>
## [Asahi Linux Progress Linux 7.4](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

A progress report on the Asahi Linux 7.4 release, highlighting Linux support for Apple hardware and the project's commitment to detailed technical transparency.

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**标签**: `#Linux`, `#Apple Silicon`, `#Asahi Linux`, `#Open Source`

---

<a id="item-4"></a>
## [Dav1d 1.6.0 Concorde](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 8.0/10

Release 1.6.0 of the Dav1d AV1 decoder includes significant performance improvements to thread synchronization, discussed by experts comparing its architecture to PostgreSQL's LISTEN/NOTIFY optimizations and debating future AV1 assembly implementations.

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**标签**: `#AV1`, `#Video Coding`, `#Performance Optimization`, `#FFmpeg`, `#Systems Programming`

---

<a id="item-5"></a>
## [（PR）三星显示将在 CES 2027 上发布首款 1,100Hz QD-OLED 显示器](https://www.techpowerup.com/356155/samsung-display-to-unveil-the-first-1-100hz-qd-oled-for-monitors-at-ces-2027) ⭐️ 7.5/10

三星显示将在 CES 2027 展会上展示其全新的 QD-OLED 显示器产品系列，该系列具备 1,100Hz 刷新率，并采用三模游戏面板。

rss · TechPowerUp News · 12月27日 11:47

**标签**: `#Display Technology`, `#QD-OLED`, `#Monitors`, `#CES 2027`

---

<a id="item-6"></a>
## [独立开发者在 RTX 4070 上实现 60 FPS 全神经光线追踪](https://www.tomshardware.com/video-games/pc-gaming/indie-dev-runs-full-neural-path-tracing-at-60-fps-on-an-rtx-4070-neushade-engine-shades-3d-scenes-with-tiny-10-000-weight-neural-networks) ⭐️ 7.5/10

一名独立开发者展示了一款使用小型神经网络在 RTX 4070 GPU 上以 60 FPS 执行全神经光线追踪的自定义游戏引擎。

rss · Tom's Hardware · 12月27日 11:20

**标签**: `#Neural Rendering`, `#Path Tracing`, `#RTX 4070`, `#Game Engines`, `#Real-time Graphics`

---

<a id="item-7"></a>
## [批评者警告 AI 实验室正在限制公众获取前沿模型的渠道](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

文章认为，头部 AI 实验室正日益限制对先进模型的访问权限，实际上将普通公众和小规模实体排除在人工智能研究与创新的未来之外。这种控制权的集中化被描述为对人工智能开放发展的重大威胁。 这一趋势可能导致 G7 将 AI 模型访问权限视为主权问题，这意味着使用前沿 AI 的能力可能很快由政治边界和企业政策而非开放可用性来管控。这引发了关于谁将控制下个世纪最强大技术的基本问题。 讨论强调，前沿模型的访问权限正在成为一个治理问题，组织们假设最强大的模型将通过受限预览而非普通公共可用性来发布。此外，文章指出，对某些前沿模型访问权限的定向暂停已经揭示了它们作为受控基础设施的运作方式。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**背景**: 前沿 AI 模型指当前最先进、能力最强的人工智能系统。“模型门控”是公司用于限制对特定功能或模型的访问以确合、安全或商业控制的策略。近期事件（如对特定 AI 模型访问权限的定向暂停）凸显了主要科技公司对谁可以使用这些强大工具日益增强的控制力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://octetproof.com/blog/frontier-ai-access-is-a-location-problem/">Frontier AI access is a location problem · Octet</a></li>
<li><a href="https://windowsforum.com/news/gpt-5-6-sol-restricted-access-what-windows-it-teams-must-plan-next.431349/">GPT-5.6 Sol Restricted Access : What Windows IT Teams Must Plan</a></li>
<li><a href="https://theaifeed.com/en/ai-news/g7-ai-sovereignty-model-access-2026/">G7 AI talks turn model access into a sovereignty issue</a></li>

</ul>
</details>

**社区讨论**: 社区反应差异显著：部分用户悲观地认为研究可能沦为大型企业的专属，而另一些人则指出，通过能够切换服务商获得“独立性”比追求获取权限的“平等”更现实。作者参与了讨论，提到他们删减了关于为何前沿模型应属于公共领域的细微论述。

**标签**: `#AI Policy`, `#Open Source`, `#AI Ethics`, `#Market Structure`, `#Innovation`

---

<a id="item-8"></a>
## [英伟达 AI 芯片消耗全球 6%至 9%的 EUV 产能](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的数据显示，英伟达的 AI 芯片目前使用全球 6%至 9%的极端紫外光刻产能，这一比例较 2023 年的 1%大幅上升。这一快速增长突显了半导体制造资源在单一公司的 AI 硬件中高度集中的现象。 这一数据凸显了 AI 行业关键的供应链脆弱性，因为整个生态系统严重依赖 ASML 的 EUV 光刻机和英伟达的芯片生产。任何对此集中供应链的干扰都可能显著放缓全球 AI 的发展与部署。 EUV 光刻技术使用 13.5 纳米的光源，对于制造用于 AI 加速器的最先进半导体节点至关重要。数据显示，全球不到 10%的 EUV 产能专用于英伟达，但这一小部分生产却驱动了全球绝大部分的计算能力。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**背景**: EUV 光刻是制造尖端芯片的主流技术，ASML 作为唯一的 EUV 机器供应商，在全球范围内拥有垄断地位。这些机器是庞大且复杂的系统，利用极端紫外光在硅晶圆上雕刻精细图案，从而实现现代 AI 工作负载所需的高性能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://cacm.acm.org/opinion/the-asml-monopoly-platform-and-ecosystem-leadership-in-euv-lithography/">The ASML Monopoly : Platform and Ecosystem Leadership in EUV ...</a></li>

</ul>
</details>

**社区讨论**: 社区成员表示，AI 行业对荷兰单一公司 ASML 的依赖造成了重大的地缘政治和供应链风险。部分用户对英伟达消耗的 EUV 产能比例相对较低感到惊讶，而另一些人则猜测了中国未来在半导体制造方面的能力。

**标签**: `#AI-Hardware`, `#Supply-Chain`, `#Semiconductors`, `#Nvidia`

---

<a id="item-9"></a>
## [麻省理工学院媒体实验室的程序化花卉图案生成算法](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/) ⭐️ 7.0/10

麻省理工学院媒体实验室提出了一种新颖的算法，能够使用互锁的程序化生成花卉图案填充任意形状。该技术还展示了在字体排印中的应用以及一个引人注目的坏苹果插图。 这一突破为计算艺术家和寻求在不手动平铺的情况下生成无缝、有机纹理的游戏开发者提供了强大的新工具。它极大地推动了程序化内容生成在复杂非矩形布局领域的发展。 该算法明确依赖于互锁的花卉元素，而不是像波函数坍缩使用的方法。一个突出的应用是一个字体排印工具，可将生成的图案集成到字体中。

hackernews · ndr · 12月26日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51065904)

**背景**: 程序化生成使用算法而非人工来创建计算机图形和游戏资产，这对于游戏和数字艺术非常有价值。一个相关的奠基性技术是由 Wong、Zongker 和 Salesin 开发并在 SIGGRAPH 1998 会议上展示的“计算机生成花卉装饰”算法，该算法在数学上构建了互锁且互不重叠的花卉形状。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/">Overview ‹ Filling Arbitrary Shapes with Non-Overlapping Procedural ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51065904">Filling arbitrary shapes with non-overlapping procedural floral patterns</a></li>

</ul>
</details>

**社区讨论**: 评论者指出该算法大量借鉴了 Oskar Ställberg 的早期作品以及 Wong 等人 1998 年发表在 SIGGRAPH 的论文。用户分享了他们自己的实现，包括一个 Godot 花卉生成器和一个用于花卉图案的 LaTeX 工具。总体而言，技术社区对该应用表现出极大的热情，并就修改底层形状提供了实用的建议。

**标签**: `#procedural-generation`, `#computational-geometry`, `#graphics`, `#siggraph`, `#computer-art`

---

<a id="item-10"></a>
## [谷歌 DeepMind 限制 Gemini 进行密码分析](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

谷歌 DeepMind 宣布更新其生成式 AI 禁止使用政策，明确禁止使用其 Gemini 模型降低广泛使用的密码学的安全性。这项新保障措施专门针对利用 AI 缩小影响密码学系统的计算复杂度差距的行为。 这项政策标志着 AI 治理的重要一步，展示了模型提供商如何主动限制具有双重用途安全影响的功能。它引发了关于 AI 时代合法的密码学研究与禁止的密码分析之间边界的重要问题。 政策更新特别提到，将修改生成式 AI 禁止使用政策，明确指出降低广泛使用的密码学的安全性是被禁止的。限制范围扩展到防止以影响密码学的方式缩小计算复杂度类别之间的差距，批评者认为这过于宽泛。

hackernews · rbinv · 12月27日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51074534)

**背景**: 密码分析是研究信息系统以识别隐藏弱点，而密码学研究通常涉及破解现有方案以增强安全性。利用 AI 进行密码分析（攻击安全）与进行密码学研究（增强安全）之间的模糊性是该政策的关键关注点。计算复杂度类别是定义解决问题所需资源的理论框架，寻找更快的算法可能会从根本上改变安全格局。

**社区讨论**: 社区成员就该禁令的实际影响展开了辩论，有人认为破解现有密码方案是增强其必要手段，这使得该政策可能自相矛盾。其他人指出，禁止缩小复杂度差距实际上限制了 AI 驱动的针对困难问题的算法发现。还有人对该政策中政府的影响力以及 Gemini 在安全任务中降低假阳性率的相对表现提出了担忧。

**标签**: `#AI Safety`, `#Cryptography`, `#Policy`, `#Google`, `#Algorithm Research`

---

<a id="item-11"></a>
## [史上最大规模荟萃分析揭示减少犯罪和暴力的有效策略](https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and) ⭐️ 7.0/10

一项被确认为同类中规模最大的荟萃分析已开展完毕，旨在评估各种干预措施在减少社区犯罪和暴力方面的有效性。该综述审查了多种策略，区分了那些显示显著正面效果的措施与无效的措施。 这一综合分析为政策制定者和公共安全从业者提供了基于证据的指导，有助于将资源从无效手段转向经过验证的解决方案。它推动了犯罪学和政策制定中更加数据驱动的方法，有望改善受暴力影响的社区的成果。 该综述通过排除欺凌、家庭/亲密伴侣暴力、有组织犯罪暴力、恐怖主义和国家层面的暴力，专门界定了“社区暴力”的定义。研究范围聚焦于可区分的社区暴力和帮派暴力形式，承认没有完美的类型学，但为分析提供了必要的边界。

hackernews · gmays · 12月27日 03:47 · [社区讨论](https://news.ycombinator.com/item?id=51070087)

**背景**: 荟萃分析综述（Meta-review）是一种高层级的综合，它汇总并评估了关于特定主题的多个先前的荟萃分析或系统综述的发现。在犯罪学中，确定哪些干预措施（如认知行为疗法或恢复性司法）真正能降低再犯率和社区暴力，对于设计有效的犯罪预防策略至关重要。这种类型的研究超越了单一研究，提供了更广泛、更可靠的关于实践中哪些措施有效的图景。

**社区讨论**: 社区讨论指出，该综述可能低估了社会传染的作用，特别是在青少年团伙犯罪方面，破坏有影响力的犯罪者网络是关键。评论者还分享了关于军事服务等司法替代方案的历史轶事，并引用数据表明，人口中的一小部分承担了大部分暴力犯罪定罪。

**标签**: `#criminology`, `#public-policy`, `#data-analysis`, `#social-science`

---

<a id="item-12"></a>
## [MiniMax M4 使用中国 EDA 工具设计 55 纳米 AI 加速器](https://www.tomshardware.com/tech-industry/semiconductors/chinese-minimax-ai-model-designed-a-55nm-ai-accelerator-with-china-made-chip-software-claims-up-to-7-86-times-the-energy-efficiency-of-nvidias-rtx-pro-6000-though-it-has-only-run-on-fpgas) ⭐️ 7.0/10

中国的 MiniMax 公司利用其 M4 人工智能模型和七款国产 EDA 工具，设计了一款 55 纳米人工智能加速器，并在 FPGA 硬件上完成了测试。该公司声称该加速器的能效比英伟达的 RTX Pro 6000 高出多达 7.86 倍。 这一发展意义重大，因为它表明中国人工智能公司正在涉足硬件设计领域，并试图减少对国外电子设计自动化软件的依赖。它凸显了建立国内半导体供应链的努力，但由于尚未实现商用 ASIC 部署，其当前的行业影响有限。 该加速器设计目前仅在 FPGA 上得到验证，FPGA 通常用于在最终确定 ASIC 之前进行原型制作和研究。55 纳米工艺节点是一项成熟技术，与高性能人工智能加速器通常使用的最前沿节点相比显得较为落后。

rss · Tom's Hardware · 12月27日 12:40

**背景**: EDA 工具是用于设计和模拟复杂电子电路及集成电路的专业软件，是半导体供应链的关键组成部分。FPGA 是一种可重构的硬件芯片，常在投入昂贵的定制硅片制造之前用于测试电路设计。55 纳米工艺指的是芯片上晶体管的物理尺寸，在现代高性能计算中，该技术大多已被 5 纳米或 3 纳米等更小节点所取代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EDA_tool">EDA tool</a></li>
<li><a href="https://en.wikipedia.org/wiki/FPGA">FPGA</a></li>
<li><a href="https://baike.baidu.com/en/item/55-nanometer+semiconductor+manufacturing+process/2565953">55-nanometer semiconductor manufacturing process_Baiduwiki</a></li>

</ul>
</details>

**标签**: `#AI Hardware`, `#Semiconductors`, `#China Tech`, `#EDA Tools`, `#MiniMax`

---

<a id="item-13"></a>
## [微软 OneDrive 与 SharePoint 团队采用 AI 代理进行开发](https://www.techpowerup.com/356145/microsofts-onedrive-and-sharepoint-team-now-codes-with-ai-agents) ⭐️ 6.5/10

负责 OneDrive 和 SharePoint 的高管 Jeff Teper 宣布，其团队已开始采用人类与 AI 代理协作的开发工作流。这一声明确认该团队正在正式使用 AI 代理编写代码，此前他们刚刚重写了 Windows 11 的“照片”应用。 这一声明是重要的行业信号，表明微软主要的云服务和生产力团队已全面将 AI 整合到其核心开发流程中。它进一步印证了 AI 编码代理正成为企业软件工程标准工具的趋势。 Windows 11“照片”应用通过五周内的 1,021 次提交从零重写。然而，AI 代理在升级 SharePoint 项目时的内部测试仅通过了 80 项检查中的 30 项，突显了 AI 代理在捕捉细微配置错误时仍需要人类监督。

rss · TechPowerUp News · 12月27日 00:59

**背景**: AI 编码代理是利用大型语言模型编写、调试和测试软件的先进工具。微软此前曾透露，其新的 Windows 11“照片”应用主要由 AI 构建，这已在公司内部确立了 AI 辅助开发的先例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/information-technology/2025/12/how-do-ai-coding-agents-work-we-look-under-the-hood/">How AI coding agents work—and what to remember if you use ...</a></li>

</ul>
</details>

**标签**: `#AI in Software Development`, `#Microsoft`, `#AI Coding Agents`, `#Industry Trends`

---

<a id="item-14"></a>
## [PS5 自制软件解锁正面 USB-C 接口的 DisplayPort 输出](https://www.tomshardware.com/video-games/playstation/ps5-homebrew-unlocks-displayport-output-on-the-front-usb-c-port-native-payload-lets-users-add-custom-adapters-beyond-vr-headsets) ⭐️ 6.5/10

一项新的 PS5 自制软件负载允许用户将自定义设备添加到系统允许协商的设备列表中，从而启用正面 USB-C 接口的 DisplayPort 输出。 这一破解极大地扩展了 PS5 主机的外设兼容性，使正面接口能够支持自定义视频适配器，而不再仅限于原有的 VR 头显限制。 此修改依赖于更改设备协商白名单，从而在一个索尼限制视频信号传输的端口上启用 DP Alt Mode。

rss · Tom's Hardware · 12月27日 15:40

**背景**: PS5 正面的 USB-C 接口主要为 VR 头显设计，通常会对未授权的外设限制 DisplayPort 信号输出。DisplayPort 替代模式（DP Alt Mode）是 USB-C 的一项功能，允许通过单一电缆传输高速视频和音频信号。自制软件负载是指利用主机漏洞运行未授权应用并修改系统行为的自定义软件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dell.com/support/kbdoc/en-us/000141328/displayport-over-usb-type-c">Guide to DisplayPort over USB-C | Dell US What is DP Alt Mode? Unlocking Your USB-C Port's Display ... Top Stories DisplayPort over USB-C - DisplayPort VESA DisplayPortTM Alternate Mode on USB-C® USB Type-C and Power Delivery DisplayPort Alternate Mode DisplayPort Alt Mode Explained: Which USB-C Cables Support ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Homebrew_(video_games)">Homebrew (video games) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#PS5`, `#Homebrew`, `#Hardware Modification`, `#USB-DisplayPort`

---

<a id="item-15"></a>
## [Asus server motherboard ditches onboard PCIe slots entirely for copper cables](https://www.tomshardware.com/pc-components/motherboards/asus-server-motherboard-ditches-onboard-pcie-slots-entirely-for-copper-cables-amd-epyc-venice-server-uses-mcio-and-mxio-to-route-192-pcie-6-0-lanes-instead) ⭐️ 6.5/10

An Asus server motherboard for AMD Epyc Venice processors replaces onboard PCIe slots with MCIO and MXIO connectors to route 192 PCIe 6.0 lanes, representing an early adoption of copper cabling standards in high-end server hardware.

rss · Tom's Hardware · 12月27日 15:20

**标签**: `#Hardware Architecture`, `#Server Systems`, `#PCIe 6.0`, `#Connectivity`, `#AMD Epyc`

---

<a id="item-16"></a>
## [模组作者将 Xbox Series S 缩小为口袋级掌机，可运行《GTA 6》](https://www.tomshardware.com/video-games/handheld-gaming/modder-shrinks-xbox-series-s-into-a-coat-pocket-handheld-that-runs-gta-vi-packs-a-7-inch-1080p-amoled-screen-and-dual-nvme-ssds) ⭐️ 6.5/10

一名模组作者基于 Xbox Series S 硬件打造了一款口袋大小的定制掌机，配备 7 英寸 1080p AMOLED 屏幕和双 NVMe SSD，能够运行《GTA 6》。

rss · Tom's Hardware · 12月27日 15:00

**标签**: `#Hardware Modding`, `#Gaming`, `#Xbox`, `#Embedded Systems`, `#DIY Projects`

---

<a id="item-17"></a>
## [开发者将可启动的 Linux 和 Doom 打包进 4.1MB 的 PNG 图片](https://www.tomshardware.com/software/linux/developer-packs-entire-bootable-linux-and-doom-into-a-4-1mb-png-image-just-rename-it-to-html-to-run-it-in-your-browser) ⭐️ 6.5/10

一位开发者制作了一个 4.1MB 的 PNG 图片，其中包含可启动的 Linux 操作系统和 Doom 游戏，只需将该文件重命名为 HTML 格式即可在网页浏览器中运行。 这一极具创意的技术技巧展示了现代网页浏览器和文件格式的极端灵活性，证明了在标准图像容器内封装完整的操作系统体验是可行的。 该项目利用 Dope OS 引擎将操作系统和游戏打包成单个文件，并且它还可以输出为 GIF 图片，同样能在浏览器中启动。

rss · Tom's Hardware · 12月27日 11:40

**背景**: 现代网页浏览器能够通过 WebAssembly 等网络技术运行虚拟机和模拟器，从而在网页中模拟复杂的操作系统。PNG 和 GIF 等文件格式可以被混淆或嵌入，供网页开发者拦截并执行。

**标签**: `#Linux`, `#Gaming`, `#Browser`, `#Creative Coding`, `#Retro`

---

<a id="item-18"></a>
## [日本三省堂将“gyurareru”选为 2026 年年度用语](https://www.nippon.com/en/articles/-/58275) ⭐️ 6.0/10

日本词典出版社三省堂将源自“奇点”一词的网络俚语“gyurareru”（ギュられる）评选为 2026 年度用语。该词专门描述了被人工智能超越或失去工作的体验。 这一语言选择反映了日本社会对人工智能影响劳动力市场的日益增长的焦虑，尤其是在一个面临严重人口老龄化和劳动力短缺的国家。它凸显了日常语言如何演变，以消化技术颠覆对工人造成的心理影响。 该词由“gyu”（奇点 singularity 的缩写）和日语被动词尾“-rareru”构成，本质上意为“被奇点化”。尽管报道广泛，但它属于三省堂词典收录的词条，可能不如小学馆的流行语榜单在日常对话中使用得那么普遍。

hackernews · DeepLogin · 12月27日 09:16 · [社区讨论](https://news.ycombinator.com/item?id=51072023)

**背景**: 在日本，“奇点”概念常与超越人类智力的先进人工智能能力联系在一起。日本的词典出版社（如三省堂和小学馆）有着通过选词捕捉文化变化的悠久传统。该国人口老龄化的状况使其对节省劳动力的自动化技术尤为敏感。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nippon.com/en/articles/-/58275">Outsmarted by AI? “Gyurareru” Selected as One of Japan’s ...</a></li>
<li><a href="https://www.explainx.ai/blog/gyurareru-japan-word-of-the-year-losing-your-job-to-ai-sanseido-december-2026">Gyurareru: Japan's 2026 Word for Losing to AI | explainx.ai Blog</a></li>

</ul>
</details>

**社区讨论**: 社区成员澄清“gyurareru”是一个小众词典词条，而非广泛使用的口语，指出它可能不如小学馆的流行语常见。讨论还对比了日本因人口结构限制而推动 AI 采用的现状，与像印度那样因 AI 可能面临不同社会经济动荡的国家之间的差异。

**标签**: `#AI & Society`, `#Labor Economics`, `#Linguistics`, `#Japan`

---