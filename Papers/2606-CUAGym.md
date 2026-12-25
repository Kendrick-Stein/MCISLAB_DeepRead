---
title: "CUA-Gym: Scaling Verifiable Training Environments and Tasks for Computer-Use Agents"
authors: ["Bowen Wang", "Dunjie Lu", "Junli Wang", "Tianyi Bai", "Shixuan Liu", "Zhipeng Zhang", "Haiquan Wang", "Hao Hu", "Tianbao Xie", "Shuai Bai", "Dayiheng Liu", "Que Shen", "Junyang Lin", "Tao Yu"]
institute: []
date_publish: "2026-06-08"
venue: "arXiv"
tags: [agentic-RL, computer-use, gui-agent]
url: "https://arxiv.org/abs/2605.25624"
cite_key: wang2026cua
arxiv_id: "2605.25624"
code: "https://github.com/xlang-ai/CUA-Gym"
repo_analyzed: "1e50b79 2026-12-22"
rating: "5"
date_added: "2026-06-24"
---
## Summary

CUA-Gym 提出一个为 Computer-Use Agent 合成 verifiable RLVR training data 的 pipeline：自动共同生成 task instruction、initial/golden environment state 和 programmatic reward function，并构建 110 个 desktop+web 环境、32,112 个 verified training tuples。用这些数据做 GSPO 训练后，CUA-Gym-A3B 在 OSWorld-Verified 从 54.5 提升到 62.1，CUA-Gym-A17B 达到 72.6，同时在 held-out WebArena 上也有迁移提升。

## Problem & Motivation

RLVR 在 math、tool-use、software engineering 上成功，很大原因是存在可规模化的 verifiable reward：数学有答案，代码有 tests，SWE 有 issue/test suites。但 GUI / CUA 没有天然语料、没有统一 verifier，也很难在真实 app 上大规模 reset 和并行 rollout。

已有路线各有缺口：人工构造 benchmark reward fidelity 高，但覆盖应用少、成本高；LLM-as-judge 数据集可以扩展，但 reward 不稳定，容易把“看起来完成”误判为完成。CUA-Gym 的核心目标是把 CUA 的 RLVR 数据三元组 `(task, environment, reward)` 规模化，同时保持 deterministic / programmatic reward。

## Method

**1. Verifiable RLVR tuple**

每个训练样本不是单独的 instruction，而是完整 bundle：

- `task.json`：自然语言任务和环境元数据。
- `initial_setup.py | .sh | .xlsx | .docx | .pptx`：构造初始状态。
- `golden_patch.py`：构造理想完成状态，用于 reward 校验。
- `reward.py`：程序化检查 agent 是否完成任务。

**2. Generator-Discriminator-Orchestrator co-generation**

CUA-Gym 用三个 agent 协作生成每个 tuple：

- **Generator / setup-gen**：构造 initial environment state 和 golden environment state。
- **Discriminator / reward-gen**：仅从 task description 写 `reward.py`，不看 Generator 代码。这个 information barrier 防止 reward 只是复述 setup 实现细节。
- **Orchestrator**：执行两者输出并迭代，直到 `reward(golden)=1.0` 且 `reward(initial)=0.0`。

这点是方法核心：不是先独立生成任务、环境、reward 再事后过滤，而是在执行循环中共同生成并强制三者一致。

**3. Filtering**

生成的 tuple 还要过两层过滤：

- **LLM majority-vote filter**：检查 reward 是否 fragile、ambiguous、inconsistent，覆盖 consistency、executability、hack-risk、clarity、difficulty 等维度。
- **Teacher rollouts**：用 teacher agent 运行任务，结合 reward log 和 VLM-as-judge 做 alignment check，进一步排除不可靠任务。

**4. CUA-Gym-Hub**

