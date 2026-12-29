---
title: "Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent"
authors: [Qize Yu, Yue Chen, Hongming Chen, Ziteng Cui, Minghua He, Haojun Zhang, Jiarui Lu, Ji Xie, Yuran Wang, Wenxuan Song, Yan Qin, Jiarui Wang, Junbo Niu, Liangwang Ruan, Jade Yang, Xianming Liu, Haoang Li, Xiaofan Li, Ping Luo, Yi Zou, Shuchang Zhou, Zijian Wang]
institute: ["XPeng Inc.", Peking University, The University of Hong Kong, Chinese Academy of Sciences, National University of Singapore, "HKUST (GZ)", Zhejiang University, Nanjing University]
date_publish: "2026-12-22"
venue: arXiv
tags: [computer-use, VLM, hci]
url: "https://arxiv.org/abs/2612.36607v1"
arxiv_id: "2612.36607"
doi:
cite_key: yu2026skydive
code: "https://github.com/Skywalker-yqz/Skydive-Neo"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-29"
---
## Summary
Skydive-Neo 在冻结 VLM 上训练音频桥接，使用单一交错时序处理连续语音、屏幕与动作，再以多 token 预测和并行推理降低响应延迟。最重要的发布边界：论文 27B Internal 的私有声学 trunk 未完整公开，公开 OSS 是不同 VLM/音频组合，不能直接声称可复现论文全部成绩。

## Problem & Motivation
常规 screenshot/turn-based CUA 在用户说完后才开始推理；ASR 级联丢失停顿、重音等线索，直接多模态微调有损原视觉/动作能力的风险。作者尝试保持既有 VLM，同时增加连续听觉和并行执行。

## Method
- 阶段 I/II：冻结 64-layer 27B VLM / 27-layer ViT，训练 causal audio adapter、slot-selective CrossLink，240ms 音频 slots 与截图、动作及推理交错在同一128K causal spine。Table6 adapter 0.98B、CrossLink187.4M（作者标0.43%，相对27B约0.69%，分母不清；不能当全部训练参数）。冻结和非音频直接 residual 为零不保证混合轨迹无改变，因为之前音频会影响后续注意力。
- Joint zero-CE 自蒸馏使用同文本教师对齐，保留音频连续表示；保留初始/最近截图及动作音频，折叠远截图。阶段 III 冻结先前模块，训练单层 MTP organ，配合 speech-overlapped encoding 与并行验证加速。这里的 MTP 验证是 token 层解码，不等于任务结果/用户意图正确性验收。

