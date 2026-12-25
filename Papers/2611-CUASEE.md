---
title: "Self-Evolving Evaluation Environments for Computer-Use Agents"
authors:
  - Wenhao Wang
  - Panrong Tong
  - Quyu Kong
  - Pengxiang Li
  - Haowen Yang
  - Chenglin Cai
  - Siheng Chen
  - Yue Wang
institute:
  - "Alibaba Token Hub, Alibaba Group"
  - Zhejiang University
  - Shanghai Jiao Tong University
date_publish: 2026-11-23
venue: arXiv
tags:
  - computer-use
  - gui-agent
url: "https://arxiv.org/abs/2611.30962"
arxiv_id: "2611.30962"
doi:
cite_key: wang2026self
code:
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: 2026-11-26
---
## Summary

CUA-SEE 用 validity-filtered rollout 同时改 desktop computer-use 任务和可执行 verifier：共享 benchmark 按 cohort 抬难度并扩 coverage，diagnostic probe 沿单个 agent 的 pass/fail 边界上下探，verifier 把 requirement 落到 CanonicalState checkpoint。纵向面板是 8 个 OSWorld 核心应用、100 条固定 lineage、5 个模型、50-step 上限（每轮 500 条 task–agent observation，R0–R4 共 2,500）；R1 到 R4 的五模型宏平均分从 60.6 降到 47.5，平均步数从 27.4 升到 39.3，这是任务套件变了，不是同一协议下的能力变化。R0 用 native OSWorld task 与 verifier，R1–R4 改用 CanonicalState verifier，不能当成同一个 OSWorld 分数。

## Problem & Motivation

Desktop computer-use 的成功要核对软件内部状态和多条 requirement，不能只看文本答案或二元执行结果。OSWorld 一类 benchmark 靠人工任务和 task-specific verifier；任务集一旦固定，agent 做会之后分数饱和，不再区分后续进步。作者审计 core OSWorld applications 后写道，现有任务用到的软件 feature taxonomy 不到 20%。静态套件也不会主动追踪移动中的 capability boundary，或寻找新的 shortcut 与迁移失败。CUA-SEE 要让下一轮测什么、怎么打分，都由上一轮的 rollout 证据决定。

## Method

系统每轮让 agent 跑当前 task–verifier pair，用过滤后的 trajectory 和 checkpoint 更新测量状态，再决定下一轮的任务与 verifier。三个 operator 故意拆开 scope、resolution 和 precision。

**Benchmark Task Evolution（model-neutral）。** 按 source-task identity 对齐多个 agent 的 trajectory，并保留兼容 replicate。clean success/failure 与 step-limit censoring、setup/controller/environment invalid 分开。lineage 被标成 universally easy、mostly mastered、discriminating、universally hard、unstable 或 confounded，避免把某一个模型的偶然错误写成公共 benchmark 的目标。每轮同时推进 difficulty frontier 和 coverage：后者必须是新的 exact software–taxonomy–operation cell，或新的 capability–intensity cell。候选方向是 difficulty escalation、coverage expansion、带可测增量的 transfer，以及它们的组合；必须保住 lineage anchor。step 需求超过可用 budget 的 0.85 即拒绝。

**Diagnostic Task Evolution（agent-conditional）。** 只给 Kimi-K2.6、Seed-2.1-Pro、Gemini-3.5-Flash 各建一套 probe，不追求最大难度。batch planner 指定 software、feature、primary capability 和 intensity。7 个维度按 0–5 打分，依据是 instruction、初始状态和 verifier obligation，不是预测的模型表现：scale consistency、precision control、target grounding、state-dependent reasoning、procedure following、feature integration、verification and control。clean pass 向上、clean fail 向下；partial 或 censored 则去混淆、简化或重复。略易但归因干净的 probe 优先于失败原因说不清的更难任务。

**Verifier Evolution。** requirement 拆成可独立检查的 obligation（目标值、顺序、artifact 状态、保持条件和禁止的副作用）。每条映射到 observable state，并标成 covered、partially observable 或 unverifiable。不允许只用文件名、文件是否存在或 setup 状态充当成败。checkpoint 相对源 verifier 做 Keep / Modify / Remove / Add；evolved instruction 优先于原来的 OSWorld evaluator。每个应用有 task-agnostic adapter，把 native state export 收成 CanonicalState。信息隔离的 pass agent 构造一个 PASS 状态，verifier agent 在看不到该实现的情况下审计它是否真满足任务。静态检查看 syntax/imports、structural contract 和 schema；行为检查看 PRE/PASS 区分和逐 checkpoint 的 negative fixture。

