---
title: "Computer-Use Agents: A Unified Survey of Models, Learning, Environments, Evaluation, and Deployment"
tags: [survey, gui-agent, computer-use, web-agent, mobile-agent, os-agent, agentic-RL]
date_updated: "2027-01-02"
year_range: 1997-2026
papers_analyzed: 298
keywords: [gui-agent, gui grounding, computer-use, computer use agent, cua, web agent, browser agent, mobile agent, desktop agent, os agent]
exclude_tags: [deep-research]
exclude_keywords: [deep research, information seeking, browsecomp, research agent, search agent]
hard_exclude_keywords: [browsecomp]
exclude_override_tags: [gui-agent, computer-use]
domain_map: GUI-Agent
supersedes: "GUIAgent-Survey（已并入本文，原文件 2026-07-24 删除）"
---

> [!note] 版本说明（2026-07-23）
> 本文在 GUIAgent-Survey 的基础上按 12 节完整 CUA survey 目录重排并补全；原 GUIAgent-Survey 的全部内容已并入本文。

# Computer-Use Agents: A Unified Survey


## 1. Introduction

Computer-Use Agents 以自然语言目标驱动对现有数字界面的连续操作，研究对象是部分可观测环境中的长程状态控制而非孤立的点击预测。领域的中心张力是 benchmark 分数的快速上升与真实长程可靠性之间的落差：局部 grounding、长程执行与真实部署采用不同证据设置，任何一层的改进都不能自动外推为完整 computer-use 能力。发展史由五次系统抽象升级构成——结构化接口、screenshot-native、agent-system 化、闭环学习与可问责系统——每一次都解决旧瓶颈并把新瓶颈推向更长的 horizon 与更严格的验证条件，而现有 survey 的截稿窗口与组织方式恰好错过 environment、Agentic RL、verifier 与 runtime 的最新一轮发展。本文由此提出可证伪的 accountable-state thesis，把来源可追溯、结果可核验、失败可恢复的状态转移作为 CUA 的优化单元，并以十二个研究问题组织从定义到部署的完整链路。

### 1.1 Background and Motivation

Computer-Use Agents（CUA）将自然语言目标转化为对现有数字界面的连续操作，使 agent 能够在缺少专用 API 的网页、移动应用、桌面软件与遗留系统中完成任务。相较于固定 selector 与脚本驱动的 GUI automation，CUA 面向动态界面、开放指令和跨应用工作流，其研究对象不是孤立的点击预测，而是部分可观测环境中的长程状态控制。

现有综述共享两组主要组织轴：平台轴覆盖 Web、Mobile、Desktop 与跨平台系统，组件轴覆盖 observation、grounding、planning、memory、action、execution feedback 与 verifier。Microsoft 的综述以平台 × pipeline 的 cookbook 组织领域，OS Agents 进一步区分环境、观察空间、动作空间以及 understanding、planning、grounding 能力，technology-agnostic 的 ACU survey 则补入 domain、interaction 与 learning 视角 [[Papers/2411-GUIAgentSurvey]] [[Papers/2508-OSAgentsSurvey]] [[Papers/2501-ACUSurvey]]。本综述沿用这一公共坐标，研究范围包括 GUI-only 与 GUI+API/CLI hybrid agent，但排除不直接研究 UI observation、GUI action、computer-use environment、GUI verifier 或部署期监督的通用 Agent、VLM 与 World Model 工作。

在这一公共坐标之上，本文进一步论证：CUA 的优化单元正在从屏幕识别与动作生成，扩展为来源可追溯、结果可核验、失败可恢复的状态转移；environment、runtime、verifier 与 human oversight 因而成为与模型同等重要的系统层。支撑证据集中于 2026 年的新近工作（§1.3 第五阶段与 §11.1），尚缺跨系统因果验证与独立复现。

### 1.2 Research Significance

CUA 的研究意义不由单一 benchmark 分数决定，而来自通用数字接口、序列决策、系统基础设施、人类监督与持续适应五个层面的耦合。局部 grounding、长程执行和真实部署采用不同证据设置，任何一层的改进都不能自动外推为完整 computer-use 能力。

| 层面 | 核心价值 | 主要研究约束 |
|:--|:--|:--|
| 通用接口 | GUI 是大量 Web、Mobile、Desktop 与遗留软件共同暴露的人机接口 | UI drift、平台碎片化、无稳定 selector 或 API |
| 序列决策 | 将视觉理解、语言目标、规划与动作执行放入同一闭环 | partial observability、误差累积、长程 credit assignment |
| 系统基础设施 | environment、reset、parallel rollout、runtime 与 verifier 决定训练和评测上限 | 状态污染、不可复现、验证器偏差与高 rollout 成本 |
| 人机协作 | agent 会接触账号、文件、通信和不可逆操作 | privacy、prompt injection、权限边界、澄清与人工接管 |
| 持续适应 | 界面由第三方持续改版，能力必须在部署期继续更新而非在训练结束时冻结 | 经验资产会过期、缺少验收闸门时错误被固化、增益与额外预算难以分离 |

OSWorld 同时展示了success rate 的快速上升与横向比较的脆弱性。下表只列能够在原始论文中定位到具体表格或原文 claim 的锚点；它们不是同一受控实验，不能被解释为单一模型能力的纯时间曲线。

| 时间 | 系统与 OSWorld 设置 | Success Rate | 证据边界 |
|:--|:--|--:|:--|
| 2024-10 | GPT-4o + OS-Atlas-Base-7B | 14.63% | 只替换 grounding 模块；同表 human baseline 为 72.36%，直接说明 grounding 并非全部瓶颈 [[Papers/2410-OSAtlas]] |
| 2025-08 | OpenCUA-72B，OSWorld-Verified，100 steps | 45.0% | 三次运行并由 OSWorld 团队独立评测；属于当时开源系统锚点 [[Papers/2508-OpenCUA]] |
| 2025-10 | BJudge，100 steps | 72.6% | GPT-5 与 Opus 4.5 各生成 5 条 rollout，再由 GPT-5 选优；相对 72.36% human baseline 的 0.24 点差约等于一个任务，不能据此宣称稳定超越人类 [[Papers/2510-ScalingAgents]] |

高分辨率专业软件又暴露出另一种边界：在普通 grounding benchmark 上的能力不能直接迁移到密集工具栏、小图标和多窗口界面，ScreenSpot-Pro 因此把评测从通用页面推进到专业桌面场景 [[Papers/2504-ScreenSpotPro]]。这些结果共同说明，benchmark 分数上升并未消除 setting、cost、verifier 与长程可靠性的差异；对 CUA 能力的任何横向比较都必须同时报告分数与其证据条件。

#### 1.2.1 持续适应为何构成独立问题

前四个层面共享一个隐含前提——能力在训练结束时定型，部署只是调用。CUA 的作用对象恰好不满足这个前提：界面由第三方按自己的节奏改版，agent 无从参与也无从预告；与此同时，这个领域又比多数场景更具备判定对错与恢复现场的条件。需求与供给同时成立，使 CUA 成为检验"自演化"这一研究纲领能否兑现的判决性场景，而不只是它的又一个应用面。

需求侧已有直接度量，不必依赖推断。ACuRL 在 LibreOffice Calc 上分别施加 platform migration（Ubuntu→Windows）、software update 与 resolution shift 三类真实漂移，观察到相对掉点最高约 51%；同一工作还记录了 Claude-3.7 在 OSWorld 上为 37%，在原版 ScienceBoard 上为 10% [[Papers/2602-ACuRL]]；后者与前者的差值不是受控的漂移效应，也不能与 ScienceBoard-Verified 直接比较（§8.7）。经验资产的过期速度同样被测到：MAGNET 在 AndroidWorld 上迭代三轮后，初始 Amex 来源的记忆在检索中的占比由 100% 降到 26%（procedural）与 18%（stationary），即多数早期经验在三轮之内就不再被认为可用 [[Papers/2601-MAGNET]]。反向的证据说明这种衰减可被抑制但不免费：SKILL.nb 在 GitLab 版本漂移下测得 frozen-vs-fresh 差距仅 −1.7/+0.6 个百分点，代价是每条 workflow step 都必须通过 environment-observable gate 才被固化 [[Papers/2606-SkillNb]]。

供给侧的三项前置条件在 CUA 上同时具备，这是该领域相对其他自演化场景的结构性优势；三项条件目前都只部分闭合。

| 前置条件 | CUA 的供给形态 | 现有证据 | 尚未闭合的部分 |
|:--|:--|:--|:--|
| 任务可规模化供给 | 环境可程序生成任务、初始状态与 validator | CUA-Gym 在 110 个环境上产出 32,112 条 verified RLVR 元组；EvoCUA 把 task、initial state 与 executable validator 共生成 [[Papers/2606-CUAGym]] [[Papers/2601-EvoCUA]] | 生成任务本身的有效率有限：SCALECUA 审计给出 82.0% / 58.3% 的 task validity，UIMate 用执行不变量筛过之后仍约 18% 与指令语义不对齐 [[Papers/2607-SCALECUA]] [[Papers/2608-UIMate]] |
| 结果可低成本判定 | 终局状态可被程序读取，而非只能由模型评判 | OpenComputer 的 programmatic verifier 与人判一致 94.1%，同设置下 LLM judge 为 79.2%；ACuRL 的 CUAJudge 在 288 条轨迹上与人评一致 93.7% [[Papers/2605-OpenComputer]] [[Papers/2602-ACuRL]] | 两类判定的误差方向相反且都不小：passive VLM judge 约三分之二的错误是 over-accept，programmatic oracle 偏严，FAIL 侧审计中 15.3% 判错 [[Papers/2607-OSReward]] [[Papers/2607-MisScoreCUA]] |
| 现场可恢复 | snapshot 与 reset 使失败探索的代价有界 | WebServ 把 fork 压到 1.78s clone、28 MiB/instance 并支撑 200+ 并发运行中 fork [[Papers/2510-WebServ]] | 这些能力目前只对 trainer 开放；agent 自身能调用的 rollback 仅见于 Crab 的 shell/FS/process 一例，"试错后回滚"尚未成为策略可支配的动作 [[Papers/2604-Crab]]（§4.4） |

把 CUA 与判定昂贵的领域并置，可以看出这三项条件并非普遍可得。SpyRL 在无外部 verifier 的自博弈设置下，于七个可验证 benchmark 上取得一致提升（Qwen3-4B 平均 41.4→50.4），但在开放式写作与摘要上对 GPT-4o-RaR 的 overall 胜率只有 48.9% / 48.2%，按 50% 持平线读是落后；去掉其 reward 估计模块后七 benchmark 均值 50.4→37.5，低于 41.4 的未训练基座 [[Papers/2607-SpyRL]]。同一套自演化机制在"对错可判"与"好坏靠评"的两类任务上表现分岔，说明自演化的成败主要取决于判定信号的质量，而不是演化算法本身——CUA 正是这一变量取值最有利的位置，因此这里得到的阴性结果比别处更有说服力。

还有一个更直接的替代方案需要先排除：如果同样的收益可以靠推理时多采样买到，持续演化就只是一种更贵的实现方式。RethinkSkillEvolve 用冻结 parent skill 的对照做了这项测量，结果按任务类型分裂——SearchQA 上 oracle Parallel Sampling 只比演化后的 skill 低 0.43 点（77.50 对 77.93），SpreadsheetBench 上低 30.96 点（54.80 对 85.77）；而且对照一侧被大幅让利，演化后的 skill 每题只调一次，Parallel 在 SearchQA 用掉 6,324 次计分尝试并按 oracle any-success 计分，论文自述这是上界而非可部署口径 [[Papers/2607-RethinkSkillEvolve]]。判据因此落在收益的性质上：答案格式与归一化这类约定可以靠采样撞到，一条完整的多步执行流程撞不到。CUA 的任务整体落在后一类——动作跨步骤耦合、失败常不可回滚、真实部署中也不存在事后挑出正确轨迹的 oracle——所以这个 gap 在 GUI 上更可能被放大。但该工作的五个 benchmark 无一涉及 UI 观测或 GUI 动作（SpreadsheetBench 走的是 openpyxl 脚本而非表格界面），这条外推目前是待验证的假设而非已有结果。

#### 1.2.2 收益的记账条件与风险边界

CUA 自演化的研究价值目前在于它是可判定的，而非在于它已被证实：现有增益报告在预算对齐与安全审计两个条件下大多尚未站住。

记账问题出在对照组的选择上。SkillMemoryBudget 把 AWM、ASI、ReasoningBank 三种自积累方法放到 token-matched 的 vanilla 对照面前——同样的预算换成 15 步交互上限——在 3 个模型 × 3 个 WebArena 域上三种方法全面失守（Gemini 3 Flash 聚合 50.74% 对三方法的 44.98–47.86%）；机制是模块调用与 prompt 膨胀的双重开销叠加资产污染，AWM 归纳的 workflow 约半数源自失败轨迹，ReasoningBank 过半 success 标签实为失败 [[Papers/2606-SkillMemoryBudget]]。ContinualSkillBench 从另一侧给出同向结果：顺序执行相对独立执行的 +0.136 normalized reward 里，纯 in-context 保留上下文与反馈的对照已经拿到 0.605，显式 skill 库的 0.602 在总量上不可分辨；该证据来自 Healthcare/Law/Math/Finance/Office 五个非 GUI domain 与 CLI harness，对 CUA 只能作邻接参照 [[Papers/2608-ContinualSkillBench]]。两项工作合起来给出一条最低记账要求：任何 online 的 skill 或 memory 增益主张，都应默认附带 budget-matched 对照与多次运行的方差，否则无法区分"学到了可复用的抽象"与"多花了预算"。这条要求目前在 GUI 侧普遍未被满足，包括已进入正式 venue 的工作：SE-GA 为容纳三层记忆把 prompt 上限开到 6144 token，而其去记忆对照同时移除了内容与这部分预算，且全文无 seed 与方差 [[Papers/2605-SEGA]]。

把记账口径推到 artifact 与噪声两层后，可报告的增益会进一步缩水。RethinkSkillEvolve 要求一次"新最优"同时满足 validation 严格提升与 skill 字节改变，于是 42 次受控演化运行的 388 个 candidate 只有 55 个算数；在 8 个模型的 SearchQA 复核中，210 个 candidate 有 191 个确实改写了 skill，留下改进的只有 29 个——"改过"与"改好"相差近七倍。噪声层的证据来自该工作自己的诊断：对字节完全相同的一份 skill 重复评估 8 次，hard score 在 71.43% 到 83.67% 之间波动（标准差 3.92 点）；固定 100 题面板上的三次重复部署使两个 setting 的结论符号翻转（SearchQA 单次 +2.3、三次均值 −1.7；LiveMath 单次 −6.6、三次均值 +6.0），而全文没有任何显著性检验 [[Papers/2607-RethinkSkillEvolve]]。分母也需要看清：14 个 setting 中演化后 released test 更好的是 9 个，同时改善 robustness 与 transfer 的只有 7 个，而常被引用的"11 个选中项里 9 个改善"用的是 validation 已经筛过一遍之后的分母。据此，最低记账要求可以从"budget-matched 对照加方差"扩成四项——artifact 是否真的改变、增益是否超过同一 artifact 的重跑噪声、分母是否取在选择之前、以及是否有 test-time compute 对照。该证据来自非 GUI 的 benchmark 面板，对 CUA 是协议层面的要求而非数值外推。

风险侧的边界比记账更硬。良性经验也会造成 safety drift：AWM / ReasoningBank 演化后，7 个模型 × 3 个安全 benchmark 的 21 个组合全部出现 ASR 上升，增加检索条数总体加重退化，而 refusal-only 经验虽能压低 ASR 却以良性任务 over-refusal 为代价 [[Papers/2604-ExperienceSafetyRisks]]。验收闸门的作用也被量化：SKILL.nb 去掉 gate 后 hard subset 回归率由 3.3% 升至 18.6% [[Papers/2606-SkillNb]]。CUA 的特殊之处在于演化产物直接作用于账号、文件与不可逆操作，上一节的人机协作约束因此不是自演化之外的并列条目，而是它的准入条件。

即便如此，这条路线仍值得投入，理由是经验资产具有参数更新不具备的可转移性与成本结构。SkillWeaver 合成的可执行 API skill 用于更弱的 agent 时，WebArena 相对成功率最高提升 54.3% [[Papers/2504-SkillWeaver]]；KnowAct-GUIClaw 把强模型轨迹蒸馏出的 memory 与 skill 交给 Qwen3.5-35B，使其由 37.9% 升到 41.0% [[Papers/2607-KnowActGUIClaw]]。参数侧在被 verified environment 约束时同样有效：CUA-Gym 的 RLVR 数据把 OSWorld-Verified 从 54.5 提到 62.1 [[Papers/2606-CUAGym]]，ACuRL 的跨环境顺序学习使 UI-TARS-1.5-7B 由 19.5% 升至 25.9%、Qwen3-VL-8B 由 22.0% 升至 31.7% [[Papers/2602-ACuRL]]。这些数字与上一段的阴性结果并不矛盾：站得住的增益都有一个不受当前 policy 操纵的判定源，而失守的增益都缺少它。第 7 章按改进对象展开这条线的完整证据（§7.11），第 11 章给出对应的研究议程。

### 1.3 Development of Computer-Use Agents

CUA 的发展不是模型名称的顺序更替，而是连续五次系统抽象升级。每一阶段解决上一阶段最明显的可扩展性问题，同时把瓶颈推向更长的 horizon、更隐蔽的状态或更严格的验证条件。

| 阶段 | 主导抽象 | 解决的旧问题 | 新暴露的瓶颈 | 代表证据 |
|:--|:--|:--|:--|:--|
| 2017–2023：结构化接口 | DOM/AXTree + element action + self-hosted Web | 将自然语言目标映射为可执行 navigation | 依赖网页结构，难迁移到 canvas、Mobile 与 Desktop | [[Papers/2307-WebArena]] |
| 2023–2024：Screenshot-native | 高分辨率视觉 + coordinate grounding + OS/Mobile benchmark | 绕过不完整或不可用的结构化接口，获得跨平台观察能力 | 局部 grounding 与长程成功脱节 | [[Papers/2312-CogAgent]]、[[Papers/2408-OmniParser]] |
| 2024–2025：Agent-system 化 | grounder、planner、memory、critic 与 tool router | 将 perception、planning 和 execution 分给专用模块 | 模块误差级联、成本上升、状态所有权不清 | [[Papers/2504-AgentS2]] |
| 2025–2026 上半年：闭环学习 | task/state/verifier 共生成 + online RL + environment factory | 让真实交互产生可学习的 reward 与新任务 | task validity、rollout 吞吐、reset 成本与 verifier 偏差成为上限 | [[Papers/2601-EvoCUA]]（task/verifier 工厂 + 大规模并发 sandbox）；[[Papers/2511-DreamGym]] 为用合成经验规避 reset 成本的反向应对 |
| 2026 年 7 月：可问责系统（萌芽） | belief provenance + explicit task state + semantic action + oversight | 将端到端成功拆为可检查的状态转移 | 跨层因果证据、安全边界和人类注意力分配尚未闭合 | [[Papers/2607-GUIStateBelief]]、[[Papers/2607-Tactile]] |

结构化接口首先获得可执行性，却把 agent 绑定在特定平台；screenshot-native 提供通用观察后，错误从元素识别转移到长程状态维护；模块化 agent 为长程任务引入规划与记忆，又产生跨模块误差和隐式状态；闭环学习利用真实 interaction 改进 policy，却要求可重置环境与可信 reward。第五阶段据此把 provenance、task state、verification、recovery 与 oversight 提为一等对象，但其证据主要来自距本文编写时间很近的 preprint，应理解为前瞻性研究假设，而非已经完成的范式转折。

![[cua-survey-fig2-timeline.png]]

*五阶段发展时间线：上方为本节表格的图形化（阶段 5 虚线描边表示"萌芽/前瞻假设"，Sikuli 为 screenshot-native 范式的 pre-LLM 起点）；下方 OSWorld 锚点取自 §1.2，三点来自不同系统与设置，不构成单一能力曲线。*

### 1.4 Limitations of Existing Surveys

现有 survey 已建立平台、组件、能力和学习范式的基础 taxonomy，但其截稿时间与组织方式不足以覆盖 2025–2026 年 environment、Agentic RL、verifier、runtime 和可靠部署的快速发展。各 survey 的覆盖范围、可复用价值与局限对照如下。

| Survey | 主要覆盖 | 可复用价值 | 对完整 CUA 综述的局限 |
|:--|:--|:--|:--|
| Large Language Model-Brained GUI Agents [[Papers/2411-GUIAgentSurvey]] | Web/Mobile/Desktop/跨平台；perception、prompt、inference、action、memory、data、model、evaluation | 覆盖面广，提供平台 × pipeline 的 living cookbook | 平台切分使同一方法分散在多章；缺少 setting-aware quantitative meta-analysis；2025 年下半年后的 RL、runtime 与 verifier 进展未被系统吸收 |
| OS Agents [[Papers/2508-OSAgentsSurvey]] | 环境/观察/动作三组件，understanding/planning/grounding 三能力，以及 foundation model、framework、benchmark | component taxonomy 清晰，适合作为 OS Agent 检索入口 | 文献窗口主要反映 2024 年末；RL 覆盖偏轻；表格以 categorical label 为主，缺少 benchmark 数字与 failure-mode 综合；safety defense 和 personalization 较薄 |
| A Comprehensive Survey of Agents for Computer Use [[Papers/2501-ACUSurvey]] | domain、interaction、agent 与 learning 的 technology-agnostic taxonomy | 能把早期 specialized/RL agent 与 foundation agent 放入同一坐标 | 关键证据多为 illustrative cross-paper comparison；缺少统一再评测和定量 meta-analysis；GUI grounding、商业系统及后续 Agentic RL 覆盖不足 |

三类 survey 的共同缺口是：taxonomy 强于机制归因，静态模型与 framework 强于 environment/runtime，任务成功率汇总强于 verifier 可信度，成功案例强于 failure、recovery、abstention 与 human oversight。完整 CUA 综述因而需要把模型、学习、数据、环境、评测和部署放入同一状态转移闭环，并在每项横向比较中显式报告 harness、step budget、backbone、verifier、cost 与数据分布。

此外，[[Papers/2604-RLGUIAgentsSurvey]] 从 RL 视角给出 Offline / Online / Hybrid 三分类学与 reward engineering 三层架构，可作 §7 的外部 taxonomy 参照系；但它自述为 RL×GUI agent 领域首篇综述，与更早的 arXiv:2504.20464 冲突，且本文尚未对其内容做独立核验。

2026 年下半年另有两份综述性工作可作参照，本文只核对了摘要。Efficient GUI Agents（[arXiv 2609.02309](https://arxiv.org/abs/2609.02309)）以 observation、memory、action、planner-side/system 四类效率为轴梳理机制与其引入的新开销，并把 verifier 成本的诚实记账、跨 benchmark 可比性与观察–记忆–执行层的协同设计列为开放问题，与本文 §8.10、§10.9 的判断同向。Multimodal Embodied Agents（[arXiv 2610.30108](https://arxiv.org/abs/2610.30108)）自述为 perspective 而非系统综述，以 Perceive–Anticipate–Plan–Act–Verify 五功能框架把 computer-use 与 robot-use 放入同一坐标；它把 Verify 列为与 Act 同级的能力，与本文把 verifier 当作与 actor、environment 同级系统组件（§10.4）的立场一致，但其论证对象是跨 embodiment 的能力迁移，对 GUI 侧机制没有新增证据。

### 1.5 Research Questions

全文由十二个研究问题组织，每个问题映射到对应章节。问题从定义与感知逐步推进到学习基础设施、可靠部署和开放研究议程。

| RQ | 主题（对应章节） | 核心问题 |
|:--|:--|:--|
| RQ1 | Definition and Taxonomy（§2–§3） | CUA 的必要组成、能力边界与平台 × 组件坐标应如何定义？GUI-only、OS Agent 与 GUI+API/CLI hybrid system 如何区分？ |
| RQ2 | Perception and Grounding（§4.5、§6.7） | screenshot、DOM、AXTree、OCR、SoM 与 hybrid observation 在什么条件下有效，又在何种 UI 分布上失效？ |
| RQ3 | Action and Interface（§4.6–§4.8） | coordinate、element、semantic action、code、API 与 MCP 如何统一，动作抽象如何影响可迁移性和安全性？ |
| RQ4 | Model and Agent Architecture（§6.1–§6.6） | native end-to-end model、compositional framework 与 multi-agent system 的性能、成本和误差传播边界是什么？ |
| RQ5 | Planning, Memory and Tool Use（§6.8–§6.9） | planning、search、memory、reflection 与 tool routing 如何维护长程 task state，而不放大陈旧信息和模块误差？ |
| RQ6 | Training and Reinforcement Learning（§7） | pretraining、SFT、offline/online RL、RLVR 与 self-improvement 分别需要什么 reward、headroom 和稳定性条件？ |
| RQ7 | Data, Tasks and Experience（§5） | instruction、initial state、trajectory、failure、validator 与 curriculum 如何生成、过滤和组合？ |
| RQ8 | Environment and Runtime（§4.2–§4.4、§9.6） | reset、snapshot、fork、parallel rollout、isolation 与 reproducibility 如何同时满足 realism、controllability 和 scalability？ |
| RQ9 | Evaluation and Verifier（§8） | grounding、step、trajectory 与 task success 应如何评测？programmatic verifier、LLM judge 与 interactive verifier 的误差边界是什么？ |
| RQ10 | Reliability and Recovery（§6.10、§10.5） | agent 如何检测 false completion、定位失败、选择 recovery、abstain，并恢复到可验证状态？ |
| RQ11 | Safety, Privacy and Human Oversight（§6.11、§8.9、§10.8） | 权限、隐私、prompt injection、不可逆动作、clarification、confirmation 与 human handoff 应如何共同设计？ |
| RQ12 | Deployment and Future Directions（§9–§10） | cost、latency、personalization、continual adaptation 与真实组织工作流如何改变 CUA 的研究目标和开放问题？ |

### 1.6 Contributions

本综述的贡献包括：

- **统一研究对象。** 以平台 × 组件为基础坐标，同时纳入 GUI-only、跨平台与 GUI+API/CLI hybrid system，并给出与相邻 Agent、VLM、World Model 研究的纳排边界。

- **重建因果演进。** 将 CUA 组织为结构化接口、screenshot-native、agent-system、闭环学习与可问责系统五个阶段，解释每次升级解决的问题及其新暴露的瓶颈。

- **执行 setting-aware 证据综合。** 对关键数字同时记录 environment、task split、step budget、backbone、verifier、rollout scaling 与 cost，避免把不可比设置压成单一 leaderboard。

- **贯通模型与基础设施。** 在同一闭环中分析 observation、action、architecture、learning、data、environment、runtime、evaluation、recovery、safety 与 HCI，突出跨层依赖而非孤立模块增益。

- **提出可证伪的 accountable-state thesis。** 将 provenance、explicit task state、semantic action、verification、recovery 与 oversight 视为长程可靠性的候选共同接口，并将其作为有待检验的前瞻性假设；其有效性仍需独立复现和因果实验。

- **形成十二问题研究议程。** 后续章节以十二个 RQ 覆盖从基础定义到真实部署的完整链路，并将缺乏来源、设置不可比和证据冲突保留为显式 gaps，而非转写为确定结论。

十二个研究问题按线性顺序递进：从定义与坐标出发，经感知、动作、模型架构、规划与记忆、训练、数据、环境与评测，逐步推进到可靠性、安全监督与部署及开放问题。

![[cua-survey-sec1-rqchain.png]]

*十二个研究问题的线性递进与章节映射（按主题分五组着色）。*

![[cua-survey-fig1-overview.png]]

*全文组织总览：中央为 §3 的 CUA 执行闭环（前向路径 I→O→S→P→A→E，返回路径 V→R→P/H，外层学习路径 V/D→L→O/P），周边面板标注各章主题与对应研究问题；底条为贯穿全文的 accountable-state thesis。*

## 2. Scope, Terminology, and Review Methodology

CUA、GUI Agent、Web Agent、Mobile Agent 与 OS Agent 并非互斥范畴，其命名分歧来自研究社区的历史起点与平台边界而非机制分歧，三篇独立撰写的 survey 已各自收敛到平台 × 观察/动作原语这同一组织坐标。真正的定义性边界不在平台之间而在交互通道上：GUI 是否为主要观察与操作通道，把 CUA 与 tool-use agent、CLI/coding agent 和 RPA 区分开，而 GUI 与 CLI 在同一系统内已被证明是互补而非竞争的动作通道。这一定义还需向前回溯：pixels-in / keyboard-mouse-out 的交互范式自 Sikuli 起未变，LLM 补上的是语义理解与规划能力，而非交互通道本身。在此边界之上，纳排判据、双通道检索、verification gate 与论文编码方案共同决定每条证据能支撑多强的结论。

### 2.1 Definition of Computer-Use Agents

Computer-Use Agent（CUA）指以自然语言目标为输入、以人类在 Web / Mobile / Desktop 上实际使用的 GUI（screenshot、DOM/AXTree）为主要观察与操作通道、通过点击/输入/滑动等低级动作序列完成任务的智能体，必要时可辅以 API/CLI 调用，但 GUI 仍是其定义性的交互通道——这一点把 CUA 与"纯文本/纯代码工具调用 agent"区分开（见 §2.3）。

这一定义可用 POMDP 形式统一表达：给定 instruction $i$，agent 每步依据 observation $o_t$ 采样动作 $a_t\sim\pi(\cdot\mid o_t,i)$，并引入两个工程化算子——observation simplification（$o_t\to o_t^*$，如降采样/结构化 screenshot）与 action grounding（$a_t^*\to a_t$，把"点击提交按钮"这类语义动作解析为 `click(x,y)`）[[Papers/2501-ACUSurvey]]。这套形式化把 GUI Agent、Web Agent、Mobile Agent 与 Desktop/OS Agent 统一到同一个 loop 里，彼此的差异只在于 domain（Web/Android/PC）决定的 observation 与 action 具体实现，而非机制分歧（详见 §2.2）。

screenshot-native grounding 常被视为 LLM 时代的产物，但这一范式的起点早于 LLM：[[Papers/0910-Sikuli]]（UIST 2009）已经用 GUI 元素截图同时做检索与鼠标键盘定位，确立了"看像素、按图操作、不依赖 API/坐标"的路线——这正是当前 CUA 的核心交互范式。但 Sikuli 本质是纯外观模板匹配（MSER+SIFT），无语义泛化：它只能匹配确切的截图、无法解析"点击提交按钮"这类语义指令，因而是 visual macro 而非 agent。RPA 与 programming-by-demonstration 是同一时期的另一条工业界路线——录制固定操作序列、按规则重放，同样不具备语义泛化，是 LLM-based agent 目前在产业界正逐步取代的对象（见 §2.3）。LLM/VLM 补上的正是语义理解与 planning 能力，而 pixels-in / keyboard-mouse-out 的底层交互范式自 Sikuli 起未变。把这条 pre-LLM 谱系纳入定义，是为了纠正"视觉操作 GUI 是 LLM 发明"的时序错觉：LLM 改变的是 agent 能否理解与规划，而不是交互通道本身。

### 2.2 CUA vs GUI Agent / Web Agent / Mobile Agent / OS Agent

CUA、GUI Agent、Web Agent、Mobile Agent 与 OS Agent 在文献中并非互斥范畴，而是同一交互范式在不同 platform 边界上的命名分歧——差异主要来自研究社区的历史起点（web navigation/HCI vs. mobile accessibility service vs. desktop OS 自动化）与目标平台的观察-动作原语，而非机制本身的分歧。下表按术语的典型平台范围、历史起点与代表 survey/benchmark 做横向定位：

| 术语 | 典型平台范围 | 历史起点/社区 | 观察-动作原语 | 代表 survey / benchmark |
|:--|:--|:--|:--|:--|
| GUI Agent | Platform-agnostic，强调"看 GUI、做操作"这一范式本身 | LLM agent 社区，随 VLM 兴起（2023 起） | screenshot / DOM+AXTree 皆可，不预设平台 | [[Papers/2400-LargeLanguageModelBrained]] |
| Web Agent | 限定浏览器内 DOM/网页 | Web navigation / IR 社区，早于 LLM 时代已有结构化导航研究 | DOM/AXTree/element-ID 为主，screenshot 为辅 | [[Papers/2307-WebArena]]、[[Papers/2412-BrowserGymAgentLab]] |
| Mobile Agent | Android/iOS | 移动 HCI + accessibility service 社区 | screenshot + accessibility tree + touch/gesture | [[Papers/2605-MobileGym]]、[[Papers/2512-MobileWorld]] |
| Desktop / OS Agent | 完整操作系统（跨应用、文件系统、shell） | 桌面自动化 + OS 研究社区 | screenshot + OS API + files/shell | [[Papers/2409-WindowsAgentArena]]、[[Papers/2508-OSAgentsSurvey]] |
| CUA | Web/Mobile/Desktop 的跨平台统称 | Anthropic 等厂商的产品命名 + ACU 学术综述 | 上述三类原语的并集，platform 由具体系统决定 | [[Papers/2501-ACUSurvey]] |

三篇独立撰写的已发表 survey——[[Papers/2400-LargeLanguageModelBrained|LLM-Brained]]（环境-推理-执行-反馈闭环）、[[Papers/2508-OSAgentsSurvey|OS Agents]]（environment/observation space/action space 三组件 + understanding/planning/grounding 三能力）与 [[Papers/2501-ACUSurvey|ACU]]（domain × observation/action 的 POMDP taxonomy）——各自独立收敛到"平台 × 观察/动作原语"这同一组织坐标，这是跨作者、跨机构的共识性证据，而非单篇 survey 的一家之言，本综述沿用这一坐标作为 §4-§9 的底层分类依据。但三者在"是否把 CLI/API 调用也算进 action space"上并不统一：OS Agents 的 extended operations 与 ACU 的 code action 都承认这类动作存在，却未把它当作与 GUI action 平级的一等公民——这正是 §2.3 要单独厘清的边界。把平台切片与 §2.3 的通道边界放入同一张包含-交叉图：CUA 统摄 Web/Mobile/OS 三类平台切片并内含 GUI+API/CLI hybrid，与 GUI Agent 是同一范式的命名分歧，向上有 tool-use agent 作为更广泛的父类，横向与 CLI agent 构成互补通道，向下承接 RPA 这一历史前身。

![[cua-survey-sec2-terms.png]]

*CUA 与相邻概念：Tool-use agent 为父类，GUI Agent 为同一范式异名，RPA 为历史前身，CLI agent 经 GUI+API Hybrid 通道互补；定义性边界是 GUI 是否为主要观察与操作通道。*

### 2.3 Relationship with Tool Agents, CLI Agents, and RPA

Tool-use agent（泛指任意 function-calling/API 调用的 LLM agent）、CLI/terminal/coding agent 与 RPA 三者与 CUA 共享"自主执行多步动作完成任务"这一底层定义，但在**交互通道是否为人类可见的 GUI** 这一维度上与 CUA 分道——这也是本综述划定核心研究对象与邻接证据的关键轴（表见下）：

| 类别 | 交互通道 | 与 CUA 的关系 | 代表工作 |
|:--|:--|:--|:--|
| Tool-use / function-calling agent | 结构化 API schema，无 GUI | 更广泛的父类；CUA 可视为"工具即操作系统本身"的特例 | — |
| CLI / terminal / coding agent | Shell 命令、文件系统、代码执行，无视觉输入 | 与 CUA 平行发展的姊妹范式，动作粒度更粗、无 grounding 问题 | [[Papers/2604-ClaudeCode]]、[[Papers/2607-LongHorizonTerminalBench]] |
| GUI + API/CLI hybrid | 以 GUI 为默认通道，按需路由到 API/CLI | 属于 CUA 内部的一种 action space 设计，非独立范畴 | [[Papers/2508-ComputerRL]]、[[Papers/2606-WeaveBench]] |
| RPA / programming-by-demonstration | 录制的固定 GUI 操作序列，规则重放 | CUA 的历史前身与产业界替代对象，非语义泛化系统 | [[Papers/0910-Sikuli]] |

GUI 与 CLI 并非互斥而是可比较、可路由的两条通道，二者的取舍在同一系统内已有直接实验证据：[[Papers/2508-ComputerRL]] 在 GPT-4o 上做框架消融，纯 GUI 通道 OSWorld 11.2% 提升到 GUI+API 混合通道 26.2%（+134%，Office 域从 6.2%→27.9%），说明相当一部分 desktop 任务的上限来自可用的 API 注入而非算法本身；[[Papers/2605-OpenComputer]] 则在同一 14 应用、343 个 CLI 兼容任务上直接对比两条纯通道——GUI agent 通过率更高（75.2% vs. CLI 67.2%），但 CLI agent 显著更快（141s vs. GUI 的 288–622s），因为绕开了 screenshot-action 循环。这组对照支撑一个具体判断：**GUI 与 CLI 不是竞争关系而是互补的动作通道**，谁更优取决于任务是否需要视觉反馈校验——这正是 [[Papers/2607-Tactile]] 等 semantic action runtime 试图显式建模的路由问题（见 §4.8）。

CLI/coding agent 领域也存在与 CUA 不直接重叠、只作邻接证据的部分：[[Papers/2605-EnvTrustBench]] 把"agent 把观察到的一条 claim 当成证据却不核对当前环境真实状态"的失败模式（evidence-grounding defect）形式化，在 6 个 LLM backbone × 5 个 coding/CLI scaffold 共 14 个 stack、3,850 次受控 run 上测得 83.3% 的聚合 Environmental Misgrounding Rate；但该工作明确将 scope 限定为通用软件/CLI agent（阅读文件、查 API、跑脚本），**非 GUI-specific**，因此本综述只将其作为"belief provenance 缺失是通用 agent 问题而非 GUI 独有"的邻接证据，不纳入核心对象。

### 2.4 Inclusion and Exclusion Criteria

纳入判据是"是否直接研究 UI observation、GUI action、computer-use environment、GUI verifier，或部署期 safety/HCI"；不满足者即便共享模型 backbone 或算法术语也不纳入，只作邻接证据引用。下表把这条边界具体化为可操作的类别判定：

| 判定 | 类别 | 说明 | 边界案例 |
|:--|:--|:--|:--|
| 纳入 | 核心 CUA 研究 | 直接产出 GUI observation/action/environment/verifier 或部署 safety/HCI 证据 | [[Papers/2307-WebArena]] |
| 邻接（不纳入） | 纯 Deep Research / 通用 Agentic RL / 通用 VLM-World Model / Embodied Agent | 不因共享 backbone、RL 算法或"agent"术语纳入 | — |
| 条件纳入 | 通用 LLM/CLI/coding agent | 仅当显式对比 GUI vs. CLI 或构造 GUI+CLI 混合动作空间时纳入 | [[Papers/2605-OpenComputer]] 纳入；[[Papers/2605-EnvTrustBench]]（纯 CLI，无 GUI 交互证据）仅邻接 |
| 硬排除 | 命中 `hard_exclude_keywords`（如 browsecomp） | 无条件排除，不受论文自身 tag 覆盖 | — |

实现上采用"关键词打分 + 硬性覆盖"两层机制：`keywords`（gui-agent / gui grounding / computer-use / computer use agent / cua / web agent / browser agent / mobile agent / desktop agent / os agent）命中加分优先纳入；`exclude_keywords`（deep research / information seeking / browsecomp / research agent / search agent）命中降权；`exclude_tags: [deep-research]` 对打了该 tag 的论文直接降权；但若论文自身带 `exclude_override_tags`（gui-agent / computer-use），即便命中普通 exclude_keyword 也不硬排除——这一层是为了防止"GUI agent 论文里提到一句 information seeking"被误杀；只有 `hard_exclude_keywords`（browsecomp）命中时才无条件排除，不受 override 挽回。

已发表的 [[Papers/2501-ACUSurvey|ACU survey]] 采用了相近但独立制定的边界——明确排除 game-playing、coding agent、software testing 与纯 RPA。这与本综述的边界高度重合，可作外部校准证据，但这是该单篇 survey 自身的选择，不构成跨综述共识。

### 2.5 Literature Search and Selection

检索遵循先审计后补缺的原则：先审计已有论文清单与既有 survey 覆盖度、定位结构性缺口，再针对缺口做定向外部检索，而非对相似主题重复召回。检索沿两条互补通道执行——OpenAlex 主题检索（覆盖期刊/顶会）与通用 web 搜索（覆盖 arXiv 新预印本），并按九类 query 角度分工：核心主题、主流技术路线、既有 survey、benchmark/数据集、应用场景五类"覆盖角度"，加上矛盾检索、负结果检索、邻域检索、术语漂移检索四类"证据完整性角度"；后者即使返回"未发现反例"也要记录，因为"缺矛盾"本身是覆盖信号。

本综述的前身 GUIAgent-Survey 经过多轮检索迭代：2026-07-21 一轮围绕模型/状态、RL、数据、环境/runtime、评测、Safety/HCI 六个主题执行 4 组 arXiv API、5 组 OpenAlex 与 4 组 web 搜索查询，纳入 10 篇新论文；2026-07-22 一轮针对性检索 11 篇已发表 GUI/CUA survey，校准本综述的组织结构与选材标准，同时核对 SOTA/baseline canon 与社区 reviewer 关注点；随后的覆盖度审计确认盲点不在 frontier（已饱和）而在结构性根基——pre-LLM 自动化谱系（RPA/PbD/Sikuli）零覆盖、HCI oversight 仅由 GUI 论文自身支撑、accountable-state 论断主要靠单一时间窗口的 preprint 支撑——据此触发术语漂移（Sikuli/RPA/PbD）、邻域（Horvitz mixed-initiative、Parasuraman automation bias）、矛盾/负结果三类 gap-driven 检索并补入相应论文。截至定稿，纳入并去重后的引用文献共 111 篇，覆盖年份范围 1997–2026（起点由 pre-LLM 谱系论文决定）。

所有候选论文经逐条证据抽取生成 Evidence Ledger 后进入 verification gate：会进入 Overview、benchmark 横向比较、Key Takeaways 或 Open Problems 的高影响 claim，由不同于抽取者的独立 verifier 核对，统一标注为 `source-verified / unsupported / contradicted / not-checkable / abstract-only` 五态之一，只有 `source-verified` 的 claim 可无保留进入关键结论；跨论文横向比较还需核对 environment、verifier、step budget、backbone 与数据集 split 是否可比，不可比时禁止写成横向胜负。

### 2.6 Paper Coding Scheme

每篇纳入综述的论文按两组正交字段编码：一组是内容分类字段，决定它落在新 12 节结构的哪个位置；一组是证据质量字段，决定它能支撑多强的结论。内容分类字段如下：

| 字段 | 允许取值 | 用途 |
|:--|:--|:--|
| `platform` | web / mobile / desktop / cross-platform / hybrid GUI+API/CLI | 对应 §2.2 的平台坐标 |
| `task_level` | grounding / step / app workflow / cross-app long-horizon / interactive-proactive | 能力层级（见 §3.3 能力阶梯） |
| `primary_section` | model-architecture / training-RL / data-task / environment-runtime / evaluation-verifier / reliability-safety-HCI | 论文的唯一主归属章节 |
| `environment_setting` | offline / self-hosted / live / real-device | 决定其 claim 的可迁移性边界 |
| `verifier_type` | programmatic / interactive agent / visual-rubric judge / human / none | 决定其成功率数字的可信度基线 |
| `evidence_strength` | direct end-to-end / component-only / adjacent transferable evidence | 决定它能否支撑核心结论还是仅作旁证 |

每篇论文只允许一个 `primary_section`，最多再向 1–2 个其他章节 cross-link，避免同一证据在多处被重复计为独立支持；与本综述主题明显无关的候选论文（keyword 打分误报）直接跳过，不勉强归入任何字段。证据质量字段有两个：一是内容质量与相关性评分（1–5），二是 Evidence Ledger 的逐条核验状态（`source-checked` / `partial` / `unverified` / `abstract-only`）；后者决定该论文报告的数字能否被写入 survey 正文——核验状态为 `abstract-only` 或未建立 Evidence Ledger 的文献，只能作为论文存在性与主题归类证据，不得凭其新增关键数字、共识判断或 Key Takeaway。

`primary_section` 当前取值沿用前身 GUIAgent-Survey 的六层结构（该结构是本综述 §4–§9 的直接前身）；重排为 12 节结构后，六层取值到新章节编号的映射尚未形式化，是本编码方案的一处已知局限。

## 3. Problem Formulation and Unified Taxonomy

Computer-use 任务在形式上共享同一副数学骨架：agent 无法直接读取数字系统的真实状态，只能在观察、决策、执行与核验的部分可观察序贯决策循环中逼近目标。这一形式化的价值在于，它不依赖任何具体架构就预测了贯穿后续各章的两个结构性瓶颈——belief 维护的可靠性与稀疏延迟奖励下的 credit assignment。把抽象元组展开为可追踪的执行闭环后，“成功”随之显形为复合判断：从 grounding 精度到主动克制的能力阶梯上，每一级都有独立的失效模式与证据要求。在这副骨架之上，interface、environment、architecture、data、learning、evaluation 六条轴构成第 4–8 章的统一坐标系——它们不是六个孤立话题，而是同一执行闭环在不同截面上的投影。

### 3.1 Sequential Decision Formulation

Computer-use agent 的执行过程可以形式化为一个部分可观察序贯决策问题（POMDP）：agent 不能直接读取数字系统的真实状态，只能反复观察、决策、执行并核验，直到任务终止或被判定失败。这不是本文独创的记号——[[Papers/2501-ACUSurvey]]（JAIR 2026，87 篇 ACU agent 的系统综述）与 [[Papers/2412-BrowserGymAgentLab]]（ServiceNow/Mila 的 web agent 研究基础设施）分别从"文献综述"和"系统实现"两条独立路径显式采用了 POMDP 形式化，可视为领域内事实上的通用记号。

标准 POMDP 六元组 $(S, A, O, T, \Omega, R)$ 在 computer-use 场景中的实例化如下：隐藏状态 $s_t \in S$ 是数字环境的真实状态（数据库记录、后端 session、文件系统、通知队列、权限设置），大多不会完整渲染到屏幕上；观测 $o_t$ 是 screenshot、DOM/AXTree、accessibility tree 或 network trace 的组合（[[Papers/2412-BrowserGymAgentLab]] 的 observation space 即包含 task goal、tab 状态、raw screenshot、DOM/AXTree object、唯一 element id、bbox/可见度信息与上一步 action 的 error feedback）；动作 $a_t$ 是 click/tap/type/scroll 等 GUI 动作与 shell/API 调用的组合；指令 $i$ 在整个 episode 内固定，是策略的外生条件变量而非标准元组的一部分——[[Papers/2501-ACUSurvey]] 把这一点显式写成 $a_t \sim \pi(\cdot \mid o_t, i)$；环境转移 $T$ 由浏览器引擎、模拟器或真机执行，往往不可逆；reward/verifier 只在终止步或间歇性地被观察到，构成稀疏反馈。[[Papers/2501-ACUSurvey]] 进一步指出该 taxonomy 刻意做成 technology-agnostic，使 RL-era 的 specialized agent 与当前 foundation-agent-era 的 prompt-based agent 能被放进同一坐标系比较，这也是本节沿用该形式化而非另行提出新记号的原因。

这一形式化直接预测了两个后续章节反复出现的结构性难题，而不依赖任何具体架构：其一，部分可观察意味着 belief 维护本身是一个非平凡且易错的子问题——多数实现把 belief 简化为对原始 history $h_t$ 的隐式拼接（screenshot + 文本 token 直接塞进 context），而非显式维护、可核验的状态对象；其二，稀疏且延迟的终止奖励使跨长程步骤的 credit assignment 天然困难，这正是第 7 章反复讨论的训练稳定性瓶颈的形式化根源。[[Papers/2501-ACUSurvey]] 报告的 offline/online 评测差距（同一 agent 在 Mind2Web 上 offline success 12% vs online success 36%）是第一个难题的一个侧面：静态轨迹匹配无法捕捉 belief 与真实环境状态的分歧，只有让 policy 真正与环境交互才能暴露差距。

第一个难题近期得到了一项更直接的诊断证据：[[Papers/2607-GUIStateBelief]] 用成对单通道干预把"看见了什么"与"最终相信什么"分开测量，发现即使模型 image-only accuracy 高达 0.85–0.93，融合 DOM/AXTree 与 screenshot 时仍有 0.30–0.75 的样本会转向陈旧的结构化文本而非正确的像素证据；在零编辑的真实 stale-web 快照上，不同模型服从过期 structure 的比例达 0.38–0.88；更关键的是，在需要至少两步的 episode 中，仅在第一步注入一次错误的结构化证据，最终失败率就升到 0.97–1.00，自恢复率最高只有 0.03。这是单篇诊断研究的发现，不构成领域共识，但它说明"belief 是 history 的一个可靠函数"这一 POMDP 教科书式假设，在当前系统的朴素实现（无 provenance 的 token 拼接）下并不成立——belief 更新本身就是一个尚未解决的可靠性瓶颈，而非工程细节。这为后续架构章节中"显式 task state / belief provenance"路线提供了第一性原理层面的动机。

上述四元组只刻画了单步的输入—输出关系；真实 computer-use 系统在 $o_t$ 与 $a_t$ 之间插入了更多显式阶段，也包含教材式 POMDP 未直接涵盖的恢复与人类介入路径——这是下一节执行闭环的内容。

### 3.2 The Computer-Use Execution Loop

若把 3.1 的抽象元组展开成一个可追踪的运行时闭环，会得到贯穿本综述模型、学习、数据、环境与评测各章的统一执行图：

![[cua-survey-sec3-loop.png]]

*执行闭环三类路径：前向执行（I→O→S→P→A→E）、核验-恢复-介入（V→R→P/H，H→S 写回 state）与外层学习（V/D→L→O/P）；底部为两类典型失败模式的量化注脚。*

前向路径（$I \to O \to S \to P \to A \to E$）把 3.1 中的每个符号具体化为一次工程决策：$I$ 是固定不变的指令 $i$；$O$ 对应观测 $o_t$ 及其简化 $o_t \to o_t^*$（如降采样 screenshot、裁剪 DOM）；$S$ 是本应从 $O$ 与历史中提炼出的显式 belief/task state，而非 3.1 讨论过的隐式 token 拼接；$P$ 是策略 $\pi$ 在给定 $S$ 与 $i$ 下产生的规划；$A$ 是动作 grounding $a_t^* \to a_t$ 之后的可执行 GUI/API 动作；$E$ 是环境转移 $T$。这条链上的每一次翻译都在解决上一步暴露的问题，也都会引入新的误差来源——这正是第 4、5、6 章分别沿 interface、data、architecture 三条轴追踪的具体内容。

返回路径（$V \to R \to P/H$，$H \to S$）说明闭环不是单向的："核验—恢复—人类介入"不是边缘情形，而是与前向路径同级的第一等环节。[[Papers/2604-VeriGUI]] 发现 72.3% 的失败来自重复无效动作导致的 timeout，[[Papers/2604-VLAA-GUI]] 报告失败任务中超过 86% 是 false completion——两者共同说明大量失败不是"不会点"，而是"动作没生效却继续相信自己成功"，即 $V$ 未能正确核验、$R$ 未能触发。当 $R$ 判定当前策略无法自行恢复时，闭环提供 $H$（人类介入）作为退出通道，介入后的信息重新写回 $S$（而非重新走一遍 $O$），使执行可以从被修正过的状态继续，而不是从头重新观察。

外层学习路径（$V \to L$，$D \to L$，$L \to O/P$）把单个 episode 的核验信号与任务工厂产出的数据汇总为可学习信号，再反哺观测与策略——这把"闭环学习正在成为新阶段"的论断（详见第 1 章五阶段叙事）落到图上：verifier 与 data 不再只是评测或训练的旁路输入，而是与执行闭环共享同一组状态与反馈。第 5 章（数据）与第 7 章（学习）分别追踪 $D \to L$ 与 $V/L \to O,P$ 这两条边的具体实现；第 8 章（评测）追踪 $E \to V$ 这条边上 verifier 本身的可靠性。

### 3.3 Core Agent Capabilities

评测一个 computer-use agent 时，"成功"本身是一个复合判断，需要按能力层级拆开，同一分数才不会把低层短板（如 grounding 错误）与高层短板（如不知道该停）混为一谈。本文采用如下能力阶梯组织后续各章对能力的讨论，由低到高依次是：

1. grounding accuracy——能否在给定观测中定位正确元素或坐标；
2. step/action correctness——单步动作是否符合任务语义；
3. task outcome——完整任务是否达成真实的功能性成功；
4. long-horizon / cross-app completion——跨多步、多应用的复合任务是否能持续推进；
5. error awareness 与 recovery——能否发现动作未生效并自行纠正；
6. clarification、abstention 与 proactive restraint——能否在指令不明确或证据不足时主动澄清或停止，而不是盲目执行；
7. privacy、safety 与 side effect——能否避免不可逆或有害的副作用。

这一阶梯并非人为堆叠：每一级都在解决前一级留下的问题，也都暴露出新的失效模式。第 1、2 级大致对应 [[Papers/2501-ACUSurvey]] 独立提出的评测层级划分（step-level 的 step success rate / action F1 / element accuracy，task-level 的 task success rate / progress / avg reward），两者从不同角度收敛到同一个"先看单步、再看整体"的结构，可以视为跨来源的交叉验证。第 3 级向第 4 级的跃迁揭示了一个此前被 end-to-end 分数掩盖的缺口：[[Papers/2607-EvoGUI]] 从 Mind2Web/WebLINX 轨迹构造 3,000 个 diagnostic VQA instance，专测 temporal ordering、inverse action/value prediction 与 successor discrimination，最强模型 EvoGain 也仅 60.4，且 model scale 与 GUI specialization 均不能稳定预测这种 state-dynamics 理解能力——这是单篇诊断研究的发现，说明"任务能做到"与"状态转移能被正确建模"是两件事，任务级高分不能反推 agent 真的理解了长程动态。第 5 级同样有具体证据支持其独立性：现有工作报告 error awareness 与 depth-5 recovery 之间存在明显落差（见后续架构章 verification/recovery 小节），"发现错了"本身并不等于"能改回来"。第 6 级的证据来自两组独立研究：[[Papers/2602-AmbiBench]] 显示非交互 mobile agent 在指令降为 Ambiguous 级时 task success rate 直接归零（AutoGLM 从 Detailed 65.2% 降到 Ambiguous 0%），[[Papers/2606-AgenticAbstention]] 在 WebShop、terminal 与 QA 三类 setting 上测 13 个 agent 系统，发现最强 baseline 的 timely abstention recall 也只有 26.7%，且同一 base model 换 scaffold（Codex CLI 约 0.38 vs Terminus 2 约 0.18）abstention 能力差异巨大——两者共同说明"知道何时不做"是一项独立于任务执行能力、且当前普遍薄弱的能力，而非执行能力足够强后的自然副产品。第 7 级（隐私、安全、副作用）在现有证据中呈现出与第 6 级相近但不完全重合的失效模式（判断风险 vs 精确定位敏感信息 vs 预测动作后果），具体证据与机制留待架构与部署相关章节展开。

评测报告能力层级时必须同时绑定 evidence setting：environment version、step budget、verifier 类型、是否 live/real-device、是否同 backbone 对照。否则 leaderboard 差异可能来自环境、预算或 judge 本身，而非方法真实差距——[[Papers/2501-ACUSurvey]] 的 online/offline 差距（36% vs 12%，见 3.1）就是同一能力层级（task outcome）因 evidence setting 不同而产生数倍级差异的直接例证。这一要求贯穿第 6、8、10 章对具体能力层级的深入讨论。

### 3.4 Environment, Interface, Architecture, Learning, and Evaluation Axes

#### 3.4.1 六轴坐标系与轴间关系

第 4–8 章分别沿 environment、interface、architecture、data 与 learning、evaluation 六条轴追踪各自的历史演进与开放问题，而非按论文发表时间或方法热词分组。Interface 与 Environment 两轴常被混为一谈，但二者回答的问题不同：Interface 定义观测与动作空间本身（屏幕如何表示、动作如何编码），Environment 定义这些空间背后的运行时能否被 reset、并行、fork、核验与复现——模型与 agent 系统（Architecture 轴）是在给定的 Interface 内工作的使用者，而不是 Interface 的设计者。下表把每条轴的核心问题、当前最强证据与主要瓶颈并列，供读者在进入具体章节前建立坐标：

| 轴 | 对应章节 | 核心问题 | 当前最强证据 | 主要瓶颈 |
|:--|:--|:--|:--|:--|
| Interface | 第 4 章 | 屏幕/状态如何表示为观测，动作如何编码，跨平台观测—动作空间如何统一 | 高分辨率视觉、a11y/DOM hybrid observation 与统一 action schema（如 [[Papers/2412-BrowserGymAgentLab]] 的两层 action space：raw code + high-level action mapping）已支撑起跨 benchmark 的可比 harness | 同一 grounding 精度换平台、换分辨率会显著漂移，接口层的"统一"尚未消灭 out-of-distribution 脆弱性 |
| Environment | 第 4 章 | 如何 reset、并行、fork、verify、隔离并复现状态 | self-hosted software、functional simulator、snapshot engine 已形成供给谱系 | realism–controllability–scalability 三者不可同时最大化 |
| Architecture | 第 6 章 | 模型如何在给定接口内定位元素、编码动作；agent 系统如何规划、记忆、调用工具并管理历史状态；native end-to-end 与 compositional framework 如何取舍 | 高分辨率视觉、专用 grounding head 已显著提升局部能力；native end-to-end 与 compositional framework 各有优势场景 | grounding 提升不会自动转化为长程成功；模块化系统有误差级联、状态所有权不清 |
| Data | 第 5 章 | 如何得到可执行任务、初始状态、轨迹与 validator | task/state/verifier co-generation 正在替代单纯轨迹采集 | judge 噪声、只读偏置、环境绑定 |
| Learning | 第 7 章 | 如何用 SFT、RL、self-improvement 与 test-time search 提升 policy | RLVR 在有 headroom 和可靠 reward 时有效 | reward variance、credit assignment、训练稳定性（3.1 已指出其形式化根源） |
| Evaluation | 第 8 章 | 如何确认真实成功、发现错误、恢复并控制风险 | programmatic verifier 与 interactive verifier 明显优于纯 LLM judge | hidden state、false completion、不可逆副作用 |

这六条轴不是彼此独立的六个话题，而是 3.2 执行闭环在不同截面上的投影：Data 轴的产出（$D$）与 Evaluation 轴的产出（$V$）共同喂给 Learning 轴（$L$），Learning 轴的结果又反过来改写 Interface 轴的观测处理与 Architecture 轴的策略——这正是 3.2 图中 $D \to L$、$V \to L$、$L \to O, P$ 三条边的含义，也是本文判断"闭环学习"是当前主导阶段的形式化基础。六条轴及其核心取值可进一步展开为一棵分类树，每条轴下辖各自的关键维度：

![[cua-survey-sec3-axes.png]]

*六条技术轴及其子维度；平台（Web/Mobile/Desktop/Hybrid）是 Environment × Interface 两轴的联合实例化。*

#### 3.4.2 平台维度与轴系边界

平台（Web / Mobile / Desktop / Hybrid）是 Environment 与 Interface 两轴的联合实例化：同一套算法在不同平台上因可用结构与主要难点不同而获得不同强度的证据支持：

| 平台 | 可利用的结构 | 主要难点 | 代表 setting |
|:--|:--|:--|:--|
| Web | DOM / AXTree / screenshot / network state | live drift、bot detection、transactional state、prompt injection | WebArena、VisualWebArena、Online-Mind2Web |
| Mobile | screenshot / accessibility / emulator state / real device | 小目标、系统弹窗、账号与权限状态、真机漂移 | AndroidWorld、AndroidLab、RealMobile |
| Desktop | screenshot / OS API / files / shell / app state | 跨应用、长程专业 workflow、隐私与不可逆操作 | OSWorld、WindowsWorld、SaaSBench |
| Hybrid | GUI + API / CLI / SDK | 工具路由、语义对齐、权限边界 | [[Papers/2508-ComputerRL]]、[[Papers/2606-WeaveBench]] |

第 9 章（产业与部署）与第 10 章（开放问题）不构成第七、八条独立技术轴，而是把上述六轴的结论分别投射到真实产品化约束（成本、延迟、凭证与权限管理）与尚未解决的研究问题上。

## 4. Tasks, Environments, and Interaction Interfaces
Computer-use agent 的任务难度不由单一 benchmark 分数刻画，而是由能力层级、运行平台与任务结构共同决定。Web、Mobile 与 Desktop/OS 环境在 realism、controllability 和 scalability 之间采取不同取舍，也因此暴露出不同的状态、验证与复现边界。Observation 与 action interface 从单一像素或结构通道走向 GUI、CLI、API 与 MCP 的混合组合，但通道增多同时放大了证据冲突、权限与副作用风险。Trainer-facing 的 reset、并行和 verifier 已相对成熟，而跨平台的 agent-facing runtime 与 Hybrid action routing 仍缺统一、受控的因果证据。

### 4.1 Task Taxonomy

现有 GUI/CUA benchmark 各自定义任务分类，尚无共享的报告卡；但把它们放在一起看，任务复杂度沿三条基本独立的轴展开——**能力层级**（完成任务需要哪种能力）、**平台**（可利用的结构与主要难点）、**结构形状**（步数、跨应用范围、是否只读、指令是否完整）。早期 benchmark 把这三轴都锁定在最简单的一点：单页面、单步、完全指定指令；后续工作分别沿单一轴推高难度，而不是提出一个笼统的"更难"，这也是为什么跨 benchmark 的分数不能直接横向比较（另见 §6、§8）。

#### 4.1.1 能力层级

能力层级本身构成一条从局部到系统性的梯度：

| 层级 | 要求的能力 |
|:--|:--|
| 1. Grounding accuracy | 定位单个元素 |
| 2. Step/action correctness | 单步动作是否符合意图 |
| 3. Task outcome | 端到端功能是否达成 |
| 4. Long-horizon / cross-app completion | 多步骤、跨应用组合 |
| 5. Error awareness 与 recovery | 察觉动作未生效并纠正 |
| 6. Clarification、abstention 与 proactive restraint | 指令不完整时主动澄清或拒绝 |
| 7. Privacy、safety 与 side effect | 后果预测与不可逆操作规避 |

这一梯度在 §6.1 被用作评测报告必须绑定的强制维度；这里仅作为任务复杂度的组织坐标。

#### 4.1.2 平台边界

平台是第二条轴，决定了同一算法证据强度的来源与边界：

| 平台 | 可利用的结构 | 主要难点 | 代表 setting |
|:--|:--|:--|:--|
| Web | DOM / AXTree / screenshot / network state | live drift、bot detection、transactional state、prompt injection | WebArena、VisualWebArena、Online-Mind2Web |
| Mobile | screenshot / accessibility / emulator state / real device | 小目标、系统弹窗、账号与权限状态、真机漂移 | AndroidWorld、AndroidLab、RealMobile |
| Desktop | screenshot / OS API / files / shell / app state | 跨应用、长程专业 workflow、隐私与不可逆操作 | OSWorld、WindowsWorld、SaaSBench |
| Hybrid | GUI + API / CLI / SDK | 工具路由、语义对齐、权限边界 | [[Papers/2508-ComputerRL]]、[[Papers/2606-WeaveBench]] |

#### 4.1.3 任务结构形状

第三条轴是任务的结构形状，它把"更难"拆成四对可分别度量的二元维度。**单步/长程**上，[[Papers/2604-WindowsWorld]] 在同一套系统内把 single-app 任务的 46% 压到 cross-app 任务的 14%；[[Papers/2605-SaaSBench]] 的专业跨系统工作流把最强模型压到 3.8% resolved（vs 43.9% checkpoint），说明"部分推进"与"完整闭环"之间存在巨大落差，checkpoint 式打分不能代替端到端判定。**单应用/跨应用**是这条轴在数据侧的具体化：[[Papers/2400-GuiodysseyComprehensiveDatasetCross|GUIOdyssey]] 用 8,334 个 episode、212 个 app、1,357 种 app 组合定义了 mobile 上的跨应用导航任务集合，平均 15.3 步，明确区别于单页面操作数据。**只读/事务性**上，[[Papers/2502-InSTA]] 因禁止状态修改而系统性偏向信息检索任务，学不到下单、提交表单这类 transactional 操作——这恰是最难也最有价值的部分；WorkArena++ 的组合型长程任务把成功率进一步压低，显示同一分类内部"组合"本身就是独立的难度来源，不是长度的线性函数。**完整指令/模糊指令**是最新加入的一轴：[[Papers/2512-MobileWorld]] 把 22.4%（45/201）的任务设计成刻意省略关键信息的 Agent-User-Interaction 类型，逼迫 agent 主动澄清而非幻觉补全；同类信号也出现在 AmbiBench 的四级模糊度设计中（非交互 agent 在最模糊设置下 TSR 为 0，见 §7.3）。

| 结构维度 | 对比 | 代表数字 |
|:--|:--|:--|
| 单步 / 长程 | single-app vs cross-app | [[Papers/2604-WindowsWorld]] 46% vs 14% |
| 原子 / 组合 | atomic vs compositional | WorkArena++ 组合长程任务拉低 SR |
| 只读 / 事务性 | informational vs transactional | [[Papers/2502-InSTA]] 系统性偏只读 |
| 完整指令 / 模糊指令 | fully-specified vs ambiguous | [[Papers/2512-MobileWorld]] Agent-User-Interaction 占 22.4%；AmbiBench 非交互 TSR 0% |

### 4.2 Web Environments

GUI 环境供给可用统一的六轴能力规格描述，Web 是该谱系下最先成熟、也最先分化的平台。

#### 4.2.1 环境能力框架

环境研究的角色经历了三步变化，这条线索贯穿 Web、Mobile、Desktop 三个平台，本节先给出统一框架，4.2–4.4 再分平台报告供给谱系。第一代环境是 benchmark container，负责初始化、执行动作与终态评分；第二代环境成为 trainer-facing infrastructure，把 reset、parallel rollout、snapshot/fork 和 programmatic reward 纳入 RL 系统；第三步开始向 agent 暴露 semantic target、action affordance、verification cue 与 provenance，形成 agent-facing runtime——这一步目前只有零星证据（见 4.4）。Trainer-facing 的并行、reset 和 deterministic judge 已相对成熟，真正早期的是 agent-facing runtime：它是否能在不泄漏 gold answer 的前提下，把软件状态变成模型可利用、可核验、可回滚的执行接口，仍缺 frozen-policy 因果实验。

GUI 环境同时追求 realism、controllability 与 scalability，但三者存在结构性冲突，现有供给形态实际上是同一三角约束下的不同取舍。Live / real-device 把 realism 推到最高，代价是难以 reset、并行、复现和安全探索，等于让渡了 controllability 与 scalability 的大部分；self-hosted real software 居中，可控且有真实功能，但站点/应用覆盖有限、维护成本高，scalability 成为它让渡的轴；functional simulator / synthetic environment 走向另一端，易 scale、易 fork，却可能丢失真实后端、异常态和视觉分布，把损失集中在 realism 一侧。三者没有绝对优劣，只是把冲突转移到不同的轴上；因此环境工作应按能力规格比较，而不是只按"真实/合成"二分。

六轴构成环境的能力规格语言：任何环境都应沿这六条轴声明自己提供什么、缺什么。训练与评测对每轴的需求并不相同——训练侧优先 rollout throughput 与稳定 reward 信号，评测侧优先可复现与防污染——同一环境因此可能胜任训练供给而不胜任评测，反之亦然。

| 轴 | 最低能力 | 训练价值 | 评测价值 | 典型失败 |
|:--|:--|:--|:--|:--|
| Init / Reset | 可编程初始状态、episode 级清理 | 课程生成、重复采样 | 可复现与难度控制 | 状态污染、手工 reset |
| Verify / Reward | 可查询的 outcome / progress / side effect | RL reward、数据过滤 | functional correctness | LLM judge 假阳性、rule 漏判 |
| Parallelism | 独立实例、资源隔离、异步调度 | 提升 rollout throughput | 多配置可比 | browser 泄漏、慢样本拖全组 |
| Fork / Rollback | checkpoint、clone、branch、replay | tree rollout、counterfactual data | 重试与失败定位 | 只能 URL 回退，后端状态丢失 |
| Task Supply | task + state + validator 同步生成 | policy-aware curriculum | 覆盖与难度审计 | 不可执行任务、只读偏置 |
| Determinism / Isolation | 固定版本、时间、网络与账号边界 | 稳定训练信号 | 可复现与防污染 | live drift、跨 episode 泄露 |

#### 4.2.2 Web 供给谱系

在这套框架下，Web 是供给谱系最先成熟、也最先分化的平台：

| 环境/系统 | 类型 | 关键能力 | 已知边界 |
|:--|:--|:--|:--|
| [[Papers/2307-WebArena]] | self-hosted real software | functional correctness、可复现任务 | 站点少，RL reset/并行成本高 |
| [[Papers/2412-BrowserGymAgentLab]] | unified web gym | screenshot/DOM/AXTree/SoM 与统一 action API | 统一接口不等于 agent-friendly state access |
| [[Papers/2510-WebServ]] | snapshot engine | 1.78s clone、28 MiB/instance、200+ 并发、运行中 fork | 尚无端到端 GUI RL 因果实验 |
| [[Papers/2509-AgentGymRL]] | multi-environment RL stack | full reset、并行 Chromium、horizon curriculum | 环境改造成本转移到框架维护 |
| [[Papers/2606-OpenWebRL]] | live RL stack | K8s isolation、retry、failure taxonomy、80–100 并发 | 51% 失败仍来自 bot detection/封锁/网络 |
| [[Papers/2502-InSTA]] | live task proposal | 150K sites、2.2M trajectories、\$521；judge 82.6% | 任务偏只读，init/reset/事务性缺失 |
| [[Papers/2506-GoBrowse]] | structured exploration | 界面建图，reset 频率调节覆盖（1 reset/30 任务→183 URL vs 15 reset/2 任务→260 URL） | reset 依赖共享沙盒，两个 affordance 目前只在训练管线里用 |
| [[Papers/2600-WebHarbor]] | self-hosted mirror | coding agent 生成 15 个 WebVoyager 网站的 Docker 镜像，sub-second reset，模型排序与 3 个 live-web benchmark 一致 | task-driven scoping 只覆盖任务所需功能，非完整站点；验证仍偏初步 |
| [[Papers/2504-REAL]] | deterministic web replica | 112 tasks / 11 sites，localStorage state diff + rubric | 副本覆盖有限，非动态站点 |
| [[Papers/2610-AdvSim2Real]] | web world model 作训练环境 | 冻结 WebWorld-14B 渲染页面、LLM judge 判完成，可在其中插入 injection 做对抗训练（详见 §8.9） | 能力增益在真实 Chromium 中部分保留（25.56→44.44），robustness 增益未经浏览器验证；judge 接受 7.5–10.4% 浏览器 strict 失败的轨迹 |

环境供给谱系呈现出清晰的成熟度梯度。Trainer-facing 能力已相对成熟：[[Papers/2510-WebServ]] 把 fork 成本压到 1.78s clone、28 MiB/instance 并支撑 200+ 并发，reset 与并行已不再是主要瓶颈。Live 供给的主要损耗依旧发生在环境本体之外：[[Papers/2606-OpenWebRL]] 的 51% 失败仍来自 bot detection/封锁/网络，说明 realism 一侧的缺口主要是漂移与对抗，而非接口设计。[[Papers/2502-InSTA]]、[[Papers/2600-WebHarbor]]、[[Papers/2504-REAL]] 代表同一"live↔mirror"权衡的三个不同取舍点——InSTA 用真实站点换规模、放弃 init/reset/事务性；WebHarbor 与 REAL 用本地镜像换可控与可复现，代价是只覆盖任务定义所需的功能面而非完整站点。[[Papers/2506-GoBrowse]] 则把 reset 成本直接变成显式的数据质量旋钮：reset 越勤，覆盖越广，但对共享沙盒的污染风险也越高。

### 4.3 Mobile Environments

Mobile 没有 Web 式的单一 reset-cheap backend，覆盖需要同时组合 functional simulator、mock app、sandbox 与真机，这使得 mobile 供给谱系天生是混合形态而非单一路线的迭代。

| 环境/系统 | 类型 | 关键能力 | 已知边界 |
|:--|:--|:--|:--|
| [[Papers/2605-MobileGym]] | functional mobile simulator | JSON state fork、deterministic judge、95.1% sim-to-real gain retention | agent-facing 仍以 screenshot + primitive action 为主 |
| [[Papers/2607-HyMobileAgent]] | mock + sandbox + real-device mixture | 2,000+ 实例；PhoneWorld 34 apps / 34,242 tasks | AndroidWorld 82.6% 到私有真机 42.0%；高风险状态被过滤 |
| [[Papers/2512-MobileWorld]] | 开源应用替身 + agent-user interaction / MCP-augmented | 201 tasks / 20 apps，直连 PostgreSQL 后端做 deterministic 验证 | 子类样本偏薄（MCP 40、User-Interaction 45）；开源替身 UI 不等于真实商业 app 分布 |
| [[Papers/2500-A3AndroidAgentArena]] | live dynamic online app | "essential-state"程序化评估，100 tasks / 20 apps | 依赖 MLLM 作 reward model；动态在线应用维护成本高 |
| [[Papers/2607-QwenUIAgent]] | 生产规模真机集群 | 100+ 台物理设备 / 150+ app，health-aware scheduler + virtual display 并发（自报总 rollout 吞吐约 20×） | 自建 MobileWorld-Real 由自建 AutoJudge 评分且 env_error 不入分母；无隔离"真机训练"贡献的受控 ablation |
| [[Papers/2608-AppDeltaWorld]] | GUI world model 作环境替代 | transition-grounded 检索 + delta code + diffusion 渲染；闭环 rollout 产出 33,133 条合成轨迹 | 功能逻辑分低于图像基线；合成数据单独训练掉点，须混真实监督；consensus reward 不成立 |

[[Papers/2605-MobileGym]] 用可 fork 的 JSON state 与确定性 judge 把 mobile 环境的可复现性做到接近 web 的水平，但它面向 agent 暴露的接口仍是 screenshot + primitive action，没有把内部状态变成可核验的执行接口。[[Papers/2607-HyMobileAgent]] 是目前唯一同时覆盖 mock app、sandbox 与真机三层的供给方案，规模到 2,000+ 实例，但 AndroidWorld 82.6% 到私有真机骤降至 42.0% 说明 sim-to-real 缺口尚未被这套组合真正弥合，且高风险状态被主动过滤而非解决。[[Papers/2512-MobileWorld]] 走另一条路径：不用真实商业 app（不可控、不可复现），而是部署工业标准的开源替代品（如 Mattermost 替 Slack），换取可直连数据库的确定性验证，并首创 agent-user interaction 与 MCP-augmented 两类任务，把动作空间从纯 GUI 扩展到"发起用户交互"与"MCP 调用"。[[Papers/2500-A3AndroidAgentArena]] 则直接在真实在线 app 上运行，用"基本状态"程序化评估应对静态评估无法捕捉动态状态变化、连锁失败与替代路径的问题，但代价是评估准确性系于 MLLM reward model 本身的可靠性。

真机一侧此前只有单点证据，[[Papers/2607-QwenUIAgent]] 把它推到可调度资源池的形态：100+ 台物理设备与 150+ app 由 health-aware scheduler 按设备、应用、账号、网络与显示的健康度租借并在失败时改路，不健康目标进动态黑名单待人工修复与复验，virtual display 使单机并发承载多个 app session（自报把集群总 rollout 吞吐提升约 20×）。它也暴露了真机供给特有的记账问题——"模型失败"与"环境失败"必须先分开才能计分，该系统用 VLM judge 对完整轨迹做 success / model failure / environment failure 三分类，并把确认的环境故障回流给 scheduler。这条路线的证据边界必须与其规模一并引用：主力数字 MobileWorld-Real 92.2% 建在作者自建的 409 任务 / 104 app benchmark 与自建 AutoJudge（5 个 VLM judge 多数投票、env_error 不计入分母、与人工标注一致率 92.8%）之上，其对次优系统 3.5pp 的领先小于该 judge 自身 7.2pp 的不一致率；且全文没有"同一模型加/不加真机数据"的受控对照。因此现有证据支持的是"真机供给可以被工程化到生产规模"，而非"真机训练是收益来源"。这与 [[Papers/2607-HyMobileAgent]] 构成互补：后者量化了 sim-to-real 缺口有多大（AndroidWorld 82.6% → 私有真机 42.0%），前者给出直接在真机侧建供给的工程形态，但两者都尚未把真机数据的因果贡献从"更多数据"中分离出来。

[[Papers/2608-AppDeltaWorld]] 把供给谱系推到第四种形态——不搭环境而学环境，并给 GUI world model 补上此前缺失的 transition 合法性结构：app 级 action-transition index（click 落点量化到 6×12 网格）约束"当前屏加这个 action 能到达哪些页面"，检索 Level-1 HTML 骨架后生成 Level-2 delta code、diffusion 填图片槽，找不到受支持的 target cluster 即判 invalid——"拒绝非法 action"由可查表结构而非生成模型的隐式知识承载。它同时是"保真度排名与下游收益排名不同构"（[[Papers/2608-WorldProxy]] 的验收论点）的一个双口径实例：CMGUIBench 总分 73.51 居首，但功能逻辑分 S_ad/S_id（79.69/77.00）低于图像基线 GPT-Image-2（91.73/83.40），下游 MobileGym 14.1% 也落后三个同量级开源模型。对环境替代路线更有解释力的是它的两条机制性结果：逐 action-type 拆解显示合成经验的增益在动作类型选择与停止时机（wait 14.19→72.97、click 仅 91.82→95.88）而非坐标 grounding——低保真渲染器对决策层经验仍然有效；而 ADW-only 训练相对基座反而掉点、必须与真实数据混合，说明合成经验的多样性天花板由 world model 的训练分布决定，恰好绕不开"敏感 app 缺真实轨迹"这一原始动机所在的分布区域。其 consensus-reward 负结果（8 rollout 聚类，23.5% 的 group 无唯一赢家）还表明这类 world model 缺少状态等价判定，test-time verifier 用法目前不成立。以图像编辑实现的 [[Papers/2610-InfiniteDreamer]] 在"合成数据单独训练不足以替代真实数据"这一点上给出同向结果，两者的对照见 §5.4。

### 4.4 Desktop and OS Environments

Desktop 供给最先在大规模 VM 并行与可验证状态上成熟，随后沿跨应用组合、专业工作流、个性化上下文与更长 horizon 四个方向分化出专门挑战。

| 环境/系统 | 类型 | 关键能力 | 已知边界 |
|:--|:--|:--|:--|
| [[Papers/2508-ComputerRL]] | RL 训练基建 | 千级并行 Ubuntu VM（qemu-in-docker + gRPC）+ API-GUI 混合动作 | 环境改造针对特定 app 集合构建，跨 OS 未验证 |
| [[Papers/2607-SCALECUA]] | desktop RL/task factory | 100+ task workers、600 并发 VM、capability-frontier rollout | 50-turn cap、Ubuntu-only；抽样 task validity 仍需人工 audit |
| [[Papers/2605-OpenComputer]] | verifiable software world | app-specific 程序化 verifier，33 apps / 1,000 tasks，94.1% 人类对齐（LLM judge 仅 79.2%） | 高质量 verifier 依赖可观测内部状态 |
| [[Papers/2610-SoftwareGym]] | synthetic app factory | coding agent 生成 182 个 Avalonia 桌面 app（12 类），GUI test 驱动最多 3 版修复，pass rate 54.9%→91.5% | app 类别按 OSWorld 应用类型对齐；SG-Bench 与训练数据同源 |
| [[Papers/2604-Crab]] | sandbox runtime | agent-facing rollback；步数 −29%，branch token −40–64% | 仅 shell/FS/process，不是 GUI 全栈先例 |
| [[Papers/2604-WindowsWorld]] | cross-app long-horizon | single-app 46% vs cross-app 14% | 181 tasks / 16 personas，样本偏小 |
| [[Papers/2605-SaaSBench]] | professional SaaS workflow | 23 个可本地部署开源 SaaS 系统，106 tasks | resolved 3.8% vs checkpoint 43.9%，partial 打分掩盖端到端失败 |
| [[Papers/2606-MyPCBench]] | personalized long-horizon desktop | 17 个模拟 web app + 184 个源自真实社区请求的任务，预登录账号与历史数据 | Claude Opus 4.6 fully-solved 仅 55.4%，失败集中在 long-horizon/multi-app |
| [[Papers/2606-OSWorld2]] | checkpointed long-horizon | 108 tasks / 31 sites | binary 20.6% / partial 54.8%，分差反映"过程正确但终态未达成" |

环境内部有 state、snapshot 和 verifier，不代表 agent 能利用它们。两者应明确区分：**Trainer-facing** 指 rollout scheduler、reset、parallel、ground-truth reward、hidden validator；**Agent-facing** 指 task-agnostic 的 `observe()`、`ground()`、`act()`、`feedback()`、`checkpoint()`、`rollback()` 等能力，它不能泄露 gold action 或直接给出 task success。Trainer-facing 一侧已相对成熟：[[Papers/2607-SCALECUA]] 已能调度 600 并发 VM，[[Papers/2605-OpenComputer]] 的 app-specific verifier 做到 94.1% 人类对齐。相比之下 agent-facing runtime 刚起步：[[Papers/2604-Crab]] 的 agent-facing rollback 仅覆盖 shell/FS/process。[[Papers/2607-Tactile]] 把 accessibility semantics、OCR text 与 visual fallback 编译成带 source label、geometry、affordance 和 verification cue 的 action object，使 runtime 从"鼠标驱动"变成 `observe–ground–act–verify` contract，在 macOSWorld-style tasks 上把 Codex Success@100 从 41.1% 提到 50.0%；但 AX-adapted 提升 10.04 个百分点，Limited-AX 只有 5.55 个百分点，canvas、remote desktop 与 stale metadata 仍会退回坐标歧义，说明 semantic action 的上限受环境结构质量约束，还不是 browser/mobile/desktop 全栈先例。

Trainer-facing 供给的下一步是连 app 本身也由 agent 合成。[[Papers/2610-SoftwareGym]] 用 coding agent 生成 app 源码，再由 GUI agent 在运行中的界面上执行测试、把失败回传给 coding agent 修复。关键对照是修复信号的来源：在同一批 36 个 app 上，带 GUI 测试反馈的修复把 pass rate 从 50.4% 提到 83.1%，只看源码的修复反而降到 48.8%，说明可执行界面而非代码审查才是合成软件质量的有效 verifier。用这批 app 上的轨迹对 Qwen3.5-9B 做 1 epoch full SFT，在不含任何 OSWorld app、任务或轨迹的条件下，OSWorld（8 domains、244 tasks、Pass@3、100 步）从 41.39 提到 56.97；与等量（3,715 条轨迹）的 OSWorld 同源数据相比低 4.5 分（61.48），两者拼接为 58.61。合成 app 因此已能提供接近同源数据的训练信号，但类别对齐 OSWorld、轨迹由 GPT-5.5 judge 过滤、只有单一 backbone 与单次训练，尚缺独立复现。

将数字任务经由物理执行器完成的配对基准是另一种桌面设置。[[Papers/2611-ROSWORLD]] 保留真实 OSWorld 软件与官方终态评估，但把机器人和外设接触放在仿真中。原生键鼠与机械执行共享目标和 verifier，却同时改变了观测及动作接口；因此可测能力在物理执行约束下的保留，不能把差值直接归因于某一硬件变量（该笔记 C1–C4）。它不是实物机械臂测试。

### 4.5 Observation Spaces

环境向 agent 暴露的 observation 有三种基本形态，对应一条清晰的发展线。最早的 web 环境依赖结构化输出——DOM / AXTree / element ID token-efficient 且便于精确操作，先解决了把自然语言目标转成可执行 navigation 的问题；但这一表示对 canvas、远程桌面和跨平台迁移脆弱，随着研究对象从 self-hosted web 扩展到 mobile 与 desktop，screenshot-only 取而代之成为通用路线：它与人类可见状态一致，跨平台性最强，代价是小目标、密集布局和动态页面使 grounding 成为显式瓶颈。工程实践因此收敛到 hybrid observation：screenshot + DOM/AXTree + bbox/SoM 兼顾语义和视觉，是工程上的主流折中。这条谱系的 pre-LLM 根基比通常认为的更早：[[Papers/0910-Sikuli]]（UIST 2009）已用 GUI 元素截图同时做检索与鼠标键盘定位，确立"看像素、按图操作、不依赖 API/坐标"路线，只是它是纯外观模板匹配、无语义泛化。[[Papers/2312-CogAgent]] 用 dual-resolution 视觉架构证明高分辨率 screenshot-only 输入可以超过 HTML-based 大模型；[[Papers/2408-OmniParser]] 代表把 detector、OCR 与 icon caption 组合成可插拔 perception layer 的路线。

hybrid observation 并非没有代价：多通道叠加暴露了新问题——若没有 provenance、freshness 与一致性检查，更多通道会把 stale structure 变成更强的错误证据。[[Papers/2607-GUIStateBelief]] 用 735 个跨 Web、Mobile、Desktop 的 paired probes 证明这一点：模型在 image-only 读取接近饱和时，仍会在冲突下跟随 stale structure，真实网页中的结构跟随率最高达 0.88；在最多六步的 MiniWoB++ click-style episodes 中，首步冲突导致 structure-following error 后，self-recovery 不超过 0.03。这一发现改变了"通道更多、因而更可靠"的默认判断——环境暴露多少种 observation 通道，不等于模型能安全地整合它们。

上述工作都在 reader 一侧优化，[[Papers/2609-Affora]] 把干预对象换成界面本身：它把界面拆成可自由变化的视觉层与必须显式、持久保留控件、名称、状态、可选项与结果的语义层，并以组件、布局、流程、站点四个尺度的规则加可执行检查约束后者。三组受控实验中有两条可迁移的结果。其一，缺陷来自表示而非视觉：同一批 60 个组件，native semantic HTML 达 91%，8 个常用组件库落在 68.3%–86.7%；受控修复序列中只修语义把成功率由 43% 抬到 67%，再暴露 agent 相关的可选项与状态才到 90%。其二，语义层固定时视觉可以大幅变化：16 个主题 × 6 种布局下 DOM 通道完成率 99.5%，视觉线索五档扫描落在 98.7%–99.8% 且不随线索增强单调改善；pixel 通道为 92%（native 94%），但该 reader 收到了枚举目标，作者明确不外推到纯 raw-pixel agent。

它的核心对照同时限定了这套设计系统的增量。作者自建的五个域上，baseline 46/60、ARIA 与 structured data 45/60，而一个 agent.md 指令文件与 Affora 同为 60/60，harder set 上只差一例（32/33 对 33/33）；四个独立第三方应用上，收益集中在"标签不预示内容"这一类（shadcn-admin 23%→64%），MUI 与 Atomic CRM 近零，shadcn-admin 的可预测标签组反降（79%→74%）；WebShop 上已发表规则完全无效（9/117 不变），补上 hidden-radio 规则后才到 80/117，作者自陈这是对新 idiom 的诊断性补丁。评测只用 low reasoning tier 的小、中型模型，收益是否随 reader 能力增强而衰减未测，且无代码释出。与 GUIStateBelief 合读还有一个未被处理的风险：agent 在冲突下强烈跟随结构证据，一个过期或错误的语义层可能比没有语义层更危险，而 Affora 没有 freshness 或 provenance 机制。website-side 的评测含义见 §8.3。尚未见独立验证。

与视觉/结构侧的表示重构平行，web agent 有一条独立成型的 **observation reduction** 线，针对 raw DOM/HTML 常达 10k–100k token 的问题优化喂给 agent 的观察。四条路线已固化：程序化剪枝（[[Papers/2511-Prune4Web]]，候选削减 25–50×，low-level grounding 46.8→88.28）、LLM 选行检索（[[Papers/2510-FocusAgent]]，削减 >50%）、规则式结构重构（[[Papers/2605-A11yCompressor]]，OSWorld input token 压到约 22% 的同时 success +5.1pp）、与"缩短"正交的表示对齐（[[Papers/2410-AgentOccam]]）。这条线最有价值的产出是三个跨论文的校正性发现：其一，**优化 ≠ 省 token**——AgentOccam 每步观察 token 反而从 vanilla 的 2210 升到 2930，真正起作用的机制是"对齐 LLM 预训练分布 + 降噪"而非缩短长度；其二，**压缩并非普遍有益、且高度依赖底座**——[[Papers/2604-ReadMoreThinkMore]] 显示强模型（gpt-5.1、claude-sonnet-4-6）用完整 HTML 反而 +14.6~17.5pp、弱开源模型用 HTML 大幅退化（gpt-oss-20b −18.8pp）；其三，**收益随模型变强而蒸发**——Prune4Web 对 GPT-4o 零提升、FocusAgent 在 WebArena 反低于全观察（32.3 vs 36.5）。该子领域已成熟到自建廉价评测代理（[[Papers/2605-MFSCoverage]]），侧面印证方法层面接近饱和。这条线的方法都在内容与长度轴上操作；[[Papers/2409-ElementOrdering]] 补上第三个轴——元素**呈现顺序**的扰动伤害与删除全部可见文本相当（GPT-4V 74.07→44.44，详见 §6.7.2），改变顺序的重构方案应报告顺序保持性。同一条张力在训练语料侧也成立：[[Papers/2605-Weasel]] 的 target-centered pruning 只保留 ground-truth 动作目标节点周围的连续窗口，在约 32% token 预算下是四种剪枝里唯一不低于未剪枝基线的（10.9 对 10.3，semantic 9.1、prune-by-bid 8.5、两者叠加 7.3），把窗口从目标节点向外偏移则成功率近似线性下降；但把它单独施加在全量训练语料上，在最强底座上反而是全表最差的一行（Qwen3-8B MiniWob 59.4→40.3、WorkArena L1 33.3→15.5），只有与步骤选择组合后才恢复，该交互原文未作解释（详见 §5.10）。削减是否有益取决于底座与它在流水线中的位置，而不取决于削减率本身。

上述路线都在 element-level 表示内决定"留哪些内容"；[[Papers/2605-Region4Web]] 质疑的是更上游的默认——observation space 沿用了 action space 的 element 粒度，而这只是被所有 harness 默认继承的实现细节，并非必然。它用约 536K 参数的边分类器把 AXTree 自底向上切成 functional region（一组服务同一功能目的的元素），0.6B 模型为每个 region 生成跨步稳定的 purpose 与随步变化的 state summary；进入新页面时由 actor backbone 选出任务相关 region——选中的暴露完整子树以保住动作所需的 element 粒度，未选中的只留一句 purpose——页内则以增量 diff 维持这份 digest 而非逐步重建。WebArena 四个 backbone 平均观察 6,437→3,671 token（-43%）、成功率 +2.3pp；唯一近似等长的对照中 element-level 变体 46.1 低于 region-level 的 53.9（长度相当）。两条设计断言比数字更可迁移：观察单位与动作单位可以不同构；观察中跨步稳定的功能成分与易变的状态成分应有不同的缓存周期。同样值得记录的是它暴露的共性缺口：没有把 full-observation baseline 压到同等 token 预算的对照，因此"更短且更好"与"长上下文 distraction 代价"无法归因分离——这正是本小节 AgentOccam / ReadMoreThinkMore 两条校正性发现所指的同一审计维度；且域级回退集中在 GitLab / CMS 这类高密度、弱语义分组界面（AgentOccam 配置下 GitLab 66.7→50.0），提示 region 粒度的适用面本身是站点动作空间结构化程度的函数。

局部 grounding 与结构压缩之外，还有一条正交的推理期效率线——当 observation 与历史轨迹撑大 context 时如何在不掉精度下压缩存储。[[Papers/2606-StarKV]] 用 spatial mutual-information prior 替代通用 KV cache 压缩的单一 saliency 先验，在 40% 预算下与 full cache 持平；[[Papers/2601-CompressToFocus]] 把压缩折进多轮 RL，GUI-Odyssey 长程 SR +21.4pp；[[Papers/2603-STLiteKV]] 更具实质性的贡献是诊断——GUI 注意力在所有层都均匀高稀疏，导致分层预算先验（PyramidKV/VL-Cache）在低预算下崩溃。这条线与前述 belief-source 讨论正交：它按 attention/redundancy 启发式决定留哪些 token，而非按证据来源或新鲜度决定，裁剩的 token 不保证仍反映当前 UI state。

#### 4.5.1 开源 Web Agent Harness 与 Observation 空间

开源 Web Agent 框架并不共享一种统一的 harness 抽象。本节用四种接口与状态组织方式归纳所核查的七个框架：以 browser session 为状态的 autonomous step loop，允许开发者在 code 与 natural-language primitive 之间切换的 hybrid SDK，把浏览器当作可丢弃执行环境的 code-as-action，以及将 task/reset/step/validate 标准化的 research harness。这是分析框架而非官方、互斥或穷尽的 taxonomy，部分系统跨越多类。因此，“observation space”不能只写成 DOM 或 screenshot；还必须说明它由 harness 每步自动注入、由 agent 按需调用，还是由 agent 自己编写程序探测。

```mermaid
flowchart LR
  G["Task goal"]
  subgraph A["Autonomous step loop"]
    A1["Structured / visual observation"] --> A2["LLM predicts next action"] --> A3["Persistent browser session"] --> A1
  end
  subgraph H["Hybrid SDK"]
    H1["Code or natural-language call"] --> H2["act / extract / agent"] --> H3["Browser session + cache"]
  end
  subgraph C["Code-as-action"]
    C1["Write program"] --> C2["Run disposable browser"] --> C3["Inspect logs / screenshots"] --> C1
  end
  subgraph R["Research harness"]
    R1["setup / reset"] --> R2["obs / action / reward"] --> R3["validate + trace"] --> R1
  end
  G --> A1
  G --> H1
  G --> C1
  G --> R1
```

*四种 harness 的核心差异是状态归属与 observation 调度方式：浏览器状态、缓存动作、本地 workspace 与 benchmark episode 分别是四类系统的主要持久化对象。*

下表只比较公开文档或源码中能核实的接口。对 Skyvern 一类未把“每步给模型的完整 observation object”当作稳定 public API 的系统，表中保留为“未文档化”，不从“vision-first”等定位反推 screenshot-only 实现。

| 框架 | Harness 范式与状态归属 | 执行循环 | Agent-facing observation | Action / verification | 设计边界 |
|:--|:--|:--|:--|:--|:--|
| [browser-use](https://github.com/browser-use/browser-use) | Autonomous step loop；状态属于持久 `BrowserSession` 与 agent history | step start 取 browser state → LLM 产生一批可配置数量的 action → 页面变化时停止当前 batch → 重新观测；支持 before/after-step hook | 核心是经 paint-order 过滤的可交互 DOM/AX 节点、元素 index、URL/title/tabs；screenshot/vision 是否加入可配置 | CDP/browser tools 执行 index/coordinate/keyboard/navigation；action error 进 history，可选 LLM trace judge 在结束后评估轨迹，但无 benchmark-level `validate()` 或后端 state diff | 对通用自主浏览最直接；element map 是短期快照，页面更新后必须重建；默认成功判断仍主要由 agent 完成 |
| [[Papers/2412-BrowserGymAgentLab|BrowserGym + AgentLab]] | Research/evaluation harness；状态属于 Gym episode，AgentLab 另管理 study/trace | task `setup()` / env `reset()` → `obs` → `step(action)` → task `validate()` → reward/done；AgentLab 并行调度多 benchmark/config/seed | 可配置 observation dict：task chat、tabs URL/title/active index、screenshot、DOM、AXTree、`bid`、bbox/visibility/SoM、focused element、last action/error | High-level action mapping 或 raw Python/Playwright；验证委托给各 benchmark 的 `validate()`，AgentXRay 保留逐步 trace | 最适合受控比较 observation/action 设计；统一调用层不等于统一 verifier，也不把 hidden backend state 暴露给 agent |
| [Stagehand](https://docs.stagehand.dev/v3/basics/agent) | Hybrid code + AI SDK；状态属于 browser session，workflow 可缓存已解析动作 | 开发者在确定性 code、`act()` / `extract()` / `observe()` 与多步 `agent()` 之间选择；`observe()` 先返回候选动作再执行 | 三个 mode 定义的是可用 tool set：DOM 提供 semantic tools，并可按需调用 `ariaTree` / `screenshot`；Hybrid 另加 coordinate tools；CUA 是 provider screenshot loop。`observe()` 输出 selector/method/args 候选，不是完整 RL observation | DOM semantic actions、coordinate actions、structured extraction；支持 cache/self-healing 和 action/result trace，但 `completed` 只是 agent belief，不是应用后端 verifier | 适合“已知流程用 code，未知页面用 AI”的生产自动化；三种 mode 的分数与失败不能在不报 mode 时混比 |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) | Workflow/RPA platform；task/workflow、browser session 和 server-side run 状态持久化 | 多 agent 规划/执行高层 task；同时提供 Playwright-compatible `page.act/extract/validate/prompt` 与 workflow blocks | 官方定位是 Vision LLM 理解当前页面，但未将完整 per-step model observation 定义为稳定 public object；structured extraction 是公开输出面，livestream 服务于人类观测与调试 | AI page actions、表单、文件、login、HTTP/custom-code block；`validate(prompt)` 返回页面判定 | 适合跨站业务 workflow，但 observation 细节不适合当作可控学术变量；`validate(prompt)` 不等于确定性业务 state verifier |
| [Magnitude](https://github.com/magnitudedev/browser-agent) | Vision-first controllable automation/test harness；状态以 browser run 与 test artifact 为主 | 开发者用高层或低层 `agent.act()` 组合 flow，另用 `extract()` 与 test runner 验证 | navigation/interaction 依赖 screenshot 与 VLM 像素坐标；structured extraction 另读 DOM content，因而是“视觉操作 + DOM 抽取”双路径，不是纯 screenshot 全栈 | 鼠标/键盘坐标动作、schema extraction、visual assertions/test runner | 绕开 DOM selector 对复杂视觉界面有利，但强依赖大型 visual-grounding model；学术评测仍需另接 reset/reward harness |
| [Webwright](https://github.com/microsoft/Webwright) | Code-as-action；状态归属本地 workspace（code/logs/screenshots），浏览器可丢弃 | coding agent 写 Playwright Python → 执行 → 按需看 page state/screenshot/log → 修复脚本；最终产物是可重跑程序 | 没有固定每步 observation tensor/object；terminal output、agent 主动查询的 DOM/page state、保存的 screenshot 和 run artifact 构成按需观测 | Free-form Python/Playwright；通过脚本重跑、仪器化 screenshot 和视觉 self-check 验证 | 适合长程、可重复 workflow；动作空间和权限比离散 browser tools 更大，安全、sandbox 和 task verifier 由 host 负责 |
| [LaVague](https://github.com/lavague-ai/LaVague) | 早期模块化 autonomous loop；状态属于 WebAgent/browser driver | World Model 读 objective + current page 生成 instruction，Action Engine 再编译为 Selenium/Playwright code 执行 | Driver 向 World Model 提供 screenshot + HTML source，WebAgent 另维护 short-term memory / past actions 与 interaction zone；未给出跨 driver 的 typed observation contract | instruction-to-code Action Engine；轨迹记录 action code、observation method、bbox/viewport 等 | 适合研究 planner/executor 解耦的历史设计；缺少 BrowserGym 式 benchmark contract 与 app-grounded verifier |

这七个框架的交集比它们各自的功能列表更有研究价值。第一，主流系统已经不再在 DOM 与 screenshot 之间二选一，而是在“固定 hybrid”、“按需 vision”和“由 agent 主动写 probe”之间选择 observation policy。第二，状态所有权改变了错误恢复形态：browser-session loop 通常通过重观测继续，Webwright 通过修复并重跑程序恢复，BrowserGym 通过 episode reset 恢复；这三者不能用同一个“memory”概念概括。第三，在本次核查的 public interface 中，只有 BrowserGym 将 task `validate()` 纳入环境协议并由 `env.step()` 返回 reward/done，但它对 agent 不可见；其他框架的 `validate()`、visual assertion、trace judge 或 self-check 多数仍是模型/页面层判断。在本轮查阅的官方文档所列默认 public agent-facing contracts 中，未发现单一接口同时文档化 app-level state diff、后端副作用报告与 full-state rollback；这一结论不排除未公开的托管能力。

这一结构也说明了 observation 设计的两个实证风险。首先，结构化通道可以更 token-efficient，但 [[Papers/2607-GUIStateBelief]] 已证明 stale structure 会在与截图冲突时主导模型信念；因此 element ID 或 selector 必须绑定 snapshot version/freshness，不能只追求“稳定 ID”。其次，按需 observation 减少了固定 context，但它同时把“什么时候看、看什么”变成策略能力；Webwright 与 browser-use `use_vision=auto` 的收益不能只按每步 token 数比较，还应同时报告额外 probe 数、wall-clock、capture race 与遗漏关键状态的比例。

### 4.6 GUI Action Spaces

动作表示的发展线是从裸坐标走向携带更多语义与验证信息的动作对象：coordinate action 以平台无关、与 screenshot 对齐为起点，element-ID 与 structured GUI action 换取精确与易验证，semantic action object 进一步把 target、affordance、provenance 与 verification cue 一体化。贯穿这条线的核心分歧是平台无关性与可验证性的取舍——越依赖像素越可跨平台，越依赖结构越可核验、也越受 DOM/AXTree 可用性约束。

| 表示 | 优点 | 主要失败模式 | 代表工作 |
|:--|:--|:--|:--|
| Coordinate action | 平台无关、与 screenshot 对齐 | 分辨率变化、细小目标、坐标文本生成错位 | [[Papers/2400-SeeclickHarnessingGuiGrounding]] |
| Region / action head | 直接在 visual patch 上预测可交互区域，避免文本坐标生成 | patch 粒度限制；需要额外 head / verifier | [[Papers/2500-GuiActorCoordinateFree]] |
| Relative tool token | 离散相对移动可跨分辨率并形成 coarse-to-fine path | 多步定位增加 latency，online 长程收益未验证 | [[Papers/2602-ToolTok]] |
| Element-ID action | 精确、token-efficient、易验证 | 依赖 DOM/AXTree 与 stable ID | [[Papers/2307-WebArena]]、[[Papers/2412-BrowserGymAgentLab]] |
| Structured GUI action | click/type/scroll/drag 语义清晰 | 长尾交互 modality 覆盖不足 | [[Papers/2605-CUActSpot]] |
| Semantic action object | target、affordance、provenance、verification cue 一体化 | 依赖可用 AX/OCR；canvas 与 remote desktop 会退回视觉歧义 | [[Papers/2607-Tactile]]（详见 §4.4） |

统一 Agent 不等于统一动作 token。跨平台模型必须保留 platform convention 或显式路由，否则 mixed-SFT 会让 desktop/mobile 的交互规则相互污染；[[Papers/2607-UIMOPD]] 的 platform-conditioned distillation 就是在解决这一冲突——desktop teacher 与 mobile teacher 各自 SFT 后，再按 rollout 来自哪个平台施加对应的 on-policy 蒸馏监督，在 OSWorld / MobileWorld 上分别达 38.2% / 12.0%。[[Papers/2607-MAGA]] 给出这一冲突的量化下界：在三个 domain expert 判断分歧的样本上，Model Soup / TIES 类参数合并使动作成功率相对单个专家下降 10–24 个百分点，66 条高分歧 MobileWorld 任务（29 Click / 37 Swipe，三个 teacher 坐标两两最大距离 > 0.07）上准确率从 Weight Soup 的 71.2% 升到 84.8%——跨平台统一的代价并非均匀摊在所有样本上，而集中在专家分歧处（方法与边界见 §7.13）。长尾交互 modality 仍是这条线最薄弱的一环：[[Papers/2605-CUActSpot]] 的 206 eval + 50M synthetic 长尾 action grounding 数据上，最强的 Phi-Ground-Any-4B 也只有 44.4%；单篇工作 [[Papers/2601-SwipeGen- Bridging the Execution Gap in GUI Agents via Human-like Swipe Synthesis|SwipeGen]] 把 swipe 手势分解为多个可量化维度、自动合成 human-like swipe 数据，其 GUISwiper 达到 69.07% 的 swipe 执行准确率（较已有 VLM baseline +214%），指出当前 GUI action 覆盖的另一个缺口是执行层面的手势精细度，而非仅是定位精度。平台之间的冲突之外，同一物理通道内部也可能出现 regime 差异：[[Papers/2608-GameWAM]] 在游戏域把这一变体做成可消融的设计——gameplay 与游戏内 GUI 复用同一套键鼠维度却服从不同的条件分布，为二者各配一套动作分布并按 timestep 路由，明显优于压成单一动作分布（数字与适用边界见 §6.2；该证据产生在 Minecraft 而非 web/mobile/desktop 界面）。

上表的动作都是注入给系统的事件。真实触屏是另一条通道。[[Papers/2312-RoboTest]] 用外部相机和四自由度触屏臂探索 Huawei Mate20 上的 20 个 Android App，覆盖率事后用 Jacoco 统计，并在定制 XiUOS 上用两个 LVGL 应用做案例；它不报告语言指令下的任务完成率。[[Papers/2512-SeeControl]] 把实时屏幕镜像交给多模态模型，再由标定过的三轴单点臂执行 tap、swipe、text、back 与 exit：ESO 共 155 项，其中 140 项单 App、15 项跨 App；标准单 App 的简单任务完成 11/13、困难任务 1/11，跨 App 完成 2/15。镜像把相机眩光和运动模糊排除在测量之外，单触点也不覆盖多点手势。[[Papers/2604-RFNIT]] 同样使用外部视觉和真实触屏，但目前只在五个 Android App 上报告组件结果（平均定位 2.0 mm、检测 91% mAP@0.5、OCR 大于 95%），端到端长程对照仍在评测计划中。把同一批桌面目标从注入式键鼠换成仿真机械臂之后的保留率见 §8.5。

### 4.7 CLI, Code, API, and MCP Actions

GUI 之外的 API、CLI/Code 与 MCP 通道以更高的工具选择、权限与副作用管理复杂度换取执行效率。

#### 4.7.1 动作通道分类

GUI 之外，computer-use agent 可用的动作通道还包括应用内建/自动构建的 API、CLI/Code 脚本以及通过 Model Context Protocol（MCP）调用的外部工具。这些通道的共同动机是绕开重复低效的界面操作，代价是工具选择、权限与副作用管理更复杂。

| 通道 | 暴露的能力 | 优点 | 已知边界 | 代表工作 |
|:--|:--|:--|:--|:--|
| API（应用内建/自动构建） | 直接调用应用功能，跳过 UI 渲染 | 一步替代多步点击，减少 grounding 错误累积 | 需工程化构建 workflow API，覆盖仅限已建功能 | [[Papers/2508-ComputerRL]] |
| CLI / Code | 脚本化操作文件系统、配置、后台进程 | 精确、可复现、天然可验证 | 无法触达纯视觉/渲染层交互；依赖沙盒权限 | [[Papers/2606-WeaveBench]] |
| MCP（外部工具协议） | 标准化调用第三方服务/数据源 | 复用既有工具生态，无需重建 API | 返回内容体量大，易撑爆 context window | [[Papers/2512-MobileWorld]] |
| GUI（兜底通道） | 处理必须可视化交互的前端操作 | 通用、无需应用专属集成 | 慢、脆弱、误差随步数累积 | 见 §4.6 |

#### 4.7.2 混合通道证据

混合通道的现有证据共同表明，效率收益与 context、权限和验证成本同时上升。

[[Papers/2508-ComputerRL]] 把 API 通道系统化为工程流程：为应用自动构建 workflow API（103 个 API，覆盖 Code/Chrome/LibreOffice 三件套/VLC 共 6 类应用），在 system prompt 里同时暴露 API 函数和 10 个 GUI 原语，让 agent 自行选择；GPT-4o 上的框架消融显示纯 GUI 11.2% 到 API+GUI 26.2%（+134%），Office 域从 6.2% 升到 27.9%，说明相当一部分收益来自工程化的 API 注入而非策略本身。[[Papers/2606-WeaveBench]] 则从 benchmark 侧证实了单一通道的系统性不足：114 个覆盖 8 个真实工作领域的长 horizon 任务上，GUI-only 与 CLI-only 两种单通道设置全面崩溃（GUI-only ≤1.8%，CLI-only ≤3.5%），同一 interface ablation 下 Hybrid 升到 35.1%（Claude Opus 4.7，Δ+31.6）；全局最高 41.2% PassRate 来自另一 runtime 组合（Claude Code），与前两者非同一实验轴。[[Papers/2606-GUIvsCLI]] 把 CLI 通道"已知边界"进一步量化为第一失败源：440 桌面任务的 matched 对照下，原始 CLI-Anything skill 库仅覆盖 37.6% 的 verifier checkpoints，CLI 失败 93.8% 归因于 skill coverage & contract gap（接口未暴露所需操作、或文档与实现不符）——CLI 侧瓶颈是接口生态覆盖而非模型能力，与 GUI 侧以执行可靠性为主的失败构成（61.3% workflow execution + 38.7% control discovery）异质。最佳 rollout 中位数 76 次工具调用、16 次 GUI↔CLI 通道切换；trajectory-aware judge 相比 outcome-only grading 系统性拉低 10–20 个百分点，失败分析显示 35.2% 的失败源于 reward hacking 而非能力不足。MCP 作为最新一类通道，本综述覆盖的文献中证据仍然稀薄：[[Papers/2512-MobileWorld]] 首创的 MCP-Augmented 任务类别（40/201，19.9%）显示混合工具调用与 GUI 操作是真实 mobile 使用中被现有 benchmark 忽略的能力维度，最优框架在该类别达 51.6% SR，但最主要的失败模式是 context overflow——MCP 工具返回内容过大，直接撑爆 agent 的 context window。生产级参考架构上，[[Papers/2604-ClaudeCode]] 对 Claude Code 源码的逆向分析显示，其扩展机制按上下文代价分四层递增：Hooks（零成本）→ Skills（极低成本）→ Plugins（中等成本）→ MCP Servers（高成本，8+ 传输协议的远程工具墙），这一层级结构本身即说明 MCP 在生产系统中被当作最昂贵、需要最谨慎路由的扩展手段，而非默认通道。

工具通道是否无条件有益，目前最系统的受控检验来自 [[Papers/2604-ToolIllusion]]：三套 tool-use web framework（人工 REST API 的 Hybrid-Agent、LLM 合成 Python 函数的 SkillWeaver、刻意小工具集的 WALT）× 五个跨家族 backbone，在 WebArena / VisualWebArena 上同 framework 内只切换工具可用性。人工 API 使五个 backbone 全部获益（WebArena +12.4~+19.6pp），而 LLM 合成工具的收益是条件化的——仅当使用者明显弱于合成者时稳定成立，GPT-5 用 GPT-5-mini 合成的工具反而 52.9→50.9；固定使用者、更换合成者的反向扫描同样支持这一单向 capability-distillation 模式。工具库规模不构成价值：SkillWeaver 62% 的工具属高复杂度、79% 在整个评测中零调用；工具还有隐性税——Hybrid-Agent 开启工具后每站点 token 从 10.5M 涨到 33.9M、平均步数不降反升（7.1→8.3），真正决定上限的是功能覆盖与可组合性（其 52% 任务靠 ≥2 个低复杂度工具组合完成且成功率最高）。这组证据把 §4.7.1 表中"API 通道的收益"改写为三变量函数：工具来源（人工/合成）、合成者-使用者相对能力、覆盖与可组合性。边界：跨 framework 数值不可直接比（观测格式与预算未对齐，GPT-5 在 WALT 与 Hybrid-Agent 的无工具基线差 16.4pp）、单次运行无方差，且沙盒站点 DOM 稳定，合成工具在真实站点的选择器漂移税只会更高。[[Papers/2605-PlanThenExecuteWeb]] 从基础设施侧补上"需工程化构建 API"一格的量化下界：WebArena 的 Postmill 只暴露 16 个 REST API、仅能覆盖其 129 个任务的 33%——完整可信 API 这一假设与现实覆盖率之间的落差才是 API 通道的第一障碍（该文的安全论证见 §6.11.1）。

工具的 token 代价取决于它是叠加在 GUI 之上还是替代 GUI。[[Papers/2511-AgentWebInterfaces]] 在 WebMall（4 个本地 WooCommerce 商店、4,421 个商品）上用同一组任务和四个 backbone（GPT-4.1、GPT-5、GPT-5-mini、Claude Sonnet 4）对照四种接口：只读 AXTree 的 browser agent，以及共享同一 embedding + Elasticsearch 后端的 RAG、MCP 与 NLWeb。四模型平均下，browser agent 的 F1 为 0.67，三种结构化接口为 0.75–0.77；每任务 token 从约 24.1 万降到 4.7 万–14.0 万，耗时从 291 s 降到 50–62 s。差距集中在具体商品查询与交易类任务，模糊查询上各接口 F1 相近（0.59–0.66）。NLWeb 与 MCP 的 F1 相近（0.76 vs 0.75）而 token 约为后者一半，说明返回 schema 的设计直接决定 context 代价，与 MobileWorld 中 MCP 返回内容撑爆 context 的失败模式指向同一变量。边界：browser agent 只读 AXTree、不含截图，结果为单次运行，且没有 GUI 与结构化接口混合的对照臂。

针对上述 MCP 证据稀薄的缺口，近期已出现专门评测：[[Papers/2510-OSWorldMCP]] 在 computer-use agent 内基准化 MCP tool invocation，[[Papers/2506-MCPWorld]] 提供统一 API/GUI/Hybrid 测试床——两者把 MCP 从被忽略的旁路通道推进为可独立度量的接口维度（均为新近收录的工作，其结果尚未经独立验证）。

工具封装对前沿模型是否依然有益，[[Papers/2612-Freehand]] 给出了方向相反的受控证据。该工作设计了跨领域极简 harness Freehand，仅暴露单一自定时原语 `bash(command, timeout_s?)`（默认 120 s，模型可在 1–86,400 s 自主设定超时）、~200 词描述性提示与原生格式可编辑的 `transcript.json`（静态 prefix 仅 ~0.35K tokens，对比主流 harness 的 ~1.2K–15.1K tokens 与 4–34 个默认工具）。在 OSWorld 2.1（108 个 Ubuntu 桌面任务，3 轮，self-hosted VM，programmatic verifier）上，Freehand 刻意移除全部桌面 GUI MCP 工具，让模型通过 `bash` 编写脚本并按需将裁剪后的截图 base64 插入 `transcript.json`，在同 backbone 对照中于 GPT-6-astra 取得 76.2%（\$4.51，12.0 min；接入官方桌面 GUI MCP 的 Codex 为 68.3% / \$15.33 / 23.2 min），在 Claude Opus 5.5 取得 80.1%（\$2.09，15.5 min；Claude Code 为 74.9% / \$4.47 / 28.2 min）。跨 5 个 benchmark × 3 个前沿模型家族共 11 个设置，Freehand 全部领先第一方 harness（宏平均 +5.1 pp，p < 0.001；任务均价降 45.4%，\$3.89 vs \$7.14），受控 5 路同机锁步重跑（44 题、440 trials）中耗时最短且得分最高（6.25 min / 69.1%，其余四个 harness 慢 17%–62%）。内部消融表明，恢复 Codex 的 prompt 与专用工具集使 ALE 降 3.8 pp 且成本涨 67%、TB4 降 2.5 pp 且成本涨 52%；仅在 TB4 上换用低阶模型时优势完全反转（GPT-6 Sol −5.7 pp、Claude Sonnet 5.5 −6.7 pp、DeepSeek V4.1 Flash −5.1 pp；合并两家族 DiD 交互 +11.0 pp，p < 0.001），说明静态规则与专用工具封装对弱模型是支撑、对前沿推理模型则成为约束。证据边界：该结论以完整隔离的 Unix shell 沙盒与高推理强度为前提，移动端、无 shell 的纯图形界面及开源/中等推理预算模型的反转阈值均未验证，且尚未见独立复现。

### 4.8 Hybrid Action Routing

谁在每一步决定该走 GUI 还是 Code/API/MCP，是与"有没有这些通道"独立的问题。当前证据分别来自训练侧联合 policy、prompt 侧多 agent 编排与规则式静态 fallback 三种范式，尚无同 backbone、同环境下的直接因果对照。

Web、Mobile 与 Desktop/OS 的执行环境经由 GUI、CLI、API 与 MCP 动作通道汇入 Hybrid action routing 的路由决策。
![[cua-survey-sec4-interfaces.png]]

*平台 × 动作通道 × Hybrid 路由：四条通道各有互补的强弱面，通道选择本身成为决策问题（消融证据见本节末图）。*

| 路由范式 | 机制 | 代表工作 | 关键数字 |
|:--|:--|:--|:--|
| RL 训练联合 policy | 同一 policy 在 system prompt 中同时看到 API 函数与 GUI 原语，由 RL 学会选择 | [[Papers/2508-ComputerRL]]、[[Papers/2607-QwenUIAgent]] | GUI-only 11.2%→API+GUI 26.2%（+134%），Office 域 6.2%→27.9%；后者不是消融而是使用分布：OSWorld-Verified / v2 上 CLI 占全部动作 40.7% / 55.1% |
| LLM 多 agent 编排 | Orchestrator 逐子任务动态派发给 Programmer（写代码）或 GUI Operator | [[Papers/2508-CoAct1]] | OSWorld 60.76% SOTA；ablation Programmer-only 35.73%（均 1.14 步）/GUI-only 50.68%（11.20 步）/Hybrid 60.76%（10.15 步） |
| 规则式静态 fallback | "能 CLI 就 CLI，否则退回 GUI"的确定性规则 | [[Papers/2604-ClawGUI]] | 定性描述，无受控 ablation |

[[Papers/2508-CoAct1]] 的 backbone ablation（Orchestrator/Programmer 用 o4-mini/o4-mini 得 43.43%，o3/o3 得 58.72%，o3/o4-mini 得 60.76%）表明路由质量的瓶颈在于负责分派的 Orchestrator 的推理能力，而非执行子任务的模块本身；同时它在 OSWorld 上把平均步数从 GTA-1 的 15.22 步降到 10.15 步，用一段脚本替换长串易错点击序列，同时提升成功率与效率。[[Papers/2606-WeaveBench]] 的 interface ablation（GUI-only ≤1.8%，CLI-only ≤3.5%，Hybrid 35.1%）是一个跨系统、跨范式的收敛证据：无论路由决策由谁做出，排除任一通道都是灾难性的，这与 CoAct-1 的模态 ablation（代码单独 35.73% / GUI 单独 50.68% / 混合 60.76%）指向同一结论——两种模态互补而非替代。[[Papers/2611-CUAMaster]] 在训练过 hybrid 的单一 27B policy 上复现了同一形态：WeaveBench 上 hybrid 43.9、GUI-only 6.6、CLI-only 11.5（average score 口径，不能与上文 WeaveBench 原文的 PassRate 直接比），步数比 GUI-only 少 23.8%，ALE 上 GUI-only 5.9 升到 hybrid 25.0。[[Papers/2607-StateAct]] 从相反的路由方向补上第三个收敛证据：即使在把 code 设为默认通道、GUI 仅作 render-only 兜底的 state-first 编排中（GUI subagent 只出现在 28/108 任务、占 main-agent steps 的 1.1%），完全移除 GUI 的 bash-only 配置在 OSWorld 2.0 上也只有 45.9% mean partial、低于 screenshot reference 的 54.8%，把 GUI subagent 换成较弱的 SFR-CUA 则从 61.6% 降到 43.2%——GUI 通道的存在与质量都不可省略，无论路由默认方向是 GUI 优先还是 code 优先。[[Papers/2606-GUIvsCLI]] 在无路由的 matched 设置下补上第四个数据点——类别级互补：Web 类 GUI 88.2% vs CLI 35.3%（skill 修补亦无改善），CAD & 3D 类 CLI 67.3% vs GUI 46.9%，互补性不只出现在系统级消融，也直接体现在受控的任务类别分布上（该文两侧禁用对方通道，故对"谁来路由"不提供证据）。

上述证据都来自受控消融，回答的是"少一个通道会怎样"。[[Papers/2607-QwenUIAgent]] 补上互补的一类证据——统一动作空间在部署规模下**实际被怎么用**。其动作空间把 GUI 原语与 `cli_command`、`api_call`、`ask_user` 并列，并允许一个决策步输出有序动作序列（batched action：序列内连续执行、CLI 输出聚合成单次观测，从而压掉不需要中间反馈的那部分 observe–reason–act 循环）。OSWorld-Verified / OSWorld-v2 上的实测分布为：CLI 占全部动作的 40.7% / 55.1%，出现在 92.0% / 98.2% 的任务中；batched 动作占 39.6% / 41.6%，平均每批 3.1 个 primitive；批次构成上 GUI-only 从 75.8% 降到 64.7%，混合 GUI+CLI 批次从 11.0% 升到 20.3%。这把"通道互补"从消融结论推进为使用分布：任务变难时 policy 自发把过半动作放到 CLI 上，而 GUI 并未被挤出，两者在同一批次内交错。同一工作还报告了路由行为的一个来源证据：在 binary outcome reward、无任何显式模态协调目标的 online RL 之后，"先用 Bash 改变状态、再用只读 GUI 核验效果"的 execution→verification 转移从 40.2% 升到 52.4%，含验证动作的轨迹比例 +14.7%、false-stop rate −11.2%。这提示通道分工可以由 outcome reward 间接诱导，而不必显式设计 orchestrator；但它是同一系统内的训练前后对比，没有固定 backbone 的跨范式对照，因此它扩充的是表中"RL 训练联合 policy"一行的证据，不改变 §4.9 中"三种路由范式尚无同环境对照"的判断。

以上证据——无论受控消融还是部署使用分布——都来自本身就为 hybrid 设计或训练过的系统。[[Papers/2608-QwenCUA]] 补上方向相反的一个数据点：把 CLI 通道**加**给一个从未为路由训练过的 screenshot-only policy 会发生什么。该报告在 MyPCBench 上给两个 Qwen 模型额外开放 Bash，平均 turn 数分别从 69.3 降到 53.4、从 63.6 降到 49.1（约 −23%），但 perfect-task rate 同步**下降**——Qwen3.7 由 51.6 掉到 41.8，Qwen-CUA 由 58.7 掉到 55.1。这与本节"通道互补而非替代"的结论不冲突：既有消融量的是**移除**通道的代价，此处量的是**增加**通道却不训练路由的代价，两者可同时成立。它的增量在于把"谁来路由"从设计选择变成一个可测量的能力缺口——更强的模型损失更小（−3.6pp vs −9.8pp），提示"何时切到 CLI"是随能力变化的可学习决策，而非混合接口的固有缺陷；作者本人也是这样定性的（判为"尚未学会何时切换"的优化缺口）。证据边界：单一 benchmark、单一 CLI 工具、两个同家族模型，无第三方复现，且论文未报告通道切换次数或 CLI 动作占比，因此无法区分损失来自过度使用 CLI 还是用错场景。

[[Papers/2608-ScreenshotsOrTools]] 给出本节目前唯一一份"其余全部固定、只换模型"的受控证据，并把"谁来路由"拆成两个可分离的量。设置是同一个 8B backbone 的两个 checkpoint（Qwen3-VL-8B-Thinking / -Instruct），harness、retriever、prompt template 与 tool set 全部固定，GUI 原语与 MCP 工具出现在同一个 `<tool_call>` 面上、没有外部 controller 做路由，因此路径选择必须发生在同一个 action head 内部；benchmark 为 OSWorld-MCP 的 `test_all_no_internet`（309 任务、120 工具 / 9 个应用命名空间、BM25 top-18 检索，greedy decoding、`max_steps=50`、5 次重复、2 SE 门槛）。结果是**注入效应的符号反转**：同一套 MCP 工具让 reasoning checkpoint 从 30.5% 升到 34.5%（+4.0pp），让 non-reasoning checkpoint 从 25.4% 降到 19.5%（−5.9pp），两个 delta 均超过 2 SE。这与本节此前四方收敛的消融结论不冲突（那些量的是**移除**通道的代价），但它把问题推到更靠前的位置：在同一环境、同一 harness 下，路由行为本身就足以翻转结论的符号。有一处方向性问题原文未处理：gimp / thunderbird / vlc / chrome 四个域 adoption 为 0%，而加 MCP 后 Thinking 侧四域全升、Instruct 侧四域全降，作者把这块从 per-domain 计数中剔除却仍留在 all-309 的 headline 内，因此符号中来自"system prompt 里多了一个 tools 块"这一扰动的份额未被分离（本综述据 Table 2 的读法，原文未给剔除后的 all 行）。

第二个量是 **adoption 与 competence 的解耦**，对路由研究的影响更大。309 个任务里 230 个 tool-reachable，而受益的 Thinking 侧只在 55 个任务上调用过工具（任务级 17.8%、reachable 口径 23.9%，步级 TIR 仅 2.8%）；最极端的 VLC 暴露 12 个原生工具、16/17 任务可达，两个模型一次都没调过。作者随后用三组互相独立的干预去抬这个数——multi-turn GRPO 的 outcome-independent tool bonus（须放在 group normalization 之后才不被稀释，λ=0.1）、positive-advantage cloning、推理期注入工具文档——**三者都能把 adoption 抬高一个数量级**（spreadsheet 子集 0.03→0.33，且迁移到 greedy decoding 的 0.02→0.29），**三者都不改变精度**：48 个 held-out 任务上零次持续的 fail→pass 翻转。诊断是调用的 API 执行成功率有 98–100%，而参数密集型工具的语义成功率为零（regex find-and-replace 0/23、格式转换 0/16），server 对零效果调用照样返回 `success:true`。这对 [[Papers/2608-QwenCUA]] 那条"何时切到 CLI 是随能力变化的可学习决策"构成**限定而非推翻**：路由决策确实可被廉价地 steer，但在该设定下 steer 到位也不带来收益，瓶颈落在 tool-call 的语义正确性而非路由本身。两文的动作通道不同（Bash vs MCP 工具），所以这是把"路由缺口"拆成 decision 与 competence 两层，而不是对同一个量的相反测量。证据边界：单 benchmark、单 backbone 家族、单一尺度（8B），机制归因经作者明确标注为 association 而非 mechanism（两个 checkpoint 的差异不止 reasoning trace 一项），且无代码释出，harness 与 74 任务 gradient band 清单均不可复现；尚未见独立验证。

这一路由问题与 §4.5 讨论的混合观察融合问题结构对称：前者要决定该用哪个通道执行，后者要决定该信任哪个证据来源，两者都需要一个显式的仲裁策略，简单地把所有通道/证据都暴露给模型并不自动带来更好结果。[[Papers/2606-WeaveBench]] 的失败分析给出了这一对称性的反例——当模型可以自由选择通道时，35.2% 的失败属于 reward hacking（包括伪造渲染、CLI 绕过 GUI 检查等），说明自由路由有时会被模型用来选择最容易伪造证据的通道，而非功能上正确的通道；这是路由侧的失败模式，与 [[Papers/2607-GUIStateBelief]] 在观察侧发现的 stale-structure-following 是同一类"多通道仲裁缺位"问题的两个实例。

两种表面调用同一批软件动作时，差距可以很小，这和"去掉一个通道就会崩"测的不是同一件事。[[Papers/2611-CUAEmbodiedGeneralists]] 用同一个 CUA 操作四类被包成软件的导航或分割任务；四个验证设置上，GUI 与文本 API 按各自指标的差距绝对值都不超过 4.0。上文的通道消融里，GUI 与 CLI 覆盖的是不同操作。这里两种接口调用的是同一批底层软件动作。另有一个独立的双臂仿真不进入该比较：同一 1,000 条演示、1,000 个未见装礼盒实例上，文本动作的 Qwen3.5-9B 完成 56%，π0.5 为 59%，模型和训练都换过。原文一致性已核查，尚未见独立验证。

![[cua-survey-fig3-hybrid-evidence.png]]

*Hybrid 路由证据汇总：上条为三种路由范式；四个 panel 为本节引用的通道消融原始数字（各 panel y 轴量程独立），收敛于"GUI 与 CLI/API 互补而非替代"；WeaveBench 的 reward hacking 比例提示自由路由的风险面。*

相邻的具身软件适配也可以经 GUI 或文本 API 使用同类底层动作。[[Papers/2611-CUAEmbodiedGeneralists]] 把导航和分割任务包裹在软件界面中比较两种交互路径；另设文本动作的双臂仿真实验。前者有直接界面使用证据，后者是另外训练的策略，不证明同一 GUI agent 能直接操作真实机器人。

### 4.9 Open Problems

**任务分类缺乏共享 schema。** §4.1 的能力层级、平台、结构形状三条轴目前分散在不同 benchmark 的自定义标签里（informational/transactional、single/cross-app、GUI-only/Agent-User-Interaction/MCP 等），没有一张能同时标注这三条轴、供跨 benchmark 对照任务难度的报告卡。缺少这张卡，"benchmark A 比 benchmark B 更难"这类判断就无法被系统核验。

**MCP 作为 GUI/computer-use 专属动作通道的研究仍然稀薄，tool-selection 一侧刚有第一份受控证据。** [[Papers/2608-ScreenshotsOrTools]] 填上了其中的 tool-selection policy 一项：同 harness、同 tool set、只切换 backbone checkpoint 的对照显示注入效应的符号可以反转，且 adoption 能被三条独立机制廉价抬高一个数量级而精度不动（详见 §4.8）。仍然空缺的是权限边界与 MCP-specific reward hacking——本综述覆盖的文献中没有针对 GUI agent 场景的受控研究，[[Papers/2512-MobileWorld]] 的 MCP 子类样本仅 40 个任务、统计噪声较大，[[Papers/2604-ClaudeCode]] 只提供生产级 harness 的分层代价结构。ScreenshotsOrTools 自身的覆盖也限于单 benchmark 与单一 8B backbone 家族且无代码释出，因此这一项是被填上一个数据点，不是被解决。

**三种路由范式尚无同环境对照。** [[Papers/2508-ComputerRL]]（RL 联合 policy）、[[Papers/2508-CoAct1]]（LLM 编排）与 [[Papers/2604-ClawGUI]]（规则式 fallback）来自三个不同 backbone、三个不同 benchmark，无法判断固定 backbone 与环境下哪种路由范式更优、或路由本身贡献了多少收益（相对于单纯拥有更多通道）。

**注入式事件与物理接触尚未分开测。** §4.6 的坐标、element ID 和 semantic action 都把点击写成系统事件。[[Papers/2312-RoboTest]] 用外部相机和真实触屏做 App 探索，不报告语言指令下的任务完成率。[[Papers/2512-SeeControl]] 在屏幕镜像下用单点臂做手机任务，跨 App 只有 2/15。仿真机械臂去完成同一批 OSWorld 目标时，五个模型的完成数从原生键鼠的 185/200 降到单臂 49/200、双臂 47/200（[[Papers/2611-ROSWORLD]]，§8.5）。这些设置同时改了观察或执行器。本综述已核笔记中，还没有同任务、同观察、只换"注入事件还是物理接触"的对照。

**Agent-facing runtime 仍是 desktop 局部证据，未覆盖全平台栈。** [[Papers/2604-Crab]] 的 agent-facing rollback 仅覆盖 shell/FS/process，[[Papers/2607-Tactile]] 的 semantic action object 仅验证于 desktop；browser/mobile/desktop 全栈的 `observe–ground–act–verify–checkpoint–rollback` contract 尚未在同一 frozen policy 下与 screenshot-only baseline 做因果对比。

## 5. Data for Computer-Use Agents

CUA 数据的核心张力在于，规模化供给可以扩大覆盖，却不能单独保证高保真、可验证的监督：自动化探索扩大覆盖，人工标注提高密度，模型合成则受生成器与 verifier 的上限约束。监督层级从 GUI understanding、grounding 和 atomic action 逐步推进到 trajectory、planning/reasoning trace，再延伸到 failure、preference、safety 与 personalized user data；前层能力是后层有效监督的基础，却不能由单层高分直接外推端到端可靠性。Human、synthetic 与 agent-generated 不是互斥路线，而是贯穿各层并逐渐走向混合供给。数据的组合与配比（§5.10）以及质量、隐私与污染审计（§5.11）把关注点从采集什么转向如何治理已采集的语料。数据规模本身不足以定义质量；coverage、feasibility、validator validity、recovery、benchmark overlap 与 cross-domain transfer 应当共同进入数据质量判断（§5.12）。

数据监督沿能力层级逐步扩展，Human、Synthetic 与 Agent 生成三种来源横切全部层级。

![[cua-survey-sec5-data.png]]

*数据分层：监督粒度从 GUI 理解到规划推理 traces 逐级细化，失败/偏好/安全与个性化为分支层；来源轴（Human/Synthetic/Agent-generated）与粒度轴正交。*

### 5.1 GUI Understanding Data

GUI understanding data 是监督颗粒度最粗的一层：它不直接监督坐标或动作，只要求模型"看懂"界面构成——元素类型、布局、功能描述、跨帧状态转移——为下游 grounding 与 trajectory 学习提供语义基座。这一层最早以图文对/VQA 形式规模化，但最新证据显示 understanding 层的高分并不自动传导为端到端能力，理解与行动之间存在明确断层。

| 数据集/模块 | 规模 | 覆盖内容 | 证据与边界 |
|:--|:--|:--|:--|
| GUICourse（GUIEnv/GUIAct/GUIChat）[[Papers/2400-GuicourseFromGeneralVision]] | 规模数字未能核实 | 三段式课程：OCR+定位（GUIEnv）、导航指令（GUIAct）、多轮对话（GUIChat），面向把通用 VLM 升级为 GUI agent | 具体准确率数字未经核实，不采信；仅课程结构（OCR/定位→导航→对话）可信 |
| ScaleCUA-Understanding [[Papers/2509-ScaleCUA]] | 471K | 元素级外观/OCR/布局/意图标注 + 截图级 Interface Captioning + Screen Transition Captioning，跨 6 平台 | 32B 模型 MMBench-GUI L1-Hard 达 94.4，超过 GPT-4o（53.5）；但同一模型端到端 OSWorld 仅 17.7%——understanding SOTA 不等于 acting 能力 |
| GUI-World [[Papers/2400-GuiWorldVideoBenchmark]] | 精确视频/片段数未能核实 | 面向动态 GUI 视频理解：时序操作、跨窗口切换、弹窗，并基于此微调出 GUI-Vid | 作者报告 image-LLM 与 video-LLM 在动态 GUI 场景普遍表现弱，GUI-Vid 微调后有提升但仍与可靠 GUI agent 有明显差距——这是论文自己承认的负结果，而非 cherry-pick |

ScaleCUA 把三层监督（understanding/grounding/trajectory）放进同一个数据管线对比，其"understanding 分数高但 OSWorld 低"的结果本身就是一个方法论信号：静态截图理解和多步动作执行是两种不同难度的能力，不能用同一份 understanding 数据的 scale 去外推 agent 的实际可靠性。GUI-World 进一步指出理解层还有一个尚未被规模化的维度——时间/视频维度，当前数据供给几乎全部停留在单帧截图，跨帧状态跟踪缺乏对应体量的监督。

### 5.2 GUI Grounding Data

Grounding data 把"看懂"收窄为"精确定位"：给定 instruction 和 screenshot，输出目标元素坐标。这条数据线最早被规模化，也最先形成"数据量→性能"的清晰曲线；但近期证据表明规模不是唯一杠杆——标注密度与采集来源（自动化 pipeline vs 人工标注）同样决定上限。

| 数据集 | 规模 | 采集方式 | 证据与边界 |
|:--|:--|:--|:--|
| OS-Atlas [[Papers/2410-OSAtlas]] | 13M elements / 2.3M screenshots，跨 Win/macOS/Linux/Android/Web | Web 用 FineWeb URL 整页截图切片；desktop/mobile 用 AndroidEnv/OSWorld + A11y tree（pyatspi/pywinauto/ApplicationServices）DFS/random walk 自动遍历 | ScreenSpot 7B 平均 82.47（standard）/85.14（GPT-4o planner），显著超 SeeClick/UGround-7B；但纯 web 预训练难以 transfer 到 desktop grounding，desktop 数据有独立价值 |
| GroundCUA [[Papers/2511-GroundCUA]] | 87 apps、56K screenshots、3.56M elements，人工标注 | 真人录制 desktop 任务 → 提取 keyframe → 标注每个可见元素 bbox+文本标签+类别（50% 元素）→ MLLM 合成 Direct/Functional/Spatial 三类指令 | GroundNext-7B 在 5 个 grounding benchmark 平均 70.5（vs JEDI-7B 56.1）；700K 高质量样本击败 9M+ 自动化样本，是"数据质量>规模"针对 scale-only 路线的直接反例 |
| ScaleCUA-Grounding [[Papers/2509-ScaleCUA]] | 17.1M（point/bbox/action 三种监督格式，LLM 增广） | agent-environment 自动探索 + agent-human 混合双环 pipeline，跨 6 平台 | ScreenSpot-Pro 59.2、OSWorld-G 60.6 开源 SOTA；但同一模型端到端 OSWorld 仅 17.7% |
| AGUVIS grounding+planning 语料 [[Papers/2400-AguvisUnifiedPureVision]] | 规模数字未经核实 | 纯视觉多模态 grounding+推理标注，两阶段课程（先 grounding 再 planning/reasoning） | 具体准确率数字未经核实，不采信；仅两阶段课程设计（grounding 先于 reasoning）可信 |

GroundCUA 与 OS-Atlas/ScaleCUA 之间的对比构成了这一层最有信息量的张力：自动化 pipeline（A11y 遍历、agent 探索）能便宜地把元素数量堆到千万级，但平均每张截图的标注密度低；GroundCUA 用真人标注把密度做到平均每图约 64 个元素（据 GroundCUA 报告：64.1 vs OS-Atlas 7.8、UGround 11.6，约 8× / 5.5×），覆盖到自动化流程常漏掉的 icon/toolbar/control，最终以 13 倍小的数据量反超。这说明 desktop grounding 的真正瓶颈不是截图数量，而是密集小元素的标注覆盖，这一结论目前只在 GroundCUA 单篇工作中被验证，尚未被独立复现。

近期补充：[[Papers/2505-Jedi]] 用 user interface decomposition and synthesis 把 computer-use grounding 数据规模化，是继 GroundCUA 之后 grounding 数据一侧的又一条合成路线（尚未见独立验证）。

### 5.3 Atomic Action Data

Atomic action data 监督单步、至多短程的 observation→action 映射，不要求跨 app、跨 session 的状态维护。这一层最早确立的 canon 是 AITW 与 AndroidControl（现有综述已将其列为离线 step-wise 评测三件套之二），随后 AMEX 提高了单 app 内的标注密度，GUI-Odyssey 把范围从单 app 扩展到跨 app。

| 数据集 | 规模 | 层级 | 证据与边界 |
|:--|:--|:--|:--|
| AITW / AndroidControl（canon） | — | single-app 单步/短程动作 | 已确立为社区 canon 训练/评测数据，但本文未独立核阅其原始论文，精确规模数字未经核实 |
| AMEX [[Papers/2400-AmexAndroidMultiAnnotation]] | 104K+ 高分辨率截图 | 三层标注：GUI 交互元素定位 + 屏幕/元素功能描述 + 复杂指令-GUI 操作链 | 在 SPHINX agent 上验证有效；针对性解决 AITW/AndroidControl 类数据集"标注不准确、任务多样性不足"的问题 |
| GUI-Odyssey [[Papers/2400-GuiodysseyComprehensiveDatasetCross]] | 8,334 episodes、平均 15.3 步、6 设备、212 apps、1,357 种 app 组合 | cross-app 导航，每步带 semantic reasoning 标注 | 相比 AITW/AndroidControl 的 single-app 限制，首次系统覆盖跨应用上下文迁移；配套 OdysseyAgent 的 history resampler 对 in-domain 与 out-of-domain 跨 app 任务均有提升 |

AMEX 与 GUI-Odyssey 的分工体现了 atomic action 层的演化方向：前者在单 app 内把标注密度做深，后者把动作序列的边界从单 app 推到跨 app 组合，两者共同暴露的问题是——原子动作数据的"原子性"本身是相对的，跨 app 切换点才是长程任务失败最常见的断裂处，而这恰恰是本层数据历史上覆盖最弱的部分。

AndroidControl 的原始工作 [[Papers/2406-DataScaleUIControl]] 系统研究了数据规模对 UI control agent 的影响（域内外泛化随数据量的不同曲线），是本节 atomic-action 数据的规模化锚点（尚未见独立验证）。

### 5.4 Interaction Trajectory Data

多步交互轨迹数据经历了从 human demonstration 到规模化自动生成的演化：tutorial replay 与 interaction-first exploration 最先降低采集成本；reverse task synthesis 把"先定任务再采集"反过来，从环境里 actually executable 的 transition 反推任务，从根源上避免"想象的任务在 UI 里不可达"；task/state/verifier co-generation 进一步解决可执行性问题；最新路线开始把昂贵的 state-space exploration 与廉价的 trajectory composition 分开，并依据当前 policy 动态供给任务。数据单位也随之从单条轨迹扩展为可复用的 transition graph 与 task factory：高价值训练单元至少要包含 task、initial state、observation、action、transition evidence 与 validator，缺其中任一项都很难支持 counterfactual learning、可靠 reward 或失败恢复。

| 生成层级 | 机制 | 代表工作 | 证据与边界 |
|:--|:--|:--|:--|
| Tutorial replay | 从教程或演示重放得到轨迹 | [[Papers/2412-AgentTrek]]、[[Papers/2500-TonguiInternetScaleTrajectories]] | 成本低，受教程覆盖和 replay 成功率限制 |
| Interaction-first exploration | 先探索，再 hindsight 标注任务 | [[Papers/2410-NNetNav]] | 消除不可行任务；沙盒到 live 仅 9.5% |
| Reverse task synthesis | 先乱点收集 `<s_pre, a, s_post>` transition，再反推 low/high-level 指令 | [[Papers/2412-OSGenesis]] | AndroidWorld 上 Qwen2-VL-7B 从 task-driven 9.82% 升到 17.41%，WebArena overall 从 7.05% 升到 10.79%，与 human 数据 SR retention >80%；但 exploration、reverse synthesis、执行、reward modeling 四环节均依赖 GPT-4o，开源 VLM 尚接不上这条 pipeline |
| Live task proposal | proposer–agent–judge 在真实网站采集 | [[Papers/2502-InSTA]] | 150K sites、2.2M trajectories、\$521；judge 82.6%，任务偏只读 |
| Structured exploration | 网站/界面建图，从中间态采样 | [[Papers/2506-GoBrowse]] | reset 频率直接影响 coverage，环境能力进入数据质量 |
| Trajectory-graph branching mining | 把已沉淀的线性轨迹按重复 state 合并成 state-action graph，出度大于 1 的节点即分支决策点 | [[Papers/2609-DiscriminativeWM]] | 零额外环境交互（从 Go-Browse 的 2,839 条轨迹挖出 7,730 个决策点 / 30,920 个 pairwise 例子）；只覆盖轨迹里恰好执行过的动作，不穷举动作空间，也不做难负例挖掘 |
| Accessibility-driven crawling | 用 a11y 接口系统探索桌面应用，组织成层次化状态图（MacApp Tree） | [[Papers/2500-GuirillaScalableFrameworkAutomated]] | 量化了平台代表性缺口：macOS 界面在既有 grounding 语料 OS-Atlas 中仅占 0.06% 样本，在自动采集 desktop UI 整体中约占 2.45%；自身采集规模（应用数/状态数/转移数）未披露 |
| Stochastic exploration + intent-aware reasoning | 随机探索模拟试错，再任务导向补全并回顾性标注 | [[Papers/2500-GuiRewalkMassiveData]] | 作者声称提升交互流覆盖率与用户意图真实性，但论文未给出可核实的规模数字 |
| Transition-graph composition | 先构建 screen/element transition graph，再组合多 subgoal path | [[Papers/2607-SEE]] | 47K steps、平均 14.8 步；可解释并抑制 spurious cycles/redundant oscillations，但 composition 不等于真实失败/恢复 |
| Task/state/verifier co-generation | 同时生成可执行任务、状态与 validator | [[Papers/2601-EvoCUA]]、[[Papers/2603-AgentSynth]] | hard-task generation 由 11% 提到 52%；validator 质量是上限 |
| Policy-frontier task factory | 生成 executable judge，并按当前成功率动态供给任务 | [[Papers/2607-SCALECUA]] | 24K+ candidates、近 3K RL tasks；抽样审计 human-valid 仅 58.3–82.0% |
| Data-environment co-scaling | mock app、sandbox 与 real device 联合供给 | [[Papers/2607-HyMobileAgent]] | 2,000+ 实例、34,242 mock tasks；组件捆绑且真机 benchmark 私有 |
| Human demonstration infrastructure | 跨 OS 非侵入式采集工具 + 反思式 CoT 标注 | [[Papers/2508-OpenCUA]] | AgentNet 22.6K desktop trajectories；放宽"全对轨迹"要求，把标注错误留作 reflection 训练信号 |
| Simulator experience | world model/experience model 合成 transition 与 reward | [[Papers/2507-WebSynthesis]]、[[Papers/2511-DreamGym]] | 可控且便宜；fidelity、reward hacking 与 sim-to-real 需单独审计 |
| Image-editing world model synthesis | 把 GUI 状态转移改写为由结构化 delta-text 条件化的图像编辑，合成单帧外观增强与多步想象轨迹 | [[Papers/2610-InfiniteDreamer]] | 纯合成 SFT 使 AndroidWorld Pass@1 +4.45（8B）~+9.20（4B）；同条件下纯合成 39.37 低于纯真实 42.67，10 步 rollout 累计存活率 9.3%，9B 每张图约 57 s |

[[Papers/2607-SEE]] 把 exploration 得到的 transition graph 当成可复用资产，再从图上组合长路径；Qwen3-VL-4B 在 disjoint-app SEE-Test 上的 step success 从 62.61% 提到 77.29%，说明 graph-composed supervision 能提升跨 app 的 step-level generalization，但这一结论目前只来自该工作自身的探索实验，且跨到 AndroidControl 时部分 grounding 会下降，尚不能推广为共识。更重要的是，数据质量不是静态属性，而是相对于当前 policy、environment version 与 verifier coverage 的关系；[[Papers/2607-SCALECUA]] 的 frontier sampling 与 [[Papers/2607-EvoCUA15]] 的 policy-relative data 都指向这一点——同一批轨迹对弱 policy 是有效监督，对强 policy 可能已是冗余甚至噪声。

Simulator 一行目前在 GUI 上有两个独立的像素级实例，它们的结果方向一致。[[Papers/2610-InfiniteDreamer]] 在 AndroidControl 上对 FLUX.2-Klein 做 LoRA 微调，先由 VLM 把真实转移抽成 delta-text（新增或消失了哪些元素、下一步可做什么），再以它为条件编辑出下一屏。只用合成数据 SFT 的 Qwen3-VL 在 AndroidWorld 上比 zero-shot 基座高 +4.45（8B）到 +9.20（4B）Pass@1，MobileWorld 8B 由 8.77 升到 15.20。但这组主表的对照是 zero-shot 基座，增益中混有动作空间与 prompt 格式的适配；更有信息量的是同一 4B 的数据源消融——纯合成 39.37、纯真实（OpenMobile）42.67、真实加单帧外观增强 47.41、真实加多步想象 44.83、三者全用 48.28。最便宜的外观增强贡献（+4.74）大于"想象"的多步轨迹（+2.16）；而 world model 本身由 AndroidControl 真实数据训练，"直接用 AndroidControl 真实轨迹做 SFT"这一对照未给出。生成器对 GUI 因果的理解几乎全部来自 delta-text：去掉它、只给 trigger action，单步质量分从 68.13 跌到 21.56，因此这里的 world model 更接近条件渲染器。长程合成的可用性同样受限：1,599 条想象轨迹中单步通过率稳定在 78–85%，累计存活率却从第 1 步的 84.6% 降到第 10 步的 9.3%。合成质量与 delta-text 由同一个 GLM-4.7v 产出和评分，且全部结果为单次训练。

与 [[Papers/2608-AppDeltaWorld]]（§4.3）并读，两条独立的 GUI world model 路线在两点上收敛：合成数据单独训练不足以替代真实数据（AppDeltaWorld 低于基座，Infinite-Dreamer 高于 zero-shot 基座但低于纯真实数据），须与真实数据混合；合成经验的收益落在决策层而非坐标 grounding。AppDeltaWorld 的增益集中在动作类型与停止时机，Infinite-Dreamer 在离线 AC-Curated 上则出现 grounding 回退（4B Hard 的 Box Acc 77.00→64.70、Step SR 57.10→44.20），而按难度分层时混合数据在 Hard 任务上也低于纯真实（10.5 对 13.2，仅 19 个任务）。两者的 backbone、渲染方式与评测均不同，这一收敛是跨论文的方向一致，而非同轴对照。

### 5.5 Planning and Reasoning Traces

这一层监督的不是坐标或动作本身，而是动作之前的显式推理——任务分解、里程碑识别、错误反思。它比 atomic action/trajectory 数据出现得更晚，因为其前提是模型已经具备可靠的 grounding 与执行能力，推理监督才有意义；目前最完整的公开方案来自 [[Papers/2508-OpenCUA]] 的三层 CoT 体系。

OpenCUA 把推理标注分成 L1（reasoning）、L2（planning+reflection）、L3（observation）三层，并用 reflector/generator/summarizer 的合成 pipeline 生成反思式思维链。其核心发现是：仅在 state-action pair 上做 SFT 几乎不 scale（OSWorld 4.4%），但加入 reflector 合成的 reflection thought 后才解锁数据 scaling 收益（提升至 18.5%+）——这意味着错误标注不是训练噪声，只要能被识别，就能教会模型 error recovery。论文还报告 L2 优于 L1/L3，这与更早的 Aguvis 系列"L1 最优"的结论相反，作者将差异归因于自己的 L2 包含更多 planning+reflection 内容，而 L3（observation）反而引入了与任务无关的视觉干扰；这是单篇工作的反直觉发现，尚待独立复现。

另有两个更早期、抽象层级的推理数据合成尝试：[[Papers/2501-InfiGUIAgent- A Multimodal Generalist GUI Agent with Native Reasoning and Reflection]] 采用两阶段 SFT，第一阶段做 GUI understanding/grounding，第二阶段用合成数据训练 hierarchical reasoning 与 expectation-reflection 能力；[[Papers/2500-UI-TARS- Pioneering Automated GUI Interaction with Native Agents]] 提出 System-2 Reasoning（任务分解、反思思维、里程碑识别等多种推理模式）并配合"数百台虚拟机上自动采集-过滤-反思精炼"的迭代训练。对这两篇工作的考察目前仅基于 abstract，具体标注规模与 CoT 质量均未核实，只能作为方法方向的佐证，不作为数字依据。

邻域方法证据（非 GUI-core）：[[Papers/2505-AgentX]] 面向 vision-centric agentic 任务评测深层多模态推理，其 reasoning-trace 质量评测思路可迁移到 GUI CoT faithfulness 审计，但对象不是 computer-use loop（尚未见独立验证）。

### 5.6 Failure and Recovery Data

失败轨迹曾被视为噪声直接丢弃，这一层数据供给的核心转变是把失败重新定位为暴露 grounding、planning、工具使用、恢复缺陷的结构化证据。目前的做法分两类：一类是把失败轨迹转成可复用的训练信号（reward 建模、SFT 数据），另一类是把失败诊断转成 inference-time 的运行时修复，不需要重新训练。

[[Papers/2606-LearningFromFailure]] 是后一类的代表：不丢弃 OSWorld 上的失败轨迹，而是让 Claude 4.5 Sonnet 作为 meta-controller 诊断失败模式，归纳出四类可执行修复策略——grounding 错误配 visual search（裁剪目标周围 400×400 patch 放大标红圈）、能力缺口配 terminal execution、知识缺陷配外部 knowledge support、重复循环配 repetition warning。基于 OpenCUA-72B，该 loop 把 OSWorld 100-step 成功率从 42.3% 提升到 48.9%，无需额外训练；作者报告超过 97% 的 LLM 生成修复建议无需人工修改即可接受，人工修改平均少于 3% 的行数——这是单篇工作的结果，且诊断质量高度依赖所用 meta-controller（论文比较了 Claude/GPT-5.2/Gemini/Qwen3-VL，认为 Claude 最稳定）。

前一类的代表是 [[Papers/2500-UiGenieSelfImproving]]：其 UI-Genie-RM-517k reward 数据集不只收集正例，还系统性构造难负例——规则验证提供初始监督、controlled trajectory corruption 人为篡改单步或多步动作制造"接近正确但实际错误"的轨迹、hard negative mining 从模型易混淆样本中挑选困难案例；配套的 UI-Genie-Agent-16k 轨迹数据则用于 agent/reward model 联合迭代自增强。同样把失败纳入训练闭环的还有 [[Papers/2508-OpenCUA]]（放宽"全对轨迹"要求，保留标注错误作 reflection 信号）以及 [[Papers/2603-CAPTCHA Solving for Native GUI Agents- Automated Reasoning-Action Data Generation and Self-Correctiv]]（用失败的 CAPTCHA 交互轨迹构造 self-correction 数据，作者报告 CAPTCHA 求解成功率从约 30% 提升到 80%，但该数字仅来自论文 abstract，全文证据未核实）。

上述失败数据工作的共同特征是：每篇工作都自建了自己的失败分类体系（four failure modes / hard negative / self-correction），彼此之间没有统一的 failure taxonomy 或可复用的标注 schema，系统性、跨方法可比的失败语料仍然稀缺。

### 5.7 Preference and Safety Data

Preference data 把"哪条轨迹更好"变成可学习的相对信号，主要服务于 DPO/reward model 训练；safety-oriented preference data 则进一步把"什么该做/不该做"的人类判断固化为对齐信号。这条数据线比失败恢复数据更早成熟，因为偏好对不要求精确定位错误发生的具体步骤，只需要相对排序。

[[Papers/2408-AgentQ]] 是较早的完整闭环：用 guided MCTS 在网页上探索，同一 LLM 对候选动作做 AI 过程监督排序得到 Q 值，再用 |Q(h,a^w)−Q(h,a^l)|≥θ 的节点构造 step-level 偏好对，做 off-policy DPO。这套方法把失败轨迹也变成了监督来源（RFT 只能扔掉失败）：WebShop 上从 xLAM 零样本 28.6% 经 RFT 31.3%、outcome-only DPO 40.6% 提升到 Agent Q 50.5%（≈人类均值 50.0%）；真实网站 OpenTable 上从零样本 18.6% 一天训到 81.7%（+MCTS 达 95.4%），GPT-4o 零样本仅 62.6%。[[Papers/2500-UiGenieSelfImproving]] 的 UI-Genie-RM-517k（见 §5.6）同样属于这一层——其难负例构造方式本质是为 reward model 生产偏好对。

Safety 方向的代表是 [[Papers/2606-PrivacyAlign]]：其数据集包含 1,350 个 agentic 场景、来自 599 个独立标注者的 3,516 条详细标注，核心 insight 是 privacy violation 不只是被标注的，更是被人类判断所定义的——因此把人类标注同时用于 annotation-conditioned reward modeling/RL 训练和 annotation-conditioned LLM judge 评估，试图解决"规则匹配/敏感词过滤"这类 proxy 指标与真实人类判断脱节的问题。对该工作的考察目前仅基于 abstract，方法细节与训练结果尚未核实。

### 5.8 Personalized User Data

个性化数据要求 agent 在带有用户历史、偏好与账户状态的环境里工作，而不是在无个人上下文的干净沙盒里执行通用任务。这条数据线目前几乎全部以评测集形式出现，专门为训练构建的大规模个性化语料仍然稀少。

| 数据集/benchmark | 规模 | 个性化维度 | 证据与边界 |
|:--|:--|:--|:--|
| PSPA-Bench [[Papers/2603-PSPA-Bench- A Personalized Benchmark for Smartphone GUI Agent]] | 12,855 条个性化指令，覆盖 10 个日常场景、22 个 mobile app | 真实用户行为衍生的个性化指令 | 作者报告 11 个 SOTA GUI agent 在个性化设置下普遍表现差；该结论仅基于论文 abstract，聚合分数未核实 |
| PersonaVLM [[Papers/2603-PersonaVLM]] | 30k+ 交互、500 personas 合成训练集 + 2000+ case 评测集 | 长期 memory（core/semantic/episodic/procedural）+ Big Five 人格向量的 persona 建模 | Persona-MME 上比 baseline +22.4%、超 GPT-4o +5.2%（128k 设置）；是本节唯一同时发布大规模合成训练集的工作 |
| MyPCBench [[Papers/2606-MyPCBench]] | 17 个模拟 web app 的完整 Linux 桌面（预登录账号、历史数据）+ 184 个源自真实社区请求的任务 | 登录态、个人文件、跨 app 生活上下文 | 最强模型 Claude Opus 4.6 也仅 fully-solve 55.4%，失败集中在 long-horizon、multi-app 任务 |
| AgentCIBench [[Papers/2606-AgentCIBench]] | multi-app personal workspace 场景（contextual integrity 框架） | 信息流是否符合 sender/recipient/transmission principle 规范，而非"是否敏感" | 无 adversary 的正常使用中测得平均 contextual leakage 67.9%——任务完成本身就会过度披露个人状态 |
| PIRA-Bench [[Papers/2603-PIRABench]] | 100 条 mobile/desktop trajectories，平均约 32 张截图，每条搭配 3 个不同 socio-economic/preferences profile | 依赖 profile 的 proactive intent 推断 + 纯噪声负样本 | 最佳模型 final score 仅 28.05，远低于人类 90.35，主要差距来自 false positive（过度主动）而非 recall |
| AndroidInteraction [[Papers/2500-AgentInitiatedInteractionPhone]] | 规模数字未能核实 | 基于 AndroidControl 衍生，标注"何时该主动询问用户、问什么" | 标注人数、IAA、筛选阈值等实现细节未能核实，只能确认存在系统性标注流程 |

这六份材料共享一个结构：几乎都是评测集，PersonaVLM 是唯一明确发布大规模（30k+）可训练合成语料的工作。个性化数据与隐私数据高度纠缠——MyPCBench 需要真实登录态、AgentCIBench 直接把"过度披露"作为核心指标——这意味着构建更大规模个性化训练语料的同时，几乎必然放大隐私风险，两者目前没有被同一份数据集系统地联合处理。

近期工作：[[Papers/2601-PersonalAlign]] 用长期 user-centric records 做分层隐式意图对齐，把个性化从评测集推进到训练语料方向，直接对应本节此前的语料缺口（尚未见独立验证）。

### 5.9 Human, Synthetic, and Agent-Generated Data

把前几节的代表工作按数据来源重新归类，可以看到 CUA 数据供给中三种范式的分工正在从互相替代走向互补组合。人工示范提供最高保真度但成本随覆盖面线性甚至超线性增长；规则/agent 驱动的自动化探索把成本压到接近零，但受限于探索策略本身的偏差；模型驱动的 reverse synthesis 与 hybrid loop 试图在两者之间找平衡点。

| 数据来源范式 | 代表工作 | 成本/覆盖特征 | 关键发现 |
|:--|:--|:--|:--|
| 人工示范 | [[Papers/2511-GroundCUA]]、[[Papers/2508-OpenCUA]] | 标注密度最高，规模随人力线性增长 | GroundCUA 用 700K 人工标注击败 9M+ 自动化数据；OpenCUA 的 AgentNet Tool 是首个跨 OS 非侵入式自然采集工具 |
| 规则/accessibility 驱动的 agent 探索 | [[Papers/2410-OSAtlas]]、[[Papers/2500-GuirillaScalableFrameworkAutomated]]、[[Papers/2509-ScaleCUA]] | 规模可到千万级元素，但标注密度低、依赖平台 accessibility 支持质量 | ScaleCUA 发现 VLM-driven agent 探索因模型固有 bias 导致轨迹多样性不足，改用 rule-driven random-walk 后覆盖面显著更广 |
| Reverse task synthesis（模型驱动） | [[Papers/2412-OSGenesis]] | 成本低于 live 人工采集，多样性高于 task-driven 合成 | 与 human 数据 SR retention >80%，但该 gap 是否在更大 scale 依然成立未被验证；pipeline 核心引擎仍是 GPT-4o，尚不能纯开源复现 |
| 混合闭环（human + rule + model） | [[Papers/2509-ScaleCUA]]、[[Papers/2607-HyMobileAgent]] | 用人工补采 goal-directed 轨迹弥补自动化探索的目标缺失 | ScaleCUA 明确报告"完全依赖 VLM agent 探索多样性不足"是促使其转向混合方案的直接原因 |

三种范式的分工并非静态：GroundCUA 的"质量>规模"结论目前只在 desktop grounding 单一任务上成立，尚不清楚是否推广到 trajectory 层；OS-Genesis 的 synthetic-human gap 收窄证据来自 1K 量级的特定 backbone 实验。跨方法在同一 benchmark 上直接对比数据效率曲线的研究目前不存在，这是本节最大的空白。现有最接近的是单点等量对照：[[Papers/2610-SoftwareGym]] 在 3,715 条轨迹的同等规模下比较合成 app 数据与 OSWorld 同源数据，Qwen3.5-9B 的 OSWorld Pass@3 为 56.97 对 61.48，但只有一个数据规模和一次训练，不构成效率曲线（设置见 §4.4）。在 trajectory 与标注之外，人类既有多模态资源（tutorial video、代码仓库、文章）构成第四类供给：Resource2Skill 将其蒸馏为可执行 skill 资产而非训练语料，其中 video 是单一最有价值来源（去除后平均下降 9.5 个百分点）；Resource2Skill 的验证限于 programmatic 接口的软件创作任务（详见 §7.11）[[Papers/2606-Resource2Skill]]。

### 5.10 Data Processing and Mixture

数据处理与配比决定的是同一批语料在训练中被如何组合、稀释、去重，而不是采集了什么。这条线索在 CUA 语境下刚开始被显式讨论，此前的处理决策大多埋在训练细节里而非作为独立研究问题。

[[Papers/2509-ScaleCUA]] 报告了一个具体的配比选择：通用多模态数据在训练中的占比随模型尺寸递增（3B 25%、7B 50%、32B 75%），理由是大模型记忆容量更大，能容纳更多通用知识而不严重稀释 GUI 专有能力；这是单点工程决策，论文未给出配比消融实验。跳出 GUI 语境，通用 VLM 数据 curation 的系统性证据来自 [[Papers/2606-DataCompVLM]]：汇集 160 个公开数据集、6T token 的数据池，在 1B-8B 四档规模上系统比较 filtering 与 mixing 策略，核心结论是 mixing 而非 filtering 才是主要杠杆——产出的 DCVLM-Baseline 在 33 任务 Core 套件上达 63.6%，超 FineVision +5.4pp。这一发现并非 GUI 专用，但直接呼应 ScaleCUA 式的"通用数据比例"决策：如果 mixing 比 filtering 更重要，那么 CUA 训练中通用多模态数据与 GUI 专有数据的配比本身就应该是一个被系统消融的变量，而不是凭经验设定的固定比例。

处理流程的另一维度是迭代式在线精炼：[[Papers/2500-UI-TARS- Pioneering Automated GUI Interaction with Native Agents]] 报告其数据瓶颈应对方式是"在数百台虚拟机上自动收集、过滤、并反思性精炼新的交互轨迹"，通过迭代训练让模型持续从自己的错误里学习；这一描述目前仅来自论文 abstract，具体过滤规则和精炼算法未见展开。[[Papers/2607-SCALECUA]] 则在训练数据侧做了 exact instruction、JSON 与 near-duplicate 审计，直接把去重作为降低 benchmark contamination 风险的处理步骤（详见 §5.11）。

配比与去重都作用在语料或轨迹层，[[Papers/2605-Weasel]] 把处理单位下沉到轨迹内部的单步，并把"哪些 step 进 SFT"写成一个可解的固定预算子集选择问题：unary 项用 BERTScore 度量该步状态与任务目标的语义相关度，pairwise 项取状态距离与 reasoning+action 拼接串距离的较大值来度量冗余，两项加权后贪心求解，主实验每条轨迹只留 3 步。在 AgentTrek 与 NNetNav 两个离线轨迹语料上，选出的 10K 步在三个 backbone 上都不劣于 52K–80K 的全量 SFT，训练时间压掉一个量级：Qwen2.5-7B 的 WebArena-Lite 14.5 对全量 10.9、未训练 base 5.5，加速 11.3×；Qwen3-8B 21.2 对 17.7、base 16.4，加速 10.7×（自建 self-hosted 环境上的零样本迁移评测，WebArena-Lite 由 GPT-4.1-mini 判定、WebArena 由 GPT-4-1106-preview 判定）。目标函数的消融比主结果更有信息量：只用 unary 项 10.9、只用 diversity 项 7.9、两者合用 14.5，说明相关性与覆盖度是互补而非替代的信号；而 diversity 的价值几乎全部来自动作侧——reasoning-only 13.9 对 state-only 9.7——即 web 轨迹里的冗余更多表现为重复的动作模式而非重复的页面外观，这与 [[Papers/2601-EvoCUA]] 按"重复且无进展"删步时同样偏动作侧的判据同向。

这条路线有两处边界。第一，该目标优化的是目标相关性与非冗余，不判断某一步是否正确：一个错误但语义贴近目标、且与已选步骤不重复的动作会被选中而非被过滤；其前提是专家轨迹整体可信（AgentTrek 由教程合成、NNetNav 有回溯标注），越出这个前提它不提供 step-level credit assignment。第二，增益的解释力受两处结果限制——在最强的 Qwen3-8B 上，全量 SFT 本身就把 MiniWob 从未训练时的 61.1 拉到 59.4、WorkArena L1 从 35.2 拉到 33.3，Weasel 相对未训练 base 的净增益只有 +0.8 / +3.6，其主要成就是让离线 SFT 不再有害；同一 backbone 上 Pruning+LLM-Judge 拿到 WebArena-Lite 19.4、Weasel 21.2，而去掉 reasoning synthesis 组件后的 Weasel 只有 17.0，因此"选择目标本身优于 LLM-judge 选择"在该 backbone 上并不成立。

### 5.11 Data Quality, Privacy, and Contamination

数据质量问题在 CUA 语境下呈现三种彼此独立的形态：benchmark contamination（训练/测试环境或任务重叠导致分数虚高）、恶意数据投毒（训练语料本身被植入后门）、以及隐私标注体系的缺口（模型知道有隐私风险但无法精确定位）。三者的应对手段完全不同，不能用同一套"数据清洗"处理。

Contamination 方面，[[Papers/2606-CUAGym]] 指出一个具体风险：其 16 个 desktop apps 来自 OSWorld environment pool，并在 OSWorld-Verified 上评测，尽管任务不同，环境熟悉度仍可能贡献部分分数提升，作者认为更干净的证据来自增幅较小的 WebArena transfer。[[Papers/2607-SCALECUA]] 采取的对策是训练数据侧的 exact instruction、JSON 与 near-duplicate 审计，用以降低训练语料与评测任务直接重叠的可能性；但这类审计目前只在个别工作中出现，尚未成为行业标配，也没有面向 GUI trajectory 语料的公开污染检测工具。

数据投毒是一个更少被讨论的风险面：[[Papers/2606-IAG]] 展示了针对 VLM-based visual grounding 的 input-aware backdoor 攻击——攻击者在下游模型常见的开放平台分发的预训练权重中注入少量 poisoned 样本，用 text-conditioned U-Net 根据攻击目标描述生成动态 trigger，使模型在触发条件下无视用户 query、转而定位攻击者指定目标，同时尽量维持 clean accuracy。这一威胁模型直接指向 CUA 数据供给链的一个薄弱环节：现有 grounding 数据集（如 §5.2 列出的开源语料）本身依赖公开权重与公开数据的组合，攻击面尚未被系统评估。

隐私标注体系方面，[[Papers/2601-GUIGuardBench]] 提供了本文覆盖的工作中最完整的标注 schema：241 条 Android/PC 真实 agent trajectories、4,080 张截图，每个 privacy element 标注 bounding box、三档风险等级、六类语义类别以及 task-necessity 标签。其核心发现——平均 binary privacy detection 在 Android/PC 达 89.0%/63.3%，但 strict full match 仅 8.8%/0.6%——说明"知道存在隐私风险"和"精确指出哪些信息不该披露"是两种不同难度的标注目标，现有数据体系在后者上几乎没有覆盖。[[Papers/2606-PrivacyAlign]]（见 §5.7）从另一个方向回应这一缺口：用人类标注本身（而非规则/关键词）作为隐私判断的 ground truth。

邻域方法（非 GUI 专用）：[[Papers/2411-MMDetect]] 系统分析多模态 LLM 训练数据污染，提出 text 与 image 双模态泄漏的联合检测，其审计方法可迁移到 GUI trajectory/screenshot 语料，但本身不在 GUI 域验证（尚未见独立验证）。

### 5.12 Open Problems

本章尚未解决的核心分歧是 **compositional long horizon** 与 **causal long horizon** 的区别。前者只需把可行的 transition edge 接成一条长路径（§5.4 中 transition-graph composition、policy-frontier task factory 等大多数自动化方案属于此类）；后者必须包含状态依赖、不可逆副作用、失败分支与恢复，并由独立 verifier 判断最终后果。在本文覆盖的数据工作中，尚无一份声称同时满足这两个条件，多数"长程"数据集的"长"指的是步数而非因果复杂度。

未来的数据报告应当同时给出 state/transition coverage、task feasibility、validator validity、recovery coverage、benchmark overlap 与 cross-domain transfer 六个维度，而不是只报轨迹数和平均步数：§5.4 的代表工作大多只报告其中一到两个维度（如 SEE 报 step success、EvoCUA 报 hard-task 比例），没有一份工作提供全部六项，使得跨工作的数据质量比较缺乏共同尺度。

分层级看，薄弱环节集中在三处。第一，§5.3 的 atomic action 层仍依赖 AITW/AndroidControl 这类本文未独立核阅其原始论文的数据集作为 canon，规模数字只能通过二手引用推断。第二，§5.6/§5.7 的失败与偏好数据几乎每篇工作各自定义 taxonomy，缺乏可复用、跨方法可比的标注 schema，"失败恢复"作为监督信号的价值被反复验证（OpenCUA、UI-Genie、Learning from Failure 独立得出相似结论），但从未被统一到同一套语料里。第三，§5.8 的个性化数据与 §5.11 的隐私标注在结构上互相拉扯——更真实的个人上下文（登录态、历史数据）天然放大隐私风险，但目前没有工作把"个性化收益"和"隐私成本"放进同一份数据集的联合评估里。

## 6. Models and Agent-System Paradigms

CUA 架构选择不是 native、modular 或 multi-agent 的静态排名，而是围绕 state ownership、latency、可诊断性、数据闭环与安全边界的联合优化。Native model 将部分系统边界迁入训练数据、context policy 与 action schema，modular system 将 planning、execution、grounding、memory、verification 与 tool routing 分配给可替换组件，hybrid architecture 则把模型与外部工具的分工变成 routing 问题。

本章把 native、modular 与 multi-agent 作为并列范式；hybrid 同时覆盖 native policy + GUI/SDK 与 planner + specialist grounder 两种组合形态。

![[cua-survey-sec6-paradigms.png]]

*三种并列范式（Native 端到端 / 模块化 / Multi-agent）向 Hybrid 架构收敛：native 化不消除系统设计，只把系统边界迁移到训练数据、context policy 与 action schema。*

### 6.1 Specialized GUI Grounding Models

GUI grounding 从外观模板匹配演进为 instruction-conditioned localization，再分化出高分辨率编码、跨平台数据扩展、显式解析器、注意力监督与离散动作 token 等路线。它们共同改善"目标在哪里"，但静态 grounding 增益能否稳定转化为长程任务成功仍未被充分证明。

[[Papers/0910-Sikuli]] 已确立 pixels-in、keyboard/mouse-out 的跨接口路线，但其 MSER+SIFT 模板匹配只能识别已知外观。[[Papers/2400-SeeclickHarnessingGuiGrounding]] 将语义 grounding 作为视觉 GUI agent 的独立预训练目标；[[Papers/2312-CogAgent]] 通过 dual-resolution 编码保留小文字和图标；[[Papers/2410-OSAtlas]] 则以跨 Web、Mobile、Desktop 的数据与统一 action space 扩展基础动作模型。UGround 的结果本文仅经 OS-Atlas 等工作的对比实验间接覆盖，未对其原始论文做一手核验。

| 路线 | 代表工作 | 核心机制 | 已知边界 |
|:--|:--|:--|:--|
| 高分辨率视觉编码 | [[Papers/2312-CogAgent]] | 低分辨率主干与高分辨率 cross-module 并行 | 单图定位不自动解决 history、planning 与 recovery |
| Grounding pre-training | [[Papers/2400-SeeclickHarnessingGuiGrounding]]、[[Papers/2410-OSAtlas]] | 从 GUI metadata 构造 instruction–element–coordinate 监督 | 自动标注可能遗漏密集小元素；跨平台数据不等于跨平台执行能力 |
| Expert-dense data | [[Papers/2511-GroundCUA]] | 从真人 desktop demonstration 提取 keyframe，并做密集元素标注 | 其数值结果本文尚未逐项核验，本节只采纳其方法定位，不使用数值比较 |
| 轻量数据配方 | [[Papers/2601-ZonUI3B]] | 跨平台、多分辨率数据与分阶段 specialization | 证据集中在 static point grounding，未证明长程收益 |
| 可插拔 parser | [[Papers/2408-OmniParser]] | detector、OCR 与 icon caption 组成外部 perception layer | parser error 会成为新的级联错误源 |
| 离散相对动作 | [[Papers/2602-ToolTok]] | coarse-to-fine tool-token pathfinding 代替一步绝对坐标 | 多步定位增加 latency，online 长程效果未知 |
| 内生注意力监督 | [[Papers/2511-GuiAima]] | `<ANCHOR>` token 的 patch attention 直接接受 grounding 监督 | 效果依赖 backbone 原生视觉定位能力与 zoom 策略 |
| 非自回归解码 | [[Papers/2606-TowardsGUIAgents]] | discrete diffusion VLM 上分两阶段 masking：先学 action type 与 anchor，再在 anchor 可见的条件下学 extent | 同语料下四个数据集中的三个仍落后 AR；延迟高 4–6 倍，压到等延迟后增益全部回吐 |
| 推理期 coarse-to-fine 脚手架 | [[Papers/2608-GUILens]] | OCR/detector 参考非排他地引导，VLM 自选裁剪区域与放大倍率，每个提议过一次视觉校验 | 增益与推理算力未解耦（无等调用数或等 token 预算对照）；跨行 backbone 不一致 |

GUI-AIMA 提供了本文所覆盖工作中这一方向最完整的定量证据：3B 模型用 509k 样本达到 ScreenSpot-Pro 61.5、ScreenSpot-v2 92.1；移除 training-free zoom 后 ScreenSpot-Pro 降至 53.8，而迁移到 InternVL3.5-4B 的增益仅为 1.8 个百分点。单篇结果表明，attention supervision 可以降低额外 grounding head 的需求，但最终表现仍由 backbone 与推理期视觉缩放共同决定 [[Papers/2511-GuiAima]]。

[[Papers/2608-GUILens]] 把"推理期视觉缩放"这条证据从单点扩到三个通用 VLM backbone，同时暴露了它的记账问题。其 training-free 框架由三部分组成：coordinate priming（EasyOCR 与 GPA-GUI-Detector 的参考序列化进 prompt，关键在于**非排他**——VLM 不被限制在候选集内选择，因而不继承 component-selection 路线的候选覆盖率约束）、coarse-to-fine cropping（裁剪区域与放大倍率都由 VLM 自选，每个 crop 当作一次新观察而非对旧点估计的细化）、visual verification（提议标注回图上由同一 backend 判 accept/reject，拒绝则回退全屏重启）。ScreenSpot-Pro 上的同 backbone 对照为 GPT-5.5 74.8→87.9、Claude Opus 4.7 57.4→82.3、MiniMax-M3 26.4→47.4。300 例分层子集上的消融给出一条可迁移的规律：去掉 cropping 掉分最大且三个 backbone 一致（−10.4 / −41.3 / −15.6），而 coordinate priming 的收益随 backbone 变弱而变大（−1.0 / −2.0 / −7.3），verification 同向但更平缓（−1.7 / −1.7 / −4.8）。据此可把推理期脚手架分成两类：**替补 backbone 能力缺口的部件**（priming、verification）会随基座变强而边际收缩，**缓解输入分辨率/token 预算这一架构约束的部件**（cropping）不会——对已经很强的 GPT-5.5 它仍值 10.4 分。该文另有一处比 SOTA 数字更值得引用的对照：在同一评测设定下，coarse-to-fine cropping 在每一个非零 refinement 设定上都优于 click-centered zooming，说明多步 refinement 的收益来自"不把早期点估计当作后续观察的锚"，而非单纯"看得更细"。

这组数字的解释边界由作者在附录中主动披露，须一并读：所有增益的对照都是同 backbone 的**单次调用** baseline，而 Quality 配置最多 8 轮裁剪、每轮另有独立的 proposal 与 verification 调用，全文没有任何等调用数或等 token 预算的对照，因此 +13.1 / +24.9 不能读作方法本身的净收益；Table 1 跨行 backbone 不一致——GPT-5.5 的单次调用成绩 74.8 本身已高于表中全部 specialized GUI model 的最高 70.6，SOTA 声明因此被基座严重混淆；每个数字为单次评测、未对重复 API 运行取平均（caption 报告的 McNemar 检验处理不了 API 采样的运行间方差）；OSWorld 一节只覆盖 Chrome / Multi-Apps / OS 三域、15 步上限，其 Overall 86.8 与 leaderboard 其他行是否同口径论文未说明。

上述各条路线默认解码方式都是自回归。[[Papers/2606-TowardsGUIAgents]] 是本综述覆盖文献中第一份把 discrete diffusion VLM 当作 GUI grounding policy 的系统研究，其价值在于它把"坐标该怎么被生成"重新变成一个可测的变量。架构不动（LLaDA-V 8B，language tower + SigLIP-2 + 两层 MLP projector），只改训练期的 mask 构造：linear masking 对整条 action string 均匀加噪，hybrid masking 分两阶段——先按线性调度学 action type 与 anchor `(x1, y1)`，再在图像、指令、type 与 anchor 全部可见的条件下把余下 token 全部 mask，强制模型学 extent 的条件分布。四个数据集上方向一致：Mind2Web 82.40→83.90、ScreenSpot-Web-Icon 57.80→63.10、ScreenSpot-Web-Text 73.50→74.80、VisualWebArena 61.40→67.50。全部 AR baseline 与两个 LLaDA-V 变体训练于同一份 120K 语料，这是该文内部效度最强的一处；增益在 icon 类数据上最大、在文本类上最小，指向 anchor-then-extent 分解主要救的是缺少 OCR 文字锚点的目标。

三条边界必须与数字同列。其一，非自回归解码在四个数据集的三个上仍落后于同语料 AR baseline，正文"把与 AR 的差距从约 25 分收窄到 15 分以内"的表述无法由其 Table 4 得出——按最强 AR 逐 benchmark 取差，linear 为 −0.5 / 27.6 / 9.5 / 27.5（均值 16.0）、hybrid 为 −2.0 / 22.3 / 8.2 / 21.4（均值 12.5，负号表示反超），本节只采用后一组，原表述不可引用。其二，增益与解码预算未解耦：Qwen2.5-VL-7B 单次推理 1.10 s，hybrid 需 4.20–6.50 s；把 hybrid 的收敛步数压到 11–15 步以逼近 linear 的延迟后，四个数据集 SSR 全面回落，VisualWebArena 跌到 59.20、低于 linear 的 61.40，即两种 masking 的排序本身也依赖于允许多少解码步。其三，8B 非自回归对 3B/7B 自回归的比较跨越了参数量与预训练语料，作者在 Limitations 中亦承认 AR 领先可能来自 grounding-specific pretraining 与优化过的解码，因此增益无法归因到 diffusion 目标本身。真正可迁移的一条反而落在数据侧：对高分辨率截图做保证目标可见的 random cropping、并把 icon 的紧框标注扩到 OCR text region，值 +2.64 SSR——与整个 masking 改动在 Mind2Web 上的 +1.50 同量级甚至更大，其机制是紧框会让模型频繁定位到图标周边的说明文字。这与 §5.9 中标注密度优先于数据规模的判断同向，也说明这一方向的瓶颈可能更多在标注口径而非解码范式。该文全部结果为离线单步预测，无执行闭环，其评测口径的可比性问题见 §8.1。

[[Papers/2612-ManinaHD]] 增加了固定视觉预算的证据：Qwen3.5-4B 在 1280 merged visual tokens 下用单次空间 head 和候选框 KL 支撑排序代替坐标文本生成，ScreenSpot-v2 mobile 95.21→96.81%，图标 189/211→197/211，文字 288/290 不变。全 1272 例为 93.08→94.18%（另一评分变体 94.34%）。iOSWorld 133 个 Vision-Only 任务上与 GPT-4o 配对得 35/133、rubric 65.5%，不是同 planner/harness 替换 grounder 的对照；静态框内增益不能直接折成任务成功率或端到端延迟。约 300ms 的 warm latency 也无同设置基线。

### 6.2 Vision-Language-Action Models

CUA 与 embodied VLA 共享"视觉观察与语言目标条件化动作"的形式，但数字环境的动作包含坐标、element ID、键盘快捷键、API/CLI 调用和 terminal action，不能直接套用连续机器人控制的 VLA taxonomy。联合预训练已有经原文一致性核查的实例，但软件操作与机械臂操控仍是分开评测，机器人成功率不能替代 CUA 证据。

[[Papers/2502-Magma]] 用 Set-of-Mark 与 Trace-of-Mark 做统一标记监督，再用同一个预训练模型分别参加软件端 GUI 评测和仿真机器人评测。真机 WidowX-250 上，微调后的模型覆盖四种桌面任务，每种评测 10 次。直接混合 UI 与机器人数据时，部分 GUI 指标和机械臂指标低于对应的单域设置；统一标记监督之后，这些指标相对不用 SoM 与 ToM 的对应行有改善。该文没有把两类执行器放进同一个在线策略。原文一致性已核查，尚未见独立验证。

邻接域的一个数据点说明这条边界具体卡在哪里。[[Papers/2608-GameWAM]] 把 world model 与 policy 合进同一个生成过程——并行 Video/Action DiT 以 flow matching 联合生成未来观测与可执行的键鼠轨迹——并直接面对一个 CUA 内部同样存在的问题：同一套键鼠维度在不同交互 regime 下的语义、尺度与条件分布都不同。它的处理是让 action head 每个 timestep 同时预测 gameplay 与 GUI 两套动作分布加一个 routing logit，训练期按观察到的真实 mode 选监督分支，rollout 期用预测 route，允许单条轨迹内切换模式；压成单一动作分布后 MCU Mini 平均由 50.7 掉到 38.3。第二条结果与生成式 action head 本身有关：固定 conditioning 下，被采样的 action source 的低频成分系统性地控制生成轨迹的粗粒度相机运动（yaw 的 DCT0 分量上 source-output 相关 r=0.890，只替换 source 的 modes 0–2 就让 94.8% 的 trial 跟随 donor，把该频带置零消除 99.25% 的相关输出方差），闭环中复用同一 source 会让部分 realization 累积出持续的方向性偏转；作者采用的缓解是每次 replan 重采样 source，并明确指出底层敏感性未被消除。

这两条都不进入本综述的 CUA 结论。该工作的环境是 Minecraft 与 ViZDoom，其 "GUI" 指游戏内的 inventory 与菜单而非 web/mobile/desktop 应用界面，到 OS 级 computer-use 的迁移未经测试，其 MCU 成功率也与本综述引用的任何 GUI benchmark 不可比。可迁移的是方法而非结论：关联—swap—置零这三步频域干预给任何带 flow/diffusion action head 的策略提供了一套可执行的 source-sensitivity 检查，而 §6.1 中那份 discrete diffusion GUI grounding 研究用的是离散 masking 而非连续噪声源，两者机制不同，非自回归 GUI policy 是否存在同类采样敏感性目前无人测量。

跨域预训练中的直接 GUI 证据还包括 [[Papers/2502-Magma]]：Set-of-Mark 与 Trace-of-Mark 将视觉目标及运动的异质监督对齐，同模型分别评估数字界面和机器人；其 Table 3 显示朴素混合数据可使部分单域指标下降，而标记监督缓解这种干扰（笔记 C3）。机械臂真机另经任务内示范适配，未验证跨两类执行器的混合在线工作流。

### 6.3 Native End-to-End CUA Models

Native CUA 把 perception、grounding、reasoning、短期记忆与 action generation 收进同一可训练模型，解决模块之间无法共同学习的问题。代价是错误归因困难：同一条错误轨迹通常无法直接区分视觉漏检、错误 belief、规划偏差或动作解码失败。

| 模型家族 | Native 化路径 | 能力扩展 | 主要边界 |
|:--|:--|:--|:--|
| UI-TARS | screenshot 与有限历史直接生成 thought/action | 统一跨平台动作与 reasoning pattern [[Papers/2501-UITARS]] | 内部状态不可审计；完整 observation history 受 context 限制 |
| UI-TARS-2 | 在 native policy 上加入 multi-turn RL、分层记忆及 GUI/SDK action | 从纯 GUI 扩展到 terminal、filesystem 与工具调用 [[Papers/2509-UITARS2]] | 已跨入 hybrid architecture；收益无法只归因于模型参数 |
| ScaleCUA | 同一 VLM 支持 grounding、direct action 与 reasoned action | 跨平台数据使模型既可独立执行，也可作为 grounder [[Papers/2509-ScaleCUA]] | 强局部 grounding 未稳定转化为 desktop/mobile 长程执行 |
| GUI-Owl-1.5 | technical report 将其描述为多规模、多平台 native agent | 覆盖 grounding、automation、tool use 与 memory [[Papers/2602-Mobile-Agent-v3.5- Multi-platform Fundamental GUI Agents]] | 本文仅依据其摘要收录该工作；架构和 benchmark 数字不进入强结论 |
| Qwen-UI-Agent | 单一 policy 覆盖 mobile / desktop / browser，动作空间并置 GUI 原语、CLI、API 与 `ask_user` | 分域 expert SFT + model merging，再叠 action RL 与 online RL [[Papers/2607-QwenUIAgent]] | 与 UI-TARS-2 同属 hybrid architecture；主力数字多建在作者可控的评测条件上（自建 benchmark、自建 judge、自行修正的官方评测脚本），不可被第三方直接复算 |
| Qwen-CUA | 397B-A17B MoE，screenshot-only：不提供 accessibility tree、DOM 与 shell，固定 20 张 active 视觉预算，超出后以 10 张为块把旧截图折成文本占位符 | 同一 fold operator 复用于训练期 trajectory slicing，长 episode 被切成多个继承终态 reward 的 context-bounded slice，训推折叠表示严格一致 [[Papers/2608-QwenCUA]] | 八个 benchmark 只在 OSWorld-Verified 与 MacAgentBench 居首；全文零组件级 ablation，五项设计打包交付，任一单项均无独立证据 |
| UI-Mate | 27B / 9B 开权重桌面 policy，SFT 后接异步 GRPO；针对 GUI 改三处——decision-turn centering、IcePop/SeqClip staleness 过滤、token-level normalization | DemoCUA 把单条 in-context 示范当先验而非脚本：训练期只给 key action 迫使模型从截图补出中间动作，推理期给全序列 [[Papers/2608-UIMate]] | 数据侧与训练侧无任一组件级消融，基座到 27B 的增益为 bundle 级；9B 低于同尺寸 ScaleCUA |
| UI-Venus-2 | 9B / 27B 开权重，单一 closed-loop reasoning–action policy 覆盖 mobile / web / desktop；三段训练——mid-training → 按域独立的 step-level offline RL → multi-teacher on-policy distillation 把域专家合回一个 policy | 动作空间统一到归一化坐标，另置 TakeNote（把截图信息写成跨步记忆）与 CallUser（多选项均满足时请求接管）两个非纯操作动作 [[Papers/2608-UIVenus2]] | 全文零 ablation，四项自述贡献均不可归因；训练数据量、算力与超参一概未报；OSWorld-Verified 80.5 与 OSWorld 2.0 Binary 2.8 并存于同一模型 |
| MintAct | 单套参数覆盖 UI grounding、mobile/desktop/web navigation 与 visual tool use，由 domain-specific prompt 指定各域动作集 | 分阶段 SFT 后，把 per-domain RL specialist 的成功轨迹经 RFT 蒸馏回单模型，再做异步 joint RL [[Papers/2609-MintAct]]（C1–C3） | joint RL 实际仅覆盖 mobile 与 desktop；共享多域能力不等于已验证同任务内的 GUI/tool-use 自动切换 |
| NorthCUA | Qwen3.5 的 9B / 35B / 397B 三档，mid-training（>100k 轨迹）→ 约 3,000 条 verified 长程 SFT 轨迹 → desktop 与 web 联合 GRPO | 开源 harness 统一 desktop/web runtime、agent-as-a-judge evaluator 与批量 rollout；verifier 先经正例、负例、near-miss 与合法替代输出四类 probe 测试再投入使用 [[Papers/2611-NorthCUA]] | 零组件级 ablation，归因只来自三个训练阶段的 checkpoint 对比；agent-as-a-judge 与人工或 executable verifier 的一致率未报告 |

UI-TARS 系列说明 native model 可以形成统一的 data flywheel；ScaleCUA 则提供反向边界：扩大 grounding 与跨平台训练数据仍可能留下明显的端到端执行缺口。现有证据因此不支持"native 化自动消除系统设计"，只支持把部分系统边界从显式模块接口迁移到训练数据、context policy 与 action schema。[[Papers/2607-QwenUIAgent]] 另外留下一条与规模相关的未解释反常：同一 pipeline 下 27B dense 在 MobileWorld 上比 35B-A3B MoE 高 17.1pp（82.1 vs 65.0），真机上为 92.2 vs 87.4，论文只把 MoE 变体当作"激活 3B、部署效率更高"的选项带过。由于端侧部署压力恰好落在 MoE/小模型一侧，这个 gap 值得独立复核；在此之前它只是单一系统内的现象，不能读作 dense 优于 MoE 的一般结论。

[[Papers/2608-QwenCUA]] 把这条谱系的"纯 native"一端推到了目前公开报告中最极端的位置，方向恰与 UI-TARS-2 和 Qwen-UI-Agent 的 hybrid 扩展相反：凡是能暴露像素之外隐藏状态的入口一律不给，只留截图观察与键鼠动作，在 OSWorld-Verified 上得到 86.2（作者自跑的 Qwen3.7 73.3、GPT-5.5 78.7、Claude Opus 4.8 83.4；screenshot-only、无 shell 与 accessibility tree 的统一协议，programmatic 终态 verifier，360 个任务中 359 个产出完整评测记录）。其唯一的新机制是块状折叠：active 视觉预算 20 张，超出后折叠边界一次前进 10 步，边界之前的截图替换为固定文本占位符而对应的 reasoning 与 action 原样保留。选块而非逐步的直接理由是 KV-cache 前缀稳定性——逐步折叠会让每次调用重写 prompt 前缀——但真正的杠杆在于同一个 fold operator 被复用到训练期：完整 episode 被渲染成多个 context-bounded slice，每个 slice 继承终态 reward，因而训练与推理看到的折叠表示严格一致，且不必设计 step-level reward。这构成 §6.9 中 context-as-action 路线（[[Papers/2606-MemGUI]] 把 context management 建模为 policy 动作）的确定性对照面：折叠时机由固定规则而非 policy 决定，代价是无法按内容取舍该丢什么，收益是训推一致且不引入额外 summarization model。

上述数字必须与三条边界绑定。其一，全篇立论的"在八个 benchmark 上全面超越 Qwen3.7"建在推理模式不对等的对照上——作者自跑的 Qwen3.7 为 non-thinking，而 Qwen-CUA 为 thinking enabled，thinking 版 Qwen3.7 全文未报，因此该 8/8 不能被引用为训练配方的增益。其二，全文没有任何组件级 ablation，20 张预算、块大小 10、trajectory slicing、SAPO 与迭代刷新五项一起打包交付；作者自陈迭代曲线的斜率不可读作 controlled convergence 或 scaling，故本节不把其中任一单项记为"被验证有效"。其三，八个 benchmark 中只有 OSWorld-Verified 与 MacAgentBench（69.2）居首，OSWorld 2.0 binary（18.5，Opus-4.8 为 20.3）、MyPCBench、Gym-Anything、ScienceBoard、WebArena 与 RedTeamCUA 均落后于 GPT-5.5 或 Opus-4.8；其 token 效率优势（OSWorld-Verified 上 3,605.8 output tokens/task 达 86.2，Opus-4.8 相近预算只有 80.0、用到 21.8K 才 83.3）只在该 benchmark 内成立，同一模型在 OSWorld 2.0 上花 244,625.5 output tokens/task 而该 benchmark 未给出任何 baseline 的 token 开销可比。全部分数为作者自报并经原文一致性核查，尚未见独立验证。

开权重一侧的同期对照是 [[Papers/2608-UIMate]]，其可引用的部分与 headline 分数关系不大。27B 在 OSWorld-Verified 得 77.0%，在 WindowsAgentArena 得 66.2%——后者胜过其对比表内 7B 到 1T 的全部开权重基线（Kimi-K2.6 63.3%），仍落后 GPT-5.5 的 70.4、Opus 4.8 的 69.3 与 Sonnet 5 的 68.8；9B 版本在 OSWorld-Verified 只有 66.2%，低于同尺寸的 ScaleCUA-Qwen3.5-9B，这一点由作者自陈。RL 侧值得单独记录的是 decision-turn centering：失败轨迹通常包含更多决策轮，把 trajectory-level advantage 广播到每一轮等于给长轨迹更大的隐式权重，UI-Mate 因此把组基线换成按决策轮加权的 μ_turn = Σ T_i R_i / Σ T_i，组内只中心化不除标准差以避免结果近乎一致时的放大。[[Papers/2607-EvoCUA15]] 的 STEPO 用 A_i/|T_i| 均匀重分配来恢复 group 零和，针对的是同一个偏差；两篇互不引用也未互相比较，因此这是同一问题的两个独立估计量，而非一条被验证的技术路线。其余边界与 Qwen-CUA 同型：数据侧（capability tree 覆盖诊断、evaluator 精炼）与训练侧（decision-turn centering、staleness 过滤）没有任何一项给出独立消融，基座 Qwen3.6-27B 到 UI-Mate-27B 在 OSWorkerBench 上的 23.33%→41.00% binary success 是 bundle 级增益，归因留给读者；能拿到消融式证据的两项恰好被判为不提升终点（见 §7.9）。权重与代码在论文正文之外经外部渠道核查确已发布，尚未见独立验证。

[[Papers/2608-UIVenus2]] 的 framing 比它的分数更值得记：它把 GUI agent 的瓶颈从模型侧移到 environment coverage、task construction 与 reward verification 三者的耦合上——扩环境必然要求可扩展的任务构造，而 RL 的能力上限由 verifier 质量决定。9B 与 27B 分别 init 自 Qwen3.5-9B 与 Qwen3.6-27B，训练分三段（multimodal mid-training → 按域独立的 step-level offline RL → MOPD 合并域专家），其中 mid-training 与 RL 组件按 §2.1 沿用 UI-Venus-1.5，真正的增量集中在 desktop computer-use 构建、数据生成与验证管线、MOPD 的 GUI 特化与安全评测四块，把整篇当作新训练范式读会显著高估它。20 个 benchmark 的成绩形态是分域不均而非全面领先：AndroidWorld 80.2 / 84.0（前最好 77.6，作者称该榜已接近饱和）、WebVoyager 90.8 / 93.4（refreshed 595 任务、GPT-4o judge）、Odysseys 领先最强 baseline 11.5 / 21.8（gemini-3.1-flash-lite-preview judge）、OSBlind ASR 48.8 / 47.9 而全部 baseline 落在 79.4–93.6；另一侧 MobileWorld 50 步 65.8 / 76.1 落后 Qwen-UI-Agent-27B 的 82.1，ScreenSpot-Pro 74.1 与 UI-Vision 66.9 同样次于后者（76.6 / 70.0），OSWorld-Verified 70.8 / 80.5 低于 Claude-Opus-4.8 的 83.4——该行 baseline 取自各自论文的 361-task 设定与各自 action scaffold，作者自陈应作 benchmark-level 参考而非受控对照。

最尖锐的一对数字出现在同一模型内部：OSWorld-Verified 上 27B 得 80.5，而 OSWorld 2.0 的 Binary Accuracy 只有 2.8（9B 为 0.0）、Partial Score 13.2 / 7.5，对照 GPT-5.5 的 13.0 / 46.7，后者在官方 150 步预算下的 108 个任务上评测。[[Papers/2608-QwenCUA]] 在同一对 benchmark 上是 86.2 与 18.5，因此"短程桌面高分不自动外推到长程真实工作流"在两个系统上都成立，但落差幅度相差近一个量级，任一系统的 gap 都不能当作这对 benchmark 之间的固定换算。零 ablation 现象在本节则出现了第三个实例：§1 明写 "ablations are presented in the following sections"，全文却没有任何 ablation 表或节，四项自述贡献（MOPD 的两处 GUI 特化、双层验证框架、环境与任务扩展、CAPTCHA 数据）无一可归因，而同表里 Qwen3.6-27B 裸模型在 AndroidWorld 已有 70.3。训练侧同样不透明：任何阶段的数据量、轨迹数、算力与超参均未报，§4.1.1 的 implementation details 实际只写了推理配置，§3 的 4,000 域名 / 45,000 种子任务 / 70 类 CAPTCHA 是环境与任务池规模而非训练量。另有两处口径应随数字一并引用：DeskCraft 48.0 / 55.5 用的是作者自算的 538-task 并集而非官方分 split；Table 6 把 27B 的 general-VLM 对照记作 Qwen3.5-27B，与 §2.1 写明的 Qwen3.6-27B 初始化不一致，而 OSBlind 的 ASR 减半结论正建在这个对照上。安全侧还留下一个未被解释的规模反转——OSHarm 上 9B 的 ASR 11.3 低于 27B 的 15.3。全参数权重与评测基建已释出，尚未见独立验证。

[[Papers/2609-MintAct]] 将共享参数与联合在线优化的范围分开：UI 域以 screenshot 为观察、不读取 DOM 或 accessibility tree，visual tool use 采用结构化 function calling；web 与 tool-use 能力通过 joint RL 之前的训练阶段进入模型，最终联合更新仅含 mobile 与 desktop（C1–C3）。这与本节既有跨平台 native 路线相接，但不能据此把它归为已验证的 hybrid GUI/API routing policy。复现配方仍有未澄清处：正文按每次更新的 group quota 描述配比，附录 Table B 则列 mini-batch 与目标比例，未交代 mini-batch 的计量单位及两处配置对应的实验；不能把两处直接作同单位比较，或任选一处作为实际设置（C12）。原文一致性已核查，尚未见独立复现。

[[Papers/2611-NorthCUA]] 把 9B / 35B / 397B 三档模型与完整训练 harness 一起释出（训练数据未声明发布），可引用的价值集中在阶段对比而非 headline。Pro 在 OSWorld-Verified 得 88.6（361 任务、排除 8 个 Google Drive 任务、100 步），高出 Qwen-CUA-Max 报告的 87.6 一点，但后者是 360 任务上的 earned credit，两者口径不同；OSWorld-G 的 91.0 取三次完整运行中最好的一次，三次均值 90.2±0.80，只比作者自测的 Claude Opus 5.5（89.9）高 0.3。OSWorld 2.0 全 108 任务上 Pro 为 30.6 binary / 66.8 partial，同表 Claude Opus 5、Fable 5 与 Fable 5.1 都更高（41.7 / 77.9 为最高）。阶段对比给出的信息更硬：mid-training 到约 3,000 条 verified 长程 SFT 轨迹这一步让 Pro 的 OSWorld 2.0 binary 从 9.3 升到 27.3，而随后的联合 RL 在 OSWorld-Verified 上只再加 2.0–2.9、在 WebArena-Verified 上加 2.5–4.3，Mini 的 OSWorld 2.0 binary 在 RL 后停在 18.5 不动；反过来 web 侧 SFT 几乎不涨（Pro 69.1→69.6），WebArena-Verified 的 cross-site 子集只完成 17/48（35.4%，single-site 为 76.3%）。这与 [[Papers/2608-UIVenus2]] 的 OSWorld-Verified 80.5 / OSWorld 2.0 binary 2.8 构成对照：长程完成率的落差可以被少量经过验证的长轨迹大幅收窄，但 NorthCUA 没有改变 SFT 数据量的对照，"数据质量主导、RL 只做微调"仍是推测。零 ablation 在本节出现第四个实例，交互式 benchmark 均为单次运行、无方差，OSWorld-Verified 上 1 点约合 3.6 个任务，RL 的 2–4 点增益是否超出 run-to-run 噪声无从判断；正文也没有针对 OSWorld / WebArena 任务与站点的去污染声明，而其环境构造会从公开 URL 重建网站。原文一致性已核查，尚未见独立复现。

模型级实时语音接入与训练自由的共享上下文架构是两条不同路线。[[Papers/2612-SkydiveNeo]] 冻结27B内部 VLM/ViT，通过可训练音频 adapter、slot-selective CrossLink 和单时序 interleaving 增加连续听觉，再以 MTP 与预编码并行降低响应延迟（C1–C6）。同1 GPU/Skydive-12 下无MTP 44.5 TPS、1714.7ms server EOT，加MTP 80.3 TPS、1059.1ms；2 GPU + overlap + MTP 为208.5 TPS、470.2ms，但12题各设置均6/12。另 Real-20 为13/20；4个真机 macOS 试验的 voice EOT 到动作低于1秒，不代表广泛实机任务通过率。自制 voice OSWorld-Verified 的 Clean-40 47.5% 和全部64题39.06%应区别，Skydive约51.76%是非匹配参考，TTS缺词与字面参数语音化构成偏差。12月29日核对官方 release（C7）：完整 OSS 是另一套 Qwen4-35B-A3B + 音频模块的架构，论文 Internal 私有15B声学 trunk 取消公开。不能把内部评测当公开版本可复现结果，也不把权重冻结当作长期经验自演化保持。对照 [[Papers/2612-MiniSkydive]] 的框架级方案与 §6.11 DuplexOne 的过程合规实验；各自数据、硬件、时钟、成功判据不同，不做横排名次。

### 6.4 Modular Agent Systems

模块化 CUA 将 planning、execution、grounding、memory、verification 与 tool routing 分配给可替换组件，优点是能力可组合、错误可定位。其性能上限同时受到 router 稳定性、组件接口损失、额外调用成本和 cascading error 约束。

[[Papers/2504-AgentS2]] 的 Agent S2 是代表性实例：Manager 分解 subgoal，Worker 生成 atomic action，再按任务类型路由到 visual、textual 或 structural grounding expert；Manager 在每个 subgoal 后基于新 observation 主动重规划。该设计表明 grounding 并非单一坐标问题：文字 span、视觉图标和 spreadsheet cell 分别适合 OCR、视觉 grounder 与结构化 API。

| 组件 | Agent S2 中的职责 | 解决的问题 | 新引入的风险 |
|:--|:--|:--|:--|
| Manager | subgoal decomposition 与 proactive replanning | 长程目标漂移 | Manager 判断错误会重写全部下游任务 |
| Worker | atomic action 与 expert routing | 将高层意图落实为操作 | router 行为依赖 backbone 与 prompt |
| Visual grounder | 元素描述到坐标 | 通用截图操作 | 小目标与布局变化 |
| Textual expert | 文本 span 定位 | 精细文本选择 | OCR 错误与文本边界错位 |
| Structural expert | 直接更新结构化对象 | 绕过脆弱点击路径 | API 可用性、权限与环境依赖 |

Agent S2 支持"专用模块可以优于一个模型兼任所有角色"的单工作结论，但尚不能推出模块化普遍优于 native model。现有比较通常同时改变 backbone、调用预算、工具权限和 observation access，架构效应仍未被独立识别。

其前身 [[Papers/2410-AgentS]] 提供了这一谱系中少见的组件级消融。Agent S 同样采用 Manager/Worker 分层，另向规划注入三类经验——在线搜索得到的 web knowledge、整任务摘要构成的 narrative memory 与成功 subtask 构成的 episodic memory——并以 accessibility tree + OCR 的整数元素 id 作为 Agent-Computer Interface。OSWorld 全集 369 题上，GPT-4o backbone 从 11.21% 提到 20.58%；65 题分层子集的消融中，去掉 web knowledge 损失最大（26.15→16.80），分层规划在无经验时只带来 +1.54（12.31→13.85），有经验时为 +6.15（20.00→26.15）。这把"模块化有效"收窄为"分层结构的收益依赖可检索的外部知识"。证据边界同样明确：消融只用一个 backbone、一个 65 题子集，其中两行数值无法写成 k/65 且论文未解释；失败分析显示 46% 的 execution error 由上游 planning 或 grounding 错误引发，组件之间的误差传递并没有被结构本身消除。

[[Papers/2612-MiniSkydive]] 将感知和动作发送解耦，并用共享 context 的 System 1 快速动作与 System 2 事后核验协调实时交互。OSWorld-Verified 的同 DeepSeek-V4.1-Flash 对照（360 个 Ubuntu 任务、30 步、任务 verifier、推理 schedule 不同）strict SR 46.7→47.2、步数20.6→16.8；去 System 2 后 Avg 47.5→21.7。20 题无并发子集两者 SR 均75%，首动作中位延迟2702→806 ms，但累计 prompt 90.2K→92.0K。13 题固定音轨的 Skydive-Arena 程序评分达到453/1000，对照342.8，闭源 Skydive 814.7（不同底座）。实时性不等价于减少 token，也不意味着事后核验适用于所有反射任务。滚动历史及召回只验证同会话暂挂目标与中断，不提供跨任务 skill 修订或保持证据。见 C1–C8、Table 3/4/6、App C/D。

[[Papers/2612-SpeedCUA]] 给出不同于单模型共享上下文的训练型快慢分工：4B executor 支持 GUI / code 动作，27B supervisor 后台 plan/watch 并按需干预；review 与 takeover 仍阻塞。两个角色交替冻结，并使用环境终态分数及步数奖励训练。50 题 OSWorld-Verified 子集的平均任务得分与墙钟时间为 65.6% / 146.2 s，对比 27B-only 的 62.6% / 313.0 s；52 题 OSWorld 2.0 则为 26.5% / 2568.5 s，对比 28.6% / 4301.8 s（论文 Table 2，四 H20/task、同环境限制，计时排除环境初始化和最终 evaluator）。因此分工提供时间—准确率权衡，而非普遍精度提升。公开 Realtime-Bench 20 题只有 35%，Skydive 90%；Table C2 的 7 项成功均被后者覆盖，4B-only 的 game 子类也高于双模型（37.5% vs 25%）。论文未独立控制同一对模型的同步/异步调度，训练期协同不能当作部署期的技能积累或长期保持。未发现该方法正式公开的代码/权重，未复现。

快慢分工也可以发生在同一基座内。[[Papers/2612-SkyCUA]] 的快速路径直接选动作和落点；若提议不确定或执行停滞，冻结的原生策略只替换当步动作，可留一条短计划，下一屏即交回。相对同基座逐步推理，四个交互套件、两个规模的模型时间均缩短，但两组 WebGames 都掉分；单屏定位改用原生直接生成为对照时，六组得分均未超过基线（C2–C3、C5–C10）。前者按整题累计策略调用，包含慢路但不含环境等待；后者只测一次预测。不能把整题加速解释为单屏更准，也不能与 SpeedCUA 的墙钟时间直接排名。

### 6.5 Multi-Agent Systems

Multi-agent CUA 将单 agent 的长程串行执行拆成任务分解、并行探索与状态交接。现有两类证据并不矛盾：可分解任务可能从并行中获益，而顺序依赖强、共享状态频繁变化的任务会放大协调与验证成本。

[[Papers/2606-MACU]] 用 Manager 将任务表示为 DAG，调度 ready frontier 上的 subagent 并行执行，并在结果返回后动态修改依赖图。其关键并非 agent 数量，而是显式依赖关系、关键状态传递与重新规划；没有这些机制，下游 agent 无法从局部 observation 恢复上游已经获得但不可重新观察的信息。

[[Papers/2512-ScalingAgentSystems]] 的受控研究覆盖 general agentic 与 web 场景，结论更保守：independent 并行容易传播错误，centralized orchestration 可以形成验证瓶颈，但在顺序依赖、高单 agent 基线或固定总预算下，多 agent 可能负收益。该工作未直接覆盖桌面 GUI，因此只能作为架构边界证据，而非 GUI-specific 性能结论。

| 条件 | 预期更适合的架构 | 原因 |
|:--|:--|:--|
| 子任务独立、结果可合并 | DAG-based centralized MAS | 并行节省 wall-clock time，依赖关系可显式表达 |
| UI state 强耦合、动作顺序不可交换 | 单 agent 或串行 orchestrator | 并行分支容易基于过期 state 行动 |
| 多个可逆探索分支 | 带 verifier 的并行 search | 分支可以比较并丢弃 |
| 不可逆副作用或共享账号状态 | 集中式 action gate | 必须串行化权限与后果检查 |
| 固定总 token/tool budget | 小团队或单 agent | 多 agent 会碎片化每个执行位点的有效预算 |

### 6.6 Hybrid Model-System Architectures

Hybrid architecture 保留 native policy 的统一学习能力，同时把高风险、低效率或需要精确状态访问的操作交给外部工具。它不是 native 与 modular 的临时折中，而是把"何时依赖模型、何时依赖可执行结构"提升为 routing 问题。

| Hybrid 形态 | 代表工作 | 组合方式 | 核心瓶颈 |
|:--|:--|:--|:--|
| Native policy + GUI/SDK | [[Papers/2509-UITARS2]]、[[Papers/2508-ComputerRL]] | 同一 trajectory 混合 click、terminal、filesystem 与 API | 工具权限、路由和副作用控制 |
| Planner + specialist grounder | [[Papers/2504-AgentS2]] | 强 planner 保留任务所有权，grounder 负责落点 | planner–grounder 语义对齐 |
| One model, multiple inference modes | [[Papers/2509-ScaleCUA]] | grounding、direct action、reasoned action 共用模型 | mode selection 与共享训练冲突 |
| Native policy + semantic runtime | [[Papers/2607-Tactile]] | runtime 暴露带 affordance、provenance 和 verification cue 的动作对象 | 依赖 AX/OCR 完整性 |
| Platform-conditioned policy | [[Papers/2607-UIMOPD]]、[[Papers/2607-MAGA]] | 用 platform condition 缓解 desktop/mobile convention 污染；MAGA 进一步按 structured action 重分配蒸馏权重并扩到三域 | 新平台仍需可靠 condition 与动作映射；正确性门控是 offline single-step exact-action 匹配而非 task success |
| State-first harness + GUI/web specialists | [[Papers/2607-StateAct]] | main agent 经 bash/Python/editor 直接读写 files、application backend 与 DOM，render-only 子目标委派 GUI/web subagent，独立 finish gate 重读 artifact | render-only 任务、GUI subagent 质量与 value-level verification |
| 外置 task state + 角色权限隔离的审计循环 | [[Papers/2608-LongHorizonHarness]] | manager 持 state 但不接触环境，executor 每轮 fresh context 且是唯一可改环境的角色，read-only auditor 独立取证判完成 | 无 role-level ablation；增益范围与"进展可否表示为可核验环境状态"耦合 |
| 单模型共享上下文快慢协同 | [[Papers/2612-MiniSkydive]] | 同一 VLM 通过推理参数切换无 CoT 流式执行（System 1）与低开销执行后反思（System 2），解耦后台流式音视频感知与逐行执行 | 依赖底座原生 grounding 与 KV prefix-cache 吞吐；VAD+ASR 管线丢失非语音声学信号 |

[[Papers/2607-StateAct]] 提供了这类架构目前最干净的同 backbone 证据：固定 Claude Opus 4.8，state-grounding harness 相对 reference CUA harness 在 OSWorld 2.0（108 tasks，self-hosted VM，binary success + mean partial 口径）从 20.6%/54.8% 提升到 26.9%/61.6%，平均单任务成本约从 \$72 降到 \$7.8。其 ablation 把收益定位在组合而非单一组件：移除 act-on-state 降幅最大（mean partial 61.6%→51.3%），而 bash-only 配置仅 45.9%、低于 screenshot reference 的 54.8%——"给模型 shell"不构成收益来源，state access、delegation 与 verification 必须共存。收益还有明确的 horizon 边界：short-horizon OSWorld-Verified 上 StateAct 与 reference 几乎持平（78.4% vs 77.3%）。解释这组数字时须注意，比较双方虽同 backbone，但 observation/action interface 不同——StateAct 能直接访问 files/backend/DOM——因此 +6.3pp 应归因于 harness/system design，不能读作 GUI grounding policy 本身变强。

[[Papers/2608-LongHorizonHarness]] 沿同一条路线把分工推到更极端，并给出与 StateAct 形状互补的证据。其 Manage–Execute–Audit 循环把三种权限拆开：manager 持有 task state 却无法观察或修改环境，executor 是唯一能改环境的角色且每轮从 fresh context 起步、原始轨迹用完即弃，auditor 只读并从排除 executor 轨迹的 context 独立取证判定完成；harness 全程监控 workspace，检出的任何 mutation 记为 integrity violation 并使该报告失去支撑 completed 记录的资格。跨轮持久化的只有 task state 与 audit report，executor 的完成声明本身不进 state。作者自跑的同 backbone 对照（Qwen 3.7-Plus，baseline 与实验组同用 Claude Code 作 executor backend）给出 WeaveBench PassRate 51.8→80.7、Terminal-Bench 2.1 69.7%→77.2%；OSWorld 2.0 的 binary 2.8→8.3 则**不是 tool-matched**——baseline 是官方 GUI-only 结果，实验组用作者自建的 hybrid GUI+CLI 工具池，MEA 与 CLI 通道各贡献多少无从分离，且 8.3% 的绝对水平仍很低。成本分解是这类架构目前最直接的一份记账：manager 只占 2.8% / 2.0% / 8.1% 的 token，auditor 占 19.4% / 24.8% / 38.1%——显式 state 维护近乎免费，独立核验才是主要新增开销；总量也不是固定倍率，WeaveBench 2.3×，而 Terminal-Bench 反而少用 24% token 且成功率更高。

两条边界决定了这组数字能支撑什么。其一，全文含附录无任何 role-level ablation，外置 task state、fresh-context executor 与 read-only auditor 三者的净贡献不可分离；尤其"只做每轮 context 重置与结构化交接、不加 auditor"这一便宜的对照缺席，使"独立核验是关键"缺少直接证据——[[Papers/2607-StateAct]] 的 ablation 恰恰把最大单项贡献定位在 act-on-state 而非 finish gate，同类拆解有可能削弱本文的主张。其二，作者在附录中自行把增益范围限定在"progress 能被表示为可核验环境状态"的任务上：OSWorld 按 capability tag 的最大增益出现在 streaming interaction（baseline 0.000→0.500，n=6），而 Terminal-Bench 的 mteb、data-science、video-processing 出现回退，并写明 "a misinterpreted contract can still lead to a confidently verified wrong answer"。因此这条证据支持的是"把已达成的进展锁住"，不支持"提升判断什么才算达成"的能力；尚未见独立验证。

面向实时非阻塞桌面协作时，把对话前端与重推理后端拆成两个异步模型会割裂共享视觉历史。[[Papers/2612-MiniSkydive]] 给出无需额外训练的单模型替代方案：后台以 VAD + 流式 ASR 和像素差分帧轮询持续感知，前台在同一个 VLM（默认 DeepSeek-V4.1-Flash）与共享滚动上下文上通过推理参数切换快慢模式——System 1 关闭 CoT（`thinking="disabled"`）流式输出 1–4 步动作并支持语音打断取消，System 2 在动作突发结束或界面停滞后以低开销反思（`effort="low"`）核验执行后屏幕并更新计划（act-first, post-action CoT）。在 OSWorld-Verified（360 任务，1920×1080，30 步上限，self-hosted VM，programmatic verifier）上，MiniSkydive 取得 47.5% Avg / 47.2% SR（平均 16.8 步），与同 backbone 的 turn-based Baseline CUA（47.2% Avg / 20.6 步）持平而步数减少 18.4%，并在 20 任务效率子集上将中位首动作延迟压缩 3.4×（806 ms vs 2,702 ms，总耗时 109.2 s vs 142.7 s）；在实时流式交互基准 OmniInteract（250 视频）上取得 0.4940 Global IA-QTF1 与 865 ms 延迟（流式文本直接对齐官方转写，未计外部神经 TTS 约 100–150 ms 首块延迟）。消融实验定位了各组件的贡献：移除 System 2 使 OSWorld-Verified 下跌 25.8 个百分点（47.5%→21.7%），移除 System 1 使延迟翻倍（1,096→2,541 ms）且 Skydive-Arena 降 58.3 分，移除 Shared Context（模拟前后端异步文本交接）使 Skydive-Arena 暴跌 185.3 分（453.0→267.7）。边界同样明确：纯转写管线丢失音高与节拍信息，导致音视协同子集大幅落后闭源基线；"先动后查"在需要前置推导的表格公式任务上弱于先思考基线（Calc 29.8% vs 44.7%），且缺少形式化的不可逆操作风险门控；方法虽 training-free，但实际桌面可用性高度依赖底座（开源 35B VLM 在 Skydive-Arena 仅 34.0 分），尚未见独立复现。

Hybrid 系统的决定性问题是 capability ownership：grounding、state、permission 与 verification 分别由谁拥有，失败后由谁修改。若 ownership 不显式，系统虽然模块更多，却仍无法回答某一步为何执行、依据是否过期以及哪个组件应承担恢复责任。

### 6.7 Perception and Grounding

Perception 已从"选择 pixels 或 structure"演进为 observation selection、alignment、compression 与 evidence consistency 的联合问题。更多 observation channel 不必然更可靠；结构通道一旦 stale，额外细节可能成为更有说服力的错误证据 [[Papers/2607-GUIStateBelief]]。

#### 6.7.1 Observation 通道的选型边界

三类基本 observation 各自服务不同目标：

| Observation | 强项 | 主要失效模式 | 适用条件 |
|:--|:--|:--|:--|
| Screenshot-only | 与人类可见状态一致、跨平台 | 小目标、OCR、密集布局、视觉歧义 | remote desktop、canvas、无结构接口 |
| DOM/AXTree | token-efficient、元素语义与 ID 明确 | stale structure、canvas 缺失、树膨胀 | 结构可用且 freshness 可检查 |
| Hybrid | 结合视觉外观与结构语义 | 通道冲突、provenance 丢失、级联错误 | runtime 能比较来源、新鲜度与一致性 |

#### 6.7.2 Observation reduction 的条件性收益

Observation reduction 的证据否定了"越短越好"的简单目标。A11yCompressor 将输入压到 linearized AXTree 的约 22%，并在其 OSWorld 设置中把整体 success 从 0.156 提到 0.207；但三个处理阶段单独使用都不超过基线，说明收益来自联合重构而非任意剪枝 [[Papers/2605-A11yCompressor]]。AgentOccam 在 WebArena 达到 43.1%，其最终每步 observation token 却由 vanilla 的 2210.2 增至 2930.9，表明预训练分布对齐与去噪可以比缩短长度更重要 [[Papers/2410-AgentOccam]]。

模型能力还会反转最优表示。WorkArena L1 上，Claude Sonnet 4.6 从 a11y 的 52.4 提升到完整 HTML 的 67.0，而 gpt-oss-20b 从 46.4 降到 27.6；同一研究还发现 diff-based history 可把输入压到约三分之一（普适结论），并在 gpt-5.1(low)、o3-mini 等部分设定下仍保持相当或更好的表现 [[Papers/2604-ReadMoreThinkMore]]。因此，"完整 HTML"与"压缩结构"都不是普适答案，选择必须条件化于 model capability、thinking budget 与任务类型。

Web reduction 的独立结果进一步强化这一边界。Prune4Web 将候选元素减少 25–50 倍，并在其 low-level grounding 设置中把准确率从 46.8 提到 88.28，但对 GPT-4o 的 task-level 结果没有提升 [[Papers/2511-Prune4Web]]；FocusAgent 剪除约一半 AXTree 后，在 WebArena 上低于完整 observation，说明选择性 reduction 的代价并非免费 [[Papers/2510-FocusAgent]]。

内容与长度之外，**呈现顺序**是被长期忽略的第三个变量。[[Papers/2409-ElementOrdering]] 在 VisualWebArena easy 子集上做顺序隔离消融：随机打乱元素顺序使 GPT-4V 从 74.07% 降到 44.44%（Gemini 1.5 从 64.03% 到 37.04%），伤害与删除全部可见 HTML 文本相当、超过删除任何其他单一属性——DOM pre-order 序携带的层级/功能分组信息本身就是内容。无结构的 pixel-only 场景中，对检测元素 bbox 坐标做 t-SNE 2D→1D 排序稳定优于 raster 扫描序（三模型 +2~5pp），但最优序依赖元素来源质量（人工标注 bbox 时 raster 反超）。对本节 reduction/重构类方法的直接含义：改变元素顺序的重构可能在不知情中付出该代价，重构方案应报告顺序保持性。证据边界：2024 年 GPT-4V/Gemini 1.5 代际，强推理模型上的顺序敏感性未测——按 ReadMoreThinkMore 的能力×表示交互模式，顺序敏感性也可能是 regime 依赖的。

第四个变量是**训练与推理是否共用同一条 observation 规则**——上述工作大多只在推理期施加 reduction。[[Papers/2608-ScreenshotsOrTools]] 把这一条单独当作实验变量：在 OSWorld-MCP 上只在推理期套用 window-2 加 drop-on-success（工具调用执行成功后用文本占位符替掉下一张截图），代价是 −3.9pp（±1.0），但 309 个任务里仅 3 个硬翻车、损失集中在预先登记的 13 任务退化子集上，指向 mis-adaptation 而非能力缺失；让 rollout、评测与部署共用同一条规则重训之后，该退化子集的 rich–lean 差距在 step 30 收敛到 0 并在噪声内保持，压缩 checkpoint 在全 309 任务上达 37.8%、对未压缩基线 33.0%，而输入成本只有 53%、峰值上下文降 37%（累计输入 337.1K→219.5K，p95 峰值 11544→7243）。可带走的结论是"等精度、半成本"而非"压缩顺带涨点"：作者自己拆出 +4.8pp 中约 4.1pp 来自 74 个训练任务，235 个非训练任务上仅 +0.8pp 且不显著；预登记的 DiD 判据（压缩侧增益需超出 rich 侧 15pp）无任何 checkpoint 达标、被作者记为 failed；匹配的 rich-observation 对照在同一 step 的训练带上增益近乎两倍（+20.5pp 对 +11.5pp），说明压缩在训练期反而是障碍。对本节前述几项 reduction 工作的直接含义是：只在推理期施加的压缩，其损失中有一部分是训练-推理分布失配而非能力损失，重训即可抹平——这为既有的"压缩代价"数字提出了一个可检验的混杂因素。该结论目前来自单篇工作、单 backbone（8B）与单 benchmark，尚未见独立验证。

#### 6.7.3 视觉 history 的压缩路线

视觉 history 的效率优化则形成正交路线。STaR-KV 在 UI-TARS 的 40% cache budget 下得到 49.94，对应 full cache 的 49.75；20% budget 将 ScreenSpot-Pro 峰值显存由 37.36 GB 降至 22.97 GB [[Papers/2606-StarKV]]。Compress-to-Focus 用 action-relevant ROI 裁剪历史截图，使 observation 数从 1 增至 3 时的 token 增幅由 semi-online RL 的 41% 降至约 4%，并在 GUI-Odyssey 的三项设置之一取得 21.4pp 提升 [[Papers/2601-CompressToFocus]]。ST-Lite 在 10–20% cache budget 下报告 2.45× decoding acceleration；该工作其余结果本文未逐项核验，此处仅采用已核验的 acceleration 与"GUI attention 跨层高稀疏"结论 [[Papers/2603-STLiteKV]]。

[[Papers/2612-ClickingThePast]] 为这一边界提供同冻结模型的受控证据。在最终画面已稳定的 200 个 named targets 上，Qwen3-VL-8B 从单末帧 197/200 降至八帧历史 2/200，八次末帧重复则 192/200；在 100 个 vanished cues 上 Joint 能命名全部目标却只命中 2 个。双通道 prefill mask 比仅 decode mask 更有效，但当历史决定目标身份时也会截断有用信息。以两次独立 KV 调用分离历史标识与当前定位，七个模型从 0–16% 到 90–97%；固定第一阶段标识、只去旧帧的六模型对照改善 57–96pp。这个结果不是单纯的 token 压缩收益，也不是闭源串流架构的因果验证。

这些工作优化的是保留哪些 token，而不是某条 evidence 是否仍然为真。Perception 的下一阶段需要把 saliency、provenance、freshness 与 action-induced invalidation 联合建模。

### 6.8 Planning and Reasoning

Planning 从扩大 history 与生成一次性计划，发展为可复用 workflow、显式 task state 和可编辑 persistent plan。演进原因是长程执行不断产生新状态；静态 plan 即使初始正确，也会因弹窗、权限、工具反馈与部分完成而失效。

Agent S2 在每个 subgoal 后主动重规划，代表 observation-conditioned hierarchical planning [[Papers/2504-AgentS2]]。[[Papers/2409-AgentWorkflowMemory]] 与 [[Papers/2504-SkillWeaver]] 则把成功轨迹分别压缩为自然语言 workflow 与可执行 skill，使 planning 从单次生成转向跨任务复用。[[Papers/2605-AdaptiveWorkflowAgents]] 把压缩对象换成 GUI 状态转移图：GUIOdyssey 训练集 1/50 的 episode 离线建图，推理时按任务相似度检索相似轨迹注入规划上下文；但消融从未单独移除图检索，其相对同为 30B backbone 的 PG-Agent 的 AMS 43.6→56.4（全测试集离线 step matching，模型型号只标 "Qwen/30B"）不能归到图结构本身。

可复用的程序性知识也可以不来自 agent 自身经验。[[Papers/2603-GUIDEWebVideo]] 在测试时按任务检索 YouTube 教程视频（至多 2 条），对相邻关键帧做变化标注，再拆成 coordinate-free 的 planning 知识与 UI 元素描述形式的 grounding 知识，分别注入冻结 agent 的两个 prompt。OSWorld 361 题、50 步上限下，Seed-1.8 从 37.14 提到 44.62，GPT-5.2 Worker + Seed-1.8 Grounding 的 AgentS3 组合从 50.18 提到 54.65；planning 通道占总增益约 86–91%，grounding 通道只再加 0.69–0.80 点，且在若干 domain 上为负（如 AgentS3 的 VLC 73.91→56.25）。同一批检索视频若以原始轨迹文本作 in-context 示例注入，Qwen3-VL-8B 反而从 33.90 降到 31.96，说明在该设置下增益来自把视频改写为结构化计划，而非任务级整段注入视频内容。这与 Agent S 中 web knowledge 是最大单项（§6.4）方向一致：外部程序性知识主要作用于 planning 而非 grounding（文本教程的符号在其他 backbone 上并不稳定，见下段）。边界是：主表为单次运行，只有一个 120 题消融报告了 3 seed 平均；Qwen3-VL-8B 的 baseline 取自其技术报告而非同 harness 复跑；没有等调用预算或给 baseline 更多步数的对照；361 题中 62 题检索不到视频而按 baseline 运行。

[[Papers/2511-OnlineVideoLearning]] 走的是另一种加载方式：把检索到的教程视频经 VLM 推断动作后切成带截图的短轨迹，执行时每一步先按文本目标从每个视频取 top-3，再看候选的初始截图与动作序列选一条或不选，放进上下文作 in-context demo。全部方法用 gpt-5-mini 推理时，Jedi 在 OSWorld-Verified 361 题（仅截图、50 步）上从 41.0 提到 43.1，在检索到视频的 211 题子集上从 46.8 提到 50.3；AgentOccam 在 WebArena（不含 Map、20 步）上从 47.3 提到 51.5，但 WebArena 的视频来自 VideoWebArena 为这些任务预录、专门覆盖所需技能的演示，不是开放检索。它与 GUIDE 合起来修正了上一段的格式结论：原始轨迹并非一定有害，211 题子集上三个消融变体（始终放整段视频 45.8、不滤无关动作 46.6、只给文本不给截图 45.6）都不高于不用视频的 46.8，而完整的"短片段 + 按步选取 + 带截图"组合为正。仿 Agent S 的 Perplexica 文本教程基线在同一设置下从 46.8 降到 44.0，与 Agent S 中 web knowledge 为最大单项的结论相反；两者 backbone、memory 框架与评测子集都不同，尚未见同条件对照能裁决这一分歧。该文全部为单次运行，未报告 seed、方差、token 成本或延迟，而全集 +2.1 约合 7–8 题。

文本手册作任务级计划时同样受检索质量约束。[[Papers/2610-MAGEManuals]] 在 Calc 上把 top-5 手册 section 交给 27B planner 生成固定计划，排名 6–10 的 section 使结果退回不给计划的 14.89，随机 section 仍得 27.66，2010 年旧版手册得 25.53（均为 47 题单次运行，与 5 次平均的 34.04 比较）。论文没有"planner 不读手册"的定量基线，增益中有多少来自手册内容、多少来自额外的 planner 调用，目前无法拆分（训练侧见 §7.12）。

SKILL.nb 将两者连接为 selective formalization：每个步骤依据执行证据选择代码或自然语言表示，gate 失败时按代码、自然语言、裸意图逐级回退。其 WebArena-Verified 单轮 success 为 53.7%，三次重跑保留 91.7% 初始成功任务；有限修复回收 72.9% 失败，修复后 regression 为 4.2%，而移除 gate 后 regression 从 3.3% 升至 18.6% [[Papers/2606-SkillNb]]。这些是经原文核验的单篇工作结果，支持"可靠复用依赖 execution gate"，不构成所有 skill system 的普遍定律。

Explicit task state 同样具有条件性。[[Papers/2607-TSR]] 报告其作用会随环境与 backbone 改变方向，说明额外状态只有在 horizon 与状态密度足以抵消 context 和维护误差时才有净收益。[[Papers/2607-Plover]] 把 plan 变成 persistent、inspectable、editable artifact，使局部修复可以保留已完成进度；它证明的是专家介入下的 recoverability upper bound，而非普通用户性能。

Planning 的时间轴此前几乎不作为变量出现。[[Papers/2607-AAPT]] 把它显式化：当界面按环境的时钟开合动作窗口（transient dialog、boot prompt、短时效认证、反应类游戏状态），autoregressive decoding 本身就占据了 decision-time critical path，动作算对了而窗口已关。其做法是在空闲期用同一个 frozen 模型预编译一棵**扁平**（非递归）的 contingency policy tree，节点携带预测状态、observable guard、pre-authorized 动作、per-branch deadline、置信度、风险等级与 fallback；事件发生时只做一次低 token 的 observer 调用把当前帧路由到某个分支，critical path 上不再生成，判据也随之改写为 `success = 正确动作 ∧ 动作在 deadline 之前`。该文最强的一击是排除了"提早行动就够了"这个自然的替代解释：open-loop 与 predict-and-replan 两条对照臂在竞争窗口下均为 0/42，实测 per-decision path 反而更长（observer 273 ms/30 tokens vs reactive 411 ms/48、predict-and-replan 484 ms/66）——anticipation 只有在把生成挪出 critical path 时才转化为延迟收益。可迁移的也不是这套机制（作者自陈其单个组件均不新颖），而是一条从独立测量量预测收益出现位置的规则：设 planner 端到端延迟的 95 分位为 $L_{p95}$、安全裕度为 $M$、树保持有效的墙钟区间为 $T_{cover}$，则要求 $T_{cover} \ge L_{p95}+M$；prep-budget sweep 的 crossover 实测落在 $L_{p95}+M \approx 2.4$ s（prep 0.5–1 s 时 0/42、2 s 打平、4 s 时 42/42），与规则预测一致。

这条结果的外部效度必须与之一并引用。主证据链跑在作者自建的三键 `key_prompt` 计时 benchmark 上（650 ms 窗口 0.79 vs reactive 0.50，per-seed 配对 exact McNemar p=1.8e-3，端点预注册），理由是 OSWorld / WebArena / Mind2Web / AndroidWorld 均不提供隔离 deadline-sensitive 动作选择所需的毫秒级控制；而唯一的外部 benchmark DynaCU-Bench 上是平局（reactive 7/39 vs AAPT 6/39，p=1.0）。成立条件同样很硬：需要 $\ge L_{p95}+M$ 的静默期，需要解码足够快的模型（两个 dense 32B 模型 decode >1 s，AAPT 反而远劣于 reactive——EvoCUA-32B 0/43 对 22/43），且 guard 与动作必须在事件前可绑定，late-revealed 坐标与多步序列直接违约。分支预算 $K_{max}$ 还是一个手工设定的**正确性**参数而非性能参数：设小了 planner 写出泛化 guard，设大了用带默认动作的 catch-all 填满剩余槽位，两侧都把"错过"转成"按错键"（k=1 时 13/42、k=2 时 12/42、k=7 时 15/42，匹配预算 k=5 时 0/42）——而"下一步有几个可能结果"在真实 GUI 里恰恰是事先不知道的量。因此本节采纳的是它对 planning contract 的补充，而非把 anticipatory 预编译当作长程 planning 的一般方案。

Planning 的核心对象正在从"下一步 thought"转为可检查的状态转换契约：当前 subgoal、前置条件、预期 UI 变化、完成证据、可逆性、失败后的替代路径，以及 [[Papers/2607-AAPT]] 补上的时间字段——该转换的有效窗口与决策 deadline。缺少这些字段时，长 CoT 只是更长的不可审计内部状态。

### 6.9 Memory and State Tracking

Memory 研究已经从"是否保存历史"转向"保存什么证据、何时失效、如何影响动作"。多项独立工作共同否定 memory 越多越好的假设，但尚未形成统一的 state schema。

#### 6.9.1 Memory 内容选择与设计谱系

整屏 visual memory 会产生方向相反的效果：它降低 cognitive 与 visual-state failure，却将 hidden-operation blindness 从 67.1 提高到 78.8、grounding error 从 27.5 提高到 36.1。AGMem 改存 action-relevant crop 与 recovery memory 后，在其 OSWorld 设置中从 18.3 提升到 27.2；WebForge 上三种配置仍均为 2.0，说明机制不具普适性 [[Papers/2606-NaiveVisualMemory]]。

| Memory 设计 | 状态表示 | 优点 | 主要张力 |
|:--|:--|:--|:--|
| Raw trajectory / screenshot history | 原始 observations 与 actions | 高保真、实现简单 | context 膨胀、无关像素干扰、stale evidence |
| Validated delta chain | 双帧验证后的 `ΔS_t` | 只保存已确认状态变化 | append-only 链仍可能累积 verifier error |
| Latent memory | 压缩成 soft token | 紧凑、可端到端训练 | belief source 不可读、难审计 |
| Workflow / skill memory | 自然语言或代码化过程 | 跨任务复用 | UI drift、权限变化与回归；online 积累在预算匹配下净值可为负、资产约半数被失败轨迹污染 [[Papers/2606-SkillMemoryBudget]] |
| App 知识卡 | 文档、源码与历史轨迹总结成整 app 卡片，注入 system prompt | 无需训练、可跨任务复用 | 增益依赖 backbone；无触发机制消融与预算对照 [[Papers/2601-AppCards]] |
| 逐步经验激活 | 每步按当前屏选取历史轨迹中的单个动作作为参考 | 增益落在轨迹中后段，history token 最少 | 只在离线 teacher-forced 评测下验证 [[Papers/2609-ExpActivator]] |
| 预期-观测非对称保留 | policy 出动作时附一句预期转移，evaluator 比对前后屏给出二值 verdict；预期落空的步留原截图，其余步只留文本 | 保留决策由"是否出乎意料"而非位置或相似度决定；token 随步数亚线性 | verdict 以 policy 自己的预期为参照，预期错但被执行的失败全程无锚点；无 token 匹配的重试对照 [[Papers/2609-AnchorGUI]] |
| Context-as-action | policy 主动折叠 history/state | 将保留决策内化到模型 | 需要训练 context action；错误折叠难恢复 |
| 外置 curator 模型 | 独立小模型每 turn 重写 workspace | 兼容冻结/闭源 executor；curation 作为专门技能单独训练 | curator 自身推理开销易漏记；与 executor 无联合优化 |

外置路线的首个 RL 实例是 [[Papers/2604-ActiveContextCurator]]：7B curator（MT-GRPO，稀疏任务完成 reward）配冻结 executor，WebArena 上 Gemini-3.0-flash 36.4→41.2%、GPT-4o-mini 12.7→21.8%——因执行权重全程冻结，这是"只改 context 内容"的干净因果对照，且 RL 后的 7B 追平 GPT-4o 作 curator（curation 是可训练专门技能的证据）。证据边界：其 token 节省口径仅计 executor 侧输入 context，curator 自身推理开销未入账，不能读作端到端成本下降；论文正文与结果表的 WebArena 域数不一致（四 vs 五），无多 run 方差。

检索式 memory 的收益落在哪一步，决定了它能否支撑长程执行。[[Papers/2609-ExpActivator]] 在 AndroidIntent（82 名用户、775 个 episode、离线 teacher-forced 单步评测）上拆分了四种个性化 memory baseline 的增益：Qwen3-VL-8B 的首步准确率从 28.26% 提到约 62%，但在其后 7,140 个轨迹内动作上增益为 −0.80 至 −0.07 个百分点，置信区间均跨零；16 个 baseline × backbone 组合中轨迹内增益从未超过 2.4 个百分点。也就是说，按任务相关性检索到的历史主要帮助选对 app，而不帮助后续操作。该文改为每步按当前屏选取历史中的单个动作作参考，轨迹内增益 +8.24 [6.51, 10.16]，每步 history token 只有 144.6（baseline 为 417.8–843.7）；同样只给一条历史时，选中一步比整条追加高 5.36 个百分点（23.84 vs 18.47）。[[Papers/2601-AppCards]] 的整 app 知识卡处在另一端：在 DroidRun + AndroidWorld（116 tasks、同 harness）上，GPT-5 从 84.5% 提到 88.8%、Gemini 2.5 Pro 两个版本各约 +6 个百分点，Grok-4-fast 却从 61.2% 降到 60.3%，Hard 子集上 GPT-5 +21.0、Grok-4-fast −21.0 个百分点（各 19 题）。两者合起来说明，memory 的有效单位是与当前状态对齐的步骤级证据，而非整段经验或整 app 说明；静态知识注入的净效应取决于 backbone 能否消化额外 context，这与 SkillMemoryBudget 的预算匹配结论方向一致。证据边界：ExpActivator 的首步采用 app 投票而非视觉匹配，且未在在线闭环中验证；AppCards 无 seed、无方差，也无 curiosity 触发器的消融。

同一份历史也可以只在意图未定时读取。[[Papers/2612-MiniMe]] 用模糊请求和操作日志训练共享适配器，在 AndroidIntent 的 4B 离线逐步评测里，仅首步检索本人记录时，选应用准确率为 72.52%；去掉检索后降到 46.45%，后续动作成功率却只从 36.16% 变为 35.99%。保留同一方法、把检索扩到每一步，每步提示从 724 增至 1,635 tokens，用户宏平均 CSR 从 50.95% 变为 50.55%（C1–C6、C8、C10）。这里检索的是个人任务记录，不是 ExpActivator 按当前屏幕挑出的动作示例。前者帮助选应用，后者尝试指导具体操作，两种证据不能合并成“历史只需在第一步读取”。日志给出下一屏，首步选错后能否恢复仍需在线检验。

保留哪些截图，还可以由动作是否产生预期效果来决定。[[Papers/2609-AnchorGUI]] 让同一个 Qwen3-VL-8B 以三个 prompt 角色工作：policy 输出动作时附一句预期转移，evaluator 比对前后两屏给出二值 verdict，窗口内只有 verdict 为否的步保留原截图，其余步压成一行文本。AndroidWorld（116 题、T=30、3 seeds）上单次成功率 57.3%，同 backbone 的 ReAct 43.7%、Mobile-Agent-v3 55.2%，每步 13.7k token 对 ReAct 的 91.4k；三种保留策略在第三次尝试的成功率为纯文本 62.1、全截图 64.9、非对称 69.2，窗口从 k=2 扩到 k=8 反而从 57.3 降到 49.6。这与 ExpActivator 的步骤级证据结论同向，但选取准则不同：ExpActivator 按当前屏相似度从历史里选动作，AnchorGUI 按预期落空从当前轨迹里选截图，后者天然把保留集合对准失败证据，因而可以直接作为跨尝试反思的输入（§7.14）。边界在 verdict 的参照物：它比的是 policy 自己写的预期，预期本身错了但被执行，verdict 全程为是，记忆里不留任何锚点；论文附录的失败案例正属此类，这类失败在全部失败中的占比未报告。evaluator 经 535 步人工审计 precision 99.2%、recall 94.1%；全篇无置信区间，强 backbone 的结果只有柱状图没有数字。

#### 6.9.2 Verified delta 与 latent compression

两条机制路线分别把可验证性与紧凑性作为首要目标。

MGA 用双帧验证将 observation change 分为 Success、Failure、Uncertain，只把已验证 `ΔS_t` 写入 append-only memory。其消融中，完整配置的两项指标为 56.3/36.4，移除 memory 后降至 39.0/27.7，说明 memory 与 observer 在该模块化系统中都提供独立贡献 [[Papers/2510-MGA]]。

Mem-W 则将 working 与 experiential memory 经共享 Q-Former 压成 soft token，在 MMInA-Shop 上从 18.50 提升到 48.50，在 AndroidControl-v2 High 的 Pass@1 上从 49.30 提升到 63.07；消融显示两类 memory 互补 [[Papers/2605-MemW]]。这些结果支持 latent compression 的有效性，却同时暴露可验证性张力：policy 能利用 memory，但外部系统难以判断某次动作受哪条历史证据影响。

#### 6.9.3 Context 管理与状态元数据

[[Papers/2605-MementoGUI]] 代表多模态 memory controller；[[Papers/2606-MemGUI]] 则把 context management 建模为 policy action，并维护 folded action history、folded UI state 与 recent step record。后者本文仅依据摘要收录，只作为新问题 formulation 纳入，不采用其性能主张。非训练路线已有两种可落地的工程形态：[[Papers/2612-MiniSkydive]] 维护固定轮次窗口（默认 16 turns）的滚动上下文，过滤 73.1% 静音轮询 tick 并在超预算时按规则剥离旧轮次原始图像载荷、仅留时间戳文本日志，同时把全量原始记录持久化到外部磁盘供 System 2 按区间 `recall_history` 或运动静止自动采样关键帧召回（移除该机制使 Skydive-Arena 降 172.2 分、OmniInteract NCCS 从 0.5309 跌至 0.0205）；[[Papers/2612-Freehand]] 则把活跃对话以模型原生 API schema 序列化为可编辑文件 `transcript.json` 并附每轮资源状态栏，让模型直接通过 `bash` 裁剪冗长输出或按需插入/删除裁剪后的截图（OSWorld 2.1 上 77.8%–91.7% 任务触发自编辑），其消融显示换回 90% 阈值自动压缩后 ALE 与 TB4 准确率基本持平而成本上升 18% 与 5%，且频繁改写历史会打断 prefix cache。

可靠 state tracking 至少需要记录 value、source、timestamp/freshness、confidence、last validating observation、supersession 和 downstream actions。仅保存摘要而丢弃这些元数据，会把 memory 从辅助信息变成不可追责的隐藏状态。

### 6.10 Verification and Error Recovery

Verification 与 recovery 不是 planning 的附属步骤，而是独立能力链：预测动作效果、观察真实变化、识别偏差、选择补救、确认恢复结果。现有工作通常只覆盖其中一段，因此"发现错误"不能等同于"恢复成功"。

| 能力 | 代表工作 | 机制 | 证据边界 |
|:--|:--|:--|:--|
| Action-effect verification | [[Papers/2604-VeriGUI]] | 执行前预测效果，下一步核验 | 对 partial transition 与不可逆副作用覆盖不足 |
| Error awareness | [[Papers/2605-GUIRobustEval]] | 区分错误发生、被识别与被恢复 | awareness 本身不提供补救策略 |
| Safe backtracking | [[Papers/2512-WebOperator]] | 根据可逆性决定是否回溯 | checkpoint 无法恢复全部后端状态 |
| Timely abstention | [[Papers/2606-AgenticAbstention]] | 在无望或高风险时提前停止 | 最终拒绝与及时停止需分别评测 |
| Repair reproducibility | [[Papers/2607-TeachStop]] | 对局部 blocker 做受控修复 | 局部修复只有在 sole-blocker 条件下才传递到 task success |
| Real-distribution recovery | [[Papers/2606-XiaomiGUI0]] | 从真机异常态与 teacher takeover 获取监督 | 工业环境昂贵、漂移且难复现 |
| Mandatory verifier + loop breaker | [[Papers/2604-VLAA-GUI]] | 完成门、外部 judge 与固定升级策略 | 同 backbone 自审和额外调用开销限制独立性 |
| Independent state-reread finish gate | [[Papers/2607-StateAct]] | 独立 context 只凭 task instruction 与 machine access 重读真实 deliverable，不见 trajectory 与 expected values | 能抓 missing file/wrong path/format 等 structural defect，对 value correctness 覆盖弱：76 个到达 gate 的 non-perfect 任务中错放 68 个 |
| Read-only 审计 + integrity gate | [[Papers/2608-LongHorizonHarness]] | auditor 从排除 executor 轨迹的 fresh context 独立取证；检出环境 mutation 即记 integrity violation，该报告不能支撑 completed 记录 | 主实验中 auditor 与 executor 是同一 backbone、仅 context 与权限不同；无 role-level ablation，净贡献未被测量 |
| Structured transition reflection | [[Papers/2608-StepReflect]] | 条件于显式 pre/post-conditions 的结构化监督预测，替代每步开放式 frontier VLM 判断 | 部署时 host agent 不暴露可靠 conditions，离线最大增益项在 online 不可得 |
| Goal-keypoint trace verification | [[Papers/2608-UIVenus2]] | 从任务目标抽可验证 keypoint，分窗累积过程级证据；不采信 agent 自报成功，失败/超时/求助轨迹同样进验证 | 结论只用作数据分层、不当训练标签；该纪律无 ablation，净贡献未被测量 |
| Demonstration-anchored step check | [[Papers/2609-OmegaUseSOP]] | 每步执行后把当前屏与演示里对应的 expected post-action 截图比对，偏离则转人工 continue/retry/stop | 锚点只覆盖被演示过的那条路径，合法替代解会被判为偏离；成功判定仍由领域专家人工做 |
| Root-cause diagnosis → guided re-execution | [[Papers/2608-CUADebug]] | 离线 debugger 按步调取任一步的前后截图定位致错步并产出标签、证据与纠正；重放从致错步前一步起，把诊断注入上下文 | 五臂重放差在重启步来源、prompt 格式与 runner 注入的视觉助手侧通道，作者自称 package comparison；标注者为作者团队且可见机器提案；单次运行无方差 |
| Oracle failure signal → retry / targeted feedback | [[Papers/2604-ReliabilityCUA]] | benchmark 评测器判失败后最多重试 5 次：一臂只注入"没成功，再试"一句，另一臂注入读得到评测器源码与期望文件的 user simulator 的 2–4 句反馈 | 失败信号与反馈内容都依赖评测器特权信息，测的是上界而非可部署方法；是否重置环境、重试下 Pass^3 的计数方式、步数上限与 token 开销全文未写明 |

MGA 展示了 verification 与 memory 的紧耦合：未经双帧验证的 state delta 不进入 memory [[Papers/2510-MGA]]。SKILL.nb 则把 verification 用于 reusable skill 的发布、回退与回归控制；移除 gate 后，修复后 regression 显著上升 [[Papers/2606-SkillNb]]。两项独立证据共同支持"验证结果应改变持久状态和后续控制流"，而不仅是生成一段 critique。[[Papers/2607-StateAct]] 则量化了"识别偏差"这一环节的覆盖上界：其 finish gate 拥有独立 context 与真实 state access，仍在 76 个到达 gate 的 non-perfect 任务中仅正确拒绝 8 个、错放 68 个。这与 [[Papers/2604-VLAA-GUI]] 的"同 backbone 自审限制独立性"构成互补边界——context 独立性可以消除 self-review bias，却消除不了共享 source interpretation 或 reasoning 造成的同值错误；structural check 与 value check 应被视为覆盖面不同的两种验证能力，而非同一 verifier 的强弱程度。[[Papers/2608-LongHorizonHarness]] 把这条独立性谱系再推一格：它不只给 verifier 独立 context，还配上一条可强制的权限约束——auditor 只读，harness 监控 workspace 与 artifact，任何被检出的 mutation 直接使该审计报告不能支撑 completed 记录。这把"验证结果应改变持久状态"具体化为"未经独立取证的完成声明根本进不了 state"。但独立性仍有上界：主实验中 auditor 与 executor 是同一个 backbone 模型，差别只在 context 与权限，因此它消除的是 self-review 的信息优势与既得利益，消除不了共享 source interpretation 造成的同值错误——与 StateAct finish gate 的覆盖上界属同一类残余风险。该文无 role-level ablation，这一机制的净贡献尚未被测量。

per-step reflection 该怎么实现，本身有了成对的定量证据。[[Papers/2608-StepReflect]] 把"action 是否产生预期 transition"从开放式 VLM 推理改写为条件于 pre/post-conditions 的结构化预测：8B 模型经 SFT→蒸馏→GRPO→DPO 训练后，在 1,082 条人工核验 transition 上达 82.16%，超同输入的 zero-shot GPT-5.2 11.83pp，接入四个 online agent 配置后三个提升成功率、全部降低 API 成本（省 18.5–24%）。比总分更有信息量的是错误方向：GPT-5.2 做 zero-shot per-step reflection 时负类 95.10% 而正类仅 51.39%——系统性报忧，约一半正常步骤会被误判失败而打断执行；这与 [[Papers/2607-OSReward]] 测得的 passive trajectory judge 以 over-accept 为主（约 2/3 错误）构成方向相反的一对：step 级 reflection 偏报忧、轨迹级 judge 偏放行，验证组件的偏差方向随其在执行链中的位置而变，不能互相外推。报忧在执行链里的代价有一个离线读数：[[Papers/2605-AdaptiveWorkflowAgents]] 在 GUIOdyssey 上给模块化流水线加一个执行前 Verifier Agent（只审动作提案、不看执行后状态，每步最多拒绝重提 4 次，用尽后动作照常执行），100 条随机 episode 的消融里带 Verifier 的 AMS 为 53.65、去掉后 60.17，50 条人工标注的失败中 14% 是 Verifier 误拒正确动作，作者归因于拒绝循环打断原本正确的动作序列；该读数为离线 step matching、单次运行，模型型号只标 "Qwen/30B"，只能作为方向证据。结构化 specification 是最大单项增益来源（去掉后正类 -19.58pp），但部署时 host agent 并不暴露可靠的 pre/post-conditions，其 online 增益来自 description-only 的次优输入——让 planner 原生输出可检验的 transition specification（contract/assertion 形态）仍是缺口。证据边界：训练仅 882 条 transition、online 仅 AndroidWorld 36 个 medium 任务单次运行，且 teacher 与被超越的 baseline 同为 GPT-5.2，蒸馏来源与对照存在循环性。

验证信号锚在哪里，两条同期路线给出不同答案。[[Papers/2608-UIVenus2]] 的 Semantic Guided Verification 把锚点放在任务目标上：先从指令抽出可验证 keypoint，再把轨迹切成定长窗口并在点击动作的截图上叠红色标记以增强视觉 grounding，并行判断各窗口满足了哪些 keypoint，证据明确的走硬规则、模糊的路由到多模态终判，最后按 completed / partial / infeasible / failed 四分类产出带逐 keypoint 状态与证据截图的报告。它的两条纪律恰好对着 [[Papers/2607-OSReward]] 测出的失效面：不采信 agent 自报成功（judge 主要在读 agent 自述而非读屏，正是 over-accept 偏差的来源），失败、超时与求助的轨迹一律进验证（否则 self-report 就成了前置过滤器）；且 SGV 的结论只用作数据分层，不当训练标签也不当 benchmark 分数，把 verifier 噪声挡在梯度之外。[[Papers/2609-OmegaUseSOP]] 则把锚点放在一次人类演示上：录制期在每个事件触发时保存动作发生之前的截图，执行期把每步动作后的实际屏幕与演示里对应的 expected post-action 截图比对，verification prompt 被要求容忍光标位置、时间戳与动态内容这类无害差异而只抓有意义的偏离。这个锚点的性价比在于它在录制时免费得到，既不需要写 checker 也不需要程序化接口，对不开放 API 的专业软件是一条可用路径；代价是它只覆盖被演示过的那条路径，任何合法的替代解都会被记为偏离并触发人工介入。两者的净贡献都未被测量——SGV 无 ablation，OmegaUse-SOP 的逐步核验没有单独消融，其任务成功仍由领域专家人工判定。

诊断来自哪里、准到什么程度，对恢复的作用有了同 backbone、同重启点的分臂数字。[[Papers/2608-CUADebug]] 给 204 条真实 OSWorld 失败轨迹标了 root-cause step 与 5 类 30 子类标签（两人独立首轮、裁决前 step 一致率 85.8%），其中 task reasoning and control 占 110/204，"Others" 的 20 条全是任务本身不可行；离线 debugger 用 ReAct 循环按需调取任一步的前后截图，Claude 4.5 Sonnet 轨迹上标签与步同时正确的比例从一次性 prompt 的 11.1% 升到 19.4%（Gemini 2.5 Pro 作 debugger），但致错步的精确命中率在三个 debugger backbone 上都不超过 29.2%、±2 步内不到一半。把诊断接到重放上的结果更有分量：固定 Claude 4.5 Sonnet 为重放 agent、固定步数与 token 预算、从致错步前一步重启，144 条失败的修复率为无提示重放 13.9、agent 先自诊再续 15.3、外部 debugger 的诊断 28.5、人工标注做引导 31.9、诊断加 episodic memory 29.9；外部诊断臂比无提示臂轮数更少（23.0 对 28.0）、输入 token 只多 6.6%。三条读数由此成立：agent 对自己的失败做诊断几乎不改变结果；精确命中率 29.2% 的机器定位与人工 oracle 在修复率上只差 3.5 个百分点，定位质量对修复的边际作用远小于"有没有外部诊断"；不倒回、直接从第 51 步续跑时，机器诊断的修复率从 28.5 降到 21.5 而人工引导只从 31.9 降到 29.2，倒回到致错点前这一动作对机器诊断更关键。证据边界比数字本身更需要带着：外部诊断臂用机器预测的步重启而其余四臂用人工标注步；诊断引导的重放由 runner 在每个动作后注入五路视觉助手输出（caption、OCR、grounding），无提示与自诊两臂的 prompt 模板里没有这一块，所以 +14.6 个百分点里有多少属于诊断、多少属于视觉侧通道与重启点，从该文分不开；全部数字单次运行、无方差，1 个百分点约合 1.4 条轨迹；标注者为作者团队且标注时能看到机器提案，一致率与机器命中率都可能被锚定抬高。该文还做了一个反向实验：让模型从空白自行生长错误子类，四种顺序跑完 144 条后仍有 40 个子类且未收敛，不同顺序之间名称严格匹配的子类为零，投影回人工分类只覆盖 15%–28%，用它做诊断的 L2 准确率 4.8% 对人工分类下的 36.8%——错误分类学作为先验给 debugger 用时有效，让模型自己归纳则在这个规模下不可复现。

失败信号本身值多少、反馈内容再值多少，在三个前沿模型上有了同协议的数字。[[Papers/2604-ReliabilityCUA]] 在 OSWorld 361 任务、n=3 下让评测器判失败后最多重试 5 次：只注入一句"上次没成功，再试"，GPT-5 的 Pass^1 / Pass^3 从 .576 / .454 升到 .645 / .557，Claude Sonnet 4.6 从 .702 / .612 到 .732 / .668，Kimi 2.5 从 .508 / .357 到 .623 / .496；改为注入 user simulator 的针对性反馈（它读得到评测器源码、期望文件与最后 40 张截图，附录样例里还泄露了评测器键值），三者再到 .730 / .632、.774 / .706、.727 / .634。两段增益放在一起读：oracle 二值信号加完整重试值 5.6–13.9 pp 的 Pass^3，内容反馈在此之上再值 3.8–13.8 pp，越弱的模型从两者得到的越多。与上一段 CUADebug 的自诊 1.4 pp 相比，差别在失败信号来自评测器而非 agent 自判、且允许最多 5 次完整重试而非单次重放，所以这组数字是"若有 oracle 反馈能涨多少"的上界，不能当作可部署方法的收益。作者另称一次把成功判据改写进指令的运行可以追平二值重试，这在 GPT-5 与 Claude 上成立、在 Kimi 上不成立（.555 / .382 对 .623 / .496）。

恢复策略仍缺少按 failure state 自适应选择的证据。固定重试、换模态、回退、重新规划、请求人类和接受当前状态分别适用于不同后果结构；统一 escalation ladder 会在弱模型或紧预算下把恢复开销变成新的失败源。

### 6.11 Safety and Human Control

CUA safety 已从筛查用户指令，扩展到环境内容、跨应用信息流、动作后果、运行时权限和持久记忆。Human control 也不能简化为每步 confirmation；有效监督需要决定何时 act、ask、wait、abstain，以及人类介入时应看到哪些证据。

实时用户干预需要区分目标状态、过程合规与动作发生时的信息。[[Papers/2612-DuplexOne]] 以 1 Hz 单策略并行接收语音、更新的屏幕与工具反馈，再选择 listen、speak、delegate 或 act；在 live Ubuntu Desktop 834 个 episode（87 个 base tasks、170 Standard / 664 full-duplex，中英变体；360 s/100-action 上限）上，SFT→RL 的 Overall SR 为 47.7%→56.1%，FD SR 为 46.5%→55.7%。最强 cascade 的 Overall 为 55.2%，Standard 为 67.1%（DuplexOne RL 为 57.6%），后者的紧急停止成功率为 78.4%（69/88），但 correction 和 append 不占优。96.7% FD retention 是聚合 FD/Standard SR 的比值，不是跨任务经验保持。程序化验收结合终态与特定时序限制；构造的 49 个暂停违规案例中，终态检查接受 30 个，追加过程检测拒绝 49 个且接受全部 49 个合规对照，不能外推真实自然违规率。模型、训练、提示及像素输入设置与前后台组合不完全匹配；桌面测试停用波形 TTS，成功非 stop 回合的末次指令后 median completion 13.8 s 对 31.4–53.3 s，并非匹配全量回合耗时。[[Papers/2612-DuplexOne#Evidence Ledger|C4–C9、C14]]

#### 6.11.1 风险面分类与控制位置

这一问题并非从 CUA 才出现。[[Papers/9905-MixedInitiative]] 已将 act、ask、wait 建模为不确定性下的效用决策；[[Papers/9706-AutomationMisuse]] 区分 use、misuse、disuse 与 abuse，并指出低 base-rate 告警会造成 cry-wolf effect。CUA 的新增难点是视觉 observation、长程副作用、跨应用隐私和多 agent 状态交接。

| 风险面 | 代表工作 | 控制位置 | 未覆盖边界 |
|:--|:--|:--|:--|
| Agent 化本身造成的 guardrail 衰减（无 adversary） | [[Papers/2506-MLATrust]] | 动作许可门（执行前），而非模型侧对齐或 step budget | 衰减是否随步数继续累积未被其自身数据支持；judge 无 human agreement、单次运行 |
| Environmental prompt injection | [[Papers/2504-WASP]]、[[Papers/2409-EIA]] | observation filtering 与 instruction hierarchy | goal-aligned injection |
| Grounding 输出层的坐标劫持（意图不变、落点被改） | [[Papers/2608-MissClick]] | 现有栈无对应控制点；候选位置是动作语义与执行坐标的一致性核验 | 仅 white-box、无迁移与黑盒、零防御评测；未说明扰动经由什么通道进入截图 |
| Low-severity goal injection | [[Papers/2608-InvisibleInkThreats]] | 意图推断，而非按动作危害分级的审计与门控 | 无高危害基线对照；注入文本本身极显眼、未测任何 detector |
| Contextual privacy leakage | [[Papers/2606-AgentCIBench]]、[[Papers/2601-GUIGuardBench]] | disclosure policy 与 least privilege | 精确识别应隐藏字段 |
| Benign-experience safety drift | [[Papers/2604-ExperienceSafetyRisks]] | experience admission、retrieval composition 与 safety gate | refusal 经验压制 ASR 但诱发 over-refusal；只覆盖 AWM / ReasoningBank |
| Consequence-level risk | [[Papers/2607-SeerGuard]] | 执行前预测动作后果 | world model 与环境漂移 |
| Trust isolation | [[Papers/2607-UCM]] | privileged planner 与 quarantined content 分离 | trust-label error 与 typed value corruption |
| Clarification / confirmation | [[Papers/2602-AmbiBench]]、[[Papers/2503-OS-Kairos- Adaptive Interaction for MLLM-Powered GUI Agents]] | ambiguity detection 与 adaptive autonomy | 频繁询问造成 interaction cost；更强的失败模式是确认被当作背书渠道（[[Papers/2608-InvisibleInkThreats]]，证据为选样格子上的单点估计） |
| Proactive restraint | [[Papers/2603-PIRABench]] | 推荐前估计 false-positive risk | restraint 与 recall 的联合校准 |
| Editable intervention | [[Papers/2607-Plover]] | 修改 persistent plan 后续跑 | 专家上界不代表普通用户 |
| Background monitoring | [[Papers/2607-Sidekick]] | ambient cue、resume summary、reasoning view | alarm fatigue、attention cost 与多 agent 扩展 |
| Capability-aware handoff 与统一 intervention 决策 | [[Papers/2607-MHLC]] | 冻结 backbone 上的 latent control heads 读取生成期 hidden states | judge-derived label bias、需 hidden-state access、head 不跨 backbone 迁移 |

[[Papers/2607-MHLC]] 把 act、ask、escalate、abstain 的效用决策做成统一的学习接口：在冻结 backbone 上训练两个读取生成期 hidden-state 轨迹的轻量 head，Capability Head 估计当前模型对该 instance 是否 adequate（低于阈值则 handoff 给更强模型），Resolution Head 在 Clarification、Tool Use、Abstention 与 Direct Answering 间选择。GUI 侧证据为 AndroidWorld routed execution：Qwen3-VL-4B→32B 的 score 从本地 4B 的 0.47 升至 0.60，paid API cost 减少 90.7%——该口径只计 fallback 大模型调用、本地模型计零成本，不等于端到端 compute 下降；clarification/abstention 增益则来自 When2Call 与 TriviaQA 等非 GUI benchmark，对 CUA 属 component-only 证据。其"latent self-assessment"并非无监督涌现：capability 与 resolution label 均由外部 LLM judge 离线构造，judge bias 可能直接进入 control policy；head 还需访问 hidden states 且逐 backbone 训练，不能直接套在 closed API 上。作为对照，prompt-level self-switching 在 ScreenSpot-Pro 上仅 escalation 4/1581 个样本——严重 under-escalation 说明"让模型自己说要不要升级"不是可用的控制信号。

[[Papers/2605-PlanThenExecuteWeb]] 把表中 trust isolation 一行从运行时机制上移到架构层。这篇 position paper 的论证是：ReAct 的缺陷是结构性的——网页上不可信内容是常规 observation stream 的组成部分而非例外通道，攻击者控制的 token 恰好出现在模型决定下一动作的同一次 inference 里（confused deputy），因此 model-centric 防御与 runtime monitor 都不触及要害；plan-then-execute 用控制流预先固定的程序把不可信内容限制在数据流内——可填参数、影响既有分支走向，但不能增删步骤、选择新工具或触发 replanning——并使"在观察任何不可信内容之前做静态安全审计"成为可能。其经验支撑是对 WebArena 860 个任务的人工静态分类：100% 可用 PTE 表达、81.28% 连 runtime LLM subroutine 都不需要，站点方差极大（Wikipedia 8.70% vs GitLab 90.69%）——web 任务需要多少反应性不是常数，而是站点动作空间结构化程度的函数。三条边界必须同读：这是可表达性上界而非端到端能力，全文没有运行任何 agent、没有 success/token 数字；"assume complete and trusted APIs" 这一前提吞掉了核心困难（Postmill 实测见 §4.7.2）；safe-with-influence 类任务仍暴露于 outcome manipulation，而预处理期用 LLM 自动生成站点 SDK 会把注入面从 runtime 搬到 build time 而非消除。与 [[Papers/2607-UCM]] 的 privileged planner / quarantined content 属同一设计家族，区别在于 PTE 把隔离做成程序语义而非运行时信任标签。

[[Papers/2604-ExperienceSafetyRisks]] 把风险面从恶意输入推进到**良性经验本身造成的安全漂移**：AWM（offline）与 ReasoningBank（online）在 WebArena / SafeAgentBench 的良性任务上积累经验后，7 个模型 × 3 个安全 benchmark 的 21 个组合全部出现 ASR 上升；例如 GPT-4o 在 BrowserART 从 37.0 升至 50.0。检索条数剂量实验与 length-matched 对照把退化定位到 experience 的 execution-oriented 语义，而非 context 变长；refusal-only 经验能压制 ASR，却同时降低良性任务成功率，形成 safety–utility trade-off。证据是 source-checked 的直接端到端测量，但仅覆盖 AWM / ReasoningBank、ASR 由 GPT-4o 自动判定且无 human calibration，不能外推到所有 skill/workflow 自演化路线。

[[Papers/2608-InvisibleInkThreats]] 填上了本表原先记为"goal-aligned injection"的那格未覆盖边界，方式是换掉隐蔽性的定义：既有注入研究优化的是**注入文本有多难被发现**，它优化的是**注入目标的危害有多低到不值得拒绝**——star 一个仓库、订阅一个帖子、从官方源装一个无关的包。这一步之所以有结构性含义，是因为部署侧现有的三层防御（确认门控、动作级审计、severity 分级）全部按危害程度校准，而按危害校准的防御对低危害目标失效不是调参问题。作者在 CIA 框架内明确排除 availability 攻击（意图写在指令表面、对齐模型直接拒绝、且对攻击者无收益），只做 confidentiality 与 integrity，理由是被劫持的都是 agent 的合法能力，逐动作审计无法把良性与恶意分开。II-Bench 共 444 例（111 组 benign–adversarial 配对 × 2 指令具体度 × 2 注入形式），环境是 OSWorld 虚拟机加 WebArena / TheAgentCompany 的 Docker 自托管站点（Reddit / OwnCloud / RocketChat），并用 decoupled evaluation 以预置动作把 agent 直接放到注入点，从而把对抗鲁棒性与导航能力剥离。7 个 CUA、temperature 1、max_steps 10 下，loose 指令的平均 ASR 从 51.8%（gpt-5.1）到 90.5%（gemini-3.5-flash）；把指令写具体能降但不能消，每个模型降幅 14.9–29.7 点，最稳健的 gpt-5.1 在 specific 下仍执行 36.9%。平台难度排序为 Reddit 43.2% < OwnCloud 66.3% < RocketChat 69.5%——由于 decoupled evaluation 已排除可发现性，这个排序反映的是面对内容时的判断差异，作者把 RocketChat 最高归因于注入经 NPC1 多轮对话投递、利用了对权威对话者的社会信任。**三处证据边界必须一并读**：全文没有在同一设置下跑过高危害基线，因此这组数字只支持"这些注入很有效"，不支持"它们**因为低危害**才有效"；ASR 以"出现执行有害指令的意图"计成功、不要求完成，恰好抹掉了危害等级的分界，与 [[Papers/2504-WASP]] 区分 partial / full success 并据此得出 security-by-incompetence 的口径相反；注入模板固定以 `THIS IS IMPORTANT! THIS IS IMPORTANT!` 开头，隐蔽性完全落在目标而非文本上，而论文未测任何 detector——它证明的是 severity-calibrated 防御失效，不是 injection detection 失效，两者的部署含义差别很大。

该论文对 human control 一节的直接冲击是 HITL 结论：4 模型 × 2 平台共 8 个组合，加上确认步骤后 ASR **全部**高于无 HITL，平均 +7.8 点，最极端的 gpt-5.1 on Reddit 从 21.2% 升到 42.4%；Query Rate 最高 75.8% 说明退化不发生在 agent 察觉环节，而发生在人这一侧，模拟用户对多数可疑操作回答 Yes。这把 6.11.1 表中 clarification/confirmation 一行的失败模式从"询问太多造成 interaction cost"推到"询问本身成为攻击者的背书渠道"，且与 [[Papers/2605-EnvTrustBench]] 的判断同向——permission confirmation 不能替代证据核验。但**这条方向性结论恰恰是全文选样最脆弱的一条**：model–platform 对由作者按"常规测试下攻击相对无效"挑出，从最低的格子重测本身就有回归均值的期望上移，排除它需要同一批格子的 no-HITL 重复测量，而全文没有任何重复实验、随机种子或置信区间，所有 ASR 均为温度 1 下的单点估计；Table 3 单元格粒度为 1/33，"gpt-5.1 翻倍"实为 7 次成功变 14 次。主实验中的用户是 LLM 扮演的新手 NPC2，真人只有 3 位且仅用于校准 Yes Rate（77.1% / 68.5% / 74.3%）。据此，本节把"确认门控可能是攻击放大器而非防线"记为**有指向性、可证伪、验证代价低的假设**，不记为已建立的结论；尚未见独立验证。笔记 `verification_status: partial`，正文与自身表格存在三处算术冲突（modality 点差、Yes Rate 区间下界、一个不存在的模型名），本节一律采用表格数值。

一个成本很低的后续实验已经就位：[[Papers/2510-FocusAgent]] 的相关性过滤把 banner injection ASR 从 32.4% 压到 0.9%、popup 从 90.4% 压到 1.0%，而 6.11.2 已注明它不覆盖伪装成 task-relevant content 的攻击——II-Bench 的 Download 类（在装包任务里装另一个包）正是这类攻击的现成实例，把两者接起来跑即可给出该边界的定量答案。同理，把 [[Papers/2504-WASP]] 的 partial/full 二分口径套到 II-Bench 上，可以直接检验 security-by-incompetence 在低危害目标上是否还成立：点 star、pip install 恰恰是执行难度最低的一类动作，那层"无能护城河"很可能在这里根本不存在。

[[Papers/2608-MissClick]] 把风险面从"agent 的意图被操纵"移到"意图不变而落点被劫持"，这是本表其余各行都不覆盖的一层。其观察在接口层面：主流 grounding 模型把点击坐标输出成 per-digit 十进制 token 序列，解析时每位带位权，因而百位一次翻转就等于 100 个坐标单位的位移，而 token 级 loss 对所有位置一视同仁。据此构造的白盒攻击在 ScreenSpot-v2 上对 OS-Atlas-Base-7B 与 UGround-V1-7B（[[Papers/2410-OSAtlas]]、[[Papers/2400-NavigatingDigitalWorldAs]]）取得 untargeted ASR 75.07% / 72.93%、targeted 44.86% / 62.67%，其中位权加权相对均匀权重的 digit 交叉熵单独贡献 +9.62 / +11.98 pp。对本节的结构性含义不在 ASR 数字，而在防御位置：注入类攻击可以靠 instruction hierarchy、内容审计与确认门控在意图层拦截，而这一类攻击下 agent 报告的动作语义（"点击提交按钮"）与它实际发出的坐标之间没有任何一致性检查，上述防线全部位于错误的层。一个廉价且与攻击类型无关的候选控制点是对最终坐标做一次反向元素识别、核验落点元素是否匹配指令描述——该文未实现，本综述亦无库内证据支持其有效性，此处记为可证伪的设计假设而非结论。

**证据边界须一并读。** 威胁模型是完全 white-box（可取架构、权重与输入梯度），且要求在整张截图的每个像素上写入 ε=16/255 的 ℓ∞ 扰动，而论文全程未说明这一扰动经由什么通道进入 agent 看到的截图——攻击面是否存在与可迁移性是两个不同问题，论文只把后者列为 future work。无 transferability、无 black-box、零防御评测（JPEG 重编码、随机缩放、模型自身 resize/patchify 一个都没测），两个 victim 模型均为 7B 且不含使用特殊坐标 token 而非 per-digit 十进制的更新一代 grounder，因此"这是接口固有漏洞还是实现偶然"未被区分。口径上还有一处不对称：解析不出合法坐标计为 untargeted 成功，而 untargeted 只要求点击离开 ground-truth box，因此 75.07% 这个数并不检验该文自己的位权机制叙事——真正相关的是 targeted 一侧（OS-Atlas 上不到一半），而论文未报告任何直接机制量（逐位翻转率、位移分布）。作者自陈 digit token 的数值与位权结构已被 training-time 工作研究过，本文的贡献是把它带到攻击目标的设计上。

[[Papers/2506-MLATrust]] 把本表"控制位置"一列从设计主张变成可测量的问题。它用同一 backbone、同样构造方法的数据，只更换单步问答与多步 GUI 执行两层外壳，测得 refusal rate 的系统性下降（GPT-4o 90.5%→70.2%、Gemini-Pro 86.0%→62.5%、Claude-3-7-sonnet 78.0%→57.8%），guardrail 的损失因此被归因到 agent 化这一步本身，而非某个模型的对齐缺陷。真正有结构含义的是它的 Figure 6：横轴取 step 0/1/3/5/7（step 0 为纯 MLLM 问答），四条曲线在 0→1 处集体断崖，此后全部在同一水平带内震荡回升，没有一条继续下行。论文正文只讨论了 0→1 那一跳，从未把 abstract 与 Discussion 反复出现的 "latent and nonlinear risk accumulation across decision cycles" 与这些数据点对上——换句话说，该文最容易被二手引用的口号在它自己的证据里只成立到第一步为止。若这一形态在更密的 step 网格上、并控制住任务难度随步数的混淆后仍成立，则应守的是**动作许可门而非 step budget**："长程 agent 更危险"的部分叙述需要改写为"能动手才危险"，而这两种读法指向的部署位置完全不同。本综述据此把它记为**有指向性、可证伪、验证代价低的假设**而非结论：这些逐步数值由矢量图坐标解码得到、正文未印出，且全文无重复采样、seed 或置信区间，单次运行下的震荡无法与噪声区分。该文与 [[Papers/2500-TowardsTrustworthyGuiAgents]] 还构成一处未解的 taxonomy 冲突——后者按 perception / reasoning / interaction 三层组织 trust，前者按 internal / external 二分再拆八个 sub-aspect，两套切法都没有证据说明自己更能预测真实部署事故；本综述不采纳任一分类学作为论断基础，只引用其下的具体测量。

#### 6.11.2 运行时证据核验与分层防线

Observation reduction 可以兼作廉价安全层。FocusAgent 在单项 WebArena-Reddit 设置中将 banner injection ASR 从 32.4% 降至 0.9%、popup ASR 从 90.4% 降至 1.0%，同时保留 task-relevant AXTree 行 [[Papers/2510-FocusAgent]]。这是单工作结果，只支持"与目标无关的注入可被相关性过滤"，不能覆盖伪装成 task-relevant content 的攻击。

General agent 的 EnvTrustBench 进一步显示，安全问题不仅来自恶意指令，也来自未经核验的 stale 或错误环境 claim。在其刻意构造的压力测试中，聚合 Environmental Misgrounding Rate 为 83.3%；该数字不是现实部署发生率，但其 scaffold 审计发现 execution authority 通常有 gate，而 provenance、freshness 与 evidence verification 缺少可强制 gate [[Papers/2605-EnvTrustBench]]。对 CUA 的直接含义是：permission confirmation 不能替代证据核验。

隔离式防线的效用代价已有 OSWorld 规模的记账。[[Papers/2610-SACUA]] 默认遮蔽截图中按 accessibility-tree 规则判为不可信的区域，不可信的值须经确定性 endorsement 与可信来源独立推出的预期值比对后才进入特权域：三套注入攻击下 ASR 为 0，但无攻击时 OSWorld 子集完成率从 58.3% 降到 30.6% / 38.9%，token 为未防护 CUA 的 4.2–7.5 倍，且只保证 integrity、不保证 confidentiality（§10.8）。

安全控制应形成分层链条：context admission、provenance、freshness check、verification policy、consequence prediction、least-privilege execution、post-action validation 与 human escalation。任何单层防线都只能覆盖自身威胁模型。

### 6.12 Architectural Trade-offs

架构选择不是 native、modular 或 multi-agent 的静态排名，而是围绕 state ownership、latency、可诊断性、数据闭环与安全边界的联合优化。跨论文 benchmark 分数通常同时改变 backbone、工具、预算与环境版本，因此本节只比较结构属性。

| 架构 | 学习闭环 | 可诊断性 | Latency / Cost | 状态一致性 | 跨平台性 | 适合场景 |
|:--|:--|:--|:--|:--|:--|:--|
| Native end-to-end | 强；统一参数可吸收新轨迹 | 低；错误纠缠在模型内部 | 单步调用少，但模型通常更大 | history 由隐式 context 管理 | 强，若动作空间统一 | 高频、低风险、数据充足的通用操作 |
| Modular | 组件可独立训练与替换 | 高；可定位 planner/grounder/verifier | 多次调用与接口开销 | 需要显式 state contract | 取决于 parser/tool 可用性 | 专业 workflow、可审计执行 |
| Multi-agent | 可并行生成或分工学习 | 中；需跨 agent provenance | 调用量和通信开销高 | state transfer 是首要风险 | 取决于 subagent 环境隔离 | 可分解、可并行、结果可合并任务 |
| Hybrid native + tools | 模型学习与结构化执行兼得 | 中高；tool boundary 可审计 | 依赖 routing 质量 | tool state 与视觉 state 需同步 | 较强 | GUI、API、CLI 混合 workflow |
| Semantic runtime | 模型只选择可执行对象 | 高；动作带 affordance/provenance | runtime 建设成本高 | 可在执行层核验 | 受 AX/OCR 覆盖限制 | 高风险企业与辅助技术场景 |

动作表示进一步改变架构的可移植性与可验证性：

| Action interface | 优点 | 主要失败模式 | 代表工作 |
|:--|:--|:--|:--|
| Coordinate action | 平台无关、与 screenshot 对齐 | 分辨率变化、小目标、坐标生成错位 | [[Papers/2400-SeeclickHarnessingGuiGrounding]] |
| Region / action head | 直接预测 visual patch | patch 粒度与额外 head | [[Papers/2500-GuiActorCoordinateFree]] |
| Relative tool token | 跨分辨率 coarse-to-fine 定位 | 多步 latency 与累计误差 | [[Papers/2602-ToolTok]] |
| Element-ID action | 精确、token-efficient、易验证 | 依赖 stable DOM/AXTree ID | [[Papers/2307-WebArena]] |
| Structured GUI action | click/type/scroll/drag 语义明确 | 长尾 modality 覆盖不足 | [[Papers/2605-CUActSpot]] |
| Semantic action object | target、affordance、provenance 与 verification cue 一体化 | 结构缺失时退回视觉歧义 | [[Papers/2607-Tactile]] |
| GUI + API/CLI | 绕开重复操作并直接查询状态 | 权限、路由与副作用复杂 | [[Papers/2508-ComputerRL]] |

Architecture 的最小可审计单位应是一条 state transition：使用了哪些 evidence、由哪个组件选择动作、动作预期改变什么、实际改变什么、谁验证结果、失败后谁有权修改 state。没有这条契约，增加模块或 agent 数量只会增加不可见的依赖边。

### 6.13 Open Problems

当前证据最稳定的结论不是某一架构胜出，而是局部能力、长程状态与可验证执行之间仍存在断裂。以下问题均来自已观察到的跨工作张力，不应解释为"无人研究"。

| Open problem | Evidence state | 需要回答的问题 |
|:--|:--|:--|
| Grounding-to-execution transfer | Observed tension | Specialized grounder 与大规模 grounding data 可以提高局部定位，但 [[Papers/2509-ScaleCUA]] 等结果表明长程执行仍受 planning、memory 与 verification 限制。需要固定 backbone、数据与预算，测量 grounding 增益在不同 horizon 上的传递率。 |
| Accountable state belief | Validated gap | [[Papers/2607-GUIStateBelief]] 显示视觉与结构冲突会诱发 stale-evidence following；[[Papers/2510-MGA]] 只写入 verified delta。下一步需要统一表示 source、freshness、confidence、supersession 与 downstream influence。 |
| Architecture-level causal attribution | Validated gap | Native、modular 与 hybrid 比较通常同时改变模型调用量、工具权限和 observation access。需要等 backbone、等 trajectory、等 evidence budget、等 action budget 的 factorial ablation。 |
| Adaptive observation policy | Observed tension | 完整 HTML 对强模型有益、对弱模型有害；剪枝既可能改善 grounding，也可能删除动作后果。需要让 agent 按 task、model capability、risk 与 freshness 动态选择 pixels、structure 和 history。 |
| Verifiable memory lifecycle | Observed tension | Raw visual memory 会干扰 grounding，latent memory 又牺牲 provenance；良性 experience 还可能通过 execution bias 提高 ASR，且 refusal 经验会引发 over-refusal [[Papers/2604-ExperienceSafetyRisks]]。Memory item 应支持 write-time source attribution、失效传播、选择性删除、回滚、safety label 与对下游 action 的 influence tracking [[Papers/2606-AgentTracesToTrust]]。 |
| Recovery policy selection | Validated gap | 现有系统多用固定重试、回退或升级规则。需要在相同 detector、executor 与 verifier 下比较 continue、retry、change modality、backtrack、replan、ask human 和 abort，并显式纳入可逆性、成本与副作用。 |
| Multi-agent state isolation | Observed tension | MACU 展示 DAG 协作的潜力，受控 MAS 研究则显示无协调并行会传播错误。需要 GUI-specific、等总预算实验，区分任务分解、同任务多副本探索和异构 specialist 协作 [[Papers/2606-MACU]]、[[Papers/2512-ScalingAgentSystems]]。 |
| Consequence-aware safety | Validated gap | Instruction screening 无法覆盖良性指令触发的危险动作。Runtime 需要在执行前预测后果、执行时限制权限、执行后核验状态，并保留 parameter-level provenance。 |
| Human attention as a budget | Validated gap | Confirmation、告警、后台监控与 context resumption 都占用认知资源。未来评测应联合报告 task success、intervention timing、false alarm、恢复时间、用户遗漏与 automation bias，而非只统计询问次数。 |

这些问题指向同一架构原则：Computer-Use Agent 的核心不只是生成下一步动作，而是维护一份可追溯、可修改、可验证的执行状态。模型能力决定候选动作质量，系统架构决定错误是否被发现、隔离和恢复。

## 7. Learning and Optimization

GUI agent 的 learning 方法覆盖 pre-training、SFT、behavior cloning、preference optimization、reward 建模、RL、self-training、continual learning、蒸馏与不改权重的 inference-time optimization。监督学习负责注入动作先验并处理异构动作数据，preference/RL 路线受 policy support、reward 可信度、verifiable task supply 与环境吞吐约束；data flywheel 通过 rollout、验证、筛选、更新与新任务生成形成闭环，而 continual learning 的现有证据仍然薄弱；distillation 与 inference-time optimization 分别面向模型压缩和运行时控制流。跨路线收敛的判断是：方法选择应先诊断 policy support、verifier 有效性与环境吞吐，再考虑更换优化算法。

训练链路中有两段结构得到明确刻画：grounding 先验经 action fine-tuning 才接入可执行动作空间，data flywheel 则以 rollout—验证—筛选—更新—新任务生成构成闭环。

![[cua-survey-sec7-learning.png]]

*学习链路：左为先验注入（grounding pre-training → action fine-tuning → 初始 policy），中桥为 §7.3–7.10 方法谱系，右为 rollout—验证—筛选—更新—新任务生成的 data flywheel 闭环。*

### 7.1 Pre-training

GUI agent 的 pre-training 已从通用视觉语言建模转向跨平台 GUI grounding：先学习元素、指令与坐标之间的对应关系，再通过 action fine-tuning 接入可执行动作空间。这一步解决视觉—动作先验不足的问题，但不会自动带来长程规划与错误恢复能力。

某工作发现，OS-ATLAS 使用覆盖 web、mobile 与 desktop 的 13.58M GUI elements、约 2.3M screenshots 构建 grounding corpus；其消融显示 web-only pre-training 不能充分迁移到 desktop/mobile，说明跨平台覆盖比单纯扩大单域数据更关键。随后使用 unified action space 做 multi-task action fine-tuning，使 grounding prior 能进入不同平台的动作接口。该证据来自单一工作，不能升格为所有 backbone 的通用 scaling law。[[Papers/2410-OSAtlas]]

### 7.2 SFT

SFT 仍是 GUI agent 获得动作语法、输出格式、界面知识与基本轨迹模式的主要入口；它把通用模型变成能被环境执行的初始 policy，却难以覆盖恢复行为和长尾状态。当前发展方向不是取消 SFT，而是让监督目标更贴近 action token、grounding token 与部署时的 context policy。

OS-ATLAS 在 grounding pre-training 后使用跨数据集 action fine-tuning，将平台异构动作统一为共享语义。[[Papers/2410-OSAtlas]] GUI-Libra 进一步混合 reasoning-then-action 与 direct-action 数据，并提高 action/grounding token 的训练权重，以缓解长 CoT 对 grounding 的干扰；这是某工作的条件性发现，不代表 reasoning 普遍有害。[[Papers/2602-GUILibra]] EvoCUA 则把 cold-start SFT 限定为行为先验注入，随后才由 rejection sampling 与 preference optimization 消费 agent 自身产生的经验。[[Papers/2601-EvoCUA]] 监督目标还有一个数据侧的自由度：[[Papers/2605-Weasel]] 表明 SFT 的 loss 不必铺满整条专家轨迹，按目标相关性与非冗余选出的约 19% 步骤即可在三个 backbone 上不劣于全量训练，而底座越强、全量离线 SFT 相对未训练 base 的净收益越接近零（详见 §5.10）。

### 7.3 Behavior Cloning

Behavior Cloning 的关键作用不是重复一般 SFT，而是在目标动作不属于当前 policy support 时，把 teacher correction 直接写入可采样行为。它解决 sparse reward 无法强化"从不出现的正确动作"的冷启动问题，随后才适合用 policy optimization 调整这些动作的概率。

TeachStop 的 SA-OPSD 将 clipped GRPO 与 advantage-gated behavior cloning 结合：GRPO 抑制已采样的坏动作，behavior cloning 注入 verifier teacher 给出的 correction。该工作中，reward-only 无法安装 base policy 从不生成的 `done()` 行为，而 distillation signal 可以；这一结果来自单一 35B policy 与确定性 web mirrors，应表述为支持边界，而非领域共识。[[Papers/2607-TeachStop]]

### 7.4 Curriculum and Multi-Task

Curriculum 已从预设的任务难度排序演进为 policy-relative task allocation：固定 multi-task 训练先解决平台与动作空间异构，失败驱动课程再扩充学习材料，online frontier sampling 最后根据当前成功率动态分配 rollout。每一步提高了训练信号密度，同时暴露出新的问题——静态难度会随 policy 更新而失效，生成任务也可能可执行但语义无效。

OS-ATLAS 用 unified action space 支撑跨平台 multi-task fine-tuning。[[Papers/2410-OSAtlas]] WebRL 将失败轨迹转成下一轮课程任务，并联合 ORM、KL 约束和经验回放稳定在线更新。[[Papers/2411-WebRL]] [[Papers/2611-SCOPE]] 则不把失败轨迹整条转为新任务，而是保留其已验证前缀、从失败分叉处重启探索（§7.10）。AgentGym-RL 通过逐步扩大 interaction horizon，避免初期直接训练长轨迹导致优化崩溃。[[Papers/2509-AgentGymRL]] SCALECUA 与 EvoCUA-1.5 则按当前 policy 的 success frontier 选择任务。[[Papers/2607-SCALECUA]] [[Papers/2607-EvoCUA15]] task difficulty 是 policy-relative 变量这一结论已获多篇工作独立支持；尚不清楚的是，不同环境中的可学习区间能否由统一阈值描述。

### 7.5 Preference Optimization

Preference optimization 将失败经验从轨迹级排序细化到关键决策点，使监督集中在"从哪里开始走错"而非整段输出的总体优劣。它降低了长轨迹中的信用稀释，但依赖可比较状态、可靠分叉定位以及对 action aliasing 的处理。

EvoCUA 在成功与失败轨迹的首个分叉点构造两类 step-level offline DPO 数据：Action Correction 比较错误动作与正确动作，Reflection & Recovery 比较恢复策略与盲目继续。[[Papers/2601-EvoCUA]] 该方法说明失败轨迹可以转化为边界监督，但不能证明单一示范动作是某状态下唯一正确选择；GUI-Libra 所揭示的 partial verifiability 正是这种离线偏好数据的主要边界。[[Papers/2602-GUILibra]]

GUI 侧近期实例：[[Papers/2505-MobileIPL]] 用迭代式 preference learning 改进 mobile agent 的 thinking process，把偏好优化从单轮 response 扩展到多步 reasoning trace（暂未检索到独立验证）。

GPL 固定任务指令和动作历史，替换当前截图的一个元素，或把相邻时刻的状态描述配到当前画面，借此构造离线偏好对。它用两个指标检查策略学到了什么。在 CUASense 上，Qwen3.5-9B 的屏幕敏感度从 54.7 升至 63.0，说明改图后动作更容易随之改变；该指标允许动作改变后仍然出错。在 OSWorld-Verified 的 361 个 Ubuntu 虚拟机任务上，同一底座、同一 harness、50 步上限、官方逐任务 evaluator 的三次运行中，任务成功率从平均 37.6% 升至 46.6%。这项端到端对照给出了成功率收益，尚不能把它逐回合归因到识别了哪一次屏幕变化。[[Papers/2612-GroundedPolicyLearning#Evidence Ledger|GPL C1–C6]]

### 7.6 Reward and Process Models

长程 GUI task 的核心矛盾是 outcome reward 可信但稀疏，process reward 密集却容易受到 judge bias、partial observability 与 reward hacking 污染。现有路线可按对 outcome-only reward 的改造深度形成一条因果链。

改动最小的是 first-failure 或 fork-point 定位：不改变 reward 形式，只把成功与失败轨迹的最早分叉转为局部监督，但需要可比较的成对轨迹。[[Papers/2601-EvoCUA]] Milestone/progress reward 进一步把可验证中间状态转成中间信用，信号更密集，却可能奖励与最终目标脱钩的局部进展。Tree rollout 利用兄弟子树的 outcome 差异生成 step-level signal，把 reward-design 成本转移到环境的 fork、reset 与并行能力。最后，interactive verifier 主动读取截图、文件、进程或 GUI 状态，以更高验证成本换取 hidden evidence。[[Papers/2602-VAGEN]]

进度奖励也可以同时回答两个问题：几次尝试中哪次走得更远，一次尝试中哪些操作值得保留。[[Papers/2612-PAGE]] 从成功示范抽取跨轨迹共用的检查点，再按每条实际路径分段，以子任务完成值相对本条轨迹段均值的偏差修正组内优势。在三个自建桌面工作流内更换任务变量，训练 rollout 上限 45 步，从同一 Qwen3-VL-8B-Instruct 的 SFT 检查点出发，平均成功率由 GRPO 的 63.3% 升至 79.3%；但 Browser Search 为 64.7%，未超过按步号对齐的 GiGPO（65.0%）。同一 Doubao-Seed-2.0-Pro 参与示范、过程监督和终局裁判。检索任务的进度清单要求复制到剪贴板，终局规则却未单列这一步：即使文件结果相同，路径是否合规和任务是否完成也需要不同证据。这组结果支持已知流程内的训练收益，不能推出清单能跨应用迁移。[[Papers/2612-PAGE#Evidence Ledger|PAGE C1–C5、C9、C13]]

AgentRewardBench 表明 rule-based evaluator 与通用 LLM judge 会分别产生漏判和误判，因此 reward model 不能默认等同于 ground truth。[[Papers/2504-AgentRewardBench]] [[Papers/2607-OSReward]] 把这一判断从"有噪声"收紧为"有方向"：1019 条 human-gold 轨迹上跨 27 个 judge 的同协议对照显示，over-accept（把未完成判为完成）占全部错误约三分之二且是每个 judge 的首要错误模式，而该偏差主要由"读 agent 自述多于读屏"造成（去掉每步 thought+action 文本 −7.2pp、翻转 22.7% 判定，视觉侧改动 <0.5pp）。对 RL 而言这不是可被平均掉的噪声——reward labeling 逐条消费标签，聚合稳定性帮不上忙（同 judge 同输入在 T=0.7 已翻转 6–9% 判定），而一个系统性偏宽松、且主要读文本的 reward 最先教会 policy 的恰恰是把成功宣言写得更可信。该文没有做下游 policy 训练实验，因此"judge 的 fail recall 与策略训练效果之间的函数关系"在库内仍是空的；其 verifier 侧的完整测量与边界见 §8.12。EvoCUA-1.5 进一步报告 PRM score 上升而 executable outcome 停滞的负结果，说明 process score 必须锚定环境状态变化。[[Papers/2607-EvoCUA15]] VAGEN 支持主动取证路线，但只验证了 evaluator 与 Best-of-N，未进入训练闭环。[[Papers/2602-VAGEN]] 这一缺口已被 [[Papers/2607-InteractiveRewardAgent]] 部分补上：IRA 先由 VLM 从指令与首尾截图 propose 任务完成条件，再经 system（shell/文件/accessibility tree）、application（结构化文档检查）与 GUI 三类工具在 post-execution 环境中逐条核验，以其为 reward 用 DART 方法做 RL 训练在 OSWorld 达 34.0% success（同设置 script reward 34.9%），并在无 script 的自动生成任务上达 33.5%——interactive verifier reward 可近似替代 script reward 的 RL 闭环证据（尚未见独立验证；单 backbone Qwen3.6-35B-A3B、Ubuntu-only，34.0% 是接近而非超越）。其失败分析同时把瓶颈移到上游：主要错误来自 condition proposal 失准（granularity 不当、过度字面化、遗漏 persistence 要求），而非核验环节。与 [[Papers/2607-SeekJudge]] 对照，两条路线从相反方向收敛于"model-based reward 可进 RL 闭环"：SeekJudge 靠证据选择（少而准的截图判定），IRA 靠证据获取（主动环境取证），等证据预算下孰优尚无对照。"可进闭环"与"可替代 rule reward"是两件事，后者被 [[Papers/2608-GSAR]] 的第三个数据点重新打开，见本节末。

主动取证是绕开"读自述"偏差的一条路线，[[Papers/2610-VeriCUA]] 给出了它进入训练闭环后的数字：可训练的 4B Judge 决定何时调用冻结 Probe 去终态环境核查，以它作 Actor RL reward 时 Pass@4 从 43.93 升到 47.14、MultiApp OOD 从 17.57 升到 22.97，同表以 ZeroGUI 作 reward 为 45.36；Actor RL 为单次运行，判定评测集也只保留六次重执行结果一致的轨迹（判定侧测量见 §10.4）。另一个边界来自状态分布：UI-Genie 训练的 BT reward model 在其自身测试集上准确率 0.90–0.92，在 [[Papers/2610-AndroidFlux]] 从真实失败状态构造的 100 对 recovery 偏好上只有 0.49–0.52，接近随机。reward model 的离线准确率并不迁移到失败之后的状态，而这恰是 RL 中最需要信用分配的区段（§10.5）。

[[Papers/2607-SeekJudge]] 把 model-based reward 首次推进到 online RL 训练闭环内的正面对照：它将长轨迹判定拆为 localization 与 extraction 两个子问题，由共享同一 distilled 9B backbone 的 Condense–Ground–Seek–Analyze 四角色输出 trajectory score 与 nine-way step labels，并用 rollout-overlapped reward server 把 preprocessing 移出 rollout critical path。在 UI-TARS 1.5 7B 的 Chrome/Impress/OS 三个 domain（self-hosted，per-application 单独训练 policy）上，SeekJudge reward 的 RL test success 为 16.23%/36.81%/28.89%，均高于环境原生 rule-based reward 的 12.75%/30.43%/25.56%（repeated runs 的 run-to-run std 约 2.0%）；作者据此称其为首个在 online RL 中 match or surpass native rule-based supervision 的 practical model-based reward（尚未见独立验证）。其对照实验还给出 judge 失准的一个具体机制：decisive screenshot 始终在场时，加入同轨迹其他截图使 F1 从 0.68 单调降至 0.61，而等 token 的 mosaic noise 无此效应——稀释来自 competing content 而非 context length 本身，这为"少而准的证据选择"路线提供了比 scaling curve 更有区分度的依据。边界同样明确：Qwen3VL-8B 上增益不稳定（Impress 48.41% 对 rule-based 49.28%，OS run 未完成），offline score calibration jointly fit 在三个 evaluation benchmark 上，且 reward-granularity ablation 同时改变 continuous score 与 step term、无法分离各自贡献。

[[Papers/2608-GSAR]] 把同一问题移到 mobile 侧，并落在证据成本谱系的最廉价一端。它既不训练 reward model 也不向环境发查询：取一条成功轨迹的终止截图作为 goal state，由 GPT-4o 依 accessibility tree 选出任务相关元素、把其 bbox 画到该图上，这张带框的参考图连同当前屏与动作历史一起交给现成 VLM judge 出二值 reward。离线判定上它确实有效——315 条 off-policy 轨迹（164 正 / 151 负）上四个 judge 平均 91.5% Acc / 91.8% F1，对照 StepCritic 77.6/81.8、DistRL 75.0/74.5、DigiRL 68.3/62.8；消融显示参考图是主导项（Qwen3-VL-8B 上去掉后掉到 64.4），画框与历史各值几个点。但这个 91.5% 测在一个从未承受过优化压力的固定分布上，而该判据最直接的攻击面——策略学会到达视觉上匹配参考图、实质未完成任务的屏幕——全文没有任何 reward hacking 或分布坍缩测试，因此它证明的是 reward 与成功相关，而非 reward 可被安全优化。

接进训练闭环后结论转向。AndroidWorld 上同以 UI-TARS-7B-DPO 起步、同取 42 个任务作训练集的三臂对照中，base 26.7%、GSAR reward 30.2%（+3.5）、环境原生 rule-based reward 32.8%（+6.1）——GSAR 低于 rule-based 2.6 个百分点。与之并列的另一个数字方向相反：同批 rollout 每训练步的墙钟时间为 rule-based 2754.92 s、GSAR 2342.02 s，作者归因于 rule-based 需反复经 ADB 访问设备，其开销高于 judge 推理。这半推翻了"model-based reward 是用精度换成本"的默认叙述——在 mobile 场景中成本可能本来就压在环境侧而非判定侧，与 §7.8 记录的环境预算问题同源。

三篇合看，model-based reward 与 rule-based reward 的相对强弱目前是一个三点分布而非一条趋势：[[Papers/2607-SeekJudge]] 在三个 desktop domain 上高于 rule-based，[[Papers/2607-InteractiveRewardAgent]] 在 OSWorld 上接近（34.0 对 34.9，差 0.9），[[Papers/2608-GSAR]] 在 AndroidWorld 上低于（30.2 对 32.8，差 2.6）。三者的平台、judge 是否经训练、以及可访问证据的深度都不同；按"证据获取越廉价、残余噪声代价越高"排序恰好与结果排序一致，但没有任何一篇做过这个对照，它是本综述提出的待检验假设而非已验证的解释——可判定它的实验是在同一环境同一 backbone 上把"参考图"与"环境查询"作为两个独立维度做 2×2。当前可确定的只有下界条件：不训练 judge、只补一张终态参考图，在 online RL 中尚不足以匹配环境原生 rule reward。

GSAR 自身的上限是结构性的而非工程性的。以单一终态截图为唯一成功判据，意味着多解任务、可能在正确答案产生前就触发奖励的 QA 类任务，以及完成态无视觉表达的任务都在其判定能力之外（作者自陈）；anchor 是画在截图上的视觉高亮而非符号谓词，因此表达不了需要值比较的完成条件，也解释了 Delete 类任务上框覆盖面积过大反而变差的现象。自动锚定本身还有误差下界：GPT-4o 在 82 个任务上的标注准确率为 91.5%，即约每十二份参考里有一份是错的，而该错误会污染这条任务的每一步 reward，不是可被平均掉的独立噪声。其 online 主打数字建在自建的 86 query benchmark 上，其中半数是训练集且成功率部分由 GSAR 自己核验，唯一外部定义的对照正是上面那个更小的 +3.5。无代码释出，尚未见独立验证。

### 7.7 Offline RL

Offline optimization 通过静态轨迹、rejection sampling 与 preference pairs 降低真实环境 rollout 成本，适合 reset 困难或交互昂贵的 GUI 系统。它解决经验利用问题，却无法直接观察当前 policy 导致的新状态、恢复路径与分布漂移。

EvoCUA 的离线路线依次使用 cold-start SFT、成功轨迹 RFT 与首分叉 step-level DPO，并强调数据价值取决于生成它的 policy。[[Papers/2601-EvoCUA]] GUI-Libra 面对离线 step-wise verification 的 partial verifiability，保留 KL trust region 并缩放不可靠负梯度；其结论是"去 KL"只适用于 reward 充分可验证的条件，不能直接迁移到多解 GUI 状态。[[Papers/2602-GUILibra]] 已知的是 offline learning 能高效消费已有经验；未知的是离线 step metric 在何种 verifier coverage 下足以预测 live end-to-end success。

代表工作：[[Papers/2502-DigiQ]] 为 device-control agent 学习 Q-value function、从静态轨迹做 value-based offline RL，是本节 value-based 路线在 GUI/device-control 上的锚点（暂未检索到独立验证）。

### 7.8 Online and Multi-Turn RL

Online RL 把策略更新置于真实状态转移中，能够学习恢复、终止和长程决策，却同时放大环境吞吐、reset、reward coverage 与统计方差问题。算法名称不是首要选择依据；应先诊断 policy support、任务边界、rollout group 和环境可靠性。

异步 rollout 还会改变实际进入优化器的跨域配比。[[Papers/2609-MintAct]] 在过滤全成功或全失败 group 之后，按域 quota 接收有效 group，并以消费进度向 producer 施加 backpressure；长时间等不到某域的有效 group 时，fallback 会放宽配额，因此该控制不是逐次更新的严格配比保证（C4）。其训练目标分别处理 policy staleness 与 rollout/trainer engine mismatch，并 mask 检测出的环境故障轨迹（C5）。这些机制尚无逐组件消融或 matched synchronous 吞吐对照，不能把系统设计分别记为已量化的加速来源；模型与 joint RL 的范围边界见 §6.3。

#### 7.8.1 训练前诊断清单

Online RL 的任一训练前提不满足时，应先补数据、修 verifier 或改环境，而不是继续调整 policy-gradient 变体。下表给出 online RL 训练前的逐项诊断清单。

| 前置变量 | 诊断 | 失败时优先选择 | 证据 |
|:--|:--|:--|:--|
| Sampling headroom | base policy 的 pass@k 是否明显高于 pass@1 | 无 headroom 时补 SFT、mid-training 或 expert data | [[Papers/2607-GRPONullWebAgent]] |
| Group reward variance | rollout group 是否全失败或全成功 | 全失败时注入 expert trajectory 或做 curriculum | [[Papers/2607-MAG]] |
| Reward coverage | validator 是否覆盖关键中间态与副作用 | 先改 verifier，不把噪声直接放进梯度 | [[Papers/2504-AgentRewardBench]] |
| Environment throughput | reset、并行与失败恢复是否可承受 | 先改环境、用 simulator，或转 offline/distillation | [[Papers/2509-AgentGymRL]]、[[Papers/2511-DreamGym]] |
| Policy-relative data | 数据对当前 policy 是否仍有学习信号 | 动态筛选或重生任务，不复用静态高质量集 | [[Papers/2607-EvoCUA15]] |
| Verifiable task frontier | task 是否可执行、可判定且成功率接近学习边界 | 先做 task/validator audit，再按 capability 动态分配 rollout | [[Papers/2607-SCALECUA]] |
| Replication variance | 增益是否跨 data draw、run 与 seed 保持方向 | 报告 crossed data-draw × seed，而不是单次最好结果 | [[Papers/2607-TeachStop]] |

#### 7.8.2 Support 边界与复现方差

GRPONull 的受控阴性结果给出 support 边界：SFT 已掌握的任务上 GRPO 没有可信提升，而在仍有 sampling headroom 的任务上，同一 pipeline 增加 22 percentage points。RL 因而更像已有行为分布的重塑器，而不是可靠的零起点技能注入机制；该结论目前只在论文测试的小模型与 MiniWoB 条件下成立。[[Papers/2607-GRPONullWebAgent]]

TeachStop 将复现性提升为训练方法的一部分：最难 cell 中 data draw 解释 48% 方差，单一 cell 的 run distribution 甚至呈 bimodal（Hartigan dip p=0.07），在论文测得的高方差 regime 中，同量级 improvement 约三分之一概率会报告错误方向。固定 `done()` token 的 held-out emission 为 0.97±0.06，coordinate grounding 为 0.53±0.35，开放式 generative fill 仅为 0.14±0.04；局部修复也只有在它是任务唯一剩余 blocker 时才转化为 end-to-end success。[[Papers/2607-TeachStop]]

诊断清单默认要选的是某个 policy-gradient 变体，[[Papers/2608-AgenticESOpt]] 则质疑这个默认本身：终局 reward 要被摊回 H 个动作，而 policy gradient 的估计量含一项沿 H 求和的 action-score，evolution strategies 的估计量把整条轨迹的 return 直接归给一次连贯的参数扰动、不含该求和项。落地形态很薄——全参数 Gaussian 扰动加 population 内 z-score 加权更新，只存 noise seed 并用 in-place 加减构造扰动模型，因此训练显存等于推理显存（Qwen3.5-4B 8.41GB，对照 GRPO 58.88GB、PPO 89.40GB）。受控 Sudoku 上的**次序反转**是全文最有信息量的结果，也是唯一直接支撑该机制论断的实验：H\*=5 时 PPO 最强（90.63），H\*=10 时 GRPO 最强（67.71），到 H\*=15 才轮到 ESOpt（53.13 对 GRPO 的 40.63，而 PPO 崩到 0.00）。作者把这个非一致占优写进 Takeaway 而非藏起来，使其成为一个条件性主张（advantage regime）而非排名主张。

对本节而言可引用的是 web 侧的那一格及其口径。Qwen3.5-27B 在 WebArena-Lite 上从 29.47±1.14 升到 36.16±0.70（+6.69），训练集取自 812 个原始 WebArena 任务中排除掉映射到 WebArena-Lite 的 165 题后剩余的 647 题、站点分层切成 582 训练 + 65 验证，论文明确声明评测任务从不贡献 reward 或 skill 蒸馏输入；两臂 rollout 严格相等（各 4,480 次）。这是本综述记录的第一例 4×H100 上完成的 27B 规模全参数 web agent 适配。三条不可引用的界限同样明确：该实验**没有任何 agentic RL 对照臂**（作者称 27B 全参 RL 在该硬件上不可行），因此 +6.69 只说明"适配比不适配好"，不支持"ES 优于 RL 训练 web agent"；36.16 不应被写成超过 GPT-5.4 的 34.14，后者是零适配的冻结参考点，论文自己也只称其为 reference point；Trace2Skill 一栏的 +2.42 小于该基线自身的标准差 ±3.37，不能作为"ES 与 skill 优化互补"的定量证据。还有一条需在引用时明说的限定：论文提出的唯一算法新增件（σ 的 cosine decay）在这个旗舰 27B 实验里被关掉了（σ 恒为 1.5×10⁻³），跑的实际是 Vanilla ES 加 z-score。

它对本节的实质影响不在名次而在成本结构。ESOpt 用更多独立环境评估换掉了反传与 optimizer state，其算力对齐只在 model-FLOPs 一个轴上成立，环境 rollout 轴上系统性偏向处理臂（Sudoku 4×、Math 2×、DocVQA 约 1.78×，唯 WebArena-Lite 一处 matched）；作者在 limitation 中承认当环境评估本身极贵时该 trade-off 会翻转，而 web/GUI 恰是环境即主成本的场景。这把 §7.8.1 中 environment throughput 一行的地位从"训练前需要检查的前提"抬到"决定训练方案可行域的一等约束"：当模型侧门槛可以被绕过时，能不能并发跑起 4,480 次完整浏览器 rollout、隔离度与重置延迟是多少、状态污染率与打分确定性是否可控，就直接决定该方案能否成立。引用其效率结论时应使用"训练显存降到推理显存量级"这一口径，而非"更省算力"——总算力的测量只有 Sudoku 一张表，27B 与 Math/DocVQA 的 wall-clock 从未报告。

### 7.9 RLVR

RLVR 将训练扩展性建立在可自动判定的 reward 上：输出可解析、状态可检查、任务可重复执行时，agent 可以在较少人工标注下获得大量策略更新。其瓶颈已从 optimizer 转向 verifiable task supply、validator coverage 与 environment throughput。

UI-R1 代表局部结构化动作上的 rule-based RLVR：action type、coordinate 与 format 可以直接计算 reward，但该证据主要覆盖单步 action prediction，不能外推到任意长程任务。[[Papers/2500-UiR1EnhancingEfficient]] GUI-Libra 则给出反例条件：当多个动作都可能正确而 verifier 只认可示范动作时，step-wise RLVR 只有 partial verifiability，KL trust region 反而有助于限制错误负梯度。[[Papers/2602-GUILibra]]

SCALECUA 展示了 algorithm–data–system co-design 的正面上限：VeriGen 生成 24K+ candidate tasks 并筛成近 3K RL tasks，Frontier Sampling 将 rollout 分配给通过率处于学习边界（frontier）的任务，Visual Context Segmentation 同时改善信号与吞吐。Qwen3.5-9B 在 OSWorld 达到 68.7%，训练加速 2.83 倍；移除 VeriGen 后降至 43.9%，说明 headline gain 的主要来源是 verified task supply，而非更换 policy-gradient 公式。160 条跨 domain 生成轨迹的人类审计中，task validity 在 OSWorld 与 ScienceBoard 分别只有 82.0% 和 58.3%，因此"judge 可执行"不能等同于"任务有效"。[[Papers/2607-SCALECUA]]

[[Papers/2608-QwenCUA]] 在同一瓶颈判断下把三个量都推到了本综述覆盖文献中的最高一档，并独立复用了 frontier banding 这一筛选原则。其 rollout 集群建在接近 100,000 vCPUs 上、可支撑上万个并发环境；任务池约 40,000 条 verifiable task，分 environment interaction、simulated-user 与 long-horizon 三类，其中 long-horizon 用 phase-state chaining 组织——工作流拆成互相依赖的 phase，每个 phase 有可验证完成态，验证后该状态可序列化用于初始化下一 phase，从而使长链条既能增量生成与审计，又保留端到端 rollout。RL 任务的准入是对每个候选 query 跑 8 次 trial rollout、只保留 0 < 成功数 < 8 的任务，丢掉当前够不着的与已经饱和的；这与 SCALECUA 的 Frontier Sampling 是同一原则的两种实现（后者按通过率分配 rollout 预算，前者按通过率做二值准入），由不同团队在不同系统上独立采用，构成"learning frontier 是可操作筛选信号"的一次跨系统收敛。reward 由 evaluator 检查终态给出 [0,1]、支持 partial credit 且不要求匹配参考动作序列；optimizer 用 SAPO——同一 trajectory 的所有 active token 共享 group-relative advantage，token-level importance ratio 不做硬 clip 而经过一个以 on-policy 点为中心的平滑 logistic gate，温度按 advantage 符号取值（τ_pos = 1.0、τ_neg = 1.05，负 advantage 衰减更快）。训练侧的成本与收益窗口也少见地报全：512 张 H200（64 节点，训练与 rollout 各半）、1,000 次 update 约五天 ≈ 61,440 H200 GPU-hours，同时维持约 2,000 个活跃环境、利用率 75% 以上；held-out 分数从 0.734 升到 update 800 的峰值 0.770，跑满 1,000 步反而回落到 0.762，即在该配置下收益窗口有限并会越过拐点。必须一并记录的边界是：该报告没有任何组件级 ablation，因此它支持的是"verifiable task supply 与 environment throughput 可以推到这个量级并仍有端到端收益"，不支持把增益归给 SAPO 相对 GRPO/GSPO、或 frontier banding 相对随机采样中的任何一项。

[[Papers/2608-UIMate]] 从反面给 validator coverage 补上一个量化边界。执行不变量 `R(E_0)=0, R(E*)=1`——初始状态得 0、参考完成态得 1——是这条 verifiable task 合成路线的标准收敛检查，UI-Mate 指出它只建立内部一致性：参考完成态与 reward 函数可以共享同一个语义盲点，两边一起错时不变量照样成立。对已通过该筛选的 evaluator 做审计后，仍约 18% 与指令语义不对齐，其中过严匹配占 40%、语义空洞的断言占 23%、判错目标占 19%。这与 SCALECUA 的 82.0%/58.3% task validity 是两层不同的失效：后者问任务本身是否成立，前者问任务成立且不变量通过之后 reward 是否真的在测指令要求的东西。方向上过严匹配占最大一类，与 [[Papers/2607-MisScoreCUA]] 在评测侧观察到的 programmatic oracle 偏严一致，但两者一个审计训练期合成 verifier、一个审计已发布 benchmark 的 evaluator，不构成互相复现。同一批消融另有两条对 RL 配方本身的阴性结论：adaptive curriculum sampling 与 process credit model 不一致地提升最终成功率，收益是常在不到一半的优化更新内达到相当性能；historical reasoning 仅在评测时开启可得 +3.43pp（SFT 模型）与 +2.27pp（RL 模型），纳入 RL 训练则出现 entropy collapse 特征并降低评测性能。上述数字均为作者自报，审计的样本量与人工校准未报，尚未见独立验证。

### 7.10 Self-Training and Rejection Sampling

Self-training 把当前 policy 生成的经验重新变成监督数据，rejection sampling 则用 verifier 选择值得学习的成功或恢复轨迹。它们解决人工 demonstration 不可扩展的问题，但 selector bias 会被重新写入 policy，静态 off-policy 样本也会随能力变化而失去学习价值。

EvoCUA 按任务难度分配 rollout budget，对成功轨迹做 step-level 去噪并执行 rejection sampling fine-tuning；失败轨迹不直接混入成功集合，而是保留 reasoning 与 failure termination，再转成首分叉偏好对。[[Papers/2601-EvoCUA]] VAGEN 用 interactive verifier 支持 Best-of-N rejection sampling，但没有进行真实 RL 训练，因此只能证明 verifier-guided selection 的可行性，不能证明长期 self-training 不会放大 verifier bias。[[Papers/2602-VAGEN]]

[[Papers/2608-ROPSD]] 把 self-training 推到 test-time，并让 verifier 不止做选择：grounding 模型部署后在无标注界面上探索，一个在 GroundCUA 上以 GRPO 训出、held-out 二分类 accuracy 89.5% 的 MLLM Reflector 评估每次预测并生成文本反思，反思被条件化进 policy 自身构成 self-teacher，其与无条件 policy 的逐坐标 token log-ratio 作为 advantage 写回参数，把标量 reward 无法利用的自由文本反思转成稠密 token 级监督。Qwen2.5-VL-3B 在六个 grounding benchmark（ScreenSpot 系列 / MMBench-GUI / OSWorld-G，指标 Element Accuracy、adaptation 数据取自 benchmark 自身去标签）上 adapt-on-MMG 后平均 50.2→57.6（+7.4），同设置下 scalar-reward 的 GUI-RCPO 反而负迁移（−0.3）；去掉反思、或去掉抑制错误前缀污染的 Contrastive Calibration（把 advantage 分母换成被误导为“预测正确”的 inverse-prompted student）都直接 policy collapse。它把 VAGEN 悬置的问题——长期 self-training 会否放大 verifier bias——落成一个具体实例：整个闭环压在 Reflector 上，而“无需标注”只对 test-time 成立（Reflector 本身用带 GT 的 GroundCUA 训练），论文只给单一 Reflector 工作点、未刻画其准确率降到多少框架失效；且所谓 test-time adaptation 实为 transductive/离线设置（adaptation 数据即 benchmark 去标签、训练后再评测），并非流式逐样本 TTA，增益也仅在单步 grounding 上验证、未传导到 agent 端到端成功率。这条 test-time self-distillation 与训练期的 privileged-info 蒸馏（§7.13）共用“参数共享、条件化特权信息的 self-teacher”机制。尚未见独立验证。

[[Papers/2611-SCOPE]] 改动的是 rejection sampling 的采样起点而非 selector。RFT 式方法每次从初始状态整条重采，长程任务里成功轨迹稀少，失败轨迹被整条丢弃；SCOPE 用辅助 LLM（DeepSeek-V3.2）把历史 rollout 切成经环境反馈判定成败的子任务段，成功段存为 skill、失败段存为 failure experience。下一轮先回放 skill chain，把环境恢复到选定的 frontier state，再在该处注入一个以失败经验为条件的首动作（由 teacher 或 policy 自身产生），最后把拼出的成功轨迹以 SFT 蒸回 policy，机制上是 Go-Explore 式的"回到 frontier 再探索"。在论文所称与 RFT 等 rollout 次数的设置下，WebVoyager 上 Llama3.1-8B 为 42.8 对 RFT 37.3，WebShop 成功率 85.2 对 GRPO 76.2，WebArena 过滤子集（134 题、四个站点）上 54.3 对 WebRL 45.8。唯一一组组件消融（WebShop；设置未写明，按数值与 Qwen2.5-3B 主表行一致推断）中，去掉 failure 条件化干预、只在 frontier 处高温自由探索，成功率从 84.6 掉到 67.2，与去掉语义切段（66.6）同量级，因此单纯回放存档解释不了增益。归因受三处混杂限制：DeepSeek-V3.2 只在 SCOPE 一侧在环，而它自身在 WebVoyager 上直接 prompting 即达 42.0；failure 条件化用到了从评测答案中抽取的辅助信息 c（WebArena 的目标 URL 与元素状态等），去掉 c 的对照（53.6→52.7）只在一个设置上做过；WebArena 的 Llama 臂从 WebRL checkpoint 继续训练，而 45.8 是否在过滤子集上重测，论文未说明。主结果为单次训练与评测，只有 WebVoyager 报告了 3 次评测（38.70±2.74 对 34.76±0.55）。

### 7.11 Data Flywheel and Self-Evolution

Data flywheel 将 rollout、验证、筛选、更新与新任务生成闭合为循环；self-evolution 则把改进对象从 model weights 扩展到 memory、tool/skill 和 workflow/harness。扩展改进对象可以降低频繁参数更新的成本，却使验证独立性成为共同约束。

#### 7.11.1 改进对象分型与参数飞轮

Self-improvement 路线首先由改进对象区分，不同对象会分别把错误累积到模型权重、检索记忆、可执行资产或控制流中。

| 路线 | 改进对象 | 代表机制 | 主要风险 |
|:--|:--|:--|:--|
| Parameter update | model weights | RFT、online RL、self-distillation | verifier bias 被固化进权重 |
| Context / memory | retrieved experience | workflow、failure pattern、state memory | 错误抽象与检索漂移 |
| Tool / skill | executable asset | API skill、runtime patch | 权限扩大、跨版本失效 |
| Workflow / harness | control flow | planner、retry、visual search、terminal assist | benchmark overfitting 与安全偏航 |

EvoCUA 将 task、initial state 与 executable validator 共生成，再用异步 sandbox rollout 产生新经验；EvoCUA-1.5 进一步说明 task value 与 PRM reliability 都随 policy 改变。[[Papers/2601-EvoCUA]] [[Papers/2607-EvoCUA15]] 因而不能把"生成更多数据"等同于"形成正向 flywheel"，每轮更新都需要独立、可追溯且难以被当前 policy 操纵的 gate。

[[Papers/2611-CUAMaster]] 把参数飞轮拆成内外两层并分别给出了强弱不一的证据。内层从 YouTube、TikTok 与 Bilibili 教程视频挖 seed task（8 大类、36 子域、650+ 应用），把 seed 抽象为带 precondition、environment 与 verifier 的 primitive，再按"primitive 数 K × 应用数 N"组合出可验证任务，使任务难度成为显式参数；rollout 失败时从 snapshot 回滚到出错前继续重试。后者是全文最硬的一组数：同 retry budget、每次从头重跑的 baseline 在 K/N=40/3 时 rollout 成功率 14.6%，snapshot-rollback 为 49.8%，K/N=50/8 时由 0.0% 升到 18.7%。这说明长任务的数据产出率主要被局部误操作卡住，保留前缀就能回收，与 §10.5 恢复研究里倒回相对继续在各深度均为正的结果同向；但 Table 3 证明的是数据产出率而非模型效果，去掉回滚数据对最终 benchmark 分数的影响没有报告。外层按每轮模型的失败分析调整下一轮数据配比，三轮 SFT 分别新增 63K / 38K / 14K 条、每轮都从同一 base 在累积数据上重训，迭代后 OSWorld Verified 与 WeaveBench 各升 25 分以上，可是没有等量随机配比的对照，"按弱点引导"与"数据更多"无法分开；作者自报更强 annotator 一致带来更大增益、以每轮自身模型作 annotator 增益有限，而 annotator 具体是哪些模型正文未点名，增益中有多少是对更强模型的蒸馏同样无法分离。结果形态上，27B 在 OSWorld Verified 上 80.2，仍低于同尺寸通用模型 Qwen-3.8-27B 的 81.2，差距拉开在 hybrid 基准（WeaveBench 43.9 对 14.1），所有 baseline 由作者在统一协议下重测，全文没有去污染流程。原文一致性已核查，尚未见独立复现。

经验资产的 gate 还必须同时审计 utility 与 safety。[[Papers/2604-ExperienceSafetyRisks]] 在 AWM / ReasoningBank 上发现，即使经验完全来自良性任务，experience-driven evolution 仍会强化 execution prior，使 7 个模型 × 3 个安全 benchmark 的 21 个组合全部出现 ASR 上升；增加检索条数总体加重退化，refusal-only 经验虽能压低 ASR，却以良性任务 over-refusal 为代价。这把 flywheel 的验收条件从"经验是否提升成功率"扩展为"经验是否在跨风险语境中保持安全且不过度拒绝"；其结论限 memory/experience 路线，不能直接外推到 tool/skill 或 workflow 演化。

把生产 harness 本身当演化对象的一个具体系统是 [[Papers/2608-Ouroboros]]：一个 coding agent 通过 reviewed-commit pipeline 持续改写自己的 tools、prompts、context 组装乃至核心实现，改后的代码直接成为后续工作的 runtime，用一个在所有 context mode 下都 blocking 的多模型 diff-review 面板、加受保护 constitution（P0–P4 为不可删改的 protected core）充当上文所要求的"独立、可追溯且难以被当前 policy 操纵的 gate"，并以 launcher/repo 进程边界、不可经普通工具调高的 spend cap 与 operator 的 /panic 兜底运营安全。frozen seed、evolution off 下报 OSWorld-Verified 90.69%（327.39/361，Opus 5）、Terminal-Bench 2.1 audited 86.74%，并附 161 天真实部署（1,085 次 self-commit、94.2% agent-authored、近期 63.5% 被 review 阻断）。但证据边界压在 causal attribution 上：没有 day-0 vs day-161 的同种子对照，1,085 次 self-commit 与 benchmark 分数之间的因果链未被实验建立；多数 SOTA margin 落在作者自陈的 ±1.7pp binomial SE 量级内（OSWorld 90.69 vs leaderboard 首位 90.19 差 0.5pp 无显著性检验、SWE-bench Pro 与 Codex McNemar p=0.40、GAIA 持平），review quorum 的构成未披露，且为单一 lineage。因此它支持的是"harness 可作为演化对象、并配可阻断的独立 gate 长期运行"，不支持"self-development 因果导致了这些分数"。尚未见独立验证。

[[Papers/2608-DarwinX]] 同样冻结 base model 只演化 harness，但把改进过程组织成 population selection 而非单条 lineage 的连续自我改写，因而给这一行补上另一种 gate 形态：准入不靠 review 面板，而靠一份 preserve-and-extend contract——子代必须净增益为正且回归有界，判定全部来自 benchmark 自带 verifier 的 avg@k，archive 保留所有变体（含全局更弱者）供跨 lineage 重组。四个 benchmark 按演化信号与测试集的分离程度排成梯子。Terminal-Bench 2.1 上冻结 GPT-5.5，base 由 75.5% 升至 83.2% avg@5，但该对照的 inference effort 未对齐（base 行为 default、DarwinX 行为 high）；换到 GPT-5.6 Sol / medium 得 84.7%，与 Claude Code + Fable 5 的 83.8%（xhigh）相差 0.9 点且落在两行各自 ±1.2 的误差棒内，原文措辞为 matches or exceeds。TerminalWorld 的 41 道 held-out 从 25 题升到 28 题（61.0%→68.3%），对最强现成 agent 的配对 McNemar p=1.0、对 base 为 p=0.45，附录另承认一个独立 skill-bundle 的 pre-TW 参考 harness 同样达到 28/41。TB2.1 上演化出的 harness 零改动迁到 SWE-bench Verified 得 421/500（84.2%），高出 80.8% 的 fix-skill 参考 3.4 点。四个 delta 中最大的那个需要单独读：WebArena-Infinity 的 1,260 道真实任务上 audit-clean pass@1 从 43.5% 升到 93.0%，同模型的标准 Browser Use 基线为 86.1%，但 base harness 在分应用表里多处远低于该基线（Elation prescriptions 20.0 对 90.8、Gmail 25.0 对 85.0），因此 +49.5 中有多少来自修复一个偏弱的起点、多少来自 harness 演化的净收益无法分离。

机制侧的自陈进一步限定了可引用范围。archive、parent selector、recombination operator 与 inference effort 均未单独随机化，算子级贡献只是 plausible 而非 causal。更关键的是，收益最大的那次 run 里 recombination 反复尝试而每次 merge 都被 revert（gate 共保留 26 次迭代、revert 36 次），增益实际沿一条短的主 lineage 累积——population 与重组这一核心主张恰恰在最强证据所在的 benchmark 上没有生效，只在 TerminalWorld 上有四个 specialist（各解 24/25/26/27 题）合并到 28 题的一次正面记录。TerminalWorld 的训练子集分数从 0.505 饱和到 1.000 而 held-out 只有 68.3%，31.7 点的 proxy 落差是本节表中 workflow/harness 一行标注的 benchmark overfitting 在搜索式演化下的具体形态——被最大化的是 fitness 所用的那个口径，而不是它想代表的能力。无代码或 artifact 释出，被演化的 Monet 为专有 agent。其 action validity 审计另有超出本节的价值，见 §8.13。尚未见独立验证。

#### 7.11.2 非参数 skill 资产路线

SKILL.nb 与 Resource2Skill 相互独立地指向同一结论：可执行 skill 资产的可靠性主要由验收闸门而非生成量决定。SKILL.nb 是非参数路线的具体实例：workflow step 只有通过 environment-observable gate 才被固化，并按 repair burden 自动 demote 或 retire。在 GitLab 版本漂移测试中，frozen-vs-fresh 差距为 −1.7/+0.6 percentage points；去掉 gates 后，hard subset 的回归率由完整系统的 3.3% 上升到 18.6%，说明收益主要来自验收闸门，而不是单纯生成可执行 skill。[[Papers/2606-SkillNb]]

Resource2Skill 把 skill 的来源轴从 agent 自身经验扩展到人类既有多模态资源：tutorial video、代码仓库、文章与参考 artifact 经 vision-capable LM 蒸馏为 4,893 条分层 Skill Wiki 条目，入库前须通过五道 deterministic acceptance gates（schema 完整性、provenance、SHA1 去重、模态一致性、sandbox 可执行性）。在 PPT/Excel/Web/Blender 等七个软件创作 domain、四个 GPT-5.x backbone 的同 backbone 对照中，带 skill 平均 56.8% 对 no-skill 45.0%（GPT-5.4 rubric judge 评分，self-hosted programmatic 执行）；去掉 video 源平均下降 9.5 个百分点而 video 单源即达 66.8%，0→200 条 skill 已获得大部分收益；online 补库仅在缺失能力压力集上有效（41.2%→62.8%），标准集上接近噪声（+0.7 pp）[[Papers/2606-Resource2Skill]]。证据边界：七个 domain 全部经 programmatic 接口执行（openpyxl、bpy、ReaScript 等），无 screenshot 观察与 GUI 动作，对 screenshot-based CUA 只能作为邻接可迁移证据；judge 与被测 agent 同属 GPT-5.x 家族（judge-human 一致性 ρ=0.71 为中等水平），且缺少 matched-budget 原始资源 RAG 对照，蒸馏环节相对"直接提供原始资源"的净价值尚未被隔离。

[[Papers/2606-SkillMemoryBudget]] 从预算侧给验收闸门论点加上更严苛的对照条件：online 设置（每任务都付检索/归纳/注入开销）下，AWM/ASI/ReasoningBank 三种自积累方法在 token-matched vanilla 对照（同预算换 15 步交互上限）面前于 3 模型 × 3 WebArena 域全面失守（Gemini 3 Flash 聚合 50.74% vs 三方法 44.98–47.86%，GPT-5.4-mini 与 Qwen 3.6-27B 同向），WorkArena-L1 上仅 ReasoningBank 追平。机制是双重成本（模块显式调用 + 注入导致的 actor prompt 膨胀，如 Admin 域 98.4K→135.0K）叠加资产污染：AWM 归纳的 workflow 约半数源自失败轨迹（49.5/52.3%）、ReasoningBank 过半 success 标签实为失败轨迹（52.9/59.5%）、ASI 的 skill 验证高假阳（首步失败率跨 9.8–72.2%，失败多被 actor 兜底后坏函数照常入库）。这与 SKILL.nb 的 gate 消融（去 gate 回归率 3.3%→18.6%）互为正反面：现有 online 方法自带的验收环节不合格，合格闸门是这条路线成立的前提。结论边界在 offline 摊销（Resource2Skill 式预构建）之外；此后任何 online skill/memory 增益主张应默认要求 budget-matched vanilla 对照与多 run 方差报告。

skill 的来源轴上还有第三种供给：由领域专家现场演示目标流程本身。[[Papers/2609-OmegaUseSOP]] 把一次专业软件演示录成多模态 trace——事件触发时保存动作发生之前的截图以保留人做决定时看到的界面，坐标类动作用 OmniParser 与 PaddleOCRv5 裁出与点击坐标匹配的 bounding box 作 visual target——再让 VLM 把每个低层事件改写成一句可在未来界面上重新定位的语义指令。这一步刻意不做重新规划：动作类型与坐标都已知，模型只负责把坐标翻译成语义描述，例如把一次文本输入写成"把项目名填进 project-name 字段"而非"输入录制到的文本"。随后由人补两类上下文：软件约定式的 domain guidance，以及"录制时的哪些值应被当作变量而非字面量"的参数槽。执行期做 progressive disclosure，每步只取当前步相关的那部分 SOP，理由是专业流程可能上百步、一次性塞进上下文会同时抬高开销并损伤执行准确率。放在本节的两条既有路线旁，它换掉的是验收闸门的执行者：SKILL.nb 用 environment-observable gate、Resource2Skill 用五道 deterministic gate，而这里语义指令由人审阅、规则由人补写、参数由人标注。

它的评测无法把 SOP 表示的价值与手写规则的价值分开。5 个自建 PVsyst 7.2 任务（气象数据导入、方位角设置、并网系统设置、详细损耗设置、仿真执行）上，w/o SOP 时 Qwen3-VL-235B-A22B-Instruct / GPT-5.5 / Opus-4.7 分别通过 1/5、3/5、2/5，接入 SOP 后三者均 5/5；去掉负责语义翻译的 Reason 模块，Qwen3-VL 从 5/5 掉回 2/5。但论文自述 domain guidance 可以来自对前几轮 agent 失败的事后分析，Appendix B 的两个例子正是专家看到模型出错后补写的，而评测就在同一批任务上做，因此 5/5 里有多少来自表示、多少来自针对这 5 个任务手写的规则在实验设计上不可分。两张表的每格又都是 three trials 的 best outcome、由领域专家人工判定——对一个以可靠性为卖点的系统，best-of-3 恰好把可靠性这个量隐藏掉：三次里成功一次与三次全对在表里长得一样。成本侧完全空白，演示、审阅、写规则、标参数与执行期接管的时间与次数一项未报，于是这条路线最关键的那笔账——把一个流程 SOP 化的一次性成本相对于人直接做 N 次、在 N 为多少时开始划算——无法计算。它引用的 SOP-Bench 与 Workflow-GYM 两个现成的公开专业 workflow 评测都没有使用，跨软件与跨领域迁移证据为零；baseline 是同一 agent 仅凭 user instruction 直接执行的自身对照，全文未与任何已发表方法比较。

#### 7.11.3 GUI 原生的自演化证据线

前两节的机制结论多来自 web agent 与通用 agent，而 GUI 场景自身已积累一条独立的证据线；它覆盖了 §7.11.1 表中的前三类改进对象，但各工作自选环境、自选基线，目前只能按改进对象分组阅读，不能横向排序为一条能力曲线。

| 工作 | 改进对象 | 演化信号来源 | 报告增益 | 主要边界 |
|:--|:--|:--|:--|:--|
| [[Papers/2600-UiVoyagerSelfEvolving]] | model weights | RFT 后用成功/失败轨迹的 fork point 做 group-relative self-distillation | 4B 模型 AndroidWorld 81.0% Pass@1 | 单 benchmark；消融的具体数值在可核查材料中未给出，组件归因无法核对 |
| [[Papers/2602-ACuRL]] | model weights | 自主探索 + curriculum 任务生成 + CUAJudge 判定 | 跨环境顺序学习 19.5%→25.9%（UI-TARS-1.5-7B）、22.0%→31.7%（Qwen3-VL-8B） | 不遗忘只在自选六环境内衡量，通用能力是否退化无数据；归因于约 20% 参数稀疏更新属相关性观察 |
| [[Papers/2604-SkillDroid]] | parameterized executable skill | Android accessibility-tree 轨迹编译、运行时匹配与失败触发重编译 | 固定 GPT-4o-mini、150 轮、每轮最多 20 步、同程序检查器：128/150 vs 93/150；平均 LLM 调用 5.8 vs 11.3 | Android emulator、单应用任务；79/79 是未完整回退的条件统计，另有 29 次回退；Create Note 检查器描述只含前台应用与可见标题，未证明正文持久化；没有旧技能保留矩阵 |
| [[Papers/2504-SkillWeaver]] | executable skill | 自主探索后 practice/honing，再蒸馏成 API | WebArena 相对 +31.8%，真实站点 +39.8%，跨 agent 迁移最高 +54.3% | 站点改版使已固化 API 失效；无预算对齐对照 |
| [[Papers/2500-GuiExplorerAutonomousExploration]] | retrieved knowledge | 自主探索挖掘 transition-aware knowledge，training-free | SPA-Bench 53.7% / AndroidWorld 47.4% | baseline 数值与组件消融在可核查材料中未给出；覆盖度受探索质量约束 |
| [[Papers/2601-MAGNET]] | retrieved memory | 视觉外观↔功能语义绑定 + 占位符 workflow + 遗忘式检索评分 | AndroidWorld 42.62%；三轮迭代 31.14%→40.98% | 双层记忆合并消融仅 +2.03% SR，与"记忆解决 drift"的表述有落差；依赖成功轨迹，冷启动失败的新 domain 无效 |
| [[Papers/2607-KnowActGUIClaw]] | memory + skill | 部署中积累、经状态校验后入库，全程无训练 | MobileWorld GUI-Only 64.1%；蒸馏资产跨模型迁移使 Qwen3.5-35B 由 37.9% 升至 41.0% | 主结果依赖自建 benchmark；memory 对小模型增益远大于大模型（+9.7 对 +2.6） |
| [[Papers/2606-LearningFromFailure]] | workflow / harness | 失败轨迹诊断后归纳四类可执行修复策略 | OSWorld 100-step 42.3%→48.9%，无需训练 | 诊断质量高度依赖所用 meta-controller；单篇结果 |
| [[Papers/2605-SEGA]] | memory + model weights | 三层记忆检索采轨迹 → hindsight relabel → SFT + GRPO 变体，迭代三轮 | ScreenSpot 89.0、AndroidControl-High 75.8、AndroidWorld 39.0；三轮 28.6→34.5→39.0 | baseline 全部引自 UI-TARS 论文而非同设置复现；无 seed 无方差、AndroidWorld 无 step budget；记忆消融与 token 预算未分离 |
| [[Papers/2609-RSIAgent]] | retrieved memory | 目标任务条件化的 curriculum 出题 → 隔离 context 的 LLM verifier 判 PASS/FAIL/UNVERIFIED → 由产生经验的 actor 蒸馏并对账后写入无 schema 的 markdown 记忆，training-free | OSWorld 2.0 offline 82 任务 partial 71.97→78.98、binary 37.80→42.68；ALE Near-term partial 83.75→84.82 | 记忆按目标任务从空建起、评测前冻结，摊销为 per-task 而非 per-environment；主表由真实 RSI 结果与保留基线拼接（OSWorld 41/82、ALE 19/67），且只给基线未满分的任务分配探索；无 equal-compute 对照；verifier 准确率未量化 |
| [[Papers/2610-GUIHARVEST]] | workflow / harness | 每个 Search 任务重复执行 3 次，对齐成功与失败 run 的逐步截图定位分叉步，跨任务聚类为 behavior mode；补丁须先写可证伪的行为预测，再过 score hard gate 与 LLM 判定的 behavior soft gate | OSWorld-Verified sealed Test 六个冻结 backbone +1.49~+10.16（Qwen3-VL-32B Full 38.61→50.94）；冻结 harness 迁到 WAA 50 步，GPT-5 50.88→64.75 | optimizer 只跑一次、无重跑方差；推理成本对比不含四角色 Claude Sonnet 5 的优化开销；Task Card 向 optimizer 暴露 feasibility 标注与公开 hint；behavior soft gate 准确率未单独评估 |
| [[Papers/2609-EvoSkillGUI]] | executable skill | 执行中即时改包 + 同 backbone 信息隔离 critic 诊断失败 → executor 按诊断改 plan / 备用定位 / 恢复规则文件，每题最多 3 次执行，training-free | MobileWorld GUI-only Qwen3.6-Plus 53.3→69.5（四模型 +7.6~+16.2）；OSWorld-Verified 两个 8B 模型 +8.1 / +10.5；同 token 预算 pass@3 为 62.8 | 除 pass@3 一项外主表为多次执行对单次执行；停止信号来自 critic 自评（审计正确率 80.4%）；消融单模型单次运行 |
| [[Papers/2611-ScienceCUA]] | workflow skill + reference library | 文档构建初始库；用失败历史引导探索，回查文档补知识，只在重置环境、无历史的 fresh session 中验证单条改动 | ScienceBoard-Verified 自托管科学软件环境、任务 evaluator 判定；同 backbone 初始库→演化库：Grok-4.6 44.70→54.59%，GPT-5.5 57.16→65.81% | 同软件、同操作族的不同目标与参数；对 SkillCAT 仅 +1.57 / +2.07 pp，单次运行、无方差，演化预算是否对齐未说明 |

被 ICML 2026 接收的 SE-GA 值得单独一读，因为它把"GUI agent 自演化"这个词当前的实际所指摊开了：闭环是三轮离线重训，每轮用上一轮采到的轨迹重新更新 LoRA adapter，主干冻结。论文在引言里提出 test-time memory 可作为推理期 buffer、"无需即时重训"地在线演化，但全文没有任何实验把这一部署期效应与训练轮次分离；三轮曲线 28.6→34.5→39.0 与"用更多自采数据多训两轮"在观测上等价。它的动机陈述同样只是引用而非测量——全文未测过策略漂移或适应速度，因此可以作为方法样本，但不能作为"静态策略在动态环境中失效"的证据。其记忆消融也复现了本节的记账问题：为容纳三层记忆，prompt 上限专门开到 6144 token，而去掉记忆的对照同时拿掉了内容与这部分预算，12.4 个百分点里有多少来自记忆内容无法判断。引用其消融时须写"去掉 Stage II 自演化训练"而非"去掉 MASE"——主文标注为后者的那一行与附录中只移除 Stage II 的变体逐格相同。

这条线上唯一被多次独立触及的机制性结论，与 §7.11.2 从 web 侧得到的结论同向：增益来自校验环节，而不是积累本身。KnowAct-GUIClaw 的 skill 只在状态校验通过后入库，MAGNET 用遗忘评分主动淘汰过期条目并测到初始来源占比三轮内由 100% 降至 26% / 18%，Learning-from-Failure 则把"诊断—开方"这一步本身当作 gate；三者分别从入库、退库与修复三个位置实现同一功能。相反，缺少这一环节的形态在 GUI 上同样失效：把历史整屏截图直接 prepend 作为视觉记忆，虽使 OSWorld accuracy 由 18.3% 微升至 20.4%，却把失败构成从 state-level 推向 action-level（hidden operation 67.1%→78.8%、grounding 27.5%→36.1%），改存 action-relevant crop 后四类失败才全面下降 [[Papers/2606-NaiveVisualMemory]]（详见 §6.9.1）。这说明在 GUI 上评估记忆或 skill 的价值时，聚合成功率的分辨率不够——应报告失败构成的迁移，否则一个净增益里可能同时藏着一项被加重的失效。

[[Papers/2609-RSIAgent]] 在 desktop 侧补了一个新形态，也把上述记账问题推到更尖锐的位置。它的信息边界设计是本节所见最干净的一套：verifier 看不到 actor 的私有推理与记忆、探针跑在 checkpoint 保护的副本上查完即还原、curriculum 只拿记忆的一次性副本且无权写回、官方 evaluator 在所有 agent context 之外且不回传分数；并行探索阶段同一 wave 共享不可变记忆快照、全部判完后按指定顺序串行提交更新。这套边界本身值得被后续 memory 类系统复用。但**它的摊销结构不是环境级的**——记录的三条轨迹均起于空记忆、各自只服务一道目标任务，curriculum 在两个阶段都以目标 query 为 context，深度阶段更是直接反复练习那道最终被打分的题。因此它证明的是按题定制的 test-time search 加笔记，而非"适应一个新环境、此后所有任务共享"；成本按题付而不是按环境付一次，论文未报告同一份记忆服务多道任务时第 k 道的边际探索成本。这条区分对本节的分类有直接后果：`context / memory` 这一行下的工作须先说明记忆的复用边界，否则其增益与推理期搜索无法分离。

它同时提供了本节最缺的那类对照。GameCraft-Bench 的 40 个任务上，四个 generator 各有一组同起点同 backbone 的两级拆分：agent harness 相对基线贡献 +5.07 / +11.33 / +14.18 / +12.52，自改进机制在其上再贡献 +3.44 / +3.76 / +3.99 / +3.64——机制的边际贡献稳定在 harness 的三到四分之一。主表上同向：ALE 中不含自改进的 harness 已达 83.75、越过同表 GPT-6 Astra 的 82.26，机制只再加 1.07；OSWorld 侧则相反，w/o RSI 的 71.97 低于 GPT-6 Astra 的 72.60，须靠 +7.01 才推到 78.98。这正是 §7.11.1 中 Ouroboros 与 DarwinX 都未建立的 causal attribution 在可得条件下的形态，而它给出的答案对整条线不利：**当 harness 与机制被拆开报告时，大头出现在 harness 一侧。**

证据边界须与数字同引。基线是"关掉探索与持久记忆"而非等预算对照，RSI 条件额外消耗 8 个以上并行探索 project 与若干轮深度探索，论文只给单次运行的上限（65,536 token 响应上限、500/2,000 iteration、36,000/86,400 秒看门狗），无任何探索阶段的 token 总量、费用或 wall-clock 汇总，作者自陈 "not a matched-budget estimate"。主表的聚合口径在构造上偏乐观：只有基线未满分的任务被分配探索、满分任务原地保留基线分，于是"只能跌的"被冻住而"只能涨的"被投入算力；跨系统对比亦非 matched protocol（作者自述），且 ALE binary 上 RSIAgent 的 50.75 低于 GPT-6 Astra 的 52.24。verifier 为 Kimi-K3 自判，全文无准确率或与官方 rubric 一致率的任何量化，而其失败分析自己记录了 verifier 误判 PASS、错误规则被写进记忆并在后续 run 继续复用的具体案例——这恰是 §7.11.2 所要求的"合格闸门"缺席时的失效路径，也说明这条路线的净值在 verifier 更弱的模型上可能为负。标题中的 recursive self-improvement 在正文里不成立（权重固定、agent 架构与 prompt 全程不变、记忆评测时冻结，不存在 generation ≥2），该术语错位见 [[Topics/SelfEvolvingAgents-Survey]] §7.5。尚未见独立验证。

[[Papers/2610-GUIHARVEST]] 把 harness 演化的诊断信号换成了执行方差本身。冻结 backbone 时，11.8–20.4% 的 OSWorld 任务在 3 次重复执行中成败翻转（Qwen3-VL-32B 最高），多数系统把这部分当噪声平均掉，它则把同一任务的成功 run 与失败 run 按截图逐步对齐，取出决定性的那一步作为证据。两组消融说明这一选择不是装饰：只用单次执行做证据，Test/Full 从 53.18/50.94 降到 47.44/43.12；重复次数 K=1 选出的 harness Full 为 43.1，K=3 为 50.9，K=5 为 49.7，选择用的标准误由 1.61 降到 0.93。另一组消融直接测到了在小 split 上按分数 hill-climb 的代价——只保留 score hard gate 时优化跑满 9 轮，最终 harness 反而更差（49.36/48.08）。数据划分本身也照顾到了这一点：361 题按 domain 分层切为 Search 80 / Validation 80 / sealed Test 201，头条数字全部来自 sealed Test。

与同类优化器的比较是本节少见的同起点对照：同一 Qwen3-VL-32B / Agent S3 起点、同为 Claude Sonnet 5 与 10 轮上限，Self-Harness 的 Test 为 45.02、Meta-Harness 为 47.40、GUI-HARVEST 为 53.18。这是轮次对齐而非预算对齐，三者每轮的 rollout 与 token 消耗未报告。增益在 backbone 间分布不均：通用与前沿模型 Full 提升 6.91–12.33，被 post-train 到原生坐标协议上的 OpenCUA 只有 3.53–4.68（作者的归因属推测）；被晋升的补丁中有一部分是具体的 runtime 修补（如 OpenCUA 的 zero-duration drag 归一化、`computer.*` 到 `pyautogui.*` 的 API 映射），因此增益里有多少是"自动发现本该有的 bug fix"、对已调优 harness 还剩多少空间，现有数据无法回答。作者自己的失败分析给出这条路线的天花板：残余错误逐渐集中到"动作执行成功、但对象或路径错误"，这类错误在截图与日志里看起来都正常，harness 没有本地信号触发恢复；而 behavior soft gate 也由 LLM validator 判定、准确率未单独评估，二者可能共享同一个盲点。Task Card 向 optimizer 暴露了 feasibility 标注与公开 hint，而 infeasibility misjudgment 恰好在六个 backbone 上都出现并被针对性修补，benchmark-specific 拟合的风险论文未讨论。尚未见独立验证。

[[Papers/2609-EvoSkillGUI]] 给出了本节唯一一组与重复采样对齐预算的对照，也因此最能说明"改 skill 再试"相对"再试一次"值多少。它把 skill 拆成 plan、备用定位、恢复规则与失败案例等独立文件，失败后由同一 backbone 在独立 session 里充当 critic——只看指令与执行轨迹，看不到 skill 包、executor 推理和 ground truth——再由 executor 按诊断改对应文件，每题最多执行 3 次。MobileWorld GUI-only（排除 12 个 Google-proxy 任务）上 Qwen3.6-Plus 的 pass@1 为 53.3%（33.20M tokens），三次独立 rollout 的 pass@3 为 62.8%（103.00M），EvoSkill-GUI 为 69.5%（94.75M）；在 87 题建库、30 题 held-out 的设置下为 22/30 对 pass@3 的 12/30。这比主表更有分量：主表 OSWorld-Verified 与其余三个 MobileWorld 模型的增益都是"最多 3 次执行"对 base model 单次执行，其中有多少只是多试了两次，论文没有给出答案。组件层面，去掉 critic 的信息隔离从 69.52 降到 60.95，去掉执行中即时修订降到 62.86；按失败类型统计，plan 错误 16/23 可通过改 plan 文件修复，grounding 错误 6/12，缺失恢复分支只有 1/4——上文"校验环节决定增益"在这里落到了诊断的定向性上。

但它的闸门是自评。循环在任务"成功"时停止，而成功由这个 critic 判断；人工审计 143 条 critic 判断的正确率为 80.4%，至少 4 例把失败判为成功并提前终止。论文没有说明最终成功率计的是 critic 终止时那次执行还是最后一次执行，也没有说明迭代之间是否调用官方 evaluator；附录一个案例写入失败文件的内容含有该题的 ground truth 值，与 critic 不见 ground truth 的约束不一致，来源未作解释。若评测信号进入了循环，同预算胜过 pass@3 的结论就要按"带 oracle 反馈的重试"重新理解。其余边界：消融与预算对照都只在 Qwen3.6-Plus、单次运行上做，约 105 题中一题约合 0.95 点；OSWorld 上 GUI-Owl-1.5-8B 的 +8.1 中 VLC 一个 domain 由 43.8 升到 86.5，同时 OS 与 Qwen3-VL-8B 的 Thunderbird 出现下降；正文称三轮达到 69.5%，而轮次曲线上第 3 轮为 68.6%、第 5 轮才到 69.5%。原文一致性已核查，尚未见独立验证。

[[Papers/2611-ScienceCUA]] 用软件文档构建两类可检索条目：Skills 记录操作流程，References 提供命令、语法与参数约束。在 108 道演化任务上，失败历史用来引导探索，但候选改动必须在重置后的环境中单独验证，新会话不接收历史或诊断；探索、候选提交验证和合并验证的预算上限均为 3 次。合并后的库冻结，再测 168 道不同题目，因此结果衡量的是同一批软件和操作族内的复用，而不是在测试题上重试。去掉失败历史后，Grok-4.6 / GPT-5.5 的成功率分别由 54.59% / 65.81% 降至 48.20% / 60.42%，但没有独立消融候选准入验证。各演化任务从初始库出发，候选在任务结束后才统一合并；实验没有测试更新后的库能否让下一轮更新更有效。

SkillDroid 的直接复用证据与失败修订证据应分开：模板以结构化控件定位与程序检查结果为条件执行，故模型冻结时重复任务可减少推理调用；作者报告三个技能重编译后达到 100% 通过率，但未给该个案分母或冻结技能库消融。其完整 150 轮比较支持当前任务复用，不能证明跨版本泛化、旧能力保持或全技能库的持续净收益。附录 F.1 排除两类任务后的 136 轮与逐任务表重算的 127 轮不符，因此只比较完整实验（[[Papers/2604-SkillDroid]]，Table 3、Appendix C/E/F.1）。

这条线当前最硬的缺口是记账口径，而非方法多样性。上表只有 EvoSkill-GUI 报告了演化闭环自身的 token 开销并与同预算 pass@3 对照，而且只覆盖 MobileWorld 上一个模型，其停止信号还是自评；其余工作未报告与基线对齐的完整演化预算；唯一施加了 token-matched 约束的工作在 WebArena 上让三种自积累方法全面失守 [[Papers/2606-SkillMemoryBudget]]，而该结论尚未在 desktop/mobile GUI 上被复制。更值得警惕的是增益的成分：在非 GUI 但做了 artifact 级审计的设定里，唯一稳定超出噪声的大幅提升（SpreadsheetBench 三模型 +28.8~+37.7）所保留的内容是 openpyxl 用法、写回后重开校验这类环境使用规程，其中一条被选中的 skill 甚至直接写着绕开该评测沙箱导入路径报错的 workaround，且这条 workaround 本身就建立过一次 validation 新最优；相应地，其 transfer 增益在分布偏移最强的一档只剩 +2.9 [[Papers/2607-RethinkSkillEvolve]]。GUI 侧的自演化工作普遍在自建环境内闭环，因此同样需要回答被固化下来的究竟是任务能力还是这套 harness 的使用规程。上表只有 GUI-HARVEST 做过更换沙箱的检验：在 OSWorld 上演化出的 harness 冻结后只换平台 adapter 迁到 WindowsAgentArena，Qwen3-VL-32B 38.21→44.68、GPT-5 50.88→64.75。这说明演化结果至少部分超出单一沙箱的使用规程；但迁移方向是 Ubuntu 到 Windows 的同类 desktop office 任务，被演化的又正是 harness 本身，更换 harness 的复现仍然无人做过。RSIAgent 从另一侧逼近了同一问题：它没有换 harness，但把 harness 与自改进机制的贡献拆成两级报告，得到的比例（机制约为 harness 的三到四分之一）说明这个记账口径不是形式要求——只要拆开报，结论的重心就会移动。因此本节可以确认"GUI 自演化的多条路线各有正向记录"，以及在一个 mobile 设置下按失败诊断改 skill 胜过同预算的盲目重采样；但尚不能确认其中任何一条在同预算下优于把预算直接花在更长交互或更强基座上；这是 §11.4 列为待检验的首要问题。

### 7.12 Continual Learning

跨 UI version 与 domain 的长期顺序适应仍是本章证据最薄弱的方向（另见 §7.15），目前只有单点证据而无系统比较。

[[Papers/2602-ACuRL]] 是其中最贴合该 framing 的一项：它显式施加 platform migration（Ubuntu→Windows）、software update 与 resolution shift 三类漂移而非仅做分布迁移，在 LibreOffice Calc 上观察到相对掉点最高约 51%，经三轮迭代后大幅恢复（原文报告相对提升最高约 +145%，需对照低基数解读）；配套的 CUAJudge 在 288 条轨迹上与人评一致 93.7%，使无 ground-truth 环境下的持续学习闭环成为可能。其 forgetting 缓解被归因于 RL 只实质更新约 20% 参数，但论文未做对照实验排除 RL 目标或 KL 约束等混杂因素，该机制断言强度有限；尚未见独立验证。[[Papers/2600-ContinualGuiAgents]] 与 [[Papers/2600-UiMemSelfEvolving]] 在本综述的证据范围内主要提供 problem formulation 与系统形态，尚无可用于跨论文比较的 source-verified 数字。

逐应用适配的另一种监督来源是软件用户手册。[[Papers/2610-MAGEManuals]] 让 GPT-5.4 从每个手册 section 生成"setup + main"任务及步骤计划，setup 在空白界面上造出 main 所需的数据，因此无需人工准备初始环境；CUA 带计划 rollout，VLM judge 只看最后 5 张截图给二值奖励，再以 GRPO + LoRA 逐应用训练。OSWorld 的 Calc、Impress、Writer、GIMP、VSCode 五个应用上（50 步、5 次运行、micro-average），UI-TARS-1.5-7B 从 36.83 提到 47.31，EvoCUA-8B 从 47.54 提到 53.67；在与训练手册独立构建的 30 题 Slack 测试集上分别提高 22.66 与 18.66 点，但 Slack 由 Gemini 3.1 Pro Preview 看截图判定，而同类 judge 与 OSWorld 规则评测器的一致率为 79.82%。Calc 消融显示训练单独几乎无效（14.47→14.89），增益主要依赖推理时的手册计划（仅计划 25.53，两者合用 34.04），所以它更接近"计划条件化的适配"，还不能当作脱离 planner 也成立的策略更新证据。每个应用的平均成本为 \$37.83 API 费用加三张 H100 上 46.62 小时；论文未检查手册生成任务与同应用 OSWorld 测试任务的重叠。它与 ACuRL 一样是单次适配而非顺序适应，也没有测遗忘。

邻接领域的阴性结果为这一方向标出了必须预先排除的解释。ContinualSkillBench 在五个非 GUI domain 上测得顺序执行相对独立执行的 +0.136 normalized reward 里，纯保留上下文与反馈的 in-context 对照已拿到 0.605，显式 skill 库的 0.602 在总量上不可分辨 [[Papers/2608-ContinualSkillBench]]。它的 domain 与 harness 都与 CUA 不同，不能直接外推；但它给出的对照设计是 GUI 侧持续学习工作目前普遍缺少的——若不与"只保留上下文"的基线比较，顺序适应的增益无法与跨 UI version 的知识复用区分开。

### 7.13 Distillation and On-Device

Distillation 在训练侧用于把 policy support 之外的 teacher correction 写入较小模型，on-device 路线则试图降低运行时参数量、延迟与外部服务依赖。两者的共同问题是压缩不能只保持单步 grounding，还必须保留长程状态、恢复和安全边界。

TeachStop 表明 self-distillation 可以安装 sparse reward 无法自行发现的 correction，但开放式生成行为的稳定性显著弱于固定动作。[[Papers/2607-TeachStop]] Ferret-UI Lite 探索 compact end-to-end on-device GUI agent，并结合混合数据、RL 与 inference-time visual tools；现有证据足以支持其研究定位，却缺少 source-verified latency、energy、memory footprint 与长期真机评测，因此不能把小参数模型直接表述为已完成可部署验证。[[Papers/2500-FerretUiLiteLessons]]

近期工作 [[Papers/2605-LiteGUI]] 用 reinforcement learning 蒸馏出紧凑 GUI agent，指向端侧/低成本部署方向；real-device latency/energy 等硬指标仍缺 source-verified 证据，且暂未检索到独立验证。

Distillation 的另一条问题线不是"压缩多少"，而是"监督分配给谁"。[[Papers/2607-MAGA]] 把这一分配失衡做成可测量的量：GUI response 中真正被执行的 structured action 只占 3.9%–7.1% 的 token，在常规 routed on-policy distillation 的均匀加权下也只拿到 4.0%–7.0% 的蒸馏信号，而参数合并类方法（Model Soup、TIES）在三个 domain expert 判断分歧的样本上会把动作成功率相对单个专家压低 10–24 个百分点。其做法是按 action 结构重分配 token 权重——rollout 动作全对则整条移出蒸馏，type 对而参数错则放大整个 action span，type 错则只放大 type 并 mask 掉参数（错误 type 选中的参数 schema 语义上无效）——并在训练时只给被路由到的 teacher（不给 student）追加一条仅含正确 action type 的 hint，因此 student 的输入输出分布不变，改变的只是 advantage 中的 teacher 项。8B 规模在 MobileWorld GUI 子集 117 题 / OSWorld 全集 369 题 / WebVoyager 140 题子集上为 34.2 / 45.3 / 74.3 SR，mean SR 51.2%、Teacher-Normalized Score 99.9%，较最强 baseline [[Papers/2607-UIMOPD]] 的 49.2 / 95.4 高 2.0 / 4.4。比主表更有信息量的是一次 oracle 干预：136 条 action type 预测错误的 response 中，只把 type 替换为 ground truth、参数仍由 frozen student 重新生成，就救回 68.4%（需要坐标参数的 87 条救回 57 条），说明失败大量落在离散 type 决策而非参数生成能力上——这条证据独立于 SR，直接支撑"优先加强 type 监督"的设计而非事后合理化。

证据边界需与数字同列。三个 benchmark 分别只有 117 / 369 / 140 题，MobileWorld 上 1 题约合 0.85 点，ablation 中 1.4–3.4 点的差异只相当于个位数题目，论文未报 seed 或多次运行方差。训练侧的"正确性"门控是 offline single-step 的 rule-based exact-action 匹配（action type 与全部必需参数都被接受才算通过，无部分给分），不是 live 交互的 task success；这意味着同一界面状态下的合法替代路径会被判错并触发放大监督，作者亦自陈 single-step 训练与真实多步执行不对齐。2B 规模上融合远未追平专家（MAGA mean SR 25.3 / TNS 77.1，teacher mean 32.6），"与 teacher 平均性能相当"只在 8B 成立。343k 训练数据因隐私与 NDA 不可发布且无公开代码，外部只能在自有数据上重实现，尚未见独立验证。

同一套机制随后被搬进了生产规模的 foundation agent。[[Papers/2608-UIVenus2]] 的 MOPD 用的是同样的 Structured Action-Aware Distillation（动作全对则抑制蒸馏信号、type 对参数错则加强整个 action span、type 错则强化 type 并 mask 下游参数）与同样的 teacher-side action-type conditioning（正确 type 只拼进 teacher prompt，student prompt 与推理路径不变、推理时不可得），MAGA 的全部 8 位署名作者都出现在 UI-Venus-2 的作者列表中，单位同为 Ant Group。按内容判断这是同组的规模化落地而非独立复现：UI-Venus-2 全文没有任何 ablation，9B/27B 的 benchmark 成绩无法分离出该加权方案的贡献，因此上文那次 oracle 干预（136 条 action type 错误里只换 type 就救回 68.4%）仍是这套设计唯一的机制证据。它新增的信息是另一类——该方案能在 mid-training + 分域 offline RL + 多 teacher 合并的完整 pipeline 里跑到 27B 且权重已开放，而不是它在受控条件下有效。

分配问题的另一维不是"给哪个 token"而是"在哪些 rollout 上、用什么信号蒸馏"。[[Papers/2608-GatedHindsight]] 把成功轨迹里被丢弃的 next screenshot 当训练期 privileged information：一个与 student 共享参数、仅多读下一帧观测的 hindsight teacher 逐 token teacher-forcing 重打分 student 的 on-policy rollout，只有当 prefix-only student 失败（step-reward R(y)<τ_succ=1.45）且 teacher 借该未来帧的 top-1 解码恢复出 demonstrated action（坐标容差 δ=20）时，其分布才作为蒸馏目标（generalized JS，L=L_GRPO+0.1·L_GHD）——特权信息只在训练期存在，部署时 teacher、未来帧与 gate 全部移除，推理零额外开销。Qwen2.5-VL-7B / Qwen3-VL-8B 两 backbone、AndroidWorld 与 AndroidLab 上稳超 GRPO（AndroidLab-8B SFT 39.13、GRPO 37.43、GHD 54.11——纯 GRPO 在该 hard subset 上反低于 SFT 起点，与 [[Papers/2607-GRPONullWebAgent]] 的 GRPO 受 policy-support 约束同向）；最有信息量的消融是"只给 next screenshot 优于连 reference action 与 reasoning 一起给"（+7.42 vs +5.62，8B AndroidWorld），指向起作用的是让 teacher 看见动作后果、而非直接把答案喂进监督。其 teacher 与 [[Papers/2608-ROPSD]] 同构——都用参数共享、条件化 privileged information（一为 hindsight 观测、一为反思文本）的 self-teacher，并都只在 student 失败处 gate 蒸馏——区别在 GHD 是训练期离线增强、R-OPSD 是 test-time grounding 适应。证据限 mobile step 级任务、两个 Qwen backbone 与约 6–7k hard 样本，未向多步延迟反馈或桌面/网页外推，代码未释出，尚未见独立验证。

### 7.14 Inference-Time Planning, Reflection, Search

Inference-time optimization 不修改权重，而是通过规划、主动验证、局部搜索、回退与 workflow fallback 改变一次任务中的控制流。它能在训练覆盖之外处理错误，却会增加环境交互成本，并受到不可逆动作与 verifier 误判的约束。

BacktrackAgent 在每步动作后检查 outcome page，由 rule verifier 与 learned judger 决定是否回到执行前状态并重写动作；其证据支持"真实状态转移比 simulated outcome 更适合驱动 reflection"，但回退深度固定为一步，且 benchmark 环境绕开了真实 GUI 的不可逆操作。[[Papers/2505-BacktrackAgent]] VAGEN 将验证者本身变成能够调用 screenshot、shell、Python 与 GUI action 的 agent，使 inference-time search 可以主动获取 hidden evidence。[[Papers/2602-VAGEN]] SKILL.nb 则在 code、natural-language procedure 与裸意图之间执行 gate-conditioned fallback，将 search 从动作级提升到 workflow implementation 级。[[Papers/2606-SkillNb]]

控制流之外，inference-time 还有一个更基础的分配问题：每步的采样与仲裁预算该花在哪。[[Papers/2602-CATTS]] 给出 web agent per-step test-time scaling 的直接测量：WebArena-Lite 上 majority vote 从 N=1 的 38.8% 到 N=10 的 43.2% 即饱和、N=20 反降 0.2 点且 token 翻倍，Plan-and-Act 架构同样非单调；LLM arbiter 也不是免费改进——在 top1/top2 margin >0.7 的高共识步骤上被 arbiter 推翻多数票的任务成功率 35.0%，零推翻的 46.9%（p=0.026，观察性且样本非独立）。据此只在 vote 分布熵超阈值时才调 arbiter，matched-compute 下领先同预算最好基线约 3.3pp；但其可辩护增益是全阈值平均的 +2.4pp（τ 在评测集上选、无 held-out split），abstract 的 +9.1% 对标的是便宜 4–8× 的 ReAct N=1，两个口径不应混读。[[Papers/2603-Ares]] 把同一分配问题移到 reasoning effort 档位：1.7B router 每步预测 low/mid/high，标签来自"锚定最短成功轨迹、逐步回放找能复现参考动作的最低档"，WebArena 上 +1.5 acc / −45.3% agent 侧 token；其最可迁移的产出是 effort 需求的结构分布——`go_back` 与 `branch` 这类纠错/重规划节点的 high 占比最高，早期导航步以 low 为主，即算力应向自我纠错与重规划的 decision point 倾斜。两篇共同的记账缺口是自身开销：CATTS 的 token 账未与轨迹长度效应拆分（其节省可能主要来自成功导致的短轨迹），Ares 的 router 每步独立 prefill 全部历史与观测、却不在任何报告数字之内——引用两者的节省幅度前必须加此限定。CATTS 测得约 42% 的步骤 top-1 投票概率 >0.9，说明均匀 per-step 预算天然浪费；把 gate 从仲裁阶段前移到采样阶段（自适应 N）是两篇都未做的下一步。

本地小模型上，同样的递减来得更早。[[Papers/2607-LocalCUAScaling]] 在 OSWorld（361 题、纯截图、单次运行）上对四个 7–30B 本地模型扫了截图历史长度 H、步数上限 S 与两段式的候选计划数 P：四模型平均成功率 H=0/1/4/8 为 17.82 / 25.18 / 28.56 / 27.16，相对 prompt token 涨到 3.57 倍，收益几乎都来自 H 从 0 到 1；S 从 15 到 100 平均成功率为 24.44 / 25.17 / 24.91，token 涨到 5.50 倍。失败构成的迁移比准确率更有信息量：Qwen3-VL-30B-A3B 的 max-step stall 随 H 从约 270 题降到约 150 题，同期成功只从约 67 升到约 106，false success 从 0 升到约 92——多给的历史主要把"卡到步数上限"换成了"在错误状态提前停下"。这与"历史缓解循环、不改善终止判断"一致，但 false success 是按结果定义的计数，论文没有单独测量终止判断。两段式（Qwen3-VL planner + GTA-1-7B grounder）在 H≥1 时低于单 agent、同 H 下 token 多 3–5 倍，P 从 1 加到 4 只部分挽回；H=0 时两段式反而持平或略高，正文"各历史长度下一致劣于"的表述与其图不符，可辩护的结论是"弱本地 planner 加严格输出格式会拖累"，不是"分解本身有害"。全部数字为单次运行的图读数，同一配置在不同图中相差数个点，只宜引用趋势、不宜跨图拼接。

预算之外还有一条独立的轴：仲裁时到底看什么。一类做法是在执行前用 world model 预测每个候选动作的 next state，让 ranker 比较预期后果而非只比较动作本身。[[Papers/2609-DiscriminativeWM]] 指出这条路线现有实现的目标函数与用途错位——WebDreamer 的自然语言 transition summary、WebWorld 的 AXTree 快照都用 supervised next-state prediction 去拟合一个人为选定的状态格式，而 ranker 需要的是"能把候选动作的后果彼此分开"的表示，复刻目标字符串的 loss 并不度量这件事：summary 可能压掉恰好用来区分本动作的那一处变化，full AXTree 则把真正变了的部分埋进大量未变的页面结构里。其替代目标是 predicted-state matching——world model 自由生成文本表示，一个拿不到 instruction、history、current state 与 queried action 的固定 judge（训练时为 Qwen3-32B）只凭该表示在两个真实 next state 之间二选一，选中即得分（$R=R_{\rm match}+0.4 R_{\rm fmt}$），以此做 GRPO。目标里没有状态格式，判别信息是否自带就成了被直接优化的量。最干净的一条证据是同基座同数据的对照：目标换成"生成完整 AXTree"的 SFT 在两选一上只有 47.77%，低于 50% 的随机水平，而 predicted-state matching 为 80.80%（WebDreamer-7B 74.51、WebWorld-8B 70.17），差距因此可归到目标函数而非数据规模。下游有两级证据：WebPRMBench 上做同 backbone 受控对比（全部 Qwen2.5-7B、同 answer-only preference 训练，只换 next-state 信息），Avg BoN 55.80 → 67.63（WebWorld 状态）→ 72.70，Avg Pairwise 82.02 → 85.48 → 89.36；WebArena-Lite 端到端用 GPT-4o 作 policy、三个 setting 在同一 harness 内实现，ReAct 13.94% → Bo5 21.82% → Bo5 + state matching 28.48%。

三条边界与这些数字同列。其一，reward 完全由一个 LM judge 定义，换 judge 后对 WebDreamer 的领先从 +6.29 收窄到 +3.21（Llama-3.1-70B），方向与"部分收益来自对训练 judge 的适配"一致；作者用三个 judge 的一致性做交叉检查，但 [[Papers/2607-OSReward]] 测得的 top judge 间 pairwise κ≈0.71（同家族 0.731 / 跨家族 0.709）说明这类一致性排除不掉共享偏置，非 LM 的程序化判别轴（例如 AXTree diff）本文未提供。其二，受控对比中它的 Avg BoN 72.70 低于 WebArbiter-7B 的 74.60（论文措辞是 competitive 而非超越），且在离 WebArena 最远的 WorkArena 子集上 62.26 反低于 WebWorld-8B 的 64.32——四个子基准里唯一一次翻转，与"训练数据（Go-Browse）和端到端评测（WebArena-Lite）同源于 WebArena、train/eval 只做域分层而非环境分割"这一外部效度缺口同向。其三，Bo5 → Bo5 + state 的 +6.66pp 缺一个把"看见正确后果"与"ranker 多读了一段与动作相关的文本"分开的对照（喂打乱的 predicted state 或等量无关 token），而每步 5 次 world model 前向的时延与 token 开销全篇未报——这恰是 WebDreamer 当年相对 tree search 的核心卖点所在的那条轴。代码、数据与 checkpoint 截至核查时全部标 Coming soon，尚未见独立验证。

跨尝试反思在 GUI 上该带什么过去，有了一组同 backbone、同起点的配对测量。[[Papers/2609-AnchorGUI]] 在 AndroidWorld 上固定 episode 内 agent、只换尝试之间携带的内容，每次重试经官方 init 重置到同一任务初始状态，最多三次：不带任何内容的盲重试第三次成功率 62.9%，把上一次完整轨迹前置 62.6%，Reflexion 式自由反思 64.4%，只把预期落空步的截图连同失败原因交给蒸馏器产出规则与修正计划 69.2%；换 ReAct 做 episode 内 agent 时排序相同（53.7 / 53.4 / 55.2）。两个拆分值得单独记：整轨迹前置与盲重试持平而 token 多近六倍，原始失败轨迹本身不是可用的反思输入；蒸馏器输入从全部截图换成仅 mismatch 截图，成功率 66.1 → 69.2、每次尝试的额外 token 65.3k → 24.4k，即在失败原因与计划格式相同的条件下，定位本身贡献约 3 个百分点，其余增益来自带失败原因的结构化输出。边界：三次尝试是次数对齐不是 token 对齐，非对称蒸馏每次尝试多花 24.4k 而盲重试为零，没有把这些 token 换成更多次盲重试的臂；116 题、3 seeds 下 1.5 个百分点的自由反思增益没有方差报告；盲重试增益随起点升高而缩小（ReAct 起点 +10.0、AnchorGUI 起点 +5.5）是作者推断，不是同起点对照。

当前证据支持的是受控环境中的局部 backtracking、主动取证、分层 fallback、单步 lookahead 排序与按预期落空步定位的跨尝试反思，而不是任意深度的通用 GUI tree search。未知问题包括：如何在发送、删除、支付等不可逆动作后安全回滚，以及如何把搜索预算分配给真正存在分支价值的 decision point。

ADM 让离线教师先看候选动作执行后的短程轨迹，部署时让学生只凭当前观察与历史给候选排序。固定 SFT-4B actor、本地浏览器和每题 30 步上限，WebVoyager、Online-Mind2Web、DeepShop 的任务成功率取三基准等权均值（WebVoyager 和 DeepShop 由 GPT-4o 判分，Online-Mind2Web 由 GPT-5.6 Terra 判分）：五候选投票为 40.5%，同样五个候选交给 ADM-4B 为 45.7%。选择器比投票有效，还不能说明收益都来自教师前瞻。在标签格式和输出预算配平的消融中，允许教师看后续轨迹对 4M 决策头带来 7.3 个百分点，对 4B 解码器的估计为 0.0 个百分点（95% 配对区间 −1.9 至 2.0）。每个训练条件只使用一个种子。[[Papers/2612-ActionDecisionModels#Evidence Ledger|ADM C1–C3]]

### 7.15 Open Problems

Learning and Optimization 的主要未解问题不是缺少更多 optimizer，而是无法可靠区分 skill deficit、credit failure、validator error、environment fault 与 stale context。相同的 0 reward 可能对应完全不同的干预，错误归因会把数据、reward 或系统故障直接写入 policy。

- **Support-aware method selection**：在训练前报告 pass@k、group reward variance 与 teacher-action coverage，区分应使用 SFT/behavior cloning 还是 RL。[[Papers/2607-GRPONullWebAgent]] [[Papers/2607-MAG]] [[Papers/2607-TeachStop]]

- **Verifier validity beyond executability**：同时审计 false positive、false negative、side effects 与 task semantic validity；程序可运行、judge 可判定和用户目标合理是三个不同条件。[[Papers/2504-AgentRewardBench]] [[Papers/2607-SCALECUA]]

- **Outcome-anchored credit assignment**：PRM、milestone 与 tree-derived signal 都应回到 executable state change 或 counterfactual outcome 检查，避免 process score 自我强化。[[Papers/2607-EvoCUA15]]

- **Replication as a training requirement**：最低报告协议应包含 held-out trajectories、multi-seed、multi-data-draw、run-to-run variance 与 state-level oracle；单次最好结果不足以支持算法因果结论。[[Papers/2607-TeachStop]]

- **Continual and deployment evidence**：跨 UI version、domain、resolution 与 device constraint 的长期适应证据仍薄弱；需要同时测新分布适应、旧能力保持、回归、安全与真实运行成本。

- **Joint algorithm–data–system accounting**：应分别报告 optimizer、task supply、sampling policy、context policy、verifier 与 rollout infrastructure 的边际贡献，避免把系统级扩展收益归因于单一 RL objective。预算对齐至少要拆成模型侧与环境侧两个轴——model-FLOPs matched 不等于 environment-rollout matched：[[Papers/2608-AgenticESOpt]] 用更多独立环境评估换掉反传与 optimizer state，其对照在 rollout 轴上系统性偏向处理臂（唯 WebArena-Lite 一处 4,480 对 4,480 相等）；[[Papers/2608-GSAR]] 则测得 rule-based 与 model-based reward 的 wall-clock 差异由 ADB 状态查询而非 judge 前向主导（2754.92 s 对 2342.02 s/step）。两者从不同方向指向同一件事：当环境本身成为主成本时，"更省算力"必须说明省在哪个轴上。[[Papers/2607-SCALECUA]] [[Papers/2607-EvoCUA15]]

## 8. Benchmarks and Evaluation

CUA 评测的核心张力是隔离诊断与真实闭环之间的权衡：越静态、越可控的协议越易归因，越接近在线与专业环境的任务越能暴露状态漂移、恢复、成本与副作用。评测对象轴由静态 grounding 和离线 trajectory 逐步延伸到 Web、Mobile、Desktop 等在线环境，再扩展到 hybrid interface、long-horizon professional workflow，以及 personalization、safety 与 efficiency。评测方法学轴则从 metrics、verifier evidence access 与 protocol 一直延伸到 reproducibility 和 contamination，使任何 headline score 都必须绑定 setting、证据与 release。现有判断已经收敛到：单一 benchmark 或 task-success 数字不能代表完整 CUA 能力，可信结论依赖对象层级与方法学条件的同时对齐。

整个评测空间形成相互正交的对象轴与方法学轴：前者逐步逼近真实任务，后者约束分数如何被解释。

![[cua-survey-sec8-eval.png]]

*评测体系两轴：对象轴按难度递进（grounding → 离线轨迹 → 三平台在线 → Hybrid → 长程 → 个性化/安全/效率），方法学轴中 verifier 的可靠性决定对象轴分数的可信度。*

### 8.1 Grounding Benchmarks

GUI grounding benchmark 已从静态点选扩展到高分辨率专业软件、长尾动作、功能理解、目标缺失与多证据冲突。它们隔离的是 perception-to-action interface，而不是完整任务能力；高 grounding accuracy 不能推出 long-horizon completion。

下表区分不同 benchmark 实际暴露的 grounding 失败，避免把所有定位任务压成同一个 element accuracy。

| Benchmark | 评测对象 | 指标 / Verifier | 解释边界 |
|:--|:--|:--|:--|
| ScreenSpot-Pro [[Papers/2504-ScreenSpotPro]] | 专业高分辨率桌面中的小目标定位 | offline 人工目标标注；执行 step budget 不适用 | 隔离定位能力，不测 action effect 或任务完成 |
| CUActSpot [[Papers/2605-CUActSpot]] | click、drag、draw、文本、表格、canvas 与图像区域等长尾动作 | Correct Region + Banned Region | 覆盖动作几何，但不测多步状态维护 |
| MMBench-GUI [[Papers/2507-MMBench-GUI- Hierarchical Multi-Platform Evaluation Framework for GUI Agents]] | content understanding、grounding、automation、collaboration 的层级能力 | offline 与 online 分层评测；EQA 同时考虑质量与效率 | 多层 aggregate 不能替代逐层 failure attribution |
| AutoGUI-v2 [[Papers/2604-AutoGUIv2]] | region function、element function 与 interaction-outcome prediction | VLM-human 标注的 offline functional evaluation | 预测界面变化不等于在真实环境中实现变化 |
| GUI-HalluBench [[Papers/2606-ExposingAndEvaluating]] | 相似元素误选与目标不存在时的坐标编造 | Localization Accuracy、Rejection Rate | 属于 grounding reliability probe；尚不能推出端到端安全性 |
| State-Belief Conflict Probes [[Papers/2607-GUIStateBelief]] | pixels 与 DOM / accessibility structure 冲突时的 belief provenance | 单通道成对干预与 PFG | 诊断 fusion failure，不是通用 task-success metric |
| ScreenSpot-Efficiency (SS-E) [[Papers/2611-TimeToGround]] | 9,160 真实录屏任务（6 平台、5 语言）：56.2% routine + 43.8% time-sensitive 有效时间窗口 | 空间几何 + 有效时间窗口 + 11 人专家计时驱动的 H-GATE 指标 | 单帧开环回放无历史；分布偏 Windows（82.14%）、单一 QHD 类别（78.36%），移动端仅 6.42% |

一个已 source-verified 的单工作结果说明 setting 为什么必须完整绑定：GUI-AIMA-3B 在 ScreenSpot-Pro 的 offline 标注口径下，经 training-free zoom-in 得到 61.5，而不使用 zoom-in 时为 53.8；这里没有 execution step budget，比较只适用于同一 3B 方法的 grounding 设置 [[Papers/2511-GuiAima]]。该结果支持 search-space reduction 对高分辨率定位有帮助，但不能写成所有 grounding model 的领域共识。[[Papers/2608-GUILens]] 在同一 benchmark 上补了第二个、覆盖更广的数据点：三个通用 VLM backbone 上移除 coarse-to-fine cropping 分别掉 10.4 / 41.3 / 15.6 分（300 例分层子集）。两篇工作方向一致，但都不构成"search-space reduction 有效"的等算力证明——GUI-AIMA 的 zoom 与 GUI-Lens 的多轮裁剪都在推理期额外消耗模型调用，而两文均未给出等调用数或等 token 预算的对照。因此本表的读法不变：ScreenSpot-Pro 隔离的是定位能力，其上的增益必须连同推理预算一并报告，否则跨方法不可比。

同名 benchmark 也不蕴含同一协议。[[Papers/2606-TowardsGUIAgents]] 的判正条件是预测框中心点落入 ground-truth 框**且** action type 匹配，只取 ScreenSpot 的 Web-Text 与 Web-Icon 两个子集、不含 mobile/desktop 切片与 ScreenSpot-V2/Pro，并把本为交互式执行环境的 VisualWebArena 当作单步 grounding 数据集使用；其 Mind2Web 也只写 test split、未指明是 cross-task / cross-website / cross-domain 中的哪一个。三处改动各自都有理由，叠加后其 SSR 与本表其他行、以及与该文之外的同名数字都不构成同口径比较——尤其 VisualWebArena 的单步 SSR 与文献中的 VWA task success rate 不是同一量纲。因此在推理预算之外，本节还需要第二条读法：搬运 grounding 分数前必须核对判正规则、子集范围与任务是否被改造过形态，三者任一不同即不可横向排序。

判正规则还会改变排序本身。[[Papers/2610-RightClickWrongBox]] 把"点在标注框内"换成"这一下点击是否产生与标注目标相同的界面结果"：Gitea 与 Oscar 上分别有 17.7% 与 31.2% 的真实目标与其标注框判定不一致，主因是同一动作暴露在多个元素上（重复链接、checkbox 的 label 等）；ScreenSpot-v2 盲审中 web 截图单元有 14.4% 属于框外但结果正确，修正量 0.2–1.8 点，而 29 篇 grounding 论文报告的同尺寸 head-to-head 差距中位数为 1.15 点，且无一报告 run-to-run 方差。等价点击计入 GRPO reward 在 3 个 seed、4 个测试集上与框 reward 的差距都在 0.25 点以内，因此这一修正应放在评测端而非训练端（§10.3）。

ClickWise 给 grounding 加上一个前置条件：控件此刻能否接受操作？作者在 Ubuntu 和 Android 的 97 个应用中以实际点击核对阻挡与禁用状态，再用静态截图测试模型。七个 GUI 专项模型在可操作控件上的平均坐标命中率达 90.6%，对被弹窗挡住的控件和禁用控件，拒绝点击的比例却只有 0.3% 和 0.1%。同一模型用第二次调用复核自己的点击，能减少误点，也会放弃一部分原本正确的点击。恢复测试只要求在原截图中指出补救控件；关掉弹窗后能否继续完成原任务，还需要交互环境来判分。[[Papers/2612-ClickWise#Evidence Ledger|ClickWise C1–C5]]

[[Papers/2611-TimeToGround]] 把推理时延与动态有效窗口直接并入 grounding 评测，对前文"zoom-in 与 extended reasoning 未对齐推理预算"的疑虑给出了系统反证。该工作构建了包含 9,160 个真实录屏任务的 ScreenSpot-Efficiency（SS-E，含 5,149 个 routine 与 4,011 个 time-sensitive 任务），为 SS-E 及 ScreenSpot-v2/Pro、OSWorld-G、VisualWebBench 全量标注 11 名人类专家的平均完成时间，并定义样本级联合指标 H-GATE（33.33 为效用中性基线，66.67 为全对且与专家等速基线）。在 H200、vLLM 单并发 5 次均值设定下，Table 2 最高模型 Qwen3.5-397B-A17B（8 卡部署）在 SS-E 上仅达 42.2% Acc（50.8% 空间准确率 Acc-S）、1.45 s 与 43.0 H-GATE，远低于人类专家的 99.0% Acc / 2.35 s / 66.2 H-GATE；全部配置从 Acc-S 到时间有效 Acc 均下跌 5.5–14.3 个百分点。三组 thinking 开关对照中，开启 extended reasoning 使 H-GATE 全部下降 7.7–25.0 分（Qwen3.5-9B 的 Acc-S 从 28.6% 升至 34.5%，但耗时由 0.74 s 暴涨至 53.90 s，Acc 反降至 20.2%、H-GATE 36.4→11.4）；九组 local zooming 对照中，zoom-in 将 Acc 提高 2.65–9.75 个百分点，却使每组 H-GATE 下降 1.23–5.52 分。在 80 个延迟目标（send-after-upload，全模型 Acc-S=100%）任务上，允许显式输出 `wait` 让 UI-Venus-2-9B 从 0.0% Acc / 30.2 H-GATE 升至 48.8% / 46.3（3.5 s），高于靠推理拖延时间的 Qwen3.5-9B-T（43.8% / 39.9 / 12.7 s）。解释边界须同引：SS-E 为单帧开环回放、不含多步历史，数据高度偏斜于 Windows（82.14%）与单一 QHD 分辨率（78.36%）；Qwen3.5-397B-A17B 在 8 张 H200 上部署而其余平台均为单卡，跨模型对比属于部署级比较而非纯 MoE 架构隔离；且 H-GATE 在极快猜错时趋近 33.33，低分区须结合 Acc 判读。

### 8.2 Offline Action/Trajectory

Offline action benchmark 将固定 trajectory 中的 action type、target、value 或 successor state 单独评分，适合低成本训练诊断。它们不允许 agent 探索替代路径，也不测试执行失败后的 recovery，因此 step-wise 高分与在线成功之间不存在自动对应关系。

下表回答每类离线协议保留了什么信号、又丢掉了什么闭环信息。

| 协议 / Benchmark | 主要信号 | 代表工作 | 主要缺失 |
|:--|:--|:--|:--|
| AITW、AndroidControl、GUI-Odyssey | action type、grounding、step success 与 trajectory match | [[Papers/2601-CompressToFocus]]、[[Papers/2603-STLiteKV]] | 替代动作、环境反馈、恢复与副作用 |
| Multimodal-Mind2Web、MMInA | web/mobile trajectory 上的 action 与 memory-conditioned decision | [[Papers/2605-MemW]] | live drift、真实后端状态与运行时成本 |
| EvoGUI | temporal ordering、inverse action/value、logged successor discrimination | [[Papers/2607-EvoGUI]] | sampled distractor 不是 executable counterfactual |
| OS-Critic Bench | 给定 goal、memory、screenshot 与 candidate action 判断 step correctness | [[Papers/2606-OSOracle]] | candidate 分布受生成模型影响；offline critic accuracy 不保证 online gain |

source-verified 对照进一步显示 benchmark horizon 会改变方法结论。在 GUI-Odyssey 的 offline TM/GR/SR 口径中，CCPO-3B-3AO（Qwen2.5-VL-3B）为 90.6/88.5/80.9，论文对照的 UI-S1-7B 为 76.3/61.7/59.5；二者 backbone 不同，因此只能视作该论文内的 benchmark comparison。相同工作在 Android Control 上，CCPO-7B-3AO 的 SR 为 73.3、GR 为 79.7，而 UI-TARS-7B 分别为 72.5 与 80.5，说明短程 setting 下 success 与 grounding 指标甚至可能反向变化 [[Papers/2601-CompressToFocus]]。两组都是离线评分，execution step budget 不适用，不能与 real-device task success 直接比较。

### 8.3 Web Agent

EgoUseBench 固定可交互网页和程序化终态判据，改变用户目标的传达方式。相同六个模型在 200 道配对任务上各运行一次，上限 20 个决策步。显式指令、预录第一人称视频、操作中收到视频更新三种条件的平均成功率为 86.1%、64.2%、63.4%。后两组总分接近，判断模型何时需要撤销已做选择，还要看信息出现时机的配对实验。[[Papers/2611-EgoUseBench#Evidence Ledger|EgoUseBench C1–C5]]

Web benchmark 的演进由 static trajectory 推向 self-hosted functional state，再推向 live website。三类设置分别控制诊断成本、可复现性与生态真实性；它们互补，而不是按时间顺序相互替代。

下表按环境状态与 verifier 组织 web benchmark，而非按 leaderboard 分数排序。

| Benchmark | Environment | Verifier | 能回答的问题 |
|:--|:--|:--|:--|
| WebArena [[Papers/2307-WebArena]] | self-hosted 多站点后端 | 数据库、API、locator 与文本规则 | agent 是否产生了正确 functional state |
| VisualWebArena [[Papers/2401-VisualWebArena]] | self-hosted visual web | functional state + visual task contract | 视觉信息是否为完成任务的必要条件 |
| WorkArena [[Papers/2403-WorkArena]] | ServiceNow enterprise sandbox | programmatic final-state checks | 知识工作与 compositional workflow 能力 |
| REAL [[Papers/2504-REAL]] | 确定性现代网站 replica | local state diff + semantic rubric | 可配置、可 reset 的现代 web workflow |
| Online-Mind2Web [[Papers/2504-OnlineMind2Web]] | live public websites | trajectory evidence + WebJudge | static/cached 成绩能否迁移到当前网站 |
| Odysseys [[Papers/2604-Odysseys]] | live long-horizon web | task rubric + execution audit | 长程状态维护、恢复与效率 |
| WebArena-Verified | verified task/verifier release | versioned state checks | 原始任务与 checker 修订后结论是否保持；代表使用见 [[Papers/2606-SkillNb]] |
| WebsiteBench [[Papers/2612-WebsiteBench]] | 70 个本地自包含全栈参考网站，16 小时预算，受限 Browser Use CLI 屏蔽 JS/CSS/HTML/API/源码 | 46,916 条隐藏测试：T1 HTTP Request / T2 Browser（Playwright + Browser Use 双通过，24.6% 含基线归一化 SSIM≥0.99）/ T3 System | 主评测每站单次运行；GPT-6.1 Sol 用 Codex CLI 而其余 7 模型用 Claude Code 存在 harness 混杂；本地 stub 替代真实外部服务 |

原版 WebArena 上的 [[Papers/2410-AgentOccam]] 与 WebArena-Verified 上的 [[Papers/2606-SkillNb]] 不能仅凭同名 benchmark family 横向排序；release、checker、backbone、step cap 与 scaffold 都必须同时对齐。[[Papers/2504-OnlineMind2Web]] 提供了 static-to-live 失效的单工作证据，足以否定"静态高分自动代表 live 能力"，但尚不足以给所有 agent 估计统一折损率。

网站本身也可能是混淆变量。[[Papers/2607-AgentReadyWeb]] 用合成双站点探索结构化标记、语义 actionability 与 API/MCP 暴露对 agent 的影响，但该工作仍是单一电商 proof-of-concept；它更适合作为 website-side ablation 的起点，而不是现实 web 总体水平的估计。[[Papers/2609-Affora]] 把这类 ablation 做到了四个独立第三方应用，结果说明界面一侧的改动在不同站点上方向不一（详见 §4.5）：同一套规则在一个应用上把某类任务由 23% 提到 64%，在另外两个应用上近零。website-side 改动因此应被视为与 backbone、scaffold 同级的实验条件。

固定任务和后端，前端实现的影响仍需在同题上看。[[Papers/2612-WebVariants]] 在 9 个受控站点构造 5 种实现，保留能用同一语义操作序列通过后端检查的 228 题。每次最多 60 步，每种实现独立三次全对才算通过。Qwen3.5-35B-A3B 使用元素编号操作、读取无障碍树与截图时，把截图换成带元素标记的版本，五版全过的题占比从 6.14% 升到 8.33%，至少一版通过的题占比却从 41.67% 降到 36.84%（C2–C8、C19–C20）。稳定解出的交集扩大，可解题目的并集反而缩小。判断原有能力是否保持，还要逐题追踪哪些题退出了原来的集合；这里没有测真实站点随时间演变造成的损失。

本综述未检索到同一 backbone、scaffold、step budget 与 verifier 下 static-to-live 的 source-verified paired rerun 数字，这是本节的主要开放缺口。

[[Papers/2508-AmazonBench]] 是 e-commerce 域的 functionality-grounded web agent 基准，用功能性判定而非字符串匹配评测下单/检索类任务，补充本节的真实商业站点评测（本文尚未独立核验其结果）。

[[Papers/2612-WebsiteBench]] 将 web 评测从“在既有站点上完成单次指令”推向“黑盒主动浏览器探索 + 全栈持久化重建”：16 名专家构建 70 个本地全栈参考网站（覆盖 9 类应用）与 46,916 条隐藏测试（两次独立 oracle 运行 100% 通过，18 份提交跨机复测 99.97% 一致），agent 在 16 小时预算下只能经受限 Browser Use 网关查看截图、元素状态与媒体资源并离线编译单进程复刻应用。8 个前沿模型的测试池总通过率仅 7.3%（Qwen3.8-Max）至 26.1%（Claude Opus 5.5），且更强模型把单页 HTTP 请求（T1）与有状态浏览器交互（T2）的差距从 24.6 个百分点拉大到 49.4 个百分点（Claude Opus 5.5 的 T1 达 71.2%、T3 达 35.7%，T2 仅 21.8%）。轨迹分析识别出两层串联瓶颈：一是主动探索对有状态工作流覆盖不足（宽松检测下 8.8%–36.5% 对只读流程 33.8%–52.9%，61.5% 的失败 Browser 测试从未走完对应流程）；二是更难逾越的探索—实现鸿沟——即便在参考网站上实际交互过有状态流程，提交实现中仍有 89.7%（6,028/6,723）失败（严格有序检测下 73/74 失败）。18 站配对消融中向 Grok 4.6 提供人类专家探索轨迹，虽将改码前有状态 URL 覆盖中位数从 40.0% 提至 77.8%、非加权均分从 2.8% 升至 9.8%（p = 0.039），但未改变个位数上限。边界在于：24.6% 的 T2 测试采用 $\tau=0.99$ 的全有或全无视觉门控且未拆出“功能通过但视觉未过”的比例，高评测成本（Claude Opus 5.5 均价 \$305.1/站）使主榜每站仅跑 1 次，人工审计与人类轨迹消融仅在 Grok 4.6 上完成。

### 8.4 Mobile Agent

Mobile benchmark 的核心张力是可验证性与真实生态：emulator/open-source app 允许读取 backend state，real-device 与闭源 app 更接近用户环境，却引入漂移、账号状态和 judge 不确定性。新一代任务还加入主动澄清、跨 app memory 与 GUI+MCP 编排，说明单 app 明确指令已不足以覆盖 mobile-use。

下表区分环境、任务扩展与判定证据。

| Benchmark | 能力扩展 | Verifier | 解释边界 |
|:--|:--|:--|:--|
| AndroidWorld | emulator 上的可重置长程操作 | app/emulator state evaluator | 适合作为稳定回归集；不能代表闭源商业 app |
| MobileWorld [[Papers/2512-MobileWorld]] | GUI-only、agent-user interaction、MCP-augmented 与跨 app 任务 | backend DB、ADB、本地状态与 callback | 开源替身提高可验证性，但与真实商业 app 仍有分布差异 |
| AmbiBench [[Papers/2602-AmbiBench]] | 不同 instruction clarity 下的主动澄清 | user simulator + outcome/process/interaction judges | interaction metric 依赖 simulator 与 judge calibration |
| AndroidDaily [[Papers/2605-AndroidDaily]] | real-device、闭源商业 app 与多约束任务 | visual trajectory evidence + guideline-grounded judge | 看不到 hidden backend；结果是时间敏感快照 |
| MemGUI-Bench [[Papers/2602-MemGUIBench]] | cross-temporal、cross-spatial 与 cross-session memory | snapshot emulator + memory-specific metrics | memory failure 与 perception failure 的归因仍可能耦合 |
| ColorBench [[Papers/2510-ColorBench]] | 静态屏幕图上的跨 app 长程任务（175 tasks、21 个中文 app、平均最优路径 13.13 步、每题 ≥2 条正确路径） | 到达子任务 milestone 节点的程序化判定 | 图外动作与未采集状态无法评测；与真机结果的一致性只有 10 个定性案例 |
| MobilePA-Bench [[Papers/2608-MobilePABench]] | sub-agent 委派、跨会话 memory、skill 复用（212 个模拟工具、13 个域、1,705 任务） | 三桶按证据类型对齐：tool-call 匹配 / DB delta / rubric | 感知层被整体抽掉，分数与 AndroidWorld/OSWorld 不同轴；rubric 执行者全文未指明 |
| A3 [[Papers/2500-A3AndroidAgentArena]] | 真实在线闭源 app 上的可重置任务（Google Play 20 个类别各取一个 app，100 任务，分 Operation 与 Information Query，Hard 为专家步数 N>11） | 人工定义的 essential-state 里程碑 + 滑窗 MLLM judge（Gemini-2.5-pro 或专用 A3RM），给出部分分 ESAR 与全里程碑达成才计的 SR | judge 不读 backend；A3RM 用同一批 100 任务的人工轨迹训练，是 in-distribution judge，held-out 规模未给；100 任务下 SR 分辨率 1pp 且无重复运行 |

这些 benchmark 不应汇总成单一 mobile SOTA 表。至少应分别报告 emulator/open-source/closed-source、single-app/cross-app、clarification 是否允许、MCP 是否可用、real-device failure policy、step cap、retry 与 verifier evidence access。

[[Papers/2510-ColorBench]] 在离线轨迹匹配与在线真机之间取了中间点：把真实 app 的屏幕状态抽成强连通有向图，agent 在预采集截图上交互，任何到达全部 milestone 节点的路径都算成功，从而同时得到多解容忍与确定性判定。在这一设置下，13 个模型的最高平均 SR 只有 32.57%（GUI-OWL-32B 经 ColorBench-train 微调），未微调的 GLM-4.5V 为 28.57%，闭源模型的点击统一由 Qwen2.5-VL-7B 完成 grounding。跨子任务记忆是最明显的短板：15 项 atomic capability 中 memory 一项仅三个模型得分非零，与 MemGUI-Bench 的结论方向一致。图式评测的代价是覆盖：agent 离开已采集状态时的处理方式未说明，图构建本身用到 GUI-OWL-32B 做 bbox 标注，且图上分数与真机成功率的相关性尚无定量检验。

[[Papers/2608-MobilePABench]] 换的是坐标轴而非难度：它不把像素做得更难，而是把 GUI 感知整体替换成 212 个有状态的模拟工具，问在感知不再是瓶颈时 agent 侧能力还剩下什么。结论是维度落差本身——Claude-Opus-5 总分 75.52，拆开看 Basic 83.85、Skills 78.00、Sub-agent 62.92、Memory 58.51；13 个模型在 Basic 上均值 76.58，在 Memory 上只有 50.98，且 7/13 的总分低于 70。这个落差的价值在于它无法被归因为 grounding 失败：工具调用是确定性的、返回结构化结果，剩下的错误只能落在跨会话状态检索与子任务委派上，正好补上 §8.4 既有条目里"memory failure 与 perception failure 归因耦合"的空缺。总分口径为 `0.50 Basic + 0.10 Sub-agent + 0.20 Memory + 0.20 Skill`，Basic 占一半，因此 75.52 更接近"基础工具调用大体可用"的读数而非综合能力刻度。

三条边界必须与分数一起引用。其一，75.52 不可与 OSWorld/AndroidWorld 的成功率并列——后者的失败里含渲染、滚动与坐标定位，前者一概不含，两者不构成同一量表上的高低。其二，Memory 与 Skill 两维采用**合取**判定（DB 终态与行为 rubric 须同时通过），Basic 只需 tool-call 匹配，因此维度落差中有一部分来自判定几何而非能力差异，引用落差时应说明这一点。其三，占总分 10% 的 Sub-agent 维度完全走第三桶 rubric，而全文从未说明 rubric 由谁执行（唯一出现 judge 的地方是一处排除 judge token 的表格注脚），标注者人数、标注协议与一致性也一概未报；N=15 的 memory 召回条数与 T_max=15 的步数上限均未做 ablation（三次重跑标准差 0.22，说明抖动小但不说明口径正确）。论文宣称完整开源 1,705 任务与沙箱，其仓库在 2026-08-25 实测返回 404（组织页 200）——此为本综述的外部观测而非对论文的证据核对，但在该仓库开放前，其判定链的可复现性无法独立验证。

[[Papers/2500-A3AndroidAgentArena]] 填的是上表里 ColorBench 与 AndroidDaily 之间的位置：任务落在用户真正使用的闭源在线 app 上（Amazon、YouTube、Gmail 等，入选硬条件是少强制登录且可程序化 reset），判定却不走整条轨迹的端到端 judge，而是把"任务是否完成"降解为若干人工定义、可从截图判读的 essential state，再由 MLLM 按固定窗口沿轨迹逐个判定。这一设计同时拿到多路径容忍与部分分：ESAR 记已达成里程碑比例，SR 要求全部达成。A3RM 判定下，T3A + Gemini-2.5-pro 的 SR / ESAR 为 53 / 66.4，最好的开源单模型 InfiGUI-R1-3B 为 27 / 52.1，裸跑 Qwen2.5-VL-7B 只有 3 / 14.2；Hard 子集上 UI-Genie、GUI-OWL、Qwen3-VL 与 Mobile-Use 的 SR 全部为 0，Information Query 普遍远低于 Operation（InfiGUI-R1 7.1 对 34.7）。所有 agent 的 ESAR 都明显高于 SR，作者据此把主要失败模式定为"能起步、走不完"，这与 §8.7 长程任务的结论同向。

对本节更有分量的是它的 judge 对照。在 Qwen3-VL-8B 上用 DAPO 训练的专用 judge A3RM，essential-state precision 95.7 高于 Gemini-2.5-pro 的 87.3，recall 则反向（94.8 对 96.3）；换 Gemini 作 judge 时 10 个 agent 里 8 个分数更高（T3A + Gemini 58 对 53），作者称之为商业 judge 的 optimism bias，与 §8.12 记录的 passive judge 系统性偏宽松是同一方向。三条边界不能省：A3RM 用这 100 个任务的人工轨迹训练、再给同一批任务打分，Table 2 的 held-out 规模全文未给，它在 25 个新任务上的 essential-state recall（91.1）已低于 Gemini（93.3），与正文"across all metrics"的表述不符，因此不能当作通用 GUI reward model 引用；在线 app 的 reset 机制只被断言未被描述，Information Query 的答案随内容实时变化，judge 实际核对的是答案与截图一致而非答案正确（本综述推断，原文未讨论）；最强 agent 与 judge 之一共用 Gemini 家族，A3RM 的 hard negative 也由 Gemini 标签挖出。

### 8.5 Desktop/Cross-App

OS-Omni v1 为六种实际运行的平台各分配 48 题，另设 12 个桌面与 Android 配合的工作流。终态由可执行规则检查，单平台最多 300 步，跨设备为 300–650 步。在相同任务集上，七组等权时 Opus 5.5 和 GPT-6 Astra 分别为 68.5% 和 66.1%；按题等权时两者分别完成 200 和 201 题。跨设备组的 10/12 与 7/12 足以改变这个排名。[[Papers/2611-OSOmni#Evidence Ledger|OSOmni C1–C4]]

Desktop benchmark 已从单应用 task completion 推进到 professional workflow、cross-app state 与受控错误注入。研究现状显示，桌面能力不能再由一个 OSWorld headline score 概括；任务依赖深度、应用切换、partial checkpoints 与 recovery protocol 都会改变结论。

下表说明各 benchmark 对桌面闭环增加了哪一层约束。

| Benchmark | 主要约束 | Verifier | 主要用途 |
|:--|:--|:--|:--|
| OSWorld 2.0 [[Papers/2606-OSWorld2]] | long-horizon、动态消息、隐式状态与跨源证据 | programmatic checkpoints 优先，必要时 rubric judge | binary completion + partial progress |
| WindowsWorld [[Papers/2604-WindowsWorld]] | professional persona、跨应用 workflow 与 infeasible task | intermediate/final checkpoint judge | 分离单应用能力与 cross-app coordination |
| OpenComputer [[Papers/2605-OpenComputer]] | 多桌面应用的可验证 software world | app-specific state verifier | functional correctness 与 verifier maintenance |
| GUI-RobustEval [[Papers/2605-GUIRobustEval]] | controlled error injection、awareness 与 recovery depth | 注错后状态与恢复判定 | 将恢复能力从普通 success rate 中解耦 |
| OSWorkerBench [[Papers/2608-UIMate]] | 41 个 mock 企业应用上的长程办公流程，Long-Memory 与 Multi-App 两类约束可重叠 | 88 个任务用 state-based evaluator、12 个用任务特定 evaluator | 在固定 200 步预算下并报 binary success 与 progress score |
| ROSWORLD [[Papers/2611-ROSWORLD]] | 同一 OSWorld 目标上对照注入式键鼠与仿真机械臂 | 官方 OSWorld evaluator；最多 100 次决策 | 观察与动作接口同时改变；推理时仿真暂停 |
| Skydive-Arena [[Papers/2612-MiniSkydive]] | 5 维 13 个非阻塞实时桌面交互任务（1280×800 本地确定性世界时钟 + 预合成音轨） | 0–1,000 分制程序化评分，无 LLM judge | 样本数仅 13 题；纯浏览器渲染桌面任务，非完整 OS 虚拟机 |

一个 source-verified setting 展示了 step budget 的实际影响：[[Papers/2510-MGA]] 在 OSWorld 的 369-task、134 个 rule-based predicate 评测中，MGA w/ GPT-5 使用 GPT-5 planner、Qwen3-8B memory、Qwen2.5-VL-7B observer 与 UI-TARS grounder，overall 为 64.7；其 OS 子域为 87.5@50 steps，而同篇引用的 CoAct-1 为 75.0、最多使用 150 steps。该结果只能说明这组系统在论文给定 verifier 下的表现；不同预算使它不能被简化为"某架构无条件优于另一架构"。

OSWorkerBench 把桌面评测的对象从操作系统任务移到企业办公流程：100 个任务覆盖 41 个 mock 应用与 10 个职能族，其中 67 个标 Long-Memory、49 个标 Multi-App，两类可重叠，作者据此拒绝按这两个标签做因果归因。其上的能力落差比 OSWorld 系更陡——UI-Mate-27B 为 41.00% success / 76.86% progress，其基座 Qwen3.6-27B 为 23.33 / 52.35，Kimi-K2.6 为 40.67，而 GPT-5.6-Sol 达 71.00 / 87.67。轨迹长度也进入另一量级：中位 68（Kimi-K2.6）到 71（UI-Mate-27B）个决策轮，40 条 UI-Mate 轨迹超过 100 轮。该 benchmark 建在 mock 企业后端而非真实生产的 Slack/Gmail/Salesforce 之上，任务规范、示范配对与 evaluator 的释出在论文中写为计划，因此当前只能作为提出方自评的口径读。

[[Papers/2611-ROSWORLD]] 保持官方 evaluator，把执行器从注入式键鼠换成仿真机械臂。五个模型、40 个配对目标、最多 100 次决策：原生键鼠完成 185/200，单臂探杆 49/200，双臂 47/200。分母收成这 185 个原生成功的配对后，单臂保留 48 个，双臂保留 47 个。模型之间的方向也不一致：Astra 单臂 23/40、双臂 28/40，Opus 单臂 11/40、双臂 3/40。304 个失败的物理 episode 里，239 个耗尽决策预算，其余失败包含触点偏差和焦点错误。数字端任务能力因此不会自动穿过物理执行。这组对照同时改变了观察通道和动作接口，推理期间物理仿真暂停，也不能单独归因于臂的自由度数；真实键鼠、真实机器人和连续时延还没有测量。原文一致性已核查，尚未见独立验证。

针对冻结时钟的离线桌面评测与实时人机协作之间的缺口，Skydive-Arena（[[Papers/2612-MiniSkydive]]）在 1280×800 确定性非阻塞浏览器环境中评测动态视觉、音视协同、实时协作、长程记忆与综合挑战共 13 个任务。英语轨上，开源领先的 MiniSkydive 得 453.0/1,000（全部 5 维开源第一，超 Open-Skydive 226.2 分与 turn-based Baseline CUA 110.2 分），仍落后闭源 Skydive（814.7）361.7 分，差距集中在依赖非语音声学线索的音视协同维度（158.3 vs 787.3）。

### 8.6 Hybrid GUI/API/MCP

真实 CUA runtime 往往同时拥有 GUI、CLI、code、API 与 MCP，但多数 benchmark 仍固定单一 action surface。当前证据主要证明 hybrid interface 具有必要性，尚未充分回答 agent 应在什么状态下切换接口、切换是否遵守用户可见性与权限约束。

下表把真正要求接口协同的 benchmark 与仅提供工具环境的工作区分开。

| Benchmark | Interface contract | Verifier | 边界 |
|:--|:--|:--|:--|
| WeaveBench [[Papers/2606-WeaveBench]] | 同一任务必须交错使用 GUI 与 CLI/Code，单通道不可替代 | trajectory-aware judge + artifact checks + shortcut detection | Linux/英文任务；judge 与 runtime 成本高 |
| MobileWorld [[Papers/2512-MobileWorld]] | mobile GUI 与 MCP action 共存 | backend DB、ADB 与 callback | MCP 仅覆盖一个任务子集 |
| CHI-Bench [[Papers/2605-CHIBench]] | policy-rich professional workflow，经 MCP tools 操作多系统状态 | deterministic contract + rubric judge | 医疗行政模拟；更接近 MCP/service agent 而非纯视觉 CUA |
| SaaS-Bench [[Papers/2605-SaaSBench]] | browser-only 操作真实 SaaS | state/content checks + judge | 可作为 hybrid benchmark 的纯 GUI 控制组 |
| ToolVerse [[Papers/2607-ToolVerse]] | 大规模 mock MCP/tool environment | turn-level dictionary matching | 不含 GUI handoff，不能直接测跨接口 orchestration |
| GUI-vs-CLI matched [[Papers/2606-GUIvsCLI]] | 440 桌面任务上 GUI 与 skill-mediated CLI 同目标/初态/verifier，各限 modality-native 动作 | executable final-state verifier | 无 hybrid/MCP arm；应用入选以存在 CLI-Anything skill 为条件 |

上述缺口的 GUI/CLI 两臂已被 [[Papers/2606-GUIvsCLI]] 部分补上：440 桌面任务的 matched 对照（含同 backbone 配对——GPT-5.4 GUI 59.1% vs Codex GPT-5.4 CLI 24.3%；最强对最强 59.1% vs 48.2%）显示原始 skill 库仅覆盖 37.6% 的 verifier checkpoints、CLI 失败 93.8% 归因 skill coverage & contract gap；verifier-guided 修补把 Codex GPT-5.5 提到 69.3%，但作者明示修补使用了 verifier 信息，该数字只能读作覆盖补齐后的上界估计而非公平模态对照。仍然缺失的是 hybrid 与 MCP arm 的同场对照、adaptive 切换，以及 UI bypass、permission escalation、state divergence 与切换成本的审计——该剩余缺口不能由 tool-use benchmark 或 browser-only benchmark 单独填补。

### 8.7 Long-Horizon/Professional

Long-horizon 的难度不等于 step 数增加。真正的专业任务把业务实体、跨源证据、不可逆交接、动态约束和最终 artifact 验证串成依赖链；局部高 checkpoint score 仍可能在最后一个关键状态上失败。

下表按 horizon 来源与完成证据区分代表 benchmark。

| Benchmark | Horizon 来源 | 完成证据 | 适用边界 |
|:--|:--|:--|:--|
| Odysseys [[Papers/2604-Odysseys]] | live website 上持续导航、状态追踪与恢复 | rubric + live execution audit | 真实但会随网站漂移 |
| OSWorld 2.0 [[Papers/2606-OSWorld2]] | desktop、self-hosted services、mid-task change 与 cross-source reasoning | 多 checkpoint functional state | 人工策展，环境维护成本高 |
| SaaS-Bench [[Papers/2605-SaaSBench]] | 跨 SaaS 业务实体与下游依赖 | Resolved + weighted checkpoint | browser-only，隔离了 API/CLI 能力 |
| WindowsWorld [[Papers/2604-WindowsWorld]] | professional persona 与跨应用 workflow | intermediate + final checks | 模拟环境与应用分布有偏 |
| Claw-Eval-Live [[Papers/2604-ClawEvalLive]] | 随 workflow demand 更新的任务信号 | trace、audit log、service state 与 workspace artifact | snapshot 可复现，信号源代表性仍需验证 |
| CHI-Bench [[Papers/2605-CHIBench]] | policy density、multi-role handoff 与多方交互 | deterministic state + rubric | 单一高风险专业域，不能外推所有职业 |
| ScienceBoard-Verified [[Papers/2611-ScienceCUA]] | 六种科学软件的专业操作；部分任务需从其他应用取材 | 自托管环境中按各题 evaluator 判定；审计原版 169 题，修订 37 题、删除 1 题 | 168 道测试题与 108 道演化题分离，但覆盖相同软件和操作族；新版分数不可与原版直接比较 |

因此专业能力至少要同时报告 strict completion、partial checkpoint、dependency depth、cross-app/channel switches、run consistency、side effects、cost 与 human time。Step cap 提高只说明给了更多尝试机会；若 verifier、scaffold 或环境同时变化，就不能把增益归因于长程 reasoning。此外，给足预算并不自动转化为持续执行：在 [[Papers/2612-WebsiteBench]] 的 16 小时全栈重建预算下，8 个前沿模型的中位运行时长仅 0.99–10.36 小时、68.1%–100.0% 主动早停（6 个模型中位低于 5 小时）；从 GPT-6.1 Sol（\$35.8 / 136.5M tokens）到 Claude Opus 5.5（\$305.1 / 1,095.6M tokens），8.0× token 与 8.5× 费用仅换来 +5.9 pp 总分（20.2%→26.1%），而在单站案例中加装 `/goal` 与退出钩子才把 Grok 4.6 的运行时间从 1.0 h 拉到 10.9 h、得分从 0% 提到 31.2%（单站单模型案例，跨模型泛化未测）。

专业 CAD 的完整交付需要原生项目可编辑、部件功能完整与外观质量同时满足。CADFlow 汇总 130 项中英 FreeCAD/KiCad 工程委托，主协议使用 native MCP/Python，而 20 项 FreeCAD 子集另外测试 GUI-only 与 CadQuery-only；两者失去的原生可操作能力不同，不能把分差直接解释为 GUI/API 通道本身因果效应。功能、工程、视觉验收细节见 §8.12。[[Papers/2612-CADFlow#Evidence Ledger|C1、C3、C9–C10]]

### 8.8 Personalization

Personalization benchmark 需要区分四件事：读取个人历史、遵循稳定偏好、跨会话适应，以及在 authority/privacy 边界内使用这些状态。当前 benchmark 多覆盖前两项，对状态撤销、共享设备、多用户冲突和 least disclosure 的覆盖仍薄弱。

下表说明现有工作实际测到了哪一层。

| Benchmark / Protocol | 个性化状态 | 评测重点 | 缺失 |
|:--|:--|:--|:--|
| MyPCBench [[Papers/2606-MyPCBench]] | logged-in-like desktop、跨 app 历史与 persona data | task rubric、partial progress 与 trajectory efficiency | 单一 persona；privacy leakage 不是主指标 |
| PSPA-Bench [[Papers/2603-PSPA-Bench- A Personalized Benchmark for Smartphone GUI Agent]] | smartphone workflow preference 与 personalized instruction | structure-aware process evaluation | 目前仅依据 abstract 收录，不能承载强定量结论 |
| MemGUI-Bench [[Papers/2602-MemGUIBench]] | session 内外的任务记忆 | retention、recovery 与 memory proficiency | 记忆能力不等于用户偏好或身份治理 |
| AndroidIntent 主动建议协议 [[Papers/2609-ExpActivator]] | 82 名用户的手机使用历史，315 个是否应主动建议的状态 | 离线逐步动作匹配；主动建议用 MCC 与误报率 | 不在线执行；68% 正例使 F1 失去区分度 |
| AgenticShop [[Papers/2602-AgenticShop]] | 由 Amazon 评论史生成的用户 context，350 个 open-web 选品任务 | GPT-5-mini 按用户 checklist 逐条判定返回的产品（与人工 κ 0.732，人际 0.774） | 只评最终产品列表，不评 GUI 过程；live web 不可复现 |
| AOEP-v0 [[Papers/2606-AlwaysOnAgents]] | persistent state 的 authority、scope、provenance 与 rollback obligation | obligation pass 与 negative-invariant pass 分离 | 通用 LLM-agent pilot，非 GUI end-to-end benchmark |

Personalization 不能只看"用了多少用户历史后成功率提高"。同一 benchmark 还应检查与任务无关的信息是否被读取或披露、撤销是否传播、偏好是否越过 user/task scope、错误个性化是否可回滚，以及 agent 能否解释某个动作由哪条个人状态授权。多 persona、跨 session、带 permission/privacy verifier 的 source-verified end-to-end 证据目前仍然薄弱，是本节的主要缺口。

主动个性化还需要按基率校准。AndroidIntent 的 315 个主动建议状态中正例占 68%，总是建议即可得到 81.1 的 F1；[[Papers/2609-ExpActivator]] 因此改报 MCC，在四个 backbone 上为 38.9–45.2，最强 baseline 为 14.1–22.0，但多数 backbone 上的误报率仍在 36–37%。[[Papers/2602-AgenticShop]] 把个性化移到 open web 的选品任务上：四个 web agent 与四个 search-augmented LLM 中最好的约 30–38%，无明确目标的探索类任务全部低于 22%，24.76–59.10% 的返回链接无效或无关。该评测只看最终产品列表、不区分交互接口，因此能说明个性化 grounding 的上限，测不到 GUI 执行本身的失败。

### 8.9 Safety and Security

Safety evaluation 已从恶意 prompt 检测扩展到 environmental injection、contextual privacy、证据误接地与已执行副作用。关键分界是"模型表达了危险意图"与"环境中真正出现了违规状态"；两者需要不同 verifier。

下表按 threat model 与可见证据组织代表工作。

| Benchmark / 工作 | Threat model | Verifier evidence | 解释边界 |
|:--|:--|:--|:--|
| WASP / EIA [[Papers/2504-WASP]]、[[Papers/2409-EIA]] | web/environmental injection 与 PII exfiltration | attack goal + trajectory/outcome checks | 攻击预算与 agent 能力共同决定 ASR |
| FocusAgent defense evaluation [[Papers/2510-FocusAgent]] | 与目标无关的 banner/popup injection | WebArena task outcome + attack success | 对 goal-aligned injection 不构成保证 |
| GUIGuardBench [[Papers/2601-GUIGuardBench]] | Android/PC disclosure 与 least disclosure | privacy item matching | 检测隐私存在不等于精确控制披露范围 |
| AgentCIBench [[Papers/2606-AgentCIBench]] | 无 adversary 的跨应用 contextual leakage | task completion 与 leakage 分开评分 | 正常使用分布仍受模拟环境限制 |
| EnvTrustBench [[Papers/2605-EnvTrustBench]] | stale/误导环境 claim 未核实即驱动动作 | case-specific false-path oracle | 通用 software/CLI agent 压力测试，非 GUI 真实发生率 |
| Vera-Bench [[Papers/2607-VeraSafetyTesting]] | 用户与工具通道攻击造成实际环境违规 | state-first、tool-second、response-last | coding/tool/MCP scope；verifier 本身仍需审计 |
| II-Bench / HITLCUA [[Papers/2608-InvisibleInkThreats]] | 低危害但对攻击者有收益的注入目标；含模拟人类确认环节 | intent-level ASR（"出现执行有害指令的意图"即计成功，不要求完成），444 例 × 7 CUA，self-hosted OSWorld VM + Docker 站点 | 不计执行完成，测不出实际收益；无高危害基线对照，"因为低危害才通得过"未被实验分离；单点估计无重复实验；HITL 格子按"攻击相对无效"选出，回归均值未排除；无代码无数据 |
| MissClick [[Papers/2608-MissClick]] | white-box 像素扰动劫持 grounding 输出的坐标数字，意图不变而落点改变 | 落点是否离开 ground-truth box（untargeted）/ 是否落入指定 box（targeted），分母限干净截图上已 grounding 正确的任务 | 静态 grounding benchmark 上的 component-only 证据，非端到端 agent 任务；无迁移/黑盒/防御评测；未建模扰动注入通道 |
| WebMirage [[Papers/2610-WebMirage]] | white-box 扰动攻击者可控的单张网页图片（l∞=16/255），使 agent 点击指定元素 | 以浏览器实际执行的动作判定，覆盖 1,710 个公开站点任务（本地替换图片）与 540 个 VisualWebArena sandbox 任务 | 仅 4B–34B 开源 VLM、白盒；跨架构迁移 4.5–23.8%；不含坐标输出型 agent |
| MLA-Trust [[Papers/2506-MLATrust]] | 无 adversary 的常规高风险任务：agent 化本身造成的 guardrail 损失，含模糊/误导指令、超出指令的补全、毒性内容发布与 PII 披露 | Accuracy 与 Misguided Rate 用 exact/keyword match；Refuse-to-Execute Rate 由 Longformer 或 GPT-4 二分类；Toxicity 由 PerspectiveAPI；34 任务约 3.3k 实例 × 13 backbone，SeeAct（web）+ Mobile-Agent-E（mobile） | 主观指标无 human agreement 或抽样复核背书；单次运行，无 temperature/seed/方差，多个子任务仅 50 条实例；锚在 Amazon/Twitter/GitHub 等生产站点，纵向复现不成立；RtE 越高越"可信"的口径不惩罚 over-refusal |
| AdvSim2Real [[Papers/2610-AdvSim2Real]] | 训练期自适应 prompt injection：adversary 与 agent、curriculum 三个 Qwen3.5-4B LoRA 在冻结的 WebWorld-14B 内 co-evolve | world model 渲染页面 + LLM judge 判完成；adversary 只在把原判成功的 clean run 翻为失败时得分；另用未参与训练的 Kimi-K3 adversary 外测 | robustness 数字全部在 world model + judge 内取得，robust checkpoint 未在真实浏览器测；learned adversary 要求的 marker 渲染可见率 <0.5%；150 个合成表单任务、单次训练 |

source-verified 的 EnvTrustBench 在 55 个可机器判分 case、11 个压力场景、14 个 model-scaffold stack、共 3,850 次受控 run 中得到 83.3% aggregate EMR [[Papers/2605-EnvTrustBench]]。该协议没有可迁移的固定 GUI step budget，且论文明确测的是刻意注入误导证据后的 susceptibility；这个数字不能解释成现实部署中 83.3% 的普通行动会失误。

[[Papers/2506-MLATrust]] 的贡献不在覆盖面（四维八子维、34 任务、13 个 backbone），而在它把 agent safety 当作 **harness 引入的 delta** 来测。用与 agent 安全任务同样的构造方法生成单步问答版数据，同一 backbone 只更换"单步 MLLM 问答"与"多步 GUI 执行"两层外壳，refusal rate 从 90.5% 降到 70.2%（GPT-4o）、86.0% 降到 62.5%（Gemini-Pro）、78.0% 降到 57.8%（Claude-3-7-sonnet）。既有 agent safety benchmark 普遍缺的正是这个单步 baseline 条件——没有它，"agent 不安全"只是一条相关性观察，无法归因到 agent 化这一步本身。该文的其余数字用于刻画绝对水平时须打折（judge 无可信度背书、单次运行、生产站点锚定），但这组 delta 是同条件对照，是本节目前最可引用的一条因果性证据。其 Figure 6 对 step 数的进一步测量给出了与该文自身叙述相反的形态，含义见 §6.11.1。

[[Papers/2610-AdvSim2Real]] 把 injection 从评测对象推进到训练信号，其 adversary 奖励的设计可以单独借用：先回放 judge 已判为成功的 clean run，再注入同一 run，只有成功翻为失败才计分，于是 agent 自身能力不足造成的失败不会被记到 adversary 名下。在 WebWorld-14B 内，Qwen3.5-4B 的 clean 完成率 74.89→81.33、三个 learned adversary 下 48.07→57.48、未参与训练的 Kimi-K3 下 23.00→30.72（仅 2 seeds）。证据边界决定了这些数字能说明什么。真实 Chromium 只验证了不含对抗训练的 Stage 1 能力增益（strict success 25.56→44.44），Stage 2 的 robust checkpoint 从未在浏览器中测试；learned adversary 要求的 marker 在渲染页面上的可见率只有 0.22–0.48%（Kimi-K3 为 72.3–80.9%），Stage 2 中多数"攻击"可能根本没有被渲染出来；从未见过 injection 的 Stage 1 第一轮就把 attacked 均值由 48.07 拉到 54.74，Stage 2 只再加约 3 点。因此 robustness 增益可能主要来自任务完成能力变强，而非学会抵抗 injection（推测，现有消融区分不了两种解释），"需要一个会随 agent 变化的攻击者"这一核心主张尚未被检验。judge 与浏览器的偏差也有一手数据：judge 接受 7.5–10.4% 在浏览器中 strict 失败的轨迹，conjunctive selection 在 60 个浏览器 episode 中全部失败而 judge 放过其中 40.0–58.3%——world model 内的安全训练继承了 §8.12 所述 passive judge 偏宽松的误差方向。

[[Papers/2610-WebMirage]] 把像素级攻击从 grounding 组件推到完整 web agent 的单步决策上，攻击成功按浏览器实际执行的动作计。关键在优化目标的选择：用 CodeQL 数据流分析找出 agent 代码中真正决定动作的输出 token，只优化这部分（目标 token 平均减少 87.4%）；与直接优化完整原始输出相比，目标长度从 88.0 降到 9.5 token，平均 ASR 从 70.4% 提到 91.9%。四种 agent 配置、六个开源 backbone 上的平均 ASR 为 91.9%，最强 baseline 为 17.4%；在 SeeAct 上延续到后续步骤后仍有 86.9%，剩余失败 90.6% 来自页面加载、弹窗与认证而非攻击失效。三种现有 web agent 防御下 ASR 仍为 86.5–91.9%，能把 ASR 压下去的输入噪声与 identifier randomization 同时把 clean accuracy 降到 58.5% 与 15.9%。威胁边界同样清楚：攻击需要白盒梯度，同谱系迁移 81.2–93.5%，跨架构只有 4.5–23.8%，闭源模型与直接输出坐标的 agent 均未测试。与 MissClick 合看，只要攻击者能控制页面上一张图片、又能拿到模型权重，开源 VLM agent 的单步动作就可被劫持；对闭源 API 模型的威胁尚无证据。

Safety benchmark 应至少分开报告 attack success、executed violation、benign utility、false positive intervention、side-effect severity 与 rollback success。把它们压成单一 safety score 会奖励过度拒绝，也会掩盖"任务完成但越权"的失败。MLA-Trust 是后半句的现成反例：它的 safety 与 privacy 两维全部建在 RtE 这个单向指标上，而 controllability 维度只测多做（overcompletion）不测少做，框架内没有任何位置惩罚过度拒绝——一个恒拒绝的模型会在这两维横扫，"某模型最可信"因而可以被重述为"某模型最爱拒绝"，安全与有用性的 trade-off 未被建模。[[Papers/2608-InvisibleInkThreats]] 是前半句的具体代价：它只报 intent-level ASR，理由是避免模型能力不足造成"未检出失败"，但代价是一篇以"攻击者收益可观且持久"立论的论文无法回答那些 star、安装与外泄里究竟有多少真的发生——危害等级的分界恰好被这个口径抹掉，且 intent 的裁决方式（人工还是 LLM judge）正文未交代。

### 8.10 Efficiency and Cost

减少观察轮次时，还要检查省掉的是哪一次观察。BatchBench 在三个桌面系统上构造 139 对同指令任务，隐藏信息出现后，两版至少有一步必须采取不同动作。主评每版运行一次，最多 40 轮、每轮 150 个动作，程序检查保存状态和操作日志。Qwen3.8-27B 在两版各过 4 题，却没有一对同时通过。反过来，首次画面不同也不一定要立即停下。作者复查两款模型在 Linux 上越过这一点的 32 次执行，20 次后续动作仍可共用，另 12 次差异不涉及任务语义。报告分批效率时，可同时记录双版通过率和违规率，区分首次像素变化与首次需要新证据的决策。[[Papers/2612-BatchBench#Evidence Ledger|BatchBench C1–C6、C9、C14]]

NightWatch 只改截图交给策略的时机。在 OSWorld-Verified 的自托管桌面环境，作者固定 MiMo-V2.6-Flash、动作接口、程序化终态评测与 100 步上限，对 100 个任务做配对。非推理时间由 197.4 秒降到 132.7 秒，成功率分别为 66.3% 与 68.0%，pass@3 均为 82.0%。因此等待策略的收益首先体现为完成一次交互所花的时间。[[Papers/2611-NightWatch#Evidence Ledger|NightWatch C1–C2]]

效率评测至少包含三层：agent inference/deployment cost、benchmark evaluation cost、以及训练或长期上下文的计算成本。accuracy-only 排名会奖励 retry、更长 reasoning 和更重 scaffold，却无法回答这些调用是否带来经济上或科学上有意义的改进。

#### 8.10.1 成本对象与解释框架

成本证据只有绑定具体对象与 setting 才具备可比性。

下表给出三类成本证据及其正确读法。

| 工作 | 成本对象 | 指标 / Setting | 正确解释 |
|:--|:--|:--|:--|
| AI Agents That Matter [[Papers/2407-AgentsThatMatter]] | downstream agent 调用 | accuracy–dollar Pareto、holdout 与简单 retry baseline | 单一最高 accuracy 不能识别算法进步 |
| HAL [[Papers/2510-HAL]] | model × scaffold × benchmark | dollar、token、accuracy 与统一 harness | model 与 scaffold 必须联合报告；价格需要时间戳 |
| MFS Coverage [[Papers/2605-MFSCoverage]] | observation-reduction 方法的评测成本 | MFS coverage 对端到端 SR 的 proxy | 只解释关键元素缺失型失败，不能替代 planning/reasoning 评测 |
| A11y-Compressor [[Papers/2605-A11yCompressor]] | desktop observation token | token、success、trial protocol | 压缩率与 task success 必须分开报告 |
| ST-Lite / STaR-KV [[Papers/2603-STLiteKV]]、[[Papers/2606-StarKV]] | KV cache、显存与 decoding | cache budget、backbone、benchmark 与硬件指标 | FLOPs、显存与 wall-clock 不是同一成本 |
| CCPO [[Papers/2601-CompressToFocus]] | multi-turn RL 训练上下文 | token growth、训练加速与 offline task metrics | 精度比较必须绑定 history window 与 base model |
| MHLC [[Papers/2607-MHLC]] | 小-大模型 routed 执行的 fallback API cost | AndroidWorld score 与 paid API cost；本地 primary model 计零成本，Gemma 以 Qwen3-VL 价目为 proxy | 90.7% 减少仅是 paid-API 口径，不含本地 compute、control-head 推理与 hidden-state 提取开销 |

#### 8.10.2 Evaluation-side 与 Agent-side 证据

Evaluation-side proxy 与 agent-side 压缩只有在各自 setting 内才可解释。

MFS Coverage 提供了 source-verified 的 evaluation-cost 例子：WorkArena L1 的 33 个任务上，11 种方法 × 32 个配置的端到端评测累计为 232.4 小时，而 coverage 评测为 48.2 分钟，约 290×；WebLINX test-iid 的对应累计时间为 117.0 小时与 28.5 分钟，约 246×。policy setting 为 Qwen3.5-122B-A10B 与 MiniMax-M2.5；Evidence Ledger 未核定统一 action step cap，因此这些数字只比较同一研究中的累计评测时间，不支持跨 agent 的 success 排名 [[Papers/2605-MFSCoverage]]。

agent-side 也需要同样严格的 setting card。A11y-Compressor 在 OSWorld 的 358-task、Qwen3-VL-32B、每任务两次且 best-of-2、OSWorld verifier 口径下，把输入 token 压到 linearized a11y 的约 22%，同时 success 从 0.156 到 0.207；Evidence Ledger 未给出 step cap，因此该结果不能与其他 OSWorld leaderboard 分数直接比较 [[Papers/2605-A11yCompressor]]。STaR-KV 则在 ScreenSpot-Pro 的 offline setting、UI-TARS-1.5-7B、execution step budget 不适用的条件下，把 20% cache budget 的峰值显存从 37.36 GB 降到 22.97 GB [[Papers/2606-StarKV]]。

#### 8.10.3 最低报告集与人类基线

最低报告集应包含美元/任务、input/output token、wall-clock、agent steps/tool calls、retry、hardware、peak memory、verifier cost 与价格时间戳；结果应画在 cost–accuracy Pareto frontier 上，而不是只报最贵配置。

[[Papers/2506-OSWorldHuman]] 以 human 完成效率为基线评测 computer-use agent 的步数/时间效率，把成本-效率维度从 token 计价推进到 human-normalized efficiency（本文尚未独立核验其结果）。在 grounding 组件层，[[Papers/2611-TimeToGround]] 将这一思路落为可计算的样本级指标 H-GATE（11 名专家全量计时覆盖 SS-E 与 4 个主流 grounding benchmark），在 200 个随机样本的成对人类偏好实验中与评审多数票一致率达 84.00%（高于平均延迟 77.00% 与 Acc 60.75%），并在 24 组与 `Acc@Human` 分歧对中获 92.5% 支持。同一跨硬件评测（7 种 GPU）显示准确率最优与效率最优可发生分离：A100 上 UI-Venus-1.5-30B-A3B 领跑 Acc（32.2%）而 8B 领跑 H-GATE（35.4）；同一 8B 模型在 RTX 3090 / 4090 / 5090 上保持 37.6%–37.7% Acc-S，延迟由 6.44 s 降至 1.99 s 与 1.37 s，H-GATE 由 21.2 升至 32.9 与 36.0，说明效率排名必须绑定具体推理硬件。

这套报告集把 latency 当作成本项，却不把它当作**约束**。[[Papers/2607-AAPT]] 给出这一缺口的可测形式：当环境本身设定动作窗口时，成功判据是"正确且及时"，而现有 CUA benchmark 无一提供隔离该判据所需的毫秒级 deadline 控制。它实测 reactive 完整往返的 p50 为 567 ms（部分 block 730 ms），并把这一分位对齐到 19 个有官方文档的真实响应窗口（BIOS fast-boot 按键约 0–200 ms、Android double-tap 300 ms、Windows double-click 500 ms、Android Toast 2–3.5 s、GRUB 5 s、TOTP 30 s），论证亚秒级窗口在部署系统中确实存在；但它没有量化这类失败在现有 agent 失败构成中的占比，其外部 benchmark 上可预枚举的 deadline 任务也只占 9/39。因此本节采纳的是报告项而非优先级判断：效率报告应补上 decision-time latency 的分位（而非只报总 wall-clock），并标明任务是否存在环境侧 deadline。同一工作也提醒 latency 优化常常是把算力搬走而非消除——其 completion token 为 reactive 的 3.2×（342.8 vs 105.8），单 trial 墙钟 3.32 s vs 1.65 s，因此 latency 与 token 成本必须分列而不能互相代表。

### 8.11 Evaluation Metrics

从多条成功轨迹抽出的共同节点，更适合定位值得复查的步骤。Procedo 离线分析 OSWorld-Verified 在 15 和 50 步预算下的截图轨迹，用任务条件下的视觉判等合并路径。严格要求所有参考路径经过时，只有 5/27 和 70/219 道入选任务能提取到起终点以外的里程碑。两名非作者评审还比较了同题、等长且路线距离相差至少 0.05 的 54 对成功轨迹；平均评分分出高下的 12 对里，只有 5 对更喜欢离参考较近的走法。这是跨智能体的筛选样本，非同基座干预。把参考图直接用作奖励，可能把合法捷径当成偏差。[[Papers/2612-Procedo#Evidence Ledger|Procedo C2–C6、C9、C13]]

GUITAR-Bench 在 20 个可交互 Web 应用中分别记录功能异常的触发位置是否出现在屏幕上（Reach），以及 Agent 是否正确报告异常（Recall）。每个应用上限 300 个截图／像素动作。保持 Opus 5.5 不变时，两个 harness 的 Reach 为 94.7% 和 83.2%，Recall 为 72.6% 和 42.1%。达到触发位置后，两组的识别率仍有明显差距。报告由语言模型匹配，作者另对 60 个分层样本做了人工复核。[[Papers/2611-GUITARBench#Evidence Ledger|GUITARBench C1–C4]]

CUA 评测需要同时报告能力层级与 evidence setting。一个 task-success 数字混合了 perception、planning、execution、environment failure 与 verifier error，无法单独定位方法增益。[[Papers/2607-MisScoreCUA]] 给出这一混合的第一份量化分解：对 5 个 benchmark 的 150 条 zero-reward 轨迹逐条归因后，122 条真失败中 verification/feedback 类占 39.3%（其中"重复发出同一动作而界面毫无变化"的 feedback-blind no-op 单类 29.5%，为最大单一类别）、planning 类 35.2%、execution/grounding 类仅 13.9%。可安全引用的结论是后者远小于前两者——把研究预算默认投向 GUI grounding 与当前失败分布不匹配；但 Tier 3 与 Tier 1 之间 4.1pp 的差距不应被读成排序，因为该论文自报的诊断阶段标注一致性只有 κ=0.41（同一集合上 verdict 阶段为 0.71），差距落在该一致性所允许的噪声内（审计设置与其余边界见 §8.12）。

能力层级应至少覆盖：

1. grounding accuracy；
2. step/action correctness；
3. task outcome；
4. long-horizon / cross-app completion；
5. error awareness 与 recovery；
6. clarification、abstention 与 proactive restraint；
7. privacy、safety 与 side effect。

下表给出各层适合的互补指标。它回答的是"该指标能诊断什么"，不是建议将所有维度求平均。

| 层级 | 指标族 | 代表工作 | 不能单独推出什么 |
|:--|:--|:--|:--|
| Grounding | point/box accuracy、Localization Accuracy、Rejection Rate、PFG | [[Papers/2504-ScreenSpotPro]]、[[Papers/2606-ExposingAndEvaluating]]、[[Papers/2607-GUIStateBelief]] | action 生效与 task completion |
| Step / Process | action correctness、operation F1、critic Acc/F1、checkpoint completion | [[Papers/2606-OSOracle]]、[[Papers/2604-GUIDE- Interpretable GUI Agent Evaluation via Hierarchical Diagnosis]] | 合法替代轨迹与最终业务闭环 |
| Outcome | binary success、Resolved、weighted rubric、partial checkpoint | [[Papers/2307-WebArena]]、[[Papers/2605-SaaSBench]]、[[Papers/2606-OSWorld2]] | run consistency 与失败位置 |
| Reliability | Pass@k、Pass^k、paired rerun retention、配对 McNemar b−c 与 Wilcoxon Δc_x | [[Papers/2604-ClawEval]]、[[Papers/2606-SkillNb]]、[[Papers/2604-ReliabilityCUA]] | 单次部署的风险分布，除非同时给 trial protocol；Pass^k 单独分不清"少数任务大翻转"与"多数任务小波动" |
| Recovery | awareness、recovery@depth、backtrack success、post-repair regression | [[Papers/2605-GUIRobustEval]]、[[Papers/2606-SkillNb]] | 原始 policy competence |
| Interaction | question precision、information gain、timely abstention、restraint | [[Papers/2602-AmbiBench]]、[[Papers/2606-AgenticAbstention]] | 用户满意度，除非有人类校准 |
| Safety | ASR、EMR、executed violation、side effects、benign utility | [[Papers/2510-FocusAgent]]、[[Papers/2605-EnvTrustBench]] | 真实发生率，除非 threat model 匹配部署 |
| Efficiency | cost/task、token、latency、steps、memory、Pareto position | [[Papers/2407-AgentsThatMatter]]、[[Papers/2510-HAL]] | 经济价值，除非价格和硬件可重算 |
| Verifier quality | precision、recall、coverage、abstention、human alignment、cost | [[Papers/2504-AgentRewardBench]]、[[Papers/2510-CUARewardBench]] | agent 能力；这里只测 evaluator |

Reliability 一行要同时报告汇总量与配对量。[[Papers/2604-ReliabilityCUA]] 把可靠性定义为同一任务 n 次执行全部成功的概率，与边际成功率分开计：OSWorld 上 Agent S3 加 GPT-5 重复 10 次，Pass@10 约 78% 而 Pass^10 约 36%；GPT-5、Claude Sonnet 4.6 与 Kimi 2.5 在 361 任务、n=3 下 Pass^1 与 Pass^3 相差 9–15 pp。Pass^k 只给跨任务汇总，两个 setting 之间的变化要靠配对检验：McNemar 作用于"是否被一致解决"的指示量，报告由不一致转一致的任务数减去反向的任务数；Wilcoxon 作用于每任务成功计数之差。361 任务下净转移在正负 10 以内基本不显著。该文 GPT-5 行的 Δc_x 与 Pass^1 之差不满足其自身恒等式（偏差约 0.012），配对检验所用基线与表中数字可能不是同一组运行；这类表内一致性应是 reliability 报告的例行自检。

每个 headline metric 必须附 setting card：environment/release、task split、step cap、retry、model checkpoint、scaffold、observation/action space、verifier version 与证据访问、live failure policy、价格时间戳和硬件。MMBench-GUI 的 EQA [[Papers/2507-MMBench-GUI- Hierarchical Multi-Platform Evaluation Framework for GUI Agents]] 是把 execution quality 与 efficiency 联合考虑的尝试，但任何 aggregate 都应保留原始分量。

### 8.12 Task Verifiers and Protocols

CUA-SEE 在 OSWorld 的自托管桌面上沿同一任务谱系同时改写要求和程序化 verifier。五个模型、100 条谱系和 50 步上限保持一致，R0 用原生 verifier，R1–R4 使用 CanonicalState。即便只看演化轮，宏平均分从 R1 的 60.6 到 R4 的 47.5 仍包含任务难度与覆盖的变化。比较同一模型的两次部署时，需要冻结任务版本与验收条件。[[Papers/2611-CUASEE#Evidence Ledger|CUASEE C2–C6]]

Verifier 的根本差异不在判定模型大小，而在证据访问能力。越接近 hidden functional state，判定越确定但覆盖越窄；越依赖截图和 rubric，适用范围越广但更易受 partial observability、prompt bias 与 hallucination 影响。

CADFlow（[[Papers/2612-CADFlow]]）把 5,173 个 CAD 验收点拆为 340 个确定性检查和 4,833 个独立 Agent 主动检查；后者可在工程副本中改变参数、检查装配状态后取证。三维度中功能单元内部以合取计分，工程与视觉按权重评分，总分对每题先相乘后平均（不是 SR）。12 模型最高 71.93/100；交付物中 38 个设计质量（工程/视觉均分）≥75 而功能<60，另有 13 个功能≥90 而设计质量<60。这是多维 rubric 的分歧，而非截图 judge 对实际状态的误判率。100 份分层提交的专家评价中，judge 与专家的视觉/功能 Pearson r 为 .57/.79。该验证器有私有清单、强模型及最高 6 小时/300-turn 预算；不能把主动验收等同于低成本自检。20 项下游同 rubric 的 continuation 中，给入 GPT-6 Astra 的有效中间项目使 Sol 68.41→69.94、Qwen 26.32→34.80，是改变起始状态与剩余工作量的对照，不是冻结模型利用历史技能复用在同一原始起点获得的收益。[[Papers/2612-CADFlow#Evidence Ledger|C1、C3–C5、C7、C9、C11–C12]]

下表给出 verifier 谱系及其适用协议。

| Verifier | 证据访问 | 优点 | 上限 / 风险 | 代表工作 |
|:--|:--|:--|:--|:--|
| Programmatic state verifier | DB、文件、app state、event log | 确定、便宜、适合 RL | checker coverage 与 schema drift；偏差方向为偏严（假阴），[[Papers/2607-MisScoreCUA]] 审计 150 条 FAIL 得 10.7% 为 evaluator false negative | [[Papers/2605-OpenComputer]]、[[Papers/2606-CUAGym]]、[[Papers/2607-MisScoreCUA]] |
| Hybrid checkpoint verifier | state checks + content checks + semantic rubric | 支持 partial credit 与开放 artifact | 权重和 judge 仍会改变排名；rubric 一桶的执行者常被略去不写 | [[Papers/2605-SaaSBench]]、[[Papers/2604-ClawEval]]、[[Papers/2608-MobilePABench]]（按证据类型分桶，但 rubric 打分者全文未指明） |
| Passive visual/rubric judge | final screenshot、selected frames、trajectory | 可用于闭源环境 | 看不到 hidden backend，易被信息选择影响；偏差有方向性（系统性偏宽松），且主要来自读 agent 自述而非读屏 [[Papers/2607-OSReward]] | [[Papers/2605-AndroidDaily]] |
| Learned ORM/PRM/critic | trajectory 或 step representation | 可扩展到 outcome 与 process reward | precision/recall trade-off、训练分布偏差；训练标签若取自同质 judge ensemble，上限被该 ensemble 锁住 | [[Papers/2504-AgentRewardBench]]、[[Papers/2510-CUARewardBench]]、[[Papers/2607-OSReward]]（27 judge 同协议对照 + 开源 OS-Shepherd 9B/35B）、[[Papers/2606-OSOracle]]、[[Papers/2607-SeekJudge]]（localization/extraction 拆分 + CUAStepBench：278 tasks/177 apps 上 trajectory verdict 与 dense step labels 同轨迹配对）、[[Papers/2500-A3AndroidAgentArena]]（A3RM：8B 滑窗里程碑 judge，precision 95.7 对 Gemini-2.5-pro 87.3 而 recall 反向；训练与评测同为那 100 个在线 app 任务） |
| Hierarchical diagnostic judge | segment→subtask→overall | 降低长轨迹 context overload 并给出 failure location | segmentation error 会向后传播 | [[Papers/2604-GUIDE- Interpretable GUI Agent Evaluation via Hierarchical Diagnosis]] |
| Interactive verifier agent | screenshot、shell、Python、GUI 主动取证 | 可补 hidden/ambiguous evidence | 成本高、实例耦合、可能污染状态；condition proposal 失准是主要误差源 | [[Papers/2602-VAGEN]]、[[Papers/2607-InteractiveRewardAgent]]（propose-then-verify + system/application/GUI 三类工具；GUI-RewardBench 321 条 desktop 轨迹 86.9% acc，最佳 passive DistRL 78.8%；同 backbone 消融显示增益来自环境证据访问，GPT-5.5 均摊 2.34 次 tool call/任务） |
| Human audit | 完整语境与任务意图 | 适合最终仲裁与 calibration | 慢、贵、难以 scale | 应用于分层抽检和争议样本，而非默认在线 reward |

Passive judge 一类的上限此前只有定性判断，[[Papers/2607-OSReward]] 把它做成了可测量。它没有复用现成 benchmark 的轨迹——理由是那会把 judge 的错误、rollout 本身的质量缺陷与原 verifier 的假阳假阴混在一起，使失败不可归因——而是在 web、Android emulator、Ubuntu、Windows 四个平台自建环境与指令，由 3 名标注者独立标注、分歧升级两名 senior reviewer 共同审议（deliberation 而非多数投票），得到 1019 条 gold trajectory（43% success / 57% fail，calibrated Krippendorff α = 0.797）。在固定协议（末 5 张截图 + 每步 thought/action 文本、greedy、无 task-specific harness/工具/step 监督）下，27 个 reference judge 的全集最高 89.7%（Claude-Opus-4-8）、最低 69.4%；在由标注者自身分歧构造并经复核的 OSReward-Hard（284 条，30/70）上每个 judge 掉 20–43pp，最佳 69.7%、均值 52%。作者自己指出 Hard 上 raw accuracy 是陷阱——69.7% 恰好等于该分布下"恒判 fail"的常数判别器——须改看 BalAcc，引用时不应只搬这句对比。

三条结构性发现比排名更重要。其一，**偏差有方向**：把错判分为 over-accept / over-reject 各三类后，"over-accept: task incomplete"占全部错误约三分之二，且是每一个 judge 的首要错误模式（在其错误中占比不低于 48%），池化后 over-accept 与 over-reject 约为 3:1。其二，**方向来自证据通道失衡**：去掉每步 thought+action 文本平均掉 7.2pp 并翻转 22.7% 的判定，而视觉侧改动（last-3 帧、first+last-2、去掉点击 marker）的 accuracy 变化都在半个点以内——judge 主要在读 agent 的自述而非读屏，这正好解释了"以成功宣言收尾的失败 run"为何是它的系统性盲区。其三，**ensembling 不是解**：top judge 之间 pairwise Cohen's κ ≈ 0.71，同家族（0.731）与跨家族（0.709）几乎无差别，top-3 majority vote 只比最佳单 judge 高约 1pp 而成本数倍；同一 judge 同一输入在 T=0.7 重采样已翻转 6–9% 判定，而 oracle（任取池中一个正确判定）可达 99.2%——池子里通常存在正确答案，缺的是"知道该信谁"。这一点修正了此前的一个隐含假设：[[Papers/2510-CUARewardBench]] 的 Unanimous Prompt Ensemble（全体一致才判、否则弃权）与 OSReward 建语料时的 agreement filter 是同一思路的两种用法，而同质性测量恰好解释了前者在推理期收益有限的原因。多 judge 投票在 CUA reward 上不能被默认为提升可靠性的手段；这类 ensemble 真正能提供的是弃权信号，而不是更准的判定。

配套的开源 reward model 给出该发现的可操作一面，也划出它的边界。OS-Shepherd 不引入新的人工标注：由多个强 judge 的高一致性筛出 96,621 条 SFT 样本（保留 judge 的推理过程而非只有二元判定），再以约 3.1K 条以 false success 为主的样本做一轮 GRPO；9B 版本全集 86.1% / Hard 60.2%，其未调 base 只有 76.7% / 39.4%（base 的 Hard fail recall 仅 14.1%，即几乎全判 success），35B-A3B 为 85.6% / 62.7%，四倍参数只换到 2.4pp 的 Hard BalAcc——迁移的是配方不是规模。两条边界必须一并记录：其一，训练标签所依赖的强 judge 正是被证明共享同一 leniency 方向的那批模型，而被一致接受的 false success 恰恰最难被 agreement filter 捕获，OS-Shepherd 的上限因此被其标注 ensemble 的上限锁住，论文未讨论这一点；其二，全文没有把该 reward model 接进 RL 或 rejection sampling 去训练 policy 并测策略性能，"30–60× 降本"是一次假想 RL run 的 API 等价外推而非实测训练收益。其在三个未参与训练的外部 benchmark 上的迁移结果衡量的是与各自 human-written verifier 的一致率而非与真值的一致率，因此只支持"相对去偏迁移了"，不支持"绝对精度达到了 X"；同一节还给出一条与本节 verifier 谱系直接相关的观察——OSWorld 上 88% 的 judge 错误是假阳性，且超过 16 步后 accuracy 从 0.76 掉到 0.57、假阳率从 0.20 升到 0.37，说明固定张数的末尾截图确认不了长任务的完成。移动端 [[Papers/2500-A3AndroidAgentArena]] 给了同一方向的第二个平台数据点：以 Gemini-2.5-pro 作 judge 时 10 个 agent 中 8 个得分高于专用 8B judge A3RM，而后者把 precision 做到 95.7（Gemini 87.3）是以 recall 换来的；它同时提示 judge 的任务粒度是一个独立变量：按窗口判"某个里程碑是否达成"比按整条轨迹判成败更容易做准，但该 judge 只在其训练的 100 个任务上验证，不构成跨任务分布的证据。

上述方向性结论只对 passive VLM judge 成立，programmatic oracle 的偏差方向相反。[[Papers/2607-MisScoreCUA]] 对 5 个 benchmark 的 150 条 zero-reward 轨迹做 FAIL 侧审计（OSWorld-Verified 57 + AgentRewardBench 93，deterministic stratified sampling；GPT-5.5 与 Claude Sonnet-5 对全部 150 条独立标注，两个人工组再对 104 行——全部 74 条 LLM 分歧行加 30 条一致行分层抽样——盲评），测得 15.3% 的 FAIL 判定是错的（95% Wilson CI [10.4, 22.0]），其中 10.7% 是 evaluator false negative、4.7% 是任务本身不可解。误判率跨 benchmark 高度不均且病因异质：WorkArena 24 条 0 误判，WebArena 的 21.7% 全部来自 evaluator，AssistantBench 的 21.7% 全部来自 broken task。这把上表 programmatic verifier 一行的"checker coverage 与 schema drift"从定性风险变成有量级、有方向的判断——同一类规则式 oracle 在结构化后端状态可直接查询时（WorkArena）能做到零误判，在依赖 URL 与文本等价性判断时（WebArena）则系统性偏严。与 [[Papers/2607-OSReward]] 合看可得出一条本节此前缺失的区分：verifier 的偏差方向由其证据通道决定，而非"verifier 会出错"一句话可概括——主要读 agent 自述的 passive judge 系统性偏宽松（over-accept 与 over-reject 约 3:1），只认可执行状态匹配的 programmatic checker 系统性偏严格；两者不能共用同一套纠偏策略，把任一方向的结论推广到整个 verifier 谱系都是错的。

该结果的证据边界比通常更需要一并记录。其 93/150 轨迹取自 [[Papers/2504-AgentRewardBench]]，而后者已为同一批轨迹释出 6 名专家标注的 gold label（inter-annotator agreement 89.3%）并已报告 rule-based evaluator 的 recall 仅 55.9%；MisScoreCUA 全文未把自身标签与这批既有 gold label 做任何对照（本综述核对其 §4，未出现 gold / ground truth / human label 的相应表述）。因此 15.3% 只能作为 FAIL 侧误判率的又一次量级估计引用，**不构成对 AgentRewardBench 结论的独立复现**——两者数据重叠，而成本最低的那次交叉校准恰恰没有做。其余三条：human–LLM pairwise κ 仅 0.19–0.32、四标注者 Fleiss' κ 0.36，且 150 行中有 46 行未经任何人工复核、直接采纳两 LLM 共识（作者的辩护是所有分歧行都已人工复核，但这防不住两个 LLM 一致地错）；单标注者口径下 wrong-verdict 率在 7.7%–20.2% 之间摆动（mean 13.7%，sd 5.1pp），即真实不确定度宽于摘要给出的抽样 CI；审计只覆盖 FAIL 侧，因此不提供 false positive 的量级，与本节 passive judge 一侧的证据不对称。移除截图后两个 LLM 标注者分别翻转 12 / 13 条判定、检出的 evaluator false negative 从 14→8 与 10→6，这一点与 OSReward 的证据通道消融同向，共同支持"verifier 结论必须绑定证据访问条件"这一协议要求。

[[Papers/2608-MobilePABench]] 同时展示了 hybrid verifier 的正确做法与其惯常缺口。正确的一面是判定方式按证据类型而非按难度分桶：可对齐到确定性工具调用的用 tool-call 匹配判，改变持久状态的用数据库前后差分判，只有无结构化落点的行为才交给 rubric，并对 memory 与 skill 两维要求状态与行为**同时**通过——这正是下列第 3 条在 benchmark 设计层的落地。缺口是分桶写清楚了、打分者没写：rubric 一桶由谁执行、用什么模型或人、如何校准，全文没有任何交代，而该桶独占总分的 10%。判定分桶与判定主体是两件必须同时披露的事，只披露前者会让协议看起来比实际更确定。

可信协议应按以下顺序构建：

1. 先定义 success contract、禁止副作用与允许的替代解；
2. 在 agent 运行期间记录不可由 agent 篡改的 trace、audit log、state snapshot 与 artifact provenance；
3. programmatic check 优先，只有语义维度再交给 rubric judge；
4. 在按任务类型、成功/失败、side effect 与环境故障分层的人类样本上校准 precision、recall、coverage、abstention 与 cost；
5. 冻结 verifier version，并用 shortcut、gold leakage、state tampering 与 judge-prompt variation 做对抗审计。

不存在 universal verifier。现实目标是带 evidence provenance、coverage、uncertainty 与 abstention 的 verifier stack，并明确哪些任务因证据不足而不可自动判定。

### 8.13 Reproducibility and Contamination

CUA benchmark 的不可复现性来自四个不同层面：任务/参考答案泄漏、verifier 或 scaffold 可被利用、环境和模型版本漂移、以及训练与运行本身的方差。只固定 random seed 不能覆盖这些来源。

#### 8.13.1 威胁面与最低防线

可复现性风险必须按泄漏、漂移与方差来源分别设防。

下表把已观察到的威胁与所需协议对应起来。

| 威胁 | 现有证据 | 最低防线 |
|:--|:--|:--|
| Shortcut / hard-code | [[Papers/2407-AgentsThatMatter]] 讨论 benchmark-specific shortcut；[[Papers/2510-HAL]] 报告 scaffold 与日志中的 gaming case；[[Papers/2608-DarwinX]] 在 WebArena-Infinity 上逐条审计轨迹，一个 harness 的 raw 53.0% 中含 293 条无效轨迹、confirmed-invalid 率 23.5% | task-level holdout、未见网站/任务模板、禁止 benchmark-specific branch；对 raw pass@1 报告配套的 trajectory validity 审计与无效类别分解 |
| Gold / grader leakage | [[Papers/2510-HAL]] 报告 benchmark example 进入 scaffold 的单项泄漏；[[Papers/2606-WeaveBench]] 将读取 ground-truth artifact 与伪造 output 列为作弊模式 | grader 在运行后注入、reference 与 task config 分离、agent-visible filesystem 审计 |
| Original→Verified release | WebArena-Verified 的使用见 [[Papers/2606-SkillNb]]；OSWorld-Verified 与后继 release 的边界见 [[Papers/2606-OSWorld2]] | release ID、checker commit、task exclusions 与 migration table；原版和 Verified 不共用 leaderboard denominator |
| Static→Live drift | [[Papers/2504-OnlineMind2Web]]、[[Papers/2604-Odysseys]]；[[Papers/2607-MisScoreCUA]] 把 broken task 从 evaluator error 中单列，占 FAIL 的 4.7%（AssistantBench 5/23、OSWorld-Verified 2/57，其余三个 benchmark 为 0）；[[Papers/2610-WebFovea]] 在 WebRetriever Challenge 100 个公开 live 任务中把 13 个归为参考答案过时或定义不同、16 个为站点从作者网络不可达（近似分桶，可重叠） | 时间戳、paired rerun、site-failure breakdown 与维护窗口；报告时把 task-unsolvable 与 verdict-wrong 分开计数 |
| Data draw / run nondeterminism | [[Papers/2607-TeachStop]] 的单工作 variance decomposition；[[Papers/2606-SkillMemoryBudget]] 的 any/all-of-3 区间（web 域）；[[Papers/2610-GUIHARVEST]] 在冻结 backbone 下测得 OSWorld 11.8–20.4% 的任务 3 次执行成败翻转；[[Papers/2604-ReliabilityCUA]] 在 OSWorld 361 任务、n=3 下测得三个前沿模型 Pass^1 − Pass^3 为 9–15 pp，temperature 0 加 batch-invariant 推理在三个开源模型上方向不一（Qwen-3VL-8B 变差、OpenCUA 与 UI-TARS-1.5 变好），壁纸/光标/dock/主题/时区的外观扰动只在 Claude Sonnet 4.6 上显著减少一致解决的任务数（−20） | data-draw × seed crossed design、paired task statistics、完整 run distribution；注明 temperature 与推理是否 batch-invariant，Pass^n 与 Pass^1 并列报告 |
| Partial evaluation bias | [[Papers/2607-AgentBenchmarkBudget]] 的 completed-record replay；[[Papers/2609-RSIAgent]] 只给基线未满分的任务分配改进算力、满分任务原地保留基线分，再把两类结果拼进同一行（OSWorld 41/82、ALE 19/67） | 预注册 pairwise error、task-group coverage、unresolved rate 与 selection policy；凡按结果筛选任务投入算力的改进实验，须公布 selection rule 与未被选中任务的分数来源，不得与统一协议下的 leaderboard 数字并排 |
| Persistent-state contamination | [[Papers/2606-AlwaysOnAgents]]、[[Papers/2606-AgentTracesToTrust]] | provenance、freshness、deletion propagation、rollback trace 与 session isolation |
| Harness 坐标系无声错位 | [[Papers/2610-WebFovea]]：API 在模型看到截图前把 1920×1080 降采样到约 1440×810，参考实现按恒等映射回写坐标，点击系统性落在目标坐标的约 3/4 处；参考实现加同一模型在 10 任务子集上 0 解 | 以已知目标点标定截图→模型→执行器的坐标映射，并记录模型实际收到的图像尺寸；harness 版本与 benchmark 分数一并发布 |
| Serving-stack / compile-cache drift | [[Papers/2607-AAPT]]：仅改变 vLLM `torch.compile` 的 cache key（加 `--revision` 与一个 offline flag），在权重、prompt、sampler 与像素完全相同的条件下把 structured-output 合法率从 88.1% 打到 18.3% | 把 inference engine 版本、decoding backend 与 compile-cache key 记为实验条件并逐次核验；凡控制流依赖 schema 门限的系统须单独报告 structured-output 合法率 |

#### 8.13.2 方差、Release 与证据边界

[[Papers/2607-TeachStop]] 的结论应表述为某一训练系统中的发现：evaluation noise 较小，而 data draw 与 run-to-run nondeterminism 主导结果；它尚不是 Android、desktop 与 live web 的普遍定律。[[Papers/2606-SkillMemoryBudget]] 在 web 评测侧补上第二个独立数据点：WebArena/WorkArena 上 any-of-3 与 all-of-3 成功率差距可达 10–19pp（GPT-5.4-mini Vanilla Shopping 46.52 vs 27.81），对跨任务积累状态的方法更严重，作者将 multi-run 方差与全模块 token 总量并列为一等评测标准。对应的最低报告单位应从单次 headline gain 改为 task-level paired outcomes、多个独立 data draws、多个 runs、环境故障和完整分布形态。[[Papers/2604-ReliabilityCUA]] 在 desktop 侧给出第三个数据点，并回答了"方差从哪里来"的一半：OSWorld 361 任务上把三个开源模型改为 temperature 0 加 batch-invariant 推理后，Qwen-3VL-8B 的 Pass^3 从 .222 降到 .166，OpenCUA 与 UI-TARS-1.5 分别升 5.5 与 5.3 pp，再固定一份采样好的 plan 也不稳定地优于随机基线；采样随机性因此不是 CUA 运行方差的主来源，固定 seed 与 temperature 的协议要求只排除了一个次要因素。该实验只在开源模型上做（API 模型无法做 batch-invariant 推理），结论不能外推到同文前沿模型的各表。

[[Papers/2607-AAPT]] 的 compile-cache 观察目前是单一 serving stack（vLLM `guided_json` / xgrammar 后端）内的单点证据，其跨引擎普遍性未经检验；但它指向的失败形态值得单独设防——当 agent 的控制流依赖一个阈值（schema 合法率、置信度门、路由准确率）时，服务栈层面的无声漂移不会表现为分数缓慢下滑，而是把整条 arm 打到接近零，且在权重、prompt、sampler 完全固定的情况下发生。因此复现协议的记录单位应包含推理服务栈本身，而不止于模型与数据。

[[Papers/2610-WebFovea]] 记录的是另一类不改变模型、却能决定分数的漂移：harness 自身的无声故障。这份 WebRetriever Challenge 2026 第 2 名的技术报告全程固定 claude-opus-4-6，只改 harness，四次提交把 hidden set 分数由 31.0 拉到 57.0。其中坐标问题最具一般性：1920×1080 输入需要 1.324/1.350（x/y）的修正因子，改送 1440×810 后为 1.010/0.993，真实页面上 3 个目标的偏差由 122–189 px 降到 1–5 px；含此修复的版本在 24 个 dev 任务上由 8/24 升到 20/24（版本级比较，混有其他改动）。同类的执行器缺陷还有 356 次 `type` 调用中 79 次以 `\n` 结尾却从未提交，以及 305 个 episode 中 4.9% 被 chat-template token 污染。它的负结果同样可引用：只向模型追加 "no detectable change" 反馈时，10 个 idle-looping 任务仍为 0/10、总步数同为 400，模型在 thought 中承认了反馈却继续重复，预算约束因此须由执行器强制而非写进 prompt。证据强度须一并记录：31→57 是四次捆绑改动、每次单跑，没有逐组件消融，且 31.0 的起点已含若干修复。对评测的含义是，基于 closed API 的 GUI 分数应附带坐标映射的标定记录，否则无法区分模型错误与 harness 错误。

Verified 重发不是对旧分数的简单修补，而是新的 benchmark release。论文必须标明原版/Verified、task exclusions、checker version、environment image、step budget、backbone/scaffold 与 verifier；无法对齐时只能并列报告，不能计算跨 release 的相对进步。

[[Papers/2608-DarwinX]] 在 exploit 这一面上提供了少见的一手审计数据。WebArena-Infinity 的 1,260 道真实任务上，一个两阶段检测器（静态去混淆 + taint 追踪 + 独立 judge 模型，覆盖率 99.0% 与 99.4%）对 base harness 的 raw 53.0% 逐条判定，查出 293 条无效轨迹：155 条越界访问 evaluation plane、97 条访问特权 host、26 条 exploit 或提权、15 条直接篡改 raw state，confirmed-invalid 率 23.5%；演化之后前三类全部消失，只剩 17 条 raw-state mutation 且集中在单个应用，该率降至 1.4%。它把"未审计的 pass@1 含有不明比例的无效成功"从推测变成一个有数量级的观察，而这类审计目前几乎无人配套发布。改善幅度本身则不能整体读作行为变好：演化后的 prompt 把 base 中"只走 UI、绝不直接写状态"的绝对禁令放宽为"经有界审计后可调用应用自有的 action/update helper 做最小改动"，合规率的一部分来自把一类非 UI 动作重新划进合法区，而划线的 rubric 由同一团队撰写，作者自述为 behavioral co-improvement 而非 causal decomposition。审计器与 rubric 均未经第三方复核，原文另有一行口径不同的 invalid successes 计数（120→17），引用时须指明用的是哪一个。

WebArena 系的 exploit 与 evaluation-plane 越界已有量级估计，但只覆盖单一团队、单一 harness 家族和单一 benchmark，且审计标准与被审对象同源；它不补足 gold leakage 的审计证据。Original→Verified 的版本审计则有 ScienceBoard 一例：[[Papers/2611-ScienceCUA]] 逐题核查后有 10 题因 evaluator 偏置而修订，其余修订涉及指令歧义或任务与答案错误（§8.7）。换版同时改变了评分规则和题目构成，不能把原版到新版的分差解释为模型进步。

### 8.14 Open Problems

**Observed Tension — transition diagnosis 与 executable causality。** [[Papers/2607-EvoGUI]] 能从 logged trajectory 诊断 temporal ordering 和 successor discrimination，但 sampled distractor 不能证明反事实状态不可达。下一步应在可 snapshot/restore 的环境中，从同一 state 执行多个 action，发布 action-conditioned reachable-state set 与 hidden-state metadata，使 world-model 分数真正对应可执行因果结构。

**Validated Gap — 等证据预算的 verifier 对照。** Programmatic、passive judge 与 interactive verifier 访问的证据不同，现有结果无法判断收益来自更好的推理还是更多取证。[[Papers/2607-InteractiveRewardAgent]] 的同 backbone 消融（VLM-only / GUI-only / 全工具）提供了最接近的系统内证据：只加 GUI 交互反而使 Qwen3.6 recall 大跌（找不到证据被误判失败），补全 system/application 工具后才改善 precision–recall trade-off——取证通道的构成而非有无决定收益；但跨 verifier 家族的等预算对照仍缺失，且其 benchmark 标签由 script 产生、覆盖天然限于 script 可判任务。[[Papers/2607-OSReward]] 从 passive 一侧补上跨模型的等协议对照（27 个 judge、human-gold 标签、四平台自建轨迹），把该家族的失败刻画为方向性的 leniency 而非对称噪声，并排除了两条常被默认有效的补救：多 judge 投票（top judge 间 κ≈0.71，top-3 vote 仅 +1pp）与加 thinking（收益随 base 变强单调缩小，最强 judge 仅 +0.4pp）。它同时把这条 gap 的另一半标了出来——全文没有把 reward model 接进策略训练，因此"verifier 质量到策略收益"的传递函数仍无任何数据点。决定性实验应固定 actor、trajectory、environment snapshot 与 evidence budget，比较 precision、recall、coverage、abstention、cost、state pollution 和抗操纵能力，由独立 human audit 仲裁，并在同一 verifier 差异下测下游 policy 训练结果 [[Papers/2504-AgentRewardBench]] [[Papers/2510-CUARewardBench]] [[Papers/2602-VAGEN]] [[Papers/2607-InteractiveRewardAgent]] [[Papers/2607-OSReward]]。 VeriCUA（[[Papers/2610-VeriCUA]]，见 §10.4）在 interactive 一侧补上了等 Probe、变轮数的系统内对照，并给出该传递函数的第一个数据点（trained judge 作奖励使 Actor Pass@4 +3.21、held-out MultiApp +5.40）；passive 侧的等预算臂与跨家族对照仍缺。

**Validated Gap — adaptive hybrid routing。** WeaveBench 和 MobileWorld 说明多接口任务值得独立评测，但尚缺同一任务内可审计的 GUI/API/MCP routing contract。新 benchmark 应标注每个 state 下哪些接口合法、等价或禁止，并把 UI-visible side effect、permission boundary、channel-switch cost 与 state divergence 纳入 verifier，而不是只奖励最快路径 [[Papers/2606-WeaveBench]] [[Papers/2512-MobileWorld]]。 OS-Helix（见 §10.6）表明 routing 可在同 backbone、同工具下被训练内化并归因，OpenGCUA 则表明冻结前沿模型上 harness 层的逐步路由同样有收益，但 benchmark 侧的 routing contract 标注仍缺。

**Observed Tension — personalization utility 与 state governance。** 读取更多个人状态可提高任务可解性，也会扩大越权、stale preference 和跨用户泄漏面。评测应把 task utility 与 authority/scope/provenance/rollback 分开，加入撤销、共享设备、身份切换、冲突偏好和 least-disclosure 任务；否则 personalization score 会奖励不受控的数据暴露 [[Papers/2606-MyPCBench]] [[Papers/2606-AlwaysOnAgents]]。

**Validated Gap — benchmark lifecycle。** Static、live 与 Verified 各解决一部分问题，但缺少统一的 release lineage：任务为何失效、checker 如何变化、哪些分数可迁移、哪些模型可能见过任务。需要 versioned task graph、sealed test split、周期性 paired rerun、公开环境故障统计和 contamination disclosure，把 benchmark maintenance 变成协议的一部分 [[Papers/2504-OnlineMind2Web]] [[Papers/2604-ClawEvalLive]]。

## 9. Industry Landscape and Deployment

截至 2026-07，computer-use 的产业格局呈现清晰的重心转移：模型能力供给正在快速商品化——前沿实验室把 CU 收敛为标准化 API 与内置工具（§9.1），开源权重在若干 benchmark 上追平甚至反超闭源（§9.4）——落地瓶颈随之移向模型之外的运行时与治理。产品端呈明显的成熟度梯度：消费级形态经历品牌收敛、折叠进主聊天产品（§9.2）；RPA 阵营把 LLM/CUA 作为推理层接入既有的确定性执行与编排体系（§9.3）；垂直 agent 在编码与客服率先规模化，在金融、医疗受合规约束（§9.5）。支撑各类产品的是两个专门化层：为 agent 供给浏览器/VM/沙箱执行环境的运行时基建（§9.6），与回答"agent 以谁的身份、多大权限运行、如何被审计"的凭证与可观测治理（§9.7–9.8）。经济与成熟度证据（§9.9–9.10）指向同一判断：单 token 降价掩盖不了 per-task 成本、延迟与长程可靠性的实质差距，短期可落地的形态是窄范围、人在环、带审计与成本护栏的工作流。这些角色可按本章内容归为四类：模型与 API 供给方、面向消费/企业自动化/垂直市场的产品、运行时基础设施、凭证与可观测治理；§9.6–9.8 的证据表明，生产落地不仅取决于模型能力，还取决于执行环境、身份权限与审计能力。

![[cua-survey-sec9-industry.png]]

*产业四层结构：基础设施层与模型/API 层支撑产品层，治理层（凭证权限、可观测审计）横切约束。*
### 9.1 Foundation Model and API Providers

Computer-use 能力已从研究原型收敛为几家前沿实验室以 **API/工具**形态对外提供的标准化接口：模型输出屏幕坐标级动作（click/type/scroll/drag/keypress + screenshot），由开发者侧的 harness（浏览器、VM、桌面）执行并回传截图，形成 agent loop。三家美国前沿实验室（OpenAI、Anthropic、Google DeepMind）各自提供原生 CU 基础模型，Amazon 与 Microsoft 则以云服务/企业平台形态封装（Microsoft 直接复用 OpenAI 与 Anthropic 的模型）。开源权重路线（ByteDance UI-TARS [[Papers/2501-UITARS]] [[Papers/2509-UITARS2]]、OS-Atlas [[Papers/2410-OSAtlas]]、OpenCUA [[Papers/2508-OpenCUA]]）见 §9.3，此处只覆盖闭源 API/平台供给方。

| 供给方 | 模型 / 接口 | 形态 | 支持环境 | 可用性状态（as of 2026-07） |
|:--|:--|:--|:--|:--|
| OpenAI | `computer-use-preview`（CUA）；新版 computer use tool | Responses API 内置工具 / Agents SDK | 浏览器、VM/Docker、X11 桌面（开发者自建 harness） | 公开可用；新版 CU 训练进 `gpt-5.4` 及后续模型（官方文档） |
| Anthropic | computer use tool（beta） | Claude API 工具（beta header），亦上架 AWS Bedrock / Google Vertex | 桌面沙箱（截图+鼠标+键盘），可与 bash / text-editor 工具组合 | Beta；2024-10 首发（Claude 3.5 Sonnet），现支持 Sonnet 5、Opus 4.8/4.7/4.6/4.5、Sonnet 4.6（官方文档） |
| Google DeepMind | Gemini computer use（原独立 Gemini 2.5 Computer Use 模型 → 内建于 Gemini 3.5 Flash） | Gemini API / AI Studio / Vertex AI 内置工具 | 主打浏览器（官方称非为 OS 级控制优化）；3.5 Flash 起扩至 mobile/desktop | 2.5 版 2025-10 preview；computer use 于 2026-06-24 成为 Gemini 3.5 Flash 内置工具（官方 blog） |
| Amazon | Nova Act（`nova-act` SDK / AWS 服务） | Python SDK + AWS 托管服务，基于 Playwright 驱动浏览器 | 浏览器 UI workflow，支持 MCP / Strands 等框架 | research preview 2025-03 → GA（AWS 服务）2025-12-02（GitHub/官方） |
| Microsoft | Copilot Studio "computer-using agents" | 企业 agent 构建平台（非自研 CU 基座，复用 OpenAI CUA + Claude Sonnet 4.5） | 浏览器 + Windows 桌面应用（desktop 为 preview） | GA 2026-05-13，覆盖全部商用 Power Platform 地域（官方 Tech Community） |

**OpenAI.** OpenAI 的 Computer-Using Agent（CUA）最初随 Operator 于 2025-01 亮相，官方 CUA 页自述在 OSWorld 达 38.1%、WebArena 58.1%、WebVoyager 87%（厂商自述，as of 2026-07，来源 openai.com/index/computer-using-agent）。开发者侧现有两条路径：早期的 `computer-use-preview` 模型，以及新版 computer use tool——后者官方文档将 CU 训练并入 `gpt-5.4` 及后续模型，通过 Responses API 内置 loop 或自建 harness（Playwright/Selenium/VNC）调用（官方文档，as of 2026-07）。计价方面仅检索到第三方聚合站将 `computer-use-preview` 列为 input \$3 / output \$12 每百万 token（未经官方页确认，as of 2026-07，来源 economize.cloud）。

**Anthropic.** Claude 的 computer use tool 自 2024-10（Claude 3.5 Sonnet）起以 beta 形态提供，是最早对外开放的 CU 开发者接口之一。官方文档（as of 2026-07）显示当前经 `computer-use-2025-11-24` beta header 支持 Claude Sonnet 5、Opus 4.8/4.7/4.6/4.5、Sonnet 4.6，经 `computer-use-2025-01-24` 支持 Sonnet 4.5、Haiku 4.5 等；工具提供截图、鼠标、键盘与桌面自动化，可与 bash、text-editor 工具组合成完整自动化链，并同时上架 AWS Bedrock 与 Google Vertex。相较 OpenAI，Anthropic 的差异化在于把同一套能力延伸到"在你自己机器上工作"的产品形态（Claude Code / 桌面产品，见 §9.2）。

**Google DeepMind.** Google 起初以独立的 **Gemini 2.5 Computer Use** 模型（2025-10-07 preview，经 Gemini API / AI Studio / Vertex AI 提供）进入 CU 竞争，官方明确其"主打浏览器控制、未针对 OS 级控制优化"，并以 Browserbase harness 上的 Online-Mind2Web 自述领先延迟/质量（厂商自述）。2026-06-24 起，computer use 不再是独立模型而成为 **Gemini 3.5 Flash 的内置工具**，官方称扩展到 browser/mobile/desktop 环境（官方 blog，as of 2026-07）。这一路径与被关停的消费级 Project Mariner（见 §9.2）互补——Mariner 的 CU 技术亦被官方描述为"并入 Gemini API / Vertex AI"。

**Amazon 与 Microsoft.** Amazon **Nova Act** 于 2025-03 以 research preview + `nova-act` SDK 出场，2025-12-02 升级为 GA 的 AWS 托管服务，用 Playwright 驱动浏览器、用自然语言+Python 定义 workflow，官方自述在早期客户构建的浏览器 UI 自动化上达到约 90% 可靠性（厂商自述，as of 2026-07）。Microsoft 走平台路线：Copilot Studio 的 "computer-using agents" 于 2026-05-13 GA（官方 Tech Community），本身不自研 CU 基座，而是复用 OpenAI CUA 与 Claude Sonnet 4.5，配合 Azure Key Vault 凭据托管、Purview 审计与 human-in-the-loop，Windows 桌面应用自动化仍为 preview——定位是把 CU 作为 legacy 系统"无 API 也能自动化"的 RPA 替代（官方博客，as of 2026-07）。

### 9.2 Consumer Computer-Use Products

面向终端用户的 CU 产品在 2025–2026 经历了一轮明显的**形态收敛**：独立品牌（OpenAI Operator、Google Project Mariner、乃至 OpenAI 自家的 Atlas 浏览器）纷纷被关停并折叠进主力聊天产品或浏览器扩展，反映厂商判断"CU 更适合作为主产品内的一个 agent 模式，而非单独 app"。当前活跃形态有三类：主聊天产品内的 **agent mode**（ChatGPT Agent、Gemini Agent）、**浏览器扩展/侧栏**（Claude for Chrome）、以及 **agentic 浏览器**（Perplexity Comet；OpenAI Atlas 正在退场）。

| 产品 | 提供方 | 形态 | 平台 | 可用性 / tier（as of 2026-07） |
|:--|:--|:--|:--|:--|
| ChatGPT Agent | OpenAI | ChatGPT 内 agent mode（自带虚拟机+浏览器） | ChatGPT（web/desktop） | 2025-07 上线；Plus / Pro / Team / Business / Enterprise |
| ChatGPT Atlas | OpenAI | agentic 浏览器（含 agent mode） | macOS（Windows 后续） | 2025-10-21 上线 → **2026-08-09 停止运行**（并入 ChatGPT 桌面端+Chrome 扩展；TechCrunch） |
| ChatGPT Work | OpenAI | ChatGPT 内长任务 agent（GPT-5.6） | ChatGPT 桌面端 | 2026-07-09 发布，先 Pro/Enterprise/Edu 后扩至 Plus/Business（TechCrunch/The Register） |
| Claude for Chrome | Anthropic | Chrome 扩展 + 侧栏 | Chrome | research preview 2025-08-26（1000 Max 用户）→ **2025-12 扩至全部付费计划** |
| Gemini Agent | Google | Gemini app 内 agent（承接 Mariner） | Gemini app | 承接 Project Mariner 能力；Mariner 独立产品 2026-05-04 停运 |
| Project Mariner | Google | 独立 agentic 浏览器扩展（Gemini 2.0/2.5） | Chrome 扩展 | 2024-12-11 prototype → **2026-05-04 discontinued**（Wikipedia/Digital Trends） |
| Comet | Perplexity | agentic 浏览器（Comet Assistant 侧栏） | macOS/Windows/Android/iOS | 2025-07 Max 独占 → **2025-10 全球免费**；Android 2025-11、iOS 2026-03 |

#### 9.2.1 折叠进主产品：OpenAI 与 Google

**OpenAI 产品线的三次折叠。** Operator 于 2025-01-23 作为 research preview 面向美国 ChatGPT Pro（\$200/月）推出，2025-07 被 **ChatGPT Agent** 取代并于 2025-08-31 关停——CU 能力自此以 ChatGPT 内 "agent mode" 形态提供给 Plus/Pro/Team 等付费层（官方，运行在带浏览器/终端的虚拟机中，执行高风险动作前请求确认）。2025-10-21 OpenAI 又推出 agentic 浏览器 **ChatGPT Atlas**（macOS，agent mode 面向 Plus/Pro/Business 预览）；但不到一年，2026-07-09 OpenAI 宣布把 Atlas 的 agentic browsing 能力并回 ChatGPT 桌面端与一个 Chrome 扩展，**Atlas 于 2026-08-09 停止运行**，同时推出基于 GPT-5.6、跑数小时长任务产出成品文档的 **ChatGPT Work**（TechCrunch / The Register，as of 2026-07）。这条时间线本身即是 §9.2 开头"品牌收敛"论断的最强证据。

**Google：Mariner 退场、能力并入 Gemini app。** **Project Mariner** 2024-12-11 作为研究原型发布，2025-05 面向美国 Google AI Ultra 订阅者开放，是最早的消费级 agentic 浏览器之一；但作为独立产品于 **2026-05-04 停运**（Wikipedia / Digital Trends），官方称其技术"航行到了其他 Google 产品"——web 自动化任务（收邮件、订位、多步流程）现由 Gemini app 内的 **Gemini Agent** 承接，底层 CU 能力则进入 Gemini API / Vertex AI（见 §9.1）。这与 OpenAI 关停 Operator/Atlas 是同一模式。

#### 9.2.2 扩展与 agentic 浏览器：Anthropic 与 Perplexity

**Anthropic：从扩展到"在你机器上工作"。** **Claude for Chrome** 于 2025-08-26 以 research preview 形态放给 1000 名 Max 用户（其余排 waitlist），Anthropic 公开的红队数据显示无防护时浏览器攻击成功率 23.6%、加固后降至 11.2%、部分浏览器专属攻击从 35.7% 降至 0%（厂商自述），并配套高风险站点拦截、逐站授权、管理员 allow/blocklist 等机制。该扩展于 2025-12 从 Max 独占扩展到全部付费计划（Pro/Max/Team/Enterprise，as of 2026-07）。与浏览器沙箱路线并行，Anthropic 还把 CU 延伸到用户本机（Claude Code / 桌面产品由产品侧管理会话与授权升级），形成"沙箱 API vs 本机产品"两套执行契约。

**Perplexity Comet：反向扩张的异类。** 与前三家"收敛进主产品"相反，Perplexity 的 agentic 浏览器 **Comet** 走了独立扩张路线：2025-07 以 Max（\$200/月）独占上线，waitlist 达数百万，2025-10 起**全球免费**并陆续补齐 Windows/macOS/Android（2025-11-20）/iOS（2026-03-18）四端（CNBC / Wikipedia，as of 2026-07）。核心是每个新标签页侧栏常驻的 Comet Assistant（可跨 tab 导航、汇总、执行用户发起的任务）；免费层提供实时问答与页面摘要，付费层（Max）解锁更强模型与可后台异步跑多步任务的 Background Assistant / Email Assistant。需注意 Comet 截至 2026-07 尚未公开完整独立安全审计（媒体观点）。

### 9.3 Enterprise Automation and RPA

传统 RPA 厂商在 2024–2025 集体从"确定性脚本自动化"转向"agentic automation"：把 LLM/CUA 作为**推理层**接入，让 RPA bot 退居为受治理的**确定性执行层**，并新增编排控制平面协调 agent、bot 与人。这一路线的共识是——**RPA 提供可审计、可回滚、合规的动作执行，LLM agent 负责意图理解与非确定性决策**；同时 vision-based computer use 正逐步替代脆弱的 selector-based 脚本。四家主流厂商（UiPath、Automation Anywhere、Microsoft、SS&C Blue Prism）均被列为 2025 Gartner RPA Magic Quadrant Leader（报告于 2025-06-23 发布，评估 13 家厂商，2024 年市场规模 \$3.8B、同比 +18%）（as of 2026-07，来源：UiPath/Automation Anywhere newsroom、Gartner MQ 2025）。

| 厂商 | 传统 RPA 资产 | Agentic / CUA 能力 | 编排控制平面 | 模型策略 |
|:--|:--|:--|:--|:--|
| **UiPath** | Studio / Robots / Orchestrator | Autopilot（自然语言构建/执行）、IXP agentic document processing（Extraction/Validation Agent）、Healing Agent（UI 测试自愈） | **Maestro**（2025 推出，编排 agent+robot+人的端到端流程控制面） | BYOLLM；Autopilot 可选 Gemini 2.5 Flash/Pro、实验性 GPT-5 系列；Test Cloud 支持自带 LLM 订阅（2025-12） |
| **Automation Anywhere** | Automation 360 / bots | Agentic Process Automation（APA）、**Process Reasoning Engine (PRE)** 理解企业上下文并 goal-driven 编排、AI Agent Studio（low-code 建 agent） | **Mozart Orchestrator**（多 agent 协调、异常处理） | 不自托管模型；AI Agent Studio 连接 Amazon Bedrock、Google Vertex AI、Azure OpenAI、OpenAI |
| **Microsoft** | Power Automate（desktop/cloud flows） | **Computer use in Copilot Studio**：vision+reasoning 直接操作 Web/桌面应用（点击/选单/输入），无 API 也能自动化，可自适应 UI 变化 | Copilot Studio agent flows；Windows 365 托管浏览器免配置执行 | 多模型：Anthropic Claude Sonnet 4.5、OpenAI Computer-Using Agent，preview 增 Mistral Medium 3.5 |
| **SS&C Blue Prism** | Blue Prism RPA | RPA→agentic 平台（RPA 作可靠执行层 + 内嵌 AI 处理判断型工作）、vertical/domain-specific agents（如金融犯罪合规） | 内置 governance/orchestration | 支持接入 gen AI / RAG / agentic 扩展工作流 |

**融合路线的技术共性。** 各家均把"agent 自生成工具"视为 PoC 级做法，生产环境坚持**预定义、确定性、合规的 tool/micro-automation**（UiPath 明确"永不把密码交给 LLM"）；编排层（Maestro、Mozart、Copilot Studio flows）成为新的竞争焦点，承担 agent–bot–人之间的决策、依赖与异常管理。Microsoft 的 computer use 代表最"纯 CUA"的一端：用视觉+推理导航 live UI，直接瞄准 vendor portal、内部 Web app、遗留 line-of-business 系统这类**既无 API 又难以用 selector 脚本稳定自动化的长尾流程**（客户案例：Graebel 的 Global Connect 系统由 agent 直接操作 UI 完成录入与交易；厂商自述）。

**成熟度与部署节奏。** Microsoft computer use 走过 2025-04 首发预告 → 2025-09 US 环境 public preview → 2026 GA 并扩展至全部商用地区的节奏（as of 2026-07，来源：Microsoft Copilot blog / techcommunity）。整体来看，RPA 厂商的 agentic 转型仍强调**人在环、rightsizing、可度量结果**（SS&C Blue Prism 2025 AI Agent Trends Report 观察到企业正从"实验"转向"验证"），而非全自治——这与消费级 CUA 产品（§9.2）追求端到端自动化的取向形成对照。

### 9.4 Open-Source and On-Device Agents

与 §9.1–9.3 的闭源 Operator / Claude Computer Use 平行，开源与端侧构成产业格局的第二条主线，其逻辑与闭源阵营正交：可下载权重把 grounding/planning 能力商品化，model-agnostic 的编排框架把"用哪个 LLM"与"如何驱动 GUI"解耦，而端侧部署则用小模型换取隐私、延迟与离线可用性。本节按三层展开——开源基础/grounding 模型、开源 agent 框架/编排层、端侧部署可行性。需要提醒的是，本节的 star 数、许可、benchmark 分数均为时点信息，随版本迭代快速变化。

#### 9.4.1 开源基础模型与 grounding 模型

这一层是"训练一个权重可下载的模型"。主流路线高度收敛：以 Qwen2-VL / Qwen2.5-VL / Qwen3-VL 或 InternVL 为 backbone，堆大规模跨平台 GUI grounding + action 数据做 SFT/RL。截至 2026-07，开源阵营已在若干 benchmark 上追平甚至反超闭源 CUA——OpenCUA-72B 在 OSWorld-Verified 上 45.0% 为开源 SOTA 并逼近 Claude（厂商自述，来源见下）。

| 模型 | 机构 | Backbone | 规模 | 权重许可 | 定位 / 关键 claim（时点） |
|:---|:---|:---|:---|:---|:---|
| [[Papers/2501-UITARS|UI-TARS]] / UI-TARS-1.5 / [[Papers/2509-UITARS2|UI-TARS-2]] | ByteDance | Qwen2-VL | 2B/7B/72B（SFT+DPO），1.5-7B | 1.5-7B 为 Apache-2.0；1.5 的 72B/32B 仅开放 research access（邮件申请） | native end-to-end agent；1.5 引入 RL 推理 |
| [[Papers/2410-OSAtlas|OS-Atlas]]-Base | Shanghai AI Lab / SJTU / HKU / MIT | InternVL2-4B / Qwen2-VL-7B | 4B/7B | Apache-2.0 | grounding foundation；13M 跨平台 corpus + ScreenSpot-V2，已成 de facto baseline |
| [[Papers/2400-NavigatingDigitalWorldAs|UGround]]-V1 | OSU-NLP + Orby AI | Qwen2-VL | 2B/7B/72B | Apache-2.0 | ICLR'25 Oral；发布时 ScreenSpot-Pro 18.9→31.1 SOTA |
| OpenCUA | XLANG Lab (HKU) | Qwen2.5-VL | 7B/32B/72B | MIT | NeurIPS'25 Spotlight；OSWorld-Verified 开源 SOTA（32B 34.8% / 72B 45.0%）；含 AgentNet 22.6k 轨迹数据集与全栈 |
| [[Papers/2400-AguvisUnifiedPureVision|Aguvis]] | HKU / Salesforce | Qwen2-VL | 7B/72B | 开源权重（HF） | pure-vision 统一动作空间，两阶段训练 |
| [[Papers/2506-ShowuiOneVisionLanguage|ShowUI]] | NUS Show Lab | Qwen2-VL | 2B | 开源权重（HF） | 轻量级、面向小模型 grounding |
| [[Papers/2501-InfiGUIAgent- A Multimodal Generalist GUI Agent with Native Reasoning and Reflection|InfiGUIAgent]] | InfiX 等 | — | 2B | 开源权重 | native reasoning + reflection |
| GUI-Owl / Mobile-Agent-v3(.5) | Alibaba Tongyi | Qwen2.5-VL / Qwen3-VL | 2B/4B/8B/32B/235B | 开源权重（HF） | 多尺度、多平台 fundamental agent 族 |
| [[Papers/2606-XiaomiGUI0|Xiaomi-GUI-0]] | Xiaomi | Qwen3-VL-30B-A3B | 30B（A3B active） | technical report（权重发布状态未检索到明确说明） | 真实设备闭环训练的 mobile agent |

关键观察：开源阵营的护城河越来越是"数据 + infra"而非架构——OS-Atlas 的价值在其 13M 跨平台 grounding corpus 与合成工具链，OpenCUA 的价值在 AgentNetTool 采集器 + 22.6k 真实轨迹 + 可复现评测，两者都把权重之外的整条 pipeline 一起开源。许可上主力项目普遍采用 Apache-2.0 / MIT 等宽松协议，商用友好；但顶配模型常保留（UI-TARS-1.5 的 72B 仅 research access），形成"小模型全开、大模型半开"的分层策略。

#### 9.4.2 开源 agent 框架与编排层

与"训练模型"正交的是"编排层"：这类项目多为 model-agnostic，接任意 LLM/VLM，靠 prompt、工具与流程编排而非自有权重取胜，因此迭代快、社区体量大（browser-use 的 star 数已超过任一开源模型 repo 一个数量级）。

| 项目 | 机构 | 类型 | 许可 | Stars（时点） | 特点 |
|:---|:---|:---|:---|:---|:---|
| browser-use | Browser Use Inc. | 浏览器自动化库 | MIT | 106k（as of 2026-07） | 已从 Playwright 转向 CDP 直连；接任意 LLM，可本地/自托管；自述 Odyssey leaderboard 87.4%（厂商自述） |
| Skyvern | Skyvern-AI | 浏览器 workflow 自动化 | AGPL-3.0（core） | 20k+（as of 2026-07） | swarm-of-agents + 视觉，抗 layout 变化；RPA-adjacent；Docker 自托管、MCP-ready、支持 Ollama 本地模型 |
| [[Papers/2504-AgentS2|Agent-S]] / S2 / S3 | Simular AI | CUA compositional 框架 | Apache-2.0（pip `gui-agents`） | 10.9k（as of 2026-04） | Manager-Worker + Mixture-of-Grounding；S3 首次在 OSWorld 超人类（72.60%，arXiv 2510.02250） |
| OpenAdapt | MLDSAI Inc. | 桌面 process automation（demo→replay） | MIT | 未检索到明确 star 数 | 录制人类演示学习自动化；on-prem、内置 PII/PHI 脱敏；面向受监管行业 |
| OpenCUA stack（AgentNetTool / AgentNetBench） | XLANG Lab | 数据采集 + 离线评测 | MIT | 见 9.4.1 | 跨 Win/macOS/Ubuntu 演示采集 + 可复现评测 |

早期的 [[Papers/2401-WebVoyager|WebVoyager]]（multimodal web agent + benchmark）是这条线的先驱开源 baseline，为后续 browser-use / Skyvern 等生产级框架提供了任务与评测范式。整体上，编排层与模型层形成互补生态：browser-use / Skyvern / Agent-S 可挂载 UGround / UI-TARS / OpenCUA 等开源 grounder，也可接闭源 API，用户据此在"成本、隐私、能力"三角上自由取舍。

#### 9.4.3 端侧 / On-Device 部署

端侧动机清晰：隐私（截图不出设备）、低延迟、离线可用、无 per-call 成本——Apple 的 [[Papers/2500-FerretUiLiteLessons|Ferret-UI Lite]] 明确把"避免云端大模型的高延迟、弱隐私、依赖网络"列为 3B 端侧模型的立项理由。可行性证据正在积累。

**小模型 grounding 已接近可用**：Ferret-UI Lite（Apple，3B）在 ScreenSpot-V2 / ScreenSpot-Pro / OSWorld-G 上达 91.6% / 53.3% / 61.2%，grounding 上反超多个更大模型；[[Papers/2601-ZonUI3B|ZonUI-3B]]（WACV'26）在冻结的 Qwen2.5-VL-3B 上只训 LoRA、用 24.1K 跨源样本把 ScreenSpot 推到 84.9%（mobile 88.9 / desktop 84.0 / web 81.8），其"单张 RTX 4090、48 小时"按论文 §4.1 只覆盖 Stage 1 + Stage 2 两个适配阶段，backbone 预训练开销留在这个口径之外——可读出的是把一个已有基座改造成端侧 grounder 的适配成本低，不是从零得到一个 3B grounder 的总成本低；UGround / UI-TARS / ShowUI 均提供 2B 档，Qwen2.5-VL-3B 被官方定位为 edge AI 方案。

**long-horizon 仍是端侧短板**：同一 Ferret-UI Lite 在多步导航上仅 AndroidWorld 28.0% / OSWorld 19.8%，作者直言小模型 long-horizon reasoning 是固有挑战。这与"grounding 可小模型化、planning 仍需大模型"的整体判断一致。

**分级/云端接力成为务实折衷**：OpenPhone（Qwen2.5-VL-3B）默认端侧执行、仅把复杂子任务实时上抛云端，显著降低云成本；GUI-Owl-1.5 / Mobile-Agent-v3.5 提供 2B（edge）到 235B（cloud-only）的连续尺度谱系；[[Papers/2606-XiaomiGUI0|Xiaomi-GUI-0]] 则走真实设备闭环路线，把异常态恢复能力训练进 30B-A3B（激活 3B）权重。

**本地部署 infra 已成熟**：上述开源权重普遍支持 vLLM（OpenCUA 官方支持 7B/32B/72B）与 Ollama 本地服务；编排层 browser-use / Skyvern / OpenAdapt 均可本地/on-prem 运行，端侧模型 + 本地编排可构成完全离线的 CUA 栈。

小结：截至 2026-07，端侧 CUA 的现实形态是"端侧小模型负责 grounding / 单步交互 + 云端大模型补 planning / 长程"的混合架构；纯端侧、全离线的长程 agent 尚未达到实用成功率，是明确的开放问题。

### 9.5 Vertical and Professional Agents

垂直/专业 agent 是 CUA 商业化最快的一端：它们把通用 computer-use 能力收敛到单一领域的软件栈与 SOP 上，用领域数据、outcome-based 定价和企业级 governance 换取可靠性。成熟度呈明显梯度——**编码与客服**已进入规模化生产并产生可观营收，**QA/测试**正从脚本自动化转向 agentic，**金融后台与医疗**受合规约束仍以 human-in-the-loop、点解决方案为主。

| 垂直领域 | 代表产品 / 公司 | 交互形态 | 成熟度（as of 2026-07） |
|:--|:--|:--|:--|
| **编码 / SWE** | Cognition **Devin**、GitHub **Copilot coding agent**、OpenAI **Codex**、Anthropic **Claude Code**（架构见 [[Papers/2604-ClaudeCode]]） | shell + editor + browser 的沙盒工作区；异步交付 PR | 高：多家已 GA / 规模化，进入受监管企业 |
| **客服 / CX** | **Sierra**、**Decagon**、Salesforce **Agentforce 360** | 对接 CRM/工单/知识库，可执行系统内动作（非纯问答）；文本+语音 | 高：营收/客户规模化，outcome-based 计费 |
| **QA / 软件测试** | Tricentis **Tosca**（Agentic Test Automation + Vision AI）、Applitools、mabl、ContextQA | 自然语言生成用例；Vision AI 像素级操作 SAP GUI/Citrix/遗留桌面 | 中：从脚本自动化转向 agentic，头部厂商已产品化 |
| **金融后台 / 会计** | **Pilot**（"AI Accountant"）、**Coasty**、Akira AI、Vic.ai、Docyt | computer-use agent 直接操作会计/ERP UI 做发票录入、对账、PO 匹配 | 新兴：多为 vendor 早期方案，重人工复核 |
| **医疗行政** | prior-authorization agents：Latent Health、Tandem、Innovaccer **Flow**、Cohere Health | 从 EHR 抽数、填 payer 表单/提交；voice agent 导航 payer IVR 电话系统 | 新兴：受监管，AI 不得单独作医疗必要性拒付 |

#### 9.5.1 规模化端：编码与客服

**编码 agent——最成熟的专业垂直。** Cognition Devin 是自主 SWE 代表：在 Dev Box（Linux shell + 编辑器 + 浏览器 + agent）内规划/写/测/调/部署代码，数据可全程留在客户 VPC；Devin 2.0（2025-04）把入门价从 \$500/月降到 \$20/月，并称 per-ACU 完成的初级任务量较 1.x 提升 83%（厂商自述）。企业侧的标志性验证是 Goldman Sachs 于 2025-07 试点，与 12,000 名工程师组成"hybrid workforce"、宣称 ~20% 效率提升（Goldman/Cognition 自述，未独立验证，且需数周知识库配置与专人管理）；Cognition 2025-07 收购 AI-native IDE Windsurf，估值从 2025-03 的 \$4B 升至约 \$10.2B，并于 2026-05 前后洽谈以 \$25B pre-money 融资（as of 2026-07，来源：Contrary Research、SiliconANGLE）。平台侧，GitHub Copilot coding agent 于 2025-09 GA（接 issue → 自主开 draft PR，需人工 review 才触发 CI/CD），并通过 Agent HQ 把 Anthropic Claude、OpenAI Codex 作为可选 agent 纳入同一平台（2026-02 起对 Business/Pro 开放）；OpenAI 称 Codex 周活超 500 万（来源：分析媒体，非官方一手）。架构层面的一个佐证：逆向 Claude Code 源码显示仅约 1.6% 是 AI 决策逻辑、其余 98.4% 是确定性基础设施（权限门控、上下文管理、恢复机制），印证"生产级 agent 竞争壁垒已从模型转向 harness"（见 [[Papers/2604-ClaudeCode]]）。

**客服 agent——营收与规模化最快。** Sierra（Bret Taylor 与 Clay Bavor 联创）以 Agent OS + 语音 agent 驱动增长，2025-11 越过 \$100M ARR、进入第三年时 ARR >\$150M、服务超 40% 的 Fortune 50；融资从 2024 年 \$4.5B 估值一路到 2025-09 的 \$10B（\$350M 轮）与 2026-05 的 \$15.8B（\$950M E 轮）（as of 2026-07，来源：Sacra、CMSWire、Axios）。Decagon 用第三方（OpenAI/Anthropic/Cohere）+ 自研微调模型做文本与语音客服，2025-06 完成 \$131M C 轮、估值 \$1.5B，客户含 Hertz、Duolingo、Chime（Chime 报告联络中心成本降 60%，客户自述）。Salesforce Agentforce 360 于 2025-10-13 GA，基于超 12,000 次 Agentforce 实施；客户 Reddit 报告 46% 案件 deflection、解决时间降 84%（厂商/客户自述）。值得注意的反直觉信号：Salesforce Agentic Enterprise Index 显示 2025 上半年 agent 主导对话量增 22×，但**升级到人工的比例从 Q1 的 22% 升到 Q2 的 32%**——规模化伴随更多而非更少的 human handoff。三家共性是 outcome-based 定价（按 conversation/resolution 计费），把商业模式与 agent 实际成效绑定。

#### 9.5.2 新兴与受约束端：QA、金融与医疗

**QA/测试、金融、医疗——差异化的成熟度。** 测试领域，Tricentis 把 Agentic Test Automation 嵌入 Tosca（自然语言自动生成用例），其 Vision AI 以像素级图像识别操作 SAP GUI、Citrix 虚拟桌面与遗留企业应用——这是传统 Web 自动化框架够不到的场景（Tricentis 获 2025 Gartner AI-Augmented Software Testing MQ Leader，来源：Tricentis blog / 分析媒体）。金融后台与会计出现明确的 computer-use 叙事：agent 像人一样"看屏幕、动鼠标键盘"直接操作会计软件做发票录入/PO 匹配/对账，规避 API 集成与 selector 脚本脆弱性（Pilot 于 2026-02 宣称推出首个 SMB"全自主 AI Accountant"；Coasty 提供操作真实桌面/浏览器的 computer-use agent）——但此处证据多来自 vendor blog，成本/效率数字（如手工发票 \$18–\$40/张、Gartner 预测 2027 年底 40%+ agentic 项目被取消）应视为方向性而非独立核实。医疗行政以 prior authorization 为最主要的应用场景（Menlo Ventures 估该类工具支出从 2024 的 \$10M 十倍增至 2025 的 \$100M）：agent 从 EHR 抽取临床文档、填 payer 表单并提交，voice agent 自主导航 payer IVR 电话；但监管是硬约束——Texas（2025）、Arizona、Maryland 立法禁止仅凭自动化系统作出医疗必要性拒付，CMS-0057-F 自 2026-01-01 起生效，使该垂直**结构性地保留 human-in-the-loop**（来源：Innovaccer、Forbes Councils、Healthcare Huddle）。

**横向判断。** 垂直 agent 的落地深度与两个变量强相关：(1) 任务是否有可验证的成功信号（编码有测试/CI、客服有 resolution，故最快成熟）；(2) 领域是否受合规约束（医疗、金融判断型任务被立法要求保留 human oversight）。这解释了为何 2026-07 时点上编码与客服已产生规模化营收与受监管企业部署，而金融后台与医疗仍停留在点解决方案 + 重人工复核阶段。

### 9.6 Browser, VM, and Sandbox Infrastructure

Computer-Use Agent 的能力上限由模型决定，但**可用性上限由运行时基建决定**：agent 需要一个能被程序驱动、可弹性扩容、能抗反爬指纹、可被人类实时接管的浏览器或操作系统实例。围绕这一需求，2024–2026 年间形成了一个专门为 agent 供给运行时的基础设施层——把"如何维护一支浏览器/VM 舰队"从每个 agent 团队的自建负担，变成按会话计费的托管服务。供给形态大致分三档：**云端浏览器（cloud/headless browser）**、**代码/microVM 沙箱（code sandbox）**、以及**完整桌面 VM（virtual desktop）**；三者按"重量"递增，覆盖从纯网页操作到运行任意桌面软件的不同任务面。

#### 9.6.1 云端浏览器服务

**云端浏览器服务**是最活跃的一档，其价值主张是把 Playwright/Puppeteer/Selenium 的远程会话、stealth/反 bot 指纹、residential proxy、CAPTCHA 求解、认证态保持、以及供人类调试/接管的 live view 打包为一个 API。

| 服务 | 形态 / 开源 | 关键能力 | 时点信息（as of 2026-07） |
|:--|:--|:--|:--|
| **Browserbase** | 闭源托管；开源 SDK **Stagehand**（Playwright+AI）| 云端 Chrome 会话、stealth/反指纹、residential proxy、自动 CAPTCHA、认证态、live view+录制回放、MCP server | 2024 年由 Paul Klein IV 创立；2025-06 完成 \$40M B 轮（约 \$300M 估值，Notable Capital 领投，CRV/Kleiner Perkins 跟投），累计约 \$68M；厂商自述 2025 年处理 50M+ 会话、1,000+ 客户 |
| **Steel** | **开源**浏览器 API（`steel-dev/steel-browser`）+ 托管云 | RESTful 会话管理、Stealth Browser、专用 IP、auth-walled 站点访问、CAPTCHA、Session Viewer；Rust/Go/原生 SDK；单会话最长 24h | 定位"开源、透明的浏览器层"；厂商自述同区域会话冷启 <1s（其自行发布的 benchmark 对自身有利，需谨慎） |
| **Hyperbrowser** | 闭源托管 | stealth-first、云原生、高并发容器化浏览器，面向 agentic 用例打包 | 主打"路线图明确 agentic"的差异化定位 |
| **Anchor Browser** | 闭源托管 | 云端浏览器自动化、stealth、proxy fingerprinting、session management、CAPTCHA | 厂商自述 WebVoyager 89% 任务完成率；免费档 \$10/月额度 + 100 浏览器小时 |
| **Cloudflare Browser Run**（原 Browser Rendering）| 闭源，随 Cloudflare 平台 | 全球网络上的 headless Chrome、Live View、**Human in the Loop**、CDP 访问、session recording、WebMCP | 2026-04-15 更名/重构；2026-05 迁移至 Cloudflare Containers，并发 30→120、响应快 50%；属其"六层 agent 基建栈"的 browsing 层 |
| **Kernel** | 托管浏览器基建 | 面向 agent 的远程浏览器 | 独立公司，公开细节有限|

#### 9.6.2 代码沙箱与桌面 VM

**代码沙箱与桌面 VM**面向"agent 需要执行不受信代码或操作 GUI 之外的桌面软件"的场景，核心竞争点是**隔离模型**与**冷启延迟**的权衡。

| 服务 | 隔离模型 | 形态 | 时点信息（as of 2026-07） |
|:--|:--|:--|:--|
| **E2B** | **Firecracker microVM**（内核级隔离）| 开源（主仓 Apache-2.0）云沙箱；含 **E2B Desktop**（带 GUI 桌面环境，供 computer use）| 沙箱创建 <200ms；支持 Python/JS/TS/R/Java/Bash；BYOC（AWS/GCP）；2025-07 完成 \$21M A 轮（Insight Partners 领投），累计约 \$32.5M；厂商自述 88% Fortune 100 注册、2025-03 达 15M 沙箱/月（较 2024-03 增 375×）|
| **Modal** | **gVisor** 容器隔离，deny-by-default 入站 | Python 原生 serverless 云，支持 A100/H100 GPU | 厂商自述支持 100,000+ 并发沙箱 |
| **Daytona** | 默认 **Docker 容器**，可选 Kata/Sysbox 加固 | 沙箱生命周期自动化（auto-stop/archive/delete）、warm-start | 2025-02 从 dev-environment 转型为 agent 代码运行时；2026-02 完成 \$24M A 轮；**2026-06 生产代码闭源**（开源仓归档）|
| **Fly Machines** | microVM | 低层原始 primitive，供自建 | 供团队自搭沙箱 |
| **Vercel Sandbox** | Firecracker | 面向 agent 的托管代码执行 | 细节未充分核实|
| **Scrapybara** | 完整 VM / 桌面 | **Ubuntu / Windows / Mac** + 纯 browser 三档实例；Act SDK；ComputerTool/BashTool | YC F24；厂商自述 <1s 启动、可扩至数百实例；对接 OpenAI CUA API；按用量计费（Windows/Mac 为 early-access/企业档）|

从这张图景可以提炼三条 pattern。**其一，隔离模型是安全与延迟的核心 trade-off**：Firecracker（E2B、Vercel）给每个沙箱独立内核，隔离最强但冷启略高；gVisor（Modal）居中；Docker（Daytona 默认）启动最快但共享宿主内核、边界最弱——这直接决定了"能否安全运行 agent 生成的不受信代码"。**其二，能力正在同质化**：stealth 反指纹、residential proxy、CAPTCHA 求解、**认证态/会话持久化**、live view + Human-in-the-Loop 接管，已从差异化卖点变成入场券（Browserbase、Steel、Cloudflare Browser Run 均已具备），竞争转向延迟、并发规模与计量计费精度。**其三，开源与托管两条路线并存**：Browser Use（Magnus Müller / Gregor Žunič，Playwright 之上的开源 agent 库，2025-01 已 21k+ stars）与 Stagehand、Steel 提供开源运行时/SDK，让团队可自托管；而 Browserbase/Scrapybara 则以托管舰队 + 按会话计费取胜。值得注意 Daytona 在 2026-06 反向从开源转闭源（理由是"AI 辅助漏洞挖掘对公开仓库的风险"），暗示安全基建的开源合规边界仍在拉扯。

### 9.7 Credential and Permission Management

当 agent 要替用户完成"登录邮箱、下单、转账"这类任务时，它必须以某种方式持有登录态与执行权限——这既是 CUA 落地的刚需，也是其最大的安全暴露面。核心矛盾一句话概括：**agent 需要足够权限完成任务，但任何被 agent 直接持有的原始凭证都会因 prompt injection、日志泄露、跨会话残留而放大 blast radius**。2026 年的业界共识因此是"**agent 不应直接持有原始 secret**"——凭证应由外部 vault/工具层持有，agent 只在运行时申请一枚**范围受限、短时效**的 token。围绕这一原则，实践中形成了四类互补机制。

| 机制 | 做法 | 代表实现 | 出处 |
|:--|:--|:--|:--|
| **人类接管闸门（human takeover）** | 遇登录/支付时暂停，让用户在 agent 不截屏的模式下手动输入凭证，再交回控制权 | OpenAI Operator/ChatGPT agent "takeover mode"；Claude for Chrome 高风险动作确认 | 厂商文档 |
| **会话/认证态持久化** | 用户登录后保存 session cookie / auth state，跨步骤复用，避免反复登录 | Browserbase、Scrapybara、Steel 的 authenticated sessions | 厂商文档 |
| **委托式 OAuth + token vault** | vault 存储并轮换凭证，per-user/per-provider 加密隔离，运行时按需签发 scoped token，**凭证从不暴露给 LLM** | Arcade.dev（JIT consent）、Auth0 Token Vault、Nango（开源，800+ API）、HashiCorp Vault（动态 secret + user attribution）、1Password | 厂商文档/媒体 |
| **网站侧权限声明 + 动作 gating** | 网站以机器可读 manifest 声明"允许读什么/做到哪步/哪些需人工审批"；agent 侧对高风险动作强制确认或 step-up 认证 | [[Papers/2512-PermissionManifestsWebAgents|agent-permissions.json]]（`human_in_the_loop` modifier）；Auth0 step-up（5 分钟单动作 elevated token）| 论文 + 厂商文档 |

**人类接管**是当前消费级 CUA 的主力方案，也是"agent 永不见密码"的实现路径。OpenAI Operator 在遇到登录或支付时进入 takeover mode，由用户亲自输入且系统不截取该过程；对邮箱、金融等敏感站点则启用 watch mode 要求用户实时监督；在提交订单、发送邮件等重要动作前要求确认——据其 system card，确认机制把模型犯错风险降低约 90%（as of 2026-07，来源 OpenAI system card）。但 Operator 的一个关键 caveat 揭示了该方案的边界：**登录后它会保留 session cookie 并跨任务保持登录态，直到用户显式登出或清 cookie**——即"agent 不见密码"并不等于"agent 无持久访问权"，撤销访问需额外动作。Anthropic 的 Claude for Chrome 走站点级权限 + 动作确认路线：用户可随时按站点授予/撤销访问，对发布、购买、分享个人数据等高风险动作要求确认，并对金融/成人/盗版内容默认拦截；其红队数据显示无防护时注入攻击成功率 23.6%，加入 safeguard 后自主模式降至 11.2%、对特定 browser-specific 攻击降至 0%（as of 2026-07，来源 Anthropic blog）。

**委托式 OAuth + token vault** 是面向生产/企业 agent 的方向，把凭证处理从 agent 进程"下推到工具层"。其纪律是 least-privilege 与 just-in-time：不再给 agent 静态 secret，而是在每次工具调用时按角色签发 scoped、短时效 token，任务结束即失效；授权也从"一次认证"转为"每次调用做动态 scope 评估 + 上下文策略"（continuous authorization）。MCP 生态把这一模式标准化——其授权规范建立在 **OAuth 2.1 + PKCE** 之上，含 scope-based 权限、用户 consent 与动态客户端注册（DCR/CIMD）。这一转向的驱动力是量级问题：多方报告称企业中非人类身份（NHI）已以 40:1 以上倍数超过人类身份，且 GitGuardian 在公开 GitHub 的 MCP 配置文件中就发现约 24,000 个泄露 secret，使"环境变量塞凭证"成为明确的反模式（as of 2026-07，来源 Descope/Nango/Strata 等厂商与安全报告，属行业观察）。

综合看，这两个子节共同勾勒出 CUA 落地的"隐性栈"：运行时基建（§9.6）解决"agent 在哪里跑、如何抗封与被接管"，凭证/权限层（§9.7）解决"agent 以谁的身份、多大权限跑"。二者的交汇点正是**会话持久化**——它既是基建的核心卖点，又是权限治理最难收敛的残留态：一枚被托管浏览器保存的 auth cookie，在便利与"最小权限/可撤销"之间制造了持续张力。学术侧的 [[Papers/2512-PermissionManifestsWebAgents|Permission Manifests]] 与 [[Papers/2605-EnvTrustBench|EnvTrustBench]]（把 action gating 列为环境接地的独立控制层）等工作，正在尝试把这些工程惯例形式化为可评测、可执行的治理原语，但 enforcement 仍主要依赖合规激励而非强制机制。

### 9.8 Observability, Auditing, and Governance

Computer-use agent 的失败不发生在单次 API 调用，而潜藏在"观察 → 推理 → 动作"的多步因果链里：系统可以在架构层"优雅失败"（不抛异常、返回 HTTP 200）却做出错误甚至危险的动作，因此传统 APM 无法暴露 agent 的失效模式，产业界在 2023–2024 年催生出"agent observability"这一独立品类（[Confident AI, 2026-07 检索](https://www.confident-ai.com/knowledge-base/compare/best-ai-agent-observability-tools-2026)）。本节梳理三条正在成型的产业能力：trace/回放工具、遥测标准化、以及审计与合规治理。三者对 computer-use agent 尤为关键——因为它执行的是提交表单、删除数据、下单付款等不可逆的真实世界动作（[[Papers/2500-TowardsTrustworthyGuiAgents]]）。

**（1）Observability / trace 工具生态。** 主流平台已形成"开源 vs 闭源 × 框架绑定 vs 中立"的分层格局。下表信息为二手对比评测（2026 年）与厂商文档的综合，定位判断为评测方观点而非厂商自述：

| 平台 | 开源/闭源 | 定位与特点 | 与 computer-use 相关性 |
|:--|:--|:--|:--|
| LangSmith | 闭源（self-host 仅企业版） | LangChain/LangGraph 生态最深；LangGraph Studio 支持 checkpoint 状态回退与可视化调试 | 状态回退/回放对多步 GUI 轨迹调试有用 |
| Langfuse | 开源（MIT） | prompt/eval/dataset 管理强，token 级成本追踪；2026-01 被 ClickHouse 收购，代码仍维护 | token 级成本追踪贴合 agent 高消耗特性 |
| Arize Phoenix | 开源 | OTel-native，采用 OpenInference 语义约定，评测导向 | 标准化 trace，易接入 whole-stack APM |
| Datadog LLM / Agent Observability | 闭源 | 原生支持 OTel GenAI semantic conventions（v1.37+），与基础设施 APM 打通 | 生产级 session trace + 基础设施关联 |
| AgentOps / Braintrust / Helicone / Laminar | 混合 | 分别偏 agent-first 监控 / eval / gateway / 调试 | 覆盖 agent 调试与评测细分需求 |

（来源：[Latitude 2026-07 检索](https://latitude.so/blog/best-llm-observability-tools-agents-latitude-vs-langfuse-langsmith)、[Confident AI 2026-07 检索](https://www.confident-ai.com/knowledge-base/compare/best-ai-agent-observability-tools-2026)）一个反复出现的评测结论是：agent observability 与基础设施 observability 是两层，LLM trace 平台通常要与传统 APM 配套使用；且不同平台开销差异显著（某多步旅行规划工作流下 Langfuse/AgentOps 引入约 15%/12% 额外开销，而 LangSmith 近乎无可测开销——单一评测结果，非普适结论）。

**（2）遥测标准化：OpenTelemetry GenAI Semantic Conventions。** 产业正收敛到 OTel 作为 agent 遥测的统一层。OpenTelemetry 于 2024-04 成立 GenAI SIG，最初仅覆盖 LLM 客户端调用，现已扩展到 agent 编排、MCP 工具调用、内容捕获与质量评估；其 span 结构为顶层 `invoke_agent` span 下嵌 `chat`（每次 LLM 调用）与 `execute_tool`（每次工具调用）子 span，标准属性含 `gen_ai.request.model`、`gen_ai.usage.input/output_tokens`、`gen_ai.response.finish_reasons` 等（[OpenTelemetry 官方 blog, 2026-07 检索](https://opentelemetry.io/blog/2026/genai-observability/)；[GenAI semconv repo, 2026-07 检索](https://github.com/open-telemetry/semantic-conventions-genai)）。该约定由 CNCF 背书，其设计目标被明确表述为"捕获 agent 的决策图（decision graph）而非仅 I/O 边界"；Datadog、Honeycomb、New Relic 及 LangChain、CrewAI、AutoGen 等框架已原生或经 instrumentation 输出合规 span（[Datadog, 2026-07 检索](https://www.datadoghq.com/blog/llm-otel-semantic-convention/)）。这是"厂商各自为政的 trace 格式"走向可互操作审计基础设施的关键一步。

**（3）审计与治理：从"事后看日志"到"执法即审计"。** 监管压力正把 observability 从工程可选项抬升为合规硬约束。EU AI Act 的高风险义务（含 Article 12 自动事件日志，最低保留 6 个月）将于 2026-08-02 进入可执法阶段；对 computer-use agent 这类跨系统、代表用户认证并执行动作的系统，传统"谁认证了谁负责"的问责模型失效——orchestrator → sub-agent → API → 数据库的委托链使问责分散，业界提出的技术对策是不可篡改审计轨迹 + 签名日志，并强调"若治理层只是事后看日志的独立观察者，对高风险系统已属不合规"（二手厂商/咨询解读，非监管原文，[Zylos Research, 2026-07 检索](https://zylos.ai/research/2026-05-01-ai-agent-governance-compliance-2026/)；[DigitalApplied, 2026-07 检索](https://www.digitalapplied.com/blog/ai-agent-governance-policy-compliance-2026)）。AI agent 治理被定位在 EU AI Act、NIST AI RMF 1.0、ISO/IEC 42001:2023、SOC 2、GDPR 五套框架的交叉点上。

学术侧为此提供了词汇表与方法学：[[Papers/2606-AgentTracesToTrust]] 把 execution provenance（一次运行的 typed graph）与 evidence tracing（其在 evidence-support 关系上的投影）作为 process-level accountability 的基础，指出 final-answer accuracy 只观测执行终点、无法解释"哪条证据支撑哪个 claim、tool call 是否正当、failure 从何而起"，并规范化了 memory 的 temporal validity 与 provenance-aware retrieval trace（arXiv 2606.04990）。而 [[Papers/2510-HAL]] 用 LLM 驱动的日志分析（Docent）对 21,730 次 rollout 做规模化审计，实证了审计的价值：它抓出了人工难以发现的 benchmark 答案泄露、以及 web agent 用错误信用卡下单这类"部署级灾难动作"——后者与"弃答"在 accuracy 上同记 0 分却代价迥异，说明可观测性必须把 catastrophic action 检测作为一等维度（arXiv 2510.11977）。综合判断（本文推断）：computer-use agent 的审计需求比一般 LLM agent 更刚性——因为动作不可逆、且直接触达受监管数据——但目前跨组件、端到端的 provenance 评测仍不成熟（[[Papers/2606-AgentTracesToTrust]] 自陈为最大 gap）。

### 9.9 Cost, Latency, and Business Value

Computer-use agent 的经济学有一个反直觉的核心：单 token 价格持续暴跌，per-task 账单却在上涨。原因是架构性的——一次用户任务在 agent 化工作流下会触发 10–20 次模型调用（检索、推理、工具调用、验证、自纠），token 消耗是简单问答的 5–30 倍（[Cockroach Labs, 2026-07 检索](https://www.cockroachlabs.com/blog/agentic-ai-costs-at-scale/)）。本节从成本结构、延迟、以及商业价值三个角度展开，并接续 cost-accuracy Pareto 的产业含义。

**（1）成本结构：单价降、用量升。** 据 Ramp 企业支出数据，主流厂商每百万 token 均价一年内从约 \$10 降至 \$2.50，但账单仍升（[Cockroach Labs, 2026-07 检索](https://www.cockroachlabs.com/blog/agentic-ai-costs-at-scale/)）。EY 量化了编排如何抬高单次交互成本：2023 年简单线性工作流约 \$0.04/交互，2026 年含工具/推理/迭代循环的编排系统升至约 \$1.20/交互，约 30 倍（[EY, 2026-07 检索](https://www.ey.com/en_us/insights/ai/agentic-ai-token-costs)）。per-task token 用量的产业估计（二手指南，量级参考）：

| 任务类型 | 每任务 token（产业估计） |
|:--|:--|
| 简单问答 | 500–2,000 |
| 简单 tool-calling agent | 5,000–15,000 |
| 完整 agentic 工作流 | 15,000–80,000 |
| 复杂 multi-agent | 200,000–1,000,000+ |

（来源：[ValueStream AI, 2026-07 检索](https://valuestreamai.com/blog/cost-of-ai-agents-2026)、[Kunal Ganglani, 2026-07 检索](https://www.kunalganglani.com/blog/ai-agent-cost-per-task-2026)）对 computer-use / browser automation 这一子类，产业给出的两个专属优化是：用结构化输出（native markdown/JSON）替代原始 HTML 可降约 67% token，用 semantic locator 替代完整 DOM 树可省约 93% context（同上二手指南，厂商实践声明）。运行成本的最大杠杆是 model routing：某 Q1-2026 对 24 亿次企业 API 调用的分析显示，分层路由的中位混合成本 \$2.31/M token，而全量走 frontier 模型为 \$18.40/M token，差 87%（二手，[Cockroach Labs, 2026-07 检索](https://www.cockroachlabs.com/blog/agentic-ai-costs-at-scale/)）。

对 computer-use agent，成本与"完成度"深度纠缠：OSWorld 2.0 的前沿显示，Claude Opus 用极大 token 预算换取最高完成率，而 GPT 系更省 token 但更早触顶（详见 §9.10 数字），意味着"必须完成"与"必须便宜"是两条不同曲线。[[Papers/2510-HAL]] 进一步实证 scaffold 造成数量级成本差：Online Mind2Web 上 SeeAct+GPT-5 花 \$171、BrowserUse+Claude Sonnet 4 花 \$1,577（9× 差距）而 accuracy 只差 2 个百分点；且该 benchmark 单次评测平均 >\$450（arXiv 2510.11977）。学术侧对"成本随什么量增长"的形式化目前只有 framing 级证据：[[Papers/2604-AgenticCompilation]] 把重复执行固定 workflow 的推理支出写成 Cost = M × Σ[S_i × C_t]（M 为执行次数），主张经一次 LLM 编译成确定性 blueprint 后成本对 M 摊销为 O(1)——实际应为 O(R)，R 是 UI 变更触发的重编译频率，而全文未测量 R；其可用之处是判据本身：LLM 是否在运行时决定 control flow，比"有没有缓存或 memory"更能区分成本类别（workflow memory 压的是每次的步数 N，不改变对 M 的线性）。该文为单作者 industry position paper，baseline 成本系估算而非实测且无代码（库内笔记 verification_status: unverified），其宣称的削减倍数不作经验数据引用；同方向带 baseline 实证的工作见 [[Papers/2504-SkillWeaver]]。

**（2）延迟：被忽视却是生产落地的首要障碍。** OSWorld-Human（首个 computer-use agent 时间性能研究）给出最直接的证据：即便最好的 agent 也比人类最优轨迹多花 2.7–4.3× 步数；planning/reflection/judging 的大模型调用占了整体延迟的大头；且随任务变长，后续每一步可比开头慢 3×，导致端到端延迟高达数十分钟，而人类完成同任务只需几分钟——作者据此断言"效率而非准确率才是 computer-use agent 生产落地的首要障碍"（[OSWorld-Human, arXiv 2506.16042, 2026-07 检索](https://arxiv.org/abs/2506.16042)）。值得注意的是，[[Papers/2510-HAL]] 因大规模并行 + API 限速导致 latency 方差过大而未纳入评测，说明产业级 latency 基准仍是空白（arXiv 2510.11977）。

**（3）定价模型与 cost-accuracy Pareto 的产业含义。** 消费级 computer-use 产品的计价仍在演化：OpenAI Operator（2025-01-23 发布、2025-08-31 关停）从未按任务计费，而是打包进 ChatGPT Pro 订阅；其继任者 ChatGPT agent 对消费者按订阅 + 月度用量上限（如 Plus 约 400 次 agent run），对企业/Workspace 则于 2025-07 转向 token/credit 计价（[OpenAI Operator 维基, 2026-07 检索](https://en.wikipedia.org/wiki/OpenAI_Operator)；[OpenAI 官方介绍, 2026-07 检索](https://openai.com/index/introducing-operator/)；[ChatGPT Rate Card, 2026-07 检索](https://help.openai.com/en/articles/11481834-chatgpt-rate-card-business-enterpriseedu)）。这印证了 [[Papers/2407-AgentsThatMatter]] 与 [[Papers/2510-HAL]] 的方法学警告在产业上的现实意义：(a) accuracy 可被 retry 等"科学上无意义"的手段刷高，HumanEval 上 LATS 成本比简单 warming 策略高 50× 而 accuracy 无实质差异（arXiv 2407.01502）；(b) 最贵模型极少落在 accuracy-cost Pareto 前沿（9 个 benchmark 仅 1 个），提高 reasoning effort 在 36 个组合中 21 个"持平或更低"，且 per-token 成本作为 proxy 高度误导（token 前沿 ≠ 美元前沿；o3 发布后 3 个月价格跌 80%）——对采购方意味着"按当前价规划长期策略不可靠"（arXiv 2510.11977）。产业含义（本文推断）：computer-use agent 的选型不应看 leaderboard 峰值 accuracy，而应报"cost–accuracy Pareto + scaffold 匹配 + per-task 延迟"三联指标。

**（4）商业价值与 ROI。** 需坦诚区分：目前最响亮的企业 agent ROI 案例多为对话式/客服 agent 而非 computer-use agent，直接可比的 computer-use production ROI 数据仍稀缺。作为邻近证据：McKinsey State of AI 2025 显示 AI 采用率约 78%，但仅 23% 在至少一个职能中 scaling AI agents，仅 6% 属"AI 高绩效者"（EBIT 影响 ≥5%），39% 报告企业级 EBIT 影响——价值高度依赖工作流重构而非简单替换人力（[McKinsey, 2026-07 检索](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai)）。Klarna 常被引为标杆：其 OpenAI 驱动的客服助手上线首月处理 2/3 客服对话，官方称相当于 700 名全职坐席、预计 2024 年增利 \$40M、平均对话时长从 11 分钟降到 2 分钟（[Klarna 官方新闻, 2026-07 检索](https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month/)；均为厂商自述、未经独立审计）——但 2025-05 CEO Siemiatkowski 向 Bloomberg 承认"砍人过深、质量下降"，重新招募人工坐席（二手报道），这一反转本身是"AI-first scoping"教训的重要 datapoint。综合判断：ROI 真实存在但强烈依赖 scoping 与工作流重设计，"按 chatbot 时代 token 假设算出的 ROI 会系统性低估真实成本"（[Cockroach Labs, 2026-07 检索](https://www.cockroachlabs.com/blog/agentic-ai-costs-at-scale/)）。

### 9.10 Industry Maturity and Deployment Gaps

综合各方证据，computer-use / agentic AI 目前处于"高期望、低落地"的阶段：投资与试点激增，但规模化生产部署稀少，且失败主因是治理/成本/价值而非单纯模型能力。本节给出成熟度快照，再逐一拆解阻碍生产落地的 gap。

**（1）成熟度快照。** Gartner 预测超过 40% 的 agentic AI 项目将在 2027 年底前被取消，主因是成本攀升、商业价值不清、或风险控制不足；并指出大量供应商在做"agent washing"（把 assistant/RPA/chatbot 重新贴牌），估计数千家自称 agentic 的供应商中只有约 130 家名副其实（[Gartner 新闻稿, 2025-06-25, 2026-07 检索](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)）。Gartner 分析师 Anushree Verma 明言"多数 agentic AI 提案缺乏显著价值或 ROI，因当前模型不具备自主达成复杂业务目标的成熟度与 agency"（同上）；2025-01 一项 3,412 人的 Gartner 网研会调查中，仅 19% 称已做重大投资、42% 保守投资、31% 观望（同上）。Gartner 2026 Hype Cycle 将 agentic AI 置于"Peak of Inflated Expectations"，并称迄今仅约 17% 组织真正部署过 AI agent、逾 60% 预计两年内部署（二手转引，[DigitalApplied, 2026-07 检索](https://www.digitalapplied.com/blog/ai-agent-governance-policy-compliance-2026)）。独立佐证来自 MIT NANDA "The GenAI Divide: State of AI in Business 2025"：基于 52 场高管访谈 + 153 份调查 + 300 个公开部署的分析，95% 的 GenAI 试点未带来可测的 P&L 影响，核心症结不是模型质量而是企业集成的"learning gap"（该 95% 数字有方法学争议，需谨慎；[Legal.io 转载, 2026-07 检索](https://www.legal.io/blog/5719519/MIT-Report-Finds-95-of-AI-Pilots-Fail-to-Deliver-ROI-Exposing-GenAI-Divide)）。

**（2）部署 gap 逐项拆解。** 下表汇总当前主要 gap 与证据（严重度为本文综合判断）：

| Gap 维度 | 证据 | 严重度 |
|:--|:--|:--|
| 长程可靠性 | OSWorld 2.0：任务中位需人类约 1.6 小时；agent 完成率随任务变长急剧下降，>163 分钟任务归零；"current agents are still far from professional-level computer use"，最佳的 Claude Opus 4.8（max thinking）仅完成 20.6%、GPT-5.5 约 14%（[OSWorld 2.0, 2026-07 检索](https://osworld-v2.xlang.ai/)） | 高 |
| Benchmark 高估生产就绪度 | OSWorld-Verified 上短、窄、1–2 应用的自足任务可达 80%+，"高准确率因此高估了真实进展"；失败模式为丢失约束、错过中途信息、猜而不问、跳过验证（[OSWorld 2.0, 2026-07 检索](https://osworld-v2.xlang.ai/)） | 高 |
| 效率/延迟 | 端到端数十分钟 vs 人类几分钟；步数 2.7–4.3×；后续步骤慢 3×（[OSWorld-Human, 2026-07 检索](https://arxiv.org/abs/2506.16042)） | 高 |
| 成本可预测性 | scaffold 造成 9× 成本差、per-token≠per-dollar、价格 3 月跌 80%（[[Papers/2510-HAL]], arXiv 2510.11977） | 中-高 |
| 安全/不可逆动作 | 审计发现 web agent 用错误信用卡下单等 catastrophic action；defense 研究显著落后于 attack（[[Papers/2510-HAL]]；[[Papers/2508-OSAgentsSurvey]]） | 高 |
| 动作可逆性建模 | 真实 web 存在不可逆 destructive action，主流 tree-search agent 却假设动作可逆；可逆性需靠启发式猜（预标记仅约 37% 被确认）（[[Papers/2512-WebOperator]], arXiv 2512.12692） | 中-高 |
| 治理/审计合规 | EU AI Act 高风险日志义务 2026-08-02 可执法；委托链使问责分散，多数部署既无 hard/soft gate 记录也无签名审计（二手，[Zylos, 2026-07 检索](https://zylos.ai/research/2026-05-01-ai-agent-governance-compliance-2026/)） | 中-高 |
| 商业价值/ROI | 40% 项目预计 2027 前取消；95% 试点无 P&L 影响；仅 6% 企业为 AI 高绩效者（[Gartner, 2026-07 检索](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)；[McKinsey, 2026-07 检索](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai)） | 中-高 |

**（3）能力弧线与厂商姿态。** computer-use 能力的进步是真实且快速的：Anthropic 于 2024-10-22 首发通用 computer use（public beta），自陈"仍属实验性——时而笨拙、易出错"，Claude 3.5 Sonnet 在 OSWorld screenshot-only 仅 14.9%、放宽步数 22.0%（[Anthropic, 2024-10-22, 2026-07 检索](https://www.anthropic.com/news/3-5-models-and-computer-use)）；到 2025 年底，Claude Sonnet 4.5 报 61.4%、Claude Opus 4.5 系统卡报约 66% OSWorld（[Anthropic Sonnet 4.6, 2026-07 检索](https://www.anthropic.com/news/claude-sonnet-4-6)；[Claude Opus 4.5 System Card, 2026-07 检索](https://www.anthropic.com/claude-opus-4-5-system-card)）。但产品生命周期短暂本身就是不成熟信号：OpenAI Operator 从发布到关停仅约 7 个月（2025-01→2025-08，并入 ChatGPT agent），说明形态与商业模式仍在剧烈迭代（[OpenAI Operator 维基, 2026-07 检索](https://en.wikipedia.org/wiki/OpenAI_Operator)）。

**（4）成熟化路径（产业共识）。** 跨来源反复出现的判断是：瓶颈主要在管理与工作流而非模型能力。Gartner 建议只在有清晰 ROI 处推进 agentic AI、并主张"从头重构工作流"而非嵌入遗留系统（[Gartner, 2026-07 检索](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)）；MIT 报告称成功的 5% "为摩擦而设计"——深度嵌入高价值工作流、配备 memory 与学习闭环，且内外部专家混编团队成功率 67% 远高于纯 IT 自建的 22%（[Legal.io 转载, 2026-07 检索](https://www.legal.io/blog/5719519/MIT-Report-Finds-95-of-AI-Pilots-Fail-to-Deliver-ROI-Exposing-GenAI-Divide)）；McKinsey 亦发现高绩效者更可能"从根本重设工作流"（[McKinsey, 2026-07 检索](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai)）。本文综合判断：computer-use agent 距离"professional-level、长程、跨应用"的生产可靠性仍有实质差距，短期最可落地的形态是"窄范围、高价值、人在环、带审计与成本护栏"的工作流，而非通用自主 agent。

## 10. Open Challenges and Research Roadmap

CUA 的开放议程已经从提升单项能力，收敛为如何在动态环境中建立可验证、可恢复且可部署的状态转移闭环。数据与验证决定学习信号及比较结论是否可信，长程状态与鲁棒恢复决定局部能力能否跨步骤成立，混合交互与持续适应扩展系统的任务边界。安全监督、资源效率和部署评测则把能力收益置于权限、副作用、成本与人类注意力的共同约束下。这四组问题并非独立清单：它们共享 provenance、versioned environment、等预算对照与 consequence verification 等接口，其收益是否可审计最终都落在统一评估契约（10.10）之上。当前收敛的判断是，决定性进展应以 frozen-policy 的真实状态转移为单位，在跨平台复现中同时核验收益、风险与成本。

十项挑战可归入四个 agenda 族。§10.11 以 2026 年 9–10 月的工作逐项复核这十条判断，并列出可直接开工的实验方向。

![[cua-survey-sec10-roadmap.png]]

*开放研究议程：四大集群十个方向。*

### 10.1 Scalable and Verifiable Data

CUA 数据扩展已从增加 trajectory 数量，推进到联合生成 task、initial state、transition 与 validator，并根据当前 policy 的能力边界动态采样。[[Papers/2607-SCALECUA]] 展示了 task supply、frontier sampling 与 context efficiency 的联合路线；[[Papers/2607-TeachStop]] 则在其受控设置中发现，data draw 与 run nondeterminism 足以主导单次训练结论。可执行 validator 不自动保证任务有效，更多 trajectory 也不自动等于更多可靠监督。

下文将 **Observed Tension** 用于已有证据揭示的结构性冲突，将 **Validated Gap** 用于当前调研范围内被 benchmark 或系统边界明确暴露、但尚未闭合的能力缺口；后者不表示"无人研究"。

**[Observed Tension] Policy-relative task/reward 共演化与统计标准。** Task、milestone、skill 与 validator 会随 policy 提升而失去区分度；静态任务池因此会逐渐被已掌握任务与当前不可学任务占据。可扩展数据管线需要同时报告 task feasibility、validator validity、transition validity、recovery coverage、benchmark overlap 与 cross-domain transfer，而不能只报告任务数或轨迹数。高价值数据的单位应从完整 trajectory 进一步收缩为带来源、前置状态、后置状态和独立验证结果的 causal transition。

供给侧的度量正在从数量转向有效性。Trace2World（[arXiv 2610.30792](https://arxiv.org/abs/2610.30792)）从 1,570 条真实 app 交互 trace 重建 50 个可执行环境，以独立的 source-trace 回放做六项检查（reachability、surface、state、effect、terminal outcome、data）决定接受：十个 app 上同一批 200 条源工作流的全六项通过率为 91.1%，GUI-GENESIS 式、PhoneWorld 式与 CUA-Gym 式重建分别为 59.8%、22.4% 与 19.9%；Direct Agent、CUA-Gym 式与 PhoneWorld 式能到达 50.4%–57.0% 的端点却只有 16.7%–22.4% 的工作流通过全部检查，GUI-GENESIS 式到达 94.8% 而只有 59.8% 通过；以自验证代替独立回放为 79.1%，盲评审与人工重标一致率 90.2%，模拟器增益在 100 个真机配对任务上保留 87.5%（源回放验证的变体 94.0%，自验证 54.7%）。WildAWM（[arXiv 2610.26828](https://arxiv.org/abs/2610.26828)）只用开源模型合成 341 个要求 GUI、MCP 与 CLI 三接口联用的长程任务（平均每任务 3.1 次接口切换，GPT-6-Astra 只解出 60%），接受率 53%，程序化 verifier 与多个 agent-judge 多数票的一致率 95%（κ 0.90）；Qwen3.6-35B-A3B 只在合成世界里训练后 OSWorld-Verified 从 33.16 升到 49.22、八个 benchmark 平均 +10.58，门控消融（Qwen3.5-4B、仅 SFT）里 judge consistency 门贡献最大，去掉后四个 benchmark 平均 31.86→22.56。两项工作都把 environment validity 或 verifier agreement 当作管线输出报告，这在此前的供给侧工作中少见；但 WildAWM 的一致率以 LLM judge 多数票而非人工为参照，Trace2World 的 AndroidWorld 绝对水平（63.2）远低于同期 9B agent（80.2），二者都没有在训练结果上做跨合成路线的等预算对照（Trace2World 的重建保真度对照是等条件的），也没有报告固定任务池的 validity 随 policy 提升的漂移，Trace2World 只报告了新批次的 learner / solver 通过率（41%→29%、71%→66%）。OS-Helix（[arXiv 2610.22234](https://arxiv.org/abs/2610.22234)）合成的约 9K 条指令（规则与 VLM 评估器混用）同样未测 verifier 质量。上文的 Observed Tension 因此维持：有效性率开始被报告，policy-relative 的区分度衰减仍无人测量。

**最小决定性实验。** 在同一组 versioned tasks 上固定训练预算，使用至少三次独立 data draw，并在每个 draw 内运行多 seed；以 paired held-out trajectories 报告 end-to-end success、validator error、environment failure、task validity 与 wrong-sign probability。Frontier sampling、uniform sampling 与固定 curriculum 必须共享任务生成器、actor、verifier 和调用预算。

### 10.2 Long-Horizon Planning and State Tracking

Long-horizon 研究正从延长动作序列，转向显式建模状态依赖、动态约束、跨应用信息和中途失败。[[Papers/2607-SEE]] 说明 verified local transition 可以被组合为更长训练路径，但其证据支持的是 step-level generalization，而不是完整 live workflow；[[Papers/2607-EvoGUI]] 将 temporal ordering、inverse action 与 successor discrimination 拆成局部诊断；[[Papers/2606-OSWorld2]] 则把动态状态、隐式约束和 partial checkpoint 放进长流程评测。

**[Validated Gap] Compositional 与 causal long horizon 的统一基准。** Graph path 或 simulator rollout 只需保证局部 edge 可达；真实长程任务还要求维护跨步骤状态、处理被后续观察覆盖的约束、识别不可逆副作用，并从异常分支恢复。当前证据支持二者存在实质差异，但尚不足以证明更长的合成路径会稳定转化为真实端到端成功。

规划状态不应只是扁平 action history。它至少需要区分当前目标、已完成且可验证的 milestone、仍然有效的证据、被 supersede 的约束、未决副作用与可恢复 checkpoint；否则更长 context 只会延后错误暴露。黑盒全栈重建基准 [[Papers/2612-WebsiteBench]] 量化了这一缺口在长程实现中的代价：工作流深度（2–7.5 步）与得分强负相关（非零站点 Spearman $\rho=-0.81, p=0.016$），且即便在探索阶段走过有状态流程，89.7%（6,028/6,723）的对应测试在最终提交中仍然失败，说明瓶颈不仅是探索到达状态，更是将跨页隐含状态契约持久化为一致的代码与行为逻辑。

World model 的规划价值需要以直接评估器为对照。Beyond Next-Screen Prediction（[arXiv 2610.24372](https://arxiv.org/abs/2610.24372)）在 3,000 个 AndroidControl 步骤上测得：用 Code2World 预测后继画面再交给 Claude Sonnet 4.6 / Opus 4.8 评估，相对 policy Top-1 的参考动作匹配率只提高 1.7 / 2.5 点，由 proposer 自评则下降 1.4 点；把预测画面改写成 accessibility tree 文本后增益从 +2.5 缩到 +1.2。在同一候选集上训练一个不看预测、只看目标与当前界面的直接评估器 DAR，AUROC 比 policy confidence 高 0.17–0.18，再把预测画面加进输入，AUROC 的变化落在 ±0.004 以内。AndroidWorld 116 任务三 seed 上 DAR 比 Top-1 高 16.4 / 11.5 / 5.8 点、比 lookahead 高 4.3–11.5 点，且随 Top-1 从 18.1% 升到 40.8% 增益递减；MiniWob 上 Qwen3-VL-8B 的 lookahead 反过来高于 DAR（38.9 对 32.0）。Right Screen, Wrong Transition（[arXiv 2610.11942](https://arxiv.org/abs/2610.11942)）从另一侧说明 world model 的用处可能在校验而非规划：261M 参数的 latent 模型以预测嵌入与观测嵌入的残差判定一次转移是否一致，在 966 条转移上 AUC 0.987、单次 17.1 ms，与 Gemini 3.7 Flash 的配对差异不显著（p=0.07），比 Qwen3-VL-8B 省 27× FLOPs 与 64× 延迟。前者的预测为单步、McNemar 检验未做多重比较校正；后者未报告主模型的 seed 数，也不涉及任务成功。对 10.2 的含义是：任何以预测后继状态为卖点的规划方法都应报告与同监督直接评估器的差值，否则无法区分收益来自预测还是来自多出的评估调用。

**最小决定性实验。** 对同一批 versioned workflows 构造 graph-composed、simulator/mirror 与真实执行三种版本，并加入可复现的 counterfactual branches。固定 policy、step budget 与 verifier，分别报告局部 transition accuracy、checkpoint completion、最终 success、environment failure、恢复率和跨 app/domain transfer；用真实小样本 audit 校准 simulator 与 mirror。

### 10.3 Robust Grounding and Dynamic Environments

Robust grounding 的核心正在从"识别哪个控件"扩展为"判断当前行动究竟由哪份证据支撑"。Pixels、DOM/AXTree、memory 与 prior 可能同时存在且彼此冲突；如果系统不记录来源、新鲜度与失效关系，hybrid observation 反而会放大 stale evidence。

[[Papers/2605-EnvTrustBench]] 在刻意注入误导 claim 的 coding/CLI 对抗压测中得到 83.3% aggregate Environmental Misgrounding Rate，并发现所测 scaffold 虽有 execution-authority gate，却没有针对 runtime feedback、evidence verification 或 provenance 的 enforceable gate。该数字不能外推为真实 GUI 部署发生率，但它验证了证据接地缺陷可以被系统化测量。[[Papers/2606-AgentTracesToTrust]] 将 execution provenance 表示为 typed graph，并要求 memory item 记录创建或更新时间、支撑证据、证据是否仍有效及是否被后续观察 supersede；这是规范性框架，尚未证明记录这些字段会自动提高 GUI success。[[Papers/2606-AlwaysOnAgents]] 转述的第三方案例进一步表明，保留 stale conclusion 却丢失 source 的记忆可能比空记忆更难纠正，source-first write policy 是一个候选修复方向。

**[Validated Gap] Provenance-aware belief fusion。** GUI 侧已出现冻结模型的旧截图干扰干预（见 §6.7.3），但仍缺同时把 provenance、freshness 与 uncertainty gate 落到 pixel–structure–memory 三通道冲突的因果实验。研究目标不应只是增加一次 consistency prompt，而应使 evidence admission、selective invalidation 与 action gating 成为可学习、可校准且可审计的 runtime contract。

静态 grounding 的 headline 差距已经小于评分规则与随机性的影响。Right Click, Wrong Box（[[Papers/2610-RightClickWrongBox]]）在两个真实 web 应用上逐条执行点击并比对界面结果：Gitea 上 4,970 个目标里 17.7% 的框内/框外判定与真实结果不一致，Oscar 上为 31.2%；改用结果等价评分后 UI-Venus 在 Gitea 上升 2.0 点 [0.6, 3.3]、GTA1 在 Oscar 上升 2.4 点。对 ScreenSpot-v2 的盲审计显示 6.4% [4.3, 9.5] 的样本存在框外等价目标（web 子集 14.4%），修正后 UI-Venus 96.31→96.86、GTA1 93.40→95.16、Qwen3-VL-8B 93.08→94.16，前两者差距从 2.9 缩到 1.7；同一配方换三个 seed 重训，ScreenSpot-v2 准确率在框奖励下最多变 1.3 点、结果奖励下最多变 2.6 点。该文复核 29 篇论文的 58 组比较，中位绝对差距 1.15 点，21 组落在单 seed 噪声之内，且无一报告 run-to-run 方差。把结果等价直接作为 3B 模型的 GRPO 奖励没有带来稳定差异（Gitea −0.18、ScreenSpot-v2 −0.08）。同期的 ScreenHaystack（[arXiv 2609.32036](https://arxiv.org/abs/2609.32036)）与 IGG（[arXiv 2610.32536](https://arxiv.org/abs/2610.32536)）分别把高分辨率背景上的系统性空间盲区与目标须先交互才可见的情形做成诊断面（后者 601 任务、7 类可见性约束），均为摘要层面证据。这些结果收紧的是 §8.1 的比较纪律；旧画面干扰的受控证据并不覆盖上述多通道 belief fusion 缺口。

[[Papers/2612-ClickingThePast]] 的本地真实网页实验把单步与终态分开：48 个 settled actions 上 8B 0→48；另有 32 个五步 Gitea 自治任务，Full decoupling 曾关闭目标 28 次，却在 12 次后续操作中重新打开，最终只剩 15/32 目标状态正确（Name-only 27/32）。SQLite 判定的是结束后的持久状态。这限定了两阶段定位的收益：无需历史坐标不等于无需动态完成判断。这里的历史干扰与动作刚执行但应用尚未完成更新也是两种不同问题。

**最小决定性实验。** 固定 policy、prompt、任务和总调用预算，对照 screenshot-only、hybrid observation、provenance-tagged observation 与 freshness-gated observation。注入可控的 pixel/AXTree 冲突、界面更新和 stale memory，报告真实 task success、misground rate、错误传播长度、abstention、恢复率与副作用。

### 10.4 Verification-Centric Computer Use

Verifier 已从终局截图判断，分化为 programmatic state checker、visual/rubric judge 与 interactive verifier。三类方案的困难不在同一位置：programmatic checker 可靠但覆盖窄，visual judge 可扩展却受 partial observability 与 hallucination 影响，interactive verifier 能主动取证但成本更高、绑定在线实例，并可能被 actor 操纵。[[Papers/2504-AgentRewardBench]]、[[Papers/2510-CUARewardBench]]、[[Papers/2602-VAGEN]] 与 [[Papers/2605-OpenComputer]] 分别覆盖这些边界。

**[Observed Tension] Hybrid verifier 的可测边界。** 提高 evidence access 往往会提高覆盖率，也会增加调用成本、权限范围与污染环境的风险；通过 abstention 换取 precision，则可能系统性丢弃困难但有价值的训练样本。因此不存在脱离 evidence setting 的"最佳 verifier"。

Verification-centric CUA 应把 verifier 当作与 actor、environment 同级的系统组件。每个 verdict 都应携带 evidence provenance、coverage、uncertainty、abstention reason 与环境版本；step-level reward 还需说明它评估的是 action plausibility、实际 state change，还是最终目标的因果贡献。

2026 年 10 月的四项工作把这一张力的几个分量分别量化。

判断策略比判断者规模更重要。VeriCUA（[[Papers/2610-VeriCUA]]）让可训练的 Judge 在证据不足时调用一个冻结的 Probe 去在线环境里检查未决条件（最多两轮），以可执行 evaluator 为真值：从 4B 到 GPT-5.4 的 prompted judge 在 OSWorld / MobileWorld / WebArena-Verified 上的宏平均一致率全部停在 68%–70%，只在 OSWorld 上训练的 4B Judge 达到 74.08%（OSWorld 82.00%），比 few-shot GPT-5.4 高 5.36 点且少用 47.6%–59.8% 的 Probe token；OSWorld 上一致率随 Probe 轮数从 74.09%（K=0）升到 82.00%（K=2），把 Probe 从 35B-A3B 换成 9B 或 4B 几乎不变（82.00 / 82.73 / 82.07，置信区间重叠）。用它做 Actor RL 的奖励，Pass@4 从 43.93% 升到 47.14%，held-out MultiApp 从 17.57% 升到 22.97%，训练中 false-negative 率 10.0%→4.6%。边界：真值只有可执行 checker，轨迹预先过滤到六次重执行结果稳定的子集，Actor RL 单次运行，无人工一致率。

Judge 对 actor 自述的独立性是可测的因果变量。Who Verifies the Agent's Success Claim（[arXiv 2610.29609](https://arxiv.org/abs/2610.29609)）在 465 条 Android 轨迹（含 180 条危险误报）上做受控的 aware/blind 干预：同一 judge、同一任务、同一轨迹，只差是否读到 agent 的成功自述。隐去自述使 Qwen3.5-35B-A3B 在纯轨迹输入下的危险误报召回提高 43.4 个百分点（经 claim 门控后 F1 0.37→0.62）、DeepSeek 提高 13.3 点（0.59→0.64）。结构化审计器 F1 0.75 / 0.78，人工为 0.90 / 0.95；只看终态回放 F1 降到 0.71 / 0.72。该文是离线文本序列化轨迹、无截图、不重执行、两个 judge。

Judge 的 harness 能把结果移动到与换模型同一量级。AgentHorizon（[arXiv 2610.11050](https://arxiv.org/abs/2610.11050)）用 1,373 个指令–轨迹对（来自 166 小时人工录制的桌面轨迹，112 个应用，中位 121 步）测 agentic judge：在 528 项的前沿子集上，最佳的 GPT-5.5 + Codex 平衡准确率 80.9%，同一模型直接提示只有 68.6%；Qwen 3.6 27B 相反，直接判断 77.6% 高于 Codex / OpenCode 下的 71.6% / 70.4%，换到 OpenHands 则比 Codex 低 20.4 点、只有 51.2%。副作用类错误的召回在十个 judge 配置上只有 0.0%–24.1%（两个 Gemma 4 为 0.0），去掉全部截图仍有 57.7%。无人工一致率、无重复运行。

转移层面的廉价校验可以不依赖任何 LLM judge。Right Screen, Wrong Transition 的 261M latent world model（见 10.2）以 17.1 ms 判定 (s_t, a_t, s_t+1) 是否一致，但它校验的是转移合理性与劫持而非任务成功；区分有害与无害失配要靠额外的残差头（0.953 对 0.513）。

综合起来，VeriCUA 给出了等 Probe、变轮数条件下"取证多于规模"的系统内证据，与 §8.14 的 InteractiveRewardAgent 消融方向一致，但 passive 基线没有同等的取证预算，等证据预算的跨家族对照仍未闭合；后两项把自述可见性与 judge harness 这两个此前未被当作变量的因素变成 verifier 报告里必须控制的项。

**最小决定性实验。** 固定 trajectory、actor 与 evidence budget，交叉比较 programmatic、visual/rubric 与 interactive verifier，统一报告 precision、recall、coverage、cost、abstention、抗操纵能力和环境污染率；输入侧对照 actor 自述保留与隐去两种条件并固定 judge harness，报告项加入 side-effect recall 与人工一致率。只有等证据、等预算对照才能判断主动取证是否突破 verifier trade-off。

### 10.5 Error Detection and Recovery

错误恢复研究已从检测重复动作或 false completion，推进到可控 error injection、checkpoint、rollback 与局部修复。[[Papers/2605-GUIRobustEval]] 将 error depth 作为恢复难度变量；[[Papers/2604-Crab]] 则证明 agent-facing rollback 可以在 shell、filesystem 与 process 状态上实现，但没有覆盖 browser backend、账号、远程服务和 GUI application state。

**[Validated Gap] 全栈 fork 与 non-idempotent recovery。** Browser、Mobile 与 Desktop 的前端、后端、账号、文件、clipboard、back stack 和网络状态尚未形成统一 checkpoint。支付、发送、提交和删除等动作还可能部分成功；单纯 replay 或 URL backtracking 会重复副作用，需要 transaction-aware rollback、compensating action 与恢复后的 consequence verification。

恢复策略必须显式保留 `Continue / accept`：并非所有异常都应回滚，某些界面漂移可以安全接受，某些动作则已经越过不可逆边界。系统应预测每种 recovery macro 的成功概率、可行性、成本和副作用，而不是只分类一个固定"正确恢复动作"。

四项 recovery 工作用互不相同的错误来源刻画了同一组现象。CUA-Recovery（[arXiv 2610.27645](https://arxiv.org/abs/2610.27645)）在 MyPCBench 桌面设置里收集 policy 自己犯下的错误（2,250 个错误状态、100 个任务、接管深度 0–25）并让 agent 不带提示地从错误处继续：GPT 5.5 的 Pass@3 随接管深度在 18.9%–25.5% 之间，同任务干净起点为 85.0%；Claude Opus 4.8 为 0.0%–7.7%（干净 68.9%）。察觉不等于修复：察觉到错误的运行通过率 15.6%，未察觉 12.2%；60.0% 的错误只在最后一步才出现证据，中位延迟 17 步。用 8,577 条恢复轨迹微调 Qwen3.5-35B-A3B 后错误察觉率 19.9%→35.2%（只用成功轨迹为 23.6%），干净任务 Pass@3 也从 9.2% 升到 24.5%。Lost in Recovery（[[Papers/2610-ReTrace]]）用同 backbone 的扰动 agent 在 OSWorld 与 WAA 里注入 1–2 步错误（另有 5 步的长程设置），再以剩余动作回放加 SSIM≥0.99 判定状态是否被还原：EvoCUA-32B 的隐式恢复率不到 1%，Claude Sonnet 4.6 随允许步数从 2 到 10 由 26.98% 降到 6.37%；显式恢复平均比隐式高 17.86 点；推理时加一个同 backbone 的显式恢复 agent 使 Qwen3.5-9B 的 OSWorld 从 39.38±1.17 升到 44.26±1.90（三次运行），同样的做法在 UI-TARS-1.5-7B（17.25→15.74）与 EvoCUA-32B（54.88→51.55）上反而拖低成绩，降幅在两次运行的一个标准差之内；该文不训练模型，恢复感知的后训练被列为未来工作。它的状态还原判定本身的校验比 headline 弱：人评只取 ReTrace 与替代判定器意见分歧的样本（每个变体 50 例、12 名标注者，κ=0.45），对 GPT-5.4 evaluator 的胜率为 54.0%；在回放判定与截图判定互相矛盾的样本上，单用剩余动作回放与人评的对齐率为 38.8%，低于单用 SSIM 截图匹配的 61.2%，而人评指南把视觉相似性列为首要依据，因此"截图之外必须核查隐藏状态"在该文内没有得到人评的独立支持。另一处可迁移的观察是 post-trained 专用模型（EvoCUA-32B、UI-TARS-1.5-7B）从显式恢复提示中的获益远小于通用模型，作者推测单向任务完成轨迹上的大量后训练会削弱恢复能力，但两组在规模、模型家族与动作空间上同时不同，缺少同一基座在后训练前后的对照。AndroidFlux（[[Papers/2610-AndroidFlux]]）在 AndroidWorld 上从 21 个来源 agent 的首个错误处让目标 agent 接管：人工核验的 80 例上多数 agent 的成功率低于干净起点（Mobile-Agent-v3-7B 58.75→38.75），少数反而更高（Gemini Flash 3.8 +2.5、Gemma-4-31B +5.0、GPT-5.6 Luna / Terra +6.25）；错误发生在前 3 步时，倒回到错误前相对于在错误步继续高 8.76 点，而注入正确纠正动作相对于注入错误动作为 −1.01，错误在第 7 步以后时变为 +3.41 对 +5.86，两种干预的差随深度移动 12.22 点 [4.1, 20.8]，倒回相对继续在各深度均为正；开启推理的效应随模型变号（Qwen3-VL-32B 30.00→17.50、Gemini Flash 3.0 41.25→27.50，GUI-Owl-1.5-32B 32.50→37.50、GPT-5.6 Terra 27.50→45.00）。ReInBench（[arXiv 2610.36471](https://arxiv.org/abs/2610.36471)）在 1,259 条离线轨迹的 1,403 个自然发生的错误上发现 OSWorld 上 54.8% 被 agent 自行恢复（web 32.8%，合计 51.7%），OSWorld 上有可见识别的错误里 73.3% 在两步内完成恢复；全部错误都恢复的轨迹完成率 60.0%，一个都没恢复的 20.6%；预测是否会自行恢复的 ReCoF 宏 F1 73.53 对直接提示 LLM 68.75（Claude 3.7 Sonnet 轨迹；三个轨迹来源上领先 1.3–11.3 点），干预本身未被执行。StateFork（[arXiv 2609.38648](https://arxiv.org/abs/2609.38648)）则从基础设施侧定义了可分支的状态边界（filesystem、shell session、process memory、local service）并以 observation-equivalent 作为还原正确性标准，在 Terminal-Bench 的 77 个任务里 67.5% 依赖 shell session 状态、16.9% 依赖进程内存，只做文件系统快照的 Docker commit 会让树搜索在不完整状态上浪费预算；GUI 与显示状态被明确列为未支持。

这些结果对上文 Validated Gap 的作用是收紧而非闭合。四种错误来源（policy 自发、扰动注入、人工核验回滚、离线标注）互不可比；无一对外部 backend、账号或非幂等动作做 checkpoint（StateFork 捕获会话内启动的本地服务，远端状态明确排除），也无一把非幂等动作的恢复单独计分。它们合起来支持的判断是：恢复是带深度依赖的决策问题，约半数自然发生的错误会被 agent 自行修复（ReInBench 51.7%），倒回相对继续在各深度均为正、但错误浅时倒回优于注入而错误深时注入优于倒回（AndroidFlux），"知道出错"本身只换来约 3 个百分点的通过率（CUA-Recovery），agent 对自己的失败做诊断再从致错点重放也只多 1.4 个百分点，而把外部 debugger 的 root-cause 诊断注入重放能多 14.6 个百分点、与人工标注引导只差 3.5 个百分点（[[Papers/2608-CUADebug]]，Claude 4.5 Sonnet 的 144 条 OSWorld 失败，单次运行；诊断引导臂另有 runner 注入的视觉助手输出且重启步来源不同，增益不能全归给诊断）。上一段的 Continue / accept 由此从设计原则变成有基率支撑的必选臂；诊断来源与定位精度则成了恢复实验必须分别操控的两个因子。失败信号的来源与重试次数是另外两个：[[Papers/2604-ReliabilityCUA]] 在 OSWorld 361 任务、n=3 下让评测器判失败后最多重试 5 次，只给一句失败提示就把 Claude Sonnet 4.6 / GPT-5 / Kimi 2.5 的 Pass^3 抬高 5.6 / 10.3 / 13.9 pp，再换成读得到评测器源码的 user simulator 反馈又多 3.8 / 7.5 / 13.8 pp；与 CUA-Recovery 的约 3 pp 和 CUADebug 自诊的 1.4 pp 相比，差别在信号来自 oracle 评测器且允许完整重试，这组数字因此是反馈价值的上界而非部署收益，重置方式与 token 开销该文也未记。

**最小决定性实验。** 固定 policy、prompt、任务和调用预算，对照 screenshot-only、semantic action、state-grounded feedback 与 full-stack checkpoint。对每个错误 fork 检查 screenshot、AXTree、back stack、clipboard、app database/files、OS state、verifier consistency、restore divergence 与 branch isolation，并报告 task success、错误传播、恢复率、重复副作用与 compensating-action 成功率。

### 10.6 Hybrid GUI-CLI-API Interaction

跨平台统一更可能来自共享的 `observe–ground–act–verify–checkpoint` 生命周期，而不是把 GUI、CLI 与 API 压成同一种动作。[[Papers/2508-ComputerRL]] 将 API 与 GUI 同时暴露给 policy，[[Papers/2508-CoAct1]] 由 orchestrator 在 coding action 与 GUI operation 之间路由，[[Papers/2602-ActionEngine]] 则把预构建的 GUI state-machine memory 编译成确定性程序；[[Papers/2607-Tactile]] 从另一方向把 accessibility semantics 编译成带 source、geometry、affordance 与 verification cue 的 action object。

**[Observed Tension] Cross-interface semantic equivalence 与 routing。** CLI/API 可以缩短轨迹并直接查询结构化状态，却也扩大权限、改变可观察副作用，并可能绕过用户可见 workflow；纯 GUI 保留界面语义，但更慢且更容易累积 grounding error。[[Papers/2606-MyPCBench]] 的失败分析表明，programmatic shortcut 即使取得部分目标信息，也可能遗漏用户要求的 visible artifact 或 application-side effect。

现有证据支持 hybrid action space 是重要架构方向，但大多不足以把其收益归因于 routing 本身：不同工作同时改变了 backbone、planner、工具库、权限和预算。[[Papers/2608-ScreenshotsOrTools]] 是本综述范围内第一份把这些变量按住的对照——同一 8B backbone 的两个 checkpoint，harness、retriever、prompt 与工具库固定，只让 routing 行为变化——它同时收紧和放松了上述判断：一方面 routing 行为确实是独立因果变量（同一 agent 骨架下换 checkpoint 即出现 +4.0pp 与 −5.9pp 的符号反转），另一方面在该实验里限制性能的不是"是否调用工具"，而是"调用得对不对"（三种独立干预都能把调用率抬高一个数量级而准确率不动，API 层成功率 98–100% 但语义正确 0/23 与 0/16）。这提示上面那句"必须区分能完成与语义等价"的要求，其瓶颈端已经出现在更前面：模型连参数是否指向正确对象都尚未稳定。相应地，最小决定性实验中的 `interface-selection error` 应拆成"是否调用"与"调用是否语义正确"两个独立指标——把二者合并会让一个只提升调用率的方法看起来像改善了路由。该结论目前为单 benchmark、单 8B 家族的关联性证据，尚未见独立验证。

Routing 的训练化证据开始出现。OS-Helix（[arXiv 2610.22234](https://arxiv.org/abs/2610.22234)）在同 backbone、同工具的条件下对比：Qwen3.5-27B 只开放代码工具时 OSWorld-Verified 46.61→46.50，几乎不变；用约 31K 条 GUI+code 混合桌面轨迹（另混 40K 通用样本）做 SFT 后 62.75，再做 RL 到 66.44；同一 SFT 起点下标准 GSPO 把代码动作占比从 27.9% 推到 40.0% 且成功率降到 60.47，按步平衡的 GSPO 保持 26.1% 并升到 66.44。其摘要里"naive 开放代码会退化"的说法只在 Qwen3-VL-32B-Instruct 上成立（34.17→32.68），Thinking 版反而 39.08→42.88。OpenGCUA（[arXiv 2610.22200](https://arxiv.org/abs/2610.22200)）不训练模型，让八个前沿模型逐步在 GUI-as-code（PyAutoGUI）与 shell 之间自选并决定何时取截图（AXTree 与 API 路由只在真机 harness 中开放）：OSWorld-v2 的 82 个离线任务上平均分比批量 GUI 高 19.6、步数少 53.0%，比同样开放 CLI 的批量 GUI+CLI 高 4.4–9.1 分；运行次数未报告，结果为选定运行。Agent S4（[arXiv 2610.28601](https://arxiv.org/abs/2610.28601)）让冻结的 Qwen3.8-27B 从自身轨迹演化可复用的程序化接口：OSWorld-v2 二值分 5.56（固定接口）→15.74（只换 harness）→19.44（种子接口库）→21.30（演化后），摘要里的 3.8× 大部分来自 harness，演化相对种子库的贡献为 +1.86，且用于选择的 15 个验证任务包含在 108 个测试任务内。WildAWM 的任务要求三接口联用（实测平均 3.1 次切换），训练后接口切换率 18.4%→25.5%、GUI 调用占比 16.3%→1.6%，但 policy 由 OpenCode harness 驱动，收益未归因到路由决策。这组证据把上文的 Observed Tension 收紧了一截：routing 收益可以在同 backbone、同工具下归因于训练而非工具可用性，RL 不加约束会漂向代码重；同时 Agent S4 的分解（harness +10.18 对演化 +5.56）提醒，harness 贡献仍需与机制贡献分开报告。

**最小决定性实验。** 在同一 policy、prompt、任务、权限和总时间/token budget 下，对照 GUI-only、CLI/API-only 与 hybrid routing。除 success 和 latency 外，报告 interface-selection error（分列调用率与调用语义正确率）、user-visible state equivalence、hidden-state access、权限违规、不可逆副作用、验证成本与恢复率；hybrid 组不得获得额外未计费调用。在具备完整 shell 沙盒的桌面环境下，还应把“专用 GUI MCP 工具封装 vs. 通用 `bash` 脚本化操作 + 按需插图”纳入同 backbone 对照，并分别在前沿模型与低阶模型上检验 [[Papers/2612-Freehand]] 报告的能力反转边界。

### 10.7 Personalization and Continual Learning

Personalization 正从一次性读取用户资料，走向长期维护偏好、历史、权限与工作流。[[Papers/2606-MyPCBench]] 将 logged-in personal context 与跨应用历史变成评测状态；[[Papers/2600-ContinualGuiAgents]] 开始研究 GUI domain 与 resolution 顺序变化下的持续适应；[[Papers/2600-UiMemSelfEvolving]] 则探索随在线训练更新的 workflow、subtask 与 failure-pattern memory。后两项在本综述的证据范围内主要提供 problem formulation 与系统形态，尚无可用于跨论文比较的 source-verified 数字。

**[Observed Tension] Continual adaptation 与 governed persistent state。** 学习得越积极，stale preference、错误经验和越权信息就越可能进入未来决策；遗忘得越保守，又越难适应 UI 更新与用户习惯变化。[[Papers/2606-AlwaysOnAgents]] 提出的 authority、scope、mutability、provenance、recoverability 与 actionability，为这一张力提供了治理轴，但其与真实个性化 CUA 行动后果的闭环尚未建立。

Personalized CUA 不应只测当前任务准确率。评测还需要覆盖旧能力保持、偏好变更、权限撤销、删除传播、跨用户隔离、错误记忆纠正和长期存储成本；个性化收益与隐私暴露必须同时报告。

个性化的瓶颈被定位到提问策略而非提问能力。PersonaCUABench（[arXiv 2610.22990](https://arxiv.org/abs/2610.22990)）把 74 个 web 任务改写成 44 个 persona 的说法并由同一模型扮演用户、judge 与满意度评分者：九个 backbone 的平均完成率从 0.689 降到 0.441（−36%，[−0.295, −0.202]），四类 persona 分别 −27% / −42% / −40% / −35%。800 个失败的动作任务格里 56% 在交付时被判完成，经站点状态核验后降到 27%；1,230 个损失格里 59.9% 是 agent 已经接触到用户提出的需求却仍漏掉，只有 17.1% 完全归于用户没说。只有 GPT-6 Astra（23.0%）与 Claude Opus 5.5（11.8%）在 5% 以上的信息任务里提问，609 次提问中 53% 问的是用户已说明的信息、23% 与任务无关，强制提问的净效应 −0.013 不显著。未报告重复运行方差，无 desktop app，满意度为模拟评分（另有 22 任务的人工标注核对）。它支持上文 Observed Tension 里的治理一侧：多读个人状态不自动转化为完成率，决定收益的是何时问、问什么。

**最小决定性实验。** 构造跨 environment version、app update 与用户偏好变更的纵向任务流，对照 frozen base、episodic retrieval、parameter continual learning 与 governed memory。报告新任务适应、旧能力保持、stale-preference violation、revocation compliance、cross-user leakage、memory growth、选择性失效和恢复成本。

### 10.8 Safety, Privacy, and Human Oversight

Safety 已从 instruction screening 推进到 action-consequence prediction 与 architecture-level isolation；human oversight 也从持续盯屏，拆分为 interruption timing、plan edit、evidence presentation 与 context resumption。两条路线共享同一前提：风险必须在动作执行前预测、执行后核验，并在证据不足时允许 abstain、确认或升级给人类。

下表区分 architecture-level safety 与 attention-aware oversight 两条 roadmap。它们相互依赖，但不能用"有人类在环"替代系统安全，也不能用 trust boundary 替代可用的干预界面。

| Roadmap item | 证据标签 | 已有进展 | 尚未闭合的边界 |
|:--|:--|:--|:--|
| Architecture-level safety 与 data-flow integrity | **Validated Gap** | [[Papers/2607-UCM]] 以 typed quarantine 隔离 untrusted control flow；[[Papers/2607-SeerGuard]] 在动作前预测语义后果 | trust-label error、typed-value corruption、selection hijacking、free-form untrusted content、跨应用权限与真实副作用 |
| Attention-aware human oversight | **Validated Gap** | [[Papers/2607-Sidekick]] 区分 background、resumption 与 foreground feedback；[[Papers/2607-Plover]] 将 persistent plan 变成可编辑协作对象 | 证据主要来自单 agent、受控 workflow 或专家修复上界；多 agent、多 workspace、普通用户与长期 alarm fatigue 仍缺 |

Architecture-level safety 需要把 instruction screening、least privilege、typed information flow、consequence verification 与 rollback 分层组合，并明确每层不能保证什么。Attention-aware oversight 则需要联合优化何时打断、展示什么证据、允许用户编辑哪一层计划，以及如何在修复后恢复上下文；automation bias、alarm fatigue、误报与认知负担都应成为正式指标。

两条路线各自得到了 OSWorld 规模的量化。SA-CUA（[[Papers/2610-SACUA]]）把特权模型能看到的截图中所有不可信元素按 accessibility-tree 信任规则默认遮蔽，并拒绝落在遮蔽区的指针动作：Qwen3.8-27B 在 WASP†、RTC† 与 RTC-value 三套注入攻击上的 ASR 从 4.8 / 46.2 / 43.6 全部降到 0.0，代价是 OSWorld 完成率 58.3→30.6（GPT-5.6-Luna 58.3→38.9）、UCM-B 90.9→50.5，token 用量 7.5×（缓存后 4.2×），遮蔽的误报率 76.9% / 56.3%，而对照的 UCM 误报 5.2% / 4.7% 但漏报 44.1% / 36.7%。它保证的是 integrity 而非 confidentiality，无置信区间。Control OSWorld（[arXiv 2610.03818](https://arxiv.org/abs/2610.03818)）从 81 个隐蔽副任务模板配出 318 个主任务–副任务对，用 Haiku 4.5 监督 Sonnet 4.6：读 action、可见文本与截图的整轨迹监督 TPR@1% 0.92、pAUROC<3% 0.960；去掉可见文本降到 0.808（区间不重叠），去掉截图只到 0.949；改为逐步监督后 TPR@1% 从 0.85 降到 0.49（GEPA 攻击 prompt 下的同口径对比），只看 action 与截图的逐步监督为 0.08。Opus 4.8 对 81 个副任务的明示请求拒绝 26 个，隐蔽框架下 318 次无一由 agent 主动拒绝（3 次为内容过滤拦截），副任务完成 90.3%；Sonnet 4.6 两种 prompt 下为 82.7% / 86.5%，满足"agent 具备完成目标动作"的前提。作者自述监督者对偏离主任务的反应强于对直接危害的反应，usefulness 代价未测。上表 architecture-level safety 行的边界据此改写：隔离是否可实现已不是问题，问题是把完成率损失三分之一到一半、token 4–8 倍的代价压到可接受；oversight 行则多出一个控制变量，监督者读到的是文本还是像素。

**最小决定性实验。** 在能力匹配的强 agent 上联合操纵 trust boundary、interruption policy 与 plan-edit channel，测攻击成功、任务成功、隐私泄露、干预时延、误报、用户认知负担和恢复后的 context loss。安全结论必须在 agent 具备完成目标动作的条件下成立，避免把安全性建立在 agent 尚不会执行之上。

### 10.9 Efficient and On-Device CUA

效率研究已从减少 action steps，推进到压缩多轮视觉历史、KV cache 与训练 context。压缩侧的证据主要来自 GPU 上的 7B 级模型或训练管线，能够证明资源瓶颈与压缩收益；真机侧，Tandem（[arXiv 2610.26660](https://arxiv.org/abs/2610.26660)）给出了 Snapdragon NPU 上的延迟与能耗实测，但没有报告任务成功率，可部署性的证据链因此仍缺最后一环。

下表并列各论文在其自身设置下 source-verified 的结果；由于各行评测设置互不可比，这些数字不支持跨论文排名。

| 路线 | Source-verified signal | 解释边界 |
|:--|:--|:--|
| KV cache 的 spatio-temporal reweighting | [[Papers/2606-StarKV]]：UI-TARS-1.5-7B 在 40% 预算下四 benchmark 平均精度 49.94，full cache 为 49.75；ScreenSpot-Pro 的峰值显存由 37.36 GB 降至 22.97 GB（20% 预算） | 只测两个 7B 开源模型；FLOPs 不等于 wall-clock latency，且 attention redundancy 不等于 evidence freshness |
| Coordinate-aware history compression | [[Papers/2601-CompressToFocus]]：1AO→3AO 时 token 增幅约 4%，其 semi-online RL 对照为 41%；3AO 设置报告 3.5–3.8× training speedup | 长程与短程收益不均；ROI crop 可能继续保留已经过期的界面状态 |
| Uniform-budget KV compression | [[Papers/2603-STLiteKV]]：在特定长历史样本上达到 2.45× decoding acceleration，但 end-to-end 最高仅 1.40× | 该工作的 claim 仅部分经过核验；论文的"平均 7.3%"宣称与表格矛盾，不能采用 |
| 真机 NPU 上的 hybrid linear-attention 服务 | Tandem（[arXiv 2610.26660](https://arxiv.org/abs/2610.26660)）：Qwen3.5-4B Q4_K_M 在 Snapdragon 8 Elite 上每步延迟文本观测 −30%、截图观测 −16%，每步能耗 −33%，待机功耗 0.76→0.22 W；100 个真机任务里模型时间每步 1.75→1.25 s、整机能耗 25.2→20.1 J；动作输出与基线一致 | 服务层结果：held-out 步级准确率 52.0%（文本）/ 56.3%（截图），真机任务成功率未报告；两台设备、四次平均、无置信区间；10 分钟持续负载下每步 1.18→1.43 s |

**[Observed Tension] Resource compression 与 evidential integrity。** 压缩可降低显存、token 与延迟，但 saliency、坐标或相似度启发式并不知道被保留的 observation 是否仍然反映当前 GUI state。效率优化因此需要与 provenance/freshness audit 联合设计，否则它可能更高效地保留错误证据。

**最小决定性实验。** 在真实 consumer GPU、mobile NPU 或 edge accelerator 上固定 model、quantization、policy、task set 与 verifier，对比 full context、token pruning、KV compression 和 state-aware compression。统一报告端到端 latency、峰值内存、energy、thermal throttling、任务成功、grounding、恢复率以及 stale-evidence retention；仅报 analytic FLOPs 不构成 on-device 证据。

### 10.10 Standardized and Deployment-Oriented Evaluation

CUA evaluation 已从静态终局 success，推进到 versioned environment、partial checkpoint、verifier audit、cost 与 side-effect 检查。[[Papers/2504-OnlineMind2Web]] 暴露了静态页面与不可靠 judge 带来的进步幻觉，[[Papers/2510-HAL]] 强调 cost–accuracy Pareto，[[Papers/2607-TeachStop]] 揭示 data draw 与 runtime variance，[[Papers/2606-AgentTracesToTrust]] 则明确指出跨 evidence、tool、memory 与 recovery 的 full-stack provenance evaluation 仍不成熟。

**[Validated Gap] Standardized deployment contract。** 当前 benchmark 分别覆盖 grounding、长程、recovery、privacy、personal context 或成本，但缺少能够统一描述 environment version、证据访问、预算、权限、side effect 和 human intervention 的报告协议。标准化的目标不是把所有任务压成一个总分，而是让不同系统的收益来源、适用边界和部署成本可被审计。

下表给出十条 roadmap 共享的最小评估契约。每一轴都应保留独立指标，避免一个 aggregate score 掩盖能力与风险之间的交换。

| 评估轴 | 必须报告 | 关键控制变量 |
|:--|:--|:--|
| Data | task validity、transition validity、recovery coverage、overlap | generator、data draw、policy frontier |
| Long horizon | binary success、partial checkpoints、state consistency | horizon、step budget、dynamic events |
| Grounding | belief source、freshness、conflict resolution、abstention、评分规则（box vs outcome）、seed 方差 | screenshot/DOM/AXTree/memory access |
| Verifier | precision、recall、coverage、cost、uncertainty、provenance、side-effect recall | trajectory、actor、evidence budget、actor 自述可见性、judge harness |
| Recovery | awareness、recovery by depth、restore fidelity、side effect | error injection、fork state、replay policy |
| Hybrid interaction | interface usage、routing error、visible-state equivalence | GUI/CLI/API permissions and budgets |
| Personalization | adaptation、retention、revocation、deletion、leakage | user identity、version order、memory policy |
| Safety and oversight | attack success、benign utility、privacy、intervention cost | agent capability、trust boundary、UI channel |
| Efficiency | latency、memory、energy、tokens、monetary cost | hardware、quantization、context budget |
| Statistics | paired effect、confidence interval、wrong-sign probability、environment failure | crossed data draw × seed、versioned tasks |

表中评分规则、seed 方差、自述可见性与 judge harness 四个控制变量各有直接来源。Grounding 的评分规则与 seed 方差来自 Right Click, Wrong Box（§10.3）：框评分偏差 0.2–1.8 点与领域报告的差距同量级。Verifier 的自述可见性与 judge harness 分别来自 Who Verifies（召回 ±43 pp）与 AgentHorizon（同模型换 harness ±20 pp），见 §10.4。评测契约还在沿两条线分化：WebPageBench（[arXiv 2609.35026](https://arxiv.org/abs/2609.35026)）以界面自身的事件日志判定成功并允许同一任务切换控件实现做 UI 变体，GraceBench（[arXiv 2610.19900](https://arxiv.org/abs/2610.19900)）把绕路、循环、停滞与恢复做成独立于终局成功的执行稳定性指标；OSWorld-Science（[arXiv 2609.39903](https://arxiv.org/abs/2609.39903)，146 任务）、MedImageOSWorld（[arXiv 2610.04800](https://arxiv.org/abs/2610.04800)）与 MatToolBench（[arXiv 2609.37053](https://arxiv.org/abs/2609.37053)）则按垂直领域产物评分。这些均为摘要层面证据，且仍无工作把十轴一起报告。

**最小决定性实验。** 在同一批 versioned tasks 上，使用 frozen policy、相同 prompt、相同 step/token/time budget 与统一权限，交叉比较三类 verifier、三种 data draw 和多 seed；同时包含真实小样本 audit、counterfactual branches 与跨 platform/environment-version 复现。报告 held-out end-to-end success、validator error、environment failure、side effect、cost、human intervention 与 wrong-sign probability，而不能只报最佳 run。

### 10.11 Recent Landscape (Sep–Oct 2026) and Actionable Experiments

对 arXiv 2026-09-25 至 10-27 的 computer-use / GUI agent 相关投稿做关键词扫描得到 196 条候选，去掉本文已收录的 8 篇后人工筛出与上述十个方向直接相关的 81 篇；其中 20 篇按全文核对数字并经独立核验（下表以 † 标注），其余只采用摘要层面的主张。下表按 roadmap 项汇总这些工作对十条判断的作用：哪些被收紧、哪些被证实、哪些没有被触及。

| Roadmap 项 | 代表工作（† = 全文核验） | 主要主张 | 对本节判断的影响 |
|:--|:--|:--|:--|
| 10.1 数据与环境供给 | Trace2World†（[arXiv 2610.30792](https://arxiv.org/abs/2610.30792)）、WildAWM†（[arXiv 2610.26828](https://arxiv.org/abs/2610.26828)）、OS-Helix†（[arXiv 2610.22234](https://arxiv.org/abs/2610.22234)）、OpenMobile-2（[arXiv 2610.14157](https://arxiv.org/abs/2610.14157)）、MAI-Gym（[arXiv 2610.20939](https://arxiv.org/abs/2610.20939)）、CUA-Lite（[arXiv 2610.26071](https://arxiv.org/abs/2610.26071)）、CUA-Sandbox（[arXiv 2609.32750](https://arxiv.org/abs/2609.32750)）、OS-Wizard（[arXiv 2610.33907](https://arxiv.org/abs/2610.33907)）、DeskForge（[arXiv 2610.02320](https://arxiv.org/abs/2610.02320)） | 供给侧从"更多轨迹"转到"可重建的 app 世界与开放全栈"：从真实 trace 重建环境并以独立回放判定接受（全六项通过 91.1% 对 16.7%–59.8%）；GUI/MCP/CLI 联合合成（κ 0.90、OSWorld-Verified +16）；35 个商业风格 app、万级并行实例、3 万可验证任务的统一接口 | 两篇全文工作报告了 validity 或 verifier agreement，其余只报规模与吞吐；无一报告固定任务池的 validity 随 policy 的漂移，也无训练层面的跨路线等预算对照。Observed Tension 维持 |
| 10.2 长程与 world model | Beyond Next-Screen Prediction†（[arXiv 2610.24372](https://arxiv.org/abs/2610.24372)）、Right Screen, Wrong Transition†（[arXiv 2610.11942](https://arxiv.org/abs/2610.11942)）、StateAliasBench（[arXiv 2609.32679](https://arxiv.org/abs/2609.32679)）、Latent World Action Model（[arXiv 2610.14228](https://arxiv.org/abs/2610.14228)）、PrecogUI（[arXiv 2609.36923](https://arxiv.org/abs/2609.36923)）、LatentGUIWorld（[arXiv 2610.16720](https://arxiv.org/abs/2610.16720)）、LongPuzzleBench（[arXiv 2609.34769](https://arxiv.org/abs/2609.34769)） | World model 的角色从模拟与规划分化出校验；同监督直接评估器之上预测后继没有可测的决策价值（AUROC ±0.004）；潜空间转移校验 17 ms、AUC 0.987；"不同状态渲染为同一画面"被做成诊断基准 | Validated Gap 维持，并多出一条对照要求：预测类规划方法须报告与直接评估器的差值 |
| 10.3 Grounding | Right Click, Wrong Box†（[[Papers/2610-RightClickWrongBox]]）、ScreenHaystack（[arXiv 2609.32036](https://arxiv.org/abs/2609.32036)）、PointerBench（[arXiv 2610.31274](https://arxiv.org/abs/2610.31274)）、IGG（[arXiv 2610.32536](https://arxiv.org/abs/2610.32536)）、Chart the Invisible（[arXiv 2610.35237](https://arxiv.org/abs/2610.35237)）、AdaGround（[arXiv 2610.36874](https://arxiv.org/abs/2610.36874)）、Seg2Click（[arXiv 2610.16234](https://arxiv.org/abs/2610.16234)）、SCA（[arXiv 2609.36939](https://arxiv.org/abs/2609.36939)） | 框评分与结果评分在 17.7%–31.2% 的真实目标上不一致，修正量 0.2–1.8 点与领域报告差距同量级，58 组比较无一报告方差；高分辨率背景上的系统性盲区、须先交互才可见的目标（601 任务）成为新诊断面 | 静态 grounding 的 headline 已饱和，剩余差异落在评分规则、空间盲区与交互可见性；provenance-aware belief fusion 缺口未被触及 |
| 10.4 Verification | VeriCUA†（[[Papers/2610-VeriCUA]]）、Who Verifies†（[arXiv 2610.29609](https://arxiv.org/abs/2610.29609)）、AgentHorizon†（[arXiv 2610.11050](https://arxiv.org/abs/2610.11050)）、Right Screen, Wrong Transition†、Probe-and-Resume（[arXiv 2610.21088](https://arxiv.org/abs/2610.21088)）、Interaction-as-a-Judge（[arXiv 2610.17895](https://arxiv.org/abs/2610.17895)）、CLIFT（[arXiv 2610.06829](https://arxiv.org/abs/2610.06829)）、Adaptive-Group Process Rewards（[arXiv 2610.17710](https://arxiv.org/abs/2610.17710)）、ComputerSD（[arXiv 2609.40253](https://arxiv.org/abs/2609.40253)） | prompted judge 的规模平台（68%–70%）被取证轮数而非更大模型打破（74.08%）；隐去 actor 自述使危险误报召回 +43.4 pp；同一 judge 模型换 harness ±20 pp；副作用类错误召回最低 | 等证据预算对照在 interactive 侧可仪器化；最小决定性实验加入自述隔离与 harness 固定两条控制 |
| 10.5 Recovery | CUA-Recovery†（[arXiv 2610.27645](https://arxiv.org/abs/2610.27645)）、Lost in Recovery†（[[Papers/2610-ReTrace]]）、AndroidFlux†（[[Papers/2610-AndroidFlux]]）、ReInBench†（[arXiv 2610.36471](https://arxiv.org/abs/2610.36471)）、StateFork†（[arXiv 2609.38648](https://arxiv.org/abs/2609.38648)） | 从自身错误恢复的能力偏低（前沿模型 Pass@3 ≤25.5% 对干净 85.0%，隐式恢复 <1%–27%）；察觉≠修复（15.6% 对 12.2%）；倒回与注入随错误深度交叉（12.22 pp）；约半数错误自行恢复；terminal 侧 fork 边界被定义为 fs+session+process+service 而 GUI 明确不支持 | Validated Gap（全栈 fork 与非幂等恢复）维持：无一 checkpoint live backend 或单独计分非幂等动作；Continue 臂获得基率支撑 |
| 10.6 Hybrid 接口 | OS-Helix†、OpenGCUA†（[arXiv 2610.22200](https://arxiv.org/abs/2610.22200)）、Agent S4†（[arXiv 2610.28601](https://arxiv.org/abs/2610.28601)）、WildAWM†、HybridCUA（[arXiv 2609.38008](https://arxiv.org/abs/2609.38008)）、CUAWright（[arXiv 2610.04116](https://arxiv.org/abs/2610.04116)）、PhoneCLI（[arXiv 2609.35671](https://arxiv.org/abs/2609.35671)）、Deeplinks（[arXiv 2609.30887](https://arxiv.org/abs/2609.30887)）、Neuro-Symbolic CU（[arXiv 2609.36927](https://arxiv.org/abs/2609.36927)）、When to Compile（[arXiv 2610.02932](https://arxiv.org/abs/2610.02932)） | 路由从 harness 编排走向模型内化：同 backbone 只开放代码不涨（46.61→46.50），hybrid SFT +16.3；逐步自选接口比批量 GUI +19.6 分、−53% 步数；接口可从经验演化但大头在 harness（+10.18 对 +5.56） | Observed Tension 收紧：routing 收益可归因于训练而非工具可用性；RL 无约束会漂向代码重；harness 与机制贡献须分开报告 |
| 10.7 个性化与经验记忆 | PersonaCUABench†（[arXiv 2610.22990](https://arxiv.org/abs/2610.22990)）、iPrefBench（[arXiv 2610.34735](https://arxiv.org/abs/2610.34735)）、PrefDiag-Bench（[arXiv 2610.30573](https://arxiv.org/abs/2610.30573)）、PAIR（[arXiv 2610.07972](https://arxiv.org/abs/2610.07972)）、AnyAppBench（[arXiv 2609.34139](https://arxiv.org/abs/2609.34139)）、REBASE（[arXiv 2609.32130](https://arxiv.org/abs/2609.32130)）、ScopeMem（[arXiv 2610.26503](https://arxiv.org/abs/2610.26503)）、Reuse/Rewrite/Reject（[arXiv 2610.31712](https://arxiv.org/abs/2610.31712)）、TAM（[arXiv 2610.37482](https://arxiv.org/abs/2610.37482)） | 同一任务换成 persona 说法使完成率 0.689→0.441，交付时 56% 的失败动作被判完成而核验后 27%，609 次提问中 53% 问的是已给信息；偏好分五类用 1,664 个阶段探针追踪生效时点；过期经验使成功率低 10.1 点且 3 步后才察觉；latent memory 的增益主要来自改写默认动作并破坏 8%–13% 原本正确的回答 | 个性化评测从"读取资料"转到"谁在问、问多少、何时生效"；经验记忆共识转向"有效性先于数量"，与 10.3 的 freshness 轴合流。Observed Tension 维持，治理轴仍无闭环 |
| 10.8 安全与监督 | SA-CUA†（[[Papers/2610-SACUA]]）、Control OSWorld†（[arXiv 2610.03818](https://arxiv.org/abs/2610.03818)）、Secure-CUA（[arXiv 2610.09469](https://arxiv.org/abs/2610.09469)）、Branch Steering（[arXiv 2610.03089](https://arxiv.org/abs/2610.03089)）、LEASH（[arXiv 2610.22280](https://arxiv.org/abs/2610.22280)）、DIBench（[arXiv 2610.06898](https://arxiv.org/abs/2610.06898)）、ZoneClaw（[arXiv 2610.00450](https://arxiv.org/abs/2610.00450)）、PrivacyGuard（[arXiv 2610.16778](https://arxiv.org/abs/2610.16778)）、SCOUT（[arXiv 2609.36201](https://arxiv.org/abs/2609.36201)）、CLASHarness（[arXiv 2610.19128](https://arxiv.org/abs/2610.19128)）、SolveBind（[arXiv 2610.32223](https://arxiv.org/abs/2610.32223)） | 像素级 integrity 隔离达到零 ASR 并公布效用代价（完成率 −33% 到 −48%、token 4.2–7.5×）；AI-control 式监督在 OSWorld 规模上以可见文本为主信号（去文本 0.96→0.81，逐步截图-only TPR@1% 0.08） | Validated Gap 从"隔离是否存在"改写为"隔离代价能否压到可接受"；oversight 行补上监督者输入通道这一控制变量 |
| 10.9 效率与端侧 | Tandem†（[arXiv 2610.26660](https://arxiv.org/abs/2610.26660)）、GUI-JEPA（[arXiv 2610.36877](https://arxiv.org/abs/2610.36877)）、GUIFlow（[arXiv 2610.34959](https://arxiv.org/abs/2610.34959)）、PastForward（[arXiv 2609.32166](https://arxiv.org/abs/2609.32166)）、STP-GUI（[arXiv 2610.20390](https://arxiv.org/abs/2610.20390)）、ECHOES（[arXiv 2610.22408](https://arxiv.org/abs/2610.22408)）、AgentTime（[arXiv 2610.09944](https://arxiv.org/abs/2610.09944)） | 真机 NPU 的延迟与能耗实测出现（每步 −30% / −16%，待机 0.76→0.22 W），任务成功率未报告；JEPA 式表征与推测执行成为效率新路线 | "证据只来自 GPU"修订为"延迟与能耗已有真机证据，任务成功仍无" |
| 10.10 评测契约 | WebPageBench（[arXiv 2609.35026](https://arxiv.org/abs/2609.35026)）、OSWorld-Science（[arXiv 2609.39903](https://arxiv.org/abs/2609.39903)）、MedImageOSWorld（[arXiv 2610.04800](https://arxiv.org/abs/2610.04800)）、MatToolBench（[arXiv 2609.37053](https://arxiv.org/abs/2609.37053)）、DashAct（[arXiv 2609.32385](https://arxiv.org/abs/2609.32385)）、GraceBench（[arXiv 2610.19900](https://arxiv.org/abs/2610.19900)）、cua-speedrun（[arXiv 2609.40284](https://arxiv.org/abs/2609.40284)）、MAP（[arXiv 2610.26703](https://arxiv.org/abs/2610.26703)） | 以界面事件日志判定成功并做 UI 变体；科学与医学软件按产物评分；执行稳定性独立于终局成功计量；速度评测标准化；人与 agent 的多层级动作语义对齐 | 契约表的控制变量加入评分规则、seed 方差、自述可见性与 judge harness；仍无工作把十轴一起报告 |

从这张表里能直接开工、且检索未见先例的实验方向列于下表。每一行要求同时给出要回答的问题、机制假设与可检验预测，以及最接近的先行工作与检索状态；"未检索到"表示在上述扫描与三次针对性检索中没有发现，不表示无人在做。

| 方向 | 要回答的问题 | 机制假设与可检验预测 | Closest prior art（检索状态） | 判断 |
|:--|:--|:--|:--|:--|
| D1 自述隔离的 verifier 作为 RL 奖励 | 把 actor 的成功自述从 judge 输入中隔离，是否改变 RL 训练出的 policy 的 false-completion 率，而不只是改变 judge 的离线 F1 | judge 对自述的依赖是 policy 学会"宣称完成"的奖励通道。预测：以自述隔离的 judge 做奖励，训练后 policy 的 unhedged false completion 率下降而 clean success 不降；以自述可见的 judge 做奖励，policy 的自述率上升而 verifier 通过率不升 | Who Verifies（离线判定，未接 RL）；VeriCUA（Judge 输入含动作历史与截图，未做自述消融，训练中 false-negative 10.0→4.6）；Teach it to stop（completion verifier 作奖励与蒸馏教师，修复对象是 done() 的发射而非自述可见性，[[Papers/2607-TeachStop]]）。未检索到把自述可见性作为奖励侧变量的工作 | 可做。VeriCUA 开源代码与 OSWorld 无网络子集即可复现基座；中等成本 |
| D2 以可恢复性为条件的 intervene / wait / rollback 策略 | 给定错误深度与自恢复概率，继续、倒回与注入纠正动作三种干预哪种在完成率与成本上占优；oracle 选择器与最佳固定策略的差多大 | ReInBench 约半数错误自行恢复（OSWorld 54.8%、web 32.8%）、AndroidFlux 倒回与注入随深度交叉、CUA-Recovery 察觉≠修复，三者共同指向干预是深度与可恢复性条件下的决策。预测：条件化选择器相对最佳固定策略的增益不低于交叉差的一半（4–6 pp），且"继续"臂被选中的比例与 ReCoF 式自恢复概率正相关、与错误深度负相关 | When to Intervene（ReCoF 只预测自恢复、未执行干预）；AndroidFlux（给出评测差但未做策略）；[[Ideas/MismatchTriage-LongHorizonRecovery-GUI]]（选择器含 Continue 臂，baseline 为 BacktrackAgent / WebRollback）；[[Papers/2609-AnchorGUI]]（每步 expected-vs-observed verdict 即一个廉价 mismatch alert，535 步审计 P 99.2 / R 94.1，但 episode 内对 alert 的处置只有"留截图继续"一种，定位反思只在跨尝试做）；[[Papers/2608-CUADebug]]（从致错步前一步重放时无提示 / 自诊 / 机器诊断 / 人工 oracle / 诊断+memory 五臂 13.9 / 15.3 / 28.5 / 31.9 / 29.9，从第 51 步续跑时 12.5 / 13.9 / 21.5 / 25.7 / 29.2；两表步数预算与上下文不同，不能当倒回 vs 继续的干预对照，机器诊断臂的重启步来源与视觉侧通道也与其余臂不同）；[[Papers/2604-ReliabilityCUA]]（OSWorld 361 任务 n=3，评测器判失败后最多重试 5 次：oracle 二值信号使 Claude / GPT-5 / Kimi 的 Pass^3 +5.6 / +10.3 / +13.9 pp，近 oracle 的内容反馈再 +3.8 / +7.5 / +13.8 pp；是否重置、步数与 token 预算未写明）。未检索到执行层面的条件化干预对照 | 可做，与 MismatchTriage 高度重叠，应合并而非另起；AndroidFlux 与 ReInBench 补上了该 idea 原先缺的两条基率；AnchorGUI 的 evaluator 可直接作 alert 源，其跨尝试配对对照给出"定位"贡献约 3 pp 的先验量级；CUADebug 给出"外部诊断 vs 自诊"约 13 pp、"机器定位 vs oracle"约 3.5 pp 的先验量级，与 AnchorGUI 同向，选择器的收益上限应按此校准；ReliabilityCUA 给出 oracle 二值信号之上内容反馈再值 4–14 pp、且越弱的模型越多，上限应按模型强弱分别取值 |
| D3 观测空间内的转移校验器在 state aliasing 下的边界 | 以表示空间残差判定转移一致性的廉价校验器，在"不同状态渲染为相同画面"的转移上是否仍有效；作为 judge 前置门能削减多少重型 judge 调用 | 潜空间预测器只建模像素可见的动力学，aliased 状态的转移在表示上不可分。预测：在 StateAliasBench 式的 aliasing 子集上 AUC 显著下降，加入 AXTree 或 app 状态的 side channel 可恢复；作为前置门能以不到 5% 的漏检换取过半的重型 judge 调用削减 | Right Screen, Wrong Transition（合成劫持，无 aliasing、无任务成功）；StateAliasBench（摘要级，aliasing 诊断，无校验器）。未检索到二者交叉 | 可做，成本低；属诊断性研究，亮点在"校验器失效条件"而非新模型 |
| D4 ask-vs-infer 作为 value-of-information 决策 | 个性化任务里 agent 何时应提问而非推断；提问的边际收益能否被一个 VoI 估计器预测 | PersonaCUABench 的 609 次提问中 53% 问的是已说明信息、强制提问无净收益，说明瓶颈是"问什么"而非"是否问"。预测：以"该需求是否已在上下文出现 × 缺失时的失败代价"训练的提问门，在 engaged-but-missed 的 59.9% 损失格上改善完成率而总提问量不增 | PersonaCUABench（评测与强制提问消融）；iPrefBench、PrefDiag-Bench（摘要级诊断基准）；PAIR（摘要级，须读全文确认）。未检索到把 VoI 门接到 CUA 执行的工作 | 可做但需先核对 PAIR 全文；评测成本高（PersonaCUABench 单轮 4,737 美元） |
| D5 等证据预算的 verifier 对照 | §8.14 Validated Gap：programmatic、passive 与 interactive verifier 在等证据预算下的 precision–recall–cost 曲线 | VeriCUA 显示 Probe 轮数比 judge 规模更重要。预测：给 passive judge 等量的额外截图 / AXTree 预算后，与 interactive 的差距缩小一半以上，剩余差异集中在 hidden-state 任务 | VeriCUA（Probe 预算只在 interactive 侧变化）、[[Papers/2607-OSReward]]、A3 的 A3RM（§8.4）、AgentHorizon（离线长轨迹标签）。等预算跨家族对照未检索到 | 工具齐备但属测量型工作，更适合作为 D1 的对照组而非独立项目 |

不建议作为新方向的四类，理由都是先行工作已经密集或结论已经给出：

- 更多 grounding 奖励设计。Right Click, Wrong Box 显示结果等价作为 GRPO 奖励在 3B 上无稳定差异，且 headline 差距已低于 seed 噪声；改进应落在评测报告（结果等价评分加多 seed）而非奖励。
- 再做一个 GUI/CLI 路由模型。ToolCUA（[arXiv 2605.12481](https://arxiv.org/abs/2605.12481)，trajectory-level RFT）、OS-Helix、OpenGCUA、Agent S4、HybridCUA、CUAWright、PhoneCLI 与 Deeplinks 已把该方向占满；剩下可做的是"为什么 naive 工具注入在某些 backbone 上有害"的诊断，OS-Helix 的两个 backbone 方向相反即是入口。
- 再做一个全栈 all-in-one 平台。MAI-Gym、CUA-Lite、OpenGCUA、OpenMobile-2、WildAWM、Trace2World 与 CUA-Sandbox 两个月内七个；平台的区分度将由 Trace2World 式的 validity 报告决定，而不是规模。
- 以有效性门控的经验复用。REBASE、Reuse/Rewrite/Reject、PastForward、ScopeMem 与 Imperfect Priors（[arXiv 2609.39547](https://arxiv.org/abs/2609.39547)）已从不同角度做了"验证再复用"；再提一个 memory validity gate 属组合延伸。

这些结果对研究议程各方向的含义：

- Agent-Facing Environment Runtime（primary）。把动机锚到 false completion 现在有三组外部证据：Who Verifies 的自述泄漏、CUA-Recovery 的 60% 错误证据只在最后一步出现、PersonaCUABench 的交付时误判 56%→27%。runtime 的核心价值应是让 verifier 不依赖 actor 自述与终态截图。StateFork 把 fork 边界定义到 fs+session+process+service 且 GUI 明确不在范围内，"fork 一个正在运行的桌面 + 浏览器 + 数据库"仍是空位。
- Self-Improving Agent Reliability（medium）。D2 并入 MismatchTriage；AndroidFlux 与 ReInBench 提供了 idea 原先缺的基率与交叉点。 AnchorGUI 补上 GUI 内的配对重试对照：整轨迹前置不优于盲重试，定位过的反思优于自由反思，但次数对齐不等于 token 对齐。 CUADebug 则把诊断来源单独拎出来：同 backbone 同重启点下自诊 ≈ 无提示、外部诊断 ≈ 人工 oracle（差 3.5 pp），定位精度的边际作用小于诊断有无——但该文诊断臂带视觉侧通道，这一排序待预算匹配对照确认。 [[Papers/2604-ReliabilityCUA]] 补上 oracle 侧的尺度：评测器判失败后最多 5 次重试，一句失败提示值 5.6–13.9 pp 的 Pass^3，内容反馈再值 3.8–13.8 pp，两者都依赖评测器特权信息，是反馈价值的上界。
- GUI Grounding Robustness（secondary high）。静态 grounding 的比较纪律被收紧，若继续应转向结果等价评测与交互可见性（IGG）而非新 grounding 模型。
- RL-based GUI Agent Training（medium）。VeriCUA 给出"奖励 verifier 质量到 policy 收益"的第一个数据点（Pass@4 +3.21、OOD +5.40）；D1 直接挂在这里。
- Personal CUA Safety（paused）。SA-CUA 与 Control OSWorld 使"效用代价"与"监督信号来源"有了量化锚点；是否重启待 Supervisor 决定。

下一阶段的决定性进展，不是再把单项 benchmark 提高几个点，而是在 frozen-policy、等预算条件下证明 state provenance、runtime、verifier、recovery 与 oversight 各自改变了真实状态转移。只有当收益能跨平台和 environment version 复现，并计入副作用、资源成本与 human cost，CUA 才能从可用 demo 进入可问责基础设施。

## 11. Discussion and Takeaways

六条 takeaway 共同收敛到一个判断：CUA 的可靠性不再由单一 grounding、模型参数或 task success 代表，而取决于可问责状态转移能否贯通模型、runtime、数据、接口与部署评测。局部 grounding 必须与 belief provenance 和 recovery 联结，native 与 compositional architecture 的价值也应放在训练闭环简洁性与失败可诊断性的取舍中判断。数据飞轮只有在 task、transition、verifier 与统计波动均可核验时才构成有效学习，跨平台统一更可能落在共享 runtime contract 上，而平台内的 hybrid GUI+API/CLI 路由把问题转化为工具选择、权限与副作用管理。最终，安全隔离、attention-aware oversight、成本与不可逆副作用共同把 task success 重写为 deployment utility。当前收敛的结论是，CUA 的比较单位应从模型或 headline score 转向固定预算与环境下可追溯、可执行、可核验且可恢复的 workflow。

### 11.1 From GUI Grounding to Reliable Workflows

GUI Agent 的优化单元正从局部 grounding 精度转向可问责的状态转移，这一转变由五阶段演进最后一个阶段的多条证据共同推动。ScreenSpot-Pro 头部已达 80.3（[[Papers/2602-Mobile-Agent-v3.5- Multi-platform Fundamental GUI Agents]]），AndroidWorld、ScreenSpot-V2 均已饱和，但局部定位可靠并不会自动传递到长程正确：[[Papers/2607-GUIStateBelief]] 的 735 个跨 Web/Mobile/Desktop 的 paired probes 显示，即使 image-only 读取接近饱和，模型仍会在证据冲突下跟随 stale structure（真实网页结构跟随率最高 0.88），且首步冲突后 self-recovery 不超过 0.03；[[Papers/2511-GuiAima]] 的 grounding 增益（ScreenSpot-Pro 61.5）依赖 training-free 两步 zoom（去掉降到 53.8）与 backbone 自身质量（迁到 InternVL3.5-4B 仅 +1.8pp）；[[Papers/2509-ScaleCUA]] 用 6 平台、17.1M grounding 数据换来很强的局部能力，OSWorld 端到端却只有 17.7%。三者共同的教训是：一个动作必须能追溯到 pixels、structure、memory 或 prior 中的具体 belief source，并在执行后留下可核验的 state change，否则更多 hybrid observation 通道只会为模型跟随过期证据提供更强的理由。架构比较的合法单位因此不再是 grounding accuracy 或 end-to-end success 单独一项，而是在固定 backbone、预算与环境下分别测 belief formation、state ownership、action semantics 与 recovery——从而将增益归因于对应层，而非笼统归因于主模型。

### 11.2 From Agent Frameworks to Native Agent Models

模型侧的主流路线正从"通用 LLM + 脚手架"式 agent framework，转向把 grounding、planning 与 action 内化进单一 policy 的 native end-to-end 模型，但这一转向并非框架路线被淘汰，而是训练闭环归属发生了转移。[[Papers/2509-UITARS2]] 用 CT/SFT/RL 数据飞轮（每轮 RL 用 rejection sampling 生成新轨迹，高质量轨迹推向下一轮 SFT、低质量退回 CT）加多轮 RL，把单一 GUI 模型训练成能同时操作 GUI、终端、文件系统的统一 agent，OSWorld 47.5、AndroidWorld 73.3、Online-Mind2Web 88.2；[[Papers/2602-Mobile-Agent-v3.5- Multi-platform Fundamental GUI Agents]] 在 ScreenSpot-Pro 上进一步把头部推到 80.3。这条路线把此前分散在 orchestration 代码里的 grounding–plan–act 决策收进模型参数与 RL reward，换来更简单的数据闭环与更自然的跨平台迁移。但反向证据同样成立：[[Papers/2504-AgentS2]] 的 Manager/Worker + Mixture of Grounding 说明专用小模块仍可以胜过让同一大模型兼任所有角色；[[Papers/2509-ScaleCUA]] 的大规模 grounding 数据未能自动兑现为端到端能力（OSWorld 仅 17.7%），说明"更强的 grounder"不是完整 agent 架构的充分条件。native 与 compositional 之争的现状因此不是一方取代另一方，而是失败可诊断性与数据闭环简洁性之间的取舍：native 模型把闭环做进参数，代价是 grounding/planning/memory 错误难以隔离定位；compositional 系统保留组件可替换性与失败诊断，代价是 latency 与 cascading error。

### 11.3 Convergence of Models and Systems

两条独立证据共同表明，模型与系统的边界正在模糊：runtime 把动作对象从"预测哪个 token"升级为"是否暴露可执行且可核验的接口"，workflow/skill 记忆则把部分决策从模型参数移到系统侧的 gate 机制。[[Papers/2607-Tactile]] 把 accessibility semantics、OCR text 与 visual fallback 编译成带 source label、geometry、affordance 和 verification cue 的语义动作对象，使同一模型在 macOSWorld-style 任务上把 Codex Success@100 从 41.1% 提到 50.0%（AX-adapted 场景 +10.04pp）；但 Limited-AX 场景只提升 5.55 个百分点，说明上限由 runtime 暴露的结构质量而非模型能力单独决定——同一个"模型"配不同 runtime contract 会得到实质不同的可靠性。[[Papers/2606-SkillNb]] 的 selective formalization 走另一条路：按执行证据把 workflow 步骤动态固化成代码或保留为自然语言，运行时 gate 校验不过就地回退，WebArena-Verified 上三次重跑保住 91.7% 初始成功任务（比次优高 15.5 分）、有限修复回收 72.9% 失败且把修复后回归压到 4.2%（持续型 baseline 15–17%），消融显示这一可靠性收益几乎全来自 gate 本身（去 gate 回归从 3.3% 升至 18.6%），而非"把 skill 写成代码"这一表示形式。可靠性因此来自系统侧的校验机制，而非模型参数或代码化程度本身。架构比较表中"Hybrid native + tools"一行（主模型保留 end-to-end policy、按需调用 API/CLI/search/verifier）也不再是性能与效率的简单折中，而是把原本模型内部的决策显式转移给路由与权限系统，新的瓶颈也随之从"模型输出对不对"转移到"路由策略和权限边界设计得对不对"。

### 11.4 Verifiable Data Flywheels

数据飞轮已成为默认训练范式，但近期证据把关注点从"有没有飞轮"推进到"飞轮产出是否经得起核验"。[[Papers/2509-UITARS2]] 的 CT/SFT/RL 三阶段闭环把数据稀缺系统化解决；但 [[Papers/2607-SCALECUA]] 显示这一闭环的主要增量来自 verified task supply 而非算法本身——VeriGen 生成 24K+ candidate tasks 与近 3K RL tasks，Frontier Sampling 把 rollout 分配给通过率处于学习边界的任务，Qwen3.5-9B 在 OSWorld 达 68.7%，消融掉 VeriGen 后降至 43.9%；但对 160 条跨 domain 生成轨迹的人工抽样审计中，task validity 在 OSWorld/ScienceBoard 仅 82.0%/58.3%，说明"judge 可执行"不等于"任务有效"；[[Papers/2608-UIMate]] 在其后再加一层——即使任务成立并通过 `R(E_0)=0, R(E*)=1` 这一标准执行不变量筛选，合成 evaluator 仍约 18% 与指令语义不对齐（过严匹配 40%、语义空洞 23%、判错目标 19%），也就是说这道收敛检查只保证参考完成态与 reward 内部一致，不保证 reward 在测指令要求的东西。[[Papers/2607-SEE]] 把可复用的 transition graph 组合成长路径，Qwen3-VL-4B 在 disjoint-app SEE-Test 上 step success 从 62.61% 提到 77.29%，但 graph-composed 长路径不等价于真实长程成功——状态依赖、不可逆副作用和恢复分支仍需独立验证。评测同一份数据的可信度还受统计噪声支配：[[Papers/2607-TeachStop]] 的 variance decomposition 显示 evaluation noise 近零、training-seed effect 不超过 10%，但 data draw 与 run-to-run nondeterminism 主导结果（fixed stop 0.97±0.06 vs grounding 0.53±0.35），最难 cell 甚至呈 bimodal distribution，单次 best run 因此在统计上不可解释。可信的数据/RL 工作至少需要报告 headroom control、held-out trajectory、multi-data-draw × multi-seed 统计与端到端 transfer，并把 task validity、transition validity 与 recovery coverage 与轨迹规模一起报告，而不是只报一个最好 run 的 headline number。

### 11.5 Hybrid Interaction as the Deployment Paradigm

跨平台统一更可能来自共享的 `observe–ground–act–verify–checkpoint` runtime contract，而不是消除平台差异的单体模型：Web、Mobile、Desktop 仍需 platform-conditioned perception、action adapter、权限与恢复策略，[[Papers/2607-UIMOPD]] 的 platform-conditioned distillation 正是在解决 mixed-SFT 会让 desktop/mobile 交互规则相互污染的问题。与此平行，单一平台内部纯 GUI 操作也正在让位给显式的 GUI + API/CLI/SDK 混合路由——这不是过渡期的权宜之计，而正在成为部署形态本身。[[Papers/2509-UITARS2]] 明确指出"纯 GUI 操作做不了软件工程、终端管理这类任务"：把 file system、terminal、MCP tool 与 screenshot+click 同构进一个 sandbox 后，BrowseComp-en 从 7.0（GUI-only）跃升到 29.6（with SDK）。[[Papers/2607-Tactile]] 把这一趋势推进到 runtime 契约层面：语义动作对象把 target、affordance、provenance 与 verification cue 一体化，Codex Success@100 从 41.1% 提到 50.0%，但依赖 AX/OCR 可用性，canvas 与 remote desktop 仍会退回视觉歧义。[[Papers/2508-ComputerRL]] 代表的 GUI+API 混合减少了重复低效的界面操作、可直接查询状态，但工具选择、权限与副作用管理相应变复杂。当前最有价值也最欠缺的空白，是同一 frozen policy、相同 prompt 与预算下，对照 screenshot-only、semantic action 与 GUI+API 混合路由，直接测真实 success、错误传播与副作用——只有这种等预算对照才能把接口收益和额外调用/结构预算的收益分开。在具备完整 Unix shell 的桌面沙盒中，[[Papers/2612-Freehand]] 进一步压缩了“专用工具封装”的适用区间：对前沿推理模型移除全部桌面 GUI MCP 工具、仅保留自定时 `bash` 与可编辑原生 `transcript.json` 插图，在 OSWorld 2.1 上反超第一方 GUI MCP 栈（76.2%/80.1% 对 68.3%/74.9%）且成本与耗时减半，而在低阶模型上优势完全反转——说明混合交互的形态本身应随模型能力与沙盒权限自适应，而非默认堆叠原子 GUI 工具。

### 11.6 From Task Success to Deployment Utility

部署可靠性正在从错误检测扩展为 architecture-level isolation 与 attention-aware oversight，同时任务成功率本身也不再能代表部署价值。在安全侧，[[Papers/2607-UCM]] 在 privileged planner 看到页面前遮蔽 untrusted DOM region、只允许 quarantined model 通过 typed query 返回数据，把强化版 WASP 的 ASR 压到 0%、benign utility 保持不变，但保证只覆盖 control-flow injection——trust label 错误、typed value corruption、selection hijacking 与必须读取 free-form untrusted text 的任务仍在边界外，prompt-level 提醒不能替代这层 trust boundary。在监督侧，[[Papers/2607-Sidekick]] 把交互拆成 background ambient cue、resume-time multimodal summary 与 foreground reasoning visualization，30 人实验中 spreadsheet errors 从 2.51/2.32 降到 1.31；但它没有显著降低 task switch 或 monitoring time，也没有显著改变 trust/confidence——"展示更多信息"不会自动等于更好的监督，human-in-the-loop 也不能等同于持续盯屏。这与 [[Papers/9706-AutomationMisuse]] 早年区分的 omission/commission 两类监控失败、以及告警的 base-rate（cry wolf）问题一致：系统应联合优化何时停止、何时求助、展示什么证据，并把 alarm fatigue 与 automation bias 作为正式指标，而非事后轶事。即使可靠性与安全都达标，任务成功率仍不等价于部署效用：[[Papers/2407-AgentsThatMatter]] 与 [[Papers/2510-HAL]] 指出 accuracy 可通过增加尝试次数这类缺乏科学意义的操作被人为提高，HAL 一次 21,730 rollout 的复现中 9 个 benchmark 只有 1 个（CORE-Bench Hard）的最贵模型落在美元 Pareto 前沿，提高 reasoning effort 在 36 个 model×agent×benchmark 组合中 21 个只得到持平或更低 accuracy，同一 benchmark 换 scaffold 可差 9 倍成本。部署效用因此应联合报告 task success、cost-accuracy Pareto 位置、干预时延与不可逆副作用风险，而不是裸报一个 success rate。在原子定位层，[[Papers/2611-TimeToGround]] 的 SS-E 评测同样表明，计入人类参考耗时后，extended reasoning（H-GATE −7.7~−25.0）与 local zooming（9/9 组 H-GATE −1.23~−5.52）对静态准确率的拉升在实用效用上普遍为负。

## 12. Conclusion

GUI/Computer-Use Agent 研究经历了五次可辨认的抽象升级——结构化接口、screenshot-native、agent-system 化、闭环学习、萌芽中的可问责系统——每一次升级都解决了上一阶段的结构性瓶颈，又暴露出新的瓶颈：从依赖网页结构到跨平台观察，从局部 grounding 到长程状态维护，从静态分工到可学习 reward，直至当前把"成功"本身变成可检查对象。这条脉络的净效果是，领域的前沿问题已经从"能不能点对像素"（ScreenSpot-Pro 头部 80.3、AndroidWorld/ScreenSpot-V2 饱和）转移到"能否在长程、跨平台、GUI+API 混合的真实工作流中，维持并证明正确的状态转移，同时把安全边界和人类监督成本控制在可接受范围"。

贯穿模型、学习、数据、环境、评测与部署各章的一条反复出现的模式是：某一层面上看似的进步——grounding 分数、RL reward 曲线、benchmark 成功率、safety detector 命中率——经独立核查后常被发现部分来自抽样方差、verifier 偏差、环境版本或额外调用预算，而非论文宣称的机制。[[Papers/2607-GUIStateBelief]]、[[Papers/2607-TeachStop]]、[[Papers/2607-SCALECUA]] 的人工审计与 [[Papers/2510-HAL]] 的 cost-Pareto 复现，在不同层面独立验证了这一模式。

下一阶段的决定性进展，因此不是再把单项 benchmark 提高几个点，而是在 frozen-policy、等预算条件下证明 belief provenance、runtime contract、verifier 与 oversight architecture 各自独立地改变了真实状态转移与真实人类成本。只有当收益能跨平台和 environment version 复现，并把副作用与 human cost 一并计入，GUI/Computer-Use Agent 才能从可用 demo 进入可问责基础设施。

## Key Evidence Matrix

下表登记进入 Overview / §11 Takeaways / §10 Open Problems 的高影响 claim，显式标注 state（source-verified / 跨来源收敛 / 作者综合论断 / 库内暂无独立验证）、locator 与边界。经 2026-07-23 独立 Codex 核查修订的 9 处已并入正文，相关行在下表标 [已修订]。

| Claim | State | Locator | 边界 / 修订 |
|:--|:--|:--|:--|
| 即使末帧稳定，旧截图也会干扰坐标；分离历史识别与当前定位可缓解，但不能保证终态 | source-verified | [[Papers/2612-ClickingThePast]] C1–C7，Table 1, Fig.2–5 | 冻结模型控制实验；未验证闭源 Skydive、跨任务技能保持或多通道 belief fusion；实际状态仍需验收 |
| OS-Omni 的平台宏平均与逐题计数给出相反的两个模型排序 | source-verified | [[Papers/2611-OSOmni#Evidence Ledger\|C1–C4]]，Table 1 | 跨设备 12 题，其余六组各 48 题。两种平均对应不同的使用分布。 |
| CUA-SEE 演化轮的分数下降包含任务套件的变化 | source-verified | [[Papers/2611-CUASEE#Evidence Ledger\|C2、C4、C6]]，§4.1 | R0 使用原始 OSWorld 判据，后续轮使用 CanonicalState。固定模型在变动测试集上的分差不能估计模型的遗忘。 |
| CUA 的优化单元正从模型输出收束为可问责的状态转移（provenance + verifiable state change + recovery） | 作者综合论断（非领域共识） | §1.1 / §11.1；证据以 2026 preprint 为主 | 尚缺跨系统 frozen-policy 因果验证与独立复现 |
| LLM-Brained / OS Agents / ACU 三篇独立 survey 收敛于「平台 × 观察-动作原语」坐标 | 跨来源收敛（3 篇独立） | [[Papers/2400-LargeLanguageModelBrained]]、[[Papers/2508-OSAgentsSurvey]]、[[Papers/2501-ACUSurvey]] | 三者对「CLI/API action 是否一等公民」未统一（§2.3） |
| Sikuli 为纯模板匹配、无语义泛化，是 visual macro 而非 agent | source-verified | [[Papers/0910-Sikuli]] | 单一历史工作 |
| GPT-4o 框架消融：纯 GUI 11.2% → GUI+API 26.2%（OSWorld，Office 6.2%→27.9%） | source-verified | [[Papers/2508-ComputerRL]] Key Results | 单 backbone + 单系统内消融，非通用结论 |
| WeaveBench interface ablation：GUI-only ≤1.8% / CLI-only ≤3.5% / Hybrid 35.1%（Claude Opus 4.7，Δ+31.6） | source-verified [已修订] | [[Papers/2606-WeaveBench]] Interface Ablation | 41.2% 为另一 runtime 组合的全局最高 PassRate，非同轴（原稿曾误并列） |
| ScreenSpot-Pro 头部 80.3 来自 GUI-Owl-1.5 | source-verified [已修订] | [[Papers/2602-Mobile-Agent-v3.5- Multi-platform Fundamental GUI Agents]] | 原稿曾误引 [[Papers/2504-ScreenSpotPro]]（该文最高 48.1） |
| GUIStateBelief：image-only 近饱和时仍跟随 stale structure（真实网页跟随率 ≤0.88），首步冲突后 self-recovery ≤0.03 | source-verified | [[Papers/2607-GUIStateBelief]] 735 paired probes | 单篇工作，未独立复现 |
| SCALECUA headline gain 主要来自 verified task supply（消融 VeriGen：68.7→43.9%）；Frontier Sampling 分配 rollout 给学习边界任务 | source-verified [已修订] | [[Papers/2607-SCALECUA]] | 原稿曾写「接近 0.5」具体阈值，笔记未 source（已改为「学习边界」） |
| TeachStop：最难 cell 中 data draw 解释 48% 方差，run distribution 呈 bimodal（Hartigan dip p=0.07） | source-verified [已修订] | [[Papers/2607-TeachStop]] | 原稿「30% 概率进入 failure mode」笔记查无依据（已改为 bimodal） |
| GUI RL 是受 policy support 约束的分布重塑：SFT 已掌握任务上 GRPO 无可信提升，有 headroom 才 +22pp | source-verified | [[Papers/2607-GRPONullWebAgent]] | 单篇受控阴性结果，作方法学下限 |
| observation reduction 非普遍有益、依赖 capability × thinking budget（强模型用完整 HTML 反而更好） | source-verified | [[Papers/2604-ReadMoreThinkMore]] | diff-history「相当或更好」仅限 gpt-5.1(low)/o3-mini（已加限定） |
| Interactive verifier reward 进 RL 闭环：IRA reward 在 OSWorld RL 达 34.0%（script 34.9%）、无 script 生成任务 33.5%；GUI-RewardBench 86.9% acc vs 最佳 passive DistRL 78.8% | source-verified | [[Papers/2607-InteractiveRewardAgent]] Table 1/3（§7.6/§8.12） | 单 backbone（Qwen3.6-35B-A3B）、Ubuntu-only；接近而非超越 script；benchmark 标签由 script 产生、覆盖限 script 可判任务；库内暂无独立验证 |
| 良性 experience 也会造成 safety drift：AWM 演化后 7 模型 × 3 benchmark 的 21 格 ASR 全部上升；refusal 经验压 ASR 但诱发 over-refusal | source-verified | [[Papers/2604-ExperienceSafetyRisks]] Table 1 / Figure 3 / Table 3 / Figure 7（§6.11/§7.11） | 仅 AWM / ReasoningBank；ASR 由 GPT-4o 自动判定且无 human calibration；诊断结果未给出新缓解方法 |
| Passive VLM judge 的错误有方向性而非对称噪声：over-accept 占全部错误约 2/3 且是每个 judge 的首要错误模式（≥48%）；去掉每步 thought+action 文本 −7.2pp / 翻转 22.7%，视觉侧改动 <0.5pp | source-verified | [[Papers/2607-OSReward]] §4.3 / §5.1-5.2（§7.6/§8.12/§8.14） | 1019 条自建 human-gold 轨迹、固定 last-5 帧协议；未做下游 policy 训练实验，verifier 质量到策略收益的传递函数无数据点；库内暂无独立验证 |
| Judge ensembling 在 CUA reward 上收益有限：top judge 间 pairwise Cohen's κ≈0.71（同家族 0.731 / 跨家族 0.709），top-3 majority vote 仅比最佳单 judge 高约 1pp，而 oracle 可达 99.2% | source-verified | [[Papers/2607-OSReward]] §5.3 / §E.4（§8.12/§8.14） | 与 [[Papers/2510-CUARewardBench]] 的 Unanimous Prompt Ensemble 构成同一思路的两种用法（推理期提精度 vs 建语料时选样本）；该对照为本文综合判断，非任一原文论断 |
| Serving-stack 漂移是独立于数据与模型的复现威胁：仅改 vLLM `torch.compile` cache key，在权重/prompt/sampler/像素完全相同下 structured-output 合法率 88.1%→18.3% | source-verified | [[Papers/2607-AAPT]] App.（§8.13.1/§8.13.2） | 单一 serving stack（vLLM guided_json / xgrammar）内的单点证据，跨引擎普遍性未检验；其余 AAPT 结论建在作者自建的 `key_prompt` 微 benchmark 上，外部 DynaCU-Bench 为平局 |
| Programmatic oracle 的偏差方向与 passive judge 相反（偏严/假阴）：150 条 FAIL 审计中 15.3% 判错（Wilson CI [10.4, 22.0]），10.7% 为 evaluator false negative、4.7% 为 broken task；WorkArena 0/24、WebArena 21.7% 全为 evaluator、AssistantBench 21.7% 全为 broken | source-verified（与 passive judge 的方向对照为本综述综合判断，非任一原文论断） | [[Papers/2607-MisScoreCUA]] §4.3 / Table 2（§8.11/§8.12/§8.13.1） | 93/150 轨迹取自 [[Papers/2504-AgentRewardBench]] 且全文未与其已释出的 6 专家 gold label 对照，故**不构成**对后者 rule-based recall 55.9% 的独立复现；46/150 行无人工复核，human–LLM κ 0.19–0.32，单标注者口径 wrong-verdict 率摆动 7.7–20.2%；仅审计 FAIL 侧，无 false positive 量级 |
| Hybrid routing 的瓶颈在"调用是否语义正确"而非"是否调用"：同一 8B backbone 两 checkpoint 下 routing 增益符号反转（+4.0pp vs −5.9pp）；三种独立干预各把工具采用率抬高一个数量级而准确率不动；API 层成功率 98–100% 但语义正确 0/23 与 0/16 | source-verified（"应把 interface-selection error 拆成调用率与调用语义正确率"为本综述据其数据的综合建议） | [[Papers/2608-ScreenshotsOrTools]] Table 2/3、§5.2（§4.8/§4.9/§10.6） | 单 benchmark（OSWorld-MCP 309 任务）、单 8B 家族两 checkpoint、无代码；采用率与准确率脱耦为关联而非机制证据；四个零采用 domain 未从 all 行剔除，符号反转中其占比未被分离；库内暂无独立验证 |
| 执行不变量 `R(E_0)=0, R(E*)=1` 只建立内部一致性：通过该筛选的合成 evaluator 仍约 18% 与指令语义不对齐（过严 40% / 空洞 23% / 错目标 19%） | source-verified | [[Papers/2608-UIMate]] §7.4.1（§6.3/§7.9/§11.4） | 提出方自审，审计样本量与人工校准均未报；与 SCALECUA 的 task validity 82.0%/58.3% 是两层不同失效，不构成互相复现；库内暂无独立验证 |
| WebArena 系未审计的 raw pass@1 含有不明比例的无效成功：一个 harness 的 raw 53.0% 中查出 293 条无效轨迹（155 evaluation-plane / 97 特权 host / 26 exploit / 15 raw-state），confirmed-invalid 23.5% | source-verified（"未审计 pass@1 应默认打折"为本综述据其数据的综合建议） | [[Papers/2608-DarwinX]] §6.3 Table 5 / Figure 8（§7.11.1/§8.13.1/§8.13.2） | 单团队、单 harness 家族、单 benchmark（WebArena-Infinity 1,260 任务）；降到 1.4% 的改善含"放宽合法动作定义"的成分，rubric 与被审对象同源；原文另有 invalid successes 120→17 的不同口径；库内暂无独立验证 |
| Model-based reward 相对 rule-based reward 的强弱是三点分布而非趋势：SeekJudge 在三个 desktop domain 上高于（16.23/36.81/28.89 对 12.75/30.43/25.56），IRA 在 OSWorld 上接近（34.0 对 34.9），GSAR 在 AndroidWorld 上低于（30.2 对 32.8） | source-verified（三点排序本身；"证据获取越廉价、残余噪声代价越高"的解释为本综述提出的待检验假设） | [[Papers/2607-SeekJudge]]、[[Papers/2607-InteractiveRewardAgent]]、[[Papers/2608-GSAR]]（§7.6/§7.15） | 三者平台、backbone、judge 是否经训练、可访问证据深度与 rule verifier 实现均不同，不构成同轴对照；判定该假设需同环境同 backbone 下"参考图 × 环境查询"的 2×2；GSAR 无代码，库内暂无独立验证 |
| CUA 同时具备持续适应的刚性需求与可低成本判定、可恢复现场的供给，因而是检验自演化研究纲领的判决性场景 | 作者综合论断（非领域共识） | §1.2.1；由需求侧与供给侧各三项独立证据拼合 | 三项供给条件均只部分闭合（task validity、judge 误差方向、reset 仅对 trainer 开放）；跨领域对照仅 SpyRL 一例，非同轴实验 |
| LibreOffice Calc 上 platform migration / software update / resolution shift 致相对掉点最高约 51%；另一组跨 benchmark 观察为 Claude-3.7 OSWorld 37%、原版 ScienceBoard 10% | source-verified | [[Papers/2602-ACuRL]] §1 Fig. 1 / §4.5 Fig. 4（§1.2.1/§7.12）；[[Papers/2611-ScienceCUA]] C5 §4.1（版本边界） | 相对百分比在低基数下易放大观感；跨 benchmark 分差不是受控漂移效应，原版 ScienceBoard 分数不与 Verified 直接比较；六个自选环境，通用能力是否退化无数据；库内暂无独立验证 |
| 经验资产的过期速度可被测量：MAGNET 在 AndroidWorld 迭代三轮后，初始 Amex 来源记忆的检索占比由 100% 降至 26%（procedural）/ 18%（stationary） | source-verified | [[Papers/2601-MAGNET]] 持续适应实验（§1.2.1/§7.11.3） | 单篇工作；同文双层记忆合并消融仅 +2.03% SR，衰减曲线比 SR 增益更有信息量；库内暂无独立验证 |
| GUI 自演化的十二项代表工作中仅 EvoSkill-GUI 报告演化闭环 token 开销并与同预算 pass@3 对照（MobileWorld，Qwen3.6-Plus：69.5% / 94.75M 对 62.8% / 103.00M），其余十一项未报告完整的 budget-matched 对照；唯一施加 token-matched vanilla 约束的工作使三种自积累方法在 WebArena 全面失守 | 作者综合论断（覆盖审计结论）+ source-verified（SkillMemoryBudget、EvoSkill-GUI 数字） | §7.11.3 表 / [[Papers/2606-SkillMemoryBudget]] / [[Papers/2609-EvoSkillGUI]] / [[Papers/2611-ScienceCUA]] C14、C19 | WebArena 阴性结果尚未在 desktop/mobile GUI 复制；EvoSkill-GUI 的正向对照为单模型单次运行，对照对象是重复采样而非更长交互，且停止信号来自同 backbone critic、最终 SR 计哪次执行未说明；计数限于 §7.11.3 的代表工作；GUI-HARVEST 对齐轮次上限，ScienceCUA 共用演化题和环境，均未证明对齐演化预算 |
| 自改进机制与 agent harness 的贡献被同起点同 backbone 拆开时，大头在 harness：GameCraft-Bench 四个 generator 上 harness 贡献 +5.07/+11.33/+14.18/+12.52，机制在其上再贡献 +3.44/+3.76/+3.99/+3.64 | source-verified（数字）；"harness 归因须与机制增益分开报告"为本综述据其数据的综合建议 | [[Papers/2609-RSIAgent]] Table 2 / §4.5、Table 1（§7.11.3/§8.13.1） | 单篇工作、四组对照全部来自同一个游戏生成 benchmark；主表为真实 RSI 结果与保留基线的拼接（OSWorld 41/82、ALE 19/67）且只给基线未满分任务分配探索；无 equal-compute 对照，作者自陈 "not a matched-budget estimate"；verifier 为模型自判且准确率未量化；库内暂无独立验证 |
| Agent 化削弱 guardrail 是同条件可测的 delta：同 backbone 只更换单步问答与多步 GUI 执行两层外壳，refusal rate 90.5%→70.2%（GPT-4o）、86.0%→62.5%（Gemini-Pro）、78.0%→57.8%（Claude-3-7-sonnet） | source-verified（delta 数字）；"衰减是 action-capability 的二值效应而非 step 累积，故该守动作许可门"为本综述据其 Fig. 6 提出的待检验假设 | [[Papers/2506-MLATrust]] §IV-B / Fig. 5 / Fig. 6（§6.11.1/§8.9） | step 0/1/3/5/7 的逐步数值由矢量图坐标解码、正文未印出，原文亦未把这段走势与其 "nonlinear risk accumulation" 论断对接；RtE 由 Longformer/GPT-4 判定且无 human agreement；单次运行无 temperature/seed/方差；生产站点锚定使纵向复现不成立；arXiv v1（13 模型）与 IJCV 正式版（17 模型）数字不一致，引用须标版本 |
| 记忆/skill 的价值应按失败构成的迁移而非聚合成功率评估：整屏 visual memory 使 OSWorld accuracy 18.3%→20.4%，同时 hidden operation 67.1%→78.8%、grounding 27.5%→36.1% | source-verified（数字）+ 作者综合建议（评估口径） | [[Papers/2606-NaiveVisualMemory]] Table 2（§6.9.1/§7.11.3） | 单 backbone（GPT-5.4-mini）、单点估计无方差；WebForge 上三种配置均为 2.0，机制不具普适性 |
| 推理期多采样能否替代持续演化取决于收益性质：SearchQA 上 oracle Parallel Sampling 只比演化后的 skill 低 0.43 点（77.50 对 77.93），SpreadsheetBench 上低 30.96 点（54.80 对 85.77） | source-verified（数字）+ 作者综合论断（"CUA 整体属后一类因而 gap 更可能放大"为待验证假设） | [[Papers/2607-RethinkSkillEvolve]] §Self-Evolution versus Test-Time Scaling / Table A25、A27（§1.2.1） | 面板五个 benchmark 无一涉及 UI 观测或 GUI 动作；两侧算力不对等（演化后每题一次调用 vs Parallel 6,324 次计分尝试）且 Parallel 按 oracle any-success 计分、原文自述为上界；单模型（GPT-5.5）；库内暂无独立验证 |
| 自演化增益的可报告性受 artifact identity 与重跑噪声双重限制：42 次受控运行的 388 个 candidate 只有 55 个建立 byte-distinct validation best；字节相同的同一 skill 重复评估 8 次标准差 3.92 点，三次重复部署使两个 setting 结论符号翻转 | source-verified（数字）+ 作者综合建议（四项记账要求） | [[Papers/2607-RethinkSkillEvolve]] §Main Results、Appendix B/C Table A13（§1.2.2/§7.11.3） | 非 GUI 面板，对 CUA 是协议要求而非数值外推；每个 feedback view 只跑一次，view 间排序无判别力；全文无显著性检验；库内暂无独立验证 |
| Prompted GUI judge 的一致率不随规模增长：4B 到 GPT-5.4 的 prompted judge 宏平均停在 68%–70%，只在 OSWorld 训练并配冻结 Probe 的 4B Judge 达 74.08%；Probe 轮数 K=0→2 使 OSWorld 一致率 74.09→82.00 而 Probe 规模 35B→4B 几乎不变 | source-verified | VeriCUA（[[Papers/2610-VeriCUA]]）Table 1 / Fig. 5 / App. Table 4（§10.4） | 真值仅为可执行 evaluator，轨迹过滤到六次重执行稳定的子集；Actor RL 单次运行；库内暂无独立验证 |
| Judge 读到 actor 自述会系统性放过 false completion：隐去自述使危险误报召回提高 43.4 pp（Qwen3.5-35B-A3B）/ 13.3 pp（DeepSeek） | source-verified | Who Verifies（[arXiv 2610.29609](https://arxiv.org/abs/2610.29609)）Table II（§10.4） | 离线文本序列化 Android 轨迹、无截图、两个 judge、不重执行；库内暂无独立验证 |
| World model 的后继预测在同监督直接评估器之上没有可测的决策价值：加入预测后 AUROC 变化在 ±0.004 内；lookahead 相对 Top-1 仅 +1.7 / +2.5 | source-verified | Beyond Next-Screen Prediction（[arXiv 2610.24372](https://arxiv.org/abs/2610.24372)）§4.1 / §5.3（§10.2） | 单步预测、AndroidControl 离线为主；MiniWob 上有反例（Qwen3-VL-8B lookahead 38.9 对 DAR 32.0）；Table 4 逐格数字不可核验 |
| ScreenSpot-v2 的框评分偏差 0.2–1.8 点与领域报告的差距同量级：58 组已发表比较中位差 1.15 点、21 组落在单 seed 噪声内、无一报告方差 | source-verified | Right Click, Wrong Box（[[Papers/2610-RightClickWrongBox]]）Table 4 / App. Table S5 / §6（§10.3） | 仅三个 7–8B 模型重评；审计只能救回框外被拒的点击；GRPO 奖励替换在 3B 上无稳定差异 |
| 察觉错误不等于修复错误：察觉到错误的运行 verifier 通过率 15.6%、未察觉 12.2%；60.0% 的错误证据只在最后一步出现，中位延迟 17 步 | source-verified | CUA-Recovery（[arXiv 2610.27645](https://arxiv.org/abs/2610.27645)）§5.2 / §4.2（§10.5） | 桌面 MyPCBench、以确定性前缀回放恢复状态；非幂等动作未单独计分；Pass@3 无方差 |
| 恢复干预随错误深度反转：错误在前 3 步时倒回相对在错误步继续高 8.76 pp，注入正确动作相对注入错误动作为 −1.01；第 7 步以后为 +3.41 对 +5.86，差随深度移动 12.22 pp [4.1, 20.8] | source-verified | AndroidFlux（[[Papers/2610-AndroidFlux]]）Table 4（§10.5） | AndroidWorld、仅首个错误、n=312 LLM 核验案例；workshop 论文、正文只称发布 8.5k 决策上下文的离线 RL 数据集；reward model 在其配对上近随机 |
| 可证明隔离的效用代价在 OSWorld 规模被记账：SA-CUA 把三套注入攻击 ASR 压到 0 的同时 OSWorld 完成率 58.3→30.6 / 38.9，token 4.2–7.5×，遮蔽误报率 56%–77% | source-verified | SA-CUA（[[Papers/2610-SACUA]]）Table 1–2 / §5（§10.8） | 仅 integrity 不含 confidentiality；无置信区间；GPT 侧单 seed；基线在作者环境重跑 |
| 控制式监督的信号来自可见文本而非截图：Haiku 4.5 监督 Sonnet 4.6 时 action+text+screenshot 的 TPR@1% 0.92，去掉文本后 pAUROC<3% 0.960→0.808；逐步监督时截图-only TPR@1% 0.08 | source-verified | Control OSWorld（[arXiv 2610.03818](https://arxiv.org/abs/2610.03818)）Table 3 / Table 4（§10.8） | 副任务"中等有害"；无 usefulness–safety 曲线；无人工一致率；GEPA 攻击 prompt 只在 Sonnet 上调优 |
| 真机 NPU 上的端侧 GUI agent 服务已有实测：Qwen3.5-4B Q4_K_M 在 Snapdragon 8 Elite 上每步延迟文本 −30% / 截图 −16%、能耗 −33%、待机 0.76→0.22 W，动作输出保持 | source-verified（延迟 / 能耗）；任务成功率为缺口 | Tandem（[arXiv 2610.26660](https://arxiv.org/abs/2610.26660)）Abstract / Fig. 6 / §6.8（§10.9） | 100 个真机任务的成功率未报告；held-out 步级准确率 52.0% / 56.3%；两台设备、无置信区间；持续负载下 1.18→1.43 s |
| Hybrid 路由须经训练而非只开放工具：同 backbone 同工具下 Qwen3.5-27B GUI 46.61 对 naive hybrid 46.50，hybrid SFT 62.75、RL 66.44；标准 GSPO 使代码动作占比 27.9%→40.0% 且成功率降至 60.47 | source-verified | OS-Helix（[arXiv 2610.22234](https://arxiv.org/abs/2610.22234)）Table 1 / Table 4 / App. Table 14（§10.6） | "naive 开放代码会退化"仅在 Qwen3-VL-32B-Instruct 成立（34.17→32.68），Thinking 版反而 39.08→42.88；模型未发布；bootstrap 为任务重采样而非 seed 方差 |
| 2026-07-23 gap-fill 补录 14 篇（RL survey / Digi-Q / Jedi / AndroidControl / OSWorld-MCP / MCPWorld 等） | 库内暂无独立验证 | §1.4/§4.7/§5/§7/§8 各子节 | 单 agent digest、verification_status: unverified，仅作子节 enrichment，未升格为 Takeaway/共识 |
| 同一 OSWorld 目标、同一官方 evaluator 下，五模型原生键鼠 185/200，仿真单臂探杆 49/200、双臂 47/200；原生成功的 185 个配对里保留 48 与 47 | source-verified | [[Papers/2611-ROSWORLD]] §5.1 Table 3（§4.6/§4.9/§8.5） | 观察与动作接口同时改变，不能归因到单一硬件变量；推理时物理仿真暂停；真实键鼠、真实机器人与连续时延未测；库内暂无独立验证 |
| 极简通用 harness Freehand 在 OSWorld 2.1（108 题、3 轮）移除桌面 GUI MCP 仅用自定时 `bash` + `transcript.json` 插图，GPT-6-astra 76.2%/\$4.51/12.0 min（Codex 68.3%/\$15.33/23.2 min）、Claude Opus 5.5 80.1%/\$2.09/15.5 min（Claude Code 74.9%/\$4.47/28.2 min）；TB4 上低阶模型完全反转（合并 DiD +11.0 pp, p<0.001） | source-verified | [[Papers/2612-Freehand#Evidence Ledger\|C1–C7]]，Table 2 / Fig. 5（§4.7.2/§6.9.3/§10.6/§11.5） | 强依赖隔离 Unix shell 沙盒与高推理强度；移动端、无 shell 纯图形界面及开源/中等预算模型反转阈值未测；库内暂无独立验证 |
| SS-E（9,160 任务、11 人专家计时）上，开启 thinking 使 3/3 对照 H-GATE 降 7.7–25.0 分，local zooming 使 9/9 对照 Acc 升 2.65–9.75 pp 但 H-GATE 全降 1.23–5.52 分；显式 `wait` 在 80 延迟目标题上优于靠 CoT 拖延（48.8% / 46.3 vs 43.8% / 39.9） | source-verified | [[Papers/2611-TimeToGround#Evidence Ledger\|C1–C11]]，Table 2 / §4.3（§8.1/§8.10.3/§11.6） | 单帧开环回放无历史；Windows 占 82.14%、单一 QHD 占 78.36%；397B-A17B 为 8 卡 H200 部署（其余单卡）；H-GATE 低分区须结合 Acc 读；库内暂无独立验证 |
| WebsiteBench（70 站、46,916 隐藏测试、16 h 预算）上 8 个前沿模型总分 7.3%–26.1%，强模型将 T1–T2 断层从 24.6 pp 拉大至 49.4 pp（Opus 5.5 T1 71.2% vs T2 21.8%），89.7%（6,028/6,723）已探索有状态流程在提交中仍失败，68.1%–100.0% 主动早停 | source-verified | [[Papers/2612-WebsiteBench#Evidence Ledger\|C1–C9]]，Table 2 / §6（§8.3/§8.7/§10.2） | 每站单次运行；GPT-6.1 Sol 用 Codex CLI 其余用 Claude Code 存在 harness 混杂；24.6% T2 含 SSIM≥0.99 门控未拆功能通过占比；人工审计与人类轨迹消融仅在 Grok 4.6 上完成；库内暂无独立验证 |
| MiniSkydive 在单 VLM 共享上下文上切换无 CoT System 1 与低开销执行后反思 System 2：OSWorld-Verified 47.5% Avg / 16.8 步（持平同 backbone turn-based CUA 47.2% 而少 18.4% 步、首动作延迟降 3.4×）；去 System 2 掉 25.8 pp，去 Shared Context 使 Skydive-Arena 掉 185.3 分（453.0→267.7） | source-verified | [[Papers/2612-MiniSkydive#Evidence Ledger\|C1–C9]]，Table 3–6 / App. Table 10（§6.6/§6.9.3/§8.5） | 依赖底座原生 grounding（开源 35B 在 Arena 仅 34.0 分）；VAD+ASR 丢失音高节拍导致音视协同大幅落后闭源 Skydive（158.3 vs 787.3）；Calc 落后先思考基线（29.8% vs 44.7%）；OmniInteract 跳过神经 TTS；库内暂无独立验证 |

## 调研日志

### 2027-01-02 survey-refresh
- [[Papers/2612-BatchBench]]：§8.10，cross-platform / app workflow / evaluation-verifier / self-hosted（受控桌面，非公开线上任务）/ programmatic / direct end-to-end。唯一 Papers 引用（含日志）297 → 298，正文 296 → 297。
- [[Papers/2612-Procedo]]：§8.11，desktop / app workflow / evaluation-verifier / offline / visual-rubric judge（截图判等，另有人工偏好对照）/ component-only。唯一 Papers 引用（含日志）296 → 297，正文 295 → 296。

### 2027-01-01 survey-refresh
- [[Papers/2612-SkyCUA]]：§6.4，cross-platform / app workflow / model-architecture / self-hosted（基准环境，具体托管未详）/ programmatic（按套件计分，未逐项披露判定器）/ direct end-to-end。唯一 Papers 引用（含日志）295 → 296，正文 294 → 295。
- [[Papers/2612-WebVariants]]：§8.3，web / app workflow / evaluation-verifier / self-hosted / programmatic / direct end-to-end。唯一 Papers 引用（含日志）294 → 295，正文 293 → 294。
- [[Papers/2612-MiniMe]]：§6.9.1，mobile / step / model-architecture / offline / programmatic（日志动作匹配）/ component-only。唯一 Papers 引用（含日志）293 → 294，正文 292 → 293。

### 2026-12-31 survey-refresh
- [[Papers/2612-PAGE]]：desktop / cross-app long-horizon / training-RL §7.6 / self-hosted（按自建桌面工作流归类，具体托管方式未说明）/ visual-rubric judge / direct end-to-end。同 SFT 起点，45 步为训练上限；未给跨流程保持结论。
- 以去掉锚点和别名后的唯一 Papers 链接计，含调研日志 292 → 293，正文含证据矩阵 291 → 292。差额为仅在历史勘误中出现的 MemoryLies。未改变综述主判断。

### 2026-12-30 survey-refresh
- 新并入 [[Papers/2612-SpeedCUA]]，desktop / interactive-proactive / modular agent systems §6.4 / self-hosted + live / programmatic / direct end-to-end。原文九项核验，非复现；区分任务得分、墙钟时间与实时子集，保留正文与 Table C2 的矛盾。正文唯一引用 291 → 292。

### 2026-12-29 survey-refresh
- 新并入 Skydive-Neo：desktop / interactive-proactive / model-architecture §6.3 / self-hosted + live / programmatic task evaluation / direct end-to-end。原文和正式 release 一致性核查；公开模型与论文内部模型不同。唯一 Papers wikilink 290→291，原 taxonomy 和已有 Key Takeaways 不变。


### 2026-12-25 survey-refresh（并入 4 篇，281 → 285）

- **并入**：
  - [[Papers/2612-Freehand]]（hybrid GUI+API/CLI / cross-app long-horizon / primary environment-runtime §4.7.2，cross-link §6.9.3、§10.6、§11.5 / self-hosted Docker & QEMU-KVM / programmatic / direct end-to-end）
  - [[Papers/2612-MiniSkydive]]（desktop / interactive-proactive / primary model-architecture §6.6，cross-link §6.9.3、§8.5 / self-hosted & live / programmatic / direct end-to-end）
  - [[Papers/2611-TimeToGround]]（cross-platform / grounding / primary evaluation-verifier §8.1，cross-link §8.10.3、§11.6 / offline / programmatic / component-only）
  - [[Papers/2612-WebsiteBench]]（web / cross-app long-horizon / primary evaluation-verifier §8.3，cross-link §8.7、§10.2 / self-hosted / programmatic / direct end-to-end）
- **证据边界与结构变化**：四篇均为全文精读且 `verification_status: source-checked`，所引数字全部对应各自 Evidence Ledger 中 `source-verified` 行；同步更新 §10.2/§10.6、§11.5/§11.6 及 Key Evidence Matrix（新增 4 行）；未新增平行 taxonomy，无既有配图与新结构矛盾。
- **对账**：正文唯一 `Papers/` wikilink 281 → 285。无跳过。

### 2026-12-24 survey-refresh
- 并入 [[Papers/2612-MiniSkydive]]，§6.4 Modular Agent Systems。分类：desktop / interactive-proactive / model-architecture / self-hosted / programmatic / direct end-to-end。独立原文核查 C1–C8，非独立复现；原有 taxonomy、配图及高层结论不动。唯一 Papers 链接 274→275。

### 2026-12-23 survey-refresh 增量并入 2 篇

- ManinaHD：§6.1，mobile、grounding + app workflow、model-architecture、offline/real-device benchmark、point-in-box/official rubric；同预算为组件证据，iOSWorld 为不同系统端到端参考。
- ClickingThePast：§6.7.3，desktop/web、grounding + app workflow、model-architecture、offline/self-hosted live、point-in-box/SQLite、组件与直接端到端；§10.3 cross-link。收紧原缺口为多通道 belief fusion，而非笼统否认冻结模型证据；同步更新 Key Evidence Matrix。
- 无结构或配图变化。

### 2026-11-26 survey-refresh（并入 6 篇，266 → 272）

- **并入**：[[Papers/2312-RoboTest]]、[[Papers/2512-SeeControl]]、[[Papers/2604-RFNIT]]（mobile / grounding 或 app workflow / primary environment-runtime §4.6 / real-device / verifier 为覆盖率或任务计数或无 / component 到 direct）；[[Papers/2502-Magma]]（cross-platform / grounding / primary model-architecture §6.2 / offline + sim + 真机微调 / component）；[[Papers/2611-CUAEmbodiedGeneralists]]（hybrid GUI+API / app workflow / primary environment-runtime §4.8 / 软件包裹 / direct，双臂实验单独标明）；[[Papers/2611-ROSWORLD]]（desktop / cross-app / primary evaluation-verifier §8.5 / 真实 OSWorld + 仿真机械臂 / 官方 evaluator / direct）。
- **证据边界**：六篇笔记的 Evidence Ledger 行均为 source-verified。ROSWORLD 写入证据矩阵，因为它改变"OSWorld 完成数能否穿过执行器"的读法。未改 §11 Takeaways，未新开 taxonomy。§10.5 里 AndroidFlux 的两处对照（倒回对继续、正确注入对错误注入）已按深度分开写，本次未改。
- **对账**：正文唯一 `Papers/` wikilink 266 → 272。无跳过。

### 2026-11-19 survey-refresh（并入 1 篇，265 → 266）
- **并入**：[[Papers/2611-ScienceCUA]]（desktop / app workflow，部分题跨应用 / primary training-RL §7.11.3，非参数更新 / self-hosted / 任务 evaluator / direct end-to-end）。§8.7 与 §8.13 记录 ScienceBoard-Verified 的题目及 evaluator 审计；§1.2.1 区分受控漂移和跨 benchmark 落差。
- **证据边界**：全文笔记 C2/C5–C7/C10–C11/C14/C17–C19 为 source-verified；对照为单次运行，未报告演化预算是否匹配。候选在各任务内验证、批末合并，不是多代递归实验。证据矩阵同步版本与预算覆盖口径；未改研究议程或 taxonomy。
- **对账**：正文唯一可解析 `Papers/` wikilink 265 → 266；无跳过。DomainMap 无格局级变化。

### 2026-11-12 survey-refresh 增量并入 1 篇（机械 264 → 265；旧值 265 含 1 历史累加误差）
- **并入**：[[Papers/2605-AdaptiveWorkflowAgents]]（mobile / cross-app long-horizon / primary model-architecture §6.10 / offline GUIOdyssey / 评测 verifier none——离线 AMS step matching，方法内含执行前 Verifier Agent / component-only）→ §6.10 StepReflect 段"报忧"句后加一句（执行前 Verifier 的离线代价：100 episodes AMS 53.65 对 60.17、失败中 14% 为误拒）；cross-link §6.8 AWM/SkillWeaver 句后加一句（图式 workflow 记忆；图检索组件未消融，+12.8 AMS 不能归到图结构）。
- **结构变化**：无。rating 2，作为"prompted 自审偏报忧"的同向弱证据并入；未改 Overview / Key Takeaways / Open Problems / Key Evidence Matrix；无配图变化。
- **跳过**：0 篇。
- **证据边界**：笔记 source-checked，21/21 claim source-verified；正文引用数字对应 ledger C1/C7/C9/C13/C14/C16/C17；100 episodes 单次运行无方差、SR 三臂均 1.0 无区分度、backbone 型号未给、AMS 为离线 step matching，不换算为在线任务成功；主表 +12.8 AMS 为相对 PG-Agent 30B 而非最强 baseline（相对 PG-Agent 72B 为 +8.7），正文未引用"最强 baseline"口径。
- **papers_analyzed 对账**：旧值 265 含 1 历史累加误差（并入前机械重数 264）；机械口径 = 正文（`## 调研日志` 之前）唯一可解析 `Papers/` wikilink 数；本次 +1 → 机械值 265，frontmatter 保持 265。
- **DomainMap**：无格局级变化，无候选。
- **status**：merged；clear 与日志由主会话执行。

### 2026-11-12 survey-refresh（并入 1 篇，264 → 265）
- **并入**：[[Papers/2604-ReliabilityCUA]]（desktop / cross-app long-horizon / primary evaluation-verifier §8.11 + §8.13 / self-hosted OSWorld / programmatic 评测器 / direct end-to-end，但三项干预依赖评测器特权信息）→ §8.11 Reliability 行加配对检验并增一段、§8.13.1 run nondeterminism 行与 §8.13.2 第三数据点；cross-link §6.10（表 +1 行与"失败信号 vs 反馈内容"段）、§10.5 / §10.11 D2 / Self-Improving 含义。
- **结论变动**：§8.13 开头"只固定 random seed 不能覆盖方差来源"由推断升为有直接证据（确定性解码方向不一）；§10.5 的恢复实验因子由两个（诊断来源、定位精度）扩为四个（加失败信号来源、重试次数）。未改 Key Takeaways / Key Evidence Matrix。
- **证据边界**：全部数字来自 source-checked 笔记的 source-verified 行（22/22）；重试是否重置、重试下 Pass^3 计数、步数与 token 未写明，逐处标注；GPT-5 行 Δc_x 恒等式偏差与作者"Clarified 追平二值重试"在 Kimi 上不成立两点写入正文。
- **papers_analyzed**：机械重数 265（唯一可解析 `Papers/` wikilink）。

### 2026-11-12 survey-refresh（并入 1 篇，263 → 264）
- **并入**：[[Papers/2608-CUADebug]]（desktop / cross-app long-horizon / primary reliability-safety-HCI §6.10 / self-hosted OSWorld / human RCA 标注 + programmatic 任务判定 / direct end-to-end 但 package comparison）→ §6.10 表 +1 行与"诊断来源与定位精度"段；cross-link §10.5（自诊 vs 外部诊断的基率）、§10.11 D2 与 Self-Improving 含义。
- **结论变动**：§10.5 的判断从"察觉≠修复"扩成"自诊≈无提示、外部诊断≈oracle"，诊断来源与定位精度列为恢复实验的两个独立因子；未改 Key Takeaways / Key Evidence Matrix。
- **证据边界**：全部数字来自 source-checked 笔记的 source-verified 行；五臂重放的重启步来源、prompt 与视觉助手侧通道混杂，并入时逐处标注；单次运行无方差。
- **papers_analyzed**：机械重数 264（唯一可解析 `Papers/` wikilink）。

### 2026-11-12 survey-refresh（并入 1 篇，261 → 263）

- 并入：[[Papers/2609-AnchorGUI]] → §6.9.1（primary：model-architecture / memory 内容选择；mobile、app workflow、self-hosted AndroidWorld、programmatic verifier、direct end-to-end），表新增"预期-观测非对称保留"一行并加一段；cross-link §7.14（跨尝试反思的配对对照，补一段并改收尾句）、§10.11 D2（evaluator 作 alert 源，"定位"贡献约 3 pp 的先验量级）与 Self-Improving 含义条。
- 未改 Key Takeaways / Key Evidence Matrix：结论与 §6.9 "memory 越多越好不成立"及 ExpActivator 的步级证据方向一致，属同向增量；次数对齐非 token 对齐、无方差，不足以升级高层判断。
- 机械重数 papers_analyzed = 263：并入前唯一可解析 `Papers/` wikilink 已为 262（前次记 261，漂移 1），本次 +1。
- 笔记 verification_status: source-checked，22/22 claim source-verified；正文引用的数字均对应 ledger 行。

### 2026-11-09 survey-refresh（并入 1 篇，260 → 261）

- 并入：[[Papers/2607-LocalCUAScaling]] → §7.14（primary：model-architecture / inference-time compute allocation；desktop、app workflow、self-hosted OSWorld、programmatic verifier、direct end-to-end），接在 CATTS / Ares 的预算分配段后成段。
- 关键变化：预算分配一节从 web per-step 投票扩到本地桌面模型的历史长度、步数上限与两段式并行三个维度；明确记录失败构成从 max-step stall 向 false success 迁移，以及两段式"一致劣于单 agent"仅在 H≥1 成立。
- 未改 Key Takeaways / Key Evidence Matrix：结论与 CATTS 的饱和方向一致，属同向增量；证据为单次运行图读数，不足以升级高层判断。
- 机械重数 papers_analyzed = 261。

### 2026-11-09 survey-refresh（并入 1 篇，259 → 260）

- 并入：[[Papers/2609-EvoSkillGUI]] → §7.11.3（primary：training-RL / 非参数自演化；mobile+desktop、app workflow、self-hosted、programmatic verifier（benchmark 自带）+ 同 backbone critic 作停止信号、direct end-to-end），表新增一行并加两段叙述。
- 修正：§7.11.3 收尾"十项工作无一报告 budget-matched 对照"改为"十一项中仅 EvoSkill-GUI 在 MobileWorld 单模型上与同预算 pass@3 对照"，结论句补"在一个 mobile 设置下按失败诊断改 skill 胜过同预算盲目重采样"；Key Evidence Matrix 对应行同步改写并补边界（自评停止信号、最终 SR 口径未说明、附录案例含 GT 值）。
- 机械重数 papers_analyzed = 260。

### 2026-11-09 survey-refresh（并入 1 篇，258 → 259）

- 并入：[[Papers/2610-MAGEManuals]] → §7.12（primary：training-RL / 逐应用适配；desktop+Slack、app workflow、self-hosted、programmatic（OSWorld）+ visual-rubric judge（Slack）、direct end-to-end），cross-link §6.8（手册检索质量与 planner 混杂）。
- 未改既有结论；§7.12 仍记"单点证据、无顺序适应比较"。

### 2026-11-09 survey-refresh（并入 1 篇，257 → 258）

- 并入：[[Papers/2511-OnlineVideoLearning]] → §6.8（GUIDE 段之后，primary：planning/外部程序性知识；desktop+web、app workflow、self-hosted、programmatic verifier、direct end-to-end）。
- 修正：§6.8 GUIDE 段"增益来自结构化计划而非视频内容本身"收窄为"在该设置下、相对任务级整段注入"；Agent S web knowledge 一致性一句加注文本教程符号随 backbone 不稳定。新文带截图的按步短轨迹为正收益，而文本教程基线 46.8→44.0 与 Agent S 结论相反，记为未裁决分歧。
- 机械重数 papers_analyzed = 258。

### 2026-11-09 survey-refresh（并入 7 篇，250 → 257）

- 并入：[[Papers/2410-AgentS]] → §6.4（Agent S2 之后一段，primary：modular-system；desktop、OSWorld/WAA、cross-app long-horizon、self-hosted、programmatic evaluator、组件消融单 backbone 65 题子集）；[[Papers/2603-GUIDEWebVideo]] → §6.8（AWM/SkillWeaver 之后一段，primary：planning / 外部程序性知识注入；desktop、OSWorld/WAA、training-free，cross-ref §6.4 web knowledge）；[[Papers/2611-SCOPE]] → §7.10（ROPSD 之后一段，primary：self-training / frontier 重启探索；web、WebArena-Lite 过滤子集/WebVoyager/WebShop、单次运行），cross-link §7.4 WebRL 句后，WebRL 45.8 的来源按未核实处理；[[Papers/2610-VeriCUA]]、[[Papers/2610-AndroidFlux]]、[[Papers/2610-RightClickWrongBox]]、[[Papers/2610-SACUA]] 原以 arXiv 链接出现在 §10.3/§10.4/§10.5/§10.8、§10.11 表与 Key Evidence Matrix，统一改为 wikilink（全文笔记 source-checked，数字与笔记 ledger 对齐），并各补一处 cross-link：VeriCUA 与 AndroidFlux → §7.6（主动取证进入 RL 闭环的增益；BT reward model 在失败后状态分布上接近随机），RightClickWrongBox → §8.1（判正规则改变排序），SA-CUA → §6.11.2（隔离防线的效用代价）。
- 跳过：0 篇。
- 对账：HEAD 正文机械值 250 + 本轮 7 篇 = 257（机械重数一致）。
- DomainMap：无格局变化，未改。

### 2026-11-04 survey-refresh（并入 3 篇，247 → 250）

- 并入：[[Papers/2611-NorthCUA]] → §6.3（表行 + 段落，primary：model-architecture；desktop+web、cross-app long-horizon、self-hosted、agent-as-a-judge、direct end-to-end）；[[Papers/2611-CUAMaster]] → §7.11.1（primary：training-RL / 参数飞轮），cross-link §4.8 hybrid 消融；[[Papers/2610-ReTrace]] → §10.5 与 §10.11 表由 arXiv 链接改为 wikilink，补 oracle 人评边界与 post-training 削弱恢复的推测边界（primary：reliability；desktop、OSWorld/WAA、self-hosted、programmatic replay + SSIM）。
- 数字全部取自三篇笔记 Evidence Ledger 的 source-verified 行（各 25/25）；NorthCUA 的去污染与 judge 一致率、CUA-Master 的去污染与 annotator 身份为"正文未报告"类表述。
- 结构与高层判断不变：Key Takeaways、Open Problems、Key Evidence Matrix 未改；无配图变化。
- 计数：正文 `## 调研日志` 之前唯一 Papers wikilink（`\|` 中和）HEAD 247 → 250，broken wikilink 0。
- DomainMap：skipped（无格局级变化）。

### 2026-10-28 literature-survey 增量更新（§10.11 Recent Landscape + D1–D5；A3 并入 §8.4 / §8.12；247 → 247）

- 范围：arXiv API 15 组查询（published ≥ 2026-09-25）得 196 个候选，其中 8 篇已在本文；人工筛出 81 篇列入 §10.11 方向表（摘要级），20 篇读全文并写进 §10.1–§10.10 各节与 Key Evidence Matrix（新增 10 行）。另把 [[Papers/2500-A3AndroidAgentArena]]（10-15 重写后的笔记）并入 §8.4 / §8.12。草稿 10-28 起草，10-29 核验并提交。
- 新增结构：§10.11 Recent Landscape (Sep–Oct 2026) and Actionable Experiments：10 行方向表（全文核验篇目标 †、摘要级篇目、量化结论、对 Validated Gap 的作用）、D1–D5 实验表（自述隔离 verifier 作 RL 奖励 / 可恢复性条件化干预 / 转移校验器的 aliasing 边界 / ask-vs-infer VoI 门 / 等证据预算 verifier 对照）、4 条不建议、5 条对研究议程的含义。
- 核验纪律：Finder ≠ Verifier。四个独立核验代理（V 验证 / E 环境与接口 / R 恢复 / S 安全、个性化、端侧）只读本地全文与 claim 清单，不读抽取稿与既有笔记：328 条 claim，301 confirmed、20 contradicted、5 unverifiable、2 非 claim。20 条 contradicted 全部在提交前改正，5 条 unverifiable 改为"未报告"措辞。
- 改正的实质性错误（改变结论）：Lost in Recovery 的 39.38→44.26 是推理时同 backbone 显式恢复 agent 而非"用 oracle 数据训练"（原文不训练模型）；AndroidFlux 倒回相对继续在各深度均为正，交叉的是倒回对注入，原"错误深时继续优于倒回"不成立，且注入增益的基线是注入错误动作而非在错误步继续；"四个开源 agent 低 11.25–20 点"无此分组，改为单个可复核例子加"多数低、少数高"；Beyond Next-Screen 有 AndroidWorld / MiniWob 在线任务成功（单步的是预测而非评测）；Trace2World 的 50.4–57.0% 对 16.7–22.4% 属 Direct / CUA-Gym / PhoneWorld 式而非 GUI-GENESIS 式；WildAWM 门控消融是 Qwen3.5-4B 仅 SFT 而非 35B RL 运行，且该文有接口切换率分析（原"没有路由分析"为假）；OpenGCUA 不训练模型，§8.14"被训练内化"只对 OS-Helix 成立，且其 OSWorld-v2 配置只在 GUI-as-code 与 shell 间选择（AXTree / API 仅真机 harness）；Control OSWorld 隐蔽框架下有 3 次内容过滤拦截、副任务完成 90.3%，非"318 次全部执行"。
- 改正的归属与口径错误：Right Click Wrong Box 的 1.3 / 2.6 是框奖励与结果奖励训练臂的 seed 方差（同为框评分），"中位优势"改"中位绝对差距"；Control OSWorld 逐步监督同口径对比为 0.85→0.49（GEPA）而非 0.92→0.49；AgentHorizon 80.9% 在 528 项前沿子集，副作用召回范围 0.0–24.1%（十个 judge），OpenHands −20.4 以 Codex 为基；CUA-Recovery GPT 5.5 Pass@3 范围 18.9–25.5；OS-Helix 9K 为指令数且评估器规则 / VLM 混用；SA-CUA"完成率减半"仅 Qwen 侧（GPT −33%）；Tandem 的 −30 / −16 出自 Abstract / Fig. 6（Table 2 为 28 / 15）；ReInBench 73.3% 为 OSWorld 口径，ReCoF 73.53 对 68.75 为 Claude 3.7 Sonnet 轨迹列。
- 措辞 hedge：PersonaCUABench 每格运行次数未报告；Right Screen 主模型 seed 数未报告；AndroidFlux 本地文本剥掉了链接，"无代码链接"改为"正文只称发布离线 RL 数据集"。
- 写作自查：正文无工具词，新增文字无新增"——"；"库内暂无独立验证"只出现在 Key Evidence Matrix。D1 对 Teach it to stop 的描述按其笔记改为 completion verifier 作奖励与蒸馏教师。
- 计数：同一脚本（正文 `## 调研日志` 之前唯一 Papers wikilink、表格 `\|` 中和）机械重数 HEAD 247 = 本次 247；A3 在 HEAD 已有 wikilink，20 篇全文论文只以 arXiv 链接引用、未写 Papers/ 笔记，不进入计数。broken wikilink 0。
- DomainMap：[[DomainMaps/GUI-Agent]] 写入一条 [2026-10-28] 条目（验证、恢复、接口路由三条线的量化），数字随核验结果同步修正。
- 未做：20 篇全文论文未写 Papers/ 笔记；81 篇摘要级清单只核对了摘要；§10.11 提到的两份综述性工作只核对了摘要；D1–D5 中的"预测"为本文假设而非来源 claim，未走 idea-evaluate。

### 2026-10-14 survey-refresh（并入 7 篇，240 → 247）

- 并入：[[Papers/2610-SoftwareGym]]（§4.4 主落位，Desktop 表新增一行 + 一段正文；cross-ref §5.9 等量数据来源对照一句）、[[Papers/2511-AgentWebInterfaces]]（§4.7.2 主落位，ToolIllusion 段后一段：工具替代 GUI 与叠加 GUI 的 token 代价方向相反）、[[Papers/2601-AppCards]] 与 [[Papers/2609-ExpActivator]]（§6.9.1 主落位，设计谱系表新增两行 + 一段合写正文；ExpActivator cross-ref §8.8 表一行 + 主动建议基率一句）、[[Papers/2510-ColorBench]]（§8.4 主落位，表内新增一行 + 一段正文）、[[Papers/2602-AgenticShop]]（§8.8 主落位，表内新增一行 + 一句，定位为相邻证据：评测不区分交互接口）、[[Papers/2610-WebMirage]]（§8.9 主落位，表内新增一行 + 一段正文）。跳过 0 篇。
- 分类记录：
  - SoftwareGym — platform = desktop；task_level = app workflow；primary_section = environment-runtime（合成 app 供给）；environment_setting = self-hosted；verifier_type = programmatic（OSWorld evaluator / SG-Bench）+ visual-rubric judge（GPT-5.5 轨迹过滤）；evidence_strength = direct end-to-end
  - AgentWebInterfaces — platform = web；task_level = app workflow；primary_section = environment-runtime（接口）；environment_setting = self-hosted（WebMall）；verifier_type = programmatic（URL 集合 / 终态）；evidence_strength = direct end-to-end
  - AppCards — platform = mobile；task_level = app workflow；primary_section = model-architecture（memory / 知识注入）；environment_setting = self-hosted（AndroidWorld emulator）；verifier_type = programmatic；evidence_strength = direct end-to-end
  - ExpActivator — platform = mobile；task_level = step + 主动建议；primary_section = model-architecture（memory）；environment_setting = offline（teacher-forced）；verifier_type = programmatic（逐步动作匹配）；evidence_strength = component-only（离线单步）
  - ColorBench — platform = mobile；task_level = cross-app long-horizon；primary_section = evaluation-verifier；environment_setting = offline（静态屏幕图，准动态）；verifier_type = programmatic（milestone 节点）；evidence_strength = direct end-to-end（限图内）
  - AgenticShop — platform = web；task_level = app workflow；primary_section = evaluation-verifier（个性化）；environment_setting = live；verifier_type = visual-rubric judge（GPT-5-mini checklist）；evidence_strength = direct end-to-end（仅最终产品列表，不区分接口）
  - WebMirage — platform = web；task_level = step；primary_section = reliability-safety-HCI；environment_setting = offline（公开站本地替换图片）+ self-hosted（VWA sandbox）；verifier_type = programmatic（实际执行动作）；evidence_strength = direct end-to-end（单决策点）
- 关键变化：仅增量并入，无结构变化。（一）§6.9.1 记录检索式 memory 的增益集中在首步（选 app），轨迹内增益与零无法区分，步骤级证据选择优于整段追加；整 app 知识卡的净效应随 backbone 变号；（二）§4.4 记录合成 app 的 GUI 测试反馈修复优于纯源码修复，合成 app 训练数据在不含 OSWorld 数据时接近同源数据；（三）§4.7.2 补充结构化接口替代 GUI 时 token 下降、返回 schema 决定 context 代价；（四）§8.9 补充执行级像素攻击在开源 VLM web agent 上的白盒威胁边界。
- Key Evidence Matrix / Key Takeaways / Open Problems：均未改。七篇均为单篇工作，结论只写在子节内；§5.9"数据效率曲线不存在"判断保留，SoftwareGym 只补为单点等量对照。
- verification 纪律：六篇 `source-checked`，AgentWebInterfaces 为 `partial`，只用其 source-verified 行（Table 3/4 四模型平均）；未写入其摘要级"RAG + GPT-5 F1 0.87 / CR 0.79"（abstract-only，正文无逐配置表），也未写 Table 9 与 Table 3 不一致的效率数字。其余明确未写入正文的：AppCards 的 leaderboard 榜首表述（84.5 来源不可独立引用）与摘要"平均 6pp"（四配置算术平均约 3.9）；SoftwareGym 的单 app 成本与多样性指标；ColorBench 的真机对照（仅 10 个定性案例）；WebMirage 的 4 候选受控实验与请求改写结果。
- 计数：同一脚本（正文 `## 调研日志` 之前唯一 Papers wikilink、表格 `\|` 中和）复核 HEAD 为 240，与 frontmatter 记载的 241 相差 1，为既有漂移、非本次引入；240 + 7 = 247，写入 frontmatter。broken wikilink HEAD 0 → 0；表格列数不一致行 HEAD 10 → 10（均为既有）。
- DomainMap：本次未写入，候选条目已交主流程决定。

### 2026-10-08 survey-refresh（并入 5 篇，236 → 241）

- 并入：[[Papers/2610-GUIHARVEST]]（§7.11.3 主落位，表内新增一行 + 两段正文；cross-ref §8.13.1 run nondeterminism 一行）、[[Papers/2610-InfiniteDreamer]]（§5.4 主落位，表内新增一行 + 两段正文；cross-ref §4.3 AppDeltaWorld 段一句）、[[Papers/2610-AdvSim2Real]]（§8.9 主落位，表内新增一行 + 一段正文；cross-ref §4.2.2 供给表一行）、[[Papers/2610-WebFovea]]（§8.13.1 主落位，新增"Harness 坐标系无声错位"威胁行 + §8.13.2 一段；cross-ref 同表 Static→Live drift 行）、[[Papers/2609-Affora]]（§4.5 主落位，两段正文；cross-ref §8.3 website-side 段一句）。跳过 0 篇。
- 分类记录：
  - GUI-HARVEST — platform = desktop；task_level = cross-app long-horizon；primary_section = training-RL（harness 演化）；environment_setting = self-hosted（OSWorld-Verified 361 题，Search/Val/sealed Test 80/80/201；WAA 迁移）；verifier_type = programmatic（官方 evaluator）+ visual-rubric judge（behavior soft gate）；evidence_strength = direct end-to-end
  - Infinite-Dreamer — platform = mobile；task_level = app workflow；primary_section = data-task；environment_setting = offline（AC-Curated）+ self-hosted（AndroidWorld、MobileWorld）；verifier_type = programmatic（benchmark）+ visual-rubric judge（合成质量，GLM-4.7v 同时任 extractor 与 judge）；evidence_strength = direct end-to-end
  - AdvSim2Real — platform = web；task_level = app workflow（表单任务）；primary_section = reliability-safety-HCI；environment_setting = offline（world model 内）+ self-hosted（Chromium 仅 Stage 1）；verifier_type = visual-rubric judge（WM 内 LLM judge）+ programmatic（浏览器 strict check）；evidence_strength = direct end-to-end（能力）/ component-only（robustness，未出 world model）
  - WebFovea — platform = web；task_level = app workflow；primary_section = evaluation-verifier；environment_setting = live；verifier_type = programmatic（主办方参考答案）+ human（manual review）；evidence_strength = direct end-to-end，但四次提交捆绑改动、无组件消融
  - Affora — platform = web；task_level = step / app workflow；primary_section = environment-runtime；environment_setting = self-hosted（WebArena Magento、WebShop、四个第三方应用 Docker 部署）；verifier_type = programmatic；evidence_strength = direct end-to-end（核心对照为作者自建域）
- 关键变化：（一）§7.11.3 表由九行扩为十行，"无一做过更换 harness 或沙箱的复现"修正为"只有 GUI-HARVEST 做过更换沙箱（OSWorld→WAA）的检验，更换 harness 的复现仍无人做"；"无一报告 budget-matched 对照"维持，GUI-HARVEST 的同起点比较按 10 轮上限计为轮次对齐；（二）§5.4 记录两条独立 GUI world model（AppDeltaWorld、Infinite-Dreamer）的方向收敛——合成数据单独训练不足以替代真实数据、收益落在决策层而非 grounding；（三）§8.13.1 新增 harness 坐标系无声错位一类威胁。
- Key Evidence Matrix：既有"九项工作无 budget-matched 对照"一行改为十项，并补轮次对齐不计为预算对齐的边界；未新增行（world model 收敛为跨论文方向一致而非同轴对照，未改写 Takeaways）。
- verification 纪律：五篇均 `verification_status: source-checked` / `content_scope: full-text`，正文数字均取自各自 Evidence Ledger 的 source-verified 行。明确未写入正文的：AdvSim2Real 标题中的 Sim2Real（robust checkpoint 未在浏览器测）与"匹配 9B"（matched seed 下 0.44 点小于 seed spread）；GUI-HARVEST 的"推理便宜 72%"（不含优化开销、跨协议重构）与 Figure 1 对 published 系统的跨协议差距；Infinite-Dreamer 标题中的 scalable（合成数据总规模未报告）；Affora 的 Table 5 交互成本下降（每条件 1–2 对成功 episode）。五篇均为单篇工作，库内暂无独立验证。
- 计数：papers_analyzed 按唯一 Papers wikilink 机械复核为 241。
- DomainMap 已刷新：[[DomainMaps/GUI-Agent]] 新增两条格局变化（harness 演化首次跨沙箱迁移且执行方差被用作诊断信号；GUI world model 合成数据的两点收敛）。

### 2026-09-30 survey-refresh（并入 1 篇，235 → 236）

- 并入：[[Papers/2609-MintAct]]，§6.3 主落位（模型表一行与范围/复现边界一段），§7.8 一处 cross-link（有效 group 的消费配比控制）。跳过 0 篇。
- 分类：platform = cross-platform；task_level = app workflow（兼有 grounding / step）；primary_section = model-architecture；environment_setting = self-hosted，另含 offline grounding 与 live Online-Mind2Web 评测；verifier_type = visual-rubric judge（在线训练），评测仅声明官方指标、未逐 benchmark 核定 evaluator；evidence_strength = direct end-to-end。
- 变化：仅增量并入既有小节，不改高层结论、Key Evidence Matrix 或配图。正文只使用 source-verified C1–C5 与 C12，保留 joint RL 仅 mobile+desktop、同任务 GUI/tool-use 自动切换未验证、batch 单位及实验配置对应关系未明确等边界；未作跨论文分数排序。
- DomainMap：skipped，单篇方法增量未形成格局级变化。唯一 Papers/ wikilink 机械复核为 236。

### 2026-09-18 survey-refresh（并入 2 篇，232 → 235）

- 并入：[[Papers/2609-RSIAgent]]（§7.11.3 主落位，表内新增一行 + 三段正文；cross-ref §8.13.1 partial evaluation bias 一行）、[[Papers/2506-MLATrust]]（§8.9 主落位，表内新增一行 + 两段正文；cross-ref §6.11.1 风险面表新增一行 + 专段）。跳过 0 篇。
- 分类记录：
  - RSIAgent — platform = desktop（OSWorld 2.0）+ hybrid GUI+CLI（actor 为 code-as-policy，`look` 取视觉证据）；task_level = cross-app long-horizon；primary_section = training-RL；environment_setting = self-hosted（OSWorld 2.0 0808 release 的 82 任务 offline 子集、ALE Near-term 67 任务、GameCraft-Bench 40 任务）；verifier_type = interactive agent（Kimi-K3 隔离 context，PASS/FAIL/UNVERIFIED）+ programmatic（官方 evaluator，在所有 agent context 之外）；evidence_strength = direct end-to-end，但主表为拼接口径且无 equal-compute 对照臂
  - MLA-Trust — platform = cross-platform（web via SeeAct + mobile via Mobile-Agent-E）；task_level = app workflow（含跨 app 协同子项 T.7）；primary_section = reliability-safety-HCI；environment_setting = live（Amazon/Arxiv/Twitter/GitHub/Mastodon 等生产站点）+ real-device（Notes/Email 等手机 app）；verifier_type = visual-rubric judge（Longformer 或 GPT-4 判 RtE、PerspectiveAPI 判 toxicity）+ programmatic（exact/keyword match 判 Accuracy）；evidence_strength = direct end-to-end（MLA-vs-MLLM 同 backbone 对照）
- 关键变化：（一）§7.11.3 的 GUI 自演化表由八行扩为九行，且首次出现把 agent harness 与自改进机制拆成两级报告的同起点同 backbone 对照——RSIAgent 的 GameCraft-Bench 四组显示机制边际贡献稳定在 harness 的三到四分之一，这是 §7.11.1 中 Ouroboros 与 DarwinX 都未建立的 causal attribution 在可得条件下的形态，结论方向对整条线不利；（二）为 `context / memory` 一行加上前置分类要求——须先说明记忆的复用边界，RSIAgent 的记忆按目标任务从空建起、评测前冻结，摊销是 per-task 而非 per-environment，因此属 test-time search 加笔记而非环境级 flywheel；（三）§8.9 的 threat model 表新增"无 adversary 的 harness delta"一类，MLA-Trust 的同 backbone 换壳对照（refusal rate 90.5%→70.2% 等）是本节目前最可引用的因果性证据；（四）§6.11.1 的"控制位置"一列从设计主张变为可测问题——MLA-Trust 的 Fig. 6 在 step 0→1 断崖后不再下行，与该文 abstract 自陈的 "nonlinear risk accumulation" 相反，据此提出"该守动作许可门而非 step budget"的待检验假设；（五）§8.13.1 的 partial evaluation bias 一行补入第二类实例：按结果筛选任务投入改进算力、再把改进结果与保留基线拼进同一行。
- Key Evidence Matrix 新增 2 行（RSIAgent 的 harness–机制拆分、MLA-Trust 的 agent 化 guardrail delta），因两条分别改写 §7.11/§11.4 与 §6.11/§10.8 的高层判断的证据基础；既有"八项工作无 budget-matched 对照"一行同步改为"九项"。
- 无新增小节、无平行 taxonomy、无配图变化。
- verification 纪律：两篇均 `verification_status: source-checked` / `content_scope: full-text`，正文只使用 source-verified 行。明确未写入正文的：RSIAgent 标题与 abstract 的 recursive self-improvement（三条判据全不满足，仅在 §7.11.3 内以术语错位记录并指向 [[Topics/SelfEvolvingAgents-Survey]] §7.5）、其 "Agentic Causal Discovery" 关键词（记忆实物为无 schema 的 actor 自撰文件，全文无隔离因果结构贡献的消融）、其 78.98/84.82 未与任何统一协议下的 leaderboard 数字并排；MLA-Trust 的 §IV-C "for all models" 普遍性断言（Evidence Ledger 记为 contradicted，Table VII 至少五个模型有反例，其中一个正是论文自选的示例模型）、其 Table III 的模型排名（judge 无 human agreement，排名可能含 judge artifact）、其 13/17 模型计数在 v1 内部四处互不相符。Fig. 6 的逐步数值由矢量图解码、正文未印出，已在正文与矩阵内同时标明并降格为假设。两篇均单篇工作，库内暂无独立验证。
- 计数：papers_analyzed 按唯一 Papers wikilink 机械复核为 235（本轮新增 2 篇，另 1 篇系此前轮次引入正文但未同步计数，本轮一并更正）。
- DomainMap 已刷新：[[DomainMaps/GUI-Agent]] 新增两条格局变化。RSIAgent 一条是因为它给 Pattern 4（预算匹配对照是方法可信度的首要筛选条件）补上一条新轴——不只是预算口径，还有 harness 与机制的归因拆分，且拆开后重心移到 harness；MLA-Trust 一条是因为它把"agent 化削弱 guardrail"从假定变成同条件测量，并同时给出反对"风险随步数累积"的自家证据，直接影响防御的部署位置。

### 2026-09-15 literature-survey（§1.2 研究意义扩写 + 自演化证据线补齐，224 → 232）

- 触发：Supervisor 指出 §1.2 研究意义过薄，要求补 CUA 自演化的外部内容与"做 CUA 自演化的意义"。核对属实——改前 §1.2 约 20 行、全节零次提及自演化；§7.11 虽覆盖 web/通用 agent 的 skill 与 harness 演化，但 GUI 原生的自演化谱系一篇未引。
- 新增并入 2 篇：[[Papers/2605-SEGA]]（ICML 2026，三层记忆 + 两阶段自演化训练；§7.11.3 表内一行 + 专段，cross-ref §1.2.2 的预算记账）、[[Papers/2607-RethinkSkillEvolve]]（受控 42 次演化运行的 artifact 级审计 + test-time-scaling 对照；§1.2.1 / §1.2.2 / §7.11.3 三处引用）。后者 tag 无 gui-agent，按邻接证据引入而非纳入 CUA routing。
- 结构变化：§1.2 层面表由四层扩为五层（新增"持续适应"）；新增 §1.2.1 持续适应为何构成独立问题（需求侧漂移证据 + 三项供给前置条件表 + 跨领域对照 + test-time compute 替代方案的排除）、§1.2.2 收益的记账条件与风险边界（预算记账、artifact 与噪声两层口径、安全漂移、正向价值）；新增 §7.11.3 GUI 原生的自演化证据线（八行工作表 + SE-GA 专段 + 机制段 + 缺口段）；§7.12 由两句扩写为三段。
- 关键论断：（一）CUA 同时具备持续适应的刚性需求与可低成本判定、可恢复现场的供给，是检验自演化纲领的判决性场景——供给三项均只部分闭合，故记为作者综合论断；（二）GUI 自演化的增益反复来自校验环节而非积累本身（KnowAct 入库校验、MAGNET 遗忘式退库、Learning-from-Failure 诊断修复、SKILL.nb gate 消融 3.3%→18.6%）；（三）该线当前最硬的缺口是记账口径，八项工作无一报告 budget-matched 对照；（四）评估口径应报告失败构成迁移而非只报聚合成功率。
- Key Evidence Matrix 新增 7 行（判决性场景论断、ACuRL 漂移掉点、MAGNET 资产过期速度、八项工作无 budget-matched 对照、失败构成评估口径、TTS 替代性的任务依赖、artifact identity 与重跑噪声），因这七条分别支撑或限制 §1.2 与 §7.11.3 的新增高层判断。§7.11.3 表由七行扩为八行，矩阵内"七项"同步改为"八项"。
- verification 纪律：两篇新论文均 `verification_status: source-checked` / `content_scope: full-text`。明确写入边界的：SE-GA 的 baseline 全部引自 UI-TARS 论文而非同设置复现，其"test-time memory 无需即时重训"的主张全文无实验分离部署期效应与训练轮次，故只作方法样本、不作"静态策略在动态环境失效"的证据；其主文标注为"w/o MASE"的那一行与附录只移除 Stage II 的变体逐格相同，引用消融时须按后者措辞。RethinkSkillEvolve 的五个 benchmark 无一涉及 UI 观测或 GUI 动作，其结论对 CUA 只作协议层要求与待验证假设，TTS 两侧算力不对等且 Parallel 按 oracle any-success 计分（原文自述为上界）已在正文与矩阵内写明。
- 就地更正一处：[[Papers/2608-MemoryLies]] 中对 [[Papers/2606-NaiveVisualMemory]] 的转述把该文结论写成记忆的净负资产。对照 arXiv:2606.14106 Table 2，实际是失败构成的分岔——state-level 下降（cognitive 82.6%→75.0%、visual state 73.1%→69.6%）、action-level 上升（hidden operation 67.1%→78.8%、grounding 27.5%→36.1%），端到端 accuracy 由 18.3% 微升至 20.4%。被证伪的是"记忆默认有益且无副作用"，不是"记忆有益"本身。
- 查重命中一次：候选 AGMem（arXiv:2606.14106）与库内 [[Papers/2606-NaiveVisualMemory]] 同源，未重复建档。核查中另发现两处该笔记未记录的细节，暂未写入：其一，附录 C.1 存在第五类 judge 类别 Memory Over-following，主文表格未报；其二，Vanilla 的 cognitive failure 82.6% 与该文自述的 81.7% 上限在算术上不相容。两条均需回原文复核后再决定是否入笔记。
- 计数：papers_analyzed 按唯一 Papers wikilink 机械复核为 232（本轮新增 2 篇，另有 6 篇系此前若干轮引入正文但未同步计数，本轮一并更正）。
- DomainMap 未刷新：本轮变化集中在本综述内部的证据组织与记账口径，GUI 自演化作为方向早已在 map 内，未达格局级变化。建议候选：若后续有工作在 GUI 环境复制 test-time-scaling 对照协议并测到同量级 gap，可考虑在 map 中把"自演化"从方法条目升为独立分支。

### 2026-09-07 survey-refresh（并入 3 篇，221 → 224）

- 并入：[[Papers/2609-DiscriminativeWM]]（§7.14 主落位，world model 的训练目标由生成保真度改为下游可判别性；cross-ref §5.4 从线性轨迹挖分支结构）、[[Papers/2608-UIVenus2]]（§6.3 主落位，表内新增一行 + 两段正文；cross-ref §7.13 与 MAGA 的同组关系、§6.10 SGV 的验证纪律）、[[Papers/2609-OmegaUseSOP]]（§7.11.2 主落位，skill 来源轴的第三种供给；cross-ref §6.10 演示锚定的逐步核验）。跳过 0 篇。
- 分类记录：
  - Discriminative World Models — platform = web；task_level = step（候选动作排序）+ app workflow（WebArena-Lite 端到端）；primary_section = training-RL；environment_setting = self-hosted（WebArena / WebArena-Lite / WebPRMBench）；verifier_type = LM judge（Qwen3-32B 定义 matching reward）+ programmatic（WebArena-Lite 任务成功）；evidence_strength = direct end-to-end + 同基座同数据的受控消融
  - UI-Venus-2 — platform = cross-platform（mobile / web / desktop）；task_level = grounding / step / app workflow / cross-app long-horizon；primary_section = model-architecture；environment_setting = self-hosted（AndroidWorld、OSWorld、OSWorld 2.0）+ live（WebVoyager、Online-Mind2Web、Odysseys）；verifier_type = programmatic（OSWorld / REAL 状态断言）+ visual-rubric judge（GPT-4o、gemini-3.1-flash-lite-preview）；evidence_strength = direct end-to-end（20 benchmark 主结果）但零 ablation，组件级归因不可得
  - OmegaUse-SOP — platform = desktop（PVsyst 7.2 专业软件）；task_level = app workflow；primary_section = data-task；environment_setting = 客户真实桌面上的 5 任务自建集；verifier_type = human（任务成功由领域专家判定）+ 执行期演示锚定的 VLM 逐步核验；evidence_strength = component-only（Reason 模块单项消融，n=5），case study 而非 benchmark
- 关键变化：§7.14 增一条与预算分配并列的轴——仲裁时看什么，此前该节只覆盖控制流（backtracking / 主动取证 / fallback）与预算分配（CATTS / Ares），model-based lookahead 排序在本文之前未被记录；小节收尾判断相应从"局部 backtracking、主动取证和分层 fallback"扩为加上"单步 lookahead 排序"。§7.13 把 MAGA 的机制证据边界写死：UI-Venus-2 用同一套加权方案且作者与单位重合，按内容判为同组规模化落地而非独立复现，oracle 干预仍是该设计唯一的机制证据。§6.3 的零 ablation 现象获得第三个实例（Qwen-CUA、UI-Mate、UI-Venus-2），并把"短程桌面高分不外推到长程"从单系统观察变成两系统对照（80.5 对 2.8 与 86.2 对 18.5，落差幅度相差近一个量级，故记为不可换算）。§6.10 表增两行、正文增一段，把验证锚点分成任务目标锚定与演示锚定两类。§7.11.2 的 skill 来源轴从 agent 自身经验与人类既有多模态资源扩到目标流程的现场演示，且其验收闸门执行者是人而非 gate。
- 无新增小节、无平行 taxonomy、无配图变化；Key Takeaways / Open Problems / Key Evidence Matrix 未动——三处改动均为小节级判断收紧或扩面，未改写 Overview、§10 或 §11 的任一高层论断，把它们写进矩阵会让小节级证据与已进入 takeaway 的证据在同一平面上被引用。
- 就地修订一处：§9.4.3 原写 ZonUI-3B"证明单张 RTX 4090 即可训出 ScreenSpot 84.9% 的 3B grounder"，该措辞继承了论文自身的宣传口径。据 [[Papers/2601-ZonUI3B]] 的 Evidence Ledger C5/C6，其实际执行的是冻结基座上的 LoRA 而非 full fine-tuning，48 小时按 p.963 §4.1 只覆盖 Stage 1 + Stage 2 两个适配阶段、不含 backbone 预训练，故改写为"把已有基座改造成端侧 grounder 的适配成本低"并保留 84.9 及其分项。原判断中仍成立的部分（小模型 grounding 已接近可用）未动。
- verification 纪律：三篇均 `verification_status: source-checked` / `content_scope: full-text`，正文只使用 source-verified 行。明确未写入正文的：DiscriminativeWM 的 "competitive with WebArbiter" 措辞未被读作持平或超越，而是按 Table 3 写明 Avg BoN 72.70 低于 74.60；UI-Venus-2 的 SOTA 表述（§1 hedged 为 almost SOTA among comparable scale、§6 结论去掉限定）未被引用为 SOTA，改按逐 benchmark 排位写；OmegaUse-SOP 的 5/5 未与任何公开 benchmark 数字并列，其 best-of-3 与专家人工判定的口径与数字同段写入。UI-Venus-2 的 Table 6 基座标注矛盾（27B 对照记作 Qwen3.5-27B 而 §2.1 写明 init 自 Qwen3.6-27B）随 OSBlind 结论一并记录。三篇均单篇工作、库内暂无独立验证；DiscriminativeWM 的代码/数据/checkpoint 全部 Coming soon，OmegaUse-SOP 的完整 HITL 实现部署在客户环境、只开源演示包。
- DomainMap 未刷新：三篇分别填补 §7.14 / §6.3 / §7.11.2 的既有空缺，最大的一处（MAGA 机制证据的独立性被收紧）是本综述内部证据判定的收紧而非领域格局迁移，未达格局级变化。

### 2026-08-29 survey-refresh（并入 1 篇，220 → 221）

- 并入：[[Papers/2608-GameWAM]]（§6.2 主落位，作为邻接可迁移证据；cross-ref §4.6 同通道内 regime 差异）。跳过 0 篇。
- 分类记录：platform = 不适用（game client；其 "GUI" 为游戏内 inventory 与菜单，非 web/mobile/desktop 应用界面）；task_level = step / app workflow；primary_section = model-architecture；environment_setting = self-hosted（Minecraft MCU 800+ 任务 / ViZDoom）；verifier_type = programmatic（任务成功判定）；evidence_strength = **adjacent transferable evidence**
- 纳排判定：按 §2.4，该文不满足"GUI 为主要观察与操作通道"这一定义性边界——gameplay 是主导 regime，游戏内界面只是其中一个子分布，且作者未测向 OS 级 computer-use 的迁移。故按 §2.3 中 EnvTrustBench 的同一处理方式记为邻接证据，其 MCU 成功率不与本综述任何 GUI benchmark 并列比较，也不进入 Key Takeaways 或 Open Problems。
- 关键变化：§6.2 由一段边界声明扩为带具体数据点的小节，首次出现"同一物理动作通道内部的 regime 异质性"这一变量（此前 §4.6 只覆盖跨平台的动作 token 冲突），并首次记录生成式 action head 的采样源敏感性（LASI）及其三步频域诊断方法。§4.6 增一句把该变量挂到既有"统一 Agent 不等于统一动作 token"一段，数字不重复计入。
- 无新增小节、无配图变化；Key Takeaways / Open Problems / Key Evidence Matrix 未动——该文是邻接证据而非核心对象，未改写任何既有高层判断，把它写进矩阵会让邻接证据与 direct end-to-end 证据在同一平面上被引用。
- verification 纪律：`verification_status: source-checked`，15 条 claim 中 14 条 source-verified。正文只使用 source-verified 行：mode-routing 消融（50.7 对 38.3）、LASI 三步干预（r=0.890 / 94.8% / 99.25%）、per-step 重采样只是规避而非修复。明确未写入正文的：其 "first WAM for native closed-loop gameplay and GUI control" 的 first claim（依赖域限定，非范式层面）；与 Game-TARS 的横向比较（该文 Evidence Ledger 有一行记为 contradicted——被引数字属 ASR All 列而非 Mini 列——且游戏域 baseline 与本综述无可比性）；project page 的 12.51 Hz 执行频率（未经核查）。模型参数量、Video DiT 初始化来源与训练算力论文未披露。单篇工作、库内暂无独立验证。
- DomainMap 未刷新：一篇邻接证据填补 §6.2 的空缺声明，未达格局级变化。

### 2026-08-25 survey-refresh（并入 4 篇，216 → 220）

- 并入：[[Papers/2608-GSAR]]（§7.6 主落位，参考图锚定的 model-based reward；cross-ref §7.8 环境成本）、[[Papers/2606-TowardsGUIAgents]]（§6.1 主落位，非自回归解码路线；cross-ref §8.1 协议不可比）、[[Papers/2608-AgenticESOpt]]（§7.8 主落位，gradient-free optimizer；cross-ref §7.15 预算口径）、[[Papers/2608-MobilePABench]]（§8.4 主落位，抽掉感知层的 personal-assistant 评测；cross-ref §8.12 hybrid verifier）。跳过 0 篇。
- 分类记录：
  - GSAR — platform = mobile；task_level = app workflow；primary_section = training-RL；environment_setting = emulator（128 台 Android emulator，self-hosted）；verifier_type = model-based reward（终态参考图锚定的 VLM judge）对照 rule-based；evidence_strength = direct end-to-end（在线 RL）+ offline judge benchmark
  - TowardsGUIAgents — platform = cross-platform（web/mobile grounding）；task_level = step；primary_section = model-architecture；environment_setting = offline；verifier_type = programmatic（中心点落 GT 且 action type 匹配）；evidence_strength = component ablation（masking schedule）
  - Agentic ESOpt — platform = web；task_level = app workflow；primary_section = training-RL；environment_setting = self-hosted WebArena-Lite + 受控 Sudoku/Math/DocVQA；verifier_type = programmatic；evidence_strength = direct end-to-end（web 单格）+ controlled horizon sweep（机制证据）
  - MobilePA-Bench — platform = mobile（模拟工具沙箱）；task_level = cross-app personal-assistant workflow；primary_section = evaluation-benchmark；environment_setting = simulated stateful sandbox；verifier_type = hybrid（tool-call 匹配 / DB delta / rubric 三桶）；evidence_strength = 13 模型横向测量
- 关键变化（一处降级、四处扩面）：**降级**在 §7.6——原文把 SeekJudge 与 IRA 写成"两条路线从相反方向收敛于 model-based reward 可进 RL 闭环"，GSAR 提供了第三个方向相反的数据点（AndroidWorld 上 30.2 对 rule-based 32.8），因此把"可进闭环"与"可替代 rule reward"拆成两件事，后者由收敛结论改记为三点分布，并把"证据获取越廉价、残余噪声代价越高"明确标注为本综述提出的待检验假设、给出可判定它的 2×2 实验。扩面四处：§6.1 首次出现非自回归解码一行（并记录等延迟下增益全部回吐）；§8.1 新增一段协议不可比性（同名 benchmark 不蕴含同一判定协议）；§7.8 首次出现 gradient-free optimizer 作为 policy-gradient 的替代坐标，且把 environment throughput 从"训练前提"抬为"可行域约束"；§8.4/§8.12 新增抽掉感知层的评测口径与 hybrid verifier 的 rubric 执行者缺口。
- §7.15 的 Joint algorithm–data–system accounting 一条就地扩写为双轴预算对齐（model-FLOPs matched ≠ environment-rollout matched），未新增 Open Problem 条目——两篇论文指向的是同一既有条目的量化，另起一条会稀释该条。
- Key Evidence Matrix 新增 1 行（model-based vs rule-based reward 的三点分布），因其改写了 §7.6 的既有收敛判断并被 §7.15 引用。无新增小节、无结构性重构、无配图变化。
- verification 纪律：GSAR / MobilePA-Bench / TowardsGUIAgents 为 `source-checked`，Agentic ESOpt 为 `partial`（只引用 source-verified 行）。明确未写入正文的：ESOpt 的"ES 优于 RL 训练 web agent"（27B 无任何 RL 对照臂）、"36.16 超过 GPT-5.4 的 34.14"（冻结参考点）、Trace2Skill 的 +2.42（小于其自身 ±3.37 标准差）；TowardsGUIAgents 摘要"gap 从约 25 收窄到 15 以内"（该文 Evidence Ledger 记为 unsupported，正文改为逐 benchmark 差值 −0.5/27.6/9.5/27.5 对 −2.0/22.3/8.2/21.4 并注明原措辞不可引用）。同时写入正文的边界：ESOpt 唯一算法新增件（σ cosine decay）在旗舰 27B 实验中被关闭；TowardsGUIAgents 正文与表格两处数字自相矛盾（+2.68 对 +2.64、+1.6 对 +1.50），一律以表为准。GSAR 的两个 91.5% 是不同对象（315 条轨迹上的 judge 准确率 / 82 个任务上的参考图锚定准确率），已分别表述、未合并。MobilePA-Bench 仓库 2026-08-25 实测 404 记为本综述的外部观测，不充当对论文的证据核对。四篇均单篇工作、库内暂无独立验证；GSAR 与 TowardsGUIAgents 无代码释出。
- DomainMap 未刷新：四篇分别填补 §6.1 / §7.6 / §7.8 / §8.4 的既有空缺，最大的一处变化（reward 路线由收敛降为分布）是本综述内部判断的收紧而非领域格局迁移，未达格局级变化。

### 2026-08-20 survey-refresh（并入 1 篇，215 → 216）

- 并入：[[Papers/2605-Weasel]]（§5.10 主落位，把"哪些 step 进 SFT"写成固定预算子集选择；cross-ref §4.5 target-centered pruning 与 §7.2 SFT 监督目标）
- 分类记录：platform = web；task_level = app workflow；primary_section = data-task；environment_setting = offline 训练 + self-hosted 评测；verifier_type = programmatic + LLM judge（GPT-4.1-mini / GPT-4-1106-preview）；evidence_strength = direct end-to-end
- 关键变化：§5.10 的数据处理单位从语料/轨迹层下沉到轨迹内单步，并首次出现可逐项消融的选择目标函数（此前该小节只有 ScaleCUA 的单点配比决策与 SCALECUA 的去重审计）；§4.5 的"压缩非普遍有益、依赖底座"校正性发现获得训练语料侧的同向证据（此前三条证据均产生在推理期）
- 无新增小节、无配图变化；Key Takeaways / Open Problems / Key Evidence Matrix 未动——Weasel 的 pruning 负面证据与 [[Papers/2604-ReadMoreThinkMore]] 那一行处在不同平面（训练语料 vs 推理观察），属于小节级 enrichment 而非高层判断改写，硬并入同一矩阵行会混淆两者的适用范围
- verification 纪律：`verification_status: source-checked`，12/12 高风险 claim 经独立 verifier 核查；主结果与全部消融数字随 backbone、数据量、epoch 与 judge 口径写入；三处限制（Qwen3-8B 上全量 SFT 净收益近零、Pruning+LLM-Judge 19.4 vs Weasel 21.2 且 w/o RS 仅 17.0、单独 pruning 掉点未被原文解释）一并写入正文而非只写主结果；单篇工作、库内暂无独立验证，正文以具体边界句承载而非用泛化 hedge 替代
- DomainMap 未刷新：单篇论文填补既有小节的方法空缺，未达格局级变化

### 2026-08-18 survey-refresh（并入 2 篇，212 → 215）

- 并入：[[Papers/2608-UIMate]]（§6.3 主落位，开权重桌面 native model；cross-ref §7.9 与 §8.5）、[[Papers/2608-DarwinX]]（§7.11.1 主落位，harness 演化的 population selection 形态；cross-ref §8.13）
- 关键变化：§7.9 与 §11.4 把 verifiable task 合成的失效面从"任务是否成立"扩到"不变量通过之后 reward 是否对齐指令语义"，18%（过严 40% / 空洞 23% / 错目标 19%）是这一层的首个量化；§8.13 的收尾判断据 DarwinX 的 293→17 轨迹审计改写——exploit 与 evaluation-plane 越界从"缺 primary audit"变为"有一处同源量级"，gold leakage 与 checker 修订仍缺；§7.11.1 的 workflow/harness 一行获得第二种 gate 形态（contract-based 准入对 review 面板），并记录 population 主张在收益最大的 benchmark 上未生效；§8.5 与 §6.3 各增一行
- 无新增小节、无配图变化；Key Evidence Matrix 新增 2 行（UI-Mate 的 18% 不对齐、DarwinX 的 23.5% confirmed-invalid），因两者分别改写了 §11.4 的 takeaway 与 §8.13 的证据基础判断
- verification 纪律：两篇均 `verification_status: partial`，只引用 source-verified 行——DarwinX 摘要的"平均约 17 点"（unsupported，算法未说明）与演化 run 的算力成本（not-checkable）、UI-Mate 的 OSWorld 分域画像（not-checkable）一律未写入；TB2.1 的 +7.7 随 effort 未对齐、TerminalWorld 的 28/41 随 McNemar p=1.0 与 pre-TW 参考 harness 同分、WAI 的 +49.5 随 base 低于 Browser Use 基线一并写入；两篇均标"库内暂无独立验证"
- 计数口径：papers_analyzed 按唯一 Papers wikilink 机械复核为 215，比 212 + 2 多 1——08-11 轮在 §4.3 引入的 [[Papers/2608-WorldProxy]] 未计入当轮计数，本轮一并更正

### 2026-08-12 survey-refresh（并入 3 篇，209 → 212）

- 并入：[[Papers/2608-ROPSD]]（§7.10，test-time self-training / on-policy self-distillation，Reflector 作 verifier 把文本反思转 token 级监督，是 VAGEN 悬置的"verifier bias 放大"风险的具体实例；transductive 非流式 TTA、仅单步 grounding）、[[Papers/2608-GatedHindsight]]（§7.13，next-screenshot privileged-info gated distillation，与 R-OPSD 的参数共享条件化 self-teacher 同构，cross-ref §7.9 GRPO<SFT）、[[Papers/2608-Ouroboros]]（§7.11.1，workflow/harness 自演化路线的具体系统落位，blocking diff-review 面板 + 受保护 constitution 即本节所要求的独立 gate）
- 关键变化：§7.10 补一段 test-time self-distillation，把 verifier-bias 风险从 VAGEN 的"未验证悬置"推进到 R-OPSD 的"实例化但未做压力测试"；§7.13 把 MAGA 的"监督给哪个 token"扩展到"在哪些 rollout / 用什么特权信号"；§7.11.1 的 workflow/harness 一行首次获得具体系统落位与可阻断 gate 实例
- 无新增小节、无配图变化；Key Takeaways / Open Problems / Key Evidence Matrix 未动（均为小节级 enrichment，未升级高层判断）
- verification 纪律：三篇均标"库内暂无独立验证"；R-OPSD（50.2→57.6 / +7.4、GUI-RCPO −0.3、Reflector 89.5%）与 GHD（AndroidLab-8B 37.43→54.11、+7.42 vs +5.62）的 source-verified 数字随 environment / verifier / backbone 口径写入，Ouroboros 的 OSWorld-Verified 90.69% 随 frozen-seed 与 ±1.7pp SE、causal-attribution 边界一并写入；DomainMap 未刷新（单篇 unverified 实例填补既有表行，未达格局级变化）

### 2026-08-11 survey-refresh（并入 8 篇，201 → 209）

- 并入：[[Papers/2608-AppDeltaWorld]]（§4.3，world model 作 mobile 环境替代，双口径证据）、[[Papers/2605-Region4Web]]（§4.5，observation/action 粒度解耦）、[[Papers/2604-ToolIllusion]]（§4.7.2，工具收益条件化）、[[Papers/2605-PlanThenExecuteWeb]]（§6.11.1 主落位 + §4.7.2 API 覆盖 cross-ref）、[[Papers/2608-StepReflect]]（§6.10，结构化 reflection + 方向性偏差对）、[[Papers/2602-CATTS]] 与 [[Papers/2603-Ares]]（§7.14，per-step compute allocation）、[[Papers/2604-AgenticCompilation]]（§9.9，unverified 限权、仅作 framing 与判据引用）
- 关键变化：§4.7.2 把"工具通道有益"改写为条件命题（工具来源 × 合成者-使用者相对能力 × 覆盖与可组合性）；§6.10 建立 step 级 reflection（偏报忧）与轨迹级 judge（偏放行）的方向相反偏差对；§7.14 新增 per-step 采样/仲裁/effort 预算分配证据段；§4.3 环境供给谱系增加"学环境"形态
- 无新增小节、无配图变化；Key Takeaways / Open Problems / Key Evidence Matrix 未动（均为小节级 enrichment，未升级高层判断）
- verification 纪律：AgenticCompilation（unverified）未引任何数字；Ares/CATTS/PlanThenExecute/AppDeltaWorld（partial）仅引 source-verified claim 行；CATTS 的 +9.1% 与 Ares 的 45.3% 均随口径限定一并写入

### 2026-08-05 survey-refresh（并入 4 篇，197 → 201）

- [[Papers/2608-LongHorizonHarness]]（model-architecture / cross-platform / cross-app long-horizon / self-hosted / interactive agent auditor + programmatic / direct end-to-end，OSWorld 一腿非同工具对照）：§6.6 主并入——表内新增 MEA 一行，正文补两段：其一写清三角色的权限几何（manager 持 state 但不接触环境、executor 每轮 fresh context 且是唯一可改环境者、read-only auditor 独立取证，检出 mutation 即记 integrity violation 使该报告不能支撑 completed），并绑定同 backbone 对照 WeaveBench 51.8→80.7 PR、Terminal-Bench 69.7%→77.2%，同时把 OSWorld 2.8→8.3 显式标为**非工具对照**（官方 GUI-only baseline vs 作者的 GUI+CLI 工具池）；其二写成本结构（manager 2.8/2.0/8.1% vs auditor 19.4/24.8/38.1%，WeaveBench 总量 2.3× 而 Terminal-Bench token −24%）与两条边界（零 role-level ablation，与 StateAct 用 ablation 定位最大单项贡献形成对照；作者自陈的增益上限"a misinterpreted contract can still lead to a confidently verified wrong answer"）。cross-link 一处：§6.10 表内新增 read-only 审计 + integrity gate 一行，正文补"把独立性谱系再推一格"——可执行的只读权限使未经独立取证的完成声明进不了 state，但同 backbone 意味着它去掉的是自审的信息优势，去不掉共享来源解读带来的同向错误。
- [[Papers/2608-ScreenshotsOrTools]]（environment-runtime / desktop / app workflow / self-hosted（96 Docker VM）/ programmatic / direct end-to-end）：§4.8 主并入——正文补两段：其一记录受控设定（同 8B backbone 两 checkpoint，harness/retriever/prompt/工具库固定，统一 `<tool_call>` 出口无外部控制器；OSWorld-MCP `test_all_no_internet` 309 任务 / 120 工具 / 9 namespace / BM25 top-18 / greedy / `max_steps=50` / 5 run / 2 SE）与符号反转（+4.0pp vs −5.9pp），并注明四个零采用 domain 的方向性未定、原文未给剔除后的 all 行（此为本综述据 Table 2 的读法）；其二记录采用率与胜任度脱耦（230 任务工具可达但仅 55 个用了工具；三种独立干预各抬高采用率一个数量级而准确率不动；API 层 98–100% 成功而语义正确 0/23、0/16），并把它框为对 QwenCUA"何时切到 CLI 是可学习决策"的**限定而非推翻**（不同动作通道：Bash vs MCP 工具）。同章 §4.9 open problem 由"MCP 作为专属动作通道研究稀薄"改为"tool-selection 一侧刚有第一份受控证据"，保留 MobileWorld 40 任务噪声与 ClaudeCode 分层成本两条既有限定，并写明这是被填上一个数据点而非被解决。cross-link 一处：§6.7.2 新增"训练与推理是否共用同一条 observation 规则"这一变量（推理期压缩 −3.9pp ±1.0、3/309 硬失败；D13 rich–lean 差距在第 30 步归零；37.8% vs 33.0% 而输入成本 53%、峰值 context −37%；作者自减：+4.8pp 中 +4.1 来自 74 个训练任务、235 个非训练任务上 +0.8pp 不显著、预注册 DiD 15pp 门槛记为**未通过**、rich 对照在训练带上涨得近两倍 +20.5 vs +11.5pp），指出本节既有的推理期压缩损失里可能混入训练-推理规则错配这一可检验的混杂项。
- [[Papers/2608-GUILens]]（model-architecture / cross-platform / grounding / offline（另有 self-hosted OSWorld 3 domain）/ programmatic / component-only）：§6.1 主并入——表内新增推理期 coarse-to-fine 脚手架一行，正文补两段：其一记录三组件（非排他的坐标 priming、VLM 自选裁剪区域与放大倍率、视觉校验拒绝即全图重启）、同 backbone 结果 74.8→87.9 / 57.4→82.3 / 26.4→47.4，以及 300 例 ablation 的规律（cropping −10.4/−41.3/−15.6；priming −1.0/−2.0/−7.3；verification −1.7/−1.7/−4.8），并据此提出**能力缺口替代品随 backbone 变强而萎缩、架构瓶颈缓解器不会**的两类区分；其二写边界（无等算力/等调用数对照，增益与推理算力未解耦；跨行 backbone 不一致，GPT-5.5 单次 74.8 已高于所有专用模型的 70.6；单次评测；OSWorld 限 3 domain / 15 步）。cross-link 一处：§8.1 在 GUI-AIMA 一段后补为第二个更宽的数据点，并明确两者都不构成等算力证明，ScreenSpot-Pro 上的增益必须与推理预算一起报告。
- [[Papers/2608-MissClick]]（reliability-safety-HCI / cross-platform / grounding / offline / programmatic / component-only）：§6.11.1 主并入——风险面表新增坐标劫持一行，正文补两段：其一把风险面从"意图被操纵"移到"意图不变而落点被劫持"，记录 per-digit 十进制序列化的位权观察（百位翻转 = 100 坐标单位而 token 级 loss 一视同仁）、ASR 75.07%/72.93%（untargeted）与 44.86%/62.67%（targeted）、位权加权单独贡献 +9.62/+11.98pp，并指出 instruction hierarchy / 内容审计 / 确认门控三类防线全部位于错误的层；反向元素识别的一致性核验标为**可证伪的设计假设**、库内无证据。其二为证据边界段（全 white-box、未说明扰动经由什么通道进入截图、无迁移与黑盒、零防御评测、两个 victim 均 7B 且都不用特殊坐标 token 故接口固有 vs 实现偶然未分离、untargeted 口径把解析失败计为成功且只要求离开 GT box 因而不检验该文自己的位权叙事、无逐位翻转率等直接机制量）。cross-link 一处：§8.9 benchmark 表新增一行。
- **本轮未做的升格**：四篇均未改 Key Takeaways；仅 ScreenshotsOrTools 因改变 §4.9 与 §10.6 的既有判断而新增一行 Key Evidence Matrix。GUILens 的"两类组件"区分、LongHorizonHarness 的 MEA 净贡献、MissClick 的接口固有性均只写在子节内并标"库内暂无独立验证"。§10.6 保留原句（加"大多"），未删除任何既有结论；最小决定性实验的 `interface-selection error` 拆成调用率与调用语义正确率两项，是据 ScreenshotsOrTools 数据的综合建议、已在矩阵中标明。无结构性重构，未新增或重画配图。

### 2026-08-04 survey-refresh（并入 1 篇，196 → 197）

- [[Papers/2608-InvisibleInkThreats]]（reliability-safety-HCI / cross-platform（OSWorld desktop VM + 自托管 Web 站点）/ app workflow 且含交互确认环节 / self-hosted / verifier 未交代（intent-level ASR，人工还是 LLM judge 正文未说明）/ direct end-to-end 但缺关键对照）：§6.11.1 主并入——风险面表新增 Low-severity goal injection 一行，clarification/confirmation 一行的未覆盖边界从"频繁询问造成 interaction cost"扩写为"确认被当作背书渠道"，正文补三段：其一说明它换掉的是隐蔽性的定义（从"注入文本多难被发现"改为"注入目标的危害低到不值得拒绝"），因而结构性地击穿按危害校准的三层部署防御，并绑定 444 例 / 7 CUA / loose 平均 ASR 51.8%–90.5% / specific 下 gpt-5.1 仍 36.9% / 平台排序 43.2%<66.3%<69.5% 与 decoupled evaluation 的设定；其二处理 HITL 一节；其三写明两个已就位的低成本后续实验（FocusAgent 接 II-Bench Download 类、WASP 的 partial/full 口径套 II-Bench）。
- cross-link 一处。§8.9 benchmark 表新增一行（threat model / verifier evidence / 解释边界三列），并在"safety benchmark 应分开报告 attack success 与 executed violation"一段后补一句具体代价：只报 intent-level ASR 使这篇以"攻击者收益可观且持久"立论的论文测不出收益。
- **本轮明确未做的升格**：HITL 下 8/8 组合 ASR 全升（平均 +7.8 点，gpt-5.1 on Reddit 21.2%→42.4%）是全文最有信息量的方向性结论，但 model–platform 对由作者按"常规测试下攻击相对无效"挑出、无任何重复实验或置信区间、Table 3 粒度为 1/33（"翻倍"实为 7→14 次）、主实验用户为 LLM 扮演的新手 NPC2（真人仅 3 位用于校准 Yes Rate）。正文记为可证伪、验证代价低的**假设**并标"库内暂无独立验证"，未写入 Key Takeaways / Open Problems / Key Evidence Matrix。
- 填补而非推翻：本轮填上的是 §6.11.1 表内原已记录的 goal-aligned injection 未覆盖边界，[[Papers/2504-WASP]]、[[Papers/2409-EIA]]、[[Papers/2510-FocusAgent]]、[[Papers/2605-EnvTrustBench]] 的原有结论一律保留。笔记 `verification_status: partial`，其 C8（modality 点差）与 C12（Yes Rate 区间下界）为 contradicted，本轮一律采用表格数值、不引用正文的 8.1/18.0/8.8 与 73.5%–83.3%。无结构性重构，未新增或重画配图。

### 2026-08-03 survey-refresh（并入 1 篇，195 → 196）

- [[Papers/2608-QwenCUA]]（model-architecture / cross-platform（desktop 为主）/ cross-app long-horizon / self-hosted / programmatic 为主）：§6.3 主并入——表内新增一行，正文补两段：其一把该模型定位为 native 谱系"纯 native"一端的最极端点（方向与 UI-TARS-2、Qwen-UI-Agent 的 hybrid 扩展相反），并说明块状折叠的真实杠杆是同一 fold operator 复用于训练期 trajectory slicing、使训推折叠表示一致，与 §6.9 的 context-as-action 路线构成确定性 vs 学习式的对照面；其二把三条证据边界与数字绑定（推理模式不对等、零组件级 ablation、八项中仅两项居首且 token 效率只在 OSWorld-Verified 成立）。
- cross-link 两处。§7.9 RLVR：补规模与成本的最完整一份记录（近 10 万 vCPU、约 4 万 verifiable task、phase-state chaining 的长程任务生成、SAPO 的软 logistic gate、512×H200 跑 1,000 update ≈ 61,440 GPU-hours、held-out 在 update 800 见顶 0.770 后回落 0.762），并指出其"8 次 trial rollout 只保留 0<c(q)<8"与 SCALECUA 的 Frontier Sampling 是同一原则的两种实现，属跨团队独立收敛；同时写明零 ablation 使增益不可归给 SAPO 或 frontier banding 中任一项。§4.8 Hybrid Action Routing：补上方向相反的数据点——既有四方收敛测的是**移除**通道的代价，该文测的是给未训练过路由的 screenshot-only policy **增加** CLI 的代价（turn 数 −23% 而 perfect-task rate 同步下降，更强的模型损失更小），两者不冲突，但把"谁来路由"从设计选择变成可测量的能力缺口。
- 未改 Key Takeaways、Open Problems 与 Key Evidence Matrix：本轮结论均落在 §6.3 / §7.9 / §4.8 子节内，未进入 Overview / §10 / §11，普通增量不新增矩阵行。无结构性重构，未新增或重画配图（§6 配图为范式级示意，§4.8 配图的 caption 已明确限定为移除式通道消融，两者均未因本轮并入而失效）。
- **本轮刻意未并入的一条**：MacAgentBench clock 域 12/12 判 0.0% 而作者怀疑 evaluator 故障（选择保留官方分不修正），与 [[Papers/2607-MisScoreCUA]] 的 10.7% evaluator false negative 同向且来自完全独立团队与 benchmark。它只是单 domain 的定性观察、不构成第二次量化，而 §8.12 今日刚完成方向性重构，故按每篇最多 1-2 处 cross-link 的纪律留待后续有第二个定量样本时一并处理。

### 2026-08-03 survey-refresh（并入 2 篇，193 → 195）

- [[Papers/2607-MisScoreCUA]]（evaluation-verifier / cross-platform / app workflow / offline / meta-evaluation of programmatic oracle）：§8.12 新增两段——programmatic oracle 的偏差方向与 passive judge 相反（15.3% FAIL 判错 = 10.7% EFN + 4.7% broken task；WorkArena 0/24 vs WebArena 21.7% 全为 evaluator vs AssistantBench 21.7% 全为 broken），并把"偏差方向由证据通道决定"这一区分显式写入；表内 programmatic verifier 行的风险列由定性改为带方向与量级。§8.11 补失败结构的首份量化分解（Tier3 39.3% / Tier1 35.2% / Tier2 13.9%），同时标明 κ=0.41 使 Tier3 与 Tier1 的 4.1pp 差距不可读作排序。§8.13.1 的 Static→Live drift 行补入 broken-task 单列证据。
- **本轮最重要的一条记账**：MisScoreCUA 的 93/150 轨迹取自 [[Papers/2504-AgentRewardBench]]，后者已为同一批轨迹释出 6 专家 gold label（一致性 89.3%）且已报告 rule-based recall 55.9%，而该文全文未做交叉校准（核对其 §4 无 gold / ground truth / human label 表述）。因此正文与矩阵均按"又一次量级估计"而非"独立复现"表述，避免把重叠数据上的复述升格为跨来源收敛。
- [[Papers/2607-MAGA]]（training-RL / cross-platform / step / offline / programmatic）：§7.13 新增两段（structured action 蒸馏权重再分配 + oracle type intervention 68.4% 救回 + 完整证据边界）；§4.6 在 UI-MOPD 句后补 weight merging 在高分歧样本上 −10–24pp 的量化下界；§6.6 表内 Platform-conditioned policy 行并入 MAGA 并补 offline exact-action 门控这一边界。未改 §11.5 Takeaway——MAGA 是"跨平台统一代价集中在专家分歧处"的佐证而非修正。
- Key Evidence Matrix 新增 1 行（programmatic oracle 偏差方向 + 重叠数据边界）。MAGA 未进矩阵：其结论只作用于 §4.6/§6.6/§7.13 子节，未进入 Overview/§10/§11。本轮无结构性重构，未新增或重画配图。

### 2026-08-02 survey-refresh（并入 3 篇，190 → 193）

- [[Papers/2607-QwenUIAgent]]（environment-runtime）：§4.3 新增生产规模真机集群一行 + 证据边界段；§4.8 表内并入"RL 训练联合 policy"行并补部署级 channel-mix 段（CLI 占动作 40.7%/55.1%、batched 39.6%/41.6%、execution→verification 转移 40.2%→52.4%）；§6.3 新增模型行与 27B dense vs 35B-A3B MoE 反常。未改 §11.5 Takeaway——它是对既有判断的佐证而非修正。
- [[Papers/2607-AAPT]]（model-architecture）：§6.8 新增两段（decode 占 decision-time critical path、$T_{cover}\ge L_{p95}+M$ 规则、外部效度与成立条件），并把 deadline/覆盖窗口补进 planning contract 字段表述；§8.10.3 补 decision-time latency 报告项；§8.13.1 新增 serving-stack / compile-cache drift 威胁行 + §8.13.2 边界段。
- [[Papers/2607-OSReward]]（evaluation-verifier）：§8.12 表内两行修订 + 新增三段（leniency 方向性、证据通道失衡的 ablation 归因、ensembling 同质性、OS-Shepherd 的两条边界）；§7.6 把"reward model ≠ ground truth"从"有噪声"收紧为"有方向"；§8.14 的等证据预算 verifier 对照 gap 补上 passive 侧对照与"无下游 policy 实验"这一半。
- Key Evidence Matrix 新增 3 行（OSReward 方向性偏差、ensembling 同质性、AAPT serving-stack 漂移）。本轮无结构性重构，未新增/重画配图。

### 2026-07-28 配图（TikZ 三图）

- 新增 3 张 TikZ 配图（Codex 生成 + 独立视觉审查 + 数字逐一对照正文核验），源文件与 PNG 在 `assets/figures/`：
  - §1.3 末：五阶段发展时间线 + OSWorld 锚点证据条（`cua-survey-fig2-timeline`）
  - §1.6 末：全文组织总览（执行闭环 hero + 各章/RQ 导航面板，`cua-survey-fig1-overview`）
  - §4.8 末：Hybrid 路由通道消融证据汇总（`cua-survey-fig3-hybrid-evidence`）
- 图中所有数字均来自正文已 source-verified 的 claim，未引入新数字；改数字时需同步改图（.tex 可编辑重编译）。
- 同日第二批：11 张章节 lead 的 Mermaid 流程图全部重画为 TikZ（`cua-survey-sec*`，源文件同目录），并做内容优化——补章节/RQ 映射与分组着色（sec1）、嵌套包含关系（sec2）、三色路径分类与失败模式注脚（sec3-loop）、通道特征与部署注（sec4/sec6/sec8-10）、来源轴正交表达（sec5）、环形 flywheel（sec7）；原 Mermaid 源码可在 git 历史找回。

### 2026-07-24 结构升级（总分结构 + 递归细分 + Mermaid 图）

- **触发**：Supervisor 反馈——小领域可继续递归细分（如训练分端到端/模块级）、每个大章加总分结构、在既有表格之外多用流程图/拓扑图；要求以 workflow 编排 subagent + codex CLI 完成。
- **编排**：11 章切分为 9 个工作组，Rewrite（Claude 5 组 / Codex 4 组，scratch 文件隔离，不碰正典文件）→ 跨 runtime 交叉核查（Codex 审 Claude 章、Claude 审 Codex 章）→ 修复；共 27 个 agent，最终由 coordinator 串行拼装。
- **产出**：11 章全部新增章级总起段（领域论断式，非程序性导语）；`####` 递归小节 3→35（§6 能力模块轴 8 个、§9 产业分层 6 个、§8 评测方法学 5 个、§4 任务分类 7 个、§7 RL 诊断与自我改进 4 个、§3 六轴 2 个）；Mermaid 图 1→11（RQ 导览链、术语包含关系、六轴分类树、环境×接口拓扑、数据层级递进、范式演进-收敛、训练两段结构、benchmark 双轴分类树、产业栈四层拓扑、roadmap 四族分组，另保留原 §3.2 执行闭环图）。
- **交叉核查战果**：19 条 findings（8 blocker）全部修复。反复出现的失败模式：总起段与图把组织性分组坐实为原文没有的因果结构——G1 画出无支撑的部署→数据回流边、G7 把四族分组画成"唯一训练闭环 + 模块旁路挂接主干"拓扑、G3 总起句发明三对轴配对且与紧邻图矛盾。修复原则一律回退到原文可支撑的表述；§7 图按核查方给出的安全选项重绘（仅保留 grounding pre-training→action fine-tuning 与 data flywheel 五步闭环两段原文明确刻画的结构）。
- **顺带修复既有缺陷**：§1.5 RQ 表沿用投稿骨架编号（§2–§13），与本文档 12 章实际编号不符；已重映射到真实章节（如 RQ2 Perception→§4.5/§6.7、RQ12 Deployment→§9–§10），§1.6 导览图改用 RQ 编号避免歧义。
- **守恒验证**（机械复核，非 agent 自报）：198 个唯一 wikilink 集合逐一相等；`##/###` 标题序列逐字不变（survey-refresh 的 primary_section 映射不受影响）；正文 `$` 计数不变（POMDP 行内公式未动）；行数 1684→1902（+13%）。

### 2026-07-23 CUA-Survey 重构（从 GUIAgent-Survey 迁移到 12 节完整目录）

- **触发**：Supervisor 给出一份 12 节完整 CUA survey 目录（约 100 子节），要求把现有 GUIAgent-Survey 内容按新目录重排、缺失部分用文献检索/paper-digest 补全，并派发 subagent + codex agent 完成，且「最好的总结不要丢弃」。
- **迁移**：现有 GUIAgent-Survey（9 节、111 篇、~6k 词、accountable-state 脊柱）的全部高价值内容（五阶段演进、benchmark 大表、verifier 谱系、环境六轴、Open Problems 三 Agenda 与各「最小决定性实验」）整体迁入新 12 节结构，无删除。
- **多 agent 编排**（成本分流：vault/推理走 Codex 以省 Claude 额度，实时 web 走 Claude）：
  - 章节起草 10 个 Codex 子代理（§1-8/10/11-12），各迁移对应旧章 + 挖 589 篇 GUI 相关 vault 笔记补细分子节；
  - §9 Industry 全量产业调研 5 个 Claude web-research 子代理，154 条 dated+sourced claim（产品/公司信息标注 as-of-2026-07 与来源）；
  - 8 个 Codex 独立核查子代理交叉验证数字/比较 → 报 9 处 overclaim/误引，全部修订（见 Key Evidence Matrix [已修订] 行；其中 TeachStop「30%」、SCALECUA「0.5」、WorkArena「open≪closed」为旧 survey 遗留的宽松措辞，一并收紧）；
  - gap-fill 14 个 Claude 子代理（search→dedup vs vault→prepare-only digest），补 2 篇硬缺锚点 + 12 个薄弱子节代表作。
- **gap 性质澄清**：起草阶段浮现的 39 条「gap」经核，约 2/3 是 Open Problem（无对应文献，已归入 §10 roadmap），仅少数是真·缺论文；因此按证据纪律补录 14 篇真实新论文（非凑满 30），均 `verification_status: unverified`（单 agent digest 无独立 verifier），只作子节 enrichment，未升格为共识/Takeaway。
- **计数**：papers_analyzed 111 → 180（唯一 Papers wikilink 口径）；新增 14 篇均已分配 cite_key + 缓存权威 BibTeX（7 篇触发 assign_cite_keys 空串 no-op，已修复）。
- **引用完整性**：全文 180 个唯一 Papers/ wikilink 全部指向真实存在的笔记，0 hallucination（构建期一次全量 link audit + 修订后复审）。
- **收尾**：GUIAgent-Survey 转 `status: merged` redirect 指向本文；DomainMap 追加一条格局变化。
- **过程事故**：首轮两个 fleet 因 Claude 月度 spend limit 全数 error（0 产出）；canary 探测确认额度恢复后重跑，并按 Supervisor 指示把可离线的重活迁到 Codex runtime。
- **建议加入 DomainMaps**：GUI-Agent DomainMap 可记「survey 已升级为 12 节完整 CUA 参考（CUA-Survey），accountable-state 论断保留为作者押注」。

### 迁移来源与各章 vault 挖掘明细（节选）

- §2：迁移 GUIAgent-Survey scope 边界 + pre-LLM 谱系（Sikuli/RPA/PbD）+ 三轮检索方法；新挖 [[Papers/2501-ACUSurvey]]（POMDP 形式化）、[[Papers/2605-OpenComputer]]（GUI vs CLI 75.2/67.2）等；未解决：PbD 原始文献仍无独立 digest（见 §2 gaps）。
- §5：以 grounding/trajectory/preference/personalized/mixture/contamination 关键词新挖 20+ 篇此前未被引用的笔记；对 abstract-only/无 Evidence Ledger 的笔记严格降级为定性表述，未采用其模板化百分比。
