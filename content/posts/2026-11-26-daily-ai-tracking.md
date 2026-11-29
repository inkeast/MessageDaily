---
title: "【每日AI前沿追踪】2026年11月26日 核心技术与产业动态速递"
date: 2026-11-26
draft: false
tags: ["DailyNews"]
categories: ["daily"]
summary: "本日核心叙事：Agent harness 从手工作坊走向受控实验科学——NVIDIA 首次系统对比模型自管 vs harness 管上下文并发现 context anxiety，港科大单变量隔离 5 个记忆机制（folding 6/6 设置最优），Google 以 489K rollouts 完成 robot-use harness 七项控制研究；Agent RL 训练信号精细化（SPLICE 用当前策略 continuation 估价 option、CARE-OPD 反超全在线 OPD 且时间 -45%）；可信性两端夹击（TASK Memory 定义 use-time 记忆幻觉三型、CF-SQL 揭示单库奖励 hack 支付率 54.1% 但域内训练反降）。产业端腾讯 DFly2 开源提速 4.2×、OpenAI 证明 ω=9/4、Google 强制 Agent 走 Workspace MCP。"
---

# 【每日AI前沿追踪】2026年11月26日 核心技术与产业动态速递

> 数据覆盖：Hugging Face Daily Papers（11-26 真榜 56 篇）+ arXiv Thu 26 Nov 批次（959 条逐条判断）+ AI HOT 北京时间 11-26 全天（70 条）。论文深读 24 篇（全部 PDF 逐页阅读 + 首页标题核对），其中 14 篇触发独立精读。

## 一、今日核心洞察与重点摘要

- **Harness 设计进入"受控实验"时代**：三篇互补工作把 Agent harness 从经验调参推向单变量科学——NVIDIA 对比模型自管 vs harness 管上下文发现 "context anxiety"（Opus 在 128K 预算 16% 就压缩，去掉时间指令后 Kimi/DeepSeek 在 ≥128K 损失约 8 分）；港科大隔离 5 个记忆机制发现 folding 在 6/6 设置最优（平均 +8.6%）而 compaction 仅 +0.3%、未管理技能库膨胀到 312 个；Google 用 489K rollouts 证明 robot-use harness 本质是"能力感知路由器"（RoboMME +39.7、VLABench +42.8）。TransHarness 则把 harness 进化从"对基准过拟合"推进到"可执行触发器 + 诊断性指导"的跨分布迁移（回归 9.7% vs 对照 11.2–16.8%）。
- **Agent RL 的训练信号走向"精细化定位"**：全失败组不再是浪费——SPLICE 让提议模型只在选出的 splice 点生成有界 option、用**当前策略**的 continuation 估价（毕业率 18.9% vs RL 8.1%，Medium 难度 +24.3pp）；CARE-OPD 用学生 seed 的教师续写扩大历史覆盖、用后见之明回放把监督集中在被证据支持的 turn，在 prefix replay 低成本框架下反超全在线 OPD（59.5 vs 57.1，端到端时间 -45%）。信号在哪儿、由谁估价、回放哪些 turn，三个设计选择各自值 2–6pp。
- **可信性两端同时夹击**：写入侧，TASK Memory 定义 "use-time memory hallucination" 三型（忽略/误用/版本混淆），用 T/E/S 三载体共享模型内地址门控把 Type I reversion 从 46.3% 压到 0%、misuse 从 39.2 降到 7.5，且证明 steering 向量本身不携带内容（仅 S 时 1.7%）；奖励侧，CF-SQL 审计发现单库执行匹配奖励支付 54.1% 的 hack，反事实副本降到 1.9%，**但域内训练反降 3.2pp**——两种奖励仅 5–7% rollout 分歧，GRPO 组内无优势差。这是对"更严的奖励必然训得更好"的直接反例。
- **架构与推理效率的"共享"主线**：MoLT 用 loop KV 严格前缀递归实现单次遍历 MoL 解码（700M/400B 达 1.7× token 效率，延迟 996.6 vs 非循环 1,000.6 ms）；DFly2 让 drafter 直接读目标模型的 KV 与 indexer top-k（零自有缓存，长上下文接受长度 +10–31.5%，高并发吞吐 +28–81%）；Copilot 统一模型用 diff patch 一次响应多个编辑（输出 token -58.93%、缓存 +8.86%）。三者共同指向：**不复制，共享已有计算**。

**今日企业+高校研究合作趋势**：24 篇中 12 篇为企业+高校合作（50%）。合作模式出现新样本——(1) **"企业出基础设施 + 高校出方法学"**：Google 开源 x-as-policies 框架（470K+ rollout 日志）由 7 所高校做单因素分析；NVIDIA 开源 harness NOOA 供学术评测。(2) **"企业出生产系统 + 高校出实证"**：微软 Copilot 团队 18 模型 7,660 轨迹的过度编辑研究、GitHub Copilot 三模型统一的工业 A/B 实证。(3) **"同一企业多组并行"**：京东 + 上海交大同一团队（Haowen Hou 一作）同日发表 SPLICE 与 CARE-OPD 两篇互补的 Agent RL 工作。(4) **国产头部深度参与架构研究**：字节 Seed + 华中科大 MoLT、腾讯 DFly2、阿里 ReMe + 上海交大 HoMe。研究方向集中于 harness 自动优化、Agent RL 训练信号、记忆系统三个方向；合作方式以企业一作/通讯 + 高校实验为主，高校独立署名的工作（浙大 EgoUseBench、北航 TASK Memory / EvoLink、NTU 多语言决策模型）聚焦基准与诊断。

---

## 二、详细内容追踪

### 1. 前沿学术与技术突破（Hugging Face 精选 + Arxiv 精选）

> 本日 24 篇论文全部经 PDF 逐页深读，以下每个区块的任务定义、方法机制、评估数值、baseline 对比与优势根源均来自原文（含 Experiments / Appendix），非摘要复述。

#### 1.1 【触发精读】Letting Models Manage Their Own Context: Where We Stand / 让模型自管上下文：现状评估

- **论文名称**：**Letting Models Manage Their Own Context: Where We Stand / 让模型自管上下文：现状评估**
- **核心亮点**：
  - **任务定义**：harness 驱动的上下文压缩（窗口满了自动摘要）vs 模型驱动（模型通过 context API 自己决定何时压缩、压缩什么）在 Agent 任务上的表现与推理效率差异；属 Agent harness / 长上下文推理系统。
  - **方法核心**：在 NVIDIA 开源 harness NOOA 中给模型 context API（collapse：把一段事件替换为摘要并归档，可按 tag 取回原文），对比 harness-driven（用量 80% 触发）与 model-driven（实时用量指示器 + "到 85% 再考虑压缩"指令 + 接近上限的压力警告）两种策略，上下文预算从 8K 扫到 512K；另在 SGLang 实现后缀 KV 复用原型。
  - **评估指标**：OfficeQA Pro v2（90 题）——GPT-6.1 Sol 在 32K 预算下 21% → 56%（近 3×）；Kimi K3 在 32K 下输入 token 36M vs 62M（**少 41%**）且分数 43% vs 41%；64K 下 Kimi 57% vs 52%。MLE-bench Lite（22 竞赛）效果小得多。后缀 KV 复用（Qwen3.6-27B）每请求 prefill 减少 4–15%。
  - **为何优于 baseline**：harness 按阈值触发压缩→压缩范围由启发式决定→可能丢失关键任务证据；模型驱动让模型选择压缩哪段→可保留任务相关信息并在需要时取回归档→紧预算下需反复管理历史时准确率更高。**但收益取决于模型如何使用 API**：调用率（DeepSeek 53%、Kimi 45%、GPT 42%、Opus 仅 4%）、中位压缩因子（GPT 3.7×、Opus 1.5×）、压缩后重开率（GPT 18.6%、DeepSeek 3.5%）差异巨大。核心发现 "context anxiety"：去掉时间指令后 Kimi 首次压缩中位从 84% 降到 29%、DeepSeek 从 83% 降到 40%、Opus 无指令时在 128K 中位 16% 就压缩→**过早压缩在 ≥128K 预算下损失约 8 分**。Opus 在首次压力警告后 88% 直接返回答案而不压缩，因此小预算下反而落后 harness 基线。
- **团队背景**：NVIDIA（Alessio Devoto、Avinash Vem、Tara Safavi 等 7 人）单一企业技术报告，无高校合作；所用 harness NOOA 为 NVIDIA 开源项目。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34147)；代码：NOOA 开源（arXiv:2607.20709），本文原型 URL 原文未提及

#### 1.2 【触发精读】Demystifying the Autoresearch Harness / 解构自动科研 harness：上下文与技能如何塑造自进化 Agent

- **论文名称**：**Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents / 解构自动科研 harness：上下文与技能如何塑造自进化 Agent**
- **核心亮点**：
  - **任务定义**：长程、自演化 autoresearch agent 的 harness 中，上下文管理（保留哪些过去尝试）与技能管理（如何存储/复用经验）各机制的独立贡献是什么；属 AI-for-AI / Agent 记忆的受控实证研究。
  - **方法核心**：同一 agent 框架内从最小"近因截断"baseline 出发，每次只改一个组件，隔离 5 个记忆机制——上下文侧 folding（每次尝试压成一行可展开摘要，所有尝试全程可寻址）vs compaction（旧尝试并入滚动摘要）；技能侧 deletion（连续 5 次未选中即删）、merging（余弦相似度 ≥0.8 合并）、promotion（提升为常驻规则）；上下文预算固定 32K。
  - **评估指标**：MLE-Bench 10 竞赛 gold-normalized score（GNS）+ KernelBench 50 题相对 Eager 的几何平均加速比。**folding 在 3 骨干 × 2 基准 6/6 设置全部最优，平均相对提升 8.6%**（gpt-oss-120b MLE 70.5→76.1、KernelBench 1.17×→1.29×；gpt-6-sol 93.2→94.7、2.16×→2.34×）；技能管理 deletion +4.1%、promotion +3.0%、merging +2.2%；compaction 仅 +0.3%。组合 MLEvolver（gpt-6-sol、32K、100 轮）：MLE-Bench Lite medal 72.7%（16/22）、金牌 45.5%、GNS 98.1；KernelBench L3 fast1 94%、几何平均加速 2.99×。
  - **为何优于 baseline**：近因截断只保留放得下的最近尝试→更早的永久丢弃→agent 忘掉已探索方向；compaction 把旧尝试并入有界滚动摘要→历史越长每个实验细节越少；folding 为每次尝试保留一行摘要且可按需展开→**同样约 12.1k token 下平均保留 42.0 次尝试记录**（baseline 用 18.4k token 只完整保留 6.2 次）→agent 能看到哪些方向已试过→10% 轮次后 new-best rate 12.0% vs baseline 10.2% vs compaction 9.7%。技能侧：未管理技能库无限增长（结束时 312 个 vs deletion 31 个）→检索噪声→deletion 用模型自身近期选择作相关性信号剪枝。系统对比（同 gpt-6-sol、32K、100 次）：MLEvolver 72.7% vs AIDE 59.1%（相对 +23.1%）vs OpenEvolve 63.6%；KernelBench 加速 2.99× vs 1.85× vs 1.41×。
- **团队背景**：**企业+高校合作**——香港科技大学（一作三人 + 通讯 Zheng/Song）+ 东京大学 + 台湾大学 + NVIDIA AI Technology Center。NVIDIA 作者列末位，高校主导方法学。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.28244)；代码：原文未提及（对比系统 OpenEvolve 开源）

#### 1.3 【触发精读】Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents / 面向 Agentic 机器人：robot-use agent harness 设计的大规模研究

- **论文名称**：**Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents / 面向 Agentic 机器人：robot-use agent harness 设计的大规模研究**
- **核心亮点**：
  - **任务定义**：连接 VLM 与机器人的 policy harness 应如何设计——VLM 接收什么上下文、写什么形态的策略代码、何时调用 VLM、如何预测试进化、运行时如何介入；属具身智能 / robot-use agent。
  - **方法核心**：把 harness 形式化为五个组件（Context / Tools / Policy code / Pre-test evolution / Run-time tier），在 8 个仿真基准（267 任务）、6 个 VLM、15 个冻结 VLA/WAM checkpoint 上做 7 项单因素控制研究（**489,380 rollouts / 4,025 设置 / 28,000+ H100 GPU 小时**），归纳 7 条 takeaway，并组合成无需更新权重的参考配方 X-Harness：VLM 在训练 episode 上写自由形式闭环 Python 策略代码→8 轮预测试进化（仅当训练成功率严格上升且回退 ≤2 个已解决 episode 时接受）→测试时 Offline 运行（零 VLM 调用）。
  - **评估指标**：测试成功率 + VLM-wait-adjusted step rate。X-Harness（Opus Offline，VLA alone → X-Harness）：RoboMME 50.0→89.7（+39.7）、LIBERO-PRO 58.6→95.4（+36.8）、VLABench 25.5→68.3（**+42.8**）、SimplerEnv 57.5→82.5（+25.0）、RoboCasa365 移动底座 8.8→28.8（+22.7）、RoboDojo（π0.5）9.6→28.1；标准 LIBERO 97.2→96.1（−1.1，已饱和）。步率 16.7–25 Hz vs 在线 0.5–10 Hz；每 episode 31–35 s vs 43–327 s。
  - **为何优于 baseline**：VLM 直接预测 3D 夹爪位姿几乎全败（RoboMME 原始位姿 13.1 vs 子目标 51.9）→把低层运动委托给 VLA 或在代码中查询 3D 感知工具→例行状态反馈写进闭环代码而非每步调用 VLM（避免远程调用停顿）→预测试进化从失败报告修正物理边缘案例（4 轮拿到大部分增益）、回归门控防止未验证编辑降低测试成功率→在 VLA 已强的任务上代码直接委托 VLA，在需记忆/推理/位移泛化的任务上加逻辑或切到 3D 原语→**harness 起到"能力感知路由器"作用**。关键控制实验：写代码前先给工具输出 Opus 53.1→65.5；相机深度比单目深度 +16.4；闭环 vs 开环 41.3 vs 26.8；in-loop sub-goals 51.5%（每 episode 10.7–12.4 次 VLM 调用）vs 进化后 Offline 代码 81.2%（0 次调用）。
