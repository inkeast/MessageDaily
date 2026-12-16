---
title: "NVIDIA NeDO 布料模拟：节目称快 15 倍，关键在于学习只替换优化步而非整条仿真回路"
date: 2026-12-16T18:56:35+08:00
draft: false
tags: ["灰色信源", "Two Minute Papers", "NVIDIA", "仿真", "游戏", "开源"]
categories: ["podcast-summary"]
summary: "Two Minute Papers 介绍 NVIDIA 与大连理工大学的 NeDO：学习型迭代布料求解器。节目称每秒 20 帧以上、比收敛参考快 15 倍且质量无可感知损失；据项目页约 11 万参数、训练 98 分钟。它只把优化更新步交给小网络、保留手工安全检查，故泛化到多层服装、撕裂、断裂与体积弹性体。权重开放后数日内出现浏览器、Blender 与移动端移植。视频由 Lambda 赞助。"
---

## 先说结论

NVIDIA 与大连理工大学的论文 NeDO（Neural Deformable Optimizer，神经可变形优化器）让学习型布料模拟第一次同时做到「实时」与「不穿插」：节目称它每秒 20 帧以上、比收敛参考模拟快 15 倍且没有可感知的质量损失，据项目页其残差在相同墙钟时间下比 VBD 低两个数量级。此前的选择是主持人所说的「慢而差，或快而更差」——逐帧预测的学习型模拟器一旦布料穿进角色就崩；NeDO 的解法不是替代求解器，而是只把迭代求解里的「优化更新步」交给一个约 11 万参数的小网络（据项目页），保留手工安全检查，于是「做得更少反而更多」，泛化到训练时从未见过的多层服装、撕裂、断裂与体积弹性体。读者应当关心它，是因为门槛一起掉了：训练只需单张上一代消费级 GPU 98 分钟，权重与源码免费，发布数日内社区就把它搬进了浏览器、Blender、Mac 与手机——实时可变形物理从工作室级能力变成个人可复现的能力。需要提前说明：这期节目由 GPU 云服务商 Lambda 赞助，论文出自 NVIDIA；「难以置信」「天才之作」等评价均是主持人的判断，节目给出的帧率与倍数未附测试条件，应与项目页的数字分开阅读。

## 信源说明

- 频道与节目：YouTube 频道 Two Minute Papers，视频《NVIDIA's AI Just Made Game Physics Insanely Fast》，链接 https://www.youtube.com/watch?v=BsfkD3cw1fU ，发布日期 2026-12-10，时长 7 分 50 秒。
- 主持人与嘉宾：频道主 Károly Zsolnai-Fehér 单人讲解，本期无嘉宾。核实依据：片内自述「This is Two Minute Papers with Dr. Károly Zsolnai-Fehér」（[120s–240s] 段末），与频道公开资料一致。
- 赞助披露：本期视频由 Lambda（GPU 云服务商）赞助——视频简介首行为 Lambda GPU Cloud 推荐链接（lambda.com/papers），片尾约 20 秒为主持人的 Lambda 口播。口播内容未写入正文，但读者应知道这层关系与论文作者身份（NVIDIA）同时存在。
- 标题与内容是否相符：标题为频道官方原题，未经转载者改动。内容是布料与可变形体模拟；标题里的「NVIDIA」（片末提及）、「AI」、「物理」（主持人提到保留物理步骤）、「快」（帧率）都在片中有对应，但「游戏」一词全片未出现——「Game Physics」是频道对应用场景的包装，与内容大体相符、措辞略有放大。
- 转写方式与覆盖：本地 Qwen3-ASR 对英文音轨转写，共 4 段，覆盖 [0s–470s]，各段均有内容、无空段或受损段；文末附校正后的英文原文与中文逐段译文。
- 声明：本文为转写整理与归纳。数字与说法归属节目（写「节目称」）或论文项目页（写「据项目页」），主持人的评价均写成「主持人称」，本文未做独立核实。

## 布料模拟的两难：慢而差，还是快而更差（[0s–240s]）

这期节目的开场把问题设得很极端。主持人说，这是一项「试图学会布料如何运动」的工作，但给它的数据少得离谱——节目称只有 15 件服装和 56 段人体动作，没有教师求解器（teacher solver，指用来生成标准答案的传统模拟器），「只有一锅数据，你自己琢磨吧，小 AI」[0s–120s]。训练完就把它扔进没见过的新场景，问它表现如何。主持人对既往技术的回答毫不客气：差到「好笑」。这个前提值得多看一眼：以往训练学习型模拟器，通常要先跑大量传统模拟来生成「标准答案」，教师求解器越贵，数据越难攒；不要教师求解器，等于把这条最贵的管线整个砍掉——它是怎么做到的，主持人在后半段才解释。

