# 2026-12-06 LLM 服务系统每日文献简报

> 检索窗口：2026-12-05 至 2026-12-06（北京时间 / Asia/Shanghai）；本期确认 1 篇，其中直接 LLM 服务研究 1 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 斯洛特雷斯:在异性边缘云人工智能推理中可复制的尾声延迟和能源交易的研究

> 英文原标题：SLOTrace: A Reproducible Study of Tail Latency and Energy Trade-Offs in Heterogeneous Edge-Cloud AI Inference

- **作者：** Tingjie Chen
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-05；SSRN/Crossref
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 12
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7749298) · [DOI](https://doi.org/10.2139/ssrn.7749298)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 llm、slo、service-level objective、queueing model。从摘要看，作者建立理论或分析模型；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

边缘云人工智能推断必须满足每次请求的尾声延迟服务水平目标 (SLOs),同时消耗尽可能少的能量,但尾声来自加速器服务可变性,设备上排队,蜂上升链接动态和远程批量之间的相互作用中值模型无法捕获. 本文介绍了SLOTrace,这是一个可复制的,基于测量的方法和单独事件模拟器,仅由公共测量组成:2,159个MLPerf Inference v3.1/v4.0运行 (延迟订单统计和墙电日志涵盖嵌入式模块到八GPU服务器),Azure生产到达轨迹 (百万个多模式请求和两个LLM服务) 和21次5G生产网络运行 这些. 在18个层级模型对进行的平均限制量度重建中,从8个发表的订单统计数据中恢复每次请求服务时间分布,最大2.71%的平均错误在18个层级模型对进行,与ONNX Runtime进行的实用硬件重播证实了复合排队模型预测测的p99延迟在6%内. 这项研究表明,批量-1的推理成本是批量推理的平均2.46× (高达25.3×) 能量,占用11-14%的秒钟的上线站点占据了SLO违反下载请求的主导地位,并且单独的配置文件低估了35-40%的 in-situ p99延迟. 基于这些发现,我们提出了ConfRoute,一个在线路由器,它将每层次违规概率的规范估计与漂移加罚控制器相结合,使用每类违规虚拟队列和物理队列漂移术语, 在四个负载,五个种子和九个基线上,ConfRoute 满足每类p99 SLO,在所有运行中可达到60%的设备使用量,同时与延迟贪的路由相比每次降低29-34%的能量,与最好的调整的头部休斯tika相比降低5-7%;一个基于平均的Lyapunov控制器超过1%的预算5.6-6.0.

### 英文原摘要

Edge-cloud AI inference must satisfy per-request tail-latency service-level objectives (SLOs) while consuming as little energy as possible, yet the tail emerges from interactions between accelerator service variability, on-device queueing, cellular uplink dynamics and remote batching that mean-value models cannot capture. This paper presents SLOTrace, a reproducible, measurement-grounded methodology and discreteevent simulator composed exclusively from public measurements: 2,159 MLPerf Inference v3.1/v4.0 runs (latency order statistics and wall-power logs spanning embedded modules to an eight-GPU server), Azure production arrival traces (one million multimodal requests and two LLM services) and 21 sessions of 5G production network traces. A mean-constrained quantile reconstruction recovers per-request service-time distributions from eight published order statistics with at most 2.71% mean error across 18 tier-model pairs, and a real-hardware replay with ONNX Runtime confirms that the composed queueing model predicts measured p99 latency within 6%. The study shows that batch-1 inference costs a median 2.46× (up to 25.3×) the energy of batched inference, that uplink stalls occupying 11-14% of seconds dominate SLO violations of offloaded requests, and that isolated profiling underestimates in-situ p99 latency by 35-40%. Building on these findings, we propose ConfRoute, an online router that couples normalized conformal estimates of per-tier violation probability with a drift-plus-penalty controller using per-class violation virtual queues and a physicalqueue drift term, and that bounds the time-average violation rate on every sample path. Across four loads, five seeds and nine baselines, ConfRoute meets every per-class p99 SLO in all runs up to 60% device utilisation while reducing energy per request by 29-34% relative to latency-greedy routing and by 5-7% relative to the best tuned headroom heuristic; a mean-based Lyapunov controller exceeds the 1% budget by a factor of 5.6-6.0.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
