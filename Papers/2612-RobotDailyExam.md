---
title: "Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work"
authors: ["Jiaji Deng", "Hao Chen", "Yue Wu", "Zhaoyang Liu", "Bolin Ding"]
institute: ["Alibaba Token Foundry", "Tencent", "UCAS"]
date_publish: "2026-12-09"
venue: "arXiv"
tags: [mobile-manipulation, embodied-reasoning, task-planning]
url: "https://arxiv.org/abs/2612.15352"
arxiv_id: "2612.15352"
doi: ""
cite_key: deng2026robot
code: "https://github.com/tapeo-ai/robot-daily-exam"
rating: 4
content_scope: "full-text"
verification_status: source-checked
date_added: "2026-12-11"
---

## Summary

Robot Daily Exam 让机器人在相同的仿真工作场所连续做十天同一组任务，早晨重置场景和会话，允许留下工作笔记与控制代码。餐厅和超市的受控实验中，保留工作区相对每晚清空，使 GPT-6.2 Astra 和 DeepSeek V4.1 Flash 的物理评分分别提高 2.7 和 13.2 个百分点。两个增益都对应提供导航与末端位姿控制的 nav 模式。〔C1、C4〕

## Problem & Motivation

协助用户把物品送到指定位置，有时要先问清放置习惯，试一次才发现物品难以抓稳。连续做这类工作时，机器人可能学会了约束，也可能只是学会了怎样回答询问。实验分别保存交互反馈与独立的物理评分，让后续评测能区分两者。[§§3.2、3.5](https://arxiv.org/html/2612.15352v1#S3)

## Method

六种 MuJoCo 工作环境共用模拟的 Galaxea R1 Pro 双臂移动机器人。模拟用户有个人偏好与工作日程，部分信息可询问，有些约束要在操作中发现。Agent 在每天的新会话中能读取自己保存的笔记与 Python 脚本，模拟用户也保留此前交互的记忆。每天由隔离的程序读取全局物理状态，检查所在场所的 10–12 个评分单元；六个场所合计 66 个。〔C1、C2〕

八个模型均用 Codex。motors 模式只提供相机等传感输入、带漂移的里程计和底层控制，nav 模式额外提供定位、避障导航及末端位姿控制。每个工作场所先取十日均分，再等权平均六个场所。前五日与后五日的差值描述同一组任务随工作日的变化。〔C1–C3〕

## Key Results

| 对照 | 作者报告的结果 |
|:--|:--|
| 接口与日期 | Astra 和 Sol 的 motors 总体物理评分分别为 31.7%、31.5%，后五日分别较前五日高 5.7、2.2 个百分点。nav 总体评分分别为 44.1%、36.0%。〔C3〕 |
| 跨日保留工作区 | 仅在两场所、两模型的 nav 实验中，保留相对清空工作区让 Astra 提高 2.7 个百分点，DeepSeek V4.1 Flash 提高 13.2 个百分点。〔C4〕 |
| 模拟用户能否代为验收 | 960 个工作日中，用户模拟器的验收率有 314 天高于按物理状态得到的子任务完成率，96 天低于，平均绝对差为 6.2 个百分点。〔C5〕 |

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | MuJoCo 仿真 Galaxea R1 Pro；六个工作场所各做十天，每天重复相同十项子任务，早晨重置物理场景和对话，Agent保存的笔记、代码与模拟用户的记忆跨天保留。 | benchmark-setting | §§3.1,3.4–3.5,7, Table 2 | MuJoCo 中使用 Galaxea R1 Pro，六场所分别运行十天，每天安排相同十项子任务。每天重置物理场景并开启无历史对话，代理保存的工作区笔记和脚本、模拟用户对机器人行为的记忆均保留。 | source-verified |
| C2 | nav 提供定位、避障导航和末端位姿控制；motors 由 Agent 自行实现相应控制。正式评分独立检查六场所共66个评分单元的物理状态，按场所等权汇总十天均分；八模型用同一 Codex harness。 | benchmark-setting | §§3.3–3.5, §4, Table 2 | nav 提供定位、避障导航与末端位姿控制；motors 移除相应封装。独立验证器按当天该场所的物理评分单元给分，六场所合计 66 个，Overall 等权平均各场所十天均分。八模型使用同一 Codex harness。 | source-verified |
| C3 | motors 下 Astra、Sol 总体物理分 31.7%、31.5%，各自后五日比前五日高5.7、2.2个百分点；nav 的总体分为44.1%、36.0%。 | comparison | §5, Table 3 | motors 模式 GPT-6.2 Astra/Sol 的六场所等权分 31.7%/31.5%，后五天与前五天的差是 +5.7/+2.2 个百分点；nav 模式总体分别为 44.1%/36.0%。 | source-verified |
| C4 | 只在餐厅和超市、nav 模式，对两模型对比保留与每晚清空工作区。保留时 Astra 平均物理分高2.7个百分点，DeepSeek V4.1 Flash 高13.2个百分点。 | comparison | §4, §6.1, Fig.5 | 在 Restaurant 和 Supermarket 的 nav 模式，和每晚重置工作区相比，保留工作区使两场所平均物理分在 Astra 上高 2.7 个百分点、DeepSeek V4.1 Flash 上高 13.2 个百分点。 | source-verified |
| C5 | 960个主评测工作日比较用户模拟器验收率和物理子任务完成率，410天有差异、314天前者较高、96天较低，平均绝对差6.2个百分点。 | comparison | §6.3, App.B Table 7 combined | 主评测 8 模型×2 模式×6 场所×10 天共 960 天，其中 410 天用户验收率与物理子任务完成率不同，314 天用户较高、96 天较低；全体工作日平均绝对差为 6.2 个百分点。 | source-verified |

## Strengths & Weaknesses

工作区重置对照能检验同一模型把昨天的资料带到今天是否受益。两组每天都回到同一场所、处理同一批子任务，所以该比较对重复工作的经验复用最有说服力。要进一步判断新工作场所能否获益，还要固定预算检验未见位置或变更规则，并分别移除笔记与控制脚本。真机的传感误差、人员行为和场景重置成本也需要单独评估。[§§6.1、7](https://arxiv.org/html/2612.15352v1#S6.SS1)

## Mind Map

```mermaid
mindmap
  root((Robot Daily Exam))
    工作环境
      相同场所的重复任务
      模拟用户提供反馈
    对照
      两类控制接口
      保留或清空工作区
    结果
      成绩按物理状态核验
      两模型的记忆收益不同
```

## Notes

[[Papers/2612-RoboEscape]] 用一次执行的终态检查任务是否完成。Robot Daily Exam 增加了跨日复用与用户验收的对照。对照 [[Papers/2612-LevelsOfEmbodiedIntelligence]]，能进一步区分同任务重复练习和部署后处理新工作的能力。
