---
title: Embodied AI Survey
tags: [survey, VLA, manipulation, navigation, embodied-ai, robotics, embodied-reasoning, mobile-manipulation]
date_updated: "2027-01-02"
year_range: 2022-2026
papers_analyzed: 202
keywords: [embodied ai, robot learning, manipulation, embodied reasoning, spatial reasoning, mobile manipulation, language-conditioned, instruction following, 3d scene, scene graph, slam, spatial memory, 3d reconstruction, real-to-sim, sim-to-real, agentic manipulation, agentic robot, robotic arm, robot arm, gui manipulation, physical gui, robotic computer use]
domain_map: EmbodiedAI
---

> 2026-07-20 起，本 survey 整合了原 Embodied-Reasoning-Survey（18 篇，专题一）与原 LanguageConditioned-MobileManipulation-Survey（24 篇，专题二），作为 EmbodiedAI 方向的统一沉淀文档（VLA-Survey / VLN-Survey 因体量与独立性保持单列）。原文见 git history。

## Overview

机械臂和 GUI 的数字—物理闭环见[[#专题三：机械臂闭环与数字—物理交互]]。通用 Agent 通过机器人接口执行任务的文献由 [[Topics/RobotUseAgents-Survey]] 单独维护。

Embodied AI 是指让 AI 系统在物理或仿真环境中执行感知、决策、行动闭环的研究领域。核心是让 AI 从"理解"走向"操作"——不仅识别图像和文本，还能在 3D 世界中导航、操作物体、与人协作。这一方向处于 Vision-Language Model、Robot Learning、Reinforcement Learning、Control Theory 与 Human-Robot Interaction 的交叉地带，直接关系到家庭服务机器人、工业自动化、自动驾驶、仓储物流、辅助照护等多个真实应用场景。

**核心范式演进**：2023-2026 年，Embodied AI 经历了从"专用技能学习"到"通用 foundation model"的重大转型：

1. **Foundation Model 范式崛起（2023）**：Google DeepMind 发布 RT-2，首次证明 VLM 的 web-scale knowledge 可以直接迁移到 robot policy，开创 VLA（Vision-Language-Action）范式。同年 RT-X 发布，建立最大规模 cross-embodiment dataset（22 robots, 1M+ episodes）。

2. **开源生态成型（2024）**：OpenVLA 作为首个开源 VLA 模型发布，基于 Open X-Embodiment dataset 训练，性能媲美 RT-2-X。Diffusion Policy 被广泛采用，成为 action generation 的主流方法之一。

3. **能力边界拓展（2025-2026）**：研究从单一 manipulation 向 multi-agent、multi-view、long-horizon 场景扩展。安全与部署问题开始被系统性关注（VLA Safety Survey）。VLM→VLA 迁移的 data alignment 问题被深入分析（EmbodiedMidtrain）。

4. **数据引擎与 world model 角色分化（2026）**：human/手持视频数据引擎给出 data scaling 直接证据（[[Papers/2607-EgoSteer|EgoSteer]] 9.6K 小时 egocentric、[[Papers/2607-XiaomiRobotics1|Xiaomi-Robotics-1]] 100K+ 小时 UMI）；[[Papers/2607-HiFiUMI|HiFi-UMI]] 进一步把高保真 UMI 从 pre-training 辅助源推进到无需 target-task real-robot teleoperation 的 post-training 数据源。world model 则分化为 policy（WAM）、数据引擎、policy evaluator 三种角色（详见路线 3、7）。

5. **模态轴与鲁棒性轴同时打开（2026-08）**：触觉从"额外传感器"上升为 VLA 的一条建模轴——[[Papers/2607-N0VTLA|N0-VTLA]] 把触觉做成预测目标、[[Papers/2607-N0TWAM|N0-TWAM]] 把触觉做成世界模型的一路专家；但两篇姊妹作的消融彼此相左，预测式触觉与反应式触觉谁承担主要收益尚未定论（路线 9）。同期 [[Papers/2608-GSRParaVLA|GSR / ParaVLA]] 把"指令改写就崩"从数据覆盖问题重述为**模型内部的信息路由问题**——任务语义在语言主干里保留完好，失效发生在动作策略对 joint vision-language 编码引入的漂移过度敏感（路线 1）。

6. **归因方式本身成为研究对象（2026-08）**：当"多喂一路输入 / 多预测一种未来"成为通行加法，增益归属开始被单独测量。[[Papers/2608-VLAProprioception|VLAProprioception]] 用 slot-matched 对照把"时序内容"与"多出来的条件容量"分开，[[Papers/2608-WorldExam|WorldExam]] 用"只给触发、把该发生的反应留空"的构造把"按指令执行"与"推断后果"分开，并在 20 个视频世界模型上显示视觉质量与其余能力层解耦。两者对象不同，做的却是同一件事——把被总分掩盖的混淆变量拆成可测量的对照（路线 1、3，Open Problem 11）。

7. **world model 从推理期部件退回训练期信号（2026-08）**：WAM 路线最大的部署阻力是每出一个 action chunk 就要跑一次视频去噪。[[Papers/2608-WorldTokens|World Tokens]]、[[Papers/2608-JEPAWAM|JEPA-WAM]] 与 [[Papers/2608-MobileWAM|MobileWAM]] 走同一条替代路线——world modeling 的梯度只在训练期塑造 policy 消费的表征，未来分支在部署时整体移除，推理开销退回到不含未来分支的水平（61.85 ms/chunk 在 π0.5 的 1.1× 以内；85 ms 对 ABot-M0 的 125 ms；938 ms 对同类 WAM 的 4950/8126 ms）。三者的消融同时给出一个更硬的读数：收益取决于监督如何接进主干（是否排他路由、目标是否保留空间对应、从哪些层取信号、承载递归的模块多宽），接口设计错了就是负收益（路线 3，Open Problem 11）。

8. **接口成为独立于模型能力的竞争维度（2026-08）**：同一批能力可以挂在不同接口上，而接口选择正在产生比模型规模更大的性能差。动作侧，[[Papers/2608-GalaxeaG05|Galaxea G0.5]] 用跨本体 RVQ 把 27 维统一动作空间离散成与语言共享词表的 token、[[Papers/2608-Hydra0|Hydra-0]] 把动作写成图像平面上的稀疏点轨迹、[[Papers/2608-DreamXPhi|DreamX-Phi]] 按注意力头分组注入每臂 SE(3) 相对变换，与既有的 optical flow（FlowWAM）、3D point flow（PointWorld）构成五种互不兼容的取法。语义侧，指令可以走冻结文本编码器（GSR）、只读工具链注入（In-Context VLA）或检索来的示范前缀（[[Papers/2608-StellaVLA|StellaVLA]]），而 G0.5 反向主张连推理带动作都收进同一条自回归流。闭环治理侧，[[Papers/2608-Zetta|Zetta]] 与 [[Papers/2608-HyMeS|HyMeS]] 把 VLA 权重整体冻结、把可靠性逻辑挪到 harness 的代码空间（路线 6、8）。这些取法之间基本没有交叉实验（路线 3、Open Problem 6）。执行通道是另一条尚未被这五种动作表示覆盖的接口：联合预训练后的分开评测、软件包裹上 GUI 与文本 API 的小差距、以及外部视觉加真触屏，测到的不是同一件事。同一批目标、同一官方评测器下，数字完成数换成仿真机械臂与外设后也不保留，但观察和动作是一起换的（路线 1，Datasets）。

9. **判定者与评测口径本身进入评测范围（2026-09）**：被测对象从策略与世界模型继续上移到"谁来判定成功"以及"分数在什么口径下产生"。[[Papers/2609-FailBench|FailBench]] 把 14 个来源的 2,197 段操作视频统一成"这次操作是否成功"这一个判定任务，最好的通用模型只有 0.77 macro balanced accuracy，而五个专门训练的失败检测器全部低于各自的基座模型（最大差 −0.088）；[[Papers/2609-DroneCATS|DroneCATS]] 把"宣布任务完成"当成一项独立测量的能力，小模型能飞到目标却不会宣布、前沿模型在 0.20–0.39 的距离比上过早宣布。口径侧的碎片化同时发生：[[Papers/2609-LatentInterfaceTraining|LIT]] 记录 LIBERO-Plus 需要设置 `LIBERO_PLUS_FIX_LANG` 才可比、其 Overall 为七轴非加权均值（按实例加权低约 2pp），[[Papers/2609-PhysBrain15|PhysBrain 1.5]] 用自研 micro-F1 重跑 28 个 benchmark 建立了第二套互不兼容的口径，[[Papers/2609-OpenWAM|OpenWAM]] 同一篇论文里 Avg 一列在两个基准上加权、在另两个上不加权且未声明。数字的可排序性因此不再是默认属性，须与协议一同引用（路线 3、Datasets & Benchmarks、Open Problem 14）。
10. **执行期闭环从"失败后切出"分化为四个介入点（2026-09/10）**：路线 6 的 RobustExec / Zetta 在 chunk 级判定失败并切出 policy，2026-09 的三篇把介入点移到了三处新位置——[[Papers/2609-VLAFeedback|VLA-Feedback]] 在去噪最后一步消费最新观测（动态任务 27.5% → 85.0%，静态持平），[[Papers/2609-CommitFlow|CommitFlow]] 在阶段转换处核验语义承诺（π0.5 在 RoboTwin 2.0 Avg.10 53.2 → 75.9），[[Papers/2609-SelfCompVLA|SelfComp-VLA]] 在动力学层用执行残差在线更新 LoRA（RoboStress 49.1 → 56.6，而直接用残差修正动作只得 23.6）；[[Papers/2609-VLAScope|VLAScope]] 则在介入之前做滚动风险预测（第 60 步 ROC-AUC 0.8497，但偏移类型是闭集）。四处全部冻结 base policy，全部缺少互比与平凡规则对照。同一时期 harness 自演化到达真机（[[Papers/2610-PhysEvo|PhysEvo]]，无权重更新，PiPER 五任务 84.00%，评分无噪声底），WAM 作为 policy 的上下文轴被证明与预训练方式绑定（[[Papers/2610-LongWAM|Long-WAM]]，因果预训练下 19.2 s 上下文 63.3% → 78.7%，双向初始化下不涨）（路线 2、3、6、8，Key Takeaway #14，Open Problem 9）。增益还要看落在哪一个成功率上：冻结 VLA 的外部调度可以在扰动协议上拉开差距，同时在标准 LIBERO 上接近持平、部分子集下降；从失败状态 reset 测到的恢复提升，也不对应同方向的标准成功率（路线 6）。

**核心挑战**：Embodied AI 面临四大关键瓶颈：

1. **数据与泛化**：真实机器人数据稀缺且昂贵，cross-embodiment transfer 需要解决 morphology gap；sim-to-real transfer 需要解决 domain gap。
2. **长时程决策**：Multi-step manipulation/navigation 任务中 reward 稀疏，credit assignment 困难，early exploration vs late success 的因果关系难以建模。
3. **安全与可靠性**：物理世界操作不可逆，错误操作可能导致财产损失或人身伤害；对抗攻击、data poisoning、prompt injection 带来新威胁。
4. **实时部署**：VLA 模型推理开销大，实时控制需要 sub-second latency，与多模态理解的计算需求存在矛盾。

---

## 技术路线

### 1. VLA Foundation Model 路线

**代表论文**：RT-2 (2023)、RT-X (2023)、OpenVLA (2024)、EmbodiedMidtrain (2026)、Xiaomi-Robotics-1 (2026)；领域索引见 [[Papers/2405-VLASurvey|VLA Survey (TNNLS)]]（components / low-level control policy / high-level task planner 三层 taxonomy）

**核心思路**：将 robot policy learning 从 behavior cloning 转向 foundation model paradigm——利用 web-scale vision-language knowledge，通过少量 robot demonstration fine-tuning 获得可执行 policy。

**关键里程碑**：

| Model | Year | Key Innovation | Training Data |
|:------|:-----|:---------------|:--------------|
| **RT-2** | 2023 | 首次证明 VLM→VLA 直接迁移可行 | PaLM-E/VLM + robot demo |
| **RT-X** | 2023 | Cross-embodiment positive transfer | 22 robots, 1M+ episodes |
| **OpenVLA** | 2024 | 首个开源 VLA，消费级 GPU 可部署 | Open X-Embodiment |
| **π₀** | 2024 | Physical Intelligence commercial VLA | Proprietary large-scale |
| **EmbodiedMidtrain** | 2026 | VLM→VLA 数据对齐的 mid-training | VLA-aligned VLM data |
| **[[Papers/2607-XiaomiRobotics1|Xiaomi-Robotics-1]]** | 2026 | 100K+ 小时 UMI state-transition 预训练，系统 scaling 证据 | UMI 100K+ h + cross-embodiment robot 10K h |
| **[[Papers/2608-GalaxeaG05|Galaxea G0.5]]** | 2026 | 单一自回归流同时产出 CoT 与离散动作码，取消独立动作专家 | 跨本体 RVQ（27 维统一动作空间）+ 原生 CoT 标注 |

**核心发现**（来自 EmbodiedMidtrain）：
- VLA 数据占据与 VLM 分布大部分分离的紧凑区域——直接 fine-tune 会损失 generalization
- Data selection 应偏向 spatial reasoning 而非 text-centric tasks
- Mid-training 为 downstream VLA fine-tuning 提供更强初始化

**异质动作监督可以进同一次预训练，评测仍然分开。** [[Papers/2502-Magma|Magma]] 用 Set-of-Mark 连接可操作目标与语言，用 Trace-of-Mark 提供视频中的标记轨迹，把界面、视频和机器人数据放进同一次预训练。同一预训练模型分别做软件端 GUI 与仿真机器人评测。WidowX-250 上的四种桌面任务是微调之后的结果，每任务 10 次。直接混合 UI 与机器人数据时，部分 GUI 及机械臂指标低于对应单域设置；统一标记监督后，Full 设置高于未用 SoM 与 ToM 的对应行。Act2Answer 表里的 Magma retention 86.7% 是那篇对 Magma checkpoint 的知识保留测量，不是这一混合实验的数字。论文没有用需要交替使用两类执行器的在线策略做验证。

**Data scaling 证据**（[[Papers/2607-XiaomiRobotics1|Xiaomi-Robotics-1]]）：data scale 的边际收益大于 billion 级 model size——同一 5B 模型下 action 预训练数据从 0 到 20K 小时把 unseen 环境真机成功率从 26% 提到 75%；固定 20K 小时数据时 2B/5B/10B 仅 61%/75%/79%。RoboCasa365 57.4% 超前 SOTA 10.8pt。注意：正式 scaling curve 只用了 ~20K 小时 subset，100K+ 全量的 scaling law 结论仍有限。

**Finetuning 的表征侵蚀与修复**（2026 三篇独立证据收敛）：

| 工作 | 角色 | 关键证据 |
|:-----|:-----|:---------|
| [[Papers/2606-Act2Answer|Act2Answer]] | 测量 | 把 VLM 知识题改造成"用动作作答"的 episode（剥离低层控制混淆），VLA 相比源 VLM 语义类知识普遍掉 20-40 分；layerwise probing 显示知识中层仍可解码、动作头附近衰减至近随机——问题在"读出通路"而非"数据删除"；VQA co-training 有保护作用（Magma retention 86.7% vs π₀ 36.2%） |
| [[Papers/2607-AnchorAlignVLA|Anchor-Align]] | 修复 | BC finetuning 10K 步内使 backbone GQA 掉 94%；frozen VLM 逐层蒸馏锚定 + 动作转方向词对齐 frozen language head，LIBERO-PRO 61.0→71.9、xArm7 实机相对 +91%；shuffle 标签控制实验排除"辅助任务正则化"解释。但 position swap 仅 22.6%——修复的是语义 grounding 而非空间 grounding |
| [[Papers/2607-LoRAVLA|LoRA-VLA]] | 微调配方 | π₀ 上 LoRA r=32 持平 FFT（ATP 0.74 vs 0.76）、VRAM 降 70%；vision encoder 必须全量微调（LoRA 化后崩到 0.43）——embodiment adaptation 瓶颈在视觉 domain shift 而非语义/动作层 |

结论：防遗忘机制（VQA co-training / representation anchoring）与 EmbodiedMidtrain 的 data alignment 指向同一命题——保留预训练表征与动作学习不冲突，应成 VLA 训练默认件。

这条结论的一种具体手段需要加条件。[[Papers/2611-VLAGradientRouting|VLAGradientRouting]]（2026）检验的是 Knowledge Insulation（KI：对 VLM 主干 stop-gradient，动作只经离散 action token 的 CE 进入主干），把"是否加 action-token CE"与"隔离 vs 梯度耦合"做成 2×2，在驾驶与操作两类任务上测。同时训练（concurrent）时耦合一致更好：闭环 AlpaSim 上带 token 0.703 对隔离 0.600、不带 token 0.601 对 0.425；PolaRiS 操作上 π0.5 复现与 MolmoAct2 的耦合臂全部高于隔离臂，不带 FAST token 时差距最大（10.3 → 32.9、14.5 → 36.5）。只有在先训 VLM、再接动作的分阶段配方加 action token——也就是 KI 的原始配方——两者才打平（0.648 对 0.646），且耦合臂的责任碰撞更高。因此隔离的价值依附于"有离散动作 token 承担动作学习"与"分阶段训练"两个条件，不能作为普适默认件。边界有两处：全部结果为单 seed；VL 能力保持没有测，耦合是否以牺牲语言与 VQA 能力为代价——恰是 KI 要防的那一项——在该文里仍是空白。

**效率端的反向证据——去 LLM 的 V+L→A 架构**：[[Papers/2607-TurboVLA|TurboVLA]]（2026）表明在闭集任务分布上，把 VLM backbone 整个移出执行路径不损失成功率。架构为 DINOv3 视觉编码 + BERT 文本编码 + 6 层双向 cross-attention（权重初始化自 Grounding DINO）+ ACT decoder；LIBERO 平均 97.7%，0.2B 参数 / 0.9GB 显存 / 31.2ms（32 Hz），RoboTwin 2.0 60.2%（0.4B / 43.4ms / ≈23 Hz），真机 AgileX Piper 四任务 92.5 / 80 / 90 / 87.5%。

该结论的边界由论文自身的 ablation 划定：把语言指令替换成 task-ID embedding 只掉 2.3pp（97.7→95.4），说明 LIBERO 的语言条件接近闭集任务分类，并不构成对语义理解的真实要求。全文没有 OOD、指令改写或未见物体的泛化评测，因此可支持的命题是"闭集任务分布下 LLM 不是必需品"，而非"VLA 不需要语义先验"——后者才是路线 1 的 foundation model 主张，本文并未触及。其余待补：LIBERO-Long 94.2% 在其对比表中仅列第 6，延迟数字未声明分辨率、数值精度与编译设置，无 seed 与误差棒；表中 "Emb. PT ✗" 指未做具身预训练，不等于从零训练。

TurboVLA 的 task-ID 读数被 [[Papers/2609-MINERVA|MINERVA]]（2026）推到极端：一个从零训练的小 CNN 加 task-ID embedding、完全不含语言编码器，0.54M 参数在 LIBERO 四个 suite 上得 95.05（2,000 次 rollout），1M 为 96.75、10M 为 97.45，与 π0.5 的 LeRobot 参考值 97.50（非同协议）相差不到 2.5 点。打乱 task ID 后 96.75 掉到 6.5%；参数降到 0.24M 才开始崩塌（88.6，Long suite 最先），seed 噪声带 ±1.08；flow 动作头相对 L1 回归没有优势，动作块长度才有影响。它把 LIBERO 的读法从"语言条件近似闭集分类"推进到"按任务索引的视觉运动记忆即可解"——在这个基准上，参数量、语言主干与生成式动作头都不是必需件。同一批小模型在 LIBERO-Plus 上只有 46.7 / 46.0 / 55.7（0.54M / 0.99M / 4.89M），光照轴不超过 6.5、相机轴 11.5–34.6，因此 LIBERO 上的差距应当到扰动集上去读。该文无真机，8.2 ms 的 GPU 延迟（π0.5 196 ms）只说明这一档任务分布下的成本下界。

**语言鲁棒性：从数据覆盖问题重述为信息路由问题**。[[Papers/2608-GSRParaVLA|GSR / ParaVLA]]（2026）针对的是"指令换个说法 VLA 就崩"——SmolVLA 从 canonical Goal SR 72.0 掉到改写集 Full Para 4.47，VLA-Adapter 从 98.2 掉到 46.82。主流应对是扩语言数据（instruction relabeling、counterfactual 标注、consistency training），本文先追问这笔成本是否必要，并用两级实验把失效位置钉住：行为层探针固定观测、比对 paraphrase 与全部 canonical action chunk 的最近邻，Retrieval@1 为 0.675 / 0.516 / 0.941（chance 0.1），说明任务语义在语言主干里保留完好；因果干预只替换进入 VLA-Adapter 最后一个 Bridge-Attention block 的语言特征、视觉与状态一律不动，就消掉 96.8% 的动作差异，配对成功率 60%→96%。再往下两个控制实验定位漂移来源：把辅助分支的图像换成固定 dummy image（主视觉通路仍为真实观测）使 Full Para 46.82→61.58；用 5-fold task-disjoint 交叉验证估出的 32 个"措辞方向"删除后 action gap 0.4361→0.2282，而同范数随机方向只到 0.4386，闭环成功率 55%→90%。结论是**把动态图像与指令措辞喂进同一编码过程**才是漂移来源，措辞不破坏任务语义、只引入一个系统性且可分离的偏移。

据此的改造（GSR）是三步：冻结 T5-large 单独编码指令（不接收图像与机器人状态）→ 投影注入目标架构原生的多模态融合点 → 动作专家从随机初始化重训。只用 canonical demonstration、无任何 paraphrase 蒸馏或一致性损失，Full Para 做到 46.82→70.94（VLA-Adapter）、4.47→49.12（SmolVLA）、73.60→75.59（π0.5，PRIDE 70.4）。其容量对照做得比同类论文干净：只加可训练参数而不加语言模型、把 T5 换成 Qwen-VL，Full Para 都是同一个 46.82%，保留原生指令只挂 T5 也只有 47.31%——"增益来自容量"这条竞争解释被排除。注入点必须随架构走这一主张由负结果支撑：对 SmolVLA 套用 VLA-Adapter 式后端 sidecar 时 paraphrase 只有 13.49%，改注入 SmolVLM 原生 language 位置才升到 49.12%。

边界比结论更值得记：**全部仿真实验只跑在 LIBERO-Goal 的 10 个任务上，而这 10 个任务共享同一视觉场景**——一个 paraphrase-invariant 的句子编码器在 10 个固定任务上，功能与一个 10 路任务码难以区分（关掉 T5 源掉到 10%、恰为 1/10；喂错误源掉到 0%），而论文的 learned-token 对照并不读指令，因此不是 task-ID 对照。实测到的是 paraphrastic invariance，新物体、新动作、新组合一个都没测；真机所谓 OOD 改写是 "pick up"→"grasp" 这一级的词汇替换。统计口径写了但没执行：附录声明 exact McNemar 与 task-stratified bootstrap 95% CI，全文无任何 p 值、区间或误差棒，每配置单 seed——在此口径下 π0.5 的 +1.99 点与噪声无法区分，而 π0.5 恰是唯一把"动作专家重初始化"控制为常量（三配置均重初始化）、归属最干净的对照，也是效应最弱的那个；VLA-Adapter / SmolVLA 上"注入 T5"与"重初始化"始终未拆开。同表中 [[Papers/2602-XiaomiRobotics0|Xiaomi-Robotics-0]] 的 Full Para 76.0 高于 π0.5 GSR 的 75.59，论文正文自认，领先只在 PRIDE 一项，而 PRIDE 的对照链本身不完整（π0.5 Native 行的 PRIDE 为 "–"，70.4 只能与被引用的 reported 65.4 比，且训练翻倍后的 GSR\* 反而降到 70.3）。真机部分每路线 30 trial，GSR 的 50%/40% 实为 15/30 与 12/30 且 6 个任务中 3 个两种条件全 0%，Native baseline 6 任务两条件全 0%——分母侧崩塌使该对比信息量有限。

附带的 **ParaVLA**（0.33B，冻结 T5 + 共享 DINOv2-Large，二者只在 flow-matching action expert 内各走独立 attention 通路汇合）正好补上 [[Papers/2607-TurboVLA|TurboVLA]] 缺的那个数据点：**原生解耦架构确实把 canonical/paraphrase 落差压到 1 个百分点**（92.0 / 91.0），同架构内把 T5 换成 SmolVLM decoder 则 canonical 仍有 85.0 而 paraphrase 塌到 41.0——解耦本身不够，语义源必须是纯文本编码器。但两篇也共同暴露同一天花板：TurboVLA 的 task-ID 消融只掉 2.3pp，ParaVLA 放大视觉主干后不再出现 VLM 式 scaling（作者自陈）。合起来看，去 LLM 的解耦架构在**任务集合封闭**时既够用又稳定，其是否还有语义泛化能力，两篇都没测。

**同一失效的第二种定位：视觉混淆压倒语义，而非语义进不来动作端**。[[Papers/2608-CofactVLA|CofactVLA]]（2026）针对同一批现象——VLA 看见什么抓什么、无视指令——却把病因写成另一张因果图：图像经一个 latent visual confounder 打开 backdoor path `I⇢C→A`，绕过语义意图直接决定动作。据此的干预全在推理与特征路径上做减法，不改数据也不加外部模块：额外跑一条把语言 mask 掉的 counterfactual 分支，动作层把 flow-matching 的 factual velocity 中与该分支共线的分量投影掉再放大残差（OPG，γ=2），特征层把两分支协方差差的正特征空间从第 15、16 层的 KV 特征里减掉（CCR，β=0.15）。以 π0.5 为底座微调 6K step 后，LIBERO 四 suite 平均 98.5%、零样本 LIBERO-Plus total 69.1%、AgileX PiPer 真机四任务（各约 100 条示教、100 次 trial）标准环境 90.8% 对 π0.5 的 71.0%、作者自设 OOD 环境 75.8% 对 23.5%。

两种定位目前不能并列为已确立结论，因为证据等级不同。GSR 一侧有直接测量（行为层探针显示任务语义在语言主干里保留完好，因果干预只换语言特征即消掉 96.8% 的动作差异）；CofactVLA 的 backdoor path 是设定而非测得——Theorem 1 完全依赖 Assumption 2（contrastive eigengap），而全文没有特征谱、eigengap 或任何经验检验，CCR 单独的贡献也只有 97.0→97.5。分轴结果与其主张相左：LIBERO-Plus 上唯一直接测语言扰动的那一列 CofactVLA 71.8，落后 OpenVLA-OFT_m 的 81.0 达 9.2pp，69.1 的 total 由 Robot（49.7）与 Layout（70.2）撑起，这两轴与"语言因果性"关系最远。评测预算也撑不住断言精度：标准 suite 每 suite 10 episode、LIBERO-Plus 每任务 1 episode，全文无 seed 与误差棒，98.5 对 X-VLA 98.1 的 +0.4pp 不构成排序证据；Table 2 里缺它自己的底座 π0.5，头条的 +15.5pp 中混着 π0→π0.5 的底座升级；而唯一有 100 trial 支撑的真机 OOD 恰恰没有任何组件消融，"增益来自反事实去混淆"这一归因未被隔离。可带走的是一处结构而非数值：真机 OOD 下 π0.5 是崩塌式失败（逐任务 0 / 25 / 29 / 40），CofactVLA 落在 67–83 的窄带内，方差收窄的形状比 +52.3pp 的均值差更像"移除了一个会整体失效的依赖"。要在两种定位之间做判决，最低成本的实验是把 GSR 那套行为层 Retrieval@1 探针搬到真机 OOD 场景上跑一遍，双方都没做。

**更靠前的一问：基准里的语言是否必需**。上面两种定位都预设了指令携带必须被用上的信息。[[Papers/2608-InstructMove|InstructMove]]（2026）先检验这个前提，并把它写成一条可判定的构造要求——**text-indispensability**：场景中至少存在两个物理上都可执行的候选目标，而其中恰好一个与指令匹配。据此在 Isaac Lab 上建了 1,757 个精选资产 / 7 域 / 18 超类 / 103 类、四个任务族的基准，成功判据随之改写——Reach 计的是是否命中与指令一致的那个目标，而不是任意目标。

反事实表比主表更有信息量。把指令换成同族的另一个合法目标，π0.5 的 pick_category 从 Normal 的 0.74 / 0.48 变成 0.72 / 0.53，几乎无差；而换成泛指、空串或完全无关的指令时，any-object Reach 分别为 1.00 / 1.00 / 0.99——**语言无法决定"要不要抓"这件事本身，只在"抓哪一个"上起作用**，而后者的绝对水平也不高（pick_spatial 的 Reach 仅 0.46–0.51）。失败分析给出更具体的机制描述：18 次 Reach 失败里有 15 次抓了与目标共享某个显著属性的干扰物，即策略响应的是指代短语中的单个显著属性，而非整个指代短语。这与 GSR 的探针结论方向一致而层次更浅——语言信息不仅在动作端被漂移淹没，在基准构造层就常常不被需要。

两处边界须一起记。其一，最能定论的那个数字没有报——"目标条件化但不给语言"的 Reach 相对 6 选 1 的 0.17 随机水平是多少，全文缺失，因此 text-indispensability 目前是构造出来的性质而非测量出来的性质。其二，对既有基准"语言可被忽略"的指控只建在一张设计意图对照表上，没有在这些基准上跑实验。Sim-to-real 部分每组 n=50 的四个结果（19/50、26/50、28/50、34/50）落在二项噪声内，作者也声明仿真排名与真机的相关性未被建立。

**证据的获取与使用被拆开：注入而非生成**。前两条分支处理指令怎么进模型，[[Papers/2608-InContextVLA|In-Context VLA]]（方法名 VLA-Talker，2026）处理的是推理该不该由 policy 自己说出来。它把生成式 CoT 混在一起的两件事分开——获取证据外包给只读感知工具链（GroundingDino 开放词表定位、DepthAnything 相对深度、由 proprioception 经相机内外参解析投影得到的 gripper 像素位置、Qwen2.5-VL-7B fallback），使用证据留给 policy 学。结构化 evidence tuple 以 `<spatial>` 标签注入 prompt，只在关键帧注入，loss 只作用在 action token 上，指令与证据 token 全部 mask，再用 GRPO 做轨迹级对齐。

承重证据是证据完全相同、只改"生成 vs 注入"与"监督掩码"的三行对照（LIBERO 四 suite 平均，同一 OpenVLA-OFT backbone，3 seed）：生成并监督文本 81.5%、延迟 4.6×；注入但仍对证据计 loss 89.7%；注入且只监督 action 97.4%。第二行把监督掩码单独隔离出 7.7 分，与 Gen-CoT 的差异经双尾 Welch t 检验 p<0.01。配套两条对照同样 backbone-matched：把工具链换成让模型自猜证据掉到 84.3，低于完全不注入的 backbone 90.4——起作用的是证据的内容而非"有上下文"这个形式，且**不可靠的证据比没有证据更糟**；三方法从同一初始化重训时，25 demo/task 的注入版拿到 92.8%，超过 50 demo 的纯 BC（90.4%）。延迟上注入版 78 ms / 12.8 Hz，生成式 CoT 因每步多出约 256 个 rationale token 掉到 359 ms / 2.8 Hz。真机 AgiBot G1 八个桌面子任务（每任务 20 trial，backbone 换成 JoyAI-RA-0.1）上，同一批证据的 +CoT 臂几乎不涨（单任务 41.9→41.9、多任务 28.1→29.4），注入臂到 58.1 / 45.0——这条跨 backbone 的方向一致性比仿真 SOTA 表更有说服力。

三处边界须一起记。"生成式 CoT 有害"这一断言压在作者自建的 Gen-CoT 基线上，而它在每个数据预算上都低于纯 BC（seen 分布 87.6 对 90.4）；一个连 BC 都跑不过的 CoT 实现更可能是没调好，要立住这条需要拿已发表的 CoT-VLA 权重在同 backbone 同数据上重训后再比。跨方法的 SOTA 对照全不 matched，LIBERO 上 97.4 对 VLA-Thinker 97.0 落在噪声内，且该笔记记录了一处未核的口径疑点（其 backbone 行 90.4 低于库内记录的 OpenVLA-OFT 单视角配置约 5 分，标 `not-checkable`，本文不据此下结论）。"语言 token 数量压倒 action token、梯度被叙述主导"被写成机制解释，但全文没有测过梯度分配，也没报语言/动作 token 比例——目前最接近的间接证据只是那 7.7 分。

**同一模板的第三种用法：语言只在训练期存在**。In-Context VLA 把推理外包给工具链，[[Papers/2608-StellaVLA|StellaVLA]]（2026）把它外包给检索——测试时从示范库取回最近邻的一条专家轨迹，由现成 VLM 加一个确定性 verbalizer 把它写成结构化前缀（task plan、sub-goal 关键帧描述、语言化的 3D 运动），全程无人工标注，前缀拼进 Qwen3-VL 的上下文。训练用双头：MLP 动作专家走 L1，自回归的空间-语言专家走交叉熵、权重 λ=0.3；推理时语言分支整支剥离，只跑一次前向，示范前缀的 KV 可缓存。结果为 VLA-Arena overall 0.63（π0.5 0.44）、LIBERO 平均 98.8%、LIBERO-Plus 零样本 85.1%（StarVLA-OFT 75.0，最大增益在 camera viewpoint 一轴 +23.5）。

承重的是两组消融而非榜单。示范依赖性三段对照给出 98.8 → 去掉示范 62.4 → 换成错任务示范 44.9，既证明增益确实来自前缀条件化而非参数记忆，也直接写出部署风险——检索错比不检索更糟。示范模态对照则指出起作用的是什么：text-only 98.8/84.4 与 image+text 98.8/85.1 几乎持平，image-only 掉到 92.9/75.7，语言化的运动结构而非示范像素承载了绝大部分有效信息。延迟一侧与 In-Context VLA 的读数同向且更极端：无示范 64 ms、带缓存的 image+text 示范 91 ms，而若在推理时真的联合自回归解码语言则是 3177 ms，约 36 倍。

边界有三处。"test-time adaptation" 在主评测里并未被真正检验——检索池就是训练示范池，"新任务只插一条新示范、不动权重" 这个最有想象力的用法没有对应实验，真机 OOD-L2（未见任务）的进度分只有 1.9/4。no-demo 的 62.4% 远低于压根不用示范训练的 StarVLA-OFT（LIBERO 96.6%），说明任务知识被大量搬进了上下文通路，检索基础设施因此成为部署单点；该数字是"训练带示范、测试去掉"的失配条件，不能读作无示范范式的上界。此外自动标注的分段与 sub-goal 描述没有人工质检或噪声敏感性分析，而纯语言检索在同指令不同布局时无法区分场景——与 wrong-demo 的 44.9% 合看，这是主要风险面。abstract 把 LingBot-VLA 0.22 与 π0.5 并列为 "strong prior models"，而它是表中 overall 最低的一档（OpenVLA-OFT 0.39、Evo-Depth 0.41 均更高），对 π0.5 的 +0.19 才是实质差距。原文一致性已核查，库内暂无独立复现。

**架构层的正面交锋：一条自回归流 vs 编码器加动作专家**。上面几条分支都默认了同一个底层结构——预训练 VLM 做编码、另挂一个 flow-matching 动作专家——分歧只在语义与证据从哪个口子进来。[[Papers/2608-GalaxeaG05|Galaxea G0.5]]（2026）否定的正是这个结构本身：单个 transformer decoder、语言与动作共享同一词表，一次 next-token 交叉熵同时生成 CoT 与离散动作码。使这件事在跨本体数据上可行的有三个部件——把 27 维统一动作空间压成离散码的跨本体 RVQ tokenizer（附带 active-part 预测，用来指明该本体哪些自由度参与）、原生的 CoT 流（Subtask / BBox / Trace / ActionHint 四类）、以及 ViT 内部按时空因子分解注意力实现的视觉记忆。

论据里最硬的一块不是榜单而是同条件微调：在同数据、同算力、同控制栈下，真机微调 76.7% 对 π0.5 的 53.3% 与 GR00T-N1.7 的 24.4%，这个差距因此可归到架构而非训练预算。外部信号来自 BEHAVIOR Challenge——1 个 epoch 拿到 0.3136，超过用了四个 checkpoint 的挑战赛冠军方案。其余为 DROID 零样本 82.5%、LIBERO 98.9%、RoboTwin 2.0 93.3%、SimplerEnv-Bridge 87.3%。作者把"自回归接口的红利是结构性的"拆成三条：CoT 在长程任务上有推理期增益、GRPO 因为 likelihood 参数化现成可用而不必重构、零样本语言跟随有更强先验。

这些红利的适用区间比主张窄。Conclusion 里"零样本语言跟随超过 post-trained π0.5"与自家 Fig 10 相矛盾——π0.5 在 50H post-training 后 LF 为 68.8%，高于 G0.5 零样本的 65.6%，该说法只在 1H/10H 规模上成立（笔记判为 contradicted，本 survey 不采用其原表述）。仿真侧的领先落在饱和区（LIBERO 对次优 0.2pp、RoboTwin 1.1pp），abstract 在 Bridge 上只引 π0.5 的 57.1% 作对比而实际次优是 79.2%。CoT 的增益集中在长程 stage-conditioned 场景，单阶段任务上约 1.6pp、接近噪声。低对比度与半透明表面上 60% 对 π0.5 的 90%，论文归因于预训练数据分布而未做机制分析（离散动作码是否在精细视觉伺服上弱于连续 head，属推测）。只有 2B 单一规模，无 scaling 分析，逐 token 解码的实时代价未在笔记核查范围内。可带走的是这条路线被摆上了台面并配了同条件对照，而不是它已经赢了——真机、BEHAVIOR 与 DROID 三个 regime 是有区分度的，仿真两项不是。

**第三种取法：把连续策略整个换成语义动作单元加确定性解释器**。[[Papers/2609-ShowHarness|Show-Harness]]（2026）既不训练动作专家，也不让模型输出连续量：VLM 每步从一个离散集合里选一个语义动作单元（`MV_FWD` / `ROTATE_CW` / `GRASP` / `DONE`），再由与本体绑定的解释器确定性地翻译成有界的 6-DoF 位姿增量。十个真机取放任务上零样本（Gemini-3.1 Pro）89.0%、微调（Qwen3.5-2B LoRA，3% 参数、单张 H200 两小时内）86.0%，对照 π₀.₅ 39.0、GR00T 35.0。

最值得带走的是那个 2×2 动作空间消融，它把"语义"与"约定"分开：语义名称加书面约定 20/20、只给语义名称 18/20、任意符号加书面约定 19/20、只给任意符号 1/20（模型自行推断的映射仅 23.3% 正确）。**承担 grounding 的是那份被写出来的确定性映射，不是动作名称的语义**——这与 Overview 第 8 条记录的"接口选择产生比模型规模更大的性能差"同向，且把因果推到更具体的一层。部署侧读数同样清楚：步长从 2 cm 改到 1 cm 不需要重训，零样本从 60% 升到 82%、微调版从 40% 升到 65%，而 π₀.₅ 只有 18%（专门用细粒度数据重训后到 62%）；旋转外推到未见的 90° 时微调版 70% 对 π₀.₅ 的 20%；只用仿真数据训练时微调版 13/20 而两个 VLA 均为 0/20。

对照的构造对 VLA 不利到需要一并标注：π₀.₅ 与 GR00T 吃的是由 2 cm 量化示范反解回去的连续轨迹，形式上恰好落在分布外；推理预算也未对齐（每步一次前沿 VLM 调用对单次前向）。笔记核查为 partial，其中两条断言标 `contradicted`——正文写零样本 60→82、π₀.₅ 15→60，而同篇 Figure 6 的柱状读数是 60→80；"视频 in-context 微调 95%" 只出现在正文，图中为 90。Cross-Environment 的均值还用了不一致的分母（零样本 100.0 来自 80 次试验，微调 88.0 来自 100 次）。每任务 10 次试验、无误差棒、零样本绑定闭源 API，因此可支持的命题是"在离散化到 cm 级的取放任务上，约定驱动的符号接口能以极小训练成本超过通用 VLA"，而非该接口可扩展到连续、接触密集的操作。

**Proprioceptive state 的接口：一条被惯例决定的设计轴被单独测量**。几乎所有近期 VLA 都吃 proprioceptive state，但接法互不兼容——[[Papers/2504-Pi05|π0.5]] 把 state 量化成文本 token 拼进 prompt，OpenVLA-OFT 连续投影进语言序列，GR00T-N1 直喂 action head——而这些差异从未与 backbone、预训练、数据、评测协议分离过。[[Papers/2608-VLAProprioception|VLAProprioception]]（2026）把它拆成表示形式、历史长度、注入位置三条轴，在 π0.5 单一基座下实现 5 种 state interface（state prompt / VLM prefix / action prefix / state expert / feature modulation），共享数据管线、动作表示与训练预算，在 RoboCasa365 的 45 个 atomic 任务（按控制语义事前分三族、每族单训 category expert、每任务 50 次闭环 rollout）与 20 个 composite 任务上对比。

| 设计轴 | 结论 | 关键数字 |
|:--|:--|:--|
| 接口选择 | 当前帧 state 收益小，且不存在任务无关的最优接口 | no-state 54.6%，五个接口全部落在 55.7–57.7 的两点带内，只有 state prompt 的 +3.1 其配对 task-bootstrap 95% 区间 [0.2, 6.1] 排除 0；族内排名直接翻转——A 族（重定位/取放）sp 68.7、B 族（articulated object）vp 68.8、C 族（小工作空间高精度）se 42.8，且 vp 是 C 族唯一低于 baseline 的接口（38.3，−1.2） |
| 历史长度 | 短历史有界有益，长 raw 历史有害（K 从 1 扫到 96，非单调） | composite 上 action prefix K=1→8 为 28.2→39.0，同样的历史走 VLM prefix 为 34.4→33.8；C 族在长历史下退化最重，经 VLM prefix 注入时尤甚 |
| 注入位置 | 偏好随时间预算翻转：单帧走 VLM 侧，短历史走 action 侧 | 单帧时 composite vp 34.4 > ap 28.2；K=8 时 ap 在 atomic 与 composite 都是最佳入口（59.6 / 39.0），而它在单帧时接近最弱 |

方法上最值得复用的是那个 slot-matched 对照：固定图像、语言、state slot 数、专家动作与初始噪声，只把有序历史换成当前帧的重复副本，得到 30.8 对 39.0（+8.2，配对区间排除 0）——短历史的收益因此不能用"多了几个 conditioning slot"解释。这套构造对本 survey 记录的另一类归因难题（路线 3、9 的"新增预测通道的增益来自哪一半"）是直接可用的模板，见 Open Problem 11。

三条边界须随数字一起传播。其一，+10.8 的起点偏低——论文自陈 composite 上单帧 action prefix 与 no-state 基线几乎持平，跨设计的诚实比较是 ap8（39.0）对最好的单帧设计 vp1（34.4），即 +4.6；换成 joint-angle state 重跑后，K=8 时两条路线收敛到 36.2 vs 35.8、落在配对 bootstrap 噪声带内，路由规则的强度本身依赖 state 坐标系。其二，16 维 state 中有 7 维是 world frame 下的 mobile-base 位姿，属全局定位而非本体感受，而 sp 增益最大的恰是大范围重定位的 A 族——"proprioception 有用"与"把全局定位离散化塞进语言空间有用"这两个机制未被去除 base pose 的消融分开（作者点出该边界但未做该实验）。其三，唯一拿到区间支持的 sp 也是边际算力最贵的接口（约 66 个 prompt token，训练侧 +1114 GFLOPs/sample，而 state expert 只要 2.6），且因构造上只支持当前帧被排除在全部历史实验之外；加上多数对比单 seed、无真机、state 纯 kinematic（无 force / tactile），这套设计规则应读作 RoboCasa365 + π0.5 组合下的先验。原文一致性已核查，库内暂无独立复现。

**接口的排他性与动作词表：两条可单独调的设计轴**。上面几条分支改的是语义与证据从哪个口子进入 policy，2026-09 的三篇把口子本身的**宽度**与**排他性**当成自变量来测。

[[Papers/2609-LatentInterfaceTraining|LIT]]（2026）把 VLA 在视觉分布偏移下的崩塌归因为 action expert 直接消费 visual token 形成的 vision–action shortcut，对策是换接口而不换模型。Stage 1 冻结 backbone、完全不给图像，只用语言、robot state 与每个 action chunk 终点的 SE(3) 末端位姿 `g_t ∈ R^8` 从零训练 action expert；Stage 2 让 K=100 个可学 latent token 成为 action expert **唯一**的视觉通路，并用一个 MLP decoder 从这些 token 重建同一个 `g_t`（λ=0.3）。`g_t` 取自 teleop 数据里现成的 proprioception，推理期 encoder 与 decoder 一并丢弃，策略只吃图像、语言与 state，不需要目标位姿。四个异构架构上 LIBERO-Plus 零样本 Overall 提升 3.87–10.70pp（π0.5 68.97→79.67、MolmoAct2 63.62→71.92、FAST-WAM 51.44→60.63、ImageWAM 83.02→86.89），28 组"架构×扰动"赢 26 组，LIBERO 分布内四个架构平均值全部不降。

承重的是消融而非增量，而且这套消融是为了证伪简单解释而设计的。**排他性本身有单独的对照**：`w/ direct visual access` 保留 Stage 1、pose 监督与 latent interface，只额外放开 action expert 对 backbone 视觉表征的直连，OOD 就掉 4.18pp（71.92→67.74），而分布内反升到 94.25——信息更多确实对分布内更好，代价全部落在 OOD 上，起作用的性质是通路的排他性而非信息量。另三行"替代设计"分别实现了三种最自然的竞争解释：纯 query-based 接口 65.70、staged training 65.46、直接给 baseline 加 pose 监督 65.45，三者相对 baseline 的 63.62 都只高约 2pp，离 71.92 差 6pp 以上，训练预算按 10K+20K 对 30K 对齐。这份"给每个廉价解释配一行"的消融结构可直接复用（见 Open Problem 14）。

边界同样清楚。作者自陈不微调预训练 policy checkpoint、action expert 从随机初始化训练，因此其绝对值与 Benchmarks 表内其余 LIBERO-Plus 记录不可排序（79.67 不应与 ERVLA 的 86.9 并排读）。真机只做在 MolmoAct2 上，每个 OOD 条件 30 次 rollout，笔记算出的 Fisher 精确检验 p≈0.29 / 0.29 / 0.43，单条件均不显著。K 从未扫描，因此"瓶颈宽度"与"pose 监督"两种解释仍未分开；无 seed、无误差棒。分轴上有一处与其自身叙事相左且未被讨论的读数：**Language Instructions 是唯一出现退化的轴**（MolmoAct2 −2.11、ImageWAM −0.92），而同一轴上 π0.5 却 +19.35——笔记提出的可证伪假设是位姿重建不要求区分物体身份，因此该瓶颈会挤掉指代信息，这条假设与上面 InstructMove 的读数同向，但尚无实验检验。

动作侧的对称问题是动作以什么词表离散。[[Papers/2510-VQVLA|VQ-VLA]]（ICCV 2025）把 OpenVLA 的逐维均匀分箱换成卷积残差 VQ-VAE（4 个码本 × 256，token ID 区间互不重叠，tokenizer 冻结后 LoRA 微调），LIBERO-90 从 73.53% 到 80.98%，真机 Franka 六任务 23%→46.25%，推理 4.16 Hz→11.84 Hz；动作分块一列差距更大——基线 74.76 / 30.0 / 20.0，OpenVLA 自回归分块反降到 66.53 / 10.0 / 0.0，VQ 分块 86.61 / 60.0 / 45.0。但论文自己埋了一个反向结果：只用真实 OXE 数据训练的 VQ_O 在 LIBERO-90 是 71.93%，**低于分箱基线的 73.53%**；摘要所称的 scaling 实为数据构成的变化（仅 ManiSkill 仿真 14.38 → 仿真加真实 80.98），全文没有任何规模曲线。重建质量从未被测量（无 MSE、无码本利用率、无 perplexity），因此"tokenizer 重建更好所以策略更好"这条链在该文内部是断的。笔记核查为 partial，记录了六处内部数字不一致（基线 73.53 与 74.76 并存；Table 5 把 86.61 归给 VQ_{O+L+M} 而补充材料同一格标 "–"），此处只引用受控对照列。

同一条轴被推到 foundation 规模时，执行侧证据可以完全缺席。[[Papers/2609-PhysBrain15|PhysBrain 1.5]]（2026）把 embodied understanding、末端动作与未来视觉状态三类输出统一成离散 token，挂在 Qwen3-VL-Instruct 8B 的同一套 embedding 与 LM head 上（`V = V_lang ∪ V_act ∪ V_vis`，ActionPiece 512 词表每腕 32 token，视觉侧共享 VQ-VAE 16,386 词表按空间位置交错成 770 token），单一 masked next-token 目标，无模态专用头、无像素重建损失；embodied 预训练监督全部来自约 30,000 小时人类交互视频，机器人与仿真数据只进 SFT。28 个 embodied understanding benchmark 上 overall average 72.5 为开源第一（次优 66.0），仍低于最低 thinking 档下的 GPT-6-Astra 73.3 与 Gemini 3.6 Flash 73.0。

这篇在"离散统一接口能否承担 foundation 规模"这个问题上是一条**负面数据点而非支持证据**——接口被完整实现并训练到 8B，却拿不出执行侧数字。全文没有一处 ablation，因此统一词表这个核心假设未被检验；没有任何闭环成功率，动作侧只有以 ground-truth 前序 16 步 chunk 为条件的离线轨迹可视化与 action-token perplexity（分布内 17.12→5.07、留出 RoboDojo 12.39→6.57，而后者起点已低于前者，两条曲线跨源不可比），作者也主动写明"这是离线轨迹预测，不是闭环执行或整任务成功"。其 SFT understanding 混合里至少九个数据集是被测 benchmark 的官方训练集，而相对次优开源模型的 6.55 分总差中有 56% 集中在五项，其中四项的同族训练数据就在混合里；自相矛盾的反例是 RefSpatial-Bench 明明训练过 RefSpatial-Train 却只排开源第 6（50.9 对 63.2）。此外全文无方差、标准差或置信区间，而 0.5–0.8 分的差距承担着"与闭源持平"的论断；通用多模态 12 项 7 降 5 升（MME −62.6）。同系列前作 PhysBrain 1.0 在 [[Papers/2609-OpenWAM|OpenWAM]] 的附录里作为 VLA 基线在 RoboCasa-GR1 上有 64.5 的闭环数字，即 1.5 在执行证据上相对前作是回退。

**同一条分支的第二个数据点：把动作单元参数化、把 VLM 完全冻结**。Show-Harness 的动作单元是离散的语义符号，[[Papers/2609-MotorMind|MotorMind]]（2026）把它改成带连续参数的 mid-level action，由一个确定性控制器执行；通用 VLM 不做任何微调，只在推理时提出参数，外围挂一个并发 Monitor、一份 Memory 与一个 Verifier，三者都是提示级组件。LIBERO-PRO 上零样本 66.7%（扰动设定 53.8%），同一评测里最好的零样本对照 CaP-X 只有 13.3 / 19.2；但微调过的 π0.5 为 98.3 / 63.3、MolmoAct2 100.0 / 62.9、OpenVLA-OFT 98.3 / 51.2，零样本方案在干净设定上落后 30pp 以上，只在扰动设定下把差距缩到 10pp 以内。分 suite 看，Goal / Spatial / Object 为 45.0 / 75.0 / 80.0，语言目标一类最弱。单集墙钟 223.4 / 248.5 s，对 π0.5 的 5.9 s，代价约 40×。真机 xArm6 五任务 120 次试验 95%。

读数的边界有三条。其一，与 Show-Harness 一样，增益不能归到表示本身：异步调度（Monitor 并发、Verifier 事后）与 mid-level 参数化在该文里没有分开消融，"VLM 擅长提出参数"与"外围环路兜住了错误"两种解释并存。其二，Show-Harness 与 MotorMind 同在冻结 VLM 加解释器这条线上，却没有任何共同基准，两种动作粒度（离散符号 / 参数化原语）哪一种更能把 VLM 的常识接到执行上，目前只能各看各的真机成功率，而真机任务集完全不同；路线 8 的 [[Papers/2610-PhysEvo|PhysEvo]] 在同一问题上给出第三个数据点，且方向相反（关节级自由度 100 对 TCP 40）。其三，论文内部有两处口径不一致（240 episodes 与 200 configs 并存、π0.5 checkpoint 未指明），笔记记录在案。专题一的"推理与执行之间的 gap"在这里有一个具体落点：240 道本地诊断题上，动作推理一项 Qwen 36.25%、GPT-6 Astra 60.00%，提出参数这一步本身对 VLM 档次高度敏感，该差距如何传导到任务成功率尚无库内证据。

冻结 VLM 并不是这条线的必要条件。[[Papers/2610-CaPtain|CaPtain]]（2026）训练一个 Qwen3.5-4B 直接写调用 22 个底层原语的代码（不提供 grasp / place 一类技能），先 SFT、再做多轮 RL；RL 阶段由一个读取仿真特权状态的 critic 按每次请求的 ΔV 分配 credit，测试时 critic 移除。在同 40 个任务、未见初始状态的 held-out LIBERO 上，未训练模型为 0，SFT 后 55.4、RL 后 73.8；LIBERO-PRO 三个 suite 78.5，LIBERO-Plus 48.6 → 66.1，SimplerEnv WidowX 零样本 83.3，每个 episode 约 \$0.03–0.06（对照 [[Papers/2610-OpenRUA|OpenRUA]] \$8–22）。它与 Show-Harness / MotorMind 的差别在于把"VLM 能否提出合适参数"从提示工程问题改成了可训练的量。边界有三处：没有只用 outcome reward 的端到端 GRPO 对照，特权 critic 的作用只有离线证据（梯度噪声尺度 9.0k → 6.7k）；RoboTwin Hard 上 22.6 低于 π0.5 的 46.0，双臂任务 0/35，说明 22 个单臂原语的词表在协同操作上直接失效；checkpoint 选择轻度依赖测试 seed。

**辅助原语的符号随模型变；软件包裹上的小差距不是物理接触。** [[Papers/2611-AMP1|AMP1]] 让通用多模态模型经具身 harness 读取视觉状态并发出受约束的动作。RoboLab-120 保持观测与提示基本一致，只比较基础动作请求和辅助抓放例程：辅助例程使前四个强模型下降、末组六个上升。实验没有把反馈信息和动作原语拆开，真机试验与这一消融分开陈述。[[Papers/2611-CUAEmbodiedGeneralists|CUA Embodied Generalists]] 把三维导航、对话导航、点云分割和视频分割包成软件，交给同一个 CUA。四个验证设置上，GUI 相对文本 API 的绝对差距至多 4.0 个各自指标点，两边调用的是同一套软件动作。另一项独立的双臂仿真用文本序列表示低层动作：同样 1,000 条演示、两个装礼盒任务的 1,000 个未见实例上，Qwen3.5-9B 完成 56%，π0.5 为 59%。这两组都没有测量相机看真实场景、机械臂做物理接触时的任务成功。

**控制程序可以在仿真里很高，生成和物理回执仍然分开。** [[Papers/2209-CodeAsPolicies|Code as Policies]] 让语言模型写出可运行的控制程序，并递归补全未定义的函数。实验覆盖真机，但长程比较的 80% 对 64% 来自仿真 Table III。程序通常先生成再执行，语言模型不必在当前任务里逐次消费物理回执。[[Papers/2610-OpenRUA|OpenRUA]] 用文档、原生 ROS 2、起步工具和空白工作区，在任务进行中构造控制程序。CaP-Bench 仿真 693/700，LIBERO-PRO 八个条件 696/800。全部定量结果来自仿真，推理可以暂停物理时间。RoboCasa365 的难复合任务分数低于更窄的 CaP-Bench，两套协议各自独立，696/800 也不能与 LIBERO-Pro 的 40 对全量均值排序。[[Papers/2609-RoboHarnessK1|Robo-Harness K1]] 的感知接口覆盖区域、几何、跨帧跟踪和抓取建议。Piper 三任务上 Clean 1/9、完整系统 8/9，比较带人工辅助边界。SFT 从 107 条教师成功轨迹抽出 2,482 次工具调用，结果带仿真留出条件。8/9 是整套系统对 Clean，不是单个工具的贡献。

**优势**：Zero-shot/few-shot task generalization；可理解自然语言指令；利用 web knowledge（如 "how to use a tool"）。  
**局限**：推理开销大；对 fine-grained manipulation（如 dexterous grasping）精度不足；real-time deployment 困难——但"大"是否为能力所必需，目前缺少能鉴别的评测（TurboVLA）。"VLM 编码器 + 独立动作专家"这一惯例本身也不再是唯一选项：[[Papers/2608-GalaxeaG05|G0.5]] 在同数据同算力的真机微调上以单条自回归流取得 76.7% 对 π0.5 的 53.3%，但其优势只在真机、BEHAVIOR 与 DROID 三个 regime 上有区分度，仿真两项落在饱和区。更极端的两种取法也各有真机数字：[[Papers/2609-ShowHarness|Show-Harness]] 用语义动作单元加确定性解释器在十个取放任务上拿到 86–89% 对 π₀.₅ 的 39%，而 [[Papers/2609-PhysBrain15|PhysBrain 1.5]] 把统一离散词表推到 8B 却没有给出任何闭环成功率——接口选择的收益目前只在低维离散化的任务族上被闭环验证过；把动作单元改成参数化原语、VLM 完全冻结的 [[Papers/2609-MotorMind|MotorMind]] 在 LIBERO-PRO 零样本 66.7% 对微调 π0.5 的 98.3%，说明冻结 VLM 这条线在干净设定上的代价仍是 30pp 量级，只在扰动设定下缩到 10pp 以内。训练过的代码策略（[[Papers/2610-CaPtain|CaPtain]]）在 LIBERO-PRO 三个 suite 上为 78.5，但在双臂 RoboTwin Hard 上不到 π0.5 的一半（22.6 对 46.0）；而 [[Papers/2609-MINERVA|MINERVA]] 的 0.54M task-ID 策略在 LIBERO 拿到 95.05，说明在这一基准上"大"不是能力所必需。[[Papers/2611-AMP1|AMP1]] 上，辅助抓放例程的符号随模型强弱翻转。[[Papers/2611-CUAEmbodiedGeneralists|CUA Embodied Generalists]] 把 GUI 与文本 API 的差距压到 4.0 个各自指标点以内，测的是同一软件动作的两种调用，不是物理接触。写控制程序的高分同样绑在仿真上：[[Papers/2610-OpenRUA|OpenRUA]] 的 693/700 与八条件 696/800 在推理时可暂停物理，[[Papers/2209-CodeAsPolicies|Code as Policies]] 的长程 80% 对 64% 来自仿真 Table III。

What Transfers to Action 在 RoboTwin 的 50 项仿真任务上对齐视觉输入与策略，用相同 PI-v3 适配流程比较五个 VLM 底座。当前多视角问答与策略成功率呈正相关，但只加宽 4B 的动作头，就能改变它与默认 2B 的排名。对于“哪类视觉预训练能迁移到操作”这个问题，比较底座时需要把动作头当作实验变量。[[Papers/2612-WhatTransfersToAction#Evidence Ledger|What Transfers to Action C1–C3]]

---

跨数字和物理动作监督的 [[Papers/2502-Magma]] 用 Set-of-Mark 和 Trace-of-Mark 组织异质视觉标记，数字 GUI 和机械臂分别评估。其真机适配使用任务示范，不能当成跨执行器的单策略在线零样本证据。

### 2. Diffusion Policy / Flow Matching 路线

**代表论文**：Diffusion Policy (Chi et al., 2023)、SeedPolicy (2026)、Action Chunking with Transformers (ACT, 2023)、VLA-Feedback (CoRL 2026)

**核心思路**：将 action generation 建模为 diffusion process，通过 iterative denoising 生成 multimodal action sequences，解决 behavior cloning 中的 mode collapse 问题。

**关键技术点**：

1. **Diffusion Policy**（Chi et al., 2023）：
   - 将 robot action sequence 作为 diffusion target
   - 视觉 encoder 提取 observation representation
   - 条件 diffusion decoder 生成 action trajectory
   - 在 multiple manipulation tasks 上超越 BC baselines

2. **SeedPolicy**（2026）：
   - 提出 Self-Evolving Gated Attention (SEGA) 解决 long-horizon observation 压缩
   - 在 RoboTwin 2.0 benchmark 上相对 DP 提升 36.8%（clean）/ 169%（randomized）
   - 与 RDT（1.2B VLA）competitive，但参数量少 1-2 个数量级

3. **ACT**（Action Chunking with Transformers）：
   - Transformer-based action prediction
   - Chunk action sequences而非 single step
   - Temporal attention 处理 observation history

4. **[[Papers/2609-VLAFeedback|VLA-Feedback]]**（CoRL 2026）：
   - 把去噪过程的最后一步当成反馈接口：冻结的 GR00T planner 在倒数第二步停下，1.19M 参数的 Feedback Denoising Module 用最新手部视角观测逐动作完成最后一步；planner 0.625 Hz、反馈模块 10 Hz，单次 2 ms（GR00T 一次前向 80 ms 加 8 ms × Δt），端到端环路 71.01 ms，其中相机占 62 ms；GPU 型号未报
   - 动态 Robosuite 三任务 27.5% → 85.0%（GR00T 47.5 / 20 / 15 → 80 / 75 / 100）；LIBERO-Goal 92 持平、Object 97.5 → 95.5；未见变体 67.5 / 50 / 97.5 / 57.5（GR00T 60 / 0 / 2.5 / 0）；真机 Franka 三任务各 20 次 51% → 73%
   - 物体速度 +30% 时 57.5%、+40% 时 5%——反应时间由 T̄_react = T_update + R/2·Δt 给出闭式上界，超出后增益消失

**最后一步去噪作为反馈口：与路线 4 的分工**。VLA-Feedback 与 [[Papers/2609-RealTimeExpoFT|Real-Time EXPO-FT]]（路线 4）处理的是同一个问题——慢生成与快变化的环境之间的时间差——但介入的空间不同：前者在去噪空间、用监督学习补最后一步，后者在动作空间、用 critic 加 RL 选一个有界增量。两者都没有与 Real-Time Chunking 直接比过，也没有共同基准。VLA-Feedback 的静态任务读数（LIBERO 持平或略降）说明它买的是动态场景下的反应时间而非策略质量；与路线 6 的 [[Papers/2607-RobustExecAgenticRL|RobustExec]]（检测后切出）和 [[Papers/2609-CommitFlow|CommitFlow]]（阶段转换处语义核验）合起来，执行期闭环已有三个互不替代的介入点，见 Key Takeaway #14。

**优势**：Multimodal action distribution modeling；适合 long-horizon tasks；无需 explicit reward function。  
**局限**：推理需要 multiple denoising steps，latency 较高；对 observation horizon 敏感。去噪步数带来的延迟也可以反过来被利用：把最后一步留给一个只看最新观测的轻量模块（[[Papers/2609-VLAFeedback|VLA-Feedback]]），动态任务上的收益远大于静态任务（27.5% → 85.0% 对 LIBERO 持平），代价是反应窗口有闭式上界（物体速度 +40% 时降到 5%）。

---

### 3. World Model 路线

**代表论文**：MultiWorld (2026)、HY-World 2.0 (2026)、Agentic World Model Survey (2026)、FlowWAM / ABot-M0.5 / RynnWorld-4D / GigaWorld-1 (2026)

**核心思路**：构建环境的 predictive model，通过 imagined rollouts 进行 planning，减少真实环境交互成本。

**2026-07/08 更新——机器人 world model 的角色分化**：world model 与 VLA 的结合方式已不再 unclear，而是分化为五种明确角色，外加一个新暴露的攻击面：

| 角色 | 代表工作 | 定位 |
|:-----|:---------|:-----|
| Policy（WAM） | [[Papers/2607-FlowWAM|FlowWAM]]、[[Papers/2607-ABotM05|ABot-M0.5]]、[[Papers/2607-RynnWorld4D|RynnWorld-4D]]、[[Papers/2607-STWAM|ST-WAM]]、[[Papers/2608-MobileWAM|MobileWAM]] | world modeling 与 action generation 共享同一生成骨干，RoboTwin 2.0 上已超纯 VLA baseline；2026-08 起分化出"被预测的未来该用什么表示"的子问题 |
| 训练期表征塑造（推理期删除） | [[Papers/2608-WorldTokens|World Tokens]]、[[Papers/2608-JEPAWAM|JEPA-WAM]]、[[Papers/2608-MobileWAM|MobileWAM]]、[[Papers/2610-UNITAS\|UNITAS]]（policy 模式跳过 flow 分支） | 预测性监督只经梯度改写 policy 消费的表征，未来分支在部署时整体移除，推理开销回到 VLA 量级 |
| Planner / 搜索基底 | [[Papers/2607-WorldActionPlanner|WAP]]、[[Papers/2606-PointWorld|PointWorld]]、[[Papers/2608-DALeWM|DA-LeWM]] | 规划在想象中完成；policy 或降级为被调用的执行工具（WAP），或整个缺席、由 MPC 直接在预测的动力学上求解（PointWorld）。该角色对表征的要求也随之与其他角色分岔——planner 消费的是 latent 之间的距离，因此 latent 是否编码了任务量（信息充分性）与该距离能否把候选按真实进展排序（decision-metric alignment）是两条逻辑独立的性质（DA-LeWM） |
| 数据引擎 | [[Papers/2607-RynnWorldTeleop|RynnWorld-Teleop]] | action-conditioned 实时视频生成替代真机采数（"数字遥操作"） |
| Policy Evaluator | [[Papers/2607-GigaWorld1|GigaWorld-1]] | 以 evaluator-world outcome agreement 为标准的低成本 policy 评估 surrogate |
| 攻击面 | [[Papers/2607-BadWAM|BadWAM]] | action 与 imagined future 可被视觉扰动解耦——"梦得合理、做得错误" |

**WAM 作为 policy**：
- **[[Papers/2607-FlowWAM|FlowWAM]]**：HSV 编码 optical flow 作 WAM 统一动作表示（video-native、稠密跨帧运动、可逆解码回机器人动作），同一模型双模式运行（policy / motion-conditioned 视频生成），RoboTwin 2.0 92.94%、真机 75.7% vs π₀.₅ 61.4%；ablation 表明关键不是 flow 本身而是"把 flow 映射进预训练视频先验的 RGB 空间"（HSV vs raw flow 差 17.5pt）。
- **[[Papers/2607-ABotM05|ABot-M0.5]]**：video → frame-level latent action → executable action 三级生成链，Dual-level MoT 拆分 mobility/manipulation 分支消除频率与动力学干扰，Dream Forcing 让 inverse dynamics 基于 self-dreamed video 学习以消 exposure bias；RoboTwin 2.0 94.1%、RoboCasa365 46.6%（Composite-Unseen 仅 7.9%——长程组合泛化远未解决）。
- **[[Papers/2607-RynnWorld4D|RynnWorld-4D]]**：投影式 4D（RGB+Depth+Flow 三分支 DiT + Joint Cross-Modal Attention）回避显式 3D 表示，Depth δ₁ 近乎翻倍 4DNeX，蒸馏出的 policy 6 个真机任务赢 5；但 RGB 观感反输纯 2D Wan-2.1，且 depth/flow 全为伪标注（Depth Anything 3 / DPFlow），几何指标是在与伪标对齐。
- **[[Papers/2607-STWAM|ST-WAM]]**：把"被预测的未来"从单一 VAE 像素空间扩为**双空间**——VAE future DiT（5B，源自 Wan2.2）+ DINO future DiT（1B）+ action DiT（1B）以 MoT 联合 flow matching 训练；另加 Current-Anchored Intent Retrieval，用 Qwen3-VL 的当前语义作 query 检索 4 帧 DINO 历史、压成 8 个 intent token 只喂动作专家。结构化 cross-branch mask 使 action token 从不读取未来流，因此两条未来分支在推理时可整体移除，延迟仅为 Fast-WAM 的 1.24×（756.17 ms vs 609.30 ms）。收益集中在鲁棒性而非 in-distribution：LIBERO 98.7 / RoboTwin 2.0 92.77 与既有 WAM 同量级，而 zero-shot LIBERO-Plus 72.8 vs Fast-WAM 51.5（camera +39.0、sensor noise +41.8），真机 nominal 79.3、shifted 61.5（Fast-WAM 25.8 / π₀ 32.8）、compound 48.0（15.3）。归因上有两处需要注意：**其消融显示新增的 DINO 未来分支单独使用反而更差**（DINO Future Only 在 LIBERO-Plus 只有 39.7，低于纯 VAE 的 Fast-WAM 51.5），且所测 shift 全为 appearance 级，而 DINO 类特征本身对这类扰动近似不变——增益有多少来自"预测未来"、多少来自"把 DINO 表征引进条件通路"，论文没有分离。笔记核查为 partial：其"joint V-L 编码使措辞/外观与任务语义纠缠"的机制断言标为 `unsupported`（全文无纠缠度量），本 survey 只引用其消融数字与负结果；Table 3 的 baseline 数字系引用他文而非重跑，全文无参数量统计。

- **[[Papers/2608-MobileWAM|MobileWAM]]**：把 WAM 配方从固定底座 tabletop 搬到 whole-body mobile manipulation。pretrained video DiT 与 action expert 做 layerwise joint attention，action expert 的每个 FFN 换成 shared / locomotion / manipulation 三专家软路由（Mobile MoE）；另加一条只在训练期存在的 Chain-of-Foresight——从 backbone 第 4/12/20/30 层取当前观测隐状态拼成初始 belief，深度专属 transformer 模块沿未来 latent 串行展开，belief 是相邻步之间唯一的通道。ManiSkill-HAB SetTable 七子任务平均 73.0%（对照的 AnchorVLA 64.0 只覆盖其中 6 项），真机 ARX Lift2 五任务 55/35/25/20/15% 对同数据微调 π0.5 的 35/25/10/10/0%；组件消融 WAM only 65.4 → +CoF 68.9 → +Mobile MoE 73.0，其中 CoF 使 Open Drawer 从 89.7 掉到 87.0。边界：真机未报 trial 数、评测场景在训练分布内而摘要写的是 strong generalization；全文无任何视频预测质量指标，用来解释 CoF 为何有效的是一张肉眼比对的定性图；Table 3–6 共用的参照点 58.2 在两张表里被分别标注为含 Mobile MoE 与不含，两种读法对 CoF 的归因完全不同，论文未澄清。

**WAM 作为 policy 的第二条轴：上下文长度与自回归预训练绑在一起**。上面的 WAM 几乎都在单帧或短窗口上出 action chunk，[[Papers/2610-LongWAM|Long-WAM]]（2026）把"policy 能看多长的历史"当成自变量：先用因果式自回归视频模型（LongLive2.0-Robot，约 10,000 窗口等效小时）做预训练，再接一个预测未来 latent、由 IDM 解码的 causal action expert。RoboCasa GR-1 上上下文从 0.0 s 扫到 19.2 s，成功率 63.3% → 78.7%；同一架构换成双向（Wan2.2）初始化则 61.7 → 64.1 → 61.6，长上下文完全不带来收益——**长历史是否有用取决于预训练是否因果**，而不是上下文窗口本身。38.4 s 时回落到 75.2，作者归因于 80.4% 的 padding，未做验证。代价随上下文线性增长：RTX 5090 上 0 / 2.4 / 19.2 s 分别为 74.6 / 107.4 / 341.0 ms per chunk；NVFP4 量化把 19.2 s 压回 107.4 ms（BF16 356 ms，SR 94.4 → 93.5），异步执行（S=12 / R=24）在 IDM 解码下 94.4 → 94.2，而同样设定下 Fast-WAM 掉 15.4、LingBot-VA 掉 45.5。LIBERO-Long 2.4 s 上 94.5 → 99.5，RoboTwin 2.0 94.4（ABot-M0.5 94.1，噪声级）；RoboCasa365 Human300 31.4%，接 GPT-6 Astra 作 planner 后 54.4%。真机 G1 传送带四档速度 100 / 100 / 95 / 90%，对照 Fast-WAM 75 → 0、π0.5 15 → 0。

这条读数与路线 8 的"长 raw 历史有害"（[[Papers/2608-VLAProprioception|VLAProprioception]]，K≈8 之后退化）方向相反，相反的来源可以指出：VLAProprioception 的历史是未经预训练的 raw 帧堆叠，Long-WAM 的历史经过了因果视频预训练——两者并不矛盾，合起来说明"历史长度"不是独立的设计轴，它的符号由上游预训练决定（路线 8，Open Problem 11）。与 [[Papers/2603-MEM|MEM]]、[[Papers/2607-LaMemVLA|LaMem-VLA]] 一类显式记忆模块相比，Long-WAM 用的是未压缩的 raw 前缀，两种取法尚未在同一基座上互比。笔记核查为 partial：一格数字（Table 1 为 95.8，笔记初稿误录 97.8）已改正；DOMINO 上只有 34.9% SR，长程任务上的绝对水平仍低；代码已开源（NVlabs/LongLive）。

**训练期消费、推理期删除：world model 退回成一路梯度**。WAM 作为 policy 的部署阻力集中在一处——每出一个 action chunk 就要跑一次视频去噪。[[Papers/2607-STWAM|ST-WAM]] 已经给出过一个绕法：用不对称 cross-branch mask 保证 action token 从不读取未来流，于是两条未来 DiT 在推理时可整体移除。[[Papers/2608-WorldTokens|World Tokens]]、[[Papers/2608-JEPAWAM|JEPA-WAM]] 与 [[Papers/2608-MobileWAM|MobileWAM]] 把同一模板推到三种不同的接口上，共同点是 world modeling 的梯度只在训练期塑造 policy 消费的表征，未来分支在部署时不实例化：World Tokens 61.85 ms/chunk（π0.5 为 56.32，即 1.1× 以内，而 Cosmos Policy 610 / Fast-WAM 182 / DiT4DiT 136），JEPA-WAM 85 ms / 11.76 Hz（ABot-M0 为 125 ms），MobileWAM 938 ms（Motus 4950、LingBot-VA 8126）。

三者接的位置各不相同。World Tokens 用 Perceiver 式 World Adapter（L=12，K=256，d=2048）把 VLM 的视觉-语言隐状态压成 256 个 world token，并规定这 256 个 token 是 action expert 唯一能看到的 VL 上下文，视频损失以 5× 权重压在这条通道上（L = L_act + 5·L_vid），首帧用 Canny 边缘而非 RGB 作锚。JEPA-WAM 冻结 V-JEPA 2.1 作 latent 目标，让一个共享的 predictor 同时回归当前帧与未来帧的 latent，tubelet=2 使双帧联合编码仍保住 24×24 空间网格，λ_wm=0.5。MobileWAM 把未来沿时间串成 belief 链，只从 4 个稀疏跨深度的 tap 层取信号。

消融给出的读数比成功率更值得记：**收益取决于监督怎么接进主干，而不是"预测了未来"这件事本身**。World Tokens 把 world token 从排他上下文改成可旁路（VLM bypass），LIBERO-Long 从 97.0 掉到 94.1，低于完全不做 world modeling 的 95.0；首帧锚点从 Canny 换成 RGB 更掉到 91.5，即净损。JEPA-WAM 的目标构造同样敏感：joint current–future 79.2 > future-only 77.3 > 只对齐当前帧表征的 V-JEPA-only 77.0 > DINOv2+SigLIP 目标 73.2，而取 backbone 全部隐藏层的 73.1 低于只取 Lower-16 的 76.5。MobileWAM 三张表最直白：并行预测多个未来 52.3 而串行 belief 链 58.2，把递归模块从 transformer 换成 MLP 掉到 46.3——低于完全不加 foresight 的 50.2；tap 层从均匀 4 层改成全部 30 层，58.2 崩到 37.1；按动作维度硬拆专家 44.6–48.8 而软路由 58.2。

这与路线 9 已记的归因困难互补。[[Papers/2607-STWAM|ST-WAM]] 与 [[Papers/2607-N0TWAM|N0-TWAM]] 的消融说明新加的那条预测通路不是主要收益来源，上面三组则说明同一条通路的效果可以在净损与显著增益之间摆动，摆动幅度由排他性、目标是否保留空间对应、从哪些层取信号、承载递归的模块多宽决定。合起来的意思是：把"预测未来"当成一个可加模块来报告增益，在当前证据下不构成有效归因（见 Open Problem 11）。

绝对分数不支持更强的说法。World Tokens 的 LIBERO 平均 98.2 是在 2B、无 embodied 预训练下取得，但并非表内最好（Cosmos Policy 98.5、DiT4DiT 98.6）；SIMPLER 上 WidowX 71.5 / GoogleRobot 82.1 领先 Qwen-GR00T 与 StarVLA，真机 Galaxea R1 Pro 96 trials 76.0% 对 59.4%，但无代码与模型发布。JEPA-WAM 的 LIBERO-Plus 79.2 是"不含大规模 robot-policy 预训练"这一档里最好，接到 π0.5 上把 84.5 提到 86.3 才是全表最好（迁移时 action token 被禁止 attend future token，隔离干净）；短板同样清楚——逐列读 Table 2，Language 扰动一列只有 68.2，明显低于 ResVLA 88.5 与 RoVLA 92.9，平均分掩盖了这个 tradeoff（论文正文未讨论该列，其 task-shared 目标与语言无关是作者自陈的结构性局限）；RoboTwin 2.0 Random 上 π0.5 加与不加该分支是 37.5 对 37.2，在这一档难度上没有效果。三篇各出自一个团队，主评测基准两两不重合，无交叉复现，消融全部在各自的 in-domain 设定内完成；World Tokens 无代码，JEPA-WAM 的仓库标 "Coming soon"。

**训练期辅助监督与推理期显式条件化：增益主要在前者**。2026-09/10 的四篇在各自的消融表里回答了同一个问题——世界模型的预测是要在推理时喂给动作专家，还是只作训练期的辅助损失。读数方向一致：最大的受控效应来自训练期监督，显式条件化只再加几个点。[[Papers/2610-WAVE0|WAVE-0]]（2026）在 π0.5 上挂一个 257M、在冻结 SigLIP 空间里预测未来的 latent world model（只用带 GT 动作的示范训练，配反事实排序损失），推理时把预测的未来 token 作为动作专家的条件。RoboTwin 2.0 上 π0.5 为 80.38，只把 WM 当辅助损失已到 89.51，再加显式条件化只多 +1.98 / +1.94（clean / randomized）；完整模型 91.47 仍低于同表 ImageWAM 93.38、AHA-WAM 92.80、LingBot-VA 92.20 与 Fast-WAM 91.83。排序损失有一条干净的必要性证据——去掉后动作敏感度差值从 0.1648 塌到 0.0020，零样本 LIBERO-Plus 从 88.0 降到 85.4；真机 3 任务 × 20 次 38.3 → 73.3 的增益则混入了数据量差异（WM 用全部 600 条示范，基线每任务 200 条）。[[Papers/2609-FOCAL-VLA|FOCAL-VLA]]（2026）沿用同一结构，把未来换成几何与运动：两组各 8 个 query 在子任务实体掩码内蒸馏 VGGT 几何与 Track4World 运动，latent 作为动作专家的条件，推理时不运行 teacher。RoboCasa Atomic-24（Human-50 设定，同设定重跑）上 π0.5 55.2 → 63.4，其中只监督、latent 不进条件为 58.5，条件化本身贡献 +4.9；子任务级掩码比任务级只多 1.5，约一个标准误。它缺一条"保留 query 与语义损失、去掉蒸馏"的对照，因此 +8.2 中有多少来自 VGGT / Track4World 的知识、多少来自多出的 query 容量尚不可分。[[Papers/2610-UNITAS|UNITAS]]（2026）在 policy 模式下让 action chunk 不 attend flow token、推理时跳过 flow 分支；其 LIBERO-Plus 消融（无预训练）里 scene-flow 损失只加 +0.73（85.74 → 86.47），承重的是 3D 位置编码（去掉后 81.35，相机轴 79.11 → 66.73）、action-flow 损失（去掉后 78.89）与历史（75.92），三者全去为 67.58。[[Papers/2609-WorldAgen|WorldAgen]]（2026）给出同一判断的另一面：去掉 world modeling 让 CALVIN 平均长度从 3.87 掉到 2.96，这是与 GR-1 / Seer 一致的训练期辅助效应；而它主打的测试时训练（在探索数据上做一步 LoRA 重建更新）只把 3.87 抬到 3.93，与 LoRA 秩扫描的 0.012 离散度同量级，LIBERO-10 的 75.5 → 79.0 集中在两个任务、另有一个任务掉 10 点，无 placebo 更新对照，"sim-to-real"实验只是加高斯噪声，文内数字也有多处前后不一致。四篇合起来的推论是：在操作基准上，世界模型的价值目前主要以训练期表征塑造的形式兑现，推理期把预测显式喂给动作专家是二阶项。这与 Key Takeaway #11 的"收益归接口形状"同向，也给 Open Problem 4 中"训练期塑造能否替代推理期显式前瞻"提供了第一批同 backbone 读数；四篇都只在自家基准上做，无交叉复现。

**设计空间被拆成受控变量之后，三条通行说法反转**。上面这些接法各自在自家基准上做消融，[[Papers/2609-OpenWAM|OpenWAM]]（2026）把 World-Action Model 的设计空间写成 `C(E, S, M)`——冻结视觉编码器、流骨干、可见性掩码——配一条无参数的组合规则、统一训练器与 WebSocket 评测协议，实现 6 种架构变体，并把参考实现 OpenWAM-α（Wan2.2-TI2V-5B + 1B ActionDiT，双系统联合自注意力加互相可见掩码，518.5M 帧 / 6,369 小时，80 维统一动作空间，128×H200 训约 7 天）与全部消融臂的 46 个 checkpoint 一并发布。

三条结论与流行叙事相反。其一，**最优的训练期掩码会随预训练规模翻转**：从零训练时"动作看视频"略优（92.39 对互相可见 92.15），而在具身预训练之后互相可见在三个 split 上全胜（+0.16 / +0.70 / +0.72pp），即在小预算下选出的接口设计未必能外推到大预算。其二，16 种异步去噪配置**全部输给同步对角线**（最好的异步 92.3 对同步 93.0），"先想象未来再反解动作"这套推理期规划叙事在这套实现里不成立。其三，具身预训练在分布内几乎不涨（+0.68pp），增益基本全在 OOD（+12.12pp）；预训练策略表进一步显示"两类数据都用"比"用什么顺序"重要得多（从零 87.00 / 14.50、只用机器人数据 88.50 / 23.80、两阶段 87.10 / 26.50、共同训练 87.68 / 26.62）。

代价是这些反转的统计基础极薄。全文没有任何误差棒、标准差或多 seed 重复，而掩码反转依赖 ≤0.72pp 的单次运行差值，同篇未对齐的表间差异本身就有 0.03–0.20pp。只有掩码一项在大预算下重测，骨干、编码器、架构族与调度都是在 600 小时预算、单一基准、从零训练的条件下选定后外推到 6,369 小时的；α 本身是效率解而非该研究自己的最优（三流 92.60 > 双流 92.36；14B 93.79 > 5B 92.39）。Avg 一列在两个基准上按任务数加权、在另两个上不加权且未声明，同一张表内的数字因此不同口径。笔记核查为 partial：两条"VLA 相对 WAM 的机制劣势"断言（视频潜变量监督注入额外优化信息、长时程预测累积误差）标 `unsupported`——λ_v 全程固定为 1.0、预测时域从未扫描，此处不采用这两条。其 LIBERO-Plus 69.2 在 13 个条目中排第 11，失分集中在 camera（33.8）与 noise（39.8），与 Fast-WAM（16.4 / 37.7）同一失效签名，作者归因于像素潜变量重建的脆弱性——这与上面 [[Papers/2609-LatentInterfaceTraining|LIT]] 把 OOD 崩塌归到视觉通路直连的诊断可以并置，但两者未交叉实验。

**World model 作为数据引擎**：[[Papers/2607-RynnWorldTeleop|RynnWorld-Teleop]] 用 40+ FPS 的 action-conditioned world model 实现"数字遥操作"——操作者 hand-pose 流实时驱动机器人 egocentric 视频合成，合成数据训练的 π₀ 可零样本迁移真机，数据饥饿的精细任务增强 +20pts。实际边界：仍需 1,800 条真机 demo 启动、跨 embodiment 需 per-platform 微调，是窄任务分布内的数据放大器而非"替代真机"；且高质量（FVD 550 / 2.8 FPS）与实时（40 FPS / FVD 1226）来自两个不同模型。

**World model 作为 policy evaluator**：[[Papers/2607-GigaWorld1|GigaWorld-1]] 把 surrogate 评估的成功标准从视频观感改为 **evaluator-world agreement**（同一 policy 在 real 与 world model 中 outcome / ranking / failure profile 是否一致），WMBench 2,989 对 paired rollout + 324K challenge rollout 的受控研究给出设计结论：evaluator 质量取决于 long-horizon action fidelity、可迁移物理先验与空间对齐 control（channel-concat pose map 的 Trajectory Accuracy 0.353 远超 ControlNet 0.257 / cross-attention 0.162），而非短期视频指标。关键警示：video model 对 contact-sensitive failure 有 optimistic bias——这是 policy evaluator 最危险的误差类型，false-success rate 应成必报指标。

**World model 作为 planner**：[[Papers/2607-WorldActionPlanner|WAP]] 把执行主体反转——VLM agent 提出子目标，action-conditioned world model 在想象中评估，policy 只作为被调用的工具执行已选中的方案，构成 propose → optimize → search 闭环。使这一反转在视频骨干上可行的是 pose-image conditioning：候选动作先经正向运动学渲染为骨架图像、再由 VAE 编码送入 Wan-T2V-1.3B（4 视角 2×2 拼图，21 帧 @7FPS 历史 → 20 帧 @20FPS 未来），从而绕开低维动作向量与视频生成骨干之间的接口失配。结果上，compositional LIBERO-Long 四设定 72/68/78/70，对照 π0.5 的 4/0/0/0 与 cosmos-policy 全 0；新布局六设定 88/86/90/66/84/78，baseline 多为 0；zero-shot Robosuite 80/76 对纯 VLM planner 的 58/22。消融阶梯从 56/28/46/32 起，依次加入 global optimization、local search、policy rollout imagination 逐级抬升；且 1 次想象即胜过带 ground-truth reward 的 BoN-8（60 vs 42）——在这一设定下想象比重采样更省。

这些数字的可比性有明确边界：WAP 使用 URDF、相机标定与硬编码 GRASP/RELEASE 原语，"72 vs 0" 因此是"带特权信息的模块化系统 vs 端到端 policy"的对比，而非 world model 单独的贡献；全文只有 Table 9 隔离了 world model 本身的增益。世界建模指标（+11.4% ID / +16.8% 泛化）是 PSNR 与 LPIPS 相对提升再取平均，论文自己的 limitation (g) 已承认该构造可疑。全部实验在仿真中完成，无真机；无 imagination horizon 扫描与误差累积测量；50 次 trial 无误差棒。

同一角色下的另一种取法是把 policy 整个拿掉。[[Papers/2606-PointWorld|PointWorld]]（CVPR 2026）保留"在预测里搜索"的结构，接口选择却与 WAP 相反：不预测像素、也不调用 policy，而是把 state 与 action 收进同一空间的 3D point flow——场景点的未来位移是 state，机器人自身点的未来位移是 action，后者由 URDF 经正向运动学生成（每个 gripper 约 300–500 点），于是动作表示与关节数、自由度、夹爪构型脱钩。骨干为 PTv3 + 冻结 DINOv3，H=10、每步 0.1 s，单次批量前向约 0.12 s，可直接充当 MPPI-MPC 的动力学模型。训练用约 2M trajectories / 500 小时（DROID + BEHAVIOR-1K，标注管线在 DROID 上恢复出超过 60% 的可靠 3D point flow）；DROID 测试集 ℓ2 mover 误差 PTv3-1B 0.0312 对 GBND 0.0390，而两者参数量差 957×；模型规模（50M–1B）与数据量（5%–100%）两条轴在 log 空间均近似线性；跨域迁移用 1/20 的迭代微调即超过 from-scratch specialist。真机 Franka 零样本 MPC 成功率从 Drawer 90 / Scarf 80 / Tissue Box 70 一直铺到 Book 20。

这条路线的边界与 WAP 不同类。主指标是 ℓ2 flow error 而非任务成功率，仿真 B1K 上已达 sub-centimeter mover 误差而真机零样本成功率仍散布在 20–90，"预测得准"与"做得成"没有在同一张表上闭合。任务点由人或 VLM 指定，系统不自行决定该跟踪哪些点。gripper-only flow 优于 whole-body flow，说明收益不随建模点数单调增长——这与 World Tokens 的排他路由、JEPA-WAM 的取层消融指向同一件事：预测什么、喂给谁，比预测得多更要紧。

**跨本体的接口之争：被预测的世界该以什么坐标接受动作**。上一条的读数（预测什么、喂给谁比预测得多更要紧）在动作这一侧有一个对称的问题：动作以什么形式进入视频骨干。现有取法已有五种且互不兼容——optical flow（[[Papers/2607-FlowWAM|FlowWAM]]）、3D point flow（[[Papers/2606-PointWorld|PointWorld]]）、图像平面稀疏点轨迹（[[Papers/2608-Hydra0|Hydra-0]]）、按注意力头分组的每臂 SE(3) 相对变换（[[Papers/2608-DreamXPhi|DreamX-Phi]]），以及把动作离散成与语言共享词表的码（[[Papers/2608-GalaxeaG05|G0.5]]，不经视频骨干）。

[[Papers/2608-Hydra0|Hydra-0]] 的诊断是：action-conditioned video world model 绑死在训练本体上，根因在于它们直接吃 native robot command——joint-space 指令本身编码机器人结构，同一条末端指令在运动学不同的机器人上产生不同的关节轨迹与可见连杆运动，两种表示都没有指定"图像平面上会发生什么运动"。它的接口是 N 条轨迹、每条含 H+1 个时刻的像素位置与可见性标记：有 URDF 与标定时由表面采样点经 link transform 传播再投影（部署时唯一路线，link transform 由 Isaac Lab 跑候选指令的 controller 与 physics rollout 产生），缺 URDF 的大规模数据上改用 AllTracker 稠密 track 加 SAM 3 grounded mask 切成 embodiment/object/unassigned 三类。训练期按 (None, Embodiment, Object, All) = (0.05, 0.40, 0.40, 0.15) 采样条件模式，Object 模式在推理时改喂"期望物体运动"就把同一接口反转成 world action model——只给 object flow，模型生成兼容的机器人运动，再由 action head 从 DiT latent 读出可执行指令。

这条线上最该带走的不是名次而是一处度量陷阱。作者自建的 baseline 是 Cosmos 2.5 原生 6D 末端动作，头条的 gripper EPE −90.40% / object EPE −60.16% 同时换掉了动作表示、video backbone（Cosmos 2.5 2B → Wan2.2 A14B）与 4-step 蒸馏三样东西；只换表示的受控对照是 34.28→13.80（约 −59.7%）与 13.23→6.27（约 −52.6%），量级小得多。更关键的是同表里零样本的 ATI 与 Wan-Move 在 gripper EPE 上分别是 4.62 与 4.67，比作者精调过的 Cosmos 2.5（34.28）好一个数量级，而它们唯一的优势是轨迹条件本来就以像素坐标给出——**gripper EPE 在相当程度上度量的是模型有没有照抄条件，跨表示比较这一列结构性地偏袒 flow 类接口**，object EPE 才是有信息量的那列。其 RoboLab 评测（5 policy × 6 task × 10 rollout，Pearson r=0.96 / Spearman 0.93 / MAE 5.7pp，按任务平均后复现全部五个 policy 排名）不能读作"world model 已可用于 policy evaluation"：action flow 来自录制好的真实末端轨迹（achieved-trajectory replay），policy 从不在生成的观测上被 query，作者在 Limitations 里也把评测限定为 open-loop；进入相关系数的点数 n 全文不自洽（正文写 "across policy-task pairs" 暗示 30，摘要与 contributions 读作 5），每点只有 10 次 rollout 使成功率被量化到 10% 步长、MAE 5.7pp 不到一个量化步。inverse mode 同样需要按原文而非摘要读：摘要称 "emergent"，而 object 条件是以 0.40 概率训出来的四种模式之一，world action model 还另做了 rank-32 LoRA 与 action/state head 的 post-train，真机只有单个 flexible-pipe-bending 任务的定性演示、无成功率与试验次数，contributions 一节自称 proof-of-concept。

[[Papers/2608-DreamXPhi|DreamX-Phi]] 走的是相反的抽象层次：把 PRoPE 的 group-action attention 机制从相机相对位姿迁到末端执行器，注意力头划成固定连续组、每臂一组，采用 identity intrinsic 使投影矩阵退化为纯 SE(3) 相对变换，于是同帧同臂的 patch 通过相对运动而非绝对坐标耦合；夹爪标量不能作 SE(3) 元素，另走 per-arm bias 注入，整条分支与预训练 self-attention 并行、adapter 与输出投影 zero-init。辅助监督（depth 分支、SAM3 mask 重加权、frozen V-JEPA 的 Gram 矩阵关系对齐）全部只在训练期作用，推理不需要 mask。值得注意的是它把 FlowWAM 式的 flow 接口降格为两个互补条件通道之一（robot-only optical-flow cue），主通道换成 PRoPE——这是对"optical flow 作为统一动作表示"的直接不同意见，而两者建在同一个 Wan2.2-TI2V-5B 底座上、识别出同一个"背景主导 loss"的问题（FlowWAM 用运动幅度加权、DreamX-Phi 用物体语义加权），却没有任何交叉实验。其结果为 WorldArena 2.0 Track 1 的 2026-08-12 快照上 31 个条目排第一（EWMScore-P 60.65），Track 2 的 Adjust Bottle 67.19% 并列第二。

三处边界必须与数字一起传播。其一，**论文自陈全文没有 matched ablation**——PRoPE、robot-only flow、depth 分支、SAM3 重加权、V-JEPA 关系损失、DMD 蒸馏六个组件一个都没被隔离，因此"结构化几何接口优于 token 化接口"这一最响亮的方法论主张目前只有整系统的 leaderboard 名次作支撑。其二，WorldArena 的分数必须连版本与快照一起引用：WA2.0 在聚合前按 ground-truth 参考值对 Dynamic Degree、Flow Score、Motion Smoothness 三项封顶（原文明载），而同一模型这两项在 WA1.0 下是 88.71 / 100.00、在 WA2.0 下变成 22.90 / 5.81；库内另有一处口径分歧的直接观察——FlowWAM 笔记记录的 WorldArena EWMScore 与 DreamX-Phi 表中同名条目相差 3.5–3.7 分，而两边的 Trajectory Accuracy 完全一致（CtrlWorld 48.20、IRASim 35.92），说明同一 benchmark 名下至少流通着两套聚合口径。跨版本或跨论文直接比 EWMScore 因此不成立（"WA1.0 与 WA2.0 不可比"是库内对上述封顶事实的推断，论文未作此陈述）。其三，Track 2 对 world model 质量的区分度明显低于 Track 1：Track 1 上 15.68 分的 EWMScore-P 差距只换来 Track 2 上 5.86 个百分点的策略成功率差距，而 Track 1 垫底的 IRASim 仍能拿到 61.33%——用 leaderboard 名次论证"该 world model 可作 policy 训练环境"需要格外小心。相机静止也是隐含前提：intrinsic 置为 identity 后通道里没有为相机运动留位置，移动/手眼相机未验证。笔记核查为 partial，其"WA1.0 与 WA2.0 不可比"一条标 `unsupported`，本 survey 只按上述方式记为操作建议。

这四种接口之间没有任何交叉实验——没有一篇在固定骨干、固定数据、固定评测的条件下把两种动作表示放在一起比。合起来的状态是**开放分歧而非收敛**：PointWorld 的 gripper-only flow 优于 whole-body flow、Hydra-0 的 gripper EPE 偏袒 flow 条件、DreamX-Phi 把 flow 降为辅助通道，三处读数指向的设计方向并不一致，而衡量它们的指标本身还未中立（见 Open Problem 6、7）。

2026-10 又出现一种取法：[[Papers/2610-UNITAS|UNITAS]] 把动作与场景变化都写成世界坐标系下的 3D 点轨迹（action flow / scene flow），配 world-aligned 3D 位置编码。1.7B 模型在 LIBERO 99.8、零样本 LIBERO-Plus 89.1（π0.5 85.7；相机轴 82.1）、RoboTwin 2.0 Clean 92.94 / Randomized 93.04（LingBot-VA 92.93 / 91.55），VLABench 成功率 56.2 但 IS 指标不是最好，真机两任务 90% / 80%。它相对 [[Papers/2606-PointWorld|PointWorld]] 的场景预测优势应读 Moving ADE（0.427 对 0.656），头条的"49%"来自 Static ADE；与视频 WAM 比 3D 轨迹精度时，后者经 SpatialTrackerV2 抬升到 3D，误差里含重建误差（最好的视频 WAM 为 Motus+STv2，Acc@1cm 35.66）。这组比较度量的因此是"原生 3D 接口"与"视频接口 + 外挂重建"的合成差，而非接口本身的差；多数基线数字的来源也未说明。另一条进路不换接口，而是在上下文里校准动作语义：[[Papers/2609-SyncWorld|SyncWorld]]（2026）在 Wan2.2-5B 动作条件视频世界模型前加 60 帧视觉校准前缀，再把校准蒸馏回历史，未见 LIBERO 场景上 LPIPS 0.049（不校准）/ 0.035（校准）对 Ctrl-World 0.137。差距的大头在不校准时就已存在，测试时校准只多 PSNR 0.4–1.0，训练时去掉校准的变体与 Ctrl-World 相当，骨干与数据的差异没有被分开；Met3R 的 Real 一列上 IRASim 反而最好。下游用途同样窄：GPC-Rank 策略改进只在按 oracle 余量挑出的 3 个任务上有效（π0 0.52 / 0.56 / 0.48 → 0.58 / 0.72 / 0.60，oracle 仿真器为 0.60 / 0.80 / 0.66），另外 3 个任务持平或变差（Ketchup −0.08），每段生成 15.6 s。两篇与 [[Papers/2609-H3World|H3-World]] 的冻结骨干下界是同一类问题：接口或校准主张都需要同骨干对照才能成立。

**这些接口主张共同缺一个下界**。[[Papers/2609-H3World|H3-World]]（2026）把 33B 的 MiniMax-H3 视频生成器改造成可交互世界模型，全程不加任何动作模块——8 个按键加 1 个相机速度标志被渲染成表驱动的英文复合从句（135 种合法组合），配单向出口的非对称注意力路由与 rank-32 LoRA（可训练参数占 0.199%，10,000 步，7,872 段片段约为其基础语料的 2%）。它最该被记住的不是这套改造，而是它自己跑的那个对照：**恒定动作下，冻结的 H3 加一句全局提示与适配后的 H3-World 给出几乎相同的方向分离度（301.8 对 300.5）**，适配买到的是时间上的绑定而非方向跟随——在切换调度下，冻结版的累计水平光流为 0.0 / −17.3，零 LoRA 版为 −0.1 / 0.0，而 H3-World 为 +52.7 / −106.0 且方向取反时对称翻转（−11.9 / +24.1、无响应、−58.7 / +121.0）。

这条对照对上面四种接口之争是直接可用的：任何声称"我的动作接口有效"的工作，都应先给出"冻结骨干加一句朴素提示"这条下界，否则无法区分接口设计的贡献与骨干本身已有的可控性。H3-World 自身的代价落在同一处——全文没有任何生成质量指标，唯一的定量工具是 Farneback 光流的均值与方差；被当作核心设计的非对称注意力路由从未被消融，因此"路由"与"仅靠 LoRA + 表驱动文本"两种解释未被分开；所有结论建在 8 个离散按键与固定第三人称相机上，与连续 SE(3) 动作的距离未被讨论。

**Planner 角色的第二个必要条件：latent 的度量结构**。把 world model 当搜索基底时，planner 消费的其实不是 latent 本身而是 latent 之间的距离。[[Papers/2608-DALeWM|DA-LeWM]]（2026）把这件事与通行的 latent 质量判据切开：latent 能否解码出任务量是 **information sufficiency**，planner 用的欧氏 goal distance 能否把候选动作序列按真实任务进展排序是 **decision-metric alignment**，后者是序性质而非数值性质，两者逻辑独立。据此给出两个可测诊断——Plan-Real Spearman（每个 held-out (start, goal) 对采 N=64 条候选，同时算 latent cost 与 simulator rollout 的真实 cost，取 rank correlation 后对 n=30 对求均值）与 CEM 分阶段 Spearman。方法侧只加 inverse-dynamics 与 demonstration-conditioned goal-action 两个**只在训练期存在**的辅助头，评测时丢弃，推理算力严格相同。

分离性证据很干净：PushT 一 epoch matched budget 下，四个非坍缩变体的 state / action / goal-action probe R² 分别挤在 0.89–0.90、0.86–0.89、0.77–0.80（差异 ≤0.03），online success 却跨 43 个百分点（LeWM 49.3±12.2 → DA-LeWM 92.7±1.2，中间 inverse-only 64.0±7.2、all-heads 71.3±4.2）。去掉 SIGReg 的坍缩对照从反面确认了 probe 的盲区：latent cost 的 max/min dynamic range 从 3–30× 塌到约 1.005×，planner 对每条 plan 拿到几乎相同的目标值，success 49.3→2.0、Plan-Real Spearman +0.280→+0.031，而 probe 只在这种彻底的信息丢失上才有反应（state R² 掉到 −6.14）。

但**这两个诊断解释不了这次提升的主要部分，论文自己把这写在正文里**。inverse-only 的 Plan-Real Spearman 最高（+0.420，30/30 为正）却只有 64.0% 成功率；CEM 的 elite 阶段所有变体的 Spearman 都在零附近（LeWM +0.036、inverse-only −0.089、DA-LeWM −0.011），Appendix 的局部几何检查同向（elite 邻域内 log 距离的 Pearson 只有 +0.050 到 +0.092）。增益的量级也依赖基线所处的位置：一 epoch 下 LeWM 在 PushT 只有 49.3%，而 published LeWM 是 96，到 epoch 10 时差距已缩到 2.7pp；对已发表基线的比较（Table 5）用的是 published 数字而非同预算复跑，DA-LeWM 只在 PushT 与 Reacher 排第一，Cube 落后 DINO-WM 5.3pp、TwoRoom 同时落后 DINO-WM 与 PLDM，而 Table 1 里 LeWM 一 epoch 的 TwoRoom（98.0）已高于 DA-LeWM 十 epoch 的 96.0。两个诊断本身也不可部署——它们需要在真实 simulator 里 rollout 每一条候选来拿真实 cost（PushT 上是 30 对 × 64 条，CEM 分阶段更是 15 对 × 300 候选 × 30 迭代），是评测期才有的特权信息；评测 goal 取自 held-out demonstration 中固定偏移的一帧，作者明说这保证 goal latent 落在数据分布内且可达，把"goal 是否可达"整块难度移到了方法之外。β 也非无条件有益：Reacher 上 β=0.3 回退到 78.0%，低于 LeWM 基线的 82.0%。可带走的是那条切分与那套内部对照纪律（同 backbone、同 CEM 预算、matched training randomness、辅助头评测期丢弃、失败的 R/V proxy 主动标注为 bug、Cube 上因大量并列而放弃 Spearman 而非硬报），不是 43.4pp 这个数。笔记核查为 partial。

**表示层与物理保真度**：上述角色都默认 world model "懂物理"，[[Papers/2607-PhiZero|Phi-Zero]] 直接测这个假设并给出分离性证据。其做法是 reason-then-render 而非直接生成像素——先用自监督学到的离散"物理语言"推理（FSQ levels (8,5,5,5,5,5)、25K 词表，4 秒视频压成 256 个符号，Qwen3-VL-4B 作 reasoner），再由 Wan2.2-5B LoRA 扩散解码器渲染。生成端指标领先：Physics-IQ Verified IQ-Score 41.2 > Cosmos3-Super 39.5 > Wan2.2-14B 32.2，PhyGround Physics 3.01，WorldModelBench Total 8.19。判别端却没有同步：IntPhys2 Overall 56.34 而 Hard split 仅 52.38（随机基线 50，V-JEPA 57.42），LikePhys 上刚体 29.14 最好而流体 53.15 倒数第三，WS-IoU 27.6 落后。"生成得像"与"判得对"在同一模型上分离，对把 world model 当 planner 或 evaluator 的两条路线都是直接风险——它们消费的正是判别能力。方法层的关键缺口是没有同数据同算力、仅移除中间表示的对照，21.2→41.2 的增益混淆了表示、数据与训练三个变量；该表示本身是有损压缩（256 符号重建 PSNR 28.9，Wan2.2 VAE 用 44,800 token 达 37.7）；其 "zero-shot" 迁移仍需按源域微调 tokenizer，4 秒固定视界靠滑窗自回归外推，且无代码发布。

**评测层：把"指令写明的"与"必须自行推断的"分开**。上述角色都默认 world model 会正确回应场景，而现有 world-model benchmark 绝大多数评的是 explicit instruction fulfillment——先指定 layout、相机轨迹、动作序列或交互后果，再检查它是否被实现。[[Papers/2608-WorldExam|WorldExam]]（2026）把"从初始状态可以推出、但指令里没有描述的后果"单列成一层：反应类任务只给一个触发用的 atomic control，刻意不写明场景应当如何回应（走上台阶时高度应随地形变化并保持接触、靠近障碍物应出现接触或绕行、进入他人社交距离对方应有反应）。全套为四个诊断层级（Visual Quality / Control Adherence / Spatial Consistency / World Reactivity）、8 个任务、1,474 个 case，覆盖 20 个模型（6 camera-driven / 7 action-driven / 7 language-driven）。跨范式可比性靠 interface adaptation 实现——同一控制意图分别适配成 SE(3) 相机轨迹、离散动作序列与自然语言；且只出两条 track、不出总榜，以免把"接口不支持"记成"做得差"。

两组结论值得进 mental model。其一，**能力沿接口分裂且互补**：dynamic-interaction track 上 action 接口的主体控制明显更准（Subject Control 55.47 / 49.75 对 language 最好的 37.28），却在反应类任务上大幅落后（Terrain 27.49 对 64.39、Object 33.75 对 75.96、Social 60.37 对 85.10、Physical 33.43 对 63.84），反转幅度远大于领先幅度。其二，**视觉质量与其余三层解耦**，且证据是多点位的：language-driven 一族的视觉质量均值挤在 79.64–81.04 的窄带里，任务均值却从 39.85 铺到 65.02；ReCamMaster / FantasyWorld 的视觉均值 80.97 / 80.23 对应的 Camera Control 只有 38.64 / 18.46；Kling 2.5 视觉均值最高（81.04）而 Goal Completion 仅 48.25。这与 [[Papers/2607-PhiZero|Phi-Zero]] 的"生成保真不蕴含物理判别"独立同向，并把它从单模型现象扩到跨范式规模。反应类的典型失败被描述为"被接触物体保持不变"或"主体直接穿过去"，与 [[Papers/2607-GigaWorld1|GigaWorld-1]] 从 policy evaluation 角度观察到的 contact-sensitive optimistic bias 落在同一处环节（contact），而两者的团队、数据与评测目标均不同。两者的失效方向是否一致，下面的 [[Papers/2608-WorldSimProbe|WorldSimProbe]] 给出了相反的读数。

适用边界同样清楚。最主要的问题是**接口范式与模型档次共线**：dynamic track 上的 action-driven 只有两个本地部署模型，7 个 language-driven 全部走 API backend，"action 接口 → 世界不反应"与"这两个特定模型 → 世界不反应"在这份数据里分不开。范式内方差还大于范式间差距（language-driven 的 Kling 2.5 任务均值 39.85 低于 action-driven 的 LingBot-World 39.91），"language 接口更会反应"实际由三个最强系统撑起。四个反应类任务的 ground truth 是 checklist，由 LLM 起草、image-conditioned refiner 改写后定稿，人工只筛初始图、未审核 checklist 本身；judge（GPT-5.5）只看 10 帧均匀采样，且"无法核实"一律记为不满足，而画质更差的模型更容易触发这条规则。两项可靠性检查（与人一致性 Spearman 0.8614、换重建后端后范式内排名不变）做了，但分任务最弱的 Social Interaction 只有 0.7019。此外 reactivity 层实际只有 9 个模型、Goal Completion 只有 7 个，每个 case 只生成一次，数据与评测工具包尚未发布。原文一致性已核查，库内暂无独立复现。

**同一层的第二把尺子：把"动作是否被实现"从"世界是否反应"里拆出来**。[[Papers/2608-WorldExam|WorldExam]] 问世界会不会对没写明的事作出反应，[[Papers/2608-WorldSimProbe|WorldSimProbe]]（2026）问那个反应有没有被真实执行的动作在物理上支撑，并把两件事写成一条可检验的契约（Observable Simulator Contract）：生成的 agent motion 要对应 supplied action（action-realization），environment response 要由已实现的 motion 与初始环境状态支持（interaction-response）。两条都不可直接观测，于是全部改写成受控干预下的可观测后果——五个 probe suite、18,608 个 instance（RoboTwin 5,498 / ManiSkill 6,610 / LIBERO 6,500）、6 个开源 ACWM，每个 instance 六模型共享同一初始观测、动作流、simulator seed 与三个 diffusion seed。

先说契约的前一半。action realization 本身就在退化，而这一层在既有 world-model benchmark 里基本没有位置。把 donor task 的动作流放进 receiver 场景执行，六个模型的 fidelity 随 receiver–donor 运动失配整体下降（平均 Spearman ρ=−0.433）；同一 episode 换执行风格——expert、5 名 human teleoperator、π0.5 的 early 与 late checkpoint——六个模型在 late checkpoint 上一律比 early 高 10.8–16.1 分。两者指向同一机制：动作一旦偏离熟悉轨迹，模型就滑回 scene/task 关联的运动先验。跨平台排名一致性 ρ=0.695，且 action-injection 与 unified action–video 两类架构都横跨高低名次，说明这不是某种接法特有的问题。

契约的后一半与 WorldExam 撞出一处方向冲突。WorldSimProbe 在 simulator 验证过的**无接触**场景里追踪目标物体是否被移动，三种触发的跨模型均分为 distractor 75.0、spatial proximity 54.5、appearance-induced false contact 38.6；支撑其设计的 audit 更硬——50 个 grounding failure 里 50/50 全是 false positive，无一例 omission。WorldExam 记录的典型反应类失败恰恰是 omission（被接触物体保持不变）。方向相反，而相反的来源是可以指出来的：**两个基准按构造只能看见对方看不见的那一半**——WorldExam 的 case 是"接触应当发生"，只能罚漏；WorldSimProbe 的 case 是"接触不应发生"，只能罚编。模型群体也不同：WorldExam 的 reactivity 层混入大量 API 通用视频模型，WorldSimProbe 的六个全是按各 simulator 官方 split 微调的 in-domain ACWM。因此能保留的共识只有"contact 是共同失效环节"，"world model 倾向于漏掉接触"这一条应记为争议。对下游用途，两个方向的含义并不相同：漏掉接触会让 planner 低估动作后果，编造接触会让 evaluator 高估成功——后者与 [[Papers/2607-GigaWorld1|GigaWorld-1]] 的 contact-sensitive optimistic bias 同向。

judge 的判定规则本身也参与结果。在 750 个人工标注 rollout 上，RMFA 这类基于光流的自动指标与人工分级的 ρ=0.750，而 VLM 二元判断只有 0.450——VLM 对 91.7% 的样本判"动作被跟随"，人类只判 42.2%。与 WorldExam 那条"无法核实一律记为不满足"的保守规则放在一起，同一批生成结果的分数可以被判定规则推向两端。这不等于"VLM 不能做 judge"：WorldSimProbe 自己在 T5 用 Qwen3-VL-8B 判 interaction primitive，与多数人工标签一致率 94–97%。区别在任务粒度——细粒度的二元 action-following 判断上 VLM 系统性乐观，primitive 识别则可靠。

对评测口径最直接有用的一条在下游：用各 ACWM 生成的数据训 policy，standard 轨迹下成功率挤在 78–86% 难以区分，OOD 轨迹下分离成 53 / 34 / 21% 且与 probe 排序一致——以成功率为导向的评测会把熟悉控制之外的 fidelity 差异整个抹掉（见 Open Problem 7）。边界：T4 的接触判据依赖 TAPNext++ 追踪与位移阈值；T5 的 shake 一项六模型全在 0.0–1.2，在当前模型档次上区分度接近于零，而模型间均分区间仅 17.7–21.8，primitive 之间的差异大于模型之间；六个被测模型均为开源 ACWM，不含闭源与通用视频模型；下游实验只在单个 RoboTwin task 上完成。原文一致性已核查，库内暂无独立复现。

**可执行的世界表示：把状态与规则搬出像素**。上面几条路线都在视频生成骨干内部解决问题，2026-08/09 出现两篇把世界状态整个移到代码里的工作，而两者犯了同一个方法论错误。[[Papers/2608-CodeAsWorld|CodeAsWorld]] 把世界写成可执行表示（物理组成 / 动态演化 / 视觉外观）——MuJoCo 的 `scene.json` 加一套 SDK——并用 propose–instantiate–execute–render–verify 的发现循环（K=5）自动扩充；通过验证的世界能导出精确的世界空间物理量，直接充当 GRPO 的监督信号。9B 模型在其 QuantiPhy-validation 上平均 MRA 55.4 对 Gemini-3.1 Flash 的 54.8，27B 推理档 58.6。[[Papers/2609-ProgrammableWM|ProgrammableWM]] 走得更远：一个轻量引擎按编码 agent 写出的可执行程序维护由实体、属性、关系与规则构成的规范世界状态，预训练视频模型被降格为渲染器，两者由状态增强的 3D OBB 确定性编译成像素对齐的身份 / 语义 / 方向控制图，驱动挂在冻结视频骨干上的结构化空间 ControlNet；其 CombatStateBench（50 段片段）上 Count Acc 94.00 / State Acc 98.00，对照的两个视频世界模型为 40.75 / 8.00 与 32.00 / 58.00。

两篇的问题是同一个：**长篇论证了表示的选择，却一个表示对照实验都没做**。CodeAsWorld 的 §2 系统论证代码优于像素、3D 与语言，而全文没有任何表示对比，几篇最相关的代码化世界工作也不在对照表里；发现循环的收益从未与下游分数连起来，正文的发现分析用的还是运动学回放的动画引擎，物理引擎被放进附录。ProgrammableWM 全文零消融，而它那些稠密的像素对齐控制图本身已经编码了"哪个实体在哪里、是否已死亡"，因此头条表度量的是 ControlNet 有没有跟随自己的条件，而不是显式引擎是否优于隐式状态——一个不含任何引擎、直接喂同样手写 OBB 序列的系统会得到相同分数。其分母也需要看清：Count 摊在 400 帧上，State 摊在 50 次死亡事件上（最小增量因此是 2pp，98 对 58 实为 49 次对 29 次），四项 VBench 指标里有两项基本持平。两篇里真正耐久的是 ProgrammableWM §2 的一条论证——训练期可以从已实现的动力学里抽取表示，推理期却必须从一个状态转移主动构造它，因此"训练时可得"不等于"推理时可写"——而这条论证全文未做实验检验，应记为待检假设。两篇的核查状态均有内部不一致：CodeAsWorld 的 Table 4 宏平均实为 51.9 而正文印 50.9，正文自称的 56.8 与两张表的 55.4 不符。

同一取法的第三个实例把引擎与渲染器的分工写得更干净，但把评测重心移到了 agent 侧。[[Papers/2610-AgentGarten|AgentGarten]]（2026）由代码引擎持有显式状态与规则，一个共享的神经渲染器（Cosmos 3-Nano 加 Adversarial Forcing）把引擎输出的深度与法线渲染成第一人称帧，单张 H100 上 36.5 FPS（每 16 帧块 438.8 ms）；回放一致性只给了 L2 误差（SGF 3.99% 对 SDPA 的 0），没有任何定量视觉指标。agent 侧的证据是捉迷藏：一个带 Markdown playbook 的预训练 agent 在第 4 轮学会搭掩体、第 10 轮学会用斜坡，论文把它与 OpenAI 2019 年需要约 25M / 100M episode 的 RL 结果并列——但两者的学习对象不同（playbook 文本对策略权重），这不是一个样本效率比。另外四个世界各只跑 4 轮 × 1 episode（牧犬 13 → 19、搭桥 71 → 41 s、牧羊 60 → 88.3、采石 30 → 90.9），单 episode 读数无法与噪声区分。它与 [[Papers/2604-AgenticWorldModel|AgenticWorldModel]] 的 L2+L3 提示级演化、[[Papers/2511-DreamGym|DreamGym]] 的合成经验在问题设定上相邻，三者没有互相对照；CodeAsWorld / ProgrammableWM 共同缺的那个表示对照在这里同样缺席，渲染器被 agent 利用的风险也未被测量。

对象中心动力学模型这一侧则给出一份可直接复用的对照清单。[[Papers/2609-SparseResidualWM|SparseResidualWM]] 用逐物体变化门加残差增量头对抗单体 MLP，在 3–8 物体的 MuJoCo 桌面推动上整体 L2 好 2.5–4.6 倍、参数少 8.6–11.1 倍；但作者自己把误差拆成"变化的"与"不变的"之后，优势几乎全部来自不污染静止物体——只看被推动物体，N=8 时稀疏模型 0.466 对 no-op 的 0.470（差 0.9%），N=5 为 0.426 对 0.446，而整体 L2 在 N=8 时稀疏模型的 0.081 与 no-op 的 0.081 完全相同；H=20 的展开在每个 N 上都劣于 no-op。稀疏性也不是涌现的，而是由特权仿真掩码监督出来的（λ_s 扫描显示稀疏 F1 在 λ_s=0 时最高），效率是参数意义上的而非墙钟意义上的（稠密模型的 CPU 延迟反而更低，0.04 对 0.19–0.20 ms）。它留下的五条检查清单可以照搬到任何结构化动力学模型上：报 no-op 基线、把误差按"是否变化"分解、给离散组件做 oracle 诊断（此处喂入真值掩码几乎不改变被推动物体的误差，0.466→0.474，说明瓶颈在增量回归而不在变化检测）、给规划报随机动作下界并给出逐 seed 数字、给学出来的判别组件配一个零参数的平凡规则对照。

**关键工作**：

1. **MultiWorld**（2026）：
   - Multi-agent multi-view video world model
   - Multi-Agent Condition Module 实现精确多 Agent 控制
   - Global State Encoder 保证 multi-view consistency
   - 应用于 multi-player games 和 multi-robot manipulation

2. **HY-World 2.0**（2026）：
   - 多模态 3D 世界生成（text/image/video → 3DGS）
   - WorldNav 模块支持 3D scene understanding + planning
   - 开源 SOTA，与 Marble 相当

3. **World Model Survey**（2026）：
   - 提出 Levels × Laws taxonomy：L1 Predictor → L2 Simulator → L3 Evolver
   - Physical / Digital / Social / Scientific 四类 domain
   - 400+ 工作综合分析

**优势**：减少 real-world interaction cost；支持 counterfactual planning；可用于 safety verification。  
**局限**：Model accuracy 限制 planning horizon；多 Agent 交互建模复杂；WAM 推理开销大且普遍回避报告（RynnWorld-4D 前向 890ms / 9Hz，FlowWAM 无 latency 数字）——"训练期消费、推理期删除"的接法已给出一条可行答案（World Tokens 61.85 ms、JEPA-WAM 85 ms、MobileWAM 938 ms），代价是放弃推理期的想象与搜索；action 与 imagination 的同步性可被攻击（[[Papers/2607-BadWAM|BadWAM]]，见路线 6）；evaluator 用途下对 contact-sensitive failure 有 optimistic bias（GigaWorld-1）；planner 用途下增益尚未与特权信息（URDF / 相机标定 / 硬编码抓放原语）分离（[[Papers/2607-WorldActionPlanner|WAP]]）；生成保真与物理判别可在同一模型上背离（[[Papers/2607-PhiZero|Phi-Zero]] 于 Physics-IQ 领先却在 IntPhys2 Hard 接近随机）；视觉观感与控制/反应能力在跨范式 20 模型规模上解耦，且 contact 与场景反应是共同失效点（[[Papers/2608-WorldExam|WorldExam]]）；**动作是否被忠实实现是比"世界是否反应"更靠前的一层，且同样在退化**——动作偏离熟悉轨迹时六个 ACWM 一致滑回运动先验（[[Papers/2608-WorldSimProbe|WorldSimProbe]]，ρ=−0.433 / late-early 10.8–16.1），而 contact 失效的**方向**在库内存有争议（WorldExam 记录 omission，WorldSimProbe 的 audit 是 50/50 全为 hallucination，两者的 case 构造只允许各自看见一半）；自动判定规则本身影响结论（VLM 二元 action-following 判断对 91.7% 的样本判正，人类 42.2%）；**新增预测通道的边际收益归因不清**——[[Papers/2607-STWAM|ST-WAM]]（DINO 未来）与 [[Papers/2607-N0TWAM|N0-TWAM]]（触觉未来）的消融同向显示新加的那条预测通路不是主要收益来源（见路线 9）；**动作以什么坐标进入视频骨干仍是开放分歧**，optical flow、3D point flow、图像平面稀疏点轨迹与每臂 SE(3) 四种接口之间无任何固定骨干、固定数据的交叉实验，且衡量它们的指标本身偏向特定接口（[[Papers/2608-Hydra0|Hydra-0]] 的零样本轨迹条件模型在 gripper EPE 上优于精调的原生动作 baseline 一个数量级，说明该列主要度量"有没有照抄条件"），[[Papers/2608-DreamXPhi|DreamX-Phi]] 更是自陈零 ablation、五个组件的贡献一个都未隔离；planner 用途下还多一层要求——latent 编码了任务量不蕴含 planner 消费的那个距离能把候选按真实进展排序，而现有的 linear probe 只对彻底坍缩有反应（[[Papers/2608-DALeWM|DA-LeWM]]：四个非坍缩变体 probe R² 差异 ≤0.03，online success 跨 43pp）。~~与 VLA 结合的方式仍 unclear~~——2026 年已由 WAM 路线给出可行答案，RoboTwin 2.0 上 WAM（ABot-M0.5 94.1 / FlowWAM 92.9）超过纯 VLA baseline。2026-09 又添三条方法论层面的限制：**小预算下选出的设计未必外推**（[[Papers/2609-OpenWAM|OpenWAM]] 的最优可见性掩码在具身预训练前后翻转，而全部反转依赖 ≤0.72pp 的单次运行差值）；**动作接口类工作普遍缺一条冻结基线**（[[Papers/2609-H3World|H3-World]] 的恒定动作对照里冻结骨干加一句提示即得 301.8 对适配后的 300.5）；**把世界状态搬进代码的两篇都没做表示对照**（[[Papers/2608-CodeAsWorld|CodeAsWorld]] 零表示对比、[[Papers/2609-ProgrammableWM|ProgrammableWM]] 零消融且其控制图已编码答案），而对象中心动力学一侧连 no-op 基线都能追平结构化模型在被推动物体上的误差（[[Papers/2609-SparseResidualWM|SparseResidualWM]] 0.466 对 0.470）。上下文长度是 WAM 作为 policy 的另一条代价轴——per-chunk 延迟按 74.6 → 341.0 ms 随历史线性增长，而长历史的收益只在因果预训练下出现（[[Papers/2610-LongWAM|Long-WAM]]）。推理期显式条件化的边际收益普遍只有数个点（[[Papers/2610-WAVE0|WAVE-0]] 约 +2、[[Papers/2609-FOCAL-VLA|FOCAL-VLA]] +4.9），而训练期辅助监督已拿走大头，因此为推理期世界模型支付的延迟（WAVE-0 +18.8 ms，287.1 → 305.9 ms）需要单独核算。

---

### 4. RL for Embodied Policy 路线

PEAR 在仿真中训练按接口行动的策略。YAM 真机试验的两类任务都在仿真训练中出现过，最强设置完成 18/30 次。因此这个结果检验的是已学任务跨物理载体的迁移，未见目标的泛化需要单独比较。[[Papers/2611-PEAR#Evidence Ledger|PEAR C1–C3]]

**代表论文**：LongNav-R1 (2026)、ARPO (2025)

**核心思路**：将 imitation learning 的 single-step supervision 转向 trajectory-level RL optimization，直接优化 long-horizon success。

**关键工作**：

1. **LongNav-R1**（2026）：
   - Multi-turn RL formulation for VLA navigation
   - Horizon-Adaptive Policy Optimization 解决不同轨迹长度 advantage 估计失真
   - 仅用 4,000 rollout 将 Qwen3-VL-2B success rate 从 64.3% 提升到 73.0%
   - Real-world zero-shot navigation 验证泛化性

2. **ARPO**（2025）：
   - End-to-End Policy Optimization with Experience Replay
   - 基于 GRPO 的 RL framework
   - 在 OSWorld benchmark 上取得 80% success rate

3. **[[Papers/2609-RealTimeExpoFT|Real-Time EXPO-FT]]**（2026）：
   - 把慢生成与快反应拆开——基础策略异步提前采样候选动作块，零延迟的编辑策略在执行时依据最新观测加一个有界增量，动作 critic 从 64 个候选（32 基础 + 32 编辑）中选一个；噪声级过滤对 32 个高斯种子打分，使每次备份只需一次基础策略解码
   - Kinetix 4 步延迟下平均 96.2%（EXPO-FT w/RTC 81.7、DSRL w/RTC 76.1、零延迟 RLPD 81.4、零延迟 BC 90.7）
   - 真机 DROID 单臂四个动态任务 × 30 次试验：29/30，对照 EXPO-FT w/RTC 25/30、DSRL w/RTC 20/30、SFT 12.5/30

最硬的一条读数不在摘要里：**延迟无感知的 RL（EXPO-FT 18.8/30）与一个只加了实时动作分块的无 RL 策略（SFT w/RTC 18.0/30）基本打平**，因此在动态任务上延迟感知是 RL 能起作用的前提，而不是叠加在 RL 之上的增量；该文自身的新机制在延迟感知基线之上再加 +4.0/30。三处边界须一起记：摘要所称"在 10 个环境中全部最优"只在一条排除了 BC 与实时分块基线的 0.95× 容差带下成立，逐格严格取最大值是 6/10（含全部列）或 7/10（只比 RL 方法），笔记据此标 `contradicted`；其编辑策略的 Markovian 性质只有一句断言、无推导也无条件，编辑幅度 β 从未扫描；Kinetix 一侧根本没有 VLA，基础策略是基于状态的流匹配策略，四个真机任务中有三个在 67 ms 之上人为再加了 100 ms 延迟。单格 30 次试验、无 seed、无误差棒、无代码。

世界模型也可以充当 RL 后训练的想象环境，而增益几乎全部来自"在哪里想象"。[[Papers/2609-WISE|WISE]]（2026）用一个冻结的动作条件多视角世界模型（Open-Sora 骨干、DROID 训练），由 DINOv2 特征上的调度器只在与交互相关的状态触发想象，每处展开 M 个候选、由三头奖励模型打分，再把组内相对优势加权到第一段真实上下文 chunk 的 flow 损失上。MimicGen 五任务上 π0 49.7 → 59.5（DPO 53.8），π0.5 52.3 → 60.2。承重的是调度消融（同三任务）：在全部 138 个状态上想象只得 60.4，与基座 57.8 相近；均匀或随机选 28 个状态为 61.1 / 59.1；WISE 的调度在同样 28 个状态上 68.3，GPU 时 2.61 对全量想象的 11.45。任何简化版奖励都只在基座的 0–2 点内。缺失的对照恰好落在承重处——没有按夹爪开合一类零成本规则选状态的调度器，基线的计算预算也未报告；真机 π0 Gen 四任务 × 20 次 42.5 → 68.8。长程 credit 的另一种来源见路线 1 的 [[Papers/2610-CaPtain|CaPtain]]：用仿真特权状态 critic 逐请求分配 ΔV，测试时移除。两者分别依赖世界模型保真度与仿真特权信息，都缺 outcome-only 的同预算对照。

**优势**：直接优化 long-horizon success；credit assignment 更准确；适应 distribution shift。  
**局限**：需要大量 online interaction；RL training stability challenges；reward design sensitive。延迟与 RL 不是两条独立的轴——在动态真机任务上，不处理推理延迟的 RL 后训练与完全不做 RL 的策略成绩相当（[[Papers/2609-RealTimeExpoFT|Real-Time EXPO-FT]] 18.8/30 对 18.0/30），因此"RL 带来多少增益"这一问题在未声明延迟处理方式时无法回答。延迟的另一种处理方式留在策略结构内部——路线 2 的 [[Papers/2609-VLAFeedback|VLA-Feedback]] 用去噪最后一步在 2 ms 内消费最新观测，与此处的动作空间编辑解决同一个时间差问题，两者尚无共同基准。

---

### 5. Cross-Embodiment / Multi-Agent 路线

ACAP 把不同控制组分给常驻 coding agent，主 Agent 仍可接管动作。真机对照的任务均衡耗时由 19.04 降至 13.67 分钟；成员使用更轻的推理配置，因此相对单 Agent 的总差值还包含模型调用成本。[[Papers/2611-ACAP#Evidence Ledger|ACAP C1–C2、C11]]

**代表论文**：RT-X (2023)、OmniActor (2025)、MultiWorld (2026)

**核心思路**：训练可跨不同 robot platform 迁移的 universal policy，或在 multi-agent 场景中实现 coordinated control。

**关键发现**：

1. **RT-X Cross-Embodiment**：
   - 在 22 种 robot 上联合训练
   - Positive transfer：cross-embodiment training 提升所有 single-robot performance
   - 统一 action representation 跨不同 morphology

2. **OmniActor GUI + Embodied Unified**：
   - Layer-heterogeneity MoE 解决 GUI 与 embodied data conflict
   - 浅层共享参数利用协同效应，深层分离参数消除冲突
   - GUI task accuracy 92%，Embodied task success rate 87%

3. **MultiWorld Multi-Agent**：
   - Multi-Agent Condition Module 实现 precise multi-agent controllability
   - Global State Encoder 确保 multi-view consistency

4. **[[Papers/2609-ZETA|ZETA]]——零样本的两种定义不可混排**（2026）：
   - 把"零样本跨本体迁移"拆成 **strict**（目标本体从未出现在任何训练阶段）与 **pretrain-exposed**（目标本体在预训练语料里出现过），并据此重新归类既有工作
   - 其余变量全部固定（π0.5 式 MoT、640K 预训练预算、`T_pre ∩ T_post = ∅`），14 个留出目标（7 仿真 + 7 真机）、四类偏移（外观 / 夹爪 / 臂 / 全部），每模型 6,300 次仿真 rollout × 3 次运行并报标准差
   - 四个可控因素的效应量：局部 EEF-Delta 的状态与动作表示 +≈15pp（60.3→75.7）、源本体多样性 +≈18pp、辅助共同训练 +≈7pp（75.7→82.3）
   - **只要在预训练里放进 5% 的目标本体数据就值 +13.4pp**——这个量级说明两种口径下的数字不可混排

其"局部表示优于全局表示"的 +15pp 需要按分轴读：外观偏移 +3.7、夹爪偏移 −4.3、臂偏移 +35.8、全部偏移 +26.5，总增益基本来自把两个 GoogleRobot 平台从 0–10 救到 50–79，因此更像是修掉了一个基座系约定不匹配的失效模式，而非表示选择的普遍优势。真机侧每格 10 次试验、单次运行、无标准差，且其排序与仿真相左（真机上全局表示的辅助共同训练 45.7 高于局部表示的 42.9）；512 个"源本体"实为单个 Franka 模板的程序化扰动，因此"多样性"的口径比字面窄；仿真到真机的对应关系未被验证，无代码。

**优势**：减少 per-robot training cost；skill transfer between platforms；multi-robot coordination。  
**局限**：Morphology gap 难以完全消除；不同 robot 的 action space normalization 复杂；**"零样本"这一标签本身尚无统一口径**——目标本体是否出现在预训练语料里值约 13.4pp（[[Papers/2609-ZETA|ZETA]]），不声明口径时跨论文的零样本数字不可比较。动作词表这一侧同样分裂：跨本体 RVQ（[[Papers/2608-GalaxeaG05|G0.5]]）、残差 VQ-VAE（[[Papers/2510-VQVLA|VQ-VLA]]）、ActionPiece 式统一词表（[[Papers/2609-PhysBrain15|PhysBrain 1.5]]）与 80/100 维统一连续动作空间（[[Papers/2609-OpenWAM|OpenWAM]]、[[Papers/2608-ZimaBlue|ZimaBlue]]）之间没有固定骨干、固定数据的交叉实验。

---

### 6. Safety & Reliability 路线

镜面场景会同时改变外观与碰撞几何。RoboDojo-Mirror 在相同布局下加入同形的非反光板，观察到部分仅在镜面失败的配对回合从未碰板。这为视觉诱导的错误提供了可区分的行为证据；仅凭接触日志仍无法识别策略内部如何估计深度。Aegis-VLA 提供另一种诊断：离线学习修正何时获准，并分别测试重新训练与部署时关闭门控，两种消融回答的问题不同。[[Papers/2611-RoboDojoMirror#Evidence Ledger|RoboDojoMirror C3–C6]] · [[Papers/2611-AegisVLA#Evidence Ledger|AegisVLA C5–C8]]

**代表论文**：VLA Safety Survey (2026)

**核心思路**：系统性分析 VLA 在 physical deployment 中面临的 unique security threats，建立 training-time/inference-time defense framework。

**Threat Taxonomy**（VLA Safety Survey）：

| Timing | Threat Type | Description |
|:-------|:------------|:------------|
| Training-time | Data Poisoning | Manipulation dataset 被注入恶意轨迹 |
| Training-time | Backdoors | 特定 trigger 触发危险行为 |
| Training-time | Configured Failure Trapping（[[Papers/2608-TrapVLA\|TrapVLA]]，2026 新增） | 后门的目标从"让策略失败"变成"指定失败的形状"——文本前缀触发、按偏移量 Δ∈R³ 参数化出提前闭合 / 提前张开（时序）与抓取偏移 / 释放偏移（空间）四种失效；干净任务成功率的下降落在种子噪声内（96.8 对 98.4），留出成功率回归测试因此没有鉴别力 |
| Inference-time | Adversarial Patches | 视觉输入被扰动导致错误 action |
| Inference-time | Cross-modal Perturbations | Vision + Language 多模态攻击 |
| Inference-time | Semantic Jailbreaks | 指令被精心设计绕过 safety constraint |
| Inference-time | Freezing Attacks | DoS-style attack 阻止 robot 响应 |
| Inference-time | World-Action Drift（[[Papers/2607-BadWAM|BadWAM]]，2026 新增） | 有界视觉扰动使 WAM 的 action 与 imagined future 解耦，black-box query 攻击把 LIBERO 成功率 96.5%→43.1%；imagination-preserving 变体保持"梦境正常"实现隐蔽攻击，简单 augmentation-consistency detector 召回仅 13-21% |

**Defense Mechanisms**：
- Training-time：data validation, adversarial training, certified robustness
- Runtime：safety-aware policy, monitoring & intervention, unified safety architecture

**训练期后门的目标从"失败"变成"指定的失败"**。[[Papers/2608-TrapVLA|TrapVLA]]（2026）把 VLA 后门重述为 Configured Failure Trapping：攻击者不只要策略出错，还要它按预先设定的时序或空间形状出错，判据是末端偏移与目标偏移的 ℓ1 距离小于 γ=0.03。Trap-LIBERO 与 OpenVLA-OFT 上四种失效的攻击成功率为 98.7 / 98.9 / 95.8 / 94.1，对应干净成功率 96.8 / 98.8 / 92.9 / 92.4（良性模型 98.4 / 97.6 / 97.9 / 94.5）；真机 π0.5 加 ROKAE 六轴、两任务各 30 次试验为 97.0 / 99.2。

三处读数对防御侧直接相关。其一，**时序类失效比空间类难注入得多**——朴素时序后门在 Object 上只有闭合 23.4 / 张开 0.0，而空间类是 97.4 / 97.8，这条差异在 π0.5 上消失（朴素 95.3 与 TrapVLA 95.8 基本持平），说明可注入性依赖底座而非攻击方法本身。其二，触发器是一句读起来自然的文本前缀，现有检测手段几乎全部落空：ONION 在默认阈值下只召回 2.7%（4/148），把阈值推到 56.8% 的代价是改写了 94.6% 的干净指令；零样本 LLM 判别在 185 条指令上召回 0.0%；最大 NLL 增幅只有 0.24，同义替换的代价仅 0.8–1.6pp。其三，中毒比例的响应是非单调的（68.6 / 82.4 / 10.2 / 86.8 / 93.2），因此"降低中毒比例即可降低风险"这条直觉不成立。论文未提出任何防御，也没有伦理声明与局限章节；全部消融只在一个 LIBERO 子集加一种后门类型上完成，触发器的自然度未做人工评估。

**Runtime 执行鲁棒性**（2026 新证据）：[[Papers/2607-RobustExecAgenticRL|RobustExec]] 在冻结 policy（OpenVLA/π₀/π₀.₅/DP 均适用）之上用 PPO 训练轻量高层 MLP，依据 proprioception-only 执行质量指标（短期卡滞/抖动 + 对成功参考轨迹的长期漂移）在 {Execute, Retry, Repair, Reset} 中调度、回滚到历史 nominal state；LIBERO 扰动设定平均最高 +39.2。边界：纯仿真、缺规则阈值 baseline，且回滚只恢复机器人不恢复世界状态——不可逆失效（物体打翻、液体）仍无解。[[Papers/2607-BadWAM|BadWAM]] 的对应启示：WAM 的 runtime monitor 应检查"当前 action 能否实现 predicted future"（action-imagination consistency），而非给 future video 打 realism 分。

[[Papers/2608-Zetta|Zetta]]（2026）把同一处（冻结 policy + 高层调度）推到 action 频率，并且换了监控者的载体：RobustExec 的调度器是一个学出来的 MLP，Zetta 的 critic 是一段由离线 agent 写出来的代码，逐 action chunk 产出结构化 proposal，Orchestrator 裁决是否切出 VLA 执行 recovery skill，并按 re-entry contract 交还控制权。这样 critic 的开销与 VLA 推理开销解耦——对照的 RPent 每个决策点调一次 LLM，392–513 s/episode，而 Zetta 把 agent 整体挪到离线。critic 与 recovery 本身由 rollout-batch 层生成：失败聚类加逐层因果诊断产出候选，iteration 层用 cluster 全通过与 held-out ΔSR 双闸门决定是否入 skill memory，其中 outcome 侧接的是环境官方谓词而非 LLM 自评。配套的 Z-Infra 把 agent 逻辑与环境/模型 worker 池解耦（VLM 与 action expert 拆进程、中间激活走 CUDA IPC，平均推理延迟降 53%），吞吐从 1.72 提到 35.1 episodes/min——把"演化速率受限于采样而非 idea"这个判断当成工程问题来解，这条线上少见。结果为 RoboCasa 18 任务 macro-average 73.56%→93.56%（冻结 GR00T N1.5）、LIBERO-Pro 全部 40 个 task-setting pair 32.00%→71.13%（冻结 π0.5）。

该结果不支持"增益来自闭环治理"这一归因。两张成功率表里唯一的非 Zetta 行就是自家的 frozen base policy，既没有把自己降级成 episode 级反思跑一遍，也没有任何既有 open-loop harness 入表；三条 loop 一条都没有单独消融，全文无 ablation 章节。更关键的是没有 budget-matched 对照：Zetta 相对 pure VLA 至少多了额外执行步数与 bounded retry、以及 base policy 之外的外部工具（GraspGen 抓取位姿、CAP 稳定放置、motion planner、segmentation），baseline 一样都没拿到，而演化消耗的 rollout 数、agent 调用数与 wall-clock 一概未报。摘要标的 90.8% 是 Goal 两个 setting 的均值，全量口径 71.13% 写在正文里；本该最能证明这套方法的 LIBERO-10 恰恰最弱（S setting 40.0%，四对任务从 0% 停在 0%）。还有一处决定它能否离开 simulator 的设定：critic 监控的信号包含 benchmark 提供的官方谓词（official grasp predicate），成功判定直接查 official task predicate——这些量在真机上不存在，而把 critic 换成纯感知估计后会掉多少，论文没有讨论。可带走的是那个 formulation——把在线可靠性检查编译成廉价代码谓词、把大模型赶到离线，从而让延迟与可靠性解耦——而不是那两个百分点数。与路线 8 的 [[Papers/2608-HyMeS|HyMeS]] 合看，两者共享同一结构（技能留在冻结权重里、治理逻辑活在代码空间），分歧在接管方式：HyMeS 以梯度注入速度场做连续 steering，Zetta 直接切断 VLA 换成 recovery skill。

**执行期闭环的介入点在分化，而它们之间没有一个共同基准**。RobustExec 与 Zetta 都在 chunk 级调度——判定失败、切出 policy、换 recovery。2026-09 的三篇把介入点推到了三个不同的位置，方向上互不替代。

语义前置核验：[[Papers/2609-CommitFlow|CommitFlow]]（2026）不等失败发生，而是在阶段转换处核验"语义承诺"——Semantic Commitment Monitor 按（时间步，通道）对动作加门，BoundaryFlow 用低秩残差改写边界处的动作，RGC 取最小可行增益；base policy 不动。RoboTwin 2.0 Avg.10 上 π0.5 53.2 → 75.9（+22.7），Avg.11 上 π0 36.5 → 52.9、π0.5 49.4 → 72.8、LingBot-VA 81.4 → 86.6（Object Scale 一项 96 → 93 反降）；真机 π0.5 两任务 50 → 63、40 → 50。消融 Fresh Base 66.8 / +IK 69.0 / +Ours 80.0，即约六分之一的增益来自 IK 层这一零学习组件。SCM 自身只报了阶段 Macro-F1 88.98 与事件 94.89，没有违约检测的 precision / recall，也没有误阻率。最硬的一条是天花板读数：局部重抓的恢复率 45.8% 对应最终任务成功 18.1%（π0），66.7% 对 46.7%（π0.5）——**局部恢复成功远不等于任务成功**，这与 Open Problem 9 的"回滚不恢复世界状态"是同一处的两种表述。RDT / TACO / CAPS 三行基线引自 CAPS 论文而非重跑；笔记里一条"+12.5 / +13.2 分解"属笔记作者推算，未采用。

运行时失败预测：[[Papers/2609-VLAScope|VLAScope]]（2026）在冻结 OpenVLA 上接两级 logistic regression——第一级判 ID / OOD 并分类偏移类型（ROC-AUC 0.9454、类型准确率 91.00%，但七种偏移类型全部在训练集中出现过，是闭集），第二级用 53 维特征（类型 one-hot、14 个动作统计量、累计隐状态的 32 维 PCA）滚动输出失败风险。LIBERO-Spatial 1,400 次 OOD rollout（751 成功 / 649 失败）上第 60 步 ROC-AUC 0.8497，对照 ActProbe 0.8132、SAFE-MLP 0.8055、SAFE-LSTM 0.7414，CPU 0.893 ms。消融里去掉累计表示掉 0.0591，偏移类型单独只贡献约 0.015。固定阈值 τ=0.5 下误报率随步数剧烈变化（第 10 步 36.09%、第 60 步 12.52%、第 160 步 52.00%），因此"预测准"与"及时报警"是两件事，后者需要 lead-time 一类指标，该文未给；只有第 10 / 30 / 60 步共享同一 cohort，基于进度的读数要求总步数已知。库内没有 SAFE / FAIL-Detect / ActProbe / Sentinel / FIPER 任何一篇的笔记，这些对照数字均为转引。它与 FailBench 的"判定器本身不可靠"是同一条问题的两端：FailBench 测的是事后判成功，VLAScope 测的是事中判风险。

动力学级自补偿：[[Papers/2609-SelfCompVLA|SelfComp-VLA]]（2026）把介入点压到策略下方——命令动作与实际执行动作之间的 proprioception 残差作为自监督，在线更新 action expert 的 LoRA，不改任何上层判据。其 RoboStress 把摩擦、齿隙、柔顺、重力补偿误差四类退化组合成 7 个场景；LIBERO 均值（不含 Clean）π0.5 Base 49.1 / DR 51.0 / RobustVLA 49.8 / Ours 56.6，π0 41.7 / 39.8 / 38.8 / 44.2，Clean 上 π0.5 97.0 → 95.8、π0 91.1 → 92.6。最有信息量的是负面消融：**直接用残差校正动作得 23.6，远低于 Base 的 41.7**——残差信号本身是对的，把它当成即时修正量却是灾难性的，只有经 LoRA 吸收进策略参数才有效；η^obs=0 为 40.8、无 anchor 为 41.8，两条都退回基线。真机两台 AgileX Piper 每任务 25 次：π0.5 43 → 76（RobustVLA 52）、π0 40 → 72，第二台 43 → 74、38 → 71；对照 DOB 56 对 84；未见物体 64% 对 16%。与路线 1 的 CofactVLA 共享 π0.5 加 Piper 这一组合与小 OOD 预算，两者未互比。

把这四处（含路线 2 的 [[Papers/2609-VLAFeedback|VLA-Feedback]]）放在一起看：检测后截断（RobustExec / Zetta）、执行中改写（VLA-Feedback）、语义前置核验（CommitFlow）、动力学补偿（SelfComp-VLA）各有一套自建场景与各自的 π0 / π0.5 基线，没有任何两篇在同一基准上比过；每一篇都省掉了"去掉学习组件、只留平凡规则"的对照（CommitFlow 的 IK 行是唯一例外，而它恰好说明零学习组件能拿走一部分增益）。它们共同的隐含假设是 base policy 的失败在介入点处可识别——VLAScope 的闭集偏移类型与 CommitFlow 缺失的误阻率都说明这一假设尚未被测。

**调度增益和恢复增益都要看落在哪一个成功率上。** [[Papers/2607-HarnessVLA|Harness VLA]] 不改冻结 VLA 的权重。任务级 Agent 检索成功经验与失效模式；解析原语承担定位、预接触准备和运输，接触交给 `vla_act`，原语边界再看反馈。LIBERO-Pro 上同表、同 checkpoint：直接 50.0%，Codex 72.1%，Claude Code 82.4%。标准 LIBERO 总体 95.3%→96.0%，Spatial 99→97、Goal 97→94。解析原语与记忆同时进入，二者没有拆开。真机由人重置场景并判定成功。[[Papers/2609-LIBERORecover|LIBERO-RECOVER]] 从常规仿真 rollout 保存失败状态，再从中途状态 reset：2,178 个场景、130 项子任务、16 个维度，评测时加扰动并覆盖夹爪开闭。检测和触发不在测量内。Table 2 的可配对子集上，GR00T N1.5 混入恢复数据后 reset recovery 17.8%→21.2%，初态标准 LIBERO 86.5%→87.2%；OFT 的 LIBERO-100 恢复 19.3%→23.6%，同子集标准成功率 94.5%→91.6%。OFT 的正文汇总基线与这张表的分套均值不一致，这里只用表内可配对子集。标准成功率不是恢复条件概率的代理。

**只改操作指导时，仿真多轮曲线不能当真机持续学习的幅度。** [[Papers/2611-EmbodiedHarness|Embodied-Harness]] 的 Actor 与 Reflector 都冻结，操作指导按执行证据更新。Piper 真机三任务各 10 次：系统 96.7%，π0.5 40.0%。第 0 至 4 轮的仿真曲线是 RoboTwin C2R 59.2%→82.4%、RoboSPA-Long 43.0%→59.5%。这条曲线来自仿真，不能用来估计真机持续学习的幅度。

**高层语义规划器的运动期监控与中断与底层 VLA 介入形成另一条边界。** 当规划器在机械臂运动期间继续推理或预排动作时，失效不再只在动作块结束后暴露，而是需要决定局部重定位、抢占停流还是清空待执行队列。[[Papers/2612-StreamRUA|StreamRUA]] 在每条受限 DSL 命令提交前核对场景版本与动作相关位移阈值（抓取 3.5 cm、预抓取 6 cm），小漂移就地更新目标、越界或改口则中止流并清队；仿真 Spatial-Swap（每组 10 次）显示，仅给阻塞版加监控就把换目标延迟从 8.09 s 降到 1.17 s，逐行流式为 1.26 s（关 thinking 0.41 s），而 2.9 cm 漂移下把累计失效次数从 22 降到 0 并未提高成功数（两组均 5/10）。[[Papers/2612-Lento|Lento 1.0]] 由共享策略权重的视觉 Observer 比较运动前参考图与实时图，连续两次确认异常即同时停机并中止 Python 进程；Franka 人为干扰下平均回合时长从 88.3 s 降到 78.9 s，含传输动作延迟中位数从 2.03 s 降到 1.74 s，两组成功数同为 8/10（单次图像检查耗时仿真 172.4 ms、真机 416.8 ms）。[[Papers/2611-RART|RA-RT]] 则用物理动作独占写锁与版本号隔离运动期旧读数，滑落或卡滞触发停机、清队与重规划。三篇合看，运动期监控缩短等待或减少重规划并不自动对应更高的任务成功率，且均未提供从物理扰动发生到机械臂实际停稳的同一时钟端到端测量（[[Papers/2612-StreamRUA#Evidence Ledger|StreamRUA C3–C6、C8]] · [[Papers/2612-Lento#Evidence Ledger|Lento C4–C5、C7]] · [[Papers/2611-RART#Evidence Ledger|RA-RT C2]]）。

第五个介入点是动作出手之前的候选重排。[[Papers/2610-DiVeR|DiVeR]]（2026）对 VLA 做 Best-of-N：用 K=32 次策略采样下 action expert 表征的方差识别决策关键状态，并据此给验证器打分加权。RoboCasa 18 个 atomic 任务、N=16 时 π0 32.2 → 38.1、π0.5 43.1 → 54.7，其中加权本身相对均匀加权贡献 +3.2 / +4.1；LIBERO-Long 上 π0.5 93.5 → 97.5（SVM 97.0）；Franka 真机 4 任务 × 24 次为 Base 58.3 / Uniform 65.6 / DiVeR 71.9。关键状态代理与 oracle 关键性的 Spearman 只有 0.493，超参在 RoboCasa π0.5 配置上调定，相对 RoboMeter 的"700×"效率比较双方所用信息不对等。[[Papers/2609-EmbodiedSkills|EmbodiedSkills]]（2026）在同一介入点用 3 个基于 V-JEPA 2 特征的 latent WAM 给 5 个候选打分（均值减标准差聚合 + 比较头）：MT50（π0.5）76.28 → 78.64，但按任务簇 bootstrap 的区间 [−1.32, 6.16] 跨零，而免训练的 KeyStone 已到 78.20、只差 11 个 episode；CLIPort 33.94 → 36.83 只是对第一个 primitive 的离线重排，CALVIN SR5 77.10 → 77.90。它最可靠的一条读数是聚合方式：均值减标准差把有害替换从 71 次降到 37 次，比较头只多 2 次成功；训练需要仿真里的同状态恢复，超参可能在评测集上选定。两篇合看，重排的收益更多取决于何时重排（DiVeR 的加权）与如何保守地聚合（EmbodiedSkills 的 mean−std），而不是打分器学得多好；EmbodiedSkills 被免训练基线几乎追平，是 Key Takeaway #13 那条零成本对照的又一处读数。

**Open Problems**（Survey 提出）：
- Certified robustness for VLA
- Physically realizable defense
- Safety-aware training procedure
- Unified runtime safety architecture
- Standardized evaluation protocol
- Action-imagination consistency verification（BadWAM 补充：WAM 的安全属性应包含 action 与预测未来的同步性，可执行 inverse-dynamics check 是候选方向）
- Runtime 谓词的去特权化（[[Papers/2608-Zetta|Zetta]] 补充：code-space critic 目前读的是 simulator 提供的官方 grasp / success 谓词，这类量在真机上不存在；把判据换成纯感知估计后系统掉多少，是这类 harness 能否离开仿真的前置问题）
- 后门审计的可鉴别指标（[[Papers/2608-TrapVLA|TrapVLA]] 补充：干净任务成功率下降落在种子噪声内，因此它不能作为验收判据；需要能直接检测"失效形状被参数化"的审计量，而文本触发器已使 ONION 与零样本 LLM 判别同时失效）
- 成功判定器本身的可靠性（[[Papers/2609-FailBench|FailBench]] 补充：runtime monitor 与自动课程都建在"这次操作是否成功"这一判定上，而该判定在 14 个来源上的天花板只有 0.77 macro balanced accuracy，且专门微调会降低而非提升它）
- 介入点之间的可比性（[[Papers/2609-CommitFlow|CommitFlow]] / [[Papers/2609-VLAScope|VLAScope]] / [[Papers/2609-SelfCompVLA|SelfComp-VLA]] 补充：chunk 级截断、去噪末步改写、阶段级语义核验、动力学级 LoRA 补偿四种介入点各用自建场景，缺一个共享的扰动集与一条"平凡规则"对照；局部恢复率与任务成功率之间的落差（45.8% 对 18.1%）说明介入成功本身不是合格的指标）
- 候选重排的打分器是否需要学习（[[Papers/2610-DiVeR|DiVeR]] / [[Papers/2609-EmbodiedSkills|EmbodiedSkills]] 补充：决策关键状态代理与 oracle 的秩相关只有 0.493；学习式 WAM 打分器在 MT50 上被免训练的 KeyStone 追到 0.44 点以内且区间跨零；缺同 N、同候选集下的随机选择与平凡启发式对照）

---

执行侧的两类证据分别回答不同问题。[[Papers/2609-LIBERORecover]] 从仿真 rollout 保存自然失败中间状态并设置恢复条件，让恢复行为不再被总体成功率掩盖。[[Papers/2611-AMP1]] 对同一 harness 的细粒度动作和抓放辅助做跨基座对照，说明动作接口应与模型能力共同评估。[[Papers/2611-CUAEmbodiedGeneralists]] 则主要经软件包装具身任务，独立双臂仿真使用文本动作策略；软件调度不等于真实机械控制。

[[Papers/2612-VisualSignalDeficit]]（VSD）使用 VLA 内部视觉信息相关性和动作向量校准失败报警阈值；RoboTwin 的 π0 在 hard adjust_bottle 设置中 bACC 94.91 对 Mahalanobis 的 84.26，FPR 10.19 对 31.48，两者 recall 均 100（C1–C3 / Table 1）。跨模型和任务指标未全面占优，报警检测并不是物理恢复本身，不能据此推断运行时任务成功率。

### 7. Human Video / 数据引擎路线（2026-07 新增）

**代表论文**：EgoSteer (2026)、Do as I Do (2026)、Xiaomi-Robotics-1 (2026)、HiFi-UMI (2026)、RynnWorld-Teleop (2026)

**核心思路**：绕开真机遥操作的吞吐瓶颈（每条 demo 绑死一台真机 + 操作者工时），从 human egocentric 视频、手持采集设备或生成式 world model 中规模化获取训练数据。

| 工作 | 数据源 | 规模 | 关键机制 | 核心证据 |
|:-----|:-------|:-----|:---------|:---------|
| [[Papers/2607-EgoSteer|EgoSteer]] | in-the-wild egocentric 视频 | 9.6K 小时 / 1.04B 帧 | EgoSmith 4 阶段 curation + 统一 R^48 相机系相对 state-action 表示 + DAgger | 40 任务 75% SR；预训练量 0→9.6K 小时 log-linear 提升 |
| [[Papers/2606-DoAsIDo|Do as I Do]] | 普通单目 RGB human 视频 | 500 条 human-verified 灵巧轨迹 | 4D hand-object 重建（SAM 3/3D + MoGe）+ physics-aware sampling retargeting | retarget 成功率 25%→71%（warmup 主增益）；22-DoF 双手真机部署 10 类任务 |
| [[Papers/2607-XiaomiRobotics1|Xiaomi-Robotics-1]] | UMI 手持夹爪 | 100K+ 小时 | state-transition 自动标注（两周完成）+ cross-embodiment delta pose 归一 | unseen 真机 26%→75%（data scaling）；data > model size |
| [[Papers/2607-HiFiUMI|HiFi-UMI]] | 高保真 UMI 手持双夹爪 | full 20K+ 小时 / released 2K 小时、482.1K+ episodes | pose、双夹爪相对位姿、<40 μs 同步与 six-view FoV 的 hardware-software co-design | 三 backbone 的 UMI−teleop aggregate gap 为 −2.5 / +3.1 / −0.6pp；但 3,200 vs ~300 trajectories，非等样本比较 |
| [[Papers/2607-RynnWorldTeleop|RynnWorld-Teleop]] | world model 合成 | 40+ FPS 实时生成 | 数字遥操作（hand-pose 驱动视频生成） | π₀ 零样本迁移真机；数据饥饿任务 +20pts |
| [[Papers/2608-ZimaBlue\|ZimaBlue]] | 无动作标注视频 + 少量动作数据 | 120K 小时视频 / 6K 小时动作 | 三阶段：动作无关视频预训练 → 统一 100 维状态-动作接口上的视频-动作中期训练（无 latent action、无逆动力学）→ Slow(5B)/Fast(0.5B) 异步蒸馏 | 同一后训练下真机 12 个留出任务 36.1 → 46.1（+6K 小时动作）→ 66.9（+60K 小时视频）→ 77.8（+120K 小时视频） |
| [[Papers/2608-ZeroWAM\|Zero-WAM]] | 人类视频作运行时任务规格 | HumanGen 74.2K 对 / 8.6K 任务 | 人类视频以 in-context 方式指定任务；Intra-Frame Perturbation 抑制机器人历史捷径（推理时移除） | RoboTwin 2.0 的 43/7 划分上 46.95%±0.72，对照 17.45% / 10.98% |
| [[Papers/2609-DEXTERA\|DEXTERA]] | 单张真实图像重建的仿真场景 + 少量 VR 示范 | 每任务 10 条 VR 示范扩增为 300 条合成轨迹；2 个灵巧手平台 / 13 个任务-本体组合 | 现成模型把单张图像重建为 Isaac Lab 场景，在仿真中扩增示范，再与真机数据 1:1 联合训练 | 仿真成功轨迹真机开环重放 343/390（87.95%）；6 个组合子集上仅仿真 29.2 → 每组合加 30 条真机轨迹 61.9（无仅真机一臂） |

**视频小时数与动作小时数买到的不是同一种能力**。[[Papers/2608-ZimaBlue|ZimaBlue]]（2026）在同一套后训练下把三个预训练规模摆成一条阶梯，而两段增量的性质截然不同：6K 小时动作数据买到的是执行本身（微波炉任务从 0/10 到 9/10），视频小时数买到的是分布偏移下的稳健性——60K 到 120K 只把标准条件抬高 5.0，却把扰动条件抬高 22.5。Slow/Fast 异步蒸馏把延迟从 449.6 ms 压到 33.0 ms（13.6×），代价 2.8pp。这条阶梯的说服力受一个缺口限制：**全文没有任何小时数对齐或算力对齐的对照**，因此"视频比动作便宜"只是相对自家的绝对量而言。分轴还有一处反向读数——LIBERO-Plus 零样本 86.7 的总分下 Camera 一轴只有 58.1，低于 π0.5 的 78.4 与对照模型的 83.1，须经 SFT 才升到 95.4，而 SFT 在全部四个 suite 上都拉低了 Robot Initial States（Object 一项 −16.8）。RoboCasa365 上它的 49.5 与 Composite-Unseen 16.5 也低于用 100K 小时真实轨迹训练的 [[Papers/2607-XiaomiRobotics1|Xiaomi-Robotics-1]]（57.4 / 32.1），即视频路线尚未在长程组合泛化上超过真机数据路线。

同一批人类视频还可以不作为训练数据、而作为运行时的任务规格。[[Papers/2608-ZeroWAM|Zero-WAM]]（2026）把一段人类演示当作 in-context 的任务说明喂给 world-action model，RoboTwin 2.0 的 43/7 划分上 46.95%±0.72 对两个基线的 17.45% 与 10.98%，真机双臂 Franka 三任务为 53.3 / 33.3 / 16.7 对 43.3 / 10.0 / 0.0。但消融把这笔增益切开了：**只用文本、不给人类视频的变体已经拿到 39.44%**，即 +29.50 的总增量里约 22pp 来自任务均衡重采样而非那条 in-context 接口，真正归属于该接口的是剩下的约 7.5pp（Intra-Frame Perturbation 一项则把 28.55 抬到 46.95，是全文最大的单因素）。仿真评测的提示词与训练数据出自同一条生成管线，两个任务的成功判据被修改过，因此其绝对值不宜与其他 RoboTwin 2.0 记录并排。

仿真数据的另一种来源是从单张真实图像重建任务。[[Papers/2609-DEXTERA|DEXTERA]]（2026）用现成模型把一张图像变成 Isaac Lab 场景，每个任务采 10 条 VR 示范、在仿真中扩增到 300 条，覆盖两个灵巧手平台、13 个任务-本体组合；仿真成功轨迹在真机上开环重放的成功率为 343/390（87.95%），说明重建出的资产几何与轨迹适配在开环下大体一致。下游读数要弱得多：在 ACT / DP / π0.5 × 6 个组合的子集上，只用仿真数据训练的真机成功率为 29.2，每组合再加 30 条真机轨迹联合训练后为 61.9——但没有"只用这 30 条真机轨迹"的一臂，也没有组件消融，+32.7 中仿真数据与真机数据各占多少无法拆分。重放成功也不蕴含闭环策略迁移：只在仿真中训练的 PPO teacher–student 策略在 OpenArm 合盖任务上仿真 96%、真机 30%，而同任务开环重放为 30/30。real-to-sim 管线的验收因此不能停在仿真侧或重放侧。

**一致发现**：

1. **Curation 比堆量重要**：EgoSteer noisy-data ablation（44%→33%）、Do as I Do 的在线视频仅 ~5% 直接可用、Xiaomi 的自动标注 infrastructure——三方独立指向数据质量管线是承重结构，不是把任意 human video 当可执行示范。
2. **表示一致性是 human→robot 迁移的关键杠杆**：EgoSteer 统一相机系相对 R^48、Xiaomi 统一 end-effector delta pose、FlowWAM 用 flow 表示吃 EgoDex 无动作数据——共同点是回避 embodiment-specific 动作空间，使预训练与后训练共享同一表示。
3. **Data scaling 的边际收益目前大于 model scaling**（Xiaomi-Robotics-1 的受控 scaling curve，见路线 1）；而在动作数据与视频数据之间，两者买到的能力不同——[[Papers/2608-ZimaBlue|ZimaBlue]] 的三级阶梯显示动作小时数抬的是执行成功率，视频小时数抬的主要是扰动条件下的稳健性（+22.5 对标准条件的 +5.0），但该对比未做小时数或算力对齐。
4. **Fidelity 可以改变 UMI 的训练阶段角色**：HiFi-UMI 的四任务、三 backbone、960 次 real-robot rollout 表明，联合提高 pose、relative geometry、synchronization 与 FoV 后，robot-free data 可以承担 target-task post-training；但现有比较没有匹配 sample count 或 scene exposure，且四个 fidelity factors 未做逐项降级，因此只能归因于整套系统，不能推出 equal-sample efficiency 或单因素因果贡献。

**局限**：human 视频缺触觉与力信息，contact-rich 任务受限；机器人 DoF 上限使高灵巧 human 知识不能完全迁移；生成数据路线仍需真机种子数据启动；轨迹验证成本（human verification）尚未入账。HiFi-UMI 的 “zero-robot post-training” 仅表示 target-task 阶段不用 real-robot teleoperation；base checkpoint 仍可能含 robot data，最终证据也来自 real-robot evaluation。

---

[[Papers/2607-HarnessVLA]] 将检索的成功经验、失败模式和动作反馈输入任务级 Agent，用解析原语完成预接触/运输等阶段，再交由冻结 VLA 实现接触。它改变调用条件和恢复编排，并非直接更新 VLA 的局部动作能力。

### 8. Memory 机制路线（2026-07 新增）

在连续导航中，RevolveVLN 单独关闭历史刷新、跨帧关联与相对位姿关系。作者在 R2R-CE 的消融中发现关闭跨帧关联影响最大；实验条件与训练数据规模见 [[Topics/VLN-Survey#2) Streaming VLA（Video-LLM as end-to-end navigator）|VLN 路线对比]]。[[Papers/2611-RevolveVLN#Evidence Ledger|RevolveVLN C1–C3]]

**代表论文**：LaMem-VLA (2026)、ABot-AgentOS (2026)、HyMeS (2026)

**核心思路**：主流 VLA 是 Markovian（只看当前观测），长时程任务需要记忆。2026 年出现从 policy 内部 latent memory 到 agent 系统层显式 graph memory 的完整谱系，两端各有一个代表实例：

- **Implicit 端——[[Papers/2607-LaMemVLA|LaMem-VLA]]**：把历史重构成 context-native latent memory token（short-term 视觉 vault + long-term 动作语义 vault，top-K 检索后压成定长 token）直接编织进 VLA embedding 序列参与 self-attention，而非 policy-side 外部条件；latent-native vs policy-side 对照 +2pt（73.9 vs 71.9，SimplerEnv-Bridge），LIBERO 均值 97.6%。边界：纯仿真无真机、离散 top-K 检索不可微、超参甜点窄。
- **Explicit 端——[[Papers/2607-ABotAgentOS|ABot-AgentOS]]**：agent 系统层 typed graph memory（video/对话/session 统一 schema + hybrid retrieval + 子图扩展）+ verification-aware harness + split-wise gated self-evolution；EgoLifeQA 上 1 帧 65.4 击败 50 帧 EGAgent-Gemini2.5Pro（57.5），证明 graph memory 对长时程 egocentric 经验的结构化压缩有效。边界：full context 放得下时 memory pipeline 全面落后（Mem-Gallery 88.6 vs 92.6）；保守 gate 下 self-evolution 几乎不长肉（8 splits 仅 1 asset 存活）——安全 vs 演化效率 trade-off 的诚实数据点；零真机实验。

**为什么必须压缩**：[[Papers/2608-VLAProprioception|VLAProprioception]] 不引入任何记忆机制，直接扫描 raw observation history 的深度（K=1→96），结果非单调——短历史优于单帧，更深的未压缩历史不再带来收益并最终损害控制，小工作空间高精度任务族退化最重、经 VLM prefix 注入时尤甚；作者取 K=8 为经验操作点而非普适最优。这把压缩式 memory 从"工程优化"改写成"避免退化的必需品"，也给下面的 crossover point 提供了一个量级参考：raw frame stack 在 K≈8 附近就已越过收益峰值。口径不同但方向一致的旁证来自专题二的 [[Papers/2603-SGVLA|SG-VLA]]——加入 temporal history 反而使 ManiSkill-HAB 从 0.73 掉到 0.49。边界是该证据只覆盖 raw 堆叠，"长 raw 历史有害"不等于"长历史无用"，压缩式记忆能否在更大 K 上保住收益尚未被测。反向的证据来自路线 3 的 [[Papers/2610-LongWAM|Long-WAM]]——经过因果视频预训练之后，raw 上下文一路拉到 19.2 s 仍在涨（RoboCasa GR-1 63.3% → 78.7%），而双向初始化下同样的上下文不涨（61.7 → 64.1 → 61.6）；因此"长 raw 历史有害"的适用条件是"历史未经因果预训练"，历史长度本身不是一条独立的设计轴，它的符号由上游预训练决定。

历史经预训练通道进入时有收益，这一条在视频模态上也成立。[[Papers/2609-SimpleMemVLA|SimpleMemVLA]]（2026）不压缩、不检索，把带时间戳的原生视频历史按 Qwen3.5-4B 预训练时的格式直接放进上下文（如 60 秒、2 fps），由主干生成一句子任务作为通向 flow 动作头的唯一窄通道，动作执行期间预填共享历史前缀把决策延迟压到 0.68 s。四个记忆基准上它都是最高读数——RMBench 94.0、RoboMME 88.3、MIKASA-Robo 74.0、RoboMemArena TSR 63.6（+17.4）——遮蔽或替换历史中的证据会改变行为，说明历史确实被使用；常规基准上 LIBERO 97.5、LIBERO-Plus 78.4。它与 VLAProprioception 的"长 raw 历史有害"并不冲突，而与 Long-WAM 同向。"原生视频优于压缩记忆"的更强说法要打折：同栈的检索 / 压缩 / 循环变体在 RoboMME 上只有 31.5 / 22.6 / 20.6，而这三个变体按构造就弱（不带顺序与时间戳，只给 64 / 16 个 token）；部分领先幅度同时包含骨干差异；窗口长度按基准分别设定（MIKASA-Robo 3 s、RoboMemArena 126 s），等于用任务先验调了记忆预算；Qwen3.5 的 24 层线性注意力使"长上下文便宜"部分依赖这一特定骨干；真机实验没有基线。

**中间形态：技能留在权重里，记忆策略活在代码空间**。[[Papers/2608-HyMeS|HyMeS]]（2026）既不给 VLA 加记忆模块，也不把记忆抬到 agent 系统层，而是按载体把两件事分开：运动技能留在冻结的 π0.5 权重里，记忆策略是一段可读代码，由 coding agent（Opus 4.8）经 heuristic learning 迭代得到（P^(n+1)=Edit(P^(n), ξ_n, b_n)），既不用梯度也不用 expert action label，评测时策略冻结。代码里的阶段约束不经 prompt 或额外 token 传给 policy，而是以梯度形式注入冻结 VLA 的 flow-matching velocity field（v̂ = v_θ* + λ_t ∇R），随 sigmoid 调度衰减，全程不更新权重；阶段何时推进由 PACE 判定——proprioception 判据或 Qwen3-VL-8B 多帧判断，最近 5 次里有 3 次同意才切换。

RoboMemArena 12 任务上 CSR 52.5→66.2、TSR 41.3→60.1，相对 PrediMem 是 +4.5 CSR / +14.5 TSR。分项比总分更有信息量：遮挡类里 PrediMem 的 CSR 38.3 低于纯反应式 π0.5 的 50.4——预测式记忆在这一类上是净损，而 HyMeS 持平（50.6）且 TSR 高 7.0；计数类里 HyMeS 的 TSR 50.0 高于 PrediMem 36.7，CSR 却更低（60.3 vs 72.2），失败集中在早期 stage，换来的是"走得更远"而非"每步更稳"。消融方向一致：学到的 P* 相对初始 P^(0) 值 +8.5 CSR / +18.4 TSR；PACE 拆成单模态后 vision-only 掉 16.0/21.7、proprio-only 掉 8.8/8.4，两种信号都无法单独承担阶段判定。真机 SO-101 三任务各 35 trials，TSR 25.7→57.1。边界：PrediMem 是在作者自定的 12 任务协议上重评而非引用其发表的 26 任务结果，任务筛选依据只有 protocol check 与 π0.5 的行为表现；真机 35 trials 摊到三任务后每项样本量很小（分任务为 2/10→7/10 这一量级）；记忆策略由闭源 coding agent 产出，复现依赖该模型。

**把技能库的更新策略本身学出来**。HyMeS 与 Zetta 的治理代码由离线 agent 一次性产出，[[Papers/2608-PRACTICE|PRACTICE]]（2026）把"技能库该如何被增删改合"当成一个可学习的策略：执行器冻结，一个 8B skill learner 观察 rollout 后发出 ADD / REVISE / MERGE / REMOVE。初始库由一个受 BPE 启发的频繁子序列合并过程构造（EB-ALFRED 上 17 张技能卡），随后三阶段训练——oracle SFT、failure-aware SFT、Skill OPD（对冻结的 32B 教师取 top-K=32 前向 KL，**不含任何任务奖励，也不做策略梯度**）。EB-ALFRED 49.7% 对 40.0，EB-Habitat 58.3 对 55.7，换执行器仍有效（GPT-5.2 +30.3、Qwen3-VL-32B +25.4、Gemini-3-Flash +15.3、GPT-5.4 +2.4）。

阶段消融把功劳判得很清楚：24.3 → 40.7（BPE 初始库）→ 42.3 → 45.3 → 49.7，**不含任何学习的 BPE 库一项就贡献 +16.4，全部学习阶段加起来只有 +9.0**；其中 failure-aware 监督不可替代（45.3 对 42.7，长程任务 8→14）。整套训练 71 GPU 小时。两处限定须一起记：所有监督信号都来自一个更强的教师，没有任何任务奖励进入目标函数，因此"学到的是更新策略"与"蒸馏了教师的判断"未被分开；绝对水平仍低于不用技能库的 GPT-5.4（65.3）与经过后训练的对照方法（70.8）。笔记记录了一处内部不一致（附录 C.2 写 40.0% 而正文其余处写 49.7%）。

**同一处的无梯度版本**：[[Papers/2608-Zeva|Zeva]]（2026）不更新任何参数，用一条双时间尺度的记忆（尝试内与跨尝试两层）把从失败里归纳出的因果提示注入一个冻结的策略。其自建的演化式化学实验台上 7 个任务各 20 个 episode 为 83.3 / 70.0 / 57.32，三项指标各自领先 6.6 / 5.0 / 12.59，但每项的第二名都是不同的模型；RoboCasa365-Atomic5 上 76.8 对 72.4。最硬的一格是**累计成功率在零梯度更新下从第 1 轮的 26% 升到第 4 轮的 73%**；去掉跨尝试记忆掉 10–20 点，去掉尝试内记忆掉 15–30 点。跨任务替换的对照说明学到的内容确实可迁移：用最近邻任务的提示替换几乎无损（100→95、80→80），随机替换掉到 55 / 45。笔记核查为 partial，此处只采用 source-verified 行；其骨干与基线骨干规格不同而可比性未作说明，检索的延迟与算力开销也未报。

**记忆整个搬到 agent 侧，策略刻意保持无状态**：[[Papers/2609-2AM|2AM]]（2026）把任务记忆全部留在多模态 agent 里，动作模型只吃 RGB 且逐 episode 无状态，两者之间是一份可组合的转向契约——子任务语言加上归一化到 [0,1000]² 的抓 / 放 / 移二维点，各字段允许独立缺省。监督由示范标注确定性反推，不需要 VLM 教师；训练期用条件丢弃、坐标高斯噪声与未来窗口时间抖动去匹配部署时的三种误差。LIBERO-Mem 十个任务上完成度 76.29% / 宽松成功率 63.00% / 严格成功率 11.83%，对照同篇对齐复现的 π0 为 70.79 / 37.42 / 12.25——**完成度与宽松成功率大幅上升（+5.50 / +25.58），严格成功率反而略降**，论文自己写明证据不支持成功率的一致提升。

两处对照缺口决定了这笔增益该记到谁头上。其一，去掉点提示、只留语言的消融为 53.72 / 19.42 / 7.25，三项均低于同篇的 π0 复现（−17.07 / −18.00 / −5.00），即在这套设定下插入一个只会说话的 agent 比不插入更差；真正缺的对照是"同一动作模型、同样的条件化训练、不插入 agent"，全文没有。其二，摘要标的"相对最强已发表基线 14.8% 提升 61.5 点"建在已发表数字上，而同篇 §4.2 随即说明那些数字严重低估了策略，笔记据此标 `contradicted`。严格成功率的优势还高度集中——11.83 的总量里有 7.33 来自两个任务，关系型重排任务几乎未被触及（宽松成功率仅 10.0%）。单点估计、无 seed、无误差棒、无超参、无代码。

**治理代码由 agent 自己改写，直到真机**。HyMeS、Zetta 与 PRACTICE 改的分别是记忆策略、critic 与技能库，[[Papers/2610-PhysEvo|PhysEvo]]（2026）把可改写的范围扩到整个 harness——一个冻结的 GPT-6 Astra 作 task agent，另一个同样冻结的 Astra 作 meta-agent，按执行结果编辑工具、技能与诊断程序，全程无权重更新。RoboDojo 42 任务上得分 68.14 / 成功率 62.00%，对照 RoboDawn 54.63 / 47.17%；但分项不同向——Memory 100 对 53.33、Precision 40 对 25，Generalization 却 45.00 对 50.00 反低。10 任务上 GPT-as-Policy 68.00% 对 Direct 26.00% / Hybrid 48.00%；8 个困难任务 55.00% 对官方 Astra 的 1.25%。接口自由度一项与路线 1 的 Show-Harness 答案相反：C.1 的 TCP / Joint / Both 为 40 / 100 / 55，关节级自由度最好——Show-Harness 在离散符号上拿到 86–89%，PhysEvo 在关节级上拿到 100，两者任务族不同，"该给 VLM 多大的动作自由度"于是有两个相反的数据点而无共同基准。真机 PiPER 五任务 84.00%（得分 90.60），部署后技能仍在继续被改写；标记重建中位误差 0.615 mm。边界：评分只有 score 一个口径，没有噪声底——同构的 [[Papers/2610-GUIHARVEST|GUIHARVEST]]（GUI 侧）至少配了硬门与软门，PhysEvo 没有，[[Papers/2609-RRSI|RRSI]] 一类的随机重跑波动在这里未知；meta-agent 改写 harness 的过程是否会触及评测谓词本身，未被审计。

**Open question**：memory 的价值边界（context 多长时 memory 开始占优的 crossover point）未被系统刻画。"memory 应活在 embedding 空间还是符号空间"已不再是二选一——[[Papers/2608-HyMeS|HyMeS]] 的消费者仍是 action head，载体却是可读代码，两者靠梯度注入速度场连起来。代价随之明确：这种接法引入了一个判断"阶段是否推进"的外部环路，而 PACE 的单模态消融显示该环路正是系统最脆弱的一环。空白因此转移到获取端——符号策略依赖闭源 coding agent 产出，其成本、可复现性与在新任务族上的迁移都还没有独立评估。同一载体上还分出了第二种接管方式：[[Papers/2608-Zetta|Zetta]]（路线 6）同样把逻辑写成代码、把权重整个冻结，但不做连续 steering，而是逐 action chunk 判定后直接切出 VLA 换成 recovery skill，再按 re-entry contract 交还控制权。两者都没有与对方比过，也都没有把自己降级成 episode 级反思做对照，因此"代码空间的治理逻辑该以什么粒度介入 policy"目前没有可比证据。同一载体上已出现第三、第四种粒度：[[Papers/2608-PRACTICE|PRACTICE]] 把技能库的增删改合训练成一个可学习策略，[[Papers/2609-2AM|2AM]] 把整条记忆搬到 agent 侧、用一份二维点契约转向一个刻意无状态的动作模型。四者共同缺的那个对照是同一个——**把外部环路整个拿掉、只保留它带来的额外条件与额外执行步数**；PRACTICE 的阶段消融（非学习的 BPE 库 +16.4 对全部学习阶段 +9.0）与 2AM 的语言-only 行（三项均低于同篇 π0 复现）是目前最接近该对照的两处读数，方向都提示外部环路本身的贡献被高估。

---

[[Papers/2612-ContinualRUA]] 在物理场景状态连续的仿真移动操作中报告持续会话 91.7→99.2%，清空会话与工作区但保留外部记忆 95.0%；后者仍处于同一物理世界。无记忆版本较 Vanilla 的 token 减少75.4%，路程反增13.7%，因此推理成本与行动效率不必同向。存活的对象证据不等于跨实例技能保持。

[[Papers/2612-GrimoDex]] 利用本体物理知识与触觉闭环重用工具，最终将任务程序冻结执行；具体接触姿态仍需重新探索。此类程序复用与环境状态记忆具有不同的适用边界。

[[Papers/2612-SKIM]] 在冻结 embodied agent 下按覆盖度选择原始视觉、动作和文本历史，而非为整段历史生成摘要；LIBERO-10 三种范式合计 116/180→131/180，但 Spatial 三范式均退化。节省 53.0% 输入 token 和 24.4% latency 的口径仅限共同成功样本，且经验记忆在评测前冻结（C1–C4、Appendix C）。因此它提供 episode 内历史选择 baseline，而非跨轮技能积累的证据。

### 9. 触觉进入 VLA：预测式 vs 反应式（2026-08 新增）

**代表论文**：N0-VTLA (2026)、N0-TWAM (2026)

主流 VLA 的输入只有 RGB + 语言 + 本体感受，contact-rich 任务缺少接触信息——路线 7 已把"human 视频无触觉与力"列为数据引擎路线的固有短板。NeoteAI / Fudan TEAI 的两篇姊妹作在同一批数据与基准上给出把触觉写进模型的两种方式，且**结论彼此相左**，这是这条路线上最值得记的信号。

- **[[Papers/2607-N0VTLA|N0-VTLA]]——触觉作为预测目标**。冻结 DINOv2 编码 contact-difference 图像（每视角 10 token = 1 class + 3×3 pooled）；predictor 把当前触觉与 VL prefix 蒸馏成 latent `z`，用对称 InfoNCE 加上对未来 H=50 步触觉差分的粗重建来监督；`z` 只条件化 flow-matching 动作专家，从不进入 VL prefix，当前接触 token 也从不直达动作专家。底座为 PaliGemma + 由公开 π0.5 权重初始化的动作专家；三阶段上机，其中 **Stage 2 在动作专家的 attention 里屏蔽 VL prefix，使动作损失只能经 `z` 下降**——这是把"触觉必须被用上"写进训练结构而非损失权重的做法。另配 ALTER：从轨迹事件与时长校准的相对进度中标注 advantage，成对进度模型**只看多相机 RGB 与 prompt**，二值 Advantage token 拼进 prompt、训练时以 p=0.3 丢弃、部署时恒为正。结果：NeoReal 9 任务 47.2 vs π0.5 29.4，仿真 20 任务 63.8 vs 44.0，UniVTAC 83.1 vs InternVLA-A1 67.1；表征探针给出该路线最硬的一块证据——`z` 在 ~32 候选池中 top-1 达 92.3（chance 3.2），当前触觉对照仅 57，扰动触觉使 `z` 移动约 0.9 而扰动 RGB+prompt ≤0.2。
- **[[Papers/2607-N0TWAM|N0-TWAM]]——触觉作为世界模型的一路专家**。video / tactile / action 三专家 MoT 共享一层 self-attention，frame-id 因果掩码构成 predict-then-act 级联；触觉走**双通路**：predicted（残差 latent 前瞻，仅预训练）与 observed（NeoForce 力空间编码器，零初始化 cross-attention，仅后训练）。7.16B 可训练参数（video 5.00B / action 1.13B / tactile 1.03B）。结果：UniVTAC 84.5 vs InternVLA-A1 67.1，NeoSim 49.4 vs π0.5 45.8，真机 46.3 vs 30.0（LingBot-VA 21.9 / FastWAM 14.4）。

**争议点（不作共识记录）**：N0-VTLA 的核心押注是"把触觉做成可预测的 latent 前瞻"，而 N0-TWAM 的消融给出反向证据——**去掉反应式的 observed 通路比去掉预测式的 predicted 通路损失更大**，两个基准上都是（UniVTAC 70.5 vs 71.8、NeoSim 29.6 vs 41.1，完整模型 84.5 / 49.4）。更值得注意的是其最大单因素并非任何触觉设计：预训练数据降到 20% 使 UniVTAC 掉到 65.4（−19.1）。逐任务还有反向翻转（NeoSim Cup Handover 完整模型 14 而 w/o predicted 65；Cup Stack 12 而 w/o observed 38；UniVTAC Pull-out Key 79 而两个消融变体均为 86），说明总分掩盖了任务级的相互抵消。N0-VTLA 侧也有同向的自证：ALTER 在 3 个长程任务上把 π0.5-SFT 的 40/20/5 抬到 90/75/60，而 N0-VTLA-SFT 只到 50/35/20——**offline RL 是主导项、触觉预训练是二阶项**，且两者叠加后 SFT 阶段的 10/15/15 差距收窄到 5/5/15。因此"触觉表征预训练带来多少增益"这个问题，库内现有证据尚不足以定论，两篇的记法应为争议而非共识。

**证据独立性的硬边界**：两篇出自同一团队，NeoData / NeoSim / NeoReal / NeoForce 均来自公司网页报告，一手出处不可独立核查；八个基准里只有 UniVTAC 是第三方公开基准，而 N0-VTLA 在其上虽总分领先却输掉 8 个任务中的 3 个（Insert HDMI 25，对照 [[Papers/2602-XiaomiRobotics0|Xiaomi-Robotics-0]] 的 69），且 UniVTAC 的仿真 episode 进入了训练、与被评测任务的重叠未声明。N0-TWAM 真机为每任务 20 trials（论文自陈 binomial SE 可达 ±11%）；N0-VTLA 全文无 trial 数、seed 与方差，无同 checkpoint 的触觉关断对照，也未说明 π0.5 baseline 是否同样吃了 NeoData 预训练。库内暂无独立复现。

---

## Datasets & Benchmarks

| Dataset/Benchmark | 类型 | 规模 | 评估指标 | SOTA | 特点 |
|:------------------|:-----|:-----|:---------|:-----|:-----|
| **Open X-Embodiment** | Training Data | 22 robots, 1M+ episodes, 527 skills | - | RT-X models | 最大规模 cross-embodiment dataset |
| **DROID** | Training Data | 多场景 manipulation demo | - | - | 多机构协作收集 |
| **HiFi-UMI-2K** | Training Data | 2K 小时 / 482.1K+ episodes / 110+ scenes | - | [[Papers/2607-HiFiUMI|HiFi-UMI]] | CC BY 4.0；synchronized multi-view + calibrated bimanual trajectories，完整 processed corpus 为 20K+ 小时 |
| **CALVIN** | Benchmark | Long-horizon manipulation | Success Rate, Sequence Length | - | Language-conditioned，要求 compositional reasoning |
| **LIBERO** | Benchmark | Long-horizon manipulation | Success Rate, SPL | [[Papers/2610-UNITAS\|UNITAS]] 99.8；[[Papers/2608-GalaxeaG05\|G0.5]] 98.9；[[Papers/2608-StellaVLA\|StellaVLA]] 98.8；Xiaomi-Robotics-0 98.7 | 多 task suite；语言鉴别力存疑——把指令换成 task-ID embedding 仅掉 2.3pp（[[Papers/2607-TurboVLA\|TurboVLA]]），且 LIBERO-Goal 的 10 个任务共享同一视觉场景，句子编码器与 10 路任务码难以区分（[[Papers/2608-GSRParaVLA\|GSR]]）。榜首一档已挤进 98.7–99.8%，名次不再承载信息量；从零训练、不含语言编码器的 0.54M task-ID 策略已到 95.05，打乱 task ID 后掉到 6.5%（[[Papers/2609-MINERVA\|MINERVA]]），该基准测的主要是按任务索引的视觉运动记忆 |
| **LIBERO-Para** | Benchmark | 4,092 改写 episode（870 Act / 259 Obj / 2,963 Comp） | Full Para SR / PRIDE | Full Para 76.0（Xiaomi-Robotics-0）；PRIDE 70.4（[[Papers/2608-GSRParaVLA\|GSR]]-π0.5） | 只改指令措辞，物理任务/初始状态/成功判据不变；主流 VLA 掉 19-68pp。测的是 paraphrastic invariance，不含新物体/新动作/新组合 |
| **LIBERO-Plus** | Benchmark | LIBERO 的扰动泛化集，多轴（相机、光照、传感器噪声、语言改写等） | Zero-shot Success Rate | [[Papers/2610-UNITAS\|UNITAS]] 89.1（π0.5 85.7）；[[Papers/2610-WAVE0\|WAVE-0]] 88.0（π0.5 84.5）；π0.5+[[Papers/2608-JEPAWAM\|JEPA-WAM]] 86.3；[[Papers/2608-ZimaBlue\|ZimaBlue]] 86.7（Camera 轴仅 58.1）；[[Papers/2608-StellaVLA\|StellaVLA]] 85.1（对照 StarVLA-OFT 75.0，增益集中在 Camera 轴 +23.5）；JEPA-WAM 79.2（不含大规模 robot-policy 预训练一档最好）；[[Papers/2607-STWAM\|ST-WAM]] 72.8（对照 Fast-WAM 51.5）；[[Papers/2608-CofactVLA\|CofactVLA]] 69.1；[[Papers/2609-OpenWAM\|OpenWAM]] 69.2（13 条目中第 11） | 平均分掩盖轴间 tradeoff：JEPA-WAM 的领先主要来自 Camera 一列，Language 一列只有 68.2（ResVLA 88.5 / RoVLA 92.9）；ZimaBlue 反向，Camera 58.1 低于 π0.5 的 78.4。用 appearance 类轴论证"预测未来带来鲁棒性"存在归因风险——DINO 类特征对这类扰动本就近似不变（ST-WAM）。**协议须随分数一起引用**：Overall 是七轴非加权均值，按实例加权约低 2pp；缺 `LIBERO_PLUS_FIX_LANG` 设置时每一轴都掉数点；不微调预训练 policy checkpoint 的工作（[[Papers/2609-LatentInterfaceTraining\|LIT]] 的 π0.5 79.67 / MolmoAct2 71.92）与微调档的数字不同 regime，不可排序。各文的 baseline 多为引用而非重跑，跨论文分数不可直接比（同为 π0.5，UNITAS 与 WAVE-0 两表分别记 85.7 与 84.5）。LIBERO 95.05 的 task-ID 小模型在此只有 46.7–55.7（[[Papers/2609-MINERVA\|MINERVA]]），这一落差是该扰动集鉴别力的直接证据 |
| **LIBERO-Mem** | Benchmark | 10 个需要跨子任务记忆的长程任务 | Completion / Relaxed SR / Strict SR | [[Papers/2609-2AM\|2AM]] 76.29 / 63.00 / 11.83（同篇对齐复现的 π0 为 70.79 / 37.42 / 12.25） | 三档指标的分离本身是该基准的主要产出——宽松与严格成功率可以反向移动（+25.58 对 −0.42），只报其一会得到相反结论；严格成功率的绝对水平极低（11.83 中有 7.33 来自两个任务），关系型重排任务宽松成功率仅 10.0% |
| **InstructMove** | Benchmark | Isaac Lab，1,757 精选资产 / 7 域 / 18 超类 / 103 类，四个任务族 | Reach / Success（按指令一致性判定） | [[Papers/2608-InstructMove\|InstructMove]] 报 π0.5 pick_category 0.74 / 0.48，pick_spatial Reach 0.46–0.51 | 本表中唯一以 **text-indispensability** 为构造要求的基准：场景中至少两个物理可执行候选、恰有一个与指令匹配，成功判据改为"命中与指令一致的那个"。反事实列是主要读数——泛指 / 空串 / 无关指令下 any-object Reach 仍为 1.00 / 1.00 / 0.99。缺"目标条件化但不给语言"的对照，因此该性质目前由构造保证而非测量得到 |
| **LIBERO-Pro** | Benchmark | LIBERO 的 40 个 task-setting pair（Object / Spatial / Goal / Long × 多 setting） | Success Rate | [[Papers/2608-Zetta\|Zetta]] 71.13（冻结 π0.5 基座 32.00） | 分 setting 后鉴别力远高于原版 LIBERO；读数须认口径——Zetta 摘要标的 90.8% 只是 Goal 两个 setting 的均值，全量 40 对为 71.13，LIBERO-10 的 S setting 仅 40.0%（四对任务停在 0%）；零样本冻结 VLM 加确定性控制器（[[Papers/2609-MotorMind\|MotorMind]]）为 66.7 / 53.8（干净 / 扰动），同评测微调 π0.5 98.3 / 63.3，两套口径与 Zetta 的 40 对全量均值不互通 |
| **LIBERO-RECOVER** | Benchmark | 2,178 场景 / 130 子任务 / 16 维，从仿真失败态 reset | reset recovery / 标准 LIBERO | [[Papers/2609-LIBERORecover\|LIBERO-RECOVER]]：GR00T N1.5 reset recovery 17.8%→21.2%（标准 86.5%→87.2%）；OFT 可配对子集恢复 19.3%→23.6%（标准 94.5%→91.6%） | 不测检测与触发。恢复提升不对应同方向的标准成功率。OFT 的正文汇总与 Table 2 分套均值不一致，表内只用可配对子集。与 LIBERO-Pro 的 40 对全量均值不是同一协议 |
| **VLA-Arena** | Benchmark | 分级泛化评测（含真机 OOD-L2 分级） | Normalized Score / Progress | [[Papers/2608-StellaVLA\|StellaVLA]] 0.63（π0.5 0.44、Evo-Depth 0.41、OpenVLA-OFT 0.39、LingBot-VLA 0.22） | 原文"超过 strong prior models"的表述以最低基线为参照；对次强基线的实质差距是 +0.19。真机 OOD-L2 一档所有方法都低（StellaVLA progress 1.9/4） |
| **UniVTAC** | Benchmark | 视触觉操作，8 任务 | Success Rate | [[Papers/2607-N0TWAM\|N0-TWAM]] 84.5 / [[Papers/2607-N0VTLA\|N0-VTLA]] 83.1（InternVLA-A1 67.1） | 触觉路线唯一的第三方公开基准；两篇总分领先但均有任务级输给基线（N0-VTLA 输 3/8） |
| **Physics-IQ / IntPhys2** | Benchmark | 视频物理一致性（生成 / 判别） | IQ-Score / Accuracy | [[Papers/2607-PhiZero|Phi-Zero]] 41.2（Physics-IQ） | 两类指标可给出相反排序：Phi-Zero 生成端第一，IntPhys2 Hard 52.38 却近随机基线 50 |
| **RLBench** | Benchmark | 100+ manipulation tasks | Success Rate | Diffusion Policy, ACT | Simulation benchmark，多样化 task |
| **RoboTwin 2.0** | Benchmark | 50 manipulation tasks | Success Rate | [[Papers/2610-LongWAM\|Long-WAM]] 94.4；[[Papers/2610-UNITAS\|UNITAS]] 92.94 / 93.04（clean / randomized）；[[Papers/2610-WAVE0\|WAVE-0]] 91.47（π0.5 80.38）；ABot-M0.5 94.1%；[[Papers/2608-GalaxeaG05\|G0.5]] 93.3（clean 93.7 / randomized 92.8，对次优 LingBot-VA 领先 1.1pp）；WAM 类 92-94% 已入饱和区 | Randomized settings，challenging；榜首一档的名次差已小于多数论文的 seed 抖动；饱和只在榜首档——[[Papers/2609-CommitFlow\|CommitFlow]] 不动 π0.5 权重、只外挂语义核验就把 Avg.10 从 53.2 抬到 75.9，基座档仍有 20pp 空间 |
| **RoboCasa365** | Benchmark | 365 任务（Atomic + Composite） | Success Rate | Xiaomi-Robotics-1 57.4%（Composite-Unseen 32.1）；[[Papers/2608-ZimaBlue\|ZimaBlue]] 49.5（Composite-Unseen 16.5）；[[Papers/2608-Zeva\|Zeva]] Atomic5 76.8（对照 72.4） | Composite-Unseen 极难（SOTA 仅 32.1%），长程组合泛化探针；120K 小时无动作视频预训练的路线在此仍低于 100K 小时真实轨迹路线。受控研究常只取 45 atomic + 20 composite 子集并按族单训 category expert（[[Papers/2608-VLAProprioception\|VLAProprioception]]），该口径的分数与全 365 任务不可比。子集口径还在继续分裂：Atomic-24 Human-50（[[Papers/2609-FOCAL-VLA\|FOCAL-VLA]] 63.4 对 π0.5 55.2）、18 个 atomic 任务上的 Best-of-16（[[Papers/2610-DiVeR\|DiVeR]] π0.5 43.1 → 54.7）各成一套 |
| **BEHAVIOR Challenge (2025)** | Benchmark | 50 个长程家务移动操作任务 | 第三方 ranking metric | [[Papers/2608-GalaxeaG05\|G0.5]] 0.3136（4 epoch）/ 0.2904（1 epoch）；π0.5 0.2626；挑战赛冠军 RLC 0.2605 | 少数几个未进饱和区、且带第三方评分口径的长程基准；1 个 post-training epoch 即超过四 checkpoint 的冠军方案，是预训练先验质量的外部信号 |
| **WMBench** | Benchmark | 2,989 对 paired real/world-model rollouts | WMES / evaluator agreement | GigaWorld-1 | 首个以 evaluator-world outcome agreement 为标准的 world model 评测 |
| **WorldExam** | Benchmark | 1,474 case / 8 任务 / 20 个视频世界模型 | 四层诊断分数（Visual Quality / Control Adherence / Spatial Consistency / World Reactivity） | 分范式两条 track，不出总榜 | 反应类任务只给触发控制、不写明该发生的反应；同一控制意图适配为 SE(3) 轨迹 / 离散动作 / 语言以跨范式可比；reactivity 层实际只有 9 个模型，Goal Completion 只有 7 个 |
| **WorldSimProbe** | Benchmark | 18,608 controlled instances / 5 个 probe suite / 6 个开源 ACWM（RoboTwin 5,498 + ManiSkill 6,610 + LIBERO 6,500） | 按 Observable Simulator Contract 分解的 probe 分数（action-realization / interaction-response） | 无统一冠军：LingBot-VA 领先 RoboTwin 与 ManiSkill，Ctrl-World 领先 LIBERO | 把"动作是否被忠实实现"独立成层，是 world-model 评测里此前缺席的一环；六模型共享同一初始观测 / 动作流 / simulator seed / diffusion seed；跨平台排名一致性 ρ=0.695，但 suite 级排名与总分不一致；被测模型全为开源 ACWM，不含闭源与通用视频模型 |
| **WorldArena** | Benchmark | 公开 leaderboard，Track 1 生成质量 + Track 2 下游 policy 成功率 | EWMScore-P / Trajectory Accuracy / 任务成功率 | Track 1 [[Papers/2608-DreamXPhi\|DreamX-Phi]] EWMScore-P 60.65（2026-08-12 快照，31 个参赛条目第 1）；Track 2 Adjust Bottle 67.19% 并列第 2 | 引用时必须带版本与快照日期：WA2.0 在聚合前用 ground truth 给 Dynamic Degree / Flow Score / Motion Smoothness 设上限，同一模型的两项分量从 WA1.0 的 88.71 / 100.00 变成 WA2.0 的 22.90 / 5.81；库内另观察到 [[Papers/2607-FlowWAM\|FlowWAM]] 记录的 EWMScore 与 DreamX-Phi 表中同名条目差 3.5–3.7 而 Trajectory Accuracy 完全一致（CtrlWorld 48.20、IRASim 35.92），即同一基准名下至少流通两套聚合口径。Track 2 的鉴别力远低于 Track 1——Track 1 上 15.68 的 EWMScore-P 差只换来 5.86pp 的 policy 成功率差，Track 1 垫底的 IRASim 在 Track 2 仍有 61.33% |
| **LeWM 规划四件套（PushT / Reacher / Cube / TwoRoom）** | Benchmark | latent world model 的在线规划评测 | Online Success Rate | 已发表口径（Table 5，10 epoch）：[[Papers/2608-DALeWM\|DA-LeWM]] 98.7 / 87.3 / 80.7 / 96.0；LeWM 96 / 86 / 74 / 87；DINO-WM 74 / 79 / 86 / 100；PLDM 78 / 78 / 65 / 97 | 无单一冠军，四个环境上的排名互不一致；跨表读会碰到反例——DA-LeWM 自家 Table 1 里 LeWM 一 epoch 的 TwoRoom 98.0 就高于 DA-LeWM 十 epoch 的 96.0。已发表数字与同预算复跑混排是这套基准的主要口径风险 |
| **RoboMemArena** | Benchmark | 12 任务（本文采用的协议） | CSR（累计阶段成功） / TSR（任务成功） | [[Papers/2608-HyMeS\|HyMeS]] 66.2 / 60.1（π0.5 52.5 / 41.3）；[[Papers/2609-SimpleMemVLA\|SimpleMemVLA]] TSR 63.6（对其表内最强基线 +17.4，Transferring 类不领先） | 按遮挡、计数等类别分组，能暴露"预测式记忆在某些类别上是净损"——PrediMem 遮挡类 CSR 38.3 低于纯反应式 π0.5 的 50.4；12 任务协议为该文自定，与 PrediMem 发表的 26 任务口径不可比；SimpleMemVLA 的对比行有一部分引自 leaderboard，与 HyMeS 的数字不宜直接排序 |
| **RoboStress** | Benchmark | LIBERO 上叠加摩擦 / 齿隙 / 柔顺 / 重力补偿误差四类执行退化，7 个场景 | Success Rate | [[Papers/2609-SelfCompVLA\|SelfComp-VLA]] π0.5 56.6（Base 49.1 / DR 51.0 / RobustVLA 49.8，不含 Clean） | 退化落在执行层而非感知层，与 LIBERO-Plus 的视觉扰动正交；Clean 上方法基本无损（97.0 → 95.8） |
| **RoboDojo** | Benchmark | 42 任务，按 Memory / Precision / Generalization 等分项计分 | Score / Success Rate | [[Papers/2610-PhysEvo\|PhysEvo]] 68.14 / 62.00%（RoboDawn 54.63 / 47.17%） | 只有一个 score 口径、无噪声底；分项不同向（Generalization 反低），总分不代表泛化。另一套 harness 不是这一行：[[Papers/2611-UniRobotAgent\|UniRobotAgent]] 在同样 42 项仿真任务上 Qwen 31.39、Astra 51.90；19 项真机综合分 Qwen 53.50、Astra 80.50，该 agent 有深度输入，对照的 VLA 与 WAM 用 RGB |
| **ROSWORLD** | Benchmark | 五模型、40 对目标，官方评测器，决策上限 100 | 完成数 | [[Papers/2611-ROSWORLD\|ROSWORLD]]：原生 185/200，单臂 49/200，双臂 47/200；条件保留 48/185、47/185。Astra 单臂 23/40、双臂 28/40，Opus 单臂 11/40、双臂 3/40 | 观察和动作一起变，不是单一硬件变量。推理时物理仿真暂停。239/304 个失败 episode 耗尽决策预算。真实键鼠、机器人和连续时延未测 |
| **RobotWorld** | Benchmark | 五领域 84 个仿真任务 | 完成数（每模型每任务一条 rollout） | [[Papers/2610-RobotWorld\|RobotWorld]]：Astra 16/84，Opus 13/84，至少一个模型 21/84 | 主实验只经机器人动作工具改变环境。非动作预算、仿真暂停，以及各本体任务不同，挡住把差值读成形态效应。每个 model-task 一条 rollout，不支持稳定排序 |
| **RoboARCade** | Benchmark | 三类机器人、22 项长程仿真任务 | 子任务 rubric 的 Success | [[Papers/2611-RoboARCade\|RoboARCade]]：VIA 下 Astra 与 Opus 的错误成功声明分别占已尝试子任务的 24% 与 39% | Success 是子任务 rubric 的汇总。提高观测丰富度会同时抬高部分模型的任务分和每次试验成本。全部仿真 |
| **SIMPLER / SimplerEnv** | Benchmark | WidowX + GoogleRobot 的真机对齐仿真评测 | Success Rate | [[Papers/2608-WorldTokens\|World Tokens]] WidowX 71.5 / GoogleRobot 82.1；Bridge 四任务 [[Papers/2608-GalaxeaG05\|G0.5]] 87.3（次优 Xiaomi-Robotics-0 79.2，G0.5 摘要只引 π0.5 的 57.1） | 各文所取任务子集与训练数据不同——World Tokens 用 BridgeV2+Fractal 训练，[[Papers/2608-InContextVLA\|In-Context VLA]] 报 4 个 held-out WidowX 任务均值 72.4 且其中 Carrot 一项 56.3 低于四个基线——跨论文分数不可比；专题一表内同名行的 56.2%（Embodied-R1）取自另一套任务子集 |
| **REAL-Bench** | Benchmark | 241 任务 / 4 族（含用户交互） | Success Rate | REAL 8B（SUL 56.9%） | Privilege-free（无 oracle 感知 API）+ simulated user 模糊指令 |
| **FailBench** | Benchmark | 2,197 段操作视频 / 14 个来源统一成单一判定任务 | Macro Balanced Accuracy | [[Papers/2609-FailBench\|FailBench]] 报最好通用模型 0.77 | 被测对象是**成功判定器**而非策略：五个专门训练的失败检测器全部低于各自的基座模型（最大差 −0.088），最高分的已发表检测器 0.806 与"一律答失败"的 0.797 几乎无差，即公开分数可由类别不平衡解释。跨表口径不自洽——Table 2 与 Table 8 在全部 14 个子集上不一致，摘要所称 0.60 的接触类天花板与自家表内的 0.608 / 0.652 相左，该文的核查状态为 partial |
| **UrbanGround** | Benchmark | 香港城市沙盒，810 个实例，含长时程导航 | 分级成功率 | [[Papers/2608-UrbanGround\|UrbanGround]] 报 10 个模型长程导航 0.0–3.8% | 局部感知能力不随探索长度复合：同一批模型在短程子任务上并不失败，长程一档几乎全灭。地板效应下模型间无区分度，该基准当前主要用于证伪"把 MLLM 直接接成城市级导航体"的可行性 |
| **DroneCATS** | Benchmark | AirSim 无人机，100 个 episode / 182 次成功 | 成功率 + 宣布距离比 | [[Papers/2609-DroneCATS\|DroneCATS]]（无非 MLLM 基线） | 把"宣布任务完成"当成独立测量的能力：小模型飞得到却不宣布，前沿模型在 0.20–0.39 的距离比上过早宣布。其成功判据的敏感性被自家审计量化——换一条判据会翻转 182 次成功中的 95 次或 58 次，因此该基准的绝对数字依赖判据选择 |
| **MNIST-PRO** | Benchmark | glimpse 式 POMDP 主动感知（离线画布反事实） | 识别准确率 | [[Papers/2608-MNISTPro\|MNIST-PRO]] | 把"看哪里"与"看到之后怎么用"分开的最小设定：离线画布反事实把失败定位在获取之后的下游环节而非注视点选择本身。用途是诊断而非排名 |
| **PanoEnv** | Benchmark | 595 张 ERP 全景 / 14,827 条空间推理 QA | QA 准确率 | [[Papers/2606-PanoEnv\|PanoEnv]]（规则式 GRPO，+3.59pp） | 几何真值同时供给题目与规则式奖励，因此训练与评测共享同一生成过程；缺 SFT 对照，+3.59pp 与"在域内数据上训练过"不可分离 |
| **DexGraspNet** | Benchmark | Dexterous grasping | Grasp Success Rate | - | 多物体 dexterous hand benchmark |
| **Habitat** | Benchmark | Navigation | SPL, Success Rate | - | Embodied navigation simulation |
| **AI2-THOR** | Benchmark | Navigation + Manipulation | Task Success | - | Household environment simulation |

**Benchmark 演进趋势**：
- 从 single-step evaluation（grasp success）到 long-horizon evaluation（CALVIN, LIBERO）
- 从 single-robot to cross-embodiment（Open X-Embodiment）
- 从 simulation-only to sim-to-real validation（RoboTwin 2.0 randomized settings）
- 从 task-specific to language-conditioned generalization（CALVIN）
- 从特权感知接口到 privilege-free 可部署接口（REAL-Bench：无 oracle object list / teleport 工具）
- 评测对象从 policy 扩展到 world model evaluator 本身（WMBench：paired real/WM rollout 的 outcome agreement）
- 从检查显式指令是否被实现，到考察指令未写明、但可从初始场景推出的后果（[[Papers/2608-WorldExam|WorldExam]] 的 World Reactivity 层只给触发控制，把该发生的反应留空）
- 在"世界是否反应"之前再加一层"动作是否被忠实实现"（[[Papers/2608-WorldSimProbe|WorldSimProbe]] 的 Observable Simulator Contract），并把 judge 的判定规则本身当作必须报告的实验条件——同一批 rollout 上 VLM 二元 action-following 判断判正 91.7%，人工只判 42.2%
- 鉴别力可以靠换轨迹分布而非换任务取回：用同一批 ACWM 生成的数据训 policy，standard 轨迹下成功率挤在 78–86% 分不开，OOD 轨迹下分离成 53 / 34 / 21%
- 反向趋势：主力 suite 的鉴别力在下降。LIBERO 上语言指令可被 task-ID 近乎无损替代、RoboTwin 2.0 已进 92-94% 饱和区，"更强"的边际证据越来越薄
- 同一基准名下已经流通多套聚合口径，引用必须带版本与快照日期：WorldArena 2.0 用 ground truth 给三项分量设上限后，同一模型的两项分量从 WA1.0 的 88.71 / 100.00 变成 22.90 / 5.81，而两篇论文记录的同名条目 EWMScore 相差 3.5–3.7、Trajectory Accuracy 却完全一致（[[Papers/2608-DreamXPhi|DreamX-Phi]] 与 [[Papers/2607-FlowWAM|FlowWAM]]）
- 与基准无关、只与报告方式有关的第二类失真同样常见：选择规则不对称（[[Papers/2608-SpatialMemoryAgent|SMA]] 每个数字取 10 次 pass 的 best checkpoint，baseline 无同等规则）、指标本身偏向条件复制（[[Papers/2608-Hydra0|Hydra-0]] 的 gripper EPE 上零样本模型比微调基线低一个数量级）、摘要口径窄于正文（[[Papers/2608-Zetta|Zetta]] 的 90.8% 对全量 71.13%）
- 但鉴别力未必是消失，可能只是被 canonical 模板掩盖：LIBERO-Para 只改写措辞就把同一批模型从 72-98% 打回 4-77%（[[Papers/2608-GSRParaVLA|GSR]]），说明"换一套指令表述"这一最低成本的扰动即可重新拉开差距。饱和区的正确读法是评测协议过窄，而非任务已被解决
- 评测对象继续上移到**判定者本身**：[[Papers/2609-FailBench|FailBench]] 把 14 个来源统一成"这次操作是否成功"的单一判定任务，天花板 0.77，且五个专门微调的失败检测器全部低于自己的基座模型——这意味着 runtime monitor、自动课程与 rollout 筛选这三类依赖成功判定的基础设施都建在一个未被量化的误差之上；[[Papers/2609-DroneCATS|DroneCATS]] 则把"宣布完成"从成功判据里拆出来单独计分
- 成功判据本身是可选的实验条件，而非基准的固有属性：DroneCATS 的审计显示换一条判据会翻转 182 次成功中的 95 次或 58 次，[[Papers/2608-ZeroWAM|Zero-WAM]] 修改了两个 RoboTwin 任务的成功判据，[[Papers/2608-InstructMove|InstructMove]] 则把 Reach 的判据从"命中任意目标"改成"命中与指令一致的目标"——后者是把判据当成构造工具的正面用法
- 归一化与聚合口径已足以改变名次，须与分数一起引用：LIBERO-Plus 的 Overall 为七轴非加权均值（按实例加权约低 2pp）且需要 `LIBERO_PLUS_FIX_LANG` 才可比（[[Papers/2609-LatentInterfaceTraining|LIT]]）；[[Papers/2609-OpenWAM|OpenWAM]] 同一张表里 Avg 在两个基准上加权、另两个不加权且未声明；[[Papers/2609-PhysBrain15|PhysBrain 1.5]] 用自研 micro-averaged F1 重跑十个点定位基准并统一重评 28 个 benchmark，等于在既有口径之外另立一套
- 基线档位也需要声明：不微调预训练 policy checkpoint 的工作（LIT）与微调档的绝对值处在不同 regime，混排会得到反向结论
- 执行层退化（RoboStress）与感知层扰动（LIBERO-Plus）是两套正交的鲁棒性口径，一篇只报其一时不能推断另一侧；执行期介入方法（CommitFlow / VLA-Feedback / SelfComp-VLA）目前各用自建扰动集，跨篇数字不可排序
- 动作通道本身是评测条件。[[Papers/2312-RoboTest|RoboTest]] 用外部视觉和四自由度触屏臂探索 20 个 Android App，覆盖率事后用 Jacoco 评估，另有两个 LVGL App；不报告语言指令下的任务成功率。[[Papers/2512-SeeControl|See-Control]] 的画面来自实时屏幕镜像，动作是真机械臂的单点接触：ESO 155 项，其中 140 项单 App、15 项跨 App；标准单 App 简单 11/13、困难 1/11、跨 App 2/15。镜像不包含相机眩光和运动模糊。[[Papers/2604-RFNIT|RFNIT]] 在五个 Android App 上给出组件原型（2.0 mm、91% mAP@0.5、OCR 大于 95%），端到端长程比较仍是评测计划。这三篇与软件包裹里 GUI 相对文本 API 至多 4.0 个指标点的差距（路线 1）不是同一个动作通道，不能互相外推
- 同一官方评测器下的配对目标，仍可能把观察和动作绑在一起换。[[Papers/2611-ROSWORLD|ROSWORLD]] 的完成数下降因此不能当成某一硬件变量的因果估计。写控制程序的仿真高分（[[Papers/2610-OpenRUA|OpenRUA]]）在推理时可暂停物理，与 LIBERO-Pro 的 40 对全量均值不是同一协议。跨本体完成数（[[Papers/2610-RobotWorld|RobotWorld]]）里各本体的任务不同，不能单独读出形态效应

---

在长程仿真评测中，[[Papers/2610-RobotWorld|RobotWorld]] 用统一多模态协议比较多种本体，[[Papers/2611-RoboARCade|RoboARCade]] 提供可替换接口以拆开 agent 和环境约束。统一协议不代表不同本体面对的是同样难度，也不应将仿真结果上推为真机迁移。

## Key Takeaways

1. **VLA Foundation Model 已成为主流范式**：RT-2 证明 web-scale VLM knowledge 可直接迁移到 robot policy，RT-X 建立 cross-embodiment training 的 positive transfer 现象，OpenVLA 开源生态使研究门槛大幅降低。

2. **Diffusion Policy 是 action generation 的有效方法**：Multimodal action distribution modeling 解决 BC 的 mode collapse，在 manipulation tasks 上广泛验证。SeedPolicy 的 SEGA module 解决 long-horizon observation 压缩瓶颈。

3. **VLM→VLA 迁移需要 data alignment 与表征保持**：EmbodiedMidtrain 发现 VLA data 与 VLM distribution 存在显著 gap；[[Papers/2606-Act2Answer|Act2Answer]] 进一步测得 robotics 微调使语义类知识掉 20-40 分（知识中层仍可解码、动作头读不出——问题在读出通路），[[Papers/2607-AnchorAlignVLA|Anchor-Align]] 证明 frozen VLM 锚定可低成本修复且不牺牲动作性能——防遗忘机制（co-training / anchoring）应成 VLA 训练默认件。

4. **World Model 已分化出五种角色并成为 competitive policy 范式**：policy（WAM：[[Papers/2607-ABotM05|ABot-M0.5]] / [[Papers/2607-FlowWAM|FlowWAM]] 在 RoboTwin 2.0 超纯 VLA）、训练期表征塑造（[[Papers/2608-WorldTokens|World Tokens]] / [[Papers/2608-JEPAWAM|JEPA-WAM]] / [[Papers/2608-MobileWAM|MobileWAM]] 让未来分支只经梯度起作用、推理时整体删除）、planner（[[Papers/2607-WorldActionPlanner|WAP]] 把 policy 降级为工具，compositional LIBERO-Long 72 对 π0.5 的 4；[[Papers/2606-PointWorld|PointWorld]] 干脆不要 policy，由 MPPI-MPC 直接在 3D point flow 的预测动力学上求解）、数据引擎（[[Papers/2607-RynnWorldTeleop|RynnWorld-Teleop]] 数字遥操作）、policy evaluator（[[Papers/2607-GigaWorld1|GigaWorld-1]] evaluator-world agreement）；代价是推理开销与新攻击面（[[Papers/2607-BadWAM|BadWAM]] 的 action-imagination 解耦）同步出现。planner 与 evaluator 两个角色消费的是判别能力，而 [[Papers/2607-PhiZero|Phi-Zero]] 表明生成保真度不蕴含判别正确性——这两条路线不能靠视频质量指标验收。[[Papers/2608-WorldExam|WorldExam]] 把这条判断扩到跨范式 20 个模型：language-driven 一族的视觉质量均值只跨 79.64–81.04，同族任务均值却从 39.85 铺到 65.02；其反应类任务的典型失败（被接触物体不变、主体穿过去）与 [[Papers/2607-GigaWorld1|GigaWorld-1]] 的 contact-sensitive optimistic bias 出自不同团队、数据与评测目标，却落在同一处环节。这处失效的**方向**则记为争议：[[Papers/2608-WorldSimProbe|WorldSimProbe]] 在 simulator 验证过的无接触场景里做的 audit 是 50/50 全为 contact hallucination、无一例 omission，与 WorldExam 记录的 omission 相反，而两个基准的 case 构造决定了各自只能看见一半（前者只罚编、后者只罚漏）。能保留的共识止于"contact 是共同失效环节"；对下游的含义则相反——漏接触让 planner 低估后果，编接触让 evaluator 高估成功。planner 角色还有第二个独立的必要条件：[[Papers/2608-DALeWM|DA-LeWM]] 把"latent 是否编码了任务量"与"latent 之间的距离能否把候选按真实进展排序"拆成两条逻辑独立的性质，并给出四个 probe R² 只差 0.03 而在线成功率相差 43pp 的对照——表征探针测不出可规划性。而这些角色各自消费什么坐标的动作，眼下是开放分歧：optical flow、3D point flow、图像平面稀疏点轨迹、每臂 SE(3) 相对变换、与语言共享词表的离散码，五种接口之间没有任何交叉实验（路线 3）。这些接口主张还共同缺一条下界：[[Papers/2609-H3World|H3-World]] 的恒定动作对照显示冻结骨干加一句全局提示即可给出与适配后模型几乎相同的方向分离度（301.8 对 300.5）。设计结论本身也可能不外推——[[Papers/2609-OpenWAM|OpenWAM]] 在统一训练器下重测可见性掩码，最优选择在具身预训练前后翻转，而全部反转依赖 ≤0.72pp 的单次运行差值；同一研究还给出两条反向读数：16 种异步去噪配置全部输给同步对角线，具身预训练的增益几乎全在 OOD（+12.12pp）而非分布内（+0.68pp）。第六种取法是把世界状态整个搬出像素、写成可执行程序（[[Papers/2608-CodeAsWorld|CodeAsWorld]] 的 MuJoCo 场景 JSON、[[Papers/2609-ProgrammableWM|ProgrammableWM]] 的规范状态引擎加渲染器），但两篇都没有做表示层面的对照实验，其分数目前不能支持"显式状态优于隐式状态"。

5. **RL 正从 imitation 走向 true policy optimization**：LongNav-R1 的 multi-turn RL + horizon-adaptive advantage 证明 trajectory-level optimization 比单步 SFT 更适合 long-horizon tasks；[[Papers/2607-REAL|REAL]] 补充了 BC 过拟合的直接观察（SFT 第 2 epoch 在开放词表 split 倒退、RL 修复并超越）。

6. **安全与可靠性开始被系统性关注**：VLA Safety Survey 定义了新问题域——VLA 的不可逆物理后果、多模态攻击面、实时约束带来区别于 LLM safety 和 classical robotic safety 的 unique challenges；[[Papers/2607-BadWAM|BadWAM]] 补充 WAM 特有的 world-action drift 威胁，[[Papers/2607-RobustExecAgenticRL|RobustExec]] 给出 runtime 执行监控 + 回滚恢复的廉价方案（proprioception-only 指标，无需 VLM）。同一结构正在往代码空间迁移：[[Papers/2608-Zetta|Zetta]] 把监控者换成离线 agent 写出的 critic 代码，逐 action chunk 判定并按 re-entry contract 切出/交还 VLA，从而把可靠性开销与 policy 推理开销解耦（对照的 RPent 每决策点调一次 LLM，392–513 s/episode）。冻结 GR00T N1.5 在 RoboCasa 从 73.56% 到 93.56%、冻结 π0.5 在 LIBERO-Pro 从 32.00% 到 71.13%，但增益归因未被隔离——无 ablation 章节，两张表里唯一的非 Zetta 行就是自家基座，且 baseline 拿不到额外执行步数、bounded retry 与外部工具。可带走的是 formulation 而非百分点。

7. **数据瓶颈的答案正收敛到 human/手持视频 + 强 curation + 可部署 fidelity**：[[Papers/2607-EgoSteer|EgoSteer]]（9.6K 小时 egocentric，scaling log-linear）与 [[Papers/2607-XiaomiRobotics1|Xiaomi-Robotics-1]]（100K+ 小时 UMI，data scale 边际收益大于 model size）给出 data scaling 直接证据；[[Papers/2607-HiFiUMI|HiFi-UMI]] 则表明 3 mm pose、原生双夹爪相对位姿、硬件同步与 wide FoV 的联合 fidelity 足以让 UMI 承担 target-task post-training。跨工作共同点不是“任意视频都可用”，而是 curation、表示一致性与 capture fidelity 共同构成数据引擎。

8. **实时性与能力未必互斥，但现有 benchmark 对二者都在丧失鉴别力**：[[Papers/2607-TurboVLA|TurboVLA]] 移除 LLM 后以 0.2B / 32 Hz 在 LIBERO 拿到 97.7%，同时自证 LIBERO 的语言条件近似闭集分类（task-ID 替换仅 −2.3pp）；[[Papers/2607-PhiZero|Phi-Zero]] 在生成类物理 benchmark 领先而在 IntPhys2 Hard 接近随机。两处的共同含义是，饱和或低鉴别力的评测让"更快"与"更懂"都难以证伪；效率与物理理解的下一步进展，前置条件是先造出能区分它们的评测，而不是继续在现有 suite 上刷分。LIBERO-Para 给出了造这类评测的一个廉价样板——不动物理任务、只改指令措辞，就把同一批模型从 72-98% 打回 4-77%（[[Papers/2608-GSRParaVLA|GSR]]）；但它自身也划出边界：LIBERO-Goal 的 10 个任务共享同一视觉场景，它测出的是 paraphrastic invariance，仍不足以把"语言条件化"与"任务索引"分开。[[Papers/2609-MINERVA|MINERVA]] 把这一点推到底：0.54M 参数、无语言编码器的 task-ID 小 CNN 在 LIBERO 拿到 95.05，打乱 task ID 掉到 6.5%，而 LIBERO-Plus 只有 46.7——LIBERO 测的是按任务索引的视觉运动记忆。

9. **VLA 的语言鲁棒性首先是架构问题，不是数据问题**：[[Papers/2608-GSRParaVLA|GSR]] 用因果干预把失效位置定位到动作策略对 joint vision-language 编码漂移的敏感性——任务语义在语言主干里保留完好（Retrieval@1 0.941 / 0.675 / 0.516，chance 0.1），只替换最后一个融合 block 的语言特征即消除 96.8% 的动作差异；把指令语义改由一条不看图像的冻结文本编码器承担，只用 canonical demonstration 就把 SmolVLA 的 Full Para 从 4.47 提到 49.12。竞争解释（容量、多一个语言编码器）被三个落在同一数值上的对照排除。适用范围须同时记住：全部仿真证据来自 10 任务共享场景的闭集设定，且无统计区间与多 seed，因此这条结论支持的是"扩数据不是唯一解"，不是"语义泛化已被解决"。同一批现象还有第二种定位在竞争：[[Papers/2608-CofactVLA|CofactVLA]] 把病因写成 latent visual confounder 经 backdoor path 绕过语义意图直接决定动作，靠推理期的反事实分支做减法拿到零样本 LIBERO-Plus 69.1 与真机 OOD 75.8 对 π0.5 的 23.5。两者的证据强度并不对称——GSR 有行为层探针与因果干预直接支持其定位，而 CofactVLA 的 backdoor 假设全程未被经验检验，且其最弱的一列恰好是 Language（71.8，低于 OpenVLA-OFT_m 的 81.0）。最小鉴别实验是把 GSR 的行为层 Retrieval@1 探针搬到真机 OOD 设定下重跑。更靠前的一层问题由 [[Papers/2608-InstructMove|InstructMove]] 提出：在现有基准里语言常常根本不被需要——泛指、空串或完全无关的指令下 any-object Reach 仍有 1.00 / 1.00 / 0.99，18 次 Reach 失败里 15 次抓了与目标共享单个显著属性的干扰物，即策略响应的是指代短语中的一个属性而非整个短语。同向的第三处读数来自 [[Papers/2609-LatentInterfaceTraining|LIT]]：其视觉瓶颈在 LIBERO-Plus 的七轴中只在 Language Instructions 一轴出现退化（−2.11 / −0.92），可证伪的假设是位姿重建目标不要求区分物体身份，因而会挤掉指代信息——该假设尚无实验检验。

10. **触觉进入 VLA 已成事实，但"预测式触觉"的收益归属未定**：[[Papers/2607-N0VTLA|N0-VTLA]] 把触觉做成预测目标并给出可信的表征探针（latent `z` 在 32 候选池 top-1 92.3，chance 3.2），[[Papers/2607-N0TWAM|N0-TWAM]] 的消融却显示去掉**反应式** observed 通路比去掉**预测式** predicted 通路损失更大，且最大单因素是预训练数据量而非任何触觉设计；N0-VTLA 自己的 ALTER 结果也显示 offline RL 是主导项、触觉预训练是二阶项。两篇同团队、共享私有数据与基准，本 survey 记为争议而非共识。与路线 3 的 [[Papers/2607-STWAM|ST-WAM]]（新增 DINO 未来分支，单独使用反而低于纯 VAE 基线）合看，2026-08 的两组证据指向同一个方法论问题：**给模型加一条"预测更多模态/更多表示的未来"的通路时，增益常常不来自"预测"这一半**。

11. **"训练期消费、推理期删除"跑通了，而收益归接口形状、不归"预测未来"本身**：[[Papers/2608-WorldTokens|World Tokens]]、[[Papers/2608-JEPAWAM|JEPA-WAM]]、[[Papers/2608-MobileWAM|MobileWAM]] 三组各自采用同一模板——用注意力掩码或冻结目标切断 action 对未来 token 的可见性，使未来分支在部署时不实例化，推理开销退回到不含该分支的水平（61.85 ms 在 π0.5 的 1.1× 以内、85 ms 对 ABot-M0 的 125 ms、938 ms 对同类 WAM 的 4950/8126 ms）。三者的消融合起来给出比成功率更硬的读数：同一条预测通路的效果可以从净损摆到显著增益，取决于监督如何接进主干——World Tokens 把 world token 从排他上下文改成可旁路即 97.0→94.1（低于完全不做 world modeling 的 95.0），首帧锚点由 Canny 换成 RGB 更掉到 91.5；JEPA-WAM 取 backbone 全部隐藏层 73.1 低于只取 Lower-16 的 76.5；MobileWAM 把递归模块从 transformer 换成 MLP 得 46.3，低于完全不加 foresight 的 50.2，tap 层从均匀 4 层改成全部 30 层则 58.2 崩到 37.1。这与 #10 互补：不控制接口形状而报告"加了未来预测所以更好"，在当前证据下不构成有效归因。三篇各出自一个团队、主基准两两不重合、无交叉复现，消融均在各自 in-domain 设定内完成。被删掉的也不限于"未来"这一种东西：[[Papers/2608-StellaVLA|StellaVLA]] 把检索来的示范前缀与语言化的空间推理挂在一条只活在训练期的自回归分支上，推理时整条语言分支摘掉、示范前缀的 KV 缓存复用，单步从推理期联合解码语言的 3177 ms 回到 91 ms（约 36×）。代价是依赖被换到了检索端——去掉示范 LIBERO 从 98.8 掉到 62.4，给错任务的示范掉到 44.9，而同表的 StarVLA-OFT 在无示范设定下是 96.6。2026-09/10 的四篇把这条判断推进到"推理期是否需要显式消费预测"：[[Papers/2610-WAVE0|WAVE-0]] 只把世界模型当辅助损失已把 RoboTwin 2.0 从 80.38 抬到 89.51，显式条件化再加约 2 点；[[Papers/2609-FOCAL-VLA|FOCAL-VLA]] 的条件化贡献 +4.9；[[Papers/2610-UNITAS|UNITAS]] 的 scene-flow 损失只有 +0.73，推理时整条 flow 分支跳过；[[Papers/2609-WorldAgen|WorldAgen]] 去掉 world modeling 掉 0.91 个 CALVIN 平均长度，测试时训练的增益却与噪声同量级。世界模型的收益目前主要以训练期监督兑现。

12. **"VLM 编码器 + 独立动作专家"不再是唯一可行的 foundation 配方**：[[Papers/2608-GalaxeaG05|Galaxea G0.5]] 让单个 transformer decoder 在共享 token vocabulary 上以单一 next-token cross-entropy 同时产出 CoT 与离散动作码，在同数据、同算力、同控制栈的真机微调上拿到 76.7%，对照 π0.5 的 53.3% 与 GR00T-N1.7 的 24.4%；2025 BEHAVIOR Challenge 上 1 个 post-training epoch（0.2904）即超过四 checkpoint 的冠军方案（0.2605）。让这条路在 foundation 规模上可行的是三个组件而非架构本身——跨本体 RVQ action tokenizer（27 维统一动作空间 + active-part 预测）、原生 CoT 流、ViT 内插的 factorized spatio-temporal visual memory；单条自回归流带来的结构性红利也很具体：CoT 可在推理期换成本换收益、GRPO 无需改架构即可接入、零样本指令跟随有语言先验兜底。但它的区分度只在真机、BEHAVIOR 与 DROID 三个 regime 上成立，LIBERO 对次优 +0.2pp、RoboTwin 2.0 +1.1pp 都落在饱和带；原文"零样本指令跟随超过 post-train 过的 π0.5"这句与自家 Fig 10 相反（π0.5 在 50H post-training 下 68.8% 高于 G0.5 零样本 65.6%），本 survey 不采纳该表述；低对比度与半透明物体上 60% 对 π0.5 的 90%；模型只训了 2B 一个尺寸，无 scaling 证据。

13. **零参数或冻结对照能吃掉相当一部分头条增益，而多数论文不报这条基线**：2026-08/09 的九处独立读数指向同一件事——[[Papers/2609-H3World|H3-World]] 的恒定动作对照里冻结骨干加一句提示得 301.8，适配后的模型 300.5；[[Papers/2609-SparseResidualWM|SparseResidualWM]] 的 no-op 基线在被推动物体上与结构化模型持平（0.470 对 0.466），整体 L2 在 N=8 时完全相同；[[Papers/2608-PRACTICE|PRACTICE]] 不含任何学习的 BPE 技能库贡献 +16.4，全部三个学习阶段合计只有 +9.0；[[Papers/2608-ZeroWAM|Zero-WAM]] 只用文本、不给人类视频的变体已拿到 39.44（完整模型 46.95）；[[Papers/2609-ShowHarness|Show-Harness]] 的任意符号加书面约定 19/20 与语义名称加约定 20/20 基本无差；[[Papers/2609-FailBench|FailBench]] 里得分最高的已发表失败检测器 0.806 与"一律答失败"的 0.797 几乎无差；[[Papers/2609-2AM|2AM]] 只留语言的消融三项均低于同篇 π0 复现；[[Papers/2609-RealTimeExpoFT|Real-Time EXPO-FT]] 的延迟无感知 RL 18.8/30 与无 RL 但带实时分块的 18.0/30 打平；[[Papers/2609-ProgrammableWM|ProgrammableWM]] 的像素对齐控制图本身已编码被计分的状态。可操作的推论是把这条基线升格为投稿前的必做项——**给每个"学出来的组件"配一个零参数的平凡对照，给每个"新增的外部环路"配一个只保留其额外条件与额外执行步数的对照**。[[Papers/2609-LatentInterfaceTraining|LIT]] 提供了正面模板：其消融表专门为三种最自然的竞争解释各配一行（纯 query 接口 65.70 / 分阶段训练 65.46 / 仅加 pose 监督 65.45），三行都停在离完整方法 6pp 以外，主张因此可被证伪地立住。2026-09/10 又添三处：[[Papers/2609-EmbodiedSkills|EmbodiedSkills]] 的学习式 WAM 重排在 MT50 上 78.64，免训练的 KeyStone 78.20；[[Papers/2609-ReactHuman|ReactHuman]] 七个 MLLM 的平均 SAA 54.0 只比"一律躲开"高 3 点；[[Papers/2609-WISE|WISE]] 不加调度、在全部状态上想象只得 60.4，与基座 57.8 相近，而其调度器本身又缺一条按夹爪开合选状态的零成本对照。
14. **执行期闭环已分化出五个互不替代的介入点，而它们之间没有共同基准（2026-09/11）**：chunk 级截断与换技能（[[Papers/2607-RobustExecAgenticRL|RobustExec]] / [[Papers/2608-Zetta|Zetta]]）、去噪末步改写（[[Papers/2609-VLAFeedback|VLA-Feedback]]，动态任务 27.5% → 85.0%）、阶段级语义前置核验（[[Papers/2609-CommitFlow|CommitFlow]]，π0.5 在 RoboTwin 2.0 Avg.10 53.2 → 75.9）、动力学级残差自补偿（[[Papers/2609-SelfCompVLA|SelfComp-VLA]]，RoboStress 49.1 → 56.6），以及介入之前的运行时风险预测（[[Papers/2609-VLAScope|VLAScope]]，第 60 步 ROC-AUC 0.8497）。四处都把 base policy 冻结、把改动放在外面，但各用自建场景与自家 π0 / π0.5 基线，没有任何两篇互比。两条反向读数应随结论一起传播：直接用残差修正动作得 23.6、远低于基线 41.7（SelfComp-VLA），局部恢复率 45.8% 只换来 18.1% 的任务成功（CommitFlow）——介入信号正确不等于介入有效，介入成功不等于任务成功。harness 侧出现了第一个到真机的无权重自演化（[[Papers/2610-PhysEvo|PhysEvo]]，PiPER 五任务 84.00%），其评分没有噪声底，而接口自由度一项（Joint 100 对 TCP 40）与 Show-Harness 的离散符号答案相反。第五个介入点是出手前的候选重排（[[Papers/2610-DiVeR|DiVeR]]，RoboCasa 18 个 atomic 任务上 π0.5 Best-of-16 43.1 → 54.7），同样只对自家基线报告；学习式 WAM 打分器在 MT50 上被免训练的 KeyStone 几乎追平（[[Papers/2609-EmbodiedSkills|EmbodiedSkills]] 78.64 对 78.20，区间跨零）。同一条边界出现在离线 reset 和扰动协议上：[[Papers/2609-LIBERORecover|LIBERO-RECOVER]] 的恢复数据提升不跟着标准成功率走；[[Papers/2607-HarnessVLA|Harness VLA]] 在 LIBERO-Pro 上从直接 50.0% 到 Claude Code 82.4%，标准 LIBERO 总体只从 95.3% 到 96.0%，Spatial 与 Goal 下降。冻结 Actor 与 Reflector、只改操作指导的 [[Papers/2611-EmbodiedHarness|Embodied-Harness]] 在 Piper 真机三任务各 10 次上为 96.7% 对 π0.5 的 40.0%；第 0 至 4 轮的仿真曲线（RoboTwin C2R 59.2%→82.4%，RoboSPA-Long 43.0%→59.5%）不能用来估计真机持续学习的幅度。

---

## Open Problems

### 核心技术挑战

1. **Sim-to-Real Gap 的系统性解决**：尽管 domain randomization、adversarial training 有进展，但真实世界的 lighting variation、material diversity、dynamic obstacle 等仍难以完全模拟。需要更 robust 的 sim-to-real transfer framework。

2. **Dexterous Manipulation 的精度瓶颈**：VLA 在 coarse manipulation（pick-and-place）表现良好，但 fine-grained dexterous manipulation（如 tool use、precision assembly）仍不如 specialized methods。

3. **Long-Horizon Credit Assignment**：Multi-step tasks 中 reward 稀疏，LongNav-R1 的 horizon-adaptive advantage 是有价值的尝试，但 generalizable solution 仍需更多验证。

4. **Real-Time Inference Constraint**：VLA 模型推理开销大，diffusion policy 需要 multiple denoising steps。如何在保持 policy quality 的同时满足 sub-second latency 是 deployment bottleneck。WAM 路线加剧此矛盾——每次出 action chunk 需跑 5B 级视频去噪（RynnWorld-4D 890ms 前向 / 9Hz），且多数 WAM 论文回避报告 latency（FlowWAM）。反向证据来自 [[Papers/2607-TurboVLA|TurboVLA]]：完全不含 LLM 的 V+L→A 架构以 0.2B / 32 Hz 在 LIBERO 与 RoboTwin 2.0 保持竞争力，说明至少在闭集任务分布上 latency 与成功率不构成硬 trade-off。真正未解的是开放指令与 OOD 条件下这一 trade-off 是否重新出现——该文没有相应实验，问题从"能不能又快又准"变成"快的代价落在哪类泛化上"。WAM 侧的部分答案已经出现：把 world modeling 降为训练期信号、推理时删除未来分支，可以把开销压回不含该分支的水平（[[Papers/2608-WorldTokens|World Tokens]] 61.85 ms、[[Papers/2608-JEPAWAM|JEPA-WAM]] 85 ms、[[Papers/2608-MobileWAM|MobileWAM]] 938 ms）。但这条答案是有代价的——推理期的想象、搜索与重规划一并被放弃，planner 与 evaluator 两个角色不能这样做；剩下的问题是"训练期塑造的表征"能否替代"推理期的显式前瞻"，目前没有任何工作在同一任务上直接对比这两种用法。同一 trade-off 的第三个落点是语言分支本身：[[Papers/2608-StellaVLA|StellaVLA]] 若在推理期联合解码语言，单步 3177 ms；把整条语言分支摘掉、只留它在训练期塑造出的动作表征，回到 91 ms（示范前缀 KV 缓存复用），代价约 36×。这与路线 1 的三行对照（生成并监督文本 / 注入但对证据计 loss / 注入且只监督 action token）指向同一个量——推理期生成文本的开销与它带来的动作增益至今没有在同一 backbone 上被正面核算过。延迟的第四个落点在去噪过程内部：[[Papers/2609-VLAFeedback|VLA-Feedback]] 让冻结 planner 在倒数第二步停下，由一个 1.19M 参数的模块以 2 ms 完成最后一步并消费最新观测，planner 0.625 Hz 与反馈 10 Hz 分频运行；收益只在动态任务上出现（27.5% → 85.0%），静态任务持平，反应窗口有闭式上界。上下文长度是另一条代价轴——[[Papers/2610-LongWAM|Long-WAM]] 的 per-chunk 延迟随历史从 74.6 ms 升到 341.0 ms（RTX 5090），NVFP4 量化可压回 107.4 ms 而成功率只降 0.9。"训练期塑造能否替代推理期显式前瞻"已有第一批同 backbone 读数（路线 3）：[[Papers/2610-WAVE0|WAVE-0]] 的显式条件化相对只做辅助损失多约 2 点、多付 18.8 ms，[[Papers/2609-FOCAL-VLA|FOCAL-VLA]] 多 4.9 点；planner 与 evaluator 两种角色上的同类对照仍然缺席。在高层语义规划器侧，通过流式生成、运动期视觉中断或异步条件排队把推理与机械臂运动重叠已成为另一条降时延路径（[[Papers/2612-StreamRUA|StreamRUA]]、[[Papers/2612-Lento|Lento 1.0]]、[[Papers/2611-RART|RA-RT]]），但单轮首 token 耗时、排除传输的云端稳态均时与含中断重规划的整回合耗时之间差异显著，从物理扰动发生到机械臂实际停稳的统一时钟时延仍普遍缺失。

### 数据与评测挑战

5. **高质量 Robot Demonstration 的获取成本**：Teleoperation data 质量高但收集成本高；autonomous collection 需要成熟 policy。Human 视频与手持采集路线（EgoSteer / Do as I Do / Xiaomi UMI / HiFi-UMI）已给出部分答案，但瓶颈从“有没有数据”转移到 curation、fidelity specification 与验证：在线视频仅 ~5% 直接可用于灵巧学习；HiFi-UMI 的 parity 依赖约十倍 task-specific trajectory 数且没有逐因素 ablation。下一步需要固定 sample count 与 scene coverage，正交降级 pose、synchronization、relative-pose 与 FoV，才可形成可迁移的 deployment specification。

6. **Cross-Embodiment Morphology Gap**：RT-X 展示 positive transfer，但不同 robot 的 kinematics、dynamics、action space 差异仍限制 transfer efficiency。如何设计更 universal action representation？候选正在收敛：相机系相对 state-action（EgoSteer）、end-effector delta pose（Xiaomi-Robotics-1）、optical flow（FlowWAM）、frame-level latent action（ABot-M0.5）、由 URDF 经正向运动学生成的 3D point flow（[[Papers/2606-PointWorld|PointWorld]]，每个 gripper 约 300–500 点，state 与 action 落在同一空间因而与关节数、自由度、夹爪构型脱钩）——共同点是 embodiment-agnostic 的中间表示，但无定论。PointWorld 还给出一个反直觉的方向性证据：gripper-only flow 优于 whole-body flow，说明这类表示的收益不随建模点数单调增长；其未闭合处在于主指标是 ℓ2 flow error 而非任务成功率。2026-08 又添了三种互不兼容的取法：图像平面上的稀疏点轨迹（[[Papers/2608-Hydra0|Hydra-0]]，N 条轨迹 × H+1 个像素位置 + 可见性，几何路线由 URDF 投影生成、纯视频路线由 tracker + 分割掩码分配）、按注意力头分组注入的每臂 SE(3) 相对变换（[[Papers/2608-DreamXPhi|DreamX-Phi]]，把 PRoPE 的相机位姿换成末端执行器位姿，夹爪开合作为 per-arm bias）、与语言共享词表的 RVQ 离散码（[[Papers/2608-GalaxeaG05|G0.5]]，27 维统一动作空间 + active-part 预测）。这是分歧扩大而非收敛：五种接口之间没有任何交叉实验，且各文对"哪一路信息更重要"的方向性结论互相矛盾——PointWorld 报 gripper-only 优于 whole-body，Hydra-0 的 gripper EPE 被证明主要测条件复制，DreamX-Phi 则把 optical flow 从主通道降为两条互补通道之一。现有指标还不中立，所以连一个能把这些接口排序的公共评测都尚不存在。

7. **真实环境评测的覆盖率与鉴别力**：Benchmark 多在 simulation 或特定 lab setup，缺少真实 home/factory/outdoor 环境的 systematic evaluation。Safety-critical scenario testing 几乎空白。World model surrogate 评估（GigaWorld-1 / WMBench）提供低成本替代路径，但对 contact-sensitive failure 的 optimistic bias 未解——false-success 会系统性放行危险 checkpoint，false-success rate 应成必报指标。覆盖率之外还有鉴别力：LIBERO 上把语言指令换成 task-ID embedding 只掉 2.3pp（[[Papers/2607-TurboVLA|TurboVLA]]），意味着它主要测闭集任务执行而非语言理解，"语言条件化"类方法的收益在其上无法被验证；物理侧同构——生成类指标（Physics-IQ）与判别类指标（IntPhys2 Hard）在 [[Papers/2607-PhiZero|Phi-Zero]] 上给出相反排序，而 [[Papers/2608-WorldExam|WorldExam]] 给出同规模证据：language-driven 一族的视觉质量均值只跨 1.4 分（79.64–81.04），任务均值却跨 25 分（39.85–65.02），用 FVD / aesthetic 类指标论证 world model 质量在这份数据里没有支撑。需要的是带 held-out 指令改写、未见物体与显式判别项的评测设计。其中"指令改写"这一项已被 LIBERO-Para 做出来（4,092 条改写 episode，物理任务与成功判据不变，同一批模型从 72-98% 回落到 4-77%），证明这类协议成本极低且立刻恢复鉴别力；仍缺的是未见物体、新动作、新组合与显式判别项——而 LIBERO-Goal 的 10 个任务共享同一视觉场景这一事实，使它连"语言条件化 vs 任务索引"都还分不开。[[Papers/2608-WorldSimProbe|WorldSimProbe]] 在 world-model 侧给出两条可直接照搬的做法。其一，换评测轨迹分布而非换任务就能恢复鉴别力——同一批 ACWM 生成的数据训 policy，standard 轨迹下成功率挤在 78–86% 分不开，OOD 轨迹下分离成 53 / 34 / 21% 且与 probe 排序一致。其二，judge 的判定规则必须作为实验条件报告：750 个人工标注 rollout 上，基于光流的 RMFA 与人工分级 ρ=0.750，VLM 二元判断只有 0.450（VLM 判 91.7% 的样本"动作被跟随"，人类 42.2%），而 [[Papers/2608-WorldExam|WorldExam]] 那条"无法核实一律记为不满足"的保守规则会把同一批结果推向相反方向。VLA 侧的评测预算问题同样具体：[[Papers/2608-CofactVLA|CofactVLA]] 的 LIBERO 每 suite 10 episodes、LIBERO-Plus 每任务 1 episode、无 seed 与误差棒，这种预算下 98.5 与 98.2 之类的差距不可解释；而它在真机 OOD 上把 π0.5 的逐任务 0/25/29/40 收窄到 67–83，说明被改善的主要是失败方差而不只是均值——把逐任务分布连同均值一起报告，是比再加一个任务更便宜的鉴别力来源。第三层问题落在基准之外的报告约定上：同一基准名下已经流通多套聚合口径——WorldArena 2.0 用 ground truth 给三项分量设上限后，同一模型的两项分量从 88.71 / 100.00 变成 22.90 / 5.81，而两篇论文记录的同名条目 EWMScore 相差 3.5–3.7、Trajectory Accuracy 却完全一致（[[Papers/2608-DreamXPhi|DreamX-Phi]] 与 [[Papers/2607-FlowWAM|FlowWAM]]）；报告方式本身也能制造领先幅度——best-of-10 选择只施于自家行而 baseline 无同等规则（[[Papers/2608-SpatialMemoryAgent|SMA]]）、摘要取有利子集（[[Papers/2608-Zetta|Zetta]] 的 90.8% 对全量 71.13%）、指标偏向条件复制（[[Papers/2608-Hydra0|Hydra-0]] 的 gripper EPE 上零样本模型比微调基线低一个数量级）。最低要求是引用 leaderboard 分数时带版本与快照日期，并把选择规则是否对称写进表注。2026-09 又添了一层——**判定成功这件事本身的误差还没有被量化**：[[Papers/2609-FailBench|FailBench]] 把 14 个来源统一成单一判定任务后，最好的通用模型只有 0.77 macro balanced accuracy，五个专门微调的失败检测器全部低于各自的基座模型（最大差 −0.088），而最高的已发表分数 0.806 与"一律答失败"的 0.797 几乎无差，即公开分数可由类别不平衡解释。runtime monitor、自动课程与 rollout 筛选三类基础设施都建在这个判定之上，其误差因此会沿整条管线传播。判据本身也是可选的实验条件而非基准的固有属性——[[Papers/2609-DroneCATS|DroneCATS]] 的审计显示换一条判据会翻转 182 次成功中的 95 次或 58 次。口径碎片化则在同一时间加速：LIBERO-Plus 的 Overall 为七轴非加权均值且需要 `LIBERO_PLUS_FIX_LANG` 才可比（[[Papers/2609-LatentInterfaceTraining|LIT]]），[[Papers/2609-OpenWAM|OpenWAM]] 同一张表内加权与不加权混用且未声明，[[Papers/2609-PhysBrain15|PhysBrain 1.5]] 用自研 micro-F1 统一重跑 28 个 benchmark 等于另立一套。基线档位同样需要声明：不微调预训练 policy checkpoint 的工作与微调档的绝对值处在不同 regime。动作通道也要和分数一起读。外部视觉加真触屏（[[Papers/2312-RoboTest|RoboTest]]、[[Papers/2512-SeeControl|See-Control]]、[[Papers/2604-RFNIT|RFNIT]]）与软件包裹上 GUI 相对文本 API 至多 4.0 个指标点（[[Papers/2611-CUAEmbodiedGeneralists|CUA Embodied Generalists]]）测量的不是同一种执行。本综述已核笔记里，还没有同任务、同观察、只换注入事件或物理接触的对照。[[Papers/2611-ROSWORLD|ROSWORLD]] 用同一批 40 对目标、同一官方评测器和至多 100 次决策，把完成数从原生 185/200 降到单臂 49/200、双臂 47/200（条件保留 48/185、47/185）。配对同时改了观察和动作，推理时物理仿真暂停，239/304 个失败 episode 耗尽决策预算，因此仍不是只换接触方式的对照。真实键鼠、机器人和连续时延没有硬件测量。

### 安全与部署挑战

8. **VLA Certified Robustness**：Adversarial attack 防护需要理论上可证明的 robustness bound，但 VLA 的 multi-modal input space 和 continuous action space 使 certified defense 困难。BadWAM 新增 WAM 特有攻击面：action 与 imagination 的同步性本身需要防护，"检查生成未来是否合理"不构成安全保障。

9. **不可逆操作的风险控制**：Physical operation 一旦执行难以撤销。如何设计 safety-aware policy、runtime monitor、emergency intervention mechanism？RobustExec 的 {Execute, Retry, Repair, Reset} 调度是一次尝试，但回滚只恢复机器人不恢复世界状态，不可逆失效（液体、易碎物、物体位移）仍无解。2026-09 的三篇把介入点推到 chunk 级之外（路线 6）：[[Papers/2609-CommitFlow|CommitFlow]] 在阶段转换处核验语义承诺，[[Papers/2609-VLAScope|VLAScope]] 在执行中滚动预测失败风险，[[Papers/2609-SelfCompVLA|SelfComp-VLA]] 在动力学层用执行残差自补偿。CommitFlow 给出了这条问题最硬的一个数字——局部重抓恢复率 45.8% 对应的任务成功只有 18.1%（π0）——不可逆性不只来自物体状态，也来自"恢复了局部却回不到任务进度"。[[Papers/2609-LIBERORecover|LIBERO-RECOVER]] 把恢复从在线介入改成失败状态 reset：恢复数据带来的提升并不对应同方向的标准 LIBERO 提升。[[Papers/2607-HarnessVLA|Harness VLA]] 在扰动协议上的调度增益可以与标准套件上的持平或子集下降并存。[[Papers/2611-EmbodiedHarness|Embodied-Harness]] 冻结 Actor 与 Reflector、只更新操作指导，真机三任务各 10 次为 96.7% 对 π0.5 的 40.0%；第 0 至 4 轮的仿真曲线不能用来估计真机持续学习的幅度。

10. **开放场景的 Language Understanding**：用户指令可能模糊、不一致或超出 robot capability。如何 robustly parse and ground natural language in physical context？目前的位置比预想的靠后——连"同义改写"这一最弱的语言变化都尚未解决（主流 VLA 在 LIBERO-Para 上掉 19-68pp），而 [[Papers/2608-GSRParaVLA|GSR]] 的诊断表明瓶颈不在语言理解本身，而在动作策略与 joint V-L 编码之间的信息路由。这意味着"模糊指令""个性化偏好"这类更高阶目标的前置条件，是先把措辞不变性做成架构性质而非数据性质。更靠前的一层缺口由 [[Papers/2608-InstructMove|InstructMove]] 点出：现有基准里语言常常根本不被需要——泛指、空串或完全无关的指令下 any-object Reach 仍为 1.00 / 1.00 / 0.99，因此"语言鲁棒性"的分数在这类基准上先天缺少可解释性。它给出的构造要求（至少两个物理可执行候选、恰有一个与指令匹配，成功判据按指令一致性改写）是目前所见对这条空白最明确的成文解法，但它自己也没有报"目标条件化但不给语言"的对照，因此该性质仍是构造保证而非测量所得。

### 归因与评测基础设施挑战（2026-08 新增）

11. **新增预测通道的增益来自哪一半**：WAM 路线正在往"预测更多东西"的方向扩（[[Papers/2607-STWAM|ST-WAM]] 的 DINO 未来、[[Papers/2607-N0TWAM|N0-TWAM]] 的触觉未来），但两篇的消融同向显示新增的预测通路不是主要收益来源——ST-WAM 的 DINO Future Only 在 LIBERO-Plus 只有 39.7、低于纯 VAE 基线的 51.5；N0-TWAM 去掉反应式 observed 通路的损失大于去掉预测式 predicted 通路。需要的对照是**同 backbone、同算力、逐预测目标移除**，并配以非 appearance 级的扰动集——否则"多预测一种未来 → 动作更好"这条推论无法与"多引入一种表征/多一路条件输入"区分。[[Papers/2608-VLAProprioception|VLAProprioception]] 已给出这类对照的一个现成模板：固定图像、语言、条件槽位数、专家动作与初始噪声，只把有序历史替换成当前帧的重复副本，从而只抽掉时间变化本身（composite 30.8 对 39.0，配对区间排除 0）。同样的 slot-matched 构造可直接搬去审计任何"多喂一路信息所以更好"的 VLA / WAM 消融——把新增信息的**内容**与新增的**条件容量**分开，本就是这类 claim 的最低举证要求。这个问题已从"缺少对照"推进到"部分答案在手"：[[Papers/2608-WorldTokens|World Tokens]]（排他路由 97.0 / 可旁路 94.1 / 不做 world modeling 95.0 / RGB 锚点 91.5）、[[Papers/2608-JEPAWAM|JEPA-WAM]]（joint 79.2 / future-only 77.3 / 仅当前帧表征 77.0 / Lower-16 76.5 / 全隐藏层 73.1）与 [[Papers/2608-MobileWAM|MobileWAM]]（串行 58.2 / 并行 52.3 / MLP 递归 46.3 / 不加 foresight 50.2 / 全 30 层 37.1）都在同 backbone 同数据下只改接口，结果是"预测未来"的净效应可以为负，真正的自变量是排他性、目标是否保留空间对应、取层位置与递归容量。仍缺的是跨这三种接口的统一对照——三篇各在自己的基准上做，没有任何一组把它们放进同一实验。2026-08 的负面样本同样集中：[[Papers/2608-DreamXPhi|DreamX-Phi]] 自陈没有做任何匹配消融（PRoPE、robot-only flow、depth 分支、SAM3 掩码重加权、V-JEPA 关系对齐、DMD 蒸馏一项都未隔离），于是"结构化几何接口优于 tokenized 接口"只有整机 leaderboard 排名作支撑；[[Papers/2608-Zetta|Zetta]] 三条 loop 一条都没单独消融，也没有 budget-matched 对照。正面模板来自 [[Papers/2608-DALeWM|DA-LeWM]]：SIGReg 移除带来的崩塌对照（latent 动态范围 3–30× 压到约 1.005×、在线成功率 49.3→2.0、state probe R² 掉到 −6.14）把"辅助 loss 是不是真的在起作用"变成可证伪的。但它也划出这类纪律的上限——它自己的两个诊断都解释不了主要增益：inverse-only 变体的 Plan-Real Spearman 最高（+0.420，30/30 全正）却只有 64.0% 成功率，而 CEM elite 阶段所有变体的 Spearman 都在 0 附近（+0.036 / −0.089 / −0.011）。

12. **触觉路线的评测基础设施几乎不存在**：现有触觉 VLA 证据的八个基准中只有 UniVTAC 是第三方公开基准，其余数据集、仿真器、真机套件与力觉编码器均出自同一公司的网页报告，一手出处不可独立核查；真机普遍 20 trials/task 量级（binomial SE 可达 ±11%），且缺同 checkpoint 的触觉关断对照。在这套条件下，"触觉带来多少增益"这个问题在库内无法被证伪。

13. **可规划性还没有可部署的诊断**：把 latent world model 当 planner 用时，"latent 是否编码了任务量"与"latent 之间的距离能否把候选按真实进展排序"是两条逻辑独立的性质，而常用的线性 probe 只测前者——[[Papers/2608-DALeWM|DA-LeWM]] 的四个未崩塌变体 probe R² 互差不超过 0.03，在线成功率却铺开 43pp（49.3 到 92.7）。它提出的两个替代诊断都要求对每个候选做 simulator rollout（Plan-Real 相关性是每对 (start, goal) 采 64 个候选 × 30 对，CEM 阶段诊断是 15×300×30），在真机上不可得；评测 goal 又取自 held-out demonstration 的固定偏移，保证了目标在分布内且可达。于是"这个 latent 能不能拿来规划"眼下只能靠把规划跑一遍来回答，没有更便宜的前置判据——而这恰是 planner 与 evaluator 两个角色（Key Takeaway #4）往真机扩时最先缺的工具。

14. **零成本对照的缺席已是系统性问题，而不是个别论文的疏漏（2026-09）**：Open Problem 11 追问的是"新增的那一路信息里哪一半在起作用"，这一条更靠前——很多论文连"这个组件是否必要"都没有测。九处独立读数见 Key Takeaway #13，形状高度一致：把学出来的组件换成零参数的平凡规则、把外部环路整个拿掉只留它带来的额外条件、把适配过的模型换成冻结骨干加一句提示，头条增益就大幅缩水甚至消失。三类缺失对照的代价不同——缺 no-op 基线时结论可能整个反转（[[Papers/2609-SparseResidualWM|SparseResidualWM]] 在被推动物体上与 no-op 持平）；缺表示对照时论证与实验脱节（[[Papers/2608-CodeAsWorld|CodeAsWorld]] 用整节论证代码表示的优越性却零表示实验）；缺消融时核心假设根本未被检验（[[Papers/2609-PhysBrain15|PhysBrain 1.5]] 把统一词表训到 8B 而全文 0 处消融、0 个闭环成功率，[[Papers/2609-ProgrammableWM|ProgrammableWM]] 全文零消融且其条件本身已编码被计分的状态）。这条问题与 #11 的关系是层级上的：#11 要求把新增信息的内容与容量分开，#14 要求先证明这个组件不能被一条平凡规则替代。可操作的最低要求是三行——平凡对照、条件匹配对照、预算匹配对照；[[Papers/2609-LatentInterfaceTraining|LIT]] 的消融表（三种竞争解释各一行，均停在离完整方法 6pp 以外）是目前最接近这个标准的样板。仍开放的是它的反面：这些被追平的方法里，有多少是"组件无效"，有多少是"基准本身没有需要该组件的实例"——区分这两者需要构造性证据，而 [[Papers/2608-InstructMove|InstructMove]] 的 text-indispensability 是目前所见唯一写出判定条件的构造定义。

### 研究方向建议

- **Data-First 原则**：VLM→VLA 迁移的 data alignment 是关键瓶颈（EmbodiedMidtrain），优先解决数据选择和 distribution matching。
- **Safety-First 原则**：Physical deployment 的不可逆后果要求 safety-aware training 和 runtime defense 作为前置设计，而非事后补救。
- **Efficiency-First 原则**：Real-time inference 是 deployment bottleneck，优先考虑 policy architecture 的 inference cost。
- **Cross-Embodiment-First 原则**：Foundation model 的核心价值是 universality，优先设计跨 morphology 的 action representation。

---

## 专题一：Embodied Reasoning

> 并入自原 Embodied-Reasoning-Survey（2026-03-30，18 篇）。Embodied Reasoning 指 agent 基于感知输入进行推理并输出可执行动作的能力，是 foundation model 通用智能与具身控制之间的桥梁。三个 shift 概括 2023-2026 演进：**implicit → explicit reasoning**（端到端黑盒 → 可解释推理链）、**SFT → RL**（2025 是 RL for embodied reasoning 元年，GRPO 成 de facto 标准）、**general → in-domain**（通用 VLM 能力 → embodied-specific 数据与训练）。

### A1. Chain-of-Thought Embodied Reasoning

- **[[Papers/2407-ECoT|ECoT]]**（2024，开创性）：OpenVLA 中插入 6 步 embodied CoT（task plan → subtask → movement → gripper position → target bbox → summary），Gemini+SAM 自动生成训练数据。7B 超 RT-2-X (55B)，空间关系任务 +45%，人工纠正推理链 +48%。
- **[[Papers/2512-Lumo1|Lumo-1]]**（2025）：reasoning trace 结构化为 bbox → keypoint → trajectory + GRPO 精炼，Astribot S1 双臂验证超 π0。
- **[[Papers/2602-DM0|DM0]]**（2026）：Spatial Scaffolding（subtask → bbox → trajectory → action）coarse-to-fine 推理链 + gradient decoupling 保护 VLM reasoning 不被 action training 侵蚀。

- **[[Papers/2608-InContextVLA|In-Context VLA]]**（2026，反向对照）：把"生成推理"换成"注入证据"——空间线索由只读感知工具链产出、以 `<spatial>` 标签注入 prompt，policy 不再自己说出推理链。同 backbone 同证据的三行对照拉开 15.9 分：生成并监督文本 81.5%（延迟 4.6×）、注入但仍对证据计 loss 89.7%、注入且只监督 action token 97.4%。另一条反向读数是把工具链换成模型自猜，84.3% 反低于同表 backbone 的 90.4%——证据不可靠时比不给证据更差。详见路线 1。

优势：可解释、支持人工干预、推理结构可泛化。劣势：固定步骤不灵活、额外延迟、依赖复杂数据生成 pipeline；"让 policy 生成推理链"这一步本身是否贡献增益，在同 backbone 同证据的对照下未得到支持（In-Context VLA），可解释性与成功率增益需要分开论证。该对照的边界是其 Gen-CoT 为自建基线且在每个数据预算上都跑不过纯 BC，最小检验是拿已发表 CoT-VLA 权重在同 backbone 同数据上重训后再比。

### A2. RL-based Embodied Reasoning（GRPO 范式）

- **[[Papers/2506-RobotR1|Robot-R1]]**（NeurIPS 2025）：next-state prediction 重构为 MCQ 降低探索复杂度，7B 超 GPT-4o；SFT 0% vs RL 11.68%。
- **[[Papers/2504-EmbodiedR|Embodied-R]]**（2025）：解耦 perception (72B VLM) 与 reasoning (3B LM)，logical consistency reward；3B 超 OpenAI-o1 / Gemini-2.5-Pro，仅 5,000 样本。
- **[[Papers/2508-EmbodiedR1|Embodied-R1]]**（2025）："pointing"（2D 坐标）作 embodiment-agnostic 中间表示，两阶段 GRPO；3B 超 7B-13B baselines（65.50% vs SFT 41.25%）。
- **[[Papers/2512-ETPR1|ETP-R1]]**（2025）：GRPO 首入 graph-based VLN-CE，R2R-CE 65% SR。
- **[[Papers/2607-BRAID|BRAID]]**（2026）：把 GRPO 范式扩展到交错「文-图-文」推理——两层 MDP 使同一 trajectory advantage 同时驱动文本 token（GRPO）与图像去噪路径（DiffusionNFT），7B UMM 在 7 个 spatial/perception benchmark 平均 +5.73、反超 GPT-4o；无具身执行环节，但为"生成中间图像辅助空间思考"（mental imagery）提供了 RL 可训的首个证据，与本专题 Open Problem 5（reasoning × world model）交汇。注意其收益偏向"找细节/放大 ROI"（CV-Bench 3D 反而 −1.24），且 reward 依赖 GPT-5.2 judge。

- **[[Papers/2606-PanoEnv|PanoEnv]]**（2026）：把 GRPO 搬到全景空间推理——595 张 ERP 全景图上程序化生成 14,827 条空间推理 QA，几何真值既用来出题，也直接充当规则式可验证奖励，无需 judge 模型；训练后在自建评测上 +3.59pp。这条路线的固有风险在此处最清楚：题目与奖励出自同一个生成过程，因此奖励信号与评测目标共享全部先验；全文没有相同数据的 SFT 对照，+3.59pp 与"在域内数据上训练过"不可分离，GRPO 相对更廉价的监督微调的净贡献未被测量。可带走的是构造——当几何真值可程序化导出时，规则式奖励的成本接近于零，这对 A2 一格普遍依赖模型 judge 的做法是一个便宜的替代方案（对照 BRAID 的 reward 依赖 GPT-5.2 judge）。

- **[[Papers/2608-SpatialMemoryAgent|SMA]]**（2026，范式外对照）：不更新任何参数——在带 ground-truth verifier 的 environment split 上把每次 rollout 反思成一条 transferable lesson 写入外部 memory bank，每条 lesson 带一个由后续检索结果校准的 Transfer Reliability Score (TRS)，deployment 时按 semantic filter + (相似度, TRS) 排序取 top-3 注入 prompt。5 benchmark × 4 冻结 VLM 的主表上每个 base-model block 的 macro average 最高，较最强非 SMA baseline +1.7~+2.9。

SMA 把这一格的问题换了个提法。它的 environment split 就是目标 benchmark 的另一半（per-category 50/50，带 verified answer 与 verifier reward），所以它省掉的是梯度更新而非同分布标注，真正的对比轴是"同样的标注数据，写进权重还是写进外部文本"。最有信息量的一处不在主表：相对纯相似度检索的 MemP，SMA 把检索卡片的平均相似度从 0.792 **降到** 0.698，macro accuracy 却从 66.8% 升到 69.8%，且每个 benchmark 方向一致——最近邻不等于最有用。但主表不能按 selection-matched 读：每个 SMA 数字取自 10 次 pass 的 best checkpoint（Appendix C.6 的 Pass 值在 2–10 间无规律跳动），全文没有任何一处说明 baseline 享有同等选择规则；deployment split 最大的两个 benchmark（SITE-image 2224、ViewSpatial 2856）被放进附录，MemRL-GT 在 ViewSpatial 上两次反超。与 training-based 方法的 63.5 vs SpatialEvo-7B 47.1 跨了 backbone 世代——同一 Qwen3.5-9B 在 no-memory 下已经是 60.6。消融把 semantic filter 排在最大贡献项（RoboSpatial −5.8、Omni3D −7.2），而 TRS 权重只有 sensitivity sweep、没有 η=0 的对照行，因此 TRS 相对纯相似度检索的净贡献在表里是缺失的；token / latency 开销全文未核算。

**核心发现：RL 系统性优于 SFT**（三篇独立一致）；小模型 + targeted training > 大模型 + 弱训练。劣势：绝对成功率仍低（Robot-R1 11.68%）、多在仿真验证、MCQ 离散化丢失精细空间信息。这条结论的对照面是 SFT 而不是"不训练"：SMA 在冻结权重上只靠外部 memory 拿到同量级的 macro 增益，说明"提升必须写进参数"这个前提从未被单独检验过，缺的是同标注预算下 RL、SFT 与外部记忆的三方对照。

### A3. Data-Centric Embodied Reasoning

- **[[Papers/2401-SpatialVLM|SpatialVLM]]**（CVPR 2024）：10M 真实图像自动生成 20 亿 metric-space 空间 VQA。
- **[[Papers/2601-Thinker|Thinker]]**（IROS 2025）：4.8M robotics-specific 数据集，10B 超 32B baselines。
- **[[Papers/2510-VLASER|VLASER]]**（2025）：**OOD reasoning data 几乎无法迁移到 VLA performance，in-domain reasoning data 才是关键驱动力**——embodied reasoning 的 domain gap 远大于 NLP。

### A4. Explicit Spatial Representation for Reasoning

- **[[Papers/2602-GTA|GTA]]**（2026）：TSDF + topological graph 的 interactive metric world representation + counterfactual reasoning/ray-casting，SPL +16.4。
- **[[Papers/2601-SpatialNav|SpatialNav]]**（2026）：层级 Spatial Scene Graph（floor→room→object），zero-shot VLN 64.0% SR ≈ supervised SOTA。
- **[[Papers/2603-PROSPECT|PROSPECT]]**（2026）：CUT3R (3D) + SigLIP (2D) cross-attention 融合，长程任务 (100+ steps) SR +4.14%。
- **[[Papers/2507-MTU3D|MTU3D]]**（2025）：统一 3D visual grounding 与 active exploration，4 个导航 benchmark SOTA。

- **[[Papers/2608-GroundingIsntKnowing|Grounding Isn't Knowing]]**（2026，机制侧反问）：这条路线隐含"先定位、再推关系"是必经的计算链条，该文用 token ablation 直接检验它——把 target 物体内部的 visual token 换成常量 embedding，target localization accuracy 掉 5.37 / 27.90 / 64.93 点（LLaVA-1.5-7B / 13B / Qwen2.5-VL-7B），relation accuracy 最多只掉 1.32；把 mask 向外扩一格、吃进周边 context 时 relation 才开始塌（13B 掉 12.38）。侵蚀与膨胀的响应不对称，把关系推理所依赖的证据从"物体内部"推到了"物体周边的粗布局"，限定结论是 VLM 需要 object grounding 但不需要 precise localization。全层 attention 阻断把定位打到接近零、关系打到接近 chance，这个 positive control 排除了"关系判断根本不用 object token"这个更廉价的解释。

这个反问的证据强度受限于真正在做这个任务的只有一个模型：LLaVA-1.5-7B 的 relation baseline 24.82% 正压在 four-way 的 25% chance 上，所有 ΔRel. ≤0.40 是地板效应的产物，13B 的 40.23% 也只略高于 chance，承重的是 Qwen2.5-VL-7B 的 96.11%——而这个数贴着天花板，−1.32 难与噪声分开，全文未报任何显著性。更要紧的是 ablation 保留了物体的轮廓与位置：常量 embedding 覆盖的是按 segmentation mask 选出的连通区域，抹掉的是外观身份，"此处有一块统计异常区域"及其精确位置仍在，而这恰是它想否定的那个粗粒度 anchor；等量随机 token 对照散布全图，形状与位置都不匹配，缺的是一个形状匹配、位置平移的对照。position probe 解码的是每个 image token 的网格位置、训练在 ImageNet 上，与 [[Papers/2606-DecodableNotGrounded|Decodable ≠ Grounded]] 指出的是同一个陷阱。

- **[[Papers/2610-SSpace|SSpace]]**（2026，机制侧第二处读数）：在 MLLM 中间层找到一个 3 维线性子空间，三个方向分别编码水平、垂直与距离。直接从该子空间读出的空间判断略低于模型直接作答（Molmo2-ER 第 22 层，CV-Bench / EmbSpatial / SpatialTunnel 上 91.92 / 86.92 / 96.50 对 94.40 / 90.42 / 97.83），说明所需信息在中层已基本具备。因果干预只在 Molmo2-ER 上做：沿子空间以 β=±30 推动后，绝对位置保留率 41.05%，对照的颜色属性为 78.13%。承重的是 SpinBench（146 题、无前提）：三个模型直接作答都是 60.96，在子空间上施加 oracle 旋转后到 94.52 / 91.10 / 95.21，CoT 只有 62.33（Qwen3.5-4B）/ 83.56（Qwen3.6-27B）。它把瓶颈定位在空间变换而非感知；但旋转由 oracle 给出，这组数字是上界而不是方法。

一致结论：**给 MLLM 显式结构化空间信息远优于让它从像素"猜"空间关系**——这条在任务成功率口径上不受挑战，上述四项工作分属导航与长程操作，增益都是端到端的。但"显式"要精确到什么粒度是另一个问题：在两物体关系判断上，物体级精确定位可以大幅退化而不伤关系准确率，承重的是周边布局。两条读数不冲突——前者说的是给不给结构化信息，后者说的是结构化到哪一层为止；后者只测过 What's Up 这一个单帧、两物体、无遮挡的 benchmark，能否外推到需要 metric 距离与 3D 关系的导航/操作场景未知。SSpace 从另一侧补上同一判断：空间量在中层可线性读出，失败落在对它做视角旋转一类变换的环节，因此"显式"也可以指把变换本身外置，而不只是外置空间结构。

[[Papers/2612-NativeRUA]] 将几何定位与代码子目标放进同一 post-trained VLM 的运行环。标定 RGB 多视角用于三维锚，运动异常/关键事件触发观测刷新。RoboDojo 51.3% 五维汇总（6300 episodes），RoboTwin clean/rand 70.8/55.6%，LIBERO/PRO/Plus 95.8/74.2/83.3%；后者标准 LIBERO 包含训练与验证初始状态，严格未见 inits 的 400 次是 95.3%。Long 去 context projection 93→70%，去 sandbox variables 为 32%；前一消融未隔离长度与内容。模型经 CPT/SFT/online RL 更新参数，不能据此证明冻结模型跨 episode 技能演化；真机为定性展示。

[[Papers/2611-JustRUA]] 固定模型、逐步改变历史、动作长度、几何感知与经验，试图区分 RUA 的组件收益；[[Papers/2611-RUIBench]] 将动作抽象与交互形式交叉测试，为相同模型下接口比较提供基准。[[Papers/2611-PEAR]] 则使用仿真 RL 训练模型直接发机器人动作，涉及权重更新，不宜与冻结模型脚手架净收益混为一谈。

[[Papers/2612-WorldRUA]] 先同步显式几何模型并预演同一 Python 程序，只执行判定可行的前缀；模型不确定时主动采集缺失视角。RoboTwin 相同 Opus 5.5 为 425/500→453/500、平均任务时钟 12.7→8.0 min（Table 2 / C1–C3）。预演判不可行并非独立证实碰撞被避免；同工作台几何资产摊销也不是跨场景技能保持。

### A5. 主动感知与长时程探索（2026-09 新增）

A1–A4 的评测几乎都建在静态观测上——图像或场景图给定，推理是一次性的。2026-08/09 的三篇把观测的获取过程本身放回环里，共同的读数是**局部感知能力不随探索长度复合**。

[[Papers/2608-UrbanGround|UrbanGround]] 在香港城市沙盒上建了 810 个实例的分级任务，短程子任务上十个模型并不失败，长时程导航一档却全部落在 0.0–3.8%。地板效应使模型之间失去区分度，因此这份数据当前的用途是证伪而非排名——它排除的是"把 MLLM 直接接成城市级导航体"这条路径，而不是给出谁更强的排序。

失败发生在哪一步由 [[Papers/2608-MNISTPro|MNIST-PRO]] 在最小设定下定位。它把识别任务改写成 glimpse 式 POMDP：模型只能通过一系列有限视野的注视来积累证据。承重的是那个离线画布反事实——把同一批已获取的 glimpse 重放到一张离线画布上再做判断，性能并不恢复，因此瓶颈不在"看哪里"这个选择上，而在获取之后的整合环节。这条定位对上面的长程失败是直接相关的：若整合本身就不成立，延长探索只会累积更多无法被使用的观测。

第三处缺口是终止判定。[[Papers/2609-DroneCATS|DroneCATS]] 在 AirSim 上把"宣布任务完成"当成一项独立测量的能力，得到的分布是双向失效：小模型能飞到目标却不宣布，前沿模型在 0.20–0.39 的距离比上过早宣布。该文的审计同时暴露了这类基准的脆弱处——换一条成功判据会翻转 182 次成功中的 95 次或 58 次，因此其绝对数字依赖判据选择；它也完全没有非 MLLM 基线（经典规划器、随机策略、直飞策略一个都没有），所以"MLLM 能否做无人机导航"这个问题在该文的数据里还没有下界可比。

三篇合起来给专题一补了一条此前缺席的轴：**推理质量的评测需要覆盖观测获取、整合与终止三个环节，而现有 embodied reasoning benchmark 基本只测中间那一环**。

[[Papers/2609-ReactHuman|ReactHuman]]（2026）把这条轴延伸到有反应时限的决策：MLLM 作 G1 人形机器人的决策层，面对 17 类家居危险在接住、躲开、不动三者中选一（Genesis 仿真，306 个场景，7 个模型，单次运行）。七个模型的平均情境适宜动作率（SAA）为 54.0，只比"一律躲开"的 51.0 高 3 点，三个模型低于这条基线；多数投票 62.1 低于最好的单模型（GPT-5.5 63.7）；Dodge 场景中 35.9% 的决策违反安全。推理与动作之间的断层不止在选择上：对抗设定下 280 次决策无一质疑场景材料；动作选对时手部到撞击点的中位距离仍有 0.48 m（89% 够不到），这是几何测量而非执行结果；速度只按快慢二值处理，最慢一档有 42% 的决策是原地不动。Safety 一项可由一律躲开打满，因此该分数反映的是模型倾向而非能力。

[[Papers/2612-WorldWalker]] 将导航纳入通用 coding agent 的观察/移动接口并训练策略，四项导航成功率等权均值 83.4%（Astra 79.2%），但各基准 SPL 均低于 Astra。到达和高效到达需要分开；不是操作技能的跨任务迁移。

### 专题一 Benchmarks

| Benchmark | 来源 | 规模 | SOTA | 特点 |
|:--|:--|:--|:--|:--|
| **ERQA** (Gemini Robotics) | Real | 400 questions / 7 categories | —（闭源） | 首个 embodied reasoning 专用 benchmark |
| **EmbodiedBench** | Sim | 1,128 tasks / 4 environments | 28.9% (GPT-4o) | 最全面的 MLLM embodied agent 评测 |
| **FoMER** | Real+Sim | 1,112 samples / 8 embodiments | 76.3% (o4-mini)；人类 84.5% | 首次分离 perceptual grounding 与 action reasoning |
| **Robot-R1 Bench** | Sim | MCQ (RLBench 基础) | 7B > GPT-4o | 为 RL-based reasoning 设计 |
| **SIMPLEREnv** | Sim | WidowX/Google Robot | 56.2% (Embodied-R1) | 标准评测平台 |
| **What's Up** | Real（单帧图像） | 614 images / 两物体 / four-way 空间关系 | Qwen2.5-VL-7B 96.11%；LLaVA-1.5-13B 40.23%；LLaVA-1.5-7B 24.82% | 用于机制分析而非排名（[[Papers/2608-GroundingIsntKnowing\|Grounding Isn't Knowing]] 的 token ablation 载体）。作诊断基底时须注意两端都不可用：7B 压在 25% chance 的地板上、Qwen 贴在天花板上，中间没有第三个模型。无遮挡、无 3D、无时序 |
| **空间 VQA 组合（RoboSpatial / ERQA / SAT / EmbSpatial / Omni3D，+附录 SITE-image / ViewSpatial）** | Sim+Real | 主表五项中有三项只有 175 / 200 / 250 题；附录两项 deployment split 为 2224 / 2856 | [[Papers/2608-SpatialMemoryAgent\|SMA]] 每个 base-model block macro 第一（122B 68.8 / 35B-A3B 66.7 / 27B 69.8 / 9B 63.5） | 读数须带两条限定：SMA 每个数字取 10 次 pass 的 best checkpoint 而 baseline 无同等规则；deployment split 最大的两个 benchmark 被放进附录，MemRL-GT 在 ViewSpatial 上两次反超 |
| **[[Papers/2609-ReactHuman\|ReactHuman]]** | Sim（Genesis，G1 人形） | 306 个场景 / 17 类家居危险 / 7 个 MLLM，单次运行 | SAA：GPT-5.5 63.7、Gemma-3-27B 62.4；七模型均值 54.0 | 动作三选一（Catch / Dodge / No_Action）。"一律 Dodge"基线 SAA 51.0，三个模型低于它；Safety 可由一律 Dodge 打满，只反映倾向。多数投票 62.1 低于最好单模型；可达性（中位 0.48 m、89% 够不到）为几何测量而非执行结果 |

### 专题一 Open Problems

1. **Real-world transfer gap**：18 篇中仅 3 篇有 real robot 实验，RL-based reasoning 的仿真优势能否迁移真实世界未知。
2. **Reasoning 延迟 vs 实时控制**：fast/slow thinking trade-off 无系统性解法（DM0 Spatial Scaffolding、Embodied-R key-frame extraction 仅是缓解）。
3. **Long-horizon multi-step reasoning**：EmbodiedBench 最佳仅 28.9%，跨数十步的 error-robust 推理链远未达到。2026-09 的三处读数把这条空白说得更具体：城市级长程导航上十个模型全部落在 0.0–3.8%（[[Papers/2608-UrbanGround|UrbanGround]]），而失败点被 [[Papers/2608-MNISTPro|MNIST-PRO]] 的离线画布反事实定位在观测整合而非注视点选择——延长探索只会累积无法被使用的观测；第三个环节"何时宣布完成"则在 [[Papers/2609-DroneCATS|DroneCATS]] 上呈现双向失效（小模型到了不宣布，前沿模型过早宣布）。需要的是把获取、整合、终止三个环节分开计分的评测，而现有 embodied reasoning benchmark 基本只测中间一环。
4. **Reasoning 过程质量评估**：FoMER 揭示"猜对答案但推理错误"，仅看 final accuracy 不够，safety-critical 场景尤其危险。机制侧的工具已经出现——token ablation、attention knockout 与因果中介分析可以直接问"这一步中间量是不是必需的"，[[Papers/2608-GroundingIsntKnowing|Grounding Isn't Knowing]] 用它测出精确定位对关系判断并非必需。但这类方法的门槛在对照设计而非工具本身：等量随机 token 对照不匹配形状与位置，probe 又只证明"可解码"而非"被使用"（同 [[Papers/2606-DecodableNotGrounded|Decodable ≠ Grounded]]），而当前证据大多只在 2-3 个模型、单个 benchmark 上取得。[[Papers/2610-SSpace|SSpace]] 提供了第二种工具——找出编码空间量的线性子空间并沿其干预——但干预只在一个模型上做过，最强的读数又依赖 oracle 旋转，"子空间被使用"与"子空间可被利用"仍需分开举证。
5. **Reasoning × world model**：从 reactive perception 走向 mental simulation（预测行动后果再推理）是关键方向——与总览路线 3 交汇。

---

## 专题二：Language-Conditioned Mobile Manipulation

> 并入自原 LanguageConditioned-MobileManipulation-Survey（2026-04-02，24 篇）。LCMM = 理解自然语言指令 + 大规模环境导航 + 精细操作，是 VLN 与 VLA 的交叉地带。范式主线：**模块化 pipeline → 端到端 VLA → 统一 navigation-manipulation 架构**。核心难点：action space mismatch（底盘 ~5Hz 2-3D vs 末端 30-50Hz 6-7 DoF）、building-scale 与 object-level 空间表示割裂、10+ 步长程误差累积、数据稀缺。

### B1. 模块化 Pipeline（LLM/VLM Planning + Skill Library）

- **[[Papers/2204-SayCan|SayCan]]**（2022，开创）：LLM 候选技能 × learned affordance 打分，84% planning SR，受限 551 个预定义技能。
- **[[Papers/2305-TidyBot|TidyBot]]**（2023）：LLM 从少量示例归纳个性化偏好规则 + CLIP 泛化，真实世界 85% SR。
- **[[Papers/2401-OKRobot|OK-Robot]]**（2024）：zero-shot 组合 OWL-ViT + VoxelMap + AnyGrasp，无训练 58.5% SR。
- **[[Papers/2410-BUMBLE|BUMBLE]]**（2024）：building-scale，SoM prompting + 双层记忆；**73.7% 失败来自 VLM 推理错误**——spatial reasoning 是系统瓶颈。
- **[[Papers/2602-UniPlan|UniPlan]]**（2026）：VLM grounding → PDDL + Fast Downward 符号规划，~84% SR、仅 2 次 LLM 调用、规划 <0.7s。
- **[[Papers/2607-REAL|REAL]]**（ECCV 2026）：去 oracle 感知（仅 receptacle 先验 + RGB/SoM 多级探索 toolchain）+ simulated user 主动澄清意图，Qwen3-VL-8B 经 SFT+GSPO 训练；MCP 统一工具接口使 sim 策略零改动换 backend 迁移 Ark LIFT2 真机（60 episodes 78.3%、零崩溃）。把"特权感知不可部署"与"完整指令假设"两个被主流 benchmark 系统性回避的 deployment gap 作为一等公民；但泛化证据薄（单 held-out 场景），真机任务分布比仿真 benchmark 简单。

- **通用 agent 的控制接口**：[[Papers/2209-CodeAsPolicies|Code as Policies]] 把自然语言操作要求编译为调用感知、动作函数的程序；[[Papers/2610-OpenRUA|OpenRUA]] 将 ROS 2 风格的机器人接口带进仿真，让 coding agent 自行组织观察和动作。[[Papers/2611-UniRobotAgent|uni-robot-agent]] 用统一适配器对比通用模型接入不同机器人运行时的表现。三者分别回答程序表示、工具接口和跨环境适配，不能合并看作同一个实机闭环实验。
- **观察与任务间反馈**：[[Papers/2609-RoboHarnessK1|K1]] 把目标区域、几何、跨帧跟踪和抓取建议作为可请求的观测；[[Papers/2611-EmbodiedHarness|Embodied-Harness]] 让 reflector 从执行历史写回指导而不修改 actor 权重。前者改善当轮可获得的信息，后者将证据传到下一轮；两者不能替代对未见实例上的保持检验。

### B2. 端到端 VLA 适配 Mobile Manipulation

- **[[Papers/2503-MoManipVLA|MoManipVLA]]**（CVPR 2025）：fixed-base VLA 的 EEF waypoints 经双层轨迹优化转 mobile；**GT segmentation 49.4% → Detic 11.3%**，感知而非规划是瓶颈。
- **[[Papers/2603-SGVLA|SG-VLA]]**（2026）：5 个 auxiliary spatial grounding decoder + 渐进式 3 阶段训练，ManiSkill-HAB 0.60→0.73；naive co-training 崩溃（→0.51）、temporal history 反而降性能（→0.49）。
- **[[Papers/2511-EchoVLA|EchoVLA]]**（2025）：scene memory（3D voxel + discrepancy-driven 更新）+ episodic memory，per-part diffusion policy，SR 0.31（+55% over π0.5）。
- **[[Papers/2509-AnywhereVLA|AnywhereVLA]]**（2025）：SLAM + frontier exploration + SmolVLA (450M)，Jetson Orin NX >10Hz；但实验规模极小、无 baseline。

### B3. 统一 Navigation-Manipulation 架构

- **[[Papers/2602-DM0|DM0]]**（2026）：Embodied-Native 预训练 + Spatial Scaffolding，2B 在 RoboChallenge Table30 62% SR 超 π0.5 (3B, 42.67%)；**首次同框架训练 navigation + manipulation**（导航仅 sim 验证）。
- **[[Papers/2504-Pi05|π0.5]]**（2025）：hierarchical inference（VLM 规划 → VLA 执行）+ 5 类异构数据 co-training，真实家庭 15 分钟级家务；navigation 限 room-scale。
- **[[Papers/2502-HiRobot|Hi Robot]]**（2025）：独立 VLM 指令理解 + π₀ 执行 + synthetic multi-turn 数据，超 GPT-4o baseline 40%+。
- **[[Papers/2512-WholeBodyVLA|WholeBodyVLA]]**（ICLR 2026）：无 action 标注 egocentric 视频训 Latent Action Model，dual latent codes（locomotion + manipulation），AgiBot X2 78.0% SR、8× 数据效率。
- **[[Papers/2401-MobileALOHA|Mobile ALOHA]]**（2024）：ACT 直接预测 16D 全身 action chunk，co-training +90% SR——端到端 whole-body 可行性先驱（无 language conditioning）。
- **[[Papers/2607-ABotM05|ABot-M0.5]]**（2026）：统一 mobility-manipulation 的 World Action Model（详见总览路线 3）——frame-level latent action + Dual-level MoT 分支处理底盘与机械臂的频率/动力学差异，对本专题"action space mismatch"核心难点给出 WAM 侧答案；RoboCasa365 46.6%，但 Composite-Unseen 仅 7.9%。
- **[[Papers/2608-MobileWAM|MobileWAM]]**（2026）：同一条 WAM 路线对 action space mismatch 的另一种接法——不按分支硬拆，而是把 action expert 的每个 FFN 换成 shared / locomotion / manipulation 三专家**软路由**（Mobile MoE），并用一条只在训练期存在的 Chain-of-Foresight 把多步未来压进当前观测表示（推理时删除，详见路线 3）。ManiSkill-HAB SetTable 七子任务平均 73.0%（对照 AnchorVLA 64.0 只覆盖其中 6 项），真机 ARX Lift2 五任务 55/35/25/20/15% 对同数据微调 π0.5 的 35/25/10/10/0%；组件消融里 Mobile MoE 的最大跳变落在 Place Apple（+11.4），正是底盘重定位与精确释放交织的那一项。它与 ABot-M0.5 的 Dual-level MoT 之间有一处未解分歧：MobileWAM 的消融显示按动作维度硬拆专家只有 44.6–48.8 而软路由 58.2，但那是在缩减训练预算下对自己实现的硬拆变体所测，并非与 ABot-M0.5 的直接对照（后者的结果在 RoboTwin 2.0 与 RoboCasa365 上）。两种解耦方式孰优，库内证据不足以判定。
- 相邻进展：[[Papers/2509-NavFoM|NavFoM]]（12.7M 样本 navigation foundation model，zero-shot 覆盖 VLN/ObjectNav/tracking/driving，multi-task 协同 tracking +49.4%）与 table-top VLA 的融合是统一系统的自然方向；[[Papers/2607-ABotN1|ABot-N1]]（2026）在导航侧给出统一接口的最新实例——slow-fast 双系统以 affordance/target 双 pixel goal 为通用接口，把 point-goal / instruction-following / object-goal / POI / person-following 五任务收进单一 checkpoint（R2R-CE SR 70.9 SOTA，multi-task ≥ specialist 证明 pixel-goal 接口下正向迁移），但全文无组件 ablation、自建 benchmark 未声明 train/test 隔离。同一条接口思路在 [[Papers/2608-LightNav0|LightNav-0]]（2026）上被推到动作词表这一层：一个 4B 通才导航模型不挂任何任务专用头，而是把动作经残差 VQ 离散成若干 token 直接扩进 VLM 的原生词表，于是 R2R、RxR、HM3D-OVON 与其自建基准共用同一套解码路径。这与总览路线 1 记录的动作词表分歧（G0.5 的跨本体 RVQ、VQ-VLA 的残差 VQ-VAE、PhysBrain 1.5 的 ActionPiece）落在同一条轴上，且导航侧的动作空间维度低、离散化损失小，是这类接口最有利的验证场——它在此成立不足以外推到高维连续操作。

### B4. Spatial Representation 增强

- **[[Papers/2210-VLMaps|VLMaps]]**（2022）：CLIP/LSeg dense features 融合进 3D grid map，language-queryable。
- **[[Papers/2309-ConceptGraphs|ConceptGraphs]]**（2023）：2D foundation models 构建 open-vocabulary 3D scene graph，无需 3D 训练数据。
- **[[Papers/2410-DovSG|DovSG]]**（RA-L 2025）：动态可更新 scene graph（增量局部更新 13× 内存 / 20× 速度），长期任务 33.3% vs 静态 OK-Robot 5.0%——**动态更新是长期部署必要条件**。
- **[[Papers/2306-HomeRobot|HomeRobot/OVMM]]**（NeurIPS 2023）：定义 OVMM benchmark；**GT segmentation → Detic 性能断崖**。

### 专题二 Benchmarks

| Benchmark | 类型 | SOTA | 特点 |
|:--|:--|:--|:--|
| **HomeRobot OVMM** | Sim+Real | ~49.4% (MoManipVLA, GT seg) | open-vocabulary pick-and-place, unseen homes |
| **ManiSkill-HAB** | Sim | 0.73（SG-VLA，4 类任务口径）；[[Papers/2608-MobileWAM\|MobileWAM]] SetTable 七子任务均值 73.0 | mobile manipulation；两个口径的任务集不同不可直接比，MobileWAM 表内对照的 AnchorVLA 64.0 也只覆盖七项中的六项 |
| **ALFRED** | Sim | ~70%+ | language-guided household |
| **BEHAVIOR-1K** | Sim | 较低 | 1000 活动，难度极高 |
| **RoboChallenge Table30** | Real | 62% (DM0) | navigation + manipulation 真机 |

没有 benchmark 完整覆盖 "open-vocabulary + building-scale navigation + dexterous manipulation + language" 全链路；**perception 是跨 benchmark 一致瓶颈**（HomeRobot / MoManipVLA / BUMBLE 三方独立证据）。

### 专题二 Key Takeaways 与 Open Problems

1. **Perception 是 LCMM 绝对瓶颈**（非 planning 非 control）：GT→learned 感知的跌落远大于任何架构改进——短期投入 open-vocabulary detection/segmentation 比改 VLA 架构更有效。
2. **Hierarchical（VLM reasoning + VLA execution）成主流**：π0.5 / Hi Robot / DM0 / UniPlan 殊途同归——高层语义推理与底层精细控制需要不同计算范式。
3. **Fixed-base → mobile 不是简单 action space 扩展**：需要 building-scale spatial understanding，table-top 预训练不能自然获得。
4. **显式空间表示是统一 nav+manip 的基础设施**，动态更新必要（DovSG 6.6×）；与端到端 VLA 的集成方式仍是 open question。
5. 未解：统一 spatial representation（topological map + 6-DoF affordance 双服务）；perception-action 闭环（边操作边主动感知）；真 open-vocabulary（复杂空间关系/模糊指令/个性化）；数据获取（heterogeneous co-training 目前最有效）；长期部署鲁棒性（continual learning / failure recovery 几乎空白）；统一 action space 设计（per-part diffusion / dual latent / shared backbone 三思路无定论）。

---

## 专题三：机械臂闭环与数字—物理交互

屏幕可以提供机器人控制接口，也可以成为机械臂实际触碰的目标。以下按控制层次和 GUI 的角色比较，区分软件执行、物理仿真和真机。

### 机械臂 · 证据范围

Agentic 机械臂的核心问题是如何用动作后的观测维持任务进度。

机械臂系统里的「闭环」至少发生在三个时间尺度。控制器用位置、速度或接触反馈维持轨迹和约束。VLA 可以滚动生成短动作序列，根据新观测修正执行。任务级 Agent 则判断当前目标是否已经实现、出现了什么偏差，以及应该重试、改变策略还是停止。执行同一个任务可能需要三层，单层实验只能支持相应尺度的结论。[[Papers/2303-DiffusionPolicy]] · [[Papers/2603-RoboClaw]] · [[Papers/2609-LIBERORecover]]

GUI 在这一系统里有四种可观察的角色。

| GUI 的角色 | 输入与输出 | 直接代表 | 证据回答的问题 |
|:--|:--|:--|:--|
| **控制界面** | 人或 CUA 看浏览器界面，键鼠动作映射成机械臂语义命令 | [[Papers/2609-ShowHarness\|Show-Harness / GUMI]] | GUI 能否提供操作或采集接口 |
| **物理操作对象** | 辨认手机界面，机械臂用笔尖实际触碰屏幕 | [[Papers/2312-RoboTest\|RoboTest]]、[[Papers/2512-SeeControl\|See-Control]]、[[Papers/2604-RFNIT\|RFNIT]] | 屏幕目标如何转为接触，以及接触后 App 是否更新 |
| **数字任务的物理入口** | 从工作站相机观测，经机械臂驱动鼠标或键盘，最终检查软件状态 | [[Papers/2611-ROSWORLD\|ROSWORLD]] | 同一个软件目标改走物理执行时，原有能力保留多少 |
| **跨域模型和接口** | 在两域共享预训练或动作表示，或把具身任务包成 CUA 可操作的软件 | [[Papers/2502-Magma\|Magma]]、[[Papers/2606-ShowUIp\|ShowUI-π]]、[[Papers/2611-CUAEmbodiedGeneralists\|Computer-Use Agents Are Embodied Generalists]] | 数据、表示或接口能否在不同执行域复用 |

对这 20 篇核心论文，实证最清楚的是两个方向。受控真机可以通过触屏执行部分手机任务，具身 Agent 也可以通过语义动作接口调度机械臂。对同一批桌面目标，ROSWORLD 显示，在机械臂和外设物理仿真中执行时，完成率远低于软件端直控。把物理和数字动作编排在同一个真机任务里，并在等预算下测出二者的边际贡献，仍是这批文献留下的证据缺口。[[Papers/2512-SeeControl#Evidence Ledger|C1–C3]] · [[Papers/2609-ShowHarness]] · [[Papers/2611-ROSWORLD#Evidence Ledger|C1–C4]]

```mermaid
flowchart LR
    Goal["语言目标"] --> Agent["任务级 Agent"]
    Agent --> Dispatcher["调度与状态核验"]
    Dispatcher -->|软件动作| GUI["数字 GUI"]
    Dispatcher -->|子目标或语义原语| Policy["VLA / 几何规划"]
    Policy --> Controller["控制器、限位与停止"]
    Controller --> Arm["机械臂与夹爪"]
    Arm -->|物理接触| GUI
    Arm -->|运动与接触反馈| Obs["相机 / 本体状态 / 力觉"]
    GUI -->|后置状态| Obs
    Obs --> Dispatcher
    Obs --> Policy
```

图中两条执行路径可以完成同一数字目标，也可以在一次任务中交替。关键接口是每次动作之后能读出哪些状态，以及哪个模块有权判断成功、重试或停止。

### 机械臂 · 1. 范围与检索

主体覆盖 2023 年至 2026 年 11 月 25 日，向前纳入 2022 年的 SayCan 作为技能编排锚点。近年的核心语料优先覆盖机械臂或夹爪动作、可归因的系统设计，以及可在原文定位的评测。工业示教界面、视觉伺服、软件测试和纯数字 GUI 在直接解释接口或评测边界时作为背景。移动底座只在与操控有关时讨论。

检索结合 OpenAlex 与公开网络。检索词覆盖 robot manipulation、VLA、agentic manipulation、robotic GUI exploration、non-intrusive touch testing、GUI teleoperation、failure recovery 与 shortcut solvability。关键对照使用论文全文、图表与版本链接。本文属于叙述性研究综述，语料按问题选取，结论的外推范围以实验设置为准。相邻综述分别按 VLA 的生命周期、具身系统组成与跨域能力组织文献。 [VLA 生命周期](https://arxiv.org/html/2611.18372) · [数据与评测](https://arxiv.org/abs/2604.23001) · [Towards Agentic Robots](https://arxiv.org/abs/2610.20442) · [From Computer-Use to Robot-Use](https://arxiv.org/abs/2610.30108)

### 机械臂 · 2. 机械臂控制与 VLA

早期视觉—运动策略解决的是怎样从相机观测生成可执行轨迹。ACT 将若干时刻的动作一起预测，Diffusion Policy 通过条件去噪生成动作序列，再用 receding horizon 根据新观测重算。RT-2 将 VLM 扩展到机器人动作 token，使图像、语言和动作进入同一训练配方。OpenVLA 延续离散方案，π0 用连续 flow matching 输出 action chunk。OpenVLA-OFT 则表明，连续动作和并行解码也可以用于对已有 VLA 做下游微调。[[Papers/2303-DiffusionPolicy]] · [[Papers/2307-RT2]] · [[Papers/2406-OpenVLA]] · [[Papers/2410-Pi0]] · [[Papers/2502-OpenVLA-OFT]] · [ACT / ALOHA](https://arxiv.org/abs/2304.13705)

对部署而言，动作表示的选择决定了模型输出由谁解释、能否频繁更新，以及何时需要更强的局部反馈。下表按动作接口组织代表方法。

| 控制接口 | 模型输出 | 代表 | 使用条件与主要边界 |
|:--|:--|:--|:--|
| 几何规划 / 视觉伺服 | 末端位姿、轨迹或基于误差的增量 | [[Papers/2307-VoxPoser\|VoxPoser]] 的规划执行、RoboTest 的坐标映射 | 依赖可用的坐标系、可达性和观测。接触敏感时需单独处理力或顺应性 |
| 离散动作 token | 量化后的末端动作与夹爪指令 | [[Papers/2307-RT2\|RT-2]]、[[Papers/2406-OpenVLA\|OpenVLA]] | 与语言模型共享序列接口，量化、逐 token 解码和动作频率会影响部署 |
| 连续动作块 | 未来若干采样时刻的关节或末端动作 | [[Papers/2303-DiffusionPolicy\|Diffusion Policy]]、[[Papers/2410-Pi0\|π0]]、[[Papers/2502-OpenVLA-OFT\|OpenVLA-OFT]] | 能表达不同可行轨迹。重规划间隔、推理延迟和轨迹切换共同决定反应速度 |
| 可引导的层级策略 | 语言子目标和低层连续动作 | [[Papers/2604-Pi07\|π0.7]] | 作者展示人工实时语言指导，也展示学习到的高层策略给下层发指令。效果受接口粒度和训练覆盖影响 |

软件坐标、相机像素、机器人基座和工具坐标是不同状态空间。对物理触屏，通常要把屏幕位置映射到机器人可达的面内目标，再处理沿法向接近、接触、抬起和下一帧确认。对夹取和插入，末端位姿只是控制目标，执行还受夹爪、碰撞、力和轨迹约束。屏幕触点和相机中的物体框都可作为中间目标，但它们提供的深度、可达性与接触信息不同。[[Papers/2312-RoboTest]] · [[Papers/2512-SeeControl]] · [[Papers/2307-VoxPoser]]

动作块的预测长度、实际执行长度和低层伺服频率应分别报告。较长预测区间能让动作连续，较长的实际承诺区间则会推迟利用新观测的时刻。Real-Time Chunking 通过保留已经在执行或即将执行的部分来衔接异步生成的动作块。恢复场景里，LIBERO-RECOVER 另外报告了执行块缩短时的收益，实验只支持相应策略与仿真设置。部署比较还需要把传感到闭环动作的时延，以及停顿和重规划成本，一起纳入。[[Papers/2609-LIBERORecover]] · [Real-Time Execution of Action Chunking Flow Policies](https://arxiv.org/abs/2506.07339)

### 机械臂 · 3. Agentic Manipulation 的技术路线

#### 3.1 技能编排与显式几何

SayCan 用语言模型选择符合目标的技能，并以当前状态下技能可执行性的估计约束选择。VoxPoser 把语言指定的空间约束构造成 3D value maps，交给运动规划器生成轨迹。前者依赖技能库能覆盖任务，后者依赖能从感知中恢复足够的几何信息。二者都把基座模型的语言理解与机器人的可执行性通过显式接口连接起来。[[Papers/2204-SayCan]] · [[Papers/2307-VoxPoser]]

这条路线允许分别检查语义目标和物理可行性，但检测到前置条件缺失后，系统还需要知道怎样补齐条件。交互反馈因此成为后续系统的核心。Inner Monologue 给规划器回传场景、执行结果或人类反馈。RoboClaw 进一步面向长程数据采集和执行，以成功判断连接子任务，并把部分可修复失败引入恢复环。[[Papers/2603-RoboClaw]] · [Inner Monologue](https://arxiv.org/abs/2207.05608)

#### 3.2 把 VLA 当作受调度的控制器

STAGE 允许在一个尚未完成的子目标内交替使用 VLA 与代码，并在交接时保留上下文。RoboCasa365 的匹配消融固定任务种子、观察间隔和物理动作预算，分开比较了“始终固定执行器”与“切换时遗失上下文”。RoboHarness-RL 则直接训练模型选择固定的机器人操作工具，两种工作对能力提升的归属不同。[[Papers/2611-STAGE#Evidence Ledger|STAGE C1–C3]] · [[Papers/2611-RoboHarnessRL#Evidence Ledger|RoboHarnessRL C1–C4]]

RoboClaw 用状态判断区分能直接重试的操作与需要先恢复场景的失败。Harness VLA 把几何前置动作、运输和可观察的局部 VLA 接触操作组合起来。它的 LIBERO-Pro Table 3 在同一内部协议下报告直接运行冻结策略 50.0%，few-shot Codex 72.1%、Claude Code 82.4%。方向并非在每个场景一致。标准 LIBERO 上的整体平均变化较小，某些子集下降。真机实验由人完成初态重置与结果验收。[[Papers/2603-RoboClaw]] · [[Papers/2607-HarnessVLA#Evidence Ledger|C1–C4]]

把监控器和接管动作分开，才能看清一次报警的价值。Reflex-RUA 让本地模型筛查异常，高层再决定是否换用三维路点控制。在 RoboDojo 五维评测中，保留辅助模型但移除慢分支，Turbo 的成功率从 80.1% 降至 29.8%。这个对照同时拿走了另一种控制手段。TaskJev 则把未完成分成等待和失败，交由高层复核或重规划。AgileX Piper 上三项任务各 30 次，按录像终态人工判断，周期查询和 TaskJev 分别成功 12/90、19/90；耗时只比较各自成功的回合。两项工作都没有在同一报警状态下同时观察继续执行和立即接管的后果。[[Papers/2612-ReflexRUA#Evidence Ledger|Reflex-RUA C2、C6、C10]] · [[Papers/2612-TaskJev#Evidence Ledger|TaskJev C1–C4、C15–C16]]

这些结果表明，改动 VLA 之外的执行方式可以改变成功率。要判断收益由什么产生，需要固定 checkpoint、传感器和重试预算，并分别移除几何原语、记忆、验证器或额外观测。用解析动作完成原本交给 VLA 的阶段，也是系统级收益的一部分。[[Papers/2607-HarnessVLA]] · [Auriga 的 planning–execution 诊断](https://arxiv.org/html/2611.01112v1)

#### 3.3 让 VLM 直接执行语义动作

JustRUA 的几何工具与决策预算在最后一档一起变化，自建技能库也没有提高总过程分；Embo-Harness 则固定前序设计，逐项改动作粒度与执行接口。前者的测量是多项设计累积后的过程分，后者的全量结果混合了 IK 和策略辅助。两者都需要从同配置对照估计接口收益。[[Papers/2611-JustRUA#Evidence Ledger|JustRUA C2–C3]] · [[Papers/2611-EmboHarness#Evidence Ledger|EmboHarness C1、C5、C10–C15]]

Show-Harness 让 VLM 输出细粒度语义操作单元，经硬件专属解释器落到末端指令。GUMI 把同一套操作单元做成浏览器界面，用于人或模型采集示范。在主评测里，模型直接发语义命令。因此，主评测支持「语义接口＋解释器能驱动真机」，GUMI 报告支持「GUI 可以用来采集操作数据」。两个实验回答的是不同问题。[[Papers/2609-ShowHarness]] · [§§3–5](https://arxiv.org/html/2609.10522v1)

AMP1 同样让通用模型借助 harness 读图与发动作，并比较基础接口和带抓放辅助例程的接口。RoboLab-120 中从基础接口换为辅助接口，Opus 5.5 从 82.8% 降至 75.3%，Qwen3.6-35B-A3B 从 14.2% 升至 31.8%。固定模型比较接口可以识别单个系统的收益，跨模型重复同一对照才能识别这种交互。[[Papers/2611-AMP1#Evidence Ledger|C1–C2]]

PyRUA-Coder 把多步控制写进一个可执行的代码块。作者在本地 LIBERO 测得 0.91 秒的单轮模型推理延迟。双臂 Franka 的连续真机试验测的是另一种时长：目标图堆叠与杂物寻物各做十次，分别成功七次和八次，成功试次的整任务均值为 99.6 和 108.8 秒。比较实时性时，需要同时说明每轮生成多少动作、整项任务何时完成，以及失败试次是否计入耗时。[[Papers/2612-PyRUACoder#Evidence Ledger|PyRUA-Coder C1、C4–C5]]

PodeRUA 的 2B 模型给出图像点、接触偏移和 Python 程序，深度反投影和运动学由执行接口负责。开启代码模板加速后，四套 LIBERO-PRO 的单轮推理从 1.17 秒降至 0.22 秒，成功率从 58.5% 变为 58.3%。这个对照测的是生成开销；Franka 真机另用遥操作数据训练了 LoRA，不能据此推导仿真到真机的零样本成功率。[[Papers/2612-PodeRUA#Evidence Ledger|PodeRUA C1–C4、C7]]

把推理与机械臂运动重叠时，规划器与运行时之间出现了三种分工。[[Papers/2612-StreamRUA|StreamRUA]] 让默认规划器 DeepSeek-V4.1-Flash-1214 每轮流式输出至多六行受限 DSL（单执行器运行几何动作，LIBERO 系列可调用冻结 π0.5），每条命令携带场景版本并在提交前按动作阈值（抓取 3.5 cm、预抓取 6 cm）本地复核，小漂移就地重定位，换目标或异常则停流、清队并重规划；静态消融关闭 thinking 时，流式与阻塞的首动均时（排除初扫）接近（290.9 vs 295.3 ms），平均回合耗时从 15.65 s 降到 9.42 s（各成功 7/10），开启 low thinking 后两组回合耗时接近（16.45 vs 16.18 s，各成功 8/10），且全部评估仅限仿真。[[Papers/2612-Lento|Lento 1.0]] 以 6,253 条纯仿真闭环轨迹（102,865 个保留恢复过程的规范化 Python cell）对 Qwen3.8-27B 做语言注意力 LoRA 微调，每轮生成单个可按回执分支的 cell，并由共享权重的 Observer 在运动中比对参考图与实时图、连续两次确认异常后中止运动与后续代码；LIBERO-Dynamic（目标 0.03 m/s 漂移）总成功率由 44.2 ± 2.9% 升至 49.2 ± 5.8%（Long 子集均为 33.3%），四套静态 Franka 任务成功率 82.5%（GPT-6 Astra 为 97.5%），8 × H100 上排除预热与上传的稳态单动作均时为 0.89 s，不可与人为干扰实验中含传输的 1.74 s 中位数直接相减。[[Papers/2611-RART|RA-RT]] 把“提交”与“执行”拆开：物理技能启动即返回 `pending`，实参已知且触发条件可由前驱回执与机器人状态核验时写入 `run_if` 提前排队（条件满足后本地启动约 4 ms），未知位姿则等待新图；训练在 2,593 条异步仿真轨迹（55,412 个决策样本）初训后引入 Time-aligned DAgger，在学生决策时刻暂停仿真取教师标注并按学生延迟推进物理，使监督对齐学生可见状态。固定 DeepSeek-V4.1-Flash、保护逻辑与 600 s 上限时，串行切异步使 LIBERO / LIBERO-Pro / LIBERO-Plus 三基准均值从 80.2% 升至 86.8%、全任务中位完成时间从 158.5 s 降至 60.0 s；四套真机九任务上，单张 RTX PRO 5000 的本地 Qwen3.5-9B 串行与异步分别成功 25/60 和 37/60（单轮首 token 393 vs 395 ms），异步教师为 48/60（938 ms），但双臂 RealMan 折盒两种 9B 均为 0/5（教师 3/5），且作者指出技能交界仍有停顿，Time-aligned DAgger 与权重合并在同一行消融中也无法拆分单因素收益。[[Papers/2612-StreamRUA#Evidence Ledger|StreamRUA C1–C10]] · [[Papers/2612-Lento#Evidence Ledger|Lento C1–C9]] · [[Papers/2611-RART#Evidence Ledger|RA-RT C1–C7]]

[[Papers/2612-GroundedRUA]] 在局部坐标中用零物理步推进的 IK 预览、动作后停滞诊断和多臂连续性保护追踪任务效果。BEHAVIOR-1K 机制富集的 S20 单实例单 seed，固定 GPT-6.2-Sol Max 时整组接口 15/20 vs 最简 RGB 无保护 6/20（近似 token 体量 2.14B vs 2.18B）；单去动作前后反馈仅 15→14/20，更广比较 32→29/49（C5–C6 / Table 2）。动作到位和目标物体效果不等同；独立离线轨迹审计中 231/2128 到位单臂抬举未抬起物体、359/591 未到位仍抬升（C8 / Table 3），并非在线 oracle 准确率。系统只在回合内诊断和继续恢复，原文明确没有跨 episode 自演化。

#### 3.4 从一次恢复走向跨轮改进

SEEK 在同一任务多次尝试间保存条件程序与动作后果；PyRUA-Dex 把探索所得写成每个任务专属的冻结程序，测试时无需语言模型。前者检验复用反馈能否改善后一次尝试，后者检验改好的程序能否应对未见布局。RoboEvo² 再把成功轨迹与同状态动作对写回策略，分别评测独立策略和带 harness 的系统，见 [[Topics/SelfEvolvingAgents-Survey#7.4 天花板：scaffold vs weights|策略与 harness 的归因]]。[[Papers/2611-SEEK#Evidence Ledger|SEEK C1–C4]] · [[Papers/2611-PyRUADex#Evidence Ledger|PyRUADex C1–C4]] · [[Papers/2611-RoboEvo2#Evidence Ledger|RoboEvo2 C1–C4]]

一次回合内纠正抓取、跨回合写入经验和重训低层 policy 是三种干预。Embodied-Harness 使用冻结的 Actor 和 Reflector，将轨迹诊断写回 harness。预印本报告 Piper 真机三任务各 10 次，系统成功 29/30、π0.5 12/30。逐轮改进曲线来自仿真，因而真机横向对照和跨轮学习是两份证据。ENPIRE 及后续 ASPIRE 提供另一类研究设置，允许编码 Agent 通过试验改动控制程序或积累可复用技能。任务验证、自动重置覆盖与人为提供的执行基础设施决定这类循环的适用范围。[[Papers/2611-EmbodiedHarness#Evidence Ledger|C1–C3]] · [ENPIRE](https://research.nvidia.com/labs/gear/enpire/) · [ASPIRE](https://research.nvidia.com/labs/gear/aspire/)

修订文字策略和改写感知程序也要分开验收。Obs2Act 把前提和验收规则留在文本中，把几何计算封装成工具，三轮后冻结两类经验。RoboDojo 子集从 5/15 提至 8/15，但叠碗和放瓶反而退步。总成功数无法说明哪类修改保住了原有能力，回合级工具也无法取代连续力控制。[[Papers/2612-Obs2Act#Evidence Ledger|Obs2Act C1、C3、C7]]

证明跨任务改进需要冻结一次改动后的系统，在预先隔离的任务和机器人条件上重新评测。还需与同预算重试、只扩充示范和人工维护的 harness 比较，区分持久改进与对同一批试验的适配。[[Papers/2611-EmbodiedHarness]] · [[Papers/2611-AMP1]]

LoEI 提出，从同一 checkpoint 留出一组关闭目标更新的机器人，匹配任务和人工帮助规则，在后续时段交错测试两组的留出任务表现。这个对照能检验实际运行带来的改进是否持续。作者从 85 个机器人系统中定向选出 24 个，按截至 2026 年 10 月 13 日的公开报告审计；23 个只有部分或不足证据，另 1 个的已报告设置不满足其中一项条件。完整达标数 0/24 取决于作者设定的审计门槛和选样范围。[[Papers/2612-LevelsOfEmbodiedIntelligence#Evidence Ledger|LoEI C2–C4]]

[[Papers/2612-RePract]] 固定 nominal assembly program，只让 coding agent 依据几何测量和仿真练习编辑 recovery program，以验证集总成功数严格增加为替换条件；在六项精密装配任务从 Isaac Sim 练习转到 MuJoCo 留出布局，成功数 215/300 vs 最强 ASPIRE direct recovery 的 157/300（C1–C3 / Table 1），但 Shaft/Retainer 分项低于该对照。该任务族的离线恢复程序迁移不是持续部署过程中自主学习；局部测量也可能误触发修复。

### 机械臂 · 4. GUI × 机械臂的实证

物理 GUI 交互首先出现在非侵入式软件测试。RoboTest 只从外部相机观察界面，以四自由度机械臂实施触屏动作，用探索策略发现界面和潜在 bug。See-Control 把目标改为语言指定的手机任务，输入使用屏幕镜像，动作由真机械臂实施。RFNIT 提出外部摄像、LLM 推理与真实触屏的组合，正文给出视觉与物理点击原型结果，并将完整长程验证列为评测计划。[[Papers/2312-RoboTest]] · [[Papers/2512-SeeControl]] · [[Papers/2604-RFNIT]]

| 工作 | 观察与执行 | 原文实验 | 证据边界 |
|:--|:--|:--|:--|
| RoboTest，ICSE 2024 | 外部相机 → 控件提取 → 真机四自由度触屏 | 20 个 Android App，另有 XiUOS 上两个 LVGL App 的 case study | 指标为覆盖率、bug、耗时。代码覆盖通过额外 instrumentation 采集。[[Papers/2312-RoboTest#Evidence Ledger\|C1–C2]] |
| See-Control，2025 | 实时屏幕镜像 → MLLM 和定位工具 → 真机三轴单触点机械臂 | ESO 共 155 项，跨 App 完成 2/15 | 屏幕读取绕过了真实摄像障碍。执行依赖离散原语，双指等手势需要另行验证。[[Papers/2512-SeeControl#Evidence Ledger\|C1–C3]] |
| RFNIT，ICSE Companion 2026 | 外部摄像、视觉检测、真实触屏原型 | §4 在五个 Android App 上报告局部组件结果 | 长程策略和完整对照出现在 §5 Evaluation Plan。[[Papers/2604-RFNIT#Evidence Ledger\|C1–C2]] |
| Show-Harness / GUMI，2026 | 通过浏览器向机械臂发语义命令 | 论文报告 164 条真机演示，其中 Franka 101、单臂 AgileX 63 | 演示采集与主自主评测是两个实验。主评测通过语义动作接口直接执行。[[Papers/2609-ShowHarness]] · [§§4–5](https://arxiv.org/html/2609.10522v1) |
| ROSWORLD，2026 | 工作站相机与机器人状态 → 仿真末端运动 → 真实桌面软件 | 五个模型 × 40 个配对目标。原生桌面 185/200，单臂触杆 49/200，双臂 47/200 | 机械臂、外设与接触仿真。每次最多 100 次模型决策，三条件不具有相同物理时间成本。[[Papers/2611-ROSWORLD#Evidence Ledger\|C1–C4]] |
| Computer-Use Agents Are Embodied Generalists，2026 | CUA 通过为任务设计的软件观察和发动作 | 导航 / 对话导航 / 3D 分割 / 视频分割四项。独立双臂装礼盒仅在仿真 | 各任务适配器提供各自的底层能力。双臂实验采用独立的文本控制设置。[[Papers/2611-CUAEmbodiedGeneralists#Evidence Ledger\|C1–C3]] |
| Magma，CVPR 2025 | 同一预训练模型同时学习 GUI grounding 与机器人动作预测 | 软件 GUI、机器人仿真分别评测，真机桌面任务用示范微调 | 数据与表示共享已有对照。混合工作流中的跨执行器调度仍待实证。[[Papers/2502-Magma#Evidence Ledger\|C1–C3]] |
| ShowUI-π，CVPR 2026 | 软件端屏幕观测 → 连续鼠标轨迹 | ScreenDrag，5 个领域共 505 项 | 迁移的是 VLA 的连续生成方式，执行器是软件光标。[[Papers/2606-ShowUIp]] · [§§3–5](https://arxiv.org/html/2512.24965) |

ROSWORLD 的全量分母给出绝对成功率。若在原生桌面已经成功的同一 model-task pair 中计算保留率，触杆为 48/185，双臂为 47/185。触杆的 49 次绝对成功里有 1 次来自原生桌面未完成的 pair。更复杂的身体接口也没有统一收益，例如 Astra 从触杆 23/40 升至双臂 28/40，Opus 从 11/40 降至 3/40。这里能支持的是模型与身体接口存在相互作用，具体掉点还需要拆解观测、语义、几何和接触。[[Papers/2611-ROSWORLD#Evidence Ledger|C2–C4]]

用 GUI 控制机械臂，与让机械臂操作 GUI，有相反的数据流。前者把物理操作压缩成可供软件选择的动作，AccessTeleopKit 和 GUMI 分别把这种接口用于人类遥操作和示范采集。后者把软件意图展开成带几何和接触约束的运动。把两者组合进同一回合时，验证器必须同时辨别软件是否更新，以及硬件动作是否完成。单独的软件点击、夹爪到位或相机观测都可能只看到其中一部分。[[Papers/2609-ShowHarness]] · [[Papers/2512-SeeControl]] · [[Papers/2611-ROSWORLD]] · [AccessTeleopKit](https://pmc.ncbi.nlm.nih.gov/articles/PMC13015952/)

### 机械臂 · 5. Datasets & Benchmarks

RoboARCade 的长程任务按子任务 rubric 给分。涉及视觉接口的两个模型分别为 24% 和 39% 的已尝试子任务过早报出成功；读总分时应同时看 Agent 在哪一步声称完成，以及环境当时记录到的进度。RUIBench 进一步把接口差异带到匹配的真机任务：同一模型在仿真中从程序式交互获益，真机五任务上程序式与逐次交互分别为 36% 和 42%。[[Papers/2611-RoboARCade#Evidence Ledger|RoboARCade C1–C3]] · [[Papers/2611-RUIBench#Evidence Ledger|RUIBench C1–C3]]

下表将训练数据、受控评测和真实机器人评测分开。选择基准时，应先决定要测训练迁移、任务完成、失败恢复还是物理 GUI 执行，再选择对应的观测和终态验证器。

| 资源 | 环境与对象 | 可回答的问题 | 比较时需要记录 |
|:--|:--|:--|:--|
| [Open X-Embodiment](https://arxiv.org/abs/2310.08864) / [DROID](https://arxiv.org/abs/2403.12945) | 多数据源机器人演示 / 多地点真实演示 | 数据如何覆盖不同硬件、场景、操作和示范方式 | 训练子集、action schema、是否存在训练和评测场景重叠 |
| [LIBERO](https://arxiv.org/abs/2306.03310) / [CALVIN](https://arxiv.org/abs/2112.03227) | 仿真操作和知识迁移 / 语言条件的连续任务 | 标准初态成功与任务链完成 | suite、checkpoint、控制频率与执行长度、任务采样和评测上限 |
| [LIBERO-Plus](https://arxiv.org/html/2510.13626) | 在 LIBERO 上分别改变视觉、语言、初态等因素 | 哪类扰动使同一 checkpoint 退化 | 原始与扰动用同版本、同聚合口径。复合扰动另报 |
| [[Papers/2609-LIBERORecover\|LIBERO-RECOVER]] | 用策略执行中的失败构造仿真恢复初态与历史 | 从失败态重启能否完成，在常规运行中是否能恢复 | 区分已告知失败、从历史自检和在线实际触发 |
| [SimplerEnv](https://simpler-env.github.io/) / [RoboTwin 2.0](https://arxiv.org/abs/2506.18088) | 以真机策略为参照的仿真 / 双臂仿真及随机化 | 受控仿真评测、环境或外观变化 | 机器人、视觉匹配或随机化配置、是仿真还是硬件成绩 |
| [[Papers/2611-AMP1\|RoboLab-120 / AMP1]] | 作者定义的操作任务与 AMP1 harness 消融 | 感知通路、模型选择、辅助接口对表现的作用 | 单独报告 benchmark 与真机试验，不把消融方向外推到不同硬件 |
| [[Papers/2611-RoboARCade\|RoboARCade]] | 22 项长程操作、3 种仿真 embodiment | 更换 Agent 接口，比较视觉、推理、精细执行与经验利用 | 同顶层目标也要报告相机接口、模型开销与设备动作预算 |
| [[Papers/2512-SeeControl\|ESO]] / [[Papers/2611-ROSWORLD\|ROSWORLD]] | 真机械臂手机操作 / 仿真机械臂与真实桌面软件 | 屏幕任务通过物理接触能完成多少 | 观测来源、接触模拟或真机、动作预算、独立软件终态 verifier |

对真机混合任务，一个最小报告单元包括终态成功、子目标完成、定位/接触/语义失败数、恢复后成功、人工干预、耗时与停止原因。每个任务应尽可能用同一初始状态做配对试验，并给出分母和区间。仅报告最终成功率会把「没触发输入」「输入触发但软件响应未达目标」「Agent 判断错误」混到一起。[[Papers/2611-ROSWORLD]] · [[Papers/2609-LIBERORecover]]

RoboEscape 在 Isaac Sim 用参考控制器逐关验证可执行性，给长程移动操作提供了明确的失败起点。失败时，求解器会根据终态和初始参考计划计算剩余进度；它允许重新打开已解锁的门，也放宽了线索可见条件。因此分数能描述关卡还剩多少符号步骤，推断 agent 是否读懂线索、能否完成下一次抓取还需要轨迹证据。[[Papers/2612-RoboEscape#Evidence Ledger|RoboEscape C1、C6]]

Robot Daily Exam 同时记录模拟用户是否验收、仿真物理状态是否满足子任务。960 个工作日中，两种子任务完成率有 410 天不同，其中 314 天用户验收率更高。用户反馈可以进入后续会话的记忆，评测端仍需要独立读取物理状态。此处比较的是子任务完成率；论文的正式物理分另按各场所自己的评分单元汇总。[[Papers/2612-RobotDailyExam#Evidence Ledger|RDE C1–C2、C5]]

### 机械臂 · 6. 失败模式与负证据

**标准分数会掩盖对观测扰动的敏感性。** LIBERO-Plus Table 1 中，OpenVLA-OFT 原始设置为 97.1%，改变相机为 59.7%，改变初始位姿为 37.2%。这是同表上的单因素结果。另有独立 benchmark audit 发现部分操作任务可被捷径完成，并指出小幅增益对抽样和评测口径敏感。因而「标准设置有高成功率」与「能根据改变过的场景可靠行动」需要不同证据。 [LIBERO-Plus §2.3 Table 1](https://arxiv.org/html/2510.13626) · [What Are We Actually Benchmarking in Robot Manipulation? §§3–6](https://arxiv.org/html/2606.04233)

**从已知失败态启动和正常执行需要各自测量。** LIBERO-RECOVER 把从已知失败状态重新启动的测试，与从标准初态出发的测试区分开来。加入恢复数据后，从失败态启动的成绩上升，标准初态的总成功率变化较小且方向不一致。标准分数仍无法直接估计在线发生失误后的条件恢复率。失败检测、及时中断和修复动作需要分别测量。[[Papers/2609-LIBERORecover#Evidence Ledger|C1–C3]]

**接口辅助的收益依赖模型与任务。** AMP1 的额外辅助抓放例程在不同模型上的消融方向相反。Harness VLA 在扰动协议中的增益也没有在标准 LIBERO 的各个子集重现。比较 agentic 架构时，接口复杂度、额外信息与执行预算都必须显式计入。[[Papers/2611-AMP1#Evidence Ledger|C2]] · [[Papers/2607-HarnessVLA#Evidence Ledger|C3]]

**物理动作与数字结果会分离。** ROSWORLD 记录了触点偏离、无意触发与输入焦点错误，且多数失败在耗尽决策预算后发生。See-Control 的跨 App 成绩说明即使具备物理接触手段，任务规划、动态页面跟踪和长程状态仍能成为瓶颈。两组实验证据来自不同任务与装置，不能把差异归给单一因素。[[Papers/2611-ROSWORLD#Evidence Ledger|C4]] · [[Papers/2512-SeeControl#Evidence Ledger|C3]]

**跨域混合数据可能降低两域表现。** Magma 的朴素混合条件在 ScreenSpot 和两个 SimplerEnv embodiment 的指标上低于各自单域配方。引入统一标记与轨迹监督后，这三项相对于同数据配方的无标记对照提高。结论对应这组数据配方与模型，跨域共享的收益还需要在混合工作流中测量。[[Papers/2502-Magma#Evidence Ledger|C3]]

### 机械臂 · 关键证据矩阵

`source-verified` 表示独立验源确认论文写了相应内容。`single-source` 指具体实验由一篇报告提供。`unknown` 对应当前语料无法回答的问题。所有真机或仿真结果均依各论文协议解读。

| Survey claim | State | Evidence objects | Claim IDs / locators | 反例与边界 |
|:--|:--|:--|:--|:--|
| 真臂可执行部分手机 GUI 任务，跨 App 实证有限 | 单源结果与相邻实现均有全文支持 | [[Papers/2512-SeeControl]]、[[Papers/2312-RoboTest]]、[[Papers/2604-RFNIT]] | See-Control C1–C3、RoboTest C1–C2、RFNIT C1–C2 | See-Control 使用屏幕镜像。RoboTest 评测软件探索。RFNIT 长程为研究计划 |
| 同一软件目标改走物理仿真后成功率大幅下降 | single-source | [[Papers/2611-ROSWORLD]] | C1–C4，§§3–5、Tables 2–4 | 同一目标和 verifier。身体接口附带不同观测和执行开销 |
| 由 GUI 收集真机操作数据与直接语义动作自主控制可同时存在 | single-source | [[Papers/2609-ShowHarness]] | [§§3–5、Appendix §7.2](https://arxiv.org/html/2609.10522v1) | 主成功率来自直接语义动作。尚缺 GUI 比较的独立因果估计 |
| 共享 CUA 接口可复用于多项软件包裹的具身任务 | single-source | [[Papers/2611-CUAEmbodiedGeneralists]] | C1–C3，§§2–4、Tables 1–2 | 双臂为独立仿真实验。接口统一与执行器跨域泛化是不同命题 |
| 外部编排对 VLA 的收益因协议而异 | single-source，另有相邻反例 | [[Papers/2607-HarnessVLA]]、[[Papers/2611-AMP1]] | Harness VLA C2–C3，AMP1 C2 | 前者固定 checkpoint 改调度，后者模型和辅助接口有交互 |
| 将反思写进 harness 可配合提高同类任务表现 | single-source | [[Papers/2611-EmbodiedHarness]] | C1–C3，§§3–4、Table 5 / Figure 6b | 真机横向对照与仿真逐轮曲线分离。固定留出任务族上的持久收益未知 |
| 常规任务成功率不能替代在线恢复测量 | 多源现象，恢复迁移为 single-source | [[Papers/2609-LIBERORecover]]、[LIBERO-Plus](https://arxiv.org/html/2510.13626) | LIBERO-RECOVER C1–C3，LIBERO-Plus Table 1 | OOD 扰动是鲁棒性实验，在线失误后的恢复是另一种测试 |
| 同一策略从软件操作迁移到真机物理操作的净收益 | unknown | [[Papers/2611-ROSWORLD]]、[[Papers/2512-SeeControl]]、[[Papers/2502-Magma]]、[[Papers/2606-ShowUIp]] | ROSWORLD C1–C3、See-Control C1–C3、Magma C1–C3、ShowUI-π §§3–5 | 仿真配对、真臂触屏、共享预训练、软件轨迹迁移由不同工作覆盖 |

### 机械臂 · 主要结论

1. **比较 GUI＋机械臂系统时先固定 GUI 的角色。** 真臂触屏可从 See-Control 和 RoboTest 入手，GUI 发指令可从 Show-Harness 入手，数字任务改为物理输入的配对比较可从 ROSWORLD 入手。三类任务所依赖的观测和 verifier 不同。[[Papers/2512-SeeControl]] · [[Papers/2312-RoboTest]] · [[Papers/2609-ShowHarness]] · [[Papers/2611-ROSWORLD]]
2. **同时测任务反馈与运动反馈。** 机械臂到达屏幕并不保证软件接收了预期事件。把接触事件、界面变化与终态分别记录，才能判断下一步应重做动作、换目标还是重新规划。[[Papers/2611-ROSWORLD]] · [[Papers/2609-LIBERORecover]]
3. **用等预算消融判断 agentic 模块的净收益。** 固定同一低层策略、传感与评测任务，分别打开重规划、状态核验与经验记忆。额外执行轮数或几何捷径也要记入资源与因果比较。[[Papers/2607-HarnessVLA]] · [[Papers/2611-AMP1]]
4. **对持续改进做隔离后的第二次评测。** 在已见任务上用执行反馈改 harness 之后，冻结版本，在同种能力但新任务族上评测首次成功和成本。逐轮重试曲线只能回答原试验协议下系统是否变好。[[Papers/2611-EmbodiedHarness]]

### 机械臂 · 开放问题

**Observed Tension — GUI 到物理接触的成本来自哪里。** 以 ROSWORLD 的同任务配对为起点，在真实固定工作站复跑三个设置：原生软件输入、外部相机下的校准触屏、可观测接触的触屏。固定任务计划和软件 evaluator，分别操纵几何定位与接触确认。若修正接触后任务仍失败，才能把主要成本定位到对界面状态或进度的判断。最接近的设计是 ROSWORLD 的配对协议与 See-Control 的真机接触。[[Papers/2611-ROSWORLD]] · [[Papers/2512-SeeControl]]

**Observed Tension — GUI 作为通用前端的收益是否独立于底层执行器。** 让同一基座模型通过 GUI 和 schema-matched API 操作同一机械臂。两条件暴露相同观测、原语、历史和安全约束，另加有无 VLA 局部控制的二乘二消融。用任务成功、步骤、耗时和人工干预判断收益来自前端、执行器还是它们的交互。最近证据在 GUMI 的接口设计与 CUA 的软件对照，仍缺等口径真机机械臂结果。[[Papers/2609-ShowHarness]] · [[Papers/2611-CUAEmbodiedGeneralists]]

**Observed Tension — 如何把已知失败态下的恢复变成在线能力。** 用同一批可恢复失误，分开比较从失败快照开始、在线检测后重规划、等预算盲重试。观测指标包括误报、发现时延、恢复率和不可恢复状态比例。最接近的 prior art 是 LIBERO-RECOVER 与 RoboClaw。对 GUI 与机械臂的混合任务，错误可能仅出现在一种状态可见性里。[[Papers/2609-LIBERORecover]] · [[Papers/2603-RoboClaw]]

**Observed Tension — 经验证的经验能否在新任务继续减少干预。** 对同一机械臂、同一预算比较空白 harness、写入失败诊断、写入诊断并做独立回归验证三种设置，训练任务与测试任务按任务族隔离。主要指标用新任务首次成功、干预次数和旧任务回退。Embodied-Harness 给出接近的反思机制，AMP1 提供模型与接口交互的对照动机。[[Papers/2611-EmbodiedHarness]] · [[Papers/2611-AMP1]]

可用一个固定工作站实现最小混合任务。软件工单给出待分拣对象和容器，机械臂完成放置，软件随后录入取自物理现场的容器标记。分别核验工单状态、对象是否在正确容器、记录中的标记是否匹配。按回合记录三次状态变化的时间与证据，可以区分 GUI 定位、实体选择、接触控制和回写错误。HomeLoop 对机器人与 IoT 的仿真协同提供了时序结果评测的参照。 [HomeLoop §§3–4](https://arxiv.org/html/2611.08914)

### 机械臂 · 核心论文索引

下表按用途列出纳入详细分析的 20 篇论文。其余链接用于基准、历史背景及延伸阅读。

| 主线 | 论文与原文 |
|:--|:--|
| VLA 与局部动作 | [[Papers/2303-DiffusionPolicy\|Diffusion Policy]] [2023](https://arxiv.org/abs/2303.04137) · [[Papers/2307-RT2\|RT-2]] [2023](https://arxiv.org/abs/2307.15818) · [[Papers/2406-OpenVLA\|OpenVLA]] [2024](https://arxiv.org/abs/2406.09246) · [[Papers/2410-Pi0\|π0]] [2024](https://arxiv.org/abs/2410.24164) · [[Papers/2502-OpenVLA-OFT\|OpenVLA-OFT]] [2025](https://arxiv.org/abs/2502.19645) |
| Agentic 真机 / VLA 编排 | [[Papers/2204-SayCan\|SayCan]] [2022](https://arxiv.org/abs/2204.01691) · [[Papers/2307-VoxPoser\|VoxPoser]] [2023](https://arxiv.org/abs/2307.05973) · [[Papers/2603-RoboClaw\|RoboClaw]] [2026](https://arxiv.org/html/2603.11558v3) · [[Papers/2607-HarnessVLA\|Harness VLA]] [2026](https://arxiv.org/html/2607.08448v5) · [[Papers/2609-ShowHarness\|Show-Harness]] [2026](https://arxiv.org/html/2609.10522v1) · [[Papers/2611-AMP1\|AMP1]] [2026](https://arxiv.org/html/2611.09892v1) · [[Papers/2611-EmbodiedHarness\|Embodied-Harness]] [2026](https://arxiv.org/html/2611.27689v2) |
| 数字—物理 GUI 联接 | [[Papers/2312-RoboTest\|RoboTest]] [ICSE 2024](https://doi.org/10.1145/3597503.3639161) · [[Papers/2512-SeeControl\|See-Control]] [2025](https://arxiv.org/html/2512.08629v1) · [[Papers/2604-RFNIT\|RFNIT]] [ICSE Companion 2026](https://doi.org/10.1145/3774748.3787623) · [[Papers/2611-ROSWORLD\|ROSWORLD]] [2026](https://arxiv.org/html/2611.27467v1) · [[Papers/2611-CUAEmbodiedGeneralists\|CUA Embodied Generalists]] [2026](https://arxiv.org/html/2611.09847v1) · [[Papers/2606-ShowUIp\|ShowUI-π]] [CVPR 2026](https://arxiv.org/html/2512.24965) |
| 跨域预训练 | [[Papers/2502-Magma\|Magma]] [CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/papers/Yang_Magma_A_Foundation_Model_for_Multimodal_AI_Agents_CVPR_2025_paper.pdf) |
| 失败恢复测量 | [[Papers/2609-LIBERORecover\|LIBERO-RECOVER]] [2026](https://arxiv.org/html/2609.05178v4) |

## 参考文献

### Foundation Model Papers

- **RT-2**: "RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control" (arXiv 2307.15818)
- **RT-X**: "Open X-Embodiment: Robotic Learning Datasets and RT-X Models" (arXiv 2310.08864)
- **OpenVLA**: "OpenVLA: An Open-Source Vision-Language-Action Model" (arXiv 2024)
- [[Papers/Archive/2604-EmbodiedMidtrain]] - VLM→VLA Mid-training
- [[Papers/2607-XiaomiRobotics1]] - 100K+ 小时 UMI data scaling
- [[Papers/2405-VLASurvey]] - VLA Survey（TNNLS，三层 taxonomy 领域索引）
- [[Papers/2607-AnchorAlignVLA]] - 表征锚定 + 语言-动作对齐
- [[Papers/2607-LoRAVLA]] - LoRA finetuning 实证（r=32 recipe）
- [[Papers/2606-Act2Answer]] - VLA 知识保留测量协议
- [[Papers/2607-TurboVLA]] - 去 LLM 的轻量 V+L→A 架构（0.2B / 32 Hz）
- [[Papers/2608-GSRParaVLA]] - 指令改写鲁棒性的因果诊断 + 语义源解耦（GSR / ParaVLA）
- [[Papers/2608-VLAProprioception]] - proprioceptive state 接口的受控研究（表示 / 历史深度 / 注入位置三轴 + slot-matched 对照）
- [[Papers/2608-CofactVLA]] - 反事实干预去混淆（OPG 动作层投影 + CCR 特征层去相关）
- [[Papers/2608-InContextVLA]] - 只读感知工具链注入空间证据（注入 vs 生成 + 监督掩码的三行对照）
- [[Papers/2608-StellaVLA]] - 检索示范前缀 + 语言化空间推理作训练期辅助分支（推理期整条摘除）
- [[Papers/2608-GalaxeaG05]] - 单条自回归流同产 CoT 与离散动作码（跨本体 RVQ + 原生 CoT + ViT 内视觉记忆）
- [[Papers/2609-LatentInterfaceTraining]] - 连续 latent 动作接口对离散 token 的排他性（LIT，vision-action shortcut）
- [[Papers/2510-VQVLA]] - 残差 VQ-VAE 动作 tokenizer 的规模化
- [[Papers/2609-PhysBrain15]] - ActionPiece 动作词表 + VLM 到物理基础模型的整栈
- [[Papers/2609-ShowHarness]] - 冻结 VLM agent 调用语义动作单元 + 确定性解释器
- [[Papers/2609-ZETA]] - zero-shot 跨本体迁移的受控研究（tabletop）
- [[Papers/2609-MotorMind]] - 冻结 VLM 提出参数化 mid-level 动作 + 确定性控制器 + 并发 Monitor / Verifier
- [[Papers/2609-MINERVA]] - 0.54M task-ID 小 CNN 在 LIBERO 得 95.05：LIBERO 可由按任务索引的视觉运动记忆解出
- [[Papers/2611-VLAGradientRouting]] - Knowledge Insulation 与梯度耦合的 2×2：同时训练下耦合更好
- [[Papers/2610-CaPtain]] - 可训练的 code-as-policy：底层原语 + 特权状态 critic 的多轮 RL
- [[Papers/2502-Magma]] - 同一预训练模型分开评测软件 GUI 与机器人；朴素混合低于单域，统一标记监督后改善
- [[Papers/2611-AMP1]] - 辅助抓放例程的符号随模型强弱翻转
- [[Papers/2611-CUAEmbodiedGeneralists]] - 软件包裹的具身任务；GUI 与文本 API 的绝对差距至多 4.0 个各自指标点
- [[Papers/2209-CodeAsPolicies]] - 语言模型写可运行控制程序；长程 80% 对 64% 来自仿真
- [[Papers/2610-OpenRUA]] - 空白工作区里实时构造控制程序；定量结果均为仿真，推理可暂停物理
- [[Papers/2609-RoboHarnessK1]] - 感知工具增强的 robot-use harness；Piper 上完整系统 8/9 对 Clean 1/9，带人工辅助边界
- [[Papers/2609-FOCAL-VLA]] - 子任务实体掩码内蒸馏几何与运动 latent 作为动作专家条件

### Diffusion Policy Papers

- **Diffusion Policy**: "Diffusion Policy: Visuomotor Policy Learning via Action Diffusion" (Chi et al., arXiv 2303.04367)
- [[Papers/2603-SeedPolicy- Horizon Scaling via Self-Evolving Diffusion Policy for Robot Manipulation]] - SeedPolicy with SEGA
- **ACT**: "Action Chunking with transformers" (2023)
- [[Papers/2609-VLAFeedback]] - 去噪最后一步作为反馈接口（冻结 planner + 1.19M 反馈去噪模块）

### World Model Papers

- [[Papers/2604-MultiWorld]] - Multi-agent multi-view world model
- [[Papers/2604-HYWorld2]] - 3D world generation + planning
- [[Papers/2604-AgenticWorldModel]] - World Model Survey (Levels × Laws)
- [[Papers/2607-FlowWAM]] - Optical flow 统一动作表示的 WAM
- [[Papers/2607-ABotM05]] - 统一 mobility-manipulation WAM（Dream Forcing）
- [[Papers/2607-RynnWorld4D]] - 投影式 4D（RGB-D-Flow）world model
- [[Papers/2607-RynnWorldTeleop]] - 数字遥操作数据引擎（40+ FPS）
- [[Papers/2607-GigaWorld1]] - World model as policy evaluator（WMBench）
- [[Papers/2607-BadWAM]] - World-Action Drift 攻击
- [[Papers/2607-WorldActionPlanner]] - World model as planner（propose → optimize → search，pose-image conditioning）
- [[Papers/2607-PhiZero]] - 离散物理语言 + reason-then-render 世界模型（生成保真 vs 物理判别的分离）
- [[Papers/2607-STWAM]] - 双空间未来（VAE + DINO）+ 当前锚定意图检索的 WAM
- [[Papers/2608-WorldExam]] - 四层诊断 benchmark（explicit fulfillment vs inherent reactivity，跨 camera / action / language 三类接口）
- [[Papers/2608-WorldSimProbe]] - Observable Simulator Contract 与五个受控 probe suite（action-realization / interaction-response 分层）
- [[Papers/2608-WorldTokens]] - World Adapter 压出 256 个 world token 作 action expert 的排他 VL 上下文
- [[Papers/2608-JEPAWAM]] - 冻结 V-JEPA latent 目标 + current–future 联合预测的 WAM
- [[Papers/2608-MobileWAM]] - mobile manipulation WAM（Mobile MoE 软路由 + 训练期 Chain-of-Foresight）
- [[Papers/2606-PointWorld]] - state 与 action 统一为 3D point flow 的 embodiment-agnostic 动力学模型（CVPR 2026）
- [[Papers/2608-Hydra0]] - 图像平面稀疏点轨迹作跨本体动作接口（几何路线 / 纯视频路线双供给 + 条件反转的 world action model）
- [[Papers/2608-DreamXPhi]] - 每臂 SE(3) 相对变换经分组注意力注入（PRoPE 从相机位姿改挂末端执行器）
- [[Papers/2608-DALeWM]] - latent planner 的第二必要条件（信息充分性 vs decision-metric alignment，训练期辅助头推理期丢弃）
- [[Papers/2609-OpenWAM]] - WAM 预训练设计空间的模块化受控拆解
- [[Papers/2609-H3World]] - 语言理解转为世界控制的接口设计
- [[Papers/2608-CodeAsWorld]] - agentic 搜索出可执行的世界表示（状态与规则写成代码）
- [[Papers/2609-ProgrammableWM]] - 可编程世界模型（显式状态与规则接口）
- [[Papers/2609-SparseResidualWM]] - object-centric 稀疏残差动力学（只建模发生变化的部分）
- [[Papers/2610-LongWAM]] - 因果视频预训练下 WAM policy 的长上下文扩展（0 → 19.2 s）
- [[Papers/2610-AgentGarten]] - 代码引擎持状态与规则 + 共享神经渲染器的 agent 训练场
- [[Papers/2610-WAVE0]] - 冻结 SigLIP 空间的 latent world model 条件化 π0.5（辅助损失与显式条件化分离）
- [[Papers/2610-UNITAS]] - 3D 原生 WAM：action flow / scene flow 写成世界坐标点轨迹
- [[Papers/2609-WorldAgen]] - 联合动作与未来帧预测 + 测试时 LoRA 重建更新
- [[Papers/2609-SyncWorld]] - 视觉校准前缀的动作条件视频世界模型
- [[Papers/2609-EmbodiedSkills]] - latent WAM 集成对 VLA 候选做推理期重排

### 触觉 / 多模态感知 Papers

- [[Papers/2607-N0VTLA]] - 触觉作为预测目标的 latent token + ALTER offline RL
- [[Papers/2607-N0TWAM]] - 三专家 MoT 触觉世界模型（predicted / observed 双通路）

### Data Engine Papers

- [[Papers/2607-EgoSteer]] - 9.6K 小时 egocentric 视频 full-stack 系统
- [[Papers/2606-DoAsIDo]] - 单目 human 视频 → 灵巧轨迹（physics-aware retargeting）
- [[Papers/2607-HiFiUMI]] - 高保真 UMI 从 pre-training 推进到 target-task post-training
- [[Papers/2608-ZimaBlue]] - 可扩展视频预训练演进出的通才 world action model
- [[Papers/2608-ZeroWAM]] - 人类视频上的 in-context world-action modeling
- [[Papers/2609-DEXTERA]] - 单图 real-to-sim 灵巧操作数据管线与开环重放验证

### Memory & Agent 系统层 Papers

- [[Papers/2607-LaMemVLA]] - VLA 内 latent memory token
- [[Papers/2607-ABotAgentOS]] - Robotic Agent OS + graph memory + gated self-evolution
- [[Papers/2608-HyMeS]] - 技能在冻结权重、记忆策略在代码空间（约束梯度 steering + PACE 阶段判定）
- [[Papers/2608-Zetta]] - action-chunk 级 code-space critic + recovery skill 切换（离线演化 critic/skill，Z-Infra 吞吐 1.72→35.1 episodes/min）
- [[Papers/2608-SpatialMemoryAgent]] - 冻结 VLM 上的 parameter-update-free 空间自演化（transferable lesson + TRS 校准检索）
- [[Papers/2608-PRACTICE]] - 经验沉淀为专长的自演化具身 agent
- [[Papers/2608-Zeva]] - in-context 因果学习驱动的可泛化操作
- [[Papers/2609-2AM]] - agent 侧记忆作为可引导动作模型的外部 guidance
- [[Papers/2610-PhysEvo]] - 冻结 VLM meta-agent 改写整套 harness 的无权重自演化（到真机）
- [[Papers/2611-UniRobotAgent]] - 同一 harness 上的开放与闭源对照；RoboDojo 分数与 PhysEvo 不是同一协议
- [[Papers/2609-SimpleMemVLA]] - 原生带时间戳视频历史作为 VLA 记忆
- [[Papers/2611-RART]] - 异步条件排队、写锁版本控制与 Time-aligned DAgger 的实时机器人 Agent
- [[Papers/2612-Lento]] - 闭环回执分支 Python cell 策略与共享权重视觉 Observer 运动期中断
- [[Papers/2612-StreamRUA]] - 流式受限 DSL 生成、提交前本地几何复核与抢占停流的 Robot-Use Agent

### RL Papers

- [[Papers/2600-LongnavR1HorizonAdaptive]] - Multi-turn RL for VLA navigation
- [[Papers/2500-ArpoEndEndPolicy]] - ARPO for GUI/Embodied policy optimization
- [[Papers/2607-RobustExecAgenticRL]] - 执行监控 + 回滚恢复的高层 RL 调度
- [[Papers/2607-REAL]] - Privilege-free 具身 agent 的 SFT+GSPO 训练
- [[Papers/2607-BRAID]] - 交错文-图推理的统一 RL（GRPO + DiffusionNFT）
- [[Papers/2609-RealTimeExpoFT]] - 把推理延迟写进训练回路的实时 VLA RL 后训练
- [[Papers/2609-WISE]] - 世界模型想象 + 交互相关状态调度的 VLA 后训练

### Navigation Papers

- [[Papers/2607-ABotN1]] - 五任务统一 VLN foundation model（pixel goal 接口）
- [[Papers/2608-LightNav0]] - 4B 通才导航：动作 token 扩进 VLM 原生词表，无任务专用头

### Unified Agent Papers

- [[Papers/2509-OmniActor- A Generalist GUI and Embodied Agent for 2D&3D Worlds]] - GUI + Embodied unified
- [[Papers/2500-OmniactorGeneralistGuiEmbodied]] - Layer-heterogeneity MoE

### 表征与机制分析 Papers

- [[Papers/2608-GroundingIsntKnowing]] - token ablation 检验"先定位再推关系"是否必经（侵蚀 / 膨胀的不对称响应）
- [[Papers/2606-DecodableNotGrounded]] - 可解码 ≠ 被使用（probe 类证据的归因边界）
- [[Papers/2610-SSpace]] - MLLM 中层 3 维空间子空间与 oracle 旋转上界

### Safety Papers

- [[Papers/2604-VLASafety]] - VLA Safety Survey
- [[Papers/2608-TrapVLA]] - 把 VLA 困在预设失败模式的后门威胁
- [[Papers/2609-CommitFlow]] - 阶段转换处的语义承诺核验 + 低秩边界动作改写
- [[Papers/2609-VLAScope]] - 冻结 VLA 隐状态上的两级运行时失败风险预测
- [[Papers/2609-SelfCompVLA]] - 执行残差自监督的在线 LoRA 自补偿 + RoboStress
- [[Papers/2610-DiVeR]] - 决策关键状态加权的 VLA Best-of-N 验证器
- [[Papers/2607-HarnessVLA]] - 冻结 VLA 加解析原语调度；扰动协议上的增益不迁到标准 LIBERO
- [[Papers/2611-EmbodiedHarness]] - 冻结 Actor 与 Reflector，按执行证据更新操作指导；仿真多轮曲线不能估计真机持续学习幅度

### Benchmark Papers

- **CALVIN**: "CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation" (Mees et al., 2021)
- **LIBERO**: "LIBERO: Benchmark for Long-Horizon Robot Manipulation"
- **RLBench**: "RLBench: The Robot Learning Benchmark"
- **RoboTwin 2.0**: SeedPolicy paper benchmark
- [[Papers/2609-FailBench]] - VLM 作任务成功判定者的可靠性测量
- [[Papers/2608-InstructMove]] - text-indispensable 的指令跟随操作基准
- [[Papers/2608-UrbanGround]] - 真实尺度城市中从局部感知到空间能动性
- [[Papers/2609-DroneCATS]] - 无人机控制的通才 VLA 评测（commanding / approaching / tracking / searching）
- [[Papers/2608-MNISTPro]] - MNIST 改造成的部分可观测世界
- [[Papers/2606-PanoEnv]] - 全景环境下 3D 空间智能的 RL 环境与基准
- [[Papers/2609-ReactHuman]] - MLLM 作人形机器人决策层的危险反应基准
- [[Papers/2609-LIBERORecover]] - 从仿真失败态 reset 的恢复评测；提升不对应同方向的标准成功率
- [[Papers/2312-RoboTest]] - 外部视觉与四自由度触屏臂的 App 探索，不报告指令成功率
- [[Papers/2512-SeeControl]] - 屏幕镜像加真单点触屏臂；跨 App 2/15
- [[Papers/2604-RFNIT]] - 物理 GUI 测试的组件原型，端到端比较仍是评测计划
- [[Papers/2611-ROSWORLD]] - 同一官方评测器下数字完成数对仿真机械臂；观察和动作一起变
- [[Papers/2610-RobotWorld]] - 五领域 84 个仿真任务；每模型每任务一条 rollout，不能读成形态效应
- [[Papers/2611-RoboARCade]] - 长程仿真的子任务 rubric；错误成功声明占已尝试子任务的 24% 与 39%

---

## 调研日志

### 2027-01-02 survey-refresh
- **merged**：机械臂 3.2（Reflex-RUA、TaskJev 的报警和接管）、3.3（PodeRUA 的接口开销）、3.4（Obs2Act 的修订对象），均为全文来源核查，不是独立复现。按原口径 198 → 202。
- **跳过**：MiniMe 研究 Android 历史偏好及动作预测，没有机械臂或物理执行证据。
- **范围**：增补现有小节，未改变技术分类、主要结论或关键证据矩阵。

### 2026-12-27 survey-refresh
- **merged**：VisualSignalDeficit（检测与恢复区分）、SKIM（回合内历史选择）、WorldRUA（几何预演与主动观察）、GroundedRUA（局部物理效果诊断）、RePract（离线恢复程序优化）；均 full-text/source-checked。
- **结构变化**：五篇归入原路线 6/8、A4、机械臂 3.3/3.4；不改 taxonomy、既有主要结论或图表。
- **跳过**：无。
- **证据边界**：GroundedRUA 的同模型组合消融不是单模块因果证明，物体轨迹审计不是 runtime oracle；RePract 为固定任务族练习后的留出布局，不是跨题在线演化。
- **papers_analyzed 对账**：开始时 frontmatter 189，但当前全文已有 193 条唯一可解析的 Papers 链接（正文190，历史日志3）。本次再并入5篇，全文198、正文195；按该综述上一轮定义的全文口径同步计数，旧链接未删。


### 2026-12-25 survey-refresh
- **来源**：[[Papers/2612-StreamRUA|StreamRUA]]、[[Papers/2612-Lento|Lento 1.0]]、[[Papers/2611-RART|RA-RT]]（均为 full-text / source-checked）。
- **结构变化**：未新开路线。路线 6 补充高层语义规划器的运动期监控与中断段落；Open Problem 4 补一句规划器侧流式/异步重叠与延迟口径边界；专题三 3.3 增补三篇在流式 DSL、共享权重 Observer 中断与异步 `run_if` 条件排队上的分工与受控对照；参考文献 Memory & Agent 系统层 Papers 增 3 条。
- **跳过**：无。
- **证据边界**：仅使用三篇笔记 Evidence Ledger 中 `source-verified` 的 claim，原文一致性已核查而非独立复现。StreamRUA 全部评估仅限仿真且扰动扫描与注入器未隔离；Lento 闭环 vs 离线消融存在代码长度与原语比例混杂，0.89 s 排除传输均时与 1.74 s 含传输中位数分开表述；RA-RT 的 Time-aligned DAgger 与权重合并在同一行消融未拆分，真机仅报首 token 耗时。三篇均未报告从物理扰动发生到机械臂实际停稳的统一时钟测量。
- **papers_analyzed 对账**：frontmatter 由 186 更新为 189（全文唯一 `Papers/` wikilink 189，正文不含调研日志为 186，差额为历史日志中记录的 3 篇跳过条目）。

### 2026-12-23 survey-refresh 增量并入 7 篇

- JustRUA、PEAR、RUIBench、NativeRUA → A4；WorldWalker → A5；ContinualRUA、GrimoDex → Memory。区分同模型接口、训练、物理状态保存、重用技能。原章节结构不变。

### 机械臂专题的历史记录

- **调研日期** 2026-11-25。
- **覆盖缺口** 既有 VLA 笔记已覆盖动作生成和策略学习。新增检索优先处理物理 GUI、软件前端控制与失败恢复。证据正文以全文为主。
- **文献计数** 10 篇既有笔记，10 篇新 digest。2026 年近期研究集中在预印本，需按本文链接版本解释结果。
- **未解决问题** 真机配对、硬件之间的迁移和持久学习的开放问题保留在正文。相关证据建议在后续研究中纳入 EmbodiedAI Domain Map。

### 2026-11-26 survey-refresh 增量并入 8 篇（第二批）
- **来源**：[[Papers/2209-CodeAsPolicies|Code as Policies]]、[[Papers/2609-RoboHarnessK1|Robo-Harness K1]]、[[Papers/2610-OpenRUA|OpenRUA]]、[[Papers/2610-RobotWorld|RobotWorld]]、[[Papers/2611-EmbodiedHarness|Embodied-Harness]]、[[Papers/2611-ROSWORLD|ROSWORLD]]、[[Papers/2611-RoboARCade|RoboARCade]]、[[Papers/2611-UniRobotAgent|UniRobotAgent]]（均为 full-text / source-checked）。
- **结构变化**：未新开路线。路线 1 写入写控制程序的三条测量（仿真长程对照、可暂停物理的定量结果、带人工辅助边界的整机对照）。路线 6 写入只改操作指导的真机对照，并标明仿真多轮曲线不能估计真机持续学习幅度。Datasets 增 ROSWORLD、RobotWorld、RoboARCade 三行，RoboDojo 行注明另一套 harness 的分数。Overview 第 8 条、Key Takeaway 14、Open Problem 7 与 9 各补一句。参考文献增 8 条。
- **证据边界**：OpenRUA 的 \$8–22 仍是 CaPtain 句中的对照，未当成 OpenRUA 自己的 ledger 数字。UniRobotAgent 只用分数 31.39 / 51.90，未引用笔记 Key Results 里的 SR 百分比。RoboARCade 的少样本适配、K1 的仿真 SFT 分数、ROSWORLD 的触点偏差数字均未写入。未新建 Key Evidence Matrix。
- **papers_analyzed 对账**：正文不含调研日志，表内 `\|` 去掉转义反斜杠后唯一链接 148→156。未归一的原始出现次数不采用。

### 2026-11-26 survey-refresh 增量并入 8 篇
- **来源**：[[Papers/2312-RoboTest|RoboTest]]、[[Papers/2502-Magma|Magma]]、[[Papers/2512-SeeControl|See-Control]]、[[Papers/2604-RFNIT|RFNIT]]、[[Papers/2607-HarnessVLA|Harness VLA]]、[[Papers/2609-LIBERORecover|LIBERO-RECOVER]]、[[Papers/2611-AMP1|AMP1]]、[[Papers/2611-CUAEmbodiedGeneralists|CUA Embodied Generalists]]（均为 full-text / source-checked）。
- **结构变化**：未新开路线。路线 1 写入 Magma 的分开评测，以及 AMP1 的接口符号翻转和软件包裹上 GUI/API 差距至多 4.0。路线 6 写入 Harness VLA 与 LIBERO-RECOVER：扰动协议或 reset recovery 上的提升不对应同方向的标准成功率。Datasets 增 LIBERO-RECOVER 行，并记下外部视觉与真触屏的三条测量。Overview 第 8、10 条，Key Takeaway 14，Open Problem 7、9 各补一句。参考文献增 8 条。
- **跳过**：无。
- **证据边界**：原文一致性核查，不是独立复现。AMP1 只采用 ledger 的方向（前四个强模型下降、末组六个上升），不写 Figure 5B 里未进入 ledger 的百分数。LIBERO-RECOVER 的四个百分比在笔记 Key Results，对应 ledger C3 指向的 Table 2；OFT 只用可配对子集。See-Control 不采用未进入 ledger 的 37/103 划分。CUA Embodied Generalists 不采用未进入 ledger 的比赛名次。本 survey 无 Key Evidence Matrix，未新建。
- **papers_analyzed 对账**：正文不含调研日志。表内 `\|` 会把同一链接再计一次；去掉转义反斜杠后，HEAD 为 140，本轮新增 8 篇，为 148。未归一的原始计数是 186→195，不采用。
- **status**: success

### 2026-11-13 survey-refresh 增量并入 15 篇
- **来源**：[[Papers/2610-SSpace|SSpace]]、[[Papers/2610-WAVE0|WAVE-0]]、[[Papers/2610-CaPtain|CaPtain]]、[[Papers/2611-VLAGradientRouting|VLAGradientRouting]]、[[Papers/2609-SimpleMemVLA|SimpleMemVLA]]、[[Papers/2609-FOCAL-VLA|FOCAL-VLA]]、[[Papers/2610-DiVeR|DiVeR]]、[[Papers/2609-ReactHuman|ReactHuman]]、[[Papers/2609-DEXTERA|DEXTERA]]、[[Papers/2609-WISE|WISE]]、[[Papers/2609-EmbodiedSkills|EmbodiedSkills]]、[[Papers/2609-MINERVA|MINERVA]]、[[Papers/2609-WorldAgen|WorldAgen]]、[[Papers/2609-SyncWorld|SyncWorld]]（full-text / source-checked）；[[Papers/2610-UNITAS|UNITAS]]（full-text / partial）。
- **结构变化**：路线 1 增补三处——VLAGradientRouting 给"保留预训练表征"加条件（Knowledge Insulation 只在分阶段训练加 action token 时与耦合打平），MINERVA 把 TurboVLA 的 task-ID 读数推到 0.54M 参数，CaPtain 把 code-as-policy 从冻结 VLM 推到可训练小模型；局限段增补。路线 3 新增「训练期辅助监督与推理期显式条件化：增益主要在前者」小节（WAVE-0 / FOCAL-VLA / UNITAS / WorldAgen），角色表"训练期表征塑造"行增 UNITAS，动作接口段增补 UNITAS 的 3D 点轨迹接口与 SyncWorld 的上下文校准，局限段增补。路线 4 并入 WISE（想象的增益来自调度）。路线 6 新增候选重排作为第五个介入点（DiVeR / EmbodiedSkills）与一条 Open Problem。路线 7 表新增 DEXTERA 行与配套段落。路线 8 并入 SimpleMemVLA。专题一 A4 并入 SSpace、"一致结论"段增补，A5 并入 ReactHuman，Benchmarks 表新增 ReactHuman 行，Open Problem 4 增补。Datasets 表更新 LIBERO / LIBERO-Plus / RoboTwin 2.0 / RoboCasa365 / RoboMemArena 五行。Key Takeaway 8 / 11 / 13 / 14 增补，Open Problem 4 增补。参考文献新增 15 条；Foundation 一节的 EmbodiedMidtrain 链接改指归档路径。
- **跳过**：[[Papers/2609-ExpActivator|ExpActivator]]——个人 GUI agent 的经验激活，无具身内容，关键词误命中。
- **证据边界**：全部为原文一致性核查，非独立复现，尚未见任一篇的第三方复现。UNITAS 为 partial，只采用 source-verified 行，视频 WAM 的最好 Acc@1cm 按改正后的 Motus+STv2 35.66 记。WAVE-0 真机增益混入示范数量差异；FOCAL-VLA 缺"去掉蒸馏"对照；CaPtain 缺 outcome-only GRPO 对照，critic 证据只有离线量；WISE 缺零成本调度对照、基线预算未报；EmbodiedSkills 的 MT50 区间跨零；WorldAgen 的测试时训练增益与噪声同量级且文内数字多处不一致，只采用其去掉 world modeling 的消融；SyncWorld 骨干与数据未分开；DEXTERA 无仅真机一臂；SimpleMemVLA 的同栈记忆变体按构造偏弱；ReactHuman 单次运行、可达性为几何测量；SSpace 的 SpinBench 读数依赖 oracle 旋转，因果干预只做了一个模型；VLAGradientRouting 单 seed、未测 VL 能力保持；MINERVA 与 π0.5 的对比非同协议、无真机。
- **papers_analyzed 对账**：旧值 126 = 124 可解析 + 1 已归档链接 + 1 历史累加误差；并入后机械值 140（124 + 归档链接改指后可解析的 1 + 新并入 15）。
- **status**: success

### 2026-11-12 survey-refresh 增量并入 8 篇
- **来源**：[[Papers/2609-CommitFlow|CommitFlow]]、[[Papers/2609-VLAScope|VLAScope]]、[[Papers/2609-VLAFeedback|VLA-Feedback]]、[[Papers/2609-MotorMind|MotorMind]]、[[Papers/2610-PhysEvo|PhysEvo]]、[[Papers/2610-AgentGarten|AgentGarten]]、[[Papers/2609-SelfCompVLA|SelfComp-VLA]]（full-text / source-checked）；[[Papers/2610-LongWAM|Long-WAM]]（full-text / partial）。
- **结构变化**：Overview 新增第 10 条（执行期闭环分化为四个介入点）。路线 1 的 Show-Harness 分支增补 MotorMind（参数化 mid-level 动作、VLM 冻结）并重写局限句；路线 2 增 VLA-Feedback 条目与「最后一步去噪作为反馈口」小节，局限段增补；路线 3 新增「WAM 作为 policy 的第二条轴：上下文长度与自回归预训练绑在一起」小节（Long-WAM），「可执行的世界表示」小节增补 AgentGarten，局限段增补；路线 4 局限段补与 VLA-Feedback 的分工；路线 6 新增「执行期闭环的介入点在分化」小节（CommitFlow / VLAScope / SelfComp-VLA）与一条 Open Problem；路线 8 新增「治理代码由 agent 自己改写，直到真机」（PhysEvo），「为什么必须压缩」段补 Long-WAM 的反向读数。Datasets 表增 RoboStress、RoboDojo 两行，RoboTwin 2.0 与 LIBERO-Pro 行更新，演进趋势补一条；Key Takeaway 新增第 14 条；Open Problem 4、9 增补；参考文献增 8 条。
- **跳过**：无。
- **证据边界**：全部为原文一致性核查，非独立复现；库内暂无任一篇的第三方复现。Long-WAM 为 partial，一格数字按 Table 1 改正（95.8 而非 97.8）后采用。CommitFlow 的 RDT / TACO / CAPS 三行基线引自 CAPS 论文而非重跑，笔记里一条由笔记作者推算的增益分解（+12.5 / +13.2）标为 unsupported、未采用。VLAScope 的七种偏移类型均在训练集中出现（闭集），对照方法 SAFE / ActProbe 等库内无笔记、数字为转引。MotorMind 有两处文档口径不一致（240 episodes 对 200 configs、π0.5 checkpoint 未指明）。AgentGarten 的四个附加世界每轮仅 1 个 episode，读数不与噪声区分。PhysEvo 的评分无噪声底。
- **status**: success

### 2026-09-18 survey-refresh 增量并入 24 篇、跳过 1 篇
- **来源**：[[Papers/2606-PanoEnv|PanoEnv]]、[[Papers/2608-CodeAsWorld|CodeAsWorld]]、[[Papers/2608-InstructMove|InstructMove]]、[[Papers/2608-LightNav0|LightNav-0]]、[[Papers/2608-MNISTPro|MNIST-PRO]]、[[Papers/2608-PRACTICE|PRACTICE]]、[[Papers/2608-TrapVLA|TrapVLA]]、[[Papers/2608-UrbanGround|UrbanGround]]、[[Papers/2608-ZeroWAM|Zero-WAM]]、[[Papers/2608-ZimaBlue|ZimaBlue]]、[[Papers/2609-2AM|2AM]]、[[Papers/2609-DroneCATS|DroneCATS]]、[[Papers/2609-H3World|H3-World]]、[[Papers/2609-LatentInterfaceTraining|LIT]]、[[Papers/2609-PhysBrain15|PhysBrain 1.5]]、[[Papers/2609-ProgrammableWM|ProgrammableWM]]、[[Papers/2609-RealTimeExpoFT|Real-Time EXPO-FT]]、[[Papers/2609-SparseResidualWM|SparseResidualWM]]、[[Papers/2609-ZETA|ZETA]]（full-text / source-checked）；[[Papers/2510-VQVLA|VQ-VLA]]、[[Papers/2608-Zeva|Zeva]]、[[Papers/2609-FailBench|FailBench]]、[[Papers/2609-OpenWAM|OpenWAM]]、[[Papers/2609-ShowHarness|Show-Harness]]（full-text / **partial**，仅采用 source-verified 行）。
- **结构变化**：Overview 新增第 9 条（判定者与评测口径本身进入评测范围）。路线 1 新增三处分支——InstructMove 把"基准里的语言是否必需"提到指令跟随之前、Show-Harness 把连续策略整体换成语义动作单元加确定性解释器、以及「接口的排他性与动作词表」（LIT / VQ-VLA / PhysBrain 1.5），局限段相应增补。路线 3 记下 OpenWAM 把设计空间拆成受控变量后三条通行说法的反转、H3-World 一类接口主张共同缺失的下界，新增「可执行的世界表示：把状态与规则搬出像素」小节（CodeAsWorld / ProgrammableWM / SparseResidualWM），局限段补三条方法学限制。路线 4 并入 Real-Time EXPO-FT（延迟与 RL 后训练并非独立两轴），路线 5 并入 ZETA 并重写局限（zero-shot 的定义分歧、动作词表的分裂）。路线 6 威胁表新增 TrapVLA 行与配套分析，Open Problems 增两条（后门审计的度量、成功判定器的可靠性）。路线 7 表新增 ZimaBlue / Zero-WAM 两行并改写一致发现 3（视频小时数与动作小时数买到的不是同一种能力）。路线 8 并入 PRACTICE / Zeva / 2AM 并把 Open question 改写为四种治理粒度缺同一个对照。专题一 A2 并入 PanoEnv，新增 A5「主动感知与长时程探索」（UrbanGround / MNIST-PRO / DroneCATS），Open Problem 3 按获取 / 整合 / 终止三环节重写；专题二 B3 并入 LightNav-0。Benchmarks 表重写 LIBERO-Plus、更新 RoboCasa365，新增 LIBERO-Mem / InstructMove / FailBench / UrbanGround / DroneCATS / MNIST-PRO / PanoEnv 七行，演进趋势新增五条。Key Takeaway 4 / 9 增补、新增第 13 条（零参数或冻结对照能吃掉相当一部分头条增益）；Open Problem 7 / 10 增补、新增第 14 条（零成本对照的缺席已是系统性问题）。参考文献新增 24 条。papers_analyzed 129→112——该字段改按机械口径计（正文唯一 `Papers/` wikilink 数 = 全文唯一 114 减去只在调研日志里作跳过记录的 2607-SafeKeep 与 2608-BDHCQ；对账链 HEAD 正文 88 + 本次 24 = 112），旧值含历次只按题名引用、未建立笔记链接的外部文献。
- **跳过**：[[Papers/2608-BDHCQ|BDHCQ]]——ARC-AGI 网格谜题上的递归 latent 推理（150M 参数、pass@2 29.5%），无本体、无物理空间 grounding，与本 survey 的问题域无交集。
- **证据边界**：全部为原文一致性核查，非独立复现；库内暂无任一篇的第三方复现。五篇 partial 只采用 source-verified 行，Zeva 的 C9（摘要"最多 15%"与正文按任务最高 20 点不一致）被笔记标为 abstract-only，两种口径均未进入正文。本轮有八处"论文自身数据与自身论断不一致"，均带定位写成可证伪读数：FailBench（Table 2 与 Table 8 在全部 14 个子集上系统性不一致，摘要给的 0.60 接触判定上限低于自家 0.608 / 0.652）、Show-Harness（正文叙述与 Figure 6）、OpenWAM（加权与未加权 Avg 两种口径并存；另有两条机制性论断被笔记判为 unsupported，未采用）、Real-Time EXPO-FT（摘要的 10/10 与自家 0.95× 容差带）、PRACTICE（附录 C.2 的 40.0% 与正文 49.7%）、CodeAsWorld（Table 4 的 macro 应为 51.9 而印作 50.9，正文 56.8 与表内 55.4）、VQ-VLA（六处内部不一致）、2AM（摘要对基线的表述与 §4.2）。SparseResidualWM 的另一类问题未写入正文：其仓库 status map 早于 arXiv v1 两周半就把 headline 数字标为 superseded（划分泄漏，N=3/seed 0 下 247 条源 episode 有 62 条同时出现在 train 与 test），这属二手且无法从论文核验的证据，正文只采用该文自陈的 no-op 持平这一条。
- **status**: success

### 2026-09-11 survey-refresh 增量并入 8 篇
- **来源**：[[Papers/2608-StellaVLA|StellaVLA]]、[[Papers/2608-GalaxeaG05|Galaxea G0.5]]、[[Papers/2608-Hydra0|Hydra-0]]、[[Papers/2608-Zetta|Zetta]]、[[Papers/2608-SpatialMemoryAgent|SMA]]（full-text / source-checked）；[[Papers/2608-DreamXPhi|DreamX-Phi]]、[[Papers/2608-DALeWM|DA-LeWM]]、[[Papers/2608-GroundingIsntKnowing|Grounding Isn't Knowing]]（full-text / **partial**，仅采用 source-verified 行）。
- **结构变化**：Overview 新增第 8 条（接口成为独立于模型能力的竞争维度）；路线 1 milestone 表增 G0.5 行，正文新增两组对照（StellaVLA 的"语言只在训练期存在"、G0.5 的单条自回归流 vs 编码器加动作专家）并重写局限段；路线 3 角色表 Planner 行补 decision-metric alignment 这一条独立性质，新增「跨本体的接口之争」小节（Hydra-0 / DreamX-Phi，含五种互不兼容动作接口的分歧记录）与「Planner 角色的第二个必要条件」小节（DA-LeWM），局限段相应增补；路线 6 Runtime 执行鲁棒性并入 Zetta 并补一条 Open Problem（runtime 谓词的去特权化），路线 8 Open question 增记第二种接管粒度；专题一 A2 并入 SMA 作范式外对照并修正核心发现的对照面，A4 并入 Grounding Isn't Knowing 并把"显式空间信息远优于猜"由无条件结论限定为"给不给"与"精确到哪一层"两问，Open Problem 4 补机制分析工具与其对照设计门槛。Benchmarks 表更新 LIBERO / LIBERO-Plus / RoboTwin 2.0 / SIMPLER 四行，新增 LIBERO-Pro / VLA-Arena / BEHAVIOR Challenge / WorldArena / LeWM 规划四件套五行，演进趋势新增两条（同名基准多套聚合口径、与基准无关的报告方式失真）；专题一 Benchmarks 表新增 What's Up 与空间 VQA 组合两行。Key Takeaway 4 / 6 / 11 增补、新增第 12 条（AR 单流架构不再是唯一配方）；Open Problem 4 / 6 / 7 / 11 增补、新增第 13 条（可规划性缺可部署诊断）。参考文献新增 8 条并新建「表征与机制分析 Papers」小节。papers_analyzed 121→129。
- **跳过**：无。
- **证据边界**：全部为原文一致性核查，非独立复现；库内暂无任一篇的第三方复现。G0.5 的"零样本指令跟随超过 post-trained π0.5"被笔记判为 contradicted（自家 Fig 10 中 π0.5 在 50H post-training 下 68.8% 高于 G0.5 零样本 65.6%），本 survey 不采用其原表述。DreamX-Phi 为 partial，其"WA1.0 与 WA2.0 不可比"是库内推断（笔记标 `unsupported`），只作引用口径建议记录，未写成论文结论；该文自陈无任何匹配消融，故其接口优势只有整机排名支撑。DA-LeWM 为 partial，Table 5 对照为已发表数字而非同预算复跑，其两个诊断均解释不了主要增益，本 survey 采用的是切分与内部对照纪律而非 43.4pp 这个数。Hydra-0 的 headline EPE 降幅混淆了动作表示、backbone 更换与蒸馏三项，正文只采用受控对照列，并记下 gripper EPE 系统性偏向条件复制。Zetta 无 ablation 章节、无 budget-matched 对照，其 critic 读取 simulator 官方谓词。SMA 主表非 selection-matched（每个 SMA 数字取 10 次 pass 的 best checkpoint），deployment split 最大的两个 benchmark 在附录且有基线反超。Grounding Isn't Knowing 的三个模型中两个的 relation baseline 贴近 four-way chance，实际承重的只有 Qwen2.5-VL-7B 且贴近天花板；全文未报显著性，缺形状匹配、位置平移的对照。
- **status**: success

### 2026-09-07 survey-refresh 增量并入 8 篇
- **来源**：[[Papers/2608-CofactVLA|CofactVLA]]、[[Papers/2608-MobileWAM|MobileWAM]]、[[Papers/2608-HyMeS|HyMeS]]、[[Papers/2608-JEPAWAM|JEPA-WAM]]、[[Papers/2608-WorldSimProbe|WorldSimProbe]]、[[Papers/2608-WorldTokens|World Tokens]]、[[Papers/2606-PointWorld|PointWorld]]（均为 full-text / source-checked）；[[Papers/2608-InContextVLA|In-Context VLA]]（full-text / **partial**，仅采用 source-verified 行）。
- **结构变化**：路线 1 新增两条分支（CofactVLA 的第二种失效定位、In-Context VLA 的"注入而非生成"）；路线 3 角色表由四角色扩为五角色（新增"训练期表征塑造（推理期删除）"，Planner 行并入 PointWorld），新增「训练期消费、推理期删除」小节（World Tokens / JEPA-WAM / MobileWAM）、Planner 小节增补 PointWorld、评测层新增 WorldSimProbe 小节并把 WorldExam 的 contact 失效由"同一处失效"改记为"同一环节、方向争议"，局限段相应重写；路线 8 并入 HyMeS 并重写 Open question（"中间形态尚无工作"已被占位，空白转移到符号策略的获取端）；专题一 A1 补入 In-Context VLA 反向对照并修正优劣势段；专题二 B3 并入 MobileWAM 并记下与 ABot-M0.5 的软/硬解耦分歧；Benchmarks 表更新 LIBERO-Plus 行（SOTA 与"扰动均为 appearance 级"的口径修正）、新增 WorldSimProbe / RoboMemArena / SIMPLER 三行、专题二 ManiSkill-HAB 行补口径注记、演进趋势新增两条；Overview 新增第 7 条；Key Takeaway 4 改写、9 补竞争解释、新增第 11 条；Open Problem 4 / 6 / 7 / 11 增补。papers_analyzed 113→121。
- **跳过**：无。
- **证据边界**：全部为原文一致性核查，非独立复现；库内暂无任一篇的第三方复现。In-Context VLA 为 partial，其 C20（"去 tool loop 退回 BC 水平"）已被笔记判为 contradicted、C21（backbone 90.4 与既有 OpenVLA-OFT 记录的 95.3 之差）为 not-checkable，两者均未进入本 survey 的任何结论。JEPA-WAM 的 Language 列 68.2 系笔记对 Table 2 的逐列读数，论文正文未讨论该列，已在正文标注出处。MobileWAM 的 Table 3–6 参照点 58.2 在两张表里被分别标为含/不含 Mobile MoE，CoF 的归因因此有两种读法，正文已记。CofactVLA 的评测预算偏低（LIBERO 每 suite 10 episodes、LIBERO-Plus 每任务 1 episode、无 seed 与误差棒），其 backdoor-path 假设全程未经验检验。WorldSimProbe 的六个被测模型全为开源 ACWM，下游实验只在单个 RoboTwin task 上完成。HyMeS 的 PrediMem 对照是在其自定 12 任务协议上重评，与 PrediMem 发表的 26 任务口径不可比；记忆策略由闭源 coding agent 产出。PointWorld 主指标为 ℓ2 flow error 而非任务成功率。World Tokens 无代码，JEPA-WAM 代码标 "Coming soon"。
- **status**: success

### 2026-08-05 survey-refresh 增量并入 2 篇
- **来源**：[[Papers/2608-VLAProprioception|VLAProprioception]]（full-text / source-checked）、[[Papers/2608-WorldExam|WorldExam]]（full-text / source-checked）。
- **结构变化**：路线 1 新增「proprioceptive state 的接口」分支（三条设计轴表 + slot-matched 对照）；路线 3 新增「评测层：把'指令写明的'与'必须自行推断的'分开」分支，局限段补记视觉观感与控制/反应能力解耦；路线 8 补入"为什么必须压缩"的外部证据与 crossover 量级参考；Overview 新增第 6 条（归因方式本身成为研究对象）；Benchmarks 表新增 WorldExam 行、RoboCasa365 行补子集口径注记、演进趋势新增一条；Key Takeaway 4 增补跨范式解耦与 contact 收敛证据；Open Problem 7 增补，Open Problem 11 补入 slot-matched 对照模板。papers_analyzed 111→113。未刷新配图（本 survey 无既有配图，本轮为既有章节内新增分支而非分类框架重构）。
- **跳过**：无。
- **证据边界**：两篇均为 full-text / source-checked，Evidence Ledger 全部 source-verified，仅表示原文一致性已核查，不等于独立复现。VLAProprioception 多数对比单 seed、无真机、state 纯 kinematic（无 force / tactile），16 维 state 含 world-frame mobile-base 位姿，"proprioception 有用"与"全局定位有用"未被去除 base pose 的消融分开；state prompt 因构造上只支持当前帧被排除在全部历史实验之外；joint-angle 坐标系下 K=8 时两条路由收敛到噪声带内。WorldExam 的接口范式与模型档次共线（dynamic track 上 action-driven 仅两个本地模型、language-driven 7 个全为 API backend），范式内方差大于范式间，四个反应类任务的 checklist 未经人工审核（人工只筛初始图），judge 只看 10 帧且"无法核实记为不满足"，reactivity 层实际只有 9 个模型、每 case 只生成一次，数据与工具包尚未发布。
- **status**: success

### 2026-08-04 survey-refresh 增量并入 4 篇、跳过 1 篇
- **来源**：[[Papers/2607-STWAM|ST-WAM]]（full-text / partial）、[[Papers/2607-N0VTLA|N0-VTLA]]（full-text / source-checked）、[[Papers/2607-N0TWAM|N0-TWAM]]（full-text / source-checked）、[[Papers/2608-GSRParaVLA|GSR / ParaVLA]]（full-text / partial）。
- **结构变化**：新增路线 9「触觉进入 VLA：预测式 vs 反应式」，并把两篇姊妹作的相反消融结论记为**争议**而非共识；路线 1 新增「语言鲁棒性：从数据覆盖问题重述为信息路由问题」分支，并用 ParaVLA 补上 TurboVLA 缺失的改写泛化数据点；路线 3 policy 角色新增 ST-WAM 与"被预测的未来该用什么表示"子问题，局限段增补"新增预测通道归因不清"；Overview 新增第 5 条范式演进；Benchmarks 表新增 LIBERO-Para / LIBERO-Plus / UniVTAC 三行并改写 LIBERO 行注记与演进趋势；Key Takeaway 8 增补、新增 9-10；Open Problem 7 与 10 增补，新增「归因与评测基础设施挑战」小节（11-12）。papers_analyzed 107→111。未刷新配图（本 survey 无既有配图，且本轮为新增分支而非分类框架重构）。
- **跳过 1 篇**：[[Papers/2607-SafeKeep|SafeKeep]] —— LLM agent 的 tool specification（JSON schema）安全研究，tags 为 `[LLM, instruction-following]`，无任何具身内容，属 keyword 误报；与路线 6 的 VLA 物理安全不同域，硬并入会污染 threat taxonomy。处理方式与 2026-07-21 跳过 ProceduralMemoryAFTER / ContextFailsFirst 一致。
- **证据边界**：ST-WAM 为 partial 核查，其"joint V-L 编码使措辞/外观与任务语义纠缠"的机制断言标 `unsupported`（全文无纠缠度量），只引用消融数字与负结果；其 LIBERO-Plus baseline 系引用他文未重跑，扰动全为 appearance 级。N0-VTLA / N0-TWAM 出自同一团队，NeoData / NeoSim / NeoReal / NeoForce 均来自公司网页报告不可独立核查，仅 UniVTAC 为第三方公开基准；N0-TWAM 真机 20 trials/task（自陈 SE 达 ±11%），N0-VTLA 无 trial 数、seed 与方差，无同 checkpoint 触觉关断对照。GSR 为 partial 核查，其 C32（无 GSR 绑错语义的 failure-case 分析）标 `unsupported`，正文未采用；全部仿真证据来自 LIBERO-Goal 10 任务共享场景，附录声明的 McNemar 与 bootstrap CI 全文未给出任何数值，单 seed，故 π0.5 的 +1.99 点不可读作显著。以上均为库内单篇证据，无独立复现。
- **status**: success

### 2026-08-02 survey-refresh 增量并入 3 篇
- **来源**：[[Papers/2607-TurboVLA|TurboVLA]]（full-text / partial）、[[Papers/2607-PhiZero|Phi-Zero]]（full-text / source-checked）、[[Papers/2607-WorldActionPlanner|WAP]]（full-text / source-checked）。
- **结构变化**：路线 3 的角色分化从三种扩为四种，新增 planner / 搜索基底（WAP）与"表示层与物理保真度"讨论（Phi-Zero）；路线 1 新增"效率端的反向证据"分支（TurboVLA）；Key Takeaway 4 改写并新增 Takeaway 8（评测鉴别力）；Open Problem 4 增补反向证据、Open Problem 7 由"覆盖率"扩为"覆盖率与鉴别力"；Benchmarks 表 LIBERO 行补语言鉴别力注记并新增 Physics-IQ / IntPhys2 行。
- **证据边界**：TurboVLA 无任何 OOD / 指令改写评测，其结论只在闭集任务分布内成立，且 LIBERO 语言鉴别力问题正来自它自己的 ablation；WAP 全仿真、使用 URDF 与相机标定等特权信息且硬编码抓放原语，"72 vs 0" 不可读作 world model 单独贡献（仅 Table 9 隔离）；Phi-Zero 缺同数据同算力、仅移除中间表示的对照，21.2→41.2 混淆表示/数据/训练三变量。
- **status**: success

### 2026-07-30 survey-refresh 增量并入 1 篇
- **来源**：[[Papers/2607-HiFiUMI|HiFi-UMI]]（full-text，11/11 evidence-ledger claims source-verified）。
- **结构变化**：路线 7 新增高保真 UMI 分支与 HiFi-UMI-2K dataset；将既有“human/手持视频 + curation”结论细化为“curation + 表示一致性 + capture fidelity”，并把 UMI 的适用边界从 pre-training 推进到 target-task post-training。
- **证据边界**：三 backbone aggregate parity 来自 3,200 UMI vs ~300 teleoperation trajectories，非 sample-matched；四项 fidelity 因素联合实现但未做逐项 controlled degradation。“zero-robot post-training”不等于 base model 历史无 robot data，也不等于无需 real-robot evaluation。
- **status**: success

### 2026-07-21 survey-refresh 增量并入 19 篇
- **来源**: 2026-06/07 消化的 backlog 23 篇，相关性检查后并入 19 篇：world model 角色分化 6 篇（FlowWAM / ABot-M0.5 / RynnWorld-4D / RynnWorld-Teleop / GigaWorld-1 / BadWAM）、VLA foundation & finetuning 5 篇（Xiaomi-Robotics-1 / Anchor-Align / LoRA-VLA / Act2Answer / VLA Survey）、数据引擎 2 篇（EgoSteer / Do as I Do）、memory 2 篇（LaMem-VLA / ABot-AgentOS）、RL/agent 3 篇（RobustExec / REAL / BRAID）、导航 1 篇（ABot-N1）。
- **结构变化**: 新增路线 7（Human Video / 数据引擎）与路线 8（Memory 机制）；路线 3 重构为"world model 三角色分化"（policy / 数据引擎 / evaluator）并撤销"与 VLA 结合仍 unclear"的旧结论；路线 1 增加 data scaling 与"表征侵蚀-修复"证据链；路线 6 威胁表新增 World-Action Drift；Key Takeaways 3/4/5/6 更新、新增 7；Datasets 表新增 RoboCasa365 / WMBench / REAL-Bench，RoboTwin 2.0 SOTA 更新为 ABot-M0.5 94.1%。
- **跳过 4 篇**: AmbiBench、PIRA-Bench（纯 mobile GUI agent benchmark）；ProceduralMemoryAFTER、ContextFailsFirst（纯 LLM agent 基建）。
- **status**: success

### 2026-07-20 合并两份子 survey（survey 整合）
- **动因**: Supervisor 指示同方向 survey 合并。Embodied-Reasoning-Survey（2026-03-30，18 篇）与 LanguageConditioned-MobileManipulation-Survey（2026-04-02，24 篇）并入为专题一/专题二章节；两者与本 survey 论文重叠极少（DM0/MTU3D/π0.5 等数篇），papers_analyzed 45→84。
- **保留原则**: 专题章节自包含（各带 benchmarks 与 open problems），路线结构与关键数字全保留，压缩了论据展开。原始调研日志附后。
- **原 Embodied-Reasoning-Survey 日志**（2026-03-30）: vault 8 篇 + 新 digest 10 篇（ECoT, Embodied-R1, Lumo-1, Thinker, FoMER, Robot-R1, Embodied-R, SpatialVLM, VLASER, EmbodiedBench）；10 条 WebSearch query；无获取失败。
- **原 LCMM-Survey 日志**（2026-04-02）: vault 14 篇 + 新 digest 10 篇（TidyBot, HomeRobot, BUMBLE, DovSG, MoManipVLA, AnywhereVLA, EchoVLA, WholeBodyVLA, UniPlan, SG-VLA）；无获取失败。
- **status**: success

### 2026-04-28 初版

- **调研日期**: 2026-04-28
- **论文统计**: vault 已有 8 篇直接相关（VLA/manipulation/navigation），外部搜索补充 20+ 篇核心工作
- **核心发现**: VLA Foundation Model 成为主流范式；Diffusion Policy 解决 multimodal action generation；VLM→VLA 需要 data alignment；安全与可靠性开始系统性关注
- **未能获取**: RT-2、RT-X、OpenVLA、Diffusion Policy 全文（WebFetch arxiv.org 受限），仅基于 abstract 和搜索结果整理
- **status**: success
