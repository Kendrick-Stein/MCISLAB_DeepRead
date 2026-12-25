---
title: "When, Where, and How Experience Becomes Structure: Mechanisms for Recursive Self-Improvement in LLM Agents"
authors: [Siqi Dai, Jingqing Ruan, Bin Zhang, Zhiwei Xu, Lin Cheng, Ke Zeng, Zhongda Su, Feng Hong, Nan Jia, Wenxuan Shi, Dapeng Li, Chuanchen Luo, Yiqun Chen, Zongyang Ma, Xue Yan, Yang Li, Mingzhe Xing, Hangyu Mao, Bowei Dai, Zhizhao Zeng, Guoliang Fan]
institute: [Institute of Automation CAS, Meituan, Shandong University, Renmin University of China, Institute of Microelectronics CAS, Shanghai Jiao Tong University, Nanyang Technological University, Li Auto, Huazhong University of Science and Technology, Institute of Computing Technology CAS]
date_publish: 2026-11
venue: OpenReview
tags: [agentic-RL, task-planning]
url: "https://openreview.net/forum?id=X8epsNeCZk"
arxiv_id:
doi:
cite_key: dai2026when
code:
rating: 3
content_scope: full-text
verification_status: partial
date_added: "2026-11-16"
---
## Summary
这篇 survey 只讨论执行模型权重不变、靠改 Prompt / Memory / Skill / Harness 四类外部状态来自我改进的 LLM agent，用 Collect → Evaluate → Diagnose → Abstract → Update → Verify → Consolidate 七个分析功能逐项拆解 20 个代表性 update loop，看每个 loop 实际报告了哪些步骤。它的核心论点是：改动在后续任务里被复用，还不能算递归自我改进；要算 RSI，必须证明保留下来的状态进入了下一轮更新，并让下一轮的改动更有效。全文没有设实验章节、不报告自有结果，贡献集中在一套对比框架和一份评测议程（matched budget、selection 与 final test 分离、多轮纵向评估）。

## Problem & Motivation
执行反馈本身并不说明该改哪个组件：同一个 API schema 变更导致的失败，可以修 Prompt（指令换字段名）、Memory（存版本化 schema）、Skill（改请求构造过程）或 Harness（执行前参数校验），四者的作用范围、触发条件和维护成本都不同。已有 survey 按"改什么、何时改、反馈来源、自治程度"组织方法，作者认为它们漏掉了 update loop 内部的操作：用什么证据诊断、怎样把经验变成可复用内容、用什么测试决定保留。另一个混淆是把"后续任务复用了 artifact"直接当成 recursive self-improvement 的证据。

## Method
**范围**：task executor 权重冻结，updater 本身可以被训练（如 Memory-R1、Harness-R1、SkillOS 的 curator）。标题里的 structure 指这四类组件及其保留内容。

**四个组件按"保留内容如何影响执行"划分**（Table 1），不按存储格式或软件模块划分：

| 组件 | 保留对象 | 影响方式 |
|:--|:--|:--|
| Prompt | 指令、示例 | 直接进入 context |
| Memory | 可寻址的经验记录 | 按条件检索（selective recall） |
| Skill | agent 选择并执行的过程 | 调用与组合 |
| Harness | runtime 结构、接口、配置 | 运行时支撑、编排、治理 |

同一段文字的归类取决于用法：系统 prompt 中的规则算 Prompt，被检索出来的案例算 Memory，可被选中执行的过程算 Skill，dispatch / 校验逻辑算 Harness。ExpeL 因此被拆成两半：insight 进 task instruction 属于 Prompt，相似成功轨迹被检索属于 Memory。另给五个比较维度：persistence、proceduralization、enforcement、editability、governance burden。

**七个分析功能**：Collect（收集轨迹与反馈）、Evaluate（评估已有执行）、Diagnose（定位缺陷与修改目标）、Abstract（抽取可复用的事实/规则/过程）、Update（构造候选改动）、Verify（测试候选改动的效果与回归）、Consolidate（选择并保留，供后续执行和后续更新使用）。作者强调 Evaluate 针对已有执行、Verify 针对候选改动，两者不同；七个功能是分析工具而非固定流水线，可合并、跳过或在上线后再检验。

