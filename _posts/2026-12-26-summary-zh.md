---
layout: default
title: "Daily-Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 51 条内容中筛选出 4 条重要资讯。

---

1. [谷歌发现 Debian 的 anacron 软件包藏有 root 级后门](#item-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 发布：新增模型、多模态与 KV 缓存优化](#item-2) ⭐️ 8.0/10
3. [Freenet 1.0：去中心化匿名网络的 Rust 重写版发布](#item-3) ⭐️ 8.0/10
4. [ZeroTier 披露系统遭未授权访问，建议用户重建网络](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [谷歌发现 Debian 的 anacron 软件包藏有 root 级后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行一个 4 KB 的载荷。该后门自 2025 年 12 月起就存在于一项错误修复提交中，团队在本地验证其可用后于 12 月 23 日通报了 Debian。 anacron 是 Debian 的核心组件，预配置用于执行系统的每日任务，因此其中的 root 级后门构成了一次影响广泛的 Linux 发行版供应链入侵。该事件凸显了恶意代码通过受信任的维护者渠道混入上游开源软件包的日益增长的风险。 载荷的具体内容尚不清楚，推测用于加载更多代码，后门被藏在一项错误修复提交中。受影响版本范围为 2.3-46 至 2.3-53，谷歌在本地测试中确认后门可用后才通知 Debian。

telegram · zaihuapd · 12月25日 04:40

**背景**: anacron 是 Debian 的一个软件包，用于确保即使机器并非持续开机，计划任务也能按指定间隔运行，它预配置用于执行 Debian 系统的每日任务。开源软件的供应链攻击已成为重大隐患，2024 年 XZ Utils 后门事件就是典型例子，该后门可通过 OpenSSH 实现远程代码执行。oss-security 邮件列表是开源作者和厂商公开讨论此类安全问题的论坛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://packages.debian.org/bullseye/anacron">Debian -- Details of package anacron in bullseye</a></li>
<li><a href="https://en.wikipedia.org/wiki/XZ_Utils_backdoor">XZ Utils backdoor - Wikipedia</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>

</ul>
</details>

**社区讨论**: 评论者质疑如此明显的后门为何能混入，指出中端大模型甚至最低端模型在未查看源码的情况下就能标记出可疑的高熵字符串和二进制文件。一些人认为维护者应对接受来自未知来源、包含魔法字符串和无意义错误报告的 2500 行补丁负责，另一些人则反对归咎于维护者。有评论者指出 Debian 的 cron 不应是唯一包含 base64 解码器和 SHA-256 实现的 Vixie cron 分支，还有人指出报告者是就职于 NVIDIA 的 Matthew Garrett。

**标签**: `#security`, `#supply-chain`, `#debian`, `#backdoor`, `#linux`

---

<a id="item-2"></a>
## [vLLM v0.36.0 发布：新增模型、多模态与 KV 缓存优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 是一个包含 427 位贡献者、1,055 次提交的大型版本，新增了 Qwen4 MoE、Molmo3、Cohere Transcribe 2.0 和 SigLIP2 NaFlex 等模型，并覆盖 NVIDIA、AMD ROCm 和 Intel XPU 平台。该版本还通过 FlashAttention 4 在 Hopper SM90 上引入原生 FP8-KV 注意力，为全注意力层提供 NVFP4 KV 缓存并与滑动窗口层的 FP8 配合，同时新增 CAKE 注意力后端。 作为最广泛使用的开源 LLM 推理引擎之一，vLLM 对模型和硬件的广泛支持直接影响团队在 NVIDIA、AMD 和 Intel 加速器上的部署方式。注意力、KV 缓存和投机解码方面的改进可以降低内存占用并提升生产服务吞吐量。 该版本包含多项 NVIDIA 性能提升，例如 Hopper 上的 GLM-5.3-Flash 专用解码（端到端吞吐提升 11.8–12.0%）、用 Humming WNA16 线性层替代每次前向反量化（端到端吞吐提升 1.1–3.4 倍），以及约快 3 倍的精确 Triton top-k/top-p 采样器。它还新增了支持 Anthropic `/v1/messages` 和 `/v1/responses/render` 端点的 Rust 前端，并更新了 ROCm 10.1 和 XPU 打包。

github · khluu · 12月25日 10:21

**背景**: vLLM 是一个开源的大语言模型推理与服务引擎，使用 PagedAttention 高效管理 KV 缓存内存，并支持前缀缓存、量化和投机解码等功能。KV 缓存保存已处理 token 的注意力键和值，因此降低其精度（例如降到 FP8 或 NVFP4）可以显著减少内存占用并提升服务容量。FlashAttention 是一系列优化的注意力内核，FlashAttention 4 在 NVIDIA Hopper GPU 上增加了原生 FP8 支持。滑动窗口注意力将每个 token 的注意力限制在固定的近期窗口内，从而限制这些层的 KV 缓存内存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/">Automatic Prefix Caching - vLLM</a></li>
<li><a href="https://mortalapps.com/infrastructure/transformer-attention-optimization/sliding-window-attention/">Sliding Window Attention | AI Infrastructure | MortalApps</a></li>

</ul>
</details>

**标签**: `#vllm`, `#llm-inference`, `#kv-cache`, `#multimodal`, `#release`

---

<a id="item-3"></a>
## [Freenet 1.0：去中心化匿名网络的 Rust 重写版发布](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 已发布，这是对经典去中心化匿名网络平台的完全 Rust 重写版本，并新增了对 WebAssembly 应用的支持。 此次发布为这个长期运行的抗审查网络注入了现代工具链，可能吸引更多关注隐私和去中心化应用的新开发者与用户。 新的 Freenet 是对原 Java 系统（已更名为 Hyphanet）的 Rust 重写，而 Locutus 项目则采用了 Freenet 这一名称；该平台采用基于小世界路由的全局键值存储，并支持基于 WebAssembly 的应用。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**背景**: Freenet 是一个由 Ian Clarke 最初创建的 peer-to-peer 平台，旨在实现匿名性、隐私和抗审查。它将内容分割成加密块，分布在一个按环上位置组织的小世界网络中，并且有着关于匿名攻击和暗网路由的研究历史。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51052051">Freenet 1 . 0 | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://freenet.org/about/papers/">Research Papers | Freenet</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者争论 Freenet 是否提供了足够强的匿名保证来证明其存在的价值，指出了该项目与 Hyphanet 和 Locutus 的历史渊源，并对侵入式安装和 root 拥有的符号链接等实际问题表示担忧。

**标签**: `#decentralized-networks`, `#anonymity`, `#privacy`, `#rust`, `#webassembly`

---

<a id="item-4"></a>
## [ZeroTier 披露系统遭未授权访问，建议用户重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

ZeroTier 于 2026 年 12 月 21 日披露发现系统遭未授权访问，初步认定入侵发生在 12 月 18 日至 22 日之间。公司警告攻击者可能接触过托管控制器密钥，并建议用户新建网络、迁移设备并重置多因素认证。 ZeroTier 是广泛使用的软件定义网络平台，托管控制器密钥一旦泄露，攻击者可能篡改网络配置和成员权限。建议用户重建网络并重置多因素认证，表明这是一起影响所有依赖 ZeroTier Central 托管网络的组织机构的严重事件。 此次未授权访问涉及内部网络、数据库和有限的账单数据，代码仓库也可能受到影响。ZeroTier 表示无法确认托管控制器密钥是否真的被访问，也没有发现配置被篡改的证据，但用户仍应留意账户异常。

telegram · zaihuapd · 12月25日 04:13

**背景**: ZeroTier 采用控制器—代理架构：网络中的设备运行本地软件代理，而网络成员资格和配置由负责签发并签名网络配置的控制器管理。ZeroTier Central 是该公司提供的托管控制器服务，其控制器密钥是客户网络的信任根基；一旦泄露，可能被用来改变谁可以加入网络以及流量如何配置。用户也可以选择自行搭建独立控制器，而不依赖 ZeroTier 的托管服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ZeroTier">ZeroTier - Wikipedia</a></li>
<li><a href="https://docs.zerotier.com/controller/">Network Controller | ZeroTier Documentation</a></li>
<li><a href="https://key-networks.com/ztncui/">Key Networks</a></li>

</ul>
</details>

**标签**: `#security`, `#ZeroTier`, `#incident-response`, `#networking`, `#data-breach`

---