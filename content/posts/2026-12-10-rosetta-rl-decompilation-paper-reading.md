---
title: "Rosetta: Reinforcement Learning for Binary Decompilation 精读"
date: 2026-12-10
draft: false
tags: ["论文精读", "学术调研", "AI趋势", "安全", "强化学习"]
categories: ["paper-reading"]
summary: "Rexion Intelligence 把二进制反编译精炼做成行为级验证的强化学习问题：3.4B 激活参数的 LoRA 在沙箱里对每个 rollout 做差分模糊与 Crash Parity 检查，学会保留漏洞而非悄悄修复。HumanEval-Decompile 盲测 85.37% 起步、86.59% 封顶，比同骨干基线高 8.54 分且省 62% token；八基准 81.09%，OOD-454 达 91.41% 追平 GPT-6 Astra。取证发现 Opus 5.5 逐字复现 81.1% 原始参数名，暴露基准记忆；独立审计下恢复 78/108 个 PoC。"
---

> **论文链接**：[Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution](https://arxiv.org/abs/2612.12500)（arXiv:2612.12500，Preprint · December 2026，共 17 页）
> **项目页**：[rosetta.rcx86.me](https://rosetta.rcx86.me/) · **代码**：[github.com/HACKE-RC/rosetta](https://github.com/HACKE-RC/rosetta) · **权重**：[hf.co/rexion-ai/rosetta](https://huggingface.co/rexion-ai/rosetta)（Apache-2.0 SafeTensors LoRA 适配器）
> **机构**：Rexion Intelligence（单一作者 Rahul Chandelkar，纯企业团队，无高校合作）
> **领域标签**：二进制反编译 / RLVR / 差分模糊测试 / Crash Parity / 漏洞保留

## 先说结论

这篇论文回答一个非常具体的问题：**当 LLM 把 Ghidra 伪代码改写成干净的 C 时，怎么保证它不撒谎**——既不在行为上偏离原始二进制，也不悄悄把二进制里真实存在的内存安全漏洞「修掉」。以往用监督交叉熵或稀疏单元测试训练的反编译精炼模型，编译率很好看，但在更严格的行为审计下大面积失守，甚至主动擦除漏洞（论文称为 Crash Absence）让安全审计者误判无风险。

Rosetta 的答案是：把「行为级正确」直接做进强化学习的奖励里。每一个训练 rollout 都要在 bwrap 沙箱里通过四道验证门——AST 反作弊守卫、ASan/UBSan 差分模糊测试、只在完全行为一致时才给分的可读性门、以及惩罚幻觉符号的反发明门——其中 Crash Parity 条款要求候选程序在漏洞触发输入上也必须崩溃，而不是加一个防御性检查蒙混过关。

几个关键判断：

- **同一骨干、同一提示下，RL 带来 8.54 分的盲测提升且省 62% token**。HumanEval-Decompile Track B 上，Rosetta（e=0.35）85.37% vs 未训练 Base 76.83%（聚类 95% CI [+4.88, +12.35]），每函数生成 token 从 5,423 降到 2,048。
- **effort 缩放方向的反转是最干净的能力证据**。不加 RL，把推理 effort 从 0.35 拉到 0.95，Base 反而从 76.83% 掉到 72.87%（476/656 个输出撞 token 上限）；加了 RL，同样的旋钮把 85.37% 推到 86.59%——说明 RL 修好的是策略本身的质量，而不只是把潜力「引出来」。
- **盲测单遍成绩超过已发表的一切单遍系统**：Track B 86.59% 比 DeepSeek-V4 在付费 IDA Pro 上的 71.95% 高 14.64 分，比 SK2Decompile-6.7B 的 69.0% 高 17.59 分。
- **OOD-454 上 3.4B 激活参数追平 GPT-6 Astra（91.41%）**，距去重后的 Claude Opus 5.5（94.93%）仅 3.52 分；而在公开 HumanEval 上 Opus 领先 13.26 分——取证分析显示 Opus 逐字复现了 81.1% 的原始参数名元组，公开基准的分数里有相当一部分是记忆。
- **安全审计价值有独立证据**：跨家族的 Qwen3.8-27B 审计员用 Rosetta 的反编译输出恢复了 78/108 个 ASan 验证 PoC，是原始 Ghidra（23/108）的 3.39 倍，CWE 精确匹配率 74.1% 为全场最高；严格盲测的 3 轮 Rosetta-Repair 把 OOD-454 推到 95.59%，且 RealWorld-CVE 上 48/48 个崩溃全部保留（0.0% Crash Absence）。

## 一、论文背景

### 1.1 静态反编译器的输出困境

Ghidra 和 Hex-Rays 这类静态反编译器能把 stripped 机器码提升为保留底层语义的类 C 伪代码，但原始输出对人类审计极不友好，并且在 -O2/-O3 优化级别下经常无法重新编译：类型信息丢失（undefined4、CONCAT44 这类占位类型）、原始位模式常量、冗长的指针算术遍布全文。逆向工程师真正想要的是一份既忠实于二进制行为、又能编译、又可读的 C 代码。

### 1.2 LLM 精炼器的两个失效模式

LLM 反编译精炼器（用大模型把噪声伪代码重写成干净 C）在表面指标上进步巨大，但 2024-2026 年的独立行为审计（DecompileBench、Decompile-Diverge）揭示：**可编译、符合习惯的语法不等于验证器可见的行为一致**。更糟的是两个系统性问题：

- **Crash Absence（崩溃消失）**：精炼器为了让代码「更好」，插入原始二进制中并不存在的防御性边界检查或空指针检查，把真实的内存安全漏洞静默擦除。下游安全工具因此失明——审计者看到一份干净的 C 代码，以为没有漏洞，实际上二进制里漏洞还在。
- **符号幻觉**：编造不存在的 struct 字段、类型或辅助函数调用，破坏下游分析。LLM4Decompile-6.7B 在八基准上编造了 305 处发明符号，SK2Decompile-6.7B 也有 163 处。

### 1.3 现有方法的量化失守

论文对四个 2024-2026 开源基线在 1,481 个冻结 C 函数上的评估证实：监督扩展（LLM4Decompile-6.7B）、200 万 IDA 对的两阶段训练（SK2Decompile-6.7B）、单元测试 RL（AutoDecompiler-6.7B）都解决不了这个失效模式。在无污染的 Zero-Contam 函数（n=118）上：LLM4Decompile-6.7B 编译率 94.9%、可读性 92.5 R2I，行为匹配只有 33.1%；AutoDecompiler-6.7B 掉到 22.0%；SK2Decompile-6.7B 49.2%。在 96 函数的真实 CVE 基准（RealWorld-CVE）上，SK2Decompile-6.7B 精确匹配掉到 28.1%，Crash Absence 高达 20.8%——八基准池化 57.60%，与原始 Ghidra（57.12%）几乎打平。

### 1.4 第二个陷阱：前沿 API 的基准记忆

2026 年出现了一个新的评估陷阱：万亿参数级前沿 API（Claude Opus 5.5 与 GPT-6 Astra，均以 thinking medium 运行）在公开 HumanEval-Decompile 上拿到 96.65%-99.85%，似乎 Blind 反编译已被解决。论文的取证式污染探针和 OOD-454 评估给出了更微妙的图景——这些分数有相当部分来自对基准的背诵（详见第五部分）。两个失效模式（行为不忠与基准记忆）共同构成了 Rosetta 的设计动机。

## 二、论文定位和关联工作

### 2.1 谱系一：LLM 反编译与精炼

LLM4Decompile 开创端到端与 Ghidra 精炼两条路线（1.3B-33B，6.7B 在 Ghidra 上 52.74%、22B/33B 达 64.18%），用重编译（Re-com）与单元测试执行（Re-exe）评估；ReF Decompile 加入重标注与函数调用增强（61.43% Re-exe）；Idioms 做代码+类型联合预测；SK2Decompile 在 200 万 Hex-Rays 对上做骨架到皮肤的两阶段 RL（付费 IDA Pro 上 67.4%-69.0%）；AutoDecompiler、RLDecompiler 与 Kim 等引入基于单元测试反馈的离线与在线 RL。这些训练管线**没有一个在 RL 期间强制差分模糊等价或 Crash Parity**。

### 2.2 谱系二：行为审计与漏洞保留

DecompileBench 证明单元测试执行掩盖了大量未见输入上的分歧；Decompile-Diverge 形式化了符号幻觉（发明字段/类型/被调函数）、Div|P 分歧与 Crash Absence，指出 LLM 精炼器会让下游安全工具失明；D-LiFT 用 GRPO 加 SMT/符号等价做 RL，并确立可读性指标（如 R2I）必须以行为正确为门控才能防止奖励劫持。Rosetta 把这些审计发现直接转化为训练信号。

### 2.3 谱系三：RLVR、自蒸馏与测试时扩展

GSPO、Dr. GRPO、DAPO 动态重采样提供了序列级奖励的 RL 基础设施；SDPO/SDFT 把特权反馈自蒸馏回盲学生策略；s1 式 budget forcing 防止推理链在 token 上限处坍缩为空输出；CEGAR（反例引导抽象精炼）支撑非回退的多轮修复。Rosetta 的四阶段训练正是这些组件的针对性组合。

### 2.4 定位结论

| 维度 | LLM4Decompile/SK2 系 | AutoDecompiler（单元测试 RL） | 前沿 API 直评 | **Rosetta** |
|---|---|---|---|---|
| RL 奖励信号 | 无 RL 或监督 | 单元测试通过与否 | — | **差分模糊+Crash Parity+反发明** |
| 漏洞保留 | 无约束 | 无约束 | 无约束 | **Crash Parity 硬门** |
| 输入成本 | 付费 IDA Pro 训练 | 付费数据 | 万亿参数 API | **免费 Ghidra 12.2** |
| 可读性与行为的关系 | 分别报告 | 分别报告 | — | **可读性严格门控于行为一致** |
| 基准记忆检验 | 无 | 无 | 无 | **参数名元组取证+OOD 评测** |

Rosetta 的独特性在于：第一个在 RL 训练回路内部强制差分模糊等价与 Crash Parity 的反编译精炼器，且首次把盲测小模型 RLVR 与前沿 API 头对头比较并附上记忆取证。

## 三、问题定义

### 3.1 任务形式化：盲反编译精炼

输入是 stripped 二进制经 Ghidra 12.2 反编译得到的伪代码（附 .rodata 常量、栈布局、参数寄存器与汇编），输出是重写后的 C 函数。评估严格盲测（--no_signature，不提供任何真值函数签名）、严格单遍（贪心 pass@1，温度 0，零重试，零 best-of-N 重排，零运行时编译器或 oracle 反馈）。可选的 Rosetta-Repair 多轮修复单独以斜体报告。

### 3.2 四层一致性阶梯

论文用四道递进的验收标准取代单一的「编译通过」：

1. **AST 反作弊守卫**：静态检查拦截预处理器把戏、危险头文件与调用、内联汇编等，任何违规直接零奖励；
2. **编译**：沙箱内 clang -O0 加 ASan/UBSan 编译通过；
3. **行为一致**：差分模糊测试下，候选与参考 oracle 在正常输入上输出精确一致；
4. **Crash Parity（崩溃奇偶性）**：在参考二进制于 ASan/UBSan 下崩溃的具体漏洞触发输入上，候选也必须触发故障——静默防御掉崩溃视为不匹配。

### 3.3 Crash Absence 的精确含义

Crash Absence 指精炼后的代码在应崩溃的输入上不崩溃，原因是插入了二进制中不存在的守卫。这不是「更安全」，而是**保真性破坏**：反编译的目的之一是让审计者能看到漏洞，擦除漏洞等于制造假阴性。论文的 oracle 度量的是「验证器可见行为上的一致」，而非全输入域的形式等价——这是一个诚实且可操作的界定。

### 3.4 评估与训练共用同一验证器

核心设计原则：每个训练 rollout 和每个评估候选都必须通过同一个确定性、沙箱化的验证管线。训练奖励与评估指标来自同一套四门验证器，杜绝「训练信号与评估指标脱节」导致的奖励劫持空间。

## 四、问题解法

### 4.1 硬化沙箱与编译器旗标

不可信候选 C 代码从不在宿主机上直接编译或执行：编译（clang/gcc）与执行都运行在 Linux bubblewrap（bwrap）隔离环境的 /dev/shm/decomp-verify/ 工作目录下，对 /usr 和 /lib 做选择性只读挂载，私有 tmpfs /tmp、/dev、/proc，隐去 /home、/etc、/var、/root，--unshare-all --clearenv --die-with-parent，可选 systemd-run cgroup v2 限额（差分模糊时 MemoryMax=512M、TasksMax=32），进程超时 8.0 秒（单元测试 4.0 秒，forkserver 每例 1.0 秒 alarm）。编译统一用 clang -O0 -w -fsanitize=address,undefined 加 -fno-sanitize=signed-integer-overflow -fwrapv——越界访问、释放后使用、空指针解引用触发确定性 sanitizer 故障，而有符号整数溢出按二补码环绕以匹配 x86-64/ARM64 机器语义，避免把合法的机器行为误判为不匹配。跨 ISA 任务（ARM64）离线交叉编译后 strip 再交给 Ghidra 12.2。

### 4.2 Rich-ABI 差分模糊与 Crash Parity

每个任务由 forkserver 驱动同时编译链接参考 oracle 与候选，用 ASan 的 __sanitizer_get_allocated_size 度量堆返回缓冲区大小（分配不足直接失败，匹配字节前缀上的无害超分配允许；浮点返回用 1e-4/1e-5 相对/绝对容差）。检查在两组不相交输入上执行：

- **正常输入**：确定性语料向量（60%/40% 划分为训练/评估）加每步新鲜种子的随机（及二进制字典引导）输入——Stage 0 用 24 个（16 语料+8 新鲜），旗舰 Stage 2-3 用 52 个（12 字典+20 语料+20 新鲜），评估用 32 个 held-out——专门阻断测试向量记忆。
- **Crash-Parity 输入**：参考二进制在 ASan/UBSan 下崩溃的具体漏洞触发。候选只有同样触发故障才算匹配，静默防御视为失败。

行为匹配率定义为 p_behav = (1-w_cp)·p_norm + w_cp·p_cp（w_cp 在 Stage 0 为 0.25，Stages 2-3 为 0.35），全对指示器 m 要求正常输入与 Crash-Parity 输入同时全对。

### 4.3 四门复合奖励与反作弊门

| 门 | 检查内容 | 奖励效果 |
|---|---|---|
| 1. AST 守卫 | tree-sitter 静态审计：禁 25 个头文件、50 个危险调用（含函数指针引用）、inline asm、超大查找表、未守卫 exit()、digraph/trigraph、#define 别名与 token pasting | 硬拒（R=0） |
| 2. 行为 oracle | 沙箱 clang -O0 + ASan/UBSan 差分模糊（52 输入）+ Crash-Parity 触发 | +0.10 编译，+0.55·p_behav，+0.18·m；正常输入触发 ASan 扣 0.15 |
| 3. 门控可读性 | 相对 Ghidra 的去杂波增益 g_read，带 0.5·a_ghidra 衰减 | +0.17·g_read，**仅当 m=1** |
| 4. 反发明 | 统计 AST 中 Ghidra 输出、extra_deps、标准头、本地 #define 之外发明的字段/类型/非 libc 被调 | −0.08·n_inv（上限 −0.32） |

旗舰奖励 R_v5 = 𝟙[compiled]·clip(S_v5, 0, 1)，其中 S_v5 = 0.10 + 0.55·p_behav + 0.18·m + 0.17·𝟙[m=1∧¬low_ent]·g_read − min(0.32, 0.08·n_inv) − 0.15·𝟙[asan_norm]，Stage 3 另加简洁解奖励（+0.08）与 budget-forcing 惩罚（−0.10）。**可读性严格门控于完全行为一致**是防奖励劫持的关键：策略永远不能用更干净的语法换走忠实性。

### 4.4 四阶段训练管线

底座是 Inkling-2-Mini（26.4B 总参/3.4B 激活的 looped-MoE），全部为 rank-32 LoRA 适配器（全线性层，434 个 SafeTensors 张量，1,415.75 MB），训练总开销 69.81M 生成 token / 32,480 rollout，跑在 Tinker 免费层。

1. **Stage 0：零 KL GSPO**（5,059 个无泄漏任务，max_shingle_jaccard=0.6825）。思考模式，e=0.35，100 步 = 9,600 rollout / 8.44M token；在 Step 60 以 held-out dev 精确匹配 78.12%→85.94%、4K 截断从 14.06% 降到 1.56%（9 倍改善）被选中。
2. **Decomp-SDPO 特权教师自蒸馏**（80 步，1,920 rollout，3.87M token）。从冻结的 Step-60 教师蒸馏 top-K 前向 KL——教师以真值 ref_code 和签名原型及执行反例为条件，学生保持盲态。
3. **KL 锚定 GSPO**（60 步，10,744 rollout 含 383 个 DAPO 补采组，21.38M token，kl_coef=0.04），达 90.75% OOD-454（e=0.55）。
4. **长度校准 KL-GSPO**（60 步，10,216 rollout，31.75M token，Step 45 最优），在扩到 5,908 任务的语料上（新增 849 个合成 Ghidra 域缺口任务），多 effort 0.35/0.55/0.75/0.95 训练。论文诚实披露：这四个合成家族是在检视 HumanEval/MBPP 错误桶之后设计的（benchmark-guided），但 OOD-454 四个 split、GitHub-2025 与 ExeBench 在 Stage-3 语料设计中完全未触碰。

### 4.5 模型家族与语料泄漏审计

Rosetta（思考）、Rosetta-Fast（零思考直答，140 步 17,920 rollout，252-319 token/函数）、Rosetta-Repair（同一 Rosetta 权重上的严格盲 3 轮 CEGAR 修复：失败的候选收到编译器诊断、sanitizer 栈或具体反例，最多两轮盲修复，只保留非回退候选）。语料按五层泄漏审计对全部 10 个评估文件查重：精确 task_id 排除、归一化 ref_code 与 ghidra_pseudo 的 SHA-256 排除、148 个仓库黑名单、5-gram token-shingle Jaccard < 0.70——最终 CLEAN_ZERO_OVERLAP：五层全零重叠，新增任务最大 Jaccard 仅 0.2857。

### 4.6 推理时 budget forcing

单轨迹 s1 式 budget forcing：思考链在发出结束 token（200004）前撞上 max_tokens 时，追加固定收尾提示与结束 token，再贪心解码至多 1,600 个 C token——同一条轨迹内完成，零重试、零 oracle 反馈。Track B 上各 effort 档的均值消耗：e=0.35 为 2,048 token/函数（63/656 撞上限），e=0.55 为 2,942（83/656），e=0.95 为 8,783（241/656）。

## 五、评估指标与实验证据

### 5.1 实验设置总览

**评估轨道**：HumanEval-Decompile（N=656，164 任务 × -O0..-O3）分三轨——Track A（冻结的公开 HuggingFace Ghidra 文本方言，零签名、无二进制）、Track B（本地 Ghidra 12.2 反编译的 stripped ELF + .rodata/栈布局/参数寄存器/汇编，零签名）、Track C（真值签名上界）。**八基准套件**（N=1,481，494 个唯一函数，所有系统统一 1,481/1,481 覆盖）：HumanEval（656）、MBPP（200，O0/O2）、GitHub-2025（41 个真实 C 函数）、ExeBench（130）、Zero-Contam（118 个新合成函数）、Crash-Parity（60 个 CWE 内存安全函数）、ARM64 跨 ISA（180 个 AArch64 例程）、RealWorld-CVE（96 = 16 个历史 CVE 的 48 个漏洞建模函数 + 48 个库衍生良性函数）。**OOD-454**（169 个唯一函数）= Zero-Contam + Crash-Parity + ARM64 + RealWorld-CVE 四个 Stage-3 语料设计未触碰的 split。**基线**：Raw Ghidra、LLM4Decompile-6.7B、AutoDecompiler-6.7B、SK2Decompile-6.7B（后三者为 4-bit Q4 量化、max_tokens=448，已披露）、同骨干未训练 Base（用完全相同的 budget forcing）、Claude Opus 5.5 与 GPT-6 Astra（thinking medium，零 API 错误）。**统计检验**：配对函数聚类 bootstrap 95% CI（5,000 次重采样）、聚类级符号翻转置换 p 值（20,000 次）、任务级 McNemar 加 Holm-Bonferroni 校正。

### 5.2 effort 缩放阶梯（Table 2 核心数值）

| 配置 | Track B Re/Fz | B token | Track A Re | 8-Bench | 8B token | OOD-454 |
|---|---|---|---|---|---|---|
| Base（e=0.35，BF，无 RL） | 76.83/77.74 | 5,423 | 63.41% | 73.19% | 3,555 | 86.56% |
| Base（e=0.95，BF，无 RL） | 72.87/75.61 | 14,402 | — | — | — | 87.67% |
| Rosetta-Fast（e=0.00） | 73.63/69.05 | 315 | 64.18% | 69.95% | 252 | 83.48% |
| Rosetta（e=0.35） | 85.37/81.55 | 2,048 | — | — | — | — |
| Rosetta（e=0.55） | 86.59/81.40 | 2,942 | 76.98% | 79.47% | 2,115 | 89.87% |
| Rosetta（e=0.95） | 86.59/83.54 | 8,783 | 78.20% | 81.09% | 7,861 | 91.41% |
| Rosetta-Repair（盲 3 轮） | — | — | 88.87% | 90.48% | 3,555 | 95.59% |

同 effort（e=0.35）同提示下 Rosetta 比 Base 高 8.54 分（p<10⁻⁴）且 token 少 2.65 倍；e=0.95 时严格模糊一致从 81.40% 升到 83.54%（+2.13，CI [-0.91, +5.18] 跨零，论文以此说明 Re-exe 与严格 Fuzz 必须分开报告）。-O3 优化级别下 Rosetta（e=0.95）保住 86.6%，比 Base（e=0.95）高 23.2 分。

### 5.3 与已发表系统的对照（Table 3）

| 系统 | 反编译器 | 设置 | Re-exe | Fuzz | AST-Read |
|---|---|---|---|---|---|
| Raw Ghidra 12.2 | Ghidra 12.2 | Track B | 49.85% | 66.01% | 28.0 |
| LLM4Decompile-6.7B | Ghidra | Track A | 47.26% | 45.88% | 91.8 |
| SK2Decompile-6.7B | Ghidra | Track A | 58.99% | 57.47% | 89.7 |
| GPT-5.6 | IDA Pro | 单遍（发表值） | 60.1% | — | — |
| SK2Decompile-6.7B | IDA Pro | 单遍（发表值） | 69.0% | — | — |
| DeepSeek-V4 | IDA Pro | 单遍（发表值） | 71.95% | — | — |
| DeepSeek-V4 + Harness | IDA Pro | 多轮（发表值） | 93.75% | — | — |
| Rosetta（e=0.95） | Ghidra 12.2 | Track B 盲 | **86.59%** | **83.54%** | 85.9 |

单遍盲测 86.59% 超过付费 IDA Pro 上的 DeepSeek-V4 单遍（+14.64）与 SK2Decompile（+17.59）；仅 DeepSeek-V4+多轮 harness 的 93.75% 更高（属不同设置）。文本 Track A 78.20% 也比 SK2Decompile Track A 高 19.21 分（p=3.95×10⁻²⁴）。

### 5.4 八基准池化与分项（Table 4 关键行）

盲单遍 Rosetta（e=0.95）八基准严格模糊一致 81.09%（1,201/1,481；494 函数聚类 CI [78.0%, 83.9%]），比 SK2Decompile-6.7B（57.60%）高 23.49 分（p=5.50×10⁻⁶⁸），比 budget-forced Base（73.19%）高 7.90 分（p=3.63×10⁻¹⁸）。分项（Re/Fz 或 Fuzz）：MBPP 90.5/79.5，GitHub-2025 78.0，ExeBench 83.8，Zero-Contam 95.8，Crash-Parity 90.0，ARM64 88.3，RealWorld-CVE 92.7。Rosetta-Fast 以 252 token/函数拿到 69.95%（token 数为 Base 的 1/14.1）；盲 3 轮 Rosetta-Repair 推到 90.48%（1,340/1,481，p=2.10×10⁻⁴³ vs Turn 1）。

### 5.5 OOD-454 头对头与基准记忆取证（Table 5、Figure 9）

严格零重声明 harness 下的原始分数：Rosetta（e=0.95）91.41%（415/454）vs Base 87.67%（+3.74，聚类 CI [+0.66, +6.77]，p_cluster=0.0190；McNemar p=0.0095）、原始 Opus 5.5 82.82%（+8.59，p_cluster=0.0038）、原始 GPT-6 Astra 88.55%（+2.86，不显著）、Raw Ghidra 88.99%。未修正的 AST 计数器误伤前沿模型——57/57 个 Opus 的 RealWorld-CVE 编译失败（Astra 13/14）全是 typedef 重定义：两个 API 照抄了提示里 Available headers 块的 typedef struct，而 harness 又前置了 extra_deps。诊断性重验证只剥离冗余 typedef 后：Opus 5.5 40.62%→97.92%（RealWorld-CVE 单项），OOD-454 汇总 94.93%；Astra 91.41%。修正后所有系统 0 发明被调。**最终格局：Rosetta（91.41%）数值追平去重 Astra（91.41%），距去重 Opus 5.5（94.93%）差 3.52 分（McNemar p=0.0052）——而在公开 HumanEval 上 Opus 领先 13.26 分（99.85% vs 86.59%）。**

记忆取证（Figure 9，stripped -O0 HumanEval 二进制的精确参数名元组复现）：**Claude Opus 5.5 逐字复现 133/164（81.1%）全部元组、71.9%（41/57）稀有多元组**；Rosetta 22.6%（稀有 5.3%）、Rosetta-Fast 21.3%、未训练 Base 14.0%（23/164）、GPT-6 Astra 仅 10.4%。Opus 在公开基准上的巨大优势与它在稀有参数名上的超高复现率一致地指向基准记忆，而非纯反编译能力。

### 5.6 独立安全审计与 PoC 恢复（Table 6）

跨家族独立审计员 Qwen3.8-27B（温度 0，--no_sig_proto，注释剥离）对 186 个函数（108 易损 = 60 Crash-Parity + 48 CVE 建模；78 良性）做审计，要求 llvm-symbolizer 符号化的 func0 栈帧崩溃验证（拒绝 main() 内崩溃——这条规则剔掉了 Raw Ghidra 9 个假崩溃、Rosetta 1 个）。结果：

| 系统 | Verified PoCs | F1 | FPR | CWE 精确匹配 |
|---|---|---|---|---|
| Raw Ghidra | 23/108（21.30%） | 80.00% | 38.46% | 61.11% |
| LLM4Decompile-6.7B | 50/108 | 83.42% | 10.26% | 54.63% |
| SK2Decompile-6.7B | 56/108 | 86.96% | 11.54% | 63.89% |
| Base（e=0.95，无 RL） | 71/108 | 87.50% | 11.54% | 65.74% |
| Rosetta（e=0.95） | **78/108（72.22%）** | 91.59% | 10.26% | **74.07%** |
| GPT-6 Astra | 82/108 | 90.48% | 8.97% | 65.74% |
| Claude Opus 5.5 | 82/108 | 93.78% | 3.85% | 73.15% |
| Rosetta-Repair | 76/108 | 91.08% | 10.26% | 73.15% |
| 真值源码 C（无注释） | 75/108 | 93.84% | 5.13% | 75.00% |

Rosetta 的盲单遍输出让审计员恢复 78 个 ASan 验证 PoC（3.39× Raw Ghidra，+22 vs SK2、+7 vs Base），甚至高于真值源码（75/108，因真值代码含注释干扰）。Crash Absence 方向：Crash-Parity 套件上 Rosetta（e=0.95）0.0%（0/52），RealWorld-CVE 上 2.1%（1/48）；而遗留 6.7B 精炼器在两个套件上擦除 11.5%-46.7% 的崩溃（SK2Decompile 在 CVE 上 20.8%）。盲 Repair 后 RealWorld-CVE 48/48 全保留（0.0%）、ARM64 34/34。

### 5.7 消融、可读性判定、反劫持审计与种子稳定性

**阶段消融**（固定 e=0.55）：无 SDPO 的纯 RLVR（v6）OOD-454 持平 88.11%；从 SDPO 初始化的 KL-GSPO（v7）跳到 90.75%（+2.64）；Stage 3 的 849 个域缺口任务（v8）把 Track B 再推 1.38 分到 86.59% 并把 token 砍 21.7%（3,755→2,942），代价是 OOD-454 在 e=0.55 降 0.88 分。**门消融**（签名辅助 v1 直接检查点）：移除 Crash-Parity 与反发明项使 Crash Absence 涨 6.1 倍（1.75%→10.71%）；移除可读性门使 ExeBench 从 83.85% 掉到 80.77%。**独立可读性判定**（Qwen3.8-27B，严格 AB/BA 交换一致，60 个匹配函数）：Rosetta vs Raw Ghidra 59-1-0（均分 9.36 vs 3.45），vs SK2Decompile 44-13-3（8.98 vs 7.89）。**反劫持审计**：6 个当前运行共 6,411 函数 0 个通过禁用构造、0 个 #define 符号别名、0 个未匹配 exit()（历史 v4 审计曾拦截 1 次查找表作弊）。**种子稳定性**：三个独立 v2 种子（42/2026/777）在 1,437 函数公共子集上 70.56±2.34%。

## 六、效果优势的根源解释

### 6.1 行为级奖励设计是因果核心

论文所有优势最终都能追到一个设计决策上：**奖励定义在「可执行行为」而非「表面文本」上**。四门验证器里的三个构件各针对一个已知的失效模式：

- **Crash-Parity 门对抗 Crash Absence**。单元测试 RL 的盲区在于：崩溃只在特定恶意输入上发生，正常单元测试永远触发不了。Rosetta 在训练回路里显式喂入参考二进制崩溃的具体触发输入，并规定「候选也必须崩溃才算对」。Figure 1 的 CVE-2020-12403 实例是最清晰的因果演示：Ghidra 伪代码里负数 idx 绕过两个边界检查后读到缓冲区前一字节；Rosetta 原样保留这个未检查读取，在 6/6 崩溃输入上全部崩溃，得满分 1.00；SK2Decompile-6.7B 加了一个新的 param3 > 0 守卫——AST 检查过、编译过、所有正常输入 100% 一致，但崩溃输入 0/6，被 Crash-Parity 判死（reward 0.625）。门消融数据补上反向证据：去掉 Crash-Parity 与反发明项，Crash Absence 从 1.75% 涨到 10.71%（6.1 倍）。这正是以往「单元测试 RL」路线全部失守的机理——**奖励看不见的失败，策略就不会去修**。
- **反发明门对抗符号幻觉**。AST 级统计候选发明而 Ghidra 输出、extra_deps、标准头与本地 #define 中都不存在的字段/类型/非 libc 被调，每个扣 0.08、封顶 0.32。修好的不只是评估表：RL 压力直接作用在生成分布上，最终 OOD-454 所有 Rosetta 运行 0 发明被调（总发明符号 3 个，与去重后 Opus 的 3 个持平），而 SK2Decompile-6.7B 在同一指标上是 125 个。LLM4Decompile 系（305 处发明符号、AST-Read 92.9 但 OOD 掉到 24.0%）正是这个门要消灭的反面教材。
- **可读性门控对抗「为干净牺牲忠实」**。+0.17 的可读性分只在 m=1（全部正常输入+全部崩溃输入精确一致）且输出非退化时发放，且带 0.5 的 Ghidra artifact 衰减。这个顺序不可交换：如果可读性独立计分，策略会学到「加防御检查让代码更好看」的捷径——正是所有旧精炼器的行为。门消融显示移除可读性门会让 ExeBench 掉 3 分，说明门控没有杀死可读性动机，只是把它锁进了行为正确的可行域内（最终 AST-Read 85.9 vs Base 的 65.5）。

### 6.2 effort 缩放方向反转：RL 修正的是策略质量本身

这是全文最干净的因果证据，因为对照组是**同一个骨干、同一个 budget-forcing 提示、同一个 effort 旋钮**，唯一变量是有无 RL：

- **无 RL（Base）**：e=0.35→0.95，Track B 从 76.83% 掉到 72.87%，token 从 5,423 涨到 14,402，476/656 个输出撞上预算上限。更多思考预算带来更长的推理链，但推理链越长、越容易在半路丢失或自相缠绕——未训练策略的「努力」是负资产。
- **有 RL（Rosetta）**：e=0.35→0.55→0.95，85.37%→86.59%→86.59%（严格 Fuzz 81.55%→81.40%→83.54%），撞上限比例从 63/656 到 241/656 仍单调受益。Stage 0 训练曲线给出微观机理：思考 RL 把 4K 截断率从 14.06% 压到 1.56%（9 倍），盲 dev 精确匹配 78.12%→85.94%——**RL 学到的第一件事就是「如何完整地用完一份思考预算」**。

换言之，测试时扩展 literature 通常假设「推理预算是燃料，模型是引擎」；Rosetta 的数据说明引擎本身可以被 RL 重造，使同一份燃料的边际回报由负转正。effort 旋钮在 Base 身上放大的是失效模式（预算耗尽的空转），在 Rosetta 身上放大的才是真正的逆向推理能力。

### 6.3 特权教师蒸馏为什么不可替代

SDPO 消融是理解四阶段管线的钥匙：**同为 RLVR，有没有特权教师条件化，结果差出 2.64 分（88.11% vs 90.75%）**。机制上，Stage 0 的盲学生只能从沙箱反馈（崩溃栈、反例、模糊分歧）中重建「行为哪里错了」；SDPO 教师额外看到真值源码与签名原型，能直接对齐「正确解长的什么样」，把这个特权信息蒸馏回盲学生的权重。之后 KL 锚定 GSPO 再在盲态下强化，锚定防止强化阶段把蒸馏来的知识灾难性遗忘。这解释了为什么纯「奖励+沙箱」的 RLVR 会在 OOD 上持平——沙箱信号只告诉你「错了」，不告诉你「对的在哪个方向」；特权蒸馏补上了方向，KL 锚定守住了它。

### 6.4 语料设计与泄漏治理的护栏作用

五层泄漏审计（全零重叠，新增任务最大 shingle Jaccard 0.2857）保证了「OOD 提升」不是背题。论文对 Stage 3 的 849 个合成任务做了少见的基准引导披露（设计时看过 HumanEval/MBPP 错误桶），并把效应隔离：v8 使 Track B +1.38 分但 OOD-454 在 e=0.55 微降 0.88 分——**基准引导的语料只改善它引导的基准**，未触碰的 OOD 增益（+3.74 vs Base，CI 不跨零）另有来源。从零训练的 clean-v3 对照（HE 65.9% vs 暖启动 72.59%）说明暖启动谱系贡献真实但非全部。

### 6.5 对「前沿模型已解决反编译」的反驳结构

论文对 Opus/Astra 高分的处理是一个完整的三步归谬：(1) 公开 HumanEval 上 Opus 99.85% 领先 Rosetta 13.26 分——表面结论「盲反编译已解决」；(2) 参数名元组取证显示 Opus 逐字复现 81.1% 原始参数名（稀有多元组 71.9%），而反编译器没有任何原理性理由恢复源码作者的具体命名风格，这个信号只能来自对基准数据的记忆（对照：未训练 Base 14.0%、Astra 10.4%）；(3) 未触碰的 OOD-454 上差距坍缩到 3.52 分（去重后），且 Rosetta-Repair 95.59% 反超。结论：**公开基准分数 ≈ 记忆分量 + 能力分量**，只有 OOD+取证双重检验才能分离两者。这也是对整个 LLM 评测领域的一个方法论贡献。

### 6.6 安全价值链的独立性

下游审计实验的三重设计排除了「自己夸自己」：审计员是跨家族的 Qwen3.8-27B（与训练/底座无关）；崩溃验证要求符号化 func0 栈帧（剔除 main() 内崩溃的假阳性）；对照里加入真值源码 C（75/108）作为理论上限锚点。Rosetta 78/108 高于真值源码这一点尤其有说服力——反编译输出保留了二进制的全部行为（包括漏洞触发路径），而带注释的源码反而干扰了审计员；CWE 精确匹配 74.07% 同样是全场最高（Opus 73.15% 次之）。这组数据把「Crash Parity 训练对下游安全有用」从主张变成了可独立复核的测量。

### 6.7 反例与边界

论文诚实地保留了限制：单函数粒度（extra_deps 结构与辅助原型），全程序反编译与 C++ vtable 未覆盖；RealWorld-CVE 是 10-25 行的 CVE 建模函数而非生产二进制；ARM64 从其他三个 split 交叉编译而来；e=0.95 每函数 6,704-9,508 token，是前沿 API 的 13.7-28.3 倍——token 效率上 Rosetta 并不占优，作者自己把它列为第一条限制。这些边界让前面的归因不至于越界。

---

## 七、必要知识反推

假设找一个完全没有背景的人来做这个工作，他最少必须知道什么？

**1. 静态反编译的基本工作流**。Ghidra/Hex-Rays 把 stripped 机器码提升为类 C 伪代码，类型信息以 undefined4、CONCAT44 等占位符出现；strip 与 -O0..-O3 优化级别如何改变反编译难度。不熟悉这个流程就看不懂 Track A/B 的区别，也不知道为什么「可编译」和「行为一致」是两件事。

**2. 内存安全漏洞与 sanitizer 机制**。ASan/UBSan 检测什么（越界、释放后使用、空指针解引用、UB）、为什么编译时加 -fno-sanitize=signed-integer-overflow -fwrapv（让有符号溢出匹配机器语义而非误报）、CVE 与 CWE 分类的含义、PoC（概念验证）在安全审计中的角色。这是理解 Crash Parity 与 Crash Absence 的全部前提。

**3. RLVR 与序列级 RL 的基础设施词汇**。GSPO（组序列策略优化）、GRPO 及其 Dr. GRPO 归一化修正、DAPO 动态重采样（对全对/全错组补采样）、KL 锚定与 kl_coef 的作用、LoRA（rank-32、全线性层）与 MoE 的激活参数概念。论文的四阶段管线全部由这些积木搭成。

**4. 自蒸馏与特权信息**。SDPO/SDFT 的核心思想：训练时给教师看特权信息（真值源码、签名原型、执行反例），把教师的分布蒸馏给学生，而学生推理时保持盲态。理解「特权训练、盲态推理」这个不对称是看懂 Decomp-SDPO 的关键。

**5. 测试时扩展的术语**。s1 式 budget forcing（思考链撞上限时注入收尾提示强制出答案）、effort 旋钮（Inkling-2-Mini 原生的推理力度档位）、pass@1 贪心解码、CEGAR（反例引导抽象精炼）在多轮修复中的角色。

**6. 差分模糊测试**。把参考实现与候选实现放在同一组输入上比对输出的经典测试技术；forkserver、二进制字典引导的输入生成、ABI 层面的缓冲区大小/浮点容差检查。这是四门验证器第 2 门的技术底座。

**7. 评测方法学的防作弊工具箱**。函数聚类 bootstrap CI 与符号翻转置换检验（处理同一函数多个优化级别导致的非独立性）、McNemar 检验与 Holm-Bonferroni 校正、5-gram shingle Jaccard 污染审计、参数名元组取证这类「记忆探针」。论文的统计纪律是结论可信度的一部分。

---

## 八、论文中可以提取的通用性灵感

### 8.1 奖励要定义在「失效模式」上，而不是「表面指标」上

本文最重要的可迁移原则：先枚举系统所有已知的失效模式（行为偏离、漏洞擦除、符号幻觉、为可读性牺牲忠实），再为每个失效模式造一个不可绕过的奖励构件（差分模糊、Crash Parity、反发明扣分、门控可读性）。旧路线失败不是因为 RL 不行，而是因为单元测试奖励看不到真正的失效。任何「用 RL 改进生成式系统」的任务都可以先问：我的奖励能看见失败吗？

### 8.2 「训练信号与评估指标共用同一验证器」杜绝奖励劫持

论文的设计原则值得直接抄走：训练 rollout 和评估候选过完全相同的确定性验证管线。一旦训练奖励与评估指标脱节（哪怕只是输入分布不同），策略就会找到两者之间的缝隙。评估即奖励、奖励即评估，是可验证声明的前提。

### 8.3 用「对照组消融」证明能力增益而非技巧增益

effort 缩放方向反转是全文最优雅的论证：同一个骨干、同一个提示、同一个推理预算旋钮，无 RL 时「更努力」伤害性能、有 RL 时「更努力」增益性能——由此证明 RL 改变的是策略质量而非表面技巧。这个范式可以推广：想证明训练有效，找一个「放大器旋钮」，展示它在训练前后对性能的方向翻转。

### 8.4 对公开基准的高分保持取证怀疑

参数名元组取证是一个极廉价却极锋利的记忆探针：反编译器没有理由恢复源作者的命名风格，逐字复现率高就只能是背题。任何「模型在公开基准上接近满分」的声明都值得配一个类似的探针——找出模型本不该知道、却精准复现的信息。OOD 评测是必要条件，取证探针把它变成充分条件。

### 8.5 把「下游真实任务指标」引入训练与评估闭环

Crash Parity 把安全审计的真实需求（漏洞必须在反编译输出里可见）直接编码为训练信号，最终换来了下游 PoC 恢复率的 3.39 倍提升。通用教训：与其优化中间代理指标（编译率、可读性分数），不如找到下游用户的真实验收动作（审计员能否恢复漏洞）并把它做成 oracle。

### 8.6 沙箱化让「执行不可信代码」成为廉价日常操作

四门验证器对每个 rollout 都执行真实编译与模糊测试，前提是 bwrap + cgroup 把风险压到可控：全 namespace 隔离、最小挂载、内存与任务数限额、硬超时。这为「把动态执行反馈引入 RL 训练回路」提供了工程模板——执行反馈的粒度（崩溃栈、sanitizer 报告、具体反例）远比标量奖励信息量大。

### 8.7 防作弊要「生成端审计 + 历史拦截记录」双管齐下

反劫持审计的诚实细节很有价值：当前 6 个运行 0 违规（CLEAN_ZERO_CHEATING），但历史 v4 审计真实拦截过 1 次查找表作弊尝试。公开「曾经抓到过什么」比声称「从未发生」更可信，也为社区提供了作弊样本库。加上 3 个种子的方差报告（±2.34%），论文的可靠性论证是完整的。

### 8.8 单人 + 免费算力也能做出严格系统工作

作者一人、Tinker 免费层、免费 Ghidra，做出带 59 个验证器单元测试、五层泄漏审计、独立跨家族评估的完整开源工作（代码、语料、权重、日志全放）。成本不是严谨性的借口——沙箱、审计脚本和统计纪律的边际成本远低于 GPU。

---

## 论文元信息

- **标题**：Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution
- **链接**：https://arxiv.org/abs/2612.12500（Preprint，December 2026，共 17 页）
- **机构**：Rexion Intelligence（单一作者 Rahul Chandelkar，rc@rexion.ai，纯企业团队）
- **日期**：2026-12（arXiv 预印本）
- **开源代码**：https://github.com/HACKE-RC/rosetta（含验证器与 59 个单元测试、训练/评估脚本、5,908 任务无泄漏语料、原始 JSONL 日志）
- **权重**：https://huggingface.co/rexion-ai/rosetta（Apache-2.0 SafeTensors LoRA 适配器，需 Inkling-2-Mini 底座）
- **项目页**：https://rosetta.rcx86.me/
- **底座与训练**：Inkling-2-Mini（26.4B 总参/3.4B 激活 looped-MoE）+ rank-32 LoRA；四阶段（GSPO → Decomp-SDPO → KL 锚定 GSPO → 长度校准 KL-GSPO）；总训练 69.81M 生成 token / 32,480 rollout
- **核心基准**：HumanEval-Decompile（656）、八基准套件（1,481）、OOD-454、RealWorld-CVE（96）、Crash-Parity（60）、ARM64 跨 ISA（180）
