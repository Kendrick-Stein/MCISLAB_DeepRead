---
title: "WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?"
authors:
  - "Yuxuan Zhang"
  - "Yiwen Xie"
  - "Haoxiang Cao"
  - "Shaoyong Li"
  - "Hao Zhang"
  - "Dingjie Song"
  - "Junwen Miao"
  - "Tianlin Qu"
  - "Xinyang Bai"
  - "Yuxuan Wu"
  - "Jiarong Liang"
  - "Songcheng Cai"
  - "Qiulin Shang"
  - "Qiqi Lin"
  - "Rui-Jie Zhu"
  - "Cong Wei"
  - "Ruoxi Ning"
  - "Ziyang Wu"
  - "Yubo Wang"
  - "Cheng Luo"
  - "Haowen Xue"
  - "Yanfu Chen"
  - "Yulin Qiu"
  - "Liya Zhu"
  - "Zonglin Wu"
  - "Yipeng Zhu"
  - "Xinrui Qin"
  - "Xiangchao Chen"
  - "Zelin Zhao"
  - "Zining Huang"
  - "Yueyang Wang"
  - "Zehao Jin"
  - "Wenlong Deng"
  - "Jingyuan Zhang"
  - "Mingyang Gao"
  - "Jingzhe Ding"
  - "Xingwei Qu"
  - "Jiajun Shi"
  - "Keming Wu"
  - "Ziyan Jiang"
  - "Weicheng Gu"
  - "Xian Wu"
  - "Xueguang Ma"
  - "Wentao Ma"
  - "Yi Lu"
  - "Yuyu Zhang"
  - "Jimmy Lin"
  - "Haodong Duan"
  - "Rui Meng"
  - "Ge Zhang"
  - "Dongfu Jiang"
  - "Wenhu Chen"
  - "Ping Nie"
  - "Shen Yan"
  - "Kelsey R. Allen"
institute:
  - "University of British Columbia"
  - "Vector Institute"
  - "University of Waterloo"
  - "Carnegie Mellon University"
  - "University of California, Berkeley"
  - "Caltech"
  - "University of Oxford"
  - "Lehigh University"
  - "Georgia Institute of Technology"
  - "University of Manchester"
  - "University of California, Santa Barbara"
  - "University of California, Santa Cruz"
  - "Google"
  - "Columbia University"
date_publish: "2026-12-23"
venue: "arXiv"
tags: [gui-agent, web-agent]
url: "https://arxiv.org/abs/2612.39766"
arxiv_id: "2612.39766"
doi: ""
cite_key: zhang2026websitebench
code: "https://github.com/TIGER-AI-Lab/WebsiteBench"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-25"
---
## Summary

WebsiteBench 提出了一个面向黑盒全栈网站重建的交互式 benchmark，包含 70 个专家构建的本地全栈参考网站与 46,916 条隐藏测试，要求 AI agent 在 16 小时内仅通过受限浏览器探索推断网站外观、交互逻辑与跨重启持久化状态，并独立构建可离线运行的复刻应用。对 8 个前沿模型的评测表明，总体测试通过率仅为 7.3%–26.1%（最高的 Claude Opus 5.5 在单页 HTTP 请求测试上达 71.2%，但在端到端浏览器交互测试上仅 21.8%），轨迹诊断将瓶颈归因于有状态工作流探索不足、观察到实现之间的巨大鸿沟以及大量预算剩余时的过早自终止。

## Problem & Motivation

现有 benchmark 将“网页交互”与“网站构建”割裂：Web-agent benchmark（如 WebArena、VisualWebArena、SaaS-Bench）只测试 agent 能否在既有网站上完成指定操作任务，而网站生成 benchmark（如 Design2Code、Interaction2Code、Vision2Web、UI2App、IWR-Bench）则预先提供固定截图、原型、交互视频或书面需求。真实软件理解与逆向重建要求 agent 在没有源码和页面/流程清单的情况下，主动通过浏览器探测隐藏状态（如登录态、前置条件、跨页联动、重启后数据持久化），并将推理出的隐含规约转化为可运行的全栈代码。这一“主动探索 + 长程有状态实现”闭环能力此前缺乏系统评测。

## Method

WebsiteBench 通过三阶段隔离架构（任务打包、受限探索与开发、离线隔离评测）构建黑盒全栈重建任务：

