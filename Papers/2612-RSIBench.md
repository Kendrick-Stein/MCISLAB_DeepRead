---
title: "RSIBench: Can AI Agents Improve Their Own Harnesses?"
authors: ["Yuxuan Zhang", "Haoxiang Cao", "Weicheng Gu", "Weichu Xie", "Hao Zhang", "Yiwen Xie", "Zhishang Xiang", "Junwen Miao", "Dingjie Song", "Zining Huang", "Liya Zhu", "Jiarong Liang", "Cong Wei", "Rui-Jie Zhu", "Ruoxi Ning", "Haohang Huang", "Xuan Lu", "Wenlong Deng", "Jingzhe Ding", "Yifu Luo", "Zehao Jin", "Zelin Zhao", "Hao Yu", "Shukai Liu", "Siwei Wu", "Zhiheng Lyu", "Jiajun Shi", "Yu Wang", "Yueyang Wang", "Yuxuan Wu", "Jingyuan Zhang", "Han Zhou", "Penghui Du", "Xingwei Qu", "Haodong Duan", "Ziyang Wu", "Cheng Luo", "Jun Feng", "Yuyu Zhang", "Mohan Zhang", "Xiaoyu Shen", "Yaxin Du", "Chengyi Yang", "Zhiling Yan", "Yuwen Li", "Haotian Luo", "Xian Wu", "Jiajun Wu", "Shaoyong Li", "Yipeng Zhu", "Zhengkang Guo", "Tuney Zheng", "Jian Yang", "Yuhao Wu", "Chenghua Lin", "Ge Zhang", "Dongfu Jiang", "Ping Nie", "Rui Meng", "Wenhu Chen", "Shen Yan", "Kelsey R. Allen"]
institute: ["University of British Columbia", "Vector Institute", "Canada CIFAR AI Chair", "University of California, Berkeley", "Caltech", "University of Waterloo", "Carnegie Mellon University", "Lehigh University", "Georgia Institute of Technology", "University of Oxford", "University of Manchester", "University of California, Santa Cruz", "Google", "Columbia University"]
date_publish: "2026-12-24"
venue: "arXiv"
tags: ["self-evolving", "task-planning"]
url: "https://arxiv.org/abs/2612.41450"
arxiv_id: "2612.41450"
doi: ""
cite_key: zhang2026rsibench
code: ""
rating: 5
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-27"
---

## Summary

RSIBench 把递归自改进落实为固定模型权重下的 harness 演化：当前 Pi harness 既负责完成训练任务，也负责分析轨迹、提出下一版代码或资源修改，通过训练门控才继承。七个模型在任务加权的 held-out 汇总上都有正增益，但每个模型与领域组合只搜索一次；论文最值得关注的证据是一个通过训练门控的修补程序在目标任务的候选轨迹中从未触发，因而不能把提分直接归因于该程序。〔C1–C3、C8〕

## Problem & Motivation

只让固定 agent 迭代外部工件，或由固定 meta-agent 搜索不同 harness，无法体现“上一轮改过的系统也参与下一轮修改”的递归条件。另一方面，训练任务用于选择 patch；若直接拿同一批任务判断系统是否获得新能力，就会把选择方差、偶然成功、训练任务上的特化混入评估。作者将两件事区分：继承修改版 harness 并继续演化的程序性条件，以及在独立 held-out 任务上获得真实净增益的实证条件（§§2.1、3.1–3.3）。

## Method

- **可编辑面**：Pi harness 的六类共享资源（Prompt、Rules、Skills、Hooks、MCP、Workflow），以及十二个源码模块（如 Agent Loop、Coding Session、Observation、Context、Compaction、Tool Runtime），允许由 agent 调整。模型权重、外部任务及其 verifier、sandbox、权限、工具版本和预算仍固定。〔C1〕
- **循环**：当前版本 H_t 执行任务，保留对话、工具结果、产物、得分与历史提案反馈；同一个版本的 harness 据此提出候选。外部 controller 独立验证修改边界与能否启动，并负责训练评价和预算。通过才将候选设为 H_{t+1}；否则保留 H_t。〔C1〕
- **训练 admission**：候选平均训练分必须严格高于 incumbent 的缓存分，至少两题平均分提高，且任何原来平均分为 1 的任务不能降到不高于 1/3；一些运行还使用每题一次的初筛。最终初始、演化后版本用同批未参与提案和筛选的 held-out 任务、verifier、重复协议及预算比较，而不是用训练门控分充当泛化指标。〔C2〕
- **任务及指标**：100 道带外部 verifier 的任务，Terminal、Environment Learning、SWE、Science 四域分别 15、15、8、12 个训练题，同数测试题；主实验每个模型×领域各一次五轮搜索，每轮一候选；完整评估每题三次（k=3），held-out 指标对重复测试取平均，再按任务数加权（不是跨独立演化种子的平均）。RSI lift 为 H_5 与 H_0 的 held-out 百分比分差。〔C3〕

