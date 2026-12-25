---
title: "Demystifying Thinking With Images"
authors: ["Bingyang Wang", "Xinyan Velocity Yu", "Yunjie Tian", "Haozheng Luo", "Di Fu", "Nuno Vasconcelos", "Yijiang Li"]
institute: ["Georgia Institute of Technology", "University of Southern California", "Independent Researcher", "Northwestern University", "University of California, San Diego"]
date_publish: "2026-12-08"
venue: "arXiv"
tags: [VLM, agentic-RL]
url: "https://arxiv.org/abs/2612.12272"
arxiv_id: "2612.12272"
doi:
cite_key: wang2026demystifying
code:
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-25"
---
## Summary
本文针对多模态推理中的 Thinking With Images (TWI) 范式，在推理期、SFT 与 RL 训练期对 grounding、focus、referring 及多轮交互进行了系统消融（覆盖 Thyme SFT、DeepEyes、Chain-of-Focus 三个代表性框架及 HART 的降分辨率 RL 配方，共 13 个 benchmark 与受控分辨率实验）。研究发现 TWI 并非通用的多模态推理脚手架，而是一种习得的**分辨率缺口填补策略（learned resolution gap-filling strategy）**：其增益仅出现在高分辨率图像且随输入与裁剪源之间的分辨率差增大，同时现有模型大部分 grounding 调用发生在无需 TWI 即可答对的题目上。通过仅对真正缺乏细节的样本施加降分辨率训练或可选 grounding 奖励，可显著降低推理期 grounding 次数而几乎不损准确率。

## Problem & Motivation
标准 VLM 通常在单次前向中将整张图像编码为固定预算的 visual tokens，导致高分辨率细节在编码阶段丢失。Thinking With Images (TWI) 借鉴人类视觉搜索，引入“定位区域（grounding）→ 裁剪放大（focus）→ 基于裁剪图继续推理（referring）”的多轮交互流程，在 SFT 与 RL 下均取得了显著的 benchmark 提升。

然而，TWI 究竟为何有效一直缺乏机理解构：其增益究竟来自多轮测试时计算（test-time compute）、干扰物抑制、显式定位，还是裁剪图带来的额外高分辨率像素？如果不拆解这三个显式组件与分辨率/多轮交互等隐式因素，就无法判断 TWI 是通用视觉推理机制，还是特定分辨率约束下的权宜方案，也难以指导高效多模态系统的设计。

## Method
作者将单步 TWI 形式化为三个顺序依赖组件，并将多轮交互与分辨率作为独立控制变量：
1. **三组件与分辨率形式化**：给定输入图像缩放函数 $R_{\text{in}}(I)$ 与裁剪源图像 $S$（默认 $S=I$），单步 TWI 包含：① **Grounding** $b = \Phi(q, R_{\text{in}}(I))$；② **Focus** $C = R_{\text{crop}}(S_b)$；③ **Referring** $a = \Phi(q, R_{\text{in}}(I), b, C)$。据此提出两个核心问题：(Q1) 输入图像需保留多少细节才能定位证据？(Q2) 裁剪图有效是因为补充了输入缺失的细节，还是任何返回图像均可？
2. **七种渐进消融条件（Test-Time & Training-Time）**：从完整管道逐步简化至直接问答：
   - **Full TWI**：完整三组件 + 多轮交互。
   - **Focus 替换三变体**（保留 grounding 与 referring）：返回原图（`Crop → whole image`）、仅保留框内区域且框外涂黑（`Crop → background blacked out`，不放大）、返回同尺寸纯黑图（`Crop → black image`，移除全部视觉内容）。
   - **Grounding only**：保留定位输出，但移除 focus 与 referring（不返回图像）。
   - **VQA + multi-turn re-think, no TWI**：移除全部 TWI 组件，仅保留多轮文本推理。
   - **Direct VQA**：单轮直接问答。
   这七种条件不仅在已训练 checkpoint 的推理期执行，也从训练第一步起分别复训 SFT（Thyme SFT）与 RL（DeepEyes、Chain-of-Focus）模型（均基于 Qwen2.5-VL-7B）。
