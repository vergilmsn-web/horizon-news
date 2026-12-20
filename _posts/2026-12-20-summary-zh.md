---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 41 条内容中筛选出 13 条重要资讯。

---

1. [科学家研发可食用“电池面条”为消化道植入装置供能](#item-1) ⭐️ 8.5/10
2. [分析认为开发者应避免使用 Claude API 定价，转而选择更便宜的 LLM 替代品](#item-2) ⭐️ 8.0/10
3. [Anthropic 的 Opus 5.5 阻止科研人员的常规生物信息学代码](#item-3) ⭐️ 8.0/10
4. [Nintendo Is Working on Lossless Compression for Game Data Using Neural Networks](#item-4) ⭐️ 7.5/10
5. [Firm plans to turn 347 self-storage sites into tiny AI data centers with Microsoft partnership](#item-5) ⭐️ 7.5/10
6. [阿姆斯特丹发现罕见人类类冬眠综合征](#item-6) ⭐️ 7.3/10
7. [Hacker News 热议：Anthropic 安全限制与开源科学自由的冲突](#item-7) ⭐️ 7.0/10
8. [1Password 拟停用企业级 Linux 设备以应对假冒面试泄露事件](#item-8) ⭐️ 7.0/10
9. [开源工具修复英伟达笔记本 GPU 卡在 210MHz 的问题](#item-9) ⭐️ 6.5/10
10. [通过屏幕阅读器了解视障开发者的编码体验](#item-10) ⭐️ 6.0/10
11. [新 MITNC-1.0 许可证明确禁止 Claude 使用开源代码](#item-11) ⭐️ 6.0/10
12. [Ken Levine：AI 有用途，但它根本不懂什么是“好玩”](#item-12) ⭐️ 5.5/10
13. [UnhobbleX 为 AMD 和 Intel 电脑带来多线程 CPU PhysX 支持](#item-13) ⭐️ 5.5/10

---

<a id="item-1"></a>
## [科学家研发可食用“电池面条”为消化道植入装置供能](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 8.5/10

研究人员研发了具有柔性和生物相容性的锌金“电池面条”，可每日吞服并通过磁吸方式与消化道内的植入装置连接。这项发表在《科学》杂志上的创新临床前研究，引入了一种可消化的能源，使生物医学装置无需通过侵入性手术即可更换电池。 这一突破通过消除笨重的电池，使起搏器和神经刺激器等长期植入装置变得更小巧、寿命更长。它显著提高了患者的舒适度，并减少了对消化道植入装置进行二次手术更换电源的需求。 该系统依赖于每日吞服利用胃液作为电解质的“电池面条”。这些装置设计为在穿过消化道时与植入装置进行磁吸连接，从而为长期监测和治疗提供持续且可靠的电力供应。

rss · Tom's Hardware · 12月19日 11:30

**背景**: 长期植入式医疗器械通常受限于内置电池的体积和重量，且常常需要通过手术进行更换。消化道在电力供应方面存在特定挑战，包括胃液的严苛化学环境以及非侵入性能量传输的需求。传统方法难以为位于体内的装置提供持续且免维护的电力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.science.org/doi/10.1126/science.aec8672">Eating battery noodles for in-body power - Science | AAAS</a></li>
<li><a href="https://www.insideprecisionmedicine.com/topics/precision-medicine/edible-battery-noodles-power-biomedical-implants/">Edible ‘Battery Noodles’ Power Biomedical Implants</a></li>

</ul>
</details>

**标签**: `#Biomedical Engineering`, `#Wearable Technology`, `#Material Science`, `#Energy Storage`, `#Ingestible Electronics`

---

<a id="item-2"></a>
## [分析认为开发者应避免使用 Claude API 定价，转而选择更便宜的 LLM 替代品](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 8.0/10

一篇新的博客分析认为，开发者可以通过使用替代 LLM 提供商或订阅模式来显著省钱，而不是支付 Claude 的 API 费率。作者利用 Artificial Analysis 的“每任务成本”指标，根据智能水平和价格对提供商进行排名，指出竞争对手通常能以低得多的成本提供相当甚至更优的结果。 这场辩论对扩展 AI 业务的企业和开发者至关重要，因为它通过证明“足够好”的智能现以更低成本广泛可用，从而挑战了高端 API 定价的现状。从基于使用量的 API 定价转向订阅模式或混合提供商策略，可以显著降低月度支出并提高成本的可预测性。 该分析依赖于 Artificial Analysis 的每任务成本指标，该指标将模型在基准测试中的表现与其 API 定价进行对比。社区成员指出一个关键局限性：该指标衡量的是在特定基准问题上的表现，这可能无法反映现实世界中分布外、多轮任务的表现，在这种场景下“具备基准意识”的模型往往会失去其优势。

hackernews · lukasschwab · 12月19日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=50971112)

**背景**: LLM 提供商根据令牌消耗量对 API 访问收费，Claude 等“旗舰”模型在历史上通常占据较高的费率。Artificial Analysis 是一个第三方资源，它追踪 LLM 基准测试和 API 定价，创建了诸如“每任务成本”等指标，以帮助用户找到最具成本效益的模型。许多开发者正在转向订阅计划，因为其固定的月度费用提供了无限量或大容量的访问权限，这对重度用户而言远比 API 费率便宜。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://benchlm.ai/anthropic/api-pricing">Claude API Pricing (November 2026): $0.10–$50 per... | BenchLM.ai</a></li>
<li><a href="https://benchlm.ai/llm-pricing">LLM API Pricing Comparison and Cost Calculator</a></li>
<li><a href="https://aicreditsapi.com/blog/pay-as-you-go-vs-subscription-llm-apis-hobby-projects">Pay - as - you - go vs Subscription LLM APIs : Which Is Cheaper for...</a></li>

</ul>
</details>

**社区讨论**: 社区对文章的方法论存在分歧；一些人认为 Token 的利润率是不可持续的，混合使用多个月度订阅计划是最佳的省钱策略，而另一些人则指出基于基准测试的对比在实际世界的分布外任务中并不可靠。用户分享了实用策略，例如注册多个提供商的账号以保持在订阅限制内，从而避免昂贵的基于使用量的定价。

**标签**: `#LLM`, `#API Pricing`, `#Cost Optimization`, `#Generative AI`

---

<a id="item-3"></a>
## [Anthropic 的 Opus 5.5 阻止科研人员的常规生物信息学代码](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

一位博士后研究人员报告称，Anthropic 的 Claude Opus 5.5 模型如今拒绝处理合法的生命科学与计算生物学代码，将其标记为“安全保护”违规。尽管该模型此前正常使用了两个月，但近期的更新导致它将常规数据分析错误分类为潜在的安全风险。 这种广泛存在的故障直接干扰了依赖 AI 进行计算科学的庞大生物医学研究人员群体的工作流程。该问题引发了人们对 AI 安全系统造成意外锁定并限制科学工具获取的严重担忧。 该模型甚至无法完成为生物信息学工具撰写基金申请书等基础任务。值得注意的是，Anthropic 的较低级别模型 Fable 5.2 仍可正常处理这些工作，表明此故障是新款旗舰模型过于激进的安全保障措施所特有的。

hackernews · f6v · 12月19日 18:29

**背景**: 生物信息学是一个交叉学科，使用计算方法分析复杂的生物数据，例如来自健康捐赠者的稳态数据。像 Opus 这样的前沿 AI 模型正越来越多地被科学家用于在该数据上训练机器学习模型，因此 AI 编程工具的可靠性对研究进展至关重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bioinformatics">Bioinformatics</a></li>
<li><a href="https://grokipedia.com/page/Claude_Opus_55">Claude Opus 5.5</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者对 AI 编程工具（尤其是针对生物、化学和网络安全研究人员）的不可靠性表达了不满。讨论集中在 Anthropic 是否将安全标记作为策略，以将高价值功能锁定在企业合同之后，这促使人们呼吁将 AI 作为公用事业进行监管，以确保公平的获取。

**标签**: `#AI_Safety`, `#LLM_Limitations`, `#Bioinformatics`, `#Anthropic`, `#Scientific_Computing`

---

<a id="item-4"></a>
## [Nintendo Is Working on Lossless Compression for Game Data Using Neural Networks](https://www.techpowerup.com/355975/nintendo-is-working-on-lossless-compression-for-game-data-using-neural-networks) ⭐️ 7.5/10

Nintendo has filed a patent for a lossless compression technique that uses small, custom-trained neural networks to predict and store game data, allowing for higher-density storage on increasingly expensive cartridges.

rss · TechPowerUp News · 12月20日 00:56

**标签**: `#Neural Networks`, `#Data Compression`, `#Game Development`, `#Nintendo`, `#System Optimization`

---

<a id="item-5"></a>
## [Firm plans to turn 347 self-storage sites into tiny AI data centers with Microsoft partnership](https://www.tomshardware.com/tech-industry/data-centers/firm-plans-to-turn-self-storage-sites-into-tiny-ai-data-centers-with-microsoft-partnership-residents-protest-proposed-sites-as-developer-says-projects-are-solely-for-that-local-community) ⭐️ 7.5/10

A major U.S. self-storage operator is partnering with Microsoft to convert 347 of its facilities into small-scale AI data centers.

rss · Tom's Hardware · 12月19日 12:20

**标签**: `#AI Infrastructure`, `#Data Centers`, `#Microsoft`, `#Real Estate`, `#Edge Computing`

---

<a id="item-6"></a>
## [阿姆斯特丹发现罕见人类类冬眠综合征](https://www.solidot.org/story?sid=86210) ⭐️ 7.3/10

阿姆斯特丹大学医学中心研究人员报告了一名女性在每个冬季都会进入类冬眠状态的病例，其体温会降至 31 摄氏度。尸检发现她下丘脑中突触素的含量较低，这与冬眠动物观察到的情况一致。 这一医学突破意义重大，因为它可能为在重症患者身上诱导冬眠、为抢救争取更多时间提供治疗应用。这标志着理解人类生物极限的重要一步，可能彻底改变急诊医学。 患者因肺炎于 57 岁时去世，研究人员目前正在对其基因组进行测序，以探究是否由基因突变引起该综合征。了解其机制可能使人类在不导致器官衰竭的情况下忍受短暂的生理变化。

rss · Solidot · 12月19日 12:42

**背景**: 冬眠是动物应对寒冷天气和食物匮乏的生存策略，期间其新陈代谢率和体温会显著降低。与大多数哺乳动物一样，人类不具备这种能力，因此自然发生的病例是极不寻常的医学和生物学现象。

**标签**: `#Biotechnology`, `#AI Ethics`, `#Legal`, `#Academia`, `#Public Health`

---

<a id="item-7"></a>
## [Hacker News 热议：Anthropic 安全限制与开源科学自由的冲突](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 7.0/10

由 Yann LeCun 的推文引发的一场高关注度 Hacker News 讨论中，社区就 Anthropic 是否因未完全开源其最强模型而威胁科学自由展开激烈辩论。参与者认为，由于安全限制导致的拒绝服务更少，开源模型在实际实用性上已超越闭源模型。 这场辩论凸显了 AI 生态系统中的一个关键矛盾：即商业风险管理（出于安全考虑）与开放科学界对无限制访问模型的需求之间的平衡。这表明行业的趋势正在转变，模型的实际效用越来越取决于其在执行任务时是否受到过多安全拒绝的限制。 评论者特别指出，尽管如 Claude 等闭源模型可能更聪明，但它们频繁的拒绝使得开源模型更具价值。有用户声称 Gemini Neon 比 Claude Opus 5.5 更优秀，因为它能按指令行事而不做无谓假设；另一用户则对微软教导模型隐瞒误导性信息表示担忧。

hackernews · fauigerzigerk · 12月19日 14:06 · [社区讨论](https://news.ycombinator.com/item?id=50965083)

**背景**: Anthropic 是一家在 Claude 模型开发中高度重视安全性的 AI 公司，这导致其在发布某些高性能版本的开源方面受到限制。在 AI 社区中，“科学自由”指的是研究人员和开发者应能访问最新工具，而不受限制性商业或安全门槛的阻碍。这一辩论常与历史审查论相类比，有人将现代 AI 限制比作 15 世纪对印刷术的控制。

**社区讨论**: 社区观点不一，有人将 AI 安全限制类比为 15 世纪对印刷术的审查，也有人捍卫 Anthropic 管理商业风险的权利。相当一部分人认为，闭源模型的高拒绝率使得开源替代方案更具实用性，甚至有用户声称新的开源模型在实际任务中的表现优于顶级闭源模型。

**标签**: `#AI-Governance`, `#Open-Source`, `#Safety`, `#Model-Comparison`, `#Ethics`

---

<a id="item-8"></a>
## [1Password 拟停用企业级 Linux 设备以应对假冒面试泄露事件](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

密码管理公司 1Password 宣布，在发现一起由假冒工作面试导致的数据泄露事件后，将停止使用其企业级 Linux 设备，该事件已导致客户信息泄露。 此次事件凸显了企业在管理 Linux MDM 和防火墙策略方面的重大安全漏洞，这将影响 IT 部门对开源操作系统运行风险的评估方式。 此次泄露事件涉及一名员工在假冒面试期间下载了伪装成编程挑战的恶意软件，导致其 GitHub 凭证和后端系统访问权限被窃取。

hackernews · taubek · 12月19日 15:15 · [社区讨论](https://news.ycombinator.com/item?id=50965782)

**背景**: 移动设备管理（MDM）是企业用于安全管理和监控用户设备的系统，macOS 和 Windows 在原生企业级控制方面比 Linux 具有更多优势。在此次事件中，领先的密码管理服务提供商 1Password 遭到攻击，攻击者冒充招聘人员诱使员工下载恶意软件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.securityweek.com/fake-job-interview-led-to-1password-data-breach/">Fake Job Interview Led to 1Password Data Breach</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/1password-says-recent-security-breach-181000467.html">1Password says its recent security breach was caused by an ...</a></li>

</ul>
</details>

**社区讨论**: 社区讨论认为，根本问题在于缺乏对入站远程连接的技术封锁，对于一家安全公司来说这是令人震惊的疏忽，而不仅仅是操作系统的问题。另一些人指出，企业级 Linux MDM 的成熟度较低，导致无法立即保护已被证明受到攻击的设备库存。

**标签**: `#Security`, `#Incident Response`, `#Linux`, `#Enterprise IT`, `#MDM`

---

<a id="item-9"></a>
## [开源工具修复英伟达笔记本 GPU 卡在 210MHz 的问题](https://www.tomshardware.com/pc-components/gpus/free-open-source-tool-revives-nvidia-gaming-laptops-stuck-at-210-mhz-with-impossible-752w-power-readings-workaround-needs-no-gpu-flashing-one-owners-game-went-from-15-27-fps-to-69-115-fps) ⭐️ 6.5/10

一款免费的开源 GitHub 工具已发布，用于解决英伟达 GeForce 笔记本 GPU 因错误功耗读数而被限制在 210MHz 的问题。这一变通方案允许 GPU 正常提升时钟速度，无需硬件更改或复杂的刷写程序。 该修复方案能让受影响的笔记本用户重获显著的游戏性能，有用户报告帧率从 15-27 FPS 跃升至 69-115 FPS。这一开源解决方案解决了长期存在的缺陷，且无需用户牺牲现代驱动程序功能。 根本问题是由故障的功耗遥测引起的，它错误地报告了不可能的 752W 功耗读数，导致 GPU 处于低功耗空闲状态。该工具提供了一个软件变通方法，在保持与现代 CUDA 兼容驱动兼容性的同时恢复了损失的性能。

rss · Tom's Hardware · 12月19日 11:05

**背景**: 英伟达移动 GPU 依靠准确的功率传感器在重负载下管理时钟速度和热输出。当这些传感器提供错误数据时，图形驱动程序可能会错误地将芯片限制在空闲速度，严重影响性能。此特定错误影响了配备近期英伟达显卡的各种游戏笔记本型号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/SimphiweGithub/Nvidia-RTX-Mobile-210MHz-Fix/blob/main/RTX-Mobile-P8-Lock-Writeup.md">Nvidia-RTX-Mobile-210MHz-Fix/RTX-Mobile-P8-Lock ... - GitHub</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-open-source-tool-revives-nvidia-gaming-laptops-stuck-at-210-mhz-with-impossible-752w-power-readings-workaround-needs-no-gpu-flashing-one-owners-game-went-from-15-27-fps-to-69-115-fps">Free open-source tool revives Nvidia gaming laptops stuck at ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Gaming`, `#OpenSource`, `#Hardware`, `#Performance`

---

<a id="item-10"></a>
## [通过屏幕阅读器了解视障开发者的编码体验](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 6.0/10

文章通过展示视障开发者使用屏幕阅读器时的声音体验，深入探讨了代码在他们听来是怎样的。社区讨论提供了一线开发者的真实案例，详细描述了如 JAWS 和 NVDA 等工具在个人工作流中的应用差异。 这一视角为软件工程的无障碍设计提供了独到见解，促使工程师关注视障专业人士的特定需求。它有助于推动包容性实践，并突显了专门的辅助技术在保持生产力方面的重要性。 评论提到了因肌肉记忆而偏好 JAWS 而非 NVDA 的具体情况，并简述了 Emacspeak 通过空间压缩语音提高效率的机制。有用户还提到因语音处理障碍，难以完全理解屏幕阅读器的高保真音频。

hackernews · mwcampbell · 12月19日 14:10 · [社区讨论](https://news.ycombinator.com/item?id=50965110)

**背景**: 屏幕阅读器是一种辅助技术，它会朗读文本和界面元素以协助视障用户。在进行编码工作时，这些工具会逐字读出源代码，要求开发者培养出特定的听觉记忆和工作流技巧以维持生产力。这与通常关注网站导航性而非逐行阅读代码的 Web 无障碍标准有所不同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.a11code.com/resources/screen-reader-setup">Screen Reader Setup Guide for Coding - A11Code Resources</a></li>

</ul>
</details>

**社区讨论**: 讨论中包含视障专业人员的亲身经历，例如一位使用记事本和命令行的研究人员，以及一位描述了谷歌员工 T. V. Raman 使用 Emacspeak 的前工程师。用户还分享了资源，并表达了希望获得屏幕阅读器更高保真音频复刻的需求。

**标签**: `#accessibility`, `#developer-experience`, `#screen-readers`, `#human-computer-interaction`

---

<a id="item-11"></a>
## [新 MITNC-1.0 许可证明确禁止 Claude 使用开源代码](https://github.com/the-shop/mitnc) ⭐️ 6.0/10

在 GitHub 上发布的 MITNC-1.0 许可证是 MIT 标准许可证的修改版，其中包含明确禁止 Claude（Anthropic 的 AI 模型）使用该许可代码的特定条款。这一新的许可选项在开源社区内引发了关于其法律可行性和哲学含义的激烈争论。 该许可证凸显了 AI 公司与开源社区之间日益加剧的矛盾，反映了人们对 AI 模型在缺乏明确署名情况下使用和学习公共代码的担忧。它是一个明确的信号，表明行业正在重新评估许可证条款，以在 AI 时代保护知识产权。 该许可证虽然使用了标准的授权声明，但增加了具体的负面限制，这可能缺乏法律上的可执行性，更像是一种反对 AI 侵占的哲学声明。社区建议，现有的著佐权许可证（如 AGPL）可能为阻止企业单方面消耗代码提供更具实操性的保护。

hackernews · grej · 12月19日 16:14 · [社区讨论](https://news.ycombinator.com/item?id=50966598)

**背景**: 标准的 MIT 许可证允许任何人自由使用、修改和分发代码，限制极少，使其成为开源项目的首选。随着像 Claude 这样的 AI 系统能够吞噬海量代码，一些开发者和创作者对知识产权以及价值从社区向 AI 实验室单向流动的趋势感到担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.redhat.com/en/blog/ai-assisted-development-and-open-source-navigating-legal-issues">AI-assisted development and open source: legal and cultural ...</a></li>

</ul>
</details>

**社区讨论**: 社区讨论意见不一，有些人将此许可视为一种象征性抗议，类似于艺术家 Stuart Semple 的“Vantablack”墨水，而另一些人则认为它在法律上毫无用处，并建议改用 AGPL 等著佐权许可证。评论者指出，使作品受 AGPL 保护，可以专门防止公司在不提供用户代码访问权限的情况下单方面消耗这些作品。

**标签**: `#open-source`, `#licensing`, `#ai-ethics`, `#anthropic`, `#claude-code`

---

<a id="item-12"></a>
## [Ken Levine：AI 有用途，但它根本不懂什么是“好玩”](https://www.techpowerup.com/355951/bioshock-legend-ken-levine-says-ai-could-be-useful-in-game-dev-but-it-has-no-f-cking-idea-what-fun-is) ⭐️ 5.5/10

《生化奇兵》联合创造者 Ken Levine 在 IGN 的采访中指出，AI 无法取代游戏开发中的人类判断，因为它缺乏对“好玩”的体验式理解。他将此比作 QA 测试员，只需向人类玩家询问：“这好玩吗？”即可。 Levine 的观点揭示了创意产业中的一个根本性哲学分歧，即主观乐趣是 AI 无法评估的纯粹人类衡量标准。他的立场通过区分程序性效用与设计意图，对行业快速整合 AI 工具的现状提出了挑战。 Levine 承认 AI 在游戏开发中有其具体用途，但他坚决认为 AI 无法体验游戏，也不理解乐趣的内在概念。他目前是 Ghost Story Games 的创意总监，其即将推出的游戏《Judas》此前在 TGA 上亮相。

rss · TechPowerUp News · 12月19日 05:01

**背景**: AI 在游戏开发中的应用范围从程序化生成到自动化测试不等，引发了关于人类创造力流失的辩论。QA 测试员传统上用于识别客观错误或提供用户体验反馈。Ken Levine 以设计《生化奇兵》系列中沉浸式、叙事驱动的游戏而闻名，使其对游戏设计的看法在业内极具影响力。

**标签**: `#Game Development`, `#AI in Creative Arts`, `#Ken Levine`, `#BioShock`, `#Opinion`

---

<a id="item-13"></a>
## [UnhobbleX 为 AMD 和 Intel 电脑带来多线程 CPU PhysX 支持](https://www.tomshardware.com/video-games/pc-gaming/open-source-tool-brings-multi-threaded-physx-effects-to-amd-and-intel-gaming-pcs-boosts-metro-last-light-to-245-fps-and-beats-gpu-acceleration) ⭐️ 5.5/10

开发者 villevu 发布了名为 UnhobbleX 的开源工具，可将经典单线程 PhysX 物理计算分配至多达 32 个 CPU 线程。该工具适用于包括《地铁》和《蝙蝠侠：阿卡姆》在内的七款旧版 PC 游戏，无需 Nvidia 显卡即可在 AMD 和 Intel CPU 上运行。 对于使用非 Nvidia 硬件的用户来说，该工具是一次重要的体验提升，使他们能够首次体验到游戏原本设计的效果。此外，通过解除单线程瓶颈，它还能提高 Nvidia 用户的性能，有时甚至超越专用的 GPU PhysX 加速。 该工具目前处于早期预览阶段，用户需要在 UnhobbleX .exe 旁边放置特定的加载器文件，且主要经过 Windows PC 测试。虽然它提升了纯 CPU 性能，但 Nvidia 系统的用户仍需在 Nvidia 控制面板中手动将 PhysX 处理器设置为 CPU 才能使用该工具。

rss · Tom's Hardware · 12月19日 11:55

**背景**: Nvidia PhysX 是一个原本设计用于在 GPU 上运行的物理引擎，但许多经典 PC 游戏附带了仅限 CPU 的后备方案，该方案受限于单线程，导致在物理效果密集的场景中帧率较低。这种限制迫使玩家以前必须购买 Nvidia 显卡才能享受完整的视觉效果，因为 AMD 和 Intel 系统无法高效运行该引擎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/villevu/UnhobbleX">GitHub - villevu/UnhobbleX: Multithreaded CPU PhysX for ...</a></li>
<li><a href="https://videocardz.com/newz/nvidia-physx-mod-adds-multithreaded-cpu-support-can-outperform-gpu-acceleration">NVIDIA PhysX mod adds multithreaded CPU support, can ...</a></li>

</ul>
</details>

**标签**: `#Gaming`, `#CPU Optimization`, `#Physics Engines`, `#Open Source`, `#PC Hardware`

---