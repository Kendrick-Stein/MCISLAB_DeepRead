---
title: "BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests"
authors: ["Yixuan Tang", "Yi Yang"]
institute: ["The Hong Kong University of Science and Technology"]
date_publish: "2026-12-24"
venue: "arXiv"
tags: [auto-research, task-planning]
url: "https://arxiv.org/abs/2612.40707v1"
arxiv_id: "2612.40707"
doi: "10.48550/arXiv.2612.40707"
cite_key: tang2026benchsage
code: "https://github.com/yixuantt/BenchSage"
rating: 4
content_scope: "full-text"
verification_status: source-checked
date_added: "2026-12-26"
---

## Summary

BenchSage 将已有 agent benchmark 的论文与代码库蒸馏成构建评测所需的技能，并用 Planner、Plan Reviewer、Builder、Verifier 两个反馈回路将自然语言评测需求变成可运行、可评分的任务。在 Coding 和 Scientific Discovery 两个领域的试验中，它生成的题目比不使用技能的同结构 pipeline 及三种基线具有更高的平均区分度与内部/分半一致性；这是评测构建者的技能复用与迭代，不是被测 agent 的跨任务自演化结果。[C1–C7]

## Problem & Motivation

Agent 的评测不仅要有问题和答案，还需要可初始化的环境、可交互的接口以及能够识别正确状态、拒绝错误状态的 grader。仅凭一条自然语言请求设计整个 benchmark，容易得到过于简单的题目，或产生与任务需求不一致的验证器。即使环境和 grader 都能运行，由同一个构建 agent 自行生成并评审任务仍可能漏检错误、把自身生成内容当作正确答案。

作者将问题分解为两个部分：如何利用历史评测工程的可迁移知识，以及如何通过不同角色的检查在发布前发现并纠正构建错误。这个设计与 agent 能力持续演化的研究相关，但测量对象首先是 benchmark 构建流程和其产物；区分不同模型并不等于证明能够稳定识别单个 agent 的跨轮能力增量。

## Method

1. **结构化知识蒸馏。** 从 arXiv 标题及摘要关键词筛选候选，再经 LLM 筛选、仓库链接与实现分析，保留同时具备 Design card 和 Repo workflow 的交互式 benchmark。前者记录任务目标、题源、评分、环境、难度与污染控制；后者跟踪实际环境配置、输入输出、构造与评测脚本、版本和失败处理。这两个表示分别服务于设计和实现/验证。
2. **按域与职能组织技能。** 对 Design card 的 embedding 降维并聚类，形成 15 个领域；蒸馏模型归纳可复用方法，并将其分为 Design、Build、Verify 三种对应的技能，保留适用条件、步骤、共享产物契约和来源。每个领域以独立 DeepSeek 测试 session 做小规模构建试验，蒸馏 agent 发现技能说明缺口后修订，并重跑受影响检查；最终库包含 219 条方法子技能、45 个轨道入口、4 个角色技能、1 个总入口，合计 269。这个离线蒸馏与修订过程不是 solver 在评测期间自主修改策略。[C1–C2]
3. **Planning loop。** Planner 根据需求与实际仓库或数据先检验问题可行性，给出题组、题目数量配额、难度设计和评分规则；Plan Reviewer 在不直接构建任务的情况下检查设计是否覆盖目标、是否泄漏答案、是否可实现，要求修订直至接受或明确阻塞。
4. **Building loop。** Builder 先验证代表性任务的真实执行与评分链，再构建全部任务；Verifier 在干净副本中检查环境复现、隐藏测试隔离、正常执行，并试验正确、错误、不完整及试图走捷径的提交；发现问题后二次构建及重验。Coding 产物使用离线 Docker、固定历史仓库、隐藏任务测试和原回归测试；Scientific Discovery 将公开只读数据置于离线 Python 环境，按参考分析检查数值估计、区间与相关输出。评测包的真实执行检查与结果质量的 LLM checklist audit 是不同环节。[C3]

## Key Results

