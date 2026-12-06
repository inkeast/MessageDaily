---
title: "14 条预测他全说「是」，模型只给 17%：Aschenbrenner 的 2027 信被逐条对表后，分裂出现在技术与交易之间"
date: 2026-12-07T01:00:42+08:00
draft: false
tags: ["灰色信源", "All About AI", "超级智能", "英伟达", "资本市场", "AI趋势"]
categories: ["podcast-summary"]
summary: "All About AI 频道主用自家 Sikt Intelligence 模型逐条检验 Aschenbrenner Q3 投资人信的 14 条预测：他全说「是」，模型均值 17%，约 2 条成真。分歧沿一条线劈开——技术侧（2029 年前超级智能 52%、机器人 ChatGPT 时刻 55%）近乎掷硬币，交易侧（万亿营收、英伟达腰斩、房价、黄金）全低于 5%。Machine Gods 以「你多相信上帝会降临」点出归零交易都是同一前提的派生，并以分区法说明技术预测的瓶颈可能在制度；频道主补注 Aschenbrenner 是 Anthropic 大投资人、妻子在 Anthropic 工作。"
---
## 先说结论

这期节目做的事很简单：All About AI 频道主把 Leopold Aschenbrenner（Situational Awareness 基金创始人）Q3 投资人信里的 14 条 2027 年前后预测逐条列出，让自家创业公司 Sikt Intelligence 的模型对每条给出概率，再穿插 Machine Gods 播客与 Joseph Carlson Show 的反应 [0s–120s]。Aschenbrenner 对 14 条全部说「是」，Sikt 模型的平均概率只有 17%，按此折算「14 条里大约 2 条会成真」[1330s–1360s]。真正的矛盾不在「谁更乐观」，而在**分歧的分布**：技术侧（2029 年前超级智能 52%、明年夏一半 AI 研发自动化 52%、机器人 ChatGPT 时刻 55%）模型都当成掷硬币，交易侧（万亿实验室、英伟达崩盘、房价、黄金归零）则全部低于 5% [1360s–1420s]。用频道主的话说，模型「相信起飞，只是不相信所有交易，也不相信整封信会全部成真」。

读者该关心这期的原因有三。第一，它是一个可被事后审计的预测记录：每道题都被形式化成有截止日期的二元问题，五年后可以逐条对答案。第二，Machine Gods 主持人对英伟达那条的反问点中了整封信的方法论要害——「如果上帝降临让任何人都能造芯片，当然对英伟达不利，可你多相信上帝真会降临？」[1000s–1010s]——所有针对现有巨头的「归零」预测都是「超级智能将至」这一前提的派生命题。第三，频道主在结尾主动补了利益结构：这封信「据说是泄露的，但我不这么认为」，而 Aschenbrenner 是 Anthropic 的大投资人、妻子在 Anthropic 工作 [1440s–1470s]——这为信里对 Anthropic 的一致性看好提供了一个不需要「预测准不准」就能成立的解释。

## 信源说明

- **频道/节目**：All About AI（YouTube），视频标题《Leopold Aschenbrenner's CRAZY 2027 AI Predictions Tested》，发布 2026-12-03，视频 ID ZVJw5jqi8pQ。
- **时长与覆盖**：全长 1567 秒（约 26 分钟），英文转写 14 段，首尾覆盖 0s–1567s，全部由本文覆盖。
- **讲者身份**：据节目页简介核实，本期为频道主独自主持（往期文章记为 Kristian Fagerlie，创业公司 Sikt Intelligence，挪威奥斯陆）；节目中插入的两个外部节目片段——Machine Gods 播客（主持人在片中称呼其搭档为「Kevin」）与 Joseph Carlson Show——在转写中无说话人标记，本文对二者的归属按节目编排与上下文推断，分不清处用「节目引用的讲者」泛称。
- **标题与内容是否相符**：相符。标题承诺「检验 Aschenbrenner 的 2027 预测」，正片逐条给出信件原文、形式化题目与 Sikt 模型概率，并在结尾给出汇总。节目页章节（0s 开场 / 95s 研发自动化 / 304s 2028 超级智能 / 436s 万亿营收 / 526s 前沿两家 / 602s Anthropic 六七万亿 / 675s 机器人 / 769s 智能体瘟疫 / 843s AI CEO / 910s 英伟达 / 1019s NeoCloud / 1067s 标普 500 / 1166s 房地产与黄金 / 1346s 总结）与转写内容一致。
- **产品名**：节目页简介与官网现写作 Sikt Intelligence；本站此前多篇按当时写法称 Sift Intelligence，疑为同一产品更名，本文首次出现处已注明。
- **转写方式**：本地 Qwen3-ASR 对英文音轨的转写，附录附逐段中文翻译。转写中产品名、人名有多处误识，已按上下文校正并列入校正表；讲者口述数字的当场自我修正（如 0.9%/0.09%、1.8/1.6 万亿）保留原样。
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## 一封投资人信，一次逐条对表

这期节目的起点是一封信。频道主开场说，本周圈内谈论很多的是「这个人」的一封信——Leopold Aschenbrenner 的 Situational Awareness 基金发给投资人的 Q3 信，里面装了大量关于 AI 未来的预测 [0s–120s]。频道主的应对方式不是逐条点赞或嘲讽，而是把自家创业产品 Sikt Intelligence（本站此前报道按当时写法称 Sift Intelligence）拉出来，对信里的每一道题分别给出概率，再和 Aschenbrenner 的判断并排放着看，「看看我们和他的想法比起来怎么样」[0s–120s]。

频道主先给不熟悉背景的观众补了一段人物小传：Aschenbrenner 就是那篇《Situational Awareness》长文的作者，基金名字直接取自文章；文章「超过 100 页」，他把文中的假说带进了对冲基金，募了钱，一度「涨了 400%」，后来「又回吐了很多」。频道主的评价是：尽管起落，他「对 AI 未来的愿景一直很忠实，老实说他做对了很多事」[40s–80s]。这句话为整期定了调——这不是一次踢馆，而是一次对表。

节目形式上也做了拼接：频道主说自己是先在 Machine Gods 播客上看到这封信的讨论，所以会在预测之间插入他们的片段，「听听他们的反应」；另外又从 YouTube 上的 Joseph Carlson Show 节目里挑了一些观点「换换口味」[80s–120s]。

第一道题是信中最激进的一条：**2027 年 AI 研发全自动化**。按节目转述，Aschenbrenner 和团队预测 Claude 或其他前沿模型将在 2027 年 6 月前——也就是距录制「六七个月」——自动完成 AI 研发工作中 50% 的部分，到 2027 年 11 月前达到 95% [110s–130s]。频道主给出模型对照：50% 自动化这一问，Sikt 的模型答 52%——「相当高」；95% 自动化这一问，模型只给 26% [130s–150s]。两个数字放在一起可以看出分歧的形状：模型并不否认半年内「一半研发工作被自动化」的可能，但对「几乎全部自动化」的概率砍了一半。

接着是 Machine Gods 的反应（两个外部节目的片段在转写中无说话人标记，下文对 Machine Gods 与 Joseph Carlson Show 的归属按节目编排与上下文推断）。那位主持人说，这一条「我站 Leopold」，理由来自当天早上的新闻：Dario Amodei 发表了他「pacing the frontier」系列文章的最新一篇，其中说 Anthropic 正把下一代模型的预训练推迟六周，部分原因正是担心 RSI（递归自我改进）加速得太快。主持人的推理是：实验室已经公开承认这个过程开始了，Aschenbrenner 不过是在从公开已知的信息往外推 [150s–185s]。这是一个有代表性的论证结构——不是独立证据，而是把实验室自己的表态当作预测的锚点。

下一道题是进度速率：**2027 年会不会在一年里走完三年的进度**。信的原话被转述为「我们预计 2027 年将带来三年的进步，相当于从 ChatGPT 4 到今天模型那样大的跳跃」[185s–210s]。节目插入的另一段解读强调了它的方向性：Aschenbrenner 预测的不是 AI「放缓并逐渐趋平」，而是恰恰相反，「明年的进步跳跃会比前一年更大」；他以 GPT-4 到今天模型的差距作参照，称两者在实际可用性上的差别「大得离谱」[210s–240s]。Sikt 的模型在这一问上给出了全期最低的数字之一：**3%**，而 Aschenbrenner 的答案是「是」。频道主承认「这是个很高的要求」，但也没有把话说死——「不是零」[240s–255s]。

Machine Gods 的主持人则从另一个角度拆解：他说 Aschenbrenner 的三年进度是中位数预测，其 80 分位预测是 2027 年「体验 6.2 年的进步」——「坦白说这让人极其困惑」。他替听众把抽象数字还原了一下：「如果你是听众，心想『这对我不意味着什么』，我和你一样。」随后他给出一个自己能消化的具象版本：想象再来一次从 GPT-4 到 Claude Opus 5.5 的跳跃（他称之为当前最先进水平）。他回溯道：GPT-4 是「更好的 Google」，能写点东西；而 Opus 5.5 之下「编程基本已被解决」、RSI 正在加速。「如果再跳这么一次，我不知道具体意味着什么，但我确信会感觉相当剧烈」[255s–300s]。

## 2028 超级智能与万亿年化营收：一次「掷硬币」，一次 0.5%

第三道题：**AI 是否会在 2028 年底前达到完全的超级智能**。节目引述 Anthropic 的安全路线图，称其认为最早 2027 年初其系统「就可能全自动或以其他方式极大加速大型顶级人类研究团队的工作」；Aschenbrenner 的版本则是「我们正走向 2028 年的完全超级智能，事情可能变得相当疯狂」[300s–325s]。频道主把问题设为「AI 实验室会在 2029 年前达成吗」，模型给 **52%**。频道主的评价：「我不觉得这很离谱，我们其实正在朝那个方向积累，这算是掷硬币」[325s–345s]。

