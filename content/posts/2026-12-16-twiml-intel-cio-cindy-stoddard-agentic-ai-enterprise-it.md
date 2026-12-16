---
title: "Intel CIO 称「扔掉一个 agent 比扔掉一个应用容易」：AI-first 一年，最难的是让高管先自己用起来"
date: 2026-12-16T13:02:20+08:00
draft: false
tags: ["灰色信源", "TWIML AI Podcast", "企业AI", "Agent", "组织管理", "商业模式", "英特尔", "FinOps"]
categories: ["podcast-summary"]
summary: "Intel 赞助的 TWIML 访谈。Intel CIO Cindy Stoddard 称上任一年聚焦现代化、简化与 AI-first：先简化基础设施与应用组合，扔掉一个 agent 比扔掉大应用容易；设想「对话式控制平面」；多厂商五层栈、不做五年之赌；混合推理分流成本，先做 pilot 比成本与价值，FinOps 前置于大额投入，用六西格玛先取基线衡量 ROI；高管须亲自示范使用。口径未经核实。"
---

## 先说结论

这期 TWIML Briefing Room 是在 AWS re:Invent 现场录制、**由 Intel 赞助**的访谈（主持人在开场口播致谢，视频标注 #IntelPartner），嘉宾是上任刚满一年的 Intel CIO Cindy Stoddard；以下口径均为嘉宾与主持人在对话中的陈述，不是独立评测。她给出的核心判断是：要让企业 AI-first，先做的不是买模型，而是简化基础设施和应用组合，因为业务变化时「扔掉一个小 agent 比扔掉一整个大应用容易」；她设想的「对话式控制平面」让员工只面对一个对话入口，agent 在幕后跑遗留系统，落地顺序则是教育、培训、按角色配工具、工作组复用，最后才动流程。

真正难的不是技术，而是三件事：这次高管不能像上云时那样只喊「迁过去」，必须自己先用起来；工具层市场变化太快，「五年之赌」的时代过去了，她用多厂商五层栈、短期决策甚至自研过渡来对冲；价值证明上，她把「提效」降格为入场券，坚持先做 pilot 拿数据、把 FinOps 前置到大规模 AI 基础设施投入之前，并用精益与六西格玛先取「之前」的基线再比 ROI。对读者而言，这是一份来自大型制造企业 IT 一号位的、可操作的「怎么开始」顺序清单，而不是愿景演说；但所有效果与做法均为嘉宾自述，本文未独立核实。

## 信源说明

- **频道与节目**：The TWIML AI Podcast with Sam Charrington（YouTube），本期为子系列 TWIML Briefing Room 的现场特别版。视频链接：https://www.youtube.com/watch?v=cCDGkfN5VHY ；发布日期 2026-12-10；时长 18.0 分钟（1082 秒）。
- **录制场景**：据主持人开场，在拉斯维加斯 AWS re:Invent 大会现场、Intel 展台旁录制；嘉宾自述「本周正好一年，我是 12 月第一周入职的」，据此录制时间在 2026 年 12 月上旬。
- **主持人与嘉宾**：Sam Charrington，TWIML 创始人兼首席分析师、节目主持人（节目自述）；Cindy Stoddard，Intel CIO（首席信息官），身份据官方视频简介核实，「任职约一年」为节目自述。
- **赞助披露**：本期由 Intel 赞助（视频标注 #IntelPartner）。主持人在开场口播中致谢 Intel 赞助本次对话及其 re:Invent 之行，并引导观众查看简介中的 Intel 链接。赞助方即嘉宾所在公司，访谈围绕 Intel 自身的 AI 实践展开，带有赞助方视角；本文全文采用「嘉宾称/主持人称」口径，不构成对 Intel 的独立评价。
- **标题与内容**：视频当前标题为「Rethinking Enterprise IT for the Agentic AI Era」；该视频早先标题为「Inside Intel's AI-First Transformation」，后经 UP 主修改。两个标题所指的内容——Intel 的 AI-first 转型、企业 IT 在 agent 时代的重构——在音频中均有实质讨论，标题与内容相符；本文按当前标题撰写。
- **转写方式与覆盖情况**：以本地 Qwen3-ASR 对音频轨做英文转写，共 10 段（每段 120 秒），本文依据英文转写整理为中文，不逐句翻译。第 10 段 [1080s–1082s] 为音频结尾的 2 秒静音、正文为空，属正常情况，不是内容缺失。转写整体清晰，个别专名疑似有误（如「GenTech AI or AI」疑为 agentic AI or AI，无法核实，保留原文），已核实与保留项见文末 ASR 校正表。
- **声明**：本文为转写整理与归纳，所有数字、说法与效果均归属节目与嘉宾，本文未做独立核实。

## 上任一年先修地基：现代化、简化，然后才是 AI-first（[0s–240s]）

这期节目是 TWIML Briefing Room 的现场特别版，主持人 Sam Charrington 在拉斯维加斯 AWS re:Invent 的 Intel 展台旁采访 Intel CIO（首席信息官）Cindy Stoddard。主持人在开场把本场话题概括为四件事：她在 Intel 的第一年、推动公司走向 AI-first、如何在整个公司部署 agent，以及如何把 AI 成本管住 [0s–120s]。对话从一个时间点开始：主持人说嘉宾上任「大约一年」，Cindy Stoddard 补充说本周正好满一年，因为她是 12 月第一周入职的 [0s–120s]。也就是说，她的整个任期都处在 Intel 与行业同时剧烈变化的时期，她自己的形容是「从来不会有无聊的时刻」 [120s–240s]。

被问到这一年议程上排第一的事，她给出三个战略优先级：**现代化（modernization）**、**简化（simplification）**，以及**让 Intel 成为一家 AI-first（AI 优先）公司**；她加了一句「当然还有很多其他事情」，但这三个是她一直聚焦的 [0s–120s]、[120s–240s]。主持人随即追问「现代化」具体指什么，她的回答把抽象口号拉回到一个具体判断：「我相信要有好的 AI，就必须先有好的基础设施。」她说团队正在审视平台基础设施，问的是「怎么把它简化」，理由是如果基础设施过于复杂，数据与流程就很难打通；而 AI 在此刻提供的机会，是让企业重新审视已有的东西，然后问「我该如何为应用和基础设施设计一套 AI-first 的架构」 [120s–240s]。

值得注意的是，她并不主张等基础设施改造全部完成再谈应用。她明确说「我不会说等那件事做完」，有些工作可以并行推进：先盘点手头应用的「足迹」，看哪些真的在被使用。她的原话是，企业多年来买了很多东西、积累了很多东西，现在要把它削减到关键业务流程真正需要的范围，因为「很多其他事情可以由 AI 和 AI agent 来做」 [120s–240s]。她认为这样做的直接好处是对业务需求的响应会快得多；而当业务变化时，「扔掉一个小 agent 比扔掉一整个大应用容易」 [120s–240s]。她特意加了半句「我们正在看到这一点」，说明这在她那里已经是进行中的观察，而不只是预期。

这句话是理解她整场思路的钥匙。在她看来，agent 不只是让现有流程跑得更快的工具，而是改变了企业软件的「单位大小」：应用从需要长期维护、难以替换的大资产，变成可以随业务起落而丢弃的小零件。现代化与简化因此在她这里是同一件事的两面——先把基础设施和应用组合压到关键流程所需，再用 agent 去承接那些原本要靠一个个专门应用来满足的长尾需求。这个判断也解释了她后面为什么说 CIO 有机会「重新思考应用组合」：当替换成本下降，企业就不必再为五年前的需求买单。

