---
title: "主持人称 AI 可能找到了数学背后的「那个东西」：absolute shtuka 主张、影子类比与 Claude 密码学研究「禁令」"
date: 2026-12-17T13:08:38+08:00
draft: false
tags: ["灰色信源", "Wes Roth", "Anthropic", "数学", "AI安全", "密码学", "AI for Science", "Claude", "AI趋势"]
categories: ["podcast-summary"]
summary: "Wes Roth 转述《科学美国人》报道：Anthropic 研究员 Levent Alpöge 声称找到「正确的定义」与 absolute shtukas 的候选概念，若成立，整数与各数学分支只是它的影子，开放问题可能根本不是问题。节目同时称 Anthropic 在 48 小时内修改条款、禁止用 Claude 做密码学研究，并宣告「奇点已开始」。结果尚未发表，本文按「主持人称」口径整理，提供的是线索而非结论。"
---

## 先说结论

这期视频的核心不是一项新成果，而是一个被转述的主张：Anthropic 研究员 Levent Alpöge 声称找到了「正确的定义」——一个 absolute shtukas 的候选概念；主持人 Wes Roth 据此推断，若它成立，整数与各数学分支都只是它的「影子」，黎曼假设、ABC 猜想这类开放问题「可能根本不是问题」。真正的矛盾在于口径：同一位讲解者在同一期里说「我不是数学家、结果尚未发表、部分是猜测」，也说「这可能是有史以来最大的发现」，而他引用的《科学美国人》报道本身写明 Alpöge「未发布任何结果」。节目把这条主张与两件事并置——主持人称 Anthropic 在 48 小时内修改服务条款、禁止用户用 Claude 做密码学研究，以及 AI 参与发现 429 光年外的五星系统——但都没有给出可核实的细节。读者应该关心的理由是：如果「数字是什么」这个根基真的被改写，以数为根基的学科（计算机、生物、化学、经济）以及加密所依赖的「两个难题互不相关」的直觉，都要重新审视。但在论文出现之前，这期节目提供的是一个观察框架（影子与投出影子的物体），而不是结论；本文严格按「主持人称/猜测」口径整理。

## 信源说明

