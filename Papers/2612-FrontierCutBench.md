---
title: "FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation"
authors: ["Qingle Liu", "Chunyu Liu", "Wenyi Li", "Deyao Hong", "Yong Yan", "Kaicheng Yang", "Kaituo Feng", "Mingju Gao", "Zheng Jiang", "Yizhe Chi", "Youjie Zheng", "Zhikai Wang", "Jinxi Li", "Cheng Qian", "Shulin Tian", "Bingxiang He", "Xiangyang Wang", "Lang Feng", "Siqi Zhong", "Qiran Liu", "Calvin Xiao", "Kaisen Yang", "Huan-ang Gao"]
institute: []
date_publish: "2026-12-17"
venue: "arXiv"
tags: [video-understanding, multimodal, benchmark, agent-evaluation]
url: "https://arxiv.org/abs/2612.29424"
arxiv_id: "2612.29424"
doi:
cite_key: liu2026frontiercutbench
code:
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-22"
---

## Summary

FrontierCutBench 评估系统能否从原始素材做出可交付的视频，并按目标可确定程度分别采用程序检查、参照对齐和证据化评分。它将成片是否好看与项目能否重新渲染、内容能否回到原片核对拆开。

## Problem & Motivation

短片理解或逐帧指标看不到长视频的叙事完整性、音画连续性和最终交付是否可编辑。相反，开放创作并无唯一正确剪法，也不能把所有差异算成错误。基准让验证方式随任务要求变化。

## Method

225 道任务分 9 类：L1 90 题（程序确定性评分），L2 90 题（参考对齐与盲评扣分），L3 45 题（源证据、rubric 与技术检查）。所有任务须交独立可解码视频，只有题目要求时附项目；P04 还要交可独立重新渲染的可编辑工程。P04 过完整性门后分别测布局与动态并扣除时间戳缺陷、对突发冻结惩罚。P08 先独立检查短版的因果叙事，再用原片时间戳反查删漏与事实。

## Key Results

| 作者报告 | 得分 / 100 |
|:--|:--|
| 13 系统、225 题，九类宏平均 | Manus 2.0 56.82；GPT-6.3-astra / Codex 56.79；没有系统达到 60 |
| P04 可编辑动效复刻 | 跨系统平均 69.82；GPT-6.3-astra 94.61 |
| P08 长片压缩 | 跨系统平均 37.01；Manus 52.18；GPT-6.3-astra 49.02 |

前两名 bootstrap 区间大幅重叠，不能把 0.03 分差当可靠领先。P04 动态对齐的跨系统中位数 0.688，低于静态视觉对齐 0.866；这不是用同一指标比较剪辑师和 agent。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 225 题、9 类，L1/L2/L3 分别 90/90/45 | benchmark-setting | §2.2 Table 1 | 比较评测层，不是训练划分 | source-verified |
| C2 | 所有题需可解码成片，额外可编辑项目按题要求 | benchmark-setting | §2.1–2.3 | 区分通用交付和 P04 特殊门槛 | source-verified |
| C3 | P04 30 题，离线重新渲染门、布局/动态比较与冻结惩罚 | mechanism | Table 1, §2.3, App. A.2 Eq. 7 | 编辑工程与成片独立验收 | source-verified |
| C4 | P08 15 题，45–180 分钟→1.5–10 分钟，两阶段叙事检查 | mechanism | Table 1, App. A.3 Eq. 11 | 短片独立审阅后按原片时间戳核对 | source-verified |
| C5 | 13 系统总体 56.82 / 56.79，无 ≥60，前两者置信区间重叠 | comparison | §3.1–3.2 Table 2, App. C.2 Table 7 | 核对汇总分及 bootstrap 区间 | source-verified |
| C6 | P04 69.82，P08 37.01，及各代表系统家族得分 | comparison | §3.3 Table 2 | 核对跨系统均值与模型列，非 GUI-only | source-verified |
| C7 | 10 个 CLI 和 3 个原生产品；工具通路不同；L2/L3 评委也是参测模型家族 | evidence-boundary | §3.1, App. C.1 | 同公开输入非同交互条件；盲评不保证无自偏好 | source-verified |
| C8 | 代码许可与媒体权限分离；九题开放样例，完整媒体要求研究访问 | license | §2.2, App. B | 不把代码开放等同于全量素材开放 | source-verified |

## Strengths & Weaknesses

P04 把可编辑性变成可验证的导出属性，能发现“视频看起来对、工程却无法重做”这一类错误。P08 另外捕获成片顺畅但缺关键事实的失败。比较的是端到端系统并非固定工具的模型，CLI 与商业产品使用的资源与路径不同；评委与参测模型家族重叠，文中对排名异常的检查排不了细粒度偏好。该 benchmark 不测移除先验后是否学会新技能，也不测旧技能保持。

## Mind Map

```mermaid
mindmap
  root((FrontierCutBench))
    Problem
      Video output and hidden project state
    Method
      Exact checks
      Reference and blinded defects
      Rubrics anchored to source footage
    Results
      Editable motion graphics
      Long-form condensation gap
```

## Notes

是 [[Papers/2612-GameEvoBench]] 的相邻评测证据：一个关注阶段交付与可达性，另一个区分成片、可重渲染工程和源证据。它不是 GUI-only 结果，不能据此比较鼠标与脚本能力。[官方全文 v1](https://arxiv.org/html/2612.29424v1)。