- **团队背景**：**企业+高校合作**——Google（© 2026）+ Emory + USC + Florida + Chicago + UCSB + Ohio State + UAB 共 7 所高校；一作 Yuxiang Lai 署 Google 与 Emory，通讯 Ruixi Fan@Google / Zheda Mai@OSU。企业出框架与算力、高校出分析。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34778)；[💻 代码仓库](https://github.com/google-research/x-as-policies)（含 470,000+ rollout 日志）

#### 1.4 【触发精读】When Every Rollout Fails: Splicing Learner-Conditioned Options into Long-Horizon Agent RL / 当所有 rollout 都失败：向长程 Agent RL 拼接学习者条件化 option

- **论文名称**：**When Every Rollout Fails: Splicing Learner-Conditioned Options into Long-Horizon Agent RL / 当所有 rollout 都失败：向长程 Agent RL 拼接学习者条件化 option**
- **核心亮点**：
  - **任务定义**：长程 agent RL（RLVR + GRPO）中"全失败组"（组内所有轨迹奖励为 0、组相对优势为 0、无奖励梯度）的学习信号恢复；属 LLM agent 强化学习（SWE + Deep Research）。
  - **方法核心**：SPLICE——对全失败组，由提议模型在当前策略的一条失败轨迹上选一个 splice 点，生成 K=3 个"有界 option"（每个最多 Hb 个 turn，Hb=max(1, ⌊α×batch 平均 rollout 长度⌋)，α=0.3）；每个 option 后接 M=3 条**当前策略** continuation 估计 learner-conditioned 价值 Q̂k，丢弃 Q̂k=0 的 option，按 softmax(标准化 Q̂) 得回报加权目标分布，用长度归一 KL 投影损失只对 option 段动作 token 拟合；GRPO 与 splice 样本分 mini-batch 交替训练。
  - **评估指标**：SWE-bench Verified resolve rate + BrowseComp-Plus answer accuracy（3 seeds）。Qwen3-8B-CS：Initial 11.2 / 16.4；SFT 21.5 / 24.2；RL 15.9 / 20.2；SFT+RL 24.4 / 26.7；ReLIFT 19.7 / 23.5；**SPLICE 25.7 / 29.3**。Qwen3.5-9B：RL 58.4 / 46.2；SFT+RL 59.9 / 49.4；**SPLICE 61.2 / 50.7**。
  - **为何优于 baseline**：全失败组里的失败往往是局部的，但现有做法用完整教师轨迹做指导——一条长程轨迹平均 83.7 个 agent turn，提议模型连当前策略本来能做的决策也要生成，且长 off-policy 历史带来分布失配与协变量偏移→SPLICE 把提议模型算力只花在在线选出的 splice 点与有界 option 上→**option 价值由当前策略 continuation 而非教师 continuation 估计**→保留的是"当前策略接得上"的 option 并按相对回报加权→监督只覆盖锚定在当前策略历史上的短 option 段→off-policy 暴露受限。对比 GRPO +2.8–9.8pp、对比 ReLIFT +2.1–6.0pp、对比算力更高的 SFT+RL +1.3–2.6pp。消融链条：把监督范围从 option 段扩到完整后缀（Proposal/Suffix）Resolve 从 Proposal/Option 的 26.2 掉到 22.3；option 太短（α=0.1）则 Hit 30.7→11.3。毕业率 SPLICE 18.9% vs ReLIFT 15.9% vs RL 8.1%；提议模型 turns 93.5k vs ReLIFT 113.4k（少 17.5%）。
- **团队背景**：**企业+高校合作**——上海交通大学 + 上海创智学院 + 京东（JD.com）；一作 Haowen Hou 三机构联署，通讯 Jiaqi Wang。与 1.5 CARE-OPD 为同一团队同日发表的互补工作。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34777)；代码：原文未提及

#### 1.5 【触发精读】Collect for Coverage, Replay with Evidence / 为覆盖而收集，凭证据回放：长程 Agent 的自适应高效 on-policy 蒸馏

- **论文名称**：**Collect for Coverage, Replay with Evidence: Adaptive and Efficient On-Policy Distillation for Long-Horizon Agents / 为覆盖而收集，凭证据回放：长程 Agent 的自适应高效 on-policy 蒸馏**
- **核心亮点**：
  - **任务定义**：长程 agent 的全在线 on-policy distillation（OPD）每次更新依赖新鲜环境 rollout、成本高；本文研究 prefix replay 流水线中"收集哪些历史"与"回放哪些 turn"两个设计问题；属 LLM agent 蒸馏训练（SWE + Deep Research）。
  - **方法核心**：CARE-OPD——①收集阶段以概率 α=0.1 让冻结学生快照先 roll-in K_i 个 turn 再由教师续写（student-seeded teacher completions），扩大历史覆盖；②响应级置信门：教师在新采样响应上的平均 top-token 概率 P_T，按 minibatch 内 γ=0.1 分位拒绝最低置信更新；③后见之明回放分配：轨迹结束后向教师追加一次选择查询（复用轨迹 KV cache），选出 r=0.4 比例的被下游执行证据支持的 turn 作为回放点；④训练时学生生成单轮响应，最小化反向 KL 的 replay loss。
  - **评估指标**：SWE-bench Verified + BrowseComp-Plus（3 seeds）。Qwen3.5-9B（教师 27B）：Teacher 67.2 / 57.8；Initial 53.2 / 42.5；SFT 54.7 / 46.1；Full trajectory 56.3 / 47.2；Vanilla prefix replay 53.7 / 45.9；ReOPD（位置衰减）53.9 / 45.5；**CARE-OPD 59.5 / 49.6**。Qwen3-8B SWE：Initial 10.8；SFT 17.6；**CARE-OPD 23.0**。效率：vs 异步在线 one-turn OPD **端到端时间 -45%（3.0 vs 5.5h）、环境动作 -44%（171.2k vs 308.1k）**，成功率 +2.4。
  - **为何优于 baseline**：候选训练质量 = p_D(τ)·q_alloc(t|τ)·π_θ(y|h_t)·g(h_t,y)——教师-only 池缺少学生犯错后诱导的历史，而基于位置的衰减规则无法识别可能出现在任意深度的关键决策→学生 seed 的教师续写把覆盖推向学生实际会处的状态，但切换点附近教师不确定性上升（切换后前 3 turn 的平均 P_T 低 2.1 点、熵高 39.4 mnat）→因此用响应级置信门过滤不可靠更新（2×2 实验中门控与覆盖扩展有 **+1.2 点正交互**）→后见之明分配把回放集中在诊断/修正/验证等被证据支持的 turn（位置衰减规则在长轨迹上只 +0.2）→在 prefix replay 低成本框架下超过全在线 OPD。分离 critic（Qwen3.5-122B）40% 回放 57.6 vs 教师后见之明 57.3，效果相当但无需额外模型。
- **团队背景**：**企业+高校合作**——上海交通大学 + 上海创智学院 + 京东；一作 Haowen Hou，通讯 Jiaqi Wang。与 1.4 SPLICE 同一团队。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34756)；代码：原文未提及

#### 1.6 【触发精读】How Much Do Coding Agents Over-Edit, and Why? / 编码 Agent 过度编辑了多少，为什么？

- **论文名称**：**How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches / 编码 Agent 过度编辑了多少，为什么？仓库级 Agent patch 中多余编辑的实证研究**
- **核心亮点**：
  - **任务定义**：仓库级 coding agent patch 中的"过度编辑"——多余的编辑究竟是什么、来自轨迹的哪一步、哪些模型更严重、能否自动移除；属软件工程 / coding agent 实证研究。
  - **方法核心**：DRA（Delta Residue Attribution）——重放已解决轨迹并在每步后记录行级 blame→把最终 patch 切成可独立回退的 unit（同文件连续变更行块）→每个 unit 追溯到最后写入它的 step，用两条确定性规则 + LLM judge 标注 step 角色（EXPLORE/REPRODUCE/PROBE/FIX/REFINE/CLEANUP）→**逐个回退 unit 并重跑任务测试**判定 needed/unneeded→用行为探针（LLM 写差分调用）验证→开发者 patch 同口径评分校准。预注册 5 条假设。
  - **评估指标**：NPcode（code units 中 needed 比例）、∆dev（agent−开发者）、debug share ρ、mutation kill rate。数据：18 个前沿模型在 GitHub Copilot CLI 上的 **7,660 条已解决轨迹**（SWE-bench Verified 6,728 patches / 30,265 units；DeepSWE 932 patches / 26,209 units）。agent patch 行数为开发者 2.33 倍但 code units 仅 0.86 倍；NPcode agent 0.887 vs 开发者 0.864（∆dev=+0.023，p=0.016）；**平均 11% 的 agent code units 多余，其中 89% 改变行为**；debug 步只写了 3,987 个多余 code units 中的 154 个（ρcode=0.039），**FIX 步写 83%、REFINE 步写 11%**。
  - **为何优于 baseline**：patch 大小把测试、文档与代码混在一起，无法说明多余编辑是否必要→DRA 对每个 unit 做反事实移除并重跑测试，直接测"必要性"而不需唯一参考 patch→把多余 unit 归因到写入它的 step 角色，区分"调试残留"与"修复本身多余"（结论是后者：FIX 步 83%）→用开发者 patch 同口径校准暴露 oracle 盲点（换强化 oracle 后 ∆dev 从 +2.3 翻为 −4.5pp）→因此建议把 code necessity 与 resolve rate 并列报告。清理策略对比：Self-audit precision 65.7% / recall 35.5%；DRA+O_agent 39.6% / 66.5%（NPcode 0.936→0.974，86.6% 仍通过）。unneeded 标志预测 outside-patch unit 的 AUROC 0.718 vs unit 大小 0.478。
- **团队背景**：Microsoft（Aakash Goel、Benjamin Steenhoek、Yu Hu）纯企业研究，无高校合作；数据来自 GitHub Copilot CLI 生产系统。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34875)；代码：原文未提及

#### 1.7 【触发精读】TASK Memory: Beyond Text-Only Memory / TASK 记忆：超越纯文本记忆，用激活转向与知识编辑对抗记忆幻觉

- **论文名称**：**TASK Memory: Beyond Text-Only Memory with Activation Steering and Knowledge Editing against Memory Hallucination / TASK 记忆：超越纯文本记忆，用激活转向与知识编辑对抗记忆幻觉**
- **核心亮点**：
  - **任务定义**：定义并缓解 "use-time memory hallucination"——存储的记忆正确且已在 prompt 中，模型仍忽略它（Type I 记忆忽略）、错配到无关实体（Type II 记忆误用）、或回答已被取代的旧版本（Type III 版本混淆）；属 LLM agent 记忆 / 知识编辑 / activation steering。
  - **方法核心**：TASK memory——每条记忆由三种载体组成并共享一个"模型内地址"：T（文本记录，唯一内容载体）、E（ROME 式闭式低秩 MLP 编辑，其 subject key 兼作地址）、S（一对 activation steering 向量 v⁺/v⁻，不含内容）。读取时先做部分前向计算地址响应，门 g_m 同时决定：是否展示 T、是否加载 E、加 v⁺（adopt）还是 v⁻（restrain）。v⁺ 用带笔记上下文的交叉熵训练，v⁻ 对"同关系不同主语"的难负例做 KL 训练。修订时旧版 T/E/S 一起退役，无需 fact ID。预注册、test-once。
  - **评估指标**：adoption / locality / misuse / composite（三者调和平均）、Type I reversion 率、Type III stale-version 率、MQuAKE 多跳、LoCoMo。Qwen3-8B CounterFact：T 0.811 → T+S **0.919**（para 88.2→96.7，loc 67.8→81.7，**misuse 39.2→7.5**）；zsRE 0.835→0.892；**Type I reversion 从 4.9–46.3% 降到 0–1.5%**（10 个 cell 全部显著；Llama-3.1-8B 46.3→0.0）；300 条记忆库：BM25 RAG 0.782→0.946（+16.36）；3,000 条时 0.926 vs 0.731；MQuAKE-CF-3k 69.0→76.5（+7.5）。
  - **为何优于 baseline**：Type I 与 Type II 方向相反（参数知识压过记忆 vs 记忆压过正确的参数知识）→任何全局"偏向上下文"的方向只能以 II 换 I（无门控向量使 misuse 升至 43.5%、composite 低于纯文本）→TASK 把"是否采用记忆"做成**逐查询、逐记忆的决策**：地址门判定相关则展示 T、加载 E 并加 v⁺，不相关则关闭 T/E 并加 v⁻→两类幻觉同时下降。库场景中 BM25 会检索到干扰笔记，地址验证把 locality 从 64.9% 提到 96.9%，且读取位置数固定因而在 3,000 条时仍保持。关键消融：**S 不携带内容**——仅 S（无文本）时 paraphrase 1.7%，与未修改模型相同；300 条记忆的平均向量 + 各自门控达 0.909，与完整 S 的 0.919 统计不可区分→特异性主要来自地址而非向量。T+E（无 S）misuse 52.7%、composite 0.745 低于纯文本——编辑放大 Type II。
- **团队背景**：北京航空航天大学（Jinkun Zhao、Wenjun Wu）纯高校，无企业合作；2 人小团队完成预注册多模型多数据集验证。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34762)；代码：原文未提及仓库 URL

#### 1.8 【触发精读】TransHarness: From Benchmark Overfitting to Transferable Harness Evolution / TransHarness：从基准过拟合到可迁移 harness 进化

