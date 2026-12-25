---
title: "PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent"
authors: ["Ruiyang Si", "Guodong Lv", "Jiayu Huang", "Haoqing Wang", "Xiaoyi Zhang", "Kewei Zhang", "Feixiang Ruan", "Yintianrun Zhang", "Yufan Deng", "Yichen Liu", "Xu Huang", "Ye Huang", "Yihao Zhang", "Hao Chen", "Shukai Gong", "Duomin Wang", "Haiwen Feng", "Xiuyu Li", "Zhen Dong", "Daquan Zhou"]
institute: ["DAGroup, Peking University", "NVIDIA", "Magenta Labs, Impossible Inc."]
date_publish: "2026-12-10"
venue: "arXiv"
tags: [manipulation, imitation-learning, embodied-reasoning]
url: "https://arxiv.org/abs/2612.17172"
arxiv_id: "2612.17172"
doi: ""
cite_key: si2026pyrua
code: "https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Coder"
rating: 4
content_scope: "full-text"
verification_status: source-checked
date_added: "2026-12-11"
---

## Summary

PyRUA-Coder 用短 Python 程序控制机器人，把代码本身没有表达的物体角色、空间关系或验证意图写进行级注释。固定教师轨迹、底座和训练配方后，这些注释使 SFT 策略在未见的 RoboTwin 2.0 与 RoboLab-120 上分别提高 6.6 和 12.1 个百分点。作者另在未见的双臂 Franka 上报告了两个任务各十次的连续测量。〔C1、C3、C5〕

## Problem & Motivation

