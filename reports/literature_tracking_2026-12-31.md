# 2026-12-31 LLM 服务系统每日文献简报

> 检索窗口：2026-12-30 至 2026-12-31（北京时间 / Asia/Shanghai）；本期确认 2 篇，其中直接 LLM 服务研究 2 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 在资源有限的移动云环境中部署轻量级深度学习模型的无服务器弹性输入架构

> 英文原标题：Serverless Elastic Inference Architecture for Deploying Lightweight Deep Learning Models in Resource Constrained Mobile Cloud Environments

- **作者：** T. Harikrishna、E. Shalini、Nikhil Govil、S Monika、Makineedi Raja Babu、Aanandha Saravanan Kumar
- **来源/日期：** Journal of Wireless Mobile Networks, Ubiquitous Computing, and Dependable Applications；2026-12-30；OpenAlex
- **分类：** 容量、云资源与服务运营；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.58346/jowua.2026.i4.044) · [PDF](https://doi.org/10.58346/jowua.2026.i4.044) · [DOI](https://doi.org/10.58346/jowua.2026.i4.044)

### 一两句话看懂

这篇论文关注“容量、云资源与服务运营”，重点涉及 ai inference service、resource allocation、optimization、inference service。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在移动和边缘计算环境中快速部署人工智能 (AI) 系统,由于计算和记忆资源有限以及工作负载波动,对深度学习模型的实施提出了许多问题. 传统的云计算方法通常采用静态资源配置,这导致更高的延迟和可用资源的不高效使用.本文介绍了一个名为Serverless Elastic Inference Architecture (SEIA) 的新框架,用于在资源有限的移动云计算环境中部署轻量深度学习模型. 这种方法包括轻量级的深度学习模型优化,无服务器函数调用和弹性资源管理.除了根据工作负载需求动态分配计算资源外,系统还试图避免不必要的资源分配. 该模型由500个移动客户端,20个云端节点,3600秒的执行时间和使用CIFAR-10数据集的轻量级CNN模型组成的模拟环境中进行测试. 结果显示,SEIA实现了75ms推理延迟,91%的资源利用效率和98%的服务可用性.这证明,SEIA与云和纯边缘部署相比表现更好.结果表明,无服务器计算与弹性推理系统的组合可以在资源限制下提高AI部署效率. 这种框架为未来移动云计算系统提供可扩展,负担得起和动态的深度学习服务创造了坚实的基础.

### 英文原摘要

The quick deployment of artificial intelligence (AI) systems in mobile and edge computing settings poses a number of issues for the implementation of deep learning models owing to restricted computational and memory resources and fluctuating workloads. Traditional approaches in cloud computing for AI inference usually use static resource allocation, which causes higher latencies and inefficient use of the available resources. This paper presents a new framework named Serverless Elastic Inference Architecture (SEIA) for the deployment of lightweight deep learning models in a resource-limited mobile cloud computing setting. The approach involves lightweight deep learning model optimization, serverless function invocation, and elastic resource management for AI inference services. In addition to the dynamic allocation of computation resources according to workload demands, the system also tries to avoid unnecessary resource allocations. The proposed model is tested in a simulation environment consisting of 500 mobile clients, 20 cloud-edge nodes, 3600 seconds of execution time, and lightweight CNN models with the CIFAR-10 dataset. Performance evaluation is carried out through inference latency, resource utilization efficiency, service availability, scalability, and cost-efficiency metrics. The results show that the SEIA attains 75ms inference latency, 91% resource utilization efficiency, and 98% service availability. This proves that SEIA performs better compared to cloud and pure edge deployments. The result suggests that the combination of serverless computing with elastic inference systems can enhance AI deployment efficiency under resource constraints. This framework creates a robust basis for scalable, affordable, and dynamic deep learning services in future mobile cloud computing systems.

## 2. 信息生态系统的发展:对数字智能赋权进行宏观探索分析

> 英文原标题：The evolution of information ecosystems: a macro-exploratory analysis of digital intelligence empowerment

- **作者：** Di Zhang
- **来源/日期：** Humanities and Social Sciences Communications；2026-12-30；OpenAlex
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.1057/s41599-026-08560-7) · [PDF](https://www.nature.com/articles/s41599-026-08560-7_reference.pdf) · [DOI](https://doi.org/10.1057/s41599-026-08560-7)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 generative ai、scheduling。从摘要看，作者使用数据开展实证分析；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

生产人工智能和基于代理的系统正在重新塑造信息的产生,传播和验证方式,使合成内容和模型幻觉成为当代信息环境的日益常规特征. 虽然Web 2.0的视角解释了连接,参与和传播,但它们不太能够解释模型介导的生态系统, 这篇文章的核心主张是,信息生态系统正在从网络连接到生成共生的宏观层次过渡,这是人类参与者和生成系统递归共产信息输出的条件,并且验证而不是注意力成为生态系统的核心组织约束. 为了理论化这种转变,这篇文章将数字智能概念化为无处不在的数字传感和生成机构的结合,并将信息生态学与算法知识学联系起来. 从实验角度来看,该研究采用了基于公共治理和市场生产的两个分析互补的中国案例的探索性质性和引诱性设计:杭州市大脑3.0和海尔市COSMOPlat/HIMOS. 基于三角化的技术,政策和公共论文材料,并明确反思地关注自公开来源的宣传偏见,分析通过两种关联机制来追踪这种转型的运作方式. 语义调整将非结构化输入转化为机器可操作的表示,以统计而不是故意的意义,以及基于代理的协调代表对局限的自主代理进行匹配,安排和谈判任务. 同样的机制产生了关于权力,实质性和验证的三种相互关联悖论,这里被读为基于数字智能作为技术形态学和智能功能的双重构成的辩证矛盾.作为一个基于两个案例和主要公开材料的理论建设,宏观探索性研究,该文章推进了分析而不是因果论断. 它通过提出一个反向重建治理方法,将注意力从仅仅对下游内容的损害转移到上游的认识和机构条件,其中输出变得可理解,可信和可操作,并通过一个基线的认识审计,涵盖来源完整性,不确定性披露,人类倒退规则,模型变化可追溯性, 与绿色计算的限制以及信息生产链上的人类监督相结合. 总体而言,这篇文章提供了解释数字智能如何重新配置信息生态系统的框架,并向人工智能介导的信息环境提供更负责任,透明和适应的治理反应.

### 英文原摘要

Generative AI and agent-based systems are reshaping how information is produced, circulated, and validated, making synthetic content and model hallucinations increasingly routine features of contemporary information environments. While Web 2.0 perspectives explain connectivity, participation, and diffusion well, they are less able to account for ecosystems in which model-mediated generation transforms informational objects and shifts value toward verification and provenance. The article’s central claim is that information ecosystems are undergoing a macro-level transition from networked connectivity to generative symbiosis, a condition in which human actors and generative systems recursively co-produce informational outputs, and in which verification, rather than attention, becomes the ecosystem’s central organizing constraint. To theorize this transition, the article conceptualizes digital intelligence as the coupling of ubiquitous digital sensing and generative agency, and links information ecology with algorithmic epistemology. Empirically, the study adopts an exploratory qualitative and abductive design based on two analytically complementary Chinese cases spanning public governance and market production: Hangzhou’s City Brain 3.0 and Haier’s COSMOPlat/HIMOS, which jointly capture top-down administrative and bottom-up market logics and thus support a macro-exploratory analysis of systemic evolution. Drawing on triangulated technical, policy, and public-discourse materials, and with explicit reflexive attention to promotional bias in self-disclosed sources, the analysis traces how this transition operates through two coupling mechanisms. Semantic alignment translates unstructured inputs into machine-actionable representations, in a statistical rather than intentional sense, and agent-based coordination delegates matching, scheduling, and negotiation tasks to bounded autonomous agents. The same mechanisms generate three interrelated paradoxes concerning power, materiality, and verification, read here as dialectical contradictions rooted in the dual constitution of digital intelligence as technological morphology and intelligent function. As a theory-building, macro-exploratory study grounded in two cases and largely public materials, the article advances analytical rather than causal claims. It concludes by proposing a reverse-reconstruction governance approach that shifts attention from downstream content harms alone to the upstream epistemic and institutional conditions under which outputs become intelligible, credible, and actionable, and operationalizes this approach through a baseline epistemic audit covering provenance integrity, uncertainty disclosure, human-fallback rules, model-change traceability, and drift and flattening monitoring, alongside green-computing constraints and human oversight along the information-production chain. Overall, the article offers a framework for explaining how digital intelligence is reconfiguring information ecosystems and for informing more accountable, transparent, and adaptive governance responses to AI-mediated information environments.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
