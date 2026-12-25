---
title: "Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents"
authors: ["Kelvin Kiu-Wai Tam", "Newt Hue-Nam K. Nguyen", "Tianshi Zheng", "Yunxiang Mo", "Weihan Li", "Zhongwei Xie", "Chiu Yeung Tang", "Jui-Yu Ho", "Yangqiu Song", "Ginny Y. Wong", "Simon See"]
institute: ["The Hong Kong University of Science and Technology", "The University of Tokyo", "National Taiwan University", "NVIDIA AI Technology Center"]
date_publish: "2026-11-20"
venue: "arXiv"
tags: ["auto-research", "self-evolving", "agent-harness"]
url: "https://arxiv.org/abs/2611.28244"
arxiv_id: "2611.28244"
doi: ""
cite_key: tam2026demystifying
code:
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

作者在同一 autoresearch harness 中单独更换实验历史的保留方式，或技能库的维护规则。让旧尝试保留可独立展开的记录，在所测设置中比单一滚动摘要更有利；技能库中长期无人选用的条目也有维护成本。

## Problem & Motivation

研究 agent 重复运行实验后，工作上下文会逐渐装不下历史。它可能忘记某个失败实验，或者从日益膨胀的经验库中选到无关建议。若把两种记忆一起更换，很难判断增益来自查回具体尝试，还是来自复用通用建议。

## Method

Context folding 为每次尝试保留摘要，agent 按需调回完整记录，compaction 则把较旧尝试写入滚动摘要。技能库的三个选项分别是删除长期未选中的经验、合并相似经验、将经验提升为常驻规则。每项任务都从空技能库开始。

## Key Results

在 10 项 MLE-Bench 比赛和 50 项 KernelBench 任务上，以三种模型分别测试。相对于按新近顺序截断历史的基线，folding 在全部六个模型–benchmark 组合中表现最好，六项相对增幅平均 8.6%；compaction 的对应平均增幅为 0.3%（Table 1）。

仅改变技能维护规则时，删除、合并、提升的平均相对增幅分别为 4.1%、2.2%、3.0%。论文分别用 MLE 的 gold-normalized score 与 KernelBench 相对 PyTorch Eager 的几何平均加速比计算相对增幅；这些百分数不等于统一的任务成功率。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | Folding 为每次尝试保留可独立展开的摘要索引；compaction 压成滚动摘要；每项任务独立初始化技能库 | causal-mechanism | §3.3–3.4, §4.1 | attempt digest / running summary | source-verified |
| C2 | 主消融使用 10 个 MLE-Bench 比赛和 50 个 KernelBench 任务、三个模型；指标分别为 GNS 和几何平均加速比 | benchmark-setting | §4.1–4.2, Table 1 | 10；50；three backbones | source-verified |
| C3 | 六种设置中 folding 均最高，相对基线的六项增幅平均 8.6%，compaction 平均 0.3% | comparison | Table 1, §4.2 | +8.6 / +0.3 | source-verified |
| C4 | 删除、合并、提升技能的六项平均相对增幅分别为 4.1%、2.2%、3.0% | comparison | Table 1, §4.2 | +4.1 / +2.2 / +3.0 | source-verified |

## Strengths & Weaknesses

逐个更换机制，使历史可检索和经验整理的效应可以分别归因。但两列 benchmark 的指标本来就不同，六项百分比均值只能汇总本实验的相对变化。作者的实验是单任务顺序改进，跨任务迁移和并行探索的效果仍未测量。

## Mind Map

```mermaid
mindmap
  root((MLEvolver))
    单任务重复实验
    每次尝试的摘要与原记录
    删除或合并技能
    按任务重置经验
```

## Notes

与 [[Papers/2611-ExperienceBecomesStructure]] 对读时，可区分当前任务内筛选经验的收益与跨任务形成可复用结构的证据。 [论文全文](https://arxiv.org/pdf/2611.28244)
