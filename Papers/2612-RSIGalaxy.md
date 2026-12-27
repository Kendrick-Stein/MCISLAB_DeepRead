---
title: "RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents"
authors: ["Yingxin Li", "Mingqiao Liu", "Kaiyu Jiang", "Yiyang Fan", "Muxi Diao", "Lele Yang", "Chunyang Li", "Xikai Liu", "Xiaohui Chen", "Bin Wen", "Tingting Gao"]
institute: ["KlingAI Research"]
date_publish: "2026-12-24"
venue: "arXiv"
tags: [self-evolving, task-planning, LLM]
url: "https://arxiv.org/abs/2612.41368v1"
arxiv_id: "2612.41368"
doi: "10.48550/arXiv.2612.41368"
cite_key: li2026rsi
code:
rating: 5
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-27"
---

## Summary

RSI-Galaxy 不在所有任务上反复改造同一个 agent runtime，而是固定执行主循环，对每个任务独立进化 Prompt、Plan、Tool、Memory、Compact 五个模块。借助隔离评分器返回的标量 reward 和公开轨迹进行失败诊断、修改、重新执行，随后从大规模 MCP 任务中收集成功轨迹，通过 SFT 将成功的执行行为内化到一个共享模型。在冻结执行模型的测试阶段，论文证明的是对已参与进化的同一题目进行新 sandbox 重跑、以及该任务专用 harness 迁移至另一底座的收益；真正跨训练任务的 held-out 表现提升来自单独的 SFT 阶段，模型参数已改变。[C1–C5, C8]

## Problem & Motivation

复杂工具交互中，固定框架面对不同任务需求时可能同时过重与不够用：短任务不需要复杂记忆与规划，长任务却很容易忘记分页状态、遗漏验证或因多轮调用中断提前结束。直接修改整个 runtime 还可能引入 dispatch、权限、轨迹序列化等底层故障。作者将任务策略与主循环解耦，在保持执行基础设施不变的前提下搜索任务专用策略，并把成功经验转换成训练数据。这个问题与低上下文可执行技能、自演化框架维护有交集，但本工作并没有直接回答冻结模型能否从一个已解任务获得技能、再在从未参与该技能优化的新任务上持续受益。

## Method

1. **Evolve（每题独立的 modular harness）。** 公共任务由指令、可调用工具和环境组成，私有 grader 按最终状态与交付物生成 r ∈ [0,1]。Fixed Main Loop 负责执行与工具调用、预算、轨迹导出；可演化接口包含 Prompt（始终启用，目标和约束）、Plan（依赖和重规划）、Tool（可执行的辅助函数、批处理和验证）、Memory（工作状态、已确认的实体 ID、分页游标及操作回执）、Compact（摘要保留协议）。Plan/Tool/Memory 均可选择省略。论文设计宣称适配五种 runtime，而实测主要使用 ReAct 和 Codex。[C1]
2. **Generate → Analyze → Evolve。** 训练数据收集时，Generator 仅用公开指令与工具 schema 为每题生成 h0；测试时跳过生成，以未修改的 base runtime 为 h0。每次提交经过 schema、出处和 helper test case 的预检查，内容哈希固定后在重置环境执行。失败由 read-only Analyst 根据公开、带调用序号的轨迹和 scalar reward 诊断，Evolver 只修改相应策略模块，维护 revision ledger 防止重复假设；host admission 拒绝的正式提交也消耗修订预算；在同一演化会话内 lint/check 发现并修复的问题不额外消耗 revision。K=5，即至多五次正式修订（外加 h0）；实验首次干净满分即停，不使用可选的成功后再精简。选择按 reward、干净退出、修订序号依次排序，最终 harness 固定再执行。[C1]
3. **评分边界。** Generate、Execute、Score、Analyze、Evolve 及每次 rollout 均重置隔离环境。仅评分 sandbox 挂载私有 grader、参考解和隐藏测试，输出 scalar reward；执行公开回执单独来自执行阶段。这限制直接读取答案，但同题的标量反馈仍用于适配该任务，不等于评估题未被搜索接触。[C2]
4. **Scale。** 从公开 MCP registry、corpus、benchmark 收集 1,000+ 服务，通过安装、握手和实际 tool probe 构建 10,000+ 可验证任务。任务作者与 live MCP 交互并产生初始状态、指令、参考解、程序化 grader；筛选要求初态不通过、参考解可复现通过、禁用目标服务后不能解、模型级联剔除过易或不可解题。各题独立进化得到 task-indexed harness archive，作者在 7,245 个被分类 harness 中识别 7,185 种五模块策略组合（99.2%）。该数字是策略标签组合的离散多样性，不是实际执行语义差异的独立验证。[C3]
5. **Internalize（训练时）。** 使用同一个 DeepSeek teacher 生成静态或演化成功轨迹，分别以 Static Pass@4（最多四次有效静态尝试）、Full（所有可用演化轨迹）、Hybrid（共有题保留静态轨迹，仅加入静态 0/4、演化成功题的轨迹）对 Qwen3.6-27B 做 SFT。论文称所有正式评测题及近重复 workflow 已排除于训练池；评测使用各 benchmark 统一的 native/in-house harness，不提供原任务专用 harness 或进化历史。因此该结果是改权重后的能力迁移，不是冻结模型持久技能库实验。[C8]

