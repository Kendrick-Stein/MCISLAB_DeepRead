---
title: "GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?"
authors: ["Wenhui Huang", "Tianyu Li", "Yuman Gao", "Daoyuan Zhu", "Jianfei Yang"]
institute: ["Sharpa Robotics", "Nanyang Technological University"]
date_publish: "2026-12-17"
venue: "arXiv"
tags: [manipulation, cross-embodiment, embodied-reasoning]
url: "https://arxiv.org/abs/2612.28344"
arxiv_id: "2612.28344"
doi:
cite_key: huang2026grimodex
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-21"
---

## Summary

在接触丰富的灵巧手任务中，GrimoDex 将本体物理知识、触觉闭环和可复用工具组合为 Code-as-Policy 探索框架，最终以冻结程序执行。它在 Bench2Dex 的总体表现说明程序式 RUA 有潜力，但真正可复用的是知识和工具，不是未经重新探索的具体抓取姿态。

## Problem & Motivation

灵巧手的接触拓扑和承载方式随本体而变。仅靠视觉难以发现真实接触及滑动；预训练策略亦难覆盖不同机械结构。该文希望区分可跨本体复用的操作知识与必须重新适应的接触策略。

## Method

- Explorer 从 RGB-D、触觉与 proprioception 获取观测，在开发期根据进度/成功反馈调整任务程序。评估器代码、种子与真实布局不提供给 explorer。
- Physical layer 从 URDF、运动学和碰撞网格提取机械约束；对标准物体运行固定测试获得本体相关抓取线索。换本体时重新计算、测试。
- Shared handbook、通用手指动作与控制 primitive 可跨任务、本体沿用；针对物体的姿态、阈值和动作序列仍由当前任务探索求得。Reviewer 审核、静态检查与开发回归测试用于筛选共享项，而非由最终测试直接编辑技能。
- 测试阶段冻结生成代码；程序仍使用实时观测，不能读取任务记忆或调用语言模型。

## Key Results

| 项目 | 作者报告（% 为 SR，除另有标注） |
|:--|:--|
| Bench2Dex | 26 个仿真双手任务、12 种 arm–hand 配置；每任务 4 种设置各 50 次，未见 assets，步数上限为专家轨迹的 1.5 倍 |
| GrimoDex vs TouchWAM-preview | SR 80.3 vs 69.3；LSCR 91.6 vs 85.1；综合 Score 86.4 vs 79.0 |
| PyRUA-Dex | SR 60.6、Score 72.9；非受控仅共享技能差异对照 |
| GrimoDex 扰动 | None/Equi/Inv/Full: 79.5/80.0/82.1/79.8 |
| 开发消融 | Citrus：physical layer 有/无 63/64 vs 27/64；同场景成对比较 |
| Jigsaw | 三次会话尝试约 250 次未完成；公开演示视频提供短提示后进一步探索，最终测试 SR 52.5 vs 最佳 baseline 9.0 |
| 资源 | 全部 26 个任务的 explorer 会话约 12.3B tokens，按 API 标价约 USD 7.6K；不等于全成本 |

共享工具的跨任务使用有真实的开发记录；没有发现一个手的 object-centric grasp 原样复用于另一种手的实例。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 26 个任务、12 种配置；每任务每类 50 次、未见 assets、1.5× 步数上限 | benchmark-setting | §4.1 | 核查：四种扰动类别与冻结程序协议 | source-verified |
| C2 | SR 80.3/69.3、LSCR 91.6/85.1、Score 86.4/79.0，GrimoDex 对 TouchWAM-preview | comparison | Table 1, §4.2 | 对应两行表格；指标分别比较 | source-verified |
| C3 | PyRUA-Dex SR 60.6、Score 72.9 | number | Table 1, §4.2 | 对照行；系统差异不止记忆 | source-verified |
| C4 | 四种设置 SR 79.5/80.0/82.1/79.8 | number | Table 1, §4.4 | 分类列 | source-verified |
| C5 | 探索成本约 12.3B tokens、USD 7.6K | number | §4.1 | explorer 会话估算、API 标价 | source-verified |
| C6 | 移除 physical layer 的 citrus 开发消融 63→27/64 | comparison | §5 I1, Fig.4 | 四设置各 16 seed 成对；非官方测试集消融 | source-verified |
| C7 | 跨手复用通用接口与开发技能，没有观察到具体抓取姿态的跨手直接复用 | causal-mechanism | §3.2–3.3, §5 I1, Fig.5 | 复用记录与机制边界 | source-verified |
| C8 | Jigsaw 承认视频提示；最终 SR 52.5 对 9.0 | comparison | §5 I4, Fig.6 | 约 250 次前期试验，提示后继续独立探索 | source-verified |
| C9 | 冻结测试程序不调用 LLM、实验为仿真；真机属未来工作 | benchmark-setting | §3.1–3.2, §4.1, §6 | 测试与开发阶段区分 | source-verified |

## Strengths & Weaknesses

优势：把接触判断及动作工具从单个任务的尝试中提炼出来，再映射到具体硬件。不同于仅以最终 SR 讲技能复用，其跨任务记录提供了机制定位。开发期的成对消融使若干局部物理条件可分析。

局限：仿真开发与每任务专门程序、昂贵探索使结果不能外推成零样本通用策略。开发期的回归筛选没有报告后来学到其他技能后，在独立旧任务变体上的受控保持率；跨任务使用次数也不是相对无记忆组的迁移收益。拼图靠公开演示线索触发策略转变，因此不宜表述为完全无人工/演示信息的探索。与训练型或其他 agent 的总体比较亦不能隔离共享知识的因果贡献。

## Mind Map

```mermaid
mindmap
  root((GrimoDex))
    Problem
      Embodiment-dependent contact
      Grasp stability
    Method
      Physical knowledge
      Tactile feedback
      Shared handbook and code
      Frozen task program
    Results
      Bench2Dex
      Perturbations
      Paired development ablations
```

## Notes

与 [[Papers/2610-OpenRUA]]、[[Papers/2611-RUIBench]] 相连：关注接口、传感器与技能编译。下一步研究可把跨任务可复用的检查策略和本体依赖的动作参数拆开，固定可用工具与预算，分别评估旧能力维持、错误技能拒绝与新变体迁移。本文没有验证这一新实验设想。原文：[v1](https://arxiv.org/html/2612.28344v1)。项目页：[GrimoDex](https://oscarhuangwind.github.io/GrimoDex/)；原文未确认代码完整开源。
