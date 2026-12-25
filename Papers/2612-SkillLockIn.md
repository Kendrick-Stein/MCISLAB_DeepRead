---
title: "Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries"
authors: ["Xing Zhang", "Guanghui Wang", "Yanwei Cui", "Ziyuan Li", "Wei Qiu", "Fangwei Han", "Bing Zhu", "Peiyang He"]
institute: ["AWS Forward Deployed Engineering", "HSBC Holdings Plc., HSBC Technology Center, China"]
date_publish: "2026-12-23"
venue: "arXiv preprint"
tags: ["task-planning", "LLM", "agentic-RL"]
url: "https://arxiv.org/abs/2612.38463v1"
arxiv_id: "2612.38463"
doi: ""
cite_key: zhang2026skill
code:
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-25"
---

## Summary

PAWL（Paired Anytime-valid Watchdog for Libraries）把自演化 Agent 的技能库治理拆成技能边际作用测量、置信区间驱动的准入与退役、未决技能的证据分配三部分。在冻结 Solver 的代码与指令跟随任务中，方法改善了特定偏置反馈下的有害技能识别，但证据区间覆盖的是相对估计参照的判分残差，且 held-out 实验并未确立普遍准确率增益。

## Problem & Motivation

当技能库不断积累，低频使用的有害技能可能既不被删去也难以修正。原始成功计数把任务难度和技能的作用混在一起，并被乐观 Judge、技能路由的重新分配共同干扰。即便将成功计数按实际使用次数归一化，也只是修正分母，不能解决错误反馈或技能本身是否带来增益的问题。论文关注的是技能生命周期的决策可识别性，而非如何生成更好的技能文本（§3）。

## Method

- **任务匹配的对照。** Solver 权重冻结，一次 solve 最多注入一个自然语言技能，不含多技能组合。路由先选技能或放弃；默认以概率 0.15 随机扣留原本要调用的技能，运行无技能对照。对照结果和路由主动放弃技能的结果按任务合并形成共享参照，起初可用可执行的干净标签预热，积累五次在线无技能结果后默认丢弃预热数据。对于技能运行记录，使用当时已形成的参照而非未来数据，减小不同任务难度的混淆（§3、§4、Appendix B.1–B.2）。
- **估计对象与决策边界。** 记技能调用的 Judge 标签为 $y'_i$，当时任务的估计无技能成功率为 $\hat p_0(x_i)$，记录 $d'_i=y'_i-\hat p_0(x_i)$。每个技能的 time-uniform empirical-Bernstein confidence sequence 覆盖其实现路由序列中条件残差期望的加权均值，以允许重复检查及自适应取样。它并不天然覆盖真实技能成功率：条件期望还包含基于 Judge 的技能边际作用与估计参照误差两项。若参照准确，且 Judge 的错误率与是否使用技能无关、衰减系数固定为 $0<\kappa\leq1$，判分边际作用为真实边际作用乘以 $\kappa$；零阈值保留符号意义，但负准入门槛 $b$ 在真实效应尺度下变为 $\max(-1,b/\kappa)$。若两侧判分偏置不同、衰减随任务变化或参照存在偏差，则这个结论不自动成立（§3 Eq.4、§4、Appendix A.1–A.3）。
- **技能试用、准入与退役。** 新技能进入 shadow cohort。对累积残差均值区间 $[L,U]$，$U<0$ 判退役优先；shadow 技能满足 $L\geq b$ 时准入，默认 $b=-0.15$，严格正效用实验采用 $b=+0.02$；试用预算用尽且区间尚未决策则过期，不代表技能有害。默认最多 50 个 active 技能、10 个 shadow 位、60 次技能运行试用预算；扩展试用实验同时改变容量、插入节奏和时长。逻辑上需区分容量淘汰、过期与统计退役（§4 Algorithm 1、Appendix B.1）。
- **证据续采和候选竞速。** 未决技能可能因为新的竞争技能而分不到实验样本。保留最低路由机会可以解决这种停滞；可选的 successive-halving racing 在短暂预热后依观察均值分配更多后续预算，启发式丢弃较低排序者，而非对其作有害效应的置信判定（§4、§6.3、Appendix C.7）。

## Key Results

