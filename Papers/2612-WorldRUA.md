---
title: "WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model"
authors: ["Guangyang Wu", "Zhibin Qin", "Wenting Luan", "Xiufeng Song", "Wenzhen Li", "Xinchao Wang", "Yongbin Zheng", "Xiaohong Liu"]
institute: ["Shanghai Jiao Tong University", "National University of Singapore", "National University of Defense Technology", "Shanghai Innovation Institute"]
date_publish: "2026-12-23"
venue: "arXiv"
tags: [manipulation, world-model, spatial-memory]
url: "https://arxiv.org/abs/2612.38306v1"
arxiv_id: "2612.38306"
doi: "10.48550/arXiv.2612.38306"
cite_key: wu2026worldrua
code:
rating: 5
content_scope: "full-text"
verification_status: source-checked
date_added: "2026-12-26"
---

## Summary

WorldRUA 将机器人操作 agent 的试错从物理设备移到持续同步的显式几何 world model：程序逐步预演、只执行当前模型判可行的部分；几何不确定时主动获取有效视角，末端接触后再校正模型。在 RoboTwin 2.0 的相同 Opus 5.5 基座对照中，作者报告成功率 85.0%→90.6%、单回合任务时钟 12.7→8.0 分钟；另通过同一实体工作台的连续任务实验，展示持久场景几何及关节约束可以摊薄感知建模成本。尚未证明跨场景技能自演化。

## Problem & Motivation

普通 Robot-Use Agent 能让通用代码模型发指令、读取 RGB-D 图像并根据失败重新规划，但许多错误要在真实运动后才暴露；一方面动作没有等价的撤销键，另一方面重复任务仍可能反复发现相同空间或关节约束。另一方面，预先高精度扫描整间工作室也会消耗时间；远离下一个接触点的细节未必改变决策。作者因此把场景表示所需的精度、下一次观察的位置和哪些信息应跨任务保留，统一到当前程序是否已有足够证据可执行这一问题上。

## Method

- **一个程序、两种执行位置。** Robot-Use harness 向现成语言模型开放 `arms`、`model`、`look` 三类 Python 操作接口；程序不把绝对抓取位姿写死，而在运行时调用几何求解器。同一程序先在内部模型 $W$ 临时预演，再恢复到预演前的模型状态，执行已通过检查的前缀。新相机观测或真实接触之后再次评估余下动作，实际反馈不合预期便停止并返回信息。
- **以当前计划定义精度（plan sufficiency）。** 对每个非预期接触实体，计算沿运动路径的最小间隙 $h_j$ 与保守边界 $\rho_j=k(\sigma_j+\sigma_r+\sigma_{held})$（实验中 $k=2$）；全部 $h_j>\rho_j$ 才判 FEASIBLE，任一间隙为负判 INFEASIBLE，其余为 UNDECIDED。这里不是统计学上已验证的 95% 无碰撞保证：模型所用误差来自相机规格及经验参数，声明的预期接触对象又明确排除在该碰撞检查之外。
- **Foveated world model + Active perception。** $W$ 从一个顶部 RGB-D 帧出发，融合点云、剔除空域、关联实体身份、拟合局部几何特征。实体不确定度来自最近观察距离及未再观察的接触。对于未决定动作，反馈直接指出缺少哪个实体的精度和所需误差上界，让 agent 选择移动腕部相机、观察手中物体或使用固定相机；未知区域可推断后采用遇阻停止的 guarded motion，实际接触和新观察持续修订 $W$。
- **Persistent scene memory。** 场景跨任务保留实测关节运动范围、带实体身份/几何的工作台模型和自然语言 notebook。新指令开始时先获取一幅顶部相机帧，校验旧实体、更新移动物体和发现新物体，而非无条件相信缓存。这里 notebook 的一般经验写入是机制描述；论文单场景持久化实验未单独估计 notebook 或可执行技能跨对象/跨场景复用的贡献。

## Key Results

**仿真协议。** RoboTwin 2.0 包含 50 个双臂任务，每任务 5 个固定种子、各 clean/randomized 条件，共 500 回合、30 分钟上限。LIBERO-PRO 使用 **LIBERO-10 的物体位置互换（swap）条件**（不是所有测试条件），每任务 50 次，共 500 回合、40 分钟上限。指标是 benchmark 自身检查器，限时即失败；时间、环境步数和模型请求均对全部回合（含失败）求均值，时间使用任务时钟、排除模拟器 overhead。除 §5.3 持久场景试验外，回合开始时清空模型和 notebook。DeepSeek 指 v4.1-Flash，未在机器人演示上额外训练。来源 §4.1、Appendix D、F。

