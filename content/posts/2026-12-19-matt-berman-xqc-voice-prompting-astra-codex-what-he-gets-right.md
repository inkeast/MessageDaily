---
title: "主播 xQc 不知 GitHub 为何物，却用语音指挥 AI 做游戏：Berman 谈他可能做对了什么"
date: 2026-12-19T01:24:02+08:00
draft: false
tags: ["灰色信源", "Matthew Berman", "OpenAI", "GPT-6", "Coding", "游戏", "AI趋势"]
categories: ["podcast-summary"]
summary: "Matthew Berman 单人讲解主播 xQc 用纯语音指挥 GPT-6.3 Astra 与 Codex 做 Roblox 风格撤离射击游戏的一周：xQc 说错不删、想到就说，自造「swarm」触发语，OpenAI 的 Thibault 在推特上教他把子智能体上限改到 128 并警告会烧光用量；Lauren Tan 谈「妄想式提示」与术语即控制力。Berman 认为这场直播可能把大量新人带进 AI，对开发者会否被自己教会的东西取代则称很难说。本期由 Firecrawl 赞助。"
---

## 先说结论

Matthew Berman 这期视频的核心判断是：一个从未 vibe coded、不知 GitHub 为何物的主播 xQc，在过去一周用纯语音指挥 GPT-6.3 Astra 与 Codex 做出了一款他自己愿意玩的 Roblox 风格撤离射击游戏，而 Berman 认为 xQc 真正「做对」的不是任何技巧，而是说话的方式——说错不删、想到就说、像对一个真人下达指令。真正的矛盾有两层：一层是「别雕琢提示词」与「术语就是控制力」看似相反、实则各管一段——措辞不再重要，但要知道「全局光照」「关键帧」这样的词才能把意图说具体；另一层是当 OpenAI 的 Thibault 亲手把「swarm」翻译成「最多 128 个子智能体」的全局指令时，同一套玩法对 xQc 是「成本不是因素」，对普通订阅用户则是「一瞬间烧光配额」。读者该关心的因此是三件事：语音输入和「说了不删」为什么在 Berman 看来可迁移；一句口头禅如何被固化为全局指令文件里的默认规则；以及片尾那场没有被解决的争论——xQc 说「谁来造 Unreal」，Berman 则认为 AI 可能连 Unreal 一起造掉。需要先说明的是：本期由 Firecrawl 赞助（口播其 Firecrawl Alexandria 产品、优惠码 Forward Future，约在 [480s–600s] 段末至 [600s–720s] 段开头），赞助内容未写入正文；Berman 团队的 Brian 被多次提及并提供了一条片段；xQc 与 OpenAI 人员的互动均为直播片段，本文未独立核实。

## 信源说明