基础设施把 8 个 OSWorld 应用扩到 20 个可测桌面环境。新增的 12 个是 Blender、VSCodium、JupyterLab、Krita、Draw.io、SMPlayer、OBS Studio、ONLYOFFICE、OpenScreen、ComfyUI、Zotero 和 Brave。R0–R4 纵向面板和 R0–R3 诊断矩阵仍只跟踪原来的 8 个应用，避免新软件混进跨轮比较。任务与 verifier 合成使用 GPT-5.5，reasoning effort 设为 high。Appendix B.1 写明 evolved task JSON、dataset manifest 和 executable verifier 已发布，但 HTML 全文没有项目仓库或 artifact URL（页面上的 GitHub 链接属于 arXiv HTML 反馈和 LaTeXML）。Siheng Chen 与 Yue Wang 在 HTML 作者块中没有 affiliation。

## Key Results

先固定读数口径。Benchmark 的 Score 是 episode score 的算术平均再乘 100，保留 partial credit；Pass 是 score 恰为 1.0 的百分比。诊断另用 pass [0.99, 1]、partial (0.01, 0.99)、fail [0, 0.01]，矩阵格子是 eligible clean episode 的 task-weighted checkpoint mean，不是全对率。下面三块数字来自不同任务集，不能相加，也不能换成 OSWorld 官方成功率。

**演化套件上的难度，不是能力涨跌。** 五模型宏平均从 R1 的 60.6 降到 R4 的 47.5，平均步数从 27.4 升到 39.3（Section 4.1）。同一 100 条 lineage 被改写了四轮，verifier 也从 R0 的 native OSWorld evaluator 换成 CanonicalState。Kimi、Qwen、GPT 的 R2 overall 还略高于 R1：64.8→66.6、59.5→61.3、56.0→58.3，步数仍分别增加 9.5、4.6、5.8。作者的解释是新 feature 可能更贴某些 agent，同时交互链变长。Chrome 在后续轮次相对容易，GIMP、Calc、Writer 掉分更大。R4 的 pass rate 被写成 13–19%；连续分把 boundary informativeness 提高 +20.8 pp 到 69.7，并出现 20–37 pp 的 per-app 排名反转。这些是演化套件内部的区分度。

Table 2 的 overall（Score / Pass / Steps）。R0 与 R4 不是同一 verifier。

| Agent | 是否驱动演化 | R0（native OSWorld verifier） | R4（CanonicalState verifier） |
|:--|:--|:--|:--|
| Kimi-K2.6 | 是 | 89.0 / 89.0 / 12.5 | 53.6 / 19.0 / 41.8 |
| Seed-2.1-Pro | 是 | 78.0 / 78.0 / 14.4 | 44.6 / 13.0 / 30.9 |
| Gemini-3.5-Flash | 是 | 80.0 / 80.0 / 14.1 | 49.3 / 16.0 / 44.6 |
| Qwen-3.7-Plus | held-out | 73.0 / 73.0 / 34.0 | 46.1 / 16.0 / 47.1 |
| GPT-5.5 | held-out | 68.0 / 68.0 / 22.6 | 44.0 / 18.0 / 31.9 |

Section 4.4 写 held-out Qwen −26.9、GPT −24.0。Table 2 上二者 R0 overall 到 R4 overall 的差与这两个数一致（73.0→46.1，68.0→44.0）。这只说明没参与生成任务的模型也在变难的套件上掉分，不是固定 OSWorld 协议上的能力比较。R0 的 100 条 lineage 也不是完整 OSWorld leaderboard。

**Coverage 是另一套计数。** Table 3 的 exact operation 从 R0 的 127 增到 R4 的 464，正文记为 3.65×。Capability coverage（35 个 nonzero capability–intensity cell 的累计覆盖）R0 为 68.6，R1 为 85.7，R2 起为 100.0。R4 的 frontier 是 487（+66），当轮 current operations 是 464；两个数不要并成一个覆盖量。诊断侧是第三套增量：每个诊断轮新增 57–73 个 feature leaves，不能和 benchmark 的 127→464 混报。

