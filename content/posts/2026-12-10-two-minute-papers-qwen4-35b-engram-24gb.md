---
title: "Qwen 4 35B：个头近乎翻倍却塞进 24GB 显存，可免费拥有的模型让订阅制显得可笑"
date: 2026-12-10T01:23:03+08:00
draft: false
tags: ["灰色信源", "Two Minute Papers", "开源模型", "模型发布", "千问"]
categories: ["podcast-summary"]
summary: "Two Minute Papers 讲 Qwen 4 35B 混合专家模型：讲者称它比应有大小几乎大一倍，却靠可卸载到磁盘的 engram 查表层零成本记住常见短语，让专家层专注「思考」，显存降到 24GB；它可与三到四倍体积的开放权重系统竞争，可在 32GB 内存 MacBook Air 上运行，许可为 Apache 2.0。但讲者测试显示它「同档最佳」却非前沿级，建议先花几美元试用再买硬件。"
---
## 先说结论

这一期只有一个主角：Qwen 4 的 350 亿参数混合专家模型。讲者 Dr. Károly Zsolnai-Fehér 的核心线索是一个看似矛盾的现象——这个模型「比应有的大小几乎大一倍」，却因为把常见短语的记忆放进一张可卸载到磁盘的「engram」查表层，反而塞进了 24GB 显存 [0s–120s]、[120s–240s]。真正的矛盾不在参数量，而在分发方式：讲者称它可以下载后永久免费拥有，没有订阅与 token 配额，并且拿到了 Apache 2.0 许可 [0s–120s]、[120s–240s]。但它不是万能的——讲者自己的复现测试显示它「同档最佳」却明显不及前沿模型，他的建议是先花几美元在线试用，再决定是否购买硬件 [120s–240s]、[240s–322s]。读者该关心的是：当一个「够用」的模型可以本地拥有时，你为订阅付费买到的究竟还剩什么。需要披露：本期含 Lambda 赞助口播。

## 信源说明

- 频道/节目：Two Minute Papers（YouTube）
- 视频标题：This Free AI Just Made AI Subscriptions Look Ridiculous
- 发布日期：2026-12-08；时长 322 秒（5 分 22 秒）
- 形式：单人资讯讲解，讲者为频道主 Dr. Károly Zsolnai-Fehér，无嘉宾（据节目页简介核实，并与其片头自述一致）
- 转写覆盖：全片 3 段，0s–322s；片尾约 [293s–322s] 为 Lambda 赞助口播（按转写字数比例估算，约 30 秒），未写入正文。本期含 Lambda 赞助口播。
- 标题与内容基本相符：全片确为 Qwen 4 35B 的讲解、测试与购买建议；但「让订阅制显得可笑」是讲者的修辞，片中并没有与任何订阅制服务的直接对比评测
- 转写方式：本地 Qwen3-ASR 对英文音轨的转写，附录附逐段中文翻译
- 专名核对：Hugging Face 模型卡称 Qwen4-35B-A3B 为「35B with 3B activated, plus 20B n-gram embedding and 2B MTP」，讲者口中的 engram 对应其中的 n-gram embedding；模型卡内容未写入正文
- 文中所有讲者口径均为其视频中的陈述，本文未做独立核实

## 一个「比应有大小几乎大一倍」的模型，为何反而塞得进 24GB 显存

这一期只讲一件事：Qwen 4 的 350 亿参数混合专家模型 [0s–120s]。讲者 Dr. Károly Zsolnai-Fehér 称，对他而言这是今年最受期待的开放权重 AI 发布之一：能写代码、能替你做小游戏和可视化，而「最好的部分是我们能永久免费拥有它」——没有订阅，没有 token 配额上的花样 [0s–120s]。

疑点随之而来：这是一个混合专家（MoE）模型，「等等，它为什么这么大？几乎是应有大小的两倍」，目标受众的很多显卡都装不下；按常理它需要比前代昂贵得多的硬件，「32GB 的显卡就别想了」。团队为什么还要这么做？讲者的答案是：模型里有一个人们称为「engram」的东西，而它出现在那里「是件极好的事」[0s–120s]。

讲者用热狗解释 [0s–120s]：「hot」和「dog」分开各有含义，合在一起的热狗却是另一回事。据讲者描述，Qwen 把这类短的 token 组合打包起来，为它们建立廉价的查表记忆，供模型快速、低成本地检索，这就是「engram embedding」；它像是 DeepSeek 做法的变体——讲者称，DeepSeek 把这种查表记忆分散在多个层里，Qwen 则把它集中放进靠近开头的一个巨大查表层。

