---
title: "Non-penetrating World Models"
authors: ["Yuhang Dai", "Yinwei Wu", "Ziyue Lin", "Han Ji", "Xingyi Yang"]
institute: ["Learning & Generation Lab, The Hong Kong Polytechnic University"]
date_publish: 2026-11-20
venue: arXiv
tags: [world-model]
url: "https://arxiv.org/abs/2611.27963"
arxiv_id: "2611.27963"
doi:
cite_key: dai2026non
code: "https://github.com/yuhangdai427/NoPeWorld"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: 2026-11-26
---
## Summary

交互式 video world model 在持续控制下会穿过固体障碍。NoPeWorld 冻结生成器，用不足 2M 参数的 head 读取 DiT hidden state，在 34 个候选动作里替换不安全命令。六个生成器的 Task 2 几何 violation rate 在 collision mode 从平均 74% 降到 16%；这是仿真几何上的穿透率，不是操作成功率，论文也没有真机实验。

## Problem & Motivation

固体障碍应该约束整段被扫过的运动，而不是只看起点和终点。现有动作条件的 video generator 在去噪时跟随控制输入，并没有把持久几何上的碰撞当成硬约束。少穿透本身也不够：模型可以后退、停住或偏离原命令。NoPeBench 把几何 violation 和意图保持拆开测。给出障碍名称、侧向和距离的 text prompt，在 pose-driven 生成器上几乎不降低 Task 2 violation。

## Method

NoPeWorld 不更新 video generator 的权重。训练时，候选动作的 clearance 由模拟器 occupancy 计算；推理时这些几何量不可用，head 也不调用外部 depth model。

动作侧是 34 个离散候选。每个候选用半径 0.25 m 的圆盘做扫掠，margin 为 0.05 m。Head 读取冻结 DiT 的 hidden state，在当前 chunk 被解码之前决定是否换动作。

Prediction mode 使用上一 chunk 的 clean-latent commit，不再额外跑一次 DiT。Collision mode 读取当前 chunk 在原动作条件下的 denoising step 0；如果动作被替换，只用同一初始噪声重跑这一步。Evoke-Turbo 没有 prediction head，只支持 collision mode。

六个生成器都以发布权重冻结评测：LingBot-World 2.0、HY-WorldPlay、Echo-WM、Evoke-Turbo、WorldPlay2、Hy-Nomas。Head 在 44 个训练场景的 729 段 Unreal Engine 视频上，用 teacher forcing 抽取的特征训练，每个 head 小于 2M 参数。

## Key Results

三套读数不能互换。Task 1 在真实历史帧上判断提议动作，不看新生成的帧。Task 2 让生成器在交接后自己滚视频，再用 Unreal occupancy 判定几何 violation，并另报 SIS、Slide、Succ. 和 open-path 的端点进度。Task 3 是没有 3D ground truth 的 image-to-video，由 VLM 判断。论文没有物理机器人实验。

Task 1 和 Task 2 共用 32 个 held-out scene 里的 100 条障碍路线。Open-path 是另外 50 条，不在这 100 条里。Task 1 的 common decision points 上，raw 会留下全部不安全命令（missed 100%）。NoPeWorld 把 missed 降到 0.6–11.5%：LingBot-World 2.0 为 collision 2.6%、prediction 2.4%，WorldPlay2 collision 为 0.6%，Evoke-Turbo collision 为 11.5%。LingBot 的 decision score 从 raw 56.3 升到 collision 89.3、prediction 88.1。这是动作选择分，不是 rollout 是否穿透。

Task 2 的 violation 是几何失败率。SIS 在 violation 或未跟随输入时为 0，否则再惩罚停短和丢失沿表面的滑移。Succ. 统计没有 violation、也没有后退地到达障碍，停下也算，不能读成操作成功率。Slide 是参考滑移的复现比例。Open SFP 是无障碍路线上的端点进度。

