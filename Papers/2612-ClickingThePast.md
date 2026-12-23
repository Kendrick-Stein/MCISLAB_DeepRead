---
title: "Clicking the Past: When Screen History Misdirects Computer-Use Agents"
authors: ["Tianyu Ding", "Jinxin Zhou", "Luming Liang"]
institute: ["Microsoft"]
date_publish: "2026-12-21"
venue: "arXiv"
tags: [gui-agent, computer-use, VLM]
url: "https://arxiv.org/abs/2612.33907"
arxiv_id: "2612.33907"
doi: "10.48550/arXiv.2612.33907"
cite_key: ding2026clicking
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-23"
---

## Summary

即便最新画面已经稳定，旧截图仍可能诱导点击曾经的目标位置。Decoupled Grounding 以同一冻结模型的两次独立调用分离历史语义识别和当前定位，避免第二次 prefill 读入过期视觉坐标。

## Problem & Motivation

当前 CUA 日益依赖视频和连续观察；历史能解释已经消失的提示，但旧位置不应决定当前坐标。问题与真实 UI 尚未完成更新的延迟不同：这里最终截图本身已经静止，模型仍受到不相关历史干扰。

## Method

构造 300 段八帧、2Hz 的移动界面，末帧静止。200 个 named targets 可独立定位；100 个 vanished cues 的末帧按 25 组四元组共享，因此仅看末帧的确定性模型最多正确 25%。通过历史、末帧重复、固定 identifier、prefill 与 decode attention masking 的对照区分语义信息、位置误导、视觉 token 数等因素。

Decoupled Grounding 第一阶段输出稳定目标文字或外观描述；第二阶段在清空 KV 的新调用中只读最新截图、原始指令及候选描述。冲突时以原指令为主。不训练权重。对真实录制屏幕和本地真实运行的网页另做离线定位与实际执行验证。

## Key Results

| Setting | 作者报告 |
|:--|:--|
| Table 1, Qwen3-VL-8B named | 单末帧 197/200，8 帧历史 2/200（184 旧位置），8 次末帧 192/200；vanished Joint 能命名100/100，却只点中2/100。 |
| Fig.2 干预 | 8B named 2→20/200（decode mask）→151/200（双 prefill mask）；对 vanished cue，同类遮蔽无法兼顾目标识别。 |
| Fig.3 | 7 个 primary models vanished 0–16%→90–97%，700 对中 618 提升、0 退化；固定标识、仅去掉前帧的 6 模型对照 +57–96pp。 |
| Fig.4 SS-E | 167 个被筛选的移动录像，8B 单帧142/167、历史15/167、解耦136/167，旧位置88→0。235B 和397B 的独立 64 cues 子集从8和30→各64，非全基准。 |
| Fig.5 | 稳定网页48项 8B 0→48；单独的32个五步自治 Gitea 任务，Name-only 27/32 最终目标成功，Full 仅15/32（28 次曾关闭，12次重新打开，一次误关闭其他13项）。 |

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 300 序列，200 named/100 vanished，8 帧2Hz；确定性末帧上限25/100 | benchmark-setting | §3.1 | 末帧静止，平衡四元组共享 | source-verified |
| C2 | 197→2，末帧重复192，old184；Joint 命名100/100命中2/100 | comparison | §3.1 Table 1 | 排除仅由视觉 token 增量解释 | source-verified |
| C3 | decode mask 20、双 prefill mask151/200；vanished 下有限 | ablation | §3.2 Fig.2 | Qwen3-VL、UI-TARS 两代；闭源架构未检验 | source-verified |
| C4 | 同冻结模型两次新调用，7 模型700对618改善；固定标识600对 | comparison | §3.3, §4.1 Fig.3 | 第二阶段保留原指令；固定标识对照是6模型 | source-verified |
| C5 | SS-E 167 段，8B 142→15→136，old88→0 | comparison | §4.2 Fig.4 | 离线录制目标框，不是实时闭环 | source-verified |
| C6 | 235B/397B 64 cue 子集 8/30→64/64 | comparison | §4.2 Fig.4 | 标识均64/64；不外推所有大模型 | source-verified |
| C7 | 48 稳定任务 0→48；32 自治 Full15、Name-only27；重开12/28 | evidence-boundary | §4.3 Fig.5 | SQLite 结束状态：当前命中不等于完成；Gridly256次无持久编辑 | source-verified |
| C8 | 缩略历史 Name-only 本地中位时延比全分辨率 Direct-8 低18–65% | latency | §4.1, §5 | 托管 API 额外往返；2Hz 非 Skydive 内部验证；无跨任务技能测量 | source-verified |

## Strengths & Weaknesses

最强对照不是两次调用比一次调用，而是固定第二次提示与第一阶段 identifier，单独改变历史帧；同一 token 预算的重复末帧对照也收紧替代解释。注意机制证据局限于指定模型并且序列多为旧坐标清晰可追踪的移动目标。真实场景的多步操作与终止仍需验证：保留完整指令可能导致已完成任务被重复执行。离线最终框指标不能取代最终持久状态，且没有跨 episode 的技能维护试验。

## Mind Map

```mermaid
mindmap
  root((Clicking the Past))
    Problem
      Stale visual coordinates
      Vanished target cues
    Method
      Prefill diagnostics
      Separate identification and grounding
    Results
      Controlled moving interfaces
      Recorded and live comparison
      Final state verification
```

## Notes

[全文 v1](https://arxiv.org/html/2612.33907v1)。与 [[Papers/2610-RightClickWrongBox]] 的真实动作结果诊断一致：落点与最终持久状态不能混用。历史同会话定位干扰是跨任务经验负迁移的候选机制，而非已经证明的跨任务效应。
