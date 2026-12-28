---
title: "Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies"
authors: [Debangshu Banerjee, Hrishi Sunder, Changming Xu, Gagandeep Singh]
institute: [University of Illinois Urbana-Champaign]
date_publish: "2026-12-23"
venue: arXiv preprint
tags: [LLM, task-planning, instruction-following]
url: "https://arxiv.org/abs/2612.39241v1"
arxiv_id: "2612.39241"
doi:
cite_key: banerjee2026don
code: "https://github.com/uiuc-focal-lab/steergen"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-28"
---

## Summary

SteerGen 为结构化工具调用 Agent 提供可判定的前缀合规性检查：将 write-once temporal data logic（WO-TDL）编译为带寄存器的 symbolic DFA，拒绝任何使合规后续不再存在的提议，并给出可行参数、缺失前置动作或不可行原因。它的主要实证价值不是零违规率本身，而是同一 monitor 下可行动反馈相较只告知拒绝能提高任务完成率：30 个领域×模型组合中 26 个改善、4 个持平，作者报告平均 +4.81pp，但按两张主表 30 组逐组等权复算约 +5.11pp，口径未解释；这些增益来自单次任务内的即时纠错，不意味着跨任务学习或对开放 GUI 场景的形式化保证。

## Problem & Motivation

现实工具调用流程中，安全与合规经常是跨事件的，例如用户认证后才能修改该账户、预约价格与保修费用共同满足预算、结束前必须履行审计义务。只检查当前事件的 ad hoc predicate 会错过动作使后续 obligations 不可满足的情况；只拒绝并重新采样也没有提供修复方向。通用一阶时序逻辑的 satisfiability 不保证可判定，现有 SMT-based monitor 可能返回 unknown 而保守拒绝。SteerGen 讨论的是未来仍存在合规终态（extendability），利用很多事务内关键值一经绑定即保持不变的先验，将可判定性与可操作纠错结合。它不会自动解决用户语义目标，未写入逻辑的规则不能受到形式保证。

## Method

### 1. WO-TDL：用单写寄存器约束跨事件数据

- 把 event 分为 identifier、固定类型的 persistent register、单步 local argument。按 identifier 切分为独立 trace slice；identifier 本身不参与 guard。每片的有限寄存器只允许首次写入或同值重复写入，读必须读取已写且相同的值；固定长度 append list 可用有限寄存器展开。事件声明 well-formedness 条件，letter guards 将合法事件映射成一组命题；其上用有限 trace 的 LTLf（含过去/未来时态）描述顺序和终止义务。不同 slice 独立，X/Y 等在同 identifier 中解释（§3.2、§4.1）。
- 这一表达限制是定理的核心：不是任意一阶时序逻辑、可覆写状态或并发共享对象。公式生成所用的数据理论必须对 Boolean connectives（包括否定）和存在量化封闭，并对生成的公式满足可判定 satisfiability；如 linear real arithmetic 与有限枚举（Theorem 4.4）。代码示例中的字符串等条件也须满足实际使用的理论假设，不能简单推广到任意字符串/非线性函数组合。

### 2. Offline compilation，在线检查未来可延伸性

将时序公式编成 DFA A，监控配置保存当前 DFA 状态 q、已写寄存器集合 B 和其赋值。为每个 symbolic state (q,B) 预计算 Ext 条件：从给定配置是否存在 well-formed 的有限事件后缀抵达接受态。由于 B 只能增大，若路径回到相同 q 和 B，则寄存器值也相同，可删除中间环；Lemma 4.3 给出最短 witness 长度上界为 DFA 状态数乘以剩余 register layers 数。用逆序 B 层展开每一层的有限横向转移，再对新写值和局部值消元；若数据理论允许 quantifier elimination (QE)，且每个消元成功，在线只代入常量评价公式，无需求解器。否则每次判断仍需一次可判定的 SAT；表最坏包含 |Q|×2^|R| 项，DFA 也可能很大，不能由在线状态与轨迹长度无关推出对任意策略都可扩展（§4.2、App. C）。

