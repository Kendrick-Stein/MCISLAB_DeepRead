---
title: "SkyCUA: Towards Real-Time Computer-Use Agents"
authors: [Yuhan Guo, Pengfei Wang, Qiankun Shi, Feng Ji, Wang Qi, Yidong He, Sicong Xie, Guannan Zhang, Xin Jin, Wenjun Zeng]
institute: ["Shanghai Jiao Tong University", "Accio Team, Alibaba Group", "Eastern Institute of Technology, Ningbo", "Institute of Automation, Chinese Academy of Sciences"]
date_publish: "2026-12-30"
venue: "arXiv"
tags: [computer-use, gui-agent]
url: "https://arxiv.org/abs/2612.48821v1"
arxiv_id: "2612.48821"
doi:
cite_key: guo2026skycua
code: "https://github.com/Accio-org/SkyCUA"
rating: 4
content_scope: full-text
verification_status: source-checked
date_added: "2027-01-01"
---

## Summary

SkyCUA 让同一个冻结视觉语言模型走两条路径：常规点击直接预测，选择困难或操作停滞时才显式推理、替换一个动作。相对同基座的逐步推理，八组多步比较的模型耗时都下降，六组得分提高；但两组 WebGames 均退步，且单屏定位换用原生直接生成作对照后，六组分数都略低或明显降低（C6、C8–C10）。

## Problem & Motivation

下载三月的发票有两种难处。眼前的相邻行都有下载图标，必须点准；菜单打开后，仍要记得选 PDF。每次都生成一段解释会推迟点击，完全跳过推理则可能丢失上一步的决策依据。SkyCUA 分别处理这两类信息：当前动作的依据在训练时压进隐状态，跨屏意图在执行中按需传递。

## Method

1. **把点击拆成选择题。** 固定基座，先学定位，再加 LoRA 预测动作。完整快速路径同时读入八个思考槽和一个动作槽。操作类别决定要预测的字段；点击时融合视觉指针和带正负权重的注意力，在当前屏选区域，再从局部网格选落点。输入任意文本仍需语言头生成（C2–C3）。
2. **只对齐动作之前的表示。** 教师读入当前解释，取命令首个 token 之前的隐状态；学生不读这段解释。全部样本监督动作，有有效教师目标才加表示对齐损失。含教师字段的行数不能直接当成有效监督数（C4）。
3. **一次只执行一个动作。** 控制器可看动作分布熵、前两项差距、空间熵及重复无进展。即使置信度高，也可能因卡住而转慢路。慢路关闭快速适配器，替换尚未执行的提议，可留下一条短计划；下一屏重新定位，而不是照原坐标重放。训练中同一状态有计划和无计划的配对蒸馏是可选项，不能把主结果全归于它（C5）。

## Key Results

表 4 比较同一基座的原生逐步推理与完整系统。时间为每题所有策略调用之和再跨题平均，包含慢路，不含环境等待；也不保证两个系统执行了同样多的步骤。OSWorld-50 是允许部分得分的均值，其余三套为完成率（C6–C9）。

| Qwen3.8-27B | 分数或完成率，原生 → SkyCUA | 模型时间，秒/题 |
|:--|:--|:--|
| WebArena-282 | 54.26% → 62.77% | 134.0 → 32.8 |
| OSWorld-50 | 57.62% → 65.62% | 307.1 → 75.9 |
| ScaleWoB-162 | 77.78% → 84.57% | 35.74 → 8.23 |
| WebGames-22 | 63.64% → 54.55% | 687.4 → 151.8 |

- **分开看留出条件。** WebArena-282 同时含见过的应用中的新题和未见应用上的题。汇总增益不能直接解释为跨应用提升。WebGames 按游戏家族留出，9B 也退步（C7、C9）。
- **分开看基线。** 表 6 不再和逐步推理比，而是和同基座不输出解释、直接生成动作比。ScreenSpot-Pro 的 9B 差距比 27B 大。这个对照不支持把表 4 的增益解释为单屏定位更准（C10）。
- **分开看实时性。** 表 2 的 9B 反应时间短于 Skydive，Visual-3 得分则远低于它。表 3 的街机游戏只跑一局，不能估计方差。表 5 在相同输入上回放，不能用该加速比换算线上整题耗时（C11–C12）。

