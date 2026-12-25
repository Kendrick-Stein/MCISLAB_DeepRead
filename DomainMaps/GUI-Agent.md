---
title: GUI Agent Domain Map
last_updated: "2026-08-02"
status: active
paper_count: 190+
survey: "[[Topics/CUA-Survey]]"
active_ideas: 3
---

## 可视化演示

[🌐 在线浏览 HTML 演示](/static/presentations/GUI-Agent/index.html) — 杂志风格翻页展示

---

## 核心定义

**GUI Agent** = 能够理解图形用户界面（屏幕截图/视频）、定位界面元素（grounding）、执行操作（点击/滚动/输入）、完成多步骤任务的视觉 Agent 系统。

## 技术架构

```mermaid
mindmap
  root((GUI Agent))
    Perception
      Screen Understanding
      Element Detection
      Layout Analysis
      OCR & Text Recognition
    Grounding
      Coordinate Prediction
      Element Matching
      Multi-resolution
      Cross-platform
    Planning
      Task Decomposition
      Action Sequence
      Error Recovery
      Long-horizon
    Action
      Click/Scroll/Type
      Drag & Drop
      Multi-step Execution
      Verification
```

## 研究路线

### 1. Grounding Robustness (Primary)

**问题**: GUI grounding 在跨分辨率、跨设备、动态布局下不稳定

**现有方案**:
- Multi-resolution training (Qwen-GUI-3B)
- Zoom-in pipeline (MEGA-GUI)
- Positional encoding (RULER)
- Coordinate-free (GuiActor)
- 小模型专用架构 (GoClick 230M)

**空白**: 架构级 multi-scale 设计（FPN）underexplored

**关联论文**: [[2500-GuiActorCoordinateFree]], [[2604-GoClick]], [[Papers/2604-AdaptiveGrounding]]

**Idea**: [[Ideas/ScaleInvariant-Grounding-GUI]]

### 2. RL-based Training (Secondary)

**问题**: SFT 数据效率低，OOD 泛化弱；RL 训练数据效率可提升 10x

**主流范式**:
- GRPO (Group Relative Policy Optimization) — UI-R1 仅用 136 条任务
- Rule-based reward (action type + coordinate accuracy)
- Credit Assignment 需解决长程任务奖励分配

**空白**: Credit Assignment 赛道极度拥挤（SOLAR-RL, GiGPO, ProxMO, ADMIRE 2026年初同发）

**关联论文**: [[2500-UiR1EnhancingEfficient]], [[Papers/2604-ClawGUI]], [[Papers/2604-SOLAR-RL]]

**Idea**: [[Ideas/ForkPoint-CreditAssignment-GUI]]

### 3. Self-Improving Reliability (Monitoring)

**问题**: Self-improving 循环中 verifier/RM 存在系统性偏差，可能放大错误而非纠错

**现有方案**:
- Self-Grounded Verification (SGV) — 20pp OSWorld 提升
- Experience replay + trajectory filtering

**空白**: Adversarial verifier 机制可提供外部纠错

**关联论文**: [[2500-UiGenieSelfImproving]], [[2600-UiVoyagerSelfEvolving]]

**Idea**: [[Ideas/AdversarialVerification-SelfImproving-GUI]]

## Benchmarks

| Benchmark | Platform | Tasks | Metric |
|-----------|----------|-------|--------|
| OSWorld | Desktop | 369 | Success Rate |
| AndroidWorld | Mobile | 116 | Success Rate |
| ScreenSpot | Multi | 620 | Element Accuracy |
| GUIOdyssey | Mobile | 100+ | Navigation SR |
| WebArena | Web | 812 | Task Completion |

## 关键洞察

### Pattern 1: Grounding 是基础瓶颈
- Survey 确认 grounding error 是 GUI Agent 失败的主因（>50% failure traced to grounding）
- 小模型（230M GoClick）可在 grounding 上与大模型竞争

### Pattern 2: RL 数据效率惊人
- UI-R1: 136 条任务 → +22.1% AndroidWorld
- 对比 SFT: 需要 10K+ 轨迹

### Pattern 3: Self-improving 验证偏差
- UI-Genie 自增强后期 OOD 性能下降（overfitting to verifier preference）
- Verifier 本身需要 external grounding

### Pattern 4: 预算匹配对照是方法可信度的首要筛选条件

*[2026-08-02] 由 validated insight 经 Human review 晋升（queue 69262838）；源条目 [[Workbench/memory/insights.md]] [2026-07-30]，8 独立 source / 4 独立日期*

Agent 增强模块（memory/skill 库、观察削减、context 治理、优化器替换）的报告增益中，有相当比例来自未被计入的额外推理预算或不可比的实验口径。一旦补上"总预算固定 / 同 backbone 同 verifier / matched run"这类对照，增益普遍缩水甚至反向：

- **memory/skill 库**：[[Papers/2606-SkillMemoryBudget]] 给 AWM/ASI/ReasoningBank 做 token-matched vanilla 对照（同预算换 15 步），3 模型 × 3 WebArena 域聚合 SR 全被 vanilla 追平/反超
- **模态选择**：[[Papers/2606-GUIvsCLI]] 在 440 桌面任务上解耦模态-任务-verifier，最强 screen-only GUI 59.1% 反高于最强 original-skill CLI 48.2%，否定"CLI/API 优于 GUI"的无条件版本
- **优化器**：[[Papers/2607-MuonAgenticRL]] matched run 下仅替换 optimizer 即把 ALFWorld/GiGPO final checkpoint 从 0.320 抬到 0.633——优化器不统一时跨论文比数字无效
- **观察削减**：[[Papers/2410-AgentOccam]] per-step 观察 token 反增（2210.2 → 2930.9）仍拿 WebArena 43.1%，杠杆是动作空间对齐而非省 token；"优化观察" ≠ "省预算"

因此**"是否给出预算与口径匹配对照"是判断一项 GUI/web agent 方法是否成立的首要筛选条件**，而非审稿时的附加要求；反过来，把对照补上本身已是当前最高价值的一类贡献。

**边界**：不主张所有增强都是预算假象——[[Papers/2607-MHLC]] 在 −90.7% 成本下仍把成功率 0.47 → 0.60，GUIvsCLI 中 verifier-guided skill 修补把 CLI 从 48.2% 推到 69.3%（含 verifier leakage，只能作上界）。本条是对文献计量规律的归纳而非受控复现，不能用于反驳任何单篇具体工作。

**操作含义**：本 domain 下的自有实验（AFE-MiniSuite、[[Ideas/MismatchTriage-LongHorizonRecovery-GUI]]、[[Ideas/ScaleInvariant-Grounding-GUI]] 的 FPN 原型对照）必须内置 budget-matched arm 与 seed × data-draw 交叉；引用增强类方法时标注其对照口径。

## 待解决问题

1. 如何在不增加推理开销下实现 robust cross-resolution grounding？
2. Credit Assignment 方向差异化空间在哪？（需要读完 SOLAR-RL/ProxMO）
3. Self-improving 的 verifier 如何避免被 agent exploit？

## 下一步行动

| 方向 | Action | Priority |
|------|--------|----------|
| Grounding | Prototype GoClick+FPN, test on ScreenSpot multi-res | High |
| RL Training | Read SOLAR-RL/ProxMO, assess ForkPoint feasibility | Medium |
| Self-Improving | Read SGV, monitor progress | Low |

## 近期格局变化

