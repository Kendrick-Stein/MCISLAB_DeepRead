---
title: "Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies"
authors: ["Weifeng Lin", "Xuecheng Wu", "Ruiqi Yan", "Chaojun Ni", "Haotian Hou", "Ganlong Zhao", "Yuning Zhang", "Yufei Liu", "Hao Li", "Huangxuan Lin", "Xuanyao Tian", "Yitao Huang", "Siyuan Huang", "Jianbo Liu", "Xiaogang Wang", "Hongsheng Li"]
institute: ["MMLab, CUHK", "Shanghai Jiao Tong University", "Peking University", "ACE Inc."]
date_publish: "2026-12-30"
venue: "arXiv preprint"
tags: [manipulation, embodied-reasoning, task-planning]
url: "https://arxiv.org/abs/2612.47935v1"
arxiv_id: "2612.47935"
doi:
cite_key: lin2026reflex
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-31"
---
## Summary
Reflex-RUA 用两个本地模型分别建议子任务措辞和筛查执行异常，让高层 VLM 决定何时复核、何时从连续动作策略切换到三维路点控制。RoboDojo 仿真中，Turbo 的五维成功率为 80.1%，去掉慢分支后只有 29.8%（C6、C10）；这组消融说明保留接管通道很重要，但没有单独测出离线共演化的贡献。

## Problem & Motivation
让大模型每步看图、发动作、再看图，时间和费用都花在高频调用上。把执行交给本地策略仍有两个接口问题：高层说的指令可能偏离策略的训练分布，策略停下来也不意味着目标已完成。以把笔放入笔筒为例，指令若漏掉另一只手要扶稳笔筒，执行就可能出错；即使识别出错误，重复同一句指令也未必能纠正偏差。作者因此分别处理指令表达、复核触发和动作接管（§§1、3.2–3.3）。

## Method

### 执行时：谁发指令，谁能叫停，谁有权放行？
- **规划与措辞**（§§3.1、3.3.1、5.1.1，C13）。System 2（S2，文中为 GPT-6.3 Astra）看当前多视角图像、本体状态和已确认进度。Advisor 是经 LoRA 微调的 Qwen3.5-9B，根据目标、初始帧、已完成子任务及其结束帧，给出符合 ReflexWAM 训练措辞的下一条指令。S2 可改写或拒绝，advisor 不直接控制机器人。
- **快分支**（§3.2.1，C1）。ReflexWAM 将不同机器人的动作映射到共享空间，用掩码排除不可用通道，用形态提示区分机器人。视频专家读取初始场景、近期视觉记忆和当前观测，先预热去噪 6 步，再与动作专家联合去噪 4 步，以 25 Hz 输出 40 步动作块。训练先混合整段目标和子任务监督，再用目标 benchmark 的子任务示范微调。
- **触发不等于验收**（§3.3.2，C2）。基于 Intern-Decision-4B 的 fast judge 单次前向读取最近 8 帧，判 A 完成、B 尚未完成、C 失败或停滞。通常每 400 ms 检查一次，首个 A 或 C 后改为 200 ms，连续两次出现此类信号才唤醒 S2（原文未明确 A、C 交替是否也触发）。S2 看短片而不看 judge 分数：通过则推进，有进展或无法判断则继续，失败则重规划或接管。训练 C 类时既用失败片段，也把成功轨迹中的早期画面重复到片尾模拟停滞。
- **慢分支**（§3.2.2）。S2 在标定图像中选点，系统跨视角匹配并三角化；匹配不可靠时退回到像素射线与桌面的交点。S2 给出含末端姿态和夹爪状态的稀疏路点，cuRobo 在工作空间、桌面净空与自碰撞约束下规划。切换分支保留当前现场状态及已确认进度。
- **两种模式**（§3.1）。Turbo 保留整回合会话，能在动作开始前直接选择慢分支。Flash 缓存共用前缀、压缩每步更新，先试快分支，出错、确认失败或无法摆脱停滞才接管。两者同时改变上下文和路由，不能把差值全归给其中一种变化。

### 离线阶段：数据怎么来，什么会改变？
作者先将长视频拆成可调用的动作单元。VLM 初选边界，算法把边界移到像素变化较小的停顿处；再结合初始帧、全局目标、全程概览与上一段终态描述片段。模型只能沿已有片段边界组织子任务，另一个 VLM 检查遗漏、顺序、幻觉、指令一致性、时序和可视验证性。小批量试跑需人工通过后才扩大生产。原生标注覆盖 70.7K 回合，数据引擎补充 117.6K 回合，合计得到 1.56M 个子任务；这里的单位不是独立整回合。RoboDojo 只取训练示范（§4，C4）。

