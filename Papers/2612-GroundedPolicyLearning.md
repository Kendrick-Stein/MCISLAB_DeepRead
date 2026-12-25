---
title: "Grounded Policy Learning for Computer Use Agents"
authors: ["Hyunseo Yang", "Byungwoo Jeon", "Jinheon Baek", "Jinwoo Shin"]
institute: ["KAIST", "Seoul National University"]
date_publish: 2026-12-02
venue: "arXiv"
tags: [gui-agent, computer-use, agentic-RL]
url: "https://arxiv.org/abs/2612.04357"
arxiv_id: "2612.04357"
doi: ""
cite_key: yang2026grounded
code: "https://github.com/yanghyeonseo/GPL"
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: 2026-12-10
---

## Summary

桌面 agent 点击开关后，如果只根据操作历史推断开关已经打开，即使界面毫无变化也可能宣布成功。Grounded Policy Learning（GPL）在相同历史下构造屏幕与描述不符的负例，用离线偏好学习训练 agent 根据当前截图决定下一步。作者在 OSWorld-Verified 上重复评测三次，Qwen3.5-9B 的平均成功率从 37.6% 提高到 46.6%，UI-Venus-2-9B 从 63.2% 提高到 67.4%。[原文表 13](https://arxiv.org/html/2612.04357v1)

## Problem & Motivation

在顺利完成任务的人类演示里，动作历史已经能提示接下来该做什么。作者提出，这给模仿学习留下了捷径。单看任务结果，很难判断 agent 是否读到了刚刚出现的提示框，或者只是碰巧执行了同样的下一步。论文分别测量修改截图后的动作变化，以及在桌面环境实际完成任务的比例。

## Method

作者使用 1,000 条 AgentNet 演示，给轨迹中的屏幕元素标注可见状态。训练例保留指令和交互历史。对文本负例，把当前描述中的一句替换为同一轨迹邻近步骤的状态，例如保留已经关闭的菜单。若动作看似没有生效，还可把下一步的描述和动作一起提前。对图像负例，保留原描述和动作，用真实界面截图的局部像素改变当前一个元素的状态。由此得到两种偏好比较：同屏下比较回答，以及同一回答在原屏与编辑屏之间比较。损失还约束正例的逐 token 对数似然，低于参考策略时才施加惩罚。训练直接使用这些离线对照。[原文 §3、附录 B](https://arxiv.org/html/2612.04357v1)

CUASense 单独检查模型会不会根据屏幕变化改变动作。作者从训练集之外的 AgentNetBench 选取 100 条轨迹，构造并人工筛选 200 组应当改变下一步动作的编辑。Screen Sensitivity Index（SSI）比较同一截图上重复采样的动作一致程度，以及原屏与编辑屏之间的一致程度。这个设计允许动作有多种合理写法，也意味着只要动作随屏幕变化，即使两边都做错，SSI 仍可能提高。[原文 §4、附录 C、F](https://arxiv.org/html/2612.04357v1)

## Key Results

OSWorld-Verified 的 361 个任务在 Ubuntu 虚拟机中执行，由官方逐任务 evaluator 判分。每个底座及其 GPL 版本使用相同 agent 实现、截图观察和 greedy decoding，均限 50 步，未完成的任务计失败。以下百分比是端到端任务成功率。[原文表 1、13，附录 A.2](https://arxiv.org/html/2612.04357v1)

| 底座 | 首轮，原始 → GPL | 三轮均值 ± 标准差，原始 → GPL |
|:--|:--|:--|
| Qwen3.5-9B | 37.6% → 48.0% | (37.6 ± 0.2)% → (46.6 ± 1.3)% |
| UI-Venus-2-9B | 63.6% → 68.3% | (63.2 ± 0.6)% → (67.4 ± 0.9)% |

对 Qwen3.5-9B 固定 91 次更新，只用文本负例、只用图像负例、同时使用两者，成功率依次为 39.6%、44.6%、48.0%。这个对照消除了更新次数的差异，但两类负例适用的唯一步骤不同，联合训练也覆盖了更多轨迹位置。[原文附录 E.4，表 14](https://arxiv.org/html/2612.04357v1)

CUASense 上，Qwen3.5-9B 的总体 SSI（×100）从 54.7 升到 63.0，UI-Venus-2-9B 从 72.1 升到 75.5。元素级测试编辑和训练时的图像反事实使用相同构造流程，迁移到其他界面变化的幅度仍需另测。[原文表 2、附录 F](https://arxiv.org/html/2612.04357v1)

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 基于 1,000 条 AgentNet 演示构造文本与图像负例，以离线偏好目标和正例 anchor 训练 | benchmark-setting | §3.1–3.3、附录 A.1、B.3–4 | 指令与历史固定，改当前描述或截图 | source-verified |
| C2 | 361 个 Ubuntu VM 任务限 50 步、官方逐任务判分，首轮同底座成功率 37.6→48.0、63.6→68.3 | comparison | 表 1、§5.1、附录 A.2 | 未完成计失败 | source-verified |
| C3 | 固定起始条件和 greedy decoding，三轮总体成功率分别为 37.6±0.2→46.6±1.3、63.2±0.6→67.4±0.9 | comparison | 附录 E.1、表 13 | 数值为均值与标准差 | source-verified |
| C4 | Qwen3.5-9B 同为 91 次更新，文本、图像、联合的成功率分别为 39.6%、44.6%、48.0%，可用步骤集合有别 | comparison | 附录 E.4、表 14 | 同更新次数 | source-verified |
| C5 | CUASense 从 100 条独立测试轨迹产生 200 组经人工筛选的编辑，SSI 度量动作分布随编辑的变化 | benchmark-setting | §4.1–4.2、附录 F | 敏感性不能单独判定动作正确 | source-verified |
| C6 | 两底座的总体 SSI 依次为 54.7→63.0、72.1→75.5，元素级编辑与训练使用相同流程 | comparison | 表 2、附录 F | SSI 乘以 100 | source-verified |
## Strengths & Weaknesses

相同历史下只换截图，能够检验“这次动作是否真的用到了屏幕”这一具体问题。同底座桌面实验又检查这种训练能否改善终态。然而，任务成功与 SSI 同时上升，仍不足以估计多少成功回合来自纠正了上一动作的错误预期。要识别这层机制，可以在同一桌面任务中随机安排点击生效或失败，分别记录状态判断、新动作是否正确及最终是否恢复。

## Mind Map

```mermaid
mindmap
  root((Grounded Policy Learning))
    问题
      历史先验可掩盖当前屏幕变化
    训练
      替换相邻步骤的状态描述
      用真实像素改变一个元素
      偏好目标加正例约束
    评测
      CUASense 检查动作是否改变
      OSWorld-Verified 检查任务是否完成
```

## Notes

GUI 训练与评测可以共用同一个反事实问题。一次操作发生后，若观察到的结果与预期不同，agent 应该重新读取哪个元素，以及哪种动作才算恢复？CUASense 提供了前半段的干预手段，后半段需要环境里的正确动作或终态判据。
