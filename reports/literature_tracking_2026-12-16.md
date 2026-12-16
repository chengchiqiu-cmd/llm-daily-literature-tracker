# 2026-12-16 LLM 服务系统每日文献简报

> 检索窗口：2026-12-15 至 2026-12-16（北京时间 / Asia/Shanghai）；本期确认 10 篇，其中直接 LLM 服务研究 10 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 在统一内存平台上制定截止日期和新鲜度知情的LLM计划

> 英文原标题：EdgePace: Deadline- and Freshness-Aware LLM Scheduling on Unified-Memory Platforms

- **作者：** Teng Mei、Chengxuan Pei、Weijun Wang、Yibo Huang、Jie Wu、Marco Canini、Yunming Xiao
- **来源/日期：** arXiv；首次发布 2026-10-27；最近更新 2026-12-15；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 13
- **链接：** [论文页](http://arxiv.org/abs/2610.37307v4) · [PDF](https://arxiv.org/pdf/2610.37307v4)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、llm inference。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

边缘设备越来越多地将大型语言模型 (LLM) 与连续传感器处理任务一起运行在双速反循环中:前台任务必须在紧缩的截止日期内处理观测,而在这些观测保持新鲜的情况下,LLM输出必须到达.由于CPU和加速器共享统一内存带宽,同时的LLM推断可以延迟前台任务超过其截止日期,即使有备用计算. 然而,总带宽是当前任务停滞时的糟糕指标, 暂停推断可以延伸请求到更多传感器框架中并延迟其输出超过新鲜度截止日期. 我们介绍了EdgePace,一个具有带宽意识的运行时间,它将安全的悬挂点插入在预填和解码中,以低成本监测前景内存需求和摊位, 在OnePlus13和Jetson的3个平台上通过多摄像头处理和机器人跟踪进行评估,EdgePace在未经管理的推断上减少了24.1%-96.1%的前景截止日期错误,同时保留了64.9%-98.5%的吞吐量,所有输出都符合新鲜度截止日期. 与匹配Llama-3.1-8B模型的最先进的调度器相比,EdgePace在三个平台上始终实现更大的相对错误减少和任务质量增长,同时避免间歇性工作负载下回归.

### 英文原摘要

Edge devices increasingly co-run large language models (LLMs) with continuous sensor-processing tasks in a two-rate feedback loop: foreground tasks must process observations by tight deadlines, and LLM outputs must arrive while those observations remain fresh. Because CPUs and accelerators share unified-memory bandwidth, concurrent LLM inference can delay foreground tasks past their deadlines even with spare compute. Yet, aggregate bandwidth is a poor indicator of when foreground tasks are stalled, and pausing inference can stretch a request across more sensor frames and delay its output past the freshness deadline. We present EdgePace, a bandwidth-aware runtime that inserts safe suspension points across prefill and decode, monitors foreground memory demand and stalls at low cost, and schedules inference by contention risk, deadline slack, and output freshness. Evaluated on a OnePlus 13 and three Jetson platforms over multi-camera processing and robotic tracking, EdgePace reduces foreground deadline misses by 24.1%--96.1% over unmanaged inference while retaining 64.9%--98.5% of throughput, with all outputs meeting freshness deadlines. Compared against state-of-the-art scheduler on a matched Llama-3.1-8B model, EdgePace consistently achieves larger relative miss reductions and task-quality gains across three platforms while avoiding regressions under intermittent workloads.

## 2. 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字: 关键字:

> 英文原标题：PACE: PCIe Arbitration for Co-located GPU Execution

- **作者：** Aditya K. Kamath、Arvind Krishnamurthy、Simon Peter
- **来源/日期：** arXiv；2026-12-15；OpenAlex
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 12
- **链接：** [论文页](https://arxiv.org/abs/2612.23957) · [PDF](https://arxiv.org/pdf/2612.23957)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 llm、llm inference、priority、slo。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

高GPU需求和费用导致运营商经常将应用程序放在一起以提高GPU利用率.目前没有有效的方法来对GPU和CPU连接的PCIe链接进行仲裁 - - 当应用程序使用大型CPU内存来存储数据并通过PCIe流时,这是一个关键的争议. 我们介绍了PACE (PCIe Arbitration for Co-located Execution),它将PCIe带宽分为同时的GPU应用程序.PCIe的仲裁很难,因为GPU启动到CPU内存的访问量是微粒的负载/存储量,无法区分于GPU内存访问量,CPU启动的转移必须遵守流通语义. PACE由PACE-GPU和PACE-CPU两个部分组成,分别管理GPU和CPU的访问量,并处理每个GPU的复杂性.PACE-GPU门使用信用和几个监控GPU线程进行GPU启动的访问量,这些线程在微秒尺度中调整带宽. PACE-CPU使用一个服务器流程来对PCIe请求进行仲裁,同时保留CUDA流语义,将大型传输分成较小的块,因此高优先级的副本永远不会在较低优先级的副本后面等待很长时间.我们提供使用污染跟踪的图书馆插件器和LLVM重新编译通行,允许与应用程序进行集成,而无需手动重写代码. PACE允许延迟关键的DLRM推理引擎与GNN训练框架共同定位,同时保持在所需的SLO内,相比MPS推理延迟提高了p50和p99推理延迟1.9X和3.8X. PACE也提高了脱载的LLM推理框架的吞吐量73%,当与PCIe密集的过程共同定位时,达到5%的孤立性能.

### 英文原摘要

High GPU demands and expenses cause operators to frequently co-locate applications to improve GPU utilization. There is currently no effective method to arbitrate the PCIe link, which connects the GPU and CPU, across applications --- a critical point of contention when applications use large CPU memory to store data and stream across PCIe. We present PACE, PCIe Arbitration for Co-located Execution, which divides PCIe bandwidth across concurrent GPU applications. Arbitrating PCIe is difficult, as GPU-initiated accesses to CPU memory are fine-grained loads/stores indistinguishable from GPU memory accesses, and CPU-initiated transfers must adhere to stream semantics. PACE consists of two parts, PACE-GPU and PACE-CPU, managing accesses from the GPU and CPU, respectively, and handling the intricacies of each. PACE-GPU gates GPU-initiated accesses using credits and a few monitor GPU threads that arbitrate bandwidth at microsecond scales. PACE-CPU uses a server process that arbitrates PCIe requests while preserving CUDA stream semantics, splitting large transfers into smaller chunks so a high-priority copy never waits long behind a lower-priority one. We provide a library interposer and an LLVM recompilation pass using taint tracking, allowing integration with applications without manual code rewriting. PACE lets a latency-critical DLRM inference engine co-locate with a GNN training framework while staying within the required SLO, improving p50 and p99 inference latencies by 1.9X and 3.8X compared to MPS co-location. PACE also improves the throughput of an offloaded LLM inference framework by 73% when co-located with a PCIe-intensive process, reaching within 5% of isolated performance.

## 3. CAPE-MoE:对设备上语言模型的专家汇集

> 英文原标题：CAPE-MoE: Context-Adaptive Pooling of Experts for On-Device Language Models

- **作者：** Dongsheng Xu、Boheng Chen、Shuai Cao、Yu You、Hanyu Hu、Libin Cen、Erdeji Sun、Yixuan Liao 等
- **来源/日期：** arXiv；2026-12-15；OpenAlex+arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](http://arxiv.org/abs/2612.24005v1) · [PDF](https://arxiv.org/pdf/2612.24005v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、kv cache、throughput。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

设备上的模型仍然落后于极大的语言模型,特别是智能手机的DRAM容量,带宽,计算和功率限制. 粒子子网络的选择和动态专家加载使较大的模型在紧张的内存预算下成为可能,但固定的子网络可以通过限制代币级路由来损害质量,而动态加载在预填充和解码过程中承担重量转移费用. 我们建议CAPE-MoE (Context-Adaptive Pooling of Experts),该项目为每个部门构建了一个共享的专家库. 路由器保留了标的顶级专家,并通过结合标的分数和前段的平均路由概率来选择剩余的候选人.然后每个代币从池中选择了自己的专家小组.在SwiftKV边界,第二个路由阶段使用由前MoE层更新的表示来选择后层专家. SWIFTKV从相同的边界表示构建KV缓存,减少预填计算,同时保持完整的深度解码.在每个生成的代币的匹配专家权重流量时,CAPE-MoE在300B代币预训练后的六个7个基准值中超过了静态S-MoE (S=16) 和指示调整后的六个基准值,具有可比较的理论解码吞吐量.

### 英文原摘要

On-device models still lag behind frontier large language models, particularly on smartphones constrained by DRAM capacity, bandwidth, computation, and power. Coarse-grained subnetwork selection and dynamic expert loading enable larger models under tight memory budgets, but fixed subnetworks can compromise quality by limiting token-level routing, while dynamic loading incurs weight-transfer overhead during prefill and decoding. We propose CAPE-MoE (Context-Adaptive Pooling of Experts), which constructs a shared expert pool for each segment. The router retains the anchor token's top-ranked experts and selects the remaining candidates by combining the anchor's scores with the preceding segment's mean routing probabilities. Each token then selects its own subset of experts from the pool. At the SwiftKV boundary, a second routing stage uses representations updated by preceding MoE layers to select experts for subsequent layers. SwiftKV constructs their KV caches from the same boundary representations, reducing prefill computation while retaining full-depth decoding. At matched expert-weight traffic per generated token, CAPE-MoE outperforms Static S-MoE (S=16) on six of seven benchmarks after 300B-token pretraining and all six after instruction tuning, with comparable theoretical decoding throughput.

## 4. 大型语言模型辅助的适应性观测搜索灵活的地球观测卫星安排

> 英文原标题：Large Language Model-Assisted Adaptive Heuristic Search for Agile Earth Observation Satellite Scheduling

- **作者：** He Wang、Yeye Liu、Ruijie Li、Xuemei Jiang、Junyu Wu、Lining Liu Zhuoqi Man、Tao Li、Yanjie Song
- **来源/日期：** arXiv；首次发布 2026-11-03；最近更新 2026-12-15；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2611.04458v2) · [PDF](https://arxiv.org/pdf/2611.04458v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、scheduling。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

敏捷的地球观测卫星必须在有限的观测窗户内协调成像任务,同时考虑到态度操纵和机上能量限制.观测机会之间的竞争使时间表表表现对任务选择所使用的论规则敏感. 这封信提出了灵活的地球观测卫星安排的大型语言模型 (LLM) 辅助的适应性观测搜索方法.LLM根据规划实例的特征产生了初始观测规则.随后的殖民地搜索期间,搜索性能和规划信息被返回LLM来完善观测规则. 在被纳入搜索过程中之前,拟议的修改通过配对解决方案构建进行评估. 统一的规划程序在运营限制下确定任务选择,卫星分配和观察时间. 在50-200个成像任务涉及的六个规划场景的实验表明,拟议的方法比最强的基线达到4.3%~9.6%的平均观察效益.

### 英文原摘要

Agile Earth observation satellites must coordinate imaging tasks within limited observation windows, while accounting for attitude maneuvering and onboard energy constraints. Competition among observation opportunities makes scheduling performance sensitive to the heuristic rules used for task selection. This letter proposes a large language model (LLM)-assisted adaptive heuristic search method for agile Earth observation satellite scheduling. The LLM generates an initial heuristic rule according to the characteristics of the scheduling instance. During the subsequent ant colony search, search performance and scheduling information are fed back to the LLM to refine the heuristic rule. The proposed modifications are evaluated through paired solution constructions before being incorporated into the search process. A unified scheduling procedure determines task selection, satellite assignment, and observation timing under the operational constraints. Experiments on six scheduling scenarios involving 50--200 imaging tasks demonstrate that the proposed method achieves 4.3\%--9.6\% higher mean observation benefit than the strongest baseline.

## 5. 重新考虑KV缓存驱逐代理LLM服务

> 英文原标题：Rethinking KV Cache Eviction for Agentic LLM Serving

- **作者：** Jiakun Fan、Han Meng、Yuxuan Xia、Hao Mark Chen、Dong Li、Dimitrios S. Nikolopoulos
- **来源/日期：** arXiv；首次发布 2026-10-30；最近更新 2026-12-15；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2611.00391v2) · [PDF](https://arxiv.org/pdf/2611.00391v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm serving、language model serving。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

关键值 (KV) 缓存对大型语言模型服务系统施加了大量的内存压力,需要在容量不足时驱逐缓存.现有机制通常将KV从缓存序列的端部驱逐出缓存序列,以保留在请求中先共享.然而,代理工作负载在连续转换中反复使用长历史. 为了解决这个问题,我们建议保留共享前置,并将KV缓存从剩余的历史开始驱逐,同时保留缓存后置. 我们通过共同设计驱逐政策,KV重新计算和统一的GPU-CPU缓存管理来构建Penelope.返回请求将保留在GPU或CPU内存中的KV缓存重复使用,并重复计算仅缺失的段落,同时保留缓存后的重复使用.我们在SGLang中实现Penelope并通过使用真实代理痕迹对三个Qwen3模型尺寸进行评估. 与SGLang相比,Penelope将平均时间降低到60%和完成工作的时间降低到37%,仅使用GPU缓存,以及76%和60%的两层GPUCPU缓存.

### 英文原摘要

Key-value (KV) caches impose substantial memory pressure on large language model serving systems, requiring cache eviction when capacity is insufficient. Existing mechanisms typically evict KV from the ends of cached sequences to preserve prefix sharing across requests. However, agent workloads repeatedly reuse long histories across successive turns. Recomputing the KV cache for tokens near the end of a sequence is substantially more expensive than for earlier tokens because their attention computation involves longer histories. To address this problem, we propose preserving shared prefixes and evicting the KV cache from the beginning of the remaining history while retaining the cached suffix. We build Penelope around this strategy by co-designing the eviction policy, KV recomputation, and unified GPU-CPU cache management. Returning requests reuse the KV cache retained in GPU or CPU memory and recompute only missing segments while preserving reuse of the cached suffix. We implement Penelope in SGLang and evaluate it on three Qwen3 model sizes using real agent traces. Compared with SGLang, Penelope reduces mean time to first token by up to 60% and job completion time by up to 37% with a GPU-only cache, and by up to 76% and 60% with a two-tier GPU-CPU cache.

## 6. 通过KV页面所有权加速多代理服务

> 英文原标题：CoKV: Accelerating Multi-Agent Serving with KV Page Ownership

- **作者：** Zezhou Wang、Chenxingyu Zhao、Xiangyu Gao、Arvind Krishnamurthy
- **来源/日期：** arXiv；2026-12-15；OpenAlex
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://arxiv.org/abs/2612.23532) · [PDF](https://arxiv.org/pdf/2612.23532)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 llm、llm serving、load balancing、gpu。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

编码代理是快速增长的LLM服务工作负载.每个代理多次在积累的环境中调用模型调用,重复使用大部分KVCache状态.服务实例通常通过数据平行关注来扩展吞吐量. 然而,每个数据平行级别都管理了私人KVCache,使得KVCache访问成本昂贵且不均:从主机内存或存储到GPU内存的前置加载仅限于单个PCIe链接,而跨级别加载往往导致缓存错失,并且通过更慢的内存层次. 随着所有排行在锁步中执行,KVCache加载延迟阻碍了整个实例,并迫使编程师与计算负载平衡交换缓存亲密性.我们介绍了CoKV,合作式KVCache,其中所有服务实例的数据平行排行共同管理KVCache. 它将前目录查找与页面存储分离:每个级别保持一致的前目录,而每个KV页面被分配给一个拥有者,将其存储在内存层次上,并将其加载到GPU扩展域 (例如NVLink) 进行快速重新分配. 这将所有GPU的PCIe带宽整合起来,每一个共享的前都存储一次,从而实现了无KVCache相关性约束的灵活请求负载平衡. 在八个服务GLM-5.3的NVIDIA B200GPU上,它实现了高达37%的预填吞吐量和低于SGLang HiCache和模拟LMCache的95个百分比的Time-to-First-Token (TTFT) 的5倍.

### 英文原摘要

Coding agents are a fast-growing LLM serving workload. Each agent repeatedly invokes model calls over an accumulating context reusing much of the KVCache state. Serving instances typically scale throughput through data-parallel attention. However, each data-parallel rank manages private KVCache, making KVCache access expensive and non-uniform: prefix loading from host memory or storage to GPU memory is limited to a single PCIe link, and cross-rank loading often leads to cache misses and goes through a slower memory tier. With all ranks executing in lockstep, KVCache loading delays stall the whole instance and force the scheduler to trade cache affinity against computation load balance. We present CoKV, cooperative KVCache, in which all data-parallel ranks of a serving instance jointly manage the KVCache. It decouples prefix directory lookup from page storage: every rank maintains the consistent prefix directory, while each KV page is assigned one owner that stores it across memory tiers and loads it to the GPU scale-up domain (e.g., NVLink) for fast redistribution. This pools the PCIe bandwidth of all GPUs, stores each shared prefix once, thus enabling flexible request load balancing without KVCache-affinity constraints. On eight NVIDIA B200 GPUs serving GLM-5.3 with real coding-agent traces, it achieves up to 37\% higher prefill throughput and 5x lower 95th-percentile Time-To-First-Token (TTFT) than SGLang HiCache and emulated LMCache.

## 7. 转移:异性SDN中服务器辅助后服务连续性的实验数据,源代码和性能评估

> 英文原标题：SHIFT: Experimental Data, Source Code and Performance Evaluation of Server-Assisted Post-Handover Service Continuity in Heterogeneous SDN

- **作者：** Sabih Khan Afridi
- **来源/日期：** Zenodo (CERN European Organization for Nuclear Research)；2026-12-15；OpenAlex
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.5281/zenodo.25233245) · [DOI](https://doi.org/10.5281/zenodo.25233245)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 generative ai、priority。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

这套数据集和补充软件支持题为"SHIFT:服务器辅助后转移服务连续性在异质软件定义网络中,流量表容量有限. SHIFT是一个服务器辅助的架构,旨在支持在异质软件定义网络 (SDN) 域之间转移后恢复授权用户服务的支持. 该架构结合了积极的政策收购,层次性检索,反应式存储库的丰富化,基于优先的流动规则组织和能力意识的安装. 存储的材料包括实验数据集,可用的源代码,配置文件,执行日志,流量表记录,统计分析和使用Minet,Open vSwitch,POX,Ryu和Python获得的性能评估结果.实验评估包括:转让后服务提供延迟.服务恢复和包探测性能.流量表容量和规则驱逐. 控制器内存消耗和存储库卸载. 同时的政策检索延迟和吞吐量.异质控制器政策收购和存储库重复使用.评估将SHIFT与反应性配置和控制器本地缓存基线进行比较. 这些材料提供用于支持对不同 SDN 环境中的服务器辅助服务提供的研究透明度,可复制性和进一步调查.实验使用合成工作负载和软件模拟的网络环境,而不是物理的TCAM硬件. 软件包包括可用的执行源快照和原始实验包,执行的快照无法使用.在软件开发,分析,文档化和可视化中使用了人工智能辅助的生成工具.作者负责验证存储的材料和报告的发现.

### 英文原摘要

This dataset and supplementary software support the research manuscript entitled “SHIFT: Server-assisted post-handover service continuity in heterogeneous software-defined networks with constrained flow-table capacity.” SHIFT is a server-assisted architecture designed to support the restoration of authorized user services following handover between heterogeneous Software-Defined Networking (SDN) domains. The architecture combines proactive policy acquisition, hierarchical retrieval, reactive repository enrichment, priority-based flow-rule organization, and capacity-aware installation. The deposited materials include experimental datasets, available source code, configuration files, execution logs, flow-table records, statistical analyses, and performance evaluation results obtained using Mininet, Open vSwitch, POX, Ryu, and Python. The experimental evaluation covers: Post-handover service provisioning latency. Service restoration and packet-probe performance. Flow-table capacity and rule eviction. Controller memory consumption and repository offloading. Concurrent policy retrieval latency and throughput. Heterogeneous-controller policy acquisition and repository reuse. The evaluation compares SHIFT with reactive provisioning and controller-local caching baselines. The materials are provided to support research transparency, reproducibility, and further investigation of server-assisted service provisioning in heterogeneous SDN environments. The experiments use synthetic workloads and software-emulated network environments rather than physical TCAM hardware. The software packages include available executed source snapshots and original experiment packages where executed snapshots are unavailable. Generative AI-assisted tools were used in software development, analysis, documentation, and visualization. The authors are responsible for validating the deposited materials and reported findings.

## 8. 缓存了解LLM路由器背后的争议泄漏

> 英文原标题：Contention Leakage Behind Cache-Aware LLM Routers

- **作者：** Mahdi Alizadeh、Mohammadali Khodabandehlou、Amirmahdi Namjoo、Mengyuan Li、Bhaskar Krishnamachari、Ramesh Govindan
- **来源/日期：** arXiv；2026-12-15；OpenAlex
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://arxiv.org/abs/2612.23842) · [PDF](https://arxiv.org/pdf/2612.23842)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 llm、llm inference、inference cluster。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大型LLM推理集群使用路由器来分配请求,并将其引导到可重复使用缓存前置的复制器.这些放置决策影响租户隔离,因为即使盐分离缓存状态,请求也可以对共享复制品进行竞争.我们介绍了RouteLeak,一个框架可以单独测试盐转发,复制品放置和时间泄漏. 在五个开源路由器中,缓存盐将缓存击中的识别降低到近乎偶然.纠纷仍然揭示了仅仅在文本上匹配的三个路由器背后的受害者活动.在一个控制的比较中,一个知名空间的路由键将受害者前的识别从100\%降低到12\% (10\%猜测). 我们的测试发现了执行错误,包括丢弃的聊天盐和路由键中缺失的字段.

### 英文原摘要

Large LLM inference clusters use routers to distribute requests and steer them to replicas that can reuse cached prefixes. These placement decisions affect tenant isolation because requests can contend on a shared replica even when salts separate their cached state. We present RouteLeak, a framework that separately tests salt forwarding, replica placement, and timing leakage. Across five open-source routers, cache salting reduced cache-hit identification to near chance. Contention still revealed victim activity behind three routers that matched on text alone. In a controlled comparison, a namespace-aware routing key reduced identification of the victim's prefix from 100\% to 12\% (10\% guessing). Our tests found implementation bugs, including dropped chat salts and missing fields in routing keys.

## 9. 生产人工智能的分布效果

> 英文原标题：Distributional Effect of Generative AI

- **作者：** Hyejin Park
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-15；SSRN/Crossref
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7786219) · [DOI](https://doi.org/10.2139/ssrn.7786219)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 generative ai、equilibrium。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

这篇论文通过人类专业软件工具交换的镜头来研究生成人工智能 (AI) 的劳动力市场后果.利用O*NET技术技能与Stack Overflow上的开发者互动的宇宙,我们根据2020年至2026年的标签投票数量构建了软件移动的职业级测量. 差异差异估计显示,在ChatGPT后,软件问答活动下降的职业出现了就业增长的显著下降:投票增长下降10个百分点相当于就业增长下降3.5个百分点. 高工资职业因人工智能产生更多的流离失所.在职业内,中位工资经历了温和的下降压力,上位工资急剧下降,下端工资显著上升.为了合理化这些模式,我们开发了人类-人工智能劳动分配的任务难度模型,其中人工智能在复杂问题上具有比较优势. 由于人工智能吸收了高难度的任务,工人重新分配时间来解决更容易的问题,而总的解决方案供应抑制了每个解决方案的平衡价格. 校准模型意味着,虽然生成人工智能几乎在所有职业中压缩了职业间的不平等,但它通过不成比例地针对高工资认知职业扩大了职业间的不平等,从而导致了整体工资不平等的适度净增长.

### 英文原摘要

This paper investigates the labor market consequences of generative Artificial Intelligence (AI) through the lens of human expertise exchange across specialized software tools. Utilizing the universe of developer interactions on Stack Overflow alongside O*NET Technology Skills, we construct occupation-level measures of software displacement based on tag vote counts from 2020 through 2026. Difference-indifferences estimates reveal that occupations experiencing steeper post-ChatGPT declines in software Q&A activity suffer significant reductions in employment growth-a ten-percentagepoint drop in vote growth corresponds to a 3.5 percentage point decline in employment growth. Furthermore, Generative AI has stronger effects on high-wage workers, both between and within occupations. High-wage occupations suffer more displacement from Generative AI. Within occupations, while median wages experienced modest downward pressure and upper-decile wages fell sharply, wages at the lower end rose significantly. To rationalize these patterns, we develop a task-difficulty model of human-AI division of labor in which Generative AI holds a comparative advantage in complex problems. As AI absorbs high-difficulty tasks, workers reallocate time toward easier problems while aggregate solution supply depresses the equilibrium price per solution. The calibrated model implies that while generative AI compresses within-occupation inequality across almost all occupations, it widens between-occupation disparities by disproportionately targeting high-wage cognitive professions, resulting in a modest net increase in overall wage inequality.

## 10. 管理竞争的人工智能能力:平台竞争和技术独占性

> 英文原标题：Governing Contested AI Capabilities: Platform Competition and Technology Exclusivity

- **作者：** Xin Weng、Oliver R. Wei、Tingliang Huang
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-15；SSRN/Crossref
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7788120) · [DOI](https://doi.org/10.2139/ssrn.7788120)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 generative ai、platform competition、analytical model。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

生成人工智能 (GenAI) 模型市场已成为关键的中间商, 分发可重复使用的人工智能模型,以支持下游创新和内容生成. 这些市场面临两个相互依存的战略决策:是否允许具有商业吸引力但社会争议的人工智能能力,如以成年为导向的模型,以及是否确保限制竞争对手访问可重复使用技术的独家安排. 基于与平台高管的采访和专有数据,我们开发了一种分析模型来研究平台治理选择和独占策略如何共同塑造平台竞争. 我们发现,限制性治理 (即禁止成人型人工智能模型) 尽管牺牲了允许性的吸引力 (允许成人型人工智能模型的需求优势), 在中期独占性支付中,即使任何平台都不采用独占性,治理差异也可以持续下去,因为转向对手的治理将引发昂贵的双边独占性.更大的技术重复使用 (例如,细调,适应,融合和量化现有模型) 和更强大的宽容吸引力可以最初促进,但最终破坏治理差异化. 在研究的环境下,降低允许平台收入的轻微外部监管可以使一个限制性平台保持技术优势,通过阻止其允许竞争对手也采用独占性. 在这种环境中,它也可以通过削弱限制性治理的独占性竞争来破坏治理差异化. 我们的发现揭示了人工智能能力的治理和技术独占性如何共同形成竞争优势,同时突出了外部监管的意想不到的后果.

### 英文原摘要

Generative AI (GenAI) model marketplaces have emerged as critical intermediaries, distributing reusable AI models that underpin downstream innovation and content generation. These marketplaces face two interdependent strategic decisions: whether to permit commercially attractive but socially contested AI capabilities, such as adult-oriented models, and whether to secure exclusive arrangements that limit rivals' access to reusable technologies. Drawing on interviews with platform executives and proprietary data, we develop an analytical model to examine how platform governance choices and exclusivity strategies jointly shape platform competition. We find that restrictive governance (i.e., prohibiting adult-oriented AI models) can be profitable despite sacrificing the permissive appeal (the demand advantage of permitting adult-oriented AI models), because it softens subsequent competition for technology exclusivity. At intermediate exclusivity payments, governance differentiation can persist even when neither platform adopts exclusivity, because switching to the rival's governance would trigger costly bilateral exclusivity. Greater technology reuse (e.g., fine-tune, adapt, merge, and quantize existing models) and stronger permissive appeal can each initially promote but eventually undermine governance differentiation. In the setting studied, mild external regulation that lowers permissive platforms' revenue can enable a restrictive platform to maintain a technological advantage by deterring its permissive rival from also adopting exclusivity. Within this setting, it can also undermine governance differentiation by weakening the exclusivity competition that motivates restrictive governance. Our findings reveal how governance of socially contested AI capabilities and technology exclusivity jointly shape competitive advantage, while highlighting the unintended consequences of external regulation.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
