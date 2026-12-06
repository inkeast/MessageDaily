---
title: "RSA 没有被破解：量子捷径是真的，但起步成本是星系级"
date: 2026-12-06T18:58:12+08:00
draft: false
tags: ["灰色信源", "Two Minute Papers", "Anthropic", "密码学", "量子计算", "Claude", "AI for Science"]
categories: ["podcast-summary"]
summary: "2026 年 11 月 28 日，「AI 实验室破解 2048 位 RSA」的传闻与 21 位密码学家发起的审查组同时出现，媒体跟进末日式标题。讲者按时间线梳理：Anthropic 发布的四篇格密码论文与 Lean 证明、审查组与 Cloudflare 的解读均确认这不是 RSA 被破解。Claude 确实找到利用格重复结构的量子捷径，但起步远超 2 的 1000 次方量子步，交叉点远超现实参数；283 页论文由 81 条 Lean 主定理支撑并通过机器检验。核心判断：评估「破解」类新闻，先看硬件前提与起步成本，再看曲线斜率。"
---
## 先说结论

2026 年 11 月 28 日，「某 AI 实验室破解了 2048 位 RSA」的传闻在社交媒体拿下数百万播放，媒体随之以「末日级漏洞」式标题跟进 [30s–75s]。但按讲者梳理的时间线，Anthropic 11 月 30 日发布的四篇论文与 Lean 证明、审查组的初步声明、Cloudflare 12 月 1 日的官方解读指向同一结论：这是一个关于格密码的理论结果，不是 RSA 被破解，已部署系统不受影响 [75s–120s]。真正的矛盾不在「有没有漏洞」，而在一条量子捷径的真实性与它的入口成本之间：讲者称 Claude 确实找到了利用格的重复结构的捷径，但仅起步就需要远超 2 的 1000 次方个量子步，比宇宙中的原子还多 [250s–340s]。对读者而言，这期有两层价值：一是学会在「破解」标题面前先问硬件前提与参数规模；二是看到 AI 产出的 81 条 Lean 定理全部通过机器检验——讲者说，这才是几乎没人谈论的部分 [440s–470s]。

## 信源说明

- 频道/节目：Two Minute Papers，主持人 Károly Zsolnai-Fehér（据频道公开信息核实；转写误作 Cano Jonaifahir），单人讲解，无嘉宾。
- 视频标题：Claude's New Discovery Is Not What You Think（排队时旧题「Claude's Cryptography AI: Things Got Out of Control」，UP 主后来改题）。
- 发布日期：2026-12-03；时长 554 秒（9 分 14 秒）。
- 转写覆盖：5 段，0–554 秒，无缺口。
- 归属说明：文中「讲者称」均指主持人陈述；他转述的 Anthropic、密码学事件审查组、Cloudflare 口径为节目内的二手引用。
- 标题与内容：基本相符——核心确实是「新发现不是你想的那样」；但标题未点明主题是格密码与量子算法。
- 转写方式：本地 Qwen3-ASR 对英文音轨的转写，附录附逐段中文翻译。
- 文中所有讲者口径均为节目中的陈述，本文未做独立核实。

## 十天时间线：从 MIT 闭门工作坊到「RSA 被破解」传闻

讲者开场坦言并不想谈这个话题，但「媒体标题已经完全失控」，于是先捋时间线，再回到这个科学频道想谈、却几乎没人讨论的论文本身 [0s–20s]。

2026 年 11 月 16 日，Anthropic 在 MIT 一场仅限受邀的工作坊上，私下向科学家分享了新的格密码（lattice cryptography）发现 [20s–30s]。11 月 28 日恐慌开始：21 位知名密码学家发起成立「密码学事件审查组」（Cryptography Incident Review Group），并上传一个「声明即将发布」的占位页；同一天，社交媒体开始流传「某 AI 实验室破解了 2048 位 RSA」的帖子，收获数百万播放。讲者提醒，若属实，互联网安全的支柱会一夜崩塌，网银与私人消息首当其冲 [30s–60s]。随后媒体开足马力，他看到的标题包括「末日级密码学漏洞」「传闻中的重磅炸弹」「震惊科学家」「AI 解密噩梦」[60s–75s]。

