---
title: "Embodied AI Fails the Mirror Test: How a Simple Mirror Breaks Robot Policies"
authors: ["Xuanchen Liu", "Hejun Zhang", "Boxuan Dong", "Ying Wu", "Heshuai Li", "Wen Gao", "Yonghong Tian", "Weihao Yu"]
institute: ["Peking University"]
date_publish: "2026-11-24"
venue: "arXiv"
tags: [manipulation, VLA, spatial-reasoning]
url: "https://arxiv.org/abs/2611.33010"
arxiv_id: "2611.33010"
doi: "10.48550/arXiv.2611.33010"
cite_key: liu2026embodied
code: "https://github.com/iPPLab/robodojo-mirror"
rating: 4
content_scope: full-text
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

RoboDojo-Mirror 在同一操作任务里改变镜子的摆放，比较五个策略在有镜和无镜时的表现。与无反射挡板配对后，仍能观察到无板面接触的任务失败，说明碰撞不足以解释总成功率的下降。[论文全文](https://arxiv.org/html/2611.33010v1)

## Problem & Motivation

镜子同时改变了图像和工作空间几何。只比较有镜和无镜的成功率，会把机器人撞上新增障碍物的失败，与它在真实物体和虚像之间选错操作位置的失败混在一起。

## Method

作者在 RoboDojo 上固定任务目标、成功判据及各策略自身的输入输出接口，在八个操作任务中比较无镜、单立镜、双立镜和镜面桌。每种条件匹配五个布局。四个策略每个布局重复三次，Astra 只运行一次。对 WALL-OSS 和 Awomo-0.5 另加形状位置相同的无反射立板，以配对的结果和接触记录区分失效类型。镜面桌没有相同的挡板对照。

## Key Results

- 在八个任务等权的整体成功率上，五个策略在三种镜面条件下都低于各自无镜基线。先对三种条件求平均，再跨策略看范围，降幅为 10.8–56.7 个百分点（Table 1）。
- 在无镜和无反射板均成功、仅镜面失败的回合中，按两种策略和单／双镜分组，50.0%–87.5% 在镜与板的两次运行中均未记录到机器人碰板。该比例的分母只包含满足这三个配对结果的回合（Table 2）。
- 真机另测四项任务，每策略、任务与条件各 10 次。无镜／立镜／镜面桌成功率依次为 π0.5 的 77.5%／52.5%／27.5%，以及 FastWAM 的 60.0%／30.0%／10.0%（Table 6）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 八任务、五策略、四条件，策略内匹配布局与种子并固定接口、成功标准 | benchmark-setting | §§3.1–3.3, Fig. 2 | paired evaluation protocol | source-verified |
| C2 | 每任务每条件五布局，Astra 每布局一次，其余四策略每布局三次 | benchmark-setting | §3.3, Fig. 2 | one rollout per layout | source-verified |
| C3 | 三种镜面均使各策略整体成功率下降，三条件等权平均降幅为 10.8–56.7 个百分点 | comparison | §4.1, Table 1, Eq. 3 | average paired drop | source-verified |
| C4 | WALL-OSS 和 Awomo-0.5 的立板配对中，镜面特有失败的 50.0%–87.5% 在两种条件都无板面接触 | number | §§3.2, 4.2, Eq. 4, Table 2 subset F | 7/8, 11/22, 9/13, 20/34 | source-verified |
| C5 | 真机四任务、每格 10 次；π0.5 的三条件成功率 77.5/52.5/27.5，FastWAM 为 60/30/10 | comparison | §4.4, Table 6 | Overall | source-verified |
| C6 | 镜面桌未做立镜式挡板对照；原文把虚像指向与定位误差表述为行为解释 | benchmark-setting | §§3.2, 4.2, 5 | consistent with phantom targeting | source-verified |

## Strengths & Weaknesses

挡板控制给出了比总成功率更有辨识力的结果。即使机器人没有碰板，改变反射属性也可能改变同一个布局下的成败。接触记录能排除当回合的直接碰撞，却无法单独识别策略内部怎样表征深度或虚像。两策略的挡板证据和两策略的真机证据来自不同实验，跨策略比较还受每布局重复次数差异影响。

## Mind Map

```mermaid
mindmap
  root((RoboDojo-Mirror))
    问题
      反射与物理遮挡同时出现
    实验
      布局与种子配对
      无反射立板控制
    证据
      任务成功
      接触与动作轨迹
      真机镜面桌
```

## Notes

[[Papers/2611-RUIBench|RUIBench]] 干预机器人动作接口，本工作固定策略接口后改变场景反射。两个设计可以分别回答接口选择和视觉观测变化带来的性能差异。
