---
title: "「与其卖产品，不如租产品」：黄仁勋复职后谈英伟达的下一章——为国家安全保留芯片所有权、称 99% 网安工作该交给开源模型、不立「储君」的继任规划"
date: 2026-12-24T13:34:55+08:00
draft: false
tags: ["灰色信源", "No Priors", "黄仁勋", "英伟达", "开源模型", "网络安全", "地缘政治", "美国政治", "AI趋势"]
categories: ["podcast-summary"]
summary: "黄仁勋 11 月辞职、11 月 23 日复职后做客 No Priors，谈英伟达的下一章。他称公司正从科技公司转型为「关键基础设施公司」：对「有疑问」的客户不再卖断芯片，而是在整条供应链保留技术所有权，「本质上是在租产品」，首要理由是国家安全，其次是为股东拉长算力变现周期，「希望」做成全球最大的经常性收入业务之一。他还称每家企业 99% 的网络安全工作应由开源与免费模型完成，Nemotron 须贴近前沿供企业后训练；继任上不立「储君」，改设临时运营团队。数字与说法均归属节目与嘉宾；约 20:00–22:00 两分钟转写缺失。"
---

## 先说结论

这是黄仁勋（Jensen Huang）11 月辞职、11 月 23 日复职之后第一次回到 No Priors，但节目几乎没有重述风波：他用一个词「Humble」承认个人错误「没有停留在个人层面」，随后整场都用来讲英伟达的下一章。最具体的变化在商业模式——对「有疑问」的客户，英伟达不再卖断芯片，而是在整条供应链中保留技术所有权，用他的话说「本质上是在租产品」；他把首要理由定为国家安全（拥有资产才能知道它一生在哪里），股东回报是第二层，并且只以「希望如此」收尾。真正的矛盾也在这里：一家以卖断芯片著称的公司，要把「控制力」而不是「出货量」当成产品，但「有疑问」由谁判定、按什么标准，节目没有回答。同一套逻辑延伸到开源和组织：他称每家企业 99% 的网络安全工作应由开源与免费模型完成，Nemotron 必须贴近前沿以便企业后训练；继任上不立「储君」，新设「临时首席运营团队」，并承认这套规划「最近被压力测试」。对读者来说，这期节目给出了观察英伟达未来一年最具体的三个指标——租赁模式是否落地、Nemotron 是否贴住前沿、继任流程是否真成了「活着的流程」——而所有数字与判断都出自他本人口述，节目没有提供独立佐证。

## 信源说明

