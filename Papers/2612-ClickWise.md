---
title: "ClickWise: From Target Presence to Actionability in GUI Grounding"
authors: ["Yoonsik Park", "Doohyuk Jang", "Hyun Ryu", "Eunho Yang", "Joonhyung Park"]
institute: ["KAIST", "Kyung Hee University"]
date_publish: "2026-12-07"
venue: "arXiv"
tags: [gui-agent, computer-use]
url: "https://arxiv.org/abs/2612.11116"
arxiv_id: "2612.11116"
doi: ""
cite_key: park2026clickwise
code: "https://github.com/yoonsik-park/clickwise"
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-11"
---

## Summary

ClickWise 把“屏幕上看得到这个控件”与“现在点它能够完成指令”拆成两个可独立出错的判断。七个 GUI 专项模型在可操作控件上平均有 90.6% 的点击准确率，遇到被模态框挡住或已禁用的控件，拒绝点击的比例却分别只有 0.3% 和 0.1%。让同一个模型再判断拟执行的点击是否有效，可以拦掉部分错误点击，也会误拒原本正确的操作。[原文 v2，表 2–3](https://arxiv.org/html/2612.11116v2)

## Problem & Motivation

截图里可能仍然看得到菜单项，但当前对话框截获了鼠标事件。一个模型即使完美找到了菜单项坐标，也无法用这一步达成目标。只考察定位是否命中、目标消失时能否拒绝，很容易漏掉这类状态错误。

## Method

ClickWise 从 Ubuntu 和 Android 的 97 个应用构建了 3,473 个测试样本，另有 450 个校准样本。923 个 Blocked 测试样本中，905 个来自 Ubuntu。采集阶段用实际点击确认对话框是否截获操作、禁用控件是否响应，并排除截图中看不出禁用状态的样本。测试时模型只看截图，给出坐标或拒绝。作者区分 Actionable、Missing、Blocked、Disabled，先对三个不可操作类别的拒绝率取宏平均，再与 Actionable 组的框内点击率等权平均，得到 Overall。[§3、表 2](https://arxiv.org/html/2612.11116v2)

Ground-then-Judge 在第一轮提出点击，第二轮让同一个模型回答 Yes/No，只有接受才保留原坐标。回询用另一种提问方式读相同状态，因此应与同样拥有第二次调用的 Ground-then-Reground 比较。恢复测试还要求模型区分阻挡与禁用，并在原截图中指出能解除阻挡或启用目标的控件。[§5、附录 D.4](https://arxiv.org/html/2612.11116v2)

## Key Results

- 七个 GUI 专项模型直接 grounding 时，Missing 的组均拒绝率为 13.8%，Blocked 为 0.3%，Disabled 为 0.1%，Actionable 的组均点击准确率为 90.6%。这组模型尤其容易对着状态错误但位置正确的目标执行原指令。[表 2](https://arxiv.org/html/2612.11116v2)
- 跨 15 个模型，Ground-then-Judge 的平均 Overall 从单次 vanilla 的 56.1 提高到 75.7，Actionable 上平均损失 3.3 个百分点。固定为两次调用、相同初始点击和操作条件，GUI 专项组第二轮再次 grounding 的 Overall 为 52.8，改为判断所提点击则为 70.3。[表 3、S7](https://arxiv.org/html/2612.11116v2)
- 在接受恢复评测的 13 个模型里，5 个在 Blocked 上达到至少 90% 的恢复率。Jedi-7B 能拒绝 96.6% 的 Blocked 指令，最终却没有一次在协议下恢复成功。一次正确的拒绝还留下原因识别与补救控件定位两步。[§5.4、附录 D.4](https://arxiv.org/html/2612.11116v2)

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 97 个应用、3,473 个测试样本；实点验证阻挡及禁用，截图上评估，Overall 平衡有效点击与三类拒绝率宏平均 | benchmark-setting | §§3.1–3.4, Fig.3, App.A Table S3 | 3,473 个测试对分布于 2,031 张截图，来自 97 个 Ubuntu 和 Android 应用。采集时实点核对 Blocked 与 Disabled；评测模型仅看截图决定点击或拒绝。Overall = (Actionable 命中率 + 三类拒绝率的简单平均)/2。 | source-verified |
| C2 | 七个 GUI 专项模型点击准确率 90.6%，Missing、Blocked、Disabled 拒绝率 13.8%、0.3%、0.1% | comparison | Table 2 | 七个 GUI 专项模型的组均 Actionable 命中率 90.6%，Missing、Blocked、Disabled 拒绝率依次 13.8%、0.3%、0.1%。 | source-verified |
| C3 | 两次调用的 Ground-then-Judge 让十五模型均分 56.1→75.7，可操作组准确率平均降低 3.3 个百分点 | comparison | §5.2, Table S7 All 15 models, §5 Settings | 同一模型先给坐标，复核时 Yes 保留、No 拒绝。15 模型平均 Overall 由 56.1 升至 75.7，Actionable 平均命中率从 89.8% 降至 86.5%。 | source-verified |
| C4 | 同为两次调用时 GUI 专项组的 Ground-then-Reground 和 Ground-then-Judge 的 Overall 为 52.8、70.3 | comparison | Table 3, §5.2, App.C Shared proposed clicks | 后两种方法均两次调用，以相同第一轮点击及可操作条件开始，七个 GUI 专项模型的 Overall 组均为 52.8 和 70.3。第二轮角色提示与输出格式均有变化。 | source-verified |
| C5 | 13 个模型中有 5 个在 Blocked 上恢复率至少 90%；Jedi-7B 拒绝 96.6% 但恢复率为零；实验仅检查单步恢复控件定位 | comparison | §5.4, App.D.4 Tables S7/S13, §6 Limitations | 13 个模型在全部 923 个 Blocked 上评估。五个达到至少 90% 恢复；Jedi-7B 对 Blocked 拒绝 96.6%，恢复 0%。恢复需先拒绝、原因判断正确并命中标注控件。实验仅验证截图上的一次恢复点击。 | source-verified |

## Strengths & Weaknesses

实点验证把标注与运行状态联系起来，也使“点中了目标但无法执行”成为可审计的错误类型。将相同首轮点击交给两个不同的回询协议，比只与单次调用比较更能说明判断形式的价值。第二轮同时改变了角色提示和输出空间，要从中单独估计 Yes/No 格式的贡献还需额外消融。恢复指标也停在标注控件，实际关闭对话框后能否继续完成原任务仍待端到端测试。

## Mind Map

```mermaid
mindmap
  root((ClickWise))
    当前状态
      可见
      点击能到达
      控件已启用
    单步决策
      找坐标
      复核可操作性
    恢复
      识别原因
      定位补救控件
```

## Notes

[[Papers/2612-GroundedPolicyLearning]] 测量更换屏幕后动作是否改变。ClickWise 进一步提供一类改变后理应拒绝点击的状态，可以检验屏幕敏感性是否转化成了正确决策。
