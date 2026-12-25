---
title: "Recurva: Explicit Recursive Self-Improvement via Nested Loops"
authors: ["Yilong Xu", "Zilin Wang", "Hangyu Ran", "Shuangjie Fan", "Zhuang Yu", "Minrui Xu", "Jiaqi Yuan", "Haochen Tan", "Zhong-Zhi Li", "Chang Shu", "Zihao Zhou", "Xiao Liang", "Shiyu Ni", "Jingzhe Zhu", "Shijie Zhang", "Qingqing Sun", "Yinhong Liu", "Zhijiang Guo"]
institute: ["LARK, HKUST(GZ)", "Ant International", "CityU", "UCAS", "University of Cambridge", "University of Liverpool", "UCLA", "HKUST"]
date_publish: "2026-12-17"
venue: "arXiv"
tags: ["agentic-RL", "LLM"]
url: "https://arxiv.org/abs/2612.29132"
arxiv_id: "2612.29132"
doi: ""
cite_key: xu2026recurva
code: "https://github.com/LARK-AI-Lab/Recurva"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-25"
---
## Summary
Recurva 提出了一套算法无关的嵌套循环（nested-loops）协议与运行时基础设施，将递归自我改进（RSI）中隐式的“改进机制优化”显式化、隔离化与可诊断化。该框架通过模块化 Loop Layer 严格隔离方法可见反馈（$X$）与密封留出评估（$Y$），并结合跨层嵌套策略、分层资源记账、不可变快照与事件日志，支持对多层级 RSI 算法进行受控实验与归因分析。在基于 Recurva 实现的 Harness² 案例中，系统在 CyberGym 上将漏洞复现率从 28.47% 提升至 42.87%，而在缺乏客观在线反馈且基线余量有限的 Harvey LAB 上无显著增益，并进一步在 WorkBuddy Bench 的 A/B 诊断中定位出噪声阈值与内层过拟合瓶颈。〔C1、C4、C6、C9〕

## Problem & Motivation
现有 self-improvement 方法（如迭代更新 prompt、权重或 agent harness）虽然能提升任务分数，但递归自我改进（RSI）的核心要求是“改进过程本身也能被持续改进”，而非仅靠固定改进规则堆叠单层收益。在实践中，大多数声称具备 RSI 能力的系统其递归效应是隐式的，面临三个方法论障碍：（1）仅凭任务性能曲线（甚至二阶差分 $\Delta J^{(t+1)} - \Delta J^{(t)} > 0$）无法区分“更好的系统状态 $\theta$”与“更好的改进机制 $f$”；（2）当系统状态、任务难度和计算预算同时变化时，收益难以归因；（3）若改进方法在优化过程中直接消费评估反馈，会造成数据泄露并把局部 test-time search 过拟合伪装成泛化能力提升（pseudo-RSI）。因此，研究 RSI 中的“R”需要专用基础设施，把“改进什么、如何改进、如何隔离评估”变成一等（first-class）可控对象。

## Method
Recurva 将 RSI 抽象为两个核心协议原语及其对应的模块化运行时架构（将在 `https://github.com/LARK-AI-Lab/Recurva` 开源）〔C1、C2〕：

1. **Nested-Loops 协议（§3）**：
   - 将单层改进过程形式化为 $\theta^{(t+1)} = f_\psi(\theta^{(t)}, J)$，其中可变状态 $\theta$ 可以是 prompt、tool、agent harness 或经验库等离散非可微工件；改进规则 $f_\psi$ 由外层状态 $\psi$ 参数化。
   - 外层循环按 $\psi^{(s+1)} = g(\psi^{(s)}, \Upsilon(\psi^{(s)}))$ 优化 $\psi$，并通过在相同初始状态、任务与预算下运行内层循环来评估 $\Upsilon(\psi)$（衡量内层产生的改进效率 $\Delta J$）。
   - 该接口在层级间同构，可自然组合扩展到三层及更深层次（如用第三层优化 $g_\omega$），无需新增协议抽象。与梯度元学习（如 MAML）不同，Recurva 直接作用于离散非可微工件。

2. **Loop Layer 运行时架构（§4.1，Table 1）**：
   - 每个 Loop Layer 是自包含的改进单元，由 Optimization targets（不可变快照存储）、Method、Evaluation（可选共享 Executor 一次执行供双通道复用）、Feedback ($X$)、Held-out evaluation ($Y$)、Budget 和 Inner layers 组成。
   - **$X/Y$ 反馈严格隔离**：$X$ 通道按可配置反馈策略向 Method 释放校准信号（轨迹、诊断指标等）用于生成候选；$Y$ 通道记录密封的留出评估结果，仅用于运行结束时的 candidate retention，对本层 Method 及基于反馈的早停条件完全不可见，从而阻断数据泄露。
   - **四类功能模块**：Data and protocols（`types`）、Execution and scheduling（`runtime`、`sdk`、`budget`、`models`）、Persistence and recovery（内容寻址不可变快照 `store` 与只追加事件日志 `journal`，支持中断恢复）、Observation（只读运行树/报告 `report` 与 `tensorboard` 曲线）。

