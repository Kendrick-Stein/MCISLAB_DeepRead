---
title: "Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation"
authors: ["Yuchen Sun", "Haoyu Wang", "Hang Zhang", "Qihang Yan", "Qi Jia", "Guangtao Zhai"]
institute: ["University of Science and Technology of China", "Shanghai Artificial Intelligence Laboratory", "Shanghai Jiao Tong University", "Differential Robotics"]
date_publish: "2026-11-26"
venue: "arXiv"
tags: ["robot-use", "VLA", "manipulation", "task-planning"]
url: "https://arxiv.org/abs/2611.35981"
arxiv_id: "2611.35981"
doi: ""
cite_key: sun2026stage
code: "https://github.com/embodied-manipulation/stage-robotics"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

STAGE 允许 VLM planner 在一次子目标尚未达成时，将控制从 VLA 移交给 Code-as-Policy，或再交还 VLA。RoboCasa365 的配对消融显示，是否能在阶段内换手、换手时是否保留上下文，都影响任务完成率。

## Problem & Motivation

放置物体时，VLA 可能已经完成接近，最后的释放却适合交给几何控制程序。若把更换执行器和切换目标绑在一起，planner 就难以保留已经完成的进度。另一个问题是，上下文全部重置会丢掉当前阶段的信息，跨阶段全部保留又可能沿用过时目标。

## Method

Planner 以指令和完成条件定义阶段，按动作步数间隔观察进度；它可选择维持、推进或启动恢复阶段。同一阶段可以交替调用 VLA 和代码，完成换手后保留 VLA 上下文；进入下一阶段时从当下观测重建上下文。

## Key Results

在 RoboCasa365 Composite Unseen 的同一组 80 个 task–seed 对上，固定 XR-1、planner、复查间隔与物理动作预算。完整 STAGE 成功率为 53.75%，每个子任务固定执行器时为 36.25%，取消上下文连续性时为 35.00%（§4.3，Table 2）。

在 LIBERO-PRO Long 的两个划分上，使用 GPT-6 Astra（low）和 πRLinf + CaP 的 STAGE 分别取得 90.00%（Long Task）和 70.00%（Long Swap）。表中其他方法使用的 planner、effort、executor 及事先探索条件各异（Table 1a）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 阶段内允许转换执行器并保留 VLA 上下文，阶段切换时基于当前观测重建上下文 | causal-mechanism | §3, Fig. 1 | stage progression；executor handoff | source-verified |
| C2 | RoboCasa365 Composite Unseen 的控制消融匹配 80 个 task–seed 对、两类 backbone、观察间隔及物理动作预算 | benchmark-setting | §4.3, Table 2 | 80 task–seed pairs | source-verified |
| C3 | 完整、每子任务固定执行器、取消上下文连续性依次为 53.75%、36.25%、35.00% | comparison | Table 2 | 53.75 / 36.25 / 35.00 | source-verified |
| C4 | STAGE 在 LIBERO-PRO Long Task / Swap 取得 90% / 70%，采用 GPT-6 Astra low 与 πRLinf + CaP | comparison | Table 1a | 90.00 / 70.00 | source-verified |

## Strengths & Weaknesses

消融对齐了执行预算，能检验换手机制。主表的跨系统差距仍混有底层策略与规划器能力；能否将观察频率改为按失败风险自适应，还需要在同一执行预算下对照。

## Mind Map

```mermaid
mindmap
  root((STAGE))
    阶段目标与完成条件
    阶段内切换执行器
    跨阶段重建上下文
    匹配预算的消融
```

## Notes

与 [[Papers/2607-HarnessVLA]] 对读时，可沿两个维度比较：robot executor 的可用接口，以及同一未完成子目标内部的调度粒度。 [论文全文](https://arxiv.org/pdf/2611.35981)