1. 在 MBPP+ 比较所有共同观察窗口的已筛选植入有害技能：模拟 false-pass 0.45 时，PAWL 退役 16/18、success-count 仅 2/18；false-pass 0.70 时分别为 8/18 与 0/18。检测比例优势的六种子配对聚类 bootstrap 95% CI 分别为 [0.56, 0.94] 与 [0.22, 0.61]。这些是受控植入实验，不是自然技能总体召回率（§6.1、Figure 2A）〔C3〕。
2. 相同记录重放中，默认 audit rate 的共享参照退役 66/98 harmful sequences；仅随机 audit 构造参照为 24/98，随机 AIPW 为 1/98。后者以较大重要性权重换取更少参照识别假设，有限预算下检测力较低。固定预算重放还受早期退役导致后续轨迹缺失的条件选择影响，不能作为完整在线效率比较（§6.1、Table 1、Appendix C.3 Table 6）〔C4〕。
3. 扩展 shadow 试用、MBPP+、模拟 false-pass 0.70、150 rounds 的筛选 natural-skill 实验中，PAWL 曾准入 15/18 helpful 与 0/18 harmful candidates；同残差的 point rule 却准入 13/18 harmful。PAWL 对 17 个有害候选作过期处理，1 个仍未决。结果支持该设定下更审慎准入，不证明所有候选都可在预算内被正确鉴别（§6.2、Appendix C.5 Table 8）〔C5〕。
4. 长时程下，两个 1,000-round MBPP+ live-Opus-judge、带 exposure floor 的运行共退役 12/18 筛选近中性技能（150 rounds 时 4/18）；退役中的 11 个基于可执行评分的描述性审计区间含 0、1 个低于 0。筛选分布、任务级审计权重与证书的路由运行级估计目标不同，因此不是 11 个已证实的误退役（§6.2、Appendix C.6）〔C6〕。在 IFBench，强模拟 false-pass 下无续采的 PAWL 同 count baseline 均为 0/9；实施 exposure floor 的两次 200-round 后续比较中，每组第一个有害植入技能在共 6/6 运行中退役，不等价于所有后续植入都被解决（Table 2、§6.1、Appendix C.7）〔C7〕。
5. **held-out 不是 SOTA 声明。** Table 9 的 PAWL 冻结库相对于相同题目、每臂三次 solve 的无技能对照的配对效应，在 MBPP+ 为 +0.05 pp（95% CI −0.34 至 +0.49 pp），HumanEval+ 为 +1.16 pp（−0.20 至 +2.93 pp），IFBench 与 BIRD-SQLite 的区间也跨零。Appendix B.3 明示 MBPP+ 和 HumanEval+ 测试先删除了植入技能；同任务每臂三次 solve。任务级聚类 bootstrap 合并三种子；MBPP+、HumanEval+ 无技能成功率已经分别达到 99.7% 和 95.7%。PAWL 库较小；append-only 在 BIRD-SQLite 中为 −2.61 pp（−5.17 至 −0.06 pp），但不能由此推论 PAWL 性能等价于无技能或稳定超越其他方法（§6.3、Appendix B.3、C.7 Table 9）〔C8〕。

## Evidence Ledger

