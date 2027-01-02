---
title: "Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents"
authors: ["Reshabh K Sharma", "Gaurav Mittal", "Yu Hu"]
institute: ["University of Washington", "Microsoft"]
date_publish: "2026-12-31"
venue: "arXiv"
tags: [computer-use, gui-agent]
url: "https://arxiv.org/abs/2612.50281v1"
arxiv_id: "2612.50281"
doi: ""
cite_key: sharma2026procedo
code: "https://github.com/reSHARMA/Procedo"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2027-01-02"
---
## Summary

Procedo 从同一任务的成功轨迹提取共同经过的屏幕，用它们定位失败进度，另用路线距离提示值得复查的成功轨迹。最有用的反例是两次等长、均通过验收的操作中，一次还改写了用户未要求修改的数据；但等长人评并不支持把路线更接近参考直接解释为操作更好（C9–C10）。

## Problem & Motivation

OSWorld-Verified 的终态检查能告诉我们是否过关，却不能区分两次成功里谁绕了路，也不说明失败前走到了哪里。如果不用人工标注检查点，能否从过去的成功中辨认必经状态？这里的“必经”首先是参考图的性质，能否推广到下一条合法路线需要另证。

## Method

1. **同题建图（C2–C3）**。输入是指令、已有通过标签的截图和动作序列。先按任务确定哪些画面差别重要，两轮比较终屏，中间用分歧修订判据。以终屏等价边构图，取最大连通分量，故不要求任意两条都一致。至少三条入选；按智能体名称字母序留最后一条作正例检查，其余轨迹合并前缀树。视觉近同的状态直接合并，其他交给 GPT-5.2-chat 按任务判等。从初态通往某终态的每条图内路径都要经过的节点支配该终态，据此得到里程碑。
2. **分开算三种距离或进度（C6）**。成功时，A3 计对齐到支配子树最短根终路径所需的插入和删除，理想路径长为 L 时，Sopt = 1/(1+A3/L)。另报落在里程碑上的记录步占比 Spars。DTW 则将截图序列与合并状态图的**最长**根终路径动态对齐，以视觉差异计费，并按较长序列长度归一。失败时，D1 是按序覆盖的最长里程碑前缀占比，首个缺失节点给出排查位置。
3. **区分留出方式（C4–C5、C11–C12）**。上述每题留一条正例不同于评判通过与否时使用的全部未合并轨迹，后者还包括共识外正例及失败例。比较智能体过程指标另用 LOAO：删去被评分者的截图和独有节点，按他人轨迹重建边、重算路径；受评者仍参与过任务筛选、共识形成及合并决策。这里没有把整个新任务留出。

## Key Results

- **参考覆盖**：两档各 15 个智能体，其中 12 个两档都参加。15 步入选 27 题（21 题 Chrome），228 成功、148 失败；50 步入选 219 题，1,656 成功。严格中间里程碑仅覆盖 5/27、70/219 题；改成至少半数参考智能体访问，覆盖升至 21/27、131/219，但不再保证图内必经。去掉任务条件后，15 步仍入选的 23 题平均支配节点从 2.1 增至 7.7（C5、C13、C16）。
- **省步和相似会给出相反排序**：50 步 Claude-4-Sonnet 对 AutoGLM，A3 均值 11.93 对 8.26，DTW 0.136 对 0.280；分别取各自通过的 137 和 147 条，不是逐题配对。汇总成功轨迹时，A3 与长度的 Pearson r 为 0.991，LOAO DTW 为 0.05；后者题内 Spearman 均值却为 −0.18，不能称完全与长度无关（C7–C8）。
- **能发现偏离，不等于知道偏离好坏**：查 Etsy 登录信息一例，双方均 12 步通过、A3 均为 10，另存新条目的 OpenCUA-A3B 的 LOAO DTW 为 0.341，Claude-4-Sonnet 为 0.159。两位非作者盲评同题等长且 DTW 差至少 0.05 的 54 对成功轨迹，平均评分分出高下的 12 对中只 5 对偏好低 DTW；再限 Sopt 相同则为 4/8（C9–C10）。
- **验收看分母**：15 步未并入建图、终屏基线也覆盖的 187 条上，Procedo 与参考终屏匹配准确率均为 73.8%。前者召回更高、精确率更低，F1 为 67.1% 对 59.5%，差值的 95% bootstrap 区间含零。扩到未合并的 221 条，Procedo 准确率为 72.4%；把建图样本也算上才是 82.7%（C11–C12）。
- **进度与验收分离**：15 步失败里 26.4% 走完里程碑；50 步为 8.1%，但后者只在有中间里程碑的 70 题、542 条失败上统计，不能归因于放宽步数（C14）。固定轨迹仅换参考预算，共同 26 题上跨方向汇总有 17.4% 预测翻转（C15）。

## Evidence Ledger

