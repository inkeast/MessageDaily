---
title: "五六条提示做出一个游戏加预告片：一场赞助演示里，独自创作者的门槛被压缩到了哪里"
date: 2026-12-08T12:40:25+08:00
draft: false
tags: ["灰色信源", "Wes Roth", "Manus", "Agent", "AI趋势", "游戏开发"]
categories: ["podcast-summary"]
summary: "Wes Roth 的一支付费赞助视频：主持人用全新账号上的 Manus 2.0 Max，从一个想法出发，称 Manus 用 1 小时 20 分钟搭出职业、装备、敌人与经济模拟，再用约 45 分钟做出带实机占位的预告片初剪，全程约五六条提示。文章梳理跨线程共享简报、色板一致、一键衍生 skill 的工作流，并保留其限定：角色转为创意，上线只是第一步。能力表述均为赞助演示中的主持人口径，未独立核实。"
---
## 先说结论

这期是 Wes Roth 频道的一支付费赞助视频：主持人在 [120s–240s] 自述「本视频由 Manus 赞助」，结尾还放了 1000 免费积分的推广口播，因此文中所有能力表述都应读作「在赞助演示中主持人称」，而非独立评测。在这个前提下，它展示的过程仍然值得看：主持人用一个全新账号和 Manus 2.0 Max 桌面应用，从一个「中世纪小镇给冒险者当基地」的想法出发，称 Manus 连续工作 1 小时 20 分钟搭出职业、经验、装备、敌人、经济模拟和版本控制，再用约 45 分钟做出带「此处放实机画面」占位的预告片初剪，最后总共只发了五六条提示，就拿到一个可玩游戏和多版预告片 [120s–240s] [360s–600s] [1200s–1298s]。

真正的矛盾不在「AI 能不能做游戏」，而在主持人反复划出的那条边界：基础工程被自动化之后，「你的角色现在严格变成了创意性的」[360s–480s]；他把几款头部手游「年入十亿美元、日入 300 万美元」的数字摆出来，又立刻强调「不是说你能做到」，并把 1.0 版本的门槛从「钱、技术、团队三者都要」改写为「24 小时内」，同时承认上线后仍要打磨、听玩家反馈 [720s–840s]。

读者该关心的原因有两点。其一，是一条完整的工作流证据链：游戏代码 → 打包 brief（地点、任务、视觉风格、logo、色板）→ 线程间可见、视频线程自行去游戏线程拉取素材 → 实机录屏 15–20 秒未剪素材 → 成片；主持人称三段产出的色板「和 brief 里描述的一模一样」[360s–480s] [840s–960s] [960s–1080s]。其二，他把这件事的落点放在「一个人能做多少」而不是「内向还是外向」上——用那张老板、领导者、孤独内向者拉车的梗图，追问有宏大愿景的人是否还需要团队和资本才能做出第一个版本 [1080s–1200s]。这些是主持人的陈述与自评，本文未做独立核实。

## 信源说明

- 频道：Wes Roth（YouTube，约 33.7 万订阅）。视频标题「Manus AI built a FULL game and trailer...」，上传日期 2026-12-05，时长 1298 秒（21 分 38 秒）。
- 形式：主持人 Wes Roth 单人旁白加屏幕演示，无嘉宾；讲者身份据节目页简介核实，正文一律写「主持人称/主持人演示/主持人回忆」。
- 赞助披露：视频简介写明「This video is sponsored by Manus」并附 Manus 2.0 的 1000 免费积分兑换链接；主持人在转写 [120s–240s] 自述「本视频是 Manus 赞助的」，结尾称自己不拿签约佣金。本文所有产品能力、耗时与数字均为主持人在赞助演示中的陈述，不构成独立评测。
- 标题与内容：标题称 Manus 做出了一个「完整游戏和预告片」，与视频内容基本相符——演示确实覆盖了从游戏搭建到两版预告片的全过程；但「FULL game」是主持人的自我评价，主持人本人也在 [1080s–1200s] 承认此后「还有很多小的打磨要做」。
- 转写覆盖：全部 11 段，[0s–1298s]，无缺口。转写方式为本地 Qwen3-ASR 对英文音轨的转写，附录附逐段中文翻译。
- 专名说明：游戏名 Guildhaven 仅出现在视频简介中，转写里主持人只以「Mount Whatever」之类的玩笑称呼，正文提及游戏名时已注明「据视频简介」；可玩链接为简介所述的 manus.game 子域。
- 文中所有口径均为主持人在视频中的陈述（本期无嘉宾），本文未做独立核实。

## 一条提示做出一个游戏：1 小时 20 分钟的基础工程

主持人开场说，越来越多的人意识到用 AI 做软件和游戏有多容易：不再需要工作室或大团队，只需要一个想法。他补了一句自己的经验——学 AI 最好的方式之一，就是去做一件你真正在意、让你兴奋的东西。所以这期的目标是完整走一遍：做一个真正可玩的游戏，再给它配一支发售预告片，软件、游戏、测试、全部视频素材一起做出来 [0s–120s]。

工具是 Manus。主持人回顾，如果关注 AI 有一阵子，应该记得 Manus 刚问世时的样子：它是第一批真正大规模起飞的通用 AI agent 之一，时间大约在 2025 年初——按 AI 的年历算「基本是古代史」。它的核心定位是「agent 而不是聊天机器人」：不是告诉你怎么做，而是直接替你把活干完；此后不断加上更多功能和自动化。主持人提到自己在此前发布的视频里展示过它 [0s–120s]。

为了这次演示，主持人特意说明用的是全新安装、全新账号，只接入了当天要展示的内容；运行环境是 Manus 全新的桌面应用，档位为 Manus 2.0 Max。计划是：从一个原创想法出发，让 Manus 完整搭建，然后主持人亲自玩、通过创意方向去塑造游玩体验。他说这有点疯狂，因为这是他从小的梦想 [0s–120s]。

需要先说明的是：这是一支付费赞助视频，主持人本人在 [120s–240s] 明确说「本视频由 Manus 赞助」，并强调自己在今天之前很久、从 Manus 问世第一天起就一直在覆盖它。按照主持人的描述，Manus 的理念一直没有变：你把工作交给它，它从最初想法一路做到最终产出——你描述想要什么，它规划全部工作，调用所需工具推进，并在你给反馈时做修订。Manus 2.0 引入了新的 agent 基础设施，可以协调大规模任务并行运行。他给的例子正是这期视频：做一个「放在不多年前需要一个开发团队做上很多个月」的游戏 [120s–240s]。

主持人的起点是一个简单想法：一个等距视角的小镇管理游戏，冒险者来到镇上购物、买装备，然后出发做任务——他比作「SimCity，但是中世纪小镇，各路英雄把它当作出击冒险的基地」。他给了若干细节，但强调真正的打磨过程是在第一个世界搭好之后才开始的；Manus 还反过来问了他几个问题，比如怎么构建、大致要什么风格。屏幕上显示，它连续工作了 1 小时 20 分钟 [120s–240s]。

结果在主持人看来「大致正是我想的」，也抓住了他想呈现的风格；录制过程中它还因为完成某个子任务（主持人猜是一个视觉素材）而弹出提示。在这将近一个半小时里，它搭出了职业原型——战士（warrior）、游侠（ranger）、法师（mage）、牧师（cleric）、盗贼（rogue），加上经验系统、装备槽和敌人。主持人的解读是：任何游戏都从某些基础开始，赛车游戏有赛车游戏的基础，这类游戏有这类游戏的基础，而多数同类游戏共享一个地基——职业、某种经验与进度系统、装备掉落，「这就是游戏的意义所在」。这些机制与功能已经全部建好 [240s–360s]。

## 从「接受成品」到「引导创意」：机器人跑经济与版本控制

