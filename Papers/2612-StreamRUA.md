---
title: "StreamRUA: Full-Duplex Streaming Robot-Use Agents"
authors: ["Lin Yao", "Jian Ma", "Junbiao Zhang", "Yuanzhe Lan", "Nuo Sun", "Rui Wang", "Xiaohan Yi", "Shizhao Sun"]
institute: ["Shanghai Jiao Tong University", "Zhongguancun Academy"]
date_publish: "2026-12-16"
venue: "arXiv"
tags: [manipulation, embodied-reasoning, task-planning, hci]
url: "https://arxiv.org/abs/2612.26902"
arxiv_id: "2612.26902"
doi:
cite_key: yao2026streamrua
code: "https://github.com/synsis/StreamRUA"
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-18"
---
## Summary

StreamRUA 允许 VLM 在机械臂运动时继续输出动作，执行器在每条命令即将生效时核对目标是否仍然有效。换目标实验中，只给阻塞版加监控就消除了大部分等待，单独改成流式没有进一步缩短从改口到下发新动作的时间。[C2–C5]

## Problem & Motivation

模型写好第二条动作时，第一条可能才刚开始执行。假如杯子在伸手过程中被移走，第二条动作的坐标在生成时正确，执行时却已经失效。取消整轮可以避免执行旧动作，但也可能因轻微漂移反复调用同一模型。这里要决定的是后续动作能否沿用原意，只更新目标位置。

## Method

**一轮模型调用。** 默认 DeepSeek-V4.1-Flash-1214 读取指令、带对象编号的主相机 RGB、腕部 RGB、SAM3 与深度构建的场景表、机械臂本体状态、最近的执行回执和反馈、剩余步数。规划器输出受限 DSL。每轮最多六条，完整行进入候选队列，最后一行可在流结束时补交。单个执行器运行几何动作，LIBERO 系列还允许调用冻结的 π0.5，按五步一段取动作。RoboSuite 只用几何动作。[C1–C2]

**本地处理漂移。** 命令记录本轮版本和生成时用的场景快照。以 `reach o3:1 grasp slow` 为例，3 是物体 ID，1 是该跟踪实例的版本。提交时先查可见性、版本和测量年龄等条件。若同一对象只移了 2 cm，可以用新位置求抓取目标。若偏了 4 cm，已超过抓取的 3.5 cm 阈值，却仍在预抓取的 6 cm 范围内。阈值随动作变化。接近期间的轮询规则与提交规则不同。监控读的是缓存表，事件或定期扫描才能给它提供新几何信息。[C3]

**取消与反馈。** 人工替换目标、跟踪失效或抓空等事件可令旧版本失效。运行时置取消标记、作废积压动作、提前结束仍在接收的流，再让规划器从新观测出发。取消检查有执行边界，例如在途 VLA 请求可能先要返回。直接反馈给控制器和用下一次请求更新模型是两条路径。论文没有展示往正在生成的同一个 VLM 请求追加新图。[C4]

**释放与推理。** DSL 的 open 在提交时另查末端相对支撑面的高度和横向位置，拒绝时维持抓取。该检查不覆盖 VLA 技能内部的开爪。adaptive 模式在首轮、异常、抢占、阶段切换等时机开 low，平稳续步关掉 thinking。[C8–C9]

## Key Results

Table 3 的 Spatial-Swap 模拟器按 20 Hz 节拍运行，每组 10 次。覆盖指令由实验程序注入，延迟从注入算到新指令对应的第一条动作下发，由日志重建。[C5]

| 规划方式 | 运行中监控 | thinking | 换目标延迟 | 成功 |
|---|---|---|---:|---:|
| 等完整响应 | 无 | low | 8.09 s | 6/10 |
| 等完整响应 | 有 | low | 1.17 s | 7/10 |
| 逐行执行 | 有 | low | 1.26 s | 7/10 |
| 逐行执行 | 有 | off | 0.41 s | 6/10 |

