---
title: "GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents"
authors: ["Yuanshuai Li", "Yuping Yan", "Yunqi Zhao", "Jiaqi Cheng", "Bingxun Guo", "Yaochu Jin"]
institute: ["Westlake University"]
date_publish: "2026-12-24"
venue: "arXiv"
tags: [manipulation, embodied-reasoning, task-planning]
url: "https://arxiv.org/abs/2612.41331v1"
arxiv_id: "2612.41331"
doi: "10.48550/arXiv.2612.41331"
cite_key: li2026groundedrua
code:
rating: 5
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-27"
---

## Summary

GroundedRUA 将冻结 VLM 的高层规划与局部、确定性的物理检查及执行保护相结合：动作前确认可达性、动作后诊断偏差、恢复过程中保护已完成的物理成果。在 BEHAVIOR-1K 的 300 个 episode 上报告 70.7% 严格任务成功率；同模型 S20 消融的全系统与精简接口分别达到 75.0% 和 30.0%。它支持当前任务内闭环修复，并未研究跨 episode 的经验固化与自演化。

## Problem & Motivation

一个动作的控制器到位状态、实际物体效果和最终任务完成是三个不同概念。手到达预定坐标不一定意味着抓住物体；相反，手未精确到位也可能已经把物体拿起。移动双臂机器人不仅存在底盘、躯干和双臂之间的空间耦合，后续操作还可能破坏前面已经实现的物理结果。作者把长时程任务的关键瓶颈定义为在动作偏差频发时仍然能够**修复未实现的效果，并保留已实现的子目标**，而非追求每次动作完美执行。

## Method

### 从意图到持续进度的四层关系

§2.1 将每轮交互分解为物理意图、动作与控制器回执、实际物体效果、累积任务进度。该分解对应三类故障：动作前可达性不足、动作后状态信号与物理结果不一致，以及跨动作的已完成结果回退。冻结模型在自然语言任务和当前 RGB 观测、局部本体状态、动作反馈上选择动作；确定性执行接口提供物理证据和保护机制，而不替模型硬编码恢复方案。

### 1. 双向局部运动学与局部感知 (§2.2)

- **动作前（按需）**：经校准 RGB-D 数据与局部坐标投影获得目标几何信息；基于 URDF 的正向运动学校准及逆运动学检查，先尝试当前躯干姿态，再考虑躯干和手臂共同调整。可进行不推进仿真物理的 dry-run 查询。预览不等价于完整环境碰撞检测。
- **动作后（自动）**：未到位时使用动作前保存的局部状态重新做运动学分析，从而区分可达性不足、关节边界/耦合中止及可能存在的环境接触阻挡。最后一种是根据可达与无边界信号推断原因，而不是由触觉直接认证。
- **抓取丢失（自动）**：结合夹爪的指令开度与前后实测开度识别潜在滑脱，给模型返回检查提示；提示并非真实物体状态的绝对证明。模型可选择用腕部相机重新观察或调整动作。

### 2. 保持跨步任务进度 (§2.3)

单臂操作时维护另一臂的目标；移动底盘及调整躯干时保持原先的夹爪指令和有效姿态；控制层对持续阻塞和倾斜进行保护性停止；释放后仅在满足条件时执行退离。这些机制将局部恢复与前一阶段成果隔离，而不是在每个失败后重新完成整个任务。

### 3. 闭环调度 (§2.4; Algorithm 1; Appendix A.1)

模型根据新观测和回执进行推理，可先调用只读查询，再发出实体动作；控制器回传更新后的 RGB、局部状态与诊断，下轮继续。这是单次 episode 中维护交互上下文的过程。局部几何不是持久地图，系统不访问在线 evaluator 的物体真值或进度；跨机器人主要复用接口组织与物理计算逻辑，需重新接入机器人运动学、相机标定和运动原语。

## Key Results

### 完整 benchmark 与比较（§3.1–3.2, Table 1）