主持人紧接着划出一条边界：全部机制建好，不等于你就该照单全收；这是你在上面继续搭建的起点——职业系统已经有了、英雄与进度已经有了，现在由你把它塑造成你想要的样子 [240s–360s]。

他展示了几个他认为值得「欣赏」的细节。第一，它有长期进度设计，会讨论经济如何随游戏成熟而演化；并且已经让游戏「跑过一遍」——它创建了一批机器人在模拟时间里快速通关，因为是无头运行、不渲染画面，所以跑得非常快，并在此过程中发现了一些瓶颈和问题且自行修正。第二，所有不同版本都可以回退，版本控制是内置的 [240s–360s]。

主持人的判断是：他测试这些 AI 工具已经有几年，直到最近才达到这个水平——像 Manus 这样的工具「像整个软件开发工作室」：写代码、做图形和设计、跑模拟测试经济以确保一切正常、找出各种 bug 并修复 [240s–480s]。

一个具体交互可以说明人机分工：主持人发现建筑不能旋转，于是问怎么旋转，但很快意识到其实不需要——游戏会自动生成所有路径规划，这已经内置了。不过 Manus 还是直接把这个能力实现了，因为对美观来说它仍然有用，而且没有引入任何新问题 [360s–480s]。

主持人的结论是：基本上用一条提示，就做出了一个完整可玩的游戏；如果不在乎的话「可以直接发布」。他说这显然不是这期的重点，但重要的是理解你的角色现在「严格变成了创意性的」——你只是引导游戏向前，那些艰难、乏味、没人喜欢的「把脸磨麻」的工作已经从你的盘子里拿走了 [360s–480s]。

## 把游戏打包给「好莱坞」：线程互通与 45 分钟初剪

游戏本体有了之后，主持人的下一步是让 Manus 创建一个「包」，可以带到 Manus Studio 去做一支漂亮的预告片——用他的话说，Manus 在这里「有点像我们的好莱坞工作室，而我们坐在导演椅上」[120s–240s] [360s–480s]。他说这件事它全做完了：包里是你需要了解的关于这个游戏的一切——各个地点、任务、视觉风格、logo 参考，以及一整套可能用得上的素材，让它看起来就像这个游戏；还有色板、主色、背景等等 [360s–480s]。

接下来进入的是 Manus 的 Alchemy。主持人介绍，Alchemy 是用来做「第一剪」的工具——无论你想做什么视频，它先出一个初版；如果你有一些想法、某种想要的观感，它提供那种「导演的眼光和品味」把东西组合起来 [360s–480s]。

他觉得最酷的一点是：在这个桌面应用里，线程之间可以互相看到。因为这是全新账号，他开两个线程，一个做游戏、一个做视频；于是他直接告诉视频线程「去另一个线程，把你启动需要的东西都拉过来」——具体就是那份 brief，以及其他制作实机视频所需的内容 [360s–480s]。

主持人强调这个过程有多自动化：「我没做太多」，只是时不时进来丢一个提示，然后「可以去做个三明治」。他也补了一个限定：如果你真的在意最终成品，越到后面打磨时来回越多——但如果你在做那件事，大概率是因为你本来就喜欢做，所以那不是问题；目标是「尽快把无聊的工作全部处理掉」[480s–600s]。

从他的描述看，Manus 2.0 的 agent 基础设施工作方式是：读完整个 brief、所有图形素材和色板之后，开始干活——创作音乐、拉取它需要的任何工具。主持人说「你不需要深究太多」，他想说的重点是：无论你告诉它什么，它都会组建一支 agent 大军，各自拿到所需工具去搭建你要的东西。你看到的是提示和成品，但中间发生的事很多 [480s–600s]。

它做了大约 45 分钟。主持人展示预览时特别提醒：他事先明确说过实机画面会由他提供，所以片中有一部分看起来是这样——上面写着「这里放你的实机画面」；其余部分则是完整的动画，就是手游广告里那种展示主要特色、试图让玩家产生兴趣、点击购买或下载的风格 [480s–600s]。

## Boss 展示模式：为了预告片素材直接跳到末局

下一步是拿到真正实机的画面。主持人的顾虑很实际：他可能不想坐在这里玩一个小时才到那些更精彩的部分，于是他让 Manus 想个办法直接跳进末局，带着满装备的英雄去拍素材。他说 Manus「完全知道需要什么」，给出的方案是一个 Boss 展示模式——直接把你送进任意一场 Boss 战，满级、满装备队伍 [480s–600s]。

他解释这对进度类游戏的意义：这本来就是你想到达的地方——最好的英雄、最好的装备，去 raid 末局 Boss。演示里有多个不同的 Boss 和地点，包括终局 Boss；难度上有一档是「你被过度强化」的碾压局，另一档则是一场势均力敌的较量。战斗是多波敌人，越打越接近最终 Boss——「山顶那条龙，我们把它叫作 Mount Whatever」。此外还有一组开发者工具，可以用来测试游戏、确认一切正常。主持人的落点是：我们拿到了预告片需要的素材 [600s–720s]。

第一款预告片会更像手游广告，所以主持人觉得也可以再做一个动画感更强的版本，用 Alchemy 来试。他说 Alchemy 在 Manus 2.0 和 Manus 2.0 Max 里都可用，大概只需要 30 秒以内、「不需要太疯狂的东西」；根据他的实验，把东西放到自动档，效果相当不错 [600s–720s]。

他还顺带介绍了内置视频编辑器：可以先在顶层把活交出去，之后再看需要做多细，取决于个人偏好。编辑器支持基于转写的编辑，主持人称这是「大事」，自从这功能出现后他「再没回头过」——不熟悉的人可以理解为：不再在时间线上做细碎剪辑，而是直接看被说的话的转写文本，在上面编辑。工具里有多个视频模型，主持人说「现在」是个很有意思的时间点，因为 Seedance 2.5 Pro 实在太惊艳，只要某个工具能用上它，往往就能胜过其他一切 [600s–720s]。

## 任务板、放置机制与手游对比：「不是说你能做到」

主持人随后回到游戏本体，展示小镇里正在发生的事。他说这是游戏里的主要进度方式之一：你有一块任务板，组建小队，挑想要的英雄，点击出发；英雄外出做任务，需要消耗一定时间，而且可以设置自动重复。用他的分类，这有点像 auto battler（自动战斗），几乎内置了一个增量、放置类的游戏 [720s–840s]。

接着他给了一段行业背景，并先做了免责：「我不确定这是否还在发生，还是这波已经退了一点」——随着智能手机越来越普及、越来越好，这类游戏以及各种变体曾经大量崛起；其中最头部的几款、人人都玩过的那几款，年收入超过了 10 亿美元。「和这个差不多的游戏，日入 300 万美元」，他说其中一款城镇管理加战斗类游戏就是每天 300 万 [720s–840s]。

主持人马上把话收住：这「完全不是」说你做一个这样的东西就能达到那个数字。他真正想说的是：几年前，从一个想法走到 1.0 版本，要么需要很多钱，要么需要很多技术知识，要么需要一个团队——更可能是三者都要；现在这些壁垒全部移除，你可以在有想法之后 24 小时内拿到 1.0。他也保留了另一面的限定：上线只是第一步，之后还要打磨、改进、倾听玩家反馈，「仍然有很多工作要做」[720s–840s]。

这一段对他个人有特别意义。他说小时候这就是他的梦想——而且他特意说明，不是去游戏工作室、和其他开发者坐在一间屋里、不得不分享自己的想法；他只想创造东西、推动它的开发。他不一定想坐在那里画每一张图、写每一个机制，他要的是那种创造的自由，「我特别想让这个东西存在」。而在那个年代，没有任何类似的东西：你得投入一万小时去学技能，即便如此你也无法独自完成，你仍然需要和一群人在一起，而且很可能需要为一个有钱把这些人都放进一栋楼、让他们朝同一个目标干活的人工作。他的原话是：「现在我们有了这个——字面意义上就是我曾经的梦想。我算是把它显化成了现实。」[720s–960s]

