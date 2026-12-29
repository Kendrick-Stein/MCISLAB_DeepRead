---
title: "Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback"
authors: [Weiyao Zhang, Guojin Zhong, Yue Han, Qirong Wen, Yunbo Tao, Shikun Yang, Conghan Yue, Xingsong Ye, Zhineng Chen]
institute: ["Institute of Trustworthy Embodied AI, Fudan University"]
date_publish: "2026-12-24"
venue: arXiv
tags: [manipulation, task-planning, embodied-reasoning]
url: "https://arxiv.org/abs/2612.40783v1"
arxiv_id: "2612.40783"
doi:
cite_key: zhang2026obs2act
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-29"
---
## Summary
把任务经验和可执行的感知工具分开演化：前者保留策略、先决条件和验收规则，后者处理可计算的三维几何和接触证据。三轮后冻结两种存储，实机同任务和有限未见接触任务均有复用证据，但局部控制与长期能力保持仍未解决。

## Problem & Motivation
单纯保存文本经验不能让机器人精确计算孔轴、坐标变换或接触状态；完整多图历史又会挤占上下文，使错误定位困难。尤其要区分上游计划不足与当前感知工具估计错误，避免修错组件。该工作基于 RPent（Harness VLA）一类 Robot-Use Agent，而不是重新训练 VLA。

## Method
- 在线执行把每个子任务写成 Blackboard record $(g,O,D,A,Y)$：目标、关键观测和量值、判断、工具调用/参数/输出及动作、验收结果。下一子任务接收已有紧凑记录和实时观测，而非早先全部图像。
- 回顾 GPT-6 Astra 结合记录链和最终成功标记，识别三条更新路径：重复感知链封装为工具、感知工具缺陷修复、上游策略或验收短板写入文本经验。诊断是待检验假设，不是真因标签。
- 工具生成器也是 GPT-6 Astra，输出 action-ready pose/normal/axis 与 validity（置信度、内点数或失败诊断）；有些封装感知加运动。版本只在接口/运行正确，且解决目标失败，或降低交互/Token 而不减当前任务成功时替换；并未规定全历史任务的统一 retention gate。
- 例：USB 定位先采样深度拟合平面，再拒绝不共面点，最后在工具内部去除凹槽异常点重估，减少重复查询。三个演化轮次后冻结存储，部署时利用本轮实时传感器和标定重新计算几何。

## Key Results
Flexiv Rizon、腕部 D435 与力反馈，Astra low effort，同预算三种配置；三种任务各5次最终测试，Obs2Act 14/15 (93.3%)、RPent 8/15 (53.3%)，USB 4/5 对0/5；在线成功摊销 Token 降44.3%，生成/验证工具及演化轮次的成本未单列计入。早餐名义、镜头和物体移位各5次，冻结存储的 Obs2Act 均5/5；RPent 镜头移位2/5。镜头、物体移位条件的 Token 分别降41.7%、24.8%。

RoboDojo 同任务演化从5/15到8/15；插管、对齐各1/3→3/3，覆盖0→1，叠碗2→1、放瓶1→0。成功样本成本4.79→6.20M Token、865→1548秒，成功构成不同，不能说全部提速。UniVTAC 在倾斜孔学习的工具冻结后用于未见插管、取钥匙，各4/5；RPent 两批分别6/10、8/10，后者已持平，论文合并14/20作为70%对照。Token 0.91→0.68M（有效运行含失败），作者报告25.8%，显示精度下仅可近似复算。Qwen3.8 Flash Next 在另一插管比较0/5→3/5（成功样本1.09M/1047.6秒）；工具由 Astra 编写，不能算弱模型自身独立自演化。

离线 handoff QA：7个失败 checkpoint 和3个遮挡状态 checkpoint，Blackboard+实时3视图与原始10图历史均为7/7归因、3/3历史次序；仅当前视图为2/7、0/3（全部弃权）。两组接收端输入Token总和582069→92453、207507→38989，分别降84.1%、81.2%，包含缓存。这不是在线全流程成本或长程能力保持。

## Evidence Ledger
| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | Blackboard 五字段、回顾三路径、工具有效性及有条件替换；三轮冻结 | method | §3.1–3.4 | 意译：策略与可执行感知分流，目标修复与成本条件不是全历史保留验收 | source-verified |
| C2 | 实机14/15对8/15，USB4/5对0/5；在线成功摊销Token降44.3% | number/comparison | §4.1–4.2 Fig.4 | 意译：每种5次，未报告演化总成本 | source-verified |
| C3 | RoboDojo5/15→8/15，叠碗及放瓶退化；成功成本增加 | number | Table1(a) | 意译：成功样本构成变化 | source-verified |
| C4 | 早餐三条件各5次，冻结5/5，RPent镜头2/5；镜头/物体Token降41.7/24.8% | robustness | Fig.5 §4.2 | 意译：仅已测试扰动 | source-verified |
| C5 | UniVTAC8/10，RPent首6/10复测8/10；Qwen0/5→3/5 | transfer | Tables1(b),2 | 意译：同强工具生成器，两个任务及5个种子 | source-verified |
| C6 | Blackboard 离线7/7、3/3；Token 输入下降84.1/81.2% | ablation | Table3, §4.1.2 | 意译：小样本接收端问答，含缓存 | source-verified |
| C7 | 回合级工具无法替代高频反应式伺服 | scope | §5 | 意译：快速滑移与连续力控制不在能力范围 | source-verified |

## Strengths & Weaknesses
最有意义的是把感知几何从文字经验中剥离，并真正运行冻结工具在镜头/物体扰动和接触任务上；它非常接近「可验证、可迁移、低上下文的经验」这一研究问题。证据最薄弱的部分是归因：同一对照同时改变 Blackboard、工具与经验，未提供相同起点的在线 factorial；同一轮小样本测试不是多次独立演化搜索，RoboDojo 的两项倒退正说明总分不能代表保持旧能力。工具作者是更强模型，工具生成成本与生涯级成本未充分核算；未见全历史行为回归验收、长期演化或同一弱模型自举。论文未明确给出 Obs2Act 代码地址或发布承诺。

## Mind Map
```mermaid
mindmap
  root((Obs2Act))
    Problem
      重复探索
      历史过长与故障归因
    Method
      Blackboard
      策略与工具分流
      验证后冻结
    Results
      实机有限收益
      未见几何复用
      旧任务仍有退化
```

## Notes
建议在阅读笔记之外保持问题拆分：冻结模型是否能自主合成，技能是否被实际调用，是否通过外部验收，以及跨任务迁移与旧任务保持。工具的 validity 字段不等于任务结果验收。该研究不证明验证普遍比求解容易。独立核查 C1–C7 表示 v1 原文一致性，不是独立复现。
