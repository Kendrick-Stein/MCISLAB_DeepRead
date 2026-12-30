---
title: "Real-Time Computer Use Agents with Asymmetric Self-Play"
authors: ["Rongjie Huang", "Ao Qu", "Kaichen Zhou", "Paul Pu Liang"]
institute: ["Massachusetts Institute of Technology"]
date_publish: "2026-12-25"
venue: "arXiv"
tags: [computer-use, agentic-RL]
url: "https://arxiv.org/abs/2612.41976v1"
arxiv_id: "2612.41976"
doi:
cite_key: huang2026real
code:
rating: 5
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-30"
---
## Summary

SpeedCUA 将面向动态环境的 CUA 拆成低延迟的 4B 执行器和高能力的 27B 监督器：常规执行与后台规划、纠错并行，任务完成审查和接管仍然阻塞；通过共享环境奖励、交替冻结并训练两种策略，使分工本身成为可学习对象。论文的价值主要在于用任务得分与墙钟时间共同评价 CUA，而不是单纯提高静态任务成功率。其相对同级专用模型的竞争力值得关注，但实时基准上明显落后于 Skydive，不能笼统称为实时 CUA 的 SOTA。

## Problem & Motivation

- 在普通离线 GUI 基准中，一次决策耗时几秒往往不改变环境；在游戏、抢票、实时网页工作流中，环境却不会为模型暂停。过时的观察对应的操作可能已没有用，原本正确的计划也可能错过机会。
- 小模型推理快，但长程规划、复杂操作与错误恢复不足；大模型每一步都参与则会阻塞。作者关注的是如何让两类模型以不同频率协作，而不仅是调用形式上的多智能体。
- 另一个问题是两个策略各自独立训练时未必学会利用对方；作者以联合轨迹作为训练经验，在冻结另一角色的条件下交替更新两者。
- 研究问题可理解为：怎样在动态环境里兼顾决策质量和响应期限？这里的时间敏感性与跨任务经验迁移是两个不同问题。

## Method

### 1. 不对称执行与监督

- 4B executor：以 Qwen3.5-4B 初始化，用 GUI、任务控制与 Python/Bash 工具改变环境。代码执行返回退出状态、stdout、stderr 与新观察。上下文滑窗最多保留四张过去观察，旧观察图像移除而文本动作历史保留（§3.1、Appendix A）。
- 27B supervisor：以 Qwen3.8-27B 初始化，依据任务、动作历史、视觉观察及工具反馈输出 status/reason/advice/checks 四个字段。最多接收六张内容去重后的截图，即当前观察及执行器最近窗口最多五张图。checks 将要求与验证依据对应，但其判断仍是模型输出，不等于外部程序 evaluator。
- 每个决策时刻执行器以任务目标、交互历史和当时已经到达的监督信息为条件选择行动（Eq. 1）。监督结果在执行器决策边界合入，最多一个后台监督请求在途，并非两个模型同时写入桌面。

| 控制模式 | 是否阻塞执行器 | 功能 |
|:--|:--|:--|
| plan | 否 | 开始任务后后台提出建议，执行器可先行动 |
| watch | 否 | 判断进度；ok 继续，intervene 纠错，complete 提议完成 |
| review | 是 | 在完成声明或 watch 提议完成后暂停执行器，针对当前状态审查，接受或退回修复 |
| takeover | 是 | 执行权转交 27B，后续 handback 带新截图及操作反馈 |
| verify | 可选；所述配置关闭 | 额外验证模式，不应当作实验中启用的功能 |

Appendix B.3 具体给出连续六次 intervene 后接管、接管最多八个决策步的规则。计划/监控异步，而最终审查、困难任务接管串行；不应表述为“所有步骤均无等待”。在任务难度高或频繁接管时，监督等待仍可能成为瓶颈。

### 2. Asymmetric Collaborative Self-Play RL