**三种模式**（Figure 3）按"什么被保留"区分：answer refinement 只改当前输出；persistent experience 保留 artifact 供后续任务继承（ExpeL、Voyager）；improver update 改的是产生更新的过程本身（SePO 的 proposer prompt、MemSkill 的 memory operation）。只有第三种，或保留状态确实进入了下一次更新的情形，才与 RSI 直接相关。

**主体**：§5–§8 按组件逐一梳理 Prompt（APE、OPRO、ProTeGi、TextGrad、GEPA、MIPRO、Promptbreeder、SePO、RHI）、Memory（A-MEM、ExpeL、ReasoningBank、RSIAgent、Mem0、Zep、MemGPT、MemRL、MemSkill、Memory-R1、Recuris）、Skill（Voyager、SkillWeaver、XSkill、Trace2Skill、AutoSkill、SkillForge、SkillOpt、CoEvoSkills、SLIM、SkillRL、SkillOS 等）、Harness（HarnessDev、Self-Harness、HarnessPro、HarnessFix、ModularRSI、AHE、AutoHarness、Meta-Harness、Harness-R1、JIT-Agent、Continual Harness、TTHE、MemoHarness、Harness2、RRSI、VERSE、Hyperagents、Harness-Zero）；§9 讨论再次更新的触发、跨组件协同更新、保留/修订/退役，以及改进过程本身被修改的情形；§10 给评测议程。

## Key Results
本文是 survey，没有自有实验。可以带走的结论分两类。

**Figure 5 的逐 loop 审计**：对每个 loop 标出七个功能各自由什么操作实现，未报告的标 NR（作者强调 NR 只表示该 loop 没报告这一步，不代表系统完全不做）。从表中能读出的模式：
- Memory 列的 5 个 loop 里有 4 个 Verify 为 NR（A-MEM、Mem0、ReasoningBank、MemRL），都没有在写入前单独测试每条记录；只有 Recuris 有 Verify（source + dev checks）。ReasoningBank 的成败判断由 LLM 给出，不使用 ground truth。
- Skill 类里 AutoSkill、SkillRL、SkillForge 的 Verify 为 NR；SkillForge 只在最终 held-out batch 上评估最终版本，没有逐个检验 commit 的改动。
- Harness 类的 Verify 普遍存在，但形式不同：Self-Harness 和 Recuris 在合入前做 regression gate，AHE 先上线到下一轮再根据结果保留或回滚。

**作者抓出的几个评测口径问题**（是本文最有信息量的部分）：
- Self-Harness 的 held-out 分数参与了候选接受，所以不能当作完全独立的最终测试，即便 proposer 看不到 held-out 轨迹。
- AHE 的 executor、debugger、evolver 用同一个 base model。
- 作者引用的 Wang et al. 2026b 在可比的反馈与推理预算下，把 harness evolution 与 parallel sampling、sequential refinement 对比：在其测试的 Terminal-Bench 设定中，harness evolution 并不稳定地更好，迁移也有限。
- 作者对 VERSE 的解读：在其研究的设定中，execution-based checks 才是 optimizer self-evolution 有收益的关键，实验并不表明无约束的自我编辑就足够。
- SWE-Skills-Bench：许多 Skill 不改变 pass rate，有些还增加 token 消耗。
- 真正修改"改进过程"的例子很少，而且都有边界：SePO 第二阶段冻结 proposer；Harness2 每个任务都从同一个初始 harness 出发，阶段指令与决策规则固定；Recuris 外层的提议与验证流程固定。

**评测议程**（Table 7）：五类对照，依次是同任务的 update 前后对比、有无组件、跨任务/模型/工具迁移、后续更新有无保留经验、从同一起点出发的不同改进方法。另要求区分 selection set 与 final test，cost 要计入候选生成与测试的开销，并记录 evaluator 版本。