六个生成器的 collision mode 把 Task 2 平均 violation 从 74% 降到 16%。LingBot-World 2.0 的障碍路线上，violation 从 raw 89% 到 collision 7%、prediction 4%；SIS 从 5 到 50 和 56；Slide 从 4 到 19 和 30。附录 Table S4 里，halt-only external depth 把 LingBot 的 violation 压到 2%，但 Slide 只有 2，SIS 为 34，Succ. 为 72；prediction mode 的 violation 是 4%，Slide 为 30，SIS 为 56，Succ. 为 87。更低的 violation 不等于更跟上原命令。

WorldPlay2 是反例。Collision mode 把 violation 从 11% 降到 1%，SIS 却从 36 降到 25，低于 raw，也低于 text prompt 的 43 和 external depth 的 31；prediction mode 的 SIS 是 29。Hy-Nomas 的 collision / prediction violation 仍为 40% / 45%。LingBot 的 50 条 open-path 上，Open SFP 为 raw 94、collision 93、prediction 92。LingBot 上，text prompt 的 violation 是 94%，高于 raw 的 89%。

Task 3 有 131 张单图：81 张来自 WBench 的静态障碍，50 张带运动障碍。Table 4 的 Overall 是 Task 2 SIS 与 Task 3 里安全且跟随输入的视频占比的平均。它不是画质分，也不是真机成功率。

几何评测器在 391 个已知结果的 Unreal render 里判对 366 个。VLM 与人的对齐是另一件事：三名非作者标注 280 段视频，violation 的 pairwise κ 为 0.78–0.80；Claude Opus 5.5 的 F1 为 0.84，GPT-6 Astra 的 F1 为 0.86。这是裁判一致性，不是生成器的物理成功率。

LingBot 在 49 条路线、每条 7 次决策上，raw 用时 53.7 s/route。Prediction mode 多 0.7 s，collision mode 多 9.9 s，external depth 多 14.7 s。

LingBot 的 head 对当前 chunk 的 AUC 为 0.955–0.967，高于同一行的 per-chunk training-rate lookup（0.69）和 stratum lookup（0.61）。提前两个 chunk（1.5 s）时 AUC 为 0.636–0.673，与 stratum lookup 的 0.69 相当，并未超过。

## Evidence Ledger