它的用处在于：这张让模型「更聪明」的巨大查找表，几乎不花成本就记住了常见短语，昂贵的专家层于是可以把时间用来「思考」，而不是去背热狗——讲者笑称这是「终于有一个会午休的 AI 架构」[0s–120s]。更直接的好处体现在显存上：讲者称，这张表不必留在显存里，可以卸载到磁盘，留下的部分就「正好少那么多」，结果是「我们塞进了 24GB 的 GPU 显存」[120s–240s]。按讲者的口径，engram 加上新训练和新架构，使 Qwen 4 足以与体积是它三到四倍的开放权重 AI 系统竞争 [120s–240s]。两点限定需要保留：讲者没有说明卸载到磁盘后对速度的影响，也没有点名这些对比对象。

## 同档最佳、最宽松的许可，以及「别指望前沿级智能」

讲者随后列了一串「好消息」[120s–240s]：有人已经在 32GB 内存的 MacBook Air 上运行它，在稍强的硬件上则「飞起」；它搞定了一个刁钻的曲面网页设计任务；在一项「独立的幻觉测试」中名列前茅——讲者据此称「它不会瞎编」。但讲者没有透露这项测试的名称与范围，从「名列前茅」到「不会瞎编」是他的推论，本文未做独立核实。

许可方面，讲者称这一版用的是 Apache 2.0，「或许是最好的许可」：几乎可以随便用，对商用、微调、分发自己的版本都不设限。他指出此前的预览版模型并没有拿到这个许可，这一版却拿到了更宽松的那个，这让他「非常意外」；他还借机向参与研发的团队致谢 [120s–240s]。

局限也被讲者摆了出来 [120s–240s]。其一，秉承 Qwen 的一贯风格，它会像他考试前那样「过度思考」。其二，在他自己的测试里，它「似乎是同类别中最好的 AI 系统」——但他马上限定：这不等于整体上最好的 AI 系统。讲者复现了他所说的「传奇的 OGC 模拟论文」（转写如此），Qwen 4 的结果「是一次强有力的尝试，但不是最好的」，换用 Gemini Hydrogen 则「差距巨大」[240s–322s]——这是视频中的画面对比，音频里没有更多细节。讲者的结论是一句提醒：这是一个了不起的系统，但「请不要期待前沿级别的智能」[240s–322s]。

## 先花几美元试用，再决定买不买硬件

正因为它不是前沿级，讲者在结尾强调 [240s–322s]：在为它购买昂贵硬件之前，先在在线服务商那里花几美元试用，「先感受一下你能得到什么，再对任何事情做出承诺」；他也提到可以在 Lambda 上租 GPU 来跑——Lambda 是本期的赞助商，读者应当知悉。

收尾处，讲者把这件事放回一年的时间尺度：一年前，这种级别的智能「存在于价值十亿美元的系统中」，现在它能跑在一台强劲的笔记本上，可以下载、永久免费拥有，「他们就这么免费给了我们」[240s–322s]。从这些信息可以推断出本期的核心对照：一边是按月付费的订阅制，一边是「同档最佳」、可本地拥有的模型；讲者认为后者足以让前者显得可笑，但他自己的测试同时划出了边界——它能替代的是「够用」的那部分需求，而非前沿能力。对读者而言，更稳妥的做法正是他给的那条：先用几美元弄清它能为你做什么，再决定要不要添置硬件。

## 行业机制与启发

**链一：开放权重加宽松许可，抽走了订阅制的一块地基。**
变化/信号：讲者称 Qwen 4 35B 可下载后「永久免费拥有」，没有订阅和 token 配额，且使用 Apache 2.0 许可，商用、微调、分发自己版本都不设限 [0s–120s]、[120s–240s]。直接原因：权重开放加近乎不限用途的许可，用户可在本地或自选的云上运行，计费环节从厂商手里移走。谁获得/失去什么：拥有 24GB 级显卡或 32GB 内存 Mac 的用户获得不按量计费的能力；以中低端用量为主的订阅与 API 服务失去「按月付费」的理由；硬件厂商多了卖消费级设备的理由。二阶影响：付费服务被迫向上区分，把卖点集中到本地模型做不到的前沿能力与集成，市场沿「够用可拥有」与「前沿需付费」分层（推断）。观察指标：本地推理工具的活跃度、开放权重模型在社区榜单上与闭源模型的差距、订阅服务是否开始提供自带模型选项。启发：把「订阅还是拥有」当作真实的决策轴——如果你的日常任务落在可拥有模型的「同档最佳」范围内，持续支出就值得重新审视。

