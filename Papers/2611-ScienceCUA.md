---
title: "ScienceCUA: Resource-to-Skill Construction and Execution-Guided Skill Evolution for Scientific Computer Use Agents"
authors: [Daiqiang Li, Jingyi Peng, Rui Hu, Jia Li, Xuyang Liu, Guanren Qiao, Yujia Xiang, Qiuzhuang Sun, Zhiping Xu, Mingrui Luo]
institute: [DeepAutonomy Technology Co. Ltd., Peking University, Tsinghua University, The Hong Kong Polytechnic University, Singapore Management University]
date_publish: 2026-11-02
venue: arXiv
tags: [computer-use, gui-agent, task-planning]
url: "https://arxiv.org/abs/2611.03238"
arxiv_id: "2611.03238"
doi: ""
cite_key: li2026sciencecua
code: "https://github.com/HSZD-Team/ScienceCUA"
rating: 3
content_scope: full-text
verification_status: source-checked
date_added: "2026-11-13"
repo_analyzed: "4000ff1 2026-11-20"
---
## Summary
ScienceCUA 把科学软件的 PDF/HTML 文档拆成两类外部知识：按任务组织的 Skills（操作流程）和跨任务共享、按需查询的 References（命令、语法、参数约束），再用 108 道与测试集不重叠的 evolution 任务，基于失败历史引导的探索和回查原文档的知识补充来修订知识库，每个候选都要在 fresh session 中独立验证后才进入候选池。在审计修复后的 ScienceBoard-Verified（168 题、6 个应用）上，初始库让四个 model-based 设定的平均成功率提升 5.76–7.23 pp，演化后 Grok-4.6 总提升 +17.12 pp（37.47→54.59），GPT-5.5 总提升 +14.41 pp（51.40→65.81）。但所有数字都是单次运行，演化阶段相对最强 baseline SkillCAT 的优势只有 1.57 / 2.07 pp，在每个应用 16–34 题的测试规模下只相当于一两道题。

## Problem & Motivation
CUA 操作科学软件（KAlgebra、Celestia、GRASS GIS、ChimeraX、Lean 4、TeXstudio）需要应用专属的流程、命令和语法知识。这些知识大多写在人类文档里，但直接把文档塞进 context 收益有限、代价很高：Grok-4.6 直接注入文档后平均成功率只从 37.47 升到 40.89，平均 wall-clock 却从 2h43m 涨到 4h04m（+49.2%）。作者把难点归为两种错配：(1) 版本错配，即文档版本与部署版本不一致（KAlgebra 文档 20.12 / 部署 24.11.70，Celestia 1.6.1 / 1.7.0，Lean 4 4.26.0 / 4.14.0，TeXstudio 4.9.8 / 4.8.6）；(2) 范围错配，即文档覆盖面与任务需求不一致，有的过宽、稀释有效信息，有的缺失。同时，原版 ScienceBoard 的任务、答案、evaluator 与环境存在错误，且没有独立于测试集的演化任务，无法干净地评估 skill evolution。

## Method
**Stage 1：Resource-to-Skill 构建**
- 把文档解析为保留来源位置的 evidence corpus（按原文标题/导航组织，agent 只整理、不改写），后续所有产物都必须落到这份 evidence 上。
- 两条分支并行。**Reference 分支**：程序抽取并去重命令表、语法约束、快捷键等，agent 决定保留和分组。**Skill 分支**：不看 benchmark 任务，从文档发现软件支持的用户目标 → 推断每个目标的动作/观测轨迹 → 把相关轨迹归纳为 Skill `s=(name, description, applicability, preconditions, body)`，并检查每条轨迹的能力是否被某个 Skill 覆盖。
- 执行时由模型按名称和描述路由。model-based 设定在任务开始前最多选 3 个 Skill/Reference 条目，全文载入 system prompt；native agent（Grok Build、Codex）则自主读取、数量不限，并关闭 web search。

**Stage 2：Execution-guided Skill Self-Evolution**（执行模型固定）
- 每道 evolution 任务独立维护历史，任务之间不共享临时更新。第一次探索用 L0 正常路由，一次成功则不更新。
- 失败后由 diagnosis 模块归入三类之一：grounding failure（不产出候选）、modify existing（改写已路由的某一条目）、add new knowledge（只有在回查原始文档 D 并找到足够支持时才新建条目，且不用搜索引擎或模型自身知识）。
- **独立验证**：在 reset 后的环境和 fresh session 中，只换入或加入一个候选条目，不给任何历史、诊断或理由，看这条知识本身能否支撑任务成功。通过的候选进入候选池 P，失败的写入该任务的失败历史，用于引导下一次探索。
- 如果借助失败历史在后续探索中成功，就对比成功与失败轨迹，提出一条修订（这条路径只能改、不能加）。每个任务最多向 P 贡献一个候选。预算为 Mexplore = Msubmit = Mconsolidation = 3。
- 所有任务结束后统一合并：同一目标只有一个候选时直接采纳；有多个候选时合并，并在相关任务上做 history-free 的 regression replay，通不过的目标回退到初始版本。之后冻结得到 L_final。

