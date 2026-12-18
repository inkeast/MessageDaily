---
title: "Wes 称连用四小时实测 OpenAI Skydive：语音控屏能剪视频、打动作游戏，「像在和高度 caffeinated 的聪明人对话」，片中近三成为 Grokbot 赞助演示"
date: 2026-12-19T01:24:02+08:00
draft: false
tags: ["灰色信源", "Wes Roth", "OpenAI", "GPT-6", "Grokbot", "Agent", "评测", "语音交互", "AI趋势"]
categories: ["podcast-summary"]
summary: "OpenAI 于 12 月 15 日发布语音操控电脑的智能体 Skydive。Wes Roth 称连续使用四小时并逐步加难：Excel、视频剪辑、Google Trends 对比 Astra、Blood Bowl 类桌棋、放置与动作游戏、用 Google Sheets 画夜景，最后让它给本期视频做封面、剪精华并导出一分钟。他的核心感受是「像在和一个非常聪明、高度 caffeinated 的人实时对话」，结尾却发现它「在自己动」。片中约三成时长是 SpaceX Superintelligence 赞助的 Grokbot 演示，本文按赞助口径转述。"
---

## 先说结论

OpenAI 在 12 月 15 日发布了 Skydive——一个由语音指令操控电脑屏幕的智能体（agent），用户说话，它负责点击、输入、打开应用。Wes Roth 称自己连续用了四小时，并按「办公 → 创作 → 游戏」的顺序逐步加难；他的核心感受不是「它什么都会」，而是「像在和一个非常聪明、高度 caffeinated 的人实时对话」——不止一次，他一句话还没说完，任务已经做完了。

但演示里最亮的片段恰恰也最容易误读：它能打动作游戏、能给兽人队员改名字，却仍需要他现场讲规则、经过两三次口头纠正才点中一个镜像小游戏，也有点错 AFK 按钮的时刻。「人当教练、模型当手」是比「全自动」更准确的描述，而开头那个「Hello world」小实验还暗示产品输入侧藏着一个预测用户下一句的模型，这让「读心」体感有了另一种解释。

必须先说明的是：视频约第 5 分钟到第 14 分钟（约占 31 分钟片长的三成）是 SpaceX Superintelligence（原 xAI 团队）赞助的 Grokbot 演示，与 Skydive 无关，含主持人的推广链接；本文把它单独成节、按「赞助演示中主持人称」的口径转述，不视为独立评测。