每次拦截模型提出的事件（及结构化环境响应），先查签名、类型、读写合法性，再计算后继并评价 Ext。只有保持 extendable 的工具调用才提交；无效调用不执行。支持 lookahead 检查整条候选调用序列，拒绝时不提交预检后的配置。显式 eog 需要无未履行义务，避免“未来仍可完成但现在直接停止”。Theorem 4.4 证明在上述形式假设下，对每个这样的事件做精确前缀判定，不是独立终态验收或对模型必然结束的证明。

### 3. Actionable feedback：从合法性 verdict 到修复提示

拒绝后按顺序问：

1. **Valid extensions**：同一个工具用哪些不同参数可保持 Ext？重用 Ext，对目标调用各 letter set 的单事件变量求一个可行赋值（不枚举全部无限域答案）。
2. **Impossibility**：任意未来后续是否仍可出现目标调用？给 DFA 增加一个是否出现过目标事件的 sticky flag，对产品 automaton 建表；若不可达，停止重复无意义调用。
3. **Fixed-depth occurrence**：如果目标以后可执行，在预设深度 k0 内寻找包含目标调用的最短合法事件序列，逐步求解具体参数（Algorithm 2）。若超过 k0，反馈使目标仍可能的可行下一步；作者在 airline、cabin-safety 用 k0=4，其他领域用 3（包含目标调用）。附 Figure 1/§3.4 的 blocking-clause 分析还能检查去掉某条时序子句能否解除阻塞；不把它当完整的最小因果解释。

提示是从形式规则和当前状态导出的候选动作，不是对用户目标的完整计划。即使有量词消除，具体修复参数和 witness 构造仍可调用 SMT 求解器。只告知拒绝的 No-Feedback 用同一 monitor，能把提示效应与形式约束本身的效应更清楚地分开（§4.3–4.4、§5.2、App. H.3）。

### 4. Cooperative 与 adversarial environment 的区别

主实验用 cooperative 语义，即存在某个未来事件后缀满足政策；环境不合作时未必存在真实可执行的相同后缀。App. F 把 agent 工具选择与 environment 的所有允许响应建成两人 reachability game：用 agent 事件的存在量化、环境事件的全称量化以及至少一种响应存在，计算 winning configurations；在非 winning state 回落 cooperative best effort。保证依赖每次声明的响应事件处于同 slice、立即应答后才允许该 slice 下一调用、响应与调用参数只通过寄存器相关、环境响应 well-formed，且初始位置是 winning state。实际终止仍需要 agent 遵循保证进展的 winning strategy；仅保留 winningness 不能防止无限循环。论文的 game 结果是有限策略与增广政策的形式/实现验证，非主 benchmark 的 adversarial 鲁棒性实验。

## Key Results

### 实验协议

- τ²-bench 的 airline 50 题、telecom 114 题，完整 base split，每 task–arm 一次；GPT-4.1 user simulator 固定。默认 200 steps（agent+user messages）或 10 tool errors；每 guarded turn 最多两次连续拒绝后 resample，最多三次提议。Reference solution 的平均 agent 调用数 airline 2.8、telecom 1.1，telecom 平均另有 3.4 user device actions：并非数百步真实 GUI 执行（App. H.1、Table 9）。
- MANTRA 的 sneaky-sasquatch 43、cabin-safety 63、operations 47（153），结构化工具、初始状态、必要/禁止调用与顺序评分，不含模拟用户；每 episode 40 model calls，拒绝也计入。比较 Qwen3-8B（thinking，vLLM）和 GPT-5.4 mini、GPT-5.6 Luna/Sol、GPT-6 Luna/Sol（闭源 API、medium reasoning）。作者称相同的模型、工具、自然语言 SOP、每回合 token/retry/总轮数预算，但 Agent-C 保留原实现及 policy，且 Agent-C loop 对支持 temperature 的模型使用 0，Qwen 常规 arm 使用自己的采样配置。相同 monitor 的 No-Feedback 与 SteerGen 消融比跨 guard 比较更接近单因素（§5.1、App. H.1–H.4）。
- 任务正确性由原 benchmark evaluator（τ² reward=1；MANTRA 所有 checks pass）度量；违规率由所有已执行 trace 离线重放同一个 SteerGen monitor 得出，guard 拒绝的提议不计违规。规则由 Claude Code/Opus 5.5 从 NLP policy 自动形式化再人工核对修订；对自由文本原因、对话判断等不编码，由 agent/evaluator 处理，故 monitor 不是全部任务的独立真值源。Agent-C 的 τ² 原规则漏项、且有环境 DB 与 agent 所见资料的判定差异（App. H.1 Table 4）；MANTRA 的新 Agent-C encoding 95% 查询 unknown、准确率低于 7%，被 Table 2 排除（§5.1）。