**Benchmark**
- **ScienceBoard-Verified**：审计原版全部 169 题，修订 37 题（15 题指令歧义、12 题任务/答案错误、10 题 evaluator 偏置）、删除 1 题，加上环境修复，得到 168 道测试题。各应用题数为 KAlgebra 31 / Celestia 33 / GRASS GIS 34 / ChimeraX 28 / Lean 4 26 / TeXstudio 16。
- **ScienceBoard-VE**：新增 108 道 evolution 题（前 5 个应用各 20 题，TeXstudio 8 题），与测试集人工比对确认不重复，操作类型与测试题相同、只换目标和参数，总计 276 题。评测框架同时扩展支持 native agent。

## Key Results
- **初始库（Table 1）**：在四个 model-based 设定（Qwen-3.8 Max、GLM-5.2、Grok-4.6、GPT-5.5）上，相对 Vanilla 提升 5.76–7.23 pp，直接注入文档只有 1.53–3.42 pp，平均成功率也高于 RAG、VisualSkill 和 SkillFoundry。Native agent 设定下，Grok Build 达到 55.41%（+9.12），Codex 达到 59.82%（+5.73）。
- **成本**：任务总执行时间比直接注入少 21.1–28.9%。初始库构建时间（GPT-5.5）比 VisualSkill 少 62.2%，比 SkillFoundry 少 34.6%。
- **Skill / Reference 消融（Table 2）**：Grok-4.6 model-based 下 skill-only 40.09、reference-only 40.62、两者都给 44.70；native Grok Build 下依次为 49.89 / 51.14 / 55.41。Native Grok Build 在 156/168 题中至少调用过一次资源，最终 attempt 中共有 291 次 Skill 调用、543 次 Reference 调用。
- **演化（Table 3）**：Grok-4.6 从 44.70 升到 54.59，GPT-5.5 从 57.16 升到 65.81。对照组 Trace2Skill 为 46.44 / 60.46，SkillCAT 为 53.02 / 63.74。消融中，去掉 knowledge addition 后为 51.50 / 63.05，去掉 failure history 后为 48.20 / 60.42。两个机制的作用随应用而异：去掉 knowledge addition 后 GRASS GIS 掉 14.71 / 5.89 pp；去掉 failure history 后 KAlgebra 在两个模型上都掉 9.68 pp。
- **增益不明显的应用**：作者自己的分析（App. N）指出，Lean 4 需要的领域引理文档里没有；TeXstudio 的大部分任务要先从 ChimeraX、KAlgebra、Celestia、GRASS GIS 等其他应用或网站拿信息，这超出了 TeXstudio 手册的覆盖范围。
- **更强的 base model（App. P）**：GPT-6 Astra 加上演化后的知识库只从 75.19% 升到 77.30%（+2.11 pp）。Claude Opus 5.5 只评了 Vanilla。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 初始库相对 Vanilla +5.76–7.23 pp；直接注入 +1.53–3.42 pp（4 个 model-based 设定） | number | §5.1 p.9; Table 1 | "improves over Vanilla by 5.76–7.23 percentage points, compared with 1.53–3.42 points for direct document injection" | source-verified |
| C2 | Grok-4.6: 37.47→44.70→54.59（+17.12）；GPT-5.5: 51.40→57.16→65.81（+14.41） | number | Fig. 1 p.1; Table 3 | "Average: 37.47 → 44.70 → 54.59% +17.12 pp" | source-verified |
| C3 | Native: Grok Build 55.41（+9.12），Codex 59.82（+5.73） | number | §5.1 p.9; Table 1 bottom | "55.41% with Grok Build and 59.82% with Codex … by 9.12 and 5.73" | source-verified |
| C4 | 执行时间比直接注入少 21.1–28.9%；构建时间比 VisualSkill / SkillFoundry 少 62.2% / 34.6%（GPT-5.5） | number | §5.1; Fig. 6(a)(b) | "62.2% and 34.6% relative to VisualSkill and SkillFoundry" | source-verified |
| C5 | 审计 169 题，修订 37、删除 1，得 168 题；修订类别为 15/12/10 | benchmark-setting | §4, §4.1 p.7–8; Fig. 5 | "we audited all 169 original tasks … yielding 168 executable tasks" | source-verified |
| C6 | 108 道 evolution 题（5×20 + 8），与测试集人工比对确认不重复，操作类型相同，共 276 题 | benchmark-setting | §4.2 p.8; App. H | "We manually compare each additional task against the ScienceBoard-Verified tasks" | source-verified |
| C7 | 各应用测试题数 31/33/34/28/26/16 | benchmark-setting | App. C.4 p.20; Fig. 5 | "31 for KAlgebra, 33 for Celestia, 34 for GRASS GIS, 28 for ChimeraX, 26 for Lean 4, and 16 for TeXstudio" | source-verified |
| C8 | 资源消融：Grok-4.6 40.09 / 40.62 / 44.70；Grok Build 49.89 / 51.14 / 55.41 | number | §5.2 p.11; Table 2 | "40.09% with Skills alone, 40.62% with References alone, and 44.70% with both" | source-verified |
| C9 | Grok Build 在 156/168 题中调用过资源；291 次 Skill 调用、543 次 Reference 调用 | number | §5.2; Fig. 6(c) | "accesses at least one resource in 156 of the 168 tasks (92.9%)" | source-verified |
| C10 | Trace2Skill 46.44 / 60.46，SkillCAT 53.02 / 63.74，Full 54.59 / 65.81 | comparison | §5.3; Table 3 | "46.44% and 53.02% with Grok-4.6, and 60.46% and 63.74% with GPT-5.5" | source-verified |
| C11 | 去掉 knowledge addition：51.50 / 63.05；去掉 failure history：48.20 / 60.42 | number | Table 3 p.12 | "−Knowledge addition … 51.50%" | source-verified |
| C12 | 去掉 knowledge addition 后 GRASS GIS −14.71 / −5.89；去掉 failure history 后 KAlgebra 两个模型均 −9.68 | causal-mechanism | §5.3 p.11–12 | "reduces success by 9.68 percentage points for KAlgebra under both models" | source-verified |
| C13 | GPT-6 Astra 75.19→77.30（+2.11）；Opus 5.5 只评了 Vanilla | number | App. P p.57; Fig. 12 | "increases GPT-6 Astra's average success rate from 75.19% to 77.30%" | source-verified |
| C14 | 三项预算均为 3；验证在 reset 环境和 fresh session 中进行、不给历史；每个任务最多贡献 1 个候选 | benchmark-setting | App. I.6 Eq. 6; §3.2 | "Mexplore = 3, Msubmit = 3, Mconsolidation = 3" | source-verified |
| C15 | model-based 每题最多选 3 个条目；native agent 关闭 web search | benchmark-setting | §5 setup p.9; §4.3 | "at most three Skill and Reference entries are selected in total before each task" | source-verified |
| C16 | 文档与部署版本：4 个应用错配，GRASS GIS 与 ChimeraX 一致 | benchmark-setting | Fig. 2(a); Table 6 | Celestia "1.7.0 … 1.6.1"; Lean 4 "4.14.0 … 4.26.0" | source-verified |
| C17 | TeXstudio 的许多测试题需要其他应用的信息，作者以此解释增益有限 | causal-mechanism | §5.3; App. N.2 Table 11 | "many TeXstudio tasks require information from other software beyond the TeXstudio manual" | source-verified |
| C18 | 成功率均为单次运行，未报告 seed、方差或显著性检验 | benchmark-setting | 全文含附录 | Tables 1–3 每格只有一个成功率 | source-verified |
| C19 | Trace2Skill / SkillCAT 没有复现细节附录，也没有说明演化预算是否对齐 | benchmark-setting | Appendix Overview p.16; §5.3 | "all evolution variants use the same initial library, evolution tasks, software environments, and runtime configurations" | source-verified |
| C20 | 代码已开源在 GitHub HSZD-Team/ScienceCUA，环境发布在 HF lidaiqiang/ScienceBoard_Verified_Env | license-code | p.1 link annotations | github.com/HSZD-Team/ScienceCUA | source-verified |
| C21 | Grok-4.6 直接注入文档后平均时间 2h43m→4h04m（+49.2%） | number | Fig. 2(d) | "Avg. time: 2h43m 4h04m (+49.2% rel.)" | source-verified |

