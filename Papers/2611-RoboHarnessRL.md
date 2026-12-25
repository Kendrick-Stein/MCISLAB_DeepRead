---
title: "RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation"
authors: ["Liyang Li", "Mingyu Liu", "Xiaoman Li", "Zhiyue Zhao", "Jin-Chuan Shi", "Canyu Zhao", "Haokai Zhang", "Jinyuan Tian", "Linhao Zhong", "Hao Chen", "Chunhua Shen"]
institute: ["Zhejiang University"]
date_publish: "2026-11-24"
venue: "arXiv"
tags: ["robot-use", "agentic-RL", "manipulation"]
url: "https://arxiv.org/abs/2611.32016"
arxiv_id: "2611.32016"
doi: ""
cite_key: li2026roboharness
code:
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

RoboHarness-RL 训练 VLM 直接选择机器人感知、规划和动作工具。作者在两个仿真 benchmark 中分别训练学生模型，同一 LiteHarness 下，交互式 RL 超过了只模仿成功演示的 SFT。

## Problem & Motivation

成功示范给出了教师走通的路径，却很少教模型在目标没抓稳、动作工具返回失败后如何修改下一次调用。同一个 harness 内比较 SFT 和加入交互的 RL，可以检验学生是否能从真实执行反馈中继续学习。

## Method

LiteHarness 向 Qwen3.5-9B 提供固定的工具以及分层历史记录。学生先模仿 GPT-6 Astra 的成功回合，再从相同初态抽取多条 rollout，用终局成功及通用工具调用惩罚训练 GRPO。模型通过工具完成动作，无需另一个 VLA 生成动作序列。

## Key Results

RoboTwin 2.0 只使用 clean 场景训练。每个测试条件含 250 个回合，clean 上 SFT 与 SFT+RL 分别为 31.2% 和 44.0%，randomized 上为 26.4% 和 38.0%。随机场景的 SFT 结果按各任务的调用上限重新计算（Table 1）。

在独立训练的 LIBERO-Pro 模型上，四类任务的 Task/Swap 共 800 个回合，平均成功率由 SFT 的 57.8% 升至加入 RL 的 73.3%。Object Task 两者均为 86.0%，并非每个条件均受益（Table 1）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 学生在 LiteHarness 以固定工具行动，先 SFT 教师成功示范再按终局成功和通用调用惩罚做 GRPO，无独立 VLA | causal-mechanism | Fig. 3, §3 | SFT；GRPO；fixed tools | source-verified |
| C2 | 各 benchmark 独立训练，RoboTwin 只训练 clean，每测试条件 250 回合；LIBERO-Pro 共 800 回合 | benchmark-setting | Table 1 caption, §4.1 | 250 / 800 | source-verified |
| C3 | RoboTwin clean 和 randomized 的 SFT→RL 成功率为 31.2→44.0、26.4→38.0（%） | comparison | Table 1 | 31.2 / 44.0；26.4 / 38.0 | source-verified |
| C4 | LIBERO-Pro 平均为 57.8→73.3%，Object Task 为 86.0→86.0% | comparison | Table 1 | 57.8 / 73.3；86.0 / 86.0 | source-verified |

## Strengths & Weaknesses

同底座、同工具和匹配初态的 SFT–RL 对照可以支持训练阶段的比较。跨 benchmark 的数值属于不同训练模型；随机化场景的改善可支持 RoboTwin 内的条件变化，真机迁移尚待评估。

## Mind Map

```mermaid
mindmap
  root((RoboHarnessRL))
    固定感知与动作工具
    SFT 教师演示
    分组交互式 RL
    分别测两个仿真基准
```

## Notes

在 [[Topics/RobotUseAgents-Survey]] 中，本工作对应学习工具调用策略的路线；[[Papers/2607-HarnessVLA]] 对应调度既有 VLA 的路线。 [论文全文](https://arxiv.org/pdf/2611.32016)
