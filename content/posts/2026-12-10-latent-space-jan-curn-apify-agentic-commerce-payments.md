---
title: "Agent 还在用人的 API key：Apify 月付创作者两百万美元，agentic payments 仍停在原型阶段"
date: 2026-12-10T01:23:03+08:00
draft: false
tags: ["灰色信源", "Latent Space", "行业访谈", "Agent", "商业模式", "支付", "开发者工具", "工具调用", "创业", "AI趋势"]
categories: ["podcast-summary"]
summary: "主持人 swyx 对话 Apify CEO Jan Čurn。嘉宾称平台有十万个社区构建的工具，月付创作者两百万美元，ARR 接近一亿美元；但 x402 全球月交易量仅一百五十万美元，MPP 仅一千五百美元，agent 仍靠人预付的 API key 工作。Apify 因可变计费难对接支付标准，提前支持 MPP，护城河押在分发网络上。双方认为触发点是 Claude 或 ChatGPT 原生提供钱包开关。"
---
## 先说结论

这期表面在聊「工具界的 OpenRouter」，真正的线索是：当付款的仍是人、执行的是 agent 时，一门工具生意该怎么搭。Apify CEO Jan Čurn 描述的现状是，用户订一个每月二十美元的套餐、拿一个 API key 粘进 Claude，「然后就再也不见我们了」；他看好的 agentic payments，两个主要协议的体量还小到「基本不存在」——他称 x402 全球月交易量约一百五十万美元，MPP 只有一千五百美元。即便如此，Apify 提前对接了 MPP，理由不是热情而是成本：它的工具是开放式的可变计费，对进支付标准「不是一件简单的事」，晚做就要「再花半年去重建计费系统」。同一逻辑也解释了护城河——在写软件的成本趋近于零时，十万个社区构建的工具和约十万客户组成的网络，是「无法凭空生成的东西」。对做工具、做平台或关心 agent 支付的读者，这期的价值不在预测时间点，而在押注方式：把支付协议的接入当成一笔「省下半年重建时间」的保险，而不是对时间点的判断。

## 信源说明

- 频道/节目：Latent Space – The AI Engineer Podcast。
- 视频标题：「⚡️ The State of Agentic Commerce — Jan Čurn, CEO of Apify」；发布日期 2026-12-08；时长 1453 秒（24 分 13 秒）。视频：https://www.youtube.com/watch?v=RgKcyG61-3Y
- 讲者：主持人 swyx（Latent Space 主理人，片头自述「Hey everyone, swyx here」，转写作 Swix）；嘉宾 Jan Čurn（Apify 联合创始人兼 CEO，转写作 Jan Kern）。身份据节目页简介核实。录制于 AI Engineer 大会现场，转写中的「AIE」「World's Fair」指 AI Engineer World's Fair。
- 标题与内容是否相符：大体相符——全期围绕 agentic commerce 的现状（信用卡、订阅加 API key）、x402 与 MPP 的体量、Apify 的计费与市场模式；后半段（[960s] 之后）转入安全事件、2027 年的押注与大会形式，标题未覆盖。视频自动章节里有一段「Watch an agent pay for a Luma scraper」，本地转写中没有对应的 Luma 演示内容，正文未写。
- 转写覆盖：13 段，[0s] 至 [1453s]，覆盖全片。
- 转写方式：本地 Qwen3-ASR 对英文音轨的转写，附录附逐段中文翻译。明显错词按上下文校正，无法确定的保留原文。
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## 开场：agent 买的第一件东西，可能是一次 API 调用

主持人 swyx 用一场近期在 Twitter 上的争论开场：agentic payments（agent 自主付款）到底会不会成真。他称之为走向 2027、2028 年时「你能下的最分裂的赌注之一」[0s–120s]。他转述了 Sequoia 的 Alfred Lin 的提醒：所有嘲笑黑五 agentic commerce 数据的人，都忘了我们当初是多么不情愿把信用卡放到互联网上。主持人补了一句，这话从 Alfred Lin 口中说出，「你应该认真对待这个警告」——至于为什么是他，节目里没有展开 [0s–120s]。

但主持人认为大家可能看错了地方。他的原话是：「如果你的 agent 买的第一件东西不是一双鞋呢？如果它是一次 API 调用呢？」（What if the first thing your agent buys isn't a pair of shoes? What if it's an API call?）[0s–120s]。这一问定了整期的方向：与其盯着 agent 替人购物，不如看 agent 替人调用工具时，钱是怎么流的。

嘉宾是 Apify 联合创始人兼 CEO Jan Čurn。主持人在片头介绍，他多次登上 AIE 的舞台，公司「好得出奇」，用一个 API key 提供约十万个工具；在 Stripe 今年收购 OpenRouter 之后，大家都在找「工具界的 OpenRouter」，Apify 是常被提起的候选之一。预告的三个话题是：为 agent 做工具的经济学、是否真的需要新的支付轨道，以及给 agent 一个钱包之后会发生什么 [0s–120s]。

两人落座后先聊了一段旧事。主持人记得 Jan 是 MCP 专场「第一个被录取的讲者」，而且是用 MCP 申请的。Jan 回忆那次「挺有意思」，但也直言「多少有点像噱头」，因为大家显然可以走普通网站或 API/CLI 去申请；他把那次申请放回背景里——当时 MCP 正处在热度顶点，「所以在那上面借点力完全说得通」[120s–240s]。

## 十万个 Actor 的双边市场：卡住的不是供给

主持人请 Jan 先把 Apify 讲清楚，「你们有一些不错的里程碑可以报」。Jan 的定义很短：「简单说，我们在为 AI 建一个工具市场。」平台上大约有十万个工具，Apify 把它们叫作 Actor；用途主要围绕 web data，也就是从社交媒体、电商、酒旅、搜索引擎等站点取数据，但也越来越多地带入自动化工具和 agent [120s–240s]。

供给从哪里来？Jan 说，绝大多数 Actor 由社区构建，全球大约五千名开发者，而且「在上面赚的钱越来越多」。结构上是一个双边市场：一侧是创作者提供的工具，另一侧是他估计「现在全球大概有十万」的客户。他给出的经营数字是：对 web data 和工具的需求在增长，「越来越多的 agent 在买」，ARR 接近一亿美元——他随即收敛为「我想大概在八千万，但涨得很快」——同比增长约三倍 [120s–240s]。

主持人用自己曾在 Airbyte 做集成业务的经历接话：双边市场很难维护，你依赖贡献者，但有时他们交不出高质量的集成，而你还得维护自己的第一方集成，「是一场苦役」。他的问题是：对你来说最大的难题是什么？[120s–240s]

Jan 的回答分两层。第一层是起点：双边市场刚启动时既没有供给也没有需求，是典型的「鸡生蛋」冷启动问题。第二层是现在：跨过冷启动之后，「当前的主要约束是需求」，这也是他们更用力去扩的一侧。逻辑在于，只要有需求，「找到愿意构建、发布工具并靠它赚钱的人相对容易」[240s–360s]。

他给出的证据是给创作者的钱：「我们现在每月大约给创作者支付两百万美元，是去年的四倍，所以这套东西是运转的。」他还说，对很多创作者而言，Apify 已经成了主要收入来源；这些人不断在找新点子，对平台投入很深，「只要我们能给他们能造出来的任何东西找到用户，他们就很乐意去做」[240s–360s]。

AI 让「做出来」这一步变得更轻。Jan 提到，有的创作者围绕自己的 Actor 搭起了「软件工厂」，「只要有一个想法发出去，一天之内就做完了」[240s–360s]。换句话说，在他的描述里，供给不再卡在开发能力上，而是卡在「值不值得做」——需求一出现，供给就跟上。

那什么最好卖？主持人问的是最热门的 connector 和最重要的类别。Jan 说公司起家于 web data，所以至今「网页抓取仍是主要的驱动」；最受欢迎的目标，基本就是世界上访问量最高的那些网站——社交媒体里的头部平台、视频站、地图、搜索引擎，理由很直接：「这些数据是有价值的」[240s–360s]。

## 长尾、工作流与数据集：市场还能往哪长

热门网站只是一半。Jan 说，平台上还有一条「小众用例的长尾」——一些冷门网站或数据源，「也许是亚洲的、你根本不知道的」。他算了一笔账：哪怕只找到二十个客户、每个付几百美元，对那个构建并维护 connector 的人来说，「就成了有意义的收入」[360s–480s]。

这条长尾也解释了为什么必须靠社区：十万多个工具，「我们自己根本做不过来，世界上没办法由我们来建这么多工具并维护它们」。他补了一个限定：现在有了 AI 也许做得出来，「但我们不知道该做哪一个、是哪一类点子」[360s–480s]。也就是说，社区不只是产能，更是点子的来源。

从用途看，多数用例仍围绕 web data，它的角色是工作流的「输入」：做营销外联自动化、搭销售线索生成的流水线，都需要数据。但 Jan 承认，「这些工作流有很多仍然跑在 Apify 之外」。他们现在想留住更多，理由是 Apify「恰好也是跑工作流的好地方」——基础设施已经建了十年，「相当稳健」；方向是从 web data 扩到自动化和 agent。他的判断是一句反问：「市场模式对 web data 行得通，为什么对相邻的领域不行？」[360s–480s]

