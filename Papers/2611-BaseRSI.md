---
title: "BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization"
authors: ["Mingda Zhang", "Yuanhao Dong", "Qiang Huang", "Rui Qian", "Yanjin Li", "Zhenyu Liu", "Xiao Huang", "Zihao Yang", "Jian Wang", "Pinjia He", "Xiaoying Tang"]
institute: ["The Chinese University of Hong Kong, Shenzhen", "National University of Singapore", "Fudan University", "University of Illinois Urbana-Champaign", "The University of Melbourne", "Shanghai Jiao Tong University"]
date_publish: "2026-11-18"
venue: "arXiv"
tags: ["VLM", "self-evolving"]
url: "https://arxiv.org/abs/2611.24578"
arxiv_id: "2611.24578"
doi: "10.48550/arXiv.2611.24578"
cite_key: zhang2026basersi
code: "https://github.com/beita6969/BaseRSI"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

BaseRSI 利用同一个视觉语言模型在有、无辅助流程时的内部激活差异，将选定的流程写回权重。作者在五个开发域和五个留出域测量了脱离 harness 后的答题准确率。 [论文全文](https://arxiv.org/html/2611.24578v1)

## Problem & Motivation

推理时给模型添加提示或调整图像，可以改善答案，但下一次使用仍要重跑流程。如果同一模型能提供执行前后的逐层信号，便可检验哪些收益能保留在 checkpoint 中。

## Method

原始模型从开发题的失败回答提出候选，由参考答案和验证题筛选；外循环将通过筛选的条目交给内循环。ReGap 以逐块激活差异提供监督，ReKey 用回归拟合低维更新并选择写入位置和强度。计数流程写入 MLP，视图变换写入视觉 patch embedding，部署时用编辑过的模型直接回答。

## Key Results

- Qwen3.8-27B 在八代中提出 269 个候选，实验内化了细化视图与计数流程两项。提案模型使用原始权重；开发题参考答案参与失败识别和候选验收（Appendix B, Algorithm 1）。
- 在五个开发域和五个完全留出的 benchmark 上，每个测试集用 128 道未见图像题、三次运行。以未四舍五入均值计算，相对同一基座的准确率增益分别为 11.7 和 6.1 个百分点。Table 1 中报告的编辑后均值为 72.1% 与 70.7%。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 外循环以原始模型产生候选，开发题参考答案用于标记失败及验收；八代共 269 候选，两项进入权重 | benchmark-setting | §5, App. B p.16, Algorithm 1 | 269 candidates | source-verified |
| C2 | ReGap 读取逐块干预的激活差异；ReKey 以回归写入所选权重，视图和计数条目分别落在 patch embedding 与 MLP | causal-mechanism | §§4.1–4.3, Fig. 3, App. C | Patch Embedding; MLP Neurons | source-verified |
| C3 | 五个 ID benchmark 加五个 OOD benchmark，每 benchmark 测 128 个未见图像问题，报告三次运行结果 | benchmark-setting | §5 setup, Table 1 caption | 128 questions | source-verified |
| C4 | Qwen3.8-27B 编辑后 ID / OOD 平均准确率 72.1% / 70.7%，由未取整均值得 11.7 / 6.1 个百分点增益 | comparison | §5, Table 1, BaseRSI 与 Δ 行 | +11.7; +6.1 | source-verified |

## Strengths & Weaknesses

单独测试脱离 harness 的模型区分了运行时提示与权重变化。原始权重继续承担提案角色，能追踪到的内化内容只有两项，证明编辑后模型还能逐代改进提案能力需要另设对照。方法使用开发集参考答案选择候选，评价其监督成本时应计入。

## Mind Map

```mermaid
mindmap
  root((BaseRSI))
    问题
      辅助流程收益随请求消失
    设计
      用内部激活差异回归权重编辑
    观察
      留出任务直接测试原始请求
```

## Notes

可与 [[Papers/2611-ExperienceBecomesStructure|Experience Becomes Structure]] 并读，分别考察变化写入何处、哪些环节在下一轮真正调用变化后的模型。
