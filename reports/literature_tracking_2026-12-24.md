# 2026-12-24 LLM 服务系统每日文献简报

> 检索窗口：2026-12-23 至 2026-12-24（北京时间 / Asia/Shanghai）；本期确认 1 篇，其中直接 LLM 服务研究 1 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 识别残疾人日常活动

> 英文原标题：Recognizing Daily Activities for People with Disabilities Using On-device Large Language Models

- **作者：** Abdullah Alsaleh、Faisal Mohammed Nafie
- **来源/日期：** Journal of Disability Research；2026-12-23；OpenAlex
- **分类：** 数据中心能源、碳与跨时段转移；直接 LLM 服务研究；相关性评分 8
- **链接：** [论文页](https://doi.org/10.57197/jdr-2026-1117) · [PDF](https://www.scienceopen.com/document_file/9ab42e8d-d14d-4b36-ad1a-645b3fd2e02f/ScienceOpen/jdr20261117.pdf) · [DOI](https://doi.org/10.57197/jdr-2026-1117)

### 一两句话看懂

这篇论文关注“数据中心能源、碳与跨时段转移”，重点涉及 large language model、large language models、llm、energy consumption。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

基于传感器识别日常生活活动 (ADL) 支持老年人和残疾人的环境辅助生活. 然而,基于云的大型语言模型 (LLM) 方法可以通过在家外传输数据来暴露敏感,与活动相关的信息. 这项研究调查了在边缘硬件上使用本地托管的7-8B参数LLM用于ADL识别的可行性,同时保留推断隐私和支持基于残疾资料的辅助自动化.三个开放权重模型,Qwen2.5-7B,Mistral-7B和Llama3.1-8B,在两个公共数据集,UCI ADL和 MARBLE上进行了评估,使用一个工作站的本地运行时间. UCI ADL 结果显示,Qwen2.5-7B在报告的GPT-3.5-turbo基线的四个点内对家庭A进行了0.902和家庭B进行了0.733的F1评分.在测量基准时没有观察到任何推断相关的网络输出.在MARBLE上,最高的零射击权重F1评分为0.704实现了最佳表现,并且在各车型中出现了从 +13.8到 -13.8 分的改善. 分析了能源消耗,隐私相关的网络流量和基于规则的辅助自动化. 总体而言,这些发现确立了基于LLM的当地ADL识别的计算可行性,并标志着其性能,能源和隐私权的妥协.尽管这些结果构成了进一步研究的技术基础,但对于确定实际有效性,可用性和安全性,需要与残疾现实用户进行测试.

### 英文原摘要

Sensor-based recognition of activities of daily living (ADLs) supports ambient assisted living for older adults and people with disabilities. However, cloud-based large language model (LLM) approaches may expose sensitive, activity-related information by transmitting data outside the home. This study investigates the feasibility of using locally hosted 7-8B-parameter LLMs for ADL recognition on edge hardware while preserving inference privacy and supporting disability-profile-based assistive automation. Three open-weight models, Qwen2.5-7B, Mistral-7B, and Llama3.1-8B, were evaluated on two public datasets, UCI ADL and MARBLE, using a local runtime on a single workstation. UCI ADL results show Qwen2.5-7B had weighted F1-scores of 0.902 for Home A and 0.733 for Home B within four points of the reported GPT-3.5-turbo baseline. No inference-related network egress was observed during the measured benchmark. On MARBLE, the best performance was achieved by the highest zero-shot weighted F1-score of 0.704, and few-shot prompting improvements ranged from +13.8 to −13.8 points across models. Energy consumption, network traffic concerning privacy, and rule-based assistive automation were also analyzed. With the same cadence of windowing, the figure of an estimated 27,000 application programming interface (API) calls per day was determined for the cloud counterfactual. Overall, the findings establish the computational feasibility of local LLM-based ADL recognition and characterize its performance, energy, and privacy trade-offs. Although these results form the technical basis for further research, testing with real-life users with disabilities is needed to determine practical effectiveness, usability, and safety.

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