**链二：用查表记忆换算力，参数量的含义被改写。**
变化/信号：讲者称 Qwen 4 靠一个靠近开头的巨大查表层（engram）几乎零成本记住常见短语，让专家层去「思考」，而这张表可以卸载到磁盘，显存占用随之降到 24GB [0s–120s]、[120s–240s]。直接原因：把高频短语的记忆从昂贵的专家计算中拿出来，放进廉价查找表，并允许它走更慢的存储层级。谁获得/失去什么：显存有限的用户获得原本装不下的模型；以参数量论强弱的叙事失去解释力——「35B」里有多少是查表、多少参与计算，比总数更重要。二阶影响：显存、内存、磁盘三级存储成为架构设计的一个维度，推理框架的卸载效率成为体验分水岭；讲者称 DeepSeek 已有同类做法，若更多实验室跟进，「需要多少显存」会取代「多少参数」成为发布时的关键数字（推断）。观察指标：其他实验室是否采用类似的 n 元组查表、推理框架是否针对卸载做优化、模型卡是否分别标注嵌入表与激活参数。启发：读模型参数时，先问「多少被激活、多少可卸载」。

**链三：「先试用再买硬件」，模型发布与硬件购买解耦。**
变化/信号：讲者明确建议，在为它购买昂贵硬件之前，先花几美元在在线服务商处试用，感受之后再承诺；同时他承认它不是前沿级智能 [240s–322s]、[120s–240s]。直接原因：「跑得动」（24GB）与「值得跑」（速度、质量）是两件事，讲者的复现测试就显示了它同前沿模型的差距。谁获得/失去什么：用户避免为一次发布冲动买单；云服务商获得低门槛的试用入口（Lambda 是本期赞助商，该建议与其商业利益一致）；硬件厂商则失去部分「发布日抢卡」的冲动购买。二阶影响：若这种建议成为共识，模型发布带来的硬件销量脉冲会减弱，云试用成为购买漏斗前端（推断）。观察指标：大型开放模型发布前后的消费级显卡销量、云试用入门价格。启发：把「跑得动吗」和「对我的任务够好吗」分开评估。

三条链合起来，意味着理解本期不能只看「一个 35B 模型有多强」，而要看它改变了哪几组成本关系：记忆与计算（查表替代记忆）、付费与拥有（开放权重与许可）、尝试与承诺（先试用再买硬件）。讲者的评价之所以是「同档最佳、但非前沿」，正因为可拥有模型的战场不在绝对能力，而在「对你的任务是否够用」。

我应如何观察：短期看三项——engram 设计是否被其他实验室采纳、本地社区对卸载后实际速度的反馈、订阅制厂商是否做出价格或产品上的回应；中期看「可拥有」的模型能否守住同档位置。在那之前，更可靠的做法仍是先试用、再买硬件。

## 参考来源

- 节目：Two Minute Papers，This Free AI Just Made AI Subscriptions Look Ridiculous（2026-12-08，5 分 22 秒）——https://www.youtube.com/watch?v=9cAkSBXcPUk
- 节目页称：视频所讲的 Qwen 4 35B 可在 Hugging Face 获取（https://huggingface.co/Qwen/Qwen4-35B-A3B）；视频简介的 Sources 列出若干 X 帖文链接。
- 赞助：本期含 Lambda（GPU Cloud）赞助口播，位于片尾；正文未收录。
- 站内相关：
  - Matthew Berman 同周的开放权重综述，将 Qwen4-35B-A3B 与 Amazon Ergo、MiniMax M4 并列，讨论开放模型与闭源前沿的差距：https://inkeast.github.io/MessageDaily/posts/2026-12-08-matt-berman-open-weights-gap-anthropic-internal-rsi-safeguards/
  - 2026-12-05 每日 AI 前沿追踪，记录了 Qwen4-35B-A3B 开源登陆 Hugging Face：https://inkeast.github.io/MessageDaily/posts/2026-12-05-daily-ai-tracking/
- 文中所有讲者口径均为其视频中的陈述，本文未做独立核实。

## ASR 校正表