他把两个对比对象摆到观众面前 [0s–120s]。第一个是 ContourCraft，节目称它是「两年前的顶级论文」：乍看不错，但看得越久越离谱，而且每秒只有 1 帧。「越久越离谱」正是逐帧预测类方法的通病——每一帧的小误差会被下一帧继承并放大。主持人顺势给出自己的门槛——「我们希望至少看到每秒 20 帧以上，具体取决于应用」。第二个是 Cloth Transformer，节目称是「今年的论文」，每秒 15 帧，但画面里「发生了绝对疯狂的事」，布料直接从角色身上飞脱。于是他抛出这期的核心矛盾：此前只能在「慢而差」与「快而更差」之间选。

接下来是新方法的演示环节。它叫 NeDO（Neural Deformable Optimizer，神经可变形优化器），据项目页由 NVIDIA 与大连理工大学合作完成。节目称它承诺每秒 20 帧以上，主持人先说「我有怀疑」，再逐项展示 [0s–120s]。第一项是多层服装：训练集里从未出现过多层衣物，演示里一条裤子套在另一条外面，主持人调侃「一个穿着替换裤子的 Steve Jobs 站在这里」，没有任何问题。第二项是塑性（plasticity，指受力后永久保留的变形）：一张薄纸揉皱后能保持形状，但「保持得不完美」；主持人认为正是这种不完美让它「动起来很真实」。

进入 [120s–240s]，演示继续堆叠「训练时从未见过」的能力。先是拓扑变化：训练数据里没有任何撕裂，模型「完全不知道撕裂是什么」，主持人称它却做得「令人难以置信地好」。然后是断裂（fractures）与体积弹性体（volumetric elastic bodies，即可被压缩又回弹的三维软体），后者让主持人自嘲「我已经像这个表情包了」。这一连串「没见过却会做」的展示，是主持人为后面的原理讲解做的铺垫：如果一种方法能同时处理衣物、纸张、撕裂和实心软体，那它学到的就不可能是某一种材料的「样子」，而必须是某种更一般的东西。

真正的检验是主持人所说的「酷刑测试」（torture tests）[120s–240s]。第一个：一只「被一颗行星碾过」的弹性茶壶，按常理模拟器一启动就会「炸掉」，而新方法让它「直接弹回来」。第二个是极端拉伸：节目先展示「收敛参考模拟」（converged reference simulation，即迭代到足够精确、用来当质量基准的传统模拟），再展示新方法的结果，主持人目测「接近完美匹配」，并称新方法「快 15 倍、没有任何可感知的质量损失——也许你能找出问题，但我没找到」。

读到这里要分开两个口径。「15 倍」「每秒 20 帧」「接近完美」都是节目对观众的口述，视频没有给出测试硬件、网格规模或误差指标；据项目页，更精确的说法是：在相同墙钟时间下，NeDO 的残差比 VBD 低两个数量级、比 Newton 低四个数量级（VBD 与 Newton 都是传统布料求解方法），并且在单张消费级 GPU 上对 45K 三角形的两层服装快于实时。两种口径并不矛盾，但读者应当知道前者是主持人的概括，后者才是论文自己的数字。

## 只换一个环节：NeDO 为什么「做得更少反而更多」（[240s–360s]）

演示看完，主持人问「这到底是什么黑魔法」，然后开始解释原理。他先描述「大多数 AI 系统」的做法：取一帧，停在那里，预测下一帧 [240s–360s]。他说这「多少能行」，但「一旦布料开始穿进角色身体，你就完了」——这正是前面 Cloth Transformer 演示里发生的事。按主持人的概括，问题在于这些模拟器「想做太多」。NeDO 的思路反过来：保留仿真回路的大部分，只找出「那一个薄弱点」去修，「塞进一个又小又快的神经网络，其余物理步骤全部照旧」。

那个薄弱点是「优化更新步」（optimization update step）。要理解它，需要知道传统布料求解器每一帧在做什么：把「让布料服从物理规律」写成一个优化问题——找一个位置，让布料既尽量少拉伸、少弯曲，又不穿过身体——再用迭代法一步步逼近答案。用主持人的话说，这个迭代中的每一步是「一个缓慢的数学瓶颈，求解器在这里算出每个点该移动多远」。传统求解器要在这一步反复计算；NeDO 则让网络给出「轻轻一推」——预测各点该移到哪里——然后「经典的手写安全检查接着运行，确保没有疯狂的穿插」；下一次点要移动时，网络再次接手 [240s–360s]。主持人评价这是「天才之作」，理由是「通过做得更少来做更多」。