真的吗？11 月 30 日，Anthropic 在 GitHub 发布四篇论文与 Lean 证明，讲者称这证实它是有趣的理论结果，而非 RSA 被破解；审查组同日的初步声明确认已部署系统不受影响——用讲者的话说，「没有任何东西因为这些工作被黑」[75s–105s]。12 月 1 日，Cloudflare 的官方解读确认后量子密码学是安全的：攻击纯属理论，依赖尚不存在的量子硬件 [105s–120s]。

## 从二维点阵到五百维：格密码在做什么

硬件有多「不存在」？讲者转述 Cloudflare 的说法：至少需要数十亿逻辑量子比特的容错量子计算机 [120s–125s]；研究者估算，这种攻击的规模所需的原子数超过整个可观测宇宙。讲者调侃这台电脑得有几个宇宙那么大，「NVIDIA 应该还没开始卖」[125s–150s]。

接着讲者用比喻解释那篇 283 页论文的主题——格密码 [150s–240s]。想象一张像歪斜坐标纸的二维点阵：把秘密消息变成其中一个点，经不安全的开放信道发给朋友。拦截者能直接读出，是因为看到的就是你选的那个点，一眼可辨。把秘密点轻轻推离中心？二维里黑客仍能瞬间找到最近的点。换到三维，点阵变成一团漂浮的点云，这一推让问题难了很多。讲者承认 500 维没人想象得出，但从二维到三维的跃迁可以推断：维度每加一层，问题指数级变难，到 500 维乃至 1000 维，对攻击者已无望；而持私钥的朋友仍能瞬间解开。这就是格密码。

## 发现一与发现二：捷径真实存在，但入口成本是星系级

讲者挑出论文中他认为最重要的三项发现 [240s–250s]。发现一：以往研究者认为，把格变大——具体说是把每个重复块变大——会让破解难度指数级上升；但讲者称 Claude 发现这对量子计算机并不成立。原因是现有标准里的格并非完全随机，而是带重复结构。讲者的比喻是一座大到迷路的城市，直到你发现每个街区的路网布局都一样——量子计算机可以利用这一点，Claude 意识到它能在这座迷宫里抄一条「小捷径」，把难度曲线大幅压低 [250s–300s]。

发现二解释了互联网为何还没崩：这条捷径的起步成本既不小也不大，而是「星系级」的。针对今天的加密标准，仅起步就需要远超 2 的 1000 次方个量子步，比宇宙中的原子还多。讲者把它比作圣诞老人送的全新传送装置：开机要等一会儿，「不用担心，不会太久，也就 100 亿年」[300s–340s]。

## 两线交叉与前向保密：为什么现实里仍然安全

那研究者为什么还要在意？讲者指出一处值得看的地方 [340s–400s]：随着重复块越来越大，已有的攻击越来越慢，而 Claude 的攻击减速少得多，两条线终会交叉，越过那条线 Claude 获胜。但代价是问题规模要大到荒谬，远超任何实际需要；在现实参数下，旧攻击仍然快得多，而且同样无望。

针对「先收割、后解密」（harvest now, decrypt later）——攻击者现在录下加密对话、将来再解——讲者表示他甚至认为这条路对这个攻击也走不通 [400s–440s]：Signal 等现代加密系统把后量子加密与前向保密（forward secrecy）配对，系统会丢弃密钥并生成新密钥，可能每条消息都换一次；攻击者要跑几十次、乃至上千次星系级攻击，才能读到未来的消息。

## 81 条 Lean 定理与一则被恐慌淹没的结论

发现三：为了证明 283 页的核心结果为真，论文由 81 条主定理支撑，全部以 Lean 语言编码——计算机可以检查其正确性，而且「全部通过」[440s–460s]。讲者感叹 AI 做了不可思议的工作，并引用了多位匈牙利科学家的成果，其中包括他「多次让其失望」的数学老师，转写名为「Katalin Fritzel」（疑为匈牙利数学家 Katalin Friedl，未核实）；他说这位老师彻底改变了自己看世界的方式 [460s–470s]。

