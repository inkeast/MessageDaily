---
title: "一张餐巾纸写得下的六十年难题，AI 称可能解开了：近 900 页证明，Lean 检查通过，仍待同行评审"
date: 2026-12-24T19:47:24+08:00
draft: false
tags: ["灰色信源", "Two Minute Papers", "OpenAI", "AI趋势", "数学", "形式化验证"]
categories: ["podcast-summary"]
summary: "Two Minute Papers 讲解 OpenAI 12 月 19 日公开的 BSD 猜想论文：椭圆曲线上有理点是有限还是无限，六十年无人能判定，穷举与猜测都不可行。主持人称 AI 用一个自创的「墨镜」技巧，让磨砂玻璃后的「灯泡」不再互相淹没，原则上可证明种子点个数并知道何时停止搜索；近 900 页数学、Lean 代码检查通过，但仍在等待同行评审，克雷研究所尚未标记为已解决，且只涉及秩部分、与比特币所用曲线无关。本片由 Lambda 赞助，末段为赞助口播。"
---

## 先说结论

OpenAI 于 2026 年 12 月 19 日公开的一篇论文，声称证明了有理数上椭圆曲线的 Birch and Swinnerton-Dyer 猜想（BSD 猜想）的「秩」部分——这是克雷数学研究所千禧年大奖难题之一，主持人称这是一个 AI 可能解开的又一个「不可能」的问题。真正的矛盾不在「AI 有多强」，而在状态本身：主持人称近 900 页数学的 Lean 代码检查已经通过，但论文仍在等待同行评审，克雷研究所尚未将其标记为已解决——「机器可验证」与「数学界接受」之间出现了一道新的缝隙。解法本身值得一听：主持人称 AI 用了一个来自完全不同数学角落、自己发明的技巧，好比给磨砂玻璃后的灯泡戴上一副墨镜，让原本互相淹没的光可以逐个数清，而这条「灯泡」线索本身就是六十年前人类数学的成果。读者应当关心，是因为这期节目示范了面对「AI 解决千禧难题」类新闻时的合理姿势：先看谁在验证、验证到哪一步、认定机构怎么说，再看技巧本身，最后才看标题里的感叹号。需要披露的是，本期由 GPU 云服务商 Lambda 赞助，末段 [444s–478s] 为赞助口播，本文正文不复述该段。

## 信源说明

