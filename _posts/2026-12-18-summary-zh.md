---
layout: default
title: "Daily-Summary: 2026-12-18 (ZH)"
date: 2026-12-18
lang: zh
---

> 从 46 条内容中筛选出 9 条重要资讯。

---

1. [Mistral 发布 Mistral 5 Nano 与 Flash 模型](#item-1) ⭐️ 8.0/10
2. [加拿大 C-22 法案通过，引发隐私保护强烈反弹](#item-2) ⭐️ 8.0/10
3. [Keycloak 严重认证绕过漏洞可导致账户接管](#item-3) ⭐️ 8.0/10
4. [1Password 自动填充泄露姓名、邮箱及部分卡号](#item-4) ⭐️ 8.0/10
5. [Magnolia 推出欧洲免费后量子证书颁发机构](#item-5) ⭐️ 8.0/10
6. [Anthropic 发布 AI 生成科学猜想并设立 1 亿美元验证资助计划](#item-6) ⭐️ 8.0/10
7. [Go 1.28 候选版发布：引入 vetfiles 与语法调整](#item-7) ⭐️ 8.0/10
8. [Pangram 误报悬赏被领取，引发 AI 检测器可靠性大讨论](#item-8) ⭐️ 8.0/10
9. [Linux 内核“Dirty Wrap”漏洞可致本地提权至 root](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Mistral 发布 Mistral 5 Nano 与 Flash 模型](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral AI 发布了 Mistral 5 Nano 和 Mistral 5 Flash 两款新模型，在基准测试中表现强劲，并实现了显著的参数效率提升。其中 Mistral 5 Nano 是一个总参数 95B、激活参数仅 7B 的混合专家模型，以约为平均前沿模型十分之一的规模提供了前沿级别的智能水平。 此次发布使 Mistral 在对成本敏感的模型层级中更具竞争力，Nano 在网络安全基准上的高分使其适合在普通硬件上持续运行安全扫描与审计。Flash 在数据分析基准中的表现使其进入同价位模型的帕累托前沿，标志着相比 Mistral 前几代产品的重大进步。 Mistral 5 Nano 采用混合专家架构，总参数 95B 中仅 7B 处于激活状态，是 Mistral 5 系列中速度最快、成本最低的模型，适合分类、抽取、路由和轻量级智能体等高吞吐任务。社区成员指出，Nano 可在 DGX Spark 或 Strix Halo 等硬件上以 5 位或 6 位量化本地运行，但量化可能会降低质量。

hackernews · terramex · 12月17日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=50940325)

**背景**: 混合专家（MoE）模型对每个输入只激活总参数中的一部分，从而让大模型以更低的计算成本和内存占用运行。参数效率已成为大语言模型市场的关键竞争维度，因为更少的激活参数意味着更便宜的推理成本，并可在消费级或工作站硬件上本地部署。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5 . Nano and Flash | Mistral</a></li>
<li><a href="https://openrouter.ai/mistralai/mistral-5-nano">Mistral 5 Nano - API Pricing & Providers | OpenRouter</a></li>

</ul>
</details>

**社区讨论**: 社区整体情绪积极，评论者认为 Nano 的网络安全基准分数适合持续运行的安全扫描，Flash 在数据分析上的强劲表现则是相比 Mistral 前几代的重大进步。也有人提醒，与 gpt-6.2-sol 等输出 token 消耗少得多的模型相比，Mistral 仍落后于帕累托前沿，另一些人则希望基准测试能反映真实使用情况。

**标签**: `#Mistral`, `#LLM`, `#model release`, `#benchmarks`, `#parameter efficiency`

---

<a id="item-2"></a>
## [加拿大 C-22 法案通过，引发隐私保护强烈反弹](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake) ⭐️ 8.0/10

加拿大 C-22 法案（《合法访问法》）于 2026 年 12 月获得御准，建立了合法访问框架，允许当局强制电信和在线服务提供商保留并提供数据。OpenMedia 称其通过是隐私与网络安全领域的“代际性错误”，该消息在 Hacker News 上获得超过 1200 分和 350 条评论。 该法律可能迫使 VPN、即时通讯应用和云服务商保留用户数据或构建访问能力，从而削弱端到端加密并损害加拿大作为科技友好司法管辖区的声誉。Windscribe 已宣布迁出加拿大，NordVPN 和 Signal 也威胁采取类似行动，预示着注重隐私的企业可能外流。 该法案于 2025 年底从早先的综合法案中拆分出来，形成 C-22 和 C-12，以便单独审议合法访问条款，并遭到所有反对党反对。Michael Geist 等批评者认为，该法律制造了政府自身威胁评估所警告的数据目标，而相关的 C-34 法案则引发了关于 AI 聊天机器人报告和数据保留要求的另一些担忧。

hackernews · laurex · 12月17日 14:24 · [社区讨论](https://news.ycombinator.com/item?id=50936183)

**背景**: C-22 法案又称《合法访问法》，是加拿大长期争论的框架，赋予执法和安全机构强制电信及在线服务提供商保留和披露数据的权力。“合法访问”提案在加拿大已流传数十年，但因隐私和加密方面的担忧而停滞。该法案在 2025 年底从更大的综合法案中拆分后通过，并遭到数字权利组织、VPN 提供商和加密通讯服务的反对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.michaelgeist.ca/2026/12/lawful-access-vs-cyber-security-how-bill-c-22-creates-the-data-target-the-governments-own-threat-assessment-warns-about/">Lawful Access vs. Cyber Security: How Bill C-22 Creates the ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lawful_Access_Act">Lawful Access Act - Wikipedia</a></li>
<li><a href="https://globalnews.ca/news/12196284/tech-company-fleeing-canada-bill-c22/">Windscribe says it is fleeing Canada over Liberal ‘lawful access’ bill ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持批评态度，但在实质内容上存在分歧：一些人呼吁组织起来抗争，并将其与美国《通信规范法》及 EFF 的兴起相类比；另一些人则要求对法案文本进行冷静分析，弄清哪些条款究竟允许了什么。数人指出 C-34 法案是对 AI 和隐私的隐蔽威胁，还有人主张开发者应构建更多去中心化、加密的应用以摆脱围墙花园。

**标签**: `#privacy`, `#canada`, `#legislation`, `#cybersecurity`, `#digital-rights`

---

<a id="item-3"></a>
## [Keycloak 严重认证绕过漏洞可导致账户接管](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

Keycloak 中被追踪为 CVE-2026-127227 的严重漏洞允许拥有有效代理账户的攻击者操纵认证会话中的活动用户，并以任意本地用户身份登录，包括领域管理员。该漏洞的成因是 Keycloak 在记录身份提供者代理登录流程已完成时，没有追踪是哪个用户完成了该流程。 Keycloak 是广泛使用的开源身份提供者，因此这一认证绕过和账户接管漏洞使许多组织的单点登录和访问控制面临风险。对于使用通行密钥或联合登录的部署尤其令人担忧，而且这是 Keycloak 近期一系列安全问题中的最新一例，可能促使团队重新评估其身份提供者选择。 该漏洞使拥有有效代理账户的远程攻击者能够绕过认证并冒充任意本地用户，包括领域管理员，且无需受害者的密码、多因素认证或任何交互。公开的概念验证（poc.py）已经发布，该问题同时影响通行密钥和联合登录流程。

hackernews · mahmoudimus · 12月17日 20:44 · [社区讨论](https://news.ycombinator.com/item?id=50942394)

**背景**: Keycloak 是一个开源的身份与访问管理解决方案，提供单点登录、用户联合和身份代理功能，其中 Keycloak 充当外部身份提供者与本地用户账户之间的代理。在代理登录流程中，用户通过外部提供者进行认证，Keycloak 将该身份映射到本地账户。该漏洞的根源在于认证会话中已完成流程的状态没有记录是哪个用户完成了流程，从而允许会话被操纵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127227">NVD-CVE-2026-127227</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127227">GitHub - dinosn/CVE-2026-127227: PoC for CVE-2026-127227 ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对该漏洞表示沮丧，并指出这并非 Keycloak 近期第一个安全问题，使其更难被推荐。一位用户警告说，从旧版本升级时可能遇到庞大的 EVENT_ENTITY 表在创建索引期间锁住数据库的问题，其他人则争论 Keycloak 庞大的功能集和复杂性是否相比更简单的替代方案带来了过大的攻击面。

**标签**: `#security`, `#keycloak`, `#authentication`, `#vulnerability`, `#open-source`

---

<a id="item-4"></a>
## [1Password 自动填充泄露姓名、邮箱及部分卡号](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 8.0/10

Terra Security 发布报告称，1Password 浏览器扩展的自动填充功能可能向恶意网页泄露用户的姓名、邮箱地址以及部分信用卡号。该披露引发了关于密码管理器浏览器扩展安全性及浏览器安全模型本身的广泛讨论。 1Password 是最广泛使用的密码管理器之一，该漏洞影响大量用户，并凸显了密码管理器向不可信网页注入敏感数据这一系统性风险。这也引发了关于浏览器扩展沙箱机制以及 Manifest V2 弃用是否正迫使密码管理器采用更不安全架构的质疑。 演示页面注明其检测仅在 Chrome、Edge 或 Brave 等基于 Chromium 的浏览器中运行，因此尚不清楚其他浏览器是否受影响。该报告属于漏洞披露而非范式转变，根本问题可能源于浏览器安全模型而非 1Password 特有的缺陷。

hackernews · mkmk · 12月17日 17:43 · [社区讨论](https://news.ycombinator.com/item?id=50939439)

**背景**: 密码管理器浏览器扩展会将凭据和其他保存的数据自动填充到网页表单中，这需要将敏感信息注入浏览器不可信的页面上下文。浏览器扩展运行在沙箱环境中，但自动填充功能必须与页面 DOM 元素交互，从而形成潜在攻击面。Manifest V2 的弃用迫使许多密码管理器将更多功能迁移到浏览器扩展本身，一些安全研究人员认为这一转变降低了安全性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://i-hls.com/archives/130991">Autofill Vulnerability Puts Password Manager Users at Risk - iHLS</a></li>
<li><a href="https://www.linkedin.com/pulse/hidden-threat-your-browser-how-dom-based-extension-clickjacking-das-2aupe">The Hidden Threat in Your Browser : How DOM-Based Extension ...</a></li>
<li><a href="https://www.itechguides.com/autofill-nightmare-40m-users-vulnerable-to-popular-password-managers-what-the-warning-really-means/">Autofill Nightmare: 40M Users Vulnerable To Popular Password ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为浏览器扩展是一种负担，原生自动填充集成更安全；有人指出 1Password 因 Manifest V2 弃用而将整个密码管理器迁入扩展，并将其宣传为改进。其他人则认为这是浏览器安全模型的失败而非 1Password 特有的问题，还有人询问该问题是否影响所有浏览器，以及保险库自动锁定和剪贴板清除等缓解措施是否有效。

**标签**: `#security`, `#password-managers`, `#browser-extensions`, `#privacy`, `#vulnerability-disclosure`

---

<a id="item-5"></a>
## [Magnolia 推出欧洲免费后量子证书颁发机构](https://blog.magnolia-ca.eu/hello/) ⭐️ 8.0/10

由 Geomys 团队（成员包括 Filippo Valsorda 等知名密码学与 PKI 人士）打造的 Magnolia 已在欧洲上线，这是一个免费的后量子证书颁发机构。该 CA 基于 Merkle Tree Certificates 和 ACME 签发机制，旨在免费提供可公开信任的后量子证书。 在业界加速向后量子密码迁移、并对证书颁发机构过度集中感到担忧的背景下，这一进展非常及时。一个由欧洲运营的免费后量子 CA 可以降低组织测试和采用抗量子 TLS 证书的门槛，同时提升 PKI 生态在地理和司法管辖上的多样性。 Merkle Tree Certificates 是一种抗量子的 X.509 证书，采用与现有证书不同的真实性验证方式，目前仍处于 IETF 草案阶段。由于 MTC 证书会被批量打包进一棵树中，签发过程可能需要客户端等待下一个发布的树头，这一点在社区讨论中被提出。

hackernews · toomuchtodo · 12月17日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50942178)

**背景**: 后量子密码（PQC）是指为抵御未来量子计算机攻击而设计的密码算法，而证书颁发机构是 Web 信任基础设施的关键组成部分，必须迁移到这些算法。Merkle Tree Certificates（MTC）是一种提议方案，通过将大量证书批量打包进一棵 Merkle 树并以包含性证明代替逐张签名，从而让后量子 TLS 证书保持较小体积。ACME（自动证书管理环境）是用于在 CA 与服务器之间自动化域名验证、证书签发和续期的协议。随着少数运营者主导公开信任的证书生态，人们对 CA 集中化的担忧日益增加。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digicert.com/blog/what-are-merkle-tree-certificates">What are Merkle Tree certificates? | DigiCert</a></li>
<li><a href="https://en.wikipedia.org/wiki/Automatic_Certificate_Management_Environment">Automatic Certificate Management Environment - Wikipedia</a></li>
<li><a href="https://www.keyfactor.com/education-center/what-are-merkle-tree-certificates/">What are Merkle Tree Certificates? - keyfactor.com</a></li>

</ul>
</details>

**社区讨论**: 评论者对团队的专业背景表示赞赏，有人提到自己曾与其中多数成员合作或使用过他们的软件，认为他们极具才华。其他人则提出了实质性的技术问题，包括批量 MTC 证书的 ACME 签发是否要求客户端轮询等待下一个树头发布，并建议向 ccTLD 运营者签发中间证书，以分散负载并提升主权与韧性。

**标签**: `#post-quantum cryptography`, `#PKI`, `#certificate authority`, `#Merkle Tree Certificates`, `#ACME`

---

<a id="item-6"></a>
## [Anthropic 发布 AI 生成科学猜想并设立 1 亿美元验证资助计划](https://www.anthropic.com/conjectures) ⭐️ 8.0/10

Anthropic 宣布了一批由 Claude 生成的科学猜想，并启动了一项总额 1 亿美元的资助计划，用于支持研究人员对这些猜想进行实验验证。每个入选猜想可获得 12 万美元现金和 10 万美元 Claude API 额度。 该计划将关于大语言模型能否产生真正新颖、可操作科学想法的争论推向新高度，而不仅仅是总结已有知识。它还引发了关于企业资助学术验证的正当性，以及 AI 生成假设能否真正加速生物学等领域发现的讨论。 从学术标准看资助条件相当优厚，但批评者指出湿实验室耗材成本很容易超过 12 万美元现金奖励，而且实验验证需要数据中心之外的实体实验室和机构。Anthropic 将这些猜想定位为 AI 能够成为产生值得追求想法的伙伴的证据。

hackernews · acossta · 12月17日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50938868)

**背景**: AI 系统此前已被用于生成数学猜想，例如以色列理工学院研究人员在 2021 年推出的 Ramanujan Machine，而基于大语言模型的科学假设生成也是一个活跃的研究方向。Anthropic 早在 2025 年 5 月就推出了 AI for Science Program，向从事高影响力项目（尤其是生物学和生命科学）的研究人员提供 API 额度。此次新公告将这一努力从提供工具扩展到资助对 AI 所提想法的实验验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/ai-for-science-program">Introducing Anthropic's AI for Science Program</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence">List of mathematical discoveries made with artificial ...</a></li>
<li><a href="https://support.claude.com/en/articles/11199177-anthropic-s-ai-for-science-program">Anthropic's AI for Science Program | Claude Help Center</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为这项科学工作有趣，但提出了几点担忧：数据中心无法进行生物学实验，因此瓶颈仍存在于 AI 之外；资助金额可能不足以覆盖湿实验室成本；企业资助学术验证可能带来激励问题，或成为商业利益的合法性展示窗口。

**标签**: `#AI for science`, `#Anthropic`, `#scientific discovery`, `#research funding`, `#LLM applications`

---

<a id="item-7"></a>
## [Go 1.28 候选版发布：引入 vetfiles 与语法调整](https://go.dev/doc/go1.28) ⭐️ 8.0/10

Go 1.28 候选版已发布，引入了用于共享静态分析检查的 vetfiles、新的复合字面量语法，以及 gofmt 行为的变化。该版本被描述为一次较大的发布，工具链和静态分析均有显著更新。 vetfiles 填补了库可用性方面的一大缺口，使库作者能够随库分发分析检查，而无需用户额外添加独立二进制文件到构建流程中，从而让 Go 分析框架更具共享价值。该版本还影响了众多 Go 开发者日常依赖的格式化和语法约定。 vetfiles 实验通过 GOEXPERIMENT=vetfiles 启用，且存在一个已知问题：当模块路径的第一个元素不含点号且被测包未导入分析器包时，go test 会失败。此外，cmd/gofmt 和 go fmt 不再将文档注释中的 ASCII 引号序列（如 '' 和 ``）改写为 Unicode 引号。

hackernews · typical182 · 12月17日 17:08 · [社区讨论](https://news.ycombinator.com/item?id=50938897)

**背景**: Go 是一种静态类型、编译型编程语言，以其基于 goroutine 和 channel 的内置并发模型而闻名。go vet 工具执行静态分析以检测可疑代码结构，其底层的 Analysis 框架允许开发者编写自定义分析器。复合字面量是 Go 中用于构造结构体、切片和数组的语法，而 gofmt 是强制统一代码风格的标准格式化工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/golang/go/issues/83821">cmd/go: GOEXPERIMENT=vetfiles go test fails with ...</a></li>
<li><a href="https://pkg.go.dev/cmd/gofmt">gofmt command - cmd/gofmt - Go Packages</a></li>
<li><a href="https://www.good.box/horizon/2026-12-18-2">Go 1.28 候选版发布：vetfiles 与 gofmt 调整 · goodBOX</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞 vetfiles 填补了库可用性方面的一大缺口，使分析框架更具共享价值，并指出此前很少有开发者为小型检查添加独立二进制文件。其他人强调 Go 的并发模型非常适合 Web 开发和智能体工程，而一位评论者则担心新的复合字面量语法类似 C++ 初始化的复杂性。

**标签**: `#Go`, `#programming languages`, `#release`, `#tooling`, `#concurrency`

---

<a id="item-8"></a>
## [Pangram 误报悬赏被领取，引发 AI 检测器可靠性大讨论](https://www.pangram.com/blog/false-positive-bounty-update-2026) ⭐️ 8.0/10

商业 AI 文本检测器 Pangram 宣布其误报悬赏已被领取，据称获奖案例是一首 2006 年的鲸鱼诗被判定为 AI 生成。该消息在 Hacker News 上引发高热度讨论（151 分、101 条评论），争论 AI 检测器是否可能真正可靠。 这一事件凸显了 AI 文本检测器依然脆弱，对依赖其进行评分或出版决策的学生、作者和机构都有直接影响。它还揭示了一个日益明显的反馈循环：人类写作正因大量接触 AI 生成文本而被塑造，从而削弱检测器所依赖的信号本身。 Pangram 声称其误报率接近万分之一，但批评者指出检测器在评论等短文本上通常更不可靠，且有一位研究者称花费了 715 美元试图领取该悬赏。研究还显示，部分 GPT 检测器对非母语英语写作的误判率更高，引发公平性担忧。

hackernews · Philpax · 12月17日 22:46 · [社区讨论](https://news.ycombinator.com/item?id=50944080)

**背景**: 像 Pangram 这样的 AI 文本检测器利用自然语言处理和海量人类与 AI 写作数据，识别 ChatGPT、Claude、Gemini 等模型常见的统计模式。误报——即把人类写的文本判为 AI 生成——是一个长期问题，在短文本和非母语英语写作者身上尤为突出。随着 AI 生成文本日益普遍，语言学家指出，已不能再假定书面文本纯粹反映人类的语言选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pangram.com/">AI detector : Free AI checker for ChatGPT, Claude & Gemini | Pangram</a></li>
<li><a href="https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the">I spent $715 trying to claim the Pangram bounty using... — LessWrong</a></li>
<li><a href="https://www.thesify.ai/blog/how-professors-detect-ai-writing-2026-guide">How Do Professors Detect AI in 2026? Tools, Accuracy, and False ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对检测器的可靠性持怀疑态度：有人分享了一段 2020 年 GPT-3 的输出，Pangram 却判定为 100% 人类所写；另一人则认为争论忽略了人类如今也在被 AI 写作“训练”，形成双向影响。还有人提到付费墙报道和一篇 Substack 文章，称 Pangram 的漏报率很容易被钻空子，并称其 CEO 承认检测器根本不管用。

**标签**: `#ai-detection`, `#llm`, `#false-positives`, `#hacker-news`, `#writing`

---

<a id="item-9"></a>
## [Linux 内核“Dirty Wrap”漏洞可致本地提权至 root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;m=1) ⭐️ 8.0/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 kTLS 漏洞“Dirty Wrap”（CVE-2026-145930）的利用代码，该漏洞于 2026 年 12 月 16 日在 oss-security 披露，允许本地普通用户修改内存页缓存中的只读文件并提权至 root。该漏洞影响 Linux 4.20 至 7.4-rc6 及部分向后移植内核，并已在 6 个主要发行版系列的默认配置下验证利用成功。 由于页缓存是系统共享的，该漏洞可在极广的内核版本范围内把任意本地 shell 变成 root，并且在宿主机加载 tls 模块时还可能从默认 Docker 容器逃逸。鉴于利用代码已公开，运行 RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10、Debian 12/13 及 Ubuntu 24.04 的管理员需要尽快修补。 该漏洞无法远程触发，需要本机代码执行权限以及 tls 模块已加载或可被加载；RHEL/CentOS 6、7 不受影响，Ubuntu 26.04 因默认限制加载 tls 模块通常难以利用。目前尚未报告在野攻击。

telegram · zaihuapd · 12月17日 03:32

**背景**: kTLS（内核 TLS）是 Linux 内核的一个子系统，它把 TLS 加解密移入内核，作为运行在 TCP 之上的上层协议，使用户态应用可以卸载 TLS 处理，甚至借助网卡进行硬件卸载。页缓存是内核在内存中保存文件内容的副本，被所有进程共享，因此篡改内存中的页缓存可以在完全不触碰磁盘文件的情况下改变程序实际执行的内容。“Dirty Wrap”延续了 2026 年 Dirty Frag、Fragnesia 等一系列页缓存破坏类漏洞，它们打破了“只读文件无法被非特权用户修改”这一长期假设。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Patching and Hunting ...</a></li>
<li><a href="https://computingforgeeks.com/dirty-wrap-cve-2026-145930/">Dirty Wrap CVE-2026-145930: Check and Patch the Linux kTLS ...</a></li>
<li><a href="https://docs.kernel.org/networking/tls.html">Kernel TLS — The Linux Kernel documentation</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#privilege-escalation`, `#kTLS`, `#CVE`

---