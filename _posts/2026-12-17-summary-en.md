---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 96 items, 20 important content pieces were selected

---

1. [Linux privilege escalation on every kernel from v4.20](#item-1) ⭐️ 9.0/10
2. [Tapping Don't Allow did not stop an app from accessing camera in iOS](#item-2) ⭐️ 9.0/10
3. [IEDM 2026 Highlights in Advanced Logic, Memory, and 3D Integration](#item-3) ⭐️ 9.0/10
4. [TSMC chooses Brazos, Texas for $22.6bn fab-site](#item-4) ⭐️ 9.0/10
5. [Hygon DCU-4G rivals GB300 performance but has 6x lower energy efficiency](#item-5) ⭐️ 8.5/10
6. [Google Releases Gemini Live Models for Real-Time Voice Interaction](#item-6) ⭐️ 8.0/10
7. [Redis confirms security breach with 8.4 MB data exfiltration](#item-7) ⭐️ 8.0/10
8. [Synopsys Launches Sentaurus II Connecting Transistor Physics to Package Simulation](#item-8) ⭐️ 8.0/10
9. [ST extends multi-year, multi-billion InP supply agreement with AWS](#item-9) ⭐️ 8.0/10
10. [Microchip implementing NSA PQC strategy](#item-10) ⭐️ 8.0/10
11. [Q3 datacentre component cost up 202% YoY](#item-11) ⭐️ 8.0/10
12. [EA Is Headed for Savvy Entertainment Under Saudi Arabia's PIF](#item-12) ⭐️ 7.5/10
13. [Toronto passes 1-year ban on AI data centers following concerns about electricity bills, noise, among others](#item-13) ⭐️ 7.5/10
14. [Two Stolen Nvidia Chip Trailers Worth $200 Million Recovered in California](#item-14) ⭐️ 7.5/10
15. [OEMs to Build 50M New Phones with Reballed Used RAM in 2027](#item-15) ⭐️ 7.5/10
16. [Sydney Researchers Use Sunlight and Gallium to Extract 95% of E-waste Metals](#item-16) ⭐️ 7.5/10
17. [Micron 5X00 SSDs suffer severe throttling due to 16-bit counter overflow](#item-17) ⭐️ 7.5/10
18. [Backblaze reports 96% of Q3 HDD fleet now 20TB or larger](#item-18) ⭐️ 7.5/10
19. [Canada passes Bill C-22 mandating digital service backdoors](#item-19) ⭐️ 7.0/10
20. [The end of Anna's Archive](#item-20) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Linux privilege escalation on every kernel from v4.20](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

A severe Linux privilege escalation vulnerability affecting kernels v4.20 and above has been identified, with proof-of-concept code allowing root access and container escapes, currently mitigated only by disabling the TLS kernel module.

hackernews · MarcScott · Dec 17, 00:04 · [Discussion](https://news.ycombinator.com/item?id=50928210)

**Tags**: `#Linux Security`, `#CVE`, `#Kernel Vulnerability`, `#Privilege Escalation`, `#Container Security`

---

<a id="item-2"></a>
## [Tapping Don't Allow did not stop an app from accessing camera in iOS](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 9.0/10

A security researcher demonstrates a Critical iOS vulnerability where user permission settings could be bypassed to access the camera, leading to a patch in recent iOS versions and sparking debate on hardware vs. software camera enforcement.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**Tags**: `#iOS`, `#Security`, `#CVE`, `#Privacy`, `#Mobile`

---

<a id="item-3"></a>
## [IEDM 2026 Highlights in Advanced Logic, Memory, and 3D Integration](https://semiwiki.com/events/377500-iedm-2026-highlights-in-advanced-logic-memory-and-3d-integration/) ⭐️ 9.0/10

The article summarizes key research highlights from the 72nd IEDM, focusing on advancements in logic scaling, memory bandwidth, 3D integration, and power delivery.

rss · SemiWiki · Dec 16, 18:00

**Tags**: `#Semiconductors`, `#3D Integration`, `#Advanced Logic`, `#Memory`, `#IEDM`

---

<a id="item-4"></a>
## [TSMC chooses Brazos, Texas for $22.6bn fab-site](https://www.electronicsweekly.com/news/business/tsmc-chooses-brazos-texas-for-22-6bn-fab-site-2026-12/) ⭐️ 9.0/10

TSMC has announced the selection of Brazos, Texas for a new $22.6 billion semiconductor manufacturing campus.

rss · Electronics Weekly · Dec 16, 06:16

**Tags**: `#semiconductors`, `#tsmc`, `#manufacturing`, `#supply-chain`, `#investment`

---

<a id="item-5"></a>
## [Hygon DCU-4G rivals GB300 performance but has 6x lower energy efficiency](https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations) ⭐️ 8.5/10

Hygon unveiled its DCU-4G AI accelerator featuring a 290-billion-transistor multi-chiplet design that achieves 60% to 70% of the performance of NVIDIA's GB300. The new chip utilizes 288GB of HBM3E memory and requires up to 3,000W of power to operate effectively. This development represents a critical step for China's domestic AI hardware ecosystem in competing with US tech giants under export restrictions. It highlights the industry shift where power efficiency becomes a major bottleneck, as the DCU-4G consumes nearly twice the power of its competitors to achieve sub-par performance. In FP4 operations, NVIDIA retains a 6.49x lead in performance-per-watt compared to Hygon. To manage the 3,000W power draw, the DCU-4G relies on advanced diamond cooling technologies and was designed specifically for high-density super node clusters.

rss · Tom's Hardware · Dec 16, 17:37

**Background**: NVIDIA's GB300 is a flagship accelerator based on the Blackwell Ultra architecture that has set a new benchmark for computational density and memory bandwidth. In AI hardware design, a higher TDP requires significantly more advanced cooling and power infrastructure, which increases the total cost of ownership for data centers. The 'super node' architecture allows multiple chips to function as a single high-throughput unit, which is the standard approach for modern large-scale training clusters.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/trump-said-china-will-have-a-very-good-chip-pretty-soon-hygons-new-3000w-dcu-4g-matches-nvidia-b300s-288gb-hbm3e-with-60-of-its-compute/">Hygon DCU - 4 G AI Chip: 60% NVIDIA B300 Speed, 288GB HBM3E</a></li>
<li><a href="https://www.scmp.com/tech/tech-war/article/3377362/chinas-hygon-unveil-new-gpu-rivals-international-mainstream-products">China’s Hygon to unveil new GPU that rivals ‘international mainstream...</a></li>

</ul>
</details>

**Tags**: `#AI Hardware`, `#NVIDIA Competition`, `#Hygon`, `#Power Efficiency`, `#GPU Accelerators`

---

<a id="item-6"></a>
## [Google Releases Gemini Live Models for Real-Time Voice Interaction](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 8.0/10

Google has released Gemini Live 1 and Gemini Live Duplex 1, enabling full-duplex voice interactions and real-time screen sharing with live feedback. These new capabilities are accessible via WebRTC and WebSocket APIs, including a Live Interactions API that supports asynchronous tool calling and Google Search grounding. This release marks a significant milestone for real-time AI agents by enabling natural, uninterrupted voice conversations similar to human-to-human communication. It empowers developers to upgrade production voice agents and build interactive applications with immediate environmental feedback and tool integration. Developers can build using the 'gemini-live-duplex-1' model with async tool calling or upgrade existing agents with 'gemini-live-1'. Early testing revealed issues such as audio lag in the UI where transcripts appeared ahead of the actual voice, and potential audio feedback loops when using speakers instead of headphones.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**Background**: Full-duplex communication allows AI to listen and speak simultaneously without interruption, a significant improvement over previous turn-based voice models. WebRTC is an open standard that enables real-time communication features like audio and video within web browsers. These technologies combined allow AI agents to react instantly to visual and auditory input.

**Discussion**: Users reported mixed experiences, with some praising the functionality while others noted significant audio lag and the amusing issue of Gemini talking to itself due to microphone feedback loops. There is strong excitement about Google's rapid advancements, viewing this release alongside other new models as evidence of the company becoming a 'sleeping giant waking up'.

**Tags**: `#Gemini`, `#Real-time AI`, `#Voice Agents`, `#WebRTC`, `#Google AI`

---

<a id="item-7"></a>
## [Redis confirms security breach with 8.4 MB data exfiltration](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 8.0/10

Redis has confirmed a security breach in which 8.4 MB of backup data was exfiltrated from 26 customer databases. The company disclosed the incident on December 20, 2026, providing specific details about the compromised assets. The breach highlights the growing threat of data exfiltration in cloud infrastructure and raises critical questions about API permission granularity. It serves as a warning for developers to implement stricter access controls and evaluate their reliance on managed services. The exfiltrated data volume is specifically noted as 8.4 MB, a relatively small amount that has prompted discussion on whether API tokens should include data quantity limits. The incident affected backups from 26 distinct customer databases.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**Background**: Redis is an open-source, in-memory data structure store often used as a database, cache, and message broker. Data exfiltration refers to the unauthorized transfer of information from a computer system to an external destination, which is a common objective in modern cyberattacks.

**Discussion**: Community members praised Redis for the level of transparency shown during the incident, contrasting it favorably with other major tech companies. A significant portion of the discussion focused on the need for new permission dimensions, such as restricting access tokens by data quantity to prevent unauthorized bulk downloads.

**Tags**: `#Security`, `#Incident-Response`, `#Redis`, `#API-Design`, `#DevOps`

---

<a id="item-8"></a>
## [Synopsys Launches Sentaurus II Connecting Transistor Physics to Package Simulation](https://semiwiki.com/eda/synopsys/377394-synopsys-sentaurus-ii-links-transistor-physics-with-package-simulation/) ⭐️ 8.0/10

Synopsys announced Sentaurus II on December 10, a new TCAD platform that integrates semiconductor process and device simulators with Ansys multiphysics analysis. The release also introduces GPU acceleration and AI-assisted workflows to link transistor-level physics with package-level simulation. This integration significantly speeds up R&D workflows for foundries and IDMs by unifying traditionally siloed device and package simulation tasks. It helps engineers optimize performance, power, and reliability more efficiently in complex AI silicon and advanced node designs. The platform specifically pairs Synopsys's existing Sentaurus simulators with Ansys's multiphysics capabilities, enabling coupled analysis of thermal, electrical, and mechanical interactions. It relies on GPU acceleration and agentic AI to expand design exploration and accelerate convergence for complex, multivariable problems.

rss · SemiWiki · Dec 16, 14:00

**Background**: TCAD (Technology Computer-Aided Design) is a branch of EDA that models semiconductor fabrication and device operation. Traditionally, device physics and package engineering have been simulated in separate tools, making it difficult to capture the coupled effects that arise in modern high-power chips.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Technology_CAD">Technology CAD - Wikipedia</a></li>
<li><a href="https://siliconsemiconductor.net/article/126120/Synopsys_launches_AI-enhanced_TCAD_platform_for_semiconductor_RandD">Synopsys launches AI-enhanced... - Silicon Semiconductor News</a></li>
<li><a href="https://semiwiki.com/eda/ansys-inc/301274-ansys-multiphysics-platform/">Ansys Multiphysics Platform - Read more on SemiWiki</a></li>

</ul>
</details>

**Tags**: `#EDA`, `#Semiconductor`, `#TCAD`, `#Synopsys`, `#AI-in-EDA`

---

<a id="item-9"></a>
## [ST extends multi-year, multi-billion InP supply agreement with AWS](https://www.electronicsweekly.com/news/business/st-extends-inp-supply-deal-with-aws-2026-12/) ⭐️ 8.0/10

ST has announced a second multi-year, multi-billion USD commercial engagement with Amazon Web Services (AWS) to supply Indium Phosphide (InP) for AWS's optical interconnect technology platform. This follows a previous deal between the two companies, expanding their strategic collaboration. This deal is significant because InP is the critical foundation for high-speed optical interconnects, which are a growing bottleneck in AI and HPC data centers. Securing a multi-billion supply ensures AWS can build out the optical infrastructure needed for scalable, high-performance computing. The deal specifically targets optical engines for cloud and AI data centers, which integrate InP laser technology, silicon photonics, and advanced packaging. The scale of the commitment reflects the critical and currently constrained nature of InP supply for the optical networking sector.

rss · Electronics Weekly · Dec 16, 09:01

**Background**: Indium phosphide is a III-V compound semiconductor used to build high-speed lasers and photodetectors because it can generate light at wavelengths with minimal fiber loss, unlike standard silicon. As AI data centers grow, optical fiber prices have tripled, and InP has even become subject to export controls, making it a critical supply chain component.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/08/06/news-inp-shortage-emerges-as-ai-optical-interconnect-bottleneck/">[News] InP Shortage Emerges as AI Optical Interconnect Bottleneck</a></li>
<li><a href="https://en.wikipedia.org/wiki/Indium_phosphide">Indium phosphide - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#optical_interconnects`, `#aws`, `#datacenter`, `#supply_chain`

---

<a id="item-10"></a>
## [Microchip implementing NSA PQC strategy](https://www.electronicsweekly.com/news/business/microchip-implementing-nsa-pqc-strategy-2026-12/) ⭐️ 8.0/10

Microchip Technology is actively implementing post-quantum cryptography solutions to help customers comply with the US NSA's accelerated transition strategy.

rss · Electronics Weekly · Dec 16, 06:12

**Tags**: `#Post-Quantum Cryptography`, `#Security`, `#Hardware`, `#Compliance`, `#NSA`

---

<a id="item-11"></a>
## [Q3 datacentre component cost up 202% YoY](https://www.electronicsweekly.com/news/business/q3-datacentre-component-cost-up-202-yoy-2026-12/) ⭐️ 8.0/10

Q3 datacenter semiconductor and component revenue rose 202% year-over-year, driven primarily by a sixfold increase in DRAM prices and a fourfold increase in storage revenue.

rss · Electronics Weekly · Dec 16, 06:08

**Tags**: `#Datacenter`, `#Hardware`, `#Supply Chain`, `#Economics`

---

<a id="item-12"></a>
## [EA Is Headed for Savvy Entertainment Under Saudi Arabia's PIF](https://www.techpowerup.com/355891/ea-is-headed-for-savvy-entertainment-under-saudi-arabias-pif) ⭐️ 7.5/10

Saudi Arabia's PIF is proposing to reorganize Savvy Entertainment to include Electronic Arts, Scopely, and ESL FACEIT Group under a new unified structure.

rss · TechPowerUp News · Dec 16, 23:35

**Tags**: `#Gaming Industry`, `#M&A`, `#Saudi Arabia`, `#Electronic Arts`, `#Business`

---

<a id="item-13"></a>
## [Toronto passes 1-year ban on AI data centers following concerns about electricity bills, noise, among others](https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium) ⭐️ 7.5/10

Toronto city council passed a 22-2 vote to impose a one-year moratorium on new data centers over 54,000 square feet, citing concerns about electricity costs and noise.

rss · Tom's Hardware · Dec 16, 20:00

**Tags**: `#AI-Data-Centers`, `#Regulation`, `#Urban-Policy`, `#Infrastructure`, `#Energy`

---

<a id="item-14"></a>
## [Two Stolen Nvidia Chip Trailers Worth $200 Million Recovered in California](https://www.tomshardware.com/pc-components/gpus/two-stolen-trailers-containing-usd200-million-in-nvidia-chips-recovered-in-california-police-say-investigation-is-ongoing-two-arrested-after-tractor-trailer-reported-on-freeway-pulled-over) ⭐️ 7.5/10

Police in California successfully recovered two stolen trailers containing Nvidia chips valued at approximately $200 million. Two individuals have been arrested, and authorities indicate that the investigation is ongoing with potential further arrests. This high-value incident highlights significant security vulnerabilities in the semiconductor supply chain at a time when demand for AI hardware is exceptionally high. It underscores the need for robust logistics security to protect expensive electronic components. The recovery process involved police tracking a tractor-trailer from Ontario and subsequently uncovering a second trailer also filled with Nvidia hardware. The investigation is currently active, and the police suggest that more arrests are likely.

rss · Tom's Hardware · Dec 16, 16:03

**Background**: Nvidia chips are critical components for data centers and artificial intelligence systems, making them a target for organized crime. Semiconductor shipments are often transported via long-distance trucks, which are vulnerable to theft and cargo tampering due to the high resale value of the hardware on the black market.

**Tags**: `#Nvidia`, `#Supply Chain`, `#Security`, `#Hardware`, `#News`

---

<a id="item-15"></a>
## [OEMs to Build 50M New Phones with Reballed Used RAM in 2027](https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments) ⭐️ 7.5/10

Smartphone OEMs are increasingly incorporating reballed used DRAM chips into over 50 million new smartphones in 2027. This practice of re-soldering salvaged memory has surged by 150% to cover 4.9% of global smartphone shipments. This shift in supply chain practices is significant as it represents a major change in manufacturing standards driven by rising memory costs and AI-driven semiconductor capacity reallocation. It poses potential reliability concerns for consumers buying budget devices. Reballed memory is sourced from used smartphone mainboards trading at $10-$60, which are then sorted, cleaned, tested, and have their solder balls replaced before entering the market. The trend is primarily targeted at the budget smartphone segment to help manufacturers offset supply constraints.

rss · Tom's Hardware · Dec 16, 11:55

**Background**: DRAM reballing is the process of removing used memory chips from discarded electronics and preparing them for reuse by reattaching the small solder balls that connect the chip to a circuit board. This practice is becoming more common due to a permanent global shift of semiconductor manufacturing capacity toward AI infrastructure, which has tightened supply and increased prices for consumer devices.

<details><summary>References</summary>
<ul>
<li><a href="https://counterpointresearch.com/en/insights/refurbished-memory-to-power-over-50-million-smartphones-in-2027">Refurbished Memory to Power Over 50 Million Smartphones in</a></li>
<li><a href="https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments">Smartphone makers are melting used RAM off... | Tom's Hardware</a></li>

</ul>
</details>

**Tags**: `#Hardware`, `#Supply Chain`, `#Mobile`, `#Manufacturing`, `#DRAM`

---

<a id="item-16"></a>
## [Sydney Researchers Use Sunlight and Gallium to Extract 95% of E-waste Metals](https://www.tomshardware.com/tech-industry/sunlight-based-method-extracts-up-to-95-percent-of-gold-and-precious-metals-from-e-waste-new-method-uses-gallium-water-and-sunlight-ditches-toxic-cyanide-and-high-heat-furnaces) ⭐️ 7.5/10

Researchers at the University of Sydney have developed a novel extraction process that uses liquid gallium and sunlight to recover up to 95% of precious metals from electronic waste. This method eliminates the need for high-heat furnaces and toxic cyanide chemicals. This sustainable metallurgy breakthrough reduces the environmental toxicity and energy consumption of e-waste recycling, directly addressing critical industrial pain points. It promotes a circular economy by providing a cleaner alternative for recovering critical metals from discarded electronics. The process involves placing liquid gallium and water into a reactor to harvest sunlight, achieving high purity without conventional harsh processing. While the Tom's Hardware article cites a 95% extraction rate, other reports suggest the process can recover specific metals like gold at up to 99.8% purity.

rss · Tom's Hardware · Dec 16, 11:30

**Background**: E-waste contains valuable metals like gold, silver, and platinum, but traditional recovery methods often rely on toxic cyanide solutions and high-temperature smelting, which cause significant pollution. Gallium is a versatile metal commonly used in semiconductors and electronics, making it a critical material for modern technology and renewable energy infrastructure.

<details><summary>References</summary>
<ul>
<li><a href="https://interestingengineering.com/energy/liquid-gallium-sunlight-precious-metal-recovery-e-waste">E - waste recycling process recovers precious metals at 99.8% purity</a></li>
<li><a href="https://en.wikipedia.org/wiki/Gold_cyanidation">Gold cyanidation - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#E-waste`, `#Sustainable Technology`, `#Materials Science`, `#Green Energy`, `#Metallurgy`

---

<a id="item-17"></a>
## [Micron 5X00 SSDs suffer severe throttling due to 16-bit counter overflow](https://www.tomshardware.com/pc-components/ssds/micron-5x00-ssds-throttle-to-1-mb-s-after-65-535-hours-due-to-a-16-bit-counter-bug-continuous-debug-logging-clogs-controller-resources) ⭐️ 7.5/10

A 16-bit counter bug in Micron 5X00 SSDs causes performance to throttle down to 1 MB/s after approximately 65,535 hours of operation, necessitating a firmware upgrade to resolve the issue. This critical reliability flaw affects enterprise and server storage systems, posing a severe operational risk for organizations running these SSDs in long-term deployments where data integrity and throughput are paramount. The specific technical root cause is an integer overflow in a 16-bit timer, which limits maximum continuous runtime to roughly 7.5 years before triggering the performance degradation.

rss · Tom's Hardware · Dec 16, 11:05

**Background**: The Micron 5X00 is a family of enterprise-grade Solid State Drives (SSDs) utilized in data centers and server environments. In embedded systems, using data types that are too small for long-running counters is a common source of 'bit rot' or overflow bugs that can lead to sudden hardware malfunctions after years of stable operation.

**Tags**: `#Hardware`, `#SSD`, `#Storage`, `#Firmware`, `#Bug`

---

<a id="item-18"></a>
## [Backblaze reports 96% of Q3 HDD fleet now 20TB or larger](https://www.tomshardware.com/pc-components/storage/cloud-backup-firm-backblaze-forced-into-buying-hefty-20tb-hdds-by-ai-fuelled-hardware-shortages-96-percent-of-its-17-320-were-20tb-or-larger-in-q3) ⭐️ 7.5/10

Cloud storage provider Backblaze disclosed that AI-driven hardware shortages forced it to acquire high-capacity drives, resulting in 96% of its 17,320-drive fleet in Q3 consisting of models of 20TB or larger. This shift indicates that AI data center demand is significantly tightening the global HDD supply chain, forcing large-scale backup providers to accept higher-capacity drives at potentially less favorable market conditions. It serves as a critical early warning for systems architects that the cost and availability of bulk storage for cloud infrastructure are becoming increasingly constrained. The data point of 96% of the fleet being 20TB or larger highlights the rapid obsolescence of 14-16TB drives in the backup market, though Backblaze notes it was shifting to larger drives regardless of the shortage. The company analyzed over 369,000 drives and reported a 1.30% annualized failure rate, demonstrating that reliability remains stable even as average drive capacity climbs.

rss · Tom's Hardware · Dec 16, 10:46

**Background**: Backblaze is a major cloud backup company that famously publishes quarterly data on the reliability of its hard drive fleet, making it a key benchmark for enterprise storage engineering. AI data centers require vast amounts of high-speed storage, which has caused a surge in demand for enterprise hard disk drives (HDDs) and solid-state drives (SSDs), leading to a global hardware shortage where prices are rising and backorder times are increasing. This tight market means that standard commercial or large-capacity drives are being diverted to high-priority AI workloads, leaving backup and archival providers with fewer options.

**Tags**: `#Storage`, `#AI Infrastructure`, `#Hardware Shortage`, `#Backblaze`, `#HDD`

---

<a id="item-19"></a>
## [Canada passes Bill C-22 mandating digital service backdoors](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Canada passed Bill C-22, which mandates digital services to implement surveillance capabilities without judicial authorization, leading companies like Windscribe to cease operations in the country. This legislation creates security backdoors in encrypted services, prompting companies to withdraw and raising concerns about national security vulnerabilities and individual privacy rights. The bill allows secret tracking of user location, contacts, and app usage for up to six months without a warrant, a requirement opposed by all opposing parties in the legislature.

hackernews · slopinthebag · Dec 16, 23:44

**Background**: Bill C-22 is a Canadian law that requires digital services to build surveillance tools into their products. This type of mandate is often controversial because it creates security backdoors that could be exploited by malicious actors. Canada's legislative process includes debates in the House of Commons and Senate, and major bills can be challenged in court under the Charter of Rights and Freedoms.

<details><summary>References</summary>
<ul>
<li><a href="https://www.le-vpn.com/canada-bill-c-22-lawful-access-vpn/">Canada Bill C - 22 Explained: Lawful Access and VPNs | Le VPN</a></li>
<li><a href="https://www.virtru.com/blog/privacy/backdoors">The Illusion of Secure Backdoors : Lessons from China’s Hack on AT...</a></li>

</ul>
</details>

**Discussion**: Users expressed frustration with the legislation and urged contacting Members of Parliament. The technical community highlighted the security risks of mandated access, citing the Salt Typhoon cyberattack on US telecoms, and noted that Section 8 of the Canadian Charter of Rights and Freedoms could provide a legal basis for challenging the bill.

**Tags**: `#cybersecurity`, `#legislation`, `#privacy`, `#Canada`, `#backdoors`

---

<a id="item-20"></a>
## [The end of Anna's Archive](https://annas-archive.gl/) ⭐️ 7.0/10

The Hacker News community discusses the shutdown of Anna's Archive, reflecting on its importance as an alternative resource for researchers and the public, while debating the sustainability of informal knowledge-sharing systems.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**Tags**: `#academic-research`, `#open-access`, `#data-archiving`, `#censorship`, `#community-discussion`

---