- **语料与专家双人校验**：16 名 Web 开发专家跨越 9 大类网站（E-commerce & retail 20 个、Food & dining 11 个、Professional services 9 个、Content & community 8 个、Events & entertainment 6 个、Productivity & SaaS 5 个、Travel & outdoors 5 个、Education 4 个、Jobs & careers 2 个）构建 70 个自包含本地参考网站（复刻 Amazon、Fandango、Notion、LinkedIn 等真实服务核心功能，外部依赖由本地邮件收件箱和本地支付沙盒替代）。每个网站由一名专家实现、另一名专家独立审查并编写隐藏测试，保证所有计分断言均可通过公开说明或允许的浏览器界面发现，不依赖内部数据库字段名或私有 header。
- **受限探索与运行时契约**：在 Harbor (v0.25.0) 框架与 16 小时预算下，agent 仅能通过基于 Browser Use 的受限 CLI gateway 与参考网站交互，可获取视口截图、界面状态快照（页面元数据与索引化交互元素）及图片/字体等媒体资源，但屏蔽 JavaScript、CSS、HTML 导出、API 响应与服务端源码。Agent 在独立工作区迭代编码与本地自测，最终提交源码与无参数 `compile.sh`；评测容器在无公网环境下离线编译为单进程前台 `executable`（须响应 `/healthz`、将数据写入指定 `DATA_DIR`、处理 `SIGTERM` 且禁止派生子进程）。
- **三层隐藏测试与视觉门控**：共 46,916 条隐藏测试（单站 302–2,016 条，中位 561.5 条），分为：
  1. **Request (T1, 2,841 条)**：直接 HTTP 请求检查单页路由与表单提交响应；
  2. **Browser (T2, 39,765 条，占 84.8%)**：细分为即时界面响应（L1, 18,454 条）、可观测状态变更（L2, 11,152 条）以及跨重启持久化/多用户隔离/错误输入恢复（L3, 10,159 条）。功能得分要求 Playwright 与 Browser Use 两个确定性执行器各自在独立运行时中双双通过；其中 9,792 条（24.6%）附带视觉检查点，采用对纯色中值基线归一化的 SSIM（baseline-normalized SSIM），阈值 $\tau = 0.99$，任一检查点不达标则该测试得 0 分；
  3. **System (T3, 4,310 条)**：检查离线编译、重启恢复、进程健康与安全约束。
- **聚合指标与防抄袭审计**：主指标 $M_c$ 为跨合格站点的等权测试池通过率（编译/运行失败与缺失提交记 0 分并保留在分母，基础设施故障站点剔除）；独立的离线代码相似度审计对违规抄袭判 0 分（主评测合格试验中无违规）。

## Key Results

在 8 个前沿模型（4 个闭源、4 个开源；7 个运行于 Claude Code，GPT-6.1 Sol 运行于 Codex CLI）上的核心实验结论如下：

