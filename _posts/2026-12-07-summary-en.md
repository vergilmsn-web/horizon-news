---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 45 items, 9 important content pieces were selected

---

1. [Anonymous Formal Proof of Resolution of Singularities in Lean](#item-1) ⭐️ 9.0/10
2. [NSA weighing restrictions on AI-powered cryptography research](#item-2) ⭐️ 8.0/10
3. [Intel Begins Mass Production of Nine-Reticle AI Chip Package](#item-3) ⭐️ 8.0/10
4. [Tencent Hy4 solves 65 open math problems via multi-agent system](#item-4) ⭐️ 7.0/10
5. [Open source firmware for MediaTek MT7601U USB WiFi cards](#item-5) ⭐️ 7.0/10
6. [Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI](#item-6) ⭐️ 7.0/10
7. [At least 300 companies routed $108 million in Nvidia GPUs to Russia despite sanctions](#item-7) ⭐️ 6.5/10
8. [Linux 5.x 系列内核终止支持](#item-8) ⭐️ 6.3/10
9. [Historical cryptogram found in a Zürich law firm window is decoded](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anonymous Formal Proof of Resolution of Singularities in Lean](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

An anonymous researcher has submitted a formal proof of the resolution of singularities theorem in the Lean theorem prover. This milestone formally verifies a result that was originally proven by Heisuke Hironaka, who won the Fields Medal for his work on a restricted version of this problem. This breakthrough demonstrates the immense potential of formal theorem provers and AI-assisted mathematics to verify complex, frontier-level algebraic geometry theorems. It suggests that the high cost of inference and computing for formalized proofs is now being offset by the rapid advancement of automated reasoning capabilities. The proof was made public through an anonymous repository, and the exact origin of the work remains a mystery, particularly regarding who is bearing the estimated millions of dollars in inference costs. The formalization leverages the highly expressive dependent types and tactic language of the Lean programming environment.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**Background**: The resolution of singularities is a central theorem in algebraic geometry that ensures any algebraic variety can be transformed into a smooth one by a series of blowups. Heisuke Hironaka famously received the Fields Medal for proving this for a specific class of varieties. The Lean theorem prover is a computational system designed to verify mathematical proofs using advanced type theory, allowing researchers to encode complex mathematical statements and prove them with rigorous logic.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://www.microsoft.com/en-us/research/project/lean/">Lean - Microsoft Research</a></li>
<li><a href="https://hal.science/hal-02413995/document">Resolution of Singularities : an Introduction.</a></li>

</ul>
</details>

**Discussion**: The community is excited about the implications of this breakthrough for AI and inference costs, with users noting that the proof could not have been cheap to compute. Many are speculating about the identity of the anonymous author, while others share links to active discussions in the Lean Zulip channel.

**Tags**: `#formal-verification`, `#lean-theorem-prover`, `#algebraic-geometry`, `#automated-reasoning`, `#mathematics`

---

<a id="item-2"></a>
## [NSA weighing restrictions on AI-powered cryptography research](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

The US National Security Agency is actively considering regulations to restrict AI-powered cryptographic research and analysis. This move would set a critical precedent in information security policy, potentially impacting national defense and the global adoption of cryptographic standards. The debate stems from concerns that advanced AI models could identify major vulnerabilities in standard encryption schemes more rapidly than human researchers.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**Background**: Modern national security relies heavily on the widespread use of encryption standards such as post-quantum cryptography. The rapid advancement of artificial intelligence has sparked fears that it could be utilized to break existing cryptosystems by solving complex computational problems more efficiently, prompting agencies to evaluate potential regulatory measures.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization</a></li>

</ul>
</details>

**Discussion**: The community generally expresses anxiety about the declining US sphere of influence and the potential for government overreach. Some commenters speculate that the NSA already possesses knowledge of major cryptographic weaknesses or is concerned about frontier AI labs' capabilities, which could lead to aggressive nationalization of technology.

**Tags**: `#Cryptography`, `#AI`, `#Security`, `#NSA`, `#Policy`

---

<a id="item-3"></a>
## [Intel Begins Mass Production of Nine-Reticle AI Chip Package](https://semiwiki.com/semiconductor-manufacturers/intel/377167-intel-claims-a-foundry-first-with-its-nine-reticle-ai-chip-package/) ⭐️ 8.0/10

Intel Foundry has initiated initial mass production of a 120×120mm nine-reticle class chip package designed to accommodate multiple processors and stacks of high-bandwidth memory (HBM). Intel claims to be the only foundry currently capable of scaling this specific advanced packaging format for AI chips. This milestone is critical for the AI hardware ecosystem because nine-reticle packages allow for larger die sizes and higher interconnect density, which are essential for high-performance AI processors. It positions Intel Foundry competitively against TSMC, which is targeting a similar 9x reticle size for its CoWoS technology around 2027. The nine-reticle class format refers to a package size that can fit roughly nine times the area of a standard lithography reticle field, which is physically limited to about 26×33mm. The 120×120mm dimension of the new package allows for the integration of complex system-on-integrated-chip (SoIC) architectures.

rss · SemiWiki · Dec 6, 16:00

**Background**: Photolithography tools in semiconductor manufacturing have a physical limit on how large a single chip die can be, known as the reticle limit (approx. 858 mm²). To create larger chips, manufacturers use advanced packaging techniques to combine multiple smaller dies (chiplets) and memory stacks (HBM) on a larger substrate or interposer. TSMC has announced plans to achieve a 9x reticle size in its CoWoS packaging by 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.3dincites.com/2024/12/iftle-615-tsmc-evolves-cowos-technology-promising-9x-reticle-size-by-2027/">IFTLE 615: TSMC Evolves CoWoS Technology Promising 9x Reticle ...</a></li>
<li><a href="https://ecrionix.org/chiplets-ucie/day-01-what-are-chiplets/">What Are Chiplets? Why the Industry Abandoned Monolithic Dies | Day 1</a></li>

</ul>
</details>

**Tags**: `#Intel`, `#Advanced Packaging`, `#Foundry`, `#AI Hardware`, `#Semiconductors`

---

<a id="item-4"></a>
## [Tencent Hy4 solves 65 open math problems via multi-agent system](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 7.0/10

Tencent's open-source Hy4 model, combined with a multi-agent theorem-proving system, successfully solved 65 out of 140 open mathematical benchmark problems. This represents a significant milestone in the reliability of large language models for research-level mathematics. This achievement demonstrates that open-source, open-weight models can function as effective research assistants for mathematicians, lowering the barrier to entry for advanced theorem proving. It also validates the multi-agent architecture that integrates LLMs with formal proof assistants like Lean. The Hy4 model is a 770B parameter Mixture-of-Experts architecture with a 1M context window, and 52 of the 65 problems were solved by Hy4 alone while 13 required the HyProver system. Community benchmarks on AutoFormBench show Hy4-Flash also performs competitively for Lean formalization compared to larger commercial models.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**Background**: Automated theorem proving uses specialized software, such as the Lean proof assistant, to verify the logical correctness of mathematical statements. LLMs are increasingly being integrated into this process to assist in generating proof candidates, but they require rigorous formal verification by the underlying proof engine to ensure soundness, distinguishing this approach from standard math problem solving.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview/">Tencent Releases and Open-Sources Tencent Hy 4 preview - Tencent</a></li>
<li><a href="https://huggingface.co/tencent/Hy4">tencent / Hy 4 · Hugging Face</a></li>

</ul>
</details>

**Discussion**: The community is fascinated by Hy4's efficiency, noting it achieves these results with fewer active parameters than its competitors, leading some to speculate that other local models with proper tooling could also make new mathematical discoveries. There is also technical debate regarding the methodology, with some arguing that the reliance on the Lean feedback loop makes the proof assistant the primary driver rather than the LLM itself.

**Tags**: `#open-source AI`, `#mathematics`, `#theorem-proving`, `#LLM-benchmarks`, `#Tencent-Hy4`

---

<a id="item-5"></a>
## [Open source firmware for MediaTek MT7601U USB WiFi cards](https://github.com/matu6968/open-mt7601u-fw) ⭐️ 7.0/10

A new open-source firmware project for the MediaTek MT7601U USB WiFi adapter sparks community discussion on its benefits for security, debugging, and the broader trend of making proprietary hardware firmware more accessible.

hackernews · mateusz6768 · Dec 6, 21:33 · [Discussion](https://news.ycombinator.com/item?id=50788025)

**Tags**: `#open-source`, `#firmware`, `#hardware`, `#linux`, `#reverse-engineering`

---

<a id="item-6"></a>
## [Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) ⭐️ 7.0/10

A New Republic article alleges that US Secretary of Commerce Howard Lutnick heavily meddled in Nvidia-related investigations, leading to his deputies contacting the FBI, sparking debate on US-China tech dynamics and government influence.

hackernews · cdrnsf · Dec 6, 20:21 · [Discussion](https://news.ycombinator.com/item?id=50787332)

**Tags**: `#Geopolitics`, `#Nvidia`, `#Government Policy`, `#Tech Industry`, `#Investigation`

---

<a id="item-7"></a>
## [At least 300 companies routed $108 million in Nvidia GPUs to Russia despite sanctions](https://www.tomshardware.com/tech-industry/policy/at-least-300-companies-routed-usd108-million-in-nvidia-gpus-to-russia-despite-sanctions-chips-later-found-in-ai-drones-and-cruise-missiles-jetson-chips-discovered-in-wreckage) ⭐️ 6.5/10

Investigations reveal that at least 300 companies routed $108 million worth of Nvidia GPUs to Russia in violation of sanctions, with chips later found in military hardware such as AI drones and cruise missiles.

rss · Tom's Hardware · Dec 6, 16:06

**Tags**: `#Geopolitics`, `#Export Controls`, `#Nvidia`, `#Supply Chain`, `#Semiconductors`

---

<a id="item-8"></a>
## [Linux 5.x 系列内核终止支持](https://www.solidot.org/story?sid=86089) ⭐️ 6.3/10

Greg Kroah-Hartman announced the final releases for the Linux 5.x long-term support kernels (5.15.227 and 5.10.276), ending support for the series which began in 2019, while four Linux 6.x LTS versions remain active.

rss · Solidot · Dec 6, 15:46

**Tags**: `#Linux`, `#Kernel`, `#LTS`, `#System Administration`, `#End-of-Life`

---

<a id="item-9"></a>
## [Historical cryptogram found in a Zürich law firm window is decoded](https://www.dogatekin.com/blog/zurich-cryptogram/) ⭐️ 6.0/10

A blog post details the discovery and solution of a historical cryptogram found in a window in a Zürich law firm. The post includes an analysis of the puzzle and its resolution, sparking a discussion about the appeal of manual puzzle-solving. This discovery highlights the intersection of local history, cryptography, and modern community engagement. It also serves as a real-world case study for comparing traditional manual problem-solving with the ease of using AI tools. The post features an interactive SVG visualization of the cipher symbols to enhance the reading experience. The discussion notes that the cryptogram is likely a substitution cipher, which can be challenging to solve by hand without knowing the plaintext language.

hackernews · thetrustworthy · Dec 6, 16:20 · [Discussion](https://news.ycombinator.com/item?id=50785014)

**Background**: A cryptogram is a puzzle in which words or phrases have been encrypted using a specific code or cipher. A substitution cipher is a method of encryption where each letter in the plaintext is replaced by another letter, such as 'A' becoming 'B'. Solving these puzzles often requires analyzing letter frequencies to deduce the original text.

**Discussion**: The community expressed a mix of nostalgia for manual puzzles and concerns about the ease of solving them with AI. Some users recommended Edgar Allan Poe's 'The Gold Bug' as a classic resource, while others shared anecdotes about finding organic, imperfect objects more valuable than machine-made perfection.

**Tags**: `#cryptography`, `#puzzles`, `#history`, `#AI`

---