2.9 cm 漂移实验中，按动作更新参数相对整队失效把累计失效次数从 22 降到 0，两组都成功 5/10。节省重规划与解决任务要分开评估。[C6]

Table 6 静态消融中，off 的流式与阻塞首动均时为 290.9 与 295.3 ms。计时从首扫结束后开始，止于首次改变状态的仿真步下发前。两组平均回合耗时分别为 9.42 和 15.65 s。切到 low 后，相应耗时为 16.45 和 16.18 s。[C7, C10]

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 默认模型和按轮多视角、场景表、本体、回执输入 | benchmark-setting | §§3.1, 4.1 pp.4,9 | DeepSeek-V4.1-Flash-1214 | source-verified |
| C2 | 每轮至多六行，一处下发动作，几何或冻结技能 | causal-mechanism | Fig.1, §3.1 pp.3–5 | K = 6 | source-verified |
| C3 | 抓取和预抓取提交阈值不同，轮询与扫描分离 | causal-mechanism | §§3.1–3.2, Table 1 pp.4–5 | 3.5 cm | source-verified |
| C4 | 旧版本抢占、停流、清队、重规划 | causal-mechanism | §3.2, Alg.1 pp.6–7 | aclose() | source-verified |
| C5 | 四组换目标延迟 8.09、1.17、1.26、0.41 s，成功 6、7、7、6 次 | comparison | Table 3 p.11 | Ov.→Act | source-verified |
| C6 | 漂移失效累计 22→0，两组各成功一半 | comparison | Table 3 p.11 | 5/10 | source-verified |
| C7 | off 首动均时排除初扫，流式相对阻塞 290.9 vs 295.3 ms | number | §3.3 p.6, Table 6 p.14 | 290.9 | source-verified |
| C8 | 释放检查限 DSL，评估限仿真 | benchmark-setting | §3.2 p.6, §5 p.14 | simulation | source-verified |
| C9 | adaptive 根据阶段或异常切换推理 | causal-mechanism | §3.3 p.8 | Adaptive Thinking | source-verified |
| C10 | 两个档位内流式与阻塞各成功 7/10、8/10，仅 off 组均时缩短 | comparison | Table 6 p.14 | 9.42, 15.65 | source-verified |

## Strengths & Weaknesses

- **最有价值的对照是有监控的阻塞组。** 把不监控的 low 阻塞和监控下的 off 流式直接比较，会把三个因素一起算到流式头上。样本也不足以判定 1.17 和 1.26 s 的差异稳定。
- **检测时机受实验安排影响。** §4.1 的扰动实验在漂移期间每五步或突变时触发扫描。要测未知扰动，应把注入器和感知触发器隔离。真机上还要测采集到控制器实际停止之间的时间。
- **可迁移性。** 目标 ID、动作依赖、取消与回执可以移植到桌面。物体几何阈值和释放条件依赖本体与场景，不能直接充当真机安全保证。

## Mind Map

```mermaid
mindmap
  root((StreamRUA))
    问题
      后续动作在排队时失效
    方法
      VLM 逐行生成
      执行前检查目标
      局部重定位或取消旧计划
    结果
      监测缩短改口等待
      降低队列失效未增加成功次数
      仿真证据
```

## Notes

[论文](https://arxiv.org/html/2612.26902v1) · [提示和请求上下文](https://github.com/synsis/StreamRUA/blob/b91c3b271a584b92cc2d320e1bdb05e50086ec64/src/streamrua/runtime/prompt.py) · [并发调度](https://github.com/synsis/StreamRUA/blob/b91c3b271a584b92cc2d320e1bdb05e50086ec64/src/streamrua/runtime/brain.py#L656-L1030) · [目标复核](https://github.com/synsis/StreamRUA/blob/b91c3b271a584b92cc2d320e1bdb05e50086ec64/src/streamrua/runtime/evidence.py#L130)

与 [[2612-Lento]] 对读，可以把几何目标的局部修正与语义异常导致的中断分开比较。