为什么做得少反而能做更多？主持人的解释是：因为网络被局限在这么小的一个环节，它「对自己在模拟什么完全盲目」——不看质量，不看材料刚度，只读「顶点梯度」（vertex gradients，即标示每个点被各方向的力拉向何处的小箭头）加上「最近几步移动的短暂记忆」。而「几乎任何力都能转化为这些小箭头」，所以一个只在简单服装上训练过的「小脑袋」也能完成撕裂、断裂、体积弹性体这些看起来无关的任务 [240s–360s]。据项目页，这个「小脑袋」约 11 万参数，训练完全无监督，既不用教师求解器也不生成仿真数据——增量势能本身就是训练损失；项目页还称，学习型 one-shot 模拟器（即一次前向直接给出下一帧的模型）在同一序列中每帧累积成百上千个穿插，而 NeDO 零穿插；由于每次迭代都是一个普通的优化状态，迭代越多结果越准，而不是像逐帧预测那样一旦走偏就无法回头。

训练成本同样被主持人拿来强调：不是「在一大群机器上训练」，只需要「一张上一代消费级 GPU 和 98 分钟」[240s–360s]。项目页写的具体型号是 RTX 4090——2022 年发布的显卡，与「上一代」的说法一致。

这一段真正值得记住的不是某个数字，而是一个设计选择：把学习放在哪里。端到端预测下一帧，等于让网络同时承担「物理」和「约束」两件事，任何一点误差都会在帧与帧之间累积；NeDO 只让网络在优化步里做一次预测，约束检查仍由传统代码兜底。据项目页，这种结构还让 NeDO 对网格分辨率、刚度比、质量比都不敏感。换句话说，可靠性不是从数据里学出来的，而是从被保留的那部分流程里继承来的——这正是它能用 15 件服装的训练集去应对从未见过的撕裂与多层服装的原因。

## 开放之后：数日内的移植，以及这期节目没回答的问题（[360s–470s]）

主持人把开放性放在收尾段的中心。他说模型权重和源代码都免费给出，「你们很多人可以在家里自己训练」，「我们所有人永远免费得到它，这不是集中在一个人或几个人手里的东西」，并把随后的社区反应称作「开放科学的力量」[360s–470s]。节目称这项工作由 NVIDIA 的团队与大连理工大学合作完成；据项目页，作者为大连理工的 Jingyu Zhou、Chenyang Zhou、Junjie Cao 与 NVIDIA 的 Miles Macklin、Anka He Chen，论文于 2026-12-06 发布。主持人说看到这里「我现在就想自己训练一个」。可以推断，对一家以卖 GPU 为业的公司来说，让更多人能在自己的设备上跑实时物理，比把方法攥在手里更符合其利益——这是本文的推断，节目没有这样说。

节目称发布后「数日内」社区就完成了移植：可以在浏览器里直接玩的 WebGPU 实时演示、Blender 插件、Apple Silicon 版本，甚至移动 AR [360s–470s]。主持人自己补了一句限制——浏览器版本「没那么快」。视频简介列出了这些移植的链接；据项目页，Blender 插件托管在 GitHub（github.com/Ni-zav/nedo-blender）。主持人的结论是，这是「朝着实时、物理精确的虚拟世界能在随身设备上运行的未来迈出的一大步」。

「数日内」这个速度本身是一条信息。可以推断，社区能这么快把它搬到浏览器、Mac 和手机上，前提正是前面两点：网络只有约 11 万参数（据项目页），小到几乎任何设备都跑得动；而其余部分仍是标准的优化求解流程，各平台早有现成实现。开放的权重加上低到个人可以承受的训练成本，意味着任何人都能在这之上做二次实验，而不只是下载一个演示——这和「开源代码但训练要一个集群」的模式，门槛完全不同。

热情之外，这期节目有几件事没有回答，读者应当带着这些问题去看那 20 帧。

第一，「每秒 20 帧」是在什么硬件、什么网格规模上测的？节目没说；项目页的口径是单张消费级 GPU 上 45K 三角形的两层服装，而主持人承认浏览器版本更慢——这意味着「实时」目前仍取决于部署平台，而不是方法本身的保证。

