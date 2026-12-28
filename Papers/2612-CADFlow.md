---
title: "CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows"
authors: ["Yuchi Wang", "Xinyu Fang", "Rongyao Fang", "Tiancheng Gu", "Weihao Yu", "Xilin Wei", "Yizhou Wang", "Dayiheng Liu", "Hongsheng Li", "Shuai Bai"]
institute: ["MMLab, CUHK", "Alibaba Token Foundry", "Zhejiang University", "University of Sydney", "Chinese University of Hong Kong", "Fudan University"]
date_publish: "2026-12-24"
venue: "arXiv"
tags: [computer-use, spatial-reasoning, task-planning]
url: "https://arxiv.org/abs/2612.41332v1"
arxiv_id: "2612.41332"
doi: "10.48550/arXiv.2612.41332"
cite_key: wang2026cadflow
code: "https://github.com/wangyuchi369/CADFlow_Bench"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-28"
---

## Summary

CADFlow 将专业 CAD 生产力任务设计成多阶段耦合的工程委托，在 FreeCAD/KiCad 原生项目中考察理解、编辑、装配和交付，并以程序检查结合独立 judge agent 对功能、工程及视觉三个维度分开评分。12 个模型在 130 个任务上最高总分为 71.93/100；给定有效中间项目的 continuation 实验改善部分任务的下游评分，但不意味着智能体已经学习了可持续复用的经验。该 benchmark 对主动验收、GUI 与原生 API 的可操作性边界及长程任务失败归因特别有参考价值。

## Problem & Motivation

专业 CAD 不只是生成一个外观看似正确的三维零件：上游坐标、尺寸和部件设计会限制下游装配、运动、制造服务及最终文件的稳定性。现有孤立操作、纯几何相似性或简单坐标控制的评测难以刻画这种工程流程的跨阶段依赖；最终截图也不一定显示内部干涉、参数更新后失效或漏交文件。作者希望用可查询的原生项目状态和多维度交付物评测构建一个接近实际工程要求的 productivity benchmark。

## Method

### 1. 工程委托构造（§3.1–3.3; Appendix A）

- 用任务说明及异质附件（现有 CAD 工程、工程图、技术规格、材料表及组件库等）定义输入；隐藏评测 checklist，仅向被测 agent 提供任务和附件。输出必须包括原生工程和指定的辅助交付文件，而非仅输出代码或截图。
- 组合设计矩阵对应用领域、语言、说明格式、操作类型和附件类型采样；MLLM 拒绝缺少先决材料或组合不合理的配置。围绕核心工程改动 δ 形成工序因果链，要求前一阶段设计约束后续阶段。MLLM 草拟任务与 checklist，再由其他模型和领域专家核验、修订，避免绕开工序的捷径。附件相当一部分为作者收集或生成的工程上下文，不能将全部任务理解成真实客户工单。
- 130 个任务覆盖 5 个领域、22 个子领域：机械与产品 63、建筑与室内 28、土木 14、工厂设施布局 13、电路与 PCB 12；中英文各 65，FreeCAD 118、KiCad 12。119 个任务有附件，其中 43 个有现有 native project。
- 共 5,173 项隐藏验收点：功能 3,867（归并为 1,085 个合取 functional unit）、工程 638、视觉 668；340 项程序检查、4,833 项 judge agent 检查。清单要求有公开任务信息中的文字/附件依据、证据类型、重要性权重和 criticality；作者声称无隐藏需求，不能替代外部盲审。

### 2. 原生 CAD 执行与交互式验证（§4.1–4.2; App. B）

统一 Linux、FreeCAD v1.1.3 / KiCad 9。生成端通过 MCP 与软件内部 Python 查看对象树、约束、参数，执行几何操作、渲染视图和导出；前置指导一致，私有评测器隔离。12 个模型用最高 reasoning effort，生成上限 12 小时、500 turns；GPT-6 Astra / GPT-6.1 Sol 使用 Codex CLI，其余十个使用 Claude Code。并非所有模型采用同一个 harness。

