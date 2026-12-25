---
title: Topics
last_updated: "2026-12-18"
---

## 研究主题

`Topics/` 只维护跨论文、可持续增量更新的 canonical survey；一次性报告与项目提案放在 `Reports/`。

当前维护 **12 份主综述、3 份专题分析**。机械臂闭环与数字—物理交互收在 [[Topics/EmbodiedAI-Survey#专题三：机械臂闭环与数字—物理交互|Embodied AI 专题三]]。跨域 harness 组件对照收在 [[Topics/AgentHarness-Design#组件级归因与匹配对照|Agent Harness 设计与组件归因]]。

### GUI / Computer-Use Agent（当前研究重心）

| Canonical Survey | 组织结构 | Domain Map |
|:--|:--|:--|
| [[Topics/CUA-Survey]] | 12 节：定义与范围 / 问题形式化 / 任务与环境 / 数据 / 模型与架构 / 学习与 RL / 评测 / 产业部署 / 开放挑战 / Takeaways | [[DomainMaps/GUI-Agent]] |

所有 Web、Mobile、Desktop、OS 与 GUI+API/CLI 交互论文都先进入这一个主报告。每篇论文只设一个 primary section，其他章节使用 cross-link，避免为"算法/环境/可靠性"重复维护多份结论。论文首先按各综述的 frontmatter keywords 匹配，再按交互场景和实验问题决定正文落点。

同方向另有三份**专题分析**。含 keywords 的专题也可接收候选论文。

| 专题分析 | 切面 |
|:--|:--|
| [[Topics/AgentHarness-Design]] | Web agent 的动作接口、执行循环、上下文预算，以及跨域实验中 verifier、工具面与预算的组件级归因 |
| [[Topics/WebAgentRL-Training]] | Web agent RL 训练：live rollout / 离线动作匹配 / 环境供给 / 奖励来源的取舍，含方法优缺点总表、分层 Open Problems 与挑战/可做的点 |
| [[Topics/NonInvasive-GUI-Scheduling]] | 非侵入式调度（frozen GUI model）：知识注入 / 任务分解 / 验证后重派三条线的已有做法、同 backbone 结果与 budget-matched 对照缺口 |

训练专题的历史资料可从两份归档交叉查阅：[[Reports/2026-07-27-WebAgent-RL-and-Context-Landscape|RL 与 Context 文献地图]]按训练与观察构造分轴，[[Reports/2026-07-27-WebAgentRL-Loss-Formulas|采样与 Loss 公式对照]]保留各论文的输入、损失和缺项。

### AI Agent / 非 GUI 邻接方向

| Survey | 范围 | Domain Map |
|:--|:--|:--|
| [[Topics/WebAgent-Survey]] | Deep Research / information seeking；不含 GUI navigation | [[DomainMaps/AgenticRL]] |
| [[Topics/SelfEvolvingAgents-Survey]] | 通用 self-evolution：model / memory / skill / workflow；含 2026 综述格局表与 L0–L4 / loop-closure 对齐、RSI 三口径界定 | [[DomainMaps/AgenticRL]] |
| [[Topics/StepCreditAssignment-Survey]] | 从 trajectory-level reward 反推 step-level 监督：选步 / PRM / 隐式 credit / advantage 塑形 | [[DomainMaps/AgenticRL]] |

通用 Agentic RL 的算法证据保留在 `Papers/`；只有形成独立于 GUI application 的稳定问题结构后，才重新建立跨域 survey。StepCreditAssignment 是目前唯一满足该条件的跨域切面——同一套问题（trajectory-level 0/1 信号如何分解到步）在数学推理、文本 agent 与 GUI 上共享方法族与失效模式。它是算法横切面，不改变 GUI 论文的落位：带直接 GUI 交互证据的论文仍以 [[Topics/CUA-Survey]] 为 primary section，只在步级监督机制上 cross-link 到这里。

### VLM / Multimodal

| Survey | 范围 | Domain Map |
|:--|:--|:--|
| [[Topics/VLM-Survey]] | 视觉语言模型；GUI 只保留为直接测量 UI grounding/action 的交叉证据 | [[DomainMaps/VLM]] |

### Embodied / VLA / VLN

| Survey | 范围 | Domain Map |
|:--|:--|:--|
| [[Topics/EmbodiedAI-Survey]] | Embodied AI 总览、Embodied Reasoning、Mobile Manipulation 和机械臂数字—物理闭环 | [[DomainMaps/EmbodiedAI]] |
| [[Topics/VLA-Survey]] | VLA 全景：action representation × data recipe | [[DomainMaps/EmbodiedAI]] |
| [[Topics/RobotUseAgents-Survey]] | 通用 Agent 调用机器人执行物理任务，涵盖接口、反馈、训练与真机评测 | [[DomainMaps/EmbodiedAI]] |
| [[Topics/DuplexHarness-Survey]] | 桌面与机械臂的双工交互、执行中改向、条件调度和模型训练 | [[DomainMaps/EmbodiedAI]] |
| [[Topics/VLN-Survey]] | Vision-Language Navigation | [[DomainMaps/EmbodiedAI]] |

### World Model / 其他

| Survey | 范围 | Domain Map |
|:--|:--|:--|
| [[Topics/WorldModel-Survey]] | World Model 全景；digital-domain simulator 与 GUI 主报告 cross-link | [[DomainMaps/WorldModel]] |
| [[Topics/HyperbolicManifold-Survey]] | Hyperbolic Manifold | [[DomainMaps/HyperbolicManifold]] |