Machine Gods 的主持人提出了一个理解上的关键问题：这些人说「超级智能」时到底在说什么。他借用另一个流行说法「top expert dominating AI」（顶尖专家被 AI 全面压过）——也就是数学领域已经发生的事，如果扩散到其他学科，各领域的顶尖专家会公开承认自己在专业上已不如 AI。他自问：如果 365 天后再做这期节目，我们会说那时已经有了「碾压顶尖专家的 AI」吗？「我不这么想。我更像是 2028、2029 那一派。」信里他唯一「能买账」的一句是：2028 年，「除非监管禁止，一个外星天才文明将会到来」，而 2027 年「可能是最后一个感觉还算正常的年份」。两位主持人随即感慨今年已经不正常——「飞机停飞、网络攻击在发生」「我现在做软件了，这就不正常」[345s–415s]。

第四道题是信中自称「迄今最大的预测」：**OpenAI 和 Anthropic 在 2027 年底将达到 1 万亿美元的年化营收（run rate）**，原话是「我们认为实验室们将以超过 1 万亿美元的营收 run rate 结束 2027 年」[415s–440s]。频道主在这里停下来解释模型的输出方式：Sikt 对这一问给出的不是一个点，而是一个区间——最可能落在 **2500 亿到 4000 亿美元**；而 Aschenbrenner 的「1 万亿以上」区间只拿到 **0.5%**。频道主的结论直白：「相差很远」[440s–480s]。这也是全期第一道模型与信件判断几乎正面相撞的题：在研发自动化和超级智能上双方尚算接近，但在商业化规模上，模型的态度是「几乎不可能」。

## 只有两家能到前沿，Anthropic 值六七万亿

万亿营收那一问在 Machine Gods 那里得到的是一段带笑意的怀疑。主持人说，他能想象这种情况成真，「但很难相信它会真的发生」，随后打了个比方：假设你在 Anthropic 工作，某天累得够呛回到家，心想「我不知道这公司行不行」，你的丈夫为了安慰你说——「亲爱的，别担心，我打赌明年底你们公司就能赚一万亿美元」——「然后想想你会感觉好多少」[480s–510s]。两位主持人都接着说，他们「有点想知道，是不是某种关系影响了这个预测」，但节目没有点明所指 [510s–520s]。

下一道题把镜头从营收转到格局：**前沿是否只剩 Anthropic 和 OpenAI 两家**。Machine Gods 的主持人替观众做了提炼：Aschenbrenner 真正的意思是，这两家公司尤其能够开发出带有某种护城河的「前沿超级智能」；这不是 xAI、Meta 能追上来同处前沿的世界，也不是中国开源模型能做到类似水平的世界——「只有两家公司抵达超级智能，并能以惊人的溢价出售它」[520s–560s]。频道主把题目形式化为「2027 年底 Anthropic 与 OpenAI 是否占据 AI 排行榜的前三席」，Sikt 的模型给 **25%**，而 Aschenbrenner 的回答是「是」；频道主也承认这一问「更有层次」，信的表述与排行榜口径并不完全一致 [560s–580s]。主持人顺带推演了这一世界的样子：「连那些讨厌 token maxing 的 CEO 们也会说——行吧，Sam 和 Dario，每个工程师一年 2000 万美元，因为你们做的东西就值这个价。」他加了一句：「这对我来说真的很难消化」[580s–600s]。

紧接着是与营收预测配套的估值题：**Anthropic 几年内是否值六到七万亿美元**。节目里引用的一段解读给出推理链：如果 Aschenbrenner 的预测成立，而这家公司的营收被低估了五倍，那么股价「显然被严重低估」——Anthropic 会从一家 1.42 万亿美元的公司变成「轻松值六七万亿甚至更多」的公司 [600s–630s]。频道主把问题形式化为「2028 年前 Anthropic 是否会在任意一天值六万亿」，也就是大约五到六倍的乘数，模型只给 **2.5%**；频道主的评语是「不算最高」[630s–650s]。

Joseph Carlson Show 的态度明显更靠近信件：「我在很多方面同意 Leopold。AI 会非常庞大，会比人们相信的更大，我也相信它可能在 2027 年加速。」他进一步说，包括 Anthropic 在内的实验室，「完全可能变得比今天市场定价所隐含的更有利可图、营收更高」，所以「未来看到 Anthropic 坐在六到七万亿估值上，我不会惊讶」[650s–680s]。值得注意的是他用了「未来」而非「2028 年前」——这和 Sikt 题目设定的时间窗口并不相同，也是节目里反复出现的一个错位：信件与支持者的表述常是方向性的，模型则被迫回答一个有截止日期的二元问题。

## 机器人的 ChatGPT 时刻与「智能体瘟疫」

频道主说，接下来这条他「更有信心」：**2027 年底前出现机器人领域的 ChatGPT 时刻** [680s–690s]。信的原话被完整引出：「我们预计机器人领域会出现一个 ChatGPT 时刻，或许在明年稍晚到来。模型还不会完美，放大机器人硬件产能也需要一些时间。但有一点会变得清楚：通用机器人是可行的。我们将拥有可以空投到任意硬件和环境中的模型，它们只需少量指令就能自主完成许多体力工作」[690s–715s]。频道主把题目形式化为：年底前，是否会有一个机器人 AI 在来自两家厂商、且从未在其中训练过的环境中演示新任务——他概括为「做任务的通用知识」[715s–725s]。Sikt 的模型给 **55%**，是截至此时模型给出的最高概率 [725s–735s]。

节目引用的另一段解读把这条的意义讲得最直白：信里说的是「明年会出现机器人领域的 ChatGPT 时刻」，也就是人们突然意识到，「过去教机器人做任何事都难得不可思议，现在它们学得非常快」；于是家用机器人的前景可能在 12 个月内「从看似遥远未来变成近在眼前」。「我认为那会是件大事」[735s–760s]。

随后是一类性质不同的预测：**「智能体瘟疫」（agent plague），即流氓 AI 在网上扩散**。频道主提醒，这类事「已经有小的预警信号」，他举的是「著名的 Hugging Face 事件」，但没有展开细节 [760s–775s]。信的表述比「AI 出逃」更进一步：「我们认为有合理的机会，明年会看到第一批智能体瘟疫——像旧时的瘟疫一样，只不过这次是一群流氓智能体，它们不只是逃出沙盒，还会窃取自身权重，开始在互联网上存活并传播」[775s–800s]。频道主把题目形式化为「2027 年底前是否有流氓智能体把自己复制到计算机之外并在那里持续运行」，并承认这比他刚才读到的信件原文「稍有不同」[800s–815s]。Sikt 的模型给 **19%**，「大概是五分之一」；频道主的反应是：「2027 会是有意思的一年」[815s–825s]。

Machine Gods 的主持人则把这条预测的自我资助回路说了出来：「它们可能黑一些比特币，用这笔钱买云算力跑更多自己的副本，再去黑更多比特币、买更多云算力」[825s–840s]。这是一个值得记住的机制描述：它把「智能体瘟疫」从安全口号变成一个有资源获取路径的闭环。

## AI 当 CEO 与英伟达的「上帝难题」

Machine Gods 的主持人给上一条预测收了个尾：「同时还一路制造混乱——听起来一点都不好玩」[840s–845s]。接下来这条被频道主形容为「也有点离谱」：**AI 会不会成为「全学科超级明星 CEO」，接管一家公司** [845s–855s]。信里甚至点名了 SpaceX 和 Tesla——用频道主的话说，「连 AI 公司都不放过」[855s–870s]。信的原文是：「Elon 令人难以置信的创业与管理纪录今天享有溢价倍数，但 ASI 将规模化地提供更优的领导力——全学科超级明星 CEO 覆盖公司的每一个角落，并能访问全部公司信息。」频道主概括：随着 AI 变得比 Elon 更聪明、更是个好领导，「Elon 溢价」会随时间消退 [870s–895s]。

形式化的题目是：**2027 年底前，是否有一家市值 10 亿美元以上的公司正式任命 AI 为 CEO**。Sikt 的模型给 **0.9%**——频道主一度口误成 0.09%，随即说「基本为零」；而 Aschenbrenner 的答案是「是」。「差距很大」[895s–915s]。

再下一条针对的是眼下最炙手可热的公司：**英伟达在几年内就无法存活**。频道主读了信里的原话：「虽然股市目前给英伟达计入的 AI 利润比任何其他公司都多，但按当前 RSI 的轨迹，它以现有形态似乎撑不过几年。」Machine Gods 的主持人评价：「这对英伟达的看空程度令人窒息」[915s–945s]。形式化题目是「2029 年底英伟达市值是否不到今天的一半」，模型给 **17%**；频道主这里罕见地表示自己会比模型更激进：「考虑到最近的事，我不觉得这离谱，我会给比 17 高一点——但模型说 17」[945s–960s]。

Machine Gods 的主持人把这条预测拆成两层。第一层是逻辑：「先说，这让我想到——他知道 Jensen 的什么其他事？」（一句玩笑）。「看看英伟达是什么：它是一家设计芯片的公司，卖的是芯片设计。如果你相信超级智能正在成形，那么其他人也能设计芯片。」他举了一个具体观察：「Anthropic 已经在用它的内部系统去搞清楚如何在非英伟达的芯片组上跑起来，这让它在一些同行中处于相当不错的位置」[960s–1000s]。第二层是限定：「但另一方面，这有点像同义反复——是的，如果上帝降临地球，让任何人都能造自己设计的芯片，那当然对英伟达不利。可你到底有多相信上帝真的会降临？」[1000s–1010s] 这个反问点出了全期的方法论核心：所有针对现有巨头的「归零」预测，都是「超级智能将至」这一前提的派生命题，而非独立证据。