| 原文 | 校正 | 依据 |
|---|---|---|
| most anticipated OpenAI AI releases | most anticipated open-weight AI releases | 上下文为「今年最受期待的开放权重 AI 发布之一」，Qwen 并非 OpenAI 产品；讲者后文亦称 open weights AI systems |
| this is Two Minute Papers with Dr. Karo Jolnayfahir | this is Two Minute Papers with Dr. Károly Zsolnai-Fehér | 频道主姓名，据节目页简介核实 |
| call an anagram | call an engram | 讲者后文明确说 this engram；engram 指记忆印迹，对应模型卡的 n-gram embedding |
| call it anagram embedding | call it engram embedding | 同上 |
| makes Quan four competitive | makes Qwen 4 competitive | 全片主题为 Qwen 4，前后文均写作 Qwen |
| In good Quan fashion | In good Qwen fashion | 同上 |
| Gemini Hydrogen | Gemini Hydrogen（保留） | 转写疑似产品名，无法核实，保留原文 |
| OGC simulation paper | OGC simulation paper（保留） | 转写疑似论文名称缩写，无法核实，保留原文；正文写作「OGC 模拟论文（转写如此）」 |
| no premium hot dog tears | no premium hot dog tears（保留） | 转写疑似 no premium hot dog tiers（无高级付费档位）之误，无法核实，保留原文；未写入正文 |

## 转写原文（修正版）

[0s - 120s]

For me, this is one of the year's most anticipated open-weight AI releases, Qwen 4. It can code really well, write little video games and visualizations for you, and the best part is that we can own this forever for free. No subscriptions, no games with token quotas. Apparently, no one told the Qwen team how the software industry works, and it's glorious. This is the 35 billion mixture of experts model, which, wait a minute, why is it so big? It's almost twice as big as it should be. That's not going to fit on many GPUs of its target audience. So what is going on? Well, it has something that people call an engram, and it is extremely good that is there. But why? This would need a lot more expensive hardware to run than the previous versions. Forget about a 32 gigabyte card, which is already expensive. So why did they do this? Dear fellow scholars, this is Two Minute Papers with Dr. Károly Zsolnai-Fehér. Now imagine a hot dog. I'm pretty hungry, so that's going to be easy. Now the two words separately mean something quite different, right? Hot and dog does not equal hot dog. Well, I hope not. So Qwen can bunch these short token combinations together and build cheap lookup memory for them to retrieve from quickly and cheaply. They call it engram embedding. It's a variant of what DeepSeek does. DeepSeek spreads this lookup memory across multiple layers, while Qwen puts it into one huge lookup layer near the start. Okay, now what? Well, it's a gigantic table that makes the model smarter. But here's the kicker: for almost free, it remembers common phrases, so the expensive expert layers can spend their time thinking instead of memorizing hot dogs. Finally, an AI architecture that takes

【译】对我来说，这是本年度最令人期待的开放权重 AI 发布之一——Qwen 4。它写代码相当出色，能给你写小游戏和可视化作品，而最棒的是，我们可以永远免费拥有它。没有订阅，没有拿 token 配额做文章的把戏。显然，没人告诉 Qwen 团队软件行业是怎么运作的，而这真是妙不可言。这是那个 350 亿参数的混合专家模型（MoE）——等等，它怎么这么大？几乎是应有体积的两倍。这可装不进目标用户群里许多人的 GPU。那么这是怎么回事？嗯，它有一个人们称为 engram（记忆印迹）的东西，而它在，是天大的好事。可为什么？这意味着运行它需要比前几版昂贵得多的硬件。32GB 的显卡就别想了，而那本身已经够贵的了。那他们为什么要这么做？亲爱的学者同仁们，这里是 Two Minute Papers，我是 Dr. Károly Zsolnai-Fehér。现在想象一个热狗。我现在挺饿的，所以这很容易。而把这两个词分开，意思就完全不同了，对吧？热的（hot）加狗（dog）并不等于热狗（hot dog）。呃，希望不等于。所以 Qwen 能把这些短的 token 组合打包到一起，构建出廉价的查表记忆，供模型快速、低成本地检索。他们称之为 engram embedding（engram 嵌入）。这是 DeepSeek 做法的一个变体。DeepSeek 把这份查表记忆分散到多个层里，而 Qwen 则把它放进靠近开头的一个巨大的查表层。好，然后呢？嗯，它是一张让模型变聪明的巨型表格。但关键来了：它几乎不花什么代价就能记住常见短语，于是昂贵的专家层就能把时间花在思考上，而不是去背热狗。最后，终于有一个 AI 架构，它会——

[120s - 240s]

