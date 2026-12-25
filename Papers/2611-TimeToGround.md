---
title: "Time to Ground: Can GUI Grounding Match Human Efficiency?"
authors: ["Chenhao Dang", "Jiahe Song", "Tonghan Wang", "Xiaoce Wang", "Li Meng", "Chuang Wang", "Hengrui Kang", "Zhutao Lv", "Junyan Ye", "Conghui He", "Weijia Li"]
institute: ["Shanghai Jiao Tong University", "Shanghai Artificial Intelligence Laboratory", "Shenzhen International Graduate School, Tsinghua University", "Tsinghua University", "Sichuan Agricultural University", "Sun Yat-sen University"]
date_publish: "2026-11-30"
venue: "arXiv"
tags: [gui-agent, computer-use, VLM]
url: "https://dang-ai.github.io/ScreenSpot-Efficiency"
arxiv_id: "2611.41659"
doi:
cite_key: dang2026time
code:
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-25"
---
## Summary
针对现有 GUI grounding 评测只重静态准确率、忽视时延开销与动态时效性的问题，本文提出了包含 9,160 个真实录屏任务的 ScreenSpot-Efficiency (SS-E) benchmark，为 SS-E 及 4 个主流 grounding benchmark 逐任务标注了 11 名人类专家的平均完成时间，并设计了联合衡量准确率与相对耗时的人类参考指标 H-GATE。跨 5 个 benchmark、7 种 GPU、14 个模型家族、38 个模型共 87 种推理配置的系统评测表明，现有 SOTA 模型在复杂界面和强时效任务上与人类专家仍存在巨大效率鸿沟，而常见的 extended reasoning 和 local zooming 策略在多数场景下反而拉低整体效率。

## Problem & Motivation
Visual grounding 是 GUI agent 在任务执行中被反复调用的原子能力，其推理时延会沿交互步骤累积，错误定位还会触发重试并进一步拖长完成时间。当前高性能模型普遍通过 extended reasoning（thinking 模式）、local zooming 或 cropping 来换取准确率，但这种做法带来了显著的延迟代价；在需要用户等待或响应界面动态变化的场景下，高准确率并不等价于高实用效率。此外，现有评测通常孤立地汇报整体准确率与平均延迟，掩盖了样本级的“正确性—耗时”配对关系，也缺乏按任务难度自适应的人类耗时参照。

## Method
本文的核心方法由 benchmark 构建、人类专家耗时基准标注以及 H-GATE 指标三部分组成：

1. **ScreenSpot-Efficiency (SS-E) Benchmark 构建**：
   - **真实录屏与场景覆盖**：由 7 名不同职业的资深 GUI 用户设计 36 类日常工作与生活场景，5 名采集者在 Windows、macOS、Ubuntu、iOS、iPadOS、Android 共 6 个平台、238 款软件、5 种界面语言下录制真实操作片段，并在候选状态处暂停以留出 agent 响应窗口（同时对隐私区域打码）。
   - **双模式时空标注**：除标注指令与目标空间区域/多点几何（支持点击、拖拽、框选裁剪、轮廓勾勒等）外，还标注了有效时间区间（valid action window），将任务划分为 **Routine grounding**（5,149 题，56.2%，涵盖密集搜索、小目标、多点/序列操作、视觉检查）与 **Time-sensitive grounding**（4,011 题，43.8%，涵盖事件驱动、协作竞争与实时游戏，目标会在推理期间出现、移动或失效）。
   - **人类主导的多轮质控**：创建与审核分离，每条任务经其余 4 名团队成员多轮交叉审核，并结合 AI 检查（Codex with GPT-6 Astra High）排查帧级时空不一致，最终保留 9,160 条通过终审的任务。

2. **人类专家耗时基准（Human Expert Reference Time）**：
   - 招募 11 名高度熟练的专家，对 SS-E 以及 ScreenSpot-v2、ScreenSpot-Pro、OSWorld-G、VisualWebBench 四个主流 benchmark 中的**全部任务**进行专注、全速操作计时，取 11 人的算术平均完成时间 $h_i$ 作为单任务人类参考基准。该基准刻意设定为高熟练度上限，以给出可量化的“超越专家效率”目标。

3. **H-GATE 指标（Human-referenced Grounding Accuracy–Time Efficiency）**：
   - 对第 $i$ 个任务，记正确性 $c_i \in \{0, 1\}$、模型端到端耗时 $t_i > 0$、专家参考时间 $h_i > 0$。将两者归一化为时间份额 $p_i = \frac{h_i}{h_i + t_i}$ 与 $q_i = \frac{t_i}{h_i + t_i}$，定义归一化时间平衡项：
     $$B_i = c_i p_i - q_i = \frac{c_i h_i - t_i}{h_i + t_i}$$
   - 令中间得分 $u_i = c_i + B_i \in (-1, 2)$，线性映射到 $0\text{–}100$ 后在全任务集（含失败样本）上取平均：
     $$\mathrm{H\text{-}GATE} = \frac{100}{3N}\sum_{i=1}^{N}(u_i + 1)$$
   - **关键参考刻度**：`33.33` 为效用中性基线（成功收益与失败耗时惩罚抵消，极快失败趋近于此）；`66.67` 为专家速度基线（全部做对且耗时等于 $h_i$）；逐样本先配对打分再平均，保留了样本级正确性与时延的绑定关系。

