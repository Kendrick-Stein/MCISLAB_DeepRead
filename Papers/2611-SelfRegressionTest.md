---
title: "Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents"
authors: [Xinjian Yi, Rui Qian, Xutao Mao, Yingbo Zhou, Boxue Yang, Junming Liu, Jiulin Cai, Zhisheng Chen, Jingyu Sun, Yu Li, Yuhe Wu]
institute: ["Southeast University", "Fudan University", "City University of Hong Kong", "Shanghai Jiao Tong University", "Tongji University", "University of Science and Technology of China", "University of the Chinese Academy of Sciences", "University of Manchester", "HKUST (Guangzhou)"]
date_publish: "2026-11-27"
venue: arXiv
tags: [task-planning, agentic-RL]
url: "https://arxiv.org/abs/2611.36802v1"
arxiv_id: "2611.36802"
doi:
cite_key: yi2026self
code: "https://github.com/xinjian-Yi/SRT"
rating: 5
content_scope: full-text
verification_status: source-checked
date_added: "2026-12-30"
---
## Summary

SRT 将技能演化中的能力保持问题转化为版本化行为回归测试：从交互历史构造有限的行为约束，在修改技能时用同一套约束判断是否接受、修复或拒绝候选。它不更新 policy 权重，重点在技能修改的 admission，而非产生技能本身。

## Problem & Motivation

技能的文本相似度不能保证执行行为一致：替换工具可能改变单位或跳过预处理，收紧 retrieval trigger 会伤害原来适用的任务。单纯 replay 或 regularization 可以减少整体 erosion，却不明确哪个行为因何受损。SRT 对特定技能版本维护带覆盖边界的测试契约，试图分离新任务 adaptation 与旧行为 retention。

## Method

- **Synthesizer:** 每个 skill 的 reservoir buffer 最多保存 64 条曾检索该技能的成功及失败轨迹（输入、tool trace、最终回答、verifier outcome、skill version）。从历史生成 paraphrastic cached input 及 outcome、trace、negative predicate，分别检查结果等价、必要操作属性与失败模式，标注 critical/warn。能确定性计算的直接判断，语义结果由五票 judge 多数决。
- **Executor / controller:** 运行候选库并得到 typed failure feedback。全通过则接受，critical failure fraction 超阈值立即拒绝，其余失败最多进行有界修复；修复期间不因新候选重新生成测试，仍不过则保留旧版本；但原金标准可触发撤销错误 outcome predicate，不能理解为任何情况下 suite 绝不变化。默认 L=8、refresh T=50、K=3、阈值 0.5；policy GPT-5.1、synthesizer Claude Opus 4.7。固定 policy 不等于同一模型独立生成与评价。
- **Operation contract:** edit 测该技能；merge 测两者约束并集且走普通 retrieval；delete 测剩余库能否维持被删技能的行为。ADD 在没有自身历史时直接接纳、下次 refresh 才合成 suite。论文报告 ADD 占主实验候选 18%，App. M.2 Table 31 报告直接接受。这是设计范围选择，不是已证明 ADD 造成回归；公开 controller 的 `suite_for` 对 ADD 返回空列表，`admit` 的无谓词分支提交候选，测试次数为零。
- **Scope:** suite 只覆盖定义和可有效验证的行为；定期 refresh / predicate retirement 会影响保护范围。一个技能自己的通过不保证多个同时修改的组合行为通过。

## Key Results

| 设定 | Vanilla / baseline | SRT | 解释 |
|:--|:--|:--|:--|
| 3 benchmark × 4 operator，Table 1 | 旧任务 retained 42.6%，新任务 adaptation 55.1%（12 格均值） | 52.4%，54.1% | 单格保留提高 8.3–11.4 pp，新任务损失 0.8–1.5 pp。 |
| Lifelong AgentBench × SkillRL | retention 47.6%，erosion 18.7 pp，adaptation 62.4% | 59.0%，7.3 pp，60.9% | 匹配同一 operator，三 seed；另外的 paired CPI CI 使用 5 seed。旧任务预先构库之外的 held-out 评估。 |
| 同一设置，仅拒绝 vs 带修复 | erosion 7.6 pp，adaptation 57.7% | 7.3 pp，60.9% | 修复使更多有用改变能被接受；不是只靠阻止更新。 |
| 5 seed，Table 11，匹配 verifier wall-clock 14% | regenerated tests + repair：erosion 8.9 pp，CPI 117.8 | persistent + repair：7.3 pp，119.9 | 两者同修复，预算匹配的 regeneration 每轮仅 4 tests；uncapped 8 tests erosion 7.1 pp，但 overhead 23.1%。 |
| Table 13 冻结 vs candidate-conditioned regeneration | repair-admitted 回归 24%、all-admitted 8.9% | 9%、6.0% | 不同条件选择出的 admitted 集合；不能把差值当成全体候选的绝对避免回归数量。 |
| Table 23 hidden paraphrase（300 update episodes） | snapshot exact match 暴露 97.2%、隐藏 71.0%，held-out old 52.8% | 96.1%、90.3%，59.0% | 隐藏 siblings 与 old tasks 不进入 synthesis/execution/repair；不是界面版本变化或真实 GUI 状态迁移。 |

