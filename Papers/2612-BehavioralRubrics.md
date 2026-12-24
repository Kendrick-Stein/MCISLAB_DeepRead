---
title: "From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses"
authors: [Ruishan Fang, Xin Ye, Huaisheng Zhu, Bowen Ding, Jingang Wang, Zhengyu Chen, Tao Lin]
institute: [Zhejiang University, Westlake University, Meituan, University of the Chinese Academy of Sciences]
date_publish: "2026-12-20"
venue: arXiv
tags: [self-evolving-agents, agentic-RL]
url: "https://arxiv.org/abs/2612.33053v1"
arxiv_id: "2612.33053"
doi: "10.48550/arXiv.2612.33053"
cite_key: fang2026failures
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-24"
---

## Summary
Rubric-guided Harness Evolution (RHE) 将失败证据抽象为行为规范，作为修改工具、中间件、prompt 和部署记忆的接口；适用性选择可避免全部导入经验引发的退化。固定 backbone，但候选执行昂贵且没有直接视觉 GUI 证据。

## Problem & Motivation
同一个失败可能有多个实现层面的修正；直接复制原轨迹生成补丁容易把任务特异信息固化。将行为需求、适用边界、证据与具体实现分离，有望跨组件和迭代复用失败经验。

## Method
- Rubric 包含目标行为、适用场景、边界约束、证据引用；新证据可合并、修订或增加 rubrics。
- 同一 parent harness 生成 structural 与 guidance 候选，兼容时组合；用 held-in 任务评估，保留得分最高的候选或 parent。
- 层次经验记忆保留执行证据、rubric、历史实现及成绩；冻结 encoder 检索 top-3 rubrics，并展开关联记录。历史实现用于编辑，不是可直接调用的同一个 skill。
- 固定模型与 evaluator，held-out 不参与演化与候选选择；SWE-bench 用 shell，AppWorld 用 execute_code，不含视觉 GUI。

## Key Results
1. Table 1：SWE-bench Verified 150/350（repo 分层并非 repo-disjoint），AppWorld 90/90（按 scenario 保留三变体）。GPT-5 / GLM-5 / MiniMax-M2.5 的 overall，SWE初始61.40/72.13/73.20→RHE68.67/76.73/75.80；AppWorld 89.44/75.00/53.15→93.52/92.22/63.52%。每条件一个已选 harness 三次复测，而非三次独立演化。
2. Table 2 三次独立演化，MiniMax SWE held-out：直接轨迹编辑73.27±0.71，无跨轮经验74.70±0.63，完整 RHE75.17±0.15；overall 73.91/75.31/75.82。均十轮，候选、评估、上下文限制匹配，实际 token 未必相同。
3. Table 4 AppWorld 从 SWE 导入40条规范，目标环境十轮演化、三次独立 runs：无导入60.49±0.21、全导入59.26±0.64、人工筛6条61.60±0.77、LLM筛8条61.11±0.64（held-out）。只移植 rubric 文本，没有源任务解、轨迹或代码。全导入负面是相对 target-only 平均差，不证明所有旧经验有害。
4. App C.2 Table 9：一个十轮演化轨迹内，四项被追踪的行为在后续 snapshot 共30/30 probe checks；并非30独立任务或全旧技能回归集。
5. App D.7 十轮总优化 token：RHE 2.572B、AHE 2.377B；单次共同2.40B cap，完成9/10轮，三次固定 harness 复测 held-out74.95±0.33/73.05±0.44。候选评估主导成本。部署 held-out 每任务1008.91K/1029.25K，RHE 高于初始；不等于小 context 或账单更低。

## Evidence Ledger
| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 固定 backbone，四字段 rubric，结构/引导编辑，top-3 检索历史 | mechanism | §3.2–3.4, App E.1/E.3 | 目标与实现分离；关联历史记录 | source-verified |
| C2 | SWE150/350，AppWorld90/90；主表每个选定 harness 三次评估 | protocol | §4.1/App A/B.1/B.4 | 按 repo 分层、按 scenario 采样，不是三次独立搜索 | source-verified |
| C3 | 六种配置 overall 初始/RHE 如上 | comparison | Table 1/App A/B.3 | 其他方法保留原协议，非全等算力 | source-verified |
| C4 | held-out73.27/74.70/75.17，三次独立演化 | ablation | Table 2/App D.1/D.4 | 十轮，相同槽位与上下文限制不代表实际 token 相同 | source-verified |
| C5 | target-only60.49，全40条59.26，人工6条61.60，LLM8条61.11 | transfer | Table 4/App D.2 | 目标域十轮演化，只导入规范；非零样本 | source-verified |
| C6 | 4项能力30/30 后续快照检查 | retention | App C.2/Table 9 | 9、8、7、6次检查，同一条十轮轨迹 | source-verified |
| C7 | 2.572/2.377B，2.40B cap 单次9/10轮，74.95/73.05 | compute | App D.7.2 Tables 21/23 | 一次演化、三次复测；非相同实际token | source-verified |
| C8 | 部署 held-out1008.91K/1029.25K，高于初始 | compute | App D.7.1 Fig.5 | 单 harness per-task 平均，不是跨演化成本 | source-verified |

## Strengths & Weaknesses
抽象行为而非具体补丁具有明确动机，直接编辑、无记忆、完整方法的对比能部分分离贡献；全量导入退化尤其值得关注。主表复测不能估计搜索方差，四项 probe 不能证明全部旧行为保持；全部与筛选导入同时改变规模和内容，附录 random8/general8 控制仅部分排除。演化仍依赖固定任务与 evaluator，单轮候选一次评分可能放大 held-in 过拟合。没有验证截图定位、异步 UI、低 context budget 或跨 GUI 实例可执行技能。

## Mind Map
```mermaid
mindmap
  root((RHE))
    Problem
      Trajectory specific edits
    Method
      Behavior rubric
      Structural and guidance realization
      Linked experience
    Results
      Held-out improvement
      Selective transfer
      Limited retention probes
```

## Notes
[全文 v1](https://arxiv.org/html/2612.33053v1)。行为目标、适用条件和边界不是新机制的充分依据。对固定模型自演化，仍需在变化的视觉任务中用匹配预算和独立旧变体检验修订及退化；本文为 shell/API 相邻实证，非 CUA core。由独立核查者核对原文，并非复现。