不过这里有一个她在本场没有展开的前提。从这些信息可以推断，「应用能被 agent 替代」成立的前提是后端数据和接口足够干净、可被调用——这恰恰又回到她说的「不要有过度复杂的基础设施」。换言之，简化是 agent 战略的前置条件，而不是与之并行的点缀；如果一家企业的系统仍然碎片化，那么「扔掉一个 agent」的敏捷只会被「接不进去」的摩擦抵消。

## 对话式控制平面：员工只面对一个入口，agent 在幕后跑遗留系统（[240s–480s]）

如果说「扔掉一个 agent 比扔掉一个应用容易」讲的是后端的简化，那么 Cindy Stoddard 接下来描述的，是前端如何把简化后的系统呈现给员工。她说自己一直有一个愿景：改变内部运营方式，让员工不再「去这里做一笔交易、跳去那里、再用 Excel 来回复制」，而是与一个「控制平面（control plane）」以非常对话化的方式交互 [240s–360s]。她举的例子都很日常：「帮我更新一下这个 HR 的事项」「帮我找这个信息，然后做一份关于某某内容的 PowerPoint」；在对话式控制平面背后，agent 会去任何需要的遗留系统取信息，再交付给最终用户 [240s–360s]。换句话说，员工面对的只有一个对话入口，系统边界被推到了幕后——这与上一节的应用组合瘦身是一体两面：前台收敛成一个平面，后台才有可能把零散功能交给可丢弃的小 agent。

这个愿景听起来像产品宣传，但嘉宾描述的落地路径却是按组织层级一层层往上爬的阶梯。第一层是「教育」：先让人摆脱对 AI 的恐惧、真正想用它 [240s–360s]。第二层是正式培训——主持人特意确认了「是正式培训吗」，她说是，形式包括在线课程、讲师授课的课堂班，以及让人动手实践的 hackathon（黑客松），「因为人们的学习方式不一样」，有人是动手型，有人靠阅读 [240s–360s]、[360s–480s]。第三层是「角色画像（persona）视角」：公司里每一种角色各自用什么工具，「用对的工具做对的事」 [360s–480s]。第四层上升到工作组：比如一个 IT 工作组或财务组，如何在 AI 工具里共享信息、共享工具、共享 agent [360s–480s]。第五层才是她称为「转型」的层面——回到业务流程本身问三个问题：这件事需不需要做？需要的话最好的做法是什么？能不能注入自动化或 agent？ [360s–480s]

在这条阶梯之外，她还单列了一类「大赌注（big bets）」，主持人接了一句「moonshots（登月计划）」，她认可：挑一个必须解决的问题，想办法解决，「与合作伙伴一起」 [360s–480s]。把这条阶梯串起来看，可以发现她的采用策略不是「先发工具、等大家自己发现用法」，而是先处理心理障碍，再给技能，再按角色配工具，再推动组内复用，最后才动流程。值得注意的还有一点：前四层都还停留在「用」的层面，只有第五层才触及流程本身——这意味着在她的路线图里，流程重构是采用成熟之后的结果，而不是起点。渐进式改造与大赌注分开管理，前者负责铺面，后者负责突破。

也正是在「动流程」这一层，主持人抛出了一个很形象的问题：改造业务流程时，有没有遇到很多「流程拥抱者（process huggers）」——「这是我的流程，我喜欢它这样，为什么要引入这个 AI 的东西？」 [360s–480s] 他借用的是「抱树者（tree huggers）」的说法，嘉宾笑着补了两个同类：「还有服务器拥抱者、应用拥抱者」，「人们就是会依恋」 [360s–480s]。这个玩笑指向的却是她整场反复强调的一个判断：技术变革很大程度上就是变革管理，难的是人的那一面——人们害怕变化 [360s–480s]。下一节就看她如何应对这种害怕。

## 这次和上云不一样：高管得自己先用起来，工具栈则不做五年之赌（[360s–480s]、[480s–720s]）

面对「流程拥抱者」，Cindy Stoddard 的回答只有两点，第一点很常规：技术变革的很大一部分是变革管理，所以 Intel 在这方面有投入、做了大量沟通，并且内部有一个「庞大的倡导者群体（advocate group）」，在各自部门里帮大家适应 [360s–480s]、[480s–600s]。这一点在多数企业的转型手册里都能找到，并不新鲜。

真正有信息量的是第二点。她说这次技术变革与她经历过的其他技术变革「非常不同」：**人们必须证明自己在使用这项技术**。她解释说，像她这样的领导者、她的同级、以及所有人，不能再说一句「嘿，去用它」——「过去我们可以」。她拿上云做对比：那时可以说「我们要上云了，把应用迁到云上」「反正要用 AWS，那就迁吧，去做」，但现在不行了，因为「它影响从 CEO 到基层每一个人的工作方式」 [480s–600s]。所以领导者必须展示自己在日常工作中怎么用；而且「你必须真正用过这项技术，才能真正理解它能做什么、怎么应用、有哪些挑战」，这样当员工遇到问题时，领导者才能帮他们渡过去 [480s–600s]。

这段话的价值在于它说清了一个边界：上云是一个可以由 IT 部门代劳的基础设施迁移，员工感知有限；而 agent 和 AI 改变的是每个人每天的工作方式，没有可以「代劳」的中间层。既然没有中间层，示范就只能来自最上层。反过来看，如果一家企业的「AI-first」只体现为采购了工具和发了内部通知，那么按她的标准，变革管理其实还没有开始。本站此前对蔚来 CBU/TTC 机制的分析（https://inkeast.github.io/MessageDaily/posts/2026-12-08-luanfanshu-ai-native-organization-nio-cbu-ttc/ ）讨论的也是组织层面如何把 AI 真正嵌进日常，可与本节对照阅读。

顺着「领导者怎么用」的话头，主持人把问题转向工具：Intel 给员工配了什么样的 AI 工具，这个景观长什么样？她的第一句是「我们不相信一刀切（one size fits all）」 [480s–600s]。具体来说，Intel 采用了一个「五层平台」：用户体验在最上层，安全在最底层，数据、其他应用和接口贯穿其间；每一层都由来自不同厂商的组件接入，「我不能说我们只用某一家厂商」，有一些正在合作的伙伴，但整体上是「各种不同的东西」 [480s–600s]、[600s–720s]。这个结构呼应了「不相信一刀切」——既然每一层都可以单独换组件，企业就不必把整条栈押在一家厂商的路线图上。本站此前对 Chris Lattner 谈「从硅片重建 AI 软件栈」的整理（https://inkeast.github.io/MessageDaily/posts/2026-11-16-twiml-lattner-ai-chips-portability/ ）可作为技术分层的侧面对照，不过那是从芯片与编译器视角出发，与这里的 CIO 采购视角不是同一件事。

