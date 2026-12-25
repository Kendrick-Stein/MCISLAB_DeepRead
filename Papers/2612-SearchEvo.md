---
title: "Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement"
authors: ["Xikai Liu", "Chunyang Li", "Yingxin Li", "Kaiyu Jiang", "Bin Wen", "Tingting Gao"]
institute: ["KlingAI Research"]
date_publish: "2026-12-09"
venue: "arXiv"
tags: [deep-research, auto-research, LLM]
url: "https://arxiv.org/abs/2612.15230"
arxiv_id: "2612.15230"
doi: ""
cite_key: liu2026rethinkinga
code: ""
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-11"
---

## Summary

SearchEvo 在固定搜索模型的条件下，由外部优化器读取检索失败、证据丢失和报告得分等信息，逐次修改搜索工具和执行流程。一个从极简 harness 起步的 Qwen3.5-9B 个案在 25 道 DRACO 练习题上试了 8 次编辑、接纳 4 次；封存最后版本后，75 道留出题从 40.68 提高到 49.41，未经修改迁移到 101 道 ResearchRubrics 从 45.35 提高到 49.64。[原文 v1，§5.2.2、图 5](https://arxiv.org/html/2612.15230v1)

## Problem & Motivation

低分研究报告可能来自证据获取失败，也可能因为 agent 在整理时删掉了已经获取的事实。若针对两个原因都只改最终写作 prompt，改完分数可能变化，却难以判断排除了哪种错误。本文的任务是从公开网络检索、整合并呈现答案。

## Method

外部 Evolver 每次取得当前已接纳的 harness、历次修改记录和练习题执行摘要。从检索工具、证据记忆、循环控制到研究规划依次检查，挑一个主要修改层，必要时连带调整相邻接口。沙箱、禁用跨运行缓存的检索网关和版本锁定的 judge 约束评测。每次运行候选前先记录想改善的行为信号，运行检查通过后，分数明确提高，或持平且预登记行为改善，才接纳更新。普通失败会回滚，基础设施故障作无效并重评。下一轮从接纳版本和累积记录继续。论文报告了执行 harness 的版本更新，外层优化器的参数训练未见报告。[§§4.1–4.2、式 1](https://arxiv.org/html/2612.15230v1)

## Key Results

Qwen3.5-9B 个案把候选失败也保留下来，能够观察同一练习集上哪些尝试被回滚。

| 所改内容 | DRACO 练习分 | 观测条件 |
|:--|:--|:--|
| 在 S2 上加入综合要求和 25,000 字符下限 | 54.94 → 53.58 | 未接纳。从 S2 重新尝试，仅保留综合要求得到 S4 的 56.11。 |
| 保留 S4 提示词，在草稿完成后加入第二轮查证 | 56.11 → 57.70 | 控制器增加 3–6 次定向检索，修订无效时回退到草稿。 |

锁定 S8 后，作者对 75 道盲测题和 101 道未见 ResearchRubrics 各作一次最终评估，报告增益分别为 8.73 和 4.29 分。前者检验同域留出，后者检验跨报告基准迁移。两项都来自同一个冻结 9B 底座的从零演化个案。[§5.2.2、图 5](https://arxiv.org/html/2612.15230v1)

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 搜索骨干冻结，Evolver 改四层执行 harness，评测三层锁定；实测为开放网络检索与综合 | benchmark-setting | §§4.1–4.2, Fig.3, §5.1 | 外部 LLM Evolver 与冻结搜索 backbone 分开，可改四层检索工具、证据记忆、循环控制、研究规划。沙箱、禁用跨运行缓存的 gateway 和锁定版本的评判器为固定评测层。任务属于开放网络搜索和研究报告等信息工作。 | source-verified |
| C2 | 预先登记预期收益，主改一层，准入后继承当前版本，记录所有尝试；可回滚，无效基础设施运行重评 | benchmark-setting | §4.2 Targeted Layer Editing / Verification and Escalation, Eq.1 | 每次只编辑一个主层，必要时可小幅调整邻层接口，预先登记期望改善指标。设施失败或大范围缺失判无效并重评，通过运行检查且分数明确改善，或持平且实现预期行为改善，才准入。回滚及准入都记入 ledger，后续继承当前最佳 harness。未描述外层模型参数训练。 | source-verified |
| C3 | 9B 个案 25 题练习 8 次候选中准入 4 次；75 题留出 40.68→49.41，101 题迁移 45.35→49.64 | comparison | §5.2.2, Fig.5 | Qwen3.5-9B 在 25 道 DRACO 练习题上作 8 次候选编辑，4 次准入。锁定 S8 后评测一次：75 道盲测 40.68→49.41，101 道未见 ResearchRubrics 零样本 45.35→49.64。 | source-verified |
| C4 | 练习基线 54.94；加综合要求与 25,000 字符门槛为 53.58；回滚并去除长度要求为 56.11 | comparison | §5.2.2, Fig.5 S2/S3/S4 | S2 练习分 54.94，加入综合要求与 25,000 字符下限的 S3 为 53.58；回滚后仅保留综合要求的 S4 为 56.11。三点属于一个个案的三次编辑评估。 | source-verified |
| C5 | 保留 S4 prompt，允许 3–6 次查证、带回退的两阶段控制器使练习分 56.11→57.70 | comparison | §5.2.2, Fig.5 S4→S8 | S8 保留 S4 提示词，控制器先生成草稿，再执行 3–6 次定向查证，修订无效则保留草稿。在同一练习集上分数从 56.11 到 57.70；该转变同时改变执行流程及可用检索次数。 | source-verified |

## Strengths & Weaknesses

逐次登记修改内容与结果，让读者能区分有帮助的综合要求和拖累质量的长度约束。最后版本到留出题和另一套题的迁移支持改动的整体价值。要进一步判断作用机制，需要把第二遍审稿与多给几次检索的收益分开，也需要检验同预算下换一种选层或保留候选的规则会怎样。对“递归”的证据落在继承执行工件上；这组实验没有测量外层 Evolver 在完成此次优化后，改进下一个搜索系统的能力是否提高。

## Mind Map

```mermaid
mindmap
  root((SearchEvo))
    练习题执行
      检索与证据诊断
      分层生成候选
    版本选择
      接纳
      回滚
      无效重评
    封存后测量
      DRACO 同域留出
      ResearchRubrics 跨基准
```

## Notes

[[Papers/2612-RSIExam]] 同样区分选版反馈与最终独立评测。SearchEvo 提供了更细的编辑对象和回滚历史，适合与研究工件迭代的结果对读。若把相同思路用于 GUI，还需另测网页状态转移、动作可执行性和错误恢复。
