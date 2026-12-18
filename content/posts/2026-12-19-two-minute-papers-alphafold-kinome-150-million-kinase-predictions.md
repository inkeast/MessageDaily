---
title: "AlphaFold Kinome：讲者称 AI「退后一步」找出给蛋白质贴条的激酶，补上 95% 未知相互作用但有两条边界"
date: 2026-12-19T01:24:01+08:00
draft: false
tags: ["灰色信源", "Two Minute Papers", "DeepMind", "AlphaFold", "Google", "药物研发", "AI for Science"]
categories: ["podcast-summary"]
summary: "Two Minute Papers 讲解 DeepMind 的 AlphaFold Kinome（AFK）：细胞靠激酶给蛋白质挂磷酸标签来下指令，讲者称超过 95% 的情况不知道是哪种激酶所为；常规 AlphaFold 看得出被贴了标签却认不出是谁贴的，AFK 改看激酶抓住蛋白质时在更大范围留下的痕迹。讲者称已做出超过 1.5 亿次预测、覆盖六种生物、对学术研究者免费，并自划边界：只说明「能不能」而非「有没有」、跳过酪氨酸激酶。视频由 Lambda 赞助。"
---

## 先说结论

DeepMind 发布了 AlphaFold Kinome（缩写 AFK）。按讲者的说法，它第一次让人类有望弄清：给蛋白质「贴条」下指令的，究竟是 372 种人类激酶中的哪一种——此前超过 95% 的磷酸化事件找不到施令者 [0s–120s]、[120s–240s]。变化在于「看哪里」：常规 AlphaFold 能看出蛋白质被贴了磷酸标签，却认不出是谁贴的；AFK 则退后一步，去看激酶抓住蛋白质时在更大范围留下的「抓痕」[120s–240s]。讲者称团队已做出超过 1.5 亿次预测、覆盖六种生物，学术研究者可免费检索，原本数月的盲目试错如今只需数天 [240s–360s]。真正的矛盾在边界：AFK 只回答「能不能」而非「有没有」，并且跳过了对癌症研究很重要的酪氨酸激酶 [240s–360s]——读者应当关心它，是因为这是一个把「未知」变成「可查」的公共数据库，而不是替代实验的裁判。需要先说明：本期视频由 GPU 云服务商 Lambda 赞助，片尾为 Lambda 口播；「诺奖级」「对人类的巨大飞跃」等评价均是讲者的判断，节目给出的数字未附测试条件，本文未做独立核实。

## 信源说明

- 频道与节目：YouTube 频道 Two Minute Papers，视频《DeepMind's AI Is Doing What I Always Hoped AI Would Do》，链接 [https://www.youtube.com/watch?v=pcAHBLaR3jY](https://www.youtube.com/watch?v=pcAHBLaR3jY) ，发布日期 2026-12-14（北京时间下午），时长 6 分 03 秒。
- 讲者身份：频道主 Károly Zsolnai-Fehér 单人讲解，本期无嘉宾。核实依据：片内自述「This is Two Minute Papers with Dr. Károly Zsolnai-Fehér」（[120s–240s] 段），与频道公开资料及站内往期写法一致。讲者在片末提到曾采访该团队的三位成员（[240s–360s]），那是另一组视频，不在本期内。
- 赞助披露：本期视频由 Lambda（GPU 云服务商）赞助——[240s–360s] 段末与 [360s–363s] 整段为主持人的 Lambda 口播（NVIDIA GPU、训练/微调/推理、DeepSeek 机器人等，落点 lambda.com/papers）。口播内容未写入正文，但读者应知道：讲者与 DeepMind 团队有采访关系，且视频有赞助；这些不改变数字本身，但是「诺奖级」「巨大飞跃」类评价应当打折读的理由。
- 标题与内容是否相符：标题即该视频在 YouTube 上的标题，是一句情绪表达（「AI 在做我一直希望它做的事」），没有点出主题；内容确为 DeepMind 的新系统 AlphaFold Kinome，讲者称其为「对人类的巨大飞跃」并说 DeepMind「展示了如何用 AI 帮助人类」，与标题情绪一致。未见转载改题的痕迹。
- 转写方式与覆盖：英文音轨经本地 ASR 转写，共 4 段，覆盖 [0s–363s]；前三段均有内容，末段 [360s–363s] 仅一句赞助口播，无空段或受损段。讲者姓名已按站内写法校正，另有一处同音误转写（fears→fails）已登记，见文末 ASR 校正表；文末附校正后的英文原文与中文逐段译文。
- 声明：本文为转写整理与归纳。数字与说法归属讲者（写「讲者称」），讲者的评价均写成「讲者称」，本文未做独立核实。