- **总体性能与 T1–T2 结构性断层**（Table 2）：测试池总通过率 $M_c$ 介于 **7.3%（Qwen3.8-Max）至 26.1%（Claude Opus 5.5）**，依次为 Claude Opus 5.5 (26.1%)、GPT-6.1 Sol (20.2%)、Claude Opus 5 (17.1%)、GLM-5.3-Flash (14.7%)、DeepSeek-V4.1-Flash (13.5%)、Grok 4.6 (12.1%)、Kimi K3 (10.6%)、Qwen3.8-Max (7.3%)。更强模型反而拉大了单页请求（T1）与有状态交互（T2）的差距（从 24.6 pp 扩大至 49.4 pp）：Claude Opus 5.5 的 Request 达 **71.2%**、System 达 **35.7%**，但 Browser 仅 **21.8%**（Qwen3.8-Max 对应为 28.7%、22.8%、4.1%）。等权站点配对 bootstrap（10,000 次）确认排名不由大测站点主导：Claude Opus 5.5 在 77.9%–95.7% 的共享站点上优于其他模型（对 GPT-6.1 Sol 均值 +4.69 pp，95% CI [+2.18, +7.14]）。
- **算力与成本边际递减**（Table 2, Section 5.2）：从 GPT-6.1 Sol（\$35.8/task、136.5M tokens、1,023.1 turns）到 Claude Opus 5.5（\$305.1/task、1,095.6M tokens、2,234.8 turns），token 消耗增至 **8.0×**、花费增至 **8.5×**，Overall 和 Browser 仅各提升 **+5.9 pp**。开源性价比前沿模型 GLM-5.3-Flash（\$4.9/task, 14.7%）与 DeepSeek-V4.1-Flash（\$4.6/task, 13.5%）以不到 Claude Opus 5.5 2% 的费用拿回其一半以上的总分，且超越闭源的 Grok 4.6（12.1%, \$75.0/task）。
- **三大失败模式诊断**（Section 6, Appendix E）：
  1. **有状态探索不足**：宽松路由级检测下，8 个模型的有状态工作流覆盖率（8.8%–36.5%）全面低于只读工作流（33.8%–52.9%），且首次改码前仅完成 6.2%–32.4%；61.5%（20,437/33,216）的失败 Browser 测试从未在探索中走完对应流程。对 20 条 Grok 4.6 轨迹的细粒度人工审计显示，首次写码前虽访问了 97.6%（124/127）核心页面族并尝试了 99.2%（121/122）核心流程，但到达终态的仅 3.3%（4/122）；且工作流深度（2–7.5 步）与得分强负相关（非零站点 Spearman $\rho = -0.81, p = 0.016$），广度无显著关联（$\rho = -0.14$）。
  2. **探索—实现鸿沟**：即便在参考网站上交互过有状态流程，在 manifest 对齐提交中仍有 **89.7%（6,028/6,723）失败**（各模型 75.7%–100.0%，Claude Opus 5.5 为 85.3%，GPT-6.1 Sol 为 88.6%，Grok 4.6 为 94.6%）。在严格有序且保留 query 的检测下，完整走通流程虽带来 +8.16 pp 的 run 内 Browser 通过率提升（95% CI [+3.16, +13.03]，6/8 模型为正；仅访问目标页为 -5.47 pp），但几乎全部来自只读流程——严格走通的 74 个有状态流程中仍有 **73 个（98.6%）** 在提交中失败。
  3. **过早自终止**：8 个模型的中位运行时长仅 0.99–10.36 小时，68.1%–100.0% 主动触发停止信号，其中 6 个模型中位时长低于 5 小时（0.99–4.86 小时）。在 Lowe's 单任务案例中，为 Grok 4.6 启用 Claude Code 的 `/goal` 工作流与退出钩子（exit hook）后，运行时长从 1.0 小时升至 10.9 小时，隐藏测试得分从 **0% 升至 31.2%**。
