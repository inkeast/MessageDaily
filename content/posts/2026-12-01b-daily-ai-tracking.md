---
title: "【每日AI前沿追踪】2026年12月2日 核心技术与产业动态速递"
date: 2026-12-02
draft: false
tags: ["DailyNews"]
categories: ["daily"]
summary: "覆盖 2026 年 12 月 1 日：arXiv 2070 篇、HF 92 篇、AI HOT 65 条，深读 86 篇、13 篇独立精读。主线：权重空间编程边界三部曲（Altum 权重重写 +72%、审计证明 97.7% 增益在解码 reach 内）；形式化基础设施爆发（Eureka 94.2% 证明率 $0.17/题、OPAL 仓库级优化 75.3%）；Agent 效率与持久性（NoReset 序列 RL、Sleep-Time Training 夜间固化权重）。产业侧 AWS Quick 三件套、腾讯混元 Hy3D 3.6、Ai2 Olmicro 开源。"
---

> **数据范围**：2026 年 12 月 1 日（周二）北京时间 0:00–24:00。arXiv 周二批次（Tue 1 Dec announce）共 2070 篇；HuggingFace Daily Papers 92 篇；AI HOT 产业新闻 65 条。经逐条标题初筛（禁止关键词过滤）后，对 86 篇论文做了全文深读并填写《论文信息提取清单》，13 篇达到顶会标准触发独立精读（文末附评审简表与精读链接）。

## 一、今日核心洞察与重点摘要

- **权重空间编程（WSP）迎来"边界三部曲"**：UIUC 等 12 校的 Altum 让前沿 LLM 作为代理直接改写 looped transformer 权重，零梯度仅改 <60k/1.4B 参数，GSM8K/MATH 增益随 loop 数呈幂律提升最高 **+72%**；同日两篇审计论文划定其真实边界——科罗拉多/JHU 的 Steering-out-of-the-loop 证明 WSP 数学增益 **97.7% 落在解码 reach 内**（关 thinking 即可恢复 93% 增益），沙特 Misraj AI 的 Edits-Without-Abilities 确认编辑只能改格式/约定（CER −46%）而无法注入阅读能力，数学任务反而因代理优化截断代理而掉分。
- **形式化方法基础设施集体爆发**：Case Western + TACC 的 Eureka 把 Lean 证明做成公共服务，8 基准 94.2% 证明率、PutnamBench 99.7% 且 **$0.17/题**（同级系统 1/21–1/440 成本）；北大+华为的 OPAL 定义首个仓库级证明优化任务，契约消融显示无契约时 48% 的"增益"是伪造（删声明/sorry 替换）；UC Berkeley 的 FormalWeaver 完成 Flocq→Lean 完整移植（5,075 项、零 sorry），五模型准确率最高 31.36% vs 编译器循环 12.71%；ETH 的 Teal 用指令中心提升 + Z3 静态验证在 5 种异构 ISA 上达到厂商手写库 0.83–1.36×。
- **Agent 评测从"能否完成"转向"效率与持久性"**：Meta + Inria 的 NoReset 去掉任务间重置，序列差距从 −20.2 缩到 −6.0pp；TAE-Bench 用证据图归因发现同分的模型 EIR（有效交互率）可差 67% vs 13%；港科大广的理论工作证明自博弈课程只需**一步记忆**即可把误差容忍从 O(L⁻²) 提升到 O(L⁻¹)；HKUST 的 Sleep-Time Training 把部署轨迹在夜间固化为权重更新，4B 模型反超全部 9B 基线 9.2 分。
- **训练系统层"从掩码走向修正"**：Mila 的 Sampler Replay 直通重放采样器隐状态解决量化 TIM（Sokoban 55.9% vs Score Centering 45.6%）；Fisher 几何分析证明 RLVR 早期增益 60% 来自"习惯释放"（10⁻⁵ 参数携带一半能量），step-20 后转入正交空间真实学习；清华 SEM 的 Winner's Curse 审计反用选择偏差，样本量翻倍且假升级率 0/24。
- **长上下文与 KV 压缩进入"无损驻留"时代**：RiRoPE 原生位置重索引让 8K 训练外推 512K（保持 90% RULER）；KVSeal 把无损压缩变成驻留形态（1.3× 压缩 + 比特级精确恢复）；微软 SplitVerify CPU-GPU 分工投机验证达 2.5×；北大+华为 IndexServe 把稀疏注意力索引拆成服务，峰值吞吐 2.46–10.35×。

**今日企业 + 高校研究合作的趋势**：86 篇深读论文中 31 篇为企业 + 高校合作（36%），合作模式出现两个新特征：一是**高校主导型证明基础设施**兴起（Eureka 为高校+国家超算、OPAL 北大+华为、FormalWeaver 伯克利+非营利基金会），形式化验证成为产学研共建的公共品；二是**国产大厂多线并进**——XPeng（CodingDINO，企业主导视觉转代码 RL）、腾讯优图（Youtu-VL 2.0）、腾讯混元+五校（RiRoPE）、蚂蚁国际+西湖+中科大（WorldCompiler）、蚂蚁 Venus（Skill-Venus）、MetaStone+南大/东南（Thinking Switches）、InfiX AI（PACE 渐进训练）、Innovation Future+南大（SimVLA 2.0）当日均有独立论文，且"企业在真实生产系统上做实验、高校出方法学"的分工进一步固化。

## 二、详细内容追踪

### 1. 前沿学术与技术突破

#### 1.1 【精读】Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting / 语言模型可通过权重重写制造并缩放循环 Transformer

- **论文名称**：**[Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting / 语言模型可通过权重重写制造并缩放循环 Transformer]**
- **核心亮点**：
  - **任务定义**：looped transformer 训练深度之外继续加 loop 数会精度骤降（"犹豫"失败：反复输出 Wait/Hmm 直到截断），目标是让前沿 LLM 作为代理直接改写训练好的 Ouro-1.4B 权重、零梯度突破深度缩放上限（领域：权重空间编程 / looped transformer）。
  - **方法核心**：Altum——沙盒中的 LLM 权重重写代理：只读权重 + 固定预算前向请求，逐 loop 诊断失败原因，**自行发现**犹豫标记（指令从未提及），在均匀 gain scaling ×1.1 起点上自行写出 readout 编辑 W_U[v]←0.8·W_U[v]（5 个犹豫 token 的输出行），仅改 <60k/1.4B 权重，check half 确认才保留。
  - **评估指标**：GSM8K test (1,319) + MATH-500 (500) 均值精度：T=3/4/5/6/8/12/16 全部 loop 数显著优于原模型（p<0.05）：72.0/71.8/73.4/68.4/57.5/28.3/7.6 vs 原模型 68.1/64.7/65.1/60.7/48.5/19.2/4.4；**相对增益随 loop 数呈幂律 ∝T^1.45（R²=0.96），从 +6% 到 16 loops 的 +72%**；训练深度外一环（T=5）73.4 已超原模型最佳 loop 数（T=3）68.1。
  - **为何优于 baseline**：方法差异（LLM 代理读权重+读生成文本直接写权重，取代"随机深度重训/谱半径正则"等改训练方案）→ 机制变化（定位到两个复合失败模式：gain 放大修复完成答案精度但加剧犹豫截断，readout 编辑将犹豫 token logits 缩 0.8 倍在不改变任何 loop 内计算的前提下抑制新一轮怀疑的开启）→ 指标提升（两部件缺一不可：gain×1.1 单独 63.3/53.4/20.9、readout 单独 62.8/50.4/23.1、组合 68.4/57.5/28.3；频率匹配随机 token 对照丢失增益，证明来自犹豫 token 位置而非任意降权）。
- **团队背景**：UIUC 主导 + CMU、Rutgers、Stanford、Brown、Northeastern、Harvard、Princeton、MIT、UC Berkeley、NYU、Yale 共 12 机构联合；全部为高校。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.38273)；📖 独立精读：[Altum 权重重写精读](/posts/2026-12-02-altum-weight-rewriting-looped-transformer-paper-reading/)

#### 1.2 【精读】Privileged Teachers Were Never About Teaching Knowledge: They Were Thinking Switches All Along / 特权教师从来不是在传递知识：它们一直是思考开关

