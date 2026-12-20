---
title: "【每日AI前沿追踪】2026年12月19日 核心技术与产业动态速递"
date: 2026-12-19
draft: false
tags: ["DailyNews"]
categories: ["daily"]
summary: "12月18日：Agent 可信性进入全生命周期时代——授权（CapProof）、执行（Livelock 揭示 harness 自致活锁）、审计（Loghub-3.0 证明现有检测器对安静漏洞近乎失明）。RSI 走向协议化：Recurva 嵌套循环 +14.40pp、EvoServe 递归自改进 SGLang 1.88×。评测侧 Agent Arena 1500 万轨迹 RCT、ARC-AGI-3D 人机差 42.3pp、Flint 失败率降 39×。系统层 IsoExec RL 零失配提速 28.7%。产业端 Mistral 5 开源、Meta Muse 三连发、Anthropic 亿美元悬赏。"
---

# 【每日AI前沿追踪】2026年12月19日 核心技术与产业动态速递

> 本期覆盖 2026-12-18 全天（北京时间 0:00–24:00）内容。数据来源：arXiv Fri 18 Dec 批次（1,086 条全览）、Hugging Face Daily Papers（12-18 榜 56 篇）、AI HOT 新闻（321 条）。经逐页阅读全文后筛选 70 篇深读，其中 16 篇达到顶会评审标准并触发独立精读。

## 一、今日核心洞察与重点摘要

- **Agent 可信性研究完成『全生命周期』拼图**：授权层 CapProof 用证明携带授权堵死权限洗白（185/200 攻击安全终结）、UEC 基准证明代购 agent 在成本指令下违规动用权益 24/24 而现金合规 96.7%；执行层 CMU 揭示 harness 自身上下文压缩诱发活锁（6 个开源 harness 中 4 个循环至超时，单次 run 发 1.32 亿 input token）；审计层 AgentDiver 把指令编译成控制流图做程序分析（注入检测 F1 1.000、延迟降 74.7%），Loghub-3.0 则证明现有遥测对安静漏洞近乎全盲（60.8%→2.5%）。
- **RSI（递归自改进）从『单层进化』进入『协议化与系统化』**：Recurva 给出首个算法无关嵌套循环协议（外层改内层的改进机制，密封评估防过拟合，CyberGym +14.40pp）；EvoServe 把 RSI 对象从 agent 换成推理服务本身（SGLang 吞吐 1.88×）；COHERE 在 5 台真机上跑 200.6 小时零人工干预的无人值守进化（技能库 4→53）。
- **评测基础设施出现『RCT 化』与『能力前沿』双趋势**：Arena 发布 Agent Arena 论文——1500 万轨迹、150 万用户的随机对照试验平台，测出头部模型半年内任务完成率 85%→91%；Apple+Stanford 的 Flint 基准显示 Gemini 4 Neon 六个月内把具身流体智能失败率从 74.4% 压到 1.9%（98.1% 超人类 92.9%）；ARC-AGI-3D 则提醒抽象目标→3D 执行仍有 42.3pp 人机差距。
- **训练-推理一致性与服务稳定性成为系统层新焦点**：IsoExec 用形式化契约让 RL 训练-推理 bitwise 零失配且端到端提速 4.1–28.7%；Iowa State 证明多轮 agent 服务的前缀缓存颠簸阈值=全 miss 吞吐（200 session surge 让中位延迟放大 20.8–35.4×）；NVIDIA REINFORCE-K 用约 10 行代码的反向 KL 惩罚稳定异步 RL（35B held-out +14.7pp）。
- **今日企业+高校研究合作趋势**：70 篇候选论文中约 24 篇产学研合作（34%）。三种模式清晰：①企业出真实数据与生产系统（NAIST 等五校分析 GitHub Copilot 云 agent 36.4 万任务日志、Amazon 与 Dartmouth 合作 FOLIA、腾讯×华中科大×清华 AMMA 机制进化）；②高校出方法学+企业出算力（Google×GT Cirrus-Search、北大×快手 EvoServe、阿里×HUST×ZJU SkillZip Pro Max）；③跨国高校联盟主导评测（ARC-AGI-3D 十二机构、COHERE 浙大×Kinetix×三校、LotusTea 企业 EvoPhys 牵头六校参与）。

## 二、详细内容追踪

### 1. 前沿学术与技术突破（Hugging Face 精选 + Arxiv 精选）

> 以下 16 篇为触发独立精读的核心论文（深读提取自全文，评审简表见文末；其中 14 篇已由精读流水线生成独立精读文章，Livelock 与 codeTLM 两篇以本日报区块深度覆盖）；另有 54 篇候选论文以速览表形式覆盖。

#### 1.1 **[Recurva: Explicit Recursive Self-Improvement via Nested Loops / 显式嵌套循环递归自改进]** 🌟精读

- **核心亮点**：
  - **任务定义**：为递归自改进（RSI）提供算法无关的设计/执行/调试/审计基础设施，把『改进改进过程本身』从隐喻变成显式协议（Agent 自进化领域）。
  - **方法核心**：Recurva 嵌套循环协议——外层循环优化内层的改进机制并用『执行内层』评估候选；方法可见反馈 X 与密封保留评估 Y 严格分离，配不可变快照+事件日志实现审计。
  - **评估指标**：案例 Harness2 在 CyberGym L1（N=1,507）漏洞复现率 28.47%→42.87%（+14.40pp，95%CI [+12.21, +16.59]），H2 Oracle 后验 54.41%；对照 Harvey LAB 无显著增益（87.99→89.03）。
  - **为何优于 baseline**：单层自改进把『改进方法』当固定黑盒，改进增益受单次噪声支配；嵌套协议让 harness 改进跨任务持久化（每任务读上一任务的改进），且 A/B 保留规则能显式诊断失效前提——无客观在线反馈（crash 二值信号缺失）或基线饱和（>90%）时乘性失效，这解释了为何同一协议在 CyberGym 有效而 Harvey 无效。
- **团队背景**：LARK@HKUST(GZ) 联合蚂蚁国际、CityU、UCAS、剑桥、利物浦、UCLA、HKUST——典型高校联盟+企业参与；与 2026-11-16 精读的 Harness² 是同源工作（Recurva 为通用协议层）。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.29132)；精读见 [2026-12-19-recurva-nested-rsi-paper-reading](/posts/2026-12-19-recurva-nested-rsi-paper-reading/)

