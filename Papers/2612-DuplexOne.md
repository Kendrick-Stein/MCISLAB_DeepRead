---
title: "DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy"
authors:
  - Yuxiao Cheng
  - Xinxin Song
  - Zhao Yang
  - Kaidi Yang
  - Shiyu Zhang
  - Jingduo Pan
  - Yinan Shi
  - Yawei Jueluo
institute:
  - Department of Automation, Tsinghua University
  - Institute of Computing Technology, Chinese Academy of Sciences
  - CyboPal Lab
  - Institute of Software, Chinese Academy of Sciences
date_publish: "2026-12-24"
venue: arXiv
tags:
  - computer-use
  - hci
  - agentic-RL
url: "https://arxiv.org/abs/2612.40869v1"
arxiv_id: "2612.40869"
doi:
cite_key: cheng2026duplexone
code:
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-28"
---

## Summary

DuplexOne 将实时语音、屏幕感知、API 调用与像素级桌面原语并入同一 9.5B 流式策略，用在线 Ubuntu RL 学习用户中途修改目标、要求停止或插话时的正确响应，并提出同时约束最终状态与过程时序的实时桌面 benchmark DuplexCUA-Ubuntu。它解决的是**单次任务内的人机协作、输入变化与过程控制**，而不是跨任务经验积累或持续能力保持；这一范围差异对 CUA 自演化研究尤其重要。

## Problem & Motivation

自主 CUA 往往接收完整目标后独立执行多步动作；真实协作中用户可能犹豫、边说边修改参数、观察屏幕后叫停任务，或仅与旁人说话。回合制语音级联要等完整转写再调 GUI；FG–BG 架构虽能监听，但交接后的 GUI backend 与实时声学上下文相分离，且取消在途行动存在延迟。论文的关键不是将语音接到 GUI 外，而是允许同一决策策略在真实时钟下根据已到达的语音、屏幕与工具返回决定是否行动。它明确选择 real-time collaborative assistance 而非复杂目标交给智能体后数十步无监督执行（§1）。

## Method

- **统一实时控制（§2, Fig. 2–3, App. A.1–2）**：从 MiniCPM-o 4.5 初始化，保留 Whisper-derived streaming audio encoder、SigLIP2 visual encoder/dynamic resampler、Qwen3-8B 语言 backbone 和 CosyVoice-style speech decoder/Token2Wav。每 1 s 输入音频、屏幕变化时（或每 10 s）至多 9 个视觉 slice、已返回的工具结果，统一序列上产生 listen / speak / delegate / act 四选一控制模式及 payload。其中 delegate 输出 schema-validated JSON 工具调用，act 输出归一化像素级鼠标/键盘/窗口等原语，包含 finish、interrupt 等生命周期信号；动作异步运行但音频持续输入，示例协议在后续 GUI action 前消费已稳定的视觉观察。每秒只能选一个模式，不是在每个 chunk 中同时生成语音和动作（C1）。
- **训练数据三套独立管道（§3, Table 1, Fig. 4）**：Phase 1 汇集约 4.57M 中英轨迹（3.54M 音频、1.02M 配对文本；论文为四舍五入口径）。Phase 2 的 155K 流式轨迹中含专门的 31.5K episode suite，围绕 Disfluent Opening、Mid-Execution Interruption、Interference 编辑轨迹；不是把中途语音机械叠到固定屏幕轨迹，而是根据修改语义截断、改写或拼接与实际 outcome 一致的动作与观察，合成中英音频后 forced alignment 并检查因果时序。Phase 3 单独构建 4,437 个 Ubuntu 音频训练任务（2,937 standard、1,500 full-duplex），272 个 task family disjoint 验证任务（C2）。
- **三阶段 post-training（§4, Eq. 2–6）**：agentic SFT 学有 reasoning annotations 的显式推理、tool arguments 和 GUI coordinates；full-duplex SFT 转为不生成显式 CoT 的逐秒直接控制，并额外校准中断；online RL 用 live Ubuntu 环境和带时序约束的二值验证函数，GRPO 每任务 8 rollouts，在训练阶段上限 64 个 active decisions 与 16 个 GUI actions。Adaptive frontier sampling 用折扣 Beta posterior 衡量 8 次 rollout 命中混合成功/失败组的概率，75% task groups 从高价值池采样，其余探索。RL 仅更新 rank-16 LoRA（不是 inference-time 固定权重的经验库更新）（C3）。
- **过程约束 benchmark（§5, App. B.1–2）**：从真实 Ubuntu 应用场景及 OSWorld 筛选 107 base tasks，报告通过 source IDs、文件 hash、文本 n-gram 与 target/outcome 审查去污染（作者报告，未独立审计）。834 个 test episodes 来自 87 base tasks/56 source groups，170 standard controls 与 664 full-duplex variants（中 419、英 415）；另有 20 base tasks 的 198 dev episodes。通过 read-only OS/application probes 记录 UNO、文件、邮件等状态变化，把动作决策/分派时刻与语音到达时刻对齐。Success 要满足 prompt delivery、final state 和过程合规；停止任务取消原始 goal，改为 1 s grace window 内停止。六种类型有特定过程约束，其余四种包括 standard、append、distractor、background 只验终态；跨 cue 的歧义事件不罚（C4–C5），因此与仅检查终态的 OSWorld SR 口径不同。

