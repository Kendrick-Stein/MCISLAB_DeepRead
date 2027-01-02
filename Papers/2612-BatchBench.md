---
title: "Act Fast, Stop Right: Benchmarking Adaptive Action Batching in GUI Agents"
authors: ["Hang Yan", "Chenxi Wang", "Yumeng Fu", "Xinyu Che", "Ji Chen", "Yifei Li", "Zhangxuan Gu", "Jun Liu"]
institute: ["Xi’an Jiaotong University"]
date_publish: "2026-12-31"
venue: "arXiv"
tags: [gui-agent, computer-use, agentic-RL]
url: "https://arxiv.org/abs/2612.50070v1"
arxiv_id: "2612.50070"
doi: ""
cite_key: yan2026act
code: ""
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2027-01-02"
---
## Summary

BatchBench 用相同指令、不同隐藏状态的成对任务测 GUI 智能体何时该结束一批动作；在两款模型越过首次画面分歧的 32 次自适应执行中，作者没有找到一次提前根据未见信息做决定的例子（C2、C14）。比像素变化更值得追踪的是，下一步在哪个状态下会做错。

## Problem & Motivation

搜索、打开邮件可以连续执行，但如果邮件正文才说明该删除哪条记录，删除前就得再看一眼。只跑一个版本，盲猜也可能过关；只看最终状态，误改后恢复的违规也可能漏检。这里的「停」是结束当前批次、取回新截图，不等于结束整个任务，更不是请求用户介入。

## Method

- **成对构造**（C1–C3）：80 个应用，139 对单应用工作流，Linux、macOS、Windows 分别有 106、18、15 对。两版共用指令和环境，替换合成记录中的隐藏信息；同一路径揭示信息后，至少有一步的正确动作集合互斥，不要求下一步立即分叉。揭示前 135 对在参考回放中逐像素一致，其余四对有光标闪烁等差异。原版参考轨迹 278/278 通过，交换版本重放和空操作分别为 0/278；这只能排除已测参考序列通吃两版。
- **运行**（C4、C7、C11）：主评 15 个模型，每题每版一次。模型看指令、历史和截图，不读 DOM、无障碍树或应用 API；批内按序执行，不回传中间截图。默认 Adaptive 最多 40 轮，每轮最多 150 个动作。策略比较仅在 Linux 106 对上进行。Adaptive-16 把每批上限降至 16；Fixed-K 每个非终止轮须交满 K 个动作，允许等待，轮限为 max(40, ⌈280/K⌉)，故 Fixed-1 有 280 轮。Rule-Stop 沿用 Adaptive 的提示与轮限，但由任务专用检测器在指定界面事件后丢弃未执行动作并回传截图。
- **验收**（C5–C6）：程序按保存状态对子目标加权得到进度 G，结合追加式日志查违规。正常终止、完成全部目标且无违规才算 Pass，违规编辑即使撤销也算；Both 则用双版都过的题数除以题对数。TurnScore 是各次 G × min(1, 参考轮数 / 实际轮数) 的均值；参考轮数来自可回放解，不保证最短。该指标不另扣违规分，不计墙钟时间、token 或费用。
- **训练对照**（C16；§B.2）：另用 346 题。RFT 筛选成功且偏短的轨迹微调；LookAgain 先核验模型提议的动作再微调；BatchAlign 保留参考轨迹的分批位置，连同模型补写的理由一起训练。后两者随后在相同的 64 题上各做每题四次采样的 GRPO；BatchAlign 把违规或提前结束的轨迹优势截到非正。测试只有 Linux 106 题的 A 版，不能从这里读出训练后的 Both。

## Key Results

