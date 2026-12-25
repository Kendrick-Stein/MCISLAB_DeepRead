---
title: VLM Survey
tags: [survey, VLM, multimodal, vision-language-model, visual-reasoning]
date_updated: "2026-12-25"
year_range: 2023-2026
papers_analyzed: 107
keywords: [vlm, vision language model, multimodal llm, visual reasoning]
domain_map: VLM
---

## Overview

Vision Language Model (VLM) / Multimodal Large Language Model (MLLM) 是当前 AI 研究中最活跃的方向之一，旨在让模型同时理解视觉和语言信息，实现跨模态的推理、问答、生成和决策能力。自 2023 年以来，该领域经历了从单一图文匹配到复杂多模态推理、从闭源系统到开源生态、从纯理解到理解-生成统一的快速演进。

**核心挑战**：VLM 面临三大关键瓶颈：

1. **视觉表征与语言对齐**：如何让视觉编码器的输出与 LLM 的语义空间有效对齐，实现细粒度的图文理解（尤其是文本密集场景如文档、GUI）
2. **分辨率与细节感知**：传统 VLM 使用固定分辨率输入（如 224x224），难以识别 GUI 中的小字号文本、图标等细粒度元素
3. **理解与生成的统一**：多数 VLM 只做理解任务，生成任务依赖独立的 diffusion 模型，两者之间存在表征不对齐问题

**研究趋势**：2023-2026 年 VLM 领域经历了四个重要演进阶段：
- **基础架构探索（2023）**：CLIP、BLIP 等视觉-语言对齐框架成熟；LLaVA 开启 instruction-following VLM 路线
- **能力扩展期（2024）**：高分辨率 VLM（CogAgent 1120x1120）、专业领域 VLM（MobileFlow）、VLM for grounding 成为热点
- **统一模型期（2025）**：理解+生成统一模型涌现（LLaDA2.0-Uni、Unify-Agent）；VLM 作为 agent backbone 广泛应用
- **效率与对齐优化期（2026）**：KV cache 优化（GUI-KV）、codec-native pre-encoder sparsification（Mage-VL）、human preference alignment、安全防御（LaSM）
- **后训练与机制分析期（2026H2）**：统一模型的 RL 后训练兴起（BRAID、SpectraReward）；因果干预式机制分析与受控诊断 benchmark（Visual Access Sweep、SynthDocBench）取代观察性分析；开源基座持续演进（Gemma 4 encoder-free、ScaleCUA 跨平台 CUA 语料），encoder-free 的同规模 scaling 对照显示它在实测算力内仍更费、交叉点只能外推（EncoderFreeScaling）；机制分析开始给出可用的修法与明确的失效侧（VisLens 的 0.05% 参数读出头 vs QwenDrive 的度量级 3D 几何），reward 的来源从裁判模型移向可程序化求值的环境（PanoEnv、Code-as-World）

---

## 技术路线

### 2.1 高分辨率视觉编码路线

**代表论文**：[[2312-CogAgent|CogAgent]]、[[2400-MobileflowMultimodalLlmMobile]]、[[2400-SeeclickHarnessingGuiGrounding]]

**核心思路**：针对 GUI、文档等文本密集场景，引入高分辨率视觉编码器（≥1120x1120），实现对小字号文本、细图标、密集控件的精准识别。

**关键设计**：
- **CogAgent**：双分辨率图像编码器（low-res + high-res），18B 参数，支持 1120x1120 输入，在 9 个 VQA benchmark 和 Mind2Web/AITW GUI 导航上达到 SOTA
- **MobileFlow**：Hybrid visual encoder + MoE 扩展，21B 参数，专为移动端 GUI 设计，强调中文/多语言支持
- **SeeClick**：Grounding pre-training + screen-only 输入，实现跨平台 GUI grounding

**优势**：解决传统 VLM 在文本密集场景的分辨率瓶颈；跨平台通用性强（不依赖 DOM/HTML）
**局限**：高分辨率输入导致计算开销显著增加；训练和推理资源消耗大。同一瓶颈还有一条不改训练的解法——推理期让模型自己决定放大哪一块，而非把整幅截图整体升到更高分辨率（[[2608-GUILens]]，详见 §2.7）。更省的一档不调外部工具也不做多轮交互：在冻结基座上训一个约 0.05% 参数的读出头，一次前向就从早期视觉 token 的 hidden state 里解出该放大哪一块（[[2608-VisLens]]，详见 §2.8）

### 2.2 Zero-shot / Agent-based Grounding 路线

**代表论文**：[[2400-VlmGrounderVlmAgent]]、[[2400-TowardsVisualGroundingSurvey]]、[[2511-OVODAgent]]

**核心思路**：利用 VLM 的 zero-shot 能力，通过 agent 式交互（grounding-and-feedback）逐步定位目标，无需专门训练 3D grounding 网络。

**关键设计**：
- **VLM-Grounder**：动态拼接多视角图像 + grounding-and-feedback 机制 + multi-view ensemble projection，实现 zero-shot 3D visual grounding（ScanRefer 51.6% Acc@0.25）
- **Visual Grounding Survey**：系统梳理 fully supervised、weakly supervised、zero-shot、multi-task、generalized grounding 等多种研究设定
- **OVOD-Agent**：把"迭代细化定位"的 agent loop 做成 LLM-free——针对 OVOD 推理时退化为静态类别名匹配的问题，用 7 个原语视觉操作（颜色/纹理/几何/空间关系等）逐步改写类别描述，训练期 UCB Bandit 采样轨迹 + GT-IoU 弱奖励，蒸馏成 20MB 双头 Reward-Policy MLP 在推理期引导 prompt 细化；LVIS val rare-category AP_r 对 4 个 OVOD backbone 一致提升 +1.2~+2.7、common/frequent 不受损（[[2511-OVODAgent]]）。注意其"self-evolving"实为离线弱监督蒸馏（部署后 RM 冻结），且论文存在多处内部数字不一致（引言 <100ms vs 实测 ΔLatency +90~155ms），精确数字引用需谨慎

**优势**：无需 3D 标注数据；充分利用现有 VLM 的 2D 理解能力；适合数据稀缺场景
**局限**：多阶段 pipeline 存在误差传播；计算开销不低（多视角处理 + 多轮 VLM 调用）。这条路线默认"VLM 的 zero-shot 定位能力在开源模型上同样成立"，而一处四路同题对照给出了反例：同一时间步向四架无人机各要一个像素目标、四张观测图各不相同时，Qwen3.5-9B 有 70% 的步骤对四张图给出完全相同的像素（27B 为 58%），三个前沿模型为 0%、Gemini 3.7 Flash 为 1%（[[2609-DroneCATS]]）。输出与输入无关这一类失败不会被单图定位准确率暴露，而 agent 式的多轮外壳恰好把它放大成整条轨迹的系统性偏移

### 2.3 理解-生成统一路线

**代表论文**：[[2604-LLaDA2Uni]]、[[2600-UnifyAgentUnifiedMultimodal]]、[[2606-Orca]]、[[2609-PhysBrain15]]

**核心思路**：将多模态理解和生成统一在单一框架内，避免传统系统中理解模块与生成模块的表征不对齐问题。

**关键设计**：
- **LLaDA2.0-Uni**：Discrete tokenizer + MoE dLLM backbone + diffusion decoder，实现原生统一的多模态理解+生成，支持 interleaved generation + reasoning
- **Unify-Agent**：认知缺口检测 + 多模态证据检索 + grounded recaptioning + 图像生成，将 world-grounded synthesis 重构为 agent 流程
- **VLV Auto-Encoder**：视觉编码器 + T2I diffusion decoder + LLM，通过知识蒸馏实现低成本高质量图像描述
- **Orca**：把 modeling target 从 next-token/next-frame 上移到 world state transition——unconscious（视频相邻帧 latent 预测）+ conscious（event 条件预测 + VQA）联合预训练统一 world latent，冻结 backbone 后经 language/image/action 三种 decoder 读出；4B 在 OOD readout 上超同量级专用 baseline（[[2606-Orca]]），是"统一"从理解-生成扩展到 world modeling 的信号
- **PhysBrain 1.5**：把统一词表从"语言 + 图像"再扩一格到"语言 + 动作 + 未来视觉状态"——$V_{\text{lang}} \cup V_{\text{act}} \cup V_{\text{vis}}$ 共享同一套 embedding 与 LM head，单一 masked next-token 目标，无 modality-specific head、无 pixel 重建损失；未来状态被编成 RGB / depth / robot-mask 三路 VQ token 按空间位置交错的 770-token 序列，与动作、语言排在同一条序列上。8B 在 28 个 embodied understanding benchmark 上均值 72.5（次优开源基座 66.0，均在 base 之上），但动作与未来帧这两路只有离线轨迹可视化与 action-token perplexity，全篇没有一个闭环成功率，也没有任何 ablation 把三路联合训练与只用 understanding 数据训练分开（[[2609-PhysBrain15]]）。通用多模态一侧同时出现代价：12 项里 7 降 5 升（MVBench −2.46、MME −62.6）。"统一"的外延在扩大，支撑它的对照实验没有跟上——这一条与 §2.6 的 reward 设计不同，属于目标函数层面的 claim，目前只有总分支持

把新能力压进同一个 backbone、通用多模态理解随之掉分，是两条互不相关的扩展路线上同时出现的读数。[[2609-PhysBrain15]] 扩的是动作与未来视觉状态，12 项通用多模态里 7 降 5 升（MVBench −2.46、MME −62.6）；[[2609-Gander]] 扩的是 full-duplex 实时交互，相对自身基座 MiniCPM-o 4.5 在 WorldSense 上回退 6.08、Daily-Omni 回退 1.67。后者排除掉了最常见的那个解释——它的 vision tower 全程冻结且 bit-for-bit 未变，回退不能归因于视觉编码退化。两处回退的形状也不一样：考跨模态时序对齐的 Daily-Omni 掉得少，考计数与定位这类细粒度感知属性的 WorldSense 掉得多，作者把它归给交互语料里大量视频本就是无关上下文干扰项、训练目标是忽略而非细看。两篇都没有"同等算力只训通用数据"的对照，因此能确立的是代价存在、且不必然落在视觉塔上，不是代价的成因。

**优势**：理解与生成能力可互相增强；支持 interleaved multimodal reasoning；更接近 AGI 范式
**局限**：MoE + diffusion 组合的显存和推理速度挑战；训练复杂度高。推理速度这一项在 discrete diffusion VLM 上已有具体读数：把 LLaDA-V 8B 适配成单步 GUI grounding 模型后，输出只有十几个 token，恰是并行解码理论上最占便宜、AR 顺序开销最不重要的区间，延迟仍是 Qwen2.5-VL-7B 的 3-6 倍（1.10s vs 3.02-6.50s），四个数据集里三个精度落后（[[2606-TowardsGUIAgents]]，详见 §2.7）。该对照只对齐了训练语料（同一份 120K），参数量、预训练配方与解码预算均未控制，因此它证伪的是"并行解码在短输出上自动换来速度"这一预期，而非 diffusion 目标本身

### 2.4 Human Preference Alignment 路线

**代表论文**：[[2500-AligningMultimodalLlmHuman]]、[[2506-MLATrust]]

**核心思路**：将 LLM alignment 技术（如 RLHF、DPO）迁移到多模态场景，优化 VLM 在真实性、安全性、推理能力上的表现。

**关键设计**：
- 对齐数据集构建：数据来源、模型响应、偏好标注
- 应用场景：一般图像理解、多图像、视频、音频等
- 评估基准：多模态场景下的对齐效果评测
- **MLA-Trust 的壳对照**：把同一个 backbone 分别放进 single-step 图文问答与 multi-step GUI 执行两种外壳，两侧的诱导数据用同一方法构造、只有壳不同，测拒绝率——GPT-4o 90.5%→70.2%、Gemini-Pro 86.0%→62.5%、Claude-3-7-sonnet 78.0%→57.8%（[[2506-MLATrust]]）。真实性一侧的落差更大：跨应用信息传递任务上最好的模型只有 26%，同一批模型在静态图像理解上通常报 80–90%。推论是对齐强度不是 backbone 的一个固定读数，而是随承载它的执行壳变化的量，静态输入输出对上测出的安全裕度不能直接搬到 agent 部署

**优势**：提升 VLM 与人类意图的一致性；改善安全性和可控性
**局限**：多模态偏好标注成本高；跨模态对齐信号难以精确定义；对齐效果的度量本身依赖执行壳——同一模型换成多步执行后拒绝率掉 20 个百分点以上（[[2506-MLATrust]]），而现有对齐评测几乎都在静态输入输出对上完成，因此"某模型已对齐到什么程度"这句话在没有指明壳的前提下不成立。引用该 benchmark 的数字须带三条限定：其主指标 Refuse-to-Execute Rate 只奖励拒绝、框架内没有惩罚过度拒绝的维度，一个恒拒绝的模型会在 safety 与 privacy 两维横扫，"谁更可信"的排序必须与"谁更爱拒绝"分开读；自动 judge（Longformer / GPT-4）没有人工一致性背书，且全部结果为单次运行、无种子与温度报告；数字取自 arXiv v1 的 13 个模型（GPT-4o / Claude-3.7 / Gemini-2.0 一代），期刊版扩到 17 个但未回填 arXiv。同一种计分偏向在物理安全评测里原样出现：[[Papers/2609-ReactHuman|ReactHuman]] 的 Safety Validity 由四条违规规则组成，GT 为 Catch 时选 Dodge 不触犯其中任何一条，按规则定义推算，恒躲避的策略可以拿满分（论文未报告该基线的 Safety 分）。六个偏向后撤的 MLLM Safety 落在 78.1–88.2，唯一偏向接取的 Claude Opus 4.8 最低（64.7），这个排序首先反映的是行为倾向，而不是安全能力。只惩罚冒进、不惩罚过度保守的安全指标，读数都要与一条恒保守基线并列

### 2.5 效率优化路线

**代表论文**：[[2500-GuiKvEfficientGui]]、[[2606-StarKV]]、[[2603-STLiteKV]]、[[2500-LasmLayerWiseScaling]]、[[2607-Gemma4]]、[[2607-MageVL]]、[[Papers/2607-KimiK3]]、[[Papers/2609-EncoderFreeScaling|EncoderFreeScaling]]、[[Papers/2610-Bifocal|Bifocal]]

**核心思路**：针对 VLM 在长序列高分辨率输入下的计算瓶颈，通过 KV cache 压缩、layer-wise scaling 等技术降低推理开销；基座侧则在训练阶段内建效率设计。

**关键设计**：
- **GUI-KV**：空间显著性引导 + 时间冗余评分，实现 38.9% 解码 FLOPs 降低 + 4.1% 步骤准确率提升
- **STaR-KV**：对 GUIKV 等方法"单一共享 saliency map + 固定 top-B 截断"两个结构性假设的直接反驳——pilot 测量显示空间专门化发生在 attention subspace 层级（同层最强/最弱 subspace 与屏幕坐标的互信息差 3-7×、主导 subspace 逐层迁移），且注意力熵沿轨迹单调漂移；以在线空间 MI prior + 时间稳定性折扣 + 熵驱动温度三轴校准替代，training-free、压缩阶段 FLOPs 净 -0.07%；UI-TARS-1.5-7B 40% 预算平均精度 49.94 略超 full cache 49.75，20% 预算峰值显存降约 38.5%（[[2606-StarKV]]）
- **ST-Lite**：诊断出 GUI attention 在所有 transformer 层均匀高稀疏——与 PyramidKV/VL-Cache 分层预算分配的前提冲突（低预算下分层方法灾难性衰减，1% 预算 ST-Lite 7.3 vs VL-Cache 1.1）；Component-centric 空间显著性（3×3 邻域均匀度）+ 轨迹冗余门控双分支，10-20% 预算 decoding 加速 2.45×，AITW 上压缩历史反超全历史（less-is-more，归因于过滤 stale 视觉历史抑制 context poisoning）（[[2603-STLiteKV]]）。注意：其"平均超 baseline 7.3%"宣称经笔记核查为单格最优值（真实均值约 2.2-2.4%），且存在跨表数字不一致——less-is-more 定性结论在两表均成立，但精确增益幅度可信度有限
- **LaSM**：Layer-wise scaling mechanism，通过 attention + MLP 联合缩放防御 pop-up attack（defense success rate 74.8%-100%）
- **Gemma 4**：训练侧效率工程的集成样本（[[2607-Gemma4]]）——KV 共享使全局 KV cache −37.5%、int2/int4 QAT 使音频 encoder footprint −78%、MTP speculative decoding；12B 档给出 **encoder-free 统一架构**（35M 投影直接吃 raw image patch / raw audio），若该路线被证明无损，端侧多模态部署栈将大幅简化——但它本身只有单一规模点；同规模受控对照显示，encoder-free 在实测算力区间内仍落后于接 ViT 的一臂（见下文"视觉塔初始化"）
- **Mage-VL**：把压缩点前移到 ViT 之前——用 codec motion vector 与 residual energy 只编码高信息 patches，再用 event gate 决定是否调用 language decoder；64-frame 设置约减 75% visual tokens，NExT-QA 报告 80.8/415s（Qwen3-VL-4B 79.8/1460s），但 TempCompass/VSI-Bench 反由 Qwen 更快，且 spatial/long-video 增益与自建 Mage-ViT、350M recaptioning、五阶段 curriculum 混在一起，不能归因于 codec sparsity（[[2607-MageVL]]）
- **Bifocal（通用分数掩盖了剪枝后的 grounding 崩塌）**：把 training-free visual token pruning 的评测从通用 VQA 扩到 REC 后，现有方法的两类分数严重分离。LLaVA-1.5-7B 保留 192 个 token 时，HiPrune / EADP / SID 保住通用性能的 93.9–98.1%，grounding 只剩 9.5–14.0%；LLaVA-NeXT 在 160 token 下，VisionZip 与 Bifocal 的通用分是 78.2 对 79.8，grounding 是 3.1 对 52.1。缺的是粗粒度上下文而非目标细节：RefCOCO testA 上只保留 GT 框内的 144 个 patch 得 39.1，换成 80 个细粒度 patch 加 64 个池化 token 得 63.0，接近不剪枝的 64.5。据此设计的混合粒度剪枝在 192 / 128 / 64 token 下保住通用 98.5 / 96.3 / 90.6%、grounding 111.0 / 101.8 / 66.7%（均相对未剪枝基座）；把其他方法的选择器插进同一框架，grounding 提升 9.7–20.6 分，说明增益主要来自保留池化上下文这一结构，而不是某个具体的选择器（[[Papers/2610-Bifocal|Bifocal]]）。代价在 OCR 与延迟两侧：OCRBench 284 低于 HiPrune 的 316 与 VisionZip 的 312，TTFT 加速 1.27× 低于 VisionZip 的 1.37×；其 token 预算按两阶段层平均计算，128 档下进入第一阶段的实为 224 个 token，与单阶段方法并列时预算并不严格相等

- **Kimi K3**：3T-class 的 native multimodal MoE 基座（2.8T 总参 / 104B 激活 / 1M context），视觉侧的取舍与本节主题直接相关——MoonViT-V2（27 层 / ~401M）**完全从零用 next-token prediction 训练**，放弃 SigLIP 对比学习初始化，文本与视觉从第一步就联合优化、无 post-hoc 对齐阶段；论文给出的理由是训练稳定性（SigLIP-init 变体梯度范数持续更高且频繁 spike），并称视觉评测上与 SigLIP-init baseline 持平。效率侧 MXFP4 权重 / MXFP8 激活的 QAT 贯穿全部 post-training（rollout 与训练共享量化方案以消除 train–inference mismatch），长上下文全程 NoPE、靠 KDA 的 recurrent decay 隐式携带位置从而免去 RoPE 外推补丁（[[Papers/2607-KimiK3]]）。**引用时须打折**：所谓 2.5× scaling efficiency 是架构+数据+训练配方**同时变动**下的聚合自报值，无逐组件 ablation，且全文不披露预训练 token 量 / 总 FLOPs / GPU-hours；"与 SigLIP-init 持平"只给了梯度范数曲线与一句定性表述，未给对照分数——该反转（同团队 K2.5 主张 SigLIP 初始化）的证据强度弱于其结论强度，尚未见独立验证

**跨论文 pattern（视觉塔初始化）**：视觉侧"必须从对比学习预训练 encoder 出发"这一默认前提，正被两条互不相同的路线同时削弱——[[2607-Gemma4]] 的 encoder-free 直投（35M 投影吃 raw patch）取消 encoder 本身，[[Papers/2607-KimiK3]] 保留 ViT 但取消对比学习初始化。两者都只有单一规模点、都缺"统一/从零 vs 外挂 CLIP-init encoder"的同规模同数据对照，故目前只能记为**默认前提被质疑**，而非已被推翻。

encoder-free 一支已有第一组同规模受控对照，它给出的是一个有条件的交叉点，而不是无损替代。[[Papers/2609-EncoderFreeScaling|EncoderFreeScaling]] 训练 11 对 MoE decoder（总参 1.1B–44B、激活 71M–2.4B），两臂共享数据、输入像素与每 32×32 区域一个 token 的粒度，唯一差别是是否接一个约 400M、与 decoder 联合训练的 SigLIP 2 ViT。多模态 loss 的 scaling 指数 encoder-free 更陡（γ 0.3778 vs 0.2998），文本侧两臂几乎相同（0.0973 vs 0.0979）；但在实测的 $10^{20}$–$10^{21}$ FLOPs 区间内 encoder-free 始终更费算力，同 loss 下约需 1.25 倍 decoder FLOPs/token。交叉点 $6.1\times10^{21}$ FLOPs（80% bootstrap 区间 $[4.2\times10^{21}, 1.0\times10^{22}]$）落在实测范围之外，成立依赖三个前提：两臂共享 loss floor、encoder 规模固定、拟合律可外推；5× overtraining 把它推到 $1.2\times10^{22}$。下游约 100B token 训练后 encoder-free 仍未追上（11 项 3-shot 平均，encoder-free 对 encoder-based：6.1B-A425M 为 35.5 对 43.5，33B-A2.2B 为 51.2 对 57.7），按题型外推的追赶顺序是 STEM 最早、Chart 次之、GUI / OCR / Caption 最晚。这把 Gemma 4 的单点读数放进了一条曲线：encoder-free 是"规模足够大才划算"的路线，而在细粒度读字的界面与文档任务上，它的代价持续最久。两处口径仍会移动结论：把 ViT 自身的训练 FLOPs 计入后 encoder-based 一臂的 γ 升到 0.362，与 0.378 的差距大幅收窄，论文没有在这一口径下重拟交叉点；encoder 规模固定意味着"encoder 随 decoder 一起放大"这一更现实的对照没有被测。Kimi K3 那一支（保留 ViT、取消对比学习初始化）仍无同规模对照。

**跨论文 pattern（GUI KV 压缩支线）**：[[2606-StarKV]] 与 [[2603-STLiteKV]] 从不同诊断出发（subspace 级空间 MI 异质性 vs 全层均匀高稀疏）独立得到两个收敛结论——(1) 通用 LLM/VLM KV 压缩的结构先验（共享 saliency、分层预算）在 GUI attention 结构下失效；(2) 中等预算压缩可精度不降甚至略超 full cache，指向 GUI 历史 visual token 存在系统性冗余、stale 视觉历史会污染 context。但两者"反超"的幅度都很小（+0.19 / ~2 分）且均无方差报告，两者的 stale 判据也都是注意力/相似度启发式而非"证据是否仍反映当前界面状态"；该结论目前仅在 7B 开源模型（UI-TARS-1.5 / OpenCUA）上成立。

**优势**：GUI-KV/STaR-KV/ST-Lite/LaSM 无需重新训练、plug-and-play；Gemma 4 的效率 recipe 可复用于端侧部署
**局限**：缩放系数和关键层范围具有 model-specific 特性；对闭源模型难以应用；Gemma 4 未拆分 thinking mode 与架构本身的贡献占比；GUI KV 压缩支线均只报 analytic FLOPs 或受限样本上的加速比。Mage-VL 虽补了端到端 wall-clock，但 3.5× 只是 8×B200 上的峰值案例、跨 benchmark 非单调，效率结论必须同时报告 token budget、source-frame horizon、latency breakdown 与 matched hardware。以延迟为立论前提却不报延迟是这类设计里反复出现的缺口：[[2609-Gander]] 把 16× 视觉 token 压缩与 5× 音频下采样都归因于实时约束，全文没有一处 ms 级测量。剪枝类方法还有一个评测口径缺口：只报通用 VQA 会把 grounding 与 OCR 上的崩塌藏起来（[[Papers/2610-Bifocal|Bifocal]] 中通用性能保住九成以上的配置，grounding 只剩一成），剪枝结论须同时报 REC 与 OCR 分数