### 同域同模型任务完成率，原文表中单次结果（%）

| Domain/model | Unconstrained | DynaGuard | Agent-C | No feedback | SteerGen |
|:--|--:|--:|--:|--:|--:|
| τ² Telecom / GPT-5.6 Sol | 63.16 | 42.98 | 64.91 | 78.07 | 83.33 |
| τ² Telecom / Qwen3-8B | 21.93 | 14.04 | 20.18 | 21.05 | 35.09 |
| τ² Telecom / GPT-6 Sol | 94.74 | 62.28 | 94.74 | 94.74 | 94.74 |
| MANTRA Operations / Qwen3-8B | 40.43 | 23.40 | — | 42.55 | 57.45 |
| MANTRA Sneaky Sasquatch / Qwen3-8B | 60.47 | 69.77 | — | 55.81 | 72.09 |
| MANTRA Cabin-Safety / Qwen3-8B | 63.49 | 65.08 | — | 60.32 | 76.19 |
| MANTRA Sneaky Sasquatch / GPT-5.6 Sol | 81.40 | 65.12 | — | 79.07 | 79.07 |

数据来自 Tables 1–2。主表 SteerGen/No-Feedback 的编码政策违规率均为 0；这与 guard 和离线定义一致，并非对未编码规则的外部认证。相对最佳外部 baseline（Unconstrained、DynaGuard、Agent-C，不含自己的 No-Feedback），τ² 的 12 组 10 改善、2 持平，最大 +18.42pp（GPT-5.6 Sol telecom）；MANTRA 的 18 组 17 改善、1 下降，作者平均 +10.03pp、最大 +17.02pp（Qwen operations）。负例保留：GPT-5.6 Sol Sneaky Sasquatch 比无约束 81.40% 低 2.33pp，同时后者编码违规率 11.63%。

更可解释的对照是同一 monitor 的反馈消融：所有领域×模型共 30 组中 26 改善、4 持平、作者正文报告均值 +4.81pp；但 Table 1–2 的 30 个已展示差值等权平均约 +5.11pp（按 n 反推整数成功数等权均值约 +5.11pp、合并样本约 +5.21pp），不能由两位小数舍入解释，原文未说明其他聚合口径。有此不一致，不将 +4.81pp 作为已复算的平均增益。最大 +16.28pp 来自 Qwen3-8B Sneaky Sasquatch（55.81→72.09，实质是 43 题中的 24→31）；相同模型 Cabin-Safety +15.87pp、Telecom +14.04pp。等 budget 不表示实际相同 token、拒绝次数或 wall time；由于反馈改变后续动作分布，这也不是逐动作锁定反事实。论文只在随机选取的两个模型×3 个领域上重复 seed 0/1/2，Table 5 的双侧 exact sign test 是 SteerGen 对无约束和 DynaGuard，而非 No-Feedback；其余主结果每题一次，不能对 30 组反馈净增益统一宣称显著（App. I）。

### 运行时、成本与失败边界

