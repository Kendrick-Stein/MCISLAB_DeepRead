---
title: "Native-RUA: Learning to Use Robots Beyond Action Policies"
authors: ["Zidong Wang", "Bolun Wang", "Zile Wang", "Runjia Qian", "Guanjie Chen", "Fan Xie", "Xiaoyang Tang", "Yaokun Li", "Yuhan Zhou", "Xingyu Lai", "Zeyu Lu", "Xiangyuan Xue", "Fan Wu", "Yunyi Li", "Zexiang Liu", "Fei Kang", "Mengyin An", "Yaohui Wang", "Wanli Ouyang", "Yang Liu", "Yangguang Li"]
institute: ["Riemann Dynamics", "CUHK", "SJTU", "THU", "NTU"]
date_publish: "2026-12-17"
venue: "arXiv"
tags: [manipulation, embodied-reasoning, agentic-RL]
url: "https://arxiv.org/abs/2612.28879"
arxiv_id: "2612.28879"
doi:
cite_key: wang2026native
code: "https://github.com/WZDTHU/NativeRUA"
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-23"
---

## Summary

Native-RUA 用经过 post-training 的 VLM 生成带空间参照与执行停止条件的代码，使操作、定位和错误反馈进入同一个交互闭环。不同于冻结模型、跨任务积累外部技能的方案，它的递归训练会更新权重。

## Problem & Motivation

固定 action chunk 对目标移动和中途操作失败难以重新规划；逐步 action token 则可能耗费大量上下文。要同时保留精细控制和高层判断，需要明确几何坐标的来源、动作实际结果和旧观察的失效时机。

## Method

- Factorized grounding：模型从标定 RGB 多视角提取语义二维点，由几何计算三维锚；已知平面是单视角替代。
- Object-relative code：Python 子目标以测得的物体锚点及偏移表示，运动异常或结束触发反馈。episode 内 sandbox 保留精确变量；版本化观察档案结合 context projection 管理旧图像、状态与锚点。
- 三阶段训练为 CPT、SFT（包括恢复轨迹条件和数值 token loss）、guarded online GRPO 与 consolidation SFT 交替。它既依赖模型学习也依赖运行时接口，并非仅凭原始 RGB 直接输出所有电机命令。

## Key Results

| Setting | 作者报告 |
|:--|:--|
| RoboDojo Table 2 | 51.3% 五维 aggregate、52.9% 去 Open 四维；完整 6300 episodes。Astra uni-robot-agent 的 46.7/43.2 来自 252 episodes 的零样本引用，非同样本；Native Memory/Open 为 56.6/44.8，低于该 Astra 子集 80.6/60.4。 |
| RoboTwin Table 3 | clean-only 训练，Clean 70.8%、Randomized 55.6%、均值 63.2%。实际有效 9751/10000；249 个场景初始化失败排除。RGB-D PyRUA-Lean 68.8、ORA 69.2（仅 random）更高。 |
| LIBERO Table 4 | 95.8%、PRO 74.2%、Plus 83.3%，三基准等权均值 84.4%。标准 2000 回合包含训练/验证初始状态；严格未见 400 回合 95.3%。PRO 7900 四轴等权、Plus 10030 官方加权；对照协议不全相同。 |
| Figure 7 | 无 context projection 时 Long 93→70%，最大 prompt 20.0k→32.8k，原文统计 overflow 1.1%；清除变量时 Long 32%。 |
| Figure 10 | 同一 64×A800 996 回合消融，75.2→83.9%；另一个多轮序列从 74.6→84.4%，不混为同一控制实验。 |

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| N1 | RGB 2D→3D 几何、object-relative code、guarded feedback | mechanism | §3.1–3.2, Eq.1–2, App C.2 | 多视角三角化与子目标执行回执 | source-verified |
| N2 | episode 内变量与版本化状态、32k context projection | mechanism | §3.2, App C.1/C.3 | 动态证据需刷新，静态参照可继续使用 | source-verified |
| N3 | RoboDojo 51.3/52.9；Astra 为 252 次异协议参考 | comparison | Table 2, App B.1 Table 9 | Native 3 seeds × 42 × 50；非匹配基准 | source-verified |
| N4 | RoboTwin 70.8/55.6/63.2；9751 有效 | comparison | Table 3, App A.2 | RGB-D 夹具系统 random 分数更高 | source-verified |
| N5 | LIBERO 三基准 95.8/74.2/83.3，84.4；未见 inits 95.3 | comparison | Table 4, App A.2 | 严格区分标准协议与真正未见初始状态 | source-verified |
| N6 | 移除投影 Long 93→70；清变量 32 | ablation | §4.4, Fig.7, App B.2 Table 11 | 未独立分离长度、旧证据与不同上下文内容的作用 | source-verified |
| N7 | Guarded RL 与 consolidation 同配置 75.2→83.9；真机仅定性展示 | comparison | §4.3–4.4 Fig.10, §6, App A.5 | 不合并两种硬件/评测协议；没有真机总体 SR | source-verified |
| N8 | 未报告冻结模型跨 episode 技能保持试验 | evidence-boundary | §3.1–3.4, App C.3, §4 | 闭环状态记忆与训练学习均不同于该试验 | source-verified |

## Strengths & Weaknesses

最有价值的不是总分，而是执行后重观测和旧状态投影的消融：长程任务对二者更敏感。但 projection 实验同时改变 token 数与输入内容，不能单独证明旧证据干扰的因果机制。三个 benchmark 的协议不同；硬件由标定相机和有限定性演示验证，动态、柔性物体及真机大规模 RL 尚未验证。

## Mind Map

```mermaid
mindmap
  root((Native RUA))
    Problem
      Long horizon and state change
    Method
      Geometric anchors
      Guarded code and receipts
      Versioned episode memory
    Results
      RoboDojo and RoboTwin
      LIBERO and ablations
```

## Notes

与 [[Papers/2612-ContinualRUA]] 的跨会话环境记忆不同，Native-RUA 主要是 episode 内运行时与参数训练。比较冻结模型外部技能修订时，应分开两种更新方式。[全文 v1](https://arxiv.org/html/2612.28879v1)。作者提供代码及权重链接，未独立执行。
