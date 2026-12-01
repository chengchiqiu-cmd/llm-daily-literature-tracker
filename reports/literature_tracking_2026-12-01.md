# 2026-12-01 LLM 服务系统每日文献简报

> 检索窗口：2026-11-30 至 2026-12-01（北京时间 / Asia/Shanghai）；本期确认 8 篇，其中直接 LLM 服务研究 7 篇、机制桥接 1 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 在大型语言模型中自然语言选择对能源消耗的影响的分析

> 英文原标题：Analysis of the impact of natural language selection in large language models on energy consumption

- **作者：** Tomasz Szymczyk、Marcin Badurowicz、Janusz Kozak
- **来源/日期：** Advances in Science and Technology – Research Journal；2026-12-01；OpenAlex
- **分类：** 数据中心能源、碳与跨时段转移；直接 LLM 服务研究；相关性评分 12
- **链接：** [论文页](https://doi.org/10.12913/22998624/235863) · [PDF](https://www.astrj.com/pdf-235863-149757?filename=Analysis-of-the-impact-of.pdf) · [DOI](https://doi.org/10.12913/22998624/235863)

### 一两句话看懂

这篇论文关注“数据中心能源、碳与跨时段转移”，重点涉及 large language model、large language models、llm、inference energy。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 推理是计算密集的,但互动语言对能源消费的影响程度仍然不够理解.本研究调查了推理能源消费是否在六种欧洲语言中不同:波兰语,英语,德国,法国,西班牙语和俄罗斯. 三个开放权重模型,Llama3.1-8b,Gemma-3-12b和Qwen2.5-14b,通过十个语义相等提示进行了评估,每个提示被翻译成六种语言并重复三次.实验在装备AMD Radeon RX 7900 XT GPU和Ollama推理框架的工作站级服务器上进行. 整个系统的电力消耗以校准的HIOKI PW3337电力计量进行了测量,能量效率被表达为每个生成代币的能量 (EPT).平均EPT在模型中大大不同:Llama3.1-8b消耗了6.43J/代币,Qwen2.5-14b 10.23J/代币,Gemma-3-12b 10.87J/代币. 克鲁斯卡尔瓦利斯测试仅针对Llama3.1-8b发现了语言之间的统计显著差异;对于Qwen2.5-14b或Gemma-3-12b没有发现任何显著差异. 研究结果表明,推理能量的显而易见依赖语言的差异主要是由产生的输出长度而不是语言本身驱动的.能源效率也很大程度上取决于模型架构,代币化行为和推理实现,这突出了响应长度控制和整个系统测量在绿色人工智能基准测量中的重要性.

### 英文原摘要

Large language model (LLM) inference is computationally intensive, yet the extent to which the interaction language affects energy consumption remains insufficiently understood. This study investigates whether inference energy consumption varies across six European languages: Polish, English, German, French, Spanish, and Russian. Three open-weight models, Llama3.1-8b, Gemma-3-12b, and Qwen2.5-14b, were evaluated using ten semantically equivalent prompts, each translated into the six languages and repeated three times. Experiments were conducted on a workstation-class server equipped with an AMD Radeon RX 7900 XT GPU and the Ollama inference framework. Whole-system power consumption was measured using a calibrated HIOKI PW3337 power meter, and energy efficiency was expressed as energy per generated token (EPT). Mean EPT varied substantially among models: Llama3.1-8b consumed 6.43 J/token, Qwen2.5-14b 10.23 J/token, and Gemma-3-12b 10.87 J/token. Kruskal–Wallis tests identified statistically significant between-language differences only for Llama3.1-8b; no significant differences were found for Qwen2.5-14b or Gemma-3-12b. However, regression analysis for Llama3.1-8b showed that response length was the dominant predictor of EPT, as fixed inference overhead was amortized over longer outputs. The findings indicate that apparent language-dependent differences in inference energy are driven primarily by generated-output length rather than by language itself. Energy efficiency also depends strongly on model architecture, tokenizer behavior, and inference implementation, highlighting the importance of response-length control and whole-system measurement in Green AI benchmarking.

## 2. 绿色代码还是昂贵代码?评估反复基于LLM的代码优化的能源成本

> 英文原标题：Green Code or Costly Code? Evaluating the Energy Costs of Iterative LLM-Based Code Optimizations

- **作者：** Sadra Emami、Benjamin Weigell、Mohammad Reza Mousavi、Gunel Jahangirova、Hugo Araujo、Bernhard Bauer
- **来源/日期：** arXiv；首次发布 2026-10-23；最近更新 2026-11-30；arXiv
- **分类：** 数据中心能源、碳与跨时段转移；直接 LLM 服务研究；相关性评分 11
- **链接：** [论文页](http://arxiv.org/abs/2610.32891v2) · [PDF](https://arxiv.org/pdf/2610.32891v2)

### 一两句话看懂

这篇论文关注“数据中心能源、碳与跨时段转移”，重点涉及 large language model、large language models、llm、inference energy。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 越来越多地用于优化代码的性能.这种做法通常假设执行速度的改善自然会转化为总体的更低的能源消耗. 我们通过测量LLM自炼管道产生的性能优化代码是否与可行的人类参考解决方案相比具有节能效率,以及优化过程的能源成本是否可以通过后续执行节省时间来抵消. 我们评估了11个开源模型,在四个解码配置中对EffiBench的1000个问题进行了评估,这是一个最先进的性能基准,同时收集了每个过程的硬件级别的能量测量.模型变量对的输入能量范围为0.47至6.50MJ,这大致相当于150至2,100个GPT-4.1查询的能量. 与默认配置相比,限制输出代币的最大数量产生了最大影响,降低了最大的能源消耗72%.在执行方面,在44个配置中,38个生成代码,每个问题消耗的能量比标准人类参考更高,总费从6%到638%. 六个例外只取得了边际收益,平均破解平衡点为每个问题约20万次执行. 混合专家架构比相当大小的密集模型消耗的推断能量要少得多,而不会牺牲正确性,使建筑选择成为比解码参数更重要的可持续性杆. 绩效优化和能源效率并不总是一致的目标:LLM自我精炼始终产生了与人类工程师所写的相关更快的,但更耗能的代码.所有文物都可以在http://doi.org/10.5281/zenodo.23598169上找到.

### 英文原摘要

Large Language Models (LLMs) are increasingly used to optimize code for performance. This practice often assumes that improvements in execution speed naturally translate into overall lower energy consumption. We challenge this assumption empirically by measuring whether performance-optimized code produced by LLM self-refinement pipelines is also energy-efficient relative to canonical human reference solutions, and whether the energy cost of the optimization process can be offset by subsequent execution-time savings. We evaluate 11 open-source models across four decoding configurations on all 1,000 problems of EffiBench, a state-of-the-art performance benchmark, while collecting per-process, hardware-level energy measurements throughout. Inference energy spans 0.47 to 6.50 MJ across model-variant pairs, which is roughly equivalent to the energy of 150 to 2,100 GPT-4.1 queries. Limiting the maximum number of output tokens has the largest impact, reducing energy use by up to 72% compared to the default configuration. On the execution side, 38 of 44 configurations produce code that consumes more energy per problem than the canonical human reference, with overheads ranging from 6% to 638%. The six exceptions achieve only marginal gains, with a median break-even point of about 200,000 executions per problem. Mixture-of-Experts architectures consume substantially less inference energy than equivalently sized dense models without sacrificing correctness, making architectural choice a more consequential sustainability lever than decoding parameters. Performance optimization and energy efficiency are not always aligned goals: LLM self-refinement consistently produces faster-seeking but energy-heavier code relative to what a human engineer would write. All artifacts are available at https://doi.org/10.5281/zenodo.23598169.

## 3. 转向一个统一的MoE理论:变化推理,透和直角性

> 英文原标题：Towards a Unified Theory of MoE: Variational Inference, Entropy, and Orthogonality

- **作者：** Ye Su、Yong Liu
- **来源/日期：** arXiv；首次发布 2026-01-07；最近更新 2026-11-30；arXiv
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](http://arxiv.org/abs/2601.03577v2) · [PDF](https://arxiv.org/pdf/2601.03577v2)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 large language model、large language models、llm、load balancing。从摘要看，作者使用数据开展实证分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

混合专家 (MoE) 模型通过激活每次输入的稀少部分专家来使大型语言模型能够有效地扩展规模. 然而,如Top$k$路由和辅助负载平衡等核心机制基本上被视为经验性论. 在这项工作中,我们提出了第一个从双重角度解释这些实践的统一理论框架:在贝叶斯推理中,它们作为稀疏后方近似和先前规律化;在信息理论中,它们用于最小化路由模糊性和最大化道容量. 此外,我们将MoE路由定制为 NP-hard稀少子集选择问题,并确定一个\textit{Coherence Barrier}:当专家代表表现出高度相互一致时,贪的路由策略无法恢复最佳子集. 为了解决这一问题,我们表明,在专家特征空间内强加尤克利德几何直角性将这种结合式问题降低到可处理的多项式时间贪近似.我们的LLM诊断和之前的经验性发现与这个框架的几何见解一致. 我们的分析表明,明确的几何直角性作为MoE优化的原则性诱导偏见,提供了理解和改善稀疏路由机制的理论观点.

### 英文原摘要

Mixture-of-Experts (MoE) models enable large language models to scale efficiently by activating a sparse subset of experts for each input. However, core mechanisms like Top-$k$ routing and auxiliary load balancing are largely treated as empirical heuristics. In this work, we propose the first unified theoretical framework that interprets these practices from dual perspectives: in Bayesian inference, they act as sparse posterior approximation and prior regularization; in information theory, they serve to minimize routing ambiguity and maximize channel capacity. Furthermore, we formulate MoE routing as an NP-hard sparse subset selection problem and identify a \textit{Coherence Barrier}: when expert representations exhibit high mutual coherence, greedy routing strategies fail to recover the optimal subset. To address this, we show that imposing Euclidean geometric orthogonality within the expert feature space reduces this combinatorial problem to a tractable polynomial-time greedy approximation. Our LLM diagnostics and prior empirical findings are consistent with the geometric insights of this framework. Our analysis suggests that explicit geometric orthogonality serves as a principled inductive bias for MoE optimization, offering a theoretical perspective for understanding and improving sparse routing mechanisms.

## 4. 移动FineTuner:在现实世界中嵌入式人工智能应用程序中的在设备上LLM精细调节的移动原生框架

> 英文原标题：MobileFineTuner: A Mobile-Native Framework for On-Device LLM Fine-Tuning in Real-World Embedded AI Applications

- **作者：** Jiaxiang Geng、Lunyu Zhao、Yiyi Lu、Bing Luo
- **来源/日期：** arXiv；首次发布 2025-12-09；最近更新 2026-11-30；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2512.08211v3) · [PDF](https://arxiv.org/pdf/2512.08211v3)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、scheduling。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大型语言模型 (LLM) 从基于云的服务转向设备内嵌的人工智能,模型与用户及其物理环境感知的私人纵向信号互动.手机是这样的应用程序的自然平台,因为它们由用户连续携带,连接到可穿戴传感器,并与日常移动应用程序深入集成. 然而,在商品手机上实用LLM细节调整仍然困难.现有的细节调整框架主要基于Python和服务器导向,使其难以部署在移动应用中.我们介绍了MobileFineTuner,这是移动原生开源框架,用于端到端的 LLM细节调整在商品手机上.MobileFineTuner是C++中实现的,并提供可重复使用的培训堆. 为了在移动资源限制下实现细节调整,MobileFineTuner将资源意识的训练运行时间集成到记忆效率的注意力,激活检查点,梯度积累,参数分化和能量意识的规划.我们通过GPT-2,Gemma3和Qwen2.5模型在多个细节调节任务中评估MobileFineTuner在真实的手机上. 结果显示,MobileFineTuner复制了标准的Full-FT和LoRA细调行为,大幅降低了内存压力,提高了内存限制的手机的可执行性. 我们还通过一个私人校园卫生代理应用程序来展示MobileFineTuner,

### 英文原摘要

Large language models (LLMs) are moving from cloud-centric services toward on-device embedded AI, where models interact with private, longitudinal signals sensed from users and their physical environments. Mobile phones are a natural platform for such applications because they are continuously carried by users, connected to wearable sensors, and deeply integrated with daily mobile applications. However, practical LLM fine-tuning on commodity phones remains difficult. Existing fine-tuning frameworks are largely Python-based and server-oriented, making them hard to deploy inside mobile applications. We present MobileFineTuner, a mobile-native open-source framework for end-to-end LLM fine-tuning on commodity mobile phones. MobileFineTuner is implemented in C++ and provides a reusable training stack. To make fine-tuning feasible under mobile resource constraints, MobileFineTuner integrates a resource-aware training runtime with memory-efficient attention, activation checkpointing, gradient accumulation, parameter sharding, and energy-aware scheduling. We evaluate MobileFineTuner on real mobile phones using GPT-2, Gemma 3, and Qwen2.5 models across multiple fine-tuning tasks. The results show that MobileFineTuner reproduces standard Full-FT and LoRA fine-tuning behavior, substantially reduces memory pressure and improves executability on memory-constrained phones. We further demonstrate MobileFineTuner through a private campus health-agent application, where a local LLM is fine-tuned on user-specific wearable-sensing records to provide more personalized responses while keeping raw records on the phone.

## 5. 寻找机器规范性:向大型语言模型研究规范性方法

> 英文原标题：In Search of Machine Normativity: Towards an Approach to Study Normativity in Large Language Models

- **作者：** Stavros Anangou、Christoph Salge
- **来源/日期：** arXiv；2026-11-30；arXiv
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2611.41836v1) · [PDF](https://arxiv.org/pdf/2611.41836v1)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 large language model、large language models、llm、pricing。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

随着大型语言模型 (LLM) 和其他人工智能系统被集成到机构中,他们的个人行为不再解释他们集体做什么,无论是政治机器人影响选举还是定价算法默默结论.规范是理解和引导人工智能和人类人工智能集体的新兴行为的关键成分,但现有的定义不适合任务. 正如Westra等人 (2024) 对动物的辩论,普遍的定义假设人类的规范心理学,包括共享的意图和先进的信仰归因.应用到人工智能,这种框架限制了通过类似于人类的认知产生的规范的搜索,并错过了通过不同的手段产生的规范类型的过程. 我们提出了一个认知认知的行为定义,该定义在群体级规律性上寻找规范,而不是个人心理能力. 根据比较工作,规律性只有在社会上保持下才是规范性的;我们将社会维护作为三个可测量的属性:最小的社会互动 (信息流动),一股权和影响这一股权的手段. 我们添加了多个平衡标准,在相同的条件下,不同的社区可以在不同的稳定规律上汇聚;这捕捉到规范的任意性特征. 我们将它们应用于两项LLM案例研究,并认为当前的研究要么在LLM中寻求类似于人类的心理学,要么明确地加载参与者,因此无法揭示LLM带来的参与. 我们提出了一种两步方法,首先检测行为规范规律性,然后调查它们背后的机制,包括通过培训继承的模拟参与者.

### 英文原摘要

As large language models (LLMs) and other AI systems are integrated into institutions, their individual behaviour no longer explains what they do collectively, whether political bots influence elections or pricing algorithms tacitly collude. Norms are a key ingredient for understanding and steering the emergent behaviour of AI and human-AI collectives, but existing definitions are poorly suited to the task. As Westra et al. (2024) argue for animals, prevailing definitions presuppose a human norm psychology, including shared intentionality and advanced belief attribution. Applied to AI, this framing restricts the search to norms produced by human-like cognition and misses norm-like processes that arise through different means. We propose a cognition-agnostic, behavioural definition that looks for norms in group-level regularities rather than individual psychological capacities. Following comparative work, a regularity is normative only if it is socially maintained; we operationalise social maintenance as three measurable properties: minimal social interaction (information flow), a stake, and the means to affect that stake. We add a multiple-equilibria criterion, under which different communities under similar conditions can converge on different stable regularities; this captures the arbitrariness characteristic of norms. The definition yields three tests that can be run on any multi-agent system. We apply them to two LLM case studies and argue that current research either seeks human-like psychology in LLMs or loads stakes into agents explicitly, and so cannot reveal the stakes LLMs bring with them. We propose a two-step approach that first detects normative regularities behaviourally and then investigates the mechanisms behind them, including emulated stakes inherited through training.

## 6. 物理体验:在线平台上优化,定制和定价合同策略

> 英文原标题：“Phygital” Experiences: Optimization, Tailoring, and Pricing Contract Strategies on Online Platforms

- **作者：** Hongseok Jang、Kyung Sung Jung、Young Kwark
- **来源/日期：** MIS Quarterly；2026-12-01；UTD24 正式发表/OpenAlex
- **分类：** Token 定价、订阅与额度套餐；高质量服务运营机制桥接；相关性评分 9
- **链接：** [论文页](https://doi.org/10.25300/misq/2026/19254) · [DOI](https://doi.org/10.25300/misq/2026/19254)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 pricing、optimization。从摘要看，作者围绕摘要中的研究对象展开分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

技术驱动的工具,如增强现实 (AR) 和虚拟现实 (VR),为在线消费者带来了虚拟空间的产品,并准备成为新的标准.使用更有效的工具,消费者更有可能找到最适合他们的需求的产品. 随着电子商务的不断增长,企业必须仔细考虑是否和如何提供这些工具. 在本文中,我们分析分析了企业的 (1) 提供工具, (2) 优化为电子商务带来实体体验的工具,以及它们的不同程度,取决于 (3) 消费者使用该工具的专业知识的多元性. 我们还考虑了 (4) 定价决策,不同道合同,以及 (5) 公司在工具优化和定制激励方面将利与其产品销售平台的调整.我们发现,一个工具并不总是完美的;经验丰富的用户可以得到一个不完美的工具. 尽管一个工具是针对未经验的用户定制时的最佳效率可能更高,但卖家不追求这种策略,因为它主要有利于平台. 虽然平台并不总是与卖方相同的激励措施,例如工具供应,定价合同和定制偏好,但我们发现,对某些产品类别来说,定制偏好中的这种错误可以减轻. 此外,我们的结果表明,在售价合同下,最佳工具效率总是更高,这使得它成为潜在的双赢解决方案. 此外,我们表明,提供工具可以将平台的偏好从销售转移到销售合同,这通常有利于卖家. 当我们考虑未经历和经验丰富的消费者,产品回报率,不愿面临风险的消费者以及成本障碍的混合物时,我们的结果仍然很强.

### 英文原摘要

Technology-driven tools, such as augmented reality (AR) and virtual reality (VR), bring products to life in a virtual space for online consumers and are poised to become the new standard. With more effective tools, consumers are more likely to find the products that best meet their needs. While these tools enhance online purchasing decisions, consumers vary in their ability to use them effectively. As e-shopping continues to grow, firms must carefully consider whether and how to offer these tools. In this paper, we analytically study the firm’s (1) tool provision, (2) the optimization of a tool that brings a physical experience to e-shopping, and how they differ depending on (3) the heterogeneity of consumer expertise in using the tool. We also consider (4) pricing decisions, different channel contracts, and (5) the alignment of profits with the platform through which the firm sells its products with respect to tool optimization and tailoring incentives. We find that a tool need not always be perfect; experienced users can be given an imperfect tool. Although optimal effectiveness can be higher when a tool is tailored to inexperienced users, sellers do not pursue this strategy, as it primarily benefits the platform. While the platform does not always have the same incentives as the seller in dimensions such as tool provision, pricing contracts, and tailoring preferences, we find that this misalignment in tailoring preferences can be mitigated for certain product categories. Additionally, our results show that optimal tool effectiveness is always higher under a sell-on contract, making it a potential win-win solution. Furthermore, we demonstrate that tool provision can shift the platform’s preference from a sell-to to a sell-on contract, which generally benefits the seller. Altogether, we show that tool provision should be considered jointly with tailoring to different consumer experience levels. Our results remain robust when accounting for a mix of inexperienced and experienced consumers, product returns, risk-averse consumers, and cost barriers.

## 7. 超越机器理解:在人工智能媒介的认识实践中证明人类知识

> 英文原标题：Beyond Machine Understanding: Justifying Human Knowledge in AI-Mediated Epistemic Practices

- **作者：** Silvio Andrae
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-11-30；SSRN/Crossref
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7730800) · [DOI](https://doi.org/10.2139/ssrn.7730800)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 generative ai、equilibrium。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

人工智能 (AI) 的哲学意义超越了机器是否能够思考或理解.由于人工智能越来越多地调解知识生产,它也可能影响人类评估知识要求的解释框架和评估标准. 这篇文章探讨了当管理人类判断的标准本身对人工智能调整的重新配置开放时,这样的框架如何具有认识性合理性. 基于误解主义,关键背景经验主义和广泛的反思平衡,它发展了围绕四个相互关联的,可战胜的要求组织的认识框架合理化的定位性帐户:证据响应能力,解释性和背景充足性,关键可争议性和反思性可修改性. 它的核心贡献是区分三个相关但不等同的理由判断:框架立场,关于现有解释标准的可辩护性;修订令,关于通过或修改它们的理由;以及暂时的认识论关闭,关于在仍存在不确定性的情况下,批判性评估可以合理结论时. 一个假设案例说明了这些判断如何存在分歧,支持合理的修订,揭示不合理的变化或维持合格的认识多元主义.该报告进一步区分了认识足够性与研究目标的更广泛的实践或道德合理性,并解决了回归问题,而没有声称最终认识基础. 而不是提出新的知识一般理论,这篇文章提供了对人类理解和判断的AI调整的评估的既定认识论资源的文本敏感综合.

### 英文原摘要

The philosophical significance of artificial intelligence (AI) extends beyond whether machines can think or understand. As generative AI increasingly mediates knowledge production, it may also influence the interpretive frameworks and evaluative standards through which humans assess knowledge claims. This essay examines how such frameworks can be epistemically justified when the standards governing human judgment are themselves open to AI-mediated reconfiguration. Drawing on fallibilism, critical contextual empiricism, and wide reflective equilibrium, it develops a situated account of epistemic framework justification organized around four interconnected, defeasible requirements: evidential responsiveness, explanatory and contextual adequacy, critical contestability, and reflexive revisability. Its central contribution is to distinguish three related but non-equivalent justificatory judgments: framework standing, concerning the defensibility of existing interpretive standards; revision warrant, concerning the justification for adopting or modifying them; and provisional epistemic closure, concerning when critical assessment may reasonably conclude despite remaining uncertainty. A hypothetical case illustrates how these judgments can diverge, supporting warranted revision, revealing unjustified change, or sustaining qualified epistemic pluralism. The account further distinguishes epistemic adequacy from the broader practical or moral justification of research aims and addresses the regress problem without claiming final epistemic foundations. Rather than proposing a new general theory of knowledge, the essay offers a context-sensitive synthesis of established epistemological resources for evaluating AImediated transformations of human understanding and judgment.

## 8. 通过在CPU--GPU平台进行设计空间探索来对大型语言模型的能源消耗进行特征

> 英文原标题：Characterizing Energy Consumption in Large Language Models through Design Space Exploration on CPU--GPU Platforms for AI Infrastructure Co-Design

- **作者：** Angel Phillips-Ortega、Luis G. Leon-Vega、Niccolo Tosato
- **来源/日期：** arXiv；2026-11-30；arXiv
- **分类：** 数据中心能源、碳与跨时段转移；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](http://arxiv.org/abs/2611.40182v1) · [PDF](https://arxiv.org/pdf/2611.40182v1)

### 一两句话看懂

这篇论文关注“数据中心能源、碳与跨时段转移”，重点涉及 large language model、large language models、llm、llm inference。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 增加了人工智能基础设施的计算和能源需求.本工作介绍了一个设计空间探索 (DSE) 方法来描述CPU和GPU平台上的LLM推断的能量消耗,生成吞吐量和微架构行为. 四种模型和五种GGUF定量测量是使用\texttt{llama.cpp}在仅CPU节点和NVIDIA V100,A100和H100节点进行的评估.该数据集结合全节点电源监测,CPU缓存计数器和GPU内核配置.降低精度可以提高GPU代代的生成吞吐量,而测量GPU内核混合仍然由矩阵操作主导. 重要的是,短时间加速器运行和节点功率包裹的差异限制了跨平台的能源比较.这些发现为能意识的人工智能基础设施共同设计提供了测量基线,同时区分了观察到的系统响应与需要进一步验证的架构解释.

### 英文原摘要

Large Language Models (LLMs) increase the computational and energy requirements of artificial-intelligence infrastructure. This work presents a Design Space Exploration (DSE) methodology to characterize energy consumption, generation throughput, and microarchitectural behavior of LLM inference on CPU and GPU platforms. Four models and five GGUF quantizations are evaluated using \texttt{llama.cpp} on a CPU-only node and NVIDIA V100, A100, and H100 nodes. The dataset combines whole-node power monitoring, CPU cache counters, and GPU kernel profiling. Reduced precision improves generation throughput to different extents across GPU generations, while the measured GPU kernel mix remains dominated by matrix operations. Importantly, short accelerator runs and differences in node power envelopes constrain cross-platform energy comparisons. These findings provide a measured baseline for energy-aware AI infrastructure co-design, while distinguishing observed system responses from architectural explanations requiring further validation.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