再往外一步是数据集。Jan 认为，在 AI 能相当轻松地生成任何软件的年纪，「价值越来越落在数据集上」：做一个数据集，然后卖访问权。市面上已经有很多 data-as-a-service 公司，Apify 能帮上的是分发——它们把 API 发布到 Apify，就多了一条触达各类用例的分发渠道。他称「看到整个行业在往这个方向走」，很多竞争对手都在提供这类数据集，「几乎每周都有新东西」[360s–600s]。

## Agent 在买吗：x402 与 MPP 的真实体量

主持人把话题引向 AI engineering 对生意的影响，并抛出一个假设：「你的大多数客户现在大概是 agent 了吧？」Jan 的回答是「还是有人的，只不过他们是通过 agent 使用 API」[480s–600s]。这个纠正很关键：付款的仍是人，agent 只是执行者。

他是 agentic payments 的早期拥护者。他说去年在 AIE 第一次讲这个话题；对话里提到，agentic commerce 专场是今年才有的，而 Jan 说即便在去年，他大概也是 AI World Fair 上「唯一一个讲 agentic payments 的人」。Jan 直言「我其实希望它发展得更快。现在交易量还没上来」。现状是：人们用 agent 替自己办事，但交出去的是固定的 API key，把 agent 限定在一组固定的服务上，「而不是给它信用卡让它去买东西」。他认为这会改变——「有两三个 unlock 会发生」，之后 agentic 经济会真正启动，agent 将自己做大部分交易，「很快」[480s–600s]。至于具体是哪几个 unlock，这里没有展开，答案留在了节目末尾。

主持人追问：是不是都走 x402？Jan 给出的两个数字都极小。x402 目前「全球月交易量大约一百五十万美元，放到全球来看什么都不是」；MPP——他称是「Stripe 和 Tempo 的开放协议」——「只有一千五百美元」。他的结论：「基本不存在，真的只是原型阶段。」[480s–600s]

主持人由此产生一个误解，以为用户是每次刷卡、被扣三十美分的手续费。Jan 连连否认：「不不不，他们就是订阅。」账单按月汇总：填信用卡，订比如每月二十美元的套餐。他听到越来越多的情形是，用户只来一次界面拿 API key，粘进 Claude，「然后就再也不见我们了」[480s–720s]。

主持人问：这对你们不是好事吗？Jan 没有正面回答好坏，而是把 MCP 定义为「很好的分发渠道」，并把公司目标说成一句话：让 Apify 成为「你能插进 Claude、ChatGPT 这些工具里的最可用的 MCP connector」，让人从网上拿到的价值远超现在 [600s–720s]。在支付协议上，他说就在「前一天」（口播里先说昨天、随即改口）宣布了支持 MPP，与 Stripe 合作；姿态是「我们准备好了，等它起飞，我相信会的」[600s–720s]。

为了让理解对齐，主持人复述了一遍：现状是有人填信用卡、订一套订阅、拿一个 API key，按量付费或月底出一张账单，「大概就这些」；Jan 确认「正是」。主持人再复述愿景：agent 有自己的钱包，里面有预充的额度，由它决定怎么花，并用「哪个协议赢了就用哪个」的方式自己去协商支付。Jan 说「完全对」，理由是任务长度：「如果我们想让 agent 完成更长、更复杂的任务，总有一天我们得给它们钱和某种经济自主权。这世上没有钱也能做的事，就那么多。」他也想过反面——也许有足够多的 API key 就够了？但话没说完就转了向：「如果你能拿到一万个呢……」[600s–720s]

主持人替他把这句补完：做那个「解锁所有其他 API key 的 API key」，对你的生意是有利的。Jan 接受这个说法，并把它写成一句口号：「一个 API key，十万个服务。」[720s–840s]

## 可变计费为什么难接 agentic payments

主持人的问题很直接：「你为什么这么在意 agentic commerce？我不理解。」Jan 的回答是提前量：等它起飞时——「我相信会的」——「我们要已经就位」[720s–840s]。

难易取决于计费形态。Jan 解释：「如果你卖的是一个简单的 API，每次调用收固定的费用，加上 agentic payments 相对容易。」但 Apify 的工具是「可变计费」，而且是开放式的，「事先不知道」：有的按事件收费，有的只按算力收费。把「我们的商业模式、我们给这些工具付费的方式」对进 agentic payment 标准，「不是一件简单的事」；他还加了一句自评：「我敢说我们还没完全做到。」[720s–840s]

所以这件事对 Apify 来说不是顺手加个功能，而是「更偏战略性的押注」：趁早支持，等市场真的起来时，「我们已经准备好，不用再花半年去重建计费系统」。他也承认有工程师式的乐趣——「当然，做点新东西也挺酷的」[720s–840s]。

## 自己写的计费系统，与每天一千张发票的上限

主持人说，每次有人聊到计费系统他都会问一句：是自家的，还是用 Metronome、Amberflow 这些？Jan 的回答先给了时间尺度：Apify 已经做了十年，「早于所有这些公司」[720s–840s]。

演进路径有三段。最早用 PayPal 旗下的 Braintree 做计费——对话里顺带点了一句，那是「Bryan Johnson 的那个」——但在他的描述里，对方「没怎么往里投入」。后来支付环节换到了 Stripe，可当时 Stripe Billing「还非常基础，只有私有测试版」，支撑不了他们需要的全部用例。于是出现了一个原则性的选择：是改自己的计费模式去迁就计费系统，还是反过来？他们的结论是「我们真的不想为了匹配计费系统去改计费模式、改商业模式」[720s–840s]。

结果是自己写。「我们也许是天真了点，」Jan 说，「计费系统实际上是我建的。」他至今「还会做那个时期的噩梦，但它能用」，支撑住了他们想要的用例。现在内部讨论要不要迁移，结论是「它能用，就别碰它」[720s–960s]。

主持人点出原因：计费是「最黏的系统」，一坏就丢钱；Jan 补上另一半，「或者客户不高兴」。主持人提到自己做过的 Metronome：大家对计费系统都格外谨慎，因为「这是你赚钱的方式」，但出人意料的是「没有工程师想做这个」。Jan 表示理解——它无聊，没人喜欢，可它极其关键，「一出问题就是你的错」[840s–960s]。

他讲了一个具体的事故。今年早些时候，计费系统突然开不出发票：日发票号末尾的「可变部分」只分了三位数，所以每天最多支持一千张。那是多年前定的上限，当时想的是「绝不可能达到这个数」，而现在到了。Jan 把它叫作「一个不错的 bug」——已修复，现在每天能开一万张 [840s–960s]。

## 「工具界的 OpenRouter」：软件成本趋零之后，护城河是什么

主持人把话题拉回「API key 生意」，提到今年的另一条主线是 router。他的概括是：「你差不多是除 LLM 之外所有东西的 router。」Jan 接受这个类比的收窄版本：「有点像工具界的 OpenRouter。」主持人的回应是「这是个不错的想象方式」[840s–960s]。

那为什么不做 LLM router？Jan 说这是个好问题，答案并不宏大：公司做了一段时间、上面跑着不小的业务之后，「这就是创新者的窘境」——很难突然去开始一件全新的事，「你得真的分出一个新团队去做那些东西」。他举了同类的放弃：他们有算力基础设施，跑过的工作负载比一些知名的 sandbox 公司还多，「也许我们本该进 sandbox 业务」，但没有。随后的一句点评是「正常的答案就是专注」[840s–1080s]。

接着主持人解释为什么在他看来 OpenRouter 是例外。这类市场的要义，是「成为第一个能吃下整个市场的主导者」，就像 Airbnb 之于短租；OpenRouter 对推理做到了这一点。现在你买了一个数据中心、或者两百台 Mac mini，想卖算力，去哪里卖？「你可以把推理放到 OpenRouter 上卖。」开发者接入 OpenRouter，是因为那是默认选项，「所有模型都在那里」。于是「供给越多，需求越多」，飞轮转了起来。主持人由此解释 Stripe 为什么愿意付高溢价：「因为它是你无法生成、无法凭空创造出来的东西。」[960s–1080s]

Jan 表示「完全同意」，并把这变成 Apify 的押注：做「最大的 AI 工具市场」，一个「你无法随手替代或生成出来的东西」。他接着提了一个更一般的问题：在写软件的成本趋近于零的年代，「护城河在哪？」他的答案：「我认为网络是一个。比如分发，或者物理世界里的算力之类的东西。对我们来说，是网络。」[960s–1080s]

## 「系统已经保护不了了」：一场还在进行中的安全事件

主持人问他最挂心的 AI 主题是什么。Jan 只说了一个词：「安全。」并加了一句「对所有人都是」。随后他披露了一个正在发生的事：两天前公司出了 incident，「还在进行中」，Twitter 上已经有了 [960s–1080s]。

他的判断比事件本身更值得记：「我现在相信，系统整体上已经不可能被保护住了。」依据是大型漏洞「几乎每天都有一个被公布」，所以「真的不可能保护住每一个系统」。他把问题往上推了一层——「我们得重新思考整个技术栈」：想把一台服务器放到线上，「有没有办法保护它？」[1080s–1200s]

主持人问是否做过安全审计。Jan 说当然有渗透测试，也有 SOC 2 认证，「但是」——大平台的攻击面太大：只要拿到几百名员工里「某一个人的电脑」的权限，「突然之间就能从一个系统进到另一个系统」。他说团队正在昼夜处理，相信已经堵住了所有入口，并且在改造基础设施的很大一部分，「确保这不再发生」；他也直说，「这很不幸，很糟」[1080s–1200s]。

