---
title: "Anthropic 称删除 Claude Code 八成指令后性能未降：Matthew Berman 谈提示词这笔「结构性债务」和它的「例外」"
date: 2026-12-17T00:40:50+08:00
draft: false
tags: ["灰色信源", "Matthew Berman", "Anthropic", "Claude", "Agent", "Harness", "Coding", "AI趋势"]
categories: ["podcast-summary"]
summary: "Matthew Berman 转述 Anthropic 报告：Claude Code 团队删掉 80% 指令后性能未降，保留「再检查一遍」让单任务成本高约 23%、长程任务加 reviewer 高近 90% 且无收益；DeepMind 成员删 90% harness 后分数相同、token 差 40%；微软 Freehand 在 11 个设置中平均高 5.1 分、成本低近 50%。Boris Cherny 称提示词为结构性债务，Lauren Tan 主张把硬约束搬进确定性代码，小模型仍需过度规范；主持人建议每 3–6 个月重置提示词并自行对比测试。本期由 Grokbot（xAI）赞助。"
---

## 先说结论

Anthropic 构建 Claude Code 的团队在报告中称，他们删掉了过去给 Claude Code 的 80% 指令，性能没有下降，并建议其他人照做；Claude Code 创始人 Boris Cherny 更早把提示词、技能和系统消息统称为「结构性债务」——它们是为补模型缺陷而写的，模型补上缺陷的那天就成了负担。真正的矛盾不在「要不要写提示词」，而在两条反向的曲线：模型每强一代，为上一代写的规则价值就掉一截，而它们的成本（重复的工具调用、互相冲突的指令、维护人力）一分不减——节目转述的数字是，保留「再检查一遍」让单任务成本高约 23%、长程任务加 reviewer 高近 90% 且无收益，DeepMind 成员删掉 90% harness 后分数相同、token 差 40%，微软 Freehand 论文在 11 个设置里平均高 5.1 分、成本低近 50%。但「删」不是全部答案：Lauren Tan 主张把不可协商的硬约束从 AGENTS.md 搬进确定性代码，而 Freehand 论文显示拖累前沿模型的过度规范仍在帮助小模型。本期由 Grok Bot（xAI 的产品，站内写法 Grokbot）赞助，口播约在 [600s–720s] 段至 [720s–840s] 段开头，与正文结论无关、未写入正文。读者该关心的是：你手里那份只增不减的 AGENTS.md，很可能正在为已经不存在的缺陷付利息，而主持人给的最后一条建议是——别盲信他或 Anthropic，保存副本，自己测。

## 信源说明

