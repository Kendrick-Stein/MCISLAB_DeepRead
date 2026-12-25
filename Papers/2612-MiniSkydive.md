---
title: "MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction"
authors:
  - Chang Nie
  - Xiaoyu Liu
  - Yuhao Ji
  - Shaoqi Dong
  - Yuxuan Du
  - Chaoyou Fu
institute:
  - Nanjing University
date_publish: "2026-12-21"
venue: "arXiv"
tags:
  - computer-use
  - gui-agent
  - hci
url: "https://arxiv.org/abs/2612.35593"
arxiv_id: "2612.35593"
doi:
cite_key: nie2026miniskydive
code: "https://github.com/MiG-NJU/MiniSkydive"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-25"
---

## Summary
MiniSkydive 是一个无需额外训练（training-free）的开源全双工（full-duplex）实时桌面 Computer-Use Agent，在单个现成多模态大模型内将流式音视频感知与动作执行解耦，并结合共享上下文下的“先执行后反思”（System 1 / System 2）与滚动上下文压缩+按需原始历史召回机制。作者同时提出了包含 13 个非阻塞交互任务的实时桌面评测基准 Skydive-Arena，在 OSWorld-Verified、Skydive-Arena 和 OmniInteract 上均取得开源方法领先结果。

## Problem & Motivation
现有桌面 Computer-Use Agents（CUAs）正走向实时人机桌面协作，但两类主流范式存在明显断层：
1. **传统开源 CUA（System-2 / turn-based）**：依赖回合制阻塞循环，需等待用户说完完整指令、截取静态屏幕并花费数秒生成 pre-action CoT 后才执行单步动作；即便是预编译策略树、经验复用或投机执行（speculative execution），仍默认静态前置指令，难以应对屏幕持续变化与用户中途打断（barge-in）。
2. **原生全双工多模态模型（如 MiniCPM-o 4.5）与前后端异步拆分架构**：前者面向口语对话，backbone 较小且缺乏高分辨率桌面 GUI grounding 能力；后者将重推理与工具执行下放到异步 backend，但分离的 dialogue/task 上下文会割裂交互历史并导致长程视觉 grounding 漂移。
3. **开源原型与评测空白**：OpenAI 的闭源 Skydive 展示了实时语音+屏幕桌面协作，而开源跟进工作（Freefall、Open-Skydive）缺乏统一反思与长程记忆；同时现有 benchmark 要么是冻结时钟的离线桌面套件（OSWorld-Verified），要么是无 GUI 操作的纯对话流（OmniInteract），缺少对实时非阻塞桌面协作的系统评测。

## Method
MiniSkydive 不做专门的全双工 post-training，也不拆分前后端模型，而是在单个现成 VLM $f_\theta$（默认 DeepSeek-V4.1-Flash）上通过三项协同设计实现亚秒级全双工交互与长程桌面执行：

1. **Decoupled Perception and Execution（感知与执行解耦）**
   - **后台连续音视频感知**：$\Phi_{\text{aud}}$ 结合本地 Silero-VAD（阈值 0.5）与流式 Qwen3-ASR-1.7B（单段约 45 ms on H800），在用户说话期间每 250 ms 输出增量 `partial_speech` 转写 $u_t$；$\Phi_{\text{vis}}$ 持续轮询屏幕像素变化（Skydive-Arena 85 ms，实时桌面活跃 120 ms / 空闲 600 ms，OmniInteract 1 fps），在像素变化超过 0.35%–2.0% 时采集最多 5 帧变化突发帧 $I_t$。通过 `speech barge-in` 或 `frames wake-up` 立即唤醒执行。
   - **流式行级执行与即时打断**：实时桌面 runtime 按行流式解码纯文本指令并逐行立即执行，统一动作空间覆盖桌面 GUI 原语（`open_app`/`click`/`type`/`scroll`）、不抢占用户鼠标的透明 GPU 屏幕叠加层（`ellipse`/`pen`/`label`/`caption`）及 HUD 气泡回复（可选外部流式 TTS）。当用户新语音在动作突发期间到达时，立即取消队列中待执行指令并重新 grounding。

