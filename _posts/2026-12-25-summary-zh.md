---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 70 条内容中筛选出 20 条重要资讯。

---

1. [Anacron 近期在 Ubuntu 和 Kali Linux 软件包中被发现后门](#item-1) ⭐️ 9.0/10
2. [研究人员揭示利用 TLS 漏洞的零点击 AirDrop 漏洞链](#item-2) ⭐️ 9.0/10
3. [三星与 SK 海力士在 IEDM 展示先进 DRAM 架构](#item-3) ⭐️ 8.5/10
4. [开源 NoModem 将廉价 ESP32-S3 Wi-Fi 芯片改造为 4G LTE 无线电](#item-4) ⭐️ 8.5/10
5. [完好的英伟达服务器以虚假火灾声明走私至中国](#item-5) ⭐️ 8.5/10
6. [荷兰法院下令 Meta 停止销售智能眼镜](#item-6) ⭐️ 8.0/10
7. [TrendForce 预测三星将于 2027 年夺回 HBM 营收领先地位](#item-7) ⭐️ 8.0/10
8. [Europe's Largest Supercomputer Goes Down Again, Bringing 2026 Downtime to Roughly Six Weeks](#item-8) ⭐️ 7.5/10
9. [China Imports Record $31.5 Billion Worth of Chipmaking Tools](#item-9) ⭐️ 7.5/10
10. [GCC 补丁将旧版 AMD Bulldozer 处理器性能提升高达 6.5 倍](#item-10) ⭐️ 7.5/10
11. [美限制芯片出口致二手 Nvidia 服务器市场过剩](#item-11) ⭐️ 7.5/10
12. [AI 与汽车企业签署长达 7 年的内存芯片供应协议](#item-12) ⭐️ 7.5/10
13. [微软向 Windows 11 推出原生 NVMe 驱动](#item-13) ⭐️ 7.5/10
14. [中国芯片设备进口额创 315 亿美元历史新高](#item-14) ⭐️ 7.5/10
15. [AI 辅助的 GCC 补丁为旧款 AMD Piledriver 和 Excavator 处理器带来高达 6.5 倍性能提升](#item-15) ⭐️ 7.5/10
16. [Epoch AI 测量开源模型在消费级硬件上落后前沿 11.2 个月](#item-16) ⭐️ 7.5/10
17. [Entergy 起诉 14 名土地所有者以支持 Meta 的 Hyperion 数据中心](#item-17) ⭐️ 7.5/10
18. [Roc 的无副作用（Sans-IO）设计哲学及其对 WASM 编译的影响](#item-18) ⭐️ 7.0/10
19. [Dell'Oro 预测 MRSS 将在 6G 中发挥类似 5G 中 C 波段的关键作用](#item-19) ⭐️ 7.0/10
20. [EPC 启动面向 AI 数据中心的 100V eGaN FET 量产](#item-20) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Anacron 近期在 Ubuntu 和 Kali Linux 软件包中被发现后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

在 anacron 上游软件包（2.3-46 至 2.3-53 版本）中发现了后门，该后门会从 /tmp 目录读取并执行恶意负载。此漏洞影响了 Ubuntu 26.10 和 Kali Linux 的近期发行版。 由于 anacron 是许多 Linux 桌面和笔记本系统中默认安装的关键系统守护进程，供应链后门对受影响发行版用户构成了未经授权执行的高风险。此事件凸显了开源软件包维护的脆弱性，未经充分审查的大型变更可能会向稳定软件中引入恶意代码。 受影响版本为 2.3-46 至 2.3-53，这意味着使用 Debian 稳定版（trixie，该版本为 2.3-43）的用户不受影响，除非他们使用 testing 或 sid。攻击者需要具备向 /tmp 写入文件的能力，且 anacron 可能会通过添加邮件头修改负载文件，从而增加检测的复杂性。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: Anacron 是一种周期性命令调度器，类似于 cron，但专为并非一直开机的系统设计，它根据经过的天数而非确切时间来决定任务运行。它通常安装在笔记本电脑和台式机上，以便在机器短暂可用时处理维护任务。供应链攻击通过在构建或合并过程中注入恶意代码，利用对软件包仓库的信任来实施攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anacron">anacron - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区成员讨论了此次攻击的不寻常之处，指出 anacron 主要适用于桌面环境，攻击者可能针对特定系统。一些用户对为何向稳定软件包合并大型且缺乏实际价值的变更表示担忧，另一些人则分享了在 /tmp 文件中识别后门的技术检测方法。

**标签**: `#security`, `#supply-chain`, `#linux`, `#vulnerability`, `#anacron`

---

<a id="item-2"></a>
## [研究人员揭示利用 TLS 漏洞的零点击 AirDrop 漏洞链](https://calif.io/research/airdrop) ⭐️ 9.0/10

研究人员发现了一条针对苹果 AirDrop 服务的零点击严重漏洞链，该链始于一个传输层安全漏洞，允许未授权的文件传输。这条链将 TLS 缺陷与 PDF 利用技术相结合，在 iOS 设备上实现潜在的远程代码执行和沙盒逃逸。 这具有极高的重要性，因为它表明攻击者可以远程入侵广泛使用的 iOS 服务，且无需任何用户交互。这种潜在的远程代码执行能力对数百万苹果用户的设备安全和数据隐私构成了严重威胁。 该漏洞链极度关键，因为零点击 TLS 漏洞与 PDF 漏洞相结合，可以实现远程代码执行和沙盒逃逸。报告指出，研究人员还掌握了三个额外的严重 iOS 漏洞，其中包含一个沙盒逃逸，且锁定模式只能提供部分缓解。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**背景**: 零点击漏洞是一种高度先进的安全缺陷，允许攻击者在没有任何用户交互（如点击链接或打开附件）的情况下控制设备。传输层安全协议是用于在计算机网络中提供加密安全通信的密码学协议，在这种情况下，它用于保护 AirDrop 文件传输过程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://projectzero.google/2020/12/an-ios-zero-click-radio-proximity.html">An iOS zero- click radio proximity exploit odyssey - Project Zero</a></li>
<li><a href="https://en.wikipedia.org/wiki/Transport_Layer_Security">Transport Layer Security - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区讨论重点指出了 iOS PDF 阅读器作为漏洞频发目标的脆弱性，以及 AirDrop 与 PDF 缺陷结合所带来的致命性。部分用户质疑研究人员将包括沙盒逃逸在内的三个严重漏洞据为己有，等待国家级机构获取的做法。

**标签**: `#security`, `#iOS`, `#vulnerability`, `#research`, `#0-click-exploit`

---

<a id="item-3"></a>
## [三星与 SK 海力士在 IEDM 展示先进 DRAM 架构](https://www.tomshardware.com/pc-components/dram/samsung-and-sk-hynix-show-two-routes-beyond-todays-dram-limitations-at-iedm-2026-16-stacked-cells-from-one-a-capacitor-less-cell-from-the-other) ⭐️ 8.5/10

三星和 SK 海力士在 IEDM 2026 上展示了突破当前 DRAM 限制的两条不同路径。三星专注于将 DRAM 单元堆叠 16 层，而 SK 海力士正在开发无电容存储单元。 这些方法应对了威胁内存密度增长的物理缩放极限。它们可能定义下一代高带宽和高容量内存解决方案，影响整个行业。 不同的策略凸显了内存设计中截然不同的工程理念。三星的 3D 堆叠旨在最大化容量，而 SK 海力士的无电容方法旨在简化单元结构以实现未来的可扩展性。

rss · Tom's Hardware · 12月24日 14:20

**背景**: 动态随机存取存储器（DRAM）通过单个晶体管单元内的电容存储数据。随着技术节点缩小，保持电荷保留和密度变得越来越困难，促使制造商探索垂直堆叠和替代单元架构，以持续提升性能。

**标签**: `#DRAM`, `#Memory Technology`, `#Hardware`, `#Samsung`, `#SK hynix`

---

<a id="item-4"></a>
## [开源 NoModem 将廉价 ESP32-S3 Wi-Fi 芯片改造为 4G LTE 无线电](https://www.tomshardware.com/raspberry-pi/open-source-nomodem-turns-an-usd8-wi-fi-radio-into-a-4g-lte-radio-no-modem-or-sim-card-needed-passes-24-of-24-lab-tests) ⭐️ 8.5/10

开源项目 NoModem 利用软件无线电技术和 SoftSIM 文件，成功将 ESP32-S3 微控制器的 Wi-Fi 射频模块改造成了 4G LTE 无线电。在其初步测试中，该系统成功连接 4G 网络 24 次，即 24 次全部成功。 这一突破表明，低成本的消费级 Wi-Fi 组件可以在没有专用硬件调制解调器或物理 SIM 卡的情况下，被转化为可用的蜂窝无线电。这对嵌入式系统和网络研究具有重大意义，凸显了软件无线电在弥合硬件差距方面的强大能力。 整个实现在 5 美元的控制器上完全通过软件完成，消除了对基带处理器和物理 SIM/eSIM 的需求。然而，开发者明确警告，在受控实验室环境之外向有许可证的蜂窝频谱发射信号是非法的。

rss · Tom's Hardware · 12月24日 11:30

**背景**: ESP32-S3 是一款非常流行且低成本微控制器，主要以其集成的 Wi-Fi 和蓝牙功能而闻名。传统上，连接 4G LTE 网络需要专用的蜂窝调制解调器硬件和用于网络身份验证的物理 SIM 卡。软件无线电是一种将硬件无线电功能在软件中实现的方法，从而允许更灵活地处理信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://onomondo.com/blog/software-sim-softsim/">What is SoftSIM ? The 100% software SIM for IoT - Onomondo</a></li>

</ul>
</details>

**标签**: `#Software-Defined Radio`, `#4G LTE`, `#Embedded Systems`, `#Open Source`, `#ESP32`

---

<a id="item-5"></a>
## [完好的英伟达服务器以虚假火灾声明走私至中国](https://www.tomshardware.com/tech-industry/data-centers/nvidia-servers-that-were-destroyed-in-a-fire-reportedly-turn-up-in-china-in-great-condition-smugglers-may-have-found-a-way-to-bypass-export-controls) ⭐️ 8.5/10

据称，走私犯通过将完好的英伟达 AI 服务器申报为“火灾中损毁”来绕过出口管制，将其运往中国。据报道，这些服务器被查获时状态良好，与官方关于价值减损的声明相矛盾。 这种新型走私手法暴露了出口管制执行中的重大漏洞，威胁国家安全并影响 AI 芯片供应链。它表明，精明的违规者正在不断演变策略，以规避针对高价值 AI 硬件的禁令。 该漏洞涉及对两用物品海关申报单证的操纵，其中被申报为受损或废品的物品受到的限制较少。尽管高端 AI 硬件的出口已被禁止，但这一方法使其得以重新进入中国市场。

rss · Tom's Hardware · 12月24日 11:00

**背景**: 美国出口管制限制向中国出售先进 AI 芯片（如英伟达的 Blackwell 和 Hopper 系列），以防止军用级 AI 能力的扩散。两用物品通常面临复杂的监管框架，其价值和状况决定许可要求。近期一项研究发现，中国六大领先 AI 模型均在英伟达被禁芯片上进行了训练，表明芯片短缺仍是关键问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/02/how-china-smuggles-in-banned-ai-chips-nvidia-us-export-controls">Smuggling, leasing and stockpiling: how China sneaks in banned AI ...</a></li>
<li><a href="https://www.cfr.org/articles/chinas-ai-chip-deficit-why-huawei-cant-catch-nvidia-and-us-export-controls-should-remain">China ’s AI Chip Deficit: Why Huawei Can’t Catch Nvidia and...</a></li>

</ul>
</details>

**标签**: `#export controls`, `#Nvidia`, `#AI hardware`, `#supply chain`, `#smuggling`

---

<a id="item-6"></a>
## [荷兰法院下令 Meta 停止销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

荷兰法院已下达紧急禁令，要求 Meta 立即停止在荷兰销售其智能眼镜。该裁决源于投诉，认为此类设备使公众在不合理的识别记录设备方面承受了过重的负担。 这一法律胜利确立了一个新的监管先例，即可穿戴相机不得伪装成普通配件，这可能影响 AR 硬件在全球的推广。它表明欧盟市场的隐私法可能会限制难以察觉的录制设备的销售。 该裁决特别引用了旁观者所承受的社会负担，他们现在必须主动检查 LED 指示灯，以判断某人戴的是普通眼镜还是 Meta 眼镜。此禁令是在“kort geding”程序（一种荷兰紧急法律救济程序）期间发出的。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: 在荷兰，“kort geding”是一种加速的民事程序，允许法院在紧急情况下提供即时的临时救济。Meta 的智能眼镜集成了摄像头和 AI 助手，引发了关于其是否构成伪装的监视设备或类似智能手机的标准录制设备的辩论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.maak-law.com/law-of-obligations-netherlands/dutch-legal-terms-glossary/kort-geding/">Kort geding (summary proceedings) under Dutch law</a></li>

</ul>
</details>

**社区讨论**: 评论者辩论该裁决是否仅针对伪装设备，并指出在荷兰法律下，藏在衣服里的隐蔽摄像头已经是犯罪行为。有人认为，与公共场所的普通相机相比，禁止此类眼镜设定了不一致的标准，而另一些人则指出，这些眼镜的特定设计独特地模糊了时尚与监视之间的界限。

**标签**: `#meta-smart-glasses`, `#privacy-laws`, `#ai-ethics`, `#legal-ruling`, `#wearable-tech`

---

<a id="item-7"></a>
## [TrendForce 预测三星将于 2027 年夺回 HBM 营收领先地位](https://www.dramexchange.com/WeeklyResearch/Post/2/12935.html) ⭐️ 8.0/10

TrendForce 的研究显示，三星预计将于 2027 年超越 SK 海力士，成为 HBM 市场收入领先的供应商。这一变化源于各大厂商扩大产能以及加速产品代际转换。 这一进展标志着 AI 硬件供应链竞争格局的重大转变，突显了内存制造商为应对激增的 AI 需求而在扩大生产规模和升级技术方面所面临的巨大压力。 该报告指出，三大 DRAM 供应商正在积极扩大 HBM 产能，并强调了加速产品代际转换在决定未来营收市场份额方面的关键作用。

rss · DRAMeXchange (TrendForce) · 12月24日 16:37

**背景**: 高带宽内存（HBM）是一种用于 3D 堆叠内存的计算机内存接口，是现代 AI 加速器和高性能计算的关键组件。TrendForce 是知名的市场研究机构，经常发布关于内存和半导体行业的报告与预测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/High_Bandwidth_Memory">High Bandwidth Memory - Wikipedia</a></li>

</ul>
</details>

**标签**: `#HBM`, `#Semiconductors`, `#Memory Industry`, `#AI Hardware`, `#TrendForce`

---

<a id="item-8"></a>
## [Europe's Largest Supercomputer Goes Down Again, Bringing 2026 Downtime to Roughly Six Weeks](https://www.techpowerup.com/356106/europes-largest-supercomputer-goes-down-again-bringing-2026-downtime-to-roughly-six-weeks) ⭐️ 7.5/10

Europe's largest exascale supercomputer, JUPITER, has gone offline again due to a necessary software update, extending its cumulative 2026 downtime to approximately six weeks.

rss · TechPowerUp News · 12月24日 17:32

**标签**: `#HPC`, `#Supercomputing`, `#Infrastructure`, `#JUPITER`, `#System Reliability`

---

<a id="item-9"></a>
## [China Imports Record $31.5 Billion Worth of Chipmaking Tools](https://www.techpowerup.com/356105/china-imports-record-usd-31-5-billion-worth-of-chipmaking-tools) ⭐️ 7.5/10

China set a new record for chipmaking tool imports in the first 11 months of the year, totaling $31.5 billion, with growth slowing to 3.3% year-over-year but maintaining a high absolute level of spending.

rss · TechPowerUp News · 12月24日 16:53

**标签**: `#semiconductor`, `#geopolitics`, `#China`, `#tech industry`, `#supply chain`

---

<a id="item-10"></a>
## [GCC 补丁将旧版 AMD Bulldozer 处理器性能提升高达 6.5 倍](https://www.techpowerup.com/356103/amds-bulldozer-era-cpus-get-gcc-optimizations-delivering-up-to-6-5x-gains) ⭐️ 7.5/10

新的 GCC 编译器补丁借助 AI 工具优化了 AMD 的旧版 Bulldozer 和 Piledriver CPU。这些更新在特定工作负载中带来了高达 6.5 倍的性能提升。 这通过为仍依赖这些处理器的用户提供免费的性能提升，延长了十年以上旧硬件的使用寿命。它还凸显了持续进行编译器优化的重要价值，以及 AI 在旧系统维护中日益突出的作用。 Piledriver 架构在掩码存储循环中实现了 6.5 倍的提升，而 Bulldozer 在向量化方面取得了 2.2 倍的改进。在测试的工作负载中，观察到几何平均值约有 10% 的提升。

rss · TechPowerUp News · 12月24日 15:22

**背景**: AMD 的 Bulldozer 和 Piledriver 微架构发布于 2011 年至 2012 年间，早于现代 CPU 设计。GCC 编译器是 Linux 生态中广泛使用的工具链，它将源代码转换为机器指令，这意味着更新可以自动提高编译软件的速度，而无需更改用户代码。

**标签**: `#Compiler Optimization`, `#AMD`, `#Legacy Hardware`, `#GCC`, `#Performance`

---

<a id="item-11"></a>
## [美限制芯片出口致二手 Nvidia 服务器市场过剩](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 7.5/10

美国政府针对 AI 芯片出口的新限制导致二手市场上 Nvidia 芯片的供应量激增。此前向中国企业出口服务器的经销商和经纪人因买家数量骤降，现在面临严重的市场过剩问题。 这一市场动荡表明地缘政治政策正推动全球 AI 硬件供应链发生显著转变。它直接影响二级市场参与者的盈利能力，并凸显了依赖跨境 AI 硬件销售的技术公司所面临的脆弱性。 该限制专门针对向中国实体出口 AI 芯片，造成了局部供应冲击。直接后果是，依赖这些特定渠道的经销商现在持有过剩库存，却缺乏相应的市场需求。

rss · Tom's Hardware · 12月24日 21:30

**背景**: 美国政府已实施持续的出口管制，以限制向特定竞争对手转让先进 AI 半导体。Nvidia 是用于大规模 AI 训练和推理的高性能 GPU 的主要提供商。当出口限制收紧时，二级市场上对这类芯片的需求可能会骤降，从而改变硬件经销商和经纪人的财务动态。

**标签**: `#Nvidia`, `#AI Hardware`, `#Export Controls`, `#Supply Chain`, `#Geopolitics`

---

<a id="item-12"></a>
## [AI 与汽车企业签署长达 7 年的内存芯片供应协议](https://www.tomshardware.com/tech-industry/semiconductors/ai-tech-companies-now-seek-up-to-7-year-long-term-memory-supply-agreements-report-says-customers-from-mobile-automotive-industries-also-locking-down-multi-year-contracts-to-secure-memory-chips) ⭐️ 7.5/10

AI 科技公司现在寻求长达七年的长期内存供应协议，以确保数据中心项目的芯片资源。来自移动和汽车行业的客户也在锁定多年期合同，以规避供应链风险。 这一转变表明了由持续的 AI 需求驱动的半导体供应链结构变化，影响市场稳定性和投资趋势。这有助于公司避免因内存芯片短缺而导致的基础设施建设成本延误。 这些协议涵盖多年期，部分长达七年，超出了标准的短期商业合同。这些交易主要由防止 AI 数据中心、移动设备和汽车平台停产的需求驱动。

rss · Tom's Hardware · 12月24日 21:00

**背景**: 内存芯片是高性能计算和 AI 工作负载的关键组件，但其生产复杂且供应受限。传统的芯片采购通常依赖较短期的合同，容易受到突发供应中断或价格波动的影响。

**标签**: `#semiconductors`, `#AI infrastructure`, `#supply chain`, `#hardware`, `#tech industry`

---

<a id="item-13"></a>
## [微软向 Windows 11 推出原生 NVMe 驱动](https://www.tomshardware.com/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders) ⭐️ 7.5/10

微软正在通过 Windows Insiders 向 Windows 11 推送原生 NVMe 驱动程序。早期测试表明，该更新能显著提升固态硬盘的性能并降低 CPU 使用率。 此更新意义重大，因为它消除了将 NVMe 命令转换为 SCSI 的长期额外开销，从而直接提升了系统效率。通过优化消费级系统中的硬件利用率，它为技术从业者和电脑用户带来了益处。 该驱动程序随同针对伪 SLC 固态硬盘的改进一并推送，旨在针对特定的硬件配置。目前，该驱动程序仅向已加入 Windows Insiders 计划的用户提供。

rss · Tom's Hardware · 12月24日 16:43

**背景**: 在十多年里，微软一直依赖将高速 NVMe 命令转换为旧的 SCSI 协议，由此产生了处理延迟。通过实现原生驱动程序，Windows 现在可以直接与 NVMe 存储设备进行通信。这一转变使 Windows 11 与已采用此原生支持的 Windows Server 保持一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techpowerup.com/356102/windows-11-could-get-native-nvme-support-in-early-2027">Windows 11 Could Get Native NVMe Support in Early... | TechPowerUp</a></li>
<li><a href="https://tech.yahoo.com/computing/articles/ultra-fast-nvme-ssd-secretly-163017375.html">Your ultra-fast NVMe SSD is secretly running on 40-year-old tech</a></li>

</ul>
</details>

**标签**: `#Windows 11`, `#NVMe`, `#SSD Performance`, `#Driver Update`, `#System Optimization`

---

<a id="item-14"></a>
## [中国芯片设备进口额创 315 亿美元历史新高](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 7.5/10

中国记录下了创纪录的 315 亿美元芯片制造设备进口额，且尽管出口管制不断收紧，这一趋势仍在持续。这一巨额支出表明，中国正积极囤积制造设备以支持其国内半导体产业。 这一创纪录的数字表明，供应链限制措施可能并未实现限制中国获取先进技术的既定目标。这凸显了全球市场格局的转变，在 ASML 供应紧张的约束下，美国供应商可能会转向东南亚市场以寻求替代的光刻机采购途径。 由于 ASML 的严格供应限制阻碍了在别处购买光刻设备的可能性，美国供应商正在积极调整其战略，转向东南亚市场。创纪录的进口量表明，在进一步禁令生效前，市场上对仍能合法入境的设备需求强劲。

rss · Tom's Hardware · 12月24日 14:30

**背景**: 晶圆制造设备包括光刻机、蚀刻机和薄膜沉积设备等用于制造半导体的关键机器。ASML 是先进光刻机的领先供应商，这些设备对于生产前沿芯片至关重要。出口管制是政府为限制敏感技术和设备向竞争国家转移而制定的政策，这正在塑造当前的全球芯片供应链格局。

**标签**: `#semiconductors`, `#supply-chain`, `#geopolitics`, `#hardware`

---

<a id="item-15"></a>
## [AI 辅助的 GCC 补丁为旧款 AMD Piledriver 和 Excavator 处理器带来高达 6.5 倍性能提升](https://www.tomshardware.com/pc-components/cpus/amds-decade-old-piledriver-and-excavator-cpus-get-up-to-6-5x-performance-boosts-after-ai-uncovers-code-compiler-optimizations-pending-ai-assisted-gcc-patches-fix-four-missed-optimizations) ⭐️ 7.5/10

开发者 Laurent Wandrebeck 分享了由 AI 辅助生成的 GCC 编译器补丁，以修复 AMD 旧款 Piledriver 和 Excavator 处理器上的四个漏检优化问题。这些待提交的补丁可为这些拥有超过十年历史的硬件带来最高达 6.5 倍的性能提升。 这一进展证明了 LLM 在底层系统工程方面的巨大潜力，能够识别并修复隐藏了十余年的微妙编译器缺陷。它为以往被认为已经停滞或不再受编译器工具链优化的旧系统带来了立竿见影且具实质意义的性能提升。 这些补丁专门针对 GCC 中的 bdver2 和 bdver4 目标架构，提升了指令向量化及其他执行方法。例如，AMD 于 2011 年推出的初代 Bulldozer 微架构在类似的向量化技术下也获得了最高 2.2 倍的性能提升。

rss · Tom's Hardware · 12月24日 13:50

**背景**: AMD 的 Bulldozer、Piledriver 和 Excavator 是于 2011 年至 2015 年间为桌面和嵌入式市场开发的 x86-64 CPU 微架构。GCC 编译器过去依赖于预定义的目标架构，当新的微架构引入特定的指令集更改时，除非通过手动进行特定的工程化开发，编译器往往会错失自动生成最优代码的机会。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/AMD-Bulldozer-AI-GCC-Patches">AI Assistant Helps Uncover New GCC Compiler Optimizations For...</a></li>
<li><a href="https://www.techpowerup.com/356103/amds-bulldozer-era-cpus-get-gcc-optimizations-delivering-up-to-6-5x-gains">AMD's "Bulldozer"-Era CPUs Get GCC Optimizations ... | TechPowerUp</a></li>
<li><a href="https://en.wikipedia.org/wiki/Excavator_(microarchitecture)">Excavator ( microarchitecture ) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Compiler Optimization`, `#AI-Assisted Development`, `#GCC`, `#AMD CPUs`, `#Performance Engineering`

---

<a id="item-16"></a>
## [Epoch AI 测量开源模型在消费级硬件上落后前沿 11.2 个月](https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts) ⭐️ 7.5/10

Epoch AI found that open-weight models that fit on a 48GB MacBook Pro took an average of 11.2 months to match frontier AI capabilities, with the gap increasing over time. This finding helps researchers and developers evaluate the feasibility of local inference for high-performance tasks on affordable consumer hardware rather than large data centers. Open models lag frontier systems the least on coding and science tasks but remain more than two years behind on factual knowledge.

rss · Tom's Hardware · 12月24日 13:00

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/laptop-open-models-eci-gap">Laptop-sized open models match frontier 11 months later | Epoch AI</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts">Frontier AI capabilities reach 48GB laptops in... | Tom's Hardware</a></li>

</ul>
</details>

**标签**: `#local-ai`, `#open-models`, `#ai-capability-gap`, `#hardware-constraints`, `#edge-computing`

---

<a id="item-17"></a>
## [Entergy 起诉 14 名土地所有者以支持 Meta 的 Hyperion 数据中心](https://www.tomshardware.com/tech-industry/data-centers/utility-sues-14-landowners-to-power-metas-usd50-billion-hyperion-ai-data-center-entergy-initially-offered-farmers-less-than-usd2-000-for-power-lines) ⭐️ 7.5/10

Entergy 对在路易斯安那州林肯 Parish 的 14 名土地所有者提起诉讼，以获得一条高压输电线路的通行权。这条基础设施对于为 Meta 在路易斯安那州北部投资 500 亿美元的 Hyperion AI 数据中心供电至关重要。 这场法律纠纷凸显了大规模 AI 基础设施快速扩张带来的重大后勤挑战和与农村社区的冲突。它揭示了公用事业公司希望为先进数据中心供电与当地土地所有者抵制高压线路建设之间的矛盾。 据报道，Entergy 向部分农民提供的输电线路补偿金额不足 2,000 美元，导致该公司采取了直接起诉土地所有者的激进法律手段。Hyperion 项目的预计成本为 500 亿美元，初期将依赖现场燃气，长期则通过核电站购电协议支持。

rss · Tom's Hardware · 12月24日 12:00

**背景**: Meta 的 Hyperion 数据中心是正在路易斯安那州 Richland Parish 建设的一个主要 AI 设施，旨在托管数千个 H100 等效芯片。在美国，国家征收权允许公用事业公司为公共用途获取私人财产，但要求给予公平补偿。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datacenterindex.ai/projects/meta-hyperion">Meta Hyperion : 5 GW AI Data Center (2026)</a></li>

</ul>
</details>

**标签**: `#AI Infrastructure`, `#Meta`, `#Data Centers`, `#Legal Dispute`, `#Energy Grid`

---

<a id="item-18"></a>
## [Roc 的无副作用（Sans-IO）设计哲学及其对 WASM 编译的影响](https://arjunbajaj.com/roc-is-sans-io/) ⭐️ 7.0/10

本文深入探讨了 Roc 语言“无副作用”（sans-io）的设计哲学，该设计将应用程序逻辑与副作用和 I/O 操作严格分离。这一架构选择意味着诸如 WebAssembly (WASM) 之类的编译目标需要平台垫片（shims）来桥接宿主环境的 I/O API。 这种设计通过确保核心业务逻辑保持纯函数和确定性，增强了 Roc 语言的可移植性和可测试性。它符合更广泛的函数式编程趋势，即通过分离关注点来管理现代分布式系统中的复杂性。 在 WASM 编译背景下，Roc 模块必须通过平台垫片与宿主函数交互，从而阻止对 I/O 的直接访问，并将工作限制在模块的作用域内。此外，这种纯函数设计意味着通过重置到最后已知良好状态来重启失败的程序时，仅重置 Roc 逻辑，而不包括宿主已执行的外部 I/O 副作用。

hackernews · arjunbajaj · 12月24日 20:40 · [社区讨论](https://news.ycombinator.com/item?id=51042528)

**背景**: 无副作用 I/O（Sans-IO）是函数式编程中的一种模式，它将程序的纯核心层与处理 I/O 的命令式外层隔离开来。这使得纯逻辑更容易被推理、测试和移植到不同的目标环境。WebAssembly (WASM) 是一种针对虚拟机的二进制指令格式，用于实现应用在网络和非网络环境中的可移植且高性能的执行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=24879763">Admitting That Functional Programming Can Be... | Hacker News</a></li>
<li><a href="https://egghead.io/lessons/javascript-identify-side-effects-by-comparing-pure-and-impure-javascript-functions-342b2167">Identify Side Effects by Comparing Pure and Impure... | egghead.io</a></li>

</ul>
</details>

**社区讨论**: 评论者认为 Roc 的 WASM 实现方法因其对平台垫片（shims）的依赖而显得非常规，并指出重启程序仅会重置 Roc 端，而不会撤销此前由宿主执行的 I/O。将匿名 lambda 赋值给变量的语法被认为在通用语言设计中不太常见，但部分用户表示并不反感。

**标签**: `#Roc`, `#Programming Languages`, `#Functional Programming`, `#Architecture`, `#WASM`

---

<a id="item-19"></a>
## [Dell'Oro 预测 MRSS 将在 6G 中发挥类似 5G 中 C 波段的关键作用](https://www.electronicsweekly.com/news/business/the-role-of-mrss-in-6g-2026-12/) ⭐️ 7.0/10

Dell'Oro 集团指出，6.4–8.4 GHz 频段的多无线电频谱共享（MRSS）预计将成为 6G 网络的关键组成部分，发挥类似于 C 波段在 5G 时代的基础作用。 这一战略展望凸显了中频段频谱分配对下一代移动网络的重要性，将直接影响电信运营商的基础设施投资和容量规划。 6.4–8.4 GHz 范围被确定为 MRSS 的关键频谱，填补了当前 6 GHz 以下 5G 部署与更高频率的 6G 毫米波应用之间的空白。

rss · Electronics Weekly · 12月24日 06:10

**背景**: 在 5G 中，C 波段（3.7–4.2 GHz）通常被认为是平衡覆盖范围和容量的“最佳区间”，推动了全球大规模部署。多无线电频谱共享（MRSS）是指允许多种无线电技术或频段共存并高效共享资源的理念。随着网络向 6G 过渡，监管机构和行业组织正在评估哪些频段能在穿透力和高速数据传输之间提供最佳平衡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.delloro.com/news/6g-ran-to-approach-30-b-by-2033/">6 G RAN to Approach $30 B by 2033, According to... - Dell ' Oro Group</a></li>

</ul>
</details>

**标签**: `#6G`, `#Telecommunications`, `#Spectrum Management`, `#Industry Trends`, `#Dell'Oro Group`

---

<a id="item-20"></a>
## [EPC 启动面向 AI 数据中心的 100V eGaN FET 量产](https://www.electronicsweekly.com/news/business/epc-in-mass-production-for-versatile-egan-fet-for-power-conversion-applications-2026-12/) ⭐️ 7.0/10

Efficient Power Conversion (EPC) 已启动 EPC2375 的量产，这是一款专为处理高电流电源转换需求而设计的 100V eGaN FET。 该器件有助于提高 AI 数据中心的功率密度和效率，从而满足现代计算基础设施带来的巨大能源需求。 EPC2375 采用了创新的 3 焊盘封装以降低电阻，并且其连续漏极电流最高可达 204 A。

rss · Electronics Weekly · 12月24日 06:09

**背景**: 增强型氮化镓 (eGaN) FET 是一种先进的功率半导体器件，与传统硅 MOSFET 相比，它能够进行更快的开关并降低功率损耗。该技术涉及在硅衬底上生长一层薄薄的氮化镓，从而降低器件的整体成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epc-co.com/epc/products/gan-fets-and-ics/epc2375">EPC 2375 : 100 V, 134 A, 0.8 mΩ GaN Power Transistor | Ultra-Low Qg...</a></li>
<li><a href="https://eepower.com/technical-articles/100-v-gan-transistor-for-artificial-intelligence-industrial-and-motor-drive-applications/">100 V GaN Transistor for AI, Industrial, and Motor-Drive Applications ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Gallium_nitride">Gallium nitride - Wikipedia</a></li>

</ul>
</details>

**标签**: `#GaN`, `#Power Electronics`, `#AI Data Centers`, `#Semiconductors`, `#Mass Production`

---