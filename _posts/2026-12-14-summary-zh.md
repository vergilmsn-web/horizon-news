---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 61 条内容中筛选出 10 条重要资讯。

---

1. [Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show](#item-1) ⭐️ 9.5/10
2. [Deleted GitHub bug report posts suggest Baidu trained AI models on 6,144 banned Nvidia B300 GPUs](#item-2) ⭐️ 9.5/10
3. [美国对背面供电 EDA 工具实施出口管制](#item-3) ⭐️ 8.5/10
4. [开源工具 VRAMShare 支持 Nvidia 和 AMD GPU 直接共享显存](#item-4) ⭐️ 8.5/10
5. [Gravity Linux M4 Mac 移植版支持 Vulkan 1.4](#item-5) ⭐️ 8.0/10
6. [社区成功将原生 macOS 移植到 OnePlus Pad 2 Pro ARM 平板](#item-6) ⭐️ 8.0/10
7. [Volkswagen to Design In-house Chips to Bolster AI, SDV Platforms](#item-7) ⭐️ 8.0/10
8. [Micron sampling auto LPDDR6](#item-8) ⭐️ 8.0/10
9. [Co-founder of China's leading chipmaker says the country is now five or six years behind TSMC](#item-9) ⭐️ 7.5/10
10. [Google Fi adds Verizon as a second 5G network](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show](https://www.tomshardware.com/pc-components/dram/huawei-to-detail-new-64-channel-4-096-bit-custom-hbm-at-trade-show-5-layer-hybrid-bonded-design-doubles-hbm4-width-to-bypass-chinas-process-limits) ⭐️ 9.5/10

Huawei is scheduled to present a custom HBM4 design at ISSCC 2027 that features a 4,096-bit interface and 5-layer hybrid bonding to overcome regional process restrictions.

rss · Tom's Hardware · 12月13日 13:05

**标签**: `#Semiconductors`, `#HBM4`, `#Huawei`, `#AI Hardware`, `#Memory Architecture`

---

<a id="item-2"></a>
## [Deleted GitHub bug report posts suggest Baidu trained AI models on 6,144 banned Nvidia B300 GPUs](https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3) ⭐️ 9.5/10

Deleted GitHub posts allegedly reveal that Baidu trained its ERNIE-5.5 model on a cluster of 6,144 banned Nvidia B300 GPUs disguised as B30Z units, representing a significant circumvention of US export restrictions.

rss · Tom's Hardware · 12月13日 12:05

**标签**: `#AI Hardware`, `#Geopolitics`, `#Nvidia`, `#Export Controls`, `#Baidu`

---

<a id="item-3"></a>
## [美国对背面供电 EDA 工具实施出口管制](https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers) ⭐️ 8.5/10

美国政府已引入针对背面供电相关 EDA 工具和工艺节点配方的全球出口管制。这些规定直接影响英特尔海外晶圆厂和台积电先进节点客户等主要半导体制造商。 此举通过限制先进芯片关键设计和制造技术的获取，极大地制约了全球半导体供应链。这代表重大的地缘政治转变，迫使企业重新考虑其国际制造策略和技术采用时间表。 管制重点在于背面供电，这是提高先进集成电路能效的关键技术。限制具体针对实施该技术所需的特定工艺节点的设计工具和制造配方。

rss · Tom's Hardware · 12月14日 11:35

**背景**: 背面供电技术将电源线移至硅晶圆背面，以提升芯片性能和灵活性。EDA 工具是用于芯片设计的软件，而工艺节点配方则是制造特定技术代次芯片的具体制造指令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Backside_Power_Delivery">Backside power delivery - Wikipedia</a></li>
<li><a href="https://educationpals.ai/articles/semiconductors-process_nodes">What are semiconductor process nodes, and why do process ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#export-control`, `#EDA`, `#geopolitics`, `#manufacturing`

---

<a id="item-4"></a>
## [开源工具 VRAMShare 支持 Nvidia 和 AMD GPU 直接共享显存](https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare) ⭐️ 8.5/10

开发者 Kamil Skowron 发布了一款名为 VRAMShare 的开源 Linux 工具，允许 Nvidia 和 AMD 显卡在同一台机器上直接共享显存。通过绕过系统内存，该工具加速了 AI 模型训练，在测试环境中实现了 20%的性能提升。 该工具消除了混合架构 GPU 配置中已知的系统内存瓶颈，显著降低了本地高性能 AI 训练的门槛。它使爱好者和数据科学家能够构建更高效、更具成本效益的 AI 工作站。 VRAMShare 作为 nvidia-drm 模块的一个可选功能集成，仅在三个文件中增加了 110 至 144 行代码。它与标准 NVIDIA 驱动（版本 580、595 和 615）兼容，且无需使用打过补丁的驱动或 libcuda 组件。

rss · Tom's Hardware · 12月14日 11:05

**背景**: 在标准的多 GPU 系统中，不同显卡之间的数据传输通常需要经过系统主内存，这会成为速度瓶颈。PCIe 点对点（P2P）通信允许设备直接共享内存，但混合架构的厂商对此支持通常有限。该工具专门填补了 AI 工作负载的这一空白。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Cinderella-Man/vramshare/tree/main">GitHub - Cinderella-Man/vramshare: Share video memory between ...</a></li>
<li><a href="https://www.gate.com/news/detail/vramshare-enables-nvidia-and-amd-gpus-to-share-vram-directly-in-one-pc-20-26267864">VRAMShare Enables Nvidia and AMD GPUs to Share VRAM Directly ...</a></li>
<li><a href="https://xilinx.github.io/XRT/2018.3/html/p2p.html">PCIe Peer - to - Peer Support — Xilinx Runtime 2018.3 documentation</a></li>

</ul>
</details>

**标签**: `#GPUs`, `#Open-Source`, `#Linux`, `#AI-Training`, `#Hardware`

---

<a id="item-5"></a>
## [Gravity Linux M4 Mac 移植版支持 Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

Gravity Linux 发布了针对 M4 系列 Mac 的完整移植版本，支持 Vulkan 1.4 图形接口及通过 USB-C 连接外部显示器。该版本还全面重构了音频架构，并针对 Apple Silicon 硬件优化了电源和性能特性。 该发布为最新 Apple 硬件提供了高性能的开源替代方案，使其能够在 macOS 之外运行 AAA 级游戏并减少对专有操作系统的依赖。它表明生态系统正在成熟，Linux 现在能够有效驱动 Apple 的现代 GPU 和音频子系统。 该实现采用内联数字信号处理（DSP）方法处理音频，社区认为这优于 Asahi Linux 的带外监控设计。该项目在提交记录中公开致谢了 AI 编程工具，反映了硬件抽象层开发的现代化工作流程。

hackernews · ADevWithAnIdea · 12月13日 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**背景**: Apple Silicon Mac 使用基于 ARM 的处理器，传统上缺乏对 Vulkan 等开源图形 API 和完整音频驱动的主线 Linux 内核支持。Asahi Linux 和 Gravity Linux 等项目致力于移植这些子系统，通常依赖逆向工程专有固件块以实现完整的硬件功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M4 Class Macs with Vulkan ... — Gravity Linux</a></li>
<li><a href="https://www.phoronix.com/news/Gravity-Linux-M4-Mac-Mini-Alpha">Gravity Linux Aims To Provide A Nice Experience For... - Phoronix</a></li>

</ul>
</details>

**社区讨论**: 评论者赞扬 Gravity 的音频架构优于 Asahi，同时强调将这些工作上游到主线内核的必要性。许多用户对完全在 Apple 硬件上运行自由开源软件系统的前景表示热情，但也有人指出彻底移除 macOS 依赖的难度。

**标签**: `#Linux`, `#Apple Silicon`, `#Vulkan`, `#Open Source`, `#Hacker News`

---

<a id="item-6"></a>
## [社区成功将原生 macOS 移植到 OnePlus Pad 2 Pro ARM 平板](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 8.0/10

一个 GitHub 上的社区项目成功将 macOS 移植到了基于 ARM 架构的 Linux 平板 OnePlus Pad 2 Pro 上，证明了苹果的桌面操作系统可以在非苹果硬件上原生运行。 这一成果凸显了操作系统与硬件生态系统之间边界的缩小，挑战了专有操作系统与其制造商设备不可分割的假设。它同时还强调了 AI 智能体在操作系统启动等复杂技术任务中日益凸显的作用，正如社区成员所指出的新开发范式。 值得注意的背景信息表明，该项目的安装界面已从传统的 shell 命令转变为智能体提示词，反映了开发者与复杂系统级任务交互方式的具体变化。在平板界面上运行重型桌面操作系统的实用性仍然是社区争论的焦点。

hackernews · subtlemuffins · 12月13日 21:00 · [社区讨论](https://news.ycombinator.com/item?id=50881180)

**背景**: 移植操作系统通常涉及对内核和驱动程序的适应，以支持不同的硬件架构。虽然苹果限制 macOS 仅在其自己的设备上运行，但社区历来使用 QEMU 或 Kakehashi 等工具在其他系统上模拟或运行 macOS 二进制文件。AI 智能体正越来越多地用于自动化这些复杂的调试和集成过程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://runbaremetal.com/guides/kakehashi-macos-binaries-linux-arm/">Run macOS Binaries on Linux ARM with Kakehashi</a></li>
<li><a href="https://www.analyticsinsight.net/artificial-intelligence/ai-agents-are-the-next-os-what-developers-should-prepare-for">Will AI Agents Become the Next Operating System?</a></li>

</ul>
</details>

**社区讨论**: 社区反应混合了对动手技术折腾的怀旧情绪以及对新 AI 驱动开发工作流的好奇。部分用户质疑桌面操作系统在平板上的实用性，而其他人则对安装说明从传统的 shell 脚本转变为供 AI 智能体使用的提示词这一变化感到惊讶。

**标签**: `#macOS`, `#Linux`, `#Operating Systems`, `#ARM Architecture`, `#AI Engineering`

---

<a id="item-7"></a>
## [Volkswagen to Design In-house Chips to Bolster AI, SDV Platforms](https://www.eetimes.com/volkswagen-to-design-in-house-chips-to-bolster-ai-sdv-platforms/) ⭐️ 8.0/10

Volkswagen plans to develop in-house 'Lambda 51°' chips for assisted driving, infotainment, and physical AI at its Transparent Factory in Dresden.

rss · EE Times · 12月14日 06:59

**标签**: `#Automotive Chips`, `#Software Defined Vehicles`, `#AI Hardware`, `#Semiconductor Strategy`, `#Volkswagen`

---

<a id="item-8"></a>
## [Micron sampling auto LPDDR6](https://www.electronicsweekly.com/news/business/micron-sampling-auto-lpddr6-2026-12/) ⭐️ 8.0/10

Micron is the first to sample automotive-grade LPDDR6 DRAM built on its 1-gamma node, aiming to provide the bandwidth and reliability needed for advanced vehicle systems.

rss · Electronics Weekly · 12月14日 06:12

**标签**: `#LPDDR6`, `#Automotive`, `#Micron`, `#Semiconductors`, `#DRAM`

---

<a id="item-9"></a>
## [Co-founder of China's leading chipmaker says the country is now five or six years behind TSMC](https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment) ⭐️ 7.5/10

SMIC co-founder states that China's chipmaking capabilities have regressed from being one year behind TSMC to five or six years behind, attributing the decline to US restrictions on equipment.

rss · Tom's Hardware · 12月13日 13:30

**标签**: `#semiconductors`, `#geopolitics`, `#SMIC`, `#TSMC`, `#manufacturing`

---

<a id="item-10"></a>
## [Google Fi adds Verizon as a second 5G network](https://blog.google/products-and-platforms/products/google-fi-wireless/super-network/) ⭐️ 6.0/10

Google Fi expands its 'Super Network' by adding Verizon as a second 5G partner to improve coverage and allow automatic network switching.

hackernews · pcvetkovski · 12月13日 18:56 · [社区讨论](https://news.ycombinator.com/item?id=50879762)

**标签**: `#google-fi`, `#5g`, `#mobile-networking`, `#consumer-tech`, `#verizon`

---