---
title: "PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents"
authors: ["Chongyu Fan", "Gaowen Liu", "Ramana Rao Kompella", "Sijia Liu"]
institute: ["Michigan State University", "Cisco", "IBM Research"]
date_publish: "2026-12-28"
venue: "arXiv preprint"
tags: [manipulation, embodied-reasoning, spatial-reasoning]
url: "https://arxiv.org/abs/2612.45377v1"
arxiv_id: "2612.45377"
doi:
cite_key: fan2026poderua
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-30"
---
## Summary
PodeRUA 把一个 2B VLM 变成多轮 Robot-Use Agent：模型负责视觉指点、接触偏移和 Python 控制逻辑，确定性 harness 负责深度反投影、运动学及状态反馈；训练脚本由每类任务的代码引擎生成，推理再借助代码模板加速。论文的重要性在于把 robot-use 的接口设计、训练数据构造与推理效率连接起来，而非单纯扩大模型。

## Problem & Motivation
端到端 VLA/WAM 隐式学习视觉、几何、运动控制的对应关系，在物体位置和任务扰动下可能出现性能下降；前沿模型驱动的 agent 往往需要昂贵的模型调用和额外感知工具；小模型 agent 如果依赖检测器、抓取规划器或辅助 VLA 又会增加工程负担。作者因此探索：能否让小 VLM 利用显式几何和少量统一接口，直接产生可执行、多轮、可反馈的程序？另一个问题是训练样本如何避免依靠昂贵的 frontier-model rollout，以及代码的结构是否可以降低解码开销。表 1 的六维比较是作者选取的代表方法范围和分类，不应将其当作穷举式 novelty 证明。

## Method

### 1. Agent：小模型作为代码策略
- 基座 RynnBrain1.1-2B；对 LIBERO 和 RoboDojo 分别训练一个 LoRA，而不是一个统一权重解决所有 82 项任务（§6.1）。每轮输入是任务指令、当前多视角 RGB、状态反馈及历史代码；模型输出可执行 Python cell，harness 执行后返回新观测。
- §3.1 / Table 2 将接口分为三组：state manager（TCP 状态、夹爪宽度和 holding 标志）；3D vision solver（观察、读取局部深度、反投影）；motion controller（末端绝对/相对位置控制、夹爪、复位/结束）。表中将 reset_arm / done 合并在一行，按论文口径共 9 个 primitives，约 230 行 Python；并非只有模型单组件，仍依赖 RGB-D、相机标定、运动学与控制器。
- Pointing + offset：VLM 先预测图像中目标的二维点 (u,v)，由相机深度和标定做解析反投影得到可见表面点；VLM 再生成三维偏移，补偿表面点和任务接触点之间的差别。相对位移、变量、条件语句等由 Python 表达；全局和腕部相机的互补观测可在不同轮次重新定位目标。§3.1–3.2 / Eqs. 1–2 / Table 3。
- 闭环并不是每个底层控制周期都调用 VLM，而是一次 cell 可包含多条原语操作，下一轮再使用新观测。夹爪反馈能触发重新定位/抓取，代码历史和变量提供 episode 内记忆；done 只是结束信号，不能视为独立目标验证器，也不是跨 episode 长期技能记忆（§3.2, Fig. 3, App. B）。

### 2. Data：从模拟器结构化状态编译代码
- 按交互类型分任务簇，每簇人工编写 code engine / 模板；模拟器提供物体真实位置、大小、表面点、接触点与相机参数。引擎把真实三维表面点投影为二维目标点，用深度往返一致性判断可见性，再计算接触偏移，填入模板生成代码，执行并记录图像、状态和代码，保留模拟器判成功的数据（§4.1–4.2, Fig. 4, App. C Fig. A6）。
- Recovery synthesis 通过改变一次抓取的实际执行制造 miss，使后续 cell 学习撤离、重定位并重试；受扰动的失败轮仍在上下文中，但训练时不计该轮 loss（§4.3, §6.1, App. B）。不是模型自主生成/发现新技能，也非在线强化学习。
- LoRA：每 benchmark 独立训练，rank 64、α 128、dropout .05、BF16，20 epochs、global batch size 32、学习率 3e-4（§6.1）。扩充同一任务簇的样本可降低前沿模型 API 成本，但创建新簇、提供模拟器真值和正确模板仍有人工/工程成本；不能等同于任意开放任务的自动标注。