## Key Results
所有评测均基于 vLLM，在 H200、A100、RTX 5090、RTX 4090、RTX 3090、Ascend 910C 与 MetaX C550 共 7 种 GPU 上以单并发（single-request）运行 5 次取均值：

- **复杂与时效任务上的人机效率鸿沟**：在 4 个已有静态 benchmark 上，SOTA 模型 H-GATE 已达 60.3–83.9（接近或超过人类参考 66.2–66.7）；但在 SS-E 上（H200），Table 2 中表现最好的模型 `Qwen3.5-397B-A17B` 仅取得 **42.2% Acc**（50.8% Acc-S）、**1.45 s** 平均耗时与 **43.0 H-GATE**，远低于人类专家的 **99.0% Acc**、**2.35 s** 与 **66.2 H-GATE**。
- **时间窗口导致的普遍掉点**：Table 2 中所有模型配置从仅看空间的 `Acc-S` 到要求时间有效的 `Acc` 均下跌 **5.5–14.3 个百分点**。失败归因显示，空间定位错误仍是最大瓶颈（占失败的 33.87%–67.45%），而无 thinking 的直接 grounding 的时间失败主要发生在观测决策端（证据不足与过早响应合计占 29.20%–39.55%，超时仅 ≤1.69%）；开启 thinking 后则反转为大量超时（如 `Qwen3.5-27B` 超时比例从 1.12% 飙升至 14.89%）。
- **Extended Reasoning 与 Local Zooming 普遍拉低效率**：
  - Table 2 展示的 3 组 thinking 对比中，开启 thinking 使 SS-E H-GATE 全部下降 **7.7–25.0 分**；例如 `Qwen3.5-9B` 开启 `-T` 后 `Acc-S` 从 28.6% 升至 34.5%，但平均耗时从 0.74 s 暴涨至 53.90 s，导致 `Acc` 反降至 20.2%、H-GATE 从 36.4 跌至 11.4。
  - 在 9 组默认 vs. local zooming 对比（H200）中，zoom-in 虽将 SS-E `Acc` 提升 **2.65–9.75 个百分点**，却让全部 9 组的 H-GATE 下降 **1.23–5.52 分**。
