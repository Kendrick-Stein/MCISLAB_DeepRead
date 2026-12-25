---
title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
authors:
  - "Zezi Zeng"
  - "Yuke Zhao"
  - "Muzhao Tian"
  - "Yifan Yang"
  - "Qi Dai"
  - "Bei Liu"
  - "Kai Qiu"
  - "Zhaoxin Luo"
  - "Ji Li"
  - "Rao Fu"
  - "Carlos Castro"
  - "Shengyu Fu"
  - "Bohan Zhuang"
  - "Jihua Zhu"
  - "Chong Luo"
institute:
  - "Xi'an Jiaotong University"
  - "Zhejiang University"
  - "Fudan University"
  - "Microsoft"
date_publish: "2026-12-01"
venue: "arXiv"
tags:
  - computer-use
  - LLM
  - task-planning
url: "https://arxiv.org/abs/2612.02442"
arxiv_id: "2612.02442"
doi: ""
cite_key: zeng2026freehand
code: "https://github.com/microsoft/FreeHand"
rating: 5
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-25"
---
## Summary
本文提出并验证了 agent harness 领域的 "Bitter Lesson"：主流 harness 预先替模型做出的策略规则、专用工具封装与固定阈值上下文压缩对弱模型是拐杖（crutch），对前沿推理模型则沦为牢笼（cage）。作者设计了通用极简 harness **Freehand**——仅提供单一自定时 `bash` 原语、以原生格式文件 `transcript.json` 暴露的可编辑工作记忆，以及每轮资源状态栏（meter），将其余所有决策归还给模型。在 5 个跨领域 benchmark、3 大前沿模型家族（11 个设置）上，Freehand 同步实现更高得分（平均领先各家第一方 harness +5.1 pp）、更低成本（均值降 45%）与更快速度，而在低阶模型上优势完全反转，为“模型越强、harness 越应少做决定”提供了系统的因果与统计证据。

## Problem & Motivation
当前主流生产级 agent harness（如 Codex CLI、Claude Code、Gemini CLI、DeepSeek Harness、OpenCode、Pi）围绕 ReAct 循环堆叠了越来越重的外部脚手架：数千词的行为规范与运行时提醒（A1）、十余至三十余个封装工具与 MCP 协议（A2，静态 prefix 达 ~1.2K–15.1K tokens），以及基于固定窗口阈值的自动摘要压缩（A3）。这些预设本质上是在模型尚未看到具体任务前就替它锁死了“如何规划、如何行动、记住什么”。

随着前沿推理模型（GPT-6-astra、Claude Opus 5.5、Gemini 4 Carbon）在长程规划、代码编写与上下文自组织上的能力大幅跃升，这些原本用于防止弱模型犯错的静态预设开始反过来压制模型基于任务实时证据做出的更优决策——例如固定 30 s 命令超时迫使长任务退化为数百次轮询，专用 `read` 工具把整份 78 页 PDF 塞进上下文，20+ 个 GUI 工具把桌面任务锁死在低效的逐帧截图点击循环里，厚重的第一方 prompt 甚至诱发对良性任务的误拒。本文核心假设是：**对于前沿模型，归还 A1/A2/A3 控制权（同时给予对应的控制杠杆）可同时提升准确率、降低成本并缩短耗时。**

## Method
Freehand 保留最基础的 observe–reason–act 循环，仅将权限、沙箱（Docker / QEMU-KVM）与总预算留在宿主环境边界，把任务内决策全部交还模型。其对模型暴露的界面仅包含三项核心原语（静态 prefix 仅 ~0.35K tokens，跨模型与跨 benchmark 完全一致，零领域定制）：

1. **A1 策略归还：~200 词描述性系统提示（无规则、无运行时提醒）**
   - 仅客观说明循环机制、`bash` 接口、`transcript.json` 编辑方式与每轮状态栏格式，明确告知“Nothing else is decided for you”，不规定工作流（如 Research→Strategy→Execution），不限制工具优先级，也不注入任何 mid-run `<system-reminder>`。