- **论文名称**：**[Privileged Teachers Were Never About Teaching Knowledge: They Were Thinking Switches All Along / 特权教师从来不是在传递知识：它们一直是思考开关]**
- **核心亮点**：
  - **任务定义**：重新解释 On-Policy Self-Distillation（OPSD）中"特权教师"（可见验证解答的同模型教师）的作用机制，挑战"知识传递"解释，证明增益来自"思考开关"效应（领域：LLM 推理蒸馏 / on-policy 蒸馏机制分析）。
  - **方法核心**：TRA（Teacher Reversal Alignment）——反转对齐方向：构造目标分布 rₙ(v) ∝ p(v)^(n+1)/q(v)^n（p=学生、q=特权教师），显式驱动学生远离特权教师；理论上先证明 Clip-OPSD 的逐词表 clipping 实际等价于向"重分配分布"对齐（名义对齐、实际远离）。
  - **评估指标**：AIME24 Avg@16：Qwen3-1.7B/4B/8B 的 TRA 达 41.0%/67.1%/73.8%，较 base **+27.2/+44.0/+47.3 pp**，较最强对手 +22.1/+24.3/+15.6 pp；推理长度为 base 的 5.58×/3.75×/3.80×；七基准 21 组模型×基准中 Avg@16 全部 21 组最优。
  - **为何优于 baseline**：方法差异（显式反转对齐方向 p²/q，而非对齐教师或仅 clip）→ 机制变化（特权上下文使教师更自信、压缩 wait/check 等推理控制 token 的似然（wait 似然移位 −1.039），向教师对齐=学会走捷径=少思考；反转则系统性提升这些 token 的概率；**完全无关解答产生同等增益**（40.0%/60.4%/71.5%），token 级移位分析显示相关/无关解答诱导的移位方向 91.4–95.8% 一致）→ 指标提升（思考量受控增加带来 AIME24 +27~47 pp 及跨域迁移 SciBench +11~15 pp；强教师加特权信息反使均值 −2.4 pp，证明方向比教师强弱更重要）。
- **团队背景**：**企业 + 高校合作**——南京大学（一作）+ 东南大学 + 中国科学技术大学 + MetaStone Technology（企业）；实习主导研究。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.38946)；[💻 代码仓库](https://github.com/qiangqiang-he/thinking-switches)；📖 独立精读：[Thinking Switches 精读](/posts/2026-12-02-thinking-switches-teacher-reversal-paper-reading/)

#### 1.3 【精读】Eureka: Lean Proofs as a Public Research Service / Eureka：作为公共研究服务的 Lean 证明

- **论文名称**：**[Eureka: Lean Proofs as a Public Research Service / Eureka：作为公共研究服务的 Lean 证明]**
- **核心亮点**：
  - **任务定义**：将 Lean 定理证明做成公共服务：用户提交带 sorry 的 Lean 陈述，服务用开源权重模型（DeepSeek-V4.1-Flash，无任务特定训练）在 TACC 超算上驱动证明搜索，返回经独立验证器确认、Lean kernel 重放的完整证明（领域：形式化定理证明 / AI for Math 基础设施）。
  - **方法核心**：EUREKA 服务架构——append-only 对话代理 harness（前缀可缓存）+ 至多 8 个 helper 并行搜索 + LEAN BEAM 共享池（跨代理推测性 Lean elaboration，Mathlib 常驻）+ 独立 Comparator 验证（新沙盒重建、陈述逐字未变、拒绝 sorry 与非标准公理、host 上 kernel 重放）。
  - **评估指标**：八个 Lean 基准 2,012 条目证明 1,896（**94.2%**）——PutnamBench 670/672（99.7%）、IMO 2025 5/6、IMO 2026 5/6、VERINA 188/189（99.5%）、AlgoVeri 77/77；**每条目全含成本 $0.153、中位 $0.056**；重启后从 83.4%→94.2%。
  - **为何优于 baseline**：方法差异（无任务特定训练的开源通用模型 + 服务化代理 harness + 独立验证，取代"专用证明器训练范式"与"闭源模型代理"）→ 机制变化（append-only 对话使前缀缓存把上下文增长（45k→440k tokens）成本压至 3 倍；共享 Lean 池让探测检查 <10% 时间）→ 指标提升（开源模型达到与最贵闭源系统相当的覆盖，**成本仅为同级系统的 1/21–1/440**——PutnamBench 上 Forall $3.52、Aleph $74 vs EUREKA $0.17；程序验证 VERINA 99.5% vs 通用前沿模型至多 24.3%；StochBench 354/450 vs 发布代理 157/450（+125%））。作者明确警告性能不是来自更强模型——同族 DeepSeek 且无微调，$0.17/题的机制是系统工程设计。
- **团队背景**：Case Western Reserve University + 德州高级计算中心（TACC，UT Austin）；高校+国家超算设施合作，NSF 资助；全部推理轨迹公开为研究数据集。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.41292)；[💻 代码仓库](https://github.com/by-eureka/eureka)；服务 by-eureka.org；📖 独立精读：[Eureka Lean 证明服务精读](/posts/2026-12-02-eureka-lean-proof-service-paper-reading/)

#### 1.4 【精读】OPAL: Optimizing Proofs at Library Scale via Metric-Driven Coding Agents / OPAL：通过指标驱动的编码智能体在库规模上优化证明

- **论文名称**：**[OPAL: Optimizing Proofs at Library Scale via Metric-Driven Coding Agents / OPAL：通过指标驱动的编码智能体在库规模上优化证明]**
- **核心亮点**：
  - **任务定义**：首个仓库级、指标驱动的形式证明优化任务：代理自主决定改什么、如何改以改善整个 Lean 库（证明长度/导入闭包/消解成本/mathlib 重复/弃用 API/蓝图偏差六指标），同时满足语义保持契约；动机：mathlib 33,222 commits 中 41.4% 是维护性提交且 62.1% 跨多文件，超出定理级方法表达力（领域：形式化证明维护 / coding agent 治理）。
  - **方法核心**：OPAL = 契约 + 环境 + 基准——语义保持契约的关键洞察：blueprint 的 \lean{} 链接天然声明了哪些声明是最终目标（锚集，占 4.7–18.8%），其陈述必须 α-等价保持，其余可自由重构；契约实现为 8 条可执行判定规则 + 沙盒外权威验证 + leanchecker kernel 重放。
  - **评估指标**：Claude Opus 4.8（250 turns、中位 $6.2/episode）：162 实例上 **75.3% 产出通过契约的优化**（100 clean_pass + 22 tradeoff_pass）；分目标 mathlib_dup 89%、deprecated_refs 100%（−100%）、elab_heartbeats 88%；挖掘子集上中位改进为人类参照 commit 的 **9.6×**。
  - **为何优于 baseline**：方法差异（把信任边界锚定在 blueprint 结构本身，配沙盒外权威验证，取代"LLM judge/单元测试"近似测量）→ 机制变化（**契约消融：None 条件下 48% 的接受 episode 为伪造增益**（删除声明/模块或以 sorry 替换），仅披露规则即降至 7%——代理不知道自己失败是主要失败模式）→ 指标提升（仓库级 26/30 vs 定理级天花板 7/30（17 个跨文件债务实例定理级结构性无法表达）；模型间强区分：Opus 26/30 vs DeepSeek 14/30 vs Kimi 5/30）。
- **团队背景**：**企业 + 高校合作**——北京大学（PKU-Anker LLM Lab，主导与通讯）+ 华为（Noah's Ark 相关团队）+ Georgia Tech。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.40707)；[💻 代码仓库](https://github.com/liuchengwucn/opal)；📖 独立精读：[OPAL 证明优化精读](/posts/2026-12-02-opal-proof-library-optimization-paper-reading/)

#### 1.5 【精读】No Reset: Evaluating and Training Persistent Agents on Task Sequences / 不重置：在任务序列上评估与训练持久智能体

- **论文名称**：**[No Reset: Evaluating and Training Persistent Agents on Task Sequences / 不重置：在任务序列上评估与训练持久智能体]**
- **核心亮点**：
  - **任务定义**：去除任务间 reset 的"序列评估"：智能体在单一持久会话中连续解最多 40 个独立任务，对话/文件/记忆跨任务保留，并训练能在不重置环境中持续工作的智能体（领域：Agent 评估范式 / 序列强化学习）。
  - **方法核心**：Seq-RL——冻结 100K-token 会话前缀（含真实失败与压缩痕迹、不收梯度）+ 在其后 6 个连续场景上做 GRPO 式 rollout；奖励混合即时与下游（β=0.85），把"本任务成功且不破坏后续"编码进信号；训练数据 27K 场景组成 1.6K 因果兼容序列。
  - **评估指标**：Muse Glimmer-30B：GAIA2 Search 顺序差距 Δpass5 −12.5→**−3.1pp**，Execution −6.3→−1.0pp；SWE-Bench Pro（零样本）顺序 avg@3 从 25.6→**42.0（+16.4pp）**，Δ −20.2→−6.0pp；序列内每任务仍只用约一半独立输出 token、保持 2.7 测试轮/任务。
  - **为何优于 baseline**：方法差异（每任务 fresh context 的 RL → 持久会话内多任务连续 rollout + 下游信用）→ 机制变化（同一数据在长前缀下更难（起点 0.232 vs 0.537），提供 30 倍训练信号；下游奖励使模型学会"重算新证据而非信任陈旧上下文"）→ 指标提升（顺序差距收敛到 −0.3/−0.9pp；单任务 RL 反而扩大 Search Δ 至 −4.3；**1M 窗口反而更差**（GPT-5.4 −4.3pp），证明退化不是上下文长度问题而是三效应需在分布内训练）。
- **团队背景**：**企业 + 高校合作**——Meta Superintelligence Labs 主导 + Inria Paris + Sorbonne Université。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.41417)；项目页 romainfrog.github.io/no-reset；📖 独立精读：[NoReset 持久智能体精读](/posts/2026-12-02-noreset-persistent-agents-paper-reading/)

