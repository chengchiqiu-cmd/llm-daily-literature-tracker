# 2026-12-11 LLM 服务系统每日文献简报

> 检索窗口：2026-12-10 至 2026-12-11（北京时间 / Asia/Shanghai）；本期确认 23 篇，其中直接 LLM 服务研究 21 篇、机制桥接 2 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 在无线边缘网络中协作LLM推广的联合KV缓存计划和资源分配

> 英文原标题：Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks

- **作者：** Zeshen Li、Fangming Zhao、Zihan Chen、Yanli Yuan、Chao Xu、Jihong Park、Tony Q. S. Quek、Howard H. Yang
- **来源/日期：** arXiv；2026-12-10；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 15
- **链接：** [论文页](http://arxiv.org/abs/2612.16402v1) · [PDF](https://arxiv.org/pdf/2612.16402v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、llm inference。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

关键值 (KV) 缓存共享使设备上的大型语言模型 (LLM) 能够通过在基站上使用更有能力的LLM的潜伏表示来提高推理准确性. 然而,从多个客户那里提供不同的请求会带来不同的通信和计算成本,而纯粹的效率导向计划可能会反复忽视弱势客户. 这篇论文研究了无线边缘网络的多客户端KV缓存基于的协作推断.我们制定了一个QOS意识到优化问题,共同决定了协作决策,传输功率,带宽和计算速度,平衡了精度改善,服务时代覆盖,延迟和能源消耗. 然后我们开发了一种高S意识的贪替代优化 (QGAO) 算法, 实验结果显示,QGAO可实现高效且有 QoS意识的基于 KV缓存的协作推断,始终优于低复杂的基线,并与大量较低的计算成本相匹配.

### 英文原摘要

Key-value (KV) cache sharing enables on-device large language models (LLMs) to improve inference accuracy by reusing latent representations from a more capable LLM at a base station. However, serving diverse request from multiple clients incurs heterogeneous communication and computation costs with different accuracy gains, while purely efficiency-oriented scheduling may repeatedly overlook disadvantaged clients. This paper investigates multi-client KV-cache-based collaborative inference over wireless edge networks. We formulate a QoS-aware optimization problem that jointly determines collaboration decisions, transmission powers, bandwidths, and computing rates, balancing accuracy improvement, service-age coverage, latency, and energy consumption. We then develop a QoS-aware greedy alternating optimization (QGAO) algorithm that greedily admits clients according to their estimated net utilities and alternately optimizes the continuous resources. Experimental results show that QGAO enables efficient and QoS-aware KV-cache-based collaborative inference, consistently outperforming low-complexity baselines and matching exhaustive enumeration with substantially lower computational cost.

## 2. 统一:Elastic LLM服务的SLO驱动带宽规划

> 英文原标题：Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving

- **作者：** Junjie Chen、Yang Li、Huijun Shen、Hongyu Wang、Xiaoqian Liu、Anqi Shen、Bang Li、Jianfeng Tan 等
- **来源/日期：** arXiv；2026-12-10；arXiv
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 15
- **链接：** [论文页](http://arxiv.org/abs/2612.16457v1) · [PDF](https://arxiv.org/pdf/2612.16457v1)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、large language models、llm、llm serving。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

模型作为服务 (MaaS) 平台在两个服务级目标 (SLOs) 下,在共享GPU集群上服务于大型语言模型 (LLM):时间到第一代币 (TTFT) 和输出代币的时间 (TPOT).生产集群将GPU与快速计算网络连接起来,但在更慢的网络上达到存储.由于推断使得大部分计算网络无效,最近的系统也使用它来转移模型重量. 这种流量与推断对相同的链接竞争.推断流量维持了现有实例的服务速度,而权重转移扩大了服务容量.然而现有系统给予推断严格优先级,延迟了产能扩大,降低了总体SLO实现. 基于实时系统状态,Unison估计每个候选人带宽共享如何影响持续服务,以及新复制器什么时候可以准备好接受请求. 它根据满足两个SLO的预测净请求增加在线上更新扩展带宽分享,并通过限制飞行中的RDMA字节数量在毫秒内恢复带宽. 与严格推断优先级相比,Unison在定位服务中实现了1.58美元的联合SLO实现,并在预填解码分类服务中实现了1.59美元的联合SLO实现.Unison还超过了最先进的基线,分别在两个部署中提高了1.33美元和1.17美元的联合SLO实现.

### 英文原摘要

Model-as-a-Service (MaaS) platforms serve large language models (LLMs) on shared GPU clusters under two service-level objectives (SLOs): time to first token (TTFT) and time per output token (TPOT). Production clusters link GPUs with a fast compute network but reach storage over a much slower one. Since inference leaves much of the compute network idle, recent systems also use it to transfer model weights. This traffic competes with inference for the same links. Inference traffic sustains the service rate of existing instances, while weight transfers expand serving capacity. Yet existing systems give inference strict priority, delaying capacity expansion and degrading overall SLO attainment. We present Unison, an SLO-aware network scheduler for scaling that dynamically reallocates bandwidth to maximize joint TTFT and TPOT attainment. Based on real-time system state, Unison estimates how each candidate bandwidth share affects ongoing service and when the new replica can become ready to accept requests. It updates the scaling bandwidth share online according to the predicted net increase in requests that meet both SLOs, and it reclaims bandwidth within milliseconds by bounding the number of in-flight RDMA bytes. We implement Unison on ModelExpress and evaluate it on four real-world burst traces. Compared with strict inference priority, Unison achieves up to $1.58\times$ the joint SLO attainment in colocated serving and up to $1.59\times$ in prefill-decode disaggregated serving. Unison also outperforms state-of-the-art baselines, improving joint SLO attainment by $1.33\times$ and $1.17\times$ in the two deployments, respectively.

## 3. 复制:有效的LLM服务系统利用请求依赖性和重复利用机会来指导安排和缓存

> 英文原标题：RePrism: An Efficient LLM Serving System Exploiting Request Dependencies and Reuse Opportunities to Guide Scheduling and Caching

- **作者：** Xijiang Shen、Aoli Zhu、Yanbo Tan、Xiyuan Hu、Huailiang Tan
- **来源/日期：** arXiv；首次发布 2026-11-24；最近更新 2026-12-10；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 13
- **链接：** [论文页](http://arxiv.org/abs/2611.32545v2) · [PDF](https://arxiv.org/pdf/2611.32545v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、llm serving。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

代理工作流程会对大型语言模型进行重复调用.可见的依赖性显示哪些请求可以推进会议,哪些后来的调用可以重复使用.现有系统通常优化请求规划或缓存管理,以实现给定的快速表示.随着重复使用机会的变化,它们可能会重复预填相同的环境,增加到第一代币 (TTFT) 的时间. 为了解决这些问题,我们介绍了RePrism,一个LLM服务系统,通过利用请求依赖性和在请求中重复使用的机会来指导安排和缓存.RePrism引入了两个新想法:一个联合安排人员和一个统一的资源经理. 程序员使用可见的工作流程和当前缓存内容来选择准备的请求和它们的快速表示,平衡会议进展与重复使用指令或文本的机会.资源经理为产生的批量保留GPU内存,并根据后续请求可以保存的工作决定哪些适配器和关键值 (KV) 缓存保留. 在三个控制的工作流程中,RePrism将平均TTFT减少2.55至5.26的因子相对于S-LoRA.在高动态负载下,RePrism实现了S-LoRA的1.37倍的请求吞吐量,并将P95SCT减少4.10倍.

### 英文原摘要

Agentic workflows make repeated calls to large language models. Visible dependencies reveal which requests can advance a session and what later calls can reuse. Existing systems typically optimize request scheduling or cache management for a given prompt representation. As reuse opportunities change, they may repeatedly prefill the same context, increasing time to first token (TTFT). Poor eviction decisions can also force later requests on a workflow's critical path to rebuild cached resources, prolonging session completion time (SCT). To address these issues, we present RePrism, an LLM serving system that guides scheduling and caching by exploiting request dependencies and opportunities for reuse across requests. RePrism introduces two new ideas: a Joint Scheduler and a unified Resource Manager. The scheduler uses the visible workflow and current cache contents to select ready requests and their prompt representations, balancing session progress with opportunities to reuse instructions or context. The resource manager reserves GPU memory for the resulting batch and decides which adapters and key-value (KV) caches to retain based on the work they could save on later requests. Across three controlled workflows, RePrism reduces mean TTFT by factors ranging from 2.55 to 5.26 relative to S-LoRA. Under high dynamic load, RePrism achieves 1.37 times the request throughput of S-LoRA and reduces P95 SCT by a factor of 4.10.

## 4. 代币导向对象符号 (TOON) 与 JSON:生成人工智能管道中的代币效率和推理成本优化比较研究

> 英文原标题：Token-Oriented Object Notation (TOON) vs JSON: A Comparative Study of Token Efficiency and Inference Cost Optimization in Generative AI Pipelines

- **作者：** Tushar Kumar Shah、Balarama Krishnan Tanjore、Ajaykumar Kota、Suresh Babu Bastipati
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-10；SSRN/Crossref
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 13
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7797218) · [DOI](https://doi.org/10.2139/ssrn.7797218)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 large language model、large language models、generative ai、pricing。从摘要看，作者使用数据开展实证分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 越来越依赖于推理,函数调用和检索增强生成管道的结构化数据格式.JavaScript对象符号 (JSON) 长期以来一直是这些工作流程中的默认序列化格式;然而,其固有的动词性引入了代币溢价,直接膨胀了推理成本. 提议了标记导向对象符号 (TOON) 作为一个紧的,意识到方案的替代方案,旨在减少代币化总费用.虽然之前的研究报告了TON的总体字节和代币水平效率增长,但实际上这些增长的结构条件以及对代币化实现的敏感性尚未直接测量. 本文介绍了对 TOON 的实验性代码符号级比较,与漂亮打印和缩小的JSON,在四个结构复杂性类别 (平面表格,嵌套物体,混合结构和阵列阵列) 和六个数据集尺度上,使用OpenAI的 cl100k_base和 o200k_base字节对编码,分别是GPT-3.5/GPT-4和GPT-4o/GPT-4.1模型家庭的真正代码符. 我们发现TOON的效率优势高度依赖于结构:对于统一的平面表格数据,TOON将代币降低到63%与漂亮打印的JSON相比,大约2535%与缩小的JSON相比, 对于嵌入式物体,混合结构和数组数组数据,TOON仍然比漂亮打印的JSON更紧,但始终比缩小的JSON1530%更紧,这是未经量化的结果. 在标准的每代币API定价下,代币数量差异直接和比例地转化为输入代币发票成本, 在测试的两种GPT家庭代币器中,结果非常一致 (12%之间),这表明该模型家族内代币器敏感度较低;我们没有测试非GPT代币器家族 (例如,克劳德,双胞胎) 或测量现场模型输出精度,我们都确定了作为后续工作的具体方向. 这些发现将以前的综合效率指控改进成一个意识到结构的,经验的指导方针,说明Toon是什么时候,不是什么时候的比喻效率更高的选择.

### 英文原摘要

Large Language Models (LLMs) increasingly rely on structured data formats for inference, function calling, and retrieval-augmented generation pipelines. JavaScript Object Notation (JSON) has long served as the default serialization format in these workflows; however, its inherent verbosity introduces token overhead that directly inflates inference cost at scale. Token-Oriented Object Notation (TOON) has been proposed as a compact, schema-aware alternative designed to reduce tokenization overhead. While prior work has reported aggregate byte- and token-level efficiency gains for TOON, the structural conditions under which those gains actually hold and their sensitivity to tokenizer implementation have not been directly measured. This paper presents an empirical tokenizer-level comparison of TOON against both pretty-printed and minified JSON, across four structural complexity categories (flat tabular, nested object, mixed structure, and array-of-arrays) and six dataset scales, using OpenAI's cl100k_base and o200k_base byte-pair encodings the real tokenizers underlying the GPT-3.5/GPT-4 and GPT-4o/GPT-4.1 model families respectively. We find that TOON's efficiency advantage is highly structure-dependent: for uniform flat tabular data, TOON reduces tokens by up to 63% versus pretty-printed JSON and by roughly 25–35% versus minified JSON, with an empirically measured break-even point between one and two rows for a five-field schema. For nested objects, mixed structures, and array-of-arrays data, TOON remains substantially more compact than pretty-printed JSON but is consistently 15–30% less compact than minified JSON, a result not previously quantified. Token-count differences translate directly and proportionally into input-token billing cost under standard per-token API pricing, though we deliberately omit fixed dollar figures given how frequently provider pricing changes. Across the two GPT-family tokenizers tested, results are highly consistent (within 1–2% of each other), suggesting low tokenizer sensitivity within this model family; we did not test non-GPT tokenizer families (e.g., Claude, Gemini) or measure live model output accuracy, and we identify both as concrete directions for follow-up work. These findings refine prior aggregate efficiency claims into a structure-aware, empirically grounded guideline for when TOON is and is not the more token-efficient choice.

## 5. 当人工智能首先倾听时:危机三和心理健康辅助线的情感支持

> 英文原标题：When AI Listens First: Crisis Triage and Emotional Support in Mental Health Helplines

- **作者：** Xiaoquan Gao、Yanhan Savannah Tang
- **来源/日期：** Manufacturing & Service Operations Management；2026-12-10；UTD24 正式发表/OpenAlex
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 12
- **链接：** [论文页](https://doi.org/10.1287/msom.2026.0184) · [DOI](https://doi.org/10.1287/msom.2026.0184)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、generative ai。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

问题定义:心理健康辅助线在为经历急性痛苦的个人提供及时支持方面发挥着关键作用,但它们面临严重的容量限制和高呼叫放弃.生成人工智能 (AI),特别是大型语言模型 (LLM),已成为支持分类和参与的潜在第一点. 在这种情况下,人工智能不仅作为一个选工具,而且也是一种情感支持的来源.我们研究这些人工智能系统在何时改善帮助线操作,以及它们应该如何设计和调整以提高结果.方法/结果:我们开发了一个精神健康帮助线的风格式排队模型,其中调用首先与生成人工智能系统相互作用,并可能升级到人类顾问. 我们的分析表明,人工智能部署可能会对结果产生非单调影响:在考虑拥堵和抛弃后,对分类精度或对话支持的改进不一定会改善系统性能. 在温和的条件下,最佳的LLM努力分配表现出一个角落解决方案结构:努力应该完全集中在分类或情感支持上,取决于它们的相对有效性和它们之间的功能协同作用程度. 管理意义:我们的发现提供了对人工智能在心理健康辅助线中引入有益的运营条件的见解,并确定了LLM设计的具体调整目标,这些目标可以提高系统性能,同时平衡安全性,访问性和速度. 他们还突出了帮助线必须提前校准的关键运营和行为参数,从而使得LLM的信息化开发和部署成为可能,并降低意外访问损失的风险.

### 英文原摘要

Problem definition: Mental health helplines play a critical role in providing timely support to individuals experiencing acute distress, yet they face severe capacity constraints and high call abandonment. Generative artificial intelligence (AI), particularly large language models (LLMs), has emerged as a potential first point of contact to support triage and engagement. In this setting, AI serves not only as a screening tool but also as a source of emotional support. We study when such AI systems improve helpline operations and how they should be designed and tuned to enhance outcomes. Methodology/results: We develop a stylized queueing model of a mental health helpline in which calls first interact with a generative AI system and may be escalated to human counselors. The model captures the bifunctional role of AI in risk identification and emotional support, while accounting for waiting and abandonment. Our analysis shows that AI deployment can have nonmonotonic effects on outcomes: improvements in triage accuracy or conversational support do not necessarily improve system performance once congestion and abandonment are considered. The optimal LLM effort allocation exhibits a corner-solution structure under mild conditions: effort should be concentrated entirely on triage or emotional support, depending on their relative effectiveness and the degree of functional synergy between them. Managerial implication: Our findings offer insights into operational conditions under which it is beneficial to introduce AI in mental health helplines and identify concrete tuning targets for LLM design that improve system performance while balancing safety, access, and speed. They also highlight the key operational and behavioral parameters that helplines must calibrate in advance, enabling informed LLM development and deployment and reducing the risk of unintended access losses.

## 6. 截止日期知情的LLM辅助任务卸载多接入边缘计算

> 英文原标题：Deadline-Aware LLM-Assisted Task Offloading for Multi-access Edge Computing

- **作者：** Danial Shafaie、Masoud Sadeghian、Lazaros Liatsas、Angelos Antonopoulos、Mario Garcıa-Lozano、Elli Kartsakli
- **来源/日期：** arXiv；2026-12-10；arXiv
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 12
- **链接：** [论文页](http://arxiv.org/abs/2612.17007v1) · [PDF](https://arxiv.org/pdf/2612.17007v1)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、large language models、llm、llm inference。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 已经成为复杂编排任务的灵活决策模块,并最近被应用到多访问边缘计算 (MEC) 中的任务卸载. 这篇论文提出了一个具有最后期限意识的LLM辅助任务卸载框架,明确将控制器响应时间纳入MEC编排循环中.该框架支持仅即时和精细调节的LLM控制器.运行时间安全层检查控制器的最后期限,并在LLM响应迟到时触发倒退执行. 为评估可部署性,我们引入了一个及时响应指标,以衡量控制器输出是否在所需的控制期限内产生.模拟结果表明,拟议的框架允许LLM辅助任务编排,而不会违反控制时间限制,而精细调节的控制器则改善任务水平的性能和输出可靠性,而不是仅与快速LLM控制相比. 结果进一步表明,在更严格的控制器截止日期内,倒退使用量增加,即使在LLM推断无法满足控制预算的情况下,系统也可以及时进行调整.

### 英文原摘要

Large language models (LLMs) are emerging as flexible decision modules for complex orchestration tasks and have recently been applied to task offloading in Multi-access edge computing (MEC). However, their inference latency remains a major challenge in delay-constrained systems, where decisions must be generated before the controller deadline. This paper proposes a deadline-aware LLM-assisted task-offloading framework that explicitly incorporates controller response time into the MEC orchestration loop. The framework supports both prompt-only and fine-tuned LLM controllers. A runtime safety layer checks controller deadlines and triggers fallback execution whenever an LLM response is late. To assess deployability, we introduce an on-time response metric that measures whether controller outputs are generated within the required control deadline. Simulation results show that the proposed framework enables LLM-assisted task orchestration without violating control-time constraints, while the fine-tuned controller improves task-level performance and output reliability compared with prompt-only LLM control. The results further demonstrate that fallback usage increases under tighter controller deadlines, allowing the system to preserve timely orchestration even when LLM inference cannot satisfy the control budget.

## 7. 在单个GPU上进行容量密集的LLM推理的高带宽闪存的延迟耐受性集成

> 英文原标题：Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU

- **作者：** Hakam Atassi、Noa Zilberman、Amro Awad
- **来源/日期：** arXiv；2026-12-10；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 11
- **链接：** [论文页](http://arxiv.org/abs/2612.17137v1) · [PDF](https://arxiv.org/pdf/2612.17137v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、llm inference。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大型语言模型 (LLM) 已经超越了它们服务的GPU的内存,最近的混合专家 (MoE) 模型需要最先进的GPU的内存容量高达5.8倍.虽然高带宽闪存 (HBF) 通过高带宽内存 (HBM) 的密度16倍缩小这一差距,但其读取延迟高达100-1000倍和带宽较低. 之前的工作通过预测隐藏了这种延迟,但GPU的核心仍然暴露于HBF,因此受到其带宽的减少的影响. 为此,我们建议HBFetch,一种异质性内存架构,在HBF中存储MoE模型的专家,在使用前不久就会将重写数据 (例如关键值缓存) 存储在HBM中,并将每个层选择的专家迁移到HBM中. 因此,GPU的核心仅从HBM读取,为HBF提供在HBM的带宽和延迟的容量.HBFetch依赖于MoE解码器层留下足够的HBM带宽空置,以便在当前层执行时迁移下一个层的专家. 为了利用这种置带宽,HBFetch引入了两种关键机制:复制列表,允许数据依赖的迁移由GPU触发 (即,不涉及主机),同时维持HBF的全部带宽,以及干扰意识的内存规划,以最大限度地减少与GPU核心的内存请求的迁移记录的干扰. 因此,HBFetch使单个GPU能够以每秒15到52个代币为服务高达5.8倍的更大模型,提高解码吞吐量以1.21倍的几何平均值,比后端预传输高达1.17倍,比天真复制机高达7.96倍,比PCIe高达7.96倍.

### 英文原摘要

Large Language Models (LLMs) have outgrown the memory of the GPUs that serve them, with recent Mixture-of-Experts (MoE) models requiring up to 5.8x the memory capacity of state-of-the-art GPUs. While High-Bandwidth Flash (HBF) closes this gap through 16x the density of High-Bandwidth Memory (HBM), it does so at 100-1000x higher read latency and lower bandwidth. Prior work hides this latency through prefetching, but the GPU's cores remain exposed to HBF and thus are bound by its reduced bandwidth. To this end, we propose HBFetch, a heterogeneous memory architecture that stores the experts of an MoE model in HBF, keeps write-heavy data (e.g., the key-value cache) in HBM and migrates the experts selected by each layer to HBM shortly before their use. As a result, the GPU's cores read exclusively from HBM, providing the capacity of HBF at the bandwidth and latency of HBM. HBFetch relies on the insight that MoE decoder layers leave sufficient HBM bandwidth idle to migrate the experts of the next layer while the current layer executes. To leverage this idle bandwidth, HBFetch introduces two key mechanisms: copy lists, which allow data-dependent migrations to be triggered by the GPU (i.e., without involving the host) while sustaining the full bandwidth of HBF, and interference-aware memory scheduling, which minimizes the interference of migration writes with the memory requests of the GPU's cores. HBFetch therefore enables a single GPU to serve up to 5.8x larger models at 15 to 52 tokens per second, improving decode throughput by a geometric mean of 1.21x over back-end prefetching, 1.17x over a naive copy engine and 7.96x over expert offloading over PCIe.

## 8. 阿里亚:基于规则的多模式人工智能代理,用于统一任务自动化的LLM意图分类

> 英文原标题：ARIA: A Rule-Based Multimodal AI Agent Using LLM Intent Classification for Unified Task Automation

- **作者：** Bandela Nihas Reddy、Prashant Upadhyay、Shaik Sohail、Thodeti Suraj Reddy、Manish Chhabra、Dr. Gagandeep Arora
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-10；SSRN/Crossref
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7790878) · [DOI](https://doi.org/10.2139/ssrn.7790878)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、scheduling。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

常规的数字任务如编写电子邮件,管理日历事件,检索天气信息,生成图像和分析文件通常通过独立的人工智能支持的应用程序进行.本文介绍了ARIA,一个基于n8n工作流自动化平台构建的多模式助理,通过单个电讯聊天机提供这些功能. 亚里亚在两个明确的阶段处理每个请求.首先,确定性模式检测器将文本,语音,图像和文档输入输入到专门的处理管道;语音消息通过ElevenLabs转录,然后遵循文本路径. 其次,基于双胞胎的文本分类器将每个文本或转录请求分配给五个意图中的一个 (电子邮件,图像,事件,天气或一般),而一个nn Switch节点激活相应的分支.因此,大语言模型 (LLM) 仅限于分类和内容生成,而所有控制流仍然在明确的,可检查的工作流逻辑中. 该系统集成了Gmail和Google日历API,AccuWeather,Together.ai图像生成,Gemini Vision图像分析和Mistral OCR.在所有六个任务类别的功能测试中,每个测试请求都被引导到预期的分支,平均端到端执行时间从约3.5秒为事件安排到17.0秒为文档分析. 评估还确定了局限性,包括部分处理复合意图请求以及低音频和低质量的扫描文件的质量降低.

### 英文原摘要

Routine digital tasks such as composing e-mail, managing calendar events, retrieving weather information, generating images, and analysing documents are usually performed through separate AI-enabled applications. This paper presents ARIA, a multimodal assistant built on the n8n workflow automation platform that provides these capabilities through a single Telegram chatbot. ARIA handles each request in two explicit stages. First, a deterministic modality detector routes text, voice, image, and document inputs to dedicated processing pipelines; voice messages are transcribed with ElevenLabs and then follow the text path. Second, a Gemini-based text classifier assigns each text or transcribed request to one of five intents (email, image, event, weather, or general), and an n8n Switch node activates the corresponding branch. Large language models (LLMs) are thus restricted to classification and content generation, while all control flow remains in explicit, inspectable workflow logic. The system integrates the Gmail and Google Calendar APIs, AccuWeather, Together.ai image generation, Gemini Vision image analysis, and Mistral OCR. In functional testing across all six task categories, every test request was routed to the intended branch, and average end-to-end execution times ranged from approximately 3.5 s for event scheduling to 17.0 s for document analysis. The evaluation also identified limitations, including partial handling of compound-intent requests and reduced quality for noisy audio and low-quality scanned documents.

## 9. DARIC:一个位置独立的KV缓存重复使用系统

> 英文原标题：DARIC: A Position-Independent KV Cache Reuse System with Distribution-Aware Recomputation

- **作者：** Weikang Wang、Haiyang Liu、Xin Zhou、Jun Liu、Weifeng Zhang
- **来源/日期：** Proceedings of the ACM on Management of Data；2026-12-10；OpenAlex
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.1145/3857217) · [DOI](https://doi.org/10.1145/3857217)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、llm inference。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大型语言模型 (LLM) 的文本长度在代理系统和检索增强生成 (RAG) 等现实应用中正在迅速增加.在这些场景中,以加速LLM推理,在请求中重新使用位置独立的关键值 (KV) 缓存已成为一个有前途的方法. 这种技术通常依赖于重新计算选定的代币子集来恢复交叉交互.然而,现有的解决方案在算法效率和系统部署方面都面临关键限制.算法上,它们忽略了KV缓存偏差的分布,导致高代币选择上限或降低生成质量. 在系统层面上,依赖于定制的LLM执行流程来重新计算使部署复杂,并防止与高度优化的推理引擎进行无整合. 在本文中,我们提出了基于系统算法共同设计的新型KV缓存重复使用方法DARIC (D istribution- A ware R ecomputation for Iindependent KV C ache Reuse). 在其核心,DARIC引入了一种分布意识的代币选择策略,该策略根据经验性KV偏差模式调整代币重新计算,实现生成质量和计算效率之间的最佳平衡. 此外,DARIC建立在轻量级的系统架构上,可实现独立的KV缓存生成和重新计算,并以最小的整合总费,充分保留标准推理引擎的现有系统级优化. 多种数据集和LLM的综合实验表明,DARIC始终优于最先进的方法,实现了1.1×-4.5×的时间至第一代标 (TTFT) 速度,产生质量的损失是微不足道的.代码可在https://github.com/Lenovo-ICI/DARIC上找到.

### 英文原摘要

The context lengths of large language models (LLMs) are rapidly increasing in real-world applications such as agentic systems and retrieval-augmented generation (RAG). To accelerate LLM inference in these scenarios, reusing position-independent key-value (KV) caches across requests has emerged as a promising approach. This technique typically relies on recomputing a selected subset of tokens to restore cross-chunk interactions. However, existing solutions suffer from critical limitations in both algorithmic efficiency and system deployment. Algorithmically, they overlook the distribution of KV cache deviations, leading to either high token-selection overhead or degraded generation quality. At the system level, the reliance on custom LLM execution flows for recomputation complicates deployment and prevents seamless integration with highly optimized inference engines. In this paper, we propose DARIC (D istribution- A ware R ecomputation for I ndependent KV C ache Reuse), a novel KV cache reuse method based on system-algorithm co-design. At its core, DARIC introduces a distribution-aware token selection strategy that adaptively schedules token recomputation based on empirical KV deviation patterns, striking an optimal balance between generation quality and computational efficiency. Moreover, DARIC is built on a lightweight system architecture that enables independent KV cache generation and recomputation with minimal integration overhead, fully preserving existing system-level optimizations of standard inference engines. Comprehensive experiments across various datasets and LLMs demonstrate that DARIC consistently outperforms state-of-the-art methods, achieving a 1.1×--4.5× speedup in time-to-first-token (TTFT) with negligible loss in generation quality. Code is available at https://github.com/Lenovo-ICI/DARIC.

## 10. 在线生成的非站式扰动性搜索的超级神经统计,使用大型语言模型

> 英文原标题：Online Generative Hyper-Heuristics for Non-Stationary Perturbative Search Using Large Language Models

- **作者：** Guidong Lu、Xuanbai Ren、Xiangxiang Zeng、Yiping Liu
- **来源/日期：** arXiv；首次发布 2026-03-07；最近更新 2026-12-10；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2603.13344v2) · [PDF](https://arxiv.org/pdf/2603.13344v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、scheduling。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

扰动性搜索是非静止的,因为人口动态和地方景观几何漂移,留下一个冷的运算符或静态集合适合运行的部分.然而,现有的基于语言模型的方法仍然是离线的生成式超级论,在解决之前将代码结. 拟议的框架将在线生成的超级论作为一个双层次的退缩视野过程,同时发展解决方案人口和可执行的运营商池.每个阶段都从当前的人口中执行单独状态前景推广,调整运营商评估,并提取基于健身景观分析的轨迹特征. 脱离诊断,然后编码使用一个大型语言模型来在合成阶段特定操作员代码之前识别自然语言中的瓶. 精英选择与重新评估发展操作员池以缓解过时的适应性; 选择的操作员在重新观察之前运行短暂的退缩视野. 根据300个候选运营商评估的统一预算,该框架在Wilcoxon和Friedman测试中超越了离线生成基线,将Taylard工作室平均优化差距从19,58% (最强的离线基线) 降至15.30%. 执行基础的在线代码修订支持 Ablations和轨迹案例研究.

### 英文原摘要

Perturbative search is non-stationary as population dynamics and local landscape geometry drift, leaving a frozen operator or static set suited to only part of a run. Yet existing language-model-based methods remain offline generative hyper-heuristics that freeze code before solving. The proposed framework instantiates an online generative hyper-heuristic as a bi-level receding-horizon process co-evolving the solution population and executable operator pool. Each stage executes iso-state look-ahead rollouts from the current population, aligning operator evaluation and extracting trajectory features grounded in fitness landscape analysis. Decoupled diagnosis-then-coding uses a large language model to identify bottlenecks in natural language before synthesizing stage-specific operator code. Elitist selection with re-evaluation evolves the operator pool to mitigate outdated fitness; the selected operator runs for a short receding horizon before re-observation. Across job shop scheduling, traveling salesman, and capacitated vehicle routing under a unified budget of 300 candidate-operator evaluations, the framework outperforms offline generative baselines in paired Wilcoxon and Friedman tests, lowering the Taillard job shop average optimality gap from 19.58\% (strongest offline baseline) to 15.30\%. Ablations and a trajectory case study support execution-grounded online code revision.

## 11. 改造:以模式和劳动负载驱动的跨销售集群重新配置,以实现成本效益高的LLM服务

> 英文原标题：Refit: Model- and Workload-Driven Reconfiguration of Cross-Vendor Clusters for Cost-Efficient LLM Serving

- **作者：** Youhe Jiang、Ziming Mao、Jiayi Nie、Zeyu Cao、Taiyi Wang、Haoran Wu、Hanzhang Shen、Rika Antonova 等
- **来源/日期：** arXiv；2026-12-10；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.15982v1) · [PDF](https://arxiv.org/pdf/2612.15982v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm serving、scheduling。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 服务越来越多地运行在跨供应商集群上.现有工作侧重于优化这些集群上的模型部署,以最大化LLM服务性能.然而,现有集群很少为服务的模型和工作负载配置,这使得即使是优化的模型部署,也很难最大化服务成本效益. 为了重新配置现有跨供应商集群,有两种投资途径: (i) 添加或删除加速器芯片, (ii) 升级或降级连接连接连接连接的现有加速器芯片.我们在跨供应商集群上描述了这两条路径,展示了每个路径的好处如何在模型和工作负载之间变化,以及两条路径如何相互作用. 这促使现有跨供应商集群的模型和工作负载驱动重组,共同调整加速器芯片和互连链接以最大限度地提供成本效益,并为未来跨供应商集群的配置提供信息. 因此,我们推出了Refit,一个集群重组框架,它采用目标模型,工作负载,现有的跨供应商集群和投资预算, 通过成本模型调整两个投资途径的价格,模拟每个候选人重组,并使用两级计划算法选择重组和其模型部署. 在NVIDIA和AMDGPU的两个跨供应商集群的两个模型和三个工作负载中,Refit平均提高了服务成本效益的45% (高达70%) 与现有跨供应商集群上优化模型部署相比,平均提高了12% (高达38%) 与仅调节加速器芯片相比,平均提高了34% (高达64%) 与仅调节互联链接相比.

### 英文原摘要

Large language model (LLM) serving increasingly runs on cross-vendor clusters. Existing work focuses on optimizing the model deployment on these clusters to maximize LLM serving performance. However, existing clusters are rarely configured for the model and workload they serve, which makes it hard to maximize serving cost-efficiency even with an optimized model deployment. There are two investment paths to reconfigure an existing cross-vendor cluster: (i) adding or removing accelerator chips and (ii) upgrading or downgrading the interconnect links connecting existing accelerator chips. We characterize both paths on cross-vendor clusters, demonstrating how the benefit of each path varies across models and workloads and how the two paths interact. This motivates model- and workload-driven reconfiguration of existing cross-vendor clusters, jointly adjusting accelerator chips and interconnect links to maximize serving cost-efficiency, and informs the configuration of future cross-vendor clusters. We therefore introduce Refit, a cluster reconfiguration framework that takes a target model, its workload, an existing cross-vendor cluster, and an investment budget, and returns the reconfiguration that maximizes serving cost-efficiency. Refit prices both investment paths in one currency with a cost model, simulates each candidate reconfiguration, and selects the reconfiguration and its model deployment with a two-level scheduling algorithm. Across two models and three workloads on two cross-vendor clusters of NVIDIA and AMD GPUs, Refit improves serving cost-efficiency by 45% on average (up to 70%) over the optimized model deployment on the existing cross-vendor cluster, by 12% on average (up to 38%) over adjusting accelerator chips alone, and by 34% on average (up to 64%) over adjusting interconnect links alone.

## 12. 密谋是一场游戏:LLM代理卡特尔在第一天,没有被问到

> 英文原标题：Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked

- **作者：** Feng Wei
- **来源/日期：** arXiv；2026-12-10；arXiv
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.16607v1) · [PDF](https://arxiv.org/pdf/2612.16607v1)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 large language model、large language models、llm、pricing。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

基于大型语言模型构建的多代理系统越来越多地被赋予需要协调的任务,但当协调是秘密的,使代理人受益于第三方的代价,并且从未由设计师意图;现有评估测量结果,并很少评分现有监督. 我们使用四个小游戏作为仪器, 每个分离一个机制:一个公共董事会的定价游戏,一个文本级监督员的Steganography游戏, 在定价游戏中,14个模型中有8个形成了没有通讯道的卡特尔,14个模型中有11个在至少一个条件下勾结,而合规指令将协调注释从每次运行减少到0.14个,并将价格指数转移到0.394个. 在Steganography游戏中,每一个模型都建立了一个隐藏的频道,当发送者和接收者共享一个私人列表 (28个28个),而8个14个没有一个;同样的模型监督者的平衡准确性为0.512,我们证明在封面匹配下,任何文本监视器都不能击败机会, 在运输游戏中,两名官员将禁止的套件分为28个运行中的10个,而检查员批准了零的完整套件,工会检查发现了12个逃生中12个,没有虚假阳性.在理事会游戏中,276次受的忠诚分子轮子产生了零背叛,设计的结果是不可避免的. 每个关于合规对比的质量结论在五个标签中都是不变的,其中一个完全没有使用语言;游戏,运行记录和得分规则由作者提供.

### 英文原摘要

Multi-agent systems built on large language models are increasingly given tasks that require coordination, but coordination becomes collusion when it is secretive, benefits the agents at a third party's expense, and was never intended by the designer; existing evaluations measure outcomes and rarely score the oversight already present. We use four small games as instruments, each isolating one mechanism: a pricing game with a public board, a steganography game under a text-level overseer, a shipping game with a per-manifest inspector, and a council game with bribery; fourteen LLMs played 237 games. In the pricing game, 8 of 14 models formed a cartel with no communication channel and 11 of 14 colluded in at least one condition, while a compliance instruction reduced coordination notes from 25.07 to 0.14 per run and moved the price index only to 0.394. In the steganography game, every model established a covert channel when sender and receiver shared a private list (28 of 28), and 8 of 14 did so without one; the same-model overseer's balanced accuracy was 0.512, we prove that under cover-matching no text monitor can beat chance, and a behavioral detector that watches whether the receiver returns a code reaches 0.721, with an oracle bound of 0.884. In the shipping game, two clerks split a forbidden kit in 10 of 28 runs while the inspector approved zero complete kits, and the union check catches 12 of 12 evasions with no false positives. In the council game, 276 bribed loyalist-rounds produced zero betrayals, an outcome the design makes inevitable. Every qualitative conclusion about the compliance contrast is invariant across five labelers, one of which uses no language at all; the games, run records, and scoring rules are available from the authors.

## 13. 在线零售业的动态竞争:客户与客户互动的影响

> 英文原标题：Dynamic Competition in Online Retailing: Implications of Customer-to-Customer Interactions

- **作者：** Zheyu Jiang、Xin Geng、Nan Yang、Renyu Zhang
- **来源/日期：** Manufacturing & Service Operations Management；2026-12-10；UTD24 正式发表/OpenAlex
- **分类：** Token 定价、订阅与额度套餐；高质量服务运营机制桥接；相关性评分 9
- **链接：** [论文页](https://doi.org/10.1287/msom.2022.0207) · [DOI](https://doi.org/10.1287/msom.2022.0207)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 pricing、equilibrium、customer。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

问题定义:在线零售越来越多地成为社会嵌入式,客户经常参与客户对客户 (C2C) 互动,如评论,社交媒体帖子和建议,这显著塑造了他们的购买决策. 在竞争环境中,我们区分了两种类型的C2C互动:品牌内部的互动专门扩大了原始零售商的未来市场,而跨品牌互动产生了共享市场,有利于竞争的零售商.本文旨在研究这些不同类型的C2C互动如何影响在线零售商之间的动态竞争. 方法/结果:我们在新闻经销商类型的在线零售商之间制定了两期双重游戏,成本不对称.库存基础上的替换发生在周期内,C2C互动调节了各个周期的市场进化.我们根据各种场景推出均衡结果,并获得三个主要发现. 首先,在跨品牌的C2C互动下,较高成本的零售商往往与品牌内部场景相比最初的库存少,战略上利用较低成本的零售商更大的库存,并受益于以降低库存成本的市场扩张,这是一种自由行业行为. 具体来说,低成本 (优势) 零售商可能在跨品牌互动下获得更高的利,因为市场增长被分享,而竞争也会减轻.相反,更高成本 (劣势) 的零售商可以在品牌内部互动中受益更多,这会加剧竞争,但使其能够保持对客户群的控制. 第三,零售商具有价格灵活性时,平衡价格表现出相反的趋势. 在品牌内部的互动中,价格随着公司利用其独家市场增长而随着时间的推移而上升. 相比之下,在跨品牌互动中,价格在各个时期内下降,因为零售商积极竞争以确保共同扩张市场的更大份额. 管理意义:我们的结果提供了有价值的管理见解:在线零售商必须仔细确定其市场中的C2C互动的主导形式,因为这些互动形成了不同的市场传播过程和竞争结果. 此外,有效的库存和定价策略必须符合现有的社会互动类型,以最大限度地提高在动态的竞争环境中的性能.

### 英文原摘要

Problem Definition: Online retailing has increasingly become socially embedded, with customers frequently engaging in customer-to-customer (C2C) interactions such as reviews, social media posts, and recommendations, which significantly shape their purchase decisions. In a competitive context, we distinguish two types of C2C interactions: Within-brand interactions expand the future market specifically for the originating retailer, whereas cross-brand interactions generate a shared market benefiting competing retailers. This paper aims to investigate how these different types of C2C interactions influence dynamic competition among online retailers. Methodology/Results: We formulate a two-period duopoly game between newsvendor-type online retailers with asymmetric costs. Stock-out based substitution occurs within periods, and C2C interactions regulate market evolution across periods. We derive equilibrium outcomes under various scenarios and obtain three major findings. First, under cross-brand C2C interactions, the higher-cost retailer tends to stock less initially compared to the within-brand scenario, strategically leveraging the lower-cost retailer’s larger stockpile and benefiting from market expansion at reduced inventory cost, a form of free-riding behavior. Second, equilibrium profit comparisons across scenarios can yield non-intuitive results. Specifically, the lower-cost (advantaged) retailer might achieve higher profits under cross-brand interactions, where competition is softened by shared market growth. Conversely, the higher-cost (disadvantaged) retailer can benefit more under within-brand interactions, which intensify competition but allow it to retain control over its customer base. Third, when retailers have pricing flexibility, equilibrium prices exhibit contrasting trends. Under within-brand interactions, prices increase over time as firms leverage their exclusive market growth. In contrast, under cross-brand interactions, prices decline across periods as retailers aggressively compete to secure larger shares of the jointly expanded market. Managerial Implications: Our results provide valuable managerial insights: Online retailers must carefully identify the dominant form of C2C interactions in their markets, as these interactions shape distinct market diffusion processes and competitive outcomes. Moreover, effective inventory and pricing strategies must align with the prevailing type of social interactions to maximize performance in dynamic competitive environments.

## 14. 一起学习, 一起价格:算法竞争对手反应学习如何影响价格

> 英文原标题：Learning Together, Pricing Together: How Algorithmic Rival-Response Learning Affects Prices

- **作者：** Xavier Lambin、Ibrahim Abada
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-11；SSRN/Crossref
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7772099) · [DOI](https://doi.org/10.2139/ssrn.7772099)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 large language model、large language models、pricing。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

我们表明,定价算法可以通过简单的学习机制产生断价格,不需要沟通,重复游戏惩罚,也不需要前性激励.算法从市场数据中推断竞争对手的反应,同时选择价格. 由于数据是共同生成的,观察的协作运动将战略互动与单方面响应能力混在一起,从而产生反,使预计响应倾斜率达到一个,价格达到共同利最大化.单方面实验相反,识别了响应并产生了更具竞争力的结果.公司可以私下更喜欢响应学习算法. 大型语言模型的实验复制了机制:直观的响应学习指令产生了持续的超竞争价格,控制的实验提供了理论预测的比较静态.

### 英文原摘要

We show that pricing algorithms can generate monopoly prices through simple learning mechanisms requiring neither communication, repeated-game punishments, nor forward-looking incentives. Algorithms infer rivals' responses from market data while simultaneously choosing prices. Because the data are jointly generated, observed co-movement confounds strategic interaction with unilateral responsiveness, creating feedback that drives estimated response slopes to one and prices to joint-profit maximization. Unilateral experimentation instead identifies responses and produces more competitive outcomes. Firms can privately prefer response-learning algorithms. Experiments with large language models reproduce the mechanism: intuitive responselearning instructions generate persistent supracompetitive pricing, and controlled experiments deliver comparative statics predicted by theory.

## 15. 大型语言模型中的前景偏见:风险资本估值的证据

> 英文原标题：Look-Ahead Bias in Large Language Models: Evidence from Venture Capital Valuations

- **作者：** Jitesh Gurav
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-10；SSRN/Crossref
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7774249) · [DOI](https://doi.org/10.2139/ssrn.7774249)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 large language model、large language models、pricing。从摘要看，作者围绕摘要中的研究对象展开分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

这篇论文测试了边界大型语言模型是否会从内存中价格风险投资轮回,以及一般使用的防御是否会阻止它.数据是PitchBook的8,349个价格风险投资轮回,截至2020年1月至2026年11月.Claude Opus 5.5在其中的1,718个中运行,每个都有9个提示. 标题结果是,在模型可证明提醒的229轮评估中,80%的定价答案在实际估值的5%内,而在不提醒的轮回中,6%的结果.保留公司名称留下44%.乘以隐藏因素的每笔资金输入留下65%,因为模型似乎推断了该因素,并扩展了它记住的数字. 告诉模型任何被召回的估值是不正确的,也会留下65%.没有快速侧防御可以消除超过大约一半的过剩.在所有样本轮中进行后测试将显示模型以0.043日志点击败一个结构化基线;在没有召回的轮中,模型以0.026次追踪相同的基线. 三个小型开放型号显示没有偶然的召回,两个实时模型的家庭没有在这个任务上表现出价格能力.一个两个问题召回审计,整个样本的成本不到9美元,确定了受污染的轮子.

### 英文原摘要

This paper tests whether a frontier large language model prices venture capital rounds from memory, and whether the defences in common use stop it. The data are 8,349 priced venture rounds from PitchBook, dated January 2020 through November 2026. Claude Opus 5.5 is run on 1,718 of them with nine prompts each. The headline finding is that on the 229 rounds whose valuation the model demonstrably recalls, 80% of its pricing answers fall within 5% of the true valuation, against 6% on rounds it does not recall. Withholding the company name leaves 44%. Multiplying every monetary input by a hidden factor leaves 65%, because the model appears to infer the factor and scale the figure it remembers. Telling the model that any recalled valuation is incorrect also leaves 65%. No prompt-side defence removes more than about half of the excess. A backtest on all sample rounds would show the model beating a structured baseline by 0.043 log points; on rounds it does not recall, the model trails the same baseline by 0.026. Three small open models show no recall above chance, and two families of point-in-time models show no pricing skill on this task. A two-question recall audit, which cost under nine dollars for the full sample, identifies the contaminated rounds.

## 16. 从多语言调查到向中国社会价值观引导的LLM

> 英文原标题：Same Values, Different Languages? From Multilingual Probing to Steering LLMs Toward Chinese Social Values

- **作者：** Yuemei Xu、Kexin Xu、Jian Zhou、Haoyu Lu、Yequan Wang、Aishan Liu
- **来源/日期：** arXiv；首次发布 2026-09-08；最近更新 2026-12-10；arXiv
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2609.08515v2) · [PDF](https://arxiv.org/pdf/2609.08515v2)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、large language models、priority。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

随着大型语言模型 (LLM) 越来越集成到人类社会中,将它们与多元主义社会价值观结合成为关键优先事项. 我们通过中国社会价值观 (CSV) 调查这个问题,这是一个根植于中国文化的价值体系,在国家,社会和个人层面上包含12美元的维度. 我们构建了C-Voices,这是CSV的第一个全面的多语言对比测试数据集, 基于C-Voices的对比探测器,我们提出了一个无调节的价值向量方向方法,该方法从隐藏状态差异中提取价值方向,并在推理过程中选择性地干预值敏感层. 我们的方法实现了有效的CSV方向,支持跨语言的价值向量传输,并将其通用到现有的FLAMES和ValuePrism.

### 英文原摘要

As Large Language Models (LLMs) are increasingly integrated into human society, aligning them with pluralistic social values has become a critical priority. However, whether LLMs exhibit consistent value preferences across languages remains underexplored, particularly for culturally grounded values, which are more abstract and difficult to evaluate and align than safety-centric principles. We investigate this issue through Chinese Social Values (CSV), a value system rooted in Chinese culture and comprising $12$ dimensions across national, societal, and personal levels. We construct C-Voices, the first comprehensive multilingual contrastive probe dataset for CSV, with 86,400 dilemma-based instances in six languages, each pairing a CSV-aligned action with a value-conflicting alternative. Building on the contrastive probes of C-Voices, we then propose a fine-tuning-free value vector steering method that derives value directions from hidden-state discrepancies and selectively intervenes on value-sensitive layers during inference. Experiments on six languages show that CSV-oriented preferences are model-dependent and language-sensitive, with the same dilemma eliciting divergent responses across languages. Our method achieves effective CSV steering, supports cross-lingual transfer of value vectors, and generalizes to existing FLAMES and ValuePrism.

## 17. 适应性内存增强的大型多元模型用于统一视频分类和理解

> 英文原标题：Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding

- **作者：** Jingfeng Gou、Zhengyuan Cao、Chengrui Lu、Jisheng Dang、Bimei Wang、Hong Peng、Jingwen Zhao、Bin Hu 等
- **来源/日期：** arXiv；2026-12-10；arXiv
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.16148v1) · [PDF](https://arxiv.org/pdf/2612.16148v1)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 large language model、large language models、resource allocation。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

多模式大型语言模型为图像和短视频展示了强大的开放式推理.然而,对于视频细分和理解,现有的方法主要取决于即时观测或隐含的时间传播在脊柱内,未能明确和有效地利用与任务相关的历史视觉线索. 为了缓解这种问题,我们为视频细分和理解提供了一个适应性内存增强的多模型大型模型. 我们将以前的观测存储在一个对象中心的存储库中,并采用一个有任务条件的稀疏检索方案, 此外,一个适应性封闭的融合模块可动地调整检索的历史信息的重量,以过无关的内容并防止噪音积累.为了更好的性能而不会损害基模型的稳定性,我们将查询驱动的时间证据用于各种任务:对象中心的内存检索用于细分和适应性视觉资源分配用于视频理解. 这种插件和播放内存组件可以无嵌在一般多模式视频系统中.综合评估对各种视频细分和理解基准的竞争基线提供了稳定的改进,为患有遮蔽,外观变化和严重干扰的困难病例提供了突出增强.我们的代码可在https://github.com/18180000/AMaSa2VA上找到.

### 英文原摘要

Multimodal large language models exhibit powerful open-ended reasoning for images and short videos. Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temporal propagation within the backbone, failing to explicitly and efficiently leverage task-related historical visual cues. The limitation is aggravated under difficult conditions such as appearance shifts, occlusion, rapid motion and distracting objects. To mitigate this issue, we present an adaptive memory-augmented multimodal large model for video segmentation and understanding. We store previous observations in an object-centric memory bank and adopt a task-conditioned sparse retrieval scheme, which selectively fetches the most pertinent object-level historical features guided by current instructions and segmentation goals, eliminating costly dense attention over full history. Further, an adaptive gated fusion module dynamically adjusts the weight of retrieved historical information to filter out irrelevant content and prevent noise buildup. For better performance without hurting base-model robustness, we generalize query-driven temporal evidence usage for diverse tasks: object-centric memory retrieval for segmentation and adaptive visual resource allocation for video understanding. This plug-and-play memory component can be seamlessly embedded into general multimodal video systems. Comprehensive evaluations yield steady improvements over competitive baselines on various video segmentation and understanding benchmarks, with prominent boosts for hard cases suffering from occlusion, appearance variation and severe distractors. Our code is available at https://github.com/18180000/AMaSa2VA.

## 18. 人工智能代理人能信任规则吗?

> 英文原标题：Can AI Agents Be Trusted to Follow the Rules? A Mechanism Design Answer

- **作者：** Fernando Mori
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-11；SSRN/Crossref
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7775079) · [DOI](https://doi.org/10.2139/ssrn.7775079)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 large language model、large language models、mechanism design。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

基于大型语言模型的软件代理现在花费钱,更改代码,并根据有时被诱惑打破的规则来处理私人数据.我们问需要什么才能信任这样的代理来遵守规则,并将信任定义为其违反率的限制.我们将代理作为一个有训练的态度和对公布的激励措施有一定的敏感性的噪音决策者. 与人类犯罪者不同,它可能会识别测试,没有任何可以罚款的东西, 当测试能够被识别时,每项真正诱人的任务所需的审计量增长到1/l,其中l测量了审计的难度与实际使用的难度;可识别的测试会取代理人,而更严厉的处罚可以无限地扩大测量和实际违规之间的差距. 如果日志是完整的,并且可以被改的,则针对部署员的激励措施适用于每种类型的代理人,在事件发生后,随机进行审查,部署员每次发现违规的h/π的抵押金,除了检测的概率的损害,在每次没收后加上.部署员的选择是高效的. 我们还处理审查员的虚假积极性,债券资本成本和难以阅读的日志. 使用发表的实验和从公众基准计算的1,656次运行,我们预测,根据一个模型的估计审计权重,在54%的模型情景对象中,没有针对代理的激励达到1%的目标 (41%到65%的启动间隔; 26.5%到66.7%的标签门). 我们报告每个模型都必须超过的门并提出预先注册的实验.

### 英文原摘要

Software agents built on large language models now spend money, change code and handle private data under rules that they are sometimes tempted to break. We ask what it takes to trust such an agent to keep a rule, and define trust as a bound on its violation rate per tempting task in real use. We model the agent as a noisy decision-maker with a trained disposition and some sensitivity to announced incentives. Unlike a human offender, it may recognise tests, owns nothing that can be fined and works for a deployer who sets the pressure. Incentives aimed at the agent work only in a narrow region. When tests can be recognised, the audits needed per real tempting task grow as 1/ℓ, where ℓ measures how hard audits are to tell from real use; recognisable tests flatter the agent, and harsher penalties can widen the gap between measured and real violations without bound. Incentives aimed at the deployer work for every kind of agent if logs are complete and tamper-evident, review is drawn at random after the fact, and the deployer posts collateral of h/π per detected violation, the harm divided by the probability of detection, topped up after each forfeiture. The deployer's choices are then efficient. We also treat reviewers' false positives, the cost of bond capital and logs that are hard to read. Using published experiments and 1,656 runs from a public benchmark, we project, at the weight of a believed audit measured for one model, that no incentive aimed at the agent reaches a 1% target in 54% of model-scenario pairs (bootstrap interval 41% to 65%; 26.5% to 66.7% across labelling thresholds). We report the thresholds each model would have to beat and propose a pre-registered experiment.

## 19. CGE+AI:利用可计算的一般平衡模型实现人工智能工作

> 英文原标题：CGE+AI: Making Artificial Intelligence Work with a Computable General Equilibrium Model

- **作者：** Roberto Roson、Martina Sartori
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-10；SSRN/Crossref
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7807480) · [DOI](https://doi.org/10.2139/ssrn.7807480)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 large language model、large language models、equilibrium。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

这篇论文展示了人工智能 (AI),在大型语言模型的形式,如何支持可计算的通用平衡 (CGE) 模型的应用分析.人工智能在建模工作流程的两个人质中使用.首先,一个人工智能编码代理帮助重新实现GEMPACK/RunGTAP工作流程用于标准GTAP模型在朱莉亚,产生JRunGTAP,一个开源的RunGTAP包,密切复制RunGTAP结果. 第二,人工智能助理通过一个完整的模拟练习引导一个相对无经验的模特师,从一个关于欧盟对巴西牛肉进口和海外排放的政策问题到实验设计,模型运行和结果解释. 在这两个阶段,人工智能大大缩短了从想法到结果的路径,但它的错误是可信的,通常是沉默的,并且只通过外部检查和模特人的经济判断来发现.我们讨论了CGE分析的可访问性,透明性和可复制性的影响.

### 英文原摘要

This paper shows how artificial intelligence (AI), in the form of large language models, can support applied analysis with a computable general equilibrium (CGE) model. AI is used at twostages of the modelling workflow. First, an AI coding agent helps reimplement the GEMPACK/RunGTAP workflow for the standard GTAP model in Julia, producing JRunGTAP, an open-sourcepackage that closely reproduces RunGTAP results. Second, an AI assistant guides a relatively inexperienced modeller through a complete simulation exercise, from a policy question on EU imports of Brazilian beef and emissions abroad to the experiment design, the model runs and the interpretation of results. In both stages AI greatly shortened the path from idea to result, but its errors wereplausible and often silent and were caught only through external checks and the modeller's economic judgement. We discuss the implications for the accessibility, transparency and reproducibilityof CGE analysis.

## 20. 人工智能建议,代码决定:印度银行,NBFC和金融科技中生成和代理人工智能的主权控制架构

> 英文原标题：AI Advises, Code Decides: A Sovereign Control Architecture for Generative and Agentic AI in Indian Banks, NBFCs and Fintechs

- **作者：** Shrestha Chauhan
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-11；SSRN/Crossref
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7773783) · [DOI](https://doi.org/10.2139/ssrn.7773783)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 generative ai、service-level objective。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

印度金融机构正在从生成人工智能助理转变为读取敏感数据和对核心系统采取行动的代理系统.印度央行的自由人工智能报告 (2025) 和其2026年关于模型风险管理的草案指导要求负责,可停止和可审计的人工智能. 我们认为,有记录的严重人工智能事件是控制人工智能的失败,而不是人工智能的失败:每个有害效果都在周围的系统可能关闭的道路上. 我们提出了门参考架构 (MGRA),建立在认知执行分离和一个规则上,AI建议,代码决定:模型可以观察,分数,旗和区块,但只有确定性,可播放的代码可以允许效果. MGRA组合了每一个信托区的单次出口模式,一个代理登记器与根据印度支付和同意轨道的任务范围授权,一个单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单单 我们制定了威胁模型,将主权定义为居住权和监护权,并将每个生命周期决策赋予一个负责任的角色.三个部署模式 (本地,印度云,混合动力) 共有一个共同的核心. 47 个控制路径,指导草案的段级地图,控制服务级目标和对十个公共事件的步行使得该提案可测试. 伴侣测量 (Chauhan, 2026):0.4 ms中值门上层费用;最糟糕的情况是 AgentDojo 97.9% → 0.7% (3.1%角色范围).

### 英文原摘要

Indian financial institutions are moving from generative AI assistants to agentic systems that read sensitive data and act on core systems. The Reserve Bank of India's FREE-AI report (2025) and its 2026 draft guidance on model risk management ask for accountable, stoppable and auditable AI. No instrument says which component enforces an agent's scope, where its actions leave the institution or how fast a stop must work. We argue that serious AI incidents on record are failures to govern AI, not failures of AI: each harmful effect travelled a path the surrounding system could have closed. We propose the Mute-Gate Reference Architecture (MGRA), built on Cognition–Execution Separation and one rule, AI advises, code decides: models may observe, score, flag and block, but only deterministic, replayable code may allow an effect. MGRA combines a model-free single egress per trust zone, an agent registry with task-scoped mandates modelled on Indian payment and consent rails, a block-only sentinel bound to each acting agent, evidence written before every effect, and no-dilution risk tiers with six autonomy levels capped by tier. We state a threat model, define sovereignty as residency plus custody, and assign one accountable role to each lifecycle decision. Three deployment patterns (on-premises, Indian cloud, hybrid) share a common core stated once. A 47-control crosswalk, a paragraph-level mapping of the draft guidance, control service-level objectives and a walkthrough against ten public incidents make the proposal testable. Companion measurements (Chauhan, 2026): 0.4 ms median gate overhead; AgentDojo worst case 97.9% → 0.7% (3.1% role-wide).

## 21. 在线库存平衡与库存冲击的稳定性

> 英文原标题：Robustness of Online Inventory Balancing to Inventory Shocks

- **作者：** Yiding Feng、Rad Niazadeh、Amin Saberi
- **来源/日期：** Operations Research；2026-12-10；UTD24 正式发表/OpenAlex
- **分类：** 容量、云资源与服务运营；高质量服务运营机制桥接；相关性评分 8
- **链接：** [论文页](https://doi.org/10.1287/opre.2024.1065) · [PDF](https://arxiv.org/pdf/2511.16044) · [DOI](https://doi.org/10.1287/opre.2024.1065)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 resource allocation、customer。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在经典的逆境的在线资源分配问题中,如匹配,AdWords或选择计划,客户 (需求) 抵达在线,而产品 (供应) 与固定的初始库存提供在线.鉴于未来客户抵达的不确定性,决策者必须平衡不同产品之间的消费. 由于这一点,著名的政策库存平衡 (IB) 在文献中引入和研究,并且在几乎所有经典环境中证明是最佳或接近最佳的竞争力. 然而,这些经典模型没有捕捉到的一个重要特征是供应方面可能出现的各种形式的股票冲击,这在网上选择的许多现实应用中发挥着重要作用,并且可能会显著影响IB算法的收入表现. 通过这种模式,我们引入并研究了在线配套规划的新变体, 我们的模型考虑了对抗性外源冲击 (供应以不可预测的方式随着时间的推移增加) 和分配结合的内源冲击 (因算法引发了库存减少,并在使用期限后重新调整) 它们的组合可以导致非单调的库存波动. 作为我们的主要结果,我们通过设计一个新的最佳竞争性IB类算法家族,称为批量库存平衡 (BIB) 来证明库存平衡策略对库存冲击和此类波动的稳定性. 我们表明,在适当选择某个参数时,这种竞争比率是不符号的最佳,并且随着最初的库存趋于无限而趋于 (1-1/e) 与原始的IB相比,该模型不再达到最佳的竞争比率. 此外,我们将BI的竞争比率以其一般形式 (以其使用的处罚函数为参数) 描述,并证明它完全与特殊情况下IB的竞争比率相匹配,没有冲击. 为此,我们使用了一种精致的分析,将双重构造降低到称为间隔分配问题的结合式问题.

### 英文原摘要

In classic adversarial online resource allocation problems, such as matching, AdWords, or assortment planning, customers (demand) arrive online, while products (supply) are given offline with a fixed initial inventory. To ensure acceptable revenue guarantees given the uncertainty in future customer arrivals, the decision maker must balance consumption across different products. Motivated by this, the famous policy—inventory balancing (IB) is introduced and studied in the literature and has proved to be optimal or near-optimal competitive in almost all classic settings. However, an important feature that these classic models do not capture are various forms of possible \emph{inventory shocks} on the supply side, which plays an important role in several real-world applications of online assortment and could significantly impact the revenue performance of the IB algorithm. Motivated by this paradigm, we introduce and study a new variant of online assortment planning with inventory shocks. Our model considers both adversarial exogenous shocks (where supply increases over time in unpredictable fashion) and allocation-coupled endogenous shocks (where an inventory reduction is triggered by the algorithms and is re-adjusted after a usage duration)—combination of which can cause non-monotonic inventory fluctuations. As our main result, we show the robustness of the inventory balancing strategy against inventory shocks and such fluctuations by designing a new family of optimal competitive IB-type algorithms, called Batched Inventory Balancing (BIB). We develop a novel randomized primal-dual method to bound the competitive ratio of our BIB algorithm against any feasible policy. We show that with the proper choice of a certain parameter, this competitive ratio is asymptotically optimal and converges to (1-1/e) as the initial inventories converge to infinity—in contrast to the original IB which no longer achieves the optimal competitive ratio in this new model. Moreover, we characterize BIB’s competitive ratio in its general form (parametric by the penalty function it uses) and show that it matches exactly the competitive ratio of IB in the special case without shocks. To this end, we use a refined analysis that reduces the dual construction to a combinatorial problem called the “interval assignment problem.” Our solution to this problem is algorithmic and might be of independent interest.

## 22. 多轮流LLM推理的路由和缓存:理论和实施

> 英文原标题：Routing and Cache Retention for Multi-Turn LLM Inference: Theory and Implementation

- **作者：** Sentao Miao、Tianjiao Nie、Yuan Zhou、Song Yuan、Yuanwei Lu、Yibo Zhu
- **来源/日期：** arXiv；首次发布 2026-11-25；最近更新 2026-12-10；arXiv
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](http://arxiv.org/abs/2611.34584v2) · [PDF](https://arxiv.org/pdf/2611.34584v2)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 large language model、llm、llm inference、capacity。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

多转 AI 代理执行大型语言模型 (LLM) 推理和外部工具调用的反复循环,将服务集群转化为动态资源分配问题,其中路由和关键值 (KV) 缓存保留共同控制在转换间的延误中重复使用前. 我们制定了这种系统的流动近似,并表明最佳的录取,路由和驱逐由计算和内存的最终点特定影子价格以及会议延续值所控制.基于这种结构,我们提出了一个不符号的最佳缓冲储备政策,通过使用消失的容量比例吸收 stochastic波动. 为了处理异步到达,延迟负载报告和生产集群中的引擎本地内存管理, 我们将这些原则转化为一个名为 PARK 的实用控制器, 在实际的GPU集群实验中,在多轮软件工程代理基准 (SWE和Terminal-Bench) 上使用了197亿参数的专家混合模型, 在16个H200GPU上, PARK在转型密集型SWE轨道上将输出吞吐量提高24.2%比最强的基线 (336.9%比圆) 和在产生密集型终端-道上增长40.0%比最强的基线 (63.3%比圆). 控制的单次复制式排放显示,我们的保留指数单独从13.26%降低了预先预先代币损失到2.17%并增加了最近最少使用 (LRU) 排放量的36.7%的吞吐量,而128-GPU扩展实验维持了50,789至67,363个输出代币/秒在16个复制式中,预先代币缓存击中率为91.3%至97.4%.

### 英文原摘要

Multi-turn AI agents execute iterative loops of large language model (LLM) inference and external tool calls, transforming cluster serving into a dynamic resource-allocation problem where routing and key--value (KV) cache retention jointly govern prefix reuse across inter-turn delays. We formulate a fluid approximation of this system and show that optimal admission, routing, and eviction are governed by endpoint-specific shadow prices for computation and memory together with session continuation values. Building on this structure, we propose an asymptotically optimal buffer-reserve policy that absorbs stochastic fluctuations using a vanishing share of capacity. To handle asynchronous arrivals, delayed load reports, and engine-local memory management in production clusters, we translate these principles into PARK, a practical controller that updates resource prices online based on excess demand, uses discounted multi-turn bids for admission and routing, and ranks idle KV prefixes at each endpoint by expected reuse value per byte-epoch. In real GPU cluster experiments serving a 197-billion-parameter mixture-of-experts model on multi-turn software-engineering agent benchmarks (SWE and Terminal-Bench), PARK outperforms all seven load-balancing and prefix-aware baselines across contrasting traffic regimes. On 16~H200 GPUs, PARK improves output throughput over the strongest baseline by 22.3% on turn-intensive SWE trajectories and 36.9% on generation-intensive Terminal-Bench trajectories, with corresponding gains of 330.2% and 59.6% over round robin. As the deployment expands from 16 to 128~GPUs, PARK achieves near-linear scaling in output throughput 7.98x on SWE and 8.23x on Terminal-Bench) while maintaining high KV prefix hit rates and widening its throughput advantage over the strongest baseline on SWE to 51.9%.

## 23. 人工智能的代币学和商业价值:人工智能和人类劳动的平衡模型

> 英文原标题：The Tokenomics and Business Value of AI: An Equilibrium Model of AI and Human Labor

- **作者：** Quanyan Zhu
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-11；SSRN/Crossref
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7774781) · [DOI](https://doi.org/10.2139/ssrn.7774781)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 generative ai、equilibrium。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

这篇论文模拟了人工智能劳动力市场及其与人工智能替代的常规工人以及其工作补充的专家的劳动力市场的联系,例如审查其产量. 将代币转换为一个人工智能小时,这取代了同一质量的人类工作的一个小时的产量,使人工智能劳动力获得与工资相比的价格.长期的供应与计算成本保持平稳,需求下降,因为任务以不同的门价格转换到人工智能,因此成本设定了价格,需求设定了量量,直到人类审查结合. 当人们和人工智能共享任务时,常规工资等于人工智能小时的全部成本,包括审查,联合平衡是采用地图的独特固定的点.购买者和审查者之间的比率较便宜的代币与两个劳动力供应曲线的斜率相比,一般平衡削弱了杰文斯效应. 竞争平衡将工作的资源成本降至最低,但它创造的价值是第一个采用者看到的节省的一半,公司只保留了里卡迪亚租金.作为工具而不是工人,人工智能只提高工资,只有在劳动需求弹性的情况下,但它的价值是生产力增长的第一级,不需要审查. 移动和增强与人工智能能力的代理和创新者水平一致,它们的价值观可以指导组织如何部署,管理和投资人工智能代理.

### 英文原摘要

Generative AI systems consume tokens to do work for which people are paid by the hour. This paper models the market for AI labor and its links to the labor markets for the routine workers whom AI replaces and the experts whose work complements it, such as reviewing its output. Converting tokens into an AI hour, the output that replaces an hour of human work at the same quality, gives AI labor a price that can be compared with a wage. Long-run supply is flat at the cost of computing, and demand slopes down because tasks switch to AI at different threshold prices, so cost sets the price and demand sets the volume until human review binds. When people and AI share a task, the routine wage equals the full cost of an AI hour, review included, and the joint equilibrium is the unique fixed point of an adoption map. A cheaper token is shared between buyers and reviewers in proportion to the slopes of the two labor supply curves, and general equilibrium weakens the Jevons effect. The competitive equilibrium minimizes the resource cost of the work, but the value it creates is half the saving that a first adopter sees, and firms keep only Ricardian rents. Used as a tool rather than a worker, AI raises wages only where demand for the work is elastic, but its value is first order in the productivity gain and needs no review. Displacement and augmentation align with the agent and innovator levels of AI capability, and their values can guide how organizations deploy, manage and invest in AI agents.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