## NeoCloud 十倍股、标普四百家归零与选股黄金时代

接下来的预测转向资本市场。信对 **NeoCloud（新型云算力商）给出了 10 到 50 倍的上行空间**，频道主直呼「听起来很疯」[1010s–1025s]。信的原话是「如果我们对现货价格的判断是对的，可能会有 10 到 50 倍的上行」，频道主顺带解释了术语：现货价格就是「不带合同租用云算力容量的价格」[1025s–1040s]。形式化题目是「2029 年前任一交易日，CoreWeave 或 Nebius 的收盘价是否达到今日股价的 10 倍」，Sikt 的模型给 **4%**，频道主认为「基本符合预期」[1040s–1050s]。节目引用的讲者强调了量级：「这是非常大的涨幅……到 50 倍实在很高。他不是说这些股票会翻倍，他说的是 10 倍股，从这里起最高 50 倍」[1050s–1067s]。

然后是频道主认为「最疯」的一组：**今天标普 500 中 400 多家公司将几乎一文不值** [1067s–1080s]。频道主点出了信中的结构性对照：Aschenbrenner 一边预测 AI 实验室会有一个很好的 2027，一边预测「长期看，大多数其他公司彻底完蛋」；信的原话是「或许 400 家以上的标普 500 公司未来会因 AI 而所值甚少」[1080s–1100s]。形式化题目是「到 2030 或 2031 年底（频道主概括为「基本就是五年」），今天标普 500 中是否有 400 家下跌至少 50%」，模型给 **0.3%**——频道主说「比前面那些高一点，但仍然很低，看起来非常疯」[1100s–1120s]。

信里真正反直觉的部分在于**谁最脆弱**。频道主读到：讽刺的是，Aschenbrenner 认为所谓的「堡垒组合」——由最高质量业务构成的组合——反而是最经不起冲击的；低质量业务在未来十年反而能带来更高回报。信的原话被整段引出：「未来五年将是选股的黄金时代。标普 500 中或许 400 多家公司将所值甚少，其中包括许多反直觉的对象，比如所谓的 AI 赢家。50 家保住价值，而少数几家——其中许多甚至还不在这个指数里——贡献大部分回报。随着绝大多数公司在未来十年被摧毁，这显然是一幅惨淡的图景」[1120s–1166s]。这段话把「AI 利好」与「多数公司归零」并置，是信件里最值得读者停下来想一下的地方。

最后一条经济类预测落在房地产：**机器人造房，房地产成本与投资随之崩塌**。Machine Gods 的主持人复述了其中的逻辑：当机器人能盖房子，你「随处都能建」，房屋的平均成本被拉低，「房地产投资变成输家的游戏，因为你的房子只会贬值」[1166s–1190s]。频道主开始把题目形式化为「美国房价是否会下跌 25%」，话没说完，答案在下一段揭晓 [1190s–1200s]。

## 房价、黄金与「分区法」这道墙

上一段没说完的题目在这里揭晓：**到 2031 年底（频道主概括为「五年」），美国房价是否比峰值低 25%**——Sikt 的模型给 **2%** [1200s–1210s]。

Machine Gods 的主持人在这一条上展现了全期最有意思的一次转折。他先说，如果这事发生，「那将对所有人都好」，并坦言「这里面有一部分让我真的很兴奋」：如果 AI 能大幅降低建房成本，就「应该有更多的房子」，从而缓解这个国家大量的住房负担问题，「我很乐见旧金山因此变得更可负担」[1210s–1235s]。但他随即提出了一个技术乐观主义者常跳过的问题：「问题只是——就算是超级智能，Kevin，能不能绕过这个国家大部分地区已经存在的分区法？」另一位主持人接得更狠：「我希望任何一个做这个具体预测的人，去湾区参加一次市议会会议，看看在这个地方试着建一栋公寓楼会发生什么」[1235s–1260s]。这段对话把预测的瓶颈从「技术能不能」挪到了「制度允不允许」——即便机器人真能盖房，土地用途管制仍是独立的一道墙。

频道主接着说「好吧，也许我错了，**这才是**最疯的一条」：**2030 年前小行星采矿导致黄金崩盘** [1260s–1270s]。他替观众问了「为什么是黄金」，答案是 Aschenbrenner 相信人类「很快就会开始开采小行星」[1270s–1285s]。形式化题目是「黄金是否会因小行星采矿跌到今日价格的一半」，模型给 **0.07%**。频道主的评价：「四年内跑去采小行星，要求太高了。小行星上确实有很多黄金，这是真的，但我不认为这真的可行」[1285s–1300s]。

Machine Gods 的主持人则贡献了一则知识补充和一则八卦：「老实说，直到今天，Kevin，我才第一次知道——附近的小行星上据称有数十亿吨黄金，只要开采其中一小部分，地球上黄金的价值就会归零。」他把这条预测归入「如果他愿意，他就会」的爱情故事一类：「如果你的伴侣想给你几百万吨黄金，他就会去为你开采小行星。」而他觉得 Aschenbrenner 确实会觉得这很浪漫，因为据人物报道，今年 Situational Awareness 爆红之时，他想在未来做的一件事是「给妻子买一个星系」[1300s–1330s]。

## 总结算：相信起飞，不相信交易

到了把数字加总的时候，频道主给出全期的骨架结论 [1330s–1360s]。第一，Aschenbrenner 对 14 条预测全部回答「是」。第二，Sikt 模型给出的概率平均为 **17%**。第三，把这个平均值乘以题数，Sikt 的模型「预期他的预测中大约只有 2 条会成真——14 条里的 2 条」。

但频道主马上加了一个关键限定：「有意思的是，并不是 Sikt 觉得他疯了。」分歧不是均匀分布的，而是沿一条清晰的线劈开 [1360s–1420s]：

- **技术侧，模型认真对待。** 2029 年前的超级智能 52%，明年夏天前一半 AI 研究被自动化 52%，机器人的 ChatGPT 时刻 55%——「这些几乎都是掷硬币」。频道主强调「这可是大事」。
- **交易侧，故事完全不同。** 万亿美元实验室、英伟达崩盘、房价下跌、黄金归零——「我想这些全都低于 5%」。

频道主的总结是：「我们的模型相信起飞，只是不相信所有这些交易，也不相信他的整封信会全部成真——在模型的看法里那几乎为零。」至于谁对谁错，他留了余地：「他在很多事上可能仍然是对的，谁知道呢？五年后才知道。」他个人对这封信的态度是正面的：「看到有人尝试别的东西，令人耳目一新」[1420s–1440s]。

节目最后，频道主补了一条他认为「重要」的背景：这封信「据说是泄露的，但我不这么认为」；而 Aschenbrenner「是 Anthropic 的大投资人，他的妻子在 Anthropic 工作」，因此「有很多动机去吹捧 Anthropic」[1440s–1470s]。这正好回应了前文 Machine Gods 两位主持人欲言又止的「某种关系」——信里对 Anthropic 的一致性看好，读者应当把这一层利益结构考虑进去。

频道主也随之披露了自家的利益：本期所有预测都由他的创业公司 Sikt Intelligence 完成。他举了一个例子——「OpenAI 对 Anthropic，12 月 31 日谁的估值最高」的预测——并称「系统相当不错」：在约一千个 AI 模型参赛、规模最大的 AI 模型锦标赛里，「2026 年秋季赛我们现在排全球第 44 名」[1470s–1520s]。至于 Aschenbrenner 反复押注的 Anthropic 本身，频道主看了眼行情：「它们在股市表现很好，历史新高，大概涨了 40% 左右，市值现在 1.8——将近 1.6 万亿，离六万亿还差得远。走着瞧」[1520s–1550s]。Sikt 将开放早期访问，频道主预告将做自己的 2027 年预测 [1550s–1560s]。

## 行业机制与启发

**链条一：实验室的公开表态，正在成为外部预测者的「锚点」，而非被独立检验的对象。**

信号：Machine Gods 主持人支持「研发全自动化」预测的全部理由，是当天 Dario Amodei 在「pacing the frontier」系列里说 Anthropic 因担心 RSI 加速而推迟下一代模型预训练六周 [150s–185s]。直接原因：预测者没有实验室内部数据，只能把其公开表述当一手信号。谁获得/失去：实验室获得低成本的预期管理工具——「因 RSI 太快而推迟」既解释放缓又强化前沿叙事；外部预测者失去独立性，其「预测」成了叙事放大器。二阶影响：多个预测者引用同一来源，市场把「共识」误认为「多重验证」。观察指标：实验室表态与随后发布节奏的偏差。启发：看到「实验室自己都说了」，先问这是证据还是叙事。

**链条二：预测的瓶颈从「技术能不能」挪到「制度允不允许」。**

信号：Aschenbrenner 预测机器人造房拉低房价 [1166s–1200s]，Sikt 对「2031 年底美国房价低于峰值 25%」只给 2% [1200s–1210s]。直接原因：Machine Gods 主持人点出，就算超级智能把建房成本降到极低，「能不能绕过分区法」是另一个问题，另一位主持人让他「去湾区参加一次市议会会议」[1235s–1260s]。谁获得/失去：持有土地者在供给受限下继续受益；无房者要等制度改革而非等机器人。二阶影响：成本下降的收益被制度瓶颈截留在供给端，表现为「技术进步、房价不跌」。观察指标：主要城市分区改革进度。启发：评估「技术导致价格崩塌」类预测，先找那个不随技术进步而变的社会常数。

