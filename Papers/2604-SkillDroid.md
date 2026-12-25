---
title: "SkillDroid: Compile Once, Reuse Forever"
authors:
  - Qijia Chen
  - Andrea Bellucci
  - Zhida Sun
  - Giulio Jacucci
institute:
  - University of Helsinki
  - Universidad Carlos III de Madrid
  - Shenzhen University
date_publish: "2026-04-16"
venue: "arXiv"
tags:
  - gui-agent
  - computer-use
  - task-planning
url: "https://arxiv.org/abs/2604.14872v1"
arxiv_id: "2604.14872"
doi: "10.48550/arXiv.2604.14872"
cite_key: chen2026skilldroid
code:
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-25"
---

## Summary
SkillDroid 将 Android 上经过结果检查的成功交互轨迹编译成可参数化的操作技能，随后根据实时界面状态复用、回退及修订技能，而非为每次重复任务重新进行完整推理。该工作提供了固定模型条件下跨回合复用的直接 GUI 证据，但尚不能证明技能库在长期持续增长时保持既有能力。

## Problem & Motivation
相同应用中，不同任务请求常共享交互结构。逐步调用 LLM 既重复消耗算力，又让已解决任务仍受每次推理波动影响；固定坐标宏则难以应对动态控件、权限弹窗与状态变化。研究问题是如何把过去交互转成可直接运行、能适应有限 UI 偏移的技能。相关工作 MobileGPT 已有 app memory 与过程复用，SkillDroid 的区别在于成功匹配的部分路径可不再进行逐步 LLM 推理。

## Method
- **技能编译（Layer 1）**：在 Android emulator 中通过 DroidRun 获取 accessibility tree，以 ADB 执行交互，记录轨迹；针对既定任务的程序检查器决定成功，拒绝错误的 Done 判断。成功后由 LLM 从轨迹抽取有类型的参数槽，保存操作序列、目标元素描述及预期界面状态至 SQLite。
- **动态检索与 replay（Layer 2）**：通过 regex 首先尝试匹配指令结构；若不足，句向量相似度与目标应用过滤选出候选，语义匹配还需 LLM 确认和填槽。每步从当前 accessibility tree 重新定位元素，而非直接复用原坐标。匹配分数使用 active features 的归一化加权值；阈值随状态偏差程度变化。简单偏差放宽阈值，弹窗尝试处理，已满足后置状态时可跳过步骤；必要时调用单步 LLM，无法继续则携带已完成步骤回退到完整推理。
- **Failure Learning（Layer 3）**：保存失败时的界面与偏差信息；完整回退后若成功，编译恢复路径，不立即覆盖原技能。论文描述基于失败比例的更新机制，超过 50% 后标记重编译，版本上限为 3；它并非反事实估计技能边际收益的淘汰机制。

## Key Results
- 主实验比较相同 gpt-4o-mini、prompt、任务和程序检查器条件下的 150 轮、15 类 Android 任务；完整系统 128/150（85.3%），无技能 Layer 1 基线 93/150（62.0%），相差 23.3 个百分点；平均 LLM 调用 5.8 vs 11.3。两组每轮最多 20 步（C1）。
- 不发生完整 Layer 1 fallback 的 replay 分支有 79/79 通过检查，其中纯 replay 35 轮，语义确认 32 轮，局部 LLM 修复 12 轮。完整回退的另 29 轮中 22 轮成功；以 108 次 Layer 2 尝试为分母，不能把前一分支的 100% 当成整个技能复用机制的无条件保证。2.4× 加速是纯 replay 相对 baseline 总体平均的作者报告，而非完整系统速度倍数（C2）；§5.1 报纯 replay 35.4 s，Table 2 为 36.0 s，而全体 Layer 2 为 45.1 s。
- 论文按先编译、再参数变化与同义改写、再扰动、最终混合的顺序评估；首末阶段完整系统 86.7%→91.1%，baseline 80.0%→44.4%。阶段难度及构成变化，不能把此曲线单独解释为固定评测任务上的能力增量（C3）。作者报告 3 个被标记的技能在重新编译后达到 100% 通过率，但未给该个案样本分母，也无独立重复实验或完整旧技能回归矩阵（C4）。

