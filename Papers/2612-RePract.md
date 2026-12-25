---
title: "Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice"
authors: ["Zhiling Chen", "Jingzhan Ge", "Guanxiang Jing", "Ruimin Chen", "Mohsen Imani", "Farhad Imani"]
institute: ["University of Connecticut", "University of California, Irvine"]
date_publish: "2026-12-11"
venue: "arXiv"
tags: [manipulation, task-planning, embodied-reasoning]
url: "https://arxiv.org/abs/2612.18043v1"
arxiv_id: "2612.18043"
doi: "10.48550/arXiv.2612.18043"
cite_key: chen2026practice
code: ""
rating: 4
content_scope: "full-text"
verification_status: source-checked
date_added: "2026-12-25"
---

## Summary

RePract 将装配后的几何测量纳入执行反馈，利用未能恢复的状态调整仿真练习分布；coding agent 迭代修改独立的 recovery program，而不修改原有 nominal assembly program。作者在 Isaac Sim 练习、MuJoCo 评测的六项精密装配任务中报告总体成功 215/300，最强的 ASPIRE direct recovery 对照为 157/300。[C1–C3]

## Problem & Motivation

工件在接触、插入、啮合时可能看起来已经放好，实际仍有倾斜、偏移或未坐实。只从相机或动作执行报告判断成功，会遗漏现实中需要练习的失败。即使已有 recovery program，若继续从相同的仿真模型产生已会处理的场景，学习信号也会逐渐枯竭。因此本文将失败检测、恢复代码的改进和练习场景的调整组织成两个互相反馈的循环。

## Method

1. **建立固定 nominal program。** 用工作站校准、零件与夹具 CAD、指定目标位姿及公差在 Isaac Sim 搭建任务；coding agent 通过机器人接口撰写并调试装配程序。完成初始化后冻结该程序。每个任务仍需单独提供零件几何、装配目标和公差，作者未声称无需任务工程即可迁移。[C1]
2. **部署、检测、记录。** 工件释放并撤离后，用 laser profiler 与参考几何对准，测量横向偏移、深度和倾斜。未确认完成时调用当前 recovery program，并再次测量结果。保留 RGB-D、轨迹、夹爪状态、测量以及失败标签；优先考虑已抓取但未真正完成插入或坐实的接触失败。[C1, C8]
3. **从部署反馈选择仿真模型。** 改动模型的摩擦、柔顺性、传感误差等参数；以当前完整系统在相同失败记录布局上产生的失败类别分布，衡量模型与部署记录的吻合程度（Eq.1，带平滑的平均对数概率）。选中的环境则执行冻结的 nominal program，保存恢复接管时的状态，不把目标模拟器内部参数提供给 agent。无法产生某个失败类型时，可以从已有部署观测重建对应状态。[C1, C2]
4. **迭代恢复代码。** 从生成的状态中选择现有 recovery program 尚不能解决的样本，同时保留部分已解决状态和已装配成功的状态。多个 coding agent 分别从同一程序出发修改代码，最后与上一轮程序在相同的 16 个 Isaac Sim validation states 上比较；只有总成功数严格增加才替换旧程序。这样可避免验证集总分下降，但不是逐任务或逐状态的绝对不退化保证。[C1,C4]
5. **改善练习生成器。** Eq.2 为由当前程序新解决的状态分配练习信用，并结合相应失败类别在后续部署中的频率下降。新一轮向高信用的模型参数附近增加采样，按剩余失败频率重新分配练习数量；若反复出现的失败无法重现或仿真中改进未减少部署失败，则扩大参数搜索范围。这里更新的是程序和练习生成规则，不是训练底层 LLM 权重。

## Key Results

**评测协议。** 六项任务分别用同一批 50 个留出初始布局比较，练习使用 Isaac Sim、测试使用独立搭建的 MuJoCo；两者共享机器人运动学、校准和零件 CAD，接触求解器等设置不同。每回合限制 3,000 控制步，以释放后的 ground-truth 零件位姿和任务公差判定成功。[C2]