- **Visual-Token 预算缩减的非单调效应与显式等待**：将默认 visual-token 预算适度削减至 25%–50% 可在部分架构上提升 H-GATE，但过度压缩会摧毁空间定位，且由于系统/架构开销，减少 token 并不总能降低实际延迟。在 80 个延迟目标（send-after-upload，所有模型 Acc-S 均为 100%）任务上，允许显式输出 `wait` 让 `UI-Venus-2-9B` 的 `Acc` 从 0.0% 跃升至 48.8%、H-GATE 从 30.2 升至 46.3（耗时 0.5 s → 3.5 s），显著优于靠推理“顺带拖延时间”的 `Qwen3.5-9B-T`（43.8% Acc，12.7 s，39.9 H-GATE）。
- **H-GATE 的诊断价值与人类偏好对齐**：在 `Holo2-4B-T` 与 `OpenCUA-72B` 的对比中，两者 Acc（~18%）和平均延迟（~3.2 s）几乎相同，但前者最慢 1% 任务占总耗时 72.5%、16.38% 的任务能在专家时间内答对（后者仅 2.45%），H-GATE 清晰拉开 10.13 分差距。成对人类偏好实验显示，H-GATE 与评审多数意见在 200 个随机样本上的一致率达 **84.00%**（高于平均延迟的 77.00% 和 Acc 的 60.75%）；在 H-GATE 与 `Acc@Human` 排序相反的 24 组配置对中，人类评审在 **92.5%** 的样本中支持 H-GATE。
- **跨硬件最优模型分化与 MoE 潜力**：同一模型 `UI-Venus-1.5-8B` 在 RTX 3090 / 4090 / 5090 上保持 37.6%–37.7% `Acc-S`，平均延迟由 6.44 s 降至 1.99 s 与 1.37 s，H-GATE 由 21.2 升至 32.9 与 36.0。在 A100 上准确率最优（`UI-Venus-1.5-30B-A3B`，32.2% Acc）与效率最优（`UI-Venus-1.5-8B`，35.4 H-GATE）发生分离；在高端多卡 H200 上，稀疏 MoE 模型 `Qwen3.5-397B-A17B`（42.2% Acc，1.45 s，43.0 H-GATE）在精度和速度上同时超越稠密模型 `Qwen3.5-27B`（32.2% Acc，1.86 s，35.1 H-GATE）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | SS-E 包含 9,160 个真实录屏任务，覆盖 36 类场景、6 平台、5 种 UI 语言，分为 5,149 个 routine（56.2%）和 4,011 个 time-sensitive（43.8%）任务 | benchmark-setting | Table 1 (p. 3), Sec. 3.1 (p. 3), Sec. 3.2 (p. 4) | "final SS-E dataset comprises 9,160 tasks... 36 scenario types... Routine grounding comprises 5,149 tasks, or 56.2%... time-sensitive grounding comprises 4,011 tasks, or 43.8%." | source-verified |
| C2 | SS-E 及 4 个现有 grounding benchmark（ScreenSpot-v2/Pro, OSWorld-G, VisualWebBench）的每个任务均标注了 11 名人类专家的算术平均完成时间 | benchmark-setting | Sec. 1 (p. 2), Sec. 3.3 (p. 4), Table 2 (p. 7) | "collect completion times from 11 experts for every task in SS-E and four existing grounding benchmarks... arithmetic mean of these 11 completion times" | source-verified |
| C3 | H200 上 Table 2 中 SS-E 表现最高的模型为 Qwen3.5-397B-A17B（42.2% Acc, 50.8% Acc-S, 1.45 s, 43.0 H-GATE），对比人类专家为 99.0% Acc, 2.35 s, 66.2 H-GATE | number | Table 2 (p. 7), Sec. 4.2 (p. 6) | "highest displayed model Acc and H-GATE in Tab. 2 are 42.2% and 43.0 for Qwen3.5-397B-A17B, against 99.0% and 66.2 in the Human row" | source-verified |
| C4 | Table 2 中所有模型配置在 SS-E 上从空间准确率 Acc-S 到时间有效准确率 Acc 均下降 5.5 至 14.3 个百分点 | comparison | Sec. 4.2 (p. 6), Table 2 (p. 7) | "Every configuration in Tab. 2 drops 5.5 to 14.3 points from Acc-S to Acc." | source-verified |
| C5 | Table 2 中 3 组对比显示开启 thinking 使 SS-E H-GATE 下降 7.7–25.0 分；Qwen3.5-9B 开启 thinking 后 Acc-S 28.6%→34.5%，Acc 21.7%→20.2%，耗时 0.74 s→53.90 s | comparison | Sec. 4.3 (p. 6–7), Table 2 (p. 7) | "thinking lowers SS-E H-GATE in all three displayed pairs by 7.7 to 25.0 points, and for Qwen3.5-9B it lifts Acc-S from 28.6% to 34.5%" | source-verified |
| C6 | H200 上 9 组默认 vs. zoom-in 对比中，local zooming 将 SS-E Acc 提升 2.65–9.75 个百分点，但使每组 H-GATE 下降 1.23–5.52 分 | comparison | Sec. 4.3 (p. 7), Fig. 5d (p. 8) | "Across nine default and zoom-in pairs, zoom-in lifts Acc by 2.65 to 9.75 points yet lowers H-GATE in every pair by 1.23 to 5.52" | source-verified |
| C7 | 在 80 个延迟目标（send-after-upload，全模型 Acc-S=100%）任务上，显式 wait 使 UI-Venus-2-9B Acc 0.0%→48.8%、H-GATE 30.2→46.3（耗时 0.5→3.5 s），优于靠推理等待的 Qwen3.5-9B-T（43.8% Acc, 12.7 s, 39.9 H-GATE） | causal-mechanism | Sec. 4.3 (p. 7–8) | "on 80 send-after-upload tasks... enabling an explicit wait response lifts UI-Venus-2-9B from 0.0% to 48.8% Acc and from 30.2 to 46.3 H-GATE" | source-verified |
| C8 | 成对人类偏好实验中，H-GATE 在 200 个随机样本上与评审多数票一致率达 84.00%（对比平均延迟 77.00%、Acc 60.75%），在 24 组与 Acc@Human 分歧对中获 92.5% 多数支持 | comparison | Sec. 4.4 (p. 8) | "H-GATE reaches 84.00% agreement with the majority vote on 200 random samples, compared with 77.00% for mean latency and 60.75% for Acc." | source-verified |
| C9 | 跨硬件效率分化：UI-Venus-1.5-8B 在 RTX 3090/4090/5090 上保持 37.6%–37.7% Acc-S，延迟 6.44→1.99→1.37 s，H-GATE 21.2→32.9→36.0；A100 上 30B-A3B 领跑 Acc（32.2%）而 8B 领跑 H-GATE（35.4） | comparison | Table 3 (p. 9), Sec. 4.5 (p. 9) | "UI-Venus-1.5-8B keeps an SS-E Acc-S of 37.6% to 37.7%... mean latency drops from 6.44 to 1.99 and 1.37 seconds and H-GATE rises from 21.2" | source-verified |
| C10 | H200 上 Qwen3.5-397B-A17B 部署于 8 张加速卡，而其余 6 个 GPU 平台仅评测单卡模型，因此与该模型的跨模型比较属于部署级比较，并未隔离纯稀疏架构效应 | benchmark-setting | Appendix K (p. 66) | "serves Qwen3.5-397B-A17B across eight accelerators, whereas the other six platforms evaluate only single-accelerator models. Comparisons... are therefore deployment-level comparisons" | source-verified |
| C11 | SS-E 数据分布明显偏斜：Windows 占 82.14%、单一 QHD 分辨率类别占 78.36%、Region Cropping 与 Carousel Timing 两类场景合计占 35.7%，手机与平板仅占 6.42% | benchmark-setting | Appendix K (p. 66) | "Windows accounts for 82.14% of tasks, a single QHD display class for 78.36%... phones and tablets for 6.42%... together hold 35.7% of tasks" | source-verified |