部署轮次之间有两条更新路径（§3.4、§6，C3）。外部 agent 读关键帧、判决与执行反馈，区分措辞、触发、路由和慢分支错误，修改规划、验收与恢复规则，也根据历次修复效果调整诊断方法。作者规定，只有独立于 RoboDojo 评测划分的内部仿真闭环表现提高且旧任务不受损，才接纳候选规则。另一条路径用 S2 确认或改写的指令训练 advisor，用 S2 的通过、进展、失败分别标 A/B/C，弃用无法判断的样本，再混入初始数据继续微调。**这一步更新两个本地模型，冻结的是 ReflexWAM。**

## Key Results

**评测口径**（C5）：RoboDojo 仿真只用标定的头部和腕部 RGB 及本体状态，不读模拟器深度或指尖力。各维内部先平均任务，再等权平均各维；All 含 42 项任务，4D 去掉开放词汇后含 34 项。每回合一小时上限，等远程 S2 时仿真暂停但计时继续。

**成功率与进度分**（Table 1，C6–C7）：Turbo 和 Flash 五维 SR / Score 分别为 80.1% / 83.5、71.5% / 77.6。Memory 是反例，Flash 的 SR 略高于 Turbo（95.2% 对 94.6%）。四维上，Turbo 的 81.8% 低于 HexaShell 的 87.5%；后者此处用 GPT-6.2 Astra，未报五维成绩。不能把两系统的四维差距当成同基座的五维差距。

**每回合开销**（Table 2、Fig. 5，C8–C9）：这一表才统一 S2 为 GPT-6.3 Astra。输入、缓存输入、输出每百万 token 分别按 8、0.40、40 美元计价。表中费用是 API 估算，并非含本地计算与训练在内的总成本；时间不含重置。

| 系统 | 总 token（百万） | 估算 API 费用（美元） | 耗时（分钟） |
|:--|--:|--:|--:|
| HexaShell | 1.28 | 5.02 | 17.42 |
| Turbo | 1.28 | 3.42 | 15.88 |
| Flash | 0.76 | 1.52 | 11.91 |

Turbo 与 HexaShell 的总 token 按表中精度相同，缓存输入占比不同，不能把省钱直接解释为 token 更少。Turbo 和 Flash 分别有 83%、70% 的时间花在 S2 调用上，含慢分支决策。Table 2 没有同步给出更换基座后 HexaShell 的成功率，不能与 Table 1 拼接成同一批运行的性价比排名。

**消融**（Table 3、§5.3，C10–C12）：

| Turbo 变体 | 五维 SR | 费用（美元） | 耗时（分钟） |
|:--|--:|--:|--:|
| 完整 | 80.1% | 3.42 | 15.88 |
| 去慢分支，保留 advisor 与 judge | 29.8% | 0.84 | 9.74 |
| 去 advisor | 72.3% | 3.40 | 16.27 |
| 去 judge，S2 为每次 ReflexWAM 调用自定复核期限，至多 8 秒 | 75.7% | 3.73 | 18.51 |

去 advisor 的单回合费用甚至略低，主要损失在成功率；去 judge 则更慢、更贵，且成功率下降。去慢分支的变体仍有高层规划和本地辅助，不能称为裸 ReflexWAM；这一消融也没有区分首次精密操作和失败后恢复各贡献多少。

## Evidence Ledger

