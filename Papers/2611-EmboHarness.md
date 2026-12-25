---
title: "Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness"
authors: ["Xiao-Ming Wu", "Kang Liao", "Yuexiao Ma", "Taolin Zhang", "Mingqian Zhou", "Nuo Chen", "Ziming Li", "Yihang Luo", "Rui Li", "Zhonghua Wu", "Tianyu Xie", "Xiawu Zheng", "Zhongang Cai", "Zhi Hou", "Chen Change Loy"]
institute: ["S-Lab, Nanyang Technological University", "ACE Robotics", "SenseTime Research", "Xiamen University", "Lenovo Robotics Lab", "University of Connecticut"]
date_publish: 2026-11-23
venue: arXiv
tags: [manipulation, embodied-reasoning, task-planning]
url: "https://arxiv.org/abs/2611.31201"
arxiv_id: "2611.31201"
doi:
cite_key: wu2026embo
code: "https://github.com/DravenALG/Embo-Harness"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: 2026-11-26
---
## Summary

Embo-Harness 把 GPT-6-Astra 放进闭环，让它直接产生操作动作，并用渐进式单因素实验比较 prompting、planning、action execution 和 tool use。RoboLab-120 全量 SR 为 83.3%、Score 为 89.2，比 SenseNova-RoboRSI 的 57.1 / 69.9 高 26.2 个百分点和 19.3；真机四任务 zero-shot 为 15/20，与仿真分开计。显式 joint 和逐帧轨迹低于 IK 或插值，直接预测 EEF 终点只比短程 EEF absolute 高 5.0 个百分点；论文把主要能力记到空间目标估计，并写明差距也可能来自动作接口和数值生成。

## Problem & Motivation

Frontier model 已经能在闭环里自己出机器人动作，但已有系统主要在展示或改进某一个 harness。SenseNova-RoboRSI 用既有数据和测试时 rollout 做 recursive self-improvement，GPT-as-Policy 则在刻画模型的原生操作能力。两边都没有拆开：增益来自哪些接口选择，以及一个通用模型为什么能超过专门的 VLA 和 WAM。

作者把现有 harness 分成三类。Tool/code-as-policy 用多模态模型做高层规划，执行交给预定义工具或生成代码。Model-as-policy 把动作交给专门学出来的 policy。Frontier-model-as-policy 由 frontier model 自己感知、规划和出动作。Embo-Harness 只研究第三类，一次改一个因素，再把该阶段更好的选择带到下一步。

## Method

起点对齐 π0.5 的用法，但模型换成 GPT-6-Astra medium、goal mode：absolute joint、chunk 15、只给任务指令和 224×126 的双视角。协议写明每阶段只改一个因素，其余保持不动，再携带该阶段的最好配置。Table 1 因此不是对同一个最终系统做析因。早期的动作格式比较发生在低分辨率、medium effort 上，不能和后面的高分辨率或 VLA refinement 行直接相减。

Action execution 比较四种格式（joint / EEF，absolute / delta）、chunk 4/8/15/30，以及同步和异步。EEF 目标经 IK 转成关节指令。异步要求模型在当前 chunk 跑完前预测未来状态；正文写模型做不到这一点，后续实验不再用异步。Planning 比较 GPT-6-Astra 的 medium / high / xhigh，以及 GPT-6.1-Sol、GPT-6.1-Terra 的 medium；另比较 goal model 边做边规划，与额外一次 plan-mode 子任务分解。Context 实验去掉历史视觉，但表里没有给出该行的 SR。Prompting 用 recursive self-improvement 从失败里抽出 12 条去掉任务细节的 reminder，并比较双视角和仅第三视角，以及 224×126、320×180、640×360。

Tool 有两层。Short multi-action sequence 允许一次输出多步动作、中间不看新观测；正文归纳出接近—抓住—撤回、放下—松开—退出、以及重复先前序列这三种用法。Policy integration 比较三件事：只由 frontier model 出动作，逐步决定是否把执行交给 VLA，以及由 VLA 提案、再由 frontier model 修改后执行。正文没有点名被接入的具体 VLA，也没有把 refinement 的增益写成某个已命名 checkpoint 的结果。

Fig. 4 的 recipe 是：GPT-6-Astra xhigh，高分辨率观测，短的固定长度 absolute EEF chunk，加上 short multi-action sequence 和 VLA refinement。固定长度里 chunk 8 的 SR 最高，按携带协议会留在后续配置里；全量表没有把 chunk 长度再单独报一次。

