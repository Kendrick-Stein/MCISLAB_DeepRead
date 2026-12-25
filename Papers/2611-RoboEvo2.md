---
title: "RoboEvo²: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution"
authors: ["Chenzhi Liu", "Jiehong Lin", "Wei Huang", "Xuzhao Huang", "Haoyuan Li", "Yang Zhang", "Junchao Huang", "Chenyeyang Cai", "Bo Wang", "Kazuhiro Kosuge", "Zhongrui Wang", "Xiaojuan Qi"]
institute: ["The University of Hong Kong", "Zhejiang University", "Southern University of Science and Technology", "The Chinese University of Hong Kong, Shenzhen", "City University of Hong Kong"]
date_publish: "2026-11-25"
venue: "arXiv"
tags: ["VLA", "manipulation", "self-evolving"]
url: "https://arxiv.org/abs/2611.34675"
arxiv_id: "2611.34675"
doi: ""
cite_key: liu2026roboevo
code: "https://github.com/kaiknower/RoboEvo2"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

RoboEvo² 让 coding agent 修复机器人策略失败的执行片段，再将通过任务检查的轨迹及可配对的修正用于更新策略；新策略的剩余失败决定下一轮探索对象。论文把更新后单独运行的策略与仍可调用 harness 的混合系统分开评估。

## Problem & Motivation

固定策略上加一个强 planner，可能只提高有外部帮助时的成功率；只训练策略，又难以得到失败附近的纠错数据。两者能否互相改善，需要分别冻结 harness 或策略，并同时记录独立执行与协同执行的成绩。

## Method

Policy-to-Harness 阶段用代码、示范辅助代码、策略协同代码三种路线尝试修复故障，把通过检查的方案整合为可调用技能与记忆。Harness-to-Policy 使用成功轨迹监督学习；对于同一状态可配对的成功修正与失败动作，再做 Counterfactual Preference Distillation。新一轮由更新后的策略执行并提供剩余失败。

## Key Results

在 LIBERO-PRO 第三轮消融中，完整系统的混合成功率为 68.3%，固定策略只改 harness 为 46.1%，固定 harness 只改策略为 49.0%；完整系统的独立策略为 52.3%（Table 3）。

在 Unitree G1-D 的四个任务上，每项 10 次评测；用 120 条自动示范训练的策略平均成功率为 85%，混合执行为 95%。真机修复阶段有人工将机器人和场景大致恢复到失败前状态，自动生成修正动作并不涵盖这项人工开销（§4.4，Table 8）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | P2H 通过三种路线修复失败并更新 harness；H2P 使用成功轨迹及同状态的成功/失败动作对更新策略 | causal-mechanism | Fig. 2, §3.2–3.3 | P2H；H2P；CPD | source-verified |
| C2 | LIBERO-PRO 第三轮 full hybrid / 固定策略 hybrid / 固定 harness hybrid 为 68.3 / 46.1 / 49.0%；full standalone 为 52.3% | comparison | Table 3, Round 3 P/H | 68.3 / 46.1 / 49.0；52.3 | source-verified |
| C3 | Unitree G1-D 四任务每任务 10 次；120 条自动示范的策略为 85%，混合系统为 95% | comparison | Table 8, §4.4 | 120 Auto；85.0 / 95.0 | source-verified |
| C4 | 硬件修复阶段，操作者将机器人和场景大致恢复至失败前状态，未遥操作修正动作 | benchmark-setting | §4.4, Harness Transfer and Autonomous Data Collection | operator restores the robot and scene | source-verified |

## Strengths & Weaknesses

分别汇报独立策略和混合系统，能看出哪些收益已经进入策略参数。不同方法的 LIBERO-PRO 主表沿用各自协议，组件归因宜关注 Table 3 的内部消融。真机每项仅测十次，人工恢复成本也会影响在无人值守环境中的可移植性。

## Mind Map

```mermaid
mindmap
  root((RoboEvo2))
    策略错误驱动搜索
    验证修复并保留技能
    轨迹和纠错偏好蒸馏
    区分独立策略与混合执行
```

## Notes

与 [[Papers/2607-HarnessVLA]] 共同讨论外部协调，但 RoboEvo² 的实验还直接测量了撤走 harness 后策略本身能保留多少收益。 [论文全文](https://arxiv.org/pdf/2611.34675)