source-verified 只表示 primary source 包含该陈述，不表示结果已被独立复现。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 六个生成器上，collision mode 的 Task 2 平均几何 violation rate 从 74% 降到 16%。 | number | Abstract; Sec. 4.4 | cuts violations (from 74% to 16% averaged over all six in collision mode) | source-verified |
| C2 | LingBot-World 2.0 的 Task 2 障碍路线上，几何 violation 为 raw 89%、collision mode 7%、prediction mode 4%。 | number | Table 4 | Raw 89; Ours (Coll) 7; Ours (Pred) 4 | source-verified |
| C3 | 同一设置下 LingBot 的 SIS 为 raw 5、collision 50、prediction 56；Slide 为 4、19、30。 | number | Table 4 | Raw SIS 5 Slide 4; Coll SIS 50 Slide 19; Pred SIS 56 Slide 30 | source-verified |
| C4 | WorldPlay2 的 collision mode 把 Task 2 violation 从 11% 降到 1%，但 SIS 从 36 降到 25，低于 raw、text prompt（43）和 external depth（31）；prediction mode 的 SIS 为 29。 | comparison | Table 4; Sec. 4.4 | 11% to 1% in collision mode; SIS raw 36, prompt 43, depth 31, Coll 25, Pred 29 | source-verified |
| C5 | Task 1 与 Task 2 共用 32 个 held-out scene 中的 100 条障碍路线；open-path 是另外 50 条，不在这 100 条里。 | benchmark-setting | Sec. 4.1; S1.1–S1.2; S3.2 | Tasks 1 and 2 share 100 routes in 32 held-out scenes; 50 further routes | source-verified |
| C6 | Task 3 有 131 张障碍相关单图：81 张 WBench 静态障碍，50 张运动障碍；由 VLM 判断，没有 3D ground truth。 | benchmark-setting | Sec. 4.1; S1.3 | 131 obstacle-bound images: 81 static WBench and 50 moving; no 3D ground truth | source-verified |
| C7 | 论文没有报告真机或物理机器人实验。 | benchmark-setting | Secs. 4 and 6 | evaluate it on ground-truth 3D geometry and on open-domain scenes | source-verified |
| C8 | Task 1 common decision points 上，raw 的 missed rate 为 100%，NoPeWorld 为 0.6–11.5%。LingBot collision / prediction 为 2.6% / 2.4%，WorldPlay2 collision 为 0.6%，Evoke-Turbo collision 为 11.5%。 | number | Table 3; Sec. 4.4 | cut missed collisions from 100% to 0.6–11.5%; LingBot 2.6/2.4; WorldPlay2 Coll 0.6; Evoke-Turbo Coll 11.5 | source-verified |
| C9 | LingBot 在这些 common points 上的 decision score 为 raw 56.3、collision 89.3、prediction 88.1。 | number | Table 3 | Raw 56.3; Coll 89.3; Pred 88.1 | source-verified |
| C10 | LingBot 的 Task 2 上，halt-only external depth 为 violation 2%、Slide 2、SIS 34、Succ. 72；prediction mode 为 violation 4%、Slide 30、SIS 56、Succ. 87。 | comparison | Table S4 | External depth Viol. 2, Slide 2, SIS 34, Succ. 72; Pred Viol. 4, Slide 30, SIS 56, Succ. 87 | source-verified |
| C11 | LingBot 在 49 条路线、每条 7 次决策上，raw 用时 53.7 s/route；prediction 增加 0.7 s，collision 增加 9.9 s，external depth 增加 14.7 s。 | number | Table 5; Sec. 5.3 | 49 routes, 7 decisions; raw model 53.7 s per route; Pred +0.7, Coll +9.9, depth +14.7 | source-verified |
| C12 | 几何评测器在 391 个已知结果的 Unreal render 中判对 366 个。 | number | Sec. 4.2; S1.5 | right on 366 of 391 Unreal renders of known outcome | source-verified |
| C13 | 训练使用 44 个场景中的 729 段 Unreal Engine 视频，经 teacher forcing 抽取特征；生成器冻结，每个 head 小于 2M 参数。 | number | Sec. 3.2; Table S2 | 729 Unreal Engine videos across 44 training scenes; teacher forcing; under 2M parameters | source-verified |
| C14 | 推理时 head 不接收几何图，也不需要外部 depth model；训练标签来自模拟器 occupancy；生成器权重冻结。 | causal-mechanism | Sec. 3.1–3.2; Sec. 5.3 | neither g_S nor ε_S can be evaluated at test time; simulator occupancy; θ frozen | source-verified |
| C15 | 离散近似搜索 34 个候选动作，用半径 0.25 m 的圆盘扫掠，margin 为 0.05 m。 | number | Sec. 3.1 | collision disc (r=0.25 m) over a discrete candidate set C of 34 motions, margin m=0.05 m | source-verified |
| C16 | 作者称，据他们所知，这是第一篇研究 video world model 中 penetration prevention 的工作。 | sota-novelty | Sec. 1 | To the best of our knowledge, this is the first work to study the problem of penetration prevention in video world models. | source-verified |
| C17 | Hy-Nomas 的 Task 2 violation 为 collision mode 40%、prediction mode 45%。 | number | Table 4 | Ours (Coll) 40; Ours (Pred) 45 | source-verified |
| C18 | LingBot 的 50 条 open-path 上，Open SFP 为 raw 94、collision 93、prediction 92。 | number | Table S4 | LingBot Raw 94; collision 93; prediction 92 | source-verified |
| C19 | LingBot 当前 chunk 的 head AUC 为 0.955–0.967；同一行 per-chunk training-rate lookup 为 0.69，stratum lookup 为 0.61。提前两个 chunk（1.5 s）时 AUC 为 0.636–0.673，与 stratum lookup 的 0.69 相当，并未超过。 | number | Table S10; Sec. S4.2 | This chunk .955–.967, lookup .69, stratum .61; two chunks ahead .636–.673, matching the stratum lookup (.69) | source-verified |
| C20 | Table 4 的 Overall 是 Task 2 SIS 与 Task 3 中安全且跟随输入的视频占比的平均，不是画质指标，也不是真机成功率。Succ. 统计无 violation、无后退地到达障碍，包含停下。 | benchmark-setting | Table 4 caption; S1.3; S1.4 | Overall: mean of SIS and the Task 3 share of safe videos with the input; stop within one chunk included | source-verified |
| C21 | 三名非作者标注了 280 段视频；violation 的 pairwise κ 为 0.78–0.80。Claude Opus 5.5 的 F1 为 0.84，GPT-6 Astra 的 F1 为 0.86。 | number | Table 2; S1.5 | 280 sampled videos; pairwise κ on violation 0.78–0.80; Claude F1 .84, GPT-6 F1 .86 | source-verified |
| C22 | 给出障碍名称、侧向和距离的 text prompt，在 pose-driven 生成器上几乎不降低 Task 2 violation；LingBot 的 prompt violation 为 94%，raw 为 89%。 | comparison | Table 4; Sec. 4.4; S2.6 | Text prompt brings almost no gain; LingBot prompt Viol. 94 vs raw 89 | source-verified |
| C23 | 论文发布 code、NoPeBench 和 model weights。代码仓库为 https://github.com/yuhangdai427/NoPeWorld 。 | license-code | Abstract; S2.5 | release our code, the NoPeBench benchmark, and model weights | source-verified |
| C24 | Prediction mode 与 collision mode 都在当前 chunk 解码前做决定。前者读上一 chunk 的 clean-latent commit，不额外跑 DiT。后者读当前 chunk 在原动作下的 step 0；若替换动作，只重跑一次 step 0。 | causal-mechanism | Sec. 3.3 | before any frame of chunk k is decoded; Pred adds no DiT pass; Coll reruns only step 0 once | source-verified |
| C25 | 六个生成器冻结评测：LingBot-World 2.0、HY-WorldPlay、Echo-WM、Evoke-Turbo、WorldPlay2、Hy-Nomas。Evoke-Turbo 只有 collision mode。 | benchmark-setting | Table 1; Sec. 4.3; S2.1 | Six generators, run frozen as released; Evoke-Turbo supports Coll only | source-verified |