2. **System 1–2 Coordination with Shared Context（共享上下文下的单模型快慢协同）**
   - 通过原生推理参数在同一模型权重与共享上下文 $H_t$ 上切换快慢模式：
     - **System 1（Fast mode，`thinking="disabled"`）**：关闭 CoT，直接流式输出 1–4 步紧凑动作或回复，将首动作延迟压至亚秒级。
     - **System 2（Slow mode，`effort="low"`）**：采用 **act-first, post-action CoT** 调度，在动作突发结束、界面停滞或需要核验时，基于执行后真实屏幕 $I_t^+$ 与更新上下文进行低开销反思，输出结构化 JSON（检测错点/无响应点击、制定下一步计划或调用 `recall_history` / `run_bash`）。执行的动作与验证后的计划写回 $H_t$，临时 thinking tokens 丢弃；动态场景下 System 2 在后台异步运行，不阻塞 System 1 实时交互。

3. **Rolling Context and Memory Management（滚动上下文压缩 + 外部原始记忆按需召回）**
   - **紧凑滚动上下文 $C_W$**：将活跃上下文限制在窗口预算 $W$（默认 16 turns）内：（a）固定 system prompt 与当前全局目标；（b）过滤无意义的 `[SILENT]` 静音轮询 tick（OmniInteract 上过滤 73.1% 被动监控 tick）；（c）超预算时按规则批量剥离旧轮次的原始图像载荷，仅保留带时间戳的文本/动作日志，零额外 LLM 摘要延迟。
   - **外部 Computer Memory $\mathcal{M}_t$ 与按需召回**：磁盘持久化全部原始语音、动作、输出与带时间戳截图；System 2 可显式发出 `recall_history` 区间查询 $[t_a, t_b]$，或在快速画面运动静止后自动采样关键帧注入活跃上下文。

4. **Skydive-Arena 评测基准**
   - 本地确定性非阻塞浏览器环境（1280×800，固定随机种子世界时钟 + 预合成音轨，无 LLM judge），统一黑盒像素+音频输入与原生键鼠输出，包含 5 大能力维度共 13 个手动校准 L1–L5 难度梯度的任务（动态视觉、音视协同、实时协作、长程记忆、综合挑战），按 0–1,000 分制程序化评分。

## Key Results
1. **OSWorld-Verified（360 任务，1920×1080，30 步预算，Table 3 & Table 8 & Table 10）**
   - MiniSkydive 达到 **47.5% Avg / 47.2% SR**（平均 **16.8 步**），在 10 个应用域中的 7 个排名第一（含 Multi-Apps 35.5%）。
   - 相比同 backbone 的 turn-based Baseline CUA（47.2% Avg / 46.7% SR / 20.6 步），准确率持平略高但步数减少 **18.4%**（少 3.8 步）；显著超越实时 CUA 原型 Freefall（19.4%，+28.1 个百分点）、Open-Skydive（14.4%，+33.1 个百分点）以及专训 GUI 模型 GUI-Owl-1.5-32B（39.2%，+8.3 个百分点）与 OpenCUA-72B（30.1%），而全双工对话模型 Qwen3-Omni-30B（5.0%）与 MiniCPM-o 4.5（0.3%）在桌面控制上几乎失效。
   - 20 任务效率子集（Table 10）中，MiniSkydive 与 Baseline CUA 同为 75.0% SR，步数从 15.9 降至 10.1，中位首动作延迟降低 **3.4×**（806 ms vs. 2,702 ms），总 wall-clock 时间缩短（109.2 s vs. 142.7 s），总 prompt tokens 相当（92.0K vs. 90.2K），System 2 在 74.3% 的轮次触发并在约 1/3 的检查中捕获 UI 执行错误。

