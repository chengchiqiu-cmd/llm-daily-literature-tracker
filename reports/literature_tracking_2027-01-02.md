# 2027-01-02 LLM 服务系统每日文献简报

> 检索窗口：2027-01-01 至 2027-01-02（北京时间 / Asia/Shanghai）；本期确认 4 篇，其中直接 LLM 服务研究 4 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. ET-Orbit:维持在轨道边缘的能量热动态下服务的LLM

> 英文原标题：ET-Orbit: Sustaining LLM Serving under Energy-Thermal Dynamics on Orbital Edges

- **作者：** Tong Yin、Zhiqiang Zhao、Song Yang、Jiayu Pan、Fan Li、Carla Fabiana Chiasserini
- **来源/日期：** PORTO@Iris；2027-01-01；OpenAlex
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 13
- **链接：** [论文页](https://hdl.handle.net/11583/3019225) · [PDF](https://iris.polito.it/bitstream/11583/3019225/1/Yin_Zhao_Satellite_LLM.pdf)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、llm、llm serving、slo。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

轨道边缘计算 (OEC) 能够在低地球轨道 (LEO) 卫星上在轨道上进行处理,而无需地面回归,为延迟敏感的机载智能提供了基础. 特别是,机载大型语言模型 (LLM) 服务支持实时数据解释和决策支持,但其爆发的预填和持续的自动降解代码对轨道边缘施加了严重的能量热 (ET) 压力.为了缓解ET压力,适应性层跳跃可动地降低执行模型深度,从而降低计算,能源消耗和热积累. 因此,我们提出了ET-Orbit,这是一种ET意识的优化框架,在延迟相关的服务水平目标 (SLO) 和准确性要求下最大限度地提高有效能源效率 (EEE).ET-Orbit将Pareto最佳层跳转轮的离线配置结合到服务卫星分配,轮选择和频率分配的在线联合优化. 为了解决部分目标和结合决策,ET-Orbit将Dinkelbach方法与基于逻辑的曲器分解 (LBBD) 方法集成在滚动视野内. 广泛的评估表明,与最先进的替代方案相比,ET-Orbit提高了EEE超过16%,同时提高了至少23.3%的SLO满意度.

### 英文原摘要

Orbital Edge Computing (OEC) enables in-orbit processing aboard Low Earth Orbit (LEO) satellites without ground backhaul, providing a foundation for delay-sensitive on-board intelligence. In particular, onboard Large Language Model (LLM) serving supports real-time data interpretation and decision support, but its bursty prefill and sustained autoregressive decoding impose severe Energy-Thermal (ET) stress on orbital edges. To alleviate ET stress, adaptive layer skipping dynamically reduces the executed model depth, thereby lowering computation, energy consumption, and heat accumulation. We thus propose ET-Orbit, an ET aware optimization framework that maximizes Effective Energy Efficiency (EEE) under delay-related Service Level Objective (SLO) and accuracy requirements. ET-Orbit combines offline profiling of Pareto-optimal layer-skipping gears with online joint optimization of service satellite assignment, gear selection, and frequency allocation. To address the fractional objective and coupled decisions, ET-Orbit integrates Dinkelbach’s method with Logic-Based Benders Decomposition (LBBD) within rolling horizons. Extensive evaluations show that, compared to state-of-the-art alternatives, ET-Orbit improves EEE by over 16% while boosting SLO satisfaction rate by at least 23.3%.

## 2. 通过LLM进行接的路径敏感种子优化

> 英文原标题：Path Sensitive Seed Optimization for Fuzzing via LLMs

- **作者：** Mengqi Kang、Changyou Xing、Guomin Zhang、Lihua Song
- **来源/日期：** Computers, Materials & Continua；2027-01-01；OpenAlex
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](https://doi.org/10.32604/cmc.2026.087761) · [PDF](https://www.techscience.com/files/onlinefirst/2026/10.3/TSP_CMC_87761/TSP_CMC_87761.pdf) · [DOI](https://doi.org/10.32604/cmc.2026.087761)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 large language model、llm、scheduling、optimization。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

在自动化漏洞发现中,化已成为最广泛使用的技术之一,其核心目标是通过产生各种测试输入来最大限度地覆盖代码.然而,现有的化技术往往产生低质量的种子,忽略了种子执行路径的多样性,导致化资源的非最佳分配. 为了解决这些问题,本文介绍了一种名为IRIS-Seed的种子优化方法 (路径敏感种子优化的智能推理和集成计划),该方法由三个模块组成:一个由思想链指导的 (CoT指导的) 大语言模型 (LLM) 种子生成模块,一个执行路径收集模块和一个对路径敏感的种子选择和计划模块. 种子生成模块将LLM作为输入生成和扩张的引擎,使用CoT促使生产针对目标计划的各种输入. 种子选择模块分析执行路径覆盖范围,构建基于路径排序关系的过策略,评估种子优先级和分配能量,使用路径相似性,路径罕见性和编辑距离等指标,以便优先安排高分数的种子. 总体而言,基于评估目标的总体结果,IRIS-Seed发现了1.18倍的新边缘数量,并记录了相应的基线模糊器数量的1.62倍的保存崩数量.此外,IRIS-Seed与其他基线方法相比,实现了更好的整体性能.

### 英文原摘要

Fuzzing has become one of the most widely used techniques in automated vulnerability discovery, with its core objective being to maximize code coverage by generating diverse test inputs. However, existing fuzzing techniques often generate low-quality seeds and overlook the diversity in seed execution paths, leading to suboptimal allocation of fuzzing resources. To address these issues, this paper presents a seed optimization method called IRIS-Seed (Intelligent Reasoning and Integrated Scheduling for Path-Sensitive Seed Optimization), which consists of three modules: a chain-of-thought guided (CoT-guided) large language model (LLM) seed generation module, an execution-path collection module, and a path-sensitive seed selection and scheduling module. The seed generation module employs an LLM as an engine for both input generation and expansion, using CoT prompting to produce diverse inputs tailored to the target programs. The seed selection module analyzes execution path coverage and constructs a filtering strategy based on path ordering relations, evaluating seed priority and assigning energy using metrics such as path similarity, path rarity, and edit distance, so that high-scoring seeds are scheduled preferentially. We integrated IRIS-Seed into three fuzzers and evaluated them on ten real-world programs. Overall, based on the aggregate results across the evaluated targets, IRIS-Seed discovered 1.18 times as many new edges and recorded 1.62 times as many saved crashes as the corresponding baseline fuzzers. Moreover, IRIS-Seed achieves better overall performance compared to other baseline methods.

## 3. 检索增强一代研究的科学测量研究:转型人工智能范式的智能景观映射

> 英文原标题：A scientometric study of retrieval-augmented generation research: Mapping the intellectual landscape of a transformative AI paradigm

- **作者：** Mahdi Shirdeli、Ali Shirdeli、Shahpour Alirezaee
- **来源/日期：** Scientometrica；2027-01-01；OpenAlex
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 10
- **链接：** [论文页](https://doi.org/10.5267/j.ijdns.2026.24) · [PDF](https://doi.org/10.5267/j.ijdns.2026.24) · [DOI](https://doi.org/10.5267/j.ijdns.2026.24)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、large language models、priority、optimization。从摘要看，作者提出并评估一种新方法或系统；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

这项科学测量研究提供了围绕回收增强生成 (RAG) 的知识景观的综合分析,这是一个转型范式,通过将外界知识来源中的生成输出地带来解决大语言模型的基本局限性. 这项研究从2006年到2026年分析了200篇高度引用的Scopus索引出版物,采用了包括引用分析,共同作者网络分析,关键词共同发生分析和主题进化映射在内的图书测量技术,以描述该领域的发展轨迹,知识结构和新兴边界. 结果显示,自2020年以来,RAG研究呈指数级增长,2020年至2023年间增长率为215.7%,在2024年之后急剧加速.美国和中国成为主导贡献者,由合作的三螺旋网络支持,将学术界,工业和政府联系起来. 主题分析确定了六个主要的研究集群:基础RAG架构,生物医学和医疗保健应用,教育应用,法律和合规应用,工业和制造业应用,以及多模式RAG系统.评估实践显示,研究中使用的40多种不同的指标分化. 发现的主要挑战包括幻觉缓解,计算效率,检索质量优化和隐私保护.新兴方向包括代理RAG系统,基于图的检索,反复检索-生成协同作用和个性化的RAG应用. 本研究提供了一个以数据为导向的路线图,以规划这个快速发展的领域,并确定未来调查的优先领域.

### 英文原摘要

This scientometric study provides a comprehensive analysis of the intellectual landscape surrounding Retrieval-Augmented Generation (RAG), a transformative paradigm that addresses fundamental limitations of Large Language Models by grounding generative outputs in external knowledge sources. Analyzing 200 highly cited Scopus-indexed publications from 2006 to 2026, this study employs bibliometric techniques including citation analysis, co-authorship network analysis, keyword co-occurrence analysis, and thematic evolution mapping to characterize the field's development trajectory, intellectual structure, and emerging frontiers. The findings reveal exponential growth in RAG research since 2020, with a 215.7% compound annual growth rate between 2020 and 2023, accelerating dramatically after 2024. The United States and China emerge as dominant contributors, supported by a collaborative “Triple Helix” network linking academia, industry, and government. Thematic analysis identifies six major research clusters: foundational RAG architectures, biomedical and healthcare applications, educational applications, legal and compliance applications, industrial and manufacturing applications, and multimodal RAG systems. Evaluation practices reveal fragmentation with over 40 distinct metrics employed across studies. Key challenges identified include hallucination mitigation, computational efficiency, retrieval quality optimization, and privacy preservation. Emerging directions include agentic RAG systems, graph-based retrieval, iterative retrieval-generation synergy, and personalized RAG applications. This study contributes a data-driven roadmap for navigating this rapidly evolving field and identifies priority areas for future investigation.

## 4. 项目领导的未来:研究人工智能驱动决策对项目经理的角色和责任的影响

> 英文原标题：The Future of Project Leadership: Investigating the Impact of AI-Driven Decision-Making on Project Manager Roles and Responsibilities

- **作者：** Loubana Naser Aldeen
- **来源/日期：** SSRN working paper；首次发布 2027；最近更新 2027-01-01；SSRN/Crossref
- **分类：** LLM 推理排队与调度；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7840978) · [DOI](https://doi.org/10.2139/ssrn.7840978)

### 一两句话看懂

这篇论文关注“LLM 推理排队与调度”，重点涉及 generative ai、scheduling。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

人工智能 (AI) 在当代项目环境中正在迅速从实验性生产力援助转向嵌入式决策支持基础设施. 虽然预测分析,机器学习和生成人工智能副驾驶员承诺在规划准确性,成本预测和风险减轻方面取得重大收益,但它们的整合基本上破坏了项目经理的传统身份,权威和能力配置. 基于2019年至2026年间发表的同行审查奖学金和权威行业研究的综合审查,本概念论文调查了人工智能驱动的决策如何重塑项目经理的角色和责任. 具体来说,该分析综合了六个核心维度的证据: (1) 使用人工智能决策工具的功能项目管理领域, (2) 传统项目管理能力的变化, (3) 感知的好处和运营挑战, (4) 影响项目结果,包括效率,风险性能和利益相关者满意度, (5) 伦理,算法偏见,透明度,隐私和其他 人类人工智能合作策略,以保持有意义的人类监督. 为了结构化这一转型,这篇论文介绍了增强项目领导 (APL) 模型,这是一个由四支支柱组成的概念框架,包括算法代表和决策三角形,循环管理和道德问责,适应性利益相关者领导和构成意义,以及战略价值管弦. 该研究结尾与项目从业者,项目管理办公室 (PMOs) 和管理咨询的可行的影响,以及验证混合人与人工智能项目领导的实验性研究议程.官方Zenodo DOI: https://doi.org/10.5281/zenodo.25397019.ORCID: https://orcid.org/0009-0006-6770-192X. 网站: https://www.drloubana.com

### 英文原摘要

Artificial intelligence (AI) is rapidly transitioning from an experimental productivity aid to an embedded decision-support infrastructure within contemporary project environments. While predictive analytics, machine learning, and generative AI copilots promise substantial gains in scheduling accuracy, cost forecasting, and risk mitigation, their integration fundamentally disrupts the traditional identity, authority, and competency profile of the project manager. Grounded in an integrative review of peer-reviewed scholarship and authoritative industry research published between 2019 and 2026, this conceptual paper investigates how AI-driven decision-making reshapes project manager roles and responsibilities. Specifically, the analysis synthesizes evidence across six core dimensions: (1) functional project management domains utilizing AI decision tools, (2) shifts in traditional project management competencies, (3) perceived benefits and operational challenges, (4) impacts on project outcomes including efficiency, risk performance, and stakeholder satisfaction, (5) ethical, algorithmic bias, transparency, privacy, and accountability risks, and (6) human-AI collaboration strategies that preserve meaningful human oversight. To structure this transformation, the paper introduces the Augmented Project Leadership (APL) Model, an original four-pillar conceptual framework comprising Algorithmic Delegation and Decision Triage, Human-in-the-Loop Governance and Ethical Accountability, Adaptive Stakeholder Leadership and Sensemaking, and Strategic Value Orchestration. The study concludes with actionable implications for project practitioners, project management offices (PMOs), and management consulting, alongside an empirical research agenda for validating hybrid human-AI project leadership. Official Zenodo DOI: https://doi.org/10.5281/zenodo.25397019 | ORCID: https://orcid.org/0009-0006-6770-192X | Website: https://www.drloubana.com

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