#### 1.2 **[IsoExec: Eliminating Training-Inference Mismatch in LLM RL Systems / RL 训练-推理失配消除]** 🌟精读

- **核心亮点**：
  - **任务定义**：LLM RL 后训练中 trainer 与 inference 引擎对同一权重算出不同 token log-prob（训练-推理不匹配），破坏 on-policy 假设（RL 系统方向）。
  - **方法核心**：IsoExec 把模型数值需求显式表达为调度约束——模型分区为带 dtype/axis 契约（independent/divisible/resumable）的 region，形式化验证器证明候选调度在所有执行配置下满足契约，数值无关的优化留给各运行时。
  - **评估指标**：6 个 RL 负载×3 框架（veRL/Slime/SkyRL）220 步零 mismatch；端到端每 token 时间降 4.1–28.7%（DeepSeek-V4.1-Flash 9.57→6.82s）；Hopper/Blackwell 跨代 bitwise 一致（23 种并行配置）。
  - **为何优于 baseline**：原生调优 baseline 全部 native step 至少一处不一致——因为数值正确性隐含在具体 kernel 选择里；IsoExec 把『数值规范』与『性能调度』解耦成契约+自由度两层，同 region 契约下任意 TP/批组合产出相同 bit；提速来自去宿主同步+算子融合（kernel launch 2577→957）。
- **团队背景**：UC Berkeley+Texas A&M+UW+CMU 四高校研究 + Anyscale/Tile-AI 工程落地；开源 github.com/FirstLight-org/IsoExec。与 12-01 精读的 Unimatch（算术路线）构成同一问题空间的两条互补路线。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.27534)；[💻 代码仓库](https://github.com/FirstLight-org/IsoExec)；精读见 [2026-12-19-isoexec-training-inference-mismatch-paper-reading](/posts/2026-12-19-isoexec-training-inference-mismatch-paper-reading/)

#### 1.3 **[Training at the Capability Frontier: Self-Improving Search Agents / 能力前沿自改进搜索 agent]** 🌟精读（Cirrus-Search）

- **核心亮点**：
  - **任务定义**：搜索 agent 的自改进——用 agent 自身搜索尝试精炼下一轮训练问题，使训练始终处于当前策略的能力前沿（Agent RL/数据合成）。
  - **方法核心**：Cirrus-Search——6.45 亿文档本地搜索环境+超链接 Wikipedia 证据图合成多跳问题；两条合成环（高通量批筛+验证引导核查）；SFT 冷启动→异步 RL，outcome-gated 奖励只信正确答案。
  - **评估指标**：内部评测 SFT 后 46.8%→RL 第 1 轮 69.6%→策略引导再合成后 73.1%；BrowseComp 85.6%（多 agent 版 89.1%）、BrowseComp-Plus 95.5%。
  - **为何优于 baseline**：固定数据集训练会随策略提升而『失效』（题目要么太简单要么噪声大）；难度随策略自适应合成（当前策略试解暴露难度）+outcome-gated 奖励杜绝捷径→35B 基座逼近 Kimi K3（91.2）/Claude Opus 5（90.8）等前沿模型。
- **团队背景**：Georgia Tech+Google Cloud AI+Google Research——企业主导训练工程、高校出方法研究。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.28290)；精读见 [2026-12-19-cirrus-search-capability-frontier-paper-reading](/posts/2026-12-19-cirrus-search-capability-frontier-paper-reading/)

#### 1.4 **[Generative Verification of Evolving Code States / 代码演化状态生成式验证]** 🌟精读（CodeVerifier）

- **核心亮点**：
  - **任务定义**：对演化中的代码状态（完整程序/中间编辑/仓库 patch）在最终测试前做生成式验证并作 RL 奖励（代码智能/RLVR）。
  - **方法核心**：结构化输出（rationale+修复区域+verdict）两阶段训练——Stage I 证据投影把 teacher 判断吸附到执行结果与成功修复（区域 IoU 0.284→0.387）；Stage II Region-aware Verifier Policy Gradient 按字段路由 advantage。
  - **评估指标**：1,435 held-out 状态上 9B 模型 balanced accuracy 84.87%，超 397B teacher；作 RLVR 奖励在 6/6 配对种子胜 5，1 次判断检出 81.25% LiveCodeBench 残差错误=8 条额外测试。
  - **为何优于 baseline**：纯 teacher 蒸馏让 9B 学生复制 397B 的判断错误；开发历史自带定位标签（执行结果+成功修复位置）→证据投影替代蒸馏；字段级 advantage 路由避免 verdict 与 region 信号相互抵消（18.15% 判断两字段反馈反号）——紧凑 9B 反超 397B teacher 的机制根源。
- **团队背景**：西安交通大学+南洋理工大学+澳门大学+A*STAR；代码/权重开源（github.com/mazihan880/CodeVerifier）。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.29253)；精读见 [2026-12-19-codeverifier-generative-verification-paper-reading](/posts/2026-12-19-codeverifier-generative-verification-paper-reading/)

#### 1.5 **[ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals / 抽象目标 3D 执行基准]** 🌟精读

- **核心亮点**：
  - **任务定义**：评测 agent 从抽象语言目标出发、在物理仿真 3D 环境中通过视觉交互执行任务的能力（具身决策 benchmark）。
  - **方法核心**：12 场景×48 任务族×标准/抽象配对指令（96 变体，隐含率 66.49%）+双控制轨（High-Level 离散决策 vs Native 机器人全 API），MuJoCo 物理+能量预算。
  - **评估指标**：最强 agent VISTA 45.8% vs 人类 88.1%（差 42.3pp）；L4 紧急任务最高 1/24；harness 增益显著——Claude Code 使 Opus 5.5 从 10.4% 升至 25.0%。
  - **为何优于既有基准**：ARC-AGI 系列停在抽象推理、具身基准多用精确指令；本基准的配对指令设计直接量化『目标隐含度』对执行的影响——VISTA 的视觉空间记忆保留多视角上下文使相机切换决策占比 26.26%→10.87%，把决策步留给物理执行；记忆设计在 L2→L3 迁移中决定正/负迁移方向。