| 任务 | ASPIRE + Direct Recovery (Opus 5.5) | RePract (Opus 5.5) |
|:--|:--|:--|
| Gear Mesh Insertion | 40/50 | 43/50 |
| Bearing Insertion | 5/50 | 45/50 |
| Bushing Insertion | 34/50 | 37/50 |
| Shaft Insertion | 23/50 | 22/50 |
| Dual-Shaft Cover Assembly | 27/50 | 44/50 |
| Retainer Plate Placement | 28/50 | 24/50 |
| 总计 | 157/300 | 215/300 |

总体约 +19.3 pp；收益主要集中在接触失败占主导的任务，Shaft 和 Retainer 相较直接恢复对照却下降。原文 §4.3 将 R0、R1、R2、R3 的总体成功率分别报告为 45.0%、63.0%、66.0%、71.7%，说明实验中逐轮提高，而非证明任何分布上单调提升。[C3, C4]

**生成器是否能帮助新 agent。** Appendix B 只在 Gear Mesh Insertion 作控制消融：Frozen 和 Frequency-Only 在 R2/R3 的练习未提供当前程序不会解决的案例，Full RePract 为 12/16、13/16；Frozen 与 Frequency-Only 在 R2 实际只生成 12 个候选且已能解决，Table 3 用计划的 16 槽为分母；R3 仍无未解样本。Full R3 的 4 个倒置状态来自观测重建而非前向仿真，已解 retention 为 3。两个共享 checkpoint 用相同新部署记录比较各生成器，而不是各自完整独立运行三轮。新 agent 试验从零恢复程序出发，每组五个 coding agent、同等练习预算；更新后的生成器令相同 50 个评测布局上的平均成功数由 37.4 提高到 40.6，最终选中程序则从 37 提高到 39。五个候选在相同留出失败布局上的 pooled counts：gear tooth-tip recovery 从 2/25 增至 16/25；侧立、倒置各仅由 0/20→1/20。这不是 25 或 20 个独立布局。[C5,C6]

**物理实验。** 一轮恢复学习后，两项任务分别成功 8/10、10/10，ASPIRE 同为 Opus 5.5 的结果为 2/10、1/10。没有物理 direct-recovery 对照，场景在试验之间需人工复位，不能解释为无人监督的持续自演化。[C7]

**检测误差与恢复代价。** Appendix C 对同一 300 个 nominal execution（165 失败、135 成功）比较三种检测方法，program self-check、RGB-D verifier 与 laser inspection 的漏检各为 42、8、0，误报各为 0、5、21。采用扣除 95% 测量误差界的保守通过标准后，laser detection 的高敏感性会触发额外恢复：21 个本已成功的装配中，20 个仍成功、1 个被 recovery 动作破坏。可见检测和恢复的重要性并不等于加上 LLM 后一定更可靠。[C8]

## Evidence Ledger