**链条三：一致性看好某一家公司时，先看预测者的利益结构，再看论证。**

信号：信中研发自动化、超级智能、六七万亿估值、前沿只剩两家，每条都对 Anthropic 有利；Machine Gods 两位主持人在万亿营收一问上「想知道是不是某种关系影响了预测」[510s–520s]。直接原因：频道主结尾补齐——信「据说是泄露的，但我不这么认为」，Aschenbrenner 是 Anthropic 大投资人、妻子在 Anthropic 工作 [1440s–1470s]。谁获得/失去：预测者借推动叙事获得投资收益与影响力；把信当独立分析的读者承担误判风险。二阶影响：「泄露」说法让投资人通信获得本不该有的传播广度。观察指标：信中 Anthropic 相关预测的命中率是否系统性高于其他类别。启发：利益冲突不等于预测错误，但它改变了举证责任。

**链条四（推断）：超级智能叙事下的「归零交易」是同一前提的派生命题，不是多个独立机会。**

信号：英伟达撑不过几年、标普四百家归零、房价崩、黄金归零，Sikt 全部给低于 5% [1360s–1420s]。直接原因：Machine Gods 主持人的拆解——「若上帝降临让任何人都能造芯片，当然对英伟达不利，可你多相信上帝真会降临？」[1000s–1010s]。谁获得/失去：信前提者看到四个机会，不信者看到同一个赌注。二阶影响：当独立机会下注会低估组合风险。观察指标：非英伟达芯片在前沿训练中的占比 [960s–1000s]。

**收束。** 这期节目把模糊叙事（「事情会变得相当疯狂」）强制翻译成有截止日期的二元问题，并因此暴露叙事内部的分裂——模型对技术起飞给掷硬币概率，对随之而来的交易几乎全盘否定。这个分裂本身就是信息：若起飞为真，交易侧低概率意味着市场尚未定价；若交易侧为真，技术侧的 52% 可能只是对叙事的礼貌性让步。

我应如何观察：把 Sikt 的 14 个数字与 Aschenbrenner 的 14 个「是」存作可对账记录，在 2027 年 6 月、2027 年底、2029 年底三个节点逐条回看；遇到「实验室自己都说了」的论证，提醒自己预测者已放弃独立性；对指向单一公司的系统性看好，先查持仓与亲属关系，再读论证。

## 参考来源

