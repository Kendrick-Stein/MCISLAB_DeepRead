---
title: "Aegis-VLA: Reliability-Gated Action Refinement via a Trajectory World Model for Dynamic Object Manipulation"
authors: ["Lennox Wei", "Jiaqi Yao", "Shixin Sun", "Yuanzheng Zhang", "Jianhua Han", "Meng Tian", "Shaohui Liu", "Wangmeng Zuo"]
institute: ["Harbin Institute of Technology", "University of Southern California", "Yinwang Intelligent Technology Co., Ltd.", "National University of Singapore"]
date_publish: "2026-11-25"
venue: "arXiv"
tags: [VLA, manipulation, world-model]
url: "https://arxiv.org/abs/2611.33993"
arxiv_id: "2611.33993"
doi: ""
cite_key: wei2026aegis
code:
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

抓取运动物体时，预测到目标将移位，机械臂仍可能已经选对了动作。Aegis-VLA 为冻结的 DynamicVLA 提议局部修正，再学习哪些修正值得执行；作者在 DOM 仿真中测到的增益集中于动态适应等能力，长程任务排序的得分持平。

## Problem & Motivation

动态抓取中，策略推理和机械臂执行均有延迟。直接依据未来位置修正动作有两重风险：预测可能偏离实际轨迹，原动作也可能已经考虑了目标运动。要区分二者，需要比较原动作和候选动作，单看世界模型的预测误差无法回答该在哪一步干预。

## Method

Trajectory World Model 把运动学外推和学习得到的残差结合起来，预测物体轨迹及位置不确定性。另有两条末端轨迹预测，分别只看观测历史、以及同时给定基础动作。修正器根据两者的差异提出有界臂部动作残差。Reliability Gate 在离线训练时用示范判断候选动作是否比原动作更接近示范，并结合物体预测质量筛选监督信号。执行时，门控结合预测不确定性和预计接近目标的程度调节修正幅度；被拒绝的修正保留基础动作。作者冻结动作生成 backbone，训练预测、修正和门控模块的约 2.45M 个参数。

## Key Results

- 在 Isaac Sim 的 Franka Panda 上，作者按 DOM 的 9 个维度、每个维度 10 种配置、每种 20 次测试。全套 1,800 次试验中，复测的 DynamicVLA 成功率为 45.44%，Aegis-VLA 为 56.72%，相差 11.28 个百分点。Dynamic Adaptation 从 32.50% 升至 59.50%，Long-horizon Sequencing 均为 34.50%。（Table I）
- 两种消融回答不同的问题。独立训练的无门控预测修正器达到 50.56%（Table II）。保留完整模型的权重，保留 history-validity 检查，在历史观测有效时按固定幅度施加修正，成功率降至 17.78%；只绕过学习得到的准入判定时为 51.33%（Table III）。17.78% 衡量改变联合训练后执行规则的代价，估计单独训练无门控模型的效果应看 50.56%。
- 所有设置各完整运行一次。局部修正对长程排序的作用、各消融差异在重跑中的波动、以及在真机上执行时门控能否可靠筛选，仍缺直接证据。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | DOM 仿真含 9 × 10 × 20 次评估，各设置完整运行一次 | benchmark-setting | §IV-A(a,c), Table I | Isaac Sim；1,800；单次完整运行 | source-verified |
| C2 | 从末端预测差异提议修正，依示范相对改善学准入，并以不确定性和接近程度调节，拒绝时保留原动作 | causal-mechanism | §III-B–D, Fig. 3, Eq. 7 | 有界残差乘准入系数后加回基础动作 | source-verified |
| C3 | 冻结 backbone，新增可训练参数约 2.45M | number | §IV-A(b) | 2.45M | source-verified |
| C4 | 仿真成功率由复测基线的 45.44% 到 56.72% | comparison | Table I, Average | 45.44 / 56.72 | source-verified |
| C5 | 动态适应改善，长程排序得分持平 | comparison | Table I, DA / LS | DA 32.50 / 59.50；LS 34.50 / 34.50 | source-verified |
| C6 | 独立训练的无门控预测修正器取 50.56%，完整模型取 56.72% | comparison | Table II | 50.56 / 56.72 | source-verified |
| C7 | 同一 checkpoint 保留历史有效性检查，改为固定幅度或仅绕过准入，各得 17.78%、51.33% | comparison | Table III, §IV-C(c) | 17.78 / 51.33 | source-verified |
| C8 | 示范相对误差是局部代理指标，真机仍待评估 | benchmark-setting | §III-D(a), §V | 局部动作误差与最终成功可能分离 | source-verified |

## Strengths & Weaknesses

表 II 与表 III 把“重新训练时可否省门控”和“部署时可否关门控”分开，这对解释残差策略的消融尤为重要。示范动作仅给出一种可行的接触时序；另一条轨迹也可能抓住物体，因此准入标签和任务成功之间仍有距离。若要知道门控判得准不准，可以从同一仿真状态分别执行原动作和获准修正，比较后续成功率。

## Mind Map

```mermaid
mindmap
  root((Aegis-VLA))
    问题
      运动目标与执行延迟
      原动作可能已经适当
    方法
      轨迹世界模型
      候选残差
      准入与强度调节
    证据
      DOM 动态适应改善
      长程排序持平
      区分重训练和推理消融
```

## Notes

[[Papers/2602-WorldVLALoop]] 用世界模型产生策略学习信号；Aegis-VLA 将预测用于执行时筛选局部动作，二者对世界模型的评估问题不同。原文的准入衡量候选动作的可靠性，研究范围限于动态物体操作。[原文及表 I–III](https://arxiv.org/html/2611.33993v1)
