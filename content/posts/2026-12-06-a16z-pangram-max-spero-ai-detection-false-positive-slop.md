---
title: "更强的模型反而更好检测：Pangram 把误报率压到万分之一，slop 的要害不是 AI 而是成本转嫁"
date: 2026-12-06T19:06:45+08:00
draft: false
tags: ["灰色信源", "a16z", "行业访谈", "创业", "商业模式", "AI趋势", "Claude", "ChatGPT"]
categories: ["podcast-summary"]
summary: "a16z 合伙人 Olivia Moore 访谈 AI 检测公司 Pangram 创始人 Max Spero。早期检测器「基本就是随机」，Pangram 把误报率压到万分之一后才进学校市场。可检测性来自后训练塑造的审美偏好，更强的模型未必更难检测，但人类训练样本正被 AI 污染。slop 被定义为用 AI 把解读成本转嫁给读者，署名与披露决定估值，平台缺乏动力检测。核心判断：「知道」本身正成为独立价值。"
---
## 先说结论

这期 a16z 播客由合伙人 Olivia Moore 访谈 AI 生成内容检测公司 Pangram 的联合创始人兼 CEO Max Spero，a16z 领投了该公司的 A 轮 [0s–120s]。核心线索是一条从「不可能」到「万分之一」的曲线：早期检测器「基本就是随机」，《独立宣言》曾被判为 AI，Pangram 把误报率压到万分之一，并刻意等到这一步才进入最迫切、也最经不起误报的学校市场 [120s–360s]。真正的矛盾有两组：一是模型越强反而越好检测——后训练塑造了模型的审美偏好，ChatGPT 爱短句、Claude 爱长段，成了可识别的指纹 [480s–960s]；二是检测器依赖的「人类」样本正被它要检测的对象污染，团队只用 2022 年前的数据训练，「如何在 2026 年拿到好的人类标签」仍是未解的难题 [360s–480s]。节目后半把问题从「是不是 AI」推向「我们知道自己正在看什么吗」：嘉宾的定义里 slop 不等于 AI 内容，而是用 AI 把成本转嫁给读者 [1440s–1680s]；主持人的 AI 联谊会女孩实验说明，观众接受甚至享受明知是 AI 的用心之作，但没有人喜欢被愚弄 [1080s–1440s]；至今无人做成「全是 AI」的信息流，因为制作 AI 内容的乐趣与消费它的乐趣并不对称 [2280s–2400s]。读者该在意的理由是：当 Chrome 扩展开始在你浏览时逐条标注、而平台因激励错位缺乏动力认真检测 [2520s–2880s]，「知道」正在成为独立于内容本身的价值。

## 信源说明

- 频道/节目：a16z（YouTube 频道），主持人 Olivia Moore（a16z 合伙人），嘉宾 Max Spero（Pangram 联合创始人兼 CEO，Pangram 为 AI 生成内容检测公司）。
- 视频标题：Why ChatGPT and Claude Still Don't Write Like Humans
- 发布日期：2026-12-03；时长 3044 秒（50 分 44 秒）。
- 转写覆盖：26 段，0–3044 秒，无缺口。
- 讲者身份核实依据：主持人与嘉宾身份据节目页简介核实；转写本身不带讲者标签，文中发言归属按对话走向判断。
- 利益相关：主持人在开场说明 a16z 领投了 Pangram 的 A 轮，本期是投资方访谈自家被投公司创始人，嘉宾关于准确率与市场进展的数字均为其自述。
- 标题与内容：相符——节目用大量篇幅讲 ChatGPT 与 Claude 各自的写作与视觉「指纹」，以及为何更强的模型并没有更难检测；但标题未点明另一半内容：slop 的定义、署名与披露如何改变估值、平台激励错位，以及 Pangram 向图像与视频检测的扩张。
- 转写方式：本地 Qwen3-ASR 对英文音轨的转写，附录附逐段中文翻译。
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## 从自动驾驶转行做 AI 检测：一个只有「接近完美」才成立的品类

这期 a16z 播客由合伙人 Olivia Moore 主持，嘉宾是 AI 生成内容检测公司 Pangram 的联合创始人兼 CEO Max Spero。Olivia 在开场说明，a16z 领投了 Pangram 的 A 轮，并以「Waymo 爱好者的心情」调侃嘉宾的上一份工作：在 Pangram 之前，Max 做的是自动驾驶，只是在另一家公司 [0s–120s]。

节目以一段预告式剪辑开场，先把几条主线抛给听众：95% 与 99.99% 准确率之间的鸿沟、万分之一的误报率、YC 申请书里会失去什么、一位「完全是 AI 的联谊会女孩」，以及嘉宾自封的头衔「互联网 slop 清洁工」（internet slop janitor）[0s–120s]。这些线索在后文逐一展开。

回到起点，Max 解释自己为何从自动驾驶转向 AI 检测：ChatGPT 出来之后，他感到大语言模型是非常强大、非常有趣的技术，将会对社会产生重大影响；而他的背景是机器学习，也就是训练模型，因此希望找一个能用上这种经验、并且对这个「AI 先行」的未来产生净正向作用的问题 [0s–120s]。他选中的是当时已经有早期尝试、但效果相当参差的 AI 检测——他举的例子是，《独立宣言》曾被检测器「自信地」判定为 AI 生成 [0s–120s]。

在他看来，AI 检测是一个「只有准确率接近完美才真正成立」的品类，原因在于误报（把人类文本判成 AI）和漏报（把 AI 文本判成人类）的后果都很严重 [0s–120s]。这个前提也决定了 Pangram 后来的路线：不是先做一个能抓住简单案例的检测器，而是先把误报率压到足够低，再去谈市场。

## 95% 与 99.99% 之间：万分之一的误报率如何成为分水岭

Olivia 追问，这种「必须接近完美」的认知如何影响了第一个模型的训练和准确率的度量。Max 回忆，创业时市面上已经有不少检测器，团队试了一堆，「感觉基本就是随机」：你可以做一个很简单的检测器，抓住简单的案例，但在更难的案例上它会持续失手。于是很多人心里形成了一种印象——AI 检测根本不可能，至少是「我试过的那些都不管用」。这种不信任直接体现在用户情绪上：「上一个我试的都不行，我为什么要再试一个？」[120s–240s]

Pangram 的切入点是把这件事「真正做好」。Max 称，95% 准确率与 99.99% 之间的差距是巨大的，而 Pangram 把误报率做到了万分之一（one in ten thousand）——意思是，当 Pangram 说某段内容是 AI 生成时，你可以相当有把握地相信它确实主要是 AI 生成的。他认为正是这一点让 Pangram 在社交媒体和 Twitter 上「脱颖而出」[120s–240s]。

主持人随后把话题引向市场。她认为教育、也就是学校，是这个产品最迫切的使用场景：学校被 AI 生成的作业「淹没」，如果学生交上来的所有作业都是 AI 写的，学校的整套价值主张就被动摇了。因此学校是早期的买家，也在意质量，但它们的早期采购并不尽如人意——主持人说，自己至今仍不断看到关于 Turnitin的抱怨帖，这是她高中时期就有的问题，现在依然存在 [240s–360s]。这就引出了下一个问题：Pangram 是否把教育当作第一个要攻克的市场。

## 为什么 Pangram 起初刻意避开学校

面对「是否把教育当作第一个要修好的市场」的提问，Max 的回答是否定的。他回忆，当时团队想得更多的是内容审核：他们在各个点评平台上看到了大量 AI 生成的评论，并判断这会成为一个很大的问题 [240s–360s]。更关键的是，早期的模型还没有今天 Pangram 的准确率，因此团队「真的刻意回避教育」——理由很直接：「我们不想在教室里制造误报」，所以决定先不碰这个领域。直到把误报率降到万分之一，团队才认为「教育者可以对结果有信心」，开始进入这个市场，并且第一次看到了真正的成功 [240s–360s]。

这段叙述和主持人的观察形成互补：学校确实是最迫切、付费最早的场景，但产品只有在误报足够低之后才承接得住。「先避开、后进入」的顺序，本身就是对「误报后果严重」这一前提的执行。

## 从大学申请文书到全网文本：泛化带来的突破

Olivia 问，Max 与联合创始人 Bradley 之间是否有过一个「我们能做成、而且能比别人做得更好」的时刻或技术突破。Max 给出的答案不是某个算法，而是一次训练数据的扩展 [240s–360s]。

他回忆，Pangram 最早的模型只用大学招生申请文书训练，这些文书是从互联网上抓取的。之后他在 Yelp 工作的朋友提醒说，Yelp 上出现了很多 AI 生成的评论；团队于是把评论加进训练集，结果模型「在文书和评论两类上都做得更好了」。这是他们第一次意识到：这是一个泛化会带来收益的问题领域——对「AI 如何生成内容」的整体分布理解得越好，每一个具体用例都越受益 [240s–360s]。

由此确立的突破性方向是：去训练覆盖互联网上每一种文本的模型。Max 认为，正是这一点让他们得到了一个真正好的模型 [360s–480s]。换句话说，检测能力并不依附于某个垂直场景，而是来自跨场景的共性特征——这也解释了为什么公司可以先用点评评论「练手」，再回头去接对误报最敏感的学校市场。

## 后 ChatGPT 时代的训练数据：时间切分与「2026 年的人类文本」难题

主持人提出一个可能才成立一两年、但如今很难绕开的前提：AI 生成内容在互联网上的产出已经超过了人类生成的内容。她的问题是，训练或更新模型时，Pangram 会不会先把内容跑一遍 Pangram、确认不是 AI 再放进训练集，以及团队如何拿到一个好的训练集 [360s–480s]。

Max 说，今天团队对训练集标签的准确性非常谨慎，最好的办法是「按时间切分」（temporal split）：ChatGPT 发布之后的任何内容一律不用。他们发现，即便是 2022 年末的数据集，也已经混入了少量早期 ChatGPT 的内容，所以必须相当严格。但他同时承认这带来一个更长远的难题——如果五年后 Pangram 仍然只在 2022 年以前的数据上训练，而语言显然已经变了，那怎么办？他把「如何在 2026 年、互联网上如此多内容是 AI 生成的情况下，拿到高质量的人类内容标签」称为公司的一个活跃研究方向 [360s–480s]。

这个问题的实质是：AI 检测器所依赖的「人类」一侧样本，正在被它要检测的对象持续污染；按时间切分是一个当下有效、却无法无限延续的办法。

## 从「delve」到「不只是 X，而是 Y」：AI 文本特征的迁移

主持人由此回溯到第一个模型：嘉宾提到过看到 ChatGPT 污染的迹象，而普通人对于一眼就是 slop 的内容多少也能看出来，只是并不总是如此。她问，Pangram 最早用来区分「AI / 非 AI」的头几个指标是什么，这些指标又如何随时间变化 [360s–480s]。

Max 坦言最初「非常天真」：团队假设从互联网上抓来的一切都是人类写的。他们建了一个 2000 条样本的初始「VIP 集」——用他的话说，机器学习中常见的做法是人工精选出一个很强的数据集来跑评测。结果无论怎样改进模型，总有五六个样本被判定为 AI。他去找到原始评论、点进评论者的主页，发现「这里所有东西都是 AI」——所以这并不是误报，而是数据集本身的错误。团队由此意识到，必须对数据筛选非常小心 [480s–600s]。

主持人插了一句自己的体会：她在 AI 出现之前就是破折号（em dash）的重度用户，如今因此「成了受害者」——破折号成了 AI 文本的标志；嘉宾打趣说她现在得学会用逗号了 [480s–600s]。

至于早期指标，Max 说，早期 AI 模型对少数词语过度依赖：delve、intricate tapestry（错综复杂的织锦）、landscape 这类词，在 AI 文本中的出现频率是人类文本的一千倍。但随着时间推移，这些特征被「压平」了——研究者意识到人们很烦 ChatGPT 总说「让我们深入探讨一下」（let's delve into this），于是在训练集上把它们压回正常频率 [480s–600s]。

取而代之的是短语层面的模式。Max 举的例子是「it's not just X, it's Y」（不只是 X，而是 Y），主持人立刻接话「我正要说这个」。与单个词不同，这类模式里并没有某个被过度使用的 X 或 Y，而是一种更广泛的结构 [480s–600s]。

## 没有银弹：从风格特征到全文聚合的弱信号

Max 继续描述特征的变化：ChatGPT 写小说时偏爱短促的断句，Claude 则倾向于写冗长的长段落；总体上，特征的尺度在变长、范围在变大。因此今天很难说存在任何一个判断 AI 文本的「确凿证据」（smoking gun），也许以后还会出现——比如 Claude 近期常用的「honestly」和「load bearing」（承重的、关键的）。主持人说，她两周前第一次在会议里听到有人说「load bearing」，当时心想「这人要么是个非常先进的人类，要么我在跟一个 app 说话」；嘉宾则感慨 Claude 正在反过来影响我们、在我们身上训练 [600s–720s]。

Pangram 如今依赖的是另一条路径：极底层的信号，单独看每一个都不构成「确凿证据」，但把整篇文本中的弱信号聚合起来，就能得到相当强的预测 [600s–720s]。这与前面「从词到短语」的脉络一致——当显性特征被模型开发者逐个抹平，检测的重心就从「找口头禅」转向了「统计整体」。

## 「一看就是 Claude 做的幻灯片」：视觉领域仍处在「单词时代」

主持人做了一个对比：图像和视频的检测稍后再谈，但在很多视觉内容上，尤其是幻灯片和网站，人们仍处在上面说的「早期单词时代」，凭肉眼就能看出来——标题下面是一行莫名其妙全大写的副标题，然后是三个方框；嘉宾补充说还有页码；主持人接道：「02 / 08」。她认为这也会随时间演变，但同样令人好奇的是，仍然有这么多人心甘情愿地制作并发布这类「带着近乎百分之百 AI 特征」的内容 [600s–720s]。

Max 认为这背后有一个机制：当模型还是未发布状态、还在 Anthropic 内部打磨时，效果令人惊叹——「它能做出漂亮的幻灯片」，与人们平时见到的都不一样。但一来真正出色的模型很少，二来它们被极其广泛地使用，人们很快适应，并开始察觉「这看起来像 Claude 的幻灯片」或「这看起来像 ChatGPT 的网站」。他声称，给他看两个网站，他能说出哪个是 ChatGPT 做的、哪个是 Claude 做的，因为它们非常有辨识度——训练目标是「看起来要美」，但也就留下了大量标志性特征 [720s–840s]。

这里的因果链是：出色模型的稀缺，加上使用的广泛，让受众迅速适应，风格于是变成了「指纹」。也就是说，模型越好、越普及，其输出在人类眼中反而越容易被认出来。

## 汉堡店招牌与小学日历：投入决定输出是不是 slop

主持人由此提到 Nano Banana 和 GPT 图像生成带来的海报、营销素材的泛滥，说自己对此「有时很纠结」。她举了 TikTok 上的一个例子：一位家长想抗议孩子所在的小学，因为老师用 AI 制作了全年日历。她的看法是，这种抗议「某种程度上有道理」，但老师们根本没有时间，小企业主也一样——「在某些情况下，百分之百使用 AI 是非常好的选择」[720s–840s]。

Max 的回应把问题从「用不用 AI」转到「给了多少输入」：你投入到模型里的内容的程度，会决定输出能有多大的差异。如果只说「给我的汉堡店写一块招牌」，别的不给，那输出一定是通用的、看起来像 slop；但如果先用 iPhone 把所有菜品拍一遍、一起喂进去，结果可能好得多，因为它针对你的餐厅做了个性化，有了某种更特别的东西 [720s–840s]。



## 更强的模型未必更难检测

主持人提出了公司面临的一种「悲观版本」：随着实验室不断训练新模型，要检测什么是 AI 写的、AI 画的、AI 拍的，会越来越难；但也存在另一种可能——模型的进步并不等于更难被检测。她问 Pangram 到目前为止看到了什么 [840s–960s]。

Max 的观察是，在文本上，模型的能力在提升，但并没有变得更不具辨识度；恰恰相反，随着强化学习和后训练以非常独特的方式塑造模型的偏好，它们变得更有辨识度——模型偏好正确性，但也有自己的审美偏好。比如幻灯片和网站，它们不会做一个通用的东西，而是有特定的偏好；写作上也类似，模型很聪明、能很好地模仿各种风格，但仍有足够多的偏好，使其非常容易被检测出来 [840s–960s]。

主持人从行业角度补了一种可能：现在很多人在讨论「并不是每个任务都需要前沿模型」，她可以设想某些实验室判定「在『像人』这一点上已经够好了」，转而把改进方向放在其他不会降低可检测性的维度上。Max 表示同意，并说他能设想一个有多种备受推崇的模型、各自带有不同设计与写作审美的世界——那样 AI 输出会更多样 [840s–960s]。

这一段的含义是：可检测性来自模型的「偏好」，而偏好来自后训练的价值取向；只要实验室不把「不可检测」当作优化目标，能力提升与可检测性之间就没有必然的负相关。

## YC 申请书里失去的是什么：中位数与异常值

主持人提到嘉宾曾转发一篇关于创始人在 YC 申请中使用 AI 的帖子——帖子不是 Max 写的，而是别人「指出了这个问题」，核心担忧是申请者自己的声音会丢失。这也呼应了大学申请文书的讨论：很多人担心学生把自己的思考或作业外包给 AI。她问：Max 如何看待哪里最需要检测 AI？在 YC 申请书这类东西里，用 AI 写会失去什么？[960s–1080s]