## Key Results
1. 自制语音 OSWorld-Verified 64项、10域，TTS 24项有缺陷，筛为 Clean-40。论文 joint P@1/P@2=47.50/57.50%，文本参考60.00%；全64 joint39.06%，CrossLink-only40.62%，不是每个设置均改善。Skydive约51.76%是非同协议参考，字面标记、步骤预算、计分聚合不完全可比。KL .1423→.0594 (−58.3%)，非任务正确率。官方后续 logs 包含小数 reward，勿从百分比反推 Clean40 的二值成功次数。
2. 24自然语音GUI动作（8轨迹）：sequential 87.5%、composed91.67%，均为0px中位 drift；中位数非每步零漂移，动作类型一致不等于成功。ASR 审计仅5次语音条件和单个 code-switch 示例。
3. Skydive-12 6/12，Real-20 13/20；70/70步骤低于1秒并非70项任务成功。4个30fps 720p macOS实机试验，语音结束至动作均低于1秒，按语音轮次平均887.7ms。一个15步跨应用序列折叠10个截图，7102→3680 active tokens（−48.2%）。
4. Table4 同一1 GPU、Skydive-12：无MTP44.5 TPS/1714.7ms server EOT；加MTP80.3 TPS/1059.1ms；2 GPU + overlap + MTP208.5 TPS/470.2ms，所有配置均6/12。ASR约2230ms为估算而非实测。同Real20、200-token reasoning budget，TP2 227 TPS/TTFT511.2/EOT1028ms；TP8 joint662.6 TPS/312.6/500.3ms，均13/20。Table11(a)与Table4/Table11(b)同名 CrossLink-only 配置的 acceptance/pass 不一致，未解释，主结果限定 Table4。
5. Table5另设100-token micro-reasoning cap、平均70.9 tokens：20/24保持，mid-step2053.6→782.0ms，EOT2098.1→1132.7ms。
6. 12月29日可见正式 [GitHub](https://github.com/Skywalker-yqz/Skydive-Neo)、[model card](https://huggingface.co/Skywalker0410/Skydive-Neo) 及[评测日志](https://huggingface.co/Skywalker0410/Skydive-Neo-evallog/blob/main/RESULTS.md)。HF明确私有15B acoustic模型取消发布；OSS 用 Qwen4-35B-A3B、Qwen3-Omni Thinker 24层、CAM++及native MTP，与论文 Internal Qwen3.8-27B 不同，目录确有文件但未下载实测。公开 OSS 另报361任务 voice48.12%、text57.86%（小数reward、错误记零，100步预算），不是论文27B同条件结果。

## Evidence Ledger
| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 基座冻结、音频训练/单时序及MTP；0.43%分母不明 | method | §3.1–3.3 Table6 | 意译：固定权重不是混合轨迹不变 | source-verified |
| C2 | Clean40与All64语音计分、文本参考、KL、TTS偏差 | comparison | §4.1 Table1,10 §7.3；官方log | 意译：非正式voice OSWorld官方赛道，不能推断整数成功数 | source-verified |
| C3 | 24自然语音动作、median drift与5次 ASR audit | number | Tables2,5 §7.3 | 意译：局部动作，不是通用正确率 | source-verified |
| C4 | 两交互suite及70/70 latency，4次macOS、15步折叠 | result | Table3 §7.1–7.2 Figs2–4 | 意译：实机示例与批量成功率分开 | source-verified |
| C5 | 同1 GPU及跨硬件响应对照，TP8及Table11差异 | number | Table4 §4.3; Table11 | 意译：Compound硬件/overlap/MTP，cascade估算 | source-verified |
| C6 | 24步微推理组合不掉分，冻结前层，无持续学习验收 | scope | Table5 §4.4–4.5 | 意译：不声称长期能力保持 | source-verified |
| C7 | OSS与Internal不同，私有音频 trunk取消；另外的公开评测结果 | release | GitHub README 部署选项；HF model card 与 tree；RESULTS.md（核查2026-12-29） | 意译：目录可见但本次未运行，RUA仅拟议 | source-verified |

## Strengths & Weaknesses
同GPU no-MTP→MTP 证据比跨1→2 GPU的宣传倍数更干净；模型级 native 音频与不改权重的框架如 MiniSkydive 也不应混为一谈。实机交互响应很快但任务通过率仍中等；benchmark 使用合成语音子集、闭源 Skydive 报告不等于同配置复测。从 47.5% 的 Clean40 到39.06%的全64和 joint 对 CrossLink-only差异可见条件敏感。尤其公开 OSS 和论文内部模型不是同一个系统；开权重 OSS 值得单独复核，不能拿论文数字给它背书。冻结参数不是自演化后旧能力的行为证据，MTP 没有提升主实验任务得分。拟议触觉延伸未做机器人闭环实测。

## Mind Map
```mermaid
mindmap
  root((Skydive-Neo))
    Problem
      实时语音与桌面
      保留视觉能力
    Method
      Frozen VLM
      Audio CrossLink
      MTP + overlap
    Results
      延迟降低
      任务得分仍有缺口
      OSS与Internal分开
```

## Notes
对 CUA 研究值得区分架构级冻结、交互接口和分工、真实效果及生命周期验收。不要把该文写成历史技能跨任务保持证据。C1–C7 独立原文/相应官方发布页核对；非独立复现。
