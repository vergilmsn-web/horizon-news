---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 59 items, 20 important content pieces were selected

---

1. [Practical 38-step collision attacks on SHA-512 variants raise long-term security concerns](#item-1) ⭐️ 9.0/10
2. [Nvidia AI chips claim 6-9% of global EUV capacity](#item-2) ⭐️ 9.0/10
3. [Jailbroken Switch 2 Runs Dark Souls III via New Steam Client](#item-3) ⭐️ 8.5/10
4. [NVIDIA Commits to Frontier AI Model Development via Open Model Families](#item-4) ⭐️ 8.5/10
5. [Trump links US chip export bans to WWIII risk over Taiwan](#item-5) ⭐️ 8.5/10
6. [M4 Max Linux Achieves 2.8x Battery Life Over macOS](#item-6) ⭐️ 8.0/10
7. [New Algorithm Demonstrates GPU-Based JSON Parsing Using Parallel Prefix Sums](#item-7) ⭐️ 8.0/10
8. [Japan Officially Recognizes 'Gyurareru', Slang for AI Job Loss, as Word of the Year](#item-8) ⭐️ 7.5/10
9. [Jailbroken PS5 and PS5 Pro run Windows 11 natively in Geekbench 7](#item-9) ⭐️ 7.5/10
10. [Anthropic engineer confirms putting a trojan in Claude Desktop](#item-10) ⭐️ 7.0/10
11. [Analysis Argues PDF Solutions Becomes Infrastructure for Autonomous Semiconductor Manufacturing](#item-11) ⭐️ 7.0/10
12. [Linux 7.5 Benchmarks Reveal Major Gains on AMD Strix Halo](#item-12) ⭐️ 6.5/10
13. [PlayStation Privacy Policy Allows Sony to Train AI on Player Data](#item-13) ⭐️ 6.5/10
14. [Roughly Here Estimates Location Using Network Latency](#item-14) ⭐️ 6.5/10
15. [Asus Replaces PCIe Slots with Copper Cables on EPYC Venice Server Motherboard](#item-15) ⭐️ 6.5/10
16. [AI access restrictions debated as 'pulling up the ladder'](#item-16) ⭐️ 6.0/10
17. [40th Chaos Communication Congress features talks on fuzzing, formal verification, and CPU-free routing](#item-17) ⭐️ 6.0/10
18. [Modder Converts Xbox Series S into 7-Inch AMOLED Gaming Handheld](#item-18) ⭐️ 5.5/10
19. [Open-source Bookworm app turns PDFs and EPUBs into interactive 3D browser books](#item-19) ⭐️ 5.5/10
20. [EZTV Compromised: 99.6% of Listings Redirect to Windows Malware](#item-20) ⭐️ 5.5/10

---

<a id="item-1"></a>
## [Practical 38-step collision attacks on SHA-512 variants raise long-term security concerns](https://eprint.iacr.org/2026/3595) ⭐️ 9.0/10

New research demonstrates that collision attacks on a reduced 38-step version of SHA-512 have become practically feasible, with the computational cost dropping from 2^99 to 2^53.58 in the past year. The study also shows that the same methods apply to a 38-39 step version of SHA-256, representing approximately 60% of the full algorithm. This development highlights that AI-assisted cryptanalysis is significantly accelerating attack progress, challenging the long-standing security margins of SHA-2. It suggests that relying on outdated assumptions from the past 40 years is unwise, prompting a reconsideration of key sizes and security parameters in cryptographic design. A notable 'cliff' exists after step 38; increasing to 39 steps requires a jump from 2^53.58 to 2^93.01 compressions and memory from 7.06 GiB to significantly higher amounts. The full 80-step SHA-512 remains secure, but the rapid progress from 28 steps in 2024 to 38 steps now shows an alarming trend in cryptanalysis capabilities.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**Background**: SHA-512 is a core cryptographic hash function in the SHA-2 family that produces a 512-bit output. A collision attack aims to find two different inputs that generate the same hash value, which is the basis of hash security. While MD5 and SHA-1 have been fully broken, SHA-2 has remained secure for 25 years, though new methods are now being applied to its reduced versions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/SHA-2">SHA-2 - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Secure_Hash_Algorithms">Secure Hash Algorithms - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Community sentiment is mixed between excitement about the rapid progress in cryptanalysis and reassurance that the full 80-step SHA-512 remains unbroken. Many comments emphasize that AI is accelerating attack methods and advocate for 'cryptomaxxing'—using larger keys and security margins—to account for future AI advancements.

**Tags**: `#Cryptography`, `#SHA-512`, `#Security`, `#AI`, `#Research`

---

<a id="item-2"></a>
## [Nvidia AI chips claim 6-9% of global EUV capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 9.0/10

Nvidia's AI chips now consume 6 to 9 percent of the world's EUV lithography capacity, a significant increase from just 1 percent in 2023. Half of this allocated capacity is currently dedicated to the manufacturing of High-Bandwidth Memory (HBM), which is exclusively utilized by AI data centers. This shift highlights the extreme capital intensity and supply chain centralization of the current AI hardware buildout, creating a systemic vulnerability for the industry. The dominance of AI-specific components like HBM in advanced manufacturing capacity restricts resources available for consumer electronics and traditional semiconductors. The production of HBM relies on Through-Silicon Vias (TSVs) and advanced stacking, making it a distinct bottleneck compared to traditional side-by-side DRAM. Only three companies—SK Hynix, Samsung, and Micron—produce HBM at scale, compounding the supply chain risks.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**Background**: EUV lithography uses 13.5-nanometer extreme ultraviolet light to create intricate patterns on semiconductor substrates and is currently the primary method for mass-producing high-precision processors. High-Bandwidth Memory (HBM) differs from conventional memory by stacking multiple DRAM dies vertically and placing them next to the AI chip to enable extremely fast data transfer, preventing expensive GPUs from sitting idle.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://blockwest.co/learn/what-is-hbm-why-is-there-an-ai-memory-shortage/">What is HBM , and why is there an AI memory ... | BlockWest Learn</a></li>
<li><a href="https://siliconanalysts.com/analysis/asml-euv-2026-europe-china-export-controls-fab-capex">The Lithography Chokepoint: ASML EUV Shipment Ramp…</a></li>

</ul>
</details>

**Discussion**: Users expressed concern that the manufacturing of AI chips relies on a single Dutch company (ASML), creating a critical chokepoint in the supply chain. Some observers noted that this capital-intensive wave creates an asymmetrical landscape where startups can no longer rely on commodity hardware for innovation, while others speculated about future bottlenecks involving energy and heat dissipation as silicon prices drop.

**Tags**: `#AI Hardware`, `#Semiconductors`, `#Supply Chain`, `#EUV Lithography`, `#HBM`

---

<a id="item-3"></a>
## [Jailbroken Switch 2 Runs Dark Souls III via New Steam Client](https://www.techpowerup.com/356174/jailbroken-nintendo-switch-2-runs-dark-souls-iii-through-an-unofficial-steam-client) ⭐️ 8.5/10

Developer Marcus Andre has released Steamgrator, an open-source tool that enables the jailbroken Nintendo Switch 2 to run PC games locally. It successfully runs Dark Souls III using Wine and FEX translation on the console's NVIDIA hardware. This breakthrough highlights the high-performance capabilities of the Switch 2's hardware, showing it can handle complex PC titles. It demonstrates the advancing maturity of emulation and transpilation technologies within the homebrew community. The demo shows Dark Souls III running at 27-29 FPS, with a 3 GB RAM limit for reliability, though heavier games may crash. The tool relies on the kaiHEN environment, but Nintendo has reportedly patched the specific software-only jailbreak required for it.

rss · TechPowerUp News · Dec 27, 23:36

**Background**: FEX is a translation layer that converts x86 processor instructions into ARM-compatible code, allowing PC games to run on Arm-based devices. Wine is a compatibility layer that enables Windows applications to run on non-Windows operating systems. The Switch 2's NVIDIA chip provides the graphical power needed to translate and render these PC games locally.

**Tags**: `#Nintendo Switch 2`, `#Jailbreaking`, `#Emulation`, `#Steam`, `#PC Gaming`

---

<a id="item-4"></a>
## [NVIDIA Commits to Frontier AI Model Development via Open Model Families](https://www.techpowerup.com/356171/nvidia-plans-top-tier-ai-models-leaves-the-specializing-to-partners) ⭐️ 8.5/10

CEO Jensen Huang confirmed that NVIDIA will operate as a frontier AI model company, focusing on five open model families: Nemotron, Cosmos, GR00T, Alpamayo, and BioNeMo. The company plans to release Nemotron 4 Super in early 2027, betting on this new model to compete in language tasks while leaving specialized applications to partners like Perplexity and Mistral. This strategic shift moves NVIDIA beyond its traditional role as a hardware supplier, directly influencing the AI ecosystem by offering open base models for specialized industries. It creates a new competitive dynamic where NVIDIA sets the foundation for physical and biological AI while major players like OpenAI and Anthropic remain focused on general-purpose models. Nemotron 4 is expected to close the gap in language capabilities, with variants like Ultra and Lightning following the initial Super release. Recent collaborations show partners pre-training their own models, such as Mistral's 5 Nano and 5 Flash, alongside NVIDIA's team, reinforcing the 'open base, specialized partner' workflow.

rss · TechPowerUp News · Dec 27, 22:52

**Background**: NVIDIA has historically focused on graphics processing units and AI accelerators, but it has been expanding into software and models through its Isaac and BioNeMo platforms. Open model families refer to AI architectures and weights made publicly available for developers to fine-tune or deploy, as opposed to the closed, proprietary models typical of the largest AI labs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/ai/cosmos/">NVIDIA Cosmos : Physical AI Development Platform</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#AI Models`, `#Open Source`, `#Hardware Strategy`, `#Generative AI`

---

<a id="item-5"></a>
## [Trump links US chip export bans to WWIII risk over Taiwan](https://www.tomshardware.com/tech-industry/semiconductors/trump-warns-new-chip-export-restrictions-could-spur-china-to-invade-taiwan-trigger-world-war-iii-says-taiwan-is-china-demands-emergency-meeting-with-congress) ⭐️ 8.5/10

Donald Trump has warned that new export restrictions on advanced processors will accelerate China's push for semiconductor independence, a development he argues could escalate tensions and trigger World War III. By explicitly connecting commercial technology policy to existential military conflict, the warning elevates semiconductor export controls from a competitive issue to a top-tier national security concern. The core of the warning is the feedback loop where restricting US chip access drives China to build a fully indigenous semiconductor supply chain, which in turn deepens technological and geopolitical friction.

rss · Tom's Hardware · Dec 27, 23:20

**Background**: Since 2018, the US government has progressively tightened export controls on advanced semiconductors to counter China's technological advancements. China has responded with a whole-of-nation effort to achieve self-sufficiency in chip production, reducing reliance on US technology.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AXWmdhe6nk-tazHlUAEx7WB91rNMAnJyinZD-0xKgZwZvm6mVCzJApXW2oTUkJ6lr96ADYmNu6uqEaD4xO52rRJt3u-Fbh2VHh-j1c3bgG5fyTP1oUArg2tg1-RybmALPkLBDLxrytmj9-TliqcsIue42cnNJZ09or8q4DOfjW6VdFeFNSL0OKck9QP72wh6Oo51lklvVIY_jpWG3hbWQC9-7wJUTfph9bHhvpZInEHcynUFocfwz-7Zj9PRuFwK8lf9Ag">The Limits of Chip Export Controls in Meeting the China Challenge | CSIS</a></li>

</ul>
</details>

**Tags**: `#Geopolitics`, `#Semiconductors`, `#US-China Relations`, `#Tech Industry`, `#Export Controls`

---

<a id="item-6"></a>
## [M4 Max Linux Achieves 2.8x Battery Life Over macOS](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 8.0/10

A technical report demonstrates that running Linux on the M4 Max MacBook Pro achieves up to 2.8 times the battery life of the native macOS system. This performance gain is driven by significantly lower idle power consumption and more efficient utilization of efficiency cores during background tasks. This breakthrough significantly strengthens the case for Linux on Apple Silicon as a premier environment for professional developers who require high power efficiency. It potentially opens a 'new golden age' for power users who want the configurability of Linux combined with Apple's superior hardware design. The Linux system idles at 2.56W compared to 4.78W on macOS, resulting in idle battery life of 39 hours versus 21 hours. Readers should note that these results were obtained under specific conditions of low screen brightness and short 12-second sampling intervals, and that the system keeps the GPU in a zero-wakeup state for static desktops.

hackernews · cwaffles · Dec 28, 00:56 · [Discussion](https://news.ycombinator.com/item?id=51080048)

**Background**: Asahi Linux is a specialized project that ports the open-source Linux kernel to Apple's proprietary M-series silicon, which lacks official public documentation. Unlike macOS, Linux on these Macs can offer more fine-grained control over power management and system configuration, which is highly valued by software engineers and system administrators.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://asahilinux.org/">Asahi Linux - Linux on Apple Silicon</a></li>
<li><a href="https://www.techpowerup.com/328404/apple-m4-max-cpu-faster-than-intel-and-amd-in-1t-nt-benchmarks">Apple M 4 Max CPU Faster Than Intel and AMD in... | TechPowerUp</a></li>

</ul>
</details>

**Discussion**: The community generally views this data as highly promising for Linux on Apple Silicon, though some users highlight the importance of test caveats like low brightness and short sample times. Commenters also expressed a desire for other manufacturers, like Lenovo, to produce similar ARM64 laptops with the same level of battery efficiency and hardware features.

**Tags**: `#Linux`, `#Apple Silicon`, `#Power Management`, `#Asahi`, `#M4 Max`

---

<a id="item-7"></a>
## [New Algorithm Demonstrates GPU-Based JSON Parsing Using Parallel Prefix Sums](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

An article introduces a novel algorithm for parsing JSON on GPUs, leveraging parallel prefix sum operations to handle the process. The work aims to share the underlying algorithm and showcase the performance of a library called 'pleasant'. Moving JSON parsing to GPUs could significantly accelerate data processing in high-performance computing and analytics pipelines, particularly for large batches of documents. This approach offers a potential path to overcoming CPU bandwidth and latency limits in data-heavy workloads. The technique applies parallel scan (prefix sum) to JSON parsing, a concept noted for its novel application to state machines. While promising for large data, the practical benefit depends on overcoming the overhead of data transfer to the GPU, making it most relevant for large files or batches where results remain on-device.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**Background**: JSON parsing is a fundamental step in data processing, traditionally handled by CPU libraries like simdjson which achieve gigabytes per second using SIMD instructions. GPUs, with their massive parallelism, are typically used for compute-intensive tasks, making JSON parsing an unconventional but potentially powerful application. Prefix sum, or parallel scan, is a fundamental parallel algorithm that computes the cumulative sum of a sequence, useful for tasks requiring order-dependent data transformation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ashvardanian/StringZilla">GitHub - ashvardanian/ StringZilla : SIMD, SWAR & GPU kernels for...</a></li>

</ul>
</details>

**Discussion**: Community members debated the practicality of GPU parsing, noting that overhead would negate gains for small documents, and highlighted the need for clear performance thresholds compared to existing libraries like simdjson. Some users provided benchmarks for other GPU tools like Metal-based ripgrep, suggesting that GPU acceleration is viable for selective, large-scale workloads but requires careful profiling of data transfer costs.

**Tags**: `#GPU`, `#JSON Parsing`, `#Algorithms`, `#High Performance Computing`

---

<a id="item-8"></a>
## [Japan Officially Recognizes 'Gyurareru', Slang for AI Job Loss, as Word of the Year](https://www.tomshardware.com/tech-industry/artificial-intelligence/japans-word-of-the-year-is-slang-for-someone-who-lost-their-job-because-of-ai-gyurareru-recognized-by-countrys-largest-dictionary-we-hope-no-readers-get-gyurarerud-in-2027) ⭐️ 7.5/10

Japan's largest dictionary has officially recognized 'gyurareru' as the word of the year for 2026. This internet slang describes a person who has been laid off due to Artificial Intelligence. The linguistic adoption of a specific term for AI-driven job displacement signals that this fear has moved from abstract concern to a recognized societal reality in Japan. It highlights the growing socioeconomic impact of AI on the labor market in a major tech economy. The term 'gyurareru' is etymologically derived from the word 'Singularity' (referring to the technological singularity) combined with the Japanese passive suffix. It is noted that the word spreads mainly among middle and high school students, using humor and self-deprecation to cope with the unknown.

rss · Tom's Hardware · Dec 27, 16:05

**Background**: The 'technological singularity' is a hypothetical point in the future when artificial intelligence becomes so advanced that it surpasses human intelligence. In Japan, major dictionaries annually select 'words of the year' to reflect societal trends and linguistic shifts. 'Gyurareru' encapsulates the modern anxiety of becoming obsolete through automated technological progression.

<details><summary>References</summary>
<ul>
<li><a href="https://ocj.com/2026/01/my-word-of-the-year/">My word of the year – Ohio Ag Net | Ohio's Country Journal</a></li>

</ul>
</details>

**Tags**: `#AI Impact`, `#Labor Market`, `#Sociology`, `#Japan`, `#Technology`

---

<a id="item-9"></a>
## [Jailbroken PS5 and PS5 Pro run Windows 11 natively in Geekbench 7](https://www.tomshardware.com/video-games/playstation/jailbroken-ps5-and-ps5-pro-run-windows-11-natively-in-geekbench-7-vulkan-score-of-101-048-rivals-desktop-rtx-4060) ⭐️ 7.5/10

Geekbench 7 results demonstrate that jailbroken PS5 and PS5 Pro consoles running Windows 11 achieve Vulkan performance comparable to desktop RTX 4060 graphics cards.

rss · Tom's Hardware · Dec 27, 14:20

**Tags**: `#Hardware`, `#Windows`, `#Gaming Consoles`, `#AMD`, `#Benchmarking`

---

<a id="item-10"></a>
## [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic engineers have confirmed the inclusion of a server-gated encrypted binary in Claude Desktop, sparking a heated debate in the community about client-side security risks, trust in AI inference providers, and the potential for remote code execution vulnerabilities.

hackernews · stefan_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**Tags**: `#AI Security`, `#Transparency`, `#Client-Side Security`, `#Anthropic`, `#Trust & Safety`

---

<a id="item-11"></a>
## [Analysis Argues PDF Solutions Becomes Infrastructure for Autonomous Semiconductor Manufacturing](https://semiwiki.com/eda/pdf-solutions/377421-pdf-solutions-from-a-niche-yield-improvement-software-company-to-a-toll-collector-on-semiconductor-autonomy/) ⭐️ 7.0/10

An industry analysis published on SemiWiki argues that PDF Solutions is transitioning from a niche yield improvement software company into a critical toll collector for autonomous semiconductor manufacturing. The thesis is supported by the company's shift toward gainshare models that tie revenue directly to customer yield improvements. This shift is significant because it positions PDF Solutions as essential infrastructure in the broader trend toward autonomous, data-driven semiconductor fabs. As the industry seeks to reduce human reliance in manufacturing, software that directly optimizes yield and data silos becomes a key lever for operational efficiency and cost savings. The analysis highlights that PDF Solutions' IYR (Integrated Yield Recovery) software covers overhead costs, while its gainshare model, which has become the majority of its engagements, provides the financial upside. The use of embedded TIBCO software allows the company to solve data silo problems that previously caused only local optimization.

rss · SemiWiki · Dec 27, 18:00

**Background**: PDF Solutions is a developer of software aimed at improving the yield of semiconductor manufacturing processes. Autonomous semiconductor manufacturing refers to a future state where machine learning and physics-informed AI continuously monitor equipment, predict failures, and optimize production without constant human intervention. Yield improvement is a critical economic factor in the semiconductor industry, as even small percentage increases in yield translate to significant cost savings for fab operators.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fool.com/earnings/call-transcripts/2020/02/14/pdf-solutions-pdfs-q4-2019-earnings-call-transcrip.aspx">PDF Solutions ( PDFS ) Q4 2019 Earnings Call... | The Motley Fool</a></li>
<li><a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6968960">Beyond Industry 4.0: Physics-Informed Autonomous Semiconductor ...</a></li>

</ul>
</details>

**Tags**: `#semiconductor`, `#PDF Solutions`, `#manufacturing`, `#industry analysis`

---

<a id="item-12"></a>
## [Linux 7.5 Benchmarks Reveal Major Gains on AMD Strix Halo](https://www.techpowerup.com/356179/linux-7-5-benchmarks-show-significant-performance-boosts-on-amd-strix-halo) ⭐️ 6.5/10

Early Linux 7.5 benchmarks indicate significant performance improvements in lightweight gaming and network throughput on AMD Strix Halo APUs, specifically on the Ryzen AI Max+ 395. These gains are attributed to new CPU scheduler enhancements that optimize resource management without relying on hardware updates. This development demonstrates that the new kernel scheduler can deliver meaningful performance boosts to modern AMD systems and potentially some Intel CPUs, improving efficiency for developers and gamers. It validates the value of Linux 7.5's focus on core scheduling improvements for real-world workloads, particularly in unified memory architectures like Strix Halo. The benchmarks showed that graphically intensive tasks saw minimal improvement, while lightweight games and Stress-NG tests recorded up to 35% gains. These comparisons were made between the new 7.5 kernel and the current stable 7.4 kernel, suggesting further improvements may follow as 7.5 matures toward its early 2027 release.

rss · TechPowerUp News · Dec 28, 03:18

**Background**: The AMD Strix Halo is a high-performance APU featuring 16-core Zen 5 architecture and integrated RDNA 3.5 graphics, designed for unified memory performance. The Linux kernel's CPU scheduler was recently revolutionized by the EEVDF (Earliest Eligible Virtual Deadline First) algorithm, which aims to replace the traditional CFS scheduler for better latency and fairness. These benchmarks are part of the Phoronix Test Suite, a standard tool for evaluating Linux hardware performance.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.kernel.org/scheduler/sched-eevdf.html">EEVDF Scheduler — The Linux Kernel documentation</a></li>
<li><a href="https://www.techpowerup.com/review/amd-ryzen-ai-max-395-strix-halo-mini-pc/">AMD Ryzen AI Halo Review - Local- AI Powerhouse... | TechPowerUp</a></li>

</ul>
</details>

**Tags**: `#Linux Kernel`, `#AMD Strix Halo`, `#Performance Benchmarks`, `#CPU Scheduler`, `#Phoronix`

---

<a id="item-13"></a>
## [PlayStation Privacy Policy Allows Sony to Train AI on Player Data](https://www.techpowerup.com/356175/playstations-new-privacy-policy-lets-sony-train-ai-on-player-data) ⭐️ 6.5/10

Sony's updated PlayStation Privacy Policy, effective September 29, 2026, permits the use of personal data, including gameplay recordings and messages, to develop and train artificial intelligence and machine learning models. Notably, the policy lacks a dedicated opt-out mechanism specifically for AI training. This policy shift raises significant privacy concerns by exposing sensitive consumer data to corporate AI systems without clear user control over that specific use case. It reflects a broader industry trend where tech giants leverage user-generated content to accelerate their own AI development. While Sony's closest available option limits device data to what is deemed necessary for service operation, it remains unclear if this restriction excludes AI training. The discrepancy between the policy's effective date and the notification timing suggests a gap in proactive user consent for this new data usage.

rss · TechPowerUp News · Dec 27, 23:58

**Background**: PlayStation collects various user data points, such as purchase history, gameplay clips, and messages, to support its online services. Machine learning models, which are increasingly used in gaming for tasks like upscaling graphics and optimizing game AI, require vast amounts of diverse data for effective training.

<details><summary>References</summary>
<ul>
<li><a href="https://newssnipe.com/gaming/playstation-privacy-policy-lets-sony-train-ai-on-your-data/">Sony privacy policy allows AI training on PlayStation player data</a></li>
<li><a href="https://cambridgeanalytica.org/big-tech-stories/playstation-privacy-policy-ai-training-51745/">PlayStation Privacy Policy Now Says Sony May Train AI on ...</a></li>

</ul>
</details>

**Tags**: `#AI Ethics`, `#Privacy`, `#Sony`, `#Machine Learning`, `#Consumer Data`

---

<a id="item-14"></a>
## [Roughly Here Estimates Location Using Network Latency](https://www.tomshardware.com/software/maps/roughly-here-website-estimates-your-location-using-network-latency-and-the-speed-of-light-in-fiber-optic-cables-latency-between-browser-and-public-servers-provides-an-approximate-area-helps-with-vpn-location-testing) ⭐️ 6.5/10

The website Roughly Here uses the latency between a user's browser and over 50 public servers to provide an estimated geographic area. This method leverages the finite speed of light in fiber-optic cables to approximate a user's location. This tool is particularly useful for verifying if a Virtual Private Network (VPN) is effectively masking a user's physical location. It offers a simple way to assess the accuracy of IP-based geolocation services without exposing sensitive data. The system sends requests to more than 50 public servers to triangulate the user's position based on response times. The estimate provides a rough area rather than a precise pinpoint coordinate due to the variable paths and speeds of data packets.

rss · Tom's Hardware · Dec 27, 17:35

**Background**: Network geolocation based on latency is a technique that uses the time it takes for data to travel between a user and known servers to infer distance. Since light travels at a fixed speed through fiber-optic cables, the time delay (latency) can be used to calculate approximate distances from multiple points, similar to triangulation in radio navigation.

**Tags**: `#Network Security`, `#Geolocation`, `#Latency`, `#Web Tools`, `#VPNs`

---

<a id="item-15"></a>
## [Asus Replaces PCIe Slots with Copper Cables on EPYC Venice Server Motherboard](https://www.tomshardware.com/pc-components/motherboards/asus-server-motherboard-ditches-onboard-pcie-slots-entirely-for-copper-cables-amd-epyc-venice-server-uses-mcio-and-mxio-to-route-192-pcie-6-0-lanes-instead) ⭐️ 6.5/10

Asus has introduced a server motherboard for the AMD EPYC Venice platform that eliminates traditional onboard PCIe slots entirely, routing 192 PCIe 6.0 lanes through MCIO and MXIO copper connectors instead. This design addresses signal integrity and thermal challenges at PCIe 6.0 speeds, signaling a shift toward cabled interconnects in high-density server architectures that rely on next-generation x86 CPUs. The MXIO connector uniquely combines signal and dedicated power contacts in a single receptacle, allowing it to support both cables and add-in cards, which simplifies the backplane design for dual-socket EPYC Venice systems.

rss · Tom's Hardware · Dec 27, 15:20

**Background**: AMD EPYC Venice is a sixth-generation server CPU built on TSMC's 2nm N2 node, featuring next-generation PCIe Gen 6 connectivity and support for up to 16 channels of MRDIMM memory. As data center I/O demands grow, traditional soldered PCIe slots struggle to maintain signal integrity at Gen 6 speeds, prompting vendors to explore cabled solutions using standardized connectors like MCIO to ensure reliable high-speed data transmission.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/motherboards/asus-server-motherboard-ditches-onboard-pcie-slots-entirely-for-copper-cables-amd-epyc-venice-server-uses-mcio-and-mxio-to-route-192-pcie-6-0-lanes-instead">Asus server motherboard ditches onboard PCIe slots entirely ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Epyc">Epyc - Wikipedia</a></li>
<li><a href="https://www.amd.com/en/products/processors/server/epyc/9006-series.html">AMD EPYC™ 9006 Server CPUs for AI-First Data Centers</a></li>

</ul>
</details>

**Tags**: `#Server Hardware`, `#PCIe 6.0`, `#Interconnects`, `#MCIO`, `#Motherboard Design`

---

<a id="item-16"></a>
## [AI access restrictions debated as 'pulling up the ladder'](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 6.0/10

Josh Strange published an essay arguing that restricting public access to powerful AI models is equivalent to 'pulling up the ladder,' which sparked a large online discussion about the relationship between law, justice, and societal stagnation. The debate specifically centers on whether civil disobedience is necessary to challenge unjust restrictions on technological tools. This debate is significant because it highlights the growing tension between corporate control of frontier AI and the public's need for these tools for research and independence. It raises fundamental questions about whether a society that suppresses 'criminal' acts of accessing technology is heading toward stagnation and the demise of civil liberties. The essay makes the explicit argument that 'law is not justice' and that historical progress, such as ending segregation or securing voting rights, required breaking the laws of the time. A commenter suggested that a more realistic goal than equality is 'independence,' which involves reducing dependence on specific AI labs by being prepared to switch to alternative LLMs.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**Background**: The 'pulling up the ladder' metaphor refers to the act of restricting access to a resource after one has benefited from it. In the context of AI, this applies to restrictions on pre-training data or access to frontier models that might limit individual researchers or smaller entities from advancing the technology. The concept of civil disobedience, as argued by the author, is the deliberate breaking of laws deemed unjust to force social progress.

**Discussion**: The community discussion reflects deep concern that the future of mathematical and scientific research may become exclusively accessible to a handful of large US corporations. Sentiment strongly supports the view that a crime-free society can lead to stagnation, with many agreeing that history proves civil disobedience is essential for ending slavery and advancing human rights.

**Tags**: `#AI Policy`, `#Social Commentary`, `#Civil Liberties`, `#Ethics`

---

<a id="item-17"></a>
## [40th Chaos Communication Congress features talks on fuzzing, formal verification, and CPU-free routing](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 6.0/10

The 40th Chaos Communication Congress (40C3) is underway in Hamburg, featuring technical talks on fuzzing, formal verification in Lean, and CPU-free routing among its agenda. The event, organized by the Chaos Computer Club, runs from 27 to 30 December 2026 at the Hamburg Messe. The Chaos Communication Congress is a major annual gathering for the hacker and security community, providing a platform for cutting-edge research in security, privacy, and technology. Specific discussions on formal verification and fuzzing address key industrial challenges in ensuring software safety and uncovering zero-day vulnerabilities. Notable talks include 'Formal verification in Lean,' leveraging a programming language and proof assistant used by AWS for authorizing policy language, and 'Routing ohne CPU' (Routing without CPU). Fuzzing is highlighted as a technique for automated software testing that uses random inputs to detect vulnerabilities.

hackernews · sebastian_z · Dec 27, 15:05 · [Discussion](https://news.ycombinator.com/item?id=51074580)

**Background**: The Chaos Communication Congress (CCC) is an annual four-day conference on technology, society, and utopia, focused on security, cryptography, and privacy. Lean is an open-source programming language and proof assistant that enables formally verified code. Fuzz testing is a dynamic application security testing method that aims to detect known, unknown, and zero-day vulnerabilities by feeding invalid or unexpected data into programs.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/startpage.html">40th Chaos Communication Congress</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://www.bugcrowd.com/glossary/fuzz-testing/">Fuzz Testing | Bugcrowd</a></li>

</ul>
</details>

**Discussion**: Community members are discussing the event's livestreams and the ease of accessing content, with some expressing frustration over the lack of a better discovery mechanism. There is a sentiment that the selection of interesting talks has become more slim by the year, though specific talks like 'Fuzzing is not dead' and 'Formal verification in Lean' remain highly anticipated.

**Tags**: `#Security`, `#Chaos-Communication-Congress`, `#Formal-Verification`, `#Fuzzing`, `#CTF`

---

<a id="item-18"></a>
## [Modder Converts Xbox Series S into 7-Inch AMOLED Gaming Handheld](https://www.techpowerup.com/356173/modder-turns-xbox-series-s-into-gaming-handheld-with-1080p-amoled-display) ⭐️ 5.5/10

A hardware modder named u/wewillmakeitnow successfully converted an Xbox Series S into a 7-inch handheld gaming device featuring a 1080p AMOLED display. The project, dubbed the Xbox Series P, integrates custom controllers, a modified motherboard, and a bespoke cooling system into a portable form factor. This project demonstrates the feasibility of adapting high-performance console hardware into portable form factors, pushing the boundaries of what DIY enthusiasts can achieve with custom cooling and battery solutions. It inspires the modding community to explore similar conversions of other major consoles. The build requires trimming the original motherboard to fit the enclosure and employs a heat sink borrowed from a Gigabyte blower-style GPU cooler. The power system uses 18650 lithium-ion cells managed by an ESP32-S3 microcontroller with a built-in display for monitoring battery level and temperature.

rss · TechPowerUp News · Dec 27, 23:31

**Background**: Hardware modding involves modifying physical components of a device to achieve functions not intended by the original designer, such as changing form factors or improving performance. The Xbox Series S is a compact game console that uses a custom AMD processor, making it an interesting candidate for conversion into a handheld device due to its relatively low power requirements compared to larger consoles.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techpowerup.com/356173/modder-turns-xbox-series-s-into-gaming-handheld-with-1080p-amoled-display">Modder Turns Xbox Series S Into Gaming Handheld... | TechPowerUp</a></li>
<li><a href="https://en.wikipedia.org/wiki/Modding">Modding - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Hardware Modding`, `#Xbox Series S`, `#Handheld Gaming`, `#Custom PC`

---

<a id="item-19"></a>
## [Open-source Bookworm app turns PDFs and EPUBs into interactive 3D browser books](https://www.tomshardware.com/software/applications/open-source-web-app-turns-pdfs-and-epubs-into-3d-books-you-can-leaf-through-in-a-browser-bookworm-supports-annotations-bookmarks-and-encrypted-multi-device-sync) ⭐️ 5.5/10

Bookworm, an open-source browser-based web application, has been released to convert PDFs and EPUBs into interactive 3D books with lighting and animations. It supports annotations, offline access without an account, and encrypted multi-device syncing. This tool provides a more immersive digital reading experience using web technologies, appealing to users who prefer interactive and 3D-visualized content over traditional flat e-book readers. It empowers readers and developers to self-host the application, ensuring data privacy and control over their reading materials. The official web-based version of Bookworm stores user data locally within the browser rather than on a central server, though a self-hosted alternative is also available. The application is capable of functioning offline, removing the need for a continuous internet connection to read imported books.

rss · Tom's Hardware · Dec 27, 17:58

**Background**: PDF and EPUB are standard file formats used for digital publications, with EPUB designed specifically for reflowable text on e-readers and PDFs for fixed-layout documents. WebGL is a web API that allows high-performance 3D graphics and animations to be rendered directly inside standard HTML pages without requiring browser plug-ins. WebAssembly (Wasm) enables complex processing tasks, such as parsing large document files, to run efficiently and securely within the browser environment.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EPUB">EPUB - Wikipedia</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Tutorial">WebGL tutorial - Web APIs | MDN</a></li>
<li><a href="https://medium.com/@ahsanmubariz/building-a-fully-offline-pdf-parser-browser-ocr-and-spatial-docx-generator-31645a8d9c10">Building a Fully Offline PDF Parser, Browser OCR ... - Medium</a></li>

</ul>
</details>

**Tags**: `#Open-Source`, `#Web-Applications`, `#3D-Visualization`, `#E-Reading`, `#Browser-Based-Tools`

---

<a id="item-20"></a>
## [EZTV Compromised: 99.6% of Listings Redirect to Windows Malware](https://www.tomshardware.com/tech-industry/cyber-security/popular-torrent-site-eztv-hijacked-with-windows-malware-498-of-500-tested-listings-affected-some-antivirus-tools-fail-to-flag-it) ⭐️ 5.5/10

The popular TV torrent site EZTV was hijacked, with 498 out of 500 tested listings replaced by malicious .zip files containing a Windows executable. This compromise affects content dating back as far as 2016, including major series like 'Game of Thrones'. This incident poses a significant security risk to millions of users who rely on EZTV for content distribution, highlighting the persistent vulnerability of popular peer-to-peer platforms to malware campaigns. It demonstrates how trusted digital resources can be weaponized to bypass user skepticism and anti-virus detection. As of December 27, an earlier version of the malware went largely undetected, with only five of 63 anti-virus engines on VirusTotal flagging it. TorrentFreak researchers found that the malicious links seamlessly replaced the site's usual magnet and .torrent protocols with deceptive downloads.

rss · Tom's Hardware · Dec 27, 16:21

**Background**: EZTV is a prominent BitTorrent tracker known primarily for distributing television episodes via magnet links. A magnet link is a standard URI identifier in peer-to-peer networks that uses cryptographic hashes to point to specific files without requiring a central server. EZTV's history includes a controversial 2015 domain takeover by 'EZCLOUD LIMITED', which remains a point of discussion within the file-sharing community.

<details><summary>References</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Torrent-site-EZTV-hacked-to-deliver-Windows-malware-instead-of-TV-show-episodes.1489315.0.html">Torrent site EZTV hacked to deliver Windows malware instead ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/EZTV">EZTV - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Magnet_link">Magnet link</a></li>

</ul>
</details>

**Tags**: `#Cybersecurity`, `#Malware`, `#Torrents`, `#Security Incident`

---