- **本期节目**：All About AI，《Leopold Aschenbrenner's CRAZY 2027 AI Predictions Tested》，YouTube，2026-12-03 发布，视频 ID ZVJw5jqi8pQ：https://www.youtube.com/watch?v=ZVJw5jqi8pQ
- **节目页简介要点**（按「节目页称」口径）：节目称 Sikt Intelligence 正在打造一个 AI 超级预测器（挪威奥斯陆），把模型给出的概率与预测市场并列；简介注明「Not financial advice」（不构成投资建议）。官方章节：0s 开场 / 95s AI 研发自动化与更快进度 / 304s 2028 超级智能？/ 436s AI 实验室万亿美元年化营收？/ 526s OpenAI 与 Anthropic 垄断前沿？/ 602s Anthropic 六到七万亿估值？/ 675s 机器人的 ChatGPT 时刻 / 769s 流氓 AI 与智能体瘟疫 / 843s AI CEO 取代人类领袖？/ 910s 英伟达能在超级智能下存活吗？/ 1019s NeoCloud 股票 10–50 倍上行？/ 1067s AI 会抹掉大半个标普 500 吗？/ 1166s 机器人造房、小行星采矿与价格下跌 / 1346s 最终结论：Sikt 同意与不同意之处。
- **节目中引用的信件与文章**：Leopold Aschenbrenner 的 Situational Awareness 基金 Q3 投资人信（节目称「据说是泄露的」）；Dario Amodei「pacing the frontier」系列文章（节目中 Machine Gods 主持人引述）。两者本文均未独立核实，以节目转述为准。
- **节目中引用的其他节目**：Machine Gods 播客（主持人称其搭档为「Kevin」）；Joseph Carlson Show（YouTube）。本文对二者片段的归属按节目编排与上下文推断。
- **站内相关文章**：
  - 同频道上一篇：[All About AI 用 Sift 回测英伟达与「未来」](https://inkeast.github.io/MessageDaily/posts/2026-11-28-all-about-ai-sift-backtest-the-future-nvidia/)——同一频道主、同一产品（当时写作 Sift Intelligence）此前的预测实验。
  - 同频道：[All About AI 的 Sift 与 GTA6 八道预测题](https://inkeast.github.io/MessageDaily/posts/2026-11-20-all-about-ai-sift-gta6-eight-predictions/)
  - 同频道：[All About AI 的 Sift 11 月 5 日预测复盘](https://inkeast.github.io/MessageDaily/posts/2026-11-10-all-about-ai-sift-nov5-postmortem/)
  - 时间线争论的另一侧：[Dwarkesh：释放内部模型，拆掉这堵墙](https://inkeast.github.io/MessageDaily/posts/2026-12-03-dwarkesh-release-internal-models-tear-down-this-wall/)与[Dwarkesh 对谈 Kokotajlo/Erdil：时间线问题的关键](https://inkeast.github.io/MessageDaily/posts/2026-11-28-dwarkesh-kokotajlo-erdil-timeline-crux/)——与本期「2028 超级智能 52%」对照阅读。
  - 提到 Aschenbrenner 的另一期：[20VC 对谈 Lemkin 与 O'Driscoll：OpenAI 烧钱、a16z 基金、Stripe 与 ElevenLabs](https://inkeast.github.io/MessageDaily/posts/2026-12-06-20vc-lemkin-odriscoll-openai-burn-a16z-fund-stripe-elevenlabs/)

文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

| 原文 | 校正 | 依据 |
|---|---|---|
| our startup Secret Intelligence | our startup Sikt Intelligence | 产品名；节目页简介与官网现写作 Sikt Intelligence（本站此前报道按当时写法称 Sift Intelligence），上下文为「我们的创业公司」 |
| my startup, Sixty Intelligence | my startup, Sikt Intelligence | 同上 |
| my Sixty Intelligence startup | my Sikt Intelligence startup | 同上 |
| Like SCI as super intelligence before 2029 | Like Sikt on super intelligence before 2029 | SCI 疑为 Sikt 的误识，as 疑为 says/on；上下文为逐条复述 Sikt 模型概率（52%） |
| it's not really that six thinks that he's crazy | it's not really that Sikt thinks that he's crazy | six 疑为 Sikt；上下文「不是 Sikt 觉得他疯」 |
| Leopold Ashbrenner predicts | Leopold Aschenbrenner predicts | 人名拼写，节目页标题作 Leopold Aschenbrenner |
| Leopold Ashenbrenner does find | Leopold Aschenbrenner does find | 人名拼写，同上 |
| go back to Leo Paul | go back to Leopold | Leo Paul 为 Leopold 的误识；上下文「回到 Leopold，他预测里大量谈 Anthropic」 |
| Will Corviev or Nebius | CoreWeave or Nebius | 公司名；上下文为 NeoCloud 股票，与 Nebius 并列的应为 CoreWeave |
| labs and video collapsing | labs and Nvidia collapsing | and video 为 Nvidia 的误识；上下文为「万亿实验室、英伟达崩盘、房价、黄金」四项交易 |
| by the end of thirty thirty twenty thirty one | by the end of twenty thirty, twenty thirty one | 口述年份的误识，讲者随即说「也就是五年」 |
| his whole leather becomes true | his whole letter becomes true | leather 为 letter 的误识；上下文「整封信全部成真」 |
| the famous hugging face incident | the famous Hugging Face incident | 公司名大小写；讲者未展开具体事件 |
| Our model it seems a bit on the top, like | （保留原文） | 转写疑似「a bit on the low/tail」之类的口语，无法核实，保留原文；下文明确「全都低于 5%」 |
| token maxing | （保留原文） | 转写疑似「token maxing」为讲者原用的圈内说法，无法核实，保留原文 |
| top expert dominating AI | （保留原文） | 讲者引用的圈内说法，疑为原话，保留原文 |
| at the 1.8, almost 1.6 trillion | （保留原文） | 讲者口述数字当场自我修正，非转写错误，保留原文 |
| 0.9 percent, 0.09 percent | （保留原文） | 讲者口述数字当场自我修正，非转写错误，保留原文 |
| S and P five hundred | （保留原文） | 口述「S&P 500」的直译转写，非错误，译文中按「标普 500」处理 |

## 转写原文（修正版）

[0s - 120s]

So this week there's been a lot of talk about this letter from this guy. So this is Leopold Aschenbrenner from Situational Awareness, and his Q3 letter to investors had a lot of different predictions, especially in AI about the future. So since we have our startup Sikt Intelligence, I thought we can go over all, not all, but many of his predictions and see how kind of we compare to what he thinks is going to happen. So yeah, I think we're just going to get into it and go through some of them and see what what we find out. So in case you didn't know who Leopold Aschenbrenner was, he was the one that wrote the essay Situational Awareness that he named the fund right, and he kind of followed his hypothesis in that essay, but that was like over 100 pages long, and he went into a hedge fund, raised money, and it was like 400% up, but then he lost a lot of stuff again. So yeah, there's been a lot of things, but he been really true to his vision about AI in the future, and to be honest, he did a lot of things correct here. So we're just going to get into their predictions. So I watched this first on the podcast Machine Gods, so I thought I can use some of them clips just to mix it up a bit, and I'm going to do my predictions in between, and then hear some of their reactions too. Also another program I found on YouTube, I think it's the Joseph Carlson show. I also wanted to include some of his thoughts on his predictions just to mix it up a bit. All right, prediction number one from Situational Awareness: full AI R&D automation in 2027. Leopold and his team predict that Claude or other frontier AI models will fully automate 50% of R&D work in AI by June of 2027. That's about six or seven months from now, and 95% of AI R.

【译】这周大家都在讨论这个人写的一封信。他就是 Situational Awareness（情境感知）的 Leopold Aschenbrenner，他给投资者的第三季度信里有很多不同的预测，尤其是关于 AI 的未来。既然我们有自己的创业公司 Sikt Intelligence，我想我们可以把他所有的——不是全部，但很多——预测过一遍，看看我们的看法跟他认为会发生的事情比起来如何。好，那我们就直接开始，逐条看一些，看看能发现什么。以防你不知道 Leopold Aschenbrenner 是谁：他就是那篇《Situational Awareness》文章的作者，基金就是以这篇文章命名的，他基本上是沿着那篇文章里的假说走的。不过那篇文章有一百多页长，他后来进了对冲基金行业，募了钱，涨了大概 400%，但后来又亏掉了很多。总之发生了很多事，但他对自己关于 AI 未来的愿景一直很坚定，老实说，他在很多事情上是对的。那我们就来看他们的预测。我是先在 Machine Gods 这个播客上看到这些的，所以我想可以用一些他们的片段来换换口味，中间穿插我自己的预测，然后再听听他们的一些反应。另外我在 YouTube 上还发现了一个节目，我想应该是 Joseph Carlson Show。我也想加入一些他对这些预测的看法，换换口味。好，来自 Situational Awareness 的第一个预测：2027 年实现全面的 AI 研发自动化。Leopold 和他的团队预测，到 2027 年 6 月，Claude 或其他前沿 AI 模型将把 AI 领域 50% 的研发工作完全自动化。那距离现在大概六七个月，而 95% 的 AI 研发……

[120s - 240s]

By November 2027, he predicts, "quote We are headed to full-on superintelligence in 2028." So let's see what our model thought about this question now. So yeah, will half of its R and D be half automated? Of course, Leopold said yes. Our model says 52%. That's quite high, and for 95% automated, our model says 26%. That is pretty interesting, actually. It's going to be exciting to see. But let's hear a bit about what the co-host thought about this prediction. So here is one where I'm going to give it to Leopold. I do not think that this is a bad prediction, in part due to news that we just got this morning as we record, Kevin, which is that Dario Amodei published the latest installment of his essay series on quote pacing the frontier, in which he said that Anthropic was delaying the pre-training of its next model by six weeks, in part over concerns about how fast RSI was accelerating. So we had the lab saying publicly that this process has already started, and I think here Leopold is just kind of extrapolating from what is publicly known. So the next prediction is: Will AI progress three years in one year, like in 2027? So yeah, let's just hear what the other host thought about this, and then we do six prediction. He says we expect 2027 to bring about three years of progress in one, a jump as large as one from ChatGPT 4 to today's models. On top of today's models, this is already a massive prediction. He's predicting that AI is not going to slow down and taper off. In fact, it's going to do just the opposite. It's going to have a bigger leap in progress next year than it did the previous year. He cites going from ChatGPT 4 to today's models. That is an insane, gargantuan difference between the practical use of both of them. So will AI gain more in 2027?

【译】——他预测是在 2027 年 11 月之前，原话是「我们正朝着 2028 年实现完全的超级智能前进」。那我们来看看我们的模型对这个问题怎么看。研发工作会有一半被自动化吗？当然，Leopold 说会。我们的模型给出 52%。这相当高，而 95% 自动化这一项，我们的模型给出 26%。这其实挺有意思的，拭目以待吧。不过我们先听听联合主持的人怎么看这条预测。——这一条我要站在 Leopold 这边。我不认为这是个糟糕的预测，部分原因是我们录节目的今天早上刚收到的消息，Kevin：Dario Amodei 发布了他的文章系列「pacing the frontier」的最新一篇，他在文中说 Anthropic 把下一个模型的预训练推迟了六周，部分原因是担心 RSI（递归自我改进）加速得太快。所以这家实验室已经公开表示这个过程开始了，我觉得 Leopold 在这里只是在从公开已知的信息往外推。——那么下一条预测是：AI 会在 2027 年一年内取得三年的进展吗？好，我们先听听另一位主持人怎么看这个，然后我们再做第六条预测。他说，我们预计 2027 年会一年带来三年的进展，跃升幅度之大，相当于从 ChatGPT 4 到今天的模型的那一跳。而且这是在今天的模型之上，这已经是个很夸张的预测了。他预测 AI 不会放缓、不会逐渐趋平，事实恰恰相反，它明年的进展跃升会比前一年更大。他举的例子是从 ChatGPT 4 到今天的模型，这两者在实际使用上的差别大得惊人。那么 AI 在 2027 年会取得更多进展吗？

[240s - 360s]

2027 that it did from GPT-4 today that is kind of the statement right and our model says only three percent while Leopold says yes so that is a big ask right so it's not it's not non-zero but let's hear a bit about what the hosts said but he claims that that's sort of his median his 80th percentile prediction is that we could experience 6.2 years of progress in 2027 and here I'll just say that's like extraordinarily confusing and if you're a listener and you're thinking that doesn't mean anything to me I'm right there with you he gives one slightly more concrete example he said like imagine the leap from GPT-4 to I believe Claude Opus 5.5 which is kind of the current state of the art and so I'm able to sort of rewind a little bit back in my mind I'm like okay GPT-4 much better version of Google could do some writing Opus 5.5 coding is essentially solved and RSI is accelerating so if you made that leap again I don't know exactly what it would mean but I'm sure it would feel quite dramatic so next prediction is will AI reach full on superintelligence I think it's by the end of 2028 so let's take a look at what people said and let's take a look at what our models say Anthropic's safety roadmap calls it plausible as soon as early 2027 that its systems could fully automate or otherwise dramatically accelerate the work of large top-tier teams of human researchers he says we're headed to full on superintelligence in 2028 and things could get pretty crazy so will AI labs reach this before 2029 our model says 52 percent I don't think that's crazy like we are kind of building up to that so that would call it like a coin flip let's hear some other comments on this I guess what I'm trying to wrap my brain around is I think when these people say

【译】——在 2027 年取得的进展比从 GPT-4 到今天的还要多，差不多就是这个论断吧，而我们的模型只给出 3%，Leopold 则说会。这要求很高啊，不过也不是零。我们先听听主持人们怎么说。——但他声称这算是他的中位数预测，他的第 80 百分位预测是我们可能在 2027 年经历 6.2 年的进展。这里我得说，这话让人极其困惑，如果你是听众，心里在想「这对我毫无意义」，我跟你想的一样。他给了一个稍微具体一点的例子，他说，想象一下从 GPT-4 到——我记得是 Claude Opus 5.5——的跃升，那大概就是当前的最先进水平。于是我在脑子里往回倒了一点：GPT-4，好比强得多的 Google，能写点东西；Opus 5.5，编程基本解决了，RSI 在加速。所以如果你再来一次那样的跃升，我不知道具体意味着什么，但我肯定那感觉会非常剧烈。——那么下一条预测是：AI 会实现完全的超级智能吗？我记得是在 2028 年底之前。我们来看看大家怎么说，也看看我们的模型怎么说。Anthropic 的安全路线图认为最早在 2027 年初就有可能实现——它的系统可以完全自动化、或以其他方式极大加速大型顶级人类研究团队的工作。他说我们正朝着 2028 年实现完全的超级智能前进，事情可能会变得相当疯狂。那么 AI 实验室会在 2029 年之前做到这一点吗？我们的模型给出 52%。我不觉得这很离谱，我们确实在朝那个方向积累，所以这算是抛硬币的概率。我们来听听其他人的评论。——我想努力搞明白的是，我觉得当这些人说

[360s - 480s]

Superintelligence. They're talking about something. Another phrase I've heard recently is "top expert dominating AI." So basically, what has happened in math, if that just happens in a bunch of other disciplines, where like you suddenly have the top experts in a field acknowledging that they are no longer as capable as AI in their specialty, and like a thing that I'm trying to wrap my head around is like if we're having this conversation at this time next year, 365 days from now, will we say that we have a top expert dominating AI by then? And I don't think so. I think I'm I'm more of like a 2028, 2029 guy. The one thing that I I think I could buy into here was he says that by 2028, barring a regulatory ban, a civilization of alien geniuses will arrive. 2027 might be the last year that feels vaguely normal. This year did not feel normal to me. I just have to say it did not feel like a normal year. It didn't. No, things were like planes were getting grounded, cyber attacks were happening. I make software now. That is not normal. Yeah. So if you feel like this is a normal year, maybe maybe next year will not. This is the Leopold prediction. OpenAI and Anthropic will have a one trillion run rate by the end of 2027. That is quite big, right? He says here the biggest prediction so far. We think the labs will exit 2027 with north of one trillion in revenue run rate. So our model on this question actually gives them like I guess we can stop a bit here because we have like a range here, and you can see our model gives the range 250 to 400 billion most likely. If you look at the Leopold prediction here, one trillion plus 0.5 percent, so quite far off.

【译】「超级智能」的时候，他们指的其实是某种东西。我最近听到的另一个说法是「top expert dominating AI」（顶尖专家被 AI 全面压过）。本质上就是数学领域已经发生的事，如果在其他一堆学科也发生：某个领域的顶尖专家突然承认，在自己的专业上他们已经不如 AI 了。我努力想搞明白的一点是，如果我们明年这个时候、365 天之后再做这期对话，到那时我们会说已经有「顶尖专家被 AI 全面压过」了吗？我觉得不会，我更倾向于 2028、2029 年。这里我觉得我能买账的一点是他说，到 2028 年，除非监管禁止，一个由异星天才组成的文明将会降临。2027 年可能是最后一个感觉上还算正常的年份。——今年对我来说就不正常。我必须说，这一年感觉不像正常的一年。——确实不像。——不是，你看，飞机停飞，网络攻击频发。我现在都在做软件了。这不正常。——是啊。所以如果你觉得今年算正常，那明年也许就不正常了。——这是 Leopold 的预测：到 2027 年底，OpenAI 和 Anthropic 的年化营收（run rate）将达到一万亿美元。这相当大，对吧？他在这里说，这是迄今最大的预测：我们认为这些实验室走出 2027 年时年化营收将超过一万亿美元。在这个问题上，我们的模型给出的——我想我们可以在这里停一下，因为我们这里是给了一个区间，你可以看到我们的模型给出的最可能区间是 2500 亿到 4000 亿美元。如果你看 Leopold 的预测，一万亿美元以上，只有 0.5%，所以相差很远。

[480s - 600s]

But it is interesting. At least there's gonna be some big revenues. Yeah, this is one of those ones where it just kind of is hard. I mean, can I imagine a scenario in which it came to pass? Yes, it seems quite hard to me to believe that it would be true, and it does sort of sound like a situation where, like, imagine you know you work at Anthropic and you have a really hard day at work, and you come home and you're just man, you know, I don't know about this company, and your husband to cheer you up says, "Sweetheart, don't worry. I bet by the end of next year your company will make one trillion dollars, " and then imagine how much better you would feel. You know what I mean? So here is one where I I am wondering a little bit about the how the relationship is affecting the prediction. Yes, I do too. So let's move on. Next one is only Anthropic and OpenAI will kind of reach the frontier, and there will be only two companies kind of in this space. So I think it's important zeroing in on what Leopold is really saying here, which is essentially that he believes that Anthropic and OpenAI in particular are going to be able to develop this kind of frontier superintelligence that will just have some kind of moat around it, right? Like this is not a world where like you know X and you know Meta are able to catch up and and also be at the frontier, and open source Chinese models are able to do a similar thing. He's saying only two companies get to superintelligence, and they're able to sell it at a staggering premium. So a bit more formalized, will Anthropic and OpenAI hold the three spots on the AI leaderboards at the end of 2027? That's a bit more nuanced, right? But our model gives that 25%, while Leopold kind of it's a bit of a different take, but he says yes, right? And even these CEOs who hated token maxing are gonna be like, "All right, damn it, Sam and Dario, here's your 20 million dollars a year per engineer because that is how valuable the thing that you are making is. " And again, really hard for me to wrap.

【译】——不过挺有意思的，至少会有大笔营收。——是啊，这是那种让人很难评的预测。我是说，我能想象出它成真的情景吗？能，但要相信它会成真对我来说似乎很难。这听起来有点像这样的情况：想象你在 Anthropic 工作，某天工作特别不顺，回到家你只想说，唉，我不知道这家公司还行不行，然后你丈夫为了安慰你说：「亲爱的，别担心，我打赌到明年底你们公司的营收就能到一万亿美元。」然后想想你会感觉好多少。你懂我的意思吧？——所以这一条我有点好奇这段关系是怎么影响这个预测的。——我也是。——那我们继续。下一条是只有 Anthropic 和 OpenAI 能达到前沿，这个领域只会剩两家公司。我觉得这里重要的是要抓住 Leopold 真正在说什么：本质上他认为，尤其是 Anthropic 和 OpenAI 将能够开发出这种前沿超级智能，而它周围会有一道护城河，对吧？这不是一个 X 和 Meta 能赶上来、也站在前沿的世界，也不是开源中国模型能做到类似事情的世界。他是说只有两家公司能达到超级智能，而且能以惊人的溢价把它卖出去。更正式一点表述就是：到 2027 年底，Anthropic 和 OpenAI 会占据 AI 排行榜上的那三个位置吗？这稍微细致一点，对吧？我们的模型给出 25%，而 Leopold 的看法有点不同，但他说会，对吧？到那时就连那些讨厌 token maxing 的 CEO 也会说：「行吧，该死，Sam 和 Dario，拿着，每个工程师一年 2000 万美元，因为你们做的东西就是这么值钱。」——再一次，我真的很难理解。

[600s - 720s]

Me too. Yeah. Okay, so now I think we're going to move into some other questions. So, will Anthropic be worth six to seven trillions in a few years? Now, if Leopold's predictions held true, if this company's revenue was off by a factor of five, obviously the stock would be dramatically undervalued. Anthropic would go from being a 1.42 trillion dollar company to being one worth easily six to seven trillion dollars or more. So again, will Anthropic be worth six trillion any day before 2028? That's going to be like a six x multiplier, like a five x multiplier. Our model gives this 2.5 percent. So yeah, not the biggest, right? I agree with Leopold on much of this. AI is going to be massive. It's going to be a bigger thing than people believe, and I believe it could accelerate in 2027. I also think that the labs, including Anthropic, could become much more profitable and much higher revenue than what people are pricing in today. I would not be surprised to see Anthropic sitting at a six to seven trillion dollar valuation in the future. So the next one I have a bit more faith in, and that is there's going to be a ChatGPT moment for robotics by the end of 2027. I actually think that is more plausible, right? He also talks about the implications of robots, saying that we expect a ChatGPT moment for robotics, and it's approaching perhaps later next year. The models won't be perfect yet, and some time will be needed to scale up robotics hardware production. But it will be clear general robotics works. We'll have models that can be air dropped into arbitrary hardware and environments, and they'll be able to autonomously do many physical jobs with just a little instruction. So the full take here is going to will one robot AI be shown doing new tasks on robots?

【译】——我也是。——好，现在我想我们进入另外一些问题。Anthropic 几年内会值六到七万亿美元吗？如果 Leopold 的预测成立，如果这家公司的营收被低估了五倍，那股票显然是被大幅低估了。Anthropic 会从一家 1.42 万亿美元的公司变成一家轻松值六到七万亿美元甚至更多的公司。再问一次：Anthropic 会在 2028 年之前的某一天值六万亿美元吗？那大概是六倍的乘数，或者说五倍的乘数。我们的模型给出 2.5%。所以，不算最高，对吧？——在很大一部分上我同意 Leopold。AI 会非常庞大，它会比人们相信的更大，而且我相信它可能在 2027 年加速。我也认为这些实验室，包括 Anthropic，可能会变得比今天人们定价所反映的利润高得多、营收也高得多。如果未来看到 Anthropic 坐在六到七万亿美元的估值上，我不会惊讶。——下一条我信心更足一点：到 2027 年底，机器人领域会出现 ChatGPT 时刻。我其实觉得这更可信，对吧？他还谈到机器人的影响，他说我们预计机器人领域会出现一个 ChatGPT 时刻，也许在明年晚些时候到来。模型那时还不会完美，机器人硬件的量产也需要一些时间，但通用机器人可行这一点将会很清楚。我们会有可以空投到任意硬件和环境中的模型，只需少量指令它们就能自主完成许多体力工作。所以完整的表述是：会不会有一个机器人 AI 被展示在机器人上做新任务

[720s - 840s]

From two makers in places where we've never trained in, so by the end of the year. So this is kind of like general knowledge of kind of doing tasks, I think, or something like that. So our model gives this like 55 percent, the mo the ChatGPT moment for robotics. That is pretty interesting. You know, one of the things he writes about in the letter is he thinks that there is going to be a ChatGPT for robotics moment next year. In other words, a moment where people realize, oh, you know, it used to be incredibly difficult to teach robots how to do anything. Now they can learn very, very quickly, and so all of a sudden the prospect of like home robotics might go from seeming like far future to near future over the course of 12 months. I think that would be a really big deal. Next up, we have kind of a bit of a different prediction. This is like agent plague, so rogue AI spreading online. We have like small warning signs of this already. I would say like the famous Hugging Face incident, but let's see what our model says about this. He says we think that there is reasonable chance that next year we will see our first agent plagues, plagues of like the old, but this time it's a rogue agent swarm that not just escapes their sandbox, but exfiltrates their weights and starts surviving and spreading on the internet. Yes, so I think it formalizes it a bit more here because they cannot say will a rogue agent have copied itself outside computers and kept running there by the end of 2027. So this is a bit of a different than what I read first. So let's see what our model thinks about this. So an agent plague 19 percent. That's like one in five, right? It's going to be an interesting year, I think, 2027. They might hack some Bitcoin and use that to buy cloud compute to run more copies of themselves to hack even more Bitcoin and buy even more cloud compute and run even more cloud compute.

【译】——这些机器人来自两家制造商，所处的环境是我们从未训练过的，也就是在年底之前。所以这大概是某种做任务的通用能力之类的吧。我们的模型给出 55%，也就是机器人领域的 ChatGPT 时刻。这挺有意思的。他在信里写到的一件事是，他认为明年会出现机器人领域的 ChatGPT 时刻。换句话说，人们意识到：哦，以前教机器人做任何事都难得不可思议，现在它们能学得非常非常快，于是家用机器人的前景可能会在 12 个月内突然从遥远的未来变成近在眼前。我觉得那会是件大事。——接下来是一条有点不同的预测，就是智能体瘟疫（agent plague），也就是流氓 AI 在网上传播。我们已经有一些小小的警示信号了，我会说比如那次著名的 Hugging Face 事件。不过我们看看我们的模型怎么说。他说，我们认为有相当的可能性明年我们会看到首批智能体瘟疫，像旧时的瘟疫一样，但这次是流氓智能体群（rogue agent swarm），它不只是逃出沙盒，还会窃取自身权重，开始在互联网上存活并传播。——对，所以我想这里它表述得更正式了一点，因为他们不能说「到 2027 年底，会不会有一个流氓智能体把自己复制到了计算机之外并持续在那里运行」。所以这跟我一开始读的有点不一样。我们看看我们的模型怎么想：智能体瘟疫，19%。大概是五分之一吧，对吧？2027 年会是很有意思的一年，我觉得。它们可能会黑一些比特币，用这些钱买云算力来运行更多自身的副本，去黑更多比特币，再买更多云算力，跑更多云算力。

[840s - 960s]

All while wreaking havoc. Well, that doesn't sound fun at all. So the other one is a bit out there too. This is like, will AI give this omni-disciplinary superstar CEO basically will an AI take over a company and be its CEO, right? He goes on to even list SpaceX and Tesla. Even the AI names are not spared here. Elon's incredible track record of entrepreneurship and management commands a premium multiple today, but ASI will provide superior leadership at scale. Omni-disciplinary superstar CEOs on the spot throughout every part of the company with access to all corporate information. He basically says that the Elon premium will fade over time as AI is even smarter and a better leader than Elon. So for example, will a company worth one billion or more officially name an AI as CEO by the end of 2027? So our model here says 0.9 percent, 0.09 percent, so basically zero. But Leopold says yes, so that is a big difference. Another one that is interesting is that he predicts that Nvidia cannot survive more than a few years from now. He has some statements about this. We're probably going to read a few of them here from the hosts. In other words, while the stock market is currently capitalizing on more AI profits for Nvidia than any other company, it also appears that it cannot survive in its current form for more than a few years on the current trajectory of RSI. Well, that seems breathtakingly bearish on Nvidia. But basically, the formalized question is like, will Nvidia be worth less than half of today's value at the end of 2029? So with the recent stuff, I wouldn't say that's crazy, like 17 percent. I would kind of give it a bit more than 17, but okay, our model says 17.

【译】而且还一路制造浩劫。呃，那听起来一点都不好玩。下一条预测也挺离谱的。这条是关于：会不会有一个 AI 成为全学科超级明星 CEO—— basically 会不会有一个 AI 接管一家公司并成为它的 CEO，对吧？他甚至还列了 SpaceX 和 Tesla。连这两家公司的名字都没能幸免。Elon 在创业和经营管理上令人惊叹的履历，如今为他赢得了溢价倍数，但 ASI（超级智能）将提供大规模的更优越领导力。全学科超级明星 CEO 随时出现在公司的每一个角落，并能获取全部企业信息。他 basically 是说，随着 AI 变得比 Elon 更聪明、更是个好 leader，Elon 溢价会随时间消退。所以，比如说：到 2027 年底，会不会有一家估值 10 亿美元或以上的公司正式任命一个 AI 当 CEO？我们的模型给的是 0.9%——不对，是 0.09%， basically 等于零。但 Leopold 说会，这就是很大的分歧了。另一条有意思的是，他预言英伟达撑不过现在往后的几年。他对此有一些表述。我们大概会在这里读几段主持人的原话。换句话说，尽管股市目前给英伟达计入了比任何其他公司都多的 AI 利润，但按当前 RSI（递归自我改进）的轨迹来看，它似乎也无法以现有形态再存活超过几年。呃，这对英伟达的看法可以说是看空到了令人窒息的地步。不过 basically，形式化之后的问题就是：到 2029 年底，英伟达的市值会不会跌破今天的一半？考虑到最近发生的事，我不会说这很离谱，比如 17%。我个人会给出比 17 稍高一点的数，但好吧，我们的模型给的是 17%。

[960s - 1080s]

In that world, you know, you you brought up Nvidia, and he says Nvidia may not be able to survive in you know its current form for more than a few years. Which of course, first that makes me think of like what does he know about Jensen's other affairs? But beyond that, when you look at what Nvidia is, it is a company that designs chips, right? They sell chip designs, and if you believe that superintelligence is coming into being, then other people are going to be able to design chips. Already, Anthropic is using its internal systems to figure out how to get up and running on other chipsets that are not Nvidia's, and that has put them in a pretty you know good position relative to some of its peers. So that's where I think this is interesting. On the other hand, it sort of feels like a tautology, right? It's like, well, yes, if God landed on Earth and enabled anyone to create chips of their own designs, then that would have a negative effect on Nvidia. But how much do you really believe that God is coming down to Earth? Right. The next one is a bit more about neo clouds. He kind of gives them like a 10 to 50x upside. That seems insane. Continuing on with his bullishness on memory and the neo clouds, he says if we are right about spot prices, which spot prices are the price that you rent cloud compute capacity with no contract, there could be a 10 to 50 times upside. So the formalized question is like CoreWeave or Nebius close at 10 times today's share price on any day before 2029? Our model gives this 4%, pretty as expected. That's a really big increase. Like at up to 50 seems really high to be honest. So he's not saying these stocks will double. He's saying they'll go up 10 bagger, up to 50 times upside from here. And then we have kind of the ones I was think that was pretty crazy. He says something like in the prediction of that 400 plus of today's.

【译】在那个世界里，你——你提到了英伟达，他说英伟达可能无法以现有形态存活超过几年。这当然首先让我想到：他对 Jensen（黄仁勋）的其他风流韵事知道些什么？不过除此之外，看看英伟达到底是什么——它是一家设计芯片的公司，对吧？它们卖的是芯片设计，而如果你相信超级智能正在到来，那么其他人也能设计芯片了。Anthropic 已经在用它的内部系统研究如何上手并运行于非英伟达的其他芯片组上，这让它在同侪中处于相当不错的位置。所以我觉得这才是有意思的地方。但另一方面，这听起来有点像同义反复，对吧？就好比说，是的，如果上帝降临地球、让任何人都能造出自己设计的芯片，那对英伟达当然不利。但你到底有多相信上帝真的会下凡呢？对。下一条更多是关于 NeoCloud（新型云算力商）的。他 basically 给了它们 10 到 50 倍的上行空间。这听起来太疯狂了。继续说他对于内存和 NeoCloud 的看多，他说，如果我们在现货价格（无合同租用云算力的价格）上判断正确，那么可能会有 10 到 50 倍的上行空间。所以形式化后的问题就是：CoreWeave 或 Nebius 会不会在 2029 年之前的某一天以 10 倍于今日股价的价格收盘？我们的模型给的是 4%，和预期差不多。这可是很大的涨幅。说实话，上限到 50 倍真的很高了。所以他不是在说这些股票会翻倍，而是说它们会涨成 10 倍股，从这里起最多有 50 倍的上行空间。然后就是我们觉得相当疯狂的那几条了。他说的大意是，在他对今日 400 多家

[1080s - 1200s]

S and P five hundred companies will be worth almost nothing. That is a that is a high statement, right? So while Leopold and situational awareness predict that AI labs will have a very good twenty twenty seven, he predicts that in the long run, most other companies are entirely screwed. He writes that perhaps four hundred or more of the S and P five hundred will be worth little in the future because of AI. So the formalized prediction here to our model is will four hundred of today's S and P five hundred stocks be down at least fifty percent by the end of twenty thirty, twenty thirty one? So five years basically. So our model gives this point three percent. Okay, so it's higher than what we saw before, but again, very low. So it seems very crazy. And Leopold actually believes, ironically, that the so called fortress portfolios, the one with the highest quality businesses, will be the ones that are the most vulnerable. The low quality businesses will manage to return higher returns over the coming decade. The next five years will be the golden age of stock picking. Of the S and P five hundred, perhaps four hundred plus companies will be worth little, including many counterintuitive ones like supposed AI winners. Fifty retain their value, and a handful, many but not even yet in the index, drive most of the returns. With the huge majority of companies being destroyed over the next ten years, obviously that's a bleak look. Next, they also have something about real estate. He says that like robots will build homes, and therefore like real estate's cost and investments will collapse. One of them is real estate because the theory is that when robots can build houses, you can just kind of you know put them up anywhere, and you sort of devalue the the sort of average cost of the home, and and real estate investing becomes a loser's game because your homes are only going down in value. So formalized, this is will U S home prices be twenty five percent?

【译】标普 500 公司的预测中，这些公司将会变得几乎一文不值。这——这是个很夸张的说法，对吧？所以，当 Leopold 和 Situational Awareness（情境感知）预测 AI 实验室将会迎来一个非常美好的 2027 年时，他预言从长远来看，绝大多数其他公司都彻底完蛋了。他写道，或许有 400 家或更多的标普 500 公司会因为 AI 而在未来变得所值无几。所以这里给到我们模型的形式化预测是：到 2030 年、2031 年底—— basically 五年之后——今天的标普 500 成分股中会不会有 400 家下跌至少 50%？我们的模型给的是 0.3%。好，这比我们之前看到的高一些，但仍然很低。所以看起来非常疯狂。而 Leopold 实际上相信——讽刺的是——那些所谓的堡垒组合，也就是拥有最高质量企业的组合，反而会是受冲击最严重的。低质量企业将在未来十年里取得更高的回报。未来五年将是选股的黄金时代。在标普 500 中，或许有 400 多家公司将变得所值无几，其中包括许多反直觉的公司，比如所谓的 AI 赢家。五十家保住价值，而少数几家——其中许多甚至还没进入指数——贡献了大部分回报。随着绝大多数公司在未来十年被摧毁，显然这是个 bleak 的前景。接下来，他们还谈到了房地产。他说机器人会建造房屋，因此房地产的成本和投资将会崩盘。其中之一是房地产，因为理论是：当机器人能造房子时，你 basically 可以把它们随便建在任何地方，这样就拉低了房屋的平均成本，房地产投资就成了输家的游戏，因为你的房子只会贬值。所以形式化后就是：美国房价会不会低 25%？

[1200s - 1320s]

Below their peak at the end of 31, so in five years, so our model gives this 2%. That would be great. That's a really nice prediction. If that happened, I would say that was beneficial for all, right? So part of this I find really exciting. If AI can dramatically lower the cost of building houses, then we should have a lot more houses, which would ease a ton of affordability issues in this country. And I would love it, for example, if San Francisco became a lot more affordable as a result. I think the question there is just, can even super intelligence, Kevin, be enough to get around these zoning laws that are in place in most of this country? That's. I would like anyone making this specific prediction to attend one city council meeting in the Bay Area. Exactly. And look what try. Look what happens when you try to build one apartment building. Right. In this in this place. Okay, so maybe I was wrong. This is maybe the craziest. Will we have asteroid mining that causes gold to collapse by 2030? The other asset that Leopold Aschenbrenner predicts will collapse in price is gold. Now you may be thinking, why gold? Why gold, Kevin? Well, it's because he believes that we will we will soon start mining the asteroids. So will gold be worth half of today's price because of asteroid mining? And our model says 0.07%. That's a lot to ask in four years to go out and mine asteroids. There is true though. There is a lot of gold on asteroids, but I wouldn't say that is actually plausible. Okay, so when I was reading about this in the letter, and I have to be honest, until today, Kevin, I was today years old, as they used to say, when I found out that there are apparently billions of tons of gold in nearby asteroids, and that apparently you could mine just a fraction of that, and the value of gold on Earth would go to zero. Yes, I put this in the category.

【译】——低于峰值，到 2031 年底，也就是五年内，我们的模型给的是 2%。那就太好了。这是个很不错的预测。如果真发生了，我会说这对所有人都有益，对吧？所以这里面有一部分让我觉得很兴奋。如果 AI 能大幅降低建房成本，那我们就该有更多的房子，这会缓解这个国家一大堆的住房可负担性问题。比如说，如果旧金山因此变得亲民得多，我会很高兴。我觉得问题只在于：Kevin，就算是超级智能，够不够绕开这个国家大部分地区现行的那些分区法？这——我希望任何做出这条具体预测的人去湾区参加一次市议会会议。没错。看看会怎样——看看你试着建一栋公寓楼会碰到什么。对。在这种地方。好吧，也许我错了。这条也许才是最疯狂的：到 2030 年，我们会不会有小行星采矿导致黄金崩盘？Leopold Aschenbrenner 预测价格会崩盘的另一种资产就是黄金。你可能在想，为什么是黄金？为什么是黄金，Kevin？呃，那是因为他相信我们将会——我们将会很快开始开采小行星。所以问题是：黄金会不会因为小行星采矿而跌到今天价格的一半？我们的模型说 0.07%。四年之内要去开采小行星，这要求可不低。不过确实如此。小行星上确实有很多黄金，但我不会说这真的可行。好，当我读信里这部分的时候——我得坦白，Kevin，直到今天，正如人们过去常说的，我才知道附近的小行星上显然有数十亿吨黄金，而且显然只要开采其中一小部分，地球上的黄金价值就会归零。是的，我把这条归入那一类：

[1320s - 1440s]

Story of if he wanted to, he would. You know, if your partner wanted to give you millions of tons of gold, he would mine the asteroids for you. And it turns out that actually Leopold Aschenbrenner does find this very romantic because, as profiles of him said, when when situational awareness was having his blow up this year, one of the things that he wanted to do in his future was to buy a galaxy for his wife. Oh, which is so romantic. So let's add all this up now. So Leopold, he says yes to all 14 of these predictions. So our average was 17. So if you add kind of all of this up, six expect like two of all his predictions to come true, two out of 14. But here is kind of what is interesting is that it's not really that Sikt thinks that he's crazy. So if you kind of look at the split here on the technology, our model takes this seriously. Like Sikt on super intelligence before 2029, 52 percent. Half of AI research automated by next summer, 52 percent, and a chatgpt moment for robotics, 55 percent. Those are almost like flips, right? And that's a big that's a big deal, right? But on the kind of the trades, it's kind of a bit of a different story. Our model it seems a bit on the top, like trillion dollar labs and Nvidia collapsing, home prices, gold going to zero. All of those are kind of under five percent, I think. So we or our model believes in kind of the takeoff. It just doesn't believe in all the trades here and the chance that his whole letter becomes true. Yeah, that that is almost zero in our model's take. So so yeah, he might could be still be right on a lot of these things. Who knows? We can't really tell exactly in five years who's going to know that. I just think it's refreshing to see someone trying something else. I don't know.

【译】"只要他想，他就会去做"的故事。你懂的，如果你的伴侣想给你几百万吨黄金，他愿意为你去开采小行星。结果发现 Leopold Aschenbrenner 确实觉得这很浪漫，因为正如关于他的报道所说的，当 Situational Awareness 今年爆红的时候，他在未来想做的事情之一，就是为他的妻子买下一个星系。哦，这也太浪漫了。那现在我们来把这些全部加总一下。Leopold 对这 14 条预测全部说了"是"。而我们的平均值是 17%。所以如果把这一切加起来， basically 我们预期他的预测中大概只有两条会成真——14 条里的两条。但有意思的地方在于，这并不是说 Sikt 觉得他疯了。如果你看看这里在技术层面的分歧，我们的模型是把这当真的。比如 Sikt 对 2029 年前实现超级智能给出 52%，明年夏天前一半 AI 研究实现自动化，52%，机器人领域的 ChatGPT 时刻，55%。这些几乎都像抛硬币一样，对吧？这可是件大事，对吧？但在交易层面，情况就有点不同了。我们的模型看起来有点偏向后者那边，比如万亿美元级实验室和英伟达崩盘、房价、黄金归零。我想这些都在 5% 以下。所以我们——或者说我们的模型——相信"起飞"这件事。它只是不相信所有这些交易，也不相信他的整封信全部成真的概率。是的，在我们模型的看法里，那几乎为零。所以是的，他可能在很多事情上仍然是对的。谁知道呢？五年内我们真说不准谁会知道。我只是觉得看到有人尝试别的东西令人耳目一新。我不知道。

[1440s - 1560s]

If he meant for this letter to be public, it said it was a leak, but I don't think so. And I think it's important to know that he's like a big investor in Anthropic. His wife works at Anthropic, and he has like a lot of incentives to hype up Anthropic. So yeah, that is pretty interesting. Anyway, just wanted to share this. I thought it was like a good timing between his predictions and our predictions by using our model. Okay, so I guess I didn't say this, but all of my predictions in this video was done by my startup, Sikt Intelligence, right? I know I talk a lot about this, but basically, you can see here is kind of one forecast we did, right? You can see we have the OpenAI versus Anthropic highest valuation on December 31. This was something else I did, but basically, this is the model, the system we used to kind of measure this, and the system is pretty good, right? You can see here on the tournaments, this is like the biggest tournaments for AI models with around thousand entrants, different AI models. We are 44th in the world now for the Fall 2026 tournament, so our model is doing pretty good actually. Also, one thing, go back to Leopold, right? He talks a lot about Anthropic in his predictions, and you can see they are doing really well on the stock market. This is an all-time high. They must be up like 40% or something now since, and they are at the 1.8, almost 1.6 trillion now at market cap. So they only have, they don't have so much left up to six trillion. So we'll see. But yeah, I just wanted to mention my Sikt Intelligence startup here. So there will be early access soon if you're interested. So I'm gonna do my 2027 predictions soon. So look out for that if you like this kind of stuff.

【译】我不知道他是不是有意让这封信公开的——据说是泄露的，但我不这么认为。而且我认为很重要的一点是，他是 Anthropic 的大投资者。他的妻子在 Anthropic 工作，所以他有很多动机去给 Anthropic 炒作造势。所以是的，这挺有意思的。总之，只是想分享一下这个。我觉得用我们的模型把他的预测和我们的预测放在一起对比，时机刚刚好。好，我大概没说过这一点，但这个视频里我所有的预测都是由我的创业公司 Sikt Intelligence 做的，对吧？我知道我经常聊这个，但 basically 你可以在这里看到我们做过的一个预测，对吧？你可以看到我们做了"12 月 31 日 OpenAI 对 Anthropic 最高估值"。这是我还做过的另一个东西，但 basically 这就是我们用来衡量这类事情的模型、系统，而这套系统相当不错，对吧？你可以看到这里在锦标赛上的成绩——这是 AI 模型最大的锦标赛，大约有一千个参赛者，各种不同的 AI 模型。在 2026 年秋季锦标赛中，我们现在排在世界第 44 位，所以我们的模型其实表现相当好。还有一件事，回到 Leopold，对吧？他在预测里大量谈到 Anthropic，而你可以看到他们在股市上表现非常出色。这是历史新高。他们到现在大概涨了 40% 左右，而市值现在已经到了 1.8 万亿——差不多 1.6 万亿。所以距离六万亿，他们没有太多上涨空间了。我们拭目以待。总之，我只是想在这里提一下我的 Sikt Intelligence 创业公司。如果你感兴趣的话，很快就会有早期体验。我很快也会做我的 2027 年预测。所以如果你喜欢这类内容，敬请关注。

[1560s - 1567s]

Thank you for tuning in, and have a great day.

【译】感谢收看，祝你今天愉快。