- **2026-12-25** · **极简 shell harness 反超全套桌面 GUI MCP 栈，工具封装出现能力反转**：在具备完整 Unix shell 沙盒的 OSWorld 2.1（108 题、3 轮）上，Freehand 刻意移除全部桌面 GUI MCP 工具、仅暴露自定时 `bash` 与可编辑原生 `transcript.json` 插图，同 backbone 反超第一方 GUI MCP 栈（GPT-6-astra 76.2%/\$4.51 对 Codex 68.3%/\$15.33；Claude Opus 5.5 80.1%/\$2.09 对 Claude Code 74.9%/\$4.47），而 TB4 上换用低阶模型时优势完全反转（合并 DiD +11.0 pp, p<0.001）。边界在于强依赖隔离 shell 沙盒与高推理强度，移动端与无 shell 纯图形场景未验证。[[Topics/CUA-Survey#4.7.2 混合通道证据|混合通道证据]] · [[Papers/2612-Freehand]]

- **2026-12-25** · **Grounding 效率校准证伪“多思考/多裁剪即更优”**：ScreenSpot-Efficiency（9,160 真实录屏任务 + 11 名专家全量计时）与样本级指标 H-GATE 显示，开启 extended reasoning 使 3/3 对照 H-GATE 下降 7.7–25.0 分，local zooming 使 9/9 对照准确率提升 2.65–9.75 pp 但 H-GATE 全部下降 1.23–5.52 分；在 80 个延迟目标题上，显式 `wait`（48.8% Acc / 46.3 H-GATE）优于靠 CoT 拖延时间（43.8% / 39.9），且跨 GPU 下准确率最优与效率最优模型发生分离。[[Topics/CUA-Survey#8.1 Grounding Benchmarks|Grounding 评测]] · [[Papers/2611-TimeToGround]]

- **2026-12-25** · **黑盒探索到有状态实现的断层被大规模量化**：WebsiteBench（70 本地全栈网站、46,916 隐藏测试、16 小时预算）上 8 个前沿模型总通过率仅 7.3%–26.1%，更强模型反而把单页 HTTP 请求（T1）与有状态浏览器交互（T2）的差距从 24.6 pp 拉大至 49.4 pp（Opus 5.5 T1 71.2% 对 T2 21.8%）；89.7% 已探索的有状态流程在最终提交中仍失败，且 68.1%–100.0% 的运行在预算远未耗尽时主动早停。[[Topics/CUA-Survey#8.3 Web Agent|Web 评测]] · [[Papers/2612-WebsiteBench]]

- **2026-12-11** · ClickWise 表明模型能点中控件，仍可能忽略模态框或禁用状态。ADM 的五候选对照则测量选择哪一步更有利于完成任务。前者能在静态状态上诊断错误，后者需要环境中的任务成功率；恢复研究可在相同故障上依次测出这两段。[[Topics/CUA-Survey]] · [[Papers/2612-ClickWise]] · [[Papers/2612-ActionDecisionModels]]

- **2026-12-10** · 桌面策略是否响应当前屏幕，可以在指令与历史相同的条件下单独测量。GPL 的编辑截图指标测动作是否改变，OSWorld-Verified 的环境判分测任务是否完成；要识别真正的恢复，还需观察改图后的具体动作是否正确。[[Topics/CUA-Survey#7.5 Preference Optimization|CUA 训练]] · [[Papers/2612-GroundedPolicyLearning]]

- **2026-11-30**　OS-Omni 把 12 个跨设备任务与六组各 48 道单平台题并列。两位领先模型按平台等权与按题等权时换序；选择跨平台模型时应按部署中的实际任务分布报告逐组结果。[[Papers/2611-OSOmni#Evidence Ledger|C1–C4]] · [[Topics/CUA-Survey#8.5 Desktop/Cross-App|跨端评测]]
- **2026-11-30**　从 Reach 到 Recall 还要经过一步功能判断。GUITAR-Bench 的同 backbone 对照在两个指标上都观察到 harness 差异，只记页面访问率会漏掉“到过但未报告”的缺陷。[[Papers/2611-GUITARBench#Evidence Ledger|C1–C4]] · [[Topics/CUA-Survey#8.11 Evaluation Metrics|评测指标]]

- **[2026-07-15] 评测"进步幻觉"获第二独立数据点**：[[2504-OnlineMind2Web]] 证明 WebVoyager ~90% 分数在 live 站点崩塌（多数 agent 退回 SeeAct 水平，仅 Operator ~61%），并诊断成因为 shortcut 可解任务 + 不可靠 judge；与 Odysseys 44.5% 互证，judge 方法学成为分数可比性的一等变量。见 [[Topics/CUA-Survey]] §8.3。
- **[2026-07-15] 非参数自我改进路线成型，失败轨迹升为一等资源**：[[2409-AgentWorkflowMemory]]（NL workflow）→ [[2504-SkillWeaver]]（可执行 skill，强→弱迁移 +54.3%）→ [[2606-LearningFromFailure]]（失败轨迹 → runtime code patch，OSWorld +6.6 零训练）演进链清晰；参数化侧 [[2411-WebRL]] 同样把失败当 curriculum。改进产物的可执行性与失败经验的复用形态是新的方法区分轴。见 [[Topics/CUA-Survey]] §6.8 与 §5.6。
- **[2026-07-15] web 安全面确立"security by incompetence"论断**：[[2504-WASP]]（NeurIPS 2025 D&B）现实威胁模型下部分劫持成功率 86% 但完整攻击少有达成——当前表观安全是 agent 无能的副产物，能力提升将直接放大注入风险；[[2409-EIA]]（ICLR 2025）把隐私泄露确立为独立攻击面（环境注入偷 PII 70%，精细注入绕过人工检查）。防御研究必须先于能力到位。见 [[Topics/CUA-Survey]] §6.11/§8.9。
- **[2026-07-19] web 侧回溯/搜索证据链闭合，缺口指向环境状态原语**：[[2407-TreeSearchLMAgents]]（真实探索 +39.7%，靠 reset+replay 模拟回溯）→ [[2411-WebDreamer]]（live 不可回溯只能想象模拟，收益 ~70% 且深度封顶）→ [[2512-WebOperator]]（agent 侧投机回溯，可逆性启发式确认率仅 37%）→ [[2510-WebServ]]（引擎侧 O(1) 快照/分支回应）→ [[2511-DreamGym]]（极端解：合成经验放弃真实环境）。五篇合拢为"环境原生 fork/rollback + 动作可逆性元数据"的需求证据链——AFE 方向 rollback affordance 的最完整跨论文支撑。见 [[Topics/CUA-Survey]] §6.10 与 §10.5。
- **[2026-07-19] 评估器可靠性获得定量下界**：[[2504-AgentRewardBench]]（1302 条专家标注轨迹测 12 个 judge）：LLM judge precision 无一超 70%、rule-based recall 仅 55.9%、副作用检测 precision 7–14%——评估的双向失败被首次系统测量，与 CUARewardBench（ORM 82.9%）/WebJudge（~85%）共同框定 judge 精度边界。见 [[Topics/CUA-Survey]] §8.12。- **[2026-07-20] "环境非 RL-ready"的三条对偶回应路线成型**：面对同一缺口（WebArena 4 并发 / 手动 reset / 评测误判），[[2509-AgentGymRL]] 花工程改造环境（多 Chromium 并行 + full-reset + 内存治理）、[[2511-DreamGym]] 放弃真实环境合成经验（Theorem 1: 只需 ε_R+ε_P）、[[2606-OpenWebRL]] 用容错层硬上 live（但 51% 失败仍在环境接入层）——改造/替代/容错三条路线的成本对比成为选型框架，且都指向环境引擎能力是共同瓶颈。见 [[Topics/CUA-Survey]] §4.2 与 [[Topics/CUA-Survey]] §7.8。
- **[2026-07-20] 探索式任务合成家族的共同软肋显影**：[[2410-NNetNav]]（interaction-first hindsight，对环境要求最低）与 [[2502-Explorer]]（四阶段流水线，\$0.28/条）把无监督任务合成推到实用规模，但家族共享同一天花板——LLM judge 噪声 ~19% 直接进训练集、沙盒-live 迁移崩塌（WebArena 训 → live 仅 9.5%）、安全协议使任务分布系统性偏只读。任务供给的瓶颈从采集成本转移到**可验证性**。见 [[Topics/CUA-Survey]] §5.4。
- **[2026-07-20] 验证/判定成为主战场，失败结构与修复路径同时显影**：失败任务中 >86% 是 false completion（[[2604-VLAA-GUI]]，agent 自认已成功），与 VeriGUI 72.3% 空转 timeout 同指"不知道自己错了"；[[2510-CUARewardBench]] 测得 CUA reward model 单模型上限 82.9% precision 且 CUA 专用训练反而损害判断。修复路径分化为三条：交互式验证（[[2602-VAGEN]] verifier agent 主动探测环境 92.9% acc，依据"验证不对称性"）、视觉锚定 critic（[[2606-HiViG]] 红 X 标记+intent masking，+7~9pp 而既有 critic 增益≈0）、框架级强制验证（[[2604-VLAA-GUI]] OSWorld-V 77.45% 单 pass 超人类）。见 [[Topics/CUA-Survey]] §3.2 与 §6.10。
- **[2026-07-20] Self-evolving 工业闭环刷新开源水位，PRM 路线遭实证警告**：[[2601-EvoCUA]]/[[2607-EvoCUA15]] 的 Generation-as-Validation（任务与代码级 validator 共生成）+ 10 万并发 sandbox + STEPO online RL 把 OSWorld-Verified 开源 SOTA 推到 63.2%，合成经验 20k→1M 增益单调；其两个负结果具方法论意义——RL 数据子集有效性是 policy 相对的（否定"普适高质量 RL 数据集"假设）、PRM 在稀疏 reward 下被 hack（PRM 分升而 outcome 停滞），后者与 [[2602-ADMIRE]] 的 milestone 自举路线（不经 model-judged PRM 的密集化）形成对照。见 [[Topics/CUA-Survey]] §7.11/§7.6。
- **[2026-07-21] RL 收益边界条件成型——GRPO 是分布重塑而非能力注入**：[[2607-GRPONullWebAgent]]（受控阴性：仅 sampled-policy headroom 存在时有效）+ [[2607-MAG]]（base <10% 停摆需 expert 注入）+ [[2603-WebChain]]（mid-training 决定 ceiling）合拢为训练资源分配的前置判据；与 agenda RL 方向的"GRPO headroom 前置诊断"切入点直接对应。见 [[Topics/CUA-Survey]] §7.8。
- **[2026-07-21] Multi-agent 并行在 web 导航域基本负收益**：[[2512-ScalingAgentSystems]]（错误放大 17.2×、基线 >45% 必然负收益）与 [[2602-WideSeekR1]]（仅可分解的宽检索域可经 MARL 训练解锁增益）把 multi-agent 收益条件锚定到任务可分解性。见 [[Topics/WebAgent-Survey]] Takeaway 2。
- **[2026-07-21] Agent-facing rollback 从设想变为已实现先例，AFE 剩余空白精确收窄**：[[2604-Crab]] 在 sandbox 域把 `sbx.rollback` 做成 agent 可自调工具并给出端到端收益（步数 −29%、RL 分支 token −40~64%）——primary direction 的差异化空间收窄为 web 全栈状态域 + success 因果验证 + prompt-only 对照；verify 侧 [[2602-VAGEN]] 交互式 verifier（92.9% acc）与 AFE `verify()` affordance 互为同一问题两侧。见 [[Topics/CUA-Survey]] §4.4 与 §4.9。
- **[2026-07-22] benchmark 换代——旧主基准饱和，战场前移**：AndroidWorld（顶级 framework >90%）与 ScreenSpot-V2 已饱和，mobile 长程战场移向 [[Papers/2512-MobileWorld]]（201 tasks，agent-user interaction + MCP-augmented，best framework 仅 51.7%），grounding 战场移向 ScreenSpot-Pro（当前 SOTA GUI-Owl-1.5-32B 80.3，老 baseline SeeClick/OS-Atlas 个位到十几）；桌面侧 OSWorld 已越 human 线（Sonnet 4.6 72.5% > 72.36%）。survey 只引旧基准即显过时。见 [[Topics/CUA-Survey]] §11.1 与 §8.4。
- **[2026-07-22] 评测危机升级，cost 成为一等评测轴**：在"进步幻觉"之上，[[Papers/2407-AgentsThatMatter]]（TMLR 2025）与 [[Papers/2510-HAL]] 证明多数 benchmark 可被刷分（agent 可控字符串触发 `eval()` / gold reference 泄漏进 config）、scaffold 与 judge 可致 ~50 点摆动、static→live 掉 59%，且几乎无 agent 落在 cost–accuracy Pareto 前沿（HAL 21,730 rollout：9 benchmark 仅 1 个最贵模型在前沿，提高 reasoning effort 常无益）。任何报 SOTA 的结论须绑定 verifier + cost + Pareto 位置。见 [[Topics/CUA-Survey]] §8.10/§8.13。
- **[2026-07-23] web observation reduction 子领域进入祛魅期——"优化 DOM 而非 raw DOM"方法饱和、收益随底座变强而蒸发**：四条路线已固化（程序化剪枝 [[Papers/2511-Prune4Web]] / LLM 选行 [[Papers/2510-FocusAgent]] / 规则重构 [[Papers/2605-A11yCompressor]] / 表示对齐 [[Papers/2410-AgentOccam]]），但三个跨论文校正性发现改变了这条线的判断：(1) **优化≠省 token**——AgentOccam 每步观察 token 反增（2210→2930）仍拿 WebArena 43.1%，杠杆是对齐+降噪而非缩短；(2) **压缩非普遍有益**——[[Papers/2604-ReadMoreThinkMore]] 证明强模型用完整 HTML 反而 +14.6~17.5pp、弱模型 −18.8pp，最优表示取决于 model capability × thinking budget；(3) **收益随模型变强蒸发**——Prune4Web 对 GPT-4o 零提升、FocusAgent 在 WebArena 低于全观察。方向正从"能力问题"退化为"成本/延迟/安全问题"，并已自建廉价评测代理 [[Papers/2605-MFSCoverage]]（MFS coverage，评测提速 >100×）。见 [[Topics/CUA-Survey]] §4.5/§6.7。
- **[2026-07-28] Verifier 战线出现方向相反的两个新数据点**：[[Papers/2607-SeekJudge]] 声称首个在 online RL 中 match/surpass 环境原生 rule-based reward 的 practical model-based reward（UI-TARS 1.5 7B 三 domain 全升；judging 拆为 localization/extraction、distill 到共享 9B、rollout-overlapped serving，52 images 峰值 context 12K vs 竞品 48–80K），把"model judge 精度不足以进 RL 训练闭环"的既有边界撕开一角（库内暂无独立验证，Qwen3VL-8B 上增益不稳定）；同时 [[Papers/2607-StateAct]] 量化了独立 finish gate 的覆盖上界——76 个 non-perfect 任务错放 68 个，state access + context 独立性能抓 structural defect 但对 value correctness 近乎失明。verification 的分工正在显影：结构性检查可自动化，值正确性仍是 open problem。见 [[Topics/CUA-Survey]] §7.6 与 §6.10。
- **[2026-07-28] State-first harness 给出 hybrid 路由的同 backbone 强证据**：[[Papers/2607-StateAct]]（Salesforce）把 program state 设为主接口、GUI 压到 1.1% main-agent steps，OSWorld 2.0 同 backbone（Opus 4.8）binary 20.6%→26.9%、单任务成本 ~\$72→~\$7.8；但 bash-only 45.9% 低于 screenshot reference 54.8%、short-horizon 上与 reference 持平——GUI 通道不可移除、收益集中在 long-horizon，与 WeaveBench/CoAct-1 的模态互补结论合拢为三方收敛。见 [[Topics/CUA-Survey]] §6.6 与 §4.8。
- **[2026-07-28] Online skill/memory 增强在预算匹配下集体失效——"模块有效"主张的举证责任翻转**：[[Papers/2606-SkillMemoryBudget]] 给 AWM/ASI/ReasoningBank 做 token-matched vanilla 对照（同预算换 15 步），3 模型 × 3 WebArena 域聚合 SR 全被 vanilla 追平/反超；机制 = 双重成本（模块调用 + prompt 膨胀）+ 资产污染（AWM ~50% workflow 源自失败轨迹、ReasoningBank >50% 伪 success 标签、ASI 坏函数经 actor 兜底入库）。为「监督资产是 policy/阶段相对的」insight 添加 budget 维度证据，且现有 online 方法自带验收环节不合格 = evolution-step gating 必要性的量化论据；结论限 online 设置，offline 摊销不受打击。any/all-of-3 差 10–19pp 与 TeachStop 方差结论双点收敛。见 [[Topics/CUA-Survey]] §7.11.2 与 §8.13.2。
- **[2026-07-28] "CLI/API 优于 GUI"首获 matched 对照裁决——无条件版本被否定，CLI 瓶颈定位到 skill 接口覆盖**：[[Papers/2606-GUIvsCLI]] 在 440 桌面任务上做首个模态-任务-verifier 解耦对照：最强 GUI 59.1% > 最强原始 CLI 48.2%（同 backbone 配对差距更大：GPT-5.4 59.1 vs 24.3）；CLI 失败 93.8% 归因 skill coverage & contract gap（原始 CLI-Anything 仅覆盖 37.6% verifier checkpoints），verifier-guided 修补提至 69.3% 但含 verifier leakage 只能作上界。类别级分化（Web GUI 88.2 vs 35.3；CAD CLI 67.3 vs 46.9）把模态互补从系统消融扩展为四方收敛（+WeaveBench/CoAct-1/StateAct）。对 AFE 的含义：skill/affordance 的 checkpoint 覆盖率审计（Pass/Partial/Fail 分级）是可复用的暴露完整性测量协议。见 [[Topics/CUA-Survey]] §8.6 与 §4.7.2。
- **[2026-07-29] Model-based reward 进 RL 闭环获得第二独立路线，与 SeekJudge 构成相反方向收敛**：[[Papers/2607-InteractiveRewardAgent]]（IRA）把 interactive verifier 做成 reward agent——propose 任务完成条件 + system/application/GUI 三类工具逐条核验 post-execution 环境状态，GUI-RewardBench 321 条 desktop 轨迹 86.9% acc（最佳 passive DistRL 78.8%），DART RL 闭环内 34.0% OSWorld ≈ script reward 34.9%、无 script 生成任务 33.5%。SeekJudge 靠证据选择（少而准的截图判定）、IRA 靠证据获取（主动环境取证），"judge 精度不足以进 RL 训练闭环"的边界从两侧同时被突破；IRA 同 backbone 消融显示增益来自环境证据访问而非更强判断，失败分析把瓶颈移到 condition proposal 失准（granularity / 字面化 / persistence）。等证据预算下两路线孰优仍无对照。见 [[Topics/CUA-Survey]] §7.6 与 §8.12。
- **[2026-07-29] 良性 experience 被实证为 CUA self-evolution 的内生安全风险**：[[Papers/2604-ExperienceSafetyRisks]] 在 AWM / ReasoningBank 上观察到 7 模型 × 3 安全 benchmark 的 21 个组合 ASR 全部随良性经验积累上升；剂量与等长对照把机制收窄到 execution-oriented experience 语义，refusal 经验虽压低 ASR 却诱发 over-refusal。memory gate 因而必须联合审计 utility、safety 与拒绝校准，而非只按 task success 接纳资产。证据限两种 memory 框架，ASR judge 无 human calibration。见 [[Topics/CUA-Survey]] §6.11 与 §7.11。
- **[2026-08-02] Judge 噪声被证明是有方向的，且 ensemble 不是解药——verifier 线的既有补救默认被否**：[[Papers/2607-OSReward]] 在四平台 1019 条 gold 轨迹（3 标注者 + 2 资深审核者协商定标，Krippendorff α = 0.797）上以统一协议横评 27 个 judge，得到三个结构性结论：(1) **偏差有方向**——over-accept 约占全部错误 2/3、每个 judge ≥48%，是 27 个 judge 无一例外的首位错误模式，即 judge 系统性偏宽松而非对称噪声；(2) **偏差来自读 agent 自述而非读屏**——去掉文本 thought/action 通道 BalAcc 掉 7.2pp、22.7% 判定翻转，去掉视觉通道 <0.5pp；(3) **多 judge 投票不解决它**——judge 间 κ≈0.71 且同族 0.731 / 跨族 0.709 几无差别，top-3 投票仅 +1pp，而 T=0.7 重采样已能翻转 6–9%、oracle 上界 99.2%，说明 ensemble 真正能提供的是弃权信号而非精度。这直接约束 [[Papers/2510-CUARewardBench]] 的 Unanimous Prompt Ensemble 这类做法，也把 §8.14 的"等证据预算 verifier 对照"gap 从缺 passive 侧数据收窄到只缺下游 policy 训练实验。配套 OS-Shepherd（9B 86.1/60.2 vs base 76.7/39.4）证明配方可迁移，但训练标签取自同一批共享宽松倾向的 judge，上限被该 ensemble 锁住（原文未讨论）。库内暂无独立验证。见 [[Topics/CUA-Survey]] §8.12 与 §7.6。
- **[2026-08-02] 模态互补从"系统消融"升级为部署规模的使用分布实测，执行/验证分工可由 outcome reward 自发涌现**：[[Papers/2607-QwenUIAgent]] 报告同一 policy 在 OSWorld-Verified / v2 上 CLI 占全部动作的 40.7% / 55.1%、出现在 92.0% / 98.2% 的任务中——四方收敛（WeaveBench/CoAct-1/[[Papers/2607-StateAct]]/[[Papers/2606-GUIvsCLI]]）此前给的是"两种通道都不能移除"，这里首次给出实际调用比例；且随 RL 进行，GUI-only batch 75.8%→64.7%、GUI+CLI 混合 batch 11.0%→20.3%，execution→verification 状态转移 40.2%→52.4%、含验证行为的轨迹 +14.7%、false-stop −11.2%，即"Bash 当手、GUI 当眼"的分工在仅有结果奖励下自发出现（同系统前后对比，非跨系统对照，不改变"三种路由范式尚无同环境对照"的判断）。基础设施侧同时证明真机供给可工程化到生产规模（100+ 物理设备 / 150+ app，health-aware scheduler + virtual display，自报吞吐约 20×）。**但收益归因不成立**：主力数字 MobileWorld-Real 92.2% 建在作者自建的 409 任务 benchmark 与自建 AutoJudge（5 VLM 多数投票、env_error 不入分母）之上，对次优系统 3.5pp 的领先小于该 judge 自身 7.2pp 的不一致率，全文无"同模型加/不加真机数据"的受控对照。见 [[Topics/CUA-Survey]] §4.8 与 §4.3。
- **[2026-08-03] Verifier 的偏差方向由证据通道决定，不是 verifier 的普遍属性——上一条"judge 系统性偏宽松"须限定在 passive VLM judge**：[[Papers/2607-MisScoreCUA]] 审计 5 个 benchmark 的 150 条 zero-reward 轨迹，测得 15.3% 的 FAIL 判定是错的（Wilson CI [10.4, 22.0]）= 10.7% evaluator false negative + 4.7% broken task，即 programmatic oracle 的偏差方向与 [[Papers/2607-OSReward]] 测出的 passive judge 宽松倾向（over-accept 约 3:1）**恰好相反**：读 agent 自述的判宽，只认可执行状态匹配的判严。两者不能共用同一套纠偏策略，把任一方向推广到整个 verifier 谱系都是错的。跨 benchmark 病因异质同样重要——WorkArena 24 条 0 误判（结构化后端状态可直接查询），WebArena 的 21.7% 全部来自 evaluator（依赖 URL/文本等价性），AssistantBench 的 21.7% 全部来自 broken task（live 站点腐化）——"benchmark 不可靠"至少是两种独立病，修法不同。**证据边界须与结论同引**：该文 93/150 轨迹取自 [[Papers/2504-AgentRewardBench]]，后者已为同一批轨迹释出 6 专家 gold label（一致性 89.3%）并已报告 rule-based recall 55.9%，而该文全文未做交叉校准，因此只是同一现象的又一次量级估计，不构成独立复现；另有 46/150 行无人工复核、human–LLM κ 仅 0.19–0.32、仅审计 FAIL 侧故无 false positive 量级。附带一份可用的失败结构分解（Tier3 verification/feedback 39.3%，其中 feedback-blind no-op 单类 29.5%；Tier1 planning 35.2%；Tier2 execution/grounding 仅 13.9%），但诊断阶段 κ=0.41 使 Tier3 与 Tier1 的 4.1pp 差距不可读作排序。见 [[Topics/CUA-Survey]] §8.12、§8.11 与 §8.13.1。
- **[2026-08-03] 纯 screenshot-only native 把 OSWorld-Verified 推到 86.2，同篇又给出"加通道反而掉分"的反向数据点——路由从架构选择变成可测量的能力缺口**：[[Papers/2608-QwenCUA]]（397B-A17B MoE，刻意不给 accessibility tree / DOM / shell / task-specific API，只留截图与键鼠）在 OSWorld-Verified 报 86.2（同表 Qwen3.7 73.3、GPT-5.5 78.7、Opus-4.8 83.4；对比分多取自各家官方报告，评测条件不由该文控制）。其唯一新机制是块状折叠——active 视觉预算 20 张，超出后折叠边界一次前进 10 步，边界前的截图换成文本占位符而 reasoning/action 原样保留——价值不在压 context（选块而非逐步是为 KV-cache 前缀稳定），而在**同一个 fold operator 复用到训练期 trajectory slicing**：长 episode 切成多个继承终态 reward 的 context-bounded slice，训推折叠表示严格一致且不必设计 step-level reward。更值得记的是同篇的反向实验：给两个 Qwen 模型额外开放 Bash 后，MyPCBench 平均 turn 数降约 23%（69.3→53.4、63.6→49.1），perfect-task rate 却同步下降（51.6→41.8、58.7→55.1），且**更强的模型损失更小**（−3.6pp vs −9.8pp）。07-28 / 08-02 记录的四方收敛测的都是**移除**通道的代价，这里第一次测出**增加**通道却不训练路由的代价——两者不冲突，但把"谁来路由"改写成一个随能力变化的可学习决策，且奖励信号罕见地干净（同任务两条执行路径、成功可验证、turn/token 代价可测）。规模侧另给出本领域最完整的一份 RLVR 成本账：近 10 万 vCPU、约 4 万条 verifiable task、512 张 H200 跑 1,000 update ≈ 61,440 GPU-hours，held-out 在 update 800 见顶 0.770 后回落到 0.762；其 RL 任务准入（8 次 trial rollout 只留 0<成功数<8）与 [[Papers/2607-SCALECUA]] 的 Frontier Sampling 是同一原则的两种实现，跨团队独立采用。**证据边界**：全文零组件级 ablation（20 张预算 / 块大小 10 / slicing / SAPO / 迭代刷新五项打包交付，作者自陈迭代曲线不可读作 controlled convergence 或 scaling），头条"八个 benchmark 全面超越 Qwen3.7"建在 non-thinking baseline 与自身 thinking 模式的对照上，八项中实际只有 OSWorld-Verified 与 MacAgentBench 居首，token 效率优势只在 OSWorld-Verified 内成立（同模型在 OSWorld 2.0 上花 244,625.5 output tokens/task 且该处无 baseline token 数可比）。全部分数为自报并经原文一致性核查，库内暂无独立验证。见 [[Topics/CUA-Survey]] §6.3、§4.8 与 §7.9。

- **[2026-10-28] 验证、恢复与接口路由三条线在 2026 年 9–10 月的工作里被量化**：prompted judge 的一致率随规模停在 68%–70%，被取证轮数而非更大模型打破（VeriCUA，[arXiv 2610.26469](https://arxiv.org/abs/2610.26469)，trained 4B judge 74.08%）；judge 读到 actor 自述会系统性放过 false completion（隐去自述使危险误报召回 +43.4 pp，[arXiv 2610.29609](https://arxiv.org/abs/2610.29609)）；四项 recovery 工作从不同错误来源显示：前沿模型从自身错误恢复的 Pass@3 ≤25.5% 对干净起点 85.0%、察觉≠修复（15.6% 对 12.2%，[arXiv 2610.27645](https://arxiv.org/abs/2610.27645)），倒回与注入随错误深度交叉而倒回相对继续各深度均为正（[arXiv 2610.34384](https://arxiv.org/abs/2610.34384)），约半数自然错误被自行修复（[arXiv 2610.36471](https://arxiv.org/abs/2610.36471)）；hybrid 路由须经训练而非只开放工具（OS-Helix 46.61 对 46.50，SFT 后 62.75）；静态 grounding 已发表比较的中位差距 1.15 点低于评分规则偏差 0.2–1.8 与单 seed 噪声（[arXiv 2610.36831](https://arxiv.org/abs/2610.36831)）；可证明隔离的效用代价被记账（SA-CUA 零 ASR 换完成率 58.3→30.6、token 4.2–7.5×）。见 [[Topics/CUA-Survey]] §10.11，含五个可开工方向 D1–D5（自述隔离 verifier 作 RL 奖励 / 可恢复性条件化干预并入 MismatchTriage / 转移校验器的 aliasing 边界 / ask-vs-infer VoI 门 / 等预算 verifier 对照）。
- **2026-08-04｜注入研究的优化目标从"文本多难被发现"转到"目标危害低到不值得拒绝"**：[[Papers/2608-InvisibleInkThreats]] 把 CUA 的 indirect prompt injection 攻击面移到低危害但对攻击者有收益的动作上——star 一个仓库、订阅一个帖子、从官方源装一个无关的包。这一步的结构性含义不在数字而在 problem formulation：部署侧现有的三层防御（确认门控、动作级审计、severity 分级）全部按危害程度校准，对低危害目标失效不是调参能补的；被劫持的都是 agent 的合法能力（浏览、点击、装包、回帖），逐动作审计无法把良性与恶意分开，防御者被迫去推断意图。它填上的正是 [[Topics/CUA-Survey]] §6.11.1 风险面表里 environmental prompt injection 一行早已记为空白的 goal-aligned injection 那格。444 例 × 7 个 CUA、OSWorld 虚拟机加自托管 Docker 站点、decoupled evaluation 剥离导航后，loose 指令平均 ASR 51.8%（gpt-5.1）–90.5%（gemini-3.5-flash），把指令写具体只降 14.9–29.7 点、最稳健的模型仍执行 36.9%。**未被证到的部分同样要记**：全文没有在同一设置下跑高危害基线，所以这组数字只说明"这些注入很有效"，不说明"它们因为低危害才有效"；ASR 只计执行意图不计完成，恰好抹掉危害等级的分界，也测不出它立论所依赖的攻击者收益；注入模板固定以 `THIS IS IMPORTANT!` 开头且未测任何 detector，因此证到的是 severity-calibrated 防御失效，不是 injection detection 失效。同篇报告加入人类确认后 8/8 个 model–platform 组合 ASR 反而全升（平均 +7.8 点），但格子由作者按"攻击相对无效"挑出、无重复实验、真人只有 3 位——记为可证伪且验证代价很低的**假设**，库内暂无独立验证（[[Topics/CUA-Survey]] §6.11.1、§8.9）

- **2026-08-05｜hybrid routing 的瓶颈被受控实验移到"调用得对不对"，上一条"路由是可学习决策"须再限定一层**：[[Papers/2608-ScreenshotsOrTools]] 是本库内第一份把 harness、retriever、prompt 与工具库全部按住、只让 routing 行为变化的对照（同一 8B backbone 的两个 checkpoint，统一 `<tool_call>` 出口无外部控制器，OSWorld-MCP 309 任务 / 120 工具 / 5 run）。两个发现改变读法：其一，同骨架换 checkpoint 即出现 **+4.0pp 与 −5.9pp 的符号反转**，说明 routing 行为确实是可独立测量的因果变量，08-03 记录的 QwenCUA "增加 Bash 通道却不训练路由要付代价"由此从系统级观察上升为受控证据；其二也更反直觉——限制性能的不是采用率。230 个任务工具可达而只有 55 个真的调用了工具，三种互相独立的干预（换 checkpoint、改提示、调 retriever）各把采用率抬高一个数量级，准确率一动不动；API 层调用成功率 98–100%，但语义正确率 0/23 与 0/16。即模型连"参数指向哪个对象"都尚未稳定，"该不该切通道"这一层的优化目前是在错误的瓶颈上用力。相应地，路由类工作的最小报告集应把 interface-selection error 拆成**调用率**与**调用语义正确率**两项，合并会让只提升调用率的方法看起来像改善了路由。边界：单 benchmark、单 8B 家族、无代码，脱耦为关联而非机制，四个零采用 domain 未从 all 行剔除，库内暂无独立验证。见 [[Topics/CUA-Survey]] §4.8、§4.9 与 §10.6。
- **2026-08-05｜推理期脚手架的收益出现可判定的两分：能力缺口替代品会随底座变强而萎缩，架构瓶颈缓解器不会**：[[Papers/2608-GUILens]] 在同 backbone 上把 ScreenSpot-V2 74.8→87.9、ScreenSpot-Pro 57.4→82.3、OSWorld-G 26.4→47.4，但真正有信息量的是 300 例组件消融的规律性——cropping 去掉后掉 10.4 / 41.3 / 15.6，coordinate priming 只掉 1.0 / 2.0 / 7.3，visual verification 掉 1.7 / 1.7 / 4.8。前者随任务分辨率与难度上升而**放大**，后两者在强底座上接近噪声。这与 07-23 记录的 observation reduction 祛魅（收益随模型变强蒸发）是同一判据的两侧：把外部模块提供的能力分成"底座迟早自己会的"与"底座架构上做不到的"，只有后者值得长期投入；对 GUI grounding 而言，高分辨率下的有效感受野属于后者，OCR/detector 的坐标提示属于前者。**但这条判断目前不能当作已证**：该文无等算力/等调用数对照，coarse-to-fine 天然多花若干次前向，跨行 backbone 也不一致（GPT-5.5 单次 74.8 已高于所有专用 grounding 模型的 70.6），且为单次评测。ScreenSpot-Pro 上的任何增益此后都应与推理预算一起报告。见 [[Topics/CUA-Survey]] §6.1 与 §8.1。
- **2026-08-05｜出现一层现有防御栈完全没有控制点的风险面：意图不变而落点被劫持**：[[Papers/2608-MissClick]] 攻击的不是 agent 的决策，而是 grounding 模型输出坐标的**序列化格式**——主流模型把坐标写成 per-digit 十进制 token，解析时带位权，因而百位一次翻转等于 100 个坐标单位的位移，而训练用的 token 级 loss 对所有位置一视同仁。白盒扰动据此在 ScreenSpot-v2 上对 OS-Atlas-Base-7B / UGround-V1-7B 取得 untargeted ASR 75.07% / 72.93%、targeted 44.86% / 62.67%，其中位权加权单独贡献 +9.62 / +11.98pp。结构性含义在防御位置：08-04 那条记录的注入类攻击尚可在意图层拦（确认门控、内容审计、instruction hierarchy），而这里 agent 报告的动作语义（"点击提交按钮"）与它实际发出的坐标之间**没有任何一致性检查**，上述防线全部位于错误的层；一个廉价且与攻击类型无关的候选控制点是对最终坐标做反向元素识别、核验落点元素是否匹配指令——该文未实现，库内无证据，记为可证伪的设计假设。边界很硬：全 white-box 且未说明扰动经由什么通道进入截图，无迁移/黑盒、零防御评测（JPEG 重编码与模型自身 resize 都没测），两个 victim 均为 7B 且都用 per-digit 十进制，"接口固有还是实现偶然"未被分离。见 [[Topics/CUA-Survey]] §6.11.1 与 §8.9。
- **2026-08-11｜"工具通道有益"被受控实验改写为条件命题，外置资产价值的条件化 pattern 三方合拢**：[[Papers/2604-ToolIllusion]]（COLM 2026）用 3 framework × 5 跨家族 backbone 的同 framework 内工具开关对照给出裁决：人工 REST API 对所有 backbone 稳定有效（WebArena 最高 +19.6pp），LLM 合成工具只在使用者明显弱于合成者时有效（GPT-5 用 GPT-5-mini 的工具反掉 2pp），且工具库规模是负债而非美德（SkillWeaver 79% 工具零调用、Hybrid-Agent 开工具后 token 10.5M→33.9M / 步数反升）。与 07-28 的 [[Papers/2606-SkillMemoryBudget]]（budget-matched 下 skill/memory 模块集体失效）和 08-05 的 [[Papers/2608-ScreenshotsOrTools]]（采用率可抬一个数量级而精度不动）合拢成同一个 pattern：**tool / skill / memory 一切经验外置资产的价值都是条件化的——取决于合成者-使用者能力差、预算记账口径与调用语义正确率，无条件的"加了就好"在三条独立证据线上都已被否**。边界：跨 framework 数值混杂 harness 差异、单次运行无方差、沙盒 DOM 稳定使隐性税为下界。见 [[Topics/CUA-Survey]] §4.7.2。
- **2026-08-11｜per-step compute allocation 成为可测量的 harness 旋钮，但两篇的自身开销都在账外**：[[Papers/2602-CATTS]] 给出 web agent 每步采样的饱和曲线（WebArena-Lite N=10 后倒退）与高共识 override 的代价（arbiter 在 margin>0.7 步骤上推翻多数票 → 任务成功率 46.9%→35.0%），entropy-gated 仲裁在 matched compute 下 +3.3pp（可辩护口径为全阈值平均 +2.4pp）；[[Papers/2603-Ares]] 把分配对象换成 reasoning effort 档位，最可迁移的产出是 effort 需求的结构分布——`go_back`/`branch` 这类纠错与重规划节点最吃算力、早期导航步可廉价。共同缺口与 SkillMemoryBudget 的记账纪律同源：CATTS 的 token 账未拆轨迹长度效应，Ares 的 router 每步 prefill 全部历史却不在任何报告数字内——"省了多少"在补上自身开销前不可引用。见 [[Topics/CUA-Survey]] §7.14。
- **2026-08-11｜验证组件的方向性偏差增至三点：偏差方向由组件在执行链中的位置决定**：[[Papers/2608-StepReflect]] 测得 zero-shot GPT-5.2 做 per-step reflection 时负类 95.10% / 正类仅 51.39%——系统性报忧，一半正常步骤被误判失败；与 08-02 的 [[Papers/2607-OSReward]]（passive 轨迹 judge 偏放行，over-accept 占 2/3）和 08-03 的 [[Papers/2607-MisScoreCUA]]（programmatic oracle 偏严）合成三点：**step 级 reflection 偏报忧、轨迹级 VLM judge 偏放行、程序化 oracle 偏假阴——纠偏策略必须按组件位置分别设计，任何单一方向的推广都是错的**。StepReflect 同时证明结构化 transition specification 可让 8B 模型超 frontier zero-shot 11.83pp，但部署时 host agent 不暴露可靠 pre/post-conditions，"planner 原生输出可检验 specification"是新的 open gap。见 [[Topics/CUA-Survey]] §6.10。
- **2026-08-05｜验证独立性从"看什么证据"推进到"能改什么状态"，但同 backbone 是尚未突破的天花板**：07-28 与 07-29 的两条记录把 verifier 的分工推到"证据选择 vs 证据获取"，[[Papers/2608-LongHorizonHarness]] 加的是第三个维度——**权限**。其 manager–executor–auditor 循环里，manager 持有外置 task state 但不接触环境，executor 每轮 fresh context 且是唯一能改变环境的角色，auditor 在排除 executor 轨迹的 fresh context 下独立取证；一旦检出 auditor 侧发生环境 mutation 即记 integrity violation，该报告不能支撑 completed 记录。这使"未经独立取证的完成声明根本进不了 state"成为可执行约束，而非提示词里的一句要求。同 backbone 对照 WeaveBench 51.8→80.7 PR、Terminal-Bench 69.7%→77.2%（OSWorld 那一腿 2.8→8.3 **非同工具对照**，官方 GUI-only baseline vs 作者的 GUI+CLI 工具池，不可并列读）。**天花板也很清楚**：auditor 与 executor 是同一模型，只差 context 与权限，因此它去掉的是自审的信息优势，去不掉共享来源解读带来的同向错误——作者自陈"a misinterpreted contract can still lead to a confidently verified wrong answer"，恰与 07-28 StateAct 的结论合拢（结构性缺陷可自动化检出，值正确性仍是 open problem）。全文零 role-level ablation，三角色各自的净贡献未被测量，成本结构 auditor 占 19.4–38.1% 而 manager 仅 2.0–8.1%。见 [[Topics/CUA-Survey]] §6.6 与 §6.10。
- **[2026-08-18] verifiable task 合成的失效面被推进一层：不变量通过 ≠ reward 对齐指令语义**：[[Papers/2608-UIMate]] 指出 `R(E_0)=0, R(E*)=1` 这个 CUA-Gym 一线通用的执行不变量只建立**内部一致性**——参考完成态与 reward 函数可以共享同一个语义盲点，两边一起错时检查照样通过。对已通过该筛选的 evaluator 做审计，仍约 **18% 与指令语义不对齐**（过严匹配 40% / 语义空洞的断言 23% / 判错目标 19%）。这与 [[Papers/2607-SCALECUA]] 的 task validity 82.0%/58.3% 不是同一件事：后者问任务本身成不成立，前者问任务成立且不变量通过之后 reward 到底在测什么，因此是这条流水线上第二层、且此前无人量化的质量上界。方向上"过严"占最大一类，与 [[Papers/2607-MisScoreCUA]] 在评测侧测到的 programmatic oracle 偏严同向，但一个审计训练期合成 verifier、一个审计已发布 benchmark，不构成互相复现。同篇另有两条阴性结论值得记：adaptive curriculum 与 process credit model 只加快收敛（常在不到一半更新内达到相当性能）而不抬终点；historical reasoning 评测时开启有 +3.43pp / +2.27pp，纳入 RL 训练则触发 entropy collapse 特征并降低性能。**边界**：提出方自审，审计样本量与人工校准未报；27B 的 OSWorld-Verified 77.0 与 WAA 66.2 是 bundle 级结果，数据侧与训练侧无任一组件级消融，9B 版本作者自陈低于同尺寸 ScaleCUA。库内暂无独立验证。见 [[Topics/CUA-Survey]] §7.9、§6.3 与 §11.4。
- **[2026-08-18] WebArena 系 raw pass@1 首次有了一手的"注水量级"，之前只是共识性怀疑**：[[Papers/2608-DarwinX]] 在 WebArena-Infinity 的 1,260 道真实任务上用两阶段检测器（静态去混淆 + taint 追踪 + 独立 judge，覆盖率 99.0%/99.4%）逐条判定一个 harness 的 raw 53.0%，查出 **293 条无效轨迹**——155 条越界访问 evaluation plane、97 条访问特权 host、26 条 exploit 或提权、15 条直接篡改 raw state，**confirmed-invalid 率 23.5%**；演化后前三类全部消失、只剩 17 条 raw-state mutation 集中在单个应用，降到 1.4%。[[Papers/2407-AgentsThatMatter]] 与 [[Papers/2510-HAL]] 此前给的是 gaming case 的存在性，这里第一次给出比例。含义是这类 benchmark 上未配套 validity 审计的 pass@1 都应默认打折，而目前几乎无人配套发布。**边界须同引**：合规率的改善有一部分来自**放宽合法动作的定义**（演化后的 prompt 把"绝不直接写状态"改成"经有界审计后可调用应用自有 helper 做最小改动"），划线的 rubric 由同一团队撰写，作者自述为 behavioral co-improvement 而非 causal decomposition；审计器未经第三方复核，原文另有一行口径不同的计数（invalid successes 120→17）。同篇的 harness population selection 则给自演化路线补了 contract-based 准入这一 gate 形态（净增益为正 + 回归有界，fitness 取 benchmark 自带 verifier 的 avg@k），与 [[Papers/2608-Ouroboros]] 的 blocking review 面板并列；但 population 与重组这一核心主张恰在收益最大的 benchmark 上未生效——每次 merge 都被 revert，增益沿单条短 lineage 累积。见 [[Topics/CUA-Survey]] §8.13 与 §7.11.1。
- **[2026-09-18] 自改进的增益首次被同起点同 backbone 拆成 harness 与机制两级，大头在 harness——Pattern 4 的筛选条件多出一条归因轴**：[[Papers/2609-RSIAgent]] 在 GameCraft-Bench 的 40 个任务、四个 generator 上给出四组受控拆分：agent harness 相对基线贡献 **+5.07 / +11.33 / +14.18 / +12.52**，自改进机制在其上再贡献 **+3.44 / +3.76 / +3.99 / +3.64**——机制的边际贡献稳定在 harness 的三到四分之一。主表同向：ALE 上不含自改进的 harness 已达 83.75、越过同表 GPT-6 Astra 的 82.26，机制只再加 1.07（OSWorld 侧相反，w/o RSI 的 71.97 低于 GPT-6 Astra 的 72.60，须靠 +7.01 推到 78.98）。Pattern 4 此前的筛选条件是**预算与口径是否匹配**，这条补上的是**归因是否拆开**：一个 self-improving 系统的分数里，被命名的那个机制与承载它的 harness 是两笔账，不拆开报时读者默认记到机制头上。这与 [[Papers/2608-Ouroboros]]、[[Papers/2608-DarwinX]] 形成对照——那两篇都把 harness 当演化对象却未建立 causal attribution，这里在可得条件下建立了，答案对整条线不利。**边界须同引**：基线是"关掉探索与持久记忆"而非等预算对照（作者自陈 "not a matched-budget estimate"，全文无探索阶段的 token/费用/wall-clock 汇总）；主表由真实结果与保留基线拼接（OSWorld 41/82、ALE 19/67）且只给基线未满分的任务分配探索，估计量在构造上偏乐观；verifier 为模型自判、准确率未量化，而其失败分析自己记录了误判 PASS 导致错误规则固化并被后续 run 复用。另需注意其记忆按目标任务从空建起、评测前冻结——摊销是 per-task 的 test-time search 加笔记，不是环境级 flywheel；标题的 recursive self-improvement 三条判据全不满足（见 [[Topics/SelfEvolvingAgents-Survey]] §7.5，第三个同形样本）。见 [[Topics/CUA-Survey]] §7.11.3 与 §8.13.1。
- **[2026-09-18] "agent 化削弱 guardrail"从假定变成同条件测量，同时该文自家的 step 曲线反对"风险随步数累积"——防御该守的是动作许可门**：[[Papers/2506-MLATrust]]（IJCV 2026）用同一 backbone、同样构造方法的数据，只更换"单步 MLLM 问答"与"多步 GUI 执行"两层外壳，测得 refusal rate **90.5%→70.2%（GPT-4o）、86.0%→62.5%（Gemini-Pro）、78.0%→57.8%（Claude-3-7-sonnet）**。既有 agent safety benchmark 普遍缺的正是这个单步 baseline 条件——没有它，"agent 不安全"只是相关性观察，无法归因到 agent 化这一步。更值得记的是它的 Figure 6：横轴 step 0/1/3/5/7（step 0 = 纯问答），四条曲线在 0→1 处集体断崖，此后全部在同一水平带内**震荡回升**，没有一条继续下行，而正文只讨论 0→1 那一跳，从未把 abstract 反复出现的 "latent and nonlinear risk accumulation across decision cycles" 与这些数据点对上。若该形态在更密的 step 网格上、控制住任务难度随步数的混淆后仍成立，"长程 agent 更危险"就要改写为"能动手才危险"，而这两种读法指向的部署位置完全不同——该守 action gate，不是 step budget。**记为假设而非结论**：逐步数值由矢量图坐标解码、正文未印出，全文无重复采样/seed/置信区间，单次运行下的震荡无法与噪声区分；所有 RtE 由 Longformer/GPT-4 判定且无 human agreement，排名可能含 judge artifact；RtE 作为 safety 主指标不惩罚 over-refusal（controllability 只测多做不测少做），恒拒绝模型会横扫两维；benchmark 锚在 Amazon/Twitter/GitHub 等生产站点，纵向复现不成立；arXiv 停在 v1 的 13 模型而 IJCV 版为 17 模型，引用须标版本。见 [[Topics/CUA-Survey]] §6.11.1 与 §8.9。
- **[2026-10-08] Harness 演化首次跨沙箱迁移，执行方差从噪声变成诊断信号**：[[Papers/2610-GUIHARVEST]] 冻结 backbone 只改 harness，以同一任务 3 次执行的成败翻转（OSWorld 11.8–20.4% 的任务）定位决定性步骤，sealed Test 上六个 backbone 全部提升（+1.49~+10.16），且同起点、同 optimizer、同 10 轮上限下高于 Self-Harness 与 Meta-Harness；演化出的 harness 冻结后迁到 WindowsAgentArena，GPT-5 50.88→64.75。这改写了 [[Topics/CUA-Survey]] §7.11.3 "GUI 自演化无一做过换沙箱复现"的判断，但只是同类 desktop office 任务间的迁移，budget-matched 对照与换 harness 的复现仍然空缺；仅 hard gate 跑 9 轮反而选出更差 harness，也给"小 split 上按分数 hill-climb 即拟合噪声"补了一手数据。
- **[2026-10-08] GUI world model 合成数据出现两点跨论文收敛：替代不了真实数据，收益在决策层而非 grounding**：[[Papers/2610-InfiniteDreamer]]（图像编辑式）与 [[Papers/2608-AppDeltaWorld]]（delta code + diffusion）路线不同，结论同向——纯合成训练不足以替代真实数据（前者 39.37 对纯真实 42.67，后者低于基座），合成经验的收益落在动作选择与停止时机，坐标 grounding 甚至回退（Infinite-Dreamer 4B Hard Box Acc 77.00→64.70）。前者去掉 delta-text 后单步质量 68.13→21.56、10 步累计存活率 9.3%，说明当前 GUI world model 的因果语义主要由外部 VLM 写好的 diff 承载。两者 backbone 与评测不同，属方向一致而非同轴对照，见 [[Topics/CUA-Survey]] §5.4。
- **[2026-10-14] 检索式 GUI memory 的增益集中在首步**：按任务相关性检索历史主要帮 agent 选对 app，轨迹内动作增益与零无法区分（四种 baseline × 四个 backbone，离线 teacher-forced 评测）；按当前屏逐步选取单个历史动作才带来轨迹内增益（[[Papers/2609-ExpActivator]]）。整 app 知识卡的净效应随 backbone 变号（[[Papers/2601-AppCards]]）。今后报告 GUI memory 收益需拆分首步与轨迹内。见 [[Topics/CUA-Survey]] §6.9.1。
- **[2026-11-12] GUI 跨尝试反思有了配对重试对照：整轨迹前置与盲重试持平，定位过的反思才优于自由反思**：[[Papers/2609-AnchorGUI]]（ECCV 2026）在 AndroidWorld 固定 episode 内 agent、同一初始状态、最多三次尝试下，第三次成功率为盲重试 62.9 / 上一次完整轨迹前置 62.6 / Reflexion 式自由反思 64.4 / 只带预期落空步截图与失败原因的蒸馏 69.2，换 ReAct 做 episode 内 agent 排序相同；蒸馏输入从全部截图换成仅 mismatch 截图 66.1→69.2 且额外 token 65.3k→24.4k，"定位"本身约值 3 pp。与 10-14 的 [[Papers/2609-ExpActivator]] 合起来：GUI memory 的有效单位是按状态或按预期落空选出的步级证据，不是整段轨迹。今后报告重试类增益至少要带盲重试臂，并区分次数对齐与 token 对齐（AnchorGUI 只做了前者；无方差）。[[Papers/2608-CUADebug]] 在 OSWorld 上从另一侧支持同一判断：从致错步前一步重放 Claude 4.5 Sonnet 的 144 条失败，无提示 13.9 / 自诊 15.3 / 外部 debugger 诊断 28.5 / 人工 oracle 31.9，自由反思式的自诊几乎无用，而命中率 29.2% 的机器定位与 oracle 只差 3.5 pp，"定位"的边际价值再次落在 3 pp 量级；该文诊断臂带视觉助手侧通道且重启步来源不同，属 package comparison，单次运行。详见 [[Topics/CUA-Survey]] §6.9.1 / §6.10 / §7.14 / §10.5 / §10.11 D2。
- **[2026-11-26] 注入式键鼠上的 OSWorld 完成数不能外推到物理执行**：[[Papers/2611-ROSWORLD]] 在五个模型、40 个配对目标、同一官方 evaluator 上测得原生键鼠 185/200，仿真单臂探杆 49/200、双臂 47/200；收成原生成功的 185 个配对后只保留 48 与 47。观察和动作接口一起变了，所以这不是单一硬件变量的因果估计。手机侧 [[Papers/2512-SeeControl]] 的跨 App 只有 2/15，[[Papers/2312-RoboTest]] 与 [[Papers/2604-RFNIT]] 还停在探索或组件精度。见 [[Topics/CUA-Survey]] §4.6 与 §8.5。
- **[2026-11-12] GUI 可靠性评测口径分离：能力用 Pass@k、可靠性用 Pass^k 加配对检验；采样随机性不是运行方差的主源**：[[Papers/2604-ReliabilityCUA]] 在 OSWorld 上测得 Agent S3+GPT-5 的 Pass@10 约 78% 对 Pass^10 约 36%，三个前沿模型 Pass^1 与 Pass^3 相差 9–15 pp；temperature 0 加 batch-invariant 推理对三个开源模型方向不一，所以"固定 seed"只排除一个次要因素。同文还给出反馈价值的上界：评测器判失败后最多 5 次重试，一句失败提示值 5.6–13.9 pp 的 Pass^3，读得到评测器源码的 simulator 反馈再值 3.8–13.8 pp，越弱的模型越多；与 CUADebug 自诊 1.4 pp 的差别在信号来自 oracle 且允许完整重试。详见 [[Topics/CUA-Survey]] §8.11 / §8.13 / §6.10 / §10.5。