评测协议要分开读。仿真是 NVIDIA Isaac Lab 上的 RoboLab-120，120 个桌面任务，覆盖 visual、relational、procedural reasoning；机器人是 DROID 配置的 7-DoF Franka Panda、Robotiq 2F-85 和 ZED。方法 out of the box，不做 task-specific fine-tuning。SR 是完成 episode 的比例，Score 是每集完成子任务比例的平均。探索子集是其中 20 个任务、每任务 3 次。真机是 Franka Research 3、同一款夹爪、腕部 ZED Mini 和外置 ZED 2，四项任务为叠方块、把水果放进篮子、打开玩具水槽龙头、把花插入花瓶。真机每项 5 次，zero-shot，没有 task-specific memory 或 hints。Table 6 的厘米误差是另一次位置估计，不是上述任何一种成功率。

## Key Results

全量仿真、20 任务探索、真机和位置估计是四套数字。Table 1 里 640×360 那一行也是 SR 83.3，但 Score 是 86.7，而且发生在加上 action sequence 和 VLA refinement 之前；全量 Score 是 89.2。子集终点的 refine policy models 是 96.7 / 96.7。这三个格子不能互换。Table 2 没有报告 trial 次数。

Table 2，RoboLab-120 全量。FLUX 3 Action 和 Cosmos3-Edge-Policy 的 Score 原文为 “–”。

| Policy | Type | SR (%) | Score |
|:--|:--|--:|--:|
| Embo-Harness | Agentic | 83.3 | 89.2 |
| SenseNova-RoboRSI | Agentic | 57.1 | 69.9 |
| FLUX 3 Action | WAM | 42.9 | – |
| Atomic-WAM | VLM+WAM | 39.6 | 55.5 |
| Cosmos3-Nano-Policy | WAM | 36.8 | 51.9 |
| VoLo | Agentic | 28.2 | 44.1 |
| π0.5 | VLA | 28.0 | 43.4 |
| DreamZero | WAM | 25.7 | 39.8 |
| Cosmos3-Edge-Policy | WAM | 22.9 | – |
| π0-FAST | VLA | 15.5 | 26.9 |
| GR00T N1.6 | VLA | 7.2 | 17.1 |
| π0 | VLA | 5.0 | 12.2 |
| paligemma-binning | VLA | 3.4 | 9.9 |

论文写明高于表中所有给出指标的方法。并发的 AMP1 也报了强结果，但使用外部高精度深度估计，作者因此不做直接比较。

真机 Table 3 不是仿真 SR。Embo-Harness 为 block stacking 5/5、fruit packing 5/5、dish washing 2/5、flower arranging 3/5，正文和摘要合计 15/20。同一张表的 baseline 是 4/5、3/5、0/5、0/5，四格相加为 7/20；这个 baseline 是作者自己的起始设置，不是 π0.5。剩下的失败主要在小龙头和倾斜腕部视角下看不清的瓶口。

20 任务、每任务 3 次的携带实验里，和本阶段对照有关的格子如下。动作格式的 SR 接近：joint absolute 43.3（13.6 min）、joint delta 48.3（12.1 min）、EEF absolute 43.3（8.6 min）、EEF delta 45.0（9.0 min）。正文写四种格式成功率相当，joint 更慢；模型直接写出关节值的情况大约只有 30%，其余常常是写代码调用 IK。固定 chunk 的 SR 为 4/8/15/30 对应 40.0 / 58.3 / 43.3 / 21.7。同步 58.3，异步 51.7（Score 53.6，12.5 min）。GPT-6-Astra medium / high / xhigh 为 58.3 / 51.7 / 65.0，medium 高于 high；GPT-6.1-Sol medium 40.0，GPT-6.1-Terra medium 38.3。Implicit planning 65.0，explicit planning 61.7（Score 65.0，16.5 min）。System prompt only 65.0，加上 reminder 为 60.0（Score 60.3，15.3 min）。双视角 65.0，只有第三视角 30.0（Score 36.4）。分辨率 224×126、320×180、640×360 为 65.0 / 71.7 / 83.3，Score 69.2 / 73.6 / 86.7，时间 13.9 / 13.4 / 14.6 min。