2. **A2 执行归还：单一自定时原语 `bash(command, timeout_s?)`**
   - 取消所有文件读写/搜索/补丁/GUI MCP 封装工具，只保留图灵完备的 `bash -lc` 执行入口；无工具调用回复即自然终止任务。
   - **模型自主设定超时**：默认 `timeout_s=120`，模型可根据任务负载在 `1–86,400` 秒范围内自由指定单条命令超时（例如为长时间科学仿真设置 `timeout_s=1800`），避免硬编码超时导致的反复轮询。
   - 模型得以在问题最自然的抽象层级上动态编写 Python 脚本、管道或批处理自动化工具（如 `pdftotext` + `grep/sed`、`pyautogui` 批量脚本）。

3. **A3 记忆归还：原生格式可编辑文件 `transcript.json` + 每轮资源状态栏（Meter）**
   - 每轮结束后，harness 将当前活跃对话历史按模型提供方的**原生 API 消息 schema** 序列化写入 `$FREEHAND_SESSION/transcript.json`（默认 `/freehand/transcript.json`）。模型可直接用 `bash` 检视、裁剪、压缩或重组历史轮次与冗长输出；若编辑导致格式非法或被 API 拒绝，harness 自动回滚并返回错误反馈。
   - **无专用视觉工具的多模态检视**：由于 `transcript.json` 采用原生 schema，模型在 GUI/科学任务中可通过 `bash` 将裁剪后的截图 base64 编码为原生图像块（OpenAI `input_image` / Anthropic `image` / Chat Completions `image_url`）直接插入 `transcript.json`，在下一轮查看并在用完后主动删除，避免图像堆积触碰 API 限制（32 MB / 50–100 图）。
   - **仪表盘替代规则（Meter instead of rules）**：每轮末尾追加一行状态栏（`[harness] turn <t> | context <c> tokens | total in <i> (cached <k>) out <o> | \$<d> | <m> min elapsed`），只汇报资源现状而不下达压缩指令。

## Key Results
实验覆盖 5 个跨领域 benchmark——Terminal-Bench 4（63 题，5 轮）、Terminal-Bench Science（70 题，3 轮）、Agents’ Last Exam（ALE，105 题，3 轮）、OSWorld 2.1（108 个 Ubuntu GUI 任务，3 轮）与 AutomationBench（600 个企业工作流任务，2 轮）——在 GPT-6-astra、Claude Opus 5.5 与 Gemini 4 Carbon（高推理强度）上共执行 191 个前沿评测轮次（另含 30 轮低阶模型对比与 440 次受控同机锁步重跑）：

- **全面超越第一方与第三方 harness（11/11 设置严格占优）**：
  - 相对各模型自带的第一方 harness（Codex、Claude Code、Gemini CLI），Freehand 在全部 11 个设置上得分均更高、成本均更低，宏平均提升 **+5.1 pp**（95% CI [+3.3, +7.0]，p < 0.001），任务均价降低 **45.4%**（\$3.89 vs. \$7.14，p < 0.001）。
  - 在 GPT-6-astra 与 Claude Opus 5.5 的 10 个共同设置上，Freehand 均分 **63.2%**、均价 **\$3.41**、归一化净耗时 **31.7 min**，全面优于第一方（58.4% / \$6.48 / 33.0 min）、Pi（59.3% / \$4.59 / 36.5 min）、DeepSeek Harness（57.4% / \$13.31 / 35.2 min）与 OpenCode（56.8% / \$5.06 / 32.0 min）。即便对抗性地在每个设置中选取最强 baseline，Freehand 仍领先 +2.7 pp 且成本低 36.9%（均 p < 0.001）。