| Benchmark / 基座 | 对照 ORA（无 world model） | WorldRUA |
|:--|:--|:--|
| RoboTwin 2.0 / Opus 5.5 | clean 88.8%，random 81.2%，avg **85.0%**；12.7 min | clean 96.4%，random 84.8%，avg **90.6%**；8.0 min |
| RoboTwin 2.0 / DeepSeek | avg 73.4%；16.7 min | avg 77.0%；9.5 min |
| LIBERO-PRO / Opus 5.5 | 80.6% | 82.0% |
| LIBERO-PRO / DeepSeek | 66.4%；2,533 env steps；19.2 min；65.7 calls | 71.4%；1,061 steps；12.9 min；54.9 calls |

RoboTwin 的 matched-backbone 主对照净增 5.6 pp，任务时钟缩短约 37%；LIBERO-PRO DeepSeek 减少约 58% 模拟环境步数，而不是 58% 模型请求。Opus 5.5 与 DeepSeek 的同一 WorldRUA 运行在 LIBERO-PRO 平均 966/1,061 步、25.8/54.9 次请求，说明较弱模型的额外 deliberation 并未按相同比例转为物理/仿真动作；不能据此断言其实际 API 花费更低。

**消融：** Appendix E Table 10 的 LIBERO-PRO 结果显示，移除 active perception（未决定动作直接以当前估计执行）后，Opus 5.5 的 82.0%、966 步变为 80.4%、858 步，DeepSeek 的 71.4%、1,061 步变为 69.4%、915 步；移除 world model 与 rehearsal 则分别变为 78.6%、1,692 步及 65.2%、2,495 步。主动观察有少量额外运动成本；去模型消融同时改变表示与检查机制，无法完全隔离二者的作用。

**真机：** ARX X5 双臂、顶部和腕部 RGB-D，三个四阶段任务，每任务 4 次。WorldRUA（Opus 5.5）、ORA（DeepSeek）、OpenRUA（Opus 5）整任务无人工干预完成分别 8/12、5/12、3/12；若一个阶段失败，人工复位之后仍评估余下阶段，故各方法的 43/48、32/48、27/48 阶段通过数不等同于自主端到端完成率。比较未匹配模型，样本规模小。

**持久场景记忆：** 同一个实体工作台 20 条连续 checkout 子任务（开袋、按六件商品逐件拿取/扫码/入袋、最后闭袋并移交）。后 10 项平均耗时为不保留模型 8.3 min、只记实测关节范围 6.5 min、再保留工作台/物体几何 4.8 min，即对无记忆约 1.7 倍加速。共享场景且仅部分对象变化、指标是耗时；不等于跨机器人、跨任务族技能迁移或持续性能保持。

**预演诊断：** Appendix C Table 7 汇总 RoboTwin 2.0 Opus 5.5 的 500 回合，在 26,000 个预演步骤中可行 24,774、不确定 323、不可行 903；不确定步骤虽只占 1.2%，却出现在 177/500 回合。2,854 个提交执行的程序中 731 个没有驱动机器人运动；4,672 次观察中 844 次为移动腕相机的观察，140/500 回合无需这种观察。不可行判定数不等于独立验证的被阻止碰撞数量，更未证明所有真实碰撞都被防止。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 同一 Python 程序在 $W$ 预演并只执行被判可行前缀；预期接触对象排除在间隙检查外，观察和接触更新模型 | causal-mechanism | §3.1–3.4，Eq. 1–3；App. A.1/A.4 pp. 14–15 | 转述：间隙与误差边界比较；预演后恢复 W，重新观察则重新判定 | source-verified |
| C2 | RoboTwin 500 回合、30 min 上限；LIBERO-10 swap 位置互换 500 回合、40 min；含失败平均、任务时钟排除模拟器 overhead，默认清空模型及 notebook | benchmark-setting | §4.1 pp. 5–6；App. F.1 p. 18 | 转述：五种子、clean/random 条件；LIBERO-10 swap；全部回合指标及初始化限制 | source-verified |
| C3 | RoboTwin：相同 Opus 5.5 时 ORA 85.0%/12.7 min，WorldRUA 90.6%/8.0 min；DeepSeek 73.4%/16.7 min vs 77.0%/9.5 min | comparison | Table 2 p. 6 | 表格：ORA / WorldRUA 对应模型及均值 | source-verified |
| C4 | LIBERO-PRO：相同 Opus 5.5 成功率 80.6%→82.0%；相同 DeepSeek 66.4%→71.4%、2,533→1,061 步、19.2→12.9 min、65.7→54.9 次请求 | comparison | Table 1、Fig. 3 p. 5；§4.2 p. 6 | 转述：基座匹配的通用模型对照；Fig. 3 的原基座 ORA 为 DeepSeek | source-verified |
| C5 | WorldRUA 以 Opus 5.5/DeepSeek 在 LIBERO-PRO 平均 966/1,061 步和 25.8/54.9 次模型请求，不是等成本 | comparison | Fig. 3 p. 5；§5.2 p. 8；Table 9 p. 17 | 表格：两种模型使用同一 harness，但决策时间/请求量不同 | source-verified |
| C6 | LIBERO 消融：移除主动观察，Opus 82.0%/966→80.4%/858，DeepSeek 71.4%/1,061→69.4%/915；移除 $W$ 及预演，分别 78.6%/1,692 与 65.2%/2,495 | comparison | App. E，Table 10 p. 17 | 表格：同时记录 SR 与环境步数；两项消融定义明确 | source-verified |
| C7 | 真机无人工干预全程通过 8/12、5/12、3/12；阶段 43/48、32/48、27/48 含失败后人工复位；比较模型不同 | benchmark-setting | §4.3 p. 6，Table 3 p. 7；App. F.2 p. 18 | 转述：三个四阶段任务、四次试验；每一阶段皆单独计分 | source-verified |
| C8 | 持久场景在一个 checkout 串行任务集后十项耗时 8.3→6.5→4.8 min；三条件分别无记忆/关节范围/再保留工作台与物体几何；只证明同场景摊销 | comparison | §5.3、Fig. 7 p. 8；App. F.2 Table 12 p. 18 | 转述：开袋后六件商品分别拿取、扫描、放入，最后移交 | source-verified |
| C9 | RoboTwin 500 回合的预演步骤计数 26,000，其中 24,774 可行、903 不可行、323 不确定；不确定步骤见于 177/500 回合；731/2,854 个提交执行程序未实际动臂；844/4,672 次移动腕部相机观察，140 回合不需此类观察 | number | App. C、Table 7 p. 16 | 转述：按程序、预演步骤、实际运动与观察分别计数，非无碰撞保证 | source-verified |