## 从游戏代码到动画预告片：色板跨项目一致

回到成品，主持人放出了他们用 Seedance 做的视频（转写中为 Sea Dance）。他提醒观众注意它的做法：先用静态图片一个场景一个场景地搭起来，确保捕捉到游戏的感觉和风格；并且在这条视频的所有镜头、以及之前那条预告片里，色板都保持一致，「和 Manus 产出的 brief 里描述的一模一样」[840s–960s]。

他解释为什么这值得单独说：如果你过去试过做类似的东西，体验极其令人沮丧——各个部分看起来要么来自完全不同的主题，要么色板不同，好像根本拼不到一起；要让整个项目保持一致的观感有多难，做过的人都懂。而在这里，从游戏的搭建、代码，到 Seedance 视频，再到他们做的第一支预告片，「都是同一个游戏，没有任何混乱」。主持人的推论是：如果你想打造一个品牌、抓住某种观感，这种观感会在所有变体里持续存在 [840s–960s]。

工作流上，它还会逐镜头拆解自己是怎么做的。生成的文件是纯视频——没有文字、没有 logo，什么都没有。主持人的展示顺序是：先看原始版本是什么样，再看经过完整编辑器处理、加上所有东西、打磨得更漂亮的最终版 [840s–960s]。

## 一键变 skill、社媒文案与竖版：所有部门为你工作

最终版放完后，主持人指着一个按钮说：一键就能把这整套流程变成一个可复用的 skill；如果你会经常做、甚至只做几次，这都是个好主意。接着是两条衍生：想要社媒文案来推广这支片段——「就在这」；想要竖版——「就在那」。他的概括是：「这是你的软件开发部门、电影部门、市场部门，所有部门都在为你工作，所有部门合为一体。」[960s–1080s]

然后他补上了之前预告片里一直空着的那块：实机画面。他只是做了一小段屏幕录制——大概 10 到 20 秒的游戏过程，没有声音，比如就 15 秒游戏运行时的录屏，「完全未剪、未切割，我什么都没做」。另一段也一样，只是随便在游戏里点点东西，不缩放、不平移，20 秒。把这些交进去之后，放出了完成的预告片 [960s–1080s]。

主持人把整个项目收束为：从想法到上线——游戏、实机画面、围绕它搭建的预告片。创意方向贯穿整个过程，从游戏怎么玩，一直到「我们选择作为预告片第一个镜头的那一刻」；而且之后还可以继续塑造这个世界，在 Studio 里把项目和所有编辑工具放在一起用。他也坦白：从这里往后，还有很多小的打磨要做，只是他不打算在视频里做，因为「很多人会看烦」[1080s–1200s]。

## 「孤独的内向者拉车」：梗图、AI 与独自创作者

视频结尾，主持人放出一张常见的梗图：老板被员工拉着走；领导者跑在队伍前面，拉着整个团队一起走；而孤独的内向者独自一人拉着车。他说「我不知道你们怎么样，但我大半辈子都以为世界就是这么运作的」：你要么当老板，要么当领导者，要么当队伍里的一员；你不能只是创造，不能只是追随自己怀抱的任何愿景去把它做出来，而不去说服别人相信它。他说图下面还有一张——「内向者与 AI」；转写里他随后说的一句「Wearing a gentle now」疑似是梗图配文口误，无法核实，此处保留原意不展开 [1080s–1200s]。

他把这张图和这期视频连起来：这就是 Manus 这类工具的意义所在——他顺带提醒，Manus 是最早进入 agent 这一空间的那批产品之一。而这件事「与内向还是外向无关」，它关乎的是「你一个人能做多少」。如果你有一个宏大的愿景或想法，你是否被卡住了，除非你有团队、资本、资源和专业知识？还是说你能用几个小时的工作，把愿景的第一个版本做出来？他甚至不太愿意把这几小时叫工作：「我只是给它提示，然后可以去忙我自己的事，一两个小时后回来跟进。」[1080s–1200s]

按主持人的统计，整个项目他总共发了大约五六条提示；到最后得到的是一个完整可玩的游戏、几个不同版本的预告片；而且如果愿意，「几分钟内」还能有一个带搜索引擎优化的网站来推广游戏、自动化、插件、邮件列表，「你叫得出来的都有」。他的结论是：「历史上从未有比现在更好的创造时代。」[1200s–1298s]

结尾是赞助口播：主持人请观众用简介里的链接领取 1000 个免费积分，并声明自己不从中拿签约佣金、也拿不到这些积分，「完全取决于你」。他给的建议是：选一个你真正想做的东西——「别做电子表格，除非你热爱电子表格」；描述你想创造的，然后从第一个想法一路做到最终完整打磨的版本。「这些是未来的技能，」他说，「现在就是这样造东西。」据视频简介，这期做出的游戏名为 Guildhaven，可玩链接放在简介与置顶评论；主持人也在结尾邀请观众进去建镇、打 Boss [1200s–1298s]。

## 行业机制与启发

**链条一：agent 从「对话」变成「交付基础设施」。** 变化/信号：主持人称 Manus 2.0 引入新的 agent 基础设施，可以协调大规模任务并行，桌面应用里线程之间互相可见 [120s–240s] [360s–480s]。直接原因：单次对话承载不了「整个游戏」这种规模，需要把任务拆给一支「agent 大军」各取所需工具，再让不同线程共享上下文 [480s–600s]。谁获得/失去什么：独立创作者获得了一个「软件开发部门、电影部门、市场部门合为一体」的班子 [960s–1080s]；被挤压的是只提供初版代码、初剪或素材拼装的外包环节。二阶影响：价值从「写出来」转向「判断要什么」——主持人的原话是角色「严格变成了创意性的」，因为它连经济模拟和无头机器人测试都做了 [240s–360s] [360s–480s]。未来观察指标：多线程共享上下文是否成为主流 agent 产品标配；无头模拟与自动回归测试是否被内建为默认能力。对读者的启发：评估一个 agent 工具时，别只看第一条提示的成品，看它有没有版本控制、有没有自己发现瓶颈并修正的记录 [240s–360s]。

**链条二：brief 成为跨项目的「视觉合约」。** 变化/信号：主持人称从游戏代码到 Seedance 动画预告片再到第一支预告片，「都是同一个游戏，没有任何混乱」，色板「和 Manus 产出的 brief 里描述的一模一样」[840s–960s]。直接原因：游戏线程先产出一份包含地点、任务、视觉风格、logo、整套素材与色板的包，视频线程直接去拉取它 [360s–480s]；一致性不是靠人盯，而是靠同一份机器可读的 brief 在多个产物之间传递。谁获得/失去什么：小团队和单人创作者获得了过去只有品牌团队才有的跨物料一致性；失去的是「统一风格」这件事本身的稀缺性。二阶影响：营销物料的边际成本趋零——一键变可复用 skill、社媒文案、竖版 [960s–1080s]，内容数量的竞争会加速，差异化进一步向创意方向本身集中。未来观察指标：跨产物色板与风格一致性能否在更长的项目周期和多人协作里保持；可复用 skill 是否形成流通市场。对读者的启发：把 brief 当成项目管理对象来写，它越具体，下游所有产物的偏差越小（后半句为推断）。

**链条三：「想法到 1.0」被压缩，但「1.0 之后」没有。** 变化/信号：主持人称几年前从想法到 1.0 需要钱、技术、团队「更可能三者都要」，现在可以在 24 小时内拿到 1.0 [720s–840s]；他自己的全部投入约为五六条提示 [1200s–1298s]。直接原因：职业、经验、装备、敌人、任务板、自动重复这些基础工程是同类游戏共享的地基，可以被模板化生成 [240s–360s] [720s–840s]。谁获得/失去什么：有想法但缺资本与团队的人获得入场券；靠「能做出一个能玩的原型」作为壁垒的团队失去壁垒。二阶影响：主持人自己两次强调的另一面——上线只是第一步，之后还要打磨、改进、倾听玩家反馈 [720s–840s]；以及「如果你真的在意成品，越到后面来回越多」[480s–600s]。未来观察指标：独立创作者作品上线后的留存与迭代周期，而不是首版上线速度。对读者的启发：压缩的是启动成本，不是完成成本；排时间时把它花在 1.0 之后。