- 频道与节目：YouTube 频道 Matthew Berman，视频《What xQc Gets Right About AI》，链接 [https://www.youtube.com/watch?v=I_DQY3v5Hfo](https://www.youtube.com/watch?v=I_DQY3v5Hfo) ，发布于 2026-12-15（北京时间下午），时长 20 分 17 秒。
- 形式与身份：单人讲解加播放 xQc 直播片段，无现场嘉宾。主持人 Matthew Berman，身份按频道官方简介与视频内自述（「my team」「on this channel」）核对。片中出现的人物均按主持人介绍或直播自述记录：主播 xQc；Lauren Tan（网名 Potato）；Tharik（Berman 称来自 OpenAI）；Thibault（Berman 称在 OpenAI 负责 Codex 与 ChatGPT）；Daric（给了 xQc 一条建议，人名按转写保留）；Brian（Berman 团队，负责 AI 视频剪辑）。Tharik、Thoric、Daric 三个名字按转写保留，疑有重合，无法确认。
- 赞助披露：本期由 Firecrawl 赞助，口播产品为 Firecrawl Alexandria，优惠码 Forward Future；口播本身未写入正文，本节与「先说结论」均已披露。
- 标题与内容：标题问「xQc 做对了什么」，内容确为 Berman 逐条评价 xQc 的提示方式（开场即称「告诉你们我认为什么是真正有效的」），标题与内容相符；标题是否被 UP 主修改过，无法确认。
- 转写方式与覆盖：英文 ASR 转写，共 11 段（[0s–1217s]）全部覆盖，无空段或受损段；专名已按公开资料校正（见文末 ASR 校正表）。无法确认的专名（Albert Cook、Tharik/Thoric、Lower Lude、Rob Run、Min Claude、Daric、softer factories 等）保留原文并在正文标注疑似。
- 声明：本文为转写整理与归纳，数字与说法归属节目与嘉宾，本文未做独立核实。

## 从刷不到想玩的游戏到自己造一座岛：xQc 的第一条语音提示词（[0s–240s]）

Berman 开场把反差摆在最前面：xQc 是他所说的「全世界最大的主播之一」，却从来没有 vibe coded 过——所谓 vibe coding（氛围编程），指的是不手写代码、只用自然语言向 AI 描述需求、由模型生成并迭代代码的开发方式；片中 xQc 甚至反问「GitHub 是什么」。Berman 称，就是这样一个人，过去一周成了整个 AI 行业讨论的焦点，而且在他看来是在「发明新的提示词技巧」：说一句「swarm it」，意思就是「子智能体开到最多、砰砰砰」——子智能体（subagent）指主智能体为完成子任务再派出的下级智能体；他还有一套叫 Mega Cook 的说法，给自己的提示词做了一个「翻译器」，甚至用身体动作来提示 [0s–120s]。Berman 说他要把所有例子放出来，再讲讲「哪些是真正有效的」。

Berman 交代了起因：xQc 想找一款新游戏玩却找不到，于是决定自己做 [0s–120s]。片中播放了他的第一条提示词：「做一个 Roblox 游戏，是撤离射击（extraction shooter，玩家带装备进地图、搜刮后设法活着撤出的一类射击游戏），有点像 Rob Run 或 Tarkov（指这类游戏的代表作《逃离塔科夫》），但放在一个漂亮、有活力的城市里，有点像 GTA（《侠盗猎车手》系列）；现在只做地图。」Roblox 是一个以玩家自制游戏为核心的平台；从这条提示词看，xQc 要的不是从零写引擎，而是在现成平台上搭出一个能玩的雏形。接下来全是口语化的空间描述：不要复杂的地点，主要是地形、路线、道路，也许放几栋建筑找感觉；主岛「不能只是个圆」，要像模像样，再用桥把它连到更大的区域，「比如 Lower Lude 郊区」[0s–120s]。其中 Rob Run 与 Lower Lude 均按转写保留，前者疑为某款同类游戏的名字、后者疑为游戏内城市地名，无法确认。Berman 感叹「真希望这些智能体能听见他的热情」，并预告后面他对智能体吼叫的片段「非常好笑」。

Berman 特别强调一个事实：xQc 只用语音输入。他认为这「其实是一个非常好的技巧」——让想法自然流出来，边说边纠正自己 [0s–120s]。接着是 xQc 看到第一版游戏的反应：「我的天，它火力全开了！」他看到地图上出现了一座座桥 [120s–240s]。Berman 说，正是在这个节点上 xQc 学会了 swarming，也就是让一大群智能体并行干活；xQc 于是开始放飞：「Swarm，swarm。什么是 swarming？继续 swarm，我要所有东西都 swarm。我有钱买 token，我就 swarm。」Berman 的解读是，xQc 等于拥有无限 token——「你知道他赚很多钱」——所以他的态度是「不管花多少钱，我只要它最大、最好、最快」[120s–240s]。

随后 xQc 开始说 mega cook。Berman 解释，这不过是「尽你所能做到最好」的另一种说法；xQc 的原话是「我要这些团队、这些 AI 伙计，开始在一些车上 mega cook」[120s–240s]。Berman 说他很喜欢这一点：xQc 是在把 AI 当成一个真人来讲话，毫不客气，而这也将发展成后文的「rage prompting」（咆哮式提示），片中的预告是一句「别说话，我在说话」。

这一段最值得记下的是 Berman 对提示词观念的反思。他说，很多几年前入行的人回头看自己的提示词，都在追求「完美的提示词」「正确的词序」，而「现在这些可以忘了」——你需要做的只是告诉 AI 你要什么，「开始说，别去想提示词，就说」[120s–240s]。他放的例子里，xQc 直接用嘴交代了一条完整流水线：去互联网上找真车、下载并归档蓝图、分析蓝图、把它们渲染成 3D 零件导进 Blender、再带着贴图、颜色、漆面样式上传 [120s–240s]。在 Berman 看来，xQc 的价值不在「技巧」，而在示范了一种不对措辞设防、想到哪说到哪的用法——至于这条流水线本身有没有被照单执行，就是下一段的内容了。

## 说错不删、想到就说：Berman 认为「别雕琢提示词」与「妄想式提示」才是可迁移的部分（[240s–480s]）

Berman 接着放了一段最能说明问题的片段。xQc 刚交代完蓝图流水线，立刻改口：「蓝图的事，全忘掉。Albert Cook, Albert Cook.」[240s–360s]——「Albert Cook」按转写保留，疑为 xQc 的口头俚语，含义不明。Berman 指出关键不在他说了什么，而在他「说了但不删」：像这样「不，等等，忘掉我刚说的，我走得太远了，回去」[240s–360s]。Berman 的结论是：你不必过度思考提示词，也不必删掉已经说出的内容，继续往下说就行。

由此 Berman 引出 Lauren Tan（网名 Potato）谈过的「delusional prompts」（妄想式提示）：去提那些你自己都觉得不可能的要求。Berman 称他最近也在这样做，而且「真的有效」——比如对 Astra 说「我想让我的 app 快 10 倍，不是 2 倍，甚至不是 5 倍，是 10 倍」；他的算术很朴素：即便模型只做到 60%、70%、80%，「那仍然是一个巨大的改进」[240s–360s]。这是 Berman 自己的经验之谈，片中没有给出对照数据。

Berman 说，用 AI 做东西最大的乐趣之一就是看它做出来，而 xQc 在这些时刻流露的纯粹快乐让他很开心。片中 xQc 看到屏幕里有个角色在地图上跑动，先是愣住，然后喊出「这家伙在玩这个游戏！」——Berman 解释，他此刻意识到 AI 会一边开发、一边自己点进去玩这个游戏 [240s–360s]。Berman 认为，看一个新手逐步发现 AI 擅长什么，本身就是件很有意思的事。

正因为看直播的人多，Berman 说，观众开始截取直播音频，用 AI 做成动画，想象一个「他真的在和机器人对话」的世界 [240s–360s]。xQc 在片中逐个试听撞击音效：「撞击音效一，垃圾。二，绝对垃圾。三，差。四，不行。」接着他说「我们需要一个新的撞击音效」——转写原文作「bulk sound」，疑似「bonk sound」[240s–360s]。然后是这一段的笑点：xQc 回看自己被做成动画的样子，对 AI 说「愤怒音效一，绝对垃圾；二，绝对垃圾；丢人。你差点要被开除了，小心点」[360s–480s]。Berman 提醒观众，他这是在告诉 AI「你快被开除了」，并回忆「曾有一个很短的时期，威胁你的智能体真的能让它表现更好」，所以 xQc 「差不多就是在做这件事」[360s–480s]。xQc 随后态度一转：「这些怎么这么好？这些其实挺好的」[360s–480s]。

Berman 把接下来的转折称为「精彩」：xQc 想换到 Codex（OpenAI 的编程智能体）。在他看来，这是「一个人学习 AI 的进化过程」——「你可能从一个开始，比如 Claude（Anthropic 的模型），然后想试试别的，看看它们怎么比较」，xQc 正是在这么做 [360s–480s]。xQc 在片中宣布：「现在我要让她成为编排者（orchestrator）。所以你基本得把自己开除，把你的工作交给她。」Berman 解释，他由此开始接触智能体编排：有一个主编排智能体，下面有子智能体和并行，还有「这一层的栈该用哪个模型」的问题 [360s–480s]。

片中随即出现一个所有语音用户都熟悉的场面：xQc 话没说完，AI 就开始接话。「我需要你做一个平滑交接——不，不是你，不。」接着他补一句「抱歉，Maple，我在跟 Claude 说话；对了 Claude，你等下会跟 Maple 对话」[360s–480s]——Maple 在片中是他给某个智能体起的名字。Berman 说这种事他在车里天天遇到：他喊「Hey, Grok」，它开始回答，后排的孩子一说话，它就转去回应孩子，他只能喊「等等，别吵，安静一下」[360s–480s]。Berman 的收束是，xQc 同时也在发展一套自己的语言——Mega Cook、Swarm——「而模型当然会开始学他的意思。他在教它们」[360s–480s]。这句话是 Berman 的推断，但它为下一段埋了伏笔：当 xQc 正式给「swarm」下定义时，远在 OpenAI 的负责人也开始回应了。

## 「swarm」到底是什么：自造黑话、128 个子智能体与 OpenAI 的回应（[480s–720s]）

Berman 说 xQc 之所以能「想说什么就说什么」，是因为他可以发展自己的语言。片中 xQc 给了「swarm」一个近乎仪式感的定义：「Min Claude, we have a code. 当我说 swarm，他就去雇他能找到的最复杂的智能体，召集门徒，做一整桌菜」[480s–600s]——开头的「Min Claude」按转写保留，疑为「Main Claude」（主 Claude），无法确认。Berman 顺带指出一个容易误读的细节：xQc 屏幕上叠着 ChatGPT 语音模式的界面，看起来像是在跟软件说话，实际是在跟 Codex 说话 [480s–600s]。xQc 接着说：「当我说 swarm，他就带着所有兄弟开工。我需要你也能做同样的事。当我说 swarm it，意思就是子智能体开到最多、砰砰砰。」Berman 的评价是「抱歉，这太好了」，并反问观众：「你有没有想过把这句话当提示词？」[480s–600s]

接下来是一段 Berman 显然很有共鸣的片段。xQc 对 AI 说：「别在我说话的时候说话。我是在让你听。」Berman 说这句话他「想过无数次」，但「从没想到真的去冲 AI 吼」，而 xQc 这么做了，他认为「很聪明」[480s–600s]。随后 xQc 跟 Codex 确认：「当我说 swarm，我们就进 cook 模式，明白吗？」Berman 补充说，xQc 一直在想办法让 Codex 起尽可能多的智能体，「因为成本对他不是因素」；而「恰恰就是在这个时候，Thibault 开始在推特上教他怎么做」[480s–600s]。

Berman 在放推文前先给了观众一个警告：「如果你跑这个提示词，你会烧光配额，几乎是一瞬间。」[480s–600s] 然后他介绍了发推的人：Thibault，在 OpenAI 负责 Codex 和 ChatGPT [600s–720s]。推文的内容有两层。第一层是改系统设置：「xQc，在 Codex 里跑这个：改我的系统设置，允许 128 个子智能体，并使用持久模式（persistent mode）」——也就是让智能体会话持续运行、不因一轮对话结束而中断的状态。第二层是写进全局指令文件、长期生效：「如果你真想飞，再加这个：在 Windows 上找到当前生效的全局 Codex 指令文件（Active Global Codex Instructions file，尊重自定义路径和覆盖），追加以下内容——」[600s–720s]。所谓全局指令文件，是指放在用户目录下、对该工具的所有项目都生效的纯文本配置（AGENTS.md 一类），模型每次启动都会先读它，写进去的规则等于给所有会话预设了行为。追加的原文是：「始终主动寻找更快完成任务的方法，只要有好处就并行派生最多 128 个子智能体，不必等待明确请求，也不牺牲质量」[600s–720s]。换句话说，xQc 口头的「swarm」在这里被翻译成了一条默认开启的系统规则。Berman 转述，Thibault 自己也警告：「别在家这么干，孩子们。这会毁掉你的用量。」[600s–720s]

把这段与前面的「我有钱买 token」放在一起看，Berman 想说的重点并不是「人人都该开 128 个子智能体」。他前一句警告配额会在一瞬间烧光，后一句又转述 Thibault 的「会毁掉你的用量」，两层提醒夹着一条足以让任何订阅用户心跳加速的配置。xQc 能这么玩，前提是 Berman 点明的那条：成本对他不是因素。

Berman 说，再往后就是「两个世界相撞」：Lauren Tan（Potato）和 OpenAI 的 Tharik 加入了 xQc 的直播 [600s–720s]。片中他们当场分了工——一人说「我和 Lauren 可以扮演两个角色：Lauren 是『怎么做』，她知道怎么建 software factories（转写为「softer factories」，疑似听错），知道怎么给你想要的动词；我想当你的心理治疗师——你想做什么？」另一人接话：「我觉得你的思路是对的：先做玩法，画面以后再修」[600s–720s]。按上下文，前者应是 Tharik 的口吻、后者更像 Lauren，但转写没有标明说话者，这里只能按语境推断。Berman 的评价是，主播游戏圈和 AI 圈碰到一起，正是他认为 xQc 这么做「会对 AI 产生巨大影响」的原因——「会把很多很棒的新人带进来」[600s–720s]。这是一个预测，片中没有给出数据支撑，但它解释了为什么 OpenAI 的人愿意花时间在一个主播的直播间里。

## Git 是什么、GitHub 是什么：一个新手的补课与「术语就是控制力」（[720s–960s]）

「先做玩法」这条建议立刻见效。xQc 在片中反应过来：「玩法得好，老兄。我没想到这个。我忘了——我在做一个游戏，它是个游戏」[720s–840s]。Berman 说他对此很有共鸣：很多时候乐趣几乎全在「把东西做出来」的过程里，然后才意识到「等等，这东西本身得是好用的」；他自己做游戏时也是「忙着让它好看，忘了它是游戏」[720s–840s]。

Berman 接着用一件事说明 xQc 有多「新」：有人在他直播间的聊天里提到 Git——Berman 解释，这是一种管理代码版本的工具——他从来没听说过 [720s–840s]。更有意思的是 xQc 怎么处理这个陌生的词。片中他对 AI 说：「重新校准、重新稳定，然后回去干活。工位要坐满，人人有活干。如果还有空位、电脑还能扛更多负载，就加更多智能体。趁我发火之前把『血汗工厂』重新填满。然后装上或运行 Git，管它是什么——据说对负载更好。做那个 Git 的事，我不知道它是什么，但就这么做」[720s–840s]。Berman 的点评是：「Git 跟负载没关系，也许有一点间接关系，但没关系。」在他看来，重要的是 xQc 会继续学下去；紧接着 xQc 又问：「GitHub。Chat，那是什么？是个文件？是个代码？」[720s–840s]——GitHub 是基于 Git 的代码托管与协作平台，片中 xQc 显然把它和 Git 当成了两个不相干的东西。

正因为他不懂术语，Lauren 在直播里给的建议才显得关键。Berman 转述她的原话：「如果你知道该用的词，你就可能有更多的控制。你现在的提示词很好，但很高层——你谈的是目标。当你想具体一点，比如说『我想做全局光照（global illumination）』，你知道这个词，但别的东西可能有别的术语」[720s–840s]。Berman 说这一点对他自己也「非常有意思」，并且归功于团队的 Brian。

Brian 的领域是 AI 视频剪辑。Berman 解释，Brian 的工作方式「不是把原始素材丢进去、另一头出来一个完美成片」——他仍然在提示 AI 剪辑，但他懂剪辑的全部术语：关键帧、各种缩放方式，所以能非常高效地说清楚自己要什么 [840s–960s]。Berman 认为这正是 Lauren 要 xQc 做的事：目标层面的提示谁都会说，但只有掌握了领域词汇，才能把「我要它好看」变成「我要这种缩放、那种关键帧」。他此前在本频道专门讨论过 [AI 剪辑解决了什么、没解决什么](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-ai-video-editing-fable-52-scarlet-creative-director/)，这次他把同一条规律搬到了游戏开发上。

xQc 的反应是他一贯的风格：听到一个好点子就立刻把它变成一个可以交给 AI 的任务。片中他说：「你这么说我就有想法——要是我把所有好的提示词收起来，给自己做一个翻译器，把我扔进去的那些乱语翻译成『哦，他说的是这个垃圾，他大概意思是这个我们知道怎么操作的好词』，那它就把我翻译成一个好的提示者」[840s–960s]。这个「翻译器」就是 Berman 开场提到的那个：不是人去学术语，而是让 AI 在人和模型之间做一层术语映射。它只是一个当场冒出的想法，片中没有展示成品。

Berman 接着放了另一条建议，称来自 Daric（转写如此，疑与 OpenAI 的 Tharik 是同一人，无法确认）：「把自己玩游戏的画面录下来，指着东西说『这是我要的，这是我不要的』」，这样不必口述，AI 可以看完整个视频再修改 [840s–960s]。Berman 说 xQc 把它扩展了一步。几小时后，xQc 想让游戏里的角色按一种很具体的方式移动，用文字怎么都说不清楚，于是他说：「我可以录。这是我，我当攻击者。现在我做一个动作，我要他做出来。当我在游戏里按 shift 键，我要他翻滚。像这样」[840s–960s]。他就这样对着摄像头做了一遍翻滚——至于结果如何，Berman 特意卖了个关子：「他还不知道行不行。」

## 用身体当提示词、再把自己「解雇」：Berman 谈这一周的进展与他没把握的部分（[960s–1217s]）

答案在下一段揭晓。xQc 上传了那段录下自己翻滚的视频——Berman 特意说明「他还不知道行不行」——随后直播间里爆出：「我的天！我的天！太辉煌了，兄弟。」[960s–1080s] Berman 说他「从没想到可以这么做」。在他看来，这不只是做游戏时动动身体的事：同样的思路在应用软件里也成立——「指着界面里的某个东西说『把这个挪到这儿』，或者『让它像这个东西一样』」，用指示代替描述，他认为这是一种「很棒的提示技巧」[960s–1080s]。

xQc 自己又往前推了一步：「为什么只做一个动作？」但紧接着他说了一段 Berman 显然没预料到的话：「伙计们，这事儿有点怪。我觉得我在为它工作，而我买这个程序本来不是为了让它给我派活。整个意义在于它该为我工作。我是个人类，却在工作、在跟一个机器人一起工作，感觉有辱尊严。就是有点不对劲。」[960s–1080s] Berman 解释了这句话的来由：xQc 当时真的在办公室里把每个动作挨个做一遍、录下来，再让 AI 做进游戏里；片中这一刻他正要录待机动画（idle animation），「来了，来了，第一条……好，切」，接下来就是 AI 看着这段录像把它复现到游戏里 [960s–1080s]。换句话说，人从写代码的人变成了动作示范员——这恰恰是 xQc 说「有辱尊严」的那层意思。

这段插曲把 Berman 引到了他频道常谈的话题：经济与就业。他先声明「我不知道这些事」，然后提出一个问题：如果有个开发者、程序员，把该做的工作都做完了，AI 从他身上学会了他能做的一切，「然后它说『我不需要你了，再见』——那不就是把自己解雇了吗？」[960s–1080s]、[1080s–1200s] 注意这是 Berman 的提问，不是他的结论。片中直播间的回答分成两派。xQc 直接否定：「不。比如说，谁来造 Unreal？谁来造 Roblox？」[1080s–1200s]——Unreal 指虚幻引擎这一层游戏引擎，Roblox 在这里指的也是底层平台而非某一款游戏。按上下文应是 Lauren 的声音接着说：普通用户将来能给自己造游戏和软件，但用的仍是工程师造的东西 [1080s–1200s]。Berman 对此直言「我认为她这可能不对」：谁来造 Unreal？「AI 可能会造 Unreal，甚至可能你根本不需要 Unreal。」他说自己见过一些「最不可思议的演示」——照片级真实的 3D 世界，AI 直接用 C 语言写的，不需要 Unreal [1080s–1200s]。他用的词是「可能」，这是推测而非验证过的结论。

被 Berman 称作 Thoric（转写如此，疑与 OpenAI 的 Tharik 为同一人）的人随后打了个圆场：Lauren 说的只是将来还会不会有「软件工程师」这个岗位，还是更多由游戏设计师、销售这些人来做软件工程 [1080s–1200s]。Berman 的收口是：「我们拭目以待。很难说会怎样，但肯定会有越来越多的人能做出东西，这会很爽。」[1080s–1200s] 这场争论没有被解决——xQc 相信工具层永远需要工程师，Berman 认为连工具层本身也可能被 AI 重写，而 Berman 自己也承认「很难说」。

回到 xQc 本人，Berman 用一周做标尺：一周前 xQc 还在刷 Steam、找不到想玩的游戏；一周之内他做出了自己真正喜欢玩的东西——Berman 称它们「确实是好游戏」——而「他才刚刚一周，还在搞明白 Git，还在找该用的术语，但在进步」[1080s–1200s]。Berman 显然被这段过程感染，他建议观众假期把这些片段放给家人看：「跟你的爸爸说，让我看看你的高尔夫挥杆，我录下来，把你放进我正在做的游戏里。」他说你能想出「一百万个主意」，并对 AI 继续走向主流表示兴奋 [1080s–1200s]。

视频最后一段是 Berman 团队的 Brian 发来的片段：xQc 站在公园里，对着手机喊「继续 swarm，我要所有东西都 swarm」——Berman 解释，那部手机连着 Codex [1080s–1200s]、[1200s–1217s]。他的评语是：「这基本上就是我整个周末的样子，只是不喊。」[1200s–1217s] 他补了一句：xQc 整个过程用的是 Astra 6.3，而他对这个模型的完整评测（[GPT-6.3 Astra 让 OpenAI 绝对回来了](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-6-3-astra-openai-is-back/)）在另一支视频里 [1200s–1217s]。一支二十分钟的视频，就这样把一个从未 vibe coded 的主播、一个 OpenAI 的负责人和一场关于「谁来造 Unreal」的争论，串在了同一条直播时间线上。

## 这期节目意味着什么

从行业角度看，这期视频记录的与其说是一种提示词技巧，不如说是一次用户群扩容的现场演示：一个不写代码、不懂 Git、只在直播里说话的人，一周内做出了自己愿意玩的游戏，而 OpenAI 负责 Codex 的人亲自在推特上教他怎么把一句口头禅写进全局指令文件。Berman 据此预测 xQc 这么做会把大量新人带进 AI，这个预测片中没有证据支撑，但门槛的变化是实在的——当语音输入、视频示范和全局指令文件凑齐，AI 编程的入口从「会写代码」移到了「会说清楚要什么」，而「会说清楚要什么」又绕回了 Lauren 的那条提醒：你得知道那个词。

对读者来说，更稳妥的读法是把这期节目当作观察笔记而不是操作指南。xQc 的「swarm」之所以能成立，前提是 Berman 点明的那条——成本对他不是因素；Thibault 和 Berman 两人连续两次警告配额，说明目前这套玩法的边界其实是账单。真正可以带走的是几件不花钱的事：说错不删、把目标定高、学会几个领域术语、必要时直接演示给人看。至于片尾那场「谁来造 Unreal」的争论，Berman 自己的措辞是「可能」和「很难说」——这更像一个值得持续追踪的问题，而不是这期节目已经给出的答案。

## 行业机制与启发

以下五条链条均以片中时间段为依据；标注「推断」的部分是本文的归纳，节目本身没有这样说。

**一、语音输入加「说了不删」：提示词的「雕琢」价值下降**

- 变化/信号：xQc 全程只用语音，说错不删、继续往下说 [0s–120s]、[240s–360s]；Berman 称几年前入行的人追求的「完美提示词、正确的词序」「现在可以忘了」，只需告诉 AI 你要什么 [120s–240s]。
- 直接原因（推断）：模型对长段口语上下文的容错与自我纠错能力提高，用户不必在输入端压缩、修剪表达。
- 谁获得/失去：获得方是不会写代码但有明确目标的人——xQc 一周内做出自己愿意玩的游戏 [1080s–1200s]；失去方（推断）是以「提示词话术」为核心卖点的内容与工具，它们的差异化被稀释。
- 二阶影响：AI 编程的用户群从「会写代码」扩到「会说清需求」；需求表达能力和领域词汇相对升值（与第四条衔接）。
- 未来观察指标：语音/多模态输入在编程智能体使用中的占比；非程序员首次做出可玩原型所需的时间。
- 对读者的启发：别在措辞上卡住，先说目标、边说边改；但要知道 Berman 的「别雕琢」是经验之谈，片中没有对照。

**二、自造触发语 → 全局指令文件：成本从「按 token」变成「按雄心」**

- 变化/信号：xQc 说「swarm」即「子智能体开到最多」[0s–120s]、[480s–600s]；Thibault 在推特上教他把「最多 128 个子智能体并行」写进 Windows 上的全局 Codex 指令文件，并启用持久模式 [600s–720s]。
- 直接原因（推断）：口头触发语只在当前会话有效，写进全局指令文件后成为所有会话的默认行为——这正是 Thibault 建议「第二层」的用意。
- 谁获得/失去：获得方是算力预算不敏感的重度用户——xQc「我有钱买 token」[120s–240s]，Berman「成本对他不是因素」[480s–600s]；失去方是按量计费的普通订阅用户——Berman「一瞬间烧光配额」[480s–600s]，Thibault「会毁掉你的用量」[600s–720s]。
- 二阶影响（推断）：并行度成为新的消费分层维度；厂商可能被迫把「预算/配额控制」做成一等公民。
- 未来观察指标：OpenAI 等是否推出子智能体数量上限、预算上限或更明确的并行计费说明；社区对「128 子智能体」配置的实际用量反馈。
- 对读者的启发：可以把个人口头禅固化为指令，但先想清楚账单；可迁移的是「用一个词触发一套流程」的思路，不是 128 这个数字。

**三、主播直播 AI 编程 → 从业者下场：AI 产品的「可表演性」**

- 变化/信号：xQc 直播里 AI 边开发边点进去玩 [240s–360s]；观众截取音频做成 AI 动画二创 [240s–360s]、[360s–480s]；Lauren Tan 与 Tharik 加入直播、Thibault 在推特上教他 [480s–600s]、[600s–720s]；Berman 称这是「两个世界相撞」，预测会带来大量新人 [600s–720s]。
- 直接原因（推断）：主播的受众规模提供了 AI 产品罕见的主流曝光入口，而直播的即时反应让「AI 在做事」变得可看。
- 谁获得/失去：获得方是 AI 厂商（主流受众的展示橱窗）与非技术观众（看得见的学习曲线）；失去方（推断，片中无证据）是传统编程教程作者的注意力份额。
- 二阶影响：AI 产品设计可能更重视「过程可见」——ChatGPT 语音模式叠在 Codex 上 [480s–600s]、手机远程连着 Codex 在公园里指挥 [1080s–1200s]、[1200s–1217s]。
- 未来观察指标：是否有更多非技术主播跟进同类直播；厂商是否为主播场景提供专门的语音、远程或展示功能。
- 对读者的启发：学 AI 的最短路径之一，可能是看一个水平相近的人当众试错，而不是看专家的成熟演示。

**四、术语即控制力、翻译器与身体示范：领域知识重新升值，示范成本落到人身上**

- 变化/信号：Lauren 称「知道该用的词」才有更多控制，以全局光照为例 [720s–840s]；Berman 以团队 Brian 懂关键帧、缩放术语为例 [840s–960s]；xQc 提出给自己做一个「翻译器」，把乱语映射成术语 [840s–960s]；Daric 建议录视频指着说，xQc 扩展为用身体做动作（按 shift 键翻滚）[840s–960s]、[960s–1080s]。
- 直接原因（推断）：自然语言提示的上限在于用户能否「指称」想要的东西；术语和视频示范都是比口语更高带宽的指称方式。
- 谁获得/失去：获得方是领域专家（懂剪辑术语的 Brian、懂玩法的主播），他们相对纯新手获得控制力优势；失去方（推断）是只会说「好看一点」的用户。
- 二阶影响：提示词能力从「会写咒语」变成「领域词汇量加示范素材」；同时示范成本转移到人身上——xQc 说「我觉得我在为它工作……有辱尊严」[960s–1080s]。
- 未来观察指标：屏幕录制、摄像头动作作为提示输入的产品化程度；「翻译器」类术语映射层是否成为智能体内置功能。
- 对读者的启发：花时间学五到十个领域术语，可能比学五十条提示词模板更能提高控制力；能演就别硬描述。

**五、「解雇自己」之争：工具层会不会也被 AI 重写**

- 变化/信号：Berman 问开发者会不会「解雇自己」[960s–1080s]、[1080s–1200s]；xQc 反问「谁来造 Unreal、谁来造 Roblox」；按上下文为 Lauren 的发言称普通用户会用工程师造的工具；Berman 称「AI 可能会造 Unreal，甚至不需要 Unreal」，并称见过 AI 用 C 写的照片级 3D 世界；Thoric 补充说问题在于将来还有没有「软件工程师」这个岗位；Berman 收口「很难说」[1080s–1200s]。
- 直接原因（推断）：AI 从示范中学习的能力正在向上游（引擎与工具）延伸。
- 谁获得/失去：获得方是能直接用自然语言产出应用的人；可能失去方（推断，三方均未验证）是中间层工具与引擎厂商的护城河。
- 二阶影响（推断）：职业边界重组——游戏设计师、销售等人开始做软件工程；工具层的价值从「提供能力」转向「提供可被 AI 调用的能力」。
- 未来观察指标：是否出现不依赖传统引擎、由 AI 原生生成的运行时；Berman 所称「AI 用 C 写的 demos」能否产品化。
- 对读者的启发：把 Berman 的「可能」当作待验证的假设，而不是这期节目的结论。

## 参考来源

- 节目页：Matthew Berman，《What xQc Gets Right About AI》，YouTube，[https://www.youtube.com/watch?v=I_DQY3v5Hfo](https://www.youtube.com/watch?v=I_DQY3v5Hfo) （发布于 2026-12-15，时长 20 分 17 秒）。
- 站内相关（Berman 往期）：[从 Astra 6.2 差评到「主动得吓人」：Matthew Berman 称 GPT-6.3 Astra 让 OpenAI 绝对回来了](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-6-3-astra-openai-is-back/)；[AI 剪辑解决了什么、没解决什么：Matthew Berman 称视频剪辑正重演编程行业一年前的变化](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-ai-video-editing-fable-52-scarlet-creative-director/)。
- 身份核对依据：频道官方简介与视频内自述（主持人与 Brian 的「my team」、Thibault「负责 Codex 与 ChatGPT」、Tharik「来自 OpenAI」均为片中说法）；Thibault 的推文、xQc 的直播原片与 Lauren Tan 的发言未另行检索。
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| XQC | xQc | 主播 xQc 的通用写法 |
| hey, Astro, I want | hey, Astra, I want | OpenAI 模型名 Astra |
| Tebo who runs | Thibault who runs | OpenAI Codex 负责人 Thibault Sottiaux（读音 Tee-bo；站内同写法 Thibault） |
| Tebow started tweeting | Thibault started tweeting | 同上，Thibault |
| connected to Cody's | connected to Codex's | OpenAI Codex |
| And Tebo even warns | And Thibault even warns | 同一人：紧接上文「Thibault who runs Codex and ChatGPT at OpenAI」的推文，与已校正的 Tebo→Thibault 指同一人（读音 Tee-bo，站内同写法 Thibault） |
| Astra six point three | Astra 6.3 | 口播数字转写，模型名 GPT-6.3 Astra（站内同写法） |
| she knows how to make softer factories | 保留原文 | 保留原文；疑为 software factories（语境为讲 Lauren 知道「怎么做」），无法确认 |
| We need a new bulk sound | 保留原文 | 保留原文；上文逐条试听「Hit bonk one…」，疑为 bonk sound，无法确认 |
| Jet, why are these so good | 保留原文 | 保留原文；疑为「Yo, these」一类口语起句，无法确认 |
| Cupid calls already | 保留原文 | 保留原文；xQc 口播，含义不清，无法确认 |
| So I said get this, and it actually helped | 保留原文 | 保留原文；疑为「Git this」（与 Git 谐音），无法确认 |
| Albert Cook | 保留原文 | 保留原文；xQc 口播俚语，含义不清 |
| Tharik | 保留原文 | 保留原文；人名/账号名无法核实 |
| Thoric | 保留原文 | 保留原文；与上文 Tharik 疑为同一人，拼写无法核实 |
| Lower Lude | 保留原文 | 保留原文；疑为游戏内城市地名 |
| Rob Run | 保留原文 | 保留原文；游戏名无法核实 |
| Min Claude, we have a code | 保留原文 | 保留原文；疑为「Main Claude」，无法确认 |
| Daric | 保留原文 | 保留原文；人名无法核实 |

## 转写原文（修正版）

[0s - 120s]

His name is xQc, and he's one of the biggest streamers in the world. He's never vibe coded. GitHub. What is that? Yet over the past week, he is all the AI industry can talk about. He's literally inventing new prompting techniques. When I say swarm it, it means subagents out the wazoo, bang, bang, bang. People like Tharik and Potato are jumping on stream with him. Even Tebo is tweeting at him. He's been experimenting with swarms. He has this technique called Mega Cook. Mega cooking on some cars. He comes up with a translator for his own prompts, and he's prompting with his own body movement. It is crazy. So what's actually working here? I'm going to show you all of the examples and tell you what I think is actually good. And this all started when he was trying to find a new game to play and couldn't. And he decided to build his own. All right, check out this clip. This is his very first prompt. I want you to make a Roblox game. It's an extraction shooter, a little bit like Rob Run or Tarkov, but it's going to be in a nice, vibrant city, a little bit like GTA, right? But I want to focus only on the map for now. I really wish the agents could actually hear his enthusiasm. You'll see when he actually starts yelling at his agents, and it's hilarious. No elaborate locations, just mostly the terrain, mostly the routes, the roads, maybe some buildings to get an idea, maybe the main island. I want it to be an island, but not just a circle, a nice little island. But then, bridges will link it to other, more bigger areas that are kind of the main other areas, right? Like the Lower Lude suburbs, right? And make no mistakes. He only uses voice input. This is actually a really good technique. Just like kind of let your thoughts flow, correct yourself.

【译】他叫 xQc，是全世界最大的主播之一。他从来没做过氛围编程。"GitHub？那是啥？"然而过去一周，整个 AI 行业都在谈论他。他简直是在发明新的提示技巧。"当我说 swarm it，意思就是子智能体多到爆，砰、砰、砰。"像 Tharik 和 Potato 这样的人都跳进他的直播一起玩。连 Thibault（原文转写 Tebo）都在推特上给他留言。他一直在试验"蜂群"。他有个技巧叫 Mega Cook。"给我 Mega cooking 一些车。"他给自己的提示词搞了一个翻译器，而且他在用自己的身体动作来提示。太疯狂了。那这里到底什么才是真正管用的？我要把所有例子都放给你看，并告诉你我觉得什么才是真正好的。而这一切始于他想找一款新游戏玩却找不到，于是他决定自己做一款。好，来看这段片段。这是他的第一个提示。"我想让你做一个 Roblox 游戏。是撤离射击类，有点像 Rob Run 或 Tarkov，但背景要是一座漂亮、有活力的城市，有点像 GTA，对吧？但现在我只想先把注意力放在地图上。"我真希望智能体真的能听到他的热情。等你看到他冲着智能体大喊的时候，特别好笑。"不用做复杂的地点，主要就是地形，主要是路线、道路，也许放一些建筑找找感觉，也许做那个主岛。我想它是一座岛，但不只是一个圆圈，要是一座漂亮的小岛。然后桥梁把它和其他更大的区域连起来，那些算是其他主要区域，对吧？比如 Lower Lude 郊区，对吧？"而且别搞错，他只用语音输入。这其实是个非常好的技巧。就是让思路自然流淌，边说边纠正自己，

[120s - 240s]

As you go, all right. And so this is him reacting to the first version of the game. Oh my God, it's cooking hard! Yeah, look, it's got a bunch of different bridges. It's cooking. And so at this point, he learns about swarming, which means using a bunch of agents in parallel. And he just starts letting go and just saying, "Swarm, swarm. Let's watch. " Yeah, lift the swarm. What is swarming? Keep swarming. I want everything swarmed. I have the money for the tokens. I just swarm. So yeah, keep swarming. Go swarm, swarm. He basically says it. He has unlimited tokens because you know he makes a lot of money, and he just says, "Let's go. I don't care how much this costs. I just want it the biggest, best, fastest as possible. " And so then he talks about mega cook, which you know it's just a way to say do the best work you possibly can. I want these teams, these AI guys, to start mega cooking on some cars. I really like this. He's talking to AI as though it were a real person. Just you know, mega cooking, and he doesn't hold back. This is what is going to develop into rage prompting, which you're going to see in a minute. Don't speak, but I'm speaking. And so a lot of us who started in AI a few years ago look at our prompts and we try to craft the perfect prompt and use the correct series of words. You could just forget that at this point. All you need to do is tell AI what you want. Just start telling it and don't think about the prompt. Just talk. You're going to go on the internet. You're going to find real cars. Okay, you can see he's already starting to rage. You're going to download and catalog blueprints, analyze the blueprints, and start rendering the blueprints into real parts into 3D into Blender, and then upload them with textures, with um, with with with colors, paint styles, all that. Okay, about what's

【译】——边走边改，好。这是他对游戏第一版的反应。"我的天，它火力全开地在干！""耶，看，它有一堆不同的桥。""在做了。"到这时，他了解到了"蜂群"，意思就是并行使用一大堆智能体。然后他就开始放飞，直接说："Swarm，swarm。我们看。"耶，上蜂群。什么是 swarming？继续 swarm。我要所有东西都 swarm。我有钱买 token。我就 swarm。所以耶，继续 swarm。去 swarm，swarm。"他基本就是这么说的。他有无限 token，因为你知道他赚很多钱，他就说："走起。我不管这要花多少钱。我只要它尽可能最大、最好、最快。"然后他谈到了 mega cook，你知道，这就是"尽你所能做到最好"的一种说法。"我要这些团队，这些 AI 家伙，开始 mega cooking 一些车。"我真的很喜欢这一点。他在跟 AI 说话，就像它是真人一样。就是，mega cooking 啊，而且他毫不保留。这将发展成"咆哮式提示"，你马上就会看到。"别说话，我在说话呢。"我们很多几年前入行 AI 的人，看着自己的提示词，试图打造完美的提示、用上正确的词序。到这一步你可以把那套全忘了。你只需要告诉 AI 你想要什么。直接开始说，别想什么提示词。就说。"你要上互联网，你要找到真实的车。"好，你可以看到他已经开始上火了。"你要下载蓝图并分类编目，分析蓝图，然后把蓝图渲染成真实零件、做成 3D、放进 Blender，然后带贴图上传，带，呃，带、带、带颜色、喷漆风格，所有这些。好，关于什么——

[240s - 360s]

About the blueprints, forget all about that. Albert Cook, Albert Cook. Okay, he like says something, but he doesn't delete it. He just continues. He's like, actually, no, no, hold on, forget that. Forget what I just said. I went too far. Let's go back. You don't have to overthink your prompts. You don't have to delete stuff. Just keep going. Lauren Tan, also known as Potato, talked about delusional prompts, meaning you should prompt things that you don't even think are possible. And I've been doing this lately, and it really has been working. Like, hey, Astra, I want you to find a way to make my app ten times faster. Not two times faster. Not even five times, but ten times faster. And so, even if it gets sixty, seventy, eighty percent of the way there, that is still a massive improvement. And so, you really should be having delusional prompts. And so, one of the biggest joys of using AI to build anything is just watching it build and seeing the results and the kind of pure joy coming off of xQc in these moments makes me so happy. Watch this. What? What are we playing out there? What is this guy doing here? Oh my god! This guy is playing the game. So he's realizing that AI is actually going to go and click through and play the game as it's developing the game. It's so awesome to watch somebody new to AI learn all of the different things that AI is really good at and does. And this is where it starts to get awesome. Since so many people are watching his streams, they start to take the audio clips from the stream and then they're making using AI animations of like this imaginary world in which he's actually talking to a robot. So let's watch. Get the microphone on it, and we're going to go through the through the sounds. Okay. Okay, I'm going through the sounds. Hit bonk one, garbage. Hit bonk two, absolute garbage. Hit bonk three, bad. Hit bonk four, not good.

【译】——关于蓝图，那玩意儿全忘了。Albert Cook（原文，转写疑似口误俚语），Albert Cook。"好，他说了点什么，但他不删。他只是继续。他就说"实际上，不不，等一下，忘掉那个。忘掉我刚说的。我说过头了。我们回去。"你不必过度琢磨你的提示词。你也不必删东西。继续往下说就行。Lauren Tan，也叫 Potato，谈到了"妄想式提示"，意思是你应该提一些连你自己都觉得不可能的要求。我最近一直在这么做，而且真的管用。比如，"嘿，Astra，我想让你想办法让我的应用快十倍。不是快两倍。甚至不是快五倍，而是快十倍。"所以，就算它只做到了六成、七成、八成，那仍然是巨大的改进。所以，你真的应该用妄想式提示。而用 AI 构建任何东西最大的乐趣之一，就是看着它构建、看着结果，而 xQc 在这些时刻散发出的那种纯粹的喜悦让我特别开心。看这个。"什么？我们那边在玩什么呢？这家伙在这儿干什么？我的天！这家伙在玩这个游戏。"所以他意识到，AI 真的会去点击、试玩这个游戏——就在它开发这个游戏的同时。看着一个 AI 新手学会 AI 真正擅长和会做的各种事情，真是太棒了。而从这里开始就变得精彩了。因为这么多人看他的直播，大家开始把直播里的音频片段抠出来，然后用 AI 做动画，想象出一个他真的在和机器人对话的世界。来看看。"把麦克风对准它，我们来过一遍这些音效。好。好，我在过音效。撞击音效一，垃圾。撞击音效二，纯垃圾。撞击音效三，烂。撞击音效四，不行。

[360s - 480s]

We need a new bulk sound. Oh my god, that's so funny! This is a great animation. Okay, and then of course, because this is the entire world of streaming, he watches the animation back and reacts to it. Angry one is absolute garbage. Angry two, absolute garbage. Uh, embarrassing. You're almost about to get fired, so be careful. And remember, he's telling the AI that you're about to get fired. Do you remember there was a brief period of time when threatening your AI agent actually made it perform better? So that's like kind of what he's doing. You're going to get fired. Angry three. Jet, why are these so good? Jet, these are actually pretty good. So then he wants to switch to Codex, and this is brilliant. This is the evolution of somebody learning about artificial intelligence. You probably start with one like Claude, then you want to try something else, see how they compare. That's what he's doing now. Now I want her to become the orchestrator, right? So you pretty much have to fire yourself and give your job to her. And now he's starting to learn about agent orchestration and having a main orchestrator agent, having sub agents and parallelism, and which model you should use for what part of that stack. And I need you to do a smooth transition. No, not you. No. And how many times has that happened to you, where you're talking and it starts saying something, and like, wait, no, I wasn't finished, or no, no, no, I wasn't even talking to you. Um, sorry, Maple, I'm talking to Claude. Uh, yeah, Claude, you're going to be talking to Maple, by the way. So yeah. This happens to me, by the way, all the time in my car. I'll say like, "Hey, Grok," and it'll start replying to me, and then maybe like my kid in the back seat will talk, and it'll interrupt and start answering them. I'm like, "Wait, no, no, be quiet for a second." And so he's developing this language too, like Mega Cook and Swarm, and of course the models start to learn what he means by that. He's teaching.

【译】我们需要一个新的撞击音效（原文「bulk sound」，转写疑似 bonk sound）。""我的天，太好笑了！"这动画做得太棒了。好，然后当然，因为这就是直播世界的全貌，他回头看了这段动画并做出反应。"生气音效一是纯垃圾。生气音效二，纯垃圾。呃，难为情。你快被开除了，小心点。"记住，他是在跟 AI 说"你快被开除了"。你还记得曾有一小段时间，威胁你的 AI 智能体真的能让它表现更好吗？所以他做的差不多就是这个。"你要被开除了。生气音效三。""天哪，这些怎么这么好？天哪，这些真的挺不错的。"然后他想换成 Codex，这很聪明。这就是一个人学习人工智能的进化过程。你可能从一个比如 Claude 开始，然后想试试别的，看看它们比起来怎么样。他现在就是这么做的。"现在我想让她成为编排者，对吧？所以你基本上得把自己开掉，把你的工作交给她。"现在他开始了解智能体编排：要有一个主编排智能体，要有子智能体和并行，还要知道这套栈的每个部分该用哪个模型。"我需要你做一个平滑的交接。不，不是你。不。"这种事你遇到过多少次？你正在说话，它开始说话了，然后——等等，不，我还没说完；或者不不不，我根本不是在跟你说话。"呃，抱歉，Maple，我在跟 Claude 说话。呃，对，Claude，顺便说一下，你接下来会跟 Maple 对话。就这样。"顺便说一句，这种事在我车里一直发生。我会说"嘿，Grok"，它就开始回答我，然后可能我孩子在后座说话，它就打断并开始回答孩子。我就说"等等，不不，先安静一下"。所以他也在发展这套语言，比如 Mega Cook 和 Swarm，当然模型也开始学会他这些词的意思。他在教——

[480s - 600s]

Them and so he can develop his own language. He gets to just say whatever he wants. So here it is. Min Claude, we have a code. When I say swarm, he hires the most sophisticated agents wherever he can find them. He assembles the disciples and he cooks an entire meal. By the way, you can see right here he has ChatGPT voice mode overlaid on his computer, so it looks like he's just talking to his software, but he's actually talking to Codex. When I say swarm, he just gets to work with all of the boys. I need you to be able to do the same thing. When I say swarm it, it means subagents out the wazoo, bang, bang, bang. Sorry, this is so good. I want subagents out the wazoo, bang, bang, bang. Have you ever thought about using that as a prompt? Everybody's in line. Cupid calls already. Don't speak when I'm speaking. I am asking you to listen. Don't speak when I'm speaking. I can't tell you how many times I've thought that. I didn't think to actually go yell at my AI about it, but this is brilliant. Um. So when I say swarm, we're going cook mode. Understand? Mm-hmm. When I say swarm, we're going cook mode. By the way, he keeps trying to get Codex to spin up as many agents because cost is not a factor to him. And it was right around this time that Thibault started tweeting at him to show him how to do this. Now I'm going to show you it, but I will also give you a warning. If you do this prompt, you will burn your quota. It will be almost instant. So just keep that in mind. Every week there seems to be a new model dropping, but the benchmarks only tell part of the story. Not how it actually feels to use the model. Here's a trick. Ask your agent to look at your last few sessions and figure out what you actually use AI for. Then have it use Firecrawl Alexandria to pull the latest benchmarks, pricing, and open weights for every new model, and to build you a personal leaderboard. Firecrawl Alexandria gives your agent data from over 7,000 tools from 12.

【译】——它们，这样他就能发展出自己的语言。他想到什么就说什么。所以就是这里。"Min Claude（原文，转写疑似 Main Claude 主 Claude），我们有暗号。当我说 swarm 的时候，他会去雇他能找到的最厉害的智能体。他把门徒召集起来，做一整桌大餐。"顺便说一下，你可以在这里看到他把 ChatGPT 语音模式叠加在电脑屏幕上，所以看起来他像是在对着软件说话，但其实他是在跟 Codex 说话。"当我说 swarm，他就直接带着所有兄弟开工。我需要你也能做同样的事。当我说 swarm it，意思就是子智能体多到爆，砰、砰、砰。"抱歉，这太妙了。"我想要子智能体多到爆，砰、砰、砰。"你有没有想过把这句话当提示词用？"所有人都各就各位。原文（转写疑似「队列调用已就绪」之类，Cupid calls already）。我说话的时候别说话。我是在要求你听。我说话的时候别说话。"我没法告诉你我有多少次这么想过。我没想到要真的去冲我的 AI 吼出来，但这太妙了。呃。"所以当我说 swarm，我们就进 cook 模式。明白吗？嗯哼。当我说 swarm，我们就进 cook 模式。"顺便说一句，他一直在设法让 Codex 启动尽可能多的智能体，因为成本对他来说不是问题。而正是在这个时候，Thibault 开始在推特上给他留言，教他怎么做。我现在就放给你看，但我也要给你一个警告。如果你用了这个提示，你会烧光你的用量配额。几乎是瞬间的事。所以记住这一点。每周似乎都有新模型发布，但基准测试只讲了故事的一部分——不是实际使用模型的感受。这里有个技巧。让你的智能体查看你最近几次会话，弄清你实际上用 AI 做什么。然后让它用 Firecrawl Alexandria 拉取每个新模型的最新基准测试、价格和开放权重，并给你建一个个人排行榜。Firecrawl Alexandria 为你的智能体提供来自 12

[600s - 720s]

1200 plus different providers, all through one single connection. This is the easiest way to give your agent live, real internet data. One-click install into your favorite AI, including ChatGPT, Claude, Gemini, and any open-source model you want. So click the link or visit firecrawl.dev/ff and get a thousand free credits using the promo code Forward Future, applied automatically through that link down below. Thanks again to Firecrawl. So here's Thibault who runs Codex and ChatGPT at OpenAI. xQc, run this in Codex. Change my system settings to allow 128 subagents and to use persistent mode. And then, if you really want to fly, do this too. On Windows, locate the Active Global Codex Instructions file, respecting custom paths and overrides. Append the following: Always proactively look for ways to complete tasks faster by spawning up to 128 subagents in parallel whenever beneficial, without waiting for explicit requests or sacrificing quality. And Thibault even warns, "Don't do this at home, kids. This will destroy your usage." And then Lauren Tan, also known as Potato, and Tharik from OpenAI joined xQc stream. And this is like two worlds colliding, and it's incredible. We have the streamer gamer world and the AI world, and this is why I think xQc doing this is going to be massive for artificial intelligence. It's going to bring so many awesome new people in. Between me and Lauren, I think we can play two roles. Okay, so I think Lauren is like how you do something. Like she's like, you know, she knows how to make softer factories. She knows how to like, you know, get you the verbs of what you want. I I want to be your therapist. You mean I want to be like, what do you what do you want to make? You know? No, I think I think you had the right approach there. Like you you focus on the gameplay first, right? And and and the graphics for whatever. Then you can fix the graphics later.

【译】——1200 多家不同提供商、全部通过一个单一连接的数据。这是为你的智能体提供实时真实互联网数据的最简单方式。一键安装到你最喜欢的 AI 里，包括 ChatGPT、Claude、Gemini，以及任何你想要的开源模型。所以点击链接或访问 firecrawl.dev/ff，用优惠码 Forward Future 领取一千个免费额度，通过下方那个链接会自动应用。再次感谢 Firecrawl。这位是在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault。"xQc，在 Codex 里运行这个。修改我的系统设置，允许 128 个子智能体，并使用持久模式。然后，如果你真的想飞起来，再加上这个。在 Windows 上，找到当前生效的全局 Codex 指令文件（Active Global Codex Instructions file），注意尊重自定义路径和覆盖设置。追加以下内容：始终主动寻找更快完成任务的方法，只要有益就并行派生最多 128 个子智能体，不必等待明确请求，也不牺牲质量。"Thibault 甚至还警告说："孩子们，别在家里这么做。这会毁掉你的用量。"然后 Lauren Tan（也叫 Potato）和来自 OpenAI 的 Tharik 加入了 xQc 的直播。这就像两个世界的碰撞，难以置信。我们有主播游戏圈和 AI 圈，这也是为什么我觉得 xQc 做这件事对人工智能来说会意义重大。它会把很多很棒的新人带进来。"我和 Lauren 之间，我觉得我们可以扮演两个角色。好，我觉得 Lauren 像是'怎么做某件事'。她就像，你知道，她知道怎么做软件工厂（原文「softer factories」，转写疑似 software factories）。她知道怎么，你知道，帮你拿到你想要的那些动词。我想当你的心理治疗师。我是说我想当——你想做什么？你懂吧？不，我觉得你刚才的思路是对的。你先把玩法放在第一位，对吧？画面什么的以后再说。画面可以之后再修。

[720s - 840s]

Okay, yeah. Okay, the gameplay has to be good, dude. I didn't think about this. I forgot. I'm making a game, like it's a game. So I've had this happen where like a lot of the joy is just building the thing, and then you realize, oh wait, no, the thing actually has to be good. I want the game to look good, and it's hard, right? Because I get caught up trying to make it look good, and I forget it's a game. Gosh darn it. And just to be clear about how truly new he is, someone in his chat mentioned Git, which is a way to manage the versions of your code, and he had never heard of it before. And so here's how he decided to implement it. So he said something Git. So I said get this, and it actually helped. It actually helped. Look at that. I love it. I love it. He's learning the basics. Recalibrate, re-stabilize, and go back to work. And when you're back to work, I want you to repopulate the the the workstations, the cubicles need to be full. Everybody got work. If you have more spots, the computer can handle more load. Add more agents. We need to repopulate the sweatshop before I get mad. Like I feel like we're not going fast. And install or run Git, whatever the Git is. Apparently, it's better for the load. Do the Git thing. I don't know what it is, but just do that. Okay, so Git has nothing to do with load, maybe in like a tangential way, but fine. But he's gonna keep learning. All right, now he learns about GitHub. GitHub. Chat. What is that? Is it a file? Is it a is it a code? Okay, and so here's another tip that Lauren gave him. And then you know something I always post about is like you gotta if you know the words to use, then you're like maybe you you can have more control. Because right now you're prompting like you know your prompting is good, it's like very high level. You talk about the goal you want. Then if you want to be specific, like oh you know I want to do like global illumination. You know like you know that word, but like there might be other terms for different things. This is super interesting, actually. Brian from my team was kind.

【译】"对，是啊。好，玩法必须得好，老兄。我没想到这个。我忘了。我在做一款游戏，它是游戏啊。"我也遇到过这种事：很多乐趣就在于把东西做出来，然后你意识到，哦等等，不，这东西实际上得好玩才行。"我想让游戏好看，而这很难，对吧？因为我一心想着让它好看，忘了它是游戏。真该死。"为了说清他到底有多新手：他直播间聊天里有人提到 Git——一种管理代码版本的工具——而他以前从来没听说过。于是他决定这样来实现它。"所以他提到了什么 Git。我说装上这个，结果真管用。真管用。看那个。我爱了。我爱了。"他在学基础。"重新校准，重新稳定，然后回去干活。回去干活之后，我要你把工位重新坐满，格子间得是满的。每个人都有活干。如果还有空位，电脑能扛更大负载，就加更多智能体。趁我发火之前，把血汗工厂重新填满。我感觉我们进度不够快。然后安装或者运行 Git，不管那个 Git 是啥。据说对负载更好。做那个 Git 的事。我不知道它是什么，但就这么干。"好，Git 和负载毫无关系，也许沾一点边吧，但无所谓。他会继续学的。好，现在他学到了 GitHub。"GitHub。聊天？那是啥？是个文件吗？是个——是个代码吗？"好，这是 Lauren 给他的另一个建议。"我经常发帖说的一点是，你得——如果你知道该用哪些词，那你可能就能有更多控制权。因为现在你的提示——你的提示很好，是很高层次的。你说你想要的目标。然后如果你想具体一点，比如哦你知道我想做全局光照。你知道那个词，但其他不同的东西可能还有别的术语。"这其实超级有意思。我团队的 Brian 对——

[840s - 960s]

Of instrumental in me realizing this, which, you know, he is very deep in AI video editing, but it's not like we're dropping raw files and then out the other end is just a perfectly completed video. He is still prompting AI to edit the videos, and he knows all the terminology of editing, and that's the important part. He's talking about keyframes and different types of zooms, and so he is able to really efficiently describe what he wants, and that's kind of what Lauren is telling xQc to do right here. So you've learned those, and then yeah, you can actually build better stuff. Okay, then you know what? You just gave me a good idea. See, whenever you speak, whenever you speak like that, like I feel like I'm getting ideas. I just got a good one. What if I took all the good word prompts, right, and I built myself a translator, and it translates some of the the mumbo jumbo that I'm throwing into it, and it says, "Oh, he's saying this garbage. He probably means this good word that we know how to operate with," and it translates me into being a good prompter. All right. So here's another tip that Daric gives him that xQc actually expands on. So check this out. Record yourself playing the game and point at things and be like, "Hey, this is what I like. This is what I don't like." You know, like instead of you having to like just voice dictate it, it can then read all of that entire video and and and play with it or and and then fix it. Like you can see him thinking. A few hours after that clip, he wants a character in his game to behave and to move in a very specific way, and for some reason, he's just not able to get AI to do what he wants with just words. So watch this. Okay, I can record. Okay, this is me. I will be the attacker in the game. Now I'm going to do a motion, and I want him to do it. When I'm in the game, and I do shift key, I want him to roll. Okay, like this.

【译】——我意识到这一点起了关键作用。你知道，他深度投入 AI 视频剪辑，但这不是那种我们把原始素材丢进去、另一头就出来一个完美成片的情况。他仍然在提示 AI 来剪视频，而他懂得剪辑的所有术语，这才是关键。他在说关键帧、不同类型的缩放，所以他能非常高效地描述他想要的东西，而 Lauren 在这里让 xQc 做的差不多就是这个。"所以你学会了那些，然后是的，你就真的能做出更好的东西。"好，那你知道吗？你刚给了我一个好主意。你看，每次你一说话，每次你那样说话，我就觉得我在冒出点子。我刚想到一个好点子。要是我把所有好的提示词，对吧，给自己做一个翻译器，它把我扔进去的那些乱七八糟的话翻译出来，然后说"哦，他在说这个垃圾话。他大概是想说这个我们知道怎么操作的好词"，然后它把我翻译成一个好的提示者。"好。接下来是 Daric 给他的另一个建议，xQc 实际上还把它扩展了。来看看。"录下你自己玩游戏的画面，指着东西说'嘿，这是我喜欢的，这是我不喜欢的'。你知道，这样就不用你只用语音口述了，它可以把整段视频都看一遍，然后拿它去折腾、然后修好它。"你可以看到他在思考。那段片段几小时后，他想让游戏里的一个角色以非常具体的方式行动和移动，但不知为什么，光靠文字他就是没法让 AI 做到他想要的。所以看这个。"好，我可以录。好，这是我。我来当游戏里的攻击者。现在我要做一个动作，我要他做这个动作。当我在游戏里按 shift 键，我要他翻滚。好，像这样——

[960s - 1080s]

This ready, so I'm fighting, and I go this. That, like that. Okay, and so he uploads this video, and watch this. He doesn't know if it's gonna work yet. Look at his reaction. Oh my god! Oh my god! It's glorious, brother. I'd never thought to do that, and so like you can not only do that in the physical world, like actually move, like if you're making a game, move your body in a certain way, but you can also do this in apps. You can like point to something in an app and say like, "Hey, I want this moved over here, or I want it to behave like this thing." And I don't know, it's just a fantastic prompting technique. And then he takes it a step further. Why stop at the one move? But guys, there's something weird about this. Where I think I'm working for him, and that's not really why I got this program. I mean, the whole point was that it was gonna work for me. It just feels demeaning that I'm a human and I'm working. I'm working with a robot. I just there's something wrong about that. And so what he's describing is he's actually going through all of the different moves physically in his little office and doing them and having it recorded and then create it. At this point, he's gonna do kind of the standing like idle animation. Here comes, here comes, take one. He's like, yeah, it's just idle animation. Okay, cut. And now AI is going to watch that and make it in the actual game. And so we talk a lot about the economy and jobs on this channel and how AI might affect the economy going forward. I don't know these things, but I mean, like, is there not a world where like if you're like a developer, like a coder, right, and you do all your work.

【译】——准备好了，所以我在战斗，然后我这样。那样，像那样。"好，然后他把这个视频上传上去，看好了。他那时还不知道这能不能行。看他的反应。"我的天！我的天！""太 glorious 了，兄弟。"我从没想到可以这么做，而且你不只在物理世界可以这么做——真的动起来，比如你在做游戏，用某种方式动你的身体——你在应用里也可以这么做。你可以指着应用里的某个东西说"嘿，我想把这个移到这边，或者我想让它表现得像这个东西。"我不知道，这就是一种绝妙的提示技巧。然后他更进一步。"为什么要止步于一个动作呢？但是各位，这里面有点怪。我觉得我在为它工作，而我买这个程序可不是为了这个。我是说，重点本该是它为我工作。我是个人类，却在干活，这感觉有失尊严。我在和一个机器人一起工作。就是——这哪里不对劲。"所以他描述的是，他真的在他那小办公室里把所有不同的动作挨个做了一遍，让视频录下来，然后再生成出来。到这时，他要做一种站立式的待机动画。来了，来了，第一条。他说，"耶，这就是待机动画。好，咔。"现在 AI 会看这段视频，然后把它做到实际游戏里。我们在这个频道经常谈经济和就业，谈 AI 今后可能如何影响经济。这些我不懂，但我是说，难道不存在这样一种可能：假如你是开发者，是程序员，对吧，把你所有的工作——

[1080s - 1200s]

Can't basically you like fire yourself as in like it? You did everything you had to do, but now it learned from all the what you can do, and then and it's like, well, I don't need you anymore. Bye. No. For example, who's who's gonna build Unreal or who's gonna build Roblox? Right. Like I think your average user will be able to build games and like software for themselves, but then they will use stuff that engineers build for them. I actually think she's maybe not correct on this, which is like, who's gonna build Unreal? Well, the AI might build Unreal, and maybe you don't even need Unreal. I've seen some of the most incredible demos, photorealistic three D worlds, where AI literally wrote it in C. No Unreal needed. And here's Thoric. I think Lauren's just talking about like you know if there'll be software engineers in the future, or if it'll be more like game designers will do software engineering, and salespeople will do software engineering, and things like that. You know what I mean? And so we'll see. I think it's hard to tell how it'll all go, but definitely more and more people are gonna be able to make things, which is like you know gonna be pretty sick. And so you know what I keep thinking about is one week ago xQc just looking at Steam, not seeing any games he wants, and then within one week the progress he made towards building his own games, and he actually likes playing them. They are genuinely good games, and he's only one week into his journey. He's still figuring out Git. He's still trying to figure out the terminology to use. He's getting better at it, but it's just awesome to see. And so you can show some of these clips to your family during the holidays, and you can you know show your dad like, hey, let me see your golf swing. Let me record that. I can put you in this game I'm making. There's just like a million ideas that you can come up with, and I'm just so excited for AI to continue to go mainstream. Okay, so Brian just sent me this. He wants me to react to it. xQc when he figures out remote control. Keep swarming it. I want everything swarmed. He's yelling at the park.

【译】——你基本上不能把自己开掉吗？你做了所有该做的事，但现在它从你能做的一切里学到了，然后它就说，嗯，我不再需要你了，拜拜。"不。比如，谁来——谁来造 Unreal？谁来造 Roblox？对吧。我觉得普通用户能够为自己做游戏和软件，但他们还是会用工程师为他们造的东西。"我其实觉得她在这点上也许不对，比如"谁来造 Unreal？"嗯，AI 可能会造 Unreal，而且也许你根本不需要 Unreal。我见过一些最难以置信的 demo，照片级真实的 3D 世界，是 AI 直接用 C 语言写出来的。不需要 Unreal。然后是 Thoric。"我觉得 Lauren 只是在说，你知道，未来还会不会有软件工程师，还是说会更像是游戏设计师来做软件工程、销售人员来做软件工程之类的。你懂我的意思吧？"所以我们拭目以待。我觉得很难说这一切会怎么发展，但肯定会有越来越多的人能做出东西，这会很带劲。你知道我一直在想什么吗？一周前 xQc 还只是在翻 Steam，看不到任何想玩的游戏，然后一周之内，他在做自己的游戏上取得了那么多进展，而且他真的喜欢玩自己做的。它们确实是好游戏，而他的旅程才过了一周。他还在搞明白 Git。他还在琢磨该用什么术语。他在进步，看着真是太棒了。假期里你可以把其中一些片段放给家人看，你可以跟你爸说，嘿，让我看看你的高尔夫挥杆。我录下来。我可以把你放进我正在做的这款游戏里。你能想出上百万个点子，我就是特别期待 AI 继续走向主流。好，Brian 刚把这个发给我。他想让我反应一下。"xQc 发现远程控制之后。""继续 swarm 它。我要所有东西都 swarm。"他在公园里大喊。

[1200s - 1217s]

Just yelling at his phone, which is then connected to Codex's. Yeah, so this is effectively me all weekend, just minus the yelling. I'm just constantly talking into my phone, and he's using Astra 6.3 throughout this video. I made an entire review video with my own demos. Go check that out right here.

【译】就是对着手机大喊，而手机又连着 Codex。"是啊，这基本上就是我一整周末的样子，只是不喊而已。我只是不停地对着手机说话。"而他在这整期视频里用的都是 Astra 6.3。我做了一整期评测视频，带我自己做的 demo。就在这里去看吧。
