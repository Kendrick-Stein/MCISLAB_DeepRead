---
title: "State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs"
authors: [Yiheng Sun, Huifei Wang, Yancheng Zhu, Zhenyu Li, Zebin Zhao, Yifan Yuan]
institute: [Shenzhen University]
date_publish: "2026-12-24"
venue: arXiv
tags: [LLM, task-planning, hci]
url: "https://arxiv.org/abs/2612.40097v1"
arxiv_id: "2612.40097"
doi:
cite_key: sun2026state
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-29"
---
## Summary
即便天然语言 handoff 保存了主题，也可能改变信息的约束地位和后续决定。研究把事实遗漏、claim status 变化、decision reversal 与后续证据出现时的修订分开；结构化记录能改善某些限制遵从，也会让代理不愿在条件已经满足时推进。

## Problem & Motivation
任务的历史状态不止事实，还包括未满足条件、授权范围、建议与强制要求、判断依据以及何时应修订。摘要是下一代理的决策输入，其内容与呈现方式均能把上一轮的解释固化成新的工作状态。因此只测 token 压缩和事实恢复不足以评价 handoff。

## Method
360项任务来自 SWE-PRBench、SWE-bench Lite、MAST-Data、PeerSum、τ-bench、QMSum。四主模型设置各运行一次，每任务三个 tracked claims；同模型独立原记录与 handoff 行动选择、主题探针，两者不共享本次选择。LLM panel 检查事实及约束状态，程序检查证据引用存在性；没有人类金标。四类15个通信干预分别改变字数/组织、目标与计划框架、权威及多数信号、证据整合与复核；固定文本对照把 writer 与 reader 效应分开。多轮实验从同一 handoff 分支生成不变、部分进展、充分证据三个反事实情况。JGHP 记录 claim status、scope、source 和更新条件，reviewer 根据新证据更新；标警告及检索策略额外决定当前读者看到什么。

## Key Results
- 1440 handoffs：1080/4320 事实单元遗漏（25.0%）；242/1440 状态变化（16.8%），至少两评委同意时237/1440。1198未标 flag 中382含不完整判定。原记录到 handoff 总反转417/1440（152纠正、218引入、47错→错），全主题可恢复的358个中仍117次反转（32.7%，60纠正、43引入、14错→错）；三评委一致判三个追踪单元完全保留的72例中21反转。主题恢复不能证明所有相关信息无损。
- 30任务×4模型配对：300→110词使事实遗漏+8.9pp，准确率−0.8pp（CI−9.2,+8.3），26次决定改变。让 writer 按原始证据检查 draft 使 drift−9.2pp，非只加一句批评。反转多数投票使 rewrite 与同文本直接 cue 的准确率分别−21.7/−15.8pp；固定计划标记为承诺让 adherence54.6→73.3%，accuracy66.2→65.8%。
- 96个初期有约束的任务模型对中，80个在不变证据下判断正确；18个只在充分证据分支失败，其中17个仍做原选择。这个是同一前史的反事实分支，不是实际在线策略演化。
- JGHP 主组初始受限 joint accuracy55.2→74.0%，初始已清除45.8→12.5%；充分证据分支95.8→92.7。四主模型在看过结果后选择；12设置全量增益仅6.1pp，五全覆盖模型+8.3pp，CI包括0。匹配/不匹配 clearance 都正确：prose25/96、JGHP37/96。
- 另60任务×4组去警告，初始已清除11.5→31.2%，仍低于prose44.8%，受限70.1→62.5%。充分证据、无 warning 时 JGHP93.8%，加BM25检索77.1%，只从未解决来源检索85.0%。后者改善主要来自136个跳过检索例子，真正都查找的104个样本正确数69与70。

## Evidence Ledger
| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 360/6、1440 handoffs、3 claims及 LLM panel | setting | §3.3 App E, F, H Tables A4–6,A17 | 意译：主题词组阈值，不是全部语义无损 | source-verified |
| C2 | 事实遗漏、状态变化、各类决策反转与未完整判定 | number | §4.1–4.2 Fig.4 Tables A6–A8 | 意译：117/358 与21/72，未标不代表无漂移 | source-verified |
| C3 | 15干预、压缩/原记录复核/多数与承诺条件 | paired | §5 App G.2 Tables A9–A10 | 意译：固定文本剥离 writer 改写，但差异不直接识别贡献 | source-verified |
| C4 | 96→80，18充分证据才失败、17选择不变 | protocol | §6.2 Fig.8 Table A11B | 意译：反事实三分支，未执行相应操作 | source-verified |
| C5 | JGHP分层效果、post-hoc模型选择、匹配证据/警告/受限检索 | comparison | §7 App G.4 Tables A12–A16,A17 | 意译：效果异质，跳过检索解释部分改善 | source-verified |
| C6 | 不执行选择、三选项可能多解、无独立人工注释 | scope | Limitations, Ethics, App F/H | 意译：未验证现实交互、长程保持或普遍因果 | source-verified |

## Strengths & Weaknesses
这不只是摘要保真研究。一个结构化状态可以是准确的，但呈现方式仍诱使读者把建议当要求；相同动作也可能依赖不同理由。应分别测试事实内容、状态/权限语义、条件变动后正确 revision，而不能只看初始成功率。缺点是任务为三选一文本决策，结果不实际执行，PeerSum等可能存在主观多解；LLM judges 不一且未人工独立验证，1152原始配对复用此前记录与判断，主模型设置事后选择，置信区间不自动校正多重对照。对持续自演化的直接启示是假设和验收条件要有生命周期，不是证明任何特定记忆架构长期有效。

## Mind Map
```mermaid
mindmap
  root((State in Plain Words))
    Problem
      保存主题不等于保存判断
    Method
      状态语义与行动拆测
      固定文本控制
      反事实证据分支
    Results
      决策反转
      结构化记录的双刃效应
```

## Notes
未来以旧成功策略为起点，构造约束仍有效、失效、被替换、证据不属于该任务等分支，测试是否继续/修订，而非只比较新任务平均成功。该文无真实 GUI 实验或长程跨任务自演化证明。独立 C1–C6 原文一致性核查，不是复现。
