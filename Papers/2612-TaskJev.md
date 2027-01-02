---
title: "TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents"
authors: ["Jingqiu Wu", "Lei Yao", "Yirui Zhou", "Lap-Pui Chau", "Yi Wang"]
institute: ["The Hong Kong Polytechnic University", "China Telecom Singapore Innovation Research Institute"]
date_publish: "2026-12-31"
venue: "arXiv preprint"
tags: [manipulation, embodied-reasoning, task-planning]
url: "https://arxiv.org/abs/2612.50648v1"
arxiv_id: "2612.50648"
doi:
cite_key: wu2026taskjev
code:
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2027-01-02"
---
## Summary
TaskJev 把“现在要不要打断低层策略”交给本地视频监视器，把子目标复核、失败重规划和整体验收留给 VLM。对照周期轮询，论文报告真机成功从 12/90 增至 19/90；更能单独归于流式缓存的优势是长历史下单次打分更快，而非成功率更高（C1、C10、C13、C15）。

## Problem & Motivation
抓取时物体滑落，机器人可能自己重新抓稳，也可能已经偏离目标。单帧的“不成功”无法区分这两种情况。每次判断都让规划器重读历史会阻塞执行，但等到下次周期检查又可能错过纠正时机。作者研究的是如何决定**何时把控制权交回规划器**，失败原因和修复方案仍需另行推理。

## Method
### 控制权如何切换
- VoLo 衍生的编排器先让 VLM 列出有序子目标。π0.5 根据当前目标与观测执行动作块；TaskJev 接收从该子目标开始计时的 RGB 历史，给出 Wait、Success、Failure 的概率，不直接输出机器人动作。Wait 继续，Success 暂停并交 VLM 复核是否移除当前目标，Failure 中断并请求重规划；目标列表清空还需 VLM 终检（§III-A/B，C1、C7）。
- 单次 Failure 排第一不等于触发。仿真预热 3 s 后按 1 Hz 检查，对同一个候选事件取最近两次概率的较小值，达到 0.8 才确认；式 (1) 还写有 k≥3。文中未将预热与检查编号的起算精确对齐，不推断首次可触发的绝对时刻（C2）。
- Fig. 6（p.7）上排的香蕉滑落后仍能恢复，后来茄子没抓住才触发失败干预，整回合最终仍失败。这个个例说明了状态切换，不给出“干预挽回了多少任务”的反事实。

### 历史如何保留
Qwen3.5-4B 为每个带时间戳的观测增量更新缓存：递归状态 S 存较早上下文，短卷积状态 C 和有界 K、V 保存近期细节。8192 tokens 只限制近期 KV。查询时复制临时状态，结合目标与当前时间，利用各候选表示、查询表示和语言模型对数概率特征，由 OmniJev MSO 头并行给出 logits 再归一化，不逐字生成解释（Fig. 2，C3）。

### 监督如何对齐干预
同一轨迹截取多个前缀，按 episode 隔离数据集。AgiBot IL 的人工接管时间提供“应打断”的代理标签；成功轨迹的中间时刻提供等待标签。若只知道未完成，则监督 p(F)+p(W)，不强迫模型在两者之间选边。RoboReward 将最高档映射为完成，其余为未完成；REASSEMBLE 以装配阶段对应语言子目标及其结果（§IV-A2）。三源合计 65,899/3,442/3,667 条训练/验证/测试查询，不是等量独立轨迹。继承 OmniJev 适配器与打分头，冻结基座及视觉编码器，先单训头再联合更新 LoRA（C4–C6）。