## Evidence Ledger

[论文 v1](https://arxiv.org/pdf/2612.48821v1)，2027-01-01 独立核对原文，未复现。证据列为表中数值或中文转述。

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 作者列出项目仓库 | license-code | p.1 摘要下方 | 仅确认链接，不判定可用性 | source-verified |
| C2 | 共享冻结基座，快路 LoRA、8 个思考槽和动作槽，慢路恢复因果掩码 | mechanism | pp.4–5 §3.1–2；p.13 A.1 | 点击可一次前向，自由文本另生成 | source-verified |
| C3 | 缩放图点击由指针和有符号注意力选区，再取格中心 | mechanism | pp.4–5 §3.2 式 1 | 区域 32×32，格网 8×8，轴间距 4 px | source-verified |
| C4 | 27B 第三阶段 71,827 行中 39,612 行有教师字段 | training | pp.5–6 §3.3；p.13 A.2 | 有效目标才对齐命令前状态 | source-verified |
| C5 | 不确定或停滞时单步替换，可留计划，下一步交回 | mechanism | p.6 §3.4 算法 1；p.13 A.2 | 27B 主监督为跟随计划，去计划配对可选 | source-verified |
| C6 | UI-Venus-2-9B、Qwen3.8-27B；表 4 同基座显式推理，慢路计时，等待不计 | protocol | pp.7–8 §4.1、4.3；p.14 B.1–2 | OSWorld-50 可行 45、不可行 5，计部分分 | source-verified |
| C7 | WebArena 含 10 个训练应用各 12 题和 3 个未见应用共 162 题 | split | p.14 B.1 | WebGames 按家族分割 | source-verified |
| C8 | 27B 的网页、桌面、移动网页三项分数与模型时间见上表 | comparison | p.8 表 4 后半前三行 | 分数 62.77、65.62、84.57 | source-verified |
| C9 | 八组都提速，六组提分；游戏 27B 63.64→54.55，9B 45.45→40.91 | comparison | p.8 表 4；p.9 图 4 | 游戏模型秒数分别 687.4→151.8、217.2→31.4 | source-verified |
| C10 | 六组单屏均低于原生直接生成，模型加速 2.17–3.81 倍 | comparison | p.9 §4.4 表 6 | ScreenSpot-Pro 9B 70.84→60.59、27B 66.86→66.79 | source-verified |
| C11 | Skydive 对 SkyCUA-9B，Aim Trainer 每目标 504 对 208.3 ms，Visual-3 分数 807.3 对 76.7 | comparison | p.7 表 2；p.8 表 3；p.14 B.2 | 60 FPS、种子 42、每策略每游戏一局仅明确对应表 3 | source-verified |
| C12 | 固定 80–99 步历史，回放加速 9B 3.38 倍、27B 3.56 倍 | protocol | p.9 表 5；p.14 B.3 | 仅保留部分截图，同输入预测一致 | source-verified |
| C13 | 全选快捷键为个案，未见路由与计划各自的等条件整题消融 | scope | p.10 §4.5；pp.7–10、13–14 | 逐点后改用 Ctrl+A | source-verified |

## Strengths & Weaknesses

同基座保留原有推理路径，给显式推理和直接动作各留了参照。比较的单位仍是两套系统：额外训练、输出头、干预与执行路径都可能改变最终分数。一次成功的快捷键接管不能说明控制器找准了所有需要接管的时刻（C13）。更快地回应一次截图，也不等同于推理时持续感知变化。

## Mind Map

```mermaid
mindmap
  root((SkyCUA))
    Problem
      常规点击等待
      跨屏意图丢失
    Method
      动作前状态蒸馏
      单步接管与短计划
    Results
      多步执行与定位对照不同
      网页游戏出现负例
```

## Notes

对照 [[Papers/2612-SpeedCUA]] 的双模型分工，SkyCUA 在同一基座切换路径。一个未验证的对照是：固定快速策略、测试状态和总推理预算，比较随机时刻接管与停滞触发接管；在相同接管动作后再随机保留或移除短计划。分别测当步纠错、后续任务完成及包含界面等待的时间，才能判断收益来自替换动作还是传递计划。这里的短计划只在任务内传递，不是跨任务的技能库。
