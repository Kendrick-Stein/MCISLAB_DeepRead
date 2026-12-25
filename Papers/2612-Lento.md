---
title: "Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces"
authors: ["Yixian Zhang", "Yi Nie", "Zuojun Li", "Huanming Zhang", "Jing Wei", "Zhipeng Hu", "Wenbo Li", "Jiakai Zhou", "Ke Cheng", "Xu Fu", "Zhijun Chen", "Chunyang Zhu", "Xin Xu", "Jiaji Rao", "Xi Luo", "Lei Ke", "Wenhao Tang", "Qiuyi Gu", "Xu Chen", "Rui Ao", "Kangyu Li", "Minhang Huang", "Chao Chen", "Yuzhuo Miao", "Jialin Zhang", "Baodong Wu", "Quanlu Zhang", "Boxun Li", "Wenbo Ding", "Yu Wang", "Feng Gao", "Chao Yu"]
institute: ["Tsinghua University", "Striding AI", "Infinigence"]
date_publish: "2026-12-11"
venue: "arXiv"
tags: [manipulation, embodied-reasoning, task-planning, VLM]
url: "https://arxiv.org/abs/2612.18627v2"
arxiv_id: "2612.18627"
doi: ""
cite_key: zhang2026lento
code: "https://github.com/RLinf/RPent"
rating: 4
content_scope: "full-text"
verification_status: source-checked
date_added: "2026-12-18"
---

## Summary

Lento 让策略每轮写一小段会检查执行回执的 Python，机械臂运动时，另一个共享权重的 Observer 比较新旧画面，发现异常可以提前叫停。[C1, C4] 作者报告，在 Franka 人为干扰实验中，开启监测和中途停机后，平均回合时长从 88.3 秒缩短到 78.9 秒，两组各成功 8/10 次。[C7]

## Problem & Motivation

机械臂正把玉米送向红盘时，如果人挪走了盘子，控制器仍可能准确到达原定位置。等动作结束才检查，机械臂就得多走一段路。这里有两个不同的问题。策略需要读懂上一步执行结果，运行时还需要在这一步尚未结束时发现目标已经变了。[C1, C4, C7]

## Method

### 策略每轮看到什么，写出什么

策略读入任务、接口说明、历史 Python cell 及其结构化回执，再看当前末端位姿、夹爪状态、语义图和最新多视角 RGB。RUAInfer 缓存历史代码和回执，每轮替换图像与当前状态。每轮只提交一个 cell，里面可以顺序调用多个原语，并按返回值分支。普通执行失败会写入回执，打印输出只供审计。[C1]

**以抓取为例**，下表按论文的接口和代码示例改写，展示同一轮内的决策与跨轮重规划怎样衔接。

| 时刻 | 可见证据 | 谁做什么 |
|:--|:--|:--|
| 选定目标 | 当前相机图像和任务描述 | 策略用 `move_pose` 给出目标部位、视角和偏移。冻结的 MolmoPoint 找到像素，运行时结合标定与深度换算世界坐标 |
| 尝试合爪 | `move_delta` 返回的运动状态 | 同一 cell 内，若移动完成则调用 `set_gripper` 合爪，否则向上回撤 |
| 搬运途中 | 盘子相对运动前画面移位，控制器尚未报错 | Observer 确认异常后触发停机，策略下一轮根据中断回执和新图像重新定位 |

`ground` 可以只定位而不移动，`finish` 用于结束任务。上述五个原语构成文中的 Min ARI，双臂和移动平台另有扩展。作者推测，把多种等价动作写法统一起来，能让有限的示范更容易学。这个假设的适用范围取决于任务和模型。[C1, C4]

### 如何把执行反馈变成训练信号

- **生成与筛选。** GPT-6 Astra、Claude Opus 5.5 等在 LIBERO-130、RoboTwin、RoboCasa 和 RoboPainter 中多轮交互。作者审核执行记录，去掉显式 CoT，把动作规范化为 Python cell。离散操作按模拟器任务成功条件筛选，绘画用连续的画布 Mean IoU 评价。最终成功的操作轨迹里仍保留中途失误和后续修正。[C2]
- **训练单位。** 整个语料含 6,584 个 episode，其中 6,253 个用于训练，提供 102,865 个目标 cell，另留 331 个 episode 验证。这里的仿真 SFT 不使用真机示范或 RL。[C2]
- **损失。** 以每轮可见信息 $h_t$ 为条件，对当前 cell $a_t$ 的 token 计算负对数似然，先在 cell 内取平均，再对样本取平均。系统提示、历史代码和回执、图像、当前状态只提供条件，不计入损失。冻结 Qwen3.8-27B 的视觉编码器，只更新语言模型注意力投影的 LoRA。模型通过模仿相应的分支或下一轮代码学习纠错，回执本身无须预测。[C3]

### 何时可以打断执行

Observer 与策略共用 VLM 权重，单次检查只用静态提示、运动前参考图、实时图、夹爪指令与指间距，不重读整段轨迹。运行时会先跳过静态帧和部分无需干预的动作。对于回执尚未暴露的视觉异常，运动中连续两次确认后，系统同时停止控制器和执行 Python 的进程，防止后续语句继续运行。若场景在策略生成时改变，也可撤销过时的生成请求。下一轮行动交回策略决定。[C4]

## Key Results

