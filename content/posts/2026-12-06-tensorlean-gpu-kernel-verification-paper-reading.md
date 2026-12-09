---
title: "TensorLean：生产级 GPU Kernel 的形式化验证 精读"
date: 2026-12-06
draft: false
tags: ["论文精读", "形式化验证", "GPU", "AI Infra", "Coding", "AI趋势"]
categories: ["paper-reading"]
summary: "GPU kernel 是现代 AI 的计算核心，但 FlashAttention、DeepGEMM、Liger 等生产级 kernel 库此前从未被形式化验证——动态调度、warp 专用化与低精度浮点正是验证工具最难处理的部分。论文提出 TensorLean：在 Lean 4 中机械化 PTX 语义与弱内存模型，构建符号 happens-before 图，先证数据竞争自由与终止性，再用 push/pull 符号执行证明容差内函数正确性。对 143 个生产 kernel 的 2,078 个编译实例，它支持 99.5%、证明 1,180 个正确，发现 66 个未知 bug。本精读梳理验证路线谱系、拆解证明组件，并经外部检索交叉验证其优势根源。"
---

# TensorLean：生产级 GPU Kernel 的形式化验证 精读

> **论文链接**：[TensorLean: Formal Verification of Production GPU Kernels（arXiv:2612.05654）](https://arxiv.org/abs/2612.05654)
> **代码仓库**：[TensorLean/TensorLean](https://github.com/TensorLean/TensorLean)（Lean 4 形式化 PTX 语义与机器可检验证明）
> **发表时间**：2026年12月（arXiv 2026-12-03 提交，cs.PL 分类）
> **机构**：Columbia University（Wei Qiang、Ganxiang Yang、Yi Rong，前两人同等贡献）+ Columbia University and CertiK（Ronghui Gu）。这是高校与区块链安全企业 CertiK 的合作成果，Ronghui Gu 双署名——他主导的 CertiKOS 认证操作系统系列（OSDI 16）是本文证明架构的直接思想前身。
> **领域标签**：形式化验证 / 编程语言（cs.PL）/ GPU 系统与 AI Infra

## 一、论文背景

### 1.1 GPU kernel：AI 算力的最底层执行者

现代大模型的每一次训练和推理，最终都要落到 GPU 上执行的成千上万个 kernel（内核函数）上。所谓 kernel，就是实现矩阵乘法、注意力等张量算子的高度优化的 GPU 程序。为了让算力榨干，生产级 kernel 会叠加大量硬件感知优化：动态调度（根据运行时 shape 把任务切块分给不同 SM）、warp 专用化（把一个线程块拆成生产者和消费者两组线程流水作业）、软件流水（用 TMA 异步拷贝与计算重叠）、低精度浮点（FP8/BF16 量化）。这些优化让 kernel 快起来，也让它变得极其难写对。

### 1.2 bug 已经真实咬过人

论文开篇就列举了几个真实案例：Anthropic 在 2025 年 9 月发布过一篇[事后分析](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues)，披露三个间歇性 bug 扰乱了 Claude 的线上响应；OpenAI 2024 年也有类似事故报告。更隐蔽的一类是框架底层算子 bug——论文引用了一个 PyTorch softmax 长期悄悄劣化训练稳定性的案例（arXiv:2610.31642），以及大量社区报告：FlashAttention 仓库里至今挂着[数值稳定性讨论](https://github.com/Dao-AILab/flash-attention/issues/16)、[训练变 NaN 的报告](https://github.com/Dao-AILab/flash-attention/issues/41)。论文自己在评估中抓到的 FlashAttention-3 KV 缓存静默污染 bug（GitHub issue #3014）就是典型：一个越界写把别的注意力头的键悄悄覆盖，后续所有注意力结果全错，且没有任何报错。这类『静默数据损坏』在大规模训练中的危害已被系统研究证实（[arXiv:2605.04213](https://arxiv.org/html/2605.04213v1)）。

### 1.3 形式化验证是什么，为什么一直进不了这个领域

形式化验证是程序验证里的『重武器』：给定一个数学规约，用定理证明器或 SMT 求解器证明程序在**所有**输入、所有调度下都满足规约——不是测了十万组数据没出错，而是数学意义上的『不可能出错』。但这个武器从未打到生产级 GPU kernel 上。论文总结了四道坎：

1. **规约爆炸**：一个生产 kernel 模板会特化出数千个编译实例（不同架构、数据类型、tile 大小、可选特性组合），每个实例的 PTX 指令、内存布局都不同。逐实例手写规约是人力不可承受的。
2. **调度依赖的同步**：异步流水和 warp 专用化让线程间的同步顺序依赖于运行时刻，任何一条线程的最终结果都取决于与其他线程的交错，交错数组合爆炸。
3. **浮点舍入累积**：kernel 在低精度浮点下运行，数千条指令的舍入误差层层累积，而某些指令（如 ex2.approx）连精确表达式都没有、只承诺一个误差界。
4. **状态爆炸**：动态调度和分块让循环边界依赖输入 shape 和 launch 配置，符号化的循环边界让暴力展开彻底不可行。

此前的工具各啃一角：只查并发的（GPUVerify、FaialAA）、只在固定 shape 下查等价的（VOLTA）、只在源码层查的（GPUVerify 接受 CUDA C++ 而非编译产物）。生产级验证长期是空白。

## 二、论文定位与关联工作

### 2.1 六条研究谱系中的位置

**谱系一：GPU 并发性质静态验证。** 这条线最经典。GPUVerify（[OOPSLA 2012](https://dl.acm.org/doi/10.1145/2384616.2384625)）把 GPU kernel 转成顺序程序再用 SMT 查数据竞争和 barrier 分歧，但它只接受同步的 CUDA C++/OpenCL 源码。FaialAA（[OOPSLA 2024](https://dl.acm.org/doi/10.1145/3689797)）把数据竞争静态分析做到了可靠且部分完备，仍限于源码层同步程序。WEFT（[PLDI 2015](https://dl.acm.org/doi/10.1145/2737924.2737962)）首次验证生产者-消费者同步，但只支持远古的 sm_30 PTX。同组前作 TensorRace（[arXiv:2612.03145](https://arxiv.org/html/2612.03145v1)）在 TVM TIR 上对符号 shape 验证数据竞争自由，但只覆盖这一条性质。**与本文的区别**：这些工具都不验证函数正确性，也不碰浮点。

**谱系二：kernel 等价性检查。** VOLTA（[arXiv:2511.12638](https://arxiv.org/abs/2511.12638)，OOPSLA 2026）是首个 ML GPU kernel 等价检查器，直接在 Ampere PTX 上比对优化 kernel 与参考实现，但要求具体 shape 和 launch，把浮点当精确实数。SentryWard（[arXiv:2611.33817](https://arxiv.org/abs/2611.33817)）验证 warp 专用化 Blackwell kernel 的同步与内存安全，同样绑定具体 launch 配置。**与本文的区别**：等价检查器每次只证明一个具体 launch，其他 batch size、序列长度都未被验证，且无法捕捉舍入误差类 bug。

**谱系三：Lean 证明路线。** 同期工作 TxVerify（[mlc-ai/tx-verify](https://github.com/mlc-ai/tx-verify)）也在 Lean 4 中形式化 PTX 验证 kernel 实例，但它把浮点指令当精确实值函数，每个实例需要 9.9 万至 53.2 万行 Lean（13 个 kernel 共 144 万行），且依赖未经验证的 per-kernel 假设——论文发现其把 tcgen05.ld 当作无需等待即完成的假设是错的，导致它把 FlashAttention-4 中真实存在的 TMEM 数据竞争『证明』为无竞争。另有 Koska 等人的 [Formalizing PTX in Lean](https://arxiv.org/html/2611.04447v1)（arXiv:2611.04447）做了 PTX 语义形式化的早期探索。**与本文的区别**：TensorLean 用自动化（SMT+不变量推断）替代逐实例交互式证明，且所有定理的前提都经 Lean 检验。

**谱系四：DSL 构造正确性。** Descend、cuTile-rs 用 Rust 式所有权类型防数据竞争，KUIPER、Exo-GPU 保证调度等价，但都假设精确实数且信任未验证的后端编译器。**与本文的区别**：TensorLean 直接验证编译后 PTX，不要求迁移语言，能同时抓住源码 bug 和编译器 bug。

**谱系五：动态 bug 检测。** NVIDIA CUDA Sanitizer、iGUARD、HiRace、SuperCollider 做运行时竞争检测，cuFuzz、Simulee 做模糊测试。它们没有规约概念，只能查通用运行时不变量，且只看到具体执行路径。**与本文的区别**：TensorLean 能证明『不存在 bug』而不只是『没观察到 bug』。

**谱系六：Lean/Coq 系统验证传统。** 第一作者的 CertiKOS（[OSDI 2016](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/gu)）与 CCAL（[PLDI 2018](https://www.cs.columbia.edu/~rgu/publications/pldi18-gu.pdf)）确立了『分层证明+push/pull 所有权转移』的并发内核验证方法，Iris（[iris-project.org](https://iris-project.org/)）与 Aeneas（[github](https://github.com/AeneasVerif/aeneas)）代表并发分离逻辑与 Rust 到 Lean 提取两条 sibling 路线。TensorLean 是这条『高保障系统验证』传统第一次成建制地打进 AI 基础设施。

### 2.2 定位对比表

| 维度 | 既有路线的典型做法 | TensorLean 的突破 |
|---|---|---|
| 验证对象 | CUDA/OpenCL 源码（GPUVerify/FaialAA）或单架构 PTX（VOLTA/SentryWard） | 编译后 PTX，横跨 Ampere/Hopper/Blackwell（sm_80/90a/100a/120） |
| 验证性质 | 只查数据竞争/终止，或只查固定 shape 等价 | 数据竞争自由+终止性+容差内函数正确性，四性质一次证明 |
| shape 与 launch | 符号（但仅并发性质）或具体 | 全符号：一次运行覆盖所有合法输入、shape、launch、调度 |
| 浮点 | 不建模或当精确实数 | 按指令归纳舍入误差界，对照用户容差（allclose 等） |
| 生产覆盖 | 微基准或小型 kernel 集 | 三个生产库全部 143 个 kernel、2,078 个编译实例 |
| 源语言 | 各自限定 | CUDA C++/CUTLASS/CuTe DSL/Triton 一视同仁（都编译成 PTX） |

**定位结论**：TensorLean 是『并发验证』『等价检查』『交互式定理证明』三条线的汇流点——它第一次把前三条线各自缺的那块拼图（符号 shape、浮点容差、异步指令、生产规模）放在同一个证明框架里，并且明确站到了 TxVerify 这条『重假设轻自动化』路线的对立面。

## 三、问题定义

### 3.1 从具体场景到抽象问题

具体场景：开发者写了一个 GPU kernel（源码可能是 CUDA C++、CUTLASS 或 Triton），它声称实现某个张量算子（比如『把新 key 做 RoPE 旋转后追加进 KV 缓存』）。编译器把它变成 PTX。问题是：**编译产物在任意输入、任意 shape、任意 launch 配置、任意线程交错下，行为都符合声明吗？**

TensorLean 的核心洞察是一个外延性（extensionality）观察：kernel 的正确性只约束『执行前内存』和『执行后内存』两端，与中间怎么算无关。这带来一个关键解耦——

> **kernel 正确性 ≈ 张量层计算（所有实例共享） ⊕ 内存布局（每实例一份） ⊕ 浮点容差（每实例一份）**

这个类比就像深度学习里把模型定义和数据加载解耦：模型定义只写一次，DataLoader 按需实例化。论文发现生产 kernel 库本来就是这么组织的（一个模板特化出数百实例），所以规约也可以顺着这个结构分层复用。

### 3.2 形式化定义

给定编译后的 PTX 程序 kernel、张量层规约（requires 前置条件、spec_math 数学计算、spec_mut 原地更新、spec_layout 内存布局、spec_tol 浮点容差五部分），要证明的顶层目标是如下 Hoare 三元组：

```
{ requires 成立 ∧ 内存按 spec_layout 装载了 input 和 state }
kernel
{ 输出与 state' 在容差 ε 内等于 spec_math/spec_mut 的值
  ∧ 所有其他地址不变 }
```

其中 quantifier 是『对所有合法 input、state、launch』。注意这个目标还隐含内存安全：写到界外的、漏写输出的、读越界输入的都要排除（论文用 writes_in_outputs、outputs_covered、reads_from_inputs 三个引理显式表达）。

### 3.3 四个必须同时成立的性质

1. **数据竞争自由**：任意两个访问同一字节的操作（至少一个是写），happens-before 关系必须约束其一。这是把并发执行归约为顺序执行的前提。
2. **终止性**：每个线程退出、每个循环结束、每个 barrier 等待返回。挂死的 kernel 永远到不了终态，任何后置条件都空洞成立。
3. **函数正确性**：在实数语义下，最终内存与规约的数学函数逐元素相等。
4. **浮点容差**：真实浮点结果与实数结果的偏差在用户容差（如 allclose(rtol=1e-3, atol=1e-3)）内。

这个抽象的精妙之处在于：它不要求『浮点结果精确等于实数』——那是不可能的，也是不必要的。『在声明容差内』就是生产 kernel 的真实正确标准（PyTorch 用户本来就接受 allclose 语义），TensorLean 把验证目标对齐到了工业界的真实契约上。

## 四、问题解法

整体流水线是：张量层规约自动下沉为 PTX 层 Hoare 三元组 → 构建 PTX 操作语义与符号 happens-before 图 → 证数据竞争自由与终止性（把并发归约为顺序）→ push/pull 符号执行算出最终内存 → 对照规约证明函数正确性 → 归纳推断舍入误差界对照容差。下面按组件拆解。

### 4.1 组件一：Lean 4 机械化的 PTX 语义与弱内存模型

**类比**：这相当于给 GPU 汇编写了一本『可以机器审稿的教科书』——每条指令的每一步效果都有数学定义，任何争议都可以让证明器裁决。

**做法**：论文按 PTX ISA 9.5 手册形式化了 108 个指令族的小步操作语义，覆盖 Ampere/Hopper/Blackwell 三代架构：整数、位级、浮点运算，warp 集合操作，以及 cp.async、TMA、wgmma、tcgen05 这些异步引擎。机器状态 mem 持有每线程寄存器、全局/参数内存、共享/张量内存、barrier 状态和一个 inflight 队列。执行以『线程走一步或异步引擎完成一个就绪操作』的方式交错推进。同时在 Lean 中形式化了 PTX 弱内存模型（扩展 Lustig 等人 ASPLOS 2019 的形式化，加入 cluster 作用域、mbarrier 与异步引擎内存路径）。这一层是整个验证的地基：80.7K 行实现代码里，语义与可靠性证明占了 30.8K 行 Lean。

### 4.2 组件二：符号 happens-before 图与七条良构条件

**类比**：happens-before 图就像给所有线程的所有操作画一张『谁必须先于谁』的依赖图。如果把每个操作看成部门流程里的一个步骤，程序顺序是组内流程，barrier 的 arrive/wait 是跨组的交接签字。只要签字链没有环，整个流程就一定不会乱序。

**做法**：把 CTA 内走相同控制流路径的线程分成组（如生产者 tid==0 与消费者 tid≥128）。每个操作执行是节点 op@⟨cta,tid,iters⟩，cta/tid/迭代向量全是符号变量——一张图覆盖所有 launch。边有两类：组内程序顺序 po；跨组同步边 hb_sync。

关键技术难点是 barrier 会被循环反复重用：mbarrier 只有相位奇偶性，PTX 指令只命名对象不命名『这是第几轮』。TensorLean 的解法是**occurrence 闭式计数**——静态统计每个操作在该同步对象上先于它的操作数：mbarrier 到达的相位是 ⌊先前到达数/每相位到达数⌋；TMA 完成相位按先前交付字节数除以期望字节计；wgmma 按提交组序号计。循环内用 §5.1 的循环不变量把计数表达成迭代变量 n 的闭式（p 阶流水线时为 ⌊n/p⌋ 结构），不展开循环。

**七条良构条件**保证这套计数可靠（UNIFORM 同步指令的守卫与循环次数 CTA 统一；PARITY 等待最多测一相位之遥；EXACT-ARRIVALS/EXACT-BYTES 每相位贡献恰好；IN-ORDER 相位间有序；NOTLAPPED 等待不被套圈；INIT 初始化恰一次）。论文在 Lean 中以执行步归纳证明了图可靠性（Theorem 1）。

### 4.3 组件三：数据竞争自由 + 终止性

有了可靠的图，竞争检测就是：对每个无序写-读/写-写对，用 SMT 证明所有符号 CTA、线程、迭代下地址不相交。接着用弱内存归约定理（Theorem 2）证明：数据竞争自由的 kernel 在弱内存硬件上的任何执行，都等价于一个顺序一致执行——从此只需在操作语义上推理。

终止性用两招消解无穷执行：每个循环推断 ranking 函数（tile 循环自动得闭式 `max(0, ⌈(B−i_n)/s⌉)`，非 tile 循环要用户给），每个 barrier 等待检查 FED（贡献组必有其来源边）与 NOCYCLE（图无环）。NOCYCLE 的检查很巧妙：给节点定义排序函数 `ranknode = M·rankloop + offset(op)`，证明每条 po/hb_sync 边都严格降值——符号化证明无环且不展开（Theorem 3：公平调度下全终止）。原文称 Theorems 1+3 合起来建立了 WEFT 意义的良同步，并推广到符号 launch 与循环界。

### 4.4 组件四：push/pull 符号执行与函数正确性

**类比**：数据竞争自由给了内存所有权纪律——两次同步之间，没有别人能碰你的内存格。这像分布式系统里租约（lease）：租期内独占写，到期通过同步边『过户』。

**做法**：每个线程组维护独立的符号内存视图，组内顺序执行并记录事件日志；在同步边，释放方 push 发布自己累积的写，获取方 pull 导入外部写。组间无环时按 hb 顺序依次执行各组；组间在循环内互等（如 append_kv 的生产者-消费者）无法单边跑完时，先在单个符号迭代上交换逐迭代事件解耦循环体，再把 N 次迭代折叠成一个闭式上下文不变量（如消费者循环的不变量 `∀j<N, k_cache[j] = rope(k[j])`），循环整体作为单节点参与组合。论文用 rely-guarantee 接口统一 push/pull，并在 Lean 里证明组合可靠性（Theorem 4）。

最后把字节级内存更新解回张量坐标：用 spec_layout 解方程把符号地址映回 (r,c)；取每地址在 hb 下的最后一个写；证明其值等于规约张量元素。面对编译器展开+蝶形 shuffle 破坏语法对齐的归约式，用 e-graph 反统一（egglog 饱和等价类，抽出带 t⊕□ 通项的公共模板）把展开叶子折叠回符号规约，再用 9 类 Lean 验证过的代数重写规则（拆嵌套规约、剪越界掩码、指数分裂约分）化简，剩余的索引/边界等式交给 SMT。

**附加工程**：生产 kernel 不总是严格无竞争——同值多写、可交换原子归约、原子读改写是三种与顺序一致执行等价的『良性无序』模式，TensorLean 把它们解析成确定性符号项后照常验证（这扩展了 Theorem 2 的适用面）。

### 4.5 组件五：归纳舍入误差界

**类比**：数值分析课的误差传播定理自动化了。每条指令的舍入误差有教科书界的（IEEE 754 的 unit roundoff u=2⁻²⁴），error 像热量一样沿计算图传播，最后在出口处对照容差。

**做法**：不直接在浮点语义上符号执行（bit-blasting 上千指令必超时；ex2.approx 连闭式都没有），而是对每个输出地址归纳推断 (atol, rtol) 二元组：区间算术传播实值范围；三角不等式分离传播误差与舍入误差，每条指令给出闭式传播界（Table 2，如 sub 的 rtol=0、cvt.rn.f16 舍入 u=2⁻¹¹、ex2.approx 固定 2 ulp）；原子归约按最坏到达顺序保守计满 m 次舍入，保证界是置换不变的。最终检验推断出的 (atol_addr, rtol_addr) ≤ 用户容差即可。每条指令的界都在 Lean 中证明健全（这部分 13.4K 行，是全部可靠性证明里最大的一块）。

### 4.6 组件六：规模化的两个机制

- **semiring 循环不变量自动推断**：生产 kernel 的 tile 循环几乎都长成 `f(k+1) = (a(k)⊗f(k)) ⊕ b(k)` 的半环递推——流式写 tile 用 (+,×)，覆写共享内存用 overwrite 幺群，在线 softmax 的 running max 用 (max,+)、running sum 用 (+,×)。TensorLean 符号执行一次迭代抽出 a(k)、b(k)，在 Lean 里对 k 归纳展开出闭式不变量（online softmax 折叠出的 `d(k) = Σc<uk e^{X-m(k)}` 就靠指数重缩放相消+范围合并两条规则），同时产出 barrier occurrence 闭式与循环 ranking 函数——三处共用一套推断。
- **源码 assert 作为证明提示**：不变量推断与 SMT 都不完备时，开发者可在 kernel 源码里写 TENSORLEAN_ASSERT（编译时不产生指令）。每个 assert 先被独立证明再被后续目标引用（只假设 happens-before 在其之前的断言，防循环论证），错误断言会自己验证失败，因此不进信任基。论文给了三个用法：作为引理实例（FastDivmod 除法引理 `bidh == idx/seqlen`，基于 Granlund-Montgomery 经典结果，跨 kernel 复用）、作为 VC 切分（把paged KV 的非线性 off 项切成有界新变量，几分钟的超时变成秒级）、作为数据依赖循环的归纳不变量（FA-3 动态调度器的 `ptile(k) = ctile(k)` 关系不变量，支撑 UNIFORM 检查）。类似机制可见 Dafny 与 Verus。

### 4.7 全景表：输入→组件→输出

| 组件 | 输入 | 输出 | 解决的问题 |
|---|---|---|---|
| PTX 语义+弱内存模型（Lean） | PTX 代码 | 机器可检验的操作语义 | 验证对象有精确含义 |
| 符号 happens-before 图 | PTX+七良构条件 | 覆盖所有 launch 的同步序 | 并发交错爆炸 |
| 竞争自由+终止性检查 | hb 图 | 顺序归约的合法性 | 并发→有限顺序执行 |
| push/pull 符号执行 | hb 图+组划分 | 最终内存的符号表达式 | 组间数据流组合 |
| e-graph+代数重写+SMT | 符号值+规约 | 逐元素相等证明 | 编译器展开破坏语法对齐 |
| 归纳舍入界 | 实数正确性+指令界表 | (atol,rtol) 逐地址界 | 浮点误差累积 |
| semiring 不变量推断 | tile 循环单步 | 闭式不变量/occurrence/ranking | 符号循环界 |
| assert 证明提示 | 源码断言 | 引理/VC 切分/归纳不变量 | 自动化的不完备 |

## 五、评估指标与实验证据

### 5.1 评估指标体系

- **主指标 1：支持率与证明数**。2,078 个编译实例中，支持 2,068 个（99.5%，10 个超出验证范围的 DeepGEMM 实例除外），其中 1,180 个端到端证明四性质全部成立。『支持』衡量覆盖能力，『证明』衡量在支持范围内工具的实际功效。
- **主指标 2：未知 bug 发现数**。66 个此前未知的正确性 bug，波及 888 个实例，全部上报开发者。其中 57 个会在真实执行中直接损坏输出或崩溃，其余 9 个是当前 ptxas/硬件调度未触发的潜在竞争、死锁与 PTX 未定义行为。这是『验证器当 bug 猎手』的指标——能证明正确性就必然能指出违反处。
- **主指标 3：91-bug 套件检出数**。汇集本文 66 个 + SentryWard 11 个 + M2K 9 个 + FaialAA/VOLTA 共享 5 个，跨 16 个开源库去重，与 7 个公开基线对比检出率与时间。
- **辅助指标：单实例验证时间**（中位 40 秒、最长 78 分钟、平均 19 分钟以内）、**证明：代码比**（人工规约+提示的行数比源码行数，0.1:1–0.5:1）、**性质级耗时分解**。
- **消融式证据**：四个性质独立验证的耗时分解显示功能正确性与浮点容差占 70% 以上；bug 按四类传播结构（共享库 12、重复代码 18、共享函数体 18、编译期分支 18）的分布解释了为何必须逐实例验证。

### 5.2 实验数据集

三个生产库在上游快照（FlashAttention 94e22c9、DeepGEMM 057ca59、Liger 488acbd）下的**全部** kernel：FlashAttention-2/3/4 共 35 个（3.7K/10.1K/43.8K 行源码），DeepGEMM 20 个，Liger Kernel 88 个，合计 143 个 kernel、80.8K 行源码、2,078 个编译实例，覆盖 Ampere/Hopper/Blackwell。这些 kernel 直接部署在 PyTorch、vLLM、SGLang 和 DeepSeek-V3.2/V4 里。选它们的原因：它们是当下最广泛部署的注意力/GEMM/训练算子实现，且代表了从单 CTA bar.sync 到 warp 专用化 mbarrier 到 2-CTA cluster tcgen05 的完整优化谱系——能否覆盖它们直接检验『生产级』主张。

### 5.3 核心数据表

| 库 | kernel 数 | 实例数 | 证明✓ | 有 bug q | 不支持 p | 未知 bug | 最长单实例 |
|---|---|---|---|---|---|---|---|
| FlashAttention-2 | 6 | 91 | 20 | 71 | 0 | 19 | 48m44s |
| FlashAttention-3 | 6 | 131 | 36 | 95 | 0 | 14 | 53m59s |
| FlashAttention-4 | 23 | 24 | 11 | 13 | 0 | 10 | 74m13s |
| DeepGEMM | 20 | 70 | 15 | 56 | 4+6 | 8 | 77m31s |
| Liger Kernel | 88 | 1,762 | 1,098 | 664 | 0 | 15 | 17m59s |
| **合计** | **143** | **2,078** | **1,180** | **888** | **10** | **66** | **78 分钟** |

（注：DeepGEMM 行含 attention/quantization/MoE 子类细分，这里合并报告；Liger 的证明数按各类求和。完整逐类表见论文 Table 4。）

91-bug 套件对比（默认设置 = 上游测试的输入与 shape；bug 设置† = 提供精确触发条件）：

| 工具 | 检出/91 | 漏报 | 超时 | 不支持 |
|---|---|---|---|---|
| **TensorLean** | **89** | 0 | 0 | 2 |
| CUDA Sanitizer† | 52 | 39 | 0 | 0 |
| SentryWard† | 19 | 4 | 15 | 53 |
| SentryWard | 17 | 13 | 4 | 57 |
| cuFuzz | 14 | 25 | 8 | 44 |
| M2K | 9 | 3 | 21 | 58 |
| CUDA Sanitizer | 6 | 85 | 0 | 0 |
| FaialAA | 5 | 0 | 0 | 86 |
| GPUVerify | 2 | 2 | 1 | 86 |
| VOLTA | 1 | 3 | 0 | 87 |

### 5.4 指标如何支撑论点

**论点一『生产级可达』**：99.5% 支持率 + 中位 40 秒 + 0.1:1–0.5:1 的证明代价比，说明验证成本不再是门槛。证明代价比的分解尤其有说服力：从 FA-2 到 FA-4 源码涨 12 倍（3.7K→43.8K 行），人工规约只从 1.5K 涨到 3.6K——规约复用结构（Tensor.* 算子库 1.3K 行全库共享、spec_math 跨代复用、每实例平均只加 2–80 行 layout/tol）直接兑现了规约解耦的设计意图。
**论点二『能找真 bug』**：66 个未知 bug 跨三个库全部类型（算法 13、数值 4、未初始化内存 8、内存越界 42、竞争 10、非终止 22、未定义行为 8——多类 bug 重复计数），且上游测试全部漏检，原因被论文归结为三点：只测选定实例、固定小 shape、随机输入。三个代表性 bug 的剖析（DeepGEMM 的 2D TMA store 在 M 非 128 倍数时跨 expert 覆写+竞争；Liger 的 online softmax 首块全 -inf 时 -inf−(−inf)=NaN 污染 282 个实例；FA-3 缺 __syncwarp 导致的潜在死锁，被 ptxas 重汇聚掩盖）各自对应一类基线的盲区。
**论点三『强于所有基线』**：91-bug 套件上 TensorLean 89/91、零漏报零超时，且 10 秒内超过所有默认基线、60 秒内超过所有 bug 设置基线。不可对比处也诚实报告：仅有的 2 个未检出 bug 分别违反 UNIFORM（运行时分支内 barrier）与依赖无序原子直方图，都是 §8 明示的能力边界而非工具缺陷。
**指标与主张的匹配度**：值得注意的是 bug 检出数依赖套件构成（66/91 来自本文发现），有自我循环成分；但上游 issue 交叉印证了至少 KV 缓存污染（flash-attention #3014）、DeepGEMM masked grouped GEMM（[#514](https://github.com/deepseek-ai/DeepGEMM/issues/514)，与 Bug 1 现象一致）等 bug 的真实性，加上 57 个可实际损坏输出的严重度分布，主流主张仍然成立。

## 六、效果优势的根源解释

### 6.1 根源机制与证据链

**根源一：验证对象选在『正确的抽象层』——编译后 PTX 而非源码，单一语义而非多前端。** 因果链：选 PTX → 源语言无关（CUDA/CUTLASS/CuTe/Triton 都汇编到 PTX）→ 编译器引入的 bug 也在验证范围内 → 91-bug 套件里 44–87 个被源码层工具拒之门外的 kernel 被 TensorLean 全部支持（论文实验已支持）。基线反例：FaialAA/GPUVerify 接受源码，直接拒绝 86 个 kernel；M2K 走 LLVM IR，拒绝 58 个。

**根源二：规约按『计算/布局/容差』解耦，复用结构对齐 kernel 库的特化结构。** 因果链：外延性观察（正确性只看内存两端）→ 张量计算一份、每实例只补 layout/tol → 143 kernel 只需 1.5K–5.3K 行人工规约 → 证明成本不随实例数线性增长（论文实验已支持：FA-3 的 220 个实例共享 113 行注意力规约）。这是 TxVerify 每实例 9.9 万–53.2 万行 Lean 的数量级差距的直接来源。

**根源三：符号 happens-before 图把『所有交错』压成『一张图』，occurrence 闭式计数把『所有迭代』压成『一个式子』。** 因果链：竞争自由+弱内存归约定理 → 只需顺序推理 → 验证时间与输入 shape、launch 尺寸、循环次数、线程数全部无关（论文实验已支持：验证时间只随线程组数与展开后指令数增长）→ 40 秒中位时间成为可能。这继承了 Lamport 的 happens-before 与 CertiKOS 的分层组合思想，但创新在于 occurrence 闭式——此前 WEFT 只处理 sm_30 的简单同步。

**根源四：浮点处理走『归纳误差界』而非『精确推理』。** 因果链：放弃 bit-blasting → 每指令闭式误差传播（区间算术+三角不等式）→ 上千指令的累积误差仍可计算 → 能捕捉 NaN/溢出类数值 bug（如 Liger 的 -inf bug，SentryWard 用实数算术直接漏掉）→ 表 5 中唯一的浮点容差支持列（论文实验已支持）。此路线的学术先例是 Coq 生态的 VCFloat2（[CPP 2024](https://dl.acm.org/doi/10.1145/3636501.3636953)）与 NASA 的 PRECiSA——同为『插入误差项自动推导舍入界』，TensorLean 把它们从表达式级推广到并发 kernel 级。

**根源五：自动化优先、断言兜底的混合架构。** semiring 推断把三类信息（不变量/occurrence/ranking）从一次推断中同时产出，assert 提示机制把残余的不可判定性转嫁为开发者的一次性、可复用、不进信任基的提示。FA-3 的 FastDivmod 引理与动态调度器不变量验证了这条路径的复利效应（论文实验已支持：证明提示合计耗时占比不足 4%）。

### 6.2 相关工作检索与对照

以下检索于 2026-12-06 经 AnySearch 完成（关键词覆盖 GPUVerify/Faial/VOLTA/TxVerify/WEFT/SentryWard、semiring loop invariant、round-off bound、e-graph anti-unification、happens-before soundness、Lean 系统验证等 20 个查询），按『方法相似』与『结论相近』分别陈述：

| 研究（链接） | 相似尝试 | 相关结论 | 与本文差异与适用边界 | 对根源解释的影响 |
|---|---|---|---|---|
| [GPUVerify（OOPSLA 2012）](https://dl.acm.org/doi/10.1145/2384616.2384625) | 把 kernel 转顺序程序后 SMT 验证 | 数据竞争+barrier 分歧可静态证明 | 源码层、同步内存、无函数正确性 | 支持：同样的『并发→顺序归约』套路，本文加浮点与异步后推广到生产 |
| [FaialAA（OOPSLA 2024）](https://dl.acm.org/doi/10.1145/3689797) | 可靠且部分完备的竞争静态分析 | 191 个真实竞争数据集上验证了实用性与既有工具的不健全 | 源码层、仅竞争 | 支持+限定：其『GPUVerify 共享指针建模不健全』的发现被本文直接引用为基线漏报原因之一 |
| [WEFT（PLDI 2015）](https://dl.acm.org/doi/10.1145/2737924.2737962) | 生产者-消费者同步验证 | warp 专用化代码的良同步可判定，且在生产代码中找到过 bug | sm_30 PTX、具体 launch | 支持：本文 Theorems 1+3 明确以 WEFT 良同步为特例并推广到符号界 |
| [VOLTA（OOPSLA 2026）](https://arxiv.org/abs/2511.12638) | PTX 层 ML kernel 等价检查 | 证明 sound + 对一类 kernel complete，可验证 conv/GEMM/attention | 具体 shape、实数语义、同步内存 | 支持+对照：同为 PTX 层，但『具体 shape』与『实数』两个假设正是本文抓到而它漏掉的 39+13 个 bug 的机制来源 |
| [SentryWard（arXiv:2611.33817）](https://arxiv.org/abs/2611.33817) | warp 专用化 Blackwell PTX 验证 | 同步验证+数据竞争+内存安全集成框架 | 具体 launch、实数算术、不完整 PTX 模型 | 支持+对照：最接近的同期工作，但其 53–57 个不支持与 4–13 个漏报支撑了本文『能力矩阵』主张 |
| [TxVerify（mlc-ai/tx-verify）](https://github.com/mlc-ai/tx-verify) | Lean 4 形式化 PTX 验证 kernel | 同为 Lean 路线的交互式证明 | 每实例 9.9 万–53.2 万行；依赖未验证假设 | 挑战→被反证：其 tcgen05.ld 假设把 FA-4 真实 TMEM 竞争『证明』为无竞争（flash-attention #3261/#3208 佐证），说明『验证器自身的假设也必须被验证』——这是本文七良构条件全部机器检验的直接动机 |
| [VCFloat2（CPP 2024）](https://dl.acm.org/doi/10.1145/3636501.3636953) / [VCFloat 静态分析版（NASA）](https://shemesh.larc.nasa.gov/fm/papers/SAFECOMP2017-draft.pdf) | 自动推导浮点舍入误差界（Coq） | 插入 delta/epsilon 后区间传播可得到健全舍入界 | 表达式级、单线程、C 程序 | 支持（结论相近）：同一『归纳误差界』机制在不同领域有效，本文把它扩展到并发+PTX 指令级 |
| [egglog（PLDI 2023）](https://dl.acm.org/doi/10.1145/3591239) | e-graph+Datalog 统一等价推理 | 等价饱和可高效折叠代数等价类 | 编译器优化/电路，非证明目标 | 支持（方法相似）：本文用 0.6K 行脚本调用 egglog 做反统一折叠，机制照搬、场景迁移 |
| [semiring/C-finite 循环代数推理（arXiv:2103.03599 等）](https://arxiv.org/html/2103.03599v1) | 递推求解生成循环闭式不变量 | 符号求和技巧可自动获得闭式不变量 | 通用 CPU 循环、语法约束更强 | 支持（方法相似）：本文限制在 GPU tile 循环的半环递推形态上，换来了全自动+在 Lean 内归纳证明 |
| [Correctness Illusion（arXiv:2606.20128）](https://arxiv.org/abs/2606.20128) | 评估 LLM 生成 kernel 的测试可靠性 | 单 shape 单种子 allclose 测试把大量 bug kernel 认证为正确 | 测试而非验证；LLM 生成 kernel | 支持（结论相近）：从测试侧独立得出『shape 相关 bug 漏检』结论，与本文『上游测试漏检全部 66 bug』互为印证 |
| [Lustig PTX 内存模型（ASPLOS 2019）](https://dl.acm.org/doi/10.1145/3297858.3304043) | 形式化 PTX 内存一致性 | 给出 PTX scope/release-acquire 语义的 Alloy 形式化 | 建模不含 mbarrier/异步引擎路径 | 支持（基础依赖）：本文弱内存模型直接扩展它，happens-before 可靠性建立在其上 |
| [相反证据检索] | 未检索到『符号 happens-before+闭式计数无效或有害』的正面反例 | — | — | — |

未决的相反声音：本次检索未发现直接质疑『误差界传播在生产 kernel 上过于保守』的量化研究；论文自己在 §8 承认最坏情况界可能拒绝实际误差更小的 kernel（不完全性），这与 FloVer/PRECiSA 社区对过近似的担忧一致，属于该技术路线的共性边界而非本文特有缺陷。

### 6.3 综合判断与未决问题

**多项研究共同支持的机制**：(a)『并发→顺序归约+Happens-before』路线在 GPUVerify、WEFT、FaialAA、VOLTA 与本文中反复奏效，是本领域最稳固的公共基础；(b)『固定 shape/实数语义会漏 shape 相关与数值 bug』由 VOLTA/SentryWard 的能力边界、Correctness Illusion 的测试研究与本文 91-bug 套件三方独立印证；(c)『归纳舍入界』机制有 Coq 生态多年积累背书。

**仍属合理推测的机制**：(a)『规约解耦+复用』能把证明代价比压到 0.1:1 是否可持续到更多库（目前证据限于 3 库 143 kernel，且 spec_layout 仍占人工量的 51–76%）；(b) semiring 推断在论文选中的 tile 循环形态外（如非半环的数据依赖循环）覆盖率未知；(c) assert 提示的『跨 kernel 复用复利』只有 FastDivmod 一个成熟案例。

**优势成立的条件**：kernel 使用 CTA 统一控制流、静态 barrier 索引、确定性数学函数、单 GPU。**可能的失效条件**：原子 ticket 队列调度 warp（UNIFORM 被破坏，2 个 DeepGEMM 实例不支持）、动态地址 mbarrier（8 个实例不支持）、多 GPU 通信 kernel（NCCL/DeepEP）、随机化 kernel（top-p 采样）、需要区分线程返回值的原子协议——这些都在 §8 明示。另需注意 57/66 的『可损坏输出』判断依赖 requires 覆盖真实配置，若某 kernel 的前置条件在部署中被宿主额外约束得更紧，部分 bug 可能实际不可触发。

## 七、必要知识反推

假设把一个零背景的人放到这个课题前，他最少必须掌握什么？

### 7.1 领域知识层：GPU kernel 如何运作

- **GPU 执行模型**：CTA/warp/线程层级、共享内存与全局内存的区别、barrier 的作用域——不理解这些就无法理解『数据竞争』为何是 kernel 的头号杀手（4.2 的竞争定义完全建立在『同一字节+至少一写+互不排序』上）。
- **PTX ISA 与三代架构演进**：必须知道 Ampere 的 mma.sync/bar.sync、Hopper 的 TMA/mbarrier/wgmma、Blackwell 的 tcgen05/TMEM/2-CTA cluster 各自的同步语义，因为 108 个指令族的语义形式化与七条良构条件逐条对应这些机制的硬件承诺。不理解 mbarrier 的相位奇偶机制就无法理解 occurrence 计数为什么非得是 ⌊n/p⌋ 这种闭式。
- **浮点算术与数值分析**：IEEE 754 的舍入语义、unit roundoff、区间算术——这是 4.4 误差界推导的数学底座；不知道 allclose(rtol, atol) 是工业界的真实容差契约，就不会想到把验证目标定为容差内正确。

### 7.2 方法论知识层：验证理论工具箱

- **Hoare 逻辑与外延性思想**：正确性=前置/后置条件约束，这是张量层规约下沉为 PTX 三元组的理论形式；外延性观察（只看两端内存）是规约解耦的核心洞察。
- **弱内存模型与 happens-before**：Lamport 的因果序、Adve-Hill 的弱序定义、Lustig 的 PTX 内存一致性形式化——没有这三层，弱内存归约定理（Theorem 2）无从谈起。
- **活性与安全性验证的分工**：ranking 函数把终止性（活性）归约为安全性检查，这是 PLDI 以来验证领域的标准武器（论文引用 Cook 等人与本组 Yao-Tao-Gu-Nieh 的 POPL 2024 排序函数工作）。
- **循环不变量的代数方法**：半环/幺模递推与符号求和传统（C-finite recurrence），让 tile 循环的闭式不变量推断成为可能。
- **组合式并发推理**：rely-guarantee 方法与 CertiKOS 的 push/pull 所有权转移——论文的 push/pull 模型直接是后者的 kernel 版转世，第一作者此前的系统验证经验是方法论来源。
- **SMT 与交互式证明的分工边界**：知道 SMT 擅长什么（线性算术、地址 disjoint）、不擅长什么（非线性除法、指数、长归约），才能设计出 assert 提示+引理实例化的混合架构。

### 7.3 工程知识层：生产 kernel 库的真实形态

- **三大库的代码组织**：CUTLASS/CuTe 的模板特化结构、Triton 的编译管线、动态 tile 调度器的实现——规约复用设计之所以成立，是因为作者深知『一个模板特化数百实例』正是生产库的现实组织方式；不了解这一点就会像 TxVerify 一样逐实例硬写。
- **上游测试的形态与盲区**：知道上游只测选定实例、固定 shape、随机输入，才能设计出针对性的对比实验（默认设置 vs bug 设置）。
- **验证基础设施**：Lean 4 + Mathlib（张量算子库的地基）、egglog、cvc5/Z3 并行查询、5 秒 SMT 超时策略——每个组件的选型都有明确的工程理由。

### 7.4 知识融合的关键节点

- **节点一（规约设计）**：外延性观察 × 生产库模板化现实 → 张量计算/布局/容差三解耦。这是领域知识与验证理论撞出火花的地方——单纯懂验证的人会直接写 PTX 级规约，单纯懂 kernel 的人想不到规约可复用。
- **节点二（occurrence 闭式）**：mbarrier 相位机制 × 半环递推推断 → 同步计数的闭式化。硬件细节与代数方法缺一不可。
- **节点三（四性质顺序）**：弱内存归约定理 × push/pull 所有权 → 『先证竞争自由与终止，再顺序地证功能正确』的验证顺序设计。这个顺序本身就是架构：若先证功能正确，并发推理无法落地。
- **节点四（混合架构）**：SMT 能力边界 × 三大库的『硬骨头』分布（FastDivmod、动态调度器）→ 自动推断与 assert 提示的最优分工。
- **节点五（评估设计）**：上游测试盲区分析 × bug 传播结构分类（四类型）→ 91-bug 套件与双设置对比的实验设计。

## 八、论文中可以提取的通用性灵感

### 灵感一：验证目标应对齐工业界的真实契约，而非数学完美

- **核心思想**：『在声明容差内正确』比『逐位精确』更贴近生产系统对正确性的真实定义，也更可验证。
- **论文证据**：TensorLean 用 allclose(rtol, atol) 语义作为验证目标，不仅覆盖了浮点舍入，还抓住了精确等价检查器（VOLTA/SentryWard 用实数语义）原理上无法捕捉的 NaN/溢出类 bug（Liger 的 -inf 案例中 282 个实例全部检出）。
- **推广场景**：(1) LLM 生成代码的验收标准——用『容差内+规约』替代单 shape allclose 测试（Correctness Illusion 论文的问题可由此根治）；(2) 分布式系统的 eventual consistency 验证，把『最终一致』形式化为带界偏差；(3) 量化模型（FP8/INT4）的部署验收；(4) 数值仿真软件的回归验证。

### 灵感二：规约按『本质计算/实现细节』解耦并分层复用

- **核心思想**：当一类工件的验证成本随实例数爆炸时，把规约拆成『所有实例共享的本质部分』与『每实例一份的实现绑定部分』，成本结构就从 O(实例数) 降为 O(1)+O(每实例少量)。
- **论文证据**：143 个 kernel、2,078 个实例只需 1.5K–5.3K 行人工规约；FA-2→FA-4 源码涨 12 倍而证明成本只涨 2.4 倍，证明代价比从 0.4:1 降到 0.1:1。
- **推广场景**：(1) 云服务的合规审计——控制面规约共享、每部署只补资源拓扑；(2) 自动驾驶感知栈的多车型验证；(3) 密码协议实现的多参数集（不同曲线/密钥长度）验证；(4) 编译器优化 pass 的多目标架构验证。

### 灵感三：把不可判定的部分变成『先证后用』的可审查提示

- **核心思想**：自动化的不完备不必靠扩大信任基解决——允许用户提供断言，但每条断言必须先被独立证明才能被后续目标引用，错误提示自动失败且不进信任基。
- **论文证据**：assert 机制让 FA-3 的非线性 FastDivmod 与动态调度器可验证，合计人工量 ≤1.3K 行/库，验证耗时占比 <4%，且论文明确论证了错误断言会卡在自己的验证条件上。
- **推广场景**：(1) SMT/自动推理产品的『人机协作证明』界面设计；(2) 数据管道的数据质量规则——规则本身也要先过审计；(3) 安全策略引擎的自定义规则校验；(4) AI Agent 的工具使用约束：Agent 写的断言必须先被验证器接受。

### 灵感四：用『序关系的闭式推理』替代『枚举展开』

- **核心思想**：当系统行为由重复的同步/迭代结构构成时，对序关系（happens-before、循环计数）做符号闭式推理，可以一次覆盖所有实例与交错，验证成本与运行规模彻底解耦。
- **论文证据**：occurrence 闭式计数 + ranking 函数让 78 分钟的最坏验证时间不随输入 shape/launch 尺寸增长；91-bug 套件上 60 秒内超越所有基线的 bug 设置。
- **推广场景**：(1) 分布式协议的形式验证（消息序的闭式推理替代逐轮模拟）；(2) CI/CD 流水线任务调度的死锁检测；(3) Kubernetes 控制器 reconcile 循环的活性验证；(4) 编译器调度 pass 的正确性检查。

### 灵感五：验证器自身的假设必须与被验证对象同级对待

- **核心思想**：一个『证明』的可靠性取决于其前提的可信度；验证工具对硬件/语义的每一个假设都应当被机械化检验或显式列为信任基。
- **论文证据**：TxVerify 把 tcgen05.ld 完成性当未验证假设，结果把 FA-4 的两个真实 TMEM 数据竞争『证明』为无竞争（flash-attention #3261/#3208 上游佐证）；TensorLean 的对策是七条良构条件全部在 Lean 中机器检验，并显式声明信任基（ptxas、硬件、Lean 本身、SMT 求解器、用户规约）。
- **推广场景**：(1) AI 安全评估——评测框架自身的假设要与被评模型同等审视；(2) 安全审计工具链的可信计算基文档化；(3) 任何『已被证明』的声明都应附带前提清单；(4) 科学计算结果的可复现性报告（把数值假设写进论文）。

### 灵感六：bug 的传播结构本身是可分类的工程知识

- **核心思想**：错误在代码库中的传播路径（共享库/复制粘贴/共享函数体/编译期分支）决定了它影响多少实例，对传播结构的分类能指导测试与验证资源的投放。
- **论文证据**：66 个 bug 恰好按四类型均分（12/18/18/18），跨 kernel 类型（Type 1/2）单个 bug 最多污染 367 个实例；由此推出『只查单实例必漏编译期分支 bug』的结论。
- **推广场景**：(1) 微服务架构中共享库依赖的风险评级；(2) 前端组件库的 breaking change 影响面分析；(3) 配置管理系统的错误传播审计；(4) 开源供应链的依赖安全评估。
