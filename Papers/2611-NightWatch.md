---
title: "Don't Sleep, Keep Watch: Proactive Perception for Computer-Use Agents"
authors: ["Jiaqi Su", "Jie-Jing Shao", "Yichen Liu", "Long-Kai Huang", "Haiyan Yin"]
institute: ["National University of Singapore", "A*STAR Centre for Frontier AI Research", "SenseTime", "Hong Kong Baptist University"]
date_publish: 2026-11-21
venue: arXiv
tags: [computer-use, gui-agent]
url: "https://arxiv.org/abs/2611.28947"
arxiv_id: "2611.28947"
doi:
cite_key: su2026don
code: "https://github.com/SuJQ0722/NightWatch"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: 2026-11-26
---
## Summary

NightWatch 在 harness 层加一个 0.8B watcher，不改 agent 的 model、prompt 和 action space；watcher 只回答固定的界面问题，阈值规则决定 interrupt、void 和 wake。OSWorld-Verified 的 100 个任务上，MiMo-V2.6-Flash 的 non-reasoning time 从 197.4 s 降到 132.7 s（−33%），wasted-time share 从 16.3% 降到 7.7%（−53%），成功率与固定等待持平（68.0% vs 66.3%）。DynaCU-Bench 的 49 个无音频动态任务上，同一 agent 的成功率从 39.5% 升到 44.2%；watcher 不缩短单次生成。

## Problem & Motivation

Computer-use agent 的默认循环是截图、推理、执行、再按固定时长睡眠。引言引用的先前测量是：OSWorld 上从 observation 到 execution 平均 6.51 s，Android 上为 4.18–15.43 s；一项 pop-up 研究中任务成功率低 47%；OSWorld 官方脚本的 post-action sleep 从 0 s 到 10 s。短等待会截到未画完的过渡，长等待则空转，短暂反馈也可能在睡眠期间消失。AOI 把步间采样的 keyframe 贴到下一次观测，PUSV 在点击发出前核对一次屏幕；两者都不在推理过程中停掉已经过时的生成，也不由屏幕决定何时结束等待。

## Method

NightWatch 放在未修改的 VLM agent 和环境之间。屏幕以 10 Hz 采样。像素门只在相邻帧差异显著时调用模型；静止画面另有 1.0 s 的 periodic probe，用来覆盖停住的 loading。一次请求只编码图像一次，再回答当前阶段的一组问题。上下文是 agent 上次看到的画面、约 0.5 s 前的一帧、当前帧、变化区域的 crop，以及已经生成的动作文本；推理还没写出动作时，动作文本为空。

问题库有 16 个固定模板，分成 change and stability、events、target validity、action effect 四组。除 `change_kind` 外都是 yes/no。问题不点名应用或任务，阈值跨应用和两个 benchmark 共用。模型不选择任务动作。

三种干预只在窗口、触发和效果上不同（Table 7）：

- **Interrupt**。推理期间，新 dialog、error 或 page change 的最强回答达到 0.5，就取消生成，从当前屏幕重新开始。每步最多 2 次。
- **Void**。动作发出前，目标消失、被遮挡、发生变化，或出现新 dialog，概率达到 0.8 就丢弃该动作。每步最多 2 次。OSWorld 的 prompt 没有失败动作通道，void 按 interrupt 处理。DynaCU-Bench 走 AOI 已有的失败反馈，agent 保留它在旧屏幕上读到的内容。
- **Wake**。动作之后先经过最短安静时间 0.3 s，settled 概率至少 0.99，且 loading 概率低于 0.5，才取下一次观测。确认不了时，更长的安静可以放行，除非 watcher 仍报告界面在忙；单步最长等 10 s。像素静止的 fallback 是 0.6 s，没有可见效果时是 1.0 s。

关掉 interrupt 和 void，并把 wake 换成固定等待，就回到原来的时间触发循环。

