---
title: "WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents"
authors: ["Yang Zhou", "Zixuan Huang", "Sunzhu Li", "Guiyong Zheng", "Zhimin Yang", "Zhengyang Cai", "Yongqiang He", "Shunyu Liu", "Peiliang Li", "Kaixuan Wang", "Xiaozhi Chen", "Yuxiang Cai"]
institute: []
date_publish: "2026-12-18"
venue: "arXiv"
tags: [navigation, embodied-reasoning, reinforcement-learning]
url: "https://arxiv.org/abs/2612.30215"
arxiv_id: "2612.30215"
doi:
cite_key: zhou2026worldwalker
code:
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-22"
---

## Summary

WorldWalker 在通用 coding agent 中加入观察、移动与按 episode 隔离的工作空间，再以导航轨迹和仿真闭环强化学习训练模型。训练后四项导航成功率提高，但较强通用基线的路径效率仍更高。

## Problem & Motivation

能写程序的通用 agent 不一定会确认目标、避免过早结束，或在多轮视觉探索中保持方向。固定导航 pipeline 又压缩了自主观察、记笔记与读取辅助工具的选择空间。论文尝试让导航成为一个可组合的工具任务，不把模型换成专用导航器。

## Method

WWH 从通用 ReAct 式 coding harness 扩展，提供 episode 内隔离的可写工作空间与 observe / move；模型可维护地图、裁图和笔记等辅助材料。移动目标由深度映射和底层控制器执行，不能等同于直接生成电机控制。训练将带图像观测的教师轨迹与通用 agent 数据混合做 SFT，35B 经 on-policy distillation 学习较大模型的判断，再进行仿真闭环 RL；导航任务奖励为终点成功信号。

## Key Results

| §5.1 Table 1：SR / SPL（%） | R2R-CE | RxR-CE | HM3D v2 | HM3D-OVON |
|:--|--:|--:|--:|--:|
| WorldWalker-122B | 82.4 / 54.9 | 88.8 / 59.2 | 91.2 / 39.5 | 71.3 / 33.3 |
| WorldWalker-35B | 79.5 / 58.1 | 87.8 / 64.3 | 89.7 / 43.8 | 69.8 / 36.8 |
| GPT-6 Astra | 82.0 / 61.9 | 88.3 / 64.5 | 84.2 / 44.7 | 62.1 / 37.3 |
| 122B base | 41.8 / 23.2 | 45.1 / 25.9 | 46.2 / 20.0 | 37.6 / 18.8 |

122B、Astra、122B base 的四基准等权平均 SR 分别是 83.4%、79.2%、42.7%；不是按 episode 合并的比例。Astra 在四项 SPL 都更高。§5.3 中 122B 从 SFT 到 RL 时平均交互轮数 20.7→27.2，论文同时报告每轮及每 episode 输出 token 减少；这不等于每次任务更快。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 导航工具、episode 内工作区与底层控制接口 | mechanism | §4.1, App. C.1–C.2 | 核对 agent 请求与底层实际控制的边界 | source-verified |
| C2 | 混合 SFT→闭环仿真 RL，35B 使用 on-policy distillation | mechanism | §4.2–4.3, App. B.3 | 核对训练阶段与终点成功奖励 | source-verified |
| C3 | 四基准 SR / SPL 主表与 83.4%、79.2%、42.7% | comparison | §5.1 Table 1, Abstract | 四基准表值与等权复算 | source-verified |
| C4 | 122B 胜在 SR，四项 SPL 均不及 Astra | comparison | §5.1 Table 1 | 逐列核对，非整体优势 | source-verified |
| C5 | SFT/RL 与验证场景隔离；同一基准家族 | benchmark-setting | App. A.1–A.3 | 核对训练/评测构成与停止阈值 | source-verified |
| C6 | 交互轮数 20.7→27.2，生成 token 减少 | comparison | §5.3 Fig. 15 | 122B SFT 到 RL；不是端到端延迟测量 | source-verified |
| C7 | Fig. 24 效率分析抽样每基准 100；主表分母未明示 | benchmark-setting | §5.1, §5.4 Fig. 24, App. A.2 | 不以分析子样本代替主表分母 | source-verified |
| C8 | 接口训练与仿真评测不验证实机安全或跨轮学习 | evidence-boundary | §5–6, App. A.2–A.3 | 评测对象为模拟 episode；本地错误判别非碰撞审计 | source-verified |

## Strengths & Weaknesses

固定 WWH 可以比较通用模型和训练后模型，但不同系统仍有各自推理配置，不是统一推理成本对照。训练与测试场景拆分值得保留，不能外推为完全未见基准家族。SR 与 SPL 的分歧也揭示了闭环探索的代价：更肯花步数确认不等于更会规划路线。结果未测真实机械臂操控、物理安全和经验在不同 episode 间的持久变化。

## Mind Map

```mermaid
mindmap
  root((WorldWalker))
    Problem
      Incomplete visual exploration
    Method
      Navigation tools and workspace
      Imitation followed by closed-loop RL
    Results
      Higher simulated arrival rate
      Path efficiency tradeoff
```

## Notes

与 [[Papers/2610-OpenRUA]] 的对照点是工具运行时与学会使用工具的模型权重，而不是把控制器能力算成语言模型能力。[官方全文 v1](https://arxiv.org/html/2612.30215v1)。