### 3. Inference：压缩输出开销
- 输出词表从 248,320 缩至 32,842 token，8-bit 权重仅覆盖语言模型多数线性层，视觉编码器、输出层与激活仍用 16-bit。
- CPU 端代码规则加训练语料 n-gram 提议 token，由模型检查与自身 greedy 解码一致的前缀；最多提议 16 token，平均每次 forward 产出 8.6 token（§5, Fig. 5）。不是使用另一个大模型来生成草稿。这里的 5.4× 为论文报告值，直接按展示到两位小数的 1.17 / 0.22 计算约为 5.32×，应避免将取整表值误作更精确的实测比值。
- Table 4 同一 RTX A6000、batch=1、greedy/vLLM 的 replay：1.17 → 0.96 → 0.66 → 0.22 s/turn，5.4×；LIBERO-PRO 四套 SR 在 58.3–58.6% 之间，仅是相近成功率，非严格同分。该计时不含真实机械臂运动与完整环境交互。

## Key Results
以下均为论文报告值，未运行独立复现。LIBERO 40 任务（4×10）、RoboDojo 42 任务，LIBERO-PRO 是前者的扰动评测而非另外 40 项独立任务（§6.1）。

| 评测 | PodeRUA-2B | 可比较参照 | 解读 |
|:--|:--|:--|:--|
| LIBERO 原始版（Table 5） | 90.2% | π0.5 官方 96.9%、RLinf 95.3%；VPP2 98.8% | 原版成功率不领先端到端强基线。 |
| LIBERO-PRO（Table 5） | Spatial 66.7、Object 87.9、Goal 50.6、Long 29.5；前三套 68.4%，四套 58.7% | π0.5 RLinf 56.2 / 50.0；VPP2 51.5 / 45.0；PEAR 65.9 / 未报告；RoboDuo 49.7 / 43.0 | 匹配四套平均相比表中最高端到端 50.0 为 +8.7 pp；Long 中 π0.5 RLinf 31.5 仍更高。缺失 Long 不能用三套均值与四套横比。 |
| RoboDojo（Table 6） | SR 30.08%、Score 35.81 | uni-robot-agent DeepSeek-V4.1-Flash 24.03 / 30.22；RoboProbe GPT-6 Astra 22.48 / 28.97；π0.5 6.91 / 11.41；ResWAM 9.40 / 13.41 | Memory 52.67% 最强，Long-Horizon 30.25%；但 Generalization 14.00% 低于 RoboProbe 30.50% 和 uni-robot-agent 18.06%，精确操作 SR 14.50% 也略低于 ResWAM 14.75%。 |
| 真机 Franka Research 3（Table 7） | Open 93.3、Put 96.7、Stack 63.3、平均 84.4% （30 次/任务） | π0.5 80.0、86.7、43.3、平均 70.0%；LaWAM 68.9% | 三个任务合计约 76/90 成功，对应表中 +14.4 pp；附录 D 明确这是利用真人遥操作数据重新训练的 LoRA，并非纯 sim-to-real 零样本。 |
| 模型推理时间（§5，Fig. 6） | 约 0.216 s/call × 3.0 call，0.6 s/成功 episode | π0.5 0.155 s/call × 26.7，4.1 s；Fast-WAM 0.154×13.7，2.1 s | 同一 A6000 batch=1 的模型时间，比 Fast-WAM 约 3.3×（未取整乘积口径）；不是整次机器人操作的 wall-clock 或失败重试成本。 |