1. 生成器构建任务初始/目标状态，判别器撰写程序化完成评分，经过 LLM 多数投票及 agent 试跑筛选可验证训练任务。两角色通过各自 prompt 采样合作轨迹。SFT 的共用 GUI 轨迹 6k，另有 4B 角色 8.1k、27B 角色 10k；后两者来自同一 Qwen3.8-27B SFT teacher 分别担任两角色的成功合作轨迹（§3.2，Appendix B.1）。因此并非直接从无教师数据的模型开始。
2. 先锁定 4B 参数，采集联合轨迹并训练 27B；再锁定**更新后的** 27B，以新配对重新采集联合轨迹并训练 4B。下一轮再循环（Algorithm 1）。
3. 程序终态评价为 S(τ)∈[0,1]，允许部分得分。两模型共享 R(τ)=S(τ)[1+λ(1−N(τ)/H)]，N 是环境动作数、H 是步数预算；λ=0 时取消步数奖励。因为 S=0 时奖励为零，纯粹减少步数不能奖励完全失败，但部分成功与速度仍存在权衡。它实际优化的是步数代理，并非直接优化真实 wall-clock time。
4. 同任务 rollout 的优势为组内奖励减均值，不除以标准差；同条轨迹的监督 token 继承同一任务级 advantage，使用 PPO 式 clip 目标，只更新当轮活动角色（Eq. 4–6）。
5. 使用两轮 self-play，每轮监督器/执行器各 50 次更新；每批 32 任务、每任务 8 rollouts，λ=1、H=150、clip=0.2、RL 学习率 1e-6。SFT 两个 epoch，学习率由 1e-5 cosine 衰减至 1e-6（§4.1）。这是训练期参数协同适应，不是冻结基模的部署期 lifelong skill evolution。

### 3. 与 CUA 研究路线的关系

Agent S2 和 CoAct-1 也做角色分工，后者在 GUI 与代码执行之间委派任务；SpeedCUA 强调不阻塞执行器的规划/监控及双角色交替学习。SWIRL 等工作已有 planner/executor 交替训练思路，Fast-in-Slow、HiRT、AgileThinker 与 Latent Bridge 等亦有异频快慢系统，故不宜把快慢模型分工作为绝对首次创新。较明确的组合贡献是面向 real-time desktop CUA 的异步执行 harness、接管/审查和联合 RL（§2）。

## Key Results

### 桌面：同一 protocol 下的得分—时间权衡

§4.1、§4.2、Appendix B.2/C：cua-speedrun 用 OSWorld-Verified 的 50 项子集与 OSWorld 2.0 June52 的 52 项子集，不是完整 benchmark。预算分别 50 决策/1500s、500 决策/39600s。所有开权重模型以 vLLM 服务，桌面分辨率 1920×1080；SpeedCUA 与两个单模型控制均用每活跃任务四张 NVIDIA H20，SpeedCUA 两模型各一组 TP2，API 模型为托管服务。温度标称 0.01、top-p 0.9；4B/27B context 上限 65536/131072，输出上限 8192/1536（后者指结构化监督回复）。时间从指令下发算至结束或 timeout，包括模型推理、环境交互，不包括环境 provisioning、任务 setup、agent 初始化和最终 benchmark verification。这里是 task score（含部分评分），不能当作完整 OSWorld 的二元 success rate；同名 GPU 数不是等 FLOPs、等 token 或等真实美元费用。

| Table 2 模型 | OSWorld-Verified score | 时间(s) | OSWorld 2.0 score | 时间(s) |
|:--|--:|--:|--:|--:|
| Qwen3.8-27B | 59.6% | 258.9 | 25.0% | 3954.8 |
| Claude Sonnet 5 | 85.6% | 695.9 | 34.0% | 4900.8 |
| GPT-5.6 Luna | 77.6% | 288.4 | 15.9% | 1166.6 |
| Kimi K3 | 79.6% | 260.7 | 33.5% | 5803.9 |
| UI-TARS-1.5-7B | 31.1% | 214.3 | 0.2% | 2601.1 |
| OpenCUA-32B | 43.6% | 129.5 | 2.4% | 1977.9 |
| EvoCUA-32B | 61.6% | 150.9 | 4.0% | 2612.4 |
| GUI-Owl-1.5-32B-Instruct | 57.6% | 149.4 | 2.7% | 3117.1 |
| 4B executor only | 37.1% | 223.7 | 3.2% | 1353.7 |
| 27B operator only | 62.6% | 313.0 | 28.6% | 4301.8 |
| SpeedCUA | **65.6%** | **146.2** | **26.5%** | **2568.5** |

- OSWorld-Verified 较本工作 27B operator only 提升 3 pp 且快约 2.14×；较 EvoCUA-32B 提升 4 pp、仅快约 1.03×。OpenCUA-32B 更快但得分低；更强闭源模型得分高。不能把 2.14× 写成较所有基线的速度提升。
- OSWorld 2.0 较 27B operator only 快约 1.67×，但得分反而少 2.1 pp；较 4B-only 得分提高 23.3 pp，时间也明显增加。GPT-5.6 Luna 更快但得分低。收益是具体 Pareto 位置，而非速度和精度全面占优。
- Windows Agent Arena（Table 3）：63.8%/266.5s 对 27B-only 63.9%/311.8s，近似保持平均得分并减少时间约 14.5%；EvoCUA-32B 为 59.8%/365.0s。这是跨平台平均表现，不等同逐任务能力保持；文中未报告完整跨平台任务清单、逐任务配对与置信区间。