**链条四：赞助演示里「失败样本」的稀缺。** 变化/信号：这是一支付费赞助视频，主持人在 [120s–240s] 自述赞助，并称自己从 Manus 问世第一天起就在覆盖。直接原因：产品方需要一条完整、顺利的长流程演示来展示 Manus 2.0 的并行与线程互通。谁获得/失去什么：观众获得了罕见的端到端流程；失去的是独立性与失败样本——全程唯一的「问题」是建筑不能旋转，而主持人随即说其实不需要这个功能 [360s–480s]。二阶影响：读者对耗时（1 小时 20 分钟、45 分钟）和能力边界的判断只能依赖主持人的自述，缺少对照（推断）。未来观察指标：此类演示是否开始披露人工干预次数、费用与失败重试；独立第三方能否复现同样流程。对读者的启发：把赞助演示当作「可能性的上界」而不是「日常体验的中位数」。

**这对理解「独自创作者与 AI」意味着什么。** 主持人把落点放在梗图上——不是内向或外向，而是「你一个人能做多少」[1080s–1200s]。从这期视频能确认的是：在一套赞助演示里，从想法到可玩游戏加多版预告片的工作流已经被打通，瓶颈转移到了创意方向、审美判断和上线后的迭代。不能确认的是：这个流程在非赞助、非熟练用户手里是否同样顺畅，以及成本是多少。

**我应如何观察。** 看三件事：第一，跨线程共享上下文、内置版本控制和无头模拟是否成为 agent 产品的标配，而不是单家卖点；第二，用同一份 brief 衍生出的多产物（游戏、动画预告、实机预告、社媒文案）是否在更长的项目里仍保持一致；第三，独立创作者用这类工具做出的作品，上线六个月后的迭代频率和留存如何——这比「24 小时到 1.0」更能说明门槛是否真的消失。

## 参考来源

- 节目：Wes Roth 频道 YouTube 视频「Manus AI built a FULL game and trailer...」，https://www.youtube.com/watch?v=JPbv050mJhQ ，上传于 2026-12-05，时长 21 分 38 秒；单人旁白加屏幕演示，无嘉宾。
- 节目页称：本视频由 Manus 赞助（「This video is sponsored by Manus」），简介附 Manus 2.0 的 1000 免费积分兑换链接；视频章节为 00:00 Manus 2.0、03:12 Building Guildhaven、06:49 Trailer Brief、09:33 Boss Showcase、12:01 Town and Quests、14:41 Animated Trailer、17:36 Gameplay Trailer、18:33 Solo Development；简介称本期做出的游戏名为 Guildhaven，可玩链接位于 manus.game 子域。
- 节目页称：Manus 2.0 / Manus 2.0 Max 桌面应用、Alchemy 视频工具、Manus Studio 为演示中使用的产品名；文中对这些产品的全部能力描述均来自主持人在视频中的演示与陈述。
- 站内相关文章（同一主持人此前用其他 AI 工具做游戏与视频、以及 agent 委派相关主题）：
  - https://inkeast.github.io/MessageDaily/posts/2026-11-19-wes-roth-genspark-media-studio-grid-iron-guild/
  - https://inkeast.github.io/MessageDaily/posts/2026-10-29-wes-roth-blood-bench-ai-builds-everything/
  - https://inkeast.github.io/MessageDaily/posts/2026-11-27-wes-roth-hermes-agent-delegation-skill-lock/
- 文中所有口径均为主持人在视频中的陈述（本期无嘉宾），且视频为赞助内容，本文未做独立核实。

## ASR 校正表

| 原文 | 校正 | 依据 |
|---|---|---|
| take it to Manas Studio（2 处） | take it to Manus Studio | 全文产品名为 Manus，视频简介写明 Manus 2.0 / Manus Studio；同一句前文已出现正确拼写「Manus Studio」 |
| Manas's Alchemy | Manus's Alchemy | Alchemy 为 Manus 内置视频初剪工具，归属 Manus；上下文「next we go to ... Alchemy」 |
| with Manas with this desktop application | with Manus with this desktop application | 指代 Manus 桌面应用，同段前文「their brand new desktop application with Manus 2.0 Max」 |
| the Sea Dance video that we made | the Seedance video that we made | Seedance 为字节跳动的视频生成模型；主持人在展示动画预告片，并在 [600s–720s] 提到工具内置多个视频模型 |
| this Sea Dance video to that first trailer | this Seedance video to that first trailer | 同上，同一产品的重复识别错误 |
| C-Defense 2.5 Pro | Seedance 2.5 Pro | 上下文「They have a number of different video models ... 2.5 Pro just is amazing」，与 Seedance 视频模型系列名对应 |
| try out Mass | try out Manus | 结尾号召「用简介和置顶评论里的链接试用」，全文推广对象为 Manus |
| Wearing a gentle now | 保留原文 | 转写疑似梗图配文口误（主持人在翻看「内向者与 AI」梗图），无法核实，保留原文 |
| Mount Whatever | 保留原文 | 主持人的玩笑命名（「我们把它叫作 Mount Whatever」），非识别错误 |
| Manus 2.0 Max | 保留原文 | 产品档位名，非识别错误 |

## 转写原文（修正版）

[0s - 120s]

So more and more people are realizing how easy it is to create software and games with AI. You don't need a studio or a big team to get started anymore. You just need an idea. And here's the thing, and I've said this before, but one of the best ways to learn AI is very simply to build something that you actually care about, something that excites you. So today we're going to be building an actual playable game, start to finish, and we're going to give it a launch trailer. So make the software, the game, test it, and all the video and footage and everything, everything, everything that goes along with it. If you've been following AI for a while, you probably remember when Manus first came out. It was one of the first general AI agents that really took off in a big way. That was back in like early 2025, which is basically ancient history in in AI years. The big idea was an agent and not a chatbot. Instead of just telling you how to do something, it actually did the work for you. And since then, they've been just adding more and more functionality, automations, and some of you maybe seen the videos where I use it on like the first day that it comes out. But today for this demonstration, I got a fresh install, a fresh account. The only things that have been hooked up are the things that I'm going to show you today. So those are the only tasks we did, and this is their brand new desktop application with Manus 2.0 Max. We'll cover all that in a second. But we're going to create something from one original idea. We'll have Manus build it out entirely for us. We'll play it, and we'll shape that experience, and we'll kind of shape the experience of playing the game through whatever kind of creative direction that we want. It's crazy because that's kind of been a dream of mine since I was a little kid. So already started Manus on creating a lot of like the basics so we can build on top of it. So step one was creating the actual game, the entire game world with

【译】越来越多的人正在意识到，用 AI 来做软件和游戏有多容易。你不再需要一个工作室或者一个大团队才能起步，你只需要一个想法。而且有一点——这个我以前说过——学 AI 最好的方式之一，其实就是去做一个你真正在乎的东西，一个让你兴奋的东西。所以今天我们要从头到尾做一个真正能玩的游戏，还要给它配一支发售预告片（launch trailer）。也就是把软件、游戏做出来、测试好，再加上所有视频、素材，以及随之而来的一切、一切、一切。如果你关注 AI 有一阵子了，你大概还记得 Manus 刚发布的时候。它是最早真正大规模火起来的通用 AI 智能体（general AI agent）之一。那大概是 2025 年初的事，按 AI 年代算基本上就是远古史了。它的核心理念是做智能体，而不是聊天机器人。它不只是告诉你怎么做某件事，而是真的替你把活干了。从那以后，他们一直在不断加入越来越多的功能、自动化，你们中有些人可能看过我在它发布第一天就用它的那些视频。但今天为了这个演示，我用的是全新安装、全新账号。唯一接入过的，就是我今天要给你看的这些东西。所以那些就是我们做过的全部任务，而这是他们全新的桌面应用，搭配 Manus 2.0 Max。这些我们一会儿都会讲到。我们要从一个原创想法出发做出点东西。我们让 Manus 全程替我们把它搭建出来。我们会玩它、塑造这个体验，并且按照我们想要的任何创意方向去塑造玩这款游戏的体验。说来疯狂，因为这是我从小孩子时候起就有的一个梦想。所以我已经开始让 Manus 先做很多基础的东西，这样我们就能在它之上继续搭建。第一步是做出真正的游戏，整个游戏世界，包含