以下 8 项由另一核查者独立比对 v1 全文；不代表实验结果被独立复现。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 冻结 Solver、单个自然语言技能、按路由任务估计残差；时序置信区间目标包含参照误差，不等价于可执行成功率或真实因果效应。 | mechanism | §3 Eq.2–3; §4 Certificate target; Appendix A.1–A.2, B.5 | 单次注入；置信区间针对加权条件残差。 | source-verified |
| C2 | 准入/退役用同一残差区间；只有指定 Judge 条件和匹配总体参照下零阈值具有真实符号含义，负门槛可能容许更多损害。 | guarantee | §4 Algorithm 1; Appendix A.3 Propositions 1–2; B.1 | 上界小于零退役；默认准入门槛 −0.15，严格 +0.02。 | source-verified |
| C3 | MBPP+ false-pass 0.45、0.70 植入退役 PAWL 16/18、8/18；count 2/18、0/18；相应配对优势区间 [0.56,0.94]、[0.22,0.61]。 | quantitative | §6.1 Figure 2A; Appendix C.1 Table 4 | 分母为共同观察窗口内同种植入样本。 | source-verified |
| C4 | 同轨迹重放，共享参照 66/98、仅审计 24/98、随机 AIPW 1/98。 | ablation | §6.1 Reference reuse; Appendix C.3 Table 6 | 默认 audit rate 0.15。 | source-verified |
| C5 | MBPP+ 扩展试用、FP 0.70 中 PAWL 15/18 helpful 与 0/18 harmful 曾准入；point rule harmful 13/18。17 harmful 过期，1 未决。 | quantitative | §6.2; Appendix C.5 Table 8 | 150 rounds，三种子汇总。 | source-verified |
| C6 | 两个 1,000-round 运行退役 12/18 筛选近中性技能；11 个退役审计区间含 0，1 个低于 0，不能解释为误退役率。 | limitation | §6.2; Appendix C.6 | 筛选/审计与证书目标不一致。 | source-verified |
| C7 | IFBench FP 0.70 两种规则均 0/9；另两个有 exposure floor 的后续研究共 6/6 首个植入技能退役。 | conditional comparison | Table 2; §6.1 Finding 1; Appendix C.7 Exposure and racing | 后续植入部分合并为重复项；不能外推全部技能。 | source-verified |
| C8 | Held-out PAWL MBPP+、HumanEval+、IFBench、BIRD 区间均含零；前两个测试移除植入技能；append-only BIRD 负效应。 | quantitative / scope | §6.3; Appendix B.3 Held-out value; Appendix C.7 Table 9 | 同任务每臂三次运行；冻结库测试，非在线学习。 | source-verified |

## Strengths & Weaknesses

**优点：** 按任务设置对照，将任务难度、技能调用机会与 Judge 偏置明确分开；把「不够证据」与「确实有害」作为不同决策，其价值超过只用任务成功次数打分。重放、在线生命周期和基于可执行评分的描述性审计区分得相对清楚。论文保留负结果，包括长期使用下近中性候选退役、任务覆盖不足与整体 held-out 无显著增益。

**局限：**

- 何时退役的理论保证需要的是有效的参照和 Judge 通道假设，而置信区间本身只涵盖条件残差。随机 AIPW 设计可减少参照模型假设，但本文重放中检测数量远低于共享参照；参考偏差、错误评判和时间变化仍需要单独校准。
- 真实世界技能往往组合调用且副作用有跨任务状态；本实验是代码与文本任务、一次解答一种自然语言技能、权重冻结，无 GUI 交互证据，不能称为可执行 GUI 技能库的持续保持实验。Live Judge 同时保留可执行反馈用于生成技能等路径，也不是完全无真值实验。
- 强有害与有帮助的自然技能在入库前先用可执行评测筛选，覆盖的源任务有限，不等价于无筛选库中的技能总体。频繁使用技能可能恰恰集中在某一类容易归因的开发任务，而下一阶段路由迁移仍是独立难题。
- 长期证书累积历史可能延迟发现原先有用的技能随后变差；尚未确立能应对版本变化的遗忘/修订机制或 whole-library 旧能力保持。
- Held-out 不支持笼统提分或等价性结论，尤其 MBPP+ 中基线近天花板。BigCodeBench-Hard 的低路由覆盖提醒：保留优质技能并不使其自动迁移。

## Mind Map

```mermaid
mindmap
  root((Skill Lock-In))
    Problem
      Task difficulty confounding
      Judge distortion
      Sparse exposure and displacement
    Method
      Task-matched skill withholding
      Predictable reference residual
      Anytime-valid interval
      Shadow gate and retirement
      Exposure floor and racing
    Results
      Planted harm detection
      Selective screened admission
      Long-horizon ambiguity
      No broad held-out accuracy gain
```

## Notes

可与 [[2612-Recurva]]、[[2612-BehavioralRubrics]] 放在技能治理、自演化评测的共同脉络中：Recurva 强调改进阶段与留出评价隔离，PAWL 强调技能生命周期中边际证据如何取得、何时有足够证据改变库。这里的统计认证目标不同于可执行的实际 GUI 能力；后续观察可区分 routing reach、调用成功、同任务 with/without skill 边际效应，以及旧任务集合上的持续保持/干扰，避免用任一单点指标代替全库稳定性。

全文版本固定为 arXiv v1（2026-12-23）；2026-12-25 本次核对 arXiv 官方提交历史仅列 v1，不将其他缓存标题误作新版本。原文称补充材料附实验实现，未确认任何独立官方公开 repo；不据此声称代码发布或独立复现。