## Strengths & Weaknesses
**Strengths**
- **benchmark 修复本身有用**：169 题里有 37 题需要修订，接近四分之一。ScienceBoard 原版分数此前已在 Qwen-CUA、SCALE-CUA 等工作中引用（[[Papers/2608-QwenCUA]]、[[Papers/2607-SCALECUA]]），这次审计说明那些数字带着显著的 benchmark 噪声。evolution 题与测试集分离，这在 skill evolution 文献里不常见，C19 中 baseline 也共用同一套 evolution 任务。
- **验证协议设计清楚**：候选必须在无历史的 fresh session 中单独成功才算数，"探索时可以借助失败历史"与"知识本身是否有效"由此分开。这与 [[Papers/2606-SkillNb]] 的 execution gate、[[Papers/2607-RethinkSkillEvolve]] 的"validation 过滤式搜索"方向一致，并且把"一次只改一个条目"写成了硬约束。
- **作者坦白了负面结果**：GPT-6 Astra 只有 +2.11 pp，Lean 4 / TeXstudio 增益有限并给出逐题原因分析。这让"外部知识的价值随 base model 能力递减"有了一个 GUI 侧的数据点，与 [[Papers/2604-ToolIllusion]] 的"合成工具仅在使用者明显弱于合成者时稳定获益"方向一致（推测性联系，场景不同）。