2. **Skydive-Arena（13 交互任务，英语音轨，0–1,000 分，Table 4 & Table 9）**
   - 开源方法中排名第一，均分 **453.0**，在全部 5 个维度领先（A: 335.5, B: 158.3, C: 784.5, D: 740.0, E: 423.5），且是唯一在全部 13 个任务均得非零分的开源系统；领先 Open-Skydive（226.8）**226.2 分**（满分尺度的 22.6%）、领先 Baseline CUA（342.8）**110.2 分**。
   - 与闭源 OpenAI Skydive（**814.7**）仍存在 361.7 分的显著差距（尤其在音频/节拍与快速动态视觉维度），但在 Studio（889 vs. 938）、Courier（934 vs. 1000）、Desk（924 vs. 989）接近闭源水平，并在 3D 传送带抓取 Robot（456 vs. 311）反超。

3. **OmniInteract（250 流式音视频，Table 5 & Table 7）**
   - MiniSkydive 取得 **0.4940 Global IA-QTF1**（Proactive 0.8284，Nested 0.8072，NCCS 0.5309）与最低 **865 ms** 延迟，较所有全双工/全模态基线（Qwen3-Omni-30B 0.3649、AURA 0.3630、MiniCPM-o 4.5 0.3445、Gemini 2.5 Flash Live 0.3440）Global IA-QTF1 至少高出 **0.129**。注：OmniInteract 评测中流式文本直接对齐至官方 `wav_transcript.json` 而未经过神经 TTS 重合成（接入外部流式 TTS 约增加 100–150 ms 首块延迟）。
   - **跨 backbone 泛化（Table 7）**：无需微调即可显著提升静态 VLM（Qwen3.5-9B Global +0.070 至 0.401、NCCS 0.053→0.409；Qwen3.5-35B-A3B Global +0.096 至 0.427；DeepSeek-V4.1-Flash Global +0.078 至 0.494 且提速 2.1×）；在已有原生流式推理的 Qwen3-Omni-30B-A3B 上，Global 基本持平（-0.006）但 NCCS 提升 5.7×（0.074→0.423）。

4. **消融实验（Table 6 & Appendix C）**
   - 去掉 Decoupled Streaming：Skydive-Arena 降 84.3 分，OmniInteract Proactive 从 0.8284 跌至 0.3365。
   - 去掉 System 2 Post-Reasoning：OSWorld-Verified 暴跌 25.8 个百分点（47.5%→21.7%），OmniInteract NCCS 降至 0.2277。
   - 去掉 System 1 Fast Mode：OSWorld-Verified 略升至 48.3%（+0.8%）但延迟翻倍以上（1,096→2,541 ms），Skydive-Arena 降 58.3 分（音视协同归零）。
   - 去掉 Shared Context（模拟异步文本交接的前后端拆分）：Skydive-Arena 暴跌 185.3 分（453.0→267.7），OSWorld-Verified 降 2.5%。
   - 去掉 Rolling Memory & Recall：Skydive-Arena 降 172.2 分（仅去 keyframe recall 降 92.4 分至 360.6），OSWorld-Verified 降 6.0%，OmniInteract NCCS 崩塌至 0.0205。

