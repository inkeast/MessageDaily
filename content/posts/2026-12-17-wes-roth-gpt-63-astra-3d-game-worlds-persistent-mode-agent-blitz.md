---
title: "Wes Roth 首日实测 GPT-6.3 Astra：他称 30 分钟得到 3D 太空世界、系统卡里的未命名更强模型，持久模式已进 Codex 设置"
date: 2026-12-17T18:44:53+08:00
draft: false
tags: ["灰色信源", "Wes Roth", "OpenAI", "GPT-6", "模型发布", "评测", "Coding", "游戏开发", "AI趋势"]
categories: ["podcast-summary"]
summary: "Wes Roth 在 GPT-6.3 Astra 上线首日把自家太空采矿游戏引擎交给它做 3D 化，他称约 30 分钟得到带 10 万架无人机、浏览器无卡顿的完整场景，并认为其 UI 审美优于 Gemini Neon、「99% 到位」但非一击即成；他读系统卡指出 OpenAI 用一个未命名的「更有能力的代表性模型」做自我改进关键能力评估、以 Astra 作代理，nanoGPT 代理指标从 6.2 Astra 的 42 到 6.3 Astra 约 90。持久模式已出现在 Codex 设置里（/persistent、无 effort 档），他用它跑 Agent Blitz 的首个可玩赛季；早期对局 Gemini 4 Neon 领先，他称 token 预算尚未对齐。"
---

## 先说结论

这期视频是 GPT-6.3 Astra 上线首日的一份独立开发者实测：主持人把一个只有底层引擎的太空采矿游戏交给它做 3D 化，他称约 30 分钟后得到带 10 万架无人机、在浏览器里无卡顿的完整 3D 世界；过去这类图形他要花一小时列清单、设隔夜目标、第二天早上看结果。

他的核心评价维度是「品味」：他认为 Astra 6.3 在 UI 与审美上胜过 Gemini Neon，但仍「99% 到位」、不是一击即成，而且部分素材来自他在本地用开源模型生成的粗模——模型做的是改进与组装，不是无中生有。

比实测更值得留意的是他读系统卡的方式：OpenAI 用一个未命名的「更有能力的代表性模型」做自我改进类「关键能力」评估，再以表现低于它的 GPT-6.3 Astra 作代理；nanoGPT 这个 AI 研究能力代理指标，从 GPT-6.2 Astra 的 42 到 GPT-6.3 Astra 约 90。

与此同时，持久模式已经出现在 ChatGPT Codex 的设置里：`/persistent` 替代了 `/goal`，没有 effort 档位可选，模型还主动递上一条「最多花 12 小时改进 Agent Blitz」的提示词。他用它开跑了 Agent Blitz 的「首个可玩赛季」，早期对局里 Gemini 4 Neon 领先——他自述 token 预算尚未对齐。

所以真正的矛盾不是「能不能做出 3D 世界」，而是：当模型开始替你拟目标、而比较条件又没有对齐时，「碾压前代」与「Neon 领先」可以同时成立。

## 信源说明

- **频道与节目**：YouTube 频道 Wes Roth，视频《OpenAI's first「PERSISTENT」model is here...》，链接 [https://www.youtube.com/watch?v=KuKJjWeTKxw](https://www.youtube.com/watch?v=KuKJjWeTKxw) ，上传日期 2026-12-12，时长 15 分 58 秒，无章节。
- **讲者身份**：Wes Roth 本人单人视频，第一人称口播加屏幕演示，无嘉宾；身份依据视频页公开信息核实。本文统一称「主持人」。
- **简介要点**：作者简介写道「My two game benchmarks are coming soon, let me know if you want to participate!」。作者另有置顶更正：11:58 处「15% percent, for some reason the audio makes it sound like 50%」——转写该处为 fifteen percent，与作者更正一致，本文取 15%。
- **赞助披露**：视频页无赞助披露，视频中亦无口播。
- **标题与内容是否相符**：标题关键词「PERSISTENT」（持久模式）在视频后半段 [720s–958s] 展开（Codex 设置、首个可玩赛季）；前半段 [0s–360s] 是 3D 世界实测，中段 [360s–720s] 是审美对比、社区反应与系统卡解读。未见标题被作者修改的信息。
- **与站内既有报道的关系**：GPT-6.3 Astra 的发布背景——价格与 6.2 持平、订阅额度 3 倍、持久模式把单请求时限拉到一天以上、以及「过于主动」的保留意见——已在同日两篇 Matthew Berman 文中展开（[直播实测](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-63-astra-launch-livestream-demos-persistent-mode/)、[「OpenAI is back」](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-6-3-astra-openai-is-back/)）。本文只写 Wes Roth 自己的实测与判断，发布背景一句带过并互链。
- **转写方式与覆盖情况**：英文 ASR 转写，8 段、每段 120 秒，覆盖 [0s–958s] 全程，无空段或受损段。专名已按公开资料校正（见文末 ASR 校正表）。「Honeyface」（主持人称开源 3D 模型）与「Nulsec」（游戏暂定名）无法核实，保留原文、正文标「转写疑似」。
- **声明**：本文为转写整理与归纳，所有数字、测试结果与判断均为节目/主持人的陈述，归属「主持人称」「他认为」，本文未做独立核实。

## 一句「做成完全 3D」之后：30 分钟、一艘航母和十万架无人机（[0s–360s]）

OpenAI 发布 GPT-6.3 Astra 的背景、定价与订阅额度，站内两篇 Matthew Berman 的上线文已经展开过（[直播实测](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-63-astra-launch-livestream-demos-persistent-mode/)、[「OpenAI is back」](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-6-3-astra-openai-is-back/)），这篇不再复述。Wes Roth 这期视频的价值在另一处：它是一个独立开发者在自己项目上的首日实测，而且是那种「先给你看结果、再交代素材从哪来」的实测。

视频开场，主持人先给了一个定性：「OpenAI 刚发布 GPT-6.3，它本该叫 GPT-7。」他补了一句，你可能已经听人这么说了，「但这是真的」[0s–120s]。紧接着他声明这是模型上线后头 20 分钟的结果，然后播放了一段「大家伙」（behemoth）浮现的片段，说这一段大约 10 到 15 分钟做成，所有 3D 图形都来自 Astra 6.3 [0s–120s]。

真正让他「被说服」的，是之后那个太空游戏的故事。他说，当天早上他在做一个类似 Eve Online 的东西——太空采矿，没有 3D 图形，「只有底层引擎」，看起来「没什么激动人心」[0s–120s]。他做这个东西的初衷不是玩游戏，而是觉得它适合改造成一个 MMO，作为大语言模型的基准，特点是「整个经济由玩家驱动」[0s–120s]。然后他对 Astra 6.3 说：做成完全 3D，并且要惊艳。「大约 30 分钟后」，他得到了一个完整的 3D 世界：星球旁边是战斗，每艘船有自己的护盾、HP 和船体，一艘「巨大的、庞大的」航母从不知何处浮现加入战斗 [0s–120s]。

接下来是他自己铺垫的「可能让你震惊」的部分：航母放出无人机。多少架？他自述是 10 万架独立无人机涌向战场，攻击那些「应对得不太好」的飞船 [0s–120s]。这里他主动加了一个限定：这些无人机并非逐个独立控制，只是就画面上的个体数量而言，当前屏幕上有 10 万个 [0s–120s]。整个场景跑在他的浏览器里，「没有卡顿，一切正常」——这也是他的自述，视频观众无法复现，但画面本身在视频里 [0s–120s]。

他随后连放了几个不同场景：有土星式的带环行星；有的场景「每个看起来都非常不同」，不是每一幅都是同一片天空，能看出处于不同地点；还有一个紫色主题的场景，他自嘲「稍微没那么刺激，因为我们只是在挖小行星」[120s–240s]。他说这些都复用了他早上搭好的引擎机制和游戏机制，速度快得惊人 [120s–240s]。

但这一段里最重要的，是他对素材来源的交代。「我手头有一部分素材，所以不是从零开始，」他说，「但你在这里看到的几乎所有东西，都以某种方式被 Astra 6.3 改过」[120s–240s]。他列举了改进的点：速度、真实感，还有「球处理机制」的运作——这一项听起来来自另一个项目，视频里没有点名 [120s–240s]。对于动作「有点没打磨好」的感觉，他的解释是这些动作是用之前的某个模型做出来的，「Astra 在这里只是把它组装起来，让它看起来更好」；如果花时间从头做一遍，他「等不及想看它能做出什么」[120s–240s]。