### 实时：墙钟真实推进

Realtime-Bench public@1.0 的 12 web/8 game 共 20 项，Wall Clock 下模型推理期间环境继续演进。§4.2 称三次独立运行使用相同标称观察频率、时限与 seed；Appendix C 补充 variants 的 action permissions/observation rate/time limits 一致。但这不能证明所有 API/streaming 系统具有相同内在延迟、动作表达能力或服务计算资源。Table C2 所列任务成功率均为 0 或 100，未披露每次运行轨迹及方差；不能从表推断统计显著性。

| Table 4 / C1 模型 | Web | Game | Overall |
|:--|--:|--:|--:|
| SpeedCUA | 41.7% | 25.0% | 35.0% |
| OpenAI Skydive | 91.7% | 87.5% | 90.0% |
| 4B executor only | 8.3% | 37.5% | 20.0% |
| 27B operator only | 33.3% | 12.5% | 25.0% |
| SFT pair | 25.0% | 25.0% | 25.0% |
| GPT-6.1 Sol / Qwen3.8-27B（Table 4） | 0% | 12.5% | 5.0% |
| Claude Sonnet 5 / UI-TARS / OpenCUA / EvoCUA / GUI-Owl（Table 4） | 0% | 0% | 0% |

SpeedCUA 在该子集相当于 5/12 web、2/8 game；35% 整体相对 4B-only 提高 15 pp、相对 27B-only 和 SFT pair 各提高 10 pp。4B-only 的游戏得分高于完整系统，说明加入监督未必改善所有高频任务。更关键：**Skydive 的 90% 明显高于 SpeedCUA 35%**，原文 §1 关于超过最强基线、§4.2 关于能够完成所有评估基线均无法解决的任务的宽泛说法与 Table 4/Appendix C2 矛盾：逐项核对 Table C2，SpeedCUA 成功的七项任务全部也是 Skydive 成功的任务。严谨结论应以表格为准：超过所列多种 step-based/非流式比较对象，不超过 Skydive。

### 训练与运行消融（Table 5，score % / time s）

| Variant | OSWorld-Verified | OSWorld 2.0 |
|:--|:--|:--|
| 完整 SpeedCUA | 65.6 / 146.2 | 26.5 / 2568.5 |
| SFT only | 61.0 / 170.5 | 15.5 / 3052.9 |
| 仅 27B RL | 64.6 / 153.9 | 19.3 / 2678.1 |
| 仅 4B RL | 62.0 / 139.4 | 17.0 / 2887.6 |
| 无 step bonus λ=0 | 65.8 / 165.3 | 26.0 / 2952.9 |
| 无 corrective guidance | 58.3 / 142.2 | 18.8 / 2764.3 |
| 无 completion review | 63.8 / 138.6 | 24.6 / 2439.1 |
| 无 takeover | 61.5 / 132.1 | 17.9 / 2343.7 |

- 双角色训练对 OSWorld 2.0 的增益比 OSWorld-Verified 更显著；仅 4B RL 在后者更快但分数较低，完整系统不代表所有指标都最佳。不能单凭该表声称统一训练算力条件，文中没有明确等总更新/FLOPs 的充分核验。
- 取消步数奖励后，Verified 得分略升 0.2 pp，但时间增加约 13.1%；2.0 得分降 0.5 pp、时间增加约 15.0%。这支持速度代理的效用，但不证明直接优化延迟最优。
- 审查/接管可提高得分却增加等待；取消接管对 2.0 的降幅为 8.6 pp，不能据此推定任何环境都必须使用接管。取消纠错使 Verified 降 7.3 pp、2.0 降 7.7 pp。
- Fig. 4 的游戏个案中，同一 14s 片段 SpeedCUA 约每 2s 一次行动（七次），大模型 GPT-5.6 Luna 一次行动。SpeedCUA 120s 完成、Luna 300s timeout。Fig. 5 的桌面个案双方均 100/100：339.8s 对 1069.7s；4B 先 19 步（七步与监督重叠），27B 接管五步，单 27B 用 53 步。接管耗时 189.1s，最终暂停审查 31.6s：优势同时来自减少动作路径与并行，不可仅归因于模型大小。Fig. 9/10 的实时网页及游戏属于示例，不能外推总体延迟分布。
- 正文 §4.4 称附录 C 有异步 scheduling 与 co-adaptation 额外消融协议，但实际 C 只有实验设置、实时 baseline 比较和逐任务 breakdown，未见控制同一模型对、训练预算和动作空间的同步/异步直接对照，也未见交叉冻结配对的独立协同适应分析；因此不能从当前文档量化异步机制本身的独立因果增益。