训练用的是评测环境里的操作系统和应用，但是独立生成的 360 个任务：Thunderbird 和 VLC 各 20 个，其余八个 OSWorld 应用域各 40 个。每个任务从新启动的应用开始，不使用 benchmark 的文件、页面或 profile；与任一 OSWorld instruction 的字符串相似度至少 0.6 就丢弃。未修改的 agent 跑出 344 条有效轨迹，16 条因错误跳过，得到 14,693 个训练 decision point（推理中 2,540、发出前 4,198、执行后 7,955）和 1,512 个验证点。teacher 是 hosted Jev。gold 与 teacher 一致时，目标是 0.3 的 gold 加 0.7 的 teacher；二者冲突时，像素能够判定的事实覆盖 teacher，否则保留 teacher。另外有 15,000 个程序生成网页上的 synthetic examples，覆盖 5 种 layout 和 9 类事件。settledness 的 gold 看未来 1 s：像素门不再触发才标成已经静止。基座是 d3-lite。LoRA rank 16 加在 attention、MLP 和 Gated DeltaNet 上，vision tower 冻结，readout 全量训练。图像最长边 768 px，损失是 cross-entropy 加 λ=1 的 Brier 项，验证集温度 0.60，AdamW 学习率 5×10⁻⁵，10% 的训练任务留作验证。训完后同一套权重和阈值用于两个 benchmark。部署时 watcher 占一张 NVIDIA L40S，一次 settledness 检查约 0.3 s。NightWatch 不修改 agent 的 system prompt。

## Key Results

所有方法共用同一个 agent、prompt、action space 和步数预算，差别只在何时把屏幕交给 agent。OSWorld 用官方 screenshot-only agent；DynaCU-Bench 用 AOI 的 harness，但去掉 DOM 元素列表。OSWorld-Verified 是随机抽取的 100 个任务，覆盖全部 10 个应用域，不是全量；屏幕 1920×1080，agent 看到 1280×720，历史为最近 3 张截图，步数预算 100。60 s 的环境 reset 和评测前 20 s 不计入 loop time。DynaCU-Bench 从 100 个动态任务里保留不需要音频的 49 个，步数预算 50，而 AOI 原文评测是 15 步。MiMo-V2.6-Flash 上只有 1 次成功的 Vanilla run 超过 15 步，AOI、PUSV、NightWatch 的成功 run 都没有，因此改回 15 步最多改变 0.7 个百分点。评分仍用 AOI 的 evaluator，judge 从已无法调用的 Gemini 2.0 Flash 换成 Gemini 2.5 Flash。Qwen3.8-27B 在 OSWorld 上 greedy decode，system prompt 写明截图分辨率。厂商自报的 OSWorld-Verified 更高，但 harness 不公开；本文的比较不使用那些数字。每个任务跑 3 次。

Non-reasoning time 是 loop time 减去全部 LLM 生成，包括被 interrupt 或 void 掉的生成。Wasted-time share 把空等、被丢弃的生成，以及由过早观测或 stale 动作造成的无效步，除以 loop time。Premature 和 stale 是已执行步的比例，用全屏像素变化做代理，不是目标控件在语义上是否仍然可点。

Table 1 的成功率是三次运行的均值 ± 标准差。绿色相对降幅是相对 Vanilla。DynaCU 一列里 AOI 和 Vanilla 的 non-reasoning time 论文标为未测。

| Agent / 方法 | OS 成功率 | OS pass@3 | OS non-reas. (s) | OS waste | OS premature | OS stale | Web 成功率 | Web pass@3 | Web non-reas. (s) |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| MiMo / Vanilla | 66.3±4.5 | 82.0 | 197.4 | 16.3% | 9.6% | 17.4% | 39.5±4.2 | 53.1 | — |
| MiMo / AOI | 63.0±3.6 | 78.0 | 266.4 | 19.8% | 3.5% | 8.9% | 37.4±4.2 | 55.1 | — |
| MiMo / PUSV | 67.3±0.6 | 81.0 | 218.6 | 14.8% | 7.1% | 12.2% | 33.3±4.2 | 49.0 | 46 |
| MiMo / NightWatch | 68.0±3.6 | 82.0 | 132.7 (−33%) | 7.7% (−53%) | 2.6% (−73%) | 8.3% (−52%) | 44.2±5.1 | 53.1 | 30 |
| Qwen / Vanilla | 56.3±2.1 | 69.0 | 190.2 | 16.2% | 11.4% | 17.2% | 34.7±5.4 | 46.9 | — |
| Qwen / AOI | 56.3±1.2 | 74.0 | 124.8 | 7.6% | 4.9% | 12.7% | 34.0±2.4 | 44.9 | — |
| Qwen / PUSV | 58.7±4.9 | 75.0 | 165.8 | 13.1% | 9.2% | 13.2% | 32.0±6.2 | 44.9 | 25 |
| Qwen / NightWatch | 58.7±1.2 | 77.0 | 111.9 (−41%) | 5.4% (−67%) | 1.9% (−83%) | 11.8% (−31%) | 34.7±4.1 | 49.0 | 17 |