- **无 GUI MCP 工具反超全套桌面 GUI 栈（OSWorld 2.1）**：
  - 仅凭单 `bash` + `transcript.json` 插图，Freehand 在 OSWorld 2.1 上取得 **76.2%**（\$4.51，12.0 min，GPT-6-astra；Codex 为 68.3% / \$15.33 / 23.2 min）与 **80.1%**（\$2.09，15.5 min，Claude Opus 5.5；Claude Code 为 74.9% / \$4.47 / 28.2 min），以不到一半的成本和约一半耗时显著领先接入官方桌面 GUI MCP 的所有基线。
- **受控 5 路同机锁步重跑验证速度优势**：
  - 在相同硬件、同一 API 端点与同一时间窗口下的 44 个共同任务（440 trials）锁步验证中，Freehand 平均耗时 **6.25 min（1.00×）** 且得分最高（69.1%），其余四个 harness 慢 **17%–62%**（Pi 1.17×、Codex/Claude Code 1.22×、DeepSeek Harness 1.28×、OpenCode 1.62×）。
- **消融实验与极简基线对比（归还控制权 ≠ 简单删工具）**：
  - 在 Freehand 内部移除上下文自管理并换回 90% 阈值自动压缩（`w/o Self-Management`），ALE（67.7% vs. 67.5%，TOST ±3 pp 等效）与 TB4（56.8% vs. 57.1%）准确率基本不变，但成本上升 18%（\$2.43 vs. \$2.06）与 5%（\$3.52 vs. \$3.34）。
  - 保留 Freehand 循环与上下文自管理但恢复 Codex 的 prompt 与专用工具集（`+Codex Prompt+Tools`），ALE 降 3.8 pp（67.5% → 63.7%）且成本暴涨 +67%（\$2.06 → \$3.44），TB4 降 2.5 pp（57.1% → 54.6%）且成本涨 +52%（\$3.34 → \$5.07）。
  - 同样仅暴露 `bash` 但保留 6 步 SWE 清单与硬编码 30 s 超时的 `mini-swe-agent`（v2.4.6）在 TB4 上落后 Freehand 3.5 pp（53.7% vs. 57.1%）且成本高 30%（\$4.33 vs. \$3.34），其 30 s 超时打断了 60%（38/63）的任务；Freehand 在 TB4/ALE 上亦优于 `Terminus-2` 与 `DeepSeek Harness Minimal`（附录 I）。
- **从 Crutch 到 Cage 的能力反转（低阶模型对照）**：
  - 在 TB4 上换用低阶模型时，第一方 harness 全面反胜：GPT-6 Sol（Codex 34.9% vs. Freehand 29.2%，−5.7 pp）、Claude Sonnet 5.5（Claude Code 41.6% vs. 34.9%，−6.7 pp）、DeepSeek V4.1 Flash（DeepSeek Harness 28.9% vs. 23.8%，−5.1 pp）。配对 DiD 交互检验在 Claude 家族（+13.7 pp，p < 0.001）、GPT-6 家族（+8.3 pp，p_perm = 0.052/0.053，p_t = 0.044）与合并两家族（+11.0 pp，p < 0.001）上直接证实了能力×harness 反转。
- **敏感性与行为机制**：
  - 剔除所有因 API payload/图像上限或分类器拒答致命终止的任务后（附录 C 表 5），Freehand 仍在 10/10 设置领先第一方（+4.3 pp）、OpenCode（+4.8 pp）、DeepSeek Harness（+5.5 pp）及 Pi（+2.4 pp）。
  - 轨迹分析显示：上下文编辑率随任务跨度自适应增长（AutomationBench 0.2–2.2% → TB-Science 58.6–64.3% → OSWorld 2.1 77.8–91.7%）；且仅将 Codex 系统提示换入 Freehand 即可在良性结构生物学任务 `zdock` 上导致 10/10 次 Turn-1 误拒（原版 Freehand 10/10 通过）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 全部 11 个前沿模型-benchmark 设置上，Freehand 11/11 超越第一方 harness，宏平均高 +5.1 pp（p<0.001），任务均价降 45%（\$3.89 vs. \$7.14，精确降幅 45.4%，p<0.001） | number / comparison | Abstract (p. 1); Sec. 4.2 (p. 6); Table 2 (p. 8); App. G.2 (p. 26); Table 10 (p. 27) | "Freehand improves accuracy by +5.1 pp on average ... while cutting mean per-task cost by 45% (\$3.89 vs. \$7.14" | source-verified |
