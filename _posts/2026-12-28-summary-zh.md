---
layout: default
title: "Daily-Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 40 条内容中筛选出 3 条重要资讯。

---

1. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-1) ⭐️ 9.0/10
2. [Asahi Linux 7.4 报告详述 Apple Silicon 驱动进展](#item-2) ⭐️ 8.0/10
3. [特朗普拒签芯片出口管制法案，法案仍将于 1 月 1 日自动成法](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI 称其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，该猜想是七大千禧年大奖难题之一；相关证明已发布在 GitHub 上，距其 12 月 19 日提出较弱形式的证明仅隔 6 天。据称该模型在过程中还提出了两个新的数学理论，其中一个理论单独就横跨 4 篇配套长文。 如果得到独立验证，AI 证明千禧年大奖难题的更强形式将成为 AI 数学与自动定理证明领域的里程碑式突破，可能标志着攻克重大未解难题方式的范式转变。这也会加剧关于 AI 生成数学结论可靠性以及同行评审作用的讨论。 这些证明尚未经过独立审查或验证，也未完成正式的同行评审。伦敦数学教授 Abhishek Saha 表示，该模型的产出显示出类似递归自我改进的迹象，但这一说法仍未得到证实。

telegram · zaihuapd · 12月27日 13:53

**背景**: 伯奇和斯温纳顿-戴尔猜想由 Bryan Birch 与 Peter Swinnerton-Dyer 于 20 世纪 60 年代基于早期计算机实验提出，它通过预测椭圆曲线的秩等于其 L 函数在 s = 1 处的零点阶数，来描述定义椭圆曲线的方程的有理解集合。该猜想是克莱数学研究所于 2000 年选定的七大千禧年大奖难题之一，每道题的正确解答可获得 100 万美元奖金。自动定理证明是自动推理的一个子领域，研究如何用计算机程序推导数学定理，而近年来大语言模型的进展推动了 AI 辅助定理证明研究的快速增长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Millennium_Prize_Problems">Millennium Prize Problems - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Automated_theorem_proving">Automated theorem proving - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI-for-Mathematics`, `#OpenAI`, `#Millennium Prize Problems`, `#Automated Theorem Proving`, `#Research Breakthrough`

---

<a id="item-2"></a>
## [Asahi Linux 7.4 报告详述 Apple Silicon 驱动进展](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 Linux 7.4 进展报告，内容涵盖持续的内核上游化工作、可启动至帧缓冲的 M5 系列设备初始 DeviceTree，以及针对 Taptic Engine 触控板的新 HID 驱动。报告还介绍了 M3 的硬件加速虚拟化支持、MSR 视频处理驱动、改进的掌托误触抑制与触觉反馈，以及防止 96 kHz 播放时扬声器检测失败的 TAS2770 时钟边沿修复。 这些工作推进了在 Apple 不提供官方文档的 Apple Silicon Mac 上的 Linux 支持，而上游化的补丁惠及整个 Linux 内核，而不仅仅是 Asahi 用户。诸如 Taptic Engine 物理原理等详细逆向工程说明，也为其他 ARM Mac Linux 项目提供了有价值的公开参考。 报告解释称，Taptic Engine 是一个由电磁感应驱动的小型弹簧负载重物，能够实现精确计时的振动，使波前在触控板表面的指定点发生相长干涉。报告还指出，M5 的 DeviceTree 目前仅足以启动到帧缓冲中的企鹅画面，且 Touch ID 支持仍然缺失。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**背景**: Asahi Linux 是由 Hector Martin 发起的项目，通过逆向工程 Apple 缺乏官方公开文档的 SoC，将 Linux 内核及相关软件移植到 Apple Silicon Mac 上。其 m1n1 工具利用虚拟机监控器辅助的 MMIO 跟踪和 Python 集成，实现对 Apple 硬件的实时逆向工程。Taptic Engine 是 Apple 位于 MacBook 触控板内的触觉执行器，用于产生 Force Touch 的点击感。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.phoronix.com/news/Asahi-Linux-EOY2026">Asahi Linux Ending Out 2026 With Trackpad Improvements... - Phoronix</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞逆向工程解释的深度，有人称触控板拆解比他们见过的任何内容都更详细，另一人则特别提到采样率部分。多位用户表示相比 Aurora Silicon 等替代方案更偏好 Asahi Linux，但也有人表示会等到支持 Touch ID 后再安装。还有评论者要求对比各个 Linux-on-ARM-Mac 项目的现状，并指出 Asahi 采用人工编写的方式，而较新的项目则更多依赖氛围编程。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware drivers`

---

<a id="item-3"></a>
## [特朗普拒签芯片出口管制法案，法案仍将于 1 月 1 日自动成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但同时表示不会行使否决权，因此该法案将于 2027 年 1 月 1 日自动生效成法。该法案将严格的半导体出口管制写入联邦法律，包括硬件位置追踪、远程算力租赁限制、对盟友设备制造商的长臂管辖，以及针对 AI 模型蒸馏的新处罚措施。 该法案将芯片管制从行政规章升级为联邦法律，大幅压缩了行政部门单方面放松限制的空间，未来若要松绑必须经过国会修法。它还将美国管辖权延伸至 ASML、东京电子等盟友设备制造商，并堵住第三国转运和云端算力租赁等漏洞，标志着全球半导体与 AI 产业地缘政治格局的重大结构性转变。 法案将总处理性能（TPP）、DRAM 带宽等具体性能门槛写入法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，要求受控芯片配备位置验证机制，并规定同型号受控芯片对华及澳门的累计出货量不得超过其在美国境内交付量的 50%。民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍，商务部在批准任何出口许可证前须提前 15 天向国会提交申请；韩国三星电子和 SK 海力士在华存储芯片工厂获得豁免，但仍需每年申请特定设备许可。

telegram · zaihuapd · 12月28日 01:01

**背景**: 美国对华先进芯片出口限制此前主要依赖商务部工业与安全局（BIS）发布的行政规则，通过总处理性能（TPP）和 DRAM 带宽等门槛来判定哪些 AI 芯片需要许可证。由于这些属于规章而非法律，总统和行政部门保留了较大的收紧或放松裁量权，产业界也找到了经第三国转运或租用海外数据中心算力等绕道方式。新法案将这些管制转化为法律条文，增加硬件级追踪和对盟友设备供应商的长臂管辖，并首次将 AI 模型蒸馏纳入国家安全打击范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chipclaims.com/articles/eccn-3a090-tpp-performance-density-thresholds-2026-06-16">ECCN 3A090: The TPP Thresholds That Control AI Chips</a></li>
<li><a href="https://www.linkedin.com/pulse/copy-appraisal-chip-security-billact-boluwatife-majoyeogbe-jdekf">Chip Security Act (Appraisal)</a></li>
<li><a href="https://news.cgtn.com/news/2026-12-26/Japan-South-Korea-Europe-push-back-against-US-chip-export-controls-1Tc42Gf2sE0/p.html">Japan, South Korea, Europe push back against US chip export controls</a></li>

</ul>
</details>

**标签**: `#export-controls`, `#semiconductors`, `#AI-chips`, `#geopolitics`, `#policy`

---