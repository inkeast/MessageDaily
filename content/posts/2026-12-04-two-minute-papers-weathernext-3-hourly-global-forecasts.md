---
title: "DeepMind WeatherNext 3：每小时刷一次全球预报，靠「哪里重要放大哪里」同时做准做省，但仍离不开物理模型"
date: 2026-12-04T00:44:30+08:00
draft: false
tags: ["灰色信源", "Two Minute Papers", "DeepMind", "Google", "AI for Science", "AI趋势"]
categories: ["podcast-summary"]
summary: "节目讲解 DeepMind 的 WeatherNext 3：主持人称新模型把全球预报从六小时一更压缩到每小时，办法不是整体加细网格，而是高空粗、地面细的多级缩放；训练数据从二手改为原始卫星与地面观测，主持人转述温湿度误差最多降四成、降雨误差最多降六成。局限在于仍需物理模型当拐杖、风场缺细节、权重不开放。核心判断：这是算力按重要性分配的一次落地，而非替代物理模型。"
---
## 先说结论

主持人称，DeepMind 的第三代天气模型 WeatherNext 3 把全球预报的更新间隔从传统物理模型的六小时压缩到一小时，靠的不是整体加细网格，而是「哪里重要就在哪里放大」：高空粗、地面细 [49s–100s]、[129s–187s]。它不再只学传统模型产出的「二手」数据，而是直接用原始卫星影像和地面观测训练；按主持人转述的论文数字，地面温湿度误差最多降四成、降雨预报误差最多降六成 [256s–290s]。但它仍要物理模型「当拐杖」，风场拿不到五公里级细节，本代权重也不开放 [302s–360s]。这条「按重要性分配算力」的思路已进入 Search、Maps 和 Gemini [364s–376s]。

## 信源说明

- 频道/节目：Two Minute Papers；视频标题：DeepMind Just Showed Us What AI Was Made For；发布 2026-12-02；时长 6 分 53 秒（据 YouTube 节目页）。
- 转写覆盖：4 段，[0s–413s]，共 413 秒，无缺口。
- 讲者：音频自报为 Two Minute Papers 的 Dr. Károly Zsolnai-Fehér（转写误作 Karo Jonaifahir，已校正），与 YouTube 节目页所列常规主持一致；核实级别：音频自述加节目页印证，全片单人讲述。
- 标题与内容基本相符，但音频只说「WeatherNext two」与「version three」，全名据节目页与 DeepMind 官网补足；「AI 为何而生」是主持人的价值判断。
- 口径：性能数字、图号与「43 页」均为主持人转述，本文未核对论文原文；音频未提及具体飓风案例、ensemble 或数据集名称，本文不补写。
- 转写方式：本地 Qwen3-ASR 自动转写，写作者人工校正专名（见文末校正表）；中文译文由译者据校正后英文译出。

## 一小时一次预报：先问「算完还来得及吗」

开场设想：飓风突然转向，原以为安全的城市瞬间陷入危险；河流决堤、山火逼近城市时，每省一分钟都是人命 [0s–24s]。主持人说，人类「预见未来」的超能力就是天气预报，但今天许多系统仍由手工设计的物理算法驱动，算完往往已经太晚，所以全球模型每六小时才更新一次预测——而六小时里能发生很多事 [24s–49s]。对照之下，DeepMind 的新系统每小时生成一次新预报 [49s–67s]。

他先泼冷水：上一代 WeatherNext 2 的时空分辨率远比物理方法粗糙，「有些情况下我不得不质疑它的用处」；到第三代才改口「这太惊人了」。他翻开 43 页论文挑要点来讲 [67s–98s]。

## 旧网格的问题：放大以后格点就散了

以往 AI 天气模型在地球上铺统一网格，看全球似乎够细，一放大格点就相距太远 [98s–115s]。新做法是放弃「一刀切」，把真实卫星影像与天气数据喂进一张包裹地球的共享网格（mesh）[115s–129s]。整体加细行不通：主持人算账，清晰五倍即每个高度层数据量二十五倍，会拖慢 [129s–153s]。