## Key Results

- **冻结执行模型、同题重跑。** DeepSeek-V4.1-Flash-1017（max reasoning）同时承担分析、修改与执行。AutomationBench v1.0.6 public-600 及 MCPMark Verified 127 题报告满分通过率，SkillsBench v1.1 全 87 题报告平均 reward（非满分通过率）。每个题分别最多修订五次，选择 h* 后同题在 fresh sandbox 单次执行，比较未修改 h0 单次基线。[C4]

| Benchmark | ReAct h0 → h* | Codex h0 → h* |
|:--|:--|:--|
| AutomationBench（600） | 60.00 → 66.33% | 55.33 → 60.67% |
| MCPMark Verified（127） | 85.04 → 90.55% | 85.04 → 88.19% |
| SkillsBench（87，平均 reward） | 75.61 → 80.40% | 74.66 → 79.60% |
| 三 benchmark 宏均值 | 73.55 → 79.10% | 71.68 → 76.15% |

- **跨底座、仍然同题。** DeepSeek 已进化出的 ReAct h* 在 GLM-5.3-Flash 和 Qwen4-35B-A3B 上冻结且不再修改，各同题 fresh sandbox 一次执行。三 benchmark 宏均值分别 65.64→71.53%、62.99→70.41%。AutomationBench 的 GLM 基线 296/600，迁移后 322/600，实际有 76 个失败→成功、50 个成功→失败；Qwen 285→319/600（71 个改善、37 个退化）。MCPMark 对应 +16/−4 与 +15/−2。平均净收益之下仍有明显已成功题退化；论文没有将任务间的新题选择与旧技能保持作为研究对象。[C5]
- **训练轨迹收集能力。** 同一训练题池，生成式 h0 首轮覆盖 52.4%，累计 h0–h5 覆盖 79.5%；静态基线最多四次为 47.8%。静态未曾成功的 0/4 子集（52.2% 训练池），自动生成 h0 已覆盖 41.1%，继续演化后为 65.4%。这里的 65.4% 指相应 0/4 子集，不是纯迭代模块独自增加 65.4pp。采样/选择预算分别为最多六次候选与四次有效静态尝试，且 h0 本身不同，部分收集题的静态端使用两种基底 harness；未给出等 rollout 数/候选选择预算的静态对照，不能把差额全部归因于进化。[C6]
- **采集轨迹压缩。** 在两方法都成功的训练题上各选首条成功轨迹（排除先前失败和分析、修改开销），中位 assistant turns 40→24（减少40%）、工具调用85→69（18.8%）、SFT tokens 155.9k→126.6k（18.8%）。mean turns 44.9→26.7。不是全搜索成本或运行时间降低的证据。[C7]
- **SFT 的 held-out 结果（每个 benchmark 模型共同评估协议，分数如下）。** 论文报告不同训练 checkpoint：Static step 60、Full 149、Hybrid 150；三种模型共同起点为 Qwen3.6-27B。外部 leaderboard 的 harness/预算并不统一，这里不引用异协议排行。[C8–C9]

| SFT 条件 | MCPMark | SkillsBench | AutomationBench | 宏均值 |
|:--|--:|--:|--:|--:|
| Base | 58.27 | 40.37 | 14.17 | 37.60 |
| Static Pass@4 | 73.23 | 49.26 | 47.17 | 56.55 |
| Full | 77.95 | 57.83 | 47.17 | 60.98 |
| Hybrid | 79.53 | 62.92 | 52.33 | 64.93 |