## 三十万亿个细胞里的匿名指令：激酶为什么难找（[0s–240s]）

讲者的开场把问题放进听众身体里：此刻你体内约三十万亿个细胞正给蛋白质挂上微小的磷酸分子，而讲者称，其中超过 95% 的情况没人知道是哪一种酶干的 [0s–120s]。先解释两个词。磷酸化（phosphorylation）是给蛋白质贴上一个磷酸基团，相当于下一条指令——用讲者的话说，可以是「醒来」「和邻居组队」或「关门」；激酶（kinase）则是执行这件事的一类酶，讲者称它们是蛋白质的「老板」[0s–120s]。科学家已能在蛋白质上看到数十万个这样的标签，却说不清是谁贴的，讲者把这比作「一群匿名者在社交媒体上行事」；一旦激酶失灵、开始下坏指令，比如让细胞一再增殖，讲者称「我们刚刚描述了癌症的工作方式」，并称目前已有 94 种经 FDA 批准的药物专门用来阻断出问题的激酶，好比「把坏机器人踢出社交媒体」[0s–120s]、[120s–240s]。

接手这件事的是 DeepMind 的 AlphaFold Kinome（缩写 AFK；kinome 指「激酶组」，即一个生物体内全部激酶的集合）。讲者称它是在 AlphaFold——他称为「同样拿过诺贝尔奖」的蛋白质结构预测系统——之上的延伸，由「一支了不起的团队和三位诺贝尔奖得主」完成 [0s–120s]。难点首先是嫌疑人多：讲者称对大多数磷酸标签，372 种人类激酶都可能是「凶手」，在实验室逐一验证「极其耗时，也非常昂贵」；讲者称常规 AlphaFold 在这里也派不上用场——「它能看出有人在你背上贴了张便利贴，却说不出是谁贴的」[120s–240s]。

讲者把论文的 Figure 1——「像一张飞船接线图」——拆成了侦探故事：把 372 种激酶排成「警察列队」，再看受害者背上的标签 [120s–240s]。旧工具只盯着标签及其周围一小块区域，Figure 1 显示真凶常因此漏网。新方法的洞察是，激酶往往先「抓住」蛋白质让它稳定、再贴标签，而每种激酶抓握的方式略有不同，所以要「退后一步」（zoom out）看更大范围里留下的痕迹——讲者称之为罪犯的「标志性手法」，像《小鬼当家》里让水龙头流水的盗贼，隔一英里就能认出来；他的总结是「真正的线索远离案发现场」[120s–240s]。

## 1.5 亿次预测能做什么、不能做什么（[240s–360s]）

那么这项工作的「硬价值」在哪？讲者称，能预测那缺失的 95% 相互作用，就有望找出驱动某位患者肿瘤的具体是哪一种激酶，从而帮助开发更好的抗癌与自身免疫疾病药物 [120s–240s]、[240s–360s]。规模上，讲者称团队已在六种生物——人、小鼠、果蝇、线虫和两种酵母——上做出超过 1.5 亿次预先计算的预测（他顺带调侃「还没轮到政客」），学术生物学家可以免费检索这个数据库用于研究 [240s–360s]。可以推断，选这六种生物是为了覆盖实验室里常用的模式生物，让预测能直接接上既有的实验体系——这是本文的推断，节目没有解释选择理由。