Max 的回答围绕一个判断：创始人必须在某个方面是异常值（outlier）。而一旦使用 AI，尤其是用于写作、描述自己的想法，你就不会产出异常值式的结果，只会产出某种「中位数」的东西——听起来和其他申请一样，即便按 AI 出现之前的质量标准它算是「好」，它也不会同样地脱颖而出。他说那篇帖子花了很长时间讲这一点：完美打磨并不那么重要，更重要的是让个性透出来 [960s–1080s]。

Max 把这一原则从申请延伸到个人沟通和整个生活——他给朋友、家人、同事写邮件，从不让 AI 代笔，因为这是非常个人化的事；即使 Claude 能按某种客观质量标准把它润色得「更好」，那也不是他想要的，他沟通的目标是「与对方建立连接」[960s–1080s]。

主持人表示理解，并联想到自己小学时学习读写的经历：亲手书写的过程本身就在很大程度上塑造了思维和风格 [960s–1080s]。

## 写作即思考：没有捷径

Max 接过去说，这正是申请和写作——甚至是设计文档（design docs）这类东西——的另一层意义：「写作的过程就是思考的过程」。写得越多，打磨得越多，想得越透；AI 能省很多时间，但你在整体上花的时间少了，花在思考上的时间自然也少了。因此「对于深度思考一个问题，没有真正的捷径」[960s–1200s]。

主持人表示同意，并给出自己的经验：非常清晰的写作往往很简单，因为它通常是清晰思维的下游产物。她发现，只要用 ChatGPT 或 Claude「一次性生成」比简短邮件更复杂的东西，其中总有些内容第一遍读起来很顺畅，但仔细一想就有问题——你甚至可以问模型「这到底是什么意思」，模型会回答「哦，抱歉，其实没什么意思，我们重写吧」[1080s–1200s]。

她举了一个对照：如果让 AI 以 Paul Graham——公认清晰而简洁的写作者——的风格写一篇文章，差距会非常刺眼。AI 的输出仍然充满填充物，有很多明显没有被压缩到最简洁形式的内容；而 Paul Graham 的文章，你真的无法再压缩半分 [1080s–1200s]。

## AI 联谊会女孩实验：当观众「知道她是 AI」仍然买账

主持人转到光谱的另一端，并坦白自己做过一个实验：她在 TikTok 上做了一个「完全是 AI 的联谊会女孩」（AI sorority girl），视频是生成的，音频是生成的，内容是跳舞。人们的反响非常热烈。她认为部分原因恰恰在于「它是可检测的」，而她也在配合这个玩笑——观众是冲着故事去的，并不是因为他们以为这个女孩是真人 [1080s–1200s]。

她由此提问：是否存在人们消费 AI 内容反而更开心的情况？披露的界线又在哪里？

Max 说，很明显有一部分人要么不在意、要么「吃这一套」。他举了《Fruit Love Island》（转写原文，节目提到的 AI 内容案例）以及一批「AI 微短剧」应用——据他称，这些应用「赚了数十亿」、正在爆发，市场大得惊人 [1080s–1320s]。AI 视频带来的能力是「把一堆东西往墙上扔」：不必执着于做出好剧本或好制作，什么火了就火了，剩下的交给算法。他说自己从算法的角度理解它为什么成立，但个人层面「有什么东西不吸引我」——世界上有那么多好内容，他连获奖剧集和电影都没时间看完，不清楚为什么要花时间看一件没怎么用心的作品 [1200s–1320s]。

## 阿拉巴马联谊会招募：用心做的 AI 内容，与「别放弃，亲爱的」

主持人指出一个关键区别：她的联谊会女孩实验恰恰是用了心的，花了大量时间，不是随手做的 slop。嘉宾笑称「很多人会说花的时间太长了」。她于是解释自己是怎么做的 [1200s–1320s]。

这个实验的素材来源是「阿拉巴马联谊会招募」（Alabama Sorority Rush）——她说不打算为不熟悉的观众详细复述——但她已经连续五年、在每年八月初花太多小时看那些真实内容。因此她动手时心里已经有数：想塑造什么样的叙事、角色长什么样、她和其他女孩有何不同与相似、要把哪些阿拉巴马招募圈的「内部梗」写进脚本、故事要引向什么样的「电影感终极揭晓」[1200s–1320s]。

这段经历让她形成一个判断：带着真正的用心、思考和努力制作、观众是为了娱乐或为了「事件」而观看的 AI 内容，与那种让人以为「在和一个真人建立连接」的内容，是完全不同的东西 [1200s–1440s]。

她也提到了实验中让人不安的一面：有时会有不那么擅长立刻识别的年长女性给她发私信——「别放弃，亲爱的，你做得很好」——每次她都感到一阵愧疚；而当她点明「她是 AI」、大家把它当成内部梗一起乐的时候，她感觉很好。由此她得出一条真实的界线：「没有人喜欢被愚弄，也没有人喜欢以为自己在与一个人建立连接、然后发现对方不是。」这是她在制作 AI 内容时反复思考的边界 [1320s–1440s]。

Max 对此的回应是：无论你对 AI 内容赋予什么价值，「知道什么是 AI 生成的、什么不是」本身就有很大价值；这件事也说明了叙事与手艺在任何媒介中的力量，与媒介本身无关 [1320s–1440s]。

## 直播购物：「人与人之间的连接」在生成式内容时代的溢价

主持人把同样的逻辑延伸到消费领域：直播购物是另一个爆发式增长的消费趋势。她提到 Whatnot 是美国市场的早期领导者，而自己最近访问 eBay 首页时发现，那里已经不是静态图片了，最顶部是六个直播间 [1320s–1440s]。

她的解读是：人们喜欢「从别人那里」消费东西——看对方亲身体验、讲他们喜欢或不喜欢产品的哪些方面、推销它的卖点。在娱乐和商业中，几乎所有东西都带有人际连接的成分；而在生成式内容越来越多的世界里，人们正在更加向这一面靠拢 [1320s–1440s]。

她随口问：多久会有人做 AI 生成的直播购物？Max 回答，他已经听过一个这样的路演——「它要来了」，而且他自己也会看，「它们会有各自的娱乐性」[1320s–1440s]。

## 互联网 slop 清洁工：什么算 slop

主持人祭出嘉宾自封的头衔——「互联网 slop 清洁工」（internet slop janitor）——并问：在他看来什么算 slop？为什么这个词变得如此具有文化上的火药味？[1440s–1560s]

Max 的定义是：slop 与 AI 生成内容并不是一一对应的，很多 AI 内容在不同意义上是有价值的。问题在于 AI 是一个如此强大的工具，以至于它让人们可以把成本「外部化」到别人身上。他举的例子是：生成一份 15 页的设计文档发给同事，说「能帮我审一下吗？」——如果自己没在上面花心思，那就是把自己的成本转嫁给了同事。他认为 slop 这个词以及它引发的怒气，正来自人们「用 AI 生成的东西污染公共空间」，只因为它是如此容易生产。所以让 slop 成为 slop 的，是「容易」与「低投入」的结合 [1440s–1560s]。

主持人认同「外部化」这个提法，并讲了一个她合作的创始人的例子：此人不知怎么改造了自己的 Slack，让它先检测 AI 生成的内容、再替他摘要，因为他很忙，觉得「大家不是在发 slop，就是让 Claude 写自己的进展更新」。她的总结是：如果你用 AI 做出来的东西没有清晰的思路，你就是在把更多的解读成本转嫁给别人 [1440s–1560s]。

Max 接着说了自己最反感的一种用法：用 AI「扩展」自己的想法。把五个要点丢给 Claude、让它「据此写一篇文章」，这是一个「扩展式」的提示，产出的东西基本上就是大量填充物。「没人在乎 Claude 对你那五个要点怎么看。人们想知道的是你怎么想——这才是他们读你的原因。」[1440s–1560s] 对他来说，判断一次 AI 使用是否正当的标准，由此从「是否用了 AI」变成了「是否把未经思考的半成品推给了别人」。沿着这条线，讨论接着转向署名、披露与写作者应如何使用 AI。

## 压缩不是 slop，扩写才是

承接前文对「slop」的界定——它的要害是用 AI 把解读成本转嫁给读者——嘉宾 Max Spero 在这里给出一个反向的例子：如果一个人先自己写了十五页，再让 AI 压缩成一页纸，他认为 AI 在这类总结任务上做得相当好，产出也不会让人觉得是 slop [1560s–1680s]。Olivia 把这个区别概括为「长到短」与「短到长」：她自己的体验是，凡想让 AI 写超过一页的东西，提示就必须写得极其详细、极其规定化；即便如此，遇到重要的内容，很多时候仍要回头大量重写，因为 AI 跟不上她思路里的每一次跳跃，也拿不到她脑子里那些原本想放进去的例子 [1560s–1680s]。

Max 补充说，扩写也不是全无价值：AI 会做出某个假设，你看到之后能意识到「这不是我会做的假设」，然后去修正——这本身有用。真正的问题出在「扩写式提示」叠加「本人根本不读」就直接发出去 [1560s–1680s]。换句话说，区分 slop 的标准不是「用没用 AI」，而是产出有没有经过作者的思维，以及澄清的责任是否仍留在作者这边。

## Substack 上的署名：读者付费买的是谁的观点

话题转向 Substack。Olivia 提到 Pangram 与 Substack 有合作，平台会原生地给内容打标注；她的出发点是：如果我付钱订阅某个人的 Substack，我大概率买的是这个人的观点——至于这是否意味着必须是他原创的想法、必须从零到一独立完成全文，不同人可以有不同的看法。她的问题是：从与 Substack 的合作中，你们学到了作家如何使用 AI、读者又在署名问题上在意什么 [1560s–1680s]？

Max 先引用了一篇文章：一位在转写中记作「Chris Bass」的作者写过一篇很好的帖子（标题转写为 "against clawed fishing"；人名与标题均为转写疑似，无法核实）。文章的立场是：Substack 上确实有一些由 AI 辅助或生成的专栏能给人带来价值；真正让人难以接受的，是有人假装这些文字是自己写的、这些经历是自己的，而实际上只是 AI 生成的东西 [1560s–1680s]。Max 认为，这正是 Pangram 的价值所在：帮人们在没有被欺骗的前提下做出自己的价值判断 [1680s–1800s]。

Olivia 接过话说，AI 一直在变化、一直在变强，大多数人并没有一个可靠的「内置检测器」——她半开玩笑地说，也许你和我因为天天跟大语言模型打交道所以有，但像她母亲那样的普通读者，根本无从判断读到的东西是不是 AI 生成的 [1680s–1800s]。Max 的结论是：帮人弄清楚内容从哪里来，然后据此分配自己的金钱和注意力，这件事本身就有价值 [1680s–1800s]。

## 知道有多少是 AI，才能决定投入多少注意力

Olivia 把这个问题接回前文所说的「外部性」：了解内容里有多大比例是 AI，在很多情况下（她强调并非所有情况下）能帮读者决定愿意在上面花多少时间——「我要不要费力读完这篇？它代表的是这个人真实的思考和工作，还是一口气 one-shot 出来的？」[1680s–1800s]。Max 的态度是，他自己也会读 AI 内容，并不是一概跳过；但如果知道那是 AI 生成的，他会换一种视角去读——更注意核对，并试着分辨哪些观点来自背后那个真实的人、哪些来自模型 [1680s–1800s]。

Olivia 随后抛出一个她自己称为「也许有点极端」的想法：随着团队（她所在的 a16z）开始在日常工作里更多地使用 Pangram，她注意到有些任务也许本来就不该完全由人来做——也就是说，在某些场景里，「完全不用 AI」反而可能是一种失误 [1680s–1800s]。她认为 Pangram 并不是在主张「100% AI 就是坏、100% 人写就是好」，而更像一个光谱；Max 表示同意，并补了一句：不管落在光谱哪里，「知道」本身始终有价值 [1800s–1920s]。

## 人们付费买的是人，不是产出

Olivia 把这个逻辑推到就业市场：她预计随着更多白领工作被自动化、服务业在经济中由人类承担的部分里占比上升，「人付费给人」的部分会变得更突出。她举的例子是艺术委托：AI 可以用几美分生成一幅很好的「委托作品」，但人们仍然会委托艺术家，因为他们看重的是支持艺术、支持自己的朋友；知识工作也一样——如果请顾问出一份报告，她想知道的是「这是一次性生成的，还是真的投入了大量时间？我们到底从顾问那里得到了多少？」[1800s–1920s]。

她接着用自己的经验延伸：在农夫市集或手工市集上买东西，如果见到制作者、听对方讲制作过程，人们会对这件东西赋予不同的价值。她还提到自己在关于 AI 网红实验的博文里写过的类比：她会很乐意买一幅明知是复制品的毕加索印刷画；但如果以为是真迹买回来却发现是复制品，她会非常愤怒——两种东西都有价值，只是价值的方式不同，而前提是「知道」[1800s–1920s]。她的结论是：作品背后的叙事，和最终产出本身一样重要；Max 对此表示完全认同 [1920s–2040s]。

## 为什么欢迎第三方研究者来挑刺

Olivia 把话题拉到 Pangram 不久前发出的一项征集：邀请研究者用更新的模型、以及人机混合写作的文本来测试 Pangram。她想知道的是，有哪些东西是现有基准测试告诉不了他们、而 Max 最想弄清楚的 [1920s–2040s]。

Max 的回答从「透明」讲起：Pangram 一直自己发布大量基准结果，覆盖三类问题——混合文本、「是不是 AI」的二分类，以及在数百万文档规模上统计的误报率。但他坦承，现在真正缺的是近期的、高质量的第三方基准：上一份这样的基准大约是一年前做的，当时 Pangram 还在第 3 代（Pangram 3），而最新的模型还是 GPT-4o、GPT-4.1 这一档；十二个月过去，世界变了很多，所以这些第三方基准已经不能代表今天人们使用 AI 的方式 [1920s–2040s]。他想看到的是更有难度的基准，能把 Pangram 和市面上准确率参差不齐的其他 AI 检测器区分开；同时，让研究者帮忙发现 Pangram 自己可能漏掉的缺陷和盲区，本身就有价值 [1920s–2040s]。

为此 Pangram 设了一个「研究合作计划」：任何学术研究者都可以申请最多 5000 美元的 API 额度，只要计划公开发表结果，基本「不问问题」就会批准——Max 把这看作公司推动透明度的一部分 [1920s–2040s]。Olivia 的评价是，这种向学术界和研究社区靠拢的姿态很聪明：模型会被更严格地测试，并且在论文中被提及时获得可信度，对教育机构尤其如此 [2040s–2160s]。

## 万分之一的误报率，与「Pangram 不该是最终裁决者」

接着谈到误报。Olivia 的提问是：我们都见过学生因为一篇被标为 AI 的作文在学校惹上麻烦、或者有作者被取消图书出版合约的案例，而且有些案例到今天也不清楚到底是不是误报——那么 Pangram 如何教育用户了解它可能出错的地方，又如何处理创作者声称「Pangram 搞错了」的情况 [2040s–2160s]？

Max 分几层回答。第一，Pangram 确实存在误报，他给出的数字是万分之一（嘉宾称），并表示这个数字经过充分研究、在数百万文档上都成立；当数十万份学生作文被扫描时，手里有这个数字有助于把事情放进正确的尺度 [2040s–2160s]。第二，Pangram 不应该成为最终裁决者：在教育场景里，它通常是调查的第一步，接下来要展开的是一场对话——你的写作过程是什么？用了什么工具？——然后才是诊断和帮助 [2040s–2160s]。第三，出版业的情况更微妙：有人会拒不承认、越陷越深，而这背后是职业前途和百万美元级的图书合约；Max 说，他们见过有人因为未披露的 AI 使用而失去图书合约——注意，不仅仅是因为 Pangram 的判定 [2040s–2160s]。

## 一个「真正的误报」长什么样

在教育用户方面，Pangram 反复强调的一点是：文档越长，Pangram 越准确。Max 用一个具体例子说明「误报」实际的样子：他们跑过狄更斯的《双城记》，整本书里有一段被 Pangram 判定为 AI 生成——这显然是误报，因为这本书比 AI 早了太多（Olivia 打趣说「可能是时间旅行」）。但换算一下，这本书仍然被判为 99.8% 由人写 [2160s–2280s]。

与之对照，Max 说现在出版的一些书，按 Pangram 的判定有 70% 到 90% 是 AI 生成的——「这不是误报的样子」，这些基本就是 AI 生成的书。他把界线说得很具体：如果只看 50 到 200 个词，出现误报是有可能的；但到了两万、五万词的量级，就不再是「只是一个误报」的问题了 [2160s–2280s]。他强调，把这一区别讲清楚非常重要。

## AI 言情小说：读者也许不在乎，直到市场被挤占

Olivia 从消费者意识的角度举了一个品类：按她的理解，电子书里最畅销的类别至少包括言情小说，这些作者一年可能出两到五本书，读者读它们更多是为了故事和娱乐，而不是「创作归属」。在这种情况下，如果是 AI 生成的自出版言情，也许并没有什么问题 [2160s–2280s]。Max 回应说，这确实是 AI 生成图书的一个巨大品类 [2160s–2280s]。

但 Olivia 马上补上另一面：一方面你可能不在乎，另一方面这确实在挤占真实作者的空间。Max 表示同意——市场是有限的，真实作者正在艰难地与 AI 生成的工作流竞争，后者能以更快的速度产出更多的书；这有点像短视频，可以大量往墙上扔，看哪条能火 [2160s–2280s]。

## 为什么至今没有人做出「全是 AI」的信息流