- **人类探索轨迹消融**（Section 6.2）：在 18 个网站的配对实验中，向 Grok 4.6 提供专家录制的人类只读探索轨迹（中位耗时仅 5 分钟余、450+ 次轻量操作），使首次改码前有状态流程 URL 覆盖率中位数从 **40.0% 升至 77.8%**，非加权站点均分从 **2.8% 升至 9.8%**（+7.0 pp；10 胜 6 平 2 负，双向符号检验 $p = 0.039$），非零分站点从 6/18 增至 12/18。但收益主要来自让原本 0 分的站点成功启动，已非零分站点中仍有 2 个退化，表明即便消除探索瓶颈，隐含状态逻辑的代码实现依然困难。
- **测试套件可靠性验证**（Appendix C.5, Table 9）：70 个参考网站的 46,916 条测试在两次独立 oracle 运行中均达到 100% 通过率（raw reward 1.0）；在 18 份提交的跨机器复测中，7,508/7,510（99.97%）判定完全一致，双执行器在 1,447 条 T2 测试上 100% 一致。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | WebsiteBench 包含 9 大类 70 个本地全栈参考网站（16 名专家构建与交叉评审）、16 小时预算与 46,916 条隐藏测试（Request T1: 2,841；Browser T2: 39,765，含 9,792/24.6% 视觉检查点；System T3: 4,310） | benchmark-setting | Sec 1 p.2; Sec 3.2 Table 1 p.5; Sec 3.3 p.6 | "Across the 70 tasks, the 46,916 hidden tests span the three tiers... Request (T1, 2,841 tests)... Browser (T2, 39,765 tests)... System (T3, 4,310 tests)" | source-verified |
| C2 | 参考访问仅限 Browser Use CLI gateway（允许截图、界面状态与图片/字体，屏蔽 JS/CSS/HTML/API/源码）；Browser 功能需 Playwright 与 Browser Use 双通过，视觉检查点需基线归一化 SSIM ≥ 0.99 | benchmark-setting | Sec 3.1 p.4; Sec 3.3–3.4 p.6; App B.1 p.20; App C.3–C.4 p.23 | "JavaScript, CSS, HTML exports, API responses, and server-side source code remain blocked." / "Functional credit (Fi = 1) requires both deterministic executors to pass" | source-verified |
| C3 | 8 个前沿模型（4 闭源、4 开源）的测试池 Overall 通过率为 7.3%（Qwen3.8-Max）至 26.1%（Claude Opus 5.5），其余依次为 GPT-6.1 Sol 20.2%、Claude Opus 5 17.1%、GLM-5.3-Flash 14.7%、DeepSeek-V4.1-Flash 13.5%、Grok 4.6 12.1%、Kimi K3 10.6% | number / comparison | Sec 4.1 p.7; Sec 5.1 p.7–8; Table 2 p.8 | "overall test-pooled pass rates span 7.3% (Qwen3.8-Max) to 26.1% (Claude Opus 5.5)" | source-verified |
| C4 | 更强模型将 T1 与 T2 差距从 24.6 pp 拉大至 49.4 pp：Claude Opus 5.5 的 Request 为 71.2%、System 35.7%、Browser 仅 21.8%（Qwen3.8-Max 为 28.7%、22.8%、4.1%） | comparison | Abstract p.1; Sec 5.1 p.7–8; Table 2 p.8 | "Stronger models therefore widen rather than close the T1-to-T2 gap, from 24.6 to 49.4 percentage points across the eight models" | source-verified |
| C5 | 从 GPT-6.1 Sol（\$35.8, 136.5M tokens, 1,023.1 turns）到 Claude Opus 5.5（\$305.1, 1,095.6M tokens, 2,234.8 turns）花费 8.0× token 与 8.5× 费用换取 +5.9 pp；GLM-5.3-Flash（\$4.9, 14.7%）与 DeepSeek-V4.1-Flash（\$4.6, 13.5%）以 <2% 费用达其一半以上总分 | number / comparison | Table 2 p.8; Sec 5.2 p.9 | "Moving from GPT-6.1 Sol to Claude Opus 5.5 uses 8.0× as many tokens (136.5M to 1,095.6M)... for a 5.9 percentage-point gain" | source-verified |
| C6 | 宽松路由检测下，所有模型有状态覆盖（8.8%–36.5%）均低于只读（33.8%–52.9%），61.5%（20,437/33,216）失败 Browser 测试未走完流程，89.7%（6,028/6,723）已探索有状态流程仍失败（Kimi K3 75.7% 至 GLM-5.3-Flash 100.0%，Claude Opus 5.5 为 85.3%，GPT-6.1 Sol 为 88.6%） | causal-mechanism / number | Sec 1 p.3; Sec 6.1 p.9–11 Fig 5; App E.1 p.28 Table 12 | "61.5% (20,437/33,216) of failed Browser tests never had their workflow completed during exploration, and 89.7% (6,028/6,723) of explored stateful workflows still failed" | source-verified |
| C7 | 严格有序且保留 query 检测下，完整走通流程与 +8.16 pp run 内 Browser 通过率相关（95% CI [+3.16, +13.03]，6/8 模型为正），仅访问目标页为 -5.47 pp；但严格走通的 74 个有状态流程中 73 个（98.6%）仍失败 | causal-mechanism / number | Sec 1 p.3; Sec 6.1 p.10–11 Fig 5c; App E.1 p.28–29 Table 13 | "associated with a +8.16 percentage-point higher within-run pass rate (95% CI [+3.16, +13.03], positive in 6/8 models)... 73 of them (98.6%) still failed" | source-verified |
| C8 | 18 站 Grok 4.6 配对实验中，人类探索轨迹使改码前有状态流程 URL 覆盖中位数从 40.0% 升至 77.8%，非加权均分从 2.8% 升至 9.8%（+7.0 pp；10 胜 6 平 2 负，$p=0.039$），非零分站点从 6/18 升至 12/18 | number / comparison | Abstract p.1; Sec 6.2 p.11–12 Fig 6 | "unweighted site-mean reconstruction score across the 18 paired runs from 2.8% to 9.8% (+7.0 percentage points... 10 wins, 6 ties, and 2 losses" | source-verified |
| C9 | 8 模型中位时长 0.99–10.36h、68.1%–100.0% 自终止（6 个模型中位 <5h）；Lowe's 案例中为 Grok 4.6 加 `/goal` 与 exit hook 使时长从 1.0h 升至 10.9h、得分从 0% 升至 31.2% | number / causal-mechanism | Sec 1 p.3; Sec 6.3 p.12–13; App E.1 p.29 Table 14 | "median run durations span 0.99 to 10.36 hours with 68.1%–100.0%... With /goal enabled, runtime increased from 1.0 to 10.9 hours" | source-verified |
| C10 | 开源 benchmark 代码（`TIGER-AI-Lab/WebsiteBench`）、Harbor 任务定义（含 canary GUID）、本地参考环境、oracle 解与测试套件（轨迹与内部记录保密）；全套测试两次 oracle 运行 100% 通过，18 份提交跨机复测 99.97%（7,508/7,510）一致 | license-code | p.1; Sec 8 p.13; App B.4 Table 7 p.22; App C.5 p.24–25 Table 9; App H p.37 | "100% pass rate in 2 independent full runs per site (raw reward 1.0)... 7,508/7,510 identical verdicts (99.97%" | source-verified |