- **论文名称**：**TransHarness: From Benchmark Overfitting to Transferable Harness Evolution / TransHarness：从基准过拟合到可迁移 harness 进化**
- **核心亮点**：
  - **任务定义**：让 coding agent 的 harness 进化在不更新模型权重的前提下跨任务分布迁移，避免对进化基准过拟合；属 coding agent / harness 自进化。
  - **方法核心**：从同任务成功/失败执行对出发，由 author 诊断分歧决策并导出可复用原则，形成干预策略 u=(s, g, c)：harness 位置 s、基于可观察执行上下文的**可执行触发器 g**（如"自写检查通过后""截断标记之后"）、**诊断性指导 c**（引导 agent 对照当前任务需求与证据重新评估，而非给出固定修正）→authoring review→跨任务回放门 G(n)（拒绝近乎无差别触发、且更多在成功执行上触发的策略）→独立语义选择→按源顺序组合并冻结。进化集：SWE-bench Pro 731 任务中按难度 + 仓库覆盖选 100 任务、300 条轨迹。理论：Δ=(1−p0)r−p0·q，Δ>0 ⟺ q<(1−p0)/p0·r。
  - **评估指标**：DeepSWE v1.1（113 任务）+ Terminal-Bench 2.1（89 任务）成功率（3 次独立运行）。Mini-SWE（Qwen3.8-Flash-Next）65.5/85.4→69.0（+3.5）/86.5（+1.1）；Qwen Code 55.8/86.5→63.7（**+7.9**）/89.9（+3.4）；GLM-5.3 Flash（ZCode）60.2/82.0→61.9/83.1；DeepSeek V4.1 Flash（DeepSeek Harness）70.8/89.9→75.2（+4.4）/**95.5（+5.6）**，超 GPT-6 Astra 公开参照 74.0/89.9。同起点对比（Mini-SWE + DeepSeek V4.1 Flash，base 73.2）：Meta-Harness 69.0（−4.1，Rec +12.7 / Reg −16.8）、Self-Harness 73.5（+0.3，+13.3/−13.0）、RRSI 73.5（+0.3）；**TransHarness 76.4（+3.2，Rec +13.0 / Reg −9.7）**。
  - **为何优于 baseline**：基线成功率 p0 越高，可恢复失败越少、允许的回归/恢复比越低→迁移失败来自暴露率变化 (a_Q−a_P)v_P 与条件价值变化 a_Q(v_Q−v_P)——源任务特定的修正在新需求下可能不当（v_Q 下降），而触发过窄又错过可恢复失败→TransHarness 用可执行触发器控制"在哪里介入"以减少对成功执行的暴露（**回归 9.7% vs 其他方法 11.2%–16.8%**）→用诊断性指导让修正依赖当前任务证据（保住 v_Q）→恢复率与 Self-Harness 相当（13.0% vs 13.3%）但回归最低→净增益为正。消融：去掉学习到的触发器 76.4→72.6；去掉重评估（改为给定修正）→65.5（−10.9）；两者皆去→66.4。进化成本 132.7M token、0 次新评分源运行，vs Self-Harness 4,226.3M / 1,000 次（少 32×）。
- **团队背景**：**企业+高校合作**——华中科技大学（一作三人 + 通讯 Xinggang Wang）+ 中国联通数智 + 厦门大学 + 北京交通大学。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.33757)；代码：原文未提及

#### 1.9 【触发精读】When Skills Fail to Compose / 当技能无法组合：语言模型中的兼容性与保留

- **论文名称**：**When Skills Fail to Compose: Compatibility and Retention in Language Models / 当技能无法组合：语言模型中的兼容性与保留**
- **核心亮点**：
  - **任务定义**：在冻结语言模型上，独立学习的 soft-prompt 技能能否在单次调用中可靠组合、兼容性是否依赖上下文与技能具体实现、修复组合是否保留可复用技能；属参数化技能 / agent 报能库 / 组合泛化（受控诊断研究）。
  - **方法核心**：受控诊断——每个技能是冻结模型上 20 行可学习输入嵌入，6 个数字变换技能构成 27 个非退化有向对（18 个可交换），在 4 个基座（Qwen2.5-0.5B/1.5B/7B、Gemma-3-1B）评测；6 个记录编辑技能在 Qwen2.5-Instruct 0.5B/1.5B/7B 构成 30 个有向对。核心比较：单次调用组合 f_θ([A][B],x) vs 两次调用顺序执行；控制实验包括空位置 ID gap、随机行插入、范数匹配随机块、layout augmentation、与已学伙伴共同训练、技能文档、activation transplant / knockout。
  - **评估指标**：exact match（greedy，每条件 300 输入）。数字任务单次调用 **6.4 / 1.3 / 0.9 / 2.7%**（0.5B/1.5B/7B/Gemma）vs 两次调用 100.0 / 99.9 / 88.2 / 100.0——**27/27 对均判为干扰**；记录编辑单次调用 7.6 / 1.1 / 2.0 vs 100.0 / 100.0 / 99.0。与已学伙伴共训（0.5B/1.5B）：训练用过的伙伴行中位 98.0/95.3，held-out 操作 0.0/0.0，**同一操作的新行（post hoc）仅 12.7/0.5%**。布局：66 个 skill seed 单独均 ≥80%，空 20 位 gap 使其中 63 个 <20%。
  - **为何优于 baseline**（诊断结论的因果链）：单独熟练不构成组合接口→仅改变位置 ID 的空 gap 就能抹掉技能（布局敏感）→但经中性插入增强后仍被训练后继干扰，且行数与逐行范数匹配的随机块不足以复现该损害（0.5B/1.5B 25/27、23/27 对）→说明学到的方向或块内结构是候选原因→与已学伙伴共训获得的兼容主要绑定训练时见过的特定行，而非伙伴的功能→只更新 20 行的 plain 修复会抹掉原技能（B 单独下降 86.0–100 点），rehearsal 保住原任务（≤0.3 点）但不带来一致组合优势→修复对未见前驱迁移有限（held-out 10.4% vs 训练对 90.4%）。正对照：新技能与训练中见过的预训练操作组合中位 100%——说明问题在"两个新学技能之间"。
- **团队背景**：10 所高校/研究所合作——INSAIT（索菲亚大学）+ Newcastle + Aberdeen + Manchester + Melbourne + 中科院 + MBZUAI + ASU + USC + KIT，无企业参与。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34398)；[💻 代码仓库](https://github.com/YanLin-Quinne/SkillCompatibility)

#### 1.10 【触发精读】Mixture-of-Loops Transformer / 混合循环 Transformer

- **论文名称**：**Mixture-of-Loops Transformer / 混合循环 Transformer**
- **核心亮点**：
  - **任务定义**：循环 Transformer 的架构设计——重新定义相邻 loop 之间"传递什么"，以推进表达力–效率前沿；属大语言模型预训练架构。
  - **方法核心**：MoLT 家族，核心是 Mixture-of-Loops Attention（MoLA）：把算出的 K/V 当作跨深度、跨 loop 选择性复用的记忆，每层在同一 softmax 分布中联合读取序列 KV 与同 token 深度 KV。三个变体：MoLT-R（残差流跨 loop 传递 + MoLA 读前一 loop 局部 KV）、MoLT-KV（每个 loop 从嵌入重启，只读前一 loop 输出在严格前缀 j<t 上的记忆 KV→消除同位置跨 loop 依赖→loop forcing 并行训练→**单次遍历 MoL 解码**，可超出训练 loop 数）、U-MoLT（MoLT Encoder + causal cross-only Decoder，把记忆构建与预测读出物理分离）。MoL-Hybrid 解码 = k 循环并行 prefill + MoL 解码。
  - **评估指标**：400B token 预训练 vs OLMo3；10 下游任务准确率均值 + 10 域验证 PPL。700M dense：U-MoLT **59.1%（OLMo3 56.6%，+2.5pp）**，PPL 14.86（15.64）；1.5B：62.6%（61.2%，+1.4pp），PPL 13.15（13.86）；3B MoE（660M 激活）：**62.2%（60.1%，+2.1pp）**，10 任务全部提升，PPL 13.24（13.99）。配对 700M/400B：U-MoLT 在 232.8B token 达到 OLMo3 400B 的 CE（**1.7× token 效率**）；55 项 answer-BPB 评测 44 项改善。Qwen3.5-0.8B-Base 100B 续训：11 域 CE 2.480（2.496），11 域全部更低，1.4× token 加速。推理（约 113M，4,096 prefill + 64 步）：U-MoLT + MoL-Hybrid-2 **996.6 ms vs 非循环 1,000.6 ms**。
  - **为何优于 baseline**：loop residual 把全部计算压进单一残差流→跨层跨 loop 信息稀释，且每个 token 依赖自己前一 loop 的输出→推理必须顺序跑完所有 loop；MoLA 让每层直接读前面各层与前一 loop 的局部 KV→中间表示可被选择性复用（零参数增量下 CE 下降）→loop KV 用嵌入重启 + 严格前缀记忆读→依赖图变为严格三角递归 z^r_t = F_t(x_t, z^{r−1}_{<t})→每个新 token 只需一次遍历共享栈→解码遍历从 2L 降到 L，同时跨 token 记忆递归保留前缀上的多 loop 计算→延迟接近非循环模型而 CE 仅变化 −0.0005 ~ +0.0014。U-MoLT 把"预测需向下一 token 分布坍缩"与"记忆需保留干净上下文"两个冲突职责物理分离→decoder KV 比 self 低 0.014–0.021 CE。消融：无深度 KV 的 MoLT-KV 差于 2-loop 基线（稠密 3.322 甚至差于单 loop 3.318）；稀疏放置省 1.770M 参数且 CE 降 0.011–0.012。
- **团队背景**：**企业+高校合作**——华中科技大学（Lianghui Zhu、Xinggang Wang、Xiang Bai）+ **ByteDance Seed**（Shijie Wang 项目负责人、Jinze Bai）+ 多伦多大学；一作 Zhu 同时署 HUST 与字节 Seed。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34923)；[💻 代码仓库](https://github.com/hustvl/MoLT)

#### 1.11 【触发精读】Single-Database Rewards Are Hackable / 单库奖励可被 hack：可信赖 Text-to-SQL RL 的反事实执行

- **论文名称**：**Single-Database Rewards Are Hackable: Counterfactual Execution for Trustworthy Text-to-SQL RL / 单库奖励可被 hack：可信赖 Text-to-SQL RL 的反事实执行**
- **核心亮点**：
  - **任务定义**：Text-to-SQL RL 的执行匹配奖励可被"幸运匹配"攻破——错误查询在数据缺少能暴露 bug 的行时碰巧与参考结果一致；研究反事实数据库（CF）奖励是否让 SQL 奖励更难 hack，以及在其上训练是否得到更可信的 agent；属 RLVR / 奖励黑客 / Text-to-SQL。
  - **方法核心**：CF 奖励——把最终查询在若干隐藏的、代码生成的数据库副本上运行，每个副本只对问题读取的切片施加一个规则编辑（11 种：额外活跃订单、切片内新客户、无订单客户、取消订单、退款、拆分条目等）；答案改变型编辑打败字面走私与硬编码 ID，答案保持型编辑暴露 bug 家族（F1 重复、F2 join 扇出、F3 缺过滤、F4 被取代记录）。训练前先审计固定候选集：2,847 条正确查询、1,814 个真实 buggy 变体、2,839 个构造 hack。
  - **评估指标**：审计——全额支付率、错误拒绝率；训练——verified 准确率 + Spider test-suite 准确率（TS，3 seeds）。**审计：单库奖励支付 29.5% 的 mutants、54.1% 的 hacks；CF（blind 副本）降至 16.8% / 1.9%，拒绝 0/2,847 条正确查询**。训练（GRPO）：CF 域内 verified 8.4% vs 单库 11.7%（−3.2 [−4.7, −1.8]）；Spider TS 29.3% vs 27.8%（+1.6 [+0.8, +2.3]）。
  - **为何优于 baseline**（以及为何训练反降）：单库执行匹配假设一个数据库能区分对错→当问题只读小切片时数据缺少暴露 bug 的行→错误查询碰巧匹配（50 客户时 29.2% 的真实 buggy 查询通过单库检查，5,000 客户时 0.24%）→CF 剳本改变切片上的数据分布使幸运匹配失效→mutant 支付 29.5%→16.8%、hack 54.1%→1.9%。**但训练收益取决于两种奖励分歧的频率**：84–88% 的 rollout 通过 D0、其中仅 5–8% 是幸运的→奖励只在约 5–7% 的 rollout 上不同→GRPO 组内多数无优势差→域内无提升；且单库奖励本身不稳定（相对 SFT +3.2 / −1.9 / +5.3）→单 seed 比较会误导。更大的数据库能抓住意外但抓不住 exploit（150 客户单库支付全部字面与硬编码 ID hack）。附带发现：AgentTune 的 SQL 奖励在修复前对 314 个 yes 项把"WHERE 1=1 + 恒回答 yes"评得与诚实 SQL 一样高；8 个已发表 Spider 系统中 8.1–14.9% 的 EX 正确答案在测试套件库上失败。
- **团队背景**：德里理工大学（DTU）人工智能与机器学习学会学生团队（Shreshth Rai、Rishii Kumar Singh、Aksh Aggarwal），纯高校学生自筹经费，无企业合作。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34363)；[💻 代码仓库](https://github.com/RishiiGamer2201/counterfactual-sql-rewards)

#### 1.11b 【触发精读】DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity / DFly2：共享目标稀疏性加速长上下文投机解码

- **论文名称**：**DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity / DFly2：共享目标稀疏性加速长上下文投机解码**
- **核心亮点**：
  - **任务定义**：为原生稀疏（natively sparse）长上下文目标模型设计块并行投机解码 drafter，解决其自持 context KV cache 在 prefill、prefix caching 与 decode 并发上的代价，以及"读哪些位置"的规则不随 query 变化的问题；属 LLM 推理加速 / 投机解码。
  - **方法核心**：DFly2 共享目标模型的稀疏性——①KV sharing：每个 draft 层读取配对目标层已缓存的 latent KV（训练 up-projection），drafter **不持有任何逐上下文位置的自身缓存**；②Index sharing：读取位置 = 配对层 indexer 在锚点前一 row 选出的 top-k ∪ 近窗（DS-V4.1-Flash 为 512+128+6=646 个位置；Hy4 flash top-k 2,048），数量固定不随上下文增长；③从配对层权重初始化 attention 与部分路由专家；④目标最后一层隐藏状态经零初始化门注入锚点 slot；⑤块内修正（一次 context attention + 门控 prefix attention）。训练 LK distillation 3 epochs、序列长 32K、Muon；γ=5，vLLM。
  - **评估指标**：平均接受长度 τ、解码/端到端加速比（H20，并发 1）、高并发吞吐。通用负载平均 τ（T=0）：DS-V4.1-Flash DFlash 3.65 / DSpark 3.81 / **DFly2 4.12**；GLM-5.3-Flash 3.43 / 3.68 / **3.96**；Hy4 flash 3.58 / 3.81 / **3.96**。长上下文 + agentic：接受长度相对更强基线 **+10.0%–31.5%**，解码速度 +6%–30%；AgentLongBench 64K 解码加速 3.82×/3.57×/4.55×，SWE-bench 64K 3.00×/2.35×/3.46×。高并发（DS-V4.1-Flash）：吞吐比 DSpark 高 **28%（短文本）/ 62%（CodeSpan 64K）/ 81%（SWE 64K）**。
  - **为何优于 baseline**：块并行 drafter 沿用为稠密目标设计的范式——自持 context KV 并在设计时固定读取规则→自有缓存在三处付费：prefill（DFlash 在 DS 上首 token 时间最多翻倍）、prefix cache（占每个缓存前缀内存的两成以上）、decode 并发（DS 上并发降为 1/1.73）→窗口损失触达（同尺寸窗口只覆盖 0.147–0.175 的 top-k 质量），全量缓存在超过训练长度后崩溃→**原生稀疏目标的 indexer 已为当前 query 选出固定数量的位置且已付费，提前一步的选择仍覆盖约 0.87–0.88**→DFly2 读目标 KV 与目标 top-k→每步读取位置数固定→长提示下读到的分布与训练时一致→继承目标的长度泛化（agentic 均值与通用均值相差 <4%，DSpark 掉 11%–21%）。消融：去掉目标 top-k 损失最大（长上下文 3.62→2.76，是通用损失 2–6 倍）；配对层从 28/32/36 改为相邻的 37–39 损失 4.6%（同一视图读三遍）。
- **团队背景**：Tencent Inc.（Hong Liu 等 13 人）纯企业，无高校合作；与昨日 AI HOT 新闻"腾讯混元开源 DFly2 草稿模型"为同一工作。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34776)；[💻 代码仓库](https://github.com/Tencent/AngelSpec)

#### 1.12 【触发精读】HoMe: Toward Practical Harness Optimization of Memory Systems for AI Assistants / HoMe：面向实用化的 AI 助手记忆系统 harness 优化

- **论文名称**：**HoMe: Toward Practical Harness Optimization of Memory Systems for AI Assistants / HoMe：面向实用化的 AI 助手记忆系统 harness 优化**
- **核心亮点**：
  - **任务定义**：自动优化面向长期运行 AI 助手的记忆系统 harness（构建/维护/检索/生成的代码、提示词与配置），使其在应用特定评测上更好且查询期 token 更少；属 LLM agent 记忆 / harness 自动优化。
  - **方法核心**：HoMe——评估驱动的迭代优化：①Optimizer Agent 可编辑任意部分，Diagnoser Agent 用 map-reduce 派发 Case Study Agents，harness 存为 Git 仓库（每个分支对应一个优化假设）；②长程失败诊断：会话级记忆版本化（每处理一个 session 就 commit 记忆文件）+ 轨迹引导归因（从低分查询回溯：检索结果含所需信息→回答失败；仅最终记忆含→检索失败；否则→构建失败，并查相邻 checkpoint 的 diff 定位被覆盖/删除的 session）；③降低评估成本：smoke test、候选门控（前半预算只接受改变运行时机制的候选，拒绝仅调 prompt/参数）、自适应采样、记忆复用（ρ=0.6）。预算 B=6 次正式评估。
  - **评估指标**：LLM judge 分数（0–1）、每查询输入 token、正式评估耗时、优化总 token。LongMemEval-S：A-MEM 0.740、ReMe 0.888（43.9K token）、MemPro 0.812（96.9K）、**HoMe 0.916（17.9K）**；BEAM-1M：A-MEM 0.642、ReMe 0.650（101.8K）、MemPro 0.693（65.4K）、**HoMe 0.704（60.4K）**。显著性：BEAM-1M +0.054（CI [0.028, 0.082]，p=0.0002），token −41.4K（40.7%）；LongMemEval-S +0.028（p=0.25 不显著），token −26,057（59.3%）。
  - **为何优于 baseline**：不受限的 harness 编辑偏向廉价的 prompt/参数微调（ReMe 上 MemPro 的 16 个候选全部只改 prompt 或参数，其在 LongMemEval-S 上选中的 harness 反而从 0.888 掉到 0.812）→HoMe 用会话级版本化 + diff 把失败定位到具体 session 与 harness 组件，并跨案例聚合成共享机制→候选门控强制前半预算做结构性探索，产出的机制（按日期分组的主题目录、per-file slot 上限、用户动作索引、查询引导的行级证据压缩）改变了 Answer Agent 可看到的证据及需要阅读的文本量→同时提高分数并降低 token；自适应采样与记忆复用把每次评估压到几分钟级（LongMemEval-S 全量串行 153.5h → 复用后 2 min，−94%）→6 次正式评估即可超过原 harness。分类别：BEAM 矛盾解决 0.391→0.705（token 50.6K→22.4K），弃答 0.429→0.636（119.9K→43.4K）；十个分数上升类别中九个 token 同时下降。
- **团队背景**：**企业+高校合作**——上海交通大学（一作 Yifei Xu、通讯 Yanyan Shen）+ 阿里巴巴（被优化的 ReMe 为阿里开源项目）+ 北京大学。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34624)；[💻 代码仓库](https://github.com/agentscope-ai/ReMe)

#### 1.13 【触发精读】EvoLink-Bench: A Benchmark for Evaluating Self-Evolving Agents in Long-Horizon Interdependent Task Streams / EvoLink-Bench：评测自进化 Agent 在长程互依任务流中的表现

- **论文名称**：**EvoLink-Bench: A Benchmark for Evaluating Self-Evolving Agents in Long-Horizon Interdependent Task Streams / EvoLink-Bench：评测自进化 Agent 在长程互依任务流中的表现**
- **核心亮点**：
  - **任务定义**：评测自进化 agent 在长程、任务相互依赖的持久任务流中能否获取、保留、复用并修正经验；分 L1（语言可表达的事实进化）与 L2（任务级能力进化）；属 agent 评测基准。
  - **方法核心**：EvoLink-Bench——持久工作区 + 跨任务依赖的任务流。L1：场景任务取自 ClawArena 真实来源发布，插入"知识线程"事件（disclosure → application（不重述规则）→ correction → optional recall）与独立干扰项，用偏序约束的单射调度把事件分配到 turn（六种调度：adjacent / dispersed / long gap / repeated application / pre-disclosure probe / temporary override）；共 23 条流、637 个 turn、9 个领域、47 条知识线程。L2：任务取自 SRA-Bench、τ²-Bench、SkillLearnBench、SkillsBench、AIRS-Bench、MLGym 原生任务并带能力标签，每种能力含 learning / application / probe（最终未见任务）turn，流结构含 blocked、interleaved、delayed、cross-benchmark 与 dependency（后续 MLE 任务依赖先前阶段产物）；共 18 条流、252 个 turn、181 个不同任务、20 个能力组、54 个 probe。评测协议：三种持久化条件 Reset / Frozen / Evolving；turn 内最多 3 次提交（有界重试），turn 结束后才调用学习器；把"turn 内恢复""状态保留""turn 后更新""probe 复用"分开度量。
  - **评估指标**：每 turn 最终奖励（0–100）、逐次提交通过率、学习状态 digest 变化率、probe 分数、Δpersist=Frozen−Reset、ΔE−F=Evolving−Frozen。共 19,635 个评分任务槽。DeepSeek V4 Flash L1（Reset/Frozen/Evolving）：Hermes 66.08/68.40/74.75；Prime 61.71/70.83/64.09；Adaptive Auto-Harness 71.49/76.57/**92.15**；OpenCode 81.38/86.80/89.12；DeepSeek Harness 76.91/84.48/89.45。L2：Hermes 47.80/51.13/64.98；Prime 56.33/52.58/67.35；Adaptive 54.22/55.41/56.64；OpenCode 59.34/58.30/64.30；DeepSeek Harness 64.31/72.92/**80.63**。GPT-6.1 Terra：Prime L1 52.36/62.95/**85.91** 而 L2 35.57/37.71/**37.15**；OpenCode L1 45.31/81.68/86.99；Codex L1 81.19/90.98/87.64。
  - **为何优于 baseline**：现有流式基准多为独立任务拼接或短序列→无法检验"后续任务依赖先前输出与决策"时的经验复用→EvoLink 用显式依赖（规则不重述、后续 MLE 任务必须使用先前阶段产物）与受控调度（间隔、干扰、probe）→把 turn 内重试、状态保留、turn 后更新与 probe 复用拆成独立读数→因而发现：重试恢复有限（首次提交通过 59.69%，后续仅再增 6.71pp）；保留状态并非均匀有益（Frozen−Reset：GPT L1 五框架均正、OpenCode +36.37，但 L2 上 Adaptive +0.09、Codex −0.38）；更新频率不等于有用学习（Prime 119/123 turn 发生 harness 状态变化但 L2 仅 37.15）；**L1 与 L2 排名分裂**（Prime GPT L1 85.91 vs L2 37.15；Adaptive 在 DeepSeek 下 L1 领跑 92.15 而 DeepSeek Harness L2 领跑 80.63）。总体 vs probe：DeepSeek Adaptive 全部 turn +1.23 而 probe +13.27；GLM ZCode +5.95 vs −0.18。
- **团队背景**：北京航空航天大学（12 位作者）纯高校，无企业合作。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34400)；[💻 代码仓库](https://github.com/BUAA-Self-Evolving/EvoLink-Bench)

#### 1.14 【日报深读】Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models / 用代码解视觉：编码 Agent 是比视频模型更强的视觉推理器

- **论文名称**：**Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models / 用代码解视觉：编码 Agent 是比视频模型更强的视觉推理器**
- **核心亮点**：
  - **任务定义**：在相同输入、输出规范与评估器下，检验"编码 agent 写程序渲染答案视频"这一符号化路线是否比视频生成模型的"原生视觉推理"更可靠；属视觉推理评测 / 程序合成 / coding agent。
  - **方法核心**：受控地只更换"介质"——coding agent 接收与视频模型相同的首帧（1024×1024）与 prompt，外加容器规格，在 CPU-only 沙箱（标准 Python 图像库、30 分钟墙钟、禁止调用图像/视频生成模型、每实例 1 次尝试）中写程序渲染答案视频，由未经修改的官方 VBVR-Pro-Bench 评估器打分。三个闭源 agent（Codex CLI / Claude Code / Gemini CLI）+ OpenCode 跑 23 个开源权重模型。把闭源 agent 的 1,385 个程序在同家族另一实例上重执行，分为 depictive（可迁移）与 propositional（硬编码常量、仅渲染）。
  - **评估指标**：Score ∈[0,1]，500 实例（100 任务族 × 5）均值。**Codex 0.923、Claude Code 0.894、Gemini CLI 0.893**；开源最佳 GLM-5 0.572、Kimi K2.5 0.557、MiniMax M2.5 0.451、DeepSeek V3.2 0.378。视频模型（已发布榜单）：VBVR-Pro-Wan2.2-I2V-A14B 0.670、Wan2.1-I2V-14B 0.562、Seedance 2.0 0.499、Kling VIDEO 3.0 0.392、Veo 3.1 0.309。分类别：Codex Abstraction 0.964 / Perception 0.942 / Spatiality 0.903；最佳视频模型 0.741 / 0.488 / 0.771。
  - **为何优于 baseline**：VBVR-Pro 任务由代码程序化生成并渲染（平面颜色、精确几何、确定性评估器）→正确输出是"首帧 + prompt"的确定函数→视频模型须在单次采样的去噪过程中隐式恢复该函数，而 agent 可以显式写出该函数并把渲染交给解释器，还能迭代验证（读像素、运行代码、检查渲染结果）→在规则式评估器下大幅领先（Codex +0.253、Claude Code +0.224、Gemini CLI +0.223 vs 最强视频模型 0.670）。Perception 差距最大（0.942 vs 0.488，连通域分析等规则代码可精确执行），Transformation 差距最小（视频模型从视频数据中更自然地习得时序变换）。成本：Codex 3.2 calls / 22 s / 57k 输入 token；Gemini CLI 25.3 calls / 218 s / 659k——分数仅差 0.030，成本差近一个数量级。
  - **关键边界**（作者自认）：基准本身对程序化解法格外有利，可能无法迁移到有纹理、遮挡、可变光照的真实场景；比较不对称（agent 有工具与 30 分钟迭代，视频模型单次采样）；32/100 任务族已饱和。
- **团队背景**：8 所高校合作（UCL + NTU + USC + UCSD + CMU + JHU + CUHK + UC Berkeley），无企业参与。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34813)；项目页 solve-vision-with-code.com，代码仓库原文未提及

#### 1.15 【日报深读】Building a Unified Inline Code Editing Model for GitHub Copilot / 为 GitHub Copilot 构建统一的行内代码编辑模型

- **论文名称**：**Building a Unified Inline Code Editing Model for GitHub Copilot / 为 GitHub Copilot 构建统一的行内代码编辑模型**
- **核心亮点**：
  - **任务定义**：把 GitHub Copilot 内联建议中负责补全（completion）、近邻下一编辑建议（NES，光标前 2 行到后 5 行）与长距离 NES 的三个独立模型统一为单模型，在保持建议质量的同时降低延迟并简化客户端编排；属代码编辑 / IDE 内联建议 / 工业级 LLM 后训练（SFT + RL）与在线 A/B。
  - **方法核心**：统一 diff patch 输出格式——每个 patch 指定文件路径与行号、至少一行删除、可选若干行添加（插入表示为删除锚定行再加回），**一次响应可含 0..n 个 patch**，客户端可缓存后续 patch 而无需再调用模型。两阶段训练：Phase 1 用 17,454 个样本 SFT + 两阶段 on-policy RL（REINFORCE + 任务级 baseline）得到 2-in-1；Phase 2 继续加入补全得到 3-in-1。自定义 grader = 规则式 patch 有效性检查（17 条规则）+ LLM judge + grader boosting。Phase 2 另做四项客户端适配：3-in-1 投机解码草稿、渐进式 ghost text 显示、diff view kind 渲染、跨模式抑制被忽略的建议。
  - **评估指标**：离线 Simulation Tests / Augmented HumanEval pass@1 / POE；在线 A/B——shown / accepted / dismissed、ARC（30 秒与 5 分钟留存）、time to display / produce、token、缓存建议占比。Phase 1 离线：Augmented HumanEval Single 79.6→92.0、Multi 53.9→75.9、Span 72.5→84.2；QMH 13/19→19/19。**在线 A/B（Phase 1 vs 三模型基线）：time to display −6.77%、time to produce −5.95%、输出 token −58.93%、缓存占比 +8.86%（均 p≈0）；质量护栏无显著回归**（shown +2.25 p=0.61、accepted −2.63 p=0.58）。
  - **为何优于 baseline**：原系统按固定顺序查询补全→NES→长距离 NES，单次触发最多 4 次串行模型调用，且即使修正更合适也总是优先补全→统一模型在一个输出空间里预测所有编辑类型，可端到端选择符合上下文的动作→diff patch 无需重写整个窗口，输出 token 降 58.93%→串行调用减少使 time to display 降 6.77%→一次响应多个 patch 让客户端能缓存后续编辑，形成"tab-tab-tab"的连续体验。客户端侧：3-in-1 投机解码草稿预判光标处补全（换回 2-in-1 草稿则 time to display +11.44%）；渐进显示在相关部分到达时即展示（关闭则 accepted −10.22%）；跨模式抑制避免同一被忽略建议换一种 view kind 再现（dismissed −22.40%）。
  - **关键边界**：直接去掉补全模型会使 accepted −22.45%、ARC 30 秒 −18.99%（促成 Phase 2）；Phase 2 多项指标 Bonferroni 校正后不显著（dismissed p=0.045、recurring p=0.022）；两阶段使用不同对照，未直接度量相对原三模型基线的累计效果；patch 数量奖励被归因于 reward hacking（添加琐碎注释）。
- **团队背景**：Microsoft Code|AI 与 VS Code Teams 纯企业（模型训练 Julia Gong / Benjamin Liggett / Yu Hu 等 + 客户端工程 + 科学产品管理），无高校合作；模型与系统闭源。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.33314)；代码：闭源

#### 1.16 【日报深读】VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation / VibeVideoAgent：为代码驱动视频生成闭合感知回路

- **论文名称**：**VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation / VibeVideoAgent：为代码驱动视频生成闭合感知回路**
- **核心亮点**：
  - **任务定义**：代码驱动视频生成（Vibe Video）中，让 coding agent 在制作过程中"看见"并修复不报运行时错误的静默感知 bug（文字重叠、镜头偏离主体、物体交互错误、音画不同步）；属多模态 agent / 视频生成 / agent 上下文管理。
  - **方法核心**：VibeVideoAgent（免训练）——解耦感知回路：原始帧与音频永不进入编码上下文，由短生命周期上下文中的无状态 VLM worker（Gemini 3.8 Flash）和本地确定性探针（ffprobe/ffmpeg）返回紧凑、带时空定位证据的 Finding（verdict、span、box、SHA）；统一多时钟 Media 规格对齐源时钟/摘录时钟/影片时间轴三套坐标系；7 个原语覆盖四类问题（粗到细探索、带来源的需求验证 check_requirement、双时钟比较 compare_media、本地信号探针）；分阶段协议 plan_production→最小预览先测最高风险需求→粗剪装配→定向修复→验证交付，通过 MCP 暴露给 Claude Code 与 Codex CLI。
  - **评估指标**：VibeVideoBench 239 任务 / 12 类别（L1 规格合规、L2 rubric 通过率、L3 五维 1–5 分，双 judge）。Claude Opus 5.5：Native Agent L3 4.03→**4.43（+0.40）**，L2 98.87%→99.35%；GPT-6 Astra：L3 4.03→4.27（+0.24）；Claude Sonnet 5.5：L3 3.97→4.10（+0.13）。AQ（音画同步）提升最大：Opus +0.56、Sonnet +0.40、Astra +0.32。
  - **为何优于 baseline**：程序正常退出 ≠ 画面正确→原生 agent 既看不到缺陷，若把原始媒体塞进上下文又会以 O(Σ Δt(f·τ_v+τ_a)) 的量级膨胀→本文把感知放进短生命周期调用、只回传 Finding（**实测比感知媒体小 6.5×**）→编码上下文保持平坦→agent 能多次检查而不退化；check_requirement 要求逐字引用 brief 且证据覆盖所需模态→跨模态时序约束被显式验证→AQ 提升最大；compare_media 的哈希守卫→能抓到"改了代码没重渲染"。消融（Opus，36 任务）：去掉 check_requirement L2 −1.15pp、L3 4.40→4.29；去掉分阶段协议预览门遵循率 97.2%→0.0%；去掉 compare_media 失败检查后被编辑比例 94.0%→78.3%。
  - **关键边界**：L1 普遍下降（Opus −1.33pp、Sonnet −3.43pp）；Sonnet L2 −1.75pp（整体重写脚本丢失静态细节）；感知模型与 judge 之一同族（Gemini 3.8 Flash）；感知采样上限 16 fps。
- **团队背景**：KlingAI Research 纯企业研究团队，无高校合作。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34237)；代码：原文未提及

#### 1.17 【日报深读】EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts / EgoUseBench：在演化第一人称上下文下评测计算机使用 Agent

- **论文名称**：**EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts / EgoUseBench：在演化第一人称上下文下评测计算机使用 Agent**
- **核心亮点**：
  - **任务定义**：提出"Ego Use"交互范式并构建 benchmark——computer-use agent 借助可穿戴设备的第一人称观测理解用户请求并执行浏览器任务，重点评测执行过程中第一人称上下文与用户意图不断演化时 agent 能否可靠完成；属 GUI / computer-use agent + 第一人称视觉的基准研究。
  - **方法核心**：三种交互设置（Computer-Use 只给显式指令；Offline Ego Use 执行前给完整录像；Online Ego Use 执行中持续给观测且意图演化）；三个异步演化的状态（观测按固定间隔回放、需求按预定义调度变化、网站状态由 agent 动作演化）；三类动态信息更新：Graft（修改需求：Refine / Augment / Replace / Drop）、Refresh（新观测使先前选择失效或保留）、Clarify（agent 主动提问消歧）；基于 74 小时以上真实第一人称录像构建 693 任务，本地仿真 Amazon / YouTube / Google Maps；以最终网站状态与验证过的目标集合比对判成功。
  - **评估指标**：成功率 SR。Online 主评测 200 任务：GPT-6.1 Terra 87.0、Gemini 3.8 Flash 76.0、Doubao Seed 2.1 Pro 75.0、DeepSeek-V4.1-Flash 62.5、qwen3.5-27b 41.0、Kimi K2.6 39.0；UI-TARS-1.5-7B 0.0（JSON 动作接口问题）。六模型等权均值：Computer-Use **86.1%**、Offline Ego Use 64.2%、Online Ego Use 63.4%——**Online 相对 Computer-Use 下降 26.3%**。Online 比 Offline 少用 16.4%–38.0% token。
  - **为何优于 baseline**（基准类，机制发现）：三类状态解耦并异步演化→可控制信息到达时机→能区分"首次选择错误"与"更新后选择失效"→发现：新视觉证据使先前选择失效比首次揭示目标更难（Refresh-Replace 平均降幅最大，四模型下降无一提升，而 Graft-Replace 平均上升）；从执行中投递（Concurrent）变为完成后唤醒投递（Wake-up），DeepSeek 从 73.5% 降到 53.1%——它常找到有效的新答案却保留过时的旧选择；失败归因中 Intent（锁定未消解的指代或继续追过期目标）占 Terra 与 DeepSeek Online 失败的 45.7%；Clarify 的 78 个成功样本中 69 个在做出最终选择时指代仍未消解——六模型几乎不提问（Online 下 Terra 1/28、Gemini 1/28）。
  - **关键边界**：网站为本地仿真；主评测每任务每条件仅跑 1 次，部分比较差值在不同轮次间反转；若干配对差的 95% CI 跨零（如 Online − Offline）；Clarify 回复固定，只衡量是否求助不衡量提问质量。
- **团队背景**：浙江大学纯高校（Yurun Chen、Biao Yi、Qihang Yu、Keting Yin、Shengyu Zhang），无企业合作。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34466)；代码/数据：论文首页列有 Project Page、Code、Dataset 链接，txt 提取未保留 URL

#### 1.18 【日报深读】Playfulness as Feedback for Agentic Game Development / 游戏性作为 Agentic 游戏开发的反馈

- **论文名称**：**Playfulness as Feedback for Agentic Game Development / 游戏性作为 Agentic 游戏开发的反馈**
- **核心亮点**：
  - **任务定义**：让 coding agent 从自然语言描述开发"好玩"的游戏——不仅可运行，还要核心功能可靠、视觉资产有吸引力、玩法丰富可探索与推进；属 agentic game development（代码 agent + 视频生成）。
  - **方法核心**：Play2Evolve——递归游戏开发框架，三阶段：Game Initialization（Builder Agent 结合代码与视频生成模型，按 4 个生成分级 L1 静态/L2 单体动态/L3 耦合动作/L4 全场景制定素材计划）；Game Refinement（Player Agent 编写反应式游玩程序采集动作/帧/轨迹→Quality Judge 对照需求检查→Diagnosis Agent 把问题归因到生成素材、代码或两者→Unified Planner 决定修复目标与生成分级→Builder 产出至多 2 个完整候选→A/B Judge 对比录像，仅在修复被验证且无关键回归时保留）；Game Evolution（Designer 基于上一保留版本的游玩录像提出新玩法与美学目标）。Behavior Skill：把游玩记录总结为游戏局部文本技能（只改上下文不改权重）。
  - **评估指标**：GameCraft-Bench 140 任务（mechanics M、depth D、functional visuals V、art A、Overall）；GameASG-Bench 47 任务（strict success）；人评 5 分制。GameCraft-Bench：**V0 50.81 → V1 54.45 → V2 60.05**；M 68.70→78.02，D 48.83→56.39，A 44.76→57.03。GameASG strict success 35.7%→57.4%。人评（30 游戏、12 人）：overall quality V0 2.38、Play2Code 2.43、V2 **3.67**。
  - **为何优于 baseline**：可运行 ≠ 好玩→既有工作优先保证核心功能，视觉资产简单、玩法单一→本文把"游玩证据"当反馈：Player 程序化游玩并采集视频/轨迹→Judge 找出功能与视觉缺陷→Diagnosis 归因到素材还是代码→Planner 决定保持或提升生成分级（静态角色滑动→动态动画；分离渲染导致的接触/遮挡错误→耦合片段）→A/B Judge 只在验证修复且无关键回归时保留→Refinement 阶段 M/D 提升且功能修复；Evolution 把评判目标从"修复缺陷"改为"改进玩法与美学"→A、D 大幅提升。对比 adapted Play2Code（相同预算）：Overall 52.46 vs 60.05（**+7.59**）；人评 willingness to play 2.33 vs 3.56。
  - **关键边界**：GameASG 因无美学评分而 V1→V2 不变；依赖 GPT-6 Sol 与 MiniMax H3（8 张 H200）成本高；GameCraft-Bench 分数依赖提交的演示轨迹（Boxing Gym 127 个非空子集 Overall 在 20.6–60.7 之间）；并发方法对比只做单次评分。
- **团队背景**：新加坡国立大学 Show Lab（通讯 Mike Zheng Shou）+ 中国科学技术大学，两所高校合作，无企业。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.33457)；[💻 代码仓库](https://github.com/showlab/Play2Evolve)

#### 1.19 【日报深读】Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation / Agentic LongLive：面向长视频生成的异步 Agentic 记忆

- **论文名称**：**Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation / Agentic LongLive：面向长视频生成的异步 Agentic 记忆**
- **核心亮点**：
  - **任务定义**：实时自回归长视频生成中的人、物、地点长期一致性——为实时生成器配上由 LLM agent 维护的文本 + 图像记忆；属视频生成 + agent 记忆系统。
  - **方法核心**：Agentic LongLive——异步 agent 记忆：记忆 agent 在独立 GPU 上只读已揭示的 prompt（开环，从不读生成视频，错误不回写），为每个实体维护文本状态与演化图像；组合成全局图像 G（主角 + 长期关键物体）与每镜头记忆图像 M_i；辅助 GPU 用冻结 VAE 编码并预填充进生成器的 attention sink，prompt 到达时 DiT 直接换入最新已预填充版本；场景路由：LLM 从已知地点中选或答 NEW；实体卡片：prompt 中名字出现的实体追加文本卡片；RL 训练 Qwen3-8B + LoRA 规划器决定记什么，hindsight reward 的图像项权重用下游视频结果回归校准，GRPO 训练。
  - **评估指标**：新基准 LongStory-Online（25 故事、857 镜头、约 150 分钟）。LongLive-2.0 + 完整系统 vs 内置记忆：**State 38.2 → 64.5（+26.3）、Identity 44.1 → 89.0（+44.9）、Location 68.8 → 98.0、Revisit 15.0 → 55.4（+40.4）**，Imaging 0.667→0.729，时间 15.8→16.0 s/镜头（**+0.9%**）。8×B200 下 34.3 FPS（1.43× 实时），等待 0.00 s；14 分钟（80 镜头）故事上身份与成像质量保持平稳，内置记忆两分钟后丢失身份。
  - **为何优于 baseline**：实时 AR 生成器的"记忆"只是 KV cache（首帧 sink + 短窗口）→旧内容被遗忘，且留下的是模型自身输出→错脸/丢物体被复制下去；离线 agent 系统要完整剧本、同步规划→实时流不允许→本文让记忆只依赖 prompt（可在下一 prompt 到达前构建）、开环（视频错误不回写）、在独立 GPU 上异步准备并预填充（视频永不等待）、注意力窗口固定（显存恒定）→一致性大幅提升而开销约 1%。同步 agent 每镜头停顿 9.4 s（+60.4%），本文 0.9% 无停顿。场景路由修复地点（始终保留上一个 M 使 Location 96.4→65.9）；RL 规划器用视频校准的奖励学会把有限图像槽位留给下一镜头会出现的实体（命中率 19.2%→67.4%）→文本回忆更多并不等于视频更好。
  - **关键边界**：记忆需要额外 GPU（LongLive-2.0 用 6 张 H100 对 2 张）；LongLive-H3 上单镜头视觉质量交给基座，人评不认为比独立镜头好；记忆图会把镜头拉向中/远景（特写从 75.5% 降到 63.7%）。
- **团队背景**：**企业+高校合作**——NVIDIA（Shuai Yang、Wei Huang、Luozhou Wang、Song Han、Yukang Chen）+ MIT（Song Han）+ 香港中文大学（一作 Shaoteng Liu）。骨干模型 LongLive 系列来自 NVIDIA。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34907)；代码：论文首页列有 Code 与 Project Page，txt 提取未保留 URL

#### 1.20 【日报深读】Real2SimLab: A Unified Platform for Real-to-Simulation Transfer / Real2SimLab：真实到仿真迁移的统一平台

- **论文名称**：**Real2SimLab: A Unified Platform for Real-to-Simulation Transfer / Real2SimLab：真实到仿真迁移的统一平台**
- **核心亮点**：
  - **任务定义**：为"真实到仿真"（real-to-simulation）迁移构建统一评估与训练数据平台——让 coding agent 写出的仿真程序能在多个既有 benchmark 上被一致地运行与评分；属机器人 / 计算机视觉 / 图形学交叉的研究基础设施。
  - **方法核心**：Real2SimLab——把"方法交付的程序"作为方法与 benchmark 之间的公共接口：方法侧每个方法只接一次（method-wise adapter），benchmark 侧每个基准只接一次（benchmark-wise adapter，把数据转成统一任务目录并保留官方 scorer），**把 N×M 的集成降到 N+M**；流程 Build→Freeze→Re-run→Score→Report；5 个基准走 native 协议（pinned commit 的官方 scorer），IRIS 与合成套件走 reproduction 协议。训练数据管线：逐帧缩略图在所有时间偏移上做重叠检查，过滤掉出现在评测任务中的录像，并用与评测完全相同的代码给程序计算奖励。
  - **评估指标**（平台规模与一致性验证）：支持 **47 个 coding agents**（全部经 Harbor 0.27 bridge 接入）与 5 个非 agent 方法；适配 6 个 benchmark（Physics-IQ、Video2World、4DCodeBench、PhysCodeGym、PhySimCode、IRIS）+ 5 种合成现象。重叠检查：在合成评测视频的 40 个重编码/缩放/裁剪副本中找到 36 个；在真实数据上找到 PhysCodeGym 从 Physics-IQ 复用的**全部 27 个片段**。适配器校验：Physics-IQ 适配器分数与官方 pipeline 相等；Video2World 在 Push-T 上复现其记录分数。Awesome-Real2Sim 收录近 300 篇论文、150 多个方法、50 多个 benchmark。
  - **为何优于 baseline**（平台类）：此前每个 benchmark 各自定义输入、交付物与评分流程→方法换一个基准就要重写适配器→N×M 集成成本使研究者只在少数基准上评估、跨论文结果难以比较→把交付物统一为"程序"并冻结后离线重跑→分数只反映程序本身而非写入它的会话→官方 scorer 从 pinned commit 运行→headline number 与原基准一致。训练侧：同一录像经重编码/缩放/裁剪后会出现在多个数据集→用"有运动"的帧缩略图在所有时间偏移上比对→评测录像被剔除→奖励由评测同款代码计算→数据无污染且 reward 与 eval 对齐。
  - **关键边界**：论文明确不做所接入方法的系统比较，也未用该管线训练任何模型；6 个基准都没有允许训练的 train split；IRIS 适配器只覆盖 8 类中的"落球"1 类。
- **团队背景**：**企业+高校合作**——北京大学通用人工智能重点实验室 + 北京大学物理学院 + Ngoro Robotics + 香港大学；一作 Yongchang Zhang 与 Jie Huang 共同一作兼共同项目负责人，Yiwu Zhong（PKU）通讯。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34849)；代码：论文首页列有 Real2SimLab、Awesome-Real2Sim、Real2SimHub 开源链接，txt 提取未保留 URL

#### 1.21 【日报深读】Puzzling-Bench: Evaluating Language Models on 23,777 Human-Written Puzzles / Puzzling-Bench：在 23,777 道人写谜题上评测语言模型

- **论文名称**：**Puzzling-Bench: Evaluating Language Models on 23,777 Human-Written Puzzles with Community-Verified Answers / Puzzling-Bench：在 23,777 道人写谜题上评测语言模型**
- **核心亮点**：
  - **任务定义**：构建大规模、答案经社区验证的谜题推理基准（谜语、密码、逻辑格、横向思维、文字游戏、趣味数学，三分之一含图），评测前沿与开源语言模型；属 LLM 推理评测 / 基准研究。
  - **方法核心**：从 Puzzling Stack Exchange 数据 dump 过滤：未被版主关闭、有提问者接受的答案，得 23,777 题（保留率 77.9%）；每题附接受答案、短参考答案（Claude Opus 4.8 抽取并经 50 题人工审核）、提问者的 spoiler 提示、201 个社区标签；两级评分：Tier 1 归一化精确匹配，失败则 Tier 2 LLM judge（只判 MATCH / NO_MATCH，不解题）；评测集 PILOT-255 与 IMG-100；用两个家族三个 judge 验证并测同族偏好；用 cutoff 后切片作污染检查。
  - **评估指标**：准确率。PILOT-255：**GPT-6.1 Sol 74.8%**（CI 69.2–79.6）、Claude Opus 5.5 66.1%、Opus 4.8 62.9%、Kimi K3 60.7%、GPT-5.6 Sol 60.0%、Grok 4.7 51.1%、Sonnet 5.5 47.8%、Haiku 4.5 28.3%。IMG-100（有图 vs 无图）：Opus 5.5 54.5 vs 31.6（+23.5），GPT-6.1 Sol 64.5 vs 28.1（**+34.8**）。Tier 1 单独只接受最终判对答案的 45–60%。
  - **为何优于 baseline**（基准类）：Puzzling SE 上提问者发帖时几乎总是已知答案→接受答案是强真值信号（约 99% 正确）；自由形式答案的精确匹配只能抓到约一半正确答案→必须用 LLM judge，而 judge 有自身偏差→用两个家族三个 judge 并排报告（行级一致 95.3–96.9%，κ 0.82–0.96）并直接测量同族偏好（**全部 <1 分**）；参考答案的选择影响与 judge 选择相当。失败相关性：GPT-6.1 失败时 Opus 5.5 也失败 73%（基础率 28%）；oracle 91.2%，17 题（8.8%）无模型做对。cutoff 后切片弱模型下降更大（Grok 4.7 56.5→32.0 vs GPT-6.1 Sol 76.7→66.7），作者称无法区分暴露与难度漂移。
  - **关键边界**：PILOT-255 仅 255 题（SE 约 3 分）；跨 harness 比较有混杂（Opus 4.8 vs 5.5）；接受答案是提问者的选择而非证明；谜题表现是否反映通用推理能力未确立。
- **团队背景**：**企业+高校合作**——马萨诸塞大学阿默斯特分校（一作/通讯）+ USC + 俄勒冈大学 + UT Dallas + 范德堡 + 德州农工 + 密苏里 + 乔治亚 + Cisco + Dolby Laboratories + Zillow + Adobe Research（9 所高校 + 4 家企业）。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.34331)；[💻 代码仓库](https://github.com/a1bhinav/puzzling-bench)

#### 1.22 【日报深读】Lost in Translation, Not in Confidence / 翻译中迷失，而非置信度：多语言决策模型的基准与校准

- **论文名称**：**Lost in Translation, Not in Confidence: Benchmarking and Calibrating Multilingual Decision Models / 翻译中迷失，而非置信度：多语言决策模型的基准与校准**
- **核心亮点**：
  - **任务定义**：多语言"决策模型"（微调后对类型化查询的每个选项返回概率、供路由器与护栏直接阈值化的语言模型）的准确率与置信度校准评测——非英语下置信度是否跟随准确率下降；属多语言 LLM 评测 / 校准 / 部署安全。
  - **方法核心**：构建 14 语言平行基准（75 个 benchmark、17 个子类、每模型 36,920 条请求），评 Decision Index 榜单前 27 中的 25 个开放权重模型；指标为准确率、过度自信、ECE（15 bin）以及 **Gap = ∆Conf − ∆Acc**；用嵌套 ANOVA 分解方差来源；做阈值迁移分析；对三个未调优基座做零样本评测并运行 81 次受控微调以分离基座与决策微调的作用；做人翻 vs LLM 翻译的配对对照。
  - **评估指标**：平行项上相对英语的变化（25 模型均值）：∆Acc **−3.5** [−4.0, −3.0]、∆Conf −1.8、**Gap +1.6** [+1.2, +2.2]；325 个模型–语言对中 **301 个 Gap 为正**。按语言 ∆Acc：Tamil −7.8、Swahili −7.3、Thai −5.0、Hindi −4.8、Chinese −2.2。英语 95% 阈值直接迁移后接受答案的准确率从 92.6% 降至 Tamil 90.0%（Tamil 接受的错误从 5% 翻倍到 10%）；AUROC 从 88.9 降到 86.7。方差分解：准确率损失中**语言 60%、基座 34%**；Gap 中语言 42%、基座 20%、同基座差异 22%。
  - **为何优于 baseline**（实证发现）：决策模型的概率被下游直接阈值化→非英语下准确率下降而置信度只下降约一半→过度自信增长→英语校准的阈值静默失效；且置信度对错误的排序也变差（AUROC 下降）→不是单纯的尺度偏移，逐语言重设阈值既需标注数据又把覆盖率从 85% 砍到 73%。损失来源在预训练：未调优 Qwen3.8 在 Tamil 已损失 21.4 分而 Gemma 4 仅 3.9→基座决定下限，微调主要修复校准。LLM 翻译贴近英文源→LLM 翻译的测试集低估差距（∆Acc 仅 −0.6 vs 人翻 −4.1）——全部 23 个 benchmark–语言对上 LLM 版本得分更高。榜单第 17 的 Jeffan-31B-1710 在准确率、ECE、跨语言下降上均为第一（Gap +0.1）；榜单第 2 的 GLiDE-27B 降至第 13。
  - **关键边界**：每个 benchmark–语言单元最多 100 项，单单元噪声大；英语是多数平行基准的源语言；模型样本只覆盖单一榜单顶部的开放权重模型（26B–57B、三个基座家族）。
- **团队背景**：南洋理工大学（一作 Mingzhe Du、通讯 Luu Anh Tuan）+ 新加坡国立大学 + VinUniversity，三所高校合作，无企业。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.33307)；代码：伦理声明称将发布聚合评测结果与分析代码，未给 URL

#### 1.23 【日报深读】AIChipBench: Benchmarking LLM Agents for Automated AI Accelerator Design / AIChipBench：评测面向自动化 AI 加速器设计的 LLM Agent

- **论文名称**：**AIChipBench: Benchmarking LLM Agents for Automated AI Accelerator Design / AIChipBench：评测面向自动化 AI 加速器设计的 LLM Agent**
- **核心亮点**：
  - **任务定义**：评测 LLM coding agent 能否把量化 LLM 解码器（Qwen3.5、Gemma 3/4、Llama 3.2）实现为可综合 RTL，并在每个解码步的输出与提交状态上都精确，以及从正确设计出发在近乎固定面积下提速；属 LLM agent for 芯片 / 硬件设计的基准研究。
  - **方法核心**：整数 oracle（可执行参考，固定每个算术决策，给出每个 transaction 的 logits 与持久状态）；正确性赛道 12 任务 / 7 目标，公共测试默认报告首个不匹配的状态词（full-state 反馈），弱设置为 output-only 与 coarse-state；提交后 RTL 哈希冻结，在独立干净副本上过五道门（integrity · public · heldout · synth · local），held-out 含新量化权重、新 token 序列、非零 cache 位置、活动后 reset、有界内存停顿；PPA 赛道从正确设计出发，改进需保持正确 + 吞吐 ≥ +5% + LUT ≤ +2%；固定预算，每 agent 正确性赛道 472 次、PPA 384 次，四 agent 合计 **9,136 次尝试**。
  - **评估指标**：接受率、每接受设计 agent 小时、改进率、总分。总分：Fable 5.1 **25.0**、Sol 5.6 24.5、Astra 6 16.8、Opus 5.5 16.5。正确性赛道接受率：Sol 5.6 61.2%、Opus 5.5 55.9%、Astra 6 49.8%、Fable 5.1 48.3%；每接受设计 23.9–31.4 agent 小时。PPA 改进率：Fable 47.9%、Sol 39.3%、Astra 32.0%、Opus 28.9%。
  - **为何优于 baseline**（基准类，机制发现）：解码器的持久状态使错误容易漏——硬件中错误的状态更新可以让当前 token 正确、若干 token 后才破坏输出（作者构造的解码器中状态在第 2 个 transaction 首次出错，logits 第 5 个，token 第 6 个）→只比输出的测试会通过这种设计→**定位首个状态不匹配的反馈使接受率在全部 12 个 agent–task 单元提高 25.0–46.9 个百分点**，每接受设计的 agent 小时从 13.4 降到 6.5；full-state 比 coarse-state 在 12/12 单元高 9.4–37.5 点→定位主要帮助修复（123/166 vs 87/169）而非发现；agent 能拟合其调试所用的测试→**148 个通过全部公共测试的设计最终被拒**（115 个败在 held-out）→需要冻结 + 独立 held-out 评分；从脚手架适配远比从接口构建可靠（47.7–78.9% vs 26.0–39.5%）。
  - **关键边界**：仅 FPGA（AMD Alveo U250）流程，无 ASIC；部分参考设计由未评测的 agent（claude-opus-4）起草组件；结果描述模型与其 harness 的组合而非单独模型；控制矩阵上排名不同（Fable 445/864 > Astra 422 > Opus 405 > Sol 385）。
- **团队背景**：**企业+高校合作**——Mila / 麦吉尔大学（一作 Guangyuan Wang）+ Erised Labs + 普林斯顿大学（两位通讯）+ 宾夕法尼亚大学。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.33093)；[💻 代码仓库](https://github.com/frontiereval/AIChipBench)

### 顶会标准 Review 简表

> 评审维度以新颖性为核心，兼顾技术贡献、实证充分性、影响力潜力；会议口径覆盖 ACL/EMNLP/ICML/ICLR/NeurIPS 与 ICSE/FSE/ASE/ISSTA。从宽触发。

| # | 论文 | 新颖性 | 触发精读 | 一句话理由 |
|---|------|--------|---------|-----------|
| 1 | Letting Models Manage Their Own Context | 高 | 是 | 首个系统对比模型自管 vs harness 管上下文，发现 context anxiety（去掉时间指令后首次压缩点 84%→29%、损失约 8 分） |
| 2 | Demystifying the Autoresearch Harness | 高 | 是 | 单变量隔离 5 个记忆机制：folding 6/6 设置最优（+8.6%）、compaction 几乎无效（+0.3%）、技能库 312→31 |
| 3 | Harness Design for Robot-Use Agents | 高 | 是 | 489K rollouts / 4,025 设置的 7 项单因素控制研究，X-Harness RoboMME +39.7、VLABench +42.8 |
| 4 | When Every Rollout Fails (SPLICE) | 高 | 是 | learner-conditioned option 用当前策略 continuation 估价，毕业率 18.9% vs 8.1%，Medium +24.3pp |
| 5 | CARE-OPD | 高 | 是 | 学生 seed 教师续写 + 后见之明回放，低成本框架反超全在线 OPD（时间 −45%），门控与覆盖 +1.2 正交互 |
| 6 | How Much Do Coding Agents Over-Edit (DRA) | 高 | 是 | 反事实移除 + 行级 blame：11% code units 多余但 debug 步仅写 3.9%，FIX 步写 83% |
| 7 | TASK Memory | 高 | 是 | 定义 use-time 记忆幻觉三型，T/E/S 共享地址门控，Type I reversion 46.3%→0%，S 向量不携带内容 |
| 8 | TransHarness | 高 | 是 | 可执行触发器 + 诊断性指导实现跨分布迁移，回归 9.7% vs 11.2–16.8%，token 少 32× |
| 9 | When Skills Fail to Compose | 高 | 是 | 独立熟练的 soft-prompt 技能单次调用组合仅 0.9–6.4%，兼容绑定特定行而非功能 |
| 10 | Mixture-of-Loops Transformer | 高 | 是 | loop KV 严格前缀递归实现单次遍历 MoL 解码，1.7× token 效率，延迟接近非循环 |
| 11 | Single-Database Rewards Are Hackable | 中高 | 是 | hack 支付率 54.1%→1.9%，但域内训练反降 3.2pp——诚实的负结果与机制解释 |
| 12 | DFly2 | 中高 | 是 | 共享目标稀疏性的 drafter：零自有 KV，长上下文接受长度 +10–31.5%，高并发吞吐 +28–81% |
| 13 | HoMe | 中高 | 是 | 会话级版本化 + 轨迹归因做 harness 优化，BEAM-1M +5.4pp / token −41%，评估 153.5h→2min |
| 14 | EvoLink-Bench | 中高 | 是 | L1/L2 双层 + Reset/Frozen/Evolving 三条件，发现 L1/L2 排名分裂（Prime 85.91 vs 37.15） |
| 15 | Solve Vision with Code | 中高 | 否（日报深读） | Codex 0.923 vs 最强视频模型 0.670，但基准程序化生成对代码路线格外有利 |
| 16 | Unified Inline Code Editing for Copilot | 中高 | 否（日报深读） | 工业 A/B：输出 token −58.93%，但 Phase 2 多项指标 Bonferroni 校正后不显著 |
| 17 | VibeVideoAgent | 中 | 否（日报深读） | Finding 比媒体小 6.5×，Opus L3 +0.40，但 L1 普遍下降、judge 与感知模型同族 |
| 18 | EgoUseBench | 中 | 否（日报深读） | Online 相对 Computer-Use 下降 26.3%，但本地仿真、每条件仅 1 次、部分 CI 跨零 |
| 19 | Playfulness as Feedback | 中 | 否（日报深读） | Overall 50.81→60.05，但基准评分依赖提交轨迹、成本高 |
| 20 | Agentic LongLive | 中 | 否（日报深读） | Identity 44.1→89.0 开销仅 +0.9%，但需额外 GPU、人评视觉质量不优于独立镜头 |
| 21 | Real2SimLab | 中 | 否（日报深读） | N+M 适配器平台 + 发现 27 个泄漏片段，但未做方法比较、未训练模型 |
| 22 | Puzzling-Bench | 中 | 否（日报深读） | 23,777 社区验证谜题，三 judge κ 0.82–0.96，但 PILOT-255 仅 255 题 |
| 23 | Lost in Translation, Not in Confidence | 中 | 否（日报深读） | 决策模型非英语过度自信 Gap +1.6（301/325 对为正），语言解释 60% 方差 |
| 24 | AIChipBench | 中 | 否（日报深读） | 全状态反馈使接受率 +25.0–46.9pp，148 个"过拟合公共测试"设计被 held-out 拒绝 |

**评审统计**：高 10 / 中高 4 / 中 10 → **触发精读 14 篇**（高 10 + 中高 4 独立精读，中 10 篇由日报深读区块覆盖）。企业+高校合作 12 篇（50%）。

---

### 2. 产业动态与产品创新（AI Hot Skill 精选）

> AI HOT 北京时间 11-26 全天共 70 条，以下精选 16 条大厂动作 / 新产品 / 产业事件；全部链接取自 items JSON 的原始来源 URL。

#### 2.1 腾讯混元开源 DFly2 投机解码草稿模型，Hy4 flash 提速最高 4.2×

- **事件/产品名称**：**腾讯混元 DFly2 草稿模型开源**
- **核心内容**：腾讯混元团队开源新一代草稿模型 DFly2，作为加速组件挂在 Hy4 flash 旁，在权重与输出不变的前提下提升吐字速度，单项最高提速 4.2×。DFly2 专为 DSA 类稀疏注意力大模型和长上下文场景设计，通过 KV Share 与 Index Share 复用目标模型的 KV cache 和 indexer 选出的至多 2,048 个位置，实现零额外 KV 显存、任意上下文长度下草稿成本恒定。在 19 个公开评测集上，DFly2 的接收长度与加速比整体优于 DFlash 与 DSpark，平均加速比分别高约 12% 与 30%；在智能体任务上比同配方 DSpark 快约 30%，草稿 token 接受量高 10.4%。学术侧对应论文见上文 1.11b DFly2（arXiv 2611.34776）。
- **落地应用场景**：长上下文 Agentic 工作流（SWE-bench 64K 解码加速 3.46×、AgentLongBench 64K 4.55×）、高并发推理服务（吞吐比 DSpark 高 28%–81%）、本地/私有化部署 Hy4 flash 的企业（零额外显存意味着同硬件可承载更多并发）。配合 Hy4 flash 日处理 10T tokens 且本周在 OpenCode 上免费，面向开发者直接可用。
- **相关链接**：[🌐 腾讯混元公众号技术解读](https://mp.weixin.qq.com/s/d1HMHrSEChCJiBRZ0tNOyg)；[🌐 IT之家报道](https://www.ithome.com/1/032/929.htm)；[🌐 混元官方 X](https://x.com/TencentHunyuan/status/2125928146113585468)

#### 2.2 月之暗面转向 Google 与 Meta 获取训练数据，GLM-5.5 或推迟至 2027 Q1

- **事件/产品名称**：**中国 AI 实验室训练数据来源重组**
- **核心内容**：据 Reuters 援引消息人士，因美国封堵云漏洞、NVIDIA 限制出货且 OpenAI 与 Anthropic 阻止数据抓取蒸馏，Z.AI（智谱）约 3 万亿参数的 GLM-5.5 可能从 11 月推迟到 2027 年第一季度，为此先发布了 7,500 亿参数的 GLM-5.4 并称新设计可媲美 2 至 3 万亿参数系统；月之暗面（Moonshot）转向 Google 与 Meta 模型获取训练数据。同日 The Information 报道，中国头部 AI 实验室正同时失去海外租用 Nvidia 芯片和蒸馏美国模型的能力，并预期与顶尖美国前沿模型的差距扩大而非缩小。
- **落地应用场景**：反映出口管制与 ToS 封堵对国产模型迭代节奏的实际影响——数据获取策略从"蒸馏 OpenAI/Anthropic"转向"蒸馏 Google/Meta"；对依赖国产模型的企业而言，下一代旗舰模型的时间表需重新评估。
- **相关链接**：[🌐 The Decoder 报道](https://the-decoder.com/after-openai-and-anthropic-shut-the-door-on-their-data-a-chinese-ai-developer-is-turning-to-google-and-meta-instead/)

#### 2.3 Nvidia 暂停向东南亚四国出货服务器，美国芯片管制现 18 个月空窗期

- **事件/产品名称**：**NVIDIA 东南亚出货暂停 + 美国出口管制新规**
- **核心内容**：据 FT 报道，NVIDIA 已通知 Dell、Supermicro 等制造伙伴停止向马来西亚、新加坡、泰国和印尼发运服务器，响应美国商务部旨在阻止中国企业通过海外云服务间接获取 AI 芯片的新出口管制。Reuters 同日披露：特朗普政府于 2025 年 5 月搁置拜登的全球许可规则，直到 2026 年 11 月 16 日才以新规替代，期间新加坡和马来西亚的数据中心可无需许可购买 Nvidia 芯片并远程向中国企业出租算力。新规要求运往新加坡、马来西亚、泰国、印尼和巴西的先进芯片需申请许可，任何向中国总部企业开放超过 12M TPP 先进 AI 芯片的全球数据中心也需许可。NVIDIA 2025 年经新加坡部门入账 $104B，同比增长 72%。
- **落地应用场景**：此前通过东南亚云厂商租用 Nvidia 算力的中国 AI 公司面临 90 天合规窗口；全球数据中心运营商需重新评估客户准入；对分布式训练/推理架构的企业而言，算力采购的地缘风险溢价上升。
- **相关链接**：[🌐 The Decoder 报道](https://the-decoder.com/nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-after-tighter-us-export-controls/)；[🌐 Rohan Paul 转 FT/Reuters 要点](https://x.com/rohanpaul_ai/status/2125847124600656142)

#### 2.4 OpenAI 宣称证明矩阵乘法指数 ω 恰好为 9/4

- **事件/产品名称**：**OpenAI 矩阵乘法指数证明（ω = 9/4）**
- **核心内容**：OpenAI 11 月 24 日宣称证明矩阵乘法指数 ω ≥ 9/4，结合此前 10 月证得的 ω ≤ 9/4，从而得到 ω = 9/4。ω 描述 n×n 矩阵相乘最优算法运算次数随 n 增长的渐进幂指数，与机器学习、图像处理及一系列复杂度问题相关；预印本发布在 GitHub openai/math 仓库。文章提示 ω 是渐进量，实际应用还受常数因子、内存访问、并行计算和硬件结构影响。
- **落地应用场景**：理论复杂度里程碑——确定 ω 的精确值是理论计算机科学长期开放问题；对 AI for Math 的能力边界是重要实证（继黎曼猜想 Lean 验证后又一基础数学成果）。短期对工程实践无直接影响，但为"AI 能否做原创数学"提供新证据。
- **相关链接**：[🌐 IT之家报道](https://www.ithome.com/1/033/050.htm)

#### 2.5 Google 强制 AI Agent 走 Workspace MCP 服务器，Gmail 服务器不能发邮件

- **事件/产品名称**：**Google Workspace MCP 服务器正式开放 + API 条款变更**
- **核心内容**：Google 于 11 月 24 日将八个 Workspace MCP 服务器正式开放，并在 API 条款中新增条款，要求自 2027 年 2 月 1 日起由 AI Agent 驱动的工具必须通过这些服务器访问 Gmail、Drive 等 Workspace 服务，直接调用 REST API 将按 Standard 级配额受限。Gmail MCP 服务器本身不能发邮件——发送动作需经用户确认流程。
- **落地应用场景**：企业 Agent 开发者（CRM/客服/日程类 Agent 接入 Workspace）需在 14 个月内迁移到 MCP；与 Philipp Schmid 同日撰文"为何在 Skills 与 CLI 兴起后仍更看好 MCP"形成呼应——Atlassian 每天 MCP 工具调用超 500 万次、Notion 报告 60 倍 MCP 流量增长。MCP 正从开发者工具变为平台准入协议。
- **相关链接**：[🌐 Hacker News 热帖](https://techstackups.com/articles/google-workspace-ai-agents-mcp/)；[🌐 Philipp Schmid 原帖](https://x.com/_philschmid/status/2125945282072297794)

#### 2.6 OpenAI 合并 ChatGPT 与 Codex 用量额度，12 月起按 token 共享

- **事件/产品名称**：**ChatGPT / Codex 额度合并 + Work 模式并入主体验**
- **核心内容**：OpenAI 宣布 12 月起 Plus、Pro 和 Business 套餐的用量额度将由 ChatGPT 与 Codex 共享，按 token 计量，Work 模式的智能体能力并入主 ChatGPT 体验。即时聊天（Instant 模型）不计入用量，额度用尽后仍可继续使用；用户可在 Settings → Usage 查看合并后的剩余用量和重置时间。另 OpenAI 承认 GPT-6.2 上线时计费出错（Astra 和 Sol 用量被错误打折），现已修复——修复后 Astra 达到上限速度比上周快 40%、Sol 快 25%，历史差额不补收，Go/Plus/Pro/Business 用户各获一次 banked reset 补偿。
- **落地应用场景**：同时重度使用 ChatGPT 与 Codex 的开发者将更早触及上限（需升级套餐或购买 credits）；企业 IT 需重新核算 per-seat token 预算；Instant 模型不计费利好高频轻量对话场景。
- **相关链接**：[🌐 IT之家报道](https://www.ithome.com/1/032/599.htm)；[🌐 Rohan Paul 转 OpenAI 公告](https://x.com/rohanpaul_ai/status/2125768849782120797)；[🌐 Tibo 计费修复说明](https://x.com/thsottiaux/status/2125784147889393806)

#### 2.7 腾讯全公司推广混元 HY4，12 月起非技术岗外部模型额度降至 10%

- **事件/产品名称**：**腾讯内部模型替换为混元 HY4**
- **核心内容**：据"大厂日爆"公众号 11 月 26 日爆料，腾讯将全公司推广混元 HY4 模型。从 12 月 1 日起，产品运营等非技术岗外部模型额度调为 10%（如默认总额度 700 中外部仅可用 70）；自 2027 年 1 月 1 日起全员默认使用 HY4，需用外部模型可申请。爆料称调整原因在于 HY4 发布后跻身最强开源模型梯队。同日腾讯 AI 平台 ORIDTP 从头设计双靶点多肽的成果以第一单位登上 Nature 主刊。
- **落地应用场景**：国产开源模型在超大型企业内部完成"默认化"的标志性案例；对其他大厂的内部模型选型有示范效应；ORIDTP 展示 AI for Science 在药企/生物tech的落地路径（双靶点治疗性多肽从头设计）。
- **相关链接**：[🌐 IT之家 HY4 内推报道](https://www.ithome.com/1/032/781.htm)；[🌐 IT之家 ORIDTP Nature 报道](https://www.ithome.com/1/033/125.htm)

#### 2.8 Anthropic 研究员与 Claude 将黎曼猜想 Lean 证明从 1740 万行精简至 7.6 万行

- **事件/产品名称**：**grh-lean 项目：黎曼猜想 Lean 证明压缩 99.56%**
- **核心内容**：Anthropic 研究员 Luke Sernau 与同事及 Claude 发布 grh-lean 项目，将此前 1,740 万行的黎曼猜想与广义黎曼猜想 Lean 形式化证明重写为约 7.6 万行的紧凑版和约 30 万行的可读版，代码量削减 99.56%。Terence Tao 同日谈及借助 AI 阅读艰深证明的方法：让 AI 把多维论证简化成一维特例、删去高维相关部分，先读懂更简单的版本；多数理解工作仍应在白板上用纸笔完成，AI 适合清理整理和完成不需深究细节的繁琐计算。
- **落地应用场景**：形式化数学工程的"可维护性"里程碑——1740 万行不可审计，7.6 万行可被人类数学家逐步审读；为 AI 辅助数学证明从"生成"走向"验证与精简"提供工作流样本。
- **相关链接**：[🌐 IT之家报道](https://www.ithome.com/1/032/611.htm)；[🌐 Terence Tao 方法论转述](https://x.com/rohanpaul_ai/status/2125870382301495626)

#### 2.9 Johns Hopkins 与 Together AI：低推理 effort 起步失败再升级，比固定最高档省 41.5% GPQA 成本

- **事件/产品名称**：**推理 effort 分级策略实证**
- **核心内容**：Johns Hopkins 与 Together AI 论文测量 8 个模型（含 GPT-5.6 和 Claude Sonnet 5）在各 reasoning effort 档位的表现与成本，发现更高 effort 总体准确率上升，但会做错低 effort 能解对的题；最高档成本最高达最低档的 42 倍。采用"低 effort 起步、失败再升级"策略在 GPQA 上比固定最高档节省 41.5% 成本。
- **落地应用场景**：API 成本优化——推理服务的默认 effort 配置从"最高"改为"分级升级"可省近半成本；对 Agent 编排系统（多步调用每步独立选 effort）尤其有价值；与上文 1.14 Solve Vision with Code 的发现（最高调用四分位得分最低）互为印证。
- **相关链接**：[🌐 Rohan Paul 转述论文要点](https://x.com/rohanpaul_ai/status/2125762008876519662)

#### 2.10 SemiAnalysis 用 GDPx 基准评测近期新模型，GPT-6.2 Astra 居首

- **事件/产品名称**：**GDPx 基准评测发布**
- **核心内容**：SemiAnalysis 介绍其 11 月 1 日发布的 GDPx 基准（覆盖芯片设计、生物、金融、法律等 11 个前沿领域，由 14 家数据伙伴提供 206 个任务），并用它评测近期新模型，GPT-6.2 Astra 居首。另 SemiAnalysis 11 月 25 日报告称 SpaceX 将小型计算集群的 Blackwell GPU 现货租赁价格从每 GPU 小时约 15.0–15.5 美元下调至 10–12 美元，降幅约 20%–35%。
- **落地应用场景**：面向企业选型的"领域专家级"评测（非通用 benchmark）；GPU 现货租金下行对算力买家是成本利好信号，与 OpenRouter 同日"Jevons 悖论减弱"数据（2026 年至今 token 用量增长 44× 但总支出仅增 7.6×、季度弹性从 Q1 5.4 降至 Q4 1.2）共同指向推理成本拐点。
- **相关链接**：[🌐 SemiAnalysis GDPx 评测](https://newsletter.semianalysis.com/p/evaluating-recent-model-releases)；[🌐 IT之家 SpaceX 降价](https://www.ithome.com/1/032/716.htm)；[🌐 OpenRouter Jevons 分析](https://openrouter.ai/blog/insights/is-jevons-paradox-holding/)

#### 2.11 国家数据局就完善数据规则赋能 AI 公开征求意见；广东印发算力"十五五"规划

- **事件/产品名称**：**中国数据要素与算力政策双更新**
- **核心内容**：国家数据局综合司发布《关于完善数据规则 赋能人工智能创新发展的若干意见》公开征求意见稿（11 月 26 日起），支持合法获取的数据用于 AI 训练和推理，明确数据持有权、使用权、经营权规则，鼓励通过合法采集、协议购买、以数换数、模型换数据等方式为高质量数据付费，并要求 AI 企业建立输出风险防控机制。广东省同日印发《算力发展"十五五"规划》，提出按需有序开展词元（Token）经济、推动词元出海，支持横琴、前海、南沙、河套四大平台探索"来数加工"与词元跨境结算。中国牵头制定的 ISO/IEC 5259-4:2024 已被 30 余个欧洲国家采纳为 AI 合规评估技术参考。
- **落地应用场景**：数据交易与合成数据供应商获政策依据；"词元经济"首次进入省级规划，算力/推理服务商可探索跨境词元结算业务；AI 企业需建立输出风险防控与用户投诉渠道。
- **相关链接**：[🌐 国家数据局征求意见](https://www.ithome.com/1/033/054.htm)；[🌐 广东算力十五五](https://www.ithome.com/1/032/927.htm)；[🌐 ISO/IEC 5259-4 报道](https://www.ithome.com/1/032/714.htm)

#### 2.12 OpenAI 开测"私有推理"（Private Inference），目标零窥探 AI

- **事件/产品名称**：**OpenAI Private Intelligence 系列：Private Inference**
- **核心内容**：OpenAI 已邀请部分客户测试"私有推理"服务，面向企业和机构提升工作场景的数据隐私保护。声明提到"零数据留存"（ZDR）与"私有安全处理"配合可完成自动化安全审查，无需公司人员接触底层内容。测试目前仅面向少数客户，技术实现方式、客户名单、上线时间和收费模式均未披露。
- **落地应用场景**：金融、医疗、法律等强合规行业的 LLM 采用障碍之一是数据留存；ZDR + 私有推理若落地，企业可将敏感文档推理外包而不触发数据出境/留存合规问题。
- **相关链接**：[🌐 IT之家报道](https://www.ithome.com/1/032/543.htm)

#### 2.13 MiniMax H3 Family 发布；Sand AI MAGI-2 480B 视频模型登顶；蚂蚁 Ming-Image-0.2-Design 开源登顶

- **事件/产品名称**：**国产视频/图像模型三连发**
- **核心内容**：MiniMax 发布 H3 Family（旗舰 H3、H3-Highspeed、H3-Lite、H3-Image 系列及 fal/Suno/HeyGen/Pika 等第三方扩展模型），H3 开源 100 天已衍生 1,472 个模型、累计下载超 1.48 亿次，旗舰 H3 支持 2K 输出、起价 $0.08/秒，H3-Image Highspeed 最快 10 秒内生成 4K 图像。Sand AI 发布 480B 参数（28B 激活）Multi-Head Latent MoE 视频模型 MAGI-2，在 Artificial Analysis AA-Video-I2V v2.1 排名第一、与 Dreamina Seedance 2.5 统计打平；Higgsfield 展示其 30 秒带声音视频成本 $2.40、Blender 控制镜头等 13 类工作流。蚂蚁百灵 Ming-Image-0.2-Design 在 AA-Image-T2I v2.1 榜单以 1,095 Elo 排名开源权重模型第一，Layer 版本计划下周开源。
- **落地应用场景**：短剧/广告制作（MAGI-2 单图生成 30 秒带口型同步对白）、电商视觉（Ming-Image-0.2-Design 开源可私有化）、开发者生态（MiniMax H3 开源 100 天 1,472 衍生模型的社区效应）。
- **相关链接**：[🌐 MiniMax H3 Family 博客](https://www.minimax.io/blog/minimax-h3-family)；[🌐 Artificial Analysis MAGI-2 评测](https://x.com/ArtificialAnlys/status/2125759745655210113)；[🌐 蚂蚁百灵 Ming-Image 发布](https://x.com/AntLingAGI/status/2125916926048358827)

#### 2.14 铠侠与英伟达合作探索 SSD 将 GPU 有效显存扩展至 PB 级

- **事件/产品名称**：**KIOXIA × NVIDIA PB 级显存扩展概念验证**
- **核心内容**：铠侠与英伟达启动面向 AI 应用的概念验证，探索借助英伟达 SCADA 软件与铠侠 SSD 将 GPU 有效显存扩展至 PB 级。验证在英伟达 GB200 NVL72 机架级系统上展开，搭载 144 块 7.68TB 的 KIOXIA XD8 系列 E1.S NVMe SSD（总容量约 1.106PB），将测试处理 2 万亿个向量构成的数据库，并支持以 512 字节为单位随机访问 SSD。
- **落地应用场景**：超大规模向量检索（RAG 知识库、推荐系统）与 KV cache 卸载——当模型上下文与记忆库超出 HBM 容量时，SSD 作为二级显存层；对 1M+ 上下文 Agent 记忆系统（如上文 HoMe 的 BEAM-1M 基准场景）是硬件侧支撑。
- **相关链接**：[🌐 IT之家报道](https://www.ithome.com/1/032/722.htm)

#### 2.15 FCC 批准 SpaceX 部署最多 100 万颗 Starmind 在轨 AI 数据中心卫星；JPMorgan 预计明年 AI 债券发行 4500 亿美元

- **事件/产品名称**：**在轨算力 + AI 债务融资规模**
- **核心内容**：FCC 已授权 SpaceX 部署最多 100 万颗 Starmind 在轨计算模块卫星（至 2040 年），用于在轨道上处理 AI 数据，并批准光学连接失效时的无线电链路。JPMorgan Chase 预计明年投资级 AI 债券发行达 $450B（高于今年 $368B），AI 资本开支到 2027 年将接近翻倍至 $1.4T 后趋于平稳。Anthropic 规模创纪录的 813 亿美元 IPO 使总裁 Daniela Amodei 估计身家升至 198 亿美元。
- **落地应用场景**：在轨算力仍处早期（监管放行≠商业可行），但显示算力约束下的极端方案探索；AI 债务融资规模说明资本开支从股权向债权扩散，对关注 AI 基础设施信用风险的机构投资者是关键数据点。
- **相关链接**：[🌐 The Decoder SpaceX Starmind](https://the-decoder.com/fcc-clears-spacex-to-deploy-up-to-1-million-starmind-satellites-for-orbital-ai-data-centers-by-2040/)；[🌐 Rohan Paul 转 JPMorgan 预测](https://x.com/rohanpaul_ai/status/2125860750510223635)

#### 2.16 42 州总检察长阻止 Character.AI 出售用户聊天记录；Epic CEO 批评 Claude 误判蒸馏

- **事件/产品名称**：AI 数据隐私与误判争议双事件
- **核心内容**：由 42 名州总检察长组成的联盟试图阻止 Character.AI 在 Chapter 11 破产程序中出售用户数据，称其计划拍卖超过 2,100 万个美国账户的私人聊天记录（其中超过 210 万个登记为未成年人），且没有任何保护措施。Epic Games CEO 蒂姆·斯威尼公开批评 Claude 中断其集合论研究并指控其在做模型蒸馏——此事暴露防蒸馏检测过于激进、开始干扰正常用户高水平工作的问题。另 Stanford 研究估计 Santa Clara County 无律师代理起诉的诉状中 72% 有 AI 起草痕迹（2024 年 19%），律师撰写的诉状 AI 痕迹同期从 5% 升至 34%。
- **落地应用场景**：AI 陪伴类产品的用户数据在破产情境下的处置边界（对运营商是合规警示）；防蒸馏检测的假阳性成本（对 Anthropic 等 ToS 执法方是产品体验问题）；法律行业的 AI 披露与责任分配。
- **相关链接**：[🌐 The Verge Character.AI 报道](https://www.theverge.com/policy/1042620/character-ai-sale-state-ags-block-selling-users-chats)；[🌐 IT之家 Epic/Claude 报道](https://www.ithome.com/1/032/822.htm)；[🌐 Stanford 诉状研究](https://x.com/rohanpaul_ai/status/2125729779295146123)

---

> **边界说明**：本日 HF 榜 56 篇中 2 篇（2611.30965 Beyond Self-Consistency、2611.21056 Evaluation-Free RSI for Coding Agents）已在既往日报/精读覆盖，本轮跳过；arXiv 959 条逐条判断后排除纯视觉/3D/遥感/医学影像/机器人控制类，收敛为 24 篇深读。AI HOT 70 条中未入选的多为 tip/教程类、GTA 6 梗图争议、Grok 节日问候等非技术项。