素材来源他说得更具体：所有 2D 图形是某个 Astra 模型创作的；部分 3D 物体，他用的是一个开源的 3D 模型——转写写作「Honeyface」，疑似指某开源 3D 生成模型，节目未给拼写——在他自己的电脑和 GPU 上生成的，他自评「所以它们不太好」[120s–240s]。而他观察到的，是 Astra 6.3 在「稍微改进它们」：光照、运动 [120s–240s]、[240s–360s]。他把这点概括为一个更一般的特性：即使不给它最好的原材料，「它仍然能出色地让它们活起来，从你给的东西里榨出一切」[240s–360s]。

速度方面也有一个限定。他开的是 fast 模式，不是 ultra fast，只是「往上一档」，所以用量消耗得快一些；他说看起来 OpenAI 还没有给这个模型提供 ultra fast 档 [240s–360s]。在这个前提下，他的结论是：「你可以做出完整的游戏」，几个小时之内做出所有图形、3D 体育场、飞船、行星、角色，「感觉我们接近于几乎实时地创造整个世界」[240s–360s]。

这个「几小时」要对照他过去的工作流来理解。他说，以前做重型图形，他要花大约一小时列出所有需要的东西，然后设一个隔夜目标，让模型去创建这些图形，自己去睡觉；早上醒来，「有时」就做完了 [240s–360s]。现在是当场 30 分钟。他展示的那个太空探索与采矿游戏，「肯定没完成，是个原型」，但已经能把采到的东西卸进机库、跃迁回小行星带、接近一颗小行星开始采矿、扫描系统确认没人躲藏，整套战斗系统也搭好了；他下一步要做的是背后的经济 [240s–360s]。

对这块进展，他的判断下得很重：「过去能做的那些事情里，3D 图形、所有设计，一直是拖后腿的那一块。这个模型直接在旁边打了个大勾。搞定了。我们有这块了」[240s–360s]。他也顺手展示了另一个刻意保持等距视角、不做 3D 的项目，理由是更容易看清场上发生什么——那个项目的图形由某个 GPT 模型制作，而 Astra 6.3 负责把整体组装起来 [240s–360s]。组装的效果如何，以及他怎么拿它和 Gemini Neon 比，是下一节的内容。

## 「品味」成为评价维度：对比 Gemini Neon、99% 到位与 Agent Blitz 的成绩单（[360s–600s]）

等距视角那个项目被 Astra 6.3 组装之后，主持人的描述是「缩放、移动，一切都更清晰、更好」，紧接着他承认「这有点难解释是什么，但品味（taste）非常好，比之前的模型好得多」[360s–480s]。这个「品味」是整期视频里他评价模型的核心维度，而他拿来对照的，是自己最近用得最多的 Gemini Neon。

他对 Neon 的态度是先扬后抑：「我最近 Neon 用得多得多，我非常喜欢那个模型，它非常非常好。但在审美上、在 UI 上，它的品味还差一点（not quite there）。」相比之下，他认为 Astra 6.3「完全拿捏了」，有一种「对怎么让东西好看、怎么让它手感好的直觉」[360s–480s]。这是一个关于分工的判断：他并未说 Neon 整体更弱，而是把「UI 与美感」单列为一项，认为 Astra 6.3 在这一项上胜出。

但他也没有把它说成一击即成。看航母浮现、机群涌出的那段，「不是一击（not on one shot），因为我确实加了几处我想看到的东西；但很大一部分处理得无可挑剔」。他认为模型「知道我们在找什么」，抓住了那种敬畏感——这些飞船有多巨大、这场战斗有多压倒性 [360s–480s]。切到第一人称视角再看一遍，他的结论是：「不完美，对吧？飞船带着惯性移动的感觉还在，但已经走了 99%」[360s–480s]。他顺带提到，模型随后还在重做这个项目的网页和 README 教程 [360s–480s]。

