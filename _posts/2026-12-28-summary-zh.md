---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 59 条内容中筛选出 20 条重要资讯。

---

1. [SHA-512 变种的实用 38 步碰撞攻击引发长期安全担忧](#item-1) ⭐️ 9.0/10
2. [英伟达 AI 芯片占用全球 6%-9% EUV 产能](#item-2) ⭐️ 9.0/10
3. [破解版 Switch 2 通过新 Steam 客户端运行《黑暗之魂 3》](#item-3) ⭐️ 8.5/10
4. [英伟达承诺通过开放模型家族开发前沿 AI 模型](#item-4) ⭐️ 8.5/10
5. [特朗普警告美国芯片出口禁令或引发第三次世界大战](#item-5) ⭐️ 8.5/10
6. [M4 Max Linux 电池寿命达 macOS 的 2.8 倍](#item-6) ⭐️ 8.0/10
7. [新算法展示基于并行前缀和的 GPU JSON 解析](#item-7) ⭐️ 8.0/10
8. [日本将“gyurareru”（被 AI 裁员）列为年度词汇](#item-8) ⭐️ 7.5/10
9. [Jailbroken PS5 and PS5 Pro run Windows 11 natively in Geekbench 7](#item-9) ⭐️ 7.5/10
10. [Anthropic engineer confirms putting a trojan in Claude Desktop](#item-10) ⭐️ 7.0/10
11. [分析称 PDF Solutions 正成为自主半导体制造的基础设施](#item-11) ⭐️ 7.0/10
12. [Linux 7.5 基准测试显示 AMD Strix Halo 显著性能提升](#item-12) ⭐️ 6.5/10
13. [PlayStation 隐私政策允许索尼利用玩家数据训练 AI](#item-13) ⭐️ 6.5/10
14. [Roughly Here 利用网络延迟估算地理位置](#item-14) ⭐️ 6.5/10
15. [华硕在 EPYC Venice 服务器主板上用铜缆取代 PCIe 插槽](#item-15) ⭐️ 6.5/10
16. [AI 访问限制被比作“拉上梯子”引发争议](#item-16) ⭐️ 6.0/10
17. [第 40 届混沌通讯大会将探讨模糊测试、形式化验证和无 CPU 路由](#item-17) ⭐️ 6.0/10
18. [改装者将 Xbox Series S 改装为 7 英寸 AMOLED 游戏掌机](#item-18) ⭐️ 5.5/10
19. [开源 Bookworm 应用将 PDF 和 EPUB 转换为可互动的 3D 浏览器书籍](#item-19) ⭐️ 5.5/10
20. [EZTV 遭劫持：近 99.6%的资源列表重定向至 Windows 恶意软件](#item-20) ⭐️ 5.5/10

---

<a id="item-1"></a>
## [SHA-512 变种的实用 38 步碰撞攻击引发长期安全担忧](https://eprint.iacr.org/2026/3595) ⭐️ 9.0/10

最新研究表明，针对简化 38 步版本 SHA-512 的碰撞攻击在实践层面变得可行，计算成本在一年内从 2 的 99 次方降至 2 的 53.58 次方。研究还指出，同样的方法适用于 38 至 39 步的 SHA-256 版本，相当于完整算法的 60%。 这一进展凸显了 AI 辅助密码分析正在显著加速攻击进程，对 SHA-2 系列算法长期以来的安全边界构成挑战。这表明依赖过去 40 年的过时假设是不明智的，促使业界重新审视密码设计中的密钥长度和安全参数。 在第 38 步之后存在一个显著的“断崖”；增加到 39 步需要压缩运算从 2 的 53.58 次方跳跃到 2 的 93.01 次方，内存需求也从 7.06 GiB 大幅上升。完整的 80 步 SHA-512 目前仍然是安全的，但从 2024 年的 28 步迅速进展到现在的 38 步，显示了密码分析能力令人警惕的发展趋势。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**背景**: SHA-512 是 SHA-2 系列中的核心加密哈希函数，可生成 512 位输出。碰撞攻击旨在寻找两个不同的输入并产生相同的哈希值，这是衡量哈希安全性的基础。虽然 MD5 和 SHA-1 已被完全攻破，SHA-2 在过去 25 年中一直保持着安全性，但新方法正被应用于其简化版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/SHA-2">SHA-2 - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Secure_Hash_Algorithms">Secure Hash Algorithms - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区情绪对密码分析的快速进展感到兴奋，同时对完整的 80 步 SHA-512 尚未被攻破感到安心。许多评论强调 AI 正在加速攻击方法，并提倡“加密最大化”——使用更大的密钥和安全边际——以应对未来的 AI 发展。

**标签**: `#Cryptography`, `#SHA-512`, `#Security`, `#AI`, `#Research`

---

<a id="item-2"></a>
## [英伟达 AI 芯片占用全球 6%-9% EUV 产能](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 9.0/10

英伟达的 AI 芯片目前消耗了全球 6% 至 9% 的 EUV 光刻产能，这一比例较 2023 年的 1% 有了显著增长。其中 50% 的产能专门用于制造高带宽存储器（HBM），而该组件目前主要被 AI 数据中心独家使用。 这种转变凸显了当前 AI 硬件建设中极端的资本密集度与供应链高度集中性，为行业带来了系统性脆弱。像 HBM 这类 AI 专用组件在先进制造产能中的主导地位，限制了可用于消费电子产品和传统半导体的资源。 HBM 的生产依赖于硅通孔（TSV）和先进堆叠技术，使其成为相较于传统并排式 DRAM 独特的瓶颈。目前仅有三家公司——SK 海力士、三星和美光——能大规模生产 HBM，进一步加剧了供应链风险。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**背景**: EUV 光刻技术使用 13.5 纳米的极紫外光在半导体基底上创建复杂图案，是目前大规模生产高精度处理器的主要方法。高带宽存储器（HBM）与常规内存不同，它将多个 DRAM 芯片垂直堆叠并放置在 AI 芯片旁边，以实现极快的数据传输，防止昂贵的 GPU 处于闲置状态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://blockwest.co/learn/what-is-hbm-why-is-there-an-ai-memory-shortage/">What is HBM , and why is there an AI memory ... | BlockWest Learn</a></li>
<li><a href="https://siliconanalysts.com/analysis/asml-euv-2026-europe-china-export-controls-fab-capex">The Lithography Chokepoint: ASML EUV Shipment Ramp…</a></li>

</ul>
</details>

**社区讨论**: 用户们表示，AI 芯片的制造依赖于一家荷兰公司（ASML），这在供应链中形成了一个关键的瓶颈。一些观察者指出，这种资本密集型的浪潮创造了一个不对称的格局，初创企业不再能依赖商品硬件进行创新，还有人推测随着硅成本下降，未来的瓶颈可能涉及能源和散热。

**标签**: `#AI Hardware`, `#Semiconductors`, `#Supply Chain`, `#EUV Lithography`, `#HBM`

---

<a id="item-3"></a>
## [破解版 Switch 2 通过新 Steam 客户端运行《黑暗之魂 3》](https://www.techpowerup.com/356174/jailbroken-nintendo-switch-2-runs-dark-souls-iii-through-an-unofficial-steam-client) ⭐️ 8.5/10

开发者 Marcus Andre 发布了一款名为 Steamgrator 的开源工具，该工具使已越狱的任天堂 Switch 2 能够本地运行 PC 游戏。利用 Wine 和 FEX 翻译技术，成功在该主机的 NVIDIA 硬件上运行了《黑暗之魂 3》。 这一突破凸显了 Switch 2 硬件的高性能，证明其能够处理复杂的 PC 游戏。它展示了自制程序社区中仿真和翻译技术日益成熟的现状。 演示视频显示《黑暗之魂 3》以 27-29 帧的速度运行，可靠运行限制在 3 GB 内存，尽管更大型游戏可能会崩溃。该工具依赖于 kaiHEN 环境，但据报道任天堂已经修补了所需的具体纯软件越狱漏洞。

rss · TechPowerUp News · 12月27日 23:36

**背景**: FEX 是一个将 x86 处理器指令转换为 ARM 兼容代码的翻译层，使得 PC 游戏能够在基于 Arm 的设备上运行。Wine 是一个兼容层，允许在非 Windows 操作系统上运行 Windows 应用程序。Switch 2 的 NVIDIA 芯片提供了在本地翻译和渲染这些 PC 游戏所需的图形处理能力。

**标签**: `#Nintendo Switch 2`, `#Jailbreaking`, `#Emulation`, `#Steam`, `#PC Gaming`

---

<a id="item-4"></a>
## [英伟达承诺通过开放模型家族开发前沿 AI 模型](https://www.techpowerup.com/356171/nvidia-plans-top-tier-ai-models-leaves-the-specializing-to-partners) ⭐️ 8.5/10

CEO Jensen Huang 确认英伟达将作为前沿 AI 模型公司运营，专注于五个开放模型家族：Nemotron、Cosmos、GR00T、Alpamayo 和 BioNeMo。该公司计划于 2027 年初发布 Nemotron 4 Super，押注该新模型在语言任务上具备竞争力，同时将专用应用交给 Perplexity 和 Mistral 等合作伙伴。 这一战略转变使英伟达超越了其传统的硬件供应商角色，通过提供用于特定行业的开放基础模型，直接影响了 AI 生态系统。它创造了一种新的竞争动态，英伟达为物理和生物 AI 奠定基础，而 OpenAI 和 Anthropic 等主要玩家仍专注于通用模型。 Nemotron 4 预计将弥补语言能力的差距，在 Super 版本首发后，Ultra 和 Lightning 版本将陆续推出。近期的合作表明，合作伙伴（如 Mistral 的 5 Nano 和 5 Flash）会预先训练与英伟达团队联合开发的模型，强化了“开放基础，合作伙伴专业化”的工作流。

rss · TechPowerUp News · 12月27日 22:52

**背景**: 英伟达历史上专注于图形处理单元和 AI 加速器，但已通过其 Isaac 和 BioNeMo 平台向软件和数据模型领域扩展。开放模型家族是指向开发者公开以便进行微调或部署的 AI 架构和权重，这与大型 AI 实验室典型的封闭式专有模型不同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/ai/cosmos/">NVIDIA Cosmos : Physical AI Development Platform</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#AI Models`, `#Open Source`, `#Hardware Strategy`, `#Generative AI`

---

<a id="item-5"></a>
## [特朗普警告美国芯片出口禁令或引发第三次世界大战](https://www.tomshardware.com/tech-industry/semiconductors/trump-warns-new-chip-export-restrictions-could-spur-china-to-invade-taiwan-trigger-world-war-iii-says-taiwan-is-china-demands-emergency-meeting-with-congress) ⭐️ 8.5/10

唐纳德·特朗普警告称，针对先进处理器的新出口限制将加速中国实现半导体独立，他认为这一事态可能引发紧张局势升级，甚至导致第三次世界大战。 通过将商业技术政策与生存性军事冲突直接关联，这一警告将半导体出口管制从竞争议题提升为顶级的国家安全问题。 该警告的核心在于这种反馈回路：限制美国芯片的获取会推动中国建立完全本土化的半导体供应链，进而加深技术与地缘政治摩擦。

rss · Tom's Hardware · 12月27日 23:20

**背景**: 自 2018 年以来，美国政府逐步收紧对先进半导体的出口管制，以应对中国的技术进步。中国则举全国之力努力实现芯片生产的自给自足，降低对美国技术的依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AXWmdhe6nk-tazHlUAEx7WB91rNMAnJyinZD-0xKgZwZvm6mVCzJApXW2oTUkJ6lr96ADYmNu6uqEaD4xO52rRJt3u-Fbh2VHh-j1c3bgG5fyTP1oUArg2tg1-RybmALPkLBDLxrytmj9-TliqcsIue42cnNJZ09or8q4DOfjW6VdFeFNSL0OKck9QP72wh6Oo51lklvVIY_jpWG3hbWQC9-7wJUTfph9bHhvpZInEHcynUFocfwz-7Zj9PRuFwK8lf9Ag">The Limits of Chip Export Controls in Meeting the China Challenge | CSIS</a></li>

</ul>
</details>

**标签**: `#Geopolitics`, `#Semiconductors`, `#US-China Relations`, `#Tech Industry`, `#Export Controls`

---

<a id="item-6"></a>
## [M4 Max Linux 电池寿命达 macOS 的 2.8 倍](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 8.0/10

一份技术报告表明，在 M4 Max MacBook Pro 上运行 Linux 的电池寿命可达原生 macOS 系统的 2.8 倍。这一性能提升主要得益于 Linux 下显著降低的空闲功耗以及在后台任务中更高效地利用能效核心。 这一突破极大地增强了 Linux 在 Apple Silicon 架构上作为专业开发者首选环境的优势。它可能为那些希望结合 Linux 的可定制性与苹果卓越硬件设计的重度用户开启一个“新黄金时代”。 Linux 系统的空闲功耗为 2.56W，而 macOS 为 4.78W，对应的空闲电池续航分别为 39 小时和 21 小时。读者需注意，这些结果是在屏幕低亮度和 12 秒短采样间隔等特定条件下获得的，且系统在静态桌面下保持了 GPU 零唤醒状态。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**背景**: Asahi Linux 是一个专门项目，它将开源 Linux 内核移植到苹果专有且缺乏官方公开文档的 M 系列芯片上。与 macOS 不同，运行在这些 Mac 上的 Linux 能够提供对电源管理和系统配置更细致的控制，这在软件开发人员和系统管理员中极具价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://asahilinux.org/">Asahi Linux - Linux on Apple Silicon</a></li>
<li><a href="https://www.techpowerup.com/328404/apple-m4-max-cpu-faster-than-intel-and-amd-in-1t-nt-benchmarks">Apple M 4 Max CPU Faster Than Intel and AMD in... | TechPowerUp</a></li>

</ul>
</details>

**社区讨论**: 社区普遍对该数据在 Apple Silicon 上的 Linux 应用前景表示高度期待，但部分用户强调了低亮度和短采样时间等测试注意事项的重要性。评论者还表示希望联想等厂商能生产具有相同电池效率和硬件特性的 ARM64 笔记本电脑。

**标签**: `#Linux`, `#Apple Silicon`, `#Power Management`, `#Asahi`, `#M4 Max`

---

<a id="item-7"></a>
## [新算法展示基于并行前缀和的 GPU JSON 解析](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

一篇文章介绍了一种在 GPU 上解析 JSON 的新算法，利用并行前缀和运算来处理解析过程。该工作旨在分享底层算法并展示名为 'pleasant' 的库的性能。 将 JSON 解析移至 GPU 可能会显著加速高性能计算和分析流水线中的数据处理的，特别是对于大批量文档。这种方法为突破数据密集型工作负载中 CPU 带宽和延迟限制提供了一条潜在路径。 该技术将并行扫描（前缀和）应用于 JSON 解析，这一概念因其在新状态机中的应用而受到关注。虽然对大数据前景广阔，但实际效益取决于克服数据传输到 GPU 的开销，因此最适用于结果保留在设备上的大文件或批处理场景。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**背景**: JSON 解析是数据处理中的基本步骤，传统上由诸如 simdjson 等使用 SIMD 指令达到每秒数 GB 解析速度的 CPU 库处理。GPU 凭借其大规模并行性，通常用于计算密集型任务，因此 JSON 解析是一个非常规但可能极具实力的应用场景。前缀和（或并行扫描）是一种基本的并行算法，用于计算序列的累积和，对于需要顺序依赖数据转换的任务非常有用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ashvardanian/StringZilla">GitHub - ashvardanian/ StringZilla : SIMD, SWAR & GPU kernels for...</a></li>

</ul>
</details>

**社区讨论**: 社区成员讨论了 GPU 解析的实用性，指出对于小文档，开销会抵消收益，并强调需要与 simdjson 等现有库进行比较的明确性能阈值。一些用户提供了其他 GPU 工具（如基于 Metal 的 ripgrep）的基准测试结果，表明 GPU 加速对于选择性、大规模工作负载是可行的，但需要仔细分析数据传输成本。

**标签**: `#GPU`, `#JSON Parsing`, `#Algorithms`, `#High Performance Computing`

---

<a id="item-8"></a>
## [日本将“gyurareru”（被 AI 裁员）列为年度词汇](https://www.tomshardware.com/tech-industry/artificial-intelligence/japans-word-of-the-year-is-slang-for-someone-who-lost-their-job-because-of-ai-gyurareru-recognized-by-countrys-largest-dictionary-we-hope-no-readers-get-gyurarerud-in-2027) ⭐️ 7.5/10

日本最大的词典正式将“gyurareru”认定为 2026 年的年度词汇。这个网络俚语用来描述因人工智能（AI）而被解雇的人。 语言上专门用词指代 AI 驱动的失业现象，表明这种恐惧已从抽象的担忧转变为日本社会中公认的现实。这凸显了人工智能在主要科技经济体的劳动力市场中日益加剧的社会经济影响。 “gyurareru”这个词源于“Singularity”（奇点）一词与日语被动词尾的结合。有评论指出，该词主要在初中和高中学生中传播，人们用幽默和自我调侃来应对未知的恐惧。

rss · Tom's Hardware · 12月27日 16:05

**背景**: “技术奇点”是一个假设的未来节点，指人工智能变得如此先进以至于超越人类智能。在日本，主要词典每年都会选出“年度词汇”以反映社会趋势和语言变化。“Gyurareru”一词概括了人们因自动化技术进步而担心自己变得过时的现代焦虑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ocj.com/2026/01/my-word-of-the-year/">My word of the year – Ohio Ag Net | Ohio's Country Journal</a></li>

</ul>
</details>

**标签**: `#AI Impact`, `#Labor Market`, `#Sociology`, `#Japan`, `#Technology`

---

<a id="item-9"></a>
## [Jailbroken PS5 and PS5 Pro run Windows 11 natively in Geekbench 7](https://www.tomshardware.com/video-games/playstation/jailbroken-ps5-and-ps5-pro-run-windows-11-natively-in-geekbench-7-vulkan-score-of-101-048-rivals-desktop-rtx-4060) ⭐️ 7.5/10

Geekbench 7 results demonstrate that jailbroken PS5 and PS5 Pro consoles running Windows 11 achieve Vulkan performance comparable to desktop RTX 4060 graphics cards.

rss · Tom's Hardware · 12月27日 14:20

**标签**: `#Hardware`, `#Windows`, `#Gaming Consoles`, `#AMD`, `#Benchmarking`

---

<a id="item-10"></a>
## [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic engineers have confirmed the inclusion of a server-gated encrypted binary in Claude Desktop, sparking a heated debate in the community about client-side security risks, trust in AI inference providers, and the potential for remote code execution vulnerabilities.

hackernews · stefan_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**标签**: `#AI Security`, `#Transparency`, `#Client-Side Security`, `#Anthropic`, `#Trust & Safety`

---

<a id="item-11"></a>
## [分析称 PDF Solutions 正成为自主半导体制造的基础设施](https://semiwiki.com/eda/pdf-solutions/377421-pdf-solutions-from-a-niche-yield-improvement-software-company-to-a-toll-collector-on-semiconductor-autonomy/) ⭐️ 7.0/10

发布于 SemiWiki 的一篇行业分析文章认为，PDF Solutions 正从一家专注于良率改进软件的利基公司，转变为自主半导体制造领域不可或缺的“收费桥梁”。这一观点基于该公司向收益分成（gainshare）模式转变的事实，该模式将其收入与客户良率提升直接挂钩。 这一转变意义重大，因为它将 PDF Solutions 定位为迈向自主、数据驱动晶圆厂这一大趋势中的关键基础设施。随着行业寻求减少制造过程中对人类依赖，能够直接优化良率并打破数据孤岛的软件将成为提升运营效率和降低成本的关键手段。 分析指出，PDF Solutions 的 IYR（综合良率恢复）软件用于覆盖固定开销，而其占比日益增大的收益分成（gainshare）模式则提供了财务上行空间。通过嵌入 TIBCO 软件，该公司能够解决数据孤岛问题，避免以往仅能实现局部优化的弊端。

rss · SemiWiki · 12月27日 18:00

**背景**: PDF Solutions 是一家开发旨在提高半导体制造过程良率的软件的公司。自主半导体制造指的是由机器学习和物理信息 AI 持续监控设备、预测故障并优化生产，而无需频繁人工干预的未来状态。良率提升是半导体行业的关键经济因素，对于晶圆厂运营方而言，良率哪怕小幅增长都意味着巨大的成本节约。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fool.com/earnings/call-transcripts/2020/02/14/pdf-solutions-pdfs-q4-2019-earnings-call-transcrip.aspx">PDF Solutions ( PDFS ) Q4 2019 Earnings Call... | The Motley Fool</a></li>
<li><a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6968960">Beyond Industry 4.0: Physics-Informed Autonomous Semiconductor ...</a></li>

</ul>
</details>

**标签**: `#semiconductor`, `#PDF Solutions`, `#manufacturing`, `#industry analysis`

---

<a id="item-12"></a>
## [Linux 7.5 基准测试显示 AMD Strix Halo 显著性能提升](https://www.techpowerup.com/356179/linux-7-5-benchmarks-show-significant-performance-boosts-on-amd-strix-halo) ⭐️ 6.5/10

Linux 7.5 的早期基准测试表明，在 AMD Strix Halo APU（具体为 Ryzen AI Max+ 395）上，轻量级游戏和网络吞吐量获得了显著的性能提升。这些增益归因于新的 CPU 调度器增强功能，该功能通过优化资源管理而非依赖硬件更新来实现性能提升。 这一进展表明，新的内核调度器可以为现代 AMD 系统和部分 Intel CPU 带来显著的性能提升，从而提高了开发者和游戏玩家的效率。它验证了 Linux 7.5 在核心调度改进方面的价值，特别是在 Strix Halo 等统一内存架构中，能更好地服务于实际工作负载。 基准测试显示，图形密集型任务几乎没有改进，而轻量级游戏和 Stress-NG 测试的增益高达 35%。这些比较是在新的 7.5 内核与当前稳定的 7.4 内核之间进行的，这表明随着 7.5 在 2027 年初正式发布前的不断成熟，可能会有进一步的改进。

rss · TechPowerUp News · 12月28日 03:18

**背景**: AMD Strix Halo 是一款高性能 APU，采用 16 核 Zen 5 架构和集成的 RDNA 3.5 图形处理器，专为统一内存性能而设计。Linux 内核的 CPU 调度器最近被 EEVDF（最早合格虚拟截止优先）算法彻底革新，旨在取代传统的 CFS 调度器以实现更好的延迟和公平性。这些基准测试是 Phoronix 测试套件的一部分，该套件是评估 Linux 硬件性能的标准工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.kernel.org/scheduler/sched-eevdf.html">EEVDF Scheduler — The Linux Kernel documentation</a></li>
<li><a href="https://www.techpowerup.com/review/amd-ryzen-ai-max-395-strix-halo-mini-pc/">AMD Ryzen AI Halo Review - Local- AI Powerhouse... | TechPowerUp</a></li>

</ul>
</details>

**标签**: `#Linux Kernel`, `#AMD Strix Halo`, `#Performance Benchmarks`, `#CPU Scheduler`, `#Phoronix`

---

<a id="item-13"></a>
## [PlayStation 隐私政策允许索尼利用玩家数据训练 AI](https://www.techpowerup.com/356175/playstations-new-privacy-policy-lets-sony-train-ai-on-player-data) ⭐️ 6.5/10

索尼更新后的 PlayStation 隐私政策于 2026 年 9 月 29 日生效，允许使用包括游戏录像和信息在内的个人数据来开发及训练人工智能与机器学习模型。值得注意的是，该政策并未提供针对 AI 训练的专门退出选项。 这一政策转变因允许企业 AI 系统访问敏感消费者数据且缺乏针对该特定用例的明确用户控制权而引发重大隐私担忧。它反映了科技巨头利用用户生成内容加速自身 AI 开发的行业趋势。 尽管索尼提供的最接近的选项将设备数据限制在提供服务所视为必要的范围内，但尚不清楚这一限制是否排除了 AI 训练。政策生效时间与通知时间之间的差距表明，在将新数据用于此目的时，主动获取用户同意方面存在缺失。

rss · TechPowerUp News · 12月27日 23:58

**背景**: PlayStation 会收集各种用户数据点，例如购买记录、游戏片段和信息，以支持其在线服务。机器学习模型越来越多地用于游戏领域（如图形放大和优化游戏 AI），而这些模型需要大量多样化的数据才能有效训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newssnipe.com/gaming/playstation-privacy-policy-lets-sony-train-ai-on-your-data/">Sony privacy policy allows AI training on PlayStation player data</a></li>
<li><a href="https://cambridgeanalytica.org/big-tech-stories/playstation-privacy-policy-ai-training-51745/">PlayStation Privacy Policy Now Says Sony May Train AI on ...</a></li>

</ul>
</details>

**标签**: `#AI Ethics`, `#Privacy`, `#Sony`, `#Machine Learning`, `#Consumer Data`

---

<a id="item-14"></a>
## [Roughly Here 利用网络延迟估算地理位置](https://www.tomshardware.com/software/maps/roughly-here-website-estimates-your-location-using-network-latency-and-the-speed-of-light-in-fiber-optic-cables-latency-between-browser-and-public-servers-provides-an-approximate-area-helps-with-vpn-location-testing) ⭐️ 6.5/10

网站 Roughly Here 利用用户浏览器与超过 50 个公共服务器之间的延迟来提供大致地理区域。该方法利用光纤中光速的有限性来近似用户的位置。 该工具对于验证虚拟私人网络（VPN）是否有效地掩盖了用户的物理位置尤为有用。它提供了一种简单的方法来评估基于 IP 的地理定位服务的准确性，而无需暴露敏感数据。 该系统向 50 多个公共服务器发送请求，根据响应时间对用户的地理位置进行三角定位。由于数据包路径和速度的可变性，估算结果提供的是一个大致区域，而非精确的坐标点。

rss · Tom's Hardware · 12月27日 17:35

**背景**: 基于延迟的网络地理定位是一种利用数据在用户和已知服务器之间传输所需时间来推断距离的技术。由于光在光纤电缆中以固定速度传播，时间延迟（延迟）可用于计算来自多个点的近似距离，类似于无线电导航中的三角测量。

**标签**: `#Network Security`, `#Geolocation`, `#Latency`, `#Web Tools`, `#VPNs`

---

<a id="item-15"></a>
## [华硕在 EPYC Venice 服务器主板上用铜缆取代 PCIe 插槽](https://www.tomshardware.com/pc-components/motherboards/asus-server-motherboard-ditches-onboard-pcie-slots-entirely-for-copper-cables-amd-epyc-venice-server-uses-mcio-and-mxio-to-route-192-pcie-6-0-lanes-instead) ⭐️ 6.5/10

华硕为 AMD EPYC Venice 平台推出一款服务器主板，完全摒弃传统板载 PCIe 插槽，改用 MCIO 和 MXIO 铜缆连接器传输 192 条 PCIe 6.0 通道。 该设计解决了 PCIe 6.0 高速率下的信号完整性与散热难题，标志着高密度服务器架构正向基于下一代 x86 CPU 的缆线互连方案转型。 MXIO 连接器将信号与专用电源触点整合在同一接口中，可同时支持线缆与扩展卡，从而简化了双路 EPYC Venice 系统的背板设计。

rss · Tom's Hardware · 12月27日 15:20

**背景**: AMD EPYC Venice 是采用台积电 2nm N2 工艺制造的第 6 代服务器 CPU，支持下一代 PCIe 6.0 连接和最多 16 通道 MRDIMM 内存。随着数据中心 I/O 需求增长，传统焊接式 PCIe 插槽在 Gen 6 速率下难以维持信号完整性，促使厂商探索使用 MCIO 等标准连接器的缆线方案，以确保高速数据传输的可靠性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/motherboards/asus-server-motherboard-ditches-onboard-pcie-slots-entirely-for-copper-cables-amd-epyc-venice-server-uses-mcio-and-mxio-to-route-192-pcie-6-0-lanes-instead">Asus server motherboard ditches onboard PCIe slots entirely ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Epyc">Epyc - Wikipedia</a></li>
<li><a href="https://www.amd.com/en/products/processors/server/epyc/9006-series.html">AMD EPYC™ 9006 Server CPUs for AI-First Data Centers</a></li>

</ul>
</details>

**标签**: `#Server Hardware`, `#PCIe 6.0`, `#Interconnects`, `#MCIO`, `#Motherboard Design`

---

<a id="item-16"></a>
## [AI 访问限制被比作“拉上梯子”引发争议](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 6.0/10

Josh Strange 发表了一篇论文，认为限制公众访问强大 AI 模型相当于“拉上梯子”，由此引发了一场关于法律、正义与社会停滞之间关系的大规模在线讨论。这场辩论的具体核心在于，挑战不公正的技术工具限制是否必须诉诸于公民不服从。 这场辩论意义重大，因为它凸显了前沿 AI 的企业控制权与公众对工具进行研究和保持独立性日益增长的需求之间的紧张关系。它引发了一个基本问题：一个压制访问技术“犯罪”行为的社会是否正走向停滞和公民自由的消亡。 该论文明确论证了“法律不等于正义”，并指出历史上诸如结束种族隔离或争取投票权等进步，都是在当时需要打破法律的情况下取得的。一位评论者认为，比平等更现实的目标是“独立性”，即通过准备好切换到替代大语言模型（LLM）来减少对特定 AI 实验室的依赖。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**背景**: “拉上梯子”的比喻指的是在享受过某项资源的好处后，限制他人对该资源的访问。在 AI 背景下，这适用于对预训练数据或前沿模型访问的限制，这些限制可能会阻碍个人研究者或小型实体在技术上的进步。正如作者所论述的，公民不服从的概念是故意打破被认为不公正的法律，以推动社会进步。

**社区讨论**: 社区讨论反映出一种深刻的担忧，即未来在数学和科学领域的研究可能仅对少数几家大型美国企业开放。人们强烈认同的观点是，一个没有犯罪的社会可能导致停滞，许多人一致认为历史证明，消除奴隶制和推动人权进步必须依靠公民不服从。

**标签**: `#AI Policy`, `#Social Commentary`, `#Civil Liberties`, `#Ethics`

---

<a id="item-17"></a>
## [第 40 届混沌通讯大会将探讨模糊测试、形式化验证和无 CPU 路由](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 6.0/10

第 40 届混沌通讯大会（40C3）正在汉堡举行，议程涵盖了模糊测试、基于 Lean 的形式化验证以及无 CPU 路由等议题。该会议由混沌电脑俱乐部（CCC）组织，于 2026 年 12 月 27 日至 30 日在汉诺威展览中心（Hamburg Messe）举行。 混沌通讯大会是黑客和安全界重要的年度盛会，为安全、隐私和前沿技术领域的最新研究提供了交流平台。关于形式化验证和模糊测试的讨论，直接回应了工业界在确保软件安全性和发现零日漏洞方面的关键挑战。 引人注目的演讲包括“基于 Lean 的形式化验证”，Lean 是一种由 AWS 用于策略语言授权的编程语言和证明助手；以及“无 CPU 路由（Routing ohne CPU）”。模糊测试（Fuzzing）被强调为一种利用随机输入来检测漏洞的自动化软件测试技术。

hackernews · sebastian_z · 12月27日 15:05 · [社区讨论](https://news.ycombinator.com/item?id=51074580)

**背景**: 混沌通讯大会（CCC）是一个为期四天的年度大会，探讨技术、社会与乌托邦，重点聚焦于安全、密码学和隐私。Lean 是一个开源编程语言和证明助手，支持形式化验证代码的开发。模糊测试（Fuzz testing）是一种动态应用安全测试方法，通过向程序输入无效或意外数据来检测已知、未知以及零日漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/startpage.html">40th Chaos Communication Congress</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://www.bugcrowd.com/glossary/fuzz-testing/">Fuzz Testing | Bugcrowd</a></li>

</ul>
</details>

**社区讨论**: 社区成员们正在讨论大会的直播流及内容获取的便捷性，部分人表达了对现有发现机制不够友好的不满。虽然有人感叹有趣演讲的逐年缩水，但像“模糊测试并未消亡”和“基于 Lean 的形式化验证”等特定演讲依然备受期待。

**标签**: `#Security`, `#Chaos-Communication-Congress`, `#Formal-Verification`, `#Fuzzing`, `#CTF`

---

<a id="item-18"></a>
## [改装者将 Xbox Series S 改装为 7 英寸 AMOLED 游戏掌机](https://www.techpowerup.com/356173/modder-turns-xbox-series-s-into-gaming-handheld-with-1080p-amoled-display) ⭐️ 5.5/10

名为 u/wewillmakeitnow 的硬件改装者成功将 Xbox Series S 改装为一款 7 英寸的便携式游戏设备，配备 1080p AMOLED 显示屏。该名为“Xbox Series P”的项目集成了定制手柄、修改后的主板以及专属散热系统，实现了掌机形态的转换。 该项目证明了将高性能主机硬件转化为便携式形态的可行性，拓展了 DIY 爱好者在定制散热和电池解决方案方面的能力边界。它激励了改装社区去探索其他主要主机的类似改造。 该构建需要对原始主板进行裁剪以适应外壳，并采用源自技嘉（Gigabyte）吹风机式 GPU 冷却器的散热片。电源系统使用由 ESP32-S3 微控制器管理的 18650 锂离子电池，其内置显示屏用于监控电池电量和温度。

rss · TechPowerUp News · 12月27日 23:31

**背景**: 硬件改装是指修改设备的物理组件以实现原始设计者未预期的功能，例如改变外形因子或提升性能。Xbox Series S 是一款紧凑型游戏主机，采用定制 AMD 处理器，由于与较大主机相比其功耗要求相对较低，使其成为转化为手持设备的有趣候选对象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techpowerup.com/356173/modder-turns-xbox-series-s-into-gaming-handheld-with-1080p-amoled-display">Modder Turns Xbox Series S Into Gaming Handheld... | TechPowerUp</a></li>
<li><a href="https://en.wikipedia.org/wiki/Modding">Modding - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Hardware Modding`, `#Xbox Series S`, `#Handheld Gaming`, `#Custom PC`

---

<a id="item-19"></a>
## [开源 Bookworm 应用将 PDF 和 EPUB 转换为可互动的 3D 浏览器书籍](https://www.tomshardware.com/software/applications/open-source-web-app-turns-pdfs-and-epubs-into-3d-books-you-can-leaf-through-in-a-browser-bookworm-supports-annotations-bookmarks-and-encrypted-multi-device-sync) ⭐️ 5.5/10

开源的基于浏览器应用程序 Bookworm 已发布，可将 PDF 和 EPUB 转换为具有光影和动画效果的交互式 3D 书籍。它支持批注、免账号离线访问以及加密的多设备同步。 该工具利用网页技术为用户提供更具沉浸感的数字阅读体验，吸引那些偏爱 3D 视觉化内容而非传统平面电子书阅读器的用户。它支持用户和开发者自行部署，从而保护数据隐私并对阅读材料进行自主管理。 Bookworm 官方网页版将用户数据保存在本地浏览器中，而非中央服务器上，但也提供可自托管的替代方案。该应用支持离线运行，阅读导入的书籍时不再需要保持网络连接。

rss · Tom's Hardware · 12月27日 17:58

**背景**: PDF 和 EPUB 是数字出版物常用的标准文件格式，其中 EPUB 专为电子阅读器的可重排文本设计，而 PDF 主要用于固定版式文档。WebGL 是一种网页 API，允许在标准 HTML 页面中直接渲染高性能的 3D 图形和动画，无需安装浏览器插件。WebAssembly（Wasm）使复杂处理任务（如解析大型文档文件）能够在浏览器环境中高效且安全地运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EPUB">EPUB - Wikipedia</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Tutorial">WebGL tutorial - Web APIs | MDN</a></li>
<li><a href="https://medium.com/@ahsanmubariz/building-a-fully-offline-pdf-parser-browser-ocr-and-spatial-docx-generator-31645a8d9c10">Building a Fully Offline PDF Parser, Browser OCR ... - Medium</a></li>

</ul>
</details>

**标签**: `#Open-Source`, `#Web-Applications`, `#3D-Visualization`, `#E-Reading`, `#Browser-Based-Tools`

---

<a id="item-20"></a>
## [EZTV 遭劫持：近 99.6%的资源列表重定向至 Windows 恶意软件](https://www.tomshardware.com/tech-industry/cyber-security/popular-torrent-site-eztv-hijacked-with-windows-malware-498-of-500-tested-listings-affected-some-antivirus-tools-fail-to-flag-it) ⭐️ 5.5/10

知名影视资源站点 EZTV 遭到劫持，500 条受测资源中有 498 条已被替换为携带 Windows 可执行文件的恶意.zip 压缩包。此次入侵甚至影响了可追溯至 2016 年的资源，包括《权力的游戏》等热门剧集。 此次事件对依赖 EZTV 获取内容的大规模用户群构成了严重的安全威胁，凸显了主流点对点平台长期面临的恶意软件植入风险。它也表明，受信任的数字资源常被攻击者武器化，用以规避用户警觉和杀毒软件的检测。 截至 12 月 27 日，该恶意软件的早期版本在 VirusTotal 上的 63 款杀毒引擎中仅有 5 款将其标记为威胁。TorrentFreak 研究人员发现，恶意链接已悄然取代了该站点常规的磁力（magnet）链接和.torrent 协议，以极具欺骗性的方式进行分发。

rss · Tom's Hardware · 12月27日 16:21

**背景**: EZTV 是一个以分发电视节目集而闻名的主流 BitTorrent（比特洪流）追踪器，主要通过磁力（magnet）链接共享内容。磁力链接是对等网络（P2P）中的标准 URI 标识符，它依靠加密散列值指向特定文件，而无需依赖中心服务器。EZTV 在历史上曾于 2015 年遭遇“EZCLOUD LIMITED”的域名强行接管，这一事件在文件共享社区中至今仍引发讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Torrent-site-EZTV-hacked-to-deliver-Windows-malware-instead-of-TV-show-episodes.1489315.0.html">Torrent site EZTV hacked to deliver Windows malware instead ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/EZTV">EZTV - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Magnet_link">Magnet link</a></li>

</ul>
</details>

**标签**: `#Cybersecurity`, `#Malware`, `#Torrents`, `#Security Incident`

---