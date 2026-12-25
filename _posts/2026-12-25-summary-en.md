---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 70 items, 20 important content pieces were selected

---

1. [Anacron backdoor discovered in recent Ubuntu and Kali Linux packages](#item-1) ⭐️ 9.0/10
2. [Researchers reveal 0-click AirDrop exploit chain using TLS bug](#item-2) ⭐️ 9.0/10
3. [Samsung and SK hynix present advanced DRAM architectures at IEDM](#item-3) ⭐️ 8.5/10
4. [Open-source NoModem turns cheap ESP32-S3 Wi-Fi chip into 4G LTE radio](#item-4) ⭐️ 8.5/10
5. [Working Nvidia Servers Smuggled to China via False Fire Declaration](#item-5) ⭐️ 8.5/10
6. [Dutch Court Orders Meta to Halt Smart Glasses Sales](#item-6) ⭐️ 8.0/10
7. [TrendForce: Samsung Set to Lead HBM Revenue by 2027](#item-7) ⭐️ 8.0/10
8. [Europe's Largest Supercomputer Goes Down Again, Bringing 2026 Downtime to Roughly Six Weeks](#item-8) ⭐️ 7.5/10
9. [China Imports Record $31.5 Billion Worth of Chipmaking Tools](#item-9) ⭐️ 7.5/10
10. [GCC Patches Boost Legacy AMD Bulldozer CPU Performance Up to 6.5x](#item-10) ⭐️ 7.5/10
11. [US Chip Restrictions Cause Nvidia Server Surplus in Used Market](#item-11) ⭐️ 7.5/10
12. [AI and automotive firms sign up to 7-year memory chip supply deals](#item-12) ⭐️ 7.5/10
13. [Microsoft rolls out native NVMe driver to Windows 11](#item-13) ⭐️ 7.5/10
14. [China's chip equipment imports hit record $31.5 billion](#item-14) ⭐️ 7.5/10
15. [AI-assisted GCC Patches Deliver 6.5x Performance Boosts to Legacy AMD Piledriver and Excavator CPUs](#item-15) ⭐️ 7.5/10
16. [Epoch AI measures 11.2-month lag for open models on consumer hardware](#item-16) ⭐️ 7.5/10
17. [Entergy sues 14 landowners for Meta's Hyperion data center power line](#item-17) ⭐️ 7.5/10
18. [Roc's Sans-IO Design Philosophy and WASM Compilation Implications](#item-18) ⭐️ 7.0/10
19. [Dell'Oro forecasts MRSS will drive 6G growth like C-band did for 5G](#item-19) ⭐️ 7.0/10
20. [EPC Begins Mass Production of 100V eGaN FET for AI Data Centers](#item-20) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Anacron backdoor discovered in recent Ubuntu and Kali Linux packages](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

A backdoor was discovered in upstream anacron packages, versions 2.3-46 through 2.3-53, that reads and executes malicious payloads from the /tmp directory. This vulnerability affects recent releases of Ubuntu 26.10 and Kali Linux. As anacron is a critical system daemon installed by default on many Linux desktop and laptop setups, a supply-chain backdoor poses a significant risk of unauthorized execution for users of affected distributions. The incident highlights the fragility of open-source package maintenance where large, unreviewed changes can introduce malicious code into stable software. The affected versions are 2.3-46 to 2.3-53, meaning users on Debian stable (trixie, which has 2.3-43) are unaffected unless they use testing or sid. Attackers require the ability to write files to /tmp, and detection may be complicated by anacron modifying the payload files with mail headers.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**Background**: Anacron is a periodic command scheduler similar to cron but designed for systems that are not always powered on, allowing jobs to run based on elapsed days rather than exact times. It is commonly installed on laptops and desktops to handle maintenance tasks when the machine is briefly available. Supply-chain attacks exploit trust in package repositories by injecting malicious code during the build or merge process.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anacron">anacron - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Community members debated the unusual nature of the attack, noting that anacron is primarily relevant to desktop environments and that the attacker likely targeted specific systems. Some users expressed concern over why a large, value-adding change was merged into a stable package without proper scrutiny, while others shared technical detection methods for identifying the backdoor in /tmp files.

**Tags**: `#security`, `#supply-chain`, `#linux`, `#vulnerability`, `#anacron`

---

<a id="item-2"></a>
## [Researchers reveal 0-click AirDrop exploit chain using TLS bug](https://calif.io/research/airdrop) ⭐️ 9.0/10

Researchers discovered a critical 0-click exploit chain for Apple's AirDrop service, starting with a Transport Layer Security bug that allows unauthorized file transfer. The chain combines this TLS flaw with a PDF exploit to enable potential remote code execution and sandbox escape on iOS devices. This is highly significant because it demonstrates that an attacker can compromise a widely used iOS service remotely without any user interaction. The potential for remote code execution poses a serious threat to device security and data privacy across millions of Apple users. The exploit chain is highly critical because it involves a zero-click TLS vulnerability in AirDrop combined with a PDF exploit to achieve remote code execution and sandbox escape. Reports indicate that the researchers are holding three additional critical iOS exploits, including a sandbox escape, and that Lockdown Mode only provides partial mitigation.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**Background**: A 0-click exploit is a highly advanced vulnerability that allows an attacker to gain control of a device without any user interaction, such as clicking a link or opening an attachment. Transport Layer Security (TLS) is a cryptographic protocol used to provide encrypted, secure communications over computer networks, which in this case secured the AirDrop file transfer process.

<details><summary>References</summary>
<ul>
<li><a href="https://projectzero.google/2020/12/an-ios-zero-click-radio-proximity.html">An iOS zero- click radio proximity exploit odyssey - Project Zero</a></li>
<li><a href="https://en.wikipedia.org/wiki/Transport_Layer_Security">Transport Layer Security - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Community discussion highlights concerns about the vulnerability of the iOS PDF viewer, which is a frequent target for exploits, and the severity of the combination between the AirDrop and PDF flaws. Some users questioned whether researchers should be holding onto three critical exploits, including a sandbox escape, waiting for nation-state actors to acquire them.

**Tags**: `#security`, `#iOS`, `#vulnerability`, `#research`, `#0-click-exploit`

---

<a id="item-3"></a>
## [Samsung and SK hynix present advanced DRAM architectures at IEDM](https://www.tomshardware.com/pc-components/dram/samsung-and-sk-hynix-show-two-routes-beyond-todays-dram-limitations-at-iedm-2026-16-stacked-cells-from-one-a-capacitor-less-cell-from-the-other) ⭐️ 8.5/10

Samsung and SK hynix revealed two distinct paths beyond current DRAM limitations at IEDM 2026. Samsung is focusing on stacking DRAM cells 16 tiers high, while SK hynix is developing capacitor-less memory cells. These approaches address physical scaling limits that threaten to halt memory density growth. They could define the next generation of high-bandwidth and high-capacity memory solutions for the industry. The contrasting strategies highlight divergent engineering philosophies in memory design. Samsung's 3D stacking maximizes capacity, whereas SK hynix's capacitor-less approach aims to simplify cell structure for future scalability.

rss · Tom's Hardware · Dec 24, 14:20

**Background**: Dynamic Random Access Memory (DRAM) stores data in a capacitor within a single transistor cell. As technology nodes shrink, maintaining charge retention and density becomes increasingly difficult, prompting manufacturers to explore vertical stacking and alternative cell architectures to continue improving performance.

**Tags**: `#DRAM`, `#Memory Technology`, `#Hardware`, `#Samsung`, `#SK hynix`

---

<a id="item-4"></a>
## [Open-source NoModem turns cheap ESP32-S3 Wi-Fi chip into 4G LTE radio](https://www.tomshardware.com/raspberry-pi/open-source-nomodem-turns-an-usd8-wi-fi-radio-into-a-4g-lte-radio-no-modem-or-sim-card-needed-passes-24-of-24-lab-tests) ⭐️ 8.5/10

The open-source NoModem project has successfully repurposed the Wi-Fi radio of an ESP32-S3 microcontroller into a 4G LTE radio using software-defined techniques and a SoftSIM file. In its initial tests, the system connected to a 4G network 24 out of 24 times. This breakthrough demonstrates that a low-cost consumer Wi-Fi component can be transformed into a functional cellular radio without a dedicated hardware modem or physical SIM card. It holds significant value for embedded systems and networking research, highlighting the power of software-defined radio in bridging hardware gaps. The entire implementation is done in software on a $5 controller, eliminating the need for a baseband processor or physical SIM/eSIM. However, the developer explicitly warns that transmitting on licensed cellular spectrum outside of a controlled lab environment is illegal.

rss · Tom's Hardware · Dec 24, 11:30

**Background**: The ESP32-S3 is a highly popular, low-cost microcontroller primarily known for its integrated Wi-Fi and Bluetooth capabilities. Traditionally, connecting to a 4G LTE network requires a dedicated cellular modem hardware and a physical SIM card for network authentication. Software-defined radio is an approach where hardware radio functions are implemented in software, allowing greater flexibility in how signals are processed.

<details><summary>References</summary>
<ul>
<li><a href="https://onomondo.com/blog/software-sim-softsim/">What is SoftSIM ? The 100% software SIM for IoT - Onomondo</a></li>

</ul>
</details>

**Tags**: `#Software-Defined Radio`, `#4G LTE`, `#Embedded Systems`, `#Open Source`, `#ESP32`

---

<a id="item-5"></a>
## [Working Nvidia Servers Smuggled to China via False Fire Declaration](https://www.tomshardware.com/tech-industry/data-centers/nvidia-servers-that-were-destroyed-in-a-fire-reportedly-turn-up-in-china-in-great-condition-smugglers-may-have-found-a-way-to-bypass-export-controls) ⭐️ 8.5/10

Smugglers are allegedly bypassing export controls by declaring operational Nvidia AI servers as 'destroyed in a fire' to ship them to China. The servers were reportedly found in excellent condition, contradicting the official loss-of-value declarations. This novel smuggling method exposes a significant gap in export control enforcement that threatens national security and the AI chip supply chain. It demonstrates that sophisticated bad actors are evolving tactics to circumvent bans on high-value AI hardware. The specific loophole involves manipulating customs declarations for dual-use goods, where items declared as damaged or scrap are subject to fewer restrictions. This method allows high-end AI hardware to re-enter the Chinese market despite being blocked from export.

rss · Tom's Hardware · Dec 24, 11:00

**Background**: US export controls restrict the sale of advanced AI chips, such as Nvidia's Blackwell and Hopper series, to China to prevent the proliferation of military-grade AI capabilities. Dual-use goods often face complex regulatory frameworks where value and condition determine licensing requirements. A study recently found evidence that six of China's leading AI models were trained on Nvidia's blocked chips, indicating that the chip deficit remains a critical issue.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/02/how-china-smuggles-in-banned-ai-chips-nvidia-us-export-controls">Smuggling, leasing and stockpiling: how China sneaks in banned AI ...</a></li>
<li><a href="https://www.cfr.org/articles/chinas-ai-chip-deficit-why-huawei-cant-catch-nvidia-and-us-export-controls-should-remain">China ’s AI Chip Deficit: Why Huawei Can’t Catch Nvidia and...</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#Nvidia`, `#AI hardware`, `#supply chain`, `#smuggling`

---

<a id="item-6"></a>
## [Dutch Court Orders Meta to Halt Smart Glasses Sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court has issued an emergency injunction ordering Meta to immediately stop selling its smart glasses in the Netherlands. This ruling stems from a complaint that the devices place an unreasonable burden on the public to identify recording equipment. This legal victory establishes a new regulatory precedent that wearable cameras cannot be disguised as ordinary accessories, potentially impacting the global rollout of AR hardware. It signals that privacy laws may restrict the sale of unobtrusive recording devices in the EU market. The ruling specifically cites the societal burden placed on bystanders, who must now actively check for LED indicators to determine if someone is wearing 'normal' or Meta glasses. The order was issued during a 'kort geding' procedure, a Dutch urgent legal process for provisional relief.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**Background**: In the Netherlands, 'kort geding' is an expedited civil procedure that allows courts to grant immediate, temporary relief in urgent cases. Meta's smart glasses integrate cameras and AI assistants, leading to debates over whether they constitute disguised surveillance or standard recording devices like smartphones.

<details><summary>References</summary>
<ul>
<li><a href="https://www.maak-law.com/law-of-obligations-netherlands/dutch-legal-terms-glossary/kort-geding/">Kort geding (summary proceedings) under Dutch law</a></li>

</ul>
</details>

**Discussion**: Commenters debate whether the ruling targets only disguised devices, noting that hidden cameras in clothing are already criminal acts under Dutch law. Some argue that banning such glasses sets an inconsistent standard compared to ordinary cameras in public spaces, while others point out that the specific design of these glasses uniquely blurs the line between fashion and surveillance.

**Tags**: `#meta-smart-glasses`, `#privacy-laws`, `#ai-ethics`, `#legal-ruling`, `#wearable-tech`

---

<a id="item-7"></a>
## [TrendForce: Samsung Set to Lead HBM Revenue by 2027](https://www.dramexchange.com/WeeklyResearch/Post/2/12935.html) ⭐️ 8.0/10

TrendForce research indicates that Samsung is expected to surpass SK Hynix to become the leading HBM supplier by 2027. This shift is driven by all major vendors expanding production capacity and accelerating product transitions. This development signals a significant shift in the competitive landscape of the AI hardware supply chain. It highlights the intense pressure on memory manufacturers to scale production and upgrade technologies to meet surging AI demand. The report notes that three major DRAM suppliers are actively expanding HBM production capacity. It also emphasizes the role of accelerated product transitions in determining future revenue market shares.

rss · DRAMeXchange (TrendForce) · Dec 24, 16:37

**Background**: High Bandwidth Memory (HBM) is a computer memory interface used in 3D-stacked memory, which is critical for modern AI accelerators and high-performance computing. TrendForce is a well-known research firm that publishes industry reports and forecasts on memory and semiconductor markets.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/High_Bandwidth_Memory">High Bandwidth Memory - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#HBM`, `#Semiconductors`, `#Memory Industry`, `#AI Hardware`, `#TrendForce`

---

<a id="item-8"></a>
## [Europe's Largest Supercomputer Goes Down Again, Bringing 2026 Downtime to Roughly Six Weeks](https://www.techpowerup.com/356106/europes-largest-supercomputer-goes-down-again-bringing-2026-downtime-to-roughly-six-weeks) ⭐️ 7.5/10

Europe's largest exascale supercomputer, JUPITER, has gone offline again due to a necessary software update, extending its cumulative 2026 downtime to approximately six weeks.

rss · TechPowerUp News · Dec 24, 17:32

**Tags**: `#HPC`, `#Supercomputing`, `#Infrastructure`, `#JUPITER`, `#System Reliability`

---

<a id="item-9"></a>
## [China Imports Record $31.5 Billion Worth of Chipmaking Tools](https://www.techpowerup.com/356105/china-imports-record-usd-31-5-billion-worth-of-chipmaking-tools) ⭐️ 7.5/10

China set a new record for chipmaking tool imports in the first 11 months of the year, totaling $31.5 billion, with growth slowing to 3.3% year-over-year but maintaining a high absolute level of spending.

rss · TechPowerUp News · Dec 24, 16:53

**Tags**: `#semiconductor`, `#geopolitics`, `#China`, `#tech industry`, `#supply chain`

---

<a id="item-10"></a>
## [GCC Patches Boost Legacy AMD Bulldozer CPU Performance Up to 6.5x](https://www.techpowerup.com/356103/amds-bulldozer-era-cpus-get-gcc-optimizations-delivering-up-to-6-5x-gains) ⭐️ 7.5/10

New GCC compiler patches, aided by AI tools, optimize AMD's legacy Bulldozer and Piledriver CPUs. These updates deliver performance gains of up to 6.5x in specific workloads. This extends the useful life of decade-old hardware by providing free performance boosts to users who still rely on these CPUs. It also highlights the significant value of continuous compiler optimization and the emerging role of AI in legacy system maintenance. The Piledriver architecture saw a 6.5x gain in masked-store loops, while the Bulldozer achieved a 2.2x improvement in vectorization. A geometric mean improvement of roughly 10% was observed across tested workloads.

rss · TechPowerUp News · Dec 24, 15:22

**Background**: AMD's Bulldozer and Piledriver microarchitectures were released between 2011 and 2012, predating modern CPU designs. The GCC compiler is a widely used toolchain in the Linux ecosystem that translates source code into machine instructions, meaning updates can automatically improve the speed of compiled software without changing user code.

**Tags**: `#Compiler Optimization`, `#AMD`, `#Legacy Hardware`, `#GCC`, `#Performance`

---

<a id="item-11"></a>
## [US Chip Restrictions Cause Nvidia Server Surplus in Used Market](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 7.5/10

Fresh US government restrictions on AI chip exports have triggered a sudden surge in the availability of Nvidia chips in the secondary market. Resellers and brokers who previously exported these servers to Chinese customers now face a severe glut due to a sharp decline in buyers. This market disruption signals a significant shift in the global AI hardware supply chain driven by geopolitical policy. It directly impacts the profitability of secondary market participants and highlights the vulnerability of tech companies dependent on cross-border AI hardware sales. The restriction specifically targets the export of AI chips to Chinese entities, creating a localized supply shock. The immediate consequence is that resellers who relied on these specific channels now have excess inventory without corresponding demand.

rss · Tom's Hardware · Dec 24, 21:30

**Background**: The US government has implemented ongoing export controls to limit the transfer of advanced AI semiconductors to specific competitors. Nvidia is the dominant provider of high-performance GPUs used in large-scale AI training and inference. When export limits are tightened, the demand for these chips in the secondary market can plummet, altering the financial dynamics of hardware resellers and brokers.

**Tags**: `#Nvidia`, `#AI Hardware`, `#Export Controls`, `#Supply Chain`, `#Geopolitics`

---

<a id="item-12"></a>
## [AI and automotive firms sign up to 7-year memory chip supply deals](https://www.tomshardware.com/tech-industry/semiconductors/ai-tech-companies-now-seek-up-to-7-year-long-term-memory-supply-agreements-report-says-customers-from-mobile-automotive-industries-also-locking-down-multi-year-contracts-to-secure-memory-chips) ⭐️ 7.5/10

AI technology companies are now seeking long-term memory supply agreements of up to seven years to secure chip resources for data center projects. Customers from mobile and automotive industries are also locking in multi-year contracts to mitigate supply chain risks. This shift signals a structural change in the semiconductor supply chain driven by sustained AI demand, affecting market stability and investment trends. It helps companies avoid costly delays in infrastructure development due to potential memory chip shortages. The agreements span multiple years, with some reaching up to seven years, extending beyond standard short-term commercial contracts. These deals are primarily driven by the need to prevent production halts in AI data centers, mobile devices, and automotive platforms.

rss · Tom's Hardware · Dec 24, 21:00

**Background**: Memory chips are critical components for high-performance computing and AI workloads, yet their production is complex and supply-constrained. Traditional chip procurement often relied on shorter-term contracts, making it vulnerable to sudden supply shocks or price volatility.

**Tags**: `#semiconductors`, `#AI infrastructure`, `#supply chain`, `#hardware`, `#tech industry`

---

<a id="item-13"></a>
## [Microsoft rolls out native NVMe driver to Windows 11](https://www.tomshardware.com/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders) ⭐️ 7.5/10

Microsoft is rolling out a native NVMe driver to Windows 11 via Windows Insiders. Early tests show this update significantly boosts SSD performance and reduces CPU usage. This update is significant because it eliminates the long-standing overhead of converting NVMe commands to SCSI, directly improving system efficiency. It benefits tech professionals and PC users by optimizing hardware utilization on consumer systems. The driver is shipping alongside improvements for pseudo-SLC drives, targeting specific hardware configurations. As of now, it is exclusively available to users enrolled in the Windows Insiders program.

rss · Tom's Hardware · Dec 24, 16:43

**Background**: For over a decade, Microsoft relied on translating high-speed NVMe commands into the older SCSI protocol, creating processing latency. By implementing a native driver, Windows can now communicate directly with NVMe storage. This transition aligns Windows 11 with Windows Server, which already adopted this native support previously.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techpowerup.com/356102/windows-11-could-get-native-nvme-support-in-early-2027">Windows 11 Could Get Native NVMe Support in Early... | TechPowerUp</a></li>
<li><a href="https://tech.yahoo.com/computing/articles/ultra-fast-nvme-ssd-secretly-163017375.html">Your ultra-fast NVMe SSD is secretly running on 40-year-old tech</a></li>

</ul>
</details>

**Tags**: `#Windows 11`, `#NVMe`, `#SSD Performance`, `#Driver Update`, `#System Optimization`

---

<a id="item-14"></a>
## [China's chip equipment imports hit record $31.5 billion](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 7.5/10

China recorded a historic $31.5 billion in chipmaking equipment imports despite ongoing tightening of export controls. The massive spending indicates that China is aggressively stockpiling manufacturing hardware to support its domestic semiconductor industry. This record-breaking figure signals that supply chain restrictions may not be achieving their intended goal of limiting China's access to advanced technology. It highlights a shift in global market dynamics, with US suppliers potentially pivoting toward Southeast Asia as ASML's tight supply limits constrain alternative lithography purchases. US suppliers are actively adjusting their strategies to Southeast Asia because ASML's tight supply limits are restricting the ability to purchase lithography equipment elsewhere. The record imports suggest a strong demand for equipment that can still legally cross the border before further bans take effect.

rss · Tom's Hardware · Dec 24, 14:30

**Background**: Wafer fabrication equipment includes critical machines like lithography tools, etchers, and deposition tools used to manufacture semiconductors. ASML is the leading supplier of advanced lithography machines, which are essential for producing cutting-edge chips. Export controls are government policies designed to restrict the transfer of sensitive technology and equipment to rival nations, a dynamic currently shaping the global chip supply chain.

**Tags**: `#semiconductors`, `#supply-chain`, `#geopolitics`, `#hardware`

---

<a id="item-15"></a>
## [AI-assisted GCC Patches Deliver 6.5x Performance Boosts to Legacy AMD Piledriver and Excavator CPUs](https://www.tomshardware.com/pc-components/cpus/amds-decade-old-piledriver-and-excavator-cpus-get-up-to-6-5x-performance-boosts-after-ai-uncovers-code-compiler-optimizations-pending-ai-assisted-gcc-patches-fix-four-missed-optimizations) ⭐️ 7.5/10

Developer Laurent Wandrebeck shared AI-assisted GCC compiler patches that fix four missed optimizations for AMD's legacy Piledriver and Excavator CPUs. These pending patches deliver up to 6.5x performance boosts on hardware that is more than a decade old. This development proves the significant potential of LLMs in low-level systems engineering, as it can identify and fix subtle compiler deficiencies that have remained hidden for over a decade. It offers immediate, tangible performance improvements to legacy systems that were previously considered stagnant or unsupported by the compiler toolchain. The patches specifically target the bdver2 and bdver4 targets in GCC, enhancing instruction vectorization and other execution methods. For instance, AMD's original Bulldozer microarchitecture released in 2011 also saw up to a 2.2x improvement in vectorization through similar techniques.

rss · Tom's Hardware · Dec 24, 13:50

**Background**: AMD's Bulldozer, Piledriver, and Excavator are x86-64 CPU microarchitectures developed for desktop and embedded markets between 2011 and 2015. The GCC compiler has historically relied on predefined target architectures, and when new microarchitectures introduced specific instruction set changes, compilers often missed opportunities to auto-generate optimal code unless specific patches were manually engineered.

<details><summary>References</summary>
<ul>
<li><a href="https://www.phoronix.com/news/AMD-Bulldozer-AI-GCC-Patches">AI Assistant Helps Uncover New GCC Compiler Optimizations For...</a></li>
<li><a href="https://www.techpowerup.com/356103/amds-bulldozer-era-cpus-get-gcc-optimizations-delivering-up-to-6-5x-gains">AMD's "Bulldozer"-Era CPUs Get GCC Optimizations ... | TechPowerUp</a></li>
<li><a href="https://en.wikipedia.org/wiki/Excavator_(microarchitecture)">Excavator ( microarchitecture ) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Compiler Optimization`, `#AI-Assisted Development`, `#GCC`, `#AMD CPUs`, `#Performance Engineering`

---

<a id="item-16"></a>
## [Epoch AI measures 11.2-month lag for open models on consumer hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts) ⭐️ 7.5/10

Epoch AI found that open-weight models that fit on a 48GB MacBook Pro took an average of 11.2 months to match frontier AI capabilities, with the gap increasing over time. This finding helps researchers and developers evaluate the feasibility of local inference for high-performance tasks on affordable consumer hardware rather than large data centers. Open models lag frontier systems the least on coding and science tasks but remain more than two years behind on factual knowledge.

rss · Tom's Hardware · Dec 24, 13:00

<details><summary>References</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/laptop-open-models-eci-gap">Laptop-sized open models match frontier 11 months later | Epoch AI</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts">Frontier AI capabilities reach 48GB laptops in... | Tom's Hardware</a></li>

</ul>
</details>

**Tags**: `#local-ai`, `#open-models`, `#ai-capability-gap`, `#hardware-constraints`, `#edge-computing`

---

<a id="item-17"></a>
## [Entergy sues 14 landowners for Meta's Hyperion data center power line](https://www.tomshardware.com/tech-industry/data-centers/utility-sues-14-landowners-to-power-metas-usd50-billion-hyperion-ai-data-center-entergy-initially-offered-farmers-less-than-usd2-000-for-power-lines) ⭐️ 7.5/10

Entergy has filed lawsuits against 14 landowners in Lincoln Parish to secure the right-of-way for a high-voltage transmission line. This infrastructure is critical for powering Meta's $50 billion Hyperion AI data center in north Louisiana. This legal dispute highlights the significant logistical and rural community conflicts caused by the rapid expansion of massive AI infrastructure. It reveals the friction between utility companies seeking to power advanced data centers and local landowners resisting high-voltage line construction. Entergy reportedly offered some farmers less than $2,000 for the power lines, prompting the aggressive legal tactics of suing landowners directly. The Hyperion project is estimated to cost $50 billion and will initially rely on on-site gas with long-term nuclear PPAs.

rss · Tom's Hardware · Dec 24, 12:00

**Background**: Meta's Hyperion data center is a major AI facility under construction in Richland Parish, Louisiana, designed to host thousands of H100-equivalent chips. In the US, eminent domain allows utilities to acquire private property for public use, but it requires fair compensation.

<details><summary>References</summary>
<ul>
<li><a href="https://datacenterindex.ai/projects/meta-hyperion">Meta Hyperion : 5 GW AI Data Center (2026)</a></li>

</ul>
</details>

**Tags**: `#AI Infrastructure`, `#Meta`, `#Data Centers`, `#Legal Dispute`, `#Energy Grid`

---

<a id="item-18"></a>
## [Roc's Sans-IO Design Philosophy and WASM Compilation Implications](https://arjunbajaj.com/roc-is-sans-io/) ⭐️ 7.0/10

An exploration was conducted into Roc's 'sans-io' design philosophy, which strictly separates application logic from side effects and I/O operations. This architectural choice implies that compiling targets like WebAssembly (WASM) require platform shims to bridge the host environment's I/O APIs. This design enhances the portability and testability of the Roc language by ensuring that core business logic remains pure and deterministic. It aligns with broader functional programming trends that prioritize separation of concerns to manage complexity in modern distributed systems. In the WASM compilation context, the Roc module must interact with host functions through a platform shim, preventing direct access to I/O and containing the work within the module's scope. Additionally, this pure design means that restarting a failed program by resetting to the last known good state only resets the Roc logic, not the external I/O effects already executed by the host.

hackernews · arjunbajaj · Dec 24, 20:40 · [Discussion](https://news.ycombinator.com/item?id=51042528)

**Background**: Sans-IO (Input/Output without Side Effects) is a pattern in functional programming that separates a program's pure core from the imperative outer layer that handles I/O. This allows the pure logic to be easily reasoned about, tested, and ported to different targets. WebAssembly (WASM) is a binary instruction format for a virtual machine, used to enable portable and performant execution of applications in web and non-web contexts.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=24879763">Admitting That Functional Programming Can Be... | Hacker News</a></li>
<li><a href="https://egghead.io/lessons/javascript-identify-side-effects-by-comparing-pure-and-impure-javascript-functions-342b2167">Identify Side Effects by Comparing Pure and Impure... | egghead.io</a></li>

</ul>
</details>

**Discussion**: Commenters found Roc's WASM implementation approach to be unconventional due to its reliance on platform shims, and noted that restarting a program resets only the Roc side, leaving previously executed host I/O un-reverted. The syntax of anonymous lambdas assigned to variables was identified as unusual for general language design but not disliked by some users.

**Tags**: `#Roc`, `#Programming Languages`, `#Functional Programming`, `#Architecture`, `#WASM`

---

<a id="item-19"></a>
## [Dell'Oro forecasts MRSS will drive 6G growth like C-band did for 5G](https://www.electronicsweekly.com/news/business/the-role-of-mrss-in-6g-2026-12/) ⭐️ 7.0/10

Dell'Oro Group states that Multi-Radio Spectrum Sharing (MRSS) in the 6.4–8.4 GHz band is expected to be a critical component of 6G networks, playing a foundational role similar to C-band in the 5G era. This strategic outlook highlights the importance of mid-band spectrum allocation for next-generation mobile networks, which will directly influence infrastructure investment and capacity planning for telecom operators. The 6.4–8.4 GHz range is identified as the key spectrum for MRSS, bridging the gap between current sub-6 GHz 5G deployments and higher-frequency 6G millimeter-wave applications.

rss · Electronics Weekly · Dec 24, 06:10

**Background**: In 5G, the C-band (3.7–4.2 GHz) was widely regarded as the 'sweet spot' for balancing coverage and capacity, driving massive global deployment. Multi-Radio Spectrum Sharing (MRSS) is a concept that allows multiple radio technologies or frequency bands to coexist and share resources efficiently. As networks transition to 6G, regulators and industry bodies are evaluating which frequency bands will offer the best trade-off between penetration and high-speed data throughput.

<details><summary>References</summary>
<ul>
<li><a href="https://www.delloro.com/news/6g-ran-to-approach-30-b-by-2033/">6 G RAN to Approach $30 B by 2033, According to... - Dell ' Oro Group</a></li>

</ul>
</details>

**Tags**: `#6G`, `#Telecommunications`, `#Spectrum Management`, `#Industry Trends`, `#Dell'Oro Group`

---

<a id="item-20"></a>
## [EPC Begins Mass Production of 100V eGaN FET for AI Data Centers](https://www.electronicsweekly.com/news/business/epc-in-mass-production-for-versatile-egan-fet-for-power-conversion-applications-2026-12/) ⭐️ 7.0/10

Efficient Power Conversion (EPC) has started the mass production of the EPC2375, a 100V eGaN FET designed to handle high-current power conversion needs. This device enables higher power density and efficiency in AI data centers, addressing the significant energy demands of modern computing infrastructure. The EPC2375 utilizes a novel 3-pad package that reduces resistance and features a continuous drain current of up to 204 A.

rss · Electronics Weekly · Dec 24, 06:09

**Background**: Enhancement-mode Gallium Nitride (eGaN) FETs are advanced power semiconductor devices that allow for faster switching and lower power losses compared to traditional silicon MOSFETs. The technology involves growing a thin layer of gallium nitride on a silicon substrate, which helps reduce the overall cost of the device.

<details><summary>References</summary>
<ul>
<li><a href="https://epc-co.com/epc/products/gan-fets-and-ics/epc2375">EPC 2375 : 100 V, 134 A, 0.8 mΩ GaN Power Transistor | Ultra-Low Qg...</a></li>
<li><a href="https://eepower.com/technical-articles/100-v-gan-transistor-for-artificial-intelligence-industrial-and-motor-drive-applications/">100 V GaN Transistor for AI, Industrial, and Motor-Drive Applications ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Gallium_nitride">Gallium nitride - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#GaN`, `#Power Electronics`, `#AI Data Centers`, `#Semiconductors`, `#Mass Production`

---