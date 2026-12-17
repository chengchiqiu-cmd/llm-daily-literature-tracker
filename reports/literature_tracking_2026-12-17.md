# 2026-12-17 LLM 服务系统每日文献简报

> 检索窗口：2026-12-16 至 2026-12-17（北京时间 / Asia/Shanghai）；本期确认 1 篇，其中直接 LLM 服务研究 1 篇、机制桥接 0 篇。

## Executive Summary

本报告用于快速筛选：每篇论文先用一两句话概括研究内容，再附完整中文摘要翻译和英文原摘要。模型、公式和完整结论留到后续精读。

## 1. 标记作为唯一的真理来源:在编码代理中可及时回忆和管理记忆进化的本地,模特无神论的MCP架构

> 英文原标题：Markdown as Single Source of Truth: A Local, Model-Agnostic MCP Architecture for Timely Recall and Governed Memory Evolution in Coding Agents

- **作者：** Zhaowei Liu、Cheng Jiang
- **来源/日期：** SSRN working paper；首次发布 2026；最近更新 2026-12-16；SSRN/Crossref
- **分类：** 优先权、SLO 与差异化服务；直接 LLM 服务研究；相关性评分 9
- **链接：** [论文页](https://doi.org/10.2139/ssrn.7788264) · [DOI](https://doi.org/10.2139/ssrn.7788264)

### 一两句话看懂

这篇论文关注“优先权、SLO 与差异化服务”，重点涉及 large language model、llm、deadline。从摘要看，作者通过实验、仿真或系统测试进行评估；下方附有数据源提供的完整原始摘要，可直接核对研究内容。

### 中文摘要（翻译）

主流的本地编码代理链 (Claude Code,Codex,Antigravity,Gemini CLI和Cursor) 已经融合到类似的三层级平坦的Markdown个人内存模式:居民指令层,紧的路由或总结索引和按需的主题文件.然而,该链私人目录模型锁定了个人工程知识在供应商特定的文件和中. 当开发人员在同一工作站上运行多个编码代理时,单独的副本会遭受多副本状态漂移,而交叉写入另一个字符串目录则绕过其写安全措施. 此外,尽管本地带的存储方式与简单的Markdown存储和渐进式披露相结合,但它们的内置文件记忆仍然将相关性选择委托到运行的大语言模型 (LLM),导致不计量的书籍选择税和不对称的过度搜索偏见,从而加速了文本腐烂. 我们设计和实现了个人事实-mcp (v0.5.0,6,170个Python物理线在17个核心模块中),一个本地,协议水平的使用中立的模型语境协议 (MCP) 侧车, 虽然保留了简单的 UTF-8 标记文件作为单一的真理源 (SSOT),但我们在相关性排名和写作治理上分歧:确定性,只有CPU的三通道混合推移取代了模型驱动的选择,以向最小足够的集合, 在MCP编写道上,即使客户端运行在自动批准 (yolo) 模式下,仍然有效的离频段桌面Diff批准门. 我们的评估涵盖了四个经验层次: (1) 在零隐私的双语公共基准 (轨道A:48个初级文档 / 180块; dev 20 个会议 / 29 轮,冷的保留测试 30 个会议 / 44 轮),默认的混合精度达到 94.3% (33/35) 截止日期回忆, 97.1% (33/34) 会议严格精度, 95.7% 严格F1, 100% (10/10) 零相关性沉默,和 0 个浪费字符,超过触发器底部 增加了16.96个百分点 (pp) (95%启动CI [+6.47,+30.97],p=0.0002). 即使在 dev 设置重新调整后,删除BM25 (+8.15 pp,p = 0.0084) 或本地ONNX向量 (+15.65 pp,p = 0.0002) 会导致统计显著的退化.在公众未精确的裸体重建下,精度保持了73.7%的严格F1 (95.5%的精度,15个浪费的/转转;度增长+21.97 pp,95%的CI [+9.62,+37.06]) 和全景观达到81.8%. (2) 在第一次作者真正的个人库的历史重播中 (轨道B:119个主要文件 / 1,096块加上25档案,38个会议 / 46轮),Hybrid-Precise达到83.3%的严格F1,与重量化词典检索相比削减2,572个交付的卡 /轮和74.4%的浪费卡 (74.2%),同时绑定成熟的触发基线 (82.4%,∆ = +0.98 pp, 95% CI [-4.49, +7.05],浪费了505个卡与85个卡). (3) 在探索性双重LLM端到端试点中 (深度闪电和qwen4-max,12个主要任务,单个确定性运行,51个单位/模型),每轮代码推进 (C3) 在两种模型中实现了11/12任务通过和14/14 (100%) 行动前事实传递,同时消除了模型自我搜索 (C2,13/14) 中所看到的隐含遗漏,同时显示了模型依赖的代币经济 (Qwen-46.3% vs.DeepSeek +8.6%). (4) 单独的基准证实,在1000个实际ONNX文档中,2511 ms的基线P50 (40.46 ms在无控的清洁克隆重播放;相同的344.5 MiB峰值RSS) 通过了34/34 WSL安全/功能测试,以及在OpenCode和Windows Codex CLI上进行的直播跨主机验证,包括附加的 APPROVED桌面差异提交 (10.16 s端到端).

### 英文原摘要

Mainstream local coding-agent harnesses (Claude Code, Codex, Antigravity, Gemini CLI, and Cursor) have converged toward a similar three-tier plain-Markdown personal memory pattern: a resident directives layer, a compact routing or summary index, and on-demand topic files. However, this harness-private directory model locks personal engineering knowledge inside vendor-specific folders and hooks. When developers run multiple coding agents on the same workstation, separate copies suffer multi-copy state drift, whereas cross-writing into another harness's directory bypasses its write safeguards. Furthermore, although local harnesses converge on plain-Markdown storage and progressive disclosure, their built-in file memories still delegate relevance selection to the working large language model (LLM), incurring an unmeasured book-selection tax and an asymmetric over-fetching bias that accelerates context rot. We design and implement personal-fact-mcp (v0.5.0, 6,170 physical lines of Python across 17 core modules), a local, protocollevel harness-neutral Model Context Protocol (MCP) sidecar that decouples the three-tier Markdown memory stack from any single vendor. While preserving plain UTF-8 Markdown files as the single source of truth (SSOT), we diverge on relevance ranking and write governance: deterministic, CPU-only three-channel hybrid push replaces model-driven selection to target a Minimal Sufficient Set, paired with dual-layer delivery (resident profile vs. retrieved facts), dual retrieval modes (precise and panoramic), and an out-of-band desktop Diff approval gate that remains effective on the MCP write channel even when clients run in auto-approve (yolo) mode. Our evaluation spans four empirical layers: (1) On a zero-privacy bilingual public benchmark (Track A: 48 primary docs / 180 chunks; dev 20 sessions / 29 turns, frozen holdout test 30 sessions / 44 turns), default Hybrid-Precise achieves 94.3% (33/35) by-deadline recall, 97.1% (33/34) session strict precision, 95.7% Strict-F1, 100% (10/10) zero-relevance silence, and 0 wasted characters, outperforming the trigger baseline by +16.96 percentage points (pp) (95% bootstrap CI [+6.47, +30.97], p = 0.0002). Even after dev-set retuning, removing BM25 (+8.15 pp, p = 0.0084) or local ONNX vectors (+15.65 pp, p = 0.0002) causes statistically significant degradation. Under the public uncurated bare-corpus reconstruction, precise retains 73.7% Strict-F1 (95.5% precision, 15 wasted chars/turn; curation gain +21.97 pp, 95% CI [+9.62, +37.06]) and panoramic reaches 81.8%. (2) On a historical replay of the first author's real personal vault (Track B: 119 primary docs / 1,096 chunks plus 25 archives, 38 sessions / 46 turns), Hybrid-Precise reaches 83.3% Strict-F1, cutting 2,572 delivered chars/turn and 74.4% wasted chars relative to reweighted lexical retrieval (74.2%), while tying the mature trigger baseline (82.4%, ∆ = +0.98 pp, 95% CI [-4.49, +7.05], wasted 505 vs. 85 chars). (3) In an exploratory dual-LLM end-to-end pilot (deepseek-flash and qwen4-max, 12 primary tasks, single deterministic run, 51 units/model), per-turn code push (C3) achieves 11/12 task passes and 14/14 (100%) pre-action fact delivery on both models, eliminating implicit omissions seen under model self-search (C2, 13/14) while exhibiting model-dependent token economics (-46.3% on Qwen vs. +8.6% on DeepSeek). (4) Isolated benchmarks confirm 25.11 ms baseline P50 (40.46 ms on an uncontrolled clean-clone replay; identical 344.5 MiB Peak RSS) at 1,000 real-ONNX documents, 34/34 passing WSL security/functional tests, and live cross-host verification on OpenCode and Windows Codex CLI including an attended APPROVED desktop Diff commit (10.16 s end-to-end).

## 阅读说明

- 中文概括仅依据数据源摘要，用于快速判断是否值得精读，不代表完成全文核验。
- 每篇先展示忠实的中文摘要翻译，再完整保留英文原摘要；如果数据源没有摘要，会明确说明。
- 同题名、同 DOI 的预印本与期刊版本会合并；首次发布日期与最近更新日期分开显示。
- 机制桥接条目不是直接研究 LLM，而是可迁移到 LLM 服务系统的高质量模型论文。