## Key Results

以下为 v1 作者报告，未独立复现。Table 3 的所有系统使用 360 s/100-action episode 上限；Duopra+GUI-Owl 有一次 append VM 故障被排除（833 次有效回合，其余 834）。不同 GUI backend 使用各自官方 prompt、action space 和分辨率，DuplexOne 是 BF16、40,960-token cap、至多 9 视觉 slice、一 episode 每 GPU。该桌面测试关闭波形 TTS，9.5B 实例中 9.0B 活跃，并不评估运行中同时说话的实时桌面协作（C6）。

| DuplexCUA-Ubuntu / Table 3 | Standard SR | Mid-Exec. SR | FD SR | Overall SR | start P50 / P90 (s) | complete P50 / P90 (s) |
|:--|--:|--:|--:|--:|:--|:--|
| Cascade (Qwen3-ASR/TTS) + ScaleCUA-qwen3.5-osworld | 67.1% | 41.4% | 52.1% | 55.2% | 4.6 / 8.8 | 39.9 / 120.2 |
| Gander + ScaleCUA-qwen3.5-osworld | 63.5% | 42.8% | 49.1% | 52.0% | 6.9 / 11.1 | 44.7 / 108.1 |
| DuplexOne SFT | 52.4% | 46.7% | 46.5% | 47.7% | 1.8 / 2.3 | 12.1 / 19.3 |
| DuplexOne RL | 57.6% | 54.7% | 55.7% | 56.1% | 1.9 / 2.3 | 13.8 / 22.4 |

- **整体优势主要来自实时响应，而非更强常规 GUI 执行**（C7–C9）：RL 较自身 SFT 的整体 SR 上涨 8.4 pp、FD SR 上涨 9.2 pp；相对最佳 overall baseline Cascade+ScaleCUA 仅增加 0.9 pp（作者没有报告该差值的显著性置信区间），其 standard 反而低 9.5 pp。FD retention 96.7% 定义为 FD SR / Standard SR 的聚合比值，并非已学技能的保持率。Table 15 对同 base task、同语言的 572 对非 stop variants 与 controls 给出 paired drop 5.6 pp（Cascade+ScaleCUA 为 8.6 pp）。紧急 stop 成功 78.4%/88 episodes，对应仍有 21.6% stop violation；最佳 FG–BG stop SR 51.1%。Table 14 也显示 RL 的 correction 48.7%、append 37.7%，低于 Cascade+ScaleCUA 的 60.3%、48.1%。不能将 stop 成功率直接当成原任务完成率。
- **时延条件**（C9）：Table 3 start/completion 从最后一段 agent-directed prompt 结束开始计时，仅统计成功且非 stop episodes；RL completion P50 13.8 s，相比九个 cascade/FG–BG baseline 的 31.4–53.3 s 为 2.3–3.9 倍速度比。由于各系统成功任务子集不同，这不是同题逐个匹配的平均加速，也不含失败退出和真正有声桌面执行。
- **语音工具与对话分项**（C10–C11）：FDB v3 的 100 个实录会话 + 12 mock APIs 同一 streaming/Judge protocol 下 SFT/RL Pass@1 56%/55%、Tool F1 96.0%/94.8%，Duopra Direct 50%/84.6%；工具 F1、Args、Reply 只统计有 spoken reply 的会话，Pass@1/Turn 才是全 100 个。FDB v1.5 498 clean/overlap pairs，四类等权准确率 RL 82.0%、SFT 79.0%；跨商业 published score 的比较不是相同复测。FDB v1 的 727 sessions 四类 turn-decision 等权分数 RL 83.34%，低于同期复测 AmphionLive 85.87%；RL 的真实/合成 pause false takeover 17.13%/13.14%，handoff 率 73.11%，表明模型牺牲部分抢话/接话敏感度换取等待耐心。媒体时钟下的 0.318 s 平均 interruption latency 不能理解成紧急 GUI action 的取消延迟。
- **显存与推理成本**（C12）：Table 7 单 H20、BF16、batch=1、20 timed trials + 3 warmups、SFT checkpoint、8K/64K cached context，audio-only chunk 为 30–240 ms，九视角 1280×720 screenshot refresh 的 E2E Listen/Speak/Action 为 268–805 ms（平均，不是 worst-case），SGLang/vLLM peak allocated 32.2/36.4 GiB。虽然均值低于 1 s chunk budget，但不等于任意设备、任意长度或同时运行 GUI+语音时的 P90 保证。
- **视觉 grounding 上限**（C13）：OSWorld-G 564 targets，zero-shot 说话流 SFT/RL 31.6%/31.0%，Refusal 0.0%；与原生分辨率文本输入专家（如 UI-TARS-7B 47.5%、Jedi-7B 54.1%）并非相同输入协议。该模型未进行大规模专项 grounding pretraining，RL 改善桌面任务而非提高该单步定位分数。