Lunch breaks, seriously, yummy. And that table does not have to stay in your memory. It can be offloaded to your disk drive. And with that, what is left in the memory is exactly that much less. And oh, baby, we fit into 24 gigabytes of GPU memory. Love it. Now hold on to your papers, fellow scholars, because this engram, new training, and new architecture makes Qwen 4 competitive with open weights AI systems that are three to four times its size. That is incredible. Thank you so much for that. And the good news just keeps coming. People are running it on MacBook Airs with 32 gigs of memory, and on a bit beefier hardware, it flies. It nailed a tricky curved web design task, and in an independent hallucination test, it is among the best. So it doesn't make stuff up. And more good news: licensing Apache 2.0. Oh, this is perhaps the best possible license. It says do almost whatever you want, no limitations on commercial use, fine tuning, or sharing your own version. Now the preview model did not get this license, but this one got the more permissive one. That is very surprising to me. So I just wanted to let everyone know who worked on it, and I think I can speak for many of us fellow scholars when I say I really appreciate that. Super important. Thank you. Okay, limitations. In good Qwen fashion, does it overthink like I do before an exam? Oh yes. Also, throughout my tests, it seems to be the absolute best AI system in its category. Now that does not mean the absolute best AI system generally. In my experiments, when reproducing the legendary OGC simulation paper, I got this. It's a formidable attempt, but not the best. And if you run Gemini Hydrogen, you get this.

【译】午休，说真的，太美味了。而且那张表并不必留在你的内存里，它可以卸载到磁盘上。这样一来，内存里剩下的负担也就正好少了那么多。然后，噢宝贝，我们塞进了 24GB 显存里。爱死它了。现在，学者同仁们，抓紧你们的论文吧，因为这个 engram、全新的训练和全新的架构，让 Qwen 4 能与体积是它三到四倍的开放权重 AI 系统一较高下。这太不可思议了。为此我非常感激。而好消息还在继续。有人在 32GB 内存的 MacBook Air 上跑它，而在稍强一些的硬件上，它快得飞起。它搞定了一项刁钻的曲面网页设计任务，而在一项独立的幻觉测试中，它名列前茅。所以它不会瞎编。还有更多好消息：许可协议是 Apache 2.0。噢，这大概是能有的最好的许可证了。它说：几乎想做什么就做什么，商用、微调、分发自己的版本，都不设限。要知道，预览版模型并没有拿到这个许可证，而这一版拿到了更宽松的那个。这让我非常意外。所以我就想让所有人都知道是谁参与了这项工作，而且我想我可以代表我们许多学者同仁说一句：我真的很感激这一点。超级重要。谢谢。好，来说说局限。按照 Qwen 的好传统，它会像我考试前那样过度思考吗？噢，会的。另外，在我全部的测试中，它似乎是其类别里绝对最好的 AI 系统。但这并不意味着它是普遍意义上绝对最好的 AI 系统。在我的实验里，复现那篇传奇的 OGC 模拟论文时，我得到的是这个结果。这是一次颇具实力的尝试，但不是最好的。而如果你运行 Gemini Hydrogen，你会得到这个。

[240s - 322s]

Huge difference. So this is an amazing system, but please don't expect frontier-level intelligence. I want to make extremely sure that you fellow scholars know about this. Before jumping into buying expensive hardware for this, try it out online with a provider for a couple dollars. Get a feel for the system of what you get before you commit to anything. You can also rent a GPU on Lambda and run it there. And just think about this: just a year ago, this kind of intelligence lived in billion-dollar systems, and now it fits on a beefy laptop, and we can download it and own it for free forever. They just give it to us for free. No subscriptions, no premium hot dog tears. Thank you so much for this. Open source and open science forever. What a time to be alive. I use Lambda to reproduce AI research papers often in minutes. It's great to train your own models, fine-tune an existing one, run inference, text to image or video, easy peasy. Running a DeepSeek chatbot or agent, super fast, super reliable. Lambda gives you powerful NVIDIA GPUs to run your own experiments. I test ideas from papers I cover, and moments later, results. Love it. Seriously, try it out now at lambda.com/papers.

【译】差距巨大。所以这是一个了不起的系统，但请不要期待前沿级智能。我想极其确保各位学者同仁都明白这一点。在为此一头扎进去购买昂贵硬件之前，先花几美元在服务商那儿在线试试看。先感受一下你拿到的是个什么样的系统，再做任何决定。你也可以在 Lambda 上租一块 GPU，在那里运行它。再想想这件事：就在一年前，这种水平的智能还只存在于价值数十亿美元的系统中，而现在它能装进一台强劲的笔记本，我们可以下载它，永远免费地拥有它。他们就这么白送给我们。没有订阅，没有高级热狗付费档（转写作 tears，疑似）。为此我无比感激。开源与开放科学万岁。活在这个时代真好。我经常用 Lambda 在几分钟内复现 AI 研究论文。用它训练你自己的模型、微调现有模型、跑推理、文生图或文生视频，都非常顺手，轻而易举。运行 DeepSeek 聊天机器人或智能体，超快、超可靠。Lambda 为你提供强大的 NVIDIA GPU 来跑你自己的实验。我测试我所报道的论文里的想法，片刻之后就有结果。爱死它了。说真的，现在就去 lambda.com/papers 试试吧。