关于处置方式，主持人问有没有最佳实践，比如立即披露。Jan 的回答是透明：一知道就联系客户，每有新进展就告诉他们「哪一类数据可能被暴露」。目前看影响有限，但调查仍在进行 [1080s–1200s]。

主持人补了一个同期案例：Fireworks 那一起，「基本上是攻陷了 Notion」，Notion 对他们很不满。Jan 说「我们收到了 Notion 发来的那么多邮件」，并且觉得口径有些混乱——Notion 说只影响到 1.5% 的客户，他却收到了四封邮件。他的收束是：「这就是新的现实。现在侵入系统的成本太低了。」[1080s–1320s]

## 2027 年的押注：agent 体验，以及「软件做出来之后呢」

主持人问 Apify 接下来押什么，是不是继续做集成、继续打磨 agent 体验。Jan 说是，而且这已经是进行时：他们做「AX」（agent 体验）「大概两年了」，并且「奏效了」。做法可以归成三条：所有要做的事都能通过 MCP 以纯文本访问，「不带废话」；配合技能与集成，出现在所有可能的 connector 里；与不同平台建立集成合作，最近上线了与 Lovable 的集成 [1200s–1320s]。

目标是「无处不在」——让外部平台的用户能顺手把 Apify 插进自己的工作流，这「给整个生态增加价值」。对创作者的意义是即时性：「每当你是创作者、在 Apify 上发布新工具，你可以确定它马上到处都可用。」Jan 把这归结为他们在替创作者做软件分发，并给出一个判断：现在软件被大量生产出来，「分发正在成为真正的瓶颈」——「你做了个 app，然后呢？如果你想触达任何受众，你拿它怎么办？」[1200s–1320s]

另一侧是扩需求。他们在做大量营销，话术很朴素：「把 Apify 插进 Claude，你就知道了」，开箱即用，「能做到你以前做不到的事」。说到底还是双边市场那件事：扩供给，扩需求 [1200s–1320s]。

## 收尾：更小的会，与「有个勾选框」的那天

聊回这届 AIE 本身。Jan 说很好，而且他更喜欢小规模的形式：五千人的大会「几乎见不到什么人」，换一场要花一个小时。World's Fair 他还会来，但他喜欢「你不得不去见人」的小会 [1320s–1440s]。主持人回应说 World's Fair 在调整，想法是「保持大、但保持亲密」，这需要围绕它去设计体验；今年是第一次在 Moscone 办，「现在我们了解了 Moscone 的空间，会用得更好」。他的自我调侃是：第一年交学费，而「我的开发周期是一年」[1320s–1440s]。

随后是一小段闲谈：Jan 说已经在看伦敦场的安排，主持人则提到欧洲那场的场地旁边就是 Pokemon World Congress，可以「换宝可梦卡」，有不少周边合作的机会 [1320s–1440s]。

收尾处，主持人给了两点判断。第一，世界和 agent 确实需要这样一层集成，而 ChatGPT 插件商店「并没有真正做到」，这需要大量调优和「谨慎的变现」。第二，他也在等 agent-to-commerce 这件事发生——「作为一个金融出身的人，我喜欢看到这类事情发生」——「只是不知道触发点是什么」。Jan 的回答是「跟你一样」，然后给出了留到片尾的那个答案：「当 Claude 或 ChatGPT 原生支持它的时候，有一个勾选框。」[1320s–1440s] 片尾几句归属不清的对话里，有讲者补了一个量级，「每轮对话五美元」；也有人指出 ChatGPT 有钱包、Grok 也有钱包，「只是没被用起来」，在 Grok 上基本只是用来发创作者奖励 [1440s–1453s]。一句「我们拭目以待」，成了这期对 agentic payments 最诚实的注脚。

## 行业机制与启发

**链条一：双边工具市场的闸门在需求，不在产能**

- 变化/信号：嘉宾称 Apify 每月付给创作者约两百万美元、为去年的四倍，不少创作者以此为主要收入，有人围绕 Actor 搭起一天出货的「软件工厂」[240s–360s]。
- 直接原因：冷启动跨过之后，AI 把单个工具的制作成本压得很低，谁来做、做什么，只取决于能不能找到用户 [240s–360s]，[360s–480s]。
- 谁获得/失去：长尾创作者获得过去不存在的收入（二十个客户、每个几百美元即可成立 [360s–480s]）；平台获得它「自己做不过来」的十万个工具；单纯写代码的溢价被削平。
- 二阶影响：价值移向分发与数据——嘉宾称「分发正在成为真正的瓶颈」[1200s–1320s]，数据集成了新的可售资产 [360s–600s]。
- 未来观察指标：创作者分成的增速是否持续快于平台收入增速；长尾工具数量；运营上限（发票系统从每天一千张到一万张 [840s–960s]）是否继续被撞上。
- 对读者的启发：做 agent 工具先回答「分发在哪」，再回答「怎么做」；小众需求只要有二十个付费客户就值得维护。

**链条二：支付协议的接入是一份保险，不是一次押注**

- 变化/信号：嘉宾称 x402 全球月交易量约一百五十万美元、MPP 约一千五百美元，「真的只是原型阶段」[480s–600s]。
- 直接原因：付款方仍是人——订套餐、拿 API key，agent 只是被限定了服务范围的执行者 [480s–720s]。
- 谁获得/失去：固定按次计费的 API 接入成本低，先发优势也小；按事件、按算力开放式计费的平台接入「不是一件简单的事」，提前做等于买下「不用再花半年重建计费系统」的保险 [720s–840s]；等待者把改造留到了需求最旺的时候。
- 二阶影响：协议体量小，平台的支持眼下更多是学习成本；一旦 Claude 或 ChatGPT 原生提供钱包与额度开关 [1320s–1453s]，计费越复杂的供给方越容易卡住。
- 未来观察指标：x402、MPP 的月交易量；主流助手是否出现钱包或额度「勾选框」；工具市场是否把新协议从「支持」改为默认结算方式。
- 对读者的启发：对接成本越高的系统越应早做，但预算别押在单一协议上；嘉宾说不出触发时间，只说得出触发形态。

**链条三：软件成本趋零，护城河迁到网络**

- 变化/信号：主持人以 OpenRouter 的飞轮解释 Stripe 的收购溢价——成为默认选项后供给越多需求越多，因为「它是你无法生成的东西」[960s–1080s]。
- 直接原因：代码可以生成，供给方与需求方两端的关系网络不能（推断，呼应嘉宾所说的「网络」[960s–1080s]）。
- 谁获得/失去：拥有网络的平台获得溢价；没能转身的在位者受「创新者的窘境」约束——Jan 承认 Apify 本可做 sandbox 业务却没有 [840s–1080s]。
- 二阶影响：竞争重心从功能转向「一处发布、到处可用」的分发广度 [1200s–1320s]；数据集这类不可生成的资产被重新定价 [360s–600s]。
- 未来观察指标：新工具发布后多久能被主流助手直接调用；平台集成合作的数量（如与 Lovable 的集成 [1200s–1320s]）。
- 对读者的启发：问自己「我拥有什么无法被生成的东西」；如果答案只是代码，护城河已经不在那里。

**链条四：入侵成本下降，安全从防线变成披露能力**

- 变化/信号：嘉宾披露两天前的一次安全事件仍在调查，并判断系统「已经不可能被保护住了」[960s–1200s]；同期还有 Fireworks 与 Notion 的事件 [1080s–1320s]。
- 直接原因：大平台攻击面大，拿到一名员工的电脑就能横向移动；大型漏洞几乎每天公布一个 [1080s–1200s]。
- 谁获得/失去：渗透测试与 SOC 2 不再等于安全；及时透明的披露成了信任的差异化来源；口径不一致的一方会被用户质疑 [1080s–1320s]。
- 二阶影响：承载大量 agent 与 API key 的平台成为高价值目标，重做技术栈的投入上升（推断）。
- 未来观察指标：公开事件的频率与披露时延；平台是否公布影响范围与整改动作。
- 对读者的启发：把事件响应当常规能力来建；给 agent 发 API key 时，默认它有一天会泄露。

这些链条指向同一个问题：agent 经济的第一批单子，很可能不是 agent 替人买鞋，而是人替 agent 买单——买的是 API key 背后的工具调用 [0s–120s]，[480s–720s]。在这个阶段，赢家未必是最看好支付协议的人，而是把接协议的成本提前摊掉、同时把分发网络做厚的人。

我应如何观察：少看协议口号，多看三个可数的信号——新协议的月交易量、主流助手里有没有钱包开关、工具平台付给创作者的钱是否还在翻倍。前两个动了，agentic 经济才算真的开始；在此之前，它仍是一个「准备好了，等它起飞」的故事 [600s–720s]。

## 参考来源

