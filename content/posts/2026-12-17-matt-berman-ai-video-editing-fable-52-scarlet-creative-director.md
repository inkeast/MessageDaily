---
title: "AI 剪辑解决了什么、没解决什么：Matthew Berman 称视频剪辑正重演编程行业一年前的变化"
date: 2026-12-17T00:40:50+08:00
draft: false
tags: ["灰色信源", "Matthew Berman", "Anthropic", "AI趋势", "编程", "Agent"]
categories: ["podcast-summary"]
summary: "Matthew Berman 称 Fable 5.2 于 2026-11-09 发布，AI 已能端到端完成专业级剪辑工作，剪辑师转为「创意总监」。他称机械部分「基本解决」、讲故事「丝毫未解决」，以黎曼猜想与 AlphaGo 第 37 手正反讨论创造性；就业上称每条视频所需剪辑师减少、杰文斯悖论或推高总需求，团队提醒注意力有限。本期由 Lovable 赞助，片尾推广其开源剪辑器 Scarlet。"
---

## 先说结论

Matthew Berman 在这期单人视频里的核心判断是：视频剪辑正在重演「大约一年前」编程行业的变化——AI 不再只是辅助，而是直接驾驭 DaVinci Resolve、Premiere Pro 这类专业软件；操作层的点击与拖拽「或多或少已经解决」，而「讲一个有吸引力的故事」「丝毫没有解决」。真正的矛盾因此不在「AI 能不能剪」，而在人被推到「创意总监」位置之后，多少岗位、什么技能还留得住：他判断每条视频需要的剪辑师会减少，又借杰文斯悖论认为总需求可能上升，而他自己的团队提醒注意力并非无限。他对「AI 能否有创造性」的回答只「半关闭」了问题——黎曼猜想被 AI 解决（主持人转述）被他用作「AI 只会重组」的例子，团队提出的 AlphaGo 第 37 手则说明重组的复杂度可能与人想不到的新想法难以区分。读者该关心的不是剪辑一个工种，而是他把「机械消失、创意留存」的规律推广到了所有坐在电脑前工作的行业。需要先行披露：本期由 Lovable 赞助（口播约在 [600s–720s] 段后部至 [720s–840s] 段开头），赞助内容未写入正文；片尾主持人推广了自家团队的开源 AI 剪辑器 Scarlet 并称本期即用其剪辑，属自我推广，本文已单独标注。

## 信源说明