**消融（§6.3, Fig. 9）**：RoboDojo SR 30.08%；移除 3D offset 降为 11.58（−18.50 pp），移除 recovery 降为 23.83（−6.25 pp，替换为正常轨迹保持数量），训练和测试同时移除历史代码降为 16.83（−13.25 pp），尤其 Memory 52.67→23.33。结果支持各设计在对应受控消融中的关联，不单独证明对任意环境或任务的因果外推。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 2B VLM 配同一组 9 个 harness 原语、约 230 行，表中无外部检测器/辅助 VLA/物体 mesh/前沿模型推理依赖；但需要深度与几何控制。 | mechanism | §3.1 pp.4–5, Table 2, §6.1 p.10 | 三组状态、感知与运动接口；基座 RynnBrain1.1-2B。 | source-verified |
| C2 | 代码引擎按任务簇利用模拟器真值和模板生成成功轨迹，并合成失败恢复；失败轮不计 loss 但保留上下文。 | mechanism | §4.1–4.3 pp.7–9, §6.1 p.10, App. C Fig. A6 | 编译使用真值坐标、投影与深度往返检查；仅保留通过模拟器成功检查的 rollout。 | source-verified |
| C3 | 1.17→0.22 s/turn、5.4×，四套 LIBERO-PRO SR 58.5→58.3%；非任务成功率完全相同。 | latency | §5 p.9, Table 4; p.10 | 转述：p.9 Table 4 为 1.17/0.96/0.66/0.22 s 与 58.5/58.6/58.4/58.3%；5.4× 是作者报告值（展示值直接相除约 5.32×）；p.10 给出 4,000 episodes/setting。 | source-verified |
| C4 | 成功 episode 的模型时间约 0.6 s vs π0.5 4.1 s、Fast-WAM 2.1 s；非端到端机器人时间。 | latency/comparability | Fig. 1(c) p.2; §5 p.10, Fig. 6 | 模型较慢单次调用但成功 episode 约 3 次，比动作 chunk 方法更少。 | source-verified |
| C5 | LIBERO 90.2%；PRO 三套 68.4%、四套 58.7%，四套最高端到端参照 π0.5 RLinf 50.0%；PRO Long 29.5 vs 31.5。 | benchmark | §6.1 p.10; §6.2 p.11, Table 5 | 基线有缺失值；PRO 位置与任务扰动取均值，比较需匹配套数。 | source-verified |
| C6 | RoboDojo SR 30.08/Score 35.81，uni-robot-agent 24.03/30.22；Generalization 仅 14.00，低于其 18.06 和 RoboProbe Astra 30.50。 | benchmark/comparability | §6.2 pp.11–12, Table 6 | 平均是五个维度，不代表每维领先；两 benchmark 分别训练 LoRA。 | source-verified |
| C7 | Franka 三任务 30 次/任务，84.4% vs π0.5 70.0%；真机独立 LoRA 用遥操作 demonstrations 训练，非零样本迁移。 | real-world | §6.2 p.12, Table 7, App. D p.29, Impact Statement p.14 | 两侧立体相机提供深度，腕部额外 RGB；遥操作转代码；受限工作空间与人工监督。 | source-verified |
| C8 | RoboDojo 消融去 offset/recovery/history 各降到 11.58/23.83/16.83%，历史模型的 Memory 降到 23.33%。 | ablation | §6.3 p.12, Fig. 9 p.13 | recovery 用等数量正常轨迹替换；去 history 同时作用于训练与测试。 | source-verified |
| C9 | 论文首页链接项目、代码以及模型集合；独立访问该链接时 GitHub 与 HF 返回 404，故仅验证链接及访问状态，不能确认 release 文件、模型可使用性或许可。 | artifact availability | PDF p.1 hyperlinks; GitHub repo URL; HF collection URL | 独立获取：PDF p.1 三个注释链接确认；项目页 HTTP 200 且标题匹配；GitHub 仓库页与 API、HF collection 各 HTTP 404。可验证该次访问结果，未验证制品内容与许可证。 | source-verified |

## Strengths & Weaknesses
**优势**
- 与当前 Robot-Use Agent 范式直接对应：区分模型的视觉语义判断、显式空间计算、控制和反馈，从而可以研究各模块错误；代码作为动作媒介比固定离散动作更容易表示变量、条件与复用的几何关系。
- 把数据和推理优化建立在同一结构化代码接口上，给低成本的本地 robot agent 提供工程路径；失败合成以及 history/offset 消融比只给最终成功率更有启发。
- 包含单臂、双臂、位置/任务扰动、三项真机及模型时间比较，对纯仿真结果有补充意义。