[120s - 240s]

The quests and gameplay mechanics, all of the graphics. Then we're going to take that actual gameplay footage. We'll bring it into Manus Studio, and we're going to turn it into a short trailer with music, gameplay footage, all the good stuff for the trailer. Manus is going to be kind of like our Hollywood studio with us in the director chair. Now this video is sponsored by Manus, but as some of you know long before today, I've been covering this since like day one when it first came out. So the idea behind Manus hasn't changed. They were one of the original innovators from the beginning. It was an AI agent that you would give work to. It would work through all the tasks from initial idea to final output. You describe what you want. It plans out all the work. It uses whatever tools it needs to progress on that goal, and it can make revisions when you give it feedback. Manus 2.0 is what we're using it today. It introduces new AI agent infrastructure, so you're able to coordinate massive tasks, run them in parallel. And here is an example. We're going to make a game that, not that many years ago, would take a team of developers working for many, many months. So I started with a simple idea. I wanted an isometric game where you manage a town that adventurers come to. They, you know, shop, buy equipment, and then they go on quests. This is kind of like SimCity, but it's a medieval town that various heroes use as the home base to strike out on their adventures. I also gave some details that I wanted, but really, like the refining process starts once that first world gets built, and we start adding details, etc. On top of it, it had a few questions for me, like how to build it, kind of what the look was, etc. But this is what I want to show you. As you can see here, it worked for one hour and twenty minutes. What's interesting here is that you know this is a subgenre of games. I guess you can say these are incredibly popular on mobile.

【译】任务和游戏机制，还有全部美术。然后我们要拿真正的实机画面，把它导进 Manus Studio，把它做成一支带音乐、带实机画面的短预告片，把预告片该有的好东西全放上。Manus 差不多就是我们的好莱坞制片厂，而我们坐在导演椅上。本期视频由 Manus 赞助，不过你们有些人知道，早在今天之前，从它第一天发布起我就一直在报道它。所以 Manus 背后的理念没有变过。他们从一开始就是最初的创新者之一。它是一个你把工作交给它的 AI 智能体。它会把所有任务从最初的想法一路做到最终成品。你描述你想要什么，它规划出全部工作，它用任何需要的工具来推进这个目标，并且在你给出反馈时能做修改。我们今天用的是 Manus 2.0。它引入了新的 AI 智能体基础设施，所以你能够协调庞大的任务、并行运行它们。举个例子。我们要做一个游戏，放在没多少年前，这得一支开发者团队干上好多个月。所以我从一个简单的想法开始。我想要一款等距视角游戏，你经营一座冒险者会来的小镇。他们呢，逛商店、买装备，然后出发去做任务。这有点像《模拟城市》（SimCity），只不过是一座中世纪小镇，各路英雄把它当作大本营，从这里出发去冒险。我也给了一些我想要的细节，但说实话，打磨过程是从第一个世界被搭建出来之后才真正开始的，然后我们开始往上面加细节等等。另外，它问了我几个问题，比如怎么搭建、大概要什么风格等等。但这是我想给你看的。正如你在这里看到的，它工作了一小时二十分钟。这里有意思的是，你知道这是一个游戏子类型。我想可以说这类游戏在手机上极其流行。

[240s - 360s]

So one thing that I really appreciated is it knew kind of where we were going with this. Like this is more or less exactly what I had in mind, and it knew the style we were trying to capture. As I'm talking, it actually popped up with this because it completed some specific task that was working on. Here specifically, I think I'm making some visual asset come to life. And in that almost hour and a half, it built out kind of your archetype classes. So we have warrior, ranger, mage, cleric, rogue. You have the XP system. You have your gear slots, and you have your enemies. The thing is, any game like this, or any other game for that matter, it starts with certain basics. If you want a racing game, you're going to need a certain basics. If you're building a game like this, you're going to need certain basics. Most of those games will have kind of a shared foundation. Games like this will have classes and some sort of an experience and progression system and gear loot. That's the whole point of the game, kind of. So all of that has been built out. All the mechanics, all the functionality doesn't mean you should just accept it as is. This is where you build on top of it. The class system exists. The heroes and progression exists. So now you just shape it to be what you want it to be. Notice here it has long term progression. So it talks about how the economy goes as the game sort of matures, and it already put the game through its paces by creating these bots that play through the game in simulated time. So these bots kind of run through the game very, very quickly. It's it's simulated, so it's playing it headless. It's not rendering everything, and it noticed certain bottlenecks or certain issues with the game, and it's able to correct it. By the way, all the different versions you're able to go back to them. So this has version control, all that stuff already built in. So I just want to make sure that people kind of appreciate this because I've been testing these AI tools for a few years now. Only recently we got to this level. Where tools like Manus, they they work like entire software development studios. They build the code, they build the graphics, the design.

【译】有一点我真的很欣赏，就是它知道我们大概要往哪走。这基本就是我脑子里的样子，它也知道我们想捕捉的风格。就在我讲话的时候，它真的弹出了这个，因为它完成了正在处理的某个具体任务。具体到这里，我想我是在让某个视觉素材活起来。在那差不多一个半小时里，它把你那些原型职业都搭了出来。所以我们有战士、游侠、法师、牧师、盗贼。有经验系统，有装备槽，还有敌人。关键是，任何像这样的游戏，或者说任何别的游戏，都要从某些基础开始。你想要赛车游戏，你就需要某些基础。你在做这样一款游戏，你就需要某些基础。大多数这类游戏都有某种共通的基础。像这样的游戏会有职业、某种经验与进阶系统、装备掉落。某种程度上这就是游戏的意义所在。所以这些全都已经搭好了。所有的机制、所有的功能，但这并不意味着你就该原样接受。这正是你要在上面继续搭建的地方。职业系统有了，英雄和进阶有了，所以现在你只要把它塑造成你想要的样子。注意这里它有长期进阶。所以它讲了随着游戏逐渐成熟经济会怎么演变，而且它已经通过创建那些在模拟时间里把游戏玩一遍的 bot，让游戏经过了考验。这些 bot 非常非常快地把游戏跑了一遍。这是模拟的，所以它是无头运行的，不渲染所有东西，然后它注意到了游戏里某些瓶颈或某些问题，并且能够修正。顺便说一句，所有不同的版本你都能回退过去。所以这里有版本控制，这些东西都已经内置了。我只是想确保大家真的领会这一点，因为我测试这些 AI 工具已经有几年了。直到最近我们才达到这个水平。像 Manus 这样的工具，它们运作起来就像整间软件开发工作室。它们写代码、做美术、做设计。

[360s - 480s]

