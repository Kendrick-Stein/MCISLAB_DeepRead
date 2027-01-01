---
title: "The First Tap Is Personal: Stage-Aware Personalization for Small Mobile GUI Agents"
authors: ["Jiaxing Zhao", "Qian Zha", "Jifeng Hu", "Shaoteng Liu", "Hanwen Wang", "Yuzhen Lei", "Shuangxue Liu", "Haoran Zhang", "Hongbin Xie", "Xuan Song"]
institute: ["Jilin University", "Northwestern Polytechnical University", "Peking University"]
date_publish: "2026-12-31"
venue: "arXiv"
tags: ["gui-agent", "instruction-following", "hci"]
url: "https://arxiv.org/abs/2612.49894v1"
arxiv_id: "2612.49894"
doi: ""
cite_key: zhao2026first
code: "https://github.com/BaiCubed/MiniMe"
rating: 3
content_scope: full-text
verification_status: source-checked
date_added: "2027-01-01"
---
## Summary
MiniMe 把个人历史的显式检索限制在选应用的第一步，后续靠适配过的模型看屏操作。AndroidIntent 离线日志支持这个省上下文的选择，但不能说明进入应用后就不需要个人偏好，也不能把逐步得分当成整项任务的完成率。

## Problem & Motivation
用户说“看一下热榜”，桌面图标无法告诉模型该开哪个应用。选对应用后，滑动、点击又可能只取决于当前界面。个人历史该在哪一步进入提示词，和模型是否学会操作，是两个不同的问题。

## Method
- 教师把历史任务改成不明说应用或参数的请求，动作沿用日志。按用户分三折，共享 LoRA 用另外两折训练；本人还可加个人 LoRA，验证集选权重，允许退回共享模型（C4）。
- 检索视图保留明确任务、动作和偏好。MiniMe 仅首步向提示词加入本人 BM25 前五条记录，之后仍有请求、截图、动作前缀和模型权重；RAG top-k 对同一索引逐步检索（C5）。关掉检索不等于抹掉所有个人信息。
- AndroidIntent 按用户时间切分，测试为中文模糊指令，775 条轨迹、7,915 步。CSR 先按指数衰减权重汇总逐步得分，再对用户等权平均，越早的步骤越重要。离线逐步评分不会让错误点击改变下一屏（C1–C3）。

## Key Results
- **主比较**：Qwen3-VL-4B-Instruct 上，MiniMe 与 RAG top-k 的用户宏平均 CSR 为 50.95% 和 47.72%，每步提示词 724 和 3,131 tokens。82 位用户中 56 胜、2 平、24 负；主比较配对置换检验未校正 p=0.043，配对 bootstrap 95% 区间为 [−0.00, +6.24] 个百分点。另两个训练种子的增益区间均跨零（C6–C7）。不按步序加权时，用户宏平均逐步成功率仍领先，38.93% 对 30.07%（C20）。
- **收益在哪**：移除首步检索，App@0 从 72.52% 降至 46.45%，后续步骤成功率仅从 36.16% 变为 35.99%；改用他人历史，CSR 降到 36.52%。保留检索但移除个人 LoRA，CSR 反而为 52.40%，差异不显著，不能据此认定等效（C8–C9、C12）。
- **逐步检索对照别混用**：表 8 将 MiniMe 改为逐步检索，CSR 50.55%；表 6 的共享适配器加逐步检索为 52.6%，两者均为每步 1,635 tokens。后一个配置的不加权逐步成功率也达到 40.64%（C10–C11、C20）。首步方案节省上下文，但并不在所有配置中得分最高。
- **延迟**：独占 A40、batch 1、200 步测两轮，MiniMe 与 RAG 每步中位数为 320 ms 和 1.73 s，连动作输出格式也不同。固定共享适配器和 JSON 输出，首步与逐步检索分别为 326 和 382–389 ms，每步提示词 737 和 1,431 tokens。不能把整套方案的 5.4 倍速度差都归于检索时机，更不是手机实测（C13–C14）。
- **迁移**：User FingerTip 从同一用户池的 52 人重建 737 条 Type I 请求，只测选应用，用户宏平均准确率 72.46% 对 RAG 的 63.75%。这不是陌生人群的多步执行测试（C15–C16）。