## Strengths & Weaknesses

**Strengths**
- **直击领域痛点的 Problem Formulation**：清晰指出了当前 GUI grounding 社区靠 extended reasoning 和 multi-crop zooming 刷静态 benchmark SOTA 的效率陷阱，将“是否做对”推进到“是否在人类可接受的时间窗口内做对”。
- **评测体系与指标设计扎实**：9,160 个真实录屏任务 + 5 个 benchmark 全量 11 名专家逐任务计时极具复用价值；H-GATE 通过样本级配对与连续时间平衡解决了长尾延迟被均值掩盖的问题，并通过人类偏好实验验证了其相对于 Acc、平均延迟及 `Acc@Human` 的判别优势。
- **机制拆解有洞察**：把失败清晰拆分为“空间定位”、“何时观测/显式等待”和“有效期内响应速度”三个正交能力，并用 send-after-upload 实验证明“靠观测显式等待”远比“靠 CoT 推理碰巧拖延”高效；同时揭示了 visual-token 裁剪与真实 wall-clock latency 之间的非单调脱节。

**Weaknesses & Limitations**
- **开环单帧回放的局限**：SS-E 是录屏回放且每次请求仅输入单帧无历史（Appendix K），无法衡量闭环执行中的多步误差累积、错误恢复，以及跨帧运动/状态变化感知（agent 只能从单帧画面推断动态事件）。
- **MoE 结论未做硬件成本归一化**：正文强调 `Qwen3.5-397B-A17B` 在 H200 上同时刷新精度与效率，但 Appendix K 明确披露该配置使用了 **8 张 H200**，而其他平台均为单卡部署。缺乏同算力/同卡数/同成本归一化对比时，该结果更像是“多卡部署级收益”，不能直接等同于 MoE 架构本身的纯粹效率优势。
- **数据集分布高度偏斜**：Windows 占 82.14%、单一 QHD 显示类别占 78.36%、移动端仅 6.42%，且仅 Region Cropping 与 Carousel Timing 两个场景就占去 35.7% 的任务，汇总总分（pooled SS-E）在相当程度上受这些高频子集主导。
- **H-GATE 在低准确率区的边界行为**：由于失败尝试仅扣除耗时、不加额外失败惩罚，一个“瞬间猜错”的模型 H-GATE 会趋近于中性参考值 `33.33`（Appendix K）；因此接近或低于 33.33 的分数必须结合 `Acc` 解读，否则可能把“极快乱猜”错判为优于“较慢但有一定准确率”的模型。此外，以 11 名高度熟练专家为基准使人机差距相对普通用户更为严苛。

## Mind Map
```mermaid
mindmap
  root((TimeToGround))
    Problem
      静态准确率掩盖推理时延与动态时效性
      Extended reasoning 与 zooming 换精度但拖慢响应
      均值指标丢失样本级正确性与耗时配对
    Method
      ScreenSpot-Efficiency 9,160 真实录屏任务
        Routine grounding 56.2%
        Time-sensitive grounding 43.8%
      11 名人类专家全量逐任务耗时基准
      H-GATE 指标
        样本级时间平衡与正确性联合打分
        33.33 中性基线 / 66.67 专家速度基线
    Results
      SS-E 人机鸿沟巨大 43.0 vs 66.2 H-GATE
      所有配置 Acc-S 到 Acc 下跌 5.5–14.3 pp
      Thinking 与 Zoom-in 普遍拉低 H-GATE
      显式等待优于靠推理顺带拖延
      最优模型随 GPU 硬件变化，多卡 MoE 具潜力
```

## Notes
