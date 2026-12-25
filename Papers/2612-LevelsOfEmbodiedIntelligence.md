---
title: "Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots"
authors: ["Shiyu Huang", "Junjie He", "Lianrui Fan", "Qize Yu", "Zetian Song", "Wenxuan Song", "Ieng Hou U", "Peiyan Li", "Yifan Xie", "Jinkun Liu", "Wen-Tse Chen", "Ji Xie", "Yue Chen", "Yuran Wang", "Kaixuan Wang", "Hongming Chen", "Jiadi You", "Yiming Qin", "Bowen Ping", "Qiao Sun", "Weijie Wang", "Wenbo Zhang", "Feng Chen", "Akide Liu", "Biao Wu", "Haoxiao Wang", "Chenyangguang Zhang", "Feng Tian", "Huichi Zhou", "Yuxuan Huang", "Lihui Niu", "Jiangyou Zhu", "Junjia Xu", "Shuai Chen", "Hanwu Liu", "Jiaqi Zhang", "Zeyu Zhang", "Chang Liu", "Zexi Li", "Yifei Sun", "Zizhe Xu", "Jie Hu", "Donny Y. Chen", "Jiawang Bian", "Chenjia Bai", "Mengdi Xu", "Yan Huang", "Bin Fang", "Yao Mu", "Zhongyu Li", "Xinhu Zheng", "Haoang Li", "Hongsheng Li", "Jeff Schneider", "Wenbo Ding", "Ping Luo", "Baoqiu Cui"]
institute: ["Roban AI", "Tsinghua University", "Peking University", "Carnegie Mellon University", "University of California, Berkeley", "The University of Hong Kong", "CUHK", "HKUST (Guangzhou)", "Meituan", "SynDexy Ltd.", "Duke University", "Gamma Robotics", "Chinese Academy of Sciences", "Monash University", "Zhejiang University", "Shanghai AI Lab", "UMass Amherst", "University of Liverpool", "Nanyang Technological University", "University College London", "National University of Singapore", "Adelaide University", "University of Technology Sydney", "ETH Zurich"]
date_publish: "2026-12-03"
venue: "arXiv"
tags: ["self-evolving", "embodied-reasoning"]
url: "https://arxiv.org/abs/2612.05701"
arxiv_id: "2612.05701"
doi: ""
cite_key: huang2026levels
code: "https://github.com/Roban-AI/levels-of-embodied-intelligence"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-10"
---

## Summary

LoEI 提出一套描述机器人部署后学习的分级标准。作者从 85 个系统中选择 24 个报告过改进或相关机制的系统，审查截至 2026-10-13 可见的证据。在作者设定的完整 L3 协议下，23 个只有部分或不足的证据，另一个系统的已报告设置未满足协议的一项条件。〔C1、C3〕

## Problem & Motivation