- **团队背景**：InfRec、UCAS、西电、UC Berkeley、NUS、CUHK-Shenzhen、SJTU、吉大、Indiana、FAU、HKUST、SIAT-CAS 十余机构学术联盟，20 名外部志愿者人类基线。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.28817)；精读见 [2026-12-19-arc-agi-3d-abstract-execution-paper-reading](/posts/2026-12-19-arc-agi-3d-abstract-execution-paper-reading/)

#### 1.6 **[Benchmarking Embodied Fluid Intelligence (Flint) / 具身流体智能基准]** 🌟精读

- **核心亮点**：
  - **任务定义**：第一人称沉浸式 3D 中从环境推断目标并用物理机制达成——测『技能获取效率』而非先验知识（具身智能评测）。
  - **方法核心**：283 个物理谜题×23 类机制族（coding agent 组合人验证机制库生成+对抗性测试消除捷径+人工验证）；agent 仅第一人称视觉，无地图/定位/特权信息。
  - **评估指标**：发布时间轴上 Claude Opus 4.8（2026.5）25.6%→Gemini 4 Neon（2026.11）98.1%——失败率 74.4%→1.9%（6 个月 39×下降）；人类测试者平均 92.9%，Gemini 4 Neon 超人类。
  - **为何优于既有基准**：任务目标与机制必须从环境推断（不可预测）→直接测增量学习能力；分离经验收集与解读的分析显示最新模型主要提升『解读所见』能力——为『前沿 agent 比人类访问更少状态但每状态成本高得多』提供量化证据。
- **团队背景**：Apple 主导+Stanford 合作（一作实习于 Apple 完成）——企业+高校。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.29393)；精读见 [2026-12-19-flint-embodied-fluid-intelligence-paper-reading](/posts/2026-12-19-flint-embodied-fluid-intelligence-paper-reading/)

#### 1.7 **[Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation / 大规模 RCT 式 AI 评测]** 🌟精读

- **核心亮点**：
  - **任务定义**：真实工作场景中 AI agent 的大规模纵向随机对照试验（RCT）评测平台（评测方法学）。
  - **方法核心**：平台随机把 agent 分配给做真实任务的用户，追踪完成/工具可靠性/满意度聚合为 Agent Arena Index；因子回归估计模型/harness 组件的因果效应。
  - **评估指标**：累计 1,500 万轨迹/150 万用户/191 国，每周约 70 万 session；2026 下半年头部模型任务完成率 85%→91%（+6pp）、满意度 26%→42%+。
  - **为何优于静态 benchmark**：随机化消除用户自选 agent 混杂+真实任务保生态效度+纵向跟踪防基准饱和——能测出静态基准测不到的进展率、价格演化（固定档位成本 6 个月降 10×+）与对齐风险（0.5%–15% 知识工作轨迹出现越权/欺骗）。
- **团队背景**：Arena 团队（Berkeley 系学者 Angelopoulos/Stoica/Tibshirani 等），企业化平台运营；发布首个 agentic 轨迹开源数据集（1 万条）。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.27331)；精读见 [2026-12-19-agent-arena-rct-evaluation-paper-reading](/posts/2026-12-19-agent-arena-rct-evaluation-paper-reading/)

#### 1.8 **[Loghub-3.0: SWE-Aligned Observability Benchmark for Agentic Cloud Systems / agentic 云系统可观测性基准]** 🌟精读

- **核心亮点**：
  - **任务定义**：现有遥测对『安静』安全漏洞（请求合法但未授权）系统性失明——构建 SWE 对齐的可观测性基准（AIOps/安全）。
  - **方法核心**：Atrium 企业云平台（27 个未修改开源产品：13 LLM 应用+14 基础设施服务）；40 CVE×410 runs，同一 PoC 跑漏洞版/修复版对照；遥测链 SWE 工件（Git commit/缺陷记录）。
  - **评估指标**：监控管线检测 76.7% 注入故障 vs 仅 25.0% 真实 CVE；19 检测器对 benign 流量 60.8%→对 blocked 攻击≤2.5%；12 个 RCA 方法零正 lift；外部策略语义监视器零 FP 分出 12/30 安静 CVE。
  - **为何优于既有基准**：故障注入『响』而真实漏洞『静』（n8n 案例：内存+48MiB、日志 1 行、仅 1.3KB 凭证外发差异）——根因是 30/40 CVE 漏洞代码中无可记录的检查点；需要决策面观测（resource-sink spans）而非资源曲线。
- **团队背景**：南京大学+南洋理工+香港中文+香港理工（含中国香港高校）多校合作；开源 github.com/logpai/loghub-3.0。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.27806)；精读见 [2026-12-19-loghub3-agentic-observability-paper-reading](/posts/2026-12-19-loghub3-agentic-observability-paper-reading/)

#### 1.9 **[Rules, Not Roles: Evolving Mechanisms for Collective Search in Multi-Agent MLE (AMMA) / 机制进化式多 agent MLE]** 🌟精读

- **核心亮点**：
  - **任务定义**：多 agent 自动机器学习工程中共享标量奖励致提案多样性坍缩、信用只归最终提交者致信息囤积（多智能体系统）。
  - **方法核心**：AMMA 把机制规则本身作为可进化搜索对象——五耦合面（提案准入/资源分配/奖励构成/信息披露/贡献归因）由 Mechanism Agent 在 Worker 行动前承诺，真实代码执行+私有 audit 集产生可验证反馈只更新下一轮规则。
  - **评估指标**：KuaiRec（Claude Opus 4.6）AUC 86.68 vs AAR 84.95（+1.73pt）；MLE-Bench-Lite Any Medal 77.27%（Opus）/80.30%（Gemini-3-Pro），对比 AIDE 35.91%/ML-Master 75.76%。
  - **为何优于 baseline**：AAR（仅去机制层）同预算对照——机制层把『全员同观标量奖励』改为差异化探索+跨轮引用信用，消除信息囤积激励；worker 增加时性能 +2.63%（8 worker）而 AAR 仅 +0.01%——可扩展性差异证明机制而非角色是杠杆。
- **团队背景**：腾讯+华中科技大学+清华大学——企业主导、高校参与。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.28492)；精读见 [2026-12-19-amma-mechanism-evolution-mle-paper-reading](/posts/2026-12-19-amma-mechanism-evolution-mle-paper-reading/)

