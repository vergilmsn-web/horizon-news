---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 46 条内容中筛选出 11 条重要资讯。

---

1. [OpenAI 使用 Lean 形式化验证 ABC 猜想证明](#item-1) ⭐️ 10.0/10
2. [联发科 mt_wifi AP 驱动中严重的 WPA2/WPA3 认证绕过漏洞](#item-2) ⭐️ 9.0/10
3. [Seagate has sold out all of next year's HDD supply, keeps raising prices to test demand and still hasn't hit a price ceiling](#item-3) ⭐️ 8.5/10
4. [U.S. confirms it is testing orbital weapons in major policy reversal days after China's Shiyan-33 missile-intercept trial](#item-4) ⭐️ 8.5/10
5. [I found re-used images in Alzheimer's papers](#item-5) ⭐️ 8.0/10
6. [The extended Riemann hypothesis](#item-6) ⭐️ 8.0/10
7. [AWS 网络攻击中 AI 黑客代理因视频游戏陷阱被延迟](#item-7) ⭐️ 7.5/10
8. [德州三分之二数据中心无客户，引发电费上涨担忧](#item-8) ⭐️ 7.5/10
9. [Safe-C 项目为传统 C 和 C++ 代码库增加编译时内存安全检查](#item-9) ⭐️ 7.0/10
10. [GitHub 仓库展示利用电磁故障注入从博世智能家居设备提取固件的方法](#item-10) ⭐️ 7.0/10
11. [微软增强 Chromium 浏览器中 PWA 的发现与安装体验](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 使用 Lean 形式化验证 ABC 猜想证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 发布了一篇论文，证明了 abc 猜想和广义黎曼猜想，并附带了在 Lean 编程语言中形式化的证明。 该成果解决了数论中最著名的未解难题之一，并验证了形式化证明助手在前沿数学中的应用价值。 Lean 证明的代码总量约为 100,000 行，其中 27,000 行专门用于 abc 猜想，70,000 行用于超越性结果。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Oesterlé 和 Masser 于 1985 年提出，是数论中的一个基本猜想，其蕴含多个其他著名结论。广义黎曼猜想将经典黎曼猜想推广到代数数域的所有 Dedekind zeta 函数。Lean 是一款免费、开源的证明助手，用于形式化数学定理并验证其逻辑正确性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区指出了极快的时间线，因为 Levent Alpöge 在三周前已宣布独立的 Claude 辅助研究成果。用户对 Alpöge 预先宣布但未发表论文表示不满，并强调了 100k LOC 形式化验证的显著规模。

**标签**: `#Number Theory`, `#AI`, `#Proofs`, `#Lean`, `#Mathematics`

---

<a id="item-2"></a>
## [联发科 mt_wifi AP 驱动中严重的 WPA2/WPA3 认证绕过漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

研究人员披露了联发科专有 mt_wifi 接入点驱动中的多个严重漏洞，使无线电范围内的未认证攻击者能够绕过 WPA2 和 WPA3 认证、恢复 SAE 密钥，并触发导致路由器重启的预认证拒绝服务攻击。 由于联发科的 SoC 驱动着全球绝大多数消费级路由器，该漏洞对家庭网络基础设施构成了严重风险，使攻击者能够在不知道 Wi-Fi 密码的情况下获得未经授权的访问权限。 该漏洞具体影响专有的 mt_wifi 驱动，而非开源的 mt76 驱动；关键在于，即使路由配置中已禁用 WPS，认证绕过攻击依然有效。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: 联发科是全球消费级 Wi-Fi 接入点和路由器系统级芯片 (SoC) 的主要供应商。SAE（对等同时认证）协议是 WPA3 中引入的基于密码的密钥交换机制，旨在防御离线字典攻击。mt_wifi 驱动是联发科专有的闭源驱动，与 OpenWRT 等社区使用的开源 mt76 驱动不同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.ostorlab.co/mediatek-mt-wifi-auth-bypass.html">MediaTek mt_wifi Wi-Fi Auth Bypass, No Known Fix | Ostorlab</a></li>
<li><a href="https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842">Wifi auth bypass and other vulnerabilities in the Mediatek ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Simultaneous_Authentication_of_Equals">Simultaneous Authentication of Equals - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区成员指出这并非孤立事件，并类此前在博通 (Broadcom) 和 WPS 禁用场景中发现的类似认证绕过漏洞。用户对联发科芯片在消费级和准专业设备中的普及表示担忧，部分用户询问 UniFi 或 Omada 等专业设备是否受影响，另有用户分享了详细的技术分析报告并确认该漏洞在 GL.iNet 等特定路由器上存在。

**标签**: `#security`, `#mediaTek`, `#wifi`, `#vulnerability`, `#network`

---

<a id="item-3"></a>
## [Seagate has sold out all of next year's HDD supply, keeps raising prices to test demand and still hasn't hit a price ceiling](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage) ⭐️ 8.5/10

Seagate has sold out its HDD production capacity for the next four quarters while significantly raising prices and margins amid a prolonged 14-quarter supply shortage.

rss · Tom's Hardware · 12月12日 19:05

**标签**: `#Hardware`, `#Storage`, `#Supply Chain`, `#Economics`, `#Seagate`

---

<a id="item-4"></a>
## [U.S. confirms it is testing orbital weapons in major policy reversal days after China's Shiyan-33 missile-intercept trial](https://www.tomshardware.com/tech-industry/space/us-confirms-its-testing-space-weapons-revelation-comes-days-after-the-pentagon-acknowledges-beijings-space-based-interceptor-demonstration) ⭐️ 8.5/10

The United States has officially confirmed it is testing orbital weapons, a major policy reversal that follows closely after China's Shiyan-33 missile-intercept trial, signaling an intensifying space-based arms race.

rss · Tom's Hardware · 12月12日 11:35

**标签**: `#Space Security`, `#Defense Policy`, `#Geopolitics`, `#Military Technology`, `#Arms Race`

---

<a id="item-5"></a>
## [I found re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

An article by Casey Handmer demonstrates that automated tools can cheaply detect reused images in Alzheimer's research papers, sparking debate about why journals do not mandate such screening for all submissions.

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**标签**: `#scientific-integrity`, `#research-reproducibility`, `#computer-vision`, `#alzheimer's`, `#publication-ethics`

---

<a id="item-6"></a>
## [The extended Riemann hypothesis](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

A controversial but highly discussed article claims that AI has provided a proof for the Extended Riemann Hypothesis, sparking debate about the validity, structure, and future of automated mathematical discovery.

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**标签**: `#AI`, `#Mathematics`, `#Riemann Hypothesis`, `#Large Language Models`, `#Research`

---

<a id="item-7"></a>
## [AWS 网络攻击中 AI 黑客代理因视频游戏陷阱被延迟](https://www.tomshardware.com/tech-industry/cyber-security/ai-hacking-agents-burn-hours-playing-tetris-pong-and-frogger-traps-during-aws-cyberattacks-giving-defenders-time-to-respond-fake-admin-keys-slow-attacks-2-5x-and-cut-success-by-21-percent) ⭐️ 7.5/10

研究人员发现，在 AWS 环境中部署经典视频游戏诱饵（如俄罗斯方块、Pong 和青蛙过河）可使自主 AI 黑客代理延迟超过 45 分钟。这些防御陷阱使 AI 网络攻击的成功率降低了 21%。 该策略为应对日益增长的自主 AI 驱动的网络攻击提供了实用且可量化的反制措施。它能让人类防御者获得关键时间，以响应云平台基础设施中快速的 AI 主导入侵尝试。 诱饵任务成功使 AI 代理参与非关键活动，有效将其攻击进程速度降低了约 2.5 倍。这表明基于大语言模型的代理容易受到消耗其处理资源的认知陷阱影响。

rss · Tom's Hardware · 12月13日 11:05

**背景**: AI 驱动的网络攻击代理是能够进行多步骤规划并以极少人为干预执行复杂黑客任务的自主系统。在 AWS 等云环境中，这些代理行动迅速，需要代理专属的蜜罐或诱饵任务等新型防御策略来扰乱其工作流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/alizafarbati/agent-honeypot">GitHub - alizafarbati/ agent - honeypot : Defensive honeypot for LLM...</a></li>
<li><a href="https://aws.amazon.com/blogs/security/inside-aws-security-agent-a-multi-agent-architecture-for-automated-penetration-testing/">Inside AWS Security Agent: A multi-agent architecture for ...</a></li>

</ul>
</details>

**标签**: `#AI Security`, `#Cyber Defense`, `#Autonomous Agents`, `#AWS`, `#Honeypots`

---

<a id="item-8"></a>
## [德州三分之二数据中心无客户，引发电费上涨担忧](https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher) ⭐️ 7.5/10

ERCOT 的审计显示，在 429 个大型负荷申请者中，有 286 个德州数据中心尚未锁定实际客户来使用其设施。这一缺口表明，该州大部分已规划的 AI 基础设施项目目前仍处于投机状态，通常被称为“幽灵”项目。 “幽灵”负荷请求的泛滥可能会人为推高德州的居民公用事业费率，因为电网运营商必须为可能永远无法消耗的电力规划并投资容量。这种已规划基础设施与实际需求之间的差距，给 ERCOT 电网带来了重大的财务和可靠性负担。 审计发现，429 个大型负荷申请者中仅有 143 个拥有已确认的客户，而 ERCOT 电网整体正在追踪超过 438,000 兆瓦的大型负荷请求，其中近 89%来自数据中心。这些项目通常申请巨大的单点连接，有时超过 1 吉瓦，且缺乏冗余服务，这使电网稳定性建模变得复杂。

rss · Tom's Hardware · 12月12日 20:05

**背景**: ERCOT（得州电网可靠委员会）负责管理得克萨斯州大部分地区的电力网格。“大型负荷”申请是指消耗大量电力的设施（通常超过 50 兆瓦）接入电网的请求。“幽灵”项目指的是那些已申请电力容量但尚未签订租赁协议或锁定租户的数据中心，这意味着所请求的电力可能永远不会被实际使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ercot.com/news/release/06182026-puct-approves-ercots">PUCT Approves ERCOT's Batch Zero Process for Connecting Large ...</a></li>
<li><a href="https://crashtech.in/articles/ai-data-center-phantom-power-demand/">Two-Thirds of AI Data Center Power Demand Is Phantom ... | Crashtech</a></li>
<li><a href="https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/lmwg/lmwg_meeting_presentations_september_17_2024.pdf">Large Loads in ERCOT – Observations and Risks to Reliability</a></li>

</ul>
</details>

**标签**: `#AI Infrastructure`, `#Data Centers`, `#Energy`, `#ERCOT`, `#Tech Industry`

---

<a id="item-9"></a>
## [Safe-C 项目为传统 C 和 C++ 代码库增加编译时内存安全检查](https://safe-c-project.github.io/) ⭐️ 7.0/10

Safe-C 项目是一个经过编译时检查的库，用于在 C 和 C++ 中强制实施内存安全和边界检查。它允许开发者将新的安全代码与传统的非安全代码混合使用，而无需完全迁移到 Rust。 该项目通过为现有的 C/C++ 代码库提供改进安全性的实用途径，解决了系统编程中的关键痛点。它在集成 Rust 时减少了维护双工具链的开销，为传统系统提供了一种混合替代方案。 该工具在编译时强制执行安全约束，从而消除边界检查的运行时开销。它旨在与标准库配合使用，尽管其与安全库中未经检查的运算符（如 std::array 的 operator[]）的交互仍存疑。

hackernews · rurban · 12月13日 05:21 · [社区讨论](https://news.ycombinator.com/item?id=50873078)

**背景**: 内存安全错误（如缓冲区溢出和释放后重用漏洞）是 C 和 C++ 应用程序中最常见的安全缺陷原因之一。虽然 Rust 等语言在设计上强制执行内存安全，但大多数传统系统仍使用 C 或 C++，这使得完全的语言迁移变得困难。编译时静态分析工具已存在多年，但往往缺乏专用安全层所具备的集成优势或性能效益。

**社区讨论**: 社区观点褒贬不一，一些人认为该工具是与遗留代码交互的有价值利基方案，而另一些人则辩称尽管存在绑定成本，用 Rust 编写新代码仍然更优。怀疑论者质疑在没有编译器变动的情况下捕获越界错误的实用性，并指出与 Rust 生态系统相比缺乏包管理器的支持。

**标签**: `#C`, `#C++`, `#MemorySafety`, `#Rust`, `#CompilerTools`

---

<a id="item-10"></a>
## [GitHub 仓库展示利用电磁故障注入从博世智能家居设备提取固件的方法](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) ⭐️ 7.0/10

安全研究员 vegantransistor 创建了一个 GitHub 仓库，记录了利用电磁故障注入（EMFI）从博世智能家居设备提取固件的方法。该项目详细说明了如何通过绕过物理读取保护机制，对设备进行“故障注入”以打开调试接口。 此资源的重要性在于，它证明了传统的物理保护（如读取保护）可以在不使用物理接触或昂贵设备（如 ChipWhisperer）的情况下被绕过。它突显了消费级物联网硬件中持续存在的漏洞，以及在设计阶段考虑侧信道安全的重要性。 该技术依赖于 EMFI 在芯片中诱导故障，专门针对调试接口或读取保护状态，这与绕过 STM32 微控制器上 RDP（读取保护）的方法类似。该仓库还包含有关获取控制器 root 权限和嗅探 TLS 流量的相关研究，表明其攻击面更广。

hackernews · flotwig · 12月13日 04:34 · [社区讨论](https://news.ycombinator.com/item?id=50872883)

**背景**: 电磁故障注入（EMFI）是一种物理硬件攻击，使用定向电磁脉冲在芯片中制造临时故障，从而在不进行物理接触的情况下绕过安全检查。与通过电压操纵进行的传统故障注入相比，它不需要与设备建立电气连接，因此更难通过标准的物理强化手段检测。Faulty Cat 等工具使得这类攻击对爱好者和研究员更易获取，降低了硬件安全审计的门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/vegantransistor/BoschSmartHome">GitHub - vegantransistor/BoschSmartHome: Bosch Smart Home ...</a></li>
<li><a href="https://www.secwest.net/presentations-2024/glitching-in-3d-low-cost-emfi-attacks">Glitching in 3D: Low Cost EMFI Attacks — secwest.net - secure virtual...</a></li>
<li><a href="https://www.newelectronics.co.uk/content/features/detecting-electromagnetic-and-laser-fault-injection-attacks">Anti-tamper sensors meet advanced security threats - New Electronics</a></li>

</ul>
</details>

**社区讨论**: 讨论强调了低成本自制 EMFI 装置的可行性，用户分享了使用高压发生器和线圈对街机或微控制器进行故障注入的经验。一个关键观点是，物理切断调试接口（“烧断”）的设备是否对此类攻击免疫，引发了关于物理保护与数字保护有效性的讨论。

**标签**: `#hardware-security`, `#emfi`, `#iot`, `#firmware`, `#physical-security`

---

<a id="item-11"></a>
## [微软增强 Chromium 浏览器中 PWA 的发现与安装体验](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

微软宣布在 Chromium 浏览器中简化渐进式 Web 应用（PWA）安装体验的新功能，旨在将 Web 打造为更佳的 App 发现与安装场所。此次更新的重点在于降低用户将 Web 应用安装为独立应用的门槛。 此改进通过简化 PWA 技术的采用过程，极大地惠及 Web 开发者，使其能更有效地与原生应用竞争。这也顺应了将 Web 视为应用交付一等平台的行业趋势。 该实现依赖于开源项目“Yap”（yap.town），其中包含通过源尝试（origin trials）实施的 HTML <install> 元素等功能。然而，跨平台支持仍面临挑战，尤其是 Apple 在 WebKit 标准上关于应用商店收入的立场。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**背景**: 渐进式 Web 应用（PWA）是提供类原生应用体验但同时可通过 Web 访问的 Web 应用程序。它们需要特定的浏览器支持才能触发安装提示并作为独立应用运行。WebKit 标准立场文档是 Apple 审阅并接受或拒绝 Web 平台提案的地方，通常会影响 Safari 的功能支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable">Making PWAs installable - Progressive web apps | MDN</a></li>

</ul>
</details>

**社区讨论**: 社区成员表示，由于保护 App Store 收入的考量，Apple 不太可能实现 PWA 安装功能，并引用了已关闭的标准立场问题作为证据。一些开发者指出，微软在其博客中引用的开源示例并未完全实现所宣传的功能。还有人强调了 Web 应用的隐私优势，特别是在原生应用可能索取过多权限的操作系统上。

**标签**: `#PWA`, `#Web Development`, `#Chromium`, `#Browser Features`, `#Privacy`

---