| C2 | 在 10 个 GPT-6-astra 与 Claude Opus 5.5 设置上，Freehand 均分 63.2%、\$3.41、31.7 min，全面优于第一方（58.4%/\$6.48/33.0 min）、Pi（59.3%/\$4.59/36.5 min）、DeepSeek Harness（57.4%/\$13.31/35.2 min）与 OpenCode（56.8%/\$5.06/32.0 min） | number / comparison | Sec. 4.2 (p. 6); Fig. 3 (p. 7); Table 2 (p. 8) | "Freehand scores 63.2% against 58.4% for first-party harnesses, 59.3% for Pi, 57.4% for DeepSeek Harness, and 56.8% for OpenCode, at \$3.41 per task" | source-verified |
| C3 | OSWorld 2.1（108 题，3 轮）上 Freehand 刻意移除桌面 GUI MCP 工具仅用 bash + transcript.json 插图，在 Astra（76.2%/\$4.51/12.0 min vs. Codex 68.3%/\$15.33/23.2 min）与 Opus（80.1%/\$2.09/15.5 min vs. Claude Code 74.9%/\$4.47/28.2 min）均大幅领先 | number / benchmark-setting | Sec. 3 (p. 6); Sec. 4.2 (p. 6); Table 2 (p. 8); App. C (p. 19) | "Freehand intentionally omits all domain-specific MCP tools and operates through its single bash interface alone" | source-verified |
| C4 | 受控 5 路同机同 API 锁步重跑（44 共同任务、440 trials）中，Freehand 最快（6.25 min，1.00×）且得分最高（69.1%），其余 4 个 harness 慢 17–62%（Pi 1.17×、Codex/CC 1.22×、DeepSeek 1.28×、OpenCode 1.62×） | number / comparison | Abstract (p. 1); App. H.2 (p. 31); Table 15 & Table 16 (p. 32) | "Freehand is the fastest harness overall (6.25 min, 1.00×) while simultaneously achieving the highest average score (69.1%), ahead of Pi (7.24 min, 1.17×)" | source-verified |
| C5 | Freehand 内部消融（GPT-6-astra）：去掉上下文自管理准确率不变（ALE 67.7% vs. 67.5% TOST 等效；TB4 56.8% vs. 57.1%）但成本涨 18%/5%；恢复 Codex prompt+工具导致 ALE 降 3.8 pp（+67% 成本）、TB4 降 2.5 pp（+52% 成本） | causal-mechanism / number | Sec. 5.2 & Fig. 4 (p. 9); Table 7 (p. 23); App. G.4 & Table 13 (p. 28–29) | "on ALE, accuracy falls by 3.8 pp from 67.5% to 63.7% at +67% cost (\$2.06 → \$3.44)" | source-verified |
| C6 | TB4 上仅提供 bash 但保留 6 步模板与硬编码 30 s 超时的 mini-swe-agent（v2.4.6）落后 Freehand 3.5 pp（53.7% vs. 57.1%）且成本高 30%（\$4.33 vs. \$3.34），30 s 超时打断 60%（38/63）任务 | comparison / benchmark-setting | Sec. 4.1 (p. 6); Table 2 (p. 8); Sec. 5.2 (p. 9–10); Sec. 5.4 (p. 11) | "mini-swe-agent trails Freehand by 3.5 pp (53.7% vs. 57.1%) at 30% higher cost (\$4.33 vs. \$3.34)" | source-verified |
| C7 | TB4 上低阶模型完全反转（GPT-6 Sol −5.7 pp、Sonnet 5.5 −6.7 pp、DeepSeek V4.1 Flash −5.1 pp）；DiD 交互检验确认 Claude +13.7 pp（p<0.001）、GPT-6 +8.3 pp（p_perm=0.052/0.053，p_t=0.044）、合并 +11.0 pp（p<0.001）反转 | causal-mechanism / number | Sec. 5.2 & Fig. 5 (p. 10); Table 8 (p. 23); App. G.4–G.5 & Table 14 (p. 29–30) | "net reversal of +13.7 pp ... p < 0.001 ... +8.3 pp ... sign-flip p = 0.053, paired t-test p = 0.044 ... +11.0 pp" | source-verified |
| C8 | 仅将 Codex 系统提示换入 Freehand（不含任何生物安全条款）即在良性任务 `zdock` 上触发 10/10 次 Turn-1 误拒，而原版 Freehand 10/10 通过 | causal-mechanism / number | Fig. 7d (p. 12); Sec. 5.4 (p. 12–13); App. F (p. 24) | "swapping in only Codex’s system prompt—despite zero biosecurity clauses—triggers Turn-1 refusals in 10/10 runs vs. 10/10 passes in unmodified Freehand." | source-verified |
| C9 | 剔除任意 harness 出现 API payload/图像上限或分类器拒答致命终止的任务后，Freehand 仍在 10/10 设置领先第一方（+4.3 pp：64.0% vs. 59.7%）、OpenCode（+4.8 pp）、DeepSeek Harness（+5.5 pp）及 Pi（+2.4 pp，8 胜 1 平 1 负） | benchmark-setting / number | App. C (p. 19–20); Table 5 (p. 21) | "Freehand retains its lead in 10/10 settings against first-party harnesses (+4.3 pp macro average), OpenCode (+4.8 pp), and DeepSeek Harness (+5.5 pp)" | source-verified |
| C10 | Freehand 开源地址为 `https://github.com/microsoft/FreeHand`，静态 prefix 仅 ~0.35K tokens（~200 词 prompt + `bash(command, timeout_s?)`，默认 120 s、可选 1–86,400 s），对比主流 harness 的 ~1.2K–15.1K tokens 与 4–34 个默认工具 | license-code | Page 1; Table 1 (p. 4); Sec. 3 (p. 5); App. B (p. 18–19) | "default timeout is 120 seconds (from config.json); the model may specify any duration between 1 and 86,400 seconds" | source-verified |

