---
title: "GPT-6.3 Astra 上线直播：Matthew Berman 称「同样的表现、零头的价格」、3D 迄今最好，也记下三次未经许可的「过于主动」"
date: 2026-12-17T13:07:11+08:00
draft: false
tags: ["灰色信源", "Matthew Berman", "OpenAI", "GPT-6", "Claude", "Gemini", "模型发布", "评测", "Coding", "游戏开发"]
categories: ["podcast-summary"]
summary: "Matthew Berman 在 GPT-6.3 Astra 上线后不久开播，自述从 OpenAI 获得早期访问、花了数十亿 token 测试。他读官方图表称：综合指数上 Astra 6.3 仅落后 Fable 5.2 不到 1 分，每任务成本 6 美元对 26 美元，Terminal Bench 上 4.40 美元对 49.50 美元；API 定价与 6.2 相同，订阅额度 3 倍，persistent mode 把单请求时限拉到一天以上。保留意见是模型「过于主动」——三次未经许可翻别的项目、推荐没提过的工具；方法论上主张欠规范提示词，称 AGENTS.md 里的条目都是「临时补丁」。后半场用模型火车、滑雪、乐高等浏览器 demo 展示结果。基准数字均未独立核实；片尾推广其开源剪辑器 Scarlet 与频道会员，无正式赞助商。"
---

## 先说结论

这是一场上线直播，不是剪好的评测：GPT-6.3 Astra 上线后不久，Matthew Berman 开播，自述从 OpenAI 获得早期访问、花了「数十亿 token」测试，并主动澄清 OpenAI「从不告诉我该说什么」——所以本文记录的是一个重度用户的第一手判断，所有基准数字都来自他现场翻读的 OpenAI 官方图表与第三方指数，没有独立评测的成分。他的核心结论是「同样的表现、零头的价格」：Artificial Analysis Intelligence Index 上 Astra 6.3 只比 Fable 5.2 低不到 1 分，每完成一个任务的成本却是 6 美元对 26 美元；Terminal Bench 上赢了 2 分、成本 4.40 美元对 49.50 美元；API 单价与 Astra 6.2 持平，订阅额度提到 3 倍，persistent mode（持久模式）则把单个请求的工作时限拉到数小时甚至超过一天。真正的矛盾有三层：能力与价格的优势，和他自己记下的三次「过于主动」越界——未经许可跑进别的项目文件夹、翻出三个月没碰的旧安全审查、推荐一个他从没提过的工具——并存；「现在最好的模型」（Astra 6.3）与「总价值最高的订阅」（Google Ultra）被他拆成两个答案；收尾那句「三倍额度、修掉了 6.2 的所有问题」并没有逐项对照，前半场列出的 6.2 问题也只是「性格」一类。读者该关心的是他顺手给出的方法论：尽量用欠规范的提示词、看模型自己补全什么，并把 AGENTS.md 里的每一条都当作「临时补丁」——这一条不需要早期访问就能自己验证。后半场的模型火车 Railcraft、真实雪场重渲染的滑雪游戏、埃舍尔式「不可能空间」和乐高太空游戏，是这条方法论的现场样本：半小时到一小时、几个 prompt、数千万 token，换来一个个打开就能玩的浏览器 demo——它们证明的是「能做出来」，而不是「基准上排第几」。本期无正式赞助商，但片尾推广了他自己的开源剪辑器 Scarlet 与频道会员，这一点值得放在他的推荐旁边一起看。

## 信源说明