六个 matched verifier-token budget 比较使用同样 300 个候选、五种子；并非等总计算成本。论文报告 600-mutation audit（300 harmful/300 benign 或 beneficial）F1=0.90；150 个自然提议更新 F1=0.85，后者按决策分层抽样（60 commit/45 repair/45 reject），并非均匀随机候选。不能据此认定所有开放环境中的 semantic judge 都可靠。14.0% headline overhead 只对应 Lifelong AgentBench × SkillRL；Table 21 的其他 cell 为 11.4–16.4% 范围。

Lifelong AgentBench 的原始环境包括 MySQL、Bash/Ubuntu 容器和 SPARQL KG；该环境类型不等于 screenshot-native CUA。SRT Table 7 报告扩展后的 task pools，不能拿原 benchmark 的 1,396 tasks 直接代入 SRT 分母。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 三类行为谓词、64 条 buffer、冻结 suite、L8/T50/K3/β0.5、五票语义 judge、固定 policy / 默认双模型 | method | §4 pp.4–6; §5 p.7; App. B/B.1 pp.15–16; App. L p.25 | 转述：约束版本与修复一致；semantic 判定非确定性 | source-verified |
| C2 | ADD 18%，新技能下次刷新前无 suite，controller 空列表直接提交 | mechanism | §4 p.5; App. M.2 Table 31 p.28; public controller suite_for/admit | 转述：新技能不同于修改旧技能 | source-verified |
| C3 | Table 1 12 格 retention +8.3–11.4 pp、adaptation -0.8–1.5 pp；Lifelong×SkillRL 47.6→59.0%、18.7→7.3 pp、62.4→60.9% | comparison | §3/§5.1 Table 1 | 表格对应行、不同指标分别报告 | source-verified |
| C4 | 六格同预算 300 proposal×5 seed，单独拒绝 vs 修复 57.7→60.9% adaptation、7.6→7.3 pp erosion | comparison | §5.2 Table 3; App. I Table 22 | 转述：admission repair 与 rejection 区分 | source-verified |
| C5 | Table 11 同 14% overhead：8.9 vs 7.3 pp；uncapped 7.1 pp/23.1%；Table 13 9%/24% repair-admitted 及 6.0%/8.9% all-admitted | number | App. C Tables 11–13 | 数值与条件分组 | source-verified |
| C6 | 300 episodes：hidden 90.3% vs 71.0%；held-out old 59.0 vs 52.8%，hidden/old excluded | comparison | App. J Table 23 | 转述：paraphrase 不等于界面变化 | source-verified |
| C7 | 600 mutation F1 .90；150 natural proposed F1 .85；coverage guarantee limited、multi-skill not compositional | scope | §5.4/5.8; App. A/F; App. K Tables 25–27 pp.24–25 | 转述：审计范围与保证边界 | source-verified |
| C8 | 14.0% overhead 对应 Lifelong SkillRL、其他 11.4–16.4%；公开仓库实际存在、未运行 | benchmark-setting | App. H Table 21; author repository | 转述：wall-clock 百分比不等于整个部署成本 | source-verified |
| C9 | Lifelong 包含 DB、KG 与 OS task，未报告 screenshot-based live GUI migration；论文 PDF affiliation | scope | App. B/V; Lifelong AgentBench v3 §4.2; PDF p.1 | 转述：环境范围与作者机构 | source-verified |

## Strengths & Weaknesses

- 最有价值的不是简单地给技能增添检查，而是将 regression test 与被修复候选的修改过程解耦。Table 11 对比揭示了测试的持久性、修复机制与 verifier budget 三个不同因素；uncapped regeneration 的 erosion 更低，因此不能用该表宣称持久性在不计成本时全面占优。
- 一些约束依赖 LLM judge、所选 cached input 及经验历史；覆盖边界和 predicate validity 的假设是真正的限制。独立 paraphrase 通过证明对表述变化的鲁棒性，但没有在不同 GUI 版本、状态和任务变体下证明同样效果。固定模型权重也不意味着行为不改变。
- ADD 与 edit 的区别尤为重要：新技能可能改变 retrieval competition 或暴露更多 registry 描述，故无自身历史不等于对原技能无影响。这是待测机制，不是本论文证明的因果。若注册策略向运行模型公开描述，应分别记录 library exposure、skill retrieval、body invocation、执行结果与 held-out 保持。
- 框架使用不同 policy/synthesizer 及五票语义 judge；不能据此推出同一个冻结模型、不依赖强教师的自演化机制。与纯 GUI 技能编译比较时，应独立报告 context load、实际动作/环境 outcome、同题重试及跨变体转移，并与固定脚本或已有技能 admission 方法对照。单技能测试不自动合成为库级绝对保证。

## Mind Map

```mermaid
mindmap
  root((Self-Regression-Test))
    Problem
      编辑技能导致旧行为退化
      文本相似度无法判定执行一致性
    Method
      历史轨迹转成三类谓词
      Frozen versioned test suites
      Typed feedback and repair
      ADD 直接提交
    Results
      retention 提升
      adaptation 小幅下降
      cost and coverage boundary
      单技能不可组合
```

## Notes

本笔记读取论文 v1 与作者代码主要控制路径；C1–C9 经独立原文/公开 controller/原 benchmark 核查，无独立运行或复现。论文 App. V 称匿名审阅 artifacts 含运行日志，未确认公开仓库提供相同日志与缓存；公开 README 的 mock 不是结果复现。本工作是通用技能版本与回归验证，不能作为 live GUI 图像交互基准的直接证据。