Tool 块仍是这 20 个任务。一次一个动作为 83.3；允许 action sequence 后为 90.0 / 90.0，10.5 min。这种序列大约出现在 30% 的情况里，平均每次 3 个动作。此后 frontier model only 为 90.0 / 90.0；select policy models 降到 58.3 / 62.2，但只要 4.4 min；refine policy models 为 96.7 / 96.7，14.8 min。正文的解释是模型判断不好 VLA 何时可靠，倾向于把大部分动作交出去。作者没有排除另一种 selection：先给模型看 VLA 的成败，或给一个置信度，再决定是否委托。

去掉历史视觉后，正文写执行时间下降、性能相近，但 KV-cache 命中率从超过 95% 降到大约 25%，未缓存 token 增加 7–8 倍。Table 1 该格没有 SR，只写 8× token cost（重新生成 KV-cache）。下一行 system prompt only 仍是 65.0，与 full context 相同。

Table 7 把位移对 chunk 8 归一化。固定 chunk 4/8/15/30 的相对位移是 1.01×、1.00×、0.95×、1.10×，自适应 chunk 的总体 SR 只有 15.0、总体位移 0.96×。模型并没有按执行视野稳定地拉长或缩短目标位移。

低层动作和空间估计又是另外的探针，仍然是 20 个任务。Table 4 每任务 3 次。关掉 IK/FK 后，direct joint absolute 为 20.0（−23.3）/ 27.2（−25.0），对照 43.3 / 52.2；direct joint delta 为 16.7（−31.6）/ 26.6（−27.2），对照 48.3 / 53.8。要求逐帧生成时，direct chunk 8 为 40.0（−18.3）/ 43.6（−24.7），对照 chunk 8 的 58.3 / 68.3；direct chunk 15 为 33.3（−10.0）/ 36.7（−15.2），对照 43.3 / 51.9。Table 5 里 EEF destination 为 50.0（+5.0）/ 55.0（+3.1），EEF absolute 为 43.3 / 51.9，EEF delta 为 45.0 / 51.4。正文把 destination 的优势写成 slightly higher。

Table 6 是 20 个任务、每任务 1 次的三维位置误差，单位是厘米，不是操作 SR。medium effort 的平均误差 14.10 cm；xhigh 与 640×360 都是平均 9.07、中位 7.04、≤5 cm 占 28.1%。先靠近再估计为 7.15 / 5.48 / 48.4%。短程动作下失败抓取的 gripper-to-target 误差是平均 11.04、中位 8.39、≤5 cm 占 17.2%。论文说的是量级相近，不是同一次试验里的配对误差。