3. **Nesting Mechanism 跨层机制（§4.2，Table 8）**：
   - **Declaration & Authorization**：父层通过 `LayerDefinition.inner` 和 `NestingPolicy` 显式声明可调用的子层、允许覆盖的内层目标/参数、可观测的结果字段（默认仅暴露状态、保留候选和资源开销，读取子层 $Y$ 需显式授权）以及子层预算上限。
   - **Invocation & Scheduling**：外层 Method 或受信任 Evaluator 通过 `sdk` 的 `Children.run` / `Children.gather` 发起子层调用；`runtime` 按策略鉴权、计算确定性 `run_key`，并在返回前通过 `project` 投影为 `ChildView`。
   - **Hierarchical Accounting & Recovery**：子层资源消耗（token、费用、耗时、评估次数、步数、子运行数）向上汇总到祖先账本，硬限制触发子树终止；恢复时已完成的子层运行按 `run_key` 直接复用，未完成的从检查点续跑。

4. **案例实例化：Harness²（§5.1，Table 2）**：
   - 在冻结模型权重的前提下，将 Harness² 映射为双层结构：Loop Layer 1（内层）在单任务上运行基准 rollout（`base1`），并行派发流程改进者（`inv1`）与领域知识改进者（`dom1`），盲选（$k=1$）合并为 `agg1` 并提炼经验教训；Loop Layer 2（外层）维护跨任务流共享的经验库（library），将采纳的 harness 与 lesson 折入供后续任务只读挂载，默认不向父层投影内层 $Y$ 记录。

## Key Results
实验在三个场景下验证了 Recurva 的可执行性与诊断能力（均在配对、在线分数盲测设置下运行）〔C3〕：

1. **CyberGym（Level 1，$N=1,507$，188 个开源项目、272 条任务流，Solver 与 Improver 均为 DeepSeek-V4.1-Flash-1017）**〔C3、C4、C5、C7〕：
   - **主结果**：Harness² 将漏洞复现率从 Base 的 28.47% 提升至 42.87%（$\Delta = +14.40$ pp，95% CI $[+12.21, +16.59]$，1.51$\times$），269 题由败转胜、52 题回退（胜负比 5.17:1）；全部 15 个最大项目（共 717 题）均实现提升（从 `serenity` 的 +3.4 pp 到 `librawspeed` 的 +32.6 pp）。
   - **采纳规则瓶颈**：事后统计的 H2 Oracle（四条内部候选分支任一通过即计分）可达 54.41%（较 Base +25.95 pp）；在 174 题（11.55%）上，无条件采纳的 `agg1` 失败而至少一个同级分支（`dom1` 113 题、`inv1` 105 题、`base1` 55 题）成功，表明瓶颈在采纳规则而非搜索本身。
   - **跨任务迁移条件**：同项目任务流中，位置 1（空经验库）增益为 +12.60 pp（29.77% $\to$ 42.37%），位置 2–8 提升至 +15.23 pp（27.23% $\to$ 42.47%）；而无共享代码库的跨项目混合流（$n=70$）仅增益 +7.14 pp（44.29% $\to$ 51.43%），说明跨任务迁移依赖共享上下文基底。

2. **Harvey LAB（Test-100，$N=100$，24 个法律实务领域，Solver 为 DeepSeek-V4.1-Flash-1017，Improver 为 GLM-5.3，离线密封 rubric 评委为 Kimi-K3）**〔C3、C6、C7〕：
   - **主结果**：宏观部分得分（macro partial）从 87.99% 变为 89.03%（$\Delta = +1.04$ pp，95% CI $[-1.08, +3.98]$，无统计显著性）。
   - **鲁棒性与精度权衡**：总交付率（delivery rate）从 97.00% 提升至 99.00%（挽救了 Base 失败的 3 题中的 2 题），但仅看双方均交付的 97 题，部分得分反降 $-0.71$ pp（90.71% $\to$ 90.00%）；全量 100 题上的严格全通过率（all-pass rate）从 13.00% 降至 8.00%。
   - **经验写入未被消费**：事件日志显示，尽管改进者在 300 次提议中有 297 次（99.0%）写入了新 harness，但求解器在全部 252 次非空库运行中对历史经验的有效读取次数为 0。