## Strengths & Weaknesses

- **定位失败的信息是可行动的。** 与只返回失败标签的 verifier 不同，它可反馈哪一个实体、哪一道间隙条件无法判定，以及需要的精度。这为闭环中的下一次感知动作提供目标。作者报告的强、弱基座 matched 对照以及主动观察消融，使系统收益具有更清楚的实证位置。
- **不是把通用世界模型训练得更大。** 显式几何模型由当前场景的点云、实体、机械约束和接触反馈组成。这个 design 在稳定工作台上允许空间证据成为低上下文负荷的共有资产；也意味着场景清空、机械臂换型、未观察的形变/遮挡、接触力学等情况仍需要验证。声明接触豁免和经验 margin 都不构成安全认证。
- **动作判定不能替代任务验收。** 几何可行不代表任务目标已经达成，例如物体位置正确但未摆放到指定相对关系；应分别报告程序可行前缀、执行结果、最终任务验收及失败类型。缺乏同一初始状态下碰撞 ground truth、拒绝误判率及动作不可逆损失的匹配测量，不应把 903 步解释为 903 次避免的实际碰撞。
- **比较边界。** 训练政策基线来自基准排行榜，其 robot demonstrations 与 zero-shot harness 寻优不同，无法据此推断范式普适优势。真机 baseline 基座不同且样本小；仿真相同基座对照证明的是完整 harness 差异，而非 isolated world model 因果量。Appendix E 移除表示同时移除 rehearsal，不是单因素完全拆分。
- **持久状态 ≠ 自演化技能。** §5.3 的性能度量是连续 checkout 耗时，场景与机器人相同，且只变化少数对象；尚没有新任务/新布局独立泛化、持久经验干扰与保留、版本修订或相同预算下跨任务技能编译的可归因证据。Notebook 写入存在，但未见独立 notebook 效应消融。它对 Robot-Use Agent 的主要启发是让执行反馈携带可检验、可修订的状态证据；若要研究 self-evolving agent，需要另外测量技能维护机制。

## Mind Map

```mermaid
mindmap
  root((WorldRUA))
    Problem
      不可逆真实动作
      重复获取空间证据
      整场景高精度代价
    Method
      代码请求几何求解
      逐动作预演及间隙守卫
      面向下一步的主动观察
      接触后同步几何模型
      同场景持久记忆
    Results
      相同基座仿真增益
      不确定步骤少但跨多回合
      真机自主试验与复位阶段区分
      同场景建模耗时摊销
```

## Notes

可将这篇工作理解为面向 RUA 的环境状态验证性 harness，而非纯模型能力升级。未来与跨任务自演化研究对齐的实验可采用相同模型、动作接口和预算，分别固定/保留几何模型、固定/更新技能库，并分离熟悉场景再次测量速度、更换布局后的任务成功率、已有技能保持率与失败恢复率。这样可区分状态资产复用与可执行知识增长。

[原文 v1 PDF](https://arxiv.org/pdf/2612.38306v1) · [版本记录](https://arxiv.org/abs/2612.38306) · [项目主页](https://wuro-ai.github.io/WorldRUA/)