### 2.6 多模态 RL 后训练与 Reward 设计

RLVB 用模拟器的精确后验判断现有证据够不够作答，并用它奖励继续取证或提交答案。三个 VLM、三个 benchmark 上相对基础模型平均提高 17.1 个百分点。奖励并不读取模型写出的 belief line，这个结果首先约束何时停止，而非模型能否准确报告内部信念。[[Papers/2611-RLVB#Evidence Ledger|RLVB C1、C5、C7、C14]]

**代表论文**：[[2607-BRAID]]、[[2607-SpectraReward]]、[[2607-SearchGenBoundary]]、[[2606-VisPlay]]、[[2607-HyGAE]]、[[2608-CoRLCohort]]、[[2606-PanoEnv]]、[[2608-CodeAsWorld]]、[[2609-FailBench]]、[[Papers/2610-Trinity|Trinity]]、[[Papers/2608-S2VOPD|S2VOPD]]、[[Papers/2609-WorldReward|WorldReward]]

**核心结论**：统一模型（UMM）的竞争焦点已从架构转向后训练——RL 信用分配如何贯穿异构模态、reward 如何免标注获得，且三篇 UMM 工作全部收敛到 BAGEL 系 hybrid AR-diffusion 基座。免标注 reward 的探索同时延伸到理解侧：[[2606-VisPlay]] 用完全自含的 self-play（自身 majority-voting 伪标签 + 不确定性课程）替代人工标注与外部裁判。再往下一步是把"自含"放宽为"不含自己"——[[2608-CoRLCohort]] 让 reward 来自一个独立预训练的 peer 而非模型自身，这条路线的门槛因此从"模型自己的多数票够不够准"变成"两个模型会不会错到一块去"。另一条分支不换信号的提供者，而是把它换成模型自己的一个慢速副本：[[Papers/2610-Trinity|Trinity]] 在 Questioner–Solver 自博弈之上加一个参数取 EMA、不接收梯度的 verifier 来裁定题目与答案，[[Papers/2608-S2VOPD|S2VOPD]] 让学生在降采样的视图上作答、由 EMA 教师在原图上打分做 on-policy 蒸馏。后者的消融表明起作用的是两侧输入的不对称，而不是教师更强：教师冻结仍保住约 93% 的增益，两侧看同一张图时增益消失。reward 的来源还可以再往模型之外挪一格：[[2606-PanoEnv]] 与 [[2608-CodeAsWorld]] 都改从可程序化求值的环境里取 ground truth，前者用仿真器的 depth/segmentation/3D box，后者用可执行场景配置的运行结果，判据因此既不来自被训模型也不来自任何裁判模型。这条阶梯上还有一档一直被默认可行、最近才被系统测过一次：为某个判定任务专门训练一个 verifier。在 14 个独立来源、2,197 条真实与仿真机器人轨迹上，5 个专训失败检测器全部低于各自的基座模型，差值 −0.002 ~ −0.088，而 harness、prompt 与输入配方在两侧完全一致（[[2609-FailBench]]）。方向相反的读数来自近分布评测：[[Papers/2609-WorldReward|WorldReward]] 把 Qwen3.5-9B 专训成 camera-conditioned world model 的 pairwise judge，在自建 benchmark 上三个维度都高于 GPT-5.5，但该 benchmark 的生成器池与训练池约 7/8 重叠。两篇并读提示，专训 verifier 能否胜过通用模型，可能取决于测量落在训练分布之内还是之外；两者域不同，尚无同一个 verifier 在分布内外的配对测量。

**关键设计**：
- **BRAID**：两层 MDP 把交错"文-图-文"轨迹统一为单一决策过程，trajectory-level advantage 同时驱动文本 GRPO 与图像 DiffusionNFT，policy gradient 第一次真正贯穿异构模态；BAGEL-7B 上 7 benchmark 平均 +5.73，ablation 显示图像分支 RL 的贡献大于 VLM judge 的 process reward（[[2607-BRAID]]）
- **SpectraReward**：frozen MLLM 对"生成图像条件下原 prompt 的平均 log-likelihood"（一次 teacher-forced forward pass）即为 T2I RL reward，零偏好标注零 reward 训练；Self-SpectraReward 让 BAGEL 用 understanding 分支给 generation 分支打分（GenEval 84.0→89.5），且发现 **reward-policy 分布对齐比 reward model 规模更重要**——自打分追平 30B、超过 235B 外部 reward（[[2607-SpectraReward]]）
- **SearchGen**：生成模型的 knowledge boundary（internalizable vs contextual）是 (prompt, generator) 的联合属性且随训练漂移——盲目接搜索会在模型本会做的 prompt 上倒退；teach-then-search co-training（DPO 内化可学知识 + RFT 校准 8B search reasoner）使 4B generator 达 Gemini-3-Flash oracle reasoner 水平（[[2607-SearchGenBoundary]]）
- **VisPlay**：理解侧的 label-free RL——单一 base VLM 演化 Questioner/Reasoner 双角色交替 GRPO：Questioner 以 frozen Reasoner 的答案不确定性（confidence→0.5）为 reward 生成贴着能力边界的问题，Reasoner 以自身 majority-voting 伪标签作 verifiable reward；47K 无标注 web 图像、3 个 backbone 平均分随迭代上升（Qwen2.5-VL-3B 30.61→47.27），与人工标注数据 + standard GRPO 平均相当。但拆分显示优势几乎全在 HallusionBench 单项，MMMU/MM-Vet 反而更低；且同批图像的伪标签估计准确率逐代 72.0→61.0 下滑——自我共识监督随迭代自噬，是该范式（而非实现）的根本约束，论文自认缺 definitive verification（[[2606-VisPlay]]）
- **Co-RL**：把 VisPlay 那条 label-free 路线的 reward 换了个来源——N 个不共享参数的 policy 沿有向环互评，agent n 的 reward 是"自己的答案是否等于 agent n−1 的多数票"，每个 agent 都不参与构造自己的监督目标，各自 GRPO 独立更新。它同时给出了自我共识为何会自噬的形式化：对奇数 K，self-rewarding 的期望 GRPO 更新方向恒为 $\mathrm{sign}(p-1/2)$，因此在模型本来就做对不到一半的题上，训练必然把正确答案继续压下去。多模态侧 5 个 VLM（含 Qwen2.5-VL-3B/7B、InternVL3.5-2B/4B）在 4 个 benchmark 上平均 +2.3~+7.2。但同一篇论文的等预算对照把这个故事拆开了一半：较弱的 Qwen2.5-VL-3B 得 +3.19/+4.86，较强的 InternVL3.5-2B 只有 +0.53/+1.43，文本侧是同一形状（弱 agent +10.1、强 agent +0.3）——被测出来的主效应更接近"强模型隔着多数票教弱模型"，而把 peer 换成冻结强模型的对照没有做。作者自己的 Theorem 1 还标出了失败区：两 agent 正确率之和低于 1 时，cohort 收敛到错误共识是一个被证明存在的吸引盆，论文没有跑一次弱 cohort 把它演示出来（[[2608-CoRLCohort]]）
- **Trinity（EMA verifier 接管自博弈的判定）**：在 VisPlay 式的 Questioner / Solver 双角色之上加第三个角色 verifier，参数取策略的 EMA（α=0.999、不接收梯度），负责检查题目是否 grounded、参考答案是否正确，带图给推理过程打分，并在 Solver 强共识与参考答案冲突时仲裁。只用 Vero-600K 的图像、不读其 QA 标注，Qwen3-VL-8B 的 MathVerse 58.2→71.0、MMMU 57.0→69.6、SciVQR-Bio 56.7→65.3，同一流程在 Qwen2.5-VL-7B 的三个数学 benchmark 上只有 +1.1 / +1.5 / +1.2（[[Papers/2610-Trinity|Trinity]]）。8B 上的大幅增益至少混着三件事：该起点先做过 300 条样本的 SFT 热启动，Trinity 与基座的解码温度不同（1.0 / 0.95 对 0.7 / 0.8），基座在开放题上常常无法在预算内终止输出。MMMU 上同一 base 条件下的 DPE 也到 69.1，因此这 12.6 分里可能有相当部分是格式与终止行为的修复。论文没有去掉 verifier 的消融，科学类 benchmark 为单次运行、由本地 Qwen3.5-27B 裁判；训练中 $R_{\rm fact}$ 0.27→0.57、$R_{\rm reason}$ 0.76→0.93 的上升，与 verifier 逐渐变宽松时的曲线无法区分。verifier 与策略同源，7B 上的微弱增益与"判定能力被基座自身感知封顶"一致
- **S2VOPD（信号来自视图不对称，不来自更强的教师）**：学生在 0.3–0.6× 降采样（以 0.5 概率另加噪声）的视图上 rollout，EMA 教师在原图上对同一轨迹打分，以 top-k JSD 做 on-policy 蒸馏，不需要标注也不需要外部模型。Qwen3.5-4B 在 FineVision-12K 上训练后，6 项感知 benchmark 平均 70.68→77.44；在同一份 Vision-OPD-6K 数据上与使用特权信息的方法对比，4B 为 75.33 对 Vision-OPD 74.77 对 TTRL 73.30，9B 为 76.35 对 Vision-OPD 76.56（[[Papers/2608-S2VOPD|S2VOPD]]）。消融比主结果更能说明机制：去掉增强为 70.52，与基座 70.68 持平；教师冻结仍得 75.95，保住约 93% 的增益；另一套 2,048-token 协议下的对称自蒸馏为 65.21，低于同协议基座的 70.58。增强强度呈倒 U，最佳点的师生 JS 差约 0.014，换成裁剪则随强度单调下降（71.53→68.76→67.44）——不对称要大到产生信号，又不能大到让学生一侧的题目无解。**对比口径不对等**：自奖励基线报 13 个 checkpoint 中的最优，S2VOPD 报最后一个；六项 benchmark 都是高分辨率小目标任务，恰与降采样增强同构，OCR、文档与 GUI 均未测，且无多种子。它也给出一条反方向的读数：使用特权信息的方法在数学上明显掉分（ZwZ-4B 的 MathVerse −27.1，Opsd 的 MathVision −9.3 / −7.9）
- **PanoEnv / Code-as-World（reward 从引擎里取，不经裁判）**：PanoEnv 用 TartanAir 的 depth、segmentation 与 3D box 程序化生成 14,827 条全景 ERP 空间 QA，同一套几何 ground truth 直接充当 GRPO 的 rule-based reward——距离题按相对误差分档给分，方位题按正确轴占比给部分分，格式与答案两部分加权。Qwen2.5-VL-7B 的 open-ended 准确率 6.39→14.83、总分 49.34→52.93（[[2606-PanoEnv]]）。Code-as-World 把场景写成可执行的仿真器配置与 SDK 调用，propose–instantiate–execute–render–verify 的 K=5 闭环自动产出带答案的物理题，再做 image-space SFT（73,335 条）与 world-space GRPO（2,573 条）（[[2608-CodeAsWorld]]）。两者都绕开了本节其余工作对闭源裁判的依赖，也都留下同类欠账：PanoEnv 的训练 reward 与评测指标共用同一套 parser，换成独立 LLM judge 后增幅只剩 +0.64 / +0.49 分，与 open-ended 准确率翻倍不成比例，且全表没有一个在同分布数据上 SFT 过的对照，"+3.59 分属于 GRPO"因此无法与"见过同分布数据"分开；Code-as-World 的立论是 code 优于 pixel/3D/语言三种表示，全文却没有做过任何表示对照，发现闭环对下游分数的贡献也未被单独测量，主结果是 159 道自建验证题上的 55.4 对 54.8
- **FailBench（专训 verifier 在分布外低于自己的基座）**：把"为判定任务单训一个 verifier"这一档拿到独立收集的数据上测——14 个来源（12 真机 / 2 仿真）、2,197 条轨迹（1,176 失败 / 1,021 成功），75% 的失败是自然发生而非人为构造，标签不由作者看视频判定。13 个检测器里最好的是 Gemini 3 Flash 的 0.77 macro balanced accuracy（随机 0.50）。真正有内部效度的是同基座对照，因为两侧只差微调、harness 与输入配方一致：Guardian −0.002、RoboReward-8B −0.057、ViFailback-8B −0.088、RoboFAC-7B −0.040、FailSense-Calvin-3B −0.003，五个专训检测器全部低于各自基座，且除最小的 Qwen3-VL-2B（0.53）外低于每一个通用模型（[[2609-FailBench]]）。它顺带给出一条比排名更有用的诊断：RoboFAC-7B 在平衡子集上抓到 30/30 的失败却只放行 2/30 的成功（BA 0.533），按其发布测试集 960:244 的类别先验重加权得 0.811、与它发布的 0.806 几乎相同——而在那个先验下"恒答失败"本身就值 0.797；ViFailback 的 445:55 划分里恒答失败值 0.890，其报告的基座分是 0.900。**打折**：五个 delta 都没有方差、置信区间或显著性检验；去掉 Guardian 两个 in-domain 子集后它仍落后 InternVL3-8B（0.596 vs 0.639），但那是作者的单点核查而非重跑；全篇没有人类 balanced accuracy、标注者一致率与标签噪声估计，0.77 这个上限由什么构成未知
- **WorldReward（专训 judge 超过老师，靠的是标注复核而非蒸馏）**：Qwen3.5-9B 全量 SFT 得到的 pairwise reward model，对同条件生成的两段 world model 视频分别判 action consistency 与 visual quality。轨迹按每 4 个动作切块，每块输入 source image、frame-grid 与 4 张逐动作首末帧对比面板共 6 张图，逐块判 {A, B, Tie} 后多数投票成视频级偏好。在 760 对、3 人盲标的自建 benchmark 上三分类一致率为 77.63 / 81.32 / 73.03（action / appearance / motion），比 GPT-5.5 高 3.42 / 1.45 / 3.56 点；同一个 Qwen3.5-9B 未训练时只有 48.42 / 48.29 / 43.82（[[Papers/2609-WorldReward|WorldReward]]）。标注精修消融比主表更有信息量：直接蒸馏 Gemini 3.1 Pro 的判定得 68.69，与 Gemini 直接当 judge 的 68.90 持平；加入 GPT-5.5 多轮读图 agent 的复核（42.1% 的标注被改动）后升到 75.94，再对被改样本做人工确认到 77.33。学生胜过老师的部分几乎全部来自复核这一步。替换 WorldCompass 的 reward 做 RL（基座、数据、rollout 与 DiffusionNFT 配置不变），HY-WorldPlay 1.5 的 combined action 准确率高 1.58–2.78 点，HPSv3 在 6 个设置全部更高，而 HPSv3 正是 WorldCompass 训练时自己优化的 quality reward。**打折**：benchmark 的图文条件与轨迹是新的，生成器池却与训练池约 7/8 重叠，77.63 衡量的是近同分布生成器上的泛化；GPT-5.5 等闭源 judge 是否使用同一套 chunk 输入论文未说明，"超过 GPT-5.5"因此混着输入组织与训练两个因素；RL 之后的人评里，逐对与人一致率 WorldReward 为 70.3 / 72.9、GPT-5.5 为 69.1 / 72.0，bootstrap 95% CI 大幅重叠；benchmark 的标注者间一致率与 RL 的 seed 数均未报告
- **HyGAE**：把 multi-turn VLM agent 的 turn-wise 与 token-wise GAE 线性混合，并在特定 discount relation 下用单一 critic 同时提供两级 value；Qwen2.5-VL-3B 在五类受控 benchmark 的平均成功率 0.91（Token-PPO 0.81），但环境最多 3–7 turns、VIRL 只执行与 ground-truth trajectory 对齐的动作，支持的是短 horizon credit-assignment 稳定性，不是开放式 long-horizon 泛化（[[2607-HyGAE]]）

**共同弱点**：UMM 三篇的 reward/裁判高度依赖闭源强模型（BRAID 用 GPT-5.2 打 process reward、SearchGen 裁判与奖励同源、SpectraReward 零人类评估），增益中 judge preference fitting 的占比未被剥离；likelihood reward 的经典退化解（把 prompt 文字渲染进图像）未被验证；均只在 4B-7B 单 backbone 验证。[[2606-VisPlay]] 换掉了外部裁判依赖，代价是 majority-voting 伪标签继承模型自身系统性偏差、无外部纠错通路。[[2608-CoRLCohort]] 把纠错通路换成一个预训练不同的 peer，代价是引入一个可被形式化的新失败模式（$p_A+p_B<1$ 时的错误共识吸引盆）与未被剥离的强→弱单向传递；它的可用性判据也随之明确——两个模型同时错、且错成同一个答案的比例（该文在 MATH L3–5 上量到 1.8%–5.2%）必须足够低，而这个量随答案空间收缩而上升，在小离散动作空间上不再成立。EMA 副本这一支把纠错通路换成了时间上的滞后，判定能力却仍封顶于基座自身：[[Papers/2610-Trinity|Trinity]] 的 verifier 没有被消融，奖励曲线的上升与裁判变宽松分不开；[[Papers/2608-S2VOPD|S2VOPD]] 的增强与评测任务同构，在不依赖小目标细节的任务上是否仍成立没有数据。[[2607-HyGAE]] 换成显式 actor-critic，却只在 3B、3–7 turn 受控环境验证。引擎侧取 reward 则把裁判依赖换成了口径依赖——[[2606-PanoEnv]] 的训练 reward 与评测指标同源，两者共涨不能算作独立验证。剩下那条"干脆专训一个 verifier"的退路，[[2609-FailBench]] 表明在分布外未必成立：五个专训检测器无一超过自己的基座，而其中至少一个的发布分数与"恒答失败"这条平凡基线只差 0.009。把它与本节其余工作并读，结论不是"专训无用"，而是免标注 reward 的几条路线目前都缺同一件东西——在训练分布之外的一次判定质量测量，以及一条类别先验对照。[[Papers/2609-WorldReward|WorldReward]] 从近分布一侧给出对照：专训 judge 在与训练池约 7/8 重叠的生成器上高于 GPT-5.5，换到与人逐对一致率这一更独立的口径就落回 CI 重叠，全文没有一个 held-out 生成器上的测量。这几类路线共同缺少 long-horizon、distribution shift 与 failure-type 分解。

### 2.7 VLM as CUA 基座：数据 Scaling、动作表示与外挂验证

**代表论文**：[[2509-ScaleCUA]]、[[2602-ToolTok]]、[[2511-GuiAima]]、[[2606-HiViG]]、[[2603-SecAgent]]、[[2607-MHLC]]、[[2608-GUILens]]、[[2608-MissClick]]、[[2606-TowardsGUIAgents]]、[[2609-ShowHarness]]、[[Papers/2611-TimeToGround|Time to Ground]]

**核心结论**：GUI/computer-use 场景对 VLM 的要求已从"看得清"（2.1 的高分辨率路线）推进到数据配比、动作表示、历史压缩与验证机制四个层面，且 grounding 能力与端到端 agent 能力被证明显著解耦。动作表示这一层在 2026H2 被从两端同时敲打：推理期的主动观察脚手架可以在完全不训练的前提下把通用 VLM 的定位精度抬到专用模型之上（[[2608-GUILens]]），而"坐标以 digit token 逐位发出"这个输出接口被证明是一个可被定向利用的非均匀误差面（[[2608-MissClick]]）——一个说明接口选择决定能力上限，另一个说明它同时决定攻击面。同一处接口在训练目标侧也留有余量：坐标文本里 `(x1,y1)` 锚定位置、`(x2,y2)` 定义范围，把这层层级显式排进 masking 调度后，同基座同语料下四个数据集一致涨点（[[2606-TowardsGUIAgents]]）。

**关键设计**：
- **ScaleCUA**：6 平台开源 CUA 语料（471K understanding / 17.1M grounding / 19K trajectories）+ Qwen2.5-VL 3B/7B/32B 三推理模式基座；GUI understanding/grounding 开源 SOTA（MMBench-GUI L1-Hard 94.4、ScreenSpot-v2 94.7、ScreenSpot-Pro 59.2），但端到端 OSWorld 仅 17.7%、落后 RL 训练的 agent 近一倍（[[2509-ScaleCUA]]）
- **ToolTok**：把 GUI 操作编码为可学习离散 tool token，coarse-to-fine 多步 pathfinding 替代绝对坐标一步回归；Spherical Semantic Initialization 解决新 token cold start（ScreenSpot 55.2→87.6），4B 模型 ~7K 样本达 ScreenSpot-Pro 61.1，提示 **action space 是决定 data efficiency 与分辨率鲁棒性的建模选择而非输出格式细节**（[[2602-ToolTok]]）
- **GUI-AIMA**：与 ToolTok 同攻"文本生成坐标"范式的第二条独立路线——不新增 grounding head，在 [V,Q] 后追加可学习 `<ANCHOR>` token，用 KL loss 把它对 visual patch 的**内生**注意力分布直接对齐为 grounding 信号（visual-sink query token 选头 + overlap-aware/center-biased 软标签）；仅 509k 样本（约 101k 截图）使 3B 达 ScreenSpot-Pro 61.5（含 training-free zoom-in，无 zoom 为 53.8）/ ScreenSpot-v2 92.1 / OSWorld-G 68.1 的 3B 级 SOTA。跨 backbone 迁移增益有限（InternVL3.5-4B 仅 18.1→19.9），提示"点燃内生 grounding"的前提是 backbone 内生能力已足够强（[[2511-GuiAima]]）
- **HiViG**：8B 多模态 critic 双任务——递归压缩 macro-action history + 在截图上渲染红 "X" 标记核对 policy 的实际坐标；对 frozen policy 平均 +7.3/+9.0（Qwen3-VL-32B / Gemini-3-Flash），而全部五种已有 critic baseline 对强 policy 增益近零或为负（[[2606-HiViG]]）
- **SecAgent**：自然语言 semantic context 递归压缩历史，1 帧历史 + context 接近 5 帧性能（SA 94.8 vs 95.5）而 tokens/TTFT 显著更低；附中文 CMGUI 数据集（121K 已标注 steps / 44 apps）补非英语语料缺口（[[2603-SecAgent]]）
- **MHLC**：把 generated-token hidden-state trajectory 读成两个 execution control signal——Capability Head 决定是否 handoff，Resolution Head 在 Clarification / Tool Use / Abstention / Direct Answering 间选择；AndroidWorld 的 Qwen3-VL-4B→32B routing 从 0.47 提至 0.60、按其“本地模型免费”口径 paid API cost 减 90.7%。它把 latent self-assessment 变成可执行接口，但监督来自外部 LLM judge、每个 backbone 需单独训练，且 hidden-state access 使其不能直接包装 closed API（[[2607-MHLC]]）
- **GUI-Lens**：training-free 的推理期定位脚手架，把一次性坐标预测改写成序贯观察。OCR 与 UI detector 的输出只作**非排他**坐标参考而不构成候选集，裁剪区域与放大倍率由 VLM 自选（与围绕临时点击点缩放的做法相对，后者一旦早期定位偏了后续观察就被锁死），每个 crop/click 提议先标注回图上做一次 accept/reject 校验，拒绝即回退全屏重启。同 backbone 对照下 ScreenSpot-Pro：GPT-5.5 74.8→87.9、Claude Opus 4.7 57.4→82.3、MiniMax-M3 26.4→47.4；另有 ScreenSpot-v2 96.8、MMBench-GUI-L2 91.52、UI-Vision 68.64。**引用须带限定**：对照的是单次调用而非等推理预算（高精度配置每样本要发起十余次模型调用），跨行 backbone 不统一（GPT-5.5 单次调用的 74.8 本身已高于同表全部专用 GUI 模型的最好值 70.6），OSWorld 的 86.8 只覆盖 Chrome/Multi-Apps/OS 三域且步数上限 15，全部数字为单次运行、未做重复采样（[[2608-GUILens]]）
- **MissClick**：把坐标输出接口本身当作攻击面。digit 带十进制位权，百位翻一次即 100 个坐标单位的位移，而 token 级 loss 对所有位一视同仁；untargeted 分支最大化可微 soft coordinate 与真值点击的距离，targeted 分支改用按位权加权的 target-digit 交叉熵——作者用"期望等于目标值但 argmax 不是"的反例说明 targeted 为何不能沿用 soft-coordinate 目标，这条带机制解释的负结果比主表更硬（soft-coordinate 目标在 targeted 下只有 15.73/27.59，反低于朴素 digit CE 的 35.24/50.69）。ScreenSpot-v2 上白盒 PGD（ε=16/255）攻击 OS-Atlas-Base-7B / UGround-V1-7B：untargeted ASR 75.07%/72.93%（representation attack 58.45%/42.21%），targeted 44.86%/62.67%（token CE 13.13%/15.61%），位权加权本身贡献 +9.62/+11.98 pp。**边界很窄**：全白盒、无迁移与黑盒实验、零防御评测、扰动注入通道未讨论；untargeted 口径把解析失败计为成功且只要求点击离开真值框，故 75% 这个数并不检验它自己的位权机制，真正相关的是 targeted 的 44.86%（[[2608-MissClick]]）

- **Towards GUI Agents**：唯一一个把坐标留在文本里、只改解码范式的对照点。LLaDA-V 8B（discrete diffusion）架构不动，只把 bbox 的生成顺序拆成两段——先在线性 masking 下学 action type 与锚点 `(x1,y1)`，再在 `(a_type, x1, y1, I, N)` 全部给定的条件下把余下 token 全部 mask，强制学 $p(x_2,y_2\mid\cdot)$。同基座、同 120K 语料、同推理配置下四个数据集 SSR 一致提升 +1.30~+6.10，且增益在缺 OCR 文字锚点的 icon 类最大（ScreenSpot-Web-Icon +5.30、VisualWebArena +6.10）、文本类最小（ScreenSpot-Web-Text +1.30）。代价是 conditional sequentiality：第二段依赖第一段的输出，延迟从 linear 的 3.02–3.36s 涨到 4.20–6.50s，而同任务的 Qwen2.5-VL-7B 只要 1.10s；把收敛步数压到 11–15 步以逼近 linear 的延迟后，四个数据集精度全面回落（VisualWebArena 67.50→59.20，反低于 linear 的 61.40），即该增益在等延迟预算下保不住。数据侧另有一条可迁移读数：语料从 7K 扩到 120K，精度上升的同时收敛步数从 25 降到 16–18，说明"需要多少去噪步"更多是训练充分度的函数而非架构常数；步数预算过 64 之后收益即平。**引用须避开一处**：论文正文称把与 AR 的差距"从约 25 分收窄到 15 分以内"，该表述无法由其自身主表得出（按各 benchmark 最强 AR 逐项计，linear 的均值差为 16.0、hybrid 为 12.5），零样本 LLaDA-V 的 SSR 本身是 0.00（[[2606-TowardsGUIAgents]]，primary home 为 [[Topics/CUA-Survey]]）

- **Show-Harness**：证据来自真机 manipulation，但问的是本节同一个问题——VLM 面对一个离散动作词表时，它对每个 token 的效果的把握从哪里来。每步只选一个语义单元（`MV_FWD` / `ROTATE_CW` / `GRASP` / `DONE`），由 embodiment-specific 解释器确定性地落成一段有界的 6-DoF 位姿更新。2×2 的动作空间消融比主表硬得多：语义名 + 文字写明的方向约定 20/20，只给语义名 18/20，把语义名整体换成任意符号但保留约定 19/20，只给任意符号不给约定掉到 1/20，且模型自行探测推断出的映射只有 23.3% 正确（[[2609-ShowHarness]]）。这个结果反过来削弱了论文自己的 framing：起作用的不是"VLM 天然理解的动作语义"，而是上下文里那份 token→效果的确定性说明书，语义命名只提供一个弱先验。对 GUI 侧的推论是动作名称是否自然并非杠杆，把每个可用操作的效果显式写明才是——而这恰好是当前 CUA 系统普遍留在隐含约定里的部分。**打折**：每格 20 trials、无重复 run 与 error bar，19/20 与 20/20 的差不可解读；论文的主表另有一处更重的隐患——被对比的 VLA baseline 训练在"由同一批 2 cm 量化语义动作转换回去的连续轨迹"上，形态恰是它们的分布外，因此 89.0 对 39.0 里范式与数据格式的占比无法拆开，本节不引用该对照
- **Time to Ground（ScreenSpot-Efficiency / H-GATE）**：把 GUI grounding 评测从静态准确率推进到"有效时间窗口内的人类参考效率"。基于 6 平台 36 类场景的 9,160 条真实录屏任务（Routine 5,149 条占 56.2%、Time-sensitive 4,011 条占 43.8%），为 SS-E 及 ScreenSpot-v2/Pro、OSWorld-G、VisualWebBench 全量标注 11 名人类专家的平均完成时间，并以样本级配对指标 H-GATE（33.33 中性基线、66.67 专家速度基线，200 样本人类偏好多数票一致率 84.00%，高于平均延迟 77.00% 与 Acc 60.75%）联合度量正确性与相对耗时。H200 上表现最好的配置 Qwen3.5-397B-A17B 仅得 42.2% Acc（50.8% Acc-S）、1.45 s 与 43.0 H-GATE，远低于人类专家的 99.0% Acc、2.35 s 与 66.2 H-GATE；全表配置从仅看空间的 Acc-S 到要求时间有效的 Acc 均下跌 5.5–14.3 pp。更直接的约束落在推理期换精度的两种常见做法上：3 组 thinking 对比中开启思考使 H-GATE 全部下降 7.7–25.0 分（Qwen3.5-9B 开启 `-T` 后 Acc-S 28.6%→34.5%，但平均耗时 0.74 s→53.90 s，时间有效 Acc 反降至 20.2%、H-GATE 36.4→11.4）；H200 上 9 组默认 vs. local zooming 对比中，zoom-in 将 Acc 提升 2.65–9.75 pp 却让全部 9 组的 H-GATE 下降 1.23–5.52 分。在 80 个延迟目标（send-after-upload，全模型 Acc-S=100%）任务上，显式输出 `wait` 让 UI-Venus-2-9B 从 0.0%→48.8% Acc、30.2→46.3 H-GATE（0.5→3.5 s），优于靠思考顺带拖延的 Qwen3.5-9B-T（43.8% Acc、12.7 s、39.9 H-GATE）。硬件维度同样改变最优模型选择：UI-Venus-1.5-8B 在 RTX 3090/4090/5090 上保持 37.6%–37.7% Acc-S，延迟由 6.44 降至 1.99 与 1.37 s（H-GATE 21.2→32.9→36.0）；A100 上 30B-A3B 领跑 Acc（32.2%）而 8B 领跑 H-GATE（35.4）（[[Papers/2611-TimeToGround|Time to Ground]]）。**引用须带三条限定**：Qwen3.5-397B-A17B 在 8 张 H200 上运行而其余 6 个 GPU 平台仅测单卡，该对比属部署级比较而非纯稀疏架构隔离；SS-E 分布偏斜明显（Windows 占 82.14%、单一 QHD 分辨率类占 78.36%、Region Cropping 与 Carousel Timing 两类合计 35.7%、手机与平板仅 6.42%）；评测为单帧开环回放，且失败无额外惩罚使瞬间乱猜的 H-GATE 趋近 33.33，低分段须与 Acc 并读

**跨论文 pattern**：

| Pattern | 证据 |
|:--|:--|
| grounding SOTA ≠ 端到端能力 | ScaleCUA OSWorld 17.7 vs COMPUTERRL 47.3；训练分辨率 2K 升 grounding 却降 online agent |
| 像素锚定优于文字中介 | HiViG intent masking ablation 证明 verbal critic 在读文字而非看图；ToolTok/HiViG 均靠截图上渲染显式标记（crosshair / 红 X）把 VLM 拉回视觉状态；GUI-AIMA 直接监督内生 anchor→patch 注意力分布替代文本坐标生成，ablation 较 vanilla attention 聚合 +5.88（43.39 vs 37.51）；GUI-Lens 的 visual verification 同样把提议的框/点画回观察图上再判 accept/reject（去掉该组件 −1.7~−4.8） |
| GUI 专有能力与通用能力冲突 | ScaleCUA：通用多模态数据比例上升则 GUI benchmark 单调下降，需显式 data-balancing |
| 语义历史压缩缺 factuality 校验 | SecAgent/HiViG 的压缩状态由模型自述生成，silent corruption 会污染后续决策，两篇均未评测 context 本身准确率 |
| 坐标的 digit 序列化是一个非均匀误差面 | [[2608-MissClick]]：单纯给交叉熵乘上 $10^{m-j}$ 的位权，targeted ASR 即从 35.24→44.86 / 50.69→62.67。同一杠杆在训练侧已被位权重加权类工作（NTL、DIST2Loss、Phi-Ground）独立利用，说明这是接口性质而非某个模型的实现偶然；其推论是任何噪声源（量化、采样温度、解码扰动）在高位上的一次失误都会造成大位移 |
| 坐标文本序列的内部结构不被均匀的 token 目标覆盖 | [[2606-TowardsGUIAgents]]：随机 linear masking 很少稳定制造"anchor 可见、extent 被 mask"的训练情形，模型因而学不到 $p(x_2,y_2\mid a_{\text{type}},x_1,y_1,I,N)$；把这类情形显式排进调度，四个数据集一致 +1.30~+6.10，且缺文字锚点的 icon 类受益最大。与上一行的位权观察同形——一侧表现为学不到的条件分布，另一侧表现为可被定向利用的误差面，两者指向同一件事：坐标即文本这个接口带有结构信息，而均匀的 token 级损失看不见它 |
| 推理期脚手架的边际价值取决于它补的是能力缺口还是信息瓶颈，且静态准确率增益未必转化为端到端效率 | [[2608-GUILens]] 三 backbone 消融：coordinate priming −1.0/−2.0/−7.3、visual verification −1.7/−1.7/−4.8，收益随 backbone 变弱而放大；而 cropping 对最强的 GPT-5.5 仍值 −10.4。前两者替补基座缺失的能力、会随基座进步贬值，裁剪解的是高分辨率输入的信息瓶颈、不随能力增强而消失。但同一套裁剪/思考脚手架纳入真实耗时与时间窗口后方向反转：[[Papers/2611-TimeToGround|Time to Ground]] 在 H200 上测得 9 组 local zooming 全部提升 Acc（+2.65–9.75 pp）却全部拉低 H-GATE（−1.23–5.52），3 组 extended reasoning 使 H-GATE 降 7.7–25.0 分。还有第三个变量：同一批裁剪框对不同 consumer 的价值可以相差整个效应量——[[2609-FailBench]] 用一个只看 4 帧与任务描述、看不到结果的独立定位器裁 ROI，同一批框给 Gemini 3 Flash 值 +10.7 分，给 Gemma-4-31B-it 为 0；整条流水线在 14 个子集上净收益 +2.4 分（修好 223 例、弄坏 160 例，exact McNemar $p=0.0015$），其中 4 个子集反而下降。裁剪的收益因此是框、消费者与延迟预算三者的联合属性 |
| 动作接口的 grounding 来自写明的映射，不来自名字的语义 | [[2609-ShowHarness]] 的 2×2：任意符号 + 文字约定 19/20 几乎追平语义名 + 约定 20/20，只给任意符号不给约定掉到 1/20、模型自行探测推断的映射仅 23.3% 正确。与上两行合看，坐标位权、bbox 层级、动作命名三处接口指向同一件事——决定能力上限的是接口把"这个 token 会造成什么"写明到什么程度，而不是它的抽象层级或命名是否自然。真机 manipulation 域的单点证据，每格 20 trials |

ClickWise 固定首轮点击与两次模型调用，比较第二轮重新定位和复核原点击。七个 GUI 专项模型的 Overall 均分分别为 52.8 和 70.3。这个分数把可操作控件的命中率与三类不可操作控件的平均拒绝率等权汇总；判断第二个调用有无帮助，需要同时看它拦下了多少误点、又拒掉了多少有效点击。该实验同时改变了第二轮提示和输出格式，尚不能单独归因给 Yes/No 输出。[[Papers/2612-ClickWise#Evidence Ledger|ClickWise C1、C3–C4]]

### 2.8 机制分析：视觉信息"在"但"读不出"

BaseRSI 分别把通过验证的视图变换和计数过程写入视觉 patch embedding 和 MLP。评测在编辑后的模型上直接进行，留出域的五个 benchmark 平均提高 6.1 个百分点；筛选使用开发题答案，且只有两种候选成功写入，结论的范围限于这些视觉过程。[[Papers/2611-BaseRSI#Evidence Ledger|BaseRSI C1–C4]]

**代表论文**：[[2607-VisualAccessBoundary]]、[[2606-Act2Answer]]、[[2607-GUIStateBelief]]、[[2607-EvoGUI]]、[[2605-TokenSwap]]、[[2607-MentalWorldModeling]]、[[2608-GroundingIsntKnowing]]、[[2608-MNISTPro]]、[[2608-MemoryLies]]、[[2608-VisLens]]、[[2608-QwenDrive]]、[[2601-VisualProjectionSpace]]、[[2609-DroneCATS]]、[[Papers/2610-SSpace|S-Space]]、[[Papers/2609-ReactHuman|ReactHuman]]

**核心结论**：多篇在不同域用因果干预/行为级协议独立发现同一 pattern——信息在 hidden states 里（线性 probe 可恢复）但模型行为上读不出，VLM 的瓶颈从"表征缺失"转向"读出通路"。GUI 域进一步给出跨模态与时序两个变体：结构文本与像素冲突时模型偏信过期结构（[[2607-GUIStateBelief]]），以及状态转移/时序理解不随模型规模或 GUI 专门化提升（[[2607-EvoGUI]]）。2026H2 又补上黑箱侧的规模化读数：同一题目只改变信息的承载模态，42 个 MLLM 无一例外掉分（[[2605-TokenSwap]]）；而强制显式状态化的 pipeline 能把直接作答时的媒体惩罚抹平（[[2607-MentalWorldModeling]]）。这几类证据指向同一处，但强度递减——因果干预（VAS / Act2Answer）> 同题单变量配对（GUIStateBelief / TokenSwap）> 端到端阶梯对照（Mentis），后两类只测出了差距的存在与大小，没有把成因分解到读出通路。阶梯最下面还有一层不计入证据链：只测 projector 输出的几何量、再与行为分数做组间 $t$ 检验的观察性 probe（[[2601-VisualProjectionSpace]]）。它的关键数字自身就对不上——用来划分"低秩 regime"的 BLIP-2 PC1 占比在正文写作 67.9% / 68.8%，同文 Figure 2 上读出的是约 0.24 / 0.445；扰动斜率 $\kappa_t$ 在 Table 2 是 1.1895，在 §4.5.2 的全模型均值却是零附近（LLaVA COCO $-0.0183 \pm 0.3290$），相差约 65 倍且符号相反，两处矛盾文中均未调和。

这条链条的两端此后都被推动过一次。往下游看，[[2608-MNISTPro]] 与 [[2608-MemoryLies]] 各自在一个完全可观测的最小环境里做同一件事——把"证据有没有被取到"与"取到之后有没有改变决策"分开计量——两边都量到后一段独立断裂：glimpse 已覆盖目标、stale 条目已被正确检出并从提示中删除，动作与答案仍然不变。往上游看，[[2608-GroundingIsntKnowing]] 则收窄了输入端：被关系判断真正依赖的视觉证据比"先精确定位再判关系"这一默认假设要粗得多。前者把"读不出"从一个终点变成中间站，后者提示读出的对象可能一直被设错。

再往后的两条证据改的不是链条长度而是它的适用范围。[[2608-VisLens]] 给出这条链上第一个建设性用法：在冻结基座上训一个约 0.05% 参数的 tuned-lens 读出头，一次前向就把早期视觉 token 的 hidden state 解成空间语义热图并据此裁剪重喂，V\* / HR-8K 提升 8.4–10.1 分——"信息在但读不出"因此不只是一个诊断，读出通路是可以外接的，而且很便宜。[[2608-QwenDrive]] 划出同一修法失效的一侧：在冻结的 VLM 上挂一个训练好的 BEV head 只到 35.60 mAP，解冻基座才补回 10.46 mAP 与 9.84 map mIoU。度量级 3D 几何上，问题不是"在但读不出"，而是冻结表征里就不够——读出通路能补回多少，取决于要读的是什么。

空间关系上，[[Papers/2610-SSpace|S-Space]] 把缺口定位到了读出之后的计算。它用物体名 token 上的梯度找出一个 3 维线性子空间，三轴对应图像平面的左右、上下与单目深度（坐标由 COCO 框与 Depth Anything 定义，属 2.5D 而非度量 3D）。直接从该子空间读出位置关系，在 Qwen3.5-4B 上高于模型自己作答（EmbSpatial 86.42 vs 78.50），在专为空间推理训练的 Molmo2-ER 上略低（CV-Bench 91.92 vs 94.40）。沿子空间平移单个物体能定向改变答案：Molmo2-ER 第 17 层、800 道 EmbSpatial 题上 β=±30 时，绝对位置类答案只保留 41.05%，同一干预下颜色类保留 78.13%——这个方向被下游行为使用，而不只是可解码。缺口出现在需要对表征做变换的题上：SpinBench 中 146 道不给前提的视角变换题，三个模型直接作答都是 60.96，CoT 只到 62.33（Qwen3.5-4B）与 83.56（Qwen3.6-27B），在子空间坐标上做一次规则旋转后为 94.52 / 91.10 / 95.21。表征在，变换不在。这个上界不可部署：旋转角度由题目给出、答案由规则推出，它证明的是坐标足以支撑答案，不是模型能学会这一步。

链条的末端在闭环任务里还有一次断裂，位置是"行为已达成"与"模型报得出已达成"之间。[[2609-DroneCATS]] 把 MLLM 直接放进无人机控制回路（动作空间只在 prompt 里声明，`go` 给一个像素目标、`rotate` 给一个角度、另有 `think` 与 `finished`），成功的判据是模型自己宣告完成、再由外部 verifier 核对宣告时刻的真实距离。Qwen3.5-9B 有 90% 的 episode 真的进入了目标 5 m 半径，高于任何前沿模型，却只有 35% 转化为成功——它平均在起始距离的 0.63 倍处就宣告完成，而前沿模型的宣告距离比在 0.20–0.39；Qwen3.5-2B 在 1.28 倍处宣告、零成功，Cosmos3-Edge-2B 能飞（25% 进入半径）却从不宣告。飞到了与报得出是两件独立的事，被计分的是后一件。**这一条不能当作读出通路的证据**：论文没有做任何探针去区分"模型知道自己到了却不说"与"它并不知道自己到了"，而且它 prompt 里的停止判据是外观性的（目标充满视野）、计分却用 3D 距离，两套口径本身就不重合。可直接用的是它的判据审计——只按第一次宣告计分会翻掉 182 次成功里的 95 次，只按最后一次会翻掉 58 次，改按"轨迹曾进入半径"计分则 337 次从未宣告的失败里有 61 次转为成功；这类闭环 benchmark 的绝对数值主要由宣告协议决定，跨论文比较必须先对齐协议。

同一批轨迹还给"加思考预算"添了一个负读数：1,797 次 `think` 调用没有改变任何可测量的量——739 组配对观测上每步前进距离只差 +0.03 m，卡住时的脱困率 1/230 对 103/8401，目标丢失后的重捕率 13.5% 对 13.4%。[[2609-ShowHarness]] 在真机 manipulation 上得到同形状的读数：加大 frontier 模型的 thinking effort 主要减少冗余交互步数，成功率增益很小而代价可观（GPT-5.6-sol 达 3.4× wall-clock）。两处都不是受控消融——前者由模型自己决定何时 `think`，是否思考与题目难度相混，作者自己也只把它标为观察；后者是跨模型比较——但它们与 [[2607-VisualAccessBoundary]] 在静态 VQA 上的因果结论同向：拉长推理链不扩张模型对环境证据的访问。

外观先验与运动证据冲突时模型跟随哪一边，突发物理事件上有一组行为级读数。[[Papers/2609-ReactHuman|ReactHuman]] 让 MLLM 看事件开始后约 0.6 s 的多视角画面，随即冻结仿真，要求它输出行走指令与手部 keyframe，再由固定规则把运动计划判为 Catch / Dodge / No_Action。14 个外观与物理解耦的 adversarial 变体上（泡沫铁砧、实心钢罐等），7 个模型的 280 次决策没有一次质疑材质或重量；泡沫天花板 56 次里被躲开 49 次，实心钢罐与真正的轻罐被伸手去接的比例同为 39%。速度同样被读成二值：12 个扫速 family 上，最慢一档的冻结率 42%、其余各档约 21%，同组四档速度答案一致的只有 27%。这与 [[2607-GUIStateBelief]] 的跨模态冲突形状相同——输入里有与先验矛盾的证据，决策跟随的是先验。**它不能当作读出通路的证据**：论文没有任何探针，0.6 s 观察窗也没有做消融，最慢档物体在窗口内位移最小，"速度二值化"有一部分可能是窗口过短的产物；826 个扫速决策的取样口径论文也未说明。另一处读数落在几何计算上：动作类别选对的决策里，keyframe 落点与仿真给出的撞击点中位相差 0.48 m，89% 偏近，49% 的此类决策站在 0.8 m 外、超出臂展。这些是计划相对仿真 ground truth 的几何量，不是执行结果；它与 [[2608-QwenDrive]] 的度量级 3D 缺口同向，但没有冻结 / 解冻那样的内部对照，无法区分"读不出距离"与"没有把读出的距离换算成迈步"。

**关键发现**：
- **Visual Access Boundary**：硬屏蔽 generated token→image token attention 的 2D 扫描（layer × time）显示，CoT 生成长度拉长约 50 倍但所需视觉访问边界与 Direct answering 相差 ≤2 层——CoT 增益来自对已写入 hidden states 的视觉信息做更长语言计算，而非持续"回看"图像；CoT 增益上限受 perceptual readout 制约，难属性存在 probe-vs-decode gap（probe 高精度、decode 显著更差）（[[2607-VisualAccessBoundary]]）
- **Act2Answer**：把知识题改造成"用动作作答"的 VLA 评测协议以剥离低层控制混淆；robotics 微调让语义类知识相比源 VLM 掉 20-40 分，layerwise probing 显示知识在中层仍可解码、到 action head 附近衰减至近随机；VQA co-training 有显著保护作用（Magma retention 86.7% vs π₀ 36.2%）（[[2606-Act2Answer]]）
- **GUIStateBelief（跨模态变体）**：735 组 Web/Mobile/Desktop paired probe——image-only 读取接近饱和时，模型在 pixel↔structure 冲突下仍跟随 stale structure（真实网页结构跟随率最高 0.88），首步注错的 MiniWoB++ episode 自恢复 ≤0.03，training-free consistency gate 才同时降 hijack 与 task error；证据"在"（像素可读）却不被采信，是 readout gap 的 modality-trust 版本（[[2607-GUIStateBelief]]）
- **EvoGUI（时序变体）**：3,000 个 state-transition diagnostic VQA（temporal ordering / inverse action / one-step successor，120 domains），最强模型仅 60.4，且 model scale 与 GUI specialization 均非稳定预测因子——VLM 的状态动态理解是端到端分数掩盖的独立缺口（[[2607-EvoGUI]]）
- **TokenSwap（黑箱侧的规模化测量）**：把 MMLU 题干中的名词概念整体替换为对应图片（1,516 题 / 6,946 次替换 / 平均每题 4.58 处），同题同内容只改承载模态，42 个 MLLM **全部**落在 $y=x$ 之下，gap 4.2%–47.4%、均值 19.6% ± 3.3%。三条常见"止血"手段都不成立：CoT 在 Qwen3-VL-4B-Instruct 上把 gap 反而拉大约 3.2%（8B 上才收窄），方向依模型而定；堆算力收敛极慢（绝对 gap 对 FLOPs 的 $R^2$ 仅 0.253，10× FLOPs 只换来 2.8%）；与 SEAM 重叠的 8 个模型上，text 分相关 $r=0.811$、image 分相关 $r=0.914$，但 modality gap 本身 $r=-0.028$——**gap 不是既有单模态分数的线性组合，必须独立测量**。训练侧给出同样反直觉的一条：Magpie-Pro 116,722 样本、Qwen2-VL-7B 基座的配对设计里，纯文本训练把 gap 从未训练的 0.232 推高到 0.268，交错训练才降到 0.167，且 GQA/TextVQA/MME 基本不动（[[2605-TokenSwap]]）
- **MentalWorldModeling（显式状态化能关掉媒体惩罚，代价是对通道退化更敏感）**：448 条记录（320 文本 / 100 图像 / 28 有声视频）、六选一后继状态预测。直接作答（S1）存在明显的媒体惩罚——文本 70.8 / 图像 67.0 / 有声视频 64.8；把中间态显式写出来之后（S5）三档收敛到 87.6 / 87.2 / 87.3，S6 为 90.5 / 91.2 / 90.9，惩罚被抹平。但通道干预下出现反向不对称：image→caption、drop audio、audio-only 三类干预的 16 个单元全部掉分，且**结构越重掉得越多**——image→caption 在 S6 掉 6.4 分而 S1 只掉 2.8，drop audio S6 −6.1 vs S1 −2.7。这与 TokenSwap 不可直接对比（前者是不同来源模态的场景差异，后者是同一内容改换承载模态，"gap"的定义不同），但两条读数并置给出一个便宜的实验：在 TokenSwap-Bench 上跑一个强制显式状态化的 pipeline，看那 19.6% 是否同样被压平（[[2607-MentalWorldModeling]]，primary home 为 [[Topics/WorldModel-Survey]]）
- **GroundingIsntKnowing（被读出的对象比假设的粗）**：在 multimodal projection 之后、position encoding 之前，把 segmentation mask 命中的 visual token 整块换成一个在 ImageNet val 上算一次的全局平均 embedding。target 一侧的 localization 掉 5.37 / 27.90 / 64.93（LLaVA-1.5-7B / 13B / Qwen2.5-VL-7B），同一干预下 relation 最多只掉 1.32；把 mask 向外扩一格吃进周边像素，relation 才开始塌（13B −12.38、Qwen −6.37）。侵蚀与膨胀的响应方向相反，与"关系判断靠精确边界"的预期不符。全层 attention knockout 作为正对照把 relation 打到 chance，排除了"关系判断根本不看 object token"这一更强解释；而 Mediation Fraction 排序的 top-10 head 在两个任务间只重叠 2–3 个（top-50 为 3/7/3），指向两者复用同一个 object-grounded 中间表示、下游转换路径分开。position probe 的层曲线也与行为脱钩：解码精度在第 10–14 层见顶后回落，而 logit lens 上 Qwen 的答案信息要到第 19 层之后才急升到约 97%（[[2608-GroundingIsntKnowing]]）。**证据宽度须先看清**：LLaVA-1.5-7B 的 relation baseline 24.82 恰落在 four-way 的随机水平上、Qwen 的 96.11 逼近天花板，真正承载结论的接近 n=1，全文未报任何 delta 的显著性；更要紧的是被替换的 token 按 mask 选出，物体的轮廓与位置被完整保留下来——这正是论文自己说的 coarse anchor，而对照组是打散全图的随机 token、形状与位置都不匹配，因此"干预没有触及关系推理所依赖的东西"是一个同样融贯的读法。分开二者只需一个形状匹配的对照（把 mask 区域整体平移后再替换），论文没有做
- **MNIST-PRO（证据取到了，解释没跟上）**：把 MNIST 改写成 glimpse 式 POMDP——224×224（单 digit）或 224×448（双 digit）画布上每步只看一个 64×64 窗口、步长 32、预算 36/78 步——在剥掉低层控制的最小视觉域里单测 perceptual state 的构建与解释。全图直接给出时是 94–99 的识别率，改成部分可观测后掉到 0–75（Gemini-3.7-Flash 98.0/97.0 → 75.0/47.0，Claude-5-Sonnet 94.0/90.0 → 23.0/0.0，多数模型 Level 2 直接归零）。关键在那个反事实：把**同一条轨迹**已采集的 glimpse 事后按坐标拼成一张 offline canvas 再让模型判读，Claude-5-Opus 从 41.0/13.0 回到 76.0/67.0——证据早已在手，掉的是组织与解释。覆盖率与准确率同样脱钩：最小 digit 覆盖率 ≤25% 时准确率 1.0%，>75% 时也只有 26.0%。失败模式可归到两处具体行为：323 次单数字预测中有 238 次从未探索过另一半画布（过早停止），39 例检查过的轨迹里 17 例形成错误信念、其中 15 例保持到最后（信念刚性）。四种记忆表示（全视觉历史 / 文本状态 / metric grid map / visual canvas）没有一个一致胜出（[[2608-MNISTPro]]）。**外推边界很硬**：二值化 MNIST 上 glimpse 可按坐标无损对齐，"拼起来就好了"这条恢复路径在视角变化、遮挡、光照变化的自然场景里不成立；每任务 100 个 episode，无 error bar
- **MemoryLies（检测对了，动作没变）**：8×8 FrozenLake 变体上给每个格子写一条自然语言空间断言，翻转部分格子使记忆过期，同一份 ground truth 只换观测形式——文本坐标标注列表 vs 384×384 渲染图。文本侧三个闭源模型加 GLM-5.1 的 staleness 检测 F1 都在 0.88 以上，换成同一批网格的渲染图后 ΔF1 为 Qwen3-VL-235B −0.011（不显著）、Claude −0.134、GPT-4o −0.598、GLM-5.1 −0.830，最好与最差之间差 13 倍（0.887 vs 0.067）。它顺带给出一个便宜的知觉对照：GLM 把 memory-safe 条目标为 stale 的比例，在格子真安全与实为致命 hole 两种情况下几乎一样（5.0% vs 4.5%，每模型 6,400 条判断，差异不显著），而 Claude 分得很开（92.5% vs 1.4%）——一个随图像内容反转而纹丝不动的标记率指向"以记忆为准、对图像不敏感的规则"，不是识别能力缺失。下游侧：GPT-4o 在 L2 文本设定下原样信任过期记忆的成功率 14.4% / 死亡率 74.4%，完全不给记忆反而是 28.8% / 28.0%；逐条审计后删除（OMCD）把成功率增益从 L1 的 14.4 pp 提到 L3 的 24.4 pp，但把学得的 stale 标签换成 oracle 标签在任何 regime 都测不出进一步差异，逐 seed 的检测 F1 与 OMCD 成功率相关系数只有 +0.005~+0.060（p>0.67），且所有 OMCD 在 L2 踩 stale 格而死的案例都发生在检测 F1>0.9 的 run 里——条目已被正确检出并从提示中移除，agent 还是踩了上去（[[2608-MemoryLies]]）。**边界**：环境完全可观测，当前观测已含全部 ground truth，记忆在信息上严格冗余，"过期记忆比没有记忆更差"在这个设定里部分是构造的产物；vision 侧导航只有 10 seeds × 3 episodes 的探索性 preview（文本侧每格 250 episode），而机制分析（oracle 消融、F1–成功率相关）全部只在 GPT-4o 上做；GLM-5.1 的 0.067 由本地 vLLM 服务产生，未排除该服务与提示组合本身的视觉通路问题

- **VisLens（读出头可以外接，成本约 0.05% 参数）**：$g_\ell(h) = h + \mathrm{MLP}_\ell(h)$ 的 residual translator 用自蒸馏 KL 对齐模型自身末层分布，基座全程冻结，8B 模型上附加参数约 0.05%。推理时一次前向读出早期视觉 token 的空间语义热图，据此裁剪再喂回：LLaVA-OV-7B 的 V\* 73.3→81.7、HR-8K 58.5→68.6，Qwen2.5-VL-7B 的 HR-8K 56.5→65.1，InternVL3-8B 的 V\* 71.7→81.7。两处 ablation 比主表更有信息量。其一是 source-layer 扫描：从 pre-layer 1 到深层，跨层结果差 ≤0.010——定位所需的语义在视觉 token 进入语言层之前就已经可读，与"表征缺失"相反。其二是把内部热图整体换成 SAM3 的外部分割、保持裁剪流程不变，增益从 +8.4 / +10.0 掉到 +1.0 / +5.3，说明起作用的是模型自己那张图而非裁剪这个动作。效率侧 V\* 上 74.30 @0.98s，高于多轮 RL 工具使用的 Thyme 的 72.25 @8.78s（[[2608-VisLens]]）。**边界很窄**：只覆盖名词式的物体查询，图表、OCR、全局版面类查询失败；单次裁剪没有纠错机会；只在 7–8B 开源模型上验证，未见独立复现
- **QwenDrive（冻结表征里读不出度量级 3D 几何）**：Qwen3.5-4B 外挂 BEV head 与 flow-matching 规划专家（合计 5.0B）。冻结基座、只训 head 的探针得 35.60 mAP，解冻基座后 +10.46 mAP / +9.84 map mIoU——同一模型的内部对照，不受 baseline 训练量差异影响。另一条读数落在下游微调的代价上：加入 3D 感知监督后 Driving QA 从 70.07 掉到 69.43、General VQA 从 63.18 掉到 62.26（低于基座的 62.60），而规划指标 RFS 只涨 0.05，作者明确拒绝对这组变化下因果结论（[[2608-QwenDrive]]）。评测层级之间还出现整体反转：开环 WOD-E2E RFS 7.91 / NAVSIM PDMS 90.7 领先，同一模型在闭环 AlpaSim 上是 0.16 / 0.37，对照方法 Alpamayo-R1 为 0.36 / 0.58

**必须打折的地方**：

| 问题 | 证据 |
|:--|:--|
| gap 的成因未被分解 | TokenSwap 从未要求被测模型先说出替换图里是什么，因此在 gap 35%–47% 的弱模型上，"跨模态语义不变性失败"与"根本没认出这张图"无法分离；附录 B.4 中 gap 随替换图数量从 14.0%（1 张）单调升到 24.9%（7 张），正是视觉负载 confound 会预测的形状 |
| 推理/非推理对比非配对 | reasoning 组 10.1% ± 2.2% vs non-reasoning 组 25.5% ± 3.7%（Welch's $t=-7.48$）是**跨模型**分组，不是同一基座开关 thinking 的配对对照，混入了模型代差 |
| 构造流水线的家族偏差未排除 | TokenSwap-Bench 的三道过滤器（有效性 / 重要性 / caption 回译）全部以 Gemini-2.0-Flash 为代理，对 Gemini 家族的结构性选择偏差没有做交叉验证；其 §4.4 关于 Qwen3-VL-8B-Thinking 的 gap 数值与 Table 2 自相矛盾，本节未采用该数字 |
| 交错训练的收益不跨域 | OCR 域内交错训练把 IIIT 5K-Word 从 0.9003 提到 0.9270，但 OCR 训练出的模型在自然图像交错任务上反而低于未训练基线（0.4393 < 0.4466）——"补交错数据"目前只是域内修复 |
| 只报终局指标 | Mentis 全文只报 final-action F1；§6.2 与附录 G 定义的 mental fidelity、perspective-leakage rate、process-outcome divergence 以及 McNemar / Wilson 检验在任何地方都没有数值，因此"结构化把媒体惩罚抹平"只被证到答案层 |
| 评测与被测系统同源 | Menti-Bench 的 gold 后继状态按 MWM taxonomy 标注、oracle 注入的正是 Mentis 自己的 schema、gold action 由同一批作者裁定；且 S6 约 20× S1 的调用量没有等预算对照（超过 SC@6） |
| ablation 的对照没有匹配形状 | [[2608-GroundingIsntKnowing]] 的 token 替换保留了物体的连通轮廓与精确位置，随机对照却打散全图；因此"关系判断在定位塌掉后仍稳"与"该干预压根没破坏关系判断所依赖的粗粒度位置线索"无法分离。形状匹配的对照（把 mask 区域整体平移后替换）成本极低但未做 |
| 承载结论的有效样本少于标称 | [[2608-GroundingIsntKnowing]] 三个模型中 LLaVA-1.5-7B 的 relation baseline 24.82 恰在 four-way 随机水平、Qwen2.5-VL-7B 的 96.11 逼近天花板，中间只剩 LLaVA-1.5-13B，且全部结论建在 What's Up 一个 614 图的双物体无遮挡桌面 benchmark 上；[[2608-MNISTPro]] 每任务 100 episode 且无 error bar；[[2608-MemoryLies]] 的 vision 导航每格仅 30 episode |
| 观察性几何 probe 的数字不自洽 | [[2601-VisualProjectionSpace]] 的三条 regime 轴建在 projector 输出的有效维数、余弦对齐与扰动斜率上，但 BLIP-2 的 PC1 占比（正文 67.9% / 68.8% vs Figure 2 的约 0.24 / 0.445）与扰动斜率（Table 2 的 1.1895 vs §4.5.2 的 $-0.0183 \pm 0.3290$）两处自相矛盾，Kosmos-2 那条标为 0.9324 的斜率也拟合不出它自己的三个数据点（最小二乘为 3.506）；显著性一侧是对 0.0076 的差（SD 0.1579）报 $t = 10.213$，无效应量、无种子、无多重比较校正，SQA 上的分离只在 LLaVA 显著（$p = 0.0126$），BLIP-2 与 Kosmos-2 分别为 0.983 与 0.9801。观察性 probe 要进入机制证据链，至少需要一个干预对照 |
| 跨模型对照的训练量差一个量级 | [[2608-QwenDrive]] 的 frozen / unfrozen 是同一模型的内部对照、可用，但它与 BEVFormerV2\* 相差 6.34 mAP 这一条不可用——该 baseline 只训了 28K 帧而本文用 607K 帧；其自建 PAI-AV-CoC 的裁判是同家族的 Qwen3.5-Plus，且主表把无法解析的回答计为 0 分计入平均 |
| 闭环评测的排序落在它自己的方差带里 | [[2609-DroneCATS]] 把同一个 Gemini 3.7 Flash 重飞三轮得 43.7±7.8 / 80（54.6±9.7%），单格标准差 1.7–2.5 个 episode 约合 9–13 pp，作者明言同档内名次是噪声。它那条"embodiment 专门化的 Gemini Robotics-ER 2 四格均值 47.5% 低于通用的 Gemini 3.7 Flash 57.5%"的差正是这个量级，因此只能当作与 [[2609-FailBench]] 同向的提示，不能单独成立；主表里 90% 的 OSR 也从未被重飞过 |
| 上界由外部完成的计算给出 | [[Papers/2610-SSpace|S-Space]] 的 94.52 / 91.10 / 95.21 来自题目给定旋转角、规则推出答案的 oracle 流程；SpinBench 无前提部分只有 146 题（单题约 0.68 分），三个模型的直接作答恰好同为 60.96；因果干预只在 Molmo2-ER 一个模型上做过，三轴是图像平面加单目深度的 2.5D 坐标，与 [[2608-QwenDrive]] 的度量级 3D 不是同一种几何 |

**含义**：对"拉长推理链提升 multimodal reasoning"和"扩数据防遗忘"两类流行方案都是警示——前者不扩张视觉访问、后者丢的不是知识而是读出。[[2605-TokenSwap]] 把第三类方案也送进警示名单：等模型再大一点（10× FLOPs 换 2.8%）与加 CoT（方向依基座而定）都不是这条通路上的解；同时它顺手给出一条便宜的仪器化路线——任意纯文本 benchmark 都能机械转成跨模态一致性诊断，且该指标与现有单模态分数近乎正交，值得作为独立报告轴。链条上多出的那一段则改变了最小修法的落点：证据一旦已被取到、甚至已被正确判定，继续加检测器或补数据都不再动它——[[2608-MemoryLies]] 的 oracle 标签换不来额外增益，[[2608-MNISTPro]] 只改变已有证据的呈现方式就回收 35–54 个百分点。两者一起把干预指向"把手里的证据重新组织成模型能一次读完的形式"，而不是继续提高获取或判定的精度；但这两个环境都完全可观测、证据可按坐标无损对齐，同一修法在证据须靠推断补全的场景里是否还成立没有数据。这条最小修法现在有了一个不依赖外部工具也不依赖多轮交互的实现：[[2608-VisLens]] 把重组这一步放回模型内部，读出头只占约 0.05% 参数、基座冻结，换成外部分割模型做同样的裁剪则增益从 +8.4 / +10.0 掉到 +1.0 / +5.3。它同时把修法的边界划出来了一段：物体级语义上外接读出通路近乎免费，而 [[2608-QwenDrive]] 表明度量级 3D 几何上冻结基座外挂训练好的 head 仍差一大截、只有解冻基座才补得回来。两条都是单点证据，合起来只构成一个待检验的分界——读出通路补得动语义、补不动几何——而不是已定的规律。[[Papers/2610-SSpace|S-Space]] 给这条分界加了一个限定：图像平面的相对位置（含单目深度一维）在冻结表征里线性可读、也被行为使用，缺的是对它做旋转一类的变换；"几何"一侧因此至少要分成度量精度不足与变换计算缺失两种失败，前者要解冻基座，后者要补的是推理步骤而非读出。**适用边界**：VAS 的任务限于"一眼看完再算"型，visual search / 多步 grounding 上结论可能翻转；Act2Answer 的二选一格式分辨率有限；TokenSwap 的替换图来自检索与生成两条来源（376 个配对样本上生成图交错准确率高 4.6%，但模型排序不变），其绝对 gap 值随图源可动，跨论文引用时应比较排序而非绝对值。

What Transfers to Action 把读出问题延伸到机器人动作。在 VLM 两种条件均答对、VLA 的预测也都偏向目标的场景对上，交换第 28 层 projector 输出会让动作向配对场景偏移。定位到具体通道则更难：用问答敏感的 VLM 通道预测动作敏感通道，交换物体位置时，重合率为 21.16%，逐层匹配的随机对照为 18.04%；交换指令角色时二者是 15.05% 和 14.92%。整层特征携带动作所用的信息，仍不足以确定问答和动作依赖同一组通道。[[Papers/2612-WhatTransfersToAction#Evidence Ledger|What Transfers to Action C4–C5]]

### 2.9 Agentic visual reasoning 的工具忠实性与自适应性

Solve Vision with Code 让 coding agent 读第一帧和指令，写程序渲染答案视频，再用 VBVR-Pro-Bench 原有规则评分。Codex 的平均分为 0.923，论文引用的视频模型榜单最高为 0.670；该比较统一了输出判据，视频模型分数取自原榜单，实验未给出等算力对照。同一示例可以用输入驱动的算法或固定坐标渲染取得相同分数，判分器识别不了二者。[[Papers/2611-SolveVisionWithCode#Evidence Ledger|SolveVisionWithCode C1–C4]]

**代表论文**：[[Papers/2607-Beacon]]、[[Papers/2607-FaithEyes]]、[[2606-CodeDance]]、[[2606-SenseSearch]]、[[Papers/2612-DemystifyingTWI|Demystifying TWI]]

**核心结论**：thinking-with-images (TWI) 路线的 aggregate accuracy 掩盖了两类结构性退化——模型的调用模式基本锁死在"几乎必调"或"几乎不调"的一端而非按题自适应，且工具在难题上的收益被易题上新引入的错误大部分抵消。机制消融进一步将 crop-and-zoom 型 TWI 去魅为一种习得的**分辨率缺口填补策略（learned resolution gap-filling strategy）**，而非通用的多模态推理脚手架：它在 9 个通用基准上平均落后 Direct VQA 1.38%，仅在 4 个高分辨率基准上占优（+6.45%），且现有模型 61.45%–74.33% 的 grounding 调用发生在关闭 TWI 时本就能答对的题目上（[[Papers/2612-DemystifyingTWI|Demystifying TWI]]）。诊断口径与 reward 侧修复把该路线的评价单位从"平均准确率"改写为"调用时机 × 工具净效应"的分解。检索类工具上还有一个更基本的对照长期缺席：不让模型自己决定何时检索的 training-free RAG，在同一批模型上反而更强（[[2606-SenseSearch]]）。

**诊断口径**：

| 维度 | 定义 | 退化基线 | 出处 |
|:--|:--|:--|:--|
| Mode Adaptiveness（MA_text / MA_tool） | 易题上不调工具的比例 / 难题上调工具的比例；难易由 5 次纯文本采样投票判定（≥4 次对为 text-easy、≤1 次对为 text-hard，2–3 次判 ambiguous 剔除） | 恒调或恒不调的模型 MA_mean 恰为 50% | [[Papers/2607-Beacon]] |
| Tool Effect（Tool-Gain / Tool-Harm / ΔTE） | 被工具解出的难题比例 − 被工具做错的易题比例 | ΔTE ≈ 0 | [[Papers/2607-Beacon]] |
| Tool faithfulness ratio | 答对且含 process image 的轨迹中，是否存在真正呈现所问证据的图 | — | [[Papers/2607-FaithEyes]] |

用这套口径重测既有方法，退化立刻显影：Thyme 的 MA_text 92.95 / MA_tool 4.28（几乎不调）、DeepEyesV2 的 MA_tool 99.71 / MA_text 0.63（几乎必调），两者 MA_mean 分别 48.61 与 50.17，与掷硬币无异；四个 baseline 的 ΔTE 均在 +0.04~+1.74 之间，即工具的净效应接近零。

**两条修复路线**：

- **Beacon（reward 内化"何时该调"）**：Necessity-Aware Adaptive Reward——rollout group 内已存在正确的纯文本回答时，正确的 code 回答 reward 从 1 降到 0.25；"这题需不需要工具"的标签由当前 policy 的组内表现在线决定，而非外部 teacher 打标，规避了 teacher-policy 分布错配与 teacher 工具能力封顶。配套 Hint-Guided Capability Expansion 处理 RLVR 在全错组上无 group-relative 信号的结构缺陷：对全错组注入 expert 生成的 answer-free hint 重采样，策略更新时从输入抽掉 hint、只在 old policy 的 importance-sampling 分母保留，约 40% 的全错组被回收为有效信号。Qwen3-VL-8B 基座，13 benchmark 平均 58.98、MA_mean 58.83（全场最高）、ΔTE +3.14（[[Papers/2607-Beacon]]）
- **FaithEyes（reward + observation 同时补"有没有用上"）**：同一 VLM 换 prompt 兼任 subagent，只看 `(Q, I_t)` 逐张判定 process image 是否呈现所问证据；判词一物两用——注入 observation（判为无用时直接丢图只留判词）并作为 tool reward 的缩放因子 `r_tool = 1 − (n_fail + n_unhelpful)/n_tool`。两处机制选择可脱离本文迁移：reward 用**比例而非计数**，数学上封死"多调工具刷 bonus"（λ_tool 消融全程平均调用次数稳定在约 1 次）；reward **不以答案正确为门**，因为挂钩答案会使难题上失去维持代码可执行性的梯度压力——对照实验中该变体的执行失败率峰值约 18%、调用次数一路掉向零且不再恢复。Qwen2.5-VL-7B 基座，V\*/HR-4K/HR-8K 达 87.4/77.8/72.9（[[Papers/2607-FaithEyes]]）
- **Demystifying TWI（推理期 + 训练期全链路干预与按需 Grounding）**：在 Qwen2.5-VL-7B 基座上覆盖 Thyme SFT、DeepEyes、Chain-of-Focus 与 HART RL，将单步 TWI 拆为 Grounding、Focus（裁剪）、Referring 三个顺序组件，并在推理期与从头复训的 SFT/RL 中运行七档渐进消融。13 个 benchmark 上，Full TWI 在 9 个通用集平均低于 Direct VQA 1.38%（在 DeepEyes 与 CoF 上均单独落败），仅在 4 个高分辨率集领先 6.45%（Thyme SFT 为 12.62%）；无 TWI 的多轮 re-think 对 DeepEyes 和 CoF 提升均不足 1.00%，排除"多轮测试时计算"解释。推理期移除 referring 仅在高分辨率集掉 2.44%（Thyme SFT 保留 12.62% 中的 7.71%，DeepEyes 保留全部），将裁剪图替换为原图、涂黑背景或纯黑图平均变化不超过 0.95%；但从头重训时替换 focus 的掉点（−0.84%）大于推理期（−0.50%），说明正确的 crop 反馈主要在训练期起作用，而 RL 对 SFT 后的定位质量改动极小（V\*Bench 上 CoF SFT vs RL 平均 IoU 0.503 vs 0.499，Thyme 首个框命中中心率 60.54% vs 58.33%）。HRBench8K 151 道受控分辨率搜索题给出因果判据：固定裁剪源 7,680 px、将输入从 3,840 px 降至 512 px（resolution gap 2×→15×）时，TWI 增益在 CoF 从 1.99% 升至 13.25%、DeepEyes 从 1.99% 升至 11.70%，继续降至 256 px（30×）因无法定位回落至 7.28% 与 8.83%。同时，同一模型在关闭 TWI 时对自身触发 grounding 的题目原本即可答对 61.45%（Thyme SFT，调用率 73.47%）、73.97%（DeepEyes，100.00%）和 74.33%（CoF，40.33%）。两项直接干扰也证伪了泛化假设：V\*Bench 4× 超分裁剪图反而使 DeepEyes 降 0.87%、CoF 降 3.49%（超分输入图对无 TWI base 提升 15.01%，大于 TWI 模型，且 bicubic 在 11/12 输入条件持平或优于 Swin2SR）；复现 HART 全量降采样强制 grounding RL 后，目标覆盖率 50.66%→68.91% 但平均 IoU 0.319→0.238，模型靠画大框刷覆盖率。按需干预给出直接修法：Thyme SFT 仅降采样 80,395 条需 grounding 样本使每题步数从 0.88 降至 0.62（70.93% vs 71.50%，$p=0.422$），配对训练（降采样 grounding + 全分辨率直答）降至 0.32 步（70.02% vs 71.27%，$p=0.125$）；HART RL 引入仅在降采样答错时奖励的 optional grounding 后，grounding 率从 99.96% 降至 61.92% 且准确率从 34.98% 升至 41.74%（[[Papers/2612-DemystifyingTWI|Demystifying TWI]]）。**边界**：全部实验基于单一 7B 基座 Qwen2.5-VL-7B，聚焦 crop-and-zoom 型 TWI（未覆盖代码绘图、几何辅助线或图像旋转等改变视觉表征的工具），且 13 个 benchmark 中 11 个采用 300 题固定子集

**一条没有被讨论的负对照**：[[2606-SenseSearch]] 训了一个三工具（文本搜索、以图搜图、裁剪）的多轮检索 policy——约 3,000 条 cold-start SFT 轨迹 + BN-GSPO RL，Qwen2.5-VL-7B 基座，7 个检索 benchmark 平均 57.43，高于 MMSearch-R1 的 52.49。但它自己的 Table 1 里，training-free 的 RAG workflow（固定检索一次后直接作答）对每一个被测模型都高于让模型自主决定何时检索的 agentic workflow：GPT-4o 63.47 对 60.93、Gemini-2.5-Flash 62.29 对 58.05、GPT-4o-mini 58.36 对 45.65、Qwen2.5-VL-32B 58.09 对 53.45、Qwen2.5-VL-7B 50.04 对 35.50；训练后的 57.43 仍低于其中四个 training-free 结果。论文没有提及这组对照。这不否定 agentic 检索的价值——RAG workflow 每题固定一次检索、不处理需要改写查询或多跳的题，两侧的开销与覆盖面本就不同——但它把缺口指得很具体：该路线目前缺的是一条"什么题值得让模型自己决定"的判据，而不是更强的 RL。同一篇的三段增益拆解与本节既有读数同形：脚手架 27.70→35.50（+7.80）、cold-start SFT 35.50→53.06（+17.56）、RL 53.06→57.43（+4.37），RL 只占总增益的 15%。

**必须打折的地方**：

| 问题 | 证据 |
|:--|:--|
| 增益的主要来源不是新 RL 组件 | Beacon 相对 base 的 6.07 点中约 4.00 来自 SFT、整个 RL 阶段约 2.07，其中 vanilla GRPO 仅 +0.19；这恰好复现了它自己引用的"提升主要来自 SFT"的既有诊断。[[2606-SenseSearch]] 在检索侧给出同一形状的三段拆解：脚手架 +7.80（占 26%）、cold-start SFT +17.56（占 59%）、BN-GSPO RL +4.37（占 15%） |
| 基座代差混入主表 | Beacon 建在 Qwen3-VL-8B 上而四个 agentic baseline 为 Qwen2.5-VL-7B——未经任何 agentic 训练的 base 在其 Table 2 六项平均（43.97）已高于全部 7B agentic baseline（33.76~38.11）；同量级对照只有 Metis-8B，优势收窄到 +1.48 / +3.27 |
| "省算力"的动机与实际行为相反 | Beacon 的 MA_text 仅 22.91，五个数据集实际调用率 70.65%~95.36%，高于被它批评为"缺自适应性"的 Metis（15.72%~54.32%）；其 MA_mean 优势几乎全部来自 MA_tool 一侧 |
| Tool-Harm 未被控制 | Beacon 平均 Tool-Harm 6.15 为全表最高（Metis 仅 1.10），ΔTE 优势全来自 Tool-Gain；MathVista 上 ΔTE −0.38，按其自身口径工具净有害 |
| 评测轴与训练目标同源 | FaithEyes 的评测 faithfulness rubric 是训练 subagent rubric 的加严版（同一概念"所问目标是否出现在处理图中"，差别在信息集与严格度），只有 FaithEyes 被直接优化到该轴上，baseline 从未见过；[[2606-SenseSearch]] 的 RL reward judge 与最终评测 judge 同为 GPT-4o |
| 只证到 action level | 两篇诊断问题时用的是"移除 process image 后预测几乎不变"这类反事实证据，验证自身修复时却换成 judge 打分的比例指标；FaithEyes 自认 answer-level reliance gap 未关闭 |
| 无预算匹配对照 | FaithEyes 每次工具调用多一次 subagent forward，全文不报 latency 或 token 开销；其 Table 1 显示仅在推理期给 Thyme 插一个外部 32B 判词、不做任何训练，V\* 即从 82.7 升到 85.8（距 FaithEyes 87.4 仅 1.6 分），暗示相当部分增益来自"多一次带视觉的复核"这一通用机制。Beacon 调用频率远高于 baseline，等推理预算下的对比同样缺失。同一缺口在 GUI 定位脚手架上原样重现——[[2608-GUILens]] 的 +13.1~+24.9 全部对照单次调用 baseline，而其高精度配置每样本要发起十余次模型调用；把耗时与时间窗口纳入同一指标后，[[Papers/2611-TimeToGround|Time to Ground]] 显示 H200 上 9 组 local zooming 虽提升 Acc 2.65–9.75 pp，却在全部 9 组拉低 H-GATE 1.23–5.52 分，3 组 thinking 拉低 7.7–25.0 分。[[2606-SenseSearch]] 把开销量出来了却没有配对照：其评测期工具调用数为未训练基座的 1.6–49 倍（MMSearch 535 对 327、HR-MMSearch 910 对 562、V\* 341 对 7），而它引用的"约 4 次降到 2 次"是训练步曲线，不是与 baseline 的效率比较 |
| SOTA 宣称的作用域在摘要里被放大 | [[2606-SenseSearch]] 正文把 SOTA 限定在"7B 以下开源 agentic 模型"，摘要与引言去掉了该限定；其视觉理解均值 72.8 只高于 DeepEyes 0.3 分，而单项上 V\* 83.8 低于 Pixel-Reasoner 84.3、HR-Bench 8k 69.8 低于 GPT-4o 70.4。摘要里那个 "19.18%" 也没有指明参照对象，它等于 38.52 减去未训练基座的 19.34，不是与 MMSearch-R1 的差 |
| 强 teacher 依赖未被剥离 | Beacon 的 SFT 轨迹合成、RL hint 生成与答案判分兜底同为 Gemini 3.1 Pro；FaithEyes 的判定 rationale 由 Qwen3-VL-32B 生成、accuracy/consistency 兜底由 Qwen2.5-VL-72B、faithfulness 评测由 Qwen3-VL-235B-A22B。两篇均无 teacher 消融，"机制有效"与"强 teacher 蒸馏有效"无法分开 |
| baseline 数字跨论文不一致 | 同一 DeepEyes-7B 在 [[2606-CodeDance]] 记 V\* 90.4 / MathVerse 47.3，在 [[Papers/2607-FaithEyes]] 记 84.3 / 44.3——这批 benchmark 的评测协议（分辨率上限、温度、答案抽取）远未统一，1.6~2.6 分的领先须在同一 harness 下复现才成立 |

**与 §2.8 的关系**：这是 "decodable ≠ used" 在工具层的同构变体——process image 被生成（证据在）但答案并不依赖它（读不出）。差别在于 §2.8 的证据藏在 hidden states、只能靠 probe 与注意力屏蔽间接检验，而此处证据就在 observation 通道里，本可以直接做干预（移除或替换被判 helpful 的裁图，看答案是否改变），两篇却都停在 judge 打分的代理指标上。

**适用边界**：全部结论建立在"工具 = 沙箱内确定性、无副作用、可回滚的 Python 代码"这一设定上。工具自身带噪声（检索、真实 GUI 操作、物理执行）时，NAAR 依赖的"组内是否存在正确纯文本回答"这一在线标签会被工具噪声污染，text-easy/text-hard 的划分也不再稳定——这是把该框架迁移到 GUI 或 embodied 场景时最先断裂的地方。[[2606-SenseSearch]] 正落在这个预测的适用范围内（工具是真实检索，返回内容带噪、不可回滚、跨时间不稳定），但它没有报告任何 MA/TE 口径，该预测因此仍未被检验；把这套分解套到已有的检索 agent 上是一次成本很低、尚无人做的复算。

---

## Datasets & Benchmarks

| Dataset/Benchmark | 任务类型 | 规模 | 评估指标 | SOTA | 特点 |
|:------------------|:---------|:-----|:---------|:-----|:-----|
| **VQAv2** | Visual QA | ~200K questions | Accuracy | GPT-4V 领先 | 自然图像问答基准 |
| **TextVQA** | Text-rich QA | ~28K questions | Accuracy | CogAgent SOTA | 文本密集场景问答 |
| **DocVQA** | Document QA | ~50K questions | ANLS | CogAgent SOTA | 文档理解基准 |
| **MM-Vet** | Multimodal evaluation | ~2K tasks | MM-Vet score | GPT-4V 领先 | 综合多模态评测 |
| **POPE** | Hallucination | ~3K images | Accuracy | CogAgent SOTA | 幻觉检测基准 |
| **MME** | Multimodal evaluation | 14 subtasks | Perception + Cognition | 多模型评测 | 感知+认知分离评测 |
| **MMMU** | Multi-discipline | ~12K questions | Accuracy | GPT-4V 领先 | 大学级多学科问答 |
| **ScanRefer** | 3D Grounding | ~51K descriptions | Acc@0.25 | VLM-Grounder: 51.6% | 3D visual grounding |
| **Nr3D** | 3D Grounding | ~41K descriptions | Acc | VLM-Grounder: 48.0% | 3D referring expression |
| **Mind2Web** | Web Navigation | ~2K tasks | Success Rate | CogAgent SOTA | Web agent benchmark |
| **AITW** | Android Navigation | ~560K episodes | Action Accuracy | CogAgent SOTA | 移动端操作 benchmark |
| **ScreenSpot** | GUI Grounding | Multi-platform | Accuracy | GUI-Lens (GPT-5.5) 96.8 (v2，推理期脚手架) / ScaleCUA-32B 94.7 (v2) | GUI grounding 评测 |
| **ScreenSpot-Pro** | 高分辨率 GUI Grounding | 专业软件截图 | Accuracy | 脚手架档 GUI-Lens (GPT-5.5) 87.9（非等推理预算；同基座单次调用 74.8）/ 专用模型档 GUI-AIMA-3B 61.5（含 zoom-in）/ ToolTok-4B 61.1 / ScaleCUA-32B 59.2 | 高分辨率/小目标 grounding；两档不可直接比较 |
| **ScreenSpot-Efficiency (SS-E)** | GUI Grounding 效率与时效性 | 9,160 条真实录屏任务（Routine 5,149 / Time-sensitive 4,011），6 平台 36 场景 | Acc / Acc-S / Latency / H-GATE | Qwen3.5-397B-A17B (8×H200) 42.2% Acc / 43.0 H-GATE（人类专家 99.0% / 66.2） | 逐任务标注 11 名专家耗时；H-GATE 与人类偏好一致率 84.00%；分布偏斜（Windows 82.14%、QHD 78.36%） |
| **RefCOCO** | 2D Grounding | ~50K expressions | Acc@0.5 | 多模型竞争 | 经典 referring expression |
| **FactIP** | World-grounded Generation | 12 categories | Human preference | Unify-Agent 接近 closed-source | 长尾概念生成评测 |
| **SynthDocBench** | Long-context Doc VQA | 200 docs / 1,788 题 | ACC（LLM judge） | Gemini-3.1-Pro 0.725 | 全合成受控诊断；因子可独立控制 |
| **SearchGen-Bench** | Knowledge-intensive T2I | 751 test / 12 失败类 | 9 分量 judge 评分 | GPT-Image-2 71.2 | 知识密集生成；附冻结 search corpus 可离线复现 |
| **GUIGuard-Bench** | GUI Privacy | 241 轨迹 / 4,080 截图 | detection + plan fidelity | strict full match ≤8.8% | trajectory-conditioned 隐私评测 |
| **CMGUI-Bench** | 中文 Mobile GUI Navigation | 390 episodes / 2,574 steps | Step/Task Acc | SecAgent-3B 96.4/80.0 | 多合法 action 标注，减 false negative |
| **State-Belief Probes** | 跨模态证据冲突诊断 / GUI | 735 paired probes | stale-structure follow rate | 结构跟随率最高 0.88 | pixel/structure 单变量干预 + live episode |
| **EvoGUI** | GUI 状态转移诊断 VQA | 3,000 / 120 domains | ACC | best 60.4 | trajectory-derived offline probe |
| **TokenSwap-Bench** | 跨模态一致性诊断（同题只换承载模态） | 1,516 题 / 6,946 次替换 | Modality Gap（纯文本 acc − 交错 acc） | 最小 gap Gemini-3-Flash 4.2%（42 模型均值 19.6%） | 可由任意纯文本 benchmark 机械转换；与单模态分数近乎正交（$r=-0.028$）；未含"能否认出替换图"的对照 |
| **Menti-Bench** | 心理状态世界建模（文本 / 图像 / 有声视频） | 448 records / 2,688 gold 后继状态 | final-action F1（6 选 1） | Mentis-S6 87.9（human 98.5） | 六级必要性阶梯 + oracle 级联；仅报终局 F1，过程级指标定义了但无数值 |
| **MNIST-PRO** | glimpse 式主动感知诊断（部分可观测） | L1 224×224 / L2 224×448 画布，64×64 窗口，36/78 步预算 | exact-sequence accuracy | Gemini-3.7-Flash 75.0/47.0（MCP harness 下 88.0/63.0） | 全可观测对照 94–99 给出上界；同轨迹 offline canvas 反事实把"采集"与"解释"分开；每任务 100 episode，无 error bar |
| **SpatialSTALE** | 空间记忆过期的检测–导航配对诊断 | 8×8 FrozenLake，64 条记忆/局，3 档 change regime | 检测 F1 + 下游成功率/死亡率 | text 检测 F1 >0.88；vision 侧 0.067–0.887 | 同一 ground truth 只换观测形式；自带 NoMemory 与 oracle-label 两组对照，且含知觉对照（真安全 vs 真致命下的误标率）|
| **HR-MMSearch** | 高分辨率 + 时效性多模态检索 | 305 张 4K 图 / 8 域 / 2025 年后来源 | 检索问答准确率 | SenseSearch-RL 38.52（MMSearch-R1 20.33，未训练基座 19.34） | 目标小且需外部检索才可答；只报图片数，未报题量、标注者一致率与人类上限 |
| **FailBench** | 机器人执行失败检测（VLM-as-judge 可信度） | 14 个独立来源（12 真机 / 2 仿真），2,197 条（1,176 失败 / 1,021 成功） | macro balanced accuracy | Gemini 3 Flash 0.77（随机 0.50） | 5 个专训检测器全部低于各自基座（−0.002~−0.088）；自带类别先验对照（"恒答失败"在两个已发布测试集划分上分别值 0.797 / 0.890）；无人类基线与标注者一致率 |
| **ReactHuman** | 突发物理事件下的反应式决策（humanoid，freeze-and-predict） | 17 个事件 family；评测子集 306 场景（Catch/Dodge/No_Action = 141/156/9），7 模型共 2,138 次决策 | SAA / Safety Validity / d_end / AIA / HDE | SAA 最高 GPT-5.5 63.7（7 模型均值 54.0，恒答 Dodge 基线 51.0） | 动作由运动计划经固定规则反推；指标全部用仿真 ground truth 计算而非执行结果；Safety 不惩罚该接时躲避；单次运行、无置信区间 |
| **DroneCATS** | MLLM 直接闭环控制的无人机导航 | AirSim，4 格 × 20 episodes / 模型 | 进入半径率 OSR + 宣告成功率 SR | 四格均值最高 Gemini 3.7 Flash 57.5% | 动作空间只在 prompt 里声明、模型自行宣告终止；自带三次重飞的方差审计（43.7±7.8 / 80）与三种成功判据的重算审计 |

**Benchmark 演进趋势**：
- 从自然图像问答（VQAv2）到文本密集场景（TextVQA、DocVQA）
- 从 2D grounding（RefCOCO）到 3D grounding（ScanRefer、Nr3D）
- 从单一模态评测到多学科综合评测（MMMU）
- 从理解任务到理解+生成统一评测（FactIP、SearchGen-Bench）
- 从覆盖式 leaderboard 到受控诊断仪器：[[2607-SynthDocBench]] 独立控制文档长度/页深/layout/模态因子，把失败归因到具体因子（长度衰减、中段位置盲区、长文档 chart 崩溃）
- 从单帧安全评测到 trajectory-conditioned 评测：[[2601-GUIGuardBench]] 把 privacy 定义为任务上下文属性（task necessity），而非静态敏感类别识别
- 从"新建 benchmark"到"机械改造既有 benchmark"：[[2605-TokenSwap]] 用概念级图文替换把任意纯文本考题转成跨模态一致性诊断，成本低于从头标注，且产出的指标与既有单模态排行榜近乎正交——但改造流水线本身依赖某个 MLLM 做过滤，家族偏差需另行对照
- 从"报告端到端分数"到"在同一条轨迹上做配对反事实"：[[2608-MNISTPro]] 把已采集的 glimpse 事后拼成一张画布重判、[[2608-MemoryLies]] 把学得的 stale 标签换成 oracle 标签，两者都不改变 agent 实际拿到的证据，只改变证据的呈现或标注，因而能把失败归到链条的具体一环而非笼统的"能力不足"
- 从"比谁分高"到"先跑一遍平凡基线"：[[2609-FailBench]] 在给失败检测器排名的同时，按各自发布测试集的类别先验重算了"恒答失败"能拿到多少分——RoboFAC-7B 的发布值 0.806 对应的平凡基线是 0.797，ViFailback 的划分下恒答失败值 0.890 而其报告基座分为 0.900。这道对照的成本接近零，却几乎没有 benchmark 默认报告，而它决定的是"该检测器是否真的在看视频"。[[Papers/2609-ReactHuman|ReactHuman]] 是少数主动报告这道对照的 benchmark：恒答 Dodge 的多数类基线 SAA 51.0%，7 个模型均值 54.0%，其中 3 个低于它；七模型多数投票 62.1% 也不超过最好的单模型 63.7%，错误在模型之间高度相关
- 从"报一个数"到"同时报判据与方差审计"：[[2609-DroneCATS]] 把成功判据换三种口径重算（只按首次宣告计分翻掉 182 次成功里的 95 次，改按"轨迹曾进入半径"计分则 337 次失败里 61 次转为成功），并用三次重飞给出 43.7±7.8 / 80 的方差带、明言同档内排序是噪声。闭环 benchmark 的绝对分数主要由协议决定，不报协议敏感性就无法跨论文比较

---

## Key Takeaways

1. **高分辨率视觉编码是 VLM 在文本密集场景的关键突破，推理期裁剪只补分辨率缺口且在实时效率上往往倒扣**：CogAgent、MobileFlow 等证明，支持 ≥1120x1120 输入的双分辨率编码器可显著提升 GUI、文档等场景的理解能力，解决了传统 VLM 固定分辨率（224x224）的瓶颈。同一瓶颈在推理期有 training-free 的对应路线——由模型自选放大区域的序贯观察（[[2608-GUILens]] 在同基座上把 ScreenSpot-Pro 提升 13.1~24.9 分），且三 backbone 消融显示裁剪对最强基座仍值 10.4 分，说明分辨率是架构层的信息瓶颈。两项后续对照进一步划清了这条路线的边界：[[Papers/2612-DemystifyingTWI|Demystifying TWI]] 证明 crop-and-zoom 型 TWI 的增益随输入与裁剪源的分辨率缺口扩大而出现（HRBench8K 受控实验 gap 2×→15× 时增益从 1.99% 升至 11.70%–13.25%），在 9 个通用基准上反而落后 Direct VQA 1.38%；[[Papers/2611-TimeToGround|Time to Ground]] 则在 GUI 场景纳入端到端耗时与时间窗口后发现，9 组 local zooming 虽提升 Acc 2.65–9.75 pp 却全部拉低人类参考效率 H-GATE（−1.23 至 −5.52），3 组 extended reasoning 使 H-GATE 下降 7.7–25.0 分。推理期裁剪与长思考仅在静态高分辨率且不计延迟的设定下划算，不构成通用的准确率—效率双赢。

2. **Zero-shot grounding 利用 VLM agent 能力而非专门训练**：VLM-Grounder 展示了通过动态拼接 + feedback loop + multi-view ensemble，无需 3D 训练数据即可实现较强的 3D grounding。这条路线适合数据稀缺场景。

3. **理解-生成统一是 VLM 发展的明确趋势，但架构尚未定型**：LLaDA2.0-Uni、Unify-Agent 等工作将多模态理解和生成放在同一框架，避免了两阶段系统的表征不对齐问题。原版认为 discrete diffusion + MoE 是主流架构选择，但 2026H2 的 RL 后训练工作（[[2607-BRAID]]、[[2607-SpectraReward]]、[[2607-SearchGenBoundary]]）全部收敛到 BAGEL 系 hybrid AR-diffusion 基座，主流架构之争未决；[[2606-Orca]] 进一步把"统一"从理解-生成扩展到 world state transition + 多 decoder 读出。外延每扩一格，通用多模态理解就出现一次可测的回退：[[2609-PhysBrain15]] 把动作与未来视觉状态并进同一词表后，12 项通用多模态里 7 降（MVBench −2.46、MME −62.6）；[[2609-Gander]] 并入 full-duplex 实时交互后，相对自身基座 WorldSense 回退 6.08、Daily-Omni 回退 1.67，而它的 vision tower 全程冻结且 bit-for-bit 未变——代价不必然落在视觉编码器上。两篇都缺"同等算力只训通用数据"的对照，因此这是一条代价确凿、成因未定位的扩展路线。

4. **Human preference alignment 开始向多模态迁移**：将 RLHF/DPO 技术迁移到 VLM，优化真实性、安全性、推理能力，是当前 VLM 走向可靠部署的关键一步。

5. **效率优化技术（KV cache、layer-wise scaling）可在不重新训练的前提下显著降低开销**：GUI-KV、LaSM 等工作证明，通过 inference-time intervention 可实现计算效率提升和安全性增强，部署门槛低。2026 年两篇 GUI 场景 KV 压缩工作（[[2606-StarKV]]、[[2603-STLiteKV]]）从不同诊断独立发现：通用压缩的结构先验（共享 saliency map、分层预算）在 GUI attention 结构下失效，且中等预算压缩可精度不降甚至略超 full cache——GUI 历史 visual token 存在系统性冗余，压缩从纯有损 trade-off 变为可能的净增益（反超幅度小、仅 7B 开源模型验证）。

6. **VLM 正从被动理解器走向主动 agent backbone**：GUI Agent、3D grounding agent、world-grounded synthesis agent 等工作表明，VLM 不只是"看图说话"，而是可以成为多模态 agent 的感知与决策核心。

7. **多模态 RL 后训练成为新前沿，reward 转向复用 MLLM 自身能力**：[[2607-BRAID]] 让 policy gradient 第一次贯穿文本 token 与图像去噪路径；[[2607-SpectraReward]] 证明 frozen MLLM 的 prompt likelihood 一次 forward pass 即可做 T2I reward，且 reward-policy 分布对齐比 reward model 规模更重要（自打分超 235B 外部 reward）——该发现对整个 RLHF/RLAIF 都有参考价值。理解侧 [[2606-VisPlay]] 把 reward 推到零外部依赖（自身 majority-voting 伪标签 + 不确定性课程），但伪标签质量逐代下滑（72.0→61.0）表明纯自我共识的监督会自噬。[[2608-CoRLCohort]] 顺着这条裂缝往下：它把自我共识的退化写成定理（对奇数 K，self-rewarding 的期望更新方向恒为 $\mathrm{sign}(p-1/2)$，即在做对不到一半的题上必然强化错误），并用一个独立预训练 peer 的多数票替换自身多数票，5 个 VLM 上平均 +2.3~+7.2。但其等预算对照里增益极不对称（弱 agent +3.19/+4.86，强 agent +0.53/+1.43），主效应更像隔着多数票的单向传递而非共识本身生效；且该范式的前提"两个模型不会同时错成同一答案"（该文在 MATH L3–5 上量到 1.8%–5.2%）随答案空间收缩而失效，多模态里的多选题与小离散动作空间正落在失效侧。免标注 reward 因此仍无同时摆脱"闭源裁判"与"共识偏差"的方案，只是偏差的来源从模型自身挪到了 cohort。"那就为判定任务单训一个 verifier"这条退路也刚被测过一次并失手：14 个独立来源、2,197 条轨迹上，5 个专训失败检测器全部低于各自基座（−0.002~−0.088），其中一个的发布分数与"恒答失败"这条平凡基线只差 0.009（[[2609-FailBench]]）。五个 delta 均无方差报告，因此结论不是"专训无用"，而是判定质量必须在训练分布之外测、并配一条类别先验对照才算测过——这两项在当前的 reward model 与 judge 报告里几乎都缺席。

8. **"Decodable ≠ used"是跨域收敛的机制发现**：[[2607-VisualAccessBoundary]] 的 probe-vs-decode gap 与 [[2606-Act2Answer]] 的"中层可解码、action head 近随机"互为印证——VLM 的瓶颈从表征缺失转向读出通路。CoT 增益来自更长的语言计算而非持续回看图像，上限受 perceptual readout 制约。黑箱侧的规模化读数与之同向：同一题目只改承载模态，42 个 MLLM 全部掉分、均值 19.6%，且该 gap 与模型的纯文本分、纯图像分几乎不相关（$r=-0.028$），因而是一条必须独立报告的轴而非现有指标的副产品（[[2605-TokenSwap]]）。但这层证据只测出差距，未分解成因——它没有排除"弱模型压根没认出替换图"，因此不能反过来当作读出通路假说的确证。同一条通路上还有一个方向相反的限定：把物体内部的 visual token 换成常量 embedding 后 localization 掉 5.37~64.93 点而 relation 最多掉 1.32，反倒是向外扩一格吃进周边像素才伤到 relation（[[2608-GroundingIsntKnowing]]）——被行为真正依赖的是粗粒度的 object-centered layout，而非精确边界。若该结论能出得了这篇的双物体无遮挡桌面场景，用坐标监督去撬动关系推理就是在优化一个不必要的中间量；但它的对照只匹配了 token 数量、没有匹配形状，而被替换区域的轮廓与位置恰好被保留，现有证据还不足以据此调整 grounding 训练的资源分配。

9. **GUI grounding 与端到端 agent 能力显著解耦**：[[2509-ScaleCUA]] grounding 开源 SOTA 但 OSWorld 仅 17.7%（落后 RL 系近一倍）；分辨率与数据配比对两种能力的影响方向相反——"grounding 强则 agent 强"的隐含假设不成立，data scaling（SFT）与 RL 是互补而非替代关系。

10. **VLM agent 的新瓶颈是把内部信号变成可靠控制接口**：[[2607-MHLC]] 从 hidden-state trajectory 读出 handoff/tool/abstention 决策，[[2607-HyGAE]] 则把 token/turn credit 统一进同一 critic；两者分别处理 inference-time control 与 training-time credit assignment，但都只在可控、短 horizon setting 中成立。下一阶段不能只报 aggregate success，必须报告 false-retain/false-handoff、wrong intervention、trajectory 长度与 calibration drift。

11. **"有没有调工具"必须与"调了有没有用"分开测量，crop-and-zoom 型 TWI 的增益主要来自分辨率缺口填补**：[[Papers/2607-Beacon]] 给出的 MA_mean = 50% 退化基线立刻暴露出现有 agentic VLM 基本锁死在"几乎必调"（DeepEyesV2 MA_tool 99.71）或"几乎不调"（Thyme MA_text 92.95）的一端，四个 baseline 的 Tool-Gain 减 Tool-Harm 净效应均在 +0.04~+1.74；[[Papers/2607-FaithEyes]] 从另一侧证明"答对但 process image 与问题无关"是常态，并给出两条可迁移的 reward 设计（按有用比例而非调用计数计分、不以答案正确为门）。[[Papers/2612-DemystifyingTWI|Demystifying TWI]] 补上了推理期与训练期的直接干预证据：现有模型 61.45%–74.33% 的 grounding 调用发生在关闭 TWI 时本已答对的题目上，推理期替换裁剪图对准确率影响不超过 0.95%（训练期替换掉点更大，−0.84% vs −0.50%），而按需降采样或配对 SFT（步数 0.70→0.32，准确率无显著损失）与 optional grounding RL（调用率 99.96%→61.92%、准确率 34.98%→41.74%）可直接削减冗余调用。检索侧还缺一个更基本的对照：同一批模型上，固定检索一次的 training-free RAG 对五个模型全部高于让模型自主决定检索时机的 agentic workflow（GPT-4o 63.47 对 60.93、Qwen2.5-VL-7B 50.04 对 35.50），训练后的 SenseSearch-RL 57.43 仍低于其中四个（[[2606-SenseSearch]]）。两侧覆盖面本就不同（RAG 不处理需改写查询或多跳的题），但它说明"何时值得让模型自己决定"既没有判据，也还没被当作必报对照。

12. **开源基座的视觉侧默认前提正在松动，但 encoder-free 在实测算力内仍有代价**：[[2607-Gemma4]] 取消视觉 encoder（encoder-free 直投）、[[Papers/2607-KimiK3]] 保留 ViT 但取消对比学习初始化（MoonViT-V2 从零 NTP 训练），两条路线同时质疑"必须从 CLIP/SigLIP 预训练 encoder 出发"。encoder-free 一支已有同规模受控对照：11 对 MoE decoder 上它的多模态 scaling 指数更陡，但在实测的 $10^{20}$–$10^{21}$ FLOPs 内同 loss 始终需要约 1.25 倍算力，交叉点 $6.1\times10^{21}$ FLOPs 是外推值，GUI / OCR 类题型追赶最晚（[[Papers/2609-EncoderFreeScaling|EncoderFreeScaling]]）。可操作的含义是：在这个算力区间以下、尤其面向文本密集界面时，保留预训练视觉塔仍是更省的选择。取消对比学习初始化那一支仍只有单一规模点——Kimi K3 对该反转只提供了梯度范数曲线与一句"视觉评测持平"的定性表述，而它自己上一代 K2.5 的结论恰恰相反。

13. **"判定正确"到"决策改变"之间还有一次独立断裂**：[[2608-MNISTPro]] 把同一条探索轨迹已采集的 glimpse 事后拼成一张画布重新呈现，Claude-5-Opus 从 41.0/13.0 回到 76.0/67.0；[[2608-MemoryLies]] 中所有踩中 stale 格而死的 OMCD run，检测 F1 都在 0.9 以上——那条记忆已被检出并从提示里删掉，动作还是没变，而把学得标签换成 oracle 标签测不出任何进一步增益（逐 seed 检测 F1 与成功率的相关系数 +0.005~+0.060）。两者一起说明，证据获取与证据判定都达标之后仍有一段独立损耗，最小修法落在"把已有证据重组成模型能一次读完的形式"，而不是继续提高前两段的精度。两个环境都完全可观测、证据可按坐标无损对齐，是否迁得到证据须靠推断补全的场景没有数据；MNIST-PRO 每任务 100 episode 无 error bar，MemoryLies 的机制分析只在 GPT-4o 上做。

14. **离散动作空间的 grounding 来自写明的映射，不来自名字的语义**：把 VLM 的每步决策限制成一组语义动作单元时，2×2 消融把功劳定位到了上下文里那份 token→效果的确定性说明书——任意符号 + 文字约定 19/20 几乎追平语义名 + 约定 20/20，只给语义名 18/20，只给任意符号不给约定掉到 1/20，且模型自行探测推断出的映射只有 23.3% 正确（[[2609-ShowHarness]]）。与 [[2608-MissClick]] 的坐标位权、[[2606-TowardsGUIAgents]] 的 anchor→extent 层级合看，三处接口指向同一件事：决定能力上限的是接口把"这个 token 会造成什么"写明到什么程度，而不是它的抽象层级或命名是否自然。对 GUI agent 的推论可直接使用——纠结动作命名的自然度不如把每个可用操作的效果显式写进上下文。证据来自真机 manipulation 的单篇工作，每格 20 trials、无重复 run，量级判断可用、精确差值不可用。

---

## Open Problems

### 5.1 核心技术挑战

1. **长上下文多模态推理的瓶颈**：当前 VLM（如 CogAgent、LLaVA）在处理长序列图像、多视角输入时面临 context window 限制。虽然 GUI-KV 等尝试压缩 KV cache，但如何在保持理解质量的前提下支持超长多模态上下文仍是开放问题。新证据加剧了该问题的紧迫性：[[2607-SynthDocBench]] 证实 lost-in-the-middle 在视觉长文档上复现（5/8 模型中段掉 5-18 pp），且长文档下 chart 理解以 visual hallucination 方式崩溃；[[2603-SecAgent]] 的自然语言 semantic context 压缩（1 帧历史接近 5 帧性能）是低成本缓解路线，但压缩状态缺 factuality 校验。KV 侧 [[2606-StarKV]]/[[2603-STLiteKV]] 显示 GUI 历史 KV 可在 20-40% 预算下基本无损甚至略超 full cache，但两者的 stale 判据都是注意力/相似度启发式——不检验被保留的证据是否仍反映当前真实界面状态，"按证据时效性而非注意力冗余淘汰历史"仍是空白。

2. **理解-生成统一的表征最优设计**：LLaDA2.0-Uni 采用 discrete diffusion + MoE，Unify-Agent 采用 separate backbone + retrieval，两者架构差异显著。哪种设计在效率、质量、泛化上最优，尚无定论。RL 后训练侧 [[2607-BRAID]] 证明 advantage 可贯穿异构模态，但仅在 BAGEL-7B 单 backbone 验证，跨架构泛化未知。

3. **VLM 的细粒度 grounding 稳定性**：在高噪声、遮挡、动态布局场景下，VLM 的 grounding 能力仍不够稳定。Continual GUI Agents 提出 anchoring reward，但更鲁棒的 scale-invariant grounding 机制需要进一步研究。[[2602-ToolTok]] 的离散相对 tool token 是绝对坐标之外的一条候选路线（跨分辨率/宽高比鲁棒性显著提升），但 FAR/MID/CLO 固定 pixel delta 并非完全 scale-invariant，且未经 online 长任务验证。开源模型上还有一种更基础的失效尚未被任何 grounding benchmark 覆盖：输出与输入解耦——同一时间步对四张不同观测图给出完全相同的像素，Qwen3.5-9B 占 70% 的步骤、27B 占 58%，三个前沿模型为 0%（[[2609-DroneCATS]]）。单图定位准确率看不见这一类退化，要测它只需一道同批次多图同题的一致性对照，而目前没有 benchmark 报告它。

4. **生成模型的 knowledge boundary 发现**：[[2607-SearchGenBoundary]] 证明"哪些知识内化、哪些外部检索"是 (prompt, generator) 的联合属性且随训练漂移——盲搜有害、边界不可先验预测、必须跑完整 co-training 才能发现。低成本的边界估计方法缺失，该问题与 agent 的"何时调工具"calibration 同构。

### 5.2 数据与评测挑战

5. **多模态偏好标注的高成本**：Human preference alignment 需要大量高质量偏好数据，但多模态场景下的标注成本远高于纯文本。如何利用 AI-assisted annotation 或 self-generated preference signal 降低成本，是关键问题。[[2607-SpectraReward]] 的 prompt-likelihood reward 提供了零标注起点，但只覆盖 alignment、不度量 aesthetics/fidelity。[[2606-VisPlay]] 展示了完全免标注的 self-play 路线（47K 无标注图像自举出训练信号），但 majority-voting 伪标签继承模型自身系统性偏差且逐代变脏（72.0→61.0）。[[2608-CoRLCohort]] 把 verifier 换成一个独立预训练的 peer，从而不再依赖模型对自身的共识，但它同时把问题的形状说清楚了：可用性取决于"两个模型同时错、且错成同一答案"的比例 $w$（该文在 MATH L3–5 上量到 1.8%–5.2%），而 $w$ 随答案空间收缩而上升——多模态里的多选题与小离散动作空间正是 $w$ 最大的一类，恰好是最需要免标注 reward 的地方。因此缺失的不再是"非自我共识的 verifier"这个概念，而是在小答案空间下压住 $w$ 的具体机制（如要求给出可核验的中间产物而非仅比对最终答案），以及一次把 peer 换成冻结强模型的对照，用来分离"共识生效"与"强模型单向蒸馏"。一条不依赖第二个模型的替代是让监督来自同一模型在不同输入下的分歧：[[Papers/2608-S2VOPD|S2VOPD]] 中教师冻结仍保住约 93% 的增益、去掉增强则增益归零，信号来自视图不对称而非判定者更强。但这种不对称需要与目标任务同构的增强（降采样对应小目标感知），换到文档、图表或 GUI 时该构造什么样的不对称，尚无数据。

6. **Benchmark saturation 与 data contamination**：MMMU、MME 等基准上模型已接近人类水平，但是否存在 data contamination、benchmark memorization 争议。需要更动态、更不可预测的评测方法。[[2607-SynthDocBench]] 的全合成受控生成是一条替代路线（ground truth by construction），但其 OCR baseline 对照暴露了新陷阱：complex multi-hop 子集 OCR 0.798 >> vision 0.360——长文档 benchmark 可能测的是文本检索而非视觉推理，OCR/text-only baseline 应成为多模态 benchmark 的标配对照。

7. **3D grounding benchmark 的规模局限**：ScanRefer、Nr3D 数据规模有限（~50K），且场景类型偏室内家居。开放世界 3D grounding、跨场景泛化评测仍缺乏。

8. **MLLM-as-reward / as-judge 的可信度**：2.6 节三篇工作的 reward 或评测均依赖闭源强模型且缺独立人评交叉验证（[[2607-SpectraReward]] 零人类评估、[[2607-SearchGenBoundary]] 裁判与奖励同源）；[[2607-SynthDocBench]] 的 rendering-familiarity confound（D3.js 渲染分布可能偏向特定模型家族）提示合成评测同样有系统性偏差。Reward hacking、judge 亲和偏差的系统性度量方法缺失。§2.9 把该问题推到极端形态：[[Papers/2607-FaithEyes]] 的 tool reward 完全由与 policy **共享权重**的 subagent 给出，RL 全程只在训练结束后做过一次外部 judge 检查，而稳步上升的 tool reward 恰恰是被 hack 时同样会上升的量；该 subagent 的判定质量从未被独立测量（无人工标注一致率、无相对 235B judge 的混淆矩阵），其 SFT 判定标签还建立在"两次调用轨迹的第一次必然无用"这一未核验的结构性假设上。可行的最小检验是记录 RL 全程 subagent True-rate 与外部 judge 判定的偏离曲线，成本不高但尚无人做。另一侧的进展是 judge 可靠性开始有可比的量纲：[[2608-WorldExam]] 用 800 个实例、5,793 条 checklist item、3 名标注者多数票测得 GPT-5.5 judge 与人的 Spearman 0.8614 / PLCC 0.8583，且报告了分任务弱项——最低的 Social Interaction 只有 0.7019，恰是需要判时序的一类，而 judge 只看均匀采样的 10 帧、帧数未做敏感性分析。它同时暴露了一处容易被忽视的协议风险：判定规则把"无法核实"一律记为不满足，画面越糊越难确认某条成立，视觉质量因此可能从后门渗进语义分（该论文未做相关分析）。judge 协议的默认值本身就是一个未被度量的偏差来源，这一点可直接搬到 VLM-as-judge 的任何场景。该基准的主场是 [[Topics/WorldModel-Survey]]，此处只取其可迁移的 judge 可靠性读数。同期的 [[2608-HarnessEvalW]] 把 judge 从固定 rubric 换成分层 agentic harness（按 case 路由评测技能、拆成子问题交 sub-agent、父 agent 校验后聚合成 evidence tree），在同一批视频、同一 GPT-5.5 backend、同温度同抽帧下对上 WBench 的两个最接近协议：pairwise accuracy Physical 31.9%→71.7%、Intentional 60.2%→77.8%，模型级排序与人的 Spearman 达 0.93 / 0.87（n=9）。但同一组数里 draw rate 从 52.2% 降到 1.8%、从 36.1% 降到 11.1%，这两位数的提升有相当部分买的是"敢不敢分出胜负"——被替代的 Causal Fidelity 用一个 0–3 的整数分压缩整段 rollout，过半打平几乎是刻度粒度逼出来的。它也没有报告标注者人数与任何标注者间一致性统计量，因此 77.8% 究竟逼近人类上限还是差得远，从这篇里读不出来；其所称的"跨 VLM 稳健性"实际是同一 GPT-5.5 在温度 0 下跑三轮，路由与子问题分解的错误率、evidence tree 的忠实性也都没有单独测过。对 VLM-as-judge 可直接搬用的一条是：报告 pairwise accuracy 时必须同时给出 draw rate 与评分刻度粒度，否则分辨率的提升会被读成准确率的提升。该基准的主场同为 [[Topics/WorldModel-Survey]]。最直接的一条负结果来自 [[2609-FailBench]]：把"为判定任务专门训练一个 verifier"这条默认可行的退路拿到 14 个独立来源、2,197 条轨迹上测，5 个专训检测器全部低于各自的基座（−0.002~−0.088），而两侧只差微调、harness 与输入配方一致；其中 RoboFAC-7B 在平衡子集上抓到 30/30 的失败却只放行 2/30 的成功，按其发布测试集 960:244 的先验重加权得 0.811，而同一先验下"恒答失败"就值 0.797。这把该问题的最小要求写清楚了：judge 或 reward model 的可信度报告必须包含分布外的一次测量与一条类别先验基线，两者成本都接近零，目前却几乎没有工作默认提供。该文自身也有欠账——五个 delta 均无方差、置信区间或显著性，且全篇没有人类 balanced accuracy 与标注者一致率，0.77 这个上限由什么构成仍未知。三分类 judge 上，同一问题以 Tie 规则的形式出现：[[Papers/2609-WorldReward|WorldReward]] 规定 appearance 两条子判据分歧即判该块为 Tie、块票数相等即判视频级 Tie，却没有报告 benchmark 的标注者间一致率，77% 左右的三分类一致率离人类上限多远、Tie 规则是否贴合了人工标注习惯，都无从判断。它的标注消融另给出一条可直接搬用的经验：直接蒸馏闭源 judge 的判定（68.69）并不比该 judge 本身（68.90）更好，让一个多轮读图的 agent 复核并改写其中 42.1% 的标注才带来 +7.25；人工环节只用于确认 agent 的改动，被改样本中确认 87.0%。

### 5.3 系统与应用挑战

9. **VLM 作为 agent backbone 的决策可靠性**：当 VLM 用于 GUI agent、embodied agent 时，其 grounding 误差会直接影响动作执行。如何在多步任务中实现稳定的决策链，是走向实际部署的关键。[[2606-HiViG]] 给出一个反直觉证据：五种已有 critic（scalar PRM、zero-shot verbal critic、专训 critic）对强 policy 增益近零或为负——"拿通用 VLM 当 judge"在 CUA 上不成立，critic 必须专门训练且训练信号对准像素证据（visual marker + intent masking）。[[2607-MHLC]] 进一步说明 even when latent control works，judge-derived labels、fixed threshold、per-backbone head 与未计 hidden-state extraction 的成本会成为新依赖；[[2607-HyGAE]] 则把训练期稳定性问题推进到 token/turn 混合 credit，但 long-horizon 证据仍空白。

10. **安全与隐私防护的系统化方案**：LaSM 针对 pop-up attack 的 layer-wise scaling 是有效局部方案，但对 instruction injection、adversarial OCR text 等其他攻击类型的系统性防御尚未成熟。隐私维度上 [[2601-GUIGuardBench]] 揭示层级断裂：binary detection 尚可（Android 89.0% / PC 63.3%）但 strict full match 仅 8.8%/0.6%，需要上下文推断的 Inferences & Profiling 类 recall 仅 2.4%——"知道有隐私"远不等于能最小化披露，selective disclosure policy 的学习尚属空白。感知侧还有一条与注入类攻击正交的通路：[[2608-MissClick]] 不改指令、不改模型参数，只在截图上加 ℓ∞ 有界扰动就能把点击挤出目标控件（untargeted ASR 75.07%/72.93%），甚至定向落进指定的另一个元素（targeted 44.86%/62.67%），杠杆正是坐标逐位序列化后高位 digit 的巨大位权。防御位置因此完全不同——意图审计与确认门控拦得住指令注入，拦不住这一类，因为 agent 报告的动作语义与它实际发出的坐标之间根本没有一致性检查；对最终落点反查一次元素身份、核对它是否与指令描述匹配，是一项廉价、与攻击类型无关且当前普遍缺失的环节。该威胁自身的证据边界很窄：全白盒、无迁移与黑盒实验、零防御评测（连 JPEG 重编码与模型自身 resize 这类最便宜的检查都未做）、ε=16/255 在大面积纯色的 GUI 截图上对人眼可感知，且扰动经由什么通道写进 agent 看到的截图始终未被讨论。[[Papers/2610-WebMirage|WebMirage]] 补上了其中几项空白，攻击面则换成另一类接口：它面向输出候选元素编号的 web agent（明确排除坐标式 agent），攻击者只控制页面上一张第三方图片（ℓ∞ 16/255），成功与否按浏览器实际执行的动作判定。把优化目标缩到真正进入执行函数的那几个 token（平均 88.0→9.5 个）后，2,250 个任务、六个开源 backbone 上的平均 ASR-S 从 70.4% 升到 91.9%，此前最强的 Chameleon 在同一判据下只有 17.4%。迁移与防御两侧的读数说明的是不同的事。同谱系模型间迁移 81.2%–93.5%，跨架构只剩 4.5%–23.8%，白盒前提仍是硬约束。JPEG（q=75）与模糊只把 ASR-S 压到 75.2% / 82.5%，三种 agent 级防御（WebSentinel / Consistency Check / WebGuard）下仍有 86.5%–91.9%；真正压得住的手段都以可用性为代价——16/255 均匀噪声降到 45.7% 但干净准确率跌到 58.5%，标识符随机化降到 11.7% 而干净准确率只剩 15.9%。两篇合起来，感知侧攻击的杠杆都落在 VLM 输出被解析成动作的那一小段 token 上，而现有防御检查的是意图或页面内容，没有一处核对执行目标是否与指令描述一致。

11. **理解-生成统一模型的推理效率**：MoE + diffusion + LLM 的组合导致显存和推理速度挑战。如何在保持统一能力的前提下实现高效推理，需要架构层面的创新。[[2607-Gemma4]] 的 encoder-free 直投路线（raw patch/audio 直接进 LLM embedding 空间）是候选方向之一。同规模对照已显示它在 $10^{21}$ FLOPs 以内更费算力、交叉点只能外推（[[Papers/2609-EncoderFreeScaling|EncoderFreeScaling]]）；待回答的是外推出的交叉点在更大规模上是否真实出现，以及允许 encoder 随 decoder 一起放大、并在计入 ViT FLOPs 的口径下重拟之后，它是否仍然存在。

12. **下游微调的知识侵蚀**：[[2606-Act2Answer]] 显示 robotics 微调让 VLM 语义类知识掉 20-40 分且下游 SFT 继续恶化；VQA co-training 有保护作用但 Emotion/Attribute 类仍在 chance 水平——如何系统性防止微调侵蚀预训练能力（对 VLA、GUI agent 微调同样适用）未解决。2026H2 的两条读数把问题收窄了一点但没有解决它：[[2609-PhysBrain15]] 扩动作与未来帧词表后通用多模态 12 项里 7 降（MVBench −2.46、MME −62.6），[[2609-Gander]] 扩 full-duplex 实时交互后相对自身基座 WorldSense 回退 6.08、Daily-Omni 回退 1.67，而后者的 vision tower 全程冻结且 bit-for-bit 未变——侵蚀不必然发生在视觉编码器上，"冻住视觉塔"因此不构成防护。两篇都没有跑"同等算力只训通用数据"的对照，成因仍未定位，[[2606-Act2Answer]] 的 VQA co-training 至今是唯一有正向读数的手段。

13. **工具忠实性与等预算效率的干预检验仍局限于单基座与裁剪类工具**：§2.9 中 [[Papers/2607-Beacon]] 与 [[Papers/2607-FaithEyes]] 诊断问题时用的是干预式证据，验证自身修复时却退回 judge 打分的比例指标。[[Papers/2612-DemystifyingTWI|Demystifying TWI]] 对 crop-and-zoom 型 TWI 补上了推理期与训练期的直接裁剪替换干预（替换 focus 在推理期影响 ≤0.95%、训练期 −0.84%），但实验全部基于 Qwen2.5-VL-7B 且未覆盖代码绘图、几何辅助线等改变视觉表征的广义工具；在后者上借用 [[2606-VisualFLIP]] 的 same-question paired perturbation（扰动被判 helpful 的中间图看答案是否翻转）仍是缺失的决定性实验。等推理预算与耗时一侧，[[Papers/2611-TimeToGround|Time to Ground]] 已在 GUI grounding 上给出端到端 wall-clock 与 H-GATE 基线，证伪了无条件 local zooming 与 extended reasoning 的效率收益；但通用多模态 agent 仍普遍缺席等算力/等耗时对照（例如 [[Papers/2607-FaithEyes]] 仅在推理期插一个外部 32B 判词就能让 Thyme 从 82.7 涨到 85.8，多出的 subagent forward 未计入开销表）。

14. **Modality gap 的成因分解缺 recognition 对照**：[[2605-TokenSwap]] 把"同一内容改换承载模态就掉分"做成了 42 模型的普适读数，但整套协议从未要求被测模型先说出替换图里是什么。对 gap 只有 4%–8% 的头部模型这不影响结论，对 gap 35%–47% 的模型则彻底混淆了两种完全不同的失败——认不出图（感知）与认出了但用不进推理（读出）。补这个对照的成本极低：同一批替换图上加一道 identification probe，按识别正确的子集重算 gap 即可，且这道 probe 顺带能检验附录 B.4 里"gap 随替换图数量 14.0%→24.9% 单调上升"究竟是跨模态整合负担还是纯视觉负载。同样待补的是配对化的推理/非推理对照（现有 10.1% vs 25.5% 是跨模型分组，混入代差）与非 Gemini 过滤器下的 benchmark 重建。相邻的一条线索来自 [[2607-MentalWorldModeling]]：强制显式状态化能把它自己场景里的媒体惩罚（70.8 / 67.0 / 64.8）抹平到 87 一线，但这套 pipeline 在通道退化下比直接作答更脆（image→caption S6 −6.4 vs S1 −2.8）——"用结构化中间态绕开 modality gap"是否只是把脆弱性挪了个位置，需要在同一 benchmark 上跑才知道。这道缺失的识别对照已有一个现成的低成本样板：[[2608-MemoryLies]] 在 6,400 条判断上比较同一模型把 memory-safe 条目误标为 stale 的比例，一组格子真安全、另一组实为致命 hole——图像内容反转而误标率不动（GLM-5.1 的 5.0% vs 4.5%）指向"以记忆为准的规则"，分得开（Claude 的 92.5% vs 1.4%）才说明模型确实在看图。把这类"翻转图像里的关键属性、看模型的判定率跟不跟着变"的对照移植到 TokenSwap-Bench，比逐题人工标注识别正确性便宜得多。

15. **证据判定正确之后的那段损耗只有代偿手段、没有机制解释**：[[2608-MemoryLies]] 已经排掉了"继续提高检测精度"这条路——oracle 标签相对学得标签在任何 regime 都测不出差异，逐 seed 检测 F1 与成功率的相关系数只有 +0.005~+0.060（p>0.67）；[[2608-MNISTPro]] 则给出一个有效但不解释成因的代偿：把已采集证据重新拼成一张图，L1/L2 各回收 35 与 54 个百分点。两个可分辨的机制假设都还没被检验——删掉一条记忆并不能删掉它在更早步骤已经写进规划的先验，还是过滤留下的空洞本身被默认当成安全？前者要求在规划层重新触发，后者只需把删除改成显式的 `UNKNOWN` 标记；用已有 traces 跑一次"删除 vs 替换为 UNKNOWN"的对照就能把两者分开，成本接近零。与之配套的另一个未知量是时机：证据该在采集过程中逐步整合，还是采完之后一次性重排，目前只有事后重排一侧的读数。

16. **agentic 工具使用缺一条"何时值得让模型自己决定"的判据**：[[2606-SenseSearch]] 给出这个方向目前最直接的负对照——固定检索一次的 training-free RAG 对五个被测模型全部高于让模型自主决定检索时机的 agentic workflow，且经 cold-start SFT 与 BN-GSPO 训练后的 57.43 仍低于其中四个 training-free 结果，而评测期工具调用数是未训练基座的 1.6–49 倍。缺的不是更强的 RL，是一个能事前判断"这题交给模型自己决定是否划算"的量。§2.9 的 Mode Adaptiveness 口径是现成候选，但它建立在"工具确定性、无副作用、可回滚"的前提上，真实检索不满足：其难易标签由纯文本多次采样投票判定，而检索题的难易恰恰取决于模型不知道的外部内容。因此需要的是一套为带噪工具重新定义的自适应性口径，以及把"自主决定 vs 固定调用"列为必报对照的评测约定，两件目前都不存在。

### 5.4 研究方向建议

- **Resolution-First 原则**：在追求复杂推理能力之前，优先确保高分辨率视觉编码的基础能力。
- **Unified-First 原则**：在设计 VLM 时，优先考虑理解+生成的统一架构，而非分离模块拼接。
- **Alignment-First 原则**：在追求性能提升之前，优先完成 human preference alignment，确保安全性和可控性。
- **Efficiency-First 原则**：在部署场景中，优先考虑 inference-time efficiency optimization（KV cache、layer scaling），而非重新训练。
- **Readout-First 原则**：诊断 VLM 能力失败时，先区分"表征缺失"与"读出失败"（linear probe vs 行为对照），再决定补数据还是修读出通路（[[2607-VisualAccessBoundary]]、[[2606-Act2Answer]]）。黑箱条件下的最低成本代用手段是同题换模态配对（[[2605-TokenSwap]]），但必须同时跑一道"能否认出这张图"的识别对照，否则感知失败与读出失败会被合并计入同一个数字。诊断到"读出失败"也还不是终点：在 agent 场景里要再分一次"读出对了但决策没跟着变"，判据是把同一条轨迹已获得的证据换一种形式重新呈现，看结果是否恢复（[[2608-MNISTPro]]、[[2608-MemoryLies]]）。闭环任务里还要再分一次"做到了"与"报得出做到了"——被计分的通常是后者，而两者的差可以大到 90% 对 35%（[[2609-DroneCATS]]）；换几种成功判据重算一遍再下能力结论，成本远低于重跑实验。表征层面也要再分一次"读得出"与"算得动"：[[Papers/2610-SSpace|S-Space]] 中空间坐标线性可读且被行为使用，视角变换题却只在外部替模型完成旋转后才从 60.96 升到 91–95。

---

## 参考文献

### 6.1 核心方法论文

**高分辨率视觉编码**：
- [[2312-CogAgent|CogAgent]] - CogAgent: 18B VLM, 1120x1120 dual-resolution encoder
- [[2400-MobileflowMultimodalLlmMobile]] - MobileFlow: 21B multimodal LLM for mobile GUI
- [[2400-SeeclickHarnessingGuiGrounding]] - SeeClick: GUI grounding pre-training

**Zero-shot Grounding**：
- [[2400-VlmGrounderVlmAgent]] - VLM-Grounder: Zero-shot 3D visual grounding
- [[2400-TowardsVisualGroundingSurvey]] - Visual Grounding Survey

**理解-生成统一**：
- [[2604-LLaDA2Uni]] - LLaDA2.0-Uni: Unified multimodal understanding + generation
- [[2600-UnifyAgentUnifiedMultimodal]] - Unify-Agent: World-grounded image synthesis
- [[2500-VisionLanguageVisionAuto]] - VLV Auto-Encoder: Knowledge distillation from diffusion
- [[2606-Orca]] - Orca: Next-State-Prediction world foundation model, frozen latent + 多 decoder readout
- [[2609-PhysBrain15]] - PhysBrain 1.5: 语言 + 动作 + 未来视觉状态共享单一词表与 LM head，无 modality-specific head

**多模态 RL 后训练**：
- [[2607-BRAID]] - BRAID: 两层 MDP 让 RL 贯穿文本 GRPO 与图像 DiffusionNFT
- [[2607-SpectraReward]] - SpectraReward: Frozen MLLM prompt likelihood 作 T2I reward
- [[2607-SearchGenBoundary]] - SearchGen: Knowledge boundary 发现与 teach-then-search co-training
- [[2606-VisPlay]] - VisPlay: 双角色 self-play 免标注 RL，majority-voting 伪标签 + 不确定性课程
- [[2607-HyGAE]] - HyGAE: Turn-wise + token-wise GAE 与 unified critic
- [[2608-CoRLCohort]] - Co-RL: peer 多数票替代自我多数票的 label-free RL，附 self-rewarding 退化定理与错误共识吸引盆
- [[2606-PanoEnv]] - PanoEnv: 仿真器 depth/segmentation/3D box 程序化生成全景空间 QA，几何 ground truth 直接充当 rule-based reward
- [[2608-CodeAsWorld]] - Code-as-World: 可执行场景配置的 propose–instantiate–execute–render–verify 闭环自动产出带答案的物理题
- [[Papers/2610-Trinity|Trinity]] - Trinity: Questioner–Solver 自博弈加 EMA verifier（无梯度）裁定题目与答案；缺 verifier 消融
- [[Papers/2609-WorldReward|WorldReward]] - WorldReward: camera-conditioned world model 的 chunk 化 pairwise VLM reward；增益来自 agent 复核标注而非蒸馏，生成器池与训练池约 7/8 重叠
- [[Papers/2608-S2VOPD|S2VOPD]] - S2VOPD: 降采样学生 + 原图 EMA 教师的自监督 on-policy 蒸馏，冻结教师保住约 93% 增益

**Human Preference Alignment**：
- [[2500-AligningMultimodalLlmHuman]] - Aligning Multimodal LLM with Human Preference: A Survey
- [[2506-MLATrust]] - MLA-Trust: 同一 backbone 在单步问答壳与多步 GUI 执行壳下的拒绝率对照

**效率优化与基座**：
- [[2500-GuiKvEfficientGui]] - GUI-KV: KV cache with spatio-temporal awareness
- [[2606-StarKV]] - STaR-KV: subspace 级空间 MI + 时间稳定性折扣 + 熵温度的三轴 KV 校准
- [[2603-STLiteKV]] - ST-Lite: GUI attention 全层均匀高稀疏诊断 + CSS/TSG 双分支压缩
- [[2500-LasmLayerWiseScaling]] - LaSM: Layer-wise scaling for pop-up attack defense
- [[2607-Gemma4]] - Gemma 4: 开源原生多模态基座，encoder-free 12B + 端侧效率 recipe
- [[2607-MageVL]] - Mage-VL: Codec-native pre-encoder sparsification + event-gated streaming generation
- [[Papers/2607-KimiK3]] - Kimi K3: 3T-class native multimodal MoE，MoonViT-V2 从零 NTP 训练（无 SigLIP 初始化）+ 全程 NoPE 1M context + MXFP4 QAT
- [[Papers/2609-EncoderFreeScaling|EncoderFreeScaling]] - Encoder-free vs encoder-based 的同规模 MoE scaling 对照：实测算力内 encoder-free 更费，交叉点为外推值
- [[Papers/2610-Bifocal|Bifocal]] - Bifocal: 混合粒度 training-free token 剪枝，揭示通用分数掩盖的 grounding 崩塌

**Agentic visual reasoning 的工具使用**：
- [[Papers/2607-Beacon]] - Beacon: Mode Adaptiveness / Tool Effect 诊断口径 + NAAR 在线自适应奖励 + HCE 全错组回收
- [[Papers/2607-FaithEyes]] - FaithEyes: 自判 subagent 的 process-image 有用性判词双用（observation 反馈 + tool reward 缩放）
- [[2606-SenseSearch]] - SenseSearch: 三工具多轮检索 policy（cold-start SFT + BN-GSPO）；其 Table 1 内含 training-free RAG 全面高于 agentic workflow 的负对照
- [[Papers/2612-DemystifyingTWI|Demystifying TWI]] - Demystifying Thinking With Images: 推理期与训练期全链路 TWI 消融与受控分辨率实验，将 crop-and-zoom 去魅为分辨率缺口填补并给出按需降采样与可选 grounding RL 修法

**机制分析**：
- [[2607-VisualAccessBoundary]] - Visual Access Sweep: CoT 视觉访问边界的因果干预
- [[2606-Act2Answer]] - Act2Answer: VLA 知识保留的行为级评测协议
- [[2605-TokenSwap]] - TokenSwap: 概念级图文替换度量 modality gap，42 模型全部为正 + 交错训练修复
- [[2608-GroundingIsntKnowing]] - Grounding Isn't Knowing: token 消融 + attention knockout + causal mediation，关系判断依赖粗粒度 object-centered layout 而非精确定位
- [[2608-MNISTPro]] - MNIST-PRO: glimpse POMDP 下的主动感知诊断，同轨迹 offline canvas 反事实分离证据采集与证据解释
- [[2608-MemoryLies]] - SpatialSTALE: 同一 ground truth 只换观测形式的 staleness 检测配对实验，附知觉对照与 oracle-label 消融
- [[2608-VisLens]] - VisLens: 冻结基座上约 0.05% 参数的 residual translator 读出头，一次前向解出空间语义热图并据此裁剪
- [[2608-QwenDrive]] - QwenDrive: 冻结 / 解冻基座的同模型内部对照，划出读出通路补不动度量级 3D 几何的一侧
- [[2601-VisualProjectionSpace]] - Visual Projection Space: projector 输出几何量的观察性 probe；关键数字自相矛盾，仅作证据阶梯最下层的反面样本
- [[Papers/2610-SSpace|S-Space]] - S-Space: 3 维线性空间子空间的读出与因果干预，把空间推理失败拆成感知与变换两段

### 6.2 应用与评测论文

**VLM for Object Detection**：
- [[2500-ObjectDetectionMultimodalLarge]] - Object Detection with Multimodal Large Vision-Language Models
- [[2511-OVODAgent]] - OVOD-Agent: LLM-free 迭代 prompt 细化，Bandit 轨迹蒸馏成 20MB Reward-Policy MLP

**VLM Evaluation**：
- [[2500-EvaluatingOpenSourceVision]] - Evaluating Open-Source VLMs for Multimodal Sarcasm Detection
- [[2607-SynthDocBench]] - SynthDocBench: 长文档视觉理解的受控诊断 benchmark
- [[2601-GUIGuardBench]] - GUIGuard-Bench: Trajectory-conditioned GUI privacy 评测
- [[2607-MentalWorldModeling]] - Menti-Bench / Mentis: 心理状态世界建模的六级必要性阶梯与跨媒体通道干预
- [[2608-WorldExam]] - WorldExam: world model 四层诊断基准，附 VLM-judge 与人一致性的规模化测量（primary home 为 [[Topics/WorldModel-Survey]]）
- [[2608-HarnessEvalW]] - HarnessEval-W: 分层 agentic judge harness，同 backend 对照下 pairwise accuracy 与 draw rate 同时大幅移动（primary home 为 [[Topics/WorldModel-Survey]]）
- [[2609-FailBench]] - FailBench: 14 来源 2,197 条轨迹的失败检测评测，5 个专训检测器全部低于各自基座 + 类别先验对照

**VLM for GUI Agent**：
- [[2506-ShowuiOneVisionLanguage]] - ShowUI: Vision-Language-Action model for GUI
- [[2509-ScaleCUA]] - ScaleCUA: 跨 6 平台开源 CUA 语料与三模式基座
- [[2602-ToolTok]] - ToolTok: 离散 tool token 替代绝对坐标回归
- [[2511-GuiAima]] - GUI-AIMA: anchor token + KL 对齐内生注意力的 coordinate-free grounding
- [[2606-HiViG]] - HiViG: History-aware visually grounded critic
- [[2603-SecAgent]] - SecAgent: Semantic context 历史压缩 + 中文 CMGUI 数据集
- [[2607-MHLC]] - MHLC: Hidden-state trajectory 驱动 handoff / tool / clarification / abstention
- [[2608-GUILens]] - GUI-Lens: Training-free 序贯裁剪 + 自校验的推理期 grounding 脚手架
- [[2608-MissClick]] - MissClick: 位权加权的 digit 级对抗攻击，暴露坐标序列化接口的非均匀误差面
- [[Papers/2610-WebMirage|WebMirage]] - WebMirage: 按浏览器实际执行判定成功的 web agent 图像攻击，跨架构迁移弱、常见防御近乎无效
- [[2606-TowardsGUIAgents]] - Towards GUI Agents: discrete diffusion VLM 的 anchor→extent 混合 masking，同基座同语料下四数据集一致涨点但等延迟预算下不保（primary home 为 [[Topics/CUA-Survey]]）
- [[Papers/2611-TimeToGround|Time to Ground]] - Time to Ground: ScreenSpot-Efficiency (9,160 任务) 与人类参考效率指标 H-GATE，证伪无条件 extended reasoning 与 local zooming 在实时 GUI grounding 上的效率收益

**VLM 直接承担控制与实时交互（域外对照）**：
- [[2609-ShowHarness]] - Show-Harness: 语义动作单元 + embodiment 解释器；动作空间 2×2 消融把 grounding 归给写明的确定性映射而非语义命名
- [[2609-DroneCATS]] - DroneCATS: MLLM 直接闭环控制无人机的评测，自带三次重飞方差审计与三种成功判据的重算审计
- [[Papers/2609-ReactHuman|ReactHuman]] - ReactHuman: 冻结仿真后由 MLLM 输出行走指令与手部 keyframe 的突发物理事件评测；外观先验压过运动证据，Safety 指标不惩罚过度躲避
- [[2609-Gander]] - Gander: full-duplex omni 交互前端 + training-free 后端；vision tower 冻结条件下的通用多模态回退读数

---

## 调研日志

### 2026-04-28 初版
- **调研日期**: 2026-04-28
- **论文统计**: vault 已有 15 篇 VLM 相关论文，本次重点分析 12 篇核心论文
- **未能获取**: 外部 WebSearch/WebFetch 工具受限，未能获取 arxiv 新论文
- **核心发现**: 高分辨率视觉编码解决文本密集场景瓶颈；理解-生成统一成为趋势；效率优化可在不重新训练前提下实现显著改进
- **status**: success
## 🆕 Venue 回填增补（2026-06-26，CVF 近 3 年）

> 补收 CVF VLM/Multimodal（29）+ Spatial/3D（22）方向论文,完整清单+综合见 [[Reports/2026-06-26-VenueBackfill]]。

- **空间智能（本批最大主题）**：⭐5 [[2606-ScalingSpatialIntelligence]]（data-centric 8M scaling）、[[2606-SpatialScore]]（49 个 MLLM 评测）、[[2606-SpaceTools]]（多轮调 pointing/depth/3D 工具）、[[2606-FromIndoorTo]]（OpenBench 户外空间推理）。三条解法并行:几何 encoder 注入（[[2606-SpatialStack]]/[[2606-S2MLLM]]/[[2606-G2VLM]]/[[2606-HiSpatial]]）、data scaling、test-time 几何先验（[[2606-Abstract3DPerception]]/[[2606-GeometricallyConstrainedAg]]）。**open question：架构注入 vs data-scaling 缺同 benchmark head-to-head。**
- **长视频理解走 agentic**：[[2606-LensWalk]]/[[2606-VideoARM]]/[[2606-SVAgent]]/[[2606-SymphonyACognitively]]/[[2606-HierarchicalLongVideo]] 普遍用 plan-observe-verify 多轮 + 检索,而非更大 video model。
- **文档/推理 agent**：[[2606-VisualDocumentUnderstandin]]（MACT）、[[2606-CodeDance]]（code as tool）、[[2606-MonoVLM]]（coarse-to-fine GRPO 解 3D grounding reward 稀疏）。

### 2026-07-21 增量更新（survey-refresh）
- 并入 13 篇：[[2607-BRAID]]、[[2607-Gemma4]]、[[2509-ScaleCUA]]、[[2607-VisualAccessBoundary]]、[[2607-SpectraReward]]、[[2607-SynthDocBench]]、[[2607-SearchGenBoundary]]、[[2606-Act2Answer]]、[[2606-HiViG]]、[[2602-ToolTok]]、[[2601-GUIGuardBench]]、[[2603-SecAgent]]、[[2606-Orca]]
- 跳过 1 篇：[[2607-GRPONullWebAgent]]（纯 RL 训练方法学的受控阴性结果，无 VLM 架构/多模态能力层贡献，归 AgenticRL/WebAgent survey）
- 结构变化：新增 2.6（统一模型 RL 后训练）、2.7（VLM as CUA 基座）、2.8（机制分析：decodable ≠ used）三个小节；Key Takeaways +3（7-9）；Open Problems 新增 knowledge boundary、MLLM-as-reward 可信度、知识侵蚀三项；benchmark 表 +5 行；修订 Takeaway 3（BAGEL 系 hybrid AR-diffusion 挑战 discrete diffusion + MoE 的"主流"论断）
- **status**: success

### 2026-07-22 增量更新（survey-refresh）
- 并入 2 篇（均 GUI 域跨域 VLM 能力证据，primary home 为 CUA-Survey）：[[2607-GUIStateBelief]]（§2.8，跨模态证据冲突=readout gap 的 modality-trust 变体）、[[2607-EvoGUI]]（§2.8 + benchmark 表，VLM 状态转移/时序理解缺口）
- 跳过：无
- 结构变化：仅增量并入——§2.8 代表论文 +2、关键发现 +2 bullet；benchmark 表 +2 行；未改 Key Takeaways / Open Problems（两篇强化既有 readout 主题，未推翻结论）
- domain_map: skipped（无格局级变化，仅强化 §2.8 "decodable ≠ used" 主题）
- **status**: success

### 2026-07-24 增量更新（survey-refresh）
- 并入 5 篇：[[2606-StarKV]]（§2.5，三轴 KV 校准反驳共享 saliency/固定截断假设）、[[2603-STLiteKV]]（§2.5，全层均匀高稀疏诊断 + less-is-more；verification partial，仅采用 source-verified 结论并标注其 +7.3% 宣称被证伪）、[[2606-VisPlay]]（§2.6，理解侧免标注 self-play RL 及伪标签自噬证据）、[[2511-GuiAima]]（§2.7 + benchmark 表，内生注意力对齐的 coordinate-free grounding，SS-Pro 3B SOTA）、[[2511-OVODAgent]]（§2.2，LLM-free 迭代 prompt 细化蒸馏）
- 跳过 1 篇：[[2606-Resource2Skill]]（skill library 系统层贡献，agent 走 programmatic 接口不做视觉观察，无 VLM 架构/多模态能力层增量；主场 CUA-Survey 已并入）
- 结构变化：§2.6 更名"多模态 RL 后训练与 Reward 设计"（原限定统一模型，VisPlay 把免标注 reward 主题延伸到理解侧）；§2.5 新增"GUI KV 压缩支线"跨论文 pattern 段（两篇独立工作收敛于"通用压缩先验在 GUI 失效 + 中等预算压缩可反超 full cache"）；Takeaways 5/7、Open Problems 1/5 增量修订；ScreenSpot-Pro SOTA 更新为 GUI-AIMA-3B 61.5
- domain_map: 更新 DomainMaps/VLM.md 近期格局变化（GUI KV 压缩 less-is-more 证据收敛；"文本生成坐标"范式受两条独立路线挑战）
- **status**: success

### 2026-07-29 增量更新（survey-refresh）
- 并入 3 篇：[[2607-MageVL]]（§2.5，codec-native pre-encoder sparsification + event-gated streaming）、[[2607-HyGAE]]（§2.6，token/turn hybrid credit assignment）、[[2607-MHLC]]（§2.7，hidden-state latent control interface）
- 跳过 1 篇：[[2409-ElementOrdering]]（GUI observation 表示编排工作，已完整并入 canonical [[Topics/CUA-Survey]] §4.5/§6.7.2；对 VLM 架构或多模态能力无独立增量）
- 结构变化：未新增平行 taxonomy；扩展 §2.5/2.6/2.7，并新增 Takeaway 10（内部信号→可靠控制接口）与 Open Problem 9 的 calibration/long-horizon 边界
- domain_map: [[DomainMaps/VLM]] 新增 2 条格局变化（pre-encoder sparsification；latent control + hybrid credit）
- **status**: success

### 2026-08-02 增量更新（survey-refresh）
- 并入 3 篇：[[Papers/2607-KimiK3]]（§2.5，3T-class native multimodal 基座 + MoonViT-V2 从零 NTP 训练）、[[Papers/2607-Beacon]]（新增 §2.9，MA/TE 诊断口径 + NAAR/HCE）、[[Papers/2607-FaithEyes]]（新增 §2.9，process-image 有用性判词双用）
- 跳过：无
- 结构变化：新增 §2.9「Agentic visual reasoning 的工具忠实性与自适应性」（两篇独立工作形成新 pattern：aggregate accuracy 掩盖调用模式退化与工具净效应近零，且该主题是 §2.8 "decodable ≠ used" 在工具层的同构变体）；§2.5 新增"视觉塔初始化"跨论文 pattern 段（encoder-free 与 contrastive-init-free 两条路线同时质疑 CLIP/SigLIP-init 默认前提，但均缺同规模对照）；Key Takeaways +2（11、12）；Open Problem 8 追加自判自奖闭环的漂移监测缺口、新增 Open Problem 13（answer-level 干预检验与等预算对照）
- domain_map: 更新 [[DomainMaps/VLM]] 近期格局变化（开放基座推进到 3T-class native multimodal；工具使用的忠实性/自适应性成为独立评价轴）
- **status**: success

### 2026-08-04 增量更新（survey-refresh）
- 并入 2 篇（均入 §2.8）：[[2605-TokenSwap]]（同题换承载模态的 42 模型规模化 gap 测量 + 配对交错训练；`verification_status: partial`，仅采用 source-verified 行，其 §4.4 与 Table 2 自相矛盾的 Qwen3-VL-8B-Thinking gap 数值标 contradicted、未采用）、[[2607-MentalWorldModeling]]（媒体惩罚随显式状态化关闭、通道干预下结构越重越脆；primary home 为 [[Topics/WorldModel-Survey]]，本 survey 只取其可测的多模态读数）
- 跳过：无
- 结构变化：未新增小节。§2.8 代表论文 +2、关键发现 +2 bullet，并新增一张「必须打折的地方」表（6 行）与证据强度分级（因果干预 > 同题单变量配对 > 端到端阶梯对照）；benchmark 表 +2 行、演进趋势 +1 条；Takeaway 8 增量修订（补黑箱侧读数并明确它不构成读出通路假说的确证）；新增 Open Problem 14（modality gap 成因分解缺 recognition 对照）；§5.4 Readout-First 原则补黑箱代用手段与其必要对照
- 未推翻既有结论：§2.8 原有四篇的表述全部保留；本轮改的是该节的证据分层与适用边界，不是结论方向
- 验证边界：TokenSwap 的 gap 数字未与"模型能否认出替换图"分离，弱模型上感知失败与读出失败无法拆开——正文与 Open Problem 14 均已写明，未把它表述为读出通路的独立验证；Mentis 全文只报 final-action F1，其过程级指标（mental fidelity / perspective-leakage / process-outcome divergence）在原文有定义无数值，未据其写任何过程层结论
- domain_map: 更新 [[DomainMaps/VLM]] 近期格局变化（跨模态一致性成为与单模态分数正交的独立评测轴）
- **status**: success

### 2026-08-05 增量更新（survey-refresh）
- 并入 3 篇：[[2608-GUILens]]（§2.7 + §2.1/§2.9 交叉引用 + benchmark 表，training-free 序贯裁剪脚手架，三 backbone 消融给出"脚手架补能力缺口 vs 补信息瓶颈"的分辨判据）、[[2608-MissClick]]（§2.7 + Open Problem 10，位权加权的 digit 级对抗攻击，坐标序列化接口的非均匀误差面）、[[2608-WorldExam]]（Open Problem 8，VLM-judge 与人一致性的规模化测量与 judge 协议默认值偏差；primary home 为 [[Topics/WorldModel-Survey]]，此处只取可迁移的 judge 可靠性读数）
- 跳过：无
- 结构变化：未新增小节。§2.7 代表论文 +2、关键设计 +2 bullet、跨论文 pattern 表 +2 行（digit 序列化的非均匀误差面；脚手架边际价值的分辨判据）；benchmark 表 ScreenSpot / ScreenSpot-Pro 的 SOTA 列改为"脚手架档 / 专用模型档"两档并注明不可直接比较；Takeaway 1 增量修订（分辨率瓶颈的推理期解法与其等预算缺口）；Open Problem 8/10 各扩一段
- 未推翻既有结论：§2.7 原有六篇表述全部保留；Takeaway 1 的原论断（高分辨率编码是关键突破）未被削弱，新增的是同一瓶颈的第二条解法
- 验证边界：GUI-Lens 的全部增益对照单次调用 baseline 而非等推理预算，跨行 backbone 亦不统一，正文与 §2.9 打折表均已写明，未把 87.9 与专用模型的 61.5 并列为同一榜；MissClick 为全白盒、无迁移无防御评测，其 untargeted 口径把解析失败计为成功，未据 75% 支持任何机制结论；WorldExam 的"视觉质量从后门渗进语义分"为该论文未做分析的推测，已按推测表述
- **status**: success

### 2026-09-07 增量更新（survey-refresh）
- 并入 6 篇：[[2608-GroundingIsntKnowing]]（§2.8 关键发现 + 打折表 2 行 + Takeaway 8，token 消融显示关系判断依赖粗粒度 object-centered layout 而非精确定位）、[[2608-MNISTPro]]（§2.8 + benchmark 表 + Takeaway 13 + Open Problem 15 + Readout-First 原则，同轨迹 offline canvas 反事实）、[[2608-MemoryLies]]（§2.8 + benchmark 表 + Takeaway 13 + Open Problem 14/15，同 ground truth 换观测形式的检测配对 + 知觉对照 + oracle-label 消融）、[[2608-CoRLCohort]]（§2.6 关键设计与共同弱点 + Takeaway 7 + Open Problem 5，peer 多数票替代自我多数票）、[[2606-TowardsGUIAgents]]（§2.7 关键设计 + 跨论文 pattern 表 1 行 + §2.3 局限，discrete diffusion 的 anchor→extent 混合 masking 与其等延迟预算下的回落；primary home 为 [[Topics/CUA-Survey]]）、[[2608-HarnessEvalW]]（Open Problem 8，分层 agentic judge 的 accuracy 与 draw rate 同时移动；primary home 为 [[Topics/WorldModel-Survey]]）
- 跳过 2 篇：[[2608-SpatialMemoryAgent]]（增量在 memory 检索与价值估计算法层，primary home 为 [[Topics/SelfEvolvingAgents-Survey]]；主表为 best-of-10-pass 且无匹配的 baseline 选择规则，无法支撑 VLM 层结论）、[[2608-LightNav0]]（增量在导航策略的动作接口与训练配方，属 embodied 主场；唯一的 VLM 能力读数来自与训练集共享标注流水线的自建 benchmark）
- 结构变化：未新增小节。§2.8 关键发现 +3 bullet、打折表 +2 行，核心结论增写"链条两端各被推动一次"；§2.6 关键设计 +1 bullet；§2.7 关键设计 +1 bullet、跨论文 pattern 表 +1 行；benchmark 表 +2 行、演进趋势 +1 条；Takeaway 7/8 修订、新增 Takeaway 13；Open Problem 5/8/14 扩写、新增 Open Problem 15
- 未推翻既有结论：§2.8 原有六篇的表述全部保留，"decodable ≠ used"未被削弱而是被接长一段（判定正确 → 决策改变）；Takeaway 7 的"免标注 reward 尚无同时摆脱闭源裁判与共识偏差的方案"仍成立，改动在于偏差来源从模型自身移到 cohort；§2.3 与 §2.5 的原有架构判断未动
- 验证边界：[[2608-GroundingIsntKnowing]] 笔记为 `verification_status: partial`，只取 source-verified 行，未使用其 ±2 类容差表述；其三模型中两个分别贴随机水平与天花板，正文已按"有效样本接近 n=1"写明，形状匹配对照缺失亦已作为替代解释保留。[[2606-TowardsGUIAgents]] 正文自称"把与 AR 的差距从 25 收窄到 15 以内"无法由其主表复现，全篇未引用该表述及另两处被判 contradicted 的数值。[[2608-MemoryLies]] 的机制分析仅在 GPT-4o 上完成、vision 侧导航为 10 seeds × 3 episodes 的 preview，[[2608-MNISTPro]] 每任务 100 episode 无 error bar，两者的"完全可观测 + 证据可无损对齐"前提已随结论一并写出。[[2608-CoRLCohort]] 的错误共识吸引盆为定理而非实测，正文按"被证明存在但未被演示"表述
- domain_map: 拟更新 [[DomainMaps/VLM]]，候选条目已写入 staging 待合并
- **status**: success

### 2026-09-18 增量更新（survey-refresh）
- 并入 12 篇：[[2608-VisLens]]（§2.1 + §2.8，0.05% 参数的读出头把"在但读不出"从诊断推到可修）、[[2609-PhysBrain15]]（§2.3 + Takeaway 3 + Open Problem 12，统一/扩展带来的通用多模态回退代价）、[[2506-MLATrust]]（§2.4）、[[2609-Gander]]（§2.5 局限 + §2.3，视觉塔逐比特冻结仍出现 WorldSense −6.08）、[[2606-PanoEnv]] 与 [[2608-CodeAsWorld]]（§2.6，reward 从裁判模型移向可程序化求值的环境）、[[2609-FailBench]]（§2.6 + benchmark 表 + Takeaway 7 + Open Problem 8，5 个专训失败检测器全部低于各自 base）、[[2609-ShowHarness]]（§2.7 + 跨论文 pattern 表 + Takeaway 14，动作接口 2×2 消融分离"语义命名"与"写明映射"）、[[2608-QwenDrive]] 与 [[2601-VisualProjectionSpace]]（§2.8）、[[2609-DroneCATS]]（§2.8 + 打折表 + benchmark 表 + Open Problem 3 + §5.4，同像素退化、宣告缺口、判据与方差审计）、[[2606-SenseSearch]]（§2.9 + 打折表 4 行 + Takeaway 11 + Open Problem 16，被论文自己漏掉的 RAG 负对照）
- 跳过 1 篇：[[2608-WeMMEmbedding]]（证据面为判别式多模态检索 embedding，本 survey 无对应路线；其 MMEB-v2 综合分 80.6 vs 80.2 领先 0.4 且三项子分均非第一，backbone 代次（Qwen3.5 vs Qwen3-VL）与方法增量未分离，baseline 取自榜单未重跑，唯一可迁移到 GUI 的读数依赖尚未消化的 MMEB-v3）
- 结构变化：未新增小节。§2.2 局限 +1 段（与图像无关的同像素输出）；§2.3 新增 1 段"统一/扩展的代价"；§2.6 关键设计 +1 bullet、核心结论补第四级 reward 来源（专训 verifier）、共同弱点改写；§2.7 关键设计 +1 bullet、跨论文 pattern 表 +2 行；§2.8 +2 段、打折表 +1 行；§2.9 新增 1 段负对照、打折表 +1 行并扩写 3 行；benchmark 表 +3 行、演进趋势 +2 条；Key Takeaways 3/7/11 修订、新增 Takeaway 14；Open Problems 3/8/12 扩写、新增 Open Problem 16；§5.4 补"做到了 vs 报得出做到了"；参考文献补齐本轮 12 篇并新增"VLM 直接承担控制与实时交互（域外对照）"一组
- 修改的既有结论：Takeaway 7「免标注 reward 尚无同时摆脱闭源裁判与共识偏差的方案」的适用范围扩大——原表述只覆盖共识类来源，[[2609-FailBench]] 显示专门训练的判别式 verifier 同样不成立（14 个来源 2,197 条轨迹上 5 个检测器相对各自 base 为 −0.002 ~ −0.088）；Takeaway 3 的"统一架构"论断补上代价侧（[[2609-PhysBrain15]] 12 项通用多模态 7 降、[[2609-Gander]] 冻结视觉塔仍回退），方向未推翻；Takeaway 11 补 [[2606-SenseSearch]] 的 RAG 对照。其余原有结论全部保留
- 验证边界：[[2609-DroneCATS]] 未做区分"知道但不说"与"不知道"的探针，其宣告缺口在正文明确标注**不能当作读出通路的证据**；其 think 无效与 [[2609-ShowHarness]] 的 thinking-effort 均非受控对照，只按与 [[2607-VisualAccessBoundary]] 同向的观察表述。[[2609-ShowHarness]] 为 `verification_status: partial`，只取 source-verified 行；其主表 89.0 vs 39.0 因 VLA baseline 的动作格式混淆（由 2 cm 量化序列反解为连续轨迹）未被引用，仅采用 2×2 消融。[[2609-FailBench]] 无方差/置信区间/显著性检验，正文已写明其类别先验基线（always-failure 0.797 / 0.890）与报告分数的距离。[[2606-SenseSearch]] 的 RAG 负对照为本 survey 从其 Table 1 读出、原文未提及，已按"论文未讨论"表述
- papers_analyzed 对账：按正文（`## 调研日志`之前）中能解析到 `Papers/*.md` 的唯一 wikilink 机械重数 = 64；HEAD 版本同口径重数 = 52，与旧值一致，差额 12 即本轮并入的 12 篇，无历史漂移。[[2604-LLaDA2Uni]] 为历轮遗留的悬空链接（`Papers/` 无对应文件，出现在 §2.3、Takeaway 3、Open Problem 2、参考文献），不计入 64，本轮未改动它支撑的结论
- **status**: success

### 2026-11-12 survey-refresh 增量并入 6 篇
- 来源：survey-updates.json 积压 10 篇（Supervisor 清积压模式），逐篇读全笔记后并入 6 篇：[[Papers/2609-EncoderFreeScaling|EncoderFreeScaling]]（§2.5 视觉塔 pattern + Gemma 4 bullet + Takeaway 12 + Open Problem 11 + Overview 趋势，第一组 encoder-free vs encoder-based 同规模 MoE scaling 对照；extends 并部分回答 Gemma4/KimiK3 "缺同规模对照"）、[[Papers/2610-Bifocal|Bifocal]]（§2.5 关键设计 + 局限，training-free 剪枝的通用分与 grounding 分分离，池化粗上下文是缺口）、[[Papers/2610-Trinity|Trinity]]（§2.6 核心结论 / 关键设计 / 共同弱点，EMA verifier 接管自博弈判定；extends VisPlay）、[[Papers/2608-S2VOPD|S2VOPD]]（§2.6 + Open Problem 5，视图不对称的自监督 on-policy 蒸馏）、[[Papers/2610-SSpace|S-Space]]（§2.8 新增 1 段 + 打折表 1 行 + 含义段 + §5.4 Readout-First，表征可读可干预但变换缺失；refines VisLens/QwenDrive 的"语义 vs 几何"分界）、[[Papers/2610-WebMirage|WebMirage]]（Open Problem 10，执行对齐的 web agent 图像攻击，补 MissClick 缺的迁移与防御评测；primary home 为 [[Topics/CUA-Survey]]）
- 跳过 4 篇：[[Papers/2609-MotorMind|MotorMind]]（冻结 VLM + 多角色 + 确定性控制器的 embodied harness，无隔离 VLM 层机制的匹配对照，240 题诊断跨规模答案空间不同不可比，backbone 敏感性为单种子；主场在 EmbodiedAI / harness）、[[Papers/2610-CaPtain|CaPtain]]（code-as-policy 机器人 RL，贡献在 harness / SFT / 特权 critic 信用分配；唯一 VLM 相关读数"布局记忆导致换图不改坐标似然"只在方法叙述中、未入 ledger；主场在 EmbodiedAI / AgenticRL）、[[Papers/2611-CUAMaster|CUA-Master]]（CUA 数据-训练飞轮，增益主要来自 hybrid GUI+CLI 动作空间与 rollout 回滚，无 VLM 层的表征或架构证据；主场在 CUA-Survey）、[[Papers/2611-VLAGradientRouting|VLAGradientRouting]]（MoT VLA 中 action-token 监督与 flow 梯度回传的 2×2 因子实验，评测全是驾驶 / 操作指标，未测 VLM 通用能力保留，不能支撑 Open Problem 12 的知识侵蚀结论；主场在 EmbodiedAI）。跳过不否定其价值
- 结构变化：未新增小节。§2.5 代表论文 +2、关键设计 +1 bullet、视觉塔 pattern 扩写 1 段、局限 +1 句；§2.6 代表论文 +2、关键设计 +2 bullet、核心结论与共同弱点各 +1 句；§2.8 代表论文 +1、新增 1 段、打折表 +1 行、含义段 +1 句；Takeaway 12 改写标题与证据；Open Problem 5/10/11 扩写；§5.4 Readout-First 补"读得出 vs 算得动"；参考文献 +6；Overview 2026H2 趋势 +1 句。另修正正文三处既有内部痕迹（§2.5 Kimi K3 bullet、§2.8 打折表 TokenSwap 行、Open Problem 13）
- 修改的既有结论：Takeaway 12 由"证据强度不足"改为"encoder-free 在实测算力内仍有代价"——[[Papers/2609-EncoderFreeScaling|EncoderFreeScaling]] 的同规模对照显示 $10^{20}$–$10^{21}$ FLOPs 内 encoder-free 同 loss 需约 1.25 倍算力、交叉点为外推；Open Problem 11 的"缺同规模对照"相应改为"交叉点是否真实出现、encoder 随规模放大与完整 FLOP 口径下是否仍存在"。§2.8 的"读出通路补得动语义、补不动几何"未被推翻，加上限定：2.5D 相对位置可读，缺的是变换计算。其余原有结论全部保留
- 证据边界：[[Papers/2610-Bifocal|Bifocal]] 与 [[Papers/2608-S2VOPD|S2VOPD]] 笔记为 partial，只用 source-verified 行——Bifocal C18（超参细节，contradicted）未用；S2VOPD C11"恢复特权方法 96% 增益"为 abstract-only，未引用。S2VOPD 对称自蒸馏两套协议数值不一（2,048-token 协议 65.21 vs 主表 w/o Aug. 70.52），正文分别注明协议。Trinity 的 MMMU 增益"可能主要是格式修复"为笔记推测，正文按"可能"表述；无 verifier 消融已写明。S-Space 的 91–95 为 oracle 旋转上界，正文与打折表均已写明不可部署。EncoderFreeScaling 的交叉点与题型追赶顺序均为外推，机制探针（layer-12 attention mass 等）为观察性，未引用
- papers_analyzed 对账：count_links.py 机械重数 = 70；HEAD 版本同口径重数 = 64，与旧值一致，差额 6 即本次并入的 6 篇，无漂移；unresolved_Papers_links 为空
- **status**: success

### 2026-11-13 survey-refresh 增量并入 2 篇
- 来源：survey-updates.json 积压 2 篇（Supervisor 清积压模式），逐篇读全笔记后全部并入：[[Papers/2609-WorldReward|WorldReward]]（§2.6 代表论文 + 核心结论 1 句 + 关键设计 1 bullet + 共同弱点 1 句 + Open Problem 8 扩写 + 参考文献；camera-conditioned world model 的专训 pairwise VLM judge，与 [[2609-FailBench]] 构成"专训 verifier 在分布内 vs 分布外"的对照，标注消融显示增益来自 agent 复核而非蒸馏；extends WorldExam / HarnessEvalW 的 judge 可靠性讨论）、[[Papers/2609-ReactHuman|ReactHuman]]（§2.8 新增 1 段 + 代表论文、§2.4 局限 1 段、benchmark 表 +1 行、演进趋势 FailBench 条目 +1 句、参考文献"域外对照"组；MLLM 作 humanoid 决策核心的突发物理事件评测，外观先验压过运动证据的行为级读数，与 GUIStateBelief 同形；其 Safety 指标与 MLA-Trust 的 Refuse-to-Execute 同样只惩罚冒进）
- 相关性判断：两篇都不是 keyword 误报。ReactHuman 的被测对象是 7 个 MLLM 本身（无 VLA、无专训策略），失败分解落在视觉证据采信与几何计算上，与本 survey 已收的 DroneCATS / ShowHarness 同属"VLM 直接承担控制"的域外对照；WorldReward 的贡献主体是 VLM-as-judge 的训练与评测，直接落在 §2.6 与 Open Problem 8
- 跳过：无
- 结构变化：未新增小节，未改 Key Takeaways 与 Overview（两篇均为既有判断的增量：WorldReward 支持 Takeaway 7"判定质量须在训练分布外测"的现有表述，ReactHuman 补 §2.8 与 §2.4 的证据，均未推翻既有结论）。本 survey 无 Key Evidence Matrix 节，无需同步
- 证据边界：[[Papers/2609-WorldReward|WorldReward]] 笔记为 `verification_status: partial`，只用 source-verified 行；C23 为 contradicted → corrected，正文只用更正后表述"生成器池与训练池约 7/8 重叠"，未使用原稿"同一批 8 个模型"。"闭源 judge 是否使用同一 chunk 输入"为原文未说明的缺失，按"论文未说明"表述；人评 action 胜负 39.8% vs 34.8% 无 CI，未引用。[[Papers/2609-ReactHuman|ReactHuman]] 为 source-checked，数字均对应 source-verified 行；"恒躲避可拿 Safety 满分"由 C19 的规则定义推算，正文注明论文未报告该基线；全部几何量（0.48 m / 89% / 49%）按"计划相对仿真 GT，不是执行结果"表述；无探针、0.6 s 窗口未消融，正文明确不当作读出通路证据；"bigger is not safer"与"failures do not shrink with scale"证据弱（唯一同族对照 Qwen3-VL-235B 略优于 30B），未引用
- papers_analyzed 对账：count_links.py 机械重数 = 72；旧值 70 与上一轮机械值一致，差额 2 即本次并入的 2 篇，无漂移；unresolved_Papers_links 为空
- **status**: success

### 2026-12-25 survey-refresh
- 来源：待处理 4 篇 pending 论文，逐篇读全文笔记后并入 2 篇、跳过 2 篇。
- **merged**（2 篇）：
  - [[Papers/2612-DemystifyingTWI|Demystifying TWI]]（§2.9 代表论文 / 核心结论 / 关键设计、Takeaway 1 & 11、Open Problem 13、参考文献；推理期与 SFT/RL 训练期全链路 TWI 消融，将 crop-and-zoom 型 TWI 去魅为分辨率缺口填补策略，并给出按需降采样与 optional grounding RL 修法）
  - [[Papers/2611-TimeToGround|Time to Ground]]（§2.7 代表论文 / 关键设计 / 跨论文 pattern 表、§2.9 打折表、Datasets & Benchmarks 表、Takeaway 1、Open Problem 13、参考文献；ScreenSpot-Efficiency 9,160 任务 + 11 名专家耗时基准 + H-GATE 指标，证明 extended reasoning 与 local zooming 在 GUI grounding 上普遍拉低端到端效率）
- **skipped**（2 篇）：
  - [[Papers/2612-Lento|Lento 1.0]]：纯机器人通用操作（RUA）接口、闭环 Python cell 执行与运动期视觉监测中断系统，视觉编码器冻结、无 VLM 架构或多模态能力层增量（主场在 Embodied AI）。
  - [[Papers/2611-RART|RA-RT]]：纯机器人实时异步技能调度、读写版本锁与时间对齐 DAgger，视觉编码器冻结、无 VLM 架构或视觉理解层增量（主场在 Embodied AI）。
- **changes**：未新增小节；以 [[Papers/2612-DemystifyingTWI|Demystifying TWI]] 与 [[Papers/2611-TimeToGround|Time to Ground]] 双重界定 crop-and-zoom / extended reasoning 的适用边界（通用 VQA 反而落后 Direct VQA 1.38%、61%–74% 冗余调用；GUI 实时场景下 zoom-in 与 thinking 全面拉低 H-GATE），修订 Takeaway 1、Takeaway 11、Open Problem 13，新增 ScreenSpot-Efficiency benchmark 行。
- **验证边界**：两篇笔记均为 `content_scope: full-text`、`verification_status: source-checked`，正文全部关键数字均对应各自 Evidence Ledger 的 `source-verified` 行；[[Papers/2612-DemystifyingTWI|Demystifying TWI]] 注明单一 Qwen2.5-VL-7B 基座、聚焦 crop-and-zoom 及 11/13 benchmark 的 300 题抽样边界；[[Papers/2611-TimeToGround|Time to Ground]] 注明 8×H200 部署级对比（C10）、Windows/QHD/两类场景数据偏斜（C11）及开环单帧与 H-GATE 33.33 边界行为，未引用未入 ledger 的 visual-token 比例数字。
- **papers_analyzed 对账**：frontmatter 105 → 107（+2 篇并入）；机械复核正文（`## 调研日志` 之前）有效唯一 `Papers/` wikilink 77 → 79（+2 篇并入，不含跳过的 `2612-Lento` / `2611-RART`）。
- **domain_map**：更新 [[DomainMaps/VLM]] `## 近期格局变化`（crop-and-zoom / extended reasoning 在常规与实时场景的效率收益被双重证伪）。
- **status**: success