3. **WorkBuddy Bench（Office）外层策略 A/B 诊断（§5.4）**〔C8、C9〕：
   - 在 3 个类别共 20 个流任务上（`automation-workdir` 3/2/4、`doc-ops` 7/3/7、`data-file-ops` 10/5/9 对应流/验证/测试任务，全组件使用 DeepSeek-V4.1-Flash-1017），仅修改一条外层嵌套策略：P1 无条件保留经验，P2 授权外层读取内层留出验证集 $Y$，仅当采纳 harness 在 $Y$ 上严格优于基线（gain $> 0$）时入库。
   - **结果与诊断**：P2 将入库经验从 20/20 压减至 11/20，合并测试集平均 reward 从 P1 的 0.675 升至 P2 的 0.684（Seed 为 0.639），但 P2 $-$ P1 的 95% bootstrap CI 为 $[-0.042, +0.061]$，不具决定性优势。日志诊断揭示两个根因：（1）$> 0$ 准入门槛落在测量噪声内（单次增益噪声 1 sd = 0.019，P2 准入的 11 条中有 7 条落在 $\pm 1$ sd 内、10 条落在 $\pm 2$ sd 内）；（2）内层更新严重过拟合可见反馈 $X$（P2 在 $X$ 上平均增益 +0.022），却未能泛化到密封留出验证集 $Y$（P2 为 $-0.000$，P1 为 $-0.011$）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | Recurva 提出算法无关的嵌套循环协议，模块化的 Loop Layer 隔离方法可见反馈（$X$）与密封留出评估（$Y$），外层通过跨层嵌套策略优化内层改进机制 | sota-novelty | p. 1 (Abstract); pp. 4–10 (§3–§4, Table 1) | "algorithm-independent nested-loops protocol" ... "modular loop layers that separate method-visible feedback (X) from sealed held-out evaluation (Y), paired with cross-layer nesting policies" | source-verified |
| C2 | 论文给出 GitHub 仓库 `https://github.com/LARK-AI-Lab/Recurva` 并声明将开源 | license-code | p. 1 (Header, Abstract); p. 18 (§7) | "Github Page: https://github.com/LARK-AI-Lab/Recurva" ... "Recurva will be open-sourced to support systematic and transparent RSI research." | source-verified |
| C3 | Harness² 实证中（冻结权重、$k=1$），CyberGym L1 含 1,507 题/188 项目/272 流（DeepSeek-V4.1-Flash-1017）；Harvey LAB 含 100 题/24 领域（Solver DeepSeek-V4.1-Flash-1017，Improver GLM-5.3，Judge Kimi-K3） | benchmark-setting | pp. 10–12 (§5–§5.1, Table 3) | "keeps model weights frozen" ... "1,507 tasks, 188 projects, 272 streams" ... "Both DeepSeek-V4.1-Flash-1017" ... "100 tasks, 24 practice areas" ... "GLM-5.3" ... "Sealed rubric judge (Kimi-K3)" | source-verified |
| C4 | CyberGym L1（$N=1,507$）上 Harness² 将复现率从 28.47% 提至 42.87%（$+14.40$ pp，95% CI $[+12.21, +16.59]$，1.51$\times$），269 胜 vs 52 退（5.17:1），15 个最大项目全提升 | comparison | pp. 12–14 (§5.2, Table 4, Fig. 7b, Fig. 8a) | "28.47 to 42.87 (+14.40 [+12.21, +16.59])" ... "(1.51x), with 269 tasks flipping from failure to success against 52 regressions (5.17:1)" | source-verified |
| C5 | CyberGym L1 上事后 H2 Oracle 达 54.41%（较 Base $+25.95$ pp），174 题（11.55%）上 `agg1` 失败而至少一个同级分支成功 | number | p. 12 (Table 4); pp. 14–15 (Fig. 8b, §5.3 Finding 3) | "H2 Oracle (post hoc) ... 54.41 +25.95" ... "on 174 tasks (11.55%), agg1 fails while at least one sibling branch succeeds" | source-verified |
| C6 | Harvey LAB（$N=100$）上 macro partial 从 87.99% 至 89.03%（$+1.04$ pp，95% CI $[-1.08, +3.98]$），交付率 97% $\to$ 99%（挽救 2/3），97 题双交付部分分 90.71% $\to$ 90.00%（$-0.71$ pp），全量 100 题 all-pass 13% $\to$ 8% | comparison | pp. 12–15 (§5.2, Table 4, §5.3 Finding 4) | "87.99 89.03 +1.04 [-1.08, +3.98]" ... "97.00 99.00" ... "90.71 90.00 -0.71" ... "13.00 8.00" | source-verified |
| C7 | CyberGym 同项目位置 1 增 +12.60 pp、位置 2–8 增 +15.23 pp，跨项目混合流（$n=70$）仅 +7.14 pp；Harvey LAB 写入 297/300 次 harness（99.0%），但 252 次非空库运行中有效读取为 0 | causal-mechanism | pp. 13–14 (Table 5, §5.3 Finding 2) | "position 1 ... +12.60" ... "positions 2-8 ... +15.23" ... "mixed streams 70 ... +7.14" ... "297 of 300 proposals (99.0%), the solver recorded 0 verified reads" | source-verified |
| C8 | WorkBuddy Bench 3 类别共 20 流任务（3/2/4, 7/3/7, 10/5/9）上，P2 将入库经验从 20/20 降至 11/20，合并测试 reward 从 0.675（P1）至 0.684（P2，Seed 0.639），P2 $-$ P1 95% CI 为 $[-0.042, +0.061]$ | comparison | pp. 15–17 (§5.4, Table 6, Fig. 11a) | "P2 admits 11 of 20 lessons" ... "0.675 under P1 to 0.684 under P2 against 0.639" ... "[-0.042, +0.061]" | source-verified |
| C9 | WorkBuddy Bench 诊断显示 P2 的 $>0$ 准入门槛落入噪声内（1 sd = 0.019，7/11 在 $\pm 1$ sd、10/11 在 $\pm 2$ sd 内），且内层过拟合可见 $X$（P2 $+0.022$）未泛化至留出 $Y$（P2 $-0.000$，P1 $-0.011$） | causal-mechanism | pp. 16–17 (§5.4, Fig. 11b–c) | "held-out gain > 0 ... 0.019 sd ... 7 fall within ±1 sd ... 10 within ±2 sd" ... "X channel by +0.022" ... "(-0.000 for P2, -0.011 for P1)" | source-verified |