## Strengths & Weaknesses

### Strengths
1. **第一性原理级别的范式洞察与干净抽象**：没有陷入“再造一个更精巧的 harness / 自动搜索 harness”的军备竞赛，而是直指“谁在何时做决定”的本质——把 harness 干预拆解为策略（A1）、执行（A2）、记忆（A3），并指出“删规则还不够，必须把对应的杠杆（自定时 bash、原生可编辑 transcript、资源 meter）交还给模型”。用原生格式 `transcript.json` 统一记忆裁剪与多模态看图尤为优雅。
2. **极高水准的实证与统计严谨度**：5 大跨领域 benchmark、3 家前沿模型、191 轮主实验 + 30 轮低阶模型对照 + 440 次受控同机锁步重跑；采用了任务级配对置换检验、两层 cluster bootstrap、Holm–Bonferroni 多重校正、TOST 等效检验、DiD 能力反转交互检验、留一 benchmark 敏感性以及剔除 API 上限/拒答任务的敏感性分析，有效回应了“是否只是工程差异/单 benchmark 巧合/API 报错红利”的质疑。
3. **对 GUI Agent / Computer-Use 领域的直接冲击**：OSWorld 2.1 的结果表明，在具备 shell 与显示访问权的桌面环境中，给前沿模型挂载 20+ 个原子 GUI MCP 工具反而会把它锚定在低效的逐帧点击-截屏循环中；而纯 `bash` + 脚本化 `pyautogui` + 按需裁剪截图插入上下文实现了准确率、成本与速度的三重碾压。