They run simulations to test the economy to make sure that everything works. They find the various bugs that occur and fix them. One interesting thing that I noticed is that you couldn't rotate the buildings. So I just asked how to rotate the buildings, but I quickly realized that you you don't need to because it automatically builds out all the pathing and stuff for you. That's already built in. But it did went ahead and just implemented that ability because it's it's still a useful ability just for aesthetics. Eliminated all the problems with creating that. The point is is that with one prompt, basically we've produced an entire fully playable game. If if we didn't care, we can just go ship it. Now obviously that's not the point of this, but it's important to understand that your role now becomes strictly creative. You just steer the game forward. All the hard, difficult, face-numbing stuff that nobody likes doing that's taken off your plate. Next step, I asked it to create a a package for me that I'm able to take it to Manus Studio. I'm able to take it to Manus Studio. We'll we'll see what that looks like in just a second and use that to create a beautiful video, a trailer for the game. And it did all it. So here's everything that you need to know about the game, the different locations, quests, visual styles. It has the logo reference and a entire kit of assets that might be needed to make it look like the game. The palette, primary colors, backgrounds, etc. And next we go to Manus's Alchemy. Alchemy is their tool for kind of creating that first cut, that first version of whatever video you're trying to make. If you have some ideas, some look you're going for, this kind of gives it that director's eye and taste for putting it all together. One cool thing is that with Manus with this desktop application, the threads can see the other threads that we have. So these two threads, remember, because this is a brand new account that I've started. So in one I'm creating the game and the other I'm creating video. So here I just told it go in the other thread and pull whatever you need to get started. Specifically this brief and everything else that it needs to make.

【译】它们运行模拟来测试经济系统，确保一切正常运转。它们找出出现的各种 bug 并修掉。我注意到一个有意思的事：建筑不能旋转。所以我就问怎么旋转建筑，但我很快意识到你其实不需要，因为它会自动把所有路径规划之类的东西都铺好。这已经内置了。不过它还是直接把那个功能实现了，因为这仍然是个有用的功能，光是为了美观也值。把做这个功能会遇到的所有问题都解决了。重点是，基本上就用一条提示词，我们就做出了一个完整的、完全可玩的游戏。如果我们不在乎的话，直接就能发出去。当然显然这不是这期的重点，但很重要的一点是，你的角色现在变成了纯粹的创意。你只是引导游戏往前走。所有那些艰难的、困难的、让人面目麻木的、没人喜欢干的活，都从你的盘子里撤掉了。下一步，我让它给我打一个包，好让我能拿去 Manus Studio。我能把它带进 Manus Studio。我们一会儿就看看那是什么样子，然后用它来做一支漂亮的视频，一支游戏预告片。它全做完了。这里是关于这款游戏你需要知道的一切：不同的地点、任务、视觉风格。里面有 logo 参考，还有一整套可能用得上的素材套件，用来让它看起来像这款游戏。色板、主色、背景等等。接下来我们进入 Manus 的 Alchemy。Alchemy 是他们用来做那种第一剪的工具，就是你想做的任何视频的第一个版本。如果你有一些想法、某种想要的观感，这东西就等于给了它那种导演的眼光和品味，把一切组合到一起。很酷的一点是，在 Manus 里，在这个桌面应用里，各线程能看到我们其他的线程。所以这两个线程，记住，因为这是我开的全新账号。一个里面我在做游戏，另一个里面我在做视频。所以这里我只是告诉它，去另一个线程里把启动所需的东西都拉过来。具体来说就是这份制作简报，以及它需要做的其他一切。

[480s - 600s]

That gameplay video. So notice how automated everything is. I'm not doing too much here. I'm popping in to drop off a prompt here or there, and then I can go off and make a sandwich. Now what I find is if you really care about something down the road, as you start kind of polishing the final pieces, there's a lot more back and forth. But if you're doing that, you're probably just really enjoy doing that. So that's not a problem. The goal is to get all the boring work out of the way as fast as possible. So it looks at the entire brief, all of the graphical assets that that color palettes that that they've provided for us, and it goes to work. It creates music. It goes ahead and pulls whatever tools it needs to create everything that it needs. You don't really need to go too deep into it. The point I'm trying to make is with this Manus 2.0 with their agent infrastructure, whatever you tell it to, it then creates this army of agents that go to work and they get whatever tools they need to build the thing that you want them to build. You see your prompt and then the finished result. But there's a lot that goes into it. So it's been working on it for about 45 minutes. So here's a quick preview what that looks like. Keep in mind I specifically told it that I'm going to be providing the gameplay footage. The reason that's important is because parts of the video look like this. It says this is where you put in your gameplay footage. The rest of it is a fully built out animation, kind of the ones that you see for those mobile games that show kind of like the main features of your game. They try to get the players interested. They try to show them the things that might get them to click buy or download. So next step is getting the visual footage from actual gameplay. Here's the thing. I might not want to sit here for an hour playing through the game to get to some of the more exciting parts. So I tell Manus to just hey, let's figure out a way where we can just jump in to the end game with geared heroes to get that gameplay footage. It knows exactly what it's needed. It's like okay, I got a boss showcase mode that drops you straight into any boss battle max level.

【译】来做那个实机视频。所以注意这一切有多自动化。我在这里没做太多。我时不时进来丢一条提示词，然后就可以走开去做个三明治。我发现的是，如果你真的在乎某个东西，到了后期，当你开始打磨最后的那些部分时，来回会多很多。但如果你在做那个，你多半本来就是真的很享受做那个。所以那不是问题。目标是把所有无聊的工作尽快清掉。所以它看了整份制作简报、我们提供的所有图形素材、那些色板，然后就开始干活。它创作音乐。它直接去拉取它需要的任何工具来做出它需要的一切。你不需要真的深究太多。我想说的是，有了这个 Manus 2.0，有了他们的智能体基础设施，不管你告诉它什么，它接着就会创建这支智能体大军去干活，它们拿到需要的任何工具来建出你想让它们建的东西。你看到的是你的提示词，然后是成品。但中间有大量工作。所以它已经做了大约 45 分钟了。来快速预览一下它长什么样。记住我特意告诉过它，实机画面会由我来提供。这点之所以重要，是因为视频的一部分看起来是这样的。上面写着「这里放你的实机画面」。其余部分是完整做好的动画，有点像你看到的那种手游宣传动画，展示你游戏的主要特色。它们想办法让玩家感兴趣，想办法给他们看那些可能让他们点购买或下载的东西。所以下一步是从实际游玩中获取视觉素材。问题是，我可能不想在这里坐上一个小时把游戏玩到某些更精彩的部分。所以我告诉 Manus，喂，我们想个办法，直接带着装备好的英雄跳进末局，去拿到那段实机画面。它完全清楚需要什么。它就像说，好，我有个 Boss 展示模式，能让你直接以最高等级进入任意一场 Boss 战。

[600s - 720s]

Fully geared team. I mean, for a lot of these progression games, this is kind of the point. This is where you're trying to get to. Get the best heroes, best gear, and start raiding the end game bosses. So here's that. We have the various different bosses and locations. Here's the end boss. We have one kind of an easy setting where you're overpowered, and one where, well, it's going to be a close fight. So here's that. It's multiple waves of enemies as we work closer and closer to the final boss. This would make for great footage to go into our trailer to get people interested. Here's that kind of final battle with the dragon on top of Mount Whatever we named it. And we have a number of developer tools that we can kind of look through to test the game and make sure everything's looking good. But the point is, we're able to get the footage that we need for the trailer. Now that first trailer, that's going to be more like those mobile games. It also might make sense to make something a little bit more animated. We'll try that with this. So here we're using Alchemy. Alchemy is available in Manus 2.0 and Manus 2.0 Max. We probably need something 30 seconds maximum. We don't need anything too too crazy. And from my experiments with Alchemy, it's it's pretty good. So putting stuff on auto, it tends to work pretty well. By the way, there is a built-in video editor, so you're able to kind of hand off top-level work from the beginning and then get a little bit more granular down the road or whatever you prefer. The editor also supports transcript-based editing, which is a huge deal. Once that started coming out, I've never looked back. If you're not familiar with it, instead of like making little cuts on the actual timeline of the video, you just see the transcript of actually what is being said, and you're able to edit it there. They have a number of different video models. Right now is a very kind of interesting time because Seedance 2.5 Pro just is amazing. If a tool is capable of getting access to it, that tends to just kind of beat out anything else. So we're.