## Evidence Ledger

表中原文定位均为 arXiv v1 PDF 页码；Evidence excerpt 为中文转述。独立核查者于 2026-12-28 对照 v1 全文确认 14/14 项；原文一致性核查不代表独立复现。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 9.5B、1 Hz、四模式且同一 chunk 只选一模式；变化时或 10 s 刷屏；异步 action 不阻塞音频 | architecture | §2 pp3–5; Fig. 2–3; §9 p20–21 | 每秒输入音频与已到达的视觉/调用返回，并生成一种控制 payload。 | source-verified |
| C2 | Phase1 4.57M（3.54M 音频/1.02M 文本）；Phase2 155K（31.5K 专门套件）；RL 4,437 train/272 val | data | §3.1–3.4 p5–8, Table 1 | 三套管道各自构造；RL 训练 2,937 standard、1,500 FD。 | source-verified |
| C3 | GRPO G=8；训练 64 active decision、16 GUI action；75% batch frontier；RL rank-16 LoRA | training | §4.3 p10–11, Eq.3–6 | 二值 reward 与动态难度抽样，更新模型的 adapter 权重。 | source-verified |
| C4 | 1,032 total / 834 test：87 base tasks、56 source groups、419 ZH/415 EN、170 standard/664 FD；作者采用多策略去污染 | benchmark | §5 p12–13, Table 2; App. B.2 pp28–29, Table 9 | 同一初始 snapshot 的普通和变体任务，去污染为作者报告。 | source-verified |
| C5 | Final state + process；stop 只测按时停止；post-cue 歧义不罚；scripted audit 终态错误通过 30/49，process 拒绝 49/49 违规且接受 49/49 合规 | verifier | §5.3 p13; App. B.2 p29, Table 10 | 终止状态不足以检测过早行动，示范对照是构造的 counterexamples。 | source-verified |
| C6 | 360 s/100 actions；desktop silent TTS-off; BF16 40,960 tokens；不同 backend 分辨率与模板 | comparability | §6.1 p14; App.B.1 p28; §9 p20 | 相同实时预算但结构、base model、输入协议不同。 | source-verified |
| C7 | Table 3 四行结果；自身 SFT → RL overall 47.7→56.1, FD 46.5→55.7；最佳 Cascade overall 55.2 | result | §6.1 p14–15, Table 3 | 标准、FD 与综合成功率排名不同，整体优势 0.9 pp。 | source-verified |
| C8 | FD retention 96.7%；paired non-stop ∆SR 5.6pp；stop SR 78.4%/88，违规 21.6%；correction/append 48.7/37.7 vs Cascade+ScaleCUA 60.3/48.1 | semantics/results | Table 3 p15; Table 14–15 p33; §5.3 | 聚合 FD/standard 不等于经验保持；单一类型不能概括所有中断。 | source-verified |
| C9 | RL median start 1.9 s、completion 13.8 s，baseline completion 31.4–53.3 s；仅成功非 stop、从最后定向 prompt 结束计 | latency | Table 3 p15 caption, §6.1 | 不同系统成功子集分别计算 P50/P90。 | source-verified |
| C10 | FDB v3 100 会话，SFT/RL Pass@1 56/55、Tool F1 96.0/94.8、Duopra Direct 50/84.6；回复子集与全样本分母区别 | results | §6.2 pp15–16, Table 4 caption; App. B.3 p30 | 统一本地 judge 复测；发表旧分数不完全同协议。 | source-verified |
| C11 | FDB v1.5 498 pairs 四类均值 82/79；v1 727 sessions RL 83.34、Amphion 85.87，pause false takeover 17.13/13.14；媒体 interruption latency 0.318 s | results/latency | §6.3 pp16–19, Tables 5–6 | 对话接管与误抢话存在 trade-off；ASR onset 媒体时钟不同于 GUI stop。 | source-verified |
| C12 | H20 BF16 batch1 20 trials；audio 30–240ms、screen 268–805ms、32.2/36.4 GiB；8K/64K mean | efficiency | §6.4 p18; Table 7 p20 | 单 chunk microbenchmark，非真实复杂任务全程尾延迟。 | source-verified |
| C13 | OSWorld-G 564 targets, spoken SFT/RL 31.6/31.0%；text specialist UI-TARS7B/Jedi7B 47.5/54.1；Refusal 0 | grounding | App.C p30 & Table 16 p34 | 不同 prompt 模态和图像分辨率限制直接对比。 | source-verified |
| C14 | §9 明列 64K context 不足，缺少持久 memory compaction、checkpointing 与多 session harness；§10 说计划发布权重/基准而非证明已经发布 | limitations/availability | §9–10 pp20–21 | 单任务实时政策不包含持续跨 episode 经验系统；repo 是否已开放不由论文确认。 | source-verified |