## Evidence Ledger
以下 8 项均经另一核查者比对 v1 全文；原文一致性核查不代表独立复现。Evidence excerpt 均为释义。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 同模型对照 128/150 vs 93/150，5.8 vs 11.3 调用，步数上限 20 | matched comparison | §4.2.1–4.2.2, §4.5, Table 3 | 同任务与同评估器，不带技能的完整推理作为对照 | source-verified |
| C2 | 79/79 是无完整回退的条件分支，35 轮零调用；另有 29 轮回退、75.9% 成功；纯 replay 作者报告约 2.4× 加速 | denominator / cost | §5.1, Table 2–3, Appendix D | replay 分层统计不可当成完整系统的无条件成功率 | source-verified |
| C3 | 首末阶段 86.7%→91.1% 与 80.0%→44.4%，任务变体和扰动随阶段变化 | longitudinal comparison | §4.1–4.2, Table 6 | 阶段次序和内容不同，不是固定探针多次重复 | source-verified |
| C4 | 失败率 >0.5 触发重编译，最多 3 版本；作者报告 3 技能重编译后稳定到 100% | repair mechanism / empirical | §3.3.3–3.4, §5.5.4 | 回退产生新技能并保留原技能；报告个案未与冻结技能库消融对照 | source-verified |
| C5 | locator 的 0.5 / 0.3 阈值使用 active-features 归一化；静态权重不能数学保证必须匹配 resourceId | mechanism / qualification | §3.2.3 Eq.1–2, Appendix G.1 Table 12 | 非 ID 的 text、contentDesc、className、parent 权重相加 0.55；全特征 active 时仍能超过严格阈值 | source-verified |
| C6 | 两组共享检查器，但是 Create Note 检查描述只涉及前台应用与标题可见，不包括正文内容或重开持久化 | evaluator scope | §4.2.2, §4.3, Appendix C Table 10 | 结果验证强度依任务不同，不等于系统性验证隐藏状态 | source-verified |
| C7 | Appendix F.1 排除 T1/T11 的样本数与主表自相矛盾。150−13−10=127；Table 11 重算 124/127、92/127，与 F.1 的 136 轮、88.2%、67.6% 不符 | arithmetic inconsistency | Table 4, Appendix E Table 11, Appendix F.1 Fig.5 | 不以 F.1 后验排除的 21pp 差距证明独立机制贡献 | source-verified |
| C8 | 不是 screenshot-only；只涉及单应用技能、英语、同一闭源模型家族。论文说代码和评估脚本将在录用时释放，未在本文中给出本系统仓库 | boundary / availability | §4.5, §7 | accessibility tree 和 ADB 是关键前提，不能外推到纯视觉和跨应用任务 | source-verified |

## Strengths & Weaknesses
- **优势**：同一模型、同一任务及同一结果检查器的完整对照，比单独报告技能 replay 成功率更有意义。运行时重新匹配控件与状态校验，使技能不是原坐标的简单重复。
- **局限**：一类任务已有成功路径，与新组合、多应用流程、软件版本升级不同；系统没有测量旧技能在不断新增及冲突修订后是否仍有效。重编译个案与整体结果不能替代有匹配预算的消融；阈值也没有保证拦截错误语义匹配。作者自称严格阈值需要 ID 及另一属性，但 Eq.1 的条件归一化并不支持这个必需性结论（C5）。
- **评测边界**：结果检查器不完全等价于实际任务成功，Create Note 是具体反例（C6）。Appendix E 的完整逐任务计数与主报告相符，但 Appendix F.1 排除任务后的样本和比率冲突（C7），因此保留完整主实验比较，不以有争议的排除结果推断因果。Abstract 页出现 1000% 的排版错误，HTML 正文及 Table 2 为 100%，此处采用正文及计数。
- 作者承认文本 accessibility tree、单应用、英文、有限模型设置的限制（C8）。

## Mind Map
```mermaid
mindmap
  root((SkillDroid))
    Problem
      Repeated GUI reasoning
      UI drift
    Method
      Verified trajectory compilation
      Typed parameter slots
      State-conditioned replay
      Local fallback and recompilation
    Results
      Matched 150-round comparison
      Conditional replay outcome
      Checker and retention limits
```

## Notes
- 对照 Behavioral Rubrics或更一般的技能自演化方法，SkillDroid 的可执行模板是与自然语言提示技能不同的机制，尤其适合具有结构化 UI 的任务；其失败率是实际选中路径的表现统计，不是与不使用技能的反事实边际贡献。
- 后续值得区分：技能选中次数与成功率、失败触发求解器恢复、技能修订前后反事实收益、整个技能库长期保留能力。本文主要为前两项提供证据，对后二项仍需专门评估。
- 原文：[HTML v1](https://arxiv.org/html/2604.14872v1)，arXiv 版本页截至 2026-12-25 仅列 v1（2026-04-16）。
