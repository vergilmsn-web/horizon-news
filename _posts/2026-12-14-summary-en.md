---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 61 items, 10 important content pieces were selected

---

1. [Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show](#item-1) ⭐️ 9.5/10
2. [Deleted GitHub bug report posts suggest Baidu trained AI models on 6,144 banned Nvidia B300 GPUs](#item-2) ⭐️ 9.5/10
3. [U.S. imposes export curbs on backside power delivery EDA tools](#item-3) ⭐️ 8.5/10
4. [Open-source VRAMShare lets mixed Nvidia and AMD GPUs share video memory directly](#item-4) ⭐️ 8.5/10
5. [Gravity Linux M4 Mac Port Features Vulkan 1.4 Support](#item-5) ⭐️ 8.0/10
6. [Community Ports Native macOS to OnePlus Pad 2 Pro ARM Tablet](#item-6) ⭐️ 8.0/10
7. [Volkswagen to Design In-house Chips to Bolster AI, SDV Platforms](#item-7) ⭐️ 8.0/10
8. [Micron sampling auto LPDDR6](#item-8) ⭐️ 8.0/10
9. [Co-founder of China's leading chipmaker says the country is now five or six years behind TSMC](#item-9) ⭐️ 7.5/10
10. [Google Fi adds Verizon as a second 5G network](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show](https://www.tomshardware.com/pc-components/dram/huawei-to-detail-new-64-channel-4-096-bit-custom-hbm-at-trade-show-5-layer-hybrid-bonded-design-doubles-hbm4-width-to-bypass-chinas-process-limits) ⭐️ 9.5/10

Huawei is scheduled to present a custom HBM4 design at ISSCC 2027 that features a 4,096-bit interface and 5-layer hybrid bonding to overcome regional process restrictions.

rss · Tom's Hardware · Dec 13, 13:05

**Tags**: `#Semiconductors`, `#HBM4`, `#Huawei`, `#AI Hardware`, `#Memory Architecture`

---

<a id="item-2"></a>
## [Deleted GitHub bug report posts suggest Baidu trained AI models on 6,144 banned Nvidia B300 GPUs](https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3) ⭐️ 9.5/10

Deleted GitHub posts allegedly reveal that Baidu trained its ERNIE-5.5 model on a cluster of 6,144 banned Nvidia B300 GPUs disguised as B30Z units, representing a significant circumvention of US export restrictions.

rss · Tom's Hardware · Dec 13, 12:05

**Tags**: `#AI Hardware`, `#Geopolitics`, `#Nvidia`, `#Export Controls`, `#Baidu`

---

<a id="item-3"></a>
## [U.S. imposes export curbs on backside power delivery EDA tools](https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers) ⭐️ 8.5/10

The U.S. government has introduced worldwide export controls specifically targeting EDA tools and process node recipes related to backside power delivery. These regulations directly impact major semiconductor manufacturers like Intel's overseas fabs and TSMC's advanced-node customers. This move significantly constrains the global semiconductor supply chain by limiting access to critical design and manufacturing technologies for advanced chips. It represents a major geopolitical shift that forces companies to reconsider their international manufacturing strategies and technology adoption timelines. The controls focus on backside power delivery, a key technology for improving power efficiency in advanced integrated circuits. The restrictions specifically target the design tools and manufacturing recipes required to implement this technology on specific process nodes.

rss · Tom's Hardware · Dec 14, 11:35

**Background**: Backside power delivery relocates power lines to the back of the silicon wafer to improve chip performance and flexibility. EDA tools are software used for chip design, while process node recipes are the specific manufacturing instructions for creating chips at certain technology generations.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Backside_Power_Delivery">Backside power delivery - Wikipedia</a></li>
<li><a href="https://educationpals.ai/articles/semiconductors-process_nodes">What are semiconductor process nodes, and why do process ...</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#export-control`, `#EDA`, `#geopolitics`, `#manufacturing`

---

<a id="item-4"></a>
## [Open-source VRAMShare lets mixed Nvidia and AMD GPUs share video memory directly](https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare) ⭐️ 8.5/10

Developer Kamil Skowron released an open-source Linux tool called VRAMShare that allows Nvidia and AMD GPUs to share video memory directly on a single machine. By bypassing system RAM, it accelerates AI model training, achieving a 20% performance gain in a tested setup. This tool significantly lowers the barrier to high-performance local AI training by eliminating a known system memory bottleneck for mixed-architecture GPU configurations. It enables hobbyists and data scientists to build more efficient and cost-effective AI workstations. VRAMShare integrates as an opt-in feature in the nvidia-drm module, adding 110 to 144 lines of code to three files. It is compatible with standard NVIDIA drivers (versions 580, 595, and 615) and does not require patched driver or libcuda components.

rss · Tom's Hardware · Dec 14, 11:05

**Background**: In standard multi-GPU systems, data transfer between different graphics cards usually routes through the system's main memory, which acts as a speed bottleneck. PCIe peer-to-peer communication allows devices to share memory directly, but mixed-architecture vendor support for this is typically limited. This tool bridges that gap specifically for AI workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Cinderella-Man/vramshare/tree/main">GitHub - Cinderella-Man/vramshare: Share video memory between ...</a></li>
<li><a href="https://www.gate.com/news/detail/vramshare-enables-nvidia-and-amd-gpus-to-share-vram-directly-in-one-pc-20-26267864">VRAMShare Enables Nvidia and AMD GPUs to Share VRAM Directly ...</a></li>
<li><a href="https://xilinx.github.io/XRT/2018.3/html/p2p.html">PCIe Peer - to - Peer Support — Xilinx Runtime 2018.3 documentation</a></li>

</ul>
</details>

**Tags**: `#GPUs`, `#Open-Source`, `#Linux`, `#AI-Training`, `#Hardware`

---

<a id="item-5"></a>
## [Gravity Linux M4 Mac Port Features Vulkan 1.4 Support](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

Gravity Linux released a fully supported port for M4-class Macs that includes Vulkan 1.4 graphics support and external monitor connectivity over USB-C. The release also features a completely overhauled audio stack and optimization for power and performance characteristics on Apple Silicon hardware. This release provides a high-performance, open-source alternative to macOS on the latest Apple hardware, enabling AAA gaming via Vulkan 1.4 and reducing dependency on proprietary operating systems. It signals a maturing ecosystem where Linux can effectively drive modern Apple GPUs and audio subsystems. The implementation utilizes an inline DSP approach for audio processing, which the community notes is superior to Asahi Linux's out-of-band monitor design. The project openly credits AI coding tools in its commit history, reflecting a modern development workflow for hardware abstraction layers.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**Background**: Apple Silicon Macs use ARM-based processors that have historically lacked native support for open-source graphics APIs like Vulkan and comprehensive audio drivers in the mainline Linux kernel. Projects like Asahi Linux and Gravity Linux work to port these subsystems, often relying on reverse-engineering proprietary firmware blobs to enable full hardware functionality.

<details><summary>References</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M4 Class Macs with Vulkan ... — Gravity Linux</a></li>
<li><a href="https://www.phoronix.com/news/Gravity-Linux-M4-Mac-Mini-Alpha">Gravity Linux Aims To Provide A Nice Experience For... - Phoronix</a></li>

</ul>
</details>

**Discussion**: Commenters praise Gravity's superior audio architecture over Asahi's while emphasizing the critical need for upstreaming these efforts to the mainline kernel. Many users express enthusiasm for the potential to run fully FOSS systems on Apple hardware, though some note the challenge of completely removing macOS dependencies.

**Tags**: `#Linux`, `#Apple Silicon`, `#Vulkan`, `#Open Source`, `#Hacker News`

---

<a id="item-6"></a>
## [Community Ports Native macOS to OnePlus Pad 2 Pro ARM Tablet](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 8.0/10

A community-driven project on GitHub has successfully ported macOS to the OnePlus Pad 2 Pro, an ARM-based Linux tablet, demonstrating that Apple's desktop operating system can run natively on non-Apple hardware. This achievement highlights the shrinking boundaries between operating systems and hardware ecosystems, challenging the assumption that proprietary OSes are inextricably linked to their manufacturer's devices. It also underscores the emerging role of AI agents in complex technical tasks like OS bring-up, as noted by community members observing new development paradigms. Notable context indicates that the project's installation interface has shifted from traditional shell commands to agent prompts, reflecting a tangible change in how developers interact with complex system-level tasks. The practical utility of running a heavy desktop OS on a tablet interface remains a subject of debate among the community.

hackernews · subtlemuffins · Dec 13, 21:00 · [Discussion](https://news.ycombinator.com/item?id=50881180)

**Background**: Porting an operating system typically involves adapting the kernel and drivers to support different hardware architectures. While Apple restricts macOS to its own devices, the community has historically used tools like QEMU or Kakehashi to emulate or run macOS binaries on other systems. AI agents are increasingly being used to automate these complex debugging and integration processes.

<details><summary>References</summary>
<ul>
<li><a href="https://runbaremetal.com/guides/kakehashi-macos-binaries-linux-arm/">Run macOS Binaries on Linux ARM with Kakehashi</a></li>
<li><a href="https://www.analyticsinsight.net/artificial-intelligence/ai-agents-are-the-next-os-what-developers-should-prepare-for">Will AI Agents Become the Next Operating System?</a></li>

</ul>
</details>

**Discussion**: Community reactions highlight a mix of nostalgia for hands-on technical tinkering and curiosity about the new AI-driven development workflow. Some users question the practicality of desktop OSes on tablets, while others are intrigued by the shift where installation instructions are now provided as prompts for AI agents rather than traditional shell scripts.

**Tags**: `#macOS`, `#Linux`, `#Operating Systems`, `#ARM Architecture`, `#AI Engineering`

---

<a id="item-7"></a>
## [Volkswagen to Design In-house Chips to Bolster AI, SDV Platforms](https://www.eetimes.com/volkswagen-to-design-in-house-chips-to-bolster-ai-sdv-platforms/) ⭐️ 8.0/10

Volkswagen plans to develop in-house 'Lambda 51°' chips for assisted driving, infotainment, and physical AI at its Transparent Factory in Dresden.

rss · EE Times · Dec 14, 06:59

**Tags**: `#Automotive Chips`, `#Software Defined Vehicles`, `#AI Hardware`, `#Semiconductor Strategy`, `#Volkswagen`

---

<a id="item-8"></a>
## [Micron sampling auto LPDDR6](https://www.electronicsweekly.com/news/business/micron-sampling-auto-lpddr6-2026-12/) ⭐️ 8.0/10

Micron is the first to sample automotive-grade LPDDR6 DRAM built on its 1-gamma node, aiming to provide the bandwidth and reliability needed for advanced vehicle systems.

rss · Electronics Weekly · Dec 14, 06:12

**Tags**: `#LPDDR6`, `#Automotive`, `#Micron`, `#Semiconductors`, `#DRAM`

---

<a id="item-9"></a>
## [Co-founder of China's leading chipmaker says the country is now five or six years behind TSMC](https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment) ⭐️ 7.5/10

SMIC co-founder states that China's chipmaking capabilities have regressed from being one year behind TSMC to five or six years behind, attributing the decline to US restrictions on equipment.

rss · Tom's Hardware · Dec 13, 13:30

**Tags**: `#semiconductors`, `#geopolitics`, `#SMIC`, `#TSMC`, `#manufacturing`

---

<a id="item-10"></a>
## [Google Fi adds Verizon as a second 5G network](https://blog.google/products-and-platforms/products/google-fi-wireless/super-network/) ⭐️ 6.0/10

Google Fi expands its 'Super Network' by adding Verizon as a second 5G partner to improve coverage and allow automatic network switching.

hackernews · pcvetkovski · Dec 13, 18:56 · [Discussion](https://news.ycombinator.com/item?id=50879762)

**Tags**: `#google-fi`, `#5g`, `#mobile-networking`, `#consumer-tech`, `#verizon`

---