- 频道与节目：Matthew Berman 的 YouTube 频道，单人主持，无嘉宾；主持人身份为 Forward Future 创始人（据 YouTube 官方元数据核实）。视频标题「So AI just BROKE Video Editing... Let's talk about it.」，链接 [https://www.youtube.com/watch?v=FKAAgghZliI](https://www.youtube.com/watch?v=FKAAgghZliI) ，YouTube 元数据显示 2026 年 12 月 9 日上传，时长 25 分 04 秒，无官方章节。片中提到的 Thariq、李世石、AlphaGo 等均为讲述内容中的人物，未出场。
- 身份核实依据：频道与讲者身份、标题、上传日期与时长均按 YouTube 官方元数据核实；主持人口播中自述做过几百期视频、早期亲自剪辑、团队现有两名全职剪辑师（[0s–120s]、[120s–240s]）。
- 赞助披露：本期由 Lovable 赞助，口播约在 [600s–720s] 段后部至 [720s–840s] 段开头，主持人在其中称自己用 Lovable 为频道搭建了模型排行榜；广告口径（用户规模、合规认证等）未写入正文、本文未做核实，站内另有 Lovable 的[600M ARR 报道](https://inkeast.github.io/MessageDaily/posts/2026-11-29-cogrev-fabian-hedin-lovable-600m-arr/)与[技术访谈](https://inkeast.github.io/MessageDaily/posts/2026-12-15-latent-space-fabian-hedin-lovable-vite-rust-token-pricing/)成文。片尾主持人推广自家团队开发的开源 AI 剪辑器 Scarlet（github.com/Forward-Future/scarlet），并称本期视频即用其剪辑——属利益相关的自我推广，相关表述均为主持人自述。
- 标题与内容：标题所指的「AI 剪辑」确为全片主题，从开头持续到片尾，标题与内容相符；YouTube 元数据不含历史标题记录，无法确认标题是否被修改过。
- 转写方式与覆盖情况：本文依据该视频的英文自动语音转写整理，全程 13 段（[0s–1504s]）均有效、无空段或受损时段，已应用经核实的专名校正；文中时间段均为视频时间戳，引号内为主持人原话的中译。
- 声明：本文为转写整理与归纳，数字与说法归属节目/主持人，未独立核实；黎曼猜想「被 AI 解决」为主持人转述，站内已有多篇论文精读，本文不作背书。

## Fable 5.2 与 Thariq 的演示：剪辑行业正在重演编程行业的变化（[0s–360s]）

主持人 Matthew Berman 开场就摆出立场：很多人在说 AI 已经「解决了」视频剪辑，而他的看法「出人意料地接近」这个说法（[0s–120s]）。他的依据是一线经验——他做过几百期视频，早期亲自剪过不少，团队现在有两名全职剪辑师；按他的说法，团队今天的剪辑方式与仅仅三个月前相比已经「完全不像」同一件事。他由此提出全片的总判断：剪辑行业此刻发生的事，与「大约一年前」编程行业的变化「惊人地相似」——当时整个行业、整份写软件的工作几乎一夜之间改变，而同样的曲线现在轮到了视频剪辑（[0s–120s]）。

直接的导火索是 Fable 5.2。主持人称，Fable 5.2 于 2026 年 11 月 9 日发布，此后内容创作者不断发帖展示它承担端到端的剪辑工作，而这些工作过去需要 DaVinci Resolve、Premiere Pro 这类专业软件才能完成（[0s–120s]）。不过他强调，变化并非从 5.2 才开始：就在几个月前，当时还在 Anthropic 的 Thariq（主持人补充说「他现在在 OpenAI」）就发帖称，他们的发布视频完全由 Fable 5 创作和剪辑，全程没有打开过任何一种传统视频编辑器——转写、调色、ffmpeg、Figma 和 Remotion 全部由 Fable 通过写代码来驱动（[0s–120s]）。主持人的评价是「这是一件非常大的事」：一个行业完成工作的方式将因此发生根本性转变。站内此前已分别成文记录了 [Matthew Berman 本人演示 Fable 5.2](https://inkeast.github.io/MessageDaily/posts/2026-11-10-matt-berman-fable-52-software-dead-demos/) 与 [The AI Advantage 盘点 Fable 5.2 演示](https://inkeast.github.io/MessageDaily/posts/2026-11-16-ai-advantage-fable-52-demos-use-cases/)，[Latent Space 访谈](https://inkeast.github.io/MessageDaily/posts/2026-11-27-latent-space-thariq-revolution-vs-renaissance-openai/)也记载 Thariq 已加入 OpenAI，与主持人的说法一致，可对照阅读。

传统软件同样没有坐等。主持人称，DaVinci Resolve 和 Premiere Pro 这类「传统剪辑的金标准」正在把 AI-first（AI 优先）能力直接加进软件，用户现在可以让自己的 AI 模型通过 MCP（Model Context Protocol，模型上下文协议）去操控 DaVinci Resolve（[0s–240s]）。在他看来，这些讨论给人的感觉「与软件开发者当初迅速意识到自己的手艺将发生如此巨大、如此迅速的改变时非常相似」（[120s–240s]）。

于是他把当下的反应分成三类人群（[120s–360s]）。第一类是硬核剪辑师：他们认为剪辑的创造性不可被解决，让剪辑特别的不是在软件里点来点去，而是决策过程——展示什么、何时展示、如何讲出最有效的故事，「魔法真正在这里」。第二类是像他这样的内容创作者和 YouTuber：最关心的是尽可能快地发布尽可能好的内容；他说自己热衷于谈 AI、谈未来、谈科技再分享给观众，却「对剪辑过程本身没有那么热爱」——前几百期他确实自己剪，起初还算享受，很快就变得枯燥。对他和团队的剪辑师来说，「可能再也不会碰时间线」——不再进 Premiere 或 DaVinci Resolve 手动拖片段——不但可以接受，甚至是期待的事，因为带宽释放后能做更多、也能在每条视频上投入更多心思与工艺。第三类是希望作品更有野心的人，包括那些过去被传统编辑器的学习曲线劝退、有表达欲却迈不过门槛的人；主持人称现在这一切「完全民主化」了。

他说这正是多种兴趣的汇合：做视频、技术、AI、世界因 AI 而变，以及「似乎正沿着非常相似趋势发展」的软件开发（[240s–360s]）。因此他想回答几个「很多人都在问自己」的问题：剪辑到底是被解决了还是炒作？如果真解决了，剪辑师怎么办？这如何延伸到其他创意领域——如果你是艺术家，而 AI 什么都能做，你会怎样？我们以前见过这一幕吗？以及他「每天都在纠结」的最大问题：如果 AI 能剪辑，它能不能也有创造性？如果能，人类还剩下什么（[240s–360s]）？要回答这些，先得弄清楚他说的「agentic 剪辑」究竟指什么。

## 「agentic 剪辑」到底是什么：不是生成、不是一键出片，而是 AI 开软件、人做决策（[240s–480s]）

在讨论「剪辑是否被解决」之前，主持人先花时间澄清「agentic video editing（代理式剪辑）」这个词到底指什么（[240s–480s]）。他给出两个否定：它不是 AI 视频生成——「你可能看过外面大量 AI 视频垃圾（AI video slop），这不是那种」；它也不是一次性流程——不是「录一段视频，丢进 AI，它就完美地端到端剪好，精确知道我要什么、知道我的品味、知道怎么拼在一起，然后我点一下发布」（[240s–360s]）。他强调「这一点非常重要」：agentic 剪辑的本质是 AI 去驾驭过去由人类驾驭的软件，所以「它仍然只是剪辑，只是看起来不一样了」，正如以往的职业都曾演变一样，剪辑领域正在再来一遍（[360s–480s]）。

为了说明差别，他对比了自己团队前后两套流程（[360s–480s]）。一年前的做法是：他录完视频，剪辑师把素材从头到尾手动看一遍，剪掉所有静音和失败的 take（重拍镜头），而这「只是真正剪辑的开始」——之后还要决定怎么切、怎么缩放、在哪儿放什么 B roll（辅助镜头）、关键帧怎么运动，全部在 DaVinci Resolve 里一下一下点出来。他坦承「我们的视频其实相对简单」，即便如此也要走完这套流程。更早的时候，他自己剪前几百期的经验是录制约一小时、再花五到七小时剪辑，这直接限制了他一天能完成的事（[240s–360s]）。

现在的流程则是：把文件投进去，AI 自动找出静音和重拍并剪掉，然后「我们手动进去逐条复核」；缩放和 B roll 也一样——AI 给出选项、先做一遍，最终由剪辑师之一看过并做出创意决策（[360s–480s]）。他特别提醒观众记住这一点，并预告全片会多次回到这里：「人类现在承担的是创意总监（creative director）的角色」（[360s–480s]）。

这个定义把讨论的焦点从「能不能一键出片」移到了「谁在做决定」。主持人没有给出 AI 第一遍的通过率或节省多少小时的数字，但从他的描述可以推断，效率来自「第一遍不再由人做」，而不是「最后一遍不再需要人」——复核本身仍是一项人工工作，只是它的对象从原始素材变成了 AI 已经剪过的版本（[360s–480s]）。这也解释了他为什么在开场时说团队「可能再也不会碰时间线」却并不惋惜：被移走的是拖动片段的动作，留下的是「展示什么、何时展示、怎么讲」的判断，而后者恰好是他认为「魔法」所在的地方（[120s–240s]）。

值得一提的是，他在这段里两次主动降低期待：一次是承认自己频道的视频「相对简单」，一次是强调一键出片「不是」agentic 剪辑的含义（[240s–480s]）。这与开头引用的「Thariq 的发布视频全程没打开编辑器」并不矛盾——按主持人的转述，那支视频同样是由 Fable 写代码驱动转写、调色、ffmpeg、Figma 和 Remotion 等既有工具完成的，人并没有消失，只是不再亲手操作那些工具（[0s–120s]）。把这一点和上一节的三类人群放在一起看，第一类「硬核剪辑师」担心的其实并不是软件被 AI 操作，而是「决策过程」被一并交出去；而按主持人的描述，后者恰恰是他认为目前没有发生的事。至于这个「目前」能维持多久，他并没有给出时间表——在后面的创造性之争里，他对「决策过程能否长期留在人手里」的回答，只有「一半」（[960s–1080s]）。

## 编程行业的前车之鉴：从「工程师终结论」到「管理 agent 舰队」（[480s–600s]）

主持人之所以反复拿编程做类比，是因为在他看来这一幕「已经在一个庞大的行业里发生过」，那就是软件工程（[480s–600s]）。他给出的事件线索是：2025 年前后，AI 写代码的能力变得「好得离谱」，好到超过了人类——不仅写出的代码多得多，「平均而言」质量也更高、更好；而且这是「一夜之间」发生的，主角是一款刚刚发布的 Anthropic 模型，其能力「远远超过」此前见过的任何东西（[480s–600s]）。这里的「平均而言」与「一夜之间」都是主持人的口径，本期没有给出评测分数或对比数据；站内 [11 月 10 日的成文](https://inkeast.github.io/MessageDaily/posts/2026-11-10-matt-berman-fable-52-software-dead-demos/)记录了他在演示 Fable 5.2 时自报的实测与「software is dead」的说法，可以作为他这一判断的背景。

当时很多人认为这就是软件工程师的终结——「我们不再需要人类软件工程师了」。主持人说「我从来不相信这个」：他的判断是工程师会变得比以往更多，只是他们不再手写代码，而是「管理编写代码的 agent 舰队」，做验证，并且「最重要的是」决定产品和软件的方向（[480s–600s]）。他称现在在 AI 辅助开发最前沿的团队「交付得比以往任何时候都多」（[480s–600s]）。注意这个论证的结构：他并没有否认「写代码」这份具体工作被大幅接管，他否认的是由此推出「不需要人」——被接管的是执行层，而验证与方向决策被留了下来，并且在他看来需求反而更大。

把这条经验搬到剪辑上，他的结论是：剪辑师的工作从来都是把原始素材变成尽可能清晰、有吸引力、有趣的故事，「这仍然是这份工作」，变的只是工具——不再手动调关键帧、不再逐帧盯着看、不再拖片段（[480s–600s]）。与软件工程师一样，采用 AI 的剪辑师会成为创意总监，创意决策「仍然牢牢留在人类领域」，核心问题还是那一个：「我们能讲给其他人类听的最有吸引力的故事是什么？」（[480s–600s]）。

如果把这个对应关系写得更具体一些：编程里的「验证代码」对应剪辑里的「逐条复核 AI 的第一遍」，编程里的「决定产品方向」对应剪辑里的「决定讲什么故事、怎么讲」（[360s–480s]、[480s–600s]）。主持人没有展开「管理 agent 舰队」具体包含哪些技能，但从他描述的工作流可以推断，复核能力——快速判断 AI 的第一遍哪些可用、哪些要重来——会成为剪辑师日常里最频繁的动作，而这恰恰是传统剪辑训练里很少被单独教授的东西；他后文说资深剪辑师以后要教初级的是「怎么讲故事」，而不是「怎么用软件」，正好呼应了这一点。

这个类比成立的前提，是剪辑与编程在「机械 / 创意」的分层上结构相似——操作层可以被模型吃掉，而判断层不能（这是本文对其论证的归纳）。它也在两处埋下了后文的伏笔：其一，编程行业里「工程师终结」的恐慌最终以「角色上移」收场，这是主持人预期的剪辑剧本；其二，他用来反驳恐慌的理由不是「AI 做不到」，而是「人会有别的事要做」——这也意味着，一旦「别的事」在某个领域并不存在或者不需要那么多人，同样的逻辑就会得出不一样的就业结论。后文他在谈入门岗位与注意力上限时，实际上就在和这个前提角力。

## 解决了什么、没解决什么：机械部分与讲故事之间是一道光谱（[600s–960s]）

对「剪辑到底有没有被解决」，主持人的回答是一个明确的二分：传统编辑器里的点击与拖拽「或多或少已经解决」，而「讲一个有吸引力的故事」这个创意部分「丝毫没有解决」，他也不认为近期会被解决（[600s–720s]）。理由在于 AI 的工作方式：它能创造出无限的变体，但它「不知道什么会对另一个人有吸引力」，也没有那种能把故事讲到让人共鸣的经验；今天的 AI 擅长的是盯着训练数据、找出其中某种版本或某种人类没见过的组合，但「不一定是拿出净新的想法」——而净新想法正是人类极其擅长的事（[600s–720s]）。由此他把判断推广到「每一个在电脑前工作的行业」：人会一层层往上走，去管理做枯燥工作的 agent，「我支持，我也期待」（[600s–720s]）。

为了把「解决」说得更准确，他借用了剪辑史上的上一次跃迁（[720s–840s]）：今天的「解决」就像当年 DaVinci Resolve 和 Premiere Pro 让人们不必再物理地剪胶片——那是一次大演变，人不再一刀一刀地剪开、拼接，而是数字化，于是能做多得多的事；现在是下一轮演变，人不再直接控制 DaVinci 和 Premiere，而是让 agent 去控制。反过来，它没有以另一种方式解决：「丢进一段原始视频，指望另一头出来一个有说服力、精彩、完美的视频故事——这不会发生」（[720s–840s]）。

更重要的是，他说这是一个「光谱」（[720s–840s]）。本频道的视频「通常相当简单」、流程化——他们清楚一条视频会是什么样，每周做三到四条；而《奥德赛》（The Odyssey）这种被他称作「十年来最大的电影之一」的作品，剪辑所涉及的复杂度和决策数量是「巨大的」，「每一帧都是一个创意选择」，两者不可比，他「不认为 AI 剪辑能在近期做出那样的电影」。但光谱的另一端有大量视频并不需要剪辑上的创意却仍然有价值——比如教程视频，他称「可能很快、甚至现在」就能投进去让 AI 端到端剪完，播客、解说片、企业内部视频也是如此，而这是「当今产出的大多数媒体」（[720s–960s]）。换言之，「剪辑是否被解决」没有单一答案，取决于作品在光谱上的位置：越是流程化、决策可预期的内容，越接近「已解决」；越是每一帧都要做选择的内容，离「解决」越远。

这个「光谱」实际上是对本片标题的限定（这是本文的归纳）。「AI 打破了视频剪辑」对光谱靠流程化的一端是成立的——而按主持人的说法，这一端占了当今媒体产量的大多数；对另一端，AI 改变的是操作方式而非决策归属。这也顺带解释了三类人群为什么各有各的道理：硬核剪辑师说「创造性解决不了」，对的是《奥德赛》那一端；创作者说「我等不及了」，说的是自己频道所在的这一端。两者说的并不是同一个「剪辑」。

把这段判断与他的编程类比对照，还能看到一处不对称：在编程行业里他强调的是「前沿团队交付得比以往更多」，而在剪辑里他把「交付量」与「故事质量」拆开——前者被 AI 放大，后者他明确说丝毫没有解决（[480s–600s]、[600s–720s]）。这与他早先的立场是一致的：他说自己热爱的不是剪辑过程本身，而是谈 AI、谈未来再把想法分享出去（[120s–240s]）。对这一类创作者来说，剪辑的价值主要是把内容送达观众，于是「机械部分被解决」就等于「问题被解决」；而对把剪辑本身当作作品的人，故事没有被解决之前，AI 只是换了一种更快的操作方式。

## 创造性之争：黎曼猜想的「重组」与 AlphaGo 的第 37 手（[840s–1080s]）

在「AI 能否真正有创造性」这个问题上，主持人把它称为「我支持人类留在循环里的最强论据」（[840s–960s]）。他的立场是：我们还没有见过 AI 真正有创造性。AI 当然可以把每个选项的每一种排列都造出来吐给我们，但「那不是创造性，那只是把一切都造出来」；其中某一件可能了不起、可能改变世界，却仍然需要人把它们一个个过一遍，判断哪一个真正有意义。他的概括很绝对：「所有 AI 作品都是衍生的」——AI 极其擅长看训练数据并重组已有之物（[840s–960s]）。

他举的例子是数学（[840s–960s]）。主持人称，近几个月开放数学难题「一个接一个地」被攻克，其中黎曼猜想「被广泛认为是史上最难的数学问题，困扰了人类大约 150 年」，而 AI 刚刚解决了它——按他的转述，AI 做的并不是发明新数学，而是把已有的「原料」以一种远超人类理解能力的复杂方式重新组合在一起。站内已有多篇关于黎曼猜想证明的[论文精读](https://inkeast.github.io/MessageDaily/posts/2026-11-26-two-minute-papers-riemann-proof-compression-theta-lift/)，主持人本人也在几周前做过一期相关视频（[1440s–1504s]）；这里「被 AI 解决」是主持人转述的口径，本文不作背书，读者可对照站内精读自行判断。就他的论证而言，这个例子的作用是把「解决了最难题」和「有创造性」拆开：即便 AI 解了题，做的也是重组而非发明。

但主持人没有停在这个舒适的位置。他说自己的团队提出了一个「挺好的」反例：著名的第 37 手（[840s–1080s]）。Google DeepMind 开发的 AlphaGo 与当时世界最强的人类棋手李世石对弈，在第 37 手选择了一步让所有解说和分析师当场以为是失误的棋——「我们不明白发生了什么，那不是一步好棋」；直到很久以后大家才意识到那「可能是史上最精彩的棋步之一」。它与人类的下法不同，是「真正新颖的想法」——或者，主持人补了一句，也许和黎曼猜想一样，只是复杂到人类想不到；而一旦理解了，所有人都承认那是精彩的一手（[960s–1080s]）。所以他对那个大问题——创造性是否会留在人类领域、如果是还能留多久——的评价是「这半关闭了它」（[960s–1080s]）。

值得注意的是，这个反例并不完全推翻他的论据，而是改变了它的形状（这是本文的归纳）。第 37 手要么是真正新颖的想法，要么是复杂到人想不到的重组——两种解释对「人类还剩什么」的含义不同：前者意味着 AI 可能真的有创造性，后者则意味着创造性可以被「复杂度」模拟到肉眼无法区分。但两种解释共享同一个事实：那步棋是在人看懂之后才被承认为精彩的。也就是说，即便 AI 能产生超出人类想象的一手，「这是好棋」的判断仍然由人做出。这一点与他前面对「AI 穷举一切、人来挑出有意义的那一个」的描述是一致的，也和他把剪辑师定位为「创意总监」相呼应——人类的不可替代性被安放在识别与取舍上，而不是产生上（[840s–960s]、[360s–480s]）。他自己显然也清楚这只是半个答案，因为紧跟着「半关闭」的，是他坦承「这会如何影响工作、我们的工作会有什么改变」仍是悬而未决的问题（[960s–1080s]）。

## 剪辑师的工作与就业：三层抽象、被抛下的人、杰文斯悖论与注意力上限（[960s–1320s]）

主持人说，这种「工作被重新定义」的事在剪辑行业内部已经发生过好几轮（[960s–1080s]）。最早的剪辑师是物理地、手动地剪胶片再粘在一起，他称之为「flatbed 时代」（平板剪辑台时代）；接着是 NLE（non-linear editing system，非线性编辑系统）时代——他给的年份是 Avid 于 1989 年出现，再到后来的 Premiere Pro 和 DaVinci Resolve——剪辑搬上电脑时间线，「一键撤销」取代了刀片和胶带；现在则是 AI 驱动这些编辑器里的时间线，而且「也许很快我们根本不再需要视频编辑器」（[960s–1080s]）。

每一次跳跃都有代价（[1080s–1200s]）。主持人说自己「非常同情」有这种感受的人，但历史上每一次跳跃都有一批剪辑师认为下一次演变「简直很糟」、不愿意跟上，而「那些正是被抛下的人」；采用了 NLE、Premiere 和 DaVinci 的人则被雇佣得更多、完成得更多、作品质量更高。编程也一样：确实有一群开发者认为 AI 写的代码就是垃圾、是 slop，或者他们就是热爱这门手艺——他说这「完全没问题」，「如果你热爱写代码、热爱手动接胶片，祝你好运，我希望你继续这门手艺」，但「到那时它说到底只是一个爱好」；想在行业里产生最大影响，就必须采用新工具。他把这概括成一句与当年对软件工程师、对所有知识工作说的一模一样的话：「为这份工作采用 AI 的人，将替代不采用的人」（[1080s–1200s]）。这是一句口号式的强判断，它成立的前提是「采用 AI」确实带来可观的产出差距——主持人在剪辑上给出的依据只是本团队的实践，没有给出行业层面的数据。

那剪辑师到底做什么？他先坦白：「我认为每条视频需要的剪辑师会更少，事情就是这样发展的」——正如一个开发者能写多得多的代码，一个剪辑师也能剪多得多的视频（[1080s–1200s]）。但他紧接着说，当某样东西变便宜，并不意味着质量会下降，恰恰相反：不再花那么多时间手动剪辑，就能把更多时间用来想「怎么做出最好的故事」，而且能做更多故事。东西变便宜通常会被生产得更多——「这就是杰文斯悖论（Jevons paradox）」：更便宜的剪辑意味着更多视频、更多频道，并且「可能总体上有更多剪辑师」（[1200s–1320s]）。

他的团队再次提供了一个反例：「注意力不是无限的。你可以一天做一百万条视频，那不代表人们真的会一天看一百万条。」主持人的回应是把问题拆成两个维度——你可以单纯提高产量，也可以提高质量，因为不再需要花那么多手动时间去「造这个东西」，可以把时间花在如何把它做得更好上（[1200s–1320s]）。所以他的结论是：剪辑不会消失，消失的「很可能是控制时间线、控制软件」这件事；如果享受手工剪，请继续，但「为了乐趣手剪，为了工作用 AI」（[1200s–1320s]）。

他把这一切放回「抽象层级」的框架：AI 是工具箱里的又一件工具，是又一层抽象，就像人类不再直接写二进制、而是写更接近人类语言的编程语言，才写得更多；所有知识工作都应这样理解——我们正在从琐碎的手工细节中被抽象出来，「我们现在是导演，是创意者，我们应该拥抱这一点」（[1200s–1320s]）。他给出的规则在所有地方似乎都一样：「机械的工作正在消失，创意的工作在留存」（[1320s–1440s]）。

「每条视频的剪辑师更少」与「总体可能更多剪辑师」并不矛盾，它们是同一个成本曲线在不同层面的两个读数（这是本文的归纳）：单位产量的人力下降，总产量上升，净效应取决于总产量涨得多快——而这恰恰是团队提出的「注意力有限」所约束的变量。主持人没有给出自己对净效应的估计，只给了两个维度的出口：要么更多，要么更好。对单个从业者来说，这意味着「采用 AI」只能保证不被抛下，并不保证岗位数量；真正决定需求的，是他所在的那个内容品类还能不能靠「更多」或「更好」把省下来的产能换成观众（[1200s–1320s]）。

## 入门岗位、技能栈上移与对其他创意行业的推论（[1320s–1504s]）

主持人提出的最后一个问题是入门岗位：如果一位资深剪辑师现在能做十倍数量的视频，为什么还要招初级剪辑师？初级又从哪里学（[1320s–1440s]）？他的回答是推测性的——「我认为很可能发生的是整个技能栈被抬高」：初级剪辑师在第一天就能比过去剪得多得多，而资深剪辑师教他们的将是「怎么讲一个有吸引力的故事」「什么让视频看起来好」「什么让视频有意思」——学的是这些，而不是操作软件（[1320s–1440s]）。这个回答解决的是「初级学什么」，没有解决「初级岗位还有多少」；主持人也没有给出招聘层面的观察，它更像是一个关于培训内容的预测，而非对岗位数量的保证（这是本文的归纳）。

再往外推一步，他说自己「真心相信世界上有无限的问题待解决」。眼下是一个「摩擦很高的时期」：人们拿到了更多产出，开始琢磨「这是不是意味着别人拿不到工作」；他承认「现在确实有一部分这种情况」，但因为问题无限、而单个项目需要的人更少，人们可以接更多差异化的工作——那些过去因 ROI 不划算、对目标市场来说成本太高而不值得做的工作。一切都变得更便宜，「高度通缩的技术压低价格」，意味着可以服务更小的受众并仍然盈利（[1320s–1440s]）。这条推论的关键词是「此前无法被立项的需求」：它不是让现有工作更便宜，而是让原本不存在的工作变得可行，所以需求增量能否大到吸收被释放的人力，取决于那些「小众市场」是否真的存在、是否真的愿意付费——主持人没有展开这一点。

他最喜欢的一点是「民主化」：一个从没写过软件、没剪过视频的人，现在可以做出漂亮的软件拿去卖，可以剪自己的视频给家人看、放到 YouTube 上，「甚至用它做一部电影」，而不必先学会那些技术细节。他预判「会有反弹」，但「我真的很喜欢这样，我希望更多人创造、更多人做出东西」（[1320s–1504s]）。作为佐证，他说「我们在这里已经这么做了」：他一直在和团队开发一款叫 Scarlet 的软件，他相信它是「下一代 AI 视频剪辑」，让与 AI 协作剪辑和尽快复核变得非常容易；它开源、完全免费，并且「这期视频就是用 AI、用 Scarlet 剪的」（[1440s–1504s]）。需要说明的是，这是主持人对自家产品的推广，属利益相关的自我推荐；「本期即用其剪辑」也是主持人的自述，本文未做独立核实。它与正文的关联在于，Scarlet 所强调的「尽快复核」恰好对应前文工作流里人工逐条复核的环节——按主持人的描述，那是目前唯一还没有交给模型的一步（[360s–480s]、[1440s–1504s]）。

结尾他把话题引向另一个「切肤地感受到这种转变」的行业——数学家，并提到自己几周前做过一期关于黎曼猜想被 AI 解决的视频（[1440s–1504s]）。这与正文的创造性之争相呼应：如果连数学都进入「AI 重组、人类识别」的阶段，那么主持人眼中剪辑行业的路径就不是一个孤例，而是一串正在展开的序列里的第二站——先编程，再剪辑，然后是其他坐在电脑前工作的创意行业（这一序列化是本文根据他在 [0s–120s]、[600s–720s] 与 [1440s–1504s] 的多处表述归纳的，并非节目原话）。至于每一站是否都会像编程那样以「角色上移」而非「岗位消失」收场，主持人只给了剪辑一家的样本和一句「机械消失、创意留存」的规则，剩下的仍是他自己所说的「半关闭」的问题。

## 这期节目意味着什么

对行业而言，主持人的叙述把「AI 剪辑」从一个工具新闻放进了两条更长的曲线里：一条是剪辑自身的抽象史——从刀片胶带，到 Avid 与 Premiere 的时间线，再到 agent 驱动时间线，每抬一层都改变一次入行门槛、也抛下一批不愿动的人；另一条是「编程 → 剪辑 → 其他创意行业」的扩散序列，编程在 2025 年前后的突变被他当作可复制的模板。如果这个模板成立，值得观察的就不是「AI 又会了什么」，而是哪些行业率先把 AI 优先的接口做进既有工具、哪一批从业者开始从操作者变成复核者，以及招聘要求里「会用某款软件」何时让位于「会判断故事」。

对个人而言，他给出的建议是「为了乐趣手剪，为了工作用 AI」，但更有价值的也许是他留下的两个未闭合的问题：注意力有限时，更便宜的内容会往数量还是质量去；当创造性可能只是「复杂到人想不到的重组」，人的不可替代究竟落在产生还是识别。他对后者的回答只「半关闭」了问题——这不是节目的含糊，而是此刻真实的不确定性；它也意味着「创意总监」这个新位置并非终点，而是一个需要用接下来一年的作品去证明的临时答案。

## 行业机制与启发

**链条一：剪辑从「人驾驭软件」变为「AI 驾驭软件、人做决策」**

- 变化/信号：Fable 5.2 于 2026-11-09 发布后被创作者用于端到端剪辑；Thariq 称 Fable 5 的发布视频全程由 Fable 5 剪辑、未开传统编辑器；DaVinci Resolve、Premiere Pro 开始内置 AI 优先能力并开放 MCP 操控（[0s–240s]）。
- 直接原因：模型能够通过代码与标准接口（MCP、ffmpeg、Remotion、Figma）驱动既有专业工具，而不是等待工具被重做（[0s–120s]、[120s–240s]）。
- 谁获得/失去什么：创作者与采用 AI 的剪辑师获得产能，主持人称其团队「可能再也不会碰时间线」；拒绝上手的剪辑师在他看来重蹈当年拒绝 NLE 者的覆辙（[120s–240s]、[1080s–1200s]）。
- 二阶影响：操作层被吃掉后，人的角色上移为「创意总监」；每条视频所需剪辑师下降，内容供给上升，注意力成为新的瓶颈（[360s–480s]、[1080s–1320s]）。
- 未来观察指标：主流剪辑软件是否普遍开放模型接口；剪辑岗位招聘中操作类要求的占比；教程、播客、解说类内容端到端自动剪辑的普及率（[120s–240s]、[720s–960s]）。
- 对读者的启发（推断）：在任何「人与专业软件对话」的工种里，最值得提前练的是复核与取舍，而不是更熟练地操作软件。

**链条二：机械部分成本下降 → 供给扩张与注意力上限的冲突**

- 变化/信号：主持人称 AI 自动找静音、剪重拍、给缩放与 B roll 选项，剪辑师只做逐条复核（[360s–480s]）。
- 直接原因：手工剪辑的时间成本（他早期录 1 小时、剪 5–7 小时）被模型的第一遍吃掉（[240s–360s]）。
- 谁获得/失去什么：单个剪辑师产能放大、单位产量的人力下降；观众面对更多供给（[1080s–1320s]）。
- 二阶影响：杰文斯悖论——更便宜的剪辑带来更多视频、更多频道，「可能」总体更多剪辑师；团队的反例是注意力有限，一天一百万条视频不等于有人看一百万条；主持人的出口是「数量」或「质量」两个维度（[1200s–1320s]）。
- 未来观察指标：单频道更新频率与单条投入时长的变化；平台端内容供给增速与播放量集中度；剪辑岗位总量与结构（[1200s–1320s]）。
- 对读者的启发（推断）：「采用 AI」只保证不被抛下，不保证岗位数量；决定需求的是所在品类能否用省下的产能换到观众，要么更多、要么更好。

**链条三：技能栈上移与入门岗位的空缺**

- 变化/信号：主持人自问「资深剪辑师能做十倍视频，为什么还招初级？初级怎么学？」（[1320s–1440s]）。
- 直接原因：手工操作技能的价值下降，初级过去借以入行的「逐点击」工作被模型承担（[360s–480s]、[1080s–1200s]）。
- 谁获得/失去什么：资深剪辑师获得杠杆；初级失去传统的练手路径；但主持人判断初级「第一天就能剪更多」，学的内容变成讲故事、画面为什么好看（[1320s–1440s]）。
- 二阶影响：培训从「软件操作」转向「判断力」；资深的时间从剪辑转向带教（推断）；「机械消失、创意留存」成为跨行业规则（[1320s–1440s]）。
- 未来观察指标：剪辑培训课程与招聘 JD 中操作类要求的变化；初级剪辑岗位数量与晋升路径；团队里资深与初级的配比（[1320s–1440s]）。
- 对读者的启发（推断）：新人应直接学习「决策」而非「操作」——即如何判断 AI 的第一遍哪些可用；这是主持人口中资深以后要教的东西。

**链条四：创造性的归属——重组复杂度与人的识别**

- 变化/信号：主持人称黎曼猜想「被 AI 解决」（转述），AI 做的是把已有要素以远超人类理解的方式重组；「所有 AI 作品都是衍生的」（[840s–960s]）。
- 直接原因：模型的能力来自对训练数据的重组，而非净新想法（主持人的解释）（[600s–720s]、[840s–960s]）。
- 谁获得/失去什么：人类保留「识别哪一个有意义」的位置；但若重组复杂度足以模拟新想法（AlphaGo 第 37 手），「产生」与「识别」的边界变模糊（[960s–1080s]）。
- 二阶影响：主持人称创造性是否留在人类领域只被「半关闭」；创意行业的岗位价值向「品味」集中（[960s–1080s]）。
- 未来观察指标：是否出现无需人类筛选即被同行认定为「精彩」的 AI 作品；第 37 手式的「先被误判、后被承认」是否在创意领域重复（[960s–1080s]）。
- 对读者的启发（推断）：把不可替代性押在「识别与取舍」上比押在「产生」上更稳，但它依赖人看得懂 AI 的产出——这一点在主持人自己的例子里已被证明并不总是成立。

**链条五：行业扩散序列——编程之后是剪辑，再之后是什么**

- 变化/信号：主持人称 2025 年前后一款 Anthropic 模型让写代码「一夜之间」超过人类；当下剪辑正在重演（[0s–120s]、[480s–600s]）。
- 直接原因：两类工作都坐在电脑前、都以专业软件为中介，所以「AI 驾驭软件、人做决策」的路径可以直接复制（主持人的类比）（[600s–720s]）。
- 谁获得/失去什么：采用者替代不采用者（主持人的强判断）；整个行业在「高摩擦期」里经历岗位流失与新需求并存（[1080s–1200s]、[1320s–1440s]）。
- 二阶影响：高度通缩的技术压低价格，使此前 ROI 不划算的小众市场变得可服务；创作「民主化」（[1320s–1504s]）。
- 未来观察指标：下一个出现「AI 直接驾驭专业软件」的创意行业（主持人点名数学家已在切肤感受）；小众内容与软件的供给是否上升（[1440s–1504s]）。
- 对读者的启发（推断）：处在序列靠后位置的从业者可以提前用编程与剪辑两站的经验排练自己的转型——先问「我的工作里哪部分是点击、哪部分是决策」。

## 参考来源

- 节目页：Matthew Berman，「So AI just BROKE Video Editing... Let's talk about it.」，[https://www.youtube.com/watch?v=FKAAgghZliI](https://www.youtube.com/watch?v=FKAAgghZliI) （2026-12-09 上传，25 分 04 秒）。
- 身份核实：频道与讲者身份、标题、上传日期与时长依据 YouTube 官方视频元数据核实（本文未另行网络检索）；主持人自述见视频 [0s–120s]、[120s–240s]。
- 片中提到的开源项目：Scarlet（主持人团队开发），[https://github.com/Forward-Future/scarlet](https://github.com/Forward-Future/scarlet) （主持人自述，本文未核实）。
- 站内互链：
  - [Matthew Berman 演示 Fable 5.2 与「software is dead」](https://inkeast.github.io/MessageDaily/posts/2026-11-10-matt-berman-fable-52-software-dead-demos/)
  - [The AI Advantage 盘点 Fable 5.2 演示](https://inkeast.github.io/MessageDaily/posts/2026-11-16-ai-advantage-fable-52-demos-use-cases/)
  - [Latent Space：Thariq 加入 OpenAI](https://inkeast.github.io/MessageDaily/posts/2026-11-27-latent-space-thariq-revolution-vs-renaissance-openai/)
  - [黎曼猜想证明精读（Two Minute Papers）](https://inkeast.github.io/MessageDaily/posts/2026-11-26-two-minute-papers-riemann-proof-compression-theta-lift/)
  - [Lovable 600M ARR（Cognitive Revolution）](https://inkeast.github.io/MessageDaily/posts/2026-11-29-cogrev-fabian-hedin-lovable-600m-arr/)
  - [Lovable 技术访谈（Latent Space）](https://inkeast.github.io/MessageDaily/posts/2026-12-15-latent-space-fabian-hedin-lovable-vite-rust-token-pricing/)
- 文中所有主持人口径均为视频中的陈述，本文未做独立核实（本期无嘉宾）。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| 原文 | 校正 | 依据 |
| Tharik from Anthropic | Thariq from Anthropic | 公开资料：Thariq Shihipar（@trq212）当时为 Anthropic Claude Code 团队成员，2026-06 发布用 Fable 5 剪辑发布视频的演示；YouTube 自动字幕亦拼写 Thariq |
| It was an anthropic model | It was an Anthropic model | 公司名 Anthropic |
| Jevon's paradox | Jevons paradox | 术语通行写法 Jevons paradox（杰文斯悖论） |
| Lee Sodol | Lee Sedol | 棋手公开姓名拼写 Lee Sedol（李世石） |
| This has already happened in a massive. | This has already happened in a massive | 跨段断句：下段首为 Industry，原文为 in a massive industry |
| Industry because of artificial intelligence, and that is software engineering. | industry because of artificial intelligence, and that is software engineering. | 同上（跨段续句，改小写） |
| but still deliver a. | but still deliver a | 跨段断句：下段首为 A value，原文为 deliver a value |
| A value and those videos may be solved | value and those videos may be solved | 同上（跨段续句，改小写） |
| And now AI drives the time. | And now AI drives the timeline. | 跨段断词：下段首为 Timeline，原文为 drives the timeline |
| Timeline in those video editors, and maybe soon | In those video editors, and maybe soon | 同上（跨段续句，改写为 In those video editors） |
| Security expert, you can have confidence | a security expert, you can have confidence | 跨段断句：上段末为 even if you're not，原文为 not a security expert |
| Put it on YouTube, maybe even make a movie | put it on YouTube, maybe even make a movie | 跨段续句：上段末为 show it to their family, or，改小写 |
| It's SOC two and ISO certified | It's SOC 2 and ISO certified | SOC 2（Service Organization Control 2）为 AICPA 审计报告的通行写法，口播读作 SOC two；出现在赞助口播段 [600s–720s] |

## 转写原文（修正版）

[0s - 120s]

People are saying that AI has solved video editing, and I'm surprisingly close to this. I'm a YouTuber. We've made hundreds and hundreds of videos. I edited a bunch of those. I have two full-time editors on my team now, and the way that we're doing editing today looks nothing like it was just three months ago. So I wanted to sit down and tell you what is actually going on and what we're seeing from the front lines. What's happening today with video editing is surprisingly similar to what happened with coding just about a year ago. The entire industry, the entire job of writing software, pretty much changed overnight, and we are seeing the same thing right now with video editing. So can AI actually edit videos? And if so, what happens to video editors? Fable 5.2 came out on November 9th, 2026, and content creators have been posting about it handling end-to-end editing work, stuff that used to take professional software like DaVinci Resolve and Premiere Pro. But this didn't actually start with Fable 5.2. Just a few months earlier, Thariq from Anthropic, or at least previously from Anthropic, he's at OpenAI now, posted that their launch video was entirely created and edited by Fable 5, and they had never even opened a kind of traditional video editor. So that's transcription and color grading, ffmpeg, Figma, and Remotion were all handled by Fable, just writing code to control those things. And yes, this is a very big deal. This is a fundamental shift in the way that an entire industry is going to get work done. But the gold standard of traditional video editing seems to not want to get left behind. So even they, like DaVinci Resolve and Premiere Pro, are adding AI-first capabilities directly in their software. So now you.

【译】人们都说 AI 已经「解决」了视频剪辑，而我出乎意料地也差不多认同这一点。我是个 YouTuber，我们做过成百上千条视频，其中不少是我自己剪的。现在我团队里有两名全职剪辑师，而我们今天做剪辑的方式，和仅仅三个月前相比已经完全是两回事了。所以我想坐下来跟大家讲讲实际到底发生了什么，以及我们在一线看到了什么。如今视频剪辑领域正在发生的事，和大约一年前编程领域发生的事出奇地相似。整个行业、写软件这整份工作，几乎是一夜之间就变了，而我们现在在视频剪辑领域正看到同一幕。那么，AI 真的能剪视频吗？如果能，剪辑师们会怎样？Fable 5.2 于 2026 年 11 月 9 日发布，创作者们一直在发帖晒它端到端完成剪辑工作的表现——那些过去需要 DaVinci Resolve 和 Premiere Pro 这类专业软件才能搞定的事。但其实这一切并不是从 Fable 5.2 开始的。就在几个月前，Anthropic 的 Thariq——或者说至少此前在 Anthropic，他现在在 OpenAI——发帖说他们的发布视频完全是由 Fable 5 创建和剪辑的，他们甚至从来没打开过任何一种传统视频编辑器。也就是说，转写和调色、ffmpeg、Figma 和 Remotion 全都由 Fable 处理，它只是写代码来控制这些东西。没错，这是一件非常了不得的事。这是整个行业完成工作方式的一次根本性转变。但传统视频剪辑的黄金标准似乎也不想被甩在后面。所以即便是他们，比如 DaVinci Resolve 和 Premiere Pro，也正在直接往自家软件里加入 AI 优先的能力。所以现在你……

[120s - 240s]

Can point your AI model at DaVinci Resolve and just have it control it through an MCP. And so when I look at these discussions, it feels again very similar to how software developers felt when they quickly realized their craft was going to change so substantially and so quickly. So there seems to be three different camps. The first camp are kind of hardcore video editors who think creativity, or specifically the creativity of video editing, cannot be solved. It's not just about pointing and clicking in the software that makes video editing so special. It is the decision-making process: what to show, when, how to tell the most effective story. That's really where the magic is, and so that's the first camp. The second group are people like me: content creators, YouTubers, and what we really care about is getting the best possible content published as quickly as possible. What I'm most excited about is talking about artificial intelligence, talking about the future, talking about tech, and then sharing those thoughts with you. I am not as passionate about the video editing process itself. I really did edit the first few hundred videos, and I kind of enjoyed the process at first, but quickly it became tedious. And so for me, and even for the editors on my team, the fact that we will maybe never touch the timeline again, meaning kind of directly go into Premiere or DaVinci Resolve and manually edit and move clips around, the fact that we may not do that is kind of okay with us, and in fact, we're looking forward to it. It feels like we're just going to be able to get so much more done and put so much more care and craft into each video because of how much more bandwidth we'll have. And so that is the third group: the folks who are really excited to be more ambitious with their work. Maybe even people who were intimidated.

【译】可以把你的 AI 模型指向 DaVinci Resolve，直接让它通过 MCP（模型上下文协议）来控制它。所以当我看这些讨论时，感觉又和软件开发者们当初的感受非常相似——他们很快就意识到，自己的手艺将要发生如此巨大、如此迅速的变化。看起来大致有三派。第一派是比较硬核的剪辑师，他们认为创造力——具体说就是视频剪辑的创造力——是无法被解决的。让视频剪辑如此特别的，并不只是在软件里点来点去，而是决策过程：展示什么、什么时候展示、如何讲出最有效的故事。真正有魔力的地方就在这里，这是第一派。第二类人则是我这样的人：内容创作者、YouTuber，我们真正在乎的是尽快发布尽可能好的内容。最让我兴奋的是谈论人工智能、谈论未来、谈论科技，然后把这些想法分享给你们。我对视频剪辑过程本身并没有那么大的热情。最初几百条视频确实是我自己剪的，一开始我也挺享受这个过程，但很快就变得枯燥乏味了。所以对我、乃至对我团队里的剪辑师来说，我们也许再也不会去碰时间线——也就是直接进 Premiere 或 DaVinci Resolve 手动剪辑、来回拖动素材片段——我们可能不再做这件事，这对我们来说其实完全没问题，甚至我们还很期待。感觉上，因为可支配的时间精力多出了这么多，我们能在每条视频里投入更多的用心和打磨，完成的事也会多得多。这就是第三类人：那些非常兴奋能对自己的作品更有野心的人，甚至包括那些曾经望而却步的人……

[240s - 360s]

By getting into some of these more traditional video editors, and they had the desire to create videos and put out their thoughts, their own stories, but they just maybe couldn't get over that learning curve of using some of these tools. Now it's completely democratized, and I'm particularly excited about this because it is a convergence of multiple different things I'm interested in: making videos, and technology, and AI, and how things might be changing, and how the world might be changing because of AI, and even software development, which seems to be following a very similar trend. So I wanted to share my thoughts on these things, including answering the questions that I think a lot of people are asking themselves: Is video editing actually solved, or is it just hype? And if that's true, if it really is solved, what happens to video editors? And how does that extend to other creative fields? If you're an artist, for example, and AI can just make anything, what happens to you? And have we seen this before? And the biggest question, something that I wrestle with every day: If AI can edit, can it also be creative? And if it can be creative, what happens to humans? What is left for humans? And so while I was editing those first few hundred videos, I would record for probably about an hour, and then it would take me another five, six, sometimes seven hours to just edit the video, and that really limited what I was able to get done in that day. So when we talk about agentic video editing, what are we actually talking about? Let's start there. I will tell you first and foremost: it is not AI video generation. You've probably seen a lot of the AI video slop out there. This is not that, and it's also not a one-shot process. This isn't: I'm going to record a video, I'm going to drop it in AI, and it's just going to edit it end to end flawlessly and know exactly what I want, know exactly what my taste is, and how to put it all together.

【译】他们曾被某些比较传统的视频编辑器吓退，但他们其实有创作视频、把自己的想法和自己的故事发出去的愿望，只是可能怎么也迈不过使用这些工具的那道学习曲线。如今这件事已经完全民主化了，而我对此尤其兴奋，因为这是我感兴趣的多个不同领域的交汇：做视频、技术、AI、事物可能如何变化、世界可能因 AI 而如何改变，甚至还有软件开发——它似乎正沿着一条非常相似的趋势走。所以我想分享我对这些事情的思考，包括回答那些我认为很多人都在问自己的问题：视频剪辑真的被解决了吗，还是只是炒作？如果是真的，如果它真的被解决了，剪辑师会怎样？这又会如何延伸到其他创意领域？比如你是位艺术家，而 AI 什么都能做，你会怎样？这种事我们以前见过吗？还有最大的那个问题，一个我每天都在纠结的问题：如果 AI 能剪辑，它也能有创造力吗？如果它能有创造力，人类会怎样？还剩下什么留给人类？在我剪最初那几百条视频的时候，我大概录一个小时，然后还要再花五、六个小时，有时七个小时来剪这条视频，这真的限制了我一天能完成的事。所以我们说智能体式视频剪辑时，到底在说什么？就从这里开始吧。我首先要告诉你：它不是 AI 视频生成。你可能已经在外面看到过大量 AI 生成的视频滥造内容（slop），这不是那种东西，它也不是一次成型的过程。它不是：我录一条视频，丢进 AI，它就完美无缺地端到端剪好，精确知道我想要什么、知道我的品味是什么、知道怎么把这一切组装到一起……

[360s - 480s]

And then I just click publish. After that, what it is, and this is really important, is AI driving the software that humans previously would have driven. So what it actually is is just editing. It just looks different now. The same way that previous professions have evolved and have changed over time, we're just seeing that once again in now the editing field. So this is a major change from the way that we were editing videos even just a year ago. What video editing looked like just a year ago for us is I would record a video, and then one of my editors would take that video, manually watch it end to end, cut out all of the silences, cut out all of the bad takes, and then put that all together. And then that would even just be the beginning of the actual edit. We would have to decide how to cut, how to zoom, what B roll we wanted to include, and where, how the keyframes should move. All of this was just manually done, click by click, in something like DaVinci Resolve. And to be honest, we have relatively simple videos to edit. But now what that looks like with agentic video editing is we drop the files in, and AI automatically looks for the silences, looks for the retakes, and will cut them out. And then we manually go in and review each one. And this is the same exact thing for the rest of the editing process, whether we're talking about zooms or B roll to add. AI just helps us by giving us options, maybe taking a first pass at it, and then ultimately one of my editors is looking at it and making creative decisions. And I want you to keep that in mind. The creative decision that is something that I'm going to come back to multiple times through this video. Humans are now taking on the role of creative director. And this isn't the first time we've had this type of discussion. This has already happened in a massive

【译】然后我只需点一下发布。在那之后，它究竟是什么——这一点真的非常重要——是 AI 在驾驭以前由人类驾驭的软件。所以它实际上就是剪辑，只是现在看起来不一样了。就像以往的各种职业随时间演变、改变一样，我们只是正在剪辑领域再一次见证这件事。所以相对于哪怕仅仅一年前我们剪视频的方式，这都是一个重大变化。就在一年前，我们的视频剪辑是这样的：我录一条视频，然后我的一位剪辑师接过这条视频，从头到尾手动看一遍，剪掉所有的静默，剪掉所有失败的镜头，然后把这一切拼接起来。而这甚至才只是真正剪辑的开始。我们还得决定怎么切、怎么缩放、想加入哪些 B-roll 素材（空镜/插画面）、加在哪里、关键帧该怎么运动。这一切都是在 DaVinci Resolve 之类的软件里一下一下点击、手动完成的。说实话，我们要剪的视频已经算相对简单的了。而现在有了智能体式视频剪辑，流程变成：我们把文件丢进去，AI 自动寻找静默段、寻找重录的镜头，并把它们剪掉，然后我们手动进去逐一复核。剪辑流程剩下的部分也是完全一样的道理，不管说的是缩放还是要添加的 B-roll 素材。AI 只是通过给我们提供选项、也许先做一版粗剪来帮我们，最终仍然是我的一位剪辑师来审视它并做出创意决策。我希望你把这一点记在心里：创意决策——这是我在整条视频里会反复回到的话题。人类如今承担起了创意总监的角色。而这并不是我们第一次进行这类讨论。这已经在一个庞大的……

[480s - 600s]

industry because of artificial intelligence, and that is software engineering. Around the end of 2025, AI became insanely good at writing code, and it got so good it actually got better than humans. Not only could it write far more code, but it typically, on average, wrote better code, higher quality code. And I literally mean this happened overnight. It was an Anthropic model that had just come out, and it was far and away more capable than anything else we had seen before. And a lot of people thought, okay, this is the end of software engineers. We no longer need human software engineers. I never really believed that. I thought we would need more software engineers than ever because it just meant that software engineers were no longer writing code by hand. They were managing fleets of agents that were writing code. They were verifying, and most importantly, they were making decisions about the direction of the product, the direction of the software. But they were not writing code. And now teams at the cutting edge of using AI for software development are shipping more than ever. And now the same thing is happening with video editing. Editors have always had the job of taking raw footage and making it as clear and compelling and as interesting of a story as possible. And that's still the job. It's just that the tools have changed. They're just not manually going in and adjusting keyframes and looking absolutely frame by frame at things. There's no more dragging clips around. And so, similar to software engineers, video editors who adopt artificial intelligence in their workflows will become creative directors. They are going to make the decisions about creativity, and that is still squarely in the realm of humans. What is the most compelling story we can tell to other humans? So, is video editing actually solved? The mechanical part, the

【译】行业里因为人工智能而发生过了，那就是软件工程。2025 年末左右，AI 写代码的能力变得强得离谱，强到实际上超过了人类。它不仅能写出多得多的代码，而且通常、平均而言，写出的代码更好、质量更高。我说的可是字面意义上的一夜之间发生。那是 Anthropic 刚刚推出的一个模型，它的能力远远超过我们此前见过的任何东西。很多人就想：好吧，软件工程师到此为止了，我们不再需要人类软件工程师了。我从来不相信这一套。我认为我们会需要比以往任何时候都更多的软件工程师，因为这只意味着软件工程师不再亲手写代码，而是在管理一队队写代码的智能体编队。他们在做验证，而最重要的是，他们在做关于产品方向、软件方向的决策。只是他们不再写代码了。如今，在把 AI 用于软件开发这方面处于最前沿的团队，交付的东西比以往任何时候都多。而现在同样的事情正在视频剪辑领域发生。剪辑师的工作从来就是把原始素材变成一个尽可能清晰、尽可能有说服力、尽可能有意思的故事。这份工作依然是这份工作，只是工具变了。他们只是不再手动进去调整关键帧、不再一帧一帧地死盯画面，也不再拖来拖去地移动素材片段。所以和软件工程师类似，那些在工作流中采用人工智能的剪辑师将成为创意总监。他们将做出关于创意的决策，而这仍然牢牢属于人类的领域：我们能讲给其他人听的、最有说服力的故事是什么？那么，视频剪辑真的被解决了吗？机械性的部分，也就是……

[600s - 720s]

Clicking, the dragging around in traditional video editors is more or less solved, but the creative part of telling a compelling story is not solved in the slightest, and I have no inclination that it's going to be solved anytime soon. AI can create infinite variations, but it just doesn't know what's going to be compelling to another human. It doesn't have the experience to really tell a story in a way that other humans are going to resonate with. AI today is really good at looking at its training data and trying to figure out some version of its training data or some combination that humans may not have seen of its training data, but it's not necessarily coming up with net new ideas, and those net new ideas are what humans are incredibly good at. And I think we're going to see a lot of this across every industry where somebody works in front of a computer. We're going to start leveling up higher and higher. We're going to be managing agents that are doing the more tedious work, and I'm here for it. I'm excited about it, and that's why I'm also excited to tell you about the sponsor of today's video, Lovable, which is doing the same thing for code and businesses. Running a business usually means duct taping three or four different apps together because none of them really work exactly how you want. But if you're like me, you want to build things yourself and you want them to be exactly how you want them, and that's where Lovable comes in. Lovable is a software creation tool where you build the actual software that runs your business. I described what I wanted in plain English and built a public model hub and leaderboard for my channel with real exportable code, plus hosting, uptime, and SEO all built in. It's SOC 2 and ISO certified with security scans on every publish, serving over 720 million monthly visitors. And so even if you're not

【译】在传统视频编辑器里的点击、拖拽，基本上算是解决了，但讲出一个有说服力的故事这个创意部分，丝毫没有被解决，我也不认为它会在短期内被解决。AI 可以创造出无限的变体，但它就是不知道什么会对另一个人有说服力。它没有那种经验，无法真正以一种能让他人产生共鸣的方式讲故事。今天的 AI 非常擅长审视自己的训练数据，试图找出训练数据的某种版本、或者人类可能没见过的某种组合，但它不一定会提出全新的想法，而恰恰是这些全新的想法，是人类极其擅长的。我认为，在每一个有人坐在电脑前工作的行业里，我们都会看到大量这样的情形。我们会开始一层一层地往上升级。我们将管理那些去做更枯燥工作的智能体，而我对此乐见其成，我为此感到兴奋。也正因为如此，我同样很高兴向大家介绍今天视频的赞助商 Lovable，它正在为代码和企业做着同样的事情。经营一家企业，通常意味着用胶带把三四个不同的应用勉强粘在一起，因为没有一个是真正完全按你想要的方式运作的。但如果你像我一样，想自己动手把东西做出来，想让它们完全如你所愿，这就是 Lovable 的用武之地。Lovable 是一个软件创作工具，你可以用它构建真正运行你业务的软件。我用平实的英文描述了我想要的东西，就为我的频道搭建了一个公开的模型中心与排行榜，带有真正可导出的代码，另外托管、正常运行时间保障和 SEO 也全部内置。它通过了 SOC 2 与 ISO 认证，每次发布都进行安全扫描，每月服务超过 7.2 亿访客。所以，即便你不是……

[720s - 840s]

a security expert, you can have confidence in what you're deploying. From that same chat, Lovable also gives growth advice, creates ad assets, and launches campaigns across Google, YouTube, Instagram, and Facebook. Only spending money when you approve. I'll drop a link down below. Make it yourself with Lovable. So I'll ask the question again: Is video editing actually solved? Well, it's solved in the same way that DaVinci Resolve and Premiere Pro stopped people from physically cutting film, and that was a big evolution. Rather than having to tediously manually and physically cut film piece by piece and stitch it together, we moved to digital. We moved to Premiere and DaVinci Resolve, and that allowed us to do so much more. And now we're seeing the next evolution of that. Rather than controlling DaVinci Resolve and Premiere directly, we use our agents to do it. And it's not solved in the way that you can just drop a raw video in and expect a compelling, awesome, perfect video story to come out the other side. It just doesn't happen. And remember this: It is also a spectrum. The videos that we make on this channel are quite simple, generally, to edit, and you can compare that against the Odyssey, one of the biggest movies of the decade, and the complexity and the amount of decisions that go into editing a video like that is tremendous. And our videos are pretty procedural. We know exactly what a video is going to look like, and we make three or four per week. But again, let's compare that to the Odyssey. Every single frame is a creative choice. So these are not comparable, and I don't see AI video editing doing a movie, a film like the Odyssey anytime soon. But there are lots of videos that don't necessarily need creativity in the video editing, but still deliver a

【译】安全专家，你也能对自己部署的东西有信心。在同一个对话里，Lovable 还会给出增长建议、制作广告素材，并在 Google、YouTube、Instagram 和 Facebook 上投放推广活动，而且只在你批准之后才花钱。我会在下方放一个链接。用 Lovable，自己动手做出来吧。所以我再问一次这个问题：视频剪辑真的被解决了吗？这么说吧，它的解决方式，就和 DaVinci Resolve 与 Premiere Pro 让人们不必再物理裁剪胶片一样，而那是一次重大的演进。以前人们不得不枯燥地手动、物理地一段一段裁剪胶片再拼接起来，后来我们转向了数字化，转向了 Premiere 和 DaVinci Resolve，这让我们能做的事多得多。而现在我们看到的是它的下一次演进：不再是直接操控 DaVinci Resolve 和 Premiere，而是让我们的智能体去做。而在另一种意义上它并没有被解决——你不能只是把一段原始视频丢进去，就指望从另一头出来一个有说服力、精彩、完美的视频故事。这种事不会发生。还要记住这一点：它其实也是一个连续的光谱。我们在这个频道做的视频，总体来说剪辑起来相当简单，你可以拿它和《奥德赛》——这个十年里规模最大的电影之一——比一比，剪辑那样一部影片所涉及的复杂度和决策数量是惊人的。而我们的视频是相当流程化的。我们确切知道一条视频会是什么样子，而且我们每周做三到四条。但再强调一次，拿它和《奥德赛》比比看，它的每一帧都是一个创意选择。所以这两者没有可比性，我也不认为 AI 视频剪辑会在短期内做出《奥德赛》那样的电影。但有很多视频并不一定需要在视频剪辑上有什么创意，却依然能传达出……

[840s - 960s]

value and those videos may be solved, and you might be able to pretty soon, if not right now, just drop in, for example, a tutorial video and just have AI edit it end to end, or a podcast, or an explainer, or even internal videos, and that's the majority of media that goes out today. So a lot of those styles of videos might be solved, but here's the thing: can AI actually be creative? And this is my strongest argument for humans being in the loop for the foreseeable future. We haven't really seen AI be truly creative yet. Obviously, AI can make every single permutation of every option and spit it all out to us, but ultimately, like that's not creativity. That is just creating everything. One of those might be incredible and world-changing, but it still requires a human to go through each of them and figure out which one is actually meaningful. AI is incredibly good at looking at its training data and reformulating what already exists. All of AI work is derivative. So here's an example: we're seeing all of these incredible math problems, these open, challenging math problems fall one by one over the last couple months. And if you look at the Riemann hypothesis specifically, which is widely regarded to be the hardest math problem of all time, stumping humans for you know 150 years, AI just solved it. What AI did to solve that problem wasn't come up with new math for it. It just took what already existed, the ingredients, and put them together in a new way, in a way that was far more complex than humans were capable of understanding. But I want to give a counter argument to that argument for a second because this is actually something my team brought up to me, which is kind of a good point, which is.

【译】价值，而那些视频可能已经被解决了，而且你可能很快——如果不是现在的话——就能直接丢进去，比如，一个教程视频，让 AI 端到端地把它剪完；或者播客、讲解视频，甚至企业内部视频，而这些正是当今产出的大部分媒体内容。所以很多这类风格的视频可能已经被解决了，但问题在于：AI 真的能创造吗？这是我支持在可预见的未来让人类留在决策环里的最有力的论据。我们还没有真正看到 AI 表现出真正的创造力。显然，AI 可以把每个选项的每一种排列组合都做出来，然后全部吐给我们，但说到底，那不是创造力，那只是把所有东西都造出来。其中某一种可能令人惊叹、能改变世界，但仍然需要人类把它们一个一个过一遍，弄清楚哪一个才真正有意义。AI 非常擅长审视自己的训练数据、重新组合已经存在的东西。AI 的所有作品都是衍生的。举个例子：过去几个月里，我们看到这些了不起的数学问题，这些开放性的、极具挑战性的数学问题一个接一个地被攻克。具体看看黎曼猜想，它被普遍认为是有史以来最难的数学问题，困扰了人类大约 150 年，而 AI 刚刚解决了它。AI 解决这个问题的方式并不是为它发明新的数学。它只是拿走已经存在的东西——那些“原料”——用一种新的方式把它们组合在一起，而这种方式复杂到远超人类所能理解的程度。不过我想对这个论点给出一个反驳，因为这其实是我团队向我提出的，算是个不错的观点，那就是……

[960s - 1080s]

The famous move 37. So Google DeepMind developed this AI system called AlphaGo, and it was incredible at playing the board game Go. And it played the best Go player in the world, the best human Go player in the world, Lee Sedol. And on move 37 in their famous match, the AlphaGo system chose a move that all commentators, all analysts watching the game live, just thought, "Well, that was a blunder. We don't understand what happened there. That was not a good move." And it wasn't until way later in the game that everybody realized, "Oh, that was maybe one of the most brilliant Go moves ever." And it was different from how humans play. It had come up with truly a novel idea, or maybe that idea was just similar to the Riemann hypothesis, so complex that humans just couldn't think of it. But once everybody understood that move, they saw that it was actually an incredible move. And so this half closes the big question: Will creativity remain in the human realm? And if so, for how long? How will this affect jobs? What will change about our jobs? And so we have seen this before, even within the editing industry. Editing has been through multiple layers of abstraction already. As I mentioned earlier, editors would physically and manually cut film and tape it together. That's how editing used to get done. That was called the flatbed era. Then came the era of NLEs, Avid in 1989, and then recently Premiere Pro and DaVinci Resolve. These are software suites that allowed people to edit digitally. Editing moved onto a computer timeline with a simple click to undo, rather than razor blades and tape. And now AI drives the timeline.

【译】著名的第 37 手。Google DeepMind 开发了一个叫 AlphaGo 的 AI 系统，它下围棋棋盘游戏的能力惊人。它对上了世界最好的围棋棋手、世界上最好的人类棋手李世石。在他们那场著名的对局中，走到第 37 手时，AlphaGo 系统选了一步让所有解说、所有在线观看比赛的分析师都觉得“嗯，那是个败着。我们搞不懂那里发生了什么。那不是一步好棋”的棋。直到比赛很靠后的阶段，大家才意识到：“哦，那也许是有史以来最精彩的围棋手法之一。”而且它和人类的下法不同。它真的想出了一个全新的想法，或者也许那个想法就像黎曼猜想一样，复杂到人类根本想不到。但一旦所有人都理解了那一步，他们发现那其实是不可思议的一手棋。所以这就把那个大问题回答了一半：创造力会留在人类领域吗？如果是，又能留多久？这会如何影响就业？我们的工作会有什么变化？其实这一幕我们早就见过，就连剪辑行业内部也是。剪辑已经经历了多个抽象层级。正如我之前提到的，剪辑师曾经要亲手物理裁剪胶片再把它们粘在一起。剪辑过去就是这么完成的。那被称为平板剪辑台时代。然后迎来了非线性编辑系统（NLE）的时代——1989 年的 Avid，再后来是近年的 Premiere Pro 和 DaVinci Resolve。这些软件套件让人们能够进行数字剪辑。剪辑搬到了电脑的时间线上，点一下就能撤销，而不再需要刀片与胶带。而现在，是 AI 在驱动时间线。

[1080s - 1200s]

In those video editors, and maybe soon we won't need the video editors at all. And here's the thing, and I am very empathetic to people who feel this way, but there were at each of these jumps a group of editors who just thought that next evolution of their job was just frankly bad, and they didn't want to keep up. And those are the editors that did get left behind. The ones that did adopt NLEs, the ones that did adopt Premiere Pro and DaVinci Resolve, they were the ones that got hired more and were able to get more done in higher quality work. And then we have the same pattern with coding. There's certainly a group of software developers that think AI-written code is just garbage. It's just slop, or they just love the craft of coding, and that's totally fine. Like if you love to code, if you love to splice film manually, more power to you. I hope you continue that craft, but it is ultimately just a hobby at that point. If you want to make the biggest impact on your industry, you have to adopt these new tools. The same thing that people said about software engineers, the same thing that people said about all knowledge work jobs is the same thing people are saying about AI editors. Humans that adopt AI for the job will replace humans that don't. Okay, so what happens to editors' jobs? What does this actually mean? They're not physically editing. They're not digitally editing. What do they do? Let me be honest for a second. I think we're going to have fewer editors per video. It's just the way things are going to go. One single developer can write much more code. One single editor can edit much more video. But when something gets cheaper to make, that doesn't mean first of all the quality goes down. In fact, quite the opposite. When you're not spending as much time editing the video manually.

【译】——在那些视频编辑软件里，而且也许很快我们根本就不再需要视频编辑软件了。话说回来，我对有这种感受的人非常同情，但在每一次这样的跃迁中，总有一群剪辑师觉得他们工作的下一次演进简直糟透了，不想跟上。而那些正是被落下的剪辑师。那些真的采用了 NLE、真的采用了 Premiere Pro 和 DaVinci Resolve 的人，才是被聘用得更多、能以更高质量完成更多工作的人。编程领域也是同样的模式。确实有一群软件开发者认为 AI 写的代码就是垃圾，就是 slop（粗制滥造的东西），或者他们单纯热爱编程这门手艺，这完全没问题。如果你热爱写代码，如果你热爱手工接片，那就祝你顺利。我希望你继续这份手艺，但到那个地步，它终究只是一种爱好了。如果你想对自己的行业产生最大的影响，你就必须采用这些新工具。人们对软件工程师说过的话、人们对所有知识工作岗位说过的话，正是现在人们对 AI 剪辑师说的话。在工作中采用 AI 的人会取代不采用的人。好，那么剪辑师的工作会怎样？这到底意味着什么？他们不做物理剪辑了，也不做数字剪辑了，那他们做什么？让我坦白说一会儿。我认为每个视频需要的剪辑师会更少。事情就会这样发展。一个开发者能写多得多的代码，一个剪辑师能剪多得多的视频。但当某样东西的制作变得更便宜时，首先这并不意味着质量会下降。事实上恰恰相反。当你不用花那么多时间手动剪辑视频时……

[1200s - 1320s]

You can spend so much more time thinking about how do I make the best story, and you can also make more stories. And when something gets cheaper, it typically gets produced more. That's Jevons paradox. Cheaper editing means more videos, more channels, and probably more editors overall. But here's the thing, and this is actually something my team brought up: there's not infinite attention. Like you can make a million videos a day, that doesn't mean people are actually going to watch a million videos a day. But I think there are two dimensions in which to think about this. You can certainly just have a higher volume of whatever it is you're creating, but you can also increase the quality because you're not having to spend so much manual time creating the thing. You can spend more time thinking about how to elevate the quality of the thing you're making. So editing is not going away. Actually, controlling the timeline, controlling the software, that is probably going away. But if you enjoy doing that, please continue to do it. But don't edit by hand for work. Edit by hand for fun. Use AI for work. And I've already given a few examples of what this could mean for other creative endeavors, for other industries. And I'm truly of the mind that AI is another tool in your toolkit. It's another layer of abstraction. It's the same reason that humans don't write binary code. They started writing languages above binary code that looked more akin to human-readable languages because it just made it easier, and it made us capable of writing a lot more code. And so that's how you have to think about all knowledge work now. We are being abstracted away from the nitty-gritty, from the manual work. We are now directors. We are now creatives, and we should embrace that. And the rule seems to be the same everywhere.

【译】你就能把多得多时间花在思考“我怎样才能做出最好的故事”上，而且你也能做出更多的故事。而当某样东西变便宜时，它的产量通常也会增加。这就是杰文斯悖论。更便宜的剪辑意味着更多的视频、更多的频道，而且总体上很可能意味着更多的剪辑师。但问题是——这也是我团队提出的：注意力不是无限的。你可以一天做一百万个视频，但这并不意味着人们真的会一天看一百万个视频。不过我认为可以从两个维度来思考这件事。你当然可以提高你所创作内容的产量，但你也可以提升质量，因为你不必再花那么多手动时间去制作这个东西。你可以把更多时间花在思考如何提升你正在制作之物的质量上。所以剪辑不会消失。实际上，控制时间线、控制软件，这部分很可能会消失。但如果你享受这样做，请继续做下去。只是别为了工作而手动剪辑。为了乐趣手动剪辑，为了工作使用 AI。我已经举了几个例子说明这对其他创意领域、其他行业可能意味着什么。我真心认为 AI 是你工具箱里的又一件工具。它是又一个抽象层级。这和人类不直接写二进制代码是同一个道理。人类开始编写二进制代码之上的语言，它们看起来更接近人类可读的语言，因为这让事情更简单，也让我们能写出多得多的代码。所以现在你必须这样看待所有知识工作。我们正在从琐碎细节、从手工劳动中被抽象出来。我们现在就是导演，我们现在就是创意工作者，我们应该拥抱这一点。而这条规则似乎放之四海而皆准。

[1320s - 1440s]

The mechanical work is going away. The creative work is lasting. And so, I think the last question is, what does this mean for entry-level positions? If a senior editor can now make ten times as many videos, why would they ever need to hire a junior editor? And how would that junior editor ever learn? And so, I think what's likely going to happen is the entire skill stack is just going to be elevated. That entry-level editor is now going to be able to edit more on day one than they would have otherwise. The senior editor is going to teach them how do I tell a compelling story? What makes a video look good? What makes a video interesting to watch? And so, that's the skills that they're going to be learning. And then finally, I truly believe there are infinite problems in the world to solve. What we're seeing right now is this very high friction period where people are trying to figure out, okay, well, I'm getting so much more done, and does that mean somebody else isn't getting a job? And there's certainly some of that now, but because there are infinite problems and there's seemingly less humans involved in any individual project, we can take on more work, differentiated work, work that previously couldn't be justified to take on because the ROI wasn't there. It just costs too much for the market that was trying to be served. But now again, everything's becoming cheaper to produce. That we have this highly deflationary technology putting pressure on prices, and that just means we can serve smaller audiences and still make it profitable. And my favorite part of all of this is it just feels like it's all becoming democratized. Somebody who didn't have any experience writing software or editing videos can now build beautiful software, go sell it, can now edit their own videos, show it to their family, or

【译】机械性的工作正在消失，创造性的工作则会留存。所以我想最后一个问题是：这对入门级岗位意味着什么？如果一个资深剪辑师现在能做出十倍数量的视频，那他们为什么还需要雇一个初级剪辑师？而那个初级剪辑师又要怎么学习？所以我认为很可能发生的情况是，整个技能栈都会被抬高。那个入门级剪辑师在第一天的剪辑量，现在就会比原本能达到的多得多。资深剪辑师则会教他们：我怎么讲一个有说服力的故事？什么让一个视频看起来好看？什么让一个视频看起来有意思？所以这些才是他们要学习的东西。最后，我真心相信世界上有无限的问题等着解决。我们现在看到的是一个非常高摩擦的时期，人们在试图弄清楚：好，我现在能完成多得多的工作了，这是不是意味着别人就得不到工作了？现在确实有这种情况，但因为问题是无限的，而且似乎每个项目里参与的人更少了，我们就能承接更多的工作、差异化的工作——那些以前因为投资回报率不够而无法立项去做的工作，因为对于想要服务的那个市场来说成本太高了。但现在，一切又都在变得更便宜。我们拥有这种高度通缩型的技术在压低价格，这就意味着我们可以服务更小的受众群体，并且仍然有利可图。而这一切中我最喜欢的部分是，感觉一切都正在被民主化。一个从没有写过软件、也没剪过视频的人，现在可以构建漂亮的软件、拿去卖，现在可以剪自己的视频，放给家人看，或者……

[1440s - 1504s]

put it on YouTube, maybe even make a movie from it, without the need to learn the technical bits of how to do it. And I know I'm going to get some pushback on that, but I really like it. I want more people being creative. I want more people making things, and we've done that here. And I've actually been working with my team on a piece of software called Scarlet, which is what I believe is the next generation of AI video editing. It basically makes it super easy for you to work with AI to edit videos and to review as quickly as possible. I'm going to drop a link down below. It's open source. It's completely free. We've been working on it. Go check it out. And we edited this very video with AI with Scarlet. And another industry that is feeling this transition very viscerally is mathematicians. And I actually made a video about the Riemann hypothesis, one of the hardest math problems ever, being solved by AI just a couple weeks ago. Go check that out right here.

【译】……放到 YouTube 上，甚至可能用它做一部电影，而不需要去学习怎么做这些的技术细节。我知道这会招来一些反对，但我真的很喜欢这样。我希望更多人有创造力，我希望更多人去做东西，而我们自己在这里就已经这么做了。实际上我一直在和我的团队开发一款叫 Scarlet 的软件，我相信它是下一代 AI 视频剪辑工具。它基本上能让你非常轻松地与 AI 协作剪辑视频，并尽可能快地审片。我会在下方放一个链接。它是开源的，完全免费。我们一直在做这个，去看看吧。而且我们这条视频就是用 AI、用 Scarlet 剪的。另一个非常切身地感受到这种转变的行业是数学家。我其实做过一期关于黎曼猜想——有史以来最难的数学问题之一——在几周前被 AI 解决的视频。就在这里去看看吧。