- 节目：Latent Space – The AI Engineer Podcast，「⚡️ The State of Agentic Commerce — Jan Čurn, CEO of Apify」，2026-12-08 发布，时长 24 分 13 秒。视频：https://www.youtube.com/watch?v=RgKcyG61-3Y
- 节目页称：Apify 在 10 月向开发者支付逾 200 万美元，是一年前的四倍；人们买到的常常是只做一件事的小软件，比如从 Luma 抓取活动列表。节目页给出的讨论线索是：谁来做这些工具、如何拿到钱、当客户是 AI agent 时什么变了。节目页称录制于 AI Engineer CODE 现场。
- 站内延伸（agentic commerce 与钱包之争，可与本期「agent 仍用人的 API key」对照）：https://inkeast.github.io/MessageDaily/posts/2026-10-18-a16z-vgs-agentic-commerce-wallet-wars/
- 站内延伸（Agent 支付的信任基础设施，含 x402 与 Agentic Commerce Protocol）：https://inkeast.github.io/MessageDaily/posts/2026-09-18-agent-payment-trust-infra/
- 站内延伸（同频道 Latent Space，MCP 与为 agent 而设计的产品）：https://inkeast.github.io/MessageDaily/posts/2026-11-14-latent-space-zeno-rocha-resend-agents/
- 站内延伸（OpenRouter 的早期故事，可与「Apify 是工具界的 OpenRouter」的类比对照）：https://inkeast.github.io/MessageDaily/posts/2026-11-10-guigu101-hf0-openrouter-early-days/
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

| 原文 | 校正 | 依据 |
|---|---|---|
| Jan Kern | Jan Čurn | 据节目页简介核实（Apify 联合创始人兼 CEO） |
| Hey everyone, Swix here | Hey everyone, swyx here | 据节目页简介核实（主持人 ID 为 swyx） |
| Jira bylassian | Jira by Atlassian | 据简介推断：赞助方为 Jira by Atlassian |
| Thanks to Jira and Elastian for sponsoring | Thanks to Jira and Atlassian for sponsoring | 据简介推断：赞助方为 Jira by Atlassian |
| I used to work on was Temporo | I used to work on was Metronome | 据语境推断：计费公司 Metronome，同段前文主持人已说出 Metronome |
| first one at Mosconi | first one at Moscone | 据上下文推断：旧金山 Moscone Center，AI Engineer World's Fair 场地 |
| know the Mosconi space | know the Moscone space | 据上下文推断：同上 |
| Not LMS | Not LLMs | 据语境推断：上下文在谈 LLM router |
| so easy to just add LMS | so easy to just add LLMs | 据语境推断：同上 |
| go into the LM router business | go into the LLM router business | 据语境推断：同上 |
| all the modes are there | all the models are there | 据语境推断：指 OpenRouter 上的全部模型 |
| routers, open router, and oh yeah, things | routers, OpenRouter, and oh yeah, things | 仅校正产品名，其余保留原话 |
| Brian Johnson's thing | Bryan Johnson's thing | Braintree 创始人 Bryan Johnson |
| sales regeneration pipeline | sales lead generation pipeline | 据语境推断：销售线索生成流水线 |
| copy paste it into their cloud | copy paste it into their Claude | 据语境推断：同段反复提到 Claude、ChatGPT |
| plug Apify to your cloud | plug Apify to your Claude | 据语境推断：同上 |
| talking about agency commerce aside | talking about agentic commerce aside | 据语境推断 |
| hit this like draw wheel | hit this like flywheel | 据语境推断：供给越多需求越多的飞轮 |
| what are the modes behind | what are the moats behind | 据语境推断为 moats（护城河）；句尾 behind 疑为口语冗余，无法核实 |
| It's an innovator dilemma | It's an innovator's dilemma | 通行说法「创新者的窘境」 |
| retting the whole stack | rethinking the whole stack | 据语境推断：重做整个技术栈 |
| one right now with fireworks as well | one right now with Fireworks as well | 据上下文推断为公司名，仅改首字母大写；具体公司无法核实 |
| our AX | our AX（agent experience） | 据语境推断：后文一直在谈 agent 体验 |
| X four two | x402（保留） | 口播拼写，即支付协议 x402，为转写原样 |
| MPP（Machine Payments Protocol） | MPP（保留） | 据视频章节标题展开全称，转写原样保留 |
| the first AI World Fair / at AI World Fair | （保留） | 转写疑似 the AIE World's Fair，无法核实，保留原文 |
| I think like a last year at AI, first first talk about it | （保留） | 口语不完整，疑似 last year at AIE，无法核实，保留原文 |
| they just give them list to like a fixed set of services | （保留） | 转写疑似 give them literally a fixed set of services，无法核实，保留原文 |
| our customer tried to be transparent | （保留） | 转写疑似 of course we tried to be transparent，无法核实，保留原文 |
| Have agent tech skills integrations like to be in all the possible connectors | （保留） | 转写疑似 have agents access skills, integrations...，无法核实，保留原文 |
| I'm changing the World's Fair | （保留） | 转写疑似 I'm running the World's Fair，无法核实，保留原文 |
| Thanks a lot for having Gaza | （保留） | 转写疑似 for having us / for having me，无法核实，保留原文 |
| Pokemon World Congress | （保留） | 转写疑似专有活动名，无法核实，保留原文 |
| the London event | （保留） | 指欧洲/伦敦场次，节目内未展开，保留原文 |

## 转写原文（修正版）

[0s - 120s]

It's like we're paying now, let's say, like two million dollars per month to our creators. It's like four times as much as last year. Yeah, one time one API, you get a hundred thousands of services. Because, like, if if we want agents to to complete ever longer jobs and more complicated ones, at some point we'll have to give them money and some like economic autonomy. Hey everyone, swyx here. I've been having this debate on Twitter recently about whether or not agentic payments are actually going to be a thing. I think it's one of the most divisive bets you can ever make going into twenty twenty seven and twenty eight. Alfred Lin from Sequoia recently made the point that everybody dunking on Black Friday agentic commerce numbers is forgetting how reluctant we were to put our credit cards on the internet in the first place. And obviously, he would be the guy to know all about that. And you should take that warning seriously when it comes from Alfred Lin. But I think we might be looking in the wrong place. What if the first thing your agent buys isn't a pair of shoes? What if it's an API call? Today, we're continuing the AIE coverage with Jan Čurn, cofounder and CEO of Apify, who's spoken at AIE a number of times. His company is doing enormously well, surprisingly well, providing basically these kinds of services for agents. They provide about a hundred thousand tools with a single API key. And in the wake of the OpenRouter acquisition by Stripe this year, everyone's kind of looking for the OpenRouter of tools, and Apify is definitely one of the people in that category. So in this discussion, we get into the economics of building tools for agents, whether we actually need new payment rails, and what happens when you give an agent its own wallet. And of course, once you give your agents more autonomy, you also want to give them more context. And that brings us to today's sponsor, Jira by Atlassian. They're here to help you manage your agent swarm but keep the receipts. Every decision, every session, every PR visible in one place. Shared context for teams and agents. Learn more at Jira dev. Thanks to Jira and Atlassian for sponsoring this episode, and let's get into it. So we're here at AIE. Welcome back with Jan. Hey, it's great to be here again. Yeah. So I remember you were the first ever speaker accepted to our MCP track. You applied using MCP.

【译】我们现在每月大概要付给创作者两百万美元，是去年的四倍。是啊，一个 API（一次接入），就能拿到十万个服务。因为如果我们想让 agent 去完成越来越长、越来越复杂的任务，到某个时候我们就必须给它们钱，给它们某种经济上的自主权。大家好，我是 swyx。我最近一直在 Twitter 上辩论一个问题：agent 自主付款到底会不会真的成气候。我觉得这是迈向 2027、2028 年时你能下的最具争议的赌注之一。红杉资本（Sequoia）的 Alfred Lin 最近指出，所有嘲笑黑色星期五 agentic 商务数据的人，都忘了我们当初是多么不情愿把信用卡放到互联网上。显然，他是最有资格谈论这一点的人。而当这话出自 Alfred Lin 之口时，你确实应该认真对待这个警告。但我觉得我们可能看错了地方。如果你的 agent 买的第一样东西不是一双鞋呢？如果是一次 API 调用呢？今天我们继续 AIE 大会的报道，嘉宾是 Apify 的联合创始人兼 CEO Jan Čurn，他已经在 AIE 上讲过好几次了。他的公司发展得非常好，好得令人意外，基本上就是在为 agent 提供这类服务。他们用一个 API key 提供大约十万个工具。而在今年 Stripe 收购 OpenRouter 之后，大家都在寻找"工具界的 OpenRouter"，Apify 绝对是这个行列里的一员。所以在这场讨论里，我们聊到了为 agent 构建工具的经济学、我们是否真的需要新的支付轨道，以及当你给 agent 一个自己的钱包之后会发生什么。当然，一旦你给了 agent 更多自主权，你也会想给它们更多上下文。这就引出了今天的赞助商 Jira by Atlassian。他们是来帮你管理 agent 集群、同时留好凭据的。每一个决策、每一个会话、每一个 PR 都在一处可见。给团队和 agent 的共享上下文。了解更多请访问 Jira dev。感谢 Jira 和 Atlassian 赞助本期节目，我们开始吧。我们现在就在 AIE 现场。欢迎 Jan 再次回来。嘿，很高兴又来到这里。是啊。我记得你是我们 MCP 赛道第一位被录取的讲者，而且你是用 MCP 申请的。

[120s - 240s]