比架构更值得注意的是她对这个栈的承诺方式。她说 Intel 对很多正在接入的工具做的是「短期决策」，理由很直接：「市场在变化」 [600s–720s]。主持人概括为「对一个方向下五年之赌的时代已经过去了」，她认可，并补充说要能快速响应；视组件所在的层不同，有的可能只做很短期的选择，甚至「我们自己开发」，只做有限的功能，直到市场上出现「真正稳固、在这个领域经过证明」的东西 [600s–720s]。这种做法的代价和收益都很清楚。收益是保留了可替换性：当某一层的领先者变化时，Intel 换的是一个组件而不是整套系统。代价则是集成工作——多厂商组件要拼在一起、安全又压在最底层，这些拼接与验证的工作由企业自己承担。嘉宾没有展开这一点，但它是「模块化」这个词背后的真实成本，也是这种策略对中小公司未必可复制的原因：它需要相当规模的内部工程能力。主持人还提了一个背景：Intel 长期以来是开源的支持者，他猜想开源也会在这些计划中扮演角色；她的回答只有一句「当然」 [600s–720s]。她没有举例，但从上下文看，开源在这个栈里承担的正是「对冲」角色——当没有厂商值得长期承诺时，开放的东西至少不会被锁死。

最后主持人问了一个具体问题：有没有一个聊天机器人界面，充当员工的「agent 之家」？她的回答有点出人意料：「我想每一个都是。」 [600s–720s] 言下之意（这是我的推断），并不存在一个统一的 agent 入口——每一种界面都可以是 agent 的家。她接着说，如果员工想创建 agent，Intel 有不同的工具可用，其中采用了部分 Google Gemini 工具，「但这同样不是排他的」，因为不同的应用可能需要不同类型的 agent 来对接 [600s–720s]。这和上一节的「对话式控制平面」愿景并不矛盾：控制平面是员工感知层面的统一入口，而在实现层面，agent 的创建与运行分散在多种工具里。统一的是体验，分散的是供应链——这大概是对这套架构最简洁的概括。

## 混合推理与 FinOps 前置：先算清「运行成本」，再谈价值（[720s–960s]）

主持人把话题引向成本：谈到驱动 AI 与推理的模型，很多组织在 AI 成本上焦头烂额，Intel 是否也遇到过？她的回答很干脆：「我认为这是个普遍问题。」她的应对是「混合架构（hybrid architecture）」：云上用领先模型，本地部署（on-prem）用较开放的模型，「取决于工作负载以及谁需要用它」，把请求分流到不同的地方 [720s–840s]。她没有给出本地与云上的比例，也没有说哪类工作负载走哪条路，但逻辑是清楚的：不是所有请求都值得用最贵的模型跑。

成本可控的前提是成本可观测。她说「与我同行的一位同事」正专注于 AI 的投资回报（ROI），而要算回报，就得先理解「运行成本（cost to run）」，把它与「价值流（value stream）」放在一起看 [720s–840s]。具体方法是先做 pilot（试点）验证技术，再从试点拿到统计数据，用来估算总成本，与估算的价值对比；「如果看起来会有 ROI，我们绝对会推进」，如果没有，「我们就说到此为止，学到了，继续前进」 [720s–840s]。这里有两个细节值得停留：一是她用的词是「估算」——试点数据外推到全局，而非精确核算；二是「停止」被写进了流程，有 ROI 就推进、没有就结束，这让止损成为常规动作而不是一次失败。

主持人接着做了一个历史类比：回想云的早期，是不是类似、人们同样没有管成本？她说「事实上很像」 [720s–840s]。主持人补充说，有意思的是，从云成长起来的 FinOps 社区已经迅速转向了 AI，「人们吸取了教训」；她表示认同，并接着说，至少在 Intel，FinOps 是「所有事情」的一个组成部分 [720s–840s]、[840s–960s]。FinOps（Financial Operations）指的是在云时代形成的一套做法：按用量归集成本、把账单分摊到业务单元、让每个团队看见自己的资源开销——现在这套做法被搬到了 AI 上。这套做法的核心不是省钱，而是让成本可见：只有可见，才谈得上分流与止损。她说，她接触的同行 CIO 们，会先做 FinOps，再承诺投入大规模 AI 基础设施，用类似的技术去看「它要花多少钱」 [840s–960s]。主持人说建好 FinOps 基础设施是很重要的组成部分，她回答「绝对」，并补了一句：「不能像云那样事后才想起来。」 [840s–960s]

把这段放进行业背景里看更有意思。Menlo Ventures 的企业 AI 报告显示企业 AI 支出一年增长到五倍、且普遍超预算（本站此前整理：https://inkeast.github.io/MessageDaily/posts/2026-11-09-ai-daily-brief-menlo-enterprise-ai-5x-spend/ ）；支出狂奔的同时，「先做 FinOps 再承诺基础设施」显然还不是常态——至少在嘉宾的叙述里，这是她与同行交流中观察到的做法，而非已经普及的行业标准。另外，本站对 OpenAI 可互换推理芯片的整理（https://inkeast.github.io/MessageDaily/posts/2026-12-04-twiml-richard-ho-openai-jalapeno-flexibility-inference/ ）讨论的是硬件层的推理灵活性，与这里的混合推理策略是同一个成本问题在不同层面的解法。

不过也要指出嘉宾没有回答的部分：她只说了按工作负载分流，没有说 Intel 如何评估「这条请求值不值得用领先模型」，也没有给出任何节省的数字。混合架构是一个合理框架，但框架本身不等于算清了成本；对一个上任刚满一年的 CIO 来说，先把成本看清楚、再谈优化，或许正是现阶段能做到的上限。

## ROI 怎么算：生产力只是入场券，先拿「之前」的基线（[840s–1080s]）

主持人提出了本场最尖锐的一个问题：要理解 AI 和 agent 的 ROI，就得理解「价值」；而只基于「成本替代」的 ROI，不如基于「为业务创造的价值」的 ROI 有力——但后者「历史上对企业来说非常难以捉摸」，比如怎么衡量一个 HR 流程、营销流程或制造流程的价值？ [840s–960s] 这是主持人的判断，嘉宾没有反驳，而是直接讲她怎么应对。

她承认「这是人们不喜欢做的事」，她的办法是把指标做得非常简单。第一条规则：生产力（productivity）会衡量，但「除非它对人员编制（headcount）有重大影响」，否则不算进「价值桶」——「那是预料之中的入场券（table stakes）」 [840s–960s]。她解释，之所以仍然要做，是因为她坚信这是「下一波协作工具」，「现在不做就会被甩下」 [840s–960s]。换句话说，「让员工更快」不是她拿去要预算的理由，而是不落后的底线；真正要证明的，是流程本身被改变了多少。这一条把「员工效率提升若干百分比」这类最常见的 AI 收益口径排除在价值论证之外，是有意为之的收窄。

第二条规则用的是一个出人意料的老工具。她说「这听起来可能有点傻」，但她们在用精益（lean）的原则，比如六西格玛（Six Sigma），去看流程设计、看怎么「折叠」流程，「这实际上给了我们看 ROI 所需的东西」 [840s–960s]、[960s–1080s]。她马上加了一个限定：「我不建议做任何大型的六西格玛成本分析」，主持人接话说自己首先想到的就是「又慢又大的流程」，她说「这个时代不属于那种东西」——必须有意识地把流程精简到拿到价值所需的程度 [960s–1080s]。

具体做法是：弄清楚流程里的成本和耗时，才能算「之前」和「之后」；「拿到之前的基线真的非常重要」；然后才能问，「如果我给它套上 AI，我把它缩短了吗？质量提高了吗？」——前后的质量指标都要有 [960s–1080s]。（此处英文转写为「GenTech AI or AI」，疑似「agentic AI or AI」，无法核实，本文按上下文写作 AI。）她说，先拿到这些「之前」的指标，有一个额外好处：「真的让流程去情绪化」——争论变成了前后数据的比较 [960s–1080s]。这恰好回应了前面「流程拥抱者」的问题：当「我喜欢它这样」撞上「缩短了多少、质量提高了多少」，依恋就没有那么难拆了。

