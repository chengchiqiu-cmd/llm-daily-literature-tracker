# 2026-12-18 LLM 服务系统每日文献简报

> 检索窗口：2026-12-17 至 2026-12-18（北京时间 / Asia/Shanghai）；本期确认 2 篇，其中直接 LLM 服务研究 2 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 创造性人工智能获取和人才选择不平等

> 英文原标题：Generative AI Access and Inequality in Talent Selection

- **作者：** Cheng Li、Huangxing Mao、Wenke Wu
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-17；SSRN/Crossref
- **分类：** 平台经济、市场设计与竞争；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7790098) · [DOI](https://doi.org/10.2139/ssrn.7790098)

### 一两句话看懂

这篇论文关注“平台经济、市场设计与竞争”，重点涉及 generative ai、equilibrium。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

我们开发了一个人才选择模型,其中候选人在能力和人工智能使用成本上有所不同,一个评价者使用硬信号和软信号来测试候选人.在基线模型中,人工智能增加了低能力候选人产生有利的软信号的可能性. 保持选择规则是固定的,人工智能使用成本较低鼓励人工智能采用并削弱信号信誉,从而导致更严格的选.因此,改善不利候选人的人工智能访问的政策可以缩小人工智能访问差距,同时扩大现有的高能力选择差距. 相比之下,优惠待遇降低了弱势候选人的选择门,并增加了他们的选择概率,尽管鼓励更多的人工智能采用. 扩展表明,当高能力候选人也从人工智能中受益时,提高人工智能访问对高能力选择的不利影响可以持续下去,并且当选择门在具有约束力的能力限制下内在调整时,这种影响仍然存在.

### 英文原摘要

We develop a model of talent selection in which candidates differ in ability and AI-use costs, and an evaluator screens candidates using a hard signal and a soft signal that can be improved by generative AI. In the baseline model, AI increases the probability that low-ability candidates produce favorable soft signals. Holding the selection rule fixed, lower AI-use costs encourage AI adoption and weaken signal credibility, inducing stricter screening in equilibrium. Consequently, policies that improve AI access for disadvantaged candidates can narrow the AI-access gap while widening an existing high-ability selection gap. By contrast, preferential treatment lowers the selection threshold for disadvantaged candidates and increases their selection probabilities despite encouraging additional AI adoption. Extensions show that the adverse effect of improved AI access on high-ability selection can persist when high-ability candidates also benefit from AI, and that this effect remains when the selection threshold adjusts endogenously under a binding capacity constraint.

## 2. 服务循环内部探测:连续批量LLM推理的激活探测

> 英文原标题：Probing Inside the Serving Loop: Activation Probes for Continuously Batched LLM Inference

- **作者：** Alizishaan Khatri
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-17；SSRN/Crossref
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 7
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7797818) · [DOI](https://doi.org/10.2139/ssrn.7797818)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 llm、llm inference、throughput、batching。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在发射任何代币之前,语言模型隐藏状态上的线性探测器可以标记欺骗,有害意图或毒性, 我们介绍了Undercurrent,一个开源平台,用于推断时间探测,在连续批量服务引擎 (vLLM) 和变压器内部运行激活探测器:一个声明规格选择层和代币位置,一个每步地图器将每个批量行归因于其请求和位置,探测器在线运行 (能够取消请求) 或在边界排队后无同步运行. 我们的测量支持一个论点:服务引擎仪器的成本是由其执行和数据流动架构决定的,而不是仪器的算法. 在A100上,从0.5B到7B的Qwen2.5模型,发动机和驱动程序之间的每次激活运输 (0.67 ms) 和同步设备到主机拷贝首先占主导地位;批量降低了每次激活成本9x,并增加了8.0-3.4x的吞吐量.Python需要的热情执行则占主导地位,在16批量 (≈0.9 ms/层/步骤) 上成本1.9-8.1x的吞吐量. 通过发动机的投机解码辅助输出,捕获编译图的内部,将其移除在小批量上:在八个探测器下,Undercurrent在第一个批量上保持了CUDA图的94%的吞吐量 (45%在急动模式);在第128批时,每次激活成本再次占主导地位. 捕获是忠实的 (在6000个捕获中6000个归因于正确的请求;探测AUROC在离线引用的0.002个范围内;在四个模型家庭中产生1.6%的中值错误的位置),并且在56个负载和触发设置中的55个中,在2个代币内停止请求.我们将这些教训分成四个引擎接口,使这种仪器变得便宜.

### 英文原摘要

Linear probes on a language model's hidden states can flag deception, harmful intent or toxicity before any token is emitted, but they are built with offline interpretability tools and rarely run where models are served. We present Undercurrent, an open-source platform for inference-time probing that runs activation probes inside a continuously batched serving engine (vLLM) as well as Transformers: a declarative specification selects layers and token positions, a per-step mapper attributes every batched row to its request and position, and probes run inline (able to abort a request) or asynchronously behind bounded queues. Our measurements support one thesis: the cost of instrumenting a serving engine is set by its execution and data-movement architecture, not by the instrumentation's arithmetic. On an A100 with Qwen2.5 models from 0.5B to 7B, per-activation transport between engine and driver processes (0.67 ms) and synchronous device-to-host copies first dominate; batching both cuts the per-activation cost 9× and raises throughput with eight probes at batch 16 by 3.0-3.4×. The eager execution that Python hooks require then dominates, costing 1.9-8.1× throughput at batch 16 (≈0.9 ms per layer per step). Capturing inside the compiled graph, through the engine's speculative-decoding auxiliary outputs, removes it at small batch: with eight probes, Undercurrent keeps 94% of CUDA-graph throughput at batch 1 (45% in eager mode); at batch 128, per-activation costs dominate again. Capture is faithful (6,000 of 6,000 captures attributed to the right request; probe AUROC within 0.002 of an offline reference; generated positions within 1.6% median error on four model families), and an inline abort stops the request within 2 tokens in 55 of 56 load and trigger settings. We distil the lessons into four engine interfaces that make such instrumentation cheap.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