3. **受控分辨率与直接分辨率干预**：
   - 选取长边 $\ge 7,680$ px 的 2,105 道单图题（重点在 HRBench8K 的 151 道单场景目标搜索题），通过 Lanczos 重采样在 256 / 512 / 1,024 / 3,840 / 7,680 px 五档分辨率下独立控制输入分辨率与裁剪源分辨率（resolution gap = 裁剪源长边 / 输入长边）。
   - **推理期超分（Super-Resolution）**：在 V*Bench 降采样图上用 Swin2SR（4×）或 bicubic 分别放大输入图或裁剪图，检验像素供给机制。
   - **训练期降采样与按需 Grounding（Efficiency Control）**：在 Thyme SFT 中分四档控制降采样范围（原始配方、全部样本降为 1/4 宽高、仅 80,395 条需 grounding 样本降采样、以及将需 grounding 样本与其全分辨率直答副本配对训练）；在 HART RL 设置中对比强制 grounding 与仅在 base model 降分辨率答错时奖励 grounding 的 optional grounding 策略。

## Key Results
实验覆盖 13 个 benchmark（4 个高分辨率集：HRBench8K、HRBench4K、MME-RealWorld-Lite、V*Bench，平均面积 $\rho \in [3.5, 38.7]$ Mpx；9 个通用集：RealWorldQA、MMVet、MMMU、MathVista、MathVision、POPE、SEED-Bench、MMStar、MMBench；消融使用每集固定 300 题抽样及 V*Bench/MMVet 全集）。

1. **通用基准无需 TWI，高分辨率基准中 Grounding 贡献主导（推理期）**：
   - 在 9 个通用 benchmark 上，Direct VQA 平均准确率比 Full TWI **高 1.38%**，且在 DeepEyes 和 CoF 上均单独优于 Full TWI。
   - 仅在 4 个高分辨率 benchmark 上 Full TWI 占优，平均超出 Direct VQA **6.45%**（Thyme SFT 高出 **12.62%**）；而不带 TWI 的多轮 re-think 对 DeepEyes 和 CoF 提升均不足 **1.00%**，排除“多轮测试时计算”解释。
   - 移除 referring（Grounding only）在高分辨率集上平均仅掉 **2.44%**（Thyme SFT 掉 **4.92%**、在 V*Bench 掉 **8.55%**，DeepEyes 几乎无影响），说明仅 grounding 就保留了大部分增益（Thyme SFT 保留 12.62% 中的 **7.71%**，DeepEyes 保留全部）。用三种替代图替换 focus 在两组 benchmark 上平均变化均不超过 **0.95%**。
2. **增益由分辨率缺口（Resolution Gap）驱动，受限于最低定位分辨率**：
   - 在 HRBench8K 的 151 道单场景搜索题上，固定裁剪源为 7,680 px，将输入从 3,840 px 降至 512 px（gap 从 2× 扩至 15×），TWI 相对无 TWI 的增益在 CoF 上从 **1.99%** 升至 **13.25%**，在 DeepEyes 上从 **1.99%** 升至 **11.70%**；继续降至 256 px（30×）时因输入过于模糊难以定位，增益回落至 **7.28%** 与 **8.83%**。
3. **大量 Grounding 调用属于冗余开销**：
   - 即使关闭 TWI，同一已训练模型在自身触发 grounding 的题目上原本就能答对 **61.45%**（Thyme SFT，grounding 率 73.47%）、**73.97%**（DeepEyes，100.00%）和 **74.33%**（CoF，40.33%）。
4. **Focus 的核心作用建立在训练期，RL 对 SFT 后定位能力改动极小**：
   - 从头按消融条件训练后，高分辨率集上相对 Direct-VQA 训练模型，Full TWI 为 **+4.00%**，Focus 替换平均为 **+3.16%**，Grounding-only（Thyme SFT 与 DeepEyes）为 **+2.77%**。
   - 替换 focus 在训练期的平均掉点（**−0.84%**）大于推理期（**−0.50%**），说明训练期正确的 crop 反馈对习得高分辨率优势必不可少。
   - 在 V*Bench 定位质量上，已发布 checkpoint 的 CoF SFT 与 RL 平均 IoU 分别为 **0.503** vs **0.499**，Thyme SFT 与 RL 首个定位框命中目标中心比例（centre measure）分别为 **60.54%** vs **58.33%**。
5. **超分与全量降采样无法特异增强 TWI**：
   - V*Bench 上 4× 超分裁剪图反而使 DeepEyes 掉 **0.87%**、CoF 掉 **3.49%**；超分输入图使 DeepEyes 涨 **12.04%**、CoF（输入+裁剪）涨 **8.03%**，但对无 TWI 的 base model 提升更大（**+15.01%**），且 bicubic 在 12 个输入条件中有 11 个持平或优于 Swin2SR。
   - 复现 HART 的全量降采样强制 grounding RL 后，目标覆盖率从 **50.66%** 升至 **68.91%**，但平均 IoU 从 **0.319** 降至 **0.238**，表明模型只是画了更大的框而非更准的框。