一种机器人可以从训练中学到很多技能，另一种机器人可以在部署后从一次抓取失败中学到有用的修正。两者需要不同的评测。前者可以直接换任务测泛化，后者要等到以后的工作中检验修正是否仍带来收益，还要记录期间的人工重置、纠正和审批。[§3](https://arxiv.org/html/2612.05701v2#S3)

## Method

LoEI 对 L0–L2 区分预编程控制、学得的专用策略、部署后用固定的已有能力泛化到不同任务。L3 要求在实际使用中取得更新并将收益带到以后的任务。L4 增加自主发起学习和旧技能保留两个要求。L5 比较学习程序本身能否改进后续学习。作者把 L4、L5 列作研究目标，并为二者提出验证设计。〔C1、C5〕

一个 L3 实验可从同一 checkpoint 建立两组机器人，匹配任务和帮助规则。两组都能使用既有能力，仅更新组保留待检验的更新。其后在多个时段交错测留出任务，记录谁选了修正方案、谁重置了场景以及谁批准更新。学习收益由两组表现的变化之差估计。L5 则要让同一起点的新 learner 分别采用旧、新学习程序，在资源相近时学习应对陌生失效的办法。〔C2、C5〕

## Key Results

| 证据来自哪里 | 可以支撑的结论 |
|:--|:--|
| 已有系统的公开报告审计 | 作者针对声称改进或具有相关机制的 24 个系统做有目的的抽样。按这次截止日期和协议，0 个达到完整 L3 要求，23 个只有部分或不足的证据，1 个已报告设置违反一项条件。该比例描述的是入选报告。〔C3〕 |
| 作者提出的审计门槛 | 这次审计采用 8 周窗口、至少 20 个任务、每次评测每题至少 20 次尝试等门槛。比较更新组与对照组的增益时，跨题配对 bootstrap 的 95% 区间下界须高于 0。这些数字是协议选择。〔C4〕 |
| L4/L5 路线图 | L4 需观察后续自主学习与旧技能保留，L5 的建议测试还需让新 learner 使用修订后的程序。这些属于研究设计，其效果有待实测。〔C1、C5〕 |

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 作者提出 L0 编程控制、L1 学得专用技能、L2 部署后用既有能力泛化、L3 保留使用所得收益、L4 自主学习与保留旧技能、L5 改进学习程序 | benchmark-setting | 图 1、§3.1、表 3 | 六级以所需展示的证据区分 | source-verified |
| C2 | 归因设计从同一 checkpoint 出发并匹配工作与帮助规则，对照关掉目标更新，后续时段交错运行留出测试并记录人工介入 | benchmark-setting | §3.2、表 8、附录 B P5 | 其他条件一致时比较保留更新的收益 | source-verified |
| C3 | 从 85 个系统清单选 24 个审计，截至 2026-10-13 的报告中完整达标 0、证据部分或不足 23、已报告设置失败 1 | number | §3.3、附录 F、表 15 | 审计范围为选中且公开报告的系统 | source-verified |
| C4 | 审计提出 8 周、至少 20 个任务、每次评测每题至少 20 次；两组增益之差以跨任务配对 bootstrap 检验，95% 区间下界须大于 0 | benchmark-setting | 附录 B P1、P5，pp.40–41 | 对持续时间、试验量及归因分别设门槛 | source-verified |
| C5 | 作者把 L4、L5 作为研究目标；L5 要用可比资源从相同起点比较新 learner 使用旧、新程序的成效，在陌生失效上做独立物理测试 | benchmark-setting | 图 4、§§3.1–3.3、5.3 | 用后续新 learner 检验学习程序的改动 | source-verified |
## Strengths & Weaknesses

证据卡把数据收集者、干预者和更新批准者都列入实验描述。这样能区分两种看似相似的报告：机器人连续数月收集经验后，研究者离线训练并测一次新策略；或同一更新在后续多个时间窗里持续优于对照。对部署学习的判断取决于后者能否被观察到。[§3.3、表 8](https://arxiv.org/html/2612.05701v2#S3.SS3)

审计没有重新运行这些机器人。八周这样的绝对阈值对经常运行的流水线和低频维护任务意味着很不一样的经验量。引用“0/24”时，应同时保留审计窗口、选样依据和达标定义。要知道结果对阈值有多敏感，还需要用不同窗口和试验量重新编码同一批公开记录。[附录 B、F](https://arxiv.org/html/2612.05701v2#A6)

## Mind Map

```mermaid
mindmap
  root((LoEI))
    问题
      已有能力覆盖什么
      运行后保留了什么改变
    分级
      固定策略及其泛化
      留存更新与自主学习
      改进未来的学习程序
    证据
      匹配冻结对照
      后续时段留出测试
      人工帮助记录
      公开系统报告审计
```

## Notes

对照 [[Papers/2611-RoboEvo2]] 可把“旧技能是否保留”和“是否会主动挑选值得补学的新技能”分别写成实验问题。一份覆盖多项技能的最终成绩，只能回答评测时会做哪些任务。