- Medium：GPT-6.2-Sol Medium，公开 instance 301，100 项任务。GroundedRUA 63/100，平均 Q=0.731；MobileRUA 此前报告 42/100、Q=0.549（非本论文新配对重跑）。两者模型、推理档位和公开实例相同，但系统整体不同，不能归因于单一 grounding 模块。
- Max：GPT-6.2-Sol Max，100 项任务 × instance 301/306/308，共 300 episode（seed 0）。212/300 严格完成（70.7%）、平均 Q=0.809。每题三个实例，86 道题至少成功一个，55 道三个均成功。失败 episode 追加一次独立 rollout 后为 234/300（78.0%）及 Q=0.872，91 道至少成功一个。Pass@2 是增加尝试预算，不表示首次尝试变强或从上一轮轨迹学习。
- 以任务官方 step budget 分五组，Max 每组 60 个 episode；Q1 到 Q5 的平均未完成单臂动作数从 6.7 增至 44.3，Pass@1 成功率仍处于 65.0%–76.7%，最长一组为 66.7%。这是组间描述性结果，不是控制住其他难度因素后的因果分析。
- Table 1 的其他系统来自各自报告的划分（包括训练式 policy 与不同基础模型）。GPT-Ada 60.8% 未给出具体实例，不应视作严谨同条件配对，更不可将 Max 三实例平均与 Medium 单实例混为同一分母。

### 同模型、同实例消融（§3.3, Table 2, Fig. 4–5, Appendix A.2）

| S20 配置 | SR | Mean Q | 停滞单臂到位动作（stalled arm reaches） | 持续阻塞 |
|:--|--:|--:|--:|--:|
| Minimal RGB，无 continuity | 6/20 (30%) | .595 | 2275 | 70 |
| Minimal RGB，有部分 continuity | 12/20 (60%) | .738 | 2367 | 0 |
| Minimal Local 3D，有部分 continuity | 11/20 (55%) | .719 | 1692 | 0 |
| 无 progress continuity | 10/20 (50%) | .743 | 789 | 27 |
| 无前后动作反馈 | 14/20 (70%) | .834 | 919 | 0 |
| Full GroundedRUA | 15/20 (75%) | .860 | 687 | 0 |

采用相同的 GPT-6.2-Sol Max、instance 301、seed 0。Full 相比 Minimal RGB 无 continuity 的组合消融，净增加 9 题，9 个仅 Full 成功、0 个仅 baseline 成功的任务，双侧 exact McNemar p=0.0039；请求数 10,145 vs 10,253，token 2.14B vs 2.18B（原文 token volume 配对检验 p=0.90）。S20 从依 baseline 轨迹的运动学限制、停滞、滑脱线索选出的 50 题机制覆盖池经固定乱序获得，且 pilot T26 被放在首位；不是所有任务的无条件随机抽样，也未提供多独立 seed 的消融。差异证明同条件下组合接口的收益，不证明模型本身或任一单模块独立带来 45 个百分点。

只取消前后动作反馈仍为 14/20，而作者进一步报告较大的机制覆盖集合中 Full 与该反馈消融为 32/49 与 29/49（称为 50-task set，但实际分母 49，正文未说明为何少一项）。可认为反馈对减少停滞、恢复方向有针对性帮助，但不能声称反馈单独带来组合消融的巨大增益。3D 与动作选项也不是完全同义，最简 3D 组仍缺前后反馈和 motion options。

### 执行机制与物体效果（§3.4, Table 3, Fig. 4c, Fig. 5b, Appendix A.2）

212 个成功 episode 中有 114 个（53.8%）发生至少十次未完成单臂动作。利用独立仿真物体轨迹的离线审计（不是 agent 在线使用的物体真值），对齐控制器回执与实际物体效果：

| 动作 | 到位却无预期效果 | 未到位仍实现效果 |
|:--|--:|--:|
| 单臂抬举 | 231/2128 (10.9%) | 359/591 (60.7%) |
| 双臂抬举 | 16/76 (21.1%) | 27/41 (65.9%) |
| 携物移动 | 80/1653 (4.8%) | 25/88 (28.4%) |
| 释放分离 | 179/605 (29.6%) | 127/206 (61.7%) |