## Evidence Ledger
| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | MiniSkydive 为开源 training-free 全双工桌面 agent（代码在 GitHub），在单 VLM（默认 DeepSeek-V4.1-Flash）上通过切换 `thinking="disabled"`（System 1）与 `effort="low"`（System 2）共享滚动上下文运行 | causal-mechanism / license-code | p.1, p.2, p.5 (§3.2), p.9 (§5.1) | "toggled on the same model weights via native inference parameters, with thinking=\"disabled\" for z = ∅ in System 1 and ... effort=\"low\" in System 2." | source-verified |
| C2 | OSWorld-Verified（360 任务，1080p，30 步）上取得 47.5% Avg / 47.2% SR / 16.8 步，比 Baseline CUA 少 18.4%（3.8）步，超 Freefall 28.1 个百分点、Open-Skydive 33.1 个百分点、GUI-Owl-1.5-32B 8.3 个百分点 | number / comparison | p.1, p.8 (Table 3, §5.1), p.9 (§5.2) | "MiniSkydive achieves the highest overall score of 47.5% and 47.2% strict success rate in 16.8 steps... matching Baseline CUA in 3.8 fewer steps." | source-verified |
| C3 | Skydive-Arena 是确定性非阻塞本地浏览器基准，含 5 维 13 个交互任务（1280×800），无 LLM judge，按 0–1,000 分制程序化评分 | benchmark-setting | p.6 (Fig. 3), p.7 (§4.1–4.2), p.8 (§5.1), p.16 (App. B.1) | "self-contained browser suite rendered at 1280 × 800 resolution... every task computes objective programmatic scores... normalized to a unified 1,000-point scale" | source-verified |
| C4 | Skydive-Arena 英语轨上 MiniSkydive 开源第一（453.0/1,000），5 维全领先，超 Open-Skydive 226.2 分（+22.6%）与 Baseline CUA 110.2 分，仍落后闭源 Skydive（814.7）361.7 分 | number / comparison | p.2, p.8 (Table 4, §5.1), p.9 (§5.2) | "ranks first overall with 453.0 out of 1,000 points, exceeding Baseline CUA by 110.2 points... and Open-Skydive by 226.2 points (22.6% of full scale)" | source-verified |
| C5 | OmniInteract（250 视频）上取得 0.4940 Global IA-QTF1、0.8284 Proactive、0.8072 Nested、0.5309 NCCS 与 865 ms 延迟，超全双工/全模态基线至少 0.129；文本输出直接对齐 `wav_transcript.json` 未经神经 TTS 重合成（外部 TTS 约增 100–150 ms） | number / benchmark-setting | p.8 (§5.1), p.9 (Table 5, §5.1), p.10 (§5.2) | "Global IA-QTF1 of 0.4940... at the lowest response latency of 865 ms... aligned directly into the official wav_transcript.json format without intermediate neural TTS" | source-verified |
| C6 | 消融中去 System 2 使 OSWorld 降 25.8 点（47.5%→21.7%）、NCCS 降至 0.2277；去 System 1 使 OSWorld 延迟翻倍（1,096→2,541 ms）且 Arena 降 58.3 分；去 Shared Context 使 Arena 降 185.3 分；去 Rolling Memory & Recall 使 Arena 降 172.2 分、NCCS 跌至 0.0205 | causal-mechanism / number | p.10 (Table 6, §5.3), p.11 (§5.3) | "removing System 2... reducing OSWorld-Verified score by 25.8%... removing System 1... doubling action latency... from 1,096 to 2,541 ms" | source-verified |
| C7 | OmniInteract 跨 backbone 泛化中，加装 MiniSkydive 使 Qwen3.5-9B Global +0.070（0.331→0.401）、Qwen3.5-35B-A3B +0.096（0.331→0.427）、DeepSeek-V4.1-Flash +0.078（0.416→0.494）；Qwen3-Omni-30B-A3B Global -0.006 但 NCCS 升 5.7×（0.074→0.423） | number / comparison | p.11 (Table 7), p.12 (§5.3) | "raises Global score by 0.070 on Qwen3.5-9B, 0.096 on Qwen3.5-35B-A3B, and 0.078 on DeepSeek-V4.1-Flash... boosts NCCS by 5.7× from 0.074 to 0.423" | source-verified |
| C8 | 20 任务 OSWorld 效率子集中，MiniSkydive 以更少步数（10.1 vs. 15.9）持平 Baseline CUA 的 75.0% SR，中位首动作延迟降 3.4×（806 vs. 2,702 ms），总耗时 109.2 s vs. 142.7 s；System 2 在 74.3% 轮次触发并有 1/3 检出错误 | number / causal-mechanism | p.20 (App. C, Table 10) | "matches Baseline CUA's 75.0% success rate in the fewest steps (10.1 vs. 15.9)... cutting median step latency by 3.4×... triggers on 74.3% of turns" | source-verified |
| C9 | 主要局限：Calc 落后 Baseline CUA（29.8% vs. 44.7%）；ASR/VAD 丢失音高节拍导致 Chorus/Duet 低于 100（93/37 vs. Skydive 430/754）；异步 System 2 在亚秒反射任务存在轻度竞争（关闭 System 2 使 Foley 52→93、That 330→530）；OmniInteract 1QnA cooking 子集主对比系统均低于 0.05（仅 Table 11 的 W=32 敏感性变体达 0.0523） | number / causal-mechanism | p.16 (Table 8), p.20 (Table 9), p.21 (App. D, Table 11) | "trails... Calc at 29.8% versus 44.7%... disabling System 2 raises Foley from 52 to 93 and That from 330 to 530... remain below 0.05" | source-verified |