### Weaknesses & Open Questions
1. **强依赖 Unix Shell 与完全沙箱环境，难以直接覆盖纯图形/无 Shell/多用户交互场景**：Freehand 的前提是环境提供一个受容器/VM 强隔离的完整 shell。对于移动端（iOS/Android 无完整 shell）、纯浏览器 SaaS 无后台脚本接口、或需要与人类持续协作/细粒度审批（human-in-the-loop oversight）的生产工作流，Freehand 尚未验证其边界；文末也坦承安全边界完全移交 OS 沙箱，但在真实桌面共享环境下的权限最小化与误操作恢复机制仍是开放问题。
2. **上下文自管理对准确率的直接增益有限，主要贡献在成本**：消融实验显示，去掉 `transcript.json` 自管理换回 90% 自动压缩后，ALE 与 TB4 的得分几乎无变化（67.7% vs. 67.5%；56.8% vs. 57.1%），且在 TB4 上的成本降幅仅 5%（p=0.132）。核心准确率与成本红利主要来自 A1/A2（去掉厚重 prompt 与专用工具），A3 的价值更多体现在超长程科学计算与多图 GUI 任务中防爆上下文。
3. **跨模型与低阶能力边界尚未绘制完整相变曲线**：低阶模型对比仅在 Terminal-Bench 4（63 题）上完成，且所有主实验均固定在 `reasoning_effort = high`；对于中等推理预算（low/medium effort）、开源权重模型、以及“模型能力多强时 crutch 会翻转为 cage”的精确阈值，目前仍缺乏系统刻画。此外，Claude Opus 5.5 评测中沿用了 Claude Code 式的分类器拒答 fallback（回退至 Opus 5 / Opus 4.8），虽在敏感性表中排除了致命拒答影响，但该机制本身仍属于隐式运行时策略。
4. **Prompt Cache 局部失效权衡**：修改 `transcript.json` 会打断前缀缓存（prefix cache），虽然在超长轨迹上净收益为正，但模型目前缺乏显式缓存命中位置信息，频繁小步修改可能产生次优的缓存重建开销。

## Mind Map
```mermaid
mindmap
  root((Freehand))
    Problem
      Mainstream harnesses fix A1/A2/A3 presets before seeing task
      Crutch for weak models becomes cage for frontier models
      Fixed timeouts, tool bloat, heavy prompts inflate cost & cause errors
    Method
      A1: ~200-word descriptive prompt, no rules or reminders
      A2: Single self-timed bash(command, timeout_s?) primitive
      A3: Editable native-schema transcript.json (pruning + base64 image view)
      Meter: One-line per-turn context/token/cost/time footer
    Results
      11/11 frontier settings beat 1st-party (+5.1 pp, -45% cost)
      OSWorld 2.1 GUI without MCP: 76.2% Astra / 80.1% Opus
      5-way lockstep rerun: fastest (1.00x vs. 1.17-1.62x)
      Ablations: A1/A2 drive accuracy & bulk cost; A3 cuts long-horizon cost
      Crutch-to-cage reversal on lower-tier models (DiD +11.0 pp pooled)
```

## Notes
- 项目主页：`https://microsoft.github.io/FreeHand/`；代码仓库：`https://github.com/microsoft/FreeHand`（属于典型系统/基建类 harness 工作，落库时可在日志标记 `repo_candidate: https://github.com/microsoft/FreeHand`）。
- 值得与 CUA / GUI Agent 方向进一步对照：OSWorld 2.1 上“纯 shell + 脚本化 GUI 操作 + 按需裁剪截图注入上下文”大幅领先传统 GUI MCP 动作空间，这直接挑战了当前许多 CUA 框架围绕固定原子鼠标/键盘工具与每步全屏截图设计的默认范式；后续可进一步考察在**无 shell 权限的纯视觉 GUI 环境**下，Freehand 的 A1/A3 原则是否依然成立。
