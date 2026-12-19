---
title: "OpenAI 称 Skydive 让你「以思维的速度」用电脑：演示称比旧版 computer use 快 17 倍、安全栈从头重建，所有数字仍属厂商自述"
date: 2026-12-19T13:23:29+08:00
draft: false
tags: ["灰色信源", "OpenAI", "GPT-6", "Agent", "Computer Use", "语音交互", "模型发布"]
categories: ["podcast-summary"]
summary: "OpenAI 于 2026 年 12 月 15 日直播发布 Skydive：在 ChatGPT 里说话，模型实时看屏幕、点击、输入。演示者称其比以往 computer use 快 17 倍以上，OSWorld 任务不到两分钟完成（其称人类约两小时）；安全团队称回合制断点消失后从头重建安全栈，以探针加推理两阶段复核，且不保留视频音频、不用于训练。首发仅限 Mac 的 Pro 与 Business Premium。所有数字均为 OpenAI 自述，未独立核实。"
---

## 先说结论

OpenAI 在 2026 年 12 月 15 日的官方直播里发布了 Skydive：在 ChatGPT 应用里对着电脑说话，模型实时看屏幕、点击、输入，替你完成从改字体、起草邮件到画钟、找视频片段的任务；OpenAI 称它「看与点击」比自家以往的 computer use 快 17 倍以上（最快档称达 26 倍），OSWorld 知识工作任务「不到两分钟」完成（其称人类平均约两小时）。

真正的矛盾不在速度，而在速度带来的结构变化：computer use 一旦从回合制变成连续实时流，原本挂在回合之间的安全检查就失去了挂载点，OpenAI 称为此从头重建了安全栈——探针看模型内部激活做第一道筛子、可疑动作再交第二阶段推理系统复核——并声称 Skydive 在安全评测上「与 Terra 和 ChatGPT 同样安全，多数情况下更安全」。

读者该关心的是，「人掌舵、模型动手」的交互正在被产品化、无障碍被放在首发叙事的中心，而首发只面向 Mac 上的 Pro 与 Business Premium 用户，Windows、欧洲与更低档位排在后面，OpenAI 自己也承认它「有点吃算力」。