Fig. 6 比较的是轨迹分布，不是成功率：RoboLab 120 个任务、10 次运行。GPT Harness 与 π0.5 的中位平移速度为 0.0475 对 0.0398 m/s，角速度 0.0109 对 0.0938 rad/s，jerk 0.0735 对 2.1 m/s³。正文写这些差别也可能来自两边的执行策略。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | RoboLab-120 全量上 Embo-Harness 的 SR 为 83.3%，Score 为 89.2 | number | Table 2; §3.6.1 | "achieves an SR of 83.3% and a Score of 89.2" | source-verified |
| C2 | SenseNova-RoboRSI 为 SR 57.1、Score 69.9；论文写 SR 高 26.2 个百分点、Score 高 19.3 | comparison | Table 2; §3.6.1 | "improves SR by 26.2 percentage points and Score by 19.3" | source-verified |
| C3 | Table 2 其余行为 VoLo 28.2/44.1，FLUX 3 Action 42.9/–，Atomic-WAM 39.6/55.5，Cosmos3-Nano-Policy 36.8/51.9，π0.5 28.0/43.4，DreamZero 25.7/39.8，Cosmos3-Edge-Policy 22.9/–，π0-FAST 15.5/26.9，GR00T N1.6 7.2/17.1，π0 5.0/12.2，paligemma-binning 3.4/9.9；类型与表中 Agentic、WAM、VLM+WAM、VLA 一致 | number | Table 2 | "FLUX 3 Action \| WAM \| 42.9 \| –" | source-verified |
| C4 | 真机 zero-shot、无 task-specific memory 或 hints：Embo-Harness 为 5/5、5/5、2/5、3/5，合计 15/20；表内 baseline 为 4/5、3/5、0/5、0/5。这不是仿真 SR | number | Table 3; abstract; §3.6.2 | "5/5 successes in both block stacking and fruit packing, 2/5 in dish washing, and 3/5" | source-verified |
| C5 | Table 1 是 RoboLab 的 20 个任务、每任务 3 次，不是全量 120 任务；refine policy models 为 96.7 / 96.7，与全量 83.3 不是同一个格子 | benchmark-setting | Table 1; §3 | "RoboLab (20 tasks, 3 runs)"; "refine policy models \| 96.7 \| 96.7" | source-verified |
| C6 | 分辨率块：224×126 为 65.0 / 69.2 / 13.9 min，320×180 为 71.7 / 73.6 / 13.4 min，640×360 为 83.3 / 86.7 / 14.6 min | number | Table 1 | "640 × 360 \| 83.3 \| 86.7 \| 14.6" | source-verified |
| C7 | 视角块：two views SR 65.0，single view SR 30.0、Score 36.4 | comparison | Table 1 | "two views \| 65.0"; "single view \| 30.0 \| 36.4" | source-verified |
| C8 | Implicit planning SR 65.0；explicit planning 61.7 / 65.0 / 16.5 min。System prompt only SR 65.0；notice reminder 60.0 / 60.3 / 15.3 min | comparison | Table 1 | "explicit planning \| 61.7 \| 65.0 \| 16.5" | source-verified |
| C9 | 同步 SR 58.3，异步 51.7 / 53.6 / 12.5 min。GPT-6-Astra medium / high / xhigh 为 58.3 / 51.7 / 65.0，medium 高于 high。GPT-6.1-Sol medium 40.0，GPT-6.1-Terra medium 38.3 | comparison | Table 1; §3.2 | "medium reasoning effort outperforms high" | source-verified |
| C10 | 动作格式 SR：joint absolute 43.3、joint delta 48.3、EEF absolute 43.3、EEF delta 45.0；时间 13.6、12.1、8.6、9.0 min。正文称成功率相当、joint 更慢，且大约只有 30% 的情况直接生成关节值 | comparison | Table 1; §3.1 | "directly generating them in only approximately 30% of cases" | source-verified |
| C11 | 固定 chunk SR：4/8/15/30 为 40.0 / 58.3 / 43.3 / 21.7。Table 7 自适应总体 SR 15.0、位移 0.96×；固定 chunk 相对位移 1.01×、1.00×、0.95×、1.10× | number | Table 7; Table 1 | "overall \| 15.0 \| 0.96×"; "chunk 4 \| 40.0 \| 1.01×" | source-verified |
| C12 | Table 4，20 任务 3 次：IK/FK joint absolute 43.3/52.2，direct 20.0（−23.3）/27.2（−25.0）；joint delta 48.3/53.8，direct 16.7（−31.6）/26.6（−27.2）；chunk 8 58.3/68.3，direct chunk 8 40.0（−18.3）/43.6（−24.7）；chunk 15 43.3/51.9，direct chunk 15 33.3（−10.0）/36.7（−15.2） | comparison | Table 4 | "directly joint absolute \| 20.0 (-23.3) \| 27.2 (-25.0)" | source-verified |
| C13 | Table 5：EEF absolute 43.3/51.9，EEF delta 45.0/51.4，EEF destination 50.0（+5.0）/55.0（+3.1）。正文称为 slightly higher | comparison | Table 5; §4.2 | "EEF destination \| 50.0 (+5.0) \| 55.0 (+3.1)" | source-verified |
| C14 | Table 6 是 20 任务、1 次的位置误差，不是操作 SR。medium 平均 14.10 cm；xhigh 与 640×360 均为 9.07 / 7.04 / 28.1%；moving closer 为 7.15 / 5.48 / 48.4%；失败抓取 gripper-to-target 为 11.04 / 8.39 / 17.2% | number | Table 6 | "grasp position error \| 11.04 \| 8.39 \| 17.2" | source-verified |
| C15 | 20 任务 tool 块：一次一个动作 SR 83.3；action sequence 90.0/90.0，10.5 min；frontier model only 90.0/90.0；select policy models 58.3/62.2，4.4 min；refine 96.7/96.7，14.8 min。序列约用于 30% 的情况，平均 3 个动作 | number | Table 1; §3.4 | "used in approximately 30% of cases, with an average of three actions" | source-verified |
| C16 | 去掉历史视觉后，KV-cache 命中率从超过 95% 降到约 25%，未缓存 token 增加 7–8 倍。Table 1 该格没有 SR，只记 8× token cost | number | §3.2; Table 1 | "from over 95% to approximately 25%" | source-verified |
| C17 | 仿真为 Isaac Lab 上 RoboLab-120、DROID 配置的 7-DoF Franka Panda、Robotiq 2F-85 和 ZED，out of the box、无 task-specific fine-tuning。真机为 Franka Research 3、同一夹爪、腕部 ZED Mini、外置 ZED 2；任务是叠方块、装水果、开玩具水龙头、插花 | benchmark-setting | §3.6; Fig. 5; §6 | "7-DoF Franka Panda arm equipped with a Robotiq 2F-85 gripper and ZED camera" | source-verified |
| C18 | Fig. 6 是 120 任务、10 次运行的轨迹统计，不是 SR。中位平移速度 0.0475 对 0.0398 m/s，角速度 0.0109 对 0.0938 rad/s，jerk 0.0735 对 2.1 m/s³。正文写差异也可能来自执行策略 | number | Fig. 6; §7 | "0.0475 and 0.0398 m/s"; "0.0735 vs. 2.1 m/s³" | source-verified |
| C19 | AMP1 使用外部高精度深度估计，论文因此不做直接比较 | comparison | §3.6.1 | "external high-accuracy depth estimator makes the evaluation settings different, precluding a direct comparison" | source-verified |
| C20 | §4.3 写模型更适合推断任务相关的空间目标，而不是低层动作；同时写明这不表示低层动作数据不必要，差距也可能来自动作接口和数值生成。真机失败集中在精定位，例子在 §3.6.2，不在 §4.3 | causal-mechanism | §4.3; §3.6.2 | "limitations in action interfaces and numerical generation" | source-verified |
| C21 | 论文 HTML 给出项目页 https://dravenalg.github.io/projects/Embo-Harness/ 。代码库 https://github.com/DravenALG/Embo-Harness 在该项目页上，不在论文 HTML 里 | license-code | paper project link; project page | "https://dravenalg.github.io/projects/Embo-Harness/" | source-verified |

