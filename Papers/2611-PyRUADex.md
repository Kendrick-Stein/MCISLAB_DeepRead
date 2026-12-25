---
title: "PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents"
authors: ["Feixiang Ruan", "Guodong Lv", "Kewei Zhang", "Wenbo Huang", "Yintianrun Zhang", "Qiang Wang", "Ruiyang Si", "Shunyu Yang", "Shulong Jiang", "Weicheng Duan", "Rui Ni", "Jianxin Bi", "Lekai Wang", "Yuze Fan", "Haobo Li", "Zeliang Fu", "Jiankun Zhang", "Duomin Wang", "Enze Xie", "Daquan Zhou"]
institute: ["Peking University", "National University of Singapore", "NVIDIA", "Tongji University", "University of Chicago"]
date_publish: "2026-11-24"
venue: "arXiv"
tags: ["manipulation", "sim-to-real", "robot-use"]
url: "https://arxiv.org/abs/2611.33144"
arxiv_id: "2611.33144"
doi: ""
cite_key: ruan2026pyrua
code: "https://github.com/DAGroup-PKU/PyRUA-Lean/tree/dex"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

PyRUA-Dex 让 coding agents 在仿真里为每项双手灵巧操作任务编写程序，经过随机布局测试与改写后冻结。评测时由程序直接读取观测和执行动作，开发成本发生在测试回合之前。

## Problem & Motivation

灵巧手的高质量示范不易收集。即使在线 coding agent 能做出一次正确动作，每次测试都重新规划的成本也很高；能否将探索结果变成一个换布局后仍可执行的程序，是另一项可独立测量的能力。

## Method

多个 agent 并行探索技能与组合方式，再把尝试中成功的部分整理为任务库和一个程序。随后反复用随机布局检查失败并修订，选择验证成绩较好的版本；测试时冻结程序，无需语言模型参与。硬件部分先校准仿真，再用硬件运行反馈协助修订。

## Key Results

Bench2Dex 含 26 个任务。四个扰动通道平均，探索后成功率 44.6%，经 refinement 达 60.6%；合成指标 Score 分别为 59.1 与 72.9。后者还包含阶段完成和执行效率（§4.1，Table 1）。

DexJoCo 的 11 项任务在每设置、每任务用三个随机种子各评测 50 回合。完全随机化时程序成功率为 81.0%（Table 2）。作者演示了真机运行，硬件任务的可靠性统计来自校准仿真；论文未以反复硬件试验估计真机成功率（Table 3，§6）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 探索与修订产生每任务的冻结程序，测试执行不调用语言模型 | causal-mechanism | §3, §4.1, Table 1 | frozen；no LLM at evaluation | source-verified |
| C2 | Bench2Dex 26 个任务四通道平均，探索→修订成功率 44.6→60.6%，Score 59.1→72.9，Score 包含阶段完成与效率 | comparison | §4.1, Table 1 | 44.6 / 60.6；59.1 / 72.9 | source-verified |
| C3 | DexJoCo 11 个任务、每设置每任务三个种子各 50 回合；完全随机化成功率 81.0% | benchmark-setting | §4.1, Table 2 | three seeds of 50；81.0 | source-verified |
| C4 | 展示了硬件执行；硬件任务的重复可靠性在校准仿真中度量 | benchmark-setting | Table 3, §6 | simulation validation layouts | source-verified |

## Strengths & Weaknesses

任务程序可脱离语言模型评测，让测试成本与开发投入容易分别核算。由于每个任务都经历了专门探索，换一个目标所需的开发成本应与同一任务换布局的泛化成绩分开。真机示范提供可执行性的证据，可靠性还需要硬件重复试验。

## Mind Map

```mermaid
mindmap
  root((PyRUADex))
    并行探索
    随机布局修订
    冻结程序部署
    仿真统计与真机演示
```

## Notes

与 [[Papers/2610-OpenRUA]] 比较时应记录推理发生在开发时还是任务执行时，并明确每项任务是否已有探索机会。 [论文全文](https://arxiv.org/pdf/2611.33144)