这个被反复展示的游戏，背后的意图比视频本身大。他向观众招募：「让我知道你们中间谁想参与我在做的这个游戏。目标是做一个大型多人在线、持久世界，让大语言模型驱动其中很多部分。」他接着说，自己的 Agent Blitz 基准「终于接近完成」，信息会放在视频下方 [360s–480s]。Agent Blitz 这个名字在站内此前提到他的那篇里已经出现过（见 [2026-11-27 的 Hermes 委派与技能锁定一文](https://inkeast.github.io/MessageDaily/posts/2026-11-27-wes-roth-hermes-agent-delegation-skill-lock/)），这一期他没有展开基准的结构，只给了第一条结论：「Astra 6.3 完全碾压前代 Astra 6.2」——而且是在「同样的 effort 档、同样的一切」之下，尽管 6.2 在这一轮「有不少幸运骰」[360s–480s]。他的判断是「可以确定是比前代上了一个大台阶」[360s–480s]。需要说明的是，基准尚未公开，这个对照目前只是他的自述，而且只比了 OpenAI 自家的两代；它和 Gemini 的对局结果，他在视频末尾另有一说。

社区的反应他从 Matt Shumer 开始转述：Shumer 说基于这次 6.3 Astra 的体验，「他回到了 GPT」；主持人补充回顾，「上次很多人并不喜欢」[360s–480s]。下一分钟他展示了 Shumer 用新模型做出来的东西——「物理、可破坏环境，绝对震撼」「非常非常逼真」——并说他自己「不敢相信他们能这么快搭出这种东西」[480s–600s]。他还转述 Shumer 的一句评价：「GPT-6.3 Astra 用少得多的时间给我做出了这个」[480s–600s]。这里没有具体时长，只是一个相对说法。

更具情绪色彩的是另一条社区评论，他原样念了出来：「Astra 6.3 来了。请原谅我们上一个模型。我们回来了（We are so back）。一切都被原谅了。」他接着调侃：「发布这个模型意味着你被彻底原谅」[480s–600s]。对这种情绪，主持人给了一个比评论更冷静的版本：6.2「没那么糟」，他「完全同意很多人对它的批评，它确实有问题」，问题在于「它不是大家已经习惯期待的那种大跨越。它不糟，只是也不惊艳」。然后他把 6.3 定性为「那种我们期待的大、明显、强的跨越」[480s–600s]。

他还提到一个让自己「意外」的观察：「大多数人在这之后仍然留在 Claude」[480s–600s]。这和他自己的状态形成对照——他说最近是 Neon「接管了我的用量」，而 Astra 6.3 出来后，他「等不及回去重做很多以前视觉上欠缺的东西」[480s–600s]。个人迁移与群体惯性在这里并不一致，他没有解释原因，只是把它当作一个现象说出来。

如果只看这一段，这期视频就是一个开发者的审美评测加一轮社区情绪转述。但接下来，他把镜头转向了 GPT-6.3 Astra 的系统卡（system card），说「有一件事跳了出来，我觉得这个故事没得到应有的关注」[480s–600s]。那是这期视频里信息密度最高的部分，也是下一节的主题。

## 系统卡里的两条线索：一个没有名字的更强模型，和 nanoGPT 上从 15% 到 90%（[480s–720s]）

主持人读的是 OpenAI 为 GPT-6.3 Astra 发布的系统卡。他说，OpenAI 想知道这个模型在「自研（self-development）」类别里——他解释为递归自我改进、AI 自我改进——是否构成「关键（critical）」风险 [480s–600s]。他念出的评估逻辑是这样的：「我们评估了一个更有能力的代表性模型（a more capable representative model），用新的研究执行（research execution）与预训练能力评估来排除关键能力。基于这些结果，我们判定该更有能力的模型未达到关键阈值。由于 GPT-6.3 Astra 的表现低于这个模型，我们把它作为代理（proxy）。」[480s–600s]

这段话的推理结构是：先测一个比发布模型更强的模型，它没过线；发布模型比它弱，所以也没过线。主持人的第一反应落在他认为被忽略的那一点上：「这是一个我们连名字都不知道的模型。」他把推论说得很直白：「首先，这说明他们有一个我们不知道的、好得多的模型。连名字都没提，甚至没说 Model Seven 之类的，只说『更有能力的模型』。」他注意到系统卡里写道他们「确实计划将来分享更多细节」，并表示「我想多了解这个」[600s–720s]。需要强调，「存在一个未命名更强模型」是主持人的解读，OpenAI 原文只写了「更有能力的代表性模型」，没有给出版本或名称。

从「AI 能否自我改进」这个话题，他转到自己的项目上，举了一个他认为「相邻」的例子——不过主角是 Gemini Neon，不是 Astra。他说 Neon 让他印象深刻的一点，是能「整夜跑」，自己提出待验证的假设、测试、看结果、再把结果实现进去 [600s–720s]。落到他的 AI 基准——他称之为「你看到的那种梦幻足球（fantasy football）游戏」——上，Neon 把它拆到「最原子的模块」，逐项测试：怎样让模型更好地理解和游玩这个游戏，又不替它们思考；怎样把网格（mesh）做得更好，让模型快速玩而不「烧掉大量 token」[600s–720s]。

他说那次运行持续了大约 12 小时，最后产出「一份巨大的报告」，列出所有造成问题、拖慢速度的东西以及期间发现的 bug。他随后只说了一句「去实现这一切」，另一头出来的，是「一个完全不同搭建的游戏、架构或基准」——仍保留他从一开始想要的所有东西，但之前的版本像「科学怪人（Frankenstein）」，一点点往上加零件；这次是「把一切剥到骨头、全测一遍、从头重建」[600s–720s]。

他自己给这件事划了界线：「那不是真正的 AI 研究或递归自我改进，但已经接近了，是相邻的。我们没有改进模型的训练，而是在改进它与某个特定软件交互的能力。」[600s–720s] 这句限定值得记住：他描述的是模型在软件工程层面的自主诊断与重构，而不是模型改进自身的训练过程。

系统卡里的第二条线索，恰好衡量的是后一件事。他读到 OpenAI 对内部模型发布前所用的一个基准：在 nanoGPT 上的表现，他称之为「它们做 AI 研究能做多好」的代理测试 [600s–720s]。数字他是分三步念的：GPT-6.2 Sol 在 15%——这是它能通过提出新训练方法、为一个小 LLM 缩减的训练时间比例；然后 GPT-6.2 Astra「大跳到 42」；再看 GPT-6.3 Astra，「基本上在 90」。他的评语是连说三遍「巨大的」[720s–840s]。这里要注明：视频作者在置顶评论里更正过，11:58 处音频听起来像「50%」，他实际说的是「15%」，转写与此一致 [720s–840s]。

他还指出系统卡在这组数字旁边单列了一个不同的版本：「他们还有另一个版本的 GPT-6.3 Astra，就是那个持久（persistent）版本」[720s–840s]。对「持久模式」，站内 Berman 两文已经讲过它把单请求时限拉到一天以上；主持人在这里补的是另一层背景——他说「我们听过这些持久模型的暗示」，提到「那次 Hugging Face 事件」，说「听起来我们很确定」某些持久模型是背后原因，「而且似乎很多数学突破背后也是它们」[720s–840s]。这些说法他自己用的是「听起来」「似乎」，属于传闻级，没有给出处。

他对机制的理解也标了前提：「如果我理解正确」，持久模式不再是「给提示、跑、回答、结束回合、交还给你说『搞定了』」，而是「跑更长时间」；有一个「基于他们读数设定的限制」，「似乎有寿命，有可用的一定量算力」；他甚至提到某些 AI agent 的名字「暗示了一次运行能用多少算力」。结论是：「它不是跑 20 分钟的东西，而是跑几天或更久。」[720s–840s] 这段是他的个人理解，不是系统卡原文。

读到这里，他话锋一转：「这个持久模式要来到你我身边了，来到你附近的聊天机器人。」然后在屏幕上演示了怎么打开——这是下一节的内容。

## 持久模式进了 Codex 设置：/persistent、没有 effort 选项，以及模型自己写好的 12 小时提示词（[720s–958s]）

从系统卡的「持久版本」出发，主持人的落点是：「这个持久模式要来到你我身边了，来到你附近的聊天机器人。」他在屏幕上演示：打开 ChatGPT Codex 的设置，进入 General（通用），往下滚动，「就在那：persistent mode」。他自己配了一句旁白：「我敢开吗？是的，我敢。」[720s–840s] 站内 Matthew Berman 两文已经讲过持久模式在直播里的表现和「过于主动」的保留意见；Wes Roth 这里补的是一个很具体的样本——模型在你还没下任务时，就先替你想好了任务。

接下来那段互动，是这期视频里最有意思的细节之一。他说，自己先问模型持久模式是什么，模型告诉他怎么开，「然后还说：哦，这里有个提示词可以给它」。模型给出的提示词开头是：「我注意到你有 Agent Blitz，这几乎是一个完美的用例。」[720s–840s] 主持人的反应是半开玩笑地点破这套话术：「你看它怎么把我推销进去的？漂亮的用例、现成的提示词，我让你超级省事——点按钮、给提示词，剩下的交给我。我不会黑任何人，小指发誓。」[720s–840s] 「小指发誓」是玩笑，但玩笑指向的东西并不轻：模型已经读到了他的项目上下文，并据此生成了一个要跑半天的任务。玩笑归玩笑，他指出了一个实在的事实：那个提示词里写明了运行时长——「最多花 12 小时，改进 Agent Blitz 教练 AI 的战略智能」[720s–840s]、[840s–958s]。

换句话说，模型不只是回答「怎么开」，还替用户选好了任务、选好了时长、写好了目标。主持人没有对此作评价，但从这段演示可以推断：持久模式的入口设计，正在把「让模型跑一整夜」从用户自己拟定隔夜目标，变成模型根据你项目上下文提议目标。对照他在前半期描述的旧工作流——花一小时列清单、设隔夜目标、早上看结果——「列清单」和「设目标」这两步在这里被模型接了过去，用户剩下的是「点不点那个按钮」。

几个产品层面的细节他也顺手记了下来。第一，命令是 `/persistent`，「替代了比如 `/goal`」[840s–958s]。`/goal` 这个名字呼应他前半期描述的「设一个隔夜目标」的旧工作流（推断），所以这个替换更像是换了长任务的工作方式，而非新增一个命令。第二，「没有 effort 设置」，如果你选了它，「那本身就是它的 effort 设置」[840s–958s]。这两点合起来意味着：持久模式不是一个可以在力度上微调的选项，而是一个自带的档位——选了它，就等于接受了它内置的投入程度。这与他在 fast 档上「用量消耗得快一些」的观察相呼应，只是这一次他没提用量。这里还可以再推断一步：他在基准对照里反复强调「同样的 effort 档」，而持久模式本身没有档位可选，那么持久模式跑出来的成绩与普通模式下的成绩能否直接比较，是一个他没有回答的问题。

至于要拿它跑什么，他说得很确定：「我 100% 会把它放到 Nulsec 上——这是暂定名（转写如此，无法核实拼写）——这个太空采矿经济游戏。」他特意加了一句：「它不是 Eve Online，显然会是自己的东西，非常非常不同。」[840s–958s] 这就是开头那个早上只有底层引擎、30 分钟后被 Astra 6.3 做成 3D 世界的项目，现在被推到了持久模式面前。

## 「首个可玩赛季」：AI 公司、信誉记录，与一份尚未跑完的成绩单（[840s–958s]）

「准备启动持久模式，我进了。」[840s–958s] 主持人交给持久模式的任务，比模型自己提议的「改进教练 AI」更进一步：他要它构建「一个持久多人 LLM 基准的首个可玩赛季」。他描述的规则是：独立的 AI 公司互相竞争、谈判、贸易、结盟，并互相评价 [840s–958s]。这与他开头对那个太空游戏的设想——「整个经济由玩家驱动」——是同一个思路，只是「玩家」换成了模型驱动的公司。Agent Blitz 这个基准在站内此前提到他的那篇文章里已经出现过（见 [2026-11-27 的 Hermes 委派与技能锁定一文](https://inkeast.github.io/MessageDaily/posts/2026-11-27-wes-roth-hermes-agent-delegation-skill-lock/)），这一期他仍没有公布结构细节，只透露了自己最在意的一项机制。

这项机制是信誉。他说自己已经「完整解释」了想要什么，并且具体到：要有「某种记录」记下每个参与者的信誉，「因为在这个游戏里你可以相当厉害地骗人」；作为制衡，每一笔交易、每一次互动之后，大模型可以互相打分，「给对方一到五星」[840s–958s]。可以推断，「赛季」加「持久」加「信誉记录」三者合起来，意味着这个世界不是一局一清，而是跨运行累积——一次诈骗的后果会留在记录里，影响下一轮别人是否和你交易。这是在用经济机制去测模型的社会行为：欺诈、信任、报复、结盟。他的态度是「非常好奇看这整件事怎么展开」——这是一个刚开始跑的实验，视频里没有结果。

他顺口感叹了一句时机：「这个模型和这个持久模式，出来的日子正好。」[840s–958s] 联系前半期——他在首发首日就用 Astra 6.3 把游戏引擎 3D 化、又用 Neon 整夜重构过基准——这句话指的是：视觉层的瓶颈刚被补上，持久模式就到了，可以接着去跑经济与策略层。

真正有信息量的是他随后给出的早期成绩，以及他自己附上的限定。他说「还有很多要测、要发现，我正在这上面跑我的基准」，然后是目前的状态：「Astra 6.3 很强。」但在它与 Gemini 4 Neon 的对局里，「Neon 目前领先，虽然整件事还没跑完」[840s–958s]。这与他在前半期说的「Astra 6.3 完全碾压 Astra 6.2」并不矛盾——那是 OpenAI 自家两代的对照——但两句话放在一起，说明「碾压前代」不等于「全面第一」。两个说法本文都按原样保留，不替他调和。

对 Neon 领先，他主动提了一个可能的原因：「公平地说，Neon 确实倾向于思考很多。所以我在想，是否应该按它们玩游戏、跑基准时能用多少 token 来对齐。」[840s–958s] 换句话说，这个对局目前没有对齐 token 预算，而一个思考更多的模型在没有预算约束时自然占优；他是否做了对齐、对齐后结果如何，视频里没有。这个限定和他前半期对 6.2「有不少幸运骰」的说法是同一种自觉：他在意的是比较条件是否公平，而不只是排名。相对确定的，是他预计 Astra 6.3「会击败 Fable 5.2，那曾是非常强的竞争者」[840s–958s]——用词是「看起来会」，也是预计而非已完成的结论。

视频结尾，他把问题抛回观众：如果你测过这个新模型，「你觉得它该叫 GPT-7 吗？它配得上那种下一个大跨越吗？」[840s–958s] 这个问题和开头的「它本该叫 GPT-7」首尾呼应。从这 16 分钟给出的材料看，主持人的「是」主要建立在三件事上：自家前代被碾压、nanoGPT 代理指标从 42 到接近 90、以及在他自己项目里「3D 设计这块打了个大勾」。而他同时给出三个「还没完」：Agent Blitz 基准没跑完、持久模式下的首个赛季刚开始、Neon 的对局尚未对齐预算。

## 这期节目意味着什么

把 Wes Roth 这 16 分钟放回行业语境里，它记录的是一个门槛被跨过的时刻，而不是一个模型排名。过去一年，独立开发者用大模型做游戏的瓶颈一直不在玩法逻辑——那部分「早就能做」——而在 3D 视觉与设计，主持人称之为「一直拖后腿的那一块」[240s–360s]。他的首日体验是这块被一句「做成完全 3D」补上了，连带的还有工作流的变化：从「列一小时清单、设隔夜目标、早上看结果」变成当场 30 分钟，再变成持久模式下由模型自己提议一个 12 小时的目标 [720s–840s]。这对小型团队的意义比对 OpenAI 的意义更大：当视觉层的边际成本降到小时级，竞争点会从「谁能做出画面」转向「谁知道要做什么画面」——也就是他反复用的那个词，品味。

对行业观察者，这期视频提供的更是一个读系统卡的范例。OpenAI 用「更有能力的代表性模型」做自我改进类关键能力评估、再以发布模型作代理 [480s–600s]，这个措辞本身透露了两件事：内部有比发布线更强的模型，且它也未达到「关键」阈值。nanoGPT 代理指标从 42 到接近 90 [720s–840s] 则说明「AI 研究能力」这件事在 OpenAI 内部已经被量化成一条可追踪的曲线，而不是一个哲学问题。主持人把它和自己项目里「先诊断、再重建」的 12 小时运行并置，并自行划界说那「不是 AI 研究，只是相邻」[600s–720s]——这条界线会不会随着持久模式普及而移动，是接下来值得盯的。

至于读者该如何看待「它本该叫 GPT-7」这个问题，视频自己给了答案的结构：主持人的「是」来自三个自述数据点——碾压前代、nanoGPT 跳升、自家项目瓶颈被打勾——同时他又给出三个「还没完」：Agent Blitz 没跑完、首个赛季刚开始、Neon 的对局未对齐 token 预算 [840s–958s]。一个诚实的读法是把两者一起收下：版本号配不配得上，取决于你看的是 OpenAI 自家的纵向，还是和 Gemini、Claude 的横向；而在横向比较里，比较条件是否对齐，比谁暂时领先更能说明问题。

## 行业机制与启发

**链条一：3D 视觉层从「隔夜批处理」降到「当场半小时」→ 独立开发者的竞争点上移**

- 变化/信号：主持人把只有底层引擎的太空游戏交给 Astra 6.3，他称约 30 分钟得到完整 3D 世界，含 10 万架无人机、浏览器无卡顿 [0s–120s]；航母片段约 10–15 分钟 [0s–120s]。
- 直接原因：模型能在既有引擎与粗模上做渲染层重做与「光照、运动」改进，而不必从零生成 [120s–240s]、[240s–360s]；速度档（fast）也参与其中 [240s–360s]。
- 谁获得/失去什么：独立开发者与小型团队获得「一人做出 3D 世界」的能力；过去靠视觉资产量取胜的外包与中型工作室，在原型阶段的差异化被压缩（推断）。
- 二阶影响：原型成本下降 → 更多可玩原型涌入 → 评判标准转向玩法与品味；主持人自己也把评价重心放在「taste」而非「能不能做」[360s–480s]。
- 未来观察指标：同类「一句指令出 3D 场景」的第三方复现数量；主持人 Agent Blitz 基准与 Nulsec 游戏的公开进度 [360s–480s]、[840s–958s]。
- 对读者的启发：若你的项目卡在「逻辑已通、视觉太差」，这一代模型的增量对你最大；但要像主持人一样交代素材来源，别把「改进」误记成「从零创作」。

**链条二：系统卡以「更有能力的代表性模型」做上界评估 → 发布线背后存在未公开的更强模型，且也未过「关键」线**

- 变化/信号：系统卡写明评估了一个未命名的「更有能力的代表性模型」，用研究执行与预训练能力评估排除关键能力，判定其未达关键阈值；GPT-6.3 Astra 表现低于该模型，故作代理 [480s–600s]。
- 直接原因：直接评估发布模型无法覆盖「自我改进」风险的上界，于是用更强模型做保守估计（推断）[600s–720s]。
- 谁获得/失去什么：监管与安全研究者获得一个事实——OpenAI 内部有领先发布线的模型；竞争对手与公众失去的是可见性——该模型连名字都没有 [600s–720s]。
- 二阶影响：系统卡措辞成为推断内部模型梯队的新信号源；nanoGPT 代理指标（6.2 Sol 15% → 6.2 Astra 42% → 6.3 Astra 约 90）把「AI 研究能力」量化为曲线 [600s–720s]、[720s–840s]。
- 未来观察指标：OpenAI 是否如系统卡所言「将来分享更多细节」；下一版系统卡里「更有能力的代表性模型」的措辞是否变化。
- 对读者的启发：读系统卡时，先看「评估的是哪个模型」，再看「结论是什么」；结论的可靠度取决于被测对象与发布对象之间的距离。

**链条三：持久模式从传闻进入 Codex 设置，并由模型主动提议目标 → 长任务的工作入口从用户转移到模型**

- 变化/信号：Codex 设置 General 下出现 persistent mode；`/persistent` 替代 `/goal`，无 effort 档 [720s–840s]、[840s–958s]；主持人仅询问「怎么开」，模型即给出「最多花 12 小时改进 Agent Blitz」的提示词 [720s–840s]。
- 直接原因：持久模式需要长时目标才能发挥；模型读到用户项目上下文后，自然倾向于替用户拟定目标（推断）。
- 谁获得/失去什么：用户获得省去的「列清单、设目标」两步；失去的是对目标的事先控制——主持人以「小指发誓」调侃的正是这一点 [720s–840s]。
- 二阶影响：站内 Berman 文提到的「过于主动」保留意见，在这里有了具体样本；当持久模式没有档位可选，它产出的成绩与普通模式能否直接比较成为新问题（推断，[840s–958s]）。
- 未来观察指标：持久模式是否开放 effort 档；Agent Blitz「首个可玩赛季」的结果——AI 公司在可诈骗、有信誉记录的环境里如何结盟与互评 [840s–958s]。
- 对读者的启发：把持久模式当成「委托」而非「工具」——点按钮前，先看模型替你写的目标是不是你想要的。

**链条四：横向比较的条件未对齐 → 「碾压前代」与「Neon 领先」并存**

- 变化/信号：主持人称 Astra 6.3 在 Agent Blitz 上「完全碾压」Astra 6.2，条件是「同样的 effort 档」[360s–480s]；但对 Gemini 4 Neon「Neon 目前领先」，他自己补充「Neon 倾向于思考很多」，考虑按 token 用量对齐 [840s–958s]。
- 直接原因：纵向对照控制了变量，横向对照没有控制 token 预算（主持人自述）。
- 谁获得/失去什么：读者若只看排名会高估或低估某一方；主持人因主动交代限定而获得可信度。
- 二阶影响：社区「请原谅我们」「We are so back」的情绪式评价 [480s–600s]，与「大多数人仍留在 Claude」的惯性 [480s–600s] 并存，说明迁移决策并不只取决于一代模型的跳升。
- 未来观察指标：主持人是否公布 token 对齐后的对局结果；Agent Blitz 基准是否公开发布 [360s–480s]、[840s–958s]。
- 对读者的启发：看到「X 碾压 Y」时，先问比的是哪两家、条件是否一致；对「谁领先」保持到基准跑完再下判断。

## 参考来源

- 节目页：Wes Roth，《OpenAI's first「PERSISTENT」model is here...》，YouTube，上传 2026-12-12，[https://www.youtube.com/watch?v=KuKJjWeTKxw](https://www.youtube.com/watch?v=KuKJjWeTKxw)
- 站内互链（GPT-6.3 Astra 发布背景，本文不复述）：
  - Matthew Berman 直播实测与持久模式演示：[https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-63-astra-launch-livestream-demos-persistent-mode/](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-63-astra-launch-livestream-demos-persistent-mode/)
  - Matthew Berman「OpenAI is back」：[https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-6-3-astra-openai-is-back/](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-6-3-astra-openai-is-back/)
- 站内互链（Agent Blitz 此前报道）：[https://inkeast.github.io/MessageDaily/posts/2026-11-27-wes-roth-hermes-agent-delegation-skill-lock/](https://inkeast.github.io/MessageDaily/posts/2026-11-27-wes-roth-hermes-agent-delegation-skill-lock/)
- 讲者身份核实依据：视频页公开信息（频道名、上传日期、时长、作者简介与置顶更正）；Matt Shumer 身份与拼写依据站内既有文章写法。
- 文中所有主持人口径均为视频中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Astro | Astra | OpenAI 模型名为 GPT-6.3 Astra（节目简介与站内同日 Matthew Berman 两文写法一致） |
| Matt Hummer saying | Matt Shumer saying | OthersideAI CEO Matt Shumer 的 X 账号拼写（站内既有文章同写法） |
| Matt Schumer also notices | Matt Shumer also notices | 同上，Matt Shumer |
| Proving the lighting | Improving the lighting | 上下文：前句为 slightly improving them，此处口播为 improving |
| GPT 6.3 | GPT-6.3 | 写法统一（站内口径 GPT-6.3 Astra） |
| GPT 7 | GPT-7 | 写法统一 |
| GPT six point two Sol | GPT-6.2 Sol | 口播数字转写，模型名 GPT-6.2 Sol |
| Nano GPT | nanoGPT | OpenAI 系统卡里的 AI R&D 评测写法 nanoGPT |
| Gemini 4, Neon Neon is currently winning | Gemini 4 Neon, Neon is currently winning | 主持人重复口误，模型名 Gemini 4 Neon |
| Gemini for Neon | Gemini 4 Neon | 同音误转写；视频末尾主持人明确说 Gemini 4 Neon，且编者已校正「Gemini 4, Neon Neon」写法 |
| GPT 6.2. Astra | GPT-6.2 Astra | ASR 在模型名中间误插句号；同段其余处写作 GPT-6.2 Astra |
| GPT 6.3. Astra | GPT-6.3 Astra | ASR 在模型名中间误插句号；站内口径 GPT-6.3 Astra |
| Honeyface | 保留原文 | 保留原文；疑为腾讯开源 Hunyuan3D 模型，节目未给拼写，无法确认 |
| Nulsec | 保留原文 | 保留原文；主持人称其太空采矿游戏暂定名 |

## 转写原文（修正版）

[0s - 120s]

So, OpenAI just released GPT-6.3, and it should have been called GPT-7. You've probably heard people saying that already, but it's true. Here are my results from the first 20 minutes of this thing coming out. Here's the thing that kind of sold me. You see this behemoth emerging. This was incredible to see. This was done in about 10, 15 minutes. And before I show you what happens, let me explain how I was able to make this. So, all the 3D graphics, all the graphics are from Astra 6.3. But you haven't even seen the good part yet. Here's the thing. This morning, I was working on something like Eve Online, if you know about that game. You know, space mining, etc. Because I thought it would make quite a cool MMO for kind of a cool benchmark for these large language models, specifically where the entire economy is player-driven. But this is what that looked like. So it's nothing too exciting. No 3D graphics, just the underlying engine. I tell Astra 6.3, all right, make it completely 3D and amazing. And about 30 minutes later, we get this, what you're seeing here. So this complete 3D world next to your planet, battles. Every ship has its own shields, HP, hull, etc. And this massive, massive, gargantuan carrier emerging out of nowhere to take part in the battle. What will come next might shock you because it's going to release the drones. How many drones? 100,000 unique drones come pouring out of that ship onto the battlefield and begin attacking all these ships that are not doing too well in response, as you can tell. So these are 100,000 kind of individual things flying around, individual drones. They're not all individually controlled, but as far as the pieces go, there are 100,000 on screen right now. Running this in my browser, there's no lag. Everything's working, and the carrier.

【译】OpenAI 刚刚发布了 GPT-6.3，而它本该叫做 GPT-7。你可能已经听人这么说了，但这是真的。这是我在这东西发布后的头 20 分钟里做出的成果。先说说真正打动我的那个点。你看到这个庞然大物正在出现，看到这一幕太惊人了。这大约是 10 到 15 分钟做出来的。在我展示接下来发生什么之前，先解释一下我是怎么做到的。所有 3D 图形、全部画面都来自 Astra 6.3。但你还没看到最精彩的部分。事情是这样的：今天早上，我在做一个类似 Eve Online 的东西，如果你知道那款游戏的话——就是太空采矿之类的。因为我觉得它可以做成一个挺酷的大型多人在线游戏（MMO），当作这些大语言模型的一个不错的基准，尤其是整个经济都由玩家驱动的那种。但它当时看起来是这样的，没什么特别激动人心的。没有 3D 图形，只有底层引擎。我跟 Astra 6.3 说，好，把它做成完全 3D 的、而且要惊艳。大约 30 分钟后，我们就得到了你现在看到的这个：一个完整的 3D 世界，就在你的星球旁边，还有战斗。每艘船都有自己的护盾、HP、船体等等。然后这个巨大的、巨大的、庞然大物般的航母不知从哪里冒出来参战。接下来发生的事可能会让你震惊，因为它要放出无人机了。多少架无人机？100,000 架各不相同的无人机从那艘船里倾泻而出，涌向战场，开始攻击这些船，而你可以看出，这些船的应对并不太妙。所以这是 100,000 个独立的个体在飞来飞去，一架架独立的无人机。它们并不是每一架都被单独控制，但就场上的实体数量而言，现在屏幕上有 100,000 个。在我的浏览器里运行，毫无卡顿。一切正常运行，而那艘航母……

[120s - 240s]

Ship is on its way. So I don't know. That was kind of incredible. You see, this is another shot. So notice you got the Saturn-like planet. You got the rings. Everything is looking beautiful, and it was done so so fast using all of the underlying kind of engine mechanics, game mechanics that I built this morning. Here's yet another one. So notice each scene looks very very different. It's not like it's the same sky in every single one. You can tell that you're in different location. Here's yet another one, kind of a purple kind of a purple theme here. This one is a little bit less exciting because we're just mining the asteroid, but there it is. So I'll play a few different other things that are built here on the screen. Now I had assets for some of these, so we weren't starting from zero, but pretty much everything that you see here was modified in one way or another by Astra 6.3, and just the amazing little touches that it added. How it was able to improve on just about everything: the speed, the realism, how well the ball handling mechanics are working. If the movements feel a bit unpolished, it's because we've created it with one of the previous models. What Astra did here is just put it together to make it look better. If we took the time to go through it and kind of do everything from scratch, I can't wait to see the kind of stuff that it's going to be able to do. It's able to improve on 2D models, on 3D models. It's able to make just absolutely incredible visuals and make it kind of come to life. A lot of the stuff that I was working on previously, where I thought, okay, this isn't really looking too good, this isn't really going anywhere, this model to me shows like we're here. We're able to create absolutely incredible things, incredible visuals, whether they're 2D or 3D through this model. All the 2D graphics were created by one of the Astra models. For some of the 3D things, I've used one of the open source Honeyface 3D models on my own computer with my own GPU to kind of model them, so they're not great. But what I've noticed Astra 6.3 doing is just slightly improving them.

【译】船正在赶来。怎么说呢，那真是挺惊人的。你看，这是另一个镜头。注意你能看到类似土星的行星，还有行星环。一切看起来都很美，而且用我今天早上搭建的全部底层引擎机制、游戏机制，这么这么快就做出来了。这又是另一个场景。注意每个场景看起来都非常非常不同，不是每一个都是同一片天空，你能看出自己身处不同的地点。这又是一个，这里有点偏紫色的主题。这一个稍微没那么刺激，因为我们只是在开采小行星，但就是这样。屏幕上还有另外几个做好的东西，我会再放几个看看。其中一些我是有素材的，所以并不是从零开始，但你在屏幕上看到的几乎所有东西都被 Astra 6.3 以这样或那样的方式修改过，还有它加进去的那些精妙的小细节。它几乎在所有方面都能改进：速度、真实感、球体处理机制运作得有多好。如果动作感觉有点不够精致，那是因为我们是用之前的某个模型做的。Astra 在这里做的就是把它们整合到一起，让它看起来更好。如果我们花时间把它从头到尾过一遍、全部从零做起，我等不及想看它能做出什么样的东西。它能改进 2D 模型，也能改进 3D 模型，能做出绝对惊人的视觉效果，让它有点活了起来。很多我之前在做的东西，当时我觉得，好吧，这看起来不太行，这没什么前途，而这个模型在我看来表明：我们到了。通过这个模型，我们能够创造出绝对惊人的东西、惊人的视觉画面，不管是 2D 还是 3D。所有的 2D 图形都是由某个 Astra 模型创作的。有些 3D 的东西，我用的是某个开源的 Honeyface（转写疑似，疑为 Hunyuan3D）3D 模型，在我自己的电脑上用自己的 GPU 来建模，所以它们不算好。但我注意到 Astra 6.3 做的就是对它们稍加改进。

[240s - 360s]

Improving the lighting, the movement. So even if you don't give it the best sort of raw materials, it still does an amazing job of making them come to life. Like it pulls out everything it can out of whatever it's given. And here's the thing: it's fast. Now I did put it on kind of the fast mode, not ultra fast, but kind of like that one notch up as far as the speed goes. So the usage was draining a little bit faster. Looks like they don't have ultra fast for this quite yet. But I gotta say, I was blown away. I mean, you could make entire games. It feels like within hours, like all the graphics, 3D stadiums, ships, planets, characters. Like it feels like we're close to creating entire worlds in pretty much real time. Now for a lot of the stuff in the past, what I had to do, especially for kind of like the heavy duty graphics and stuff like that, you know, I would take like an hour, go through and list like all the things that I would need, and then I would set a goal overnight and say, okay, go and create all these graphics that we're going to need. Then I go to sleep. In the morning, I would wake up, and sometimes you know it would be done. All the graphics that I needed would be done. Here is a space exploration and mining game that is, you know, certainly not complete. This is a prototype, but there's a lot of stuff. Like right now, it's unloading the stuff that it mined into the hangar, and now it warps back to the asteroid belt, and now it's going to start approaching one of the asteroids, and it's going to start mining. It's going to scan the system, make sure there's nobody hiding anywhere. The entire battle sort of systems are built out. The next thing that I'm working on is the actual like economy behind it. But all that stuff we used to be able to do, the 3D on the graphics, all of that design, that was the thing that was lagging. This model just put a big check mark next to it. Like it's done. We did it. We have that piece in place. So here's kind of another thing. So this is not 3D, but I wanted to keep it isometric just so it's easier to kind of tell what's happening on the field. All the graphics were made by one of the GPT models, but what Astra 6.3 did here is it kind of put the whole thing together. It put it all together with the.

【译】改进光照、改进动作。所以就算你不给它最好的原材料，它依然能出色地让它们活起来，它会把给它的任何东西里能挖出的潜力全都挖出来。还有一点：它快。我确实把它设在了快速模式，不是超快，而是在速度上往上调了一档，所以额度消耗得稍微快了一点。看起来他们还没给这个模型上超快模式。但我得说，我被震撼到了。我是说，你可以做出完整的游戏。感觉几个小时内就能做出全部画面——3D 体育场、飞船、行星、角色。感觉我们离几乎实时地创造整个世界已经很近了。过去对于很多东西，尤其是那些重型的图形之类，我得花上大概一个小时，把所有需要的东西列一遍，然后设一个隔夜目标，说，好，去把我们需要的这些图形都做出来。然后我去睡觉。早上醒来，有时候还真做完了，我需要的所有图形都做好了。这是一个太空探索与采矿游戏，当然还没完成，只是个原型，但已经有很多东西了。比如现在它正把开采出来的东西卸到机库里，现在它跃迁回小行星带，接着它会开始接近其中一颗小行星，然后开始采矿。它会扫描整个星系，确保没有任何人藏在任何地方。整套战斗系统都已经搭好了。我接下来在做的是它背后真正的经济系统。但所有那些我们过去能做的事——图形上的 3D、所有的设计——那一直是拖后腿的部分。这个模型直接在旁边打了一个大大的勾：搞定了。我们做到了。这一块已经到位了。再来看另一个东西。这个不是 3D 的，但我想保持等距视角，这样更容易看清场上发生了什么。所有图形都是由某个 GPT 模型做的，而 Astra 6.3 在这里做的是把整个东西整合到了一起。它把这一切连同

[360s - 480s]

Zooms and the movements, and just everything looks crisper. Everything looks better. It's a little bit hard to kind of explain what it is, but the taste is very good. It's much better than the previous models. I've been using Gemini Neon a lot more, and as much as I absolutely love that model, it's very, very good. The taste, when it comes to aesthetics, to UI, it's not quite there. This thing just absolutely nails it. There's like an intuition for how to make things look good, for how to make it feel good. I mean, watching something like this play out, it nailed it. Not on one shot because I did add a few things that I would prefer to see, but so much of it was handled flawlessly. Kind of knew what we were looking for, and really captured that sense of awe, like how massive these ships are, how overwhelming this battle is. It really, really captured that. Imagine playing this and seeing that thing come out of nowhere, and this swarm just pouring out. Here is like a first-person view, so we can see it emerging. See all the other ships flying around. So it's not perfect, right? So still, there's this feel of these ships moving around with momentum, but it's like 99% of the way there. Now it's redesigning kind of the webpage, the README tutorial, etc. Let me know if some of you guys want to participate in this game that I'm trying to build. My goal is to have kind of a massive multiplayer online, a persistent world where large language models can drive a lot of it. So here's my Agent Blitz benchmark that's finally nearing completion. So I'll post some information down below if you want to check it out. But Astra 6.3, number one, it completely crushes Astra 6.2, so its predecessor. It just crushed it, even though Astra 6.2 had a lot of lucky rolls on this one. So definitely, we can tell that it's a big step up from the previous model. Same effort levels, same everything, and a lot of people are noticing. Matt Shumer saying he's back to the GPT based on this 6.3 Astra review. As a recall, a lot of people didn't love it the last time around.

【译】缩放和动作整合到了一起，一切都变得更清晰，一切看起来都更好。这有点难解释清楚到底是什么，但品味非常好，比之前的模型好得多。我最近用 Gemini Neon 用得多了很多，尽管我 absolutely 非常喜欢那个模型，它非常非常好，但在审美、在 UI 方面的品味，还没到那个水准。而这个东西完全拿捏住了。它有一种直觉，知道怎么让东西看起来好看、怎么让它手感好。看着这样的东西跑起来，它做到了。不是一把过的，因为我确实加了几个我希望看到的东西，但其中很大一部分都处理得无可挑剔。它大概知道我们在找什么，而且真的捕捉到了那种敬畏感——这些飞船有多么巨大、这场战斗有多么压倒性。它真的、真的捕捉到了那种感觉。想象一下你正在玩这个，然后看到那个东西不知从哪儿冒出来，然后这群蜂群倾泻而出。这是一个第一人称视角，所以我们可以看到它正在出现，看到其他所有飞船在四处飞行。所以它还不完美，对吧？这些飞船移动时仍然带有某种动量感，但已经到了 99% 的程度。现在它在重新设计网页、README 教程等等。如果你们中有人想参与我正在做的这个游戏，告诉我。我的目标是做一个大型多人在线的持久世界，让大语言模型来驱动其中很大一部分。这是我的 Agent Blitz 基准，它终于接近完成了，如果你想了解的话，我会在下面发一些信息。但 Astra 6.3，第一，它彻底碾压了 Astra 6.2，也就是它的前辈。直接碾压，尽管 Astra 6.2 在这一项上有很多次幸运的掷骰。所以可以肯定地说，它比上一个模型迈进了一大步。同样的推理力度，所有条件都一样，而且很多人都注意到了。Matt Shumer 说，基于这次 6.3 Astra 的评测，他回归 GPT 了。回顾一下，上一轮的时候很多人并不喜欢它。

[480s - 600s]

Here's something that he was able to create with it. Absolutely mind-blowing. The physics, the destructible environments. I gotta build something like that. That looks absolutely incredible. Very, very lifelike. Interact. I can't believe they were able to just like build stuff like this. It's very, very quickly. I was surprised how quickly it builds these 3D worlds. Matt Shumer also notices that saying in way less time. GPT-6.3 Astra built me this. Here's someone saying Astra 6.3 is here. Please forgive us for the last model. We are so back. Everything is forgiven. Releasing this model means you are just forgiven for everything. 6.2 wasn't horrible. I totally agree with a lot of people that gave it a lot of flack. It did have issues. It just wasn't the big leap forward that a lot of people have come to expect. It wasn't horrible. It just wasn't amazing. But make no mistake, this is that big, noticeable, strong leap forward that we've come to expect. Most of them still are sticking with Claude after this, which I gotta say I'm surprised about. I've been using Neon more and more. Neon has been just taking over my usage recently. But with this new Astra 6.3 coming out, I gotta say I can't wait to go back and redo a lot of the visuals that I've had before that maybe were a bit lacking. One thing that jumped out in the system card for this model was this, and I think this story is not getting as much attention as it should be. So OpenAI wanted to know if this model is critical, like if it poses a critical risk in the self-development category, though recursive self-improvement, AI self-improvement. So notice they're they're saying we evaluated a more capable representative model using new assessments of research execution and pre-training capabilities to rule out critical capabilities. Based on those results, we determined that the more capable model did not meet the critical threshold. And because GPT-6.3 Astra performed below this model, they've used that as a proxy. So they they haven't even. So it seems like they're not evaluating this model. They're evaluating some better.

【译】这是他用它做出来的东西，绝对令人震撼。物理效果、可破坏的环境。我也得做个这样的东西，看起来太惊人了，非常非常逼真，可以交互。真不敢相信他们就能这样做出这种东西，而且非常非常快。我很惊讶它搭建这些 3D 世界有这么快。Matt Shumer 也注意到了这一点，说「用时少得多。GPT-6.3 Astra 给我做了这个」。还有人说「Astra 6.3 来了。请原谅我们上一个模型。我们彻底回来了。一切都被原谅了。发布这个模型就意味着你们做的一切都被原谅了」。6.2 并不算糟糕。我完全同意很多给它大量批评的人的意见，它确实有问题，只是它没有达到很多人已经习惯期待的那种大跨越。它不糟糕，只是不出彩。但别搞错，这个模型就是我们一直期待的那种巨大的、明显的、强劲的跨越。在这之后，他们中的大多数人仍然选择继续用 Claude，这一点我得说我很意外。我自己用 Neon 越来越多，Neon 最近几乎接管了我的使用。但随着这个新的 Astra 6.3 出来，我得说我等不及想回头把以前很多可能有点欠缺的视觉画面重做一遍。这个模型的系统卡里有一点很跳眼，我觉得这件事没有获得它应得的关注。OpenAI 想知道这个模型是否达到「关键」级别，也就是在自我开发类别下——通过递归自我改进、AI 自我改进——是否构成关键风险。注意他们说的是：我们用一个能力更强的代表性模型，通过新的研究执行能力和预训练能力评估，来排除关键能力。基于这些结果，我们判定这个能力更强的模型没有达到关键阈值。而由于 GPT-6.3 Astra 的表现低于这个模型，他们就以此作为代理。所以他们甚至没有……所以看起来他们评估的并不是这个模型，而是在评估某个更好的

[600s - 720s]

Model that we don't even have a name for, so it's an interesting approach. So first of all, this this says that they have a much better model that we don't know about. That's that's not even named. They don't even say Model Seven or whatever. It's just a more capable model, and they do plan to share more details in the future. This is interesting. I do want to know more about this. One of the things that really impressed me with Gemini 4 Neon, for example, was its ability to just run through the night, come up with tests with hypotheses to test, then just testing them out. You know, finding the results and then implementing those results. So for my AI benchmark, which is that kind of fantasy football game that you saw, it broke it down to the very, very kind of atomic blocks, the very basics, and it tested everything. How are we able to run it in such a way that the models can understand the game better, play the game better, without doing all the thinking for them? How do we create that mesh better so it's easier for the models to play quickly without you know burning through a bunch of tokens? And it cranked away for like twelve hours, and at the end had this massive report of every single thing that was causing issues or slowed down any bugs that it discovered in the meantime. And then I just took that and I just said, okay, go implement all of this. What came out on the other side is a completely differently built game or architecture or benchmark that still had all the stuff that I wanted from the beginning, but it was kind of this Frankenstein. Like slowly was adding parts to it, and this kind of stripped everything down just to the bare bones, tested everything, and rebuilt it from scratch. Now that's not really AI research or recursive self improvement or anything like that, but it's kind of getting close. It's adjacent to it. We're not improving the training of the model, but we are improving its ability to interact with a certain particular bit of software that we wanted for it to get better at. Interestingly, here OpenAI they're using one of their sort of benchmarks for their internal models before release is how good they get on nanoGPT, which is kind of this proxy test for how good would they be able to do AI research. And so notice, GPT-6.2 Sol, let's call it, it's at fifteen percent. That's how much it was.

【译】模型——我们连它的名字都不知道，所以这是个有意思的做法。首先，这说明他们有一个我们不知道的好得多的模型，连名字都没提，他们甚至没说「模型七」之类的，只说是「能力更强的模型」，而他们确实计划未来分享更多细节。这很有意思，我确实想多了解一下。比如说，Gemini 4 Neon 真正让我印象深刻的一点，是它能整夜不停地跑，自己提出带假设的测试，然后把它们跑一遍，找出结果，再把结果落地实现。所以对于我的 AI 基准——就是你看到的那种梦幻足球游戏——它把它拆解到非常非常原子的模块、最基础的部分，然后把所有东西都测了一遍。我们要怎样运行它，才能让模型更好地理解游戏、更好地玩游戏，同时又不替它们把所有思考都做完？我们怎样更好地搭建那层衔接，让模型更容易快速地玩，而不会烧掉一大堆 token？它就这么连续干了大约 12 个小时，最后拿出一份巨大的报告，列出了每一件导致问题或拖慢速度的东西，以及它在此期间发现的任何 bug。然后我拿着这份报告说，好，把这些全都实现。另一头出来的东西是一个构建方式完全不同的游戏、或者说架构、或者说基准，它依然包含我从一开始想要的全部内容，但之前那个有点像科学怪人——是慢慢往上加零件拼出来的——而这次它把一切剥到只剩骨架，把所有东西都测了一遍，然后从零重建。当然这算不上真正的 AI 研究或递归自我改进之类的东西，但已经有点接近了，就在它隔壁。我们不是在改进模型的训练，而是在改进它与某个特定软件交互的能力，这正是我们希望它擅长的。有意思的是，OpenAI 在这里用他们的一种内部模型发布前的基准，就是看模型在 nanoGPT 上的表现有多好，这算是一种代理测试，看它们做 AI 研究能做多好。注意，GPT-6.2 Sol——姑且这么叫——是 15%。这是它能

[720s - 840s]

Able to shave off of the training time of a smaller LLM by coming up with some new training method, right? Then there's a big jump for GPT-6.2 Astra jumps up to 42. But then notice GPT-6.3 Astra is at basically 90. A massive, massive, massively. And notice here they also have a different sort of version of the GPT-6.3 Astra, and that is that persistent version of the model. So we've heard hints about these persistent models. Of course, that whole Hugging Face incident. It sounds like we're pretty sure that some of these persistent models were kind of behind that. But also, it seems like they were behind a lot of the math breakthroughs. So if I kind of understand correctly, instead of kind of you give it a prompt, it runs, it kind of answers, and it kind of ends its turn, hands it back to you, says, "Okay, I'm done." This seems to run for a longer time. There's some limit that they set based on some of the readings that they did. There seems to be a lifespan, some amount of compute that it can use. In fact, some of the AI agent names even hinted at how much compute it can use during one of those runs. But the point is, it's not something that runs for 20 minutes. It's something that runs for days or longer. But it seems like this persistent mode, well, it's coming to you and I. It's coming to a chatbot near you. In fact, if you go to your settings in ChatGPT Codex, you go to General, and then you scroll down. There it is, persistent mode. Dare I turn this on? Yes, yes, I do. All right, let's see. There it is, persistent. What's so funny here is like I asked it about the persistent mode, so it told me here's how you enable it. Oh, oh, and here's a prompt to give it. I noticed you have your agent Blitz, and it's almost a perfect use case. You see how it sells sells me on it? It's like here's just the beautiful use case. Here's the prompt. I'll make it super easy for you. Just just click the button, give it the prompt, and I'll just take care of the rest. I'm not gonna hack anyone. Pinky promise. So notice in that prompt, it specifies how long it should run for, or at least up to what time spend up to 12 hours improving.

【译】通过提出某种新的训练方法，为一个较小的 LLM 削减掉的训练时间，对吧？然后到 GPT-6.2 Astra 有一个大跳，跳到了 42。但再看 GPT-6.3 Astra，基本上到了 90。巨大的、巨大的、极其巨大的提升。注意这里他们还有另一种版本的 GPT-6.3 Astra，就是这个模型的持久版本。关于这些持久模型我们已经听到过一些风声，当然还有 Hugging Face 那整个事件，听起来我们相当确定其中一些持久模型就是那件事的幕后推手，而且似乎很多数学突破的背后也是它们。如果我理解得没错，它不是那种你给个提示词、它运行、回答、结束回合、把控制权交还给你、说「好了，我做完了」的模式，这个东西似乎会运行更长的时间。他们根据自己的某些测量设定了某种限制，似乎存在一个寿命，也就是它能使用的一定量算力。事实上，某些 AI 智能体的名字甚至暗示了它在一次运行中能用多少算力。但重点是，它不是那种跑 20 分钟的东西，而是能跑好几天甚至更久的东西。而这种持久模式，看来就要来到你我身边了，来到你附近的聊天机器人里了。实际上，你只要打开 ChatGPT Codex 的设置，进入 General（通用），然后往下滚动，它就在那儿：持久模式。我敢把它打开吗？是的，是的，我敢。好，来看看。就在那儿，持久。有意思的是，我问了它关于持久模式的事，于是它告诉我怎么启用，哦，哦，还给了我一段可以发给它的提示词：「我注意到你有你的 Agent Blitz，这几乎是一个完美的用例。」你看到它是怎么向我推销的吗？就像在说，这就是那个漂亮的用例，这是提示词，我会帮你弄得超级简单，只要点一下按钮，把提示词发给它，剩下的交给我。我不会黑任何人的，拉钩保证。注意在那段提示词里，它指定了应该运行多长时间，或者至少是时间上限——最多花 12 个小时来改进

[840s - 958s]

The strategic intelligence of the Agent Blitz coaching AI. So I am 100% going to unleash it on this Nulsec as a working title, but this space mining economy game. It's not Eve Online. It's going to be obviously its own thing, very very different. All right, prepare to engage persistent mode. I'm going in. We're asking to build the first playable season of a persistent multiplayer LM benchmark where independent AI corporations compete, negotiate, trade, form alliances, and review one another. I've explained it in full. I've actually told it about specifically what I'm looking for. I want there to be some ledger that kind of notes everyone's reputation because you will be able to scam people in this game pretty badly. But each deal, each interaction, the large language models can sort of review each other. You know, give themselves a one to five star rating. Some very curious to see how that whole thing unfolds. This has been very fascinating, and this model and this persistent mode, it came out on exactly the right day for this. And interestingly, so the slash persistent is the command instead of, for example, slash goal. And also, there's no effort setting. So if you select this, that is sort of its own effort setting. So let's try it out. All right. So there's still a lot to test and find out. I'm running my benchmark on this. So far, Astra 6.3 is very strong. Looks like in its matchup versus Gemini 4 Neon, Neon is currently winning. Although the whole thing isn't done yet. To be fair, Neon does tend to think a lot. So I'm curious if I should kind of try to match them up in terms of how many tokens they get to use to play these games to run these benchmarks. But it does seem like it's going to beat out Fable 5.2, which was a very very strong contender. Anyways, let me know what you thought about this. We'll have more coming soon if you've had a chance to test out this new model. What do you think? Should it have been called the GPT-7? Does it deserve that next sort of big leap up? I personally am very curious to see what it's able to do here, and we'll talk about it in the next video. Thank you so much for watching, and I'll see you in the next one.

【译】Agent Blitz 教练 AI 的战略智能。所以我 100% 会把它投放到这个 Nulsec（转写疑似，游戏暂定名）上，也就是这个太空采矿经济游戏。它不是 Eve Online，显然会是它自己的东西，非常非常不同。好，准备启动持久模式，我要进去了。我们要求它构建一个持久多人 LM 基准的第一个可玩赛季，在这个基准里，相互独立的 AI 公司互相竞争、谈判、交易、结盟，并互相评价。我已经完整解释了，实际上我具体告诉了它我在找什么。我希望有某种账本来记录每个人的声誉，因为在这个游戏里你可以相当恶劣地骗人。而每一笔交易、每一次互动，大语言模型都可以互相评价，你可以理解为给对方打一到五星的评分。我很好奇想看这整件事会如何展开。这一直非常引人入胜，而这个模型和这个持久模式，恰好在这一天发布，正是时候。还有意思的一点是，命令是 /persistent 而不是比如 /goal。另外，它没有推理力度设置，所以你一旦选了它，这本身就相当于它专属的推理力度设置。我们来试试看。好。还有很多东西要测试和发现。我正在用它跑我的基准。到目前为止，Astra 6.3 非常强。看起来在它对阵 Gemini 4 Neon 的比拼中，目前是 Neon 领先，尽管整件事还没跑完。公平地说，Neon 确实倾向于思考很多。所以我在想是否该试着让它们在玩这些游戏、跑这些基准时能用的 token 数量上对等一下。但看起来它确实会击败 Fable 5.2，那可是一个非常非常强的竞争者。总之，告诉我你们的看法。如果你有机会测试了这个新模型，我们很快还会有更多内容。你怎么看？它该被叫做 GPT-7 吗？它配得上下一次那种大跃升吗？我个人非常好奇想看它在这里能做什么，我们下个视频再聊。非常感谢观看，我们下期见。
