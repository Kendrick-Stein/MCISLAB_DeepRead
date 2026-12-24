---
title: "MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction"
authors: [Chang Nie, Xiaoyu Liu, Yuhao Ji, Shaoqi Dong, Yuxuan Du, Chaoyou Fu]
institute: [Nanjing University, MiG Team]
date_publish: "2026-12-21"
venue: arXiv
tags: [computer-use, gui-agent, VLM]
url: "https://arxiv.org/abs/2612.35593v1"
arxiv_id: "2612.35593"
doi: "10.48550/arXiv.2612.35593"
cite_key: nie2026miniskydive
code: "https://github.com/MiG-NJU/MiniSkydive"
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-24"
---

## Summary
MiniSkydive 以冻结模型上的异步感知、快速动作发射、事后推理与滚动记忆实现实时 CUA。同 backbone 下桌面成功率近似不变而动作时延下降；会话内记忆并非跨任务技能学习。

## Problem & Motivation
逐步先推理再动作使交互延迟增加；若直接去掉验证，又容易漏掉无效点击和界面变化。实时环境不会暂停等待推理。研究目标是分离响应速度、验证与长时交互的上下文管理，而非重新训练 native multimodal 模型。

## Method
- 独立监听流式 ASR 与屏幕；按解码动作逐行发送，语音中断后停止排队的命令，以新观察重定位。
- System 1 关闭推理快速操作，System 2 在动作之后检查界面、修正计划；两者共用模型与上下文，复杂场景可异步运行。GUI benchmark 不使用额外 shell/overlay 权限。
- Rolling context 固定系统指令和活跃目标，过滤无意义静默 tick，旧轮次去图像保留带时间戳的文本。原始事件与截图外存，按时间区间召回。这是单会话中暂挂任务、规则更新与跨中断记忆。

## Key Results
- OSWorld-Verified Table 3：360 个 Ubuntu 任务，1920×1080、30-step budget；同 DeepSeek-V4.1-Flash + VAD/ASR（推理 schedule 不同）的 turn-based baseline 和 MiniSkydive，Avg 47.2→47.5、strict SR 46.7→47.2，平均步骤 20.6→16.8（约 −18.4%）。
- Skydive-Arena Table 4：13 个浏览器实时任务，固定英语音轨与随机种子、非阻塞时钟、程序计分，1000 分量表：Mini 453.0，baseline 342.8，Open-Skydive 226.8，闭源 Skydive 814.7。对 Open 多 226.2 分，是满分的 22.62%，而非相对提升 22.6%；闭源非同 backbone。
- OmniInteract Table 5：250 片段，Global IA-QTF1 Mini .4940、Open .4911、NCCS .5309 vs .1107，首响应 865 ms。不是实际语音完整回放或 GUI 动作生效延迟；实验未串联 TTS，商业模型部分使用已发布成绩。
- Table 6：去 System 2 OSWorld Avg 21.7 vs 47.5；去 System 1 Avg 48.3 但 action latency 2541 vs 1096 ms；分离 context Arena 267.7 vs 453.0；去滚动加召回 Arena 280.8。不能认为快速动作或事后验证独立适用所有任务。
- Appendix C Table 10：20 题（各 domain 两题、单独执行）两系统严格 SR 均 75%，Mini vs turn-based baseline 中位首动作延迟 806/2702 ms、wall 109.2/142.7s；prompt 92.0K/90.2K、reasoning 7.4K/5.3K，较快不代表较省 token。
- Table 11：W16→W32 Global .4940→.4850，prompt 156.1K→224.6K；取消 silent tick filtering 后 pooled Global .5468 反升，但 recall .5219→.5102、1QnA F1 .0379→.0197、prompt 262.4K。只关闭 keyframe recall Arena 360.6。不能把 pooled F1 当成所有能力同向改善。
- Appendix D：Calc 29.8 vs baseline 44.7；无 System 2 使 Foley 52→93、That 330→530，非语音声学输入也受 ASR 限制。

## Evidence Ledger
| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 360 任务，30步，同模型 Avg 47.2→47.5，SR46.7→47.2，步骤20.6→16.8 | comparison | §5.1/Table 3 | 同模型、推理调度不同 | source-verified |
| C2 | Arena 13题，453.0/342.8/226.8/814.7；闭源不同底座 | comparison | §4.2/Table 4/App B.1 | 统一1000分量表，冻结后无人类基线 | source-verified |
| C3 | OmniInteract 250，Global .4940/.4911，NCCS .5309/.1107，865ms | comparison | §5.1/Table 5 | 首响应，不含完整 TTS | source-verified |
| C4 | 去S2 21.7，去S1 48.3/2541ms，去共享 context Arena267.7，去记忆加召回280.8 | ablation | Table 6 | 作用随任务变化 | source-verified |
| C5 | 20题同75% SR，806 vs2702 ms、109.2 vs142.7s，92.0K vs90.2K prompt、7.4K vs5.3K reasoning | efficiency | App C Table 10 | 子集，无并发竞争；不是账单 | source-verified |
| C6 | 窗口32 token224.6K vs156.1K；静默过滤关闭 pooled Global升，recall与1QnA降 | sensitivity | App C Table 11 | 聚合分数与主动指导不同 | source-verified |
| C7 | 只去 keyframe recall Arena360.6；全去280.8；单session历史，不是跨任务技能 | boundary | §3.3/App C | 没有持久技能修订测试 | source-verified |
| C8 | Calc 29.8 vs44.7；去S2 Foley52→93，That330→530 | negative result | App D | 高频反射和符号规划反例 | source-verified |

## Strengths & Weaknesses
同底座对照和非阻塞计分能揭示及时性问题，结果支持调度参与决定实际效率。但要注意 Table 10 子集而非全 360 题；程序状态打分的固定实时任务并不涵盖任意在线协作。System 2 的检查日志也不是独立准确率标注。没有证明更低推理成本、跨任务经验保持、或每次操作效果已经稳定后才发下一条动作。Qwen3-Omni backbone 下部分指标下降，不能宣称跨模型全面提升。

## Mind Map
```mermaid
mindmap
  root((MiniSkydive))
    Problem
      Response delay
      Verification
    Method
      Fast actions
      Post-action checks
      Session memory
    Results
      Desktop tasks
      Real-time scoring
      Context tradeoff
```

## Notes
[全文 v1](https://arxiv.org/html/2612.35593v1)。对实时 CUA 应区分首动作发射、UI 效果出现、核验与下一步调度；同会话不等于跨 episode 自演化。这些是论文报告，经独立原文核查，未独立运行代码。
