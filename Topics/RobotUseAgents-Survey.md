---
title: "Robot-Use Agents：通用 Agent 如何使用机器人"
description: "围绕 agent use robot，梳理语言与多模态 Agent 调用机器人执行任务的接口、闭环、训练、真机证据与评测。"
tags: [embodied-reasoning, task-planning, manipulation, mobile-manipulation]
date_updated: "2026-12-28"
year_range: "2022-2026"
papers_analyzed: 28
keywords: [robot use, robot use agent, robot use interface, agent as policy, agentic manipulation policy, agentic robot control, robot use reinforcement learning]
domain_map: EmbodiedAI
---

# Robot-Use Agents：通用 Agent 如何使用机器人

## Overview

Robot-Use Agents 研究通用 Agent 如何通过机器人接口完成需要物理行动的任务。

一次 Robot-Use 交互至少包含目标、可用观测、可执行指令和动作结果。Agent 可以打开相机或请求深度，选择抓取、导航等技能，也可以发末端动作或写出可执行代码，再用机器人的反馈确定下一步。机器人负责实现物理动作，Agent 对当前任务的进度和后续决策负责。研究的核心变量是 Agent 对执行有多少决定权，以及它在什么时刻能得到足够的信息修正决定。[[Papers/2610-OpenRUA]] · [[Papers/2610-RobotWorld]] · [[Papers/2611-RUIBench]]

