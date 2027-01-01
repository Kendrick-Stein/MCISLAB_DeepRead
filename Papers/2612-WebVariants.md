---
title: "Same Website, Different Implementations: Rethinking Robustness of Web Agents"
authors: ["Dongjin Kang", "Gunhee Kim"]
institute: ["Seoul National University"]
date_publish: "2026-12-27"
venue: "ICLR 2027"
tags: [gui-agent, web-agent]
url: "https://arxiv.org/abs/2612.43324v1"
arxiv_id: "2612.43324"
doi: ""
cite_key: kang2026same
code: "https://github.com/1eastar/WebVariants"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2027-01-01"
---
## Summary

网页换了实现，成功率相近也不能说明做对的是同一批任务。WebVariants 固定目标与后端判据后发现，给 Qwen3.5-35B-A3B 的截图加上元素标记，能在全部版本稳定做对的任务占比上升，至少能在一版做对的任务占比却下降（C4、C6–C8、C19–C20）。

## Problem & Motivation

如果 Gmail 的搜索按钮仍能用，但无障碍树里只剩一个没有名字的按钮，智能体还能找到它吗（p.35 Fig.16）？单版本反复运行只能测该版本内的稳定性。换版本后还要分清：智能体从未达到目标，还是已经做对却没有及时停下。

## Method

- **构造**（C2–C4）：人工检查并修复 WebArena-Infinity 的 9 个种子站点。保留 Default；Div-25% 将随机四分之一的语义交互元素改用 div 和事件处理器；Poor-A11y 移除部分可访问性信息；Icon-UI 把部分文字换成图标；Flat-UI 在 Icon-UI 上再弱化边框、背景等线索。把默认版人类成功轨迹按跨版本目标 ID 在其余版本回放，五版均通过同一确定性后端检查才收录。智能体看不到这些 ID。
- **运行与计分**（C5–C6；pp.19–20 §D.3、Tables 6–7）：主实验用 BrowserGym。通用模型可按浏览器元素编号 BID 操作，也可按坐标操作；T 表示无障碍树，V 表示截图。每次重置环境，发出 `done()`、报告不可行、用满 60 步或遇不可恢复错误即停止，停止后查后端。每个任务在某版独立跑三次，三次全成才算该版通过（Pass^3，不是三选一）。令 m 为该题通过的版本数，C 是 m≥1 的任务占比，R 是这些任务的平均 m/5（无覆盖时为零），F1impl 是 C、R 的调和平均。
- **训练对照**（C10–C11）：7 个源站另选 176 道训练题，不与评测题重叠；主划分留出 elation-patient-communication 与 paypal-my-wallet，共 52 道测试题。用 T+V 成功轨迹分步做 SFT。每轮排除一种实现 h，混合组把同一批题分摊到其余四版，每题一条；对照取四个各用单一版本训练的模型的均值。每个模型均用 176 条轨迹。

## Key Results

- **看同题交集**：Qwen3.5-35B-A3B（BID，T+V）在 Default、Flat-UI 的 Pass^3 分别为 28.51%、28.95%；全部任务中，至少三版通过的占 25.44%，五版全过的只有 6.14%（C7–C8）。后者是五版交集，不能据此反推前两版的交集。
- **同模型换观测，指标朝相反方向走**：把上述截图换为 Set-of-Marks（SoM）标注图，五版全过占比从 6.14% 升到 8.33%，而 C 从 41.67% 降至 36.84%，R 从 58.95% 升至 66.43%，F1impl 从 48.82 降至 47.40（C19–C20）。R 的分母随覆盖集合变化，不能说原来会做的题变稳了；五版全过占比的分母则固定。
- **看收尾**：作者事后用 verifier 检查中间状态，不给智能体反馈。只看曾经达标的轨迹，Gemma4-26B-A4B-it（T+V）未能用 `done()` 成功结束的比例在 Poor-A11y 为 81%，Flat-UI 为 55%（C9）。这是条件比例，不是全部任务的最终失败率。
- **看双重留出**：仅在未见站点的未见实现 h 上测 Pass^3，再对 h 求平均。混合组相对单版均值，Qwen3.5-4B 提高 8.56 个百分点（任务配对 bootstrap 95% CI：4.52～12.12），Gemma-4-E2B-it 提高 1.73 个百分点（−1.83～5.38，区间含零；C12–C13）。
- **看预算分配**：改看留出站点跨版本的 F1impl，176 题各一版优于 88 题各两版和 44 题各四版；主划分两模型如此，另外两组站点划分只报告了 Qwen3.5-4B 的同向结果（C14）。这里固定的是轨迹条数，不能当作算力等价。

## Evidence Ledger

