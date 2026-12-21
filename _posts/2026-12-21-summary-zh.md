---
layout: default
title: "Horizon Summary: 2026-12-21 (ZH)"
date: 2026-12-21
lang: zh
---

> 从 46 条内容中筛选出 20 条重要资讯。

---

1. [Gemini API 无鉴权漏洞泄露用户聊天标题 70 天](#item-1) ⭐️ 8.0/10
2. [SemiWiki 深度解析：混合键合技术推动三维半导体集成](#item-2) ⭐️ 8.0/10
3. [Keychron Warns of Tampered Downloads From Its Official Launcher](#item-3) ⭐️ 7.5/10
4. [Report: NVIDIA Wants to Rent Its GPUs Overseas Instead of Selling Them](#item-4) ⭐️ 7.5/10
5. [Researchers develop an energy-efficient LLM that cuts energy use 96% and uses only2.5 watts to produce 100 words per second](#item-5) ⭐️ 7.5/10
6. [SolaNika 无人机利用地面 225 瓦激光实现 12 小时飞行](#item-6) ⭐️ 7.5/10
7. [报告称美国 130 座拟建天然气电厂的碳排放量堪比加拿大全国](#item-7) ⭐️ 7.5/10
8. [Hacker News 热议因 AI 安全争议和用户体验问题而离开 Anthropic](#item-8) ⭐️ 7.0/10
9. [提出加密框架以验证 AI 护栏合规性](#item-9) ⭐️ 7.0/10
10. [Anthropic 禁止使用 Claude 进行竞品 AI 模型预训练](#item-10) ⭐️ 7.0/10
11. [Anthropic 因 Rattle 拉取请求引发开发者强烈抵制并创下 GitHub 纪录](#item-11) ⭐️ 7.0/10
12. [近十年 CVE 披露数量激增 32 倍](#item-12) ⭐️ 7.0/10
13. [EFF 发布 Just the Links 插件以屏蔽搜索引擎 AI 摘要](#item-13) ⭐️ 6.5/10
14. [英特尔支持的 SVT-AV2 编码器发布，现已开放测试](#item-14) ⭐️ 6.5/10
15. [AMD 在单颗 192GB Ryzen 芯片上运行 763B DeepSeek 模型](#item-15) ⭐️ 6.5/10
16. [Ask HN: What are your predictions for 2027?](#item-16) ⭐️ 6.0/10
17. [CEO Interview with Dr. Gordon Keeler of Beacon Photonics](#item-17) ⭐️ 6.0/10
18. [Dev makes a better Bambu Lab print watcher that doesn’t use AI to stop failed prints](#item-18) ⭐️ 5.5/10
19. [开源工具 Stuttometer 实时定位 PC 游戏卡顿原因](#item-19) ⭐️ 5.5/10
20. [非官方《GTA VI》Linux 移植版达到 97.2% 可玩性](#item-20) ⭐️ 5.5/10

---

<a id="item-1"></a>
## [Gemini API 无鉴权漏洞泄露用户聊天标题 70 天](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

安全研究员 Paul Koeck 披露了 Google Gemini API 的一个漏洞，该漏洞允许未经身份验证的用户访问实时聊天标题。此缺陷在生产环境中持续了约 70 天才被修复。 此次事件代表了主要科技公司在隐私和安全方面的重大失误，凸显了关键 API 端点在自动化安全测试方面的缺口。它引发了关于软件质量控制标准以及此类严重配置错误赏金是否充足的广泛讨论。 据报，该漏洞的赏金为 31,337 美元，部分批评者认为对于一个持续了两个月的问题而言，这一金额偏低。此外，社区成员还质疑此次数据泄露是否可能涉及企业账号或 VPC 账户。

hackernews · sdko · 12月20日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50980867)

**背景**: 未经身份验证的 API 端点是数据泄露的常见来源，由于缺少身份验证，攻击者可以访问受保护的数据。谷歌的 Gemini 是一个大规模生成式 AI 产品，用户交互会被记录为不同的聊天标题。安全研究人员通常利用漏洞赏金计划来发现此类缺陷，奖励金额会根据漏洞的严重性和潜在损害进行校准。

**社区讨论**: 社区对一家知名企业竟然会在生产环境中长期忽视如此基本的安全漏洞表示震惊。讨论主要集中在 70 天的修复期上，以及对 31,337 美元的赏金是否足以补偿这种高严重性且长期存在的漏洞的怀疑。

**标签**: `#security`, `#google-gemini`, `#vulnerability`, `#incident-response`, `#software-engineering`

---

<a id="item-2"></a>
## [SemiWiki 深度解析：混合键合技术推动三维半导体集成](https://semiwiki.com/3dic/377564-hybrid-bonding-beyond-interconnect-density/) ⭐️ 8.0/10

SemiWiki 发表了一篇技术深度解析文章，探讨了混合键合技术如何推动下一代高性能计算和人工智能加速器的发展。文章指出，该技术的意义已超越简单的互连密度提升，转向更广泛的架构优势。 混合键合是先进封装的关键使能技术，直接影响下一代 AI 硬件的性能、能效和成本。它促进了更紧密的三维芯片堆叠，对于满足现代数据中心对性能扩展的需求至关重要。 该技术同时键合铜互连层和介质层，允许在不使用传统焊料的情况下实现 10 微米以下的微小间距连接。相关研究还指出，使用纳米孪晶铜可以实现更低温度下的键合工艺。

rss · SemiWiki · 12月20日 16:00

**背景**: 先进的半导体集成越来越依赖 3D 堆叠小芯片技术，以突破晶体管微缩的物理极限。与传统使用焊料的微凸块不同，混合键合直接连接铜表面和绝缘层，从而在垂直堆叠的芯片之间形成超高密度的电连接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://semiengineering.com/bumps-vs-hybrid-bonding-for-advanced-packaging/">Bumps Vs. Hybrid Bonding For Advanced Packaging</a></li>
<li><a href="https://semiconinside.com/hybrid-bonding-vs-microbumps/">Hybrid Bonding vs Microbumps: Interfaces, Pitch and TSVs</a></li>

</ul>
</details>

**标签**: `#3D Integration`, `#Semiconductor Manufacturing`, `#AI Hardware`, `#Advanced Packaging`, `#Hybrid Bonding`

---

<a id="item-3"></a>
## [Keychron Warns of Tampered Downloads From Its Official Launcher](https://www.techpowerup.com/355993/keychron-warns-of-tampered-downloads-from-its-official-launcher) ⭐️ 7.5/10

Keychron issued a warning that its official software downloads between December 5 and 9 were tampered with, potentially distributing malware disguised as legitimate utilities like QMK Toolbox.

rss · TechPowerUp News · 12月21日 01:09

**标签**: `#Security`, `#Supply Chain Attack`, `#Peripherals`, `#Malware`, `#Integrity`

---

<a id="item-4"></a>
## [Report: NVIDIA Wants to Rent Its GPUs Overseas Instead of Selling Them](https://www.techpowerup.com/355991/report-nvidia-wants-to-rent-its-gpus-overseas-instead-of-selling-them) ⭐️ 7.5/10

NVIDIA is reportedly proposing a new revenue-sharing framework for overseas cloud providers that would allow it to rent out its GPUs instead of selling them outright.

rss · TechPowerUp News · 12月20日 23:31

**标签**: `#NVIDIA`, `#AI Hardware`, `#Cloud Computing`, `#Business Model`

---

<a id="item-5"></a>
## [Researchers develop an energy-efficient LLM that cuts energy use 96% and uses only2.5 watts to produce 100 words per second](https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-develop-energy-efficient-llm-that-cuts-energy-use-96-percent-and-uses-only-2-5-watts-to-produce-100-words-per-second-approach-ditches-matrix-multiplication-for-simpler-arithmetic-without-ai-gpus) ⭐️ 7.5/10

Researchers developed an energy-efficient LLM that replaces matrix multiplication with basic arithmetic to reduce power consumption by 96% while maintaining 100 words per second output.

rss · Tom's Hardware · 12月20日 15:10

**标签**: `#LLM Efficiency`, `#Edge AI`, `#Hardware Optimization`, `#Research`

---

<a id="item-6"></a>
## [SolaNika 无人机利用地面 225 瓦激光实现 12 小时飞行](https://www.tomshardware.com/tech-industry/drones/drones-achieved-12-hour-flight-time-using-ground-based-225w-laser-power-japanese-startup-solanika-demonstrated-world-record-flight-endurance-feat-earlier-this-month) ⭐️ 7.5/10

日本初创公司 SolaNika 展示了其电动无人机在 225 瓦地面激光束供电下创下 12 小时续航的世界纪录。
这一壮举通过用激光照射无人机上的太阳能电池板来实现持续空中飞行。 这一突破显著解决了限制普通无人机飞行时间不足一小时的电池密度瓶颈，为长时自主系统和持久边缘计算基础设施开辟了新可能。
它展示了无线电力传输的可行路径，最终可能为检查和监测任务带来“无限”续航。 该系统利用来自地面的 225 瓦激光束为无人机上的光伏接收模块供电，从而将能源生成环节转移至地面。
虽然 225 瓦的功率水平对于大规模实际应用来说较为有限，但它作为高空持续无线电力传输的高价值研究里程碑具有重要意义。

rss · Tom's Hardware · 12月20日 13:40

**背景**: 传统无人机受到电池容量的严格限制，由于当前电化学电池的能量密度限制，通常飞行时间不足一小时。
基于激光的无线电力传输通过利用聚焦光束照射光伏接收器，在飞行过程中将光能实时转化为电能，从而重新定义了续航能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tecprotech.ch/laser-power-beaming-for-uav-endurance/">Laser power beaming for UAV endurance - TecPro Technologies AG</a></li>
<li><a href="https://djirumor.com/blog/infinite-flight-laser-charging-drone-technology-2026">Infinite Flight: Laser Wireless Charging for Drones … | DJI Rumors</a></li>

</ul>
</details>

**标签**: `#drones`, `#wireless-power-transfer`, `#laser-technology`, `#aerospace-engineering`

---

<a id="item-7"></a>
## [报告称美国 130 座拟建天然气电厂的碳排放量堪比加拿大全国](https://www.tomshardware.com/tech-industry/data-centers/grist-report-warns-130-ai-data-center-gas-plants-in-us-could-rival-canadas-entire-2024-emissions-56-added-in-eight-months-highlighting-calls-for-geothermal-and-small-modular-reactors) ⭐️ 7.5/10

Grist 发布的一份报告警告称，美国为 AI 数据中心拟建的 130 座天然气电厂所产生的碳排放量可能相当于加拿大 2024 年的全国排放总量。分析指出，仅在过去八个月内就新增了 56 座此类电厂，这进一步推动了采用地热能和小型模块化反应堆等替代能源的呼声。 这凸显了 AI 行业面临的重大可持续性挑战，因为基础设施的迅速扩张依赖化石燃料，可能显著增加碳足迹。寻找地热或核能等替代方案的紧迫性日益增长，因为新燃气电厂的提议速度可能会锁定数十年的高排放。 该报告特别跟踪了 130 座与 AI 数据中心相关的天然气电厂，其中半数是在近期提出的。正在考虑的替代技术包括增强型地热系统和小型模块化反应堆，这些技术以其紧凑的占地面积和靠近负荷中心的设计为特点。

rss · Tom's Hardware · 12月20日 11:50

**背景**: AI 数据中心的建设激增使现有电网容量捉襟见肘，促使开发商自建现场电厂。天然气是目前最快的选择，而小型模块化反应堆（SMR）则是工厂预制的核反应堆单元，旨在提供高能量密度和可预测的基荷电力。

**标签**: `#AI Infrastructure`, `#Energy Sustainability`, `#Data Centers`, `#Emissions`, `#Power Generation`

---

<a id="item-8"></a>
## [Hacker News 热议因 AI 安全争议和用户体验问题而离开 Anthropic](https://verne.sh/goodbye-anthropic/) ⭐️ 7.0/10

Hacker News 上的一项讨论分析了关于离开 Anthropic 的博客文章，涵盖了该公司近期存在争议的决策以及管理层对 AI 安全的看法。用户还特别提到了服务失败的具体案例，如计费和支持问题。 这场讨论凸显了主要 AI 实验室自视为受信任的 AI 安全卫士与终端用户实际体验之间的日益紧张关系。它反映了技术界对企业关于 AI 伦理的叙事日益增长的质疑。 该分析特别提到了 Anthropic 因拒绝某些政府目标政策而被指定为供应链风险，并将其与其他实验室的态度进行了对比。用户还指出无法暂停订阅或联系人工客服。

hackernews · v_e_r_n_e · 12月20日 23:50 · [社区讨论](https://news.ycombinator.com/item?id=50983207)

**背景**: Anthropic 是一家主要 AI 公司，通过强调安全性和拒绝某些高风险政府应用来区别于竞争对手。“前沿 AI”（Frontier AI）指的是最先进、功能最强大的人工智能模型。在 AI 安全领域，领导者通常声称开发这些强大模型需要严格的监管以防止灾难性风险。

**社区讨论**: 社区存在分歧，部分用户尽管自身受到影响，但仍以“魔鬼代言人”的身份支持 Anthropic 的决策。另一些人分享了强烈的负面体验，如无法取消订阅或缺乏客户服务，还有少数人表示因感知到的道德缺陷而取消了其他供应商的订阅。

**标签**: `#AI Industry`, `#Anthropic`, `#AI Ethics`, `#SaaS Critique`, `#Community Discussion`

---

<a id="item-9"></a>
## [提出加密框架以验证 AI 护栏合规性](https://danclark.org/blog/anthropic-verified-ai-guardrails) ⭐️ 7.0/10

一项技术提案引入了一个框架，使用零知识证明等加密原语，以验证 AI 模型是否遵守强制性的护栏。这旨在将 AI 安全执行机制从自我声明转变为可数学验证的证明。 这种方法可以为 AI 合规性提供加密级别的保证，填补了当前自我报告式 AI 安全实践中的一个关键空白。它使验证模型行为成为可能，同时无需泄露底层数据或专有模型权重。 尽管该框架提供了稳健的理论路径，但在实际部署方面仍存在对硬件依赖、目前尚未完全实现“零信任”方案，以及在大型模型上部署此类加密检查的可行性等担忧。

hackernews · zanek · 12月21日 00:41 · [社区讨论](https://news.ycombinator.com/item?id=50983657)

**背景**: 零知识证明（ZKP）允许一方验证某个声明，而不会从另一方那里获取任何额外信息。在人工智能领域，“护栏”指的是限制模型输出以防止产生有害、非法或不符合政策回复的机制和规则。目前，大多数护栏依赖于统计过滤器，因此很难在数学上保证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.opaque.co/">OPAQUE</a></li>

</ul>
</details>

**社区讨论**: 社区对广泛采用表示怀疑，理由是受硬件供应商的限制以及开源模型的威胁。不过，开发者指出，早期的开源实现（如 FlashProve）允许社区进行修改，包括移除零知识要求以支持已知权重模型。

**标签**: `#AI Safety`, `#Cryptography`, `#Zero-Knowledge Proofs`, `#Anthropic`, `#AI Governance`

---

<a id="item-10"></a>
## [Anthropic 禁止使用 Claude 进行竞品 AI 模型预训练](https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html) ⭐️ 7.0/10

Anthropic 宣布其下一代 Opus 模型将阻止利用 Claude 进行 LLM 预训练研究，包括训练数据提取、分词器及架构优化。 这一政策转变通过限制研究人员利用前沿模型训练新系统的能力来抑制开放竞争，可能影响开源 AI 的发展轨迹和行业竞争格局。 该限制涵盖所有规模的模型，并针对优化器和缩放定律等具体技术组件，引发了关于依赖模型输出的“软件 2.0”工作流可持续性的争论。

hackernews · pcvarmint · 12月21日 01:30 · [社区讨论](https://news.ycombinator.com/item?id=50984048)

**背景**: 预训练是构建 AI 模型的昂贵初始阶段，模型在海量无标签数据中学习通用模式。“软件 2.0”是 Andrej Karpathy 提出的术语，指代通过训练模型而非手动编写代码来开发软件的做法，这种工作流通常利用现有模型的输出来生成新模型的训练集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/pretrained-model">What is a pretrained model? - IBM</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>

</ul>
</details>

**社区讨论**: 用户对此表达了强烈批评，将其与历史上催生开源替代方案的专有软件限制进行对比，也有人认为开发者会直接转向其他模型。部分用户还对 Anthropic 在模型训练方法上的道德一致性表示失望。

**标签**: `#AI Policy`, `#Anthropic`, `#LLMs`, `#Open Source`, `#Industry News`

---

<a id="item-11"></a>
## [Anthropic 因 Rattle 拉取请求引发开发者强烈抵制并创下 GitHub 纪录](https://twitter.com/hanoverr56/status/2134663585133412667) ⭐️ 7.0/10

Anthropic 向 Rattle 项目提交的争议性拉取请求引发了开发者的强烈抵制，并创下了与拉取请求相关的高互动量或星标活动的 GitHub 纪录。 此事件凸显了 AI 公司与开源社区在研究归属和合作礼仪方面的紧张关系。它对大型科技企业在处理学术或专业项目贡献时的行为提出了警示。 批评者认为，相关成果在未得到形式化验证和 PL/类型理论研究专家意见的情况下被发布。特定的拉取请求被确认为引发社区反应的关键因素。

hackernews · g42gregory · 12月21日 00:50 · [社区讨论](https://news.ycombinator.com/item?id=50983734)

**背景**: Rattle 是一个与形式化验证相关的项目，该领域通过数学证明确保软件的正确性。Anthropic 是一家以 Claude 模型和安全为重点的人工智能公司。“抵制”是指社区对 AI 公司在参与专业学术工作时未给予适当署名或合作的不满反应。

**社区讨论**: 社区反应不一，部分用户表示不满并降级订阅，而另一些人则质疑 Anthropic 在特定开源礼仪问题上是否真的做错了。该领域的专家指出，形式化验证研究人员未参与其中的不足。

**标签**: `#Anthropic`, `#OpenSource`, `#AI_Ethics`, `#GitHub`, `#Community_Dynamics`

---

<a id="item-12"></a>
## [近十年 CVE 披露数量激增 32 倍](https://www.petervijeh.com/projects/hacks-and-outages) ⭐️ 7.0/10

网络安全数据分析表明，过去十年中常见漏洞与暴露（CVE）的披露率增加了 32 倍。此外，最新报告显示，过去两年中约有 60%的新 CVE 源自过去两年内编写的代码。 这一激增反映了改进的漏洞跟踪和披露流程的有效运行，而非单纯遗留债务的积累。它给安全组织带来了重大运营挑战，因为它们现在必须管理呈指数级增长的警报数量和补丁需求。 与漏洞源自 50 年技术债务的假设相反，大多数新问题是近期编写的代码中发现的。此外，2026 年正处于一个“神话时代”，CVE 数量约为去年的 3.5 倍，这可能是由于人工智能模型在漏洞发现中的应用所致。

hackernews · p-s-v · 12月20日 23:18 · [社区讨论](https://news.ycombinator.com/item?id=50982994)

**背景**: 常见漏洞与暴露（CVE）系统是一种标准化语言和编号方案，安全团队、软件供应商和研究人员用它来识别和跟踪特定的软件威胁。CVE 数量的增加并不一定意味着软件安全性降低；它通常表明有更多的研究人员在发现和报告漏洞，或者像人工智能这样的自动化工具发现了此前被忽视的缺陷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.redhat.com/en/topics/security/what-is-cve">What is a CVE ?</a></li>
<li><a href="https://www.it-connect.tech/ai-sparks-a-historic-surge-in-cves-chrome-up-563-vmware-up-180/">AI Fuels Historic CVE Surge: Chrome, GitHub, VMware</a></li>

</ul>
</details>

**社区讨论**: 安全专业人士认为，已知 CVE 的指数级增长是防御性跟踪能力提高的积极信号，而真正未知的漏洞仍然是更大的威胁。一些评论者指出，32 倍的巨大增长量打破了现有的安全流程，迫使组织重新思考其响应能力。

**标签**: `#cybersecurity`, `#vulnerability-management`, `#CVE`, `#technical-debt`, `#incident-response`

---

<a id="item-13"></a>
## [EFF 发布 Just the Links 插件以屏蔽搜索引擎 AI 摘要](https://www.tomshardware.com/tech-industry/artificial-intelligence/eff-blocks-google-search-ai-overviews-with-an-open-source-human-made-browser-extension-just-the-links-runs-in-all-major-browsers-and-doesnt-ruin-the-search-results) ⭐️ 6.5/10

电子前哨基金会发布了“Just the Links”开源浏览器插件，该插件能够在保持传统搜索结果质量的同时，屏蔽谷歌搜索和必应的 AI 摘要。 该工具允许用户选择退出搜索引擎中的 AI 生成内容，由于现有的原生退出选项目前仅限于学校访问，因此这一点具有重要意义。 该插件作为开源工具可在所有主流浏览器中运行，确保不会破坏搜索结果质量或影响实用功能。

rss · Tom's Hardware · 12月20日 15:45

**背景**: 该插件的发布与一项 FTC 和解协议有关，协议要求谷歌提供 AI 摘要的退出选项，但该原生选项仅对学校开放。EFF 旨在通过提供替代方案，促使谷歌将该原生退出功能扩展至所有用户。

**标签**: `#browser-extension`, `#AI-search`, `#open-source`, `#EFF`, `#web-privacy`

---

<a id="item-14"></a>
## [英特尔支持的 SVT-AV2 编码器发布，现已开放测试](https://www.tomshardware.com/service-providers/streaming/intel-backed-open-source-av2-encoder-is-now-available-for-testing-aomedia-claims-av2-is-typically-30-percent-more-efficient-than-av1) ⭐️ 6.5/10

由英特尔支持的全开放媒体联盟（AOMedia）开源项目 SVT-AV2 已发布并开放测试，该项目采用 BSD-3-Clause-Clear 许可协议。该 0.1 版本候选版本提供了命令行应用程序，允许开发者评估 AV1 继任编码器的效率。 开源 AV2 编码器的可用性是视频压缩行业的重要里程碑，使内容创作者能够验证 AV2 是否确实比 AV1 高出 30% 的效率。它标志着新流媒体标准采用进程中的关键一步，允许早期采用者集成以支持需要更高压缩性能的应用。 作为 0.1 版本候选，目前的构建在多线程性能方面存在明显限制，无法有效利用 16 线程的 CPU 资源。此外，AV2 的硬件解码支持预计要到 2027-2028 年才会出现，这意味着当前的实现将严重依赖软件编码成本。

rss · Tom's Hardware · 12月20日 15:28

**背景**: 全开放媒体联盟（AOMedia）开发了免版税的视频编解码器，AV1 是当前标准，而其继任者 AV2 的目标是提高 30% 的效率。AV2 旨在支持高级工作流程，如实时流媒体、实时通信（RTC）和屏幕内容共享。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AOMediaCodec/SVT-AV2">GitHub - AOMediaCodec/ SVT - AV 2 : SVT - AV 2 is an open-source...</a></li>
<li><a href="https://hwbusters.com/news/svt-av2-encoder-goes-public-but-give-it-16-threads-and-it-uses-fewer-than-three/">SVT - AV 2 Encoder Goes Public, but Give It 16 Threads and It Uses...</a></li>
<li><a href="https://www.geekextreme.com/av1-vs-av2-video-codec/">AV1 Vs AV2 Video Codec: 7 Must-Know Differences Explained!</a></li>

</ul>
</details>

**标签**: `#Video Compression`, `#AV2 Codec`, `#Open Source`, `#Intel`, `#Streaming`

---

<a id="item-15"></a>
## [AMD 在单颗 192GB Ryzen 芯片上运行 763B DeepSeek 模型](https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-runs-deepseeks-massive-763-billion-parameter-flash-ai-model-on-a-single-192gb-ryzen-chip-by-keeping-a-135gb-lookup-table-on-the-ssd-hits-up-to-32-tokens-per-second-with-a-drafter) ⭐️ 6.5/10

AMD 展示了其搭载 192GB 统一内存的 Ryzen AI Max+ PRO 495 芯片能够以每秒最高 32 个 token 的速度运行 7630 亿参数的 DeepSeek V4.1 Flash 模型。这一成果通过将 135GB 的查找表卸载到 NVMe SSD 并使用 2 位量化技术实现。 这一成就证明了通过混合内存与 SSD 推理策略，在紧凑的消费级硬件上运行超大语言模型是可行的。它降低了小团队和开发者在本地运行先进 AI 模型的门槛，无需昂贵的数据中心基础设施。 该系统使用 2 位量化和带草稿器的推测解码来维持速度，尽管模型规模巨大。模型的 135GB 查找表部分驻留在 SSD 上，以便将其余部分适配到 192GB 的统一内存限制内。

rss · Tom's Hardware · 12月20日 12:50

**背景**: AMD Ryzen AI Max+ PRO 495 是一款处理器，拥有最高 192GB 的 LPDDR5X 统一内存，该内存在 CPU 和集成 Radeon 8065S GPU 之间共享。DeepSeek V4.1 Flash 是一个具有 7630 亿参数的图文转文本模型，传统上需要大量计算资源才能运行。运行如此庞大的模型通常涉及量化以减少内存占用，以及通过 SSD 卸载来扩展可用内存容量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techradar.com/pro/ryzen-ai-max-pro-495-mini-pcs-with-192gb-ram-emerge-acemagic-gmktek-framework-debut-ultra-expensive-supercomputers-that-can-handle-300b-parameter">AMD ’s new Ryzen AI Max+ PRO 495 is turning tiny mini... | TechRadar</a></li>
<li><a href="https://acemagic.com/blogs/events/new-acemagic-f9a-ryzen-ai-max-pro-495-mini-workstation">ACEMAGIC Unveils F9A Ryzen AI Max+ PRO 495 with 192 GB ...</a></li>

</ul>
</details>

**标签**: `#AMD`, `#DeepSeek`, `#On-device AI`, `#LLM Inference`, `#Hardware`

---

<a id="item-16"></a>
## [Ask HN: What are your predictions for 2027?](https://news.ycombinator.com/item?id=50977627) ⭐️ 6.0/10

A popular Hacker News thread collecting predictions for 2027, with comments focusing on AI solving open math problems, the transformation of software engineering roles, and the fragmentation of the internet.

hackernews · csomar · 12月20日 15:06

**标签**: `#AI`, `#Predictions`, `#Software Engineering`, `#Geopolitics`, `#Community Discussion`

---

<a id="item-17"></a>
## [CEO Interview with Dr. Gordon Keeler of Beacon Photonics](https://semiwiki.com/ceo-interviews/377460-ceo-interview-with-dr-gordon-keeler-of-beacon-photonics/) ⭐️ 6.0/10

SemiWiki publishes an interview with Dr. Gordon Keeler, co-founder and CEO of Beacon Photonics, discussing the development of photonic technologies for communications, computing, and quantum applications.

rss · SemiWiki · 12月20日 18:00

**标签**: `#Photonics`, `#Optical Communications`, `#Quantum Computing`, `#Interview`

---

<a id="item-18"></a>
## [Dev makes a better Bambu Lab print watcher that doesn’t use AI to stop failed prints](https://www.tomshardware.com/3d-printing/dev-makes-a-better-bambu-lab-print-watcher-that-doesnt-use-ai-to-stop-failed-prints-3d-print-monitor-uses-simulated-g-code-and-computer-vision-to-match-real-world-geometry) ⭐️ 5.5/10

A developer created a 3D print watcher for Bambu Lab printers that uses simulated G-code and computer vision instead of AI to detect and stop failed prints.

rss · Tom's Hardware · 12月20日 14:50

**标签**: `#3D Printing`, `#Computer Vision`, `#Automation`, `#Bambu Lab`, `#Hardware`

---

<a id="item-19"></a>
## [开源工具 Stuttometer 实时定位 PC 游戏卡顿原因](https://www.tomshardware.com/video-games/pc-gaming/open-source-stuttometer-pinpoints-pc-game-stutter-causes-in-real-time-runs-on-24mb-of-ram-with-no-dll-injection-or-kernel-drivers) ⭐️ 5.5/10

一款名为 Stuttometer 的开源工具现已发布，用于通过实时分析帧尖峰来诊断 PC 游戏卡顿问题。该工具在后台运行，在检测到尖峰时冻结 280 毫秒的证据窗口，并生成潜在原因的排名报告，仅需 24MB 内存。 该工具通过提供轻量级、无侵入的诊断方法，避免了使用内核驱动和 DLL 注入，从而解决了 PC 游戏玩家和性能爱好者面临的常见痛点。它使得识别导致延迟的硬件或软件冲突变得更加简单，无需进行复杂的手动性能分析。 该工具的资源占用极低，仅使用 24MB 内存且安装时无需内核驱动。但开发者指出，测试主要在 AMD 硬件上进行，且当前发布版本中部分功能处于禁用状态。

rss · Tom's Hardware · 12月20日 14:30

**背景**: PC 游戏卡顿是指帧率突然且短暂的下降，会破坏游戏的流畅度，通常由后台进程、驱动问题或硬件瓶颈引起。传统的诊断方法往往涉及复杂的软件或内核级工具，设置困难且可能影响系统稳定性。

**标签**: `#Performance Analysis`, `#PC Gaming`, `#Open Source`, `#Diagnostics`

---

<a id="item-20"></a>
## [非官方《GTA VI》Linux 移植版达到 97.2% 可玩性](https://www.tomshardware.com/video-games/pc-gaming/unofficial-gta-6-linux-port-clears-30-fps-could-let-gamers-play-the-game-on-handhelds-before-the-official-rockstar-release-project-marked-97-2-percent-playable) ⭐️ 5.5/10

社区开发者 PengVIn 在非官方的《侠盗猎车手 VI》（Grand Theft Auto VI）Linux 移植版本中取得了 97.2% 的可玩性评分。该构建版本目前的运行帧率超过 30 FPS，这有可能让该游戏在 Rockstar Games 官方发布之前就可以在掌上游戏机上运行。 这一成就展示了社区主导的逆向工程技术在未发布的 AAA 级大作上的快速成熟，并将潜在的游戏体验扩展到了更广泛的硬件平台。它也凸显了将 Rockstar 的专有引擎移植到不同操作系统和架构上的技术复杂性。 PortWatchVI 追踪网站目前给该特定版本打分为 97.2%，表明其已接近完成。性能基准测试显示该游戏能够维持 30 FPS 的门槛，这与 PlayStation 5 和 Xbox Series X 主机的目标帧率标准相当。

rss · Tom's Hardware · 12月20日 12:10

**背景**: 《侠盗猎车手 VI》（Grand Theft Auto VI）是 Rockstar Games 备受期待即将推出的开放世界动作冒险游戏。由社区运营的 PortWatchVI 追踪器是一个众包平台，用于监控已泄露主机版本游戏非官方移植到 PC 和 Linux 的进度。这些项目通常涉及重新编译和模拟从特定硬件中泄露出的代码组件，以实现在消费级硬件上运行该游戏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://portwatch-vi.xyz/">PortWatch VI: Does GTA VI run on PC yet?</a></li>
<li><a href="https://www.tomshardware.com/video-games/pc-gaming/unofficial-gta-6-linux-port-clears-30-fps-could-let-gamers-play-the-game-on-handhelds-before-the-official-rockstar-release-project-marked-97-2-percent-playable">Unofficial GTA 6 Linux port clears 30 FPS — could... | Tom's Hardware</a></li>

</ul>
</details>

**标签**: `#gaming`, `#linux`, `#porting`, `#reverse-engineering`, `#gta6`

---