这套方法也有它的边界。精益和六西格玛擅长衡量可计数的流程——工时、步骤、缺陷率——对那些价值来自「做得更好」而非「做得更快」的工作，比如决策质量、客户体验，基线本身就不好定义。嘉宾没有讨论这类情况，她的框架更像是针对「又慢又大」的内部流程而言，而 Intel 这样制造型企业恰恰有很多这样的流程。

节目最后，主持人问她给其他正在应对现代化挑战的 CIO 什么建议。她回到开头：「以身作则（practice what you preach）」；但也「不要等完美方案，因为它不会很快到来」——开始实验、尝试不同的事情、鼓励员工学习、「鼓励员工稍微失败一下，因为你是通过失败学习的」，然后继续前进 [960s–1080s]。从「扔掉一个 agent 比扔掉一个应用容易」到「鼓励员工稍微失败一下」，整场对话的落点其实是一致的：当替换成本足够低，试错才是理性的策略——对软件如此，对组织也一样。

## 这期节目意味着什么

对行业来说，这期节目的价值不在于 Intel 做成了什么——18 分钟的赞助访谈不可能给出可验证的数字——而在于它展示了一家传统制造企业的 IT 一号位如何把「AI-first」翻译成有先后顺序的动作：系统上先简化、再统一入口、再改流程；成本上先可见、再分流、再谈价值；组织上先教育、再培训、最后才动流程。这三条顺序指向同一个判断：agent 时代的企业 IT 竞争，可能不取决于谁先拿到最强的模型，而取决于谁的系统足够简单、成本足够可见、领导者足够亲自下场。这三件事没有一件能在一年内做完，所以嘉宾反复说的「不要等完美方案」既是给同行的建议，也是对自己处境的描述。

读者不妨用三个观察指标来检验自己所在的企业或关注的厂商：第一，应用数量与许可证数量是否在 agent 项目启动后开始下降，这是「简化」是否真实发生的实证；第二，AI 账单是否按团队、按工作负载可见，这是 FinOps 是否真的前置而非事后补；第三，高管能否具体讲出自己使用 AI 时遇到的困难，这是「以身作则」是否成立的最直接证据。三个都答不上来的「AI-first」，大概率还停留在采购阶段；而能够回答其中两个的企业，就已经比大多数同行更接近嘉宾所描述的状态。

## 行业机制与启发

**链条一：企业软件的「单位」变小——从大应用到可丢弃的 agent**

变化/信号：Intel CIO 称正在把应用组合削减到关键业务流程所需，很多其他功能交给 AI 与 agent，理由是业务变化时「扔掉一个小 agent 比扔掉一整个大应用容易」 [120s–240s]。直接原因：多年采购积累了大量低使用率应用，而过于复杂的基础设施阻碍数据与流程打通，agent 可以在不新建大应用的前提下承接零散需求 [120s–240s]。谁获得/失去什么：业务部门获得更快的响应；IT 从「维护应用」转向「编排 agent」；被「应用拥抱者」守护的遗留应用与对应厂商面临被替换的压力 [120s–240s]、[360s–480s]。二阶影响（推断）：企业软件的采购逻辑可能从长期许可证转向可丢弃的组件，不提供 agent 可调用接口的 SaaS 厂商有被绕过的风险；应用合理化（rationalization）项目与 AI 项目合流。未来观察指标：企业应用数量与许可证数量的变化；CIO 预算中 agent 平台与应用维护的占比；厂商财报中「座位数」增长与「agent 调用量」增长的相对速度。对读者的启发：评估一项企业 AI 投资时，问它是否降低了流程变更的成本，而不只是让现有流程跑得更快。

**链条二：变革管理的权力上移——从 IT 代劳到高管示范**

变化/信号：嘉宾称这次技术变革与以往「非常不同」，过去上云时领导者可以说「把应用迁到 AWS」，现在不能只喊「去用它」，因为 AI 影响「从 CEO 到基层每一个人」的工作方式，领导者必须展示自己日常如何使用 [480s–600s]。直接原因：agent 改变的是每个人的工作方式，没有可以由 IT 部门代劳的中间层；只有真正用过才知道它能做什么、有哪些坑，才能辅导员工 [480s–600s]。谁获得/失去什么：愿意亲自下场的领导者获得可信度与真实反馈；只发通知的高管失去说服力；一线员工获得内部「倡导者群体」的同伴支持 [480s–600s]。二阶影响（推断）：企业间 AI 采用率的差异可能更多取决于高管使用深度而非工具采购预算；「AI 倡导者」会成为变革管理的常设角色。未来观察指标：高管能否在公开场合展示自己用 AI 产出的具体成果；内部培训参与率与 hackathon 产出数量；员工使用率是否被公开追踪。对读者的启发：判断一家企业「AI-first」的真伪，听领导者能否讲出自己使用中的具体困难，而不是听口号。

**链条三：「五年之赌」消失——多厂商短期决策与自研过渡**

变化/信号：嘉宾称 Intel 对很多接入工具做「短期决策」，「对一个方向下五年之赌的时代过去了」，视层位不同甚至自己开发有限能力，直到市场出现稳固、经证明的方案 [600s–720s]。直接原因：市场变化太快、长期承诺风险高；五层栈的每一层都接入不同厂商的组件，避免绑定单一厂商 [480s–600s]、[600s–720s]。谁获得/失去什么：企业获得可替换性与议价权；AI 工具厂商锁定客户的难度上升，必须持续证明价值；企业自己承担多厂商集成与安全验证的成本（推断）。二阶影响（推断）：企业 AI 合同周期缩短、续约率成为厂商新指标；「集成能力」成为企业 IT 的核心能力；开源作为对冲手段的角色上升 [600s–720s]。未来观察指标：企业 AI 合同的期限与续约率；多厂商采用比例；企业自研 agent 工具的比例。对读者的启发：对采购方，保留可替换性比拿到最低价更重要；对供应商，锁定客户的手段从「长期合同」转向「嵌入工作流」。

**链条四：成本前置——FinOps 从云迁移到 AI，「先 pilot 再承诺」**

变化/信号：嘉宾称同行 CIO 们在承诺投入大规模 AI 基础设施之前先做 FinOps 看成本，「不能像云那样事后才想起来」；Intel 自己则用混合架构（云上领先模型、本地开放模型）按工作负载分流，先做 pilot 拿统计数据，再比较估算成本与估算价值，没有 ROI 就停 [720s–840s]、[840s–960s]。直接原因：云时代的成本失控教训；FinOps 社区已把按用量归集、分摊账单的做法带到 AI [720s–840s]。谁获得/失去什么：有 FinOps 基础设施的企业获得止损能力与预算话语权；纯靠叙事的项目更难拿到预算；财务与 IT 的协作加深。二阶影响（推断）：AI 项目审批逻辑从「别人都在做」转向「试点数据说话」；混合推理成为成本控制的标配；价值难以量化的部门（HR、营销）可能被延后投入 [840s–960s]。未来观察指标：pilot 转正式项目的比例；本地与云上推理的比例；是否设立 AI FinOps 岗位或把 AI 成本纳入现有 FinOps 体系。对读者的启发：看一个企业 AI 项目时问三个问题——之前的基线是什么、运行成本是否可观测、没有 ROI 时会不会真的停。

