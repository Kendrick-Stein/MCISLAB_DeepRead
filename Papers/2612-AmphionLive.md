---
title: "AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent"
authors: ["Jiaqi Li", "Yutong Bian", "Yanglin Zhang", "Zihao Wang", "Wancheng Niu", "Luoyuan Zhang", "Junjie Ma", "Yingda Shen", "Yuxiang Wang", "Zhizheng Wu"]
institute: ["Amphion Technology Co., Ltd.", "The Chinese University of Hong Kong, Shenzhen"]
date_publish: "2026-12-08"
venue: "arXiv"
tags: [LLM, hci, task-planning]
url: "https://arxiv.org/abs/2612.13684"
arxiv_id: "2612.13684"
doi: ""
cite_key: li2026amphionlive
code: "https://github.com/AmphionTeam/AmphionLive"
rating: 4
content_scope: "full-text"
verification_status: source-checked
date_added: "2026-12-18"
---
## Summary

AmphionLive 让语音前端在后台 Agent 执行长任务时继续听、说和接收文字更正。它把控制分成两层，模型判断何时停播让出话轮，harness 根据宿主接口决定新指令何时能改变执行中的任务。作者的探索性评测还发现，即使前端成功发起了委托，转述结果时仍可能漏掉用户需要的细节。

## Problem & Motivation

用户听到语音助手正在介绍一项修改，可能随时插话，或者直接粘贴正确的文件名。此时系统要判断用户在附和、纠正还是追加任务，还要把更正送到能够改变执行结果的地方。如果只看回复速度，就无法判断后台是否收到了更正、播报是否跟得上实际进度。

## Method

**同一时刻，前端在读什么、写什么？** Thinker 以 80 ms 为常规帧长。监听或写完等待播音时，输入以投影后的用户音频为主，输出 PAD。生成回复时，输入以自己上一个文本 token 为主，通过门控叠加当前用户音频和近期双通道上下文。键入、粘贴的文本及工具返回直接以文本 token 插入。回复文本流交给独立的 Dots TTS 播放，工具调用不朗读，写调用时可加速解码，传入的数据包暂时排队（§2.1，图 2–3）。

**写回复时如何听见打断？** 生成回复和实际播音有时间差。yield head 直接读取近期用户音频。边写边播时，它用可学习的空向量替代 Thinker 隐状态，写完仍在播时再用真实隐状态。判定让出话轮后，系统清空待播音频并恢复监听。这个替换只发生在 yield head 的输入端，Thinker 仍继续用自己的状态生成文本（§2.1，式 1、图 3）。

**谁决定任务怎么改？** 前端可直接回答、调用会话声明的工具，或通过 `delegate` 转交任务。训练目标要求尽量保留用户原话，后台负责规划和工具顺序。共享 orchestrator 协调语音、进度和交接，宿主保留工作区、工具和权限流程。按论文所述，Codex CLI 能接收执行中的补充，但要等到工具边界才能改向。DeepSeek Harness 通过并行会话分流请求，相关补充排到后续处理，无关问题可并行回答（§3.1、§4.1）。

**训练信号。** 9B Thinker 从 MiMo-V2.6-Distill-Qwen-9B 初始化。作者先把流式语音投影到文本模型的嵌入空间，再训练 ASR LoRA，最后联合训练 Thinker 的双工 LoRA、输入融合和 yield head。双工阶段采用 rank 64 LoRA，文本生成用交叉熵，PAD 帧权重为 0.05。说话时另对 yield head 计算二元交叉熵。单独微调过的 Talker 保持冻结（§2.2，C9）。

EmiliaDuplex 包含委托与工具使用、多轮语音问答两类合成会话，共生成 55.8k 小时，过滤后保留 46.5k 小时用于训练。委托分支先抽取文本任务、规划交互，再由 DeepSeek V4.1 Flash 编写对话、路由和进度，规则代码安排时序，TTS 合成双方语音。附录 J 给出了任务下发后用户键入纠错、追问进度和取消等脚本。作者承认是否应该委托缺少唯一标准答案，部分合成播报还会提前说出后台尚未给出的发现（§3.1、§3.4、附录 E、J）。

## Key Results