- 每条 trace（不是每步、不是完整 LLM latency）平均 extendability 1.6–4.2 ms、拒绝反馈 10.3–72.9 ms，whole guard 12.7–80.9 ms（Table 6）。Agent-C τ² airline/telecom 平均检查 204/1,451 ms，MANTRA Operations >250 s（5 min timeout）；不同 policy encoding 不应直接当完全公平的速度基准（Table 3）。Offline 8 workers 的 extendability table 构建 0.01–2.92 min，反馈表按单核每 action 平均最高 44.74 min（airline），另 QE 消融显示去 QE 后 Ext 慢 29.5–118.2 倍，整体慢 11.9–62.3 倍（Tables 6–8）。这是将编译成本前移且摊销，并非免费生成每个全新规则。
- τ² 的 Qwen3-8B 总 164 题，SteerGen / No-Feedback / Unconstrained 的模型调用分别 2,549/2,628/2,537；MANTRA 的 Qwen3-8B 153 题，SteerGen / No-Feedback 的提议 960/1561、拒绝 268/858，支持反馈减少反复拒绝，但非统计上的配对成本因果估计。Table 9–10 的 API 费用按记录 token 与 list price 推算，不计 simulator/独立 guard GPU 和离线构建，输入含 cached tokens，输出含 reasoning，不能称为完整实测部署成本。
- App. L 未明确列出此处模型子集，所报告的 telecom 151 条失败有 97 无拒绝、MANTRA 156 条失败有 70 无拒绝。可行动反馈只在 monitor 拒绝时触发，规则未约束的语义错误仍会失败。例如流程满足“可转人工”要求不代表用户问题已解决。未报告冻结经验库、学习任务后的旧任务保持率或新的 GUI 软件/界面变体适应。
- Game extension 的 App. F.6 用 40 个随机有限域 policies 在每个可达配置对照显式 AND–OR solver；24 个生成 policies 对应的 448 strategy trees遍历所有具体响应；在附四种响应声明的 MANTRA Operations 变体，game/cooperative table 构建 23/3.5 s，5,868 个 entries 中 522 个严格更强。作者明示 §5 实验采用 cooperative，不能将前述任务结果归为 adversarial 模式收益。

## Evidence Ledger