评测先检查交付文件可读性及清单中确定性数值/状态，再由 GPT-6 Astra judge 在独立 workspace 使用原生几何/电路查询，必要时复制工程进行参数调整和替代装配状态测试，不改原提交；judge 预算 6 小时、300 turns。缺少或不可读 native 项目记零。评测端有私有清单而生成端没有，且使用固定的强模型，不能直接以此证明自评估可行性或低成本验证。

### 3. 多维度评分（§4.3; App. A.3）

- Fun. 为二值验收，只有 functional unit 内部所有条件成立才能获得该 unit 信用；不同单元间加权合计。Eng.、Vis. 将 0–3 的分级 rubric 按权重汇总至 100 分。
- critical 功能点未满足或 critical 质量项低于 2，会将相应维度的分数上限设为 60。总分对每个任务先乘法聚合 `F/100 × (E+V)/2`，再等权平均任务，避免设计好看但不能工作也拿高分。这个数值是 rubric score，不是二值任务成功率，不应该与 OSWorld 等成功率直接比较。

## Key Results

### 主结果（§5.1–5.2, Table 1; App. B.1）

| 模型 | Overall | Fun. | Eng. | Vis. | Turns | Tokens (M) | Tool calls |
|:--|--:|--:|--:|--:|--:|--:|--:|
| GPT-6 Astra | 71.93 | 94.42 | 77.52 | 74.47 | 88.4 | 9.12 | 99.4 |
| GPT-6.1 Sol | 69.22 | 91.77 | 76.91 | 72.54 | 101.5 | 11.04 | 114.7 |
| Claude Opus 5.5 | 66.11 | 86.10 | 75.05 | 74.63 | 163.6 | 44.37 | 193.4 |
| Claude Fable 5.1 | 52.42 | 74.96 | 68.03 | 70.78 | 76.6 | 8.64 | 105.2 |
| Qwen3.8-Max | 25.67 | 43.32 | 53.67 | 62.03 | 117.5 | 12.66 | 134.5 |
| Seed2.1 Pro | 11.67 | 24.61 | 40.58 | 48.67 | 245.5 | 24.58 | 278.1 |

12 模型中 8 个 Overall 低于 50，资源更多也不保证更高分。例如 Opus 5.5 报告约 44.37M token 而 Astra 约 9.12M，DeepSeek-V4.1-Flash 的工具调用均值为 318.2、总分 37.60。token 含 API 报告中的 uncached input、cache-read/cache-write、visible output、reasoning，不是仅输出 token；不同供应商计量和缓存价格不同，不能直接将这些比值解释为相同货币成本或严格等算力比较。生成与独立评分消耗是两部分，Table 1 的资源只统计生成阶段。

跨模型等权汇总 functional-unit pass rate（Fig. 3b）：Geometry & Layout 80.7%，Design Adjustments 69.1%，Assembly & Connections 59.7%，Project Files & Exports 55.3%，Manufacturing & Maintenance 50.3%。不同类别不是随机控制难度的对照，不应将差距归因于单一能力瓶颈；但同一 benchmark 内提示基本几何生成并不意味着专业流程能完成。

### 工程功能与外观不能相互替代（Appendix C.3, Table 5 / Fig. 9; §5.3.3, Fig. 4; App. D.3）

同一交付物上加权功能分和平均设计质量正相关，论文报告的相关系数 ρ=0.651；仍有 38 个交付物设计质量 `(E+V)/2 ≥ 75` 而 `F < 60`，另有 13 个 `F ≥ 90` 但设计质量 `< 60`。这是同一多维评测器对交付物的分数分歧，不是用独立截图 judge 与真实执行对照测出的误判率。设计质量是工程与视觉的均分，并非仅视觉。一个案例中完整装配外观合理、排水出口存在但被地形实体堵塞；judge 在工作副本切换实体可见性并用 native point-in-solid 检查证实堵塞。该案例支持主动检查 hidden state 的方向，而非证明任意 CAD 软件的可视信息都不足。