解法是只在细节要紧处放大：高空大尺度气流相隔很多英里采样仍有信息量，地面温度需要密得多的数据 [153s–171s]。模型被训练成同时输出多个缩放级别：高空宽而粗，地面「锋利」到能考虑局部丘陵与河谷 [171s–187s]。

## 不再抄传统模型的作业

第二处改动在数据。主持人说，多数天气 AI 不能直接看真实世界，而是在传统技术产出的二手数据上训练，其中的误差会被原样继承 [187s–209s]。解法很直接：不再依赖别的模型的「作业」，改用实时卫星和地面气象站的原始观测训练 [209s–227s]。以前不这么做，是因为「现实世界一团糟」：气象站城市密集、山区大片空白，卫星和传感器节奏各异，测量还带噪声 [227s–252s]。

效果按他转述的论文图表：图 3 显示在未见过的真实气象站上，地面温度与湿度误差最多降四成；图 4 显示直接用真实卫星雷达降雨数据训练后，降雨预报误差相比以往的物理与 AI 技术最多降六成 [252s–280s]。他的评价是，通常「便宜或准确二选一」，这次两者兼得 [280s–290s]。

## 三处短板与「AI 到底该做什么」

主持人以独立科学家身份列出三条局限 [290s–302s]：一是不能完全单干，仍要传统物理模型当「拐杖」，旧偏差没消失只是变小；二是单次预报有时出现奇怪的六边形伪影，是网格的残留；三是温度和湿度有五公里级站点放大，风没有 [302s–330s]。

总判断依然明确：这是巨大飞跃，是会救命的工作，「是 AI 研究最好的产出之一」[330s–347s]。开放方面，浏览器可免费试用实时全球预报，但本代权重不开放——他补一句「我也想知道为什么」，上一代是开放的 [347s–360s]；模型正在 Search、Maps 和 Gemini 中推出，研究者可以查看卫星与降雨数据集 [360s–382s]。全片单人讲述，保留均来自主持人本人，节目无反方意见，也未独立验证；「会救命」是价值判断，非已证实的后果。

## 行业机制与启发

**链条一：算力怎么分，决定预报多快。** 全球预报从六小时一更到一小时一更 [49s–67s]；直接原因是均匀网格改成高空粗、地面细的多级缩放，只在要紧处花算力 [129s–187s]；应急决策者得到更长预警窗口，物理模式的时效优势被压缩。二阶影响是预警从「定时发布」变成「持续刷新」（推断）。观察指标：官方气象机构是否把 AI 预报纳入业务。启发：预算固定时先问「哪里值得细」。

**链条二：数据从二手转一手，误差来源随之改变。** 直接用原始卫星与地面观测训练 [209s–227s]，因为二手数据会把传统系统的误差传给 AI [187s–209s]；模型得到精度（主持人转述降四成、六成），代价是脏数据的工程量 [227s–252s]。二阶影响是数据管线成为天气 AI 的壁垒（推断）。观察指标：论文是否公开数据管线。启发：「干净但二手」与「脏但一手」是同一道选择题。

**链条三：开放是分层的。** 浏览器免费、接入 Search/Maps/Gemini，但本代权重不开放，与上一代相反 [347s–382s]；谷歌得到生态入口，研究者失去复现与审计的抓手。二阶影响是外部验证更依赖开放数据集而非模型（推断）。观察指标：权重是否后续放出。启发：评价「开放」，先问开放的是哪一层。

**这意味着什么。** 三条合起来，WeatherNext 3 是可复用的取舍，而非替代。接下来看官方机构是否采用、权重是否放出、风的盲区是否补齐；在此之前，文中数字按「节目转述」对待。

## 参考来源

