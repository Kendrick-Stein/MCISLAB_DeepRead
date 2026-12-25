---
title: "OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms"
authors: ["Hui Shen", "Yunta Hsieh", "Jianing Ma", "Zhuoran Yin", "Zhuhan Bao", "Ziyuan Liu", "Qi Han", "Xiuqi Xu", "Xianbang Wang", "Wenhao Chai", "Sihan Xu", "Chenyang Zhao", "Yanheng Shang", "Dongfu Jiang", "Rui Sun", "Xingzhi Li", "Chenqi Yin", "Zesen Zhao", "Boyuan Zheng", "Jisen Li", "Xiaoxia Wu", "Ruoyan Zhang", "Ruiyao Liu", "Jing Xiong", "He Xiao", "Nan Zheng", "Hangxiang Chen", "Shengyang Tao", "Deyang Luorong", "Yifeng Liu", "Jingxuan Zhang", "Chaofan Tao", "Yuren Wang", "Jiaqi Mo", "Rui Hu", "Xing Wei", "Xiaofeng Liu", "Xin Xu", "Han Wu", "Mengyao Wen", "Guobin Zhang", "Shatong Zhu", "Hei Ting Una Chan", "Sicheng Chen", "Kai Zhang", "Mengkang Hu", "Zhongwei Wan", "Xin Wang", "Chuanyang Zheng", "Ziheng Zhang", "Hengyuan Zhang", "Zunhai Su", "Kanzhi Cheng", "Dehan Kong", "Yian Wang", "Hanrong Zhang", "Jiawei Lu", "Yifan Zhang", "Junnan Li", "Changyi Yang", "Jintao Qu", "Wenyao Gao", "Jiaxuan Luo", "Jiaxin Deng", "Yuhao Chen", "Xuesong Ye", "Jingwen Gu", "Yichi Zhang", "Qun Lou", "Shen Yan", "Ben Athiwaratkun", "Qiushi Sun", "Mi Zhang", "Ping Luo", "Wenhu Chen", "Ngai Wong"]
institute: ["Touchstone AI", "University of Michigan", "University of Pennsylvania", "MIT", "Princeton University", "SGLang Omni", "University of Waterloo", "Boston University", "Together AI", "University of Hong Kong", "New York University", "University of Wisconsin–Madison", "The Ohio State University", "Stanford University", "Morgan Stanley", "University of Texas at Austin", "Georgia Institute of Technology", "National University of Singapore", "University of Illinois Chicago", "Carnegie Mellon University", "ByteDance Seed"]
date_publish: "2026-11-25"
venue: "NeurIPS 2026"
tags: ["computer-use", "gui-agent"]
url: "https://arxiv.org/abs/2611.34232"
arxiv_id: "2611.34232"
doi: "10.48550/arXiv.2611.34232"
cite_key: shen2026os
code: "https://github.com/OS-Copilot/OS-Omni"
rating: 4
content_scope: "full-text"
verification_status: "source-checked"
date_added: "2026-11-30"
---

## Summary

OS-Omni 把桌面、手机和 Web 工作流置于同一套可执行终态评测中。对七组任务等权或对所有任务等权，得到的领先模型不同。 [论文全文](https://arxiv.org/html/2611.34232v1)

## Problem & Motivation

在一台设备上保存文件容易核验。若任务还要把手机上的内容带到桌面编辑、再把结果送回手机，核验器必须能同时读取两侧状态，避免单端看似成功。

## Method

v1 给 Windows、Ubuntu、macOS、iOS、Android 和 Web 各分配 48 题，另有 12 个 Android 与桌面往返的工作流。受控应用与服务允许重置初态，程序核验文件、应用数据与后端记录。模型默认看到当前截图与最近三步历史；单平台任务上限 300 步，跨设备上限依任务为 300–650 步。

## Key Results

- 按六个平台及跨设备组等权，Claude Opus 5.5 为 68.5%，GPT-6-Astra 为 66.1%，人工参考为 77.3%。按 300 个任务等权，Astra 做对 201 题，Opus 做对 200 题（Table 1）。
- 单独报告跨设备有助于看出少数组别的失效。在这个仅 12 题的子集，Opus 完成 10 题，Astra 完成 7 题（Table 1）。

## Evidence Ledger

| Claim ID | Claim | Type | Source locator | Evidence excerpt | Status |
|:--|:--|:--|:--|:--|:--|
| C1 | 六个平台各 48 题、另有 12 个跨设备任务，v1 共 300 题，均有可执行终态判据 | benchmark-setting | §§3.6–3.7, App. Tables 5–6 | 300/300 | source-verified |
| C2 | 默认截图与最近三步历史，单平台上限 300 步，跨设备 300–650 步 | benchmark-setting | §4.1, App. Table 7 | History window | source-verified |
| C3 | 七组宏平均 Opus 68.5%、Astra 66.1%、人工 77.3%；按题等权模型完成 200 与 201 题 | comparison | §4.2, Table 1 | Macro-Avg.; Micro-Avg. | source-verified |
| C4 | 跨设备完成率 Opus 83.3%、Astra 58.3%，分别为 10/12 与 7/12 | comparison | §4.2, Table 1, Cross-Platform | 83.3; 58.3 | source-verified |

## Strengths & Weaknesses

受控服务让真实状态变更可重放。均分把 12 道跨设备题与每个 48 题平台赋予同样权重，模型名次对汇总方式敏感。跨设备证据还局限于 Android 与桌面之间的工作流。

## Mind Map

```mermaid
mindmap
  root((OS-Omni))
    问题
      不同设备间的任务延续
    设计
      受控服务与终态核验
    观察
      宏平均与逐题平均换序
```

## Notes

与 [[Papers/2606-OSWorld2|OSWorld 2]] 共同关注执行后的外部状态；OS-Omni 提供额外的手机与桌面之间的交付环节。