【译】满装备的队伍。我是说，对于很多这类进阶游戏来说，这某种程度上就是意义所在。这就是你想抵达的地方。拿到最好的英雄、最好的装备，然后开始攻打末局 Boss。来看看。我们有各种不同的 Boss 和地点。这是终局 Boss。我们有一种简单模式，你会碾压全场，另一种呢，则会是一场势均力敌的战斗。来看这个。是一波又一波的敌人，我们一步步逼近最终 Boss。这会成为很棒的素材，放进我们的预告片里让人们感兴趣。这就是那场最终决战，对手是我们随手命名为「随便什么山」（Mount Whatever）的山顶上那条龙。我们还有不少开发者工具可以翻一翻，用来测试游戏、确保一切看起来都不错。但重点是，我们拿到了预告片需要的素材。那第一支预告片会更像那些手游的风格。做一支动画感稍微强一点的东西也许也说得通。我们用这个试试。所以这里我们用的是 Alchemy。Alchemy 在 Manus 2.0 和 Manus 2.0 Max 里都能用。我们大概需要最多 30 秒的东西。我们不需要太疯狂的玩意儿。从我对 Alchemy 的实验来看，它相当不错。所以把东西设成自动，效果一般都挺好。顺便说一句，有一个内置视频编辑器，所以你可以一开始就把顶层工作交出去，之后想更细粒度一点也可以，随你喜欢。编辑器还支持基于转写的编辑，这是件大事。自从这东西出来以后，我再也没回头过。如果你不熟悉它，它不是让你在视频的实际时间线上做一个个小剪切，而是你直接看到实际所说内容的转写，然后在那里编辑。他们有若干不同的视频模型。现在是个非常有意思的时间点，因为 Seedance 2.5 Pro 实在是太惊人了。如果一个工具能接入它，那基本上就能压过其他一切。所以我们……

[720s - 840s]

We're going to try it with these settings, but really fast. Let's take a look at a town and what's happening. Here's kind of one of the main ways to progress in the game. You have your quest board. You assemble the squad. You pick whichever heroes you want, and you click depart. At this point, they go out on this quest. It takes a certain amount of time. You're able to send them to auto repeat. So this is kind of like one of those auto battlers. This is almost a kind of incremental and idle game built in. By the way, if you're not familiar with this, I'm not sure if this is still happening or or this was kind of a wave that's died down a little bit. But as these phones, smartphones got more popular and better, there was a rise of these games and just different takes on these games. Some of the top ones, the ones that really everybody kind of knew and played, a few of them got to over a billion a year in in revenue. So games that are not that dissimilar to this one were pulling in three million per day. So these kind of town management and fighting games, like one of them was doing three million a day. Now this is not to say that if you build something like this, that's going to be the numbers that you get to. That's not at all what I'm saying. What I'm saying is if you have an idea, if you have a passion for something, a few years ago, going from just having an idea to kind of that version 1.0, it required either either a lot of money or a lot of technical knowledge or or a team or more likely all of those things. Now all those barriers are removed. You can have version 1.0 within 24 hours of getting the idea. Now once you launch it, that's just step one because then you have to refine it and improve it and listen to player feedback. So there's still a lot of work to do. But again, for me, when I was a kid, this was the dream. This is what I would have loved to do, and I don't mean go work for a game studio and sit with the other game developers in a room and have to share my ideas. I just wanted to create stuff and just.

【译】我们打算用这些设置来试一下，但很快过一遍。来看看一座小镇，看看正在发生什么。这是游戏里主要的进阶方式之一。你有任务板。你组建小队。你挑任意想要的英雄，然后点「出发」。到这一步，他们就出发去做这个任务。这需要一定的时间。你可以让他们自动重复。所以这有点像那种自动战斗游戏。这几乎内置了一种增量和放置类游戏。顺便说一句，如果你不熟悉这个，我不确定这种情况是否还在发生，还是说这只是已经稍微退潮的一波热潮。但随着这些手机、智能手机越来越流行、越来越好，这类游戏兴起了一波，还出现了各种不同的版本。有些顶尖的、真的人人都知道都玩过的，其中几款年收入超过了 10 亿。所以和这个差不太多游戏，每天能赚 300 万。所以这种城镇管理加战斗类的游戏，其中一款每天做到 300 万。这并不是说如果你做了个这样的东西，你就能达到那些数字。我完全不是这个意思。我想说的是，如果你有一个想法，你对某件事有热情，几年前，从只有一个想法到做出那种 1.0 版本，你要么需要很多钱，要么需要很多技术知识，要么需要一个团队，或者更可能的是全都需要。现在所有这些障碍都被移除了。你可以在有了想法之后的 24 小时内就拿到 1.0 版本。当然一旦你发布它，那只是第一步，因为接着你得打磨它、改进它、听玩家反馈。所以还是有很多工作要做。但再说一次，对我来说，我小时候，这就是梦想。这就是我当时会热爱去做的事，我不是说去游戏工作室上班、和其他游戏开发者坐在一个房间里、不得不分享我的想法。我只是想创造东西，然后就这样……

[840s - 960s]

Put it out there and just kind of drive the development of it. I didn't necessarily want to sit there and draw every picture and code up every mechanic. I just kind of wanted that creative freedom to create. I wanted this to exist. Really, really bad. At time, nothing like this existed. You needed to put in ten thousand hours to learn the skill. In even then, you couldn't do it by yourself. You still needed to be with a bunch of other people, and you probably needed to work for someone that had the money to get all those people in a building and make them work together towards some outcome. But now we have this literally what my dream used to be. I've sort of manifested it into life. You're welcome. And so here is the Seedance video that we made. Notice that it begins by building out everything scene by scene using static images, making sure that we capture kind of the feel of the game, the style of it. Notice across all these shots and the other video, like the the color palette stays the same exactly as it was described in that brief that Manus produced. If you've tried doing something like this in the past and it was extremely frustrating because all the different pieces seem like they all come from you know either completely different themes or different like color palettes, they don't seem like they work together. You know how difficult it is to capture that consistent look across the entire project. Notice how easy it was here from the build out of the game, the code to this Seedance video to that first trailer that we made. You know it's all the same game, and there's no confusion. If you're trying to kind of get a brand thing going, capture certain look, this that look will be persistent across all these variations. So next it breaks down the clip by clip how it did it. It generates these videos, so they're just videos with no words, no logos, nothing. So just to kind of give you an idea, this is what it looks like, and then I'll show you the final version that had the full editor go through it, add everything, and make it nice and polished.

【译】把它放出去，就这样推动它的开发。我不一定是想坐在那里画出每一张图、把每个机制都写成代码。我只是想要那种创造的自由。我希望这东西存在。非常、非常想。在那时，没有任何这样的东西存在。你得投入一万小时去学这门手艺。即便那样，你也没法独自做到。你仍然需要和一堆其他人在一起，而且你很可能需要为一个有钱把这些人凑到一栋楼里、让他们朝某个成果一起干活的人打工。但现在我们有了这个，真的就是我曾经的梦想。我算是把它显化成了现实。不客气。这就是我们做的 Seedance 视频。注意它是从用静态图片一个场景一个场景地把所有东西搭出来开始的，确保我们捕捉到游戏的感觉、它的风格。注意在所有这些镜头和另一支视频里，色板都保持一致，和 Manus 产出的那份制作简报里描述的一模一样。如果你过去试过做这样的事，觉得极其挫败，因为所有不同的片段看起来好像要么来自完全不同的主题，要么是不同的色板，它们看起来就是不像能凑到一起。你知道在整个项目里捕捉那种一致的观感有多难。注意在这里这有多容易，从游戏的搭建、代码，到这支 Seedance 视频，再到我们做的那第一支预告片。你知道这全是同一款游戏，毫无混乱。如果你想打造一个品牌感、捕捉某种观感，那种观感会在所有这些变体中持续保持。接下来它逐个片段地拆解它是怎么做的。它生成这些视频，所以它们就是没有任何文字、没有 logo、什么都没有的纯视频。让你大概有个概念，这是它本来的样子，然后我会给你看经过完整编辑器处理、加上了所有东西、变得漂亮又精致的最终版。