- **频道与节目**：Two Minute Papers（YouTube @TwoMinutePapers），视频《OpenAI Just Dropped A Million Dollar Math Bombshell》，链接 [https://www.youtube.com/watch?v=DUvM458rSL4](https://www.youtube.com/watch?v=DUvM458rSL4) 。发布于 2026 年 12 月 22 日（周二），时长 478 秒（8 分 00 秒）。
- **主持人与嘉宾**：Károly Zsolnai-Fehér，Two Minute Papers 创作者，本期为单人讲解、无嘉宾。身份依据视频页公开简介与频道主页 @TwoMinutePapers 核实；视频中亦有本人自报「this is Two Minute Papers with Dr. Károly Zsolnai-Fehér」[260s–277s]。转写中的人名拼写已按公开资料校正为 Károly Zsolnai-Fehér；另一处人名校正为 Grigori Perelman（证明庞加莱猜想的数学家）。
- **赞助披露**：本片由 Lambda（GPU 云服务商）赞助。末段 [444s–478s]（章节「Computational resources」）为赞助口播，内容涉及 Lambda、NVIDIA GPUs、DeepSeek 与 lambda.com/papers。本文正文不复述口播，但读者应知悉节目与赞助商的关系，并在阅读主持人类似「几分钟内复现论文」的说法时把这一背景计入。
- **标题与内容是否相符**：当前标题为「OpenAI Just Dropped A Million Dollar Math Bombshell」；入队时标题为「AI Is Running Out Of Impossible Math Problems」，其后被 UP 主改名。内容与标题基本相符——全片确实围绕 OpenAI 一份声称解决百万美元级千禧问题的论文展开；但视频本身的口径是「声称解决、Lean 检查通过、等待同行评审、克雷研究所尚未标记」，「Bombshell」一词属于 UP 主的强调，而非节目给出的结论。
- **论文链接**：视频简介给出的论文地址为 [https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf](https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf) ，本文未独立核实其内容。
- **转写方式与覆盖情况**：英文自动语音转写，共 4 段：[0s - 120s]、[120s - 240s]、[240s - 360s]、[360s - 478s]，覆盖完整，无受损或为空的时段。除上述两处人名外，未发现其他可核实的机械性转写错误；主持人 [260s–277s] 的圣诞问候与 [444s–478s] 的赞助口播按惯例不写入正文。
- **声明**：本文为转写整理与归纳，数字与说法归属节目及主持人，未做独立核实。

## 一张餐巾纸写得下的六十年难题，为什么没人数得清（[0s–181s]）

视频开场，主持人 Károly Zsolnai-Fehér 抛出一个问题：怎么去数一个可能永远不结束的东西？你可以搜遍整个宇宙十亿年，仍然毫无头绪。接着是本期主角——他说，一个 AI 尝试去证明一个「荒谬的」六十年老想法，而且「可能成功了」[0s–16s]。

这个问题简单到一张餐巾纸就写得下。主持人画了一条 looping elliptic curve（闭合回环的椭圆曲线），任务是找出曲线上所有「干净」的点：干净指坐标为整数（比如 3）或精确分数（比如 −5/2）的点；π 和 √2 虽然优美，在这个问题里却得「出去」[16s–66s]。取决于曲线本身，只会发生两种情况之一：干净点有限多个（比如五个，或者八个），或者无限多个。判定到底是哪一种，正是有理数上椭圆曲线的 Birch and Swinnerton-Dyer 猜想（BSD 猜想）的核心——主持人顺带澄清，这个 BSD 不是那个操作系统。而他说，没有人确切知道答案，每一种情形都是极其刁钻的问题。

为了让人体会有多难，主持人带着观众现场试了一把：把曲线放到一张「格点都是精确分数」的坐标纸上，从大方格开始，看曲线是否恰好穿过格点——没有命中；把格子缩小、变密再来——还是没有。麻烦从这里开始：第一次精确命中所需的格子可能细到什么程度？主持人称，如果这是真的坐标纸，方格会比一个原子还小「万亿倍」——去文具店要这个试试看。而且每一个格点都对应一个不同的分数，要找命中就得一个一个地检查 [66s–120s]。

再往上一层，是主持人标志性的宇宙级类比：就算你把宇宙里每一个原子都变成一台超级计算机，从大爆炸那一刻起每秒检查一万亿个分数，到今天也远远没有做完——「而且因为你用掉了所有原子，我们也不存在了」。那退一步，假设我们作弊，直接认定已经有了一次命中，问题就解决了吗？并没有。这个命中可能是一个漂亮简单的分数，也可能长达一百位甚至更长，我们并不知道是哪一种，所以必须先猜出来——主持人说，这像破解一个一百位的密码，还没有「忘记密码」按钮，宇宙热寂可能比我们猜中更早到来。到这里他说，应该不难看出为什么六十年来没有人能解开它 [120s–181s]。

## OpenAI 的近 900 页证明：Lean 检查通过、克雷尚未认可，解法像一副墨镜（[181s–444s]）

就在这个「六十年没人能解」的问题上，主持人称，OpenAI 的 AI 系统上传了一份声称已经解决了它的研究工作——他补一句玩笑：它还是解不了 OpenAI 自己的模型命名。这份工作接近 900 页数学，「试试塞到我们的餐巾纸上」[181s–210s]。

状态要分三层说：主持人称，Lean 代码检查已经通过；论文仍在等待同行评审；克雷研究所（Clay Institute）尚未把它标记为已解决——「不管你在媒体上听到了什么」。他坦承自己远不够资格说看懂了全部，只是也许懂了一点精髓，而这一点「令人惊讶、非常有趣」[210s–240s]。若解法正确，会附带一百万美元奖金——主持人估计大约是「为解决它烧掉的 token 价格的一半」，「订阅价要涨了，让那成为 OpenAI 的问题和我们的问题」[240s–260s]。也正因为媒体对这项工作「谈的是一切，除了工作本身」，他说这期要谈数学本身。

精髓从「种子」讲起。曲线无限延伸，不可能追踪每一个命中，有时连一个都找不到；但可以找「种子」（seed）——特殊的起始命中。找到一个，就能在它上面画切线、连接命中点，它会自动生成无穷的新命中。于是六十年之谜变成：这样的种子有多少个 [277s–320s]。数学家六十年前就找到了线索：把种子想成磨砂玻璃后面的灯泡——漆黑一片是零，一点微光是一，但两个、三个、四个以上亮起来，光就洗成一片纯白，分不清了 [320s–360s]。

AI 提议的解法，在主持人看来，「像是发明了一副墨镜」——一个来自完全不同的数学角落、而且是它自己发明的技巧。墨镜把灯泡调暗一点，光不再互相渗透，于是可以「数得一清二楚」。回到曲线，原则上就能精确证明种子点有多少个；更好的是，终于知道什么时候该停止搜索——不然就会变成「半夜了，再看一个分数，就一个，我保证」[339s–420s]。

如果解法成立，主持人称，这是又一个被 AI 解决的「不可能」千禧年问题——七个里的三个或四个，「取决于我们接受什么算解决」；他还开了个玩笑：如果让 OpenAI 来画柱状图，那就是七个里解决了八个。他提醒，AI 时代之前只有一个千禧问题被人手工解开过，那是 Grigori Perelman——「尊重这场游戏」；而即便是这次 AI 尝试，也站在六十年人类数学的肩膀上，包括那条磨砂玻璃线索 [420s–440s]。

最后两条注记是这期最该记住的边界。第一，这项工作声称证明的是问题的「秩」（rank）部分——百万美元奖项对应的版本——而不是精确的首项系数公式。第二，这不是保障比特币等加密系统安全的那个椭圆曲线问题，所以不会破解任何加密系统；用主持人的话说：「你的比特币安全吗？我不知道，但这项工作不会把它从你身边拿走」[420s–444s]。

## 这期节目意味着什么

对行业而言，这期节目记录的是一个中间态的诞生：AI 已经能产出通过形式化检查、篇幅近 900 页的千禧问题候选证明，但「解决」的认定权仍握在同行评审与克雷研究所手里。主持人那句「媒体谈的是一切，除了工作本身」，点出的正是这种中间态的典型症状——声量先于验证，标题先于论文。与此同时，他把 AI 的技巧明确放回六十年人类数学的脉络里（那条磨砂玻璃线索），这既是对「AI 取代数学家」叙事的校正，也提示未来一段时间人类数学家的核心工作会向「判断、命名、推广 AI 找到的技巧」倾斜。而「七个里三个或四个，取决于接受什么算解决」这句话，预示着「AI 解决数」会长期作为宣传指标存在，与官方认定数并存。

对读者而言，可以带着三个观察点去看后续：同行评审是否通过、克雷研究所是否改状态、那副「墨镜」是否被人类数学家接手并用到别的问题上。在此之前，把「Lean 检查通过」理解为「机器没找到错」，而不是「数学界已经接受」；把「椭圆曲线」四个字拆开看——本期证明的对象与比特币等加密系统所依赖的是同一个名字下的不同问题，不必因此担心密码学安全。面对下一则「AI 解决 X」的新闻，先问验证者是谁、验证到哪一步、谁有权认定，再看技巧——这比任何标题里的感叹号都可靠。

## 行业机制与启发

### 链条一：形式化检查制造了「已验证」与「已接受」之间的新中间态

- **变化/信号**：OpenAI 的 AI 系统公开近 900 页声称解决 BSD 猜想秩部分的证明，Lean 代码检查通过，但论文等待同行评审、克雷研究所未标记为已解决 [181s–240s]。
- **直接原因**：Lean 一类证明检查器让「每一步都机器可验」成为可能，但数学界与克雷研究所的认定程序仍以人类同行评审为准；两套制度速度不同，缝隙由此出现。
- **谁获得/失去什么**：OpenAI 获得声量与「首个」叙事；评审者与克雷研究所守住认定权，却承担被舆论催促的压力；媒体获得流量，主持人直言它们「谈的是一切，除了工作本身」[240s–260s]；只看标题的读者失去的是对状态的准确判断。
- **二阶影响**：验证能力成为新的稀缺资源——这与同周站内另一篇关于「Anthropic 资助科学家检验 Claude 猜想、验证成瓶颈」的报道指向同一趋势（推断）。
- **未来观察指标**：同行评审结果；克雷研究所对 BSD 条目的状态；是否有独立团队复核 Lean 形式化范围。
- **对读者的启发**：看到「AI 解决 X」，先问三件事——谁在验证、验证到哪一步、谁有权认定。主持人那句「如果让 OpenAI 画柱状图，七个里解决了八个」的玩笑，说的正是口径问题 [420s–432s]。

### 链条二：跨领域迁移技巧的能力，正在成为 AI 做数学的差异点

- **变化/信号**：主持人称 AI 的解法「像是发明了一副墨镜」——一个来自完全不同的数学角落、而且是它自己发明的技巧 [339s–390s]。
- **直接原因**：人类数学家受训练路径与学科分界的约束，倾向在问题所属领域内找工具；AI 在大规模文献与搜索空间里不受这种路径依赖限制（推断，主持人未展开机制）。
- **谁获得/失去什么**：拥有大规模算力与文献访问的实验室获得「技巧搜索空间」的优势；依靠直觉积累的单个研究者在这一项上的相对优势被压缩，但在「判断哪些技巧有意义」上仍是不可替代的一环。
- **二阶影响**：人类数学家的角色从「找到技巧」转向「接住技巧」——判断它是否成立、给它命名、推广到其他问题。主持人强调这次尝试「站在六十年人类数学的肩膀上，包括那条磨砂玻璃线索」[420s–440s]，正是这一分工的注脚。
- **未来观察指标**：那副「墨镜」是否被人类数学家接手、命名并用于其他相关问题；数学系与 AI 实验室的合作岗位是否增加。
- **对读者的启发**：在自己的领域里，把「跨领域工具箱」当作可以刻意训练的能力，而不是等待灵感——AI 已经把「从别的领域借工具」变成常规操作。

### 链条三：从「无限搜索」到「可证明终止」，是比「解出」更实用的跃迁

- **变化/信号**：主持人称，回到曲线上，原则上可以精确证明种子点有多少个，「更好的是，终于知道什么时候该停止搜索」[390s–420s]。
- **直接原因**：精确计数给出终止条件；此前六十年里，搜索既可能一无所获，也可能无限继续（主持人：「半夜了，再看一个分数，就一个」）。
- **谁获得/失去什么**：做计算数论软件与符号计算的人获得可终止算法的理论基础；靠「不可解难题」叙事做内容或营销的一方失去一部分卖点（推断）。
- **二阶影响**：相关算法工具链可能更新；但主持人明确注记，这不是保障比特币等加密系统的那个椭圆曲线问题，不会破解任何加密系统 [420s–444s]——密码学社区预期不受影响。
- **未来观察指标**：是否出现基于该结果的可终止算法实现；密码学社区是否发布任何影响评估（预期无）。
- **对读者的启发**：不要被同一个名字吓到或诱惑——「椭圆曲线」在千禧问题里与在加密系统里是同名不同题；读到「X 被解决」时，先确认被解决的是哪个 X。

### 链条四：奖金与成本脱钩，前沿 AI 的「突破账本」要看算力列

- **变化/信号**：主持人估计，若解法正确附带的一百万美元奖金，「大约是为解决它烧掉的 token 价格的一半」，随即玩笑「订阅价要涨了」[210s–260s]。
- **直接原因**：长链推理与大规模搜索的算力成本，已超过传统学术激励的量级（主持人玩笑口吻，数字未经核实）。
- **谁获得/失去什么**：实验室承担成本，并可能通过订阅价格向用户分摊；用户在为前沿能力的「副产品」付费；学术奖项的货币激励在这一量级上让位于声誉激励。
- **二阶影响**：若此类尝试常态化，「AI 解决千禧问题」的瓶颈可能从「能不能」变成「值不值得再算一次」（推断）。
- **未来观察指标**：OpenAI 是否披露此类研究的算力投入；订阅价格走势。
- **对读者的启发**：评估前沿 AI 的「突破」时，把算力成本与验证成本并排看，不要只看奖项金额。

## 参考来源

- 节目：Two Minute Papers（Károly Zsolnai-Fehér），《OpenAI Just Dropped A Million Dollar Math Bombshell》，2026-12-22 发布，时长 8 分 00 秒：[https://www.youtube.com/watch?v=DUvM458rSL4](https://www.youtube.com/watch?v=DUvM458rSL4)
- 论文（视频简介给出，本文未独立核实）：OpenAI math 仓库 2026-12-19 版手稿《On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over Q》：[https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf](https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf)
- 主持人与频道身份核实依据：视频页公开简介及 YouTube 频道 @TwoMinutePapers 的公开信息。
- 赞助商：本期由 Lambda（GPU 云）赞助，末段为赞助口播，口播给出的地址为 lambda.com/papers。

### 站内相关文章

- 同频道前作，OpenAI 杨-米尔斯「突破」与机器检查之后的拆解：[https://inkeast.github.io/MessageDaily/posts/2026-11-20-two-minute-papers-yang-mills-utter-chaos/](https://inkeast.github.io/MessageDaily/posts/2026-11-20-two-minute-papers-yang-mills-utter-chaos/)
- 同周报道，Axiom / openssl 的 Lean 证明相关：[https://inkeast.github.io/MessageDaily/posts/2026-12-22-aiam-monday-frazier-model-governance-observatory-carina-hong-axiom-openssl-lean-proof/](https://inkeast.github.io/MessageDaily/posts/2026-12-22-aiam-monday-frazier-model-governance-observatory-carina-hong-axiom-openssl-lean-proof/)
- 同周报道，Anthropic 资助科学家检验 Claude 猜想、验证瓶颈：[https://inkeast.github.io/MessageDaily/posts/2026-12-22-ai-daily-brief-claude-conjectures-verification-bottleneck-lab-power/](https://inkeast.github.io/MessageDaily/posts/2026-12-22-ai-daily-brief-claude-conjectures-verification-bottleneck-lab-power/)
- Claude 参与证明黎曼假设的站内报道：[https://inkeast.github.io/MessageDaily/posts/2026-11-25-matt-berman-ai-solve-mathematics/](https://inkeast.github.io/MessageDaily/posts/2026-11-25-matt-berman-ai-solve-mathematics/)

文中所有嘉宾口径均为对话中的陈述，本文未做独立核实（本期无嘉宾，所有口径均来自主持人在视频中的陈述）。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Dr. Karo Jonahifahir | Dr. Károly Zsolnai-Fehér | Two Minute Papers 主持人 Károly Zsolnai-Fehér 的公开姓名拼写（站内既有文章同写法） |
| That was Gregory Perelman | That was Grigori Perelman | 数学家 Grigori Perelman（证明庞加莱猜想）的通行英文拼写 |

## 转写原文（修正版）

[0s - 120s]

How do you count something that might never end? You could search the whole universe for a billion years and still have no idea. And here, an AI tried to prove an absurd 60-year-old idea, and remarkably, it might have worked. So this is the problem. So simple and elegant, it fits on a napkin. This describes a looping elliptic curve. Now, the task is to find every point on this curve that is clean. Clean means a whole number, like three, or an exact fraction, like minus five over two. Yes, pi and square root of two. You are beautiful. But for this problem, get out of here. Now, depending on the curve, one of two things happens. There are finitely many clean points. For instance, five, or maybe eight of them. Or there could be infinitely many points. Telling which one is at the heart of the Birch and Swinnerton-Dyer conjecture for elliptic curves over rational numbers. The BSD conjecture, in short. And no, it's not the operating system. So what is the answer? Well, no one knows for sure. For every case, it is a devilishly difficult problem. But let's try right now together. Let's put this beautiful curve on graph paper whose corners sit at exact fractions. We start with big squares and look for places where the curve passes exactly through a corner. Well, no luck. So what now? Now we shrink the grid, so it's a bit denser, and start again. Also, no luck. Yup. Of course, here is problem number one. The first exact hit might require a grid so fine that if this were real graph paper, the squares would be far smaller than an atom. In fact, trillions of times smaller. Try asking for that in the office supply store and see what happens. Now, to find a hit, we would have to check those tiny corners one by one.

【译】你要怎么数一种可能永远没有尽头的东西？你可以搜遍整个宇宙十亿年，仍然毫无头绪。而在这里，一个 AI 试图证明一个荒诞的 60 年前的想法，而且了不起的是，它可能真的成功了。问题是这样子的：它如此简单优雅，能写在一张餐巾纸上。它描述的是一条打圈的椭圆曲线（elliptic curve）。现在的任务是找出这条曲线上所有"干净"的点。干净的意思是整数，比如三，或者一个精确的分数，比如负二分之五。没错，π 和根号二，你们很美，但在这道题里，请出去。接下来，取决于曲线的不同，会发生两种情况之一：要么干净点只有有限多个，比如五个，或者也许是八个；要么点有无穷多个。判断到底是哪一种，正是关于有理数上椭圆曲线的 Birch and Swinnerton-Dyer 猜想的核心，也就是简称的 BSD 猜想。不，它不是那个操作系统。那答案是什么？嗯，没人确切知道。对每一种情形，它都是一道难得要命的题。不过现在，让我们一起试一试。我们把这条美丽的曲线放到一张方格纸上，让方格的角点都落在精确的分数上。我们先从大方格开始，找曲线恰好穿过角点的地方。嗯，没找到。那现在怎么办？我们把网格缩小一点，让它更密一些，再重来一遍。还是没找到。嗯。当然，第一个难题就在这里：第一个精确命中所需的网格可能细到这种程度——如果这是真的方格纸，那些小方格会远远小于一个原子，事实上小上万亿倍。去文具店试试买这个，看看会发生什么。而为了找到一个命中，我们就得把那些微小的角点一个一个检查过去。

[120s - 240s]

Because each of them is a different fraction. That is trouble again. Why? Because even if you turned every single atom in the universe into a supercomputer checking a trillion fractions every second since the Big Bang, you still wouldn't even have come close to finishing. And since you used every atom, we don't exist anymore. Thanks for that. But let's cheat for a moment and say we have it anyway. And yes, fellow scholars, we have a hit. So where do we have a hit? This can be a nice and easy fraction, or it can be a hundred digits long, or even longer. Which one is it? Well, we don't know. So we have to guess it first, which is like cracking a hundred-digit-long password with no forget-password button. Once again, I hope you have time because the heat death of the universe might come before we finish it. My goodness, this problem is not getting easier, is it? I think it is now easy to see why no human could solve it for 60 years. And then OpenAI's AI system uploaded a research work that claims to have solved it. But it still can't solve OpenAI's own model naming. So there's that. Now it's almost 900 pages of mathematics. Try to fit that on our napkin. Now the Lean code checks passed, but the paper is awaiting peer review, and the Clay Institute has still not marked it as solved, despite what you hear in the media. Now I am not nearly qualified to say that I understand all of it. Not even close. But I maybe understand a tiny bit of the essence of the solution. It is surprising and very fun, and I would like to share it with you. And if the solution is correct, it comes with a one-million-dollar prize, which is probably half of the price of the tokens burned on solving it. But let that be OpenAI's problem and our problem.

【译】因为每一个角点都是不同的分数。这又是个麻烦。为什么？因为就算你把宇宙里的每一个原子都变成一台超级计算机，从大爆炸（Big Bang）开始每秒检查一万亿个分数，你也远远做不完。而且既然你用掉了所有原子，我们也就不存在了。真是谢谢你了。不过让我们作个弊，先假设我们已经有了一个命中。是的，各位学者同侪，我们命中了。那我们在哪里命中的呢？它可能是一个漂亮又简单的分数，也可能长达一百位数字，甚至更长。到底是哪一个？嗯，我们不知道。所以我们得先把它猜出来，这就像破解一个一百位长的密码，而且没有"忘记密码"按钮。我再说一次，希望你时间充裕，因为宇宙热寂可能会在我们做完之前到来。我的天，这道题真是一点也没变简单，对吧？我想现在很容易看出为什么 60 年来没有人类能解开它了。然后 OpenAI 的 AI 系统上传了一篇研究工作，声称已经解决了它。但它还是解决不了 OpenAI 自己的模型命名问题。所以也有这么回事。这可是将近 900 页的数学。试试把它塞到我们的餐巾纸上吧。目前 Lean 代码检查已经通过，但论文还在等待同行评审，而且克雷数学研究所（Clay Institute）也还没有把它标记为已解决，不管你在媒体上听到了什么。我远没有资格说我理解了它的全部，差得远呢。但也许我理解了这解法本质的一小部分。它出人意料而且非常有趣，我想和你们分享。如果这个解法是正确的，它会带来一百万美元的奖金——这大概只相当于为解开它所烧掉的 token 价格的一半。不过那是 OpenAI 的问题，也是我们的问题。

[240s - 360s]

The subscription price goes up. Now, note that we also talk about the mathematics here, the real research work, because once again, the media is very loud about this work, and you guessed it right. They talk about absolutely everything but the work itself. So, onto the paper. But before we do that, due to popular request, I have to do something important first. There we go. Merry Christmas, little robot. Merry Christmas, fellow scholars. Dear fellow scholars, this is Two Minute Papers with Dr. Károly Zsolnai-Fehér. Thank you so much for this too. You are amazing. Now, the curve goes on forever. We can't track down every hit on it. Sometimes we can't even get one, but we can look for a seed. These are the special starting hits. If you find one of those, you can start drawing tangent lines at it and connecting the hits. Why? Well, because it spawns an endless list of new hits on its own. Less work for us. Glorious. So, the 60-year-old mystery is how many of these seeds are there. And mathematicians found the clue 60 years ago. Imagine that those seeds are light bulbs. Okay? But these light bulbs are sitting behind a frosted glass window, and the question is, how many light bulbs are in there? If you see pitch black, easy peasy, zero. If you see a dim glow, then it's one light bulb. But if you turn on two, three, four, or more, oh oh, they just wash out to one pure white glow. So, how does the AI's proposed solution work? Well, hold on to your papers, fellow scholars, because it kind of invented sunglasses to see the light bulbs better. This is a trick from a completely different corner of mathematics that it invented itself, and these sunglasses dim the light bulbs a bit, and look, their light.

【译】订阅价就涨了。注意，我们在这里也要谈谈数学本身，也就是真正的研究工作，因为媒体再一次对这项工作大声嚷嚷，而你猜对了：他们什么都谈，就是不谈工作本身。那么，进入论文。但在那之前，应大众的要求，我得先做一件重要的事。好了。圣诞快乐，小机器人。圣诞快乐，各位学者同侪。亲爱的各位学者同侪，这里是 Two Minute Papers，我是 Károly Zsolnai-Fehér 博士。为这一点也非常感谢你们。你们太棒了。那么，这条曲线无限延伸，我们没法追踪它上面的每一个命中。有时我们连一个都找不到，但我们可以找"种子"。这些是特殊的起始命中点。如果你找到了其中一个，就可以开始在它上面画切线，并把命中点连起来。为什么？因为它自己就会衍生出一长串无穷无尽的新命中点。我们就少干活了。光荣。所以这个 60 年的谜团就是：这样的种子有多少个。而数学家们在 60 年前就找到了线索。想象这些种子是灯泡，好吗？但这些灯泡装在一扇磨砂玻璃窗后面，问题是：里面有多少个灯泡？如果你看到一片漆黑，简单，零个。如果你看到微弱的光，那就是一个灯泡。但如果你打开两个、三个、四个或更多，哦哦，它们就会混成一片纯白的光。那么，AI 提出的解法是怎么做的呢？抓紧你们的论文，各位学者同侪，因为它简直是发明了一副太阳镜，好把灯泡看得更清楚。这是它自己发明的一个来自数学完全不同角落的技巧，这副太阳镜让灯泡稍微暗了一点，你看，它们的光——

[360s - 478s]

It does not bleed into each other anymore. We can count them clear as day. So back to the curve. Now, in principle, we can prove exactly how many seed points there are. And even better, finally, we know when to stop searching. Otherwise, we just say, "Come on, it's the middle of the night. Just one more fraction. Just one, I promise. " And if the solution turns out correct, that means another impossible Millennium problem has been solved by AI. That makes it three or four out of seven, depending on what we accept as a solution. And eight out of seven is solved if you let OpenAI draw the bar charts. Now, previously, only one was solved by hand by a human before the age of AI. That was Grigori Perelman. Respect the game. But note that even this AI attempt stands on 60 years of human mathematics, including that frosted glass clue. What a time to be alive! Now, two quick notes. One, this claims to prove the rank part of the problem. This is the million-dollar prize version, and not the exact leading coefficient formula. Two, this is not the elliptic curve problem that secures Bitcoin and other encrypted systems. So this work does not break any of those. So is your Bitcoin safe? I don't know, but this work will not take them from you. I use Lambda to reproduce AI research papers often in minutes. It's great to train your own models, fine-tune an existing one, run inference, text to image or video, easy peasy. Running a DeepSeek chatbot or agent, super fast, super reliable. Lambda gives you powerful NVIDIA GPUs to run your own experiments. I test ideas from papers I cover, and moments later, results. Love it. Seriously, try it out now at lambda.com/papers.

【译】——不再互相混在一起了。我们可以一清二楚地把它们数出来。回到曲线上。现在，原则上我们可以精确证明有多少个种子点。更好的是，我们终于知道什么时候该停止搜索了。不然我们只会说："拜托，现在是半夜，再算一个分数就好。就一个，我保证。"而如果这个解法最终被证明是正确的，那就意味着又一个不可能的千禧年大奖难题（Millennium problem）被 AI 解决了。这样七个里就解决了三个或四个，取决于我们把什么算作解。而如果让 OpenAI 来画柱状图，那就是七个里解决了八个。此前，在 AI 时代之前，只有一个曾被人类亲手解决，那就是格里戈里·佩雷尔曼（Grigori Perelman）。致敬这份实力。但请注意，即便是这次 AI 的尝试，也建立在 60 年的人类数学之上，包括那个磨砂玻璃线索。活在这个时代真好！现在说两点小提示。第一，这项工作声称证明的是这个问题中的秩（rank）部分，也就是那百万美元奖金的版本，而不是精确的首项系数公式。第二，这并不是保障 Bitcoin 和其他加密系统安全的那个椭圆曲线问题。所以这项工作不会攻破其中任何一个。那你的 Bitcoin 安全吗？我不知道，但这项工作不会把它从你手里夺走。我常用 Lambda 在几分钟内复现 AI 研究论文。它很适合训练你自己的模型、微调现有模型、跑推理、文生图或文生视频，轻轻松松。跑一个 DeepSeek 聊天机器人或智能体，超快、超可靠。Lambda 给你强大的 NVIDIA GPU 来跑你自己的实验。我测试我报道的论文里的想法，几分钟后就有结果。爱了。认真说，现在就去 lambda.com/papers 试试吧。