逐个生成末端位姿时，模型可能在每次行动前重新解释场景。一个可执行的代码块能在一次调用里表达多步动作、条件和循环，先前的测量结果也可以留在会话里。剩下的问题是，去掉长推理后，策略还能否记住为什么要做这些动作，以及上次动作已经尝试过什么。[§3.1](https://arxiv.org/html/2612.17172v1#S3.SS1)

## Method

作者用教师控制轨迹蒸馏带 Residual Contextual Reasoning（RCR）注释的代码，再在 LIBERO 与 RoboDojo 训练 27B 策略的在线 RL。每轮生成的代码在同一个 Python 会话里执行，所以后续代码可以读取旧变量。模型在切换机械臂时通过 embodiment card 获得该机器人的接口描述。[§§2–3](https://arxiv.org/html/2612.17172v1#S3)

归因最直接的实验来自两个 SFT 版本。两者都学习同一批代码语句，输入来自同样的教师轨迹，唯一区别是一个版本在训练前删除行级注释。与逐位姿控制的 PEAR 比较时则连同观测和动作协议一起切换。〔C2、C3〕

## Key Results

| 测量单位 | 结果与对应设置 |
|:--|:--|
| 仿真任务成功率 | 固定 2,048 条教师轨迹，代码单独训练 → 加 RCR，未见 RoboTwin 2.0 为 42.0% → 48.6%，RoboLab-120 为 40.4% → 52.5%；后者反复执行相同代码块的 episode 从 35.8% 降至 3.3%。〔C3〕 |
| 每 episode 的输出 token（含推理） | 与等规模 PEAR 及其默认 xhigh 协议相比，五个仿真 benchmark 上 PEAR 用量约为 PyRUA-Coder 的 18–45 倍，RoboTwin 2.0 为 44.9 倍。当其余训练条件固定、只给代码加注释时，每回合输出 token 反而增加 13%–66%（表 4）。〔C2、C3〕 |
| 每推理轮次的延迟 | 本地 LIBERO 的单轮耗时 0.91 秒，48 GB RTX 4090 与视觉栈共用。PEAR 的 12.9 秒来自 RTX 5090；硬件与部署方案均不同。〔C4〕 |
| 真机整任务时长及成功次数 | 未见双臂 Franka 上展示七类任务，其中目标图堆叠、杂物寻物各做连续 10 次，终态视频判定 7/10、8/10 成功。只对成功试次求平均，整任务耗时分别为 99.6 秒、108.8 秒。〔C5〕 |

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | PyRUA-Coder 1.0 是 27B 策略，经仿真教师轨迹的 SFT 和在线 RL，训练环境仅 LIBERO、RoboDojo；每个模型调用输出带行级任务注释的 Python cell，持久 Python 会话可跨控制轮次复用变量。 | benchmark-setting | §§2.2,3,4.3, Table 6 | 27B 策略以两个仿真环境 LIBERO 和 RoboDojo 上收集的教师轨迹进行 SFT，再做在线 RL。每次模型调用生成带行级任务相关注释的 Python cell，持久会话保留变量及函数供后续调用。 | source-verified |
| C2 | 五个仿真评测与等规模 PEAR 的整套协议比，每 episode 输出 token（含推理）节省约18–45倍，RoboTwin 2.0 为44.9倍；PEAR 默认 xhigh，按自己的观测/动作协议执行，不能单独归因为注释。 | comparison | §4.1, Fig.5, Table 4, §6 Related Work | 五个仿真基准上将两套完整协议比较，PEAR 同为 27B，使用其默认 xhigh 及自身观测/动作协议；计入 reasoning 的每回合输出 token 为本方法的约 18–45 倍，RoboTwin 2.0 为 44.9 倍。表 4 的受控注释消融中，加入注释后 token 增加 13%–66%。 | source-verified |
| C3 | 同一底座、配方、2,048条教师轨迹的 SFT，不带→带行级注释时，未见 RoboTwin 2.0 成功率42.0→48.6%、RoboLab-120 40.4→52.5%；RoboLab-120 的陷入相同 cell 重复循环的 episode 比例为 35.8%→3.3%。 | comparison | §4.2, Fig.6, Table 4 | 两个 SFT 检查点用相同的 2,048 条教师轨迹及配方。加注释后成功率在未见 RoboTwin 2.0 从 42.0% 升至 48.6%，未见 RoboLab-120 由 40.4% 到 52.5%；后者陷入相同 cell 重复循环的回合从 35.8% 降到 3.3%。 | source-verified |
| C4 | 本地 LIBERO 每个模型推理 turn 为0.91秒，单张48GB RTX 4090 与视觉栈共享。对照 PEAR 报 12.9 秒/turn，用 RTX 5090；两数的硬件不匹配。 | number | §5.1, Fig.8 | LIBERO 上报告的单次模型推理延迟为 0.91 秒，48 GB RTX 4090 与视觉栈共用。Figure 8 的 PEAR 对照取自其报告，RTX 5090 为 12.9 秒/turn。 | source-verified |
| C5 | 未见双臂 Franka 真机展示七类任务；其中堆叠与杂物寻物各做连续10次，终态视频判成功7/10、8/10，只在成功试次上平均整任务实时时长 99.6s、108.8s；场景由人手动重置，操作者终止和报错都计失败。 | comparison | §§5.2–5.3, Tables 6–7 | 七类真机展示中，两项另作每项连续十次、每次开跑前由人重置场景的评测。目标图堆叠成功 7/10，杂物寻物成功 8/10，成功试次整任务平均用时分别 99.6、108.8 秒。按终态视频判分，人工终止和报错计失败。 | source-verified |

## Strengths & Weaknesses

在相同程序中只删注释，使“代码携带的剩余上下文是否有用”有了具体检验。在 RoboLab-120，成功率提高的同时，卡在重复代码的 episode 大幅减少；仍需干预注释内容，才能知道哪个视觉证据或动作意图起了作用。token 的大幅节省属于整套系统比较；同样本 SFT 才能单独讨论注释。[§4.2、表 4](https://arxiv.org/html/2612.17172v1#S4.SS2)

真机重复试验在手工复位后独立执行，以视频中的最终状态评分，操作者中止或程序出错均计失败。这支持估计两种具体任务在该工作站上的可靠性。七类展示里其余任务没有同等重复样本；一次模型推理的延迟也只覆盖控制回合的一部分。[§5.3、表 7](https://arxiv.org/html/2612.17172v1#S5.SS3)

## Mind Map

```mermaid
mindmap
  root((PyRUA-Coder))
    方法
      带语义注释的程序动作
      跨轮保留 Python 状态
    训练
      仿真教师轨迹
      在线任务反馈
    评测
      去注释消融与未见环境
      单轮延迟和整回合 token
      真机连续试验
```

## Notes

[[Papers/2611-PyRUADex]] 让 coding agent 在部署前为每个任务迭代出可冻结的程序。PyRUA-Coder 在执行中按观测继续生成代码。前者的成本需要计入事先为每项任务搜索程序的开销，后者则需计入整个执行过程中的模型调用。