第二，对比基线的条件。ContourCraft 与 Cloth Transformer 的帧率和表现都是主持人的口述，视频没有说明两者使用的硬件与设置是否与 NeDO 一致，也没有给出这两篇论文的出处。把它们当作「节目称」的定性对比是合适的，当作同条件基准测试则不合适。

第三，适用范围与标题的距离。标题说的是「游戏物理」，但节目里一次也没有出现「游戏」这个词；展示的是布料与可变形体，主持人谈的是「取决于应用」和「随身设备上的虚拟世界」。据项目页，NeDO 还可以无需重训推广到机器人操作与新的能量形式，但这些在视频里没有展开。节目全程把观众称作「学者同仁」（fellow scholars），这种称呼本身就暗示它把这期内容定位为给研究社区的献礼，而不是一次产品发布。

第四，归属与动机。这期节目由 GPU 云服务商 Lambda 赞助，片尾有约 20 秒的口播；论文出自 NVIDIA。主持人的评价——「难以置信」「天才之作」「给人类的礼物」——是他的判断，读者应把它们当作热情的转述而非独立评审。赞助与作者身份不改变项目页上的数字，但它们是「快 15 倍」这类说法值得追问基准的理由。

## 这期节目意味着什么

对游戏与虚拟世界行业来说，NeDO 代表的路线是「让传统求解器变快」，而不是「用网络替代求解器」。如果这条路线成立，受益的不只是游戏工作室——任何需要实时模拟可变形物体的场景（机器人仿真里的衣物与软体、移动端 AR 里的虚拟试穿、浏览器里的交互式物理）都可能在不需要大算力的前提下拿到可用精度；而原本靠自研求解器建立的技术壁垒，会随着权重开放与社区移植被部分摊平。这一条是推断，节目没有讨论竞争格局，但它能解释为什么一家以卖 GPU 为业的公司愿意把方法和权重一起放出。

对读者来说，有两个可操作的观察点。一是看「部署」而不是看「发布」：一项研究成果在数日内被搬到浏览器、Mac 和手机上，说明社区把它当作可用工具而非论文噱头；接下来值得盯的是主流引擎与三维工具是否跟进，以及浏览器和移动端的帧率何时追上桌面端。二是看「基准」而不是看「倍数」：一项工作同时给出残差数量级、穿插计数和墙钟时间对比时，比只给帧率的演示更值得采信；反过来，凡是只说「快 N 倍」而不提硬件与网格规模的说法，都应先追问条件，再看结论。

## 行业机制与启发

以下四条链条按「变化/信号 → 直接原因 → 谁获得/失去什么 → 二阶影响 → 未来观察指标 → 对读者的启发」展开；每条标注转写时间段依据，凡属推断均单独标明。节目口径写「节目称」，项目页口径写「据项目页」。

**链条一：把学习塞进优化步，而不是替代整条仿真回路**

- 变化/信号：NeDO 不预测下一帧，只在迭代求解的「优化更新步」里用一个小网络预测各点位移，之后仍跑手工安全检查，再由网络接手（[240s–360s]）。
- 直接原因：逐帧预测的学习型模拟器一旦布料穿进角色就崩（[240s–360s] 主持人描述；据项目页，one-shot 模拟器每帧累积成百上千个穿插）；而优化步正是求解器「算出每个点该移动多远」的慢数学瓶颈（[240s–360s]）。
- 谁获得/失去什么：使用者同时拿到零穿插与实时（据项目页：单张消费级 GPU 上 45K 三角形两层服装快于实时）；端到端「整体替换求解器」的路线失去必要性。
- 二阶影响：网络只读顶点梯度与短期记忆、不看质量与刚度（[240s–360s]），于是只在简单服装上训练也能泛化到多层服装、撕裂、断裂与体积弹性体（[0s–240s]）。可靠性是从被保留的传统流程里继承的，不是从数据里学出来的。
- 未来观察指标：游戏引擎与三维工具里的实时布料/软体是否转向「学习加速的迭代求解器」；性能报告是否同时给出残差与穿插计数；据项目页提到的机器人操作与新能量形式泛化是否出现公开案例。
- 对读者的启发：改造成熟系统时，优先找「瓶颈环节 + 保留约束层」的方案，而不是端到端重写——前者更可能同时拿到速度和可靠性。（启发为本文推断。）

**链条二：训练成本压到个人门槛以下 + 开放权重 → 研究民主化 → 社区数日移植**

