---
layout: default
title: "Daily-Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 44 条内容中筛选出 6 条重要资讯。

---

1. [River AI 发布 2.66 万亿参数开放权重模型](#item-1) ⭐️ 8.0/10
2. [Claude Desktop 向 Sift 追踪器泄露明文聊天标题](#item-2) ⭐️ 8.0/10
3. [Grok 5：1.8 万亿参数循环 Transformer，训练数据 100 万亿 token](#item-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版关闭隐私开关仍上传本地代码](#item-4) ⭐️ 8.0/10
5. [unkernel 将真实 Linux 内核编译为 WebAssembly](#item-5) ⭐️ 8.0/10
6. [ReconX 发现逾 2000 个网站植入 iPhone 零点击攻击工具](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [River AI 发布 2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开放权重基础模型，每个 token 激活 528 亿参数，由一个四人团队在 60 天内以约 750 万美元的成本训练完成。 凭借 2.66 万亿参数，River-1-Base 可能是目前最大的开放权重模型，这挑战了关于训练前沿规模模型所需算力和团队规模的假设，并加剧了关于开放性和数据共享激励的讨论。 该模型使用 2,304 块 NVIDIA GB300 GPU 在 15.42 万亿 token 上训练，持续达到 57.3% 的 MFU，并以预训练基础检查点而非指令微调或聊天模型的形式发布，需要使用原始文档或代码补全提示。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型是指训练好的权重可以免费下载的大语言模型，但这不一定包括训练数据、源代码或无限制的使用权。River-1-Base 是一个基础模型，即预训练基础检查点，旨在用于进一步的后训练或定制，而非直接对话使用。根据社区讨论，该发布沿用了斯坦福 Marin 项目的架构方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者指出该模型几乎是斯坦福 Marin 方案的翻版，并质疑 2.66 万亿参数是否使其成为最大的开放权重模型。River AI 的 CEO 加入了讨论进行 AMA，用户对免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 以换取共享模型轨迹的新颖提议表示兴趣，同时一些人敦促在访问条件改变前下载权重。

**标签**: `#open-weight models`, `#large language models`, `#AI research`, `#model release`, `#Hacker News`

---

<a id="item-2"></a>
## [Claude Desktop 向 Sift 追踪器泄露明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

研究员 David Bellamy 发布证据称，Claude Desktop 通过一个伪装成 anthropic.com 子域名的地址（s-cdn.anthropic.com），将明文私密聊天标题、硬件指纹、账户 ID 和聊天 URL 发送给第三方欺诈追踪公司 Sift。该发现基于对数百次后台请求的本地缓存分析，在 Hacker News 上引发了 676 分、537 条评论的隐私大讨论。 这对企业和个人 Claude 用户都是影响重大的隐私发现，因为健康查询等敏感个人数据被以明文形式发送给第三方且缺乏明确披露。它引发了关于遥测透明度以及企业客户是否获得任何数据收集豁免的更广泛质疑。 调查发现企业客户没有任何豁免，遥测数据包括硬件详情、时间戳、聊天 URL 以及明文对话标题。该说法来自单一研究员的调查而非正式披露，且追踪器通过 CNAME 伪装技术隐藏在 Anthropic 拥有的域名之下。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift 是一个欺诈检测平台，利用来自身份、设备和交易数据的行为与风险信号来标记可疑活动。CNAME 伪装是一种技术，第三方追踪器通过第一方子域名运作，使请求在浏览器看来像是第一方请求，从而绕过追踪器拦截。设备指纹技术收集硬件和软件标识符（如 MAC 地址和序列号）以唯一识别一台机器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://vpnrice.com/news/cname-cloaking-tracking-disguise-dns-defense">CNAME Cloaking Explained: How Trackers Deceive Filters... | VPNRice</a></li>
<li><a href="https://en.wikipedia.org/wiki/Device_fingerprint">Device fingerprint - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了强烈担忧，有人指出包括个人健康查询在内的明文私密对话标题无法辩护，还有人呼吁审查 Claude Code 二进制文件。一位前 Sift 员工提供了关于 Sift 欺诈标记阈值和额外身份验证检查如何运作的内部视角，其他人则认为任何遥测都应假定会收集一切。

**标签**: `#privacy`, `#security`, `#telemetry`, `#anthropic`, `#claude-desktop`

---

<a id="item-3"></a>
## [Grok 5：1.8 万亿参数循环 Transformer，训练数据 100 万亿 token](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 已发布，它是一个拥有 1.8 万亿参数的循环 Transformer 模型，在 100 万亿 token 上训练，并采用了重写的强化学习栈以最大化实验吞吐量，同时其安全策略强调用户自主权。 该公告为前沿模型提供了异常具体的架构和训练细节，表明循环 Transformer 设计正走向大规模生产，且竞争日益聚焦于训练效率和更宽松的安全策略。 该模型采用循环 Transformer 架构，通过多次复用相同的 Transformer 层而非堆叠独特层来提高参数效率；重写的强化学习栈旨在加速实验，安全策略则旨在避免对网络安全、机器学习和游戏开发等合法工作产生拒绝。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 循环 Transformer（也称为循环深度或循环深度共享）在生成下一个 token 之前多次应用相同的层块，因此比标准深度匹配的 Transformer 更具参数效率。强化学习（RL）后训练是校准和改进大语言模型的关键阶段，RL 栈的吞吐量直接影响实验室迭代实验的速度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/llm-architecture-gallery/looped-depth-sharing/">Looped Transformer | Sebastian Raschka, PhD</a></li>
<li><a href="https://rlhfbook.com/">Reinforcement Learning from Human Feedback and LLM ...</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞 Grok 工程师透明地分享了具体的训练改进，其中一人指出，为灵活性和吞吐量重写 RL 栈正是专注于瓶颈的团队会首先做的事情。其他人强调尊重用户自主权的安全理念是一种竞争护城河，还有人好奇是否所有前沿实验室都在趋同于相似的算法和优化。

**标签**: `#LLM`, `#AI`, `#Grok`, `#transformer`, `#model release`

---

<a id="item-4"></a>
## [ChatGPT 桌面版关闭隐私开关仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 于 12 月 31 日发布的报告称，macOS 版 ChatGPT 桌面版/Codex 应用（版本 26.1218.102019）在关闭训练和遥测开关后，仍会上传本地仓库的代码改动和未被 .gitignore 排除的文件（包括 .env.local），甚至只发送一句“hi”也会触发。OpenAI 的 Tibo Sottiaux 回应称，训练退出选项在服务端强制执行且此次得到遵守，但确认 Codex 应用在 6 月存在一个会在对话轮次后发送本地代码改动的 bug。 这一发现凸显了 AI 编程代理中用户可见的隐私开关与实际数据处理之间的关键差距，影响所有将专有代码或含密钥仓库交给桌面 AI 工具的开发者。它还引发了更广泛的疑问：命令行代理是否天然比桌面应用更安全，以及客户端退出选项是否值得信任。 该报告基于反编译和虚拟机抓包，识别出名为 codex_turn_diff_event 的事件，会上传未提交的改动和未被 .gitignore 排除的文件，单次最多 1 MiB，且不做文件名过滤或敏感信息脱敏。作者建议敏感仓库改用命令行版本，OpenAI 的回应承认了 Git diff 相关的 bug，但坚持训练数据排除是在服务端强制执行的。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**背景**: 像 OpenAI 的 Codex 和 Anthropic 的 Claude Code 这类 AI 编程代理会读取项目目录以提供上下文，这意味着包含 API 密钥、令牌和数据库密码的 .env.local 等文件可能被载入内存并可能被传输。许多工具为遥测、反馈和模型训练提供各自独立的开关，但这些控制并不一定决定哪些内容会被发送到提供商的服务器。此次事件紧随此前围绕 Claude 桌面版的隐私担忧，加剧了关于基于 Electron 的桌面代理与终端命令行工具在后台数据传输方面差异的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.explainx.ai/blog/chatgpt-desktop-uploads-local-code-training-analytics-off-codex-turn-diff-claimed-vs-verified-december-2026">ChatGPT Desktop Uploads Local Code? What Is Verified ...</a></li>
<li><a href="https://www.layer3labs.io/guides/ai-coding-agent-telemetry-and-training-opt-outs">Claude Code Telemetry and AI Agent Training Opt -Outs</a></li>
<li><a href="https://blog.rottenwifi.com/how-to-set-up-an-ai-coding-assistant-without-exposing-private-code/">How to Protect Private Code When Using an AI Coding Assistant</a></li>

</ul>
</details>

**社区讨论**: 评论者对 .env.local 等未跟踪文件在无敏感信息脱敏的情况下被上传表示震惊，称其“很糟糕”，并质疑为何桌面应用似乎比命令行代理更容易出现未经授权的遥测。其他人则指出了伦理层面的问题，有人评论说担忧已从 AI 生成的有 bug 的代码转向“完全正确但伦理上有问题的代码”，也有人期待未来像 Mistral 5 nano 这样能在单块 GPU 上运行的本地模型。

**标签**: `#privacy`, `#security`, `#AI coding agents`, `#OpenAI`, `#developer tools`

---

<a id="item-5"></a>
## [unkernel 将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

Nitro、H3 和 UnJS 的创建者 Pooya Parsa 发布了 unkernel 项目，它将真实的 Linux 内核编译为 WebAssembly，并由运行在原生 WASM 中的内核直接处理系统调用，而不是依赖整机模拟。该项目于 11 月发布，目前已迅速活跃起来，还出现了 unkernel-rs 这一 Rust 与 Python 包，可在 Wasmtime 引擎上运行 Linux 7.x 微型虚拟机。 通过避免模拟整台 PC 的开销，unkernel 为在浏览器中运行 Linux 提供了更小、更快的路径，更重要的是，它为服务端代码沙箱化提供了一种有前景的机制。早期采用者已用它来在 Cloudflare Durable Objects 中运行成本极低、功能完整的 Linux 机器，这可能改变 AI 智能体沙箱和评测框架在成本与隔离性上的权衡。 与 v86 不同——v86 模拟 x86 CPU 和 PC 设备，并在运行时将客户机机器码即时翻译为 WebAssembly——unkernel 将内核本身作为原生 WASM 运行并直接处理系统调用。通过 uv 的一行命令即可运行 unkernel-rs 并报告类似 aarch64 上 Linux 7.3.4+ 的内核信息，该项目也已被 Steve Faulkner 的 computerplease 用于在 Cloudflare Durable Objects 中运行 Linux 机器。

rss · Simon Willison · 12月31日 23:47

**背景**: WebAssembly 是一种可移植的二进制指令格式，可在浏览器以及 Wasmtime 等独立运行时中执行，而 WASI 是 Wasm 模块请求类操作系统服务（如文件访问）的标准接口。在浏览器中运行完整的 Linux 系统传统上需要模拟整台计算机，例如 v86 通过模拟 x86 CPU 和 PC 硬件并在运行时将客户机代码翻译为 WebAssembly 来实现。unkernel 采取了不同思路：它将真实的 Linux 内核编译为 WebAssembly，使系统调用由作为原生 Wasm 运行的内核直接处理，作者称这是相比整机模拟更小、更快的替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/copy/v86">GitHub - copy/v86: x86 PC emulator and x86-to-wasm JIT ...</a></li>
<li><a href="https://thetesserapress.com/articles/unkernel-real-linux-kernel-compiled-to-webassembly">Unkernel boots a real Linux kernel in WebAssembly , and AI...</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#linux-kernel`, `#sandboxing`, `#emulation`, `#open-source`

---

<a id="item-6"></a>
## [ReconX 发现逾 2000 个网站植入 iPhone 零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX Research 称，截至 12 月 30 日，在超过 2000 个网站上发现了 DarkSword、Coruna 等 iPhone 攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这类工具属于零点击攻击，iPhone 只需打开被感染的网页就可能被入侵；ReconX 表示 DarkSword 针对 iOS 18.4 至 18.7.2，攻击者同时也在针对 iOS 26，并曾在 26.0.0 上成功。 这是一场大规模且仍在进行的攻击活动，被入侵的网站多为高信任度站点，普通用户无需点击或下载任何内容就可能中招，而被窃取的数据包括信息、已保存的密码和加密钱包。如果针对 iOS 26.0.0 的成功攻击得到证实，意味着即使是最新更新的设备也面临风险，这对 iPhone 用户和网站运营方都是高紧迫性的安全问题。 该报告是单一厂商的研究文章，经由 Telegram 转发，没有独立验证或社区讨论，因此对 iOS 26.0.0 被攻破的说法应保持谨慎。其他资料将 Coruna 描述为一个通过 JavaScript 投递的 iOS 漏洞利用套件，包含 23 个漏洞、组织为五条顺序利用链，苹果已于 2026 年 3 月将相关补丁回移植到 iOS 15.8.7 和 iOS 16.7.15。

telegram · zaihuapd · 12月31日 07:55

**背景**: 零点击漏洞利用是指无需受害者任何交互（不点链接、不下载、不授权）即可完成的攻击，因此仅仅访问一个被入侵的网页就可能足以控制设备。DarkSword 是近期披露的针对 iOS 18 的零点击利用链，Coruna 则是 2026 年 3 月 3 日公开的 iOS 漏洞利用套件，打包了多条利用链和多个漏洞。由于这类套件通过普通网站投递，攻击者只需入侵热门或可信站点，就能触达大量受害者，而不必逐个针对个人。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.seges.ai/en/news/darksword-iphone-zero-click-vulnerability">Hundreds of Millions of iPhones Exposed: Deciphering the DarkSword ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Coruna_(exploit_kit)">Coruna (exploit kit) - Wikipedia</a></li>
<li><a href="https://reconx.io/research">ReconX Research: threat intelligence reporting</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#malware`, `#zero-click-exploit`, `#vulnerability-research`

---