## Strengths & Weaknesses

这篇文章有用的地方是协议本身：从同一个起点往前携带，而不是只报一个调好的系统。Explicit plan 和失败 reminder 没有带来增益，VLA selection 明显变差，这些负结果比最终 83.3 更有信息。低层动作探针也把“模型能生成 joint”和“要求它生成 joint 是否有帮助”拆开了。

几个数字不能按摘要的口气合并。动作格式块里 joint delta 的 SR 是 48.3，高于两个 EEF 行；引言说 end-effector 比 joint 更有效，表里的成功率并不支持这一点，支持的是 joint 更慢，以及关掉 IK 之后 SR 掉到 20.0 和 16.7。EEF destination 只高 5.0 个百分点，正文自己用了 slightly higher。空间误差是 1 次运行的厘米数，和失败抓取的 11.04 cm 只是量级对照。96.7 是 20 任务终点，全量是 83.3 / 89.2；Table 1 里另一个 83.3 的 Score 是 86.7。真机每项只有 5 次，baseline 也不是表 2 里的 VLA。

选择实验还留着一个洞：作者承认，若给模型看过 VLA 的成败或置信度，selection 仍可能成立，而 refinement 每阶段要 14.8 min，selection 只要 4.4 min。全量比较没有报告 trial 次数，也没有把 AMP1 放进同一观测条件。结论依赖当前这代 frontier model；夹爪桌面操作不能外推到灵巧手、locomotion 或触觉。机构在作者块里按组给出，HTML 没有逐人对应单位。

## Mind Map

```mermaid
mindmap
  root((EmboHarness))
    Problem
      只展示单个 harness
      接口选择未拆开
      低层动作还是空间目标
    Method
      单因素携带
      absolute EEF 与短 chunk
      sequence 与 VLA refinement
    Results
      全量 83.3 对 57.1
      子集终点 96.7
      真机 15/20
      定位误差不是 SR
```

## Notes

库里的 [[2611-EmbodiedHarness]] 是另一篇，arXiv 2611.27689，题目相近，不要并到 2611.31201。论文点名不与 [[2611-AMP1]] 直接比较，原因是外部高精度深度，不是同一观测接口。Related work 里的 frontier-model-as-policy 先例包括 [[2609-ShowHarness]]。代码库 URL 来自论文链接的项目页，不在论文 HTML 正文里。