Yeah, that's right. I remember that one. It was it was fun. It was just like kind of a gimmick. Obviously, you know, people can just apply to a normal website or using an API CLI. Let's explain Apify, and you guys have some interesting or good milestones to report. So just like introduce the audience a little. Yeah, absolutely. Yeah, so actually the first AI World Fair with MCP. This was the time when MCP was in the hype, right? So it made all sense, you know, to to attract there about it. Yeah. So Apify, we're we're building a marketplace of tools for AI, like simply put. So there's like about a hundred thousand hundred thousand of tools. We call them actors on our on our marketplace for all kinds of use cases. You know, mainly it's around web data. You know, so you get data from social media sites, e-commerce, hospitality, travel, search engines, and so on. But increasingly, we also bring like for like automation tools or or agents as well, and so on. And the vast majority of these tools of these actors are built by a community. Like there's like five thousand developers all around the world, and actually they're making like ever more money on it. You know, so it's like a two-sided marketplace. We have supply of these tools from our creators and demand, you know, from I think we have maybe like hundred thousand customers around the world now. And yeah, I mean the business has been doing pretty well. The demand for web data and tools is growing. More and more agents are buying, right? So so we're like at almost like hundred million ARR now. I think we're like at eighty, but we're getting there pretty quickly, you know. So it's growing like three times year over year, you know. Yeah. So we can't complain, you know. Yeah, yeah. I think one of the interesting things. So I used to work at the integrations business myself, Airbyte. I don't know if you. Oh yeah, of course. Yeah, I know them. Yeah. And I think there's just a lot of difficulty with maintaining the two-sided marketplace nature because people you rely on contributors, but then sometimes they don't have quality integrations, and then you also need to maintain the first-party ones that you do. It's a whole slog. What is the biggest problem?

【译】是啊，没错。我记得那次。挺有意思的，其实就是个噱头。显然，大家完全可以对着普通网页申请，或者用 API CLI。来介绍一下 Apify 吧，你们有一些有意思的、或者说不错的里程碑可以讲讲。先跟听众简单介绍一下。好的，当然可以。其实那算是在第一个用 MCP 的 AI World Fair（转写原样，疑为 AIE World's Fair）上。那时候 MCP 正火，对吧？所以借它来吸引关注完全说得通。是啊。简单说，Apify 做的是一个面向 AI 的工具市场。上面大约有十万个——十万个工具，在我们的市场上我们管它们叫 Actor（工具），覆盖各种各样的用例。主要还是围绕网络数据，比如从社交媒体网站、电商、酒店、旅游、搜索引擎等等获取数据。但越来越多的，我们也在引入自动化工具或者 agent 之类的。而这些工具——这些 Actor——绝大多数是由社区构建的。全世界大概有五千名开发者，而且他们靠这个赚的钱越来越多。所以这是一个双边市场：供给侧是创作者提供这些工具，需求侧——我想我们现在全世界大概有十万客户。业务一直做得挺不错。对网络数据和工具的需求在增长，越来越多的 agent 在购买，对吧？所以我们现在的年度经常性收入（ARR）已经接近一亿美元了。我想大概在八千万的量级，但增长得很快。同比增长大约三倍。所以我们没什么可抱怨的。是啊。我觉得有意思的一点是——我自己以前就做过集成这门生意，Airbyte。不知道你……哦，当然，我知道他们。是啊。我觉得维护双边市场这个属性本身就有很多难处，因为你要靠贡献者，但有时候他们做出的集成质量不行，同时你还得维护自己做的第一方集成。整个就是苦差事。对你来说最大的问题是什么？

[240s - 360s]

For you, what you know? Yeah, I mean, two-sided marketplaces are are challenging, right? Like like when you start, there is no supply. There's no supply. There's no demand, and there's there's no demand. There's no supply. So it's kind of like chicken and egg problem of marketplaces, the the the cold start problem. But once you get over that, yeah, I think like our current like main constraint is the demand. Like this is I think the side where you know we try to grow more. You know, because if there's demand, like it's relatively easy to to find find people who want to like build and publish tools and make money on it, right? Because like we're paying now, let's say like two million dollars per month to our creators. It's like four times as much as last year, so it's it's working, you know. And for for a lot of our creators, Apify became their primary source of income, you know. So it's like makes us incredibly proud, you know, that we can support you know like people around the world. And so they are like these creators. They are always looking for new ideas. You know, they are super like invested into into Apify and and the marketplace. So if we can like you know find users for for for anything they can build, they they will be happy to build it. You know, and now with AI, it's increasingly like simple to build new things, right? You know, like yeah, we have like some of our creators have like built like software factories around like their actors. You know, so they just like sort of like you just need an idea and send it out, and and it's it's done in one day. You know, so yeah. What are your most popular connectors? Like maybe most popular and then most important categories. So we started as a company in the web data space. So so still web scraping, yeah, web scraping. So like still web scraping would be would be like the dominant dominant driver. So if you think about what are the most popular websites in the world, you know, so this would this would be kind of the most popular targets, you know, obviously because this data is valuable, you know. So speaking about you know social media, the the main ones, you know, video channels, video sites, maps, search engines, you know, all these. But we also have like like there's like

【译】对你来说，是什么呢？是啊，双边市场确实难做。刚起步的时候，没有供给。没有供给，就没有需求；没有需求，就没有供给。这就是市场的鸡生蛋问题，也就是冷启动问题。不过一旦熬过这一关，我想我们目前的主要制约因素是需求。这是我们需要着力去增长的一侧。因为只要有需求，找到愿意构建、发布工具并靠它赚钱的人相对容易，对吧？因为我们现在每月付给创作者大约两百万美元，是去年的四倍，所以这套模式是行得通的。而且对很多创作者来说，Apify 已经成了他们的主要收入来源。能支持世界各地的人，这让我们无比自豪。这些创作者总是在寻找新点子，他们对 Apify 和这个市场的投入程度非常高。所以只要我们能给他们能构建的任何东西找到用户，他们就很乐意去做。而且现在有了 AI，构建新东西越来越简单了，对吧？我们有些创作者已经在他们的 Actor 周围建起了"软件工厂"。基本上你只需要一个点子，把它发出去，一天之内就做完了。是这样。你们最受欢迎的连接器有哪些？可以说说最受欢迎的，然后再说最重要的类别。我们公司是从网络数据领域起步的。所以还是网页抓取，没错，网页抓取。网页抓取仍然是占主导地位的驱动因素。你想想全世界最受欢迎的网站是哪些，这些基本上就是最受欢迎的目标，显然是因为这些数据有价值。比如说社交媒体里的主流平台、视频频道、视频网站、地图、搜索引擎等等，所有这些。但我们也有——

[360s - 480s]

Long tail of of these small small use cases, you know, like some obscure websites or data sources, you know, maybe in Asia you wouldn't even know about, right? And and even if it can find like maybe like twenty customers who are paying you know a few hundred dollars for that, you know, it's it becomes like meaningful you know income for the person who's like built built this you know connector and maintaining it, you know. So so I think that's like one of our things is like we have really the long tail, you know. There's like more than hundred thousand of these tools, and we just simply couldn't do it ourselves. Like there is no way in the world, like you know how we could you know build so many tools and maintain them. I mean, now with AI we could, but we wouldn't we wouldn't know which one what what kind of ideas, you know. And so we started in web data. So most of most of the use cases would be still around web data, sort of which is like sort of like input into your workflows. You know, you when you're building building you know your automating your marketing outreach, for example, or you know your sales lead generation pipeline and so on. You need like data as an input, but a lot of these workflows are still running outside of Apify. And what we're now trying to to do is like to capture more of these because well, Apify turns out to be you know pretty good place to run your workflows too. You know, so we have been building our infrastructure for past ten years. You know, it's pretty robust. You know, and so we were trying to bring more and more automation use cases as well. You know, so kind of like to grow beyond web data to more like automation agents and so on. And we believe like the marketplace model can work well for for web data. Why couldn't it work for for other you know adjacent areas? So for example, interesting one, I think now in the age of like you know AI code generation and like AI being able to generate any software like fairly easily, I think the value is increasingly more in the the data sets, right? So so you build a data set something, and then you just sell access to it. There's like a lot of data as a service companies out there, and we can really help them with distribution. So basically, they can just you know publish their API you know on Apify.

【译】……长尾，各种小众用例，比如一些冷门网站或数据源，有些可能是亚洲那边你根本不会听说过的，对吧？哪怕它只能找到大概二十个愿意为此付几百美元的客户，对那个构建并维护这个连接器的人来说，也算是一笔可观的收入。所以这是我们的一大特点：我们真正拥有长尾。这类工具超过十万个，我们自己根本做不过来。这世界上绝无可能由我们自己构建并维护这么多工具。现在有了 AI 或许可以，但我们不知道该做哪些、什么样的点子。我们是从网络数据起步的，所以大多数用例仍然围绕网络数据，也就是作为你工作流的输入。比如当你在做营销外联自动化，或者销售线索生成流水线之类的东西时，你需要数据作为输入，但这些工作流很多仍然是在 Apify 之外运行的。我们现在想做的，就是把更多这类工作流承接过来，因为事实证明 Apify 也是运行工作流的绝佳场所。我们的基础设施已经建了十年，相当稳健。所以我们一直在引入越来越多的自动化用例，算是从网络数据扩展到自动化、agent 等等领域。我们相信市场模式在网络数据上行得通，那为什么不能推广到其他相邻领域呢？举个例子，很有意思：在 AI 代码生成、AI 能相当轻松地生成任何软件的时代，我认为价值越来越集中在数据集上。你构建一个数据集之类的东西，然后直接出售访问权限。外面有很多数据即服务公司，我们真的能在分发上帮到他们。基本上，他们可以直接把 API 发布到 Apify 上。

[480s - 600s]