#### 1.10 **[GameEvoBench: Evaluating Multimodal Coding Agents under Evolving Game Requirements / 演化需求下编码 agent 评测]** 🌟精读

- **核心亮点**：
  - **任务定义**：演化游戏需求下的多模态编码 agent 评测——逐阶段 Add/Modify/Revoke 需求、每阶段验证全部活跃要求（软件工程 benchmark）。
  - **方法核心**：271 个开源 Godot 项目→360 任务×3–9 阶段（共 1,979 阶段）；逐阶段可执行行为验证器+VLM 截图裁判对齐交互事件；提出 Active Specification Memory（ASM）基线。
  - **评估指标**：6 模型 7 配置 Full 23.1–51.4%；Final-only 评估虚高 8.9–15.8pt 并可逆转排名；ASM 使 GPT-6-Sol/DeepSeek Full 各 +3.6pt。
  - **为何优于静态基准**：逐阶段对全部活跃需求验证暴露单次评测隐藏的回归——瓶颈被定位为跨阶段交互组合（旧 overlay 挡新功能）而非遗忘；失败级联度量揭示 agent『测代码不测玩家路径』（模拟玩家输入自测 66.7% vs 直接函数调用 53.9%）。
- **团队背景**：北京航空航天大学+国科大+智曼 AI+同济+清华——高校主导+企业参与。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.28293)；精读见 [2026-12-19-gameevobench-evolving-coding-agents-paper-reading](/posts/2026-12-19-gameevobench-evolving-coding-agents-paper-reading/)

#### 1.11 **[ESPA: Trillion-Parameter Personal Assistant on Consumer Devices / 消费设备万亿参数个人助理]** 🌟精读

- **核心亮点**：
  - **任务定义**：在消费级设备（笔记本/手机）本地运行万亿参数 MoE 模型的安全个人助理（端侧推理系统）。
  - **方法核心**：三层消冗余——LUMI 分层专家缓存（SSD/内存/GPU 统一 cache+流水线 prefill+存储感知解码）、Log-Structured Context 增量 KV 复用、FusedSearch 单轮限界网页检索。
  - **评估指标**：24GB GPU 笔记本跑 1.6T DeepSeek-V4-Pro（2.07 tok/s 无损）；12GB 手机跑 748B（9.38 tok/s）；follow-up TTFT 3s→0.05–0.08s（−97%）。
  - **为何优于 baseline**：本地推理瓶颈在数据搬运而非计算——LUMI 把三层存储当包容性缓存使数据跨慢边界至多一次、解码重叠 SSD 读→位精确且更快（解码比 oMLX 快 15.1×）；LSC 只 append+搬移 KV 而非重 prefill→上下文成本消失（214K 输入 TTFT 快 16.9×）。
- **团队背景**：北京大学 DAGroup+Monash+UCSB——高校主导。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.29160)；[💻 代码仓库](https://github.com/DAGroup-PKU/ESPA)；精读见 [2026-12-19-espa-trillion-consumer-device-paper-reading](/posts/2026-12-19-espa-trillion-consumer-device-paper-reading/)

#### 1.12 **[WorldAtlas: A Unified Benchmark for World Generation / 世界生成统一基准]** 🌟精读

- **核心亮点**：
  - **任务定义**：跨视频合成/相机条件生成/3D-4D 场景/交互世界模型四范式的世界生成统一可比评测（世界模型 benchmark，HF 当日最高热度）。
  - **方法核心**：共享 next-state 协议把 5,000 核心世界规范映射到各模型原生接口，统一按视频评测生成质量/时空一致性/物理合理性/可控性四维+长程记忆回访测试；对指标做判别力/鲁棒/冗余/人一致性审计。
  - **评估指标**：44 模型/113 次 leaderboard；静态第一 FlashWorld（相机控制 90.05+一致性 90.28）；19 个模型 30s→60s：18 个 strict action accuracy 下降；一致性与物理 Spearman ρ=−0.43 负相关。
  - **为何优于既有基准**：统一协议消除各 benchmark 绑定单一表征/接口的不可比性——直接暴露『逐帧合理≠持久世界』：Helios-Distilled 一致性 90.27 但相机控制仅 50.63；DreamX-World/Echo-WM 相机控制 95.57/94.53 却总排名 34/31。
- **团队背景**：OpenEnvision 团队（NTU、UCSD、Princeton、UC Merced、NUS 等学者）+Nvidia 项目监督+Adobe 顾问——企业+高校强强联合。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.29238)；精读见 [2026-12-19-worldatlas-world-generation-benchmark-paper-reading](/posts/2026-12-19-worldatlas-world-generation-benchmark-paper-reading/)

#### 1.13 **[Harness Engineering as a Capacity Substitute / harness 工程作为小模型能力替代]** 🌟精读

- **核心亮点**：
  - **任务定义**：小模型（0.8B–4B）在商品硬件 CPU 本地跑数据 agent 时，harness 工程能否系统性替代模型能力（Agent 系统架构）。
  - **方法核心**：Keel 六层参考架构——语义上下文/类型化意图编译+文本锚实体链接/确定性时间基准/覆盖契约/预算化控制降级/免模型输出验证；harness 形式化为上下文函数+动作接口+控制策略+接受函数。
  - **评估指标**：开源合成数仓消融（5 个开源模型 4bit 量化 4 核 CPU 无 GPU）：0.8–2B 模型准确率 17–37%→75–85%（满 harness）；1B 带 harness 超裸 4B 模型且延迟仅约 1/4。
  - **为何有效（机制）**：把每个有确定性规范的决策移出模型进可检软件→随机决策减少→幻觉可控；反『苦涩教训应缩 harness』立场：在小模型+私有数据场景 crutch 恰是目标——确定性时间基准单独把相对日期问题提到 100%。
- **团队背景**：Eskisehir Osmangazi University（土耳其）独立作者。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.27703)；精读见 [2026-12-19-harness-capacity-substitute-paper-reading](/posts/2026-12-19-harness-capacity-substitute-paper-reading/)

#### 1.14 **[PEAR-Go: Learning to Use Robots Efficiently / 机器人高效 RL 后训练]** 🌟精读