单臂抬举以物体升高至少 4 cm 为基础指标；增加 30-step 持续约束后，仍有 40.4% 未到位的抬举实现持久效果。Appendix A.2 说明完整 native pose logs 的手坐标审计仅覆盖 299/300 episode，离线容器几何检查与官方终态条件的一致率为 98.3%。

抓取后八个动作内，达到手部目标、但没有抬起物体的样本中有 54/128（42.2%）触发邻近重抓；实际抬起物体的样本中只有 12/814（1.5%）触发；手未到位但物体已抬起则为 1/82（1.2%）。注意，这些是抓取后特定子集，和 Table 3 全部匹配动作分母不同，也不能排除不同情况难度、视觉信息等观察性混杂。

同样的 interaction history 下，对 120 个 stall points 与 58 个 grasp-warning points，按是否保留诊断信息各采五个 continuation（共 1780 个 probe），其中 80 个受阻停滞点保留诊断后改道意图比例由 18.0% 升至 23.5%，任务加权提升 6.41pp（p=.009）。这里只评估下一步意图，不是实际恢复成功或持久学习能力。

T56 instance 308 的插花失败示例说明同时性约束：四个物体目标曾分别达成，却从未同时成立，终局 Q=.25。原文同段另有空间关系回退与恢复统计，但 241 × 13.7% 约为 33，与同一段 42 个回退的分母不一致，可能存在不同事件计数口径、正文误植或未说明的筛选。暂不引用其回退及恢复比例为有效估计。

### 实机（§3.5, Fig. 7, Appendix B）

同一架构移植 Galaxea R1 Lite 和 Unitree G1-D；为降低实体系统延迟，R1 Lite 实机设置明确使用 GPT-6.3-Astra，仿真则为 GPT-6.2-Sol。实机呈现动作前调整、相机重观察、局部恢复与保护另一只手的具体轨迹，并非与仿真相同的模型或统一量化对照。其中一个真实连续流程执行 63 分钟 38 秒、289 次 tool calls，六项目标完成五项；花瓶侧躺且禁止移动，因此未完成插花目标。论文称公开视频已供展示，原文仅承诺后续开放完整轨迹、日志及评测脚本；不将承诺等同于代码和数据已发布。

## Evidence Ledger

以下均为 arXiv v1 全文的中文归纳或数值摘录，不是独立复现；独立核查者于 2026-12-27 对照 v1 全文确认 12/12 项证据边界，C11 仅确认原文统计不一致，不支持其比例。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 冻结模型决定动作/恢复，物理接口根据局部观测进行查询、自动诊断与连续性保护；不进行跨 episode 自演化 | mechanism / scope | §1, §2.1–2.4 Algorithm 1, §4 | 作者明示无跨 episode 自演化；三组件职责分离 | source-verified |
| C2 | Medium 与 MobileRUA 在同模型档位、instance 301 分别 63/100、42/100；其他 Table 1 系统不严格配对 | comparison | §3.1–3.2 Table 1 | 63.0% vs 42.0%；Q .731 vs .549 | source-verified |
| C3 | Max 212/300；Pass@2 234/300；Pass@1 时 86 题、追加独立重试后 91 题至少一个实例成功；重试独立 | benchmark-setting / numerical | §3.2, Table 1 | 三实例 100 题；单尝试 70.7%，加一次独立重试 78.0% | source-verified |
| C4 | 任务跨度分组的未完成动作数 6.7→44.3，严格成功率范围 65.0%–76.7% | numerical | §3.2, Fig. 3 | 五分组；最长组成功率 66.7% | source-verified |
| C5 | S20 全系统 vs 最简 RGB 无连续性 15/20 vs 6/20；Full-only 9 vs 0；token 2.14B vs 2.18B；p=.0039 | causal comparison / numerical | §3.3, Table 2, Appendix A.2 | 配对同模型、同实例、同 seed；池按故障机理线索抽取，pilot 首位 | source-verified |
| C6 | 单独移除前后动作反馈为 14/20；更大集合报告 32/49 vs 29/49；连续性、动作 grounding 主要压制不同故障 | numerical / mechanism | §3.3, Table 2; feedback and local 3D perception | Table 2 六种配置及 49 个比较样本 | source-verified |
| C7 | 成功 episode 中 114/212 存在至少十次未完成单臂动作 | numerical | §3.4, Fig. 5b | 53.8%；并非所有 300 episode 分母 | source-verified |
| C8 | 单臂到位未抬举 231/2128，未到位但抬举 359/591；更严格 30-step persistence 下未到位仍抬举 40.4% | numerical / measurement | §3.4, Table 3; Appendix A.2 | 独立仿真物体轨迹审计；非 agent 在线特权信息 | source-verified |
| C9 | 重抓观察子集 54/128、12/814、1/82；与 Table 3 分母不同 | numerical | §3.4, Fig. 4c | 八次物理动作内的重抓比例分别约 42.2%、1.5%、1.2% | source-verified |
| C10 | 固定上下文探针 1780 次；受阻点改道意图 18.0→23.5%，任务加权 +6.41pp，p=.009 | numerical / scope | §3.4, fixed-context decision probes | 下一步 continuation 意图，不是恢复结果 | source-verified |
| C11 | T56 instance 308 的四个目标没有同时满足；Q=.25；同段回退统计分母含混 | numerical / contradiction boundary | §3.4, effect-aligned recovery | 241 × 13.7% ≈ 33，而随后提及 42 regressions；不作为确证结果 | source-verified |
| C12 | 实机与仿真 backbone 不同，真实连续运行 63m38s、289 tool calls、5/6 项完成 | scope / numerical | §3.5, Fig. 7; Appendix B.3 | 实机 Astra；单次连续流程中的插花未完成 | source-verified |