**链条五：价值口径收窄——生产力「入场券化」与「之前」基线**

变化/信号：嘉宾称生产力会衡量但不计入「价值桶」（除非影响人员编制），因为它是「入场券」；真正的 ROI 用精益与六西格玛方法先取「之前」的基线，再看流程是否缩短、质量是否提升，但明确不建议做大型六西格玛分析 [840s–960s]、[960s–1080s]。直接原因：价值难以量化是「人们不喜欢做的事」，指标必须简单到能执行；有了前后数据才能让争论「去情绪化」 [960s–1080s]。谁获得/失去什么：能拿到基线的流程改进获得预算；以「提效 X%」为唯一卖点的项目失去说服力；被「流程拥抱者」守护的流程面临数据化的审视 [360s–480s]。二阶影响（推断）：AI 收益的叙事从「员工更快」转向「流程更短、质量更高」；可计数的内部流程优先被改造，价值难以计数的工作（决策质量、客户体验）被这套方法遗漏。未来观察指标：企业 AI 项目立项书中是否附有「之前」基线；ROI 口径中生产力所占权重；有多少项目因「没有 ROI」被主动终止。对读者的启发：衡量 AI 价值时先问「之前的基线是什么」；没有基线的 ROI 数字，无论多漂亮都只是叙事。

## 参考来源

- 节目页（YouTube）：https://www.youtube.com/watch?v=cCDGkfN5VHY —— The TWIML AI Podcast with Sam Charrington，「Rethinking Enterprise IT for the Agentic AI Era」（TWIML Briefing Room 特别版，Intel 赞助，#IntelPartner），发布 2026-12-10，时长 18.0 分钟。
- 身份核实依据：上述视频的官方简介（标注嘉宾为 Intel CIO Cindy Stoddard、主持人为 Sam Charrington，并说明本期由 Intel 赞助、在 AWS re:Invent 现场录制）；本文未使用其他公开资料。
- 站内相关文章（均已确认存在）：
  - 企业 AI 支出一年五倍、普遍超预算——Menlo 企业 AI 报告解读：https://inkeast.github.io/MessageDaily/posts/2026-11-09-ai-daily-brief-menlo-enterprise-ai-5x-spend/ （与本文「FinOps 前置」一节对照）
  - 扁平不等于 AI native：蔚来 CBU/TTC 机制分析：https://inkeast.github.io/MessageDaily/posts/2026-12-08-luanfanshu-ai-native-organization-nio-cbu-ttc/ （与本文「高管示范与组织采用」一节对照）
  - Chris Lattner 谈从硅片重建 AI 软件栈：https://inkeast.github.io/MessageDaily/posts/2026-11-16-twiml-lattner-ai-chips-portability/ （与本文「五层栈」一节的技术侧对照）
  - OpenAI 可互换推理芯片 Jalapeño：https://inkeast.github.io/MessageDaily/posts/2026-12-04-twiml-richard-ho-openai-jalapeno-flexibility-inference/ （与本文「混合推理」一节的硬件侧对照）

文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Twimmel | TWIML | 频道名 TWIML AI Podcast |
| Re Invent | re:Invent | AWS 官方写法 re:Invent |
| thin ops | FinOps | 官方章节标题 FinOps；语境 FinOps community |
| huge Asian infrastructure | huge AI infrastructure | 语境：FinOps 先于大规模 AI 基础设施投入；Asian 疑为 AI 的转写 |
| pull that leaf from the terminal | 保留原文 | 保留原文；主持人接「以身作则」时的玩笑（practice what you preach… pull that leaf from the terminal），疑为某习语的转写错误，无法核实，正文不引用 |
| GenTech AI or AI | 保留原文 | 转写疑似 agentic AI or AI，无法核实，保留原文 |

## 转写原文（修正版）

[0s - 120s]

I'm Sam Charrington, founder and principal analyst at TWIML, and host of the TWIML AI Podcast. Welcome to this special edition of the TWIML Briefing Room, recorded on location at the AWS re:Invent conference in Las Vegas. My guest is Intel CIO Cindy Stoddard. Big thanks to Intel for sponsoring this conversation and my visit to re:Invent, where I had an opportunity to explore the many ways Intel technologies help drive cloud computing and AI. To learn more about Intel, check out the link in the description. Cindy and I dig into her first year at Intel, her push to make the company AI first, how she's putting agents to work across the company to get there, and how she's keeping AI costs in check. I'm excited to have Intel CIO Cindy Stoddard here with me in an on location episode of the TWIML Briefing Room, live from AWS re:Invent, and of course the Intel booth. Awesome! Great to be here. You've been in your role for about a year now. Yes. You joined Intel at a time of great change, both for the company and for our industry. Tell us a little bit about how you've adapted to. Well, first of all, what must be a crazy year. But second of all, we're going to be focusing in on AI agents, which I'm sure has been a big line item on your agenda. Yeah. So you're absolutely right. This week is actually one year because I joined the first week of December. Oh, wow. Yeah, yeah, yeah. So exactly, exactly one year, and it's been it's been a great year. I I think I have a great team. You know, I've done a lot of work with the you know with the team to kind of modernize how we're thinking and working and things like that. So that's been good. I would say that number one on my agenda for the past year has been modernization, okay, simplification, and bringing Intel to be an AI first company. So those are those are the three areas. I mean, a lot of this stuff of course, but too.

【译】我是 Sam Charrington，TWIML 的创始人兼首席分析师，也是 TWIML AI Podcast 的主持人。欢迎收看这期特别版的 TWIML Briefing Room，本期节目在拉斯维加斯的 AWS re:Invent 大会现场录制。我的嘉宾是 Intel 首席信息官（CIO）Cindy Stoddard。非常感谢 Intel 赞助这次对话以及我的 re:Invent 之行，让我有机会深入了解 Intel 技术在哪些方面助力推动云计算与 AI。想进一步了解 Intel，请查看简介中的链接。Cindy 和我深入聊了她在 Intel 的第一年、她推动公司走向 AI-first（AI 优先）的努力、她如何在全公司部署 agent 来实现这一目标，以及她如何控制 AI 成本。很高兴能在 TWIML Briefing Room 的这期现场节目中请到 Intel CIO Cindy Stoddard，我们直播自 AWS re:Invent，当然还有 Intel 展台。太棒了！很高兴来到这里。你在这个岗位上已经大约一年了。是的。你加入 Intel 之际，正值公司和整个行业都发生巨大变化的时期。先跟我们讲讲你是怎么适应的……首先，这一年想必是疯狂的一年；其次，我们今天会重点聊 AI agent，我相信它一直是你议程上的一个重要事项。是的，你说得完全对。这周其实正好满一年，因为我是 12 月第一周入职的。哦，哇。对，对，对。所以正好整整一年，而且这一年非常棒。我觉得我有一支出色的团队。我和团队一起做了大量工作，让我们的思考方式和工作方式更加现代化，诸如此类。所以这一直很顺利。我想说，过去一年我议程上的头等大事就是现代化、简化，以及让 Intel 成为一家 AI-first（AI 优先）的公司。这就是那三个方面。当然还有很多其他事情，但主要是这些。