## Evidence Ledger
页码按 [v1 PDF](https://arxiv.org/pdf/2612.49894v1) 顺序。仅核对原文，未复现；表格数字按列摘记。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 时间切分；测试 775 轨迹、7,915 步，按 82 人配对 | benchmark-setting | p4 §4 Data；p11 B | n=82 | source-verified |
| C2 | 用户宏平均 CSR 对早期步骤加权 | benchmark-setting | p4 §4 Metrics | α=0.6 | source-verified |
| C3 | 日志离线评分不传播前序错误 | benchmark-setting | p9 Limitations | 逐步对日志评分 | source-verified |
| C4 | 其他两折的模糊请求与原动作训练共享 LoRA，个人层可选 | causal-mechanism | pp3–4 §3 式 2–3、图 3 | 个人层允许零权重 | source-verified |
| C5 | 同一用户索引取前五，首步 vs 逐步 | benchmark-setting | p4 图 3c；p5 §4 Baselines | 首步取五条 | source-verified |
| C6 | 4B 主表 MiniMe/RAG 用户宏 CSR 50.95/47.72，每步提示 724/3131 | comparison | p6 表 1 对应行 | 724 | source-verified |
| C7 | 首种子增益 3.23 pp，未校正 p=.043，区间 [−0.00,+6.24]；另两区间跨零 | comparison | p11 B；p13 表 11 | 56/2/24 | source-verified |
| C8 | 去检索首步 72.52→46.45，后续 36.16→35.99 | comparison | p5 §5 Ablations | 46.45 | source-verified |
| C9 | 他人历史 CSR 36.52 | number | p12 表 8 他人行 | 36.52 | source-verified |
| C10 | MiniMe 逐步检索 CSR 50.55，提示 1635 | comparison | p12 表 8 逐步行 | 50.55 | source-verified |
| C11 | 共享适配器逐步检索 CSR 52.6，提示 1635 | comparison | p10 表 6 Hybrid；p11 A | 52.6 | source-verified |
| C12 | 移除个人层 CSR 52.40，Holm p=.21 | comparison | p12 E、表 7 | 52.40 | source-verified |
| C13 | A40 批大小 1，200 步两轮，不同格式中位延迟 320 ms vs 1.73 s | comparison | p5 §4 Implementation；p7 §5 Efficiency | 320 | source-verified |
| C14 | 固定共享模型和 JSON，326 vs 382–389 ms，737 vs 1431 tokens | comparison | p13 G Latency | 382–389 | source-verified |
| C15 | 同池 52 人重建 737 请求，无操作轨迹 | benchmark-setting | p13 H | 737 | source-verified |
| C16 | User FingerTip 用户宏选应用 72.46 vs 63.75 | comparison | p14 表 16 | 72.46 | source-verified |
| C17 | 严格别名匹配首步 68.26 vs 68.65 | comparison | p14 表 14 | 68.26 | source-verified |
| C18 | 验证总量 1553，设计选择报告 628 | benchmark-setting | p4 §4 Data；p11 B Validation | 628 | source-verified |
| C19 | 摘要末列有上述代码网址 | license-code | p1 摘要末 | 仅列链接，未核可用性 | source-verified |
| C20 | 不加权逐步用户宏平均 MiniMe/RAG/共享加 RAG 为 38.93/30.07/40.64 | comparison | p14 表 13 首列 | 40.64 | source-verified |

## Strengths & Weaknesses
最有价值的是固定模型后改动检索时机，再把首步与后续分开看。对“本人证据很有用”的支持强于“首步选得比 RAG 更准”：应用名从双向子串换成规范化别名精确匹配后，MiniMe 与 RAG 首步为 68.26% 和 68.65%，排序反转（C17）。复现前还需确认 §4 的 1,553 条验证轨迹如何对应附录 B 选型用的 628 条（C18）。

## Mind Map
```mermaid
mindmap
  root((MiniMe))
    Problem
      模糊意图与界面操作
    Method
      共享操作适配
      首步检索本人记录
    Results
      首步消歧受益
      同格式延迟收益缩小
      日志不测错误传播
```

## Notes
接续 [[Papers/2601-PersonalAlign]]：把应用固定，让偏好首次出现在中途，例如同一外卖应用中选择配送地址。比较只在首步、每步和出现歧义时才调取历史，在真实交互中同时看终态、打断用户次数和每任务总成本。这能区分“第几步”与“哪一步需要界面之外的信息”。本文未做该验证。