- 变化/信号：无教师求解器，训练集只有 15 件服装与 56 段动作（[0s–120s]）；单张上一代消费级 GPU 训练 98 分钟（[240s–360s]）；权重与源码免费（[360s–470s]）。据项目页：约 11 万参数，训练显卡为 RTX 4090，增量势能本身即训练损失。
- 直接原因：把增量势能当损失，省掉了「先跑大量传统模拟生成标准答案」的管线（据项目页）；网络极小，训练与推理都便宜。
- 谁获得/失去什么：没有集群的个人研究者、爱好者与小团队获得可复现、可改造的实时布料模拟；靠算力与闭源求解器维持优势的团队，相对优势被摊薄（推断）。主持人自己的表述是「这不是集中在一个人或几个人手里的东西」（[360s–470s]）。
- 二阶影响：节目称发布数日内出现 WebGPU 浏览器演示、Blender 插件、Apple Silicon 与移动 AR 移植（[360s–470s]；据项目页 2026-12-06 发布）。
- 未来观察指标：社区移植的数量与质量；浏览器与移动端帧率是否追上桌面端（主持人承认浏览器版本「没那么快」）；是否有人在权重之上做出论文之外的二次实验。
- 对读者的启发：判断一项「开放」成果的真正门槛，看训练成本是否低于个人可承受水平，而不只看代码是否公开。

**链条三：物理约束下「做更少」→ 实时 → 随身设备上的虚拟世界**

- 变化/信号：节目称每秒 20 帧以上、比收敛参考模拟快 15 倍且无可感知质量损失（[0s–120s]、[120s–240s]）；主持人的展望是「实时、物理精确的虚拟世界能在随身设备上运行」（[360s–470s]）。
- 直接原因：每帧迭代求解中最贵的一步变便宜，且每次迭代都是普通优化状态、迭代越多越准（[240s–360s]；据项目页）。
- 谁获得/失去什么：游戏、机器人仿真、移动 AR 等需要实时可变形物理的场景获得可用精度；据项目页，NeDO 对网格分辨率、刚度比、质量比不敏感，低端设备用户是潜在受益者。但「实时」目前仍依赖部署平台——主持人自己承认浏览器版本更慢（[360s–470s]）。
- 二阶影响：若引擎与工具链跟进，实时布料可能从高端工作站的专属功能变为默认功能（推断）。
- 未来观察指标：主流引擎是否集成；移动端演示的帧率与稳定性；「实时」口径是否随平台公开标注硬件与网格规模。
- 对读者的启发：评估「AI for X」类工作，看它是否降低了单位仿真的成本而不牺牲约束满足；对「快 N 倍」先追问硬件与基准。

**链条四：短视频科普的「酷刑测试」叙事（媒介层面，推断）**

- 变化/信号：节目用每秒 1 帧 / 15 帧 / 20 帧以上与「茶壶回弹」「极端拉伸」等可视化对比来讲一篇论文（[0s–240s]）。
- 直接原因：不到 8 分钟的视频需要把贡献压缩为可感知的对比。
- 谁获得/失去什么：观众快速理解价值；但测试条件（硬件、网格规模、基线出处）被省略——对比基线 ContourCraft 与 Cloth Transformer 均为主持人口述、未给出处。
- 二阶影响：「快 15 倍」比「残差低两个数量级」传播更广，但前者要靠后者才能被检验。
- 未来观察指标：项目页是否提供可复现的基准脚本与同条件对比；社区移植是否附带性能数据。
- 对读者的启发：看科普视频时，把数字当作「入口」，把项目页与论文当作「核对」。

## 参考来源

- 节目视频：Two Minute Papers，《NVIDIA's AI Just Made Game Physics Insanely Fast》，2026-12-10 发布，时长 7 分 50 秒：https://www.youtube.com/watch?v=BsfkD3cw1fU
- 论文项目页：NeDO — Neural Deformable Optimizer：https://zhoujingyu.com/nedo/ （2026-12-16 查阅；作者名单、约 11 万参数、RTX 4090 训练 98 分钟、残差对比、穿插计数、2026-12-06 发布日期与移植链接均来自此页）
- Blender 插件（GitHub）：https://github.com/Ni-zav/nedo-blender （链接来自项目页与视频简介；本文未安装运行）
- WebGPU 浏览器演示、Apple Silicon 与移动 AR 移植：链接列于视频简介与项目页，本文未逐一核验，故不转录具体 URL。
- 主持人身份核实依据：片内自述「This is Two Minute Papers with Dr. Károly Zsolnai-Fehér」（[120s–240s] 段末），与频道公开资料一致；本期无嘉宾。
- 赞助披露：视频简介首行为 Lambda GPU Cloud 推荐链接（lambda.com/papers），片尾约 20 秒为 Lambda 口播；口播内容未写入正文。