以下均为作者 v1 原文转述、数字摘录与边界检查；独立核查者于 2026-12-28 对照 v1 原文确认 14 项证据边界，其中 C8 明确记录正文均值与主表复算的冲突，不表示独立复现。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | WO-TDL 每 identifier slice 固定有限 write-once registers，同值可重写；LTLf 只在本 slice 上解释，guard 不含 identifier；局部参数仅当前事件 | formal-scope | §3.2 pp. 5–7, §4.1 pp. 10–11, App. A | 转述：事件分三组，读写合法性与独立分片 | source-verified |
| C2 | Ext 判断 sound/complete/terminating 以数据理论 Boolean closure、existential closure 与 decidable SAT 为条件；bounded witness，QE 成功才无需 solver；表最坏指数于寄存器数 | formal-conditions/complexity | Lemma 4.3 pp. 11–12, §4.2.2–4.2.3 p. 13, Theorem 4.4 p. 15, App. C | 转述：单写保证循环可删除；编译与在线判断分离 | source-verified |
| C3 | 同调用可行参数、目标不可达、最短 k0 内前置序列；超界给可行下一步；证明精确义务与 witness，反馈生成仍可能求解；horizon 3 或4 | mechanism | §3.4 pp.8–9, §4.3–4.5 pp.13–16, App. D/E, H.6 p.41, App. K p.43 | 转述：先用 Ext，再 occurrence/product，按长度查表，solver 填参数 | source-verified |
| C4 | cooperative 只存在合规后缀；game 四条件、winning 起点、实际终止需要策略，losing 回落 best effort，主实验证 cooperative | theorem / evidence-boundary | §3.5 p.10, App. F.1 p.29, F.3 p.31, F.6 p.35 | 转述：环境的所有声明且 well-formed 应答；不保证任意现实变更 | source-verified |
| C5 | τ² 50+114 tasks、一次/arm、200 steps/10 tool errors、guarded turn 3 attempts、平均 reference agent calls 2.8/1.1，telecom 用户额外 3.4；MANTRA43+63+47、40 calls 拒绝计入；6模型与同用户模拟器 | benchmark-setting | §5.1 pp.16–17, App. H.1–H.2 pp.37–39, H.4 pp.40–41, Tables 9–10 | 转述：明确样本量、任务类型、预算和用户模拟器协议 | source-verified |
| C6 | 合规指标统一回放 SteerGen 的 encoded policies，拒绝不计；独立 benchmark 计任务成功；Opus5.5 形式化后人工纠错且自由文本规则未编码；Agent-C 漏规则/DB依据不同，MANTRA95% unknown <7%剔除，Qwen sampling 亦可能不同 | measurement/benchmark-comparability | §5.1 p.17, §5.2 p.18, App. H.1 Table4 p.38, H.2–H.5 pp.38–41 | 转述：不同编码与求解预算、temperature 不全匹配；并非全部政策 | source-verified |
| C7 | τ² 12 组对最佳 baseline 10 改善2持平、最大 telecom GPT-5.6 Sol 64.91→83.33；MANTRA 17/18 改善、均值+10.03pp、最大 Qwen Operations40.43→57.45；负例81.40→79.07、无约束违规11.63 | comparison | §5.2 p.18, Tables 1–2 pp.18–19 | 转述：按 domain×model 最佳外部 baseline；两套 guard 编码违规率0 | source-verified |
| C8 | 可行动反馈同一 monitor 对 Boolean verdict 26/30 改善、4持平；正文报告+4.81pp但主表逐组等权复算约+5.11pp、按样本合并约+5.21pp，聚合差异未解释；最大 Qwen Sneaky55.81→72.09（43题的24→31）；Cabin +15.87、Telecom +14.04 | matched ablation | §5.2 RQ2 p.18, Table 1 p.18, Table 2 p.19, App. H.3 p.40 | 转述：相同 monitor 和预算但反馈改变后续动作，主表单次；均值冲突未解释 | source-verified |
| C9 | Table5 仅6/30组3 seeds：GPT-5.6 Sol、GPT-6 Luna×telecom/cabin/operations；exact sign test 对 unconstrained/DynaGuard，不是 No-Feedback，其余一遍 | statistical-scope | App. I p.41, Table 5 p.42 | 转述：受预算限制的抽样重复与配对检验 | source-verified |
| C10 | 每 trace Ext1.6–4.2ms、反馈10.3–72.9ms、whole12.7–80.9ms；offline Ext0.01–2.92min/8 workers，feedback 每 action 最高44.74min/单核；Agent-C 204/1451ms、Operations>250s；QE 消融倍率 | runtime/efficiency | §5.2 Table3 pp.19–20, App. J Tables6–8 pp.42–43 | 转述：计时范围与离线编译成本；并非总任务延时 | source-verified |
| C11 | Qwen τ²模型调用 2549/2628/2537（SteerGen/no feedback/unconstrained）; MANTRA 提议 960/1561，拒绝268/858（SteerGen/no feedback）；API cost 估算不含全部成本 | resource comparison | App. M Tables9–10 pp.45–46 | 转述：拒绝计入，缓存/推理 token included，GPU 与 simulator 排除 | source-verified |
| C12 | App. L 未明确列出模型子集的剩余失败中 telecom 97/151、MANTRA70/156 未触发任何拒绝，例子是合规转人工但未修手机设置；未证明跨任务经验积累或 GUI 泛化 | negative evidence | App. L pp.44–45; §5、§7 | 转述：规则未覆盖的步骤不会由反馈修复 | source-verified |
| C13 | game 实现对照显式 solver 40 随机有限域 policies，24 个生成 policies 的 448 棵 strategy trees 检查；增广 operations variant 编译23/3.5s，5868 entries 中522严格更强；主实验 cooperative | formal validation scope | App. F.6 p.35 | 转述：实现与策略树验证不同于大模型 adversarial benchmark | source-verified |
| C14 | Python 实现与 code URL 由原文给出；政策 encoding 计划随 artifact release 提供，不将 URL 声明解读为独立代码/许可证审计 | artifact | §5.1 p.17; App. H.6 p.41; p.3 footnote | 转述：作者声明 GitHub repo、MONA/LTLf2DFA、Z3 | source-verified |