但讲者在开香槟前先做了「实话实说」。第一，AFK 只回答嫌疑人「能不能」贴上标签，不回答「是否真的」贴了；第二，它跳过了酪氨酸激酶（tyrosine kinases）——讲者特别指出这一类在癌症研究中「非常重要」[240s–360s]。所以它「绝非完美」，但讲者称，过去需要数月盲目试错的事情现在只需数天，他并预测「再过两篇论文」就只需几分钟 [240s–360s]。他把这称为「对人类的巨大飞跃」，并以「如果我没读错」为限定，称代码与模型权重将在之后发布；他还提到自己此前采访了这支团队的三位成员，链接放在视频简介里 [240s–360s]。

## 这期节目意味着什么

对药物研发来说，这项工作把问题从「结构是什么」推进到「是谁干的」。讲者称目前已有 94 种经 FDA 批准的激酶药物，这说明激酶是一类已被验证的可成药靶点；如果 AFK 的预测可靠，最先受益的是靶点发现环节——「哪种激酶在驱动这位患者的肿瘤」这种原本要在实验室里数月逐一排除的问题，可能先由数据库筛出一份短名单（讲者称数天；「数分钟」是他的预测）。但讲者自己划出的两条边界决定了它当前的位置：它产出的是假设而不是结论（「能不能」不等于「有没有」），而且跳过了酪氨酸激酶——癌症研究里很重要的一块，短期内仍要靠实验和旧工具。可以推断，一个免费开放的预计算数据库会改变学术研究者的工作顺序——先查库、再设计验证实验——但它不会替代实验本身；这是本文的推断，节目没有讨论工作流。

对读者来说，有两个观察点。一是看「开放」是否如期兑现：讲者以「如果我没读错」为限定，说代码与模型权重将在之后发布；能否兑现、何时兑现，决定这项工作是一个「数据库」还是一件「工具」。二是把热情和边界分开读：讲者与团队有采访关系、视频有 Lambda 赞助，「诺奖级」「对人类的巨大飞跃」是他的判断；真正可检验的是那两条边界会不会在后续论文里被补上——酪氨酸激酶的覆盖，以及对「有没有发生」的判定。最后值得记住的是标题本身：它是一句情绪，说的是讲者对 AI 的期望，而不是产品的能力。

## 行业机制与启发

以下四条链条按「变化/信号 → 直接原因 → 谁获得/失去什么 → 二阶影响 → 未来观察指标 → 对读者的启发」展开；每条标注转写时间段依据，凡属推断均单独标明。节目口径一律写「讲者称」，本文未做独立核实。

**链条一：从「看标签附近」到「看抓握痕迹」——观察窗口的扩大**

- 变化/信号：常规 AlphaFold 能看出蛋白质被贴了磷酸标签，却认不出是哪种激酶贴的；AFK 改为退后一步，看激酶抓住蛋白质时在更大范围留下的不同痕迹（[120s–240s]）。
- 直接原因：激酶往往先抓住蛋白质使其稳定、再贴标签，每种激酶抓握方式不同，所以身份特征不在标签旁边，而在远离标签的位置；旧工具只看标签及周围一小块区域，真凶常因此漏网（[120s–240s]，讲者引 Figure 1）。
- 谁获得/失去什么：研究者获得对 372 种嫌疑人的筛查能力（讲者称实验室逐一验证「极其耗时，也非常昂贵」，[120s–240s]）；只依赖局部特征的旧工具失去「唯一入口」的地位（推断）。
- 二阶影响：讲者称原本数月盲目试错的工作现在只需数天，并预测「再过两篇论文」只需数分钟（[240s–360s]）；「数天」是讲者口径，「数分钟」是预测。
- 未来观察指标：讲者以「如果我没读错」为限定称代码与模型权重将发布（[240s–360s]）——是否兑现、何时兑现；是否有第三方独立验证；酪氨酸激酶的覆盖是否补上（[240s–360s]）。
- 对读者的启发：当局部特征失效时，换一个观察尺度——去找「施加动作者」在更大范围留下的痕迹，而不是在原地加细。（启发为本文推断。）

