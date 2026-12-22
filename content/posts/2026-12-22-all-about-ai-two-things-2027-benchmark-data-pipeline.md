---
title: "讲者称 2027 年 AI 原生创业公司需要两件事：自建基准与自有数据管道——一次 OpenRouter 合作实测的 7 美元账单"
date: 2026-12-22T19:54:43+08:00
draft: false
tags: ["灰色信源", "All About AI", "OpenRouter", "DeepSeek", "Benchmark", "语音识别", "AI趋势"]
categories: ["podcast-summary"]
summary: "All About AI 频道主独自演示两件事：把新上线的 DeepSeek Flash 1214 经 OpenRouter 挂上自家 Sikt 预测基准（232 个事件、约 4 小时、排第五压过 Haiku、离 6.2 Astra 不远），再用微软 MAI-Transcribe 2.5 加 DeepSeek 搭一条 YouTube→转写→结构化预测条目的管道（一小时播客约 10 美分），整期总花费约 7 美元。讲者称自建基准与别人没有的数据是 AI 原生创业公司绕不开的基础设施。本期由 OpenRouter 赞助，Sikt 为讲者自家产品，数字均为讲者自述。"
---

## 先说结论

这是一期 13 分钟的实操演示：All About AI 频道主用一把 OpenRouter key 做了两件事——把新上线的 DeepSeek Flash 1214 挂上自家 Sikt 预测基准跑了一轮，又用微软 MAI-Transcribe 2.5 加 DeepSeek 搭了一条 YouTube 视频→转写→结构化预测条目的数据管道；整期总花费他称约 7 美元 [0s–805s]。

标题里的「两件事」在他看来是同一枚硬币的两面：模型要在你自己的任务上好，所以要有锁定题集的自建基准；预测要和别人不同，所以要有别人没有的数据源——而按量计费的聚合 API 把这两件事的试错成本都压到了「几十美元」的量级 [240s–360s]、[360s–480s]。

真正的矛盾在「可行」与「有效」之间：演示证明了管道能跑通、基准能出排名（DeepSeek 第五、压过 Haiku、离 6.2 Astra 不远 [600s–720s]、[720s–805s]），却没有证明抓来的预测条目能让 Sikt 的预测更准，也没有给出「不远」的具体分差；讲者自己把「微调追上前沿」留作「谁知道呢」[720s–805s]。

读者该关心的理由是成本结构：讲者称一小时音频转写约 10 美分、一轮 1111 次会话的基准约 4 小时 7 美元 [600s–720s]，这意味着小团队可以用「自家基准 + 自家数据」做模型选型和差异化，而不必依赖公开榜单或为一次测试买订阅。

赞助披露：本期由 OpenRouter 赞助/合作（口播「in collaboration with OpenRouter」[0s–120s]，片尾明确致谢并引导点击简介链接 [720s–805s]）；Sikt Intelligence 与 Sikt bench 是讲者的自家产品。文中关于 OpenRouter 便宜、好用的评价均为赞助语境下的讲者口径，所有数字均为讲者自述、未独立核实。

## 信源说明