## Evidence Ledger
> 核查源：alphaXiv PDF 镜像（OpenReview 页面有浏览器验证，未能直接抓取）；页码按该 PDF。独立 verifier 22 条中 21 条 source-verified，C2 contradicted 已从正文删除。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 四组件 × 七分析功能（Collect/Evaluate/Diagnose/Abstract/Update/Verify/Consolidate） | causal-mechanism | p1 Abstract | connects four components–Prompt, Memory, Skill, and Harness–with seven analytical functions | source-verified |
| C2 | ~~贡献列表与 Figure 5 计数不一致（19 vs 20 papers）~~ 已删除：渲染图为 20 papers / 20 loops，19 来自 PDF 残留文本层 | number | p4 §1; p11 Fig.5（渲染） | 20 papers / 20 loops | contradicted（已纠正，不进正文） |
| C3 | Figure 4 覆盖 40 篇代表性研究 | number | p9 §3.6 | links the operational definitions to forty representative studies | source-verified |
| C4 | Table 1 按影响方式区分四组件 | benchmark-setting | p7 §3.1 Table 1 | Direct context conditioning … Selective recall … Invocation and composition … Runtime support | source-verified |
| C5 | 范围：executor 权重冻结，updater 可被训练 | benchmark-setting | p5 §2.2 | leave the task executor's model weights fixed, though the updater itself may be trained | source-verified |
| C6 | 三模式；后续复用不能确立递归依赖 | causal-mechanism | p5 §2.2; p6 Fig.3 | Reuse in later tasks alone does not establish that recursive dependency. | source-verified |
| C7 | ReasoningBank 不用 ground truth 判成败，写入前不逐条测试 | comparison | p15 §6.1 | does not use ground-truth answers; … does not report a separate task test for each new item | source-verified |
| C8 | AHE 先试用再保留/回滚；三角色同一 base model | comparison | p10 §4.2; p24 §8.2 | keeps or reverts it … the paper reports that they use the same base model | source-verified |
| C9 | Wang et al. 2026b：可比预算下 Terminal-Bench 上 harness evolution 不稳定优于 parallel sampling / sequential refinement，迁移有限 | comparison | p26 §8.5 | does not consistently outperform those alternatives and transfers only to a limited extent | source-verified（二手转述，原文未核） |
| C10 | Self-Harness 的 held-out 分数参与 selection，不算完全独立测试 | comparison | p24 §8.3; p29 §10.1 | scores used for candidate selection cannot be treated as a fully independent final test | source-verified |
| C11 | VERSE：在其设定中 execution-based checks 是 optimizer 自演化收益的关键；双方权重固定 | causal-mechanism | p26 §8.6 | execution-based checks matter for the benefit of optimizer self-evolution in the studied settings | source-verified |
| C12 | SePO 第二阶段冻结 proposer | benchmark-setting | p28 §9.4 | the guidance does not continue to evolve simultaneously in the second stage | source-verified |
| C13 | Harness2 每任务从共同初始 harness 出发，阶段指令与决策规则固定；library 帮助后续改进 | benchmark-setting | p28 §9.4 | stage instructions and decision rules remain fixed | source-verified |
| C14 | 有目的选样、不估计流行度、分类未独立双编码 | benchmark-setting | p31 §10.6 | these classifications have not been independently double-coded | source-verified |
| C15 | SWE-Skills-Bench：许多 Skill 不改变 pass rate，部分增加 token | number | p21 §7.5 | many Skills did not change the pass rate and some increased token use | source-verified |
| C16 | 关键挑战：跨组件归因、长期有效性、独立验证 | sota-novelty | p1 Abstract | cross-component attribution, long-term effectiveness, and independent validation as key challenges | source-verified |
| C17 | 无自有实验，评测部分为议程 | benchmark-setting | p4 §1 contributions; p29 Table 7 | An evaluation agenda for the improvement process. | source-verified（由贡献列表与无实验节推断） |
| C18 | Recuris：修复失败 + 通过 dev regression 才接受；外层流程固定 | benchmark-setting | p17 §6.4 | outer process that proposes and validates changes remains fixed | source-verified |
| C19 | 作者单位与贡献标注（中科院自动化所、美团；Dai/Ruan 共一；Bin Zhang 通讯） | benchmark-setting | p1 author block | *Equal Contribution. †Project Lead. ‡Corresponding Author. | source-verified |
| C20 | Fig.5 Memory 列 A-MEM/Mem0/ReasoningBank/MemRL 的 V 为 NR，Recuris 有 V | comparison | p11 Fig.5（渲染） | V NR … Recuris "V Source + dev checks" | source-verified |
| C21 | Fig.5 AutoSkill/SkillRL/SkillForge 的 V 为 NR；SkillForge 只评估最终版本 | comparison | p11 Fig.5; p19 §7.2 | assesses the final version, not each change before it is committed | source-verified |
| C22 | Table 7 五类对照 | benchmark-setting | p29 §10.1 Table 7 | Before and after on the same tasks … Different versions from the same starting point | source-verified |