## Strengths & Weaknesses

**Strengths**
- 有实体环境的时序 verifier。最有价值的不是只看正确截图，而是给定同一状态如何区分必要准备动作与不可过早提交的决策，尤其是最后正确却违反用户中途撤销的行动。
- 常规成功率略弱但新条件下下降较少，说明实时协作能力与离线/static task success 是不同能力；内部 SFT→RL 的增益不依赖跨论文口径混比。
- 将语音时序、界面 state probes、action time 放在共同现实时间轴，适合定义“看到/听到什么后才有资格决定”，而不是模型只输出看似及时的语言响应。

**Weaknesses / evidence boundary**
- 不是同 backbone/同 post-training 的端到端 vs FG–BG 隔离消融。九个组合统一预算却不同模型、输入尺度、提示和 training；+0.9 pp overall 也没有统计置信区间，不能证明架构分离必然导致退化。
- 桌面实际测试是 silent，音频输入和工具分测并不能合成为真实同步双向语音有声执行。1 Hz 单控制模式无法在同一秒同时说和发 action，真实设备回声消除未覆盖。
- 834 episodes 为 87 base tasks 上的语言/交互变体，不能视为 834 个独立工作流；停止和其他 goal completion 共享 overall 也提升了 stop 对总体优势的贡献。stop仍有 21.6% failure、歧义免罚，不能推断生产级安全或可靠终止。
- 基准中途 speech 按第一或第二个 state-changing action 完成后定时触发，虽统一 progress，仍不能保证覆盖任意在途操作的真正异步中断。时延只统计成功非 stop，且没有匹配任务子集；不能用于承诺全部用户任务加速。
- 核查系统与实际训练仍依赖 programmatic result/timing probes；训练适应前沿任务不等于部署时冻结模型持续积累经验。持续语音和视觉迅速占用 token，作者在 §9 直接承认 context 和 multi-session memory/harness 不足。

## Mind Map

```mermaid
mindmap
  root((DuplexOne))
    Problem
      Voice timing and GUI execution
      User interruptions and corrections
      Pauses and non-directed speech
    Method
      Unified 1 Hz policy
      Asynchronous actions and perception
      Reasoning SFT then direct SFT
      Live Ubuntu GRPO
      Timing plus state verifier
    Results
      Stronger full-duplex retention
      Lower success-conditional latency
      Inferior standard GUI vs specialist
      Silent desktop evaluation
    Boundary
      No persistent memory compaction
      No cross-task skill retention
      No long-horizon multi-session harness
```

## Notes

- Project page: https://duplexone.github.io 。§10 仅承诺计划公开权重、107 task specs、assets、probes、verifiers 与 streaming eval；这里不将项目网页或声称开权重视为实际可获得 checkpoint。
- 与 [[Papers/2612-MiniSkydive]] 的区别：DuplexOne 学单策略实时控制而改变权重；MiniSkydive 是冻结模型的 System 1/2 harness、滚动上下文和原始历史 recall，两者对 episode 内历史的处理选择不同。两者均不提供反复任务中的 skill library admission、实际复用、独立因果检验与 held-out transfer 的闭环证据。
- CUA 归类建议：desktop / interactive-proactive / reliability-safety-HCI / live / programmatic / direct end-to-end。模型架构与 training-RL 可 cross-link，但主节保留用户干预/实时流程合规这一贡献。
- 对交互式任务验收的启发仅为评测定义：最终正确的任务仍可能过程违规，因而 process constraints 与 result verification 可以独立报告；但该文的 49 对构造 counterexamples 不是真实用户或其他评测集的自然失败率。
