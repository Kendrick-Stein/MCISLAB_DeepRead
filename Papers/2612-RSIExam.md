---
title: "RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research"
authors: ["Xinyu Ye", "Kaiwen Xiong", "Haoqin Tu", "Siwei Han", "Haonian Ji", "Junlin Chen", "Meng Chen", "Jianwen Chen", "Shi Qiu", "Wenhao Zheng", "Zhaoyang Wang", "Huichi Zhou", "Sicong Jiang", "Haoting Zhang", "Jiaqi Liu", "Xingbo Du", "Yanqing Liu", "Nuo Yi", "Peng Xia", "Xiaoke Huang", "Lei Cai", "Fang Wu", "Zijun Wang", "Juncheng Wu", "Siyu Lin", "Yixuan Wang", "Yiyang Zhou", "Brian R. Bartoldson", "Mingyu Chen", "Sasha Cui", "Haoyue Dai", "Daize Dong", "Jiawen Du", "Zhenbang Du", "Ansel Kaplan Erol", "Shicheng Fan", "Yangzhenyu Gao", "Yifeng Guan", "Qijun Han", "Yuwei Han", "Jinghai He", "Thorben Jansen", "Nanshan Jia", "Yingxin Jia", "Yanqiong Jiang", "Bhavya Kailkhura", "Chenxin Li", "Hangqi Li", "Jiahan Li", "Kaican Li", "Shangzhe Li", "Yiyao Li", "Yuchen Li", "Zhi Li", "Zhixu Li", "Zhongzhi Li", "Zongxia Li", "Yuanze Lin", "Yue Liu", "Zhiwei Liu", "Mengyao Lu", "Yifan Lu", "Nanqing Luo", "Satya Sai Srinath Namburi GNVV", "Junzhi Ning", "Peizhi Niu", "Mika Okamoto", "Shu Pu", "Tianhao Qi", "Sucheng Ren", "Chandan Singh", "Haoran Sun", "Jiankai Sun", "Yehui Tang", "Bo Wang", "Chao Wang", "Feng Wang", "Jiayu Wang", "Kangrui Wang", "Tianfu Wang", "Yuhan Wang", "Dongxia Wu", "Huaijin Wu", "Xiyang Wu", "Renqiu Xia", "Zhiqiu Xia", "Weihang Xiao", "Hao Xiong", "Xinyu Yang", "Yaolong Yu", "Long Yuan", "Kaide Zeng", "Congyu Zhang", "Rongzhi Zhang", "Tiezheng Zhang", "Yuhui Zhang", "Zhixian Zhang", "Zongzheng Zhang", "Bingchen Zhao", "Haoyu Zhao", "Yusheng Zhao", "Jie Zhu", "Rojin Ziaei", "Meng Fang", "Jingshen Wang", "Zilong Zheng", "Yu An", "Hector Liu", "Jiawei Zhou", "Yuejiang Liu", "Weitong Zhang", "Xiao Wang", "Ying Wei", "Yao Lu", "Tong Xie", "Sheng Wang", "Dongruo Zhou", "Ningyu Zhang", "Jiaheng Zhang", "Manling Li", "Linjie Li", "Zhen-Yu Zhang", "Calvin Xiao", "Huan-ang Gao", "Patrick Diamond", "Jianqing Fan", "Peter Glynn", "Yun Li", "Tengyu Ma", "Yejin Choi", "David Pennock", "Jun Wang", "Lei Xing", "Alan Yuille", "James Zou", "Chaithanya Bandi", "Vincent Sunn Chen", "Steven Dillmann", "Zhen Dong", "Yuyin Zhou", "Junchi Yan", "Hongyi Wang", "Linjun Zhang", "Zeyu Zheng", "Cihang Xie", "Huaxiu Yao"]
institute: ["University of North Carolina at Chapel Hill", "University of California, Berkeley", "Stanford University", "University of California, Santa Cruz", "Rutgers University", "McGill University", "Independent Researcher", "University College London", "Boston University", "Yale University", "Carnegie Mellon University", "Mohamed bin Zayed University of Artificial Intelligence", "Georgia Institute of Technology", "University of Wisconsin-Madison", "Leibniz Institute for Science and Mathematics Education", "University of Southern California", "New York University", "University of California, Riverside", "University of Georgia", "University of Maryland", "University of Oxford", "National University of Singapore", "University of Pittsburgh", "Palo Alto Networks", "Peking University", "Johns Hopkins University", "Shanghai Jiao Tong University", "Amazon", "Recursive Superintelligence", "Johns Hopkins University School of Medicine", "Tsinghua University", "University of Edinburgh", "Indiana University Bloomington", "University of Washington", "Zhejiang University", "Snorkel AI", "University of California, Santa Barbara", "RIKEN AIP", "University of California, San Diego", "Princeton University", "Baseten Labs", "Microsoft Research", "Northwestern University", "The Hong Kong University of Science and Technology", "University of Colorado Boulder", "GE HealthCare", "University of Liverpool", "University of New South Wales", "University of Illinois Urbana-Champaign", "University of Illinois Chicago"]
date_publish: "2026-12-08"
venue: "arXiv"
tags: ["self-evolving", "LLM"]
url: "https://arxiv.org/abs/2612.12838"
arxiv_id: "2612.12838"
doi: ""
cite_key: ye2026rsi
code: "https://github.com/aiming-lab/RSI-Exam"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-12-10"
---