## Key Results

| 模型 | 最终总分 | RSI lift（pp） | 每 held-out 任务成本（含搜索及评估） |
|:--|--:|--:|--:|
| Claude Opus 5 | 44.75 | +8.33 | USD 294.30 |
| Kimi K3 | 28.29 | +7.05 | USD 57.74 |
| GLM-5.3 | 34.74 | +3.44 | USD 146.77 |
| DeepSeek V4 Pro | 34.56 | +2.67 | USD 26.71 |
| Claude Opus 4.8 | 35.61 | +2.44 | USD 154.12 |
| GPT-5.6-Sol | 33.17 | +1.78 | USD 61.82 |
| GPT-5.5 | 29.91 | +0.55 | USD 103.72 |

表 2：上述是四个不同领域各自演化所得 harness 的任务加权汇总；不能当作一个跨领域统一 harness 的成绩。Opus 5 在四域均上升；GPT-5.5 的 Science 降低 8.33 pp。〔C4〕

- **能否叠加改进**：28 个五轮搜索共有 140 轮，接受 32 次修改；21 个搜索至少接受一次，16 个最终 held-out 上升、1 个持平、4 个下降。8 个有多次接受的搜索中 7 个 held-out 上升。作者还在 Kimi K3 的 Environment Learning 轨迹发现继承的提醒规则确实在后续提案时触发：它在第 3、5 轮触发后分别检查 diff 和自检结果，两轮均获接受（§4.2、附录 E.1.3）。这支持递归路径实际参与，但不是该规则带来增益的反事实证明。〔C5、C6〕
- **正例也有回归**：Opus 5 在 SWE 第 3 轮引入有时限、一次性的结束前复核。候选训练从 14/24 提到 15/24（保留部分延后任务的缓存分），最终 held-out 从 16/24 到 19/24，候选训练与 final held-out 复核实际分别出现 16/24、19/24 次。但有一项 held-out 从 3/3 降到 1/3，说明总体提分和保持已会任务仍有冲突（附录 E.1.2）。〔C7〕
- **关键反例**：附录 E.2.1 / 图 9 的 GPT-5.5 Terminal 是主表之外的辅助搜索。Meta-agent 修掉真实 Bash runtime 错误，但原失败轨迹已经自行恢复该异常，真正失败发生在随后的清理动作破坏最终状态。候选训练从 33/45 提到 35/45，目标任务从 1/3 到 2/3，三条候选目标轨迹却 0/3 触发修改分支；全 45 条训练轨迹仅一条触发。最终 held-out 从 25/45 降至 22/45。接受这个 patch、改进训练分、以及被诊断机制实际贡献于目标任务，是三个不同的判断。〔C8〕
- **跨领域迁移**：三模型测试四域之间的 12 个有向非对角迁移，平均 lift 分别 Opus 5 +5.00、GPT-5.6-Sol −0.89、GPT-5.5 −0.53 pp。Opus 5 的正均值对共用 Terminal baseline 敏感，移除以 Terminal 为测试目标的三格后为 −0.25 pp。〔C9〕
- **模块及稳定性**：主实验按接受过的模块分组，九个仅改执行模块的搜索均在 held-out 上升，均值 +8.14 pp；仅改 Prompt/Prompt Loader 的六个搜索只有四个上升，均值 +1.87 pp。这是选择后的观察分组，不是等预算随机干预。单模块 Terminal 运行中，Prompt 对 Opus 5 为 +15.56 pp、对 DeepSeek V4 Pro 为 −4.44 pp；另行初始化的两项 30 轮 Terminal 搜索均在末尾连续 26 轮无新修改获接受。〔C10、C11〕

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 固定模型和评测环境，同一 Pi harness 执行训练并提出修改，可改 6+12 个资源/源码模块，独立 controller 判定继承 | benchmark-setting | §3.1–3.2、图 2、附录 B.1–B.2 表 6 | 两层修改面与外部控制器分离（转述） | source-verified |
| C2 | 候选与缓存 incumbent 比较：均分严格增加、至少两题改善、原满分题不得降至 ≤1/3；部分运行初筛；held-out 后测 | benchmark-setting | §3.1–3.3、附录 B.3 式 (6) | 三条件同时满足，缓存而非配对重测（转述） | source-verified |
| C3 | 100 题、四域分别 15/15/8/12 训练及同量测试；七模型×四域=28 次五轮搜索各组合仅一次 | benchmark-setting | §3.2–3.3 表 1、§4.1、§6 | 50 train / 50 test；score 对测试题加权（转述） | source-verified |
| C4 | 表 2 七行最终总分/lift/成本如正文，Opus 5 四域正增益，GPT-5.5 Science −8.33 pp | number | §4.1、表 2 | 表列按 50 held-out 任务加权且计入搜索及评估成本（转述） | source-verified |
| C5 | 140 轮接受 32 次，21 个有接受的搜索中 16 增、1 平、4 降；8 个多次接受中 7 增 | number | §4.1、附录 D.2 表 8–10 | 按接受次数分组的最终评测（转述） | source-verified |
| C6 | Kimi K3 Environment Learning 在第 1 轮修改 stopping rule；第 3、5 轮收到此前加入的提醒后检查 diff / 自检，均获接受 | causal-mechanism | §4.2、附录 E.1.3 | 轨迹中确认提醒在提案会话触发；非因果干预（转述） | source-verified |
| C7 | Opus 5 SWE R3 训练 14/24→15/24（有缓存），held-out 16/24→19/24；复核候选训练 16/24、final held-out 19/24；其中一题 3/3→1/3 | comparison | §4.2、图 3、附录 E.1.2 表 16 | 实际复核触发计数与任务级结果（转述） | source-verified |
| C8 | 辅助 GPT-5.5 Terminal：训练 33/45→35/45、诊断任务 1/3→2/3、目标任务分支触发 0/3、全训练 1/45 触发；held-out 25/45→22/45 | causal-mechanism | 附录 E.2.1、图 9、PDF 印刷页 33 Mechanism audit | 异常已经恢复而后续清理破坏状态；该 patch 不解释目标任务增益（转述） | source-verified |
| C9 | 跨域均值 Opus 5 +5.00、Sol −0.89、GPT-5.5 −0.53 pp；移除 Opus 5 三个 Terminal-targeted 项后 −0.25 pp | comparison | §4.3、图 4、附录 D.3 表 11 | 共享目标域 baseline 敏感性（转述） | source-verified |
| C10 | 接受执行模块的九个运行均增，均值 +8.14 pp；仅改提示六个四增均值 +1.87 pp；单模块 Prompt Opus 5 +15.56 pp、DeepSeek −4.44 pp | comparison | §4.4、表 3、附录 D.4–D.5 | 观察性分组与单模块另起搜索需分开（转述） | source-verified |
| C11 | 两项独立初始化 30 轮 Terminal 搜索最后 26 轮无接受；Sol 初始 48.89 到 53.33 held-out，Opus 5 未接受修改且 held-out 66.67 | number | §4.5、附录 D.6 表 13 | 缓存阈值和回归否决可能阻塞后续选择（转述） | source-verified |

