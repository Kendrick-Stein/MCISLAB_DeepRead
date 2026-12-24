---
title: "When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models"
authors: [Xutao Wen, Qianyu Ye, Jingxi Lin, Kai Zhang, Weihao Zhao, Kunyang Lin, Ping Luo]
institute: [The University of Hong Kong, Tsinghua University]
date_publish: "2026-12-21"
venue: arXiv
tags: [VLA, manipulation, VLM]
url: "https://arxiv.org/abs/2612.35168v1"
arxiv_id: "2612.35168"
doi: "10.48550/arXiv.2612.35168"
cite_key: wen2026whena
code:
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-24"
---

## Summary
Visual Signal Deficit (VSD) 利用 VLA 内部 attention 更新衡量视觉信息与动作生成的相关性，以成功轨迹校准报警阈值，无需训练额外神经检测器。检测并非恢复；迭代训练是初步轨迹筛选试验。

## Problem & Motivation
动作预测可能看起来稳定但已脱离真实场景。LIBERO-10 中失败 rollout 的视觉更新向量较弱、与整体 attention 更新方向一致性较低；这是相关性观察，不是确定性因果诊断。

## Method
- 按来源 token 分解 attention 输出，综合 attention 权重、value 与投影；OpenVLA-OFT、π0/π0.5 和 GR00T 使用架构各自的 action-query 更新分解，计算点在 residual/FFN 前。
- Visual Projection 将视觉更新投影到整体更新方向，结合模长与一致性，按 query、denoising step 和层聚合每个 chunk。
- VSD 以同 policy–benchmark 成功参考的 median/MAD 标准化低于参考的 deficit，累积与近期窗口结合；独立成功 calibration 轨迹拟合随时间变化的报警界。
- 默认 s=2、w=3，首次可报警 chunk 5；指标平均 alpha .15/.20/.25，非一个操作点。需要白盒执行信息与成功参考，不是任意黑盒的无数据 verifier。

## Key Results
- Table 1 同一完整测试轨迹比较不同检测器。RoboTwin 仅 Hard adjust_bottle，每 policy 100 development/100 test；LIBERO-10 十题各30 development/30 test。RoboTwin π0 VSD bACC94.91/Recall100/TWA77.50 vs Mahalanobis84.26/100/73.72，FPR10.19 vs31.48；最强非神经 bACC comparator PCA-KMeans86.04。
- 非全指标占优：LIBERO π0 TWA60.08<72.57 Mahalanobis；OFT wACC76.44<80.33 PCA-KMeans；RoboTwin OFT bACC87.96<SAFE-MLP100、LogpZO97.22。部分非神经 baseline 拟合两类结果，而 VSD 成功校准，不能叫同数据的完全相同训练条件。
- VLA-Arena L0, Table 3 五次 task-disjoint 30/30 splits：π0/GR00T 的 VSD bACC89.78±3.84/84.02±4.08，所列最强非神经对照85.41±8.44/72.55±6.34。检测器任务迁移，不是 policy 训练未见任务的证明。
- 真机 Fig.4：AgileX 双臂仅 Open-Box 一项，π0.5 经300演示微调，50 dev/56 test 不同 session；VSD bACC90.50、wACC91.07、Recall88.89、TWA68.75；PCA-KMeans Recall94.44更高，bACC79.24。SR67.86%；采样/一致性类对照未运行。只评价同一完整测试轨迹。
- Fig.6(b)：在 RoboTwin 用预测成功的轨迹扩充训练集并更新 policy，checkpoint1/6/10/15 成功率20/22/24/32%；无匹配替代筛选对照、未检验旧任务保持，不是冻结参数的技能修订。

## Evidence Ledger
| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | action-query attention 投影，成功参考标准化与滑窗累计 | mechanism | §4.1–4.4, App B.5 | 依赖模型内部向量，不只是注意力权重 | source-verified |
| C2 | 独立成功校准，s2/w3首报警 chunk5，三个alpha平均 | protocol | §4.4/App B.5–6 | reference/calibration/test 分开 | source-verified |
| C3 | RoboTwin π0 bACC94.91 vs84.26，均Recall100，FPR10.19 vs31.48 | comparison | Table 1/§5.1/App C.1 | 只Hard adjust_bottle；PCA86.04 | source-verified |
| C4 | LIBERO π0 TWA60.08<72.57，OFT wACC76.44<80.33 | negative result | Table 1 | 不同维度有反例 | source-verified |
| C5 | 五次30/30 task-disjoint split，bACC89.78/84.02 | transfer | §5.3/Table 3 | 检测器划分，不是跨 policy 迁移 | source-verified |
| C6 | 单真机任务、300演示、50/56分开；90.50/91.07/88.89/68.75 | robot evidence | Fig.4/§5.1/App B.2/B.6 | 与 PCA recall94.44对照，非实际干预 | source-verified |
| C7 | checkpoint1/6/10/15 20/22/24/32，更新 policy | preliminary | §5.3/Fig.6(b) | 无等预算替代选择对照 | source-verified |
| C8 | TWA 由 specificity 与失败轨迹报警后剩余 query 比例构成 | metric | App B.4 Eq. S13/App C.1/D | 不相对标注真实失效时刻计时，不测恢复 | source-verified |

## Strengths & Weaknesses
诊断信号与动作生成相关，多个架构和 task-disjoint 校准测试较有辨识度；真实单任务数据也是有价值的证据。白盒 instrumentation 的计算成本、分布变化下校准、新任务、早期不可逆错误和主动报警实际恢复均未解决。弱视觉贡献未证明因果；不能从检测成绩推出机器人安全或闭环成功。真机较少任务/一个 checkpoint，且缺部分对照。

## Mind Map
```mermaid
mindmap
  root((VSD))
    Problem
      Visual signals fade
    Method
      Attention decomposition
      Projection and deficit
      Success calibration
    Results
      Simulation and physical test
      Failure detection
      Preliminary retraining
```

## Notes
[全文 v1](https://arxiv.org/html/2612.35168v1)。对 robot-use agent 来说，检测、触发重观察、修复和最终成功应分开测量。黑盒调用者目前未必能获取内部量；该论文不是固定参数跨轮记忆或主动修复的充分证据。报告经过独立原文核查，不是复现。