And get a new distribution channel for their for their data, you know, for you know all kinds of use cases. And we we kind of see the industry moving this way, you know, like a lot of our competitors are offering this kind of datasets now, you know, pretty much every week there is some something new. So it's an exciting area. Yeah, it is. It is. And I, you know, you mentioned the AI, the age of AI. How has AI engineering affected the business? You know, because I guess your most of your customers are agents now. Is that true? Well, there are still people, but they use API through their agents. You know, we were like big fans of the agentic payments. You know, I think like a last year at AI, first first talk about it. You know, we we had an agentic commerce track. Oh yeah, that was this year. But like even like last year, I think I I was the only one to at AI World Fair to speak about agentic payments. And I actually hope like it will develop faster. Still, the volume is not there. You know, I think people are still like people are using like you know agents to to get things done on their behalf, but still like with fixed API keys, they just give them list to like a fixed set of services rather than giving them credit card and they go and buy something. But I think it's going to change. I think there are like like two or three unlocks that that are going to happen, and I think the like agentic economy will really start, and the agents will do most of the transactions themselves. Really soon. Is it all on X four two, or is that like? I think X four two is just like now the the global monthly volume is like one point five million dollars, which is like globally like nothing, nothing. And MPP, I think it's it's also like you know like the open protocol from from Stripe and Tempo. I think they have like fifteen hundred dollars only. You know, so what? It's it's basically non-existent. It's really just a prototype state. Okay, so okay, okay, so so people just buy with credit card and pluck a some just and they have thirty cents charge every time. Oh no, no, no! They just like subscribe, you know. So they so we aggregate the billing monthly, right? I so so they just.

【译】并为他们的数据获得一个新的分发渠道，覆盖各种各样的用例。我们也看到整个行业在往这个方向走，我们的很多竞争对手现在都在提供这类数据集，几乎每周都有新东西出现。所以这是个令人兴奋的领域。是啊，确实。你提到了 AI、AI 时代。AI 工程对业务有什么影响？因为我猜你现在大多数客户都是 agent 了，是这样吗？也还有真人，不过他们是让 agent 通过 API 来使用。我们是 agent 自主付款的铁杆粉丝。我想去年在 AI 大会上，就有了关于它的第一场演讲。我们还有一个 agentic 商务赛道。——哦对，那是今年。——但即使去年，我想我也是 AI World Fair（转写原样，疑为 AIE World's Fair）上唯一一个讲 agent 自主付款的人。我其实希望它发展得更快。目前交易量还没起来。我觉得大家仍然是在用 agent 替自己办事，但还是用固定的 API key，只给它们一组固定服务的清单，而不是给它们信用卡让它们自己去买东西。但我认为这会改变。我觉得有两三个解锁条件即将发生，届时 agentic 经济会真正启动，大部分交易将由 agent 自己完成。很快。这些全都跑在 x402（转写作 X four two）上吗，还是说……？我觉得 x402 现在……全球月交易量大概是一百五十万美元，放在全球范围基本等于零，等于没有。还有 MPP（机器支付协议），据我所知这是 Stripe 和 Tempo 推的开放协议。我想他们的交易量只有一千五百美元。所以呢？基本等于不存在，真的还只是原型阶段。好吧，好吧，所以人们是用信用卡购买，每次还要被扣三十美分的手续费。哦不，不是这样！他们是订阅，你知道的。我们是按月汇总计费的，对吧？所以他们只需要。

[600s - 720s]

Put in their credit card, subscribe to like maybe our twenty dollar per month plan. They, what we hear quite often, they just they only come to our UI once to get the API key, copy paste it into their Claude, and and they never see us again, kind of, you know. And we we hear this more and more. And but that's good for you, right? No, like MCP became like really like like I would say good distribution channel for us, you know. Like uh, and I would say, say like our goal, like as a company, is like to make Apify the most available MCP connector you can plug into your Claude, ChatGPT, and so on, and just like get far more value from the web compared to what you can do now, right? Yeah, yeah, yeah. Okay, so there's that. This any other comments on agentic commerce before we continue? Just uh, you know, we're fans. We're uh, we're ready. Uh, we we we uh, just just just just yesterday. Oh, sorry, a day before that, we we announced our uh support for MPP. Uh, partnered with Stripe on that. So we're we're ready, and whenever it takes off, which we I believe it will. Um, we believe like it it it will grow, you know. Okay, so so specifically, I just want to clarify or restate what I understand. Uh, right now the status quo is someone puts in the credit card. There's some kind of subscription. There's an API key. You sort of pay as you go, or like at the end of the month you have some invoice for billing, and that's about it. Exactly. Um, and what what you envision shifting people towards is that agents have a wallet, and they have some pre-filled credits inside the wallet, and the agents decide how to spend that and negotiate their own payments using one of these protocols, which whichever one wins. Yeah, absolutely. Because like if if we want agents to to complete ever longer jobs and more complicated ones, uh, at some point we'll have to give them money and some uh like economic autonomy. I mean, there is only so so many things in this world you can do without money, right? And uh, I mean, I was like, but if I have enough API keys, maybe that's enough. I mean, if you can get ten thousand of them, you know. So so so I mean, actually, I would say that.

【译】填一次信用卡，订阅一个比如每月二十美元的套餐。我们经常听到的情况是，他们只来我们的界面一次，拿到 API key，复制粘贴进他们的 Claude，然后就再也不会见到我们了，差不多是这样。而且我们听到这种情况越来越多。——那这对你们是好事吧？——不，是 MCP 真的成了我们一个很好的分发渠道。我会说，作为一家公司，我们的目标是让 Apify 成为最容易获得的 MCP 连接器，你把它插进你的 Claude、ChatGPT 等等，就能从网上获得远超现在的价值，对吧？是啊，是啊，是啊。好，这个聊完了。继续之前，关于 agentic 商务还有什么想说的吗？就是，你知道，我们是粉丝。我们准备好了。就在昨天——哦不对，是前天——我们宣布了对 MPP 的支持，是和 Stripe 合作完成的。所以我们准备好了，等它起飞的时候——我相信它会起飞——我们相信它会增长。好，具体来说，我想确认或者复述一下我的理解。现在的现状是：有人填入信用卡，有某种订阅，有一个 API key，你算是按用量付费，或者月底会收到一张账单发票，大致就是这样。完全正确。而你们设想把人们引向的模式是：agent 有一个钱包，钱包里有预充的额度，agent 自己决定怎么花这笔钱，并用这些协议之一——不管最后哪个胜出——去协商完成自己的支付。是啊，完全正确。因为如果我们想让 agent 完成更长、更复杂的任务，到某个时候我们就必须给它们钱，给它们某种经济上的自主权。我的意思是，这世界上没有钱能做成的事终究有限，对吧？我当时想，可要是我有足够多的 API key，也许就够了呢。我是说，如果你能拿到一万个的话。所以，实际上我会说。

[720s - 840s]

It is beneficial for your business to be the API key, the one API key that unlocks all the other API keys. Oh, that's and that's also like another sort of like advantage, you know. Yeah, one API key to one hundred thousands of services. Okay, so why do you care so much about Agentic Commerce? I don't understand. Because when when it takes off, which I believe it will, we want to be ready. And you know, if you're selling a simple API, which is like sort of like fixed, fixed, fixed fee per per API call, it's relatively easy to add Agentic Payments. But for us, our tools like they're sort of like variable billing, you know, like it's open ended. You don't know in advance. You know, there's they're charging sometimes for events. You know, sometimes just for the compute and so on. And sort of like matching our business model and how we pay for our tools into this Agentic Payment standards, like it was it was a non trivial task, you know. And I would say we're still not there completely. So for us, it was strategic to to support this early, so that like when they think it really takes off, we're ready and don't spend another like half a year rebuilding our billing system, you know, to to to handle that, you know. So for us, it was like more strategic bet, and of course, like it's cool to work on something new, right? Yeah, it is. It is. Just on the billing system, I always ask this whenever people bring up billing system. Do you have your own? Oh, Metronome. Do you use Amberflow? All these. I mean, we have been around for ten years, right? So, like, so you predated all these companies. So, yeah, yeah. So, at first, we were using Braintree from PayPal, right? Ah, our billing provider, Bryan Johnson's thing. But it was, let's say, they didn't like invest into much into it, you know. So, so eventually, we switched to Stripe for payments. Yeah. But at the time, Stripe billing was, I think, like even very basic, just just private beta, and it didn't support all the use cases that that we needed. And our and we were like, we don't really want to change our billing model, like change our business model to match the billing system. So instead, we were maybe naive enough, and actually, I built the billing system, you know. So.

【译】……做那把 API key——那把能解锁所有其他 API key 的 API key——对你的业务是有好处的。哦，这也算是另一种优势，你知道的。是啊，一个 API key 对应十万个服务。好，那你为什么这么在意 agentic 商务？我不理解。因为等它起飞的时候——我相信它会起飞——我们要已经准备好。你要知道，如果你卖的是简单的 API，就是每次调用收固定费用的那种，接入 agent 自主付款相对容易。但对我们来说，我们的工具是可变计费的，是开放式的，你事先不知道会是多少。有时按事件收费，有时只按计算量收费等等。把我们的商业模式、我们给工具付费的方式，去适配这些 agent 自主付款的标准，其实是个不小的工程。而且我得说我们到现在也还没完全做到位。所以对我们来说，尽早支持这件事是战略性的，这样等它真正起飞时，我们已经就绪，不用再花半年时间去重建我们的计费系统来应付它。所以这对我们来说更像是一个战略押注，当然，能做点新东西也很酷，对吧？是啊，确实。说到计费系统，每当有人提起计费系统我都会问这个问题：你们是自研的吗？哦，Metronome。你们用 Amberflow 吗？这些都是？我是说，我们都已经存在十年了，对吧？所以你们比所有这些公司都早。是啊，是啊。最早我们用的是 PayPal 旗下的 Braintree，对吧？啊，我们的计费服务商，Bryan Johnson 搞的那个。但怎么说呢，他们没怎么在上面投入。所以最终我们把支付换成了 Stripe。是啊。但那时候的 Stripe Billing，我记得还很基础，刚处在内测阶段，不支持我们需要的全部用例。而我们的想法是，我们不想为了迁就计费系统而改变计费模式、改变商业模式。于是我们也许是天真得很，实际上我自己动手构建了计费系统，你知道的。所以。