本期无嘉宾，文中所有主持人与节目口径均为视频中的陈述，项目页数字来自项目页，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Dr. Karol Jonaifahir | Dr. Károly Zsolnai-Fehér | Two Minute Papers 频道主持人公开姓名拼写 Károly Zsolnai-Fehér |
| Contourcraft | ContourCraft | 论文官方名 ContourCraft（布料模拟领域知名工作） |
| This one, Needle, the Neural Deformable Optimizer | This one, NeDO, the Neural Deformable Optimizer | 视频简介所附项目页：NeDO（Neural Deformable Optimizer），Needle 为其误听 |
| Cloth Transformer, a paper from this year | 保留原文 | 保留原文；节目称的对比论文，未给出处，无法确认论文全名与年份，不影响正文（正文已写「节目称」） |
| We got a Steve Jobs standing here in his replacement pants | 保留原文 | 保留原文；疑为主持人对演示画面（双层层裤装的角色）的调侃，无法确认具体所指，不影响正文 |
| Matter of papers, what is going on here? | 保留原文 | 转写疑似主持人自称频道名 Two Minute Papers 的玩笑句，无法确认，保留原文 |

## 转写原文（修正版）

[0s - 120s]

I couldn't believe what I saw with this legendary work that is trying to learn how cloth moves. But here's the catch: it is given very little data—15 garments, 56 human movements. No teacher solver, just a soup of data. You figure it out, little AI. That's it. Then you give it a new situation, and the question is: how well does it do? And the answer is: for previous techniques, not well at all. It is actually hilarious how much previous techniques were not up to the task. ContourCraft, top-tier paper from two years ago. It initially looks good, but the longer you look, the crazier things get. Whoa! Also, one frame per second. We would love to see at least 20 or more, depending on the application. Let's try that. Cloth Transformer, a paper from this year. This gives us 15 frames per second, but something absolutely insane happens here. Hello? Excuse me? Let's get out of here quick. So we have to choose from slow and kinda bad, or fast and even worse. Now, hold on to your papers, fellow scholars, because here is the new technique. It promises over 20 frames per second. Hmm, I have my doubts. Let's see. Whoa! That looks incredible. And believe it or not, you have seen nothing yet. What else can it do? Well, it is so smart. It actually understood how to simulate multi-layer garments as well, and it had never seen such a thing. We got a Steve Jobs standing here in his replacement pants. No problems whatsoever. And if it stopped here, I would already be happy. Great piece of work. But it gets better. It also supports plasticity, and this is amazing. You can have a thin sheet of paper, crumple it up, and you can see how it retains the shape, but not perfectly.

【译】看到这项试图学习布料运动规律的传奇作品所呈现的效果，我简直不敢相信自己的眼睛。但关键问题在于：它拿到的数据非常少——15 件服装、56 个人体动作。没有教师求解器，只有一堆杂乱的数据。你自己去琢磨吧，小 AI。就这样。然后你给它一个全新的情境，问题来了：它表现得怎么样？答案是：对以往的技术而言，表现一点都不好。以往的技术有多不胜任，说实话简直好笑。ContourCraft，两年前的顶级论文。乍一看还不错，但看得越久，事情就变得越离谱。哇！而且，每秒只有 1 帧。我们希望至少能看到 20 帧或更多，具体取决于应用场景。来试试这个。Cloth Transformer，今年的论文。它给我们每秒 15 帧，但这里发生了绝对疯狂的事情。喂？不好意思？我们赶紧离开这儿吧。所以我们只能二选一：要么慢而且有点差，要么快但更差。好了，各位学者同仁，抓紧你们手里的论文吧，因为这就是新技术。它承诺超过每秒 20 帧。嗯，我对此表示怀疑。来看看吧。哇！这看起来不可思议。而且信不信由你，好戏还在后头。它还能做什么？嗯，它非常聪明。它竟然还懂得如何模拟多层服装（multi-layer garments），而它从未见过这类东西。这里站着一位穿着替换裤子的 Steve Jobs。完全没有任何问题。如果它到此为止，我已经很满意了。很棒的工作。但还有更棒的。它还支持塑性（plasticity），这一点令人惊叹。你可以拿一张薄薄的纸，把它揉成一团，你能看到它保持了形状，但并不完美。