桌面 non-reasoning time 的下降在 100 个任务上的 paired sign-flip permutation test（20,000 次）中给出 p=0.026（MiMo）和 p=0.016（Qwen）。论文没有报告成功率差异的检验。MiMo 的 68.0% 对 66.3%，差距小于约 4 个百分点的标准差；Qwen 的 58.7% 对 56.3%，论文称为 on par，pass@3 则从 69.0% 升到 77.0%。按步计，MiMo 的 non-reasoning time 是 AOI 9.2 s、PUSV 7.4 s、Vanilla 6.9 s、NightWatch 4.5 s。AOI 在这个大模型上比 Vanilla 更慢（266.4 s 对 197.4 s），并不是更早行动。小模型上 AOI 已经把 non-reasoning time 从 190.2 s 降到 124.8 s，NightWatch 再降到 111.9 s。

动态网页上，MiMo 的 NightWatch 比 Vanilla 高 4.7 个百分点，比 AOI 高 6.8 个百分点，non-reasoning time 为 30 s，PUSV 为 46 s。Qwen 的成功率与 Vanilla 同为 34.7%，non-reasoning time 为 17 s，PUSV 为 25 s。PUSV 在两个 agent 上都低于 Vanilla（33.3% 和 32.0%）；论文把主要损失记到 live dashboard 和 transient notification，因为像素核对分不清无害刷新和使点击失效的变化。NightWatch 在 videos、carousels、dashboards、games 上最好或并列最好。最大的一类差距在 9 个 live dashboard：81.5% 对 Vanilla 的 70.4%。transient notification 上它是 33.3%，Vanilla 是 36.7%，并不更好。videos 上它与 Vanilla 同为 37.5%。

端到端耗时和 agent API 费用按 300 次 OSWorld run 计，单位是美分，包含被打断的调用；本地 watcher 不计费（Table 2）。

| 方法 | MiMo 总时间 (s) | MiMo 丢弃生成 (s) | MiMo API（美分） | Qwen 总时间 (s) | Qwen 丢弃生成 (s) | Qwen API（美分） |
|:--|--:|--:|--:|--:|--:|--:|
| Vanilla | 666.0 | 0.0 | 2.10 | 701.9 | 0.0 | 1.48 |
| AOI | 789.1 | 0.0 | 3.18 | 686.1 | 0.0 | 2.02 |
| PUSV | 700.7 | 15.0 | 2.21 | 676.9 | 25.6 | 1.55 |
| NightWatch | 614.7 | 2.5 | 2.16 | 625.4 | 4.5 | 1.45 |

相对 Vanilla，总时间少 8% 和 11%，agent 调用次数大致相当，API 费用落在 3% 以内。AOI 把每次调用的输入从大约 4.5k token 增到 7k，API 费用高 52% 和 37%。

Table 3 是另一批 DynaCU-Bench run，用来比较控制器，不能和 Table 1 的 Vanilla 39.5% 相减。固定 2 s 等待的成功率是 33.3%（总时间 127.6 s，non-reasoning 43.5 s），像素规则 30.6% / 132.0 s / 33.1 s，Jev API watcher 36.7% / 128.9 s / 33.6 s，D3-27B（FP8）32.7% / 124.3 s / 54.7 s，NightWatch-0.8B 44.2% / 113.4 s / 29.8 s。D3-27B 每次调用 7.6 s，这个延迟留在关键路径上。Jev 的发出前检查是 0.59 s，NightWatch 是 0.25 s。同一控制器下，未微调的 d3-lite 在推理之外花 35.0 s，NightWatch 花 28.8 s。论文称 D3-27B 比 0.8B watcher 大 30 倍以上；比较的是端到端成功率和时间，不是逐题问答准确率。

