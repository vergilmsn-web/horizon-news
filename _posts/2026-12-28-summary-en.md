---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 90 items, 20 important content pieces were selected

---

1. [Lava Security Uncover Zero-Day Breach in Ansible Galaxy](#item-1) ⭐️ 9.0/10
2. [OpenSSH 10.7 releases major post-quantum security updates](#item-2) ⭐️ 9.0/10
3. [Integrating post-quantum cryptography into the hardware root of trust during the design cycle](#item-3) ⭐️ 9.0/10
4. [US AI Chip Export Restrictions to Pass via Veto-Proof Majority](#item-4) ⭐️ 8.5/10
5. [China Unveils 81-Article AI Law Unifying Global and Domestic Standards](#item-5) ⭐️ 8.5/10
6. [SK hynix starts HBM4E mass production ahead of rival Samsung](#item-6) ⭐️ 8.5/10
7. [Linux man-pages project ends maintenance due to funding shortfall](#item-7) ⭐️ 8.0/10
8. [Anthropic disables hidden telemetry component in Claude Desktop](#item-8) ⭐️ 8.0/10
9. [DeepSeek Engineer Shares First-Person Insights on R1 and China's AI Landscape](#item-9) ⭐️ 8.0/10
10. [A SpaceX Odyssey: Hacking the Starlink User Terminal](#item-10) ⭐️ 8.0/10
11. [China’s AI Agents Take on Chip Verification, Challenging U.S. EDA Dominance](#item-11) ⭐️ 8.0/10
12. [Moore's Law as a Framework for AI Infrastructure Capital Economics](#item-12) ⭐️ 8.0/10
13. [Intel Remains ASML's Primary High-NA EUV Buyer Through 2029](#item-13) ⭐️ 7.5/10
14. [Jailbroken Nintendo Switch 2 Runs Dark Souls III via Unofficial Steam Client](#item-14) ⭐️ 7.5/10
15. [Huawei patents 6X multipatterning for EUV-free advanced chips](#item-15) ⭐️ 7.5/10
16. [Megaspeed Charged in Singapore Over Alleged $162 Million Nvidia AI Server Smuggling](#item-16) ⭐️ 7.5/10
17. [Samsung Debuts 1,100 Hz QD-OLED Panel at CES 2027](#item-17) ⭐️ 7.5/10
18. [Mexico's AI server exports surpass vehicle exports for first time](#item-18) ⭐️ 7.5/10
19. [Jeff Geerling runs macOS 27 on 128-core ARM PC with AMD GPU](#item-19) ⭐️ 6.5/10
20. [PlayStation Updates Privacy Policy to Allow Sony AI Training on User Data](#item-20) ⭐️ 6.5/10

---

<a id="item-1"></a>
## [Lava Security Uncover Zero-Day Breach in Ansible Galaxy](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Lava Security identified a zero-day exploit that compromised Ansible's official Galaxy registry starting in early December. Organizations that downloaded collections after December 7 are advised to verify integrity and assess potential supply chain contamination. This supply chain breach impacts DevOps environments worldwide, highlighting the vulnerability of central package registries and accelerating the move toward self-hosted infrastructure. The incident underscores how AI is expanding the attack surface for sophisticated security threats. The attack specifically targeted the Ansible Galaxy ecosystem, forcing users to cross-reference their installed collections, versions, and source paths against the compromised registry. Technical users are now checking for tampered content and reverting to trusted mirrors.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible Galaxy is a central public repository that developers use to share and download automated configuration scripts known as roles and collections. Software supply chain attacks exploit these trusted distribution channels by inserting malicious code into legitimate updates, making detection extremely difficult for downstream users.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://blog.gitguardian.com/protecting-your-software-supply-chain-understanding-typosquatting-and-dependency-confusion-attacks/">Protecting Your Software Supply Chain : Understanding Typosquatting...</a></li>
<li><a href="https://nhimg.org/articles/npm-supply-chain-attacks-show-how-phishing-scales-into-production/">NPM supply chain attacks show how phishing scales into production</a></li>

</ul>
</details>

**Discussion**: Community members are drawing parallels between the threat of AI-enabled breaches and the invention of the airplane, suggesting that traditional two-dimensional security controls are now being bypassed in a three-dimensional space. Others are discussing the increased risks of public outages and advocating for minimal network exposure through VPNs.

**Tags**: `#supply-chain-security`, `#ansible`, `#devsecops`, `#ai-security`, `#breach`

---

<a id="item-2"></a>
## [OpenSSH 10.7 releases major post-quantum security updates](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 was released with an unprecedented volume of security bug fixes and formal post-quantum cryptographic measures. The update significantly enhances remote access hardening by addressing vulnerabilities in classical cryptography. As OpenSSH is a fundamental component of global secure remote access, this release significantly mitigates the risk of 'store now, decrypt later' attacks by future quantum computers. It sets a new industry standard for secure communications. In just 2.5 months, more changes were committed to this release than in all of 2025, reflecting a major shift in the project's development velocity and focus. The release includes an "openssh-pq" variant that is being distributed via a Personal Package Archive (PPA) for Ubuntu systems.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**Background**: Post-quantum cryptography (PQC) is a group of algorithms designed to resist attacks from quantum computers, which could break the classical elliptic-curve and finite-field mathematics currently used in SSH. While PQC has been supported since OpenSSH 9.0, 10.7 marks its first formal response to the evolving threat landscape.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH : Post - Quantum Cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>

</ul>
</details>

**Discussion**: Community members praised the removal of compression features, noting it eliminates a significant cryptographic security flaw. There is also excitement about Ubuntu's post-quantum PPA, though concerns remain about the long timeline required for the entire ecosystem to upgrade.

**Tags**: `#OpenSSH`, `#Post-Quantum Cryptography`, `#Security`, `#Linux`, `#Network Security`

---

<a id="item-3"></a>
## [Integrating post-quantum cryptography into the hardware root of trust during the design cycle](https://semiwiki.com/security/377704-post-quantum-cryptography-in-the-hardware-root-of-trust/) ⭐️ 9.0/10

An article published on SemiWiki argues that post-quantum cryptography (PQC) must be integrated into the hardware root of trust during the current semiconductor design cycle. The argument aligns with new U.S. government guidance issued in December 2026 that calls for an accelerated migration to post-quantum algorithms. This is a critical constraint because the hardware root of trust is the foundation of a system's security and cannot be patched or replaced after the chip has shipped. Hardware architects who neglect this integration will have a non-fixable security vulnerability on their products for the device's entire lifespan. The hardware root of trust is typically implemented as a dedicated physical boundary, such as a Hardware Security Module (HSM) or Trusted Platform Module (TPM), that handles secure key generation and storage. The article emphasizes that this architectural decision belongs to silicon designs that are currently in progress.

rss · SemiWiki · Dec 28, 18:00

**Background**: A hardware root of trust is a secure foundation on which all safe operations of a computing system depend. Post-quantum cryptography (PQC) refers to encryption algorithms based on math problems that are difficult for both conventional and quantum computers to solve, such as the lattice-based ML-KEM and ML-DSA algorithms. NIST and other standardization bodies are currently transitioning standards from classical methods like RSA to these new PQC standards.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AUYpBKbghjXgazLs_AGI7LPdq45tZxeiqTbcsVWXgCnuf2-SjB-8hD45KoNGYGbv8DL2ehm8f0_LmA4MnlU-3QR7A_MpfyMRFwXjsgTWXyYp3L6zYe7TiaDs8ySKdnAtcvahyCLDvyAxPvKZ7Zrscxn0r7YpqffiXr2PCQWEkN6vH_5QyikIJIuOYCVn1gSEDZSxsMeme4iSu6zdSHU5Aju78G_xGwU">Hardware Root of Trust: Everything you need to know - Rambus</a></li>

</ul>
</details>

**Tags**: `#Post-Quantum Cryptography`, `#Hardware Security`, `#Root of Trust`, `#Cryptography`, `#Semiconductor Design`

---

<a id="item-4"></a>
## [US AI Chip Export Restrictions to Pass via Veto-Proof Majority](https://www.tomshardware.com/tech-industry/artificial-intelligence/donald-trump-says-he-wont-sign-or-veto-new-ai-chip-restrictions-on-china-but-its-set-to-become-law-anyway-bundled-ai-legislation-will-pass-in-2027-with-veto-proof-majority) ⭐️ 8.5/10

Despite President Trump's refusal to sign or veto, the AI Overwatch, Chip Security, and MATCH Acts are expected to become law in 2027 through a veto-proof congressional majority. This development removes presidential uncertainty and ensures strict new export controls on advanced AI chips to China and military equipment for allies will proceed regardless of executive opposition. The bills require licensing for advanced chip exports, mandate location tracking to prevent smuggling to unauthorized countries, and aim to level the playing field for US and allied semiconductor manufacturing equipment.

rss · Tom's Hardware · Dec 28, 18:38

**Background**: The AI Overwatch Act treats advanced AI chips as strategically sensitive goods requiring congressional oversight. The Chip Security Act requires manufacturers to implement technical measures to prevent smuggling, while the MATCH Act focuses on uniform export controls for semiconductor manufacturing equipment.

<details><summary>References</summary>
<ul>
<li><a href="https://grokipedia.com/page/AI_OVERWATCH_Act">AI OVERWATCH Act</a></li>
<li><a href="https://grokipedia.com/page/Chip_Security_Act">Chip Security Act</a></li>

</ul>
</details>

**Tags**: `#Geopolitics`, `#AI`, `#Semiconductors`, `#Export Controls`, `#Policy`

---

<a id="item-5"></a>
## [China Unveils 81-Article AI Law Unifying Global and Domestic Standards](https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017) ⭐️ 8.5/10

China's top legislators have initiated the review of a comprehensive, 81-article AI law that consolidates fragmented regulations into a single framework. The draft introduces tiered safety standards applicable to both domestic and foreign entities and establishes a dedicated oversight body for the industry. As a global tech superpower, China's first unified legislation for AI will significantly influence international regulatory trends and the global AI ecosystem. The law sets a precedent for how major economies might structure their artificial intelligence safety standards in the near future. The draft spans six chapters and 81 articles, categorizing AI systems into different tiers and classes to dictate varying levels of compliance. A key feature of the draft is its inclusion of special regulations for 'key AI' and provisions for international cooperation.

rss · Tom's Hardware · Dec 28, 18:00

**Background**: China has previously regulated AI through a patchwork of sector-specific guidelines, which the new legislation aims to unify into a single legal code. Establishing a dedicated oversight body is a major shift from the previous fragmented regulatory landscape, providing a centralized authority for AI governance.

**Tags**: `#AI Regulation`, `#China`, `#Artificial Intelligence`, `#Law & Policy`, `#AI Safety`

---

<a id="item-6"></a>
## [SK hynix starts HBM4E mass production ahead of rival Samsung](https://www.tomshardware.com/pc-components/dram/sk-hynix-starts-hbm4e-mass-production-months-ahead-of-samsungs-reported-march-target-32gb-stacks-use-eight-dram-dies-instead-of-12-as-ai-chipmakers-chase-supply) ⭐️ 8.5/10

SK hynix has begun mass production of its 8-high 32GB HBM4E memory stacks, which use eight DRAM dies to deliver roughly 16 Gbps pin speeds and 20% better power efficiency. This launch comes months ahead of Samsung's reported mass-production target for March of next year. HBM4E is the critical next-generation memory standard required for future advanced AI accelerators, making early mass production a major strategic milestone. This move allows SK hynix to secure its position in the AI chip supply chain and gain a competitive edge over Samsung by offering high-bandwidth memory to key AI chipmakers earlier. The new 32GB 8-high version uses eight DRAM dies instead of the 12-high 48GB stacks that both companies initially designed, specifically targeting the needs of current AI chips. Technologically, it employs 32Gb 1c DRAM, a 12nm base die, and Advanced MR-MUF packaging to boost performance and manufacturability.

rss · Tom's Hardware · Dec 28, 13:10

**Background**: High Bandwidth Memory (HBM) is a specialized computer memory interface designed for 3D-stacked synchronous dynamic random-access memory, which is essential for powering large AI workloads. Memory bandwidth is often the primary bottleneck for modern artificial intelligence chips, driving intense competition among suppliers to increase both data speed and power efficiency for each generation of HBM.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/High_Bandwidth_Memory">High Bandwidth Memory - Wikipedia</a></li>
<li><a href="https://themodelpress.com/explainers/hbm-memory">HBM memory: HBM3 vs HBM3E vs HBM4 specs and bandwidth</a></li>
<li><a href="https://www.jedec.org/standards-documents/docs/jesd270-4a">High Bandwidth Memory (HBM4) DRAM | JEDEC</a></li>

</ul>
</details>

**Tags**: `#SK hynix`, `#HBM4E`, `#AI Hardware`, `#Semiconductor Industry`, `#Samsung`

---

<a id="item-7"></a>
## [Linux man-pages project ends maintenance due to funding shortfall](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The official Linux man-pages project, which provides essential reference documentation for system calls and kernel interfaces, is no longer being actively maintained due to a lack of funding.
This decision has led to the discontinuation of updates for a foundational component of the Linux ecosystem. Man pages are critical reference materials for developers and sysadmins, so their stagnation may lead to outdated information and increased reliance on alternative sources.
This event highlights the sustainability challenges facing critical open-source infrastructure that lacks institutional backing. The man-pages project was previously maintained by Michael Kerrisk from 2004 to 2021, a period during which it underwent significant professional development.
Its cessation represents a loss of a long-standing, expertly curated resource in the Linux documentation landscape.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: Man pages, short for manual pages, are concise reference documents describing how to use commands, system calls, and files on Unix and Linux systems.
They are typically accessed via the man command and are stored in directories like /usr/share/man, organized into sections based on their content type, such as user commands, system calls, and file formats.

<details><summary>References</summary>
<ul>
<li><a href="https://benchlm.ai/coding">Best LLM for Coding (December 2026): SWE-bench... | BenchLM. ai</a></li>
<li><a href="https://documentation.ai/">Documentation . AI - AI Documentation and Knowledge Platform</a></li>

</ul>
</details>

**Discussion**: Commenters express concern about the loss of this resource and the broader sustainability of volunteer-maintained projects, with one user emphasizing that "if you want it maintained, maintain it." 
There is also discussion on the impact of AI on technical writing roles, with some noting that documentation engineers are facing job displacement, while others view LLMs as tools that can help ease the writing burden.

**Tags**: `#Linux`, `#Open Source`, `#Technical Documentation`, `#AI`, `#Community`

---

<a id="item-8"></a>
## [Anthropic disables hidden telemetry component in Claude Desktop](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 8.0/10

Anthropic disabled Umber Finch, a hidden encrypted telemetry component bundled in Claude Desktop that generated 136-field reports on system hardware, network, and input data. The company stated the component was a test to detect account farms and resellers but has not fully clarified the scope of data collected. This incident raises significant concerns about software transparency and user trust in major AI platforms, as undisclosed encrypted executables resemble trojan-like behavior and could violate privacy regulations. The debate highlights the need for clear disclosure standards regarding telemetry in AI development tools. According to reports, the encrypted component remained in Claude Desktop version 20.3155.1 even after the test was reportedly discontinued. A GitHub repository was created to allow users to check if the trojan-like component ran on their specific devices.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**Background**: In computing, a trojan horse is a type of software that disguises itself as a normal program to trick users into executing it, often to collect data or grant remote access. Telemetry refers to the automatic transmission of system performance or usage data from a device to a central server for monitoring and analysis.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Trojan_horse_(computing)">Trojan horse (computing) - Wikipedia</a></li>
<li><a href="https://www.security.org/antivirus/trojan/">What Is a Trojan Horse Virus & How Do You Get Rid of It?</a></li>

</ul>
</details>

**Discussion**: Community reactions were largely critical, with users accusing Anthropic of deploying spyware and predicting potential legal penalties from the EU. However, some technical users questioned the severity, arguing that such data collection is functionally similar to standard call-home telemetry found in many applications.

**Tags**: `#AI Security`, `#Privacy`, `#Malware`, `#Anthropic`, `#Cybersecurity`

---

<a id="item-9"></a>
## [DeepSeek Engineer Shares First-Person Insights on R1 and China's AI Landscape](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 8.0/10

A DeepSeek engineer published a reflective essay providing a rare first-person account of the cultural and technical challenges involved in developing open-source large language models in China. The piece highlights the philosophical and engineering realities behind the creation of DeepSeek-R1, a model known for leveraging reinforcement learning to enhance reasoning. This essay offers valuable context for understanding the diverging development philosophies between Chinese and Western AI labs, moving beyond benchmark scores to humanize the engineering process. It sheds light on how open-source models are reshaping the AI landscape and the specific cultural nuances that drive innovation in China. Community feedback noted specific translation nuances in the original Chinese text, such as the use of the word 'illusion' to describe a 'golden age.' Technically, DeepSeek-R1 is built upon the DeepSeek-V3 foundation and utilizes reinforcement learning to incentivize reasoning capabilities without relying on human-annotated demonstrations.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**Background**: DeepSeek is a leading Chinese AI company that has gained global attention for its cost-effective and high-performance open-source models. Unlike many US competitors that maintain closed-source ecosystems, DeepSeek has embraced open licensing, which has sparked significant discussion about the future of AI accessibility and the balance between corporate control and community development.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2501.12948">[2501.12948] DeepSeek-R1: Incentivizing Reasoning Capability ... DeepSeek-R1: Technical Overview of its Architecture and ... DeepSeek-R1 incentivizes reasoning in LLMs through ... DeepSeek-R1 incentivizes reasoning in LLMs through ... - Nature DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via ... (PDF) Highlighting DeepSeek-R1: Architecture, Features and ...</a></li>
<li><a href="https://www.geeksforgeeks.org/artificial-intelligence/deepseek-r1-technical-overview-of-its-architecture-and-innovations/">DeepSeek-R1: Technical Overview of its Architecture and ...</a></li>

</ul>
</details>

**Discussion**: The discussion highlighted a strong preference for open-source models that empower individual workers and reduce reliance on large data centers. Many readers contrasted the engineer's grounded perspective with more controversial statements from other AI labs, while others focused on the linguistic nuances lost in translation.

**Tags**: `#AI`, `#DeepSeek`, `#LLM`, `#China Tech`, `#Engineering Culture`

---

<a id="item-10"></a>
## [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A 40C3 talk presentation and analysis of a security vulnerability in SpaceX Starlink user terminals, highlighting the company's rapid patching and bounty response.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**Tags**: `#cybersecurity`, `#hardware-hacking`, `#starlink`, `#iot`, `#responsible-disclosure`

---

<a id="item-11"></a>
## [China’s AI Agents Take on Chip Verification, Challenging U.S. EDA Dominance](https://semiwiki.com/eda/377848-chinas-ai-agents-take-on-chip-verification-challenging-u-s-eda-dominance/) ⭐️ 8.0/10

The article explores how Chinese AI agents are being utilized to challenge the dominance of U.S. EDA software in chip verification, highlighting the importance of this area through historical examples of costly hardware bugs.

rss · SemiWiki · Dec 28, 16:00

**Tags**: `#AI Agents`, `#EDA`, `#Semiconductors`, `#Geopolitics`, `#Hardware Verification`

---

<a id="item-12"></a>
## [Moore's Law as a Framework for AI Infrastructure Capital Economics](https://www.eetimes.com/from-silicon-fabs-to-ai-factories-moores-law-and-the-economics-of-capital-replacement/) ⭐️ 8.0/10

EE Times published an article exploring how historical semiconductor capital replacement cycles driven by Moore's Law provide a framework for understanding AI factory economics. The analysis applies concepts of hardware depreciation and capital productivity to modern AI infrastructure. This analysis is significant because it connects established semiconductor manufacturing patterns to the current trillion-dollar AI infrastructure investment cycle. It offers a structured economic perspective for understanding the rapid depreciation and replacement cycles of AI hardware. The core economic insight is that AI-specific computing hardware, like semiconductors, becomes competitively disadvantaged within a short timeframe, forcing rapid capital replacement. Supporting infrastructure such as power and cooling systems maintains a much longer economic useful life than the compute equipment.

rss · EE Times · Dec 28, 09:15

**Background**: Moore's Law is the observation that the number of transistors in an integrated circuit doubles about every two years with minimal increase in cost, driving the need for frequent semiconductor fab upgrades. In contrast, modern AI factories face 'depreciation problems' where physical buildings last decades but the internal computing equipment becomes economically obsolete much faster.

<details><summary>References</summary>
<ul>
<li><a href="https://www.eetimes.com/from-silicon-fabs-to-ai-factories-moores-law-and-the-economics-of-capital-replacement/">From Silicon Fabs to AI Factories: Moore’s Law and the ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Moore's_law">Moore's law - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI Infrastructure`, `#Economics`, `#Moore's Law`, `#Hardware`, `#Capital Investment`

---

<a id="item-13"></a>
## [Intel Remains ASML's Primary High-NA EUV Buyer Through 2029](https://www.techpowerup.com/356200/intel-to-remain-the-biggest-buyer-of-high-na-euv-systems-through-2029) ⭐️ 7.5/10

Intel is projected to remain ASML's largest customer for High-NA EUV lithography systems through 2029, with a total delivery schedule of eight machines supporting its advanced process roadmap. This includes four already delivered systems and four additional units scheduled for installation at Ohio and Oregon fabs by Q3 2029. Intel's status as the primary buyer of High-NA EUV tools validates the technology's readiness for volume production and directly impacts ASML's revenue trajectory. It signals that High-NA EUV will be integrated across multiple generations of Intel's manufacturing processes, from 18A to 10A, fundamentally advancing semiconductor scaling. The delivery schedule spans from Q4 2024 to Q3 2029, covering specific equipment versions like the EXE:5000, EXE:5200B, EXE:5200C, and EXE:5200D for different facility phases. Intel currently uses these tools for 18A process development and 14A trials, with future allocations dedicated to 14A volume production and 10A node development.

rss · TechPowerUp News · Dec 28, 19:25

**Background**: High-NA EUV is the next generation of lithography technology, featuring a higher numerical aperture that enables the printing of smaller structures (less than 10 nm) with single-exposure precision. Unlike current Low-NA EUV systems, High-NA tools require significant fab modifications and are currently being tested by leading chipmakers to push the limits of Moore's Law.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2_nm_process">2 nm process - Wikipedia</a></li>
<li><a href="https://www.duckittech.com/news/asml-high-na-euv-enters-volume-production-with-intel-panther-lake">ASML High NA EUV Enters Intel 18 A Volume... — Duck-IT Tech News</a></li>

</ul>
</details>

**Tags**: `#Semiconductors`, `#EUV Lithography`, `#Intel`, `#ASML`, `#Manufacturing`

---

<a id="item-14"></a>
## [Jailbroken Nintendo Switch 2 Runs Dark Souls III via Unofficial Steam Client](https://www.techpowerup.com/356174/jailbroken-nintendo-switch-2-runs-dark-souls-iii-through-an-unofficial-steam-client) ⭐️ 7.5/10

Developer Marcus Andre released Steamgrator, an unofficial client that allows a jailbroken Nintendo Switch 2 to run local PC Steam games like Dark Souls III using Wine and FEX emulation. The demo video shows Dark Souls III running at approximately 27 to 29 FPS on the handheld device. This milestone demonstrates a novel technical approach to running x86 PC games on ARM-based Nintendo hardware, significantly expanding the capabilities of the jailbroken Switch 2 for enthusiasts. It validates the viability of complex toolchains like Wine and FEX on the new console's NVIDIA chip. The toolchain relies on a separate port of Valve's Wine and FEX for translating x86 code; the developer warns that games requiring up to 3 GB of RAM should work reliably, but heavier titles may cause crashes. The original software-only jailbreak has reportedly been patched by firmware 23.5.0, limiting the number of users who can currently try this.

rss · TechPowerUp News · Dec 27, 23:36

**Background**: Wine is a compatibility layer that allows Windows applications to run on Unix-like operating systems by translating system calls. FEX is a usermode emulator that runs x86 binaries on ARM64 Linux devices. The Nintendo Switch 2 runs on an NVIDIA Arm-based chip, which can be paired with these tools to execute non-native PC games locally on the hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://fex-emu.com/">FEX -Emu – A fast linux usermode x86 and x86-64 emulator</a></li>
<li><a href="https://linuxvox.com/blog/run-windows-games-linux/">Running Windows Games on Linux: A Comprehensive Guide</a></li>
<li><a href="https://www.wikihow.com/Can-Linux-Run-Exe">Can Linux Run EXE Files? How to Run Windows Software in Wine</a></li>

</ul>
</details>

**Tags**: `#Hardware-Hacking`, `#Nintendo-Switch`, `#Emulation`, `#Steam`, `#Wine`

---

<a id="item-15"></a>
## [Huawei patents 6X multipatterning for EUV-free advanced chips](https://www.tomshardware.com/tech-industry/semiconductors/huaweis-patent-suggests-a-sanctions-swerving-path-to-1-4nm-class-chip-interconnects-without-euv-even-dry-duv-scanners-could-theoretically-do-the-job-though-overlay-limits-and-yields-loom-large) ⭐️ 7.5/10

Huawei has filed a patent outlining a theoretical approach to achieving 1.4nm-class chip interconnects using 6X multiple patterning with DUV scanners, specifically bypassing the need for EUV lithography. Analysts suggest this could even be accomplished using dry ArF scanners, though practical feasibility is highly questionable. This development represents a significant strategic workaround for China's semiconductor industry, allowing it to potentially advance node densities despite US export restrictions on EUV technology. It highlights the intense efforts to circumvent sanctions through alternative lithography methods and their severe practical limitations. The primary technical hurdles for this 6X multipatterning approach are severe overlay errors and drastically reduced yields. Overlay errors between masks are a major yield limiter in advanced multipatterning nodes, and stacking six exposures makes precise alignment exponentially more difficult.

rss · Tom's Hardware · Dec 28, 14:30

**Background**: Extreme ultraviolet (EUV) lithography uses a 13.5 nm wavelength to print finer patterns, while deep ultraviolet (DUV) uses longer wavelengths that are restricted to a maximum number of exposure steps. Multiple patterning is a technique where a single layer is printed multiple times to achieve finer feature densities, but each additional exposure increases complexity, cost, and the risk of alignment failures.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Multiple_patterning">Multiple patterning - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/overlay_control">Overlay control — Grokipedia</a></li>

</ul>
</details>

**Tags**: `#Semiconductors`, `#Lithography`, `#Huawei`, `#Geopolitics`, `#Hardware`

---

<a id="item-16"></a>
## [Megaspeed Charged in Singapore Over Alleged $162 Million Nvidia AI Server Smuggling](https://www.tomshardware.com/tech-industry/big-tech/singapore-charges-former-nvidia-customer-megaspeed-over-usd162-million-ai-server-smuggling-conspiracy-embattled-firm-faces-fines-up-to-twice-the-alleged-fraud-proceeds) ⭐️ 7.5/10

Singapore has charged Megaspeed, a former Nvidia customer, and five individuals for allegedly conspiring to smuggle 576 AI servers worth $161.84 million. The case hearings were postponed until February 22nd, 2026. This prosecution highlights the escalating tension surrounding hardware export controls, particularly as Singapore targets businesses violating or circumventing foreign export controls on advanced AI technologies. It serves as a strong warning to the tech industry about the severe legal risks of non-compliance in global supply chains. The alleged scheme involved using front companies to finance and arrange shipments, with suspects facing fines of up to twice the alleged fraud proceeds. Megaspeed has also been linked in media reports to a broader $2.5 billion server smuggling case involving suspected espionage.

rss · Tom's Hardware · Dec 28, 13:28

**Background**: Nvidia recently expanded its national security and export control compliance programs to strengthen oversight of its technology's global deployment. Singapore actively enforces strategic goods control, imposing substantial penalties for both strategic goods offences and sanctions breaches to protect the integrity of its trade.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/big-tech/singapore-charges-former-nvidia-customer-megaspeed-over-usd162-million-ai-server-smuggling-conspiracy-embattled-firm-faces-fines-up-to-twice-the-alleged-fraud-proceeds">Singapore charges former Nvidia customer Megaspeed over $162...</a></li>
<li><a href="https://www.voiceofemirates.com/en/science-and-tech/2026/12/28/singapore-accuses-megaspeed-of-transporting-nvidia-servers-worth-160-million/">Singapore and the smuggling of servers worth $160 million</a></li>
<li><a href="https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs">NVIDIA Announces Expanded National Security and Export ...</a></li>

</ul>
</details>

**Tags**: `#AI Hardware`, `#Nvidia`, `#Export Controls`, `#Legal`, `#Tech Industry`

---

<a id="item-17"></a>
## [Samsung Debuts 1,100 Hz QD-OLED Panel at CES 2027](https://www.tomshardware.com/monitors/samsung-preps-first-1-100-hz-qd-oled-panel-for-ces-2027-new-lineup-also-includes-5k-and-ultrawide-displays) ⭐️ 7.5/10

Samsung is preparing to unveil a 27-inch QD-OLED monitor with a first-of-its-kind 1,100 Hz refresh rate at CES 2027. The company will also introduce a 31.5-inch 5K display featuring 14.75 million pixels and new anti-reflection technology for office monitors. This breakthrough shatters existing OLED speed limits, significantly impacting high-end gaming monitors by offering unprecedented motion clarity. It positions Samsung as a leader in advanced display technologies ahead of the CES 2027 event. The new panel supports dual refresh modes, allowing users to switch between 600 Hz and the new 1,100 Hz standard. The 5K model specifically uses the 5120 × 2880 resolution standard, which is highly valued for its high pixel density on macOS systems.

rss · Tom's Hardware · Dec 28, 12:50

**Background**: QD-OLED is a hybrid display technology that combines the high contrast of OLED with the brightness and color accuracy of quantum dots. Refresh rate refers to how many times per second a display updates its image, and 1,100 Hz is a massive leap from typical standards. 5K resolution, commonly 5120 × 2880, offers much higher pixel density than standard 4K monitors, making it popular for professional design work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techpowerup.com/356155/samsung-display-to-unveil-the-first-1-100hz-qd-oled-for-monitors-at-ces-2027">Samsung Display to Unveil the First 1,100Hz QD-OLED for ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/5K_resolution">5K resolution - Wikipedia</a></li>
<li><a href="https://www.digitaltrends.com/home-theater/qd-oled-hybrid-display-technology-fully-explained/">What is QD-OLED? The hybrid TV tech fully explained</a></li>

</ul>
</details>

**Tags**: `#display-technology`, `#QD-OLED`, `#CES-2027`, `#monitors`, `#hardware`

---

<a id="item-18"></a>
## [Mexico's AI server exports surpass vehicle exports for first time](https://www.tomshardware.com/tech-industry/manufacturing/mexicos-ai-server-exports-surpass-vehicles-for-the-first-time-as-us-shipments-surge-over-30-percent-exports-to-us-hit-record-highs-as-mexico-doubles-down-on-server-assembly) ⭐️ 7.5/10

Mexico's AI server exports have officially overtaken vehicle exports for the first time, with US-bound shipments surging over 30%. This milestone is driven by a new wave of foreign investment in server assembly and design, particularly in Guadalajara, which is hosting facilities for major tech companies. This marks a structural shift in the global AI supply chain, as Mexico transitions from a traditional vehicle-exporting economy to a critical hub for AI hardware assembly and validation. It reflects the broader trend of reshoring and diversifying tech manufacturing away from East Asia to mitigate geopolitical and logistical risks. Computer equipment exports in Mexico have jumped more than threefold in the first nine months of 2026 compared to the same period in 2025. The growth is supported by the US government's push to reduce reliance on China and Taiwan for chips, along with favorable trade agreements.

rss · Tom's Hardware · Dec 28, 12:30

**Background**: Mexico has historically been a top exporter of vehicles to the United States, but the AI boom has driven massive investment in data center hardware. Cities like Guadalajara are emerging as semiconductor design and validation hubs, with companies like Intel and Micron establishing facilities there to leverage Mexico's strategic location and trade agreements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.semafor.com/article/12/02/2026/mexicos-role-in-the-ai-supply-chain-grows-as-tech-exports-surge">Mexico’s role in the AI supply chain grows as tech exports ...</a></li>
<li><a href="https://mexiconewsdaily.com/nearshoring-in-mexico/micron-technology-micro-chip-factory-mexico/">Micron Technology announces microchip factory in Mexico</a></li>

</ul>
</details>

**Tags**: `#AI Hardware`, `#Supply Chain`, `#Manufacturing`, `#Economics`, `#Infrastructure`

---

<a id="item-19"></a>
## [Jeff Geerling runs macOS 27 on 128-core ARM PC with AMD GPU](https://www.techpowerup.com/356178/modder-runs-macos-27-on-a-128-core-arm-pc-with-a-radeon-rx-9070-xt) ⭐️ 6.5/10

Jeff Geerling successfully runs macOS 27 natively on a 128-core ARM workstation using the Ampere Altra Max CPU. He achieved this by applying three kernel patches to unlock all cores and using his open-source Windfall Metal driver for the Radeon RX 9070 XT GPU. This achievement demonstrates that macOS 27 can be adapted to non-Apple ARM hardware, challenging the notion that the latest macOS is exclusive to Apple's ecosystem. It opens up possibilities for high-core-count ARM servers to run Apple's operating system with discrete AMD graphics. The system scored 58% higher in Cinebench 2026 with 128 cores compared to 64, and the Radeon GPU yielded a 225,756-point score in Geekbench 7's Metal test, roughly four times the built-in M4 GPU. However, 3D support is still unfinished, and the project requires disabling System Integrity Protection (SIP).

rss · TechPowerUp News · Dec 28, 01:26

**Background**: macOS 27 recently dropped support for Intel-based Macs, which many interpreted as the end of the 'Hackintosh' era for non-Apple hardware. The Ampere Altra Max is a 128-core server CPU that originally targeted hyperscale cloud providers, while the System76 Thelio Astra is a workstation that utilizes this ARM architecture. The Windfall driver is a newly developed open-source Metal driver that enables AMD and Nvidia GPUs to function on macOS running on ARM.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://github.com/geerlingguy/windfall">GitHub - geerlingguy/windfall: A modern Metal AMD/Nvidia ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ampere_Computing">Ampere Computing - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#macOS`, `#ARM`, `#Hardware-Modding`, `#AMD`, `#Open-Source`

---

<a id="item-20"></a>
## [PlayStation Updates Privacy Policy to Allow Sony AI Training on User Data](https://www.techpowerup.com/356175/playstations-new-privacy-policy-lets-sony-train-ai-on-player-data) ⭐️ 6.5/10

PlayStation's updated privacy policy, effective September 29, explicitly permits Sony to use personal information, including gameplay recordings and messages, for developing and training artificial intelligence and machine learning models. This shift significantly impacts millions of PlayStation users by raising consent and data ownership questions, marking a critical juncture for consumer electronics companies integrating AI into gaming ecosystems. There is no dedicated opt-out specifically for AI training; users can only limit data to what Sony deems necessary for services, which may or may not include AI model development.

rss · TechPowerUp News · Dec 27, 23:58

**Background**: Sony has publicly highlighted its use of AI in PlayStation studios for quality assurance, 3D modeling, and animation, and has filed patents for predictive controller interfaces and adaptive game bosses. These initiatives suggest a broader corporate strategy to leverage data and AI to enhance the gaming experience.

**Tags**: `#Privacy`, `#AI/ML`, `#Policy`, `#Gaming`, `#Data Ethics`

---