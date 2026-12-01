---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 107 items, 18 important content pieces were selected

---

1. [Initial Assessment of Anthropic's Findings on Lattice Cryptography](#item-1) ⭐️ 9.0/10
2. [Galactic quasi-polynomial quantum algorithms for integral and module lattices (pdf)](#item-2) ⭐️ 9.0/10
3. [NVIDIA Mandates GPU Location Verification for Non-US AI Cloud Providers](#item-3) ⭐️ 8.5/10
4. [SquashFS Maintainer Addresses Endless Loop of AI-Driven Code Review Reverts](#item-4) ⭐️ 8.0/10
5. [Cloudflare releases Clairic extraction models as open-weight](#item-5) ⭐️ 8.0/10
6. [Usb2shell: Linux Root Access via Malicious USB Plug-In](#item-6) ⭐️ 8.0/10
7. [Physical AI Demands 1-2 TB/s Bandwidth, Driving LPDDR6 Adoption](#item-7) ⭐️ 8.0/10
8. [CXMT Starts 32 Gb DDR5 Memory Volume Production](#item-8) ⭐️ 7.5/10
9. [ZenSMU Launches for AMD Ryzen Overclocking on Linux](#item-9) ⭐️ 7.5/10
10. [Bob's Company](#item-10) ⭐️ 7.0/10
11. [Global DRAM Revenue Jumps 24.5% QoQ in 3Q26](#item-11) ⭐️ 6.5/10
12. [CrowdGPT Launches Distributed AI Training on Consumer Hardware](#item-12) ⭐️ 6.0/10
13. [Hetzner Launches Inference API for EU AI Model Access](#item-13) ⭐️ 6.0/10
14. [Analog Devices UL-217 Photoelectric Smoke Detector Reference Design](#item-14) ⭐️ 6.0/10
15. [Arm-Backed Nuvacore Finalizes $200m Series A Round](#item-15) ⭐️ 6.0/10
16. [GTA VI launch triggers PS5 hardware repair surge](#item-16) ⭐️ 5.5/10
17. [AMD Radeon 960M Leaked Benchmarks Show Modest RDNA 4 Performance Gains](#item-17) ⭐️ 5.5/10
18. [GMKtec EVO-X5 Pro Review: AMD Gorgon Halo Mini-PC with 10GbE](#item-18) ⭐️ 5.5/10

---

<a id="item-1"></a>
## [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) ⭐️ 9.0/10

An assessment of Anthropic's findings indicating that while hypothetical quantum attacks could break certain lattice PQC algorithms, no practical threats exist today, and unstructured lattice systems remain robust.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**Tags**: `#post-quantum-cryptography`, `#lattice-cryptography`, `#anthropic`, `#cybersecurity`, `#quantum-computing`

---

<a id="item-2"></a>
## [Galactic quasi-polynomial quantum algorithms for integral and module lattices (pdf)](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 9.0/10

Anthropic releases a 283-page LLM-generated formal proof demonstrating quasi-polynomial quantum algorithms for integral and module lattices, sparking debate on the future of human expertise in technical fields.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**Tags**: `#AI`, `#Quantum Computing`, `#Formal Verification`, `#Mathematics`, `#LLM`

---

<a id="item-3"></a>
## [NVIDIA Mandates GPU Location Verification for Non-US AI Cloud Providers](https://www.techpowerup.com/355350/nvidia-makes-gpu-location-checks-mandatory-for-non-us-ai-cloud-providers) ⭐️ 8.5/10

NVIDIA announced that it will now mandate non-US 'neocloud' providers to use its Fleet Intelligence tool to verify the location of data center GPUs, enforcing new US export control rules. This update directly impacts the global AI hardware supply chain, requiring AI developers worldwide to face new logistical and compliance hurdles when accessing compute resources in countries subject to US export restrictions. The new rules require a license to ship advanced AI accelerators to data centers that supply large compute amounts to restricted nations, and NVIDIA is adding a chief compliance officer and a national security team to oversee the rollout.

rss · TechPowerUp News · Dec 1, 01:31

**Background**: A 'neocloud' is a type of AI cloud provider that primarily rents out raw GPU capacity to developers, acting as a middleman between hardware and software. The US Commerce Department recently introduced remote access rules aimed at closing loopholes where companies in restricted countries could rent GPUs housed in overseas data centers.

**Tags**: `#NVIDIA`, `#Export Controls`, `#AI Infrastructure`, `#Regulation`, `#Hardware Security`

---

<a id="item-4"></a>
## [SquashFS Maintainer Addresses Endless Loop of AI-Driven Code Review Reverts](https://lkml.iu.edu/hypermail/linux/kernel/2611.2/22806.html) ⭐️ 8.0/10

The SquashFS maintainer has published a patch set addressing a cascade of code changes caused by AI-driven reviews that lacked context about the filesystem's specific historical design decisions. This submission aims to stabilize the codebase by undoing automated 'fixes' that were incorrect and reintroducing the original, intended logic. This situation exemplifies the significant friction that can occur when large language models are applied to specialized kernel components without deep domain knowledge, as ungrounded automated reviews can lead to maintenance nightmares and erode community trust. The high engagement reflects the broader open-source industry's urgent need to develop more precise, context-aware workflows for integrating AI into code review pipelines. The core technical issue stems from an 'endless cycle' where an AI tool incorrectly modifies legacy code based on generic standards, prompting a subsequent AI review to 'fix' the modification back to the original state. The SquashFS maintainer's strong reaction highlights the challenge of maintaining 'tribal knowledge' that exists only in the minds of long-time developers.

hackernews · gpi · Dec 1, 12:13 · [Discussion](https://news.ycombinator.com/item?id=50713966)

**Background**: SquashFS is a compressed, read-only filesystem used in the Linux kernel, widely employed in embedded systems and installation media. It is a highly specialized module where specific architectural choices have been made to optimize space and performance over time, creating a complex web of 'tribal knowledge' that is not explicitly documented. AI code review systems, such as Google's Sashiko, are increasingly being integrated into the kernel development process to help scale code inspection across the massive codebase, although they currently struggle with false positives in niche, heavily customized areas like SquashFS.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/SquashFS">SquashFS - Wikipedia</a></li>
<li><a href="https://cloud.google.com/blog/products/application-development/lessons-from-building-sashiko-an-agentic-code-review-system">Lessons from building Sashiko, an agentic code review system</a></li>

</ul>
</details>

**Discussion**: Community members highlight the frustration of an unresolving loop where AI tools act as an adversarial force against experienced maintainers. Many debate whether the aggression in the maintainer's post is a reaction to the systemic failures of AI in this context, while others point out that integer overflow handling, which the AI tools likely attempted to correct, is notoriously complex in C programming. There is a strong sentiment that traditional human tribal knowledge is being overridden by automated, context-poor 'corrections.'

**Tags**: `#linux-kernel`, `#ai-code-reviews`, `#software-maintenance`, `#open-source`, `#community-dynamics`

---

<a id="item-5"></a>
## [Cloudflare releases Clairic extraction models as open-weight](https://blog.cloudflare.com/open-clairic/) ⭐️ 8.0/10

Cloudflare has released its Clairic System One extraction models as open-weight, allowing developers to run them locally. These models are designed to extract, compute, estimate, and forecast structured data from unstructured inputs. This release is significant because it provides the document AI ecosystem with a major infrastructure provider's model that can be deployed on-premises for data sovereignty. It enables local document understanding and forecasting without sending sensitive data to external cloud services. The models are strongly typed and output confidence scores alongside their extracted values. They feature special heads trained for handling estimates, forecasts, durations, calculated dates, and explicit arithmetic operations.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**Background**: System One models are a class of AI architectures specifically designed for structured data extraction and reasoning rather than general text generation. Open-weight models allow users to download and modify the model weights, distinct from fully open-source models which may also include training data and code.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/clairic-extraction-model/">Introducing Clairic, a new System One class of extraction ...</a></li>
<li><a href="https://developers.cloudflare.com/workers-ai/models/clairic/">clairic - Cloudflare AI docs</a></li>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-10-19-clairic-workers-ai/">Introducing Clairic: an extraction model for typed values ...</a></li>

</ul>
</details>

**Discussion**: Community feedback highlights practical comparisons with competitors like Scaledown, with some users noting cost differences and minor performance gaps. There is interest in local OCR pipelines and a specific request for MoE or smaller Qwen backbones to improve local run efficiency.

**Tags**: `#DocumentAI`, `#OpenSource`, `#OCR`, `#LLM`, `#DataExtraction`

---

<a id="item-6"></a>
## [Usb2shell: Linux Root Access via Malicious USB Plug-In](https://usb2shell.com/) ⭐️ 8.0/10

A new physical attack named Usb2shell allows an attacker to gain root access on Linux systems by plugging in a malicious USB device. This exploit targets a vulnerability in the SCSI driver that was patched in kernel version 7.2.8. This vulnerability is significant because it allows for undetected root access even on locked or logged-out systems, posing a serious threat to physical security. It highlights the need for robust isolation of physical inputs in critical Linux environments. The exploit functions by crafting a malicious USB device that leverages a flaw in the kernel's SCSI subsystem, distinct from common HID rubber duck attacks. Mitigation strategies include applying the kernel patch 7.2.8 or utilizing security models like QubesOS to isolate USB devices.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**Background**: The Linux kernel uses the SCSI subsystem to manage storage devices, including external USB drives. A USB rubber duck is a common attack technique where a device mimics a keyboard and mouse to type malicious commands. In contrast, a kernel-level exploit allows deeper access into the operating system's memory and processes.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-98232">CVE-2026-98232 - Red Hat Customer Portal</a></li>

</ul>
</details>

**Discussion**: Community members emphasize that Usb2shell is more severe than standard HID attacks because it exploits the SCSI driver directly to gain root access. Users confirm the fix is available in kernel 7.2.8 and recommend QubesOS for long-term security, while noting the risk of malformed filesystems in auto-mounted media.

**Tags**: `#Linux Security`, `#Kernel Exploit`, `#USB Attack`, `#Physical Security`, `#Vulnerability`

---

<a id="item-7"></a>
## [Physical AI Demands 1-2 TB/s Bandwidth, Driving LPDDR6 Adoption](https://www.eetimes.com/scaling-physical-ai-requires-more-memory-bandwidth/) ⭐️ 8.0/10

An EE Times analysis highlights that Physical AI is memory-bound, requiring 1 to 2 TB/s bandwidth for AVs and robots. This makes next-generation standards like LPDDR6 the foundational requirement for new hardware designs. Identifying this bottleneck is critical for the hardware ecosystem, shifting design focus toward memory-first architectures. It dictates the adoption of high-throughput LPDDR6, impacting the development and cost of autonomous driving and robotics systems. Current LPDDR5X struggles to meet the 1-2 TB/s targets, which often require multi-channel configurations and wider buses. Industry players like Rambus are pursuing differential memory architectures to bridge this gap.

rss · EE Times · Nov 30, 19:44

**Background**: Physical AI refers to intelligent agents, such as autonomous vehicles and humanoid robots, that interact with and manipulate the physical world in real-time. Unlike cloud-based large language models, these systems face strict latency and power constraints on their edge devices. Memory bandwidth limits how fast data can be moved to the processor, which becomes the primary bottleneck for running complex inference tasks on-chip.

<details><summary>References</summary>
<ul>
<li><a href="https://www.eetimes.com/scaling-physical-ai-requires-more-memory-bandwidth/">Scaling Physical AI Requires More Memory Bandwidth</a></li>
<li><a href="https://beyondeastmedia.com/articles/musk-optimus-lpddr-dram-scaling-embodied-ai-memory-bottleneck">The Memory Wall in Metal: Why Musk and Humanoid Makers Are...</a></li>
<li><a href="https://semiengineering.com/memory-in-physical-ai/">Memory In Physical AI - Semiconductor Engineering</a></li>

</ul>
</details>

**Tags**: `#Physical AI`, `#Memory Bandwidth`, `#LPDDR6`, `#Hardware Architecture`, `#Robotics`

---

<a id="item-8"></a>
## [CXMT Starts 32 Gb DDR5 Memory Volume Production](https://www.techpowerup.com/355352/cxmt-starts-32-gb-ddr5-memory-volume-production) ⭐️ 7.5/10

Chinese manufacturer CXMT has begun mass production of 32 Gb DDR5 chips, enabling high-capacity RDIMMs and MRDIMMs that can support up to 3 TB of memory per CPU socket.

rss · TechPowerUp News · Dec 1, 07:54

**Tags**: `#hardware`, `#memory`, `#semiconductors`, `#DDR5`, `#CXMT`

---

<a id="item-9"></a>
## [ZenSMU Launches for AMD Ryzen Overclocking on Linux](https://www.techpowerup.com/355327/zensmu-launches-for-amd-ryzen-overclocking-on-linux) ⭐️ 7.5/10

ZenSMU is a new open-source utility that brings comprehensive AMD Ryzen overclocking capabilities to Linux with both TUI and GUI interfaces.

rss · TechPowerUp News · Nov 30, 18:19

**Tags**: `#Linux`, `#AMD`, `#Overclocking`, `#Performance`, `#Hardware`

---

<a id="item-10"></a>
## [Bob's Company](https://lucumr.pocoo.org/2026/11/28/bob/) ⭐️ 7.0/10

A Hacker News discussion exploring how AI tools can exacerbate workplace dysfunction when senior leaders use them to bypass or displace expert engineers, with community debate on the resulting business and cultural consequences.

hackernews · BerislavLopac · Dec 1, 08:46 · [Discussion](https://news.ycombinator.com/item?id=50712373)

**Tags**: `#AI`, `#software-engineering`, `#engineering-management`, `#organizational-culture`, `#commentary`

---

<a id="item-11"></a>
## [Global DRAM Revenue Jumps 24.5% QoQ in 3Q26](https://www.techpowerup.com/355355/global-dram-industry-revenue-rises-24-5-qoq-in-3q26-driven-by-additional-orders-from-north-american-csps) ⭐️ 6.5/10

According to TrendForce, global DRAM industry revenue increased by 24.5% quarter-over-quarter to $192.6 billion in Q3 2026. This surge was driven by additional RDIMM orders from North American CSPs and rising conventional DRAM contract prices. This revenue spike highlights the intense memory demand from AI data centers, which is driving up prices for downstream hardware manufacturers. It also indicates that the memory supply chain is prioritizing large cloud service providers in its current strategic direction. North American cloud service providers successfully concluded negotiations for multi-year long-term agreements, subsequently placing additional RDIMM orders that acted as the primary driver for price increases. For Q4 2026, revenue growth is expected to continue, supported by bit shipment growth from suppliers expanding production capacity.

rss · TechPowerUp News · Dec 1, 09:40

**Background**: DRAM (Dynamic Random Access Memory) is a critical component in computers, particularly in AI servers and data centers. Cloud Service Providers (CSPs) are companies that provide cloud computing services, and their massive demand for high-capacity memory is heavily influencing the hardware market. RDIMM (Registered DIMM) is a specific type of memory module designed for high-end servers and data centers to manage large amounts of data efficiently.

**Tags**: `#DRAM`, `#Memory Industry`, `#AI Infrastructure`, `#Hardware Market`, `#Tech Industry`

---

<a id="item-12"></a>
## [CrowdGPT Launches Distributed AI Training on Consumer Hardware](https://www.crowdgpt.net/) ⭐️ 6.0/10

CrowdGPT has launched an open-source framework that enables the distributed training of large language models across volunteered consumer machines. This approach eliminates the need for centralized datacenters, API keys, or corporate GPU clusters. This project represents a significant shift toward decentralized and potentially more inclusive AI infrastructure. It offers a theoretical pathway to AI ownership by the public, reducing reliance on monopolistic corporate compute resources. The framework addresses the lack of centralized capital but faces technical hurdles regarding memory constraints and network stability. Practical scalability is currently limited because consumer GPUs lack the massive shared memory blocks required for large model parallelism.

hackernews · Vxtzq · Nov 30, 19:48 · [Discussion](https://news.ycombinator.com/item?id=50705136)

**Background**: Traditional AI training relies on massive datacenters equipped with thousands of specialized high-memory GPUs to process large datasets simultaneously. Distributed or 'crowdsourced' training attempts to replicate this by leveraging the aggregate compute power of individual consumers, a concept previously explored in projects like Learning@home.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Vxtzq/CrowdGPT">GitHub - Vxtzq/ CrowdGPT : CrowdGPT is an opensource framework ...</a></li>
<li><a href="https://arxiv.org/html/2002.04013v1">Learning@home: Crowdsourced Training of Large Neural ...</a></li>
<li><a href="https://www.crowdgpt.net/">CrowdGPT</a></li>

</ul>
</details>

**Discussion**: The community debate is critical, with users arguing that consumer hardware is significantly less energy-efficient and lacks the necessary memory capacity for large models. While some view it as a viable future path, others believe the technical limitations regarding network irregularity and model parallelism make it currently impractical for meaningful AI advancement.

**Tags**: `#Distributed Computing`, `#Consumer Hardware`, `#AI Training`, `#Sustainability`, `#Peer-to-Peer`

---

<a id="item-13"></a>
## [Hetzner Launches Inference API for EU AI Model Access](https://www.hetzner.com/ai/inference-api/) ⭐️ 6.0/10

Hetzner has launched a new Inference API that provides access to AI models for developers and enterprises. The service offers a unified interface for model inference, embedding support, and token cost caps within their existing cloud ecosystem. This move is significant for European companies prioritizing data sovereignty, as it allows them to use reliable, EU-based infrastructure for AI workloads without relying on US-centric providers. It adds a reputable infrastructure player to the competitive inference API market, offering a compelling alternative for data residency compliance. The API supports features like hard cost caps for tokens and simple caching, with a simplified interface for embedding compatibility. However, current model availability is limited, with notable omissions like Deepseek-4.1 Flash 1017, and pricing may not be as competitive as other specialized EU providers like Entrim.

hackernews · PaoloBarbolini · Dec 1, 08:51 · [Discussion](https://news.ycombinator.com/item?id=50712416)

**Background**: Hetzner is a well-known European cloud infrastructure provider that has historically focused on hosting and dedicated servers. Inference APIs are services that allow developers to access and run AI models (like large language models) via network requests without managing the underlying hardware themselves. Data residency refers to the legal and operational requirement that data must be stored and processed within a specific geographic jurisdiction, such as the European Union, to comply with local privacy laws.

**Discussion**: Community feedback is mixed, with users praising Hetzner's reputation for providing reliable, EU-only infrastructure and the simplicity of its cost capping features. However, critics point out that the pricing is not always cheaper than specialized rivals like Entrim and that the initial model selection is lacking key options. Some long-time users expressed frustration with past reliability issues, though others found the unified billing and interface convenient.

**Tags**: `#AI`, `#Cloud Infrastructure`, `#LLM Inference`, `#EU Data Compliance`, `#Hetzner`

---

<a id="item-14"></a>
## [Analog Devices UL-217 Photoelectric Smoke Detector Reference Design](https://www.eetimes.com/ul-217-smoke-detector-module-with-nuisance-detection/) ⭐️ 6.0/10

Analog Devices has released a reference design for UL-217 compliant photoelectric smoke detectors that utilizes dual-wavelength optical sensing. This module employs specific algorithms to effectively distinguish true fire events from nuisance triggers such as cooking. This design addresses the persistent industry challenge of reducing false alarms in consumer smoke detectors while maintaining rapid response to multiple fire types. It provides a practical, tested pathway for hardware developers to integrate nuisance detection into their IoT and embedded safety devices. The reference design relies on optical backscatter, obscuration measurements, and dual-wavelength sensing to differentiate smoke characteristics. The core objective is to filter out common nuisance aerosols like steam and smoke from cooking without delaying the detection of genuine fire plumes.

rss · EE Times · Nov 30, 15:00

**Background**: Photoelectric smoke detectors work by detecting light scattered by smoke particles into a sensor, which is highly sensitive to large particles common in slow fires but prone to false alarms from everyday kitchen activities. The UL-217 standard specifies performance criteria for domestic smoke alarms to ensure they meet safety requirements. Dual-wavelength systems measure light at different frequencies to identify the specific scattering signature of fire smoke versus nuisance sources.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Smoke_detector">Smoke detector - Wikipedia</a></li>
<li><a href="https://colab.ws/articles/10.3390/fire6040140">Dual - Wavelength Smoke Detector Measuring Both Light... | CoLab</a></li>
<li><a href="https://www.vivint.com/resources/article/smoke-detector-sensitivity">The 7 Most Common Reasons for Smoke Detector False Alarms | Vivint</a></li>

</ul>
</details>

**Tags**: `#embedded-systems`, `#sensor-interface`, `#IoT`, `#hardware-design`, `#fire-safety`

---

<a id="item-15"></a>
## [Arm-Backed Nuvacore Finalizes $200m Series A Round](https://www.electronicsweekly.com/news/business/arm-backed-nuvacore-raises-200m-at-2-2bn-valuation-2026-12/) ⭐️ 6.0/10

Nuvacore, a CPU startup founded last April, is finalizing a Series A funding round of more than $200 million at a $2.2 billion valuation. The significant venture capital investment indicates strong investor confidence in Nuvacore's approach to redesigning CPU architectures for AI workloads, which could impact the future semiconductor market. Nuvacore employs a 'Core First' strategy, developing its WarpCore execution engine independently of specific instruction sets, and the team was led by former Apple M-series chip architects.

rss · Electronics Weekly · Dec 1, 06:15

**Background**: Traditionally, CPU developers choose an instruction set architecture (ISA) and then design the execution engine to match it. Nuvacore is reversing this by building the execution engine first to optimize for specific modern demands. Arm Holdings provides the foundational IP and license for the underlying architecture that the new core can be attached to.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techtimes.com/articles/328326/20260930/nuvacore-reveals-warpcore-built-without-instruction-set-decoders-are-cpus-only-isa-specific-block.htm">Nuvacore Reveals WarpCore Built Without Instruction Set ...</a></li>
<li><a href="https://nuvacore.ai/news/nuvacore-to-raise-over-200-million-to-redefine-cpu-performance-for-the-ai-era">NUVACORE to Raise Over $200 Million to Redefine CPU ...</a></li>

</ul>
</details>

**Tags**: `#Semiconductors`, `#CPU`, `#Arm`, `#Venture Capital`, `#Hardware`

---

<a id="item-16"></a>
## [GTA VI launch triggers PS5 hardware repair surge](https://www.techpowerup.com/355349/gta-vi-related-console-doomsday-results-in-surge-of-repairs-at-console-repair-center) ⭐️ 5.5/10

A console repair center has suspended PS5 repairs for the rest of 2026 due to a massive surge in hardware failures. These failures, characterized by overheating and dead SSDs, are linked to the demanding thermal requirements of GTA VI. This incident highlights the fragility of aging hardware components when subjected to the extreme thermal loads of modern, graphically intensive AAA games. It suggests a significant reliability concern for older console hardware as game engines push performance limits. Repair technicians reported that consoles often shut down mid-game, attributed to failing thermal interfaces, leading to secondary damage like SSD failures. The volume of incoming repair requests overwhelmed the shop's capacity.

rss · TechPowerUp News · Nov 30, 23:54

**Background**: The PlayStation 5 utilizes a liquid metal thermal interface material (TIM) to manage heat from its custom APU. Liquid metal offers superior thermal conductivity compared to standard thermal paste but can pose challenges over time due to material aging or interfacial instability. Modern AAA games like GTA VI are engineered to utilize maximum hardware resources, causing sustained high temperatures that can accelerate component degradation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/cooling/experiment-shows-liquid-metal-tim-doesnt-dry-out-it-turns-solid-two-year-electron-microscope-test-finds-gallium-bonds-with-copper-coolers-and-nickel-plating-keeps-the-layer-about-10-times-thinner">Experiment shows liquid metal TIM doesn’t dry out... | Tom's Hardware</a></li>

</ul>
</details>

**Tags**: `#Hardware-Reliability`, `#Gaming`, `#PS5`, `#Thermal-Management`, `#GTA-VI`

---

<a id="item-17"></a>
## [AMD Radeon 960M Leaked Benchmarks Show Modest RDNA 4 Performance Gains](https://www.techpowerup.com/355324/amd-radeon-960m-and-940m-igpu-leaked-benchmarks-reveal-promising-performance) ⭐️ 5.5/10

Leaked PassMark benchmarks for the upcoming AMD Radeon 960M integrated GPU indicate a performance score of 5192, placing it between the current Radeon 860M and 880M models. These results come from AMD engineering samples for the next-generation Medusa Point Ryzen AI 500-series APUs. The data provides an early indication of the RDNA 4m architecture's impact on mobile integrated graphics, showing a modest performance improvement over the previous generation. This is significant for users relying on iGPUs for light gaming and productivity tasks, as it confirms the incremental progress in AMD's mobile APUs. The leaked data suggests driver-related inconsistencies, as the DX12 score is unexpectedly low compared to the DX11 gains, implying that the actual performance may be higher once the new iGPU ships. The Radeon 940M also appears in the leaks, though specific details on its configuration are scarce.

rss · TechPowerUp News · Nov 30, 17:54

**Background**: Integrated GPUs (iGPUs) share system memory and are built into AMD's Ryzen APUs, offering a balance between power efficiency and graphical capability for laptops. The transition from the RDNA 3 architecture to the new RDNA 4m is expected to bring improved performance and efficiency to the Medusa Point platform, which powers the Ryzen AI 500 series.

**Tags**: `#AMD`, `#iGPU`, `#Benchmarks`, `#RDNA 4`, `#Mobile Hardware`

---

<a id="item-18"></a>
## [GMKtec EVO-X5 Pro Review: AMD Gorgon Halo Mini-PC with 10GbE](https://www.servethehome.com/gmktec-evo-x5-pro-review-192gb-amd-gorgon-halo-arrives-with-10gbe/) ⭐️ 5.5/10

ServeTheHome has released a review of the GMKtec EVO-X5 Pro mini-PC, which is based on the AMD Gorgon Halo platform and features the AMD Ryzen AI MAX+ 495 processor. The system highlights 192GB of unified memory and dual 10GbE network connectivity. This device provides a compact, high-memory solution for local AI inference and development, catering to users who need powerful on-device LLM capabilities without relying on cloud services. It targets enthusiasts and developers looking for dense, high-performance workstations in a small form factor. The GMKtec EVO-X5 Pro utilizes the AMD Ryzen AI MAX+ 495, which offers 16 cores and up to 192GB of unified memory, alongside dual 10GbE ports and USB4v2 support. The Gorgon Halo platform is AMD's designation for this high-bandwidth, integrated APU design optimized for memory-intensive tasks.

rss · ServeTheHome · Nov 30, 23:00

**Background**: AMD's Gorgon Halo platform is a high-end integrated computing solution that combines CPU and GPU with massive unified memory, similar in concept to Apple's unified memory architecture. The Ryzen AI MAX+ 495 is a 16-core processor capable of using up to 192GB of memory, making it suitable for running large language models locally. Dual 10GbE networking provides high-speed data transfer, which is increasingly important for AI workloads and data-intensive applications.

<details><summary>References</summary>
<ul>
<li><a href="https://acemagic.eu/blogs/einkaufsfuehrer/dgx-spark-vs-strix-halo-vs-gorgon-halo">DGX Spark vs Strix Halo vs Gorgon Halo : Which Hardware Fits Local...</a></li>
<li><a href="https://www.amd.com/en/products/processors/laptop/ryzen-pro/ai-max-pro-400-series/amd-ryzen-ai-max-plus-pro-495.html">AMD Ryzen ™ AI Max+ PRO 495</a></li>

</ul>
</details>

**Tags**: `#Hardware`, `#AMD`, `#Mini-PC`, `#Networking`, `#Review`

---