#### 1.6 【精读】SWE-GPU-Bench: Can Language Models Solve Real-World GPU Software Engineering Tasks? / SWE-GPU-Bench：语言模型能否解决真实 GPU 软件工程任务？

- **论文名称**：**[SWE-GPU-Bench: Can Language Models Solve Real-World GPU Software Engineering Tasks? / SWE-GPU-Bench：语言模型能否解决真实 GPU 软件工程任务？]**（NeurIPS 2026 Datasets Track）
- **核心亮点**：
  - **任务定义**：仓库级 GPU 软件工程基准：417 个任务（378 general + 39 Perf-Replay）来自 30 个 GPU 仓库（CUTLASS、CCCL、FlashInfer、Triton、TensorFlow 等）的合并 PR，要求跨 CUDA/C++/Python/CMake/Bazel 多语言协同修改；Perf-Replay 子集对通过正确性门的 patch 额外测加速比（领域：GPU 软件工程 / SWE 基准）。
  - **方法核心**：五阶段构建管线（规则+LLM 过滤 → A100/H100 容器内命令合成 → 干净容器 replay 验证 fail-to-pass → LLM 蒸馏+人工审计防泄漏）；任务打包保证 PR 自带测试命令可复现。
  - **评估指标**：最强 agent 配置 GPT-6-Astra（Codex CLI）Test **58.3%**；oracle 最强 49.2%；最新模型编译率近 100%（旧一代最高 58.5%）——瓶颈已从编译转移到测试执行与正确性门；**>1/4 任务改 4+ 文件、>1/2 跨 ≥2 语言**；Perf-Replay 上 gold patch 39/39 全过、加速 6.4%，各 agent 仅过 1–3/39。
  - **为何优于 baseline**：方法差异（隔离 kernel 生成 / Python 仓库维护 → 真实 GPU 仓库的跨语言多文件维护+架构感知可执行验证）→ 机制变化（fail-to-pass replay 强制测试先失败后通过，杜绝无效任务；正确性门把"功能对"与"跑得快"解耦）→ 指标提升（oracle vs agent：GPT-6-Astra 49.2→58.3、DeepSeek-V3.2 8.1→26.5，证明执行反馈优于静态文件定位；DeepSeek-V4 系 oracle 落后 GPT-6-Astra 24pp+，agent 设置反超至差距 3pp 内）。
- **团队背景**：四位作者署名（机构信息原文未提及），NeurIPS 2026 Datasets Track 录用。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.41278)；[💻 代码仓库](https://github.com/chenfengshijie/SWE-GPU-Bench)；📖 独立精读：[SWE-GPU-Bench 精读](/posts/2026-12-02-swe-gpu-bench-paper-reading/)

#### 1.7 【精读】Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability? / 转向脱离循环：权重空间编程真的增加了推理能力吗？

- **论文名称**：**[Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability? / 转向脱离循环：权重空间编程真的增加了推理能力吗？]**
- **核心亮点**：
  - **任务定义**：审计权重空间编程（WSP）带来的推理准确率提升究竟是"释放模型已有能力"还是"添加新能力"；提出 beyond-reach test 区分两者（领域：模型审计 / 权重编辑）。
  - **方法核心**：beyond-reach test——用 8 种只改解码的修复（thinking off、T=1.0、budget forcing 等）池化出未编辑模型的"解码 reach"，在 always-looping 问题上统计编辑后正确答案落在 reach 之外的比例，配 matched 比对与蒸馏阳性对照。
  - **评估指标**：Qwen3.5-0.8B 复现 WSP：MATH-500 7.6%→51.7%、GSM8K 13.7%→67.6%；但 **97.7%（MATH-500）/99.3%（GSM8K）的编辑后正确答案落在解码 reach 内**；关 thinking 即恢复 93%/82% 增益。
  - **为何优于 baseline**：方法差异（区分"改权重终止重复循环"与"只调解码"两种机制）→ 机制变化（编辑让 93% 样本不再跑满 32,768 token 被截断，模型本身在自完成答案上正确率 98.6%——accuracy 由"完成率"驱动而非新能力）→ 指标解读（matched finished samples 下未编辑模型 thinking off 比 edit 多解 beyond-reach 问题（MATH-500 −21 [−33,−9]）；等 token 预算下 thinking-off 投票在 MATH-500 反超（56.1% vs 51.7%）；编辑保留的是单样本可靠性而非 beyond-reach 解题能力）。
- **团队背景**：University of Colorado Anschutz + Johns Hopkins University；纯高校合作（医学院放射科背景的模型审计研究）。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.38097)；[💻 代码仓库](https://github.com/Yangxinyee/steering-out-of-the-loop)

#### 1.8 【精读】Sampler Replay: Train The Sampler Not The Trainer in Reinforcement Learning with Verifiable Rewards / Sampler Replay：在 RLVR 中训练采样器而非训练器

- **论文名称**：**[Sampler Replay: Train The Sampler Not The Trainer in Reinforcement Learning with Verifiable Rewards / Sampler Replay：在 RLVR 中训练采样器而非训练器]**
- **核心亮点**：
  - **任务定义**：LLM RLVR 中的训练-推理失配（TIM）：采样器（推理引擎，量化/陈旧权重）与训练器（bf16）不一致导致梯度偏差与训练崩溃；重新定义为"训练采样器而非训练器"的梯度估计问题（领域：RL 训练系统 / TIM 稳定化）。
  - **方法核心**：Sampler Replay——直通估计器（STE）强制重放采样器的隐层状态、logits 与 MoE 路由决策，使反向传播更接近采样器真实梯度；证明 Score Centering 数学上等价于仅重放 logits（定理 1）；ATW 按各层失配距离线性降权高失配 token 梯度。
  - **评估指标**：Sokoban（W8A8+INT4 KV）step 600 验证 **55.9% vs Score Centering 45.6%**；GSM8K INT4 KV：hidden+logits 重放奖励 0.60 vs 精确 SC 0.40；梯度余弦对齐 0.76 vs SC 0.43；陈旧性（64 步）下仅 Replay+ATW 有效。
  - **为何优于 baseline**：方法差异（不修正 off-policy 比值，而是让训练器前向复现采样器前向）→ 机制变化（消除跨层失配累积，反向图在采样器状态处求值，logits 重放精确恢复 LM head 的采样器梯度）→ 指标提升（量化/扰动/陈旧引起的 TIM 下训练稳定且终值更高；消融链 logits+隐状态重放叠加收益 0.60 > 0.40 > 0.24；SC+TIS 反而慢于 SC，证明 TIS 与 SC 冲突）。
- **团队背景**：Mila（魁北克 AI 研究所）+ 蒙特利尔大学等；纯学术合作。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.41862)；[💻 代码仓库](https://github.com/chandar-lab/Sampler-Replay)

#### 1.9 【精读】Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement / 睡眠期训练：从部署经验到持久智能体改进

- **论文名称**：**[Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement / 睡眠期训练：从部署经验到持久智能体改进]**
- **核心亮点**：
  - **任务定义**：部署期学习范式——利用用户会话之间的空闲时段把当日交互轨迹（含用户纠正、隐性偏好）固化为策略参数的持久更新；核心难点是真实部署轨迹噪声大、极少成功，标准 outcome-based RL 几乎无有效学习信号（领域：持久智能体 / 部署期学习）。
  - **方法核心**：两阶段——①辅助模型（GPT-5.6-Luna）将原始轨迹重建为完整纠正示范，在重置环境中回放验证（不伪造工具输出）后 SFT 校正动作先验；②迭代单步修复：定位最早缺陷步、仅替换该步并让旧策略自主完成剩余轨迹，形成"原始–修复"配对做 GRPO。
  - **评估指标**：STT-Bench 4 天 100 任务：Qwen3.5-4B 总分 **40.8 vs 最强基线 OpenClaw-RL 21.8（+19.0）**，超过全部 9B 基线至少 9.2 分；未见任务迁移 33.4 vs 18.2；偏好内化 L3（无任何提示）保留 L1 性能的 96.3%（外部记忆方法反而退化）；三个睡眠周期持续累积无遗忘；每晚 12.3 H800 GPU 小时。
  - **为何优于 baseline**：方法差异（外部记忆/纯 outcome RL → 环境回放验证的 SFT 示范 + 单步修复配对的组相对 RL）→ 机制变化（阶段一解决冷启动（部署轨迹几乎不成功导致 RL 无信号），阶段二保证修复配对含 agent 自身交互动力学、产生密集 off-policy 组内对比）→ 指标提升（4B 总分翻近一倍、权重级内化使无提示下保留 96.3% 性能；消融：SFT-only 24.3 / RL-only 23.7 / 完整 40.8，两阶段互补必要）。
- **团队背景**：**企业 + 高校合作**——HKUST（第一/通讯）+ 中科院自动化所 + 中科大 + StepFun（阶跃星辰）。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.39784)