最后讲者把镜头对准这条视频本身 [470s–554s]：讲清「到底发生了什么、研究到底说了什么」的内容，播放量恐怕只会是那些未经核实的谣言与恐慌营销的一小部分。他说自己的目标从来不是百万播放，而是告知观众、与大家一起学习，并感谢观众陪伴了一千多期论文视频。谈到恐慌营销，他说「这就是当今媒体的运作方式，令人心碎」；于是有了那句一语双关的收尾：在技术上，他说「多好的时代」；在媒体上，他也说「多好的时代」。

## 行业机制与启发

**链条一：权威的「预告式沉默」如何给谣言让路。**
变化/信号：11 月 28 日，21 位密码学家发起的审查组先上传「声明即将发布」占位，同日「破解 2048 位 RSA」的传闻开始扩散；论文与声明 11 月 30 日才落地 [30s–105s]。
直接原因：权威集体「有话要说但还没说」制造了信息真空，传闻在两天里填补空白（推断）。
谁获得/失去什么：恐慌标题拿到数百万播放；讲者预计讲清真相的内容只能拿到「一小部分」播放 [470s–480s]；公众失去的是对密码学现状的可信判断。
二阶影响：此后「即将发布」的占位本身可能被当作行情信号，读者要么脱敏要么过度反应（推断）。
未来观察指标：同类事件中权威声明与论文公开的时间差；辟谣内容与恐慌内容的播放/转发比。
对读者的启发：看到「即将发布」先等原始文本，再下判断。

**链条二：结构性效率 → 量子捷径 → 起步成本主导一切。**
变化/信号：讲者称 Claude 发现现有标准的格带重复结构，量子算法可借此抄捷径，难度曲线被压低 [250s–300s]。
直接原因：重复结构是为实用性引入的，格并非完全随机。
谁获得/失去什么：理论密码学家得到一条新攻击曲线；攻击者在现实中一无所获——起步就要远超 2 的 1000 次方量子步 [300s–340s]；两线交叉所需的问题规模远超任何实际需要 [360s–400s]。
二阶影响：未来参数设计可能要在「结构带来的效率」与「结构带来的攻击面」之间重新取舍（推断）；「先收割、后解密」也被前向保密放大成几十乃至上千次星系级攻击 [400s–440s]。
未来观察指标：后续标准草案是否减少重复结构；对交叉点所需规模的估算是否被下修。
对读者的启发：评估「破解」类突破，先看起步成本与硬件前提，再看曲线斜率。

**链条三：可机检证明 → 信任成本下降。**
变化/信号：283 页论文的核心结果由 81 条主定理支撑，Lean 编码、计算机可检、全部通过 [440s–460s]。
直接原因：Lean 把「可信」从「读完 283 页」变成「跑一遍检查器」（推断）。
谁获得/失去什么：读者与审稿人获得低成本核验路径；靠篇幅与权威背书换取信任的旧机制相对贬值。
二阶影响：可机检证明与恐慌标题之间的信任落差更醒目；AI 做数学的能力被重新定价（推断）。
未来观察指标：AI 产出的数学论文是否默认附 Lean 等证明助手代码；形式化覆盖率。
对读者的启发：判断 AI 科研成果，先找可机检的那部分。

**这对理解「AI 破解密码」类新闻意味着什么。** 这期节目给出的不是「安全」或「不安全」的二选一，而是一种分层判断：算法层面有新捷径是真的，硬件层面不存在也是真的，参数层面交叉点远不可及还是真的——三者同时成立，才是「理论结果、非 RSA 被破解」的完整含义。

**我应如何观察。** 下次再看到「末日级漏洞」标题，先找三个数：需要多少逻辑量子比特、起步要多少步、交叉点对应多大的参数。三个数缺一个，就先按讲者的办法——让「冷冰冰的研究论文」代替标题给自己降温 [120s–150s]。

## 参考来源

- 节目：Two Minute Papers，《Claude's New Discovery Is Not What You Think》，https://www.youtube.com/watch?v=rQktQuQajV0 （2026-12-03 发布，时长 9 分 14 秒）
- 节目页称：
  - 视频此前标题为「Claude's Cryptography AI: Things Got Out of Control」，后改为现题。
  - 简介给出论文链接：https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf ；论文与证明所在目录：https://github.com/anthropics/formal-math/tree/main/lattices
  - 简介含赞助商 Lambda 的口播与推广链接（lambda.com/papers），本站不转载。