- **频道与节目**：YouTube 频道 Matthew Berman（主持人，Forward Future 创始人）。本期为单人主持、无嘉宾；片中引用的三段他人内容——Claude Code 创始人 Boris Cherny 在 YC Startup School 的演讲、Google DeepMind 一位团队成员的演讲片段（节目未给出姓名）、Lauren Tan 在 AI Engineer 大会的演讲——均由主持人转述并穿插原声片段。
- **视频**：标题「Anthropic NUKED their Agent Instructions (You need to too)」，链接 [https://www.youtube.com/watch?v=wxKtyHbCT1w](https://www.youtube.com/watch?v=wxKtyHbCT1w) ，2026-12-10 上传，时长 24 分 52 秒，无官方章节。
- **身份核实依据**：节目信息按 YouTube 官方元数据核实；Boris Cherny 姓名按公开拼写；Lauren Tan 的身份与所属公司按主持人介绍（xAI Grokbot 产品负责人之一）；Lance Martin 的身份按讲者口径（主持人称其为 Anthropic 技术团队成员、文章「Unhobbling Agent Harnesses」作者），未独立核实。
- **赞助披露**：本期由 Grok Bot（xAI 的产品，站内写法 Grokbot）赞助，口播约在 [600s–720s] 段至 [720s–840s] 段开头；赞助内容与正文结论无关，未写入正文。
- **标题与内容是否相符**：标题所指（Anthropic 删除 agent 指令）确为全期主线，内容与标题相符；「NUKED」为夸张措辞，主持人正文中反复加了限定（「别盲信、自己测」，并给出小模型这一例外）。标题是否被 UP 主改动过，无法从现有信息核实。
- **转写方式与覆盖情况**：英文音轨经本地 ASR 转写为 13 段（[0s–120s] 至 [1440s–1492s]），已分页读完全文；对 ASR 误听做了机械校正（见文末 ASR 校正表），无受损或空白时段。
- **本站相关文章**：同一主持人的上一期整理见[开源追到 64 天，闭源捂着什么](https://inkeast.github.io/MessageDaily/posts/2026-12-08-matt-berman-open-weights-gap-anthropic-internal-rsi-safeguards/)；本文多处对照的微软 Freehand 论文见[站内精读](https://inkeast.github.io/MessageDaily/posts/2026-12-02-freehand-agent-harness-paper-reading/)。
- **声明**：本文为转写整理与归纳，所有数字与说法归属节目及被引用的演讲者，本站未做独立核实。

## 一份报告和一段四个月前的演讲：Claude Code 删掉了八成系统提示词

Matthew Berman 这期视频只围绕一件事展开：构建 Claude Code 的团队发布报告称，他们删掉了过去给 Claude Code 的全部指令的 80%，性能没有下降，并且建议所有人照做 [0s–120s]。主持人的概括是：模型一代代变强之后，你需要给的规则和结构越来越少，它们「自己就知道该怎么做」；过去用来让上一代模型表现更好的技巧——他点名的两句是「make no mistake」（别出错）和「double check your work」（再检查一遍）——不仅不再需要，反而在损害表现 [0s–120s]。

为了说明「少给规则」适用于哪些东西，主持人列了与 AI 协作时的四个调节面：提示词（prompt）、记忆（memory）、智能体运行框架（harness，指模型之外的全部外壳结构——工具集、系统提示词、检查流程等）以及喂给模型的上下文（context）[0s–120s]。这四样放在一起说，是因为它们共享同一个趋势：模型每升一代，让它们表现良好所需的规则与技巧就显著减少。主持人在开头也预告了一个例外——Lauren Tan 在近期文章中描述了「严格规则其实是好事」的场景——并把它留到视频后半段 [0s–120s]。

报告并非孤立事件。主持人把时间线往前推了四个月：Claude Code 的原始创建者、现任负责人 Boris Cherny 在 YC Startup School 的演讲里已经讲过同样的事 [120s–240s]。节目引用的演讲片段里，Boris Cherny 的原话是：「我们一直在改工具集，也一直改工具的提示词，因为每个模型都非常不同；三个月前对某个模型有效的做法，到下一个模型可能完全不适用。」他随后以 Opus 5 为例：「系统提示词里很多东西，是在纠正模型本该知道却不知道的行为；现在 Opus 5 直接做对了。所以我们删掉了 80% 的系统提示词。你其实可以试着把剩下的也删掉。」[120s–240s]

演讲里还给了两个可以自己动手的实验方法。其一是运行 Claude Code 时用 `--system prompt` 参数设定任意系统提示词，看看换掉官方提示词后表现如何；其二是一个未公开的「simple 模式」：设置环境变量 `CLAUDE_CODE_SIMPLE=1`（讲者口述为「Claude Code simple equals one」）再运行 Claude，它会删除全部系统提示词，连工具自带的提示词也一并去掉 [120s–240s]。Boris Cherny 说团队正是把它当作一种消融实验（ablation：逐项去掉某个部件，观察效果变化）来判断一段提示词是否仍然有用，而结论颇有反差——「有意思的是，没有这些提示词，模型反而更聪明一点」[120s–240s]。

这段演讲最有价值的不是「删了多少」，而是它给这类东西起了名字。Boris Cherny 说：你开发的提示词、技能（skills）、系统消息，甚至你正在用的产品，「全都是结构性债务（structural debt）」——你写这些，本质上是在纠正或补充一个此前没有能力做到你想做的事的模型 [120s–240s]。既然是债务，就有偿还条件：模型补上了能力缺口的那一刻，当初为缺口写的规则就从资产变成负担。主持人补充，随着模型变强、模型实验室越来越清楚用户怎样使用模型以及缺口在哪里，这类补丁需要写得越来越少 [240s–360s]。问题在于，多数人手里那份年复一年只增不减的 AGENTS.md，从来没有对应的「注销」机制——这正是接下来要算的账。

## 为什么规则会从资产变成债务：苦涩教训与「不妨碍模型」

Boris Cherny 的演讲发生在四个月前。主持人说，当时听众的反应多半是「大概是吧」；而现在 Anthropic 发布了报告，才让人有了「硬数据」来看删除到底有多重要 [240s–360s]。他把这件事挂到一个更大的框架上——AI 领域常被引用的「苦涩教训」（the bitter lesson）。主持人复述的版本是：人类启发式、手写规则，永远比不上一个持续扩大规模的纯 AI 模型；而他眼中当下发生的事，正是苦涩教训在提示词和 harness 层面的又一次重演 [240s–360s]。需要说明，这是主持人的类比而非论证——报告本身并没有讨论「手写规则 vs. 规模」的哲学问题，它只是给出了一家实验室删掉规则后的实测结果。

为了让「删除」有可操作的依据，节目引用了 Lance Martin 的文章「Unhobbling Agent Harnesses」（大意：给智能体运行框架「松绑」）。主持人称 Lance Martin 是 Anthropic 技术团队成员——这个身份按讲者口径记录，本站未独立核实 [240s–360s]。标题里的 hobble 原指拴住马腿、限制步伐的绳索，unhobbling 就是解开它。文章开头的一句话是：「agent harness 需要在添加结构与不妨碍模型之间取得平衡。」主持人提醒，虽然文章讨论的是 harness，但如果不自己搭建 harness，同样能从中学到很多，因为这套逻辑一样适用于提示词、适用于喂给模型的上下文，也适用于「我们大多数人年复一年持续更新」的 AGENTS.md 文件 [240s–360s]。按这个外延，几乎每个重度 AI 用户都在运营一个小型 harness，只是没有叫这个名字。

文章里被主持人原样念出的一段话，可以作为全文的纲领：「harness 工程常常通过添加结构——例如规定性指令——来修补模型局限，或修复观察到的 agent 失败；但随着模型能力增强，重要的是通过移除不再有帮助的结构来让开路。」[240s–360s] 这句话把「添加结构」和「移除结构」放成了一对对称动作：过去十年的 prompt engineering 教程几乎只讲前半句，而这期节目要讲的全是后半句。

主持人随即给了一个「你可能还在做」的例子，他自己直到最近也还在做：任务完成后对模型说「嘿，你帮我完成了这件事，现在检查一下，确保没问题」[240s–360s]。他的解释是，模型现在已经原生会检查自己的工作，不需要再吩咐；而吩咐的代价不只是那句指令本身的 token，更在于模型会把全部工作重做一遍，却什么新东西都没得到——那些额外的 token 全是白烧的 [360s–480s]。按主持人的转述，从 Opus 5 发布开始，模型就会在不被要求的情况下检查自己的工作 [360s–480s]。

把这三层叠起来看，「检查你的工作」这个小例子已经包含了完整的债务周期：某个版本的模型不会自检 → 用户写一条规则补上 → 规则进入所有提示词和 AGENTS.md → 新模型原生自检 → 规则从「补丁」变成「重复劳动」。问题在于，没有人会在模型升级那天收到一条「你去年写的规则可以删了」的通知，所以债务只会在无人察觉的情况下累积。要让人相信「该还债」，光有类比不够，还得有价格标签——这正是 Anthropic 报告里最具体的部分。

## 23% 与 90%：保留旧结构的账单

在看报告的数字之前，主持人先交代了自己的立场。大约一年前他说过「提示词在不久的将来可能不再是回事」「擅长提示词不是我会投入时间的技能」，当时不少人说他疯了 [360s–480s]。他的理由不在技术侧，而在激励侧：模型公司有动力让模型对所有人——而不只是对擅长写提示词的人——都尽可能好用。他用了 Google 搜索作类比：早期用 Google 搜索确实需要技巧，得知道一些操作符才能得到最好的结果；但 Google 的激励是让搜索对最不熟练的用户也好用，于是那些技巧最终变得多余 [360s–480s]。这是主持人个人的判断，但它解释了一个常被忽略的问题——为什么「提示词技巧」会过时，而不是永远保值：当厂商把技巧吸收进默认行为，技巧就不再是竞争壁垒。

接下来是报告里被主持人重点转述的两个成本数字，两者都出自 Anthropic 对自家 Claude harness 的描述，本站未独立核实 [360s–480s]。第一个数字约 23%：如果 harness 里保留「double check your work」这条指令，模型会把此前所有工具调用重复一遍，报告称这让单个任务的成本高出约 23%，而且「没有任何性能收益」[360s–480s]。换句话说，这不是「花更多钱买更好结果」的权衡，而是纯粹的净损失。值得留意的是成本的来源：多出的 23% 不是因为指令本身多了几个词，而是因为「再检查一遍」会让模型把此前所有工具调用重跑一遍——在 agent 场景里，每一次工具调用都可能是一轮完整的读文件、跑命令、调接口，任务越长，被重复的那部分越贵。这也解释了报告为什么专门拿「double check your work」开刀：它是上一代提示词技巧里最普遍、也最容易被原样继承的一条。

第二个数字接近 90%，牵涉的长程任务（long-horizon tasks，指需要几十上百步才能完成的工作）更能说明问题。主持人的转述是这样一条演变链：早期的 Claude 模型在长程任务上不够可靠，于是用 harness 加结构来缓解，比如提示 Claude 在中途审查自己的中间动作或工作阶段，以此引导下一步决策；到了 Opus 4.5，他们甚至在每个构建阶段之后加一个评估器智能体（evaluator agent）来测试应用；而到了 Opus 4.6，这个评估器从中间构建阶段被移走，只保留对最终应用的一次完成检查 [360s–480s]。即便已经精简到这一步，带 reviewer 的版本每个任务的成本仍然高出近 90%，而且按主持人转述，它「不再带来任何收益」[360s–480s]。主持人的结论很直接：既然没有收益，再做这件事就没有多大意义，只是在浪费 token [480s–600s]。

值得注意的是这条演变链的方向：旧结构不是被一次性「推翻」的，而是被逐步「撤走」的——先把评估器从每个阶段撤到最后一次检查，再发现连这一次也不划算。这更像是逐项核对债务清单，看哪一笔对应的缺陷已经被新模型补上。对旁观者来说，23% 和 90% 这两个数字的意义不在于精确值本身——它们只适用于 Anthropic 特定版本的模型和 harness——而在于量级：为上一代模型保留的习惯，可能让同样的任务多花两到三成的钱，在长程任务上甚至接近翻倍。那么，结构被撤走之后，原本靠结构才有的行为去哪了？主持人的回答是：它们变成了模型的一部分，而他自己就有两个亲身的例子。

## 被模型吸收的技巧：从 /goal 到思维链，以及每三个月一次的重置

报告里的两个成本数字说明的是「旧结构还在花钱」，但它们没有回答一个更根本的问题：那些靠结构才有的行为，被撤掉之后去了哪里？主持人的回答是「变成了模型的一部分」，并给了两个自己的例子 [480s–600s]。

第一个例子是 Claude Code 的 /goal 功能。它曾是他最喜欢的功能之一：只要告诉模型「持续工作，直到某个目标达成」，就能让它长时间地干下去——过去必须靠这层额外结构才做得到。后来他发现，即使不用 /goal，只要在提示里描述目标——比如「把应用加载速度提升 50%」——模型就会自己一直工作到目标达成，因为它现在已经知道该怎么做了。他发现自己不知不觉越来越少用 /goal，「说来好笑，因为它曾是我最喜欢的功能之一」[480s–600s]。

第二个例子更早，也更能说明「技巧被内化」的节奏。在 OpenAI 的 o1 把思维链（chain of thought，让模型先逐步推理再作答）内置之前，主持人会在提示里写「一步一步想清楚你的推理」；仅仅加上这一句，模型就会花时间逐步思考，输出也随之变好。o1 之后，思维链成了模型默认行为的一部分，这句话就再也不需要说了 [480s–600s]。他的总结是：「我们一次又一次地看到这个模式。」[480s–600s]

由此得出他全期最直接的一条建议：「每六个月——而在眼下大概每三个月」，就应当扔掉你对某个模型的全部成见，从头来过：删掉复杂提示词、删掉 AGENTS.md、重新思考你提供给模型的上下文、重新思考你保存的记忆 [480s–600s]。主持人给这条建议配了两条理由，而它们性质并不相同。第一条是「过时」：规则针对的缺陷已经被新模型补上，规则本身成了多余的 token [600s–720s]。

第二条理由与模型能力无关：只增不减的文件会自己坏掉 [600s–720s]。主持人举的例子是，在某个阶段你想要「简短明了的解释」，于是写下「给我简洁的回答」；过了一阵你又觉得「这太简单了，我其实想要多一点信息」，却忘了删掉旧的那条，又加了一条「给我更深入的回答」。两条指令在同一个文件里互相冲突，模型的输出质量因此下降——而下降的来源，恰恰是你为了让它表现更好而建的那个文件 [600s–720s]。这意味着重置不只是「追新」：即便模型停滞不前，只增不减的提示词也会因为内部矛盾而失效，定期清理同时是一种维护。

把这两条理由分开，对读者的意义不一样。如果你的提示词主要是在补模型缺陷，那么每换一代模型都该重新审一遍，哪些补丁已经没有对应的缺口；如果你的提示词主要是在表达偏好（长短、格式、语气），那么需要的是定期去重与合并，而不是全部推倒。主持人没有细分到这一步，但他的「每三个月重置」对两种情况都成立——区别只在于，前者删掉的多数会直接消失，后者删掉之后往往要以更干净的形式写回来。问题在于，多数人既没有「重置」的习惯，也没有判断「哪条规则对应哪个缺口」的方法；这正是 Anthropic 报告里那套 harness 演变史能提供的东西。

## 换模型时的「迁移指南」：从 Astra 的提示词改写到 DeepMind 成员的 90% 实验

如果说「每三个月重置」是主持人的经验之谈，他接下来给出的就是这种重置在实践中的样子。他的观察是：每次新模型发布，发布公司通常会同步发布一份「如何最大程度利用新模型」的报告，因为每个模型都不同 [720s–840s]。他举的例子是几个月前 Astra 首次发布时的指南（站内 Freehand 论文精读中该模型记作 GPT-6-astra），核心思路都是「你以前可能这样做，现在应该那样做」[720s–840s]。

其中最简单的一条变化，是从「不要做什么」改成「要做什么」。以前的模型需要知道哪些事不能做——比如别在代码里写注释、别用 em dashes（破折号）；而现在更好的做法是直接告诉它你想要什么，因为模型对否定过度敏感，你只要提一次，就足以把模型完全带偏 [720s–840s]。更具体的一条是「明确适用时机」。以前你可能写「处理数据库时使用」，现在则写「新增或修改迁移、审查其上线时使用」；以前你可能写「每次编辑前阅读 architecture.md、database.md 和 deployment.md」——这会把大量额外 token 塞进上下文窗口——现在则写「用 architecture.md 看服务边界、用 database.md 看模式变更、在准备部署时用 deployment.md」[720s–840s]。主持人点出了两种写法的差别：前者是「这是你能用的一切，拿去用」，后者是「你为我做的这件事，该用这些」，而且明确得多 [720s–840s]。他还补了一句判断：「那是几个月前的事，我估计现在连这些都不需要了。」[720s–840s]

接着节目引用了 Google DeepMind 一位团队成员的演讲片段（主持人没有给出姓名），开头的问题正是「harness 帮了多少，又有多少是在挡路？」——而他的回答是删掉了自己 90% 的 harness [720s–840s]。演讲里描述的方法是跑大量评测、不同的 harness、不同的工具 [840s–960s]。他展示的一个例子用 Gemini 4 Carbon 在 DeepSWE 的一个评测任务上，把带 read/write/search/grep 的现有编码智能体工具与只有 bash 的配置放在一起比较：图上最上面那条线用更多 token、更多轮次、更长时间才完成同一个任务；读取阶段开头还能并行，但一进入改代码的阶段，模型就变成一轮只做一处编辑，消耗大量时间和 token [840s–960s]。

更有说服力的是他自己的评测集：约 350 个任务，覆盖编码、知识工作和终端命令，全部用 Gemini 4 Argon 跑四种不同的 harness [840s–960s]。结果按主持人的转述是：去掉所有手写工具、只告诉模型「你现在有 bash」之后，所有分数基本相同，但 token 相差 40%——「把模型该做的事一条条都规定好，比让它自己琢磨要贵得多」[840s–960s]。主持人由此判断「所有实验室现在都在弄清这件事」，而知道这一点能让你「站在前沿」[840s–960s]。

这里需要给数字加上边界。40% 是演讲者口头的数字，评测集是他自建的，与 Anthropic 报告里的 23%、近 90% 不可直接相加或比较；三者的模型、任务和 harness 都不同。但它们指向同一个方向：在能力足够强的模型上，为「规定细节」付出的 token 没有换来分数。Anthropic 的数据来自一家实验室对自家 harness 的复盘，DeepMind 成员的数据来自个人评测集；接下来这份来自微软的论文，则把「薄 harness」放进了跨模型、跨领域的公开比较里。

## 微软 Freehand：一条规则的 harness，与 harness 公司的倒计时

主持人称微软「刚刚」发表的一篇研究论文说了同样的事，而且标题直接点题：「Freehand: The bitter lesson comes to agent harnesses」[840s–960s]。论文对苦涩教训的表述是：我们植入 AI 系统的知识起初有帮助，最终会被通用方法超越 [840s–960s]。Freehand 是论文提出的通用 harness，按主持人的转述，它建立在一条规则上：「给模型一个 shell、它自己的记忆、一块仪表，其余一切让它自己决定」[960s–1080s]。这三样东西的共同点是，它们都是「让模型知道处境、也给它动手能力」的基础设施，而不替它规定路径：shell 是动手的能力，记忆是跨回合的连续性，仪表是关于开销的反馈。

结果是主持人在本期里转述的最强的一组数字：五个领域、三个前沿模型家族，Freehand 同时做到更好、更便宜、更快；在全部 11 个设置中，它都超过了每个模型的第一方 harness——Codex、Claude Code 和 Gemini CLI——平均高 5.1 分，成本低近 50% [960s–1080s]。站内对这篇论文有[单独的精读](https://inkeast.github.io/MessageDaily/posts/2026-12-02-freehand-agent-harness-paper-reading/)，口径可以对照：比官方 harness 平均高 5.1 分、成本降 49%、「仪表」指每回合向模型报告开销的计量脚注；精读还记录了一个节目后半段才会提到的反转——在低阶模型上，官方 harness 反而反超 Freehand。主持人的判断是：「这是一个非常薄的 harness，我觉得我们会不断看到这种薄 harness。」[960s–1080s]

这组数字还有一个容易被忽略的含义：被超过的是各家模型的第一方 harness，它们由最了解自家模型的团队维护，理论上最有可能把结构调到恰到好处。如果连它们都在 11 个设置里全面输给一个「只给 shell、记忆和仪表」的通用 harness，那么问题就不在于「结构调得不够好」，而在于「前沿模型已经不需要这么多结构」。

他认为影响远不止个人用法：「如果你在做一个 harness 公司，而这就是你全部的生意，你怎么办？模型变强，它们正在吞掉你的差异化。」[960s–1080s] 接着他把这个推论再扩大一圈：「这也许要另做一期视频，但这个模式似乎适用于几乎所有事：模型变强，你作为企业拥有的任何专长或差异化都会被模型吃掉。」[960s–1080s] 需要说明，这是主持人的商业判断，Freehand 论文本身并没有讨论公司战略；不过他在结尾对 harness 公司说的那句「你在倒计时上」与此呼应 [1320s–1440s]。

「模型变强会吞掉 harness 的差异化」这句话背后的机制，其实和「结构性债务」是同一回事，只是换了一个层面。harness 的价值来自替模型做决定：用什么工具、什么时候检查、怎样拆任务。这些决定之所以值钱，是因为模型自己做不好；一旦模型自己能做好，这些决定的价值就趋近于零，而维持它们的成本——token、维护人力、相互冲突的规则——并不为零。第一方 harness（Codex、Claude Code、Gemini CLI）有模型本身作为护城河，薄一点只是省钱；而对以 harness 为全部业务的公司，模型每强一代，护城河就浅一截。主持人没有展开这类公司该如何转型，但他后面提到的 Cognition 与 Factory 的处境——要为每个模型分别设计提示词、技能和记忆——恰好说明了这条护城河有多难守 [1320s–1440s]。

反过来，对普通读者来说，Freehand 的意义在于它把「删到只剩一条规则」从一家实验室的内部经验变成了可复现的实验：不是 Anthropic 自说自话，而是在 11 个设置里对三家第一方 harness 的全面胜出。它也划出了「删除」这个动作的极限——shell、记忆、仪表之外，harness 几乎不再替模型决定任何事。但正如主持人接下来转向 Lauren Tan 时所说，有一种东西不该被「删掉」，而该被「搬走」。

## 唯一的「例外」：Lauren Tan 主张把规则搬进确定性代码

主持人在开头预告的「一个大例外」来自 Lauren Tan（Potato），按主持人的介绍，她是 xAI Grokbot 产品的负责人之一 [960s–1080s]。但当他真正讲到她的主张时，措辞变了：「我甚至不会把它叫作例外，这才是正确的做法。」[960s–1080s] 她的说法是：与其只是删除规则、边界、围栏——不管你怎么称呼这些东西——不如把它们搬进确定性代码、搬进检查里，从散文、从自然语言提示词和 AGENTS.md 文件里搬出来；这样你可以保证你要的东西、你要的方式，不会受模型失误的影响 [960s–1080s]。

出处是她最近在 AI Engineer 大会的一次演讲，标题是「All code is slop (except mine)」（所有代码都是垃圾，除了我的）[960s–1080s]。节目引用的第一段原话是：「你的代码库是最大的输入之一。所以每当你纠正 agent 的时候，想想怎么把它变成一个确定性检查，而不是往规则或 AGENTS.md 里再加一行，因为写成代码要可复现得多，也让你更信任它。」[1080s–1200s] 这句话的前半句是前提——对编程 agent 来说，代码库本身就是它学到「该怎么做」的主要教材；后半句才是主张——纠正的方式决定了纠正能否被复制。

她用了一个花园的类比来解释为什么教材这么重要。代码过去是一次来几个 PR（pull request，代码合并请求）；她记得 2024 年去上班时审阅的是同事写的 3 个 PR，而今天这个数字更接近 300。每个工程师现在都带着一支成百上千个 agent 组成的团队，代码来得飞快，几乎像一条连续的流，几乎像有机物、像活的东西 [1080s–1200s]。在这个类比里，你对代码库施加的约束、竖起的护栏，是混凝土地基；agent 写出的新代码围着它生长，就像她幻灯片里那栋被绿植包裹的建筑 [1080s–1200s]。所以在很多方面，软件工程师的工作正在变得像园艺：既然代码是 agent 最大的输入，那么任何变通写法、反模式、废弃代码、技术债，都很可能被下一个 agent 原样照抄——因为它们看起来就是代码库里「既有的模式」；这就像花园里长了杂草或害虫，不知不觉就蔓延得到处都是 [1080s–1200s]。结论是要让代码库尽可能干净，好让 agent 总是复制到好的东西 [1080s–1200s]。

主持人在转述之后做了自己的概括：与其把在模型身上发现的失误或短板写进 AGENTS.md、CLAUDE.md 或任何你给模型的指令里，不如在代码库里放确定性检查——那些百分之百能准确验证你想达成之事的东西——这样既能阻止那个失误在代码库里扩散，也能阻止它传给你未来使用的下一代模型 [1200s–1320s]。站内对另一篇论文「I Told You Not To: Coding Agents Break Owner Rules They Can Still See」的[精读](https://inkeast.github.io/MessageDaily/posts/2026-12-09-coding-agents-owner-rules-paper-reading/)恰好从反面印证了这个方向：那篇文章报告，写进每次请求都携带的 AGENTS.md 的规则，在真实工具调用中违反率达 38.1%，两次上下文压缩后升至 84.4%；而论文作者提出的在对话之外判定每次工具调用允许与否的检查器，正是「确定性检查」的一种实现。需要强调，这些数字来自站内另一篇文章，不是本期节目的内容。

把 Lauren Tan 的主张放回全期的脉络里，可以看出「删除」和「搬走」并不矛盾，它们回答的是同一个问题的两半：一条规则对应的，究竟是模型的能力缺口，还是一条不可协商的硬约束？前者的价值随模型变强而归零，应当删掉；后者与模型能力无关——迁移必须通过、服务边界不能越、某类文件不能碰——应当从自然语言搬进代码。节目的标题「Anthropic NUKED their Agent Instructions」只讲了前一半，后一半由 Lauren Tan 补齐。这也解释了主持人为什么不愿把它叫作「例外」：对一个真正的硬约束来说，写在提示词里本来就不是一个可靠的执行方式。

## 真正的例外：小模型仍需要过度规范，多模型 harness 最难做

讲完「正确的做法」之后，主持人自己又给出了一个「真正的例外」，而依据仍然是 Freehand 论文：「拖累前沿模型的东西，实际上正在帮助小模型。」[1200s–1320s] 如果你用的是开源的小模型，或者闭源但能力较弱的模型，那么所有你手写的指令、所有过度具体的提示词，仍然在帮它做得更好 [1200s–1320s]。

他给了一个便于记忆的思维模型：把模型表现想成一条单一的时间线，小模型、表现差的模型，落后于绝对前沿一到多代。如果绝对前沿——他举的例子是 Fable 5.2，主持人此前在本频道[演示过](https://inkeast.github.io/MessageDaily/posts/2026-11-10-matt-berman-fable-52-software-dead-demos/)——不再需要你过度规范，但 Opus 5 需要，而今天的小模型也许就处在 Opus 5 的水平，那么你仍然得写具体 [1200s–1320s]。站内 Freehand 精读里的数字与这个判断一致：在三个低阶模型上结论完全反转，官方 harness 反超 Freehand 5.1 到 6.7 分。换句话说，结构对小模型是拐杖，对前沿模型是牢笼，而「拐杖变牢笼」的翻转点随模型能力移动。

由此引出他的第二条提醒：你很可能需要为不同的模型、不同的模型家族准备不同的 AGENTS.md、不同的提示词和不同的技能，因为它们行为各不相同，「你提示它们的方式应该随所用模型而变」[1200s–1320s]。这条提醒直接推到了多模型 harness 公司的难处。主持人认为，Cognition、Factory 这类为多个模型自建 harness 的公司，「实际上有着所有工作里最难的一份」：要为每一个模型分别设计提示词、技能、记忆和整体的上下文工程，因为同一个提示词跨模型的效果并不一样；而当你在同一个任务里混用不同家族的模型，难度还会再上一个台阶 [1320s–1440s]。不过他也补上了自己的观察：混搭模型反而拿到了更好的性能，价格还更便宜 [1320s–1440s]。

这三段放在一起，勾勒出「删规则」这条建议的真实边界：它不是对所有模型一律成立，而是随模型能力移动的一条线。对用前沿模型的人，线已经移到「只说目标」；对小模型用户，线仍停在「写具体」；对同时服务两类模型的 harness 公司，他们得在同一个产品里维护两套相反的提示词哲学——这正是主持人说「最难」的原因。结合上一节的 Freehand 结果，这类公司的处境是双重的：一方面，他们替前沿模型做的决定正在被模型自己接管；另一方面，他们替小模型做的决定虽然仍然有价值，却必须逐个模型手工适配，无法形成可复用的资产。主持人没有给出这类公司的出路，但他给出了对个人用户和构建者的建议，那是本期落地的部分。

对读者来说，这条「移动的线」还带来一个很实际的问题：我怎么知道自己手里的模型在线的哪一边？主持人的回答是回到测试——Freehand 论文里翻转点的存在，本身就说明这个判断不能靠模型的名气或发布时间，只能靠在自己的任务上比较「多写规则」和「少写规则」的实测结果。同一条「删掉 AGENTS.md」的建议，对一个用前沿模型的人是省钱，对一个用小模型的人则可能是丢分；而主持人反复说的「每三个月重置」，对小模型用户的意义也不是照搬删除，而是重新确认哪些规范仍然是拐杖。

## 给用户与构建者的清单：删、搬、重学，然后自己测

在节目的最后一部分，主持人把前面所有内容压缩成三组建议，分别面向日常用户、写代码的构建者，以及做 harness 的公司 [1320s–1440s]。

对日常用户，他的要求是彻底重新思考你的提示词：如果你每三个月换一次新模型，就把那些「屡试不爽」的提示模式直接扔掉，重新开始，弄清什么有效，去学习新模型 [1320s–1440s]。他把这件事比作和模型建立一段关系——弄清它像什么、不像什么，我该怎么跟它说话，它该怎么跟我说话——而这些每次新模型出来都得重新建立一遍；「我没法再强调更多」[1320s–1440s]。对构建者，他提醒系统提示词和常规提示词的每一行都在花 token，所以能测就测：测一下把它们扔掉，测一下把其中一部分搬进确定性检查；如果你喜欢代码库里的某个模式，就把它放进确定性检查，不要靠提示词或其他自然语言方法来强制 [1320s–1440s]。对做 harness 的公司，他的话最短也最重：如果你的 harness 建立在今天模型的弱点上，「你就在倒计时上，你的时间不多了」——模型变强之后，必须高度定制 harness 才能用好一个模型这件事，很快会结束 [1320s–1440s]。

接着他给出了一份可以直接执行的删除清单 [1440s–1492s]。拿出你的 AGENTS.md、CLAUDE.md 和所有提示词：首先，删掉任何「always do this」「never do this」「you must do this」（总是这样做、永远不要那样做、你必须这样做）；其次，任何「double check this part of the code」「double check my work」（再检查一下这部分代码、再检查一下我的工作）都不需要再说了；最后，停止给模型分步指令，只告诉它你的目标——模型现在能自己想出到目标的步骤 [1440s–1492s]。这份清单与 Boris Cherny 演讲里的「删掉 80%」互相呼应：被删的正是那些在补模型缺陷的句子，而「只说目标」正是 Freehand 那条规则的日常版本。值得注意的是，主持人是按「句式」而不是按「内容」来删的。「always」「never」「must」这类绝对化句式，多数是在补某个版本模型的缺陷，模型换代后要么已无必要，要么与后来的指令相互冲突；「再检查一遍」类指令的成本，已经在 Anthropic 报告里被量化；分步指令则是把本该由模型规划的路径写死，模型越强，写死的路径越可能不如它自己找出来的。与之相对，他对硬约束的处理不是从清单里一删了之，而是搬进代码——这正是上一节 Lauren Tan 的主张。

整期最该记住的却是最后一句：「测试这一切。别盲目相信我或 Anthropic。保存副本，做对比测试，看什么对你有效。」[1440s–1492s] 这句话给全期所有数字加上了限定：Anthropic 的 80%、23% 与近 90% 来自主持人转述的报告，DeepMind 成员的 90% 与 40% 来自一位未具名演讲者的自建评测集，Freehand 的 5.1 分与近 50% 来自一篇主持人读到的论文，本站均未独立核实；「每三个月」是主持人的经验值，不是基准。而节目开头转述的两个实验工具——运行 Claude Code 时用 `--system prompt` 换掉系统提示词，或设置 `CLAUDE_CODE_SIMPLE=1` 进入删光系统提示词的 simple 模式 [120s–240s]——恰好就是「自己测」最省事的起点：保存一份当前配置，删掉一半，在同一批任务上对比，再决定下一版 AGENTS.md 里留下什么。

## 这期节目意味着什么

这期节目把三条原本分散的证据——一家实验室对自家 harness 的复盘、一位 DeepMind 成员的自建评测、一篇跨模型的通用 harness 论文——放到了同一条曲线上：模型能力每上一步，围绕它搭建的结构就贬值一分。对行业而言，这意味着「更会用模型」正在从一种专长变成模型的默认能力，就像搜索引擎当年吸收了搜索操作符一样；最先感受到的是以 harness 定制和提示词咨询为业务的公司，其次是把「擅长提示词」写进职位要求的团队。但同一组证据也划出了反面：在能力较弱的模型上，结构仍然是拐杖，Freehand 的翻转点说明「删规则」是一条随能力移动的线，而不是一条放之四海的真理。

对读者来说，更可靠的姿态是把这期节目当作一份检查清单而不是操作指南：每换一代模型，拿自己的任务做一次删减前后的对比，看哪条规则对应的缺陷已经被补上；对不可协商的硬约束，别再往 AGENTS.md 里加一行，而是先问能不能写成一次确定性检查。往后值得盯的信号也很具体：各家第一方 harness 的系统提示词与工具清单是否逐版变薄、新模型发布指南里「删掉旧做法」的条目是否越来越多、低阶模型的下一代会不会跨过翻转点。在这些信号出现之前，主持人最后那句话比任何数字都重要——别盲信任何人，保存副本，自己测。

## 行业机制与启发

以下四条链条均由本期节目的转述内容推出；标注「推断」的部分为主持人未明说、由本文归纳的判断。

### 一、结构性债务有偿还周期，但没有人主动注销

- **变化/信号**：Anthropic 报告称删除 Claude Code 80% 指令后性能未降 [0s–120s]；Boris Cherny 把提示词、技能、系统消息统称为「结构性债务」，并称无提示词时模型「反而更聪明一点」[120s–240s]。
- **直接原因**：这些结构是为纠正或补充旧模型的能力缺口而写的；模型补上缺口后，结构对应的收益归零，成本却留存 [120s–240s]、[240s–360s]。
- **谁获得/失去什么**：获得方是普通用户（更少 token、更少冲突指令）和模型厂商（把技巧吸收为默认能力，降低使用门槛 [360s–480s]）；失去方是以提示词技巧、harness 定制为卖点的人与公司 [960s–1080s]。
- **二阶影响**：提示词工程作为独立技能贬值（主持人的 Google 搜索类比 [360s–480s]）；只增不减的 AGENTS.md 成为质量下降的来源而非保障 [600s–720s]；harness 公司的差异化被模型逐代吞掉（推断）[960s–1080s]。
- **未来观察指标**：各家第一方 harness 的系统提示词长度与工具数量是否逐版变薄；新模型发布指南中「删除/停止使用」条目的占比；harness 初创是否转向多模型编排或垂直场景。
- **对读者的启发**：把 AGENTS.md 当资产负债表管理——每条规则对应一个缺陷，缺陷被补上就注销；主持人给出的频率是每 3–6 个月重置一次 [480s–600s]。

### 二、规则分流：补缺陷的删掉，硬约束的搬进代码

- **变化/信号**：Lauren Tan 主张把规则、边界、围栏「搬进确定性代码、搬进检查」，而不是留在自然语言提示词和 AGENTS.md 里 [960s–1080s]；主持人称这才是「正确的做法」而非例外 [960s–1080s]。
- **直接原因**：自然语言规则既不可靠（模型会失误、会照抄代码库里的反模式 [1080s–1200s]），又随模型代际变化而失效（同一提示词跨模型效果不一 [1320s–1440s]）；确定性检查则可复现、可信任 [1080s–1200s]。
- **谁获得/失去什么**：获得方是把硬约束写进 lint/CI 的工程团队（约束 100% 生效，且不占 token [1200s–1320s]）；失去方是靠「多写规则」维持秩序的做法——规则写得越多，冲突与失效的概率越高（推断）。
- **二阶影响**：代码库质量成为 agent 输出质量的上限——讲者称 2024 年审 3 个 PR、如今约 300 个，agent 会把技术债当作既有模式照抄 [1080s–1200s]；软件工程岗位向「园艺」与「地基设计」偏移（讲者类比）[1080s–1200s]。站内另一篇精读从反面印证：写进 AGENTS.md 的规则违反率 38.1%，两次上下文压缩后升至 84.4%（站内另文口径，非本期内容）。
- **未来观察指标**：仓库里确定性检查的数量与 AGENTS.md 行数之比；agent 生成代码中被照抄的变通写法/废弃代码比例；「对话之外的检查器」类产品是否增多。
- **对读者的启发**：每次想纠正 agent 时先问一句「这能不能写成检查」；只有答案是「不能」时才写进提示词 [1080s–1200s]。

### 三、拐杖与牢笼的翻转点随模型能力移动

- **变化/信号**：微软 Freehand 论文：只给 shell、记忆、仪表的薄 harness，在 11 个前沿设置中平均高 5.1 分、成本低近 50% [960s–1080s]；但「拖累前沿模型的东西正在帮助小模型」，低阶模型上官方 harness 反超 [1200s–1320s]。
- **直接原因**：结构对弱模型是拐杖（补它做不到的事），对强模型是牢笼（限制它自己能做好的事）；翻转点由模型能力决定 [1200s–1320s]。
- **谁获得/失去什么**：获得方是前沿模型用户（可极简到只说目标 [1440s–1492s]）和小模型用户（规范仍有回报）；失去方是同时服务两类模型的多模型 harness 公司——要为每个模型分别设计提示词、技能、记忆，主持人称这是「最难的一份」[1320s–1440s]。
- **二阶影响**：harness 市场可能分化为「薄而通用」与「厚而专用」两端，中间态最难维持（推断）；主持人观察到的「混搭模型性能更好、价格更便宜」会进一步抬高编排难度 [1320s–1440s]。
- **未来观察指标**：下一代低阶模型是否跨过翻转点；官方迁移指南是否从「怎么写规则」转向「删哪些规则」[720s–840s]；多模型 harness 公司的产品是否转向小模型或编排层。
- **对读者的启发**：别按模型名气判断该写多细，用自己的任务做「多写规则 vs. 少写规则」的对比测试 [1440s–1492s]。

### 四、厂商激励决定技巧的半衰期

- **变化/信号**：主持人约一年前称「提示词在不久的将来可能不再是回事」，本期以 Anthropic、DeepMind、微软三组数据作为佐证 [360s–480s]、[840s–1080s]。
- **直接原因**：模型公司的激励是让模型对所有人——而不只是擅长提示词的人——都好用，因此有动力把技巧吸收进默认行为（主持人的 Google 搜索类比）[360s–480s]。
- **谁获得/失去什么**：获得方是不愿学技巧的大多数用户；失去方是把「更会用某个模型」当作职业或业务护城河的人 [960s–1080s]。
- **二阶影响**：以模型使用技巧为核心的培训、咨询与工具面临与搜索操作符教程相似的命运（推断）；企业的差异化必须回到模型之外的东西——数据、代码库质量、确定性检查（推断，与第二条链条相接）。
- **未来观察指标**：提示词工程类岗位与课程需求的变化；官方 harness 是否持续「变薄」；迁移指南是否逐步缩短。
- **对读者的启发**：别把时间投在「精通某一代模型的提示词」上，投在能跨代保值的资产——干净的代码库、确定性检查、可复用的评测集（主持人强调「自己测」[1440s–1492s]）。

## 参考来源

- 节目页：Matthew Berman，「Anthropic NUKED their Agent Instructions (You need to too)」，[https://www.youtube.com/watch?v=wxKtyHbCT1w](https://www.youtube.com/watch?v=wxKtyHbCT1w) （2026-12-10 上传，时长 24 分 52 秒）
- 赞助商产品页（视频简介所列）：[https://x.ai/bot](https://x.ai/bot)
- 节目引用、由主持人转述的内容（本文未直接核对原文）：Boris Cherny 在 YC Startup School 的演讲；Lance Martin 文章「Unhobbling Agent Harnesses」；Google DeepMind 团队成员演讲（节目未给出姓名）；微软论文「Freehand: The bitter lesson comes to agent harnesses」；Lauren Tan 在 AI Engineer 大会的演讲「All code is slop (except mine)」
- 站内相关：
  - [Freehand: The Bitter Lesson Comes to Agent Harnesses 精读](https://inkeast.github.io/MessageDaily/posts/2026-12-02-freehand-agent-harness-paper-reading/)
  - [I Told You Not To: Coding Agents Break Owner Rules They Can Still See 精读](https://inkeast.github.io/MessageDaily/posts/2026-12-09-coding-agents-owner-rules-paper-reading/)
  - [Matthew Berman 演示 Fable 5.2 的「software is dead」](https://inkeast.github.io/MessageDaily/posts/2026-11-10-matt-berman-fable-52-software-dead-demos/)
  - [Matthew Berman 读一周三大开放权重发布与 Anthropic 的「内外差距」](https://inkeast.github.io/MessageDaily/posts/2026-12-08-matt-berman-open-weights-gap-anthropic-internal-rsi-safeguards/)

文中所有主持人与被引用演讲者的口径均为节目中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| 原文 | 校正 | 依据 |
| SpaceX SI | xAI | Grok Bot 为 xAI 产品（视频简介链接 x.ai/bot）；转写「SpaceX SI」疑为 xAI 的误听，讲者所属公司以其自述为准 |
| Boris Cherni did | Boris Cherny did | 公开姓名拼写 Boris Cherny（Claude Code 创始人） |
| Opus four point five | Opus 4.5 | 版本号数字写法统一（站内既有文章写 Opus 4.5） |
| Opus four point six | Opus 4.6 | 版本号数字写法统一（站内既有文章写 Opus 4.6） |
| Opus Five | Opus 5 | 版本号数字写法统一（站内既有文章写 Opus 5） |
| Opus five | Opus 5 | 同上（Opus 5） |
| Gemini 4 Argan here | Gemini 4 Argon here | 模型名官方写法 Gemini 4 Argon（站内既有文章同） |
| from Deep SVE | from DeepSWE | 评测集名称 DeepSWE（站内既有文章同） |
| called, freehand. | called, Freehand. | 论文提出的 harness 名称 Freehand（站内既有文章同） |
| the freehand research paper | the Freehand research paper | 同上（Freehand） |
| using a cognition or a factory, they | using Cognition or Factory, they | 语境：两家为多模型构建 harness 的公司 Cognition 与 Factory（站内既有文章同） |
| don't use m dashes | don't use em dashes | 排版术语 em dashes（破折号） |
| agents. Md because | AGENTS.md because | 文件名 AGENTS.md（站内既有写法），转写把扩展名切开 |
| agents.md | AGENTS.md | 文件名 AGENTS.md（站内既有写法） |
| cloud.md file | CLAUDE.md file | 文件名 CLAUDE.md（站内既有写法） |
| Claude.md file | CLAUDE.md file | 文件名 CLAUDE.md（站内既有写法） |
| the thing you wanted, but as | the thing you wanted, but | 跨段断句：下段首为 As these models get better，转写多出一个 as |
| rethink the memory that. | rethink the memory that | 跨段断句：下段首为 You're saving，原文为 rethink the memory that you're saving |
| You're saving. These are all things | you're saving. These are all things | 同上（跨段续句，改小写） |
| guarantee that things. | guarantee that things | 跨段断句：下段首为 That you want，原文为 guarantee that things that you want |
| That you want, the ways that you want it | that you want, the ways that you want it | 同上（跨段续句，改小写） |
| Gemini 4 Carbon from an eval task | 保留原文 | 保留原文：站内 Freehand 精读中 Gemini 4 Carbon（TB4 设置）与 Gemini 4 Argon 为并存的两个模型名，不改为 Argon |
| All code is slop, parentheses except mine | 保留原文 | 保留原文：讲者朗读标题时口述 parentheses，标题为 All code is slop (except mine)，非误听 |
| Lauren Tan, Potato, one of the leaders | 保留原文 | 保留原文：Potato 为节目口播中的称呼，疑为其网名，不展开 |
| like dash dash system prompt and set | 保留原文 | 保留原文：讲者口述的 CLI 参数（转写为 dash dash system prompt），实际拼写无法在本次核实，正文写作 --system prompt |
| its own memory, and a meter, and let it decide | 保留原文 | 保留原文：meter 站内 Freehand 精读译作「仪表」（每回合向模型报告开销的计量脚注） |
| Claude Code simple equals one | 保留原文 | 讲者口述的环境变量（CLAUDE_CODE_SIMPLE=1）按口语保留 |
| Lance Martin | 保留原文 | 讲者称其为 Anthropic 技术团队成员、文章 Unhobbling Agent Harnesses 作者，按讲者口径保留 |

## 转写原文（修正版）

[0s - 120s]

So the team that builds Claude Code just put out a report showing that they deleted 80% of all of the instructions that they used to give to Claude Code, and performance didn't drop. And they're also telling everybody else to do the same. And it turns out there's a lot to learn from this report and how to improve your AI usage. It turns out as these models get better, you actually have to just give them less rules and less structure, and they will just know what to do. And so prompts like "make no mistake" and "double check your work" and all of these rules and techniques that we've used in the past to try to get previous generation models to perform a lot better are basically no longer needed. And in fact, not only are they no longer needed, they are actually hurting your performance. And so I'm going to show you all of the insights from this report. I'm going to show you a bunch of examples of other companies and other AI leaders doing the same thing and seeing incredible results. And so get ready to delete your prompts. But there's actually one big exception to this rule that Lauren Tan from xAI described in her recent essay, where actually having strict rules is a good thing. So I'm going to tell you about that later in the video. So let's start with what we're even talking about. When you're working with AI, there are a number of different things that you're actually adjusting. Things like your prompt, the memory, the harness, the context that you feed the model, and all of this lets the model understand exactly what you want done. But as these models get better, generation after generation, the amount of rules and techniques that you have to use to get them to perform really well goes down significantly. In fact, based on this recent paper by Anthropic, they have deleted 80% of all of their instructions, and performance didn't drop at all. And this isn't a new phenomenon either. Boris Cherny, who was the original

【译】开发 Claude Code 的团队刚刚发布了一份报告，显示他们删除了过去给 Claude Code 的全部指令中的 80%，而性能并没有下降。而且他们还在告诉所有人都这么做。事实证明，从这份报告里能学到很多东西，能帮你改进 AI 的使用方式。事实证明，随着这些模型变得越来越好，你其实只需要给它们更少的规则、更少的结构，它们自己就知道该怎么做。所以像“不要犯错”、“仔细检查你的工作”这类提示词，以及我们过去用来让上一代模型表现得更出色的所有这些规则和技巧，基本上都不再需要了。而且事实上，它们不仅不再需要，实际上还在损害你的性能。所以我会给你展示这份报告里的全部洞见。我会给你展示一堆例子，看看其他公司和其他 AI 领袖是怎么做同样的事情并看到惊人结果的。所以，准备好删掉你的提示词吧。不过这条规则其实有一个很大的例外，是 xAI 的 Lauren Tan 在她最近的文章里描述的——在那种情况下，有严格的规则其实是件好事。这个我会在视频后面再讲。那么我们先从“我们到底在说什么”开始。当你和 AI 协作时，你实际在调整的是许多不同的东西：比如你的提示词、记忆、harness（智能体框架）、你喂给模型的上下文，而所有这些都让模型准确理解你想让它完成什么。但随着这些模型一代一代变得更好，你要让它们表现得真正出色所必须使用的规则和技巧的数量会显著下降。事实上，根据 Anthropic 最近发布的这篇文章，他们已经删除了全部指令中的 80%，而性能完全没有下降。而且这也不是什么新现象。Boris Cherny，这位最初的

[120s - 240s]

Creator of Claude Code said the same thing months ago. So let's go through this paper, and I'm going to break it all down for you. So before we get into the most recent report from Anthropic, which just came out, I want to show you a talk that Boris Cherny did. He is the original creator of Claude Code. He's still the leader of Claude Code, and this was from a talk that he gave at YC's Startup School about four months ago. We change the set of tools all the time. We change the prompts for the tools all the time, and the reason is every model is very different. So something that you did for one model maybe three months ago, it just might not translate at all to the next model. And so one thing about Opus 5 is it's just really intelligent, and a lot of the stuff in the system prompt was correcting for these behaviors that the model should have known, but it didn't. Now Opus 5 just does it. So yeah, we deleted 80% of the system prompt. You can actually try deleting the rest of it too. So when you run Claude Code, you can just do like dash dash system prompt and set whatever system prompt you want if you want to experiment with it. And another thing that you can try is simple mode. So this is actually this kind of undocumented feature. If you do Claude Code simple equals one like this environment variable, and then you run Claude, it'll delete all the system prompts, including from the tools. And we actually use this as a sort of ablation to figure out is the prompt useful. And what's interesting is that the model is actually a little bit more intelligent without these prompts. As you're developing your prompts, as you're developing your skills, your system messages, even the products that you're using, all of that is structural debt. You are essentially writing all of these things because you're trying to correct or supplement a model that previously just didn't have the capabilities to do the thing you wanted, but

【译】Claude Code 创造者几个月前就说过同样的话。那我们来过一遍这篇文章，我会把它全部拆解给你听。在进入 Anthropic 刚刚发布的最新报告之前，我想先给你看 Boris Cherny 做过的一次演讲。他是 Claude Code 的最初创造者，现在仍然是 Claude Code 的负责人，这是大约四个月前他在 YC 的 Startup School 做的一次演讲。“我们一直在改工具集，也一直在改各个工具的提示词，原因是每个模型都非常不一样。你对某个模型在大概三个月前做的某件事，可能根本迁移不到下一个模型上。关于 Opus 5 有一点，就是它真的非常聪明，系统提示词里有很多内容其实是在纠正那些模型本该知道、但当时并不知道的行为。现在 Opus 5 直接就会做了。所以是的，我们删掉了 80% 的系统提示词。你其实也可以试着把剩下的也删掉。运行 Claude Code 的时候，你可以直接用 dash dash system prompt（--system-prompt）来设定任何你想要的系统提示词，如果你想实验一下的话。另一个你可以试的是 simple mode（简单模式）。这其实是个没写进文档的功能。如果你像这样设置 Claude Code simple 等于 1 这个环境变量，然后运行 Claude，它就会删掉所有的系统提示词，包括来自工具的系统提示词。我们实际上把这当成一种消融实验，来判断提示词到底有没有用。有意思的是，没有这些提示词，模型实际上还更聪明一点。当你在开发提示词、开发技能、系统消息，甚至你在用的产品时，所有这些都是结构性债务。你写这些东西，本质上是因为你在试图纠正或补充一个模型，它以前就是没有能力做你想让它做的事，但是

[240s - 360s]

As these models get better, and as the model labs continue to learn more about how users use them and where the gaps are, you have to do that less and less. And so, at the time of this talk, people heard this and thought, "Yeah, it's probably right." But now we actually have the hard data. Anthropic published a report showing exactly how important deleting things is. And by the way, this is all akin to something called the bitter lesson, which basically states human heuristics, handwritten rules, will never be as good as a pure AI model that just continues to scale up. And we're seeing the same thing right now. So here's an article from Lance Martin, who is a member of the technical staff at Anthropic, and this article is called "Unhobbling Agent Harnesses." And it is so interesting. It starts with agent harnesses need to balance adding structure with getting out of the model's way. And so, in this article, he is specifically talking about harnesses. But for people like us who might not be building our own harness, we can actually still learn quite a bit because this applies to prompts. It applies to the context that we give the model. It applies to the AGENTS.md file, which we have probably all just continued to update year after year. And he says right here, harness engineering often involves adding structure, such as prescriptive instructions, to patch model limitations or fix observed agent failures. But as models get more capable, it's important to get out of their way by removing structure that is no longer helpful. A perfect example of this that you might already be still doing, which I was doing until recently, is just telling the model to check its work. Like, hey, you've completed some task for me. Now go ahead, check your work. Make sure it's all right. But it turns out these models now do that natively. Like they understand to check their own work. You no longer have to tell it to do that. And so.

【译】随着这些模型变得更好，随着各家模型实验室不断加深对用户如何使用它们、差距在哪里的了解，你需要做这种事的次数就越来越少了。所以在那次演讲的时候，大家听了觉得，“嗯，大概是对的。”但现在我们真的有了硬数据。Anthropic 发布了一份报告，确切地展示了删除东西到底有多重要。顺便说一下，这一切都很像所谓的苦涩教训（The Bitter Lesson），它基本上是说：人类的启发式方法、手写的规则，永远比不上一个纯粹靠持续扩大规模的 AI 模型。而我们现在看到的就是同样的事。这是 Lance Martin 的一篇文章，他是 Anthropic 的技术团队成员，这篇文章叫《Unhobbling Agent Harnesses》（给智能体 harness 松绑），非常有意思。它的开头是：智能体 harness 需要在“增加结构”与“不妨碍模型”之间取得平衡。在这篇文章里，他具体讨论的是 harness。但对于我们这些可能不会自己构建 harness 的人来说，我们其实仍然能学到不少东西，因为这同样适用于提示词，适用于我们给模型的上下文，适用于 AGENTS.md 文件——我们大家可能都年复一年地一直在更新这个文件。他就在这里写道：harness 工程往往涉及添加结构，比如规定式指令，来修补模型的局限或修复观察到的智能体失败。但随着模型能力越来越强，重要的是通过移除不再有帮助的结构来给它们让路。一个完美的例子——你可能到现在还在这么做，我自己直到最近都在这么做——就是叫模型检查自己的工作。比如，嘿，你帮我完成了个任务，现在去检查一下你的工作，确认一切没问题。但

[360s - 480s]

By telling it to do that, it's actually quite wasteful. Not only just in the tokens you're using to tell it to do it, but by having it redo all of its work, it's not really gaining anything, and you are burning all of those additional tokens. So, starting with the Opus 5 release, it began to check their own work without being asked to do so. And I want to pause for a second. A lot of people called me crazy, probably about a year ago, when I said prompting is probably not going to be a thing in the near future. Like being really good at prompting is not a skill set that I would invest my own time in. And I think this is all very related because the model companies are incentivized to make the models as good as possible for everybody, not just people who are really good at prompting. And so there's an analogy to be drawn from Google Search. In the early days of Google Search, it took a skill set. You actually had to know how to use Google Search. You had to know how to use some of their operators during search to get the best search results. But Google was incentivized to make search as good as possible for the least skilled searchers out there, and that's what we're seeing here now. And so they actually show what this is going to cost. So here's the harness for Claude. Now we are keeping in the prompt to double check your work. It repeats all of those tool calls, and then what we're seeing here is it actually costs about twenty three percent more for a given task, and they say right here without any gain in performance. Same thing with long horizon tasks. So earlier Claude models were less reliable at long horizon tasks. This could be mitigated with harnesses that added structure, such as prompting Claude to review intermediate actions or work stages to steer its next decision. Okay, so it did that with Opus 4.5. Great. They even added an evaluator agent to test the app after each build stage. But when they got to Opus 4.6, we moved this evaluator from the intermediate build stages.

【译】你去告诉它这么做，其实相当浪费。不只是你用来让它这么做所花掉的 token，还在于让它把所有工作重做一遍，它其实什么也没得到，而你却在白白烧掉所有这些额外的 token。所以，从 Opus 5 发布开始，它不用你要求就开始自己检查工作了。我想稍微停一下说点题外话。大概一年前，当我说提示词工程在不久的将来可能就不会再是个东西的时候——也就是说，“非常擅长写提示词”不是我会投入自己时间去培养的技能——很多人说我疯了。我觉得这些都非常有关系，因为模型公司的激励是让模型对尽可能所有的人都好用，而不只是对那些真正擅长写提示词的人。所以这里可以拿 Google 搜索来做个类比。在 Google 搜索的早期，它是需要一套技能的。你真的得知道怎么用 Google 搜索，得知道在搜索时怎么用它们的一些操作符才能得到最好的搜索结果。但 Google 的激励是让搜索对技能最差的用户也尽可能好用，而我们现在在这里看到的就是这种情况。他们确实展示了这么做的代价。这是 Claude 的 harness。现在我们在提示词里保留了“仔细检查你的工作”。它把所有那些工具调用都重复了一遍，而我们在这里看到的是，对于给定任务，它实际上多花了大约 23% 的成本，他们就在这里写道，性能没有任何提升。长程任务也是一样。早期的 Claude 模型在长程任务上不太可靠。这一点可以通过添加了结构的 harness 来缓解，比如提示 Claude 审查中间动作或工作阶段，来引导它的下一个决策。好，他们在 Opus 4.5 上就是这么做的。很好。他们甚至加了一个评估智能体，在每个构建阶段之后测试应用。但到了 Opus 4.6，我们把这个评估智能体从中间的构建阶段移走，

[480s - 600s]

To a single work completion check of the final application, but with all of that, what they saw with a reviewer is it cost almost ninety percent more per task. And again, now it's no longer adding any benefit, so there's really not a lot of point to doing it, and you're just wasting tokens. In fact, one of my favorite features for a while was slash goal, and that just told the model to continue working until some goal was met, and you needed that additional structure, that slash goal, to actually get it to work for a long time. But then I started to notice, even when I didn't use slash goal, it would just reach that goal. I would just have to describe in the prompt, "Hey, your goal is to you know improve app load speed by fifty percent," and it would just continue to work because now the models knew how to do that. And so I found myself using slash goal less and less, and not even realizing it, which is funny because again, it was one of my favorite features. I think one of the best examples of this was before chain of thought became a thing. Remember, there was a time before the o1 model by OpenAI where I, in my prompts, you can go back and look at my videos for this. I would say, think through your reasoning step by step, and simply by adding that to the prompt, the model would take its time. It would think through things step by step, and better output would come from that. And then with o1, the chain of thought was built in. I no longer had to say that; it was just part of how the model behaved. And we're seeing this pattern over and over again. So that is why my recommendation to you is every six months, or really probably at this point every three months, you should basically just throw out all of your preconceived notions about a model and start over. And that means delete your sophisticated prompts, delete your AGENTS.md file, rethink what context you're providing the model, rethink the memory that

【译】改成只对最终应用做一次工作完成检查，但即便做了这些，他们用审查者时看到的是每个任务成本多了将近 90%。再说一次，现在这已经不再带来任何好处了，所以真的没什么必要这么做，你只是在浪费 token。事实上，有一阵子我最喜欢的功能之一就是 /goal 命令，它的作用就是让模型持续工作直到某个目标达成，而你需要这种额外的结构——/goal 命令——才能真正让它长时间工作下去。但后来我开始注意到，即使我不用 /goal，它也会直接达成那个目标。我只需要在提示词里描述，“嘿，你的目标是，比如说，把应用加载速度提升 50%，”它就会继续工作下去，因为现在的模型已经知道该怎么做了。所以我发现自己用 /goal 用得越来越少，甚至都没意识到，这挺好笑的，因为再说一次，它曾是我最喜欢的功能之一。我觉得这方面最好的例子之一是在思维链流行起来之前。还记得吗，在 OpenAI 的 o1 模型出来之前有那样一段时期，我在提示词里——你们可以回去看我的视频来证实——会写“一步一步地想清楚你的推理”，而仅仅是在提示词里加上这句话，模型就会放慢节奏，一步一步地把事情想清楚，更好的输出就由此而来。然后到了 o1，思维链是内置的，我不用再那么说了，它就是模型行为方式的一部分。我们一次又一次地看到这种模式。所以这就是为什么我给你的建议是，每六个月——其实到了现在大概应该是每三个月——你基本上应该把你对某个模型的所有先入之见全部扔掉，从头开始。这意味着删掉你那些精巧的提示词，删掉你的 AGENTS.md 文件，重新思考你在给模型提供什么上下文，重新思考你正在保存的

[600s - 720s]

you're saving. These are all things that every three months you just have to do again. And deleting your system message, deleting your AGENTS.md doesn't just help because the new models are going to be better at understanding what you want without having to explicitly tell it. But also, if you have this file or set of files that just grows over time, you might actually have conflicting instructions in them. Like at one point in your development history or your usage of AI, you may have wanted the model to give you really short and simple explanations. But maybe the model changed, and now you're like, oh, this is too simple. I actually want a little bit more information. And you forget to delete the previous instruction saying, hey, give me concise answers. And now you add a new instruction saying, give me more sophisticated responses. And those things are conflicting, and that's actually going to cause problems for the model. You're going to get lower quality outputs from the model because of those conflicts in the very file you're using to try to get the model to perform better. And one of the products that I use that I am trying out all of these techniques in is Grokbot, and I absolutely love it. And they're also the sponsor of today's video. I literally use Grokbot all day, every day, and now it is available in both Slack and Teams. So when someone asks Grokbot to do something, it has the context of the entire conversation that you've already had. Let me show you what that looks like. Say you're on a call planning a launch. Marketing has picked the audience. Sales has come up with all of the potential objections, and someone says, we should put this in a deck. Of course, at that moment, everybody's looking at each other trying to figure out who's actually going to get it done. But now you have Grokbot. You can invite Grokbot to that call and give it a specific task: draft three slides for the client. Who are we trying to reach? What do they care about? And what are the next steps? Grokbot will start building those slides while you're still on the call, and it'll post updates to Slack or Teams as soon as it's ready. And you could do the same thing with Google Docs or Pages.

【译】记忆。这些都是每三个月你就得再做一遍的事情。删掉你的系统消息、删掉你的 AGENTS.md 之所以有帮助，不仅仅是因为新模型会更擅长理解你想要什么，而不需要你明确说出来。还因为，如果你有这样一个或一组随时间不断增长的文件，里面很可能真的存在相互冲突的指令。比如在你的开发历史或 AI 使用过程的某个时刻，你可能曾希望模型给你非常简短简单的解释。但也许模型变了，现在你觉得，哦，这太简单了，我其实想要多一点信息。而你忘了删掉之前那条“嘿，给我简洁的回答”的指令，现在又加了一条新指令说“给我更深入的回答”。这些东西是冲突的，而这真的会给模型带来问题。你会从模型那里得到质量更低的输出，原因就是这些冲突，而它们恰恰就在你用来试图让模型表现更好的那个文件里。我在其中实践所有这些技巧所用的产品之一就是 Grokbot，我非常喜欢它。他们也是今天视频的赞助商。我真的每天一整天都在用 Grokbot，现在它在 Slack 和 Teams 里都能用了。当有人让 Grokbot 做某件事时，它拥有你们之前整段对话的上下文。让我给你看看那是什么样子。假设你在一次电话会议里策划一场产品发布。市场部已经选定了受众，销售部已经列出了所有潜在的反对意见，然后有人说，我们应该把这个做成一份演示文稿。当然，在那一刻，大家都在面面相觑，想弄清楚到底谁来把这事搞定。但现在你有了 Grokbot。你可以把 Grokbot 邀请进那通电话，给它一个具体任务：为客户起草三页幻灯片。我们想触达的是谁？他们关心什么？下一步是什么？Grokbot 会在你还在通话的时候就开始做那些幻灯片，一旦做好就会把更新发布到 Slack 或 Teams。你用 Google Docs 或 Pages 也可以做同样的事。

[720s - 840s]

Or basically anything else, and if you want to try this, I'll drop a link down below. And a goal for you: pick one meeting this week, invite Grokbot to it, and have it get one thing done for you. You will be impressed. And by the way, every time a new model drops, the company that releases the model typically publishes a report about how to get the most out of the model, because every model is different. And so here's an example. This was from a couple months ago, but this is when Astra first came out, and they were like, okay, here are a bunch of things that you may have previously done, but now here's how you should do them with the new model. And it can be as simple as previous models liked to know what not to do, so you know, don't write comments in the code, or don't use em dashes, and now it's better to tell them what you do want them to do, because they have so much focus on the negative. If you just mention it once, it kind of throws the model off completely. So here's a few examples. Be clear about when it applies. So previously, you might have said use when working with databases. Now use when adding or changing a migration or reviewing its rollout. Okay, so here's another one. Before you may have said before every edit, read architecture.md, database.md, and deployment.md, putting a ton of additional tokens in your context window. But now use architecture.md for service boundaries, database.md for schema changes, and deployment.md when preparing a deployment. So you're not saying, hey, here's everything you have available, use it. Rather, you're saying for this task that you're doing for me, here's what to use, and you're being much more explicit. And this was a few months ago, and I expect now you don't even need to do that. Here's another example from one of the team members at Google DeepMind that basically said the same thing. So how much of the harness helps, and how much of it is in the way? And what he's going to talk about is basically he deleted 90% of his harness. Let's watch.

【译】或者基本上任何别的东西都可以，如果你想试试这个，我会在下面放一个链接。给你定个目标：这周挑一个会议，把 Grokbot 邀请进去，让它帮你搞定一件事。你会被惊艳到的。顺便说一下，每次有新模型发布，发布这个模型的公司通常会发一份关于如何最大程度发挥这个模型的报告，因为每个模型都不一样。这里就有一个例子。这是几个月前的，是 Astra 刚出来的时候，他们大概是说，好，这里有一堆你以前可能做过的事，但现在用新模型你应该这么做。它可以简单到这种程度：以前的模型喜欢知道什么不该做，比如说，不要在代码里写注释，或者不要用破折号（em dash），而现在更好的做法是告诉它们你确实想让它们做什么，因为它们对否定的东西关注太多了。你只要提一次，就有点会把模型完全带偏。这里有几个例子。“要明确说明它适用于什么时候。”所以以前你可能会说“在处理数据库时使用”。现在则是“在新增或修改数据库迁移、或审查迁移的上线过程时使用”。好，这是另一个。以前你可能会说“每次编辑前，先读 architecture.md、database.md 和 deployment.md”，往你的上下文窗口里塞进大量额外的 token。但现在，处理服务边界时用 architecture.md，改 schema 时用 database.md，准备部署时用 deployment.md。所以你不是在说“嘿，这是你可用的所有东西，去用吧”，而是在说“针对你为我做的这个任务，用这些”，而且你说得明确得多。这是几个月前的了，我预计现在你甚至都不需要这么做了。还有一个例子，来自 Google DeepMind 的一位团队成员，说的基本上是同一件事：harness 里有多少是在帮忙，又有多少是在碍事？他接下来要讲的，基本上就是他删掉了自己 90% 的 harness。我们来看看。

[840s - 960s]

And to find that out, I was running a lot of different evaluations, a lot of different agent harnesses with a lot of different tools. And one example I like to show here, which was done with Gemini 4 Carbon from an eval task from DeepSWE, is like, okay, what happens if I provide my existing coding agent tools with read, write, search, grep, and my bash only tool? And I think you can pretty clearly see that the top line is taking a lot of more tokens, a lot of more turns, and a lot of more times to achieve the same task. And what stands out really well is that okay, reading is done in parallel in the beginning, but as soon as we start going into making code changes, we see that same behavior that the model is making turn by turn a single edit, which of course consumes a lot of time and a lot of tokens. So I have my own eval set of around 350 tasks for coding, knowledge work, and terminal commands, all run with Gemini 4 Argon here and four different agent harnesses. So what he ended up finding is that basically all the scores were the same after removing all of these custom written tools and just saying, hey, you now have access to bash, and bash is just a terminal language. But the tokens differed by 40%, which means it was way more expensive to specify all the things the model should do rather than letting it just figure out what to do. And so you're probably seeing a pattern here. All the labs are figuring this out right now, and this is going to help you. You are going to be on the cutting edge by knowing this. Here's a research paper that was just published by Microsoft saying the same thing. Look at what this is actually called, Freehand. The bitter lesson, which we talked about, comes to agent harnesses. The bitter lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. So

【译】为了弄清这一点，我跑了很多不同的评测，用了很多不同的智能体 harness（智能体框架），配了很多不同的工具。我在这里喜欢展示的一个例子，是用 Gemini 4 Carbon 在 DeepSWE 的一个评测任务上做的：好，如果我给我现有的编码智能体工具提供 read、write、search、grep，再加上仅 bash 工具，会发生什么？我想你可以相当清楚地看到，上面那条线要花多得多的 token、多得多的轮次、多得多的时间才能完成同一个任务。而真正非常突出的一点是：读取操作在一开始是并行进行的，但一旦我们开始做代码修改，就会看到同样的行为——模型一轮接一轮、每轮只做一处编辑，这当然要消耗大量时间和大量 token。所以我有自己的评测集，大约 350 个任务，涵盖编码、知识工作和终端命令，全部用这里的 Gemini 4 Argon 跑，配四种不同的智能体 harness。所以他最终发现的是：在移除所有这些手写的定制工具、只说一句"嘿，你现在可以用 bash 了，而 bash 只是一种终端语言"之后，所有得分基本上都一样。但 token 却相差了 40%，这意味着，把模型该做的每件事都明文规定好，比让它自己琢磨该怎么做要贵得多。所以你可能已经看出一个规律了。所有实验室现在都在弄明白这一点，而这会帮到你。知道这一点，你将站在最前沿。微软刚刚发表了一篇研究论文，说的是同一件事。看看它实际上叫什么——Freehand。我们之前谈过的苦涩教训（The Bitter Lesson），如今降临到智能体 harness 上。苦涩教训认为：我们内置到 AI 系统里的知识起初有帮助，最终会被通用方法所超越。所以

[960s - 1080s]

They developed a new harness called Freehand, which is a general-purpose harness built on one rule. Give the model a shell, its own memory, and a meter, and let it decide everything else. Across five domains and three frontier model families, Freehand is better, cheaper, and faster at the same time. It outscores the first-party harness of every model, Codex, Claude Code, and Gemini CLI in all eleven settings by 5.1 points on average and nearly a 50% lower cost. So this is a very thin harness, and I just think we're going to keep seeing that. And this has ramifications in so many different realms, not only how you and I should be using these models, but also what companies are going to be doing. Like if you're building an agent harness company and that's your entire business, like what do you do? As these models get better, they're just eating into your differentiation. And I also kind of this is maybe for another video, but it seems like this pattern is going to apply to pretty much everything. The models get better, and any kind of expertise or differentiation you had as a business gets eaten up by the model. And then I want to bring it back to that one exception, and I wouldn't even call it an exception. This is just the right way of doing things. And this is Lauren Tan, Potato, one of the leaders of the Grokbot product at xAI. And what she says is, rather than just removing rules and removing boundaries and fences, whatever you want to call it, instead of removing them completely, you should be moving them into deterministic code. You should be moving them into checks out of prose, out of natural language prompts and AGENTS.md files, and all of that. Move it out of there and move it into deterministic checks so you can guarantee that things

【译】他们开发了一个叫 Freehand 的新 harness，这是一个通用 harness，建立在一条规则之上：给模型一个 shell、它自己的记忆和一个计量器（meter），其余一切都由它自己决定。在五个领域和三个前沿模型系列上，Freehand 同时做到了更好、更便宜、更快。它在全部十一种设置中都胜过每个模型的官方（第一方）harness——Codex、Claude Code 和 Gemini CLI——平均高出 5.1 分，成本还低近 50%。所以这是一个非常薄的 harness，而我认为我们会不断看到这种情况。这在非常多不同的领域都有影响，不仅是你我该如何使用这些模型，还有各个公司将要怎么做。比如你在做一家智能体 harness 公司，而这就是你的全部业务，那你该怎么办？随着这些模型变得更好，它们就在不断蚕食你的差异化。而且我还有点——这也许该另做一期视频——但看起来这个规律几乎会适用于一切。模型变得更好，而你作为一家企业拥有的任何专长或差异化都会被模型吃掉。然后我想回到那一个例外——我甚至不愿称它为例外，这不过是正确的做事方式。这是 Lauren Tan（网名 Potato），xAI Grokbot 产品的负责人之一。她说的是：与其只是移除规则、移除边界和围栏——随你怎么称呼——与其把它们完全去掉，你应该把它们移到确定性代码里。你应该把它们移到检查项里：从散文式的文字、从自然语言提示词和 AGENTS.md 文件等等里面拿出来。把它从那里移出来，移到确定性检查里，这样你就能保证，那些

[1080s - 1200s]

that you want, the ways that you want it, are not susceptible to mistakes by the model. And so this talk she did at AI Engineer recently. It's titled "All code is slop, parentheses except mine." So let's see what she says. And it just so happens that your codebase is one of the largest inputs. So whenever you're correcting your agent, think about how you can make that a deterministic check instead of adding another line to your rules or your AGENTS.md because it's far more reproducible when it's in code and it lets you trust it more. And the analogy that I like to use is that your codebase is kind of like a garden. You know, code used to arrive a few pull requests at a time, and I remember going into work in 2024 and reviewing the three pull requests that my colleagues wrote. Colleagues wrote, and today that number is more like 300. So you know, every engineer is now a team of hundreds or even thousands of agents, and code is arriving so rapidly that it almost feels like a continuous stream, and it almost feels organic, like a living thing. And in this analogy, your codebase, the constraints that you impose, the guardrails that you put up, are the concrete foundations that the new code that your agents write grow around, just like the building in this picture. And so in many ways, the job of being a software engineer is kind of becoming like gardening, because code is the biggest input for agents. It means that any workarounds, anti-patterns, deprecated code, tech debt, it's now likely to be just copied by the next agent since it looks like the established pattern in your codebase. And it's like you have some weeds or pests growing in your garden, and then they spread everywhere before you know it. So you want to make your codebase as pristine as possible so that agents are always copying the good stuff. So her point is, rather than taking the mistakes that you find in the model or the shortcomings that you find in

【译】你想要的东西、你想要的方式，不会受模型失误的影响。这是她最近在 AI Engineer 大会上做的一个演讲，标题是《所有代码都是垃圾（slop）——除了我的》。我们来看看她怎么说。「而恰好你的代码库就是最大的输入之一。所以每当你纠正智能体的时候，想想怎样才能把那变成一项确定性检查，而不是再往你的规则或 AGENTS.md 里加一行，因为写成代码要可复现得多，也能让你更信任它。而我喜欢用的类比是，你的代码库有点像一座花园。你知道，代码过去一次只到几个 PR（拉取请求），我记得 2024 年去上班时，审阅同事们写的那三个 PR。而今天这个数字更接近 300。所以你要知道，现在每位工程师都是一个由数百甚至数千个智能体组成的团队，代码到来得如此之快，几乎感觉像一条连续不断的流，几乎感觉是有机的，像一个活物。在这个类比里，你的代码库、你施加的约束、你竖起的护栏，就是智能体写出的新代码在其周围生长的混凝土基础，就像这张图里的建筑。所以在很多方面，软件工程师这份工作正变得有点像园艺，因为代码是智能体最大的输入。这意味着任何变通写法、反模式、弃用代码、技术债，现在都很可能被下一个智能体原样照抄，因为它们看起来就是你代码库里既定的模式。这就像你的花园里长了一些杂草或害虫，不知不觉间它们就蔓延得到处都是。所以你要让代码库尽可能干净整洁，这样智能体复制的就始终是好的东西。」所以她的观点是：与其把你在模型中发现的错误，或你发现的模型缺陷，

[1200s - 1320s]

Model and putting them into an AGENTS.md or your CLAUDE.md file or anything, any of the instructions that you're giving the model. Rather than doing that, you should have deterministic checks in your codebase. You should have things that you know 100% of the time will accurately verify the thing that you're trying to accomplish, and then that will prevent that mistake from accidentally propagating throughout your codebase and then future generations of models that you use. However, there is an actual exception, and I want to bring it back to the Freehand research paper by Microsoft. You probably all intuitively know this, but I'm going to say it anyways. The same thing that is hobbling the frontier models is actually helping the smaller models. So if you download an open source small model or you're using a closed source smaller, less capable model, all of those handwritten instructions that you're giving it, all of the overspecified prompts, they're helping the model do better. And you can kind of think of it as a singular timeline of model performance, where the smaller model, the less performance model, is one or multiple generations behind the absolute frontier. And so if the absolute frontier, Fable 5.2 now does not require you to overspecify everything, but Opus 5 did, and maybe those smaller models are at Opus 5 performance today, you still have to specify. So just keep that in mind. Smaller models, less capable models, all of that overspecification is still good. And that reminds me, another tip I have for you is you probably want different AGENTS.md files and different prompts and different skills for different models, different model families, because they all behave differently. How you prompt them should change.

【译】写进 AGENTS.md 或你的 CLAUDE.md 文件，或任何其他东西——任何你给模型下达的指令里；与其那样做，你应该在代码库里设置确定性检查。你应该有一些你确信 100% 能准确验证你想达成之事的东西，这样就能防止那个错误在你的代码库里意外扩散，进而扩散到你日后使用的后代模型。不过，确实存在一个真正的例外，我想回到微软那篇 Freehand 研究论文。你们大家可能都凭直觉知道这一点，但我还是要说。正在拖累前沿模型的同一样东西，实际上却在帮助小模型。所以如果你下载了一个开源小模型，或者你在用一个闭源的、更小、能力更弱的模型，那么你给它的所有那些手写指令、所有过度规范的提示词，都在帮助这个模型做得更好。你可以把它想成一条单一的模型性能时间线：较小的模型、性能较低的模型，落后于绝对前沿一个或多个世代。所以，如果绝对前沿——Fable 5.2 现在已经不需要你把一切都过度规范，但 Opus 5 需要，而也许那些较小的模型今天正处于 Opus 5 的水平，那你就仍然必须加以规范。所以记住这一点：较小的模型、能力较弱的模型，所有那些过度规范仍然是有益的。这提醒了我，我还有另一条建议给你：你很可能需要针对不同的模型、不同的模型系列，使用不同的 AGENTS.md 文件、不同的提示词和不同的技能，因为它们的行为各不相同。你提示它们的方式应该随之改变

[1320s - 1440s]

Based on what model you're using, and this is why I actually think multi-model harnesses actually have the hardest job of all. So if you're using Cognition or Factory, they build their own harness for multiple models, and especially if you're using multiple models in coordination from different model families, from within the same family, that's actually a really hard job because you have to design prompts and skills and memory and context engineering generally to fit each individual model because that same prompt doesn't work across all models as well. And then when you start mixing and matching models in the same task, it becomes even more difficult. But when you mix and match models, you actually what I have found get better performance for a cheaper price. All right, so what does this actually mean for you? If you're an everyday user of AI, rethink your prompts completely. If you're using a new model every three months, just throw out your kind of tried and true prompting patterns that you've used. Just throw them out. Start again. Figure out what works. Learn the new model. It's almost like building a relationship with the model. You're figuring out like what is it like? What is it not like? How should I talk to it? How should it talk to me? These are all things that you have to redevelop every single time a new model comes out. I can't stress that enough. If you're a builder, if you're writing code, every single line of your system prompt, every single line of your regular prompt, these are all costing you tokens. And so if you can test throwing them out, test moving some of those to deterministic checks. If you know you like a certain pattern in your code base, put it in a deterministic check. Don't rely on the prompt or other natural language methods to enforce what you want. If you're building a harness based on weaknesses from

【译】——取决于你在用哪个模型。这也是为什么我确实认为多模型 harness 的工作是所有人里最难的。所以如果你在用 Cognition 或 Factory，他们为多个模型构建自己的 harness——尤其是当你在协调使用来自不同模型系列、或同一系列内的多个模型时，那真的是一件非常难的工作，因为你必须为每个单独的模型设计提示词、技能、记忆，以及总体上的上下文工程，因为同一条提示词并非在所有模型上都同样管用。而当你开始在同一个任务里混搭模型时，就变得更加困难。不过混搭模型时，据我的经验，你实际上能以更便宜的价格获得更好的性能。好，那么这对你到底意味着什么？如果你是 AI 的日常用户，彻底重新思考你的提示词。如果你每三个月就换用一个新模型，那就把你一直用的那些久经考验的提示词模式扔掉。直接扔掉。从头开始。弄清什么有效。学习这个新模型。这几乎像是和模型建立一段关系。你在摸索它是什么样的？它不是什么样的？我该怎么跟它说话？它该怎么跟我说话？每一次新模型出来，这些全都是你必须重新摸索的东西。这一点我怎么强调都不为过。如果你是开发者，如果你在写代码，你系统提示词的每一行、你常规提示词的每一行，都在花你的 token。所以如果你可以测试把它们扔掉，就测试一下；测试把其中一些移到确定性检查里。如果你知道你喜欢代码库里的某种模式，就把它放进确定性检查里。不要依赖提示词或其他自然语言方法来强制实现你想要的东西。如果你正在基于当今模型的弱点构建 harness，

[1440s - 1492s]

Today's models, you're on the clock. Your time is running out because the models get better, and needing to highly customize a harness to get the most out of a model, that is going to end soon. So take your AGENTS.md file, take your CLAUDE.md file, take all of your prompts, and first of all, just delete any time you say "always do this" or "never do this" or "you must do this." Anytime you say "okay, double check this part of the code" or "double check my work," you don't need to say that anymore. Anytime that you're giving step by step instructions to the model, stop doing that. Rather, you should just tell it your goal. The model can figure it out now. The model can figure out the step by step to get to the goal. And test all of this. Don't just trust me or Anthropic blindly. Save copies, split test it, see what works for you.

【译】那你的时间就不多了。你的倒计时已经开始，因为模型会变得更好，而"必须高度定制一个 harness 才能把模型的能力发挥到极致"这件事，很快就会终结。所以拿起你的 AGENTS.md 文件、你的 CLAUDE.md 文件、你的所有提示词，首先，凡是写了"总是这样做"、"永远不要这样做"或"你必须这样做"的地方，一律删掉。凡是写了"好的，仔细检查这部分代码"或"检查我的工作"的地方，你都不需要再这么写了。凡是你在给模型逐步指令的地方，别再这么做了。相反，你应该只告诉它你的目标。模型现在自己能搞明白。模型能自己搞明白达成目标的具体步骤。并且对这一切做测试。不要只是盲目相信我或 Anthropic。保存副本，做分组对比测试，看看什么对你有效。