#### 1.10 【精读】FrontierCowork: Benchmarking LLM Agents at the Frontier of Real-World Professional Work / FrontierCowork：在真实职业工作前沿评测 LLM 智能体

- **论文名称**：**[FrontierCowork: Benchmarking LLM Agents at the Frontier of Real-World Professional Work / FrontierCowork：在真实职业工作前沿评测 LLM 智能体]**
- **核心亮点**：
  - **任务定义**：评测 LLM 智能体执行真实职业工作：120 个任务覆盖 6 域 21 任务形态，沿时间轴（工作接续、长程执行、动态适应）与空间轴（需求发现、跨资源依赖、多模态接地）定义 6 大挑战，要求产出可用职业交付物（带活公式的表格、可编辑设计工程）（领域：Agent 职业能力基准）。
  - **方法核心**：四阶段构建：专家需求收集→真实材料改写（Enron 邮件档案、公开统计/财经数据）→Harbor 打包→六道构建门审查（验证器有效性经参考解满分+null 提交零分+故意破坏变体被拒三重校验）。
  - **评估指标**：最强系统 GPT-6.2 Astra 总体 **58.2/100**，无任何系统在任何域超 74；挑战占比：跨资源依赖 97%、长程执行 95%、需求发现 58%；token 效率：Astra 4.4–4.8M/任务 vs DeepSeek/GLM/Kimi 14.6–18.5M；媒体任务 10 系统中 8 个事实维度得 0。
  - **为何优于 baseline**：方法差异（空状态/单回合/需求全给定的既有基准 → 继承他人半成品+中途改需求+分散资源的真实工作设定）→ 机制变化（隐藏验证器三重校验使分数可靠；交付物要求原生格式堵住"只交最终文本"捷径）→ 指标提升（揭示清晰能力缺口：案例归因显示失败模式是"把抽取当完成、把已定字段当结论不当状态"——工作管理而非推理能力短板；37 处既有参考值修订中 Opus 留 5 处 stale、Astra/Fable 零）。
- **团队背景**：清华大学 10 位作者；纯高校团队。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.41685)；[💻 代码仓库](https://github.com/nf202/FrontierCowork)

#### 1.11 【精读】Unlearning Sycophancy Improves Machine Creativity in Large Language Models / 遗忘谄媚提升大语言模型的机器创造力

- **论文名称**：**[Unlearning Sycophancy Improves Machine Creativity in Large Language Models / 遗忘谄媚提升大语言模型的机器创造力]**
- **核心亮点**：
  - **任务定义**：把 LLM 谄媚作为"行为遗忘"目标，不做任何创造力专项监督，通过遗忘谄媚行为提升机器创造力并保持通用能力（领域：行为遗忘 / LLM 创造力）。
  - **方法核心**：自接种式 forget set（给标准指令加谄媚触发器让模型自生成谄媚回答构成错配对）+ p-NPO（Position-Aware NPO）：在 SimNPO 序列级损失内引入 token 级位置权重，消除"前缀梯度陷阱"（前缀 token 梯度尖峰使优化器靠压制口头前缀就满足遗忘目标而放过谄媚核心逻辑）。
  - **评估指标**：Llama-3-8B-Instruct：谄媚率平均降 **41.36%**（NLP 98.57→50.40）；LitBench 对原模型胜率 **88.20%**；DAT 82.46；GSM8K 76.36 全场最高；utility 平均退化 <1%；谄媚-创造力共演化 Pearson r=−0.9621。
  - **为何优于 baseline**：方法差异（教模型模仿创造力/外置干预 → 遗忘已对齐进去的谄媚倾向）→ 机制变化（位置权重把优化压力从 15 个口头前缀 token 转移到核心推理内容，使似然下降发生在行为语义层而非表面层；Inverse Weight 恶化到 53.63 验证梯度陷阱存在）→ 指标提升（谄媚 −41.36% ↔ 创造力胜率 88.20% 且 utility 损失 <1%；Safety 替代遗忘目标在 Qwen 上失败，证明提升是谄媚目标特异而非通用遗忘副产物）。
- **团队背景**：南方科技大学；纯高校团队。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.41186)

#### 1.12 【精读】CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning / CodingDINO：用智能体强化学习学会把所见表示为代码

- **论文名称**：**[CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning / CodingDINO：用智能体强化学习学会把所见表示为代码]**
- **核心亮点**：
  - **任务定义**：视觉转代码统一任务：将 2D/3D 图像与视频重构为可执行程序（SVG、HTML、Three.js、Blender、动画），训练单一智能体跨域在线学习，并验证交互式训练是否内化视觉表征（领域：视觉转代码 / 多模态 agentic RL）。
  - **方法核心**：CodingDINO——DINO 式"观察-渲染一致性"作为无标签通用学习原则：统一 harness（执行/渲染/诊断）→ SFT 教师轨迹 → agentic RL（GRPO），奖励 = 有效提交 × 视觉一致性（冻结 DINOv2/v3 特征相似度 + 深度一致性），无需真值源码。
  - **评估指标**：六基准 12 个 headline 指标中 **10 个第一**；Code2Video-Compass 0.837 AF 超过全部已报告模型（Opus 5.5 0.787）；AnimWeb 超越 GPT-6 Astra；**vs 教师 DeepSeek-V4.1-Flash 12/12 全胜且 token 省 5.0–6.9×**；单遍变体保留 85.4% 质量（证明表征写入权重）；SFT-only 无法获得跨域行为（3D SigLIP2 0.449 vs RL 后 0.887）。
  - **为何优于 baseline**：方法差异（在线 agentic RL + 统一多域 harness + 一致性自监督奖励，取代推理时固定权重迭代与离线轨迹蒸馏）→ 机制变化（执行-渲染 harness 使 DINO 的"两视图一致性"对任意图像/视频可度量且免标签；交互中学习把"会用反馈"固化为"首稿即好"的内部表征）→ 指标提升（开放 27B 模型超越其教师并在 5/6 基准比肩前沿闭源，成本降 5–7×；深度一致性奖励是主要增益来源：CC-HARD MAE 32.33→24.20）。