**链条二：预计算 + 免费数据库——把「模型」变成研究基础设施**

- 变化/信号：讲者称团队已做出超过 1.5 亿次预计算预测，覆盖人、小鼠、果蝇、线虫和两种酵母六种生物，学术生物学家可免费检索（[240s–360s]）。
- 直接原因：对大多数磷酸标签，372 种人类激酶都可能下手，实验室无法穷举（[120s–240s]）；预先算好、开放检索，等于把最贵的一步集中做一次（推断）。
- 谁获得/失去什么：没有大规模实验能力的学术实验室获得可查的假设来源（讲者称免费，[240s–360s]）；靠「逐一验证服务」收费的环节相对贬值（推断）。非学术/商业使用条件节目未说明。
- 二阶影响：讲者称这有望帮助找出驱动某位患者肿瘤的具体激酶（[240s–360s]）；「能不能」≠「有没有」意味着验证实验仍然要做，但可以从 372 个候选缩到少数几个（推断）。
- 未来观察指标：数据库的使用与引用；是否出现基于它的靶点论文；商业使用条款。
- 对读者的启发：评估 AI for Science 成果时，区分「权重发布」与「预测数据库开放」——后者改变的是研究者的工作顺序（先查库再设计实验），影响可能更快显现。（推断）

**链条三：AlphaFold 的品牌延伸——AI for Science 从「一个奇迹」到「一条产品线」**

- 变化/信号：新系统命名为 AlphaFold Kinome，讲者称它是在「同样拿过诺贝尔奖」的 AlphaFold 之上、由「一支了不起的团队和三位诺贝尔奖得主」完成（[0s–120s]）。
- 直接原因：结构预测解决了「长什么样」，没有解决「谁改的、为什么改」；磷酸化归因是结构之外的自然下一步（讲者称常规 AlphaFold 在此失败，[120s–240s]）。
- 谁获得/失去什么：DeepMind 获得学术影响力与讲者所说的「对人类的巨大飞跃」声誉；制药行业面对的是一个靶点类别已被验证的领域——讲者称已有 94 种 FDA 批准的激酶药物（[0s–120s]、[120s–240s]）。
- 二阶影响：讲者预测后续论文会把时间压到「几分钟」（[240s–360s]）；若兑现，激酶归因可能成为药物发现流程里的常规步骤（推断）。
- 未来观察指标：DeepMind 是否继续推出 AlphaFold 系列变体；讲者对团队三位成员的采访内容（[240s–360s]）是否披露更多边界。
- 对读者的启发：「诺奖团队」是信任的入口，不是结论——把光环和「跳过酪氨酸激酶」这类具体边界放在一起读。（推断）

**链条四：情绪型标题 + 赞助 + 采访关系——怎么读一期热情的科普（媒介层面，推断）**

- 变化/信号：标题是「AI 在做我一直希望它做的事」，没有点出主题；讲者称 DeepMind「展示了如何用 AI 帮助人类」，把这项工作称为「对人类的巨大飞跃」（[0s–120s]、[240s–360s]）。
- 直接原因：六分钟视频需要把一篇论文压缩成一句可传播的期望；讲者与团队有采访关系，视频由 Lambda 赞助（[240s–360s]、[360s–363s]）。
- 谁获得/失去什么：观众快速获得直觉和边界（讲者主动做了「实话实说」，[240s–360s]）；但数字未附测试条件，「1.5 亿」「95%」等说法只能当入口。
- 二阶影响：「诺奖」「巨大飞跃」比「跳过酪氨酸激酶」传播得更广（推断）。
- 未来观察指标：后续报道是否转述那两条边界；代码与权重是否如期发布。
- 对读者的启发：看热情的科普时，先找讲者自己划的边界——他愿意说「这不是完美的」往往比赞美更有信息量。

