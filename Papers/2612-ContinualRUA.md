---
title: "From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation"
authors: ["Chenxin Ma", "Xin Liu", "Hao Jing", "Zhihao Zhang", "Zeyu Zhang", "Ziyuan Jiao"]
institute: ["Beihang University", "Beijing Institute for General Artificial Intelligence"]
date_publish: "2026-12-18"
venue: "arXiv"
tags: [mobile-manipulation, embodied-reasoning, spatial-memory, agent-memory]
url: "https://arxiv.org/abs/2612.31068"
arxiv_id: "2612.31068"
doi:
cite_key: ma2026episodic
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-22"
---

## Summary

论文把逐次调用的 Robot-Use Agent 改为持续运行的 agent，利用动作事件与跨会话环境记忆避免反复查看和走回头路。它验证了共享环境中的经验可用性；没有验证先前习得的技能在学习其他技能后仍能用在新实例上。

## Problem & Motivation

在连续整理房间类任务中，下一个指令是在上一个结束后才到达的，已打开的容器和物件位置却还在。同一 agent 如果每件事都从头问位置，会增加交互与实际走动；如果盲信缓存，又可能把已经迁移的物件当成还在原处。

## Method

保持模型和执行器能力不变，运行时共享空间访问和实际行动反馈。agent 可通过事件协调动作并保存带观察依据的位置与操作记录；状态不再吻合时重新定位。通过持续会话、逐任务清空会话与工作区但保留外部记忆、以及不同记忆后端对照，区分连续运行和可持久调用的空间/操作证据。无记忆与轮询消融分别反映组件缺失和不同交互协议，不是单独改一条 prompt 的试验。

## Key Results

| Setting | 比较（作者报告） |
|:--|:--|
| 移动操作，持续会话，Table 1 | Vanilla 91.7% → Ours 99.2%；响应次数 360.1→135.7、token 21.101M→4.668M、路程 192.17→139.29 m（按序列报告） |
| 移动操作，fresh session，Table 1 | 适配 3D-Mem 85.0%、DovSG 87.5%、本文 95.0% |
| 无记忆，Table 2 | 相对 Vanilla，完成同为 91.7%，响应 −58.6%、token −75.4%，路程反而 +13.7%；加回记忆后相对无记忆版本路程 −36.2% |
| HabitatGS 导航，§4.4 | 同 GPT-5.6 Terra High 和执行器比较，51/150→71/150；不是移动抓取的跨场景验证 |

移动操作每配置 3 场景 × 5 序列 × 8 任务，共 120 次任务尝试，任务连续下发、物理状态不在序列内重置。91.7% 和 99.2% 可反推约 110/120 和 119/120，但 120 不是独立任务种类数；论文统计口径是序列均值及标准差。fresh session 抹掉会话与工作区，不抹掉房间状态或选定记忆后端。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 三场景、每场景五序列、每序列八任务；运行内不重置 | benchmark-setting | §4.1 | 分清任务尝试与独立任务种类 | source-verified |
| C2 | 移动操作固定 Astra Medium、执行器能力和起始场景 | comparison | §4.1 | 核查共享配置及上下文压缩 | source-verified |
| C3 | 持续会话 91.7→99.2，响应、token 和路程单位 | comparison | §4.2 Table 1 | 按序列报告，未测实机端到端延迟 | source-verified |
| C4 | fresh session 85.0 / 87.5 / 95.0；不重置物理状态和外部记忆 | comparison | §4.2 Table 1 | 适配后端比较，不清除物理历史 | source-verified |
| C5 | 无记忆降响应和 token 但增路程；完整记忆降低路程 | comparison | §4.3 Table 2 | 运行时节省与物理路径节省方向可以不同 | source-verified |
| C6 | HabitatGS 同配置 51/150→71/150 | comparison | §4.4 | 58 场景，导航而非抓取 | source-verified |
| C7 | 移动操作 Isaac Sim；理想化抓取；未验证自然力学接触或真机安全 | evidence-boundary | §4.1, §5 | 不将虚拟抓取误作硬件操控实测 | source-verified |
| C8 | 状态变化后的证据刷新与跨 session 调用不是 A→B→新 A 能力保持 | evidence-boundary | §3.4, §4.1–4.4, §5 | 未报告旧技能重测或学习干扰 | source-verified |

## Strengths & Weaknesses

同模型、同执行器的对照比换成更强模型更能说明运行时的贡献。无记忆消融还给出一条反例：思考得少不必然走得少。固定场景中可持久记住对象身份和位置，不等于学会一项新技能；随机外界改变、真实接触失败和学习干扰仍未被这组协议覆盖。

## Mind Map

```mermaid
mindmap
  root((Continual RUA))
    Problem
      Sequential tasks and persistent state
    Method
      Spatial access and events
      Evidence-backed world memory
    Results
      Continuous versus fresh sessions
      Response and travel decoupling
```

## Notes

与 [[Papers/2612-WorldWalker]] 分别对应固定模型加运行时，与固定通用接口后训练模型。与 [[Papers/2611-EmbodiedHarness]] 的反馈复用也不同：环境证据跨任务存续，还须另测新实例上的执行技能是否保留。[官方全文 v1](https://arxiv.org/html/2612.31068v1)。