Table 4 每次拿掉一种干预，仍是 DynaCU-Bench、MiMo、三次运行。完整 NightWatch 为 44.2%、113.4 s、目标 mismatch 3.6%。把 wake 换成像素静止：38.1%、122.7 s、mismatch 3.8%，该干预触发率 49.0%，任务多 9.3 s。去掉 interrupt：30.6%、133.1 s、mismatch 4.2%，触发率 15.0%，任务多 19.7 s。去掉 void：36.1%、132.6 s、mismatch 从 3.6% 升到 15.9%，触发率 6.2%。OSWorld 上 interrupt 很少，平均每任务 0.48 次（两种 agent 都是这个数），void 0.03 次，所以桌面上的时间差主要来自 wake。另一次 MiMo、单次运行的像素静止对照不使用 interrupt 和 void：non-reasoning 179.8 s、总时间 770.8 s，NightWatch 为 113.1 s（−37%）和 611.5 s（−21%），并在大约三分之二的任务上更快。

Figure 5 的终端例子里，两边都在三次运行中装上扩展；NightWatch 在命令返回 1.1 s 后唤醒，每次运行的 non-reasoning time 为 222 s，Vanilla 为 263 s。颜色游戏里，色块在 5.8 s 的生成过程中转走，target 问题以 0.97 触发 void。

失败范围写在 Appendix H。两个 benchmark 共 149 个任务里，1 个 OSWorld 任务从 Vanilla 的 3/3 变成 NightWatch 的 0/3，另有 2 个 OSWorld 任务方向相反。OSWorld 上 11/100 个任务两边全部失败，其中 6 个是 multi-application；33 次 Vanilla run 里 27 次、33 次 NightWatch run 里 26 次由 agent 自己交出错答案，各有 6 次触到步数上限。这些任务上，过早观测从 5.9% 降到 3.5%。DynaCU-Bench 上 21/49 个任务两边全部失败；NightWatch 的 63 次 run 里 53 次到达任务时间上限，10 次交出错答案。这些任务上每步 LLM 生成 9.1 s。Interrupt 和 void 只是在当前屏幕上重开生成。