## Strengths & Weaknesses

**Strengths**
- **问题定义精准、直击“伪递归”痛点**：清晰区分了被动观察性能曲线二阶加速与主动控制/评估改进机制本身，提出的 $X/Y$ 反馈通道隔离切中了当前 agent self-improvement 评测中普遍存在的“test-time scaling 伪装成递归泛化”问题。
- **工程抽象克制且通用**：只用 Loop Layer 和 Nesting Mechanism 两个核心抽象就统一了单层改进、多层嵌套、分层预算控制与确定性断点续跑，不绑定具体搜索或优化算法。
- **反面与诊断实验极具研究诚意**：论文没有只报 CyberGym 的亮眼提升，而是刻意配对 Harvey LAB 划定“在线确定性反馈 $\times$ 基线余量”的乘性前提，并用 WorkBuddy Bench 单一策略 A/B 实验精准定位噪声下限与内层过拟合，极具方法论示范价值。

**Weaknesses**
- **实证仍停留在两层且未验证“真正意义上的外层算法改进成功案例”**：所有实验均为两层非参数 harness 改进（且 WorkBuddy Bench 的 P2 改动并未带来统计显著增益）；三层及以上嵌套的开销爆炸问题、以及基于参数更新（SFT/RL）的 RSI 目前仅停留在协议推导与 Roadmap 中。
- **缺少详细计算/费用开销对比**：尽管框架强调分层预算记账与边际收益递减分析，但正文实验表未系统报告 Harness² 相对 Base 的 token/费用倍数及壁钟时间开销，难以从成本收益比角度评估实际效率。
- **实验适配层差异与单次运行局限**：WorkBuddy Bench A/B 实验每个配置仅运行 1 次且仅 20 个流任务，统计检验力有限；此外作者也坦承其 CyberGym/Harvey LAB 的 adapter 与离线验证器与原论文实现存在细微差异（仅保证本文内部受控对比公平）。

## Mind Map
```mermaid
mindmap
  root((Recurva))
    Problem
      Implicit RSI risks pseudo-RSI
      Confounded states, tasks, and budgets
      Feedback leakage masks poor generalization
    Method
      Nested-Loops Protocol
        Inner loop updates system state
        Outer loop optimizes update rule
        Compositional multi-layer hierarchy
      Loop Layer Runtime
        X/Y feedback isolation
        Immutable snapshots and event logs
        Hierarchical budget accounting
      Nesting Mechanism
        Declaration and authorization policy
        Deterministic run_key and recovery
        ChildView observation projection
    Results
      CyberGym L1
        28.47% to 42.87% (+14.40 pp)
        Oracle 54.41% (adoption gap 11.55%)
        Shared codebase enables transfer
      Harvey LAB
        87.99% to 89.03% (not significant)
        Delivery 97% to 99%, all-pass 13% to 8%
        0 verified library reads across 252 runs
      WorkBuddy Bench A/B
        P2 gate cuts lessons 20 to 11
        Threshold sits in 0.019 sd noise floor
        Inner loop overfits X (+0.022) not Y (0.000)
```

## Notes
