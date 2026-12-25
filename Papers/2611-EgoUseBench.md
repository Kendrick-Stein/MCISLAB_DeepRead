---
title: "EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts"
authors: ["Yurun Chen", "Biao Yi", "Qihang Yu", "Keting Yin", "Shengyu Zhang"]
institute: ["Zhejiang University"]
date_publish: "2026-11-25"
venue: "arXiv"
tags: ["gui-agent", "web-agent", "video-understanding"]
url: "https://arxiv.org/abs/2611.34466"
arxiv_id: "2611.34466"
doi: "10.48550/arXiv.2611.34466"
cite_key: chen2026egousebench
code: "https://github.com/YurunChen/EgoUseBench"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

EgoUseBench 用第一人称视频驱动网页任务。用户修改要求或视频出现新线索时，Agent 需要判断先前操作是否仍满足当前目标。 [论文全文](https://arxiv.org/html/2611.34466v2)

## Problem & Motivation

日常委托可能只说“找一个这样的”，所指对象及后续变化在视频中。固定文本任务无法区分首次选择失败与目标变化后没有撤销旧选择。

## Method

基准有 693 个任务版本。200 个基础任务各构造显式指令、预先给视频、执行期间逐步给视频三种设置，另有 93 个在线组合任务。Graft 更新要求，Refresh 更新视觉线索，Clarify 接受主动提问并返回预写回答。主评测在浏览器上每任务每条件跑一次，最多 20 个决策步；程序把终态网页的实体、数量与字段和可接受答案集合比较。

## Key Results

- 在相同 200 个基础任务上，六模型平均成功率为显式指令 86.1%、离线视频 64.2%、在线视频 63.4%。离线与在线相差约 0.8 个百分点，显式指令与在线相差约 22.7 个百分点（Table 2，汇总据正文）。
- 在 98 项相同 Graft 任务上，DeepSeek-V4.1-Flash 于执行中收到修改时成功率为 73.5%，先完成后唤醒为 53.1%。两组共享网站状态与 20 步预算（Table 3a）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 693 个任务版本由 200 个三条件基础任务与另 93 个在线组合任务组成 | benchmark-setting | §§1, 4.1, 4.5; App. A | 293 Online | source-verified |
| C2 | 主评测 200 题每条件一次、最多 20 次决策，按最终网页规范化状态匹配已验证目标计分 | benchmark-setting | §§3.4, 4.1, Eq. 3 | 20 decision steps | source-verified |
| C3 | 六模型在显式指令、离线和在线三条件下的平均 SR 为 86.1%、64.2%、63.4% | comparison | §1 p.3, §4.3, Table 2 | 86.1%, 64.2%, 63.4% | source-verified |
| C4 | 98 项配对 Graft 任务上，DeepSeek 在执行中更新为 73.5%，待机后唤醒为 53.1%，两条件共用 20 步预算 | comparison | §4.4, Table 3a | Concurrent; Wake-up | source-verified |
| C5 | Clarify 首次提问返回预写回复，最终判分不要求先提问 | benchmark-setting | §§3.3–3.4, Questions, Eq. 3 | fixed reply | source-verified |

## Strengths & Weaknesses

可接受终态允许先做错再纠正，适合研究更新后的动作撤销。显式指令直接给出决策依据，平均分与在线视频之间的落差同时包含了理解视频和处理变化两项负担。固定的澄清回复只能检验发问时机，无法评价提问内容的质量。

## Mind Map

```mermaid
mindmap
  root((EgoUseBench))
    问题
      物理情境改变网页目标
    设计
      录像回放与网页状态独立推进
    观察
      已完成的动作需要复查
```

## Notes

与 [[Papers/2611-CUASEE|CUA-SEE]] 分别从单次执行内的目标更新与跨版本的任务环境变化考察 GUI 评测。