来源：[arXiv:2612.47935v1 全文](https://arxiv.org/pdf/2612.47935v1)。摘录列为原文检索锚点或表格单元格。状态仅指原文一致性，不代表独立复现。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 25 Hz、40 步动作块；预热 6 步、联合 4 步 | number | p.8 §5.1.1 | 40；25；6；4 | source-verified |
| C2 | judge 看 8 帧，400→200 ms，连续两次 A 或 C 触发复核 | causal-mechanism | p.4 Fig.2；p.5 §3.3.2 | 8-frame；400 ms；200 ms | source-verified |
| C3 | 内部仿真要求改进且不损旧任务，隔离评测划分；离线共演化冻结 ReflexWAM | benchmark-setting | p.6 §3.4.1 末段；p.10 §6 | isolated；frozen | source-verified |
| C4 | 原生 70.7K 回合加引擎标注 117.6K 回合得到 1.56M 子任务，RoboDojo 仅训练示范 | number | p.7 Fig.4(c)；p.8 §4.3 | 70.7K；117.6K；1.56M | source-verified |
| C5 | 仿真五维等权 42 任务，去 Open 后 34 项；一小时含 S2 等待 | benchmark-setting | pp.8–9 §5.1.2；p.10 §6 | 42；34；one-hour | source-verified |
| C6 | 五维 Turbo 80.1/83.5、Flash 71.5/77.6；Memory SR 后者更高 | comparison | p.9 Table 1 末两行 All、Mem. | 80.1 / 83.5；71.5 / 77.6；94.6；95.2 | source-verified |
| C7 | 四维 SR：Turbo 81.8 低于 HexaShell 87.5，基座版本不同，后者缺五维值 | comparison | p.9 Table 1 末三行 Agent Model、4D、All | 81.8；87.5；— | source-verified |
| C8 | 同基座按输入、缓存、输出每百万 8/0.40/40 美元估价，HexaShell、Turbo、Flash 总量与耗时见开销表 | comparison | p.9 Table 2 表注及末三行 | 1.28M；1.28M；0.76M；5.02；3.42；1.52；17.42；15.88；11.91 | source-verified |
| C9 | Turbo、Flash 的 S2 调用时间占比分别为 83%、70%，含慢分支决策 | comparison | p.10 Fig.5、§5.2 | 83%；70% | source-verified |
| C10 | 去慢分支但保留两辅助模型，SR 从 80.1 降到 29.8 | comparison | p.10 Table 3(a) 及完整组 | 29.8；0.84；9.74 | source-verified |
| C11 | 去 advisor 后 SR 72.3，费用略降，耗时增加 | comparison | p.10 Table 3(b) 及完整组 | 72.3；3.40；16.27 | source-verified |
| C12 | 用 S2 自定每次调用复核期限替代 judge，上限 8 秒，SR 75.7 | comparison | p.10 Table 3(c)、§5.3 | 8 s；75.7；3.73；18.51 | source-verified |
| C13 | 两种模式高层均为 GPT-6.3 Astra；advisor、judge 分别基于 Qwen3.5-9B 和 Intern-Decision-4B | benchmark-setting | p.8 §5.1.1 | 9B；4B | source-verified |

## Strengths & Weaknesses
- **最值得借鉴的设计**：把“值得让大模型看一眼”和“动作已经成功”分开。一次误报可以由 S2 驳回，复核结果还可成为训练信号。但漏报未必触发复核，因而只用已复核片段训练可能系统性遗漏困难样本。这是由采样方式推导出的风险，文中未测漏报偏差。
- **共演化证据不足**：§3.4 规定更新门槛，Table 3 却只删执行组件。没有初始版本与逐轮更新的配对结果，也没有固定诊断器、只更新规则、只更新 wrapper 等对照。无法判断收益来自迭代诊断、更多训练样本还是初始组件本身，更不能由“要求不回退”推出“长期没有遗忘”。
- **适用条件**：作者在 §6 明确只做仿真评测。真实场景不会在等待 API 时暂停，物体移动会使原路点失效；遮挡或标定漂移也会影响三角化。若目标在桌面上方，回退到桌平面交点可能带来系统性高度误差，这是对 §3.2.2 的几何推断，不是实测失败率。
- **统计边界**：主结果表未给出逐任务重复试验的离散程度；Memory 的排序反转仅是点估计，不能据此断定 Flash 有更好的记忆能力。

## Mind Map
```mermaid
mindmap
  root((ReflexRUA))
    问题
      指令措辞不匹配
      高频复核成本高
      连续策略失手后难以恢复
    方法
      Advisor 给出候选措辞
      ReflexWAM 执行连续动作
      Judge 筛查后由 S2 复核
      三维路点接管
      离线修规则并再训练辅助模型
    结果
      去掉接管通道损失最大
      Flash 省时但整体成功率下降
      共演化增益尚未分离
```

## Notes
**可检验的下一步**：固定初始模型、训练样本数与 S2 预算，分别开放规则更新和 wrapper 更新，再在联合更新组比较固定诊断器与可更新诊断器。按相同初始场景配对记录旧任务由成转败、由败转成及新场景迁移；另对未触发复核的时段随机抽样，补测漏报与发现失败所需时间。这样才能区分少调用、会纠错和持续保留能力。

相关阅读：[[2611-JustRUA]]（论文参考文献 [21]）、[[2610-OpenRUA]]（[8]）。对照阅读时可先问：执行失误后，高层能否换动作接口，还是只能修改同一接口的输入？