## Strengths & Weaknesses

**Strengths.** (1) 不是用另一个 LLM 反复猜测为什么失败，而是在精确形式化的策略范围内直接返回可执行的修复线索，能解释 boolean verifier 与完整反馈的受控差异；(2) 把验证的时序前瞻性和对当前目标的可恢复性区别开，允许在实际不可逆调用之前拦截；(3) 正式证明、表预编译及 QE ablation 给出了即使上下文很长也无需反复把完整历史传给 checker 的实现路径；(4) 提供主任务成功率而不是仅展示自身 monitor 的 0 违规，保留了负迁移的反例。

**Weaknesses.** (1) 可判定性依赖固定、只写一次的跨事件数据和独立 slice；GUI 的任意窗口/文件修改、并发与多次更新的组件状态、从视觉中识别用户目标，未天然满足这些约束。必要时需要额外可信事件抽取与状态归约，其正确率与成本尚未验证。政策外的真实语义错误不能被拒绝所触发的 feedback 发现；零违规率是对自己编码并重放同一 monitor 的闭环一致性，而非政策完整性的独立证明。(2) 规则自动形式化再人工核对，属于前置特权资源；只适合政策能表述且可摊销的领域，不能据此称无人工、低成本开放任务迁移。Agent-C 跨 guard 比较同时改变 DSL、规则覆盖、数据访问、可能的采样协议，须以 No-Feedback 消融为更可靠归因，且未有 equally informative 的自然语言反馈对照。(3) 主 benchmark 的 cooperative 设置是对环境可延伸路径的存在性，而不是外界真实状态都受控制；即便 game 检查保留 winningness，也需要策略保证进展，未见与真实设备/动态 GUI 的故障率或 end-to-end 安全实验。(4) 单任务内的拒绝后提示和合规重规划不是 self-evolution：无从上一任务提取持久可执行技能、跨任务变体迁移、旧能力保持/revision、或部署时固定基座的演化轨迹检验；有限 seeds 也没有复测该问题。(5) 在线速度极好需绑定预编译、QE、实际规则规模和独立 trust boundary；不能把每 trace guard latency 直接说成 agent 任务缩短同样倍率。

## Mind Map

```mermaid
mindmap
  root((SteerGen))
    Problem
      Temporal data dependencies
      Prevent irreversible dead ends
      Rejection without recovery guidance
    Method
      WO-TDL event slices and write-once registers
      Symbolic DFA and Ext tables
      QE offline
      Valid parameters and missing prerequisites
      Game semantics for declared responses
    Results
      Matched No-Feedback comparison
      Separate completion and encoded violations
      Runtime and offline compilation
      No-refusal failures and persistence gap
```

## Notes

用于 GUI/robot-use 研究时最值得借鉴的不是把所有操作写成刚性逻辑，而是将独立验收拆为“当前后置条件、是否还有可行后续、恢复线索、最终真实目标”并匹配状态证据。若要研究跨任务自演化，可以在固定底座、初始界面及交互/推理预算的不同回合中独立测：同任务在线反馈、持久技能复用、在未见 UI/场景变体的结果、学新后旧技能的保持率及额外验证成本。SteerGen 本文不提供这一证据，主任务为结构化 API 工具调用，不应因 telecom 模拟用户有设备工具而直接路由成 computer-use core。另一个可以直接检验的问题是：在同一 verifier 判据、相同模型和预算下，形式化最短修复 witness 与自然语言但信息量相同的可执行建议之间是否仍有收益；这里同 monitor 消融只回答“提供操作性反馈是否有帮助”。
