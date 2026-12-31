---
layout: default
title: "Daily-Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 45 条内容中筛选出 3 条重要资讯。

---

1. [NIST 加速向后量子密码学过渡的时间表](#item-1) ⭐️ 8.0/10
2. [Ladybird 独立浏览器引擎发布 Windows Alpha 版](#item-2) ⭐️ 8.0/10
3. [美国五机构联合呼吁加速后量子密码迁移](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [NIST 加速向后量子密码学过渡的时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 的密码算法过渡项目发布了更新且更激进的时间表，用于从易受量子攻击的算法迁移，包括在 2028 年 12 月 31 日之后弃用 P-384 及更大曲线上的 RSA 和椭圆曲线密码学。该指南详述于 NISTIR 8547，概述了向后量子数字签名和密钥建立方案过渡的官方方法。 这些时间表为政府机构设定了合规预期，并进而影响必须与之互操作的供应商和关键基础设施运营商，可能迫使 TLS、SSH 和代码签名生态系统进行广泛改造。加速的时间表表明，组织不能再将后量子迁移视为遥远的担忧。 该指南在 2028 年 12 月 31 日之后弃用 P-384 及更大曲线上的 RSA 和椭圆曲线密码学，而更小的曲线面临更早的截止日期；NISTIR 8547 于 2026 年 10 月定稿，并伴随一份优先考虑迁移的美国联合政府声明。这些时间表适用于易受量子攻击的公钥算法，本身并不为每个用例强制指定特定的替代算法。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**背景**: 后量子密码学是指旨在抵御量子计算机攻击的密码算法，量子计算机预计最终会破解 RSA 和椭圆曲线密码学等广泛使用的公钥方案。NIST 从 2016 年开始进行了多年的标准化竞赛以选择抗量子算法，现在正从标准化转向迁移指导。NISTIR 8547 是正式确定 NIST 过渡方法以及逐步淘汰易受量子攻击算法截止日期的报告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**社区讨论**: 评论者就时间表的紧迫性和实用性展开辩论：一些人推测是对 256 位椭圆曲线的经典攻击促成了加速的时间表，另一些人质疑在快速变化的时代两年期限是否现实，还有几人询问目前应为 SSH 密钥和 JWT 使用哪些算法的具体指导。一个反复出现的情绪是对非专业人士缺乏清晰、可操作建议的沮丧。

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#standards`

---

<a id="item-2"></a>
## [Ladybird 独立浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 浏览器计划发布了其从零构建的浏览器引擎的 Windows Alpha 版，起始版本为 2026.53.0，即日起可供下载。此前该引擎已推出 macOS 和 Linux 的 Alpha 版本。 Ladybird 是少数不基于 Chromium 的 Blink、Gecko 或 WebKit 的独立浏览器引擎之一，其 Windows 版本的推出扩大了浏览器多样性，并为嵌入式和桌面使用提供了潜在的非 Chromium 替代方案。此次发布引发了社区强烈关注，Hacker News 讨论获得 932 分和 460 条评论。 该项目目前为 Alpha 软件，部分网站可能无法正常工作，崩溃也在预期之内；用户可以在浏览器内报告损坏的网站。Ladybird 采用 BSD 2-Clause 许可证开源，由一家完全依靠捐赠资助的 501(c)(3) 非营利组织支持，赞助商包括 Cloudflare、FUTO、Shopify、Proton 和 37signals。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**背景**: 如今大多数浏览器都运行在少数几个引擎之一上：Blink（Chromium/Chrome）、Gecko（Firefox）或 WebKit（Safari），其中 Blink 因 Chrome 的市场份额以及众多基于 Chromium 的浏览器而占据主导地位。Ladybird 由专注于浏览器开发的非营利组织 Ladybird 浏览器计划从零构建，而非分叉现有引擎。该项目旨在提供一个真正独立、基于标准的浏览器引擎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_(web_browser)">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍热情高涨，称赞 Ladybird 是首个非常适合嵌入的非 Chromium 引擎，因其性能好、运行时小、API 良好且许可证合适，有人预计会出现类似 Electron/Tauri 的版本。其他人分享了内存基准测试（空载 112MB，打开 5-6 个重型网站约 1.5GB，关闭标签后迅速下降），并指出这是他们启动过的首个没有立即发出出站请求的浏览器。一些人观察到其 canvas 和 wasm 性能略慢于 Chrome，但认为对于从零构建的引擎而言已非常令人印象深刻，还有人指出 uBlock Origin 已可通过 Firefox 签名的 XPI 使用。

**标签**: `#browser-engine`, `#ladybird`, `#open-source`, `#web-standards`, `#software-release`

---

<a id="item-3"></a>
## [美国五机构联合呼吁加速后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

12 月 30 日，美国国家安全局等五家政府机构发布后续联合声明，呼吁加速向后量子密码迁移；美国国家标准与技术研究院（NIST）同日更新指南，将小于 384 位的椭圆曲线算法列为现已弃用，并规定 2027 年 12 月 31 日后禁用。声明还指出 DSA、已弃用的 Diffie-Hellman 组和配对密码是最脆弱的三类，需立即缓解，而 RSA 等算法将在 2028 年底后弃用、2032 年底后拟全面禁用。 这些针对具体算法的弃用和禁用日期为安全工程师提供了可执行的截止期限，而非泛泛警告，迫使各组织提前数年规划密码资产盘点和迁移工作。该指南直接影响 FIPS 和 CMMC 2.0 等合规框架，并表明易受量子攻击的公钥密码现已被视为紧迫的运营风险。 小于 384 位的椭圆曲线算法现已弃用，2027 年 12 月 31 日后禁用；RSA 等算法 2028 年底后弃用，2032 年底后拟全面禁用。声明将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱、需立即缓解的类别，而 NIST 已发布 ML-KEM、ML-DSA 和 SLH-DSA 等后量子标准，现在即可部署。

hackernews · ledoge · 12月30日 22:10 · [社区讨论](https://news.ycombinator.com/item?id=51125217)

**背景**: 后量子密码是指旨在抵御未来量子计算机攻击的密码算法。RSA、椭圆曲线密码（ECC）和 Diffie-Hellman 等经典公钥算法依赖于大数分解和离散对数的困难性，而足够强大的量子计算机运行 Shor 算法即可破解这些难题。NIST 已于 2024 年敲定首批后量子标准，包括用于密钥封装的 ML-KEM 以及用于数字签名的 ML-DSA 和 SLH-DSA；其 IR 8547 草案原提议 2030 年后弃用易受量子攻击的算法、2035 年后禁用，该时间表目前正在评估加速。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://casrai.org/news/nist-evaluates-accelerated-post-quantum-cryptography-deprecation-timeline-2026">NIST Evaluates Faster PQC Deprecation Timeline — CASRAI</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>

</ul>
</details>

**社区讨论**: 评论者反驳了“只是重复旧公告”的说法，指出该声明按算法类别甚至具体算法给出了更具体的指导，官方来源很有价值。其他人则担忧这些时间表会如何影响 NIST 800-171 和 CMMC 2.0 下的 FIPS 加密要求，质疑为何比特币在签名面临风险的情况下仍然上涨，并注意到此次对 Diffie-Hellman 和配对密码的关注比以往更突出。

**标签**: `#post-quantum-cryptography`, `#security`, `#NIST`, `#cryptography`, `#policy`

---