6. **按需降采样与可选 Grounding 显著提升效率**：
   - Thyme SFT 仅对 80,395 条需 grounding 样本降采样，8 个 benchmark 上每题 grounding 步数从 **0.88** 降至 **0.62**，准确率 **70.93%** vs **71.50%**（符号检验 $p=0.422$）；采用配对训练（同一题给降分辨率 grounding 与全分辨率直答）后，7 个 benchmark 上步数从 **0.70** 降至 **0.32**，准确率 **70.02%** vs **71.27%**（$p=0.125$）。
   - HART RL 引入 optional grounding 奖励后，在 MME-RealWorld-Lite 与 TreeBench 上 grounding 率从 **99.96%** 降至 **61.92%**，准确率反而从 **34.98%** 升至 **41.74%**。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 推理期 9 个通用 benchmark 上，Direct VQA 平均比 Full TWI 高 1.38%，且在 DeepEyes 与 CoF 上均单独胜出 | comparison | Section 3.4, p. 3; Section 4.1, p. 4, Fig. 3(a) | "direct VQA is 1.38% more accurate than the full pipeline when averaged over the three frameworks ... outperforms the full pipeline for both DeepEyes and CoF individually." | source-verified |
| C2 | 推理期 4 个高分辨率 benchmark 上，Full TWI 平均超 Direct VQA 6.45%（Thyme SFT 为 12.62%）；无 TWI 多轮 re-think 对 DeepEyes 与 CoF 提升 <1.00% | number | Section 3.4, pp. 3–4; Section 4.1, p. 4, Fig. 3(b) | "exceeds direct VQA by 6.45% on average and by 12.62% for Thyme SFT. Further rounds ... raise accuracy ... by less than 1.00% for DeepEyes and CoF" | source-verified |
| C3 | 推理期移除 referring 在高分辨率集上平均降 2.44%（Thyme SFT 降 4.92%，其 V*Bench 降 8.55%），保留 Thyme SFT 12.62% 增益中的 7.71% 及 DeepEyes 全部增益；替换 focus 平均变化 ≤0.95% | causal-mechanism | Section 4.1, pp. 4–5, Fig. 4 | "returning no image reduces accuracy by 2.44% on average. Thyme SFT ... loses 4.92% ... and 8.55% on V*Bench ... 7.71% of 12.62% ... more than 0.95%" | source-verified |
| C4 | HRBench8K 151 道受控分辨率题上，裁剪源固定 7,680 px，输入从 3,840 px 降至 512 px（gap 2×→15×）使 TWI 增益在 CoF 从 1.99% 升至 13.25%、DeepEyes 从 1.99% 升至 11.70%，256 px（30×）时回落至 7.28% 与 8.83% | causal-mechanism | Section 4.2 & 4.3, p. 5, Fig. 6(c) | "raises the gain over the same model without TWI from 1.99% to 13.25% for CoF and from 1.99% to 11.70% for DeepEyes." | source-verified |
| C5 | 无 TWI 时，同一训练模型在自身触发 grounding 的题目上已答对 61.45%（Thyme SFT，grounding 率 73.47%）、73.97%（DeepEyes，100.00%）和 74.33%（CoF，40.33%） | number | Section 4.4, pp. 5–6, Table 1 | "Without TWI, Thyme SFT answers 61.45% of its grounded questions correctly, DeepEyes 73.97% and CoF 74.33%." | source-verified |
| C6 | 高分辨率集上替换 focus 在训练期平均变动 −0.84%，大于推理期 −0.50%；相对 Direct-VQA 训练模型，Full TWI +4.00%，focus 替换 +3.16%，grounding-only（Thyme SFT 与 DeepEyes）+2.77% | comparison | Section 5, pp. 6–7, Fig. 7 & Fig. 8(b) | "full pipeline is 4.00% above the direct-VQA model, the focus-replaced models 3.16% and the grounding-only models 2.77% ... −0.50% ... −0.84%" | source-verified |
| C7 | V*Bench 触发 grounding 的题目上，已发布 CoF SFT 与 RL 平均 IoU 为 0.503 vs 0.499，Thyme SFT 与 RL 首个定位框命中中心率为 60.54% vs 58.33% | number | Section 5, p. 7 | "mean IoU of 0.503, and the released CoF RL checkpoint with 0.499 ... 60.54% of the grounded questions after SFT and in 58.33% after RL" | source-verified |
| C8 | V*Bench 4× 超分实验中，超分裁剪图使 DeepEyes 降 0.87%、CoF 降 3.49%；超分输入使 DeepEyes 升 12.04%、CoF（输入+裁剪）升 8.03%，但无 TWI base model 升 15.01%，bicubic 在 11/12 输入条件持平或优于 Swin2SR | causal-mechanism | Section 6.1, p. 7, Fig. 9(a) | "lowers accuracy by 0.87% for DeepEyes and by 3.49% for CoF ... improves DeepEyes by 12.04% ... CoF by 8.03% ... base model without TWI by 15.01%" | source-verified |
| C9 | 复现 HART RL 阶段时，目标覆盖率从 50.66% 升至 68.91%，但平均 IoU 从 0.319 降至 0.238 | number | Section 6.2, p. 8 | "In our reproduction of its RL stage this share rises from 50.66% to 68.91%, but the mean IoU falls from 0.319 to 0.238" | source-verified |
| C10 | Thyme SFT 仅降采样 80,395 条 grounding 样本使步数从 0.88→0.62（70.93% vs 71.50%，p=0.422）；配对运行步数 0.70→0.32（70.02% vs 71.27%，p=0.125）；HART 可选 grounding 率 99.96%→61.92% 且准确率 34.98%→41.74% | comparison | Section 7, pp. 8–9, Fig. 10(a) | "0.62 grounding steps per question instead of 0.88, at an accuracy of 70.93% compared with 71.50% ... sign-test p = 0.422" | source-verified |