## Summary

RSI-Exam 让固定的 Agent 多轮修改一个已可运行的研究工件，只对最后选中的版本做一次隐藏测试。改进对象可以是训练配方、求解器或控制策略，实验直接测量的是产物在新输入上的表现。把起点换成已有最佳提交后，GPT-6.2 Astra 在 20 题中仍有 55% 获得改善，平均提高 1.4 个归一化分。〔C1、C4〕

## Problem & Motivation

研究 Agent 可以反复编辑代码，并从中间实验里选出一个看上去更好的版本。如果最后沿用同一份可见样本评分，Agent 在筛选版本时得到的偶然优势也会进入最终成绩。RSI-Exam 给每个任务设置可周转的实验条件和独立的隐藏打分器，研究两个问题：工件换到陌生输入后是否保留改进，已有强解还留下多少可改进空间。[图 3、§3](https://arxiv.org/html/2612.12838v1#S3)

## Method

每题给出可运行的初始实现、目标、接口和可见数据。Agent 自行提出改法、运行实验、记录版本并决定最终提交哪一版。打分器在独立容器里重跑最终工件，Agent 看不到隐藏反馈。各题把起始工件映射到 0 分、参考工件映射到 60 分。有合理有限上限的任务将该上限映射到 100 分，其余任务的分数只渐近趋于 100。参考工件从作者方案与参评系统已有最佳方案中择优。〔C1、C2〕

例如，在客服意图分类题中，被修改的是模型微调配方。Agent 可以在可见标注中构建自己的划分、调整合成数据和选择模型版本。一个测试样例让人看清这里的“递归”指什么：前一轮生成的训练代码成为下一轮的起点，执行这些修改的 Agent 使用同一模型和 harness。[§5.6](https://arxiv.org/html/2612.12838v1#S5.SS6)

## Key Results

| 问题 | 结果及适用条件 |
|:--|:--|
| 整套系统能把起始工件提高多少？ | 6 个领域、80 题，每个系统每题一次，单次至多 12 小时。19 套系统共 1,520 个结果单元，其中 5 格使用备用模型，3 格共用同一条实际轨迹（附录 A）。80 题等权的归一化均分为 GPT-6.2 Astra / Codex 48.7、Claude Fable 5.2 / Claude Code 47.2。〔C2、C3〕 |
| 已有强解还能否改进？ | 单独的 20 题实验保留预算和打分器，改用已有最佳提交或作者参考作为起点。隐藏分变化在 1 分以内计为持平。Astra 在 55% 的题上改善，平均 +1.4，MiniMax M4 在 5% 上改善，平均 −1.1。〔C4〕 |
| 研究过程有何区别？ | 在论文抽看的轨迹中，排名前五系统自行构建留出评测、据此选版本的次数为 35/40，后五为 9/40。改变验证习惯本身能带来多少收益，还需要同系统的干预实验。〔C5〕 |

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 名义模型及 harness 配置固定、迭代修改工件，仅对最终提交在新容器隐藏输入上执行一次，隐藏分不返回 | benchmark-setting | §2、§§3.1–3.4、图 3、附录 A | 跨环境传递的是最终工件 | source-verified |
| C2 | 六域 80 题中 35 公开、45 私有，19 系统各每题一条且上限 12 小时，共 1,520 个结果单元，其中 5 格使用备用模型、3 格共享轨迹。0/60 为起点、参考，100 为量表上界 | benchmark-setting | §§3.5、5.1、表 2、附录 A | 每题等权，锚点逐题定义 | source-verified |
| C3 | GPT-6.2 Astra / Codex 与 Claude Fable 5.2 / Claude Code 归一化均分分别 48.7、47.2，每模型搭配一种 harness | comparison | 表 2、§5.2 | 两行分别取 All (80) 列 | source-verified |
| C4 | 强起点 20 题、4 系统沿用预算和打分器，1 分以内算持平；Astra 55% 改善、均值 +1.4，MiniMax M4 5% 改善、均值 −1.1 | comparison | §5.9、图 12 | 计相对原始强提交的隐藏分变化 | source-verified |
| C5 | 每系统抽看的 8 条轨迹中，前五以自建留出评测选版本 35/40，后五 9/40，为系统间观察 | comparison | §5.6，Case Study of a Research Trajectory | 自建留出评测在两端系统的出现次数 | source-verified |
## Strengths & Weaknesses

强起点对照把“能改进一般初稿”和“还能改进已有较好实现”分开。同一个 Agent 在部分题上带来增益，也可能损坏原有方案，所以超过起点的题数与平均变化都值得看。单任务只运行一次，每个模型又自带指定 harness；差异能归到整套系统，单凭这张表还难以判断更换 harness 或重跑的影响。[§§5.1、5.9、6](https://arxiv.org/html/2612.12838v1#S5.SS9)

## Mind Map

```mermaid
mindmap
  root((RSI-Exam))
    问题
      工件改进能否泛化
    实验
      固定研究 Agent
      可见样本反复迭代
      新容器执行最终版本
    结果
      六域归一化得分
      强起点增益与退化
```

## Notes

与 [[Papers/2611-BaseRSI]] 对读时，可把每轮究竟保留了什么写在结果旁：这里保留的是研究工件的版本。要测“更强的下一代改进者”，还需让更新后的学习者与原学习者处理下一批新任务。