为解决训练环境少的问题，作者合成 CUA-Gym-Hub：一组 self-contained mock web applications，面向 productivity、communication、development、commerce、finance、analytics、media 等真实知识工作分布。GitHub README 说 CUA-Gym 覆盖 110 environments：16 desktop applications 和 94 synthesized mock web applications；作者 blog 页面另称 CUA-Gym-Hub 有 99 mock applications，可能是项目页面与 arXiv/README 版本差异。

Mock app 的关键设计：

- **Unified state API**：每个 mock 支持 state injection、reset、retrieval、diffing。
- **Task-specific JSON initial state**：同一个 app 可以承载大量不同 task world。
- **Session isolation**：URL 携带 session id，多个 RL worker 并行训练时互不污染状态。
- **Programmatic reward**：`reward.py` 直接检查环境 state，而不是依赖 screenshot 或人工标签。

## Key Results

**Dataset scale**

| Dataset | Platform | Data size | Env size | Reward | Open |
|---|---|---:|---:|---|---|
| GUI-Genesis | Mobile | 969 | 1 | Programmatic | No |
| WebArena-Infinity | Web | 1,260 | 10 | Programmatic | Yes |
| InfiniteWeb | Web | 600 | - | Programmatic | Partial |
| UltraCUA | Desktop | 17,000 | 9 | Programmatic | Partial |
| Gym-Anything | Desktop | 7,277 | 193 | VLM | Yes |
| CUA-Gym | Desktop + Web | 32,112 | 110 | Programmatic | Yes |

**Model results**

GitHub README / arXiv v2 报告：

| Model | OSWorld-Verified | WebArena |
|---|---:|---:|
| Claude Sonnet 4.6 | 72.9 | 65.6 |
| Claude Opus 4.7 | 78.0 | - |
| GPT-5.5 | 78.7 | - |
| Kimi-K2.6 | 73.1 | - |
| Qwen3.5-35B-A3B base | 54.5 | 40.8 |
| Qwen3.5-397B-A17B base | 62.2 | 54.0 |
| CUA-Gym-A3B | 62.1 | 44.5 |
| CUA-Gym-A17B | 72.6 | 56.0 |

主要结论：

- A3B 从 54.5 到 62.1，在约 10x 更少 active parameters 下接近 A17B base。
- A17B 从 62.2 到 72.6，达到开源 CUA 的强结果区间。
- WebArena 没有进入训练集，但 A3B 从 40.8 到 44.5，A17B 从 54.0 到 56.0，说明 synthetic web mocks 可能学到可迁移的 browser interaction 能力。
- 作者 blog 提到 RL 后出现 action batching，matched success 下有效轨迹长度减少 33-45%。这点很有意思，但在 arXiv abstract/README 摘要中不是主表结果，后续需要核对论文正文。

**版本差异备注**

作者 blog（2026-05-10）写 A17B 从 62.2 提升到 70.2；arXiv v2 / GitHub README 写 CUA-Gym-A17B 为 72.6。笔记采用较新的 arXiv v2 / README 数字，同时保留这个 discrepancy 作为版本差异。

## Strengths & Weaknesses

**Strengths**：

- **把 CUA RLVR 的数据瓶颈拆对了**：不是只生成 instruction，而是生成 task、environment state、reward 三元组。这个 formulation 比普通 synthetic instruction 数据更接近 RL 训练所需的闭环。
- **information barrier 是关键设计**：Discriminator 不看 Generator 代码，迫使 reward 从 task semantics 出发，降低 reward 过拟合 setup 实现或直接泄漏答案的风险。
- **programmatic reward + state API 有训练价值**：相比 LLM-as-judge，程序化 reward 更适合大规模 RL rollout、rejection sampling 和 regression testing。
- **环境多样性实证有效**：110 environments、32K tuples 带来 OSWorld 和 WebArena 的双提升，尤其 WebArena OOD transfer 说明 mock web 不是完全过拟合。
- **开源价值高**：pipeline、dataset、CUA-Gym-Hub 和模型计划开源，可能成为后续 CUA RL 的数据底座。