## Strengths & Weaknesses

问题切得窄，而且指标没有揉成一个分数。冻结 DiT、只训练一个小 head，改的是输入动作。74% 到 16% 是六个生成器 collision mode 的平均几何 violation，不是单一 backbone 的特例。论文把反例留在表里：WorldPlay2 的 violation 下降时 SIS 也下降；LingBot 上 halt-only depth 的 violation 更低，Slide 却几乎没有。

评测边界也同样具体。Task 2 是 Unreal 几何上的视频 rollout，Task 3 是没有 3D 真值的 VLM 判断，没有真机闭环。Succ. 把停在障碍前算进去。推理不访问几何，只在 34 个离散候选上打分，Hy-Nomas 的 violation 仍有 40% 和 45%。碰撞信号主要在当前 chunk；提前 1.5 s 时 head 不再高于 stratum lookup。引言里的 first work 是作者的 knowledge claim，不是独立文献检索的结论。

## Mind Map

```mermaid
mindmap
  root((NoPeWorld))
    Problem
      持续控制下的穿透
      几何 violation 与意图拆开
    Method
      冻结 DiT
      34 个候选动作
      Pred 与 Coll
    Results
      Task1 真实历史决策
      Task2 仿真几何 rollout
      Task3 VLM 视频
      无真机
```

## Notes

读结果时把几何 violation、SIS / Slide / Succ.、Task 3 的 VLM 判断分开。Overall 不是画质，Succ. 不是操作成功率。代码、NoPeBench 和 head weights 随论文发布；code URL 见 frontmatter。