| 实验 | 关闭 Observer | 开启 Observer 和中途停机 | 解读 |
|:--|:--|:--|:--|
| LIBERO-Dynamic 总成功率 | 44.2 ± 2.9% | 49.2 ± 5.8% | 40 项任务，目标以 0.03 m/s 漂移，推理期间物理仿真继续。Long 子集两组均为 33.3% [C6] |
| Franka 人为干扰成功数 | 8/10 | 8/10 | 操作者在抓取或搬运时挪动物品，或把放好的玉米移出盘子 [C7] |
| 同一干扰实验的稳态动作延迟中位数 | 2.03 s | 1.74 s | 包括机器人到云端的网络传输 [C7] |
| 同一干扰实验的平均回合时长 | 88.3 s | 78.9 s | 两组完成任务的次数相同，耗时均值有差异 [C7] |

**计时范围。** 仿真和 Franka 上一次有效 Observer 检查分别用时 172.4 和 416.8 ms。完整的扰动响应还受到检查调度、连续确认和机械制动影响，表中没有直接给出扰动发生到机械臂停稳的时间。[C4, C5]

另一个实验测量了四套静态 Franka 桌面任务，每套 10 次，Lento 平均成功率 82.5%，GPT-6 Astra 为 97.5%。论文常引用的 **0.89 s** 是这组实验中 Lento 在 8 × H100 上的稳态单动作均时，排除首个预热动作，从云端收齐观测计到动作包就绪。它与人为干扰实验中含传输的 1.74 s 中位数不能直接相减估算网络开销。[C7, C8]

Table 4 只用 LIBERO 训练数据做三种子消融。在四项评测的均值上，离线编译的 cell 为 14.08%，闭环监督为 51.00%。两组的每段代码长度、原语比例也不同，离线示范里同样存在执行错误。完整训练配方使用 rank 64 的 LoRA，训练 5 个 epoch。[C9]

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 每轮根据历史代码和回执、指令与当前状态和图像生成一个可按回执分支的 Python cell | causal-mechanism | p.6 Fig.4, Eq.2，p.15 §4.1，p.19 Eq.4，pp.32–35 App.C | `one canonical Python cell` | source-verified |
| C2 | 纯仿真语料经审核、去 CoT 和规范化，保留失败后的恢复，6,584 条中训练 6,253 条、102,865 个 cell，验证 331 条 | benchmark-setting | p.4，pp.13,15 §4.1，p.29 App.B，p.31 Table 9 | `6,253 episodes` | source-verified |
| C3 | 冻结视觉编码器，仅训练语言注意力 LoRA，按 cell 归一化 NLL，只有当前代码参与损失 | causal-mechanism | p.16 Eq.3，pp.35–36 App.D, Table 11 | `current Python cell tokens` | source-verified |
| C4 | Observer 共享策略权重，比较参考图和实时图，运动中连续确认异常可中止运动与后续代码，交回策略重规划 | causal-mechanism | p.17 §5.1.1，pp.42–44 App.F.1.2–3, Eq.8 | `confirm_count=2` | source-verified |
| C5 | 成对图像检查单次耗时为仿真 172.4 ms、Franka 416.8 ms | number | p.43 Table 16 | `172.4 ms / 416.8 ms` | source-verified |
| C6 | 连续漂移的 LIBERO-Dynamic 总成功率从 44.2 ± 2.9% 到 49.2 ± 5.8%，Long 均为 33.3% | comparison | p.18 Table 5 | `49.2 ± 5.8` | source-verified |
| C7 | Franka 人为干扰时开关监测均成功 8/10，开启后含传输延迟中位数 2.03→1.74 s，平均回合时长 88.3→78.9 s | comparison | pp.18–19 Table 6，p.43 App.F.1.2 | `1.74`, `78.9` | source-verified |
| C8 | 四套静态 Franka 任务中 Lento 与 Astra 成功率 82.5% 和 97.5%，Lento 用 8 × H100 排除预热和上传后的动作均时 0.89 s | benchmark-setting | p.12 Table 3，p.30 Table 8，p.44 App.F，pp.47–48 App.G.2 | `82.5`, `0.89` | source-verified |
| C9 | 四项均值离线 14.08%、闭环 51.00%，原语和长度有差异。完整配方 LoRA rank 64、5 epochs | comparison | Tables 4, 11, App.B.1 pp.16,31–32,36 | 51.00 | source-verified |

## Strengths & Weaknesses

- **能区分两种纠错。** 即使关掉 Observer，策略仍有每轮回执和新画面。因此真机对照更适合回答“提前中止能节省多少时间”。要单独判断视觉监测和停机机制各自的作用，还需拆开两项干预。[C4, C7]
- **证据边界。** 动态仿真有总成功率提升的点估计，长任务没有变化。真机人为干扰的样本很少，两组成功数相同。由此推断稳定提升真机成功率或具备确定的最坏响应时间，都超出了现有证据。[C5–C7]
- **训练解释仍有混杂。** 比较闭环示范与离线编译示范时，应同时控制每轮代码长度、动作原语分布和失败类型。建议从相同轨迹出发，只替换依赖回执的恢复分支，测量遇到同样失误后能否恢复。这个实验可直接检验恢复监督的独立作用。

## Mind Map

```mermaid
mindmap
  root((Lento))
    Problem
      旧目标已经移动
      控制器仍可能报告完成
    Method
      闭环轨迹 SFT
        回执作为条件
        当前代码作为标签
      Policy 生成代码
      Observer 监测和中断
    Results
      动态仿真总体有提升
      真机干扰下平均耗时下降
      成功次数相同
```

## Notes

值得补测的是一次干扰发生后，系统何时拍到异常、何时确认、何时停止旧动作、何时真正执行新动作。给这些事件打上同一时钟的时间戳，再配合无干扰场景下的误停率，才能判断监测频率提高是否值得。

[原文 v2](https://arxiv.org/pdf/2612.18627v2) · [项目主页](https://lento-1.github.io) · [推理服务 RUAInfer](https://github.com/RLinf/RUAInfer) · [云边通信 RLark](https://github.com/RLinf/RLark)