- **频道与节目**：YouTube 频道 All About AI，视频页标题「The Two Things Every AI-Native Startup Will Need in 2027」，链接 [https://www.youtube.com/watch?v=5bQP44z1Mk0](https://www.youtube.com/watch?v=5bQP44z1Mk0)，发布于 2026-12-18（UTC），时长 805 秒（约 13 分 25 秒）。官方章节：0:00 Project overview｜2:22 Setting up the benchmark｜4:46 Benchmark execution and analysis｜5:55 Building the data pipeline｜8:41 Data pipeline testing｜11:24 Results and closing thoughts。以上均据视频页公开元数据。
- **主持人与嘉宾**：无嘉宾，频道主一人独自口播并操作演示（本站此前 14 篇同频道文章均称「频道主/讲者」，本文同）。讲者在片中称两个项目是「为我的创业公司」做的，视频简介写其产品为 Sikt Intelligence（奥斯陆），本文据此称 Sikt 为讲者自家产品；讲者姓名本文未核实、不写出。核实依据：视频页公开元数据与简介。
- **赞助披露**：本期为 OpenRouter 赞助/合作视频——简介首行「Try Openrouter here」，口播称「in collaboration with OpenRouter」[0s–120s]，片尾明确「a big thanks to OpenRouter for actually sponsoring this video」并引导点击简介链接 [720s–805s]。文中关于 OpenRouter 价格、模型数量（400 多个模型、约 70 家提供商）、易用性的说法均为讲者在此语境下的口径。Sikt Intelligence / Sikt bench 为讲者自家产品，基准排名为讲者自建基准上的结果。
- **标题与内容**：标题的「两件事」在片中明确对应两个项目——用 OpenRouter 把新模型挂上自家基准、用语音转写加过滤搭数据管道 [0s–120s]——标题与内容相符；但标题说的是「每家 AI 原生创业公司 2027 年都需要」，片中实际只是一位讲者的两个小项目演示，没有论证「每家都需要」。标题是否被 UP 主改过无法核实，以当前视频页标题为准。
- **转写方式与覆盖**：英文音频经 ASR 转写为 7 段（[0s–120s] 至 [720s–805s]），全部读毕，无空段或受损段。已核实的专名校正（Sikt、Qwen4-35B、DeepSeek、MAI-Transcribe）已应用于转写，见文末 ASR 校正表。仍不确定的专名：「high Q」（疑为 Haiku）、「sixth bench / sixth speech」（疑为 Sikt）、「deep intelligence」（疑为 Sikt Intelligence）、「Inkling」（讲者列举的模型/产品名）、「Ed Elson / Edelson's」（被转写视频作者名，片中拼写不一致）、「6.3 Astra / 6.2 Astra / Fable 5.2」（讲者口播的模型名，按原样保留）。DeepSeek 知识截止「在 5 月」未说年份；「1111 session runs」未解释具体含义。
- **声明**：本文为转写整理与归纳，数字与说法归属节目/讲者，本文未做独立核实；涉及模型排名与价格的内容为讲者自述，不构成选型或投资建议。

## 两件事：先给新模型排座次，再给自家预测喂数据（[0s–240s]）

这是一期一个人对着屏幕做的实操演示。All About AI 频道主开门见山：这期视频「与 OpenRouter 合作」，他要为自己的创业公司（AI 预测产品 Sikt Intelligence）做两个小项目，「但换成任何事情都适用」；写代码用的是他自称「非常喜欢」的新模型 6.3 Astra [0s–120s]。赞助关系要放在前面交代，因为接下来关于 OpenRouter 便宜、好用的全部评价，都出自一支由它赞助的视频。

第一件事是模型选型。讲者手上有一个自建的「AI 预测准确度」基准（下文按他的叫法称 Sikt bench），里面有 232 个已经可以回测的事件；这次要做的是把 OpenRouter 上新上线的 DeepSeek 模型——他称之为 DeepSeek Flash 1214——挂到这个基准上跑一轮，看它在排行榜上落在什么位置 [0s–120s]。他顺带说，观众可以从这个过程学到一点「如何创建自己的基准」，并称他认为这件事「往后会越来越重要」[0s–120s]。他打开排行榜，在榜单上翻找 DeepSeek——「我想就是这只新的，Flash 1214」——并说很期待看它和榜上其他所有 LLM 放在一起比会是什么样。他指给观众看的参照是：Qwen4-35B 以 44 分排在第八，并特意更正「不是百分比，是分数」；然后给出自己的预猜——DeepSeek 大约在 Haiku 附近，或者略高一点，「我们到时候看」（转写此处为「high Q」，从上下文看疑为 Haiku 的误写）[0s–120s]。

第二件事是数据。讲者称，做预测最需要的是「好数据」，而且最好是别人手里没有的来源，所以他要用 OpenRouter 搭一条管道：输入一条 YouTube 视频，做语音转文字，再用 DeepSeek 过滤掉噪音、只留下对预测有用的部分。他点名想试微软的 MAI-Transcribe 2.5 语音识别模型（讲者口播时自己也迟疑了一下），说想「真正试一下」它表现如何；通过 OpenRouter 的 API 就能直接调用，价格约每小时音频 10 美分，「在我看来几乎免费」[0s–120s]。

接下来的设置过程被讲者压缩成一分钟。他在 [120s–240s] 里从注册讲起：有账户的进 dashboard，到 keys 页面新建一把 key；他喜欢的一点是每把 key 都能单独看用量，点 edit 还能设一个消费上限，他随手填了个 90 做演示。然后他把 key 贴进一个空文件夹的 .env 文件，打开 Codex，选 6.3 Astra，开始口述任务：「今天我们要在 Sikt bench 上跑一个来自 OpenRouter 的新模型，你需要的一切都在 /superforecast 下面……你的任务是把 DeepSeek Flash 1214 设置好，在我们的基准上跑一轮。」他强调，人所需要做的只是告诉它想用哪个模型，「希望 Astra 能把这些都搞明白」[120s–240s]。

讲者顺带交代了基准的规模与成本：每轮要跑 1111 个会话（讲者原话，未解释这个数字怎么来的；从语境看是 1111 次独立的「先研究、再预测」），而且每一轮都要计量花了多少钱 [120s–240s]。所以他先在 OpenRouter 上充了大约 40 美元额度，打算看这笔钱够不够跑完全程 [240s–360s]。

两个项目一个向上——把新模型放进自家基准排座次，一个向下——给预测系统找到别人没有的数据源。讲者把它们放在同一期里演示，是因为在他看来这两件事是 AI 原生创业公司绕不开的基础设施，而 OpenRouter 这类按量计费的聚合 API 把试错成本压到了「几十美元」的量级。至于这个判断能否成立，要先看他为什么要自己建基准、基准又是怎么设计的。

## 为什么要自建基准，以及一条「口述出来」的数据管道（[240s–360s]、[360s–480s]）

讲者把第一件事的意义说得很直接：「现在比以往任何时候都更重要」的是，在你的创业公司、公司或工作场所拥有自己的定制基准，因为选模型这件事「变得非常难」，而你需要的是一个「在你所做的事上好」的模型，不是通用意义上好的模型 [240s–360s]。他的做法是收集 232 个多样化的题目，把题集「锁死」，这样任何模型都能在同一套题上回测，比较它们在同一类问题上的表现——这次对 DeepSeek 也一样 [240s–360s]。

设计里有两个容易被忽略的细节。一是知识截止：他要先查模型的知识截止日期，DeepSeek 的截止「在 5 月」（讲者没有说年份），所以不能出截止日之前的事件题，否则模型可能已经知道答案，测试就被污染 [240s–360s]。二是运行环境：他切到 VPS 页面看了一眼——「看起来一切都在我们的 VPS 上跑，非常好」——整个基准不占用他本地电脑 [240s–360s]。

至于为什么通过 OpenRouter 测，讲者的说法是：Qwen、Inkling（转写疑点，未核实）、便宜的 Claude 模型如 Haiku 等，他都通过 OpenRouter 测，「只需要做一次运行，而不是为了跑一次基准去买一份订阅」；可以测很多模型在你特定领域的表现，「有时你会惊讶」[240s–360s]。他随即给出一个假设：如果 DeepSeek Flash 在这里表现很好，「那基本上意味着我们可以切换到这个模型，仍然得到同样的价值，甚至更多，因为我们付得少得多」[240s–360s]。需要强调的是，这是讲者的假设性推论而不是测试结果，而且这段评价出自一支 OpenRouter 赞助的视频；不过就演示本身而言，「只为一次运行付钱」这个逻辑并不依赖赞助关系才成立，它对所有按量计费的模型聚合服务都适用。

基准在跑、已经完成三个预测之后，讲者转去做第二件事 [240s–360s]。目标视频是「Edelson's market prediction for 2027」——他在 [120s–240s] 提过自己喜欢这个频道，认为「有不错的观点」，对方做过一期预测节目。为什么需要这条管道？讲者称他的创业公司做大量预测，「最重要的部分是好数据」，而有时数据要来自「别人没有的来源」。他举的例子是对年底前政府停摆的预测：「我们此刻比市场更偏向『不会』」——判断上的差异，来自数据上的差异 [360s–480s]。选微软 MAI-Transcribe 2.5 做转写，理由是它「真的很便宜」，而且在 OpenRouter 上「跑得很顺」[360s–480s]。

接下来是整期节目最值得记下的一段：讲者把需求口述给 Codex（背后是 6.3 Astra）。大意是：我们需要建一条语音转文字数据管道，输入 YouTube URL，用 OpenRouter 上的 MAI-Transcribe 2.5 把 .mp3 转成文字；然后为我们的创业公司过滤，去掉所有噪音，只保留真正能用的部分——对我们的情况来说就是预测相关的内容；为了更直观，做一个本地运行的 HTML 页面，让人能跟着看每一步：输入 URL、获取 .mp3、MAI-Transcribe 转写、有了文字后再经 OpenRouter 用 DeepSeek 4.1 Flash 1214 过滤；数据还要带时间戳。「先这样开始，之后再迭代」[360s–480s]。讲者的总结是：「这就是我给这类项目用的提示词，它不需要比这更难」——OpenRouter 提供所有可用的模型，DeepSeek 做过滤，Codex 加 6.3 Astra 负责把它搭出来 [360s–480s]。

管道是不是真能用，要看两边的实测：一边是 VPS 上正在跑的基准，另一边是刚搭好、还没喂过一条视频的管道。讲者接下来同时盯住了这两头。

## 一边 48 路并行跑基准，一边把两条视频喂进管道（[480s–600s]）

讲者事先建好了一个追踪页，此时先展示它，用来看 OpenRouter API 跑 DeepSeek 的进度：VPS 上开着 48 个 worker，用他的解释就是「48 个这样的实例并行打 API」[480s–600s]。页面上可以问「预估成本」——当时已经花掉 30 美分，讲者猜整轮大约 5 美元，「DeepSeek 走 OpenRouter 五到七，再加一点 AWS」[480s–600s]。他让基准继续跑，「过一会儿再回来看」，因为转写管道这边已经准备好测试了。需要说明的是，5 美元是讲者在开跑不久后的猜测，结算数字要等到几小时后基准跑完才见分晓。

另一头，转写管道已经搭好，操作只有两步：粘贴 URL、点 Start Pipeline [480s–600s]。输入的应该就是 [120s–240s] 里提到的那条预测视频——讲者当时说「想从他那里拿点数据」[120s–240s]、[360s–480s]。页面依次显示「获取视频」「提取音频」，然后是 MAI-Transcribe 2.5 转写（本段转写为「my Transcribe 2.5」）——讲者称这个模型在 OpenRouter 上「超快」，「应该不会花多久」——接着直接进 DeepSeek，「也是个非常快的模型」，把转写出来的全部内容变成「一个我们可以用来做预测的数据集」[480s–600s]。跑完他的第一反应是：「是啊，很快。真的很好。」值得注意的是，整段演示里「快」都是讲者的主观印象，没有给出具体秒数，观众能看到的只是他在页面上的操作节奏。

这里值得停一下看讲者的设计取舍。他让 Codex 额外做了一个本地 HTML 页面，用他的话说只是「为了更直观一点」，让人能「跟着看每一步」——从贴 URL、拿 .mp3、转写到 DeepSeek 过滤 [360s–480s]。这是一层演示用的外壳，不是生产系统的要求；他在结尾说要做成 headless 版本，指的就是把这层页面去掉 [600s–720s]。另一方面，两条线共用同一把 OpenRouter key、同一张账单，所以后面他在 [600s–720s] 看到的「1 美元」，是基准和管道加在一起的数字。

提取出来的东西长什么样，讲者读了一条：「Ed Elson 预测 Jensen Huang 将在 2027 年底前被赶下 Nvidia CEO 的位置」；点进去可以看到关于这一点「所有被说到的内容」——这位作者在该问题上的看法，以及对应的转写原句。他当场核对了一句「It's that time of year again」（又到每年的这个时候了），确认和视频里说的对得上，「是啊，这个能用」[480s–600s]。讲者的评语是：「几个来自 OpenRouter 的模型，在 Codex 上快速一通操作，我们就能用这套漂亮的设置跑起来了。」需要提醒的是，「Jensen Huang 下台」是视频作者的预测，讲者展示的是管道把它准确抓出来了，不是他本人在背书这个判断。

但讲者马上给自己加了一道限定：这只是一条「相当容易消化」的视频。如果想对算力做一次深度研究呢？他拿出 Odd Lots 的一期近一小时播客——标题是「What a major compute buyer seeing in the market right now」（一位主要算力买家此刻在市场上看到了什么）——扔进管道：「这会有多得多的数据，对吧？」然后点了开始，「当然要花一点时间」[480s–600s]——「久一点，但价值可能高得多」[600s–720s]。先用一条短视频验证管道能跑通，再上一条一小时的长音频看它撑不撑得住，这是讲者给这次演示安排的递进，也是整期里唯一一次对「长输入」的测试。

到 [600s–720s]，两边都有了结果：一小时播客的转写和数据集出来了，VPS 上跑了几个小时的基准也跑完了。

## 结果：一小时播客十美分、整轮基准七美元，DeepSeek 排第五（[600s–720s]、[720s–805s]）

一小时播客「当然要久一点，但价值可能高得多」。讲者回到管道页面时转写已经完成，接着建数据集，「非常快」[600s–720s]。输出是「一堆不同的观点」，已经被分类成数据：内容按类型排好，比如「期望（expectations）」这一类，讲者称「这是非常有价值的数据」。导出时他点错了一次——先导出了转写文本，「好吧，我不是要这个，我更想要数据集」——数据集本身同样可以导出 [600s–720s]。他自己补的限定是：如果真要接进自家公司，「我还需要再加工一点」。

成本是他最在意的一项。转写一小时播客花了多少？「大概什么都不是，像 10 美分。」讲者的反应是：「真的越来越可行了，我得尽快在自己公司考虑这个策略。」他当场去看了账单：整个账户一共花了「1 美元，甚至还不到」，而这还包括一直在后台跑的基准 [600s–720s]。他对这个项目的总评是「跑得非常顺，结果我很满意」，并称会考虑在自家公司里实现一个无界面（headless）的版本，也就是不要那个本地 HTML 页面、直接作为后台服务运行 [600s–720s]。

基准这边也跑完了——讲者说这段时间里他「也一直在跑」Sikt 基准的预测（转写为「sixth bench」，疑为 Sikt 的误写），「大概四个小时左右」，只有 13 个无效 [600s–720s]。总账是「全部加起来大概 7 美元」；讲者特别指出基准「用了很多 token」，所以在他看来，这说明了在 OpenRouter 上跑这些开源模型「到底有多便宜」[600s–720s]。这句评价出自 OpenRouter 赞助的视频，但 7 美元、4 小时、13 个无效这几个数字本身是可对照账单核验的。

排名出来了：「正好在我预测的位置，所以我其实有点惊讶。」DeepSeek 落在第五，压过 Haiku [600s–720s]；「当然也远超 Qwen（by a mile），但离 6.2 Astra 不远」[720s–805s]。讲者从中读出的含义是：可以开始在某些用例上用 DeepSeek 4.1，「它在我的基准上离前沿不远」[720s–805s]。注意「不远」没有给出具体分差，而且这是在他自建的 232 题基准上的名次，不等于通用能力榜单。

讲者接着往前推了一步，不过自己先打了问号：如果对 DeepSeek 开一个微调任务，配上他正在收集的「足够好的数据」，「也许它能挑战 Fable 5.2 和 6.3 Astra。谁知道呢？这绝对是我要去研究的」[720s–805s]。这条推测把两个项目接到了一起——管道产出的独家数据，不只是预测的输入，也是把便宜模型拉向前沿的训练材料——但目前只是一个打算，没有任何实验支撑。

结尾是一段明确的赞助口播。讲者解释自己为什么一直用 OpenRouter 跑「本地电脑托管不了的东西」：400 多个模型、约 70 家提供商，文本、图像、视频、语音都有，「一把 key、一张账单」，还能追踪额度；随后他直接感谢 OpenRouter 赞助本期，并引导观众点简介里的链接 [720s–805s]。留给观众的最后一句建议与之呼应：「我真的认为你也应该创建自己的定制基准」，比如用 OpenRouter 找出最适合自己任务的模型 [720s–805s]。

回头看，这期演示真正证明的是「可行性」而不是「效果」：一条 URL 进去、一份带时间戳的结构化数据出来，一小时音频十美分，一轮基准七美元。它没有证明的是，这些抓来的预测和期望能让 Sikt 的预测更准——那要等讲者把数据接进系统之后才有答案。

## 这期节目意味着什么

对行业来说，这期 13 分钟的演示是一份成本样本：当模型聚合平台把「换一个模型试试」的价格压到几美元、把一小时音频的转写压到几美分，模型选型和数据获取这两件过去需要预算审批的事，就变成了一个人一个下午可以完成的常规操作。讲者的两个项目之所以能放进同一期，正因为它们共用同一套基础设施——一把 key、一张账单、一个能听懂口述需求的编程助手；而真正稀缺的东西随之转移到了题集和数据源上：232 道锁定的题、一条别人没在用的视频渠道，这些才是别人拿不走的资产。需要清醒的是，本期是 OpenRouter 的合作视频，讲者对平台的推崇带有赞助语境，但「按量付费、只为一次运行付钱」的逻辑本身并不依赖赞助关系。

对读者来说，观察这件事可以盯住三个点：一是讲者是否真的把无界面版本的管道接进 Sikt，以及接入后预测表现有没有可量化的变化——这才是「数据管道有效」的证据，目前只有「跑得通」；二是 DeepSeek 在 Sikt 基准上与 6.2 Astra、Fable 5.2 的具体分差，片中的「不远」没有数字；三是讲者放出的那个推测——用独家数据微调低价模型去挑战前沿——有没有从「谁知道呢」变成实验。在自己的工作里，可以迁移的做法只有一条：先把手头的任务固化成一套有明确规则的题集，再用按量计费的接口定期回测候选模型，而不是等公开榜单或订阅周期替你做决定。

## 行业机制与启发

**链条一：模型聚合 API 的按量计费，让「自建基准」成为小团队的默认选型工具。**
变化/信号：讲者用一把 OpenRouter key、约 7 美元，把新上线的 DeepSeek Flash 1214 跑完整轮自家基准（232 个可回测事件、约 4 小时、13 个无效）[0s–120s]、[600s–720s]。
直接原因：按量计费让「只为一次运行付钱、不为一次基准买订阅」成为可能 [240s–360s]；低价模型加 VPS 上 48 路并行，把一轮压到几小时 [480s–600s]。
谁获得/失去什么：预算有限的小团队和个人获得与巨头同构的选型能力；靠订阅制收「试用费」的模型厂商失去这部分收入；公开榜单的参考价值相对下降——讲者的原话是「你需要的是在你所做的事上好的模型，不是通用意义上好的」[240s–360s]。
二阶影响（推断）：模型差异化越来越难靠通用榜单证明，厂商有动力尽早上架聚合平台以便被回测；而基准本身（题集、回测脚本、运行环境）变成团队的长期资产，讲者特意强调题集要「锁定」并按模型知识截止日筛题 [240s–360s]。
未来观察指标：新模型在聚合平台的接入延迟；讲者后续是否用同一基准持续测新模型；订阅制与按量计费的价格比。
对读者的启发：先固化一套自家任务的题集（含知识截止日处理），再按量回测候选模型；一次测试的成本应当以「美元/轮」计，而不是以「订阅/月」计。

**链条二：语音转写成本趋近于零，让非结构化音视频变成可入库的研究数据。**
变化/信号：一小时播客的转写「大概什么都不是，像 10 美分」，从贴 URL 到拿到带时间戳、按类型分好的数据集，讲者称「非常快」[480s–600s]、[600s–720s]。
直接原因：MAI-Transcribe 2.5 的价格（讲者称约 10 美分/音频小时，「几乎免费」[0s–120s]）加上 DeepSeek 做过滤与分类 [360s–480s]；整条管道只需一段口述提示词就能由编程助手搭出来 [360s–480s]。
谁获得/失去什么：手里有独家音视频源（访谈、播客、内部会议）的人获得数据优势；靠「信息不容易拿到」吃差价的中间环节失去价值；转写服务商被推向极低价。
二阶影响（推断）：预测与研究的差异化从「有没有数据」转向「有没有别人没有的来源 + 过滤质量」——讲者举的政府停摆预测「比市场更偏向不会」[360s–480s]，就是这种差异的雏形；同时，结构化输出必须可回溯到原句（管道保留了每条预测对应的转写 [480s–600s]），否则「可入库」不等于「可用」。
未来观察指标：每音频小时的转写价格；一小时以上长音频的结构化提取质量；讲者是否把 headless 版本接入 Sikt 并公开效果 [600s–720s]。
对读者的启发：数据管道可以先「口述」出一版、跑通再迭代，但要预留讲者自己承认的「再加工一点」工序 [600s–720s]；评估一条管道的标准不是能不能转写，而是能不能把结论定位回原文。

**链条三：低价模型逼近前沿 + 独家数据，微调成为「追上前沿」的候选路径。**
变化/信号：DeepSeek 在 Sikt 基准上排第五、压过 Haiku、「远超 Qwen」但「不远」落后 6.2 Astra [600s–720s]、[720s–805s]。
直接原因：讲者口径下开源模型能力提升，加上聚合平台让它们可以被直接调用、按量计费 [720s–805s]。
谁获得/失去什么：预算有限的创业公司获得「够用」的模型——讲者称可以开始在某些用例上用 DeepSeek 4.1 [720s–805s]；前沿厂商的部分场景被替代。
二阶影响（推断）：如果讲者的推测成立——用自己收集的数据微调 DeepSeek，「也许能挑战 Fable 5.2 和 6.3 Astra」——那么独家数据会成为比模型更稀缺的资产，模型消费从「买最强」转向「买够用 + 自家数据」；目前这只是讲者标为「谁知道呢」的打算 [720s–805s]。
未来观察指标：讲者是否真的启动 DeepSeek 微调；Sikt 基准上低价模型与前沿模型的具体分差（片中「不远」没有数字）；232 题基准上的名次与通用榜单的相关性。
对读者的启发：把「换模型」当作常规选项，用自家基准定期回测；但不要把一次 232 题的名次当成通用结论，也不要在赞助语境下把平台价格当作长期不变的常量（推断）。

## 参考来源

- 节目页：All About AI《The Two Things Every AI-Native Startup Will Need in 2027》，[https://www.youtube.com/watch?v=5bQP44z1Mk0](https://www.youtube.com/watch?v=5bQP44z1Mk0)（发布 2026-12-18 UTC，时长 805 秒；频道、标题、日期、时长与章节均据视频页公开元数据；讲者自家产品 Sikt Intelligence 据视频简介）。
- 本期为 OpenRouter 赞助/合作视频（简介首行「Try Openrouter here」、口播与片尾致谢）；OpenRouter 平台信息以讲者口播为准，本文未另行核实。
- 站内相关文章：
  - 同频道前一期《不卖任何东西的创业公司：频道主用五个齿轮搭 AI 原生闭环》：[https://inkeast.github.io/MessageDaily/posts/2026-12-18-all-about-ai-five-cog-ai-native-startup-2027/](https://inkeast.github.io/MessageDaily/posts/2026-12-18-all-about-ai-five-cog-ai-native-startup-2027/)——讲者的 AI 原生创业框架，本期两个项目可视为其中「数据」与「研究」两个齿轮的实操。
  - 同频道 Sikt 基准往期用法《14 条预测他全说「是」，模型只给 17%：Aschenbrenner 的 2027 信被逐条对表后，分裂出现在技术与交易之间》：[https://inkeast.github.io/MessageDaily/posts/2026-12-07-all-about-ai-aschenbrenner-2027-predictions-sikt-tested/](https://inkeast.github.io/MessageDaily/posts/2026-12-07-all-about-ai-aschenbrenner-2027-predictions-sikt-tested/)——同一套 Sikt 基准此前如何被用于检验外部预测。

文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Quan 435B | Qwen4-35B | 阿里 Qwen4-35B 模型的通行写法（讲者口述 Qwen 4 35B） |
| Quan | Qwen | 阿里通义千问 Qwen 模型的通行写法 |
| DeepSeq | DeepSeek | 深度求索 DeepSeek 的官方写法 |
| Mi Transcribe | MAI-Transcribe | 微软 MAI-Transcribe 2.5 语音识别模型的官方名称（OpenRouter 页面） |
| SICK | Sikt | 讲者自家产品 Sikt（Sikt Intelligence / Sikt bench）的官方拼写（视频简介 siktintelligence.com） |
| Microsoft Transcribe 2.5 | Microsoft MAI-Transcribe 2.5 | 微软 MAI-Transcribe 2.5 语音识别模型（OpenRouter 标识 microsoft/mai-transcribe-2.5，编者已核实并校正「Mi Transcribe」）；[0s–120s] 讲者口播本人迟疑（was it…），ASR 漏写 MAI；同视频 [360s–480s] 转写即为 Microsoft MAI-Transcribe 2.5 |
| my Transcribe 2.5 | MAI-Transcribe 2.5 | 同上；[480s–600s] 讲者说的仍是 MAI-Transcribe 2.5，my 为 MAI 的 ASR 误写 |
| our startup deep intelligence | our startup Sikt Intelligence | 讲者自家公司名 Sikt Intelligence（视频简介 siktintelligence.com，编者已核实 SICK→Sikt）；[360s–480s] 口播「for our startup [Sikt] Intelligence」，deep 为 Sikt 的 ASR 误写 |
| the sixth bench | the Sikt bench | 讲者自建基准名 Sikt bench（[120s–240s] 转写已为 Sikt bench；简介 siktintelligence.com）；[600s–720s]「running the forecast for our time too, the sixth bench」中 sixth 为 Sikt 的 ASR 误写 |
| high Q | 保留原文 | 保留原文；疑点：[0s–120s] 讲者预猜 DeepSeek「in around high Q, maybe, or a bit higher」，与 Haiku 同音，且 [600s–720s] 结果称 DeepSeek 第五、「exactly kind of where I predicted」、压过 Haiku，疑为 Haiku 的误写，无法核实 |
| sixth speech | 保留原文 | 保留原文；疑点：[600s–720s]「I think that's it for sixth speech」疑为「Sikt Speech」（讲者对语音管道的称呼）或 Sikt bench，无法核实 |
| Inkling | 保留原文 | 保留原文；讲者列举的模型/产品名转写不确定，未能核实 |
| Ed Elson | 保留原文 | 保留原文；被转写视频作者名的口述写法，未能核实（同段另有 Edelson's 写法） |

## 转写原文（修正版）

[0s - 120s]

Okay, so today I have a pretty interesting video in collaboration with OpenRouter. We are gonna build two small projects for my startup, but it could be related to anything. And of course, I'm gonna run it on the new 6.3 Astra. It's a really good model. I really like it so far. I have so much fun with it. But yeah, the main focus is gonna be on those two projects. And the first one is to actually just use OpenRouter and the API to run a test because I have a new model I want to test on my benchmark. You can learn a bit about how you can create your own benchmarks, and I think it's just gonna be more and more important going forward. But basically, what we're gonna do is we're gonna take the new DeepSeek model and try to see how well it performs in my AI forecasting accuracy benchmark, where I have 232 events that I built my benchmarks on that we can backtest. So if we kind of look at models, yeah, let's go to rankings. I guess DeepSeek is here somewhere. Yeah, I think this is the new one, Flash 1214. So I'm really looking forward to testing this up against all the other LLMs here and see where it places. You can see Qwen4-35B placed at 44%, or not percent, but score, on eighth place. So we want to see how it lines up. But I guess it would be like in around high Q, maybe, or a bit higher. We'll see. But the second part is gonna be on my research for my startup. I need data and also for the forecast. So we're gonna build a pipeline with OpenRouter that can take some more niche data, for example from YouTube, and do like a speech to text pipeline into filtering using DeepSeek. Also, let me see here transcription. I want to really try out the new was it Microsoft MAI-Transcribe 2.5. So I want to try this out and see how well it performs. And of course, we can just use that through the API on OpenRouter. So pretty cheap, 10 cents per hour, almost free if you ask me. So yeah.

【译】好，今天我有一期相当有趣的视频，是与 OpenRouter 合作的。我们要为我的创业公司构建两个小项目，不过它们其实可以和任何领域相关。当然，我会用新的 6.3 Astra 来跑，这真是个很好的模型，到目前为止我非常喜欢它，用得很开心。但主要重点还是会放在那两个项目上。第一个项目其实就是用 OpenRouter 和 API 来跑一次测试，因为我有一个新模型想在我的基准测试上测一下。你可以顺便学一点如何创建自己的基准测试，而且我觉得这件事往后会变得越来越重要。基本上，我们要做的是拿这个新的 DeepSeek 模型，看看它在我的 AI 预测准确性基准测试上表现如何——我这个基准里有 232 个事件，可以用来回测。如果我们看看模型，对，进到排名页。我猜 DeepSeek 应该就在这里某个位置。对，我想就是这个新出的 Flash 1214。所以我真的很期待把它跟这里所有其他 LLM 对比测试一下，看它能排在哪里。你可以看到 Qwen4-35B 拿到了 44%——不是百分比，是分数——排在第八位。所以我们想看看它会排到什么位置。不过我猜大概会在高 Q 附近，或者再高一点，拭目以待。第二部分则是关于我为创业公司做的研究。我需要数据，预测也需要数据。所以我们要用 OpenRouter 构建一条流水线，它能接收一些更小众的数据，比如来自 YouTube 的，然后做语音转文字，再用 DeepSeek 进行过滤。另外，让我看看这里的转写。我很想试试新的——是不是微软的 MAI-Transcribe 2.5？所以我想试试它，看看它表现如何。当然，我们可以直接通过 OpenRouter 的 API 来使用它。相当便宜，每小时 10 美分，要我说几乎等于免费。就是这样。

[120s - 240s]

Yeah, that's what we're gonna do. We're gonna build out the setup for the bench using DeepSeek, and then we're gonna build the data pipeline using speech to text. I like this channel here. They have some good takes, I think. I think he did a prediction episode ad here, and we wanna kind of get some data from him on this, and this is what we're gonna use in the pipeline. So I'm just gonna walk you through now how we kind of set things up on OpenRouter. So of course you will need an account. You just sign up, maybe use the link in the description if you don't have OpenRouter. Just go to your dashboard and go to your keys, right? And simple as that. We just create a new key, and what I like here is that we can go into each key, right? We can of course see what we have used. I can do a key limit, so I can do edit, and I can kind of set. Ah, I don't wanna spend more than 90, for example, and I can save that. So kinda gives me a bit more control of my API keys if I want to. But I grab this key here, and in Codex, I'm just gonna paste it into my .env file in this empty folder here. So we're gonna use 6.3 here. We have our key. Remember, all we need to do is give it kind of the model we wanna use. And like I said, we want to use the new DeepSeek. So I'm just gonna go here. I'm gonna copy this link here, right? Okay. So I'm just gonna dictate here. Okay, so today we're gonna run a new model from OpenRouter on our Sikt bench. You can find everything you need from Sikt bench bench under slash superforecast. Yeah, I'm just gonna paste in the model here. But your task now is gonna be to set up DeepSeek Flash 1214 to do a run on our bench. So I'm just gonna send that now, and hopefully Astra figures all this out. So you can kind of see here for my benchmark, we do 1111 session runs. So we do research and we do the forecast. We also gotta measure how much it's gonna cost us to run this. So

【译】对，这就是我们要做的事：用 DeepSeek 把基准测试的配置搭起来，然后再用语音转文字构建数据流水线。我喜欢这个频道，我觉得他们有一些不错的观点。我想他在这儿做过一期预测节目，我们想从他那里拿到一些相关数据，这就是我们要在流水线里使用的内容。现在我带你看看我们是怎么在 OpenRouter 上完成设置的。你当然需要有一个账号，注册就行；如果你还没有 OpenRouter，可以用描述里的链接。进入你的 dashboard，再进入你的 keys，就这样，很简单。我们创建一个新 key，我喜欢的一点是我们可以点进每个 key 里去看，对吧？我们当然能看到自己用了多少。我可以设置 key 的限额，点编辑就能设置，比如我不想花超过 90，然后保存。这在需要的时候让我对自己的 API key 多了一点控制。然后我把这个 key 复制走，在 Codex 里，我直接把它粘贴到这个空文件夹的 .env 文件里。这里我们要用 6.3。key 有了。记住，我们要做的只是告诉它我们想用的模型。就像我说的，我们想用新的 DeepSeek。所以我就到这里，把这个链接复制过来，对吧？好。那我就开始口述了。好，今天我们要在 OpenRouter 上用一个新模型来跑我们的 Sikt bench。你需要的一切都能在 Sikt bench bench 的 slash superforecast 下找到。对，我就把模型粘贴到这里。而你现在的任务是配置 DeepSeek Flash 1214，在我们的 bench 上跑一次。现在我就把这条发出去，希望 Astra 能把这些都搞定。你可以看到，在我的基准测试里，我们会做 1111 次会话运行：我们先做研究，再做预测。我们还得测算一下跑这个要花多少钱。所以……

[240s - 360s]

If we check our credits now, so we're gonna start with around forty dollars, and we see how if that covers. So I think now more than ever, it's important to have your own custom benchmarks in your startup, in your company, whatever you do at your workplace, because now selecting a model has just become so hard, and you need a model that is good at what you do, not in general. So the way I did this, I just collected like two hundred and thirty-two different diverse questions. So we kind of have a locked-up question part, so we can kind of take the models and run them back tests on these types of questions, and we can kind of measure how well they perform on the same type of questions for all models we run, right? Like we're gonna do with DeepSeek now. So for example, for me, it's important to know knowledge cutoff, so that don't mix with the questions I have for my benchmark. You can see the knowledge cutoff is in May, so I can't ask any questions that was before this date, right? So let's check in here now. Yeah, it seems like everything is running on our VPS to actually do the benchmarking. That's pretty good. So yeah, I think that is how I kind of use OpenRouter to test all the other models, because for like Qwen, Inkling, sometimes I use the cheap the Claude models, Haiku, for example. I test via OpenRouter, and I can just do the one run instead of buying like a subscription just to do one run on the benchmark. And I think that's a really good use case for OpenRouter because you can test a lot of models and how they perform in your specific domain, and sometimes you can be surprised. Let's say we found out that DeepSeek Flash performed really good here. That would mean that we almost could basically switch to this model and still get the same amount of value, right? But even more value because we pay much less. So yeah, you can see we have already done three forecasts. That's good. We are up and running. So while we wait for that, we're gonna start working on our speech to text.

【译】如果我们现在查看额度，我们大概会从 40 美元左右起步，看看够不够用。我认为现在比以往任何时候都更有必要在你的创业公司、你的企业、你工作的地方拥有自己的定制基准测试，因为现在选择模型已经变得非常困难，你需要一个在你所做的事情上表现好的模型，而不是泛泛地强。我的做法是，收集了大约 232 个不同的多样化问题，这样我们就有一个固定下来的问题集，可以把模型拿来做这类问题的回测，并且能衡量我们跑过的所有模型在同一类问题上的表现，对吧？就像我们现在要对 DeepSeek 做的那样。比如说，对我来说了解知识截止日期很重要，这样它就不会和我基准测试里的问题混在一起。你可以看到知识截止日期是在 5 月，所以我不能问任何这个日期之前的问题，对吧？现在我们来看看这里。对，看起来一切都在我们的 VPS 上运行着，正在真正进行基准测试，很不错。所以，我觉得这就是我使用 OpenRouter 测试其他所有模型的方式，因为比如 Qwen、Inkling，有时我会用便宜的 Claude 模型，比如 Haiku。我通过 OpenRouter 测试，就可以只跑一次，而不用为了在基准上跑一次就去买一个订阅。我认为这是 OpenRouter 一个非常好的用例，因为你可以测试很多模型在你特定领域里的表现，有时你会感到惊喜。假设我们发现 DeepSeek Flash 在这里表现得非常好，那基本就意味着我们几乎可以切换到这个模型，同时仍然获得同样的价值，对吧？甚至是更多的价值，因为我们付的钱少得多。所以，你可以看到我们已经完成了三个预测，很好，已经跑起来了。在等待它完成的同时，我们要开始做语音转文字了。

[360s - 480s]

Text pipeline to get the videos here into our research. We want to target this video today: Edelson's market prediction for 2027, and we want to use the new Microsoft MAI-Transcribe 2.5. And I wanted to test it because it's really cheap and it runs very smooth on OpenRouter. The reason why I want this is because in my startup I do a lot of forecasts, and the most important part here is good data, and sometimes it could be data from sources that not everyone else have. So, for example, here we did a government shutdown forecast by the end of the year. We are a bit more leaning no than the market at the moment. I'll just start by pasting in this, and I'm going to dictate something here. Okay, so we need to build a speech-to-text data pipeline where we want to put in our YouTube URL, and we should use the OpenRouter MAI-Transcribe 2.5 model to transcribe the .mp3 file into text. But then we're going to actually filter it for our startup because we want to remove all the noise and just keep the good parts that we can actually use. For our case, it's forecasting in our startup Sikt Intelligence. And just to make it a bit more visual, you can create a HTML site that we just run locally now, where we can kind of follow along every step of the way from actually putting in the URL to starting it, getting the .mp3, running the transcription via MAI-Transcribe, and when we have the text, we're going to run it through OpenRouter, DeepSeek 4.1 Flash 1214, and also we want the data to be time-stamped. So let's just start with that, and maybe iterate. So yeah, that's basically the prompt I use for a project like this, and it doesn't have to be harder than this, right? You have your OpenRouter, you have all the models you can use. We have DeepSeek for our filter. We have Codex here with 6.3 Astra to help us build this. So let's just let Codex set this up for us.

【译】文字流水线，把这里的视频纳入我们的研究。我们今天要处理的是这个视频：Edelson 的 2027 年市场预测，而且我们想用新的微软 MAI-Transcribe 2.5。我想测试它，因为它真的很便宜，而且在 OpenRouter 上运行得非常顺畅。我想要这个的原因是，在我的创业公司里我做很多预测，而这里面最重要的部分就是好的数据，有时这些数据可能来自并非所有人都拥有的来源。举个例子，这里我们做了一个年底前政府停摆的预测，目前我们比市场略微更倾向于"不会"。我先把这个粘贴进来，然后我要在这里口述一些内容。好，我们需要构建一个语音转文字的数据流水线：我们输入 YouTube URL，应该使用 OpenRouter 的 MAI-Transcribe 2.5 模型把 .mp3 文件转写成文字。但之后我们要为我们的创业公司对它进行实际过滤，因为我们想去除所有噪音，只保留真正能用的好部分。就我们的场景而言，就是我们创业公司 Sikt Intelligence 里的预测。为了让它更直观一些，你可以创建一个现在先在本地运行的 HTML 站点，让我们能一路跟着每一步走：从真正输入 URL、启动、获取 .mp3、通过 MAI-Transcribe 运行转写，拿到文字后我们再把它交给 OpenRouter 的 DeepSeek 4.1 Flash 1214 来跑，另外我们希望数据带时间戳。那就先从这些开始，也许之后再迭代。对，这基本上就是我用于这类项目的提示词，它不需要比这更复杂，对吧？你有 OpenRouter，有所有你能用的模型。我们用 DeepSeek 做过滤。这里有 Codex 配合 6.3 Astra 帮我们构建这个。那就让 Codex 来帮我们设置吧。

[480s - 600s]

And then we're gonna test this. Okay, so you can see here, I went ahead and I built a tracker here, so we can watch the OpenRouter API using DeepSeek here to actually run the benchmark test. You can see we are running with 48 workers on our VPS. So that means we are running 48 of these instances in parallel on the API. We can ask for like estimated cost. We are at 30 cents. My guess is around for five dollars. Let's see. Yeah, DeepSeek via OpenRouter, five to seven, and a bit of a AWS thing here. I'm just gonna let this run and let's check back in now because I think we have our transcribe setup here. Okay, so I think we're ready to test this now. So basically, all we have to do now, paste in the URL, right? Click Start Pipeline. You can see fetching the video. Yeah, extracting the audio. And I know this model, MAI-Transcribe 2.5, running on OpenRouter is super fast. So this should not take long. And then we're gonna go straight into DeepSeek, also a really fast model, and kind of take all the data we transcribed, turn it into a data set we can kind of use for forecasting. Yeah, that was fast. That is really good. And now you can kind of see we have Ed Elson predicts that Jensen Huang will be ousted as Nvidia CEO by end of 2027. We can look it up here. You can see here is all what is said about this. We have kind of his takes on that. We have the transcription. Does that work? It's that time of year again. Yeah, that works. Couple of models from OpenRouter. Quick session on Codex, and we are up and running with this beautiful setup here. But this was quite a simple video to digest. What if we wanted to do a deep dive into compute? We have this almost one hour long podcasted from Odd Lots. What a major compute buyer seeing in the market right now. So let's see what happens if we take this video, put it into our speech, and this is gonna have much more data, right? And let's start this. So of course, it's gonna take a bit.

【译】然后我们来测试这个。好，你可以看到这里，我已经搭好了一个追踪器，这样我们就能看着 OpenRouter API 用 DeepSeek 真正地运行基准测试。可以看到我们在 VPS 上用 48 个 worker 在跑，也就是说我们在 API 上并行运行 48 个这样的实例。我们可以问问预估成本，现在是 30 美分，我猜大概 5 美元左右。看看。对，通过 OpenRouter 的 DeepSeek，5 到 7，还有一点 AWS 的东西。我就让它继续跑，我们现在回头看看，因为我想我们的转写设置已经好了。好，我想我们现在可以测试了。基本上，我们现在要做的只是粘贴 URL，对吧？点击 Start Pipeline。可以看到正在获取视频，对，正在提取音频。我知道这个模型，MAI-Transcribe 2.5，在 OpenRouter 上运行得超级快，所以这应该花不了多长时间。然后我们直接进入 DeepSeek，也是一个非常快的模型，把转写出来的所有数据处理成一个我们可以用于预测的数据集。哇，真快，非常棒。现在你可以看到我们有这样一条：Ed Elson 预测 Jensen Huang 将在 2027 年底前被免去 Nvidia CEO 的职务。我们可以在这里查一下。你可以看到关于这件事所说的全部内容，有他在这上面的观点，有转写文本。能用吗？"又到了每年的这个时候了。"对，能用。几个来自 OpenRouter 的模型，在 Codex 上一次快速的会话，我们就用这个漂亮的设置跑起来了。不过这个视频相当好消化。如果我们想对算力做一个深度研究呢？我们有这期来自 Odd Lots 的将近一小时长的播客：《一位大型算力买家目前怎么看市场》。那就看看如果我们把这个视频放进我们的语音流水线会发生什么，这会有多得多的数据，对吧？我们开始吧。当然，这会多花一点时间。

[600s - 720s]

Longer, but the value could be much higher. Transcription is done. Now we're gonna build our dataset, and that's it. That was really fast. So what do we have here now? As you can see, we have a bunch of different opinions. We're classifying into data. So what happens if we click export here? Now we can do this as just a text file for now. This is the transcription. Okay, I didn't want that. I was more thinking about the dataset, but that's fine. So if we wanted to, we can kind of be able to export the dataset. But you can see we have all this sorted now in types. So expectations, we can sort all of this, and this is very valuable data. Of course, I would need to work a bit more on it if I was gonna implement it into my startup. And the cost? How much did that cost us? Probably nothing, like ten cents. It's really getting very viable, and I need to think about this strategy in my own company soon. But yeah, just wanted to showcase how fast you can actually do this now, and there's so many options kind of when you are on OpenRouter. Did we actually spend anything? We have spent one dollar, not even that so far. This is super cheap, and I've been running the forecast for our time too, the Sikt bench. I think that's it for sixth speech, and I think this project worked out super smooth. Very happy with how it turned out, and I'm gonna think about implementing a headless version, of course, in my startup. So it's been a few hours, but our benchmark test is done. I think we spent like four hours or something, and we only had 13 invalid. So let's take a look at the yeah the balance now. I think we ended up with like seven dollars total for everything, and the benchmark is a lot of tokens, so you can see how cheap it is to actually run these open source models hosted on, for example, OpenRouter. So let's take a look. Okay, it's exactly kind of where I predicted it to be. So I'm kind of impressed actually. So DeepSeek ended up on fifth, beating out Haiku. You can see.

【译】更长时间，但价值可能高得多。转写完成了。现在我们要构建数据集，就这样，真的非常快。那么我们现在这里有什么？如你所见，我们有一堆不同的观点，正在分类成数据。如果我们点这里的导出会发生什么？现在我们可以先只导出为文本文件。这是转写文本。好吧，我不要这个，我更想要的是数据集，不过没关系。如果我们愿意，我们是可以导出数据集的。但你可以看到，现在所有这些都按类型整理好了，比如预期（expectations），我们可以对所有这些进行排序，这是非常有价值的数据。当然，如果我要把它落地到我的创业公司里，我还需要再多做一点工作。那成本呢？这花了我们多少钱？可能什么都不是，大概 10 美分。这真的变得非常可行了，我也得尽快在我自己的公司里考虑这个策略。总之，我只是想展示一下现在你实际上能多快地做到这件事，而且在 OpenRouter 上你有非常多的选择。我们真的花了钱吗？到目前为止我们花了 1 美元，甚至还不到。这超级便宜，而且这期间我也一直在跑预测，也就是 Sikt bench。我想语音这块就到这里了，我觉得这个项目进行得非常顺利，我对结果非常满意，我当然会考虑在我的创业公司里实现一个无头（headless）版本。已经过了几个小时，我们的基准测试跑完了。我想我们大概花了 4 个小时左右，而且只有 13 个无效结果。那我们现在来看看，嗯，余额。我想我们最终总共花了大约 7 美元，而基准测试要消耗大量 token，所以你可以看到实际运行这些开源模型——托管在比如 OpenRouter 上——有多便宜。我们来看看。好，它差不多正好落在我预测的位置。其实我还挺惊喜的。DeepSeek 最终排在了第五名，击败了 Haiku。你可以看到。

[720s - 805s]

We also beat, of course, Qwen by a mile, but it's not far behind 6.2 Astra here on our benchmark. This means that I can start maybe using DeepSeek 4.1 for some use cases here. It's not that far behind the kind of the frontier on my benchmark. Let's say I start some kind of fine-tuning job on DeepSeek, and it could maybe with the good enough data that I am collecting, maybe it could challenge both Fable 5.2 and 6.3 Astra. Who knows? This definitely is something I'm gonna look into. So yeah, that went super smooth, and I'm kind of happy with how much I spent on this. So this is kind of why I have been using OpenRouter for all my local stuff that I can't really host on my own computers. I think they have over 400 models. I think it's like 70 providers, and basically everything you need when it comes to text, image, video, speech, you can find on OpenRouter. It's just one key, it's one bill. You can also follow your credits. So a big thanks to OpenRouter for actually sponsoring this video. I really appreciate it. So if you haven't tried them yet, follow the link in the description and support the channel. That'd be really great. I hope you learned something from this project, and I really think you should also create your custom benchmarks. For example, by using OpenRouter to find what models suits your task the best. Thank you for tuning in. Have a great day, and I'll see you again soon.

【译】当然，我们也把 Qwen 甩开了一大截，不过在我们的基准测试上，它离 6.2 Astra 并不远。这意味着我也许可以开始在某些用例里使用 DeepSeek 4.1 了。在我的基准测试上，它离前沿并没有那么远。比如说，如果我针对 DeepSeek 启动某种微调任务，再结合我正在收集的足够好的数据，也许它就能挑战 Fable 5.2 和 6.3 Astra。谁知道呢？这绝对是我要研究一下的事情。总之，一切进行得超级顺利，我对这次的花费也挺满意的。这基本上就是为什么我一直在用 OpenRouter 来处理所有那些我没法真正托管在自己电脑上的本地任务。我想他们有超过 400 个模型，大概 70 家供应商，基本上在文本、图像、视频、语音方面你需要的一切都能在 OpenRouter 上找到。只需一个 key，只需一份账单，你还可以跟踪自己的额度。非常感谢 OpenRouter 赞助这期视频，我真的很感激。所以如果你还没试过他们，点击描述里的链接，支持一下这个频道，那就太好了。我希望你从这个项目里学到了一些东西，我也真的认为你应该创建自己的定制基准测试，比如通过 OpenRouter 来找出最适合你任务的模型。感谢收看，祝你今天愉快，我们很快再见。
