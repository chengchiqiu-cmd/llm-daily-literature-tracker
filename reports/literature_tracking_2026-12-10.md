# 2026-12-10 LLM 服务系统每日文献简报

> 检索窗口：2026-12-09 至 2026-12-10（北京时间 / Asia/Shanghai）；本期确认 12 篇，其中直接 LLM 服务研究 12 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 公司是否会采用LLM定价代理人?算法-选择平衡,惩罚测试和有限视野游戏

> 英文原标题：Would Firms Adopt LLM Pricing Agents? Algorithm-Choice Equilibria, Punishment Tests and Finite-Horizon Play

- **作者：** Martin Bichler、Philip Hierhager、Kassian Köck、Fabian Pieroth
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 13
- **链接：** [论文页](http://arxiv.org/abs/2612.15329v1) · [PDF](https://arxiv.org/pdf/2612.15329v1)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 large language model、llm、llm pricing、pricing。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 代理商正在进入算法定价.我们研究了特定的LLM部署,每个部署都由模型,客观提示和市场历史格式定义,在重复的伯特兰双极与同质商品中,并提出三个游戏理论问题. 我们估计一个游戏中,企业在十二个定价算法,四种部署和八种调整的标准方法中选择,并计算所有纳什平衡.取代一个标准方法的双胞胎阅读周期后期历史 (GR) 只会显著提高利,如果取代的方法是基于规则的重定价. 然而,GR是对自己最好的答案,相互采用是估计游戏的独特平衡.使GR可用提高平衡价格,断标记的实现份额,从0.35-0.39升至0.88;在重新样本中,GR在每个复制中发挥在某种平衡中,而独特性保持在43%. 强制降价从相同的登记状态显示一个期相匹配的反应,只抑制降价因子至少0.9;读取同样的数据总结的代理人不响应.第三,他们解开吗? 鉴于完整的市场规则和宣布结束,经纪人首先在每次测试的视野中,在78个80个运行中,在结束前一个或两个时间内低估了断价格,从2到300,尽管向后引入规定了边际成本定价. 如果说竞争对手是相同的模型,他们一直保持断价格在最后的期内57个60次;我们表明,与断价格预期的竞争对手,

### 英文原摘要

Large language model (LLM) agents are entering algorithmic pricing. We study specific LLM deployments, each defined by a model, an objective prompt and a market-history format, in repeated Bertrand duopolies with homogeneous goods, and ask three game-theoretic questions. First, would firms choose them? We estimate a game in which firms choose among twelve pricing algorithms, four deployments and eight tuned standard methods, and compute all its Nash equilibria. Replacing a standard method by Gemini reading period-by-period histories (GR) raises profit significantly only if the replaced method is a rule-based repricer. Yet GR is a best reply to itself, and mutual adoption is the unique equilibrium of the estimated game. Making GR available raises the equilibrium price elevation, the realized share of the monopoly markup, from 0.35-0.39 to 0.88; under resampling, GR is played in some equilibrium in every replicate, while uniqueness holds in 43%. Second, do the agents punish deviations? Forced price cuts from identical logged states reveal a one-period matching response that deters a cut only for discount factors of at least 0.9; agents reading summaries of the same data do not respond. Third, do they unravel? Given full market rules and an announced end, agents first undercut the monopoly price one or two periods before the end in 78 of 80 runs, at every tested horizon from 2 to 300, although backward induction prescribes marginal-cost pricing. Told that the rival is the same model, they hold the monopoly price through the last period in 57 of 60 runs; we show that, against a rival expected at the monopoly price, this is a best reply only under beliefs in which the rival's price depends on one's own, such as near-certain mirroring.

## 2. 让每一个代理程序都快速使用程序知情的KV重复使用

> 英文原标题：Tandem: Keeping Every Agent Program Fast with Program-Aware KV Reuse

- **作者：** Karthik Namboori、Agrim Bari、Dhruv Deshmukh、Anjaly Parayil、Ankur Mallick、Sam Jacobs、Spyros Mastorakis、Renee St. Amant 等
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 12
- **链接：** [论文页](http://arxiv.org/abs/2612.14344v1) · [PDF](https://arxiv.org/pdf/2612.14344v1)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、large language models、llm、priority。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

基于大型语言模型 (LLM) 构建的代理人通过连接的LLM请求和工具调用完成任务,我们称之为程序.由于用户等待整个程序,服务提供商寻求保持程序完成时间低,同时通过服务类,如高级和标准,提供不同的延迟目标. 然而,在高同步状态下,越来越多的程序环境竞争GPU内存,独立的路由,安排和缓存决策可以反复延迟一些程序,即使在总的关键值 (KV) 缓存重复使用高.我们介绍了Tandem,一个代理服务系统,协调这些决策以缩短最大的程序完成时间,同时支持分化服务. 它的路由器和实例安排器共享了一个基于未缓存的提示长度按服务类权重的订单规则.这个规则允许路由器在放置程序时预测安排决策,同时在没有严格优先级的情况下优先考虑Premium请求. 为了限制内存纠纷并保存可重复使用的KV在实例中,Tandem控制了程序录取,并使用程序状态来管理共享的CPU KV库. 在两个编码代理轨迹和两个LLM中,在高负载下,Tandem将最大的程序完成时间和最古老的未完成程序的年龄分别减少1.8-4.9和1.7-7.7的因素,同时完成比每个指标最佳基线的3-65%多的程序.

### 英文原摘要

Agents built on large language models (LLMs) complete tasks through sequences of LLM requests interleaved with tool calls, which we call programs. Since users wait for entire programs, service providers seek to keep program completion times low while offering differentiated service through service classes, such as Premium and Standard, with different latency objectives. However, at high concurrency, growing program contexts compete for GPU memory, and independent routing, scheduling, and caching decisions can repeatedly delay some programs, even when overall key-value (KV) cache reuse is high. We present Tandem, an agent-serving system that coordinates these decisions to reduce maximum program completion time while supporting differentiated service. Its router and instance schedulers share an ordering rule based on uncached prompt length divided by service-class weight. This rule lets the router anticipate scheduling decisions when placing programs while giving Premium requests precedence without strict priority. To limit memory contention and preserve reusable KV across instances, Tandem controls program admission and uses program state to manage a shared write-back CPU KV pool. Across two coding-agent traces and two LLMs, at high load, Tandem reduces maximum program completion time and the age of the oldest unfinished program by factors of 1.8-4.9 and 1.7-7.7, respectively, while completing 3-65% more programs than the best baseline for each metric.

## 3. 合作共进的公平性:所有权,秩序和分享

> 英文原标题：Fairness in Cooperative Coevolution: Ownership, Order, and Share

- **作者：** Shengchang Li、Hao Dai、Peilan Xu
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 11
- **链接：** [论文页](http://arxiv.org/abs/2612.15159v1) · [PDF](https://arxiv.org/pdf/2612.15159v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、scheduling、optimization。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

许多复杂的优化问题分解成相结合的子问题,合作共进 (CC) 通过分解和资源配置利用这种结构.基于贡献的CC有利于具有高近期收益的子问题,尽管最近的收益可能低估了可以消失之前的延迟价值. 在CC中,我们使用公平作为一个三个维度的机会保护原则:所有权,秩序和分享. 在一个构建的伪布尔家族中,在单位单位的区域搜索中进行中性接受,我们表明,一个关键共享变量的自主所有权创造了一个独立于规划器的锁定风险; 贡献贪的规划需要$2^{Ω(n^{2/5})$的评估,而一个最低服务规划器在$Θ(n\ln n)$的评估中,使用一种不符号的消失的受保护股票的可能性很高,达到最佳水平. 控制实验与预测机制相匹配.在186个公共最大权重独立设置实例中,一个意识到订单的投资组合规划师提高了平均目标1.14%与全预算贡献贪.一个基于大语言模型 (LLM) 的多代理系统的案例研究进一步表明,最低服务保护改善了近期收益分配的持久性表现.

### 英文原摘要

Many complex optimization problems decompose into coupled subproblems, and cooperative coevolution (CC) exploits this structure through decomposition and resource allocation. Contribution-based CC favors subproblems with high recent gains, although recent gain may underestimate delayed value that can disappear before it becomes observable. We use fairness in CC as an opportunity-protection principle with three dimensions: ownership, order, and share. On a constructed pseudo-Boolean family under blockwise single-bit local search with neutral acceptance, we show that self-ownership of a critical shared variable creates a scheduler-independent lock-in risk; topological victim-first sequencing protects acyclic cross-ownership under the stated defense and completion conditions; and, for the standard last-batch estimator and the broader score-dominance class analyzed, contribution-greedy scheduling requires $2^{Ω(n^{2/5})}$ evaluations, whereas a minimum-service scheduler reaches the optimum in $Θ(n\ln n)$ evaluations with high probability using an asymptotically vanishing protected share. Controlled experiments match the predicted mechanisms. On 186 public maximum-weight independent set instances, an order-aware portfolio scheduler improves the median objective by 1.14% over full-budget contribution-greedy. A case study on a large language model (LLM)-based multi-agent system further shows that minimum-service protection improves held-out performance over recent-gain allocation.

## 4. MosaicKV:使用动态二维KV缓存压缩的长文本LLM服务

> 英文原标题：MosaicKV: Serving Long-Context LLMs with Dynamic Two-D KV Cache Compression

- **作者：** Sheng Qiang、Ruiwei Chen、Yinpeng Wu、Jinyu Gu、Zhichao Hua、Yubin Xia、Binyu Zang、Haibo Chen
- **来源/日期：** arXiv；首次发布 2026-07-01；最近更新 2026-12-09；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](http://arxiv.org/abs/2607.00760v2) · [PDF](https://arxiv.org/pdf/2607.00760v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、kv cache、throughput。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 的长文本推理保持了日益增长的关键值 (KV) 缓存,限制了请求同步性,GPU居民文本长度和解码性能.现有的作品引入了KV缓存稀缺性,以选择在序列或频道维度上进行注意计算的重要元素. 一个维度运行限制了可实现的内存储量,因为语境窗户继续扩大.然而,无知地结合两个维度,导致了显著的准确性损失.本文介绍了MosaicKV,一个系统,以动态的二维 (维度) KV缓存稀缺性加速极长语境服务. 它将每向量道选择与查询依赖的代币选择结合起来,以利用两维度的稀疏性,同时将稀疏性策略调整到单个KV缓存段,以保持高稀疏性水平的准确性. 包装稀疏的注意力直接计算在稀疏的KV缓存上,而异质双压缩缓冲器将增量战略生成和异步的KV重新压缩放到CPU上.在多个LLM和部署设置中,MosaicKV只损失2.3%的平均精度. 对于云端服务,MosaicKV实现高达7.8倍的吞吐量比vLLM;对于设备端服务,它支持比Quest长达3倍的语境.

### 英文原摘要

Long-context inference with large language models (LLMs) maintains a growing key-value (KV) cache that limits request concurrency, GPU-resident context length, and decode performance. Existing works introduce KV cache sparsity to select important elements for attention computation along either the sequence or channel dimension. Operating along a single dimension limits achievable memory savings as context windows continue to scale. Naïvely combining both dimensions, however, causes significant accuracy loss. This paper introduces MosaicKV, a system that accelerates extremely long-context serving with dynamic two-D (dimensional) KV cache sparsity. It combines per-vector channel selection with query-dependent token selection to exploit sparsity along both dimensions, while adapting sparsity strategies to individual KV cache segments to preserve accuracy at high sparsity levels. Packed sparse attention computes directly on the sparse KV cache, while heterogeneous double compression buffering offloads incremental strategy generation and asynchronous KV recompression to the CPU. Across multiple LLMs and deployment settings, MosaicKV incurs only 2.3% average accuracy loss. Forcloud-side serving, MosaicKV achieves up to 7.8x higher throughput than vLLM; for device-side serving, it supports 3x longer contexts than Quest.

## 5. 两个鸟,一个通行:统一的预填和解码路由用于PD-分类的LLM服务

> 英文原标题：Two Birds, One Pass: Unified Prefill and Decode Routing for PD-Disaggregated LLM Serving

- **作者：** Tiancheng Zhang、Yunfeng Zhao、Cheng Zhang、Xiaofei Wang
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](http://arxiv.org/abs/2612.14893v1) · [PDF](https://arxiv.org/pdf/2612.14893v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm serving、scheduling。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

分布式大型语言模型 (LLM) 服务越来越多地采用预填-解码 (PD) 分类,预填和解码阶段在单独的实例上提供. 然而,高效的路由仍然是挑战性的:预填路由必须平衡KV缓存重复使用和负载分布,而解码路由必须在有限的内存容量下处理不可预测的生成需求. 我们介绍了Prism,这是一个统一的路由框架,用于PD分类的LLM服务,该系统从单个轻量级的预填前传输中提取两个互补路由信号.该传输中提取预填路由的语义表示,并预测解码安排的输出长度. 普里斯姆引入了一个语义意识的预填路由器,它保持了紧的实例表示,共同优化缓存亲密度和负载平衡.它进一步开发了一个长度意识的解码路由器,该路由器利用预测的生成需求来对异质解码器实例进行存储意识的请求配置,减轻解码拥堵. 我们通过两个LLM,两个工作负载和三个路由基线来评估Prism.与预写意识的基线相比,Prism显著降低了路由费用,同时保持了有效的KV缓存重复使用.在高负载服务场景下,Prism将E2E P99延迟降低到95.7%与现有路由方法相比.

### 英文原摘要

Distributed large language model (LLM) serving increasingly adopts prefill--decode (PD) disaggregation, where prefill and decode phases are provisioned on separate instances. However, efficient routing remains challenging: prefill routing must balance KV-cache reuse and load distribution, while decode routing must handle unpredictable generation demands under limited memory capacity. We present Prism, a unified routing framework for PD-disaggregated LLM serving that derives two complementary routing signals from a single lightweight prefill-only forward pass. The pass extracts semantic representations for prefill routing and predicts output lengths for decode scheduling. Prism introduces a semantic-aware prefill router that maintains compact instance representations to jointly optimize cache affinity and load balance. It further develops a length-aware decode router that leverages predicted generation demands for memory-aware request placement across heterogeneous decoder instances, mitigating decode congestion. We evaluate Prism with two LLMs, two workloads, and three routing baselines. Compared with prefix-aware baselines, Prism significantly reduces routing overhead while maintaining effective KV-cache reuse. Under high-load serving scenarios, Prism reduces E2E P99 latency by up to 95.7% compared with existing routing approaches.

## 6. 模特:对混合并行基础模型培训的时间表通信-计算重叠

> 英文原标题：DModel: Scheduling Communication-Computation Overlap for Hybrid-Parallel Foundation Model Training

- **作者：** Zhixin Wang、Junwei Chen、Lantian Zhang、Hanning Wang、Zhaocheng Li、Yaling Liang、Shun Ye、Ruihang Zhang 等
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.15224v1) · [PDF](https://arxiv.org/pdf/2612.15224v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 foundation model、scheduling、throughput。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

现代的基础模型结合了专家混合 (MoE) 层,多种注意力机制,多模式编码器和数百万代币的文本.训练它们需要快速的架构代和高集群吞吐量.暴露的通信摊位计算,而重叠的集体可以对抗流媒体多处理器 (SM) 的计算. 我们介绍了DModel,这是一个分布式培训框架, 它结合了FSDP2与预设的SM-free全集和低SM多缓冲减少散射器在统一的内存池上,管道和大核专家平行,依赖意识的异步背景平行,以及对争端意识的卸载与选择性激活检查点. 在Nex N3-266B上,DModel实现了97.7%的低规模效率和94.8%的高规模效率,从256到1024GPU. 在256个GPU上,DModel提供了TorchTitan的2.13到2.14倍的吞吐量,以及Nex N3-266B上的Megatron-LM的2.58到2.64倍.在稳定状态下,它维持了94.2%的计算流利用率,只有0.79%的暴露通信. DModel已经支持Nex N3-30B和Nex N3-266B的预训练以及Nex N2.6的后训练.

### 英文原摘要

Modern foundation models combine mixture-of-experts (MoE) layers, diverse attention mechanisms, multimodal encoders, and million-token contexts. Training them requires fast architectural iteration and high cluster throughput. Exposed communication stalls computation, while overlapped collectives can contend with computation for streaming multiprocessors (SMs). We present DModel, a distributed training framework that jointly schedules communication and memory transfers across data, expert, and context parallelism. It combines FSDP2 with prefetched SM-free all-gather and low-SM multi-buffered reduce-scatter over a unified memory pool, pipelined and megakernel expert parallelism, dependency-aware asynchronous context parallelism, and contention-aware offloading with selective activation checkpointing. DModel configures parallelism layouts externally and routes custom kernels through a configurable dispatcher, keeping model definitions independent of backend optimizations. On Nex N3-266B, DModel achieves 97.7% weak scaling efficiency and 94.8% strong scaling efficiency from 256 to 1,024 GPUs. It scales models up to 744B parameters to 1M-token sequences on 256 GPUs while retaining 74.9% to 85.6% of their 8K throughput. On 256 to 1,024 GPUs, DModel delivers 2.13 to 2.14 times the throughput of TorchTitan and 2.58 to 2.64 times that of Megatron-LM on Nex N3-266B. In steady-state traces, it sustains 94.2% compute-stream utilization with only 0.79% exposed communication. DModel has powered the pretraining of Nex N3-30B and Nex N3-266B and the post-training of Nex N2.6.

## 7. 通过大型语言模型进行实时通信的基于规则的带宽估计

> 英文原标题：NetGenie: Revisit Rule-based Bandwidth Estimation for Real-time Communications via Large Language Models

- **作者：** Minghao Xiao、Wenxue Cheng、Ka Ho Mai、Zhixiong Niu、Rui Gao、Ran Shu、Peng Cheng、Yongqiang Xiong
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.15033v1) · [PDF](https://arxiv.org/pdf/2612.15033v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、congestion control。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

生产实时通信 (RTC) 系统以规则为基础的带宽估计 (BWE) 为其可解释性,但适应这些控制器到不断变化的工作负载和网络需要持续的专家努力.自动化这个过程需要诊断来自噪音执行反的设计弱点和精炼控制器而不会破坏有效的行为. 在本文中,我们介绍了NetGenie,该框架使用大语言模型 (LLM) 来自动化BWE诊断和精炼.LLM检查执行反和现有设计,修改代表网络条件和规则的状态,选择目标位率.单一的规则可能无法充分利用可用的状态. 因此,NetGenie 在嵌套循环中演化了状态和规则:它探索了固定状态的多个规则设计,然后使用它们的执行记录来完善状态. 对于规则进化,LLM使用每项规则统计和执行样本来确定规则在哪里运行良好,哪里失败.它使用突变来解决规则弱点和交叉来结合补充规则,解决重叠条件和协调优先事项.我们通过使用600个测试轨迹驱动的模拟网络来评估生成的控制器. 三种评估的NetGenie控制器实现了0.43-0.50的体验质量 (QoE) 评分,而谷歌拥堵控制 (GCC) 的评分为0.27和Codex生成的最佳控制器的评分为0.20.

### 英文原摘要

Production real-time communication (RTC) systems favor rule-based bandwidth estimation (BWE) for its interpretability, but adapting these controllers to evolving workloads and networks requires sustained expert effort. Automating this process requires diagnosing design weaknesses from noisy execution feedback and refining controllers without disrupting effective behavior. In this paper, we present NetGenie, a framework that uses large language models (LLMs) to automate BWE diagnosis and refinement. The LLM examines execution feedback and existing designs to revise states that represent network conditions and rules that select the target bitrate. A single rule set may fail to make good use of the available states. NetGenie therefore evolves states and rules in nested loops: it explores multiple rule designs with the states held fixed, then uses their execution records to refine the states. Correlations with network ground truth and transmission performance from the evaluator guide these state revisions. For rule evolution, the LLM uses per-rule statistics and execution samples to identify where rules work well and where they fail. It uses mutation to address rule weaknesses and crossover to combine complementary rules, resolving overlapping conditions and coordinating priorities. We evaluate the generated controllers using real WebRTC calls over emulated networks driven by 600 test traces. The three evaluated NetGenie controllers achieve median quality-of-experience (QoE) scores of 0.43-0.50, compared with 0.27 for Google Congestion Control (GCC) and 0.20 for the best controller generated by Codex. They also achieve higher median video bitrate and lower median frame delay and video freeze ratio than GCC.

## 8. 滚动KV缓存,以有效地传输时间系列基础模型

> 英文原标题：Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models

- **作者：** Xiaojian Zhang、Shaoxu Song、Jianmin Wang
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.14237v1) · [PDF](https://arxiv.org/pdf/2612.14237v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 foundation model、kv cache、latency、workload。从摘要看，作者使用数据开展实证分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

时间系列基础模型提供准确的零射击预测,但流线推理是昂贵的,因为每次到来都会通过一个补丁滑动输入,而传统推理则重新编码整个窗口.仅添加语言模型的KV缓存是不可用的,因为一个幻灯片还会驱逐最古老的补丁,并使幸存的状态停滞. 我们引入了一个滚动的KV缓存,它将跨窗口重复使用视为有限的延迟. 每层KV状态都存在于环保缓冲中;每一次快速更新都会驱逐一个插槽,保留幸存者,只编码新补丁,而每次$R$请求的完整更新都会重置错误. 我们识别了两个错误来源,即存活的补丁和新补丁读取的陈旧KV状态的变化背景,并推出了一个有条件的有限重复使用限制,将缓存错误预算映射到重复使用时代.在TimesFM-3.0上,滚动重复使用与5.2美元\times$ - $6.6倍$较低延迟的完全重计算精度相匹配;花费固定延迟预算在四倍更多的历史减少预测错误 $17\%$. 在九个检查点和七个数据集中,固定期运营点产生$1.4\times$--$5.2\times$的加速度,平均错误变化低于$6\%$,并且低于$1\%$为四个检查点.每系列的文本和更新选择达到$1.3\times$--$7.4\times$的加速度在$2\%$的错误预算内,证明更新政策必须按工作负载进行校准.

### 英文原摘要

Time-series foundation models provide accurate zero-shot forecasts, but streaming inference is expensive because each arrival slides the input by one patch while conventional inference re-encodes the entire window. Append-only language-model KV caching is inapplicable because a slide also evicts the oldest patch and leaves the surviving states stale. We introduce a rolling KV cache that treats cross-window reuse as bounded staleness. Per-layer KV states reside in a ring buffer; each fast update evicts one slot, retains the survivors, and encodes only the new patch, while a full refresh every $R$ requests resets the error. We identify two error sources, the changed context of surviving patches and stale KV states read by the new patch, and derive a conditional finite-reuse bound that maps a cache-error budget to a reuse age. On TimesFM-3.0, rolling reuse matches full-recompute accuracy with $5.2\times$--$6.6\times$ lower latency; spending a fixed latency budget on four times more history reduces forecast error by $17\%$. Across nine checkpoints and seven datasets, fixed-period operating points yield $1.4\times$--$5.2\times$ speedups with median error changes below $6\%$, and below $1\%$ for four checkpoints. Per-series context and refresh selection reaches $1.3\times$--$7.4\times$ speedup within a $2\%$ error budget, demonstrating that refresh policies must be calibrated per workload.

## 9. 赛托:将SOP转化为单职工工作顺序

> 英文原标题：SATO: A Scheduling Harness for Turning SOPs into Single-Worker Work Orders

- **作者：** Yanfei Zhang、Tong Zhu、Changhui Lv、Zehua Lu、Jiaqi Shen、Yuming Lu、Ze-Hua Guo
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.14434v1) · [PDF](https://arxiv.org/pdf/2612.14434v1)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 large language model、large language models、tariff、workload。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

标准操作程序 (SOP) 描述了个别的过程,但在批量之间分配工作需要决定一个工人在何时可以更换任务,以及每个批量在哪里可以安全停顿. 在这项工作中,我们通过AI To Orders (SATO) 开发了SOP,这是一个用于一般用途的大型语言模型的规划工具,用于分配一个工人在批量之间设置阶段. 从经过审查的SOP节点和请求的批量数量,带标识出保存可行的延续的转换选项,然后将模型选择转化为批量特定的工作命令.使用固态发酵设置作为一个例子,我们计划了11批次,包括241个节点实例和37小时40分钟的实践工作. 在8个小时的轮班限制下,批准的夜间休息将时间表从6个轮班降至5个.在周末之前完成也缩短了安装电力分配的窗口,重新分配在使用时间范围内相同的连续负载,并在四个城市关税场景中降低了39.0-39.8%的电力成本. 我们将其呈现为需求侧使用时间分配,而不是测量节能:这个百分比是独立于假设的负载组合和安装负载下降的价格,而不是该负载是否减少. 随着9小时的班级限制,DeepSeek在标准和推理模式中和Qwen分别分开了相同的工作负载在五个班级中. 发布的带将每个记录的时间表和其Gantt图表从审查的节点注册表和五个模型选项中进行离线复制.

### 英文原摘要

Standard operating procedures (SOPs) describe individual processes, but assigning work across batches requires decisions about when a worker can switch tasks and where each batch can safely pause. In this work, we developed SOPs through AI To Orders (SATO), a scheduling harness for general-purpose large language models that assigns one worker's setup phase across batches. From reviewed SOP nodes and requested batch counts, the harness identifies shift options that preserve a feasible continuation, then translates model selections into batch-specific work orders. Using solid-state fermentation setup as an example, we scheduled eleven batches comprising 241 node instances and 37 h 40 min of hands-on labor. Under an eight-hour shift limit, an approved overnight pause reduced the schedule from six shifts to five. Finishing before the weekend also shortened the window over which setup electricity is attributed, re-distributing the same continuous load across time-of-use bands and lowering attributed electricity cost by 39.0-39.8% across four city tariff scenarios. We present this as a demand-side time-of-use allocation rather than a measured energy saving: the percentage is independent of the assumed load composition and prices where the setup's load falls, not whether that load is reduced. With a nine-hour shift limit, DeepSeek in standard and reasoning modes and Qwen each allocated the same workload across five shifts. The published harness reproduces each recorded schedule and its Gantt chart offline from the reviewed node registry and five model selections.

## 10. 多模式LLM对前就业认知能力测试的威胁:模型的欺骗可行性,答案到达时间和理性追踪访问

> 英文原标题：The Multimodal LLM Threat to Pre-employment Cognitive Ability Testing: Cheating Viability by Model, Answer Arrival Time, and Reasoning-trace Access

- **作者：** Justin R. Feeney、Chet Robie、Matt I. Brown、Kristin Delgado、Baila Glogauer、Michael A. Grossenbacher、Kimberly Silva
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-09；SSRN/Crossref
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7763998) · [DOI](https://doi.org/10.2139/ssrn.7763998)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、large language models、llm、deadline。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在16项国际认知能力资源样本测试中,我们评估了GPT-5.5和Gemini 3.5 Flash (100次复制) 并与4574名受访者进行了比较. 两种模型在字母数序列和口头推理上获得了100.0%的成绩,在矩阵推理 (88.8%和76.8%),而三维旋转仍然很弱 (4.2%和19.8%),这是一种对比性,以按项目进行. 5-120秒的最后期限,在这些未定时运行之后应用,显示了答案的到来时间,而不是时间限制会导致什么. 每个截止日期内回答的16个问题中的比例从41.0% (GPT-5.5) 和47.1% (Gemini) 在5秒升至72.1%和73.1%在120秒.阅读保存的推理痕迹未完成的答案增加了很少的预期价值,并且对视觉项目没有一致的优势. 一个基于MLLM的答案训练的分类器在人类中检测到另一个MLLM的答案 (AUC = .97和 .89),主要是因为模型的总数在狭窄的范围内下降;在相同的总数时,其AUC为 .87和 .70,主要反映了模型的子尺度配置. 后期模拟使用了每个人的无助答案,申请人无法获得的信息,以选择模型答案的四个最受益的项目;分数增加了8.6个百分点,但检测很弱 (AUC = .65). 在这些16个公共项目中,两个测试的MLLM对基于文本的问题构成了决定性的威胁,对矩阵推理问题构成了真正的威胁,并且对三维旋转问题构成了有限的威胁.组织应共同评估威,评估设计和检测.

### 英文原摘要

Multimodal large language models (MLLMs) can help applicants cheat on unproctored tests and may threaten visual items once thought safe. We evaluated GPT-5.5 and Gemini 3.5 Flash (100 replications each) on the 16item International Cognitive Ability Resource Sample Test and compared them with 4574 human respondents. Both models scored 100.0% on Letter-Number Series and Verbal Reasoning and performed strongly on Matrix Reasoning (88.8% and 76.8%), whereas Three-Dimensional Rotation remained weak (4.2% and 19.8%), a contrast that held item by item. Deadlines of 5-120 s, applied after the fact to these untimed runs, showed when answers arrived rather than what a time limit would cause. The share of all 16 items answered correctly by each deadline rose from 41.0% (GPT-5.5) and 47.1% (Gemini) at 5 s to 72.1% and 73.1% at 120 s. Reading saved reasoning traces of unfinished answers added little expected value and no consistent advantage on visual items. A classifier trained on one MLLM's answers detected the other MLLM's answers among human ones (AUCs = .97 and .89), largely because the models' totals fell in a narrow band; at equal totals, its AUCs were .87 and .70, mainly reflecting the models' subscale profile. A retrospective simulation used each person's unassisted answers, information an applicant would not have, to choose the four highest-benefit items for model answers; scores rose by 8.6 percentage points, yet detection was weak (AUC = .65). On these 16 public items, the two tested MLLMs posed a decisive threat to text-based questions, a real threat to matrix reasoning questions, and only a limited threat to three-dimensional rotation questions. Organizations should evaluate deterrence, assessment design, and detection together.

## 11. 不值得努力:创造性人工智能和努力在合作工作中的空白

> 英文原标题：Not Worth the Effort: Generative AI and Effort Opacity in Collaborative Work

- **作者：** Sahiba Chopra
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-10；SSRN/Crossref
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7772439) · [DOI](https://doi.org/10.2139/ssrn.7772439)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 generative ai、priority。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

创造性人工智能帮助个人产生更多,有时更好的工作,但意识到这些贡献的价值往往取决于其他人在审查和开发中投入的努力.由于创造者的努力很少可以观察到,审查人员在决定回报审查努力之前从工作中推断它. 我认为人工智能通过使工作中的努力的痕迹变得不那么有信息性来创造努力的不透明性,导致评论员通过审查回应不那么多.离开关于人工智能辅助的工作是否被评判有利的问题,这篇论文询问人工智能辅助的工作是否可以吸引需要开发的审查努力. 我发现,人工智能辅助的工作得到了25%的更少的详细反,即使检查了代码质量后,也会被拒绝30个百分点. 一项与软件开发人员进行的预注册研究测试了努力的不透明性机制. 通过保持底层代码常数,我改变了人工智能的披露和贡献者努力的可见证据.使大量的创作者努力可读性增加了审查优先级,即使人工智能协助被披露.被认为的贡献者努力是唯一有统计意义上的间接影响的衡量中介. 这些发现表明,通过更努力地从工作本身中推断,技术可以减少开发和集成有价值的工作所需的相互审查.

### 英文原摘要

Generative AI helps individuals produce more, and sometimes better, work, yet realizing the value of those contributions often depends on the effort others invest in reviewing and developing them. Because creator effort is rarely observable, reviewers infer it from the work before deciding how much review effort to reciprocate. I argue that AI creates effort opacity by making the traces of effort in work less informative, leading reviewers to reciprocate less through review. Departing from questions about whether AI-assisted work is judged favorably, this paper asks whether AI-assisted work can attract the review effort it needs to be developed. Using a custom AI classifier on code from top GitHub projects with over 1 million stars and 2 million downstream dependencies, I find that AI-assisted work receives 25% less detailed feedback and is 30 percentage points more likely to be rejected, even after controlling for code quality. A pre-registered study with software developers tests the effort opacity mechanism. Holding the underlying code constant, I vary AI disclosure and visible evidence of contributor effort. Making substantial creator effort legible increases review priority even when AI assistance is disclosed. Perceived contributor effort is the only measured mediator with a statistically significant indirect effect. These findings show that by making effort harder to infer from the work itself, technology can reduce the reciprocal review needed to develop and integrate valuable work.

## 12. FR-FP4:为LLM设计一个抗错的FP4定量化

> 英文原标题：FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs

- **作者：** Swastik Bhattacharya、Dipali Jain、Amisha Srivastava、Shamik Kundu、Sanjay Das、Samit Shahnawaz Miftah、Arnab Raha、Kanad Basu
- **来源/日期：** arXiv；2026-12-09；arXiv
- **分类：** 数据中心能源、碳与跨时段转移；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](http://arxiv.org/abs/2612.15379v1) · [PDF](https://arxiv.org/pdf/2612.15379v1)

### 一两句话看懂

这篇论文关注“数据中心能源、碳与跨时段转移”，重点涉及 large language model、large language models、energy consumption。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 在安全关键应用中迅速部署,对存储效率,能源消耗和可靠性提出了严格的要求.低精度量化,特别是4位浮点 (FP4) 格式,已成为降低存储和计算成本的有效方法,同时保持高模型精度. 然而,FP4量化LLM的故障弹性仍然未被研究到很大程度上.现有的缓解技术,如错误纠正代码 (ECC),会造成大量的存储和能源总费,从而减少了FP4量化的好处.在这项工作中,我们在使用不同的FP4量化方案对量化模型进行系统性的点翻错误注射实验,以描述其故障敏感性. 根据这些发现,我们提出了FR-FP4,一种耐故障FP4量化格式,以平衡模型准确性,数值忠实性和故障弹性.我们的结果表明,FR-FP4有效缓解硬件故障的影响,而不会损害低精度量化的效率. 在影响3%的尺寸值的故障下,使用FR-FP4的量化模型达到高达1.39\times$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

### 英文原摘要

The rapid deployment of Large Language Models (LLMs) in safety-critical applications places stringent demands on memory efficiency, energy consumption, and reliability. Low-precision quantization, particularly 4-bit floating-point (FP4) formats, has emerged as an effective approach for reducing memory and computational costs while maintaining high model accuracy. However, the fault resilience of FP4-quantized LLMs remains largely unexplored. Existing mitigation techniques, such as Error-Correcting Codes (ECCs), incur substantial storage and energy overheads that diminish the benefits of FP4 quantization. In this work, we perform systematic bit-flip fault injection experiments on models quantized using different FP4 quantization schemes to characterize their fault sensitivity. Guided by these findings, we propose FR-FP4, a fault-tolerant FP4 quantization format that balances model accuracy, numerical fidelity, and fault resilience. Our results demonstrate that FR-FP4 effectively mitigates the impact of hardware faults without compromising the efficiency gains of low-precision quantization. Under faults affecting 3% of scale values, models quantized using FR-FP4 achieve up to a $1.39\times$ lower $R_{ppl}$ than models quantized using FP4 with only E4M3 scales on LLaMA-3.1-8B. When faults affect 3% of the weights, FR-FP4 achieves a $3.96\times$ lower $R_{ppl}$ than NVFP4 on LLaMA-3.1-8B.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