## 参考来源

- 节目视频：Two Minute Papers，《DeepMind's AI Is Doing What I Always Hoped AI Would Do》，2026-12-14 发布，时长 6 分 03 秒：[https://www.youtube.com/watch?v=pcAHBLaR3jY](https://www.youtube.com/watch?v=pcAHBLaR3jY)
- 讲者身份核实：Two Minute Papers 频道页 [https://www.youtube.com/@TwoMinutePapers](https://www.youtube.com/@TwoMinutePapers) （讲者片内自报姓名，[120s–240s]）；站内往期同频道文章写法一致。
- 本站另有一篇 DeepMind 报道（动画短片幕后，与本篇主题无关，仅作频道层面互链）：[https://inkeast.github.io/MessageDaily/posts/2026-12-18-deepmind-dear-upstairs-neighbors-behind-the-scenes/](https://inkeast.github.io/MessageDaily/posts/2026-12-18-deepmind-dear-upstairs-neighbors-behind-the-scenes/)
- 讲者提到的 AlphaFold Kinome 论文与其对团队三位成员的采访视频：讲者称链接在视频简介中，本文未另行核实，故不列出地址。
- 文中所有讲者口径均为视频中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Dr. Karo Johny Feher | Dr. Károly Zsolnai-Fehér | Two Minute Papers 主持人姓名写法（站内同写法） |
| Even the regular AlphaFold fears here. | Even the regular AlphaFold fails here. | 上下文：前句为「So just use the AlphaFold AI, right? Not quite.」，紧接的下一句是「It can tell if someone slipped a sticky note on your back, but it cannot tell you who did it」——说明常规 AlphaFold 在此任务上失效；fears 为 fails 的同音误转写，改为 fails 与文意相符（讲者随后才解释新方法为何不同）。 |

## 转写原文（修正版）

[0s - 120s]

Right now, inside your body, about thirty trillion cells are working hard to keep you alive by attaching tiny phosphate molecules to your proteins. And get this: in over ninety-five percent of the cases, we have no idea which enzyme did it. And for the first time ever, that just changed today. And holy mother of papers, DeepMind is putting up a clinic in showing us how to use AI to help humanity and make our lives better. Again, their new AI system was invented by an incredible team and three Nobel Prize winners, two in chemistry, one in medicine. Why? To build on AlphaFold, which is also a Nobel Prize-winning invention. Now this is AlphaFold Kinome. It abbreviates to AFK, which honestly just makes it even sweeter. So what does this do? Well, proteins are the real MVPs inside your body. They build structures, fix broken DNA, and generally keep you alive. They are real bros. And kinases are their bosses. A kinase puts a tiny phosphate tag on the protein to give it orders: wake up, team up with a neighbor, or shut down. Indeed, scientists can see hundreds of thousands of these phosphate tags across your proteins. Now there is a problem. What is the problem? They have no idea whatsoever who put them there. We know it's kinases, but we don't know which. It's like a bunch of anonymous people doing stuff on social media. What could go wrong, right? Well, unfortunately, a lot can go wrong there. Why? Because when a kinase malfunctions, it starts giving bad orders. It can ask cells to multiply over and over again, and things get out of control. We just described how cancers work, and we already have ninety-four FDA-approved drugs that are designed to

【译】此时此刻，在你的身体里，大约三十万亿个细胞正在卖力工作，通过把微小的磷酸分子附着到你的蛋白质上来让你活着。而且听好了：在超过 95% 的情况下，我们完全不知道是哪一种酶干的。而有史以来第一次，这一切今天刚刚改变了。哦，论文圣母啊，DeepMind 简直是在给我们开班授课，展示如何用 AI 帮助人类、让我们的生活更美好。再说一遍，他们的新 AI 系统是由一支了不起的团队和三位诺贝尔奖得主发明的，两位化学奖、一位医学奖。为什么？因为它建立在 AlphaFold 之上，而 AlphaFold 本身也是一项诺贝尔奖级别的发明。这就是 AlphaFold Kinome。它缩写为 AFK，说实话这只会让它更招人喜欢。那它是干什么的？嗯，蛋白质是你身体里真正的 MVP。它们建造结构、修复断裂的 DNA，总体上让你活下去。它们是真正的兄弟。而激酶（kinase）是它们的老上司。激酶会在蛋白质上贴一个微小的磷酸标签来下达命令：醒醒、和邻居组队、或者关机。确实，科学家们能在你的蛋白质上看到成千上万个这样的磷酸标签。现在有一个问题。问题是什么？他们完全不知道是谁贴上去的。我们知道是激酶，但不知道是哪一种。这就像一群匿名人士在社交媒体上搞事情。能出什么岔子呢，对吧？嗯，不幸的是，能出的岔子很多。为什么？因为当一种激酶失灵时，它就开始下达错误的命令。它可以要求细胞一遍又一遍地增殖，然后事情就失控了。我们刚刚描述的就是癌症的运作方式，而我们已经有了 94 种经 FDA 批准的药物，它们的设计目的是

[120s - 240s]

Block broken kinases. It's kind of like throwing bad bots out from social media. So how did they do that, dear fellow scholars? This is two minute papers with Dr. Károly Zsolnai-Fehér. Well, for most phosphate tags, there are 372 human kinases that could be the culprit. Who did it? Well, testing that in the lab takes forever. Also, very expensive. So just use the AlphaFold AI, right? Not quite. Even the regular AlphaFold fails here. It can tell if someone slipped a sticky note on your back, but it cannot tell you who did it. Now look at Figure one from the paper. Well, that looks like a wiring diagram for a spaceship. Not to worry, we break it down here. So now we are trying to find the culprit. Who did it? The AI puts all 372 suspects together, like a police lineup. Now we look at the tag slapped on the poor victim's back. Now here is the problem. Older tools looked at the tag and a tiny patch around the tag. Figure one shows us that the real culprit often gets away. Now a kinase often grips the protein to hold it steady while it slaps the tag on it. And here's the key. Each suspect grabs onto the victim a bit differently. So when we zoom out, oh yes. Now hold on to your papers, fellow scholars, because sure enough, they found different kinds of marks. And these marks are like the signature moves for criminals. They are often different. It's like the bandits leaving the faucets running in Home Alone. You can spot their crimes from a mile away. So in short, zoom out because the real clues are far away from the crime scene. Absolutely brilliant work. Okay, so what is the hard value here? How does it improve our lives? Well, this could help us develop better drugs against cancer and autoimmune.

【译】封锁失灵的激酶。这有点像把坏机器人从社交媒体上踢出去。那么他们是怎么做到的，亲爱的学者同仁们？这里是 Two Minute Papers，我是 Károly Zsolnai-Fehér 博士。嗯，对大多数磷酸标签来说，有 372 种人类激酶可能是作案者。是谁干的？在实验室里验证这件事要花无数时间。而且还非常昂贵。那就直接用 AlphaFold 这个 AI，对吧？不行。就连常规的 AlphaFold 在这里也失败了。它能判断有没有人在你背上偷偷贴了一张便利贴，但它没法告诉你是谁贴的。现在看看论文里的图 1（Figure 1）。嗯，这看起来像一张飞船接线图。别担心，我们在这里把它拆解开来。所以现在我们要找出作案者。是谁干的？AI 把全部 372 名嫌疑人放在一起，就像警察列队指认一样。现在我们来看看拍在那个可怜受害者背上的标签。现在问题来了。旧工具只看标签以及标签周围的一小块区域。图 1 告诉我们，真正的作案者常常就此逃脱。而激酶在贴标签的时候，往往会抓住蛋白质让它保持稳定。关键来了。每个嫌疑人抓住受害者的方式都略有不同。所以当我们退后一步看，哦没错。现在拿好你们的论文，学者同仁们，因为果不其然，他们发现了不同种类的痕迹。而这些痕迹就像是罪犯的标志性手法。它们往往各不相同。这就像《小鬼当家》里那帮土匪让水龙头一直开着。你从一英里外就能认出他们的罪行。所以简而言之，要退后一步看，因为真正的线索离案发现场很远。绝对精彩的工作。好，那么这里实实在在的价值是什么？它如何改善我们的生活？嗯，它可以帮助我们研发更好的药物来对抗癌症和自身免疫

[240s - 360s]

Diseases. Why? Because being able to predict the missing 95% of the interactions could help us show which specific kinase drives a patient's tumor. So they have made more than 150 million of these precomputed predictions across six lifeforms: human, mouse, fruit fly, worm, and two kinds of yeasts. And no, they haven't tried politicians yet. Now, academic biologists can search this database for free for their research. Love it. Now, before we pop the champagne, this technique is not perfect. We do the real talk here. So one, AFK only tells us if the suspect could slap the tag on, not whether they actually did it. Two, it skips tyrosine kinases, which are huge in cancer research. So it is by no means perfect, but something that took months of blind guesswork now only takes days. And I am sure it will take only minutes. Two more papers down the line. So this is an incredible leap forward for humanity. And if I am reading this right, code and model weights will be published later. What a time to be alive! And earlier, I was given the incredible honor of interviewing three people from this group, which I can barely believe happened. And yes, you can actually see me in these videos. I just wanted to sit with them, learn as much as possible, and not look too dumb in the process. Links are in the description. I use Lambda to reproduce AI research papers often in minutes. It's great to train your own models, fine-tune an existing one, run inference, text to image or video, easy peasy. Running a DeepSeek chatbot or agent, super fast, super reliable. Lambda gives you powerful NVIDIA GPUs to run your own experiments. I test ideas from papers I cover, and moments later, results. Love it. Seriously, try it out.

【译】疾病。为什么？因为能够预测那缺失的 95% 的相互作用，可以帮助我们弄清究竟是哪一种特定的激酶在驱动患者的肿瘤。所以他们已经做出了超过 1.5 亿条这样的预先计算的预测，覆盖六种生物：人、小鼠、果蝇、线虫和两种酵母。不，他们还没在政客身上试过。现在，学术生物学家可以免费检索这个数据库来做研究。爱了。不过，在我们开香槟之前，要说清楚这项技术并不完美。我们在这里是讲真话的。第一，AFK 只告诉我们嫌疑人有没有可能贴上这个标签，而不是它是否真的贴了。第二，它跳过了酪氨酸激酶，而酪氨酸激酶在癌症研究中极其重要。所以它绝非完美，但一件曾经需要数月盲目摸索的事，现在只需几天。而且我确信它将只需几分钟。再过两篇论文之后吧。所以这是人类向前迈出的惊人一步。而如果我理解得没错，代码和模型权重将在之后发布。生在这个时代真是太棒了！另外早些时候，我有幸获得了令人难以置信的荣誉，采访了这个团队里的三个人，我到现在都几乎不敢相信这真的发生了。是的，你在这些视频里真的能看到我。我只是想和他们坐在一起，尽可能多地学习，并且在这个过程中别显得太蠢。链接在简介里。我用 Lambda 复现 AI 研究论文，往往几分钟就搞定。它很适合训练你自己的模型、微调现有模型、跑推理、文生图或文生视频，小菜一碟。运行 DeepSeek 聊天机器人或智能体，超快、超可靠。Lambda 给你强大的英伟达 GPU 来跑你自己的实验。我测试我所介绍的论文里的想法，片刻之后就有结果。爱了。真的，去试试吧。

[360s - 363s]

Out now at lambda.com/papers.

【译】现在就上 lambda.com/papers 试试。