**Weaknesses**：

- **mock environment 的真实性边界**：CUA-Gym-Hub 是仿真实 app 的 mock web applications，不是真实 SaaS。统一 state API 对训练很友好，但可能让 agent 学到“可控 app”的分布，而不是生产环境中的异常、延迟、权限和长尾 UI。
- **reward correctness 仍是核心风险**：`reward(golden)=1` / `reward(initial)=0` 只能排除最基本错误，不能保证 reward 覆盖所有语义要求。Majority-vote 和 teacher rollout 是过滤，不是形式化证明。
- **query/task realism 仍未解决**：作者 blog 明确说，当 reward 和 environment 自动化后，瓶颈转向 query：好任务不仅是 well-formed instruction，还要有真实初始上下文、合适难度和明确能力目标。
- **可能存在 benchmark contamination 风险**：16 desktop apps 来自 OSWorld environment pool，并在 OSWorld-Verified 上评测，虽然任务不同，但环境熟悉度可能贡献一部分分数提升。WebArena transfer 是更干净的证据，但增幅较小。
- **RL regression 仍存在**：blog 的 per-domain breakdown 显示 A17B 在 Thunderbird 上从 80.0 降到 66.7，说明 RL data 并非单调改善所有 domain。

**Impact**：

CUA-Gym 是当前最值得关注的 CUA RLVR 数据工作之一。它把环境合成、任务合成、reward 合成统一成可执行 pipeline，直接连接到 agentic-RL。对后续研究而言，关键问题不再是“能否生成 GUI 任务”，而是“如何证明 reward 真的测到了目标能力、mock 环境是否迁移、数据多样性与训练收益的 scaling law 是什么”。

## Mind Map

```mermaid
mindmap
  root((CUA-Gym))
    Problem
      CUA缺自然语料
      真实app难以大规模rollout
      缺统一verifier
      LLM-as-judge不稳定
    Method
      RLVR tuple
        task
        initial state
        reward.py
      Generator
        initial and golden state
      Discriminator
        reward from task only
      Orchestrator
        reward(golden)=1
        reward(initial)=0
      CUA-Gym-Hub
        mock web apps
        unified state API
        session isolation
    Results
      32112 tuples
      110 environments
      A3B 54.5 to 62.1
      A17B 62.2 to 72.6
      WebArena transfer
    Risks
      mock realism
      reward loopholes
      task realism bottleneck
      OSWorld environment familiarity
```

## Notes

- 和 [[Papers/2600-WebHarbor|WebHarbor]] 的关系：WebHarbor 更接近真实网站 mirror，强调 visual fidelity 和 deep features；CUA-Gym 更偏 RLVR 训练数据，强调 state API、reward.py 和可并行 rollout。
- 和 [[Papers/2605-SaaSBench|SaaS-Bench]] 的关系：SaaS-Bench 是 evaluation benchmark，揭示真实 SaaS 长程工作流 resolved score 极低；CUA-Gym 是 training data pipeline，目标是用大量 verifiable tuples 改善 agent 能力。
- 一个值得做的 follow-up：把 WebHarbor mirror 接到 CUA-Gym 的 unified state API / reward generation pipeline，形成“更真实 web surface + 可验证 RL reward”的训练环境。
- 另一个 follow-up：研究 reward exploit taxonomy。CUA-Gym 需要系统报告 reward.py 被 agent 钻空子的案例，否则 programmatic reward 的可靠性很难判断。

## Implementation Analysis

