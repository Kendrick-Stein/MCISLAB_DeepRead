---
title: "Action Decision Models for Computer Use"
authors: ["Zixian Ma", "Piotr Teterwak", "David An", "Jiayuan Yan", "Qijia He", "Xunmei Liu", "Arijit Ray", "Shaoxuan Li", "Linxin Song", "Bryan A. Plummer", "Kate Saenko", "Zihan Wang", "Zhongzheng Ren", "Ranjay Krishna"]
institute: ["University of Washington", "Boston University", "University of Southern California", "2077AI", "Ai2", "University of North Carolina"]
date_publish: "2026-12-07"
venue: "arXiv"
tags: [gui-agent, web-agent, agentic-RL]
url: "https://arxiv.org/abs/2612.11711"
arxiv_id: "2612.11711"
doi: ""
cite_key: ma2026action
code: "https://github.com/RAIVNLab/action-decision-models"
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-11"
---

## Summary

Action Decision Model（ADM）在 actor 提出的动作之间选一个执行。离线生成标签时，教师看到每个候选执行后的短程轨迹；部署时学生只用当前观测、历史与候选做选择。在相同本地浏览器和五个候选的条件下，三个 Web 基准的平均成功率从多数投票的 40.5% 提高到 ADM-4B 的 45.7%。[原文 v2，§2、表 1](https://arxiv.org/html/2612.11711v2)

## Problem & Motivation

多个候选都可能符合指令，但执行后有的打开目标页面，有的只改变无关状态。部署时逐个试会增加开销，也可能无法还原原状态。作者研究已发生的分支结果能否用于训练判别器，让后续决策利用这些经验。

## Method

冻结的 actor 在同一状态生成多个候选。教师查看各候选的后续观测，再选出优先动作。Web 默认使用包含动作直接后果在内的四个未来状态。学生只用决策前可见信息预测教师选择的候选。部署有两种实现，一种使用独立 4B decoder，另一种复用 actor 特征、由小的决策头排序。作者还把偏好对用于更新 actor，测试撤掉选择器后能否直接改善策略。[§§2–4](https://arxiv.org/html/2612.11711v2)

## Key Results

- 在本地浏览器、每任务至多 30 步的设置下，WebVoyager、Online-Mind2Web 与 DeepShop 等权平均。SFT-4B 单候选为 39.9%；五候选多数投票为 40.5%，ADM-4B 为 45.7%。WebVoyager 和 DeepShop 用 GPT-4o 判分，Online-Mind2Web 用 GPT-5.6 Terra。以上为三次评测均值；站点阻断或 harness 故障触发一次重跑，仍无效的 episode 计失败。[表 1、附录 A.1](https://arxiv.org/html/2612.11711v2)
- 相同教师输出格式、推理设置与输出预算下，只改变标签能否利用后续观测，ADM-4M 相对无前瞻标签提高 7.3 个百分点（配对任务 bootstrap 95% CI 为 5.3 至 9.4）。ADM-4B 在这个对照里相差 0.0 个百分点（−1.9 至 2.0）。这限制了“学生越强越能受益于前瞻标签”的推断。[附录 B.5、表 A9](https://arxiv.org/html/2612.11711v2)
- 在 361 道 OSWorld-Verified 任务中，桌面 SFT 策略 Qwen3.5-9B 完成 201 道（55.7%），搭配五候选 ADM-4B 完成 217 道（60.1%）。各环境分别训练 ADM，桌面结果衡量同一种训练思路在新环境中的适用性。[图 8、附录 A.3、表 A8](https://arxiv.org/html/2612.11711v2)
- Web 上的 ADM-4M 和 ADM-4B 均达到 45.7% 平均成功率，计入 actor 生成候选的估算推理计算分别为每题 0.85 与 1.42 PFLOPs。部分系统的计算开销和成功率取自不同采集窗口。[图 7、附录 A.7](https://arxiv.org/html/2612.11711v2)
- 在另一组离线 actor 训练实验中，SFT-4B、偏好对 DPO 和在成功轨迹中额外提高选中动作似然的 RPO 的三基准平均成功率为 39.4%、42.1%、45.1%。这组结果回答的是如何利用已选动作来训练策略。[表 2、§4.1](https://arxiv.org/html/2612.11711v2)

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 冻结 actor 生成候选，教师可以查看短期实际分支，学生根据当前历史与候选学相对偏好，Web 默认 H=4 | benchmark-setting | §§2.1–2.3,3.1–3.2, App.A | 冻结 actor 生成候选；离线教师能看候选动作的真实执行后续，学生的输入仅含当前任务和交互历史（含当前观测）、候选。Web 的默认 H=4 含候选动作效果和其后 3 步。在线选择仅执行选中动作。 | source-verified |
| C2 | 30 步、本地浏览器、三基准等权、三次评估均值，单候选/五候选多数投票/五候选 ADM-4B 为 39.9/40.5/45.7% | comparison | §3.2, Table 1 local 30-step panel, App.A.1 | 三个 Web 基准等权的三轮均值：一候选 SFT-4B 39.9%，五候选投票 40.5%，五候选 ADM-4B 45.7%。三组都是本地浏览器上限 30 步，作者将无效回合计入失败。WebVoyager 与 DeepShop 使用 GPT-4o，Online-Mind2Web 使用 GPT-5.6 Terra。 | source-verified |
| C3 | 配对标签格式的前瞻消融，ADM-4M 的增益为 +7.3 pp [5.3,9.4]，ADM-4B 为 0.0 [−1.9,2.0] | comparison | App.B.5, Table A9 | 同集、同标签格式、推理设置与输出预算，三次评测的 lookahead 相对预执行标签提升为 4M +7.3pp（95% 配对任务 bootstrap 5.3–9.4），4B 0.0pp（−1.9–2.0）。 | source-verified |
| C4 | 桌面 361 题同一底座单独运行 201 题成功，五候选+ADM 为 217 题成功 | comparison | §3.6, Fig.8, Apps.A.3/B.4, Table A8 | 在所有 361 项上，Qwen3.5-9B SFT 完成 201，五候选 ADM 选择完成 217。各环境单独训练对应 ADM，成功率为 55.7% 与 60.1%。 | source-verified |
| C5 | 4M 头和 4B decoder 同为 45.7%，actor+selector 估算分别 0.85 与 1.42 PFLOPs/任务 | comparison | §3.5, Fig.7, App.A.7 Compute and latency | 4M 头与 4B 解码器的三个 Web 基准均分各为 45.7%；含 actor 生成候选的模型推理 FLOPs 分别为每题 0.85 与 1.42 PFLOPs。部分系统成本与成功率采集窗口不同。 | source-verified |
| C6 | 离线策略训练实验 SFT、DPO、RPO 三项 Web 均分依次为 39.4%、42.1%、45.1% | comparison | §4.1, Table 2, App.C | 离线 actor 训练的三基准均分，单独评测的 SFT-4B 为 39.4%，DPO 42.1%，RPO 45.1%，对应 +2.7、+5.7 个百分点。 | source-verified |

## Strengths & Weaknesses

判断 ADM 的价值，应问“已经采了这五个动作，用它选会怎样”。本地浏览器实验有同候选数的多数投票作为直接对照，也保留了单候选基线以估计增加采样和选择之后的总收益。标签消融给出另一个重要区别：紧凑头确实从未来信息获益，而 4B decoder 的优势有多少来自前瞻监督，需要看具体训练协议。若 actor 根本没有提出可用动作，这种选择器也缺少候选集之外的纠错手段。

## Mind Map

```mermaid
mindmap
  root((Action Decision Models))
    优先动作如何标注
      教师读取真实短程分支
      学生只见动作前状态
    部署
      采样候选
      独立 decoder 或复用 actor 特征
    训练 actor
      离线偏好训练
      在线偏好信号
```

## Notes

与 [[Papers/2612-GroundedPolicyLearning]] 放在一起看，两篇使用的负例不同。GPL 在同一段历史中改写截图或描述，ADM 保留实际决策状态，借候选动作引发的后续状态来划分偏好。