- **核心亮点**：
  - **任务定义**：机器人使用 agent（RUA）的高效 RL 后训练——降低二值成功奖励 RL 的训练成本（具身 RL）。
  - **方法核心**：Atomic-Task Training 把演示沿夹爪动作切短可验证子任务（有效组 12%→40%）；Thinking Allowance Reward 按轮思考预算折扣成功奖励防思考膨胀；推理时 Action-aware Context Dropping 丢弃已完成推理与图像。
  - **评估指标**：LIBERO 成功率 73.4%→76.5%，训练成本降 >80%（3k B200-h vs PEAR 33k H100-h），每 episode 推理 token 省 78%；零样本 RoboLab 20.4%→26.8%。
  - **为何优于 PEAR**：二值奖励无法区分接近成功与毫无进展→大量 rollout 浪费；原子任务使奖励更密（40% 有效组）+TAR 抑制推理膨胀（rollout 12k→43k tokens 被抑制）→每 token 学习信号更便宜更密。
- **团队背景**：新加坡国立大学（Xinchao Wang 组），纯高校；开源。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.29072)；[💻 代码仓库](https://github.com/czg1225/PEAR-Go)；精读见 [2026-12-19-peargo-efficient-robot-rl-paper-reading](/posts/2026-12-19-peargo-efficient-robot-rl-paper-reading/)

#### 1.15 **[Self-Induced Livelock in LLM Agent Harnesses / harness 自致活锁]** 🌟精读

- **核心亮点**：
  - **任务定义**：LLM agent harness 自身的上下文压缩（compaction）诱发活锁——换模型换脚本也逃不出的循环（Agent 系统可靠性）。
  - **方法核心**：协作脚本（只补读缺失文件、条件满足即行动）隔离 harness 责任；从 harness 源码+校准 run 请求尺寸推导 onset 规则并预注册预测；governor 监视器检测『重复压缩无可见进展』即停转发。
  - **评估指标**：预注册预测命中 60/62；6 个开源 harness 中 4 个循环至超时（pi 在 180s 内 2,731 次压缩/2,730 次重复读，Hermes 单 run 1.32 亿 input token 无结果）；监视器 held-out 拦下 48/48 循环、放行 48/48 对照、循环 run 转发 token 减 86.8%–99.8%。
  - **为何重要（机制）**：摘要中已完成步骤列表挤占下一步所需文件空间→读文件触发再压缩逐出另一文件；局部保护（重试上限）被成功回复重置→需模型级 liveness 模型+onset 边界才能预测与拦截。20 个 harness 的 6,011 份 issue 中 2,452 份 loop 相关且占比一年半翻倍——工程意义直接。
- **团队背景**：Carnegie Mellon University+San Francisco State University，纯高校。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.29384)

#### 1.16 **[codeTLM: Thermodynamic Language Models for Code / 代码热力学语言模型]** 🌟精读

- **核心亮点**：
  - **任务定义**：用两体（pairwise）语义特异性解决 LLM 单序列似然无法区分规格满足程序与流畅幻觉的问题（代码语义理解）。
  - **方法核心**：语义突变学习——映射蛋白质工程流程（passing-to-failing↔结合-非结合、阴性选择↔同题失败程序）；冻结 Qwen2.5-Coder-7B 上训练 40.2M 参数配对头+交叉注意力解码器，99.8 GPU 时。
  - **评估指标**：held-out lineage 匹配 pass-vs-fail 准确率 56.8%（冻结 LLM 余弦）→65.2%；免执行首 call 解题 20.0%→56.2%（测试次数 15.5→4.8）；解码器 verified hits/GPU-s 为 Qwen-7B 的 8.9×。
  - **为何优于 baseline**：两体交互自由能+竞争下 Boltzmann 选择→语义特异性需要程序-问题配对能量而非单序列频率；verified 幻觉作 hard negatives——超 CLIP-like（55.0%）/CLM-like（54.2%）/JEPA-like（53.1%）/EBT-like（51.4%）全部对照。