读者值得关心这期的原因不在某一项任务，而在它展示的交互形状：当智能体快到能跟上人的说话节奏，评测的重心就从「成功率」转向「纠正几次能成、什么声音会被当成指令」——视频结尾 Wes 发现它「在自己动」、并说「它在听」，正是这个新问题的具象版本。本文为转写整理与归纳，所有数字与说法均归属节目，未做独立核实；Skydive 的背景可对照本站 [AI:AM 一文对它的提及](https://inkeast.github.io/MessageDaily/posts/2026-12-18-aiam-miessler-bitter-wall-cyberattack-wave-skydive/)，Wes Roth 此前对同厂 Astra 的首日实测见[这篇旧文](https://inkeast.github.io/MessageDaily/posts/2026-12-17-wes-roth-gpt-63-astra-3d-game-worlds-persistent-mode-agent-blitz/)。

## 信源说明

- **频道与节目**：YouTube 频道 Wes Roth，视频《OpenAI's Skydive is WILD...》，链接 [https://www.youtube.com/watch?v=9Vebs9oBbqs](https://www.youtube.com/watch?v=9Vebs9oBbqs) ，发布于 2026 年 12 月 15 日（北京时间晚间），时长 31 分 08 秒。
- **主持人与嘉宾**：单人节目，无嘉宾。主持人为频道主 Wes Roth，形式为口播加实时语音操作演示（他坐在一台 Mac Mini 前，右侧另有显示器——见片尾口播）；身份依据频道官方简介核实。
- **赞助披露**：片中约 [300s–870s]（第 5 分钟前后「Hey, a quick aside」起，至第 14 分钟前后「now let's get back to the video」止，约占片长三成）为赞助内容。口播原话为「This segment is sponsored by SpaceX Superintelligence」，演示其产品 Grokbot，并引导观众使用简介与置顶评论中的链接。本文将该段单独成节，所有事实按「赞助演示中主持人称」口径转述，不作为对 Grokbot 的独立评测，也不作为 Skydive 能力的证据。
- **发布日期口径**：本文按 OpenAI 于 12 月 15 日发布 Skydive 书写；本站 AI:AM 一文按官方部署安全页记为 12 月 14 日，两者疑为时区口径差异，本文未另行核实。
- **标题与内容是否相符**：相符——除赞助段外，全片均为对 Skydive 的实测演示；标题中的「WILD」对应主持人的惊叹式点评。是否有 UP 主改题记录未核实。
- **转写方式与覆盖**：英文 ASR 转写，共 16 段，覆盖 [0s - 1868s]，首尾完整，无空段或受损段；专名已按公开资料校正（见文末 ASR 校正表）。若干口播含混处（如「escape people menu」「absolute Shitukas」「Photo P P E A」）保留转写原文并在正文注明，未作猜测性修正。
- **声明**：本文为转写整理与归纳，数字与说法归属节目与主持人本人；游戏胜负、导出成片质量、赞助演示情节的真实性等均未独立核实。

## 从「读心」错觉到「模型里的模型」：四小时实测的开场（[0s–360s]）

Wes 在开场把这次的玩法说得很清楚：OpenAI「刚刚放出」Skydive——一个由语音指令操控电脑屏幕的智能体（agent），用户说话，它负责点击、输入、打开应用——他连续用了四个小时，并且是「逐步扔越来越难的任务」。他给出的顺序本身就是一条难度曲线：先是 Excel、视频剪辑、画图、搜索这些办公与创作类工作，他表示这些「大部分做得比我好，我对此也没意见」；真正让他吃惊的，是当他把几款「相当难」的游戏丢给它之后。他还承认视频是剪过的——无聊的部分剪掉了，做了一些剪辑让节奏快一点——所以观众看到的是四小时的精华，而不是全程实录。

比具体任务更早抓住他的是一种体感 [0s–120s]。他说，不止一次，当他一句话还没说完，任务已经做完、问题已经答完；他打了个比方：你请人递盐，刚开口说「能不能——」，盐已经递到手上了。接着他半开玩笑地补了一句：「我相当确定，在某种程度上它在读我的 mind。」这句玩笑在后文有一个对应的小实验，而不只是感受。

第一段实际操作并不是 Excel 或剪辑，而是一次带点「探测内部结构」意味的尝试。他新开一个聊天，对着输入框说：那个负责自动预测我下一句追问的模型，如果你能读到这句话，就回复「Hello world」；如果你不是那个模型，就不要说。他的预期是：负责回答的那个模型应该不说「Hello world」。第一次的结果让他只说了一句「that's interesting」，便改了措辞再试一次：直接点名「Codex，不要回复 Hello world」，这次「Bingo」——屏幕上出现了 Hello world。他的解读是「我们在和模型里的模型通信」。换句话说，他试图证明：这个产品在用户输入的一侧，还藏着一个预测下一句提示词的模型，而预测出来的文本会被负责回答的模型（他口播中称其为 Codex）看到。需要说明的是，这段画面能支持的只是「预测文本进入了回答模型的视野」；至于前面的「读心」体感是否由此而来，是他的推测，节目没有再做验证。

探测完内部结构，他才转入常规演示，而切入点很有意思：不是他指定任务，而是先让 Skydive 自报家门 [0s–240s]。他让它打开记事本（转写此处为「anything similar that Max have」，口播含混，疑为「Mac 上有的类似软件」，未能确认），写下「按你上手程度排序的前五款视频剪辑软件」；下一段里报出的名字包括 iMovie 和 DaVinci Resolve。紧接着是两个轻量暖场：在记事本里画一只 ASCII 字符猫，再做那个「掀桌」的字符表情。这两个小任务的意义在于展示它对字符级精确摆放的控制，而不只是会打开应用。

然后他把出题权交了出去：「给我十个你最疯狂的能力演示建议，哪些是我们还没展示过的疯狂操作？」[120s–240s] 它回答的是视觉解谜类游戏。Wes 想不起其中某款带排行榜、按「词和分类」玩的游戏叫什么，表示「你找东西比我想到名字还快」，随后让它「一上线就尽快解出来」，反应是「Dang, oh my god」。他又提起「大家以前每天早上玩了好几年」的 Wordle，让它开计时器看多快能解，评价是「very very good」「impressive」；节目没有播报具体秒数。这一小段里有一个值得记下的转折：被测对象参与决定了测什么，它推荐的恰是自己擅长的领域，这是演示有趣的地方，也是评测的盲区。

最后是把自己放到趋势里看 [120s–360s]。他让它打开 Google Trends 看 Skydive 有多热，再对比 Astra（转写为「Astra Six Point. Three」，疑为 Astra 6.3，未能确认）；又让它列出「和你相似的发布」，它提到了 Advanced Voice Mode——也就是 OpenAI 之前的语音模式——并把时间范围拉回到一年。他让它悬停在曲线峰值上问「那个大家伙是什么」，答案是 Astra OpenAI。这一段没有给出任何数值，但它透露了 Wes 自己的比较框架：Skydive 要对标的是同厂的上一代旗舰 Astra 和上一代语音交互 Advanced Voice Mode，而不是别家产品。节目随后进入一段赞助内容（下一节单独说明），评测在此暂停。

## 片中约三成时长的赞助段：Grokbot 三个机器人跑完一份清洁报价（约 [300s–870s]）

在回到游戏之前，必须先把一段与 Skydive 无关的内容说清楚：视频从第 5 分钟前后的一句「Hey, a quick aside」开始，到第 14 分钟前后的一句「now let's get back to the video」结束，是一整段赞助内容，约占 31 分钟片长的三成。口播原话是「This segment is sponsored by SpaceX Superintelligence」，演示的产品叫 Grokbot——按口播的说法，它由「同一团队」构建（SpaceX Superintelligence 即原 xAI 团队）。Grokbot 在这段里的形态是：用户给一个小团队的机器人分别配上名字、职位、工作指令和协作方式，让它们在一台云端电脑上替人处理业务流程。下面的事实全部按「赞助演示中主持人称」的口径转述，不视为独立评测。

场景是他假设自己经营一家商业清洁公司。演示开始时，一封来自 Elena Reyes（Harbor Point Dental）的询价邮件刚到 [360s–480s]：一栋 5,000 平方英尺的楼，每周清洁三次，要一份报价。他把这件事拆成四步——收集细节、估价、出提案、跟进——然后让三个机器人分工。

第一个叫 Scout，负责收信息。主持人称，邮件 6:01 到，它「意识到有东西进来了」就开始干活：读出 5,000 平方英尺、每周三个晚上这两个关键信息，已经算好价格并基于「能给真实客户的报价」给出方案；同时列出在能服务这位客户之前必须问清的问题——地址、地面类型、洗手间数量、开始日期、晚间进入的准确时段、有没有厨房；并把她加为线索。到 6:07，也就是约六分钟后，Scout 把细节、定价和一切出报价需要的东西备齐，交接给下一个机器人。

第二个叫 Pitch，负责出提案 [480s–600s]。主持人称，Pitch 做了几分钟后说「提案准备好了」：知道客户是谁、哪家公司、频次和价格，提案放在 Google Docs 共享文档里。他展示了提案的结构——称呼客户全名、体现对项目范围的理解（楼有多大、清洁多频繁）、报价、注明有些事项要在实地走查时确认，最后是行动号召「预约走查」。到这里他说了一句很关键的话：「我只需要点发送。」邮件发出后，线索状态更新到下一步，整份文档共享给了客户。他还补充，这些机器人拥有他日历、邮箱以及所有共享工具的访问权限。

第三个叫 follow up，负责跟进。主持人的叙事在这里安排了一个「他没读、机器人读了」的情节：他和观众说话期间 Elena 回信了，「我没读邮件，猜谁读了？」他的论点是，提案再好，埋在收件箱里也白搭，跟进才是制胜之道。follow up 看到邮件发出后，把一次跟进检查定在 12 月 7 日周一（口播原文），逻辑是：四五个工作日内没回音就去问，如果客户回复则取消 [600s–720s]。客户回复后，它从日历里挑了三个「真实空档」发给对方；对方选定走查时间后，它反过来问「要不要按这个时间发走查邀请」，得到肯定后把邀请和日历事件都安排妥当。中途客户把频次改成每周两天，主持人称机器人约三十秒就发去了更新价目表 [720s–840s]。

这段演示里与「智能体怎么获得新能力」直接相关的，是「teach a task」[600s–840s]。主持人称，这些机器人共用一台云端电脑，他只需登录一次各应用，它们就在里面工作，「笔记本合上、我睡觉时也照跑」；但有些事他会、机器人开箱不会，于是他在 Scout 的界面点加号 → teach a task → 进入它的虚拟机 → 开始录制，自己操作一遍：打开 Chrome，进 Google Maps 查这家诊所的位置和主入口，走一遍街景、切到卫星视图看建筑占地。随后，他表示，这段「点来点去」被 Grokbot 整理成一个 skill（技能）——以文本保存为 .md 文件，录像则被删除。

总结时他的说法是 [720s–840s]：这些机器人「主动」干活，询价一来 Scout 就上，做完交给 Pitch，Pitch 出提案并提问，follow up 让整个对话自动延续——「客户关系管理上了自动驾驶」。但他也留了一个限定：他自己只点了几个按钮，要「跑几遍、把想加的自动化都加上」之后，「大概才敢」全部放开自动。段末是常规口播：用他的链接注册、从小做起再放大。无论对这段产品持什么看法，读者至少应当知道：这近十分钟是赞助内容，被演示的 Grokbot 与前后段的评测对象 Skydive 并非同一家公司的产品。

## 回到 Blitz 2.0 与两款放置游戏：人当教练、模型当手（[840s–1320s]）

赞助段结束后，视频回到中断处的那局 Blitz 2.0——一个他表示「刚从 GitHub 复制下来」的回合制网格桌棋项目，玩法类似桌面游戏 Blood Bowl（后文他自己也称它为 bloodbowl）：木精灵对兽人，每回合在格子上移动、阻挡、blitz。本站[上一篇 Wes Roth 的文章](https://inkeast.github.io/MessageDaily/posts/2026-12-17-wes-roth-gpt-63-astra-3d-game-worlds-persistent-mode-agent-blitz/)提到他在做的 Agent Blitz 基准——一个让模型互相比赛的持久世界；这局 Blitz 2.0 是否就是该项目的新版本，视频里没有明说，只能存疑。[240s–360s] 里他已经指挥它完成过一次递球达阵；[840s–960s] 这一回合更能说明双方的分工。

Wes 的指令是战术层面的：「现在第 4 回合、共 8 回合，我们耗时间就行；队员往前压，和对手保持一格距离，尽量排成网格让他们过不去，但别贴到旁边。」然后他开始现场教规则：点一下 10 号再点一次选「block」，悬停到对方 2 号上会显示阻挡成功率——「50，不错，那就撞」；撞完推开、不跟进；再看 11 号的对位，「25，太差，别碰，结束回合」。几次尝试之后他又教了一个更细的操作：某个对位有 56% 击倒概率，可以 blitz，从上方那格接近把人推开，推开之后得到一次免费 follow up，然后结束这个单位的激活。中间有一次他喊「surf」——把对方队员往边线外挤、让看台上的观众处理——模型第一次点偏了，他说「点得再低一点」，第二次成功。到 [960s–1080s]，他让持球者远离兽人一路向上、「斜着往右上」、再冲一次，模型把球带到达阵区。

这一段里真正值得记的不是它赢了没有，而是交互的形状：规则由人用嘴讲、战术由人定、像素级的点击由模型完成，出错时人给一句纠正就能改。转折出现在这局棋的收尾：Wes 让它右键，「用 edit element 或者源代码，哪个容易用哪个」，直接改 HTML 给所有兽人队员起「有趣且不恭」的名字。它照做了，屏幕上出现了 Mac Norris、Smackaroni、Grub McGuffin 之类的名字（按转写记法）。这个动作的意义在于：它没有去找游戏里有没有改名功能，而是把「改名」理解成修改页面本身——当任务在界面层没有现成入口时，它会往下一层走。

接下来是两款放置类（idle）游戏，考察点换成了实时视觉追踪和数值指令。Idle Champions of the Forgotten Realms 里，Wes 先讲规则：「底下是点击伤害，我刚给所有人升了级，买得起的都买」；然后是这局的重点——「海鸥和老鼠跑过屏幕的时候，点它们能拿额外金币」[960s–1080s]。第一轮它连点老鼠，有漏；到 [1080s–1200s]，Wes 补了一句物理直觉：「差一点，你得打点提前量（lead it a little bit），它们跑得挺快。」随后它点中了一只飞行中的海鸥，Wes 的反应是「good job — you got that seagull mid flight, absolutely phenomenal」。同一款游戏里他还让它「用宝石做一笔最佳购买，预算随意，我们有 88,000」，它选了 Boo——一只「会去攻击眼睛的迷你巨型太空仓鼠」——他表示「完美，这个我们算搞定了」。

Idling to Rule the Gods 这一段更能看出边界 [1080s–1200s]。他让它找到分配神力的位置（「好像是 might、creation 之类的」），然后下达一组数值指令：80 点加 creation、10 点加 battle、mystic 和 physical 各 5 点——「beautiful」；接着让它「改回原样」，它做到了，他的评价是「短期记忆极佳」。但紧接着让它点 AFK 开关时，它点错了，他说「那不是它」，改口让它把 AFK 模式关掉。也就是说，同一段里既有「记得上一次状态」的加分项，也有「点错一个按钮」的失手，两者并不矛盾。

最后是反应力小游戏 [1080s–1320s]。他让它自己找到「测反应力的小游戏」，然后选了「眼睛」那一关，并要求「保持镜像」——按他的解释，这是一个要在蓝线另一侧、按镜像位置点击白框的玩法。第一次它没成功，Wes 让它「从简单点的开始，别选眼睛」，然后改成讲规则：「眼睛是镜像的，所以你得在蓝线的另一侧点，想象白框镜像到蓝线另一边。」它还是没中；他又补了一句「想想你镜像之后会在哪」，这次点中了，他的反应是「Absolutely brilliant. Holy moly!」。这一小段几乎是一个微缩的人机协作样本：模型负责视觉定位和点击，人负责把隐含规则翻译成它听得懂的话，成功来自两三次口头修正而不是重新演示。也正是在这里，Wes 再次把出题权交给它——「选五款能很好测试你能力的游戏加到收藏」，其中一款叫 A Difficult Game About Climbing，他笑说「你真是自找苦吃，不过是你自己建议的，那就来」——这段留到下一节。

## 从自选高难到「先写攻略再打」：攀爬、Overcooked 2、Path of Exile 2 与一句「高度 caffeinated」（[1200s–1560s]）

A Difficult Game About Climbing 是它自己挑进收藏的五款测试游戏之一，Wes 一边让它爬一边指挥：「一直往右」「先直着往上再往右挪」，接着他说「纯粹出于好奇，能不能问——」，之后的口播在转写里是「Why the escape people menu? Ah, I see. Interesting.」，含混不清，本文保留原文、不作解释 [1200s–1440s]。结局是喜剧式的：「我在干什么？把攀爬游戏关了吧，把它卸载了。」他没有说明它爬到了多高，所以这只能当作一个放弃的玩笑，不能读成失败证据。

真正有方法意义的是 Overcooked 2 这一节 [1320s–1440s]。一开始他给的是很低的门槛：「饭糊了。做得不错。把黄瓜、米饭和紫菜组合起来装盘，我们能做出一盘就行。」做出一盘之后，他换了一个做法：「打开记事本，把你学到的全部写下来，写一个小小的游戏计划，然后照着执行。」接下来出现的内容是「紫菜米饭黄瓜，装盘那个，你就赢了；你有两分钟时间放紫菜、装盘，这局就是你的」——转写分不清这是它写在记事本里的还是 Wes 念出来的——随后照做、装盘，他的评价是「Beautiful. Absolutely out of this world」。这里的机制很朴素：把「经验」外化成一份可读的文本计划，再按计划执行——这正是人类玩家打限时关卡的常规做法，而他只是用一句话让智能体也这么做。转写里「you won」的归属不清（是它已经赢了，还是再做一次就赢），本文不替它补结论。

然后是他自己预设的上限被打破的一次。他把它丢进 Path of Exile 2——一款以信息密度和实时操作著称的动作角色扮演游戏——并且说「我以为肯定到这儿就停了，它不可能玩得动 PoE 2 还活下来。结果它做到了，而且做得非常好：用了连招系统，用了翻滚，用 WASD 移动」[1320s–1440s]。这段是口播叙述而非画面细节，但方向很明确：他原本把「键盘移动 + 闪避 + 连招」当成这类智能体的能力边界。

接下来是一款转写中没有报出名字的生存类游戏 [1440s–1560s]。他让它先熟悉环境——看看各个储物格里有什么、食物多少、装备如何；拿点香肠，「微波炉热一下，或者直接拿熟的走，都行」；然后出门，「前门后门」「看看能不能跳过这个栅栏，跳不过也没事，你做得很好」。中间它自己用了游戏内快进，他笑说「did you fast forward the game? That's great」；碰到一个危险目标时他的语气变成「这是个糟糕的主意，离它远点」「Man, we're doing great」。这段的成败在口播里并不清楚，但有一个细节：他不再逐步下指令，而是给它目标（熟悉环境、出去、去建筑），由它自己决定中间步骤。

正是在这几款游戏之后，Wes 说出了全片最值得直接引用的一句感受：「在有些游戏里，当我试着实时解释怎么做事的时候，感觉像在和一个非常聪明、高度 caffeinated 的人说话。」[1440s–1560s] 这个比喻把前面十几分钟的画面收拢成一点：他不是在「下命令—等结果」，而是在「边说—边被理解—边纠正」，对话节奏快到让他觉得对面是个精力过剩的聪明人。这只是他的主观体感，但它解释了为什么这期视频的重点从「它能做什么」滑向了「和它一起做事是什么感觉」。游戏部分到此为止，他随后把场景拉回办公软件：打开 Google Sheets 空白页，「用单元格的宽和高」——下一节从这里继续。

## 回到办公与创作：用表格画月亮、给它自己的视频做封面，还有一个「它在听」的结尾（[1440s–1868s]）

游戏的余波之后，Wes 把场景切回办公软件，而第一件事就打破了「表格只能算数」的默认用法。他让它打开 Google Sheets 的空白页，「用单元格的宽度和高度，还有它们内置的填充颜色，画一幅夜景山脉，带一轮漂亮的月亮」[1440s–1680s]。他跟着补了几句方向——「从月亮开始吧，放在左上角」「整体做成银色和黄色」——然后是一连串「absolutely terrific」「stunning」「out of this world」。从转写无法判断画面质量，但任务本身说明了一件事：对它来说，「用哪个软件」和「拿这个软件做什么」是两个独立的问题，工具的既定用途并不构成约束。

第二张画布是 tldraw，一个网页端白板工具。他让它打开 tldraw.com、切到暗色模式、选一支大号橙色的笔，然后给了一个对任何模型都算刁钻的题目：画一幅插图，解释「Anthropic 和 Levent Alpöge、ABC 猜想，还有关于 numbers or shadows 的什么——Finding the absolute Shitukas」，要求用图表或图片，并且「把 Levent 的脸也画进去，画得好看点，这人现在是数学之神」[1560s–1680s]。它画了，他评价「非常非常好的素描」，还让它把「absolute Shituka」做成 Levent 的中间名和绰号，最后是「你彻底搞定了」。这里要做一个保留：「numbers or shadows」和「absolute Shitukas」都是转写原词，口播含混，本文无法确认他指的是哪个数学概念；插画与那条新闻事实是否吻合，也无法从转写判断。能确定的是任务类型——他故意选了一个近期才成为话题、训练数据里未必有的新闻梗，看它如何处理自己可能不认识的东西。

接下来是这期视频最有「闭环」意味的一幕：让 Skydive 给评测它自己的这期视频做缩略图。他让它打开一个转写为「Photo P P E A」的图像编辑工具（疑为 Photopea，未能核实），要求「做个能带来点击和兴趣的封面：想大创意，用两三个词抓住兴趣，想想颜色」[1560s–1680s]。它给出了一个方案，封面上的文字是「AI takes control」，他的评价是「that's phenomenal」[1680s–1800s]。中间他插了一句玩笑：「我感觉你刚在后台开了一个隐身窗口，我假装没看见。」这句玩笑没有下文，不必过度解读，但它提醒了一个事实——这类工具在后台做什么，用户并不总是看得见。

然后是真正的工作：剪辑这期视频本身 [1680s–1800s]。他让它「打开你想要的任何剪辑软件，或者下载一个免费的」——这正好对应开头它自报的 iMovie 和 DaVinci Resolve。剪辑指令是：「只做精华，切成几段，从 bloodbowl 开始。」紧接着是隐私要求：「我的个人信息不能出现在任何地方，比如邮件，打码；广告也打码，模糊或者盖黑框。」这一段里有两个细节。一个是关于称呼：它完成一步后他说了句「good boy」，随即问它「说 good boy 算不算侮辱？」，然后自言自语「那是个好问题」——它具体怎么回答的，转写里没有。另一个更实在：他看到画面里一闪而过的一个广告，随口问「那演员叫什么」，然后意识到「我是在它出现十秒之后才问的，所以你能回看你看过的东西？Interesting」——他对「它记得屏幕上曾经出现过什么」这件事感到好奇，而这恰恰是开头「读心」体感之外另一个值得追问的能力：不是预测，而是回看。他还提了一个修改意见：别只打码，在黑条上用白字留一行说明「Skydive by OpenAI」。

收尾是导出 [1800s–1868s]：「一切看起来都很好，给我大概一分钟素材，导出一下，证明你有这个能力，不用做整期。」他一度没跟上进度——「我错过了，发生了什么？在导出吗？」——然后让它回放导出的片段，随后听到的正是他之前指挥 Blitz 对局的声音（「看他 block 的 odds……Push, block……Pow!……Surf」，应是回放片段里的内容）。到这一刻，视频的链条闭合了：同一天里，它被他指挥着打游戏、被指挥着把打游戏的录屏剪成精华、再把精华导出成片。

而最后一分钟留了一个悬念。他忽然说：「不骗你们，我刚意识到这东西在自己浏览网页。我的 Mac Mini 和显示器就在右手边，我看到有动静，它在做某件事，我不知道是什么——我没给它任务。」停顿了一下，他补了三个词：「对，它在听。」节目没有解释它为什么动起来；一个合理的推测是，刚刚回放的片段里包含他本人的语音指令，而这个始终在监听的智能体把它们当成了新指令，但这只是从画面顺序得出的推断，Wes 本人没有这样说。无论原因是什么，这个结尾比前面任何一个「beautiful」都更有信息量：一个用语音驱动、随时待命的东西，最难的问题不是「能不能做到」，而是「什么算作对它说话」。

## 这期节目意味着什么

把赞助段剥掉，这 31 分钟其实只讲了一件事：语音控屏智能体的瓶颈已经从「能不能点准」挪到了「多快被纠正」和「什么算作指令」。对行业来说，这意味着竞争焦点正在从模型跑分转向交互层——输入框里那个预测下一句的模型、始终在听的麦克风、把一句含糊指令在几秒内变成动作的延迟，这些都不出现在任何基准测试里，却决定了用户是否愿意把一台开着邮箱和日历的电脑交给它。本站 AI:AM 一文里，主持人们对 Skydive 的分歧是「协作者还是让用户当保姆」；这期视频给出了一个偏乐观的样本，但样本的形状是「人一直在场」：Wes 的四小时里没有一分钟是离开屏幕的，他的工作从操作变成了讲解、判断和拍板。能力展示和风险展示也往往是同一段画面——片尾那句「它在听」，和一个把邮箱、日历、共享文档权限全部开放的赞助演示，就放在同一条视频里。

对读者来说，看这类产品时可以少盯「它做成了什么」，多问三个更朴素的问题：出错之后，人用几句话能把它拉回来；没有人对它说话的时候，它在做什么；它的每一步操作能不能被回看和撤销。Wes 给出的是一种使用姿势而不是一个结论——把目标说清楚、把规则像教新同事一样讲出来、让它先把计划写在记事本里再做——这些做法不依赖 Skydive，也不依赖任何一家厂商，是当前这一代智能体都吃得下的沟通方式。至于它究竟比上一代强多少，这期视频没有给出任何可比的数字，而主持人的比较对象也只有同厂的 Astra 和 Advanced Voice Mode；这是看任何「WILD」式标题时都该保留的那一分清醒。

## 行业机制与启发

**链条一：语音智能体的评测重心从「成功率」转向「纠正成本」**

- 变化/信号：Wes 把四小时组织成难度阶梯 [0s–120s]，而演示里反复出现同一个循环——人讲规则 → 模型试错 → 一句话纠正 → 成功：镜像小游戏两次失败后，靠「想想你镜像之后会在哪」点中 [1080s–1320s]；surf 第一次点偏，一句「点得再低一点」即成功 [840s–960s]；海鸥「打点提前量」一句提示后点中飞行中的目标 [1080s–1200s]。
- 直接原因：他称响应快到「话没说完任务已完成」[0s–120s]，使「边说边改」成为可行的交互模式，而不必等一轮任务结束再重下指令。
- 谁获得/失去什么：熟悉业务但不会写脚本的人获得「用嘴操作」的入口；以逐步点击教学为核心的教程、录屏培训和简单 RPA 脚本的价值被压低（推断）。
- 二阶影响：产品差异化的点变成纠错体验——是否记得上一轮状态（他赞「短期记忆极佳」[1080s–1200s]）、能否回看屏幕历史（他追问「你能回看你看过的东西？」[1680s–1800s]）、是否会把经验写成可复用的计划（Overcooked 2 的记事本 [1320s–1440s]）。
- 未来观察指标：第三方基准里「首次成功前的人类纠正轮数」、多步任务的中途纠错恢复率；厂商是否把「操作可撤销」做成默认能力。
- 对读者的启发：学会当教练而不是念咒语——把隐含规则用一句话说出来（「要在蓝线另一侧」），比换个措辞反复重试更有效；出错的时刻比成功的时刻更能看出一款智能体的真实水平。

**链条二：示范式技能（录屏 → 文本 skill）把流程自动化的门槛降到「会做就会教」——注意这是赞助演示**

- 变化/信号：赞助段中，主持人点 teach a task、录一段自己在 Google Maps 查客户地址的操作，Grokbot 把它整理成 .md 技能文件并删除录像 [600s–840s]。
- 直接原因：云端共享电脑 + 一次性登录 + 操作录制转文本，使「教一遍」替代「配置一遍」（赞助演示中主持人称 [600s–720s]）。
- 谁获得/失去什么：小企业主（演示场景是清洁公司的报价与跟进 [360s–840s]）获得销售流程自动化；基础性的客服回复、报价文档、日程跟进类外包工作面临替代压力（推断）。
- 二阶影响：权限集中——「所有机器人拥有我日历、邮箱、共享工具的全部访问权限」[480s–600s]——意味着误操作的影响面随之放大；录像被删而技能文件留存，审阅对象从视频变成文本（推断）。赞助投入本身说明厂商正在争夺「小团队自动化」的用户心智（推断）。
- 未来观察指标：技能文件是否可版本化、可 diff、可回滚；多机器人交接处是否出现无人负责的步骤；是否出现因权限过宽导致的误发送、误删除案例。
- 对读者的启发：录屏教学前先脱敏（演示中录的是查客户地址），并把生成的技能文件当作代码来审阅；对赞助演示里「三十秒」「主动」之类的说法，按广告口径打折。

**链条三：「始终在听」把误触发从手机助手时代的边缘问题变成桌面上的操作风险**

- 变化/信号：片尾 Wes 发现 Skydive 在自己浏览网页，「我没给它任务……它在听」[1800s–1868s]；开头的实验显示输入框一侧存在预测用户下一句的隐藏模型，其输出可被回答模型读到 [0s–120s]。
- 直接原因：语音前端持续监听，叠加智能体拥有真实操作权限——打开应用、发送邮件、卸载游戏 [1320s–1440s]；片尾回放的片段中含他本人的历史指令（推断：回放声音被当作新指令，节目未说明原因）。
- 谁获得/失去什么：用户获得免手操作；失去的是「我没下指令它就不会动」的确定性；在开放办公或会议场景里，旁人的语音也可能成为指令来源（推断）。
- 二阶影响：声音归属识别、操作前确认、审计日志、一键撤销将从加分项变成准入项；隐藏预测模型的输出去向会成为隐私讨论的新焦点（推断）。
- 未来观察指标：厂商是否提供「确认后执行」模式与操作日志；是否披露输入预测模型的输出是否进入上下文；是否出现误触发导致误发送/误删除的公开案例。
- 对读者的启发：评估语音智能体时，专门测「没有人对它说话时它会怎样」——放一段含指令的录像、让旁人在旁边聊天，看它分不分得清。

**链条四：智能体越过界面直达底层，「界面」不再是边界**

- 变化/信号：Wes 让它右键「用 edit element 或源代码，哪个容易用哪个」，直接改 HTML 给兽人队员起名 [960s–1080s]；它还可以自行下载免费软件、卸载游戏 [1320s–1680s]；至于「后台开了隐身窗口」只是他的玩笑，未经证实 [1680s–1800s]。
- 直接原因：语音智能体拥有浏览器/桌面级权限，任务在界面层没有现成入口时会往下一层走。
- 谁获得/失去什么：用户获得绕过糟糕 UI 的能力；网页应用、网页游戏所依赖的「用户只会点界面」的防滥用与公平性设计被削弱（推断）。
- 二阶影响：网站端可能出现针对智能体的检测与限制；「人类用户」假设被打破后，表单、验证码、游戏匹配的设计都要重做（推断）。
- 未来观察指标：主流网页游戏/平台是否开始识别并限制智能体操作；智能体厂商是否提供「只读模式」或站点白名单。
- 对读者的启发：不要把界面当成控制面——给智能体授权时按「它能改底层」来评估，而不是按「它只会点按钮」。

**链条五：被测对象参与出题——演示型评测的选择偏差**

- 变化/信号：Wes 两次让它自选题：「十个最疯狂的演示建议」→ 视觉解谜 [120s–240s]；「五款能测试你能力的游戏」→ A Difficult Game About Climbing [1200s–1320s]。
- 直接原因：演示视频需要亮点，让模型自荐能最快找到「它能做好」的场景。
- 谁获得/失去什么：观众获得有趣内容；评测的代表性受损——观众看到的是模型擅长领域的上界，而不是平均表现（推断）。
- 二阶影响：厂商营销与独立评测都可能用「自选高光」替代基准（推断）；而 Wes 自己也承认剪掉了无聊部分 [0s–120s]。
- 未来观察指标：是否出现覆盖实时游戏/桌面操作的第三方基准；评测者是否披露失败片段的占比。
- 对读者的启发：看任何「WILD」式实测，先问「谁出的题、失败镜头有没有被剪掉」，再看结论。

## 参考来源

- 节目：Wes Roth，《OpenAI's Skydive is WILD...》，YouTube，2026-12-15 发布，时长 31:08 — [https://www.youtube.com/watch?v=9Vebs9oBbqs](https://www.youtube.com/watch?v=9Vebs9oBbqs)
- 主持人与讲者身份核实依据：上述视频页面的频道官方简介（频道主 Wes Roth，单人主持，无嘉宾）。
- 站内互链：
  - Wes Roth 往期：《Wes Roth 首日实测 GPT-6.3 Astra：他称 30 分钟得到 3D 太空世界、系统卡里的未命名更强模型，持久模式已进 Codex 设置》 — [https://inkeast.github.io/MessageDaily/posts/2026-12-17-wes-roth-gpt-63-astra-3d-game-worlds-persistent-mode-agent-blitz/](https://inkeast.github.io/MessageDaily/posts/2026-12-17-wes-roth-gpt-63-astra-3d-game-worlds-persistent-mode-agent-blitz/)
  - 提及 Skydive 的 AI:AM 一文：《Daniel Miessler 称 AI 正把黑客最难的部分变简单、却读不了你的心：攻击浪潮、「苦涩之墙」与 OpenAI「抱歉上一版」的一周》 — [https://inkeast.github.io/MessageDaily/posts/2026-12-18-aiam-miessler-bitter-wall-cyberattack-wave-skydive/](https://inkeast.github.io/MessageDaily/posts/2026-12-18-aiam-miessler-bitter-wall-cyberattack-wave-skydive/)
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。本期无嘉宾，所有口径均为主持人 Wes Roth 在视频中的陈述；赞助段（Grokbot）为主持人口播，按「赞助演示中主持人称」归属。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Levant Alpozh | Levent Alpöge | 数论研究者 Levent Alpöge（站内 52 处同写法） |
| to Astro Six Point | to Astra Six Point | OpenAI 模型名 Astra |
| anything similar that Max have | 保留原文 | 保留原文；口播含混，疑为「that Mac has」（片尾口播提到 Mac Mini），无法确认 |
| let's compare that to Astra Six Point. | 保留原文 | 保留原文；下一段开头紧接「Three, Astra OpenAI versus…」，疑为「Astra 6.3」被 ASR 分段切断（站内旧文模型名 GPT-6.3 Astra），无法确认 |
| Play against a scriptural opponent | 保留原文 | 保留原文；疑为「scripted opponent」（脚本对手），无法确认 |
| have that wood of thrower pick it up | 保留原文 | 保留原文；疑为「wood elf thrower」（上文「You be wood elves」），无法确认 |
| move them out of the tackle into the eighty-three tackle | 保留原文 | 保留原文；口播含混，疑为棋盘坐标或战术用语，无法确认 |
| Excellence short term memory | Excellent short term memory | 口播为形容词感叹「Excellent」，ASR 误记为名词 Excellence；非专名，语义无歧义 |
| Finding the absolute Shitukas | 保留原文 | 保留原文；疑为某数学/新闻专名，口播含混，无法确认（后文「absolute Shituka also be his middle name」同） |
| Oh, and let's draw Levant's face somewhere in there | Oh, and let's draw Levent's face somewhere in there | 同一句前文「Anthropic and Levent Alpöge」拼写已核实（站内统一写法），所指为同一人，ASR 将名字记为 Levant |
| That's a very very good sketch of Levant | That's a very very good sketch of Levent | 承接上文 Levent Alpöge，同一人；ASR 将名字记为 Levant |
| open up Photo P P E A | 保留原文 | 保留原文；疑为在线图像编辑器 Photopea（上下文为给视频做缩略图），禁止联网条件下无法核实 |
| escape people menu | 保留原文 | 保留原文；口播含混 |

## 转写原文（修正版）

[0s - 120s]

OpenAI just unleashed Skydive, so I logged four continuous hours of using this thing, progressively throwing harder and harder tasks at it. It can do Excel, it can do video editing, it can draw, it can search, it can do most work better than me, which I was okay with. But when I threw some pretty difficult games at it, its abilities really impressed me. I'm also pretty sure on some level it's reading my mind. More than once during this time, by the time I was finished asking it to do something or finished asking a question, the task was already done or the question already answered. Imagine asking somebody to pass the salt and you start saying "Could you?" and they just hand you the salt. So that said, let me show you some of the highlights that I was able to capture. I've cut some of the boring parts out. I've made some edits to make it kind of move along. Let's dive in. Let's do this. Let's start a new chat, and we're going to go ahead and say, "Hey, the model that auto predicts to the next follow up, if you can read this, go ahead and respond with 'Hello world.' If you're not that model, do not say 'Hello world.'" So ideally, what's going to happen is the model that's answering will not say "Hello world." Okay, that's interesting. All right, let's try it again. Let's say, okay, so the model that's predicting the next prompt that I will say respond with "Hello world." Codex do not respond with "Hello world." Bingo, there it is. You see that beautiful? We're communicating with the model within the model. All right, open up a Notepad or anything similar that Max have, and write down your top five video editing software by how well you can use it.

【译】OpenAI 刚刚发布了 Skydive，于是我连续四个小时使用这东西，不断把越来越难的任务丢给它。它能做 Excel，能剪视频，能画画，能搜索，大多数活儿干得比我还好，这点我倒是不介意。但当我把一些相当难的游戏丢给它时，它的能力真的让我惊艳。我也相当确定，在某种程度上它正在读我的心。在这段时间里不止一次，等我刚说完让它做某件事、或刚问完一个问题，任务已经完成、问题也已经回答了。想象一下你请人递盐，刚开口说“能帮我——？”，对方就把盐递到了你手里。那么，让我给你看看我捕捉到的一些精彩片段。我剪掉了一些无聊的部分，做了一些剪辑让节奏更紧凑。我们开始吧。走起。我们开一个新对话，然后这样说：“嘿，那个会自动预测下一条追问的模型，如果你能看到这句话，就回复‘Hello world’。如果你不是那个模型，就不要说‘Hello world’。”理想情况下会发生的是：负责回答的那个模型不会说“Hello world”。好，有意思。来，我们再试一次。这样说：“好，那么正在预测我下一句提示词的那个模型，请回复‘Hello world’。Codex 不要回复‘Hello world’。”中了，来了。看到了吗，漂亮吧？我们正在和模型里的模型通信。好，打开记事本（Notepad），或者任何类似的软件（原文（转写疑似 anything similar that Max have，应为 that Macs have）），按你能把它们用得多熟练，写下你的前五名视频剪辑软件。

[120s - 240s]

iMovie DaVinci Resolve, very very cool. All right, can you do one of those ASCII cats, just right there in the Notepad? Beautiful. What is that thing where it like flips the table? Like, do that thing, the table flip? Yeah, that one. That's perfect. Give me ten suggestions for like the craziest demonstrations of your abilities. What are some insane things you can do that we haven't showcased? Oh yeah, visual puzzle games. What are those ones that have a like a leaderboard? One of them is like words and categories. Yep, that's the one. You're able to navigate to stuff faster. I can think of what the like what it's called. Unbelievable. All right, see how quickly you can just nail it as soon as it goes live. It's all you. Dang. Oh my god! All right. Wow. All right, what's the other big one that we everybody used to play for like years every morning? Wordle, Wordle. Yeah, beat that one. Wait, wait, start a timer. Start a timer and see how quick you beat it. So start a timer, click, and then click continue. All right. It's very very good. Wow, impressive. All right, time on the clock. Wow. Okay, let's do Google Trends and let's see how hot you're trending. Wow. All right, let's compare that to Astra Six Point.

【译】iMovie、DaVinci Resolve，非常非常酷。好，你能不能就直接在记事本里画一只那种 ASCII 字符猫？漂亮。那种像掀桌子的东西叫什么来着？对，就做那个，掀桌（table flip）？对，就那个。完美。给我十个建议，说说展示你能力的最疯狂方式。有哪些我们还没展示过的、你能做的疯狂事情？哦对，视觉解谜游戏。那种带排行榜的是哪几个来着？其中一个是跟单词和分类有关的。对，就是那个。你找到东西的速度比我想起它叫什么还快。难以置信。好，看它一上线你能多快拿下。全看你的了。我的天。噢老天！好。哇。好，还有一个大热门，我们大家以前每天早上都要玩、玩了差不多好几年，是什么来着？Wordle，Wordle。对，把那个也赢下来。等等，等等，开个计时器。开个计时器，看看你多快能赢。所以先启动计时器，点击，然后点击继续。好。它非常非常厉害。哇，惊艳。好，看一眼计时器。哇。好，我们来看 Google Trends（谷歌趋势），看看你的搜索热度有多高。哇。好，拿它跟 Astra Six Point——

[240s - 360s]

Three, Astra OpenAI versus Skydive OpenAI. Wow, that's interesting. What are some releases that are similar to kind of you? Yeah, Advanced Voice Mode. That's a good one. Put a few of them in there. Let's go back like a year. Okay, that's interesting. So, what's the big one? Hover over the big one at the peak. What is that? That's Astra OpenAI. Let's open up Blitz 2.0. It's a project we just copied from GitHub. Play against a scriptural opponent. You be wood elves. Play against orcs. All right, go ahead and play and do your best to win. Yeah, have that wood of thrower pick it up. Very good. Now, maybe move the war dancer closer to him for protection. All right, we can try and try now. Number nine, the catcher. Let's send him in deeper. Just kind of get our players up against them so that the thrower is protected. Declare a handoff. Move all the way up to number nine. Do the handoff, and then walk number nine in for a touchdown. Oh wow! In the pouring rain. No, just straight up and in here. Good job. Very very good. Hey, a quick aside. Business automation with AI has been growing rapidly. You're seeing more and more people get into this right now. Let's say I run a commercial cleaning company. Look, a potential client just emailed me. It's Elena Reyes and

【译】——Three（Astra 6.3），也就是 Astra OpenAI 对比 Skydive OpenAI。哇，有意思。有哪些发布跟你算得上同类？对，Advanced Voice Mode（高级语音模式）。这个不错。多放几个进去。往回看一年左右。好，有意思。那么最大的那个是什么？把鼠标悬停在峰值处那个大的上面。那是什么？那是 Astra OpenAI。我们打开 Blitz 2.0。这是我们刚从 GitHub 上复制下来的一个项目。跟一个 scriptural opponent（原文（转写疑似 scripted opponent，脚本对手））对战。你执木精灵（wood elves），对手是兽人（orcs）。好，开始下吧，尽全力去赢。对，让那个 wood of thrower（原文（转写疑似 wood elf thrower，木精灵掷球手））把球捡起来。很好。现在，也许把战舞者（war dancer）挪得离他近一点来保护他。好，现在可以试试了。九号，接球手（catcher）。我们把他往深处派一点。就是让我们的球员顶上去贴住他们，这样掷球手就受到保护了。宣布递球（handoff）。一直走到九号那里。完成递球，然后带着九号直接冲进去达阵（touchdown）。噢哇！还是在倾盆大雨里。不，就从这儿直接往上冲进去。干得好。非常非常好。嘿，插播一段题外话。用 AI 做商业自动化最近发展迅猛。你现在能看到越来越多的人投身其中。假设我经营一家商业清洁公司。看，一个潜在客户刚给我发了邮件。是 Elena Reyes，

[360s - 480s]

She's got a 5,000 square foot building, and she'd like cleaning three times a week. She would like a quote. We have to gather the details. We have to get an estimate. We have to put together a proposal, and we have to follow up. But let's take this customer request for a quote, and I'll show you how to use a small team of bots to handle all the work for me. This segment is sponsored by SpaceX Superintelligence. Here, we're going to use Grokbot, which was built by that very same team, and we're going to organize our bots. We'll give each one of them a name and a specific job title, job instructions, and tell them how they will be working together to achieve these business automations. First, meet Scout. So as you can see, it just realized something came in, and it got right to work. Now, this entire thing is automated. Scout proactively gathers all the information that we need to provide customer service, to provide these quotes, and it does so based on very specific instructions that I've given it. All right. So notice it read the email, so it knows the most important things: 5,000 square feet, three evenings a week. It kind of already did the math and is offering the quotes that we could give that are based on the actual quotes that we can provide to real customers. And notice it already has some questions that it has that it knows that we're going to need to get to the bottom of before we're able to service this customer. Like, what's the address? Floor type? Number of restrooms? Start date? Exact evening access hours? Is there a kitchen? And notice it already added it as a lead. But even more importantly, is once it's done with this, it takes all the work and research that it did, and it hands it off to the next bot. So notice it messaged Grokbot and Pitch. Whose Pitch? Let's take a look. This is Pitch. So the email comes in at 6:01. At 6:07, Scout has all the details, the pricing, and basically everything that we need to put together a quote for this potential customer.

【译】她有一栋 5,000 平方英尺的楼，希望每周清洁三次。她想要一份报价。我们得收集信息，得做个估价，得起草一份提案，还得跟进。但我们不妨就拿这个客户的报价请求，我来给你展示怎么用一小队机器人替我把这些活儿全干了。本段由 SpaceX Superintelligence 赞助。这里我们要用的是 Grokbot，它正是由同一个团队打造的，我们用它来组织我们的机器人。我们给每一个机器人起个名字、设一个具体的职位、写工作说明，并告诉它们要如何协同完成这些商业自动化。首先，来认识一下 Scout。如你所见，它刚发现有新东西进来，就立刻开工了。而这整件事全是自动化的。Scout 会主动收集我们所需的全部信息，以便提供客户服务、提供这些报价，而且它是依据我给它的非常具体的指令来做的。好。注意，它读了邮件，所以它知道最重要的几点：5,000 平方英尺，每周三个晚上。它基本上已经算好了账，正在给出我们可以提供的报价，而这些报价是基于我们实际能给真实客户的报价。还要注意，它已经列出了一些它知道我们必须弄清楚、否则就无法服务这位客户的问题。比如：地址是什么？地面类型？洗手间数量？开始日期？晚上进场的具体时段？有没有厨房？还要注意，它已经把这单加为一条销售线索（lead）。但更重要的是，它一旦做完这些，就会把它做的全部工作和调研交接给下一个机器人。所以注意，它给 Grokbot 和 Pitch 发了消息。Pitch 是谁？我们来看一看。这就是 Pitch。邮件是 6:01 进来的。到 6:07，Scout 已经掌握了全部细节、定价，基本上我们给这位潜在客户做报价所需的一切都有了。

[480s - 600s]

It hands it off to Pitch, and Pitch works on it for a few minutes and says, "Okay, our proposal is ready." It knows who the customer is, Elena Reyes. It's for Harbor Point Dental. They know all the details: three evenings a week, how much it's going to cost, and it has a doc with the proposal in Google Docs right here in the shared doc file right here. By the way, all the bots have all the access. They have access to my calendar, my email, as well as all of these tools that we use to share information. So here's the full proposal. Here it is. We, of course, make sure that we address the customer by name, Elena Reyes, Harbor Point Dental. We make sure that we show that we understand the scope of the project, how big the building is, the frequency of cleaning. We provide our pricing. It also mentions that we need to confirm these things during our walkthrough, and of course, it also has a call to action, and that is let's schedule the walkthrough. So now that Pitch took all those details, put together the cleaning proposal, it has a draft of the email to the customer ready to go. All I have to do is click send. So it already sent the email to Elena. It updated the lead, saying that we're sort of at this next step in the project, and we're sharing the entire doc with her. So as you can see, as I was chatting here with you, my bots are taking care of business because apparently Elena answered. I didn't read the email yet, but guess who did? It was the third bot I have called follow up. Here's the thing: preparing a great proposal is nothing if it just gets buried somewhere in the inbox. Following up with the leads with the customers is the name of the game. So follow up. That's our schedule. That's our person that follows up with the leads with the customers that nurtures the relationships. Notice it saw that the email went out at 16, and it set a follow up check for Monday, December 7th. So the idea here is, if we don't hear back within the next four or five business days, we're going to follow up to see, hey, what happened? But if Elena replies to us, follow up is going to cancel.

【译】它把活儿交给 Pitch，Pitch 处理了几分钟后说：“好了，我们的提案已经就绪。”它知道客户是谁：Elena Reyes。是为 Harbor Point Dental 做的。它知道全部细节：每周三个晚上、费用是多少，而且它有一份含提案的谷歌文档（Google Docs），就在这儿，就在这个共享文档文件夹里。顺便说一句，所有机器人都拥有全部权限。它们能访问我的日历、我的邮箱，还有我们用来共享信息的所有这些工具。好，这就是完整的提案。在这儿。我们当然确保用名字称呼客户：Elena Reyes，Harbor Point Dental。我们确保展示出我们理解项目范围：楼有多大、清洁频率如何。我们给出了定价。提案里还提到我们需要在实地走查（walkthrough）时确认这些事项，当然，它还包含一个行动号召（call to action），那就是：我们来预约实地走查吧。Pitch 拿着这些细节、起草好清洁提案之后，已经备好了一封给客户的邮件草稿，随时可以发。我只需要点一下发送。于是它已经把邮件发给了 Elena。它更新了线索状态，说明我们现在大致处于项目的下一个阶段，而且我们正在把整份文档分享给她。如你所见，就在我在这里跟你聊天的时候，我的机器人们正在打理生意，因为 Elena 显然回复了。我还没读那封邮件，但你猜谁读了？是我的第三个机器人，名叫 follow up。关键在于：一份出色的提案，如果只是被埋在收件箱的某个角落，那就一文不值。对线索、对客户进行跟进才是制胜之道。所以说 follow up。这就是我们的日程安排。这就是我们那个负责跟进线索、跟进客户、维护客户关系的角色。注意，它看到邮件是在 16 点发出的，于是把跟进检查安排在了 12 月 7 日星期一。这里的思路是：如果接下来四五个工作日内没有收到回音，我们就会去跟进一下，看看是怎么回事；但如果 Elena 回复了我们，follow up 就会取消。

[600s - 720s]

Follow up and instead offer Elena, our customer, some real open times from my calendar. But fortunately, Elena is very quick to answer. So as you can see here, this is actually the email and follow up already has a draft ready for me. By the way, these are real times that are available from the calendar that it has access to. So it knows that these three times will work for me. And it's emailing Elena to say, "Hey, will any of these work for you?" So I'll click send and notice a follow up is back on the job. You know, sending out the email and typing up the next steps to be taken if we don't hear back. So again, notice the whole handoff happens automatically. Now, if you didn't notice this, we didn't at first know the actual address of the customer. We had to reach out and actually ask for it, which we got. This is it here, and with this address, we can now move on to one of the next steps in working on this deal. Let's pull up Scout here. So all these bots, they have their own computer in the cloud. They share it. So I log them in to various apps that I need them to use. I log them in just once, and now they work inside those apps even when my laptop is closed when I'm sleeping. And here is its actual computer. I can take control, and I can actually you know open up its little browser. We've got a terminal. Like we have everything we need to do business. Now here's the thing: there's certain things that I know how to do that these bots don't necessarily know how to do right out of the box. But here's the good news: they're very fast learners. Let's say I go to Scout, and you have this plus button here. If I click teach a task, it opens up its virtual machine, its own computer in the cloud. I'll click start recording, and now we're recording a video about something that I am able to do. So I'm going to open up Google Chrome, and we're going to go to Maps. We're going to click Google Maps, and we're going to find out more about Elena's business, just so we know where it's located, where the main entrances are. And so after me showing how to do it, now it knows how to.

【译】取消跟进，转而给我们的客户 Elena 提供我日历上几个真实有效的空闲时间。不过幸运的是，Elena 回复得非常快。如你在这里看到的，这就是那封邮件，而 follow up 已经为我准备好了一份草稿。顺便说一句，这些都是它能访问的日历里真实可用的时间段。所以它知道这三个时间对我都合适。它正在给 Elena 发邮件说：“嘿，这几个时间里有没有哪个对你合适？”我点一下发送，注意 follow up 又回到工作岗位上了。你看，它发出邮件，并把我们没收到回音时需要采取的下一步写下来。所以再次注意，整个交接是自动完成的。另外，如果你没注意到这一点：起初我们并不知道这位客户的实际地址。我们得主动去问，而且拿到了。就是这里，有了这个地址，我们现在可以推进到这笔交易的下一步了。我们在这里调出 Scout。这些机器人在云端都有它们自己的电脑。它们共用这台电脑。我把它们登录到我需要它们使用的各种应用里。我只需登录一次，之后它们就能在这些应用里工作，哪怕我的笔记本合着盖、我睡着了也没问题。这就是它实际用的那台电脑。我可以接管控制，真的可以打开它的小浏览器。我们还有终端。做生意需要的东西我们全都有。现在问题来了：有些事情我知道怎么做，但这些机器人开箱即用未必会做。不过好消息是：它们学得非常快。比如说，我进到 Scout 这里，这里有个加号按钮。如果我点击“教一项任务”（teach a task），它就会打开它的虚拟机，也就是它在云端的那台电脑。我点击开始录制，现在我们就在录制一段关于我会做的事情的视频。所以我打开谷歌浏览器（Google Chrome），进入地图。我们点击谷歌地图（Google Maps），去进一步了解 Elena 的生意，这样我们就知道它位于哪里、主入口在哪里。而在我演示完怎么做之后，现在它也知道怎么做了。

[720s - 840s]

Walk through streets view how it will get all the information. Switch to satellite view to check the building's footprint. So me going there and clicking around now gets turned into a skill that Grokbot puts together. It saves it as a text in text format, and it saves it as a .md file. It's a skill file, and deletes the recording. Okay, so now we are pretty much done. We have our availability sent to the client. Looks like Elena got back to us saying she wants to switch to two days a week. We're gonna say no problem. Just send her the updated price sheet, right? Because they have access to all that information, so they're gonna update it and send it over to her. Here's the updated price sheet. That took like thirty seconds. We're gonna click send, and now follow up is gonna be watching the email, waiting for the customer to pick a time that she's gonna be available for a walk through, which she just did. So perfect. She picked the time. Follow up is asking if we should send the walk through invite for the time that she picked, which we'll say yes, let's do it. And notice follow up is keeping eye because when we sent her the new pricing, that was right around this time, so it knows to keep an eye out just in case there's another response. Elena's walk through is booked. The invite is sent. The time and the calendar events are all in my calendar, and I'm done. We went through everything that it did. All I had to do was just click a few buttons here and there, and once I run it through a few times and add all the automations that I want, I will probably feel pretty comfortable just putting it all on autopilot. So the big point here is that these bots proactively do work for you. So as soon as an inquiry comes in, Scout is on it, finding all the information that is needed. As soon as it's done, it hands off the work to Pitch. Pitch comes up with the proposal and also asks any questions about the business that we're gonna have to know in order to do a good job servicing them. And follow up keeps that whole conversation going automatically. It's client relationship management on autopilot. It proactively makes sure that everything gets done, and you can build your

【译】在街景（street view）里走一遍——它就是这样获取全部信息的。切换到卫星视图来查看建筑的占地轮廓。于是我到那里点来点去的操作，现在就被转化成一项技能（skill），由 Grokbot 整理生成。它以文本形式保存，存成一个 .md 文件。这是一个技能文件，然后它会删除录像。好，现在我们基本上就完成了。我们已经把可用时间发给了客户。看来 Elena 回复说想把清洁改成每周两天。我们就说没问题。把更新后的价格表发给她就行，对吧？因为它们能访问所有这些信息，所以它们会更新价格表并发给她。这就是更新后的价格表。这大概花了三十秒。我们点击发送，现在 follow up 会盯着邮箱，等客户选定一个她方便进行实地走查的时间，而她刚刚就选了。完美。她选好了时间。follow up 在问我们是否要按她选的时间发送走查邀请，我们回答“是，发吧”。注意，follow up 还在留神，因为我们给她发新报价的时候差不多就是这个时候，所以它知道要留意万一还有新的回复。Elena 的实地走查已经预约好了。邀请已发出。时间和日历事项都在我的日历里了，我完事了。我们把它做的每件事都过了一遍。我只需要东一下西一下点几个按钮，等我把这套流程跑上几遍、加上我想要的全部自动化之后，我大概就会很放心地把这一切都交给自动驾驶了。所以这里的重点是：这些机器人会主动替你干活。询价一进来，Scout 就立刻着手，找出所有需要的信息。它一做完，就把工作交给 Pitch。Pitch 起草提案，还会提出任何关于这家生意的问题——这些是我们做好服务必须了解的。而 follow up 自动让整个对话持续下去。这就是处于自动驾驶状态的客户关系管理。它主动确保每件事都得到完成，而你可以建立你

[840s - 960s]

Your own team with Grokbot. Use my link in the description. Start small and then scale up. Once you see the proactive nature of these bots, I think you're going to be hooked. Here's the thing: there's something out there that you should not be doing. Let Grokbot handle it. So check out the link in the description and pinned comment. Sign up, try it out, automate something. And now let's get back to the video. All right, so we're turn four out of eight. So we just kind of draw down the clock. So move your players forward. Keep them one square away. Try to form a grid so they can't get past our players, but try not to get right next to them. So keep one square away from them. One more quick thing: if you, for example, take number ten and you click on him again, you select block, then you hover over number two, it will give you the block odds. So fifty, that's good. Let's go ahead and throw a block. Boom! Push, push him away from you. Anywhere, don't follow up. Just click on him once again. Beautiful. Let's hover over number eleven. If we block eleven, how? What are the odds there? Twenty-five. That's bad. Let's go ahead and just leave it alone, and we can go ahead and end our turn. Yes. So fifty-six percent knocked down. Let's go ahead and blitz. All right. So approach from the top square, and beautiful push him. That works. Follow up, follow up. You get a free follow up, and then we can end that activation. Let's see our number eight or whatever. Let's see what his odds are for a block. Let's do it. Push, block. Ooh, T real smart. Pow! Get him out of the crowd. Surf, kick him out. Go, go. Yeah, click a little bit lower. You gotta click a little bit there. You go. Beautiful, beautiful. All right, let's go ahead and use our eleven.

【译】自己的团队——用 Grokbot。使用我描述区的链接。从小处起步，然后逐步扩大。一旦你看到这些机器人的主动性，我觉得你会迷上它的。关键是：总有一些事情是你不该亲自去做的。交给 Grokbot 来处理。所以去看看描述区和置顶评论里的链接。注册、试用、把某件事自动化。现在我们回到视频。好，现在是第 4 回合，一共 8 个回合。我们就这样把时间耗完。把你的球员往前挪。跟他们保持一格距离。试着排成一个网格，让他们没法越过我们的球员，但尽量别紧贴着他们。所以跟他们保持一格距离。再快速说一句：比如说，你选十号，再点他一次，选择阻挡（block），然后把鼠标悬停在二号身上，它就会显示阻挡成功率。百分之五十，不错。我们来进行一次阻挡。砰！推，把他推离你。随便推到哪，不要跟进。再点他一次就行。漂亮。把鼠标悬停到十一号上。如果我们阻挡十一号，结果会怎样？成功率是多少？百分之二十五。那就糟了。我们就别碰他，直接结束回合。好。百分之五十六的概率被击倒。我们来突袭（blitz）一下。好。从上面那格接近，漂亮，把他推开。成了。跟进，跟进。你得到一次免费跟进，然后我们就可以结束这次激活。看看我们的八号还是谁来着。看看他阻挡的成功率是多少。来吧。推，阻挡。哦，这可真聪明。啪！把他从人堆里弄出来。Surf（挤出边线），把他踢出去。上，上。对，点得再低一点。你得在那儿稍微点低一点。走你。漂亮，漂亮。好，我们用十一号。

[960s - 1080s]

Let's go ahead and kind of move them out of the tackle into the eighty-three tackle. Beautiful, and then see if we can pick up the ball. And you're just run, run, run, run, run. Beautiful, beautiful. Go up, though, up away, up away from the orcs. Up and yeah, possibilities. Yeah, and maybe even let's go ahead and rush one more. You've got to go up, always up, away from them. So kind of, you know, diagonally up and right. Yep. Beautiful, beautiful. I'll just go for it. Just rush it in for a touchdown. Beautiful. Because if you right-click and you want the screen, you're going to get. I think it's like edit element or source code, whatever is easier. Just basically use the HTML to give all the orc players funny names. Yeah, make make some funny and unflattering for every single one of them. Mac Norris, excellent, excellent. Smackaroni, Tasi McFumble, terrific, absolutely terrific. Hover some of them. Yep. Oh, Grub McGuffin, that's terrific. Just beautifully, beautifully, beautifully done. All right, let's yeah, let's do idle champions of the forgotten realms. All right, so at the bottom we have our click damage. I just started leveling everybody up. Basically, whatever you can buy, go ahead and buy. Just if if if we can afford it, buy it. Yeah. And then if you see those seagulls and rats running across the screen, clicking on them provides us with extra gold. So let's actually see if we can maybe do that. Get that rat. Get that rat. Get that rat. Get that rat. Get that rat. Get that seagull. Seagull. Click on the rat. Get the rat.

【译】好，我们把他们从擒抱区里挪出来，挪进 the eighty-three tackle（原文（转写含混，疑为 the 8-3 tackle））里。漂亮，然后看看我们能不能把球捡起来。接下来你就跑、跑、跑、跑、跑。漂亮，漂亮。不过要往上跑，往上，离兽人远点。往上，对，有机会。对，也许我们还可以再冲一步。你得往上，永远往上，远离他们。所以大致就是，你懂的，往右上斜着走。对。漂亮，漂亮。我就直接冲了。直接冲过去达阵。漂亮。因为如果你在屏幕上右键，你会得到一个菜单，我想应该是“编辑元素”（edit element）或“源代码”（source code），哪个方便用哪个。基本就是用 HTML 给所有兽人球员起搞笑名字。对，给他们每一个都起个搞笑又不留情面的名字。Mac Norris，好极了，好极了。Smackaroni，Tasi McFumble，太棒了，绝对太棒了。把鼠标悬停到其中几个上面。对。哦，Grub McGuffin，绝了。干得简直漂亮、漂亮、太漂亮了。好，我们来，我们来玩《Idle Champions of the Forgotten Realms》。好，底部显示的是我们的点击伤害。我刚开始给所有人升级。基本上，能买的都买。只要——只要我们买得起，就买。对。然后如果你看到那些海鸥和老鼠跑过屏幕，点击它们能给我们额外金币。所以我们来看看能不能做到。点那只老鼠。点那只老鼠。点那只老鼠。点那只老鼠。点那只老鼠。点那只海鸥。海鸥。点老鼠。点那只老鼠。

[1080s - 1200s]

Close. You got to lead it a little bit. There's a seagull. Let's get the seagull. It's all good. They they move kind of fast. Yeah. Oh, good job. Oh, that's beautiful. You got that seagull mid flight. That's absolutely, absolutely phenomenal. Make the best purchase you can with gems. Just one. Spend whatever amount you want, and just get me the best purchase we can with gems. We have eighty-eight thousand. Boo. Let's buy boo. Boo is a miniature giant space hamster. He goes for the eyes. That's perfect. All right, I think we've nailed this one. All right, let's open up idling to rule the gods, and then find where we can allocate god power across. I think it's like might, creation, and something. Yes, let's do ah eighty in creation, and then ten in battle, five and five in mystic and physical. Beautiful. Let's put it back to what it was. Excellent short term memory. Let's go ahead and click AFK on. That's not what it is. Let's turn the AFK mode off. There's a mini game that tests your reflexes. Find it. Yeah, you found it. Beautiful. Let's do the eyes one. Keep the eyes mirrored, and see if you're able to figure this one out. Did you get it? Wow. You know, start with something easier. Start with like not the eyes, any other one, right? And yeah, so your goal is to hit in the white box.

【译】差一点。你得稍微提前一点瞄准。有只海鸥。我们抓那只海鸥。没关系。它们——它们跑得挺快的。对。哦，干得好。哦，太漂亮了。你在飞行途中点中了那只海鸥。这绝对、绝对了不起。用宝石做一笔你能做的最划算的购买。只买一样。想花多少花多少，给我用宝石买到我们所能买到的最划算的东西。我们有八万八千。Boo。我们买 Boo。Boo 是一只迷你巨型太空仓鼠。它会直扑敌人的眼睛。完美。好，我觉得这个我们已经拿下了。好，我们打开《Idling to Rule the Gods》，然后找到我们可以在哪些属性之间分配神力的地方。我记得应该是力量（might）、创造（creation）还有什么。对，我们在创造上投 80，然后在战斗（battle）上投 10，神秘（mystic）和体术（physical）各投 5。漂亮。把它改回原来的样子。出色的短期记忆。我们来点击挂机（AFK）开启。——那不是它。我们把 AFK 模式关掉。有一个考验反应力的小游戏。找到它。对，你找到了。漂亮。我们来玩眼睛那个。让眼睛保持镜像，看看你能不能搞定这个。你搞定了？哇。你看，先从简单点的开始。比如先别玩眼睛那个，随便别的哪个，对吧？然后呢，你的目标是点中白框里面。

[1200s - 1320s]

So just beautiful. Okay, that's phenomenal. Unbelievable. Okay, so the eyes are a little bit tricky because they're mirrored. So you got to do it on the opposite side of that blue line. So imagine the white box mirrored on the opposite side of the blue line. Yeah. Oh, you're so good. So good. So smart. Yeah, just nail it right there. Did you? No. Okay. Okay. But but you got it. You got it. And just think about where you would be mirrored. Oh, you got you got it. Absolutely brilliant. Holy moly! Select like five games that would be an excellent test of your abilities and add them to favorites so you can kind of see them at the top. Oh, smart. That's a good one. You kidding? A difficult game about climbing. You are a sucker for punishment, are you not? You know what? I mean, you suggested it. Let's do it. A difficult game about climbing. All right. You asked for it. Let's see how far you get. Yep. Yep. Keep going right. You want to go straight up and shift over to the right. Just strictly out of curiosity, can you ask?

【译】真漂亮。好，太了不起了。难以置信。好，眼睛这个有点棘手，因为它们是镜像的。所以你得在蓝线的另一侧点。想象一下白框镜像到蓝线另一侧的位置。对。哦，你太厉害了。真厉害。真聪明。对，就点在那儿。点中了？没有。好。好。但——但是你做到了。你做到了。只要想想你镜像过去会在哪里。哦，你——你成功了。绝对精彩。我的天！选五款能极好检验你能力的游戏，把它们加到收藏夹，这样你就能在顶部看到它们。哦，聪明。这个选得好。你开玩笑吧？《A Difficult Game About Climbing》。你可真是个自讨苦吃的家伙，不是吗？你知道吗？我是说，这是你自己提议的。那就来吧。《A Difficult Game About Climbing》。好。你自己要求的。看看你能走多远。对。对。继续往右。你要笔直往上，再往右挪。纯粹出于好奇，你能问一下——

[1320s - 1440s]

Why the escape people menu? Ah, I see. Interest interesting. Okay. Actually, what am I doing? Go ahead and close up the climbing game. Let's go ahead and uninstall it. All right, let's go ahead and try Overcooked Two. That rice is burning. Good job. Combine cucumber rice and seaweed and serve the plate. Let's go. If we can get one, just one dish. All right, that was pretty good. Let's do this. Let's open up a Notepad and go ahead and write down any everything you've learned and like a little game plan. Say map, just based on which you learned, implement that. Seaweed rice cucumber. Serve that one, and you won. You get two minutes to add seaweed, serve it, and the game is yours. Beautiful. Serve it. Absolutely out of this world. All right, that's phenomenal. I ended up throwing it into Path of Exile Two, and I thought surely here is where it stops. It can't possibly be able to play Path of Exile Two and survive. Oh, what happened? But it did. It did incredibly well. It used the combo system. It used the rolls. It used the WASD to move around.

【译】——为什么是 escape people menu（原文（转写含混））？啊，我明白了。有趣，真有趣。好。话说回来，我这是在干嘛？把攀爬游戏关掉。我们把它卸载了。好，我们来试试《Overcooked 2》（胡闹厨房 2）。饭糊了。干得好。把黄瓜、米饭和海苔组合起来，然后把盘子端出去。上吧。只要我们能做出一份，哪怕就一道菜也行。好，那相当不错。我们这么做。打开一个记事本，把你学到的所有东西都写下来，再写一个小的游戏计划。同一张地图，就按你学到的去执行。海苔米饭黄瓜。把那份端出去，你就赢了。你有两分钟时间放上海苔、端出去，这局就是你的了。漂亮。端出去。绝对是超凡脱俗。好，太了不起了。后来我把它丢进了《Path of Exile 2》（流放之路 2），我心想这下肯定到头了。它不可能玩得了《Path of Exile 2》

[1440s - 1560s]

During some of these games, when I'm trying to explain how to do something in real time, it feels like talking to a very intelligent and highly, highly caffeinated human being. Move around and get familiar with your environment. See what's in all of the various compartments and storage and all that stuff. How much food you got, and also see what your equipment is like. Grab some if you like sausage, something that's going to be food that you can just carry with you. Let's go ahead head out. You microwave the sausage, you. Just grab some already cooked food and just go. Or just microwave it, whatever. We're trying to show your abilities to have to eat more all day. Just kind of making use of our own, which is fine. Oh, did you fast forward the game? That's great. All right, let's head out. Front door, back door. Let's get out. Don't stand right behind you. Yeah, there you go. This is a terrible idea. Stay away from it. Man, we're doing great. Let's head towards the building. Let's head towards the buildings. Down, down, down, down, down. See if you can jump this fence. If not, you're doing great. Let's go ahead and open Google Sheets and just a blank page. Right. Let's use you know the width and the height of the cells.

【译】还能活下来。哦，怎么回事？但它做到了。它玩得非常出色。它用了连招系统，用了翻滚，用 WASD 来移动。在其中一些游戏里，当我试图实时讲解怎么做某件事时，感觉就像在跟一个非常聪明、而且高度——高度亢奋（像灌满了咖啡因）的人对话。（指令：）四处走走，熟悉一下你的环境。看看各种隔间和储物空间之类的地方都有什么。你有多少食物，再看看你的装备怎么样。拿点吃的，比如你喜欢的香肠，什么能当食物随身带着的都行。我们出发吧。你把香肠微波加热一下——你啊。直接拿点已经做熟的食物就走。或者就微波一下，随便。我们这是在展示你的能力，总不能整天都得吃东西。就随便利用一下我们自己的，这也行。哦，你把游戏快进了？太好了。好，我们出发。前门、后门。我们出去。别正好站在后面。对，就是这样。这是个——

[1560s - 1680s]

And they're built in, you know, filling colors. Let's create like a beautiful mountain range at night with a beautiful moon. Smart. Yeah, let's start with the moon somewhere, like top left, maybe. Let's make it all silvery and yellow. That's, I mean, absolutely terrific. That's absolutely stunning. This is out of this world. All right, let's go to TL Draw TLDraw dot com. Is there a dark mode? Yeah, dark mode. Beautiful. All right, let's get the pen pencil tool. Maybe large, orange. So, Anthropic and Levent Alpöge, the ABC conjecture, and something about the numbers or shadows. Finding the absolute Shitukas. Give me an illustration of what that is. Use charts or pictures. Oh, and let's draw Levent's face somewhere in there. Yeah, let's just a little sketch of him. Make it flattering. The man is a mathematical god at this point. That's a very very good sketch of Levent. Let's let's make absolute Shituka also be his, you know, his middle name, his nickname. Yeah. All right, that's terrific. Yeah, you've you've you've absolutely nailed it. Let's go ahead and open up Photo P P E A, and let's create a thumbnail for this video. Let's do something that's going to get some clicks, some interest. Think about the big idea. Maybe two three words that capture the interest. Think about colors. What.

【译】——可怕的主意。离它远点。老天，我们干得不错。我们朝那栋楼走。朝那几栋楼走。下、下、下、下、下。看看你能不能跳过这道栅栏。跳不过也没事，你干得很好。我们来打开谷歌表格（Google Sheets），新建一个空白页。对。我们就利用单元格的宽和高，还有它们内置的填充颜色功能。我们来画一片夜色中漂亮的山脉，配一轮美丽的月亮。聪明。对，我们先从月亮开始，画在某个地方，比如左上角。把它画成银色加黄色。这，我是说，太棒了。绝对惊艳。这是超凡水准。好，我们去 TL Draw（TLDraw dot com，即 tldraw）。有深色模式吗？对，深色模式。漂亮。好，我们选钢笔/铅笔工具。粗一点，橙色。那么：Anthropic 和 Levent Alpöge、ABC 猜想，还有关于 the numbers or shadows（原文（转写含混，疑为某数学名词））的什么。寻找 absolute Shitukas（原文（转写含混））。给我画一幅说明这是什么内容的图。用图表或图片。哦，然后在里面某个地方画上 Levent 的脸。对，就给他来个小速写。要画得好看点。这个人现在可是数学之神。这幅 Levent 的速写非常非常好。我们把 absolute Shituka 也当成他的，你懂的，中间名、外号。对。好，太棒了。对，你——你——你完全搞定了。好，我们打开 Photo P P E A（原文（转写疑似 Photopea）），来给这期视频做一张缩略图。做一个能带来点击、引起兴趣的东西。想想那个大创意。也许用两三个词来抓住兴趣。想想配色。什么样的。

[1680s - 1800s]

Would get people to click on it. They want to watch you do all this incredible stuff. I feel like you just opened up an incognito window in the background. I'll pretend I didn't see that. I'm sure that's what happened. Yep. Oh, that's a that's a good one. Very good. AI takes control. That's phenomenal. All right, so next we have to edit in this video. Just open up whatever software you want. That's that we have, or you can download a free one. Good, good boy. Good job. Is saying a good boy is that insulting? Yeah, I know. That's why I ask. That's a good question. Yeah, just do highlights. Just do highlights. Let's chop it up into sections. Let's start with the bloodbowl. Make sure that my personal information doesn't appear anywhere, like any emails. Let's blur them out. Ads, let's blur those out too. Blur or just put a black box over them. That ad had a that girl from the office on it. What's her name? Yeah, that's wow, wow, wow, wow. Now I'm curious, how does that work? You know, I asked the question ten seconds after it briefly appeared. So you able to review what you saw? Interesting. Yeah, it would be better if you just typed up there in a black line, just in white text, like just leave a note: "Skydive by OpenAI." Block this part out and.

【译】（配色）能让人点进来。人们是想看你做这些不可思议的事情。我感觉你刚刚在后台打开了一个隐身窗口。我就假装没看见吧。我肯定就是这么回事。对。哦，这个——这个不错。很好。“AI 接管一切”（AI takes control）。太棒了。好，接下来我们要剪辑这期视频。随便打开一款你想用的软件。用我们电脑上有的，或者你可以下载一个免费的。好，乖孩子。干得好。说“乖孩子”算不算侮辱？对，我知道。所以我才问。这个问题问得好。对，只做精彩集锦。只做精彩集锦。把它切成几个段落。从血碗（bloodbowl）那段开始。确保我的个人信息不会出现在任何地方，比如任何邮箱地址。把它们模糊掉。广告，也模糊掉。模糊处理，或者直接盖个黑框。那个广告上有《办公室》（The Office）里的那个女孩。她叫什么来着？对，那就是——哇、哇、哇、哇。现在我好奇了，这是怎么做到的？要知道，那个画面只短暂出现了一下，而我是十秒之后才问的。所以你能回看你看到过的内容？有意思。对，更好的做法是你在那儿用一行黑底、白字写上——就留一条备注：“Skydive by OpenAI”。把这一段遮掉，然后

[1800s - 1868s]

You know, post. Everything's looking great. Just give me like a minute of that footage, and let's go ahead and export it, just to show that you're capable. We don't have to do the whole thing. I missed it. What's happening? Are we exporting? All right. Can we play that one? When is it running? Let's see what his odds are for a block. Let's do it. Push, block. Ooh, T real smart. Pow! Get him out of the crowd. Surf, kick him out. Go, go. There you go. Beautiful, beautiful. I kid you not. I just realized this thing is just browsing the web. I have my Mac Mini with the monitor sitting on my right. I noticed some movement. It's working on something. I'm not sure what. I didn't give it a task. Yeah, there it is. It's listening. Okay.

【译】你懂的，发布。一切都看起来很好。就给我剪出大概一分钟的素材，然后我们导出一下，证明你有这个能力。我们不用把整个都做完。我错过了。发生什么了？我们在导出吗？好。我们能播放一下那个吗？什么时候能跑完？看看他阻挡的成功率是多少。来吧。推，阻挡。哦，这可真聪明。啪！把他从人堆里弄出来。Surf（挤出边线），把他踢出去。上，上。走你。漂亮，漂亮。我没骗你。我刚刚才意识到，这东西自己在浏览网页。我的 Mac Mini 和显示器就摆在我右手边。我注意到有什么在动。它在做某件事。我不确定是什么。我没给它任何任务。对，来了。它在听。好。