## Strengths & Weaknesses

### Strengths

- **问题定义切中要害**：首次把“主动浏览器探索（active exploration）”与“长程全栈状态重建（long-horizon stateful coding）”放进同一闭环，精准命中当前 agent 在状态建模、跨页依赖与自验证上的核心短板，而非停留在单页静态 UI 复刻或单次任务执行。
- **工程与评测严谨度极高**：双专家交叉构建与测试审计、Playwright + Browser Use 双执行器门控、基线归一化 SSIM（防止大面积纯色背景虚高得分）、离线单进程契约、防抄袭审计，以及 70 站双次 oracle 100% 复现与 99.97% 跨机一致性，在当前 agent benchmark 中属于极高水准的测试卫生（test hygiene）。
- **诊断分析有真洞见**：不仅报榜单，还通过跨模型轨迹解析、宽松 vs. 严格检测器对照、人类轨迹配对消融与 `/goal` 退出钩子案例，把低分拆解为“探索不足—实现失配—过早停止”三层机制，证明仅靠给足探索信息（human trace）仍无法解决核心的状态逻辑实现瓶颈。

### Weaknesses

- **强视觉阈值与二值计分可能掩盖部分功能进展**：24.6% 的 Browser 测试附带 $\tau = 0.99$ 的严格基线归一化 SSIM 门控，且采用全有或全无二值计分（无部分得分）。虽然论文在 Appendix C.5 证明了视觉缺陷的区分度，但 $\tau = 0.99$ 对字体微调、轻微排版偏移高度敏感，正文未单独拆出“功能全通过但因视觉阈值归零”的测试比例，难以量化视觉严格度对总分的压低幅度。
- **评测成本极高且单次试验方差未量化**：单模型跑完 70 站（每站 16 小时上限、隐藏评测中位 66 分钟，Claude Opus 5.5 平均花费 \$305.1/站，全量约 \$2.1 万美元）导致主评测每个站点仅跑 1 次试验（$|R_{c,s}| \le 1$），且 GPT-6.1 Sol 使用 Codex CLI 而其余 7 模型使用 Claude Code，存在一定的 harness 混杂因素。
- **人工审计与消融样本高度集中于 Grok 4.6**：细粒度需求级审计（20 站）、人类轨迹配对实验（18 站，且 Grok 4.6 在该诊断子集基线仅 2.8%，远低于主榜单 12.1%）以及 `/goal` 案例研究（仅 Lowe's 1 站）均只在 Grok 4.6 上开展，跨最强模型（如 Claude Opus 5.5 或 GPT-6.1 Sol）的泛化性尚未直接验证。
- **本地 stub 与屏蔽 JS/CSS 的现实折中**：本地化邮件/支付沙盒和屏蔽前端源码保证了可复现性与黑盒公平性，但也排除了真实生产环境中第三方集成、动态前端框架逆向与真实网络延迟等维度。

## Mind Map

```mermaid
mindmap
  root((WebsiteBench))
    Problem
      Web-agent benchmarks only operate existing sites
      Website-gen benchmarks give static specs upfront
      Missing closed-loop active exploration and full-stack stateful rebuild
    Method
      70 expert-built local full-stack sites across 9 categories
      Restricted Browser Use gateway blocking JS CSS HTML API source
      16-hour budget with offline compile.sh single-process contract
      46,916 hidden tests across Request T1 Browser T2 and System T3
      Dual-executor Playwright plus Browser Use and baseline-normalized SSIM 0.99
    Results
      Overall 7.3% to 26.1% across 8 frontier models
      T1-to-T2 gap widens to 49.4 pp on Claude Opus 5.5
      89.7% of explored stateful workflows still fail in submission
      Human traces lift Grok 4.6 from 2.8% to 9.8% on 18 sites
      Early stopping widespread while /goal hook lifts Lowe's 0% to 31.2%
```

## Notes