信源性质必须先说明：这是 OpenAI 自家的产品发布直播而非评测，全场没有第三方赞助口播，但整场本质上是厂商对自家产品的宣传，所有速度、安全与可用性数字均为 OpenAI 员工自述，本文未做独立核实；第三方实测与安全视角可分别对照本站的 [Wes Roth 四小时实测](https://inkeast.github.io/MessageDaily/posts/2026-12-19-wes-roth-openai-skydive-four-hours-voice-control-excel-video-editing-grokbot-sponsor/) 与 [AI:AM 一文](https://inkeast.github.io/MessageDaily/posts/2026-12-18-aiam-miessler-bitter-wall-cyberattack-wave-skydive/)。

## 信源说明

- **频道与节目**：YouTube OpenAI 官方频道（@OpenAI），视频《Introducing Skydive in ChatGPT: Use your computer at the speed of thought》，链接 [https://www.youtube.com/watch?v=suIHOhNhgao](https://www.youtube.com/watch?v=suIHOhNhgao)，发布于 2026 年 12 月 15 日 03:31（北京时间；对应 YouTube 时间戳 2026-12-14T19:31Z），时长 1393 秒（约 23 分 13 秒）。形式为产品发布直播：预录开场、现场演示、用户视频、安全与研究问答，没有访谈环节。
- **主持人与嘉宾**（以音频自述为准，并与官方频道公开资料核对）：Sam Altman（预录开场，交接时团队称「Thanks, Sam」）；Ari（自述管理 OpenAI 的 Frontier Interfaces 团队，负责现场演示与串场）；Ryan（Skydive 研究与产品）；Luke（Skydive 产品与工程）；Tomer（Safety Team）；Hanson（Post Training Team，做 computer use）；用户视频主角 Danny Kurtzman 与 Steve Way（主持人介绍为 The Good, Bad Things 联合创作者；片中用语音操作 Premiere 的是 Steve，Danny 在旁观看——按对话内容推断）。未自报姓名的串场句按上下文归为主持人（疑为 Ari）。
- **赞助披露**：本场无第三方赞助口播。但整场为 OpenAI 官方产品发布直播，属厂商宣传内容，所有性能、安全与可用性说法均为 OpenAI 员工自述，本文按「OpenAI 称/演示者称」口径转述，不作为独立评测。
- **标题与内容是否相符**：相符——标题即全片主题，全片都在介绍与演示 Skydive；官方频道原生上传，未见改题记录。
- **转写方式与覆盖情况**：英文自动转写，共 12 段，覆盖 [0s–1393s]，无受损或空白段。已应用校正：OS World→OSWorld（公开基准名）。保留原文的疑点：「Steven Danny」（疑为「Steve and Danny」）；「when I was dead」「Yo, Jack」「Good, hello, Steven」等疑为转写错误，均无法核实，按原文保留、正文未采用其字面含义。
- **声明**：本文为转写整理与归纳，数字与说法归属节目与嘉宾，未独立核实。

## 把「让 ChatGPT 用你的电脑」放进交互史：开场定位与两种指令粒度（[0s–240s]）

OpenAI 官方频道这场 23 分钟的直播没有访谈环节，而是一场由员工接力完成的产品演示：预录的开场、几段现场演示、一段用户视频，再由安全与后训练（post-training）团队回答「为什么可以放心让它动你的电脑」。先把信源性质说清楚——这是厂商自己的发布直播，不是评测，下文所有速度、安全、能力方面的数字都是 OpenAI 员工在自家直播里的说法，本文未做独立核实。

直播以 Sam Altman 的预录开场起手。他说自己因为出差只能预录，但仍请求团队让他来做这段开场，理由是这是「OpenAI 发布过的最酷的东西之一」[0s–120s]。他把 Skydive 放进一个人机交互史的框架里：历史上「使用电脑的方式」只发生过少数几次彻底改变，从键盘鼠标到多点触控是一次，ChatGPT 让人用自然语言指挥电脑是一次，而这一次是「让 ChatGPT 操作你的电脑」。他对 Skydive 的两句评价——「与我看过的任何 computer use（计算机操作）都不同」「快 10 倍以上，也聪明得多」——指向同一个判断：速度和智能一起跨过了某道门槛，体验「像魔术一样」。他还说 OpenAI 现在已经很少做直播，但这次认为必须实时展示才能传达这种体验，并希望观众自己去试。

交接之后，三位演示者依次自报身份：Ari 负责 OpenAI 的 Frontier Interfaces（前沿界面）团队，Ryan 做研究与产品，Luke 做产品与工程 [0s–120s]。Ari 给出的产品定义很朴素：对着电脑自然说话，让它替你做事；它之所以好用，是因为快——按他的说法，看屏幕和点击「比我们以前做过的任何 computer use 快 17 倍以上」。这句定义里有一个容易被忽略的前提：用户「看得到它正在做的每一步、保留所有细节，同时实时引导和掌舵」。换句话说，这场演示预设的并不是全自动，而是「人看着、人掌舵」的半自动——这是本文从演示设计里读出的推断，并非 OpenAI 的原话。

接下来 Ari 的两段演示正好展示了使用的两端 [120s–240s]。Skydive 的入口就在 ChatGPT 应用内，点一个按钮就开始监听；他先用几句话让它把一段文字改成红色、放大、再删掉，证明它能听到并即时响应。然后他打开 2048 游戏，按「新游戏、左、下、左、上……」逐条下指令，模型照做；接着他改口让模型「自己玩」，再连续要求「更快」「尽可能快」，模型开始高速自动操作，他评价「还不错」。Ari 由此总结：指令可以细到「点哪里、输入什么」，也可以只给一个高层任务让它端到端完成，而两种粒度可以在同一场对话里随时切换。

第二段演示转向办公场景，也带出了一个值得留意的细节 [120s–360s]。Ari 让 Skydive 打开 Gmail 起草一封给 Andrew 的邮件：主题写 Skydive，正文说「有阵子没联系了，想给你看一个我们在做的很令人兴奋的东西」，再接一首以 Skydive 为题的俳句；随后他不断加码——把邮件里每个 Skydive 都加上下划线、换成大号 Comic Sans、让每一段用不同的字体和字号——最后让它署名「Ari, Luke, and Ryan」，并特意要求「加牛津逗号」。Ari 笑称这是他见过最好的邮件。真正的信息点在他按下发送那一步：他说「你可以看到，它一直在等我们确认之后才发送」。对一个能自己操作电脑的智能体（agent）而言，「发送」是不可逆动作，而演示者把「等待确认」当作产品行为主动展示出来——这与后文安全团队讲的「不让它执行你不想要的操作」是同一件事的两面。

## 三件事必须同时发生：Skydive 的架构，以及它如何忽略闲聊（[240s–480s]）

演示进入第三段时，Ari 让 Skydive 打开 Excalidraw（一个白板画图工具），「把我们正在聊的东西实时画成图」，同时把话筒交给 Ryan 讲原理 [240s–360s]。Ryan 把 Skydive 拆成三个「极其重要的组件」：速度是「一切的核心」，再加上音频理解和视频理解，三者「同时」工作。他强调速度不只是模型的速度：「模型、网络、客户端都必须以极高的速度运行，任何一环慢了，整个系统就慢下来。」

机制上，Ryan 的描述有两个关键词：交错（interleaved）与并行。模型一边看屏幕、一边接收新输入、一边推理——他说这是一个前沿推理模型（frontier reasoning model）；音频方面，原生音频直接进入前沿模型，与「思考」交错；视频方面，来自桌面的视频流也与思考和音频交错。于是「从用户那里收到新信息—看到屏幕—思考—执行动作」被绑得极紧，产生了「非常非常低的延迟」。他没有给出任何延迟毫秒数或模型规模，能确认的只是结构：按他的描述，这不是「语音转文字、再喂给模型、再调截图工具」的流水线拼接，而是多模态输入与推理在同一个循环里交错进行。

紧接着的演示解释了音频理解为什么算一个独立组件 [360s–480s]。Ryan 全程在讲解而没有下指令，他明确说：「我现在没有在给它下指令，它是个相当聪明的模型，能分辨出差别，知道背景对话是什么意思」，知道两人仍在谈它该画的 Excalidraw；直到 Ryan 明确说「我想让它停止在 Excalidraw 里画了」，它才停。之后 Ryan 让它关掉 Excalidraw，打开桌面 videos 文件夹里的 Dev Day demo 视频、最大化，并找到「一个戴墨镜的男人的舞台特写」。他一边等一边继续说话，并解释「它其实还能听到我，只是把我说的话当作与它无关的东西忽略掉」。

值得注意的是，这次检索第一次失败了。Ryan 说「它第一次错过了」，随后又补了一句「让我们跳到他在台上的那个点」，并在它暂停到错误位置时纠正「不，等他上台时再暂停」。他借此解释每一次点击背后发生的事：「每次点击，它都得看屏幕、思考它看到的东西」；而在低延迟下，这种「看—想—点」的循环可以高频重复，所以错过一次之后能很快补回来。这是全场少数直接出现「演示没有一次成功」的地方，反而比后面顺利的片段更能说明产品真实的工作方式：它会出错，纠错靠的是人口头补一句，而快让它补得起。

最后一段偏娱乐：视频看完后，Ryan 让它关闭视频、退出 Finder，然后他和 Luke 用 Mac 自带的 Photo Booth 玩石头剪刀布 [360s–480s]。两人先调整取景，Ryan 让模型给两人头顶贴上姓名标签、把比分设为零，并设定条件「如果 Luke 赢了就不倒数直接拍照」；第二局再加一句「把获胜的手势画在屏幕上」。Luke 连赢，Ryan 笑称「你太擅长这个了」。这个片段的技术含义是实时的摄像头画面理解加条件触发，但它展示的仍然是同一个循环：看画面、判断、动作。

把这几段连起来看，演示覆盖了三个层次：操作系统层面（关窗口、退出 Finder、打开 Photo Booth）、网页应用（Gmail、Excalidraw）和专业桌面软件，而模型在所有层次用的都是同一套动作——看屏幕、点击、输入。这正是后文 Luke 敢说「任何一款软件」的底气所在：按直播展示的方式，它不依赖软件方提供接口，而是像人一样操作图形界面。代价也在同一处：既然走的是图形界面，它就继承了界面的所有局限——这是本文的推断，直播本身没有讨论这一点。

## 不会用 Illustrator 也能画钟：作为「协作者」的 Skydive（[480s–720s]）

把话筒交回 Luke 后，演示进入「应用程序」环节 [480s–600s]。Luke 的主张比前面几段都大：Skydive 可以使用「任何一款软件」，因此从没用过某款软件的人可以直接上手，专业用户则可以比以往更快地使用。他选的例子是 Adobe Illustrator——一款以菜单层级和快捷键繁复著称的专业矢量软件，对新手并不友好。这个主张的分量要看它成立的前提：Skydive 操作软件靠的是看屏幕、点界面，而不是调用软件方提供的接口，所以理论上任何有图形界面的软件都能用；但整场直播真正演示过的专业软件只有这一款，前面的 Gmail、Excalidraw、Photo Booth 都属于轻量应用。

演示的节奏值得按步骤拆开看。Luke 先让它新建一个方形文档、放大画布、把方形居中并「去掉一部分界面」；然后让它「画一个钟，像学校里会看到的那种」，还顺口补了一句「想想数字的样子，不过我相信你能搞定」，中途又催了一句「数字加得快一点」，再要求加上时针和分针并「设成当前时间」。接下来是他明确称为「协作者」的用法：他不直接说改成什么样，而是让 Skydive「在屏幕上给我看一些点子，怎么让这更像一座瑞士铁路钟」，等它列出方案后，再说「把这些在 Illustrator 里实现」，并要求它「在你写的文字里逐项打勾」——也就是说，Skydive 先把方案写成一段文字，再边做边勾，用户随时能看到它做到哪一步、还剩哪一步。他随后点出两件事：其一，Skydive「有时会出错」，但它能看到自己在做什么并「很快恢复」，他把这归功于速度快；其二，Skydive 甚至能使用它不认识的软件——靠读手册、看界面，或者自己试。

这一段呈现的人机分工是整场演示里最清晰的一处：像瑞士铁路钟这样的审美判断由人给出，方案列举、逐项执行和自检打勾由模型完成，出错时的修正也由模型看着屏幕自己完成。Luke 的自评正落在这里：「我不会用 Adobe Illustrator，这辈子从没用过，但现在我觉得自己能做出很有意思的东西。」这句话同时也是「任何一款软件」这条主张的边界：它证明的是不会用的人能做出东西，而不是专业用户能以专业精度完成工作，后者直播没有演示。

进入下一节 [600s–720s]，Luke 先让模型保存文件，再用「还有什么能让它看起来更精致、更打磨」的方式让模型自己提改进——加分钟刻度、修指针形状——并顺口注意到模型「自己就把分钟刻度画上去了」。他澄清了一个容易看错的地方：屏幕上那些手绘线条是 Skydive「画在电脑的任何位置」上的批注，而钟本身是用 Illustrator 画出来的。然后他要求「保持当前时间不变，但在 Illustrator 里移动秒针」，并由此点出 Skydive 的另一个特性：它「知道时间的流逝」，这对实时应用很重要——画面里的时钟不是一张静态图，而是一个会随时间更新的状态。演示以一句「挂断并结束通话」收尾：在 Luke 的用法里，Skydive 的会话更像一通电话，而不是一个等输入的对话框。

## 从个人经历到用户视频：速度为什么是无障碍问题（[600s–960s]）

Luke 把话题交给 Ryan 谈无障碍时，Ryan 的开场是「Skydive 对我个人极其重要」[600s–720s]。他自述约十年前在计算机安全行业工作，双手和双臂开始出现症状：先是能感觉到心跳在手里跳动、发麻，一年之内恶化到刺痛，以至于做一天工作可能换来之后数周的剧痛。他求医，并「花了数千美元」购买当时的辅助技术，却仍无法有效完成工作——「没有一样够快，没有一样能力够强，技术里缺口太多」，他因此感到「彻底绝望」。他说过去十年自己一直在做前沿无障碍技术，帮助处于同样处境的人重获能力、过上更好的生活。

Ryan 的说法是个人口述，不是医学结论；但它解释了这场直播为什么把「快」当作核心卖点：对无法长时间使用键盘鼠标的人来说，速度不是体验优化，而是能否工作的前提。他的结论也是全场最绝对的一句：「有了 Skydive，我认为我们正在进入一个全新的纪元——我们现在比键盘鼠标更快，在电脑上基本没有我们做不到的事。」这是一个员工在自家发布直播里的判断，本文按「Ryan 称」记录，不作为独立结论。

接着播放的是一段由 OpenAI 制作的用户视频，主角是被主持人介绍为 The Good, Bad Things 联合创作者的 Danny Kurtzman 与 Steve Way [720s–960s]。片中两人有一句口号：「The future is disabled」（未来是残障的）。视频开头是一句日常的问答——「你的小拇指是不是又累了」「我累坏了」——先交代他们身体承受的日常代价，再进入正题。内容是 Steve 用语音操作 Adobe Premiere 剪辑、Danny 在旁观看：把播放头移到 15 分 15 秒、在那里剪断、把刚剪的片段移到新序列、放大 Danny、饱和度调到 130、曝光调到 1、不喜欢就退回去、把 Steve 的音量提高 2，最后导出并命名为「I love me」。Premiere 是典型的键盘密集型专业软件——剪辑师通常靠快捷键推进播放头、打点、剪切，而片中 Steve 用的是口语化的指令，没有念任何快捷键名。Danny 在旁惊呼「要我一直保持沉默真是太难了」「这是我见过最疯狂的事」。Steve 随后说：「我现在能剪辑了。」

Steve 的几句自述是这场直播里情绪最重的部分。Danny 说他从高中起就开始剪视频；Steve 自己说那是他「第一件爱上的事」，受伤后无法再使用键盘，从未想过把它当职业，「只是热爱」，也以为再也回不到最初的速度；「如果在身体开始衰退的时候就有这个，我就不会有那么多精神痛苦和自我贬低」；「在 35 岁的现在，我找回了一件我以为永远失去的东西，而且是和我最好的朋友一起做，这是一份礼物。」片中另有一句「36 年来努力想走到某个地方」，转写无法确认出自谁，本文不据此推断任何一人的年龄。需要提醒的是，这是一段厂商制作的宣传视频，人物与对话由 OpenAI 剪辑呈现，本文只能转述片中口径，无法核实拍摄背景。

视频结束后，主持人回到镜头前感谢两位创作者，并请「研究与安全」的朋友自我介绍 [840s–960s]。Tomer 说自己来自 Safety Team（安全团队），Hanson 说自己在 Post Training Team（后训练团队）做 computer use。这里的串场者没有自报姓名，按上下文推断是此前负责演示的 Ari；直播没有给出更多身份信息，本文按「主持人」称呼。

## 回合制消失之后：安全栈如何重建，隐私怎么承诺（[960s–1200s]）

Tomer 先解释的问题很具体：以往 ChatGPT 里的 computer use 是回合制的——先截图，再决定动作，再执行，然后重复；这些「回合」天然给了安全检查挂载的机会 [960s–1080s]。而 Skydive 是全实时的：连续的视频流、持续的对话、电脑持续被操作，「我们不再有那些自然的断点」。但目标没有变，Tomer 把它拆成两类：一是仍然要防「前沿风险」，他举的例子是网络安全和生物滥用；二是「不想让 Skydive 去执行任何你其实并不想要的非预期操作」。前一类针对有人故意滥用模型，后一类针对善意的用户被误操作伤害——两类风险在实时模式下都失去了「在回合之间插一道检查」的机会，他的结论是「需要从地面起重建整个安全栈」。

Tomer 给出的方案是一个两阶段系统，并配上新的模型安全指令 [1080s–1200s]。第一阶段是一个 probe（探针）——一个「能看模型内部激活」的分类器，用来决定是否标记某个动作；被标记的动作才进入第二阶段，由一个推理系统「更仔细地看」。他坦白了两端的约束：探针必须抓住一切，「它漏掉的任何东西都不会有第二阶段把关」；同时又不能误报太多，因为「每一个误报都要让 Skydive 等第二阶段」，会把整体拖慢。他们的解法是把探针「做得比通常的探针更大」，把准确率提到「真的能用」的水平，同时仍然实时运行；另一头则尽量加速第二阶段——「你发一笔付款时不想等太久」。整段没有给出召回率、误报率或延迟的具体数字。

这套设计里有一个值得记住的结构：安全检查从「每个回合之后做一次完整的」变成了「每次动作前先过一个便宜的筛子，可疑的才做贵的检查」。它的可靠性完全取决于那个筛子——探针漏掉的，后面没有任何补救；探针过严，用户就会感到卡顿。Tomer 没有说筛子有多大、多准，只说「比通常大」且「实时」。

Hanson 负责回答「测得怎么样」[1080s–1200s]。他说团队把现有的安全与对齐评测（evals）改造成 Skydive 的实时形态；Skydive 基于 6.1 Terra 模型；在所有评测上「与 Terra 和 ChatGPT 同样安全，多数情况下更安全、更对齐」，并在很大程度上归功于 Tomer 描述的增强防护，细节在博客与链接的安全卡（safety card）里。这是厂商对自家模型的自我评测，评测项、通过线和样本量直播都没有展开，本文只记录其口径。

回顾前面的演示，可以看到这类风险在产品层面的两个落点：Gmail 演示里「发送前等待确认」，对应的是第二类风险——非预期操作——的产品化处理；而 Ryan 演示中模型「忽略无关对话」，则降低了把闲谈误当指令、进而触发非预期动作的概率。直播没有说明确认点是由探针标记触发的，还是由动作类型（发送、付款）预设的，这一点值得在安全卡里核对。

最后是隐私 [1080s–1200s]。主持人先承认产品形态本身的问题：Skydive 会拿到「你电脑屏幕上所有内容的实时视频流」，麦克风开着时也能听到声音。他给出的承诺是：不保留视频流和音频，也不用这些信息做训练，「这是一个很好的隐私优势，应该能让我们都安心使用这个产品」。直播中没有讨论例外情形——例如滥用监控、故障诊断日志、企业账户是否另有规定——这些只能等安全卡与政策文本回答。

## 两组数字、两档速度与分档开放：发布信息的读法（[1200s–1393s]）

进入最后一段，主持人问 Hanson「研究上是什么让 Skydive 成为可能」[1200s–1320s]。Hanson 的回答有两层。一层是积累：他说 GPT-6 系列模型在 computer use 等领域「持续处于最先进水平」，而 Skydive 是「第一次」把 computer use、视觉推理和 Ryan 提到的实时音频这几项前沿能力放到同一个产品里，背后是「预训练、强化学习、后训练和推理」多年的研究。另一层是数字，他给了两组，并先声明 Skydive「不只是快，也相当有能力」。

第一组来自 OpenAI 自称「我们的一项评测」的 OSWorld（公开的计算机操作基准名，转写稿曾把名字写成两个词）。按 Hanson 的描述，它测试模型在电脑上做知识工作的能力，例如写文档、做 3D 模型；这类任务人类平均要约两小时，Skydive「不到两分钟」完成，因此「比人类快 50 倍以上」，并且比 ChatGPT 中的 Terra 快 5 倍。第二组来自一个「更合成的」反应速度测试：模型要点击屏幕上移动的目标。Skydive 发布时带两档速度模式——fastest（最快）与 default（默认）；fastest 档每分钟可点击 300 次以上，「真的是超人」，约为 ChatGPT 中 Terra 的 26 倍；default 档也仍是 17 倍。这解释了开场 Ari 说的「快 17 倍以上」对应哪一档，也说明 Sam Altman 的「快 10 倍以上」是一个更保守的概括。

读这些数字时要分清三件事。其一，「快多少倍」说的是速度，不是成功率——OSWorld 的「不到两分钟」是任务完成时间，直播没有说完成率是多少。其二，「人类平均两小时」是 OpenAI 自述的数字，本文无法核对基准的原始设定。其三，两档速度是产品化的选择，更快的档位大概率对应更多算力——这是本文的推断，直播只说了 Skydive「运行起来有点吃算力」。Hanson 自己也补了一句：「数字讲不完整个故事，你真的得自己去试。」主持人则提到博客里有一张展示相对速度的可视化图。

把数字和演示放在一起看，还有一个落差值得指出：OSWorld 的「知识工作」任务与直播里演示的任务（改字体、画钟、找视频片段）不是同一类，直播展示的是交互体验，数字描述的是任务吞吐，两者之间没有在片中被连接起来。另外，「比 ChatGPT 中的 Terra 快 5 倍」说的是完成同一批任务的总耗时，而不是单次点击的速度——单次点击的速度是第二组数字（26 倍与 17 倍）在说的事，引用时应避免把两者混为一谈。

发布信息集中在最后半分钟 [1320s–1393s]。主持人说他们已经把 Skydive 分享给很多人、反馈「极为正面」；同时承认它「运行起来有点吃算力」，但希望尽可能开放给更多人。今天的范围是：Pro 与 Business Premium 计划的用户可用，仅限 Mac；Windows 版「很快」推出，欧洲也在推进中；假期期间 Plus 与 Business Standard 计划的用户可以获得一段免费使用时长，细节待公布。从开放顺序能读出一条线索：先 Pro 与 Business Premium，再 Windows 与欧洲，再用假期免费时长触达 Plus——这是一条按算力与风险逐步放量的路径，而不是一次性全量发布（本文推断）。对照本站此前两篇可以补上这场直播没有的东西：[Wes Roth 的四小时第三方实测](https://inkeast.github.io/MessageDaily/posts/2026-12-19-wes-roth-openai-skydive-four-hours-voice-control-excel-video-editing-grokbot-sponsor/)记录了独立用户在真实任务里的纠正次数与「它在自己动」的时刻（该文已注明其片中约三成是与 Skydive 无关的赞助演示）；[AI:AM 一文](https://inkeast.github.io/MessageDaily/posts/2026-12-18-aiam-miessler-bitter-wall-cyberattack-wave-skydive/)则从安全视角讨论了同一场发布会里「安全检查从回合制变成实时探针」意味着什么。

## 这期节目意味着什么

这场直播真正值得记住的不是某个倍数，而是它把「实时」明确说成了 computer use 的分水岭：速度改变的不只是体验，还有安全的挂载方式、评测的对象，以及谁有能力承担这种产品的算力成本。当 OpenAI 要为「发一笔付款要等多久」做工程取舍时，安全已经从模型属性变成了产品参数；而探针加复核的两阶段结构，大概率会成为其他做实时智能体的厂商的参照模板——这一点是本文的推断。

对普通读者，更可靠的做法是把这场直播当成一份「厂商承诺清单」而不是成绩单：哪些动作会等待确认、屏幕视频与音频是否真的不保留、Windows 与欧洲何时到位、假期免费时长之后怎么定价、安全卡里的评测到底测了什么。这些问题在第三方实测里已经有一部分的答案（纠正几次才能成、它什么时候「自己动」），剩下的要靠政策文本和更多独立用户的使用报告来补。

## 行业机制与启发

下面四条链条从直播里的事实出发，推断部分已标注；时间段依据为直播转写的区间。

**链条一：速度 → 交互范式变化 → 评测重心从成功率转向纠正成本**

- 变化/信号：OpenAI 称 Skydive 的「看与点击」比以往 computer use 快 17 倍以上，最快档每分钟点击 300 次以上（[0s–120s]、[1200s–1320s]）；演示中用户随时插话纠正，模型出错后「很快恢复」（[480s–600s]）。
- 直接原因：音频、视频与推理在同一个循环里交错进行，模型、网络、客户端端到端提速（[240s–360s]）。
- 谁获得/失去：获得者是无法长时间使用键盘鼠标的人、不会用专业软件的人（[600s–960s]）；承压的是以「降低软件学习成本」为卖点的教程与模板类产品，以及仍停留在回合制架构的 computer use 竞品（推断）。
- 二阶影响：评测的重心从「任务成功率」转向「纠正几次能成、什么声音会被误当指令、出错后多久恢复」——直播里已经出现「第一次错过」「口头补一句」的真实片段（[360s–480s]）。
- 未来观察指标：第三方实测中的纠正次数与误触发率；两档速度在真实任务里的延迟差；Windows 版与欧洲上线后的平台差异。
- 对读者的启发：判断一个计算机操作智能体，别只看演示里成功的那一次，看它失败之后要人说几句话才能救回来。

**链条二：实时化 → 安全检查失去挂载点 → 安全成为产品参数**

- 变化/信号：Tomer 称以往回合制的 computer use 在回合之间做安全检查，Skydive 全实时后「不再有自然的断点」，安全栈需要「从头重建」（[960s–1080s]）。
- 直接原因：连续视频流、持续对话、持续操作，使「每回合检查一次」的模型失效；同时要防前沿风险（网络安全、生物滥用）与非预期操作两类问题（[960s–1080s]）。
- 谁获得/失去：获得者是能在实时产品里保留防护的厂商与其高端用户；承压的是依赖「回合间插检查」的既有安全设计与安全评测方法——评测本身也要改造成实时形态（[1080s–1200s]）。
- 二阶影响：召回率与延迟的权衡被摆上台面——探针漏掉的无补救，误报多则拖慢；「发付款要等多久」成为用户可感知的安全成本（[1080s–1200s]）。
- 未来观察指标：安全卡中的评测项与数字；确认点由动作类型还是探针标记触发；第二阶段复核的实际等待时间。
- 对读者的启发：任何把批处理改成实时的系统（支付审核、内容审核、自动驾驶），都要重问一遍「检查挂在哪」——这条原则不限于 AI。

**链条三：算力成本 → 分档开放 → 订阅层级成为算力分配机制**

- 变化/信号：OpenAI 称 Skydive「运行起来有点吃算力」，首发仅限 Mac 上的 Pro 与 Business Premium 计划，Windows 与欧洲「在路上」，假期给 Plus 与 Business Standard 免费时长（[1320s–1393s]）；产品带 fastest 与 default 两档速度（[1200s–1320s]）。
- 直接原因：实时多模态推理加高频「看—想—点」循环带来的算力消耗（推断：直播未给任何成本数字）。
- 谁获得/失去：高端订户先获得；Plus 用户、Windows 用户、欧洲用户排队等待；对 OpenAI 而言，高端档位成为新能力的首发渠道。
- 二阶影响：订阅层级与速度档位可能共同构成算力定价的雏形；算力更便宜的竞品可以用「全量开放」做差异化（推断）。
- 未来观察指标：Windows 与欧洲的具体上线时间；免费时长结束后的定价；默认档是否被进一步降速或限额。
- 对读者的启发：看一项新能力的开放节奏，比看它发布会上的数字更能判断真实成本与成熟度。

**链条四：无障碍叙事 → 辅助技术市场的重心迁移**

- 变化/信号：Ryan 自述约十年前因双手双臂的症状无法有效工作，当时的辅助技术「没有一样够快」；Steve Way 在用户视频里说「我现在能剪辑了」（[600s–960s]）。
- 直接原因：语音加视觉理解替代手部操作，且速度足以跟上工作节奏——Ryan 由此称「现在比键盘鼠标更快」（[720s–840s]）。
- 谁获得/失去：行动障碍用户获得一件通用工具；专用辅助硬件与软件厂商面临通用模型的替代压力（推断）。
- 二阶影响：无障碍从「合规成本」变成「首发卖点」，可能影响企业采购与辅助技术报销的政策讨论（推断）。
- 未来观察指标：独立无障碍用户的长期使用报告；企业与机构的辅助技术采购是否转向通用订阅。
- 对读者的启发：一项技术「快不快」对不同人群的意义不同——对某些人，快是能否工作的前提，而不是体验优化。

## 参考来源

- 节目页：OpenAI 官方 YouTube 频道，《Introducing Skydive in ChatGPT: Use your computer at the speed of thought》，[https://www.youtube.com/watch?v=suIHOhNhgao](https://www.youtube.com/watch?v=suIHOhNhgao)（发布于 2026 年 12 月 15 日 03:31 北京时间，时长 1393 秒）。
- 频道页（用于核实频道归属）：[https://www.youtube.com/@OpenAI](https://www.youtube.com/@OpenAI)
- 直播中口述提及的官方博客与安全卡（safety card）：视频未给出具体地址，本文未抓取；本站 AI:AM 一文转引的官方部署安全页为 [https://deploymentsafety.openai.com/gpt-6-1-terra/skydive](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)（本文未直接访问核实，仅供对照）。
- 站内互链：
  - 第三方实测口径：[Wes 称连用四小时实测 OpenAI Skydive：语音控屏能剪视频、打动作游戏](https://inkeast.github.io/MessageDaily/posts/2026-12-19-wes-roth-openai-skydive-four-hours-voice-control-excel-video-editing-grokbot-sponsor/)
  - 安全视角：[Daniel Miessler 称 AI 正把黑客最难的部分变简单、却读不了你的心：攻击浪潮、「苦涩之墙」与 OpenAI「抱歉上一版」的一周](https://inkeast.github.io/MessageDaily/posts/2026-12-18-aiam-miessler-bitter-wall-cyberattack-wave-skydive/)

文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| OS World | OSWorld | OSWorld 为公开的计算机操作基准名，据上下文 |
| Steven Danny | 保留原文 | 保留原文；转写疑似「Steve and Danny」，无法核实 |
| safety for skydiving | safety for Skydive | 产品名为 Skydive（视频标题），上下文为主持人请 Tomer 谈 Skydive 的安全做法 |
| want skydiving going | want Skydive going | 同上，指 Skydive 执行用户不想要的非预期操作 |
| in skydive, as you all have just seen | in Skydive, as you all have just seen | 产品名大小写统一，与全篇 Skydive 一致 |
| how skydive works | how Skydive works | 产品名大小写统一 |
| components of skydive | components of Skydive | 产品名大小写统一 |
| For the speed of skydive | For the speed of Skydive | 产品名大小写统一 |
| Need to add another skydived underline | 保留原文 | 保留原文；疑为「Need to add another Skydive underline」（漏了一个 Skydive 的下划线），无法核实 |
| I started video editing when I was dead | 保留原文 | 保留原文；疑为「when I was eight/ten」一类年龄表述的转写错误，无法核实 |
| Yo, Jack, just hit hit spacebar | 保留原文 | 保留原文；「Jack」疑为称呼或产品名的误听，无法核实 |
| the Dev Day demo | 保留原文 | 保留原文；OpenAI 活动通常写作 DevDay，但此处是桌面文件名，无法核实 |
| based on the 6.1 Terra model | 保留原文 | 保留原文；本站 AI:AM 一文按官方部署安全页写作 GPT-6.1 Terra，口述未带 GPT- 前缀，不作补写 |
| Good, hello, Steven. | 保留原文 | 保留原文；疑为转写错误（主持人回到镜头前的串场句），无法核实 |
| every instance of skydiving in the email | 保留原文 | 保留原文；演示邮件里要求加下划线的词，口播可能是 Skydive 也可能是单词 skydiving（跳伞），无法核实 |

## 转写原文（修正版）

[0s - 120s]

Good morning. We have something extremely exciting to show you today. I'm pre-recording this because I have to be traveling at this time, but I'm so excited about it, I really asked the team if they would let me do the intro this way. Anyway, this is one of the coolest things OpenAI has ever launched. There have been a small number of times in history when the way to use a computer has totally changed. Going from keyboard and mouse to multi-touch was one of those. I think ChatGPT, when people could start using computers in ways where it just understood natural language, was another one. And now we're letting ChatGPT use your computer. So we're very excited to introduce Skydive. Skydive is much different than any computer use I've seen before. It's more than 10 times faster. It's much smarter. And bringing this together gets it across a sort of threshold that to me feels like magic. You can work with your computer in a totally new way. I feel way more productive, way more creative, and I can do things that I just didn't, you know, didn't think a computer was ever going to be able to do. So we we don't do live streams as much anymore, but this one felt like one of these moments where we had to show it to you live in real time to get across a little bit of this magic, and then of course we hope you'll just try it for yourself. So I will hand it over to the team, and they'll start showing it to you. Thanks, Sam. My name is Ari, and I manage the Frontier Interfaces team here at OpenAI. Hey, I'm Ryan, and I work on research and product for Skydive. I'm Luke, and I work on product and engineering for Skydive. We're really excited about Skydive. It's a whole new way to use your computer where you just talk to your computer naturally and ask it to do things, and it performs the task for you. And it feels really great to use because it's incredibly fast. It can see and click over 17 times faster than any computer use we've done before, and that makes it feel really, really fun and creative to use your computer because you can see exactly what it's doing. You stay in all the details, but you get to guide and steer it in real time, and it makes it very empowering. And so I'm really excited to sort of show.

【译】早上好。今天我们有一件极其激动人心的东西要给大家看。这段是我提前录制的，因为这个时间我得在路上，但我实在太兴奋了，专门问团队能不能让我用这种方式做开场。总之，这是 OpenAI 有史以来发布过的最酷的东西之一。历史上曾有过少数几次「使用计算机的方式」被彻底改变的时刻。从键盘和鼠标到多点触控是其中之一。我认为 ChatGPT 也算一次——从那时起，人们可以开始用计算机能直接听懂的自然语言来使用电脑。而现在，我们让 ChatGPT 来操作你的电脑。所以我们非常激动地介绍 Skydive。Skydive 和我之前见过的任何计算机操作（computer use）都不一样。它快 10 倍以上，也聪明得多。把这些加在一起，它就跨过了一道门槛，在我看来那感觉就像魔法。你可以用一种全新的方式与电脑协作。我感觉自己的效率高得多、创造力也强得多，还能做到一些我以前根本不认为计算机能做到的事。我们现在已经不太常做直播了，但这一次感觉就是那种必须现场实时演示给大家看的时刻，好让你们体会一点点这种魔力，当然之后我们希望你们亲自去试一试。那么我把话筒交给团队，他们会开始给大家演示。谢谢，Sam。我叫 Ari，负责 OpenAI 的 Frontier Interfaces（前沿界面）团队。嘿，我是 Ryan，负责 Skydive 的研究和产品。我是 Luke，负责 Skydive 的产品和工程。我们对 Skydive 感到非常兴奋。这是一种全新的电脑使用方式：你只需自然地跟电脑说话，让它做事，它就会替你完成任务。用起来感觉非常棒，因为它快得惊人。它「看」和「点击」的速度比我们以前做过的任何计算机操作都快 17 倍以上，这让你在使用电脑时感觉非常、非常好玩、有创造性，因为你能清楚地看到它正在做什么。所有细节都在你的掌握之中，同时你还能实时引导、掌控它，这让人感觉特别有力量。所以我真的很兴奋地想给大家展示——

[120s - 240s]

To you and use it together right now. So, Skydive lives right here in the ChatGPT app, and I can start it by clicking this button. And now it's listening. Hey, Skydive, can you hear me? Cool. Can you actually write that in red? Can you make it way bigger? Okay, nice. Get rid of that, so you can see Skydive can hear me and it can operate extremely quickly based on what I say. I can also use it to do things on my computer. So I'm going to try playing a game. Can you go to 2048 and follow my instructions? Press new game. Left, down, left, up, left, down, right, up, left, down, right. Okay, so Skydive, can you actually play the game yourself? I can do better than that. Yeah. Can you go faster? Can you go even faster? Yeah, go as fast as you possibly can. Show us how fast you can go. Okay, pretty good. Can you close the window? So you can see with Skydive, also I can give it very granular instructions, like I can tell exactly what to click or or type, or I can give it a higher level task and it can do it end to end while I guide and steer it. I'm going to try doing like a productivity thing. Can you go to Gmail and write a like draft a new email for me? Write it to Andrew. Yeah, the first one. Yeah. Make the subject Skydive and write, Hey Andrew, it's been a while since we caught up. I'd love to show you something new we're working on that is really really exciting. And then can you put a colon and write a write a haiku about about the product? Can you use the word Skydive in the haiku?

【译】——给大家展示，并且现在就跟它一起用。Skydive 就在 ChatGPT 应用里，我点这个按钮就能启动它。现在它在听了。嘿，Skydive，你能听到我吗？酷。你能把这句话用红色写出来吗？能把它弄得大很多吗？好，不错。把它去掉。所以大家可以看到，Skydive 能听到我说话，而且能根据我说的话极其迅速地操作。我也可以用它在我电脑上做事。我来试着玩个游戏。你能打开 2048，然后按照我的指令操作吗？按「新游戏」。左、下、左、上、左、下、右、上、左、下、右。好，那么 Skydive，你能自己来玩这个游戏吗？「我可以玩得比那更好。」好。你能更快一点吗？能再快一点吗？对，尽可能快。让我们看看你能有多快。好，相当不错。你能把窗口关掉吗？所以可以看到，用 Skydive 时我还可以给它非常细粒度的指令，比如精确告诉它点什么或输入什么；也可以给它一个更高层次的任务，让它端到端地完成，同时由我来引导和掌控它。我来试试做点生产力方面的事。你能打开 Gmail，帮我起草一封新邮件吗？写给 Andrew。对，第一个。对。主题写 Skydive，正文写：「嘿 Andrew，我们好久没联系了。我很想给你看看我们正在做的一个新东西，真的非常令人兴奋。」然后你能加一个冒号，写一首、写一首关于这个产品的俳句吗？能在俳句里用上 Skydive 这个词吗？

[240s - 360s]

And then, can you underline every instance of skydiving in the email? Okay. What else should we say? Need to add another skydived underline. Can we add some crazy fonts? Let's see some Comic Sans in the email. Some big Comic Sans. Yeah. Great. Can you make each paragraph its own font and a different size? Really go crazy with it. Okay. Definitely the best email I've ever seen. Can you sign it, Ari, Luke, and Ryan? With an Oxford comma. Thank you, Ari. You're welcome. Press send. Okay. Yeah. Go ahead and send it. You can see it was waiting to send the email until we confirmed as well. Um, can you close this and open Excalidraw, and then now can you sort of just draw what we talk about in a graphical way live? Ryan, do you want to tell us a little bit more about how Skydive works? Oh, I would love to. There are three extremely important components of Skydive. The speed is the center of absolutely everything in it, and it also has incredible audio and video understanding, and these all work together at the same time. For the speed of Skydive, the model, the network, and the client all have to perform at incredible speeds, and if any one of them is slow, the entire system slows down. So, as you can see, it acting, looking at the screen, and taking in new input. It's also reasoning at the same time. This is a frontier reasoning model, and for everything to be this fast and to work together this way creates just an absolutely magical interactive experience that wasn't possible before now. In terms of the audio understanding, the model is getting native audio directly into the frontier model, interleaved with the thinking. It's also getting a stream of video from the computer desktop, interleaved with the thinking at the audio. So the model gets new information from the user. It can see the screen and it can think and perform actions, all tied very tightly together, which creates.

【译】还有，你能把邮件里每一处「skydiving」都加上下划线吗？好。我们还该写点什么？需要再加一处「skydived」的下划线。我们能加一些疯狂的字体吗？让我们在邮件里看看 Comic Sans。大号的 Comic Sans。对。太棒了。你能把每一段都设成各自的字体和不同的大小吗？尽情搞夸张一点。好。这绝对是我见过的最棒的一封邮件。你能署名 Ari、Luke 和 Ryan 吗？要带牛津逗号。谢谢你，Ari。不客气。按发送。好。对，发送吧。大家可以看到，在我们确认之前，它一直等着不发送这封邮件。嗯，你能把这个关掉，打开 Excalidraw，然后现在你能把我们谈到的东西实时画成图形吗？Ryan，你愿意多讲一点 Skydive 是怎么工作的吗？哦，我很乐意。Skydive 有三个极其重要的组成部分。速度是其中一切的核心，它还有令人难以置信的音频和视频理解能力，而且这些都同时协同工作。为了达到 Skydive 的速度，模型、网络和客户端都必须以惊人的速度运行，其中任何一个慢了，整个系统都会变慢。所以，正如你们所见，它在行动、看屏幕、接收新输入，同时还在推理。这是一个前沿推理模型，而让一切都这么快、并且以这种方式协同工作，创造出了一种在此之前根本不可能的、绝对魔法般的交互体验。在音频理解方面，模型是把原生音频直接送入这个前沿模型，与思考交错进行。它还接收来自电脑桌面的视频流，与思考和音频交错进行。所以模型从用户那里获得新信息，它能看屏幕、能思考、能执行操作，全都紧紧绑在一起，这就造就了——

[360s - 480s]

Creates this very very low latency, incredible experience that we're having right now. Also, because of the audio understanding, you may be able to tell Ari was giving it a bunch of commands. I'm not currently giving it commands. It's a pretty smart model. It can tell the difference. It can tell what background conversation means. It knows we're still talking about the thing it's supposed to excalidraw. But now I would like it to stop drawing an excalidraw. I wanted to close this, and we're going to show a quick demo. Go into videos on the desktop. There's the Dev Day demo there. I want you to pull that up and maximize that video, and I want you to find the spot in the video where there's a guy close up on stage with sunglasses on. And as this is going, I'm going to keep talking to it. It actually can still hear me. It's just ignoring what I'm saying is basically irrelevant to it. But it gets to scrub around. It missed the first time. Let's see. Every time it clicks, it has to look at the screen and think about what it's seeing, and it's able to do this at pretty low latency. Let's go to the point where he's on stage, actually. Developers and a few new tools to make. And then pause it. No, pause it when he's on stage. Let it do it. Thank you. Let's close this now, and close out of Finder, and let's open Photo Booth. Luke and I are going to play rock paper scissors. Okay, we in frame. Let's adjust. This is Luke. Can you put a label above his head? And this is Ryan. Also give us a score of zero. And then if Luke wins rock paper scissors, I want you to take a photo without a countdown. All right, you ready? On on shoot. Rock paper scissors shoot. All right. Let's do it again. And draw the winning move on screen also. Sounds good to me. Rock paper scissors shoot. All right, Luke, you're way too good at this. Let's hand it back to Luke to talk about using Skydive with applications. Cool, thanks. So let's let's let's close Photo Booth. Great. So one thing that we're really excited about with Skydive is Skydive can use

【译】——造就了我们此刻正在体验的这种延迟极低、令人惊叹的体验。另外，得益于音频理解能力，大家可能看得出来，刚才 Ari 在给它下达一连串指令。我现在并没有在给它下指令。这是个相当聪明的模型。它能分辨出来。它能听懂背景对话的含义。它知道我们仍在谈论它应该用 Excalidraw 画的那个东西。不过现在我希望它停止在 Excalidraw 上画了。我想把这个关掉，我们来看一个简短的演示。进入桌面上的 videos 文件夹。那里有一个 Dev Day demo。我想让你把它打开并把那个视频最大化，然后我想让你在视频里找到这样一个位置：有个戴墨镜的家伙在台上给特写。在它进行的时候，我会继续跟它说话。它其实还能听到我。它只是把我说的话当作跟它基本无关的东西忽略掉。它得四处拖动进度条。第一次它没找到。看看。它每次点击，都得看屏幕、思考它看到的东西，而它能以相当低的延迟做到这一点。我们直接跳到他在台上的那个点吧。「开发者们，还有几个新工具要做……」然后暂停。不，等他上台时再暂停。让它自己来。谢谢。现在把这个关掉，退出 Finder，打开 Photo Booth。我和 Luke 要玩石头剪刀布。好，我们在画面里了。调整一下。这是 Luke。你能在他头顶上加个标签吗？这是 Ryan。再给我们一个 0 分的比分。然后如果 Luke 赢了石头剪刀布，我要你直接拍照，不要倒计时。好了，准备好了吗？预备——开始。石头剪刀布，出！好。我们再来一局。同时也把获胜的手势画在屏幕上。我觉得可以。石头剪刀布，出！好，Luke，你在这方面实在太厉害了。我们把话筒交回给 Luke，来讲讲怎么在应用程序里使用 Skydive。好，谢谢。那么我们我们我们先把 Photo Booth 关掉。好。关于 Skydive，让我们非常兴奋的一点是，Skydive 可以使用

[480s - 600s]

Any piece of software. This is really exciting because it means anyone can use software that they've never used before, and if you're a pro user, you can use software faster than ever. So to show this, can you open Illustrator? Okay. I want you to make a new document. I want the document to be a square, and I want you to zoom in on the canvas. Cool. Great. And can you like center the square on the screen or like get rid of some of the UI? Cool. So what I'd like you to do is, could you draw a clock, like maybe something that you'd see in a school? Yeah. Thinking like numbers. Although I'm sure you can figure it out. Yep. All right. Add the numbers faster. Cool. Yep. And hour hand, minute hand, and can you make that the current time? Great. Cool. So the really cool thing about Skydive is you can think of Skydive as a collaborator with your work as you use software. So can you show me some ideas on the screen of how we can make this more like a Swiss railway clock? Yeah. Just draw some ideas, like. Oh, cool. That's great. Okay. So I want you to implement those on the Illustrator. Can you check them off as you do on the on the text that you wrote? You can see Skydive sometimes will make a mistake, and then it can see exactly what it's doing, and it recovers very quickly. It's a benefit of it being so fast. Skydive can even use software it doesn't know about by reading manuals or just looking at the UI or experimenting with it. Yeah. It's also kind of magical because like I don't know how to use Adobe Illustrator. I've never used it in my life, but now I feel like I could make something really interesting. Okay. Cool. So. Okay. Yeah. Thanks. We're going to save it. Yeah. Great.

【译】——任何一款软件。这真的令人兴奋，因为这意味着任何人都可以使用自己从未用过的软件；而如果你是专业用户，你可以以前所未有的速度使用软件。为了展示这一点，你能打开 Illustrator 吗？好。我想让你新建一个文档。文档要是正方形的，然后我想让你放大画布。酷。好。还有，你能把正方形居中显示在屏幕上，或者去掉一些界面元素吗？酷。那么我想让你做的是，画一个时钟，就像你在学校里会看到的那种？好。想着数字。不过我相信你能自己搞定。对。好。把数字加得更快一些。酷。对。再加时针、分针，你能把它设成当前时间吗？好。酷。Skydive 真正酷的地方在于，你在使用软件时，可以把 Skydive 当作你工作中的一个协作者。那么你能在屏幕上给我展示一些点子，看看怎么把这个改得更像瑞士铁路钟吗？好。就画一些点子。哦，酷。太棒了。好。那么我想让你在 Illustrator 里实现这些点子。你能在做的时候，把你写的那些文字里的项一条条勾掉吗？大家可以看到，Skydive 有时会出错，但它能看清自己正在做什么，然后很快恢复。这是它足够快带来的好处。Skydive 甚至能使用它并不认识的软件——通过阅读手册、或者只是看界面、或者上手试验。是的。这也挺神奇的，因为我不知道怎么用 Adobe Illustrator。我这辈子从来没用过它，但现在我觉得自己可以做出一些非常有趣的东西。好。酷。那么。好。对。谢谢。我们把它保存一下。好。太棒了。

[600s - 720s]

Okay, is there any other things we could do to make this look a little bit more polished or refined? Okay, yeah. Why don't you add the minute ticks and refine the hand shapes? I like that too. Just noticed it drew the minute ticks itself between. Yeah. So the drawings you're seeing on the screen, Skydive can draw anywhere on your computer, as you've seen in some of these demos, but it's using Illustrator as well. Cool, and I think another fun thing to do would be, can you keep the time still be the current time, but can you move the second's hand? Just just move it in the tools in Illustrator. The really neat thing about Skydive is Skydive is aware of the passage of time, and this is really great for real time applications. So it can take a clock in Illustrator. This is great. Cool. Let's. I think that's all we're going to demo for now. So can we hang up and end the call? Okay, great. So now I'm going to take it to Ryan, who's going to talk about Skydive and accessibility. Skydive is extremely personally important to me. About ten years ago, I was working in computer security, and I started developing symptoms in both hands and arms that started with feeling my heartbeat pounding in my hands, feeling tingling, and then over the course of a year, it eventually escalated to stabbing pain, where I couldn't do a day's work without having potentially weeks of excruciating pain afterwards. And I sought doctors, and I spent thousands of dollars on the existing technology of the time, and was completely unable to effectively do my job. Nothing was fast enough. Nothing was capable enough. There were so many gaps in the technology that I felt completely hopeless. And I've spent the last ten years of my life building frontier accessibility technologies to help people in that situation and in similar situations become empowered.

【译】好，还有什么别的办法能让这个看起来再精致、再打磨一点吗？好，对。你何不加上分钟刻度，再把指针的形状修一修？这个我也喜欢。刚注意到它自己把分钟刻度画在了中间。是的。所以大家在屏幕上看到的这些图画——Skydive 可以在你电脑的任何地方画，正如你们在刚才一些演示里看到的，不过它同时也在使用 Illustrator。酷，我觉得还有一件好玩的事：你能让时间仍然是当前时间，但把秒针动一下吗？就用 Illustrator 里的工具来移动它。Skydive 真正了不起的一点在于，Skydive 能意识到时间的流逝，这对实时应用来说非常有用。所以它能处理 Illustrator 里的一个时钟。这太棒了。酷。我们来……我想我们目前要演示的就是这些了。那我们能挂断、结束通话吗？好，太好了。现在我把话筒交给 Ryan，他会讲讲 Skydive 和无障碍（accessibility）。Skydive 对我个人来说极其重要。大约十年前，我在做计算机安全工作，我的双手和双臂开始出现症状，起初是感觉心跳在手里悸动、有刺痛感，然后过了一年时间，最终升级为针刺般的疼痛，以至于我做一天的工作，之后可能要承受几周剧烈的疼痛。我四处求医，花了数千美元买当时现有的技术设备，却完全无法有效地完成我的工作。没有一样东西够快。没有一样东西够强。技术上有太多的空白，让我感到彻底绝望。而我把自己生命中的最近十年都用来构建前沿的无障碍技术，帮助处在那种处境以及类似处境中的人们重新获得力量、

[720s - 840s]

And build a better life for themselves. And with Skydive, I think we're entering a completely new era where we are now faster than the keyboard and mouse, and there is basically nothing we cannot do on a computer. This is going to be so incredible. After a moment, we're going to hand to someone from research and safety to talk a little bit more about the background behind Skydive. And up next, we have a video from Danny Kurtzman and Steve Way, co-creators of The Good, Bad Things. Here it is. What? Is your pinky tired as always now? I'm exhausted. What do we always say, Stephen? The future is disabled. Yo, Jack, just hit hit spacebar. Can you hear me? Can you hear me? Open Premiere. Put the playhead at 15 minutes and 15 seconds. Cut there. Take what we just cut and move it to a new sequence. Let's zoom in on Danny a little bit. Hmm. Do 10 more. I want to play with the saturation. Let's put it at 130. And let's put the exposure at one. No, I don't like that. Go back. Let's raise Steve's audio by two. Let's export this and title

【译】并为自己构建更好的生活。而有了 Skydive，我认为我们正在进入一个全新的时代：我们现在比键盘和鼠标更快，在计算机上基本上没有什么我们做不到的。这将是难以置信的。稍后，我们会交给研究和安全团队的同事，多讲一点 Skydive 背后的东西。接下来，我们有一段来自 Danny Kurtzman 和 Steve Way 的视频，他们是 The Good, Bad Things 的联合创作者。请看。什么？你的小拇指现在还是像往常一样累吗？我累坏了。我们总是说什么来着，Stephen？「The future is disabled」（未来是残障的）。哟，Jack，就按一下、按一下空格键。你能听到我吗？你能听到我吗？打开 Premiere。把播放头放在 15 分 15 秒。在那里剪切。把我们刚剪的那段移到一个新的序列里。把 Danny 放大一点。嗯。再做 10 个。我想调一下饱和度。把它设成 130。然后把曝光设成 1。不，我不喜欢那样。退回去。把 Steve 的音量提高 2。我们把这个导出，标题定为

[840s - 960s]

I love me. Open that clip. What? In 36 years of trying to get somewhere, I was like, "I love you." I I would not have had any of the opportunities that I have now without all this, dude. What? Did I just witness that? That was so hard to be silent for. I'm not gonna lie, Stephen. That was the craziest shit ever. I can edit now. What do you think? Literally, I can edit now. Cause I knew half the shit that came out of your mouth. But like, honestly, that was that was sexy, dude. How you feeling? No, like seriously, how you feeling after that? Like you've been editing since you were in high school, Stephen. How does it feel after you do what you just did? I started video editing when I was dead, but it was the first thing that I fell in love with. And after my injury, I couldn't use a keyboard anymore. I never wanted to do this as a career because it was just a passion, and I never thought that I could ever get back to the pace that I did when I first started. If I had this when my body.

【译】「I love me」。打开那个片段。什么？在努力想有所成就的 36 年里，我当时就说，「我爱你们。」老兄，如果没有这一切，我现在拥有的这些机会我一个都不会有。什么？我刚刚是亲眼目睹了那个吗？要一直保持沉默实在太难了。我不骗你，Stephen。那是最疯狂的一次。我现在能剪片了。你觉得怎么样？真的，我现在能剪片了。因为你说出口的那些话，有一半我都明白。不过说实话，老兄，那真的、真的很带劲。你感觉怎么样？不，说真的，那之后你感觉怎么样？Stephen，你从高中就开始剪片了。做完你刚才做的事之后，感觉如何？我开始剪视频的时候「已经死了」（转写疑似误听，原文 dead），但那是我第一件爱上的事。受伤之后，我再也不能用键盘了。我从来没想过把这个当职业，因为它只是一种热爱，我也从没想过自己能回到刚起步时的那种速度。如果我身体——

[960s - 1080s]

I started to decline. I would not have had all the mental anguish and self-deprecation that I had, but I am so grateful that at 35, I now have something I lost forever. And to do this with my best friend is such a gift. Good, hello, Steven. Welcome back, and thanks to Steven Danny for making that amazing video. It's so inspiring to think about what this technology can do for so many people. Joined by some friends from Research and Safety, do you guys want to introduce yourselves? Yeah, I'm Tomer from the Safety Team. I'm Hanson. I'm on the Post Training Team working on computer use. Tomer, do you want to tell us a little bit about how we approach safety for Skydive? Yeah. So in prior versions of ChatGPT, computer use was all turn-based. So you would start off by taking a screenshot, then deciding what action to take, actually go and take that action, and repeat. And so these turns sort of gave us a natural opportunity to run all of our various safety checks. But in Skydive, as you all have just seen, everything is real time. You have a continuous stream of video. You're talking to the model. The computer is taking actions, and we don't have those natural break points anymore. And so we still have to defend against frontier risks such as cyber security or bio misuse. And at the same time, we don't want Skydive going and taking any unintended actions you didn't actually want it to. So we needed to rebuild our safety stack from the ground up to make this work.

【译】——开始衰退的时候就有它，我就不会经历那些精神上的煎熬和自我贬低；但我非常感激，在 35 岁的时候，我现在拥有了曾永远失去的东西。而且能和我最好的朋友一起做这件事，真是一份礼物。好，你好，Steven。欢迎回来，感谢 Steven Danny 制作的那段精彩的视频。想到这项技术能为这么多人做的事，真是鼓舞人心。今天还有几位来自研究和安全团队的朋友，你们能自我介绍一下吗？可以，我是安全团队的 Tomer。我是 Hanson，在后训练（post-training）团队做计算机操作（computer use）。Tomer，你愿意讲讲我们是怎么为 Skydive 做安全的吗？好。在之前的 ChatGPT 版本里，计算机操作完全是回合制的。也就是先截图，然后决定采取什么动作，再去实际执行那个动作，如此循环。这些回合就给了我们一个天然的时机来运行各种安全检查。但在 Skydive 里，正如大家刚才所见，一切都是实时的。有连续的视频流，你在和模型说话，电脑在执行动作，我们不再有那些天然的断点了。所以我们仍然要防范前沿风险，比如网络安全或生物滥用。同时，我们也不希望 Skydive 去执行一些你并不真正希望它做的、意外的动作。因此我们需要从头重建整个安全栈，才能实现这一点。

[1080s - 1200s]

And so we ended up with a two-stage system that we paired with new model safety instructions. The first stage is a probe, which is a classifier that can look at the model's internal activations to sort of decide whether to flag an action or not. And then any flagged actions get sent to a second reasoning system that can sort of take a closer look. And in this setup, it was really important for us to, you know, make sure that the probe actually catches everything, because anything that it misses, we don't have that second stage; it won't have a chance to take a look at it. And at the same time, we don't want too many false positives, because any false positive Skydive has to wait for the second stage, and we don't want to slow everything down. And so we found that we were able to make the probe larger than probes usually are, and get the accuracy up to a point where this works really well, and still kept the probe all running in real time. At the same time, we also needed to go and make sure that we sped up the second stage as much as we possibly could, because we don't want you to have to wait too long anytime you're trying to say send a payment. Hanson, I know you've been you and the team have been measuring this new system. Can you tell us a little about how well it works? Yeah, so for Skydive, we converted our existing safety and alignment evals to the unique real-time system that Skydive uses. And so Skydive is based on the 6.1 Terra model. And compared to the existing model on all of the evals, we find that Skydive is actually as safe, or in many cases even safer and more aligned than than Terra and ChatGPT. And that's in large part thanks to the enhanced safeguards that Tomer just talked about. And you can find all the details in our blog in the linked safety card. Cool. That's really awesome to hear about. One other thing that we want to talk about is privacy. So we, you know, been thinking about this because Skydive gets a live video feed of everything that's on your computer screen, and it can also hear the microphone if the microphone is on.

【译】最终我们做出了一个两阶段系统，并为其配上了新的模型安全指令。第一阶段是一个探针（probe），它是一个分类器，可以查看模型的内部激活，用来决定要不要把某个动作标记出来。然后任何被标记的动作都会被送到第二个推理系统，由它再仔细看一看。在这种设计下，对我们来说非常重要的是，要确保探针真的能抓住一切，因为任何它漏掉的东西，都不会进入第二阶段，第二阶段也就没机会去看它。与此同时，我们也不想要太多误报，因为任何一个误报都会让 Skydive 不得不等待第二阶段，我们不想把一切都拖慢。于是我们发现，可以把探针做得比通常的探针更大，把准确率提到一个让这套系统运转得非常好的水平，同时仍然让探针全部实时运行。与此同时，我们还需要确保把第二阶段尽可能地加速，因为我们不希望你在比如说要发送一笔付款时等待太久。Hanson，我知道你和团队一直在测评这个新系统。你能讲讲它的效果如何吗？好的，针对 Skydive，我们把现有的安全与对齐评测（evals）都改造适配到 Skydive 所使用的独特实时系统上。Skydive 是基于 6.1 Terra（口播如此）模型的。在所有评测上与现有模型相比，我们发现 Skydive 实际上同样安全，在很多情况下甚至比 Terra 和 ChatGPT 更安全、对齐程度更高。这在很大程度上要归功于 Tomer 刚才讲的那些增强的防护措施。大家可以在我们博客链接的安全卡（safety card）里找到所有细节。酷。听到这些真是太棒了。我们还想谈的另一件事是隐私。我们一直在考虑这个问题，因为 Skydive 会获取你电脑屏幕上所有内容的实时视频流，如果麦克风开着，它还能听到麦克风的声音。

[1200s - 1320s]

And we wanted the product to feel private, so we don't retain the video feed or the audio, and we also don't train on that information. So that's a great privacy benefit that should make us all feel comfortable using this product. So Hanson, I was wondering if you could also tell us about what in research made Skydive possible in the first place. Yeah, so as we've seen with the GPT-6 series of models, our models have consistently been state-of-the-art at computer use and many other things. But also, I think I'm really excited about Skydive because it's the first time where we've brought together our frontier capabilities in not just computer use and visual reasoning, but also, as Ryan mentioned, the live audio aspect. And this is really the product of years of research across pre-training, RL, post-training, and inference. And seeing this all come together is super magical. And so Skydive is not just fast, but it's also quite capable. So it's based on 6.1 Terra, as I mentioned, and so on one of our evaluations called OSWorld, which tests the model's ability to do knowledge work on a computer, such as like writing documents or making 3D models. So these tasks take about two hours for for a human to do on average, and Skydive can do these tasks in just under two minutes. So that's over 50 times faster than the human speed, and also five times as fast as Terra in ChatGPT, which is pretty amazing. And we've also tested Skydive's reaction times on a on a more synthetic test where the model has to click a moving target across a screen. And so we're launching Skydive with two speed modes: fastest and default. So in the fastest setting, Skydive can click over 300 times per minute, which is really superhuman, and that's about 26 times faster than Terra in ChatGPT. And even on the default setting, that's still 17 times faster than than we we can see in ChatGPT. And so I think the numbers don't really tell the whole story. I think you really just have to try it for yourself to experience the magic. It's one of the most incredible human AI interaction experiences we've ever seen. Totally, I really like the visualization that you guys put in the blog.

【译】我们希望这款产品给人私密的感觉，所以我们不保留视频流和音频，也不用这些信息做训练。这是一个很大的隐私优势，应该能让我们所有人放心地使用这款产品。那么 Hanson，我想知道你能不能也讲讲，研究上是什么让 Skydive 最初成为可能。好的，正如我们在 GPT-6 系列模型上看到的，我们的模型在计算机操作和许多其他方面一直是最先进的。但此外，我对 Skydive 感到特别兴奋，因为这是我们第一次把前沿能力汇集在一起——不仅是计算机操作和视觉推理，还有 Ryan 提到的实时音频方面。而这真正是跨预训练、强化学习（RL）、后训练和推理多年研究的成果。看到这一切汇聚在一起，真是太神奇了。所以 Skydive 不仅快，而且相当能干。如我所说，它基于 6.1 Terra（口播如此）。在我们一项名为 OSWorld 的评测上——这项评测测试模型在电脑上做知识工作的能力，比如写文档或制作 3D 模型——这些任务平均需要人类花大约两个小时，而 Skydive 只用不到两分钟就能完成。也就是说，它比人类快 50 倍以上，也比 ChatGPT 中的 Terra 快 5 倍，这相当惊人。我们还在一个更人工化的测试中测了 Skydive 的反应时间，模型要点击屏幕上一个移动的目标。我们发布 Skydive 时会提供两种速度模式：最快档（fastest）和默认档（default）。在最快档设置下，Skydive 每分钟可以点击超过 300 次，这真的是超人般的速度，大约比 ChatGPT 中的 Terra 快 26 倍。即使在默认档设置下，仍然比我们在 ChatGPT 里看到的快 17 倍。所以我认为这些数字并不能完全说明问题。我认为你真的得亲自试一试，才能体验到那种魔力。这是我们见过的最不可思议的人机 AI 交互体验之一。完全同意，我真的很喜欢你们放在博客里的那个可视化图表。

[1320s - 1393s]

Also, that shows the relative speeds. We are, as you can tell, really excited about this new product and technology. We've shared it with a bunch of people so far, and we've gotten incredibly positive feedback. People really love to use this thing, and we're hoping that you love to use it as well. Skydive is a bit compute-intensive to run, but we want to get it out to as many people as we possibly can. So we're excited that today, Skydive is going to be available to everyone on our Pro plans as well as our Business Premium plans, specifically on Mac. And we're also working soon to bring it to Windows, and we're working to bring it to people in Europe as well. And then, because we want to expand access as much as possible, we are going to do a promotion over the holidays where people who are on our Plus and Business Standard plans will be able to get some free time to use Skydive so that they can experience the magic as well. So stay tuned for more details, and thank you so much for joining. We can't wait to hear what you think.

【译】——那个图表展示了相对速度。大家看得出来，我们对这款新产品和新技术真的非常兴奋。到目前为止，我们已经把它分享给了很多人，收到的反馈极其正面。人们真的很喜欢用这个东西，我们希望你们也会喜欢用它。Skydive 运行起来有点吃算力，但我们希望让尽可能多的人用上它。所以我们很高兴地宣布，今天 Skydive 将面向我们 Pro 计划以及 Business Premium 计划的所有用户开放，具体是在 Mac 上。我们也在努力很快把它带到 Windows 上，同时也在努力把它带给欧洲的用户。此外，因为我们希望尽可能扩大使用范围，我们将在节假日期间做一个促销活动，让 Plus 和 Business Standard 计划的用户可以获得一些免费使用 Skydive 的时间，让他们也能体验这种魔力。所以请关注更多细节，非常感谢大家的参与。我们迫不及待想听听你们的想法。
