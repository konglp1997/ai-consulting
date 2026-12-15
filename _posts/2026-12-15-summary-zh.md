---
layout: default
title: "Daily-Summary: 2026-12-15 (ZH)"
date: 2026-12-15
lang: zh
---

> 从 59 条内容中筛选出 9 条重要资讯。

---

1. [OpenAI 推出 Skydive：免手操作的语音优先桌面体验](#item-1) ⭐️ 9.0/10
2. [OpenAI 托管的预印本声称证明比尔猜想](#item-2) ⭐️ 9.0/10
3. [GPT-6.3 Astra 在 3D 建模与视频生成领域领先](#item-3) ⭐️ 8.0/10
4. [Oxide 发布 RFD 0801，规范 LLM 生成代码的技术评审](#item-4) ⭐️ 8.0/10
5. [开发者将 GTA Online 加载时间缩短 70%](#item-5) ⭐️ 8.0/10
6. [MIT 托管对 Alpöge、匿名者与 Claude 的 1400 万行 Lean 证明的验证](#item-6) ⭐️ 8.0/10
7. [美国网络安全公司 Kryptos Logic 为 Predator 间谍软件提供代码](#item-7) ⭐️ 8.0/10
8. [PeachSim：无需虚拟机的跨平台 iOS/Android 模拟器](#item-8) ⭐️ 8.0/10
9. [Meta 秘密“羊皮纸计划”曝光：切脊扫描 2000 万本书喂 AI](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI 推出 Skydive：免手操作的语音优先桌面体验](https://openai.com/index/meet-skydive/) ⭐️ 9.0/10

OpenAI 推出了 Skydive，这是一种免手操作的桌面计算体验，用户完全通过语音来控制电脑。该公告在 Hacker News 上引发了巨大反响，获得 1574 分和 1352 条评论，围绕该产品的方式展开了激烈讨论。 Skydive 代表了对语音优先交互作为主要计算范式的一次重大押注，可能重塑用户与 AI 助手及创意工具的交互方式。其反响凸显了业界对于语音能否在精密工作中取代键盘和鼠标的深刻分歧。 Skydive 会持续将整个桌面的实时视频流发送给模型（包括在执行操作期间），并将用户的声音直接作为音频 token 流输入模型。OpenAI 表示，Skydive 应用中的图像、视频和音频永远不会被存储或保留。

hackernews · OpenAI Blog · 12月14日 19:02 · [社区讨论](https://news.ycombinator.com/item?id=50895017)

**背景**: 语音用户界面已广泛应用于汽车、家庭自动化和操作系统中，但语音优先交互通常指主要接受语音输入的系统，有时辅以紧密集成的屏幕显示。免手操作的桌面计算旨在将这一范式扩展到完整的计算机控制，引发了关于精度、隐私以及将思维言语化的认知负担等问题。这场辩论呼应了人机交互领域长期以来的研究：键盘和鼠标等物理工具如何在创作过程中成为身体的延伸。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Voice_user_interface">Voice user interface - Wikipedia</a></li>
<li><a href="https://www.nngroup.com/articles/voice-first/">Voice First : The Future of Interaction? - NN/G</a></li>

</ul>
</details>

**社区讨论**: 评论者将其与电影《Her》相提并论——片中的电脑没有键盘或鼠标，但许多人对用语音取代精确的键盘输入表示怀疑。一些人提出了对与 AI 对话时的表现焦虑、非语言抽象思维的丧失，以及将整个桌面流式传输给 OpenAI 所带来的隐私风险的担忧。

**标签**: `#OpenAI`, `#voice-interface`, `#human-computer-interaction`, `#AI-assistants`, `#product-launch`

---

<a id="item-2"></a>
## [OpenAI 托管的预印本声称证明比尔猜想](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf) ⭐️ 9.0/10

一份托管在 OpenAI GitHub 仓库的预印本声称证明了数论中长期未解的比尔猜想，其证明还给出了费马大定理的一条更短路径。该论文日期为 2026 年 12 月 14 日，并在 Hacker News 上引发了广泛关注。 如果得到验证，这将是数论领域的重大突破，解决了一个推广费马大定理且自 1997 年起设有现金奖励的猜想。这也凸显了 AI 机构在产出和托管前沿数学研究方面日益增长的作用。 据报道，该证明使用了与 Alpöge 的“disc height”概念相关的近似“整数导数”概念，篇幅约为 Andrew Wiles 费马大定理证明的三分之一。该预印本尚未经过同行评审，而比尔奖要求成果发表在公认的同行评审场所。

hackernews · bananaflag · 12月15日 08:37 · [社区讨论](https://news.ycombinator.com/item?id=50902382)

**背景**: 比尔猜想由银行家兼业余数学家 Andrew Beal 于 1993 年提出，其内容是：若正整数 A、B、C、x、y、z 满足 A^x + B^y = C^z 且 x、y、z > 2，则 A、B、C 必有公共素因子。它推广了费马大定理，后者由 Andrew Wiles 在 1993–1994 年利用模形式和椭圆曲线证明。Beal 自 1997 年起为经同行评审的证明或反例提供现金奖励。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Beal_conjecture">Beal conjecture - Wikipedia</a></li>
<li><a href="https://mathworld.wolfram.com/BealsConjecture.html">Beal's Conjecture -- from Wolfram MathWorld</a></li>
<li><a href="https://en.wikipedia.org/wiki/Wiles's_proof_of_Fermat's_Last_Theorem">Wiles's proof of Fermat's Last Theorem - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者对这一潜在证明表示兴奋，有人指出其篇幅仅为 Wiles 证明的三分之一，却证明了一个更一般的猜想。其他人讨论了涉及近似整数导数和 disc height 的技术路径，也有人质疑这类快速数学突破是否会产生切实的科学影响，并请求解释该猜想。

**标签**: `#mathematics`, `#number-theory`, `#Beals-conjecture`, `#AI-for-math`, `#research`

---

<a id="item-3"></a>
## [GPT-6.3 Astra 在 3D 建模与视频生成领域领先](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

社区报告显示，OpenAI 的 GPT-6.3 Astra 在 3D 建模和视频生成任务上显著优于 Claude Opus 5.5 和 Fable 5.2 等先前模型，同时消耗的 token 大幅减少。用户分享了具体基准测试，表明 Astra 能以极低成本生成复杂的 3D 场景和动画。 这一能力飞跃可能重塑 AI 辅助的 3D 设计和视频制作工作流，使高质量生成内容以更低成本变得可及。它还凸显了在 AI 驱动的创意工作中，将廉价、一次性代码作为通用问题解决范式的转变。 GPT-6.3 Astra 是一个推理模型，拥有 1,050,000 token 的上下文窗口，支持 Fast 模式但不支持 Ultrafast 模式。社区基准测试显示它能生成详细的 3D 环境和 20 分钟动画电影，但部分输出仍包含人类能立即发现的错误。

hackernews · bigwheels · 12月15日 00:41 · [社区讨论](https://news.ycombinator.com/item?id=50899404)

**背景**: GPT-6.3 Astra 是 OpenAI GPT-6.3 系列的旗舰模型，定位于复杂编程、视觉设计和研究任务。Claude Opus 5.5 和 Fable 5.2 是 Anthropic 的竞争模型，其中 Fable 5.2 与 Mythos 5.2 共享底层模型，但在网络安全和生物研究能力上有更严格的限制。比较这些模型的基准测试通常评估智能水平、性能和定价特征。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.openai.com/api/docs/models/gpt-6.3-astra">GPT - 6 . 3 Astra Model | OpenAI API</a></li>
<li><a href="https://openrouter.ai/openai/gpt-6.3-astra">GPT - 6 . 3 Astra - API Pricing & Benchmarks | OpenRouter</a></li>
<li><a href="https://www.anthropic.com/claude-opus-5-5">Introducing Claude Opus 5 . 5 \ Anthropic</a></li>

</ul>
</details>

**社区讨论**: 社区反应压倒性地积极，用户分享了具体基准测试和成本对比。多位评论者指出 Astra 大幅降低了 token 消耗——一位用户报告仅使用 $200/月额度的 20-30%，而 Claude 需要整整一周的额度。一个值得注意的观察是，廉价的一次性代码已成为解决问题的通用方案，即使这通常看起来是浪费。

**标签**: `#AI`, `#3D modeling`, `#video generation`, `#LLM benchmarks`, `#generative AI`

---

<a id="item-4"></a>
## [Oxide 发布 RFD 0801，规范 LLM 生成代码的技术评审](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 8.0/10

Oxide Computer Company 发布了 RFD 0801（讨论请求），其中定义了一套技术评审的理念与流程，并明确针对由大语言模型编写的代码和注释作出规定。该文档主张开发者应亲自撰写代码注释以完成自我评审，同时认为人类监督应上移到更高的抽象层次。 随着 AI 辅助开发成为主流，各团队都在纠结 LLM 生成的代码需要多少人工评审，而 Oxide 的这份 RFD 是这一问题最早一批公开且详尽的工程政策之一。它可能影响其他组织如何设计评审流程，以及如何在自动化与人类责任之间取得平衡。 第 4.2 节专门讨论“由 LLM 撰写的代码注释”，认为撰写文字能迫使工程师检验自己的思路，而让 LLM 代写注释既剥夺了作者的这种自我评审，也因 LLM 文风具有明显特征而让他人更难评审代码。该 RFD 源于 Oxide 内部的意见分歧，以及网络上关于“评审者从未见过代码编写过程”这一现象的广泛争论。

hackernews · steveklabnik · 12月14日 19:25 · [社区讨论](https://news.ycombinator.com/item?id=50895419)

**背景**: Oxide Computer Company 从事机架级计算硬件与软件的研发，并使用“讨论请求”（RFD）来记录架构与流程决策，这一做法借鉴了 Go 提案、Rust RFC 和 Kubernetes 提案流程。RFD 0801 将这一形式用于回答一个现实问题：当代码越来越多地由 Claude 等 LLM 生成、并由 Greptile 等 AI 工具评审时，技术评审应当如何开展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/rfd/0801">RFD 801 Technical Review at Oxide | Oxide</a></li>
<li><a href="https://rfd.shared.oxide.computer/">RFD | Oxide</a></li>
<li><a href="https://github.com/oxidecomputer/rfd-site">GitHub - oxidecomputer/rfd-site: Web frontend for browsing ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者普遍赞赏第 4.2 节关于 LLM 撰写注释的观点，不少人分享了各自公司的做法：有公司允许 AI 评审工具 Greptile 对评分为 5/5 的 PR 直接放行而无需人工评审（关键模块的代码所有者限制除外），另一家公司则用 Claude 评估 PR 的风险等级来决定是否需要人工评审。Oxide 工程师 Bryan Cantrill 也参与了讨论，说明该 RFD 源于公司内部的分歧，并希望看到其他组织就此问题的相关文章。

**标签**: `#code-review`, `#LLM`, `#software-engineering`, `#engineering-process`, `#AI-assisted-development`

---

<a id="item-5"></a>
## [开发者将 GTA Online 加载时间缩短 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) ⭐️ 8.0/10

一位开发者通过逆向工程分析了 GTA Online 的加载过程，发现了游戏代码中隐藏的性能瓶颈，将加载时间缩短了约 70%。Rockstar 随后认可了这一修复，并据报道向该开发者奖励了 10,000 美元。 这一案例表明，大型商业游戏中一个被忽视的低效问题就可能严重损害用户体验，也凸显了逆向工程和性能分析在游戏开发中的价值。同时，它也说明社区驱动的调试能够带来切实改进，并获得大型工作室的认可。 调查聚焦于加载代码中的单线程 CPU 瓶颈，游戏在启动时执行了大量不必要的工作——据报道涉及 JSON 解析器和哈希冲突。开发者将分析发布在详细的博客文章中，该修复后来得到了 Rockstar 的验证。

hackernews · ohy · 12月14日 18:00 · [社区讨论](https://news.ycombinator.com/item?id=50893962)

**背景**: GTA Online 是《侠盗猎车手 V》的多人模式，长期以来因加载缓慢而臭名昭著，且发售多年后几乎没有改善。逆向工程是指分析已编译软件以理解其行为，而性能分析有助于定位消耗过多 CPU 时间的代码路径。在本案例中，开发者利用这些技术将加载延迟追溯到某个特定的解析例程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/">How I cut GTA Online loading times by 70%</a></li>
<li><a href="https://news.ycombinator.com/item?id=50893962">I cut GTA Online loading times by 70% (2021) | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞这项工作堪称深度技术调试的经典案例，一些人分享了类似经历，例如《罪恶装备：奋战》在发售时发出的 127 个顺序 HTTP 请求。其他人则反思了此类调查的价值，并指出最初的 Hacker News 帖子获得了 3,883 分和 699 条评论。

**标签**: `#performance-optimization`, `#game-development`, `#debugging`, `#reverse-engineering`, `#software-engineering`

---

<a id="item-6"></a>
## [MIT 托管对 Alpöge、匿名者与 Claude 的 1400 万行 Lean 证明的验证](https://math.mit.edu/~drew/alpoge-anon-claude/index.html) ⭐️ 8.0/10

MIT 发布了一个验证页面，用于核查由 Alpöge、一位匿名贡献者和 Claude 共同完成的 1400 万行 Lean 证明；该页面以 14 个压缩包（共 225 MB）的形式发布了带哈希值的源代码，以及 Alpöge 提供的 41 个陈述文件。页面确认证明已按收到时的原样通过检查，但社区正在争论这一庞大代码库究竟代表真正的复杂逻辑，还是主要是经过混淆的数据。 这是一个不同寻常的案例：对 AI 辅助的形式化证明进行独立验证，且规模空前，它提出了数学界应如何审计机器生成证明的紧迫问题。其结果可能影响 AI 辅助数学和形式化验证领域对透明度与可复现性的标准。 发布的 Lean 源代码包含 175,187 个文件和 17,374,215 行，其中 15,531,759 行是代码（既非空行也非注释）；验证页面提供了 14 个带 SHA-256 哈希值的压缩包，以及 Alpöge 于 2026 年 12 月 7 日发布的 41 个陈述文件。评论者指出，混淆是系统性的，不仅限于定理名称，还涉及变量名和结构；另有报道称，一项独立工作将 GRH 证明从 1700 万行缩减到了 7.6 万行。

hackernews · slopinthebag · 12月15日 00:05 · [社区讨论](https://news.ycombinator.com/item?id=50899093)

**背景**: Lean 是一个开源证明助手和函数式编程语言，基于带归纳类型的构造演算，用于形式化验证数学证明和软件。Alpöge 声称与 Claude 合作找到了黎曼猜想及 Dirichlet L 函数的广义黎曼猜想的完整机器验证证明，其中 Claude 在最后阶段完成了大部分工作。由于 Lean 以机械方式检查证明，通过验证的证明在逻辑上是有效的，但其可读性和来源仍是独立的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/alpoge-anon-claude/index.html">Verification of the Alpöge – Anonymous – Claude Lean proofs</a></li>
<li><a href="https://news.ycombinator.com/item?id=50899093">Verification of the Alpöge – Anonymous – Claude Lean Proofs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者不确定这 1400 万行究竟是真正的复杂逻辑还是主要是数据表，其中一人指出混淆是系统性的，远不止于定理名称。其他人提到了早前的讨论帖，并将这一规模与据称 1300 万行的 Wiles 费马证明 Lean 版本相比较，认为仅凭规模并不算空前。

**标签**: `#formal-verification`, `#lean`, `#ai-mathematics`, `#proof-assistants`, `#obfuscation`

---

<a id="item-7"></a>
## [美国网络安全公司 Kryptos Logic 为 Predator 间谍软件提供代码](https://www.lighthousereports.com/investigation/hidden-exploits/) ⭐️ 8.0/10

Lighthouse Reports 的一项调查披露，美国网络安全公司 Kryptos Logic 提供了用于驱动 Intellexa 联盟所售 Predator 间谍软件的漏洞利用代码。该报道详细说明了 Kryptos Logic 的代码如何被整合进 Predator 的攻击链，引发了对商业零日漏洞交易法律与道德边界的审视。 这一发现提出了严肃问题：美国公司是否应为提供的漏洞利用代码最终流入针对记者、政治人物和活动人士的商业间谍软件而承担责任。它也凸显了美国出口管制的漏洞以及零日漏洞市场问责机制的缺失，该市场在很大程度上处于法律灰色地带。 调查追踪了 Kryptos Logic 向 Intellexa 提供的具体漏洞利用代码，国际特赦组织也已发布技术报告分析其中许多漏洞。Kryptos Logic 是一家总部位于美国的威胁情报公司，据称因阻止 WannaCry 勒索软件而闻名的研究员 Marcus Hutchins 曾在该公司工作至 2024 年。

hackernews · bhrlady · 12月14日 17:30 · [社区讨论](https://news.ycombinator.com/item?id=50893491)

**背景**: Predator 是由 Cytrox 开发、以 Intellexa 品牌销售的商业移动间谍软件，用于秘密监控 iOS 和 Android 设备。2023 年美国商务部将 Cytrox 相关实体列入实体清单，2024 年 3 月美国财政部以贩卖网络漏洞利用为由制裁了 Cytrox 和 Intellexa 联盟。零日漏洞是此前未知的软件漏洞，可被以数百万美元的价格出售给政府和私人买家，该交易同时存在于合法与非法渠道中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Predator_(spyware)">Predator (spyware)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Marcus_Hutchins">Marcus Hutchins - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Market_for_zero-day_exploits">Market for zero-day exploits - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者就美国出售零日漏洞的法律限制展开辩论，有人询问执法是否有力还是资源不足。其他人认为，无责任的廉价软件开发与情报机构对零日漏洞稳定供应的兴趣共同造就了一个扭曲的生态系统，并指出 AI 使后果更加严重。一位评论者链接了国际特赦组织对这些漏洞的技术分析，另一位则询问 Marcus Hutchins 是否在 Kryptos Logic 工作至 2024 年。

**标签**: `#cybersecurity`, `#spyware`, `#zero-day-exploits`, `#export-controls`, `#investigative-journalism`

---

<a id="item-8"></a>
## [PeachSim：无需虚拟机的跨平台 iOS/Android 模拟器](https://peachsim.com/why) ⭐️ 8.0/10

PeachSim 推出了一款跨平台模拟器，它能够将未经修改的 iOS 和 Android 应用针对自定义的平台框架实现进行编译，然后通过一个原生 C++ 引擎进行渲染，该引擎可在 macOS、Linux、iOS 上原生运行，并通过 WebAssembly 和 WebGPU 在浏览器中运行。 这种方法有望实现移动应用的轻量级测试，特别是对于 AI 智能体而言，无需 Android 模拟器等虚拟机的开销，也无需为 Xcode 和 iOS 模拟器所需的 Mac 硬件付出高昂成本。 PeachSim 声称一次点击测试耗时 1.53 秒，而传统模拟器需要 11 秒，但社区成员指出主页演示存在卡顿、帧率低以及可能的性能相关 bug，部分人对 7 倍加速的说法表示质疑。

hackernews · nwienert · 12月14日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50894740)

**背景**: 传统的移动应用测试依赖于平台特定的模拟器或仿真器：苹果的 iOS 模拟器需要 macOS 和 Xcode，而 Android 模拟器则运行完整的虚拟机。这些工具资源消耗大，通常不适合大规模自动化智能体测试。PeachSim 采用了不同的路线，将应用源代码针对其自有的框架实现进行编译，并使用可移植的 C++ 渲染引擎，通过 WebAssembly 和 WebGPU 实现浏览器端执行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.apple.com/documentation/xcode/creating-a-static-framework">Creating a static framework | Apple Developer Documentation</a></li>
<li><a href="https://macfree.dev/blog/how-to-compile-an-app-for-ios">How to Compile an App for iOS (Unity, Native and Cross-Platform)</a></li>
<li><a href="https://developer.apple.com/documentation/xcode/creating-a-multi-platform-binary-framework-bundle">Creating a multiplatform binary framework bundle | Apple ...</a></li>

</ul>
</details>

**社区讨论**: 社区表现出浓厚兴趣，有人建议支持 Android 作为 iOS 应用的宿主以简化 SwiftUI/UIKit 移植，并对轻量级智能体测试工具表示期待。然而，评论者对 7 倍加速的说法表示怀疑，指出演示中存在卡顿和 bug，并对这类项目的长期维护负担表示担忧。

**标签**: `#iOS`, `#Android`, `#simulation`, `#WebAssembly`, `#mobile-development`

---

<a id="item-9"></a>
## [Meta 秘密“羊皮纸计划”曝光：切脊扫描 2000 万本书喂 AI](https://www.politico.com/news/2026/12/14/project-vellum-inside-metas-effort-train-ai-on-millions-of-books-without-paying-the-authors) ⭐️ 8.0/10

据 Politico 12 月 14 日报道，新解封的法庭文件显示，Meta 正秘密推进名为“Project Vellum”（羊皮纸计划）的项目，计划采购最多 2000 万本实体书，切脊扫描后销毁，用于训练其 Muse Spark 系列大模型。内部备忘录显示，Meta 与供应商已买下或预订市面上所有新扫描仪及未来两个月的新机供货，高层还评估过斥资数千万美元在数周内购入百万册的方案。 该报道揭露了企业在不向作者付费的情况下大规模秘密获取并数字化图书的行为，对整个 AI 行业的版权、伦理和供应链问题提出了重大质疑。这也表明 AI 实验室对高质量训练数据的争夺已激烈到足以扭曲全球硬件市场的程度。 该项目重点锁定 STEM 教材，内部代号为“黄金清单”；Meta 已承认首席 AI 官 Alexandr Wang 与 CFO Susan Li 参与其中，原告则指控封存证据指向 CEO 扎克伯格亦在局中。Meta 发言人援引 2025 年 Anthropic 案的合理使用裁定，辩称买书扫描供内部训练属于合理使用，但该裁定针对的是 Anthropic 而非 Meta 的 Project Vellum。

telegram · zaihuapd · 12月15日 01:20

**背景**: 训练大语言模型需要海量文本，而图书因其高质量、长篇的内容被视为宝贵数据，但大规模合法获取并不容易。在 2025 年 6 月的 Bartz v. Anthropic 案中，美国地区法院裁定用合法获得的图书训练 AI 属于合理使用，但保留超过 700 万份盗版副本则不构成合理使用，Anthropic 随后以至少 15 亿美元达成和解。切脊扫描——切掉书脊以便书页送入高速扫描仪——是一种已知的快速数字化手段，而 Meta 并非唯一采用这一做法的科技巨头。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/14/project-vellum-inside-metas-effort-train-ai-on-millions-of-books-without-paying-the-authors">‘ Project Vellum ’: Inside Meta ’s effort to train AI on millions of books ...</a></li>
<li><a href="https://www.ropesgray.com/en/insights/alerts/2025/06/from-books-to-bots-key-takeaways-from-the-anthropic-fair-use-decision-for-ai-developers">From Books to Bots: Key Takeaways from the Anthropic Fair Use ...</a></li>
<li><a href="https://www.ynetnews.com/tech-and-digital/article/rjaccyax7x">Meta planned to destroy up to 20 million books to feed its AI models</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright`, `#Meta`, `#book scanning`, `#legal issues`

---