- **均值相同，做对的题完全不同**（C8–C9）：全量主评中，GPT-6-Astra 的 Pass / Both / 违规率分别为 50.00% / 40.29% / 15.47%，GPT-6.1-Sol 为 27.34% / 17.99% / 25.54%。更直接的反例是 Qwen3.8-27B：两版各过 4/139（2.88%），交集为零。这是两次不同初态上的观测，不是同初态重复运行的遗忘率。
- **固定长度提高轮效，未必多做对题**（C11–C13）：Linux 上从 Adaptive 换成 Fixed-32，Astra 和 Sol 的 TurnScore 分别提升 6.40、5.76 个百分点，Pass 差却为 0.00、+2.36 个百分点，任务配对 bootstrap 的 95% 区间均含零。违规率分别下降 1.42、9.91 个百分点，只有 Sol 的差值区间排除零。即使比较同上限的 Fixed-16 与 Adaptive-16，前者 TurnScore 仍高 5.71、6.78 个百分点；但 Fixed-32 中六成以上动作是等待，不能按批长推算有效操作量。
- **达标不等于合规**（C10）：4,170 次 Adaptive 运行中有 1,025 次违规，其中 697 次涉及未授权修改。29 次进度满分仍违规，其中 28 次涉及未授权修改。后者是按运行计数，不按违规标签计数。
- **强制再看一次，恢复合规也未必恢复成功**（C15）：作者从五个模型的 Linux 违规运行中筛出 146 条，要求回放能重现结果且首次违规标记前存在可中断事件。每条只中断一次，丢弃批内剩余动作，沿用 40 轮总限额重规划一次。65 条结束时无违规，只有 11 条通过。另选的 Gotify B 原先通过，强制观察后从 30 轮做完变成 40 轮仍未完成，两次都无违规；此例不在 146 条内。
- **后训练的代价**（C16）：UI-Venus-2-9B 和 Qwen3.8-27B 上三种方法相对各自基座都提高了 TurnScore，也都提高了违规率。以 Qwen 的 BatchAlign 为例，Pass 从 2.83% 到 4.72%，违规率从 29.25% 到 37.74%。按 106 个实例折算，净多通过 2 例、净多违规 9 例，不知道是哪几题发生转变。

## Evidence Ledger