Olivia 由此转向一个观察：她还没有见过哪个平台是以 AI 内容为主的——没有「AI 版的 Instagram」或「AI 版的 TikTok」；她见过不少相关的创业公司，但没有一个做出规模，也没有人成功 [2280s–2400s]。她举的参照是像 Fruit Love Island（转写疑似，无法核实）和 Italian Brainrot 角色这样的爆款：不管你怎么评价它们对世界的好坏，它们都是在和大量人类内容的竞争中流行起来的；可如果现在所有人都开始制作 AI 内容、把这些渠道灌满，情况就会变得更棘手 [2280s–2400s]。

Max 反问：那你认为 Sora 为什么失败了？Olivia 说自己这边有很多理论，但更想指出一个更早的参照：一个在转写中记作「Can of Soup」的应用（转写疑似，无法核实），做的是早期「AI 生成你自己的照片」，以信息流的形式呈现——用它给自己做内容非常好玩；但他们从中得到的教训是，观看「你知道并不是本人的真人内容」，并没有那么有趣。一个全是 AI、并且你知道背后没有真人的信息流，其价值主张——尤其是情感价值主张——就不存在了 [2280s–2400s]。她自己的体验也是如此：用 Sora 给自己和朋友做视频很有趣，但刷那个信息流一点也不好玩 [2280s–2400s]。

Max 把这归结为一个错位：制作 AI 内容的乐趣和消费它的乐趣并不对称。他说，用 AI 写出自己的宣言、和 Claude 合作弄出很酷的东西，这很有趣——但人们并不真的想读，哪怕作者在其中与 AI 协作过 [2280s–2400s]。Olivia 进一步限定：就目前而言，大量 AI 生成内容对小圈子最有娱乐性——她举 Suno 为例（她称之为一家很棒、规模很大、增长很快的公司），人们在上面的很多歌是极其私人化的：给家人、给朋友圈、给某人的生日；单曲对那一小群人来说可能非常有趣，但一个由这些歌组成的信息流未必有趣 [2400s–2520s]。Max 认同，并把这归为 AI 的个性化承诺之一 [2400s–2520s]。

## 寻找「Pangram 最终 Boss」，以及被当成 AI 的真人

Olivia 开了一个半认真的玩笑：她很想找到「Pangram 的最终 Boss」——那个天然写作风格最接近 AI、比所有人更早用「delve」这个词的人；Max 接话说，如果真有人的文风天然就是「AI 的声音」，那会很好笑；Olivia 顺势把范围扩展到 AI 摄影和视频创作 [2400s–2520s]。

对话随即转到反向的情况：有人把面条放进碗里拍了张照片，看起来完全像 AI 生成，但其实不是 [2400s–2520s]。Max 说，他有时会看到 TikTok 上迅速走红的真人，因为涨得太快，大量人去逐帧检视其内容、宣称这是 AI [2400s–2520s]。Olivia 认为这和信任被破坏有关——她提到在转写中记作「John Phil」的人物和「hands field AI influencers」（均转写疑似，无法核实）：一个刚爆红的人，你已经很难信任了。对话中随即有人总结说，以前大家用来形容这类人的词是「industry plant」（业内安插的假素人），现在则变成了「AI」[2400s–2520s]。

## Chrome 扩展：把「这是不是 AI」从家庭群聊里解放出来

Olivia 转而问起用户结构：Pangram 既有自助产品，也卖给企业、学校，还开放 API——需求最大、最有意思的用法在哪里 [2400s–2520s]？Max 说，增长最大也最快的用例，是普通人用 Pangram 来在「充满 AI 的互联网」里导航：Pangram 的 Chrome 扩展会扫描 Twitter、LinkedIn、Reddit、Substack 上的所有内容，告诉你哪些是 AI 生成的；最近又加上了对图片的自动扫描——告诉你这张图是真的、那张是 AI 生成的，比如在 Pinterest 上 [2520s–2640s]。他认为，人们觉得有用之处就在于：先弄清楚，再据此决定自己如何与之互动 [2520s–2640s]。

Olivia 用一个家庭场景印证：有一段时间，她家的家庭群聊基本上就是父母不断发来他们在 Twitter 或 Facebook 上看到的照片和视频，问「这是不是 AI？」；而她和同样在这里（a16z）工作的孪生姐妹 Justine 的工作，就是替父母当 Pangram。就在录制当天早上，她把 Chrome 扩展发给了父母，让他们自己判断——「这对我来说是个大消息」[2520s–2640s]。

她还分享了自己的一次测试：在 Chrome 扩展尚未支持图片之前，她曾对 Etsy 首页跑过 Pangram，首页上一批标为「手工制作」的商品里，十张图有八张是 AI 照片 [2520s–2640s]。另一个例子是最近的 Just Eat 事件：该公司用 AI 生成食物图片，「夹克土豆」被生成了一件印满土豆的羽绒服。Max 猜测那是一次「恶意服从」（malicious compliance）——某个对 AI 很不满的工程师干的；Olivia 说这确实给对方带来了大量报道，Max 接道「那也许它是成功的」[2520s–2640s]。当被问到是否期待现有平台通过 API 接入 Pangram 时，Max 的回答是：每个平台都应该接入，而且不只是因为 Pangram 能赚钱 [2520s–2640s]。

## 平台为什么没有动力认真检测

Max 给出的理由从 Reddit 说起：他在 Reddit 上看到的是 AI 生成的互动诱饵帖，评论区也像是 AI 生成的评论农场；而新账号的主页默认私密，恶意行为者更一定会把历史记录藏起来，于是你很难判断「这个人到底是不是真的」。他认为，bot 问题会演变成一场越来越大的流行病，而指望平台自己去妥善检测，非常困难 [2640s–2760s]。

Olivia 表示同意，并补上 TikTok 的例子：据她所知，TikTok 的算法会优先给新账号和第一条视频流量，好让创作者留在平台上——所以她见到的很多用 TikTok 做消费者获取的创始人，干脆雇一批创作者，几乎每条视频都开一个新账号，指望哪条能火 [2640s–2760s]。她自己运行 AI 网红时的经历也是如此：她做了大约 28 条视频，被平台标为 AI 的只有低个位数——考虑到 ByteDance 旗下有可以说是当今全球最好的视频模型（转写为「C dance」，疑似指 Seedance，无法核实），这有点不可思议，按理说他们完全有能力检测并标注 [2640s–2760s]。Max 指出，她用的模型并不是那一个；Olivia 回答说她混用了多种模型，如果只用那一个，平台的识别确实更好——但你会想，如果平台真想检测，不那么先进的模型也不是做不到，也许这一天会来；只是在某些情况下，平台自身的利益在于有更多的内容，不管它是怎么做的，于是就有了消费者自己用 Pangram 的那一幕 [2640s–2760s]。

## 激励错位、亚马逊评论和做不出来的美甲灵感图

Max 把上面的现象归结为激励没有对齐：平台被激励去做的，未必是把问题解决到最强程度，而主要是让别人别再来烦——「我们在处理了，别再烦我们」[2760s–2880s]。他举的例子是亚马逊评论：亚马逊可以说是有史以来假评论问题最严重的平台，因为背后的经济激励太大；所以即便投入了大量资源，AI 生成的评论仍会被顶到首页——它们看起来描述详尽、内容具体、显得可信，用户也会积极地与之互动，远胜过一句「我讨厌这个产品、产品很烂」[2760s–2880s]。

Olivia 提到另一个棘手的问题：AI 生成的商品图与实物之间的落差。Max 的回应简短：「Pangram 正好能帮上忙。」他还讲了一个相关现象：不少做美发、美甲、裙装设计这类审美服务的人告诉他，顾客拿着一张「灵感参考图」（转写作 "inspo pick"，疑似 inspo pic）上门，而那张图根本无法在物理上做出来，因为它是 AI 生成的；所以一旦有办法把这些图过滤掉，很多人会松一口气 [2760s–2880s]。他认为文化层面也会逐渐建立起某种免疫力——「AI 能做出来，不代表它就是可能的」[2760s–2880s]。

Olivia 说，真正让她害怕的是另一类用法：她看到有人向 AI 提问「如果我做了整容，怎样才能更好看或更帅」，在她看来这等于在造一台「脸部变形障碍 / 身体变形障碍机器」[2760s–2880s]。Max 的回应是，这相当于「face app on steroids」（转写原文如此，疑似指 FaceApp），而且根本不现实 [2760s–2880s]。

## X 上的 Pangram 机器人：先试再买，顺带传播

Olivia 提到，Max 本人在线上非常活跃，而 Pangram 的机器人在 X 上也获得了大量互动；问题在于，一旦放出这样的工具，任何人都可以拿它做任何事、再把结果发出来——他希望 Pangram 在公共话语中代表什么 [2760s–2880s] [2880s–3000s]？Max 直言自己热爱 Twitter/X，那是他最喜欢的网站，因为它足够真实，很多人在上面分享自己的真实经历；而对公司来说，Twitter 上的 Pangram 机器人是一个很好的入口：人们可以在决定是否使用之前先「试试水」，而且它会被自然地传播——你可能是通过别人在一条帖子里 @ 了 Pangram 才发现它的，然后想「要是读完那篇 AI slop 文章之前就看到就好了」[2880s–3000s]。

## 接下来：让每一条视频都被标明是不是 AI

Olivia 总结说，对 Pangram 来说这是重要的一年：公布了种子轮，又公布了 A 轮，团队也扩张了不少——但她知道这只是开始，下一步是什么 [2880s–3000s]？Max 的回答分三层。其一是新模态：公司刚刚发布了图像和视频检测，其中图像检测已经在 Chrome 扩展里主动运行，而他非常希望视频也能做到——「你看到的每一条视频，都需要被标明是否是 AI 生成的」[2880s–3000s]。其二是精度：还有语音、音乐等模态可以考虑，但他真正在想的是把图像和视频做到和文本同等的准确度 [2880s–3000s]。其三是文本本身的深化：继续提升在混合文本上的表现，真正理解「AI 辅助的程度」——因为他认为，随着未来越来越多的文本是人机混合的，这一点会越来越重要；而他仍然想知道的是，在一个可能由 AI 辅助的最终产出里，作者本人到底投入了多少 [2880s–3000s] [3000s–3044s]。

回到产品本身，Max 回忆，公司从年初的 Pangram 3 走到 7 月的 Pangram 4，是一次巨大的跃升；他预告，接下来还会有一些很有意思的大跃升 [3000s–3044s]。

## 行业机制与启发

**一、准确率的「最后一公里」决定检测品类能否成立**
信号：早期检测器「基本就是随机」，《独立宣言》曾被判为 AI [120s–240s]。原因：难案例持续失手，误报代价落在最在意质量的学校身上 [240s–360s]。得失：误报率压到万分之一者获得信任；停在 95% 的产品与仍抱怨 Turnitin 的学校失去耐心 [120s–360s]。二阶：检测从「裁决」退为「调查的第一步」，学校对话变成「你的写作过程是什么」[2040s–2160s]。观察指标：第三方基准更新频率（上一份已是一年前，公司为此开放最多 5000 美元 API 额度）[1920s–2160s]；长文误报率——《双城记》全书仅一段被判 AI [2160s–2280s]。启发：看到「准确率 X%」，先问误报率、样本长度与谁承担错误成本。

**二、更强的模型反而更好检测，因为可检测性来自后训练的审美**
信号：delve 等词频曾是人类的千倍，被压平后迁到短语「不只是 X，而是 Y」，再到句式——ChatGPT 爱短句、Claude 爱长段——最终只能聚合全文弱信号 [480s–720s]。原因：后训练以独特方式塑造模型偏好，模型既有正确性偏好，也有审美 [840s–960s]。得失：检测方受益；出色模型少而使用广，受众学会认出「Claude 做的幻灯片」[720s–840s]；模型方可选择在「像人」够用后把改进投向别处 [840s–960s]。二阶：人反过来被模型训练，开始说 load bearing [600s–720s]。观察指标：是否出现多家各有审美的模型；新口头禅被压平的周期。启发：别追单个词，看整体分布；检测是否失效取决于实验室的优化目标。

**三、按时间切分训练数据是一张会过期的创可贴**
信号：ChatGPT 之后的内容一律不用，但 2022 年末数据已混入早期 ChatGPT；2000 条精选样本里五六条怎么改都判 AI，追查发现评论者主页全是 AI [360s–600s]。原因：「人类」样本正被要检测的对象污染，语言也在变。得失：握有历史文本与筛选流程的检测公司获得数据优势；依赖近期网络文本做人类基线的研究者失去干净对照。二阶：五年后仍只用 2022 年前数据，对新文体的人类写法可能误报增多（推断）。观察指标：检测公司如何解决「2026 年的人类标签」；新平台内容上的误报率。启发：任何依赖人类基线的系统，先问基线采集于哪一年。

**四、slop 的要害不是 AI，而是成本转嫁**
信号：slop 成为带火药味的词，但它与 AI 内容并不一一对应 [1440s–1560s]。原因：AI 把生产成本压到近零，却把解读成本留给读者——15 页设计文档求审、五个要点扩成文章 [1440s–1680s]。得失：不读就发者得短期效率、失信任；用心有叙事的 AI 内容因「可检测」而受欢迎，联谊会女孩的观众是冲故事去的 [1080s–1440s]；年长女性的私信划出界线——没人喜欢被愚弄 [1320s–1440s]。二阶：署名与披露进入估值，付费订阅买的是作者观点 [1560s–1680s]；「知道」成了产品，增长最快的是浏览时逐条标注的 Chrome 扩展 [2520s–2640s]；制作与消费 AI 内容的乐趣不对称，全 AI 信息流无人做成 [2280s–2400s]。观察指标：平台是否原生标注；平台只求「别再来烦」，AI 评论仍顶上亚马逊首页 [2760s–2880s]；「人付费给人」的溢价 [1800s–2040s]。启发：判断标准从「用没用 AI」变成「是否把未经思考的半成品推给别人」；压缩无妨，扩写要自己读。

这对理解 AI 内容生态意味着什么：AI 检测被还原为分配问题——谁承担误报的成本，谁承担解读 slop 的成本，谁因「知道」而重新分配注意力与金钱。问题没有消失，只是推到更细处：从「这篇是不是 AI」到「多少是作者、多少是模型」[3000s–3044s]。平台有内容数量上的利益，标注大概率先出现在浏览器与第三方工具里。

我应如何观察：短期看第三方基准是否按期出现、Chrome 扩展的图片与视频标注准确度、原生标注会否被更多平台采纳。中期看反向信号：真人被误指为 AI 的案例是否增多 [2400s–2520s]，全 AI 信息流有无人找到情感价值主张。对写作者，最实用的标准是嘉宾那条：可以压缩，可以拿扩写当假设修正，但发出去前必须自己读过。

## 参考来源

- 节目：a16z，《Why ChatGPT and Claude Still Don't Write Like Humans》，https://www.youtube.com/watch?v=2q3hhDDmgpQ （2026-12-03 发布，时长 50 分 44 秒）
- 节目页称：
  - 主持人为 a16z 合伙人 Olivia Moore，嘉宾为 Pangram 联合创始人兼 CEO Max Spero；Pangram 是一家 AI 生成内容检测公司。
  - 随着 AI 生成的文字、图片、视频蔓延，问题从「AI 好不好」变成「我们知道自己正在看什么吗」；两人谈 AI 检测如何工作、更强的模型为何不一定更难检测、信号如何从「delve」这类明显的词演变为整篇的更隐蔽模式。
  - 其他话题：署名为何仍然重要、AI 内容何时变成「slop」、披露如何改变我们对从 Substack 到艺术的估值、Pangram 从文本向图像与视频检测的扩张。
  - 章节划分：0s 开场；48s 从自动驾驶到 AI 检测；108s 为何 95% 的准确率不够；217s Pangram 为何起初避开学校；369s 后 ChatGPT 互联网时代的训练数据；442s 从「delve」到「load bearing」：AI 特征如何演变；680s 你能认出 Claude 做的幻灯片；839s 更强的模型更难检测吗；952s AI 从 YC 申请里剥掉了什么；1155s AI 联谊会女孩实验；1440s 互联网 slop 清洁工：什么算 slop；1620s Substack 与未披露 AI 的问题；2052s 一个真正的误报长什么样；2280s 为什么没人想要全 AI 的信息流；2507s Chrome 扩展与 bot 问题；2940s Pangram 的下一步。