- 节目：Two Minute Papers，《DeepMind Just Showed Us What AI Was Made For》，2026-12-02，https://www.youtube.com/watch?v=qDpU-JsDfz4
- 专名核对：DeepMind 官网 WeatherNext 页面，https://deepmind.google/science/weathernext/ （仅用于核对模型名称，不作为本文事实来源）
- 站内相关：同一频道讲解 DeepMind AlphaGenome 2 的文章，https://inkeast.github.io/MessageDaily/posts/2026-11-21-two-minute-papers-alphagenome2-gene-switches/

文中所有主持人口径均为视频中的陈述，本文未做独立核实。

## ASR 校正表

| 原文 | 校正 | 依据 |
|---|---|---|
| with Dr. Karo Jonaifahir | with Dr. Károly Zsolnai-Fehér | 音频自报节目名与主持姓名；Two Minute Papers 常规主持为 Károly Zsolnai-Fehér（据 YouTube 节目页），转写为音近误拼 |
| This is two-minute papers with | This is Two Minute Papers with | 节目官方名称为 Two Minute Papers，转写未大写 |
| WeatherNext two research work | WeatherNext 2 research work | 指上一代模型 WeatherNext 2，口语数词转写为单词，统一为官方写法 |
| are cut up by forty percent | are cut by up to forty percent | 转写疑似语序颠倒；同段下一句同构表述为 "cut rain forecast errors by up to sixty percent" |
| in search, maps, and Gemini | in Search, Maps, and Gemini | 指 Google Search、Google Maps 与 Gemini 产品名，转写未大写 |

## 转写原文（修正版）

[0s - 120s]

Imagine a hurricane suddenly changing direction. An entire city we thought was safe is now suddenly in danger. If we had a tool that allowed us to peer into the future, that could save thousands and thousands of lives. When rivers burst their banks or wildfires are threatening cities, every minute we can save means precious human lives being saved. But we humans have a remarkable superpower. We can see into the future. We do it every single day with weather forecasts. And many of these systems we use today are powered by traditional, handcrafted, physics-based algorithms. And amazing as they are, there are still limitations. They take a long time to compute, and by the time the computation is done, it's often too late. So global models only update their predictions every six hours to make sure it finishes in time. But a lot can happen in six hours. And now, hold on to your papers, fellow scholars, because DeepMind's new AI system can generate a new forecast every hour. But not so fast. Their earlier WeatherNext 2 research work had this kind of spatial and temporal resolution. Well, that's not great, is it? This is way more coarse than real physics-based methods, and in some cases, I have to question its usefulness. But now, here is version three. Whoo! That is absolutely amazing. How did they do that? Well, we pull up the research paper. Forty-three pages. Not to worry. Look, I'll try to grab the important points. So first, older AI models put a grid onto planet Earth and use that. Now, this looks relatively detailed if we look at the whole planet. But as we zoom in, oh oh, look, the grid points are now so far away from each other that they stop being useful. So how do they solve it? Well, they ditch the one-size-fits-all.

【译】想象一下，一场飓风突然转向。一座我们原以为很安全的城市，转眼间就陷入危险。如果我们有一个能窥探未来的工具，就能挽救成千上万的生命。当河流决堤、野火逼近城市时，我们每争取到一分钟，都意味着宝贵的生命得以保全。而我们人类其实拥有一项了不起的超能力：我们能预见未来。我们每天都在用天气预报做这件事。如今我们使用的许多预报系统，背后都是传统的、手工设计的、基于物理的算法。它们尽管已经很了不起，却仍有局限：计算耗时太长，而等算完的时候，往往已经来不及了。所以全球模型为了确保按时算完，每六个小时才更新一次预报。可六个小时里能发生太多事了。好了，各位学者，抓稳你们的论文——DeepMind 的新 AI 系统已经可以每小时生成一份新的预报。不过先别急着激动。他们早先的 WeatherNext 2 研究工作，空间和时间分辨率是这个水平。嗯，这可不怎么理想，对吧？比起真正的基于物理的方法，这要粗糙得多，在某些场景下，我甚至得怀疑它到底有没有用。但现在，请看第三代版本。哇哦！这简直太惊人了。他们是怎么做到的？我们来翻一翻论文——四十三页。别担心，我会尽量把要点拎出来。首先，较早的 AI 模型是在整个地球上铺一张网格（grid），然后基于它来计算。如果看整个地球，这张网格看起来还算比较精细。可一旦放大，哦豁，瞧，网格点之间的距离变得太远，以至于不再有用了。那他们是怎么解决的呢？答案是：彻底抛弃「一刀切」的思路。