[原文 v1](https://arxiv.org/pdf/2612.43324v1)；独立核对仅指原文支持，未复现实验。日期取 v1，会议据 PDF 页眉；代码仅记录作者链接，未核仓库内容或许可。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 作者列出代码地址 | license-code | p.1 Code | 见页首链接 | source-verified |
| C2 | 9 站各五版，228 题合计 1,140 个实例 | benchmark-setting | p.4 §3.2；p.17 Table 4 | 1,140 | source-verified |
| C3 | Default 外四版改变语义标签、可访问性信息、可见标签或样式 | benchmark-setting | pp.4–5 §3.2.2；p.16 §C.1 | 见变体定义 | source-verified |
| C4 | 隐藏目标 ID 回放人类轨迹，五版同一后端检查 | benchmark-setting | p.5 §3.2.3；p.18 §C.2.4 | canonical | source-verified |
| C5 | 逐次重置，四类终止条件，终止后评分 | benchmark-setting | p.19 §D.3 | 60 | source-verified |
| C6 | 版内三次全过；C 为覆盖，R 为条件均值，F1impl 调和 | benchmark-setting | p.5 §3.3 | harmonic | source-verified |
| C7 | Qwen3.5-35B-A3B T+V 默认与扁平版 28.51%、28.95% | comparison | p.31 Table 15 | 28.95 | source-verified |
| C8 | 同设置至少三版 25.44%，五版 6.14% | comparison | p.27 Table 13 | 25.44 | source-verified |
| C9 | Gemma4-26B-A4B-it T+V 曾达标后未成功收尾，Poor 81%、Flat 55%，事后判定 | comparison | p.7 §4.4；p.8 Fig.4 | 81% | source-verified |
| C10 | 主划分七站另训 176 题，两站留出 52 题 | benchmark-setting | p.8 §5.1；p.21 §D.4.1；p.28 §E.9.1 | 52 | source-verified |
| C11 | 排除 h，每模型 176 条；混合组对四个单版模型均值 | benchmark-setting | pp.8–9 §5.1、5.3；pp.21–22 §D.4 | 176 | source-verified |
| C12 | 双留出 Qwen3.5-4B 平均增益 8.56 pp，区间 [4.52,12.12] | comparison | pp.9–10 §5.3、Table 3 | +8.56 | source-verified |
| C13 | 同口径 Gemma-4-E2B-it 1.73 pp，区间 [−1.83,5.38] | comparison | pp.9–10 §5.3、Table 3 | +1.73 | source-verified |
| C14 | 留出站 F1impl 以 176×1 最好，Qwen 另有两组划分 | comparison | p.10 Fig.7；pp.28–30 §E.9.1、Fig.13 | highest | source-verified |
| C15 | 每个微调配置仅训练一次 | benchmark-setting | p.22 §D.4.2 | once | source-verified |
| C16 | 九站首页树相对默认版不匹配行比例：Flat 12.7%、Div 9.7% | comparison | p.28 Table 14 | 12.7 | source-verified |
| C17 | Poor 下正文把 BrowserAgent 写成 3.07%，两表均为 3.51% | comparison | p.7 §4.2；p.6 Table 1；p.31 Table 15 | 3.51 | source-verified |
| C18 | 加入截图有新解也有退步 | comparison | p.27 §E.7；p.32 Fig.14 | regressions | source-verified |
| C19 | Qwen3.5-35B-A3B 加 SoM 后 C、F1impl 降，R 升 | comparison | p.31 Table 15 | 66.43 | source-verified |
| C20 | 同模型加 SoM 后五版全过 6.14%→8.33% | comparison | p.27 Table 13 | 8.33 | source-verified |

## Strengths & Weaknesses

- **价值**：人类回放证明有一条可行路径，能排除一部分坏环境。作者还拆开新解与退步（C18），比只报总分更适合检查能力保持。
- **控制边界**：可行不代表人或智能体同样容易操作。九站首页去掉 BID 和缩进后，Flat-UI 与 Default 的无障碍树不匹配行占 12.7%，高于 Div 的 9.7%（C16）。不能把 Flat 的差异全归于视觉，也不能把行差异当成语义损失。
- **外推边界**：留出站点仍同源，没有覆盖线上个性化和持续改版（p.15 App.A）。每配置只训练一次（C15），任务重采样区间不含重新训练的波动。这里测的是 SFT 后迁移，不能据此断言部署时修改技能能保住旧能力。
- **原文勘误**：Poor-A11y 下，正文把 OpenWebRL-4B 对 BrowserAgent 写成 14.91% 对 3.07%；两张表均列 BrowserAgent-RFT 为 3.51%，3.07% 属于 Go-Browse（C17）。

## Mind Map

```mermaid
mindmap
  root((WebVariants))
    Problem
      同题换实现还能否稳定完成
    Method
      隐藏目标回放与后端验收
      版内重复与跨版交集
      留站与留实现
    Results
      五版全过增加但覆盖缩小
      曾经达标不等于成功收尾
      双重留出增益依模型而变
```

## Notes

§4.4 的条件样本随实现变化。某版只剩简单任务能到达目标，也会改变收尾比例；即使收尾失败，也可能是已识别完成但仍继续操作。**不能用这项统计直接估计识别错误。**

可检验的设计（未执行）：在相同任务和后端状态上，给不同前端重建等价的完成与近完成快照，固定历史、剩余预算和动作接口。分支 A 只判断是否完成，分支 B 独立选择下一动作，不把 A 的回答传入 B。分别记近完成时误停、已完成时未停、继续操作后破坏结果；自然运行另报到达率。这样能把识别与停止决策分别测量，但不能把分支回答当成原运行的内部信念。对技能更新还需固定更新前的成功集合，逐题记失守与新增，另留从未参与修订的版本测迁移。