- 站内相关阅读：
  - [slop的定义是『把成本转嫁给接收方』：The AI Daily Brief 操作指南——如何去slop化你的AI](https://inkeast.github.io/MessageDaily/posts/2026-11-04-ai-daily-brief-deslopify-your-ai/)——另一档节目独立给出了与本期几乎相同的 slop 工作定义（成本落到接收方头上），并侧重机器一侧的成因与操作指南，可与本期「把成本外部化」的讨论对照。
  - [网络效应是个坏名字：经济学家 Andrey Fradkin 与 a16z 的 Martin Casado 把「防御性」拆回可测量的问题](https://inkeast.github.io/MessageDaily/posts/2026-12-02-a16z-casado-fradkin-defensibility-network-effects/)——同一频道几天前的访谈，谈平台与网络效应的防御性；本期关于平台为何缺乏动力检测 AI 内容的讨论，可以作为平台激励的一个具体切面并读。
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

| 原文 | 校正 | 依据 |
|---|---|---|
| Panagram（本分段 3 处） | Pangram | 公司名（节目页简介已核实） |
| Panorama（"that Panorama has today"） | Pangram | 上下文为公司名；全文另 2 处 Panorama 在其他分段，故 corr 用带上下文短语 |
| Panguram（"do you run Panguram on the content"） | Pangram | 公司名误拼，字符串本身独特 |
| Pangu（"five years from now, Pangu is still only training"） | Pangram | 公司名截断；Pangu 是 Panguram 的子串，corr 用带上下文短语 |
| A16Z（"We at A16Z are proud"） | a16z | 频道品牌写法（频道为 a16z） |
| turn it in（"tweets all the time about turn it in"） | Turnitin | 上下文推断：学校场景下的查重/AI 检测产品；主持人称高中时就有此问题。建议复核 |
| somewhat medi.（开场预告 "produce something that's somewhat medi."） | somewhat median. | 开场剪辑截断；正文 [960s–1080s] 处同一句为 "somewhat median" |
| m dash（"a big m dash user pre AI"） | em dash | 术语：破折号 |
| now being a homemaker | now being a hallmark | 上下文推断：破折号「成为 AI 文本的标志」，与前后文 hallmarks 呼应；标疑似，建议复核 |
| completely clod slop（[360s–480s] 主持人提问） | （保留原文） | 转写疑似 "Claude slop" 或 "complete slop"，无法核实，保留原文；正文仅作泛述 |
| Fruit Love Island | （保留原文） | 节目提到的 AI 内容案例，全文出现 3 次写法一致，无法核实具体名称，保留原文 |
| O two out of O eight | （保留原文） | 幻灯片页码「02 of 08」的读法；数字读法不做替换，正文写作 02 / 08 |
| little whispering ear | （保留原文） | 转写疑似玩笑（或指耳语/Whisper），无法核实，保留原文；正文未引用 |
| VIP set（"two thousand example VIP set"） | （保留原文） | 嘉宾对人工精选评测集的称呼，可能为原话，保留原文 |
| lauded models（"a variety of like lauded models"） | （保留原文） | 语义通顺（备受推崇的模型），无法核实是否有误，保留原文 |
| They are totally okay.（[1080s–1200s]） | （保留原文） | 转写疑似被截断/误听（或为 totally tight/condensed），无法核实，保留原文；正文未引用 |
| Nano Banana、Bradley、Alabama Sorority Rush、Whatnot | （不改） | Nano Banana 为真实产品名；Bradley 为主持人提及的 Pangram 联合创始人；其余按原文保留 |
| Panagram | Pangram | 嘉宾公司名，节目页已核实；本分段出现 12 次，错词串足够独特，写裸条目 |
| Panoram（"like Panoram is much more accurate" / "Panoram said was AI generated" / "according to Panoram"） | Pangram | 同上，漏掉一个音节；带上下文写整短语，避免与 Panorama 条目互相吞并 |
| Panorama three / Panorama four | Pangram three / Pangram four | 同上；片尾 "from Panorama three ... to Panorama four in July" 与前文 "Pangram three" 为同一产品代号 |
| Pan Graham | Pangram | 同上；"the Pan Graham final boss" 为口语玩笑，连读被拆成两词 |
| "del" | "delve" | 节目前半已讨论的 AI 高频词 delve，ASR 截断 |
| industry plan | industry plant | 固定说法「业内安插的假素人」，上下文 "used to be the term that people would throw, and now it's AI" |
| Chris Bass | 保留原文 | 转写疑似 Substack 的 Chris Best，无法核实，保留原文；正文标注转写疑似 |
| against clawed fishing | 保留原文 | 转写疑似文章标题识别错误，无法核实，保留原文 |
| Can of Soup | 保留原文 | 转写疑似应用名识别错误，无法核实，保留原文 |
| Fruit Love Island | 保留原文 | 转写疑似系列/节目名，无法核实，保留原文 |
| John Phil | 保留原文 | 转写疑似人名识别错误，无法核实，保留原文 |
| hands field AI influencers | 保留原文 | 转写疑似描述或名称识别错误，无法核实，保留原文 |
| C dance | 保留原文 | 转写疑似 ByteDance 视频模型 Seedance，无法核实，保留原文；正文以「疑似指 Seedance」标注 |
| inspo pick | 保留原文 | 转写疑似 inspo pic（灵感参考图），无法完全确定，保留原文 |
| face app | 保留原文 | 转写疑似 FaceApp，无法核实，保留原文 |
| the MCP | 保留原文，不写入正文 | 转写疑似噪声或口误（"we'll talk about the the MCP as our team"），无法核实 |
| GPT like four oh four point one | 正文写作 GPT-4o、GPT-4.1 | 英文数字词不做替换；按上下文理解为 4o 与 4.1 两个版本 |

## 转写原文（修正版）

[0s - 120s]

The difference between like 95% accuracy versus 99.99 is just so huge. Pangram, we actually got it there. We got it to one in ten thousand false positive rate. How do you think about where it's most necessary to detect AI? What gets lost in things like a YC application if you're using AI to write it? Founders need to be an outlier in one way or another. Whenever you use AI, you're just going to produce something that's somewhat median. And there's no real shortcut to thinking deeply about a problem. You have called yourself the internet slop janitor. What counts as slop to you? To me, slop is not one to one with AI generated content. I think it's this ease combined with like the low effort aspect of it that makes it slop. You announced a seed round, announced a Series A round, but I know it's just the beginning. What is next for the company? Um, I'm here today with Max, the co-founder and CEO of Pangram, which is an AI detection company. We at a16z are proud to have led Pangram Series A and to partner with you on this journey. Thanks for coming on the podcast. Yeah, thanks for having me. The first question that I wanted to ask is that before Pangram, you were working on another problem near and dear to my heart as a Waymo enthusiast, which is self-driving cars, though at a different company than Waymo. Yeah. Um, how did you end up starting an AI detection company? ChatGPT had come out, and I felt like this was like LLMs were really powerful and interesting technology. They were going to be impactful to society, and so my background was in machine learning, so training models. So I really wanted to work on a problem space where I could use my my experience training models to build something that could hopefully be net positive for this future AI forward world. And there were early attempts, I think, at AI detection that had pretty mixed results. I'm thinking about like the Declaration of Independence being labeled confidently as AI. To me, this is kind of like a.

【译】95% 准确率和 99.99% 之间的差别实在太大了。在 Pangram，我们真的做到了。我们把误报率降到了万分之一。——你觉得哪些地方最需要检测 AI？如果用 AI 来写 YC 申请书这类东西，会失去什么？——创始人必须在某个方面是个异常值（outlier）。只要你用 AI，你产出的东西多少会落在中位数附近。而深度思考一个问题，是没有真正捷径的。——你自称是互联网 slop（垃圾内容）清洁工。在你看来，什么算 slop？——对我来说，slop 和 AI 生成的内容并不是一一对应的。我觉得正是那种轻松感，加上它低投入的特点，让它成了 slop。——你们宣布了种子轮，又宣布了 A 轮，但我知道这只是个开始。公司接下来要做什么？——呃，今天和我在一起的是 Max（马克斯·斯佩罗），Pangram 的联合创始人兼 CEO。Pangram 是一家 AI 检测公司。我们 a16z 很自豪能领投 Pangram 的 A 轮，并在这段旅程中与你们合作。感谢你来上播客。——是的，谢谢邀请我。——我想问的第一个问题是，在 Pangram 之前，你在做另一个问题——作为 Waymo 的爱好者，这个问题让我格外上心，也就是自动驾驶汽车，只不过是在另一家公司，不是 Waymo。——是的。——呃，你最后是怎么创办一家 AI 检测公司的？——ChatGPT 已经问世，我觉得大语言模型（LLM）是非常强大、非常有趣的技术，它们将对社会产生重大影响。而我的背景是机器学习，也就是训练模型。所以我真的很想投身一个能用我训练模型的经验去构建某种东西的问题领域，并希望这东西对这个 AI 先行的未来世界是净正面的。当时已经有一些 AI 检测的早期尝试，效果相当参差。我想到的是《独立宣言》被自信地标记为 AI。对我来说，这有点像是一个

[120s - 240s]

Product in a category that only really works if the accuracy is like near perfect. Yeah. Just because the implications of like a false positive or a false negative are pretty serious. Um. How How did that maybe inform how you approached training the first model and measuring accuracy? Yeah. So when we were thinking about starting the company, we like there were obviously existing AI detectors. So we tried a bunch of them. It felt like it was basically random. Like it wasn't catching everything. And I think part of the problem is like you can build a like really simplistic AI detector that can catch the easy cases, but the harder cases it would just like consistently struggle. And so I think this created this image in a lot of people's minds that AI detection is actually just like impossible, or or at least that you know the existing ones that they tried didn't work. So it created, I think, actually a lot of distrust. Um. In terms of consumer sentiment, where people are like, "Well, why should I try another one when the last one I tried didn't work?" But we really just wanted to solve this problem really well. Yeah. Yeah. And I think the difference between like 95% accuracy versus 99.99 is just so huge. Whereas, like, I think Pangram, we actually got it there. We got it to one in ten thousand false positive rate, which means if Pangram says that something's AI, you could actually have a lot of confidence that it is largely is AI generated. Yeah. So and I think that was what really helped us break out on social media and Twitter. Yeah, totally. It feels like the first, like maybe most urgent use case here was education in schools, just because schools were getting kind of flooded and their entire value proposition was being challenged if all of the work that students were doing was AI generated. And so I feel like they were early buyers here, and they cared about quality, but a lot of maybe their.

【译】一个只有准确率接近完美才能真正成立的产品品类。——是的。因为误报或漏报带来的后果都相当严重。——呃，这在多大程度上影响了你们训练第一个模型和衡量准确率的方式？——是的。我们刚开始考虑创办这家公司的时候，市面上显然已经有现成的 AI 检测器了，所以我们试了一堆。感觉基本上就是随机，并不能抓住所有情况。我觉得部分问题在于：你可以造一个很简单的 AI 检测器，它能抓住那些容易的案例，但更难的案例它就一直很吃力。所以我觉得这在很多人心里造成了一种印象——AI 检测其实根本不可能，或者至少他们试过的那些现成产品不管用。所以我认为这实际上造成了很大的不信任。呃，在大众情绪层面，大家会想：「上一个我试的都不管用，我干嘛还要再试一个？」但我们真的只是想把这个问题好好解决。——对。——对。——我觉得 95% 准确率和 99.99% 之间的差别实在太大了。而在 Pangram，我觉得我们真的做到了。我们把误报率降到了万分之一，这意味着如果 Pangram 说某样东西是 AI，你真的可以非常有信心它大体上确实是 AI 生成的。——是的。——而且我觉得正是这一点真正帮我们在社交媒体和 Twitter 上脱颖而出。——是的，没错。感觉这里第一个、也许是最紧迫的用例就是学校教育，因为学校有点被淹没了，如果学生做的所有作业都是 AI 生成的，学校整套价值主张就受到了挑战。所以我觉得他们是早期的买家，他们在意质量，但很多也许是他们的

[240s - 360s]

Early purchases were did have problems. I I'm still seeing tweets all the time about Turnitin, which was an issue when I was in high school and and still is now. Um, did you think about education as the first market you wanted to fix this for, or were you thinking kind of more expansively? So we we were actually thinking a lot about um content moderation at the time. We had seen a lot of AI generated reviews on different review platforms, and we felt like this was going to be a really big problem. And also, our early models they didn't have the same accuracy that Pangram has today. So we were actually like really tried to shy away from education. We felt like we don't want to cause false positives in the classroom. Yeah. So we're not going to touch this space. And then we spent a while like that until we got our false positive rate down to this one in ten thousand number, where we were like, okay, actually, like educators can be confident in the results. And then I think that was when we started to move in and first saw some real success. Was there like a moment or a technical breakthrough where you and and your cofounder Bradley were like, okay, we can make this work, and we can do it better than anyone else is doing it? The first time that this happened was when we started building a more general AI detection model. So actually, our very first model was like only trained on college admissions essays. Oh wow! That we had like scraped from the internet, and then my my friend at Yelp was like, hey, you know, there's I'm seeing a lot of like AI generated reviews on Yelp. So then we took this model, we added reviews to our training set, and then we're like, okay, it's actually doing better on both essays and reviews. So so I think that was our first indication that this is a problem space where generalization helps. Yeah. So understanding the better understanding of the like broad distribution of how AI generates content helps every single use case. And so from there, that was the breakthrough where we're like, okay, we need.

【译】早期采购确实出了问题。我现在还一直看到关于 Turnitin 的推文，这在我上高中的时候就是个问题，现在依然是。呃，你当时有没有考虑把教育作为你们想解决这个问题的第一个市场，还是想得更宽一些？——我们当时其实考虑了很多内容审核。我们在不同的评论平台上看到了大量 AI 生成的评论，我们觉得这会是个非常大的问题。而且，我们的早期模型没有 Pangram 今天这样的准确率。所以我们当时真的尽量避开教育。我们觉得，我们不想在课堂上造成误报。——是的。——所以我们不碰这个领域。就这样过了一段时间，直到我们把误报率降到了万分之一这个数字，我们才觉得：好，实际上教育工作者可以对结果有信心了。然后我觉得那就是我们开始进入这个领域、并第一次看到一些真正成功的时刻。——有没有那么一个时刻或技术突破，让你和你的联合创始人 Bradley 觉得：好，我们能做成这件事，而且我们能做得比任何人都好？——第一次出现这种情况，是我们开始构建一个更通用的 AI 检测模型的时候。实际上，我们最早的模型只在大学入学申请文书上训练过。——哦，哇！——那些文书是我们从互联网上抓取的。然后我在 Yelp 的朋友说：嘿，你知道，我在 Yelp 上看到很多 AI 生成的评论。于是我们拿过这个模型，把评论加进训练集，然后发现：好，它在文书和评论上都表现得更好了。所以我觉得那是我们的第一个信号，说明这是一个泛化会有帮助的问题领域。——是的。——所以，更好地理解 AI 生成内容的广泛分布，对每一个用例都有帮助。从那以后，那就是突破点，我们觉得：好，我们需要

[360s - 480s]

To go train on every single type of text that there is on the internet, essentially, and and that I think that was really what got us to having a really good model. Yeah, I feel like this is a little bit of a recent shift, but it's probably been the case for at least the last year or two now, where like AI generated content has now outpacing human generated content on the internet. When you are training the models, and even now, probably especially now, when you're updating the models, like, do you run Pangram on the content or the writing first to make sure it's not AI before you put it in the training set, or how do you think about getting a good training set? Today, we're very careful about making sure our labels are really good in our training set, and so the the best way to do this is a temporal split. So we say anything after the release of ChatGPT is a no go, and so we found even like a late 2022 datasets they're already contaminated with like a little bit of like early ChatGPT. So, so we really have to be pretty strict about this, but at the same time, I think this creates a problem longer term. If, say, five years from now, Pangram is still only training on pre 2022 data, then like obviously language has shifted since then, and so this is an active area of research for us. How do we have really good labels on human content in 2026, where so much of the internet's AI generated? Yes, maybe let's start with like that first model. And you mentioned you started seeing like hints of contamination of ChatGPT. I feel like we all have a reasonably good sense of like if something is completely clod slop, we can probably eyeball it in some cases, but not always. Like, what? Maybe curious. What were the first few indicators that you really indexed off of to say AI not AI, and then how has that kind of changed over time? Oh man, when we first were we're building our initial models, we were so naive. We just assumed everything we grab on the internet is.

【译】去训练——本质上就是把互联网上现有的每一种文本都拿去训练，我觉得这正是让我们拥有一个非常棒的模型的原因。——是的。我觉得这是一个比较新的变化，但大概至少已经持续一两年了：AI 生成内容如今在互联网上已经超过了人类生成的内容。——你们训练模型的时候，甚至现在——可能尤其是现在——更新模型的时候，会先用 Pangram 跑一遍内容或文字、确认不是 AI 再放进训练集吗？还是说你们是怎么考虑获取一个好的训练集的？——今天，我们非常小心地确保训练集里的标签质量真的很好，而做到这一点的最佳方式就是按时间切分（temporal split）。我们规定 ChatGPT 发布之后的任何东西都不行。我们发现即使是 2022 年底的数据集，也已经受到了一点早期 ChatGPT 的污染。所以我们在这一点上必须相当严格。但与此同时，我觉得这也带来一个更长期的问题：假如五年后 Pangram 仍然只在 2022 年之前的数据上训练，那显然语言从那以后已经发生了变化，所以这是我们一个活跃的研究方向——在互联网这么多内容都是 AI 生成的 2026 年，我们怎么给人类内容打上真正好的标签？——是的。——也许我们从第一个模型说起吧。你提到你们开始看到 ChatGPT 污染的苗头。我觉得大家多少都能判断：如果某样东西完全是彻头彻尾的 slop（转写作 clod slop，疑似），我们在某些情况下大概用肉眼就能看出来，但并非总是如此。像——怎么说呢，我有点好奇。——最初几个你们真正用来判断「是不是 AI」的指标是什么？后来又随着时间怎么变化？——天哪，我们最初构建早期模型的时候，真是太天真了。我们只是假设从互联网上抓来的一切都是

[480s - 600s]

Going to be yeah human and so so we we created this like initial two thousand example VIP set so so this is to kind of common in machine learning is to like hand curate a like really strong data set and then we we ran evals and we're like you know like no matter how much we improve the model like there's these like five or six examples that it always says is AI and then I found the original review and then I go to the reviewer's profile and I go and like okay actually everything's AI here yeah this is like not um this is not a false positive it was actually an error in our data set and so yeah and then I think we realized we had to be really careful with yeah our curation from there I was like a big em dash user pre AI and so I have been a victim of that now being a hallmark I know I know I have to actually learn how to use commas now but were there other like phrases like what were the most interesting early indicators that you guys stumbled upon so I think the early AI models they really had over reliance on a few like phrases or words yeah like at the word level so it would overuse delve intricate tapestry landscape like like these kinds of words um where like that there were words that are used at a thousand times the prevalence of human text in AI text like like delve in and landscape so but what we saw over time is these features have gotten um kind of gets like stamped out and smoothed out yeah the researchers realize hey people find it really annoying that ChatGPT always says let's delve into this and so they work on training sets to reduce this back down to normal frequency but then what we started seeing is instead this phrase level yes patterns so like it's not just X it's Y I was gonna say that one yeah exactly.

【译】——呃，都是人类写的。于是我们创建了这个最初的两千条样本的 VIP 集（转写作 VIP，疑似验证集）。这在机器学习里挺常见的，就是手工精选出一个非常强的数据集，然后我们跑了评测，发现——你知道的——不管我们怎么改进模型，总有那么五六个例子它一直说是 AI。然后我去找了原始评论，点进评论者的主页，一看——好吧，这里所有东西其实都是 AI。——是的。——这不是——呃，这不是误报，而是我们数据集里的错误。于是我们意识到，从那以后必须在数据筛选上非常小心。——我在 AI 出现之前是个破折号（em dash）重度用户，所以如今它成了一个标志，我就成了受害者。——我知道，我知道。我现在得真正学会用逗号了。——还有别的说法吗？你们碰到的最有趣的早期指标是什么？——我觉得早期的 AI 模型真的过度依赖少数几个短语或单词。——是的，是在单词层面，它会过度使用 delve（深入探讨）、intricate tapestry（错综复杂的织锦）、landscape 这类词。有些词在 AI 文本里的使用频率是人类文本的一千倍，比如 delve 和 landscape。但我们随时间观察到的是，这些特征渐渐被消灭、被抹平了。——是的。——研究者意识到，人们很烦 ChatGPT 老是说「让我们深入探讨（delve）一下这个」，于是他们通过训练集把这类词的频率降回正常水平。但我们后来开始看到的是，取而代之的是短语层面的——对——模式，比如「不只是 X，而是 Y」。——我正要说这个。——对，没错。

[600s - 720s]

We're like there is no like X or Y that is overly used, but it's like this this broader pattern. Yes. Um, and I think as well, like ChatGPT really liked these like short staccato sentences when it's like writing fiction, um, and then Claude kind of just like writes in these like like rambling long like uh paragraphs, but but I think so so I felt like over time the the features have gotten kind of longer the the scale is larger. Yeah. Um. So I think today it's really hard to to say like there's like any individual yeah smoking gun for AI text and maybe we'll find one because yeah the the other like recent ones from Claude were like honestly and load bearing. Load bearing. Yeah. I actually heard someone say that in a meeting for the first time like two weeks ago, and I was like, "Whoa, whoa! This is either like a really advanced human, or I'm actually talking to an app." They've just got a little whispering ear. Yeah, yeah. Claude is now influencing us, training on us. But but yeah, I think what Pangram tends to look at now is like these really low level signals that um on on an individual basis it's not a smoking gun. Yeah. But if you aggregate these uh weak signals across an entire text, you could actually have a pretty strong prediction. Interesting. We'll get to the image and video stuff later, but I do still feel like with a lot of visual stuff, especially I'm thinking of like slide decks or websites, we are still in that early word era where it's pretty easy to eyeball. Like I'm thinking about like headline subhead that's weirdly above it in uh all caps and then like three boxes. Yeah, and then like the the slide numbering. Yeah. Exactly. O two out of O eight. Yeah, and I'm sure that'll evolve over time as well. But um, it's just it's also fascinating, like how many people are still willing to produce and publish this content that like.

【译】——我们是说，并没有哪个被过度使用的 X 或 Y，而是这种更宽泛的模式。——是的。呃，我觉得还有一点，ChatGPT 写小说的时候很喜欢那些短促的断句，而 Claude 就是用那种絮絮叨叨的长段落来写。所以我觉得随着时间推移，特征变得更长了，尺度更大了。——是的。呃，所以我认为今天真的很难说存在哪个单独的——是的——AI 文本的确凿证据（smoking gun）。也许我们还会找到一个，因为——是的——Claude 最近的其他标志词，比如 honestly 和 load bearing（承重的）。——Load bearing。——我大概两周前第一次在会议上听人这么说，我当时想：「哇，哇！这要么是一个非常先进的人类，要么我真的在跟一个 app 说话。」——他们只是耳朵边多了个小声音在悄悄提示。——是啊，是啊。Claude 现在在影响我们，在我们身上训练。——不过，是的，我觉得 Pangram 现在倾向看的是那些非常低层的信号，就单个信号而言，它并不构成确凿证据。——是的。但如果你把这些弱信号聚合到整篇文本上，其实就能得到一个相当强的预测。——有意思。——图像和视频的东西我们稍后再聊，但我确实仍然觉得，在很多视觉内容上——尤其是我想到幻灯片或网站——我们还处在那个「早期单词」的时代，用肉眼就能看出来。比如我想到那种大标题、小标题，小标题莫名其妙地放在上面、全大写，然后是三个方框。——对，还有幻灯片的编号。——对，没错。「02 / 08」。——是的，我相信这也会随着时间演变。但呃，同样很有意思的是，还有那么多人愿意生产并发布这些内容，而它们

[720s - 840s]

Has all of the hallmarks of something that's nearly a hundred percent AI. Well, it's it's really interesting because when this is an unreleased model, when like Anthropic is working on it, like it feels really amazing. Like, oh, this can create a beautiful slide deck. Yes. Unlike kind of anything you see normally, and then because these models, there's first of all so few of them that are great, and then also they're just so widely used that we very quickly adapt and then start noticing like this just looks like a Claude slide deck, or this looks like a ChatGPT website, which like I think, like I can look at two websites and tell you which one ChatGPT made and which one Claude made. Yeah. Because they're they're very distinctive and they're trained in a way that it is supposed to look beautiful, but I think has a lot of hallmarks. Yeah, it reminds me of the like proliferation of Nano Banana or GPT images, posters, you know, marketing assets, and I'm torn sometimes on those. I saw like a TikTok recently of a parent that was like wanting to protest their child's elementary school because the teacher was using AI for the like calendar of the year or something. And part of me is like, okay, like somewhat valid, but also like teachers have no time. And same with like small business owners. It's like in some cases, using AI a hundred percent is like a very very good option. Well, yeah, I mean, I think part of it is like the degree of input that you put into the AI model can is going to change how varied the output can be. So if I say like write me a sign for my burger restaurant and I give no other input, then it's going to be generic and it's going to look like slop. Yeah. But if I take even just like iPhone pictures of all of my menu items and then feed that in as well, then I might get something that's a lot better because it's personalized to my restaurant and it has something a little bit more special. Yes, we'll talk more about restaurant photos and AI later because that has been a recent topic of hot debate. Um, we've talked about.

【译】带着几乎百分之百是 AI 的所有特征。——嗯，这真的很有意思，因为当这还是个未发布的模型时——比如 Anthropic 还在打磨它的时候——感觉真的很惊艳：哦，它能做出一份漂亮的幻灯片。——是的。——跟你平时见到的几乎任何东西都不一样。然后，因为这些模型——首先出色的就那么几个，其次它们又被如此广泛地使用，以至于我们很快就适应了，然后开始注意到：这就是一份 Claude 风格的幻灯片，或者这是一个 ChatGPT 风格的网站。我觉得，我看着两个网站就能告诉你哪个是 ChatGPT 做的、哪个是 Claude 做的。——是的。——因为它们非常有辨识度，而且它们的训练方式是要显得好看，但我觉得也会留下很多特征。——是的。这让我想起 Nano Banana 或 GPT 图像生成（GPT images）的海报、营销物料之类的东西大量涌现，我有时对此很纠结。我最近刷到一条 TikTok，一位家长想抗议孩子的小学，因为老师用 AI 做了年度日历之类的东西。我一部分想法是：好吧，某种程度上说得有道理，但老师们也真的没时间啊。小企业主也一样。在某些情况下，百分之百用 AI 是个非常好的选择。——嗯，是的，我觉得部分原因在于，你给 AI 模型的输入程度会改变输出的多样性。所以如果我说「给我的汉堡店写个招牌」，别的什么都不给，那它就会很泛泛，看起来就像 slop。——是的。——但如果我哪怕只是用 iPhone 给所有菜品拍张照片，也一起喂进去，那我得到的东西可能就好得多，因为它是针对我的餐厅个性化的，有了那么一点更特别的东西。——是的。餐厅照片和 AI 的话题我们稍后再多聊聊，因为这是最近热议的话题。呃，我们聊过

[840s - 960s]

This as we were kind of spending time together early in the company, but like there's one version of Pangram where as the models improve and we can talk about like what improve means, but let's say as labs train new models, it gets harder to detect what's AI writing or AI image or AI video versus not. Or maybe there's a version of this where the models improving is not the same as the models being less detectable. What have you guys seen there so far? How do you think about that? So I found definitely in text the models are improving in capabilities, but not in a way that makes them less distinctive. They're getting more distinctive as RL and post training kind of shapes their preferences in a like very distinctive way where they prefer correctness, but they also prefer like their own aesthetic preference. Like for example, the the slide decks and the websites where you know rather than build something generic that like AI models they have a specific preference, and so I think similar in in writing where like even though they're they're very very smart and they can imitate styles well, they still have enough preferences that they're very detectable. Yeah, yeah, it's interesting. I I feel like there's a lot of conversation right now about you know you don't need a frontier model necessarily for every task. It's like I could see the labs or some of the labs deciding that like okay, this writing is good enough in terms of humanness, and then you know focusing on other ways to improve the models that that don't necessarily make it less detectable. Exactly. Yeah. Yeah. And I mean, I can see a world where we have like a variety of like lauded models that have different like design aesthetics, yeah, and and writing aesthetics in a way that you know hopefully we're going to get more diverse AI outputs. Yeah, that would be awesome. You had shared a post about founders using AI on YC applications, which you didn't write.

【译】这个——在我们公司早期一起相处的时候聊过——但 Pangram 会有一种版本的走向：随着模型改进（「改进」是什么意思我们可以再讨论），比如说随着各家实验室训练新模型，要检测出什么是 AI 写作、AI 图像或 AI 视频、什么不是，会变得更难。也可能还有一种版本：模型变得更强，并不等于模型变得更难检测。到目前为止你们看到了什么？你是怎么考虑这个问题的？——我发现，在文本上，模型的能力肯定在提升，但并不是以一种让它们更没辨识度的方式。它们反而更有辨识度了，因为强化学习（RL）和后训练以一种非常独特的方式塑造了它们的偏好——它们偏好正确性，但它们也有自己的审美偏好。比如幻灯片和网站，AI 模型不是做出某种泛泛的东西，而是有特定的偏好。所以我觉得写作上也类似：尽管它们非常非常聪明，也很擅长模仿风格，它们仍然有足够多的偏好，因此非常容易被检测出来。——是啊，是啊，很有意思。我觉得现在有很多讨论说，并不是每个任务都一定需要前沿模型。我能想象各家实验室——或者其中一些——决定：好，这个文字在「像人」方面已经够好了，然后专注于其他改进模型的方式，那些方式不一定会让它更难被检测。——没错。——是的。——我是说，我能想象这样一个世界：我们有各种备受赞誉的模型，它们有着不同的设计审美和写作审美，这样希望我们能看到更多样的 AI 输出。——是的，那就太棒了。你分享过一篇关于创始人在 YC 申请书里用 AI 的帖子，那篇帖子不是你写的。

[960s - 1080s]

But someone else had kind of called it out, and I think the concern was that their own voice would get lost, and and maybe that's to call back to you know college admissions essays. I've seen a lot of, you know, fear or worry about students outsourcing their thinking or their work on something like that to AI. Um, how do you think about like where it's most necessary to detect AI? What gets lost in things like a YC application if you're using AI to write it? Well, especially in something like a YC application, like founders need to be an outlier in one way or another. Yeah. And whenever you use AI, you're just not going to produce like outlier results, especially for like writing or like describing your own thinking. You're just going to produce something that's somewhat median that sounds like the other applications, even if it is like good by some like pre AI quality standards. It doesn't stand out in the same way, and so this is this post spent a long time on talking about this, where like it's really like not so important to be like perfectly polished, and it's really more important to let your personality shine through. And so I think this is obviously incredibly important for applications. Yeah. But also, it's just important for like personal communication and like life in general. Like I, you know, I write emails to friends and family and colleagues, and I never let AI write for me because I think it's just like a very personal thing. Yeah. And my personality shines through in how I write, even if Claude could polish it and make it better by some like objective quality standard. That's not what I want. I want my goal of communication is to connect with the other person. Yeah, that makes sense. It makes me think about like you know going back to when I was in elementary school and learning how to like read and write and everything. The process of like physically writing does I think develop your thinking quite a bit and your style. Oh, absolutely. Yeah, and and I think that's the other thing with this, the whole like you know applications and writing, even writing like.

【译】而是别人指出了这件事，我觉得担忧在于创业者自己的声音会丢失——也许这可以回溯到大学申请文书那个话题。我看到很多恐惧或担忧，怕学生把自己的思考或功课外包给 AI 之类的工具。呃，你怎么看哪些地方最需要检测 AI？如果用 AI 来写 YC 申请书这类东西，会失去什么？——嗯，尤其是在 YC 申请书这种东西上，创始人必须在某个方面是个异常值（outlier）。——是的。而只要你用 AI，你就产不出异常值水平的结果，尤其是在写作或描述你自己的思考方面。你产出的东西只会多少落在中位数附近，听起来和其他申请书一样，哪怕按某种 AI 出现之前的质量标准来说它算不错。它没法同样脱颖而出。所以——那篇帖子花了很长篇幅谈这一点：追求完美打磨其实没那么重要，更重要的是让你的个性闪耀出来。所以我觉得这显然对申请来说极其重要。——是的。但它对人际沟通、对整个生活也同样重要。像我，会给朋友、家人和同事写邮件，我从不让 AI 替我写，因为我觉得这是非常私人的事情。——是的。我写作时我的个性会透出来，哪怕 Claude 能按某种客观质量标准把它打磨得更好。那不是我想要的。我沟通的目标是和对方建立连接。——是的，有道理。这让我想起我上小学的时候，学读书写字之类的东西。亲身书写的过程，我觉得确实在很大程度上锻炼了你的思维和你的风格。——哦，绝对是的。——是的，我觉得这是这件事的另一面——整个申请和写作这件事，哪怕是写

[1080s - 1200s]

Design docs. It's like the process of writing is the process of thinking. Yeah. And the more you write, the more you refine, and the more you think through it. And AI can save you a lot of time, but like, of course, you're spending less time thinking about it if you're spending less time in general. So there's no there's no real shortcut to thinking deeply about a problem. Yes, I have. I agree. I've always thought that kind of like very clear writing is often simple because it's usually downstream of very clear thinking. And I found often if I try to kind of one shot, you know, anything more complicated than a brief email with ChatGPT or Claude, there will be things in there that sound good or read fine on the first read, and then you kind of think about it, and you might even ask the model like, "What does this actually mean?" And they'll be like, "Oh yeah, sorry, doesn't really mean anything. Like let's let's redo that." If you ever ask AI to write an essay in the style of Paul Graham, who's famously a very clear and concise writer, the difference is so stark. Yeah. Where the AI output is still full of fluff, it still has things that clearly have not really been condensed down to the most concise version of of what it could say. Whereas Paul Graham, it you really can't condense his essays any. Yes. They are totally okay. Maybe on the opposite end of the spectrum, I have to confess, I ran an experiment. You know about this, where I made a completely AI sorority girl on TikTok. So like video generated, audio generated, doing dances, and people, you know, actually got really into it. I think part of it is because it was detectable, and I played into the joke a little bit. But they were like there for the story, not necessarily for the fact that they thought this girl was a human. Do you see cases where people are like happier consuming AI generated content, or where do you think like the line is in terms of disclosure? I mean, it's very clear that there is a subset of the population that either doesn't care, that eat it up. Yeah. Like there's.

【译】设计文档（design doc）。写作的过程其实就是在思考的过程。是啊。写得越多，打磨得越多，就想得越透。AI 确实能帮你省很多时间，但当然，如果你总体上花的时间更少，那花在思考上的时间自然也就更少。所以，深入思考一个问题，没有没有真正的捷径。是的，有过。我同意。我一直觉得，非常清晰的写作往往很简单，因为它通常是清晰思考的下游产物。而且我经常发现，如果我用 ChatGPT 或 Claude 想一次性生成（one-shot）比一封简短邮件更复杂的东西，里面总会有一些初读起来很顺、听起来不错的内容，然后你稍微一琢磨，甚至去问模型「这到底什么意思？」，它会回答：「哦对，抱歉，其实没什么意思，我们我们重写一下吧。」如果你让 AI 用保罗·格雷厄姆（Paul Graham）的风格写一篇文章——他是出了名的清晰简洁的写作者——差距会非常刺眼。是啊。AI 的输出依然满是水分，里面明显还有些东西没有被压缩成它能表达的最精炼版本。而保罗·格雷厄姆的文章，你真的一个字都没法再压缩。是的，完全如此。也许在光谱的另一端，我得坦白，我做过一个实验。你是知道这个的，我在 TikTok 上做了一个完全由 AI 生成的联谊会女孩（AI sorority girl）。视频是生成的，音频是生成的，跳舞，然后大家真的非常入迷。我觉得部分原因是它是能被检测出来的，而我也稍微顺着这个玩笑演了演。但他们是为了故事而来的，不一定是因为他们以为这个女孩是真人。你有没有见过人们消费 AI 生成内容反而更开心的案例？或者说你觉得在「披露」这件事上，界线应该划在哪？——嗯，很明显有一群人要么根本不在乎，要么吃得津津有味。是啊。比如说有——

[1200s - 1320s]

Fruit Love Island. Um, there's these like AI micro drama shorts apps that are making billions, blowing up, blowing up, huge market, insane. Yeah, and so clearly there's a ton of demand for this, and something that AI video enables is just you can throw a bunch of shit at the wall. Yes, and you you don't need to be too tied to like you know producing a great script or or production because you know whatever blows up blows up. So you let the algorithm kind of take over, and so I think this I understand why it works from an algorithmic perspective. Yeah, I personally like there's something that doesn't appeal to me about it. Yeah, because I feel like there's so much great media in the world that like I already don't have time to like watch award winning shows. Yes, and movies. So like I'm not sure why I would spend my time watching something that is kind of didn't have much care put into it. Yes, but I mean something interesting about like your uh your influencer experiment was that you did put a lot of care into it. You spent a lot of time on this. This wasn't just like a a slop. Too much time, many might say. Yeah, so like, how were you producing the script? Like, you were consuming a lot of. So this was like some of my learning was it was about Alabama Sorority Rush, which I won't rehash at length for for the full audience, but um I had been watching that real content for like five years for again too many hours in every beginning of August, and so I had like I went in with a sense of like this is the kind of narrative I want to shape. This is how I want my character to look. This is how she's different from the other girls, similar from the other girls. These are like the in jokes of Alabama Rush that I'm going to include in my scripts. This is like the thing that the story is going to lead up to this final kind of like cinematic reveal. Um, it made me, it did make me think that I that like AI content that is created with real care and thought and effort, where the viewer is watching it like for the entertainment.

【译】《Fruit Love Island》（转写作 Fruit Love Island，疑似）。嗯，还有一些 AI 微短剧应用，正在赚几十亿，爆火，爆火，市场巨大，疯狂。是啊，所以显然这里面有大量需求，而 AI 视频带来的一点就是：你可以把一堆乱七八糟的东西往墙上扔，看哪个粘得住。是的，你不需要太执着于打磨一个出色的剧本或者制作水准，因为火的自然会火。所以你让算法接管一切，从算法的角度我理解它为什么奏效。是啊，但我个人对它就是提不起兴趣。是啊，因为我觉得世界上有那么多优秀的媒体内容，我连获奖剧集都已经没时间看了。是的，还有电影。所以我不太确定为什么要花时间看那种没怎么用心的东西。是的，不过关于你的网红实验，有意思的一点是你确实在里面投入了很多心思。你在这上面花了很多时间。这可不是随便什么 slop（垃圾内容）。花了太多时间，很多人可能会这么说。是啊，那么，剧本是怎么做出来的？你是消费了大量——这个，我学到的一部分东西是，它围绕的是阿拉巴马联谊会招募（Alabama Sorority Rush），这我就不向全体观众详细复述了，但我看那些真实内容已经看了五年，每年八月初都会看太多个小时，所以我进去的时候心里是有数的：这是我想塑造的那种叙事，这是我希望我的角色长成的样子，她和其他女孩有哪些不同、有哪些相似，这些是我要写进剧本里的阿拉巴马 Rush 的圈内梗，这是故事最终要通向的那场电影感的揭晓。嗯，这让我，这确实让我觉得，那种用真正的心思、思考和努力创作出来的 AI 内容——观众看它是为了娱乐……

[1320s - 1440s]

Or for the event, I think is very different than like content that people are watching, feeling like they're connecting to another real human. Yeah. And that was a side of it that, like, I would sometimes have, um, you know, older women who weren't as good as at immediately detecting message me and be like, "Don't give up, sweetie. Like, you're you're doing so great." And I would like had like pangs every time. I was feeling so guilty, but I would feel great when like I was kind of nodding to the fact that she was AI and people were enjoying it. Kind of like an in joke. Yeah, and so I think there is a real line of like, just no one likes to be tricked, and no one likes to feel like they're connecting with a human and then learn that they aren't. And so I think that's kind of a, I don't know, for me that's an interesting boundary that I think about when I'm making AI content. Yeah, I do think kind of regardless of the value you place on AI content, there's also a lot of value in knowing what's AI generated and what's not. Yes. And and like I think there's also this also just speaks to the power of like a narrative and like craft kind of in any media, yes, regardless of the medium itself. Yes, totally. It makes me think too about like you know live shopping is another consumer trend that's blown up a ton. Oh yeah. Like if you go to well whatnot obviously was a really kind of early leader here in the U.S. But if you go to eBay's homepage now, which I did recently, it is not static images anymore. It's like six live shows, like at the very top. I haven't been on eBay in a long time. Yeah, I guess. Yeah, no, I hadn't either. Um, and I think that the learning there is like people like to consume things from other people where they're experiencing them, like talking about what they like or don't like about the product and like selling its attributes. There's like a human connection element to almost everything in like entertainment and commerce that I think people are leaning into even more in a world that has more generative content. So, well, how long until somebody makes like AI generated live shopping? I heard a pitch about that. There, it's it's coming. It's coming, and I will watch those too. They'll be entertaining in their own ways. Okay.

【译】……或者为了那个事件，我觉得这和那种人们看着、觉得自己在与另一个真人建立连接的内容，是非常不同的。是啊。而这也有另一面，有时候会有一些不那么擅长立刻识别出来的年长女性给我发私信，说：「别放弃，亲爱的，你你做得真的很棒。」每次我都会有种刺痛感，愧疚得不行；但当大家在某种程度上心领神会地知道她是 AI、并且乐在其中时，我又会感觉很好。有点像一个圈内梗。是啊，所以我认为这里确实存在一条真实的界线：没有人喜欢被欺骗，没有人喜欢以为自己正在与一个人建立连接、然后发现对方不是。所以这是，怎么说呢，对我来说这是一条很有意思的边界，是我做 AI 内容时会去思考的东西。是啊，我确实认为，不管你给 AI 内容赋予多少价值，知道哪些是 AI 生成的、哪些不是，本身也有很多价值。是的。而且我觉得这也说明了叙事和手艺在任何媒介中的力量，是的，不管媒介本身是什么。是的，完全同意。这也让我想到，直播购物（live shopping）是另一个爆火的消费趋势。哦是啊。比如你去看——Whatnot 显然是美国这边很早的领跑者。但如果你现在打开 eBay 的首页——我最近就看了一次——它不再是静态图片了。最顶上就是六场直播。我很久没上过 eBay 了。是啊，我猜也是。对，我也很久没去了。嗯，我觉得这里学到的是，人们喜欢从他人那里、在他们亲身体验的过程中消费东西——比如聊他们喜欢或不喜欢产品的哪些地方，推销它的卖点。在娱乐和商业的几乎每一个环节里，都有一种人与人连接的成分，而在生成式内容越来越多的世界里，我认为人们会更加倾向于这种连接。那么，还要多久才会有人做 AI 生成的直播购物？我就听过一个这样的路演。来了，快来了。快来了，而且我也会看那些。它们会以各自的方式很有娱乐性。好。

[1440s - 1560s]

So you have called yourself the internet slop janitor, which is an amazing title and distinction to hold. What counts as slop to you, and why do you think that the word slop has become so kind of culturally charged? Yeah, so I mean, to me, slop is not one to one with AI generated content. There's so much AI content that like has value in different ways, but part of the problem with AI is because it's such a powerful tool, it enables people to kind of externalize their costs onto others. Yes, it can. You know, I can just create a 15 page design doc and then send it to my colleagues and be like, "Hey, can you please review this?" And if I didn't put a ton of care into it, then I'm, yeah, I'm externalizing my costs onto my colleagues. Yes, and so I think this is where the term slop and kind of the ire comes from is when people are kind of just polluting the commons with something AI generated because it's so easy to produce. And so it's, I think, it's this ease combined with like the low effort aspect of it that makes it slop. Yeah, the externalizing is a really good way to put it. I think I was telling you about there was a founder I work with who would kind of like somehow rebuild Slack, but it would try to detect AI and then like summarize it for him instead because he was busy and he was like, everyone is just like, you know, posting slop or having Claude write, you know, their updates, and it really is like you're putting more effort on someone else to decode and understand something that you make with AI if you make it in a way where there's no clarity of thought. Yeah, yeah. One of my pet peeves is when people use AI to expand their thoughts. So if I'm producing like five bullet points that I put into Claude and say, "Write me an essay about this," then that's like an expansive prompt where it's honestly just going to be a lot of filler. Like, like nobody really cares what Claude thinks about your five bullet points. People want to know what you think. That's why they're reading you. Whereas if I.

【译】那么，你曾称自己为「互联网 slop 清洁工」，这是一个非常了不起、值得一提的头衔和荣誉。在你看来什么算 slop？你觉得为什么 slop 这个词在文化上变得如此有火药味？——是啊，我是说，对我来说，slop 和 AI 生成内容并不是一一对应的。有太多 AI 内容在各种意义上是有价值的，但 AI 的问题之一在于，正因为它是如此强大的工具，它让人们得以把自己的成本转嫁到别人身上。是的，确实可以。你知道，我可以直接生成一份 15 页的设计文档，然后发给同事说：「嘿，能帮我审一下这个吗？」如果我没在里面投入多少心思，那我就，是的，我就是在把我的成本转嫁给同事。是的，所以我认为这就是 slop 这个词以及那种怒火的来源：人们用 AI 生成的东西去污染公共空间，就因为它太容易生产了。所以我认为，正是这种「容易」加上「低投入」的属性，让它成了 slop。是啊，「转嫁成本」这个说法非常好。我好像跟你提过，有一位和我合作的创始人，他会用某种方式把 Slack 重新搭一遍，让它尝试检测 AI 内容，然后把那些内容替他摘要出来，因为他很忙，而且他觉得大家都在发 slop，或者让 Claude 替他们写进展更新。这真的就是在把更多的负担压到别人身上，让他们去解码和理解你用 AI 做出来的东西——如果你做的方式里根本没有清晰的思考。是啊，是啊。我最烦的事情之一，是人们用 AI 来「扩充」自己的想法。比如我列了五个要点，丢进 Claude 里说「围绕这个给我写一篇文章」，那这就是一个扩充式的提示词，老实说产出只会是大量填充物。就像，没人在乎 Claude 对你那五个要点有什么看法。大家想知道的是你怎么想。这才是他们读你的原因。而如果我把方式换一下……

[1560s - 1680s]

Was doing this differently, where I maybe I wrote 15 pages, and I'm like, I really need to get this into a one pager. I think AI is actually very good at doing these summarization tasks and doing it in a way where the output doesn't feel like slop. Yeah, that's interesting. It's like long form to short form versus short form to long form. I think there's a big difference. I've had the same where I've tried to, if I want to write anything longer than a page or so with AI, I have to be extremely detailed and prescriptive in the prompt. And honestly, a lot of the time, I still find myself, if it's something important, going back and rewriting a lot of it because it can't follow like every hop I was going to take in my thinking or every example that was somewhere in the back of my brain that I wanted to put in. Yeah, and I still do sometimes see value here, where like, oh, AI will make an assumption, and then you can see that and be like, oh, that's not the assumption I would have made, and then you know you can go and correct that. But yeah, I think the issue is like with these like expansive prompts where the person doesn't even read it, and then they're just sending it out. Totally. Okay. On, I want to talk about Substack. So, because you guys have a partnership with Substack, which is very cool, which kind of natively labels content. If I'm paying for someone's Substack, I probably want that person's point of view, which you could have differing beliefs of like, is that just their original idea? Is that them executing all the way from zero to one the full piece? What are you learning through the work with Substack on how writers are using AI, what readers care about when it comes to authorship? So, I mean, I think Chris Bass had a really good post about it. It was against clawed fishing, where basically, like, he there's certainly AI or Substack columns that are assisted or generated by AI that provide value to people. But the thing that he found really frustrating was when somebody was pretending that these words were their own and these experiences were their own, when it was really just something AI generated.

【译】……比如我写了 15 页，然后想「我真的需要把这个压缩成一页纸」。我觉得 AI 其实非常擅长这类摘要任务，而且做出来的东西不会让人觉得是 slop。是啊，有意思。这就像长变短和短变长的区别，我觉得差异很大。我也有同样的体会：如果我想用 AI 写任何超过一页左右的东西，我就必须在提示词里写得极其详细、极其规定死。而且老实说，很多时候，如果是重要的东西，我事后还是会回头把大部分重写一遍，因为它跟不上我思考中要走的每一跳，也抓不到那些藏在我脑子某个角落、我想放进去的每一个例子。是啊，不过我有时确实还是在这里面看到价值，比如 AI 会做一个假设，你能看到它，然后说「哦，这不是我会做的假设」，这样你就可以去纠正它。但是啊，我觉得问题出在那类扩充式的提示词上——人甚至都不读一遍，就直接发出去了。完全同意。好。接下来，我想聊聊 Substack。因为你们和 Substack 有合作，这很酷，而且是那种原生地给内容打标的合作。如果我付费订阅某个人的 Substack，我大概率是想要那个人的观点，而在这一点上人们可以有不同的看法，比如：这只是他的原创想法吗？还是说他从头到尾、从零到一亲自完成了整篇文章？通过与 Substack 的合作，你们在写作者如何使用 AI、读者在「作者是谁」这件事上在意什么方面，学到了什么？——所以，我是说，我觉得 Chris Bass（转写作 Chris Bass，疑似）关于这个写过一篇很好的文章，叫 against clawed fishing（转写作 clawed fishing，疑似），基本上，他是说，当然有一些 AI 辅助或 AI 生成的 Substack 专栏确实给人提供了价值。但让他觉得非常恼火的是，有人假装这些文字是他们自己的、这些经历是他们自己的，而实际上那只是 AI 生成的东西。

[1680s - 1800s]

And so I think this is really where the value of Pangram comes in, is by helping people understand and like make their own value judgments without getting tricked. Yeah, because AI is you know constantly changing and getting better. A lot of us like don't have a great internal detector for what is AI generated. Maybe you and I do because we work so much, yeah, with the LLMs. But like your average, like like my mom, like she has no idea if what she's reading is AI generated or not. Um, and so I think it's just really valuable to like um, yeah, help help people understand where the content they're reading comes from, yeah, and then direct their dollars and their attention appropriately. Yeah, this gets back to the externalities, but like one way of thinking about it is understanding how much of the content is AI can, in many cases, not all cases, help you as the consumer of the content decide how much time you want to spend on it. Like the same thing, like do I want to wade through this? Does this represent like this person's actual thought and work, and I need to understand or was it kind of one shotted? Yeah, and sometimes when I'm reading AI content, which I do, I don't just skip all AI content. Yeah, but if I know that it's AI generated, I'm going to read it with a different perspective. I'm going to be you know making sure that like I'm double checking things and trying to understand like which perspectives are from the the original person who created this and not the AI model. Yeah, totally. This is a little bit of maybe an extreme view, but we'll talk about the the MCP as our team has been thinking about kind of using Pangram even more in our day to day work. Um, there are cases where maybe no AI usage is bad because there are some you know sets of tasks that maybe eventually it makes sense to not have humans fully do. And so I think it's interesting that, or it will be an interesting kind of balance to continue when you think about.

【译】所以我认为这正是 Pangram 的价值所在：帮助人们理解，并做出自己的价值判断，而不是被忽悠。是啊，因为 AI 你知道在不断变化、不断变好。我们很多人对什么是 AI 生成的并没有一个很好的内在检测器。也许你和我有，因为我们和大语言模型打交道太多了，是啊。但对普通人，比如说我妈妈，她根本不知道自己读到的东西是不是 AI 生成的。嗯，所以我觉得，帮助人们理解他们读到的内容来自哪里，然后把金钱和注意力恰当地导向该去的地方，这真的很有价值。是啊，这又回到了外部性的问题，可以这样想：弄清楚内容里有多少是 AI，在很多情况下——不是所有情况——能帮到你作为内容的消费者，决定要在这上面花多少时间。同样的事，比如「我要不要费劲啃完这个？」这代表的是这个人真实的思考和工作、是我需要去理解的，还是说它基本上是一次性生成（one-shot）出来的？是啊，有时候我自己读 AI 内容时——我确实会读，我不会把所有 AI 内容一律跳过。是啊。但如果我知道它是 AI 生成的，我会用不同的视角去读。我会确保自己在核对各项内容，并试着分辨哪些观点来自创作它的那个原创者、而不是来自 AI 模型。是啊，完全同意。这个观点也许有点极端，不过我们后面会聊到 MCP，因为我们团队一直在考虑在日常工作中更多地使用 Pangram。嗯，在某些情况下，也许完全不用 AI 反而是坏事，因为有些任务，最终也许确实不该再完全由人类来做。所以我觉得有意思的是——或者说未来会是一个有意思的平衡——当你想到……

[1800s - 1920s]

Pangram, I don't think, is saying that 100% AI is bad, 100% human is good, but it's kind of like a spectrum. Yeah, and and it's really, and there's always value in knowing. Yes, I'm kind of expecting to see this sort of like shift, especially in like, uh, in the world and the general job markets where like you know more white collar work gets automated and kind of like maybe service work becomes a bigger part of our economy, at least the part that humans are operating within. But I think similarly, like there's a lot of times where people are paying for something because they're they're paying for the human, not the actual output. So sometimes we see this with like, like art commissions. Yes, like like you can have AI, you know, generate. Yes. Like a great commission for for pennies, but people still commission artists because they they find value in supporting the arts and supporting their friends. Yes. Um, I think same thing for like, uh, for maybe like knowledge work. You know, if I'm, you know, working with maybe a consultant and they're going to like produce a report for me, I probably want to know like, is this just like one shot it or or like or did you actually put a lot of time into like like how much how much did we actually get from from these consultants? Yeah, totally. It makes me think about how, at least in my experience, like if I buy something at like a farmer's market or craft fair and I like meet the person who made it and like they tell me about the process, I just attach value differently, maybe to that. Um, I talked about this in the blog post about my AI influencer, but it's like I would be super happy to buy like a Picasso reprint or something, knowing that it was a reprint. I would be super mad to get a Picasso reprint if I thought I was buying the original. And so I think it's to your point of like just knowing both things can be valuable and valuable in different ways. But like knowing and like the story.

【译】……Pangram，我不认为它在说「100% AI 就是坏的，100% 人类就是好的」，而更像是一个光谱。是啊，而且真的，知道真相永远是有价值的。是的，我有点期待看到这样一种转变，尤其是在整个世界和整体就业市场里，更多白领工作被自动化，而也许服务业工作会变成我们经济中更大的一块——至少在人类还参与运作的那部分里。但我同样觉得，有很多时候人们为某样东西付钱，是在为「人」付钱，而不是为实际的产出付钱。有时候我们会在艺术委托创作上看到这一点。是的，比如你可以让 AI 生成。是的。用几美分就生成一幅出色的委托作品，但人们依然会委托艺术家，因为他们在支持艺术、支持自己的朋友这件事上找到了价值。是的。嗯，我觉得知识工作可能也是一回事。你知道，如果我和一位顾问合作，他们要给我出一份报告，我大概会想知道：这是一次性生成出来的，还是你真的花了很多时间——这些顾问到底给我们带来了多少东西？是啊，完全同意。这让我想到，至少在我的体验里，如果我在农夫市集或手工艺市集上买了什么东西，见到了制作它的人，听他们讲了制作过程，我对它的价值感受就会不一样。嗯，我在关于 AI 网红那篇博客里也提过，我会非常乐意买一幅毕加索（Picasso）的复制品——只要我知道它是复制品。但如果我以为自己买的是原作、结果拿到的是复制品，我会非常恼火。所以我觉得这正好呼应了你说的：知道真相，两样东西都可以有价值，只是以不同的方式。但关键在于知道，还有背后的故事……

[1920s - 2040s]

The narrative behind it is as important as the final output. Yeah, definitely. Okay, so recently you guys put out a call for researchers to test Pangram on newer models in writing that might mix human and AI work. What are you most interested in, kind of learning that you don't know yet, or that the existing benchmarks don't tell you? So we've always been really transparent in our research. Yeah. We publish a ton of benchmarks by ourselves, and we have benchmarks both on mixed text, on the the binary problem, and also just like false positive rates on scales of millions of documents. Yeah. But what we don't have is really great, like third party benchmarks that are recent. Problem is, like things are always changing. So our last one was like a year ago, and back then we were on Pangram three. Yeah. And uh, like the the latest models were like GPT like four oh four point one. Like like we we were not like like the world has changed a lot in twelve months. Certainly since four oh, yeah. Yeah. So so obviously, like you look at these third party benchmarks, and they're like not representative of the way people use AI today. And so what I really want to see is more difficult benchmarks that can help differentiate between like Pangram and there's other AI detectors out there with like varying degrees of accuracy. But also, I think it's valuable to enable researchers to help uncover flaws and like yeah, blind spots that that we might have missed. And so we have this research collaboration program where any academic researcher can come in and request up to five thousand dollars of API credits, and basically like no questions asked, as long as they plan to publish, we grant it, which I think is pretty cool. Yes. But we're and this is part of our like push for transparency. Yeah. No, I think it's it's very smart. I think the way that you've leaned into transparency and into the academic community and the research community, I think both means your

【译】……它背后的叙事，和最终产出同样重要。是啊，绝对是。好，那么最近你们发出了一项征集，邀请研究者测试 Pangram 在更新模型上的表现，以及那些可能混合了人类和 AI 工作的写作。你最想了解到、目前还不知道、或者现有基准测试告诉不了你的东西是什么？——我们在研究上一直非常透明。是啊。我们自己发布了大量基准测试，既有针对混合文本的，也有针对二分类问题的，还有在数百万份文档规模上的误报率。是啊。但我们缺的是真正高质量的、近期的第三方基准测试。问题是，情况总在变化。我们上一次做已经是一年前了，那时候我们用的还是 Pangram 3。是啊。而且当时最新的模型是 GPT-4o、GPT-4.1 那一代。就像，我们那时候……世界在这十二个月里变化太大了。当然是从 4o 之后，是啊。是啊。所以显然，你去看那些第三方基准测试，它们已经不能代表人们如今使用 AI 的方式了。所以我真正想看到的，是更难的基准测试，能够把 Pangram 和市面上其他准确度参差不齐的 AI 检测器区分开来。另外，我也觉得让研究者帮忙揭露缺陷、揭露我们可能遗漏的盲区，是很有价值的。所以我们有这个研究合作计划（research collaboration program），任何学术研究者都可以来申请最高五千美元的 API 额度，基本上不问任何问题，只要他们打算发表，我们就批准，我觉得这挺酷的。是的。而我们——这也是我们推动透明度的一部分。是啊。不，我觉得这非常聪明。我觉得你们这种拥抱透明度、拥抱学术界和研究界的做法，意味着你们的……

[2040s - 2160s]

Models get tested much more rigorously, and they gain a lot of credibility when they're, you know, mentioned in papers and kind of tested in that way. Especially with educational institutions, I'm sure. Yeah. Um. Maybe we can talk a little bit more about kind of usage and outcomes. And on a topic related to schools, I'm sure you think a lot about false positives, and we've all seen cases where I think sometimes it's still unclear if it's a false positive or not, where maybe someone gets in trouble at school for an essay that is labeled AI, or there's been a few cases of authors having book contracts pulled. Um, how do you think about like educating users on where Pangram can get it wrong, and how do you deal with cases where like the writer or the creator claims that Pangram is off? Uh, so kind of like a a couple things to unpack here. Yeah. First off, like Pangram does have false positives, like our one in ten thousand false positive rate. It's like very well studied. Um, we this holds across millions of documents, and I think yeah, having this number at hand is helpful to contextualize for people when you know hundreds of thousands of student essays are scanned. Like this, like Pangram shouldn't be the final decision maker, and so really, what ends up happening is in these like educational contexts, Pangram is typically like a first step for investigating why. Then it leads into a conversation around, okay, well, what was your AI process, or what was your writing process? Um, what tools were you using, and then how can we help like diagnose this? Yeah. And you know, sometimes somebody doubles down, and I think this is the really interesting thing we see in publishing is that there's there are careers at stake. There, yeah, million dollar book deals at stake, and and we've seen people lose book deals, yeah, over not just Pangram, but over undisclosed AI.

【译】……模型能得到更严格的测试，而且当它们被写进论文、以那种方式被检验时，也赢得了大量可信度。尤其是在教育机构那里，我确定是这样。是啊。嗯。也许我们可以多聊聊使用和结果方面的话题。在一个和学校相关的话题上，我确定你经常在思考误报（false positive）的问题，我们都见过一些案例，有时候甚至到现在还不清楚到底是不是误报——比如有人因为一篇被标注为 AI 的论文在学校里惹了麻烦，也有几起作者被撤销图书出版合同的案例。嗯，你是怎么考虑教育用户「Pangram 可能在哪里出错」的？以及当写作者或创作者声称 Pangram 判断错了的时候，你们是怎么处理的？——呃，这里有好几层东西要拆开说。是啊。首先，Pangram 确实存在误报，比如我们那万分之一（one in ten thousand）的误报率，这是被非常充分地研究过的。嗯，这个数字在数百万份文档上都成立，而且我觉得，是啊，当几十万份学生论文被扫描的时候，手边有这个数字有助于给大家一个参照。就像这样，Pangram 不应该是最终的决策者，所以实际上在这些教育场景里最终发生的情况是，Pangram 通常只是调查「为什么」的第一步。然后它会引向一场对话：好，那你的 AI 使用过程是怎样的，或者你的写作过程是怎样的？嗯，你用了什么工具，然后我们怎么能帮你诊断这个问题？是啊。而且你知道，有时候有人会死不承认，我觉得这正是我们在出版业看到的非常有意思的地方：这里有职业前途攸关。那里，是啊，有数百万美元的图书合同攸关，而且我们见过有人丢掉图书合同，是啊，不只是因为 Pangram，而是因为未披露的 AI。

[2160s - 2280s]

Yeah, which is part of the problem. So something we do to educate users is we really try to press like, oh, like Pangram is much more accurate on longer documents. Yeah. By the time we're looking at like books or manuscripts, like what a false positive would look like is, for example, we had this in A Tale of Two Cities, where one paragraph in the entire book Pangram said was AI generated. Obviously, that's a false positive. Tale of Two Cities is way older than AI. Could be time travel. Never. You never know. I mean, it was one paragraph. Yeah. So it's like still like ninety nine point eight percent human written. Yeah. Whereas there's some books that are coming out today that are like seventy or ninety percent AI generated, according to Pangram. This is not what a false positive looks like. These are largely AI generated books, and I think it's really important to press that distinction. Where like if we're looking at fifty or two hundred words, there could be a false positive. By the time we're looking at twenty thousand or fifty thousand, it's no longer case that this is just a false positive. Totally. Yeah, I think too. Then kind of just awareness for the consumer is important. I think about, for example, like I believe the best selling book category for eBooks at least is like romance novels, and those are authors that might produce like two, three, four, five books a year, and people are reading it more for like the story or the entertainment than they are for like the creative authorship. And so in that case, like maybe it's fine if it's AI self published romance. Yeah. It's a huge category for AI books. Yes. And you know maybe yes. On one hand, maybe you don't care. Yes. On the other hand, this does take away from real writers. Yep, that's true. There's there's a limited market here. Yes. And then real writers are struggling to compete with AI generated workflows, which can produce a higher volume of books faster. Yeah. And they can kind of like the the like short form video where they can just throw a lot more at the wall and see what sticks and see what goes viral. Yeah.

【译】是啊，这本身就是问题的一部分。所以我们为了教育用户会做的一件事，就是真的努力去强调，比如，Pangram 在较长的文档上要准确得多。是的。等到我们在看书籍或者手稿这种东西的时候，所谓误报（false positive）长什么样呢——举个例子，我们在《双城记》（A Tale of Two Cities）里就遇到过，整本书里有一段被 Pangram 判定为 AI 生成。显然，这是一个误报。《双城记》比 AI 早了不知道多少年。——也可能是时间旅行呢。——绝不可能。——你永远说不准嘛。我是说，那只是一段而已。是的。所以它依然有百分之九十九点八是人写的。是的。相比之下，如今有一些正在出版的书，按 Pangram 的说法，有百分之七十甚至百分之九十是 AI 生成的。这就不是误报的样子了。这些很大程度上就是 AI 生成的书，而我觉得把这一区别强调清楚真的非常重要。也就是说，如果我们只看五十字或两百字，那有可能出现误报；但等到我们在看两万字或五万字的时候，就不再能说这只是一个误报了。——完全同意。——是啊，我也这么想。——那么，让消费者有这种意识也很重要。 我觉得，比如说，至少在电子书里，我记得最畅销的类别应该是言情小说，而那些作者可能一年出两本、三本、四本、五本书，人们读它更多是为了故事或者娱乐，而不是为了那种创作者的原创性。所以在这种情况下，如果它是 AI 自费出版的言情小说，也许没那么要紧。是的。这是 AI 书籍的一个很大的类别。——是的。然后你懂的，也许——一方面，也许你并不在乎。是的。另一方面，这确实是在抢真正作家的饭碗。——对，这倒是真的。这个市场是有限的。是的。然后真正的作家正在艰难地和 AI 生成的工作流竞争，后者能以更高的产出、更快的速度生产更多的书。是的。而且它们有点像短视频那样，可以往墙上大量地扔东西，看哪个能粘住、看哪个能火。是的。

[2280s - 2400s]

So much to say on that topic, but I do think it's interesting that right now a lot of AI content is like I haven't seen many platforms that are solely AI content. Like, there's no Instagram for AI or TikTok for AI, and so right now, oh, I've seen a number of startups. Yeah, not not at scale, right? Yeah, and so I think right now a lot of it, no one's succeeded. Exactly. I think a lot of AI content. When I think about Fruit Love Island as a good example, Fruit Love Island to get popular, or the Italian Brainrot characters, and you you can say that's good or bad for the world, but it had to compete against a bunch of human content. But if now everyone is making AI content and it just kind of floods, floods these channels, then it might get a little bit trickier. Yeah, I mean, why do you think Sora failed? Yeah, we have so many theories and reasons for that one, but I think honestly, what a lot of people and and we've um we've seen other efforts in this and things like uh Can of Soup, which was a fantastic app that was like early AI photos of yourself. Oh. As as a feed, um, and it was so fun to use to make content of yourself. And I think the learning was, it's not as entertaining to watch content of real people that you know is not actually them. Yeah. Like just a feed of like full AI, where you know that the real human is not behind it, is like the value prop is not there. The emotional value prop is not there in the same way. Yeah, when I was trying Sora, I found it really engaging and fun to make videos with myself and my friends. And yeah, I didn't find it at all fun to scroll the feed. Yeah. So so clearly, like, there's some mismatch here. I I think we see the same thing with like, uh, AI content production generally. Yeah. It's really fun to. I can produce my manifesto with AI, and it's going to be really fun to like work with Claude and get something cool. But like, people don't really want to read it if totally. Fully like. Yes. Even like a, I worked even if I worked with AI to produce the manifesto, people are less inclined to. Yeah, that's interesting.

【译】关于这个话题有太多可说的了，不过我确实觉得有意思的是，现在很多 AI 内容就像——我还没见过哪个平台是纯 AI 内容的。比如，没有一个「AI 版 Instagram」或者「AI 版 TikTok」，所以现在——哦，我见过不少创业公司。——是啊，但没成气候，对吧？——是的，所以我觉得现在很多这类东西——没有人成功过。——正是如此。我想很多 AI 内容……当我想到《Fruit Love Island》（转写作 Fruit Love Island，疑似）这个很好的例子，为了让《Fruit Love Island》走红，或者 Italian Brainrot 的那些角色——你可以评价说这对世界是好是坏，但它必须和一大堆人类内容去竞争。可如果现在人人都在做 AI 内容，就这样把这些渠道泛滥成灾，那事情可能就会变得有点更棘手了。——是啊，那你觉得 Sora 为什么失败了？——是啊，关于这个我们有太多理论和原因了，不过老实说，我认为很多人——而且我们，嗯，我们也见过这方面其他的尝试，比如 Can of Soup（转写作 Can of Soup，疑似）那款应用，它真的很棒，是早期的 AI 生成你自己的照片。哦。以信息流的形式，嗯，而且用它来给自己制作内容真的特别好玩。我认为得到的教训是，去看那些你明知不是本人本人的真人内容，并没有那么有趣。 是啊。比如一个全是 AI 的信息流，你明确知道背后没有真人在，那它的价值主张就不成立了。情感层面的价值主张就不一样了，没法同日而语。是的。我试 Sora 的时候，我觉得用我自己和朋友的形象做视频真的很有意思、很好玩。然后呢，刷那个信息流我就完全觉得不好玩。是啊。所以很显然，这里存在某种错位。我想我们在整体的 AI 内容生产上也看到了同样的情况。是啊。做的时候真的很好玩。我可以用 AI 写出我的宣言，和 Claude 一起打磨出点很酷的东西会非常有意思。但人们并不真的想去读它，如果——完全同意。——完全是 AI 的话。——是的。哪怕是我，哪怕我是和 AI 一起合作写出的宣言，人们读它的意愿也会降低。是啊，这很有意思。

[2400s - 2520s]

I do think a lot of the AI produced content, as it stands now, is like most entertaining to small audiences. Like I think about Suno, which is a fantastic, really big, fast-growing company, and a lot of the songs that people are creating on Suno are like deeply personal to like their family or their friend group or someone's birthday or something like that. And so, a feed of that is not necessarily entertaining, even if like the individual song or photo or video is like super entertaining to a smaller group. Absolutely, yeah, and that's one of the promises of AI, I guess, is you have this personalization. Yeah, this does make me think. I would love to find like the Pangram final boss, like the guy out there whose natural style of writing sounds closest to AI, who is using the word "delve" before all of the rest of us. Um, I bet you'll have interesting data over time on on who gets closest to that line. Oh, really interesting. Yeah, I mean, I don't know. It'd be really funny if there was some person who was just like, yeah, they they embodied the like AI voice. Or AI photography or video creation. Oh, be fascinating! I've seen because I've seen some. There's yes. Did you see there was a picture of like somebody had noodles that they put into their bowl? Yes, that looked exactly like an AI photo, but it wasn't. This was yes, like I see sometimes people kind of blow up on TikTok that are real humans, but if they kind of rise to fame really quickly, a lot of people will be looking at their content, really inspecting it, and making the claims that this is AI. Well, I think people's trust have been broken with like John Phil and the like hands field AI influencers. Like, like you can't really trust somebody who just blows up. Totally, yeah, and it used to be industry plant. Used to be the term that people would throw, and now it's AI. It's fascinating. Okay, what does your maybe broader use user base look like now? Like, you have this self serve product, and then you sell to enterprise, you sell to schools, you have an API. Like, curious where you're seeing.

【译】我确实认为，就目前而言，很多 AI 生成的内容对小范围受众来说才是最有娱乐性的。比如我想到 Suno，这是一家很了不起、规模很大、增长很快的公司，而人们在 Suno 上创作的很多歌曲，对他们自己的家庭、朋友圈或者某个人的生日之类的来说是深度私人的。所以，这样内容组成的信息流未必有趣，哪怕单首歌、单张照片或者单个视频对一小群人来说超级有娱乐性。——完全同意，是啊，而且我想这也是 AI 的承诺之一吧，就是你可以有这种个性化。——是啊，这确实让我想到，我很想找到那个「Pangram 终极 Boss」，就是那个人们当中天然写作风格听起来最接近 AI 的人，那个人比我们所有人都更早开始用「delve」这个词。嗯，我打赌随着时间推移，你们会积累关于谁最接近那条线的有趣数据。哦，真的很有意思。是啊，我是说，我不知道。如果真有那么一个人，就是那种完全体现了「AI 腔」的人，那就太好笑了。或者是 AI 摄影或者 AI 视频创作。哦，那会太迷人了！因为我见过一些。是的。你有没有看到过 有一张图，就是有人把面条放进碗里？是的，那张看起来完全就是一张 AI 照片，但它不是。没错，是的，比如我有时会看到一些真人会在 TikTok 上突然爆红，但如果他们走红得太快，就会有很多人盯着他们的内容看、仔细检查，然后声称这是 AI。嗯，我觉得人们的信任已经被 John Phil（转写作 John Phil，疑似）和那类「hands field AI influencers」（转写作 hands field，疑似）给击碎了。就是说，你没法真的相信一个突然爆红的人。——完全同意，是啊，而且以前的说法是「业内安插的假素人」（industry plant），那是过去人们会甩出来的词，现在变成了「AI」。这太有意思了。好，那你们现在更广义的用户群体是什么样的？比如，你们有自助服务的产品，然后还卖给企业、卖给学校，还有 API。我很好奇你们看到

[2520s - 2640s]

Most demand and one of the most interesting things people are doing. So, I think one of the biggest and fastest growing use cases is people who are using Pangram to help them navigate this internet full of AI. So, we have this Chrome extension which will scan everything on Twitter, LinkedIn, Reddit, Substack, and tell you what is AI generated. And recently, we also added the ability to turn on automatic scans for images as well. So, we'll now tell you that this image is real, this image is real, and if you're on Pinterest, like this image is AI generated. Yes. And so, I think people find it very helpful, just just to understand and then let that influence how they interact with things. Totally. There was a period of time where our family group chat was basically just my parents sending us photos and videos that they had seen on like Twitter or Facebook and being like, "Is this AI or not?" And like my twin sister Justine, who also works here, and I, like, our job was to be Pangram for them. And now that they can just, I sent them this morning the Chrome extension they could install and figure it out for themselves. Oh, amazing! So that's big news for me. Oh, that's great. Um, maybe that relates to how you think about platforms using Pangram via API. Um, like I had a case recently where I ran Pangram. This was before you know the Chrome extension had images, but I ran it against the homepage of Etsy, where a bunch of goods were labeled as handmade, and it was like eight out of ten were AI photos. Or another example would be the Just Eat scandal recently, where they had AI generate the food pictures. And for like jacket potato, it was like a puffer jacket with like potatoes printed on it. I think that one was maliciously complied. Yeah, some engineer that was really upset at the AI. It did get them a lot of press. Yeah, maybe it was successful. Yeah. What like are do you have things that you're especially excited to explore in terms of existing platforms integrating Pangram? I think every platform should integrate Pangram, and not just because we would make money, but also like.

【译】哪里的需求最大，以及大家最有意思的用法是什么。所以，我认为增长最大、最快的使用场景之一，就是那些用 Pangram 来帮自己在这个满是 AI 的互联网里辨明方向的人。我们有一个 Chrome 扩展，它会扫描 Twitter、LinkedIn、Reddit、Substack 上的所有内容，告诉你哪些是 AI 生成的。而最近我们还加了自动扫描图片的功能。所以，现在我们会告诉你：这张图是真的，这张图是真的，而如果你在 Pinterest 上，这张图是 AI 生成的。是的。所以我觉得大家觉得这很有帮助，就是先弄清楚状况，然后让这影响自己与之互动的方式。——完全同意。有一段时间，我们家的家庭群聊基本上就是我父母把他们看到的照片和视频发过来，都是他们在 Twitter 或 Facebook 上看到的，然后问：「这是不是 AI？」然后我和我的孪生姐妹 Justine——她也在 a16z 工作——我们俩的工作就是给他们当 Pangram。而现在他们自己就能……我今天早上就把 Chrome 扩展发给他们了，他们可以自己安装、自己判断。哦，太棒了！所以这对我来说是个大消息。哦，那太好了。嗯，也许 这和你们怎么看待各平台通过 API 接入 Pangram 有关。嗯，比如我最近就遇到一个例子，我跑了 Pangram。那是在你知道 Chrome 扩展支持图片之前，但我拿它去扫了 Etsy 的首页，上面有一堆商品被标为手工制作，结果大概十张里有八张是 AI 照片。另一个例子是最近 Just Eat 的丑闻，他们用 AI 生成了食物图片。而对于「夹克土豆」（jacket potato，英式烤土豆），它生成的是一件印满土豆的羽绒服。我觉得那个是「恶意服从」（malicious compliance）。是啊，肯定是哪个工程师对 AI 火大了。这确实给他们带来了不少媒体报道。是啊，也许它反而是成功的。是啊。那——你们有没有特别兴奋想要探索的事情，关于现有平台整合 Pangram 这块？我觉得每个平台都应该接入 Pangram，而且不仅仅是因为我们能赚钱，还因为——

[2640s - 2760s]

When I go on Reddit, I just see like engagement based, engagement bait posts that are AI generated, and then the comments that also seem like you know it's some like comment farm that's AI generated, and it's it's getting increasingly difficult to navigate, at least for me, because Reddit profiles for new accounts are by default private. Yeah. So you, you know, or you know, if somebody is a bad actor, then they're definitely going to make their, uh, their history private, and then you can't really tell like how like is is this person actually legit or not? Yeah. It's it's really difficult, and so I I think we're just going to see this like increasingly big epidemic on like the bots, and yeah, it's it's really difficult to rely on the platforms to properly, um, detect. Absolutely, I agree. Um, I'm even thinking about TikTok, for example. Uh, from what I know, their algorithm prioritizes new accounts and the first video to get them to like stay on the platform and make more. So a lot of times, actually, when I meet founders who are using TikTok for consumer acquisition, they just hire a bunch of creators who make like a fresh account for every video, basically, with the hope that it'll go viral. And that was my experience. I think when I ran my AI influencer was, I made I don't know 28 videos, and there was like low single digit number of videos that the platform detected as AI, which is kind of crazy because ByteDance makes what what are arguably the best video models on Earth right now with like C dance, and so like hypothetically they should be able to detect and label that pretty well. But but your video model was not C dance. I used a mix of things. Like if I use only C dance, it was better at detecting it. Yeah. But you would think that like less sophisticated models, if they really wanted to, they'd possibly be able to detect and label, and maybe it's coming. But also, in some cases, it's in their interest to have more content, and regardless of how it's made, and so maybe that's the version where like the consumer is using Pangram. Yeah, I mean, I think that's part of.

【译】我上 Reddit 的时候，看到的就是那种按互动量推荐、AI 生成的互动诱饵帖，然后评论区看起来也像是——你懂的，就是某个评论农场用 AI 生成的，而且要辨认出来变得越来越难，至少对我来说是这样，因为 Reddit 新账号的资料页默认是私密的。是啊。所以你就，你懂的——或者你懂的，如果某个人是恶意行为者，那他们肯定会把自己的历史记录设为私密，然后你就真的没法判断这个人到底是不是正经人了。是啊。这真的很难。所以我认为我们会看到一场日益严重的机器人（bot）大流行病，是啊，要指望平台自己去好好检测，真的很难。——完全同意，我同意。嗯，我甚至会想到 TikTok，比如说。据我所知，他们的算法会给新账号和第一条视频加权，好让这些用户留在平台上、继续创作。所以很多时候，实际上当我遇到用 TikTok 做消费者获取的创始人时，他们就是雇一大批创作者，基本上每条视频都开一个新账号，指望着 它能火。我自己的经历也是这样。我记得我运营我的 AI 网红那会儿，我做了——不知道，28 条视频吧——而平台检测出来是 AI 的视频只有低个位数，这有点离谱，因为字节跳动做出的可以说是当今地球上最好的视频模型，比如 C dance（转写作 C dance，疑似 Seedance），所以按理说他们应该能很好地检测并标注出来。——但你的视频模型不是 C dance。——我用的是好几种混着来。比如我如果只用 C dance，它的检测表现就更好。是啊。不过你会觉得，没那么先进的模型，如果平台真想检测，他们大概也是能检测、能标注的，也许这一天快要来了。但另一方面，在某些情况下，拥有更多内容符合他们的利益，不管内容是怎么做出来的。所以也许这就是消费者自己用 Pangram 的那种场景。是啊，我觉得这就是

[2760s - 2880s]

The problem is like the incentives are not fully aligned. Like the platforms incentivized to not necessarily solve the problem to the strongest degree, but mostly just get people off their backs. Be like, we're dealing with it. Like, stop, stop annoying us. Yes. But I see this like even on like Amazon reviews. Like Amazon obviously has had like the the biggest like fake review problem of all time because there's so much financial incentive. So even though they put a lot of resources towards it, they also have issues where like the AI generated reviews get bubbled up to the front page because they look descriptive and detailed and it looks legit and people engage with it positively compared to like a like oh I hated the product sucked like whatever. Yes. Yes. Yeah, I think the product AI product photo to what you actually get in real life is a really tricky problem. Well, Pangram can help exactly. Yes, a related problem is I've heard from a lot of people in kind of like aesthetic services like hair or nails or things like even dress design. Like consumers are coming to them with like an inspo pick, and it's just impossible to actually physically make because it is AI. And so I think a lot of people might be somewhat relieved when there's a way to kind of filter those things better. I think culturally we'll have like a little bit. We'll build up some more immunity over time. Yeah. People realize like oh just because AI could make it doesn't mean it's possible. The The one thing that kind of freaks me out online, I see people who like ask AI like if I got plastic surgery like like how how could I you know look more beautiful or handsome and and that freaks me out because that's this is just like we're building the face dysmorphia body dysmorphia machine. Yeah, yeah, yeah, it's face app on steroids. Yeah, and it's it's kind of like not it's just not realistic. Not yeah yeah. Um, you yourself are very active online, and also Pangram, the bot, gets a lot of kind of engagement and usage on X. How like how do you think about what you want Pan?

【译】问题的一部分，就是激励没有完全对齐。平台的激励并不是要尽可能彻底地解决这个问题，而主要是让人们别再来烦他们。就像是「我们在处理了，别、别再来烦我们了」。是的。但我在亚马逊评论（Amazon reviews）上也看到这种情况。亚马逊显然是有史以来虚假评论问题最严重的，因为这里有太大的经济利益驱动。所以即便他们投入了大量资源，他们也还是存在问题，比如 AI 生成的评论会被顶到首页，因为这些评论看起来描述详尽、内容具体、显得很可信，人们会给它正面互动，相比之下那种「哦我讨厌这个东西，产品烂死了，随便吧」就不一样了。是的。是的。是啊，我觉得 AI 产品图和你在现实中实际拿到的东西之间的差距，是个非常棘手的问题。——嗯，Pangram 可以帮忙。——正是。是的，还有一个相关的问题，我听很多做美学相关服务的人说过，比如美发、美甲，甚至服装设计。顾客会拿着一张「灵感参考图」（inspo pic，转写作 inspo pick）来找他们，而这东西在物理上根本不可能真做出来，因为它是 AI 生成的。所以我觉得 很多人可能会松一口气，如果有一种办法能更好地过滤掉这类东西。我想随着时间推移，我们在文化上会有点——我们会建立起更多的免疫力。是啊。人们会意识到，哦，AI 能做出来，并不意味着它在现实里就可行。网上唯一让我有点发毛的事，是我看到有人去问 AI，比如我要是做了整容手术，我要怎样才能看起来更漂亮或者更帅，这让我发毛，因为这就等于——我们这是在造一台「脸部变形障碍 / 身体变形障碍」（face dysmorphia / body dysmorphia）机器。是啊，是啊，是啊，这就是 FaceApp（转写作 face app，疑似）的加强版。是啊，而且这有点——就是不真实。不是——是啊，是啊。嗯，你本人在网上非常活跃，而且 Pangram 这个机器人在 X 上也获得了很多互动和使用。你是怎么想的，你希望 Pangram

[2880s - 3000s]

To represent in the cultural discourse, and it's interesting too because once you release something like that, anyone can use it for anything, and then post the results. Like, how do you kind of think about what that's looked like, and and what you'd like to see? Um, I love Twitter. It's my or X same. Uh, my my favorite website. Same, but I I mean I think what I love about it is that it's like so authentic, and you get like a lot of people who are sharing their their real experiences on it. Um, and then I think the the Pangram bot on Twitter has also just been really great for us because people it it's a way for people to get access to Pangram and kind of like dip their toes in before they decide. Actually, I just want this everywhere. Yeah, and it's naturally shared. Like people, you you can discover Pangram through someone else tagging Pangram in one of your posts or tagging in another post or yeah, and then other people see it and they're like, oh, hey, this is cool. It would have been nice to see this before I totally read through this whole like AI slop article. Yeah, it's been a huge year for Pangram in a lot of ways. You announced a seed round, announced a Series A round, have grown a lot, but I know it's just the beginning. What is next for the company? Yeah, so we recently announced our like image and video detection, and so image detection is proactive in the Chrome extension, but I really want video as well. We we just need to like every video that you see it needs to be identified as AI generated or not. I think beyond this, we're we're thinking about just like improving our existing models. I know there's there's a few more modalities out there. There's like speech, there's music, um, but really what I'm thinking about is getting this image and video to like the same degrees of accuracy as text, and then also with text, we really want to continue to improve our performance on mixed text and really truly understand the degree of AI assistance because I think that's going to be increasingly important as in the future more and more text is mixed. But I still want to know.

【译】在文化讨论中代表什么，而且这本身就很有意思，因为一旦你发布了这样一种东西，任何人都可以拿它去用在任何事情上，然后把结果发出来。你是怎么看待它到目前为止的表现的，以及你希望看到什么样的情况？嗯，我热爱 Twitter。它是我——或者叫 X，一样的——我最喜欢的网站。我也一样。不过我是说，我喜欢它的一点是它非常真实，你可以看到很多人在上面分享他们的真实经历。嗯，然后我觉得 Twitter 上的 Pangram 机器人对我们来说也一直非常给力，因为对人们来说，它是一种接触 Pangram 的途径，可以在决定之前先试水一下。——其实我就是想让它无处不在。——是啊，而且它是自然传播开的。比如人们——你可以通过别人在某条帖子里@Pangram 发现它，在别人的帖子或者你的帖子里，然后其他人看到了就会想，哦，嘿，这个很酷。要是我在读完这整篇 AI slop 文章之前就能看到检测结果就好了。是啊，对 Pangram 来说，这一年在很多方面都是意义重大的一年。你们宣布了种子轮，又宣布了 A 轮， 增长了很多，但我知道这只是个开始。公司的下一步是什么？是的，我们最近宣布了图像和视频检测，其中图像检测已经在 Chrome 扩展里主动生效了，但我真的很想要视频检测。我们需要做到——你看到的每一条视频，都需要被识别出是不是 AI 生成的。除此之外，我们在考虑的就是持续改进现有的模型。我知道还有几种别的模态（modality），比如语音、音乐，嗯，但我真正在思考的，是把图像和视频检测做到和文本同等的准确度，然后在文本方面，我们非常想继续提升在混合文本上的表现，真正理解 AI 辅助的程度，因为我觉得随着未来越来越多的文本是人机混合的，这一点会越来越重要。但我仍然想知道。

[3000s - 3044s]

How much input did this individual put into this final output? That may have been AI assisted. Yeah, amazing! I'm excited to keep using all of the current models and everything to come too. Yeah, great. I mean, it. Yeah, it's it's been really fun, and yeah, we're going from Pangram three at the start of the year to Pangram four in July. I think was a huge step change. Yes, and I think we have some really interesting big step changes coming up as well. Awesome! Can't wait for it. And thanks again for coming on the podcast. Yeah, thanks so much, Olivia.

【译】这个人在最终产出里到底投入了多少？这份产出可能是 AI 辅助的。是啊，太棒了！我也会继续使用你们目前所有的模型，以及未来推出的一切，我很期待。是啊，太好了。我是说，这——是啊，这一直都非常有趣，而且是啊，我们从年初的 Pangram 3 一路走到了 7 月的 Pangram 4。我觉得那是一次巨大的跃升。是的，而且我觉得我们接下来还会有一些非常有意思的重大跃升。太棒了！等不及了。再次感谢你来上这期播客。是啊，非常感谢，Olivia。