[120s - 240s]

And it captures that imperfection where it is moving realistically, so good. And get this: during training, it has never seen topological change. Based on the training data, it has no idea whatsoever on what tearing is. And look, it is doing it incredibly well. How is that even possible? This is incredible. Just look at that beautiful computer graphics right there. I love it. I'll tell you how it works in a moment. But it gets even better. It can even simulate fractures. I feel like I'm already looking like this meme here because it gets even better. Matter of papers, what is going on here? Yup, volumetric elastic bodies. How the heck did it learn that? But we are not done yet, fellow scholars. Are you ready for the torture tests? Imagine that we have an elastic teapot that's been run over by, I don't know, man, a planet. Now the question is: after we have it in this terrible shape and we start the simulator, what happens? It blows up, right? It cannot possibly handle this much deformation. Let's see. Goodness, look at that beauty. It bounces right back. And what about extreme stretching? Yes, computer graphics researchers love to do this kind of thing. This is the converged reference simulation. This is very accurate and pretty gnarly. Now let's see the moment of truth. What does the new technique do? Look at that. That looks like a near perfect match. While the new method is 15 times faster, no perceivable loss of quality whatsoever. Maybe you'll find something, but I didn't. So how on earth did they do all this? What is this black magic? Let me try to explain, dear fellow scholars. This is two minute papers with Dr. Károly Zsolnai-Fehér. Most AI systems

【译】而且它捕捉到了那种不完美之处，运动得非常真实，太棒了。更妙的是：在训练过程中，它从未见过拓扑变化（topological change）。根据训练数据，它对撕裂（tearing）是什么完全没有概念。可你看，它做得非常出色。这怎么可能呢？太不可思议了。看看那边那些美丽的计算机图形。我爱死了。稍后我会告诉你它是怎么工作的。但还有更棒的。它甚至能模拟断裂（fractures）。我感觉自己已经长得像这张梗图了，因为它还有更棒的。原文（转写疑似 Two Minute Papers），这是怎么回事？没错，体积弹性体（volumetric elastic bodies）。它到底是怎么学会这个的？不过各位学者同仁，我们还没完呢。准备好接受酷刑测试了吗？想象我们有一个弹性茶壶，被——我不知道，天哪，被一颗行星碾过了。现在的问题是：当它变成这副惨状之后我们启动模拟器，会发生什么？它会炸掉，对吧？它不可能应付得了这么大的形变。来看看吧。天哪，看看这漂亮的家伙。它直接弹回来了。那极端拉伸呢？没错，计算机图形学研究者就喜欢干这种事。这是收敛的参考模拟（converged reference simulation）。这个非常精确，也相当狂野。现在来看看见证真相的时刻。新技术会怎么做？看那个。看起来几乎是完美匹配。而新方法快了 15 倍，质量上没有任何可感知的损失。也许你能找出点什么，但我没有。那么他们究竟是怎么做到这一切的？这是什么黑魔法？亲爱的各位学者同仁，让我试着解释一下。这里是 Two Minute Papers，由 Dr. Károly Zsolnai-Fehér 主持。大多数 AI 系统

[240s - 360s]

Take a frame, stop it there, and they try to predict what the next frame will be. This kind of works, but as soon as cloth starts clipping through a character, you are done. You saw it. It's not fun. This one, NeDO, the Neural Deformable Optimizer, says forget that. These simulators are trying to do too much. Instead, let's keep most of the simulation loop and find the one vulnerable spot and only fix that one spot. Slip a tiny and super fast neural network in there, and otherwise keep all the physics steps. What is the vulnerable spot? Well, exactly this step, the optimization update step. This is a slow math bottleneck where the solver figures out how far to move each point. With this, the AI gives the fabric a tiny little nudge. It predicts where the points need to move, and then the classic handwritten safety checks run, so we have no crazy intersections. And next time the points need to move, the AI picks up again. This is actually genius. Why? Because it does more by actually doing less. And since it is so localized, it does so little, it can be completely blind to what it is simulating. It doesn't see mass or material stiffness. It only cares about one thing. It reads vertex gradients, little arrows that showcase which way the forces are pulling each point, plus a short memory of the last few moves. And because almost any force can be turned into these tiny arrows, even a tiny brain that was trained on simple garments can pull off these amazing feats. Brilliant. Love it. And get this, all this was trained not on a huge cluster of machines. No, it needs just one previous generation consumer GPU and 98 minutes. You can.

