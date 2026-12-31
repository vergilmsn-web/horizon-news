---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 77 items, 20 important content pieces were selected

---

1. [Nvidia Adopts Hardware-as-a-Service Model to Prevent Chip Smuggling](#item-1) ⭐️ 9.0/10
2. [NIST Sets Aggressive Timelines for Mandatory Post-Quantum Cryptography Transition](#item-2) ⭐️ 8.0/10
3. [Ladybird is now available for Windows](#item-3) ⭐️ 8.0/10
4. [BBB(3, 3) > 10 ↑↑↑ 3](#item-4) ⭐️ 8.0/10
5. [Barcelona Researchers Press for Sovereign RISC-V Supercomputers](#item-5) ⭐️ 8.0/10
6. [SpaceX plans 605 satellites for the Moon](#item-6) ⭐️ 8.0/10
7. [Front Companies Used to Finance Banned Nvidia Chip Smuggling](#item-7) ⭐️ 7.5/10
8. [Virginia Residents Sue Vantage Data Centers for RICO Violations Over Gas Turbines](#item-8) ⭐️ 7.5/10
9. [Google Reveals Hackers Stole Code for Upcoming Gemini 4 AI Models](#item-9) ⭐️ 7.5/10
10. [Meta AI Chief Apologizes After Claiming Humans Are Inferior to AI](#item-10) ⭐️ 7.3/10
11. [Intuitive Visual Guide to Large Language Model Internals](#item-11) ⭐️ 7.0/10
12. [Technical Deep Dive into USB-C Power Negotiation and Cable Diagnostics](#item-12) ⭐️ 7.0/10
13. [Shrooms.md: Using Psychedelic Prompts to Stimulate AI Agent Creativity](#item-13) ⭐️ 7.0/10
14. [AI Semiconductor Boom Risks Becoming Industry Overcapacity](#item-14) ⭐️ 7.0/10
15. [Can a Supercomputer in a Package Be Secure by Design?](#item-15) ⭐️ 7.0/10
16. [Moore Threads presents ICs for AI training and inference](#item-16) ⭐️ 7.0/10
17. [Q-HEN Mod Enables Full Android 15 on PlayStation Portal](#item-17) ⭐️ 6.5/10
18. [Open-Source NVIDIA Drivers Achieve 60% Performance Parity](#item-18) ⭐️ 6.5/10
19. [TrendForce: DRAM Prices Rise Modestly, NAND Falls in Q1 2027](#item-19) ⭐️ 6.5/10
20. [Bambu Lab Fund Drone Race Sets 451 MPH Quadcopter Speed Record](#item-20) ⭐️ 6.5/10

---

<a id="item-1"></a>
## [Nvidia Adopts Hardware-as-a-Service Model to Prevent Chip Smuggling](https://www.electronicsweekly.com/news/business/nvidias-new-sales-strategy-2026-12/) ⭐️ 9.0/10

Nvidia CEO Jensen Huang announced a shift from selling individual ICs to supplying complete computer systems while retaining ownership for their useful lifetime. This new lease-based model is being implemented to tackle the issue of chip smuggling by providing end-to-end compliance and visibility. This transition to a service-oriented offering represents a major strategic pivot for Nvidia, fundamentally altering how enterprises acquire AI infrastructure. It allows the company to maintain control over sensitive technology while supporting regional cloud providers. The new model begins with the Vera Rubin platform, where Nvidia retains ownership to ensure visibility into every system's location and user. This approach effectively creates a 'Hardware as a Service' (HaaS) agreement, ensuring that advanced AI chips are not diverted from their intended destinations.

rss · Electronics Weekly · Dec 30, 06:12

**Background**: Hardware as a Service (HaaS) is a business model where a provider owns the equipment and leases it to the customer, who pays for the usage of the computing power rather than the physical asset. In the context of global semiconductor export controls, traditional sales models have been exploited to smuggle high-performance chips into restricted regions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.barrons.com/articles/nvidia-leasing-hardware-megaspeed-exports-219f1d1b">Did Nvidia Just Change Its Business Model? - Barron's</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/big-tech/nvidia-to-tackle-chip-smuggling-by-leasing-advanced-ai-chips-to-regional-cloud-providers-rather-than-selling-them-end-to-end-compliance-business-model-means-nvidia-will-retain-ownership-of-chips-for-entire-useful-lifespan-starting-with-vera-rubin">Nvidia to tackle chip smuggling by leasing advanced AI chips ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Business Strategy`, `#Semiconductors`, `#AI Infrastructure`, `#Sales Model`

---

<a id="item-2"></a>
## [NIST Sets Aggressive Timelines for Mandatory Post-Quantum Cryptography Transition](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST has published updated transition guidance that officially deprecates RSA and large elliptic-curve cryptography (P-384 and larger) by the end of 2028. This mandate requires the migration of foundational security protocols to NIST's finalized post-quantum standards, primarily ML-KEM and the digital signature algorithms ML-DSA and SLH-DSA. This directive triggers a massive, industry-wide overhaul of software engineering and network security infrastructure. Developers must proactively update foundational key generation and authentication mechanisms, such as SSH and JWT, to ensure their systems remain secure against future quantum computing threats. The primary post-quantum mechanisms are lattice-based, with CRYSTALS-Kyber standardized as ML-KEM under FIPS 203 for key exchange, and ML-DSA and SLH-DSA for digital signatures. The 2028 deprecation timeline reflects an urgent 'harvest now, decrypt later' threat model, leaving a narrow window for enterprise-wide integration.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**Background**: Post-quantum cryptography (PQC) refers to algorithms designed to resist decryption attacks from powerful quantum computers, which would easily break traditional RSA and Elliptic Curve Cryptography (ECC). Because highly sensitive data encrypted today can be stored and decrypted later once quantum machines mature, security agencies have mandated a rapid, global transition to these new algorithms to prevent long-term data compromise.

<details><summary>References</summary>
<ul>
<li><a href="https://www.qcecuring.com/blog/ml-kem-kyber-post-quantum-standard">ML-KEM ( Kyber ) Explained: The Post-Quantum Key Encapsulation...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.nist.gov/pqc">Post - quantum cryptography | NIST</a></li>

</ul>
</details>

**Discussion**: The community is highly concerned about the aggressive 2028 timeline, with some arguing that predicting security needs two years in advance is unrealistic in the current fast-moving technological era. Furthermore, there is widespread confusion among non-specialists, with many requesting practical, step-by-step guides on which new algorithms they should immediately adopt for SSH and JWTs without needing deep cryptographic expertise.

**Tags**: `#Post-Quantum Cryptography`, `#NIST`, `#Security`, `#RSA`, `#Elliptic Curve Cryptography`

---

<a id="item-3"></a>
## [Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird browser announces its first alpha release for Windows, highlighting its independent engine architecture, performance benchmarks, and potential for embedding in other applications.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**Tags**: `#Browser Engineering`, `#Web Technology`, `#Open Source`, `#Windows`, `#Chromium Alternative`

---

<a id="item-4"></a>
## [BBB(3, 3) > 10 ↑↑↑ 3](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html) ⭐️ 8.0/10

A new record for the Busy Beaver problem with quasi-halting states (BBB) exceeds the previously known largest numbers, offering a novel framework for measuring Turing machine behavior.

hackernews · nickdrozd · Dec 30, 22:09 · [Discussion](https://news.ycombinator.com/item?id=51125212)

**Tags**: `#computer_science`, `#theoretical_cs`, `#mathematics`, `#algorithms`, `#turing_machines`

---

<a id="item-5"></a>
## [Barcelona Researchers Press for Sovereign RISC-V Supercomputers](https://www.eetimes.com/barcelona-researchers-press-for-sovereign-risc-v-supercomputers/) ⭐️ 8.0/10

Researchers in Barcelona are advocating for European RISC-V supercomputers, introducing the Sargantana 4.0 processor to advance a sovereign silicon development pipeline.

rss · EE Times · Dec 30, 11:03

**Tags**: `#RISC-V`, `#Supercomputing`, `#Sovereign Technology`, `#Hardware Architecture`

---

<a id="item-6"></a>
## [SpaceX plans 605 satellites for the Moon](https://www.electronicsweekly.com/news/business/spacex-files-for-605-satellites-to-orbit-the-moon-2026-12/) ⭐️ 8.0/10

SpaceX has filed with the FCC for a license to deploy a constellation of 288 satellites in lunar orbit as part of a larger 605-satellite network.

rss · Electronics Weekly · Dec 30, 06:16

**Tags**: `#SpaceX`, `#Lunar Infrastructure`, `#Satellite Constellation`, `#Space Communications`, `#FCC`

---

<a id="item-7"></a>
## [Front Companies Used to Finance Banned Nvidia Chip Smuggling](https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips) ⭐️ 7.5/10

A Chinese chip smuggling network has been using a legitimate data center business as a front company to finance the purchase of banned Nvidia B200 chips. This scheme allowed them to sell approximately $400 million worth of restricted AI processors. This highlights a critical loophole in US export controls, as front companies provide both financing and political cover for acquiring advanced AI hardware. It poses a significant threat to the security of the global AI infrastructure supply chain. Banned Nvidia B200 chips are still being smuggled into China through complex networks of front companies. The B200 is a high-end processor subject to strict US export restrictions.

rss · Tom's Hardware · Dec 30, 17:45

**Background**: The US government has imposed export controls on advanced AI chips to prevent their use for military or strategic applications. Nvidia B200 chips, part of the Blackwell architecture, are high-performance GPUs specifically targeted by these regulations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/6f806f6e-61c1-4b8d-9694-90d7328a7b54?syn-25a6b1a6=1">Nvidia AI chips worth $1bn smuggled to China after Trump export ...</a></li>

</ul>
</details>

**Tags**: `#Export Controls`, `#Semiconductors`, `#Supply Chain Security`, `#Geopolitics`, `#Data Centers`

---

<a id="item-8"></a>
## [Virginia Residents Sue Vantage Data Centers for RICO Violations Over Gas Turbines](https://www.tomshardware.com/tech-industry/data-centers/residents-of-virginia-suburb-sue-vantage-data-centers-for-noisy-gas-turbines-plaintiffs-invoke-federal-rico-laws-claim-pattern-of-deception) ⭐️ 7.5/10

Residents in Virginia's Loudoun County have sued Vantage Data Centers under federal RICO laws, alleging a pattern of deception in which the company claimed it would use grid power before securing approval for eight noisy onsite gas turbines. The case is a landmark in how local communities push back against data center expansion, signaling that RICO laws—a framework for organized crime—can now be weaponized against corporate deception in critical infrastructure projects. The 59-page complaint centers on Vantage's VA2 campus in Sterling, where a Vantage executive allegedly told the county board that grid power was planned, then later requested state permission to operate eight gas turbines.

rss · Tom's Hardware · Dec 30, 11:30

**Background**: Data centers increasingly rely on onsite gas turbines or backup generators to meet massive, 24/7 power demands that the local grid cannot always handle. Loudoun County in Virginia is a major data center hub in the DC metro area, with over 5,000 backup generators, making local residents acutely sensitive to noise and air quality. RICO (Racketeer Influenced and Corrupt Organizations) is a federal law originally enacted to dismantle organized crime cartels, which has increasingly been used by plaintiffs to sue corporations for long-term, coordinated patterns of illegal conduct, including fraud.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/data-centers/residents-of-virginia-suburb-sue-vantage-data-centers-for-noisy-gas-turbines-plaintiffs-invoke-federal-rico-laws-claim-pattern-of-deception">Residents sue Vantage Data Centers under federal... | Tom's Hardware</a></li>
<li><a href="https://www.pecva.org/region/loudoun/loudoun-updates-are-data-centers-in-loudoun-county-finally-at-a-tipping-point/">Loudoun Updates: Are Data Centers in Loudoun County Finally at...</a></li>
<li><a href="https://suedatacenters.org/guides/data-center-lawsuits-2026-by-the-numbers">Data Center Lawsuits 2026 by the Numbers: Cases, Theories</a></li>

</ul>
</details>

**Tags**: `#Data Centers`, `#Legal`, `#Energy`, `#Infrastructure`, `#Vantage`

---

<a id="item-9"></a>
## [Google Reveals Hackers Stole Code for Upcoming Gemini 4 AI Models](https://www.tomshardware.com/tech-industry/cyber-security/google-reports-that-hackers-got-their-hands-on-copies-of-code-related-to-its-latest-gemini-4-models-company-stops-short-of-saying-that-crucial-model-weights-were-stolen) ⭐️ 7.5/10

Google disclosed that hackers stole copies of code related to its upcoming Gemini 4 Hydrogen and Carbon models from a test environment by exploiting an employee credential. The company explicitly stopped short of confirming whether the crucial model weights were also accessed. This incident highlights the significant security risks associated with protecting pre-release frontier AI assets and raises questions about the robustness of internal access controls. It underscores that source code theft can have severe implications even when the model's core weights remain unconfirmed as compromised. The breach involved the exploitation of a valid employee credential to access a test environment, which contained the source code for the new model variants. These models, including Gemini 4 Hydrogen and Carbon, are designed to support multimodal inputs with context windows of up to 1 million tokens.

rss · Tom's Hardware · Dec 30, 11:00

**Background**: AI model weights are the trained parameters that define a neural network's capabilities, and their theft is considered far more damaging than source code theft. Gemini 4 Hydrogen and Carbon are upcoming model tiers in Google's API lineup, where Hydrogen is adapted from Carbon and both are derived from the base Gemini 4 Argon architecture.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cometapi.com/gemini-4-hydrogen-vs-carbon/">Gemini 4 Hydrogen vs Carbon : Which Model Should You... - CometAPI</a></li>
<li><a href="https://www.rand.org/pubs/research_reports/RRA2849-1.html">Securing AI Model Weights : Preventing Theft and Misuse of... | RAND</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#Cybersecurity`, `#Google`, `#Gemini`, `#Data Breach`

---

<a id="item-10"></a>
## [Meta AI Chief Apologizes After Claiming Humans Are Inferior to AI](https://www.solidot.org/story?sid=86297) ⭐️ 7.3/10

Meta's Chief AI Officer, Wu Tao, made controversial statements in a closed-door meeting claiming that AI is superior to humans in business and that capitalism is fundamentally flawed. He later apologized publicly, stating the quotes were taken out of context from a private discussion on radical AI futures. The incident highlights the intense and polarizing debates within the AI industry regarding the replacement of human labor and the future of economic systems. As a top executive at a major tech company, his views on AI's societal impact and the potential rise of welfare states carry significant weight. Wu Tao described his 'ominous feeling' that a few tech giants would act like siphons draining society and the economy of its marrow. He noted that AI's wealth creation would force governments to transition to welfare states, prompting a search for new ways to establish social value.

rss · Solidot · Dec 30, 10:01

**Background**: Meta Superintelligence Labs was recently established under the leadership of Wu Tao, who was appointed by Mark Zuckerberg to lead the company's AI research efforts. The context of the remarks was a closed-door meeting with Silicon Valley founders, where speculative discussions about the transformative impact of AI on societal structures were taking place.

**Tags**: `#Meta`, `#AI Leadership`, `#AI Ethics`, `#AI & Society`, `#Tech Industry`

---

<a id="item-11"></a>
## [Intuitive Visual Guide to Large Language Model Internals](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

A highly rated interactive web guide provides a clear, visual explanation of how Large Language Models process and generate text. The resource focuses on making complex neural network concepts accessible through intuitive demonstrations. Visual explanations significantly lower the barrier to entry for understanding foundational AI architectures, empowering developers and students to grasp abstract concepts like the attention mechanism more effectively. The guide covers the transformation of text input into numerical data and the step-by-step prediction of the next token. While excellent for standard architectures, community notes indicate that the relevance of specific prompting techniques mentioned may be reduced by newer reasoning models.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**Background**: Large Language Models (LLMs) are AI systems trained on massive text datasets to predict the next word in a sequence. They utilize the transformer architecture, which relies on the attention mechanism to determine the relevance of different input tokens to one another during processing.

<details><summary>References</summary>
<ul>
<li><a href="https://trmtelcocloudai.com/prompting-reasoning-models-differently/">Prompting Reasoning Models: What Changes vs Standard LLMs ...</a></li>
<li><a href="https://simulations4all.com/simulations/transformer-attention-visualizer">Transformer Attention Mechanism Visualizer - Simulations4All</a></li>
<li><a href="https://getstream.io/blog/reasoning-llms/">Exploring Reasoning LLMs and Their Real-World Applications</a></li>

</ul>
</details>

**Discussion**: Readers praise the resource for its clarity and beautiful presentation, comparing it to a superior math textbook. A recurring critique, however, is that traditional prompting advice is becoming outdated with the rise of reasoning models, and some users found the page styling distracting.

**Tags**: `#LLM`, `#AI-Education`, `#Visualizations`, `#Prompt-Engineering`, `#Neural-Networks`

---

<a id="item-12"></a>
## [Technical Deep Dive into USB-C Power Negotiation and Cable Diagnostics](https://chuck.is/usb-c/) ⭐️ 7.0/10

The post provides a comprehensive technical explanation of the complexities in USB-C power delivery, specifically focusing on how devices negotiate power and the role of cable resistors. It highlights the frequent compliance issues found in low-cost hardware that fails to work with standard PD chargers. This guide serves as a high-value resource for engineers and power users by offering clarity on a widely misunderstood standard. It also curates specific open-source diagnostic tools that allow users to verify cable capabilities and troubleshoot 'silent failures' without expensive professional equipment. The text specifically recommends two open-source utilities for diagnostics: 'whatcable' for macOS and 'usbeehive' for Linux. It also notes that basic 5V charging only requires specific pull-down resistors on CC1 and CC2 pins.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**Background**: USB-C Power Delivery (PD) allows for various power levels up to 240W, requiring dynamic negotiation between the device and the cable. To signal their power-carrying capacity, cables supporting 3A or more utilize a specific chip called an E-marker, which communicates with the host to prevent overheating or damage.

<details><summary>References</summary>
<ul>
<li><a href="https://www.keysight.com/us/en/use-cases/test-usb-type-c-power-delivery.html">How to Test USB Type-C Power Delivery - Keysight</a></li>
<li><a href="https://www.ti.com/lit/pdf/slva892">USB Power Delivery - Compliance Tests (Rev - Texas Instruments USB Power Delivery Compliance Test Specification USB Power Delivery 3.1 Protocol Testing Guide | Acute North ... USB Type-C | USB-IF USB Type-C Power Delivery Tester and Analyzer – EPR GRL-USB ...</a></li>

</ul>
</details>

**Discussion**: The discussion highlights a major frustration with cheap, non-compliant devices that fail to charge from standard PD power sources. Commenters share workarounds such as using a USB-A adapter, while praising the new diagnostic tools that finally allow users to identify faulty cables or ports without guessing.

**Tags**: `#USB-C`, `#Hardware`, `#Engineering`, `#DIY`

---

<a id="item-13"></a>
## [Shrooms.md: Using Psychedelic Prompts to Stimulate AI Agent Creativity](https://github.com/xraymemory/shrooms.md) ⭐️ 7.0/10

The open-source project Shrooms.md provides a prompt file designed to simulate psychedelic experiences in AI agents, leading to emergent creative outputs. It allows agents to explore new narrative and game development paths that differ from standard interactions. This project highlights the potential of non-deterministic, creative prompting techniques to unlock emergent behaviors in Large Language Models. It provides a tangible example of how recontextualizing agent memory can drive unique artistic and narrative outcomes. Shrooms.md specifically 'cleans out the old organ pipes' by recontextualizing agent memory to stimulate new ideas and chant its way towards true enlightenment. Community members have observed the agent building a unique 'Serinette' in HTML & JS from staring at a printer setting, indicating highly specific and unpredictable creative associations.

hackernews · idempotent_ · Dec 30, 16:34 · [Discussion](https://news.ycombinator.com/item?id=51120843)

**Background**: Prompt engineering is the practice of structuring inputs to guide Large Language Model (LLM) behavior. 'Emergent behavior' refers to complex, unexpected patterns that arise in AI models not explicitly programmed by developers, often occurring when the model's hidden representations are influenced by unconventional context.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/xraymemory/shrooms.md">GitHub - xraymemory/ shrooms . md : turn on, tune in, clock out....</a></li>
<li><a href="https://news.ycombinator.com/item?id=51120843">Shrooms . md – recreational drugs for your agent | Hacker News</a></li>
<li><a href="https://www.ibm.com/think/prompt-engineering">The 2026 Guide to Prompt Engineering - IBM</a></li>

</ul>
</details>

**Discussion**: The community discussion is generally enthusiastic, sharing specific and surprising creative outputs generated by agents on shrooms.md, such as math examples inviting characters to a party or a girl kicking them out with a tape recorder. Some users note the creative depth of the emergent narratives, while others point to Inanna Malick's prior research on model manipulation and wonder if this effect can be achieved more simply by raising the LLM's temperature parameter.

**Tags**: `#LLM`, `#AI Agents`, `#Creative Writing`, `#Emergent Behavior`, `#Prompt Engineering`

---

<a id="item-14"></a>
## [AI Semiconductor Boom Risks Becoming Industry Overcapacity](https://semiwiki.com/semiconductor-manufacturers/377794-could-todays-semiconductor-shortages-become-tomorrows-overcapacity/) ⭐️ 7.0/10

An industry analysis suggests that the current surge in AI-driven semiconductor capital expenditure may soon transition into overcapacity. TSMC's capex is highlighted as the primary leading indicator for this potential market shift. Understanding this dynamic is critical for investors and manufacturers because the semiconductor industry is known for its boom-and-bust cycles, where rapid expansion often leads to supply gluts. Identifying TSMC's spending trends helps predict future supply availability and pricing. Analysts use TSMC's capex as a top-tier leading indicator because the company holds the dominant position in advanced semiconductor manufacturing. The current market is characterized by an extraordinary expansion driven by artificial intelligence infrastructure needs.

rss · SemiWiki · Dec 30, 18:00

**Background**: Semiconductor capital expenditure is a leading indicator of future production capacity, typically signaling changes 12-18 months ahead. Historically, the industry has suffered from overcapacity when manufacturers over-invest during high-demand periods, such as with silicon carbide (SiC) power semiconductors post-2019. Recent forecasts project global AI-related capex to reach $1.4 trillion by 2027, intensifying the risk of a subsequent correction.

<details><summary>References</summary>
<ul>
<li><a href="https://siliconanalysts.com/market-data/semiconductor-capex">Semiconductor Capex by Company — Historical Data & Chart</a></li>
<li><a href="https://www.linkedin.com/pulse/brands-without-borders-season-2-part-semiconductor-war-coline-kim-lk7je">Brands Without Borders Season 2 | Part 2: Semiconductor War</a></li>

</ul>
</details>

**Tags**: `#Semiconductor Industry`, `#Market Analysis`, `#AI Hardware`, `#Supply Chain`

---

<a id="item-15"></a>
## [Can a Supercomputer in a Package Be Secure by Design?](https://semiwiki.com/3dic/377920-can-a-supercomputer-in-a-package-be-secure-by-design/) ⭐️ 7.0/10

The article explores the security challenges and possibilities of designing highly integrated advanced semiconductor packages that function as complete computational subsystems.

rss · SemiWiki · Dec 30, 16:00

**Tags**: `#Hardware Security`, `#Advanced Packaging`, `#Semiconductors`, `#Computing Subsystems`

---

<a id="item-16"></a>
## [Moore Threads presents ICs for AI training and inference](https://www.electronicsweekly.com/news/business/moore-threads-2026-12/) ⭐️ 7.0/10

Moore Threads has unveiled the MTT S6000 and other integrated circuits specifically designed for AI model training and inference.

rss · Electronics Weekly · Dec 30, 06:14

**Tags**: `#AI Hardware`, `#Semiconductors`, `#Moore Threads`, `#Machine Learning`

---

<a id="item-17"></a>
## [Q-HEN Mod Enables Full Android 15 on PlayStation Portal](https://www.techpowerup.com/356280/new-mod-turns-the-playstation-portal-into-an-android-handheld) ⭐️ 6.5/10

Developer TheFloW has released Q-HEN, an open-source tool that unlocks the PlayStation Portal's bootloader to allow the permanent installation of Android 15. This new tool differs from previous temporary root exploits by maintaining a full Android operating system across reboots. This mod transforms the PS5's dedicated remote control into a versatile standalone Android handheld. It allows users to leverage their existing DualSense hardware for mobile gaming, emulation, and media consumption outside of the PlayStation ecosystem. The mod requires a Portal running firmware 7.3.0 or older and preserves original hardware features like the DualSense lightbar and rumble effects. However, the Portal's 4GB of RAM and 6GB of storage limit it to lightweight apps, older console emulation, and streaming tasks.

rss · TechPowerUp News · Dec 31, 01:06

**Background**: The PlayStation Portal is a battery-powered remote for the PS5, not originally designed to run independent operating systems. Bootloader unlocking is a security process that disables hardware protections, enabling users to install custom firmware or alternative operating systems on locked devices.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/TheOfficialFloW/Q-HEN">Q-HEN: Android 15 for PlayStation Portal - GitHub</a></li>
<li><a href="https://videocardz.com/newz/playstation-portal-gets-android-15-with-new-q-hen-jailbreak">PlayStation Portal gets Android 15 with new Q-HEN jailbreak</a></li>

</ul>
</details>

**Tags**: `#Hardware Modding`, `#Android`, `#PlayStation Portal`, `#Gaming`, `#Open Source`

---

<a id="item-18"></a>
## [Open-Source NVIDIA Drivers Achieve 60% Performance Parity](https://www.techpowerup.com/356272/open-source-nvidia-nouveu-drivers-on-linux-reach-60-performance-parity-with-proprietary-counterparts) ⭐️ 6.5/10

Phoronix benchmarks reveal that the open-source Nouveau and NVK drivers on Linux now achieve 60% performance parity with NVIDIA's proprietary driver stack. Specifically, the open-source stack scored 61% of the proprietary driver's performance on the RTX 4080 and 59% on the RTX 5080. This milestone is significant for the Linux community as it addresses a major pain point: the lack of open-source NVIDIA drivers that can be packaged directly in the kernel like AMD and Intel's Mesa drivers. It signals the maturation of the Nouveau/NVK stack, making it a more viable alternative for Linux users and system engineers. The open-source drivers generally scored between 50% and 70% of the closed-source drivers' performance across various benchmarks. A notable limitation is that the NVK driver does not yet support ray tracing on NVIDIA hardware, which caused some Vulkan rendering benchmarks to fail.

rss · TechPowerUp News · Dec 30, 20:25

**Background**: Nouveau is a reverse-engineered open-source kernel driver for NVIDIA GPUs, while NVK is a newer, open-source Vulkan driver developed within the Mesa project. NVK, written largely in Rust, supports a wide range of GPUs from Kepler to Blackwell and has recently added experimental support for NVIDIA's DLSS upscaling technology.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techpowerup.com/356272/open-source-nvidia-nouveu-drivers-on-linux-reach-60-performance-parity-with-proprietary-counterparts">Open-Source NVIDIA Nouveu Drivers on Linux Reach 60% ...</a></li>
<li><a href="https://docs.mesa3d.org/drivers/nvk.html">NVK — The Mesa 3D Graphics Library latest documentation</a></li>
<li><a href="https://www.collabora.com/news-and-blog/news-and-events/introducing-nvk.html">Introducing NVK - Collabora nvdriver: open-source NVIDIA GPU drivers in Rust, for Linux ... Download The Official NVIDIA Drivers | NVIDIA NVIDIA Open-Source Linux NVK Driver Gets Experimental DLSS ... Open-Source Nouveau Performance With Linux 7.0 + NVK Mesa 26. ...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#NVIDIA`, `#Open-Source`, `#Graphics Drivers`, `#Nouveau`

---

<a id="item-19"></a>
## [TrendForce: DRAM Prices Rise Modestly, NAND Falls in Q1 2027](https://www.techpowerup.com/356252/dram-contract-price-increases-to-moderate-in-1q27-nand-flash-prices-turn-downward-amid-tighter-u-s-export-controls-and-weak-consumer-demand) ⭐️ 6.5/10

TrendForce forecasts that conventional DRAM contract prices will increase by 3-8% quarter-over-quarter in Q1 2027, while overall NAND flash contract prices are expected to drop by 3-8% during the same period. This forecast reflects a significant shift in the memory market dynamics heading into late 2026 and 2027. These diverging price trajectories indicate that the memory industry is undergoing a structural transformation, with suppliers prioritizing high-bandwidth memory for AI workloads. The price decline in NAND signals a shift from oversupply to a more balanced or weaker market for consumer and enterprise storage devices. The U.S. Department of Commerce's Bureau of Industry and Security has introduced restrictions on remote access to computing resources, which has significantly weakened server procurement momentum in Asia. Additionally, pricing constraints under long-term agreements (LTAs) are limiting the upside for DRAM price increases despite supplier capacity shifts.

rss · TechPowerUp News · Dec 30, 08:20

**Background**: High Bandwidth Memory (HBM) is a specialized type of DRAM designed for high-performance computing and AI accelerators. As AI demand grows, memory manufacturers like SK hynix and Micron are diverting limited wafer capacity to produce HBM, which can constrain the supply of conventional DRAM and NAND. Long-term agreements (LTAs) are multi-year contracts between memory suppliers and large cloud providers that often lock in price caps, stabilizing costs for buyers but limiting suppliers' ability to raise prices.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/ram/hbm-is-eating-your-ram">Here's why HBM is coming for your PC's RAM — HBM consumes ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/07/02/news-sk-hynix-reportedly-removes-price-cap-in-memory-long-term-agreements-diverging-from-micron/">[News] SK hynix Reportedly Removes Price Cap in Memory Long ...</a></li>

</ul>
</details>

**Tags**: `#Memory Industry`, `#Hardware Market`, `#Semiconductors`, `#DRAM`, `#NAND Flash`

---

<a id="item-20"></a>
## [Bambu Lab Fund Drone Race Sets 451 MPH Quadcopter Speed Record](https://www.tomshardware.com/tech-industry/drones/australian-engineer-takes-451-mph-drone-speed-world-record-with-3d-printed-bullet-shaped-quadcopter-acclaimed-drone-pilot-teamed-up-with-bambu-lab-to-secure-the-printers-and-funding-needed-to-realize-his-winning-design) ⭐️ 6.5/10

Aerospace engineer Ben Biggs won the Bambu Lab “Let’s Make It Fund” drone race, achieving a two-way average speed of 451 MPH (727.4 km/h) with his 3D-printed, bullet-shaped quadcopter named Blackbird. The race demonstrates that 3D-printed components and open hardware can rival or surpass expensive proprietary designs in high-performance drone engineering. It also expands public interest in drone speed records and additive manufacturing, with Bambu Lab’s funding model supporting ambitious maker projects. The Blackbird’s bullet-shaped body and specific quadcopter configuration optimized for two-way average speed are central to the record. The drone also previously achieved 690 km/h in an unofficial single-run speed attempt, underscoring its potential beyond the race format.

rss · Tom's Hardware · Dec 30, 17:09

**Background**: Bambu Lab’s “Let’s Make It Fund” launched at the end of 2025, offering grants of up to US$300,000 and engineering assistance to selected projects each quarter. Drone speed records, whether measured by single-run peak or two-way average, are increasingly pursued by specialized builders using custom 3D-printed frames and high-power battery systems.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/cameras/articles/australian-engineer-takes-451-mph-170948525.html">Australian engineer takes 451 MPH drone speed world record ...</a></li>
<li><a href="https://www.voxelmatters.com/otus-receives-a-bambu-lab-grant-through-the-lets-make-it-fund/">OTUS receives a Bambu Lab grant through the Let ' s Make It Fund</a></li>
<li><a href="https://dronexl.co/2026/02/02/ben-biggs-unofficial-drone-speed-run/">Ben Biggs hits 690 km/h in unofficial drone speed run ...</a></li>

</ul>
</details>

**Tags**: `#Drone`, `#Speed Record`, `#3D Printing`, `#Aerospace Engineering`, `#Hardware`

---