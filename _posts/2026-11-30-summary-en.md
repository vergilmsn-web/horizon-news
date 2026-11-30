---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 64 items, 13 important content pieces were selected

---

1. [TrojanMaxxing Injects Persistent Backdoors into VLMs via Weight-Space Programming](#item-1) ⭐️ 8.0/10
2. [Anthropic uses LLM to stress-test cryptographic standards](#item-2) ⭐️ 8.0/10
3. [TSMC’s Active Local Silicon Interconnect Patent Could Reshape Advanced Packaging and HBM Integration](#item-3) ⭐️ 8.0/10
4. [Intel CEO Lip-Bu Tan Signals Revival of Tick-Tock Strategy](#item-4) ⭐️ 8.0/10
5. [天文学家在月球表面下发现巨大隧道证据](#item-5) ⭐️ 7.3/10
6. [Post-quantum encryption adoption](#item-6) ⭐️ 7.0/10
7. [If you want failover to work well, use it often](#item-7) ⭐️ 7.0/10
8. [Nearly 2 Billion Credentials Exposed in Publicly Accessible Database](#item-8) ⭐️ 7.0/10
9. [Users argue Google's opaque ToS bans hinder adoption of AI tools](#item-9) ⭐️ 7.0/10
10. [North Korea unveils restricted 'Fountain of Wisdom' AI chatbot](#item-10) ⭐️ 6.5/10
11. [Amateur Astronomer Uses Claude to Identify Dwarf Planet Candidate](#item-11) ⭐️ 6.0/10
12. [Gigabyte Launches AMD Radeon RX 9060 Gaming OC 8 GB GPU](#item-12) ⭐️ 5.5/10
13. [Battery-less LED payment cards tap NFC readers for power](#item-13) ⭐️ 5.5/10

---

<a id="item-1"></a>
## [TrojanMaxxing Injects Persistent Backdoors into VLMs via Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐️ 8.0/10

The paper presents 'TrojanMaxxing,' a novel technique that injects persistent backdoors into Vision-Language Models (VLMs) by reframing the process as a weight-space programming task. It allows one-shot insertion of hidden triggers without using gradient descent or traditional training loops. This approach significantly lowers the barrier for supply chain attacks on multimodal AI models, posing a serious threat to the security of agentic pipelines. It forces the industry to treat model weights as untrusted binaries that must be rigorously verified before deployment. The technique relies on weight-space programming (WSP), where an LLM reads and directly edits neural network weights to achieve a specific goal. The backdoor manifests as a small adversarial patch in images that remains invisible to humans but reliably triggers attacker-chosen responses in the VLM.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**Background**: Vision-Language Models (VLMs) are AI systems that process both visual and textual data, increasingly used in agentic AI pipelines. Weight-space programming is a relatively new concept where large language models directly interpret and modify the raw weights of other neural networks without using gradient-based optimization.

<details><summary>References</summary>
<ul>
<li><a href="https://www.emergentmind.com/papers/2611.27425">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://copilot-autogent.github.io/ai-security-blog/blog/trojan-triggers-multimodal-models-visual-backdoors/">Trojan Triggers in Multi-Modal Models: How Visual Backdoors ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Weight-space_programming">Weight-space programming - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The community discussion focuses on whether these backdoors differ from traditional ones and the need to treat AI models like untrusted program binaries. Commentators also raised concerns about state-sponsored threats using open-source cyber models to infiltrate organizations, and questioned if LLMs can uniquely understand weight structures better than humans.

**Tags**: `#AI Security`, `#Adversarial ML`, `#VLM`, `#Backdoor Attack`, `#Machine Learning`

---

<a id="item-2"></a>
## [Anthropic uses LLM to stress-test cryptographic standards](https://twitter.com/AndrewCurran_/status/2127127873802911864) ⭐️ 8.0/10

Anthropic has utilized its LLMs to discover weaknesses in cryptographic algorithms, a development that was initially sensationalized as a theoretical breakthrough but is actually an extension of its earlier stress-testing research. This marks a pivotal shift where advanced AI systems become essential tools for identifying subtle cryptographic flaws, significantly raising the urgency for organizations to adopt and test quantum-safe and AI-audited security protocols before widespread deployment. Researchers confirmed that working attacks against two cryptographic algorithms were found using Claude, though current real-world systems remain secure and no critical standards like AES or ECC have been fully broken.

hackernews · bifftastic · Nov 29, 19:54 · [Discussion](https://news.ycombinator.com/item?id=50691466)

**Background**: Cryptanalysis is the study of breaking cryptographic systems, while LLM stress-testing refers to using large language models to simulate attacks and find logical or mathematical gaps in encryption schemes. This approach allows researchers to test the robustness of cryptographic standards against sophisticated, AI-driven adversaries that might bypass traditional human intuition.

<details><summary>References</summary>
<ul>
<li><a href="https://www.europesays.com/ai/123276/">AI-Driven Stress Tests of Cryptographic Systems Find Flaws</a></li>

</ul>
</details>

**Discussion**: Hacker News comments focused on de-hyping the initial panic, with users clarifying that this work is an extension of previous stress-testing rather than a catastrophic failure. Some users expressed concerns about the broader implications of AI-driven cryptanalysis, asking about worst-case scenarios if current public-key cryptography becomes obsolete.

**Tags**: `#cryptography`, `#AI`, `#Anthropic`, `#security`, `#LLM`

---

<a id="item-3"></a>
## [TSMC’s Active Local Silicon Interconnect Patent Could Reshape Advanced Packaging and HBM Integration](https://semiwiki.com/semiconductor-manufacturers/tsmc/376959-tsmcs-active-local-silicon-interconnect-patent-could-reshape-advanced-packaging-and-hbm-integration/) ⭐️ 8.0/10

TSMC has filed a patent for active local silicon interconnect technology that aims to enhance the integration of high-bandwidth memory (HBM) with next-generation AI processors.

rss · SemiWiki · Nov 29, 18:00

**Tags**: `#Advanced Packaging`, `#HBM`, `#TSMC`, `#Semiconductors`, `#AI Hardware`

---

<a id="item-4"></a>
## [Intel CEO Lip-Bu Tan Signals Revival of Tick-Tock Strategy](https://semiwiki.com/semiconductor-manufacturers/intel/376946-intel-plans-to-revive-its-tick-tock-strategy/) ⭐️ 8.0/10

Intel CEO Lip-Bu Tan has outlined plans to revive the company's classic Tick-Tock strategic framework during an interview at the TomorrowX Summit. A return to a structured product development cadence signals a strategic pivot for Intel, aiming to improve execution reliability against competitors like TSMC and Samsung in the foundry market. This strategic move is intended to bring a more predictable rhythm to the company's manufacturing and architecture releases, addressing recent market concerns about execution consistency.

rss · SemiWiki · Nov 29, 16:00

**Background**: The 'Tick-Tock' model was Intel's production strategy from 2007 to 2020, where 'Tick' introduced a new process technology with an older architecture, and 'Tock' introduced a new architecture on the proven process. Lip-Bu Tan took office as the fourth permanent CEO at Intel in March 2025, tasked with revitalizing the company's manufacturing competitiveness.

<details><summary>References</summary>
<ul>
<li><a href="https://technologymagazine.com/articles/people-moves-lip-bu-tan">People Moves: Lip - Bu Tan | Technology Magazine</a></li>
<li><a href="https://en.tmtpost.com/post/7493172">Intel Appoints Industry Veteran Lip - Bu Tan as New CEO | TMTPOST</a></li>

</ul>
</details>

**Tags**: `#Intel`, `#Semiconductors`, `#Manufacturing`, `#Strategy`, `#Foundry`

---

<a id="item-5"></a>
## [天文学家在月球表面下发现巨大隧道证据](https://www.solidot.org/story?sid=86022) ⭐️ 7.3/10

Scientists have identified evidence for four large subsurface lava tubes on the Moon using gravity data, while nearly half of WordPress sites are running PHP versions that have reached end-of-life.

rss · Solidot · Nov 29, 12:44

**Tags**: `#Lunar Exploration`, `#Planetary Science`, `#PHP`, `#Web Security`, `#WordPress`

---

<a id="item-6"></a>
## [Post-quantum encryption adoption](https://radar.cloudflare.com/post-quantum) ⭐️ 7.0/10

A Cloudflare radar report analyzing global post-quantum encryption adoption, accompanied by technical discussion on coverage gaps, implementation details, and the distinction between quantum and AI resistance.

hackernews · mfiguiere · Nov 29, 23:31 · [Discussion](https://news.ycombinator.com/item?id=50693569)

**Tags**: `#Cryptography`, `#Post-Quantum`, `#Cloudflare`, `#Security`, `#TLS`

---

<a id="item-7"></a>
## [If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

The content argues that high availability systems should be tested frequently by simulating failover events to prevent decay in reliability, a view reinforced by practitioner discussions on chaos engineering and regular maintenance practices.

hackernews · madflojo · Nov 29, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50689816)

**Tags**: `#reliability`, `#high-availability`, `#chaos-engineering`, `#operations`, `#testing`

---

<a id="item-8"></a>
## [Nearly 2 Billion Credentials Exposed in Publicly Accessible Database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

A report reveals that nearly 2 billion digital credentials were exposed in a publicly accessible database. This incident has triggered industry discussions on data security best practices. This massive exposure of credentials significantly impacts individual privacy and enterprise security, making it a critical test case for the resilience of modern data protection strategies. It highlights the persistent vulnerability of unsecured cloud storage and the urgent need for robust incident response protocols. The dataset contained approximately 2 billion username and password combinations, which remained accessible to the public before being identified. The scale of the leak underscores the continuous risks associated with improperly configured storage environments.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**Background**: In cybersecurity, a data breach occurs when uncontrolled information is accessed, copied, or viewed by unauthorized persons. Storing large amounts of data in cloud environments without proper access controls or encryption exposes organizations to severe security vulnerabilities.

**Discussion**: Community members discussed practical mitigation strategies, recommending the use of password managers and decentralized sync tools like Syncthing and KeePass to protect credentials. Some also noted the value of indexing such datasets in services like Have I Been Pwned and shared links to related data leak reports.

**Tags**: `#cybersecurity`, `#data-breach`, `#privacy`, `#passwords`, `#incident-response`

---

<a id="item-9"></a>
## [Users argue Google's opaque ToS bans hinder adoption of AI tools](https://bannedfromgoogle.com/) ⭐️ 7.0/10

Users are highlighting that Google's strict and opaque Terms of Service enforcement creates a severe chilling effect. This fear of account deletion prevents many users from adopting advanced AI models like Gemini. This platform risk is a significant barrier for Google's AI ecosystem, as users refuse to risk their core accounts for access to its models. It highlights a critical trust deficit that impacts broader AI adoption strategies. Users report that a ban on one service, such as AdSense or Play Store, often blacklists them across all Google products. A related discussion notes a specific case where an account was banned directly due to Gemini usage.

hackernews · ondas · Nov 29, 23:02 · [Discussion](https://news.ycombinator.com/item?id=50693315)

**Background**: Google Terms of Service (ToS) allow the company to suspend or terminate accounts for perceived policy violations, often without providing detailed reasons. Historically, a ban on a core account like Gmail can restrict access to a wide range of interconnected services.

**Discussion**: Commenters share severe personal anecdotes, including a 2006 AdSense ban that blacklisted them from using YouTube or Gmail entirely. There is strong agreement that treating AI tools under the same ToS as core accounts is a major deterrent to trying them.

**Tags**: `#Google`, `#Platform Risk`, `#AI Ethics`, `#Terms of Service`, `#Trust`

---

<a id="item-10"></a>
## [North Korea unveils restricted 'Fountain of Wisdom' AI chatbot](https://www.tomshardware.com/tech-industry/artificial-intelligence/north-korea-shows-off-new-fountain-of-wisdom-ai-chatbot-homegrown-llm-bans-socio-political-queries-and-warns-users-they-are-fully-responsible-for-consequences) ⭐️ 6.5/10

North Korea has unveiled a homegrown generative AI chatbot called 'Fountain of Wisdom' developed by Kim Il Sung University and Phurunhanul Trading Company. The system restricts socio-political inquiries and explicitly holds users fully responsible for the consequences of its outputs. This deployment marks a significant milestone in North Korea's IT strategy, demonstrating the nation's effort to develop sovereign AI infrastructure under strict ideological control. It highlights the trend of state-actors integrating generative AI for domestic propaganda while simultaneously enforcing digital censorship. The chatbot, formally named 'Artificial Intelligence Service System 1.0 Fountain of Wisdom', accepts questions in Korean or English and handles translation tasks. Users are warned to avoid 'uncultured' prompts and are cautioned that they bear full liability for any generated content.

rss · Tom's Hardware · Nov 29, 16:22

**Background**: North Korea has historically maintained a highly isolated digital infrastructure, limiting access to the global internet for its citizens. The development of a domestic large language model (LLM) represents a shift toward self-reliance in artificial intelligence, moving away from dependency on foreign technologies. The 'Fountain of Wisdom' is positioned as a tool for scientific and technical assistance rather than open-ended creative generation.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Fountain_of_Wisdom_(AI)">Fountain of Wisdom (AI) - Wikipedia</a></li>
<li><a href="https://www.38north.org/2026/11/north-korea-shows-off-an-ai-chatbot/">North Korea Shows Off an AI Chatbot - 38 North: Informed ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Geopolitics`, `#LLM`, `#Censorship`, `#North Korea`

---

<a id="item-11"></a>
## [Amateur Astronomer Uses Claude to Identify Dwarf Planet Candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐️ 6.0/10

An amateur astronomer collaborated with the LLM Claude to identify a potential dwarf planet candidate using public data from the Vera Rubin Observatory. The AI model's primary contribution was identifying a bug in the user's orbital analysis code. This discovery highlights how LLMs can lower the technical barrier for citizen science, empowering amateurs to process complex astronomical data. It foreshadows a surge in discoveries as next-generation observatories like Vera Rubin make massive datasets public. The object was identified near the galactic plane, making it difficult to spot with traditional methods. The AI specifically acted as a code reviewer, catching an error in the orbit-fitting algorithms rather than performing the mathematical calculations itself.

hackernews · nhatcher · Nov 29, 23:39 · [Discussion](https://news.ycombinator.com/item?id=50693649)

**Background**: The Vera Rubin Observatory is a state-of-the-art facility currently scanning the sky and releasing public data, well-suited for discovering solar system objects like dwarf planets. LLMs like Claude are not typically used for heavy mathematical computations but excel at understanding context and debugging code, making them valuable co-pilots for data analysis tasks.

**Discussion**: Community members largely agree that the Vera Rubin Observatory's public data is the key enabler, while some critique the title for overstating the LLM's role since it only found a code bug. A former NASA engineer notes that such discoveries will likely become much more common as these new datasets are processed.

**Tags**: `#AI-in-Science`, `#Astronomy`, `#LLM`, `#Claude`, `#Citizen-Science`

---

<a id="item-12"></a>
## [Gigabyte Launches AMD Radeon RX 9060 Gaming OC 8 GB GPU](https://www.techpowerup.com/355301/gigabyte-launches-amd-radeon-rx-9060-gaming-oc-8-gb-gpu) ⭐️ 5.5/10

Gigabyte has launched a factory-overclocked AMD Radeon RX 9060 Gaming OC 8GB GPU featuring enhanced cooling and an LED power status indicator.

rss · TechPowerUp News · Nov 29, 19:34

**Tags**: `#Hardware`, `#GPU`, `#AMD`, `#Gaming`, `#PC Components`

---

<a id="item-13"></a>
## [Battery-less LED payment cards tap NFC readers for power](https://www.tomshardware.com/tech-industry/led-embedded-credit-cards-light-up-when-you-tap-an-nfc-reader-samples-of-these-led-infused-bank-cards-will-be-shown-at-trustech-in-paris-this-week) ⭐️ 5.5/10

AUSTRIACARD and Infineon have developed credit cards featuring LEDs that illuminate when tapped on an NFC payment terminal. These battery-less cards rely on passive energy harvesting to power the embedded lights without needing an internal power source. This innovation provides a highly visible, tamper-evident confirmation that a contactless payment card is active and being read. It enhances security and user confidence by making the physical card interaction obvious to the cardholder and bystanders. The cards are built on Infineon's SECORA Pay platform and are limited to a maximum of three LEDs due to the low power available from passive NFC harvesting. These samples are scheduled to be displayed at Trustech in Paris this week.

rss · Tom's Hardware · Nov 29, 15:35

**Background**: NFC (Near Field Communication) cards used in contactless payments do not contain batteries; instead, they harvest a small amount of electromagnetic energy emitted by the reader to power their internal chips. This passive energy harvesting technique is now being extended to power external visual elements like LED lights integrated directly into the card itself.

<details><summary>References</summary>
<ul>
<li><a href="https://technewsreel.com/semiconductors-and-chips/infineon-and-austriacard-launch-battery-less-led-payment-cards">Infineon and AUSTRIACARD Launch Battery-Less LED Payment Cards</a></li>
<li><a href="https://www.msn.com/en-gb/technology/hardware-and-devices/led-embedded-credit-cards-light-up-when-you-tap-an-nfc-reader/ar-AA2itRMi">LED-embedded credit cards light up when you tap an NFC reader</a></li>

</ul>
</details>

**Tags**: `#Hardware`, `#NFC`, `#Payment Technology`, `#Embedded Systems`

---