[120s - 240s]

But I guess there's never a dull moment. But those are really the, I would say, the top three kind of strategic priorities that I've been focusing on. And when you double click on that modernization element and AI in particular, yeah, have you thought about priorities? I'm a believer that in order to have good AI, you need good infrastructure. Yeah. So one of the things we've embarked on is looking at our platform infrastructure and saying, how can we simplify this, right? Because in order to, you know, in order to get data connected processes, you don't, you should not have an overly complex infrastructure. And I think what AI is allowing us to do at this point in our, you know, in history, is really to look at what we have and take another look at it and say, how do I come up with, you know, a design for my applications and infrastructure that is AI first. Yeah. Now I wouldn't say wait for that to be done, but some of the work can be done in parallel with it. So you know, look at the, you know, the footprint of applications you have. Look at what is really being used, right? Because we have bought a lot of stuff and accumulated a lot of stuff over the years, and start to weed it down to really what you need, you know, for those critical business processes. Yeah. Because a lot of the other stuff can be done with AI and AI agents, and the beauty of that is it's going to allow us, and we're seeing that, to respond to business needs a lot quicker. And as business changes, guess what? It's easier to throw away a little agent than it is to throw away a whole big application, right? Right. Right. So I think that you know that's part of the you know the modernization and the simplification piece. On the AI front, I've had this.

【译】不过我想从来不会有无聊的时刻。但那些确实是我一直聚焦的三大战略重点。当你深入拆解现代化这一项、尤其是 AI 部分时，你有没有思考过优先级？我坚信，要有好的 AI，就必须有好的基础设施。是的。所以我们着手做的一件事，就是审视我们的平台基础设施，问：怎样才能把它简化？因为要让数据、流程互联互通，就不应该有一套过度复杂的基础设施。我认为，在当下这个历史节点，AI 让我们能够做到的，就是重新审视我们已有的东西，再回头看一遍，然后问：我该如何为应用和基础设施设计出一种 AI-first（AI 优先）的架构？是的。我不会说要等那件事做完才行，其中一部分工作可以与之并行推进。所以，看看你手上的应用组合（application portfolio），看看哪些是真正在用的，对吧？因为这些年来我们买了很多东西、积累了很多东西，要开始把它们精简到真正需要的程度，也就是那些关键业务流程所需的部分。是的。因为其他很多事情都可以用 AI 和 AI agent 来完成，而这样做的好处——我们已经看到了——就是能让我们快得多地响应业务需求。而且当业务变化时，你猜怎么着？扔掉一个小 agent 可比扔掉一整个大型应用容易多了，对吧？对。没错。所以我认为这就是现代化与简化工作的一部分。在 AI 这条线上，我一直有这样一个……

[240s - 360s]

Vision that we need to kind of change how we operate internally kind of goes along with the simplification to say how do we communicate with the systems and and how do we you know with the processes that we do day in and day out so instead of going here instead of going there you know to do transactions here and jump over here and maybe you know use Excel and go back and forth and back and forth how do we simplify that so I've had this vision of a control plane users operating with that control plane in a very conversational way okay so it will be you know hey can you you know update this HR thing for me or can you find this you know information and create a you know a PowerPoint you know doing X Y and Z but you know within the conversational control plane and then the agents behind the scene will go you know to whatever your legacy systems are okay get the information deliver it back and then you know deliver it to the end user so that's kind of the vision that we're working against we started with saying that first of all we need to get people educated about AI so that's the person right so you know so how does the person you know kind of tools do they need and everything let's you know get people out of the mode of being afraid of AI and actually wanting to use AI so that's the education piece the next area was that formal training or oh yeah it's formal training we have a series of you know online classes people can take instructor led classes okay we've done classroom settings with a lot of people we've done hackathons so people get hands on use so a lot of different a lot of different methods because all people don't learn the same way right yeah so you know

【译】……愿景：我们需要改变内部的运作方式，这与简化是一脉相承的，也就是问：我们如何与系统沟通、如何处理日复一日的那些流程。不要再去这里、去那里做交易，跳到这边，可能还得用 Excel 来来回回地倒腾，我们怎样才能把这些简化？所以我一直有这样一个控制平面（control plane）的愿景：用户以非常对话式的方式与这个控制平面交互。比如说：「嘿，能帮我更新一下这个 HR 的事吗？」或者「你能找到这些信息，然后做一个 PowerPoint，完成 X、Y、Z 吗？」——但都是在对话式控制平面（conversational control plane）之内完成，然后后台的 agent 会去访问你各自的遗留系统（legacy systems），获取信息、传回来，再交付给最终用户。这就是我们正在努力实现的愿景。我们一开始就说，首先需要让大家接受 AI 教育，这是针对个人的层面，也就是这个人需要哪些工具等等，让人们摆脱对 AI 的恐惧，真正愿意去使用 AI。这就是教育这部分。下一个领域是正式培训——哦，是的，是正式培训。我们有一系列在线课程供大家学习，有讲师带领的课程；我们为很多人办过线下课堂培训，也办过黑客松（hackathon），让大家上手实操。所以我们用了许多许多不同的方法，因为每个人的学习方式不一样，对吧？是的。

[360s - 480s]

Some people are hands-on learners. Some people, you know, can read and learn different ways. So we're trying to accommodate accommodate that. The next is really the persona type view, which is what tools do you know each persona within the company use, so that you use the right tools to do the right job. Okay. And then you kind of promote that up to the workgroup level to say, if I'm in a workgroup and then I'm an IT workgroup or a finance group, how do I work together within the AI tools so I can share information and share tooling and share agents among that. And then the next level up is really kind of the transformational, where you're looking at business processes and say, do I need to do this? If I need to do it, then what's the best way to do it? Can I inject automation? Can I inject an agent? You know, and that sort of thing. And then I have this other within there a concept of big bets, which is like, let's take a problem that needs to be solved. Yeah, moonshots. Yeah, exactly. Let's take that problem. Let's figure out how we can solve it, either with partners or, okay, you know, and things like that. So that's what that's what the AI world has been all about. When you talk about transforming business processes with AI, did you run into a lot of process huggers, meaning, I this is my process, I like it like this. Why are we going to introduce this AI thing? And how did you address that? Like tree huggers. Tree huggers, exactly, or server huggers. Server, yeah, or there's also application huggers. Application, right? Yeah, people get attached, right? Yeah. You know, a big a big part of it technology. There's just two things I'll answer with. A big part of the technology change is change management. Yeah. Right. So it's so easy to overlook that when you're looking around all this cool technology. Yeah, I mean, it's the human side. People get afraid of change, right? Yeah. So that's one thing. So we have invested in change.

