# 2026-12-30 LLM 服务系统每日文献简报

> 检索窗口：2026-12-29 至 2026-12-30（北京时间 / Asia/Shanghai）；本期确认 1 篇，其中直接 LLM 服务研究 1 篇、机制桥接 0 篇。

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

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