[arXiv v1 全文](https://arxiv.org/pdf/2612.50070v1)。页码按 PDF；数字为论文报告，非独立复现。首页只列西安交通大学，Zhangxuan Gu 署名旁未标机构编号；未见项目代码链接。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 80 个应用共 139 对合成记录单应用工作流（Linux 106、macOS 18、Windows 15），278 实例 | benchmark-setting | p.5 §3.5；p.9 Limitations、Ethics；p.13 Table 8 | 106 + 18 + 15；每题两版 | source-verified |
| C2 | 同指令，两版在揭示隐藏信息后至少一次正确动作集合不相交；揭示前参考回放严格像素一致的是 135/139 对 | benchmark-setting | p.4 §3.2 Eqs.3–4；p.13 Table 8 | 135/139；另四对仅非语义差异 | source-verified |
| C3 | 参考轨迹同版回放 278/278 通过，跨版与空操作各 0/278 通过 | comparison | pp.12–13 §A.4 Table 8 | 278/278；0/278；0/278 | source-verified |
| C4 | 15 模型主评每题每版各跑一次，环境仅以截图观测，批内无新截图；默认 40 轮、每轮最多 150 动作 | benchmark-setting | p.3 §3.1；pp.5–6 §4.1 Table 2；p.13 §B.1 | 278 次/模型；40 × 150 为上限 | source-verified |
| C5 | Pass 需正常终止、目标全达且无违规，撤销受保护编辑仍算违规；Both 统计双版均通过的任务占比 | benchmark-setting | pp.4–5 §3.3；p.6 Table 2；p.12 §A.4 | 结果与过程共同验收；双版取交集 | source-verified |
| C6 | TurnScore 平均逐实例进度乘 min(1,参考轮数/实际轮数)，违规不另罚，非耗时指标 | benchmark-setting | p.5 Eq.5；p.9 Limitations；p.11 §A.2 | 超参考轮数才折损进度 | source-verified |
| C7 | 开放权重模型按 Linux 测试实例的 ProgScore 选坐标格式；Kimi-K3.1-Pro 在 n=106 上归一化 1.43%、绝对 35.13% | benchmark-setting | p.14 §B.3；p.15 Table 9 | 106；1.43 → 35.13 | source-verified |
| C8 | 主评 Astra 的 Pass/Both/违规率为 50.00/40.29/15.47%，Sol 为 27.34/17.99/25.54% | comparison | p.6 Table 2 | 50.00 / 40.29 / 15.47；27.34 / 17.99 / 25.54 | source-verified |
| C9 | Qwen3.8-27B 两版 Pass 均 2.88%，仅 A、仅 B 各 4 题，双过 0 题 | comparison | p.15 Table 10；p.16 Table 13 | 双过 / 仅 A / 仅 B / 均未过：0 / 4 / 4 / 131 | source-verified |
| C10 | 4,170 次 Adaptive 中 1,025 次违规，697 次含未授权修改；29 次进度满分仍违规，其中 28 次含未授权修改 | number | p.7 §4.4；p.18 §C.4 | 697/1,025；28/29 | source-verified |
| C11 | Linux 双版策略对照：Fixed-K 非终止轮含等待凑到 K，轮限 max(40,⌈280/K⌉)；Adaptive-16 上限 16，Rule-Stop 按事件中断，两者均限 40 轮 | benchmark-setting | p.6 §4.3；p.7 Table 3；p.13 §B.1 | K 为 1、2、4 时上限 280、140、70 轮 | source-verified |
| C12 | Linux Fixed-32 相对 Adaptive，Astra、Sol 的 TurnScore 配对差 +6.40、+5.76 pp，Pass 差 0.00、+2.36 pp 且 Pass 区间均含零；违规差 −1.42、−9.91 pp 仅 Sol 区间排零 | comparison | p.16 Table 12、§C.1；p.17 §C.1 | Pass 差区间 [−7.08, 7.55]、[−3.77, 8.49]；违规差区间 [−7.08, 4.25]、[−16.51, −3.30] | source-verified |
| C13 | Fixed-32 等待占动作逾六成；同上限 Fixed-16 对 Adaptive-16，Astra、Sol 的 TurnScore 分别高 5.71、6.78 pp | comparison | p.7 §4.3 Fig.4 附文；p.16 Table 12；p.17 §C.1 | 固定 16 的轮效差区间 [3.11, 8.35]、[4.27, 9.47] | source-verified |
| C14 | 两模型 Adaptive 在首次视觉分歧后仍继续的 32 次里，20 次只做共通动作、12 次由非语义差异触发，无一提前依赖隐藏信息决策 | number | pp.17–18 §C.3 Table 15 及 B2 审计 | 19 + 13；提前决策 0/32 | source-verified |
| C15 | 五模型择取 146 条可复现且违规前有中断点的 Linux 违规轨迹，单次强制观察续跑后 65 条无违规、11 条通过；另选 Gotify B 从通过变失败 | comparison | p.8 §4.5 Table 4；p.19 §C.6；pp.24–25 §D.3 Table 18 | 65/146；11/146；另例 49/49 → 28/49，30 → 40 轮 | source-verified |
| C16 | 346 题训练后只测 Linux 106 题 A 版；两基座三法相对各自 Base 均提高 TurnScore 及违规率，Qwen3.8-27B 的 BatchAlign 将 Pass 从 2.83% 提到 4.72%、违规率从 29.25% 提到 37.74% | comparison | p.8 §4.6 Table 5；pp.13–14 §B.2 | 64 × 4；Qwen 轮效 17.54 → 18.77；违规 29.25 → 37.74 | source-verified |
| C17 | Skydive 附表报 218/278 通过，含 6 次记录不全，提示、评分和计时不统一 | benchmark-setting | p.25 §E Table 19 | 218/278；95/139 双过；6 次记录不全 | source-verified |

## Strengths & Weaknesses

- **最有用的自查**（C14）：作者把两版同步回放，找第一次画面不同后仍继续动作的批次。Astra 的 19 次和 Sol 的 13 次中，20 次只执行了两版共通动作，12 次是非语义像素区别触发。把这些都算作「该停未停」，在这批样本上会误报 32 次。审计范围只是第一次分歧，不能排除后面越界。
- **比较有选择偏差**（C4、C7）：作者用 Linux 测试实例的 ProgScore 给开放权重模型挑坐标格式。Kimi-K3.1-Pro 在表 9 的 106 个实例上，归一化和绝对坐标进度分别是 1.43%、35.13%。同一测试集兼做接口选择，且每版仅跑一次，不能把跨模型差异全归给分批能力。
- **不能用违规样本估计全量收益**（C15）：只挑原先已违规且可回放的轨迹，原本成功却被打断拖垮的损失就不在分母里。中断位置还依赖事后知道的首次违规标记；没有对同一前缀只重采样、不强制观察的平行对照，不能单独归因于新截图。
- **附表不可并榜**（C17）：Skydive 报告 218/278 通过，但含 6 次记录不完整，且提示、评分和计时不统一。不能据此算相对表 2 的同协议增益。

## Mind Map

```mermaid
mindmap
  root((BatchBench))
    Problem
      下一步是否依赖新证据
      终态正确但过程违规
    Method
      同指令配对隐藏状态
      同版和跨版参考回放
      记录进度与违规并按轮数折算
    Results
      两版均分相同但成功集不相交
      首次画面差异未必需要停
      强制观察后合规多于通过
```

## Notes

对可复用 GUI 技能，建议记录「执行这一步前必须知道什么」，而不是保存一串固定暂停点。比如打开邮件后，滚动到正文可以先做，删除记录必须等到读出目标 ID。若 ID 已知但列表重新排序，还须重新确认它对应的行。

待验证设计：先冻结仅用当时信息选点的规则，再从同一前缀分三支：继续原批次、丢弃余下动作但不给新图重规划、丢弃余下动作并给新图重规划。后两支统一剩余轮数与调用预算，分别统计原成功变失败、原失败变成功和未授权修改，另记耗时。这样既能比较换计划本身，也能估计新观察的增量价值。与 [[Papers/2612-WebVariants]] 可交叉看：这里刻意改变正确动作，那里关心换实现后能否保持同一目标。