【译】有些人是动手型学习者，有些人可以通过阅读等不同方式来学习，所以我们尽量兼顾这些差异。再往上是「角色画像」（persona）视角，也就是公司里的每类角色各自使用哪些工具，从而用合适的工具做合适的事。好的。然后再往上推广到工作组层面：如果我身处一个工作组——比如 IT 工作组或财务工作组——我要如何借助 AI 工具协同工作，以便在组内共享信息、共享工具、共享 agent。再往上一个层级就是真正的转型层面，此时你要审视业务流程，问：这件事我需要做吗？如果需要做，最好的做法是什么？能不能加入自动化？能不能加入一个 agent？诸如此类。另外，在其中我还有一个概念叫「大赌注」（big bets），就是：让我们挑一个必须解决的问题。是的，登月计划式的项目（moonshots）。对，正是。挑出那个问题，然后想办法解决它——无论是与合作伙伴一起还是其他方式。所以这就是 AI 这块工作的全部内容。谈到用 AI 转型业务流程，你有没有遇到很多「流程拥抱者」（process huggers），意思是「这是我的流程，我就喜欢它现在这样，为什么要引入这个 AI 的东西」？你是怎么应对的？就像「抱树者」（tree huggers）。抱树者，没错，或者「抱服务器者」。服务器，对，还有「抱应用者」。应用，对吧？是的，人是会有依恋的，对吧？是的。关于技术变革，我只想用两点来回答。技术变革中很大一部分是变革管理（change management）。是的。没错。当你置身于所有这些炫酷的技术之中时，这一点很容易被忽视。是的，我指的是人性的一面。人们害怕变化，对吧？是的。所以这是一方面。为此我们在变革……

[480s - 600s]

Management and have done a lot of communication. We have a huge advocate group internally that works with you know within their departments to help people get comfortable. So that's one thing. But the other one, which I think is very different about this technology change that we're going through now versus other technology changes that we've gone through, is people have to demonstrate that they're using the technology. And what I mean by that is leaders like me, my peers, everybody, we can't say, "Hey, use it," right? In the past, we could. We could say, "Hey, yeah, you know, this is the next, you know, we're going to go to the cloud, so just you know, let's move our applications to cloud, right? Yeah, they're going to go to AWS, so let's let's move it, let's get it done." But we can't do that anymore, right? Because it affects how everybody works from the CEO all the way down. So we need to demonstrate how we are using it in our day to day, right? And and show people also you have to really use this technology to really understand what it's capable of, yes, and how it's applied. Yeah, how it can be applied. What some of the challenges are, so people have some challenges. You can kind of help them through that. So yeah, I think that is really a super important difference from what we have had in the past. Okay, so talk a little bit about the tools that you've put in front of Intel employees to give them access to AI. What does that landscape look like? We don't believe that one size fits all. Okay. Okay. So we have adopted, you know, a five-layer platform. Okay. You know, with the user experience at the top, and then the security, of course, is at the at the bottom, right? And there's data and other applications and interfaces and everything throughout this layer. Okay. And if you look at it, there's different components.

【译】……管理上投入了大量资源，并做了大量沟通。我们内部有一个庞大的倡导者群体，他们在各自部门里帮助大家适应。所以这是一方面。但另一方面——我认为这是我们现在经历的这次技术变革与以往历次技术变革非常不同的一点——人们必须以身作则地展示自己在使用这项技术。我的意思是，像我这样的领导者、我的同级、所有人，我们不能只是说「嘿，去用它」，对吧？过去我们可以。我们可以说：「嘿，下一步我们要上云，所以把应用迁到云端吧，对吧？对，我们要迁到 AWS，那就动手迁吧，把它搞定。」但现在我们不能这么做了，对吧？因为它影响到从 CEO 到基层每一个人的工作方式。所以我们需要展示我们在日常工作中是如何使用它的，对吧？同时也要让大家明白，你必须真正使用这项技术，才能真正理解它能做什么、是的，以及它如何应用。是的，它可以怎么应用，有哪些挑战——因为人们会遇到一些困难，你可以帮他们度过这些难关。所以我认为，这一点与我们过去的做法相比是一个极其重要的区别。好，那聊聊你为 Intel 员工提供的、让他们用上 AI 的工具吧。这方面的大致图景是怎样的？我们不相信「一刀切」（one size fits all）。好的。所以我们采用了一个五层的平台。好的。用户体验在最上层，而安全当然在最底层，对吧？数据、其他应用和接口等则贯穿各层。好的。而且如果你细看，每一层都接入了……

[600s - 720s]

From different vendors that are plugged in to each one of the layers. Okay. So, so I can't say that there's one vendor that we are using. You know, we have some, you know, people we're working with, but it's a it's a variety of different things. We're also looking to. We've been making short-term decisions on a number of the tools that we're plugging in because the market is changing, right? Right. So, so we want to make sure that you know. Gone are the days of the five-year bet on a particular direction. Yeah. So you need to be able to be able to respond quickly. Yeah. And so for that, we're you know, depending on what portion of the layer is in, it might be a very short-term thing that we're looking at, or we might even just develop it ourselves. You know, with the limited type of capability that we need until something more still comes around that is you know really solid and you know proven in this space. Well, Intel's long been a proponent of open source. Yes. I'm imagining open source figures into those plans as well. Yeah. Of course. Yeah. And so, is there a chatbot interface that is kind of the agent home for employees, or what does that experience look like if someone wants to? I think everybody is. Yeah. So if if people want to create an agent, again, we have you know we have different tools that you could do it, but we have we have adopted some of the Google Gemini tooling. Okay. In order to to do that. Okay. But that's again not exclusive because we have different applications that might need different types of agents in order to interface with them. Right. Can you talk a little bit about the way you think about the models that power AI and inference, and in particular, many organizations are really struggling to wrangle the cost of AI.

【译】……来自不同厂商的组件，分别接入到每一层当中。好的。所以我不能说我们只用了某一家厂商。我们有一些正在合作的伙伴，但其实是五花八门的多种东西。我们也在……对于我们接入的许多工具，我们一直是按短期决策来做的，因为市场在变化，对吧？对。对某个特定方向押上五年的赌注，那种日子已经一去不复返了。是的。所以你必须能够快速响应。是的。因此，取决于它处在哪一层的哪个部分，我们可能只做很短期的考虑，甚至可能干脆自己开发，只做我们所需的有限功能，直到这个领域出现真正稳固、经过验证的东西。Intel 长期以来一直是开源的倡导者。是的。我想开源也会纳入这些规划之中。是的，当然。那么，有没有一个聊天机器人界面作为员工的 agent 之家？或者说，如果有人想用，这种体验是什么样的？我想人人都有。是的。所以如果大家想创建一个 agent，同样，我们有不同的工具可以做到，但我们采用了部分 Google Gemini 的工具链。好的。来做这件事。好的。但这同样不是排他的，因为我们有不同的应用，可能需要不同类型的 agent 才能与它们对接。对。能不能聊聊你如何看待驱动 AI 和推理的模型？尤其是，很多组织都在苦苦控制 AI 的成本。

[720s - 840s]

Is that something that you've run into? I think that's a common problem. Yeah. And what we have adopted is a hybrid architecture. Okay. So to the cloud, you know, to the leading models, to on-prem, you know, with some of the, you know, the more open models. And depending on the workload and who's needing to use it, we'll direct to different places. Okay. So so that's you know that's based on workload. Actually, a person I'm traveling with is really looking on the you know the return on investment. Okay. Of the value that we're getting from AI, and in order to do that, we need to understand the cost to run. So we are absolutely looking at the cost to run in conjunction with with the you know with the value stream. And what we do is we'll do a pilot to prove out the technology. Okay. And from the pilot, we can get statistics that will we can use to estimate the overall cost of what is going to be compared to the estimated value. Okay. If there looks like there's going to be an ROI, then we absolutely promote it and use it for you know move it forward. Okay. And then if there isn't, we just say it's done. It's done. We've learned, and we'll move on. But a lot of the cost management, if you think back to the early days of cloud, right? No, right? I mean, people didn't. No, they're similar. Yeah. In fact, one of the amazing things has been the FinOps community that evolved out of cloud has really jumped on AI. Right. Right. That evolved out of the early days of cloud. I think people have learned their lesson. Yeah. From the early days of cloud, so now FinOps is very much.