## Strengths & Weaknesses

**优点**

- 问题定义明确：区别动作执行、物体效果、长期 conjunction of predicates；错误的物理语义不能仅靠检查一条 controller boolean 解决。
- 最有价值的是在冻结模型下对执行接口做同条件消融，并展示任务成功率之外的过程证据和双向不一致；相比只汇报成功率更有诊断价值。
- 闭环诊断和连续性保护职责互补，可将恢复的粒度由整任务降低到具体缺失的物体效果。

**局限**

- S20 是由机制覆盖池抽样且固定 pilot 优先；单实例、单 seed。组合消融不能拆成三个模块的独立因果份额，前后动作反馈单独收益尤其需要更多独立重复。
- 仿真回执与真实物体效果不一致的分析基于离线物体轨迹。系统真正在线访问的是局部观测和推断，不是离线 audit 的特权真值；触发诊断本身不能证明其导致最终恢复。
- 固定历史 probe 只测下一步模型选择；观察到重抓也不是对“重抓导致成功”的干预验证。
- 仿真依赖校准 URDF 和 RGB-D，实机加入了硬件专用检查，且 backbone 变化。真实运行案例尚不足以估计总体成功率或在不同机器人上的统一泛化性能；串行推理速度也限制部署。
- 论文明确排除跨 episode 自演化；Pass@2、单 episode 的局部恢复与同架构移植都不能替代跨任务技能存储、复用、修订和保持的实验证据。

## Mind Map

```mermaid
mindmap
  root((GroundedRUA))
    Problem
      Arrival status is not object effect
      Action coupling and regressions
    Method
      Local geometry and feasibility query
      Retrospective diagnosis
      Grasp cue and continuity safeguards
      Frozen model plans closed loop
    Results
      212 of 300 Max
      S20 paired 15 vs 6
      Effect mismatch audit
      Real robot traces
```

## Notes

将这一工作作为 **Robot-Use Agent 闭环 baseline** 更合适。后续研究若面向自演化，应分别验证新诊断知识是否进入经验库、何时被新任务实际调用、调用是否产生超过无经验/同预算重试的净效果，以及旧技能在后续学习后的保持，不能把普通 recovery 包装为跨任务自演化。论文的到位/真实效果双向不一致，为设计“技能执行的效果核验”提供了上游证据：核验的是效果而不仅是返回状态；这是可借鉴的设计原则，并非论文已验证持续学习的结论。

Source: [arXiv v1 full text](https://arxiv.org/html/2612.41331v1) · [arXiv abstract and metadata](https://arxiv.org/abs/2612.41331v1)