## Strengths & Weaknesses
**Strengths**：
- **实验设计极度克制且因果解耦清晰**：不仅做推理期消融，还从第一步重训 SFT/RL 全部消融变体，并在附录完整复现了四个基线框架（误差均在 0.17%–2.65% 内），排除了“复现不准”或“仅测试时分布偏移”的干扰。
- **反直觉且具有指导意义的核心结论**：将 TWI 从模糊的“拟人视觉思维链”去魅为“分辨率缺口填补策略”，并揭露了 HART 覆盖率指标被放大框刷高（coverage 升而 IoU 降）的 reward hacking 现象，以及当前模型 60%–74% 以上的冗余 grounding 浪费。
- **从诊断延伸到可执行改进**：配对降采样（paired SFT）与基于 base model 错误驱动的 optional grounding RL 简单直接，为高效自适应视觉搜索提供了清晰基线。

**Weaknesses & 边界**：
- **单一基座模型与尺度局限**：所有实验均基于 `Qwen2.5-VL-7B`，结论在更大参数量模型、不同视觉编码器（如原生更高动态分辨率上限）或闭源前沿模型（如 o3 的原生态图像操作）上是否完全一致仍有待验证。
- **任务类型覆盖边界**：本文聚焦的是“裁剪放大（crop-and-zoom）”型 TWI，未涵盖需要代码绘图、几何辅助线、图像旋转/对比度增强等真正改变视觉表征或构造中间外部记忆的广义工具型 TWI（Thyme 虽支持代码，但本文主要分析 crop 机制）。
- **消融样本量抽样**：为控制重训评测成本，13 个 benchmark 中有 11 个使用 300 题固定子集（V*Bench 和 MMVet 为全集），部分细微差异（如 ±0.5%–1.0%）可能受子集方差影响。

## Mind Map
```mermaid
mindmap
  root((DemystifyingTWI))
    Problem
      TWI机理不明
      多轮计算 vs 干扰抑制 vs 像素分辨率
      冗余grounding开销高
    Method
      三组件拆解: Grounding / Focus / Referring
      七种渐进消融: 推理期 + SFT/RL训练期
      受控分辨率实验: 5档尺寸与Resolution Gap
      直接干预: Swin2SR超分 / 降采样 / 可选Grounding
    Results
      通用基准Direct VQA反超1.38%
      高分辨率增益随Resolution Gap增大
      推理期替换Focus影响<0.95%, 训练期掉点更大
      61%-74%的Grounding发生在原已答对题目
      按需降采样与Optional Grounding大幅降调用不损精度
```

## Notes
- Project page: https://irisicy4.github.io/DemistifyTWI
- 对 GUI Agent / VLM 方向的启发：高分辨率桌面截图中，crop-and-zoom 是否同样本质是 resolution gap-filling？如果模型在全屏截图下已具备足够定位分辨率，按需触发局部放大（而非每步强制 zoom）或动态 token 分配可能比无脑多轮 TWI 更具性价比。