- **频道与节目**：YouTube 频道 Wes Roth，视频「AI JUST broke reality...」（[https://www.youtube.com/watch?v=u-T9f3k7xoI](https://www.youtube.com/watch?v=u-T9f3k7xoI) ），YouTube 页面日期 2026-12-09，时长 1162 秒（19 分 22 秒）。
- **主持人与嘉宾**：主持人 Wes Roth，单人讲解，无嘉宾。身份按官方视频简介与章节信息核对；简介要点为「围绕 Anthropic 研究员 Levent Alpöge 病毒式传播的『统一突破』（absolute shtukas）主张、马斯克的回应，以及 Anthropic 在 Claude 服务条款中突然禁止密码学研究」。
- **官方章节**：0:00 What If Numbers Are Just Shadows?；1:53 Anthropic Researcher Claims to Topple Math's Biggest Problems；4:32 What Is an 「Absolute Shtuka」?；5:30 The Shadow Puppet Analogy Explained；8:15 Finding 「The Right Definition」；9:51 Elon Musk Weighs In & 「Meeting the Integers for the First Time」；13:51 Why AI Sees Solutions Humans Can't；16:01 A Century of Scientific Progress in a Day；16:57 Anthropic Bans Cryptographic Research on Claude；18:00 AI Discovers a 5-Star System；18:18 Welcome to the Singularity。
- **赞助披露**：本期无赞助商口播。
- **片头说明**：[0s–120s] 的开头几句是录制完成后补录的引子（主持人自述「录完才完全反应过来」），正文自 [120s] 起。
- **标题与内容**：标题「AI JUST broke reality...」与内容相符，全片围绕该主张及其延伸展开；本站只能核对当前标题与简介，无法判断标题是否曾被 UP 主修改。
- **转写方式与覆盖情况**：英文 ASR 转写，共 10 段，覆盖 [0s–1162s] 全程，无空白或受损时段；已按可核实的专名（Alpöge、shtuka、Wissner-Gross、Pastén 等）做机械校正，其余按原文保留。节目中未给出的信息（OpenAI 结果的具体问题名称、条款原文、五星系统的发现团队）本文不作补写。
- **声明**：本文为转写整理与归纳，数字与说法归属节目/嘉宾，未独立核实；文中所有「解决」「禁令」「发现」均为主持人转述或猜测。

## 一条「可能解决所有问题」的主张：从黎曼假设「不算什么」说起（[0s–240s]）

这期视频的头两分钟是 Wes Roth 在正文录完之后补录的引子——他自己交代，「直到录完才完全反应过来这是多大的事」。引子里的判断也因此比正文更重：他说 Anthropic「刚刚发布」的新研究「如果是真的，很可能是有史以来最大的发现」。他随即铺陈了一个所有中学生都熟悉的场景：几何、代数、微积分、统计、概率、集合论，这些分支里的数字「明显有某种规律、明显彼此相关」，但我们并不完全理解它们为什么会这样。他提出的假设是：如果所有这些分支、乃至「数字」本身，都只是某种东西投下的影子呢？[0s–120s]

主持人的推论分三层。第一，可能存在一个「我们还没有词来称呼的东西」，它是数学、数字乃至一切的「核心」；第二，一旦理解了它，「几个世纪以来困扰我们的所有开放问题就等于消失了——它们可能根本就不是问题，我们之所以把它们当成问题，是因为一直在看影子而不是看投出影子的那个物体」；第三，这或许能解释为什么 AI 可能「不费力地」解决人类认为不可逾越的问题。他在同一段里两次给这个说法加闸门：「这是一个发展中的故事」「截至录制时完整文档尚未发布」。[0s–120s]

正文从 [120s] 开始，主持人先把坐标系拉回几周前：「还记得几周前的黎曼假设吗？那不算什么。」他说过去几个月 AI 解出的那些惊人数学难题，「可能全都失去了意义」，因为「过去 24 小时里，有人说自己找到了一个可能、也许能解决所有问题的方案」。他给这个「数学家只敢想象的东西」取了节目里反复出现的名字——absolute shtuka，或者按他的说法，视语境叫 shtukas——并称如果它存在，会把「我们不理解的一切坍缩成一个单一的简单理论」。[120s–240s]

这里的依据是一条《科学美国人》（Scientific American）的标题，节目引用的原文是「Anthropic researcher claims to have toppled several of math's most famous problems」（Anthropic 研究员声称推翻了数学界最著名的若干问题）。主持人评价说，这个标题「还低估了一点」。注意标题用的是 claims（声称）——这也是本文以下全部内容的基本口径：所有关于「解决」的说法，都是被转述的主张，而不是已发表的证明。[120s–240s]

标题里的「那个人」是 Levent Alpöge。主持人用一种半开玩笑的口吻交代了他的时间线：「你能想象自己是上个月证明黎曼假设的那个人，几周后另一个人跳出来说『哦，我刚解决了所有问题』吗？」然后自己接：「哦等等，不，是同一个人。」按主持人的说法，Alpöge 先是在做 Navier–Stokes（纳维-斯托克斯方程），被 OpenAI 抢了先；随后「抛出了黎曼假设的证明」；现在又有了这个。本站此前对 Alpöge 与 Claude 合作证明黎曼假设的整理见 [站内 2026-11-25 文章](https://inkeast.github.io/MessageDaily/posts/2026-11-25-matt-berman-ai-solve-mathematics/)。主持人对他毫不吝惜赞美：「不管你爱他还是恨他，这个人现在几乎是不朽的，他的名字会永远留在历史书和数学书里。」[120s–240s]

接下来主持人播放了 Alpöge 本人列举成果的片段，他复述的内容是：「假设广义黎曼假设（generalized Riemann hypothesis）成立，现在我们有了 ABC（猜想）、effective Roth（有效 Roth 定理），以及一堆我不会假装理解的东西。」中间还插了一句自嘲：「effective Roth——有趣的是，这恰好是我的中间名和姓。」这是 Wes Roth 的姓氏玩笑，不是数学内容。[120s–240s]

主持人的解读比这份清单更激进。他说，如果这件事朝他以为的方向发展，那么「广义黎曼假设、ABC、effective Roth 这些东西本身会变得没什么意义、不太相关，因为听起来他找到的是某种统一之物，一个会把它们全部解决的东西」。换句话说，节目并非在说「又多了一个定理」，而是在说「所有定理可能共享一个我们一直没看见的来源」。这一判断是主持人的推测——Alpöge 本人在节目里被引用的原话只有上面那几句，而「统一之物」是主持人对它们的概括。

## 一块大拼图、一个没有名字的对象：「正确定义」与 absolute shtukas（[240s–600s]）

为了让观众理解「统一之物」意味着什么，主持人先讲了一个拼图的比喻：想象有人在拼一幅拼图，另一个人在拼另一幅，还有第三个、第四个，每个人都把自己那幅叫作「ABC」「XYZ」——「每个人都用自己的名字命名」。而这项主张可能是在说：不，其实只有一块大拼图，你们每个人只盯着其中极小的一片，还说「这是我的专属东西」。「我们只是没有正确地定义自己在研究什么——我们误解了数学是什么。」[240s–360s]

随后他念出了这条主张里最关键的一个短语，说这是 Alpöge「声称自己找到的东西」之一：一个「plausible candidate notion of absolute shtukas」（absolute shtukas 的一个合理候选概念）。主持人坦白自己此前从未听过这个词，查了之后「惊讶地发现它是俄语俚语」：shtukas 是「一堆东西」，shtuka 是「一个东西」（俄语 штука，意为「东西」）。他只解释了词源，并没有解释这个概念在数学上具体指什么——这也是本文无法替他补上的部分。[240s–360s]

为了把图景画出来，主持人借用了一张示意图，并称它出自「Dr. Alex Wissner-Gross，我觉得他画得很漂亮」。他对这个人的介绍是「我相信他就是和 Peter Diamandis 一起做播客的那位，非常聪明，物理学家、计算机科学家、创业者，是 Moonshots 播客的共同主持」——注意这里用的是「我相信」，属于主持人的推断级描述，公开拼写为 Alexander Wissner-Gross。图的大致意思，按主持人转述：我们所看的这个小世界周围，散布着许多长期被人研究的开放问题；而「如果我们用超级智能直接钻到中心」，那里可能有「正确的定义」之类的某种统一之物，所有问题都连在它上面。主持人说，他不想逐个讲解这些问题，因为那样「可能错过重点」。[240s–360s]

节目引用的《科学美国人》报道里还有一位被引述的研究者 Héctor Pastén。按主持人的转述，Pastén 的猜测——「他甚至愿意赌一两美元自己是对的」——是「他们提出了一种新的数学对象，而我们已知的整数只是它的影子」。主持人认为这是一个「让你理解我们在说什么」的好表征，但紧接着加了限定：「这只是一种简单的看法，我认为实际的现实比我们预期的要怪得多。」[240s–360s]

接下来是全片的核心类比。主持人先从手影说起：手指摆出某种形状，墙上的影子像一只狼或一只鸭子；还有那类「看起来一团乱、但墙上的影子是一个具体形象」的艺术装置；更高级的版本甚至在不同光源、不同的墙上投出两个不同的影子——同一团东西，不同的影子。你可以凑近一面墙研究影子，总结「它大概是这样运动的」，而数学里奇怪的地方恰恰是：总有东西「似乎」横跨两个领域，研究者会互相比较笔记，「这里的东西看起来有点像那里的东西，它们是不是有什么联系？」主持人说，回头看这句话「有点好笑」——显然有联系，「因为只有一个物体造成了所有这些影子」。[360s–480s]

他把这个类比推到了极处：「整个人类历史、所有的技术进步、所有的数学问题」，可能都只是在研究影子，提出一些「勉强把它们拼在一起」的假设；而现在「我们终于抬起头」，看到那些东西投出了所有的影子，「任何我们认为是数学的东西，都由这些小柱子造成并被它们完美地解释——所以你看，不再有开放问题了」。他举的例子是影子上「一道小小的光缝」：有人盯着它问「为什么会有这个缺口」，这就是一个开放问题；「但如果你直接看投出影子的那个东西，就不是开放问题了——你能看到它为什么这样。」[360s–480s]

回到 Alpöge 本人，主持人戏称他「正在速通科技树」，然后念了他认为最重要的一句话：「我们搜寻并最终找到的关键，是正确的定义。到了那一步，一切都已就绪。」主持人在这里停下来，第一次做了完整的免责声明：「请理解，我不是数学家。这些结果尚未发表，所以其中一部分是猜测，一部分是在根据墙上的几个影子去猜那个东西是什么。但我觉得，根据他所说的，我们已经把握得相当不错了。」[480s–600s]

「正确的定义」这个说法，与《科学美国人》引述者口中的「新的数学对象」指的是同一个东西——主持人强调，「我们甚至还没有一个名字」，每个人都在往它上面贴不同的标签，但它可能是「一切的底层结构」。他于是半开玩笑地提议：「我说我们叫它 the Levent 吧」，以可能发现它的人命名。紧接着他又收回：「我们仍然不知道这是真的还是不是。」至于 absolute shtuka，主持人的理解是「它有点类似，也是一个解释了很多不同领域的单元，但我认为它原本的范围也没有这么大」——也就是说，在他的叙述里，Alpöge 找到的东西可能比 absolute shtuka 这个既有概念覆盖得更广。[480s–600s]

主持人随后转述了 Alpöge 的另一段原话：「在数论里，我们都感觉到幕后某处一定有这种东西。但我想可以公道地说，真的把它拿在手里，是相当科幻的。」主持人补了一句：「不只是科幻，几乎有点诡异。」也是在这一段的末尾，他提到视频评论区里 Elon Musk 回复了某条评论「Everything is a computer.」（一切皆计算机），并称马斯克说这「正中靶心」。这是主持人对评论区内容的转述，本文未做独立核实。[480s–600s]

## 「第一次见到整数」：计算宇宙、没有形状的素数，与一份让很多人不爽的未发表论文（[600s–840s]）

对马斯克那句「一切皆计算机」，主持人先做了一个区分：「如果宇宙确实是计算机——顺便说，这不等于生活在模拟里。这只是对宇宙如何运作的一种更根本的理解。」在他看来，如果这是一个「计算宇宙」，那我们「似乎正在接近我们所处现实的 0 与 1」。他把这句话接回 Alpöge 的个人感受——主持人用了「也许他是说，就他个人而言」这样的限定——「感觉像终于第一次见到了整数」。[600s–720s]

主持人的反应是「这听起来不奇怪吗？」你以为幼儿园里用手指学会数到十就算认识了整数，其实「你根本不知道它们是什么」；你知道「二加二等于四」，却「连二和四是什么意思都不理解」。为了让自己和观众跟上这个说法，他给出了一种理解方式：几何是有「明显形状」的——一辆火车以每小时十英里朝一个方向开，你能预测它一小时后、两小时后在哪儿，沿着方程描出的线，你知道它会去哪。但数学的另一部分没有明显的形状：「为什么素数以它们的方式表现？加法和乘法为什么以它们的方式表现？」而他说，近期的很多发现正在找到「确实有一个对我们隐藏着的形状」。于是那些极难的问题，只是人们盯着影子试图弄清它的含义，而真正该研究的是投出影子的东西——「我们甚至没有它的名字。也许这个 absolute shtuka 是它的名字，或者是它的一部分，我不确定。」[600s–720s]

他说这就是他理解的「终于能见到整数」：我们终于理解了数字是什么——「或者等他发布论文的时候就会理解。而那篇论文显然……」主持人故意拖了一个尾音，下一段开头便是：「他让很多人不爽。」[600s–720s]

依据仍然是节目引用的《科学美国人》报道：Alpöge「没有发布任何他声称的结果」，而这种做法「在传统学术圈里被视为失礼（uncouth）」。这是全片对「反方」最直接的一次呈现——不是有人在数学上反驳他，而是没有人能反驳，因为可供检验的东西还没拿出来。主持人对此的态度却是欣赏：「我越是了解这个 Levent 其人，就越喜欢他。这是我的人。」他的逻辑是：如果你是天才、在做别人做不出的发现，却「至少不有一点怪」，那「你到底有没有在过日子？」这是主持人的个人趣味，不是对事件本身的评价。[720s–840s]

接着他转述了 Alpöge 的一句预言：「我当然认为，明年人们会津津有味地重访所有的定义，并飞快地把理论大厦重新搭起来。」主持人请观众想一想「我们在墙上用影子画出的所有小东西——所有的方程、所有的脚手架、我们全部的理解」，它们「只是这些影子的粉笔轮廓」，有时候我们能把它拼起来。他特意强调，这「不减损那些理解了这些假设和数学公式的人的天赋」，那是一项伟大的成就，「也许没有别的路能让我们走到今天，我们需要 AI 来迈出下一步」。[720s–840s]

主持人的结论在「伟大」与「只是影子」之间摆动：如果这是真的，那么经过几千年的科学进步，「我们直到现在才意识到，这一切都只是我们在通过影子理解世界，而我们做得不错——靠着已有的东西推断出了很多」；而如果真的存在这个 shtuka 或别的什么「投出影子的底层单元」，那么「未来一两年里，回头审视所有我们以为真的东西，并试着把它和幕后那个东西联系起来，会非常有趣」。这里的时间尺度——「明年」「一两年」——都是主持人和 Alpöge 的预期，而不是任何已排定的时间表。顺带一提，主持人说这张影子示意图他在六到十二个月前的一个视频封面上就用过，当时是为了解释 OpenAI 的一项结果。[720s–840s]

## 用影子解释 AI 为什么「看得见」：OpenAI 的实数—虚数穿插结果，与「一天一个世纪」（[840s–1080s]）

主持人说，他在六到十二个月前试图解释 OpenAI 的一项结果时，「就一直反复回到用影子来解释它这个念头」。他先给了一个很重的免责声明：「抱歉，这是一段时间前的事了，我可能记不清所有细节。」以下是他凭记忆复述的内容：模型会在实数与虚数之间来回跳跃，「穿梭进出」，在与二维平面相交的地方落下一个点；而目标——他加了「我相信」——是让这些点尽可能靠近，但又要保持某个距离。人类做到了某个程度就再也近不了了，「然后这东西出来说：不，还有一种更好的办法把这些点拉得更近」——它是靠在实数之间穿梭进出做到的。[840s–960s]

他展示的那张图，是「和 AI 一起做的，大概是 ChatGPT」。图的意思，按他的解释：地面上的网格是「我们所理解的数字现实」；如果你要把一些点放得尽可能近，但又必须相隔比如一英寸，那么这个网格就是我们能想出的最好方案。「但 AI 进来说：不，有一种办法能把它们挤得更近。」怎么做到？「在我们所理解的数字之间穿梭进出」——因为，如果它「对真正发生的事情、对真实的图景有某种直觉的把握」，它可能就更容易在我们所理解的东西与现实之间跳进跳出，把那些点拉到一起。[840s–960s]

主持人在这里把他自己的推测叠在了 OpenAI 的结果之上：在我们看来，模型「像是在某个我们不理解的多维之物里进进出出」，于是我们说「这超出了我们」；但「如果我们之所以这么难理解它，原因只是——我们又只是在看影子，而没有看投出影子的那个物体呢？」这是全片对「为什么 AI 能看到人类看不到的解」给出的唯一机制性解释，而且它本身是一个反问句，不是一个论证。需要说明的是，节目并没有交代这项 OpenAI 结果的具体问题名称、数值指标或者发表出处，「穿梭」在数学上对应什么操作也没有解释，所以本节只能把它当作「主持人用来解释 AI 直觉的一个例子」，而不是对该结果本身的转述。[840s–960s]

正是在这个例子的末尾，主持人把话题引向了 OpenAI 的 CEO：「在最近的一次访谈里，我记得 Sam Altman 说过类似的话——他等不及一个世纪的进步在一天里发生」，也就是过去需要一个世纪的科学进步在一天内完成。「我不知道。这感觉像是刚刚发生了。这可能就是。」从一项具体结果的回顾跳到「一天一个世纪」，中间没有新的证据，是主持人的情绪判断；但它为下一节的跳跃做了铺垫。[960s–1080s]

他接着给出「为什么可能就是」的理由：我们对世界的理解有多少是建立在数字之上的——计算机科学、生物学、理解蛋白质、整个数学、化学，「几乎所有东西在非常基础的层面都植根于数」，经济学也一样。他还顺带开了一个玩笑：「唯一不深植于数的是心理学和社会学——当然我完全是在开玩笑，如果你在这些领域，你是真正的科学家。」于是问题变成了：如果我们对「一、二、三是什么」的理解「缺掉了数学的一大块基础」，我们的科学理解会改变多少？[960s–1080s]

## 48 小时内的密码学研究禁令、五星系统，与「欢迎来到奇点」（[960s–1162s]）

顺着「如果数学缺了一块基础」，主持人抛出了全片第二条新闻，措辞是「我想，在过去 48 小时内，Anthropic 修改了服务条款，你我这样的用户不能再用 Claude 做密码学研究」。主持人说他看到「很多关于这些实验室到底发现了什么的传闻」，以及很多人在预测：这对加密、对安全意味着什么？什么会被打破？「这些方法是不是比那些方法更安全？」他马上补了一句：「但如果——我们还是没有完全理解数学是什么呢？」[960s–1080s]

为此他把影子类比搬到了加密上：「假如某位世界级专家说，看这道影子，它可能不适合加密；但看这边这道影子，它是万无一失的、安全的——你看这两道影子离得多远，这道影子和那道完全不相关。」而 AI 看了之后的反应，按主持人的说法是：「不，老兄，你只要移动这块东西，两道影子就一起动，因为是同一块东西投出了两道影子。你以为是两道影子，因为你是只猴子。」这段话的含义是：加密安全性所依赖的「两个难题互不相关」的直觉，可能只是同一个底层对象的两道投影。这是主持人的类比，节目没有点名任何具体加密方案。[960s–1080s]

把这段话与本站近期的报道对照阅读会更清楚其位置：本频道此前一期解读过 Anthropic 触发密码学紧急评审小组（CIRG）的事件（[站内 2026-12-02 文章](https://inkeast.github.io/MessageDaily/posts/2026-12-02-wes-roth-anthropic-cirg-cryptography-lattices/)），每日简报则整理过 OpenAI/Anthropic 联合声明与 NSA 收紧研究的消息（[站内 2026-12-10 文章](https://inkeast.github.io/MessageDaily/posts/2026-12-10-ai-daily-brief-openai-anthropic-joint-statement-nsa-secret-regulation-crypto-wars/)）；至于「RSA 是否已被破解」，本站转述的口径是「未被破解、是量子捷径」（[站内 2026-12-06 文章](https://inkeast.github.io/MessageDaily/posts/2026-12-06-two-minute-papers-claude-lattice-quantum-shortcut-not-rsa-break/)）。本期节目没有提供条款原文、生效时间或任何密码学细节，「48 小时」也带着「我想」两个字，这些都需要以 Anthropic 的官方政策页面为准。

影子类比之后，主持人说「如果这还不够，AI 还被用于……」，下一句的答案是：发现一个「仅有 429 光年远」的五星系统。他自己替观众问出了那个显然的问题：「三体问题怎么办？这东西是稳定的，还是会直接炸开、飞到宇宙的各个角落？」答案是「显然不会」；而原因，按他的原话，是「因为俄罗斯套娃」。这是主持人的玩笑式解释，节目没有给出轨道共振、嵌套层级之类的任何机制，也没有说明是哪个团队、哪项观测。[1080s–1162s]

然后是全片的宣告：「如果你还没意识到，我想欢迎你来到奇点。快讯：它已经开始了，你就在其中。」主持人给出了他自己的定义：奇点是「科学进步的速度快到很难预测接下来会发生什么、甚至很难理解它」。这个定义比通常的「技术奇异点」口径更宽，也更主观——它描述的是一种感受，而不是一个可测量的阈值。[1080s–1162s]

他随即承认自己也没有准备好：「我经营这个频道好几年了，一直说 AI 会彻底改变我们对一切的理解——对宇宙、对科学、对数学。但我得说，我没准备好迎接这个。」他用一个对话概括了这种感受：如果某个伟大的 AI 超级智能问你「你知道数字是什么吗？」你会说「当然，一、二、三」，而它说「不，不，差得远」。「这个，我没有预料到。」[1080s–1162s]

结尾是一句带着自嘲的判断：「我认为这可能是人类文明史上最大的发现周——并且会一直保持这个头衔，至少到下周。到那时，下周会成为科学进步最大的周。至少再下一周之前是。以此类推。系好安全带。」这句话既是对本期内容的定性，也是对「每周都在刷新认知」这种节奏的调侃；它提醒读者，本期节目里所有「最大」「不朽」「奇点」的措辞，都出自一个把自己也置于观众位置的讲解者之口。

## 这期节目意味着什么

从行业角度看，这期视频记录的是一种「叙事先于论文」的传播结构：一篇用 claims（声称）措辞的杂志标题、一份尚未发表的结果、一条评论区的回复，在一两天内被组织成「史上最大发现」的故事，并与服务条款的变更、一项天文发现并置在同一期视频里。对 AI 行业而言，真正值得跟踪的不是故事本身，而是它依赖的三个可检验节点：Alpöge 所称的结果是否以可读形式发布、是否经同行评审与独立复现；Anthropic 的使用政策是否确有针对密码学研究的限制、表述为何；以及「AI 能看到影子背后的物体」这种解释，能否在下一个具体问题上被独立验证。三个节点中任何一个落空，这期节目的「奇点已开始」就只是一个讲解者的感受，而不是行业的转折。

对读者来说，本期最有用的不是结论，而是一个提醒：我们对「两个难题互不相关」「某个方法万无一失」的信心，建立在当前对数字的理解之上；如果这个理解真被扩展，安全假设需要重审——但这只有在论文出现之后才成立。在此之前，合理的姿态是把「影子」当作一个待验证的隐喻，把每个「最大」「不朽」「奇点」都还原为说话者的判断，并对照本站已整理的 CIRG 评审、NSA 收紧研究与「RSA 未被破解」等口径，分辨哪些是已发生的事实、哪些是预测、哪些只是类比。

## 行业机制与启发

**链条一：未发表的主张 → 媒体标题 → 创作者放大**

- 变化/信号：《科学美国人》报道 Alpöge 声称「toppled several of math's most famous problems」，同篇写明他「未发布任何结果」，这在传统学界「被视为失礼」[120s–240s]、[720s–840s]；主持人在录完之后补录的引子里把它定为「若为真，可能是史上最大发现」[0s–120s]。
- 直接原因：AI 辅助下的研究结果以「先说、后发」的方式进入公共视野，绕过了同行评审的时间尺度；主持人转述的「这让很多人不爽」正是学界对这一顺序的反应 [720s–840s]。
- 谁获得/失去什么：研究者获得关注度与「名字写进数学书」的叙事；公众提前获得兴奋；学界失去可验证性；内容创作者获得流量（推断，依据是主持人自己在补录引子里承认「录完才反应过来」）。
- 二阶影响：若结果迟迟不发布或与叙述不符，「AI 解决数学」的整体叙事会连带受损；反之若发布并复现，数论教材与「定义优先」的工作方式都会被重写（推断）。
- 未来观察指标：论文或预印本是否发布、是否经同行评审、是否有独立复现；《科学美国人》是否跟进；Alpöge 所说「明年重访所有定义」是否在实际发生 [720s–840s]。
- 对读者的启发：读任何「解决了 X」的标题，先找文档，再找评审，最后才找解读视频。

**链条二：服务条款收紧密码学研究 → 安全假设重审**

- 变化/信号：主持人称「过去 48 小时内」Anthropic 修改服务条款，用户不能再用 Claude 做密码学研究，并称坊间有很多「实验室到底发现了什么」的传闻 [960s–1080s]。
- 直接原因：主持人暗示条款变更与实验室内部发现有关，但这是他的推测，节目没有提供条款原文或时间证据 [960s–1080s]。
- 谁获得/失去什么：实验室降低被滥用风险与政策压力（推断）；外部研究者失去一个研究工具；安全社区与普通用户面临「加密是否仍然安全」的不确定性。
- 二阶影响：主持人的影子类比指出了一种可能——加密所依赖的「两个难题互不相关」可能只是同一对象的两道投影 [960s–1080s]；这与本站此前整理的 Anthropic 触发 CIRG、NSA 收紧研究形成政策联动（见正文互链）。
- 未来观察指标：Anthropic 使用政策的更新记录与措辞；CIRG 类评审的后续；NSA 相关规定；密码学界是否出现公开的「相关性」分析。
- 对读者的启发：安全论证应建立在可验证的归约上，而不是「看起来不相关」；在没有新证据前，不必因一条传闻迁移系统，但应知道迁移路径。

**链条三：「AI 为什么看得见」→ 定义先于努力**

- 变化/信号：主持人回顾 OpenAI 的一项结果——模型在实数与虚数之间穿梭，把人类无法再靠近的点排得更近；他同时声明「可能记不清细节」[840s–960s]。
- 直接原因：主持人的解释是 AI 对「真实图景」有某种直觉把握，不受人类的「影子」框架约束——这是推测，节目没有给出数学机制 [840s–960s]。
- 谁获得/失去什么：掌握 AI 工具的研究者获得新的探索路径；依赖旧定义体系的教材、课程与评审标准可能需要重写（Alpöge：「明年人们会津津有味地重访所有定义」[720s–840s]）。
- 二阶影响：若「正确的定义」成立，跨领域问题可能被统一处理，学科边界随之模糊；人类「靠影子推断」的历史被重新叙述为一种了不起但有限的过渡 [720s–840s]（推断）。
- 未来观察指标：是否有其他实验室或研究者报告类似的「跨定义」结果；定义重述工作是否真实发生；主持人所引的 Sam Altman「一天一个世纪」能否在具体领域量化 [960s–1080s]。
- 对读者的启发：一个问题长期卡住时，先怀疑「定义」而不是「努力不够」——但任何新定义都要等验证之后再采用。

**链条四：「奇点已开始」的情绪 → 可测指标**

- 变化/信号：主持人在片尾宣告「欢迎来到奇点，它已经开始了」，并给出个人定义「科学进步快到很难预测下一步、甚至很难理解」；「最大的发现周，至少到下周」[1080s–1162s]。
- 直接原因：短期内多个领域（数学主张、密码学政策、天文发现）的消息密集出现，叠加成一个「一切都在变」的感受（推断）。
- 谁获得/失去什么：观众获得参与感，也承担误判风险；创作者获得叙事张力，但承担「下周就被忘记」的风险。
- 二阶影响：读者对「突破」的阈值抬高，对后续新闻要么脱敏、要么过度反应（推断）。
- 未来观察指标：能否把「奇点感受」替换为可测指标——论文产出与评审周期、政策变更频率、跨领域结果的复现速度。
- 对读者的启发：用可测指标替代情绪标签；当有人说「史上最大」时，先记下日期，一个月后回来对照。

## 参考来源

- 节目页：Wes Roth，「AI JUST broke reality...」，[https://www.youtube.com/watch?v=u-T9f3k7xoI](https://www.youtube.com/watch?v=u-T9f3k7xoI) （YouTube 页面日期 2026-12-09，时长 1162 秒）。主持人与嘉宾身份、官方章节均按该页面的视频简介与章节信息核对。
- 节目引用的《科学美国人》（Scientific American）报道：标题为「Anthropic researcher claims to have toppled several of math's most famous problems」，正文引用了 Héctor Pastén 的猜测并写明 Alpöge「未发布任何结果」。本站未获取该报道原文链接，文中引述均以节目转述为准。
- 站内互链（均已确认目标文章存在）：
  - 站内对 Alpöge 与 Claude 证明黎曼假设的整理：[https://inkeast.github.io/MessageDaily/posts/2026-11-25-matt-berman-ai-solve-mathematics/](https://inkeast.github.io/MessageDaily/posts/2026-11-25-matt-berman-ai-solve-mathematics/)
  - 本频道此前对 Anthropic 触发密码学紧急评审小组（CIRG）的解读：[https://inkeast.github.io/MessageDaily/posts/2026-12-02-wes-roth-anthropic-cirg-cryptography-lattices/](https://inkeast.github.io/MessageDaily/posts/2026-12-02-wes-roth-anthropic-cirg-cryptography-lattices/)
  - OpenAI/Anthropic 联合声明与 NSA 收紧研究的报道：[https://inkeast.github.io/MessageDaily/posts/2026-12-10-ai-daily-brief-openai-anthropic-joint-statement-nsa-secret-regulation-crypto-wars/](https://inkeast.github.io/MessageDaily/posts/2026-12-10-ai-daily-brief-openai-anthropic-joint-statement-nsa-secret-regulation-crypto-wars/)
  - 「RSA 未被破解、量子捷径」：[https://inkeast.github.io/MessageDaily/posts/2026-12-06-two-minute-papers-claude-lattice-quantum-shortcut-not-rsa-break/](https://inkeast.github.io/MessageDaily/posts/2026-12-06-two-minute-papers-claude-lattice-quantum-shortcut-not-rsa-break/)
- 文中所有嘉宾口径均为对话中的陈述（本期为单人讲解，即主持人自述），本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| It's Lavin Alpoji. | It's Levent Alpöge. | 视频简介与 Scientific American 标题中的人名 Levent Alpöge（数论学家） |
| back to Levent Alpoji, who's | back to Levent Alpöge, who's | 同上（Alpöge） |
| this Levant person | this Levent person | 同上（Levent） |
| Abuja has not released | Alpöge has not released | 同上（Alpöge） |
| an absolute stuka or stuki | an absolute shtuka or shtukas | 术语写法 shtuka（视频简介与章节标题 absolute shtukas；俄语 штука「东西」） |
| a plausible candidate notion of absolute stuky | a plausible candidate notion of absolute shtukas | 同上（Alpöge 原话中的 absolute shtukas） |
| Stuky is like a bunch of things. Stuka is just one thing. | Shtukas is like a bunch of things. Shtuka is just one thing. | 同上（复数 shtukas / 单数 shtuka） |
| The absolute Stukey thing here | The absolute shtuka thing here | 同上 |
| if there is indeed this shstuka | if there is indeed this shtuka | 同上 |
| Jerry Chech assumed generalized Riemann hypothesis. | Assume the generalized Riemann hypothesis. | 语境：转写疑似；主持人在念 Alpöge 列出的成果（假设广义黎曼假设成立则得到 ABC 猜想、effective Roth 等），原话疑为「假设 GRH」，按语境改写 |
| Dr. Alex Weisner Gross | Dr. Alex Wissner-Gross | 公开姓名拼写 Alexander Wissner-Gross（物理学家、Moonshots 播客共同主持） |
| Hector Pasten | Héctor Pastén | 数论学家公开姓名写法 Héctor Pastén（智利大学），Scientific American 引述对象 |
| considered uncoof in traditional | considered uncouth in traditional | 英语 uncouth（失礼的），转写误听 |
| Sam Altman, I believe he said some. | Sam Altman, I believe he said some | 跨段断句：下段首为 Thing like，原文为 said something like |
| Thing like she can't wait | thing like he can't wait | 同上（跨段续句）；所指为 Sam Altman，代词按语境改为 he |
| So here's Lavin, and so he's explaining | So here's Levent, and so he's explaining | 上下文指 Levent Alpöge（数论学家，《科学美国人》标题与视频简介中的人名）；已校正的 It's Lavin Alpoji / back to Levent Alpoji 为同一人，此处为其简称 |
| Maybe this absolute stuky thing | Maybe this absolute shtuka thing | 术语 absolute shtuka（视频简介与章节标题 absolute shtukas；俄语 штука「东西」）；已校正的 a plausible candidate notion of absolute stuky 为同一术语 |
| he was working on Navier Stokes. | he was working on Navier–Stokes. | 方程公开写法 Navier–Stokes（纳维-斯托克斯方程），ASR 省略连接号 |
| How was able to do it by kind of weaving | How was it able to do it by kind of weaving | 语法：主语 it 指代上一句的 the model（there's an even better way ... by weaving），ASR 漏掉 it |
| where it intersected with this two D plane | where it intersected with this 2D plane | 「二维平面」的通行写法 2D plane，ASR 写成 two D；统一写法 |
| Why does it behave that it does? | Why does it behave the way that it does? | 紧接前句「Why do prime numbers behave the way that they do?」的平行句式，ASR 漏词 |
| who's just like speed running the tech tree | who's just like speedrunning the tech tree | 游戏术语 speedrunning（速通）的通行拼写 |
| He pointed the thing instead. | He pointed at the thing instead. | 语境：前句「We were just studying the shadows. He pointed ___ the thing instead」，ASR 漏掉介词 at（按上下文推断） |
| some world's you know expert is saying | 保留原文 | 保留原文；疑为 some world-class expert 或 some world expert，无法确认 |
| the thing that casts the shadows that we know existed | 保留原文 | 保留原文；疑为 that we now know existed，两种读法均可成立，无法确认 |
| the Levent or something | 保留原文 | 主持人玩笑式提议的命名，保留原文 |
| Russian nesting dolls | 保留原文 | 主持人对五恒星系统稳定性的通俗解释，保留原文 |

## 转写原文（修正版）

[0s - 120s]

All right, we have to talk about what Anthropic just released, because if it is true, then it very well could be the biggest discovery of all time. So you've heard of math before and numbers, right? You know geometry, algebra, calculus. There's statistics, probabilities. There's set theory, and often these numbers behave in a way we don't fully understand. It's obvious there's some patterns to them. It's obvious that they're related somehow. But what if everything that we think of as numbers, everything that we think of as the different math fields, that they're just shadows? So here's some field of math that we're studying, right? And slowly we're piecing together how it works. And here's yet another field of mathematics, or at least it's a field that we think is completely different from the other one. What Anthropic's new research is suggesting. And again, this is a developing story. The full set of documents have not been released as of this recording. But what it might be suggesting is that our entire understanding of math and numbers are just shadows, and that there may be this thing for which we don't have a word for. That's the core of math, numbers, and everything. If we understand what that is, all of the open problems that we've been struggling with for centuries, they're effectively gone. They're effectively solved. They may not have been problems to begin with. We thought they were problems because we were looking at the shadow of the thing instead of at the thing, and it might explain why AI might be effortlessly able to solve these problems that we thought were insurmountable because we didn't know, and still don't. We don't know what numbers are. Anyways, this didn't hit me in full until I was done recording the video. So here's the video. Don't miss this. This might be, you know, not just a big deal. This might be the biggest deal ever. Well, ready or not, AI is back to just break everything we thought we knew about the.

【译】好，我们得聊聊 Anthropic 刚刚发布的东西，因为如果它是真的，那它很可能是有史以来最重大的发现。你听说过数学和数，对吧？你知道几何、代数、微积分。还有统计学、概率论。还有集合论，而且这些数的行为方式常常让我们无法完全理解。显然它们有某些规律。显然它们之间以某种方式相互关联。但如果我们认为是数的一切、我们认为是各个不同数学领域的一切，都只是影子呢？比如说，这是我们正在研究的某个数学领域，对吧？我们在慢慢地拼凑出它是怎么运作的。而这里是另一个数学领域，或者至少我们认为它和前一个领域完全不同。Anthropic 的新研究正在暗示的是——再强调一次，这是一个还在发展中的事件，截至本次录制时，完整的文件集尚未发布——它可能暗示的是，我们对数学和数的整个理解都只是影子，而可能存在某种我们没有词语来称呼的东西。那才是数学、数和一切的核心。如果我们明白了那是什么，那么所有我们几百年来苦苦挣扎的未解难题，它们实际上就消失了。它们实际上就被解决了。它们可能从一开始就不是问题。我们以为它们是问题，是因为我们一直在看那个东西的影子，而不是那个东西本身，而这也许能解释为什么 AI 可能轻而易举地解决这些我们曾认为不可逾越的问题——因为我们不知道，而且现在仍然不知道。我们不知道数是什么。总之，直到我录完这个视频，这件事才完全冲击到我。所以这就是视频。别错过这个。这可能，你知道，不只是件大事。这可能是有史以来最大的事。好吧，无论你准备好没有，AI 又回来打破我们所知的关于这个——

[120s - 240s]

Universe. Remember the Riemann hypothesis from a few weeks ago? That was nothing. In fact, all of the amazing math problems that have been solved by AI in the last few months—well, all of that might have been meaningless because in the last 24 hours, somebody said that they found a solution that solves maybe potentially all problems. In other words, what if all of the biggest open problems in math weren't actually problems, but rather us not understanding what numbers were? That there might be this mythical thing that mathematicians have only dared to imagine, called an absolute shtuka or shtukas, depending on what you're trying to say. And if it exists, it'll kind of just collapse everything that we didn't understand into one single simple theory that will explain everything. Here's the Scientific American headline: Anthropic researcher claims to have toppled several of math's most famous problems. And that's underselling it just a little bit. Can you imagine being that guy that proved the Riemann hypothesis like last month, and then a few weeks later, somebody else comes out and they're like, "Oh yeah, well I just solved everything." I wonder how that person feels right now. Oh wait, no, it's the same guy. It's Levent Alpöge. Love him or hate him, the man is now pretty much immortal. You get it, right? His name will be in the history books and the math books and every book like forever. So he was working on Navier–Stokes. OpenAI beat him to the punch. Then he dropped the proof to Riemann hypothesis, and now it's this. So here's Levent, and so he's explaining the different things that they've made breakthroughs on. Assume the generalized Riemann hypothesis. Now we have ABC, effective Roth, which interestingly is my middle name and last name, and a bunch of other stuff that I won't pretend to understand. But I think if this is heading to where I think this is heading, is that kind of those things in themselves will become kind of meaningless and not really relevant because it sounds like what he's finding is some sort of a unified thing.

【译】——宇宙的一切。还记得几周前的黎曼假设吗？那根本不算什么。事实上，过去几个月里 AI 解决的所有那些了不起的数学难题——好吧，这一切可能都没有意义，因为在过去 24 小时里，有人说他们找到了一个解决方案，也许有可能解决所有问题。换句话说，如果数学中所有最大的未解难题其实根本不是问题，而只是我们没理解数是什么呢？如果存在某种数学家们只敢想象的神迹般的东西，叫做 absolute shtuka（绝对 shtuka）或者 shtukas，取决于你想怎么说。而如果它存在，它就会把我们不理解的一切坍缩成一个单一的简单理论，解释一切。这是《科学美国人》的标题：Anthropic 研究员声称推翻了数学中几个最著名的问题。而这其实还有点低估它了。你能想象吗，当那个上个月刚刚证明了黎曼假设的人，几周之后另一个人出来说"哦对，我刚刚把一切都解决了"。我想知道那个人现在是什么感受。哦等等，不，是同一个人。是 Levent Alpöge。爱他也罢恨他也罢，这个人现在基本上是不朽的了。你懂的，对吧？他的名字会载入史册、载入数学书、载入每一本书，永远。所以他之前在研究纳维-斯托克斯方程。OpenAI 抢先了他一步。然后他抛出了黎曼假设的证明，现在是这个。所以这是 Levent的视频，他在解释他们取得突破的各项内容。"假设广义黎曼假设成立。现在我们有了 ABC、有效 Roth 定理——有趣的是，Roth 正好是我的中间名和姓——还有一堆我不会假装能理解的其他东西。"但我觉得，如果这件事正在朝我想的方向发展，那就是这些东西本身会变得没什么意义、不太相关，因为听起来他找到的似乎是某种统一的东西。

[240s - 360s]

That's just going to solve all of them. It's like if you imagine somebody over here is doing a one puzzle, and somebody over here is doing a different puzzle, and there's some other puzzle over here, and everybody's doing their own puzzle, and everybody's calling it the ABC, and these called it the XYZ. Everybody's calling it after themselves. What this might be saying is that no, it's just one big puzzle. It's all just one thing. You guys only focus on a tiny sliver of it, and you're saying this is our own little special thing. No, it's just one thing across the board. We just didn't define what we were working on correctly. Like we misunderstood what math is. One of the things that he said he found is a plausible candidate notion of absolute shtukas, which I haven't heard that term before. I looked it up. I was surprised to find that that's Russian slang. Shtukas is like a bunch of things. Shtuka is just one thing. I was trying to figure out how to explain this best, but Dr. Alex Wissner-Gross, I think, did it beautifully with this illustration. And he is, I believe, that person on the podcast with Peter Diamandis, very smart fellow, physicist, computer scientist, entrepreneur. He's the co-host of Moonshots. But I think this kind of illustrates it perfectly, right? You got this little world that we're looking at, and there's a lot of these different puzzles or different open problems that people have been working on for a long, long time. And that's why I don't want to necessarily go in and kind of go through every single one of them because that might be missing the point. Because if we just drill to the center with super intelligence, right, there might be some the right definition blah. There might be something that kind of unifies everything. If we figure out what that thing is, these are all just connected to it. Part of that Scientific American article, they quoted a researcher, Héctor Pastén. Pasten says that his guess, and he would go as far as to bet a dollar or two that he's correct, is that they came up with a new mathematical object, and the whole numbers, as we know them, are just a shadow of that. So I think this is a great kind of representation just to get your mind wrapped around what we're talking about. This is kind of a simple way of looking at it, but I think that the actual reality is much weirder than what we anticipate.

【译】而那个东西就会把它们全部解决。这就好比，你想象这边有个人在拼一个拼图，那边有个人在拼另一个拼图，这边还有一个别的拼图，每个人都在拼自己的拼图，每个人都说这是 ABC，那些人则称之为 XYZ。每个人都用自己的名字来命名它。而这可能是在说：不，其实只有一个大拼图。它全部只是同一个东西。你们只是各自盯着它的极小一片，然后说这是我们自己专属的小玩意儿。不，从头到尾它就只是一个东西。只是我们没有正确地定义自己研究对象罢了。就像我们对数学是什么理解错了。他说自己发现的东西之一，是一个关于 absolute shtukas 的合理候选概念——这个词我以前从没听过。我查了一下。我惊讶地发现那是俄语俚语。Shtukas 像是一堆东西。Shtuka 则只是一个东西。我一直在想怎么把这件事解释得最好，但我觉得 Alex Wissner-Gross 博士用这张图解释得非常漂亮。而且我相信，他就是和 Peter Diamandis 一起做播客的那个人，非常聪明的家伙，物理学家、计算机科学家、企业家。他是 Moonshots 的联合主持人。但我觉得这幅图把它诠释得很完美，对吧？你看到我们正在看的这个小世界，里面有很多人们长期以来一直在研究的不同的谜题或不同的未解问题。这也是为什么我不打算挨个把每一个都过一遍，因为那可能就偏离重点了。因为如果我们用超级智能直接钻到中心去，对吧，那里可能会有某个——什么「正确的定义」之类的。可能会有某种把一切统一起来的东西。如果我们弄明白那个东西是什么，这些全都是与它相连的。《科学美国人》那篇文章里有一部分引用了一位研究员 Héctor Pastén 的话。Pastén 说，他猜——而且他愿意为自己是正确的赌上一两美元——他们提出了一种新的数学对象，而我们所知的整数只是它的影子。所以我觉得这是一个很好的示意图，能帮你的大脑理解我们在说什么。这只是一种比较简单的看法，但我认为真实情况比我们预想的要离奇得多。

[360s - 480s]

Because you can imagine, I'm sure people have seen these shadow puppets, right? You you hold your fingers a certain way, and the shadow on the wall resembles a wolf or duck or whatever. And I'm sure we've seen these pieces of art where you have this kind of jumbled mess, but the shadow on the wall looks like a specific thing. And in fact, some more kind of advanced versions of this, they might even have two different shadows on sort of two different walls, different light sources. So the same sort of blob casts different shadows. And so what you can do is you can come up to the shadow and start studying it and say, hmm, okay, so this is how it sort of behaves. This is sort of how it functions. And what's weird about math is there's often been these like things that seem like they connect between two different areas or disciplines in math. Researchers would look at it and say, hmm, this kind of seems to overlap with this over here. Is there some connection? Which is kind of funny, kind of hilarious, really, looking back at it. Is there some connection? So I hope you understand what I'm saying here, right? So some researchers are studying this area. Some are studying this area of the shadows. Some are studying like this. Some are studying this. They're kind of comparing notes. They're like, oh, sometimes you know something here looks like something here. I wonder if these two things are somehow related. And looking at this, yeah, obviously they are related. They are related because there's just one object that creates all of these things, all these shadows. And so all of human history, all the technological progress, all the math problems, may be that the case was it was just us studying these shadows and forming various hypotheses that somehow held it together. But they were more like observation of the shadows and trying to piece it together. Like, could we explain it this way or could we explain it that way? And now after all this time, we finally kind of look up and we're like, oh, you see those things? They cast all of the shadows. Anything that we think of as math is caused by and perfectly understood by these little columns. So you see how there's no more open problem.

【译】因为你可以想象——我相信大家都见过手影戏，对吧？你把手指摆成某种姿势，墙上的影子就像一匹狼、一只鸭子或别的什么。我也相信我们都见过这类艺术作品：一团乱七八糟的东西，但墙上的影子看起来却像某个具体的东西。而且事实上，一些更高级的版本，甚至会在两面不同的墙上、用不同的光源投出两个不同的影子。所以同一团东西能投出不同的影子。于是你能做的就是走近影子，开始研究它，说：嗯，好，它大概是这样运作的。它大概是这样的功能。而数学的奇怪之处在于，经常会有一些似乎连接着数学里两个不同领域或学科的东西。研究员们看着它会说：嗯，这个好像和那边那个有点重叠。是不是有什么联系？回头看，这其实挺好笑的，真的很搞笑。「是不是有什么联系？」所以我希望你们明白我在说什么，对吧？一些研究员在研究这个区域。一些在研究影子的这个区域。有些是这样研究的。有些是那样研究的。他们在互相比较笔记。他们说，哦，有时候你知道这边的东西看起来像那边的东西。我想知道这两者是不是有什么关联。而看着这幅图，是啊，它们显然是有关联的。它们有关联，是因为只有一个物体创造了所有这些东西、所有这些影子。所以整个人类历史、所有的技术进步、所有的数学问题，可能情况就是——我们一直在研究这些影子，并提出各种能把它们勉强拼在一起的假设。但那些更像是对于影子的观察，试图把它拼凑起来。比如，我们能不能用这种方式解释它，或者用那种方式解释它？而现在，过了这么久，我们终于抬起头来，然后说，哦，你看到那些东西了吗？它们投出了所有的影子。任何我们认为是数学的东西，都是由这些小柱子产生、并被它们完美解释的。所以你看，这样一来就不再有什么未解问题了。

[480s - 600s]

Right, because maybe one person is looking at the shadows, going, "Why does it, you know, fall this way? And this shadow falls this way. Why is there this like a little gap of light? That's an open problem, right? But it's not an open problem if you just look at the thing that's casting the shadow. You're like, no, I can see why it's doing that. Look, okay. So really fast, back to Levent Alpöge, who's just like speedrunning the tech tree here. But here's what he says, and this is the important thing, I think. The key thing searched for and eventually found was the right definition. At which point everything was ready. So please understand, I'm not a mathematician. These results haven't been published, so some of this is guesswork. Some of it is trying to figure out what the thing is based on some shadows on the wall. But I feel like we have a pretty good grip on what it is based on what he's said. The point being is there's some central thing, right? So he calls it the right definition. The Scientific American quote. So that person called it a new math object. So the point is, we don't really even have like a name for this thing. So everybody's kind of attaching different names, but it might be kind of the underlying structure of every. I say we call it the Levent or something like that after the person that maybe discovered it. We still don't know if this is real or not. The absolute shtuka thing here, even that, it's kind of similar because it's sort of this one unit that explains a lot of different areas. But I don't think that even originally had the same scope as this. But the point is, it sounds like he found the right definition, the thing that casts the shadows that we know existed. We were just studying the shadows. He pointed at the thing instead. That thing explains all the shadows everywhere. Any shadow that you've ever imagined or seen, all of it everywhere, is explained by that thing that's casting the shadow. So he continues. In number theory, we all felt some such thing must be behind the scenes somewhere. But I think it's reasonable to say it's quite sci-fi to actually have in hand, which doesn't feel a little bit sci-fi, a little bit eerie almost. By the way, somewhere here in the comments, Elon Musk makes an appearance, answering to somebody's comment. Everything, everything is a computer. Elon Musk says that's spot on, bullseye. If the universe.

【译】是啊，因为也许有个人正盯着影子说："为什么它，你知道，会这样落下来？而这个影子又那样落下来？为什么这里有一道小小的光缝？"这是个未解问题，对吧？但如果你直接看那个投出影子的东西，它就不再是未解问题了。你会说，不，我能看出它为什么会那样。看，就这样。好，很快地说回 Levent Alpöge，他这简直就是在飞速点满科技树。但他是这么说的，而且我认为这是关键所在。被寻找并最终找到的关键东西，是那个正确的定义。到了那一步，一切都已就绪。所以请理解，我不是数学家。这些结果还没有发表，所以其中一部分是猜测。一部分是试图根据墙上的某些影子来推断那个东西是什么。但我觉得，根据他所说的，我们已经相当好地把握住了它是什么。重点是，存在某个中心的东西，对吧？他把它称为「正确的定义」。《科学美国人》的那段引述——那位研究员把它称为一种新的数学对象。所以重点是，我们甚至根本还没有一个名字来称呼这个东西。所以大家都在给它贴上不同的名字，但它可能是万物的底层结构。我说我们不如就叫它「Levent」之类的，以可能发现它的那个人的名字命名。我们仍然不知道这是不是真的。这里的 absolute shtuka 那个概念，即便如此，也有些类似，因为它是某种能解释很多不同领域的单一单元。但我不认为它原本就有与这个同等的范围。但重点是，听起来他找到了那个正确的定义，那个投出影子的东西，我们知道影子是存在的，只是我们一直在研究影子。他指向的却是那个东西本身。那个东西解释了各处的所有影子。任何你曾经想象过或见过的影子，所有的一切、在所有地方，都由那个投出影子的东西解释。所以他继续说道："在数论中，我们都感觉到某个这样的东西一定在幕后某处。但我认为，可以说真正把它握在手里是相当科幻的"，这感觉起来不只是有点科幻，简直有几分诡异。顺便说一下，就在这附近的评论区里，Elon Musk 露面了，回复了某人的评论。（那条评论说）"一切、一切皆计算机。"Elon Musk 说那句话说得很准，正中靶心。如果宇宙——

[600s - 720s]

Is indeed a computer, which, by the way, that's not the same thing as living in a simulation. That's just a more fundamental understanding of how the universe functions. If this is a computational universe, and it seems like we might be getting down to the ones and zeros of the very like reality in which we exist. Again, maybe he's saying personally, it feels like finally being able to meet the integers for the first time. Doesn't that sound weird, right? Like integers, like can you count to ten on your fingers? You thought you learned that in kindergarten. You had no idea what they even were, right? You think that two plus two equals four. You don't even understand what two or four mean. By the way, just in case this is kind of confusing, here's how I'm sort of understanding what they're talking about here. In geometry, there's a certain progression. There's certain charts that kind of like makes sense. We can predict where they go, right? So if you kind of trace this line, and based on this equation, you kind of know where it's going to be. If a train is going 10 miles an hour into one direction, where is it going to be after one hour? After two hours, we can predict that there's this kind of geometric progression. In other words, geometry has this kind of shape, this obvious shape. But parts of math don't have obvious shapes. Why do prime numbers behave the the way that they do? Why does addition and multiplication? Why does it behave the way that it does? And a lot of the recent discoveries, they're kind of finding that yeah, there is a shape that is kind of hidden from us. And all of our various open problems, these incredibly difficult problems, that is just people kind of looking at these shadows and trying to figure out what they mean. Whereas the reality is there's something that's casting them, and we should like study that instead. But we didn't even have a name for it. Maybe this absolute shtuka thing that could maybe that was like a name for it, but or some part of it, I'm not sure. But the point is like we didn't know that it even existed. So that's what I'm understanding what he means by it feels like being able to meet the integers. We finally understand what numbers are, or we will when he releases the paper, which apparently.

【译】——确实是一台计算机——顺便说一下，这和活在模拟假说里不是一回事。那只是对宇宙如何运作的一种更根本的理解。如果这是一个计算宇宙，而且看起来我们可能正在触碰到我们所存在的这个现实的 0 和 1。再说一次，他也许是在说，就他个人而言，这感觉像是终于第一次见到了整数。听起来很怪，对吧？整数，就像——你能用手指头数到十吗？你以为你在幼儿园就学会了这个。你根本不知道它们到底是什么，对吧？你以为二加二等于四。你甚至不明白二或四是什么意思。顺便说一下，万一这有点让人困惑，以下是我大致理解他们所谈内容的方式。在几何学中，有一种特定的演进。有一些看起来挺有道理的图表。我们可以预测它们的走向，对吧？所以如果你沿着这条线描下去，根据这个方程，你大致知道它会到哪里。如果一列火车以每小时 10 英里的速度朝一个方向行驶，一小时后它会在哪里？两小时后呢？我们可以预测出有一种几何式的演进。换句话说，几何学有这种形状，这种显而易见的形状。但数学的某些部分并没有显而易见的形状。为什么素数会以它们那样的方式表现？为什么加法和乘法？为什么它们会是这样的表现？而最近的很多发现，人们有点发现，是啊，确实存在一种对我们隐藏起来的形状。而我们所有各种各样的未解问题，这些难以置信地困难的问题，那不过是人们在看这些影子，试图弄明白它们的含义。而现实是，有某种东西在投出它们，我们应该去研究那个东西才对。但我们甚至没有给它一个名字。也许这个 absolute shtuka的东西——可能那就是它的名字，或者它的一部分，我不确定。但重点是，我们甚至不知道它存在。所以这就是我所理解的、他说的「感觉像终于能见到整数」的意思。我们终于理解数是什么了——或者等他发表论文时就会理解，而显然——

[720s - 840s]

He's making a lot of people mad. In the Scientific American article, they said that Alpöge has not released any of the results he is claiming, a practice considered uncouth in traditional academic circles. By the way, the more and more I learn about this Levent person, the more and more I like him. This is my people. I feel like if you're like very gifted, if you're a genius and you're doing all sorts of this amazing discovery that other people can't, and you're not at least a little bit weird, are you even living your life? If you're not a little bit crazy, then what even is the point? Anyways, he's saying that certainly. I think next year people will have fun revisiting all definitions and flying through the theory building. Which, if you think about it, like think about like all of the stuff, all of these little things that we drew on the wall with the shadows, like all the equation, like all the scaffolding, like all of our understanding. Those are just like chalk outlines of these little shadows that we're trying to piece together. And sometimes we were able to piece them together. This does not take away from the genius of people that were able to understand all of these hypotheses and mathematical formulas. Like it was a great achievement, and maybe there was no other way for us to get to this point in time. We needed AI to take us to that next step. But if this is true, if this is correct, then we're only now, right, thousands of years of scientific progress. We're only now realizing that okay, all this stuff is us just trying to understand the world through shadows, and we did a great job. We were able to infer to figure a lot of stuff out, like we did a good job with what we've had. But now, if there is indeed this shtuka or whatever, some underlying unit that's actually casting the shadow, that's sort of the real thing that explains how all this works. Well, then imagine how interesting it's going to be over the next year or two to look at all the stuff that we thought was true and try to and try to kind of connect it to the thing that's actually kind of behind the scenes. By the way, I had this thumbnail on a video six to twelve months ago. You already have to bear looking at one of me. Why make it worse by having?

【译】——他正在让很多人恼火。在《科学美国人》那篇文章里，他们说 Alpöge 尚未发布任何他所声称的结果，这种做法在传统学术圈子里被认为是失礼的。顺便说一下，我对这个 Levent 了解得越多，就越喜欢他。这就是我的人。我觉得，如果你非常有天赋，如果你是个天才，在做各种别人做不到的了不起的发现，而你至少没有一点点怪，那你还算是在过自己的生活吗？如果你没有一点点疯，那活着又有什么意义？总之，他是这么说的："当然。我想明年人们会很开心地重新审视所有定义，并在理论构建中飞驰。"想想看，如果你仔细想想，比如所有这些东西，所有这些我们对着影子在墙上画下的小东西，比如所有的方程，比如所有的脚手架，比如我们所有的理解。那些就像这些我们试图拼凑在一起的小影子的粉笔轮廓。有时我们确实能把它们拼起来。这并不减损那些能够理解所有这些假设和数学公式的人们的天才之处。那是一项伟大的成就，也许我们没有别的办法走到今天这一步。我们需要 AI 带我们迈出下一步。但如果这是真的，如果这是正确的，那么我们——几千年的科学进步——直到现在才意识到，好吧，所有这些东西都只是我们在试图通过影子理解世界，而我们做得非常出色。我们能够推断出、弄清楚很多东西，就我们手头所有的而言，我们干得不错。但现在，如果确实存在这个 shtuka 还是什么的，某个真正投出影子的底层单元，那才是真正解释这一切如何运作的东西。那么，想象一下接下来一两年里，回顾所有我们曾信以为真的东西，并试图把它和真正在幕后的那个东西联系起来，那会有多有趣。顺便说一下，我在六到十二个月前的一个视频上用过这个缩略图。你们已经不得不忍受看到我一个了。为什么还要再弄得更糟，加上——

[840s - 960s]

My face, all. But the point is, when I was trying to explain this result, which was a result from OpenAI, I kept coming back to this idea of explaining it through shadows, because what the model did, and I apologize, this was a while ago, I may not remember all the details, but it would sort of jump between real and imaginary numbers, so it kind of weave in and out, and where it intersected with this 2D plane, that is where it would put the dot, and then the goal was, I believe, to get those dots as close as possible, but still at a certain distance, and as humans, we couldn't get it better than a certain distance, right? So we got to a certain point, and we couldn't get it any more closer, and this thing comes out, and it's like, nope, there's an even better way of getting the dots closer together. How was it able to do it by kind of weaving in and out of real numbers. This is the image that I used. I worked together with AI, probably ChatGPT, to create that image. So the point here is, here on the ground, that's kind of our number reality as we understand it. So if you have to put these dots, you know, as close together, but they have to be just like one inch apart or whatever some measure apart, this grid is the best that we can come up with. But AI comes in, is like, nope, there's a way to just shove them closer together. How? By weaving in and out of kind of the numbers as we understand them, because again, if we're just looking at the shadows on the wall, and it is sort of has some intuitive grasp of what actually is happening, like the real picture, it might be easier for it to kind of hop in and out of what we understand and the reality to draw those things together and figure out how to place those dots closer together. So to us, it seems like it's hopping in and out of these multi-dimensional thing that we don't understand, and we're like, oh, this is beyond us. But what if the reason we have such a hard time comprehending it is again, we're just looking at the shadows, we're not looking at the real thing that's casting the shadow, the object that's casting the shadow. So in one of the recent interviews, Sam Altman, I believe he said some

【译】——我的脸呢。但重点是，当我试图解释这个结果时——那是 OpenAI 的一个结果——我不断回到用影子来解释它的这个想法上，因为这个模型所做的事情——抱歉，这是一段时间前的事了，我可能记不清所有细节——它会在实数和虚数之间来回跳跃，所以它是穿进穿出，而它与这个二维平面相交的地方，就是它放点的位置，然后目标，我相信，是让这些点尽可能靠近，但仍然保持一定距离，而作为人类，我们无法做到比某个距离更好，对吧？所以我们到了某个程度，就无法再让它们更近了，然后这个东西出来了，说，不，还有一种更好的方法能让这些点靠得更近。它是怎么做到的？通过在实数之间穿进穿出。这就是我用过的那张图。我和 AI——很可能是 ChatGPT——合作制作了那张图。所以这里的重点是，在这个底面上，那是我们所理解的数的现实。所以如果你必须把这些点放得尽可能靠近，但它们又必须相距比如一英寸或某个距离，这个网格就是我们能想出的最好方案。但 AI 进来了，说，不，有一种方法可以把它们挤得更近。怎么做到的？通过在我们所理解的数之间穿进穿出，因为再说一次，如果我们只是在看墙上的影子，而它某种程度上直觉地把握了实际在发生什么，也就是真实的图景，那么它可能更容易在我们所理解的东西和现实之间跳进跳出，把那些东西拉到一起，并弄清楚如何把这些点放得更近。所以在看来，它像是在这些我们不理解的多维东西之间跳进跳出，然后我们就说，哦，这超出了我们的能力。但如果我们之所以这么难以理解它，原因仍然是——我们只是在看影子，我们没有在看那个投出影子的真实的东西，那个投出影子的物体呢？所以在最近的一次访谈中，Sam Altman，我相信他说了一些

[960s - 1080s]

thing like he can't wait for when a century of progress happens in a day, as in the scientific progress, like what used to take a century happens in a day. I don't know. This feels like it just did. This might be it because think about how much of our understanding of the world, our science, how much of it is based in numbers, computer science, biology, understanding proteins, all of math, chemistry, like pretty much everything is rooted at a very foundational level in numbers. I mean, economics, all that is rooted in numbers. The only sciences that are not rooted deeply in numbers is like psychology and sociology. But I mean, are those even real sciences? I'm totally kidding, of course. If you're in one of those fields, you're a real scientist. But the point is, how much does our scientific understanding change if we find out that our understanding of what the number one or two or three, what that is, like, what if we were missing like a big foundational chunk of what math is? In the last, I think, 48 hours, Anthropic changed its terms of service so that you and I, the users, we cannot do cryptographic research using Claude. There's a lot of rumors about what these labs uncovered. What does that mean for you know encryption for security? And a lot of people are kind of making predictions about you know what could this mean? What could this break? Are these approaches safer than these approaches? But what if again we didn't understand fully what math is? So in a shadow example, right? What if some world's you know expert is saying, well, if you look at this shadow, you know this shadow might not be good for encryption. But you know if you look at this shadow, this shadow over here is completely foolproof. It's safe. Look, look how far away these shadows are from one another. Right? This shadow is completely uncorrelated from this shadow over here. And AI looks at it and goes, no, dude, like you just move this block and both the shadows move because this block is casting both shadows. You think there are two different shadows because you're a monkey. Oh, and if that was enough, AI also was.

【译】——类似这样的话：他等不及看到一个世纪的进步在一天内发生的时刻，也就是科学进步，比如过去需要一个世纪才能发生的事情在一天内发生。我不知道。这感觉就像刚刚发生了这种事。这可能就是了，因为想想我们对世界的理解、我们的科学，有多少是基于数的——计算机科学、生物学、理解蛋白质、整个数学、化学，几乎所有东西在最根本的层面上都植根于数。我是说，经济学，所有这些都植根于数。唯一没有深深植根于数的科学，大概就是心理学和社会学了。不过我是说，那些算是真正的科学吗？当然是开玩笑的。如果你在这些领域，你是真正的科学家。但重点是，如果我们发现我们对数字一、二、三的理解——对它们到底是什么的理解——如果我们缺少了对数学是什么的一大块基础性的理解，那我们的科学理解会发生多大的变化？我想就在过去 48 小时内，Anthropic 修改了服务条款，这样你和我，也就是用户，就不能用 Claude 做密码学研究了。关于这些实验室发现了什么，有很多传言。这对加密、对安全意味着什么？很多人在预测，你知道，这可能意味着什么？这可能打破什么？这些方法比那些方法更安全吗？但如果再说一次，我们没有完全理解数学是什么呢？用影子来举个例子，对吧？如果某个世界级的专家说，嗯，如果你看这个影子，你知道这个影子可能不适合用于加密。但你知道，如果你看这个影子，这边的这个影子是完全万无一失的。它是安全的。看，看这些影子彼此离得多远。对吧？这个影子和这边的这个影子完全不相关。而 AI 看着它，说，不，老兄，你只要移动这个方块，两个影子都会动，因为这个方块同时投出两个影子。你以为有两个不同的影子，是因为你是只猴子。哦，如果这还不够，AI 还被

[1080s - 1162s]

Used in finding a five-star system, only 429 light years away. Now I know what you're wondering. What about that whole three-body problem? Is this thing stable, or is it going to just like blow up, fly apart into the corners of the universe? Apparently, no. You know why? Because Russian nesting dolls. So if you haven't realized this yet, I would like to just you know welcome you to the singularity. Newsflash: It has started. You're in it. The singularity is when the rate of scientific progress becomes so fast that it's very difficult to predict what comes next, or to even understand it. So I've been running this channel for a few years, and I always said that AI will completely change our understanding of everything, of the universe, of science, of math. But I gotta say, I was not ready for this. Like if some great AI superintelligence asked you, "Do you know what numbers are?" You're like, "Yeah, sure, I do. You know, one, two, three." And it goes, "No, no, not even close." Like that, I did not expect. Anyways, I think this was probably the biggest discovery week out of any in human civilization, and it will remain that way at least until next week, at which point that will be the biggest week of scientific progress. You know, at least until the week following that, and so on. Buckle up, and I'll see you in the next one.

【译】——用于发现一个五星系统（五颗恒星组成的系统），距离只有 429 光年。现在我知道你在想什么。那三体问题怎么办？这个东西是稳定的，还是它会直接爆炸、飞散到宇宙的各个角落？显然，不会。你知道为什么吗？因为俄罗斯套娃。所以如果你还没意识到这一点，我想你知道的，欢迎你来到奇点。快讯：它已经开始了。你身处其中。奇点是指科学进步的速度变得如此之快，以至于很难预测接下来会发生什么，甚至很难理解它。所以我运营这个频道已经有几年了，我一直说 AI 将彻底改变我们对一切的理解，对宇宙、对科学、对数学的理解。但我得说，我没准备好迎接这个。就像如果某个伟大的 AI 超级智能问你："你知道数是什么吗？"你说："是啊，我当然知道。你知道的，一、二、三。"然后它说："不，不，差得远呢。"像这样的事，我没有预料到。总之，我觉得这很可能是人类文明史上最重大的发现周，而且至少到下周之前都会保持这个地位，到了下周，那又会成为科学进步最重大的一周。你知道的，至少到再下一周之前，依此类推。系好安全带，我们下期见。
