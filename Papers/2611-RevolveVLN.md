---
title: "RevolveVLN: Evolving Egocentric Memory towards Spatial Intelligence in Vision-Language Navigation"
authors: ["Yilin Jia", "Yangyi Zhong", "Hongze Yao", "Mai Liu", "Xiaohui Lv", "Shuai Tao", "Wulong Liu", "Rong Li", "Zeying Gong", "Tianshuai Hu", "Junfeng Fan", "Junwei Liang"]
institute: ["Institute of Automation, Chinese Academy of Sciences", "The Hong Kong University of Science and Technology (Guangzhou)", "Beta Infinity", "The Hong Kong University of Science and Technology"]
date_publish: "2026-11-26"
venue: "arXiv"
tags: ["VLN", "spatial-memory", "navigation"]
url: "https://arxiv.org/abs/2611.35950"
arxiv_id: "2611.35950"
doi: "10.48550/arXiv.2611.35950"
cite_key: jia2026revolvevln
code: "https://github.com/YilinJ10/RevolveVLN"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

RevolveVLN 用流式几何模型重新读取过去观察，并把过去的视角放回机器人当前坐标系。无额外导航训练数据时，两项 VLN-CE 的未见验证集成功率分别为 64.2% 和 65.3%。 [论文全文](https://arxiv.org/html/2611.35950v1)

## Problem & Motivation

Agent 转身后，早先看到的门相对机器人可能已经移到身后。保留按时间排序的旧图像，无法直接回答“这扇门现在在我的哪个方向”。

## Method

模型接收单目 RGB，以冻结的 R³ 估计几何。Refresh 用当前累积的几何状态更新历史表示，Reinforce 把跨帧对应信息传入视觉语言主干，Relate 将旧帧相对当前相机的位姿与点位置引入注意力。训练先用 R2R-CE 和 RxR-CE 专家演示，扩展数据是独立设置。

## Key Results

- 仅用 benchmark 演示，R2R-CE 和 RxR-CE val-unseen 成功率为 64.2%、65.3%；多加 110 万个训练样本后分别为 69.3%、70.0%（Table 1）。
- 在 R2R-CE 的无额外数据消融中，完整模型为 64.22%，去掉 Reinforce 为 42.79%，去掉 Refresh 为 62.81%，去掉 Relate 为 63.08%（Table 3）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 单目 RGB 驱动冻结的 R³，在历史帧更新、跨帧关联、当前位姿关系三个环节形成空间记忆 | causal-mechanism | §§3.2–3.3, 4.1, Fig. 2 | Refresh; Reinforce; Relate | source-verified |
| C2 | 只用 R2R-CE 与 RxR-CE 演示，两个 val-unseen SR 分别 64.2%、65.3%；额外 1.10M 样本后为 69.3%、70.0% | comparison | §4.1, Table 1, Ours rows | Extra data (M) | source-verified |
| C3 | R2R-CE 组件消融 SR 为完整 64.22%、关 Reinforce 42.79%、关 Refresh 62.81%、关 Relate 63.08% | comparison | §4.3, Table 3, App. B.1 | 64.22, 42.79, 62.81, 63.08 | source-verified |

## Strengths & Weaknesses

消融中最大的改变量来自撤去向主干注入跨帧几何信息的 Reinforce。只移除历史刷新或当前坐标对齐，成功率各下降约一个百分点。遇到几何估计漂移时三者各自还能贡献多少，表中的标准导航协议没有单独回答。

## Mind Map

```mermaid
mindmap
  root((RevolveVLN))
    问题
      旧帧对应位置随移动改变
    设计
      重读几何并对齐当前视角
    观察
      分别撤去三种模块
```

## Notes

与 [[Papers/2507-StreamVLN|StreamVLN]] 的流式序列建模可以比较历史帧如何更新；应在相同导航训练数据量下比较。