> 2026-12-22 静态核查 · [CUA-Gym @ 1e50b79](https://github.com/xlang-ai/CUA-Gym/tree/1e50b797200f8afd6f11ca8e3ee04412de97b0f2) · [固定的 Hub @ b8207bf](https://github.com/xlang-ai/CUA-Gym-Hub/tree/b8207bfc1838f69b971986e9c489c8aa5d0460c1) · [论文 v2](https://arxiv.org/html/2605.25624v2)。下文 `hub/` 指主仓锁定的子模块。未启动应用、下载任务包或复现训练。

**对 [[Projects/AFE-MiniSuite]] 的判断**　Hub 能读写 mock 的业务数据。单靠 `/state` 往返，无法保证从同一 GUI 现场继续执行。以 Notion 为例，两个页面可以显示同样的周起始日设置。原会话还有修改记录，按 JSON 重建的页面则从空的撤销栈开始。下一次“撤销”可能产生不同结果（`hub/websites/notion_mock/src/store/store.jsx:L514-L533,L600-L604`）。这个缺口影响恢复实验的因果解释，论文 §2.2 本身只要求会话级状态控制。

### 架构与验收

主仓负责合成与筛选任务，Hub 提供独立的 Web 应用（`.gitmodules:L1-L3`、`hub/README.md:L18-L20`）。批处理并发调用 `claude --agent orchestrator`，每个任务用两台 VM 分别构造初态和目标态，最多协商五轮（`scripts/batch_orchestrator.py:L200-L225,L468-L475`、`.claude/agents/orchestrator.md:L174-L205`）。仓内的 critic benchmark 核对判决、严重度和改写格式，不能用它复现 OSWorld-Verified 分数（`filter/run_critic_benchmark.py:L84-L99`、`README.md:L226-L243`）。

| 论文 v2 | 固定版本的依据 | 核查结果 |
|:--|:--|:--|
| A.3.2 信息隔离 | `.claude/agents/orchestrator.md:L304-L321`、`.claude/agents/reward-gen.md:L330-L350,L400-L414` | 隔离对象是生成脚本。reward-gen 仍能用任务 context 里的目标值和两端 VM 的状态。目录准备指令不足以证明运行时强制隔离。 |
| A.3.1、A.3.4 初态 0、目标态 1 | `.claude/agents/orchestrator.md:L370-L398`、`scripts/batch_orchestrator.py:L140-L149,L168-L170,L285-L296` | 协议要求双端验收，由 reward-gen 写入 REVIEW。外层批处理依据四个文件是否齐全标记 completed，续跑可凭既有状态或两个文件跳过。计数时应另核验双端分数。 |
| A.4.1 多模型投票，平票拒绝 | `filter/majority_vote_filter.py:L132-L159,L190-L205,L263-L269` | **不一致。** 公开脚本默认向同一模型请求三次判决。有效票无严格多数或全部缺失时返回 keep。开启写回时，只有 reject 才会将拒绝标记设为真。无法由此确定论文训练集实际经过的筛选。 |
| §2.2 的 94 个 Web 环境 | `README.md:L45-L47`、`hub/README.md:L18-L20` | 论文正文与主仓一致。固定 Hub 的 `websites/` 有 98 个应用目录，以下源码清点以 98 为分母，不推断哪些参与过训练。 |
| B.3.1、B.3.3 的扁平字段路径与新旧值 | `hub/websites/notion_mock/vite.config.js:L83-L96,L280-L303`、`hub/websites/gmail_mock/vite.config.js:L111-L124,L421-L445` | **不一致。** 这两个 mock 只遍历当前状态的顶层键，序列化比较后返回整项 added 或 modified。整个顶层键被删除时，循环不会访问它。 |

静态清点时，取 `hub/websites/*/vite.config.{js,ts}` 每个应用一份，排除备份。**37/98** 的 `calculateStateDiff` 函数去掉空白后与 Notion 的实现逐字相同，且至少一个 `/go` 处理函数调用它并返回该结果。Slack 的 dev 和 preview 都走这条路径（`hub/websites/slack_mock/vite.config.js:L121-L136,L345-L369,L514-L538`）。例如，在 Notion 里改周起始日，差异会记到整个 `settings` 下。若仿照论文示例查找 `settings.startWeekMonday`，就可能漏判。其余 61 份未做语义归类。37/98 仅衡量代码复用，任务误判率未知。

### 环境接口与恢复边界

论文 C.1.1 中，策略看截图，通过 `computer_use` 发出鼠标、键盘和控制动作。主仓把 `/go` 放在奖励脚本一侧（`.claude/agents/reward-gen.md:L686-L692`、`README.md:L217-L224`）。若在 AFE 中把状态查询开放给策略，应当作为新增干预单独测量。

- **只恢复现态可能改变评分基线。** Notion 的 `GET /state` 只取已保存的当前数据，`GET /go` 才返回初态、现态和差异。在空白 `sid` 上只用 `POST /post` 的 `set_current` 写入中途状态，会同时把它设成初态。进度还在，`state_diff` 却变成了空对象（`hub/websites/notion_mock/vite.config.js:L239-L250,L262-L303`）。`reset` 删除两份文件，符合论文 B.3.1，和 Hub 文档所写的恢复注入初态有别（`hub/websites/notion_mock/vite.config.js:L52-L58,L210-L228`、`hub/README.md:L73-L77`）。
- **画面与服务端读数可能不同步。** Gmail 的搜索词、选中邮件和撰写窗口各有 React 状态。更新业务数据时先写 localStorage，再经 300 ms 防抖发起请求。复用同一 `sid` 且命中缓存时，页面直接走本地初始化。动作后立刻读 `/go` 可能取到旧值，固定等 300 ms 也不能保证网络写入已完成（`hub/websites/gmail_mock/src/context/StoreContext.jsx:L17-L58,L75-L83`、`hub/websites/gmail_mock/src/data/mockData.js:L31-L68`）。
- **判分可能改变现场。** Web 奖励模板读取 `/go`。桌面任务的生成指令则允许评分前代为保存，例如发出 Ctrl+S。语义任务还允许文本 LLM judge 占总分至多 40%（`.claude/agents/reward-gen.md:L124-L134,L352-L378,L686-L692`）。这些是模板许可，实际使用比例未知。AFE 应把只读观测与最终判分分开，另记评测器执行的操作。

**M0-2 最小检验（待实测）**　在 Notion 打开原本关闭的“每周从周一开始”选项。等服务端确认后，保留原会话 A，另用干净浏览器与新 `sid` 建立 B。先用 `set` 注入 A 的原始初态，再用 `set_current` 写入 A 的当前态。两边核对 `/go` 三项、同一路由和开关显示。焦点移出输入框后各做一次应用级撤销，再比较开关值与后端字段。若 A 能撤销而 B 不能，已足以否定该恢复方法在此操作上的等价性。若 A 本身无法撤销，样本没有鉴别力（`hub/websites/notion_mock/src/components/SettingsModal.jsx:L99-L110`、`hub/websites/notion_mock/src/store/store.jsx:L471-L475,L514-L533,L600-L604,L633`、`hub/websites/notion_mock/src/App.jsx:L19-L22,L59-L69`）。

### 复现入口

初始化固定的 Hub 子模块，在 `hub/websites/notion_mock/` 按文档执行 `npm install`、`npm run dev`。锁定的 Vite 要求 Node 18.x 或 ≥20，开发和预览端口配置均为 0，以启动输出为准（`hub/README.md:L125-L138`、`hub/websites/notion_mock/package-lock.json:L2706-L2722`、`hub/websites/notion_mock/vite.config.js:L467-L480`）。使用已有 Web 任务需解压任务包，以 `url_variables.json` 和自建地址运行 `scripts/materialize_dataset_urls.py`，用 `--output` 可保留原件（`README.md:L186-L201,L217-L224`、`scripts/materialize_dataset_urls.py:L37-L65,L112-L125`）。重新合成另需 Python ≥3.10、Claude Code 和 VM 基础设施，默认创建流程依赖 OSWorld-RL 环境和阿里云 ECS（`pyproject.toml:L5-L15`、`utils/env.py:L110-L126,L419-L448,L511-L554`）。