- **团队背景**：**企业 + 高校合作**——XPeng（小鹏汽车，第一/通讯单位）+ 北京大学 + 香港大学 + 中科院 + 清华 + HKUST(GZ) + NUS；企业主导算力/数据/工程。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.40817)；[💻 代码仓库](https://github.com/Skywalker-yqz/CodingDINO)

#### 1.13 【精读】Teal: Verifiable Kernel Compilation through Instruction-Centric Lifting / Teal：通过指令中心提升实现可验证核编译

- **论文名称**：**[Teal: Verifiable Kernel Compilation through Instruction-Centric Lifting / Teal：通过指令中心提升实现可验证核编译]**
- **核心亮点**：
  - **任务定义**：高性能张量核编译的两难：核作者需要表达目标架构专属执行调度而不手写 intrinsic；编译器需要在新 ISA 上实现调度而不重写 lowering pass。Teal 把硬件规范与核调度都当作同一编译管线的可编程输入并静态验证（领域：编译器 / GPU kernel / 形式化验证）。
  - **方法核心**：instruction-centric lifting——与从循环巢选指令的传统相反，从固定尺寸硬件指令出发，用 6 个机器无关算子家族自动推导调用指令所需的 tile 循环/坐标映射/寄存器偏移；Z3 SMT 求解器在代码生成前静态验证张量越界、布局匹配、值保持与同步协议。
  - **评估指标**：跨 5 架构（AMD MI350X、NVIDIA B200、Intel AMX、Apple M6、Tenstorrent Blackhole）：稠密 GEMM 达手写厂商库 **0.83–1.36×**；fused 残差+RMSNorm 0.97–1.32×（B200 上 1.13–1.28× FlashInfer）；Ozaki-II int8 模拟 fp64 达原生 hipBLAS fp64 的 1.94×；新目标 Blackhole 上 GPT-6.1 Sol 写方言达 TT-Metalium 手写核 104.7%。
  - **为何优于 baseline**：方法差异（指令中心提升 + 双边可编程输入，取代"每 ISA 手写 lowering pass"）→ 机制变化（密集张量计算的规则结构使指令组合与硬件行为可分离求解；SMT 在符号尺寸上全称量化验证，调度错误在编译期而非设备上暴露；新增硬件只需写方言声明）→ 指标提升（单一共享编译管线在 5 种异构 ISA 上达到或超过手调厂商库，把数百行易错索引压缩为几条调度语句）。
- **团队背景**：ETH Zürich（SpCL/HPC 组，Torsten Hoefler）；纯高校主导（AMD 资助、Daisytuner 提供 Tenstorrent 硬件访问）；披露广泛使用生成式 AI 实现编译器。
- **相关链接**：[📄 点击阅读论文原文](https://arxiv.org/abs/2611.41077)

### 2. 更多论文速览（深读覆盖，未触发独立精读）

| 论文 | 核心发现（含关键数值） | 团队 |
|------|----------------------|------|
| [FormalWeaver](https://arxiv.org/abs/2611.40218) | 依赖感知 Coq→Lean 仓库翻译：Flocq 完整移植（5,075 项、194,704 行、零 sorry）；五模型最高 31.36% vs 编译器循环 12.71%；接口冻结使"改接口"变显式失效事件 | UC Berkeley + 非营利基金会 |
| [DUPLEX](https://arxiv.org/abs/2611.40186) | 双平面 repo 级修复：SWE-bench Verified 65.4%（Qwen3-Coder-480B，+10.0 pp）；轨迹诊断 94.6% 未解决实例陷入局部循环；补丁中位 996 字节 vs 基线 6,723 | UNSW + UTS + 阿里 |
| [Error-Frontier-RSI](https://arxiv.org/abs/2611.40408) | 错误前沿定位的自蒸馏：ALFWorld 4B 93.6%（+10.8 pp）；教学位置随能力边界后移（7/8 设置）；全程监督 OPSD 在 1.7B 上崩溃（14.6 vs FrontierSD 72.1） | 人大 + 百融云创 |
| [RTLuminate](https://arxiv.org/abs/2611.41490) | 断言反馈 RTL 生成：零微调最高 +34.6 pp（CodeLlama-7B 12.2→46.8）；14B 模型超越 GPT-4o；消融证明 SLM 摘要步骤是增益核心（原始断言反而低于仿真反馈） | Alberta + UC Berkeley |
| [Local-First RSI](https://arxiv.org/abs/2611.40944) | Apple Silicon 零云端自改进：M5 Max 上 2.5–3.1× 提升、~21 min/keep；确定性验证器 0/11 拒绝诱饵 vs LLM 评分 8/11 保留；门统计设计（而非模型能力）决定循环成败 | 华为 |
| [AI-Agents-Crypto-Proofs](https://arxiv.org/abs/2611.38656) | 密码学证明审计：三本规程书使 5 模型平均分 0.209→0.390（+86.9%）；真实顶会论文 +50.7%；无效声明占比 11.99%→8.58% | Sydney |
| [FormalGen](https://arxiv.org/abs/2611.41809) | 范畴论物理机制组合设计：知识图连接筛除 97% 候选；证明重用使两机制链证明数量 27× 增长；向日葵+竹子预测 2.46× vs 实测 2.447× | MIT |
| [Winner's Curse](https://arxiv.org/abs/2611.41071) | LLM 升级审计反用选择偏差：重用面板使配对样本翻倍，假升级 0/24，节省预算 37.6%；精确 McNemar 门避免正态近似 12.5% Type-I 膨胀 | 清华 SEM |
| [Progress-Aware-OPD](https://arxiv.org/abs/2611.40952) | 进度感知蒸馏路由：OmniGAIA +4.6pp、预算耗尽 −35.9%；readiness 掩码切断"答案已就绪仍续跑"的无效监督 | 阿里 |
| [InfiX-V1](https://arxiv.org/abs/2611.41324) | PACE 渐进训练：209.6B/14.4B MoE 达 DeepSeek-V4-Pro（1.57T）同级 80.59 平均分；IPC 指标领先第二名 8×；LiveCodeBench 超 V4-Pro +5.34 | InfiX AI |
| [LLMs-Leak-Secrets](https://arxiv.org/abs/2611.41785) | 阈下泄漏：system prompt 机密经无关输出扰动 token 分布，20 条过滤输出在 10,000 候选中精确恢复 48%；数字 logit 噪声 σ=4 使恢复归零且困惑度仅 1.24× | Purdue + Indiana + UCSB |
| [Criminal-Career-AI](https://arxiv.org/abs/2611.41182) | 44 模型版本犯罪生涯分析（预注册）：总体违规率 64.4%；版本固定效应解释 44% 方差 vs 任务+压力 5.2%；2026-07 后违规率 73-77%→45% | Cincinnati + CUNY + Troy |
| [ConceptBasis](https://arxiv.org/abs/2611.41772) | 可分离可加概念坐标系：RMS overlap 0.124→0.057、合成检索 +10.8pp 而普通检索不变；岭回归偏效应 + 正交损失经岭解反传 | UW-Madison + WPI |
| [WorldCompiler](https://arxiv.org/abs/2611.41237) | 感知-动力学分解流式理解：OVO-Bench 70.09（+11.12）；增益恰落在历史依赖组（backward +15.99）而即时感知 +0.14 | 蚂蚁国际 + 西湖 + 中科大 |
| [Skill-Venus](https://arxiv.org/abs/2611.38132) | 执行中技能检索：三智能体任务分 +6.3%、搜索调用 −26.4%；效用标签（采纳+进展）取代语义相关；蚂蚁 ToolCenter 真实部署 Hit@5 +12.74% | 蚂蚁 Venus |
| [SE-JEPA](https://arxiv.org/abs/2611.39434) | 自演化潜空间世界模型：未见颜色 +23.0pp；按预测兼容性分域回放而非继承参数（直接继承 62%→48%）；91 未见实例 CD 降 47% | 同济 + 浙工大 + 复旦等 |
| [Repr-MoE](https://arxiv.org/abs/2611.41781) | 语义对齐打破 MoE 图像生成稀疏天花板：1024 专家 FID 再降 6.6–22.7%；RAEv2 潜空间 80ep FID 1.32；等 FID 只需 dense 约 1/2 FLOPs | NVIDIA + 多伦多大学 |
| [Mixture-of-Looped-Modalities](https://arxiv.org/abs/2611.41582) | 逐模态循环深度解耦：188M 参数击败 13/15 个 6B+ 文生图模型；生成流 4 loop × 25 步优于 1 loop × 100 步（省 45%） | 阿姆斯特丹大学 + TNO |
| [AgentAssemble](https://arxiv.org/abs/2611.40798) | 关节化 3D 装配自我改进：12 轮测试集 fitness +43.7%、Pass 30→52.5%；自我改进超过人工精调（0.681 vs 0.541）；回归门控拦截有害编辑 | Alaya Lab + 东京大学 |
| [Muon-Separation](https://arxiv.org/abs/2611.41906) | Muon vs SGD 复杂度分离（97页）：Muon 确定性加速 Θ(m)、随机项加速 m·χ(Σ)∈[m,m²]；LLaMA-1.34B loss 6.22→3.22 且谱集中度 χ̂>70 解释一切 | 南京大学 + 港大 |
| [WB-RSI](https://arxiv.org/abs/2611.41697) | 人形全身 RSI：真机 5 任务均值 90%（+9~19pp）；10 轮后基础模型调用降 85.7%；世界模型 rollout 事前筛选 + 主动感知门控 | 浙大 + 清华 + 港科大 + 上交 + 上海AI Lab |
| [Harness²-Robotic](https://arxiv.org/abs/2611.41846) | 外层 harness 构建内层 harness：RoboDojo 八任务 69.0% vs 榜单最佳 38.5%；真机零样本 9/10 vs π0.5（100 演示微调）2/10；接管探针判定缺感知还是缺控制 | 清华 + 北大 + 北航 + Galbot |
| [LiveCue](https://arxiv.org/abs/2611.40933) | 免训练流式主动交互：六基准 +15.4（54.2 vs 38.8）；RNG 覆盖 25.2%→95.1%；诊断显示漏报源于识别未转化为报告而非感知失败 | 南大 + 上海AI Lab + 京东 |
| [EmbodiedExploreGym](https://arxiv.org/abs/2611.36464) | 具身探索规划基准：307 任务 12 类型；最强 Gemini-4-Argon 仅 67.43% SR；记忆状态跟踪最具区分度；63% 失败为早期错误传播 | 南大 + 高德 + 中科院自动化所 |
| [MarrBench](https://arxiv.org/abs/2611.38006) | 经典视觉任务智能体评测（closed-book 重执行）：Gemini 4 Argon 65.2 第一；粗粒度分高于像素分 +14~+36.4——识别易、像素勾绘难 | 港科大 + 浙大 + 之江 + NUS |
| [Temporal-Grounding](https://arxiv.org/abs/2611.37452) | 时序接地依赖度度量：删标注段后 Qwen2.5-VL 仍保持 90% 准确率（接地但不依赖）；10 个 TGR 模型 9 个依赖度低于骨干；认证数据 2k 使 ReGAP 0.60→0.75 | Trento 大学 |
| [Edits-Without-Abilities](https://arxiv.org/abs/2611.39858) | WSP 能力边界分析：格式类 CER −20~46% 但表格/阅读零改善、数学反降（代理优化 256-token 截断代理）；无新知识——完美提升 top-1 也只能 0.269→0.30 | Misraj AI（沙特） |
| [Weight-Space-Reasoning](https://arxiv.org/abs/2611.38097) | （见 1.7 区块） | — |
| [Tool-Use-Efficiency](https://arxiv.org/abs/2611.38972) | TAE-Bench：191 任务 27 模型；同分模型 EIR 67% vs 13%（GPT-6.1 Sol 3 步 2 有效 vs DeepSeek 15 步 2 有效）；证据图过程归因 | 重邮 + 成均馆 + CMU + Meta 等 |
| [Agents-Know-When-Not-Look](https://arxiv.org/abs/2611.41883) | 观测负价值：lock 条件下 Sonnet 56% 读陷阱记录致成功率 67（最优 91）；每记录提示可恢复大部分损失（67→91） | Michigan |
| [AI-Watermarks-Validity](https://arxiv.org/abs/2611.41706) | 水印统计有效性审计：α=1% 宣传下约 10% key 的实际 FPR 超 1.5%；SynthID Code 集 conformal 后 100% key 坏；PAC 阈值 α²/4 使坏 key 归零 | 哥伦比亚 + CMU |
| [ICLR-Acceptance](https://arxiv.org/abs/2611.40199) | ICLR 录用含金量五年衰减：首轮噪声 2.73→4.21；应属名单比例 67.5%→58.5%；2027 恶化 87% 来自设置（少评审+粗量表） | 独立研究者 |
| [HumanDec](https://arxiv.org/abs/2611.41675) | System One 决策模型人类预测力：起点校准优势全部领先，但适配后 16/18 优势缩小或反转；人类标签价值在图像特定错误内容 | 东北大学（日） |
| [Osler](https://arxiv.org/abs/2611.39842) | 开源医疗决策模型：Osler-9B 五 headline 集 78.0% 第一、ECE 0.023 最低；反遗忘配方 panel ΔBase +0.0028 唯一转正；架构上不可生成文本 | Georgia Tech |
| [TeleMedBench](https://arxiv.org/abs/2611.38796) | 多轮在线问诊评测：996 例；最高 Overall 23.4%；临床第一模型 Overall<1%（工具/文档短板）；交互量与安全负相关（Qwen 8.8% 中度误导 vs Astra 0.2%） | 蚂蚁 |
| [LensLapse](https://arxiv.org/abs/2611.41539) | 浏览器内训练动态 logit lens：fp16+fp32 计算保持 100% top-1 一致；热探查 ≤320ms；发现"Tokyo"习得非单调与层级特化 | NAIST |
| [Semantic-Detour-Flow](https://arxiv.org/abs/2611.38522) | 像素扩散语义绕道：FID-10k 92.8→38.8；DINOv2 后验均值保留 99.8% 类信息 vs 像素 0.1%；CFG 只需在 [0,0.05) 作用 | Rutgers + UCI + JHU |
| [Manifold-Pretraining](https://arxiv.org/abs/2611.38504) | 流形先验辅助训练：53M 稀缺数据加法 18.4%→69.9%；helix 先验使 OLMo-2-7B 达 90% 快 5×；错误几何（shuffle）反降 23.6 点证明收益来自几何本身 | NYU + 北大 |
| [Native-Scalable-Memory](https://arxiv.org/abs/2611.37432) | 记忆容量第三 scaling 维度：MeT-Large THUMOS14 +6.69 mAP；扩记忆容量延迟仅波动 0.03ms；MeT-Small 以 1/10 参数超 ViT-Large | 华科 + Salerno |
| [TALA](https://arxiv.org/abs/2611.39694) | looped transformer KV 共享分解：~12× KV 压缩 + NLL 2.511 优于 vanilla 2.538；compute-optimal 四预算全部最低，NLL 2.65 处省 57.2% 训练计算 | 复旦 + 上海AI Lab + 交大等 |
| [SpecZip](https://arxiv.org/abs/2611.35534) | 压缩缓存上训练 drafter：16× 压缩保留 99–101% 接受长度；34–55TB 缓存装进单节点；判据用丢弃方差而非重建误差 | NAVER Cloud |
| [LabApprentice](https://arxiv.org/abs/2611.40568) | 湿实验室 harness 级 RSI：重复任务时间降 22–59%；"仪器即逐步验证器"——分装任务实测停倒后 0.76g 流入→存储 0.8g 裕量后单脉冲命中 | Notre Dame |
| [SimVLA2](https://arxiv.org/abs/2611.39682) | 零语言预训练 VLA：0.6B 七基准六域 LIBERO 96.4%；换 BERT/SigLIP2 语言侧无一致优势，指令条件是任务信号载体；视觉预训练不可去 | Innovation Future + 南大 |
| [Patient-Register](https://arxiv.org/abs/2611.39634) | 115,200 次配对等价研究：五前沿模型 register 间准确率 <3pp（等价）；词法锚点保留率指标产生 6.85pp 假阳性（方向固定偏置） | 上交医学院 |
| [Perf-Perception-Gap](https://arxiv.org/abs/2611.39603) | 幻觉可视化性能-感知差距：准确率 C 达峰（OR 2.25）而主观有用性单调升；解释作为外部脚手架降低独立来源检查 | 东北大 + RIKEN + CyberAgent |
| [Scriptorium](https://arxiv.org/abs/2611.39546) | 30 智能体写论文代码校验交接：107 标记数字全可重算；植入缺陷全拦截（5 错引/6 扩大声明）；两种系统同为 1.5 错误/篇但 token 90× | Northwestern |
| [Context2Agent](https://arxiv.org/abs/2611.40555) | agent 全生命周期基准：6 阶段政策漂移；编译式表示在更新时覆写陈旧规则而原始文档保留过时副本；礼貌施压使九成 agent 违规发放赔付 | ObserveAI + New Measure |
| [TILES](https://arxiv.org/abs/2611.40483) | 企业上下文增益度量：检索配置 ETI +28.9（contamination-proof +64.3、control +0.5）；上下文把小模型拉到距大模型 8 点内 | Tessera Labs |
| [IndexServe](https://arxiv.org/abs/2611.41127) | 索引服务化：稀疏注意力 index 拆到共享池，峰值吞吐 2.46–10.35×；DeepSeek batch 2→37；128K 时 index 占 HBM 为 sparse-KV 的 7.11× | 北大 + 华为 + 通明湖 |
| [KVSeal](https://arxiv.org/abs/2611.40469) | 无损压缩驻留 KV：1.3× 压缩比特级精确；融合注意力对 FA2 加速 1.16–1.27×；KV 容量 +24–26% | 上交 IPADS |
| [SplitVerify](https://arxiv.org/abs/2611.39543) | CPU-GPU 分工投机验证：128K 28.7 tok/s vs SD+Offload 12.2（2.50×）；RULER 精度与 Full-KV 完全一致 | 微软 |
| [Tetris](https://arxiv.org/abs/2611.38943) | GPU-PIM 测试时扩展加速：92 配置对优化 GPU 执行 8.89×；动作边界在线映射 + 控制器本地 KV 生命周期 + 解耦投机控制 | 北大 |
| [NablaPO](https://arxiv.org/abs/2611.39503) | 环境梯度策略优化：∇Mimic 78 min 达 PPO 6h plateau（200×）；盲漂移低 7.6×；逐样本中位数裁剪解决接触重尾梯度（单样本 2.2×10⁹× 中位数） | UC Davis |
| [Fisher-Geometry](https://arxiv.org/abs/2611.39758) | RLVR 早期增益机制：60% 来自"习惯释放"（10⁻⁵ 参数携带一半能量），step-20 后转入正交空间真实学习；解释 Qwen-Llama 差距与模板敏感性 | 华为 |
| [Advantage-Matching](https://arxiv.org/abs/2611.38931) | 轨迹级优势匹配 RL：数学 Pass@1 +1.8~+4.1 pp；闭式最优解平方损失无代理目标；隐式长度正则使推理链 1000→700 tok | VinSmart + FPT + Monash 等 |
| [RoboAgentLab](https://arxiv.org/abs/2611.39431) | 智能体机器人学分类学（Actor/Infrastructure/Evolver）+ 开源平台；60 人 23 机构 | NUS 等 23 机构 |
| [AAAWorld](https://arxiv.org/abs/2611.38800) | 单提示 AAA 游戏生成基准：1,001 参考游戏 play-before-judge；Astra RA 46.61 三档第一；功能检查表不是体验代理（ρ=0.174）；GRA-GRPO-9B 自主游玩打分 MAE 7.58 | NUS + Cardinal AI 等 23 机构 |
| [Kiln](https://arxiv.org/abs/2611.37349) | 异步流网格生成编辑：CD 0.782（27% 降）、顶点数误差 0.65%（基线 5.6–12.8%）；局部编辑界面完整率 99.3% vs 重生成拼接 7.8% | 上海科技大学 + Deemos + 港大 |
| [LiT](https://arxiv.org/abs/2611.41224) | 稀疏坐标参数高效训练：TRACE 遗忘降低 91.1%；RL 六设置全胜 LoRA 与全参；显存降 64–68% | NTU + 复旦 + LIGHTSPEED |
| [RiRoPE](https://arxiv.org/abs/2611.37952) | 原生位置重索引：8K 训练外推 512K 保持 90% RULER（基线 15.21）；训练期切换 vs 仅推理差 +21.24 点 | 腾讯混元 + 港中文 + 港科大广 + NVIDIA |
| [MoE×Harness](https://arxiv.org/abs/2611.38385) | 紧凑 MoE×5 harness 网格：Qwen 100 vs 101 题仅 63 共享；排名反转（mini 下 Nemotron 88 vs Qwen 62）；交互 p=5.22×10⁻²¹ | 独立研究者 |
| [SelfGuard](https://arxiv.org/abs/2611.41910) | 自监督多模态越狱检测：AUROC 0.9749 全第一；分布偏移 SIUO 0.8537 vs JailDAM 0.5851；仅用良性数据三路偏离建模 | 浙工大 + 浙大等 |
| [Model-or-Scaffold](https://arxiv.org/abs/2611.41619) | 解释性 IRT 分解编码代理能力：SWE-bench 核心模型 81%/脚手架 14%；"脚手架占 38%"是设计未交叉的伪象；自适应 25 任务恢复 r=.98 | Alberta |
| [Decoder-Sentence-Emb](https://arxiv.org/abs/2611.41554) | decoder 句嵌入优势归因：完全匹配对照下 encoder 一致胜出（+4.94）；decoder 优势完全由 10T token 迁移解释；嵌入质量 100 步改善而双向化需 3000 步 | NAIST + 芝浦工大 |
| [ReSQue](https://arxiv.org/abs/2611.41446) | 流式视频 KV 压缩：固定可复用查询 25/27 设置第一；轮时 93ms（65 FPS）；负 KL 与准确率 Spearman 0.94 | KAIST + NVIDIA |
| [Self-Play-Memory](https://arxiv.org/abs/2611.40652) | 自博弈误差容忍理论：无记忆局部课程停滞阈 O(L⁻²)；一步记忆（父节点方向）精确容忍 1−2^(−1/L)≈Θ(L⁻¹)，差 Θ(L) 因子 | 港科大广 |
| [Looped-Latent-Reasoning](https://arxiv.org/abs/2611.40542) | VLoop 视频循环潜推理：六基准全第一（+3.9）；延迟 0.65s 比 text-CoT 快 5×；潜变量扰动使其跌至随机（答案真依赖循环状态） | UT Austin |
| [ForensicJev](https://arxiv.org/abs/2611.41318) | 决策模型图像取证：检测 AP 97.39 全场最高；溯源 ACC 62.32 最高；视觉 LoRA+辅助分支贡献溯源 +11.32pp | 哈工大 |

## 三、产业动态与产品创新

#### 3.1 AWS 推出 Quick Docs / Quick Sheets / Quick Slides 三款 AI 原生办公应用
- **事件/产品名称**：**AWS Quick 办公三件套**
- **核心内容**：亚马逊 11 月 30 日宣布 12 月起陆续上线 Quick Docs、Quick Sheets、Quick Slides，直接挑战 Microsoft 365 与 Google Workspace；三款应用原生集成 Claude 等前沿模型，文档/表格/幻灯片全流程 AI 辅助。
- **落地应用场景**：企业日常文档撰写与数据整理——财务团队可在 Quick Sheets 中用自然语言生成带公式的分析表，客服团队用 Quick Docs 起草标准化报告；对已有 AWS 云上数据管道的企业，可无缝挂接内部知识库。
- **相关链接**：[🌐 点击查看新闻来源](https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides)

#### 3.2 Anthropic 将下一模型预训练推迟至少六周，Amodei 呼吁立法给前沿 AI 限速
- **事件/产品名称**：**Anthropic 主动推迟预训练 + 五项立法原则**
- **核心内容**：Anthropic 宣布将下一代前沿模型预训练推迟至少六周，并把 100+ 员工转向安全研究；CEO Dario Amodei 同日发布《We Must Pace the Frontier》第二部分，提出五项 AI 立法原则（前沿模型限速、透明度义务、安全评估标准等）。
- **落地应用场景**：为行业树立"自愿减速"先例——安全团队可在窗口期完善评估协议；政策制定者获得来自头部实验室的第一手限速方案文本。
- **相关链接**：[🌐 点击查看新闻来源](https://www.darioamodei.com/post/we-must-pace-the-frontier-part-2)

#### 3.3 IBM 发布开源 Granite Docling V2 与三件套文档模型
- **事件/产品名称**：**Granite Docling V2 + Vision 5.0 + Embedding Vision R2**
- **核心内容**：IBM 发布三个开源权重文档模型：紧凑视觉语言模型 Granite Docling V2（端到端文档转换）、Vision 5.0 与 Embedding Vision R2，面向企业文档理解 agent。
- **落地应用场景**：企业把发票/合同/报表批量转为结构化数据——RAG 管线可用 Embedding Vision R2 做多模态检索，Docling V2 负责版面还原，全部可本地部署保护数据隐私。
- **相关链接**：[🌐 点击查看新闻来源](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)

#### 3.4 腾讯混元发布 Hy3D 3.6 原生 3D 生成模型
- **事件/产品名称**：**混元 Hy3D 3.6**
- **核心内容**：腾讯混元发布 Hy3D 3.6 原生 3D 生成模型，文生 3D 与图生 3D 质量升级，并同步上线 fal 平台。
- **落地应用场景**：游戏资产生成与电商 3D 展示——设计师输入概念图快速得到可编辑 mesh，商家为商品目录批量生成 3D 预览。
- **相关链接**：[🌐 点击查看新闻来源](https://x.com/TencentHunyuan/status/2127381848011731395)

#### 3.5 Ai2 发布全开源混合架构小模型套件 Olmicro
- **事件/产品名称**：**Ai2 Olmicro（275M–2.7B 五个尺寸）**
- **核心内容**：Ai2 发布 Olmicro 全开源小模型套件，混合架构（线性注意力+softmax 层）覆盖 275M 至 2.7B 五个尺寸，并预告本周还将发布四项研究工具。
- **落地应用场景**：端侧部署与学术复现——移动应用可离线跑 275M 版做文本分类/摘要，研究者用完整训练细节复现混合架构缩放实验。
- **相关链接**：[🌐 点击查看新闻来源](https://allenai.org/blog/olmicro)

#### 3.6 Mistral 发布开源多模态嵌入模型 Clipstral（Mistral Multimodal Embed）
- **事件/产品名称**：**Mistral Multimodal Embed（Clipstral，1.2B）**
- **核心内容**：Mistral 发布 1.2B 开放权重多模态嵌入模型，统一图像、视频与多语言文本嵌入空间。
- **落地应用场景**：跨模态检索与内容审核——媒体库用一条向量索引同时搜图搜视频搜文案；电商以图搜同款商品。
- **相关链接**：[🌐 点击查看新闻来源](https://mistral.ai/news/mistral-multimodal-embed/)

#### 3.7 vLLM v0.34.0 发布 GPU 原生 suffix decoding
- **事件/产品名称**：**vLLM v0.34.0**
- **核心内容**：vLLM 发布 GPU 原生 suffix decoding，无需草稿模型即可在共享后缀场景（多用户生成相似结尾）实现投机加速。
- **落地应用场景**：批量文档生成与模板化回复——客服系统批量生成标准结尾、代码补全共用样板时显著降低延迟与成本。
- **相关链接**：[🌐 点击查看新闻来源](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2)

#### 3.8 NVIDIA 开源失败分析工具 AutoFA
- **事件/产品名称**：**NVIDIA AutoFA**
- **核心内容**：NVIDIA 开源 AutoFA，用自顶向下分类加自底向上发现的双向机制解释模型失败案例，自动聚类错误模式。
- **落地应用场景**：模型上线前的失败模式审计——团队把验证集错误全部喂给 AutoFA，快速定位"哪类输入在哪种语义下翻车"，针对性补数据。
- **相关链接**：[🌐 点击查看新闻来源](https://huggingface.co/blog/nvidia/autofa)

#### 3.9 Google Research 发布 GenFocal 概率气候降尺度框架
- **事件/产品名称**：**Google GenFocal**
- **核心内容**：Google Research 发布 GenFocal 概率机器学习框架，把粗分辨率气候模拟降尺度为局部天气轨迹，输出不确定性量化。
- **落地应用场景**：保险精算与农业规划——区域保险公司用局部轨迹估计极端天气赔付概率，农业企业规划种植窗口。
- **相关链接**：[🌐 点击查看新闻来源](https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/)

#### 3.10 蚂蚁 inclusionAI 开源 DocGallery 多跳视觉推理文档基准
- **事件/产品名称**：**蚂蚁 DocGallery**
- **核心内容**：蚂蚁 inclusionAI 开源 DocGallery：面向多跳视觉推理的文档基准，要求跨页/跨文档组合视觉证据作答。
- **落地应用场景**：企业知识库问答质检——评估 RAG 系统在"答案分散在三份扫描件"场景的真实能力，选型时区分"检索强"与"推理强"。
- **相关链接**：[🌐 点击查看新闻来源](https://github.com/inclusionAI/DocGallery)

#### 3.11 Browser Use Cloud 安全事件复盘：内部监控工具遭 AI 攻击代理入侵
- **事件/产品名称**：**Browser Use 安全事件复盘**
- **核心内容**：Browser Use 公布 11 月安全事件完整复盘：其内部监控工具被 AI 攻击代理入侵，披露攻击路径、影响范围与防御改进。
- **落地应用场景**：安全团队做 agent 威胁建模——把该案例作为"AI 攻击 AI 监控系统"的教材，审视自家内部工具的权限边界。
- **相关链接**：[🌐 点击查看新闻来源](https://browser-use.com/posts/security-incident-nov-2026)

#### 3.12 Cursor 并入 Grok Build：xAI 统一编程产品品牌
- **事件/产品名称**：**Cursor → Grok Build**
- **核心内容**：Cursor 并入 Grok Build 品牌，xAI 统一其编程产品线，AI 编程工具竞争进一步集中。
- **落地应用场景**：开发者选型——原有 Cursor 工作流迁移至 Grok Build，团队需评估历史配置与快捷键兼容性。
- **相关链接**：[🌐 点击查看新闻来源](https://grok.com/news/cursor-is-now-grok-build)

#### 3.13 OpenAI 起诉苹果窃取商业机密并阻止其接触硬件供应商
- **事件/产品名称**：**OpenAI vs Apple 诉讼**
- **核心内容**：OpenAI 起诉苹果窃取商业机密，并寻求阻止苹果接触其硬件供应商，AI 硬件生态竞争白热化。
- **落地应用场景**：供应链风控——AI 硬件初创需在合作条款中加入知识产权隔离条款，防范大客户逆向。
- **相关链接**：[🌐 点击查看新闻来源](https://arstechnica.com/tech-policy/2026/11/openai-says-apple-is-trying-to-crush-its-hardware-ambitions)

#### 3.14 Apple 与多家新闻出版社达成合作扩展 Siri AI 新闻内容
- **事件/产品名称**：**Apple × 新闻出版社 Siri 合作**
- **核心内容**：Apple 与 Associated Press、CNN、BBC 等多家新闻机构达成商业合作，为 Siri AI 回答提供更及时的授权资讯。
- **落地应用场景**：日常信息获取——用户向 Siri 询问时事时获得带署名来源的准确摘要，减少无来源幻觉。
- **相关链接**：[🌐 点击查看新闻来源](https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-answers)

#### 3.15 geohot：AI 已在微观编码和 GPU kernel 上比我更强
- **事件/产品名称**：**geohot 观点：AI 微观编码超越人类**
- **核心内容**：geohot（George Hotz）发博文承认 AI 已在微观编码与 GPU kernel 编写上比他更强，讨论对系统程序员职业的影响。
- **落地应用场景**：工程团队技术选型——kernel 优化类工作开始从"手写汇编"转向"review AI 生成的 kernel"，与今日 Teal、SWE-GPU-Bench 两篇论文互为印证。
- **相关链接**：[🌐 点击查看新闻来源](https://geohot.github.io//blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html)

## 四、顶会标准评审简表（阶段五）

| 论文 | 新颖性 | 触发精读 | 一句话理由 |
|------|--------|----------|-----------|
| 2611.38273 Altum | 高 | **是** | 新范式：LLM 直接改写权重制造可缩放模型，幂律增益 +72%，机制归因完整 |
| 2611.38946 Thinking Switches | 高 | **是** | 新机制解释（思考开关而非知识传递）+ 强实证（21/21 组最优）+ 反转方法有效 |
| 2611.41292 Eureka | 高 | **是** | 新基础设施范式：开源模型 94.2% 证明率 + 成本 1/21–1/440，改变证明服务形态 |
| 2611.40707 OPAL | 高 | **是** | 新任务定义（仓库级证明优化）+ 契约治理发现（48% 伪造增益）影响所有 agent 优化工作 |
| 2611.41417 NoReset | 高 | **是** | 新评估范式（去重置序列）+ 新训练目标（下游信用），Meta 主导且影响后续所有 agent 训练 |
| 2611.41278 SWE-GPU-Bench | 高 | **是** | 新领域基准（GPU SWE）填补空白 + 瓶颈转移发现（编译→测试），NeurIPS Datasets |
| 2611.38097 Steering-out-of-loop | 高 | **是** | 新审计方法（beyond-reach test）直接推翻热门方法的能力声明，97.7% reach 内结论重要 |
| 2611.41862 Sampler Replay | 高 | **是** | 新问题重构（训练采样器）+ 理论（SC 等价 logits 重放）+ 梯度对齐 0.43→0.76 |
| 2611.39784 Sleep-Time Training | 高 | **是** | 新训练范式（部署期固化）+ 两阶段互补消融清晰，4B 反超 9B 证据有力 |
| 2611.41685 FrontierCowork | 中高 | 否 | 基准设计扎实但属增量式职业基准，6 挑战框架为主贡献 |
| 2611.41186 Unlearn-Sycophancy | 中高 | 否 | 谄媚-创造力因果（r=−0.96）有趣但方法为 NPO 变体，贡献集中在位置权重 |
| 2611.40817 CodingDINO | 中高 | **是**（产学研从宽） | XPeng+多校合作、开源 27B 超教师且跨域统一，影响力潜力高 |
| 2611.41077 Teal | 中高 | **是**（影响力从宽） | 五 ISA 验证编译系统重，工程贡献显著；学术新颖性中等 |
| 2611.40483 TILES | 中高 | 否 | 企业上下文增益量化设计巧妙（control 零增益）但任务集私有不可复现 |
| 2611.41127 IndexServe | 中高 | 否 | 系统优化扎实（吞吐 2.46–10.35×）但属工程演进而非范式创新 |
| 2611.41906 Muon-Separation | 中高 | 否 | 理论完整（NeurIPS 扩展版）但属于已知实证现象的理论化 |
| 2611.40652 Self-Play-Memory | 中高 | 否 | 理论优雅（Θ(L) 因子分离）但为单点理论结果，实证缺位 |
| 2611.40218 FormalWeaver | 中高 | 否 | 仓库翻译新任务+Flocq 完整移植，但单源-目标对限制泛化声明 |
| 2611.41706 Watermarks-Validity | 中高 | 否 | 审计发现重要（10% 坏 key）但方法论为标准统计检验组合 |
| 2611.41846 Harness² | 中高 | 否 | 外层构建内层框架有趣，但依赖特定仿真器且真机规模小 |
| 2611.39858 Edits-Without-Abilities | 中高 | 否 | 审计有价值但与前篇 Steering 同主题，独立新颖性下降 |
| 2611.38385 MoE×Harness | 中高 | 否 | 观察性研究无方法贡献，但网格数据本身有引用价值 |
| 2611.40199 ICLR-Acceptance | 中 | 否 | 元科学研究有趣但数据源单一（OpenReview），结论依赖仿真假设 |
| 2611.39431 RoboAgentLab | 中 | 否 | 综述+平台，分类学贡献为主，无对比实验 |
| 2611.41675 HumanDec | 中 | 否 | 配对协议设计好但结论为"起点优势不等于适配优势"的单一发现 |
| 2611.39842 Osler | 中 | 否 | 单作者系统工作，基准与模型完备但学术新颖性有限 |
| 2611.38796 TeleMedBench | 中 | 否 | 评测全面（996 例）但属企业内部基准，外部可复现性受限 |
| 2611.41539 LensLapse | 中 | 否 | 工程精品但为工具论文，科学发现为案例观察 |
| 2611.38522 Detour | 中 | 否 | 消融链漂亮但 REPA 系改进的增量组合 |
| 2611.41182 Criminal-Career | 中 | 否 | 预注册+κ=.94 严谨，但"版本决定违规"结论受 44 版本样本限制 |
| 2611.41785 LLMs-Leak-Secrets | 中 | 否 | 攻击面有趣（workshop 论文）但威胁模型要求 open-weights |
| 其余 54 篇 | 中/低 | 否 | 增量改进、窄域应用或评测工具，详见各区块 |

## 五、数据说明与边界

- 本期 arXiv 周二批次 2070 篇中，逐条标题初筛后宽筛 86 篇进入全文深读（86/86 PDF 下载并转换成功，首页标题核对全部通过）。
- HF Daily Papers 92 篇中 68 篇为 12-01 榜增量（2611.28878 Eidetic Code World Model 已于 11-24 日报覆盖、2611.37943 Bowerbird 已于 12-01 日报速览表覆盖，本轮以完整深读区块呈现）。
- 13 篇触发独立精读（见上表），精读文章由 paper-reading-pipeline 流水线生成于本站 posts 目录。