## Strengths & Weaknesses
**Strengths**
- 组件按"保留内容怎样进入执行"划分，而不是按存储形态划分，消除了一类常见的混淆：procedural memory 和 skill 的边界、ExpeL 的 insight 应归哪类，现在有了可操作的判据。
- "后续复用 ≠ RSI"这条区分是本文最有价值的论断。它把 RSI 的举证责任落到一个可检验的对照上：在 matched experience / feedback / compute 下，带继承状态的 updater 是否产生更好的 successor update。领域里大量自称 "recursive" 的工作（包括 vault 中的 [[2609-RRSI]]、[[2610-Harness2]]）在这个标准下只到 persistent experience，或只到"保留库辅助后续改动"这一步。
- Figure 5 的 NR 标注很实用：Memory/Skill 写入类方法普遍缺 pre-insertion Verify，这和 [[2604-ExperienceSafetyRisks]] 讨论的 memory poisoning 风险直接相连。
- 正面引用 Wang et al. 2026b 的负面结果，与 [[2607-RethinkSkillEvolve]] 的发现方向一致：后者在 skill 侧发现 oracle Parallel Sampling 在 SearchQA 上几乎追平 evolved skill。两篇合起来指向同一个问题：许多"演化收益"可能只是多花的搜索预算。

**Weaknesses**
- 没有任何定量综合。七功能表只是"报告了什么"的定性编码，作者自己承认是 purposeful selection、不估计领域中的流行程度、没有独立 double-coding。由此读出的"Memory 普遍缺 Verify"也只能算这 20 个 loop 的观察。
- 框架的判别力有限。七个功能几乎能套在任何迭代优化上（OPRO 也能填满大部分格子），它更像一份 checklist，并不能预测哪种设计更好。四组件的边界也依赖"用法"，作者承认同一系统的归类取决于所分析的用途，这让跨论文比较仍然需要人工判断。
- 对 RSI 的核心问题（继承状态是否让下一轮更新更有效）只提出了评测方案，没有给出任何现有证据的汇总判断。读完仍不知道目前有没有一篇工作在 matched budget 下证明了 improver 真的变好了。从文中材料看，答案倾向于"还没有"，但作者没有明说。
- 文中所引 2026 年下半年的论文很多在 vault 里没有笔记（VERSE、Self-Harness、HarnessPro、TTHE、ModularRSI、Hyperagents 等）；这些论文的描述只是二手信息，用作证据前需要回查原文。

## Mind Map
```mermaid
mindmap
  root((ExperienceBecomesStructure))
    Problem
      反馈不指明该改哪个组件
      局部成功的修改未必跨任务和跨轮次保持有效
      后续复用常被误当成 RSI
    Method
      四组件 Prompt Memory Skill Harness
        按保留内容如何进入执行划分
      七功能 C E D A U V K
      三模式
        answer refinement
        persistent experience
        improver update
    Results
      20 loop 审计 Memory 写入普遍缺 Verify
      held-out 参与 selection 不算独立测试
      matched budget 下 harness evolution 不稳定优于 parallel sampling
      评测议程 Table 7 五类对照
```

## Notes
- 与 [[2507-SelfEvolvingAgentsSurvey]]（what/when/how/where）的差别：那篇的 when 指 intra/inter-test-time，本文的 when 指什么证据足以触发、保留或退役一次改动。
- 对 SelfEvolvingAgents-Survey 可借用两点：Figure 3 的三模式可作为"RSI 声明"的判定标准；Table 7 可作为评测口径检查表。
- 开放问题：目前有没有工作在 matched search/feedback budget 下，证明继承的 improver state 产生了更好的 successor update？候选：Harness2 的 library ablation、VERSE 的 optimizer self-evolution ablation。需回查原文确认它们是否控制了预算。
