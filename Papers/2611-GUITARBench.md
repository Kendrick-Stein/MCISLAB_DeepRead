---
title: "GUITAR-Bench: Benchmarking GUI Agents for Oracle-Free Traversal Testing with Synthesized Defects"
authors: ["Zixun Wang", "Xiaolei Li", "Wenao Ma", "Mengyang Wu", "Pingping Zhang", "Zhijian Hou"]
institute: ["The Chinese University of Hong Kong", "Hong Kong University of Science and Technology", "City University of Hong Kong"]
date_publish: "2026-11-26"
venue: "arXiv"
tags: ["gui-agent", "web-agent"]
url: "https://arxiv.org/abs/2611.35635"
arxiv_id: "2611.35635"
doi: "10.48550/arXiv.2611.35635"
cite_key: wang2026guitar
code:
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

GUITAR-Bench 让 Agent 在给定动作预算内探索应用，自己判断所见行为是否符合功能预期，再提交自然语言报告。评测分别记录触发位置是否出现和报告是否命中已知问题。 [论文全文](https://arxiv.org/html/2611.35635v1)

## Problem & Motivation

任务指令若已指出功能目标和预期终态，就很难衡量 Agent 能否自己决定该检查什么。只记录访问了多少界面，也无法判断 Agent 是否发现界面上可见的异常。

## Method

20 个应用包含 95 项预置功能缺陷。被测 Agent 只看到截图、发出像素坐标动作，不提供 DOM 或无障碍树。主实验预算为每应用 300 个动作。评估器按 Agent 报告与已知缺陷描述的匹配计算 Recall，并给出触发位置曾显示的 Reach 及其中最终报告的比例。

## Key Results

- 同样使用 Opus 5.5，Claude Code 与简单 harness 的 Reach 分别为 94.7%、83.2%，总 Recall 为 72.6%、42.1%，已到达缺陷的报告率为 76.7%、49.4%（Table 1）。
- 报告匹配由 LLM judge 完成。作者抽检分层选取的 60 个判断，与两名标注者取得一致后的判定相符的比例为 96.7%（Table 4）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 20 个应用、95 项预置功能缺陷；主实验只用截图与像素动作，预算 300 操作 | benchmark-setting | §§4–5.1, §6 | 20 applications and 95 | source-verified |
| C2 | Recall 以预置缺陷为分母，Reach 表示触发位置出现；未匹配报告可能属于应用原有问题 | benchmark-setting | §5.1, Evaluation Metrics | fraction of injected defects | source-verified |
| C3 | Opus 5.5 在 Claude Code 和简单 harness 的 Reach 为 94.7%/83.2%，Recall 为 72.6%/42.1%，已到达集合上的 Recall 为 76.7%/49.4% | comparison | §5.2, Table 1, Opus rows | Cov., Reach, Recall | source-verified |
| C4 | 报告匹配 judge 的分层审计包含 60 次判断，与两名标注者共识一致率为 96.7% | number | §5.7, Table 4 | 96.7% (0.93) | source-verified |

## Strengths & Weaknesses

把 Reach 与 Recall 拆开，可看到相同模型更换 harness 后，两者变化幅度不同。两个 harness 的成套对照无法定位单一组件的贡献。Recall 的分母只涵盖预置问题；应用已有问题可能导致正确报告也无法匹配。

## Mind Map

```mermaid
mindmap
  root((GUITAR-Bench))
    问题
      无预告的功能检查
    设计
      截图探索与分层评测
    观察
      到达与正确报告分别计数
```

## Notes

可和 [[Topics/Harness-Component-Attribution|Harness 组件归因]] 对照，将模型固定后再消融上下文组织或工具配置。