**诊断 probe 不与 benchmark 分数共享任务。** Kimi 有四轮各 100 题，Seed 与 Gemini 各三轮各 100 题，共 1,000 个 evolved profile。主矩阵是每个 agent 自己的 matched 100 题 R0 加上 R1–R3，计划 1,200 个 slot，此数在 rollout 可用性与 validity 过滤之前；没有 eligible rollout 不算失败。Kimi R4 不进入 R0–R3 矩阵，只用于任务生成和 verifier 分析。作者给出的 profile 是：Gemini 强在 precision control 和 target grounding，高 scale consistency 仍然难；Kimi 在 clicking、typing、navigation 上更稳；Seed 对 dragging、scrolling 和 state-dependent controls 更敏感；三者都在 Chrome 与 VS Code 上更稳，GIMP 和 Thunderbird 暴露出更清楚的弱点。这是各 agent 自己的诊断矩阵描述，不是五模型 overall 的分解，也没有对照 OSWorld 官方成功率。

**Verifier 与难度解释要分开。** 四个演化轮上的 400 条 Kimi trajectory：checkpoint verifier 与人类判断的 binary agreement 为 84.0%，Cohen's κ = 0.640，一致率从 81% 升到 89%。962 个任务平均 4.82 个 checkpoint，atomic requirement coverage 92.5%，几乎所有应用超过 85%。checkpoint 数与 requirement 数的相关为 r = 0.55–0.65；标成 Partial 的任务仍有 3–7 个 checkpoint。分歧主要来自 adapter 状态不完整、requirement 没覆盖全，以及 state field 错配。作者另外用 Keep/Modify 继承、隔离的 PASS-state 检查，以及他们所称 verifier-independent 的 2× step 与 2–3.5× token growth，来论证掉分不是单纯的 scorer drift。这句没有写明 2× 和 2–3.5× 对照哪两轮；正文单独给出的步数是 R1→R4 的 27.4→39.3，并不是 2 倍。Seed 的 R0 没有 token log，Gemini 的 R0 token 均值只来自 90 条有 log 的 run。

Table 1 是作者对 OSWorld、TRACE、CUA-Gym、OpenComputer、CUA-SEE 的定性勾选。五列是 task difficulty、feature coverage、boundary resolution、verifier quality、process signal。表中只有 CUA-SEE 五项都是 ✓，OSWorld 五项都是 ×。这不是同一题集上测出的成功率差。

## Evidence Ledger