[原文 v1](https://arxiv.org/pdf/2612.50281v1)；证据栏为表值或中文转述，非实验复现。首页标明第一作者来自 University of Washington，工作在 Microsoft 期间完成；另两位作者来自 Microsoft。代码仅记论文链接。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 作者列出代码链接 | license-code | pp.1–2 摘要、脚注1 | reSHARMA/Procedo | source-verified |
| C2 | 终屏两轮校准后取最大连通分量，至少三条，留字母序最后一条 | benchmark-setting | pp.15–16 A.2–4、Alg.1 | N−1 建图，1 留出 | source-verified |
| C3 | 视觉直接合并或按任务语义判等，提取支配节点 | causal-mechanism | pp.3–4 §2；p.17 C | GPT-5.2-chat | source-verified |
| C4 | LOAO 重建边与路径，不重做上游筛选与合并判断 | benchmark-setting | p.5 §4.1；p.11 Limitations | 保留全体共识 | source-verified |
| C5 | 两档各 15 个智能体，交集 12 个；15步21题属 Chrome；50步失败只计70题 | benchmark-setting | p.5 §4.1；p.17 C Table 3；p.20 D.2 | 27题 228/148；219题 1656，子集542 | source-verified |
| C6 | A3 看支配最短路，DTW 看合并最长路，D1 看有序前缀 | benchmark-setting | pp.4–5 §3；p.23 D.7 | 插删、视觉对齐、前缀比例 | source-verified |
| C7 | 50步 Claude-4-Sonnet 与 AutoGLM 各自成功集 A3/DTW 均值 | comparison | p.7 Table 1 | 137: 11.93/0.136；147: 8.26/0.280 | source-verified |
| C8 | 50步与长度汇总 Pearson 和题内平均秩相关不同 | comparison | p.8 §4.5；pp.23–24 Tables 8–9 | A3 0.991；DTW 样本内 −0.028，LOAO 0.05；题内 −0.18 | source-verified |
| C9 | 非作者两人评等长成功对，LOAO DTW 差至少0.05，低者胜数按非平对计 | comparison | p.6 §4.3；p.20 D.3 Table 6 | 54对 5/12；Sopt 持平 4/8 | source-verified |
| C10 | Etsy 同为12步、A3=10，另存条目者距离更大 | comparison | p.9 Fig.3 | 0.341 对 0.159 | source-verified |
| C11 | 15步23题187条，Procedo 与参考屏幕准确率均73.8% | comparison | p.7 Table 2 †、§4.4 | P 57.5/61.0；R 80.6/58.1；F1 67.1/59.5（%）；差值区间 [−0.05,0.21] | source-verified |
| C12 | 15步27题未合并221条与全部376条准确率/F1 | comparison | p.7 Table 2 ‡；p.22 D.5 Table 7 | 72.4/64.7、82.7/86.4（%）；全量 TP/FP/FN/TN 207/44/21/104 | source-verified |
| C13 | 严格与半数访问条件下的中间节点覆盖 | comparison | pp.8–9 §4.6；p.18 C.1 | 5/27、70/219 对 21/27、131/219 | source-verified |
| C14 | 失败中走完全部里程碑的比例，50步仅计保留中间节点题 | number | p.8 §4.6；p.24 D.8 | 148条 26.4%；542条 8.1% | source-verified |
| C15 | 共同 26 题中 12 题的树节点可双向匹配（非拓扑同构），互换参考后汇总17.4%判定改变 | comparison | p.26 D.11 Tables 11–12 | 15步 77.8→72.3%；50步 80.9→82.2% | source-verified |
| C16 | 去任务条件剩23/27题，共同集支配节点均值增大 | comparison | p.25 D.9 Table 10 | 2.1→7.7 | source-verified |

## Strengths & Weaknesses

- **强项**：把终态是否通过、路线是否常见、记录步是否精简分别呈现。等长对照给出了反面证据，限制了对 DTW 的解释。人评非平样本很少，不能由此断言人完全不在意偏离。
- **失效条件**：成功样本稀少时连参考都建不出；合法路线多时又可能只剩起终点。即使是高频节点，也可能只是多数智能体的共同习惯。截图相同还可能对应不同的持久化状态，附录 D.5 的 Chrome 配置就是一例。首个未匹配节点不一定是首个错误动作。
- **口径审计（本笔记复算）**：Table 7 对 148 条失败给出 44 条误通过，即 29.7%；§4.6 和 D.8 的 26.4% 对应约 39 条，相差 5 条，四舍五入解释不了。D.5 说明进度和二元判定分别计算；二元判定允许覆盖某条通往终态的路径。没有逐条对照，不能把 D1 满分直接当成判定通过，也不能断定是哪段实现出错。

## Mind Map

```mermaid
mindmap
  root((Procedo))
    Problem
      过关仍有副作用
      失败进度未知
    Method
      终屏共识与留出
      状态合并与支配树
      插删成本和视觉路线距离
    Results
      等长人评未显示低距离有优势
      严格中间节点覆盖有限
      参考改变会翻转判定
```

## Notes

**对技能维护的反例（推演，非论文实验）**：旧轨迹全走“菜单→导出对话框→完成”，新技能用快捷键直接到同一对话框，导出文件逐项相同。新技能可能跳过旧图的菜单里程碑；若把新路线纳入参考，菜单又可能消失。于是同一条轨迹不变，进度分也会变。附录 F.2 的增量奖励仍是设想，不宜直接用来筛掉新路线。

可与 [[Papers/2607-InteractiveRewardAgent]] 和 [[Papers/2612-WebVariants]] 联读：固定旧参考对比技能更新前后，再冻结轨迹仅替换参考，逐题分开记录行为变化和评分变化。文件内容与非目标改动独立查环境；对未见界面保留单独的测试集。这样才能区分有益捷径、真实副作用和参考变动。
