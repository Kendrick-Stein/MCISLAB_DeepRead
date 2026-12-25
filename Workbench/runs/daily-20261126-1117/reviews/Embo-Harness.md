### Embo-Harness
- **Title**: Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness
- **Institutes**: S-Lab, Nanyang Technological University; ACE Robotics; SenseTime Research; Xiamen University; Lenovo Robotics Lab; University of Connecticut
- **Source**: [link](https://arxiv.org/abs/2611.31201)  🔥 HF Trending ⬆️ 103   **📒 论文笔记**: [[Papers/2611-EmboHarness]]
- **核心**: Embo-Harness 把 GPT-6-Astra 放进闭环，直接产出桌面操作动作，并用携带式单因素实验比较 prompting、planning、动作执行和 tool use。仿真与真机必须分开读：Isaac Lab 上 RoboLab-120 全量 SR 83.3、Score 89.2，比 SenseNova-RoboRSI 的 57.1 / 69.9 高 26.2 个百分点和 19.3；真机四任务 zero-shot 合计 15/20，不是这个 83.3。最终配置是 GPT-6-Astra xhigh、640×360、短固定长度 absolute EEF chunk、short multi-action sequence，再加 VLA refinement。显式 joint、逐帧轨迹、显式规划和失败 reminder 都没有增益；直接预测 EEF 终点只比短程 EEF absolute 高 5.0 个百分点。
- **锐评**: 这篇值得看的是负结果，不是 83.3。显式 planning 61.7 低于边做边规划的 65.0，12 条失败 reminder 把 65.0 打到 60.0，异步 51.7 低于同步 58.3，自适应 chunk 总体 SR 只有 15.0，把执行权交给 VLA 的 selection 从 90.0 掉到 58.3。只报调好的系统，这些格子都会被藏掉。

  主叙事和表对不上。所谓 frontier-model-as-policy，模型大约只有 30% 的情况直接写关节值，其余是写代码调 IK；关掉 IK/FK 后 joint absolute 从 43.3 掉到 20.0，joint delta 从 48.3 掉到 16.7，逐帧 direct chunk 8 从 58.3 掉到 40.0。终点再叠 VLA refinement，20 任务子集从 90.0 抬到 96.7。拿这个栈去碾 π0 的 5.0、GR00T N1.6 的 7.2，比的是“前沿模型 + IK + VLA”对裸 VLA checkpoint。同表该看的是 agentic 的 SenseNova-RoboRSI 57.1；另一个 agentic 的 VoLo 只有 28.2。Table 2 不报 trial 次数，83.3 是一次全量还是多次，笔记里没有。AMP1 因外部高精度深度被排除，“高于表中所有给出指标的方法”只是表内边界。

  动作格式和空间目标两个说法都比证据响。笔记指出引言声称 end-effector 比 joint 更有效，但动作格式块 SR 是 joint delta 48.3、EEF delta 45.0、两边 absolute 都是 43.3；支持的是 joint 更慢（约 12–14 min 对 9 min），不是成功率更高。这块还发生在低分辨率、medium effort 上，Table 1 是携带协议，不是对最终系统的析因，不能和后面的 83.3 相减。表里另有一个 83.3，Score 是 86.7，出现在加上 action sequence 和 VLA refinement 之前；全量 Score 89.2；96.7 是 20 任务终点。三个格子不是同一个系统。EEF destination 只高 5.0 个百分点，正文自己写 slightly higher；20 任务×3 次里这大约是三次 episode。Table 6 是另一次、每任务 1 次的厘米误差：xhigh 加 640×360 平均仍有 9.07 cm，≤5 cm 只占 28.1%，和失败抓取的 11.04 cm 只是量级对照，不是配对。§4.3 把能力记到空间目标，同时写明差距也可能来自动作接口和数值生成——这句因果没有被实验拆开。

  干净的增益都很笨，而且绑死在一个 checkpoint 上。分辨率从 224×126 的 65.0 到 640×360 的 83.3，双视角 65.0 对单第三视角 30.0，这两刀比多数方法模块大。chunk 4/8/15/30 是 40.0 / 58.3 / 43.3 / 21.7，相对位移停在约 1×，不是学出来的时域策略。GPT-6-Astra medium 58.3 高于 high 的 51.7，xhigh 才到 65.0；同为 medium 的 GPT-6.1-Sol / Terra 只有 40.0 / 38.3。换到自家模型菜单，harness 结论就不成立。selection 的洞也没补：作者承认若先给 VLA 成败或置信度，委托仍可能成立，而 refinement 要 14.8 min、selection 只要 4.4 min。去掉历史视觉那一格没有 SR，只有 KV 命中率从超过 95% 掉到约 25%、8× token，不能写成“历史无用”。

  真机不要给仿真背书。四任务×5 次的 15/20 里，叠方块和装水果是 5/5，水龙头 2/5、插花 3/5，失败正落在小目标和倾斜腕部视角下的瓶口；对照是作者自己的起始设置 7/20，不是 π0.5。夹爪桌面也不能外推到灵巧手、locomotion 或触觉。
- **Rating**: `2` 👀 ，负结果和分辨率、视角、IK 探针值得留，但“模型即 policy、赢在空间目标、83.3 代表操作能力”三句和自己的表不匹配，真机 n=5 又是另一套实验。