source-verified 只表示 primary source 写有该句，不表示结果已被独立复现。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 对 core OSWorld applications 的审计称，现有任务用到的 software-feature taxonomy 不到 20%。 | number | §1 Introduction | "existing tasks exercise less than 20% of the available software-feature taxonomy." | source-verified |
| C2 | 五模型宏平均分从 R1 的 60.6 降到 R4 的 47.5，平均步数从 27.4 升到 39.3。 | number | §4.1 Higher Task Difficulty | "score decreases from 60.6 in R1 to 47.5 in R4, while the average trajectory length increases from 27.4 to 39.3 steps." | source-verified |
| C3 | Exact feature operations 到 R4 增加 3.65×；Table 3 Current 为 R0 127、R4 464。 | number | §4.1; Table 3 | "a 3.65× increase in exact feature operations by R4" | source-verified |
| C4 | 纵向面板跟踪 8 个 OSWorld 核心应用、50-step 上限、100 条 lineage、5 个模型，每轮 500 条、合计 2,500 条 observation。 | benchmark-setting | §4 Experimental Setups; Appendix B.1 | "500 task–agent observations per round and 2,500 observations over the complete trajectory." | source-verified |
| C5 | Kimi-K2.6、Seed-2.1-Pro、Gemini-3.5-Flash 驱动演化；Qwen-3.7-Plus 与 GPT-5.5 held out。 | benchmark-setting | §4 Experimental Setups | "Gemini-3.5-Flash drive evolution, while Qwen-3.7-Plus and GPT-5.5 are strictly held out." | source-verified |
| C6 | R0 用 native OSWorld task 与 verifier；演化轮用 CanonicalState verifier。 | benchmark-setting | §4 Experimental Setups | "R0 uses native OSWorld tasks and verifiers; evolved rounds use CanonicalState verifiers." | source-verified |
| C7 | Kimi-K2.6 overall score/pass/steps：R0 为 89.0/89.0/12.5，R4 为 53.6/19.0/41.8。 | number | Table 2 | "Kimi-K2.6 R0 89.0, 89.0, 12.5; R4 53.6, 19.0, 41.8." | source-verified |
| C8 | Seed-2.1-Pro overall score/pass/steps：R0 为 78.0/78.0/14.4，R4 为 44.6/13.0/30.9。 | number | Table 2 | "Seed-2.1-Pro R0 78.0, 78.0, 14.4; R4 44.6, 13.0, 30.9." | source-verified |
| C9 | Gemini-3.5-Flash overall score/pass/steps：R0 为 80.0/80.0/14.1，R4 为 49.3/16.0/44.6。 | number | Table 2 | "Gemini-3.5-Flash R0 80.0, 80.0, 14.1; R4 49.3, 16.0, 44.6." | source-verified |
| C10 | Qwen-3.7-Plus overall score/pass/steps：R0 为 73.0/73.0/34.0，R4 为 46.1/16.0/47.1。 | number | Table 2 | "Qwen-3.7-Plus R0 73.0, 73.0, 34.0; R4 46.1, 16.0, 47.1." | source-verified |
| C11 | GPT-5.5 overall score/pass/steps：R0 为 68.0/68.0/22.6，R4 为 44.0/18.0/31.9。 | number | Table 2 | "GPT-5.5 R0 68.0, 68.0, 22.6; R4 44.0, 18.0, 31.9." | source-verified |
| C12 | Kimi、Qwen、GPT 的 R2 分数略高于 R1，步数分别增加 9.5、4.6、5.8。 | comparison | §4.1 | "slightly higher scores in R2 than in R1"; lengths "increase by 9.5, 4.6, and 5.8 steps" | source-verified |
| C13 | 四个演化轮的 400 条 Kimi trajectory：人类与 verifier 的 binary agreement 为 84.0%，κ = 0.640，一致率从 81% 到 89%。 | number | §4.3 | "agree on 84.0% of runs (Cohen's κ=0.640), with agreement increasing from 81% to 89%." | source-verified |
| C14 | 962 个任务平均 4.82 个 checkpoint，atomic requirement coverage 92.5%，几乎所有应用超过 85%。 | number | §4.3 | "Across 962 tasks (4.82 checkpoints/task), atomic requirement coverage reaches 92.5%" | source-verified |
| C15 | checkpoint 数与 requirement 数相关 r = 0.55–0.65；Partial 任务仍有 3–7 个 checkpoint。 | number | §4.3 | "r=0.55–0.65), with Partial tasks still grounding 3–7 checkpoints" | source-verified |
| C16 | 正文报告 held-out Qwen −26.9、GPT −24.0。 | number | §4.4 | "held-out Qwen (−26.9) and GPT (−24.0)" | source-verified |
| C17 | R4 pass rate 写作 13–19%；boundary informativeness +20.8 pp 到 69.7；per-app 排名反转 20–37 pp。 | number | §4.4 | "low R4 pass rates (13–19%)"; "boundary informativeness (+20.8 pp to 69.7)" | source-verified |
| C18 | 诊断为 Kimi 四轮各 100 题、Seed 与 Gemini 各三轮各 100 题，共 1,000 个 evolved profile；主矩阵计划 1,200 个 slot；Kimi R4 不进 R0–R3 矩阵。 | benchmark-setting | Appendix B.1 | "four 100-task rounds for Kimi and three 100-task rounds each for Seed and Gemini, for a total of 1,000" | source-verified |
| C19 | Capability coverage：R0 68.6、R1 85.7、R2–R4 均为 100.0。R4 current operations 464，frontier 487（+66）。 | number | Table 3 | "R0–R4 capability coverage 68.6, 85.7, 100.0, 100.0, 100.0; R4 Current 464 and Frontier 487 (+66)." | source-verified |
| C20 | 每个诊断轮新增 57–73 个 feature leaves。 | number | §4.2 | "Each round consistently introduces 57–73 new feature leaves" | source-verified |
| C21 | 作者写 verifier-independent 的 2× step growth 与 2–3.5× token growth；该句未标明起止轮次。 | number | §4.4 | "verifier-independent 2× step, and 2–3.5× token growth" | source-verified |
| C22 | Table 1 仅 CUA-SEE 五项全为 ✓，OSWorld 五项全为 ×。 | comparison | Table 1 | "OSWorld is × on all five; only CUA-SEE is ✓ on all five." | source-verified |
| C23 | 8 个核心应用之外另有 12 个环境，合计 20 个；R0–R4 面板与 R0–R3 诊断矩阵只跟踪 8 个核心应用。 | benchmark-setting | Appendix B.1 | "total software breadth to 20"; panel and matrices "track the eight core OSWorld applications" | source-verified |
| C24 | Seed R0 无 token log；Gemini R0 token 均值来自 90 条有 log 的 run。 | benchmark-setting | Appendix B.3 | "Seed R0 lacks token logs, and Gemini R0 token means are computed from the 90 selected runs" | source-verified |
| C25 | step 需求超过可用 budget 的 0.85 即拒绝。 | number | §3.1 | "step requirements above 0.85 of the available budget are rejected." | source-verified |
| C26 | 正文称 task JSON、manifest 与 executable verifier 已发布；HTML 未见 CUA-SEE 的项目 URL。 | license-code | Appendix B.1 | "Evolved task JSON files, dataset manifests, and executable verifiers are published" | source-verified |
| C27 | 后续轮次 Chrome 相对容易，GIMP、Calc、Writer 掉分更大。 | comparison | §4.1 | "Chrome remains comparatively easy in later rounds, whereas GIMP, Calc, and Writer exhibit larger score reductions." | source-verified |
| C28 | 作者称 Gemini 强在 precision control 与 target grounding，高 scale consistency 仍然难。 | comparison | §4.2 | "Gemini is strong in precision control and target grounding, but high-scale consistency remains challenging." | source-verified |
| C29 | 作者称 Kimi 在 clicking、typing、navigation 上可靠，Seed 对 dragging、scrolling 和 state-dependent controls 更敏感。 | comparison | §4.2 | "Kimi is reliable on clicking, typing, and navigation, while Seed is more sensitive to dragging, scrolling" | source-verified |
| C30 | 作者称三个被诊断 agent 在 Chrome 与 VS Code 上更稳，GIMP 与 Thunderbird 弱点更明显。 | comparison | §4.2 | "All three agents are more stable in Chrome and VS Code, while GIMP and Thunderbird expose clearer weaknesses." | source-verified |
| C31 | 诊断 pass/partial/fail 阈值为 [0.99, 1]、(0.01, 0.99)、[0, 0.01]；Table 2 的 Pass 是 score 恰为 1.0 的百分比；矩阵值不是 full-task pass rate。 | benchmark-setting | §4 Scoring and Metrics; Table 2 | "valid pass ([0.99,1]), partial ((0.01,0.99)), and fail ([0,0.01])" | source-verified |
| C32 | Kimi R1/R2 overall 为 64.8/41.0/23.7 与 66.6/32.0/33.2；Qwen 为 59.5/35.0/35.0 与 61.3/35.0/39.6；GPT-5.5 为 56.0/31.0/24.9 与 58.3/37.0/30.7。 | number | Table 2 | "Kimi R1 64.8/41.0/23.7, R2 66.6/32.0/33.2; Qwen R1 59.5/35.0/35.0, R2 61.3/35.0/39.6" | source-verified |

