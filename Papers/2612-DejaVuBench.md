---
title: "DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?"
authors: ["Dongyang Fan", "Alex Gronskiy", "JP Vasseur", "Besmira Nushi"]
institute: ["NVIDIA", "EPFL"]
date_publish: 2026-12-07
venue: "arXiv"
tags: [self-improvement, LLM]
url: "https://arxiv.org/abs/2612.10884"
arxiv_id: "2612.10884"
doi: ""
cite_key: fan2026dejavubench
code: ""
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: 2026-12-10
---

## Summary

DejaVuBench 分开测量 agent 把经验用于下一项任务和用于重做同一道题的能力。Sonnet-5.5 在 APIArch 上携带自写文件后，每个记录任务的平均输入从 408.3k 降到 149.8k token，400 道核心任务的通过率从 57.9% 降到 31.8%。在同题重试中，保留记忆带来的收益还随 verifier 反馈的详细程度改变。[原文表 2、图 7](https://arxiv.org/pdf/2612.10884v1)

## Problem & Motivation

重复探索同一份数据或 API 会增加后续任务的成本。写下一次成功的做法可以节省这些开销，但如果笔记只在特定客户、记录或旧规则下成立，随后的任务也会继承这个错误。同题重试还需控制多次独立尝试本来就能带来的收益。

## Method

跨任务部分包括数据分析 DABStep、客服工单 PolicyDesk 和金融 API 工作流 APIArch。对照组逐题开启新会话，ICL 组保留会话并在上下文接近上限时压缩，file store 组仅跨会话保留 agent 自己读写的文件，Mem0 组由另一个模型提取事实并追加到记忆库。PolicyDesk 在任务流中修改业务规则，使旧经验有机会在后续任务中失效。重试部分用 SBV-Hard、EdgeBench-Lite 和 SWE-Marathon 比较保留经验再试与独立采样，并按任务设计比较可得到的 verifier 反馈。[原文 §3.1–3.2](https://arxiv.org/pdf/2612.10884v1)

## Key Results

- 在 APIArch，Sonnet-5.5 的逐题独立组、file store 和 ICL 的通过率依次为 57.9 ± 2.4%、31.8 ± 39.8%、98.6 ± 0.1%（均值 ± 已完成种子的样本标准差）。file store 节约了输入 token，跨种子的差异却很大。[原文表 2](https://arxiv.org/pdf/2612.10884v1)
- PolicyDesk 的欧盟退款工单提供了一个可定位的例子。Sonnet 的三个 file store 种子在这一子集上分别通过 50%、99%、48%。高分种子记录“尝试退款，若被拒绝再开 credit note”的条件程序，另外两个种子持续依赖早期工单中“退款总是失败”的经验。[原文 §4.1.1–2、图 4](https://arxiv.org/pdf/2612.10884v1)
- SWE-Marathon 只取 15 个 CPU 任务，每次重置工作区，每题含首次在内共可尝试 10 次，成功即停。只给通过或失败时，GPT-6-Astra 用 file store 和独立 Best-of-10 打平，Opus-5.5 用 file store 多解一道。保留相同文件机制，改给详细 verifier 反馈，两者的累计通过率分别从 46.7% 升至 80.0%、从 60.0% 升至 93.3%。[原文 §4.2.1–2、图 7](https://arxiv.org/pdf/2612.10884v1)

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 六个套件按跨任务和同题重试各分三项，跨任务有独立、ICL、文件和本文的只追加 Mem0 对照 | benchmark-setting | §3.1–3.2、表 1 | 重试另与独立采样比较 | source-verified |
| C2 | Sonnet 在 APIArch 上独立、文件、ICL 的通过率依次为 57.9±2.4、31.8±39.8、98.6±0.1%，前两组平均输入为 408.3k、149.8k | comparison | 表 2、表 7 | 通过率按 400 个核心任务，token 按全部记录任务。通过率报告已完成种子的均值与样本标准差 | source-verified |
| C3 | PolicyDesk 欧盟退款子集上 Sonnet 文件组三个种子为 50%、99%、48%，高分种子记录了有条件的回退程序 | comparison | §4.1.1–2、图 4 | 其余两组依赖旧规则 | source-verified |
| C4 | SWE-Marathon 15 项、最多十次、逐次重置工作区，同文件机制改用详细反馈，Astra 46.7→80.0%、Opus 60.0→93.3% | comparison | §4.2.2、图 7 | CPU 子集、成功即停 | source-verified |
| C5 | 同一子集、二元反馈下 file store 相比独立 Best-of-10，Astra 打平、Opus 多过一道题，尝试上限一致 | comparison | §4.2.1、图 7、表 9 | 各组实际 token 消耗另报 | source-verified |
## Strengths & Weaknesses

把同一条规则的写入、检索和后续动作串起来，可以查出错在第一次概括，还是后来沿用时忽略了条件。这类轨迹能解释不同种子的分歧，却无法单独估计“改写为条件程序”能让多少任务恢复。后者需要在同一任务流与模型上固定记忆读写时机，只改变规则的表述并重放。重试实验则应同时看尝试上限、总 token 和反馈内容，才能判断经验是否真的节约了试错成本。

## Mind Map

```mermaid
mindmap
  root((DejaVuBench))
    跨任务
      共享 API 和数据
      规则改变后复查旧笔记
      同时测成功率和 token
    同题重试
      重置工作区
      比较独立采样
      控制反馈细节
```

## Notes

对 GUI agent 的知识更新，可借用 PolicyDesk 的任务配对方式。在界面规则变更前保留相同的经验记录，变更后分别统计是否识别冲突、是否修订规则，以及修订是否在下一任务生效。本文的规则变更证据来自 API 工单。