**Weaknesses**
- **统计力不足以支撑"优于 SkillCAT"**：Full 与 SkillCAT 的平均差为 1.57 pp（Grok）和 2.07 pp（GPT）。按应用看，差异基本只有 0–2 道题（TeXstudio 一题就是 6.25 pp，Lean 4 一题 3.85 pp），而全文没有任何重复运行或方差（C18）。[[Papers/2607-RethinkSkillEvolve]] 测到同一份 skill 重复评估的标准差约 3.9 pp（非 GUI benchmark），按这个量级，1.6–2 pp 的差距不能视为显著。比较稳健的结论只有"演化相对初始库有提升"（+8.65 / +9.89 pp）。
- **演化 baseline 的公平性无法核查**：Trace2Skill 和 SkillCAT 没有复现细节，也没说明演化预算（探索次数、验证次数）是否对齐（C19）。ScienceCUA 每题最多 3 次探索、3 次 submission 验证，再加 regression replay，算力账没有并列报告。
- **"与测试集不重叠"的含义很窄**：evolution 题是作者在已知测试集的情况下手工构造的，"操作类型相同、只换目标和参数"（C6）。这是按测试分布做的环境适配，对"transfer to unseen tasks"的支持比字面上弱；本文测的是同软件、同操作族的迁移。
- **没有信息量对齐的对照**：作者明确拒绝做"Skill 与 Reference 强制合并"的信息量对照。skill+reference 优于单一类型，也可能只是因为给了更多相关 token。model-based 设定最多只选 3 个条目，这个上限本身就把两类资源放进了竞争关系。
- **Skill/Reference 二分法是先验设计**：论文没有检验其他组织方式（作者在 App. A 中承认），所以"两类知识互补"的证据只覆盖这一种切分。
- **方法组件大量借用已有工作**：成功/失败轨迹对比来自 SkillCAT，验证后才接受改动来自 SkillOpt / EvoSkill。新增的部分主要是"从文档初始化"和"回查原始文档补充知识"，后者的独立贡献（去掉 knowledge addition）只有 3.09 / 2.76 pp。

## Mind Map
```mermaid
mindmap
  root((ScienceCUA))
    Problem
      科学软件需要应用专属知识
      直接注入文档 收益小 时间 +49%
      版本错配与范围错配
      ScienceBoard 37/169 题有错
    Method
      Resource-to-Skill
        Skills 任务级流程
        References 命令/语法查询
        Evidence corpus 溯源
      Self-Evolution
        失败历史引导探索
        诊断三分类
        回查原文档补知识
        fresh session 独立验证
        合并后 regression replay
      ScienceBoard-VE
        Verified 168 测试
        108 evolution 题
    Results
      初始库 +5.76~7.23 pp
      演化后总 +17.12 / +14.41 pp
      对 SkillCAT 仅 +1.6~2.1 pp 单次运行
      GPT-6 Astra 仅 +2.11 pp
      Lean 4 / TeXstudio 受文档覆盖限制
```