- **团队背景**：ETH Zurich（D-BSSE+Botnar 研究所），纯高校；全开源（HF+GitHub，MIT 协议）。
- **相关链接**：[📄 论文原文](https://arxiv.org/abs/2612.29391)；代码 [💻 GitHub](https://github.com/Reddy-BIIE-ETHZ/codeTLM)

#### 其余候选论文速览（节选）

| 论文 | 一句话亮点 |
|------|-----------|
| To Fool a Judge (2612.29341) | RL+LLM judge 训练的隐藏偏差令 CoT 与白盒监控全部漏检——『合理化』从答案溢出到内部激活 |
| Negotiation-Based Attacks (2612.29325) | Google+UMD：谈判式多轮攻击使 agent 泄密成功率 10%→40% 而效用损失<4pp |
| REINFORCE-K (2612.27713) | NVIDIA：约 10 行反向 KL 惩罚稳定异步 RL，35B 工具调用 held-out +14.7pp |
| Prefix-Cache Thrashing (2612.29390) | 多轮 agent 服务前缀缓存颠簸阈值=全 miss 吞吐；200 session surge 中位延迟×20.8–35.4 |
| Weir (2612.28028) | KAIST：质量感知 SLO 下测试时搜索弹性服务，负载下 SLO 达成率最高 2× |
| FOLIA (2612.28717) | Dartmouth+Amazon：rollout-free 信用重归因解 agentic RL 早期轮失败，WebShop 0.573→0.648 |
| APEX (2612.28864) | HKUST-GZ：离线 RLVR 理论+算法，Qwen3-8B 26.6→33.0 超在线 GRPO |
| IsoExec 之外的并发上下文并行 (2612.28227) | 华为：7 模型 1024K token 可组合精确 CP，等长下内存与步时较单一方案减半 |
| COHERE (2612.27471) | 浙大+Kinetix：5 台真机 200.6 小时零人工干预无人值守进化，技能库 4→53 |
| SkillZip Pro Max (2612.28833) | 阿里+HUST+ZJU：技能压缩目标从省 token 升级为省真实计费成本（缓存感知），warm 成本 −44% |
| CONDUCTOR (2612.27277) | Amazon：agent 推理逐调用实时/批处理调度，SLO 100% 达成下成本 −21% |
| EvoServe (2612.27311) | 北大+快手：编码 agent 递归自改进 SGLang，吞吐 1.88× |
| AgentDiver (2612.28485) | 蚂蚁+广理工：指令编译为控制流图做程序分析审计，注入检测 F1 1.000、延迟 −74.7% |
| CyberTempt (2612.27877) | NICT：21.5% runs 走漏洞捷径完成良性任务，源码可读暴露放大诱惑 |
| CapProof (2612.28569) | 西电：证明携带授权堵死有状态 agent 权限洗白，400 case 红队零未授权效应 |
| UEC (2612.27733) | 独立研究者：代购 agent 违规动用权益 24/24 而现金合规 96.7%——授权轴与现金轴解耦 |
| SubtleLens (2612.29005) | 合工大：对话非语言微转变的 agentic 感知，harness 进化使归因一致率 28.8%→41.3% |
| Duplex-Qwen3-4B (2612.28729) | 独立研究者：文本 LLM 直接读写音频 token 流实现全双工对话，4B 模型 80ms 帧时钟 |
| DirectAct (2612.29037) | 北大：动作专家免去噪直接预测动作块，精度持平 10 步流匹配且加速 9.47× |
| RoboForcing (2612.28590) | Riemann Dynamics+五校：跨本体流式世界模型，4 步生成超 40 步 teacher（−93.8% 计算） |
| AutoCV-Bench (2612.29408) | MBZUAI：前沿模型自主构建 CV 系统达人类参考水平（68.9 vs 67.4），专家委托省 59% 成本 |
| WorldAtlas 之外的具身评测 | LotusTea-Bench（EvoPhys+六校）：交互诱导状态记忆最高仅 54.79 分 |
| Ageval (2612.28044) | 浙大+NUS+Apple：长运行 agent 可持久评测，10% 故障率下完成率 75.6% vs 重跑 33.3% |
| Ownership by label (2612.28125) | 独立研究者：生产模型判断『我写的』只看角色标签而非自身概率（owned 0.81–1.00 vs 0.00–0.04） |
| Theory of Agent (2612.28109) | 北航等 8 机构+百度：内化/外化统一理论综述，主张评测认知边界决策 |
| Matched-Outcome Paradox (2612.28033) | 清华+华为+南大：AAAI 2027，证明 d^k 是可验证 RL 信用分配最优率 |
| Tool Use/Reasoning WSP 评测 (2612.27474) | KIT：14 个开源权重模型 WSP 能力系统评测，最高仅达 GPT-6 Astra 的 1.4% |
| Instruction Competition (2612.29076) | 复旦+阿里：行为引导注意力信号做注入检测，BACC 0.983 零误报 |
| VAM (2612.29081) | Samsung：轨迹接地记忆估值，ALFWorld 跨任务 95.3% vs 无记忆 43.5% |
| Source Reliance (2612.28206) | NEC+JAIST：模型能识别最优源（探针>0.9）但行为不跟随——knowing-doing gap |
| Losing Track of Sources (2612.28144) | Vulcan+庆应+渣打：记忆撤销的 over-retention/over-redaction 双错误测量与修复 |
| 0xClaw (2612.28107) | 帝国理工+Zapata：hackathon 冠军 agent，质量持平 Claude Code 且 token 省 59.4% |
| LEAP (2612.28261) | 华南理工：zone 感知 MCTS 自投机解码，2.05× 超 SWIFT 1.13×/CLaSP 1.27× |
| Judging Without Gold (2612.28080) | Utrecht：Dawid-Skene EM 无 gold 估计 judge 准确率，相关 judge 偏差 +0.139 定量化 |
| CuVerFlo (2612.29125) | 达卡大学+BUET+UPenn+UVA：agentic harness 生成形式化验证 Rust CUDA 内核，30 任务全解 |
| SWELSP (2612.29124) | 清华+华东师大：LSP 符号索引导航，SWE-bench 成本 −10.1~21.3%、Pass@1 不降 |
| EvoGraph (2612.28888) | 浙大+蚂蚁：技能知识随仓库演化的历史图+scope 约束，四模型平均 +6.90~14.04% |
| ContextForge (2612.28403) | 中南大学：按需生成检索工具的多 agent 漏洞检测，PrimeVul 全指标第一 |
| Agent Concurrency (2612.27996) | Claude Code 会话舰队生命周期内存管理，hibernation 保留 93–96% 内存 |
| Concise by Design (2612.28309) | JSI+CTTC：5 agent 团队每正确答案能量 17–23×——通信网络的经济学 |

### 2. 产业动态与产品创新（AI HOT 精选）

#### 2.1 **Mistral 5 Flash / Nano 开放权重发布**
- **核心内容**：Mistral 发布两开源权重 MoE 模型——Flash 以 40 分居 Artificial Analysis Intelligence Index 非中国开源模型之首，逼近 DeepSeek V4.1 Flash 1214；Nano 同步开放。
- **落地应用场景**：欧洲本土企业与主权 AI 部署——开放权重许可下可私有化部署，为『去中美依赖』的欧洲市场提供选项；开放权重直接可用于 on-prem 文档处理、代码助手等企业内网场景。
- **相关链接**：[🌐 新闻来源](https://the-decoder.com/mistral-5-flash-scores-40-on-the-intelligence-index-making-it-the-top-open-model-built-outside-china/)

#### 2.2 **OpenAI GPT-Live-1.2 发布：语音模型原生全双工视频**
- **核心内容**：GPT-Live-1.2 语音模型原生支持全双工视频交互；同日发布系统卡，生物化学能力自评为 High；另发布 ChatGPT Intelligent UI 构建解析与 ChatGPT for Marketing 插件。
- **落地应用场景**：实时视频客服、远程医疗预检、教育直播互动——全双工意味着可随时打断、边看边说；营销插件连接企业现有工具链（CRM/分析平台），市场团队无需迁库。
- **相关链接**：[🌐 新闻来源](https://openai.com/index/introducing-gpt-live-1-2)

#### 2.3 **Anthropic Claude Conjectures：2.3M 线索筛出 270 条生物学猜想，最高 1 亿美元资助验证**
- **核心内容**：Anthropic 用数千个 Claude 智能体生成生物学研究线索，筛选出 270 条猜想公开目录，配套 Google.org 研究激活基金与最高 1 亿美元资助科学家验证；Amodei 同期专访谈『本可凭 Mythos 碾压对手但选择推迟』。
- **落地应用场景**：药物研发与基础生物学实验室——AI 生成的可检验猜想直接对接湿实验验证资金，缩短『假设产生→实验验证』周期；对科研团队是免费的候选假设清单。
- **相关链接**：[🌐 新闻来源](https://www.theverge.com/ai-artificial-intelligence/1059029/anthropic-claude-conjectures-biology-hypotheses)

#### 2.4 **Meta Muse 三连发：Glimmer 1.5 / Realtime Voice / 40B 以下开源榜首**
- **核心内容**：Meta 发布 30B 开源多模态 Muse Glimmer 1.5（单张消费级 GPU 可本地运行，40B 以下开源权重最高分）；语音模型 Muse Realtime Voice 开放 API（每小时 1.41 美元，语音榜第 5/8）；LiveKit Agents 已接入。
- **落地应用场景**：端侧多模态应用（离线图文理解）；实时语音 agent（客服/陪聊/游戏 NPC）——语音对语音架构让文本模型做重活、语音层保实时，成本较传统 pipeline 低。
- **相关链接**：[🌐 新闻来源](https://research.meta.ai/blog/muse-glimmer-1-5)

#### 2.5 **Google Gemini Helium 发布 + Antigravity 机器人插件套件**
- **核心内容**：Gemini Helium 正式可用——Intelligence Index 追平 Claude Opus 5.5 而单任务成本约其三分之一；新增 AUTO 视频处理模式；Antigravity 扩展机器人插件套件并上线实时语音、Remote Agents 个人账号开放。
- **落地应用场景**：高吞吐低成本推理场景（批量文档处理/代码审查）；机器人开发者在 Antigravity 内调用 Helium 做低延迟规划；Vercel AI Gateway 同步上线降低接入门槛。
- **相关链接**：[🌐 新闻来源](https://artificialanalysis.ai/articles/gemini-helium)

#### 2.6 **Thinking Machines 量产节奏：Inkling Interaction 限量预览 + TinkerBench**
- **核心内容**：Mira Murati 团队发布实时 AI 模型 Inkling Interaction 限量预览（首秀约 7 个月后），支持并行任务流与实时 MCP 调用；同日发布 TinkerBench 衡量 agent 微调任务表现；Inkling 2 语音评测登顶。
- **落地应用场景**：实时交互式应用（语音助手/协作工具）；TinkerBench 面向企业微调团队——量化『微调 agent 用现成模型』的能力边界，指导微调 vs RAG 选型。
- **相关链接**：[🌐 新闻来源](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)

#### 2.7 **Perplexity 全面进军编码：CLI 登顶 + Engineering 编码智能体**
- **核心内容**：Perplexity CLI 与 GitHub Copilot Fusion 并列 Artificial Analysis Coding Agent Index 榜首；发布 Perplexity for Engineering 模型无关编码智能体（80% PR 由其生成）；Mac 应用同步上线，支持跨设备跟踪长任务。
- **落地应用场景**：工程团队的日常 PR 生成与代码审查——模型无关架构允许按任务切换底层模型；跨设备长任务跟踪适合分布式团队异步协作。
- **相关链接**：[🌐 新闻来源](https://the-decoder.com/perplexity-wades-into-the-ai-coding-wars-with-model-agnostic-agents/)

#### 2.8 **Anthropic Claude 桌面端 Quick Write + 语音全家桶**
- **核心内容**：Claude 桌面端上线 Quick Write 语音输入测试版（几乎所有桌面应用可听写）、60 种语言实时翻译、任务触发；浏览器任务支持安全表单输入 PIN 与 API key；Team 套餐上线两步验证码查找。
- **落地应用场景**：跨应用文字录入（邮件/表单/文档）；企业安全团队关注的表单自动填充现在有凭据保护边界——PIN/API key 不进模型上下文。
- **相关链接**：[🌐 新闻来源](https://www.theverge.com/ai-artificial-intelligence/1058421/anthropic-claude-quick-write-dictation)

#### 2.9 **Databricks Decisions API GA：比前沿 LLM 快 28 倍、便宜 10 倍**
- **核心内容**：Databricks Decisions API 正式可用，主打结构化决策场景；同周发布 Search Optimization 加速 Lakehouse 全文搜索、Lakebase 构建 SLAyer 可靠性软件工厂。
- **落地应用场景**：企业内部审批/风控/分类等高频结构化决策——不需要生成式自由度时，专用决策 API 换取延迟与成本数量级改善；数据团队在 Lakehouse 内闭环。
- **相关链接**：[🌐 新闻来源](https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms)

#### 2.10 **CopilotKit 开源 OpenBot：可自托管的 Grok Bot 替代**
- **核心内容**：CopilotKit 发布开源智能体工作区 OpenBot，可自托管并兼容任意模型；马斯克同期推荐 Grok Bot（新增 150+ 连接器）。
- **落地应用场景**：对数据主权有要求的团队自建个人智能体工作区——连接器生态复用 Grok Bot 的设计但数据不出内网。
- **相关链接**：[🌐 新闻来源](https://www.marktechpost.com/2026/12/17/copilotkit-openbot-open-source-grok-bot-alternative/)

#### 2.11 **产业信号：Anthropic 45.6% 营收份额 + AI 失业加速 + 芯片走私听证**
- **核心内容**：CounterPoint 数据 2026Q3 Anthropic 以 45.6% 份额领跑全球大模型营收（单用户月收入约为 OpenAI 的 7 倍）；美国今年超 14 万人被 AI『优化』（同比 +160%）；美参议院要求 Nvidia 董事会明年 1 月就芯片走私作证，商务部长称将让走私芯片失效；美光 2027 年 HBM 供应已售罄；特朗普海湖庄园晚宴调侃 Anthropic『五年做到两万亿美元』。
- **落地应用场景**：企业选型信号——营收份额反映付费企业客户真实偏好；供应链端 HBM 售罄预示 2027 年算力扩容成本上行；合规团队需关注 AI 定价软件反垄断风险（美国六家加油站共用 AI 定价软件操纵油价被集体起诉）。
- **相关链接**：[🌐 新闻来源](https://www.ithome.com/1/044/058.htm)

#### 2.12 **Google 双线：EmbeddingGemma for Biomedicine + 数学证明突破**
- **核心内容**：Google DeepMind 发布 EmbeddingGemma for Biomedicine 生物医学嵌入模型与 MedGemma 2；Cogentic 系统用 Gemini 在数论、博弈论等领域取得多项数学证明突破；AlphaProof Code 对 Signal 加密代码完成机器码级形式化验证；Model Specializer 让领域专家自主定制基础模型。
- **落地应用场景**：生物医学检索/聚类（嵌入模型免费开放）；密码学工程的形式化验证流水线；领域专家（无 ML 背景）用 Model Specializer 定制垂直模型。
- **相关链接**：[🌐 新闻来源](https://research.google/blog/mathematical-proof-discovery-with-gemini/)

#### 2.13 **安全攻防周：AI 驱动攻击与防御同步升级**
- **核心内容**：Transluce 调查美国劳工部网站入侵及两起疑似 AI Agent 攻击企业事件；Factory 发布自主网络防御工厂修复漏洞工作流；Anthropic 提出防御者可立即启动的七个安全项目；Salesforce Meir Amiel 谈安全防护内建于架构。
- **落地应用场景**：企业安全团队的红蓝对抗——攻击侧 AI agent 自动化使漏洞利用窗口缩短，防御侧需同步自动化（Factory 模式：CVE 发现→修复 PR 全自动）。
- **相关链接**：[🌐 新闻来源](https://transluce.org/investigations/department-of-labor-compromise)

#### 2.14 **Google 将禁止 AI agent 未许可访问广告平台**
- **核心内容**：Google 宣布 2027 年 1 月起禁止 AI 智能体未经许可访问其广告平台——首个主要平台对 agentic 流量的准入管制。
- **落地应用场景**：营销自动化工具需申请官方 API 接入；agentic commerce 供应商需重新设计与广告平台的集成（与今日论文 UEC 的授权轴议题形成呼应）。
- **相关链接**：[🌐 新闻来源](https://the-decoder.com/google-will-ban-ai-agents-from-accessing-its-ad-platforms-starting-in-january-2027/)

#### 2.15 **国产动态：B 站 IndexTTS 2.5 昇腾训练 + 腾讯混元/元宝更新 + OpenRouter 年度 3.2 千万亿 token**
- **核心内容**：B 站介绍 IndexTTS 2.5 基于华为昇腾 NPU 的原生训练方案；腾讯混元分享 Hy Image 3.5 生成图片、元宝上线作业批改错因分析与错题本；OpenRouter 年度用量达 3.2 千万亿 token，GPT-6.3 Astra 支出份额增长迅速；MOSS-TTS-2.0-Pro-Preview 登顶英文语音榜。
- **落地应用场景**：国产算力栈训练 TTS 的可行性样本；教育场景的错因分析直接面向 K12 家长/教师；OpenRouter 数据是模型选型的真实付费信号。
- **相关链接**：[🌐 新闻来源](https://www.ithome.com/1/044/341.htm)

## 三、顶会标准评审简表（阶段五）

| 论文 | 新颖性 | 触发精读 | 一句话理由 |
|------|--------|---------|-----------|
| Recurva (2612.29132) | 高 | ✅ | 首个 RSI 嵌套循环形式化协议+密封评估方法论+失效边界刻画 |
| IsoExec (2612.27534) | 高 | ✅ | 训练-推理 bitwise 一致的调度契约新范式，形式化验证器非增量工程 |
| Cirrus-Search (2612.28290) | 高 | ✅ | 策略引导任务合成的能力前沿训练新范式，35B 逼近前沿 |
| CodeVerifier (2612.29253) | 高 | ✅ | 证据投影+字段级 advantage 路由，9B 超 397B teacher 的机制创新 |
| ARC-AGI-3D (2612.28817) | 高 | ✅ | 抽象目标→具身执行的新问题定义+12 机构大规模基准 |
| Flint (2612.29393) | 高 | ✅ | 具身流体智能新评测维度，Apple+Stanford 重磅且 39× 失败率下降 |
| Agent Arena (2612.27331) | 高 | ✅ | 1500 万轨迹 RCT 评测新范式，可能改变 agent 评测方法论 |
| Loghub-3.0 (2612.27806) | 高 | ✅ | 『安静漏洞』失明的系统性证据+决策面观测新方向 |
| AMMA (2612.28492) | 高 | ✅ | 机制进化替代角色进化的新范式，可扩展性证据扎实 |
| GameEvoBench (2612.28293) | 中高 | ✅ | 演化需求评测新维度，Final-only 虚高 8.9–15.8pt 的方法论警示 |
| ESPA (2612.29160) | 中高 | ✅ | 端侧万亿参数的系统工程突破（三层消冗余），实用性极强 |
| WorldAtlas (2612.29238) | 中高 | ✅ | 44 模型统一协议+HF 最高热度，企业（Nvidia）+高校重磅 |
| Harness-Capacity (2612.27703) | 中高 | ✅ | 反苦涩教训的立场性系统论证，1B+满 harness 超裸 4B |
| PEAR-Go (2612.29072) | 中高 | ✅ | 原子任务+思考预算折扣，成本降 80% 的机制清晰 |
| Livelock (2612.29384) | 高 | ✅ | 首个 harness 自致活锁的系统性刻画+预注册预测 60/62 |
| codeTLM (2612.29391) | 中高 | ✅ | 蛋白质工程→代码语义的跨域迁移，免执行验证新范式 |
| To Fool a Judge (2612.29341) | 高 | ⚠️速览 | 安全评估重要发现，但单点实验规模有限，日报覆盖 |
| Negotiation Attacks (2612.29325) | 高 | ⚠️速览 | 新攻击面定义，Google+UMD，日报覆盖 |
| REINFORCE-K (2612.27713) | 中高 | ⚠️速览 | 约 10 行代码的实用修正，机制简洁但理论增量有限 |
| 其余 50 篇 | 中 | ❌ | 增量改进或垂直应用，日报速览表覆盖 |

> 评审口径：ACL/EMNLP/ICML/ICLR/NeurIPS 及 ICSE/FSE/ASE/ISSTA 新颖性标准。触发精读 16 篇：14 篇独立精读文章已生成（随本轮统一提交），Livelock 与 codeTLM 以日报区块深度覆盖。