[840s - 960s]

I still have nightmares from that time, but it works. You know, we were able to support you know the use cases that we wanted. You know, so so now we're like, shall we migrate? And we're like, well, it works. So so let's let's not touch it. You know, like yeah, it's the stickiest system because obviously if it breaks, you lose money. Oh yeah, or your customers get upset. And I you know I think one of the things that I used to work on was Metronome, and people was were always like very cautious about the billing system because this is how you're going to make money. And surprisingly, no engineers want to work on it. I understand that it's boring. Nobody likes it. It's like very critical. The moment something goes wrong, it's your fault. Like it's like yeah, it's funny. Like for example, I think like it was like earlier this year we had this like bug that suddenly billing couldn't issue invoices because we only had like we had like the daily number of invoices and we had like only like assigned like three three numbers for the sort of like the variable part at the end, so we could only support like 1,000 invoices per day. And we thought like, well, there's no way you know like ever going to reach this number. You know, I mean, those years ago, and now we we hit it. You know, so we're like, well, it's a kind of a nice bug. You know, so we fixed it, of course. You know, so now we can we can do 10,000 invoices per day. You know, yeah, yeah. Okay, so coming back to this sort of API key business, you know, talking about agentic commerce aside, one another big theme of the year is basically routers, OpenRouter, and oh yeah, things. You are kind of a router for everything but LLMs. I would say yeah, kind of like open router for tools. Yeah, it's a good way to imagine. But why didn't you go into the LLM router business? That's a that's a good question. I guess you know, but once you're building some company like for for you know for some some time and you have like non-trivial like business running on it and so on, yeah, it's the kind of thing that you're doing. It's an innovator's dilemma, right? Like it's it's hard to suddenly start something completely new. You would have to like really like spin off like a new team to to build those things, you know.

【译】我到现在还会做那段时期的噩梦，但它确实能用。你知道，我们成功支撑了我们想要的那些用例。所以现在我们的态度是：要不要迁移？然后又想：它能跑啊。那就别动它。是的，这是最让人离不开的系统，因为很显然，一旦它坏了，你就会损失钱。——哦对，或者客户会很不高兴。——我以前做过的东西里，有一个是 Metronome，大家一直对计费系统非常谨慎，因为这是你赚钱的方式。而出人意料的是，没有工程师想去做它。我理解，它很无聊，没人喜欢，但它又极其关键。一旦出了问题，就是你的错。是啊，挺有意思的。比如，我想大概是今年早些时候，我们出了个 bug，计费系统突然开不出发票了，因为每日发票数量这里，我们只给末尾的可变部分分配了三位数字，所以每天只能支持 1000 张发票。我们当时想，这个数永远不可能达到。那是好几年前的事了，而现在我们撞上了。所以我们想，嗯，这算是个不错的 bug。当然，我们把它修了。现在我们每天能开 10000 张发票。——好，回到 API key 这个话题，agentic 商务先放一边，今年的另一大主题就是路由器、OpenRouter 之类的。你们有点像是除 LLM 之外所有东西的路由器。——我会说，是的，有点像工具版的 OpenRouter。——对，这是个很好的理解方式。但你们为什么没进 LLM 路由器这门生意？这是个好问题。我想，当你经营一家公司做了一段时间、上面跑着不小的业务等等，你做的就是你在做的这件事。这就是创新者的窘境，对吧？很难突然开启一件全新的事情。你得真的拆出一个新团队去搭建那些东西。

[960s - 1080s]

So, you know, same way we could be like, oh, we we had this like compute infrastructure. Maybe we should have gone into sandbox business. You know, I mean, like we were running a lot of workloads, like far more than you know, some of the like big sandbox or the no no sandbox names. But we were like, I don't know, we just like from like like it to make it a little more difficult for us. I don't know. Yeah, it's a. We're like the normal answer is just focus. Yeah. Um. But you know, in some ways, you are a router for everything. Oh yeah, yeah. Not LLMs. And it's like seems like a yeah, so easy to just add LLMs. And like in this sense, like OpenRouter is like exceptional, right? Because they were like in these marketplaces, it's really about like becoming the first dominant player that can sort of capture the whole market, like Airbnb did for short-term rentals, you know. And OpenRouter was able to do that for for inference, right? And now whenever you you buy a data like data center or I don't know two hundred Mac minis and want to sell it somewhere, where you go? Well, you can sell the inference on OpenRouter, right? And if you're a developer, you plug the OpenRouter because that's the default, and all the models are there. So basically, the more supply, the more demand. You know, so they kind of like were able to hit this like flywheel, and I think that's why Stripe paid such such a premium for that because it's not it's it you can't generate it, so you can't create it. Yeah, yeah, yeah, totally, totally. So that's kind of our bet, you know, like we want to be the largest marketplace of tools for AI, which is like something you can't just replace or generate, you know. And in this like age where you know cost of writing software goes down to zero, like what are the moats behind? And I think like network, you know, is one of them. You know, distribution, you know, for example, or or compute in physical world or something in physical world. Uh. So for us, it's it's a network. Yeah. Um. Okay. So coming out to just broader trends, um, you've been to a lot of AIs. Um, what themes in AI are top of your mind right now? Just general AI engineering doesn't have to be here. I would say security, right? Ah. I guess for everyone, and yeah, yeah. I mean, like it's it's it's already on Twitter. So I think like two days ago, actually, we we had some incident. It's still like ongoing.

【译】同样地，我们本可以说，哦，我们有这些计算基础设施，也许应该进军沙箱业务。要知道，我们跑了大量工作负载，比某些大型沙箱——不，沙箱领域那些叫得出名字的公司还要多得多。但我们当时想，我也说不好，就是觉得……这会让事情对我们来说更难一点。我也不知道。通常的答案就是：专注。——但在某些方面，你们就是所有东西的路由器。——哦对，是的。——除了 LLM。而且看起来加上 LLM 是如此容易。在这个意义上，OpenRouter 相当出众，对吧？因为在这类市场里，关键在于成为第一个能吃下整个市场的主导者，就像 Airbnb 在短租领域做到的那样。OpenRouter 在推理上做到了这一点，对吧？现在每当你买下一个数据中心，或者我不知道，两百台 Mac mini，想把它卖到什么地方，你去哪儿卖？你可以在 OpenRouter 上卖推理，对吧？而如果你是开发者，你接入 OpenRouter，因为那是默认选择，所有模型都在那儿。所以基本上，供给越多，需求越多。他们就踩中了这个飞轮，我想这就是为什么 Stripe 付了那么高的溢价，因为它不是……它是你无法生成、无法凭空创造的东西。——对对对，完全同意。——所以这基本上就是我们的押注：我们想成为最大的 AI 工具市场，这不是你能轻易替代或生成的东西。而在这个写软件的成本趋近于零的时代，护城河是什么？我认为网络是其中之一，比如分发，或者物理世界里的算力之类的东西。对我们来说，就是网络。——好，聊聊更广的趋势。你参加过很多 AIE 大会（转写作 AIs，疑似）。现在 AI 领域什么主题最让你上心？不限于 AI 工程，泛 AI 的都行。——我会说是安全。——啊。我想对所有人都是。是的，这事已经在 Twitter 上了。我想大概两天前，我们出了个安全事件，现在还在进行中。

[1080s - 1200s]

You know, the reality is like I just believe like systems in general are impossible to protect now. Like, like there is like, you know, you get like, like uh, you know, big vulnerabilities like announced like every day now, and I think it's it's really just impossible to protect every system now. Like uh, I think so. We have to like rethinking the whole stack. You know, like can can we even protect like uh uh the computing system? Like, if you want to have some server online, is there even a way to protect it? Right. So so yeah. Have you done a security audit? Um, whether it's a third party or you just do a bunch of AI at it. Oh yeah, I mean of course we're we're doing pen testing. You know, we have the SOC two certification and so on. But so sorry, but ultimately, ultimately, like you know, uh, the surface, you know, of the large platform is is is high, and and and they're able, you know, for example, if they can like get access to one computer of one one one employee, and there is you know like a couple hundred of them, suddenly they can get access to one system another. So I mean, it's it's still like the investigation is ongoing, right? Uh, the team is working on it like around the clock now. That we believe like we we plucked you know all the all the all the all the entry points you know and obviously are we're working like big big parts of the of the infrastructure to make sure this doesn't happen again. But obviously, it's it's unfortunate, you know, like uh, it's it sucks, you know. Can I say you know? Yeah, I'm sorry about that. Um, is there any best practices when you're going through an incident that you're following? You know, like I guess immediate disclosure. Oh yeah, I mean our customer tried to be transparent, so we contacted the customers immediately. Yeah, but like whenever we knew next steps, basically we con we told them what what kind of data might have been exposed and so on. You know, it'll it seems it was like limited, you know, the impact, but still, you know, investigation is ongoing. You know, so you know, yeah, I mean, there's one right now with Fireworks as well. Oh yeah, I heard about that one. Yeah, um, they have basically compromised Notion, and Notion I think is not happy with them. Yeah, we we we got email from so many emails from Notion. I I feel like there's a mix messaging.