## Key Results
以下为 [v1 PDF](https://arxiv.org/pdf/2612.50648v1) 报告值，非独立复现。仿真七种配置共用 Qwen-3.8-Max 和 15 Hz 的 π0.5；Agent 是每隔至少 80 个控制步询问 VLM 的基线。下表三列顺序固定为 **Agent → TaskJev → 关闭流式缓存的 TaskJev**（C7–C10）。

| 评测与每配置规模 | 指标 | 周期 | 流式 | 无流式 |
|:--|:--|--:|--:|--:|
| RoboVoLo，12×20 | 全任务成功率 % | 24.17 | 28.75 | 29.58 |
| 同上 | 含部分得分 % | 42.34 | 50.02 | 50.00 |
| LIBERO-10，10×30 | 全任务成功率 % | 84.33 | 90.67 | 91.33 |
| RoboCerebra，10×30 | 含部分得分 % | 75.7 | 77.6 | 78.0 |

- **调用和时间不是同一分母**（C11–C12）。按上表三个环境的顺序，周期→流式在全部记录回合每仿真分钟的 VLM 调用为 7.22→5.31、14.55→7.84、7.80→3.25。各自完全成功回合的平均墙钟时间为 400.66→361.76、38.32→22.64、269.63→163.05 秒；LIBERO-10 无流式反而为 22.12 秒。前者不是账单，后者不含失败和重试成本。
- **缓存与判断质量分开看**（C13–C14）。同一采样视频流、单张 RTX 5090，长上下文流式/无流式峰值显存 12.41/15.89 GiB，单次打分约 0.18/1.99 秒。Fig. 5a、b 的横轴范围不同，不把两个终点当作同一秒的联合采样。另在 LIBERO-10 抽帧，人工标注成功及失败时间戳；TaskJev 帧级 AUROC 为 0.873/0.868，分别略低于 Robometer 的成功和 SAFE 的失败 AUROC（各 0.878）。排序质量不能代替固定阈值下的误停率和漏报率。
- **真机看原始计数**（C15–C16）。AgileX Piper 共用适配后的 π0.5 与同一 VLM，人工按预设终态标准看录像；每组每项 30 次。隔件取物、照样分类、追踪原居中水果的成功数分别从 5、4、3 变为 9、6、4。合并 13.33%→21.11%，绝对增加 7.78 个百分点；摘要的相对提升 58.3% 来自 (19−12)/12，并非多完成了 58.3% 的全部试次。两组仅对各自 12 和 19 个成功回合计算均值：墙钟 227.92→142.26 秒，VLM 调用 7.58→4.58 次/回合。

## Evidence Ledger
来源均为 [arXiv:2612.50648v1](https://arxiv.org/pdf/2612.50648v1)，按 PDF 页序定位。证据为表格数值或中文转述。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | TaskJev 预测等待、成功和失败；等待继续策略，成功停策略请 VLM 复核推进，失败请 VLM 重规划，子目标清空由 VLM 终检。 | causal-mechanism | p.3 §III-A | 等待保持执行；成功先复核；失败重规划；空队列终检。 | source-verified |
| C2 | 仿真 TaskJev 预热 3 s、1 Hz 检查，同一事件连续两次概率至少 0.8，公式另限 k≥3。 | benchmark-setting | p.3 §III-A Eq.1；p.4 §IV-B1 | m=2；k≥3；3 s，1 Hz，θ=0.8。 | source-verified |
| C3 | Qwen3.5-4B 用递归状态压缩旧帧，近期 KV 上限 8192 tokens，以缓存临时副本并行打分。 | causal-mechanism | p.3 Fig.2、§III-B；p.4 §IV-A1 | S、C、K、V 增量更新；近期 KV ≤8192；候选临时分支。 | source-verified |
| C4 | AgiBot IL 可用接管前一刻标失败、成功轨迹中途标等待、完成时标成功；二元未完成监督约束失败与等待概率之和。 | benchmark-setting | pp.3–4 §III-C、p.4 §IV-A2 | 接管前 F、过程中 W、完成 S；二元负例合并 F 与 W。 | source-verified |
| C5 | 三源按 episode 切分、使用多时间前缀，训练、验证、测试分别为 65899、3442、3667 条查询。 | number | p.4 Table I、§IV-A2 | AgiBot IL、RoboReward、REASSEMBLE；查询合计 73,008。 | source-verified |
| C6 | 冻结基座和视觉编码器，先训打分头 3 轮，再连同 LoRA 联训 2 轮。 | benchmark-setting | p.4 §IV-A3 | 打分头 3 epochs；适配器和打分头 2 epochs。 | source-verified |
| C7 | 七种仿真配置共用 Qwen-3.8-Max 和 15 Hz 的 π0.5；周期基线每隔至少 80 控制步查询。 | benchmark-setting | pp.4,6 §IV-B1 | 七配置共用规划及执行模型；周期对照间隔 ≥80 步。 | source-verified |
| C8 | 每配置 RoboVoLo 12×20、LIBERO-10 10×30、RoboCerebra 10×30 次。 | number | p.4 §IV-B1 | 每配置 240、300、300 个回合。 | source-verified |
| C9 | 周期基线→TaskJev：RoboVoLo 完成率 24.17→28.75%、含部分分 42.34→50.02%；LIBERO-10 完成率 84.33→90.67%；RoboCerebra 含部分分 75.7→77.6%。 | comparison | p.5 Table II；p.6 §IV-B2–3 | Agent→Proposed：24.17→28.75，42.34→50.02；84.33→90.67；75.7→77.6。 | source-verified |
| C10 | 关闭流式缓存后，RoboVoLo、LIBERO-10 完成率及 RoboCerebra 含部分分分别为 29.58%、91.33%、78.0%，均略高于流式。 | comparison | p.5 Table II；p.6 §IV-B3 | 关闭缓存→流式：29.58→28.75，91.33→90.67，78.0→77.6。 | source-verified |
| C11 | 按三套仿真顺序，周期→TaskJev 的全部记录回合每仿真分钟 VLM 调用为 7.22→5.31、14.55→7.84、7.80→3.25。 | comparison | p.5 Table II；p.6 §IV-B2–3 | 全部记录回合；7.22/14.55/7.80 对 5.31/7.84/3.25。 | source-verified |
| C12 | 按三套仿真顺序，仅完全成功回合的平均墙钟秒数周期→TaskJev 为 400.66→361.76、38.32→22.64、269.63→163.05；LIBERO-10 无流式为 22.12。 | comparison | p.5 Table II；p.6 §IV-B2–3 | 成功集：400.66/38.32/269.63 对 361.76/22.64/163.05；22.12。 | source-verified |
| C13 | 单张 RTX 5090 同一抽样视频流，流式与非流式长上下文峰值显存分别 12.41、15.89 GiB，打分延迟约 0.18、1.99 s。 | comparison | p.5 Fig.5a–b；p.6 §IV-B3 | 两图横轴上限不同，非固定同一时长的逐点差。流式/非流式：12.41/15.89 GiB；0.18/1.99 s。 | source-verified |
| C14 | LIBERO-10 人工标注成功和失败时刻，TaskJev 帧级 AUROC 分别 0.873、0.868，专项参照 Robometer 成功、SAFE 失败均为 0.878。 | comparison | p.5 Fig.5c–d；p.6 §IV-B3 | 抽帧和人工时间戳；0.873 对 0.878，0.868 对 0.878。 | source-verified |
| C15 | AgileX Piper 同规划器和适配策略，每配置三任务各 30 次，人工按录像终态判定，周期→TaskJev 为 5→9、4→6、3→4 次成功，合计 12/90→19/90。 | benchmark-setting | p.6 §IV-C；p.7 Table III | 录像人工终态验收；5+4+3=12，9+6+4=19，分母均 90。 | source-verified |
| C16 | 真机仅完全成功回合的平均墙钟时间周期→TaskJev 为 227.92→142.26 s，平均每回合 VLM 调用为 7.58→4.58。 | comparison | p.6 §IV-C2–3；p.7 Table III | 成功集均值：227.92/142.26 秒；7.58/4.58 次。 | source-verified |

## Strengths & Weaknesses
**值得借鉴的设计**：二元负样本可以教会模型“还没完成”，却不含“该不该中断”的信息。把两类概率合并，避免将所有未完成帧错教成失败。用相同规划器、策略和无缓存对照，也让读者有机会把监视器整体收益和缓存开销拆开。

**证据边界**：
1. 人工接管标的是操作者选择干预的时刻，不是证明策略已不可能自行恢复。接管偏好、策略能力和容错预算一变，标签含义可能漂移。只看终态成功也无法定位过早干预。
2. 周期基线和 TaskJev 同时改变判断器、采样节奏和触发逻辑。要判断收益是否来自更准确的三态识别，需要补同频率、同确认规则、同观测预算的比较，并将训练数据差异单独控制。关闭缓存后多个分数反而略升；不能把系统提升都归于记忆压缩，也不能用差距小直接宣称统计等效。
3. 成功样本构成不同，尤其最慢的水果任务在两组成功集中占比不同。不能把成功集的均值变化解释为同一轨迹节省的时间。真机只有三项任务，未见按任务配对的单次结果、盲评一致性或显著性检验；七次净增不等于确认七条既有失败被挽救。
4. 输出的是控制信号，不解释失败原因。局部 Success 仍需复核，不能拿来替代整体验收，更不证明跨任务技能保持、在线自演化或“验证普遍比执行容易”。

## Mind Map
```mermaid
mindmap
  root((TaskJev))
    Problem
      周期轮询阻塞
      未完成不一定该中断
    Method
      时间戳视频前缀
        递归历史与近期缓存
        并行三态打分
      接管时刻与二元弱标签
      连续确认
        等待继续执行
        成功复核
        失败重规划
    Results
      仿真调用按仿真分钟计
      无缓存部分任务得分略高
      真机成功 12 到 19
      真机耗时仅计成功集
```

## Notes
与 [[Papers/2610-OpenRUA]]、[[Papers/2612-PodeRUA]] 对读：策略能写出重试程序，与监视器能判断何时值得继续重试，是两个问题。下一步可在可恢复的仿真快照处分叉，同一前缀分别让原策略再执行一个固定预算或立即重规划；比较终态成功、额外耗时、误中断和漏中断，再测试换低层策略后阈值是否仍有效。这是针对接管标签偏差的实验建议，不是本文已完成的验证。