替代聚合（算术均分、几何均分、最小分、Fun. 单项）在 12 个模型上保持同一排序；与专家 holistic 的 Pearson r 是默认 .743、替代 .712–.737，支持默认 score 的合理性但差异小且未给显著性检验。不同聚合下绝对分差异很大（Qwen3.8-Max 默认 25.67，算术均分 53.01），横向比较必须沿用同一口径。

### Workflow continuation / 接口消融（§5.3.2, Table 2; Appendix C.6, Table 8）

在 20 个 FreeCAD 任务（机械 12、建筑 4、土木 2、设施 2，中英文各 10）上，以相同下游清单评分比较：

| 模型 | Full workflow baseline | Continuation | CadQuery-only | GUI-only |
|:--|--:|--:|--:|--:|
| GPT-6.1 Sol | 68.41 | 69.94 | 51.80 | 42.98 |
| Qwen3.8-Max | 26.32 | 34.80 | 17.76 | 12.13 |

Continuation 直接获得由 GPT-6 Astra 生成并经验证的中间 FCStd 项目；原始 baseline 从原输入完成全工序，而两者只针对同一下游验收项评分，上游已完成的工作不直接计分。差值 (+1.53、+8.48) 表明给更好的起始工程状态、少做上游工作，有利于下游执行。论文将其解释为上游误差向下游累积；但实验本身同时改变了起始状态与待完成工作量，未独立控制误差源和省掉的探索量。它没有将同一智能体的轨迹经验交给新 episode，也没有比较同一初始状态从历史经验学习与从头开始。因此既不是同题 fresh retry 习得收益，也不是跨任务技能保留/迁移证据，更不能直接把强模型提供的干净项目当成弱模型自身的自演化。

CadQuery-only 是独立脚本+导入静态 BREP，缺少 native FreeCAD 参数特征/文档树控制；GUI-only 是截图和鼠标键盘，不可使用 MCP/Python，主接口同时有 native MCP/Python。结果说明工具可供性与任务要求匹配重要；不能简单宣称 GUI 泛化能力比 API 差，也不能证明单独 MCP 引起全部增益。比较同一两模型、同任务、同下游评分，但可操作能力并不等价，且只含 FreeCAD 子集。

### Evaluator reliability、重复执行与 harness（§5.3.3, Table 3; App. B.2, C.4–5, Tables 6–7 / Fig. 10）

- 100 个分层、score-blind 的 model–assignment 交付物均由 10 位 CAD 专家独立评估；模型身份与 automated score 对专家隐藏。Human–human / evaluator–expert Pearson r：holistic .92 / .74；Fun. .84 / .79，Eng. .69 / .73，Vis. .59 / .57。相关不是完全一致或严格误判率；质量维度的可靠性仍有限。
- 同一清单及 native inspection 环境换三个 judge backbone（Astra、Opus、Carbon），12 模型整体排序一致。Astra judge 在 20 个固定交付物上清洁 workspace 重跑三次，平均两两 Spearman .97、平均总分绝对差 1.35。没有用相同样本比较截图-only 评分，也不证明没有 judge family bias 或逐条验收无误。
- Astra 与 Kimi 分别在 20 个任务上从头跑三次，三次的 aggregate overall 均值 / range 为 72.75 / 2.35 和 44.62 / 1.94（Table 6）。这比模型间分差小，但仅报告汇总分数的变化；即使整体均值稳定，同一任务可能多次成功/失败转换，不能作为能力保留（retention）证据。
- 在全部 130 任务上给 Astra / Opus 5.5 交换 Codex 与 Claude Code harness，固定 native tools、guidance、12h/500turn。Astra Codex 71.93、Claude Code 70.85；Opus Codex 65.24、Claude Code 66.11。观测差异约 1 分，不代表所有模型或工具框架对 performance 都只影响 1 分；两模型的主排序对该替换保持。

## Evidence Ledger