- **实验单位及对照。** Coding / Scientific Discovery 两种任务，Claude（Sonnet 5.5）、Codex（GPT-6.1 Sol）、DeepSeek Harness（DeepSeek-V4.1-Flash）三种构建模型与 harness，五种构建方法（BenchSage、同四角色同提示但无技能库的 BenchSage w/o Skill、Naive Agent、重新实现的 AutoBencher、Benchmark-Agent）。每个套件 20 题，共 30 套、600 题；统一 OpenCode harness 评测 14 个 solver，共 8,400 模型–任务评价。图表将每个 solver 的三种 builder 平均分用于跨构建方法展示，不能把它当作同一题目的前后对照；AutoBencher 与 Benchmark-Agent 原本偏静态问答/数据集任务，改写成统一实现也不使其与状态交互任务等价。[C4]
- **难度与区分度。** Fig. 4 中 BenchSage 在 Coding 的 14-model mean 为 68.5%，分布 50.0–86.7%，SD 12.0%；w/o Skill 为 75.6%、SD 5.9%。Scientific Discovery 为 65.9%，分布 41.4–90.9%、SD 12.7%；w/o Skill 为 68.7%、SD 3.3%。这些数字测量新构建试卷上的模型分布，均值下降不表示 solver 能力退化，同样不能单独证明试卷有效。[C5]
- **可靠性。** IRT 区分度（连续分数扩展的 2PL，常量分数题记为 0）、Cronbach's α、Spearman–Brown 分半可靠性：Coding w/o Skill 的三 builder 均值分别为 0.77 / 0.35 / 0.40，BenchSage 1.44 / 0.70 / 0.67；Scientific Discovery 为 0.48 / 0.47 / 0.37 → 1.58 / 0.83 / 0.85。平均趋势不是逐 builder、逐指标都改善，例如 Coding 的 Codex 分半指标 0.47 → 0.46。可靠性只针对当时的 14 模型与各自的 20 题套件，不能直接视为对真实任务分布或未来模型的稳定排序保证。[C6]
- **审计质量。** GPT-6 Astra 以只读 sandbox 检查评测包，并依据 Agentic Benchmark Checklist（ABC）给各项二元打分；任务有效性固定 10 项，结果有效性分母是适用于 grader 类型的 O 项，平均有效性是两类比例均值。BenchSage 在 Coding 为 83.7%，w/o Skill 73.6%；Scientific Discovery 77.3% vs. 53.1%，后者的 Outcome Validity 从 36.1% 升至 67.9%。这不是通过独立人类验收的题目比例，也不等同于 Verifier 在构建中执行正、反例的结果。[C7]
- **预算与失败。** 完整 BenchSage 的六套 20 题分别耗时 2.6–14.6 h、按官方 API 费率估算 USD 9.10–81.89；Claude Coding 从 w/o Skill 的 1.8 h/USD 8.90 到有技能的 9.1 h/USD 43.38（修订轮数 2→7）。有技能的 Claude Scientific Discovery 建设修订及 DSH 规划修订均达各自 12 次上限，且 DSH 的 Scientific Discovery 反而更便宜，不是所有设置都成本增加。[C8]
- **失败轨迹。** 完整方法的每领域 840 条 solver–task 轨迹，Coding 分析 243 个失败（另排除 22 个零步容器/API 启动失败）；Scientific Discovery 分析 414 个未满分（175 partial、239 zero）。Coding 失败中边界漏测 101/243、破坏原测试/API 40/243、薄弱自测提前结束 30/243、命令/超时 72/243。Scientific Discovery 未满分中数据清理/筛选错误 124/414、统计模型或脚本错误 101/414、缺少校验 29/414、结论与结果冲突 160/414。分类由 DeepSeek-V4.1-Flash 执行，另随机盲选每领域 30 条二次标注，主类 κ 分别 0.89、0.72；因此这些是相应失败/未满分子集中的标注分布，不是全部轨迹的错误概率或独立人类真值。[C9]

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 从 22,462 关键词候选经 LLM 保留 5,181、链接 1,668 可访问仓库、1,421 对完成两项提取、剔除 254 非交互任务后得 1,167 对；Design card 聚类数选 15 | number | §2.2, Appendix A.1–A.3, pp.15–16 | 文中明确逐级过滤计数及聚类标准 | source-verified |
| C2 | 269 个技能＝219 方法子技能＋45 轨道入口＋4 角色技能＋1 索引；每域独立试建与修订，正式运行使用已提前修订的库（未报告在线库更新） | causal-mechanism | §2–2.2, Appendix A.4–A.5, pp.17–18 | 试建不读合成历史，改动后重跑检查；库的分层与总数 | source-verified |
| C3 | 两轮构建分别由独立角色审查计划和执行验证；Builder 先做一题；Verifier 在清洁副本试验新正确、无效和捷径提交；两域正式任务环境与 grader 不同 | benchmark-setting | §2.3, Appendix A.6, B.1–B.2, pp.5,18–19 | 文中角色职责与实际构建 suite 说明 | source-verified |
| C4 | 两领域×三 builder×五方法＝30 套，每套 20 题，共 600 题×14 solver＝8,400；w/o Skill 同角色/提示；两外部基线为同环境重新实现 | benchmark-setting | §§1, 3.1, Fig. 4, p.2, pp.5–7, p.6 footnote 2 | 给定数量、OpenCode solver 与重新实现说明 | source-verified |
| C5 | Fig.4 三 builder 聚合下 Coding 均值/SD 75.6%/5.9%→68.5%/12.0%、范围50–86.7%；Discovery 为68.7%/3.3%→65.9%/12.7%、范围41.4–90.9% | comparison | §3.2, Fig. 4, pp.6–7 | 各栏14-model mean、SD 和最大最小模型分 | source-verified |
| C6 | mean IRT/α/分半：Coding .77/.35/.40→1.44/.70/.67，Discovery .48/.47/.37→1.58/.83/.85，Codex Coding 分半 .47→.46；常量分数题 IRT=0 | comparison | §3.3, Table 1, Appendix C.1, pp.8,20–21 | 三 builder 均值与每 builder 数字及估计规则 | source-verified |
| C7 | ABC 平均有效性 Coding 73.6→83.7%、Discovery 53.1→77.3%；Discovery outcome 36.1→67.9%；GPT-6 Astra 只读检查，Task 10项、Outcome 适用项、两者等权 | comparison | §3.3, Table 2, Appendix C.2, Table 7, pp.8,21–22 | 审计比例及评分公式，不是逐题人类真值 | source-verified |
| C8 | 完整法 20 题耗时 2.6–14.6h / USD 9.10–81.89；Claude Coding w/o Skill→完整法 1.8→9.1h、USD 8.90→43.38、总修订2→7；每回路上限12 | comparison | Appendix B.3, Table 6, pp.19–20 | 官方 API 费率含缓存读，表列 active wall-clock、费用 | source-verified |
| C9 | 每领域840条轨迹；Coding 243失败排除22启动失败，主类计数101/40/30/72；Discovery 414非满分=175部分＋239零分，主类124/101/29/160；盲随机复标每域30、主类 κ=.89/.72 | number | §4, Fig.5, Appendix D, Table 8, pp.8–9,21–23 | 条件分母、自动标注和一致性检验 | source-verified |