【译】这是你们也遇到过的问题吗？我认为这是个普遍问题。是的。我们采用的是一种混合架构（hybrid architecture）。好的。也就是说，有的走云端、用领先的模型，有的走本地部署（on-prem）、用一些更开放的开源模型。然后根据工作负载以及谁来使用，我们会把它导向不同的地方。好的。所以这是基于工作负载来决定的。实际上，与我同行的一位同事就非常关注投资回报率（ROI），关注我们从 AI 中获得的价值；而要做到这一点，我们需要了解运行成本。所以我们绝对是在把运行成本与价值流放在一起看。我们的做法是先做一个试点来验证技术。好的。从试点中，我们可以拿到统计数据，用来估算整体成本，再与预估的价值做比较。好的。如果看起来会有 ROI，我们就大力推广，把它用起来、往前推进。好的。如果没有，我们就说到此为止。到此为止。我们学到了东西，然后继续前进。至于成本管理，回想一下云计算的早期，对吧？不，对吧？我是说，当年人们并没有……不，情况很相似。是的。实际上，很奇妙的一点是，从云计算中发展出来的 FinOps（云成本治理/财务运营）社区，现在真的已经全力投入 AI 了。对。没错。它就是从云计算早期发展出来的。我想人们已经吸取了教训。是的。从云计算早期汲取了教训，所以现在 FinOps 已经是……

[840s - 960s]

A component of you know everything that at least what we're doing, and I know a lot of the you know fellow CIOs that I meet with are looking at FinOps before they yeah they commit to you know a huge AI infrastructure to look at what it's going to cost by using similar different techniques yeah so building out that FinOps infrastructure is a really important component yeah absolutely it can't be an afterthought like it was with the cloud I think we everybody learned their lesson from the cloud one of the things that you mentioned resonated with me and it's this idea of understanding you know in order to create an ROI or understand ROI for AI and agents you have to understand value and the value that's provided an ROI that's just based on cost replacement isn't as powerful as one that's based on value that's created for the business that's right but that's historically very elusive for businesses really understanding you know the value of an HR process or a you know marketing process you know manufacturing process have you how have you tackled that challenge yeah it's something that people don't like to do so what we've tried to do is keep our metrics very simple okay so for example you know productivity we'll measure but we don't consider to be part of the value bucket unless it you know has a big impact on headcount or something like that okay but that's kind of expected table stakes yeah it's table stakes because I'm a firm believer that this is the next wave of collaboration tools and they're if you don't do it now you're just going to be left behind so that's the productivity side but otherwise we're actually this might sound a little silly to you but we're using some of the principles of lean such as six six sigma oh okay right oh interesting yeah I mean very lean right to go in and look.

【译】……我们所做的一切中不可或缺的组成部分，至少我们的做法是这样；而且我知道很多与我见面的 CIO 同行们，在承诺投入庞大的 AI 基础设施之前，都会先用类似的各种方法来看看成本会是多少。是的。所以搭建那套 FinOps 基础设施是一个非常重要的组成部分。是的，绝对重要，它不能再像云计算当年那样成为事后才想的事，我想我们都从云计算那里吸取了教训。你提到的一点让我很有共鸣，就是这个观点：要为 AI 和 agent 创造 ROI 或理解 ROI，就必须理解价值、理解所提供的价值。仅仅基于成本替代的 ROI，远不如基于为业务创造价值的 ROI 有力。没错。但历史上，这对企业来说一直非常难以捉摸——真正理解一个 HR 流程、一个营销流程、一个制造流程的价值。你是怎么应对这个挑战的？是的，这是人们不喜欢做的事。所以我们尝试把指标做得非常简单。好的。比如说，生产率我们会衡量，但我们不把它算进「价值」那一桶里，除非它对人员编制（headcount）之类有很大的影响。好的。但那基本是意料之中的、入场的门槛。是的，是门槛，因为我坚信这是协作工具的下一波浪潮，如果你现在不做，就会被甩在后面。这是生产率方面。除此之外——这听起来可能有点傻——我们其实在用一些精益（lean）的原则，比如六西格玛（Six Sigma）。哦，好的。对。哦，有意思。是的，我是说非常精益，去深入审视……

[960s - 1080s]

That process design, okay, and how to collapse it, and this and that, and it's actually giving us what we need in order to look at ROI. So I would not recommend doing any big Six Sigma cost analysis thing. But if you take the, I was going to say the first thing that popped into my mind was kind of slow and big process, and this doesn't seem to be the age for that. No, it isn't. So you have to really be deliberate in paring down that process to what you need in order to get the value. You know, understand what is costing and the time spent, so that you can calculate. You know, the before and the after, because it's really important to get that before baseline, and then you can say, okay, if I apply a GenTech AI or AI to it, have I shortened it? Yeah. Right? Have I improved quality? So you have quality metrics before and after. So just getting those before metrics using some of those techniques really takes the emotion out of the process. We've covered a lot of ground. What's your advice for other CIOs that are looking to kind of grapple with this modernization challenge? I would say a couple, couple of things. I'll go back to, you know, practice what you preach. Yeah. Right, which is you know, pull that leaf from the terminal. Yeah, that's right. Right. So, so do that, but don't wait for the perfect solution either, because it's not, it's not going to come anytime soon. Yeah. So start to experiment. Start to do different things. Start to, you know, encourage your people to learn. Okay. Encourage your people to fail a little bit because you learn through failure, right? And then move forward. That's what I would say. Excellent, excellent. Well, Cindy, thank you so much. Thank you. Great to chat with you. Awesome. Thank you. Thank you.

【译】……那套流程设计，好的，以及如何把它压缩、如何做这做那，这其实恰恰给了我们审视 ROI 所需的东西。所以我不建议搞什么大型的六西格玛成本分析。但如果你拿——我想说的是，我脑海里蹦出来的第一个词是「又慢又大的流程」，而现在似乎已经不是那种时代了。是的，不是了。所以你必须真正有意识地把那套流程精简到你所需的程度，以获取价值。搞清楚成本在哪、时间花在哪，这样你才能计算前后对比，因为拿到「之前」的基线真的非常重要，然后你才能说：好，如果我给它加上 GenTech AI（原文转写如此，疑似 agentic AI）或者 AI，我有没有把它缩短？是的，对吧？我有没有提升质量？这样你就有了前后的质量指标。所以仅仅是用其中一些方法拿到「之前」的指标，就真的能把情绪从流程中剥离出去。我们聊了很多内容。对于其他正在努力应对现代化挑战的 CIO，你有什么建议？我想说几点。我会回到那句话：言行一致，以身作则（practice what you preach）。是的。对，也就是亲自到终端上去上手操作。是的，没错。对。所以要这样做，但也不要等待完美的解决方案，因为它不会很快出现。是的。所以开始实验，开始尝试不同的东西，开始鼓励你的人去学习。好的。鼓励你的人稍微失败一下，因为失败让人成长，对吧？然后继续前进。这就是我要说的。太好了，太好了。Cindy，非常感谢。谢谢。很高兴和你聊。太棒了。谢谢。谢谢。

[1080s - 1082s]



【译】（音频结尾静音，无语音内容）
