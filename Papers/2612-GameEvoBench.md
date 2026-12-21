---
title: "GameEvoBench: Evaluating Multimodal Coding Agents under Evolving Game Requirements"
authors: ["Xinyi Zhou", "Yi Li", "Weiheng Li", "Yipeng Wei", "Hongda Li", "Shuo Sun", "Yajiao Wang", "Yu Lei", "Hongcheng Gao"]
institute: ["Beihang University", "University of Chinese Academy of Sciences", "Zhiman AI", "Tongji University", "Tsinghua University"]
date_publish: "2026-12-17"
venue: "arXiv"
tags: [instruction-following, task-planning, VLM]
url: "https://arxiv.org/abs/2612.28293"
arxiv_id: "2612.28293"
doi:
cite_key: zhou2026gameevobench
code:
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-21"
---

## Summary

GameEvoBench 通过连续修改同一 Godot 工程、逐轮验证当前有效需求，研究 coding agent 如何适应变化同时保留尚未被撤销的功能。其关键发现是终局正确无法代表全过程正确，部分跨阶段失败源于交互路径不可达而非单独忘记需求。

## Problem & Motivation

固定需求 benchmark 容易掩盖旧功能在连续修改中的破坏。一个工件可能达到最终目标，即使中间版本多次不可用。验证应保持需求版本、运行时交互和可见反馈的一致性。

## Method

- 从实际 Godot 工程构造多阶段 Add / Modify / Revoke 需求，维护当前有效需求版本。
- 每轮提交冻结，私有 validator 检查运行行为；行为通过后用 VLM 检查视觉反馈。评价结果不反馈给求解 agent，随后提交从前一工程和会话继续。
- Full 指预定阶段全部通过，Stage 为先按历史平均再跨历史汇总，Final 用独立的最终目标判据评估最后保存的工程。Retain 仅以之前通过且需求版本未变的条目为分母，不能将未通过或未能验证全视为独立功能回归。
- Active Specification Memory (ASM) 是 harness 从已发布的任务材料编译的当前有效需求状态；Standard 同样保留对话、自写笔记和工程。

## Key Results

- 360 个任务历史、1,979 个阶段，每历史 3–9 阶段。开放工程编辑，每配置每任务一次，四小时主动求解时间。
- Standard 的 Full/Stage/Final：GPT-6-Sol (Kimi Code) 51.4/65.8/62.5%；DeepSeek-V4.1-Flash 46.7/62.8/59.4%；Qwen3.8-27B 5.0/24.0/10.0%。六种 frontier 配置的 Final 高于 Full 8.9–15.8 个百分点。
- ASM：GPT-6-Sol Full 51.4→55.0%；DeepSeek Full 46.7→50.3%。双方时限与评价一致，但新增上下文不是等 token 对照，且没有跨独立任务学习。
- GPT-6-Sol 的自测阶段按仅直接函数调用/模拟玩家输入分类，通过率为 53.9/66.7%；无自测组 70.0%。这是单配置观察性分析，不应因相关性声称测试方式变化必然提升成功。
- GPT-6-Sol 的视觉 veto 把 Full 从 51.4 降到 48.9%，可能发现行为验证未覆盖的反馈错误；这不是独立 GUI-only 测试。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 360 历史、1979 阶段；3–9 阶段 | number | §3.4 | 构成数据 | source-verified |
| C2 | 一次配置运行、4h 主动求解、隐藏评分，逐阶段冻结 | benchmark-setting | §3.1, §4.1, App.A | 顺序评测协议 | source-verified |
| C3 | Full、Stage 和 Final 指标定义不等同；Retain 未获信用不等于显式回归 | benchmark-setting | §3.3, App.A.2–3 | 阶段与独立最终目标、需求级指标 | source-verified |
| C4 | GPT-6-Sol KC 51.4/65.8/62.5，DeepSeek 46.7/62.8/59.4，Qwen 5.0/24.0/10.0 | number | Table 2 | Full / Stage / Final 对应表行 | source-verified |
| C5 | 6 frontier 配置 Final 高于 Full 8.9–15.8 pp | comparison | §4.2 | 终局判据差异，非因果效应 | source-verified |
| C6 | ASM 两模型 Full 各 +3.6 pp | comparison | §3.5, §4.5, Table 4 | harness 编译已公开需求，保留原对话 | source-verified |
| C7 | 直接函数调用/模拟输入/无自测 53.9/66.7/70.0% | comparison | §4.4, Fig.5d, App.D.5 | 单配置观察性分组，可能存在选择偏差 | source-verified |
| C8 | GPT-6-Sol Full 行为 51.4→加入视觉 veto 48.9 | comparison | Table 5, §4.6 | 行为通过后视觉评判 | source-verified |

## Strengths & Weaknesses

区别单一操作正确和从真实入口可达很有价值。象棋弹窗遮挡已有导入功能的案例说明，直接调内部函数与真实用户能否完成操作是两个问题。文章同时指出已有功能失去 PASS 不一定是单独的显式回归：共享子系统不能运行时，多个需求会随之无法验证。

局限：项目和对话长期延续并且 agent 可以访问源代码，不能当成独立 GUI 任务或同策略多次复现的稳定性评测；ASM 由已知需求生成，不是 agent 自己从历史执行提炼的可执行技能。每任务单次运行、不同配置耗尽预算的比例也使跨模型排序不能被归结为模型能力一个因素。视觉 judge 是行为后的补充而非全部客观 ground truth。

## Mind Map

```mermaid
mindmap
  root((GameEvoBench))
    Problem
      Evolving requirements
      Terminal-only blind spot
    Method
      Persistent project
      Active specification memory
      Behavior and visual validation
    Results
      Full Stage Final
      Requirement retention
      Cross-stage interaction
```

## Notes

对 GUI agent 自演化的启发是保留不等于最终完成：可以在独立任务中定义先前已掌握的行为与受保护的环境状态，加入改变后的交互入口及第三方对象干扰，分别测正确写入、正确停止、错误写入、不可验和旧技能回归。此处是跨领域启发，还需要 GUI-only 对照，不能将本 benchmark 当作 GUI 自演化成果。原文：[v1](https://arxiv.org/html/2612.28293v1)。