【译】现实是，我只是认为如今的系统总体上已经不可能防得住了。现在几乎每天都有大型漏洞公布，我觉得真的已经不可能保护住每一个系统。我也这么想。我们得重新思考整个技术栈。我们还能保护计算系统吗？如果你想在线上放一台服务器，有没有办法保护它？对。是这样。你们做过安全审计吗？不管是第三方审计，还是直接丢一堆 AI 上去搞。哦，当然，我们在做渗透测试，我们有 SOC 2 认证等等。但——抱歉——归根结底，大型平台的攻击面很大，比如他们只要能访问到某一位员工的一台电脑——这样的员工有好几百位——突然之间他们就能顺着攻入一个又一个系统。所以调查仍在进行中，团队现在昼夜不停地处理。我们相信我们已经堵上了所有的入口点，显然我们也在改造基础设施的很大一部分，确保这种事不再发生。当然，这很不幸，很糟糕，我能这么说吗？是的，我为此感到抱歉。处理安全事件时，你们有什么遵循的最佳实践吗？比如立刻披露？哦，是的，我们尽量做到透明，所以立刻联系了客户。只要我们弄清了下一步，我们就告诉他们哪类数据可能被泄露等等。看起来影响是有限的，但调查仍在进行。对了，现在 Fireworks 那边也有一起。哦对，我听说那件事了。他们基本上攻破了 Notion，我觉得 Notion 对他们很不爽。我们收到了 Notion 发来的好多好多邮件。我觉得这里面的信息有点混乱。

[1200s - 1320s]

Notion was like, oh, it's only 1.5 percent of our customers affected, but then so I got like four emails about it. Now it's a, it's, it's the the new reality, right? Like now it's so so so so cheap to to to penetrate into systems, you know. Yeah, yeah, yeah. Okay, so and and then coming back to Apify, um, I guess what's uh next? Like, what are you betting on for 2027? Is it you know just just keep integrating things, uh, keep building the agent experience, you know? I mean, absolutely. That's that's big part of it. I mean, we have been working on our our AX for I would say like two years now, right? So so and it worked. Like you know, we left like you know, basically all the things you you need to do, kind of you know, like make sure that you know everything is done can be accessed through MCP in plain text, you know, without fluff. Have agent tech skills integrations like to be in all the possible connectors. So we're so we're building a lot of integration partnerships, you know, with different platforms. Recently, we launched integration with Lovable, for example. So so we just try to be everywhere so that like it's easy for for users of these platforms external ones, you know, to plug Apify into their workflow because that kind of adds the value for the whole ecosystem. It's like when whenever you're a creator, publish new tool on Apify, you can be sure that immediately it gets available everywhere, you know. Yeah. So it's kind of reason why we basically help help the creators with the distribution of their software, right? And now it's so much software being created, like the distribution is actually becoming the real bottleneck, you know. It's like you build some app and now what? What are you gonna do with it if you want to get any audience, you know? So we help with that, you know. So basically, and then like so on the other side, we have to like scale the demand, you know. So we're doing a lot of marketing campaigns, you know, really like trying to explain people like, hey, just plug Apify to your Claude and you'll see, right? Like you know, it just works out of the box, and you you you will be able to do things you couldn't do before, you know. So so scaling supply and demand basically. Yeah, same marketplace issues. Um, okay, any other.

【译】Notion 说，哦，只有 1.5% 的客户受到影响，可后来我就收到了四封关于此事的邮件。这就是新的现实，对吧？现在攻入系统的成本太低了。——对对对。——好，回到 Apify，接下来是什么？你们 2027 年押注什么？是继续做集成、继续打造 agent 体验吗？——当然是，这是很大一部分。我们在 AX 上已经做了大概两年了，而且见效了。基本上你需要做的事我们都做了：确保所有功能都能通过 MCP 以纯文本访问，不带废话；让 agent 拿到技能集成，出现在所有可能的连接器里。所以我们正在和不同平台建立大量集成合作伙伴关系，比如最近我们就上线了与 Lovable 的集成。我们就是想做到无处不在，让这些外部平台的用户能轻松把 Apify 接入他们的工作流，因为这会给整个生态增加价值。作为创作者，你在 Apify 上发布新工具，就能确定它立刻在所有地方可用。——是的。——这也是我们帮创作者分发软件的原因。现在被创造出来的软件太多了，分发正在成为真正的瓶颈。你做了个应用，然后呢？想获得任何受众的话，你该怎么办？所以我们帮忙解决这个。而另一边，我们得扩大需求。我们做了很多营销活动，真的在努力跟人们解释：嘿，把 Apify 接到你的 Claude 里，你就知道了。它开箱即用，你能做到以前做不到的事。所以基本上就是同时扩大供给和需求。——是的，还是市场那些老问题。——好，还有别的吗？

[1320s - 1440s]

Thoughts on this this AIE, you know, I hopefully it's been a good time. Oh yeah, it's it's been great. I would say I'm I'm fan of this like smaller format, you know, like I think the big conferences where you know there's like five thousand people, you know, you barely like meet anyone. It takes like an hour to get between the sessions and so on. I mean, I will come again for for the World's Fair, but I I like the smaller format, you know, where you have to meet people. I'm changing the World's Fair, so we will. I think we have some ideas on keeping the World's Fair big but intimate. I think that's something that we have to design the experience around, and we can do better. I mean, you know, last year, this year was the first one at Moscone, and now we know the Moscone space, we will use it better. It's always like the year one is like the we pay the tuition, of course, and year two. My my development cycles is one year. It's a it's a standard even cycle, right? So so yeah, no, I really appreciate that you're supporting us. Oh, coming to all these things, and I hope it's a good time. Thanks a lot, thanks a lot for having Gaza, and we're we're already checking the London event. Yeah, I mean, Europe you have to be at sorry now again, so yeah, and Europe will be so exciting. One one of my draws, I don't know if this is a draw, but we are next to the Pokemon World Congress. Oh, very good. In in the in that venue, so we'll have a lot of collabs on like you know trade Pokemon cards, and I I think there's a lot of fun merchandising opportunity that that can come up with. No, that sounds sounds great. So looking forward to that one. Yeah, and thank you so much. It's been great catching up. Congrats on your success. I think that the the world and agents do need an integration layer like this. I don't think that the ChatGPT plugin store has really done it, and so it does need a lot of tuning and careful monetization. I'm waiting for the agent to commerce thing as well. You know, I I as a finance person, like I like to see that kind of thing happening. I just don't know what is the trigger. Same as you. I would say when when the Claude or ChatGPT just supports it natively, you know, when you have like checkbox, yeah.

【译】关于这届 AIE，有什么想法？希望你们这段时间过得不错。——哦，非常好。我得说我是这种小规模形式的粉丝。那种五千人的大会，你几乎见不到什么人，会场之间转场要一个小时，等等。我还会来参加 World's Fair，但我喜欢小规模的形式，你能真正与人见面。——我们在调整 World's Fair，所以我们有些想法，想让 World's Fair 保持大规模又不失亲近感。这是我们必须围绕去设计体验的地方，我们可以做得更好。今年是第一次在 Moscone 办，现在我们了解了 Moscone 的场地，会用得更好。第一年总是要交学费的，然后第二年。我的开发周期是一年，这就是标准的活动周期，对吧？所以，真的很感谢你们的支持。——哦，一直来参加这些活动，希望你们玩得开心。太感谢了，感谢你们的招待（此处转写作 Gaza，疑似识别错误），我们也已经在考察伦敦的那场活动。——是的，欧洲你一定得去，抱歉，又说一遍，总之欧洲会非常令人兴奋。我的一个吸引点，不知道算不算吸引点：我们就在 Pokemon World Congress（转写原样，疑似专有活动名，无法核实）旁边。——哦，很好。——就在那个场馆里，所以我们会有很多联动，比如交换 Pokemon 卡，我觉得这会带来很多有趣的周边商品机会。——听起来很棒，很期待那一场。非常感谢，这次交流很愉快。祝贺你们的成功。我认为这个世界和 agent 确实需要这样一个集成层。我觉得 ChatGPT 插件商店并没有真正做到这一点，所以它确实需要大量调优和谨慎的变现。我也在等 agent 商务那件事。作为一个金融出身的人，我喜欢看到这种事情发生。我只是不知道触发点是什么。——我也一样。——我会说，要等 Claude 或 ChatGPT 原生支持它，就是你有一个勾选框的时候。

[1440s - 1453s]

Five dollars per conversation. ChatGPT has a wallet. Grok has a wallet. It's just not being used. Nobody, no, they they basically send like creator rewards. That's about it in Grok. Yeah, we'll see. We'll see. We'll see. All right. Thank you so. Thanks a lot.

【译】每次对话五美元。ChatGPT 有钱包，Grok 也有钱包，只是没被用起来。没有，基本上他们只是发创作者奖励，在 Grok 上差不多就这些。——是的，我们拭目以待。我们拭目以待。好，非常感谢。多谢。
