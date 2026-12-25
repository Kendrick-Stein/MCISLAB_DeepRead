---
title: "Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models"
authors: ["Dezhi Luo", "Fengyuan Yu", "Haotian Zhang", "Zehong Zhao", "Ran Ji", "Siyuan An", "Huayi Qin", "Qingying Gao", "Zhongang Cai", "Lei Yang", "Ziqi Huang", "Ruisi Wang", "Maijunxian Wang", "Hokin Deng"]
institute: ["University College London", "Nanyang Technological University", "University of Southern California", "University of California, San Diego", "Carnegie Mellon University", "Johns Hopkins University", "Chinese University of Hong Kong", "University of California, Berkeley"]
date_publish: "2026-11-25"
venue: "arXiv"
tags: ["VLM", "video-understanding"]
url: "https://arxiv.org/abs/2611.34813"
arxiv_id: "2611.34813"
doi: "10.48550/arXiv.2611.34813"
cite_key: luo2026solve
code:
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

在 VBVR-Pro-Bench 的规则图形任务上，coding agent 可以把第一帧和题意翻译成程序，再渲染答案视频。使用相同评测器时，三个闭源 coding agent 的平均分均超过作者引用的视频生成模型结果。 [论文全文](https://arxiv.org/html/2611.34813v1)

## Problem & Motivation

视频看起来像一次推理的过程，但部分题目只需要从初始图像中读出形状、位置或规律，再构造规定动画。只比较视频模型会漏掉一种可直接检验的解法。

## Method

在 100 个任务族的 500 个实例上，CLI 收到初始帧、prompt 与输出规格，在 CPU 环境中写程序生成视频。每实例只试一次，30 分钟上限，无输出计零。没有提供任务生成器、隐藏答案或元数据；官方视觉与 OCR 规则评测器按同一输出格式评分。视频模型的分数引自原榜单。

## Key Results

- Codex、Claude Code、Gemini CLI 在 [0,1] 的 500 实例平均分分别为 0.923、0.894、0.893；榜单最强视频模型 VBVR-Pro-Wan2.2-I2V-A14B（RL）为 0.670。这项指标计入未提交视频的零分。
- 文中展示的序列题里，两个方法可生成同样得分的答案。一个程序从图中提取圆宽并推导下一个圆，另一个程序把已选答案的位置固定在绘图代码中（Fig. 4）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | VBVR-Pro-Bench 包含 100 个任务族各 5 题，输入第一帧、题意与输出格式，不提供答案、生成器或任务元数据 | benchmark-setting | §§1–2.2, Fig. 1 | 100 task families | source-verified |
| C2 | 每题一次，CPU 沙箱上限 30 分钟，缺失视频计零；官方评测器不改，视频模型分数引用原榜单 | benchmark-setting | §§2.1, 2.3 | no retry | source-verified |
| C3 | Codex / Claude Code / Gemini CLI 的总体平均分为 0.923 / 0.894 / 0.893，视频模型榜单最佳为 0.670 | comparison | Tables 2–3, Overall | 0.923, 0.894, 0.893 | source-verified |
| C4 | 同一序列例题可由读图推导的可变程序或渲染固定坐标的程序取得相同得分 | comparison | §3.4, Fig. 4 | G-131 | source-verified |

## Strengths & Weaknesses

同一评测器使不同输出方法能直接比较，得到的是系统整体分数。CLI 可以反复用图像工具；视频模型有不同的计算与交互预算。结构化图形任务的大部分答案可由首帧决定，实验未测自然视频中的不确定物理演化。

## Mind Map

```mermaid
mindmap
  root((Solve Vision with Code))
    问题
      首帧与指令决定目标
    设计
      写程序渲染答案
    观察
      同分可对应不同解法
```

## Notes

可与 [[Topics/VLM-Survey|VLM Survey]] 中对视觉推理评测的讨论对照。