本稿依据 arXiv v1 完整 25 页论文归纳。证据摘录均为作者报告的中文归纳或数值，不是独立复现。独立核查者于 2026-12-28 对照 v1 完整论文核实 13/13 项（DOI 为 arXiv 页面列出的待注册标识）。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 130 项、5 域、22 子域、65/65 英中、118 FreeCAD/12 KiCad、119 有附件、43 原生项目；5173 项分 3867/638/668，1085 functional units，340 programmatic + 4833 agent | dataset | Appendix A.1 pp.13–14 Fig. 5 | 数据组成原文统计，5 个域 63/28/14/13/12 | source-verified |
| C2 | 任务组合采样、专家修改 brief 和 checklist，测试时隐藏清单；输出原生项目及附属交付物 | mechanism / scope | §3.1–3.3 pp.3–5; App. A.2–3 pp.14–15 | 工序约束与多源附件；人机共同构造 | source-verified |
| C3 | 生成 MCP+Python，软件 v1.1.3/9，12h/500 turns；独立 Astra judge 6h/300 turns；提交副本进行几何或状态探测 | mechanism / compute | §4.1–4.2 pp.5–6; App. B.1–2 p.16 | programmatic admission，工作副本验证 | source-verified |
| C4 | Fun. unit 内合取，Eng./Vis. 0–3，critical cap 60；任务级乘法后平均 | evaluation | §4.3 p.6; App. A.3 p.15 | F/100 × (E+V)/2 | source-verified |
| C5 | 12 模型中 8 个总分<50，Astra 71.93；Table 1 六模型的各维度与资源；DeepSeek 37.60/318.2 calls；统计仅生成且不同 provider token 口径 | results / comparability | Table 1 p.7; App. B.1 p.16 | Astra 94.42/77.52/74.47，Opus 66.11/44.37M | source-verified |
| C6 | 五类功能单元 pass rate 为 80.7/69.1/59.7/55.3/50.3 | results | Fig. 3b p.8 | 模型内均值后跨模型平均 | source-verified |
| C7 | 同件成品 38 个 D≥75、F<60，另 13 个 F≥90、D<60；ρ=.651。排水出口外观合理却被实体阻堵 | results / failure | App. C.3 p.19 Fig. 9; App. D.3 p.24 Fig. 13 | D=(E+V)/2；3 个原生检测点确认堵塞 | source-verified |
| C8 | 四替代聚合与默认排序一致；专家 holistic 相关默认 .743、替代 .712–.737；Qwen 25.67 vs 53.01 | evidence quality | App. C.3 Table 5 pp.18–19 | 比较 12 模型排序和同一批专家评分 | source-verified |
| C9 | 20 个 FreeCAD 同下游评分：Sol baseline 68.41→69.94，Qwen 26.32→34.80；中间项目由强模型生成，非同起点轨迹经验复用 | comparison / boundary | Table 2 p.8; App. C.6 p.21 Table 8 | 上游不直接记分，但输入、需完成的工作改变 | source-verified |
| C10 | 相同 subset 下 CadQuery 51.80/17.76，GUI 42.98/12.13；CadQuery 静态 BREP，GUI 无 MCP/Python | comparison / tools | Table 2 p.8; App. C.6 p.21 | 与 native MCP+Python 评分仍一致，但功能可供性不同 | source-verified |
| C11 | 100 交付物、10 专家，human–human vs evaluator–expert holistic .92/.74、Fun .84/.79、Eng .69/.73、Vis .59/.57；judge 重跑20个三次 ρ=.97，平均差1.35；换三个 judge 整体排序一致 | verification / reliability | Table 3 p.8; §5.3.3 p.9; App. B.2 p.16; App. C.4 p.20, Fig.10 p.19 | 专家评分与模型身份/自动分盲；基于原生查询 | source-verified |
| C12 | Astra/Kimi 在20题三次从头生成 aggregate 72.75/2.35、44.62/1.94；Astra与Opus交换 harness 四分 71.93/70.85/65.24/66.11，不是同题能力保持证明 | comparison / stability | App. C.5 p.20 Tables 6–7 | 只报告汇总 range；两模型、全130任务 swap harness | source-verified |
| C13 | 论文第一页链接项目网站、代码及数据集；不等同于本次成功运行代码、下载/授权检查 | artifact / scope | p.1 PDF 链接 | GitHub wangyuchi369/CADFlow_Bench；HF YuchiWang/CADFlow_Bench | source-verified |

