# 2026-12-09 LLM 服务系统每日文献简报

> 检索窗口：2026-12-08 至 2026-12-09（北京时间 / Asia/Shanghai）；本期确认 7 篇，其中直接 LLM 服务研究 7 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. dLLMSlice:弹性SM分区和防层刷新用于扩散的LLM服务

> 英文原标题：dLLMSlice: Elastic SM Partitioning and Layer-Preemptible Refresh for Diffusion LLM Serving

- **作者：** Mona Moghadampanah、Adib Rezaei Shahmirzadi、Farhana Amin、Dimitrios S. Nikolopoulos
- **来源/日期：** arXiv；2026-12-08；arXiv
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 15
- **链接：** [论文页](http://arxiv.org/abs/2612.13541v1) · [PDF](https://arxiv.org/pdf/2612.13541v1)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、large language models、llm、llm serving。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

扩散大语言模型 (dLLM) 通过循环代币改进生成文本.通过区块式关键值 (KV) 缓存,推断在昂贵的全文本更新操作和轻量重复使用步骤之间交替.现有服务系统在这些阶段之间暂时共享GPU,导致重复使用滞后长时间的更新. 空间隔离减轻阻塞,但不可避免的Refresh执行限制了空置资源回收并延迟了更高优先级的Refresh. 我们介绍了dLLMSlice,一个服务系统,可以在Refresh和Reuse之间共享弹性空间GPU. 它的关键机制,LayerRefresh,同时执行Refresh一个变压器层,在没有重新计算完成的层的情况下实现预先处理和流媒体多处理器 (SM) 的重新分配.任何阶段都可以恢复空置的SM.一个工作意识的计划器通过估计出口区块中的剩余工作来优先更新,并以等待为基础的优先推广. 在NVIDIA A100上,我们评估了LLaDA-8B和Dream-7B在三个工作负载上,以及LLaDA-8B在L40S上.在80%的延迟服务水平目标 (SLO) 实现时,dLLMSlice在A100上增加了7-30%的服务容量,在L40S上增加了5-30%,在工作意识的Sangam上增加了30%的服务容量. 在A100上的高负载下,Goodput在Sangam上提高了15-45%,两个工作负载上尾延迟增加了最多3%和长文本总结,可通过调整优先推广降低19%.层次执行不会引入额外的近似,在孤立的Refresh测量中最多造成0.2%的 Overhead,并在验证运行中产生比特式相同的logits. 通过增加每个GPU的服务容量,dLLMSlice可以将高性能计算 (HPC) 设施的GPU需求降低至23%,与Sangam相比,假设在独立的服务复制中进行线性扩展.

### 英文原摘要

Diffusion large language models (dLLMs) generate text through iterative token refinement. With block-wise key-value (KV) caching, inference alternates between expensive full-context Refresh operations and lightweight Reuse steps. Existing serving systems share a GPU temporally between these phases, causing Reuse to stall behind long Refreshes. Spatial isolation mitigates blocking, but non-preemptible Refresh execution limits idle resource reclamation and delays higher-priority Refreshes. We present dLLMSlice, a serving system enabling elastic spatial GPU sharing between Refresh and Reuse. Its key mechanism, LayerRefresh, executes Refresh one Transformer layer at a time, enabling preemption and streaming multiprocessor (SM) reallocation without recomputing completed layers. Either phase can reclaim idle SMs. A work-aware scheduler prioritizes Refreshes by estimated remaining work across output blocks, with wait-based priority promotion. We evaluate LLaDA-8B and Dream-7B across three workloads on an NVIDIA A100, and LLaDA-8B on an L40S. At 80% latency service-level objective (SLO) attainment, dLLMSlice increases serving capacity over Sangam by 7-30% on the A100 and 5-30% on the L40S, and by up to 30% over work-aware Sangam. Under high load on the A100, goodput improves by 15-45% over Sangam, with tail-latency increases of at most 3% on two workloads and up to 19% on long-context summarization, reducible by tuning priority promotion. Layer-granular execution introduces no additional approximations, incurs at most 0.2% overhead in isolated Refresh measurements, and produces bitwise-identical logits in verification runs. By increasing serving capacity per GPU, dLLMSlice can reduce GPU requirements for high-performance computing (HPC) facilities by up to 23% compared with Sangam, assuming linear scaling across independent serving replicas.

## 2. 在统一内存平台上制定截止日期和新鲜度知情的LLM计划

> 英文原标题：EdgePace: Deadline- and Freshness-Aware LLM Scheduling on Unified-Memory Platforms

- **作者：** Teng Mei、Chengxuan Pei、Weijun Wang、Jie Wu、Marco Canini、Yunming Xiao
- **来源/日期：** arXiv；首次发布 2026-10-27；最近更新 2026-12-08；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 13
- **链接：** [论文页](http://arxiv.org/abs/2610.37307v2) · [PDF](https://arxiv.org/pdf/2610.37307v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、llm inference。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

边缘设备越来越多地将大型语言模型 (LLM) 与连续传感器处理任务一起运行在双速反循环中:前台任务必须在紧缩的截止日期内处理观测,而在这些观测保持新鲜的情况下,LLM输出必须到达.由于CPU和加速器共享统一内存带宽,同时的LLM推断可以延迟前台任务超过其截止日期,即使有备用计算. 然而,总带宽是当前任务停滞时的糟糕指标, 暂停推断可以延伸请求到更多传感器框架中并延迟其输出超过新鲜度截止日期. 我们介绍了EdgePace,一个具有带宽意识的运行时间,它将安全的悬挂点插入在预填和解码中,以低成本监测前景内存需求和摊位, 在OnePlus13和Jetson的3个平台上通过多摄像头处理和机器人跟踪进行评估,EdgePace在未经管理的推断上减少了24.1%-96.1%的前景截止日期错误,同时保留了64.9%-98.5%的吞吐量,所有输出都符合新鲜度截止日期. 与匹配Llama-3.1-8B模型的最先进的调度器相比,EdgePace在三个平台上始终实现更大的相对错误减少和任务质量增长,同时避免间歇性工作负载下回归.

### 英文原摘要

Edge devices increasingly co-run large language models (LLMs) with continuous sensor-processing tasks in a two-rate feedback loop: foreground tasks must process observations by tight deadlines, and LLM outputs must arrive while those observations remain fresh. Because CPUs and accelerators share unified-memory bandwidth, concurrent LLM inference can delay foreground tasks past their deadlines even with spare compute. Yet, aggregate bandwidth is a poor indicator of when foreground tasks are stalled, and pausing inference can stretch a request across more sensor frames and delay its output past the freshness deadline. We present EdgePace, a bandwidth-aware runtime that inserts safe suspension points across prefill and decode, monitors foreground memory demand and stalls at low cost, and schedules inference by contention risk, deadline slack, and output freshness. Evaluated on a OnePlus 13 and three Jetson platforms over multi-camera processing and robotic tracking, EdgePace reduces foreground deadline misses by 24.1%--96.1% over unmanaged inference while retaining 64.9%--98.5% of throughput, with all outputs meeting freshness deadlines. Compared against state-of-the-art scheduler on a matched Llama-3.1-8B model, EdgePace consistently achieves larger relative miss reductions and task-quality gains across three platforms while avoiding regressions under intermittent workloads.

## 3. HetRL:对异性加速器和网络的LLM有效增强学习

> 英文原标题：HetRL: Efficient Reinforcement Learning for LLMs across Heterogeneous Accelerators and Networks

- **作者：** Yongjun He、Zhenkun Cai、Shuai Zhang、Boran Han、Xiyuan Zhang、Jiading Gai、Haozheng Fan、Yida Wang 等
- **来源/日期：** arXiv；首次发布 2025-12-13；最近更新 2026-12-08；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 11
- **链接：** [论文页](http://arxiv.org/abs/2512.12476v3) · [PDF](https://arxiv.org/pdf/2512.12476v3)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、scheduling。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

随着大型语言模型 (LLM) 继续扩大规模,新加速器更频繁地发布,在异质环境中,对LLM后培训的需求不断增加,以充分利用不同世代和供应商之间的未充分利用的加速器,从而缓解在单个可用区内的同质高端GPU的短缺. 然而,在这些计算资源上实现高性能强化学习 (RL) 培训仍然是挑战性的,因为工作流涉及多种模型和任务,具有复杂的计算和数据依赖性.此外,现有的通信图书馆无法提供来自不同供应商的加速器之间的高效数据传输的统一解决方案. 在本文中,我们介绍了 HetRL,一个分布式系统,用于高效的RL培训, HetRL将RL培训规划在异质环境中作为一个有限的联合优化问题,并为解决这个问题提供两种互补方法: (1) 一个有效地识别接近最佳解决方案的混合规划算法,以及 (2) 一个基于整数线性编程 (ILP) 的规划算法,以获得最佳解决方案,从而实现解决方案之间的灵活交易. 优化和效率. 为了实现跨供应商加速器通信,我们介绍了HetComm,一个通讯库,通过抽象底层硬件配置和管理来提供统一的解决方案,并通过设备直接的RDMA实现高性能. 我们的广泛评估,在定制人工智能芯片上消耗了20000个GPU小时和5000个加速器小时,显示HetRL实现了最先进的系统的吞吐量高达10.76倍,

### 英文原摘要

As large language models (LLMs) continue to scale and new accelerators are released even more frequently, there is an increasing demand for LLM post-training in heterogeneous environments to fully leverage underutilized accelerators across generations and vendors, thereby alleviating the shortage of homogeneous high-end GPUs within a single availability zone. However, achieving high-performance reinforcement learning (RL) training for LLMs on such computing resources remains challenging, as the workflow involves multiple models and tasks with complex computational and data dependencies. In addition, existing communication libraries fail to provide a unified solution for efficient data transfer between accelerators from different vendors. In this paper, we present HetRL, a distributed system for efficient RL training in infrastructures with heterogeneous accelerators and networks. HetRL formulates RL training scheduling in heterogeneous environments as a constrained joint optimization problem and provides two complementary approaches for addressing this problem: (1) a hybrid scheduling algorithm that efficiently identifies near-optimal solutions, and (2) an integer linear programming (ILP)-based scheduling algorithm that obtains optimal solutions, enabling flexible trade-offs between solution optimality and efficiency. To enable cross-vendor accelerator communication, we present HetComm, a communication library that provides a unified solution by abstracting away underlying hardware configuration and management and achieves high performance through device-direct RDMA. Our extensive evaluation, consuming 20,000 GPU-hours and 5,000 accelerator-hours on custom AI chips, shows that HetRL achieves up to 10.76x the throughput of state-of-the-art systems, with average speedups of 3.2x over verl and 1.73x over StreamRL across a wide range of workloads and settings.

## 4. 通过有限机构重新考虑基于LLM的网络脆弱性扫描

> 英文原标题：Rethinking LLM-based Web Vulnerability Scanning with Bounded Agency

- **作者：** Gianluca De Stefano、Aleksei Stafeev、Prerak Mittal、Tim Recktenwald、Davide Bombelli、Andrea Lanzi、Giancarlo Pellegrino
- **来源/日期：** arXiv；2026-12-08；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.13578v1) · [PDF](https://arxiv.org/pdf/2612.13578v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、large language models、llm、scheduling。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

网络漏洞扫描仪无法在它从来没有访问的功能中找到缺陷.在当今的网络应用中,许多安全关键行为都背后的多步骤,依赖于状态的交互,自动化工具无法可靠地导航,因为传统的爬虫策略经常崩. 大型语言模型可以推论特定应用程序的功能和使用方式,但将这种能力转化为一个工作扫描仪意味着将这种推理结合三个任务:找到工作流程,在执行失败时恢复,并以知情的方式检测漏洞. 我们介绍了基于应用程序工作流程构建的LLM驱动扫描仪Scannolo,旨在故意限制模型的自主性.基于LLM的组件仅用于依赖应用语义的判断,而整个扫描的编程则依赖于明确的控制逻辑. 一个组件提出了应用程序支持的工作流程,第二个选择执行它们所需的浏览器操作,第三个判断每个执行的结果.一个中央扫描循环结合了他们的决定并处理安排,状态管理,恢复,执行跟踪记录和漏洞测试. 我们的评估将Scannolo与来自商业,开源和学术来源的10个经典扫描仪以及两种代理透测试工具进行比较, 斯坎诺比所有竞争对手都更彻底地探索:它在11个实例中在代码和表格覆盖中排名第一,比任何其他工具都能达到更为知名的脆弱端点,并且比第二位获得者更能找到24.62%的独特形式.在所有扫描仪中报告的73个确诊正确结果中,斯坎诺占49个;其中13个是以前未知的漏洞,其他工具没有检测到34个.

### 英文原摘要

A web vulnerability scanner cannot find flaws in functionality it never visits. In today's web applications, much of the security-critical behavior sits behind multi-step, state-dependent interactions that automated tools fail to navigate reliably, as traditional crawling strategies frequently break down on them. Large language models can reason about what a particular application does and how it is meant to be used, but turning that ability into a working scanner means tying such reasoning together across three tasks: finding workflows, recovering when their execution fails, and testing for vulnerabilities in a state-aware manner. We introduce Scannolo, an LLM-driven scanner built around application workflows, designed to deliberately limit the model's autonomy. LLM-based components are consulted only for judgments that depend on application semantics, whereas orchestration of the scan as a whole stays in explicit control logic. One component proposes workflows the application supports, a second chooses the browser actions needed to carry them out, and a third judges the outcome of each execution. A central scan loop combines their decisions and handles scheduling, state management, recovery, execution trace recording, and vulnerability testing. Our evaluation compares Scannolo with 10 classical scanners drawn from commercial, open-source, and academic sources, as well as two agentic penetration-testing tools, on 17 instances of 8 real-world web applications. Scannolo explores more thoroughly than every competitor: it places first in both code and form coverage on 11 instances, reaches more known vulnerable endpoints than any other tool, and finds 24.62% more unique forms than the runner-up. Of the 73 confirmed true positives reported across all scanners, Scannolo accounts for 49; 13 of these are previously unknown vulnerabilities, and 34 were detected by no other tool.

## 5. 从手到算法:思维与行为的分离和从物理劳动到人工智能的经济价值迁移

> 英文原标题：From Hand to Algorithm: The Separation of Thinking and Doing and the Migration of Economic Value from Physical Labor to AI Contents

- **作者：** Abdur Raquib Sami
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-08；SSRN/Crossref
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7766318) · [DOI](https://doi.org/10.2139/ssrn.7766318)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 generative ai、pricing。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在工业革命之前,在农业,工会贸易和当地工艺中占主导地位的生产方式依赖于个体工人的统一劳动,其中精神概念和身体执行是不可分离的. 正如"阿卜杜勒·拉赫曼·伊卜努·哈尔杜恩"十四世纪政治经济 (Al-Muqaddimah) 所阐述的那样,人类有目的的行动通过一个电路循环运作,其中"行动的开始是思想的终结,思想的开始是行动的终结. 从执行 (物理或程序性任务执行) 开始. 每个时代的分离都受到技术工作的基本转变的推动:从生物人体和手工工具到纸张官僚主义和标准化管理,随后到数字计算机和企业软件,现在到生成人工智能和神经网络. 它的核心论文认为,通过GDP股份,生产率租金和相对工资溢价来衡量的经济价值系统地集中在通过最新和计算最强大的技术介质完成的任务中. 工业化机械化了物理劳动,而纸张官僚主义和泰勒主义科学管理在管理部门内集中了概念和协调.数字革命自动化了例行行政工作流程,除了中等技能的文职员工就业,并集中了抽象,非例行符号分析中的工资溢价. 今天,生成人工智能和大规模概率模型直接针对以前被认为对自动化具有抵抗力的认知任务,包括分析推理,草稿,编程和合成,潜在地压缩了组织技能和工资差异. 这项研究批判性地评估了价值梯度框架与稀缺重新排列假设. 基于互补因素经济学,莫拉维克悖论和莫尔的成本疾病,这种反框架提出,因为人工智能将认知预测商品化并将符号执行的边际成本降低到零,经济价值和定价权力可能转向相对不可自动的瓶:依赖环境的人类判断,伦理责任,人际参与和物理 在不结构化的环境中进行下载. 此外,这项研究基于伊本·哈尔杜恩 (Ibn Khaldūn) 的文明老龄化理论 ( kharāb al-umrān) 调查了当越来越抽象的官僚和技术超层结构脱离物质生产时出现的社会技术脆弱性. 它探讨了概念与执行的逐步分离是否同时产生机构依赖,实际知识的侵蚀和系统脆弱性,尽管产生生产力增长. 最后,该论文研究了国内生产总值的局限性,作为数字经济和人工智能驱动的经济体经济价值和福利的衡量标准, 它调查了记录的经济产量,生产力增长和未经测量的消费者余之间的差异,质疑传统国家会计是否充分捕捉价值创造的技术转型. 该研究通过提出一个长期的经济计学研究议程,该议程将"工作环境"作为宏观经济生产理论中明确的分析类别纳入. 通过整合历史政治经济,劳动经济,技术进化和伊本·哈尔杜尼文明理论,研究旨在建立全面的框架来理解经济价值的重新分配,人类劳动的转型和人工智能的结构性后果.

### 英文原摘要

Prior to the Industrial Revolution, dominant modes of production across agriculture, guild trades, and local craftsmanship relied on the unified labor of the individual worker, wherein mental conception and physical execution were inseparable. As articulated in ‘Abd al-Raḥmān Ibn Khaldūn’s fourteenth-century political economy ( Al-Muqaddimah ), human purposeful action operated through a teleological loop in which “the beginning of action is the end of thought, and the beginning of thought is the end of action.” This study examines the long-term structural transformation of work as a progressive institutional separation of conception (planning, calculation, and design) from execution (physical or programmatic task performance). Each epochal separation has been driven by a fundamental shift in the technological medium of work: from the biological human body and hand tools to paper bureaucracy and standardized management, subsequently to digital computers and enterprise software, and now to generative artificial intelligence and neural networks. To explain this historical evolution, the study introduces the Value Ladder Framework . Its central thesis posits that economic value—measured through GDP shares, productivity rents, and relative wage premiums—systematically concentrates within tasks performed through the newest and most computationally powerful technological medium. Meanwhile, labor dependent on superseded media experiences structural commoditization, deskilling, and relative wage stagnation. Industrialization mechanized physical labor, while paper bureaucracy and Taylorist scientific management centralized conception and coordination within managerial departments. The digital revolution automated routine administrative workflows, hollowed out middle-skill clerical employment, and concentrated wage premiums in abstract, non-routine symbolic analysis. Today, generative AI and large-scale probabilistic models directly target cognitive tasks previously considered resistant to automation, including analytical reasoning, drafting, programming, and synthesis, potentially compressing organizational skill and wage differentials. The study critically evaluates the Value Ladder Framework against the Scarcity Realignment Hypothesis . Drawing on complementary factor economics, Moravec’s paradox, and Baumol’s cost disease, this counter-framework proposes that as AI commoditizes cognitive prediction and reduces the marginal cost of symbolic execution toward zero, economic value and pricing power may shift toward relatively non-automatable bottlenecks: context-dependent human judgment, ethical accountability, interpersonal engagement, and physical craftsmanship within unstructured environments. Furthermore, drawing on Ibn Khaldūn’s theory of civilizational senescence ( kharāb al-‘umrān ), the study investigates the socio-technical fragility that emerges when increasingly abstract bureaucratic and technological superstructures become disconnected from material production. It explores whether the progressive separation of conception from execution, despite generating productivity gains, simultaneously creates institutional dependency, erosion of practical knowledge, and systemic vulnerability. Finally, the paper examines the limitations of Gross Domestic Product as a measure of economic value and welfare in digital and AI-driven economies characterized by near-zero marginal reproduction costs. It investigates the divergence between recorded economic output, productivity gains, and unmeasured consumer surplus, questioning whether conventional national accounting adequately captures technological transformations in value creation. The study concludes by proposing a long-run econometric research agenda that incorporates the “medium of work” as an explicit analytical category within macroeconomic production theory. By integrating historical political economy, labor economics, technological evolution, and Ibn Khaldūnian civilizational theory, the research seeks to establish a comprehensive framework for understanding the redistribution of economic value, the transformation of human labor, and the structural consequences of artificial intelligence.

## 6. 认证:在独立实施中进行比特认同LLM推理的认证轮

> 英文原标题：Certunda: Certified Rounding for Bit-Identical LLM Inference Across Independent Implementations

- **作者：** Yunqi Zhang、Vassil Dimitrov、Shaileshh Bojja Venkatakrishnan、Shayan Hamidi Dehshali
- **来源/日期：** arXiv；2026-12-08；arXiv
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 7
- **链接：** [论文页](http://arxiv.org/abs/2612.12468v1) · [PDF](https://arxiv.org/pdf/2612.12468v1)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 large language model、llm、llm inference、gpu。从摘要看，作者围绕摘要中的研究对象展开分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

大型语言模型 (LLM) 系统的组件应该计算相同的函数,而不是:重新编写强化学习 (RL) 推广的训练引擎与生成它们的推断引擎不同的日志概率,来自不同供应商和几代的GPU提供不同的输出,审计人员无法辨别调整和错误从数字噪音. 实现在不同的顺序中添加相同的产品,并将 BF16 圆化偶尔将最后位差异转化为不同的存储值.现有修正,如确定性,批量变化内核,使每个组件都以相同的顺序运行相同的内核,从而将协议与一个实现联系在一起.我们指定结果. 在正确的圆结推断下,每个存储的值都是其操作的确切结果,一次圆结,因此任何两个合规的实现都会产生相同的位,不管它们的内核,批量,并行性或GPU.准确的计算是缓慢的,但今天的FP32结果几乎总是正确的圆结. 认证的圆化保持快速的子核心算术,证明大多数输出都通过验证的硬件模型进行了严格的错误结合,并重新计算了其余.为了注意,一个整数基-2运行最大使FlashAttention的BF16概率独立于. 随着Certunda的实现,整个Llama-3.1-8B-Instruct模型在NVIDIA H100和AMD MI300X的批量大小,度平行度和解码模式中提供了相同的比特,并且只有2-8%的线性层输出被重新计算.我们在MI300X生成的RL推广并在H100上恢复的RL推广在每个日志概率上一致,而vLLM和 Hugging Face在90%以上的代币上不同. 在小批量解码中,认证成本为1.6-2.2倍与没有相同的内核,并且对于更大的批量来说,认证的圆化速度比精确的积累快6-144倍.

### 英文原摘要

Components of large language model (LLM) systems that should compute the same function do not: a training engine that rescores reinforcement learning (RL) rollouts gets different log-probabilities than the inference engine that generated them, GPUs from different vendors and generations give different outputs, and auditors cannot tell tampering and bugs from numerical noise. Implementations add the same products in different orders, and rounding to BF16 occasionally turns a last-bit difference into a different stored value. Existing fixes, such as deterministic, batch-invariant kernels, make every component run the same kernels in the same order, which ties agreement to one implementation. We specify the result instead. Under correctly rounded inference, every stored value is the exact result of its operation, rounded once, so any two compliant implementations produce identical bits, whatever their kernels, batching, parallelism, or GPU. Exact computation is slow, but today's FP32 results almost always round correctly already. Certified rounding keeps fast tensor-core arithmetic, proves most outputs correctly rounded with a rigorous error bound from a validated hardware model, and recomputes the rest. For attention, an integer base-2 running maximum makes FlashAttention's BF16 probabilities independent of tiling. With Certunda, our implementation, the whole Llama-3.1-8B-Instruct model gives the same bits on NVIDIA H100 and AMD MI300X across batch sizes, tensor-parallel degrees, and decoding modes, and only 2-8% of linear-layer outputs are recomputed. Our RL rollouts generated on MI300X and rescored on H100 agree on every log-probability, while vLLM and Hugging Face differ on more than 90% of tokens. In small-batch decoding, certification costs 1.6-2.2x the same kernel without it, and with FP64 matrix units for larger batches, certified rounding is 6-144x faster than exact accumulation.

## 7. 在价格上是真实的,以词语为基础:为LLM广告提供证据的文本拍卖

> 英文原标题：Truthful in Price, Grounded in Words: Proof-Carrying Context Auctions for LLM Advertising

- **作者：** Arden Vale、Mira Hollis
- **来源/日期：** arXiv；2026-12-08；arXiv
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 7
- **链接：** [论文页](http://arxiv.org/abs/2612.12337v1) · [PDF](https://arxiv.org/pdf/2612.12337v1)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 llm、auction。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在一些广告模式中,广告商提交货币报价和自然语言背景暗示,这些暗示影响了搜索和排名. 在质量权重的二价拍卖中,在没有改变真实的点击概率的情况下,提高预测相关性可以增加广告商的获胜机会,降低其关键价格.我们称之为"语义竞标". 然后我们提出 \emph{Proof-Carrying Context Auctions} (\PCCA),广告商将目标索赔链接到预先承诺的产品库.平台独立于报价验证和定制索赔,使用较低的信任相关度分数排名广告,收取关键价格,随机审核接受索赔. 我们建立了基于这个处理,审计威条件和根据校准的分数绑定的福利条件的尺度竞价真实性. 从公共LLMAdBench数据的1,548个比较记录的压力测试说明了操纵提示的动机. 在相同的卡/提示权重下,复制用户查询将目标获利率从TF-IDF的12.5%提高到95.5%,TF-IDF的12.2%提高到91.9%,BGE小字符的7.7%提高到18.7%.仅提供承诺证据的评分消除了这种基于措辞的收益.我们还描述了CHO-Guard,这是竞争中评估地面提示的基准. 这些结果表明,拍卖设计必须考虑到广告商对语言和价格的控制.

### 英文原摘要

In some large-language-model advertising systems, advertisers submit both a monetary bid and natural-language context hints that influence retrieval and ranking. Truthfulness in the bid alone leaves an incentive to manipulate these hints. In a quality-weighted second-price auction, raising predicted relevance without changing true click probability can increase an advertiser's chance of winning and lower its critical price. We call this \emph{semantic bidding}. We formalize the problem and identify a failure of semantic strategyproofness when equivalent descriptions of the same type yield different payoffs. We then propose \emph{Proof-Carrying Context Auctions} (\PCCA), in which advertisers link targeting claims to a precommitted product corpus. The platform verifies and canonicalizes the claims independently of bids, ranks ads using lower-confidence relevance scores, charges critical prices, and audits accepted claims at random. We establish scalar-bid truthfulness conditional on this processing, an audit deterrence condition, and a welfare bound under calibrated scores. A stress test on 1,548 comparison records from public LLMAdBench data illustrates the incentive to manipulate hints. At equal card/hint weights, copying the user query raises target win rate from 12.5\% to 95.5\% for word TF--IDF, from 12.2\% to 91.9\% for character TF--IDF, and from 7.7\% to 18.7\% for BGE-small. Scoring only committed evidence removes this wording-based gain by construction. We also describe \textsc{CHO-Guard}, a benchmark for evaluating grounded hints under competition. These results show why auction design must account for advertiser control over language as well as price.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