8 项陈述经另一核查者独立比对 v1 全文；不代表结果被独立复现。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 每任务需 CAD、目标及公差；nominal program 固定，候选恢复程序仅在相同验证集总成功数严格增加时替换 | causal-mechanism | §§3.1–3.4, Fig.2 | 转述：两段程序分离；严格比较保留旧程序；部分已解状态用于保留能力 | source-verified |
| C2 | Isaac Sim 练习、独立 MuJoCo 环境测试；相同 CAD/标定、不同接触等物理设置；每任务 50 留出布局、3000 步、释放后的真实位姿验收 | benchmark-setting | §§4.1–4.2, Fig.3 | 转述：统一测试集和固定物理设置；agent 不读目标环境内部参数 | source-verified |
| C3 | RePract 215/300 vs. ASPIRE Direct Recovery 157/300；Shaft 22/50 vs.23/50、Retainer 24/50 vs.28/50 | comparison | §4.2, Table 1 | 表格计数及分项相加 | source-verified |
| C4 | 轮次总成功率 45.0%、63.0%、66.0%、71.7%；筛选只约束共同验证集总体成功数 | comparison | §4.3, Fig.4(A); §3.4 | 转述：固定初始程序，共用留出布局测试，逐轮总率上升 | source-verified |
| C5 | Gear 同一任务共享 checkpoint 消融中固定生成器两轮均 0/16（计划槽位；R2 实际只生成 12 个候选），Full 为 12/16、13/16；四个倒置状态从部署观测构建 | comparison | Appendix B.1–B.2, Tables 3–4 | 转述：变体共享轮次起点与记录，更新模型改变练习失败类别 | source-verified |
| C6 | 新 agent 每组五个、20 episodes 预算，平均 37.4→40.6/50，选中程序 37→39/50；tooth-tip 2→16/25，侧立/倒置均 0→1/20 | comparison | Appendix B.3, Table 5 | 表格及同任务、相同留出布局条件 | source-verified |
| C7 | 两项物理任务一轮后为 8/10、10/10，对照 ASPIRE 2/10、1/10，需人工复位；无真实 direct recovery 组 | benchmark-setting | §4.5, Table 2; §5 Limitations | 转述：10 个随机初始布置每任务；物理实验的人工复位限制 | source-verified |
| C8 | 165 失败检测方法漏检 42、8、0；135 成功误报 0、5、21；21 个误报恢复后有 1 个反变失败 | comparison | Appendix C, Table 7 and Measurement Uncertainty / Impact on Recovery Execution | 转述：保守公差引发误报；21 次额外干预中一次破坏已成功状态 | source-verified |

## Strengths & Weaknesses

- **测量和学习机制分开。** Laser profiler 的证据能表示成功条件以及偏差量，而不只是一个模型的成功判断；这让恢复代码有可检验的目标。实验还暴露了可观测性和错误干预的权衡，避免把完工检测当成零误差的 oracle。
- **验证筛选有实际价值。** 与「再试一次、重新改代码」不同，将失败状态分布和代码版本绑定，使得程序更新及其失败记录可追溯。但新程序只需改善验证集总数，无法单独保证已经拥有的每种恢复能力仍有效。
- **泛化边界明显。** 六套装配任务使用各自 CAD 和目标；生成器对新 agent 的收益仅在同一齿轮任务中验证。倒置、侧立等类别依然很难。不能将跨物理引擎、同任务新布局的测试等同于新零件、新流程或新机器人上的迁移。
- **LLM 的增量价值仍未隔离。** 与同模型的直接恢复和 ASPIRE 相比有可量化收益，但主表未把传统的状态机、精确传感反馈、CAD 约束下的已知异常恢复纳入匹配对照，也未系统给出等量代码生成成本对比；不能据此断定固定工业场景必须使用复杂推理。一个有意义的研究对照是相同测量、相同操作原语、相同初始状态下，比较手写闭环恢复、生成的冻结恢复和可持续更新恢复，并对重复已解决状态与未见异常分别评价。[C3,C5,C8]

## Mind Map

```mermaid
mindmap
  root((RePract))
    Problem
      接触失败外观易误判
      固定练习场景逐渐耗尽
    Method
      固定 nominal program
      几何检测与失败记录
      失败匹配与自适应练习
      独立候选代码和验证筛选
    Results
      sim to sim 同任务新布局
      实体两任务一轮
      新 agent 同任务生成器对照
      高敏感性产生额外恢复
```

## Notes

对 Robot Use Agent 研究，本文有用的不是泛泛地强调机器人能自我进化，而是区分已执行程序、可验证的动作结果、跨回合修改后的恢复程序以及反馈如何改变后续练习。评测若要支持能力保持和迁移，应额外测量同任务既有恢复类型的保留率、未见任务/零件上的迁移和不必要干预的代价。项目页仅有方法和实验展示，本次未找到独立代码链接。

[原文 v1 全文](https://arxiv.org/html/2612.18043v1) · [arXiv 版本记录](https://arxiv.org/abs/2612.18043) · [项目主页](https://repract.github.io/)