- **训练 budget 对照与局限。** 一 epoch 对应 Static/Full/Hybrid 120/149/184 steps，每次 64 个未打包 context window、262k cap，cosine schedule 按各自 epoch horizon 缩放；Hybrid 主比较截断于 150。MCPMark step120 matched: 70.87%（Static）/76.38%（Full）/77.95%（Hybrid），因此结果并非完全由更多 optimizer updates 解释，但共同 window 数不等于共同真实 token/FLOPs，选题和搜索成本亦不匹配。Fig.8b 只提供 MCPMark 三法曲线，不是所有 benchmark、所有随机种子的匹配实验。作者叙述的主结果在 SkillsBench Full step149 为57.83，但 step120曾58.86；所谓最强 checkpoint 不意味着逐 benchmark 独立峰值。[C9]
- **行为诊断。** Fig.8c/§4.2.4 的共同成功子集（MCPMark 71、AutomationBench 192）中，Full 的 MCPMark 71 个共同成功样本累计 compaction 事件 20→9、mean turns 32.5→26.0；AutomationBench median cumulative input tokens 1.38M→0.98M。Hybrid 全600题 step-cap failure 60→38，Full 在23题中出现240次直调用 MCP-style 工具名，与目标 api_fetch 接口不兼容；Hybrid 为2题15次，post-write read-back（write-bearing tasks）88.6%，Static 84.1%、Full 82.2%。这组数据表明工具接口的熟悉度与训练轨迹选择很重要；不保证 read-back 就是正确业务状态的独立验证。[C10]
- **工业工具链示例。** Fig.9 中 KUKA controller release 的八阶段 MCP 流程：h0/h1 因以文字宣布后继步骤而提前停止，均 r=0，h2 把流程编为一个可调用 helper，通过 1 次外层调用组织 23 次 MCP 子调用，6 steps、r=1。该 helper 的 success 与预检查是单一任务的程序化工具环境证据，不能据此声称真实机械臂进行物理操作或证明跨机器人任务泛化。[C11]

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 固定主循环＋五模块，每题独立进化；三模块可省略；测试以未修改 h0 开始、K=5、首次干净满分停、选择按 reward/clean/index，h* 同题重跑 | causal-mechanism | §§3.1.1–3.1.2, Eq.1–5, Fig.2, §4.1.1, pp.5–7,10 | 模块接口、预检查、选择协议及训练/测试初态区别 | source-verified |
| C2 | 五-stage 独立 sandbox，只有 Score 挂载 private grading，跨评分边界只返回 scalar reward，Analyst 依据公开回执 | benchmark-setting | §3.1.3, Fig.2 panel 3, p.7 | 评分器隔离与公开轨迹分别产生，同题反馈仍存在 | source-verified |
| C3 | 1000+ MCP/10000+任务；7245 分类 harness、7185 不同五模块组合（99.2%）；任务质量筛选 | number | §§3.2.1–3.2.2, Figs.3–4, pp.8–9 | 服务/任务质量门槛、联合策略数量；分类非等价性测试 | source-verified |
| C4 | 814题（600+127+87），ReAct/Codex 同底座 DeepSeek 单次 fresh rerun，三宏均值 73.55→79.10 和71.68→76.15；三列具体指标如结果表 | comparison | §§4.1.1–4.1.2, Fig.5a, pp.10–11 | AB/MCP 满分率，Skills 全集 mean reward；h* 选择后在同题重跑 | source-verified |
| C5 | GLM/Qwen 冻结 DeepSeek 同题 harness 后宏均值65.64→71.53、62.99→70.41；Automation 76增50退和71增37退；MCP 16增4退、15增2退 | comparison | §4.1.2 Cross-model generalization, Fig.6, pp.11–12 | 未参与演化之底座、不再修改，任务不换；报告逐题 flips | source-verified |
| C6 | 训练累计 h0 52.4→h5 79.5%，Static pass@4 47.8%；0/4 子集占52.2%，其 coverage 41.1→65.4%；h0 不同且最大候选数不匹配 | comparison | §4.2.2 Fig.7 pp.12–13；§3.1.2 K budget | 分母保持一致，生成 h0 已提升，累计搜索覆盖而非固定预算单次成功 | source-verified |
| C7 | 数据采集共同成功题首成功轨迹中位 turns40→24、call85→69、SFT length155.9k→126.6k；mean turns44.9→26.7；排除失败与进化开销 | comparison | §4.2.2 Table 1, pp.13–14 | 条件化共同成功的轨迹长度比较，不是总消耗 | source-verified |
| C8 | Qwen3.6-27B 同 SFT recipe 三种数据策略，正式评测与近重复 workflow 排除于训练池（作者报告）；评估无专用 harness/历史，统一 native protocol；Base/Static/Full/Hybrid macro37.60/56.55/60.98/64.93 及各分项如结果表 | benchmark-setting | §§3.3,4.2.1,4.2.3, Table 2 pp.9–10,12,14–15 | Full/Hybrid 数据混合规则、同一底座、作者声明去污染、统一评测分项表 | source-verified |
| C9 | 主 checkpoint60/149/150；一 epoch120/149/184、64 windows、262k cap；step120 MCP 70.87/76.38/77.95，horizon-scaled cosine；Full Skills step120 58.86、149 57.83 | comparison | §§4.2.2–4.2.4, Fig.8b, pp.13–16 | 相同更新步数/窗口数量证据，但 schedule 和 token 成本未严格匹配 | source-verified |
| C10 | 三法共同成功 MCP71/AB192，Full compactions20→9、mean turns32.5→26、AB input1.38M→.98M；全600 Hybrid step-cap60→38；Full 的 schema 错误23题240次 vs Hybrid2题15次，read-back 82.2/88.6 vs Static84.1 | comparison | §4.2.4 Test-time efficiency / Behavioral pattern shifts, Fig.8c, pp.16–18 | 条件成本分母和全体超时/接口审计指标各自不同 | source-verified |
| C11 | 图9 工业 MCP 案例 h0/h1 r=0，h2 helper 用1次外层调用组织23次子调用，6 steps 得满分；并非真实机器人现场试验 | causal-mechanism | §4.2.5, Fig.9, Appendix A, pp.17–18,23 | 单题 early-stop → executable helper 的成功链 | source-verified |