【译】大多数 AI 系统会取一帧，停在那里，然后试图预测下一帧会是什么样。这种做法还算有效，但一旦布料开始穿透角色，就全完了。你刚才也看到了。一点都不好玩。而这个方法，NeDO，即 Neural Deformable Optimizer（神经形变优化器），说：别那么干。这些模拟器想做太多了。不如保留模拟循环的大部分，找到那一个薄弱环节，只修那一个地方。往那里塞进一个微小且超快的神经网络，其他所有物理步骤照旧。薄弱环节是哪里？嗯，正是这一步——优化更新步（optimization update step）。这是一个缓慢的数学瓶颈，求解器要在这里算出每个点该移动多远。有了这个，AI 就给布料轻轻推一下。它预测这些点需要移动到哪里，然后经典的、手写的安全检查接着运行，这样我们就不会出现疯狂的穿插。而下一次这些点需要移动时，AI 再次接手。这其实是天才之举。为什么？因为它通过少做实际上做到了更多。而且由于它非常局部化、做得非常少，它可以完全无视自己在模拟什么。它看不到质量或材料刚度。它只关心一件事。它读取顶点梯度（vertex gradients）——也就是显示每个点受力方向的小箭头——再加上对最近几步移动的短暂记忆。而由于几乎任何力都可以转化为这些小箭头，即使是一个只用简单服装训练出来的小小大脑，也能完成这些惊人的壮举。太精彩了。我爱死了。更妙的是，这一切的训练并不是在一个庞大的机器集群上完成的。不，它只需要一块上一代消费级 GPU 和 98 分钟。你就可以……

[360s - 470s]

Use their pre-trained model. They give us the model weights for free and the source code too. Nice. So with this, many of you fellow scholars will be able to train it yourself at home. I kind of want to do that right now. All of us get this for free forever. This isn't something that's concentrated in the hands of just one or a few people. We all get this. That's so important. And sure enough, within days, you brilliant fellow scholars already ported it to WebGPU live demos that you can play with right now in your browser. It's not as fast though. Just want to make sure you know about this. Oh, a Blender add-on also exists, plus ports on Apple Silicon and even mobile AR. All this in the first few days after release. That is the power of open science. What a time to be alive! It was done by a legendary team at NVIDIA in collaboration with the Dalian University of Technology. And this is an amazing gift to humanity. Congratulations and thank you so much for this. This is a giant leap toward a future where we can have real-time, physically accurate virtual worlds on everyday devices we carry with us. So good. I use Lambda to reproduce AI research papers often in minutes. It's great to train your own models, fine-tune an existing one, run inference, text to image or video, easy peasy. Running a DeepSeek chatbot or agent, super fast, super reliable. Lambda gives you powerful NVIDIA GPUs to run your own experiments. I test ideas from papers I cover, and moments later, results. Love it. Seriously, try it out now at lambda.com/papers.

【译】……使用他们的预训练模型（pre-trained model）。他们把模型权重免费送给我们，源代码也一样。太好了。有了这个，你们中的许多学者同仁就能自己在家训练它了。我现在就有点想这么干。我们所有人都能永久免费获得这一切。这不是只集中在一个人或少数几个人手里的东西。我们所有人都得到了它。这太重要了。果不其然，短短几天之内，你们这些聪明的学者同仁就已经把它移植成了 WebGPU 在线演示，现在就可以在浏览器里把玩。不过速度没那么快。只是想确保你们知道这一点。哦，还有一个 Blender 插件，另外还有 Apple Silicon 上的移植，甚至还有移动端 AR 的移植。这一切都发生在发布后的最初几天里。这就是开放科学（open science）的力量。活在这个时代真好！这项工作由 NVIDIA 的一个传奇团队与大连理工大学（Dalian University of Technology）合作完成。这是送给全人类的一份了不起的礼物。祝贺你们，万分感谢。这是朝着这样一个未来迈出的一大步：我们可以在随身携带的日常设备上拥有实时、物理精确的虚拟世界。太棒了。我经常用 Lambda 在几分钟内复现 AI 研究论文。用它训练自己的模型、微调现有模型、运行推理、文生图或文生视频，都非常轻松。运行 DeepSeek 聊天机器人或智能体，超级快、超级可靠。Lambda 提供强大的 NVIDIA GPU 供你运行自己的实验。我测试我所报道的论文里的想法，片刻之后就能看到结果。爱死了。认真说，现在就去 lambda.com/papers 试试吧。