## Strengths & Weaknesses

值得留下的是问题拆分，不是跨轮分数本身。scope、单 agent 边界和 verifier 精度被分成三个 operator，held-out 的 Qwen 与 GPT 不参与任务生成，overall 仍然下降，所以套件变难不限于那三个驱动演化的模型。clean、censored、invalid 分开，也避免把 50-step 超时直接写成能力失败。Verifier 与人类的 84.0% / κ = 0.640 是中等一致，论文把分歧写回 adapter 与 state field，而不是报成接近完美的自动评分。

跨轮分数不能读成 agent 变强或变弱。R0 与 R1–R4 的 verifier 不同；Kimi、Qwen、GPT 的 R2 overall 还高于 R1，Table 2 caption 却写所有 agent 的难度一致上升。纵向比较只覆盖 20 个环境里的 8 个。Table 1 的 ✓/× 是作者定义的 evolvable property，不是独立测得的功能差距。2× step 与 2–3.5× token 没有标明对照轮次，排除 scorer drift 的力度弱于 84.0% 这一条直接的人类对照。诊断题按 agent 各长一套，三个 profile 不能横比绝对分。合成器是 GPT-5.5；model-neutral gate 是设计约束，不是已经证明生成器无偏。artifact 自称已发布，但全文没有可核对的代码 URL。

## Mind Map

```mermaid
mindmap
  root((CUA-SEE))
    Problem
      Static desktop benchmarks saturate
      Feature taxonomy coverage under 20 percent
      No moving capability boundary
    Method
      Cohort benchmark evolution
      Agent-conditional probes
      CanonicalState checkpoints
    Results
      R1 to R4 score 60.6 to 47.5
      Suite change is not agent gain
      Human agreement 84.0 percent
```

## Notes

- 成本图用 GPT-5.5 API rate 估 API-equivalent cost。正文没有可引用的美元数字，这里不写金额。
- Section 4.3 把 400 条人工核对写到 Figure 10；Figure 9 的 caption 才是 binary agreement，Figure 10 的 caption 是 token 与 cost。读图以 caption 为准。
- HTML 作者块未给出 Siheng Chen、Yue Wang 的 affiliation。