- **频道与节目**：YouTube 频道 No Priors: AI, Machine Learning, Tech, & Startups，节目 No Priors；主持人在开场称本期为「年度节目」（our annual episode）。视频：[https://www.youtube.com/watch?v=RW2ExRs1U3o](https://www.youtube.com/watch?v=RW2ExRs1U3o) ，标题 A Conversation with Jensen Huang: Rebuilding Trust Through Action，发布 2026-12-22（UTC），时长 2356 秒（约 39 分 16 秒）。
- **主持人与嘉宾**：主持 Sarah Guo 与 Gavin Baker，嘉宾黄仁勋（Jensen Huang）。核实依据：视频简介与节目在 Spotify 的简介均写明「Sarah Guo and Gavin Baker are joined by Jensen Huang, Founder, President and CEO of NVIDIA」；转写开场「Today, I'm here with Jensen Huang and Gavin Baker」可确认开场介绍者是 Sarah Guo；黄仁勋的职务以 NVIDIA 官网个人页为准（创始人、总裁兼 CEO，1993 年创立）。两位主持人的外部身份参考 Atreides Management 的公开页面：Gavin Baker 为该机构管理合伙人兼首席投资官，Sarah Guo 为 Conviction 创始人兼管理合伙人。转写没有说话人标签，除开场外无法区分哪位主持人在提问，正文按语境写「一位主持人」；黄仁勋的回答按章节与语境归属。
- **标题与内容**：相符。标题「Rebuilding Trust Through Action」正是他在 [720s–1050s] 一节的原话（rebuild trust through action），内容覆盖回归自述、国家安全与新商业模式、合规重建、开源与网络安全、管理架构与继任。
- **背景**：黄仁勋 11 月辞职、11 月 23 日复职（NVIDIA 董事会当日公告），站内在 Hard Fork 年终特辑与复职当周的 AI:AM 讨论中已有大量报道，本文一句带过、不重述；节目本身也几乎未谈风波细节。
- **转写方式与覆盖**：本文依据视频的英文自动转写（ASR），按每 120 秒一段共 20 段，覆盖 [0s–2356s]。**其中 [1200s–1320s]（约 20:00–22:00）一段转写仅剩一个词「language」，即两分钟内容缺失**，位于官方章节「NVIDIA's Open Source Strategy」（1191 秒起）开头，正文对应小节已注明，缺失部分未按标题或简介补写。转写中的 Generation SM、the VL、certes 所指不明，按原文保留。
- **赞助**：节目简介未列赞助商，转写未见赞助口播；片尾为节目的订阅引导，不入正文。
- **声明**：本文为转写整理与归纳，数字与说法归属节目与嘉宾，未独立核实。

## 回归首秀：从一句「Humble」开始的自省（[0s–125s]）

这期 No Priors 年度对谈，是黄仁勋（Jensen Huang）11 月辞职、11 月 23 日复职之后第一次回到这档节目。风波本身——辞职、复职与国会听证——站内在 [Hard Fork 年终特辑](https://inkeast.github.io/MessageDaily/posts/2026-12-22-hard-fork-2026-year-in-review-lutnick-testimony/)与[复职当周的 AI:AM 讨论](https://inkeast.github.io/MessageDaily/posts/2026-11-27-aiam-number-must-go-up-jensen-return-givedirectly/)里已有大量报道，本文不重复；节目本身也几乎没提这段背景，直接从他本人开口那一刻开始。

Sarah Guo 的开场介绍很短：今天她和 Gavin Baker 一起对谈黄仁勋，这是一期「特别节目」，主题是 英伟达（NVIDIA）、「第二次机会」（second chances）、芯片、模型和整个 AI 技术栈对国家安全的意义，以及「美国最重要的公司之一的下一章」。黄仁勋落座后只寒暄了两句「很高兴见到你们」，紧接着第一个问题就直奔过去一个月：「对你、对 英伟达 来说，这是相当不寻常的一个月。关于这一切，你有什么想说的？」注意这个问法把人和公司放在同一个宾语里——「对你们来说」——这正是接下来他的回答要处理的东西。

黄仁勋的回答只有一个词：「Humble」（谦卑）。随后是一段没有修辞、也没有辩解的自我陈述。他说自己犯了「深刻的错误，人生中深刻的个人错误」：对妻子不忠，「为婚外情感到羞耻」，伤害了妻子、家庭，以及「这个世界上我最爱的人」。

这段陈述里最值得注意的，是他主动把私人行为与公司风险连在一起的那句因果：**正因为 英伟达 是这样一家公司，他的个人错误「没有停留在个人层面」**，于是伤害了公司，伤害了那些「和我一起如此努力把公司建起来的那么多员工」，也伤害了美国公众——那些「信任我、信赖我们公司、依赖我们」的人。他把后果概括为「我造成的痛苦和伤害」，没有把责任推给媒体、政治对手或任何外部环境。从顺序上看，这本身就是一条信息：他没有先谈业绩、AI 竞赛或地缘政治，而是先处理个人责任。

还要看到这段陈述里没有的东西。节目没有追问任何事实细节，他也没有提到董事会、国会听证或具体指控；「个人错误没有停留在个人层面」是他对结构的描述，而不是对事件的重述。对关注风波本身的读者来说，这一段没有新的细节，它给出的是一个创始人对「公众公司领袖的私人行为本身就是公司风险」的明确承认。这也解释了他为什么把自己接下来的三个角色依次列为父亲、丈夫和领导者——前两个是对家庭的修补，第三个才是对公司的。另一个细节是他把「美国公众」直接列进受损名单；从这段话可以推断，他是在用一家具有公共属性的公司的标准来要求自己，这与节目后段他给 英伟达 下的新定义——「关键基础设施公司」——是同一套逻辑。

对于如何使用这段经历，他的说法是：自己「学到了非同寻常的一课」，现在要把学到的一切转化为「成为最好的父亲、最好的丈夫、最好的领导者」，「我下定决心」。当一位主持人接着问「你回来了？」时，他只补了一句：「我百分之百回来了（I'm 100% back）。」至此个人话题结束，节目转入他真正想谈的框架——美国要怎样赢下 AI。

## 赢下 AI：「五层蛋糕」与一场让美国重新成为建造者的工业革命（[120s–370s]）

个人话题只用了一分多钟，节目随即把话筒交给一个更大的框架。一位主持人说，黄仁勋此前多次表示，这段时期对他最重要的事情之一，是深入思考「帮美国赢下 AI、帮社会与 AI 共赢」意味着什么。黄仁勋的回答先把三个人放进同一条时间轴：「我们三个人都从最开始就在场，看着这个行业成长」；然后给出定性——这是美国「几代人一遇」的机会，而 AI「不只是技术，它是一场完整的工业革命」。

他用来组织这个判断的比喻是「五层蛋糕」（five-layer cake）：美国有机会在整个技术栈的每一层获益。他在这一段点到的层面包括：规模「史无前例」的可持续能源投资；芯片——「我们今天领先」，英伟达 决心「继续推动我们的领导地位」、「拉开差距」，成为「世界领导者」；AI 云与数据中心；AI 模型，「无论闭源还是开源」；以及最末端的使用者——100% 的美国企业。他强调每一层都「依赖其他每一层才能成功」，但每一层又都必须「到世界各地去赢」。

接下来是一组由他给出的目标数字，性质上是愿景而非预测：美国的技术栈、芯片栈要占世界的 80%、乃至 90%；AI 云和数据中心占世界的 90%；AI 模型占 90%；而受益于 AI 的美国企业要达到 100%——「无论是 150 年历史的老公司，还是 150 天前刚成立的公司」。他随即把逻辑收拢成一句：推进 AI 要面向整个国家，而不只是科技行业、不只是「两三家以 AI 出名的公司」，这是「把所有人带上」的方式。

这个「不只是少数公司」的判断，引出了他在这段里最有信息量的观点：**叙事过度聚焦于几家训练模型的明星公司，让人以为那就是全部，但实际发生的是一次「整个经济范围的升级」。**他的例证是制造业。他说美国经济「很大程度上已经转向信息工作者」，而现在有机会重新成为一个「建造者之国」——造芯片、造计算机、建数据中心、造机器人、造火箭、造船，「造我们过去造的所有东西」，并且是「站在 AI 革命的肩膀上」去做。

为什么 AI 会带动制造业？他的说法是：「谁能想到 AI 是一个制造业问题？你在制造智能。」产出在最终意义上是数学，但因为全社会、所有行业都在使用智能，它必须 24/7 不间断地被「生产」出来。顺着这条线，他抛出一个反常识判断：「谁能想到这会是 50 年来对蓝领、对勤奋的建筑工人和电工来说最好的事情？」一位主持人接话：「我不会想到。」黄仁勋答：「正是。创造了数百万就业。」并补充其中很多位于小社区——英伟达 到这些地方建厂，必须「很好地成为社区的一部分」；他承认「有很多事情可以做得更好、更好地与他们合作」，但重点是「我们在创造就业，我们带着整个国家一起走」，「不只是几家科技公司」，而是「每一个行业的工业革命」。

把这段话拆开看，是一条完整的链条：AI 从「少数公司的模型竞赛」被重新定义为「全经济的工业升级」；升级的物理形态是制造——芯片、计算机、数据中心、机器人、火箭、船舶；制造带来蓝领、建筑工人与电工的就业，而且不少落在小社区；因此公司必须学会做社区伙伴。黄仁勋承认最后一步「有很多可以做得更好」，这是整段里唯一的自我限定；至于「数百万就业」「50 年来最好」，节目没有给出数据来源，读者应把它们当作黄仁勋的口径，而非核实过的统计。这段话引出的下一个问题也就顺理成章：如果 AI 是国家层面的工业革命，英伟达 在其中的国家安全职责究竟是什么？

## 国家安全职责与「保留所有权」的新商业模式（[360s–720s]）

一位主持人的提问把上一节的宏大叙事落到公司层面：英伟达 在国家安全中的工作，究竟是交付能赢的芯片、做好合规，还是发明新的技术与商业模式？黄仁勋的回答是「都是，而且必须并行」。但他把优先级说得很明确：作为一家「伟大的美国公司」、对美国国家安全经济与产业最大的贡献，是「留在前沿，造出全世界都需要的最好技术」——「这是我们最大的责任，是我们的超能力（superpowers）」。他补充，这正是他决定复出的原因：公司里有「惊人的天才」和「不可思议的管理团队」，「一起我们能创造奇迹」，而他要回来推动这件事。

不过，紧接着的「但是」才是这一节的核心。他说计算机行业的供应链「庞大而复杂」，是数万亿美元的产业、世界最大的产业之一，并且「绝对会成为世界最大的产业」。于是问题变成：如何一方面自己完全遵守出口管制，另一方面确保下游环节也合规，从而整体上保护国家安全？

他的分析从旧模式的漏洞开始。过去 英伟达 卖芯片，认识自己的客户，只卖给该卖的人、只卖给同样遵守出口管制的客户；但「随着这份责任被传递下去，就会出现泄漏」——因为他们造的技术太值钱。他的结论是「我们要成为典范，我会推动这件事」，但他对行业的判断留了余地：「我相当确定整个科技行业、芯片行业都不得不跟进。」这些出口管制与对华芯片销售的背景，站内 [Hard Fork 的芯片内幕一文](https://inkeast.github.io/MessageDaily/posts/2026-12-15-hard-fork-nvidia-scandal-chips-inside-story/)已有展开，此处不赘述。

于是有了他称之为「商业模式上的大变化」：芯片仍然卖给最可信的美国伙伴和最可信的全球伙伴，但「只要有疑问」，英伟达 就在整个供应链中**保留对技术的所有权**。他用一句条件句说明用意：「如果我永不失去控制权、永不交出技术的所有权，我就能在它的整个生命周期里监控它。」他承认这带来「难以置信的影响」，但没有在节目里展开。这个模式实际上把客户分成两类：被判定为「可信」的伙伴照旧买断；落入「有疑问」范围的，拿到的不再是产品，而是一项受监控的服务。黄仁勋没有说明「疑问」由谁判定、按什么标准判定，这是这套模式在节目里留下的最大空白。

一位主持人立刻从股东角度追问：这个模式对国家安全很有力、控制力更强，但对股东意味着什么？黄仁勋的回答是：「与其卖产品，我们本质上是在租产品。」他把收益分成两层。第一层是国家安全：既然拥有资产，就「确切知道资产在哪里——物理上和数字上——贯穿它的整个一生」，「这是基础，是我们这么做的首要原因」。第二层才是商业：对客户和生态伙伴，部署大型基础设施所需的资本门槛被降低了；对股东，计算能力可以在「长得多」的时间里变现，因为 英伟达 的计算是通用、高度多元、可互换（fungible）的——「什么模型都能跑」，而且因为持续用软件升级而「耐久」。

他对股东回报的措辞是个人估计：「我的估计是，对股东来说结果会非常棒；最重要的是，对国家安全来说至关重要。」当主持人替他总结「你们要建一个大的经常性收入（recurring revenue）业务」时，他答：「是的，我们要建世界上最大的经常性收入业务之一——希望如此。」这句「希望如此」是节目里少见的限定语。

这一节的结尾，黄仁勋给出了对公司性质的新定义。他说 英伟达 从一家「快速成长的技术公司」转型为一家「关键基础设施公司」——整个产业、数十万家公司、美国以及美国之外的许多国家都依赖它；它是「世界智能、世界计算的关键基础设施」，必须以「更高的责任感」来对待，其中包括建立一家有韧性的公司，能够承担它如今身为美国国家安全一部分的职责。

## 从「守法」到「用行动重建信任」：合规、情报老兵与供应链全程管控（[720s–1050s]）

「关键基础设施公司」的定义刚落地，一位主持人就把质疑摆上桌：很多公司都有首席合规官，你们需要做的远不止这些，也需要重建远超于此的信任。这个提问的前提其实是黄仁勋自己给出的：他说 英伟达 一直「以遵守法律和出口管制为荣」，「但那只是开始，只是帮助国家保护国家安全的第一步」。他还说，自己真正自豪的是在「如何建造产品、如何交付产品、如何监控和控制产品贯穿整个供应链」上的新思路——从员工的新能力、「建立在文化之上」的新内部系统，到新的商业产品与商业模式，这些都要同步升级。

他的总纲是：「我们要用行动重建信任（rebuild trust through action）。」具体由董事会推动、已经「启动」的几件事里，第一是设立首席合规官（Chief Compliance Officer），并且合规组织要「贯穿每一个组织」，直接向董事会汇报，同时进入管理团队；覆盖范围从「行为合规」（behavioral compliance）到「国家安全与出口管制合规」以及两者之间的一切。值得注意的是「行为合规」被排在最前面——这与他开场自述的个人错误直接对应，意味着新的合规职能不只针对出口管制，也针对公司内部人的行为。

第二件事是与美国政府在情报领域更紧密地合作。他说这是公司「第一次」拥有来自情报界、经验丰富的老兵「作为员工」，目前是一个小团队，未来会扩大。职责被他定义为两件事：「头号任务」是发现风险、让公司远离伤害；如果看到关于最终用途（end use）的担忧，就报告给美国政府，「由他们决定如何处理」。此外还有大量的信息共享——「因为世界很大」，英伟达 可以向美国政府提供信息。他特意标注了一句：「这是新的。」

第三件事是安全的「升级」。过去安全职能被放在组织深处某个地方；现在物理安全变得非常重要，因为公司拥有了「要盯上几十年」的资产，「包括一直到它的处置（disposition）」；员工的人身安全也要更严肃地对待。

「处置」这个词引起一位主持人的追问：难道不能相信客户说一句「这块芯片或这套系统已到寿命终点」就放手吗？黄仁勋答「正是如此」，并展开供应链的长度：交付芯片的供应链上有一千家公司，还有「供应商的供应商的供应商」这种 英伟达 看不到的环节；产品造好之后，这件「现在很有价值」的东西还要经过一条很长的供应链才到最终用户手中。他的结论把管控重点说得很具体：不需要控制化学品和封装材料，但「当技术最终成型、能工作时」，就必须一路控制到最终用户、贯穿其整个生命周期——「这正是我们的新商业模式让我们能做到的事」。

由此推出的组织需求是：过去没有的专业能力——情报界人才、合规官；「强得多」的网络安全与物理安全。另一条线是 英伟达 作为「前沿 AI 模型公司」的身份：他说公司在「语言之外」也是前沿的，包括物理 AI（physical AI）、机器人技术、生物学、交通运输。相应地，要让董事会能深度监督 AI 安全工作、监督贯穿整个技术栈的合规组织，并引入外部审计。他把这几年的转型形容为「极其深刻」：「一方面我为它骄傲，我们的员工做成了非凡的事；但世界对我们的依赖，也是我们必须极其严肃对待的事。」

一位主持人由此转入下一个话题，并带来一个更尖锐的批评框架：有人认为 AI 行业和一些模型公司「从网络风险的角度把世界点着了，现在却指望以很高的利润率收费来灭火」——「我们现在付不起 90% 的利润率来修这个问题。」

## 开源模型与网络安全：用「蜂群」制造不对称（[1050s–1200s]）

黄仁勋面对的问题很具体：「从保护美国免受网络事件的角度，谈谈开源。」他的回答先纠正了一个常见的前提。「记住——你们都知道——AI 是模型，加上它的工具框架（harness），再加上它解决问题时能调用的所有工具。它不只是模型，它是一个由其他技术组成的系统。」在这个定义下，一个「今天接近前沿的开源模型」，只要配上懂网络安全、能接入合适工具的 harness，就已经具备「很多能力」来保障系统安全。换言之，在他看来网络安全这类任务的瓶颈不在模型有多前沿，而在模型是否被嵌进一个能调用工具的系统里。

在这个前提下，他给出量化判断：最先进、因此也最昂贵的模型仍可用于「一部分工作」，但「每家公司需要做的网络安全工作中，绝大部分——99%——真的应该由开源模型和免费模型来完成」。这是「我认为」的判断，节目里没有给出数据支撑；但它直接回应了上一位主持人提出的「付不起 90% 利润率」的质疑——如果绝大多数防御工作可以由免费模型完成，高利润率的付费就只剩下一小块。

理由是「能力上的不对称」。「一个攻击我们的模型，应该由一群免费的模型来防御。」他说，要有能力派出「一群又一群又一群」的模型，才能形成这种不对称；而「除非其中一边几乎免费，否则你不可能有不对称」。所以他的结论是：网络安全行业要想安全，就需要几乎免费的模型——「否则你永远不会有随之而来的不对称」。这里的关键不是开源模型比前沿模型更强，而是防御端需要的数量级，只能由边际成本趋近于零的模型来填满。措辞上值得留意的一点是，他两次用的都是「几乎免费」（practically free）而非「免费」——开源的是模型权重，运行它们的算力仍然有成本，只是相对前沿模型的调用价格趋近于零。

他点到的合作方包括 CrowdStrike、Palo Alto Networks（派拓网络）和 Cisco（思科），称它们「在整个领域做了很棒的工作」；当一位主持人确认「是用开源模型」时，他答是，并补充「当然还有它们自己内部的后训练（post-trained）模型」——也就是说，在他的设想里，开源模型与各公司自己后训练的专有模型是并存关系，而非替代关系。

从这些说法可以推断出两点节目没有明说的含义。其一，「蜂群」仍然要跑在芯片上，免费的是模型权重而不是算力，这与上一节「租计算」的商业模式并不矛盾。其二，不对称逻辑成立的前提是攻击方同样依赖模型；如果攻击来自不靠模型规模的传统手段，这套防御的规模优势就要打折。节目没有讨论这两个前提。

节目在 1191 秒进入官方章节「英伟达 的开源战略」，主持人的下一个问题刚起了个头——「能不能再深挖一下？英伟达 按使用量、按模型数量、按贡献……」——话题由此从开源的必要性转向 英伟达 自身在开源领域的位置。

## 从「免费模型蜂群」到「每家美国公司都是智能公司」：Nemotron 为什么必须贴住前沿（[1200s–1440s]）

上文黄仁勋把开源模型放进网络安全的框架里讲：一个来犯的模型，要用成群的免费模型去挡，而只有当防守一方几乎零成本，这种不对称才成立。顺着这条逻辑，他在本段把开源模型的角色从「防御工具」推进到「整个经济智能化的底座」，主持人则紧追一个问题：英伟达自己的开源模型 Nemotron 能不能一直贴住前沿。需要先说明一点：转写在 [1200s–1320s] 只留下一个词，约两分钟的音频内容缺失，以下据 [1320s] 之后的内容接续。

黄仁勋的论述起点是后训练（post-training，在预训练好的基座模型之上，用行业数据和任务继续训练）。他说，通过后训练，模型可以变得「超级」——随即改口为「超级专业化智能」（super specialized intelligence）：他相信通用人工智能（artificial general intelligence，AGI）是存在的，但在一个个专业领域里，通用模型竞争不过专门化之后的模型，「我们要做的只是让基座更靠近前沿」 [1320s–1440s]。

一位主持人补上了这条判断所针对的担忧：外界担心少数前沿模型公司最终会「吞并整个经济」（subsume the economy）。黄仁勋的回答把问题拆成两层：英伟达负担得起一次「接近前沿」的训练（near frontier training run），而企业不必自己从头训练——无论是沃尔玛（Walmart）、埃克森美孚（Exxon Mobil）还是福特（Ford），都可以在这个基座上后训练出自己的专业化智能。他的结论是：「每家美国公司都能成为一家智能公司。」 [1320s–1440s]

主持人此时把承诺直接摆上桌：「这没错，但我们必须保持接近。Nemotron 必须保持接近前沿。你承诺做到这一点。」黄仁勋的回答是「我们正在这样做」。他给出四条支撑：英伟达有相应的智力能力、资源和规模，而且「对确保计算的多样性有真诚的利益」（按语境理解，即不让算力与模型生态只剩一条路）——无论是技术、战略、经济性还是商业模式，英伟达的激励「完全透明、完全一致」。他没有为这四条逐一给出证据，但举了一个落地例子：网络安全领域，与 CrowdStrike 的合作只是其中之一，「还有许多其他案例」，Nemotron 在这些伙伴推进网络安全能力的过程中扮演着深入的角色 [1320s–1440s]。

从这段对话可以听出，黄仁勋为开源模型设定的位置并不是「追赶前沿的替代品」，而是「足够靠近前沿、任何企业都能拿去后训练的公共底座」。它的价值取决于两件事同时成立：英伟达持续投入让 Nemotron 不掉队，以及企业后训练的成本低到沃尔玛和福特都负担得起。前一点是主持人替听众追问的承诺，后一点是黄仁勋自己给出的前提，两者在这段里都没有得到数字层面的佐证。

主持人没有继续追问投入规模，而是把镜头转向黄仁勋本人：你一直在谈经济和公司会怎样演化，那你自己呢？你说回来之后，要从过去非常成功的 25 到 30 年的领导方式，变成一位「不同的、更好的领导者」——具体要在哪里不一样？这个问题开启了下一节关于公司架构与文化的讨论。

## 「造出所有机器的那台机器」：黄仁勋怎样重新定义 CEO 的工作（[1440s–1680s]）

面对「如何成为不同的领导者」这个问题，一位主持人先用外界对他管理风格的描述做了铺垫：他被认为有大量直接汇报的下属，「手指伸到每一个角落」。黄仁勋没有否认，只回了一句「在英伟达的每一个部分，是的」 [1440s–1560s]。这句轻描淡写的承认，恰好成了他解释自己领导方式的入口。

黄仁勋把英伟达分成两层：一层是市场看到的产品与技术，他说自己「为此非常自豪」；但他说「最自豪的是造出所有机器的那台机器」，也就是公司本身。这台机器由三根支柱构成：人、这台机器的架构，以及把这些绑在一起的文化——他把文化比作操作系统，规定「什么是合适的、什么被鼓励、什么是不合适的」。他补充说，每台计算机的架构都不同，英伟达 GPU 的架构让它独一无二，而「英伟达这家公司的架构」一直是他眼中的「秘密武器」 [1440s–1560s]。

这个框架的具体含义，来自他和团队对所造之物的判断：他们在造一台「世界从未见过的计算机」，要同时做到世界级的 GPU、CPU、网络交换机、系统、系统软件、算法和「大量的数学」，而且全部作为一个整体协同工作。由此推出一条组织原则——没有任何一部分比别的更重要：网络团队不比 CPU 团队重要，CPU 团队不比 GPU 团队重要，GPU 团队不比软件团队重要。他把这种工作方式称为「极端协同设计」（extreme co-design）：让各领域的专家同时坐在一张桌子前、同时解题。他列举的桌上成员里有一个转写为「certes」的团队，所指不明 [1440s–1560s]。

他在 [1560s–1680s] 把这张桌子上的成员点了一遍：负责下一代产品的团队（转写为 Generation SM）、负责「解耦推理」（disaggregate inference）算法的团队、负责机电「脊柱」（spine）的团队，「全都同等重要，因为事实证明它们确实同等重要」。接下来是他认为的关键难题：怎样避免公司顶层只剩一种狭窄的专业——要么是芯片公司，要么是系统公司，要么是软件公司，而不是「全都是」？他的解法是「把所有人抬上来，一起带到顶层」。他把结果归因于公司架构：正因为公司的架构如此，产品看起来才不一样，公司的能力、做事的速度和规模才不一样。换句话说，在他这里，「公司架构」不是一个比喻，而是与 GPU 架构同等级的设计对象——这是他把「三根支柱」称为秘密武器的原因。

同一个原则也改变了职能之间的地位。黄仁勋说，他把供应链放在与市场营销、软件工程「同一水平」，因为一切都重要；而市场营销对他而言不只是推广，而是生态——「英伟达不能只靠造英伟达来建成，而是靠造出围绕我们的所有生态、开发者、软件和产业」。这也解释了他为何说自己对生态和连接的开发者「在意至深」。

一位主持人此时问了一个直白的问题：那弱点是什么？黄仁勋的答话从组织设计转向了另一个议题——过去 30 天里，继任规划被拿出来讨论，「而且理应如此」。他说自己一直认为，继任规划的本质是「创造条件」，让董事会在时机到来时能判断谁是公司最合适的 CEO。这个「条件」具体指什么，是下一节的主题。

## 继任规划：不立「储君」，设「临时运营团队」，把选择条件而不是人选留给董事会（[1680s–2040s]）

黄仁勋给继任规划下的定义是：管理层与董事会的任务，是创造条件，让董事们在时机到来时能够判断谁是「对公司来说最合适的 CEO」。他紧接着加了一个限定：理想情况下这位 CEO 来自内部，但也必须创造出「让董事会同样可以考虑外部 CEO」的条件——因为没有人能在今天判断几年后、甚至十年二十年后，谁才是对的那个人 [1680s–1800s]。

他要创造的「条件」有具体形态：一个庞大而深厚的专家池，池里的人「曾经坐在同一张桌子前，一直在共同解决问题、应对挑战、参与战略」；再配上董事会自己对「时机到来时需要什么」的判断。至于他本人的退出，他的设想是「当我最终离开时，希望能提前一年告诉董事会」，然后大家一起创造寻找下一任 CEO 的条件 [1680s–1800s]。

接下来他解释了英伟达为什么一直没有「储君」（heir apparent）。他的理由不是姿态，而是激励结构：一旦选定一个人，「你没有选一个人、抬一个人，而是贬低了其他 59 个人，还把一个靶子贴在那一个人——男性或女性——的背上」。一位主持人对此补充道，这种情况下「他们往往留不住」。黄仁勋接着说，管理团队突然不再平等，某些职能变得比其他职能更重要，所以「储君制」不是正确的继任方式 [1680s–1800s]。这里的 59 对应他后文提到的 60 人管理团队——一个被抬高，其余 59 个同时被压低。

但不设立储君留下了一个缺口：如果他「被巴士撞了」怎么办。他停顿了一下，补了半句「而最近感觉像是真的发生了一次」——这是整段访谈里他对过去数周风波少有的直接调侃。他承认此前没有一个现成的临时组织可以接上；于是最近他和董事会创建了一个新设想——「临时首席运营团队」（interim chief operating team）。它的职责是「不漏一拍」地维持公司按季度、按业务节奏继续执行。他指出，真正负责「关账和交付结果」的运营团队，本质上是供应链（他连说了三遍「供应链」，并特别区分芯片与系统两条线）、销售队伍，再加上首席财务官（CFO），所以这个团队必须事先指定 [1800s–1920s]。这个构成本身就说明了他对公司的理解：能在突发情况下让公司继续运转的，不是某个「二号人物」，而是交付链上的几个职能合在一起。

一位主持人帮他归纳了三个组成部分：临时运营委员会、创造出来的条件，以及让所有人都明白「选出下一任 CEO 的流程会是什么」。黄仁勋连声同意，并透露自己最近已把英伟达的继任规划写成文字，分享给管理团队和董事会，会继续打磨 [1800s–1920s]。

到 [1920s–2040s]，他给这件事加了两个限定。第一，继任规划「必须是一个永续的、活着的流程」，不是一份写完归档的文件。第二，「虽然我们一直有这套理念和哲学，但它最近被压力测试了，我们必须在改进它上做得更好」。这句自我评价把前面关于「条件」和「流程」的设计，与他在 [1800s–1920s] 承认的「此前没有临时组织」连了起来：理念早已有之，缺的是在真正需要时能立刻运转的那部分。至于这套规划在压力测试中具体暴露了哪些问题，他在这一段里没有展开。

## 60 个人的管理团队怎么运作：松耦合的「分布式计算系统」与以透明赋能（[1920s–2160s]）

继任规划的话题刚收尾，一位主持人就换了一个角度：这个问题与继任无关——「极端协同设计」要在 60 个不同的人、或这么多重要职能之间运转，具体怎么做？他给出的反方直觉是：把公司看成系统，这是一个带宽与沟通问题，会拖慢决策。黄仁勋的回应只有一句：「我们没遇到过这个问题。」 [1920s–2040s]

他先纠正一个他认为的误解——外界「不知怎么」就认定，管理层层面的所有决策都是他做的。「恰恰相反」，他说，这是一个「松耦合的分布式计算系统」（loosely coupled distributed computing system）；他随即也承认，自己「确实做一些决定」。他描述了这个系统的节点：60 位高管（e-staff）各自属于三类之一——职能型，比如深耕硅光子学、网络与交换机、CPU、VLSI（超大规模集成电路）、算法的人；垂直市场型，比如制造、机器人、自动驾驶、电子游戏；以及公司职能，比如供应链、财务、法务。「这三类，就是那 60 个人。」 [1920s–2040s]

能坐上这张桌子的门槛，被他定义为「几乎可以当任何公司的 CEO」；事实上，「外部也有几位 CEO 曾出自这个团队」。所以他把管理团队称为一个「培养 CEO 的组织」。这些人自己做大部分决策，高度自主 [2040s–2160s]。

自主的前提是信息对称。黄仁勋说，之所以能授权，是因为所有人都知道战略、愿景；因为大家一起解过又大又复杂的问题，他们知道「问题是什么、我们怎么走到这一步、谁负责什么、为什么做这个决定」。他把这条原则压成两句话：「我们通过透明来赋能。你通过知识来赋能。」他给出的反例是许多组织的做法——两三个人凑在一起做决定，之后再告诉所有人，这等于在「把所有人放在同一个房间里」的同时剥夺了他们的权力 [2040s–2160s]。

透明带来两个直接后果。第一，决策做完后不需要再拆成一堆小任务层层传达，每位高管自然清楚自己的组织要做什么，这背后是「信任」。第二，因为人人平级，合作不需要许可：供应链、芯片团队、「the VL」（转写原文，所指不明）和系统团队会自行协同，不必让某人的上司去和另一人的上司沟通。他把这些团队称为「自治系统」、「分布式计算机」 [2040s–2160s]。

那黄仁勋本人在这个系统里做什么？他说自己编排的是那些「任何两三个组织都解决不了」的难题：他把问题摆上桌，可能附带一个关于大方向的意见，然后大家一起把它拆开，共同弄清该做什么。他用「鼓舞人心」「有趣」形容这种讨论，并说这正是管理团队能长期共事的原因。这个回答也顺带回应了主持人的带宽担忧：在这个模型里，CEO 不是所有信息的汇聚点，而是少数跨组织难题的发起人。

从这些描述可以推断，「松耦合」之所以成立，靠的不是节点之间少沟通，而是节点之间共享同一份上下文——战略、愿景，以及一起解题时留下的「为什么这么决定」。沟通的成本被前置到了共同解题的时刻，而不是留到执行时层层传达。也要看到这一段的局限：面对「60 人协同会不会拖慢决策」的质疑，黄仁勋的正面回应只有「我们没遇到过这个问题」一句，没有给出决策周期、会议节奏之类的证据，主持人也没有继续追问。

## 「绝对相信」：创新在加速、想对员工说的话，以及一年后的英伟达（[2160s–2356s]）

黄仁勋用一句话否定了外界对他管理风格的另一种想象：微观管理（micromanagement）「恰恰是我们不做的事」，英伟达做的是「对齐与赋能」（alignment and empowerment）[2160s–2280s]。这个表态之后，一位主持人抛出了整场访谈里最直接的问题：即使过去几周有这些质疑，你是否仍然相信英伟达能赢、能继续领先？他的回答是「哦，绝对」。他没有援引市场份额或财务数据，而是指向产品节奏：英伟达的创新步伐「实际上正在加速」，从他们正在创造的技术就能看出来，「每一代出来都比前一代更加不可思议，而且这不会很快停止」 [2160s–2280s]。这是一个信念陈述——节目没有在这里给出任何佐证数字，黄仁勋也没被要求给出。

主持人接着换了对象：前面已经谈了如何对美国「做对的事」，如何对你和你的家人、对国家安全、对股东做对的事，那员工呢？黄仁勋的回答明显放慢了。他说过去这段时间收到了「大量的爱与支持」，许多员工写来私人信件表达支持，他们希望这家公司伟大。他想回馈给员工的，是一个从外面看回来的判断：这家公司「比我们以为的还要伟大」——它在世界、在地缘政治、在美国政治与社会中的位置，以及它与美国人民的关系，都是员工们「如此努力建造」的结果。他说自己「非常感激他们欢迎我回来，给了我这个机会」 [2160s–2280s]。这段话里他没有提到任何具体的人事安排或补偿承诺，谈的全是公司在外部世界中的分量。

到 [2280s–2356s]，他把这个机会的内容说得更具体：去完成「毕生的事业」，把公司带向他们现在拥有的那个愿景——「超越一家科技公司，成为一家关键基础设施公司」。他还说，自己期待把这段时间学到的东西、以及「从外部看英伟达是什么样子」讲给员工听，让他们知道他们建成的是一家多么不平凡的公司，而能回来是一种殊荣。收尾的三句话分别是承诺、感谢和期待：「我会比以往更努力，会比以往更好」；「我为他们骄傲，感激他们的支持」；「我等不及想看一年后英伟达会是什么样子」。

把这段话放回节目背景——黄仁勋 11 月辞职、11 月 23 日复职——来看，他对员工的回答里有一个值得注意的取舍。主持人的问题清单（美国、家人、国家安全、股东、员工）实际上把这场风波涉及的几类相关方排了一遍，而黄仁勋对员工的回答没有落在任何内部安排上，而是落在「公司在外部世界中的位置」上。这与他把公司定义为「关键基础设施公司」的提法一致：节目章节在中段就以此命名了一个小节，而到了结尾，它成了他对「下一章」的概括。同样值得留意的是，收尾部分没有再提及继任、董事会或合规——这些话题在前面的时段里各自被讨论过，黄仁勋最后选择把话题留在员工和「一年后的英伟达」上。

两位主持人以「谢谢你，黄仁勋。欢迎回来。」结束了对话。

## 这期节目意味着什么

对行业而言，这期节目的分量不在黄仁勋的信心表态，而在他把「国家安全」从一句公关辞令翻译成了具体的商业条款：谁被判为「有疑问」，谁就拿不到买断的芯片；控制点从化学品和封装材料移到「技术能工作之后」；合规职能直接向董事会汇报，并且「行为合规」排在出口管制之前。如果这套模式落地，英伟达与其说是在卖算力，不如说是在出租一种可被定位、被监控的算力——这会同时改写它的收入结构（一次性转向经常性）、客户关系（买断转向受监控的租约），以及同行面临的合规压力（他「相当确定」整个行业不得不跟进）。他在开源上的立场——99% 的网安工作该由几乎免费的模型完成、Nemotron 必须贴住前沿——是同一条思路的另一面：英伟达想守住的是计算层的位置，模型层的价值越分散、越廉价，算力层的地位就越稳。

我应如何理解与观察：第一，把它当作一份「意愿清单」而不是「事实清单」——80% 与 90% 的全球占比、「数百万就业」、「最大的经常性收入业务之一」都是他本人的愿景或估计，节目没有给出任何独立佐证，而「有疑问」由谁判定这个最关键的问题完全没有回答。第二，看三个能在未来一年被验证的信号：财报里有没有出现与租赁或所有权保留对应的收入科目或披露；Nemotron 的下一代与前沿模型的差距是否真的「贴近」；继任规划是否从「写下来分享」变成可被外部观察的流程，尤其是那支由供应链、销售和 CFO 组成的「临时运营团队」会不会被公开点名。第三，记住节目自己留下的缺口：20:00 到 22:00 的两分钟缺失正好落在官方章节「开源战略」的开头，黄仁勋对「按使用量、按模型数量、按贡献」的 NVIDIA 开源版图究竟说了什么，我们并没有听到；对他开源战略的判断，只能基于后文关于后训练与 Nemotron 的说法。

## 行业机制与启发

### 链条一：从「卖断芯片」到「租计算」——控制力本身成为产品

- **变化/信号**：黄仁勋称，对「有疑问」的客户，英伟达将在整条供应链中保留技术所有权，「与其卖产品，我们本质上是在租产品」，并希望做成「世界上最大的经常性收入业务之一」（[480s–680s]，正文「国家安全职责与「保留所有权」的新商业模式」一节）。
- **直接原因**：出口管制的责任向下游传递时「会出现泄漏」，因为造出的技术太值钱；只有不交出所有权，才能「在它的整个生命周期里监控它」（[480s–540s]）。他把首要理由明确列为国家安全——拥有资产才知道它「物理上和数字上」在哪里（[600s–640s]），股东回报是第二层。
- **谁获得/失去什么**：获得方是美国政府（资产可追溯）、英伟达股东（算力在「长得多」的时间里变现，且计算通用、可互换、软件升级延长寿命）和资本门槛被降低的生态伙伴（[600s–660s]）；失去方是落入「有疑问」范围的客户——拿到的不再是可自由处置的产品，而是受监控的服务；不跟进的同行则可能面临合规压力（他「相当确定」整个科技与芯片行业「不得不」跟进，[480s–510s]）。
- **二阶影响**（推断）：芯片从商品变为受监控的服务，收入结构由一次性转向经常性；二手与灰色市场的货源被压缩；客户对供应商锁定的警惕上升——最后这一点节目完全没有讨论，是这套模式最可能遇到阻力的地方。
- **未来观察指标**：财报中是否出现与租赁或所有权保留对应的收入科目与披露；「有疑问」的判定标准是否被公开说明；大型云厂商与主权客户是否接受租约条款；同行是否跟进他所说的「典范」。
- **对读者的启发**：当一家公司说「为了国家安全」，要同时追问它的收入结构怎么变——控制力本身可以成为可计价的产品；判断管控是否真实，看控制点是否设在「技术最终能工作」之后（[900s–960s]），而不是设在化学品和封装材料上。

### 链条二：开源模型从「追赶者」变成「数量级的填充物」——防御不对称与后训练底座

- **变化/信号**：黄仁勋称每家企业 99% 的网络安全工作「真的应该由开源模型和免费模型来完成」，因为「一个攻击我们的模型，应该由一群免费的模型来防御」（[1120s–1170s]）；他还称通过后训练可以得到「超级专业化智能」，让「每家美国公司都能成为一家智能公司」，而 Nemotron「必须保持接近前沿」（[1320s–1440s]）。
- **直接原因**：防御端需要的模型数量级远大于攻击端，而「除非其中一边几乎免费，否则你不可能有不对称」；在他的判断里，通用模型在专业领域竞争不过专门化后的模型，企业只需要一个「足够靠近前沿」的基座做后训练。主持人转述的「付不起 90% 利润率来修这个问题」（[1040s–1050s]）正是这套说法直接回应的对象。
- **谁获得/失去什么**：获得方是安全厂商（CrowdStrike、Palo Alto Networks、Cisco，用低成本模型做大规模防御）、每家能拿基座做后训练的企业，以及——按推断——英伟达本身，因为「蜂群」仍然要跑在芯片上；失去方是前沿模型公司在网安场景的高毛价付费空间，被压缩到「一部分工作」。
- **二阶影响**（推断）：模型层的价值向「模型 + harness + 工具 + 后训练」的系统层转移；开源基座能否持续，取决于英伟达持续投入的激励——他称激励「完全透明、完全一致」但没有任何数字；若 Nemotron 掉队，「每家公司都是智能公司」的前提随之失效。另外，不对称逻辑成立的前提是攻击方同样依赖模型规模，传统手段的攻击不在讨论范围内。
- **未来观察指标**：Nemotron 新版本与前沿模型的实际差距；安全厂商产品中开源模型的占比；企业后训练的成本与工具链成熟度。
- **对读者的启发**：评估一个开源模型，不看它是否「最强」，看它填的是哪个数量级——在防御场景里「够近且几乎免费」比「最强但昂贵」更有策略价值；评估任何开源承诺，看激励结构而不是口头表态，这也是主持人替听众追问「你承诺做到这一点」的原因。

### 链条三：不立「储君」的继任规划——把「条件」而不是「人选」留给董事会

- **变化/信号**：黄仁勋承认继任规划「最近被压力测试」，此前没有现成的临时组织；最近与董事会新设「临时首席运营团队」，由供应链（芯片与系统两条线）、销售队伍和 CFO 构成，并把继任规划写成文字分享给管理团队与董事会（[1800s–2040s]，正文「继任规划」一节）。
- **直接原因**：一旦选定储君，「你没有选一个人、抬一个人，而是贬低了其他 59 个人」，管理团队突然不再平等（[1680s–1800s]）；而突发情况下需要一个「不漏一拍」维持关账与交付的组织（[1800s–1920s]）。
- **谁获得/失去什么**：获得方是董事会（更大的专家池，以及「同样可以考虑外部 CEO」的条件）和 60 位高管（保持平级与自主）；失去方是任何单一「二号人物」的确定性——短期内市场对「谁是接班人」的明确预期反而更模糊（推断）。
- **二阶影响**（推断）：这套体系把稳定性押在「所有人共享同一份上下文」上——「我们通过透明来赋能」——因此对创始人持续在场、对董事会监督能力的要求不是更低而是更高；临时运营团队只覆盖「关账与交付」，不覆盖技术与愿景的方向。
- **未来观察指标**：继任规划文件是否有更多细节被披露；临时运营团队是否被公开点名；60 人管理团队的流失情况（对话中提到储君制下的人「往往留不住」）；董事会是否出现关于外部 CEO 候选人的讨论。
- **对读者的启发**：继任规划的产出是「条件」而不是「人选」。评估一家创始人主导公司的关键人风险，不要看它有没有公布接班人，看它有没有一个能在突发时「不漏一拍」的临时组织，以及这套流程是不是「活着的」而不是写完归档的。

### 链条四：从「科技公司」到「关键基础设施公司」——自我定义升级带来治理升级

- **变化/信号**：黄仁勋称 AI「不只是技术，它是一场完整的工业革命」，叙事过度聚焦少数训练模型的公司，掩盖了「整个经济范围的升级」（[240s–360s]）；英伟达则从「快速成长的技术公司」转型为「关键基础设施公司」——「数十万家公司」、美国以及美国之外的许多国家都依赖它（[680s–720s]）。
- **直接原因**：在他看来，智能必须 24/7 被生产出来，物理形态是芯片、计算机、数据中心、机器人、火箭、船舶；他称这是「50 年来对蓝领、建筑工人和电工最好的事情」，「创造了数百万就业」——两者均为他的口径，节目没有给出数据来源（[310s–360s]）。
- **谁获得/失去什么**：获得方是制造业、蓝领与小社区（按他的说法，且他承认社区合作「有很多可以做得更好」）；英伟达自己则主动接受更高标准：首席合规官直接向董事会汇报并进入管理团队、首次聘用情报界老兵、物理安全「一直盯到处置」、引入外部审计（[720s–1050s]）。值得注意的是合规范围把「行为合规」排在出口管制之前——与他开场的个人错误直接对应。
- **二阶影响**（推断）：一家公司把自己定义为「基础设施」，就等于邀请公众以基础设施的标准监督它；数据中心与工厂所在的小社区成为新的利益相关方，公司的社区关系从公关问题变成运营问题。
- **未来观察指标**：董事会合规与 AI 安全监督结构的公开信息；数据中心与工厂建设所在地的就业数据；「关键基础设施」定位是否带来监管对待的变化。
- **对读者的启发**：看一家公司的治理是否成熟，不看它说了什么责任，看它的合规职能向谁汇报、覆盖范围从什么开始。

## 参考来源

**节目与身份核实**

- 节目视频（No Priors: AI, Machine Learning, Tech, & Startups，2026-12-22 发布）：[https://www.youtube.com/watch?v=RW2ExRs1U3o](https://www.youtube.com/watch?v=RW2ExRs1U3o)
- 节目在 Spotify 的页面（简介写明主持 Sarah Guo、Gavin Baker 与嘉宾黄仁勋的职务）：[https://open.spotify.com/show/0O65xhqvGVHpgdIrrdlEYk](https://open.spotify.com/show/0O65xhqvGVHpgdIrrdlEYk)
- NVIDIA 官网黄仁勋个人页（创始人、总裁兼 CEO）：[https://nvidianews.nvidia.com/bios/jensen-huang](https://nvidianews.nvidia.com/bios/jensen-huang)
- NVIDIA 董事会 2026-11-23 复职公告：[https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Board-Reinstates-Jensen-Huang-as-President-CEO-and-Board-Director/](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Board-Reinstates-Jensen-Huang-as-President-CEO-and-Board-Director/)
- Atreides Management 公开页面（Gavin Baker、Sarah Guo 的外部身份）：[https://atreidesmgmt.com/gavin-baker-and-sarah-guo-on-the-infrastructure-powering-the-ai-era/](https://atreidesmgmt.com/gavin-baker-and-sarah-guo-on-the-infrastructure-powering-the-ai-era/)

**站内相关文章**

- Hard Fork 年终特辑里的黄仁勋风波与听证会：[https://inkeast.github.io/MessageDaily/posts/2026-12-22-hard-fork-2026-year-in-review-lutnick-testimony/](https://inkeast.github.io/MessageDaily/posts/2026-12-22-hard-fork-2026-year-in-review-lutnick-testimony/)
- Hard Fork 三位记者拆解芯片与对华出口管制背景：[https://inkeast.github.io/MessageDaily/posts/2026-12-15-hard-fork-nvidia-scandal-chips-inside-story/](https://inkeast.github.io/MessageDaily/posts/2026-12-15-hard-fork-nvidia-scandal-chips-inside-story/)
- 复职当周的 AI:AM 讨论：[https://inkeast.github.io/MessageDaily/posts/2026-11-27-aiam-number-must-go-up-jensen-return-givedirectly/](https://inkeast.github.io/MessageDaily/posts/2026-11-27-aiam-number-must-go-up-jensen-return-givedirectly/)
- 同节目两日前的年终对谈（Elad Gil 与 Sarah Guo 谈 2027）：[https://inkeast.github.io/MessageDaily/posts/2026-12-20-no-priors-elad-gil-sarah-guo-2027-rsi-biology-robotics-vulnpocalypse/](https://inkeast.github.io/MessageDaily/posts/2026-12-20-no-priors-elad-gil-sarah-guo-2027-rsi-biology-robotics-vulnpocalypse/)

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| NoPrayersPod | NoPriorsPod | 节目简介给出的节目官方账号 @NoPriorsPod |
| Palo Palo Networks | Palo Alto Networks | 网络安全公司 Palo Alto Networks 的官方名称 |
| The America's economy | America's economy | 语境为「美国经济已大幅转向信息工作者」，转写误听 |
| you're producing it 24 seven because | you're producing it 24/7 because | 语境：口语 twenty-four seven＝全天候，数字写法规范化 |
| own internal post train models | own internal post-trained models | 语境：后训练模型（post-trained models），转写漏掉 -ed |
| A open front open source model near the frontier | 保留原文 | 保留原文；疑为「an open frontier open source model」的口吃截断，无法确认 |
| We're going to build a bit. Yeah, | 保留原文 | 保留原文；疑为「a big—」被抢话打断，无法确认 |
| each one of the e staff members | each one of the e-staff members | 语境：指 NVIDIA 高管团队（executive staff）的通行写法 e-staff，转写漏连字符 |
| You actually de elevated fifty nine others | You actually de-elevated fifty nine others | 语境：与上句 elevate one 相对的动词 de-elevate，转写漏连字符 |
| the team that's working on certes | 保留原文 | 保留原文；疑点说明：certes 所指不明（疑为某芯片/团队名误识），本段无其他线索，无法核实 |
| no-dash-prayers.com | 保留原文 | 保留原文；疑点说明：片尾口播拼读站点域名，疑为 no-priors.com（官方频道邮箱 show@no-priors.com；检索 显示 nopriors.com 域名在售），站点域名无法确认，口播不入正文 |
| Generation SM | 保留原文 | 保留原文；黄仁勋提及的英伟达下一代产品/团队名的口述写法，未能核实 |
| the VL and | 保留原文 | 保留原文；语境为「芯片团队和 the VL 和系统团队」，缩写所指不明（疑为 VLSI） |

## 转写原文（修正版）

[0s - 120s]

Hi, listeners. Welcome back to No Priors. Today, I'm here with Jensen Huang and Gavin Baker for a special episode where we talk about NVIDIA, second chances, the importance of chips, models, and the entire AI stack to national security, and the next chapter of one of America's most important companies. Welcome, Jensen. Jensen, welcome back to No Priors, our annual episode. Thank you for doing this. I'm so happy to be here with you. I'm so happy to see you guys. Thank you. It's been quite a month for you, NVIDIA. What do you have to say about all of it? Humble. I've made deep mistakes, deep personal mistakes in my life. I was unfaithful to my wife. I'm ashamed to have affairs, and I hurt my wife. I hurt my family. I hurt the people I love the most in the world, and because of who NVIDIA is, my personal mistakes didn't stay personal, and as a result, it hurt our company, hurt our employees, so many people that worked so hard to build this company with me, the American public, you know, people who have come to count on me and count on our company and depend on us, the pain and suffering that I've caused, and I've learned I've learned an extraordinary lesson, and you know, at this point, I need to channel all of that, all of everything I've learned, into becoming the best father I can be, the best husband I can be, and the best leader I can be, and I'm determined.

【译】大家好，欢迎回到 No Priors。今天和我在一起的是黄仁勋（Jensen Huang）和 Gavin Baker，这是一期特别节目，我们聊英伟达（NVIDIA）、第二次机会、芯片与模型以及整个 AI 技术栈对国家安全的重要性，还有这家美国最重要公司之一的下一章。欢迎，Jensen。Jensen，欢迎回到 No Priors，我们的年度节目。谢谢你来做这期节目。我很高兴能和你在一起，很高兴见到你们。谢谢。对你、对英伟达来说，这一个月可不平静。对此你有什么想说的？谦卑。我这一生犯过很深的错误，很深的个人错误。我对妻子不忠。我为这些婚外情感到羞耻，我伤害了妻子，伤害了家庭，伤害了我在这个世界上最爱的人。而因为英伟达的身份，我的个人错误不再只是个人的，结果它伤害了我们的公司，伤害了我们的员工，伤害了那么多和我一起辛勤努力把这家公司建起来的人，伤害了美国公众，伤害了那些信任我、信任我们公司、依赖我们的人——我造成了那么多痛苦和折磨。我学到了，我学到了非同寻常的一课。到了此刻，我需要把这一切、把我学到的一切，都倾注到成为最好的父亲、最好的丈夫、最好的领导者上去，我下定决心。

[120s - 240s]

And you're back. I'm 100% back. You have said that one of the most important things for you in this period is thinking deeply about, you know, what it means to help America win AI and what it means to help society win with AI. What does that mean to you? It's such an extraordinary thing that we're going through, as we know, all three of us. We've been there since the very beginning and watched this industry grow. This is this is a once in a multi-generation opportunity for our country, and AI is not just a technology; it's a complete industrial revolution. And I've described it as a five-layer cake, and our country needs to benefit, has the opportunity to incredibly benefit across the entire stack. We're going to be able to invest in sustainable energy like no time in history. We're we're going to we're lead in chips today. I'm determined. Nvidia is determined to continue to drive our leadership, and we're going to pull ahead and we're going to be the world's leader in this area. But we have to lead in chips. We have to lead in every single layer, and what does that mean? And so I the way that the way I think about it is is every single layer depends on every other layer to succeed, but every single layer has to go win around the world. We want America's AI tech stack, chip stack, to be 80% of the world, 90% of the world. We want the AI clouds and data centers to represent 90% of the world. We want the AI models, whether it's closed or open, 90% of the world. We want 100% of our American companies, whether it's established companies from 150 years ago or companies that were built 150 days ago, we want every single one of these companies to benefit from AI. And so I think when we if we think holistically and we think about advancing.

【译】那你回来了。我百分之百回来了。你说过，这段时期对你来说最重要的事情之一，就是深入思考"帮助美国赢得 AI"意味着什么、"帮助社会借 AI 获胜"意味着什么。这对你来说意味着什么？我们正在经历的是一件非同寻常的事，我们三个都知道。我们从最一开始就在其中，看着这个行业成长起来。这对我们国家来说是一个数代人一遇的机会，而 AI 不只是一项技术，它是一场完整的工业革命。我把它形容为一个五层蛋糕，我们的国家需要从中受益，也有机会在整个技术栈上都获得难以置信的收益。我们将能在可持续能源上投资，规模史无前例。我们今天在芯片上领先。我下定决心，英伟达下定决心继续推进我们的领导地位，我们会进一步拉开距离，成为这个领域的世界领袖。但我们必须在芯片上领先，必须在每一层上都领先。那意味着什么？我的思考方式是：每一层的成功都依赖其他每一层，但每一层也都要去赢得全世界。我们希望美国的 AI 技术栈、芯片栈占到全世界的 80%、90%；我们希望 AI 云和数据中心占全世界的 90%；我们希望 AI 模型，无论闭源还是开源，占全世界的 90%；我们希望 100% 的美国公司——无论是 150 年前创立的老牌公司，还是 150 天前成立的新公司——每一家都能从 AI 中受益。所以我认为，如果我们整体地思考，思考推进……

[240s - 360s]

AI for the entire nation, not just the tech sector, not just two or three companies well known for AI, but think about holistically the entire country. I think this this is a way for us to bring everybody along. One of the areas that I'm most excited about is we're also reshaping the economy. America's economy has largely moved towards information workers. We have an opportunity to reshape United States so that we're a country of builders again, building chips, building computers, building data centers, building robots, building you know incredible systems, building rockets, building incredible things, building ships, building all of the things that we used to build, and we can be builders again. And I think using leveraging, standing on the shoulders of the AI revolution, I think we have an opportunity to do all of that. I think one of the things that happens because the narrative becomes so focused on a few companies that are amazing and very influential and innovative, innovative training models is that people think that's all there is when there really is an economy wide upgrade. It's really true. For example, who would have thought that AI is a manufacturing problem? You're manufacturing intelligence. Of course, the the what is output is mathematics, but in the final analysis, you're producing it and you're producing it 24/7 because people are using intelligence across every single segment of society across all these different industries. And so we have the opportunity now to rebuild United States into a manufacturing country again, and that's exciting. And who would have thought it would be the best thing in literally 50 years for blue collar jobs, for hardworking construction people, electricians? I wouldn't have thought it. Exactly, millions of jobs created, millions of jobs created, and many of these jobs are in small communities, and we have to do a really good job being part of their communities when we go there. There's a lot of things that we could do better partnering with them, but I think the incredible thing is we're creating jobs. We're bringing the whole country with us. This is

【译】……让整个国家的 AI 向前，而不只是科技行业，不只是两三家以 AI 闻名的公司，而是整体地考虑整个国家。我认为这是我们带动所有人的方式。我最兴奋的领域之一，是我们也在重塑经济。美国经济已经在很大程度上转向了信息工作者。我们有机会重塑美国，让我们重新成为一个建设者的国家——造芯片、造计算机、建数据中心、造机器人、造不可思议的系统、造火箭、造不可思议的东西、造船，造我们过去造过的一切，我们可以重新成为建设者。我认为，借助 AI 革命、站在它的肩膀上，我们有机会做到这一切。还有一点：由于叙事如此集中在少数几家了不起、非常有影响力、非常有创新精神的公司上——那些创新地训练模型的公司——人们以为那就是全部，但实际上这是一次整个经济范围的升级。确实如此。比如说，谁能想到 AI 是一个制造业问题？你是在制造智能。当然，产出的东西是数学，但归根结底，你在生产它，而且是全天候（24/7）地生产，因为社会每一个角落、所有这些不同行业的人都在使用智能。所以我们现在有机会把美国重建成一个制造业国家，这令人兴奋。谁能想到这会是整整 50 年来对蓝领工作、对勤奋的建筑工人、电工来说最好的事情？我是没想到。没错，创造了数以百万计的工作岗位，数以百万计的工作岗位，而且其中很多岗位是在小社区里。我们去到那里时，必须好好地融入他们的社区。在与他们合作方面，有很多我们可以做得更好的地方，但我认为了不起的是，我们在创造就业，我们带着整个国家一起前进。这是……

[360s - 480s]

AI is is exactly right. Not just a few technology companies. This is industrial revolution across every single sector. We're going to bring everybody along. What is NVIDIA's job in national security? Is it to deliver winning chips? Is it compliance? Is it coming up with new technologies and business models? What do you see as the responsibility of the company? Yeah, it's a great question. I I think it's all of that actually, and they have to go hand in hand. One of the most important things that we could do to be a great American company, to contribute to the American national security economy industry, the most important thing we could do is stay at the frontier, to build the world's best technology, to build the technology that the whole world needs. That is our single greatest responsibility. It's our superpowers. I'm I'm incredibly proud about that, and and I'm so proud of the the company and and the incredible talent. Absolutely, absolutely. We're going to keep doing it and even pull ahead. And and I I that that is the reason why I want to come back, so I could push that. I could drive that. We have amazing talent and inside the company and and they they do amazing things. I've got an incredible management team, but together we do we do miracle. And and and so I I want to. That's our most important thing is drive the technology. But it's also important to recognize that that as part of the chip industry, the the supply chain of the computer industry is vast and complex. It's a multi-trillion-dollar industry. It's one of the largest industries in the world, and it will be absolutely the largest industry in the world. And so the supply chain is complex, is diverse, and and so the question then is how do we, on the one hand, be fully

【译】……AI——说得完全对。不只是少数几家科技公司。这是席卷每一个行业的工业革命，我们要带动所有人。英伟达在国家安全中的职责是什么？是交付制胜的芯片？是合规？是提出新技术和新商业模式？你认为这家公司的责任是什么？是的，这是个好问题。我认为其实以上都是，而且它们必须齐头并进。要成为一家伟大的美国公司、为美国的国家安全经济产业做贡献，我们能做的最重要的事情——我们能做的最重要的事情——是留在前沿，打造世界上最好的技术，打造全世界都需要的技术。这是我们唯一最大的责任，是我们的超能力。我为此感到无比自豪，我为这家公司、为这些了不起的人才感到骄傲。当然，当然。我们会继续做下去，甚至进一步领先。这也是我想回来的原因，这样我就能推动它、驱动它。公司内部有了不起的人才，他们做出了不起的事情。我有一支出色的管理团队，但我们一起才能创造奇迹。所以我们最重要的就是驱动技术。但同样重要的是要认识到，作为芯片行业的一部分，计算机行业的供应链庞大而复杂。它是一个数万亿美元的产业，是世界上最大的产业之一，而且它绝对会成为世界上最大的产业。所以供应链既复杂又多元，那么问题就是：一方面，我们要如何完全……

[480s - 600s]

Compliant with export controls, but ensure that downstream from us that we can help to ensure it's export control compliant, so that overall our nation security is protected. And and so this is where a business model can make a big difference, you know, because back in the old days, today we would sell we would sell our chip. We know our customers. We we we sell only customers we should, and and and we we only sell the customers who comply also with the export controls. But as as that responsibility gets passed on, there's there's leakages as the technology that we build is valuable, and so we we can do a better job help as an industry. We you know I think we're going to take we're going to be the exemplar. I'm going to drive this forward, but I'm fairly certain that the whole technology industry, chip industry, will also have to support this. And so what's going to happen is instead of we'll sell chips to the very trusted of American partners and with the very trusted of global partners, but wherever there's questions, wherever there are questions, we will retain ownership of our technology through the entire supply chain. And so that is the big change in the business model. There's incredible implications associated with all of that, but if I never lose control, if I never pass on the ownership of the technology, I will be able to monitor it for its entire life. And Jensen, this new business model is very is powerful for American national security. It lets lets you exert a lot more control, but what does it mean for shareholders? Can you talk about that? Rather than selling the product, we're essentially going to be renting the product, and so the benefit the benefit of course from a national security perspective.

【译】……遵守出口管制，另一方面又要确保在我们下游，我们能帮助确保出口管制合规，从而使我们的国家安全整体上得到保护。这正是商业模式能发挥重要作用的地方。因为在过去、在今天，我们会卖芯片，我们了解自己的客户，只把芯片卖给我们该卖的对象，只卖给同样遵守出口管制的客户。但随着这份责任被传递下去，就会出现泄漏，因为我们构建的技术是有价值的。作为一个行业，我们可以做得更好。我认为我们会成为表率，我会推动这件事，但我相当确定整个科技行业、芯片行业也必须支持这一点。所以将发生的变化是：我们会把芯片卖给我们高度信任的美国合作伙伴和高度信任的全球合作伙伴，但只要存在疑问——无论哪里有疑问——我们都会在整个供应链中保留对我们技术的所有权。这就是商业模式上的重大变化。这一切会带来难以置信的影响，但如果我从不失去控制权，从不转让技术的所有权，我就能在技术的整个生命周期内对其进行监控。Jensen，这个新商业模式对美国国家安全非常有力，它能让你施加更多的控制，但对股东意味着什么？能谈谈吗？我们本质上不是卖产品，而是租产品。当然，从国家安全角度看，好处是……

[600s - 720s]

If we own the asset, so we'll know exactly where the asset is, physically and digitally, for its entire life, and that's really the foundation. That's the first thing, the first reason why we do it. Of course, for our shareholders, for our customers, for the ecosystem, we've lowered the bar for the amount of capital that's necessary to deploy large infrastructure for all of our ecosystem partners, and for our shareholders, we can monetize our computing for a much longer time. You know, as you know, NVIDIA's computing is versatile. It could be used for a lot of different types of things. So super diversified. It's fungible. It's you know you could use all kinds of different models, and the durability of it so long because we keep upgrading it with software, and so all of that technology is going to come to bear in the way we think about deploying this, and we'll be able to to monetize the value over a much longer longer period of time. You know, my my estimates is that for our shareholders, it's going to turn out fantastic. Most importantly, for national security, is is going to be vital. And you're going to build a big recurring revenue business. We're going to build a bit. Yeah, we're going to build one of the largest recurring revenues businesses in the world, hopefully. You mentioned, you know, the intersection of AI with national security. You've obviously got a central role in that now. What do you have to say about that? NVIDIA went from being a technology company, a fast-growing technology company. We transitioned into a critical infrastructure company, a company that the entire industry depends on, hundreds of thousands of companies depend on, United States depends on, but many other countries outside United States depend on. We are critical infrastructure for the world's intelligence, world's computing. We have to take that with an elevated sense of responsibility. Obviously, a lot of people depend on us, and so whether it's whether it's in in creating a company that is resilient and

【译】……如果我们拥有这项资产，我们就会确切知道资产在哪里——物理上和数字上——贯穿它的整个生命周期，这确实是根基，是我们这样做首要的原因、第一位的理由。当然，对我们的股东、我们的客户、整个生态系统来说，我们降低了为所有生态伙伴部署大型基础设施所需的资本门槛；对我们的股东来说，我们可以在长得多的时间里把计算能力变现。如你们所知，英伟达的计算能力是通用的，可以用于很多不同类型的事情，超级多元化，是可替代的——你可以用它跑各种各样的模型——而且它的寿命很长，因为我们不断用软件升级它。所以当我们思考如何部署这一切时，这些技术都会派上用场，我们能在长得多的周期里把价值变现。据我估计，对我们的股东来说，结果会非常棒。而最重要的是，对国家安全来说，这将是至关重要的。你们要建立一个大型的经常性收入业务。我们要建一块。是的，我们要建世界上最大的经常性收入业务之一，希望如此。你提到了 AI 与国家安全的交汇，你现在显然在其中处于核心位置。对此你有什么想说的？英伟达从一家科技公司——一家快速成长的科技公司——转变为一家关键基础设施公司，一家整个行业都依赖的公司，数十万家公司依赖它，美国依赖它，美国之外还有许多国家依赖它。我们是世界智能、世界计算的关键基础设施。我们必须以更高的责任感来对待这一点。显然，很多人依赖我们，所以无论是打造一家有韧性的公司、……

[720s - 840s]

And able to support the responsibilities that we're now part of, and be part of America's national security. You know, we've always prided ourselves in complying with the law and export controls and being compliant with that. But that's just the beginning. That's the first step of helping our country protect our national security. And and one of the things that I'm really really proud of is the new ideas that we're doing with respect to how we build our products, how we deliver our products, and how we monitor and control our products all the way through the supply chain. And so there's a lot to talk about there. And but where everything from new capabilities with our people, new systems inside our company that build upon culture to even new business products, new business models and products. A lot of companies they have a chief compliance officer. You guys need to do more than that, and also rebuild more trust than that. Like, what what do you have to do here? You know, we we um well, first of all, we're going to rebuild trust through action. The board has has a instituted and kicked off some really really wise things. We're going to have a chief compliance officer. The compliance organization is going to sit across every single organization, reports directly to the board, also sits on a management team. It's going to encompass every aspect of compliance, from behavioral compliance to national security and export control compliance, and and every aspect in between. That's that's a really important function. I'm very very proud of, and that's been that's been kicked off. Our company also needs to partner more closely with the U.S. government in the area of intelligence. And so, for the very first time, we have we have a really experienced veteran veterans from from the intelligence intelligence community, and they're very very good and.

【译】……能够支撑我们现在承担的责任、成为美国国家安全的一部分。你知道，我们一直以遵守法律和出口管制、保持合规为荣。但这只是开始，只是帮助国家保护国家安全的第一步。我真正感到骄傲的事情之一，是我们在如何构建产品、如何交付产品、以及如何在整个供应链中监控和控制产品方面的那些新想法。这方面有很多可谈的，涵盖了一切——从我们人员的新能力，到公司内部建立在文化基础之上的新系统，甚至到新的商业产品、新的商业模式和产品。很多公司都设有一个首席合规官。你们需要做得比那更多，也需要重建比那更多的信任。你们在这里到底要做什么？嗯，首先，我们要通过行动来重建信任。董事会已经设立并启动了一些非常非常明智的举措。我们将会有一个首席合规官。合规组织将横跨公司的每一个组织，直接向董事会汇报，同时也是管理团队的一员。它将涵盖合规的每一个方面，从行为合规，到国家安全和出口管制合规，以及介于其间的每个方面。这是一个非常重要的职能，我为此感到非常非常自豪，而且这件事已经启动了。我们公司还需要在情报领域与美国政府更紧密地合作。所以，有史以来第一次，我们拥有了一些经验非常丰富的老手，他们来自……

[840s - 960s]

As employees, as employees, and we have a small team. It's going to grow, and they're going to they're going to partner with the U.S. government so that so that we can keep an eye out. We can partner together to either either detect and keep the company out of harm's way. That's job one. To make sure that that if there are concerns that we see about end use, that we could report it to to the U.S. government and and let them decide how they want to handle the situation. But a lot of a lot of information sharing because the world is large. We could help the U.S. government with information. That's new. The the escalation of security. We used to put security and deep into organization somewhere. Physical security matters a lot to our company. We now have assets that we will have to keep an eye on for decades, including all the way through its disposition. And so, physical security matters a lot. Physical security of of ours, the employees, something that we have to take a lot more seriously. Physical, physical. Sorry, when you say disposition, you mean you can't just trust, for example, that a a customer has said an NVIDIA chip or an NVIDIA system is end of life and leave it there if it's that important. Exactly, a thousand companies who are part of our supply chain that delivers the chips, and even suppliers that we don't see because they're suppliers of suppliers of suppliers, and that supply chain after we're done producing our product, which is now valuable, it goes through a supply chain that's also really really long, ultimately to the end user. We we just have to be much more thoughtful about how to control every every aspect of it, and and I think the most important aspect of it is when the technology finally works. You don't have to control the chemicals and the packages and things like that, but when the technology finally works, we have to make sure that we control it all the way through the supply chain to the end user.

【译】……情报界，他们非常出色。作为员工，是作为员工加入的，我们有一个小团队，它会壮大，他们将与美国政府合作，这样我们就能保持警觉。我们可以一起发现问题、让公司远离危险——这是头等大事。确保如果我们看到对最终用途的担忧，可以报告给美国政府，让他们决定如何处理。同时还要进行大量的信息共享，因为世界很大，我们可以在信息方面帮助美国政府。这是新事物。安全级别的提升。我们过去把安全放在组织深处的某个地方。物理安全对我们公司非常重要。我们现在有一些资产需要持续关注数十年，包括一直到它的处置阶段。所以物理安全非常重要，对我们员工的物理安全，我们必须更加认真地对待。物理上的、物理上的。抱歉，你说"处置"，是指比如不能因为客户说一块英伟达芯片或一套英伟达系统已经报废到期，就把它丢在那里不管——如果它那么重要的话。正是如此。有上千家公司是我们交付芯片的供应链的一部分，还有我们根本看不到的供应商，因为它们是供应商的供应商的供应商。而在我们完成生产之后——产品此时已经很有价值——它还要经过一条同样非常长的供应链，最终到达最终用户。我们必须更加周到地思考如何控制它的每一个环节，而我认为最重要的环节是技术最终成型可用的时候。你不必控制化学品和封装之类的东西，但当技术最终可用时，我们必须确保在整条供应链上一直控制到最终用户。

[960s - 1080s]

Through its life, and so that's what our new business model is going to enable us to do. And so, the company needs experts. We need expertise that we didn't have before in intelligence community, compliance officers. Our cybersecurity is going to get a lot stronger. Our physical security is going to get a lot stronger. There's a whole new area that you know Nvidia's Nvidia is going to be a frontier AI model company, as you know. And we're frontier not just in language, we're frontier in physical AI, robotics technology, biology, transportation, and so we're we're frontier in so many different areas. One of the areas that that we're going we're going to do as well is just make also and enable our board to to be deeply able to monitor and and and oversee our AI safety tech our AI safety work, compliance organizations across the entire stack inside our company, external auditors, so on and so forth. And so, all of that is needs to get enhanced as well. And so, I think Nvidia's Nvidia's you know transformation from that technology startup in the last several years just the transformation is so profound. And and I'm proud of it on the one hand. Our employees have have done something extraordinary, but our responsibility and the dependency that the world has on us also is something that we have to take very very seriously. I was just going to double click on on cybersecurity and open source, and we touched on some of this earlier. But you reference cost, and I think it's really important. And some people have said that kind of the AI industry and some of the model companies it's kind of like they've set the world on fire from a cyber risk perspective, and now they're expecting to be paying paid very high margins to fix it. And can you just talk about open source and why it is so important for cybersecurity? Because right now we cannot afford to pay somebody a 90% margin to fix this.

【译】……贯穿它的整个生命周期，这就是我们的新商业模式将让我们能做到的。所以公司需要专家，需要我们以前不具备的专业能力——情报界人才、合规官。我们的网络安全会大幅增强，我们的物理安全也会大幅增强。还有全新领域：如你们所知，英伟达将成为一家前沿 AI 模型公司，而且我们不只是在前沿语言模型上，我们在物理 AI、机器人技术、生物学、交通运输上都处于前沿，我们在非常多不同领域都处于前沿。我们要做的还有：让董事会能够深入地监督我们的 AI 安全技术、我们的 AI 安全工作、公司内部整个技术栈上的合规组织、外部审计等等。这一切也都需要加强。所以我认为，英伟达在过去几年里从那家科技创业公司完成的转变，是极其深刻的。一方面我为此骄傲，我们的员工做成了非凡的事情；但我们的责任、全世界对我们的依赖，也是我们必须极其认真对待的。我想再深入聊聊网络安全和开源，我们前面已经碰到了一点。你提到了成本，我认为这非常重要。有人说，AI 行业和一些模型公司，从网络风险的角度看，有点像是他们把世界点着了火，现在却指望着别人付极高的利润率来让他们灭火。你能谈谈开源吗？为什么它对网络安全如此重要？因为现在我们付不起让某人以 90% 的利润率来修这个问题。

[1080s - 1200s]

Talk about open source in the context of keeping America safe from cyber events. Yeah, the the remember remember, and you know this. AI is the model, and its harnesses, and all of the access of tools that it uses to solve a problem. It's not just the model; it's a system of other technologies. A open front open source model near the frontier today, in the proper harness that knows how to deal with cybersecurity issues, with the access of the appropriate tools, has many capabilities, a lot of capabilities to make sure that our systems are safe and secure. You could still use the most advanced and most expensive, therefore, models to deal with some parts of the work, but the vast majority, I think, the vast ninety nine percent of the cybersecurity work that every company needs to do really ought to be done with open models and free models, and and the reason for that is because you want to you want to have an asymmetry of capability. One model, one model attacking us should be defended by swarms of of free models, and so we want to have the ability to have swarms and swarms and swarms of models that presents that asymmetry, and you can't have asymmetry unless one side of it is practically free, and so so I I think the the cybersecurity industry, in order to be safe, we need models that are practically free. Otherwise, you'll never have the asymmetry that comes with it, and so so I I think um I CrowdStrike is doing great work in this area. Palo Alto Networks, Cisco, we've got great partners that are working across this entire space and a whole bunch of with open source models with open source models, yeah, and and of course their own internal post and oh that's right, own internal post-trained models. And then can we also just double click? Nvidia is by you know num by usage by number of models by contribution.

【译】……在保护美国免受网络事件的背景下谈谈开源。好的，记住——这一点你是知道的——AI 是模型，加上它的支架（harness），以及它解决问题所能调用的所有工具。它不只是模型，它是由其他技术组成的一个系统。今天一个接近前沿的开源模型，配上懂得处理网络安全问题的合适支架，再接入适当的工具，就具备很多能力，很多能力来确保我们的系统安全无虞。你仍然可以用最先进、因此也最昂贵的模型来处理部分工作，但我认为，每家公司需要做的网络安全工作中，绝大部分——足足 99%——真的应该用开放模型和免费模型来完成。原因在于，你需要一种能力上的不对称：一个攻击我们的模型，应该由成群的免费模型来防御。所以我们希望有能力部署一群又一群又一群的模型，从而形成那种不对称。而如果不对称的一方不是近乎免费，就不可能有不对称。所以我认为，网络安全行业要想安全，就需要近乎免费的模型，否则你永远不会有随之而来的不对称。我认为 CrowdStrike 在这个领域做得很棒，Palo Alto Networks（派拓网络）、思科（Cisco），我们有很棒的合作伙伴在整个领域耕耘，用开源模型做了大量工作——用的是开源模型，对，当然也有他们自己内部的后训练——哦对了，自己内部的后训练模型。那我们再深入聊聊？英伟达，你知道，从使用量、从模型数量、从贡献来看……

[1200s - 1320s]

language

【译】语言

[1320s - 1440s]

But through that post training, to be super. I believe that that there's artificial general intelligence, but we're going to see we're going to see super specialized intelligence, and in these specialized ways, the general general purpose model can't compete. We just got to get get it closer. And by doing this, you know, there's a lot of concern that ultimately some of these frontier model companies may subsume the economy. But by you can afford to do a near frontier training run, and then let companies, whether it's Walmart, whether it's Exxon Mobil, Ford, they can post train their own specialized intelligence, and then every American company can be an intelligence company. That's correct, and and so, but we have to we have to stay close. Nemotron's got to stay close to it. You're committed to that. We're staying, yeah. And we we have the the we have the intellectual capability. We have the the resources. We have the scale, and we also have a genuine interest in ensuring diversity of computing. And so, so in every single way, whether it's technology or strategy or economics or business model, we're in our our incentives are completely transparent, completely aligned. And and I I think the you know in area cybersecurity, if if not our partnership with CrowdStrike is is one example, and there are many others where Nemotron plays a deep role in how they advance their cybersecurity. And so you can see a lot of this. You've been talking about what would be a huge evolution of the economy, the company. What about your yourself? When you came back, you told me and and others, I need to be a a different and better leader now from the first very successful 25 or 30 years of leadership. Like how how do you feel like you need to step up differently as CEO? Much has been said about your many reports, and you know, yeah, fingers everywhere.

【译】但通过那种后训练，就能达到超级水平。我相信存在通用人工智能，但我们会看到——我们会看到超级专业化智能，而在这些专业领域，通用模型是无法竞争的。我们只需让它再接近一些。而这样做，你知道，很多人担心最终某些前沿模型公司可能会吞并整个经济。但这样一来，你可以负担得起一次接近前沿水平的训练，然后让企业——无论是Walmart（沃尔玛）、Exxon Mobil（埃克森美孚）还是Ford（福特）——去后训练它们自己的专业化智能，于是每一家美国公司都可以成为一家智能公司。没错，所以我们必须要保持接近。Nemotron必须保持接近前沿。你们对此是有承诺的。是的，我们会保持。我们拥有智识能力，拥有资源，拥有规模，而且我们也有确保计算多样性的真实意愿。所以在每一个方面——无论是技术、战略、经济性还是商业模式——我们的激励都是完全透明、完全一致的。而且在网络安全领域，我们与CrowdStrike的合作就是一个例子，还有很多其他例子，Nemotron在它们推进网络安全的过程中发挥着深层作用。所以你能看到很多这样的应用。你一直在谈论这将是一场经济的巨大演变、公司的巨大演变。那你自己呢？你回来的时候告诉我和其他人，我需要成为一种与过去非常成功的25年或30年不同的、更好的领导者。作为CEO，你觉得需要在哪些方面有不同的提升？关于你众多的直接汇报者已经有很多讨论了，是的，到处都要管。

[1440s - 1560s]

In every part of NVIDIA, yeah. NVIDIA's very unique architecture. You know, if you, if you, on the one hand, people people see the market sees the the products and the technology that we create, and and and and I'm super proud of it. But I'll tell you, the most, the my greatest source of pride is the machine that builds all the machines, and the machine that builds all the machines is the company, which consists of its people, the architecture of this machinery. As you know, every computer has a different architecture. NVIDIA's NVIDIA's GPUs architecture is what makes it unique, and so the the NVIDIA company's architecture, I've always felt was our secret sauce. And then, lastly, it's culture, the operating system that binds it. What make what's appropriate, what's encouraged, what's inappropriate. Okay, and so the fundamental system of a company are these three pillars. I can, and so so the the thing that I realized as I was working on building NVIDIA and and all of us working together here, the management team and I working together, realized that what we're trying to build is a computing system that the world's never seen before. This is a this is a computer a computer that you have to be world class at you know technology called GPUs, CPUs, networking switches, systems, system software, algorithms, tons of mathematics, and all of it working together as one. And nobody's more important than the other. The networking team isn't more important than the CPU team. The CPU team is not more important than the GPU team. The GPU team is not important than the software team. And so we needed, and we call it extreme co-design. We wanted experts sitting at the table solving problems all at the same time. That this that the team that's working on certes and the team that's working on on our next.

【译】在NVIDIA（英伟达）的每一个部分，是的。NVIDIA有着非常独特的架构。你知道，一方面，人们看到——市场看到——我们创造的产品和技术，我为此非常自豪。但我告诉你，最让我——我最大的自豪来源，是那台建造了所有机器的机器，而那台建造所有机器的机器就是这家公司，它由其员工组成，以及这套机器的架构。你知道，每台计算机都有不同的架构。NVIDIA的GPUs架构是它独特的原因，所以NVIDIA这家公司的架构，我一直觉得是我们的秘方。最后，还有文化，就是把这一切绑定在一起的操作系统。什么是对的、什么被鼓励、什么是不合适的。好，所以一家公司的根本体系就是这三根支柱。然后，当我在努力打造NVIDIA的时候，当我们所有人——管理团队和我——在这里一起共事的时候，我意识到我们试图建造的是一个世界从未见过的计算系统。这是一台计算机，你必须在被称为GPUs、CPUs、网络交换机、系统、系统软件、算法、海量数学这些技术上达到世界级水平，并且让所有这些作为一个整体协同运行。没有谁比别人更重要。网络团队不比CPU团队更重要。CPU团队不比GPU团队更重要。GPU团队不比软件团队更重要。所以我们需要——我们称之为极端协同设计（extreme co-design）。我们要让专家们坐在同一张桌子前，同时解决所有问题。做certes的团队和做我们下一代的团队——

[1560s - 1680s]

Generation SM, or the team that's working on the algorithms to disaggregate inference, and the team that's working on the spine, which is electrical mechanical, they're all equally important because, as it turns out, they're all equally important. And so, how do you create a company where a narrow, where you don't just have a narrow set of expertise at the top, that you're a chip company, or you're a system company, or you're a software company, but you're all that? Well, the way to solve that problem is elevate everybody and bring it to the top. And because of the architecture of our company, notice the product looks different. The capabilities of the company is different. What we're able to do and how quickly we could do it and what scale is different. We treat, we, I treat, you know, we treat supply chain at the same level as marketing, at the same level as software engineering, at the same level because it all matters. You know, marketing is not just about promotions. Marketing is about the ecosystem, right? And so, as you know, I care so deeply about the ecosystem and the developers that we're connected with because Nvidia can't be created by just creating Nvidia. Nvidia is created by creating all the ecosystem and all the developers and all the software and all the industries that that surround us. And so, marketing is vitally important to me. And if you look at all of these different resources across the company, it's all because there's a holistic vision of what we want to do. But what's the weakness? And so, I think, I think the during during during the the this last 30 days, the question of succession planning was talked about, and and importantly so. I've always felt that succession planning was about creating the conditions by which the mission of the board, the mission, my mission, my management team's mission, extended management team's mission, is to create the conditions for the board.

【译】——Generation SM的团队，或者做推理解耦算法的团队，以及做骨架（也就是电气和机械部分）的团队，他们都同等重要，因为事实证明，他们都同等重要。那么，你如何创建一家公司，让顶层不只有狭窄的专业领域——不只是一家芯片公司、系统公司或软件公司，而是所有这些的集合？解决这个问题的方法就是把所有人提升起来、带到顶层。因为我们公司的架构，注意看，产品的样子就不同了。公司的能力不同了。我们能做到什么、能多快做到、能以什么规模做到，都不同了。我们把——我把供应链放在和市场营销同等的位置，和软件工程同等的位置，因为这一切都重要。你知道，市场营销不只是推广。市场营销是关于生态系统的，对吧？所以你知道，我如此深切地关心生态系统和与我们有联系的开发者，因为NVIDIA不能只靠创造NVIDIA本身来创造。NVIDIA是通过创造我们周围的所有生态系统、所有开发者、所有软件和所有产业来创造的。所以市场营销对我来说至关重要。如果你看公司里所有这些不同的资源，都是因为有一个关于我们想做什么的整体愿景。但弱点是什么？所以我认为，在过去这30天里，继任计划的问题被讨论了，而且理应如此。我一直认为，继任计划是关于创造条件，让董事会的使命——我的使命、我的管理团队的使命、扩展管理团队的使命——是为董事会创造条件。

[1680s - 1800s]

The directors, when the time comes, to determine who is the best CEO in the company for the company. Now, that CEO could ideally come from inside the company, but we have to create the conditions by which the board also can consider CEOs outside the company. Because ultimately, when the time comes, nobody today can determine years from now, or even several years from now, what would be the best CEO for the company for the next ten, twenty years. And so, so I think the mission should be to create the conditions by which they have a large pool of really deep experts that have sat at the same table, working on solving, being part of problems and challenges and strategies all along. And from that, from that large and deep pool of experts and and and their own vision about what is needed when the time comes, and hopefully, you know, when I when I finally go, I could tell the board a year in advance, and we can all work together to create the condition, you know, from from the conditions to create the to find the next CEO. And so that's the vision. That what's missing is we because we didn't want to have an heir apparent. The problem with heir apparents is that the moment you select one, you demotivate. You you you didn't select one. You didn't elevate one. You actually de-elevated fifty nine others and put a target on the one guy's one man or woman's back. That's right. Oftentimes they don't stay. The dynamics no no all of a sudden the the management team is no longer equal. Some functionalities become more important than others, and so we we felt that that heir apparents is not the right way to do succession planning. But what is missing though is that in the event I'm hit by a bus, and and recently it felt like a.

【译】——董事们，在时机到来时，能够判断谁是公司里最适合公司的CEO。那位CEO理想情况下可以从公司内部产生，但我们必须创造条件，让董事会也可以考虑公司外部的CEO。因为归根结底，当时机到来时，今天没有人能判定几年后、甚至若干年后，谁是公司未来十年、二十年的最佳CEO。所以我认为，使命应该是创造条件，让他们拥有一个庞大的、真正深厚的专家池，这些专家一直坐在同一张桌子前，参与解决问题、应对挑战、制定战略。而从这个庞大而深厚的专家池，以及他们自己对时机到来时需要什么的判断出发——希望如此，你知道，当我最终离开的时候，我可以提前一年告诉董事会，然后我们可以一起努力创造条件，去找到下一任CEO。这就是那个愿景。缺的是——因为我们不想设立一个「王储」。设立王储的问题在于，你一选定一个人，就会打击其他人的积极性。你并不是只选定了一个人、只提拔了一个人——你实际上是贬低了其他59个人，并在那一个人——那个男人或女人——的背上贴上了靶子。没错。他们常常留不下来。那种动态——不，不，管理团队突然之间就不再平等了。某些职能变得比其他职能更重要，所以我们觉得设立王储不是做继任计划的正确方式。但缺少的是，万一我被公交车撞了——而最近感觉就像是——

[1800s - 1920s]

Was and and and there wasn't a interim organization that was put in place. And so recently, I I worked with the board and we we created a new idea called the interim chief operating team. And basically, it's the team that would, without missing a step, keep the company executing on the quarters, executing on the business, executing on everything that it's executing on, without missing a heartbeat. And and so it's going to be a an operating team, and it's the operating team that that of course the the chief operating team for closing quarters and delivering on results for the company, are essentially the supply chain, the sales force, the supply chain, and the supply chain both in chips and systems, and then of course the CFO. And so that is now your your interim operating team, and that operating team just has to be designated in advance. And so I think that that I'm I'm still working with the board on on making sure we have a world class succession planning system. But I think it it I think I talked about the themes to create the conditions by which the company can provide the board a really large pool of extraordinary people, and and then the the interim team and then and then a whole bunch of other ideas to you know to elevate to present opportunities for the leaders to develop and and you know all of that. And I think sorry, I think part of that would be you have the interim operating committee, you have the conditions, but then everyone understands what the process will be to select the next CEO. That's right. That's right. And so I I recently wrote wrote up the succession planning at Nvidia and I shared it with the management team and the board and and and we'll we'll keep refining it. You know the succession planning and creating the environment for a culture and and and the conditions.

【译】——被撞了一样，而当时并没有一个临时组织被建立到位。所以最近，我和董事会一起工作，我们创造了一个新想法，叫做「临时首席运营团队」（interim chief operating team）。基本上，这个团队可以做到步调不乱，让公司继续按季度执行、继续执行业务、继续执行它正在执行的一切，心跳都不会漏一拍。所以这将是一个运营团队，而这个运营团队——当然，负责收尾季度并为公司交付成果的首席运营团队——本质上就是供应链、销售队伍、供应链，以及芯片和系统两方面的供应链，然后当然是CFO。所以这就是你们现在的临时运营团队，而这个运营团队只需要提前指定好就行。所以我，我仍在和董事会一起努力，确保我们有一套世界级的继任计划体系。但我认为——我想我谈到了几个主题：创造条件，让公司能为董事会提供一个真正庞大的杰出人才池，然后是临时团队，然后还有一大堆其他的想法，你知道，去提升、去为领导者们提供发展的机会，等等这一切。我想——抱歉，我认为其中一部分是：你有临时运营委员会，你有这些条件，然后每个人都明白挑选下一任CEO的流程会是什么。没错。没错。所以我最近把英伟达的继任计划写了出来，分享给了管理团队和董事会，我们会不断完善它。你知道，继任计划，以及为董事会创造环境、培养文化和条件——

[1920s - 2040s]

For the board to select the right CEO for for the future, that's going to be an ever ever process. Just has to be a living living breathing process, and and and during the last during you know although we've always had this vision and this philosophy, it real it was pressure tested recently, and and we have to do a better job improving it. Can I ask you a question that's actually not about succession planning, but how you make extreme co design between sixty different people or all of these very important functions work? Because a a conventional wisdom argument would be you you like if you look at it as a system, it's a it's a bandwidth a communication problem. Yeah. And it'll slow down decision making. Yeah. Haven't had that problem. What's exactly exactly so so I I there's a belief that somehow I make all the decisions at the management team level. It's exactly the opposite. It's a distributed. You make your decisions. No, I make some decisions. It's a distributed computing system, and it's loosely coupled distributed computing system, meaning that that the executives, each one of the e-staff members that manages either a they're either organized in functionality, some corporate function or some vertical market. Okay, if you look at the sixty people, they do one of those three things: somebody who is really deep in silicon photonics, somebody who is really deep in building networking and switches, somebody who's really deep in building CPUs, you know, so on and so forth, really deep in VLSI, really deep in algorithms, you know, something, and that those are kind of functional organization. Somebody who is really deep in some vertical market, okay, manufacturing, robotics, self driving cars, so on and so forth, video games, and then corporate functions: supply chain, finance, legal, you know, so on and so forth. And so between these three kind of categories that represents that sixty. Well, the most important thing is that by the time that you sit on the management team, I actually.

【译】——让董事会能为未来选出合适的CEO，这将是一个永续的过程。它必须是一个活生生的、有呼吸的过程，而在最近这段时间——你知道，尽管我们一直有这样的愿景和哲学，它最近确实经受了压力测试，我们必须做得更好、不断完善它。我能问一个其实与继任计划无关的问题吗？你是如何让60个不同的人、或者所有这些非常重要的职能之间的极端协同设计运作起来的？因为按传统观念的论证，如果你把它看成一个系统，这是一个带宽问题、沟通问题。是的。而且它会拖慢决策。是的。我们没遇到过这个问题。具体是怎么回事？——所以，有一种看法是，在管理层面上，所有决策不知怎么都是我做的。事实恰恰相反。它是分布式的。——你做你的决策。——不，我做一部分决策。它是一个分布式计算系统，而且是一个松耦合的分布式计算系统，意思是高管们——每一位e-staff成员——要么按职能组织，某种公司职能，要么按某个垂直市场组织。好，如果你看这60个人，他们做的是这三种事情之一：有人在硅光子学方面非常深厚，有人在构建网络和交换机方面非常深厚，有人在构建CPUs方面非常深厚，等等等等，有人在VLSI方面非常深厚，有人在算法方面非常深厚，诸如此类，这些是职能型组织。有人在某个垂直市场方面非常深厚，好，制造业、机器人、自动驾驶汽车等等等等、电子游戏，然后是公司职能：供应链、财务、法务，等等等等。所以在这三大类之间，就构成了那60个人。好，最重要的是，等到你坐进管理团队的时候，我实际上——

[2040s - 2160s]

Think that you're close to being CEO for almost any company, and in fact, there are other CEOs from outside who used to be on that. Okay, and so that's a CEO cultivating organization. They make most of the decisions by themselves. Most of the decisions, it's highly autonomous, and so they're empowered. They're empowered because they all know the strategy. We empower them because they all know what to do. They all know what the vision is. They all know what the strategy is. Because we're solving large, complicated problems together, they all know how we got there, what the problem was, who's going to who's going to do what, and and for what reason we chose you know made this decision. We empower people by transparency. Does that make sense? You empower people by knowledge. We now you could disempower people, and many organizations will say, okay, two or three of us get together, we'll make a decision, and we'll go tell everybody later. That disempowers people by putting everybody in the same room. We empower people. Now, of course, there's trust that comes along with that. When we're done with making a decision, we don't have to break it down into a whole bunch of little parts. By the time that we're done with a decision and a general direction, each one of the executives they know exactly what their organization needs to do, and so that's one. The second thing is because because everybody's on the same level, nobody needs permission to work with each other, and so the supply chain and you know the chip team and the VL and and the system team they're working together all by themselves. They're not asking somebody's boss to communicate with somebody else's boss because they know what needs to get done, and so these are autonomous systems. They're distributed computers. Now they the parts that that we that I orchestrate the parts that I orchestrate are problems that are too tough for any two or three organizations to solve, and so I tee up the problem. I might even tee up an opinion about about its general direction, and then we tear it out. We tear it down. We all figure out exactly what to do together, and and that conversation is and you know inspiring. It's fun, which is the reason why the.

【译】——认为你已经接近于能担任几乎任何一家公司的CEO，而且事实上，还有其他来自外部的CEO曾经就坐在那个位置上。好，所以这是一个培养CEO的组织。他们自己做大部分决策。大部分决策——这是高度自主的，所以他们是被赋能的。他们被赋能，是因为他们全都了解战略。我们赋能他们，是因为他们全都知道该做什么。他们全都知道愿景是什么。他们全都知道战略是什么。因为我们是一起解决大型复杂问题的，他们全都知道我们是怎么走到这一步的、问题是什么、谁要做什么，以及我们出于什么原因做了这个决定。我们通过透明来赋能人们。这样讲有道理吗？你通过知识来赋能人们。而你也可以剥夺人们的权力，很多组织会说，好，我们两三个人碰一下，做个决定，之后再去告诉所有人。那样做是在剥夺人们的权力。我们则是把所有人放在同一个房间里，以此赋能人们。当然，随之而来的是信任。当我们做完一个决定，我们不需要把它拆分成一大堆小部分。等到我们定下一个决定和一个大方向时，每一位高管都清楚地知道自己的组织需要做什么，所以这是第一点。第二点是，因为每个人都处在同一层级，没有人需要许可才能彼此合作，所以供应链、芯片团队、VL（转写疑似VLSI）团队和系统团队，他们全是自己在一起合作的。他们不会去找某人的上级去和另一个人的上级沟通，因为他们知道需要完成什么，所以这些都是自主的系统。它们是分布式计算机。而我——我所统筹的部分，是那些对任何两三个组织来说都太难解决的问题，所以我把问题摆出来。我甚至可能提出一个关于其大方向的意见，然后我们把它拆解开来，把它拆散。我们一起弄清楚到底该做什么，而这种对话，你知道，是很鼓舞人心的。很有趣，这就是为什么——

[2160s - 2280s]

Management team's been together for so long, and so, micromanagement is precisely the opposite of what we do. Empowerment is what we do. Alignment and empowerment. You believe, even with the questions of the last handful of weeks, that Nvidia can win, continue to pull ahead. Oh, absolutely! You know, it. You know what's really quite incredible is that that the pace of innovation at Nvidia is actually accelerating, and and you could just kind of tell from the technology that we're creating. Every single generation that's coming out is just more miraculous than every single generation before, and that's not going to stop anytime soon. We've talked about making it right with America. We've talked about make it right for you and your family personally. We've talked about make it right national security wise for the shareholders. Can you talk about the employees? Gosh, you know the the outpouring of love and support, and so many personal letters expressing expressing their their support, and they want they they aspire for the company to be great. What I hope to share with them is that, in fact, the company was even greater than we thought, and and our our position in the world, our position in in geopolitics, our position in politics, our position in the United States, society here, our with the American people, the company that that that we worked so hard to build, that they've worked so hard to build, and it's extraordinary. And and I'm I'm so grateful that they welcomed me back, and and gave me the gave me the chance. Um.

【译】——管理团队已经在一起这么久了，所以，微观管理恰恰是我们所作所为的反面。赋能才是我们做的。对齐与赋能。你相信，即使经历了过去几周的种种质疑，英伟达依然能赢、继续领先。哦，当然！你知道吗，真正非常不可思议的是，英伟达的创新速度实际上还在加快，而从我们正在创造的技术中你就能感觉得到。出来的每一代产品都比之前的每一代更加不可思议，而且这在短期内不会停止。我们谈过了如何对美国做个交代。我们谈过了如何为你和你的家庭在个人层面做个交代。我们谈过了从国家安全层面、为股东做个交代。能谈谈员工吗？天哪，你知道，那些倾泻而出的爱与支持，这么多表达他们支持的个人来信，他们希望——他们渴望公司变得伟大。我希望与他们分享的是，事实上，这家公司比我们所想的还要伟大，我们在世界上的位置、我们在地缘政治中的位置、我们在政治中的位置、我们在美国的位置、在这里的社会中、与美国民众之间的关系——这家我们如此努力打造的公司、他们如此努力打造的公司，是非凡的。我非常感激他们欢迎我回来，给了我这个机会。嗯。

[2280s - 2356s]

To go do our life's work, to take that company to realize that vision that we now have, beyond that technology company, becoming that critical infrastructure company. Part of it, I'm I'm excited about expressing back to them what I learned and what it looked like, what Nvidia looked like on the outside looking in, what the extraordinary, extraordinary company that they built, and what a privilege it is for me to be back. And and I'm going to work harder than ever, and I'm going to be better than ever. And I'm so proud of them. I'm so grateful for their support. And I, I got to tell you, I can't wait to see what Nvidia looks like a year from now. Thank you, Jensen. Welcome back. Thank you. Welcome back, Jensen. Happy to have you back. Thank you. Find us on Twitter at NoPriorsPod. Subscribe to our YouTube channel if you want to see our faces. Follow the show on Apple Podcasts, Spotify, or wherever you listen. That way, you get a new episode every week. And sign up for emails or find transcripts for every episode at no-dash-prayers.com.

【译】——去做我们毕生的事业，带领那家公司去实现我们现在怀有的那个愿景——超越一家科技公司，成为那家关键基础设施公司。其中一部分是，我很兴奋地想向他们表达我所学到的东西、从外面看进来是什么样子——英伟达从外面看起来是什么样子，他们建造的这家非凡的、非凡的公司是什么样的，以及我能回来是一种多么大的荣幸。我会比以往任何时候都更努力，我会比以往任何时候都更好。我为他们感到骄傲。我非常感激他们的支持。而我——我得告诉你，我等不及想看看一年后英伟达会是什么样子。谢谢你，Jensen。欢迎回来。谢谢。欢迎回来，Jensen。很高兴你回来。谢谢。在Twitter上关注我们，@NoPriorsPod。如果你想看到我们的脸，请订阅我们的YouTube频道。在Apple Podcasts、Spotify或你收听的任何平台关注本节目。这样你每周都能收到新一集。请在no-dash-prayers.com注册获取邮件，或在那里找到每一集的逐字稿。
