---
title: "What Transfers to Action: Linking VLM Capabilities to VLA Performance"
authors: ["Pengyu Yan", "Yichen Zhu", "Kaixuan Wang", "Zecong Tang", "Shaojia Xing", "Yechi Liu", "Haoran Li", "Lingyi Meng", "Songkai Cheng", "Tianjian Gao", "Bolin Zhang", "Ping Luo", "Yu Zhang"]
institute: ["Zhejiang University", "The University of Hong Kong", "Huazhong University of Science and Technology", "Institute of Automation, Chinese Academy of Sciences"]
date_publish: 2026-12-03
venue: "arXiv"
tags: [VLM, VLA, manipulation]
url: "https://arxiv.org/abs/2612.05699"
arxiv_id: "2612.05699"
doi: ""
cite_key: yan2026what
code: ""
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: 2026-12-10
---

## Summary

机器人问答得分能否帮助选择操作策略的底座？在五个预训练 VLM 上，输入类型匹配的问答准确率与相应 VLA 的 RoboTwin 闭环成功率呈正相关，但仅有五个独立的底座可供排序。把配对场景中的内部特征互换，可以让预测动作向另一场景的动作偏移；这种干预测的是动作生成过程。[原文表 3–4](https://arxiv.org/pdf/2612.05699v1)

## Problem & Motivation

视觉问答模型能从图片里指出目标物，不一定能在拿错物体前修正动作。即使某款 VLM 的视觉问答和其下游策略都得分较高，共同变化的参数规模或动作头配置也可能解释这一关系。作者分别研究跨底座的分数相关性，以及单个策略使用内部视觉语言表示生成动作的方式。

## Method

VLM-VLA-Bench 把机器人轨迹整理为空间、语义、规划、进度与失败判断等问答。作者用它评估 12 个 VLM，然后从中选出五个底座，每个都训练两种 PI-v3 策略。MV 策略观察当前多视角图像，MVS 同时读取多视角历史帧。十个主策略采用相同训练种子，在 RoboTwin 仿真的 50 项任务上各运行每项 100 个回合，先计算每项成功率再平均。[原文 §4.1，表 2、8、13–14](https://arxiv.org/pdf/2612.05699v1)

干预实验固定指令、互换两个物体的位置，或固定画面、互换指令中的操作对象与参考物。作者在策略内部只替换一层 projector 的输出，再计算预测动作在两个场景原始动作之差的方向上移动了多远。另一个实验用 ridge regression 预测哪些 VLA 通道对动作敏感，输入是预训练 VLM 中对对应问答敏感的通道位置。[原文 §3.2.2](https://arxiv.org/pdf/2612.05699v1)

## Key Results

| 输入匹配条件 | 五底座 Pearson r | Spearman ρ | ρ 的双侧精确 p 值 |
|:--|--:|--:|--:|
| MV 问答 × MV 闭环成功率 | 0.845 | 0.800 | 0.133 |
| MVS 问答 × MVS 闭环成功率 | 0.694 | 0.900 | 0.083 |

扩大动作头会改变底座排名。Qwen3.5-4B 的多视角闭环成功率从默认配置的 79.40% 升至 82.32%，超过默认动作头的 Qwen3.5-2B（81.14%）。要用问答排名来选择底座，得先限定下游动作头与视觉输入。[原文 §4.3、表 3、附录 6.3](https://arxiv.org/pdf/2612.05699v1)

两种干预各选取 16 对样本，要求原 VLM 在两种条件下均答对、VLA 在两种条件下都已偏向目标。替换第 28 层 projector 后，两组的每一对都出现双向偏移，分别平均恢复 donor 方向动作差异的 23.69% 和 23.83%。这是对成功配对样本的条件性观测。[原文 §4.1、4.4、表 4](https://arxiv.org/pdf/2612.05699v1)

预测通道位置时，每种干预用 120 对拟合、8 对检验。物体位置交换下，预测集与实测集的重叠率为 21.16%，用层分布匹配的随机 VLM 通道作输入时为 18.04%。互换指令角色时，两者分别为 15.05% 和 14.92%，这个条件下定位到的 VLM 通道相对随机对照仅多出 0.13 个百分点。[原文 §4.4、图 5](https://arxiv.org/pdf/2612.05699v1)

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 12 个 VLM 评十项 VQA，五个底座各训两个 PI-v3 策略，主训练 seed 为 42，RoboTwin 50 项各 100 回合 | benchmark-setting | §4.1、表 2、8、13–14 | 两种策略分别读取当前多视角和多视角时序 | source-verified |
| C2 | 输入匹配时 MV、MVS 的 Pearson r 分别为 0.845、0.694，Spearman ρ 为 0.800、0.900，对应双侧精确 p 为 0.133、0.083 | comparison | §4.3、表 3 | 相关单位是五个底座 | source-verified |
| C3 | MV 配置加宽动作头后 Qwen3.5-4B 从 79.40% 升至 82.32%，默认 2B 为 81.14% | comparison | §4.3、附录 6.3 | 动作头宽度可改变底座排序 | source-verified |
| C4 | 仅选 VLM 均答对且 VLA 均偏向目标的样本；两种设置各 16 对在第 28 层均双向偏移，平均 q 为 0.2369 和 0.2383 | benchmark-setting | §4.1、4.4、表 4 | 沿 donor 方向恢复的动作差异比例 | source-verified |
| C5 | 每种设置 120 对拟合、8 对留出；两实验的预测通道重叠率比逐层匹配的随机组分别为 21.16 对 18.04%、15.05 对 14.92% | comparison | §3.2.2、4.4、图 5 | 两种干预相对随机基线的改善幅度不同 | source-verified |
## Strengths & Weaknesses

五个底座里有三个来自同一代 Qwen3.5，且主策略采用单一训练种子，表 3 的关系宜在这些条件下解读。内部干预比跨模型相关多回答了一步：在已选中的成功样本上，改动哪一层能改变动作方向。但对一次干预后的预测动作测投影，仍无法推知执行后会不会抓对物体。若要回答该问题，可对相同场景分别执行原动作和干预动作，再比较整个回合的结果。

## Mind Map

```mermaid
mindmap
  root((What Transfers to Action))
    跨底座
      操作相关 VQA
      输入匹配的 RoboTwin 成功率
      动作头宽度影响排序
    模型内
      交换物体位置或指令角色
      替换一层 projector 输出
      与随机通道对照
```

## Notes

视觉位置互换与指令角色互换引起相近的动作方向偏移，两者的通道定位结果却相差很大。整层携带可用信息和某一组预训练通道能被跨模型定位，是两个可以分别检验的问题。