## Strengths & Weaknesses
**Strengths**
- **问题切入精准，系统设计克制而有效**：抓住“实时全双工交互”与“长程桌面可靠性”之间的核心矛盾，没有堆砌复杂的多模型路由或昂贵双工微调，而是用单模型 `act-first + post-action CoT` + 共享滚动上下文 + 原始历史按需召回打通两端，工程简洁且可复用于任意支持推理开关的 VLM。
- **消融与机制分析扎实**：不仅证明了各组件收益，还通过 `w/o Shared Context` 直接对比验证了单模型共享上下文相对前后端拆分架构在实时跨模态绑定上的巨大优势（Skydive-Arena 差 185.3 分），并诚实揭示了 OmniInteract 上关闭 silent-tick filtering 导致的微平均 F1 Simpson 悖论（Appendix C）。
- **Benchmark 贡献有区分度**：Skydive-Arena 填补了非阻塞时钟 + 音视同步 + 选择性打断抑制 + 状态覆盖记忆的桌面评测空白，程序化评分避免了 LLM judge 偏差，且在 12.3 到 814.7 之间拉开了清晰梯度。

**Weaknesses & Open Questions**
- **纯语音转写管线的结构性天花板**：依赖 Silero-VAD + Qwen3-ASR 导致所有非语音声学信息（音高、节奏、环境音）丢失，直接造成 Skydive-Arena 音视协同类（B 类 158.3 vs. 闭源 Skydive 787.3）成为最大短板，难以通过纯 prompt 工程弥补。
- **Post-reasoning 与高风险/符号密集操作的天然张力**：对于需要先验推导的多单元格公式（Calc 29.8% vs. 44.7%）或不可逆破坏性操作，“先动后查”存在风险；目前仅靠 prompt 约束 `partial_speech` 时不做破坏性操作，缺乏形式化的可逆性/风险门控，且在亚秒反射任务上后台 System 2 会引入轻度资源竞争。
- **部分评测对比存在设定不对称**：OmniInteract 评测中 MiniSkydive 输出文本直接写入 `wav_transcript.json` 跳过神经 TTS（对比端到端语音输出的原生全双工模型少了 TTS-ASR 级联损耗与约 100–150 ms 延迟）；此外主实验强依赖闭源/未公开细节的 DeepSeek-V4.1-Flash（开源 35B VLM 在 Skydive-Arena 上仅 34.0 分，见 Appendix C），说明方法虽 training-free，但实际实时桌面可用性仍高度受制于底层 VLM 的原生 GUI grounding 与 KV prefix-cache 吞吐。

## Mind Map
```mermaid
mindmap
  root((MiniSkydive))
    Problem
      Turn-based CUAs wait for full utterance and slow pre-action CoT
      Native duplex models lack high-res desktop GUI grounding
      Split frontend-backend fragments context and memory
      Evaluation gap between offline OSWorld and dialogue-only OmniInteract
    Method
      Decoupled Streaming Perception and Execution
        Background VAD + streaming ASR + pixel-diff frame wake-up
        Line-streamed GUI / transparent overlay / HUD reply + barge-in cancel
      Single-Model System 1-2 over Shared Context
        System 1 fast execution with thinking disabled
        System 2 low-effort post-action verification and planning
      Rolling Context and Computer Memory
        Bounded window with pinned goal and silent-tick filtering
        External raw archive with on-demand recall_history and keyframe sampling
      Skydive-Arena Benchmark
        13 non-blocking deterministic tasks across 5 dimensions
    Results
      OSWorld-Verified 47.5% Avg in 16.8 steps, 3.4x faster median step latency
      Skydive-Arena 453.0 best open-source vs 814.7 closed-source Skydive
      OmniInteract 0.4940 Global IA-QTF1 at 865 ms, 0.5309 NCCS
      Limitations on Calc formulas, non-speech music cues, and 1QnA coaching
```

## Notes