## Notes
- 与 [[Papers/2606-Resource2Skill]] 的分工：Resource2Skill 面向 authoring 软件，从视频、仓库、文章蒸馏 skill，以 artifact 质量计分；ScienceCUA 面向科学软件操作，只从文档蒸馏，以任务成功率计分，并加入了演化阶段。App. O 解释了为什么没把 Resource2Skill 作为 baseline（其公开接口不支持 PDF 手册与递归文档抓取）。
- 与 [[Papers/2609-RepoToSkill]] 相比：后者以代码仓库为源、做 executable admission；本文以文档为源，用 environment validation 准入。两者都在把"operational knowledge 外置为可校验资产"。
- 值得追问的问题：版本错配究竟应该靠修订知识来解决，还是应该让 agent 学会在 GUI 证据与文档冲突时不信文档？本文的 failure history 机制实际上在训练后者（prompt 明确要求 "not follow initial Skills or References mechanically"），但最终交付的是修订后的知识。两条路线的可迁移性差别没有被测量。
- ScienceBoard-Verified 修订后，原版 ScienceBoard 上的历史分数（含 [[Papers/2602-ACuRL]] 中引用的 Claude-3.7 10%）与新版不可直接比较。

## Implementation Analysis

> repo: [DeepAutonomy-AI/ScienceCUA](https://github.com/DeepAutonomy-AI/ScienceCUA/tree/4000ff15e5a808871d1416683f765039c5884625) @ `4000ff1`，2026-11-20。静态分析，未运行代码或复现论文结果。

**架构**：Web UI 向 `POST /api/runs` 提交资料并异步启动构建，CLI 把本地文件交给同一 `PipelineRuntime`（`app/static/app.js:L1231-L1253`、`app/main.py:L227-L249`、`app/cli.py:L95-L147`）。当前发布的流水线先冻结文档语料，再产出经校验的 Reference；任务与轨迹推断读取两者，随后才归纳 Skills（`app/orchestration/pipeline.py:L1152-L1189,L1232-L1256`）。两类条目都导出为 `entries/<name>/SKILL.md`，Reference 正文另存 `content.md`，共享 `INDEX.md` 与 `manifest.json`（`app/agent_export.py:L64-L112`）。

**论文 ↔ 代码对照**：

| 论文 claim | 代码位置 | 一致性与边界 |
|:--|:--|:--|
| §3.1：保留可溯源文档证据 | `app/source_tools/workspace.py:L156-L206`、`app/knowledge_components/validation.py:L316-L332` | 与可溯源设计一致：文本片段记录字符区间、来源与文档版本、SHA-256。通用引用校验检查 evidence ID 和图片归属，不逐字比对引文。 |
| §3.1：构建 Skill 与 Reference | `app/knowledge.py:L4349-L4377`、`app/knowledge_components/registry.py:L89-L106` | 两类产物均可导出；完成前须覆盖所选证据区域或目录、归纳已有轨迹，或说明排除理由。这里的轨迹来自文档推断，coverage 通过不等于执行成功。 |
| §5 setup（C15）：model-based 执行前最多载入三个条目 | `README.md:L62-L69`、`app/knowledge.py:L3289-L3308` | 本发布版不能核实。代码中的「最多三个」限制的是构建阶段一次抽查的 Reference catalog 数，不是任务执行阶段的资源路由预算。 |
| §3.2 / App. I.6（C14）：失败历史、fresh-session 独立验证、合并回归重放 | `README.md:L62-L69`、`app/orchestration/adaptive_source_stage.py:L329-L344` | README 把 execution-guided evolution 和论文 benchmark 组件列为后续发布。此处的 replay 重跑的是文档抽取脚本，并核对输出与输入快照的哈希，不是 GUI 任务重放。公开范围有限，不构成对论文方法的反证。 |

**复现路径**：构建入口是本地 Web UI 或 `python -m app.cli run`；需要 Python ≥3.11、DeepSeek Harness SDK 和支持 tool calling 的模型 API，自动找手册另需搜索 API（`README.md:L32-L58`、`pyproject.toml:L5-L23`、`app/cli.py:L23-L54`）。CLI `evaluate` 使用自备 Excel 工作表做词汇匹配与引用覆盖诊断，不判定 GUI 任务成败（`app/evaluation.py:L147-L170`）。README 链接了单独发布的 Hugging Face benchmark 环境，本轮未检查其内容（`README.md:L3-L5`）；仅凭本仓库不能重跑论文 §5 的演化实验。

**Affordance 面**：`rerun-reference` 把已冻结的 T5 文档语料导入新的**构建 run**；`events` 和 `artifacts` 查询的是构建事件和文件（`app/main.py:L328,L397-L460`）。知识工具读取文档证据、Reference 与证据图片，提交推断轨迹（`app/capabilities/policy.py:L35-L53`）。该版本可借鉴的是**冻结可追溯输入，再重放并核对产物**的构建协议；不能把语料快照当作 ScienceBoard 的 GUI checkpoint，也不能据此为 AFE-MiniSuite 确认任务中途 restore 或 backend verifier 接口。