- 站内相关阅读：
  - [人类打不开的锁，不再等于安全的锁：Wes Roth 解读 Anthropic 触发的密码学紧急评审小组——从 RSA 传闻、超级项目经理 Claude 到正在下沉的格救生艇](https://inkeast.github.io/MessageDaily/posts/2026-12-02-wes-roth-anthropic-cirg-cryptography-lattices/)——同一事件的另一位解读者视角。
  - [感恩节后的 AI 加速争论：Dario 否认 handoverism、「Claude 暗中破坏」与「RSA 被破解」传闻，以及给 RSI 设速度限制的立法五原则](https://inkeast.github.io/MessageDaily/posts/2026-12-02-ai-daily-brief-thanksgiving-controversies-anthropic-rsa-pacing-frontier/)——含对该传闻的争论与节奏之争。
  - [没人读完的证明值多少钱：Two Minute Papers 追问黎曼假设证明的压缩进度，并用「称一叠纸」讲 theta 提升](https://inkeast.github.io/MessageDaily/posts/2026-11-26-two-minute-papers-riemann-proof-compression-theta-lift/)
- 文中所有讲者口径均为节目中的陈述，本文未做独立核实。

## ASR 校正表

| 原文 | 校正 | 依据 |
|---|---|---|
| Dr. Cano Jonaifahir | Dr. Károly Zsolnai-Fehér | 据节目页简介核实主持人身份 |
| This is two minute papers | This is Two Minute Papers | 频道名，据节目页核实 |
| lean proofs | Lean proofs | 指定理证明语言 Lean；同篇后文「a language called Lean」已正确识别 |
| Katalin Fritzel | （保留原文） | 转写疑似匈牙利数学家 Katalin Friedl，无法核实，保留原文；正文以「疑为」标注 |
| the complete. … Unverified rumors and fearmongering. Gut. | （保留原文） | 跨段断裂，转写疑似「the completely unverified rumors and fearmongering got」，无法核实，保留原文 |

## 转写原文（修正版）

[0s - 120s]

I don't like talking about this, but I have to because I feel that the media headlines are completely out of control. Let's break down the timeline of what just happened, and then, of course, this is a science channel. I would like to talk about the thing that almost nobody is talking about: the research paper itself. November 16th, 2026, Anthropic privately shares its new lattice cryptography findings with scientists at an invitation-only workshop at MIT. November 28th, the panic starts. 21 prominent cryptographers launch the Cryptography Incident Review Group and uploads a mysterious forthcoming statement placeholder. The same day, posts start appearing on social media about rumors that an AI lab cracked 2048-bit RSA, racking up millions of views. If that were true, the backbone of internet security would collapse overnight, exposing online banking, private messages, and more. And then the media goes into overdrive. I see headlines saying apocalyptic cryptography vulnerability, rumored bombshell, stuns scientists, AI and decryption nightmare. So was all that true? November 30th, Anthropic publishes the four papers and Lean proofs on GitHub, confirming it is indeed an interesting theoretical result, not an RSA break. The Cryptography Incident Review Group releases its initial statement confirming that already deployed systems remain unaffected. Let me state it even more clearly: nothing was hacked because of these works whatsoever. December 1st, Cloudflare publishes an official breakdown confirming that post-quantum cryptography is safe. The attack is purely theoretical and relies on non-existent quantum hardware. Now, just to demonstrate how non-existent this kind of hardware is, Cloudflare notes that it would take a fault-tolerant

【译】我不喜欢谈论这件事，但我必须谈，因为我觉得媒体的标题已经完全失控了。让我们把刚刚发生的事情的时间线拆解一下，然后，当然啦，这是一个科学频道，我想聊聊那个几乎没人在谈的东西：研究论文本身。2026 年 11 月 16 日，Anthropic 在麻省理工学院（MIT）一场仅限受邀者参加的研讨会上，私下向科学家们分享了它全新的格密码研究成果。11 月 28 日，恐慌开始了。21 位知名密码学家发起成立了密码学事件审查组（Cryptography Incident Review Group），并上传了一个神秘的「声明即将发布」占位页。就在同一天，社交媒体上开始出现帖子，传言说某家 AI 实验室破解了 2048 位 RSA，这些帖子的浏览量一路飙到数百万。如果那是真的，互联网安全的支柱会一夜之间崩塌，把网上银行、私人消息等等全都暴露出来。然后，媒体就彻底开足了马力。我看到的标题写着「末日级密码学漏洞」「传闻中的重磅炸弹」「震惊科学界」「AI 与解密噩梦」。那么，这一切到底是真的吗？11 月 30 日，Anthropic 在 GitHub 上发布了那四篇论文和 Lean 证明，证实它确实是一个有趣的理论结果，而并不是对 RSA 的破解。密码学事件审查组发布了初步声明，确认已经部署的系统不受影响。让我把话说得再清楚一点：这些工作没有让任何东西被破解，一丝一毫都没有。12 月 1 日，Cloudflare 发布了一份官方解读，确认后量子密码学是安全的。这次攻击纯粹是理论性的，而且依赖于一种根本不存在的量子硬件。那么，为了演示一下这种硬件到底有多么「不存在」，Cloudflare 指出，这需要一台容错

[120s - 240s]

Quantum computer with at least billions of logical qubits. Now hold on to your papers, fellow scholars, because researchers estimate that the scale of such an attack would require more atoms than exist in the entire observable universe. Folks, most of us can't even afford a GPU these days. This would take a computer the size of a couple of entire universes. I don't think NVIDIA is selling those yet. And now I need to calm down. You know what calms me down? Cold, hard research papers. Now that is what calms me down. Okay, headline paper, 283 pages. We wish to keep our data safe. So how do we protect that from prying eyes? Imagine a 2D grid with a bunch of dots, like a skewed sheet of graph paper. Now we have a secret message and turn that into one of these dots and send it out to our friend. But it goes through an unsafe, open channel. Now someone who intercepts this message in the open can decode and read it. Why? Because they see our secretly chosen dot, which is trivially simple. You can just eyeball it, right? Message cracked. No good. Instead, let's give this secret dot a little nudge, make it slightly off center. Does that help? Well, the hacker can still eyeball the nearest dot in a split second. However, if we work not in 2D but now in 3D, hmm, look at that. We now have a floating cloud of dots. This little nudge made things much harder. Now imagine 500 dimensions, which of course you can't. Obviously, none of us can. But we can infer that the jump in difficulty from 2D to 3D was huge. And as we keep adding dimensions, the problem gets exponentially harder. By the time we get to 500 dimensions, it's hopeless. And we can

【译】量子计算机，而且逻辑量子比特至少要有数十亿个。各位学者，现在请扶稳你的论文，因为研究者们估计，这种攻击所需的规模，要用到比整个可观测宇宙中存在的还要多的原子。各位，如今我们大多数人连一块 GPU 都买不起。这可是一台得有好几个宇宙那么大的计算机。我觉得 NVIDIA 目前应该还没开始卖这种东西。好了，现在我需要冷静一下。你知道什么能让我冷静下来吗？冷冰冰、硬邦邦的研究论文。对，就是这个能让我冷静下来。好，重头论文，283 页。我们希望自己的数据是安全的。那么，我们要怎么保护它不被人窥探呢？想象一个二维网格，上面有一堆点，就像一张歪斜的方格纸。现在我们有一条秘密消息，把它变成其中一个点，然后发送给我们的朋友。但它要经过一条不安全的公开信道。这时，任何在公开信道上截获这条消息的人，都可以解码并读取它。为什么呢？因为他们能看到我们偷偷选中的那个点，这简直简单到不行。你用眼睛一瞄就能看出来，对吧？消息被破解了。这可不行。那么换个办法，我们给这个秘密点轻轻推一下，让它稍微偏离中心。这样有帮助吗？唉，黑客还是能在一瞬间看出离得最近的那个点。然而，如果我们不在二维、而是现在在三维空间里做这件事，嗯，看哪。我们现在有了一团漂浮着的点云。这轻轻一推让事情难多了。现在想象一下 500 维——这你当然想象不出来。显然，我们谁都不行。但我们可以推断，从二维到三维，难度的跃升是非常巨大的。而随着我们不断加入更多维度，问题会呈指数级变难。等到我们达到 500 维的时候，就已经毫无希望了。而且我们还可以

[240s - 360s]

Easily get up to even 1,000 to make it even more hopeless for the attacker. Bye bye, NSA. Meanwhile, our friend already has a secret key that unlocks this message instantly. This is lattice cryptography. And now the three findings from the paper that I think are most important. One, researchers thought that if we make this grid bigger, specifically by making each repeating block larger, that makes things exponentially harder to crack. Now, Claude found that this is actually not true for quantum computers. But why, dear fellow scholars? This is Two Minute Papers with Dr. Károly Zsolnai-Fehér. It's because the grids in today's standards are not completely random. None at all. They are built with a repeating structure. Imagine a giant city, absolutely impossible to find your way around. And then you recognize, wait a second. Each neighborhood has the same street layout. Now, a quantum computer can take advantage of that, and Claude realized that it can get a cheeky little shortcut through this maze. This bends the difficulty curve way, way down. So at this point, we also established that the internet has not collapsed yet. So why? Finding number two, Claude's shortcut does not have a small starting cost, and it's not a large starting cost. The starting cost, fellow scholars, is galactic. Just to start against today's encryption standards, it would need far more than two to the thousandth power quantum steps. That is more steps than there are atoms in the universe. It's like a shiny new teleportation device that you just got from Santa Claus. But when you turn it on, it says you have to wait a bit for it to boot up. Don't worry, it won't be too long. It will be 10 billion years. So why would researchers care? Well, there is one thing to look at here. As each repeating block

【译】轻轻松松一路加到 1,000 维，让攻击者变得更加绝望。拜拜了，NSA。与此同时，我们的朋友手里早已有了秘密密钥，能瞬间解开这条消息。这就是格密码。那么现在，来看看这篇论文里我认为最重要的三个发现。第一，研究者们曾认为，如果我们把这个网格做大——具体来说，是把每个重复块做大——破解难度就会呈指数级上升。而现在，Claude 发现这对量子计算机来说其实并不成立。可是为什么呢，亲爱的各位学者？这里是 Károly Zsolnai-Fehér（卡罗利·若尔瑙伊-费海尔）博士的 Two Minute Papers。原因是，如今标准里的那些网格并不是完全随机的。一点也不随机。它们是按一种重复结构搭建起来的。想象一座巨大的城市，你完全不可能找到路。然后你发现，等一下。每个街区的街道布局都一模一样。现在，量子计算机可以利用这一点，而 Claude 意识到，它可以在这座迷宫里抄一条狡猾的小近道。这把难度曲线压低了好多好多。所以说到这里，我们也已经确认了互联网到现在还没有崩塌。那这是为什么呢？发现二：Claude 的这条近道并没有一个很小的启动代价，也不是一个很大的启动代价。各位学者，这个启动代价是星系级的。仅仅是为了针对当今的加密标准起步，它就需要远超 2 的 1000 次方个量子步。这比宇宙中的原子数还要多。这就像你刚从圣诞老人那里得到的一台闪亮的新传送装置。可你一打开，它却告诉你，你得稍微等一会儿让它启动。别担心，不会太久的。也就 100 亿年吧。那么研究者们为什么还要在意呢？嗯，这里有一点值得看一看。随着每个重复块

[360s - 480s]

Gets bigger and bigger. Previous existing attacks get slower and slower, while Claude slows down much less. Eventually, the two lines cross, and beyond that line, Claude wins. Now, the catch is that we would need a problem that is so absurdly large for that that would be way larger than anything we need. So, in practical cases, old attacks are much faster and are still hopeless. Now, some argue that attackers can silently record a lot of conversations and store that encrypted data today. And when the time comes in the future, they crack them years and years from now. This is a technique commonly called harvest now, decrypt later. And I would even argue against that for this attack. Why? Because modern encryption systems like Signal pair post-quantum encryption with forward secrecy. This means that the system throws away the keys and makes new ones, possibly for every single message. So the attacker would need to run that galactic attack dozens, if not thousands, of times to get into your messages in the future. Finding three to prove that the core results of the 283 pages are true, the paper is backed by 81 main theorems to make this all happen. These theorems are codified in a language called Lean, which can be checked for correctness by computers, and it all checks out. The AI did an incredible job, and it cited the works of quite a few fellow Hungarian scientists. One of them is my amazing former math teacher, whom I disappointed a great many times, Katalin Fritzel, amazing teacher, totally changed how I think about the world. Thank you so much for that. And now, take a look at the number of views on this video. The breakdown of what actually happened and what the research actually says will get maybe a small fraction of the views that the complete.

【译】变得越来越大，已有的攻击会变得越来越慢，而 Claude 变慢的幅度要小得多。最终，两条线相交，而越过那条线之后，Claude 就赢了。不过，问题在于，要达到那个程度，我们需要的问题规模会大到荒谬，远远超出我们实际需要的任何东西。所以，在实际场景中，老式攻击要快得多，而且依然毫无希望。那么，有人认为攻击者可以悄悄录下大量对话，把那些加密数据存到今天。等到未来的时机到来，他们在很多年之后再把它们破解。这种技术通常被称为「先收割、后解密」（harvest now, decrypt later）。而针对这次攻击，我甚至要反驳这种说法。为什么呢？因为像 Signal 这样的现代加密系统把后量子加密与前向保密（forward secrecy）结合在了一起。这意味着系统会丢弃密钥并生成新的密钥，甚至可能是每一条消息都换一次。所以攻击者得把那个星系级的攻击跑上几十次、甚至几千次，才能在未来读到你的消息。发现三。为了证明这 283 页的核心结果是正确的，论文背后有 81 条主定理来支撑这一切。这些定理用一种叫 Lean 的语言编写，可以由计算机检查其正确性，而且全都验证通过了。AI 做了令人难以置信的工作，而且它引用了相当多匈牙利科学家同行的工作。其中一位是我出色的、从前的数学老师——我曾让这位老师失望过很多很多次——Katalin Fritzel（转写作 Katalin Fritzel，疑似），了不起的老师，彻底改变了我看待世界的方式。为此我由衷感谢。而现在，看看这个视频的播放量吧。这期讲清楚究竟发生了什么、这项研究到底说了什么的视频，播放量大概只有那些完全

[480s - 554s]

Unverified rumors and fearmongering. Gut. Now, don't get me wrong. My goal was never to get millions of views on these videos. No, the goal for me is to inform you and to learn together with you. And I am forever grateful for the amazing audience we have with you, fellow scholars. Here, you've been here for more than a thousand papers videos now. Thank you. And about the fearmongering part, this is how the media works today, folks, and it's heartbreaking. So, in terms of technology, I say what a time to be alive. And in terms of media, I say what a time to be alive. I use Lambda to reproduce AI research papers often in minutes. It's great to train your own models, fine-tune an existing one, run inference, text to image or video, easy peasy. Running a DeepSeek chatbot or agent, super fast, super reliable. Lambda gives you powerful NVIDIA GPUs to run your own experiments. I test ideas from papers I cover, and moments later, results. Love it. Seriously, try it out now at lambda.com/papers.

【译】未经验证的谣言和煽风点火所拿到的那一小部分。唉。不过，别误会我。我做这些视频从来就不是为了拿到几百万播放量。不，对我来说，目标是告诉你信息，和你一起学习。我永远感激我们拥有的这批了不起的观众——也就是你们，各位学者。瞧，到现在你们已经陪我们走过了一千多期论文视频了。谢谢你们。至于煽风点火那部分，各位，这就是当今媒体的运作方式，真让人心碎。所以，就技术而言，我要说：真是活在一个了不起的时代啊。而就媒体而言，我也要说：真是活在一个了不起的时代啊。我用 Lambda 来复现 AI 研究论文，往往几分钟就能搞定。用它来训练你自己的模型、微调现有模型、跑推理、文生图或文生视频，都非常棒，小菜一碟。跑一个 DeepSeek 聊天机器人或智能体，超快、超可靠。Lambda 给你强大的 NVIDIA GPU 来跑你自己的实验。我测试我在视频里讲的论文中的想法，片刻之后，结果就出来了。爱死了。说真的，现在就去 lambda.com/papers 试试吧。