Vanilla 的 OSWorld MiMo run 里，界面沉降时间均值 2.14 s、中位数 1.22 s、99 分位 15.8 s。同批 run 中，Vanilla 有 9.6% 的已执行步是 premature，NightWatch 是 2.6%。执行加等待为每步 3.17 s 对 5.58 s。验证划分（670 个例子）上 settledness 的 AUROC 为 0.917。动作后 0.3 s 且画面没有可见变化时，阈值 0.99 在 196 个最终画面里唤醒 183 个（93.4%），在 201 个时刻里过早唤醒 1 个（0.5%）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | OSWorld-Verified 随机 100 任务、screenshot-only、MiMo-V2.6-Flash、三次均值：NightWatch 成功率 68.0±3.6%、pass@3 82.0%，Vanilla 66.3±4.5%、pass@3 82.0%；non-reasoning 132.7 s 对 197.4 s（−33%）；waste 7.7% 对 16.3%（−53%）；premature 2.6% 对 9.6%（−73%）；stale 8.3% 对 17.4%（−52%） | number | p.8 Table 1; p.9 §4.2 | "from 197.4 s to 132.7 s (−33%) and the wasted-time share from 16.3% to 7.7% (−53%)" | source-verified |
| C2 | 上述 non-reasoning time 下降的 paired sign-flip permutation test 为 p=0.026（MiMo）和 p=0.016（Qwen）；检验是 100 个 OSWorld 任务上的均值差，20,000 次置换 | number | p.9 §4.2; p.21 Appendix E | "significant in a paired test over tasks (p = 0.026 and p = 0.016; Section E)" | source-verified |
| C3 | 同一 OSWorld 设置、Qwen3.8-27B（FP8）：NightWatch 58.7±1.2% 对 Vanilla 56.3±2.1%，pass@3 77.0% 对 69.0%，non-reasoning 111.9 s 对 190.2 s（−41%），waste 5.4% 对 16.2%（−67%），premature 1.9% 对 11.4%（−83%），stale 11.8% 对 17.2%（−31%） | number | p.8 Table 1; p.9 §4.2 | "pass@3 rises from 69.0% to 77.0%, and non-reasoning time falls from 190.2 s to 111.9 s (−41%)" | source-verified |
| C4 | 49 个无音频 DynaCU 任务、三次运行、MiMo：NightWatch 44.2±5.1%，Vanilla 39.5±4.2%，AOI 37.4±4.2%，PUSV 33.3±4.2%；NightWatch 与 Vanilla 的 pass@3 都是 53.1%；non-reasoning 30 s 对 PUSV 46 s。Qwen：两边成功率都是 34.7%（±4.1 与 ±5.4），pass@3 49.0% 对 46.9%，non-reasoning 17 s 对 PUSV 25 s | number | p.8 Table 1; p.9 §4.2 | "spends 30 s of non-reasoning time per task against 46 s for PUSV" | source-verified |
| C5 | Table 2，300 次 OSWorld run，API 为美分且计入被打断的调用：MiMo 总时间 666.0/789.1/700.7/614.7 s，丢弃生成 0/0/15.0/2.5 s，API 2.10/3.18/2.21/2.16；Qwen 总时间 701.9/686.1/676.9/625.4 s，丢弃 0/0/25.6/4.5 s，API 1.48/2.02/1.55/1.45。总时间 −8% 与 −11%，API 相对 Vanilla 在 3% 以内；AOI 输入约 4.5k 到 7k token，API +52% 与 +37% | number | p.10 Table 2; p.9 §4.3; p.22 Appendix F | "614.7 s against 666.0 s for Vanilla with the large VLM agent (−8%) and 625.4 s against 701.9 s" | source-verified |
| C6 | Table 3 是独立的 DynaCU 控制器比较，不是 Table 1 的 Vanilla。固定 2 s：33.3%、127.6 s、43.5 s；像素规则 30.6%、132.0 s、33.1 s；Jev API 36.7%、128.9 s、33.6 s；D3-27B（FP8）32.7%、124.3 s、54.7 s；NightWatch-0.8B 44.2%、113.4 s、29.8 s。D3-27B 每调用 7.6 s，Jev 发出前检查 0.59 s 对 NightWatch 0.25 s；未微调 d3-lite 的 non-reasoning 为 35.0 s 对 28.8 s。论文称 D3-27B 大 30 倍以上 | comparison | p.10 Table 3; p.10 §4.4 | "D3-27B, more than 30× larger, takes 7.6 s per call, and the Jev API watcher 0.59 s per check" | source-verified |
| C7 | Table 4：完整系统 44.2%、113.4 s、mismatch 3.6%；wake 换成像素静止则 38.1%、122.7 s、3.8%，触发率 49.0%；无 interrupt 则 30.6%、133.1 s、4.2%，触发率 15.0%；无 void 则 36.1%、132.6 s、mismatch 15.9%，触发率 6.2%。去掉 interrupt 多 19.7 s，替换 wake 多 9.3 s | number | p.10 Table 4; pp.10–11 §4.4 | "Removing void raises mismatched actions from 3.6% to 15.9%, and replacing wake with pixel quiescence adds 9.3 s" | source-verified |
| C8 | 方法只在接收屏幕的时机上不同。OSWorld 用官方 screenshot-only agent，DynaCU 去掉 AOI 的 DOM 列表。步数预算 100 与 50。NightWatch-0.8B 从 d3-lite 出发，在 360 个生成的 OSWorld 任务上做 LoRA，然后冻结并用同一阈值跑两个 benchmark；10 Hz、一张 L40S，settledness 检查约 0.3 s。相似度至少 0.6 的 instruction 被丢弃，不用评测任务、文件或轨迹。Agent 为 MiMo-V2.6-Flash 与 Qwen3.8-27B（FP8） | benchmark-setting | p.8 §4.1; p.7 §3.4; p.19 Appendix C; p.20 Appendix D | "fine-tuned with LoRA on 360 generated OSWorld tasks, and used frozen, with the same thresholds, on both benchmarks" | source-verified |
| C9 | OSWorld 上每任务 0.48 次 interrupt（两种 agent 均为该数）和 0.03 次 void。另一次 MiMo 单次运行中，只按像素静止唤醒、不做 interrupt/void 的变体为 non-reasoning 179.8 s、总时间 770.8 s，NightWatch 为 113.1 s（−37%）和 611.5 s（−21%），并在约三分之二的任务上更快 | number | p.11 §4.4; pp.21–22 Appendix F Table 10 | "interrupts only 0.48 times and voids 0.03 actions per task" | source-verified |
| C10 | 149 个任务中，1 个 OSWorld 任务 Vanilla 3/3、NightWatch 0/3，2 个任务相反。OSWorld 11/100 两边全灭，其中 6 个 multi-application；27/33 与 26/33 次 run 由 agent 交出错答案，各 6 次到达步数上限；过早观测从 5.9% 降到 3.5%。DynaCU 21/49 两边全灭；63 次 NightWatch run 中 53 次到达任务时间上限、10 次交出错答案；这些任务每步生成 9.1 s | number | p.23 Appendix H | "27 of the 33 runs of Vanilla and 26 of the 33 runs of NightWatch" | source-verified |
| C11 | 论文的知识声称是：NightWatch 是把 proactive perception 带进 CUA 的第一个框架，由屏幕决定何时看、进行中的推理和待发动作是否仍有效。watcher 不选择任务动作 | sota-novelty | p.2 §1; p.12 §5 | "To our knowledge, NightWatch is the first framework to bring proactive perception to CUAs" | source-verified |
| C12 | MiMo 的 DynaCU 分类：videos 37.5/29.2/33.3/37.5，carousels 23.3/23.3/26.7/30.0，dashboards（9 任务）70.4/66.7/51.9/81.5，transient notifications 36.7/36.7/20.0/33.3，games 26.7/23.3/26.7/33.3（顺序为 Vanilla、AOI、PUSV、NightWatch）。论文称 videos、carousels、dashboards、games 上最好或并列最好 | comparison | p.9 §4.2; p.21 Table 9 | "best or tied for best on videos, carousels, dashboards, and games" | source-verified |
| C13 | MiMo 在 OSWorld 上每步 non-reasoning time：AOI 9.2 s，PUSV 7.4 s，Vanilla 6.9 s，NightWatch 4.5 s | number | p.9 §4.2 | "9.2 s and 7.4 s per step outside reasoning, against 6.9 s for Vanilla and 4.5 s for NightWatch" | source-verified |
| C14 | DynaCU 预算为 50 步而非 AOI 原文的 15 步。MiMo 上只有 1 次成功的 Vanilla run 超过 15 步，成功的 AOI、PUSV、NightWatch run 都没有，15 步预算最多改变 0.7 个百分点。Judge 改为 Gemini 2.5 Flash。49 任务是 100 个动态任务中不需要音频的部分。OSWorld 上 Qwen greedy，prompt 写明分辨率；60 s reset 与评测前 20 s 不计入 loop time；截图 1280×720，屏幕 1920×1080，历史为最近 3 帧 | benchmark-setting | pp.19–20 Appendix D | "no successful run of AOI, PUSV, or NightWatch uses more than 15 steps and one of Vanilla does" | source-verified |
| C15 | 验证划分（670 个例子）上 settledness 的 AUROC 为 0.917。动作后 0.3 s 且无可见变化时，阈值 0.99 唤醒 183/196 个最终画面（93.4%），过早 1/201（0.5%）。阈值为 interrupt 0.5、void 0.8、settled 0.99、loading 0.5、benign 0.6；安静 0.3 s，像素 fallback 0.6 s，无可见效果 1.0 s，最长等待 10 s，每步最多 2 次 interrupt 和 2 次 void，静态探测 1.0 s，采样 10 Hz | number | p.16 Appendix A; p.18 Table 7 | "reaches an AUROC of 0.917 on the validation decision points" | source-verified |
| C16 | 训练：360 个任务（Thunderbird 与 VLC 各 20，其余八域各 40）；344 条有效轨迹、16 条跳过；14,693 个训练 decision point（2,540 / 4,198 / 7,955）和 1,512 个验证点。α=0.3，teacher 为 hosted Jev。另有 15,000 个程序生成网页上的 synthetic examples（5 种 layout、9 类事件），不是 15,000 个页面。settledness 地平线 1 s，对应 6,646 个训练例子和 670 个验证例子。LoRA rank 16，vision tower 冻结，λ=1，温度 0.60，AdamW 学习率 5×10⁻⁵，留出 10% 任务 | number | p.19 Appendix C | "We add 15,000 synthetic examples from procedurally generated web pages with five layouts and nine event families" | source-verified |
| C17 | Vanilla 的 OSWorld MiMo run 中，沉降时间均值 2.14 s、中位数 1.22 s、99 分位 15.8 s；premature 步为 Vanilla 9.6%、NightWatch 2.6%。执行加等待为每步 3.17 s 对 5.58 s。引言引用的先前数字是 OSWorld 平均 6.51 s、Android 4.18–15.43 s、pop-up 使成功率低 47%、官方 sleep 为 0–10 s | number | p.24 Appendix I; p.23 Appendix H; p.1 §1 | "settling durations have a mean of 2.14 s, a median of 1.22 s, and a 99th percentile of 15.8 s" | source-verified |
| C18 | Figure 5：第二个服务器告警在推理约 1.1 s 时触发（error，p=0.98）；颜色游戏的色块在 5.8 s 生成期间转走，target 问题 p=0.97，void 掉原本会点到橙色的点击。终端任务两边都是 3/3，NightWatch 在命令返回 1.1 s 后唤醒，non-reasoning 每 run 222 s 对 Vanilla 263 s | number | p.11 Figure 5 §4.5 | "NightWatch spends 222 s of non-reasoning time per run against 263 s for Vanilla" | source-verified |
| C19 | 论文给出的代码、模型、数据和项目页是 https://github.com/SuJQ0722/NightWatch 、https://huggingface.co/nullptr04/NightWatch-0.8B 、https://huggingface.co/datasets/nullptr04/NightWatch-Data 、https://sujq0722.github.io/NightWatch/ 。作者为 Jiaqi Su（NUS）、Jie-Jing Shao（A*STAR CFAR）、Yichen Liu（SenseTime）、Long-Kai Huang（Hong Kong Baptist University）、Haiyan Yin（A*STAR CFAR）。arXiv:2611.28947，2026-11-21 | license-code | p.1 title block and abstract | "https://github.com/SuJQ0722/NightWatch" | source-verified |