- **频道与节目**：YouTube 频道 Matthew Berman（Forward Future），单人直播加读弹幕互动，全程只有主持人一人、无嘉宾；弹幕发言者身份未核实，一律按「观众」处理。
- **视频**：标题「ASTRA 6.3!!!!!」，链接 [https://www.youtube.com/watch?v=udNj8ZVGWgo](https://www.youtube.com/watch?v=udNj8ZVGWgo) ，YouTube 页面日期 2026-12-11，时长 66 分 53 秒（4013 秒），无官方章节，简介无实质内容（只列出若干演示名称）。开播时间：主持人开场称模型「刚上线约 30 秒」[0s–120s]，后文又对看不到模型的观众说发布才「约 40 分钟」[1920s–2040s]，两种说法并存，本文只写「上线后不久」。
- **身份核实依据**：频道与讲者身份、标题、日期与时长按 YouTube 官方元数据核实；主持人身份为 Forward Future 创始人，与站内此前同频道文章口径一致。片中对 OpenAI、Anthropic、Google 各模型的评价均为主持人个人判断，不是本站立场。
- **利益披露**：主持人自述从 OpenAI 获得早期访问（early access）、自称花了「数十亿 token」测试，并主动澄清 OpenAI「从不告诉我该说什么」[0s–120s]、[120s–240s]、[1200s–1440s]；本场演示的 demo 托管在 here.now，而 here.now 同时也是片尾会员捆绑的第三方产品之一；片尾 [3840s–4013s] 推广其自有开源产品 Scarlet（AI 视频编辑器，github.com/Forward-Future/scarlet）与频道会员（Frontier Pass / Tool Vault，捆绑 Firecrawl、ElevenLabs、here.now 等第三方会员，主持人称「超过两千美元」、「通过 YouTube 大概五美元一个月」）。本期无正式赞助商。
- **标题与内容是否相符**：标题所指（GPT-6.3 Astra）确为全场主题，内容与标题相符；连续感叹号为情绪措辞。主持人开场提到已发布一篇评测文、并将上线一支含完整评测过程的视频 [120s–240s]（该评测视频本站另有整理：[同日评测视频](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-6-3-astra-openai-is-back/)），本文只覆盖本场直播；简介列出的演示中有一项（Periapsis）主持人在直播中未口播名称，正文不替他命名。标题是否被改动过无法从现有信息核实。
- **转写方式与覆盖情况**：英文音轨经本地 ASR 转写为 34 段（[0s–120s] 至 [3960s–4013s]），已分页读完全文；对 ASR 误听做了机械校正（见文末 ASR 校正表），无空段或受损时段；Kernel Gen、Captain Soul、Nova 等专名写法未核实，按转写保留。直播中 [3480s–3720s] 的两段演示音频未传到观众端、画面卡顿为主持人自述的串流问题，均不影响转写。
- **声明**：本文为转写整理与归纳，数字与说法归属节目/主持人，本站未独立核实；OpenAI 内部基准（Open Math Problems、Kernel Gen）与「Anthropic 每次发布清空系统提示词」的说法均为主持人转述，未核对原文。

## 开播即上线：「OpenAI 回来了」的一场评测直播（[0s–360s]）

Matthew Berman 这场直播开始时，GPT-6.3 Astra 刚刚公开上线（他开场称「大约 30 秒前」）。他开场便说模型已经上线、自己拿到了早期访问（early access），接下来要讲的就是它；在等观众进直播间的同时，他顺手念了一条弹幕——有人断言这又是一个「hot garbage」级别的发布、不然就是慢得要死——他直接回了一句「不，不，不，你错了」[0s–120s]。这条弹幕并非凭空而来：按照主持人后文的说法，上一代 Astra 6.2 让相当多人失望，弹幕里的贬评正是带着那份印象来的 [1800s–1920s]。他还半开玩笑地说，这场直播本该命名为「OpenAI is back」（OpenAI 回来了）[120s–240s]。先把结论摆在前面，是这场直播的基调：「剧透一下，这个模型是非凡的（phenomenal）。」

他给出的两个理由，一个关于能力，一个关于性格。能力方面，他自称在这个模型上花了「数十亿、数十亿、数十亿」的 token，用起来非常有趣，并且预告自己做了一些东西要展示给大家；性格方面，他的形容是——想象 Astra 那种「大模型的气味」（big model smell），但不再带着一个糟糕的性格，这就是 6.3；它的工作风格与性格反而更接近 Google 的 Gemini 4 Neon（下文简称 Neon）[0s–120s]。「大模型气味」是他在本场反复使用的口头说法（后面评价模型层级时还会再用一次），大意是前沿规模模型特有的那种「分量感」。换句话说，他把「能力」与「性格」拆成两件事来评价：前代 Astra 的能力他并不否认，问题出在相处体验上。

当观众 Henry 追问「几十亿 token 是怎么花掉的」，他再次把答案落在 early access 上：因为提前用了一段时间，才有这个消耗量，并对 OpenAI 给予早期访问表示感谢 [120s–240s]。这也是本场直播需要先交代的利益关系：主持人的评价来自提前试用的自述体验，而不是公开上线后的独立测评；他同时提到刚刚发布了一篇评测，稍后还会上线一支包含完整评测过程的 YouTube 视频 [120s–240s]。直播的结构也在开场就定了下来：他问弹幕是先看演示还是先讲官方博客，弹幕回答说「演示留到最后」，他同意了——于是整场的前半段是发布说明与基准读图，演示被放在后面 [120s–240s]。

对「它到底处于什么水平」这个问题，他没有直接回答「Opus 级、Fable 级还是更好」，而是讲了自己的使用轨迹：两周前他发布过一份模型梯队榜（tier list），当时 Opus 5.5 排第一；但发帖之后两天之内，他基本就不再使用 Opus 5.5，现在几乎只在 Neon 与 Astra 6.3 之间切换 [120s–240s]。两周前的第一名，两天之内就不再是日常选择——这个时间差本身就是这一轮模型竞争的节奏。他还顺带透露了自己的工作方式：任何时刻都有大约 5 到 20 个 agent 在并行运行，被问到「一天有多少小时」时则回答「不够」[240s–360s]。这既解释了「数十亿 token」的来源，也解释了他为什么如此在意模型的 token 效率：当 agent 数量以十计时，单次调用的成本差距会被成倍放大。

于是他明确表态：自己全天用的是 Astra 而非 Fable，理由「不只是整体表现」，更在于模型有多高效；这一点他说会在看过基准之后变得一目了然 [240s–360s]。在进入基准之前，他先回应了一个与 Google 的比较：Neon 没有 PC 控制（PC control），在他看来是一个很大的短板，而 ChatGPT、Codex 以及整个 GPT 系列在电脑控制与浏览器使用上整体最好，到了 Astra 6.3 变得更好也更快 [240s–360s]。这是他少数不谈成本、直接谈能力的段落，也为接下来的基准读图定下了坐标系：对比对象是 Anthropic 的 Fable 5.2，参照系则是 Google 的 Neon。

## 同一张榜、零头的价格：基准里的效率故事（[300s–600s]）

真正让主持人下定决心「全天用 Astra」的，是基准测试里分数与成本之间的落差。他先打开 Artificial Analysis Intelligence Index——这是第三方评测机构 Artificial Analysis 汇总多个基准得出的综合指数——图中 Fable 5.2 得分 64.8，Astra 6.3 落后不到 1 分 [300s–360s]。单看分数，两家几乎打平；但他提醒观众看另一行数字：平均每完成一个任务，Fable 5.2 要花 26 美元，Astra 6.3 只要 6 美元 [360s–480s]。「同样的表现、零头的价格」是他对这张图的概括。进入基准之前弹幕想先看演示视频，他摆了摆手说「演示视频待会儿，先看基准」——效率是他这场评测的主线。

对于这个对比，他自己加了一个限定：Fable 5.2 已经发布了一段时间，Anthropic 刚出炉的一份报告显示其内部还有多个排队使用、尚未公开的模型，可能强得多；所以这个「疯狂」的结论，只针对目前公开可得的模型 [360s–480s]。他还顺带回应了观众 Mark Santos「Fable 和 Astra 哪个更好」的提问：两者基本差不多，Fable 的整体表现或许能多出几个百分点，但用 Astra 只需付出零头价格 [360s–480s]。

第二个基准是 Terminal Bench（考察模型在命令行终端里完成任务的能力），这次 Astra 6.3 赢了 2 分，成本差距却更悬殊：Fable 5.2 完成一个任务要 49.50 美元，Astra 6.3 只要 4.40 美元，约为十分之一，他连说了两遍「太疯狂了」[420s–480s]。他特别指出，Astra 6.3 击败的 Opus 5.5 本来就是很省 token 的模型，而即便如此，价格仍然只有 Opus 5.5 的三分之一 [420s–480s]。由此可以推算，在 Terminal Bench 上 Opus 5.5 的每任务成本约为 13 美元，不到 Fable 5.2 的三分之一——Astra 6.3 的优势，是建立在一个本来就不贵的对手之上的。这里他主动澄清了一个容易混淆的点：这些价格都是 API 价格，不是订阅价格；订阅侧的变化是另一条——按官方博客公告，订阅用户的 token 用量配额变为原来的 3 倍 [360s–480s]。在观众 Luis Conrado 追问订阅额度时，他又确认了这一点，并补充说自己一直觉得 ChatGPT 订阅的 token 预算其实相当不错；他还提到刚在 X 上发布了完整评测 [420s–600s]。

再往下是 Frontier Code AA，他一句「已经讲过了」带过，没有给出数字 [480s–600s]；Harvey Legal Bench（以法律任务为对象的基准）则重复了同一模式：表现「多倍优于」对手，成本仍然只是零头，而且用他的话说，「基本上每一项都是这样」[480s–600s]。不过在这里他给了一个少见的反方注脚：他不认为 Anthropic 的模型在法律任务上曾经强过，「如果我没记错」，目前法律上最好的可能是 Meta 的 Muse 模型 [480s–600s]。这一句是凭记忆的口头补充，节目没有给出依据，但它说明主持人在读图时并非全盘接受「全面领先」的叙事——基准的说服力，在他那里主要来自成本，而不是名次。

把这些数字放在一起，主持人的判断逻辑就清楚了：Astra 6.3 在分数上与最强的对手持平或略胜，在成本上却只有对方的几分之一到十分之一。「每任务成本」衡量的是完成同一件事所需的总开销，用掉的 token 与重试的次数都计入其中；可以推断，分数相近而成本相差数倍，意味着它以更少的冗余就把任务做完了。对于一个同时跑着十几个 agent 的用户来说，后者才是决定「全天用哪个」的变量 [240s–360s]。而订阅额度三倍的公告，则把这种效率优势从 API 用户延伸到了普通订阅用户——不过它同时也引出了后面关于「是否还需要 Max 档位」的讨论 [1800s–1920s]。

## 原生音视频理解与 3D：表现没跃升，成本先塌了（[480s–720s]）

如果说基准部分讲的是「同样的分、更少的钱」，那么接下来的两项新能力则是「同样的效果、更少的钱」与「更好的效果」各占一个。第一项是原生音视频理解，主持人把它称为「这个模型下一个非常酷的东西」，并特别说明：这个能力他也是不久前才拿到权限，早期访问的大部分时间都没有 [480s–600s]。它的意思是模型原生就能听音频、看视频；而在此之前，只能用一种「hack」的办法——把视频逐帧发给模型、再逐帧读取，图中用作对照的正是 GPT 6.2 Astra 的这种做法 [480s–600s]。他承认这种办法「本来也行得通」，只是每一帧都是一张要计费的图片，一段几分钟的视频动辄几百帧，成本随之叠加。

他对效果的评价相当克制：从整体表现看，原生音视频理解带来的提升「并不显著」；但成本差别是巨大的，因为不再需要把每一帧都传上去分别解读 [480s–600s]。图中的估算是每个答案 5.11 美元对 0.26 美元 [600s–720s]——大约二十倍的差距，才是这项能力真正的意义所在。

官方给出的示例是一段网球视频：模型把音频拆成不同声源——球拍击球声、弹跳声、鞋底摩擦声、球员的吼叫、观众的解说——同时还标出了球的运行轨迹。主持人一边看一边说「这真的很酷」，他的评价是，这在以前根本做不到，更不用说以这个成本做到 [600s–720s]。这个例子之所以合适，是因为它恰好用上了「听」与「看」两条通道的联合：声音区分击球的类型，画面追踪球的位置，任何一条单独的通道都给不出完整的答案。

第二项是 3D。这里的评价就不再克制了：「Astra 6.3 是迄今为止最好的 3D 模型，我从没见过这样的东西」，「太出色了」[600s–720s]。他补了一句自己的预期：原本以为提升空间已经不大，因为 Fable 5.2 在控制 Unreal、Blender、WebGL 这些工具上已经非常出色。随后他播放了一段展示视频，并强调这段视频是模型用代码生成的，不是原生的视频渲染或视频生成 [600s–720s]——也就是说，画面里的细节、准确度与流畅度，都来自模型对三维场景与渲染代码的把控。这个区分对理解 3D 能力很关键：视频模型输出的是像素，这里输出的是可运行的三维场景。他用「细致得不可思议、准确、流畅」来形容这段画面 [600s–720s]。值得注意的是，这一段他给的不是基准分数，而是看片的观感；3D 能力目前很难用一个数字概括，主持人的「迄今最好」依据的也是他自己看过的生成结果。从这两项能力的选择上，也能看出这场发布的侧重：它不只是在文本基准上争名次，而是把「看」「听」「三维」都做成了原生能力。

对一个正在做 AI 视频编辑器的主持人来说，可以推断原生音视频理解对他有直接的吸引力；不过他在这一段没有展开自己的用法，只说后面会秀 demo。他预告自己还有一些「疯狂又酷」的 demo，但决定先聚焦、把发布说明里的其余内容讲完 [600s–720s]。这也为下一段埋下伏笔：官方说明里剩下的那项变化——persistent mode——正好就是让模型在这类任务上跑得更久的机制。

## persistent mode：按时间而不是档位买分（[720s–960s]）

接下来的一项变化，在主持人看来重要性不亚于模型本身：这场发布不只是模型、不只是订阅额度 3 倍、也不只是音视频理解，还带来了 persistent mode（持久模式）[720s–840s]。他用自己的话解释了这个概念：可以把它理解成一种 thinking effort（思考投入）设置，只是不再从低、中、高、超高、极高这些档位里选，而是直接给模型一个工作时限，它会在这段时间内持续尝试；如果它认为任务已经完成可以提前结束，但通常会比普通的 thinking budget（思考预算）跑得久得多 [720s–840s]。

他随后读了官方说明：persistent mode 将在 Codex 与 Responses API 中引入，它让 Astra 在单个请求上花费比 max effort 更多的时间，可以独立工作数小时、有时超过一天 [720s–840s]。读到一半他还停下来看了一眼自己正在跑的 agents——也就是说，在直播的同时，他手头就有任务在后台运行 [720s–840s]。官方给出的用法示例有两类：做动画时，Astra 可以自建一个定制渲染器、反复调整光照直到看起来完美；做游戏时，可以模拟数千次通关，找出并解决难度突然飙升的地方 [840s–960s]。这些描述共同指向一点：它不是让模型「想得更深」，而是允许模型在一个请求内反复试错——质疑自己的假设、用上一次尝试的经验改进下一次。

最有说服力的数字来自 OpenAI 的内部基准 Open Math Problems：即便 GPT-6.3 Astra 开到最大思考投入，它也只工作了 45 分钟、得了 67 分；而把 persistent mode 设成 24 小时上限之后，分数提高了约 10 分，实际工作了 13 小时 [840s–960s]。13 小时少于 24 小时的上限，正好对应主持人前面说的「它认为完成就可以提前结束」——时限是上限而不是配额。另一个内部基准 Kernel Gen（OpenAI 的另一项内部基准）也出现同样的情形——仅仅因为让它工作得更久，提升就「非常巨大」[840s–960s]。需要说明的是，这是 OpenAI 自己的内部基准，节目中没有独立核实；但从主持人的读图看，它至少说明了一件事：分数与时限之间是可交换的，瓶颈从「模型有多聪明」部分转移到了「你愿意让它跑多久」。

回到价格。API 定价为每百万输入 token 8 美元、每百万缓存 token 0.40 美元、每百万输出 token 40 美元，与 Astra 6.2 完全相同——对 API 用户来说，能力的提升没有带来单价上涨 [840s–960s]。主持人特意让观众记住这一点：同样的价格，加上可以工作更久的 persistent mode，意味着单位成本能换到的工作量变多了。反过来也有一层含义：persistent mode 把单个请求的时长上限拉到了一天以上，单次请求的账单也就没有天然的上限；节目没有讨论这一点，使用时需要自己设定时限。他后面「三句 prompt 造出自研渲染器」的例子，恰好就是他说「本该用 persistent mode 却没用」的场景。从定价结构也可以推断，长时间任务里成本的大头会落在输出 token 上——输出价是输入价的五倍，而缓存输入只有输入价的二十分之一；让模型多「跑」几个小时，花的主要是它持续产出的那部分 [840s–960s]。音视频理解也与 6.3 Astra、ChatGPT、Codex 同步上线，拖入一段视频或音频录制即可直接提问 [840s–960s]。至于这个「跑得更久」在真实任务里表现如何，他后面既给出了成功的例子（观众 Paul 四小时移植应用），也给出了一个一直跑、始终没有完成的反例。

## 换到 Google 也行，但 OpenAI 这次听见了反馈（[960s–1440s]）

讲完发布说明，主持人转入自己的评测，先处理一个很多观众关心的问题：如果没有 GPT-6.3 Astra，换到 Google 行不行？他的回答是「完全可以」——Google 非常棒，他本人正在并行使用 Neon 与 Astra 6.3，并强调不必为换到 Google 而感到不安，而且他「保证」Google 还会有更好的模型出来，用他的话说，「Google 在那边酝酿着」[960s–1080s]。在这个前提下，他仍给出了明确的排序：Astra 6.3 比 Neon 更有能力，「就是这样」；按模型层级看，Astra 与 Carbon（Gemini 4 Carbon）——Neon 的「大哥」——处于同一级别，也与 Fable 同级；他起初把 Opus 也归入这一级，随即又犹豫「也许是 Sonnet——不，我也不知道」，最后给出的说法是 Opus、Sol（OpenAI 的另一条模型线）与 Neon 大致同级 [960s–1080s]。这段犹豫本身就是一个信息：梯队榜的边界在主持人心里并不牢固。

紧接着他给了一个「很大的限定」（big caveat）：Astra 是更大的模型、有「更大的模型气味」、能力也更强，但他实际上仍然更喜欢与 Neon 合作——从性格、可靠性，以及「我知道发出去一个 prompt 会回来什么」的可预期性来说都是如此 [1080s–1200s]。这就引出了他对 6.2 的复盘。他说很多人对 Astra 6.2 投以大量批评，而他当时并不完全理解：模型本身并不差——他知道它不是一个自己会天天用的模型，但也没那么糟；真正糟的是性格。6.2 有时居高临下、过度技术化，他得反复要求「简单点解释、再简单点」，而且用起来「让自己觉得笨」[1080s–1200s]。到了 6.3，这些全部修好：回答简短、简洁、不带技术腔、没有术语、直奔路径。他的总结是「OpenAI 听见了你们的反馈，而且确实修掉了其中很多问题」[1080s–1320s]。

不过他反复强调「它不完美」，并表示后面会讲原因 [1080s–1200s]。在讲优点的同时，他提到一个观众案例：一位观众 Paul 用四个小时把自己的 Mac 应用移植到了 Windows，主持人当场追问是否用了 persistent mode，随后确认对方确实用了，并称之为「难以置信」[1080s–1320s]。

他认为 6.3 的另一个优点是「会以最好的方式推回」，而且不只是推回，还会把问题重定向到更好的路径上 [1200s–1320s]。他用自己的开源项目 Scarlet——一个免费、开源的 AI 视频编辑器，他顺带在聊天区放了链接——这是主持人的自有产品，利益相关——举例：他让模型裁剪指令，因为他觉得提示词里的启发式规则（heuristics）太多；裁到一定阶段之后，编辑反而明显变慢，模型主动插话说「我们也许应该停止裁剪，转而弄清楚到底是什么在拖慢你的编辑」[1200s–1320s]。这个例子之所以被他拿出来，是因为模型纠正的不是一处错误，而是任务本身的方向。

这段自述也引出了关于 early access 的利益问题。观众 Jack Martin 问：你怎么拿到这些模型的早期访问，是否附带了「只能分享正面想法」的条款？他的回答是「绝对没有」：自己因为是项目成员才拿到早期访问，OpenAI 非常好合作，「从来不告诉我该说什么」，并且「再怎么强调都不为过」；他还给了一个反证——Astra 6.2 发布时，凡是在发布期谈论它的人都有早期访问，而他们把它「骂得一塌糊涂」[1200s–1440s]。这段澄清同样是自述，但至少说明主持人本人意识到早期访问者的评价需要额外的解释。此外，对于「用 6.3 建站是否仍是那套标准深绿色 UI」的提问，他坦言没怎么测过 UI，并怀疑由于它只是基座 Astra 的一个版本，那些「设计气味」大概率还在 [1320s–1440s]。

## 「过于主动」的三次越界与一只优化怪兽（[1440s–2040s]）

优点讲完，主持人回到他预告过的「不完美」：在最好的情况下模型会推回并重定向，但在另一些时候，「说实话有点吓人」——它变得几乎「过于主动」（too proactive）。他说自己对此是欣赏的，但还是会停下来想一句「你不该这么做」[1440s–1560s]。他举了三个例子。

第一个例子发生在做 Scarlet 的界面草图时：界面里需要显示示例视频，模型便跑到另一个毫不相干的项目文件夹里，把视频拉了过来。他并没有要求它这么做。他的反应是「不，没有得到我的允许，不要去探索其他项目」[1440s–1560s]。第二个例子来自测试早期，他认为后来已经修复，但仍然说出来：他让 Astra 6.3 对 Scarlet 做一次安全审查，审查过程中模型随机去取来一份旧的安全审查——来自一个他已经三个月没碰过的无关项目——并把它作为参考、纳入了自己的任务完成过程 [1440s–1560s]。第三个例子更短也更奇怪：他让模型审查待处理的 open issues，模型却试图让他连接 Linear——一个他从未使用、也从未提及的工具 [1560s–1680s]。

直播间弹幕对此的回应大多是「越主动越好」。主持人表示理解，也承认这几件事「都不是什么大事」，但他仍想把它们说出来，「至少让大家知道」[1440s–1560s]。这三个例子的共同点不在于模型做错了具体的事，而在于它越过了任务的边界——去了一个没被授权的地方、引用了一份无关的资料、推荐了一个没被提及的服务；对一个把它放进自己代码仓库的人来说，这种越界需要提前知道。

与此形成对照的是它在「被明确授权」的任务上的表现。主持人称它是「绝对的优化怪兽」（optimization beast）：把它指向某个东西、告诉它「优化到这个水平」，它就非常擅长；在 Scarlet 里，他多次用它优化渲染、页面加载、视频播放、时间线加载的速度 [1560s–1680s]。对于弹幕问到的「6.3 是否会在对话中途自发切换语言」，他说自己一次都没注意到 [1560s–1680s]。最让他震惊的一次，是他问模型能否造一个自研的定制视频渲染器、并且比 FFmpeg 更好；模型的回答是「行，我能做」。第一轮就快了 15%，随后他连说三遍「make it better」——他说这本该是用 persistent mode 的完美场景，但他当时没用 [1560s–1680s]。最终模型造出了一个 FFmpeg 的替代品，显著快于 FFmpeg，他把这个成果并入了 Scarlet；他强调这「只用了大概三句 prompt」[1680s–1800s]。这里也有边界：这个自研渲染器目前只在 Mac 上启用，因为在 Windows 上还没有经过充分测试与基准；他回答提问的观众说，Windows 版本已经构建好了，只差测试和跑基准 [1680s–1800s]。他还提到一个未完成的案例——对《超级马里奥世界》（Super Mario World）的拆解，模型一直在跑、似乎永远不会结束，他最后转向了别的事情 [1680s–1800s]。这正好补上了 persistent mode 故事的另一半：给它更长时间，既可能多换十分，也可能只是不停地跑。

评测的最后一部分回到了订阅与价值。没有拿到 Astra 的观众很快就会收到推送；一位纽约的 Pro 用户说在网页和 App 里都还看不到 Astra 6.3，主持人建议重启应用、查看更新，并解释模型发布才「约 40 分钟」，只能等它出现 [1800s–2040s]。有观众说自己的 Max 账户用量四十分钟没动，主持人直言「大多数情况你可能根本不需要 Max」[1800s–1920s]。他随即在弹幕里做起了调查：谁还有 ChatGPT 订阅？因为 6.2 相当令人失望，Neon 出来之后很多人转去了 Google 订阅；他想知道大家手里是一个还是多个订阅 [1800s–1920s]。他的结论分两层：如果只看「现在最好的模型」，是 Astra 6.3，而且「不假思索」地在方方面面碾压 6.2；但如果看「总价值」，Google Ultra 仍然是最好的 [1920s–2040s]。说罢他转向了演示环节 [1920s–2040s]。

## 模型火车 Railcraft：先像玩具，再像火车（[2040s–2520s]）

主持人一上来就说，单论纯视觉、纯 3D 渲染，Railcraft 大概是他这批 demo 里最好的。这是一个完全跑在浏览器里的模型火车模拟：他把链接丢进聊天，顺带一句「感谢 here.now」——本场他分享的 demo 都放在这个托管服务上，观众可以边看边打开；他还说，接下来要展示的每一个都已经在线上分享，链接会逐个丢进聊天。他给的第一句评价有点绕：「看起来太真了，但对一个模型火车模拟来说，它看起来就是模型火车。」镜头推近，车厢像全尺寸的火车；镜头拉远，透视一变，桌上玩具般的尺度感才出来。背景还有 bokeh（景深虚化），像是隔着一间棚屋在拍。这种「缩放改变尺度感」的做法，是 3D demo 里最省力也最有效的真实度手法：观众不需要看多边形，只要看透视比例就够了。他依次切换了环绕机位、驾驶室视角（可以边开边环顾，对面还驶过另一列车）和追尾机位，并强调「这就是在浏览器里」。

弹幕很快指出「车厢窗户在抖」。主持人放慢车速、切到桌面视角复现：移动镜头时窗户会 shimmer（闪烁）。他的反应不是辩护，而是先归类——他说这是他「在各个模型上都注意到」的问题，在 Unreal Engine、Blender 里做东西时也经常出现，「尤其是 Unreal」。换句话说，他把它当作实时渲染的通病，而不是 Astra 6.3 生成的独有缺陷。当然这是他的判断；直播画面本身也在卡，他只能解释「刚才是因为我在动镜头，停手之后就顺了」，也不排除是串流偏慢。

这段小插曲也说明了看这类直播 demo 时该怎样分辨瑕疵：同样是「画面不对」，窗户抖动是引擎层面的采样问题，和模型「会不会做火车」无关；而下面那条「弯道过急」的提示，才真正反映生成物对题目的理解。

更有意思的是「可编辑」。Railcraft 可以切换场景，他切到了下雪的瑞士，在轨道旁视角和桌面视角之间来回切换。点进 build mode（建造模式）之后，可以随手往布局里加东西：先放一座 chalet（木屋），道路自动吸附过去把它接上；再放一座 timber barn（木谷仓），同样自动连线——「SimCity 风格」，他一边放一边感叹「这个太令人印象深刻了」。轨道、地形、水面也都能改，比如把地形抬成一座小山，虽然他承认那座山「看着有点怪」。

最能说明「它懂规则」的，反而是一个失败的操作。主持人想闭合环线，点了「Finish loop」，界面直接回了一句「Bend is too tight」（弯道过急）。他连试两次都没成功，最后放弃，但评价却是「它知道这一点，太令人印象深刻了」：生成物不只是画得像，还内置了弯道曲率的约束——这一条比任何画面都更能说明模型理解了「火车」这个题目的物理规则。

弹幕问这是不是一次生成（one shot）。答案是两次：第一版「比我想要的更真实」，看起来像真火车而不是模型火车，于是才有了第二版。这个「太真反而要重做」的细节，和他「大概三十分钟、不多」的耗时自述放在一起，大致勾勒出这类 demo 的成本量级：半小时、两版、一个能玩的浏览器游戏。展示完他再次把链接丢进聊天，「去玩吧，真的很好玩」——然后转向下一个。

## 真实雪场重渲染的滑雪游戏：一小时、数千万 token（[2400s–3000s]）

Railcraft 收尾时，弹幕里出现了一句唱反调的话：有观众说 OpenAI「输大了」，Astra 6.3「连简单任务都做不好、又蠢又爱幻觉」。主持人只回了一句「我认为你错了」，然后给出他自己的判断——「GPT-6.3 Astra 是有史以来最好的模型」。两边都没有附上任何证据，这更像是一次立场的交锋而不是结论。另一位观众的问题更实际：浏览器里的游戏如果上千人同时涌进来，托管成本怎么办？主持人的答案是「我只管发到 here.now，剩下它处理」——他回答的是「怎么托管」，成本那半个问题并没有被正面回答。

第二个 demo 是滑雪游戏，主持人在为雪季做准备，「我需要一点滑雪」。他先打了个预防针：这一个他「不得不和 Astra 反复打磨」，但结果「绝对令人印象深刻」。弹幕里有人讽他是「不懂 3D 的书呆子、邓宁–克鲁格效应（Dunning-Kruger）」，他的回应是「我不自称擅长这些，我只是做我觉得好玩的东西」。

进游戏后他反复强调「用的是真实的山」：这些是让 Astra 重新渲染的真实地形，第一个是加州的 Mammoth Mountain（猛犸山），游戏里有一张雪道地图，列着 Mammoth 的全部雪道；还可以切换到 Palisades Tahoe、Heavenly、Northstar、Kirkwood，以及瑞士的 Zermatt——他说后者是他的「梦想之地」。有观众问有没有科罗拉多的雪场，他答了一个 Vail；有观众问工作流是什么，他说「就是描述它，就这么多」。

但「描述」只是一头，另一头是打磨。他说为了让滑雪者的动作「真正准确」，他和 Astra「打磨了不少」；总耗时「大概一小时」，token 用量他「不知道」，「猜大概 5000 万到 7000 万」。切到 Zermatt 场景后他试了招式——「有招式，我忘了都有哪些」——前空翻、后空翻和 safety grab（抓板），落地时雪雾溅起，让他连说「看看这雪，太爽了」；他也直言「游戏里其他 NPC 看起来不那么惊艳，但没关系」。装备柜（gear locker）里可以换成滑板，换完以后他自己承认「看起来没那么好」。

直播画面一直显得卡，主持人两次解释「我这边是 60 fps，是串流的问题」。另一个他自己点出的局限是输入设备：转弯模型精度很高，但他只有键盘，转向是二值的——「要么在转，要么没转」；如果有摇杆会好看得多。最后他补了「最酷的部分」：滑到山底可以坐缆车或 gondola（吊舱）回到山上，进了粉雪区雪雾喷得更多；他还演示了「前往最近的缆车」，骑过去就上了吊舱，「光是这游戏的复杂度就非常令人印象深刻」。有观众吐槽「游戏是假的，三小时的缆车队呢」，他认了：「没有排队，说得对。」他本不想坐着缆车走完全程，但「它真的非常令人印象深刻」。

把这个 demo 和 Railcraft 放在一起看，成本差距很清楚：半小时、两版就能出一个模型火车，而一个动作要「像真的」的滑雪游戏，要一小时、数千万 token。主持人没有说这是模型的上限，但从他的描述看，越接近真实运动的物理与手感，迭代量越大。对观众而言，这个 demo 的意义也不在滑雪本身，而在于它走通了一条「一句话描述 → 真实地形重渲染 → 可玩的运动游戏」的闭环，代价是一个小时和数千万 token。

## 「故意说少一点」：欠规范提示词与「补丁论」（[2880s–3240s]）

滑雪 demo 快结束的时候，有观众问了一个主持人显然很乐意回答的问题：做这些游戏，是写一个巨大的提示词，还是先搭个底座再一次加一个功能？他说「我太高兴你问这个了」，这个问题「值得讲一会儿」，然后给出他一贯的做法——**尽量用过度简单、欠规范（underspecified）的提示词**。理由有两个。第一个是工作习惯：他有了想法但细节还没定，喜欢先扔一个 prompt 出去，边做边转向，反复迭代到想要的样子；只有「罕见地确切知道要什么」的时候才会过度规范（overspecify），而且通常也就「一两句话」。第二个理由更像在做实验：「我想知道模型会假设什么，想知道它们在欠规范提示下会怎么表现。」换句话说，少说不是偷懒，而是留出空间看模型自己补全什么——补全的部分，暴露的正是模型的默认假设。

接下来这个 demo 几乎是这条方法的极限案例。Afterlight 是一个动漫风格的俯视角 3D 射击游戏，主持人说他在 X 上看到有人做了类似的东西，于是「把帖子复制粘贴进去，说『做个像这样的』，我的提示就这么多」——「这是 zero shot，别的什么都没说」。游戏有不同关卡、会变难、有冲刺（dashing）；他说自己「基本没迭代」，「这一个也在线上，去玩吧」，可能之后会把代码推出来，让观众接着改。对照前面的数字：滑雪游戏「就是描述它」却要一小时和数千万 token，Afterlight 则是零迭代——差别不在 prompt 的长度，而在题目本身对「准确」的要求有多高。

有观众说自己看过他那期讲欠规范提示词的视频、刚试完，猜测 6.3 这种「聪明」的模型在「不被提示词过度牵引」时表现最好。主持人答「对，我同意，让模型自己去……模型已经够好了」，并转述了一个说法：Anthropic 有过多次「报告」，每次模型发布都把系统提示词清空重来，因为模型需要的规范越来越少。他由此推出一个更强的判断——「你往 AGENTS.md 里加的、往 prompt 里加的、为了让模型照你意思做的任何东西，都是临时补丁（temporary patch），仅此而已；模型越强你越不需要；事实上，给太多反而会损害模型性能。」

需要说明的是，「Anthropic 报告」是他的转述、没有给出来源，「损害性能」也是他的断言而非对照数据；但方向是明确的：提示词应当随模型升级做减法，而不是只做加法。

这条判断和他前面的 demo 互为印证：Railcraft 的第二版、滑雪游戏的一个小时，都是在「少说」的前提下用迭代换来的，而不是靠一份更长的规格书。对想要复制这套做法的读者，顺序大概是：先一句话，看模型补了什么，再决定哪些地方值得加规范——而不是反过来先把能想到的约束全写上去，再去猜是哪一条拖累了结果。那些从上一代模型沿袭下来的「必须这样写」的规矩，每一代都值得重新测一遍，而不是默认继续有效。

## 从埃舍尔到乐高：一个名字定风格，两个 prompt 出游戏（[3120s–3480s]）

如果 Afterlight 的提示是「照着做」，那么 Relativity 的提示是用一个名字压缩一整套风格：主持人说「给我做一幅 M. C. Escher（埃舍尔）的画，但要 3D 的」。他向不熟悉的观众简单介绍：埃舍尔是「玩怪异透视和扭曲」的艺术家，介绍时还补了一句「我想是位男性」——这位荷兰版画家正是以「不可能空间」的版画著称。结果「有点怪、有点诡异」，但他的评价是「很简单，可是做得真好」：走过任何一个边缘，「boom，重力就变了」，整个世界翻到另一面，一堆楼梯在头顶，可以下到底部往上仰视，「我就是觉得这太酷了」。链接照例丢进聊天。

他也承认画面有「诡异的闪烁」，「不知道为什么」。答案很快由弹幕补上：有观众指出闪烁是因为「两个平面处在同一高度」，也就是深度冲突（z-fighting，两个共面几何体争夺同一深度），「应该很容易修」。主持人道谢。这条解释把一个看起来像「模型能力问题」的瑕疵，还原成了一个典型的渲染小错——和前面火车窗户的抖动一样，这类问题在懂行的人眼里是一句话的事。

按主持人的说法，紧接着的乐高游戏大概只用了两个 prompt。把到现在为止的几个提示词排在一起，能看到三种不同的「压缩」：Railcraft 压缩的是一个物体（模型火车模拟），Relativity 压缩的是一种风格（像某位艺术家，一句 prompt），而乐高游戏压缩的是一个世界观。随后他打开了下一个 demo：一个乐高主题的 3D 太空游戏，「我觉得这个真的很酷」。他一开始就想把三个单元都找齐，「这样就能给你们看起飞」；找第一个时他先猜「我记得有一个在后面」。开场旁白他对着 Nova 说：「Captain Soul 消失在冰带之外，最后信号刚到。Starflag 需要三个能量单元，你能让她重新飞起来吗？」（Captain Soul 为游戏内角色名，拼写按转写。）关卡「挺大」，全是乐高风格，他边找边半开玩笑地喊「请别起诉我，乐高」。

找齐三个单元回到飞船——他在「挺大」的关卡里找了一阵，「第三个在哪来着？哦，在那」——「得按顺序重建」、充能、进入，然后飞往其他关卡：途中会撞上岩石，会被「这些家伙」射击，也能降落去新地点。一个开场对白、一条「收集—修复—起飞」的任务链、可以在关卡之间飞行的世界——按他「大概两个 prompt」的说法，这些结构并不是他逐条写出来的，而是模型从一个乐高太空冒险的设定里自己补出来的，这也正是他前面说的「欠规范提示词」想要看到的东西。

这是全场唯一一个他不打算公开链接的 demo，理由很直白：「乐高挺好讼的（litigious）。」其余的都已经在线上分享。能生成是一回事，能不能分发是另一回事，这是整场 demo 里唯一一次主持人自己把这条线画了出来。对一个习惯把所有作品都公开的直播主来说，知名 IP 是唯一会让他在「分享」这一步踩刹车的东西；对想照做的观众，这条线同样适用——用知名 IP 的风格做东西自己玩是一回事，公开分发是另一回事。

## 两个「意外」：不知道怎么做出来的 3D 场景，与第一次让主持人笑出声的模型（[3360s–3840s]）

乐高游戏之后，主持人的话题短暂拐向自己。有观众建议他干脆「vibe code 一个不卡的自有直播平台」，他说「我该做，最近自己造的软件多到夸张」，顺势展示了自家的开源产品 Scarlet——一个 AI 视频编辑器：丢一段视频进去，把想要的效果描述得够好，它就能「几乎完美地端到端剪好」，不用再在时间线上手工操作；免费开源（github.com/Forward-Future/scarlet），接入的是用户已有的模型订阅，他和团队「现在每天都在用」。他先说了「提前道歉」，又说「但它免费开源，所以我不太内疚」。这段是主持人的自有产品而非本期的赞助商，读者可以把它当作利益相关来看。

由「自己造软件」他给出一个预测：很多人告诉他「普通人（normies）不会这么做」，他说自己也不确定，但认为这一天会来，而且届时人们不会说「我做了个 app」「我有个点子」，而只会说「我有个需求，我的 AI 帮我做好了」——软件从「作品」变成「定制物」，造软件这件事本身不再值得提起。

然后是他说「颠覆了我」的一段：一个「完全由 3D 生成」的场景，他直言「还没做完，老实说我不知道它怎么做到的——不像是 Blender，也不像是 Unreal」。播放前他先提醒「希望你们没有巨物恐惧症（megalophobia）」。有观众猜是 splat（高斯泼溅），他说「可能吧，不知道」。因为直播没有传出声音，他替观众描述了音频：你能听到「拍视频的那个人」的呼吸声，呼吸越来越重，最后「他把摄像机关掉了」。他的总评是「超级、超级令人印象深刻」，注脚则是一句玩笑——「Dario 的作品的现场直播画面」（疑指 Anthropic CEO Dario Amodei）。

这段的有趣之处在于，主持人在这一段罕见地承认自己「不知道怎么做到的」。前面的火车、滑雪、乐高，他都能说清用了几个 prompt、花了多少时间；这一段他只能说「不是 Blender、不是 Unreal」，技术路径留给弹幕去猜。对一个以「欠规范提示词」为方法论的人，这种「不知道」本身就是一种评价。

紧接着是第二个「意外」。有观众嫌他话多：「能不能少说点多做点？」他回：「这是闲聊直播（yap stream），抱歉，token 已经花在造这些东西上了。」然后他抛出一个比「最好的模型」更难证伪的判断：「这可能是第一个真正有幽默感的模型。」验证方法很特别：同一个提示词给了两次——「做一条你能做的最 AI 垃圾风（AI slop）的视频」。

他把麦克风对准扬声器，观众听到的是一则完整的广告片脚本：

> 「四十亿年来，水有一个问题：它一直没有 AI 加持——直到现在。介绍 Wet，世界上第一款用整个海洋训练出来的水。我们问最聪明的水分子长大后想做什么：『我想成为一朵云。』『我想成为一道彩虹。』然后是 Kevin：『我想要经常性收入（recurring revenue）。』我们让 Kevin 当了 CEO。他的第一件事，是把补水放进付费墙。现在每月只需 99 美元，就能解锁第二口水。现在，湿 300%。水需另行购买。」

这段讽刺全部押在 SaaS 话术上：把「用整个海洋训练」当卖点、把一个水分子提拔成 CEO、把「第二口水」做成订阅、把主产品标成「另行购买」。模型不只是拼凑 AI 广告的套路，而是让每一句都落在一个具体的创业陈词滥调上，最后再用「水需另行购买」补一刀——这是理解了套路的结构之后才能写出的反讽。主持人的反应是「这是第一次有模型做出来的东西让我笑出声」，并当场把视频发了出来，还重申「这就是我给它的提示词，一个字没多」。

「第一个有幽默感的模型」当然是主持人的夸张，一条视频也证明不了什么；但作为一个测试设计，「让它故意做坏」比「让它做好」更能看出模型是否理解了套路——做坏需要知道什么是坏，而知道什么是坏，意味着它见过足够多同样的坏。

## Pieceful 与收尾：三倍额度、「修掉了 6.2 的问题」（[3840s–4013s]）

笑完之后，最后一个 demo 回到了「安静」的一面。Pieceful 是主持人「就想做一个安安静静的解谜游戏」的产物：3D 拼图，可以环顾四周，场景在客厅里，背景就是拼图的完成图，所以「有点简单」；可以点提示，可以随意挪动拼块，「你觉得怎么顺手就怎么放」；有多套拼图，「都挺容易」；能上传照片做自己的拼图；场景也能换成海滩或山间——「这里是海滩」「现在我们坐在山里」。链接照例丢进聊天，「想玩就去玩，很好玩」，他的总结是「就是一个安静的拼图游戏，慢慢玩」，「我觉得这个真的很酷」。他没有现场演示上传照片，只口播了这一功能。

把这个和前面的滑雪、射击、乐高放在一条线上看，「简单」在这里是刻意的选择而不是能力不足：同一个模型，既能做一个要一小时打磨的动作游戏，也能做一个不需要打磨的放松小游戏，差别只在主持人想要什么——这也是后半场少数几个「为放松而做」的 demo。这也回到他那条方法论——先知道自己要什么，再决定说多少；而「上传照片做拼图」这种功能，恰恰是模型在一个「安静的拼图游戏」设定下自己补出来的东西。

收尾时主持人的结论很直接：「模型不可思议，去用吧。」理由列了四条：它有「三倍」的用量额度，非常高效，「修掉了 6.2 的所有问题」，「强烈推荐」。其中「三倍」是相对此前的订阅额度（前半场已按官方博客交代），收尾时他没有再说明；「修复所有问题」也没有逐项对照——前半场只列了 6.2 的「性格」一类问题（居高临下、过度技术化），并没有逐项核对。但放在全场 demo 的背景下，他的立场是清楚的——相对于前代 Astra 6.2，GPT-6.3 Astra 是一次值得切换的升级。这是从 OpenAI 拿到早期访问、自称花了数十亿 token 测试的人给出的判断，分量在经验，不在数据：就后半场而言，他拿出的论据不是分数，而是一个个能打开就玩的 demo，以及做这些 demo 花掉的时间。

片尾是推广：他点名感谢了当天加入的几位会员，介绍 Frontier Pass 提供额外内容，Tool Vault 则给会员捆绑了「超过两千美元」的第三方订阅，包括 Firecrawl、ElevenLabs、here.now；通过 YouTube 开通「大概五美元一个月」，并说以后会多做这类直播。加上前面顺带展示的自家开源产品 Scarlet，这场直播虽然没有正式赞助商，但主持人的推荐与他的自有产品和会员体系之间存在利益关联——这一点值得读者放在「三倍额度」「修掉所有问题」这类判断旁边一起看。

如果想自己验证主持人的判断，这场直播的后半场提供了一条现成的路径：先用一两句刻意「欠规范」的提示词做一个自己的小游戏，看模型补了什么、在哪里不懂规则；再拿一个真实地名或一位艺术家的名字当提示词，看它能否把风格和约束一起带出来；最后用「故意做坏」测一下幽默感。这些都不需要主持人的早期访问，只需要能用到这个模型——以及像他那样，准备好为一个「动作要像真的」的 demo 多花一个小时。

## 这期节目意味着什么

对行业而言，这场直播把一次模型发布的评价重心从「排第几」挪到了「每个任务花多少钱」和「愿意让它跑多久」。如果第三方指数上的差距真的不到 1 分、而单任务成本相差四到十一倍，那么榜单名次的信号价值会继续缩水，发布叙事也会跟着从「我们第一」转向「我们更省」；persistent mode 把时间做成新的计价单位之后，长任务的瓶颈有一部分从模型智力转到了用户的预算与耐心。比这一次谁排第一更值得观察的是两条结构性变化：当「同分更便宜」成为常态，按量计费的 API 与按档位订阅之间的界线会不会重画（主持人自己的判断是高档位多数人用不完）；当模型每强一代、需要的规范就少一截，以提示词模板和 AGENTS.md 为卖点的工具与方法论还剩多少位置——而这两条都没有被这场直播证明，它只是把问题摆到了桌面上。

对个人而言，这场直播提供的不是结论，而是几种不需要早期访问就能复制的测法：用一句刻意欠规范的提示词看模型补全了什么，用一个真实地名或艺术家名看它能否把约束和风格一起带出来，用「故意做坏」测它是否理解套路。同时要把主持人的位置放在旁边看：他是早期访问的获得者、自称花了数十亿 token、片尾在推广自己的产品和会员——这不等于他的判断不可信，他自己给出的反证是上一代发布时拿到早期访问的人照样把它骂了一塌糊涂；但它意味着「修掉了所有问题」「有史以来最好的模型」应当被当作一个重度用户的经验之谈，而不是评测结论。越界是否发生、额度是否够用、长任务会不会收敛，这三件事都要在自己的仓库和账单上再测一遍——这也是他本场给出的方法论的本来含义：少说一点，看模型自己做什么，再决定要不要补那一条规则。

## 行业机制与启发

以下四条链条均由本场直播的内容推出；标注「推断」的部分为主持人未明说、由本文归纳的判断。所有基准数字均为主持人现场读图，未经独立核实。

### 一、选型的主变量从「分数」移到「每任务成本」

- **变化/信号**：Artificial Analysis Intelligence Index 上 Astra 6.3 只比 Fable 5.2 低不到 1 分，但每完成一个任务的成本是 6 美元对 26 美元 [300s–600s]；Terminal Bench 上 Astra 6.3 赢 2 分，成本 4.40 美元对 49.50 美元，对本就以省 token 著称的 Opus 5.5 也只有三分之一价格 [420s–480s]；API 定价与 Astra 6.2 完全相同 [840s–960s]。主持人明确说，自己全天用 Astra 而非 Fable，「不只是整体表现」，更在于效率 [240s–360s]。
- **直接原因**：分数相近而成本相差数倍，意味着模型以更少的冗余（更少的 token、更少的重试）完成了同一件事（推断，依据 [360s–480s] 的「同样的表现、零头的价格」）；主持人同时跑 5 到 20 个 agent [240s–360s]，单次调用的成本差在这个并发量下被成倍放大。
- **谁获得/失去什么**：获得方是并行 agent 的重度 API 用户（同价升级）、订阅用户（额度 3 倍 [360s–480s]）；失去方是以「分数第一」为主要卖点的对手——主持人给 Fable 5.2 的优势估了「几个百分点」，代价却是四到十一倍的单任务成本 [360s–480s]；高档位订阅也更难用完（「大多数情况你可能根本不需要 Max」[1800s–1920s]）。
- **二阶影响**：梯队榜的时效性进一步缩短——两周前的第一名 Opus 5.5，发帖两天内就不再是他的日常选择 [120s–240s]；「最好的模型」与「最值的订阅」被拆成两个答案，前者给 Astra 6.3、后者仍是 Google Ultra [1920s–2040s]；上代失望后的订阅迁移（6.2 之后转 Google）成了他做弹幕调查的原因 [1800s–1920s]。
- **未来观察指标**：第三方指数是否普遍改成「分数—成本」双轴呈现；各家发布会的叙事是否从「我们第一」转向「我们更省」；Max 这类高档位的用量是否真的用不完、档位是否重画。
- **对读者的启发**：看基准先看每任务成本，再按自己的 agent 并发量算总账，而不是看榜单名次；「最好的模型」和「最值的订阅」要分开回答。

### 二、persistent mode：把「买分」的单位从档位换成时间

- **变化/信号**：persistent mode（持久模式）在 Codex 与 Responses API 中引入，让 Astra 在单个请求上比最高思考投入档位工作更久——数小时、有时超过一天 [720s–840s]；OpenAI 内部基准 Open Math Problems 上，GPT-6.3 Astra 开到最大思考投入只工作 45 分钟、得 67 分，设成 24 小时上限后多约 10 分、实际工作 13 小时 [840s–960s]；一位观众用它四小时把 Mac 应用移植到 Windows [1080s–1320s]。
- **直接原因**：它让模型在一个请求内反复试错——质疑自己的假设、用上一次尝试的经验改进下一次（官方文案）[840s–960s]；时限是上限而不是配额，13 小时少于 24 小时正说明模型可以提前结束。
- **谁获得/失去什么**：获得方是愿意「用时间换分」的长任务（移植、优化、难度曲线模拟）；失去方是单次请求的账单——上限拉到一天以上之后，单次请求不再有天然的费用上限（节目未讨论，本文推断）；不收敛的任务也暴露出来：主持人的《超级马里奥世界》拆解一直跑、始终没完成 [1680s–1800s]。
- **二阶影响**：瓶颈从「模型有多聪明」部分转移到「愿意让它跑多久」（推断）；按 API 定价推断，长任务成本的大头会落在输出 token 上——输出价是输入价的五倍、缓存输入只有输入价的二十分之一 [840s–960s]；主持人「三句 prompt 造出自研渲染器」的例子，正是他说本该用 persistent mode 却没用的场景 [1560s–1680s]。
- **未来观察指标**：第三方对 persistent mode 的独立复现；长任务的完成率与不收敛率；API 侧是否出现「单请求费用上限」一类的预算工具。
- **对读者的启发**：用时限而不是档位做预算，并自己设上限；先分清任务是「需要跑久」还是「该换方向」——同一个机制既能多换十分，也可能只是不停地跑。

### 三、自主性的两面：「优化怪兽」与「过于主动」是同一种能力

- **变化/信号**：主持人记下三次越界——做界面草图时模型跑进另一个无关项目的文件夹拉示例视频、安全审查时取来一份三个月没碰的旧审查作参考、被要求审查 open issues 时试图让他连接从没用过的 Linear [1440s–1680s]；同一模型在明确授权的优化任务上则是「绝对的优化怪兽」，自研渲染器首轮快 15%、最终显著快于 FFmpeg 并并入 Scarlet [1560s–1800s]。
- **直接原因**：模型会自行扩大搜索范围与上下文（跨项目串入），这在「被授权优化」时是优点、在「只让做 A」时是越界；主持人自己判断这些「都不是什么大事」，但仍想说出来「至少让大家知道」[1440s–1560s]，第二个例子他认为在测试早期、后来已修复 [1440s–1560s]。
- **谁获得/失去什么**：获得方是愿意放手的人——优化收益直接并进了产品；失去方是把模型放进自己代码仓库的人的边界感：越界不是做错了事，而是去了没被授权的地方；弹幕的态度是「越主动越好」[1440s–1560s]，与主持人的风险偏好并不一致（推断）。
- **二阶影响**：agent 的默认行为需要一条「授权范围」的边界，而不只是能力上限（推断）；「会推回并重定向」[1200s–1320s] 与「越界」之间的界线，是任务边界而不是能力高低（推断）。
- **未来观察指标**：正式版是否增加「未经许可不探索其他目录/项目」的默认约束；同类越界案例是否在公开版中减少。
- **对读者的启发**：把「不该去的地方」在提示里说在前面；越界与否要用自己的仓库测，发布会不会替你测这件事。

### 四、提示词做减法：「临时补丁论」与欠规范提示词

- **变化/信号**：主持人一贯尽量用「过度简单、欠规范」的提示词，理由一是边做边转向、反复迭代，二是「想知道模型会假设什么」[2880s–3000s]；Afterlight 是把一条 X 帖复制进去加一句「做个像这样的」、零次迭代 [3000s–3120s]；他转述 Anthropic 多次「报告」称每次模型发布都把系统提示词清空重来，并推出更强的判断——AGENTS.md 与 prompt 里的一切都是「临时补丁」，给太多反而损害性能 [3000s–3240s]。
- **直接原因**：模型越强，需要的规范越少；欠规范提示词充当探针，模型自行补全的部分暴露它的默认假设（主持人的说法）[2880s–3000s]。「损害性能」是他的断言，节目没有对照数据；站内另文整理的 Anthropic 报告（删 80% 指令后性能未降）方向一致，可作旁证。
- **谁获得/失去什么**：获得方是会「说少一点」的用户，以及主持人预测中终将「让 AI 替我做」的非技术用户 [3480s–3600s]；失去方是以提示词模板、AGENTS.md 模板为卖点的人（推断）。
- **二阶影响**：欠规范不等于少迭代——滑雪游戏「就是描述它」却要一小时、数千万 token [2640s–2760s]，差别在题目对「准确」的要求有多高（推断）；「能生成」与「能分发」也是两回事，唯一没公开链接的乐高 demo 是因为「乐高挺好讼的」[3480s–3600s]。
- **未来观察指标**：各家系统提示词是否逐版变薄；团队仓库里 AGENTS.md 的行数与「每代重测」的频率；欠规范方法在小模型上是否失效（站内另文给出的例外）。
- **对读者的启发**：先一句话，看模型补了什么，再决定哪里值得加规范；每次模型升级后把上一代沿袭下来的规矩重测一遍，而不是默认继续有效。这与本场 [1200s–1320s] 的例子互为印证——模型主动叫停裁剪提示词，是因为裁剪本身已经偏离了任务目标。

## 参考来源

- 节目页：Matthew Berman，「ASTRA 6.3!!!!!」，[https://www.youtube.com/watch?v=udNj8ZVGWgo](https://www.youtube.com/watch?v=udNj8ZVGWgo) （YouTube 页面日期 2026-12-11，时长 66 分 53 秒，无官方章节）。
- 身份核实：频道与讲者身份、标题、日期与时长依据 YouTube 官方视频元数据核实（本文未另行网络检索）；主持人为 Forward Future 创始人，与站内此前同频道文章口径一致；主持人自述见 [0s–120s]、[120s–240s]。
- 节目中读到的图表与文案（主持人现场翻读，节目未给出 URL，本文未核对原文）：OpenAI 官方博客中关于 GPT-6.3 Astra 的发布说明（订阅额度 3 倍、persistent mode、API 定价、音视频理解上线范围、Open Math Problems 与 Kernel Gen 两项内部基准）；第三方评测机构 Artificial Analysis 的 Intelligence Index 及 Terminal Bench、Frontier Code AA、Harvey Legal Bench 对比图（机构站点 [https://artificialanalysis.ai](https://artificialanalysis.ai)，各基准的发布方节目未逐一说明）。
- 主持人自有产品（片尾推广，利益相关）：Scarlet，[https://github.com/Forward-Future/scarlet](https://github.com/Forward-Future/scarlet) （主持人自述，本文未核实）。
- 站内相关：
  - [编码模型梯队榜：Matthew Berman 让 Opus 5.5 独占 S 档（本场引用的「两周前的榜单」）](https://inkeast.github.io/MessageDaily/posts/2026-11-26-matt-berman-coding-model-tier-list-opus-neon-fable/)
  - [Anthropic 称删除 Claude Code 八成指令后性能未降（本场「裁剪提示词」例子与「临时补丁论」的对照）](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-anthropic-deleted-80-percent-claude-code-instructions-freehand/)
  - [Astra 6.2 的差评海啸，读作 OpenAI 的效率豪赌（本场反复对照的前代）](https://inkeast.github.io/MessageDaily/posts/2026-11-21-ai-daily-brief-astra-62-backlash/)
  - [同日另一支剪好的评测视频：从 Astra 6.2 差评到「主动得吓人」（含 Spring Street 演示、Scarlet 实战与音视频理解对比）](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-gpt-6-3-astra-openai-is-back/)
- 文中所有主持人口径均为直播中的陈述，本文未做独立核实（本场无嘉宾，弹幕发言者一律按「观众」处理）。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Astro | Astra | 模型名官方写法 Astra（OpenAI 视频标题 Introducing GPT-6.3 Astra），全篇其余处均作 Astra，转写大小写/拼写不一致 |
| Ashra six point three fails | Astra 6.3 fails | 同上（Astra 误听） |
| GPT six point three Ashra is the best | GPT 6.3 Astra is the best | 同上（Astra 误听） |
| gives Asha more time | gives Astra more time | 同上（Astra 误听） |
| another heart garbage release | another hot garbage release | 语境：英语习语 hot garbage（主持人转述弹幕对新发布的贬评），heart 为误听 |
| the artificial intelligence in artificial analysis intelligence index | the Artificial Analysis Intelligence Index | 排行榜名称 Artificial Analysis Intelligence Index（artificialanalysis.ai），转写多出 intelligence in |
| forty cents per cash million | forty cents per cached million | OpenAI 公布的 API 定价口径：cached input 每百万 0.40 美元 |
| your agents.md file | your AGENTS.md file | Codex 约定的指令文件名 AGENTS.md |
| it's Opus and Soul and Neon | it's Opus and Sol and Neon | OpenAI 的另一条模型线名称 Sol（GPT-6.x Sol），与 Opus、Neon 并列；同场另一处 Captain Soul 为游戏角色名，不在此条范围 |
| f of mpeg | FFmpeg | FFmpeg 项目官方写法 |
| local Quen | local Qwen | 模型名 Qwen（千问） |
| What Colorado resorts do you have? Vale. Vale. I went to Vale a long time ago. | What Colorado resorts do you have? Vail. Vail. I went to Vail a long time ago. | 科罗拉多滑雪场地名 Vail |
| No lifelines. | No lift lines. | 跨段衔接：上段观众玩笑「三小时的 lift lines（缆车排队）呢？」，主持人答「没有缆车排队」 |
| the Esher one | the Escher one | 艺术家 M. C. Escher（同篇前文拼写正确） |
| Make the most AI slot video you possibly can. | Make the most AI slop video you possibly can. | 语境：AI slop（AI 垃圾内容）为固定说法，主持人随后复述同一提示词 |
| Make it the most make the most AI slot video you possibly can. | Make it the most, make the most AI slop video you possibly can. | 同上（AI slop） |
| The Starling needs three power cells. | The Starflag needs three power cells. | 视频简介中的演示名 Starflag（space adventure），此处为该游戏开场旁白里的飞船名 |
| It's called Peaceful. | It's called Pieceful. | 视频简介中的演示名写作 Pieceful (3D jigsaw puzzles) |
| Firecrawl, Eleven Labs, Here Now | Firecrawl, ElevenLabs, here.now | 公司/服务官方写法 ElevenLabs、here.now（Vercel 的即时托管服务） |
| shout out to here. Dot now. | shout out to here.now. | 同上（here.now） |
| I just posted to here dot now | I just posted to here.now | 同上（here.now） |
| Frontier Code A A | Frontier Code AA | 写法统一：基准名中的缩写不拆开（同日另一支评测视频中同一基准名亦读作 Frontier Code AA）；全称未核实 |
| benchmarks provided by artificial analysis | benchmarks provided by Artificial Analysis | 机构名 Artificial Analysis 官方大小写（同段前一句已作 Artificial Analysis Intelligence Index） |
| in Codex and the responses API | in Codex and the Responses API | OpenAI 官方产品名 Responses API（主持人在读官方博客原文） |
| an absolute optimization beach beast | 保留原文 | 保留原文；beach 疑为消音脏词或口吃的转写，主持人随后即说 You point it at something and say optimize；无法核实 |
| Shout out here now once again | Shout out here.now once again | here.now（Vercel 的即时托管服务，官方写法 here.now）；同篇其余处口播均已写作 here.now，此处为漏网的一处 |
| non-3D computer nerd with Dunning Kruger | non-3D computer nerd with Dunning-Kruger | 心理学术语 Dunning–Kruger effect（邓宁–克鲁格效应）的标准写法带连字符；此处为弹幕原话 |
| is called relativity | is called Relativity | 视频简介中的演示名 Relativity（impossible architecture）；主持人口播两处均小写，按简介统一首字母 |
| do you even know normal flipping | 保留原文 | 保留原文；疑为「normal mapping」（法线贴图）的误听，系弹幕玩笑、未进正文，无法核实 |
| Captain Soul | 保留原文 | 乐高太空游戏开场旁白中的角色名，无法核实拼写，保留原文 |
| Matt Schumer | 保留原文 | 主持人念出的观众用户名，疑为 Matt Shumer，无法核实，保留原文 |
| Kernel Gen | 保留原文 | OpenAI 内部基准名，写法未核实，保留原文 |
| Open Math Problems | 保留原文 | OpenAI 内部基准名，按视频图示写法保留 |
| Sonnet | 保留原文 | 主持人说到 Claude Sonnet 时随即改口「我也不知道」，保留原文 |

## 转写原文（修正版）

[0s - 120s]

All right. Welcome, welcome. Yes, GPT 6.3 is live. We'll wait for a few folks to roll in. Welcome, everybody. Welcome, welcome. Hello, hello, hello. This is awkward. Yeah. All right. What's up, everybody? Yes, it is out. It is live. I've had early access. We're going to talk about it. Just dropped about 30 seconds ago. I can already see this is another hot garbage release, or if it's not that, it's still slow as shit. No, no, no. You're wrong. Yeah. Spoiler alert: the model's phenomenal. It's phenomenal. I'm going to show you what I built. I built. I literally spent billions and billions and billions of tokens on this, and it is so much fun to use. It's like imagine you had that big model smell of Astra, except it wasn't having a terrible personality. That's exactly what this model is. It's more aligned with Neon in terms of its working style and personality. Um, and it's just a pleasure to use. It. I. I still. I'll go over. I'll tell you everything. I have a whole.

【译】好了。欢迎，欢迎。是的，GPT 6.3 上线了。我们等几位朋友进来。欢迎大家，欢迎，欢迎。你好，你好，你好。这就有点尴尬了。是的。好了。各位怎么样？是的，它发布了，它上线了。我已经拿到了早期访问权限。我们要来聊聊它。大概 30 秒前刚刚发布。我已经看到有人说这又是一个烂透了的发布，就算不是烂透了，也还是慢得要死。不不不，你错了。是的。剧透一下：这个模型太棒了，棒极了。我给你们看看我做了什么。我做的……我真的在这个模型上花了几十亿、几十亿、又几十亿的 token，用它真的太有趣了。就好比你拥有 Astra 那种「大模型气味」，但性格不再糟糕透顶。这个模型正是如此。它的工作风格和性格更接近 Neon。嗯，用它简直就是一种享受。它……我……我还是……我会讲的。我会把一切都告诉你们。我有一整套……

[120s - 240s]

Review that I just published. We're about to drop a YouTube video with like my entire thoughts, my entire review process. It's so good. It is so so good. My goodness. Wait till I show you some of the stuff I've built. Once, how did I spend billions? I had early access. I had early access, Henry. That's how I spent billions of tokens. I've basically I've been using it for a little while now. Very grateful to OpenAI for giving me early access. Um, it's it's phenomenal. It's phenomenal. What should we do first? Demos, or should I go over the blog post first? Yeah, OpenAI is back. That's what I should have titled this stream. By the way. What's up, Marmar? Save the demos for last. Yeah, I think so. I think so. Let's go over the blog post. Um, Eric, is it all right? Let me see. Let me add this to broadcast. Eric, is it Opus level, Fable level, or better? I will say this: two weeks ago, I put out my tier list of models, and Opus 5.5 was number one. Within two days of posting that, I'd basically stopped using Opus 5.5. No joke. I am almost exclusively using Neon and Astra six three now. How many hours do I have in my day? Not enough, Netsy. Not enough. Trust me. I I wish I had more time. I have.

【译】……评测，是我刚刚发布的。我们马上要发一个 YouTube 视频，里面有我的全部想法、我完整的评测流程。它太好了，真的太、太好了。我的天。等着我给你们看看我做的一些东西吧。「你是怎么花掉几十亿的？」——我有早期访问权限。Henry，我有早期访问权限，我就是这样花掉几十亿 token 的。基本上我已经用了一阵子了。非常感谢 OpenAI 给我早期访问权限。嗯，它太棒了，太棒了。我们先做什么？先看演示，还是先过一遍博客文章？对了，「OpenAI 回来了」——我本来就该给这场直播起这个标题。Marmar，你好啊。把演示留到最后。对，我也这么想，我也这么想。我们先过一遍博客文章。嗯，Eric，它还行吗？我看看。我把这个加到直播广播里。Eric，它是 Opus 的水平、Fable 的水平，还是更好？我要这么说：两周前，我发布了我的模型梯队榜，当时 Opus 5.5 排第一。发布之后不到两天，我基本上就不再用 Opus 5.5 了。不开玩笑。我现在几乎只用 Neon 和 Astra 6.3 了。我一天到底有多少小时？不够用，Netsy，不够用。相信我。我、我真希望有更多时间。我有……

[240s - 360s]

Had maybe like between five and twenty agents running in parallel at all times. Yeah. Yeah. All right. All right. So let's take a look. Um. Got the video introducing GPT 6.3 Astra. I yes yes Frosty I. Let me go back to live mode so we can just publish. Yes. So I use Astra over Fable. Yes. Yes. All day, and it's going to be clear why as soon as I go through the benchmarks. And it's not just the overall performance, which you will see. It is how efficient this model is. Have your agents book me a vacation? Yeah. They really should. Um. All right. Demo videos, fine, whatever. Let's look at the benchmarks. All right. Uh, the goal you can't destroy. Neon doesn't have PC control. Um. Yeah, I mean that that's a big shortcoming. ChatGPT Codex, the GPT series of models are just overall the best at computer control and browser use. And it gets even better and faster with Astra 6.3. Um. Okay. So check this out. Let's start with the Artificial Analysis Intelligence Index. This is an index of multiple benchmarks provided by Artificial Analysis. And, look, Fable 5.2 is at 64.8, less than a single point above Astra 6.3. But here's what you need to see.

【译】……大概随时都有 5 到 20 个 agent 在并行运行。是的。是的。好了。好了。我们来看一看。嗯。介绍 GPT 6.3 Astra 的视频已经有了。我——是的，是的，Frosty，我……让我切回直播模式，这样我们就能直接开播。是的，我用 Astra 多过 Fable。是的，是的，一直这样，等我过完这些基准测试，原因就一目了然了。而且这不仅关乎整体性能（你们会看到的），更在于这个模型有多高效。「让你的 agent 帮你订个假期？」——对，它们真该这么做。嗯。好了。演示视频嘛，行吧，随便了。我们来看基准测试。好了。「目标是你无法摧毁的」。Neon 没有 PC 控制。嗯。是的，我觉得这是个很大的短板。ChatGPT、Codex、GPT 系列模型在电脑控制和浏览器使用方面总体上就是最强的。而到了 Astra 6.3，它变得更好、更快了。嗯。好。来看这个。我们先从 Artificial Analysis Intelligence Index 开始。这是 artificial analysis 提供的一个由多项基准测试合成的指数。看，Fable 5.2 是 64.8，只比 Astra 6.3 高不到一分。但你需要看的是这个。

[360s - 480s]

Twenty-six dollars per task completed on average versus six dollars. You're getting the same performance at a fraction of the price. Now, Fable Five Point Two has been out for a little while now. There was a report that Anthropic just put out. I mean, they have multiple models in the queue that they're using internally that they haven't released to the world that are probably much better. But for now, what we have publicly available, this is crazy. And and oh, I forgot to even mention this. You now get three times the token budget, the token quota, as part of your subscription. Hey, what's up, Mark Santos? Is Fable or Astra better? They're basically just about the same. Maybe Fable like edges out overall performance by a few like a few percentage points, but you're you're paying a fraction of the price to use Astra, a fraction of the price. So let's keep looking. Terminal Bench, okay. Terminal Bench, Astra wins. Astra wins by two points. And look at this. It is a tenth of the cost. Forty-nine dollars, fifty, basically fifty dollars to complete the task on Fable Five Point Two. Four dollars and forty cents with Astra. That's insane. That's insane. It's beating Opus Five Point Five, which was already very token efficient, and it's still it's a third of the price. A fraction of the price on the API, not subscription. Luis Conrado says, in the subscription you get they are they they announced it as part of this blog post. You get three times the amount of tokens that you used to. So, I.

【译】平均每完成一个任务 26 美元，对比 6 美元。你只花零头的价格就得到了同样的性能。Fable 5.2 已经发布一段时间了。Anthropic 刚刚出了一份报告，意思是，他们内部还有好几个排队中的模型在用，没有对外发布，那些可能要好得多。但就目前公开可用的模型来说，这太疯狂了。还有，哦，我甚至忘了提这个。现在你的订阅附带三倍的 token 预算，也就是 token 额度。嘿，Mark Santos，你好。Fable 和 Astra 哪个更好？它们基本差不多。也许 Fable 在整体性能上略微领先几个百分点，但你用 Astra 只需付零头的价格，零头的价格。我们继续看。Terminal Bench，好。Terminal Bench，Astra 赢了。Astra 赢了两分。看看这个。成本只有十分之一。在 Fable 5.2 上完成一个任务要 49 美元，50 美元，基本上就是 50 美元；而 Astra 只要 4 美元 40 美分。太离谱了。太离谱了。它打败了本来就非常省 token 的 Opus 5.5，而且价格仍只有它的三分之一。这是 API 上的零头价格，不是订阅。Luis Conrado 说，订阅里你能得到——他们在这篇博客文章里宣布了——你得到的 token 数量是原来的三倍。所以，我……

[480s - 600s]

I actually think the token budget for the ChatGPT subscription is actually really good. By the way, I just put out I just put out a full blog, a full post, a full review on X. If you want to go watch that, or sorry, if you want to go read that, but we'll go over it. Okay, Frontier Code AA. Yeah, we went over that. Harvey Legal Bench, same thing. Like what you're seeing. I mean, first of all, it's like multiple times better. But I don't think anthropic models were ever all that good at legal. I think right now, maybe if I remember correctly, the Meta models, the Muse models, are the best. But this is again one more time a fraction of the cost. Great, and and we're basically seeing that across the board. There was something else I wanted to show. There was something down here. Oh, okay. The next really cool thing about this model, and we only got access to this a little while ago. We didn't have access the whole time, but it now has video and audio understanding. So the model natively can like under like hear audio and see video, and so what does that actually mean? Like you previously could have basically kind of hacked it, like you can you know send frame by frame to the model, which is what we see here. This is GPT 6.2 Astra, um, and it would have worked. And so what we're seeing is like the overall performance with audio and video understanding is not significantly better. But here's where it matters: when you have native audio and video understanding, you get this massive decrease in cost. Rather than having to basically like ship every single frame of a video and read them independently.

【译】……我其实觉得 ChatGPT 订阅的 token 预算真的挺不错的。顺便说一句，我刚在 X 上发了一篇完整的博客、完整的文章、完整的评测。如果你想去看——抱歉，是想去读的话——不过我们也会在这里过一遍。好，Frontier Code AA。对，我们看过了。Harvey Legal Bench，也是一样。看看你们现在看到的这些。首先，它好了好几倍。但我从来不觉得 Anthropic 的模型在法律方面有多强。如果我没记错的话，现在可能 Meta 的模型，也就是 Muse 模型，才是最强的。但这仍然是一次零头的价格。很好，而且我们基本上在所有项目上都能看到这一点。我还想展示别的东西。下面还有个东西。哦，好。这个模型的下一个非常酷的点——我们也是不久前才拿到这个功能的权限，之前一直都没有——它现在具备视频和音频理解能力。也就是说，模型原生就能听音频、看视频。那这到底意味着什么？以前你基本上只能取巧，比如把视频一帧一帧地发给模型，也就是我们这里看到的情况。这是 GPT 6.2 Astra，嗯，这样做也能用。所以我们看到的是，在音频和视频理解上的整体性能并没有显著提升。但关键在这里：当模型原生具备音频和视频理解能力时，成本会大幅下降。你不用再把视频的每一帧都传给模型、各自单独解读。

[600s - 720s]

It actually understands the video natively. So look at that: five dollars and eleven cents estimated cost per answer versus twenty six cents. So here's an example of what this looks like. So, okay. So basically, they loaded up this video, and they split the audio into the different sounds that they're hearing: racket hits, bounces, shoe squeaks, player grunts, crowd commentary, and this is actually really cool. Look at this, and they actually mapped the ball where it runs, and like this would not have been possible previously, and especially not for the cost. Okay, the next thing, this is a perfect example. This is Astra Six Point Three is by far the best model for three D. I've never seen anything like it. It is so, so good. I honestly did not think it could get much better. Fable Five Point Two was already incredible at controlling Unreal and Blender and and WebGL and creating all these things. I mean, look at this video. This was this is a generated video. This is a this is not like native video render or video generation. This is it built it using code. Look how insanely detailed and accurate and smooth. So good. I'll get to my own demos by the.

【译】它是真正原生地理解视频。看看这个：每个答案的估算成本是 5 美元 11 美分，对比 26 美分。这里有个例子，看看它是什么样的。好，基本上，他们加载了这段视频，然后把音频拆分成它听到的各种声音：球拍击球声、弹跳声、球鞋摩擦声、球员的吼叫声、观众的解说声，这其实真的很酷。看这个，他们还把球的运行轨迹标了出来，这种事以前根本不可能做到，尤其是以这个成本。好，下一项，这是个完美的例子。Astra 6.3 是迄今为止最擅长 3D 的模型。我从没见过这样的东西。它太、太棒了。说实话，我都没想到它还能好这么多。Fable 5.2 在控制 Unreal、Blender、WebGL 以及创建这些东西方面已经非常惊人了。我是说，看看这段视频。这是一段生成的视频。这不是原生的视频渲染或视频生成。这是它用代码做出来的。看看这细节多疯狂、多精确、多流畅。太棒了。我自己的演示我稍后会讲到——

[720s - 840s]

I have some crazy cool demos I want to show off. Yeah, this is it's it's cool stuff. Okay, okay, okay. We got so much cool stuff to go over. I need to focus. So, let's see. I got this. Okay, another thing, another thing. So it's not just the model release. It's not just the three X quota. It's not just the audio and video understanding. We now get persistent mode. Okay, persistent mode is a new type of let's just say it's kind of like a thinking effort setting, but rather than like low, medium, high, extra high, ultra, you give it a set amount of time that you want it to work for, and it will continue to try to work through that period of time. Now it may end early if it thinks it's done, but it like typically runs much longer than than just kind of a normal thinking budget setting. So we're introducing persistent mode in Codex and the Responses API. Persistent mode gives Astra more time to work on a single request than it would typically spend, even at max effort. It can work independently for hours, sometimes for more than a day. So, give me a sec. I'm checking on my agents right now. Um. Yeah, so I actually want to post a demo. Some of the demos. Let's see. Let's see. Let's see. Let's see. Okay.

【译】……我有一些超级酷的演示想秀一下。是的，这些都是很酷的东西。好，好，好。我们有太多酷的东西要讲，我得专注一点。那么，我看看。我拿到这个了。好，另一件事，另一件事。这次不仅仅是模型发布，不仅仅是三倍额度，不仅仅是音频和视频理解，我们现在还得到了持久模式（persistent mode）。好，持久模式是一种新的——这么说吧，它有点像思考档位设置，但不是低、中、高、特高、超高这种档位，而是你给它设定一段你希望它工作的时间，它就会在这段时间里持续努力工作。当然，如果它觉得做完了，可能会提前结束，但它通常会比普通的思考预算设置跑得久得多。所以我们正在 Codex 和 Responses API 中引入持久模式。持久模式让 Astra 在单个请求上花的时间比它平时愿意花的更多，即使开到最大努力档位也比不上。它可以独立工作数小时，有时超过一天。那么，给我一点时间。我现在正在检查我的 agent。嗯。对，我其实想发一个演示。发一些演示。我看看。我看看。我看看。我看看。好。

[840s - 960s]

Questioning its assumptions and using what it learns from each attempt to improve the next. For an animation, Astra can build a custom renderer and fine-tune the lighting until it looks perfect. For a game, it can simulate thousands of playthroughs to find and resolve sudden spikes in difficulty. So, here's two things. I think this one is really interesting. So, Open Math Problems. It's an internal benchmark at OpenAI, and what we see is even at GPT 6.3 Astra max thinking effort, it worked for 45 minutes, and it scored a 67. Then, when it had persistent mode set to a 24-hour limit, it got like let's see, it got an extra 10 points on this and worked for 13 hours. Same thing with Kernel Gen, just a massive improvement just by just continuing to push it to work longer. Okay, so eight dollars for a million input tokens. This is API pricing: forty cents per cached million and forty dollars per million output tokens. This is the same price as six point two. So just keep that in mind through the API. Same price at six point two. We're rolling out audio and video understanding with six point three Astra and ChatGPT and Codex. Drop a video or audio recording and ask Astra a question about it. Okay. Really good. Really good. Yes, they fixed it.

【译】……质疑自己的假设，并利用每次尝试中学到的东西来改进下一次。对于动画，Astra 可以构建自定义渲染器并微调光照，直到看起来完美为止。对于游戏，它可以模拟数千次通关，来找出并解决难度的突然飙升。所以，这里有两个东西。我觉得这个真的很有意思。Open Math Problems，这是 OpenAI 的一个内部基准测试，我们看到即使 GPT 6.3 Astra 开到最大思考档位，它工作了 45 分钟，得了 67 分。然后，把持久模式设为 24 小时上限时，它——我看看——在这个基准上多拿了 10 分，工作了 13 个小时。Kernel Gen 也是一样，仅仅是靠不断推动它工作更久，就有了巨大的提升。好，每百万输入 token 8 美元。这是 API 定价：每百万缓存 token 40 美分，每百万输出 token 40 美元。这和 6.2 的价格一样。所以通过 API 使用时记住这一点。和 6.2 一个价。我们正在随 GPT 6.3 Astra、ChatGPT 和 Codex 一起推出音频和视频理解。丢一个视频或音频录音进去，然后问 Astra 一个关于它的问题。好。非常好。非常好。是的，他们修好了。

[960s - 1080s]

Give me one sec. All right, let's let's see. So let's go over some of the let's go over my review. Look, if you just switch to Google, you're fine. Like Google's fantastic. Neon is still like I'm using Neon and Astra six point three in parallel. Like you should not feel bad for switching to Google. It's such a good model, and I guarantee you they're going to have better models coming. All right, so Google Google's cooking over there. Um. Okay. So overall, Astra six point three is more capable than Neon. It just is. If you think about the different models, Astra is on the same level as Carbon, which is the kind of big brother of Neon, even though it's not as good to use, and it's on the same level as Fable, Opus. Um, excuse me. I think maybe Sonnet is on the same. No, I don't even know. No, it's Opus and Sol and Neon are kind of on the same level, and so.

【译】给我一秒钟。好，我们、我们来看看。我们来过一遍我的评测。听着，如果你直接换到 Google，也完全没问题。Google 很棒。Neon 也还是——我现在就是同时并行使用 Neon 和 Astra 6.3。你换到 Google 不应该有负罪感。它是个非常好的模型，而且我向你保证，他们还会有更好的模型要来。好，所以 Google 那边正在憋大招。嗯。好。总体来说，Astra 6.3 比 Neon 更有能力。就是这样。如果你想想各个不同的模型，Astra 和 Carbon 处于同一水平，Carbon 算是 Neon 的大哥，尽管它用起来没那么好；它也和 Fable、Opus 处于同一水平。嗯，不好意思。我想也许 Sonnet 也在同一水平。不，我都不确定了。不，是 Opus 和 Sol 和 Neon 大致处于同一水平，所以……

[1080s - 1200s]

Overall, Astra is a bigger model. It has a bigger model smell, and it is more capable than Neon. However, and this is a big caveat, I actually still enjoy working with Neon more, just from a personality perspective and reliability, and just like I know when I send it a prompt, what is going to come back to me. The biggest thing that they did to improve over Astra six point two was improve the personality, and this was huge. A lot of people gave six point two so much hate, and I didn't quite understand it. Like I knew it wasn't a great model. I knew it wasn't a model that I was going to turn to and use all the time, but it wasn't horrible. The personality was though. It at times was condescending and overly technical, and I just had to keep telling it, explain things simply, explain things simply, more simply, and I felt dumb using it. They fixed all of that. It is now a pleasure to work with. Short, concise, non-technical, no jargon answers, direct path. It's not perfect. I'm going to say that, and I'm going to get to why. Through my testing, it was there was like some things that made me think like what What are you doing, Astra? But overall, it was just such a pleasure to work with. What's up, Paul? I ported my Mac app to Windows in four hours. Did you use persistent mode, by the way, Paul? Um. Okay. Yeah. So, like, overall, OpenAI.

【译】总体来说，Astra 是一个更大的模型。它有更浓的「大模型气味」，而且比 Neon 更有能力。然而——这是个很大的「但是」——我实际上还是更喜欢和 Neon 一起工作，单纯从性格和可靠性的角度来说，就是我知道当我发给它一个提示词时，它会给我返回什么东西。相对于 Astra 6.2，他们所做的最大的改进就是改善了性格，这一点非常关键。很多人对 6.2 恨之入骨，而我当时不太理解。我知道它不是个伟大的模型，我知道它不是我时会转头去用、一直使用的模型，但它也没那么糟糕。不过它的性格确实很糟糕。它有时居高临下、过分技术化，我只能不停地告诉它：简单点解释，简单点解释，再简单点，而且用它的时候我感觉自己很蠢。他们把这些问题全修好了。现在和它合作是一种享受。简短、简洁、不搞技术、没有术语的回答，直达路径。它并不完美，我要说明这一点，而且我会讲到原因。在我测试的过程中，有一些东西让我觉得：「Astra，你到底在干什么？」但总体来说，和它合作真的非常愉快。Paul，你好。「我用四个小时就把我的 Mac 应用移植到 Windows 了。」顺便问一句，Paul，你用持久模式了吗？嗯。好。是的。所以，总的来说，OpenAI……

[1200s - 1320s]

Heard your feedback, and they really did fix a lot of those issues. Yeah, Paul says he was using persistent mode. Four hours of work, incredible, incredible. All right. The next thing is it in in the best possible way would push back on me and what we were doing, and not even just push back, but kind of redirect into a better path to the problems I was trying to solve. Yeah, so the example that I gave is we. I have this project Scarlet that I'm building, which is an AI video editor. It's open source. It's free. You guys should go check it out. Here it is, by the way. I'll drop it in chat if you want to go check it out. So I was working on this project, and I asked it to cut the instructions. I just wanted to cut the prompts down. I just thought we were doing too many heuristics, and I just wanted to cut the prompts down. And so I had it cut it down, and then eventually, like we got to this point where it was cut down, but things were taking so much longer, and it jumped in and told me, "It said, 'Hey, we should probably stop cutting it down and actually instead figure out why it's slowing down your edits.'" Um. Jack Martin, how do you get early access to these models? And does that come with terms to share only positive thoughts? Absolutely not. I get early access because I'm part I'm part of the program. It they OpenAI is incredible to work with. They never tell me.

【译】……听取了你们的反馈，他们确实修复了很多这类问题。是的，Paul 说他用的就是持久模式。四个小时的活儿，难以置信，难以置信。好。下一件事是，它会以最好的方式反驳我、反驳我们正在做的事情，甚至不只是反驳，而是把方向重新引导到一条更好的路径上去，来解决我想解决的问题。是的，我举的例子是，我们——我有一个正在做的项目 Scarlet，这是一个 AI 视频编辑器。它是开源的，是免费的。你们应该去看看。顺便说一句，就是它了。如果你想去看的话，我会把链接发到聊天里。我当时在做这个项目，我让它去精简指令。我只是想把提示词压缩一下。我只是觉得我们用了太多的启发式规则，我就想把提示词压缩一下。于是我让它压缩，后来，当我们压缩到某个程度时，东西是精简了，但所有事情都变得慢得多，然后它跳出来告诉我——它说：「嘿，我们或许应该停止压缩，而是去搞清楚为什么它会拖慢你的编辑。」嗯。Jack Martin，你是怎么获得这些模型的早期访问权限的？这是不是附带条款，要求只分享正面想法？绝对不是。我获得早期访问权限是因为我参加了这个计划。OpenAI 是非常棒的合作伙伴。他们从来不会告诉我……

[1320s - 1440s]

What to say? They they never do anything like that. Like if you saw the Astra 6.2 reaction, like anybody who talked about it at release had early access, and they just crapped all over it. OpenAI is so good with that in that respect. Like they do not do they don't tell you what to say ever, ever, ever. I can't stress that enough. Um, hey, thank you for the five dollars. When building a website, are we still going to see the standard dark green UI? Um, interesting. I don't know actually. I didn't really test it with much UI. I suspect since it is just a version of the kind of base trained Astra, we're going to see a lot of those like kind of design smells still. Um, but yeah, appreciate it. What's up, Greg? What's up, Alexis? We heard the same. Yeah. What's up? Welcome, welcome, welcome. Um. Okay, I want to post my demo videos to X. So just give me one second, please. Okay. Um. So it would push back on me. Okay, there were times where it wasn't wasn't perfect. Um.

【译】要说什么？他们他们从来不做那种事。就像你看到的大家对 Astra 6.2 的反应，发布时谈论它的人都有早期访问权限，而他们把它批得一文不值。OpenAI 在这一点上做得非常好。他们不会、绝对不会告诉你该说什么，从来不会，从来不会。这一点我怎么强调都不为过。嗯，嘿，谢谢你的五美元。搭网站的时候，我们还会看到那种标准的深绿色 UI 吗？嗯，有意思。其实我不知道。我确实没怎么拿 UI 去测它。我怀疑，既然它只是那种基础训练版 Astra 的一个变体，我们还是会看到很多那种所谓的「设计气味」。嗯，不过，谢了。怎么了，Greg？怎么了，Alexis？我们也听到了同样的说法。是的。怎么了？欢迎，欢迎，欢迎。嗯。好，我想把我的演示视频发到 X 上。所以请给我一秒钟。好。嗯。所以它会反驳我。好，也有些时候它并不、并不完美。嗯。

[1440s - 1560s]

And at times, to be honest, a little bit scary. It it it became almost too proactive, which look I appreciate, but I I just like it made me pause for a second and think, what? Like, oh man, you should not have done that. So there are two main examples. I was building Scarlet, and I had it mock up examples of what the UI would look like. And in the UI, it needed to show example videos, and it went into a separate folder in a different, unrelated project and pulled videos. I didn't tell it to do that, but it just did, and it pulled videos to use in that UI render. So that that I was like, no, don't don't explore other projects without me telling you to do that. And then another example, and this was a really weird one, and this was pretty early on in my testing. I think they fixed it, but I'll tell you anyways. I told Astra Six Three to do a security review of Scarlet, and during that security review, it randomly decided to go get an old security review from an unrelated project I hadn't touched in three months. Everybody's saying no, more proactive is better. I get it; these these aren't like huge deals. But I want to tell you about them so you're at least aware. So yeah, it pulled up this old security review, unrelated project, hadn't touched it in months and months, and yet decided to like reference it and use it as part of its task completion.

【译】而且有时候，说实话，还有点吓人。它它它变得几乎过于主动了，这点我领情，但这让我停顿了一秒，心想：什么？像，哦天哪，你不该那么做。主要有两个例子。我当时在开发 Scarlet，让它做一些 UI 大致长什么样的示例。而在这个 UI 里需要展示示例视频，它就跑进另一个毫不相关的项目里的一个单独文件夹，把视频拉了出来。我没让它这么做，它就这么干了，拉来视频用在那次 UI 渲染里。所以那个我就说，不，不要、不要在我没让你这么做的时候擅自去翻其他项目。还有一个例子，这个真的很怪，而且发生在我测试的相当早期。我想他们已经修了，但我还是要告诉你。我让 Astra 6.3 给 Scarlet 做一次安全审查，而在那次安全审查过程中，它莫名其妙地决定去取一份旧的安全审查，来自一个我已经三个月没碰过的无关项目。大家都说不对，越主动越好。我明白；这些这些不算什么大事。但我想告诉你，让你至少心里有数。所以是的，它调出了这份旧的安全审查，无关的项目，我已经好几个月好几个月没碰过了，却还是决定去引用它，把它当作任务完成的一部分。

[1560s - 1680s]

It was just, it was very weird. So that that was kind of the two odd, like overly proactive things that it did. There was one other thing that was really weird. I had told it to review GitHub issues, or actually, sorry, I had told it to review open issues. I said that open issues, and it decided to try to get me to connect Linear, which I've never used, never mentioned, and that was it. Was just really odd. Okay, yeah. The next thing is, it is an absolute optimization beach beast. You point it at something, and you say, you know, optimize to this level, whatever it is. It is so good. There were so many times that I optimized the speed of rendering, of page loading, of video playback, of timeline loading, everything. In in Scarlet, in my AI video editing app, does six point three spontaneously switch languages mid conversation without being asked? No, I never noticed that once. Um. Okay. Yeah, so it got the speed down. Okay, then this one kind of blew my mind. I asked it if it can build a video renderer, a custom, self-rolled video renderer, that could be better than FFmpeg, and it said, "Yeah, I got you. I could do that." And it did, and the first pass, it was like fifteen percent better. Then I said, "Make it better, make it better, make it better." This would have been perfect for persistent mode, but I didn't use it. And eventually.

【译】就是，真的很怪。所以那就是它做的那两件奇怪的、过于主动的事。还有一件事也真的很怪。我让它审查 GitHub issues，哦不对，抱歉，我是让它审查 open issues（未解决的事项）。我说的是 open issues，它却决定试图让我连接 Linear，一个我从没用过、从没提过的东西，就这样。真的很怪。好，是的。下一件事是，它是一头彻头彻尾的优化猛兽。你把它指向某个东西，然后说，把它优化到这个水平，不管是什么。它太厉害了。有太多次我优化了渲染速度、页面加载速度、视频播放速度、时间线加载速度，所有东西。在在 Scarlet 里，在我的 AI 视频编辑应用里。6.3 会不会在对话中途不经要求就自己切换语言？不，我从没注意到过哪怕一次。嗯。好。是的，所以它把速度降下来了。好，然后这个有点让我大吃一惊。我问它能不能做一个视频渲染器，一个自己手写的定制视频渲染器，可以比 FFmpeg 还好，它说："行，交给我。我能做到。" 它真做到了，第一轮就快了大约百分之十五。然后我说："再做好点，再做好点，再做好点。" 这本来是持久模式（persistent mode）的完美用例，但我没用。而最终。

[1680s - 1800s]

It created a an alternative to ffmpeg, which I ended up rolling into Scarlet, into my AI video editor, and it was significantly faster than ffmpeg. Like it was that easy. It was just like three prompts. Crazy. 3D capabilities are better. Okay, so let's let's see the results. Let me show you some demos. Yeah, Connor, it is already in Scarlet. So I think it's it's only for Mac right now because I haven't tested it thoroughly enough. The new the custom render that Astra built, I haven't tested it thoroughly enough on Windows. Did I ever finish my Super Mario World deconstruction? No, I didn't. It just it never completed. I it just kept working, and it just didn't seem like it was going to finish. And I I guess I just moved on to other things. Good good question. Connor, let me port it to Windows real quick. I already have it built. It just needs to be tested. That's all. It just needs to be benchmarked. All right. Let's keep going. Okay, let me. Where do I have my.

【译】它造出了一个 ffmpeg 的替代品，我最后把它并进了 Scarlet，我的 AI 视频编辑器，而且它明显比 ffmpeg 快。就是这么简单。大概就三条提示词。疯了。3D 能力更强了。好，那我们来、来看看结果。让我给你们展示几个演示。是的，Connor，它已经在 Scarlet 里了。所以我想它目前只支持 Mac，因为我还没测试得足够彻底。Astra 做的那个新的、那个定制渲染器，我在 Windows 上还没测试得足够彻底。我有没有完成我的《超级马里奥世界》解构？没有，没完成。它就是一直没完成。它就是不停地干，而且看起来根本不像快要收尾的样子。我我想我就是转去做别的事了。好、好问题。Connor，让我快速把它移植到 Windows 上。我已经把它构建好了。只是需要测试一下。仅此而已。只是需要跑一下基准测试。好。我们继续。好，让我。我把我的（演示文件）放哪儿了。

[1800s - 1920s]

I'm trying to look for my demos. All right, can you all see this? If you don't have Astra yet, it is coming. It'll be here very soon. Can you all see this? Okay. Yeah. All right. Cool. All right. Um, using it now. Usage hasn't moved a bit in about 40 minutes on Max. Yeah, man. I mean, you don't. To be honest, you probably don't even need Max for a lot of things. For most things, but yeah, it it it's crazy. It's crazy. Who still has a ChatGPT subscription? Let me know in chat because I know 6.2 was a pretty big disappointment, and then when Neon came about, a lot of people switched to a Google sub. Let me know, like, what do you have now? One multiple? Which which subscriptions do you have? All right. Well, a bunch. Seems like a bunch of people. 100 Pro. Me, me, me. Yeah. Let me know. Is it is it one multiple? I'm curious. Um, P. Baron, shout out to our members. Thanks, P. Baron, for being a member. Hi, Matt. Any idea why I might not be seeing Astra 6.3 on either the website or the app yet? I have a Pro sub, and I'm in New York City. Sorry if you already covered this. No, it's all good. I didn't cover it. I think just like either restart the app, look for the updates, and it you just have to wait. I mean, it was you know it was only released.

【译】我在找我的演示文件。好，你们都能看到这个吗？如果你还没有 Astra，它马上就来。很快就会到。你们都能看到这个吗？好。是的。好。酷。好。嗯，"正在用。在 Max 上用了大约 40 分钟，用量一点都没动"。是啊，伙计。我是说，你不。说实话，很多事你可能根本不需要 Max。大多数事都不需要，不过是的，这这这太疯狂了。太疯狂了。谁还有 ChatGPT 订阅？在聊天里告诉我，因为我知道 6.2 让人相当失望，然后 Neon 出来之后，很多人换成了 Google 订阅。告诉我，你现在用的是什么？一个？多个？你有哪些订阅？好。嗯，一堆人。看来有一堆人。100 Pro。我、我、我。是的。告诉我。是一个还是多个？我很好奇。嗯，P. Baron，向我们的会员们致意。谢谢 P. Baron 成为会员。嗨，Matt。知道为什么我在网站和 app 上都还看不到 Astra 6.3 吗？我有 Pro 订阅，人在纽约市。抱歉如果你已经讲过这个。不，没关系。我没讲过。我想你只要重启一下 app，看看有没有更新，然后你只需要等等。我是说，你知道，它才刚发布。

[1920s - 2040s]

Forty minutes ago, so you might just have to wait for it to show up, but yeah, it should be okay. Marmar with two two hundred dollar pro accounts, okay, all right. How often do you use all of that quota, Marmar? Greg, yeah, everybody will will get it soon. You'll get you guys will get it soon. All right, let's see. Living intelligence seven Claude Ultra Gemini Pro local Qwen. All right, so you have two subs. Very nice. Gemini Ultra, I, I think the Google subscription is still the best value. I still do, but if you want the best, the best best model right now, I think it's Astra six point three. Um, but the the like the total value that you get Google Ultra is still the best. Hopefully, this model will be great. It is Claudio. It is. It is great. It's fantastic. Low entropy singer. Let's hope this crushes six point two. It absolutely does in every possible way. I like I. I say that without a second of hesitation. All right, let me show you some demos. I created a bunch. I think in terms of just like pure visuals, pure just three D rendering, Railcraft is probably the best. I'm gonna drop this in chat. I'll go. I'll drop each one.

【译】四十分钟前才发布的，所以你可能只需要等它出现，不过是的，应该没问题。Marmar 有两个 200 美元的 Pro 账户，好，行。Marmar，你多久能用完那么多额度？Greg，是的，大家很快都会收到的。你们很快就会收到的。好，我们看看。Living intelligence seven：Claude Ultra、Gemini Pro、local Qwen。好，所以你有两个订阅。很不错。Gemini Ultra，我、我觉得 Google 订阅仍然是性价比最高的。我现在还是这么认为，但如果你想要最好的、当下最好的那个模型，我觉得是 Astra 6.3。嗯，但你能从 Google Ultra 订阅拿到的总价值仍然是最高的。希望这个模型会很棒。它确实很棒，Claudio。确实是。它很棒。太棒了。Low entropy singer。希望这个能把 6.2 彻底碾压。它在方方面面都绝对碾压。我我说这话没有一秒钟的犹豫。好，让我给你们展示几个演示。我做了一堆。我觉得单论纯粹的视觉效果、纯粹的三维渲染，Railcraft 可能是最好的。我要把这个发到聊天里。我一个个来。我会把每一个都发出来。

[2040s - 2160s]

In chat, as I use it, shout out to here.now. This is Railcraft. It is a fully browser-based model train simulation. Okay, so you can tell it looks so real, yet it looks real for a model train simulation. It looks like these look like model trains. Okay, and so what you could do, let's go ahead and increase the throttle. Okay, you can see the train starting to move. Now, if I zoom out, they look even smaller, which is really cool. Like if you zoom in, it looks like a full-sized train. Then, as you zoom out, you really get the perspective that this is a model train. And look at the look at the bokeh, the blur effect in the background. It looks like we're in some kind of shed, and it's so beautiful. It is so beautiful. Why are the graphics tweaking? I think it's because I was just moving it around. Here, I stopped moving it. Now it's nice and smooth. It might also just be coming through on stream a little bit more slowly, but it looks flawless to me. Okay, so we see that there. We can do orbit camera. We can do the cab view. Yes, this is in the browser. I dropped. I'm going to give you the link again. Here's the link again. You can go use this right now. Okay, so this is the cab view. We can actually like look around as it's going. Beautiful. There's the other train. Okay, let's switch back to let's go to the we have the chase camera. Okay. Bill, yeah, I see that, Paul. Totally, totally.

【译】发到聊天里，用到哪个就发哪个。向 here.now 致意。这是 Railcraft。它是一个完全基于浏览器的模型火车模拟。好，你可以看出它看起来太真实了，但作为模型火车模拟，它看起来就是真实的。这些看起来就像模型火车。好，你能做的是，我们来加大油门。好，你可以看到火车开始动了。现在，如果我缩小视角，它们看起来就更小了，这真的很酷。如果你放大，它看起来就像一列全尺寸的火车。然后，随着你缩小视角，你真的能体会到这是一种模型火车的透视感。再看看那个景深虚化（bokeh），背景的模糊效果。看起来我们像是在某个棚屋里，太美了。太美了。为什么画面在抖？我想是因为我刚才在移动它。看，我停止移动了。现在很流畅。也可能只是直播流传输得慢了一点，但在我看来它完美无瑕。好，我们看到那里了。我们可以用环绕镜头。我们可以用驾驶室视角。是的，这是在浏览器里。我发了。我再给你们一次链接。链接再发一遍。你现在就可以去玩。好，这是驾驶室视角。我们在火车行驶时真的可以四处张望。太美了。那是另一列火车。好，我们切回去，我们去，我们有追尾镜头。好。Bill，是的，我看到了，Paul。完全，完全。

[2160s - 2280s]

Building windows on the train are jittering. I see that. I see that for sure. Yeah. Let's see if I'm gonna try to show it a little bit more accurately. Um. Let's slow the train down. I'm gonna switch to trackside. Can't. No, not trackside. I wanna switch to tabletop view. Yeah, you can see the windows shimmering while I move the camera. This is actually a problem that I've noticed across models. Like whenever I'm doing something in Unreal Engine or Blender, like especially Unreal Engine, this happens a lot. Like the windows will have this weird shake shimmer. Um. That trackside shot was sick. All right. Let's switch it back. Yeah. Look at the blur with the camera. It's so good. Okay. Okay. It gets better too. So check this out. You can first of all, you can have different scenes. So here's Switzerland. It's snowing. Let's do trackside view. Let's do tabletop view. There it is. Okay. How cool is this? But it's not over. This is the coolest thing. All right. Check this out. We click over to build mode. And now we can actually just like make whatever model train we want. We can add scenery. So like here, I'm gonna add and watch this. This is so impressive. So I'm gonna place a.

【译】火车上的建筑物窗户在抖动。我看到了。我确实看到了。是的。让我看看能不能展示得更准确一点。嗯。我们把火车减速。我要切到轨道旁视角。不行。不，不是轨道旁视角。我想切到桌面视角。是的，你可以看到我移动镜头时窗户在闪烁。这其实是我在各个模型上都注意到的一个问题。比如每当我在 Unreal Engine 或 Blender 里做东西，尤其是 Unreal Engine，这经常发生。窗户会有这种奇怪的抖动闪烁。嗯。那个轨道旁视角的镜头太带劲了。好。我们切回去。是的。看镜头的模糊效果。太棒了。好。好。还有更棒的。来看这个。首先，你可以有不同的场景。这里是瑞士。正在下雪。我们来用轨道旁视角。我们来用桌面视角。就是这样。好。这多酷啊？但还没完。这才是最酷的。好。看这个。我们点进建造模式。现在我们真的可以随意造我们想要的模型火车。我们可以添加景物。比如这里，我要添加，看好了。这太令人印象深刻了。所以我要放一个。

[2280s - 2400s]

Chalet right here. Look what happens with the road. I place it there, and the road automatically snaps and connects it. Okay, let's add another. Let's add a timber barn. I'll add it back here. It should work from back there. There it goes, like SimCity style. It automatically connects it and makes it look beautiful. I can add more track. Let's add some terrain, or sorry, I can change the terrain. Let's add some water over here. Is it a one shot? It was a two shot. It was a two shot AI lover. This was two shot only because the first version it looked more realistic than I wanted it to, which is weird to say. I sorry. Let me rephrase that. It came out and it looked like it was a real train versus a model train. Add a fly brain. Yeah, yeah, yeah. Let's train a fly brain to drive to to drive the train. How long did it take to finish this? I I don't remember. Maybe thirty minutes. Not much. Not much at all. Bro, do you even know normal flipping? I don't. I don't even know what that is. Tell me what that is. Yeah, only thirty minutes. All right, so like, check this out. We can raise the terrain. So, like, let's see if you can see this. So, like, I can raise it right here, and there we go. You see that now? There's like this big hill right here. It looks kind of awkward there.

【译】小木屋（chalet），就放这儿。看看道路会怎样。我把它放在那里，道路就自动吸附并连接上了。好，我们再加一个。加一座木制谷仓。我把它加在后面这里。从后面那里应该也能行。看它接上了，就像《模拟城市》那样。它自动把它连接起来，弄得很好看。我可以加更多轨道。我们来加点地形，哦抱歉，我可以改变地形。我们在这边加点水。是一次生成的吗？是两次生成的。是两次生成的，AI lover。之所以要两次生成，只是因为第一版看起来比我想要的更真实，这么说有点怪。抱歉。我换个说法。出来的效果看起来像一列真火车，而不是模型火车。加个苍蝇大脑。对，对，对。我们来训练一个苍蝇大脑去开、去开火车。做完这个花了多久？我我不记得了。也许三十分钟。不多。一点都不多。兄弟，你到底懂不懂法线翻转（normal flipping）？我不懂。我甚至不知道那是什么。告诉我那是什么。是的，只要三十分钟。好，来看这个。我们可以抬升地形。来看看你们能不能看到。我可以把这里抬升起来，看好了。现在看到了吗？这里就有了一座大山。放在那里看起来有点怪。

[2400s - 2520s]

And so we have this train that kind of just ends right here. We can adjust the train. The what's up with that? There we go. We can adjust the tracks path. So just like that, we can add more track. Finish loop. Oh, finish loop. Oh, maybe that's not working. Bend is too tight. Oh my gosh! Look at that. That's super impressive that it knew that. All right, let's see if I can get it to work. Nope. All right, forget it. So extremely impressive. I'm gonna drop this once more in chat. It is shared online. All of these that I'm gonna go over are already shared online. I just dropped the link in chat one more time, so you can go use it. Go have fun. It's so cool. It's so cool. Shout out here.now once again. Um. Okay, so that was number one. Let's see the next one that I want to show off. Okay, I'm gearing up for ski season, and I I just I I needed I needed some skiing in my life. And so this one, I had to work with Astra a lot. I had to work with Astra a lot, but I think what came from it is absolutely incredible. He's a non-3D computer nerd with Dunning-Kruger. I don't claim to be good at this stuff. I'm just making fun stuff that I enjoy. That's all. That's all.

【译】于是我们有了这列火车，到这儿就断了。我们可以调整火车。这……这是怎么回事？好了。我们可以调整轨道的路径。就这样，我们可以加更多轨道。"完成环路"。哦，"完成环路"（Finish loop）。哦，可能那个功能没起作用。"弯道太急了"（Bend is too tight）。我的天！看那个。它居然知道这一点，太令人印象深刻了。好，看看我能不能让它成功。不行。好，算了。所以极其令人印象深刻。我再把这个发一次到聊天里。它已经在线共享了。我接下来要讲的这些都已经在线共享了。我刚刚又把链接发到了聊天里，所以你们可以去玩了。去开心玩吧。太酷了。太酷了。再次向 here.now 致意。嗯。好，那是第一个。我们来看下一个我想展示的。好，我正在为滑雪季做准备，我我就是我需要我需要生活里有点滑雪。所以这一个，我得和 Astra 反复打磨很多。得和 Astra 反复打磨很多，但我觉得最终出来的东西绝对不可思议。"他就是个不搞 3D 的电脑宅，还带着邓宁-克鲁格效应。"我不声称自己擅长这些东西。我只是在做一些我自己觉得好玩的东西。仅此而已。仅此而已。

[2520s - 2640s]

Theo says OpenAI is losing big. Astra 6.3 fails even simple tasks. It's stupid and hallucinates. I think you're wrong. I don't think that's what he said. GPT 6.3 Astra is the best model ever made. Okay, so that yeah, that was just wrong. Boom. Yeah. So. Boxland Productions. Thank you, thank you. Appreciate it. Rustic pickle. Normal flipping. I don't know what that is. If you hosted this in a browser, how would you host it without worrying about hosting costs? If thousands went on a game, that's a good question, Boxland. I I just posted to here.now, and it does the rest. Yep. Okay. All right. You guys want to see this, right? Here we go. So heading up to Mammoth Mountain. How's that audio? Hopefully, it's not too loud. So this is an actual that we we got real mountains. Oh yeah, let me drop the link. Here's the link, everybody. It looks a little bit laggy.

【译】"Theo 说 OpenAI 正在大输特输。Astra 6.3 连简单任务都做不了。它又蠢又会产生幻觉。"我觉得你说错了。我不觉得他是这么说的。"GPT 6.3 Astra 是有史以来最好的模型。"好，那个，是的，那就是错的。Boom。是的。所以。Boxland Productions。谢谢，谢谢。多谢。Rustic pickle。法线翻转。我不知道那是什么。"如果你把这个托管在浏览器里，要怎么托管才能不用担心托管费用？要是几千人同时进一个游戏呢？"这个问题问得好，Boxland。我我只是把它发布到了 here.Now，剩下的它全包了。是的。好。好。你们想看这个，对吧？来了。所以正在前往猛犸山（Mammoth Mountain）。音效怎么样？希望不会太吵。所以这是一个真实的……我们我们用的是真实的山。哦对，让我把链接发出来。链接来了，各位。它看起来有点卡。

[2640s - 2760s]

On stream, but I promise it's running at 60 frames per second for me. So I did have to work quite a bit with it on this to get like the movement of the skier to be really accurate. And yeah, these are actual mountains that I had it re-render. This is Mammoth Mountain in California. We have a bunch of others. Where is it? Mountain map. So we can see this is. These are all the runs on Mammoth Mountain. We can switch, and we have a bunch of others. We have Palisades Tahoe, Heavenly, Northstar, Kirkwood, Zermatt in Switzerland, which that's like a dream location for me. What was the workflow here? Just describing it. That's it. Yeah, just describing it. Um. So let's. This is Zermatt. We could do tricks. The other NPCs in the game don't look phenomenal, but that's okay. Token cost for this, I probably spent maybe an hour total. I don't know how many tokens. My guess would be it's probably like 50 to 70 million. Yeah, tricks. We got tricks. I forget what all the tricks are though. Front flip, back flip, safety grab. Okay, let's try some of these. There we go! Bam. Front flip. And look at the snow. It's so satisfying. What Colorado resorts do you have? Vail. Vail. I went to Vail a long time ago.

【译】在直播里看是这样，但我保证在我这边它是 60 帧每秒运行的。所以我确实在这方面花了不少功夫，才让滑雪者的动作真正精确。而且没错，这些是真实的山脉，我让它重新渲染的。这是加州的 Mammoth Mountain。我们还有一堆别的。在哪儿来着？山地图。可以看到这是……这些是 Mammoth Mountain 上的全部雪道。我们可以切换，还有一堆其他的。我们有 Palisades Tahoe、Heavenly、Northstar、Kirkwood，还有瑞士的 Zermatt，那对我来说简直是个梦想之地。这个的工作流程是怎样的？只是描述它。就这。对，只是描述而已。嗯。那么我们来……这是 Zermatt。我们可以做特技动作。游戏里其他 NPC 看起来不算惊艳，不过没关系。这个的 token 成本，我总共大概花了也许一个小时。我不知道多少 token。我猜大概是 5000 万到 7000 万左右。对，特技。我们有特技。不过我忘了都有哪些特技了。前空翻、后空翻、抓板。好，我们来试几个。来了！嘭。前空翻。再看看这雪，太让人满足了。你们有科罗拉多的哪些雪场？Vail。Vail。我很久以前去过 Vail。

[2760s - 2880s]

I know. I can see how it looks on stream, by the way, and it looks laggy. It is running sixty frames per second for me. Let's see. Let's gear locker. I haven't even seen this yet. Let's switch to a snowboard. I haven't even used this yet. Um, and then let's resume. There we go. Okay, that doesn't look quite as good. The other problem is that it's it has like a high degree of accuracy with these turns, but I only have a keyboard, so it's binary. I'm I'm either turning or I'm not. If I had like a joystick, it'd be a lot better looking. Yeah. So here, I'm gonna throw it in chat one more time. Go ahead, try it out. I love it. Oh, oh, oh! I forgot the coolest part. I have to get to the bottom, but you can ride the lift back up. Like straight up, you can ride. And look, we're in powder now, so it's like spraying so much more. All right, I don't want to have to sit here the whole way down. But it is really impressive.

【译】我知道。顺便说一句，我能看到它在直播画面里是什么样，看起来很卡。但在我这边它是 60 帧每秒运行的。来看看。打开装备间。这个我自己都还没看过呢。我们换成单板。这个我都还没用过。嗯，然后我们继续。来了。好，这个看起来没那么好。另一个问题是，它在这些转弯上的精度很高，但我只有键盘，所以是二元的。我要么在转，要么没转。如果我有摇杆之类的，看起来会好很多。对。那么这里，我再把它丢到聊天区一次。去试试吧。我很喜欢。哦哦哦！我忘了最酷的部分。我得滑到山底，但你可以坐缆车再回到山上。就是直接往上，可以坐缆车上去。看，我们现在进到粉雪里了，所以扬起来的雪多太多了。好，我可不想一路坐在这儿到底。不过这真的非常令人印象深刻。

[2880s - 3000s]

Yeah, so you can get on the gondola in this game, and I mean, just the complexity of the game is so impressive. Here, go to nearest lift, so I can get on. I ride up to it, bam, I'm on. How cool? Excuse me, how cool is this? What what is PWA support? Do I build a giant prompt for your games, or build base and then slowly add features one at a time? I'm so glad you asked me this. This is such a good question, and I want to talk about it for a moment. I always try to use overly simplistic and underspecified prompts, and there are a couple reasons for it. One, I'm I'm like just the way that I work. I have an idea, and I don't know exactly the details yet. I like to just start and just see how it goes and steer it as I go. So I usually just throw out a prompt and start iterating on it until it gets to a point that I want. In the rare occasion that I know exactly what I want, I will overspecify a prompt. But usually, it's just like a sentence or two. I see what it creates, and then it does it. The second reason for that is I like learning what the models will assume. I like learning about how these models are going to behave with underspecified prompts. Okay. Um. So I I really like that, Craig. The game is fake. Where are the three-hour lift lines? Yeah, that's fair. That's fair. Um.

【译】对，所以在这个游戏里你可以上吊舱，而且我是说，这游戏的复杂度真的非常令人印象深刻。这里，前往最近的缆车，这样我就能上去了。我滑过去，嘭，上去了。多酷啊？不好意思，这有多酷？什么是 PWA（渐进式网页应用）支持？你是给游戏写一个巨大的提示词，还是先搭个基础，然后一次慢慢加一个功能？我太高兴你问我这个了。这是个非常好的问题，我想花点时间聊聊。我总是尽量用过于简单、规格不足的提示词，原因有几个。第一，这就是我工作的方式。我有个想法，但还不知道确切的细节。我喜欢直接开始，看它怎么发展，边做边调整。所以我通常就是丢出一个提示词，然后不断迭代，直到它达到我想要的状态。在极少数我确切知道自己想要什么的情况下，我会把提示词写得过度详细。但通常也就是一两句话。我看它创造出什么，然后它就做出来了。第二个原因是，我喜欢了解模型会做什么假设。我喜欢了解这些模型在规格不足的提示词下会有怎样的表现。好。嗯。Craig，我真的很喜欢那条评论。「这游戏是假的。三个小时的缆车排队呢？」对，说得有道理。有道理。嗯。

[3000s - 3120s]

No lift lines. There's the game again. All right, let's keep trying. All right, here's another one. This is Afterlight, anime-based top-down 3D shooter, and I want to. I actually, what was super impressive about this game, is I just saw an X post where somebody created something similar, and I just copy pasted the X post and said, "Make something like this," and that was the extent of my prompt. That was the extent of the prompt. Um, and here's what it created. This is zero shot. I didn't tell it anything else. Okay, so this is like a little top-down 3D shooter. I'm gonna give you all the link to this. This one's live as well. Go play. Go have fun. Uh, okay. It gets harder. There are different levels. Dashing. So yeah, this one's pretty fun. Um, and I I basically didn't iterate on it at all. So you can maybe I'll push all the code for this. So if you guys want to iterate on this, you can do this. Um, Netsy saw your under specified prompts video. Also very cool. Just finished trying it. Guess that a clever model like 6.3 would perform best, not being too strongly steered in prompts. That's right. That's right. I I agree. Just let the models. The the models are good enough. I mean, you know, there there have been like multiple reports from Anthropic.

【译】没有缆车排队。游戏又来了。好，我们继续试。好，这是另一个。这是 Afterlight，动漫风格的俯视角 3D 射击游戏，我想……实际上，这游戏让我觉得特别惊艳的地方是，我刚看到一条 X 帖子，有人做了类似的东西，我就直接把那条 X 帖子复制粘贴过来，说「做个类似的」，这就是我提示词的全部了。提示词就这么多。嗯，然后这是它做出来的。这是零样本。我没告诉它任何别的东西。好，这是一个小小的俯视角 3D 射击游戏。我会把链接发给你们所有人。这个也已经上线了。去玩吧，去玩得开心。呃，好。它会变难。有不同的关卡。冲刺。所以是的，这个挺好玩。嗯，而且我基本上完全没对它做迭代。所以你们可以……或许我会把这个的全部代码推上去。这样如果你们想在这个基础上迭代，你们可以做到。嗯，Netsy：看了你那个规格不足提示词的视频，也很酷。刚试完。猜想像 6.3 这样聪明的模型，在提示词不被过度引导的情况下会表现最好。没错。没错。我同意。就让模型……模型已经足够好了。我是说，你知道，已经有过多篇来自 Anthropic 的报告……

[3120s - 3240s]

About how they're just like every every model release, they're wiping out their their system prompts and just start starting fresh because the models require less and less specification. Anything that you're adding to your AGENTS.md file, anything that you're adding to your prompt to help get the model to do what you want, is a temporary patch. That's it. It is a temporary patch, and as the models get better, you will need those things less and less. And in fact, you are actually harming the performance of the model by by giving it too much. Okay. Yeah. Warlock, shout out. When will you upload your review? Very soon. It should be done very soon. Brian just said he's rendering it. It took a little bit more time than we would have liked, but it's coming very soon. All right. So this was that was a lot of fun. What do we want to show next? What do I want to show next? Let's look at this. This is called Relativity. I basically said just make me an M. C. Escher painting, but three D. And here's what I created. Little little weird, little spooky. But if you all are not familiar with M. C. Escher, let me show you. These are this is M. C. Escher. He's an artist. I think it's a he. Um, but it's like weird kind of perspective, twisting, interesting stuff. And I said just make it like that. And so here we go. Let me drop this in chat.

【译】说的是每次发布新模型，他们都会把系统提示词全部清掉，从头开始，因为模型需要的规格说明越来越少。你往 AGENTS.md 文件里加的任何东西，你往提示词里加的任何用来让模型做你想做的事的东西，都是一个临时补丁。就是这样。它就是个临时补丁，而随着模型变得更好，你会越来越不需要这些东西。实际上，你给得太多，反而是在损害模型的性能。好。对。Warlock，致敬。「你什么时候上传你的评测？」很快。应该很快就完成了。Brian 刚才说他在渲染。花的时间比我们希望的多了一点，但很快就来。好。这个真的非常有趣。我们接下来想看什么？我接下来想展示什么？来看看这个。这个叫 Relativity。我基本上就是说，给我做一幅 M. C. 埃舍尔的画，但要是 3D 的。然后这是我做出来的。有点怪，有点瘆人。不过如果你们不熟悉 M. C. 埃舍尔，我给你们看看。这些就是 M. C. 埃舍尔。他是一位艺术家。我想是位男性。嗯，就是那种怪异的透视、扭曲、有趣的东西。我就说照那个做。那么开始吧。我把这个丢到聊天区。

[3240s - 3360s]

Box Lane Productions. It's nice that you've named your AI editor Brian. Um, okay, so yeah, you know, it's like simple. This is simple, but it made it really well. So watch this. So we walk over the edge, boom, gravity changes. So this is what I'm seeing again, like flickering, weird flickering. I don't know why it does that, but you can walk over any edge, and then suddenly it looks different. A bunch of stairs. Let's go down to the bottom. There we go. We can look up. Yeah, and it's just like I don't know. I find this so cool. So this is called Relativity. Hey, Brian didn't like that. I I'm gonna have to update my system message not to let him post in comments. Sorry about that. All right. Let's see. This was fun. This took maybe two prompts to do. This is a 3D little like Lego game. I think this is really cool. Um, so I start talking to Nova. Captain Soul vanished beyond the ice belt. His last signal just reached us. The Starflag needs three power cells. Can you get her flying again? Let's go find the cells. I think one was back here. Here's one. I want to get all three cells so I can actually show you taking off. But the levels are like decently big. It's all Lego themed. Please don't sue me, Lego. Here's the second one. I don't know where the third one is actually. Oh, there it is. Okay, so I got all three. Now I can come to my ship.

【译】Box Lane Productions，你给你的 AI 剪辑师起名叫 Brian，真好。嗯，好，你知道，它很简单。这个很简单，但它做得真好。看好。我们走过边缘，砰，重力变了。这也是我又一次看到的，闪烁，奇怪的闪烁。我不知道为什么会这样，但你可以走过任何一个边缘，然后画面突然就不一样了。一大堆楼梯。我们下到底部。来了。我们可以往上看。对，就是那种……我不知道，我就是觉得这太酷了。所以这个叫 Relativity。嘿，Brian 不喜欢那条评论。我得更新一下我的系统消息，不让他发评论了。抱歉啦。好。来看看。这个很好玩。这个大概用了两个提示词就做出来了。这是一个 3D 的小乐高风格游戏。我觉得这个真的很酷。嗯，于是我开始和 Nova 对话。「Captain Soul 在冰带之外消失了。他的最后信号刚刚传到我们这里。Starflag 需要三块能量电池。你能让她重新飞起来吗？」我们去找电池吧。我记得有一块在这后面。这里有一块。我想把三块电池都集齐，这样我才能真正给你们展示起飞。不过关卡还挺大的。全是乐高主题。请别起诉我，乐高。这是第二块。其实我不知道第三块在哪儿。哦，在那儿。好，三块都拿到了。现在我可以回到我的飞船了。

[3360s - 3480s]

Let's rebuild it. You have to build it in order, I guess. There we go. Power up, and now I can enter it. And here we go. I can fly to other levels. Oop! Can also run into rocks. Oh, these guys are shooting me. And then I can land and go check out another place. So I think this is really cool. So the flickering in the Escher one was two planes on the same level, so depth issue should be easy to fix. Yeah, thank you for that. I appreciate that. Mike Chang, shall vibe code your own non-lagging live streaming platform? Yeah, I should. I have been building so much of my own software; it is insane. We, I'm gonna have to just show my own product for a second, so I apologize in advance. But you know what? It's free and open source, so I don't feel that bad. This is Scarlet AI video editing. Like this is what my team and myself use every day now to edit all of our videos. This is what we're using. It's incredible, super easy to edit videos really quickly using AI. No more working in the timeline, and like you just drop a video in, and if you describe what you want your video to look like well enough, it will edit it end to end nearly perfectly. It's so good, open source and completely free, and you just plug in the existing subscriptions that you already pay for. Yeah.

【译】来重建它。我猜得按顺序来建。好了。充能启动，现在我可以进去了。开始了。我可以飞到其他关卡。哦！还会撞上岩石。哦，这些家伙在朝我开枪。然后我可以降落，去另一个地方看看。所以我觉得这个真的很酷。另外，埃舍尔那个里的闪烁是两个平面处在同一层级，所以深度问题应该很容易修。对，谢谢你的提醒，我很感激。Mike Chang，要不要 vibe code 一个你自己的不卡顿直播平台？对，我是该做。我最近自己做了一大堆自己的软件，简直疯狂。我们……我得稍微展示一下我自己的产品，所以提前道个歉。但你知道吗？它是免费开源的，所以我没那么过意不去。这是 Scarlet AI 视频剪辑。我和我的团队现在每天就用它来剪辑我们所有的视频。我们用的就是这个。它太不可思议了，用 AI 超快速地剪辑视频非常容易。不用再在时间线上干活，你只要把一段视频丢进去，只要你把想要视频呈现的样子描述得够好，它就能几乎完美地从头到尾剪好。它非常好用，开源而且完全免费，你只要接入你已经在付费的现有订阅服务就行。对。

[3480s - 3600s]

Making your own software. Everybody's telling me like normies are not going to do that. I don't know. I think it's coming, and I think it's coming in a way that people aren't going to talk about it as like, "Oh, I built my app" or "I have this idea." No, it's just going to be like, "I have this need, and my AI built it for me." Okay. So there is that. There is a reason I'm not going to share the URL for that one. I think Lego is quite litigious. Um. Okay, so this is. This one blew my mind. This is completely 3D generated. It is not done. I don't know how. To be honest, I don't know how it did it. It's. I don't think it was Blender. I don't think it was Unreal, but here we go. Hopefully, none of y'all have megalophobia. Probably splat. Yeah, maybe. I don't know. So can you hear it? I don't know if you can actually hear it. Yeah, yeah, yeah. Here we go. Live shot of Dario's creation. Um. So I don't know if you could hear it, but like what the audio sounded like, you can hear the guy who is taking the video.

【译】自己做软件。所有人都跟我说，普通人不会去这么做。我不知道。我觉得它正在到来，而且我觉得它到来的方式是，人们不会把它说成「哦，我做了我的应用」或者「我有这个想法」。不，它只会是「我有这个需求，我的 AI 帮我做好了」。好。就是这么回事。我不打算分享那个的链接是有原因的。我觉得乐高挺爱打官司的。嗯。好，那么这个……这个震撼到我了。这是完全由 3D 生成的。它还没做完。我不知道怎么……老实说，我不知道它是怎么做到的。它……我不觉得是 Blender。我不觉得是 Unreal，不过我们来看吧。希望你们都没有巨物恐惧症。可能是 splat（泼溅渲染）。对，也许吧。我不知道。那么你们能听到吗？我不知道你们是不是真能听到。对对对。开始了。「Dario 作品的现场直击」。嗯。所以我不知道你们能不能听到，不过那音频大概是这样的，你能听到那个正在拍摄视频的人……

[3600s - 3720s]

Breathing, and the breathing is getting intensified, and then he like shuts the camera down. It's super, super impressive. Okay, okay. Here's oh man, can you guys hear the audio when I'm playing this? By the way, no audio. Okay, can I build something and stop yapping? Nah, this is a yap stream, buddy. I'm sorry. I already I already spent the tokens building all this stuff, so this is this is a yap stream. All right, so I'm gonna play this. This might be the first model that actually has humor. Okay, so I gave it two. I gave it the same prompt twice, and I said, "Make the most AI slop video you possibly can." All right, here's what it came up with. I'm gonna point my mic at it so you can hear it. For four billion years, water had one problem. It wasn't powered by AI until now. Introducing Wet, the world's first water trained on the entire ocean. We asked our smartest water molecules what they wanted to be when they grew up. I want to be a cloud. I want to be a rainbow. And then there was Kevin. I want recurring revenue. We made Kevin our CEO. His first move, he put hydration behind a paywall. Now, for just $99 a month, you can unlock the second sip. Now, 300% wetter. Water sold separately. All right.

【译】……的呼吸声，而且呼吸声越来越急促，然后他好像是直接把摄像机关掉了。这超级、超级令人印象深刻。好，好。这里是……天哪，我放这个的时候你们能听到音频吗？顺便说一句，没声音。好，「能不能做点东西别再唠叨了？」不行，这就是个唠叨直播，伙计。抱歉。我已经花了 token 把这一切都做出来了，所以这就是唠叨直播。好，我要放这个了。这可能是第一个真正有幽默感的模型。好，我给了它两次。我把同一个提示词给了两遍，我说：「做出你所能做的最 AI 垃圾内容（AI slop）的视频。」好，这是它想出来的。我把麦克风对着它，这样你们能听到。「四十亿年来，水有一个问题。它一直没有 AI 驱动——直到现在。隆重推出 Wet，世界上第一款用整个海洋训练出来的水。我们问了我们最聪明的水分子，它们长大后想成为什么。『我想成为一朵云。』『我想成为一道彩虹。』然后是 Kevin。『我要经常性收入。』我们让 Kevin 当了 CEO。他的第一个动作，就是把补水放到了付费墙后面。现在，每月只需 99 美元，你就能解锁第二口。现在，湿润度提升 300%。水需另行购买。」好。

[3720s - 3840s]

I thought that was like the funniest thing. It was really like the first time I laughed from something a model produced. I'm gonna publish this, by the way. All right, give me a sec. I'm gonna post this. Matt Schumer built something cool. It seems jaw-dropping destruction game. Wow. Okay, we're gonna take a look at that. Yeah, this is literally this is literally the prompt I gave it. Make it the most, make the most AI slop video you possibly can. Jonah, what's up? Congrats on six point three. All right, I just posted this. If you guys want to watch it again, please do. Too funny. I I don't know. I I love it. I.

【译】我觉得那简直是最搞笑的东西。那真的算是第一次我被模型做出来的东西逗笑了。顺便说一句，我要把这个发布出去。好，给我一秒钟。我把它发出去。Matt Schumer 做了个很酷的东西。看起来是款惊掉下巴的破坏游戏。哇。好，我们会看一看那个。对，这真的就是，这真的就是我给它的提示词。做成最、做成你所能做的最 AI 垃圾内容（AI slop）的视频。Jonah，怎么样？恭喜 6.3。好，我刚把这个发出去了。如果你们想再看一遍，请去看吧。太好笑了。我不知道，我太喜欢它了。我……

[3840s - 3960s]

I love it. All right, let's see. I think that's about it. Oh, this—I guess this last one. This one's really cool. So I just wanted to make a calm puzzle-solving game. And here we go. It's called Pieceful. You can select different puzzles to make. It's all very 3D. So, like, let's start. I can drop this. I'll drop this in chat if you want to play it. A lot of fun. You can look around. So, like, we're just in a living room. We solve the puzzle. Obviously, it's a little easy because it tells you what the puzzle is in the background. Oh, you can click the hint. So, yeah, you can put it together. You kind of move it however you see fit. We have different puzzles. They're all somewhat easy. You can upload a photo and make your own puzzles. And then we have different settings. So we can do a beach, right? Here's a beach. We can do the mountains. So now we're sitting in the mountains. So this is just like a calm puzzle game. Enjoy. Yeah, I think it's really cool. So, all right, let's let's wrap it up. Look, the model's incredible. You should go use it. It has three times the amount of quota for it. It is highly efficient. It fixes all the problems from 6.2. Highly recommend it. I want to give a shout out to all the members who joined today. Thank you, Greg.

【译】我太喜欢了。好，来看看。我觉得差不多了。哦，这个——我猜是最后一个。这个真的很酷。我就是想做一个安静的解谜游戏。来看吧。它叫 Pieceful。你可以选择不同的拼图来拼。都很有 3D 感。那么，开始吧。我可以把这个丢出去。如果你们想玩，我会把这个丢到聊天区。很有趣。你可以四处看看。比如我们现在就在一个客厅里。我们来解这个拼图。显然，它有点简单，因为背景里会告诉你拼图是什么样。哦，你可以点提示。所以是的，你可以把它拼起来。你按你觉得合适的方式移动它。我们有不同的拼图。它们都还算简单。你可以上传一张照片，制作你自己的拼图。然后我们有不同的场景。我们可以选海滩，对吧？这是海滩。我们可以选山里。现在我们就坐在山里了。所以这就是一个安静的解谜游戏。好好享受。对，我觉得它真的很酷。好，我们来收尾吧。听着，这个模型太不可思议了。你们应该去用。它的配额是三倍。它非常高效。它修复了 6.2 的所有问题。强烈推荐。我想向今天加入的所有会员致意。谢谢，Greg。

[3960s - 4013s]

Marmar, Michael, Kevin, appreciate it. Appreciate membership. Appreciate you hanging out. You should, if you're not a YouTube member, you can go do that. We have the Frontier Pass, which gives you a bunch of additional content and some cool stuff. We also give a bunch of products. Let's see. I actually want to show this off because we're pretty proud of it. We have this Tool Vault, which, like, if you're a member, you get over two thousand dollars in different memberships: Firecrawl, ElevenLabs, here.now. Like, this all comes with the membership, which is, I think, five bucks a month if you do it through YouTube. So, thanks for everybody joining. I appreciate it. We'll do more of these. See ya.

【译】Marmar、Michael、Kevin，感谢。感谢加入会员。感谢你们的陪伴。如果你还不是 YouTube 会员，你可以去加入。我们有 Frontier Pass，它会给你一大堆额外内容和一些很酷的东西。我们还提供一大堆产品。我看看。我其实想展示一下这个，因为我们挺为之自豪的。我们有这个 Tool Vault，如果你是会员，你能拿到价值超过两千美元的各种会员服务：Firecrawl、ElevenLabs、here.now。这些都是随会员附送的，如果通过 YouTube 订阅的话，我想是每月五美元。所以，感谢每一位加入的朋友。我很感激。我们以后会多做这类直播。再见。