[960s - 1080s]

And finished. By the way, with one click, you can turn this into a reusable skill. If you're doing this a lot, or even a few times, this is a good idea. You want to get social media captions to take this clip and promote it on social media. Here it is. You want to turn it into a vertical version. It's right there. This is your software development department, the movie department, the marketing department. It's all of the departments working for you. It's all the departments in one. And here's what the final version looks like. All right, and then I just did a little screen recording, just maybe 10 to 20 seconds of gameplay. Just literally something like this, no sound. Just you know, let's say 15 seconds of me recording the screen while the game was playing. Notice it's completely unedited, uncut. I didn't do anything to it. And the same thing with this other clip. I'm just clicking on some things around in the game, not too much. I'm not zooming in or out or panning or anything. Just 20 seconds of gameplay. All right, let's watch the finished trailer.

【译】完成了。顺便说一句，一键就能把这个变成一个可复用 skill（技能包）。如果你经常做这个，哪怕做个几次，这都是个好主意。你想要社媒文案，拿这个片段去社交媒体上推广。来了。你想把它转成竖版。就在那儿。这是你的软件开发部门、电影部门、市场部门。所有部门都在为你干活。所有部门合为一体。这是最终版的样子。好，然后我就做了一点屏幕录制，大概 10 到 20 秒的游戏画面。就是像这样的东西，没有声音。比如说我录了 15 秒游戏运行时的屏幕。注意它完全没有剪辑、没有剪切。我没对它做任何处理。另一个片段也是一样。我只是在游戏里点这点点那，没干太多。我没有放大缩小，也没有平移，什么都没有。就是 20 秒的游戏画面。好，我们来看完成的预告片。

[1080s - 1200s]

That's the entire project from idea to launch the game, the gameplay footage, and the trailer built around it. The creative direction runs through the whole process, from the way that the game plays to the moment that we choose to be the very first scene of the trailer. You can keep shaping this world and this work as you go with the project and all of the editing tools together in Studio. Now, from here on out, there's a lot of little refinement that you still have to do. I'm not going to do it here on video because I think a lot of people would get bored. You've probably seen this, right? This is a boss, right? He's being pulled along by the employees. This is a leader. He's ahead of the pack, pulling the whole thing along with his workers, his team, and here's the lonely introvert pulling the cart all by him or herself. I don't know about you, but most of my life, I thought this was how the world worked. You either had to be the boss, the leader, or one of the people in the pack. You couldn't just create. You couldn't just follow whatever vision you have and just do that without the need to convince anybody else to believe in it. But there's one more picture below, introvert. If you haven't seen this before, let me know. I wonder what your reaction will be. Next picture is this introvert with AI, or actually, here's here's a better one. Wearing a gentle now, and that's the point of tools like Manus. Because keep in mind, they were one of the first ones in that kind of agentic space. And by the way, this isn't about being introverted or extroverted. This is about how much can you do by yourself. If you have some grand vision, grand idea, are you stuck unless you have a team and capital and resources and knowledge and expertise? Or can you build the first version of your vision? You know, with a few hours of work. I don't even know if I would call this work because I just prompt it and I can go about my business.

【译】这就是整个项目，从一个想法到把游戏发布出去，包括实机画面，以及围绕它做的预告片。创意方向贯穿了整个流程，从游戏的玩法，一直到我们选来作为预告片第一个镜头的那一刻。随着项目推进，你可以在 Studio 里连同所有的编辑工具一起，继续塑造这个世界和这份作品。接下来，还有很多小的打磨你仍然得做。我不会在这里在视频里做，因为我觉得很多人会看腻。你大概见过这个图，对吧？这是老板，对吧？他被员工们拉着走。这是领导者。他走在队伍前面，带着他的工人、他的团队一起拉着整个东西往前，而这里是孤独的内向者独自拉着车。我不知道你怎么样，但我大半辈子都以为世界就是这样运作的。你要么得当老板、当领导者，要么当队伍里的一员。你不能只是创造。你不能只是追随你拥有的任何愿景、直接去做，而不需要说服任何其他人相信它。但下面还有一张图，内向者。如果你以前没见过这个，告诉我。我很好奇你会是什么反应。下一张图是这个内向者配上 AI，或者其实，还有一张更好的。「Wearing a gentle now」（转写如此，疑似），而这就是 Manus 这类工具的意义所在。因为记住，他们是最早进入那种智能体领域的之一。顺便说一句，这不是关于内向还是外向。这是关于你独自一人能做到多少。如果你有某个宏大的愿景、宏大的想法，你是不是除非有团队、有资本、有资源、有知识、有专业能力，否则就卡住了？还是说你能不能做出你愿景的第一个版本？你知道的，花几个小时的工作。我甚至不知道我会不会把这叫做工作，因为我只是给它提示词，然后我就可以去忙我自己的事。

[1200s - 1298s]

Back an hour or two later and follow up. If you didn't realize, I made about maybe five or six prompts total, and at the end, I have a fully playable game, different versions of that trailer, and in minutes I can have, if I wanted to, a website with search engine optimization, promoting the game, automations, plugin, email list, you name it. There was never a better time in history to create. Use my link in the description to get 1,000 free credits. By the way, I don't get paid a commission if you sign up. I don't get these credits, so it's completely up to you. But if you decide to try it out, pick something that you actually really want to make. Don't make spreadsheets unless you love spreadsheets. So pick something that you have a passion for. Then describe the thing that you're trying to create. Then work through it from that first idea to the final fully polished, fully fleshed out version. These are the skills of the future. This is how you build things now. So I hope that was interesting. Let me know down in the comments what you thought about this whole thing. If you want me to build out something specific in one of the future videos, let me know down below. I know a lot of you are interested in doing something related to games, so I do that often. But if there's something else that you want to see, let me know. Check out my link in the description and pinned comment to try out Manus. Oh, and if you actually want to play the game we just built, I've got the playable link right down in the description and pinned comment too. Jump in, build your town, take on the bosses, and let me know what you think. And if you made it this far, thank you so much for watching. I will see you in the next one.

【译】过一两个小时再回来跟进。如果你没注意到，我总共大概就发了五六条提示词，而最后，我有了一个完全可玩的游戏、那支预告片的不同版本，而且只要我愿意，几分钟内我还能有一个带搜索引擎优化的网站来推广游戏、自动化、插件、邮件列表，你能想到的都有。历史上从来没有比现在更好的创造时代。用我在简介里的链接领取 1,000 免费积分。顺便说一句，你注册的话我拿不到佣金。这些积分我也拿不到，所以完全由你决定。但如果你决定试一试，挑一个你真正想做的东西。别做电子表格，除非你热爱电子表格。所以挑一个你有热情的东西。然后描述你想创造的东西。然后从那个最初的想法一路做到最终完全打磨好、完全充实成形的版本。这些是未来的技能。这就是你现在造东西的方式。希望这期内容有意思。在评论区告诉我你对这整件事的看法。如果你想让我在以后某期视频里做点具体的东西，在下面告诉我。我知道你们很多人都对做游戏相关的东西感兴趣，所以我经常做这个。但如果你还想看别的什么，告诉我。去看看我简介和置顶评论里的链接来试用 Manus。哦，如果你真想玩我们刚做的这个游戏，可玩链接就在简介和置顶评论里。跳进去，建起你的小镇，去挑战那些 Boss，然后告诉我你觉得怎么样。如果你看到了这里，非常感谢观看。我们下期见。
