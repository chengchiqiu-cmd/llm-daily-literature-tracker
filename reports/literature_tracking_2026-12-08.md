# 2026-12-08 LLM 服务系统每日文献简报

> 检索窗口：2026-12-07 至 2026-12-08（北京时间 / Asia/Shanghai）；本期确认 6 篇，其中直接 LLM 服务研究 6 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 多代理LLM服务的工作流程知情前状态规划

> 英文原标题：TOPAS: Workflow-Aware Prefix-State Scheduling for Multi-Agent LLM Serving

- **作者：** Hongqiu Ni、Han Tian、Chi Zhang、Guopeng Li、Haisheng Tan
- **来源/日期：** arXiv；首次发布 2026-08-26；最近更新 2026-12-07；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 12
- **链接：** [论文页](http://arxiv.org/abs/2608.25523v2) · [PDF](https://arxiv.org/pdf/2608.25523v2)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm serving、scheduling。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在多级工作流程中,现有程序员倾向于优先考虑即时的预先函数本地或整体工作流程进展.在多级工作流程中,现有程序员倾向于优先考虑即时的预先函数本地或整体工作流程进展. 然而,在共享的KV缓存预算下,单独优化任何目标可以通过下游延迟或频繁更换前来延长任务水平完成工作时间 (JCT).为了达到平衡,我们提出了TOPAS,一个任务导向前意识计划器,共同决定哪些代理先将保留在缓存中,并要求安排执行. TOPAS通过将每个任务最长剩余服务路径的预期减少与下游先重复使用的短期收益进行交易,并考虑先移动和先的成本. 为了防止饥饿,还包括了一个任务级老龄化机制. 我们在SGLang框架内实施TOPAS,并评估其3个合成DAG和两个MetaGPT软件开发工作流程的性能.与每个工作负载和指标的最佳绩效基线相比,TOPAS将合成工作负载的平均/p99JCT降低到39.8%/49.4%,而MetaGPT-SOP的平均JCT降低9.8%和MetaGPT-TL的平均/p99JCT降低22.0%/26.6%.

### 英文原摘要

Prefix caching introduces a fundamental tradeoff in multi-agent large language model (LLM) serving: retaining a long system-prompt key-value (KV) cache for an agent accelerates future calls, yet it reduces the GPU memory available for batching concurrent requests. In multi-stage workflows, existing schedulers tend to prioritize either immediate prefix locality or overall workflow progress. However, under a shared KV cache budget, optimizing either objective in isolation can prolong task-level job completion time (JCT) through downstream delays or frequent prefix replacement. To strike a balance, we propose TOPAS, a Task-Oriented Prefix-Aware Scheduler that jointly decides which agent prefixes to keep in the cache and which requests to schedule for execution. TOPAS scores candidate post-decision states by trading off the expected reduction in each task's longest remaining service path against the near-term benefit of downstream prefix reuse, accounting for the costs of prefix movement and preemption. A task-level aging mechanism is also incorporated to prevent starvation. We implement TOPAS within the SGLang framework and assess its performance on three synthetic DAGs and two MetaGPT software-development workflows. Compared with the best performing baseline for each workload and metric, TOPAS reduces the mean/p99 JCT by up to 39.8%/49.4% on the synthetic workloads, while lowering mean JCT by 9.8% on MetaGPT-SOP and mean/p99 JCT by 22.0%/26.6% on MetaGPT-TL.

## 2. 人工智能代币经济学:GPU,光学和CXL内存基础设施上LLM推理的跨层成本模型

> 英文原标题：AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure

- **作者：** Guang、Yuan、Qisheng、Yang
- **来源/日期：** arXiv；2026-12-07；arXiv
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.10291v1) · [PDF](https://arxiv.org/pdf/2612.10291v1)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、llm inference、generative ai。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

人工智能服务基础设施的投资是由于两个结果合理的:生产力产生的人工智能增加了经济和基础设施获得的回报.这两者都取决于代币价格,随着时间的推移,至少必须支付生产代币的成本.我们为大型语言模型推断模型进行模型. 我们的跨层分析模型将架构,系统和硬件层表达成一组步骤时间,吞吐量和成本方程,并从年薪资本,运营费用和利用量中提取每个代币的成本.基于DeepSeek的公布数据,它将DeepSeek-V3/R1生产部署的每GPU和每代币的吞吐量和成本复制在约7%内. 与其他十篇论文的十四个结果相比,它密切复制了KV量化,MLA吞吐量和CXL延迟结果,并且在收益取决于论文本身的基线的情况下偏差更多.在这个GPU基线上,我们添加了一个光学处理单元 (OPU),一个计算快速链接 (CXL) 存储池和处理接近存储 (PNM),并扫描他们的设计参数和成本输入.三个发现出现. 首先,每个代币的成本是资本密集的,主要是通过更充分地利用安装容量而降低:利用率,GPU价格和使用寿命与大多数硬件杆一样重要,最大的节省来自同步,预先存储和量化预先填充需求. 其次,每个扩展仅在解除工作负载的语境长度和同步性决定的绑定术语时具有成本效益:预填计算上的 OPU,预写缓存容量的 CXL 存储池,以及解码从池中读取选定的 KV 页面时解码带宽的 PNM. 第三,每个储存只包含一个设备门:OPU的电路效率,池的内存价格,以及PNM处理器可用的内存带宽.

### 英文原摘要

Investment in AI serving infrastructure is justified by two outcomes: the productivity generative AI adds to the economy and the return the infrastructure earns. Both depend on the token price, which over time must at least cover the cost of producing a token. We model that cost for large language model inference. Our cross-layer analytical model expresses the architecture, system, and hardware layers in one set of step-time, throughput, and cost equations, and derives cost per token from annuitized capital, operating expense, and utilization. Built from DeepSeek's published data, it reproduces the throughput per GPU and cost per token of the DeepSeek-V3/R1 production deployment within about 7%. Against fourteen results from ten other papers, it closely reproduces the KV-quantization, MLA throughput, and CXL latency results and deviates more where a gain depends on the paper's own baseline. On this GPU baseline, we add an optical processing unit (OPU), a Compute Express Link (CXL) memory pool, and processing-near-memory (PNM), and sweep their design parameters and the cost inputs. Three findings emerge. First, cost per token is capital-intensive and falls mainly through fuller use of installed capacity: utilization, GPU price, and service life matter as much as most hardware levers, and the largest savings come from concurrency, prefix caching, and sizing prefill to demand. Second, each extension is cost-effective only where it relieves the binding term, which the workload's context length and concurrency determine: the OPU on prefill compute, the CXL memory pool on prefix-cache capacity, and PNM on decode bandwidth when decode reads selected KV pages from the pool. Third, each saving holds only up to a device threshold: the OPU's circuit efficiency, the pool's memory price, and the memory bandwidth available to the PNM processor.

## 3. 代理需求曲线:当大型语言模型成为消费者时

> 英文原标题：Agentic Demand Curves: When Large Language Models Become Consumers

- **作者：** Manon Reusens、Sofie Goethals、Nathalie Dens、David Martens
- **来源/日期：** arXiv；2026-12-07；arXiv
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](http://arxiv.org/abs/2612.11150v1) · [PDF](https://arxiv.org/pdf/2612.11150v1)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 large language model、large language models、pricing。从摘要看，作者使用数据开展实证分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

随着人工智能代理人越来越多地代表消费者做出购买决策,需求不再仅仅由人类产生.当消费者选择被委托到大型语言模型 (LLM) 时,一类新的经济决策者进入市场,可能改变需求模式和市场结果. 通过使用来自Twin-2k-500数据集的40种产品的定价研究,我们用代理取代了2,058名受访者,并比较了整体和产品水平的需求曲线. 虽然之前的工作主要集中在人与代理的调整或个人代理的决策上,但缺乏对人与代理的替代下消费者市场如何变化的系统分析. 因此,我们分析了代理市场的需求形成和异质性在需求形成中的作用.为了特征化特定产品的需求,我们开发了一种分类学,将需求曲线归类为价格不变,非单调或单调. 我们发现,代理需求与人类需求有系统的区别,具有较高的购买率和更不合理的经济行为,其特征是对下坡需求的更大的违反行为. 分析后,我们单独分析了异质因素,如快速变化和模型选择,我们模拟了一个异质的代理市场,其中代理商部署了这些特征的组合. 最后,我们讨论了代理消费者对市场的潜在影响以及对营销人员,消费者和决策者的影响.

### 英文原摘要

As AI agents increasingly make purchasing decisions on behalf of consumers, demand is no longer generated solely by humans. When consumer choices are delegated to Large Language Models (LLMs), a new class of economic decision-makers enters the market, potentially altering demand patterns and market outcomes. Using a pricing study of 40 products from the Twin-2k-500 dataset, we replace 2,058 human respondents with agents and compare aggregate and product-level demand curves. While prior work primarily focuses on human-agent alignment or individual agent decisions, a systematic analysis of how consumer markets change under human-to-agent substitution is missing. Hence, we analyze demand formation in agentic markets and the role of heterogeneity in shaping demand. To characterize product-specific demand, we develop a taxonomy classifying demand curves as price-invariant, non-monotonic, or monotonic. We find that agentic demand differs systematically from human demand, exhibiting higher buy rates and more economically irrational behavior, characterized by larger violations of downward-sloping demand. After analyzing heterogeneous factors such as prompt variations and model choices individually, we simulate a heterogeneous agentic market where agents are deployed with combinations of these characteristics. Finally, we discuss the potential effect of agentic consumers on markets and the implications for marketers, consumers, and policymakers.

## 4. 里程碑定额资产估值 (MCAV) 模型:NAV为计算收入前股权的定价框架

> 英文原标题：Milestone Contingent Asset Valuation (MCAV) Model: A NAV anchored Framework for Calculating Pricing of Pre-Revenue Equities

- **作者：** Jeffry Diamond
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-07；SSRN/Crossref
- **分类：** Token 定价、订阅与额度套餐；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7794298) · [DOI](https://doi.org/10.2139/ssrn.7794298)

### 一两句话看懂

这篇论文关注“Token 定价、订阅与额度套餐”，重点涉及 generative ai、pricing。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

传统的股权估值模型,如折扣现金流 (DCF) 和戈登增长模型,依赖于股息流,积极的现金流或承诺后备,使它们适合已建立的实体. 然而,这些模型不适合前收入公司和初步创业公司. 本文介绍了 Milestone Contingent Asset Valuation (MCAV) 模型,这是一个分析框架,以使用净资产价值 (NAV) 作为资产资产资产资产资产资产资产资产资产资产资产资产资产. 因此,而不是产生静态单点估计,MCAV模型可以评估两个潜在状态 - - 实现或错过公司下一个重要里程碑 - -同时明确考虑潜在的股权稀释 (如果里程碑延迟或错过). 通过将上催化剂重定价和下跌倒退结果结合到底的NAV,该模型为资产负债表底值和里程碑调整的市场价格产生了透明的估值范围. 为机构分析师,交易员,风险投资者,金融教育人员和学生设计的MCAV应用程序和支持文件通过Github,Python和Streamlit向公众提供,以支持经验分析和课堂教学. 在这本作品的准备过程中,作者仅使用Google Gemini来协助编辑和格式化Python代码,并为白皮书起草最初的描述和格式化布局.本手稿的所有最终散文,定义和实质性文本都是由作者撰写和编辑的. 在使用该工具为代码辅助后,作者审查,测试和验证了所有代码和输出,并对第5.2小节和其他地方所述的出版物内容和附带应用程序承担全部责任.

### 英文原摘要

Traditional equity valuation models-such as Discounted Cash Flow (DCF) and the Gordon Growth Model-rely on dividend streams, positive cash flows, or committed backlog, making them suitable for established entities. However, those models are unsuitable for pre-revenue companies and early-stage startups. This paper introduces the Milestone Contingent Asset Valuation (MCAV) model, an analytical framework that prices pre-revenue equities around discrete operational catalysts (e.g., "milestones") using Net Asset Value (NAV) as a foundational balance-sheet anchor. Therefore, rather than producing a static single-point estimate, the MCAV model can evaluate two contingent states-achieving or missing the company's next material milestone-while simultaneously and explicitly accounting for potential equity dilution (if the milestone is delayed or missed). By anchoring both upside catalyst repricing and downside fallback outcomes to underlying NAV, the model generates a transparent valuation range for the balance-sheet floor value and milestone-adjusted market price. Designed for institutional analysts, traders, venture investors, finance educators and students, the MCAV app and supporting documents are publicly available via Github, Python, and Streamlit, to support empirical analysis and classroom instruction. Declaration of Generative AI and AI-Assisted Technologies in the Writing Process: This formula is an original creation of the author. During the preparation of this work, the author used Google Gemini solely to assist editing and formatting Python code for the accompanying software implementation and to draft initial descriptions and formatting layout for the white paper. All final prose, definitions, and substantive text of this manuscript, were written and edited by the author. After using this tool for code assistance, the author reviewed, tested, and verified all code and outputs, and takes full responsibility for the content of the publication and the accompanying applications set forth in sub-section 5.2 and elsewhere.

## 5. 在未测量的GPU上估计LLM推理服务的能量

> 英文原标题：Estimating the Energy of LLM Inference Services on Unmeasured GPUs

- **作者：** Mauricio Fadel Argerich、Jonathan Fürst、Marta Patiño-Martínez
- **来源/日期：** arXiv；2026-12-07；arXiv
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](http://arxiv.org/abs/2612.11374v1) · [PDF](https://arxiv.org/pdf/2612.11374v1)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 large language model、llm、llm inference、capacity。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

自主托管的大语言模型 (LLM) 服务的能源消耗取决于其GPU及其负载:当请求偶尔到来时,GPU的空功率,而不是每次请求的工作,决定了其整体能源消耗. 我们介绍了WattGPU+,它预测了平均功率抽取,代币间延迟 (ITL) 和从公共规格中在未见的GPU上使用LLM推断能力. 分析调整将预测转移到任何请求速度,批量大小,提示和输出长度,服务估计器将其转化为一个服务的能量和排放估计,符合ITU-T L.1801,以及GPU的效率排名.在60个LLM和8个GPU上,它预测了未见的GPU的平均功率,平均误差为15.4%,其ITL为7.9%. 在半合成服务中,以测量测试的参考能量来重复从Azure的生产请求率,WattGPU+估计每周的能量均值错误为11.0%,大约低于任何基线的三倍. 对于ITL限制下的GPU选择,它在78%的情况下选择了最节能的GPU,与最好的分析基线相等,超过了0.5%的时间,而5.7%.

### 英文原摘要

The energy consumption of a self-hosted large language model (LLM) service depends on its GPU and its load: when requests arrive sporadically, the idle power of the GPU, not the work per request, sets its overall energy consumption. Estimating it today requires measuring every candidate GPU at that load. We present WattGPU+, which predicts the mean power draw, inter-token latency (ITL), and serving capacity of LLM inference on unseen GPUs from public specifications. Analytical adjustments carry the predictions to any request rate, batch size, and prompt and output length, and a service estimator turns them into energy and emissions estimates of a service, in line with ITU-T L.1801, and into an efficiency ranking of GPUs. On 60 LLMs and 8 GPUs, it predicts the mean power of unseen GPUs with a 15.4% median error and their ITL with 7.9%. On semi-synthetic services that replay a week of production request rates from Azure, with reference energy from measured tests, WattGPU+ estimates the weekly energy with an 11.0% median error, about three times lower than any baseline. For GPU selection under ITL limits, it picks the most energy-efficient GPU in 78% of the cases, on par with the best analytical baseline, exceeding the limit in 0.5% of the time against 5.7%.

## 6. 多轮流LLM推理的路由和缓存:理论和实施

> 英文原标题：Routing and Cache Retention for Multi-Turn LLM Inference: Theory and Implementation

- **作者：** Sentao Miao、Tianjiao Nie、Yuan Zhou、Song Yuan、Yuanwei Lu、Yibo Zhu
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-07；SSRN/Crossref
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7754046) · [DOI](https://doi.org/10.2139/ssrn.7754046)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 large language model、llm、llm inference、capacity。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

多转 AI 代理执行大型语言模型 (LLM) 推理和外部工具调用的反复循环,将服务集群转化为动态资源分配问题,其中路由和关键值 (KV) 缓存保留共同控制在转换间的延误中重复使用前. 我们制定了这种系统的流动近似,并表明最佳的录取,路由和驱逐由计算和内存的最终点特定影子价格以及会议延续值所控制.基于这种结构,我们提出了一个不符号的最佳缓冲储备政策,通过使用消失的容量比例吸收 stochastic波动. 为了处理异步到达,延迟负载报告和生产集群中的引擎本地内存管理, 我们将这些原则转化为一个名为 PARK 的实用控制器, 在实际的GPU集群实验中,在多轮软件工程代理基准 (SWE和Terminal-Bench) 上使用了197亿参数的专家混合模型, 在16个H200GPU上, PARK在转型密集型SWE轨道上将输出吞吐量提高24.2%比最强的基线 (336.9%比圆) 和在产生密集型终端-道上增长40.0%比最强的基线 (63.3%比圆). 控制的单次复制式排放显示,我们的保留指数单独从13.26%降低了预先预先代币损失到2.17%并增加了最近最少使用 (LRU) 排放量的36.7%的吞吐量,而128-GPU扩展实验维持了50,789至67,363个输出代币/秒在16个复制式中,预先代币缓存击中率为91.3%至97.4%.

### 英文原摘要

Multi-turn AI agents execute iterative loops of large language model (LLM) inference and external tool calls, transforming cluster serving into a dynamic resource-allocation problem where routing and key-value (KV) cache retention jointly govern prefix reuse across inter-turn delays. We formulate a fluid approximation of this system and show that optimal admission, routing, and eviction are governed by endpoint-specific shadow prices for computation and memory together with session continuation values. Building on this structure, we propose an asymptotically optimal buffer-reserve policy that absorbs stochastic fluctuations using a vanishing share of capacity. To handle asynchronous arrivals, delayed load reports, and engine-local memory management in production clusters, we translate these principles into a practical controller named PARK, which pairs online projected subgradient price updates and one-turn migration lookahead with a local KV retention index ranked by expected reuse value per byte-epoch. In real GPU cluster experiments serving a 197-billion-parameter mixture-of-experts model on multi-turn software-engineering agent benchmarks (SWE and Terminal-Bench), PARK outperforms all five load-balancing and prefix-aware baselines across contrasting traffic regimes. On 16 H200 GPUs, PARK raises output throughput by 24.2% over the strongest baseline (336.9% over round robin) on turn-intensive SWE trajectories and by 40.0% over the strongest baseline (63.3% over round robin) on generation-intensive Terminal-Bench trajectories. Controlled single-replica ablations show that our retention index alone cuts prior-prefix token loss from 13.26% to 2.17% and increases throughput by 36.7% over least-recently-used (LRU) eviction, while 128-GPU scale-up experiments sustain 50,789 to 67,363 output tokens/s across 16 replicas with prefix cache hit rates of 91.3% to 97.4%.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
