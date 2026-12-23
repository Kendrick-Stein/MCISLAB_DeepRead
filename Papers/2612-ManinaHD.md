---
title: "Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget"
authors: ["Henry Yuan"]
institute: ["Manina AI"]
date_publish: "2026-12-01"
venue: "arXiv technical report"
tags: [gui-agent, VLM]
url: "https://arxiv.org/abs/2612.00985"
arxiv_id: "2612.00985"
doi:
cite_key: yuan2026manina
code: "https://huggingface.co/manina-ai/Manina-4B-HD-1.0"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-23"
---

## Summary

在固定视觉预算下，以并行空间 readout 代替自回归坐标文本，重点改善移动端无文字图标，而不是单纯增加分辨率。

## Problem & Motivation

文字按钮接近饱和时，图标和宽行控件仍易点错；自回归坐标又需额外 decoding。移动端单次定位的工程约束与完整任务成功需要分别衡量。

## Method

基于 Qwen3.5-4B，在最多 1280 个合并视觉 token 的单次前向上输出 presence、框和质量分数。对 16 个候选框按空间分布 KL 一致性排序，可选 IoU 加权。作者报告训练数据采用 dHash 和 SHA-256 与 ScreenSpot-v2 去重，未独立审核。没有迭代裁剪、投票或多个模型融合。

## Key Results

| Setting | 作者报告 |
|:--|:--|
| ScreenSpot-v2 Mobile / 501 | 同 1280 token 下 95.21→96.81%；图标 189/211→197/211，错误 22→14（减 36.4%）；文字 288/290 不变。 |
| ScreenSpot-v2 All / 1272 | 基座 93.08%，support_kl 94.18%，support_kl_iou 94.34%；不是同一变体同时达到所有最优子项。 |
| iOSWorld Vision-Only / 133 | Manina + GPT-4o 全任务 35/133（26.3%），rubric 65.5%；Opus 4.6 26.3%、GPT-5.4 20.3%，来自不同完整系统。 |
| PDF Table 2 分类 | Single-App 15/27（55.6%）、Multi-App 12/60（20.0%）、Memory 8/46（17.4%）；与 Opus 并列表内最高 Multi-App 20%。HTML 列头错位不能当作论文矛盾。 |

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| M1 | 1280 token、单次空间 readout | mechanism | §2.1, p2 | 独立 presence、box、quality | source-verified |
| M2 | top16 按 KL 支撑分布，IoU 可选 | mechanism | §2.2, p2 | 对宽框减轻单点峰值偏差 | source-verified |
| M3 | 作者报告图像去污染 | data | §2.3, p2 | 64-bit dHash、SHA-256；未独立审计 | source-verified |
| M4 | 移动、图标、文字同预算对照 | comparison | §3.1 Table 1, p3 | 485/501，图标错误 22→14 | source-verified |
| M5 | 全集 93.08/94.18/94.34 | comparison | Table 1, p3 | 两个候选评分变体 | source-verified |
| M6 | 133 项 vision-only 35/133、rubric 65.5% | comparison | §3.2 Table 2, p3 | 未交换同一 planner 的 grounder 对照 | source-verified |
| M7 | Single-App 55.6 / Multi-App 20.0 / Memory 17.4 | benchmark-setting | PDF Table 2, p3 | PDF 视觉核查，列头与 HTML 提取不同 | source-verified |
| M8 | ZeroGPU warm 约300ms、英语92.6%、中文93.9% | latency | §3.1, p3 | 无样本量、延迟分布、同配置相对速度 | source-verified |

## Strengths & Weaknesses

同视觉预算的图标收益有实证，但只有 8 个额外正确图标；缺少跨种子训练与置信区间。静态框内正确率不等于真实动作结果。完整 agent 成绩未控制相同 planner/harness，因此无法把全部收益归因给定位 head。约 300ms 是作者的 warm latency 报告，不是操作端到端 latency。

## Mind Map

```mermaid
mindmap
  root((Manina HD))
    Problem
      Mobile icons and compute budget
    Method
      Single pass spatial readout
      KL candidate support
    Results
      ScreenSpot v2
      iOSWorld
```

## Notes

[PDF v1](https://arxiv.org/pdf/2612.00985v1)；核验使用视觉表格，未运行模型。与 [[Papers/2610-RightClickWrongBox]] 的动作结果评价互补，二者数字不直接排序。