## Evidence Ledger

> 2026-12-30 已独立逐项核对 v1 PDF；source-verified 仅表示原文、数值及限定口径一致，不代表独立复现。转述为主，不复制长段原文。主来源：[arXiv v1 PDF](https://arxiv.org/pdf/2612.41976v1)。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 4B/27B 分别以 Qwen3.5-4B/Qwen3.8-27B 初始化；执行器保留 GUI 与 Python/Bash action；plan/watch 非阻塞，review/takeover 阻塞，verify 配置关闭；6 次连续 intervene 触发最多 8 步接管。 | mechanism | PDF pp.3–4 §3.1, Table 1; p.5 §4.1; p.11 Appendix A Table A1; pp.12–13 Appendix B.3 Fig.6 | 转述：监督与动作可重叠，但审查及接管暂停执行器；有显式触发规则。 | source-verified |
| C2 | RL 共享终态评分乘以步数奖励；训练交替冻结双方并用最新配对重新采样，K=2，每轮每角色50更新，B=32、n=8、H=150、λ=1；训练期更新模型参数。 | mechanism/training | PDF pp.4–5 §3.3 Eq.3–6 Algorithm 1, §4.1 | 转述：动作数是速度代理；每轮先监督器后执行器。 | source-verified |
| C3 | 桌面 50/52 项子集，50/500 决策、1500/39600s 预算；四 H20 对比两单模型控制；时间不含初始化、终态外部验证，不能当作等美元支出。 | comparability | PDF pp.5–6 §4.1; p.11 Appendix B.2; p.13 Appendix C experimental setup | 转述：共同接口、时间定义、子集预算及部署配置；API 托管不同。 | source-verified |
| C4 | OSWorld-Verified 65.6/146.2 对 27B-only 62.6/313.0；OSWorld 2.0 26.5/2568.5 对 28.6/4301.8；分别约 2.14×、1.67× 加速，但后者分数下降 2.1 pp。 | numerical/boundary | PDF p.6 Table 2, §4.2, Fig.3; p.14 Fig.7 | 转述：桌面 score/time，不能称全面超过 27B。 | source-verified |
| C5 | Windows Agent Arena 63.8/266.5 对 27B-only 63.9/311.8；是平均分近似保持而非逐任务保持。 | numerical/cross-platform | PDF pp.6–7 §4.2, Table 3 | 转述：平均耗时下降约 14.5%，平均分略低。 | source-verified |
| C6 | Realtime-Bench 20 项 public@1.0、三次运行同标称条件；35%（web41.7/game25）低于 Skydive 90%（91.7/87.5），而且 Table C2 的 SpeedCUA 七项成功全部也是 Skydive 成功的任务，故不支持正文所谓基线无法解决的任务；4B-only game37.5% 高于完整系统25%。 | numerical/comparability/counterexample | PDF pp.6–8 Table 4, §4.2; pp.11,13–14 Appendix B.1, C Tables C1/C2 | 转述：同 benchmark public release 内比较；正文宽泛 superiority 叙述受表格反例限制。 | source-verified |
| C7 | Table 5 完整 RL 相对 SFT 的 Verified/2.0 分数增益 4.6/11.0 pp；无步数奖励时间增加 13.1%/15.0%；去接管 2.0 降 8.6 pp。 | numerical/ablation | PDF p.8 §4.4 Table 5 | 转述：训练与组件带来不同得分—时间权衡。 | source-verified |
| C8 | 100/100 桌面个案 339.8s vs1069.7s；4B 19 步、27B 接管5步、单27B 53步；接管189.1s、审查31.6s。 | numerical/case mechanism | PDF pp.7–8 Fig.5, §4.3 | 转述：轨迹缩短与快慢分工共同解释个案，不代表总体因果。 | source-verified |
| C9 | 主文称附录有异步调度/co-adaptation 消融，但实际附录 C 只列实验设置、实时基线与任务 breakdown，未报告隔离异步/同步在匹配资源下的直接对照。 | evidence gap | PDF p.8 §4.4, pp.13–14 Appendix C.1–C.2 | 转述：不能从提供的消融拆出独立异步增益或长期 co-adaptation。 | source-verified |

## Strengths & Weaknesses

### Strengths

- 关注 CUA 在动态环境中的实用性、及时性，把静态任务得分与完成时间联系起来，并披露同级组件对照、不同预算和时间定义。
- 不对称监督有明确执行边界，允许正常动作期间继续推进；同时给出接管/阻塞审查与其成本的个案，揭示实际部署并非无阻塞。
- 不仅 hand-crafted prompts，也通过两种角色共同采样、轮换训练，让合作能力成为训练目标；共享程序终态奖励缓解纯 LLM 评判的不稳定性。
- 相较极大模型，4B+27B 组合的桌面 score-time trade-off 有吸引力；在同级专用 CUA 中竞争力显著，实时评测还提供了与 streaming 系统的差距。

### Weaknesses

- **不应混淆迭代训练与在线自演化。** 参数交替更新两轮后评测，没有保留部署期技能、长期回归、多批次 held-out task 或 pass→fail 测量。对用户自己的第三个工作，不能视为已解决冻结基模后的可复用技能维护。
- Benchmark 仅用指定的 speedrun 子集，Realtime-Bench 仅 public20；设备分配相同不等于每任务 FLOPs、总 token 成本及 API 费用相同，没有足够的完整成本曲线、显著性或失败/成功任务分开延迟分布。
- Step bonus 减少动作数，不直接约束危险动作、延迟尾部或随环境变迁导致的过时指导；同一动作数的 GUI、代码与接管可能耗时差距很大，stop early 可能产生偏好。
- 监督器审查属于系统内部模型判断，而程序 evaluator 用于训练及 benchmark 最终得分。前者的 false acceptance / false rejection、校验覆盖率、过时证据等没有独立验证实验。当前实现也不能等同 IRA 式交互环境验证。
- 关键反例：Skydive 90% vs SpeedCUA 35%，且 4B-only 游戏高于整套系统。不同类型动态任务可能需要不同监督频率；应避免以抽象“多模型更强”鼓吹普适性。
- 附录 C 未见主文所暗示的直接异步调度/协同适应对照（Appendix D 额外给出运行时间线个案，不是受控同步/异步对照）；异步指导可能延迟到达并与当前状态不一致，未系统评估 freshness、纠错迟滞、取消/更新请求、竞态以及中断后恢复。
- 该版本 PDF 的正文、附录与可点击 URL 中未发现作者发布 SpeedCUA 实现、权重、训练数据或可运行日志的官方链接；仅确认 arXiv 全文及基模型链接，故不标记代码已开放，更不声称独立复现。

## Mind Map

```mermaid
mindmap
  root((SpeedCUA))
    Problem
      动态环境继续演进
      大模型推理延迟
      小模型规划恢复不足
    Method
      4B 执行器
        GUI 与代码动作
      27B 监督器
        异步规划监控
        阻塞审查接管
      Collaborative Self-Play RL
        角色 SFT
        交替冻结与更新
        共享终态与步数奖励
    Results
      桌面 speedrun
        Verified 65.6 与 146.2s
        OSWorld 2.0 速度得分权衡
      Realtime-Bench
        SpeedCUA 35
        Skydive 90
      Limitations
        无长期能力保持证明
        未隔离异步因果增益
```

## Notes

**对持续运行 CUA 的启发（研究判断，不是本论文结果）**：一个真正长期运行的 CUA 可以把快执行器用于已验证技能、小模型可完成的局部任务，把慢模型用于技能提炼、回归检测、失败归因与必要接管。与训练期协作相比，冻结模型下的经验提炼与验证仍是另一类待研究问题，验证是否更容易应在明确的任务和成本设定下测量。在评测上加入 (a) 固定资源下的同步/异步控制和 no-supervision 版本；(b) 每次技能修改前后同任务 pass→fail/fail→pass、held-out 变体、持久保持；(c) wall-clock、token、介入次数、审核准确率、误接管损失。明确区分能更快行动和能从经历中持续迁移能力，避免用同一个平均分混淆两种目标。

**来源**：[arXiv v1 metadata](https://arxiv.org/abs/2612.41976v1)；[PDF v1](https://arxiv.org/pdf/2612.41976v1)；[HTML v1](https://arxiv.org/html/2612.41976v1)。作者、机构和时间分别来自 arXiv metadata 与 PDF p.1；没有据此认定会议录用。基模型链接见原文参考文献 [19–20]，分别为 [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) 与 [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)，不是 SpeedCUA 发布制品。本笔记为论文全篇解读，没有执行模型、复现实验或对论文提交任何外部修改。