[120s - 240s]

Great. Screw that. Instead, scientists fed real satellite images and weather data into one shared mesh that they wrapped around the Earth. So let's make this data sharper, right? Well, making the planet five times sharper means twenty-five times more data per altitude. That slows things down. And yep, you guessed it right. We just said that time is of the essence, so you can't do that. So how on earth do you solve that, dear fellow scholars? This is Two Minute Papers with Dr. Károly Zsolnai-Fehér. Well, instead, they zoom in only where the detail actually matters. Big upper air patterns can be sampled many miles apart and still be informative. But ground temperature, where you and I actually live, around the papers lab, we need a lot denser data for that. To solve that, they taught this AI to output different zoom levels at the same time: wide and coarse views up high in the sky and razor sharp views right down on the ground, so it can take local hills and valleys into account. But wait, because the problems don't end there. Few people know, but most of these weather prediction AI systems can't look at the real world directly. They are trained on second-hand data made by traditional techniques. Why is that a problem? Well, any errors that are baked into those systems are inherited by the AI too. So what is the solution? Well, stop relying on other models' homework. Instead, train on raw real-world observations too, like live satellites and real weather stations on the ground. Wait, what? That sounds so straightforward. Why did they not do this in the first place? Well, because I don't know if you fellow scholars noticed, but the real world is a mess. Weather stations are scattered unevenly. We have a ton of them around cities with giant gaps.

【译】没错，让「一刀切」见鬼去吧。科学家们转而把真实的卫星图像和气象数据灌进一张共享网格（mesh）里，并把它包裹在整个地球上。那我们干脆把这些数据做得更精细，行不行？问题是，把整个地球的精度提高五倍，意味着每个高度层的数据量要增加二十五倍。这会让计算慢下来。没错，你猜对了——我们刚刚才说过时间就是生命，所以这条路走不通。那亲爱的各位学者，这到底该怎么解决呢？这里是 Two Minute Papers，我是 Károly Zsolnai-Fehér 博士。他们的办法是：只在细节真正重要的地方才放大。大尺度的高空气流形态，采样点相隔很多英里也依然能提供有效信息。但地面温度——也就是你我真正生活的地方，就在咱们 Two Minute Papers 实验室附近——就需要密集得多的数据。为了解决这个问题，他们让这个 AI 同时输出不同的缩放级别：高空中是宽广而粗糙的视野，地面上则是如刀锋般清晰的视野，这样它就能把当地的山丘和山谷都考虑进去。但是等等，问题还不止这些。很少有人知道，大多数这类天气预报 AI 系统其实无法直接观测真实世界。它们是用传统技术生成的二手数据训练出来的。这有什么问题？那些系统里固有的任何误差，也会被 AI 原封不动地继承下来。那解决办法是什么？别再依赖别的模型替你做好的家庭作业了，改用真实的原始观测数据来训练，比如实时的卫星和地面上真实的气象站。等等，什么？这听起来也太直白了，他们一开始怎么不这么做？因为——不知道各位学者有没有注意到——真实世界是一团乱麻。气象站分布得极不均匀，城市周边密密麻麻一大堆，中间却留着巨大的空白。

[240s - 360s]