## Strengths & Weaknesses

对照是干净的：同一 agent、prompt、动作空间和步数预算，只改何时看屏幕，而且 AOI 的 DOM 列表被拿掉，输入保持 screenshot-only。时间指标也拆开了模型调用。桌面 non-reasoning time 的下降有任务级配对检验；0.8B watcher 在同一题库上的端到端表现好于 D3-27B 和 Jev API。训练 instruction 与 OSWorld 的字符串相似度至少 0.6 就丢弃，也不使用评测文件和轨迹。

成功率不能照摘要的口气读。OSWorld 上 68.0% 对 66.3%、58.7% 对 56.3%，都落在标准差里，正文只给了时间的 p 值。样本是 100 个随机任务，不是全量 OSWorld-Verified。DynaCU 上 MiMo 的 +4.7 个百分点没有检验，Qwen 的成功率与 Vanilla 相同；transient notification 一类还低于 Vanilla。Table 3 的固定等待是 33.3%，那是另一批 run。D3-27B 更慢，其中 7.6 s 的调用延迟本身就在关键路径上，不能把 44.2% 对 32.7% 全部记成判断质量。

机制边界作者写清楚了：11 个 OSWorld 任务两边都失败，多半是 agent 交出错答案；21 个动态任务两边都失败，因为一次生成要 9.1 s，interrupt 只是重开，不会让生成变快。全屏像素代理会把与点击目标无关的变化也算进 stale。作者的 “to our knowledge, first” 是知识声称。DynaCU 的 judge 和步数预算都与 AOI 原文不同，内部方法之间可以比，不能直接和 AOI 论文里的原分数横比。

## Mind Map

```mermaid
mindmap
  root((NightWatch))
    Problem
      固定截图后睡眠
      推理期间屏幕已变
      固定等待过早或空转
    Method
      0.8B watcher
      Interrupt Void Wake
      阈值不选动作
      d3-lite LoRA
    Results
      OSWorld 时间下降
      成功率持平
      DynaCU 大模型 39.5 到 44.2
      快变化仍来不及
```

## Notes

和 [[2607-AAPT]] 改的不是同一个量。AAPT 把生成移出 decision-time critical path；NightWatch 不缩短一次生成，只决定何时看、是否作废进行中的推理和待发动作。Appendix H 写明，界面变得比一次生成更快时，刷新观测也不够。

模型与数据页：https://huggingface.co/nullptr04/NightWatch-0.8B ，https://huggingface.co/datasets/nullptr04/NightWatch-Data 。