## Strengths & Weaknesses

**优点**：相比仅确认外部工件收敛，把可编辑 harness 同时放进任务执行路径与修改提议路径，可以观察继承机制是否如设计发挥作用。尤其图 9 不是展示几个成功轨迹，而是揭示一个真实 bug 修复也不等价于可复用技能：原失败的最终原因不在修复的中间异常，候选提分时又未执行修改分支。

**局限**：训练分拿缓存 incumbent 比较，可把采样误差带入选择，并可能让搜索被偶然高的 incumbent 卡住。每个模型×领域仅一次搜索，held-out 重复测量不能估计新搜索的稳定成功概率。§6 明确指出缺少固定 H_0 proposer 对照及中间接受版本的 held-out 对照，不能把搜索本身的收益与递归 proposer 的独立贡献分开。训练 gate 只禁止特定严重回归，不保证已会任务持续保留。任务来自命令行、代码、数字环境学习、Science，并非 GUI 操作基准或实体机器人；本论文不能作为 GUI/机器人自演化的直接性能证明。

## Mind Map

```mermaid
mindmap
  root((RSIBench))
    Problem
      Harness 递归演化
      区分训练选择与留出泛化
    Method
      固定权重与评测
      18 类可编辑模块
      轨迹提案与外部门控
    Results
      一次搜索的正负迁移
      训练提分未触发修改分支
      长搜索停滞
```

## Notes

与 GUI/Robot-use Agent 的自演化研究相关的切入点不是仅再做一个 harness optimizer，而是给知识/技能的 admission、实际参与、客观效果和保持/迁移分别定义观测量。可用图 9 建立有针对性的 causal test：先确认历史错误的最终因果链，再记录修复路径何时触发，设置匹配采样和预算下的介入/非介入对照，最后独立留出任务与旧已会任务做评价。上述是本文证据支持的研究启发，不是作者已完成的 GUI 机制实验。

- 主来源：[arXiv v1 全文](https://arxiv.org/html/2612.41450v1)、[PDF](https://arxiv.org/pdf/2612.41450v1)（2026-12-24）；论文首页所列项目站点 [rsigym.org](https://rsigym.org/)，本文未验证其实现/API/授权。
- 独立核查者于 2026-12-27 对照 v1 全文及 PDF，11/11 项原文一致；不表示独立复现。