“agent use robot” 对应论文中常用的 **Robot-Use Agent（RUA）**、**Agentic Robot Control（ARC）** 和 **Agentic Manipulation Policy（AMP）**。狭义 RUA 指模型在任务内直接发出机器人动作或写代码，并读回执行反馈。广义用法也包含模型通过技能或 VLA 调度机器人。Agentic Robots 还研究 Agent 对训练、数据、环境和运行框架的改进，本综述以执行任务期间的 **use** 为中心。 [OpenRUA §3](https://arxiv.org/html/2610.02459) · [Towards Agentic Robots §3](https://arxiv.org/html/2610.20442v1) · [On Agentic Manipulation Policies §3A](https://arxiv.org/html/2611.09892v4)

截至 2026 年 11 月，已有在受控真机中经接口直接完成多步操作的证据。开放环境覆盖、成本和可靠性仍需逐项测量。在 RobotWorld 的仿真广覆盖测试中，至少有一个模型完成的任务只有 21/84。RUIBench 的真机试验进一步表明，在仿真中受益的交互形式到了真机可能反转。[[Papers/2611-AMP1]] · [[Papers/2610-RobotWorld#Evidence Ledger|C1–C2]] · [[Papers/2611-RUIBench#Evidence Ledger|C1–C3]]

```mermaid
flowchart LR
    Goal["任务目标"] --> Agent["通用或后训练 Agent"]
    Agent -->|查询观测和能力| Interface["机器人接口"]
    Agent -->|技能、代码或动作| Interface
    Interface --> Control["规划器 / VLA / 低层控制"]
    Control --> Robot["机器人在环境中执行"]
    Robot -->|图像、状态、力觉与执行结果| Interface
    Interface --> Agent
    Robot --> Check["独立任务验收"]
    Check --> Agent
```

感知和行动共同构成接口。一次工具调用完成只说明执行服务返回，任务验收还要检查现实中的目标状态。

## 1. 范围、检索与相邻领域

主体检索 2023 年至 2026 年 11 月 25 日，并追溯 2022 年的 SayCan、Code as Policies 和 Inner Monologue。OpenAlex 与公开网络检索覆盖 **agent use robot**、**robot-use agents**、**robot-use interface**、**agent as policy**、**agentic robot control** 与 **robot-use reinforcement learning**。核心文献按动作接口、可观测反馈和实验设计挑选。综述为叙述性综合，涉及具体实验时链接到原文或附有定位的论文笔记。

| 研究对象 | 问题 | 代表证据 |
|:--|:--|:--|
| Robot-Use Agent | 通用 Agent 怎样通过机器人接口执行物理目标 | [[Papers/2610-OpenRUA\|OpenRUA]]、[[Papers/2611-AMP1\|AMP1]]、[[Papers/2611-RUIBench\|RUIBench]] |
| VLA | 如何从图像和语言学习机器人动作策略 | 作为可独立运行的策略，也可作为 Agent 呼叫的执行部件。[[Topics/VLA-Survey]] |
| Agentic Robots | Agent 如何参与任务执行，也如何建设机器人能力 | 涵盖 Model、Data、Environment、Harness。 [领域综述](https://arxiv.org/html/2610.20442v1) |
| Computer-Use Agent | Agent 怎样通过软件界面达成数字目标 | 与 Robot-Use 共享交互循环。机器人动作会改变物理世界，时间、接触和重置成本需另外核算。 [From Computer-Use to Robot-Use](https://arxiv.org/html/2610.30108) |

## 2. Agent 怎样使用机器人

### 2.1 调用技能和 VLA

STAGE 把当前阶段是否结束和下一步交给谁执行分开。在未完成的阶段内，Agent 可以在代码和 VLA 间交替并保留视觉上下文；RoboCasa365 匹配消融固定 80 个 task–seed 对以及动作预算。[[Papers/2611-STAGE#Evidence Ledger|STAGE C1–C3]]

SayCan 把语言选出的下一步技能与机器人环境中的 affordance 相乘，减少语义上合理而物理上不可执行的决定。Inner Monologue 把动作成功、对象观测和必要时的人类反馈送回规划器。早期系统由此把固定指令序列变成状态依赖的技能调度。它们的任务能力受技能库覆盖和反馈质量限制。[[Papers/2204-SayCan]] · [Inner Monologue §§3–4](https://arxiv.org/html/2207.05608)

将 VLA 接进技能库，可以把连续控制委托给已训练模型。Gemini Robotics 1.5 让 GR-ER 1.5 负责任务编排与工具调用，GR 1.5 负责动作。Harness VLA 把冻结策略用在局部接触步骤，外层以几何原语、工作记忆和执行结果决定何时调用。它在 LIBERO-Pro 同论文协议中将 πRLinf 的 50.0% 提高到 few-shot Claude Code 的 82.4%，标准 LIBERO 上增益较小。真机演示由人重置和验收。[[Papers/2510-GeminiRobotics15]] · [[Papers/2607-HarnessVLA#Evidence Ledger|C1–C4]]

具备验证器也未必会重新规划上层目标。2025 年同名《Agentic Robot》的主循环在开头分解任务，之后监测、推进或重试当前子目标，定量实验在 LIBERO 仿真。PLanAR 把预期结果写进 PDDL predicates，并用机器人观测检查用于真正重规划的状态变化。它报告 UR5e 与 Franka 真机试验，其中一个扰动对照展示了目标水果被取走后重新发现和规划。 [Agentic Robot Appendix E](https://arxiv.org/html/2505.23450v2) · [PLanAR §4.3](https://arxiv.org/html/2602.01662v4)

### 2.2 写代码，通过机器人软件栈操作

SEEK 与 PyRUA-Dex 都让 Agent 写可复用的操作程序。SEEK 还把动作的实测后果保留下来，供下一次尝试修订同一任务的程序；PyRUA-Dex 在随机布局上反复修订，测试时只执行冻结程序。报告前者的在线适应成本和后者的程序开发成本，才能判断部署时能省下多少模型调用。[[Papers/2611-SEEK#Evidence Ledger|SEEK C1–C4]] · [[Papers/2611-PyRUADex#Evidence Ledger|PyRUADex C1–C4]]

Code as Policies 用 LLM 生成调用感知和控制原语的 Python。程序内部可以消费传感结果，生成阶段通常在执行前。OpenRUA 把 coding agent 放回执行循环，让它在同一任务中使用终端、读取原生 ROS 2 接口与文档、写程序、检查新观测、再改程序。工作区和机器人 API 构成 harness，Agent 自己组织具体操作流程。[[Papers/2209-CodeAsPolicies]] · [[Papers/2610-OpenRUA]]

OpenRUA 的主要仿真结果包括 CaP-Bench 99.0% 与 LIBERO-PRO 八个测试条件 87.0%。这些数字描述的是完整系统。表内跨论文对照使用的基座模型、经验和执行预算各有不同，无法据此估计 ROS 2 接口本身的净贡献。程序化接口能合并多个动作、复用控制逻辑，也可能让计划在新观测到来前执行得过久。[[Papers/2610-OpenRUA#Evidence Ledger|C1–C3]] · [[Papers/2611-RUIBench]]

PyRUA-Coder 让策略在持久 Python 会话中生成控制代码，把物体角色、空间关系等信息保存在行级注释里。同一底座和 2,048 条教师轨迹的 SFT 对照中，保留注释后，RoboLab-120 上陷入重复执行同一代码块的回合从 35.8% 降至 3.3%，成功率从 40.4% 升至 52.5%。受控实验中注释增加了输出 token；与等规模 PEAR 相比节省 18–45 倍输出 token 的数字比较了两套完整协议。[[Papers/2612-PyRUACoder#Evidence Ledger|PyRUA-Coder C1–C3]]

Lento 将每轮生成约束为单个规范化 Python cell，基于 `move_pose`、`move_delta`、`set_gripper`、`ground` 和 `finish` 五个原语编写控制逻辑（由冻结的 MolmoPoint 配合深度与标定换算目标世界坐标），并在同一 cell 内根据结构化执行回执直接分支处理常规失败。对于运动期间尚未反映在控制器回执中的视觉异常，系统交由与策略共享权重的 Observer 比较运动前参考图与实时画面，连续两次确认异常后同时中止控制器与 Python 进程，再由策略根据中断回执和新观测重规划。[[Papers/2612-Lento#Evidence Ledger|Lento C1、C4]]

GrimoDex 在仿真的 26 项灵巧手任务上把本体物理约束、触觉反馈和通用手指动作库用于开发期程序搜索，再在未见 assets 和不同扰动下执行冻结程序（无 LLM 调用）。Bench2Dex 对照 TouchWAM-preview 的成功率为 80.3% 对 69.3%；开发期 citrus 移除 physical layer 的配对结果为 63/64 对 27/64。具体抓取姿态仍随本体重新探索，未报告共享库相对于等预算无记忆组的独立跨任务收益。26 个开发会话合计约 12.3B tokens，不能把测试阶段免模型调用等同于零适配成本。[[Papers/2612-GrimoDex#Evidence Ledger|GrimoDex C1–C2、C5–C7、C9]]

WorldRUA 在同步几何模型中预演 Agent 直接编写的 Python，只提交判定可行的前缀，遇到不确定实体主动请求观测。在 RoboTwin 2.0 的 500 个回合、同 Opus 5.5 基座下，完整系统相对无 world model 的 ORA 成功率从 85.0% 升至 90.6%，平均任务时钟从 12.7 min 降为 8.0 min（含失败、排除模拟器开销）。预演判定不可行或可行不等于独立验证真实碰撞或任务完成，匹配对照也没有完全拆开几何表示与预演。[[Papers/2612-WorldRUA#Evidence Ledger|WorldRUA C1–C3、C6、C9]]

### 2.3 逐步发动作，让模型直接在执行环中

Show-Harness 将相对运动、旋转和夹爪动作做成带语义的离散指令，由硬件解释器落地。AMP1 让通用模型直接使用感知与运动接口，分析弱模型和强模型如何利用不同粒度的控制。后者的量化真机试验中，同规格 Franka 系统上 12 项任务各运行 9 次，AMP1 成功 **104/108**，FLUX 3 Action 成功 **49/108**，π0.5 成功 **30/108**。各方法使用适配自己的视角和执行接口，AMP1 的 5 分钟预算只计算运动时间。结果支持特定任务集上存在竞争力，比较并未控制所有系统差异。[[Papers/2609-ShowHarness]] · [[Papers/2611-AMP1]] · [AMP1 v4 §2A.2、§4F、Table S1](https://arxiv.org/html/2611.09892v4)

逐步动作接口让 Agent 能在接触失败、目标移动或遮挡变化后马上重新观察。调用次数也会上升。需要短时连续纠偏的部分仍可交给已稳定的控制器。RUIBench 用两种交互形式和不同动作抽象级别做交叉实验，以同一机器人的对照区分这个取舍。[[Papers/2611-RUIBench]] · [[Papers/2611-JustRUA]]

StreamRUA 针对动作生成与物理执行的时间差，让 VLM（默认 DeepSeek-V4.1-Flash-1214）在机械臂运动期间逐行流式输出受限 DSL（每轮至多 6 条，可调用几何动作或冻结的 π0.5 技能段），由执行器在每条命令提交前核对目标可见性、跟踪版本与测量年龄。小幅位移按动作类型决定局部重定位或作废（抓取阈值 3.5 cm，预抓取 6 cm）；遇目标替换、跟踪失效或抓空时则抢占旧版本、停止在途流并清空积压队列重规划。在 20 Hz Spatial-Swap 仿真（每组 10 次）中，low thinking 阻塞基线加上运行中监控后，换目标延迟从 8.09 s 降至 1.17 s（成功 6/10→7/10），再改为逐行流式为 1.26 s（7/10），关闭 thinking 的流式组为 0.41 s（6/10）；缩短改口等待主要来自运行中监控，而非单独切换流式。该工作的释放安全检查仅覆盖 DSL 动作，实验也限于仿真。[[Papers/2612-StreamRUA#Evidence Ledger|StreamRUA C1–C5、C8–C9]]

GroundedRUA 在局部物理动作前后提供可达性查询、未到位诊断和潜在夹持滑脱检查，以连续性保护避免已有成果被同一回合的恢复动作破坏。BEHAVIOR-1K S20 同一 GPT-6.2-Sol Max、实例、seed 的完整接口对最简 RGB 无连续性保护为 15/20 对 6/20（2.14B 对 2.18B tokens），只取消前后反馈则为 14/20；S20 为按故障机制筛选的单实例集合，不能将组合增益全部归给单独反馈。实际移动、物体效果和任务验收分别取证。[[Papers/2612-GroundedRUA#Evidence Ledger|GroundedRUA C1、C5–C7]]

### 2.4 训练模型学会使用接口

RoboHarness-RL 直接训练 9B VLM 选择感知、规划与控制工具。RoboTwin 和 LIBERO-Pro 分别训练。在同一 LiteHarness 中，LIBERO-Pro 的 SFT 与加交互 RL 的平均成功率为 57.8% 和 73.3%，Object Task 两者均为 86.0%。这给出了接口固定时学习策略的收益，并保留了无增益的条件。[[Papers/2611-RoboHarnessRL#Evidence Ledger|RoboHarnessRL C1–C4]]

K1 将分割、几何估计、抓取建议等做成可调用感知工具，并用带工具调用的轨迹监督较小模型。uni-robot-agent 用同一模块化接口接闭源及开放权重模型，比较运行成本、感知和控制表现。PEAR 将真实与仿真包装为同类机器人接口，用仿真中的结果训练模型发动作和推理，保留部署时的相机、本体状态、逆运动学与执行闭环。[[Papers/2609-RoboHarnessK1]] · [[Papers/2611-UniRobotAgent]] · [[Papers/2611-PEAR]]

PEAR 在双臂 YAM 上做 sim-to-real：同样的两类任务共 30 次，未做机器人后训练的 Qwen 为 **0/30**，只做 LIBERO RL 后为 **7/30**，加入对应两种 RoboDojo 仿真任务后为 **18/30**。这组正证据来自仿真相应任务到真机的迁移。额外真机新任务采用演示协议。它还报告语义改写、换物体和新任务三种扰动上的相对优势方向不同。[[Papers/2611-PEAR#Evidence Ledger|C1–C3]]

Lento 采用纯仿真闭环 SFT，不使用真机示范或 RL：从 LIBERO-130、RoboTwin、RoboCasa 和 RoboPainter 筛选并规范化 6,584 条轨迹（其中 6,253 条训练、102,865 个目标 cell，331 条验证），去掉显式 CoT 但保留中途失误与后续恢复。训练冻结 Qwen3.8-27B 视觉编码器，仅更新语言注意力 LoRA（rank 64、5 epochs），以历史代码、回执与当前状态为条件，只对当前 Python cell token 计算按 cell 归一化的 NLL。在四套静态 Franka 任务（各 10 次）上，Lento 平均成功率 82.5%（GPT-6 Astra 为 97.5%），在 8×H100 上排除预热和上传后的稳态单动作均时为 0.89 s。只用 LIBERO 数据的三种子消融中，闭环监督在四项评测均值上达到 51.00%，高于离线编译 cell 的 14.08%，但两组的每轮代码长度与原语比例也存在差异。[[Papers/2612-Lento#Evidence Ledger|Lento C2–C3、C8–C9]]

在 EmbodyAgent 的固定仿真任务中，蒸馏、SFT 和 outcome-based RL 是另一条把执行反馈写进权重的路线。ASPIRE 和 ENPIRE 则分别把反馈用于积累程序经验、搜索训练配方。按更新对象区分这些工作，有助于识别一次回合里的工具使用和跨轮训练获得的机器人能力。 [EmbodyAgent §§3–5](https://arxiv.org/html/2611.26196) · [ASPIRE §3](https://arxiv.org/html/2607.00272v2) · [ENPIRE §§2–3](https://arxiv.org/html/2606.19980v2)

## 3. Robot-Use 接口的比较

同一动作可以表示为任务技能、参数化子技能、空间原语或脚本。脚本与逐次调用是执行节奏的选择，和抽象层级可以分开设计。观测能力也可独立变化，例如能否读深度、查询遮挡、观察触觉或校验实际位置。

| 设计变量 | 取值示例 | 主要代价 | 有直接对照的工作 |
|:--|:--|:--|:--|
| 动作抽象 | 整体技能、抓取候选、末端原语、关节目标 | 高层动作减少决策和成本，原语暴露更多局部控制与修复机会 | [[Papers/2611-RUIBench]]、[[Papers/2611-AMP1]] |
| 交互形式 | 一次发一条、动作块、执行时会读反馈的代码、流式逐行下发 | 批处理减少调用。观测或接触变化越快，重新检查越重要 | [[Papers/2611-RUIBench]]、[[Papers/2611-JustRUA]]、[[Papers/2612-StreamRUA]] |
| 感知工具 | RGB-D、主动移动相机、分割、抓取检测、本体与力觉 | 信息更丰富也改变模型对照条件，感知错误可能沿后续动作传播 | [[Papers/2609-RoboHarnessK1]]、[[Papers/2611-UniRobotAgent]] |
| 回执与验收 | 执行状态、实际位姿、区分可恢复错误、独立物理后置条件、运动中监测中断 | 只报告“命令已发送”时，Agent 可能误判目标完成 | [[Papers/2611-RoboARCade]] · [PLanAR §3](https://arxiv.org/html/2602.01662v4) · [[Papers/2612-StreamRUA]] · [[Papers/2612-Lento]] |
| 状态寿命 | 回合历史、检索经验、可执行程序、权重 | 回合内适应、同任务练习、跨任务迁移是不同检验 | [[Papers/2611-JustRUA]]、[[Papers/2611-PEAR]] |

在 RUIBench 对应设置里，Claude Code 的程序接口在仿真比逐次动作高 **23.3 个百分点**，真机则是 **36% 对 42%**。论文的工具层和任务定义允许测这种交互形式的反转。它为反馈频率的作用提供了证据，不能单凭这一对照把差异全部归给接触噪声或观察延迟。[[Papers/2611-RUIBench#Evidence Ledger|C2–C3]]

执行期异常监测也分化出两条路线。[[Papers/2612-StreamRUA#Evidence Ledger|StreamRUA C3–C4]] 依赖缓存场景表与对象版本，在命令提交前做几何核对，把阈值内的目标位移吸收为局部参数重定位，超阈或目标失效时再停流重规划。[[Papers/2612-Lento#Evidence Ledger|Lento C4–C5]] 用共享权重的视觉 Observer 直接比对运动前参考图与实时画面（单次成对检查在仿真用时 172.4 ms，Franka 真机用时 416.8 ms），在控制器回执尚未报错时连续确认视觉异常并中止运动与后续脚本。前者减少不必要的模型重调用，后者覆盖几何跟踪之外的语义与场景变化。

持续工作场景里，需要区分可复用的环境状态与操作技能。ContinualRUA 三种仿真场景、每场景五序列、每序列八项任务且物理状态在序列中不重置。固定模型与执行器时，持续会话从 Vanilla 的 91.7% 提高至 99.2%，响应次数 360.1→135.7；去掉记忆仍能减少 token，却比 Vanilla 多走 13.7%。fresh session 清除会话和工作区、保留物理状态及记忆后端，不是新环境或旧技能的独立重测。WorldRUA 同工作台连续 checkout 后十项从不保留模型的 8.3 min 缩为保留关节范围及几何的 4.8 min，也主要体现环境资产摊销。[[Papers/2612-ContinualRUA#Evidence Ledger|ContinualRUA C1–C5、C8]] · [[Papers/2612-WorldRUA#Evidence Ledger|WorldRUA C8]]

Robot-Use 也适用于移动机器人。HomeRobot 和 BUMBLE 把导航、找物、抓取和放置连接起来。TAMPAgent 将目标和未观测状态带进 belief-space 规划，让机器人在寻找对象、获取新观测和实际移动之间选择。移动操作把主动感知变成任务动作，且导航状态、物品位置和手中持物必须同时维持。RobotWorld 将覆盖扩大到移动操作、行走、驾驶和飞行的仿真；当前高强度定量真机证据仍更集中在操控。 [HomeRobot](https://arxiv.org/html/2306.11565) · [BUMBLE](https://arxiv.org/abs/2410.06237) · [TAMPAgent](https://arxiv.org/html/2611.03584) · [[Papers/2610-RobotWorld]]

## 4. Datasets & Benchmarks

同一 Robot-Use 系统可以在局部操控、任务链和开放场景上分别评测。下表给出每类基准的可解释指标和主要边界。

| 资源 | 试验对象 | 主要读数 | 解读边界 |
|:--|:--|:--|:--|
| [[Papers/2610-RobotWorld\|RobotWorld]] | 84 项任务，5 个仿真领域 | 终态成功、错误轨迹、成本 | 每个模型—任务组合一个回合。Astra 16/84、Opus 5.5 13/84，至少一个模型成功的任务 21/84 |
| [[Papers/2611-RUIBench\|RUIBench]] | 机器人接口交叉试验，仿真与 FR3 真机 | 同任务接口差异、时间成本与 sim-to-real 变化 | 真机是 2 个 Agent、13 种接口、5 个任务与 5 种布局，总计 650 回合 |
| [[Papers/2611-RoboARCade\|RoboARCade]] | 22 项长程任务、3 种仿真本体 | 子任务 rubric、错误完成声明、资源 | 子任务平均进度与整任务成功率应分别看 |
| [[Papers/2611-JustRUA\|JustRUA / RoboDojo]] | 42 项仿真任务，固定主模型的受控研究 | 五维过程评分、成本与行为回放 | 29.7→50.3 是过程分数。111 回合中，高方差任务接受较多布局试验 |
| [RobotAgentBench](https://arxiv.org/html/2610.34649) | 50 个 real-to-sim 家居布局与真机匹配子集 | 原子、短程、长程和开放场景进度 | 真机是 AgiBot G1 的代表性场景，不覆盖全部 50 个布局 |
| [[Papers/2609-LIBERORecover\|LIBERO-RECOVER]] | 从策略仿真失败回合构造的起始状态 | 给定失败态后完成原目标的比例 | 与执行时自行识别失败、决定中断及修复分别测量 |
| [HomeRobot](https://arxiv.org/html/2306.11565) / [BEHAVIOR-1K](https://arxiv.org/abs/2403.09227) | 找物导航与移动操作 / 家居长程任务 | 组成技能、进度与整任务成功 | 观测、轨迹和重置可用性决定可奖励或可验收的阶段 |

对真机系统，建议报告首次成功率、给定固定重试预算后的成功率、任务完成所需的时间、人工干预、错误完成声明和物理失败类别。把推理、传感和设备动作分别计时，才能判断改进来自控制有效性、更多试错还是更高吞吐量。跨动作接口要同时固定相机、初态、动作可达性和独立终态验收。

RoboEscape 给每个 Isaac Sim 密室保存符号解，并要求参考控制器在仿真中走通，才让 agent 挑战同一关卡。这个设计能区分“存在可行解”和“模型能执行它”。固定正确计划，把抓取、按压和放置目标扰动 1 cm，参考控制器仍能逃出 21/34 次；扰动 2 cm 时只剩 3/34 次。该消融刻画的是执行容差。模型失败中分别有多少来自规划与定位，还需要对模型自己的轨迹做干预。[[Papers/2612-RoboEscape#Evidence Ledger|RoboEscape C1、C5]]

Robot Daily Exam 把 MuJoCo 里的同一工作场所连续运行十个工作日，每天重置物理场景与会话，保留 Agent 写下的笔记和脚本。餐厅与超市的 nav 模式中，只改变是否每晚清空工作区，Astra 与 DeepSeek V4.1 Flash 的物理评分分别相差 2.7 和 13.2 个百分点。工作区的收益随底座而变；这组对照检验同一组任务的跨日复用，迁移到新场所需要另测。[[Papers/2612-RobotDailyExam#Evidence Ledger|RDE C1–C4]]

动态扰动与延迟评测需要明示计时边界。Lento 在 40 项 LIBERO-Dynamic 任务中令目标以 0.03 m/s 持续漂移且推理期间物理仿真不暂停，开启 Observer 和中途停机后总成功率从 44.2 ± 2.9% 升至 49.2 ± 5.8%（Long 子集均为 33.3%）；在 Franka 人为干扰实验中，两组均成功 8/10，含云端网络传输的稳态动作延迟中位数由 2.03 s 降至 1.74 s，平均回合时长由 88.3 s 降至 78.9 s。[[Papers/2612-Lento#Evidence Ledger|Lento C6–C7]] StreamRUA 在静态消融中将首动计时限定在初始扫描结束后至首个改变状态的仿真步下发前：off thinking 下流式与阻塞首动均时分别为 290.9 与 295.3 ms，平均回合耗时 9.42 与 15.65 s（均成功 7/10）；切到 low thinking 后，平均回合耗时为 16.45 与 16.18 s（均成功 8/10）。是否计入初扫、预热、网络上传与机械制动，会直接改变延迟数字的可比性。[[Papers/2612-StreamRUA#Evidence Ledger|StreamRUA C7、C10]]

## 5. 失败模式与负证据

**仿真和真机可能排序相反。** RUIBench 的程序接口在仿真占优，在匹配真机任务上却低于逐次动作。AMP1 的真机表现也受相机标定、碰撞规划和工位结构约束。关掉控制器错误恢复后，AMP1 由 104/108 降至 94/108，说明错误处理本身也是系统能力的一部分。[[Papers/2611-RUIBench]] · [AMP1 §2A.2、Table S1](https://arxiv.org/html/2611.09892v4)

**Agent 可能在任务完成之前推进。** RoboARCade 统计，在各自 VIA 接口上，Astra 和 Opus 对已尝试子任务的错误成功声明分别为 24% 和 39%。现象包括提前结束或提前切换。LIBERO-RECOVER 发现恢复训练能改善从已知失败态开始的表现，标准初态下的总成功率变化没有一致方向。两条证据分别针对完成判定与恢复迁移。[[Papers/2611-RoboARCade#Evidence Ledger|C2]] · [[Papers/2609-LIBERORecover#Evidence Ledger|C1–C3]]

**更多接口、经验或推理的边际回报不稳定。** JustRUA 中部分示范和自动改进轨迹改变了动作行为，也增加了试验消耗。作者最终采用未保存经验的配置，报告未观察到稳定优于默认配置的证明。AMP1 的抓放辅助消融中，弱模型常受益，几个强模型反而下降。需要把每个额外组件的收益与配套成本一起测量。[[Papers/2611-JustRUA#Evidence Ledger|C3]] · [[Papers/2611-AMP1#Evidence Ledger|C2]]

**减少重规划或缩短耗时，不一定转化为更高的任务成功率。** StreamRUA 在 2.9 cm 漂移对照中按动作重定位参数，将累计队列失效从 22 次降至 0 次，但两组均成功 5/10；Spatial-Swap 中关闭 thinking 虽将换目标延迟压至 0.41 s，成功率从 7/10 回到 6/10。Lento 在 Franka 人为干扰中开启 Observer 与中途停机缩短了平均回合时长（88.3 s→78.9 s），两组成功次数同为 8/10，LIBERO-Dynamic 的 Long 子集也维持在 33.3%。执行期纠偏节省的时间与任务完成率需要分开报告。[[Papers/2612-StreamRUA#Evidence Ledger|StreamRUA C5–C6]] · [[Papers/2612-Lento#Evidence Ledger|Lento C6–C7]]

**到位与物体效果不必一致。** GroundedRUA 用独立仿真物体轨迹的离线审计发现，单臂抬举中 231/2128 个到位动作没有抬高物体，359/591 个未到位动作仍实现抬高。这一审计并非在线 Agent 的可用真值；诊断反馈是局部证据，仍须验证物体结果以及多个子目标是否同时成立。[[Papers/2612-GroundedRUA#Evidence Ledger|GroundedRUA C8–C11]]

## Key Evidence Matrix

状态表示证据在当前文献中的范围。原文核查确认实验设置和结果，跨论文复现另外判断。

| 结论 | 状态 | Evidence objects | Locator | 边界 |
|:--|:--|:--|:--|:--|
| 机器人的阶段进展与执行器交接可分别测量 | source-verified | [[Papers/2611-STAGE#Evidence Ledger\|C1–C3]] | §4.3 Table 2 | 固定 80 个 RoboCasa365 task–seed 对与物理动作预算；证据来自仿真。 |
| 通用 Agent 能以代码或动作直接驱动机器人 | 多篇独立研究支持 | [[Papers/2610-OpenRUA]]、[[Papers/2611-AMP1]] | OpenRUA §3，AMP1 v4 §2A.2、§4F | 依赖控制栈、接口和任务分布 |
| 仿真优胜的动作接口可能在真机丧失优势 | single-source | [[Papers/2611-RUIBench]] | C1–C3，§5.4、Table 5 | 作者实验的 FR3、任务和配置 |
| 丰富接口的收益有计算、时间和调试成本 | 多源现象 | [[Papers/2611-RoboARCade]]、[[Papers/2611-JustRUA]] | RoboARCade C1–C3，JustRUA C1–C3 | 过程分、任务分与真实耗时分别核算 |
| 感知接口和训练都可增强 RUA | 不同任务上的实证 | [[Papers/2609-RoboHarnessK1]]、[[Papers/2611-UniRobotAgent]]、[[Papers/2611-PEAR]]、[[Papers/2612-Lento#Evidence Ledger\|C2–C3、C8–C9]] | K1 §§4.5–4.7，Uni §§3–4，PEAR C1–C3，Lento Tables 3–4、8–9、11 | 视角和后训练条件异质；Lento 离线与闭环消融在代码长度与原语比例上未完全对齐 |
| 运行中监测与中途中断可缩短扰动响应或回合耗时，但未必提升任务成功率 | source-verified | [[Papers/2612-StreamRUA#Evidence Ledger\|C5–C6]]、[[Papers/2612-Lento#Evidence Ledger\|C4–C7]] | StreamRUA Table 3，Lento Tables 5–6、16 | StreamRUA 仅限仿真且每组 10 次；Lento 真机干扰 10 次、LIBERO-Dynamic Long 子集无变化 |
| 动作回执、物体效果及连续目标状态需要分别检查 | source-verified | [[Papers/2612-GroundedRUA#Evidence Ledger\|C5–C11]] · [[Papers/2612-WorldRUA#Evidence Ledger\|C1、C9]] | GroundedRUA Table 2–3；WorldRUA §3、Appendix C | 离线真值审计非在线检测准确率；几何预演也非物理安全认证。 |
| 同场景持续使用环境资产可减少重复观察或移动，未证明跨任务技能保持 | 多篇原文一致性核查 | [[Papers/2612-ContinualRUA#Evidence Ledger\|C1–C5、C8]] · [[Papers/2612-WorldRUA#Evidence Ledger\|C8]] · [[Papers/2612-GrimoDex#Evidence Ledger\|C5–C7、C9]] | ContinualRUA Tables 1–2；WorldRUA §5.3；GrimoDex §5 | 序列物理状态保留、同工作台或开发期重新探索；需另测 held-out 变体与旧技能重测。 |
| 通用跨本体真机执行与长期独立运行 | unknown | [[Papers/2610-RobotWorld]]、[[Papers/2611-AMP1]] | RobotWorld C1–C2，AMP1 v4 §4F | 多任务、多本体的广度与真机硬件对照尚未联合覆盖 |

## Key Takeaways

1. **先评估接口，再比较模型。** 机器人脚本、参数化技能、VLA 与直接动作可以共存。用同一观测、任务和控制栈改变接口，才能判断性能来自模型、先验技能，还是反馈更新频率。[[Papers/2611-RUIBench]] · [[Papers/2611-JustRUA]]
2. **任务验证与执行回执各自提供证据。** 运动到达和夹爪闭合可用于诊断，但应另验物体、布局或环境是否进入目标状态。记录误判完成与在线恢复率能暴露总成功率遗漏的失效。[[Papers/2611-RoboARCade]] · [[Papers/2609-LIBERORecover]]
3. **真机和仿真可以回答互补问题。** 仿真适合比较接口与策略的覆盖面，真机用于检查延迟、接触、标定和故障处理。最强证据来自共享任务和验收规则的配对。[[Papers/2610-RobotWorld]] · [[Papers/2611-RUIBench]]
4. **报告自主性的具体来源。** 给定人工技能库、写程序、使用预训练 VLA 和在仿真中后训练是四种不同资源。部署前为任务提供了什么，决定评测时“零样本”和“自适应”的含义。[[Papers/2610-OpenRUA]] · [[Papers/2611-PEAR]]

## Open Problems

**Observed Tension — 多细的动作接口才能兼顾成本与恢复。** 在同一模型、帧率、控制器和真机任务下，比较单次动作、带早停条件的动作块、可观察反馈的代码。随机注入可逆的遮挡或目标位移，记录重新观察后的首次有效修正和任务耗时。RUIBench 给出 sim/real 反转，JustRUA 给出受控仿真接口对照。[[Papers/2611-RUIBench]] · [[Papers/2611-JustRUA]]

**Observed Tension — 如何解决机器人报告成功但物理状态未达成。** 把同一组失败分别交给模型自判、独立传感 verifier、可计算的目标谓词，并固定重试和执行预算。分别测漏报、误报、检测时延和修复后的最终成功。RoboARCade 的误判完成与 PLanAR 的效果检查提供直接可对照的实验。[[Papers/2611-RoboARCade]] · [PLanAR §§3–4](https://arxiv.org/html/2602.01662v4)

**Observed Tension — 什么在换机器人后还能用。** 将技能级接口、ROS 2 接口和连续动作接口置于同一组机械臂和移动机器人任务中，保留目标语义而改变可达性、视角或夹持能力。分别报告工具调用协议迁移、新硬件首次成功、为新本体写适配的时间。最接近的证据来自 RobotWorld 的多本体仿真、OpenRUA 的原生接口和 PEAR 的真机迁移。[[Papers/2610-RobotWorld]] · [[Papers/2610-OpenRUA]] · [[Papers/2611-PEAR]]

**Observed Tension — 经验资产的价值与旧能力保持是否一致。** 把环境地图、当前任务历史、通用可执行技能分开保留及清除，控制初始物理状态和开发/推理预算，分别在同一工作台、新布局与学习后旧任务的未见实例中测量真实终态、耗时及以前成功的能力是否回退。ContinualRUA 与 WorldRUA 显示同场景状态复用的收益；GrimoDex 的硬件相关探索说明跨本体任务仍有额外适配成本。[[Papers/2612-ContinualRUA]] · [[Papers/2612-WorldRUA]] · [[Papers/2612-GrimoDex]]

## 核心论文索引

下表列出用于主要比较与证据分析的 17 篇论文。正文另链接领域综述、任务级前作和邻接研究。

| 主线 | 论文 |
|:--|:--|
| 规划、技能与代码 | [[Papers/2204-SayCan]] · [[Papers/2209-CodeAsPolicies]] · [[Papers/2510-GeminiRobotics15]] · [[Papers/2607-HarnessVLA]] |
| 直接 Robot-Use 与接口 | [[Papers/2609-ShowHarness]] · [[Papers/2610-OpenRUA]] · [[Papers/2611-AMP1]] · [[Papers/2611-RUIBench]] · [[Papers/2611-JustRUA]] · [[Papers/2612-StreamRUA]] |
| 感知增强与后训练 | [[Papers/2609-RoboHarnessK1]] · [[Papers/2611-UniRobotAgent]] · [[Papers/2611-PEAR]] · [[Papers/2612-Lento]] |
| 领域评测和失败模式 | [[Papers/2610-RobotWorld]] · [[Papers/2611-RoboARCade]] · [[Papers/2609-LIBERORecover]] |

## 调研日志

- **调研日期** 2026-11-25。
- **搜索入口** agent use robot、Robot-Use Agents、Agentic Robot Control、agent as policy。
- **文献计数** 6 篇既有笔记，9 篇新 digest。近作含预印本，数字按文中可定位版本解读。
- **留待检验** 匹配预算的异构真机迁移、长时间自主运行、在线失败与复原。可将接口与反馈证据纳入 EmbodiedAI Domain Map。
- **2026-12-25 增量刷新** 并入 [[Papers/2612-StreamRUA]] 与 [[Papers/2612-Lento]]（均为 `full-text` / `source-checked`），补充流式 DSL 提交前几何核对、单 cell 最小接口闭环 SFT、运动中视觉监测中断及动态扰动计时边界，同步更新 Key Evidence Matrix 与 `papers_analyzed`（24）。

- **2026-12-28 增量刷新** 整合 [[Papers/2612-GrimoDex]]、[[Papers/2612-ContinualRUA]]、[[Papers/2612-WorldRUA]]、[[Papers/2612-GroundedRUA]]：补充本体适配、持续空间记忆、几何预演与局部效果验证，增加待检验的旧技能保持边界；`papers_analyzed` 24→28，正文唯一论文链接 31→35（既有口径差额保留）。
