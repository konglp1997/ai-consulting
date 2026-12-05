---
layout: default
title: "Daily-Summary: 2026-12-05 (ZH)"
date: 2026-12-05
lang: zh
---

> 从 64 条内容中筛选出 10 条重要资讯。

---

1. [SGLang v1.0.0 发布，引入 Rust 服务栈和性能提升](#item-1) ⭐️ 8.0/10
2. [AI 是否重新发现了 NSA 自 2015 年就已知的密码攻击？](#item-2) ⭐️ 8.0/10
3. [Anthropic 提出衡量模型能力并调控 AI 前沿发展的框架](#item-3) ⭐️ 8.0/10
4. [Noema 文章探讨生成式 AI 带来的“智力债务”](#item-4) ⭐️ 8.0/10
5. [Weavon：99.93%兼容 Pandoc 的 Rust 重写版，速度提升 15-50 倍，无需 TeX 生成 PDF](#item-5) ⭐️ 8.0/10
6. [英伟达因内部控制重大缺陷推迟季度报告](#item-6) ⭐️ 8.0/10
7. [美国银行通过跟踪像素将哈希后的社保号泄露给 X 和 Reddit](#item-7) ⭐️ 8.0/10
8. [GCP 预算警报延迟 10 小时，用户收到 7.6 万美元 Vertex AI 账单并被催收](#item-8) ⭐️ 8.0/10
9. [AWS 在 re:Invent 2026 发布 Trainium3SR、Trainium4、Graviton5 和 Ergo](#item-9) ⭐️ 8.0/10
10. [Chrome 将于 2027 年 3 月 15 日起停止信任 ECDSA P-256 证书](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [SGLang v1.0.0 发布，引入 Rust 服务栈和性能提升](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang v1.0.0 稳定了 API，通过更严格的验证和移除废弃选项，引入了基于 Rust 的服务栈（实验性）和统一路由器（sgl-router 0.1.0），并在 GB300 上为 DeepSeek-V4.1-Flash PD 带来每 GPU 高达 59% 的吞吐量提升，以及长共享前缀下首 token 速度提升高达 49%。 SGLang 是一个广泛使用的 LLM 服务框架，1.0.0 版本是一个重要的里程碑，包含破坏性变更、新的 Rust 服务栈和显著的性能提升，对于任何在生产环境中部署 LLM 的人来说都具有很高的价值。 从 0.5 升级可能需要更改启动命令，因为不支持的设置现在会在启动时失败，管理路由需要单独的 --admin-api-key，无效请求会返回 4xx 错误；Rust 前端服务器是实验性的，默认关闭（通过 SGLANG_RUST_SERVER=1 启用），并且 FA3 和 FlashMLA 等内核包现在作为单独的 wheel 发布。

github · Fridge003 · 12月4日 22:25

**背景**: SGLang 是一个由 LMSYS 托管的高性能大语言模型和多模态模型服务框架，以 RadixAttention 等优化前缀复用的技术而闻名。它与其他推理引擎如 vLLM 和 TGI 竞争，用于结构化生成和多轮对话。1.0 版本整合了 0.5 系列，并引入了基于 Rust 的路由器（sgl-router），用于跨 SGLang 实例的数据并行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang">sgl-project/ sglang : SGLang is a high-performance serving framework ...</a></li>
<li><a href="https://agientry.com/en/opensource/sgl-project/sglang">SGLang : the serving framework that made prefix | Agientry</a></li>
<li><a href="https://github.com/sgl-project/sglang/tree/main/sgl-router">sglang/sgl-router at main · sgl-project/sglang · GitHub</a></li>

</ul>
</details>

**标签**: `#llm-serving`, `#inference`, `#rust`, `#release`, `#performance`

---

<a id="item-2"></a>
## [AI 是否重新发现了 NSA 自 2015 年就已知的密码攻击？](https://an.dywa.ng/ecc.html) ⭐️ 8.0/10

一篇文章探讨了 AI 系统是否独立重新发现了一种针对椭圆曲线的密码攻击，而 NSA 可能自 2015 年就已知道该攻击——当时该机构宣布了影响椭圆曲线密码学的“近期发现”。该文章在 Hacker News 上引发了专家讨论，包括密码学家 Alfred Menezes 的评论。 如果 AI 能够独立重新发现情报机构保密的攻击方法，这可能大幅加速密码分析，并缩短防御者迁移到更安全算法所需的准备时间。这对 P-256 和 P-384 等广泛使用的椭圆曲线标准的安全性有直接影响。 讨论中引用了 Alfred Menezes 的一个合理假设：NSA 可能找到了一种破解椭圆曲线的算法，其计算量与(2^N)^(1/3)成正比，这将使 256 位曲线对富裕国家脆弱，但 384 位曲线仍然安全。评论者还指出，中国的 SM2 标准使用了 secp256r1 但参数不同且未解释，并且缺少更高安全级别的曲线。

hackernews · cbeuw · 12月4日 16:00 · [社区讨论](https://news.ycombinator.com/item?id=50762585)

**背景**: 椭圆曲线密码学（ECC）是一种公钥密码方法，其安全性依赖于椭圆曲线离散对数问题的困难性，在同等安全强度下所需密钥比 RSA 更短。2015 年，NSA 宣布将过渡到抗量子算法，并提到影响 ECC 的“近期发现”，这引发了对其秘密突破的猜测。Dual_EC_DRBG 丑闻中 NSA 被怀疑在随机数生成器中植入后门，这已经加剧了人们对政府参与密码标准的怀疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/NSA_Suite_B_Cryptography">NSA Suite B Cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dual_EC_DRBG">Dual_EC_DRBG - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者大多对 AI 重新发现 NSA 秘密攻击的说法持怀疑态度，一些人认为 NSA 的安全要求是自然的领先一步策略，而非特定破解的证据。其他人则强调了 NSA 对 DES 影响的历史轶事，并指出 Menezes 的假设是一种合理解释，同时也提出了关于中国 SM2 标准的问题。

**标签**: `#cryptography`, `#AI`, `#elliptic curves`, `#NSA`, `#security`

---

<a id="item-3"></a>
## [Anthropic 提出衡量模型能力并调控 AI 前沿发展的框架](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) ⭐️ 8.0/10

Anthropic 发布了一篇研究文章，概述了一个衡量模型能力以调控前沿 AI 发展的框架，Jared Kaplan 分享了 Anthropic 的预训练损失曲线，并权衡了使用损失作为调控指标的利弊。文章还披露，2025 年发布的大多数 Claude 模型训练计算量低于 1e26 FLOPs，反驳了公众对训练计算量的高估。 这是一项重要的行业发展，因为它回应了 OpenAI 此前提出的使用预训练损失衡量通用智能的提议，如今两家领先实验室加上微软 AI 已表示愿意采用共同标准或“限速”来约束前沿模型能力。这样的标准可能影响 AI 治理、透明度规范以及整个行业的竞争格局。 该框架将预训练损失（困惑度）与 Epoch 能力指数（ECI）或 Anthropic 内部的 AECI 等综合能力指标进行对比，并指出公众讨论中通常高估了 Claude 模型的训练计算量。Anthropic 还将下一代前沿模型的训练启动时间从 11 月推迟到 2027 年 1 月，体现了谨慎的调控策略。

hackernews · georgehill · 12月4日 19:32 · [社区讨论](https://news.ycombinator.com/item?id=50765700)

**背景**: 预训练损失（或困惑度）衡量语言模型预测文本的能力，常被用作通用能力的代理指标，但存在已知局限。“调控前沿”指的是有意管理 AI 能力进步的速度，以便公司、监管机构和独立评估者有足够时间理解和缓解新兴风险。Anthropic 的文章是 AI 实验室推动共享评估标准和计算透明度更广泛努力的一部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/measuring-capabilities-pacing-frontier">Measuring model capabilities for pacing the frontier</a></li>
<li><a href="https://www.onedayadvisor.com/2026/09/pacing-frontier-AI-Dario-Amodei.html">Pacing Frontier AI: Why AI Capability Growth Must Be Matched ...</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-openai-push-for-limits-on-frontier-models-7834292/">Anthropic , OpenAI push for 'limits' on frontier models | LinkedIn</a></li>

</ul>
</details>

**社区讨论**: 评论者欢迎 Anthropic 披露内部数据，一些人呼吁通过监管使这种透明度成为强制要求，以保持竞争。其他人则争论预训练损失是否是有效的能力衡量指标，指出随着 AI 生成数据涌入训练集，模型可能发现文本更可预测，从而在能力没有真正提升的情况下显示更低的损失，还有人质疑调控讨论本身是否方向反了。

**标签**: `#AI safety`, `#model evaluation`, `#AI governance`, `#compute scaling`, `#Anthropic`

---

<a id="item-4"></a>
## [Noema 文章探讨生成式 AI 带来的“智力债务”](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 8.0/10

科克大学讲师 James O'Sullivan 于 2026 年 12 月 3 日在《Noema》杂志发表题为《生成式 AI 之后的智力债务》的文章，认为依赖生成式 AI 会积累一种类似于技术债务的“智力债务”。文章扩展了 Jonathan Zittrain 早先提出的智力债务概念，将其与 Ward Cunningham 的技术债务隐喻联系起来，并引用了 MIT 媒体实验室预印本《Your Brain on ChatGPT》（arXiv:2506.08872）以及 METR 的研究。 这篇文章提供了一个新颖的哲学框架来理解生成式 AI 的长期成本，将关注点从即时生产力提升转向人类专业技能和理解的侵蚀。它在 Hacker News 上引发了大量讨论（501 分，350 条评论），探讨谁应承担失去专业知识的代价，以及 AI 代理本身是否可能承担这笔债务。 文章指出，与金融债务不同，生成式 AI 产生的智力债务无法轻易衡量、出售、合并或清偿，因此更难核算。文章还强调，生成式 AI 可能在用户形成自己的解释之前就提供解释，剥夺了他们发现自身理解局限的机会。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**背景**: 技术债务是由 Ward Cunningham 提出的隐喻，指因选择当前简单的解决方案而非更耗时但更好的方法而导致的未来返工成本。智力债务将这一概念扩展到知识领域：当我们依赖外部系统（如 AI）提供答案而不理解其背后的推理时，我们就积累了理解的债务，最终必须偿还。文章基于这些概念，探讨生成式 AI 如何使智力债务在知识工作中变得普遍，影响文化的消费和生产方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt After Generative AI: What Zittrain and ...</a></li>
<li><a href="https://www.deephorus.com/blog/2026-12-04-intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | DeepHorus</a></li>

</ul>
</details>

**社区讨论**: 评论者大多称赞这篇文章富有洞见且论证充分，有人将其与体力作为资产的价值下降相类比。其他人分享了依赖 LLM 时认知能力和品味退化的个人经历，还有一位评论者质疑未来承担智力债务的将是 AI 代理而非人类。

**标签**: `#AI`, `#generative AI`, `#intellectual debt`, `#philosophy`, `#expertise`

---

<a id="item-5"></a>
## [Weavon：99.93%兼容 Pandoc 的 Rust 重写版，速度提升 15-50 倍，无需 TeX 生成 PDF](https://github.com/weavon/weavon) ⭐️ 8.0/10

Weavon 是一个用安全 Rust 编写的 Pandoc 3.13 直接替代品，体积仅 9.3 MB，在 65,937 个基线测试中匹配了 65,891 个（99.93%），在 Apple Silicon 上运行速度比 Pandoc 3.13 快 15.3 至 49.7 倍，峰值内存低 5.6 至 19.2 倍。0.2.0 版本新增了纯 Rust 嵌入式 PDF 引擎，支持 Unicode 字体子集化、TeX 数学公式、SVG 渲染以及 PDF/A 和 PDF/UA 标签，从而无需安装 TeX Live。 这表明净室 Rust 重写版可以在实现与成熟 Haskell 工具近乎完全兼容的同时，大幅提升性能并减少依赖，有可能降低资源受限环境下文档转换的门槛。它还引发了关于在 LLM 辅助开发时代 GPL 开源项目可持续性的重要问题。 Weavon 支持 Pandoc 3.13 的全部 52 种输入格式和 77 种输出格式，包括 Lua 5.4.8、LPeg、citeproc 以及 194 种语法高亮语言，46 个差异测试是有意为之。它还提供无损 DOCX 和 PPTX 往返转换、沙箱化 WebAssembly 过滤器、内置 LSP 和 MCP 服务器、实时预览、用于 Office 和 PDF 文件的 git diff 驱动，以及 Python 和 Node 绑定。

hackernews · deyvium · 12月4日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50762625)

**背景**: Pandoc 是一个广泛使用的通用文档转换器，可以在 Markdown、HTML、DOCX、EPUB 和 LaTeX 等数十种格式之间进行转换。它用 Haskell 编写，以大型二进制文件形式分发，生成 PDF 通常需要安装 TeX Live——一个可能占用数 GB 磁盘空间的综合 TeX 排版发行版。Weavon 是用 Rust 从零开始的重写版，旨在成为直接替代品并避免这些依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pandoc.org/">Pandoc - index</a></li>
<li><a href="https://en.wikipedia.org/wiki/TeX_Live">TeX Live</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了复杂情绪：一些人赞扬技术成就和作者的个人网站，而另一些人质疑在 LLM 时代对 GPL 软件进行净室重写的伦理问题，并强调支持原始 Pandoc 维护者的重要性。还有评论者询问 Weavon 的 PDF 方法与 LaTeX 的现代替代品 Typst 相比如何。

**标签**: `#rust`, `#pandoc`, `#document-conversion`, `#open-source-licensing`, `#pdf-generation`

---

<a id="item-6"></a>
## [英伟达因内部控制重大缺陷推迟季度报告](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645) ⭐️ 8.0/10

根据《华尔街日报》报道和英伟达向美国证券交易委员会提交的文件，英伟达在披露财务报告内部控制存在重大缺陷后，推迟了其季度报告（10-Q）的提交。此次推迟正值该公司面临更严格的审查，包括涉及首席执行官黄仁勋的参议院调查。 作为领先的人工智能硬件公司，英伟达披露重大缺陷并推迟提交文件引发了重大的公司治理担忧，可能削弱投资者信心，并可能影响更广泛的科技和人工智能行业。立法者的审查给公司的运营增加了政治风险。 重大缺陷是指内部控制中的缺陷，可能导致财务报表出现重大错报；此次推迟与公司的 10-Q 文件提交有关，美国证券交易委员会的文件提供了更多细节。参议院的审查涉及参议员约翰·肯尼迪提出的关于一名中国女商人购买数十亿美元英伟达芯片的问题。

hackernews · recsv-heredoc · 12月4日 22:12 · [社区讨论](https://news.ycombinator.com/item?id=50767641)

**背景**: 内部控制中的重大缺陷意味着存在合理可能性，即财务报表中的重大错报无法被及时防止或发现。根据美国证券交易委员会的规定，公司必须披露此类缺陷，并保持对财务报告的有效内部控制。延迟提交文件可能引发负面的市场反应和监管后果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sec.gov/rules-regulations/staff-guidance/compliance-disclosure-interpretations/managements-report-internal-control-over-financial-reporting-certification-disclosure-exchange-act">SEC.gov | Management's Report on Internal Control Over ...</a></li>
<li><a href="https://www.safepaas.com/articles/what-is-a-material-weakness-in-sec-filings/">Material Weakness in SEC Filings Explained | SafePaaS</a></li>
<li><a href="https://finance.yahoo.com/technology/article/nvidia-delays-10-q-report-after-revealing-a-breakdown-in-internal-safeguards-what-else-dont-investors-know-232919684.html">Nvidia delays 10-Q report after revealing a breakdown in internal...</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了强烈的担忧，一些人预测这可能成为美国历史上最大的丑闻之一，并将其与茶壶山、伊朗门和安然事件相提并论。其他人分享了美国证券交易委员会文件和相關新闻的链接，还有一些人讨论了英伟达作为图形芯片公司扩展至人工智能领域的核心身份。

**标签**: `#Nvidia`, `#corporate governance`, `#SEC filing`, `#AI hardware`, `#financial reporting`

---

<a id="item-7"></a>
## [美国银行通过跟踪像素将哈希后的社保号泄露给 X 和 Reddit](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) ⭐️ 8.0/10

一份新报告揭示，美国银行网站通过跟踪像素在用户提交表单之前就将哈希后的敏感数据（包括社会安全号码）发送给广告平台 X 和 Reddit。由于可能的社保号空间很小，这些哈希值可以在几分钟内被暴力破解还原。 这是一个严重的隐私和安全漏洞，可能将数百万美国人的社保号暴露给第三方广告平台，破坏对银行机构的信任，并可能违反数据保护法规。它凸显了第三方脚本在用户不知情或未经同意的情况下从网页表单中窃取数据的风险。 数据以哈希形式发送，但由于可能的社保号只有约 10 亿个，预计算查找表或暴力破解在现代 CPU 上大约两分钟就能还原。报告未说明是否使用了随机盐，文章也未明确列出受影响的银行，但社区成员指出 CIT Bank 和 Northwest Bank 是涉事银行。

hackernews · DeepLogin · 12月4日 12:37 · [社区讨论](https://news.ycombinator.com/item?id=50759957)

**背景**: 跟踪像素是嵌入网页或电子邮件中的微小不可见图像，用于收集用户行为数据并发送到第三方服务器。研究表明，网站上的第三方脚本可以从表单中窃取数据，有时甚至在提交之前，如普林斯顿大学的“No Boundaries”研究所述。哈希通常用于混淆数据，但对于社保号这类低熵值，如果没有加盐等额外保护措施，它提供的保护很有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://webtransparency.cs.princeton.edu/no_boundaries/">No boundaries: data exfiltration by third parties embedded on ...</a></li>
<li><a href="https://cookie-script.com/blog/tracking-pixel">What is a Tracking Pixel ?</a></li>

</ul>
</details>

**社区讨论**: 评论者对数据在表单提交前就被发送表示愤怒，并质疑银行为何要与广告平台共享此类数据，一些人指出暴力破解 10 亿个 SHA256 哈希仅需约两分钟。其他人批评文章未明确列出受影响的银行，而一些人指出 CIT Bank 和 Northwest Bank 是涉事银行。

**标签**: `#privacy`, `#security`, `#web-tracking`, `#data-leak`, `#banking`

---

<a id="item-8"></a>
## [GCP 预算警报延迟 10 小时，用户收到 7.6 万美元 Vertex AI 账单并被催收](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/) ⭐️ 8.0/10

一名 Reddit 用户报告称，其 Google Cloud Vertex AI 预算警报本应在 20 分钟内触发，却延迟了约 10 小时才发出，此时账单已高达 7.6 万美元，账户也被移交催收。 该事件凸显了 GCP 预算警报只是通知，而非硬性支出上限，因此失控的 AI 工作负载可能在人们做出反应之前就产生巨额费用；这会影响任何在云平台上运行生成式 AI 或其他可变成本工作负载的团队。 评论者指出，GCP 现在提供预算上限功能（自 2026 年 10 月 30 日起正式可用），覆盖 Vertex AI，但许多用户并不了解；还有人建议鉴于金额巨大，应咨询律师。

hackernews · sheep1165 · 12月4日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=50760520)

**背景**: Google Cloud Platform（GCP）允许用户设置预算，在支出超过阈值时触发邮件警报，但这些警报不会自动停止资源。Vertex AI 是 Google 用于构建和部署机器学习及生成式 AI 模型的托管平台，其按使用量计费的模式在任务失控时费用可能迅速攀升。过去，想要硬性停止的用户必须将预算通知接入 Cloud Function 来禁用计费，但这会导致整个项目关闭。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://stackoverflow.com/questions/51889969/can-i-set-a-hard-limit-to-google-cloud-platform-spend-if-yes-how">cost management - Can I set a hard limit to Google... - Stack Overflow</a></li>
<li><a href="https://brainagents.ai/blog/gcp-budget-alerts-automated-shutdown">Do GCP Budget Alerts Actually Stop Anything?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Google_Cloud_Vertex_AI">Google Cloud Vertex AI</a></li>

</ul>
</details>

**社区讨论**: 评论者对依赖预算警报而非硬性上限表示不满，一人说“这就是为什么我讨厌预算警报而不是硬上限。我喜欢能睡得着觉。”其他人指出 GCP 现在有覆盖 Vertex AI 的预算上限，还有几人建议原帖作者鉴于 7.6 万美元的金额咨询律师。

**标签**: `#cloud-costs`, `#gcp`, `#budget-alerts`, `#ai-ops`, `#billing`

---

<a id="item-9"></a>
## [AWS 在 re:Invent 2026 发布 Trainium3SR、Trainium4、Graviton5 和 Ergo](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

在 AWS re:Invent 2026 大会上，亚马逊发布了一系列自研芯片，包括 Trainium3SR 推理系统、Trainium4 训练芯片、Graviton5 CPU 以及 Ergo 万亿参数开放权重模型。Trainium3SR 将 Trainium3 与新的基于 SRAM 的芯片结合，加速大语言模型推理解码，在 Ergo 上实现每秒高达 2200 个输出 token，比单独使用 Trainium3 快近 5 倍。 这标志着亚马逊进入低延迟 AI 硬件领域，在高速度推理方面直接挑战 Cerebras 和英伟达等竞争对手。自研芯片与开放权重模型的结合使 AWS 能够提供更快、更具成本效益的 AI 服务，影响云竞争和更广泛的 AI 基础设施格局。 Trainium3SR 目前处于有限预览阶段，专为大语言模型推理的解码阶段设计，而 Trainium4 承诺在训练和推理方面提供 10 倍于 Trainium3 的计算能力。Graviton5 比上一代性能提升高达 25%，拥有 192 个核心，核心间延迟降低 33%，并且六种新的 Graviton5 实例和 Nitro v7 现已可用。

rss · Semianalysis · 12月4日 04:01

**背景**: AWS 多年来一直在设计自研芯片，以优化其云工作负载的性能和成本。Trainium 是 AWS 用于训练和推理的 AI 加速器系列，Graviton 是其基于 Arm 架构的通用云实例 CPU 产品线，而 Ergo 是亚马逊开发的新开放权重大型语言模型。SRAM（静态随机存取存储器）是一种用于芯片的快速存储器，可加速数据访问，特别适用于需要低延迟的推理任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aws.amazon.com/ai/machine-learning/trainium/">AI Accelerator - AWS Trainium - AWS</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon’s Trainium3SR, Trainium4, Graviton5, and Nitro v7 ...</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-graviton-5-cpu-amazon-ec2">AWS Graviton5 chip now generally available - About Amazon</a></li>

</ul>
</details>

**标签**: `#AWS`, `#custom silicon`, `#AI hardware`, `#cloud infrastructure`, `#semiconductor industry`

---

<a id="item-10"></a>
## [Chrome 将于 2027 年 3 月 15 日起停止信任 ECDSA P-256 证书](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

12 月 3 日，Chrome 安全团队宣布，自 2027 年 3 月 15 日起，Chrome 将停止信任使用 ECDSA P-256（secp256r1）密钥的 CA，证书链中包含此类 CA 密钥的网站必须更换证书，否则将显示全屏警告页。同日 Mozilla 表示，Firefox 将调整密钥共享偏好，在无法使用混合后量子密钥交换时优先选择 P-384 而非 P-256，理由是 NSA 建议立即迁移到后量子密码。 这是一项重大的 WebPKI 政策变化，影响所有仍将证书链挂在使用 P-256 CA 密钥的 HTTPS 网站，迫使全网更换证书，并推动生态向更强曲线和后量子就绪迁移。这也表明浏览器厂商在后量子迁移上加强协调，对证书颁发机构、托管服务商和系统管理员都有影响。 受影响的网站需在截止日期前更换证书，确保证书链中不含 P-256 CA 密钥，最好由遵循 CNSA 套件（指定 P-384）的 CA 签发。Mozilla 的调整是一种回退偏好：当 X25519MLKEM768 等混合后量子密钥交换不可用时，Firefox 将优先选择 P-384 而非 P-256。

telegram · zaihuapd · 12月4日 06:27

**背景**: ECDSA P-256（又称 secp256r1 或 prime256v1）是一种广泛使用的椭圆曲线，提供约 128 位安全强度，是现代 TLS 证书中最常见的曲线。P-384（secp384r1）提供约 192 位安全强度，是美国国安局商业国家安全算法（CNSA）套件中指定的曲线。后量子混合密钥交换（如 X25519MLKEM768）在 TLS 1.3 会话建立时把经典 ECDH 与后量子 ML-KEM 机制结合，当服务器不支持时浏览器会回退到经典曲线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P - 256 CA Keys in March 2027 Amid...</a></li>
<li><a href="https://en.wikipedia.org/wiki/P-384">P-384 - Wikipedia</a></li>
<li><a href="https://goodtls.com/post-quantum-tls">Post - Quantum TLS : Hybrid Key Exchange - GoodTLS</a></li>

</ul>
</details>

**标签**: `#TLS`, `#certificates`, `#post-quantum cryptography`, `#Chrome`, `#Firefox`

---