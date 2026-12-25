---
title: "RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents"
authors: ["Kaining Ying", "Lihong Lin", "Haonan Han", "Zhiquan Wu", "Junyan He", "Chen Xin", "Guanglu Wan", "Jie Hu", "Henghui Ding"]
institute: ["Fudan University", "Tsinghua University", "Meituan"]
date_publish: "2026-12-01"
venue: "arXiv"
tags: ["robot-use", "mobile-manipulation", "embodied-reasoning", "task-planning"]
url: "https://arxiv.org/abs/2612.02012"
arxiv_id: "2612.02012"
doi: ""
cite_key: ying2026roboescape
code: "https://github.com/FudanCVL/roboescape"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-10"
---

## Summary

RoboEscape 先为密室生成符号解，再让参考控制器在 Isaac Sim 执行整条解，得到一批有可行路径的长程 Robot-Use 任务。同一 Codex harness 下，GPT-6.2 Sol 和 Astra 在 20 个单房间都逃出 12 关，在 80 个多房间分别逃出 15 和 13 关。两者在这组关卡上的配对差异未达到统计显著。〔C1、C3、C4〕

## Problem & Motivation

机器人要先找到线索，才能判断接下来该操作哪个机关。钥匙掉在底盘旁的地面上、过早穿过单向门，都可能让后面的计划无法执行。只记录最终成功率很难回答失败发生在哪一步。RoboEscape 在生成关卡时把前置条件、动作效果和实际触发事件关联起来，允许在失败后对终态重新求解。[§§3–4](https://arxiv.org/html/2612.02012v1#S3)

## Method

生成器从出口条件逆推，在相连房间中布置满足前置条件的机关和线索。平面图、分散的密码片段、干扰线索和单向门共同决定难度。广度优先搜索找出符号最短解，语言模型审查线索可见性并布置场景，参考控制器随后在 Isaac Sim 逐步执行。只有完成逃脱并满足接触、间隙与几何条件的候选才能进入评测。〔C1〕

被测模型控制搭载单臂的移动底盘，从相机视图和本体状态中估计物体位置，通过底盘速度、夹爪相对位姿和开合命令操作。另有 shell 可记录笔记、处理图像。各模型在同一关共享机器人调用上限，预算随参考计划的转场和机关操作数量增长。成功要求底盘完全出门、按下确认钮、转场合法且全程倾角合格。失败后用终态剩余的最短符号路径计算部分进度。〔C1、C3、C6〕

## Key Results

| 判断对象 | 作者报告的结果 | 对照条件 |
|:--|:--|:--|
| 生成一个可执行关卡的成本 | Easy、Medium、Hard、Pro 每 100 个已保留的符号可解草案分别准入 39、15、7、2 个。Pro 的这 100 个草案来自 1,139 次原始抽样。〔C2〕 | 单独的生成产率实验，Pro 的房间数设置与冻结评测集有别。 |
| 模型在同一组关卡上的成功率 | Sol 和 Astra 在 Basic 均为 12/20。多房间为 15/80（18.8%）和 13/80，双侧精确 McNemar 检验 p=0.791。〔C4〕 | 两者均用 Codex。11 个模型都跑了 Basic，只有 4 个跑完全套，每模型每关只计一次，共 560 次计分。〔C3〕 |
| 参考控制器能容忍多少目标定位误差 | 17 个校准关卡中，目标位置扰动 0、1、2、4 cm 时，整关逃脱次数为 17/17、21/34、3/34、0/34。〔C5〕 | 扰动的是参考控制器抓取、按压、放置的目标坐标，衡量的是给定正确计划后的执行容差。 |

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 关卡需通过符号求解、参考控制器在 Isaac Sim 的逃脱与几何检查，实验使用一种仿真单臂移动机器人 | benchmark-setting | §§3.1、3.3–3.4、6，pp.4–6、13 | 参考计划执行成功后检查接触穿透、间隙与相机位置 | source-verified |
| C2 | Easy 至 Pro 每 100 个保留草案准入 39、15、7、2 个，Pro 从 1,139 次原始抽样获得 100 个保留草案 | number | §3.3，pp.5–6，Pipeline Yield | 各档每 100 个已保留可解草案的产量 | source-verified |
| C3 | 11 个模型都跑单房间，4 个跑全部 100 关，Opus 另跑 20 个 Easy，同关机器人预算一致，每模型每关一次，共 560 次 | benchmark-setting | §§4–5，pp.7–8，App. D / 表 4 | 220 次 Basic、320 次四模型多房间、20 次 Opus Easy | source-verified |
| C4 | Codex 下 Sol、Astra 单房间均 12/20，多房间分别 15/80、13/80，双侧配对检验 p=0.791 | comparison | §5.1、表 3，p.8 | 双方均通过 7 关，仅 Sol 通过 8 关，仅 Astra 通过 6 关 | source-verified |
| C5 | 参考控制器目标位置扰动 0、1、2、4 cm，整关成功依次 17/17、21/34、3/34、0/34 | number | §3.4，p.6，Mechanism Tolerance | 非零扰动每个校准关卡测两次 | source-verified |
| C6 | 整个移动底座出界、按钮按下、转场有效且最大倾角 ≤20° 才算成功。失败仍可解时进度取 max(0, 1−终态最短解长度/初始参考计划长度)，不可解记 0，终态可达性检查放宽线索暴露条件、允许重开已解锁门 | benchmark-setting | §4，p.7，式 (2) | 剩余符号距离来自对终态的规划搜索 | source-verified |
## Strengths & Weaknesses

参考计划在仿真里成功执行，解决了给失败轨迹打分时的一个前提问题，即关卡至少存在一条可行路径。定位扰动实验又把误差放在动作目标上，能单独考察正确计划的物理执行容差。模型在难关做错的究竟是推理、定位还是两者兼有，单看逃脱率还拆不开。[§§3.3–3.4](https://arxiv.org/html/2612.02012v1#S3.SS3)

终态最短距离衡量的是求解器还要走多少步。Agent 是否读过线索、能否重新找到所需物体、抓取时要试多少次，都可能让实际难度与该距离不同。模型各自使用指定的 harness 和 reasoning effort，单次计分只支持比较这些配置在固定关卡上的表现。真机迁移和同一关卡多次执行的方差仍待测量。[§4](https://arxiv.org/html/2612.02012v1#S4)、[§6](https://arxiv.org/html/2612.02012v1#S6)

## Mind Map

```mermaid
mindmap
  root((RoboEscape))
    目标
      多房间探索与操作
      诊断不可逆失误
    环境
      机制前置条件与效果
      符号搜索
      参考控制器执行与准入
    评测
      逃脱及剩余符号距离
      同关预算的配对比较
      参考控制器定位扰动
```

## Notes

[[Papers/2611-RoboDojoMirror]] 考察镜面反射如何影响视觉操作。RoboEscape 在正确参考计划下扰动控制目标。将两类干预分开，有助于检验错误始于视觉估计还是动作执行。
