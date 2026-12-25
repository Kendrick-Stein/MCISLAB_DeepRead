---
title: "CoT-Proxy: Cross-Format Transfer for Distilling Long-Horizon Policies"
authors: ["Dawid J. Kopiczko", "Tijmen Blankevoort", "Yuki M. Asano"]
institute: ["University of Technology Nuremberg", "NVIDIA"]
date_publish: 2026-11-24
venue: "arXiv"
tags: [LLM, imitation-learning]
url: "https://arxiv.org/abs/2611.33148"
arxiv_id: "2611.33148"
doi: ""
cite_key: kopiczko2026cot
code: ""
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: 2026-12-02
---

## Summary

一个已经会推理的学生模型，只用强教师在各步采取的动作做监督，也能在测试时开启自己的推理，更好地完成长程任务。CoT-proxy 在每个动作前加上教师当步的决策摘要，将它放在空的 `<think></think>` 之后。Qwen3-4B 从 GPT-5.6 Luna 的动作和 API 摘要学习后，AppWorld 任务成功率从 7.3% 升至 48.2%，SWE-bench Verified 解决率从 2.7% 升至 27.8%（闭源教师的 SWE 蒸馏只跑了一个训练种子）。

## Problem & Motivation

强教师能在几十轮工具交互中完成任务，但通过 API 往往只能看到它执行的动作，有时还能拿到推理摘要。要把能力迁移给小模型，究竟需要什么监督？本文研究的是已经做过 reasoning post-training 的学生。它在给定任务和交互历史时，要学会判断下一步做什么，同时保留原有的思考能力。

## Method