## Strengths & Weaknesses

- **最值得关注的是把容易失效的解释性策略替换为可执行工具。** Fig.9 原先由模型逐步调用并核验的流程被编排成 helper，缓解了多次模型决策中不必要的停顿与上下文消耗。这为 CUA 低上下文 executable skill 构建提供了直接启发：不要只从成功轨迹中提取文字经验；要保留可调用操作入口、前置条件和执行回执。
- **证据层级必须拆开。** §4.1.1 的 fresh sandbox 只是重置环境，新会话并没有令该任务成为未见题；冻结后换底座也是 backbone generalization，而不是 task generalization。训练阶段的跨任务评测则更相关，但通过 SFT 修改模型，且近重复排除程序未在本次阅读中独立审计。没有冻结模型下按新任务逐步维护规则、旧技能保持、负迁移或独立分支干预控制。
- **固定模型并不足以完成因果归因。** 每题修改的候选由其结果选择，即使最终对同题重跑，也可能受额外搜索预算与随机性的共同影响。多模块改动的 success 不能证明使用了某个特定模块；尚缺等预算静态复试/候选选择对照、确认实际调用分支的记录和跨任务留出数据的因果介入。选择后一次重跑不能直接估计复现稳定性。
- **Hybrid 优于 Full 很有信息量。** 不是所有短轨迹都更优：直接在新 API adapter 中重复 MCP 工具命名发生错适配；普通轨迹可能维护隐含的协议熟悉度，难题轨迹带来新能力，两者混合更加稳健。但这是观察性行为审计与不同数据混合结果，不能单凭结果确定机制；Hybrid/Full 的任务分布、teacher 生成的轨迹选择与 token 长度同时改变。
- **软件工具与真实物理操作有区别。** 任务池为 MCP API 工具交互；图9 的工业 controller 例子不是具身物理执行验证。对 Robot Use Agent 值得借鉴可执行工作流和回执，但不能把软件私有 grader 或 API receipt 当作物理事实。
- **公开可复现性边界。** v1 PDF 提供方法、数字和多个示例，但未在原文定位到该工作独立发布的代码仓库/全部任务数据。本笔记未运行实现或验证隔离器，不能把作者报告的防泄漏设计视为实际安全证明。

## Mind Map

```mermaid
mindmap
  root((RSI-Galaxy))
    Problem
      Different tasks need different scaffolds
      Static retries waste execution
    Method
      Fixed Main Loop
      Prompt Plan Tool Memory Compact
      Scalar feedback revisions
      MCP Task Galaxy
      Successful traces
      SFT internalization
    Results
      Frozen same-task reruns
      Frozen cross-backbone same-task transfer
      Collection coverage and conditional costs
      Held-out SFT with changed weights
    Boundaries
      Selection budget and branch causality
      Cross-task frozen skill retention untested
```

## Notes

与持续自演化的科学问题对齐时，建议把验证拆为四层：准入检查通过 → 生产轨迹确实执行新模块 → 环境终态得到真实改善 → 该模块冻结后迁移至未参与搜索的新任务并保持旧能力。RSI-Galaxy 的 API tool helper 是第二、三层的单例有用证据；主实验量化了同题冻结重跑、跨底座同题与 SFT held-out，但尚未将冻结 harness 的跨题持久复用作为独立实验。它可作为 task-specific harness search 与训练数据蒸馏 baseline，而不是直接解决冻结参数的经验编译/知识维护问题。可比较预算匹配的静态重试、仅 Prompt patch 和可执行 helper 的闭环增益，并维护分支调用证据及旧题回归对照，避免把一次适配成功包装成持续能力上升。

[原文 v1 PDF](https://arxiv.org/pdf/2612.41368v1) · [arXiv 版本记录](https://arxiv.org/abs/2612.41368)

- 独立核查者于 2026-12-27 对照 v1 PDF，C1–C11 共 11 项原文一致；非独立复现。
