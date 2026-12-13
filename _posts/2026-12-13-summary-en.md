---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 46 items, 11 important content pieces were selected

---

1. [OpenAI Formalizes Proof of ABC Conjecture in Lean](#item-1) ⭐️ 10.0/10
2. [Critical WPA2/WPA3 Auth Bypass in MediaTek mt_wifi AP Drivers](#item-2) ⭐️ 9.0/10
3. [Seagate has sold out all of next year's HDD supply, keeps raising prices to test demand and still hasn't hit a price ceiling](#item-3) ⭐️ 8.5/10
4. [U.S. confirms it is testing orbital weapons in major policy reversal days after China's Shiyan-33 missile-intercept trial](#item-4) ⭐️ 8.5/10
5. [I found re-used images in Alzheimer's papers](#item-5) ⭐️ 8.0/10
6. [The extended Riemann hypothesis](#item-6) ⭐️ 8.0/10
7. [AI Hacking Agents Delayed by Video Game Traps in AWS Attacks](#item-7) ⭐️ 7.5/10
8. [Two-Thirds of Texas Data Centers Lack Customers, Raising Utility Cost Fears](#item-8) ⭐️ 7.5/10
9. [Safe-C Project Adds Compile-Time Memory Safety to Legacy C and C++ Codebases](#item-9) ⭐️ 7.0/10
10. [GitHub Repository Demonstrates EMFI Firmware Extraction from Bosch Smart Home Devices](#item-10) ⭐️ 7.0/10
11. [Microsoft Enhances PWA Discovery and Installation in Chromium Browsers](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI Formalizes Proof of ABC Conjecture in Lean](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI released a paper proving the abc conjecture and the extended Riemann Hypothesis, accompanied by a formalized proof in the Lean programming language. This resolves one of the most famous unsolved problems in number theory and validates the use of formal proof assistants in frontier mathematics. The Lean proof totals approximately 100,000 lines of code, with 27,000 lines dedicated to the abc conjecture and 70,000 to transcendence results.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, proposed by Oesterlé and Masser in 1985, is a fundamental conjecture in number theory that implies several other famous results. The extended Riemann Hypothesis generalizes the classical Riemann Hypothesis to all Dedekind zeta functions of algebraic number fields. Lean is a free, open-source proof assistant used to formalize mathematical theorems and verify their logical correctness.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The community noted the rapid timeline, as Levent Alpöge had announced independent Claude-assisted results three weeks prior. Users expressed frustration over Alpöge's pre-announcement without publication and highlighted the significant scale of the 100k LOC formalization.

**Tags**: `#Number Theory`, `#AI`, `#Proofs`, `#Lean`, `#Mathematics`

---

<a id="item-2"></a>
## [Critical WPA2/WPA3 Auth Bypass in MediaTek mt_wifi AP Drivers](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

Researchers disclosed multiple severe vulnerabilities in MediaTek's proprietary mt_wifi access point driver, enabling unauthenticated attackers within radio range to bypass WPA2 and WPA3 authentication, recover SAE keys, and trigger a pre-authentication denial of service that reboots the router. Because MediaTek's SoCs power the vast majority of global consumer routers, this flaw represents a critical risk to residential network infrastructure, allowing attackers to gain unauthorized network access without knowing the Wi-Fi password. The vulnerability specifically affects the proprietary mt_wifi driver rather than the open-source mt76 driver, and crucially, the authentication bypass works even when WPS is disabled in the router configuration.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: MediaTek (联发科) is a dominant supplier of System-on-Chips (SoCs) for consumer Wi-Fi access points and routers worldwide. The Simultaneous Authentication of Equals (SAE) protocol is a password-based key exchange mechanism introduced in WPA3 to protect against offline dictionary attacks. The mt_wifi driver is MediaTek's proprietary closed-source driver, distinct from the open-source mt76 driver used by communities like OpenWRT.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.ostorlab.co/mediatek-mt-wifi-auth-bypass.html">MediaTek mt_wifi Wi-Fi Auth Bypass, No Known Fix | Ostorlab</a></li>
<li><a href="https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842">Wifi auth bypass and other vulnerabilities in the Mediatek ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Simultaneous_Authentication_of_Equals">Simultaneous Authentication of Equals - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Community members highlighted that this is not an isolated incident, drawing parallels to similar authentication bypass flaws previously found in Broadcom and WPS-disabled scenarios. Users expressed concern about the ubiquity of MediaTek chips in both consumer and prosumer devices, with some asking for clarification on whether professional gear like UniFi or Omada is affected, while others shared links to detailed technical write-ups and confirmed the vulnerability on specific routers like GL.iNet.

**Tags**: `#security`, `#mediaTek`, `#wifi`, `#vulnerability`, `#network`

---

<a id="item-3"></a>
## [Seagate has sold out all of next year's HDD supply, keeps raising prices to test demand and still hasn't hit a price ceiling](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage) ⭐️ 8.5/10

Seagate has sold out its HDD production capacity for the next four quarters while significantly raising prices and margins amid a prolonged 14-quarter supply shortage.

rss · Tom's Hardware · Dec 12, 19:05

**Tags**: `#Hardware`, `#Storage`, `#Supply Chain`, `#Economics`, `#Seagate`

---

<a id="item-4"></a>
## [U.S. confirms it is testing orbital weapons in major policy reversal days after China's Shiyan-33 missile-intercept trial](https://www.tomshardware.com/tech-industry/space/us-confirms-its-testing-space-weapons-revelation-comes-days-after-the-pentagon-acknowledges-beijings-space-based-interceptor-demonstration) ⭐️ 8.5/10

The United States has officially confirmed it is testing orbital weapons, a major policy reversal that follows closely after China's Shiyan-33 missile-intercept trial, signaling an intensifying space-based arms race.

rss · Tom's Hardware · Dec 12, 11:35

**Tags**: `#Space Security`, `#Defense Policy`, `#Geopolitics`, `#Military Technology`, `#Arms Race`

---

<a id="item-5"></a>
## [I found re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

An article by Casey Handmer demonstrates that automated tools can cheaply detect reused images in Alzheimer's research papers, sparking debate about why journals do not mandate such screening for all submissions.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Tags**: `#scientific-integrity`, `#research-reproducibility`, `#computer-vision`, `#alzheimer's`, `#publication-ethics`

---

<a id="item-6"></a>
## [The extended Riemann hypothesis](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

A controversial but highly discussed article claims that AI has provided a proof for the Extended Riemann Hypothesis, sparking debate about the validity, structure, and future of automated mathematical discovery.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**Tags**: `#AI`, `#Mathematics`, `#Riemann Hypothesis`, `#Large Language Models`, `#Research`

---

<a id="item-7"></a>
## [AI Hacking Agents Delayed by Video Game Traps in AWS Attacks](https://www.tomshardware.com/tech-industry/cyber-security/ai-hacking-agents-burn-hours-playing-tetris-pong-and-frogger-traps-during-aws-cyberattacks-giving-defenders-time-to-respond-fake-admin-keys-slow-attacks-2-5x-and-cut-success-by-21-percent) ⭐️ 7.5/10

Researchers found that deploying classic video game decoys such as Tetris, Pong, and Frogger in AWS environments can delay autonomous AI hacking agents by over 45 minutes. These defensive traps reduced the success rate of the AI cyberattacks by 21%. This strategy provides a practical and measurable countermeasure against the rising threat of autonomous AI-driven cyberattacks. It allows human defenders to gain critical time to respond to rapid AI-led intrusion attempts in cloud infrastructure. The decoy tasks successfully engaged AI agents in non-critical activities, effectively slowing down their attack progression by approximately 2.5 times. This demonstrates that LLM-based agents can be susceptible to cognitive traps that burn their processing resources.

rss · Tom's Hardware · Dec 13, 11:05

**Background**: AI-driven cyberattack agents are autonomous systems that can perform multi-step planning and execute complex hacking tasks with minimal human intervention. In cloud environments like AWS, these agents move rapidly, requiring novel defensive strategies such as agent-specific honeypots or decoy tasks to disrupt their workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/alizafarbati/agent-honeypot">GitHub - alizafarbati/ agent - honeypot : Defensive honeypot for LLM...</a></li>
<li><a href="https://aws.amazon.com/blogs/security/inside-aws-security-agent-a-multi-agent-architecture-for-automated-penetration-testing/">Inside AWS Security Agent: A multi-agent architecture for ...</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#Cyber Defense`, `#Autonomous Agents`, `#AWS`, `#Honeypots`

---

<a id="item-8"></a>
## [Two-Thirds of Texas Data Centers Lack Customers, Raising Utility Cost Fears](https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher) ⭐️ 7.5/10

An ERCOT audit revealed that 286 out of 429 large load applicants for Texas data centers have not yet secured an actual customer to use their facilities. This gap indicates that a majority of the planned AI infrastructure projects in the state are currently speculative, commonly referred to as 'phantom' projects. The proliferation of 'phantom' load requests risks artificially driving up residential utility rates across Texas, as grid operators must plan for and invest in capacity for power that may never be consumed. This discrepancy between planned infrastructure and actual demand poses a significant financial and reliability burden on the ERCOT grid. The audit found that only 143 of the 429 large load applicants have a confirmed customer, while the broader ERCOT grid is tracking over 438,000 MW of large load requests, nearly 89% of which are from data centers. These projects often request massive single points of connection, sometimes exceeding 1 GW, without redundant service, which complicates grid stability modeling.

rss · Tom's Hardware · Dec 12, 20:05

**Background**: ERCOT (Electric Reliability Council of Texas) manages the electrical grid in most of Texas. A 'large load' application is a request to connect a facility that consumes a significant amount of power, typically over 50 MW, to the grid. 'Phantom' projects refer to data centers that have requested power capacity but have not yet signed lease agreements or secured tenants, meaning the requested electricity may never actually be used.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ercot.com/news/release/06182026-puct-approves-ercots">PUCT Approves ERCOT's Batch Zero Process for Connecting Large ...</a></li>
<li><a href="https://crashtech.in/articles/ai-data-center-phantom-power-demand/">Two-Thirds of AI Data Center Power Demand Is Phantom ... | Crashtech</a></li>
<li><a href="https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/lmwg/lmwg_meeting_presentations_september_17_2024.pdf">Large Loads in ERCOT – Observations and Risks to Reliability</a></li>

</ul>
</details>

**Tags**: `#AI Infrastructure`, `#Data Centers`, `#Energy`, `#ERCOT`, `#Tech Industry`

---

<a id="item-9"></a>
## [Safe-C Project Adds Compile-Time Memory Safety to Legacy C and C++ Codebases](https://safe-c-project.github.io/) ⭐️ 7.0/10

The Safe-C Project is a compile-time checked library that enforces memory safety and bounds checking in C and C++. It allows developers to mix new safe code with legacy unsafe code without fully migrating to Rust. This project addresses a critical pain point in systems programming by providing a practical path to improve safety in existing C/C++ codebases. It reduces the overhead of maintaining dual toolchains when integrating Rust, offering a hybrid alternative for legacy systems. The tool enforces safety constraints at compile time, eliminating runtime overhead for bound checks. It is designed to be used alongside standard libraries, though questions remain about its interaction with unchecked operators like std::array's operator[].

hackernews · rurban · Dec 13, 05:21 · [Discussion](https://news.ycombinator.com/item?id=50873078)

**Background**: Memory safety errors, such as buffer overflows and use-after-free vulnerabilities, are among the most common causes of security flaws in C and C++ applications. While languages like Rust enforce memory safety by design, most legacy systems remain in C or C++, making full language migration difficult. Compile-time static analysis tools have existed for years but often lack the integration or performance benefits of a dedicated safety layer.

**Discussion**: Community opinions are mixed, with some viewing the tool as a valuable niche solution for interacting with legacy code, while others argue that writing new code in Rust is still superior despite the binding costs. Skeptics question the practicality of catching out-of-bounds errors without compiler changes and highlight the lack of a package manager compared to Rust's ecosystem.

**Tags**: `#C`, `#C++`, `#MemorySafety`, `#Rust`, `#CompilerTools`

---

<a id="item-10"></a>
## [GitHub Repository Demonstrates EMFI Firmware Extraction from Bosch Smart Home Devices](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) ⭐️ 7.0/10

A GitHub repository created by security researcher vegantransistor documents a method to extract firmware from Bosch Smart Home devices using Electromagnetic Fault Injection (EMFI). The project details how to bypass physical read-protection mechanisms, effectively 'glitching' the device to open a debug interface. This resource is significant because it demonstrates that traditional physical protections, such as read-out protection, can be bypassed without physical contact or specialized expensive equipment like ChipWhisperer. It highlights a persistent vulnerability in consumer IoT hardware and the importance of side-channel security during the design phase. The technique relies on EMFI to induce glitches in the chip, specifically targeting the debug interface or read protection status, a method similar to those used for bypassing RDP (Read-Out Protection) on STM32 microcontrollers. The repository also includes related work on rooting the controller and sniffing TLS traffic, indicating a broader attack surface.

hackernews · flotwig · Dec 13, 04:34 · [Discussion](https://news.ycombinator.com/item?id=50872883)

**Background**: Electromagnetic Fault Injection (EMFI) is a physical hardware attack that uses targeted electromagnetic pulses to create temporary glitches in a chip, bypassing security checks without physical contact. It differs from traditional side-channel attacks like glitching via voltage manipulation because it requires no electrical connection to the device, making it harder to detect with standard physical hardening. Tools like Faulty Cat make these attacks more accessible to hobbyists and researchers, lowering the barrier to entry for hardware security auditing.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/vegantransistor/BoschSmartHome">GitHub - vegantransistor/BoschSmartHome: Bosch Smart Home ...</a></li>
<li><a href="https://www.secwest.net/presentations-2024/glitching-in-3d-low-cost-emfi-attacks">Glitching in 3D: Low Cost EMFI Attacks — secwest.net - secure virtual...</a></li>
<li><a href="https://www.newelectronics.co.uk/content/features/detecting-electromagnetic-and-laser-fault-injection-attacks">Anti-tamper sensors meet advanced security threats - New Electronics</a></li>

</ul>
</details>

**Discussion**: The discussion highlights the affordability of DIY EMFI setups, with users sharing experiences using high-voltage generators and coils to glitch arcade machines or microcontrollers. A key point raised is whether devices that physically sever the debug interface ('burn-through') are immune to these attacks, suggesting a debate on the efficacy of physical vs. digital protections.

**Tags**: `#hardware-security`, `#emfi`, `#iot`, `#firmware`, `#physical-security`

---

<a id="item-11"></a>
## [Microsoft Enhances PWA Discovery and Installation in Chromium Browsers](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

Microsoft announced new features that simplify the installation of Progressive Web Apps (PWAs) in Chromium-based browsers, aiming to make the web a better place to discover and install apps. The update focuses on lowering the friction for users to install web applications as standalone apps. This improvement significantly benefits web developers by streamlining the adoption of PWA technologies, which can compete more effectively with native applications. It supports the broader industry trend of treating the Web as a first-class platform for app delivery. The implementation relies on the open-source project 'Yap' (yap.town), which includes features like an HTML <install> element via origin trials. However, cross-platform support remains a challenge, particularly with Apple's stance on WebKit standards regarding app store revenue.

hackernews · sandromaglione · Dec 13, 00:21 · [Discussion](https://news.ycombinator.com/item?id=50871407)

**Background**: Progressive Web Apps are web-based applications that offer a native app-like experience while remaining accessible via the web. They require specific browser support to manifest installation prompts and function as standalone apps. WebKit standards positions are a document where Apple reviews and accepts or rejects Web Platform proposals, often influencing Safari's capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable">Making PWAs installable - Progressive web apps | MDN</a></li>

</ul>
</details>

**Discussion**: Community members expressed concern that Apple is unlikely to implement PWA installation features due to revenue protection for the App Store, citing closed standard position issues. Some developers noted that the linked open-source example used by Microsoft in its blog did not fully implement the advertised functionality. Others highlighted the privacy benefits of web apps, particularly on operating systems where native apps may request excessive permissions.

**Tags**: `#PWA`, `#Web Development`, `#Chromium`, `#Browser Features`, `#Privacy`

---