## Strengths & Weaknesses

- **可复现构建产物与负例测试值得借鉴。** 任务的 instruction、初始环境、grader、参考解、错误/无效提交不是混为一个答案文件；Plan Reviewer 与执行 Verifier 在不同阶段检查不同的失败类型，对分级自演化 benchmark 的任务设计尤其有参考价值。
- **评测覆盖与技能库覆盖是两个概念。** 15 域的 269 个技能来自已有评测工程经验，包含 GUI 与 Robotics 的构建条目，但正式比较只使用 Coding 和 Scientific Discovery；每域小型构建试验属于技能修订过程，不是各域正式泛化验证。论文不说明被测试的 solver 如何从历史任务学习、保持已掌握的技能或迁移到变体，也不证明 skills 能在真正陌生域自动增长。
- **对照不是预算匹配，也不是同题配对试验。** 有技能和无技能两组都是完整构建，控制了角色、prompt、builder/harness 和用户请求，但各自产生不同题目和评分器，实际修订和投入明显不同。AutoBencher 和 Benchmark-Agent 属于重新实现，Naive Agent 则是直接提示基线；静态问答与交互环境的任务难度、评价信号也有差异，主结果无法完全隔离技能内容、严格验收与预算的作用。
- **区分度不是效度，效度 audit 也不是人工金标准。** IRT/CTT 使用单套 20 题和 14 模型计算，未给出独立模型谱系、重跑种子或任务分布变更时的排序可靠性。ABC 独立 GPT-6 Astra 审计提供二元 checklist 证据，虽要求实际代码/数据支持，仍是 LLM 判定，不是人类 gold，也不是所有潜在对抗提交都已拒绝。尤其可将同一错误实现分别交给自评 grader、独立 grader 与人工 oracle 看分歧，防止把模型区分度提升当成验收正确。
- **从论文到未来 benchmark 的因果链有选择边界。** corpus 只保留可访问 GitHub 且可完成双提取的来源，经 LLM 识别、语义聚类与逐域试建修订筛选。正式任务采用真实公开来源，但文中没有给出构建库 vs. 生成任务的独立来源层隔离验证，也没有隔离公开历史代码被 solver 训练见过的可能。删除 Git history、锁定环境与隐藏测试可减少运行时泄漏风险，但不是训练污染清零。
- **成本和停止条件仍是难点。** Reviewer 接受是自反馈回路的停止信号，部分回路达到修订上限；仅称“独立角色”不能保证不同基础模型、不同误差模式或人在循环内。后续更有价值的是在明确冻结的评测协议下，同时衡量样本的真实可解性、错误解拒绝率、重复运行可靠性、技能更新造成的旧能力回退，而不是只追求生成更难的题目。

## Mind Map

```mermaid
mindmap
  root((BenchSage))
    Problem
      无可执行评测的构建先验
      构建者自检偏差
    Method
      Design card 与 Repo workflow
      Design Build Verify
      计划审查反馈
      clean-copy 验证反馈
    Results
      两领域三种 builder
      区分度与排名可靠性
      ABC LLM 审计
      失败轨迹与构建成本
```

## Notes

对自演化评测设计的相关性：可参考“任务来源与验收规则分离”“正解、无效解、错解和损坏无关状态的负例”以及构建级别的日志/版本契约，尤其避免定义任务后只测试自己的 gold path。将任务原题、相似变体与环境自主探索分别作为评测对象，需要明确每个阶段可见信息、历史技能的准入及删除规则；BenchSage 没有完成这一部分，因而只能作为 benchmark-construction/validity 的相邻证据，而不是 L2/L3 自演化能力已经得到验证的工作。代码地址见原文，未独立运行仓库。

[原文 v1 PDF](https://arxiv.org/pdf/2612.40707v1) · [arXiv 版本记录](https://arxiv.org/abs/2612.40707)
