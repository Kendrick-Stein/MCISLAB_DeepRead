---
title: "Are Self-Evolving Agents Continual Learners?"
authors: [Xiaoyin Chen, Yizheng Huang, Yinglun Xu, Ziyun Zhao, Emmett McQuinn, Julie Liu, Hope Yao]
institute: ["Mila – Quebec AI Institute", "Université de Montréal", "Google DeepMind"]
date_publish: "2026-10-19"
venue: arXiv
tags: [LLM, task-planning]
url: "https://arxiv.org/abs/2610.25858"
arxiv_id: "2610.25858"
doi:
cite_key: chen2026self
code:
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-11-25"
---
## Summary

作者冻结模型权重，把 ReasoningBank、GEPA 和 Meta-Harness 放进会切换任务分布的长序列，并在每个 checkpoint 回测新旧任务。三种方法在多数任务流上有总体收益，但同一个 harness 可以同时学会新流程、干扰尚未接触的流程，并在继续更新时丢掉旧收益。相同 API 上的 BFCL 工作流切换同时暴露了两条失效路径：共享规则被改写，以及旧记忆仍在库里却被错误的检索结果挤掉。（C1–C4、C9、C12–C13）[论文 §4](https://arxiv.org/html/2610.25858v1#S4)

## Problem & Motivation

单次 held-out 测试只能告诉我们某个 harness 快照表现如何。部署中的 agent 会带着同一个 harness 继续接收新任务，每次更新都可能波及过去做过的任务，也可能改变还没收到反馈的任务。论文把 continual learning 写成对整条更新轨迹的评估，令每个 checkpoint 都接受所有任务家族的 held-out 测试。这样可以定位某次收益维持了多久，以及哪一类任务为它付出了代价。[论文 §2–§3](https://arxiv.org/html/2610.25858v1#S2)

## Method

冻结 Gemini 3.6 Flash，三个方法从同一个空状态 ReAct harness 起步。每组提供 50 个训练任务与逐任务的二元成功反馈。每个 block 结束时冻结 harness，对流内每组的独立 held-out 样本各跑 8 次 rollout。每组 held-out 有 50 题，ScienceWorld 有 90 题。任务输入不给显式 group label，环境接口与任务内容仍可提供区分线索。（C1）[论文 §3.1](https://arxiv.org/html/2610.25858v1#S3.SS1) · [论文 §4.1](https://arxiv.org/html/2610.25858v1#S4.SS1)

| 漂移 | 训练顺序 | 随顺序改变的条件 |
|:--|:--|:--|
| Topic | BIRD-F1 → BIRD-Code → BIRD-TP | text-to-SQL 的数据库 schema 和局部约定 |
| Workflow | BFCL-Miss → BFCL-Base | API 目录相同。Miss 缺参数，需要询问。Base 参数齐全，额外询问会扣分 |
| Domain | ScienceWorld → BFCL-Base → BIRD-F1 | 从文本实验模拟器到状态 API 再到 SQL，观测与动作接口一起变 |
| Compound | BIRD-Code → BIRD-F1 → BFCL-Miss → BFCL-Base | 依次切换 topic、domain、workflow |

ReasoningBank 从已完成的 episode 蒸馏记忆，以 query 与记忆项的 embedding cosine similarity 做 top-1 检索，非空库上的注入没有最低相似度阈值。GEPA 根据收集的 rollout 反思并改写共享 system prompt 的 strategy 段。Meta-Harness 的 coding proposer 可编辑 prompt、memory、skill 文件与控制代码，候选要通过当前 sub-block 的 validation 才接受。（C2）[论文 §4.1](https://arxiv.org/html/2610.25858v1#S4.SS1) · [附录 D](https://arxiv.org/html/2610.25858v1#A4)

设 $A[t,k]$ 是第 $t$ 个快照对任务组 $k$ 的成功率，$B_k=A[0,k]$ 是该组的 seed 表现。$\mathrm{Term}$ 对最终快照的 $A[T,k]-B_k$ 取组均值，$\bar\Delta$ 再对全部演化后 checkpoint 取均值。Plasticity $P$ 用该组训练结束时相对 seed 的增益，可能包含来自更早 block 的迁移。Stability $S=-(\bar I+\bar F)$ 汇总两类下降，越接近零越稳定。

- $I_k$（pre-block interference）在该组训练开始前，计算已发生的 checkpoint 相对 seed 的下滑均值。超过 seed 的部分按零计。
- $F_k$（post-block forgetting）看该组训练结束到整条流结束之间丢掉多少成功率。结束时回升的部分按零计，因此中间降过又恢复的情况会漏掉。

[论文 §3.2，式 7–11](https://arxiv.org/html/2610.25858v1#S3.SS2)

## Key Results

### 总体收益掩盖了组间变化

Table 1 的四条流宏平均，单位为百分点（pp）。（C3）[Table 1](https://arxiv.org/html/2610.25858v1#S4.T1)

| 方法 | 终点增益 | 跨 checkpoint 平均增益 | Plasticity $P$ | Stability $S$ |
|:--|--:|--:|--:|--:|
| ReasoningBank | +2.5 | +2.0 | +3.3 | −1.9 |
| GEPA | +3.7 | +3.1 | +6.2 | −4.3 |
| Meta-Harness | +1.4 | +1.8 | +2.2 | −2.1 |

三种方法在 workflow、domain、compound 三条流上的终点增益和平均增益均为正。Topic drift 的终点分别为 ReasoningBank +0.3、GEPA −1.7、Meta-Harness −1.5 pp，三者的跨 checkpoint 平均增益均低于零。GEPA 在每条流的 $P$ 都最高。Figure 2 将 12 个方法 × 任务流点汇总，报告 $r=-0.72$、$p=0.008$。Meta-Harness 去掉 validation gate、每个 checkpoint 接受最佳候选后，topic 的 $S$ 从 −0.3 降为 −3.1，workflow 从 −0.5 降为 −5.5 pp。（C4–C6）[Table 1 与论文 §4.2](https://arxiv.org/html/2610.25858v1#S4.SS2) · [Figure 2](https://arxiv.org/html/2610.25858v1#S4.F2)

### 共享改写会让规则越界，也会覆盖原来的行为

在 compound drift 的位置 100，两轮 SQL 训练结束，GEPA 和 Meta-Harness 的全局指令都包含面向 BIRD 的 SQLite 探索要求。此时尚未训练的 BFCL-Miss 相对 seed 已分别下滑 6.8 和 4.8 pp。作者据演化后的 prompt 判断，SQL 的探索要求与 BFCL 的追问流程发生了冲突。Topic drift 中，GEPA 的 BIRD-F1 规则字符占比从本组结束时的 100% 降到流末的 40.2%，同期收益从 +7.5 变成 −2.0 pp。（C7–C8）[论文 §4.3](https://arxiv.org/html/2610.25858v1#S4.SS3) · [Figure 6](https://arxiv.org/html/2610.25858v1#A2.F6)

Workflow drift 提供了直接的行为读数。GEPA 学完 BFCL-Miss 后，在 Miss 上的澄清率是 29.8%，成功率比 seed 高 15.5 pp。接着学 BFCL-Base 后，回测同一批 Miss 任务，澄清率降至 11.2%，成功率的增益缩为 +2.5 pp。（C9）[论文 §4.3，Figure 3c](https://arxiv.org/html/2610.25858v1#S4.F3)

### 记忆留存和记忆调用是两个问题

ReasoningBank 在首个 block 结束后、某个任务组自己的 block 获得训练反馈前，只能召回其他组的记忆，论文记录到这些 checkpoint 的跨组检索率为 100%。在 domain drift 中，各组有了本组记忆后，跨域检索率降到 0%，平均 post-block forgetting 为 0.0 pp。（C10–C11）[论文 §4.4](https://arxiv.org/html/2610.25858v1#S4.SS4) · [附录 C](https://arxiv.org/html/2610.25858v1#A3)

BFCL 两个工作流更难分开。组间平均 nearest-match similarity 为 0.835–0.840，组内为 0.834–0.837。在 workflow 和 compound 两条流的结尾，52% 的 BFCL-Miss episode 和 46% 的 BFCL-Base episode 召回了对方的记忆。仅看 workflow drift，ReasoningBank 在 Miss 上的增益从本组结束的 +12.5 pp 回落到终点的 +4.5 pp。（C12–C13）[Table 4](https://arxiv.org/html/2610.25858v1#A3.T4) · [Figure 9](https://arxiv.org/html/2610.25858v1#A3.F9) · [论文 §4.4](https://arxiv.org/html/2610.25858v1#S4.SS4)

### 交错到达后，结果仍取决于更新方法

附录将 compound 的四组任务均匀随机交错。在这项对照里，GEPA 的终点增益从 +5.8 变为 +0.9 pp，ReasoningBank 从 +2.8 变为 +2.3 pp，Meta-Harness 从 +0.8 变为 +1.9 pp。Mix 没有单一任务组的训练边界，附录用终点和平均增益比较两种调度。（C14）[附录 A，Table 2](https://arxiv.org/html/2610.25858v1#A1.T2)

## Evidence Ledger

来源为 arXiv v1。状态记录独立核对的原文一致性。表中英文原话用引号标出，其他条目为表格数值或定位摘要。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 同一个冻结 Gemini 3.6 Flash ReAct 起点。四条 block 流每组 50 训练题，held-out 每组 50 题（ScienceWorld 90），每个边界执行每题 8 次 | benchmark-setting | §3.1、§4.1，pp. 4–6 | 训练 50，独立评测 50 / 90，重复 rollout 8 | source-verified |
| C2 | ReasoningBank top-1 无阈值，GEPA 改写共享 strategy，Meta-Harness 编辑 workspace 并用当前 sub-block 验收 | benchmark-setting | §4.1、§4.4、附录 D–E | “without a similarity threshold” / S1 / S2 / workspace validation | source-verified |
| C3 | 四流总体 Term.、平均增益、$P$、$S$ 如主结果表 | number | Table 1，Overall average | 2.5 / 2.0 / 3.3 / −1.9；3.7 / 3.1 / 6.2 / −4.3；1.4 / 1.8 / 2.2 / −2.1 | source-verified |
| C4 | 三种方法在 workflow、domain、compound 两项增益均正。Topic 终点 +0.3 / −1.7 / −1.5 pp，平均增益均负 | comparison | §4.2，Table 1 各流 Average | Topic 的 Term. / Δ̄ 为 +0.3 / −0.1、−1.7 / −0.1、−1.5 / −1.3 | source-verified |
| C5 | Figure 2 报告 $n=12$、$r=-0.72$、$p=0.008$。GEPA 在每条流的 $P$ 最高 | comparison | Figure 2 p. 9、Table 1 | 12、−0.72、0.008。GEPA $P$ 为 1.7 / 11.0 / 4.7 / 7.5。Compound 的 GEPA / Meta-Harness $(P,S)$ 为 (7.5, −3.3) / (2.9, −4.4) | source-verified |
| C6 | Meta-Harness 去 gate 后 topic / workflow 的 $S$ 从 −0.3 / −0.5 降至 −3.1 / −5.5 pp | causal-mechanism | §4.2 pp. 7–8 | “every checkpoint accepts the best candidate”；−3.1 / −5.5 | source-verified |
| C7 | Compound 位置 100 的 BFCL-Miss 相对 seed，GEPA −6.8、Meta-Harness −4.8 pp。作者在两套 prompt 中定位到 BIRD 指令 | causal-mechanism | §4.3 p. 8、Figure 6 p. 19 | −6.8 / −4.8；共享 SQLite 探索规则 | source-verified |
| C8 | Topic 的 GEPA，BIRD-F1 规则字符占比 100% → 40.2%，收益 +7.5 → −2.0 pp | causal-mechanism | §4.3 p. 9、Figure 3a、Table 1 | 100% → 40.2%；+7.5 → −2.0 | source-verified |
| C9 | 学完 BFCL-Base 后，workflow 的 GEPA 在 BFCL-Miss 上澄清率 29.8% → 11.2%，增益 +15.5 → +2.5 pp | comparison | §4.3 p. 10、Figure 3c、Table 1 | 119/400 → 45/400；+15.5 → +2.5 | source-verified |
| C10 | ReasoningBank 在 seed 之后、本组开训前的 checkpoint 跨组检索率为 100% | benchmark-setting | §4.4、附录 C，Figure 9 | 训练组尚无记忆时的各个 100% 单元格 | source-verified |
| C11 | ReasoningBank 在 domain drift 中有本组记忆后，跨域检索率 0%，平均 post-block forgetting 0.0 pp | comparison | §4.4 p. 10、Table 3、Figure 9 | 跨域 0%；$\bar F=0.0$ | source-verified |
| C12 | BFCL 两组最近邻相似度均值，跨组 0.835–0.840，组内 0.834–0.837。Workflow 和 compound 流末跨检索率 Miss 52%、Base 46% | number | §4.4 p. 11、Table 4、Figure 9 | 0.835 / 0.840、0.834 / 0.837；52% / 46% | source-verified |
| C13 | ReasoningBank 在 workflow drift 中的 BFCL-Miss 增益 +12.5 → +4.5 pp | number | Table 1、§4.4 | BFCL-Miss 的 $P$ 为 +12.5，Term. 为 +4.5 | source-verified |
| C14 | Compound 从 blocked 换成 Mix，终点增益变化为 GEPA +5.8 → +0.9、ReasoningBank +2.8 → +2.3、Meta-Harness +0.8 → +1.9 pp | comparison | 附录 A，Table 2 | 对应三个方法的 Blocked / Mix 行 | source-verified |

## Strengths & Weaknesses

- **同一任务组在多个时点回测。** $A[t,k]$ 把未学先退步、学完再退步和一直没学起来区分开。BFCL 固定工具目录，又提供可直接计数的追问行为，能把成功率变化追溯到具体决策。
- **相关性只描述这组设置。** 图中的点共享 backbone、算法与部分任务组。Compound 中 Meta-Harness 的 $P$ 低于 GEPA，$S$ 也更低，方法的排序并非在各流严格反向。主表没有报告跨任务流顺序或独立演化运行的方差。每题重复 rollout 能降低快照测量噪声。进一步检验 trade-off 需要改变顺序、重采样任务流，并考虑指标之间的关系。$P_k$ 和 $F_k$ 共用本组 block 结束时的分数，终点不变时，block 结束分越高，计算出的 forgetting 就可能越大。
- **方法比较同时改变了编辑范围、读取方式和接受规则。** Meta-Harness 有 validation gate，其低 $|S|$ 可以伴随较少的实际更新。论文的去 gate 对照锚定了接受策略的影响。若要定位编辑范围本身的作用，可固定 proposer、选择机制和预算，只改变更新全局生效还是按任务条件生效。
- **相似度均值不足以判定阈值的极限。** Table 4 显示跨组与组内均值接近，实际召回日志则说明本文的 top-1 确实经常跨 BFCL 工作流。要判断阈值能过滤多少错配，需要看实例级得分分布和阈值曲线。按缺失参数、环境状态或任务约束做适用性判断是一个待测假设。

## Mind Map

```mermaid
mindmap
  root((Self-Evolving Continual Learners))
    Problem
      新任务接续到达
      更新会影响未见组和旧组
    Method
      冻结模型并沿任务流更新 harness
      每个快照回测所有组
      分别度量 plasticity 和 stability
    Results
      共享策略会覆盖旧流程
      相似度检索会召回冲突经验
      领域分离时观察到较少的记忆干扰
```

## Notes

- **给 Evolve-Bench 的评测设计。** 同一个 GUI app 内安排语义近似但操作前置条件不同的任务对。例如同样要求导出报表，一组允许更新已有文件，一组要求先确认。用固定 actor 和 seed harness 跑完 A 组再跑 B 组，每次更新后冻结快照回测两组。分别记录新组收益、未训练组受损、旧组遗忘，以及 agent 是否在覆盖前做了正确的确认。交叉交换 A/B 的到达顺序，降低任务次序与难度的混淆。本文的实验环境是 SQL、状态 API 和文本模拟器，这个 GUI 工作流是衍生实验设计。
- **给 RSI-System 的可证伪假设。** 保持同一份 experience bank。在同预算下对比纯相似度、允许拒绝注入的相似度阈值、加任务前置条件校验的检索。记录召回内容的实际来源、是否适用、行为是否改变，再看终态成功。另用隔离的 verifier 回放代表性的旧任务，测出 global patch 的增益是否伴随已有行为退化。
- **与已有证据的关系。** [[Papers/2608-ContinualSkillBench]] 追问有序收益来自显式 skill 还是历史上下文。[[Papers/2610-GUIHARVEST]] 给出 GUI patch 的行为预测与验收设计。[[Papers/2608-Ouroboros]] 记录了部署更新和冻结快照的评测。本文的逐快照矩阵可用于连接这三类证据，检验被合入的更新在后续任务上如何产生和维持收益。归入 [[Topics/SelfEvolvingAgents-Survey]] 的纵向评测与跨任务干扰。