作者将同一条教师轨迹重新渲染为三种格式。模型始终看到任务及此前的动作和环境反馈。历史中的助手轮次也用各自的训练格式，避免完整 CoT 从前文泄漏给 action-only 学生。教师可见回复里动作周围的叙述统一去掉，只保留可执行的 Python 或 shell 代码。[图 1、§2–3](https://arxiv.org/html/2611.33148v1#S1.F1)

| 训练目标 | 预填且不计 loss | 学生接受监督的内容 |
|---|---|---|
| Full-CoT | `<think>` | 教师完整推理、结束标签、动作 |
| Action-only | `<think></think>` | 动作 |
| CoT-proxy | `<think></think>` | `<summary>当步摘要</summary>`，随后是动作 |

空块由训练程序填入，学生没有因立刻结束思考而获得奖励。开放教师 Qwen3.6-27B 离线总结自己的当步思考，最多两句。总结时看不到动作、后续观测或任务结果。闭源教师 GPT-5.6 Luna 则直接使用 API 返回的摘要。测试时，三组都只预填 `<think>`，学生自己完成推理和动作，并把自己的回复带入下一轮。这种从空推理块训练格式到自主思考推理格式的迁移，正是作者所说的 *cross-format transfer*。[§2](https://arxiv.org/html/2611.33148v1#S2)

学生通过 LoRA 离线微调。每次更新混合 17 条教师轨迹和 3 条 replay 样本。前者在目标 token 上做交叉熵，后者来自初始学生对域外数学或对话提示的回答，在这些上下文上最小化初始学生到当前学生的 KL 散度。正则项所需的参考分布来自学生自身，因此训练只需取得教师的文本输出。[公式 1、§3](https://arxiv.org/html/2611.33148v1#S2)

## Key Results

两个环境分别训练、分别评估。AppWorld 的指标是 test-normal 的 168 个任务中达到任务目标的比例（TGC），通过 Python 调用应用 API。SWE-bench Verified 的指标是 500 个软件问题中成功修复的比例。下表为 Qwen3-4B-Thinking-2507 在测试时开启思考的结果。[表 1](https://arxiv.org/html/2611.33148v1#S2.T1)、[表 2](https://arxiv.org/html/2611.33148v1#S3.T2)

| 教师 | 训练目标 | AppWorld TGC | SWE-bench Verified |
|---|---|---:|---:|
| — | 初始学生 | 7.3% | 2.7% |
| Qwen3.6-27B | Action-only | 17.9% | 5.5% |
| Qwen3.6-27B | Full-CoT | 29.2% | 3.9% |
| Qwen3.6-27B | CoT-proxy | 34.5% | 15.1% |
| GPT-5.6 Luna | Action-only | 35.1% | 18.0% |
| GPT-5.6 Luna | CoT-proxy | 48.2% | 27.8% |

- **摘要的位置和内容都影响结果。** 在 4B 的 AppWorld 对照里，保持摘要和动作不变，把摘要放进 `<think>` 内，开放教师组从 34.5% 降到 23.4%，闭源组从 48.2% 降到 33.9%。另一个对照保留标签和 loss mask，仅跨轮打乱摘要，开放教师组在 AppWorld 从 34.5% 降到 23.0%，在 SWE 上从 15.1% 降到 3.7%。[表 5](https://arxiv.org/html/2611.33148v1#S5.T5)、[表 14](https://arxiv.org/html/2611.33148v1#A4.T14)
- **执行时的思考有可测的价值。** 把同一组开放教师训练出的 32B CoT-proxy checkpoints 改为不思考，SWE 解决率从 21.7% 降到 5.1%。4B 的 AppWorld 轨迹也记录了一个例子。面对统计 Spotify 歌单中歌曲最多的三位艺人的请求，学生自行决定先用集合去除跨歌单的重复歌曲，然后执行代码。作者在这一组测试回复中没有观察到训练时的摘要标签。[表 13](https://arxiv.org/html/2611.33148v1#A4.T13)、[图 3](https://arxiv.org/html/2611.33148v1#A3.F3)
- **Replay 的样本来自哪里很重要。** 开放教师的 4B AppWorld CoT-proxy 使用域外 replay 得到 34.5%，换成初始学生自己的 AppWorld 数据仅 8.3%。另一项消融中，加入 15% 域外 replay 后，held-out KL 从 0.0274 降至 0.0022 nats/token，AIME 2025 从 71.4% 回到 73.3%，初始学生为 74.7%。作者的解释是，在目标域约束学生模仿旧策略，会妨碍它学习新动作。[表 3](https://arxiv.org/html/2611.33148v1#S3.T3)、[表 4](https://arxiv.org/html/2611.33148v1#S5.T4)
- **手头只有动作时，事后解释也有价值。** 让开放教师根据任务、最近一次观测和已执行的动作补写解释，4B 的 AppWorld 得分为 29.0%，介于纯动作的 17.9% 与真实推理摘要的 34.5% 之间。直接保留教师回复中的随手说明则可能有害。闭源教师的 4B action-only 组保留这些文字时只有 5.6%，提取纯动作后为 35.1%。[表 6](https://arxiv.org/html/2611.33148v1#S5.T6)、[表 7](https://arxiv.org/html/2611.33148v1#S5.T7)

## Evidence Ledger

独立核查对照 arXiv v1 的印刷页码。数字按 Claim 列中的次序排列。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | Action-only 与 proxy 都预填空 think 块并屏蔽其 loss，训练历史与目标格式一致，主评测只预填起始标签并保留学生自己的思考历史 | benchmark-setting | p. 3, Fig. 1, §2 | 训练前缀为空块，测试前缀为起始标签 | source-verified |
| C2 | 开放教师只从当步思考生成至多两句摘要，闭源教师的摘要来自 API | benchmark-setting | pp. 3, 15–16, §2, App. A | 单轮 thought → 摘要，API → 直接使用 | source-verified |
| C3 | 每次更新由 17 条教师轨迹做 CE，3 条域外 replay 做初始学生到新学生的 KL | benchmark-setting | pp. 3–5, Eq. 1, Table 10 (p. 16) | 17 + 3，KL(initial ∥ student) | source-verified |
| C4 | 两环境分别训练，AppWorld 与 SWE 评测各有 168 和 500 个任务 | benchmark-setting | pp. 4–5, §3, Table 1 | test-normal 168，Verified 500 | source-verified |
| C5 | 开放教师 4B 的初始、仅动作、完整 CoT、proxy 成绩 | number | p. 4, Table 1 | AppWorld 7.3/17.9/29.2/34.5，SWE 2.7/5.5/3.9/15.1 | source-verified |
| C6 | 闭源教师 4B 的初始、仅动作、proxy 成绩 | number | p. 5, Table 2 | AppWorld 7.3/35.1/48.2，SWE 2.7/18.0/27.8 | source-verified |
| C7 | 闭源 SWE 蒸馏使用筛选后的更大训练集，只跑一个种子 | benchmark-setting | pp. 4–5, §3, Table 2 | 4,000 次取 2,970 条成功轨迹，5 遍。开放组 250 条 | source-verified |
| C8 | 同一摘要在推理块内或块后的 4B AppWorld 对照 | comparison | p. 8, Table 5 | 开放 23.4/34.5，闭源 33.9/48.2 | source-verified |
| C9 | 开放教师 4B 保持摘要对齐与打乱的比较 | comparison | p. 20, Table 14 | AppWorld 34.5/23.0，SWE 15.1/3.7 | source-verified |
| C10 | 开放教师 32B proxy 的同组 SWE checkpoints 配对切换思考开关，取三种子均值 | comparison | pp. 19–20, App. D.1, Table 13 | 开 21.7，关 5.1 | source-verified |
| C11 | 开放教师四组中，proxy 相对完整 CoT 仅在 4B SWE 对照中显著 | comparison | p. 21, Table 16 | 4B SWE +11.2 pp，p=.002，4B AppWorld +5.4 pp，p=.56 | source-verified |
| C12 | 开放教师 4B AppWorld proxy 的域外与域内 replay 对照 | comparison | p. 7, Table 4 | 34.5/8.3 | source-verified |
| C13 | 4B 开放教师 proxy 的 AppWorld 测试回复未出现摘要标签，Spotify 示例以集合去重 | benchmark-setting | pp. 8–9, §6 和 p. 17, Fig. 3 | 无摘要标签，执行集合更新 | source-verified |
| C14 | 开放教师 4B AppWorld 的事后解释、仅动作与实际思考摘要对照 | comparison | p. 8, Table 6 | 29.0/17.9/34.5 | source-verified |
| C15 | 闭源教师 4B 的 action-only 保留动作周围叙述时分数下降 | comparison | p. 9, Table 7 | 纯动作 35.1，保留叙述 5.6 | source-verified |
| C16 | 开放教师 4B AppWorld proxy 随域外 replay 改变的漂移与 AIME 分数 | comparison | p. 6, Table 3 | KL 27.4/2.2 × 10⁻³，AIME 71.4/73.3，初始 74.7 | source-verified |

## Strengths & Weaknesses

固定学生、轨迹与测试环境，再改变监督文本的放置方式，能把“教师提供什么信息”与“学生部署时用什么格式”分开考察。打乱摘要还能进一步检验学生是否受益于这段话与当步决策的对应关系。材料支持“无需完整教师 CoT 也能教会部分策略”。至于 proxy 相对完整 CoT 的优势，在开放教师的四个学生规模与环境组合中，只有 4B 的 SWE 达到 Holm 校正后的显著性（+11.2 个百分点，p=0.002）。4B AppWorld 的点估计高 5.4 个百分点，p=0.56。[表 16](https://arxiv.org/html/2611.33148v1#A4.T16)

闭源教师的 SWE 实验从 4,000 次采样中保留 2,970 条成功轨迹，训练 5 遍，只跑一个训练种子。开放教师使用 250 条轨迹。比较两种教师的 SWE 分数时，教师能力、训练数据量和成功筛选的作用无法分开估计。两个学生都已具备推理能力，动作空间又都是代码。把结果推广到尚未学会推理的学生，或需要从截图定位元素的 GUI agent，仍需实验。[§3、表 2](https://arxiv.org/html/2611.33148v1#S3.T2)

## Mind Map

```mermaid
mindmap
  root((CoT-Proxy))
    问题
      仅凭可见的动作和摘要能转移多少策略
    训练
      空 think 块后预测动作
      在动作前增加当步摘要
      域外 replay 约束学生漂移
    测试
      学生自行思考和行动
      AppWorld 与 SWE 分别评估
    边界
      摘要与动作配对影响增益
      更换教师也可能改变训练数据
```

## Notes

[[Papers/2608-AgentMemoryDistill|Agent Memory Distillation]] 也在 AppWorld 上转移教师的多步经验，但把经验放在推理时可检索的外部记忆中。CoT-proxy 把每步决策的摘要用作训练目标。对 GUI agent 可以检验同一个机制。在截图、动作和训练预算相同的情况下，把“当前界面中哪条证据决定下一步”的说明与动作正确配对，再与打乱说明的对照组比较，观察界面变化后哪组更能选对动作。这是从本文引出的待测假设。