Over mountains. Also, satellites and sensors run on different schedules. Their measurements are noisy too. Well, using clean second-hand data suddenly doesn't sound that bad, right? Except that it's not good enough. So, did the real data work? Figure three reveals that when tested on unseen real-world weather stations, the ground temperature and humidity errors are cut by up to forty percent. Wow! In Figure four, training straight on real satellite radar rain data, they cut rain forecast errors by up to sixty percent compared to previous physics and AI techniques. That is insane. Usually, the problem is you get cheap or you get accurate. Choose one. But this is both more accurate and cheaper at the same time. Absolutely insane work. Now, I am an independent scientist. I am not afraid to criticize the work and point out the limitations too. So, is it perfect? No. Here are three areas where it struggles. One, it cannot go completely solo. It still needs traditional physics models as a crutch, so the old biases are not gone, but they are smaller. Two, individual forecasts sometimes show weird hexagonal artifacts. Why? Well, these are the leftovers of the mesh this technique uses. Three, it still has some blind spots. Temperature and moisture get that amazing five-kilometer station zoom, but wind does not. So, this is a huge leap forward, and this is a work that is going to save lives. No question about it. And I think because of that, this is one of the best things that came out of AI research. It is doing a lot of good for us. What a time to be alive! Oh, and you can try it for free with live global forecasts in your browser. Model weights are not available for this one. I wonder why though. As for version two, they were.

【译】那些空白，就在山区上空。另外，卫星和各类传感器各跑各的时间表，测量结果也充满噪声。这么一看，用干净的二手数据突然就没那么糟了，对吧？可惜它还是不够好。那么，真实数据到底管不管用？图 3 显示，在从未见过的真实世界气象站上测试时，地面温度和湿度的误差最多降低了百分之四十。哇！在图 4 中，直接用真实的卫星雷达降雨数据训练，相比以往的物理方法和 AI 技术，他们把降雨预报误差最多削减了百分之六十。这太疯狂了。通常情况下，你要么便宜，要么精准，二者只能选一个。但这个工作同时做到了更精准又更便宜。绝对是疯狂之作。不过，我是一名独立的科学家，我也不怕批评这项工作、指出它的局限。那么，它完美吗？不。以下是它仍然吃力的三个方面。第一，它还不能完全单打独斗，仍然需要传统的物理模型当拐杖，所以旧的偏差并没有消失，只是变小了。第二，单次预报中有时会出现奇怪的六边形伪影。为什么？因为这是该技术所用的网格留下来的痕迹。第三，它仍然有一些盲区。温度和湿度能享受那种惊人的五公里级站点缩放，风却不行。所以，这是一次巨大的飞跃，而且这是一项必将拯救生命的工作，这一点毫无疑问。也正因如此，我认为它是 AI 研究最好的成果之一，它正在为我们做很多好事。活在这个时代真是太棒了！哦对了，你现在就可以在浏览器里免费用它查看实时全球预报。不过这一代的模型权重没有公开。我倒是很好奇为什么——毕竟第二代是公开了的。

[360s - 413s]

So, here's hoping. But I still think this is incredible. They are also rolling it out in Search, Maps, and Gemini, so you might already be benefiting from it. Once again, it is not even close to perfect, but man, what a leap forward! And if you're a researcher, you can look at the satellite and rain data sets too. I use Lambda to reproduce AI research papers often in minutes. It's great to train your own models, fine-tune an existing one, run inference, text to image or video, easy peasy. Running a DeepSeek chatbot or agent, super fast, super reliable. Lambda gives you powerful NVIDIA GPUs to run your own experiments. I test ideas from papers I cover, and moments later, results. Love it. Seriously, try it out now at lambda.com/papers.

【译】所以，希望有一天能公开吧。但我依然觉得这令人难以置信。他们也正在把它推广到 Google 搜索、Google 地图和 Gemini 中，所以你可能已经在受益了。再说一次，它离完美还差得远，但是，天哪，这是何等的飞跃！如果你是研究者，你还可以查看卫星与降雨数据集。我经常用 Lambda 在几分钟内复现 AI 研究论文。用它来训练自己的模型、微调现有模型、跑推理、文生图或文生视频，都轻轻松松。跑 DeepSeek 聊天机器人或智能体，超快、超可靠。Lambda 为你提供强大的 NVIDIA GPU 来运行你自己的实验。我测试我所介绍的论文里的想法，片刻之后就能看到结果。爱了。说真的，现在就去 lambda.com/papers 试试吧。