- **边写边播时的打断。** 在 32 对配对样例中，直接音频加真实隐状态检出 6/32 个 TEXT 阶段的打断。训练时加入隐状态 dropout、推理时在 TEXT 阶段换成空向量后，检出 25/32。两种设置在 PAD 阶段均为 28/32。表 9 联合改变了训练和推理条件，无法据此拆出各自的贡献。
- **谁在对助手说话？** Full-Duplex-Bench v1.5 上，9B 对用户打断的响应率为 88.0%，平均停播延迟 0.99 秒。对用户与旁人交谈和背景语音，响应率也分别达到 88.0% 和 80.0%。后两项越低越好（表 3）。
- **委托带来多大收益？** 同一组 278 项英文 τ-Voice 任务上，9B 直接调用工具的 pass@1 为 23.4%，在此基础上允许委托后为 24.1%。另一次 τ-Voice 2.0 实验使用 99 项任务，前端只可委托，领域工具只供共享的 DeepSeek V4.1 Flash 后端使用。9B 的三领域宏平均为 51.6%。两套协议无法直接相减估计委托收益（表 5–6、14）。
- **用户最终听到了什么？** 附录 H 回放了 100 通电话的开场请求。9B 将预期应委托的请求中的 51/57 发往后台。非盲 LLM 评审判定 33/63 份口头报告通过，分母包含预期之外的委托，限于有后台结果且评审能明确判定的样本。如实转述后台查询失败也可通过。作者举例，后台列出了工作坊各环节时长和面试练习，前端却只念了主题（表 16）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | Thinker 按 80 ms 帧处理语音，接收文本与工具返回，输出 PAD、回复或工具调用，Talker 只读回复，写工具调用时入包排队。 | causal-mechanism | §2.1 pp.3–6，图 2–3 | Chunks queued during writing tool call | source-verified |
| C2 | 投影对齐和 ASR LoRA 之后，双工训练冻结 Talker，联合更新 Thinker LoRA、融合模块与 yield head。 | causal-mechanism | §2.2 pp.6–7 | frozen and decoupled | source-verified |
| C3 | EmiliaDuplex 生成 55.8k 小时，过滤后保留 46.5k 小时，委托脚本由 DeepSeek V4.1 Flash 编写，经规则排时和 TTS 配音。 | causal-mechanism | §3–3.1 pp.7–11，图 6，§3.4 p.12 | 46.5k hours | source-verified |
| C4 | 让话时清播放缓冲，后台改向取决于宿主，Codex CLI 等工具边界，DeepSeek Harness 将相关补充排为后续指令。 | causal-mechanism | §2.1 p.5，§4–4.1 pp.12–14 | at tool boundaries | source-verified |
| C5 | 加入隐状态 dropout 并在 TEXT 阶段用空向量后，TEXT 打断检出由 6/32 升至 25/32，PAD 保持 28/32。 | comparison | §5.5 pp.19–20，表 9 p.21 | 25/32 | source-verified |
| C6 | FDB v1.5 上 9B 打断响应率 88.0%，停播延迟 0.99 秒，旁人交谈和背景语音响应率分别为 88.0% 和 80.0%。 | benchmark-setting | §5.1–5.2 pp.14–16，表 3 | 0.99 | source-verified |
| C7 | τ-Voice 的 278 项任务中 9B 另允许委托时由 23.4% 到 24.1%，τ-Voice 2.0 的 99 项仅委托设置为三域均值 51.6%。 | comparison | §5.1 p.14，表 5–6 p.19，附录 F 表 14 p.33 | 24.1 | source-verified |
| C8 | 100 通开场请求回放中 9B 的预期委托覆盖为 51/57，非盲评审的口播通过为 33/63，后者含预期外委托。 | benchmark-setting | 附录 H pp.34–35，表 16 | 33/63 (52.4%) | source-verified |
| C9 | 9B Thinker 用 MiMo 蒸馏基座，双工 LoRA rank 64，文本 CE 降低 PAD 权重，另监督说话帧的让话判断 | causal-mechanism | §§2.1–2.2 pp.4,7 | 0.05 | source-verified |

## Strengths & Weaknesses

- **值得借鉴。** 把同一类打断放到写回复和写完待播两个阶段，能直接检验生成状态是否妨碍听取用户。把委托覆盖和结果转述分开评，也便于识别信息在哪一段丢失。
- **证据缺口。** 附录 H 只回放开场请求。依靠这项结果还无法判断用户在执行中纠正一个参数后，旧操作能否及时停下，或者最终状态能否符合修订后的要求。合成数据中写入了纠错情节，也不能替代对真实宿主行为的检查。

## Mind Map

```mermaid
mindmap
  root((AmphionLive))
    问题
      后台工作时继续对话
      用户边听边纠正任务
    方法
      Thinker 读取语音和文本
      Talker 播音
      yield head 判断是否让话
      EmiliaDuplex 合成委托和进度
      宿主控制执行中的改向
    结果
      写回复时打断检出改善
      旁人谈话仍常触发响应
      委托覆盖与口头转述分开评
```

## Notes

可在同一工具轨迹上改变更正抵达的时刻，分别记录用户开口、客户端停播、宿主收到更正和旧操作最后一次产生副作用的时间，再用修订后的任务目标检查最终状态。这样可以区分“听到了更正”“说已改好”和“实际改对”。