## Strengths & Weaknesses

**Strengths.** 可编辑 native 项目的构造、状态与输出证据比单张图片更可操作；功能、工程和视觉维度的分离及合取规则能阻止仅满足简单先决条件就获得完整功能信用。作者提供了中途接手、API/GUI 对照、交叉 judge/harness 和人类评分相关性，有利于区分评测器和执行系统的局部因素；与交互式任务验收的共同点是主动访问提交的实际状态，而不是依赖操作记录判断任务完成。

**Weaknesses.** 1) 340/5173 约 6.6% 的验收点分配给确定性程序，其余仍依赖 GPT-6 Astra judge 的多步测量与推理。昂贵强模型及最高 6 小时评测预算不能代表在线廉价 reward；没有明确实验隔离 screenshot-only、judge tools、program checks 三者各自贡献。2) 模型与原生 CAD API 可供性、脚本生产力纠缠；GUI-only 不是可等价执行的同一工具集合，因此 Table 2 是实际接口条件下的能力对比而非控制所有能力的因果比较。3) 给强模型制作的中间文件改变了起始任务状态，是用额外工作换下游便利，而非将行动经验以可复用形式交给原模型。不存在相同起点、相同预算、有无历史 skill 的独立对照。4) 组件分数和专家相关性不等价于真实生产安全或实际制造完成；也没有明确资金意义上的成本归一。5) 三次运行 aggregate range 过于粗粒；要研究工作的长期可靠性，应报告任务级 pass→fail、fail→pass、原有成功任务的 retention 以及不改变起点和预算的留出变体测试。

## Mind Map

```mermaid
mindmap
  root((CADFlow))
    Problem
      Multi-stage engineering workflow
      Hidden physical and editable state
      Functional versus visual quality
    Method
      Expert-refined coupled assignments
      Native CAD with MCP and Python
      Program checks plus judge inspection
      Functional units and multiplicative scoring
    Results
      12-model evaluation across 130 tasks
      Continuation from validated project
      GUI and API interface comparison
      Human agreement and aggregate repeatability
```

## Notes

- **CUA 定位**：desktop / 专业 app 多阶段 workflow / hybrid GUI+API 主环境，GUI-only 为原生桌面软件对照；主要归入 evaluation-verifier，证据为直接 GUI-only benchmark 对照与 hybrid native workflow。评测器是程序检查和主动 judge；非纯视觉通用 GUI 操作 benchmark，不能合并成 OSWorld 的 SR。
- **任务验收**：先验验收清单和可主动测量的状态非常适合研究任务验证，不应直接把强 judge 评分作为弱执行 agent 自我监督的证据。若要验证“验证比求解容易”的命题，应同一模型、同一预算口径比较独立验收正确性与求解成功率；CADFlow 中 judge 拥有额外私有信息及不同任务，不能直接等量比较二者。
- **自演化评测**：Continuation 是同题起点更换的实验；测试时把某一干净 CAD 文件交给 agent，与从同一历史轨迹提炼技能后在新任务里迁移是两类问题。要复用类似任务框架，需预注册历史技能与 artifact checkpoint 不混淆，按逐任务行为稳定性、真实状态验收与 held-out 复用分开验证。
- Artifact refs：paper p.1 [project](https://cadflowbench.github.io/)、[code](https://github.com/wangyuchi369/CADFlow_Bench)、[benchmark](https://huggingface.co/datasets/YuchiWang/CADFlow_Bench)。这些是论文提供的链接，本次未运行仓库或核验许可。
