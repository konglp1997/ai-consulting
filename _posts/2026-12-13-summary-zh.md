---
layout: default
title: "Daily-Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 28 条内容中筛选出 3 条重要资讯。

---

1. [OpenAI 发布 abc 猜想与扩展黎曼假设的 Lean 形式化证明](#item-1) ⭐️ 10.0/10
2. [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并导致预认证 DoS](#item-2) ⭐️ 9.0/10
3. [基于 GPU 的图像取证发现阿尔茨海默病论文中的重复使用图像](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 abc 猜想与扩展黎曼假设的 Lean 形式化证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

2026 年 12 月 12 日，OpenAI 在其公开数学仓库中新增了 12 篇由 AI 模型生成的数学预印本，声称给出了 abc 猜想、沙纽尔猜想以及扩展黎曼假设（蕴含经典黎曼假设）的 Lean 形式化证明。完整的 Lean 形式化代码约 10 万行（其中 abc 部分约 2.7 万行，超越性部分约 7 万行），不包括 mathlib。 如果这些结果得到验证，将解决数论中一些最重要的未解难题；而它们由 AI 生成并在 Lean 中经过机器检验，这一事实可能标志着数学研究方式的范式转变。该公告还加剧了 AI 实验室之间的竞赛，因为它距离 Anthropic 的 Levent Alpöge 提出竞争性声明仅过去数周。 据报道，该形式化已由 Andrew Sutherland 成功编译，但截至 2026 年 12 月尚未得到数学界的验证。这项工作还揭示了数论与张量欧几里得几何之间的显著联系，并且据称该扩展黎曼假设证明与 Alpöge 早先的广义黎曼假设证明相互独立。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Oesterlé 和 Masser 于 1985 年提出，研究整数加法结构与乘法结构之间的关系，可推出数论中许多著名结果；望月新一 2012 年声称的证明至今仍有争议。黎曼假设关于 zeta 函数的零点，是数学中最著名的未解问题之一，其对数域 Dedekind zeta 函数的推广称为扩展黎曼假设。Lean 是一个交互式定理证明器和依赖类型编程语言，要求证明经过计算机检验，其严谨性超越传统的同行评审。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者对结果的快速接连出现感到震惊，指出 OpenAI 此次发布的扩展黎曼假设证明与 Alpöge 早先的广义黎曼假设证明相互独立，从而在三周内出现了两个不同的黎曼假设证明。有人质疑 Alpöge 为何预先宣布结果却未发布，也有人强调了约 10 万行的形式化规模以及与张量几何的惊人联系。

**标签**: `#mathematics`, `#formal-verification`, `#Lean`, `#abc-conjecture`, `#Riemann-hypothesis`, `#AI-for-math`

---

<a id="item-2"></a>
## [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并导致预认证 DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

安全研究员 Mohammed al-Ramadany 于 2026 年 12 月 12 日披露，联发科专有的 mt_wifi 接入点驱动存在漏洞，允许攻击者绕过 WPA2 和 WPA3 认证、恢复 WPA3 SAE 会话密钥，并在认证前触发拒绝服务攻击，影响 GL.iNet、华硕、小米、TP-Link、Cudy 等品牌的路由器。这些漏洞在 GL.iNet GL-MT6000 路由器上得到演示，且研究员检查过的所有固件版本均未修复。 联发科是全球最大的 Wi-Fi 芯片组供应商之一，其驱动被大量家庭和小型企业路由器采用，因此这些漏洞可能使数百万网络面临无密码入侵和中断的风险。无需任何凭据即可绕过认证的能力破坏了 WPA2/WPA3 的核心安全保证，可能迫使厂商广泛发布紧急固件更新。 WPA2/WPA3 认证绕过分两步实现，并且在要求 PMF 的纯 WPA3 网络以及无需合法客户端的 WPA2-PSK 网络上同样有效；另一攻击通过重用过期的 SAE 登录来绕过认证。该驱动在内核中处理认证、握手、WPS 和密钥生成，研究员指出目前尚未分配 CVE 编号。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA2 和 WPA3 是 Wi-Fi 安全协议；WPA3 个人版使用对等实体同时认证（SAE），这是一种基于 Dragonfly 的密码认证密钥交换，取代了 WPA2 的共享预共享密钥模型。联发科的 mt_wifi 是一个专有驱动，主要在内核空间实现 Wi-Fi 接入点功能，包括认证和密钥管理。密钥恢复攻击试图从观察到的交换中推导出加密密钥，而预认证 DoS 发生在任何凭据验证之前。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver...</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://xab.info/en/posts/mediatek-wi-fi-driver-vulnerability-routers">MediaTek Wi-Fi Driver Under Threat: Passwordless Connection ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对影响的规模表示震惊，指出联发科的系统级芯片在路由器中无处不在，并且深受 OpenWrt 社区青睐。一些人将其与博通 Wi-Fi 协议栈的类似漏洞相提并论，该漏洞允许未认证的远程代码执行，且据称未获得 CVE 编号；还有人分享了一个真实案例：一台暴露在互联网上的 GL.iNet MT-6000 默认启用了 SSH 和密码认证。

**标签**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#networking`

---

<a id="item-3"></a>
## [基于 GPU 的图像取证发现阿尔茨海默病论文中的重复使用图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

研究员 Casey Handmer 使用一块成本不到 100 美元的 GPU，在周末进行了分析，将同一研究人员的每张图像区域与其他图像区域进行匹配，检测出阿尔茨海默病论文中重复使用的图像，这些图像经过了裁剪、缩放、旋转、镜像、重新着色和对比度反转等处理。 这表明低成本、自动化的图像完整性检查对个人研究者是可行的，引发了对期刊和出版商为何不 routinely 对每篇投稿进行此类检查的质疑，并凸显了阿尔茨海默病研究中严重的科学不端行为问题，可能削弱公众信任。 该方法仅限于比较同一作者的图像，并未将所有图像相互比对；此外，被撤回的论文往往丢失了图片文件，许多 NIH 作者手稿也从未有过这些文件，这给全面筛查带来了困难。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 科学出版物中的图像操纵是一个已知问题，研究表明大多数研究不端行为案件涉及图像操纵。一些期刊正在采用基于 AI 的自动化工具（如 Imagetwin 和 Proofig）在发表前筛查图像重复，但 adoption 并不普遍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/1802.06515">[1802.06515] Image Forensics: Detecting duplication of ... Image Forensics: Detecting duplication of scientific images ... [1802.06515] Image Forensics: Detecting duplication of ... Image Forensics: Detecting duplication of scientific images ... LEARNING TO IDENTIFY IMAGE MANIPULATIONS IN SCIENTIFIC ... ASM incorporates Imagetwin to address image duplication and ... Effective near-duplicate image detection using perceptual ...</a></li>
<li><a href="https://www.researchgate.net/publication/323276647_Image_Forensics_Detecting_duplication_of_scientific_images_with_manipulation-invariant_image_similarity">Image Forensics: Detecting duplication of scientific images ...</a></li>

</ul>
</details>

**社区讨论**: 评论者质疑为何期刊不在每篇投稿上运行此类检查，鉴于成本低廉；建议将方法扩展到比较所有图像而不论作者；并批评作者使用 AI 撰写文章以及关于照顾老人会暗淡年轻人未来的争议性言论。

**标签**: `#research-integrity`, `#image-forensics`, `#alzheimers`, `#gpu`, `#scientific-misconduct`

---