**弱点与证据边界**
1. 82 任务不是 82 个全新任务。每 benchmark 单独 LoRA、按任务族构建引擎，并使用模拟器 GT 与特定模板；不能据此声称未见任务族、开放环境或新机器人上的通用性。聚类依据、人工成本、数据量、扰动训练/测试隔离细节的可复现度还须检查公开实现。
2. 端到端表格未同等约束 RGB-D、显式运动学、训练样本数量、训练预算和动作接口。最强公平比较应让相同 VLM/训练数据/观测预算用不同动作表达与 harness，另做相同工具条件下的 frontier/小模型对照。文章表中基线来源和执行配置未充分详述，不能把排名解释为仅由参数规模引起。
3. 空间鲁棒性有条件：四套 PRO 58.7% 较表中参照高，但原版 90.2% 不突出，Long 29.5% 没超过 π0.5 RLinf，RoboDojo Generalization 14% 也非最优。实验没有单独隔离显式几何、训练代码分布、深度感知与执行模块的完整贡献。
4. latency 是成功 episode 的模型时间；尚需考虑 RGB-D 采集/深度计算、程序执行、IK、动作持续时间、失败重试/恢复的 wall-clock 和安全停机等。相近的 SR 不表示在不同硬件/批量设置下同样加速；缺少总体任务完成延时分布。
5. 真机仅三个任务，固定平台与多相机标定，30 次/任务、监督运行；没有提供跨平台 zero-shot 或产业场景安全性证据。holding flag 不必然证明抓到了正确物体且完成了目标；作者 Impact Statement 将碰撞检查列为进一步安全要求。
6. Recovery 是训练所得的单 episode 内回退，代码变量是 episode 内记忆；没有跨任务长期技能提炼、在线规则修正、参数不变自演化或能力保持的实验。应区分闭环恢复和长期学习。

## Mind Map
```mermaid
mindmap
  root((PodeRUA))
    Problem
      End-to-end spatial shifts
      Frontier model latency and cost
      Auxiliary perception dependencies
    Method
      2B code policy
        Pointing and offset
        Episode code history
      Three harness modules
        State feedback
        Analytic geometry
        Motion control
      Task-cluster code engines
        Simulator GT and templates
        Failure recovery synthesis
      Vocabulary and quantization
      Speculative decoding
    Results
      LIBERO 90.2
      LIBERO-PRO 58.7
      RoboDojo 30.08
      Franka 84.4
      Model-only 0.6 second per successful episode
```

## Notes
- **与 Open-RUA / uni-robot-agent 的联系**：两者均可把机器人 API 作为工具，让模型产出结构化行动。PodeRUA 的新增视角是用小模型学习直接写代码、以深度和运动学替代外部 detector 的部分能力，并用代码引擎编译离线数据。它不是对 Open-RUA 的正式替代，也不意味着接口天然兼容。若用于另一套 robot-use agent 环境，首先应核对两套 API 的 observation/action/state contract，再考虑接上可独立验收的目标状态。
- **科学问题启发**：低层控制确定性与高层推理的不确定性可分离，但真实瓶颈依然在何时新观察、怎样判定动作是否达成子目标、如何根据失败修正可执行技能，以及修订后是否损害原有能力。现有历史代码消融仅支持单 episode 的记忆；不能充当长期自演化基线证据。可在后续研究中将新技能的 admission gate、任务验证和同题/变体回归分开测量。
- **官方资源状态（截至 2026-12-30）**：PDF 首页提供 [Project Page](https://chongyu-fan.netlify.app/posts/poderua/)、[Code](https://github.com/OPTML-Group/PodeRUA)、[Model collection](https://huggingface.co/collections/OPTML-Group/poderua)。作者项目页 HTTP 200、HTML 标题与论文匹配；GitHub 仓库网页及 repos API、HF 模型集合均返回 HTTP 404；未能检查公开源代码/权重内容与许可证，不在 frontmatter 赋予已验证代码标记。文中代码样例与 App. C 属于论文披露，不能等同完整开源。来源：[arXiv v1 HTML](https://arxiv.org/html/2612.45377v1)、[PDF](https://arxiv.org/pdf/2612.45377v1)；实验值采用该版本。Table 4 的 replay 58.3% 与主表 58.7% 使用不同报告口径，不强行并为一个数。
