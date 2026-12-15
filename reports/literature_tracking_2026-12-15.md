# 2026-12-15 LLM 服务系统每日文献简报

> 检索窗口：2026-12-14 至 2026-12-15（北京时间 / Asia/Shanghai）；本期确认 13 篇，其中直接 LLM 服务研究 11 篇、机制桥接 2 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 在部署前计划:在LLM服务中模拟KV-Cache管理

> 英文原标题：Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving

- **作者：** Sheng Xiang、Zihe Wei、Longbin Lai、Dawei Cheng、Zhengping Qian、Ying Zhang
- **来源/日期：** arXiv；2026-12-14；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 19
- **链接：** [论文页](http://arxiv.org/abs/2612.22271v1) · [PDF](https://arxiv.org/pdf/2612.22271v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm serving、scheduling。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 服务部署联合涉及安排,并行性,KV缓存管理和投机,具有对工作负载,硬件和HBMKV泄漏敏感的最佳设置. 经验调整需要长期的专用集群预订,而现有的模拟器则遭受基本的计算模型不匹配:操作员级的方法总结了孤立的操作员延迟,尽管生产引擎将内核融入CUDA图表发射中,粗粒的服务模拟器忽略了跨层次的KV数据流动. 我们介绍了TierSim,一个KV缓存原生执行模拟器,它将缓存状态视为核心执行状态,而不是纯粹的带宽术语. TierSim 模型单个缓存区块作为一流对记录的CUDA图表时间线进行排列的对象,通过版本手柄跟踪区块,与标准化的原始物质进行区块迁移,通过需要的区块的超边障碍同步计算阶段,并保持一个地址稳定性不变区分区块迁移时无效捕获的图表 ver 当虚拟内存脱节的运行时间保留图表的有效性时. 预填和解码时间来源于融合内核发射的痕迹,确保模拟和测量步骤延迟之间的形状水平匹配.TierSim集成连续批量,专家平行性,分析管道规划,KV传输的预填-解码分类,HBM,DRAM和SSD上的多层缓存,并在一个统一的模拟循环中进行投机解码. 在安珀和霍珀GPU上进行评估,TierSim与以前的模拟器相比提供了更高的请求延迟预测精度.此外,TierSim恢复了完全最佳的服务配置,搜索成本大幅降低.我们计划在发布后发布模拟器,实验脚本和个人资料数据.

### 英文原摘要

Large language model (LLM) serving deployments jointly involve scheduling, parallelism, KV cache management, and speculation, with optimal settings sensitive to workload, hardware, and HBM KV spilling. Empirical tuning demands long-term dedicated cluster reservations, while existing simulators suffer from fundamental computation-model mismatches: operator-level methods sum isolated operator latencies even though production engines fuse kernels into CUDA graph launches, and coarse-grained serving simulators neglect cross-tier KV data movement. We introduce TierSim, a KV-cache-native execution simulator that treats cache state as core execution state instead of a naive bandwidth term. TierSim models individual cache blocks as first-class objects aligned to recorded CUDA graph timelines, tracks blocks via versioned handles, orchestrates block migration across contended memory tiers with standardized primitives, synchronizes compute stages through hyperedge barriers over required blocks, and maintains an address-stability invariant distinguishing when block relocation invalidates captured graphs versus when a virtual-memory-decoupled runtime preserves graph validity. Prefill and decode timings are sourced from traces of fused kernel launches, guaranteeing shape-level matching between simulated and measured step latency. TierSim integrates continuous batching, expert parallelism, analytical pipeline scheduling, prefill-decode disaggregation with KV transfer, multi-tier caching over HBM, DRAM, and SSD, and speculative decoding inside one unified simulation loop. Evaluated on Ampere and Hopper GPUs, TierSim delivers superior request latency prediction accuracy relative to prior simulators. Further, TierSim recovers the exhaustively optimal serving configuration with vastly lower search cost. We plan to release the simulator, experiment scripts, and profiling data after publication.

## 2. ConServe:脱式预填解码功率管理作为高吞吐量LLM服务的负载适应性管弦仪

> 英文原标题：ConServe: Decoupled Prefill-Decode Power Management as Load-Adaptive Orchestrator for High Throughput LLM Serving

- **作者：** Zhuopeng Wang、Minxian Xu、Yan Wang、Zhengkun Liu
- **来源/日期：** arXiv；2026-12-14；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 17
- **链接：** [论文页](http://arxiv.org/abs/2612.21567v1) · [PDF](https://arxiv.org/pdf/2612.21567v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm serving、queueing。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

预填-解码 (PD) 分类已成为大型语言模型 (LLM) 服务的主导架构,将计算式预填和内存式解码阶段分开为专门的GPU实例.然而,我们的配置文件揭示了一个被忽视的效率低下:解码实例在执行大部分时间内仍然停滞在内存带宽上,但继续吸引接近峰值的功率. 由于解码是基于内存的,因此提高功率或频率会带来微不足道的延迟改善.我们介绍了ConServe,一个跨实例功率调整框架,在高负载下恢复了浪费的能量,同时保留了服务水平目标 (SLOs). ConServe将预填实例保持高峰功率,低时间到第一代标记,同时根据飞行中的请求的组成,动态调整解码实例的功率. 它采用符合规范的预测来产生无分布式解码长度间隔,可证明绑定SLO违规率,在飞行中批量主要由长时间请求组成时使用模型预测控制来设定功率限制,并采用宽松性意识的规划来保护紧缩的截止日期请求免受排队延迟. 在使用Llama-3-8B的异质试验床上进行的实验表明,系统能量减少了22%和SLO改善了27%

### 英文原摘要

Prefill--decode (PD) disaggregation has emerged as the dominant architecture for large language model (LLM) serving, separating the compute-bound prefill and memory-bound decode phases onto dedicated GPU instances. However, our profiling reveals an overlooked inefficiency: the decode instance remains stalled on memory bandwidth for most of its execution yet continues to draw near-peak power. Because decode is memory-bound, raising power or frequency yields negligible latency improvement. We present ConServe, a cross-instance power orchestration framework that reclaims this wasted energy while preserving service-level objectives (SLOs) under high load. ConServe keeps the prefill instance at peak power for low time-to-first-token, while dynamically adjusting the decode instance's power based on the composition of in-flight requests. It employs conformal prediction to produce distribution-free decode-length intervals that provably bound SLO-violation rates, uses model-predictive control to set power limits when in-flight batches consist primarily of long requests, and applies laxity-aware scheduling to shield tight-deadline requests from queueing delays. Experiments on heterogeneous testbeds serving Llama-3-8B demonstrate 22\% system energy reduction and 27\% SLO improvement over state-of-the-art baselines.

## 3. ChronoServe:用于区块分散的大型语言模型的高吞吐量

> 英文原标题：ChronoServe: High-Throughput Serving for Block-Diffusion Large Language Models

- **作者：** Yifan Sui、Hao Wang、Ziyuan Wang、Kaiqiang Xu、Jianxun Li、Kai Chen
- **来源/日期：** arXiv；2026-12-14；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 14
- **链接：** [论文页](http://arxiv.org/abs/2612.21600v1) · [PDF](https://arxiv.org/pdf/2612.21600v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、scheduling、batch scheduling。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

区块传播大语言模型 (dLLM) 在固定尺寸的区块中生成文本,其代码步骤与代币可预测性变化动态.由于请求越过区块边界的频率远高于它们到达或完成,服务引擎将阻碍过渡到自动退缩的每个步骤主机安排器面临困境. 隔离即时轮回或锁定批量到最慢的区块浪费了GPU计算.在每一步后重新安排将GPU停滞后于无法隐藏的CPU调度回路.我们介绍了ChronoServe,一个服务系统,将区块过渡从批量调度中移动,因此主机调度器只有在请求到达或完成时才干预. 在调度传递之间,GPU使用三种机制执行多步间隔.它在统一的CUDA图中合集提示和拒绝区块,在预租的KV页面上运行GPU区块过渡,并在GPU状态表中保持未完成的内区块状态. 在六个开放区块传播模型中,ChronoServe平均达到2.23$\times$高于LMDeploy和vLLM的多GPU峰值吞吐量.在线流量下,它将服务容量扩大到3.6$\times$,延迟和精确解码语义明显降低.

### 英文原摘要

Block-diffusion large language models (dLLMs) generate text in fixed-size blocks whose denoising steps vary dynamically with token predictability. Because requests cross block boundaries far more often than they arrive or complete, serving engines that couple block transitions to an autoregressive per-step host scheduler face a dilemma. Isolating prompt rounds or locking batches to the slowest block wastes GPU compute. Rescheduling after every step instead stalls the GPU behind unhideable CPU scheduling round-trips. We present ChronoServe, a serving system that moves block transitions out of batch scheduling so the host scheduler intervenes only when requests arrive or complete. Between scheduling passes, the GPU executes multi-step intervals using three mechanisms. It co-batches prompt and denoising blocks in a uniform CUDA graph, runs in-place GPU block transitions over pre-leased KV pages, and keeps unfinished intra-block state in a GPU state table. Evaluated across six open block-diffusion models, ChronoServe achieves 2.23$\times$ higher multi-GPU peak throughput on average than LMDeploy and vLLM. Under online traffic, it expands serving capacity by up to 3.6$\times$ with sharply lower latency and exact decoding semantics.

## 4. 适应性规划管道多实例异步增强学习

> 英文原标题：Adaptive Scheduling Pipeline for Multi-Instance Asynchronous Reinforcement Learning

- **作者：** Salah Chikhi、Luis Zuin、Entong Li、Li Zeng
- **来源/日期：** arXiv；首次发布 2026-11-06；最近更新 2026-12-14；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](http://arxiv.org/abs/2611.08864v3) · [PDF](https://arxiv.org/pdf/2611.08864v3)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、scheduling、throughput。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

我们介绍了适应性规划管道 (ASP),为大型语言模型 (LLM) 的多实例异步增强学习 (RL) 的线下推出规划器. 通过单个离线预处理通行,ASP共同减少了3种部署不足的来源 - - 从内小批次长度异质性,从长尾输出中产生的曲率泡和由输出长度排序发送引起的训练队列占用率波动而产生的排序泡. 这使得高效的多实例推广能够克服单实例推理的早期扩展平原,同时减少对培训员的生成样本供应的波动.我们将计划器集成到一个异步的架构中,使推广与培训脱而出,同时保持政策滞后可观察和有限. 在我们的异步架构中,ASP的规划减少了平均代时间10.9%.完整的系统提高了端到端吞吐量高达3.22倍,并减少了代时间高达76.8%与MindSpeed-RL相比,同时减少了代时间高达62.5%与 verl相比. 此外,它还与这些基线相比的额外的生成资源更强大,并且在测量限时制下没有明显的趋同降低.自此以来,ASP已被用于内部电信领域RL后培训工作流程,将报告的培训时间从三个多月缩短到两个月,并产生了知识响应和工具调用领域增强的模型.

### 英文原摘要

We present the Adaptive Scheduling Pipeline (ASP), an offline rollout scheduler for multi-instance asynchronous reinforcement learning (RL) of large language models (LLMs). ASP jointly reduces three sources of rollout underutilization - padding bubbles from intra-minibatch length heterogeneity, skewness bubbles from long-tail outputs, and sorting bubbles from fluctuations in training-queue occupancy induced by output-length-sorted dispatch - through a single offline preprocessing pass. This enables efficient multi-instance rollout that overcomes the early scaling plateau of single-instance inference while reducing fluctuations in the supply of generated samples to the trainer. We integrate the scheduler into an asynchronous architecture that decouples rollout from training while keeping policy lag observable and bounded. Within our asynchronous architecture, ASP's scheduling reduces mean iteration time by 10.9%. The complete system improves end-to-end throughput by up to 3.22 times and reduces iteration time by up to 76.8% relative to MindSpeed-RL, while reducing iteration time by up to 62.5% relative to verl. It also scales more robustly with additional generation resources than these baselines and shows no visible convergence degradation in the measured bounded-lag regime. ASP has since been used in an internal telecom-domain RL post-training workflow, reducing the reported training period from more than three months to two months and producing a domain-enhanced model for knowledge answering and tool calling.

## 5. 从存储存储到解码速度:LLM重量和KV缓存无损压缩

> 英文原标题：From Memory Savings to Decoding Speedups: Lossless Compression of LLM Weights and KV Cache

- **作者：** Yuetao Chen、Peng Wang、Hong Xu
- **来源/日期：** arXiv；首次发布 2026-10-24；最近更新 2026-12-14；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](http://arxiv.org/abs/2610.33719v2) · [PDF](https://arxiv.org/pdf/2610.33719v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm serving、kv cache。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大语言模型 (LLM) 解码因存储容量和带宽而受到瓶困扰,这主要是由模型重量和关键值 (KV) 缓存所消耗的.无损压缩可以在不改变输出的情况下缩小两者.然而,我们发现目前主要针对消费者GPU的现有方法不足以实现高带宽内存 (HBM) 的数据中心GPU上的解码速度. 压缩比率优化的格式中解压缩数据需要每字节的32位整数操作超过数据中心GPU可以在全HBM带宽中维持的数量,使解码速度比压缩慢.此外,压缩后的可变尺寸KV页面打破了服务系统依赖于以避免碎片化的固定尺寸页面假设. 我们介绍了ZipFusion,这是一个LLM服务系统,它将重量和KV缓存压缩到无损.其统一的Nibble编码可以在GPU的整数吞吐量限制内轻量解压缩,使合并的GEMM和注意内核可以在飞行中解压缩数据,并将减少的内存流量转化为比例的速度. 为了保存压缩KV缓存的页面,ZipFusion包将KV页面压缩成两个尺寸的板块,并通过CUDA虚拟内存跨层共享板块.在H100和GB200GPU上的密集和混合专家 (MoE) 模型中评估,ZipFusion将重量压缩到$\sim$25%,KV缓存则以$\sim$22%,同时保持比特精确输出. 它扩大最大批量大小达3.3$\times$,提高峰值解码吞吐量达3.33$\times$和在线SLO好输出为2.6--13.7$\times$超过未压缩的SGLang.与最好的性能无损压缩基线相比,ZipFusion达到3.91$\times$更高的峰值解码吞吐量.

### 英文原摘要

Large language model (LLM) decoding is bottlenecked by memory capacity and bandwidth, which are largely consumed by model weights and the key-value (KV) cache. Lossless compression can shrink both without changing the output. Yet, we find that existing methods that mostly target consumer GPUs fall short of delivering decoding speedups on datacenter GPUs with high-bandwidth memory (HBM). Decompressing data in formats optimized for compression ratio requires more 32-bit integer operations per byte than datacenter GPUs can sustain at full HBM bandwidth, making decoding slower than without compression. In addition, the variable-size KV pages after compression break the fixed-size paging assumption that serving systems rely on to avoid fragmentation. We present ZipFusion, an LLM serving system that compresses both weights and the KV cache losslessly. Its unified Nibble encoding enables lightweight decompression within the GPU's integer throughput limit, allowing fused GEMM and attention kernels to decompress data on the fly and translate reduced memory traffic into proportional speedups. To preserve paging for the compressed KV cache, ZipFusion packs compressed KV pages into two-size slabs and shares slabs across layers via CUDA virtual memory. Evaluated across dense and mixture-of-experts (MoE) models on H100 and GB200 GPUs, ZipFusion compresses weights by $\sim$25% and the KV cache by $\sim$22% while preserving bit-exact outputs. It expands maximum batch size by up to 3.3$\times$, improving peak decode throughput by up to 3.33$\times$ and online SLO goodput by 2.6--13.7$\times$ over uncompressed SGLang. Compared with the best-performing lossless compression baseline, ZipFusion achieves up to 3.91$\times$ higher peak decode throughput.

## 6. 为提供LLM推理服务的双层轨道数据中心的联合星座设计

> 英文原标题：Joint Constellation Design for a Dual-Layer Orbital Data Center Providing LLM Inference Services

- **作者：** Hui-Cheol Yua、Minchan Songa、Byeong-Un Job、Jaemyung Ahn
- **来源/日期：** arXiv；2026-12-14；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](http://arxiv.org/abs/2612.22339v1) · [PDF](https://arxiv.org/pdf/2612.22339v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm inference、queuing。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

一个轨道数据中心 (ODC) 吸引了越来越多的兴趣作为地球计算基础设施的替代品.一个黎明灰尘与太阳同步轨道有利于太阳能发电,但将所有计算卫星放在单个轨道平面上限制了地理分散的地面站点的直接访问. 我们通过共同设计一个沃克-德尔塔继电星座和一个单平面计算星座来解决这一局限性.开发了一种多目的混合整数线性程序格式,将两个星座的轨道几何学和尺寸与时间依赖的路由和工作负载分配相结合. 该模型将推断请求分配给可用的机载处理器,并将响应返回原始地面地点.对于每个候选星座,根据辐射暴露的影响评估了航天器质量和发射要求.负载依赖延迟术语上的零件直线上界限允许我们将处理器队列纳入相同的配方. 部署成本指数根据特定地点的服务要求和不同需求水平的平均端到端延迟限制得到最小化. 放宽联合设计问题为评估解决方案质量提供了下限. 在一年的案例研究中,两层设计满足了整个模型需求,同时满足了平均延迟要求. 在基线权重下,拟议的双层架构的部署成本指数低于沃克-德尔塔星座的37.65%,以0.154秒的平均端到端延迟增加为代价.

### 英文原摘要

An Orbital data center (ODC) has attracted increasing interest as an alternative to terrestrial computing infrastructure. A dawn-dusk sun-synchronous orbit favors solar power generation, but placing all computing satellites in a single orbital plane limits direct access from geographically dispersed ground sites. We address this limitation by jointly designing a Walker-Delta relay constellation and a single-plane computing constellation for large language model (LLM) inference. A multiobjective mixed-integer linear program formulation that couples the orbital geometry and size of both constellations with time-dependent routing and workload allocation is developed. The model assigns inference requests to available onboard processors and routes the responses back to the originating ground sites. For each candidate constellation, spacecraft mass and launch requirements have been assessed considering the impact of radiation exposure. A piecewise linear upper bound on the load-dependent delay term allows us to include processor queuing in the same formulation. The deployment cost index is minimized subject to site-specific service requirements and mean end-to-end latency constraints for various demand levels. A relaxation of the joint design problem provides a lower bound for assessing solution quality. In a one-year case study, the two-layer design served the full modeled demand while meeting the mean latency requirement. Under the baseline weights, the deployment cost index of the proposed dual-layer architecture was 37.65 percent lower than that of a Walker-Delta constellation, at the cost of a 0.154 s increase in mean end-to-end latency.

## 7. 用零件线性函数进行建模的优化技术

> 英文原标题：Optimization Techniques for Modeling with Piecewise-Linear Functions

- **作者：** Péter Dobrovoczki、Tamás Kis
- **来源/日期：** INFORMS journal on computing；2026-12-14；UTD24 正式发表/OpenAlex
- **分类：** LLM 推理排队与调度；高质量服务运营机制桥接；相关性评分 9
- **链接：** [论文页](https://doi.org/10.1287/ijoc.2024.1064) · [PDF](https://arxiv.org/pdf/2503.10405) · [DOI](https://doi.org/10.1287/ijoc.2024.1064)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 scheduling、optimization。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在本文中,我们为多变函数开发了零件式线性近似 (PWL) 和构建了紧的混合整数线性编程 (MILP) 公式,以表示产生的PWL模型.我们通过重复简化分区分其域进行构建Lipschitz连续多变函数f的PWL近似方法. 在结束时,该方法保证了绝对错误界限.我们进一步表明,如果在每次代中,PWL近似的利普斯基茨常数被 cL 界限为某个常数 c 仅取决于 f. 这种条件是对二变函数保证的,但没有一般的更高维度标准. 在建模方面,我们将现有的技术扩展到MILP中表示PWL函数,从而实现比最新方法产生的更有效的配方.我们方法的核心想法是,产生的MILP配方来自于解决复杂的组合优化问题的解决方案,为此我们设计了有效的论算法. 我们的实践表现通过一系列计算实验证明,其中包括对短期水电规划问题的应用.历史:由Alice E. Smith,Pascal Van Hentenryck接受,计算建模:方法和分析.资金:该工作由Nemzeti Kutatási, Fejlesztési és Innovaciós Alap [Grant TKP2021-NKTA-01 NRDIO]支持. 补充材料:支持本研究结果的软件可在论文及其补充信息中获得 (https://pubsonline.informs.org/doi/suppl/10.1287/ijoc.2024.1064) 以及IJOC GitHub软件存储库 (https://github.com/INFORMSJoC/2024.1064).完整的IJOC软件和数据存储库可在https://informsjoc.github.io/上获得.

### 英文原摘要

In this paper, we develop piecewise-linear (PWL) approximations for multivariate functions and construct compact mixed-integer linear programming (MILP) formulations to represent the resulting PWL models. We propose an iterative method for constructing a PWL approximation of a Lipschitz-continuous multivariate function f with Lipschitz-constant L by repeated simplicial partitioning of its domain. Upon termination, the method guarantees an absolute error bound. We further show that it terminates if, in every iteration, the Lipschitz-constant of the PWL approximation is bounded by cL for some constant c depending only on f. This condition is guaranteed for bivariate functions, but no general higher-dimensional criterion is known. On the modeling side, we extend existing techniques for representing PWL functions in MILPs, achieving formulations that are more effective than those produced by state-of-the-art approaches. The central idea underlying our method is that the resulting MILP formulation emerges from the solution of challenging combinatorial optimization problems, for which we design effective heuristic algorithms. The practical performance of our approach is demonstrated through a series of computational experiments, including an application to a short-term hydropower scheduling problem. History: Accepted by Alice E. Smith, Pascal Van Hentenryck, Computational Modeling: Methods & Analysis. Funding: This work was supported by Nemzeti Kutatási, Fejlesztési és Innovaciós Alap [Grant TKP2021-NKTA-01 NRDIO]. Supplemental Material: The software that supports the findings of this study is available within the paper and its Supplemental Information ( https://pubsonline.informs.org/doi/suppl/10.1287/ijoc.2024.1064 ) as well as from the IJOC GitHub software repository ( https://github.com/INFORMSJoC/2024.1064 ). The complete IJOC Software and Data Repository is available at https://informsjoc.github.io/ .

## 8. 在自主系统中的异步多代理共识的架构,验证和治理

> 英文原标题：QuorumGuard: Architecture, Verification, and Governance for Asynchronous Multi-Agent Consensus in Autonomous Systems

- **作者：** Mohammed Kamran Syed、Anudeep Rentala、Somesh Rahul、Raghuram Malpe Pai、Krishna Suman Dara
- **来源/日期：** arXiv；2026-12-14；arXiv
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.21296v1) · [PDF](https://arxiv.org/pdf/2612.21296v1)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、llm、priority。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

自主网络和分布式系统越来越多地组织多阶段的大语言模型 (LLM) 代理委员会进行事件诊断,远程测量审计和代码验证. 等待同步的 $N$-of-$N$障碍会膨胀P95延迟,而经典的 $k$-of-$N$快速数组失败,因为代理完成时间 $T_i$和正确性 $1 - \varepsilon_i$覆盖正确 ($\mathrm{Cov}(T_i, 1 - \varepsilon_i) > 0$):零CoT猜测和共享回声首先到达,而验证检查到达尾. 我们证明为 $ 时C \ 时 2 $ 选项 (定理 1) 静态 $ k $-of- $ N $ 量子跨越一个临界比率 $φ_{\mathrm{crit}}(θ) $以下的虚假共识融合到概率 $1 $ 作为 $ N \ \ \ \ 五十 $ 和化合物在 $ M $ 阶段 DAG (定理 2). 我们介绍了QuorumGuard,整合了: (1) 承诺前的语义进化验证 ($H_{\mathrm{ans}}, Δ$),避免了70$\times$后代崩; (2) 来源-DAG数量治理 ($N_{\mathrm{eff}}$),减倍相关回声;以及 (3) 代币-桶优先异议增强 ($\mathrm{Priority} = -10$在8代币量子) 在果M5 Pro (48GB) PyTorch MPS原型 ($\le 28.5$ GB序列层隔离) 通过Qwen2.5-3B/7B/14B-Coder,跨家族SmolLM2-1.7B+Granite-3.1-8B,QuorumBench-50,CRUXEval-50,一个450请求量子模拟器,以及现场同步的KV缓存服务器上验证,QuorumGuard提高了QuorumBench-50联合精度44.0分 (72.0%对比). 而CRUXEval-50则以+30.0-40.0分,将P95延迟降低3.14美元-3.67美元,并将现场服务器拖延等待压缩到11.74美元.

### 英文原摘要

Autonomous network and distributed systems increasingly orchestrate multi-stage Large Language Model (LLM) agent committees for incident diagnosis, telemetry auditing, and code verification. Waiting for synchronous $N$-of-$N$ barriers inflates P95 latency, whereas classical $k$-of-$N$ fast quorums fail because agent completion time $T_i$ and correctness $1 - \varepsilon_i$ covary positively ($\mathrm{Cov}(T_i, 1 - \varepsilon_i) > 0$): zero-CoT guesses and shared echoes arrive first, while verified checks arrive in the tail. We prove for $|C| \ge 2$ options (Theorem 1) that static $k$-of-$N$ quorums cross a critical ratio $φ_{\mathrm{crit}}(θ)$ below which false consensus converges to probability $1$ as $N \to \infty$ and compounds across $M$-stage DAGs (Theorem 2). We present QuorumGuard, integrating: (1) pre-commitment semantic entropy verification ($H_{\mathrm{ans}}, Δ$), avoiding a $70\times$ post-generation collapse; (2) provenance-DAG quorum governance ($N_{\mathrm{eff}}$), deduplicating correlated echoes; and (3) token-bucket priority dissent boosting ($\mathrm{Priority} = -10$ at 8-token quanta) with three-path risk and preemptive-resume M/G/1 bounds (Theorem 3). Validated on an Apple M5 Pro (48 GB) PyTorch MPS prototype ($\le 28.5$ GB sequential tier isolation) across Qwen2.5-3B/7B/14B-Coder, cross-family SmolLM2-1.7B+Granite-3.1-8B, QuorumBench-50, CRUXEval-50, a 450-request quantum simulator, and a live concurrent KV-cache server, QuorumGuard improves QuorumBench-50 joint accuracy by +44.0 points (72.0% vs. 28.0%) and CRUXEval-50 by +30.0-40.0 points, cuts P95 latency by $3.14\times$-$3.67\times$, and compresses live server straggler waits by $11.74\times$.

## 9. 交通流量预测的动态融合大语言模型

> 英文原标题：A Dynamic Fusion Large Language Model for Traffic Flow Prediction

- **作者：** Xue Qiu、Jianli Xiao
- **来源/日期：** arXiv；首次发布 2026-09-10；最近更新 2026-12-14；arXiv
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2609.11314v2) · [PDF](https://arxiv.org/pdf/2609.11314v2)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 large language model、large language models、llm、resource allocation。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

交通流量预测是智能交通系统的核心支持技术.它利用历史数据推断特定地区的未来交通动态,从而有助于缓解拥堵和提高资源分配效率. 传统神经网络由于依赖单一特征建模而难以突破准确度限制,而大型语言模型 (LLM) 则遭受了空间拓信息的不充分捕获和挖掘空间-时间相关性.本研究提出了交通流量预测的动态融合大语言模型 (DF-LLM). 该模型包含三个核心组件:空间时代嵌入模块,空间时代融合模块和LLM脊柱.空间时代嵌入模块可实现多尺度空间时代特征的协同表现.空间时代融合模块通过图卷积整合空间拓和动态依赖. 此外,它还引入了一个背景聚合注意力模块,以加强全球依赖性.更重要的是,LLM的脊柱采用剩余的连接,以减轻深度网络中消失的梯度. 实验表明,通过对四个数据集的指标进行比较,DF-LLM取得了更好的性能.

### 英文原摘要

Traffic flow prediction is a core supporting technology for intelligent transportation systems. It uses historical data to infer future traffic dynamics in specific areas, thereby helping to alleviate congestion and improve resource allocation efficiency. Traditional neural networks struggle to break through accuracy limits due to their reliance on singular feature modeling, while large language models (LLMs) suffer from insufficient capture of spatial topological information and mining spatiotemporal correlation. This study proposes a Dynamic Fusion Large Language Model (DF-LLM) for traffic flow prediction. The model incorporates three core components: spatiotemporal embedding module, spatiotemporal fusion module, and LLM backbone. The spatiotemporal embedding module enables synergistic representation of multi-scale spatiotemporal features. The spatiotemporal fusion module integrates spatial topology and dynamic dependencies via graph convolution. The LLM backbone adopts a differentiated parameter adaptation strategy to balance training efficiency and traffic data adaptability. Additionally, it introduces a context aggregation attention module to strengthens global dependencies. More importantly, the LLM backbone takes the residual connections to mitigate the gradient vanishing in deep networks. Experiments show that DF-LLM has achieved better performance by comparing the metrics on all the four datasets.

## 10. 减少公立学校招生的过效应:针对性干预的偏见分析

> 英文原标题：Reducing the Filtering Effect in Public School Admissions: A Bias-Aware Analysis for Targeted Interventions

- **作者：** Yuri Faenza、Swati Gupta、Aapeli Vuorinen、Xuan Zhang
- **来源/日期：** Manufacturing & Service Operations Management；2026-12-14；UTD24 正式发表/OpenAlex
- **分类：** 容量、云资源与服务运营；高质量服务运营机制桥接；相关性评分 8
- **链接：** [论文页](https://doi.org/10.1287/msom.2022.0481) · [PDF](https://arxiv.org/pdf/2004.10846) · [DOI](https://doi.org/10.1287/msom.2022.0481)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 resource allocation。从摘要看，作者使用数据开展实证分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

问题定义:纽约市八大公立高中传统上根据专业高中招生测试 (SHSAT) 的成绩选择了候选人.这些成绩受到学生的社会经济状况和中学接受的测试准备量的影响,导致教育管道产生巨大的过效应. 传统分配学生到学校的机制不自然解决了这一问题,这些问题随着多年来恶化.科学界通过集团特定的配额和比例限制进行了反应,结果是混合的. 方法/结果:我们对这个问题采取了不同于大多数已知文献的操作方法,目的是增加对经济需求较高的学生的机会. 使用纽约市教育部 (DOE) 的数据,我们表明学生获得的分数分布发生了变化,DOE将分分分为"弱势" (主要基于社会经济因素的标准).我们将这种变化模型为"偏见",反映了弱势学生真正潜力的低估. 我们分析了这种现象对各种匹配市场的影响. 我们表明,中央计划的干预措施可以通过奖学金或培训显著减少偏见的影响, 管理意义:为了使这些干预措施的激励措施兼容和个别公平,我们提出了一个随机化的政策来分配培训资源给学生,该政策更多地针对平均绩效的学生.我们的结果挑战了现有的奖学金观念,要求更仔细地研究对学生的资源分配,以便更好地获得教育管道. 资金:这项研究部分由美国国家科学基金会 (NSF) 支持,该研究项目由Massachusetts Institute of Technology (PI:S.Gupta) 颁发的CAREER[2239824]奖项.

### 英文原摘要

Problem definition: New York City’s top eight public high schools have traditionally selected candidates based on their scores in the Specialized High School Admissions Test (SHSAT). These scores are impacted by socioeconomic status of students and amount of test preparation received in middle schools, leading to a massive filtering effect in the education pipeline. The classical mechanisms for assigning students to schools do not naturally address this problem, which has worsened over the years. The scientific community has reacted by incorporating group-specific quotas and proportionality constraints, with mixed results. The problem of finding effective and fair methods for broadening access to the education pipeline is still unsolved. Methodology/results: We take an operations approach to the problem different from most established literature, with the goal of increasing opportunities for students with high economic needs. Using data from the Department of Education (DOE) in New York City, we show that there is a shift in the distribution of scores obtained by students that the DOE classifies as “disadvantaged” (following criteria mostly based on socioeconomic factors). We model this shift as a “bias” that reflects an underestimation of the true potential of disadvantaged students. We analyze the impact this phenomenon has on an assortative matching market. We show that centrally planned interventions can significantly reduce the impact of bias through scholarships or training when they target the segment of disadvantaged students with average performance. Managerial implications: To make these interventions incentive compatible and individually fair, we propose a randomized policy for allocation of training resources to students, which is targeted more toward average performers. Our results challenge the existing notions of scholarships, asking for a closer look into resource allocation to students for a better access to education pipelines. Funding: This research was supported in part by the National Science Foundation (NSF) under CAREER [Award 2239824], awarded to the Massachusetts Institute of Technology (PI: S. Gupta). Supplemental Material: The online appendix is available at https://doi.org/10.1287/msom.2022.0481 .

## 11. 在使用工具的代理人群中适应性秘密协作的步骤分析:黑盒,跨主体方法

> 英文原标题：Steganalysis of Adaptive Covert Collusion in Tool-Using Agent Populations: A Black-Box, Cross-Principal Approach

- **作者：** Mohamed Chahine Ghanem
- **来源/日期：** arXiv；首次发布 2026-08-03；最近更新 2026-12-14；arXiv
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](http://arxiv.org/abs/2608.02698v2) · [PDF](https://arxiv.org/pdf/2608.02698v2)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 large language model、large language models、auction。从摘要看，作者围绕摘要中的研究对象展开分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

基于大型语言模型的代理人越来越多地在市场和审查服务等共享平台上为不同组织工作. 少数可以秘密协调以旋转拍卖胜利,而每个组织都自行地表现得可接受. 由于没有组织可以检查其他组织的模型,所以只有从行为痕迹中才能检测到勾结. 我们把这看作是黑盒的Steganalysis:一个编码-agnostic探测器将交叉运行互联信息,变量,分布转移,时间和工具调用统计数据合并成一个分数,通过符合标准的校准来满足一个虚假积极的预算.它面临一个对手,在三个使用工具的环境中将其隐藏的编码重写在文本中,以逃避它. 信息理论分析给出了检测能力的边界:在工具介导的载体和更紧密的虚假阳性预算下增长的隐藏率下,并且随着更长的观察而下降, 在固定编码中,探测器在接收器运行特征曲线下面达到0.99的面积;在八次调整后保持0.69,而在四个基线中最强的面积则保持0.58.

### 英文原摘要

Agents built on large language models increasingly act for different organisations on shared platforms such as marketplaces and review services. A few can coordinate covertly to rotate auction wins while each behaves acceptably on its own. As no organisation can inspect another's models, collusion must be detected from behavioural traces alone. We treat this as black-box steganalysis: an encoding-agnostic detector fuses cross-run mutual information, permutation, distribution-shift, timing and tool-call statistics into one score, thresholded by conformal calibration to meet a false-positive budget. It faces an adversary that rewrites its covert encoding in context to evade it, in three tool-using environments with persistent memory. Information-theoretic analysis gives a detection-capacity frontier: below a covert rate that grows with tool-mediated carriers and tighter false-positive budgets, and falls with longer observation, colluders can encode so that no trace-based test beats chance by more than a chosen tolerance. On fixed encodings the detector reaches an area under the receiver operating characteristic curve of 0.99; after eight adaptation rounds it keeps 0.69, against 0.58 for the strongest of four baselines. After two rounds, spreading the payload over five sessions lowers its area from 0.86 to 0.64, an evasion that single-session monitoring under-detects.

## 12. 隐藏平衡:为什么强制性人工智能披露失败以及如何重新设计

> 英文原标题：The Concealment Equilibrium: Why Mandatory AI Disclosure Fails and How to Redesign It

- **作者：** Ze Hong
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-14；SSRN/Crossref
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7779978) · [DOI](https://doi.org/10.2139/ssrn.7779978)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 generative ai、equilibrium。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

学术出版商对生成人工智能的传播作出回应,主要是通过披露任务,要求作者声明实质性的人工智能使用.然而,正式披露仍然很少,即使在具有明确的政策的期刊中.我认为这种不遵守是激励不兼容的政策设计的可预测结果,这既不是更清晰的政策语言,也不能纠正个人完整性的呼吁. 披露带来了小但一致的声誉处罚,这对作者和他们的作品都有责任,而未披露的使用实际上是无法验证的.更严厉的制裁不能取代验证,期刊不能可靠地承诺降低披露成本.结果是隐藏平衡,理性作者隐藏或最大限度地减少他们的人工智能使用. 然后我表明,两种标准的披露理由, 允许读者审查和赋予信誉, 并不证明授权, 最后,我提出一个重新设计的制度:基于可复制性的人工智能使用将被报告为普通方法;在审查期间,任何进一步的披露都被视为盲目;书面援助的披露是自愿的.

### 英文原摘要

Academic publishers have responded to the spread of generative AI chiefly with disclosure mandates that require authors to declare substantive AI use. Yet formal disclosure remains rare, even in journals with explicit policies. I argue that this noncompliance is a predictable result of incentive-incompatible policy design, which neither clearer policy language nor appeals to individual integrity can correct. Disclosure carries a small but consistent reputational penalty, which falls on both authors and their work, while undisclosed use is practically unverifiable. Harsher sanctions cannot substitute for verification, and journals cannot credibly promise to lower the cost of disclosure. The result is a concealment equilibrium in which rational authors hide or minimize their AI use. I then show that the two standard rationales for disclosure, enabling reader scrutiny and assigning credit, do not justify a mandate, and I respond to objections concerning readers' right to know, meta-research, accountability, and adverse selection. Finally, I propose a redesigned regime: AI use that bears on reproducibility is reported as ordinary methods; any further disclosure is blinded during review; and disclosure of writing assistance is voluntary.

## 13. NNbench:对白盒解释性系统进行基准分析

> 英文原标题：NNbench: Benchmarking White-Box Interpretability Systems

- **作者：** Zikai Wang、Jaden Fried Fiotto-Kaufman、Adam Belfki、Gabriele Sarti、Emma Bortz、Cheng Tan、David Bau
- **来源/日期：** arXiv；首次发布 2026-12-01；最近更新 2026-12-14；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 7
- **链接：** [论文页](http://arxiv.org/abs/2612.00974v2) · [PDF](https://arxiv.org/pdf/2612.00974v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、throughput、serving system。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

白盒解释性方法检查和修改大型语言模型 (LLM) 的内部激活,以定位计算,监测安全性和引导生成.由社区需求驱动,许多系统现在为生产推断引擎带来了解释性. 然而,我们对156个解释性工作 (2017-2026) 和12个系统的调查显示了系统能力和工作负载要求之间的差距.我们介绍了NNbench,这是白盒解释性服务系统的第一个基准,通过四种原始操作 (阅读,编辑,梯度,记录) 和四种到达模式捕获调查的工作负载. 我们评估了4B-72B模型的六个系统,以可变长度的传输 (UltraChat-200k与64步解码和未切割的WikiText-103) 和K层扫描, (1) 没有服务系统支持所有14个工作负载:引擎优化可以丢弃梯度和注意力矩阵,限制式接口可以阻止条件显示器和混合架构,分布式碎片化,4 GiB IPC限制,以及引擎状态公约可以打破或默默破坏干预. (2) 随着变量长度的提示,渴望的 PyTorch 失去了其短暂的离线优势 - - 阻碍右和打 OOM 在 B=256 - 而编译的服务发动机实现 5-10.5倍高的 1GPU离线吞吐量 (高达 95% 的存量 vLLM), 3.6-8.9倍高的在线解码吞吐量与预注册子 (高达 4,561 个通/秒, 9.9 ms TPOT 在 C=64),和 14.6-26.4倍高的跨度在多GPU 14B-72B模式上 这就是我. (3) 随着杆深度和出口量的大幅度下降:可破裂的CUDA图表在解码过程中动35层时崩了13.1倍 (对静态表来说3.3倍),回复-IPC36层出口产生的杆成本为15.7-50.3倍 (对待4.3倍),激励了图表保存杆,工作人员减少和带外出口商店.

### 英文原摘要

White-box interpretability methods inspect and modify the internal activations of large language models (LLMs) to localize computations, monitor safety, and steer generation. Driven by community demand, several systems now bring interpretability to production inference engines. However, our survey of 156 interpretability works (2017-2026) and 12 systems reveals a gap between system capabilities and workload requirements. We present NNbench, the first benchmark for white-box interpretability serving systems, capturing surveyed workloads via four primitive operations (readout, edit, gradient, record) and four arrival patterns. We evaluate six systems on 4B-72B models under variable-length feeds (UltraChat-200k with 64-step decode and uncropped WikiText-103) and K-layer sweeps, yielding three findings. (1) No serving system supports all 14 workloads: engine optimizations discard gradients and attention matrices, restrictive interfaces block conditional monitors and hybrid architectures, and distributed sharding, 4 GiB IPC limits, and engine state conventions can break or silently corrupt interventions. (2) Under variable-length prompts, eager PyTorch loses its short-prompt offline advantage--stalling from right-padding and hitting OOM at B=256--whereas compiled serving engines achieve 5-10.5x higher 1-GPU offline throughput (up to 95% of stock vLLM), 3.6-8.9x higher online decode throughput with pre-registered hooks (up to 4,561 tok/s, 9.9 ms TPOT at C=64), and 14.6-26.4x higher throughput on multi-GPU 14B-72B models. (3) Overhead scales sharply with hook depth and export volume: breakable CUDA graphs collapse 13.1x when steering 35 layers during decode (vs. 3.3x for static tables), and reply-IPC 36-layer export incurs 15.7-50.3x overhead (vs. 4.3x in-process), motivating graph-preserving hooks, in-worker reduction, and out-of-band export stores.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
