---
title: "DeepMind 动画短片幕后：讲者称「不是纯度测试」，让视频模型迁就动画师的手而不是文本提示"
date: 2026-12-18T01:07:06+08:00
draft: false
tags: ["灰色信源", "DeepMind", "Google", "影视", "视频生成", "图像生成"]
categories: ["podcast-summary"]
summary: "Google DeepMind 频道 2026-12-14 上传的 13 分 20 秒幕后花絮，多人混剪、无说话人标签。讲者称短片是动画行业的试验田，项目目标是「一部好电影」加生成模型展示、「不是纯度测试」；动画师称文本不是动画师的思维方式，团队改用视频输入与遮罩控制模型，把手绘表演迁移成绘画风格；一位讲者称模型从概念画里学到了两点透视，工程师也亲手做镜头，最后归结为人的愿景、决策与品味。这是 DeepMind 自家宣传内容，数字与评价均为节目口径。"
---

## 先说结论

这是 Google DeepMind 自家频道 2026-12-14 发布的幕后花絮，记录动画短片《Dear Upstairs Neighbors》怎么做出来，本质上是对自家生成模型的宣传内容——本文转述的所有数字与评价都是节目口径，不构成独立评价。

核心变化在于控制的模态：团队没有让动画师去写提示词，而是把模型的输入换成视频——动画师自己的「母语」——再由模型把手绘表演迁移成绘画风格。一位讲者称，正是这一点「让这部电影做得成」[360s–480s]；一位动画师出身的讲者则把道理说得更直白：市面上的模型主要靠文本控制，「而这完全不是动画师的思维方式」[120s–240s]。

真正的矛盾是项目自带的双重目标：既要做一部好电影，又要成为 GDM 生成模型的展示窗口。讲者用一句「这不是纯度测试」化解它——手绘、2D、3D、生成模型混用，「用尽书里的每一种招数」，只要电影看起来、感觉起来不一样 [0s–120s]。

一个意外发现值得记住：一位讲者称模型从概念画里学到了「两点透视」这类连创作者都没意识到的结构，于是概念画从参考资料变成了控制模型的界面 [480s–600s]。读者应当关心这条视频，因为它给出了一个可检验的说法——AI 视频工具的价值不在「更快的文生视频」，而在控制方式是否匹配专业者的思维；但片中没有任何效率数据，不能据此推断这种工作流更快或更便宜。

## 信源说明

- **频道与节目**：Google DeepMind 官方 YouTube 频道，「Behind the scenes of Dear Upstairs Neighbors」，[https://www.youtube.com/watch?v=PG61RxSb-Sk](https://www.youtube.com/watch?v=PG61RxSb-Sk) ，2026-12-14 上传，时长 800 秒（13 分 20 秒）。节目简介称，这是一部由 Pixar 与 DreamWorks 校友、一位奥斯卡奖得主与 Google DeepMind 的 AI 研究员共同制作的动画短片的创作过程。官方章节：0–78 秒项目愿景；78–171 秒故事与创意起源；171–255 秒协作与工作流；255–414 秒开发视觉风格；414–533 秒把 AI 整合进制作；533–638 秒打磨镜头与高潮；638–800 秒人的创造力的角色。
- **性质与披露**：这是 Google DeepMind 自家频道发布的影片宣传/幕后内容，功能是展示自家生成模型在真实制作中的表现。片中「哦我的天」「太美了」等反应是节目选择保留的节目口径，本文不替其背书；片中数字（如 7,200 帧）均写「讲者称」。
- **讲者身份**：多人访谈混剪，转写与官方字幕都没有说话人姓名，音频也未自报姓名，文中归属按内容推断并标「疑为」：「楼上邻居的故事是我疫情期间写的」疑为导演 Connie He（公开报道印证）；「当 Connie 和我来到 DeepMind」疑为制片人 Márcia Mayer；「投入计算机图形学近 50 年」疑为执行制片人 Glenn Entis（PDI 联合创始人）；「我又跑了一轮 Juno 微调」是一位研究员。核实依据为 AWN、Animation Magazine 与 Google 官方博客的公开报道所列团队名单，但无法把名单逐一对应到具体引语。节目简介提到的「一位奥斯卡奖得主」，公开报道未点明是哪一位，本文不作指认。
- **标题与内容**：标题「Behind the scenes of Dear Upstairs Neighbors」与内容相符，全片确为该片幕后；未见 UP 主改写标题的痕迹。
- **转写方式与覆盖**：英文 ASR 转写 7 段 [0s–800s] 全部读完并覆盖，无空白或受损时段。转写专名已按视频官方人工字幕校正（见文末 ASR 校正表）；官方字幕另用于判断说话人切换与核对专名，不作为内容来源。官方字幕在高潮段另有一句「最后在 Premiere 里合成」，本地转写缺失，正文未采用该句。
- **声明**：本文为转写整理与归纳，数字与说法归属节目与讲者，未做独立核实。

## 短片是试验田：目标是「一部好电影」，而不是「纯度测试」（[0s–240s]）

视频开篇没有产品介绍，而是一位资深计算机图形学出身的讲者（自称投入这一行近 50 年，疑为执行制片人 Glenn Entis，音频未自报姓名）给短片定位：短片是动画行业的「实验试验田」（experimental test bed），真正驱动创新的正是它。这位讲者把自己进入这个行业的原因归于计算机动画的创作吸引力，并称「我们正处在一个奇迹的时代」，这种吸引力此刻「正在磕类固醇」（on steroids，意为被成倍放大）。这是 Google DeepMind 自家频道发布的幕后内容，这类判断属于节目口径，下文同样按「讲者称」处理 [0s–120s]。

紧接着，一位讲者给项目定下双重目标：做一部出色的动画电影，同时它必须成为 GDM 生成模型的展示窗口（GDM 疑为讲者对 Google DeepMind 的口头缩写，官方字幕同样写作 GDM）。这位讲者特意补了一句：「这不是纯度测试」（This is not a purity test）——团队会用尽「书里的每一种招数」把电影做好，但前提是这部电影看起来、感觉起来都应当与以往不同 [0s–120s]。换句话说，「用了多少 AI」不是评价指标，「电影本身是否成立、是否不一样」才是。

随后是一段带「Okie dokie」口头禅开场的故事梗概：一个女孩深夜还在工作，累得起身倒在床上；她开始听到楼上的声音，抓起扫帚冲着天花板喊「嘿，能安静点吗？」；突然之间，两个巨大的音箱从楼上降下来；镜头跟着声波进入她的眼睛、进入她的灵魂，让观众感受到她内心的疯狂 [0s–120s]。中间还插进一句轻松的闲聊——一位讲者说自己以前也有这么一位邻居，大家叫他「混凝土鞋先生」，不对，「混凝土拖鞋先生」[120s–240s]。

采访者在这里提出两个问题：一是说看故事板和情绪板（mood board）时，走到那些「很有幻觉感」的部分让自己格外兴奋；并追问影片结尾为什么选择「略微留一个未解的结局」。需要说明的是，这两句是提问而非结论，而且音频里并没有出现对「留白」的直接回答——剪接之后紧接着的是导演对故事来源的解释 [120s–240s]。

这位讲者（疑为导演 Connie He，公开报道称该片的故事由她在疫情期间写成）说：「楼上邻居」的故事是她疫情期间写的；当时她住在公寓里，邻居制造了大量「疯狂的噪音」，她心里有太多愤怒，觉得必须释放出来，「但是要用一种健康的方式」，于是把它变成了一部短片 [120s–240s]。这解释了影片的情节为何从「拿扫帚喊安静」开始——它来自一个真实的生活处境，而不是从模型能力倒推出来的题材。

再往后，一位与导演一同加入 DeepMind 的讲者（疑为制片人 Márcia Mayer）说明了团队组建的初衷：「当 Connie 和我来到 DeepMind 时，我们非常想重现早期 CG 动画时代的氛围——那时艺术家和真正在开发技术的人紧密地一起工作，去做全新的东西」[120s–240s]。换句话说，这支由 Pixar 与 DreamWorks 校友、一位奥斯卡奖得主和 DeepMind 的 AI 研究员组成的团队（节目简介语），刻意复制的是上世纪九十年代艺术家与程序员挤在同一间屋里的协作方式。

这条思路在一段制作会议的片段里落到了操作层面：屏幕上是一份时间表，一位讲者坦白说，「这是一个基于对事情实际走向一无所知画出来的粗略时间表，测试阶段会告诉我们事情会怎么发展」[120s–240s]。面对从未用过的工具，团队没有假装能提前规划，而是把「测试」本身写进计划——这个态度贯穿了后面的全部工作流，也引出了下一个问题：到底该用什么方式去控制这些模型。

## 「文本不是动画师的母语」：测试阶段与两种控制策略（[120s–360s]）

测试阶段具体怎么试？会议片段给出了两个层次。一位研究员先提出最朴素的问题：「能不能进你最喜欢的文生图（text-to-image）系统，生成一帧好看的首帧？」对面的人应了一声「嗯」[120s–240s]。这条路径音频没有交代最后有没有被采用，但问题本身的形态很说明问题：文本只被寄望于产出一张静帧，而不是直接产出运动。另一位研究员则解释了为什么团队要做这么多镜头：这样做是为了让大家「分头散开」（fan out），既去试那些显而易见的流程，也去试不那么显而易见的路径——转写与官方字幕都写作 in obvious ways，疑为 non-obvious，无法确认——总之是「对同一个问题的多路进攻」[120s–240s]。大量镜头不只是工作量，更是并行探索的载体。

沿着这条线，一位动画师出身的讲者点出了最核心的摩擦：「市面上你看到的大多数模型，控制它们的主要方式就是文本，而这完全不是动画师的思维方式」[120s–240s]。紧接着一位研究员把话说得更直接：「我想稍微推回一下『最好的工作流是文生视频』这个想法。我不同意。」这位研究员把控制一样东西的策略分成两种：一种称为 directive（指令式）——「我完全不懂你的专业领域，但我可以用语言描述我想要什么，然后相信你有专业能力把它做好」；另一种称为 manipulative（直接操纵式）——「你让开，让我自己来」[120s–360s]。

用他自己的例子来理解，指令式是一个外行委托内行的姿态：我不懂你的手艺，只能说出我想要的结果。这对客户向设计师下需求很合适，但动画师本人就是那个内行——让内行只能用外行的语言说话，等于绕开了这位内行最值钱的部分。所以按这位讲者的说法，动画师需要的是「直接操纵式」：不是把脑中的画面翻译成一段提示词再祈祷模型理解，而是直接上手摆弄画面本身。这一段解读是本文根据讲者原话做的归纳 [240s–360s]。

值得注意的是，同一部影片的声音工作坊里，团队用的恰恰是指令式方法：有人用「琶音的感觉、恶魔般的感觉」这样的词描述想要的声音，然后试听、再调整 [600s–720s]。这提示两种策略并不是对错之分，而是取决于哪种表达方式对该专业的从业者来说是原生的——动画师思考的是画面和动作，做声音的人习惯用形容词和类比来沟通。这一对照同样是本文的归纳，节目并未把两段放在一起比较。

回到视觉这边。DeepMind 不久前在 Nano Banana 3 的宣传片里把卖点概括为对作品的「完全掌控」（见本站对那支宣传片的整理：[https://inkeast.github.io/MessageDaily/posts/2026-12-10-deepmind-nano-banana-3-trailer-creative-control-official-context/](https://inkeast.github.io/MessageDaily/posts/2026-12-10-deepmind-nano-banana-3-trailer-creative-control-official-context/) ），而这部短片的幕后恰好给出了「掌控」在动画生产里的具体含义：不是更长的提示词，而是换一种输入模态，让专业者用自己习惯的语言说话。讲者本人并未提及那支宣传片，这一对照是本文的归纳 [240s–360s]。

问题在于，说「不用文本」容易，真正做起来要回答两件事：模型如何接受动画师的输入，以及模型的输出如何保持艺术家定下的样子。前者在本片里的答案是视频输入，后者的答案是先有表演、再迁移风格——这两点构成了下一节的内容。而在讨论它们之前，还得先弄清这部短片到底要做成什么样的视觉风格，因为整个工作流都是围绕这个风格的要求倒推出来的 [240s–360s]。

## 会随情绪演变的绘画风格，与 7,200 帧的手绘难题（[240s–480s]）

一位艺术家这样定义本片的创作挑战：「创造一种随时间演变的艺术风格，并把观众与角色的感受连接起来」[240s–360s]。这位艺术家解释这个想法的来源：从小受抽象当代艺术启发——你可能不知道画里画的是什么具体物件，却能感觉到艺术家想传达的情绪；因为又热爱动画，所以一直在想「怎么把这类艺术带进这个媒介」[240s–360s]。换句话说，风格不是装饰，而是叙事本身的一部分：角色越崩溃，画面就该越偏离常规。

接下来是一段对着镜头的概念艺术片段，一位概念艺术家以「Hi,朋友们」开场，展示自己为项目做的探索：这种丙烯（acrylic）质感「真的模仿了我们角色听到那些噪音时的感受」；背景远看全是黑的，但凑近看会发现里面有很多层次和颜色，这也制造出「一点点混乱的感觉」[240s–360s]。这段话把「风格随情绪演变」落到了材质层面——噪音对应的是颗粒、层次与失控，而不是某种固定的滤镜。

然后是整部影片面临的核心工程难题。一位讲者说：影片的风格是一种「绘画感」（painterly）很强的风格，在传统 CG 里非常难做到；用 2D 手绘在物理上是可以做到的，「但你不会为了让它看起来像一幅活的画，就去手绘 7,200 帧」[240s–360s]、[360s–480s]。7,200 帧是讲者口径的数字，公开报道写的是约 7,000 帧，本文按音频记录。这句话说清了生成模型在这个项目里的位置：它不是替代艺术家，而是承担「把艺术家的画法铺满全片每一帧」这件物理上可行、人力上不可承受的事。

同一思路也被明确写进了团队的价值观。一位讲者说：「艺术家是这个项目的骨干。所有动画、所有概念艺术，一切一切都是艺术家创作的。因此它会呼吸，它能与你连接」[360s–480s]。这是 DeepMind 自家频道的表述，读者可以把它理解为团队对「人主导、模型辅助」这一定位的公开承诺，而非经过独立核实的结论。

模型一侧的工作，则由一位研究员在另一段现场片段里交代：「既然昨天我们谈了 Ada 的表情，我又跑了一轮 Juno 微调（fine tuning）。这些是 Yingzong 的画，我就是在所有这些画上训练的」[360s–480s]。Juno 在官方字幕里同样写作 Juno，疑为内部模型名，音频没有解释它是什么；Yingzong 按公开报道对应制作设计师 Yingzong Xin。这段对话的后半截更有意思：一位艺术家凑过来看屏幕，问「等等，这些是生成的还是……」，然后脱口而出「哦我的天」；另一位讲者接话说「是的，挺酷的，我很惊讶」；研究员补充，Yingzong 还在画几张，等有了之后可能会加进训练集 [360s–480s]。「哦我的天」是节目自己的反应镜头，但它说明了一件事：定制训练的结果，连创作者本人也需要确认是不是生成的。

不过，真正让这部片子「做得成」的，一位讲者说得非常明确：「让我们能把这部电影完成的是，我们能够用一种对我们来说原生的模态来控制视频模型——用视频作为输入，而不只是文本」[360s–480s]。这句话回应了上一节那位动画师的抱怨：既然文本不是动画师的母语，那就不要让动画师写文本，而是让他们交动画。

具体流程由一位动画师讲清楚：「第一步永远是把自己放进角色的处境里。」有一个镜头他们决定用 2D 动画来做，因为那是一种「极端的情绪」，他们不认为用 3D 角色能够达到；而在他们的制作流程里，这就是一个镜头「最接近完成」的状态 [360s–480s]。接着是分工的原则：「任何一个需要角色表演非常细腻、非常具体的镜头，我们都由动画师手绘动画；然后我们用生成模型，把艺术风格本质上迁移到那段动画表演上——既尊重动画师放进去的所有细微之处，也尊重概念艺术的所有细节和美感」[360s–480s]。表演归人，质感归模型；模型学到的是 Yingzong 的画法，而不是另起炉灶。

## 模型学到了「两点透视」：从惊讶到有意控制，高潮镜头分层生成（[480s–720s]）

风格迁移跑通之后，团队得到了一个没有预料到的结果。一位讲者回忆：「当我看到模型能从概念艺术里学到什么时，我发现它们不只是在对它进行表面模仿，而是在学习连我们自己都不知道存在于其中的深层结构性艺术概念——比如两点透视（two-point perspective）。对我来说那是一个很大的『啊哈』时刻。」这位讲者随即说出了这个发现的后果：「现在我们可以去想，怎样更有意识地制作这些画，并且有目的地用它来控制模型学到什么」[480s–600s]。训练数据从「参考资料」变成了「控制界面」：艺术家画得越有意图，模型学到的结构就越可控。这个观察是讲者的个人判断，音频中没有给出任何量化对比。

与此同时，工作仍在「还很早期」的阶段反复打磨。一段评审对话里，一位艺术家请同事看背景：「我觉得我的反应是，这一笔看起来是一笔很大的笔触。我觉得我们需要一种非常 gritty（砂砾感）、非常厚重的东西」；另一位指着两张对比图说，「这张细节多得多，那张就真的太光滑了」；接着有人总结，「我们在找的还是很干的质感，如果能让它和动画匹配起来，我觉得会带来一种真正新的东西」[480s–600s]。gritty 一词在官方字幕里写作 oily（油润），两者都是颜料质感的描述，音频无法确认，本文保留转写。

真正的硬骨头是高潮段。一位讲者在展示概念艺术时说：「影片最大的未知数就是高潮。场景里有太多不同的元素需要用不同的方式处理：音符需要某种特定的质感，Ada 本人需要某种特定的风格，从音箱落下来的流星和光束需要一种泼溅颜料（splattering paint）的风格。所以我的做法基本上是把每一层独立生成」[480s–600s]。把「一个镜头」拆成「若干层各自生成」，既是控制手段，也是对模型能力边界的承认——一次生成处理不了这么多互相冲突的风格要求。

视觉之外，声音也遵循同一套逻辑。影片片段里传来一串「Wake up!」的尖叫；录音棚里有人说「就是这样，就是这样」，接着又有人笑着说「我爱干这个」[600s–720s]。一位讲者说明了声音方面的目标：「这个项目的概念是要有从未被听到过的声音，那一直是我们追求的东西。我们得到的是不是我在任何别的地方都做不出来的东西？」[600s–720s] 换句话说，衡量标准不是「做得快不快」，而是「没有它做不做得出」。

接下来的试音片段里，有人在描述想要的声音——「琶音的感觉（arpeggio vibe），恶魔般的、恶魔般的感觉，琶音」——然后试听，评价「这个真的很棒，这个我也喜欢」，还有一句「前面是毛茸茸的橡皮筋」（转写如此，具体所指不明）[600s–720s]。一位讲者把这类尝试概括为：「我们真的是在试探用这些 AI 工具能做到多有创意」[600s–720s]。这些都是节目自己的记录，没有给出具体用了什么工具、多少次尝试，读者不必把它当作可复现的流程。

这一节里所有进展——两点透视、干质感与光滑的来回、分层生成——都有一个共同前提：有人既懂模型又在做镜头。那部分内容，也就是工程师真正上手做镜头工作的经历，是最后一节的主题 [600s–720s]。

## 像爵士即兴：工程师亲手做镜头，人的品味留下（[600s–800s]）

前面反复出现的「有人既懂模型又在做镜头」，在一位讲者口中变成了明确的分工描述：「我们合作得非常紧密，工程师不仅负责创建和训练我们用来做这部电影的模型，还负责做镜头工作本身」[600s–720s]。这和影片开头制片人（疑为 Márcia Mayer）想重现的「早期 CG 时代艺术家与技术开发者紧密协作」是同一件事的两端：不只是坐在一起，而是研究员直接承担产出一帧画面的工作。

一位讲者（疑为参与做镜头的工程师）描述了这种工作带来的感受变化：「当我真正到了能用所有这些不同的遮罩（mask）来控制我所看到的每一个方面的时候，它开始感觉有点像爵士乐，有点像即兴」[720s–800s]。遮罩是图像处理里用来限定「只改这一块」的工具；当控制的粒度细到每个局部都能单独调整，操作就从「填提示词、等结果」变成了边看边改的即时反馈。旁边另一位讲者看着屏幕说，「这东西太美了，当你这样把它抽象出来的时候，太美了」[720s–800s]。

更有意思的是接下来这句。一位讲者回忆：「那是这部影片上最有趣的时刻之一，感觉非常有创造性。如果我全是手绘，不会有这种感觉；如果我在写代码，也不会有这种感觉」[720s–800s]。这位讲者既会手绘也会写代码，因此认为这种创作愉悦是两种单独角色都给不了的——它来自两者的混合。这句话是个人体验，但它点出了一个可以观察的现象：新工具带来的不是「更快」，而是一种此前不存在的工作状态。现场随即传来「我觉得我们只是刚触到我们能怎么做的表面」，以及对试音的来回——「对，感觉对了」「这样？」「对」「听起来真的很痛」，伴着笑声 [720s–800s]。

这种「机械部分交给工具、判断留在人手里」的分工，与本站整理过的 Matthew Berman 关于 AI 剪辑的讨论有可比之处：他称剪辑里「点击与拖拽」的操作层基本解决、讲故事丝毫未解决（[https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-ai-video-editing-fable-52-scarlet-creative-director/](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-ai-video-editing-fable-52-scarlet-creative-director/) ）。本片讲者的版本更具体一些：操作层不是被「解决」，而是被工程师用遮罩即兴地「演奏」出来；留下来的仍然是品味。需要说明，这个对照是本文的归纳，节目并未提及任何行业讨论 [720s–800s]。

影片对「人的部分」的表述有两位讲者。一位说：「人的创造力是唯一最重要的事情。人与人之间的沟通有某种特别之处——我们会回应另一个人在想什么、感受什么、经历过什么，这是有原因的」[600s–720s]。另一位收尾：「我越是和 AI 一起工作，越是发现人身上重要的是什么：是我们的愿景，是我们的决策，是我们的品味。这些是在我们之内的东西」[720s–800s]。中间还夹着一段轻松的互问——「你有过吵闹的邻居吗？」「有」「我也当过那种烦人的邻居」[600s–720s]——提醒观众这一切仍是从一个真实的生活烦恼开始的。

需要提醒读者的是这条视频的性质：它由 Google DeepMind 自家频道发布，功能是展示自家生成模型在真实制作中的表现，因此片中的「哦我的天」「太美了」都是节目选择保留的反应，不能当作对模型效果的独立评价。音频里也没有给出任何效率数据——没有制作周期、成本或团队规模——所以无法据此判断这种工作流是否「更快、更便宜」；讲者反复强调的是「可控」与「不一样」，而不是「更高效」[0s–800s]。

## 这期节目意味着什么

对行业来说，这条幕后花絮的意义不在于 DeepMind 又展示了一次自家模型，而在于它把「掌控」这个词从宣传口号落到了具体的工作流上：输入模态换成视频、表演由动画师手绘、风格由定制训练的模型迁移、复杂镜头逐层生成、工程师直接上手做镜头。这些选择合在一起，描述的是一种「人定表演与品味、模型铺质感」的分工，而不是「一句话出片」。它是否成立，不取决于这条视频说了什么，而取决于接下来主流视频模型是否真的把视频、遮罩、图层这类专业者原生的输入做成一等公民，以及制作团队是否愿意公开手绘与生成各占多少。

对读者来说，理解这类内容的正确姿势是把它当作一家 AI 公司对自己工作方式的陈述，而不是对效果的证明：片中没有任何制作周期、成本或人数的数据，能确认的只有讲者反复强调的两个词——「可控」与「不一样」。下一次看到某部 AI 影片的宣传，不妨先问三个问题：哪些部分是人手做的、哪些是模型做的、做镜头的人是艺术家还是工程师。这部短片的幕后至少诚实地回答了这三个问题，而这本身比「哦我的天」更有信息量。

## 行业机制与启发

**链条一：控制模态从文本转向「从业者原生的输入」**

变化/信号 → 一位讲者称让影片做得成的关键是「用视频作为输入而不是只靠文本」来控制视频模型 [360s–480s]；一位研究员公开反驳「最好的工作流是文生视频」，并把控制策略分为 directive（指令式）与 manipulative（直接操纵式）两种 [120s–360s]。
直接原因 → 一位动画师出身的讲者称，市面上大多数模型主要靠文本控制，「这完全不是动画师的思维方式」[120s–240s]；用这位讲者自己的比喻，文本等于让内行只能用外行的语言说话。
谁获得/失去什么 → 动画师保住了对表演与风格的直接控制；靠写提示词居中协调的角色在这种工作流里价值下降；模型厂商则要为专业者改造输入接口，成本上升。
二阶影响（推断）→ 概念艺术从「参考图」变成「训练数据加控制界面」：讲者称模型学到了两点透视后，团队开始「更有意识地作画，以控制模型学到什么」[480s–600s]；这意味着艺术家的画法本身成为可复用、可训练的资产。
未来观察指标 → 主流视频模型是否把视频/遮罩/图层输入做成默认能力；短片与广告工作流里是否出现「训练集设计」这类岗位；艺术家在招聘中是否被要求理解微调。
对读者的启发 → 评估任何 AI 创作工具时，先看它的输入方式是否匹配专业者的思维，而不是只看样片画质。

**链条二：工程师进入镜头生产，而不再只是训练者**

变化/信号 → 一位讲者称，工程师「不仅负责创建和训练模型，还负责做镜头工作本身」[600s–720s]；一位讲者（疑为参与做镜头的工程师）称，用多个遮罩控制画面每个方面时「开始感觉像爵士、像即兴」[720s–800s]。
直接原因 → 高潮镜头里有音符、角色、流星与光束等多种互相冲突的质感要求，讲者称做法是「把每一层独立生成」[480s–600s]；这类逐层、逐局部的工作需要懂模型的人直接操作，而不是交给外部艺术家隔空提需求。
谁获得/失去什么 → 工程师获得了创作参与感（讲者称那是「影片上最有趣的时刻之一」，手绘或写代码单独都给不了这种感觉 [720s–800s]）；传统流水线里「渲染/合成」环节的固定分工被削弱；艺术家则要接受镜头由研究员出手完成。
二阶影响（推断）→ 这正是制片人在开头说的「重现早期 CG 时代艺术家与技术开发者紧密协作」[120s–240s]：团队结构从「艺术家提需求、工程师做工具」变成「两类人共用一个镜头」，人才市场上既懂画面又懂模型的人溢价上升。
未来观察指标 → 制作团队里艺术家与研究员的比例；镜头负责人署名是艺术家还是工程师；影视公司是否新设「生成工程师」岗位。
对读者的启发 → 个人职业上，这位讲者的体验说明混合能力带来的是新的工作状态而非单纯效率；但这是单人体验，没有可量化的证据。

**链条三：「不是纯度测试」——作品目标优先于技术展示，但边界因此模糊**

变化/信号 → 讲者称项目目标是「一部出色的动画电影」加「GDM 生成模型的展示」，并强调「这不是纯度测试」，会用尽「书里的每一种招数」，前提是电影「看起来、感觉起来不一样」[0s–120s]；另一位讲者称「艺术家是这个项目的骨干」，所有动画与概念艺术都由艺术家创作 [360s–480s]。
直接原因 → 一位动画师出身的讲者解释，极端情绪的镜头他们改用 2D 手绘，因为「不认为 3D 角色能够达到」；需要细腻表演的镜头一律手绘，再由模型迁移风格 [360s–480s]。作品质量压力决定了不能用纯生成。
谁获得/失去什么 → 创作者保留了叙事与表演的主导权；AI 厂商获得一个可展示的案例；但观众难以分辨哪些是手做的、哪些是模型做的，容易高估自动化程度。
二阶影响（推断）→ 「展示」与「不是纯度测试」并存，意味着对外宣传里 AI 的实际占比天然模糊；片中唯一可核的数字是讲者说的 7,200 帧，没有制作周期、成本或团队规模，因此无法得出「更快更便宜」的结论。
未来观察指标 → 官方或第三方是否披露手绘与生成的帧数比例、制作周期与成本；其他采用生成工具的短片是否沿用「表演归人、质感归模型」的二分法。
对读者的启发 → 看 AI 影片宣传时固定问三个问题——哪些是手做的、哪些是模型做的、谁做的；能回答这三问的制作，比「哦我的天」的反应镜头更可信。

**链条四：声音设计的评价标准是「不可替代」而非「提效」**

变化/信号 → 一位负责声音的讲者称，项目概念是「从未被听到过的声音」，衡量标准是「我们得到的是不是我在任何别的地方都做不出来的东西」[600s–720s]；团队用「琶音感、恶魔感」这类词描述想要的声音并反复试听 [600s–720s]。
直接原因 → 一位讲者称团队「真的是在试探用这些 AI 工具能做到多有创意」[600s–720s]；声音是文本描述相对自然的领域，指令式控制在这里反而成立。
谁获得/失去什么 → 声音创作者获得了探索新音色的手段；但片中没有说明用了什么工具、尝试了多少次，方法不可复现。
二阶影响（推断）→ 生成工具在声音领域更可能先被当作「灵感来源」而非「交付工具」；这与视觉那边强调可控迁移的取向形成对比。
未来观察指标 → 配乐与音效工作者是否在公开访谈里把生成工具描述为「探索」或「交付」；影视配乐署名里是否出现 AI 工具的致谢。
对读者的启发 → 评估生成工具时可以换一个问题：它给了我什么原本做不到的东西，而不是它让我快了多少。

## 参考来源

- 节目页：Google DeepMind 频道「Behind the scenes of Dear Upstairs Neighbors」，[https://www.youtube.com/watch?v=PG61RxSb-Sk](https://www.youtube.com/watch?v=PG61RxSb-Sk) （2026-12-14 上传，800 秒）
- 用于核对讲者身份与专名的公开资料（由公开报道要点列出，本文未再独立访问）：
  - AWN：[https://www.awn.com/news/how-artists-and-google-deepmind-made-dear-upstairs-neighbors](https://www.awn.com/news/how-artists-and-google-deepmind-made-dear-upstairs-neighbors)
  - AWN（Animation World Network 专栏）：[https://www.awn.com/animationworld/dear-upstairs-neighbors-connie-he-paints-over-noise-above](https://www.awn.com/animationworld/dear-upstairs-neighbors-connie-he-paints-over-noise-above)
  - Google 官方博客：[https://blog.google/innovation-and-ai/models-and-research/google-deepmind/dear-upstairs-neighbors](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/dear-upstairs-neighbors)
  - Animation Magazine（2026-12，Pixar Alum Connie He Takes Us Behind the Scenes…）与 Gold Derby 制作座谈：公开报道要点未给出 URL，仅用于核对团队名单
- 站内相关文章：
  - DeepMind 自家宣传片的「掌控」叙事：[https://inkeast.github.io/MessageDaily/posts/2026-12-10-deepmind-nano-banana-3-trailer-creative-control-official-context/](https://inkeast.github.io/MessageDaily/posts/2026-12-10-deepmind-nano-banana-3-trailer-creative-control-official-context/)
  - AI 剪辑/创作工具的行业讨论：[https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-ai-video-editing-fable-52-scarlet-creative-director/](https://inkeast.github.io/MessageDaily/posts/2026-12-17-matt-berman-ai-video-editing-fable-52-scarlet-creative-director/)

文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| When Kanye and I came to DeepMind | When Connie and I came to DeepMind | 视频官方字幕作 Connie；AWN/Animation Magazine 报道称导演 Connie He 与制片人 Márcia Mayer 在 Pixar 开发一年后一同进入 Google DeepMind（说话人具体是谁仍无法从音频确认） |
| Dokey, dear upstairs neighbors | Okie dokie. Dear upstairs neighbors | 视频官方字幕作 Okie dokie |
| your favorite texture image system | your favorite text-to-image system | 视频官方人工字幕作 your favorite text-to-image system；转写 texture image 系同音误听，上下文为「生成好看的首帧」 |
| This is a exploration for one thing | This is a exploration for one scene | 视频官方人工字幕作 for one scene；上下文为概念艺术家展示某一场景的探索 |
| This kind of acrylic texture | 保留原文 | 保留原文；官方字幕作 a pretty texture，音频疑为 acrylic（与影片丙烯/绘画质感一致），无法确认 |
| very gritty and heavy | 保留原文 | 保留原文；官方字幕作 very oily and heavy，两者皆为颜料质感描述（后文讲者称在找「很干的质感」），无法确认 |
| some of the in obvious ways | 保留原文 | 保留原文；官方字幕同作 in obvious ways，疑为 non-obvious，无法确认 |
| That the front is fuzzy rubber band. | 保留原文 | 保留原文；官方字幕作 The front that the front is fuzzy rubber band，所指不明，疑为对生成声音质感的描述 |
| GDM generative models | 保留原文 | 保留原文；官方字幕亦作 GDM，疑为讲者对 Google DeepMind 的口头缩写 |
| Juno fine tuning | 保留原文 | 保留原文；官方字幕亦作 Juno，疑为内部模型名（Google 官方博客称使用定制训练的 Veo 与 Imagen 模型） |

## 转写原文（修正版）

[0s - 120s]

Short films are the experimental test bed for the animation industry. I mean, that's really what drives innovation. I've devoted almost 50 years to computer graphics. I mean, this has been my life, and we're in an age of miracles right now. From my point of view, the creative draw, the creative power of computer animation, and what drew me to this industry in the first place, is on steroids right now. What are our goals for this project? To produce a great animated film. It's got to be a showcase for GDM generative models. This is not a purity test. We will use every trick in the book for making a great film, but the film should be a film that looks and feels different. Okie dokie. Dear upstairs neighbors, we have a person, a girl, working really at night, and she's like really tired. It's like, oh, gets up and falls on the bed. We start hearing, and she grabs a broom. It's like, hey, come on, can you be quiet? And all of a sudden, two giant speaker comes down from upstairs. We follow the sound wave go inside into her eye, into her soul. We feel the madness from her.

【译】短片是动画行业的实验试验田。我是说，真正推动创新的就是它。我投身计算机图形学已经将近 50 年了。我是说，这就是我的一生，而我们现在正处在一个奇迹时代。在我看来，计算机动画的创作吸引力、创作力量——也就是当初把我拉进这个行业的东西——现在正被放大到了极致。我们这个项目的目标是什么？做出一部出色的动画电影。它必须成为 GDM generative models（生成模型）的展示橱窗。这不是一场纯粹性测试。为了做出一部好电影，我们会用尽书里所有的招数，但这部影片应该是一部看上去、感觉上去都不一样的电影。Okie dokie。《Dear Upstairs Neighbors》：我们有一个人，一个女孩，深夜还在拼命工作，她真的累坏了。她"哦"地一声起身，倒在床上。我们开始听到（声音），她抓起一把扫帚。就像是，喂，拜托，你们能不能安静点？突然之间，两只巨大的音箱从楼上降了下来。我们跟着声波进入她的眼睛、进入她的灵魂。我们感受到她内心的疯狂。

[120s - 240s]

I used to have this neighbor. We called him Mr. Concrete Shoe. No, Mr. Concrete Slippers. I got really extra excited when you were going through the storyboard or the the mood boards, and it got to the really hallucinatory stuff. What's behind that choice to kind of leave things slightly unresolved at the very end? The upstairs neighbor is a story that I wrote during the pandemic. I was living this apartment and then experienced a lot of crazy noise from my neighbors. And at the time, I have like so much anger that I feel like I need to unleash it, like release it somewhere, but like in a healthy way. So I turn it into a short film. Huh? When Connie and I came to DeepMind, we really wanted to recreate the vibe of the early days of CG animation when artists were working really closely with the people actually developing the technology to make something brand new. This is a rough timeline based on no knowledge of how things are actually going to go. The testing phase is what's going to tell us how things are going to go. One question would be: Is you know, can we go into your favorite text-to-image system and generate the first frame that looks good? One of the reasons I think that we're doing all these shots is that people can fan out and try some of the obvious processes, but also some of the in obvious ways as well. So it's multiple attacks on the problem. Solve. Yeah. Most of the models that you see out there in the world, the main way that you control them is just with text, you know, and that is not native to how animators think at all. I do want to push back a little bit on the idea that the best workflow is text to video. Yeah. I disagree. There's kind of two different big strategies for how you can control something. One is.

【译】我以前有这么一个邻居。我们叫他"水泥鞋先生"。不对，是"水泥拖鞋先生"。当你们过 storyboard（分镜）或者 mood boards（情绪板）的时候，讲到那些真正迷幻的内容，我变得格外兴奋。在结尾处让事情略微悬而未决，这个选择背后是怎么想的？《The upstairs neighbor》（楼上邻居）是我在疫情期间写的一个故事。我当时住在这间公寓里，饱受邻居们制造的大量疯狂噪音。那时候我心里憋着太多的怒火，觉得必须把它释放出来，找个出口发泄，不过得用一种健康的方式。所以我把它变成了一部短片。哈？当 Connie 和我来到 DeepMind 时，我们特别想重现 CG 动画早期的那种氛围——那时候艺术家们和真正开发技术的人紧密合作，一起创造全新的东西。这是一个粗略的时间表，基于对事情实际会怎么发展的零了解。测试阶段才会告诉我们事情会怎么发展。一个问题会是：我们能不能进到你最喜欢的 text-to-image（文生图）系统里，生成一张看起来不错的第一帧？我认为我们做所有这些镜头的原因之一，就是让大家可以分散开来，尝试一些显而易见的流程，但也尝试一些不那么显而易见的方式（转写如此）。所以这是对问题的多路进攻。解决。是的。你在世上看到的大多数模型，控制它们的主要方式就是文本，而这根本不是动画师思考问题的方式。对于"最佳工作流是 text to video（文生视频）"这个观点，我确实想稍微反驳一下。是的。我不同意。控制一样东西大致有两种不同的大策略。一种是……

[240s - 360s]

What we call like directive, where you're saying, "I don't know anything about your field of expertise, but I can describe to you what I want in words, and I'm going to trust that you have the expertise to, you know, do something good with that." And the other is manipulative, where you're saying, "Just get out of the way. Let me just do it." The creative challenge for this film is to create an art style that evolves over time and connect audience from how the character is feeling. Since I was a kid, I'm always inspired by like abstract contemporary art. You may not know what is happening, like what objective thing is in that painting, but you feel an emotion this artist trying to convey. At the same time, because I love animation, I was constantly thinking, like, "Oh, wow! Like, how can we bring those kind of art into this medium?" Hi, friends. Oh, right. Yeah, so I I'm gonna be doing some concept art for our project. This is a exploration for one scene. This kind of acrylic texture really mimics the feeling of our character when she heard those noise. And from the long distance, the background looks like all black. But if we look really closely, there actually has lot of layers and color in it. And this is also created a little bit chaotic feeling. The style of the film is a painterly style that's really difficult to achieve in traditional CG. It is physically possible.

【译】一种我们称之为"指令式"（directive）的方式，就是你说："我对你的专业领域一无所知，但我可以用文字向你描述我想要什么，而且我相信你有这个专业能力，你知道的，能把它做好。"另一种是"操控式"（manipulative）的，就是你说："让开，让我自己来。"这部影片的创作挑战，是创造一种随时间演变的艺术风格，并通过角色的感受来连接观众。从小时候起，我就一直受到抽象当代艺术的启发。你可能不知道画面里在发生什么，不知道那幅画里有什么具体的东西，但你能感受到艺术家试图传达的某种情绪。与此同时，因为我热爱动画，我就在不停地想："哦，哇！我们怎么才能把那种艺术带进这个媒介里？"嗨，朋友们。哦，对。好的，那我要为我们的项目做一些 concept art（概念图）。这是对某一个场景的探索。这种 acrylic texture（丙烯质感；转写如此）真的很贴合我们角色听到那些噪音时的感受。从远处看，背景好像全是黑的。但如果凑得很近看，里面其实有很多层次和色彩。这也营造出一种略微混乱的感觉。影片的风格是一种绘画感很强的风格，在传统 CG 里非常难实现。在物理上是有可能做到的。

[360s - 480s]

To achieve this in two D, but you're not going to hand paint 7,200 frames to make it look like a living painting. Artist is the backbone of this project. Like all the animation, all the concept art, and everything is created by artists. Therefore, it breathes, it connects with you. Since we were talking about Ada expressions yesterday, I ran another round of Juno fine tuning. These were Yingzong's drawings. I was training on all of these. Wait, are these generated or did? These are generated. Oh my god! Yeah, it's pretty cool. I am surprised. Yingzong's working on a couple more. Once we have those, we might add them to the training set. What made it possible for us to get this film done was that we were able to control the video models in a modality that was native to us, using video as input instead of just text. The first step is always to like put yourself in the character's situation. This was a shot that we decided to animate in two D because it was kind of an extreme emotion that we didn't think we were going to be able to hit with the three D character, and so this is as close to finished as a shot gets in our production workflows. Any shot where we needed the performance of the character to really be something very nuanced and specific, we would animate the character by hand. Then we would use the generative model to essentially transfer the art style onto that animated performance in a way that respects all of the nuances of what the animator put into place, but also respects all of the details and beauty of the concept art.

【译】——在 2D 里实现这种效果——但你不会为了让它看起来像一幅活着的画而去手绘 7,200 帧。艺术家是这个项目的脊梁。像所有的动画、所有的 concept art，一切都是艺术家创作的。因此，它是会呼吸的，它能与你产生连接。既然我们昨天聊到了 Ada 的表情，我又跑了一轮 Juno fine tuning（微调）。这些是 Yingzong 的画。我就是用所有这些做的训练。等等，这些是生成的还是……？这些是生成的。我的天！是啊，太酷了。我很惊讶。Yingzong 还在再画几张。等我们拿到那些，可能会把它们加进训练集。让这部电影得以完成的原因，是我们能够用一种对我们来说很原生的方式来控制视频模型——用视频作为输入，而不只是文字。第一步永远是把自己放进角色的处境里去。这个镜头我们决定用 2D 动画来做，因为那是一种极端的情绪，我们认为用 3D 角色是达不到的，所以在我们的制作流程里，这已经是一个镜头所能达到的最接近完成的状态了。任何需要角色表演真正非常细腻、非常具体的镜头，我们都会手工给角色做动画。然后我们用生成模型把艺术风格本质上"转移"到那段动画表演上，既尊重动画师所布置的全部细微之处，也尊重 concept art 的所有细节和美感。

[480s - 600s]

When I saw what the models were able to learn from the concept art, it wasn't just that they were imitating it in a superficial way. They were learning deep structural artistic concepts that we didn't even know were in there, like two-point perspective. That was a big aha moment for me. Now we can think about how we make these paintings in a more deliberate way and use it purposefully to control what the model learns. This is still really early times, but I would love to get your feedback on like what's going on with the background. And I think the thing that I'm reacting to is like, you know, I think it feels like this is a very big brushstroke. Yeah. I think we need we need something that is like very gritty and heavy. Yeah, yeah. So this has got a lot more detail, and this is just really too smooth. Yeah, I think it's those like very dry texture we're looking for. If we can get this to match with the animation, I think it would bring something that's really new. Okay. Here we go. So this is the concept art for this shot, and I think it gives a pretty good color direction. The biggest unknown was the climax of the film. There were so many different elements in the scene that needed to be treated differently. The notes needed to have a certain texture. Ada herself needed to have a certain style. The meteors and the light beams that are coming down from the speaker needed to have a splattering paint style. So I would basically generate each of those layers independently.

【译】当我看到模型能从 concept art 里学到什么的时候，我发现它们不只是在一个肤浅的层面上模仿它。它们学到的是深层的、结构性的艺术概念——我们自己都没想到那些东西居然在里面，比如两点透视。对我而言那是一个重大的"顿悟"时刻。现在我们可以去思考如何以一种更有意图的方式来创作这些画，并有目的地用它来控制模型学到什么。现在还处于非常早期的阶段，但我很想听听你对背景的反馈。我觉得我反应较大的地方是，你知道，我觉得这看起来像是一笔非常大的笔触。是的。我觉得我们需要——我们需要一种非常 gritty and heavy（粗糙而厚重；转写如此）的东西。对，对。所以这个有更多的细节，而那个就真的太光滑了。是的，我想我们要找的正是那种非常干的质感。如果我们能让这个和动画匹配起来，我觉得它会带来一些真正全新的东西。好的。来吧。这就是这个镜头的 concept art，我觉得它给出了一个相当不错的色彩方向。最大的未知数是影片的高潮部分。场景里有太多不同的元素需要用不同的方式处理。音符需要有某种特定的质感。Ada 本身需要有某种特定的风格。从音箱里倾泻而下的流星和光束需要有泼溅颜料的风格。所以我基本上是把每一个这样的图层独立生成出来。

[600s - 720s]

Wake up! Wake up! Wake up! Wake up! Wake up! Wake up! Wake up! That's it. That's it. Oh, I love doing this shit. The concept of the project was to have never before heard sounds, and that is always what we were after. Are we getting something that I couldn't have made anywhere else? We're really trying to see like how creative we could get with these AI tools. What about like something with arpeggio vibe, arpeggio, demonic, demonic vibe, arpeggio? This is actually great. I like this too. That the front is fuzzy rubber band. Yeah. Human creativity is the single most important thing. There is something about people communicating to people. There's reasons we respond to what another person is thinking or feeling, what they've experienced. Have you ever had like noisy neighbors? I mean, yeah. Yeah. Also been that annoying neighbors. Yeah, yeah. We were working so closely together, and the engineers were responsible not only for creating and training the models that we used to make the film, but also for doing the shot.

【译】醒醒！醒醒！醒醒！醒醒！醒醒！醒醒！醒醒！就是它。就是它。哦，我太喜欢干这事儿了。这个项目的概念就是要做出从未被听到过的声音，而这一直都是我们所追求的。我们得到的东西是不是我在别处做不出来的？我们是真的在想，用这些 AI 工具我们能玩出多有创意的东西。来点带琶音（arpeggio）感觉的怎么样，琶音，恶魔般的、恶魔般的感觉，琶音？这个真的很棒。这个我也喜欢。That the front is fuzzy rubber band（那前面是毛茸茸的橡皮筋；转写如此）。是的。人类的创造力是唯一最重要的东西。人与人之间的沟通有某种特别之处。我们会对他人在想什么、感受什么、经历过什么做出回应，这是有原因的。你有没有遇到过那种吵闹的邻居？嗯，有过。是的。我也当过那种烦人的邻居。对，对。我们合作得非常紧密，工程师们不仅负责创建和训练我们用来制作这部电影的模型，还负责做镜头（shot）

[720s - 800s]

Work itself. Oh my God, friends! It is coming together. When I was really getting to the point where I was able to use all of these different masks to control every aspect of what I was seeing, it starts to feel a little bit more like jazz, a little bit more like improv. This stuff is so beautiful. When you just abstract it out like that, it's so beautiful. That was one of the most fun moments on the film. It felt super, super creative, and it would not have felt that way if I was painting it all by hand, and it wouldn't have felt that way if I was writing code either. I feel like we're just scratching the surface of how we can do this. Yeah, that feels right, like that. Yeah. Ah. Oh. Good. It sounds really painful. The more that I work with AI, the more that I find out what is important about human. It's our vision. It's our decision making. It's our taste. These are the thing that's in us.

【译】——的工作本身。我的天，朋友们！它正在成型。当我真正到了能够用所有这些不同的 mask（遮罩）来控制我所看到的一切的每个方面时，开始感觉有点像爵士乐，有点像即兴演奏。这东西太美了。像那样把它抽象出来之后，太美了。那是这部电影里最有趣的时刻之一。感觉超级、超级有创造力，如果全部由我手绘，不会有这种感觉，如果是我在写代码，也不会有这种感觉。我觉得我们才刚刚触到这件事的表面。对，就是这样，那种感觉。是的。啊。哦。好。听起来真的很痛。我越是和 AI 共事，越发现人类身上重要的是什么。是我们的愿景。是我们的决策。是我们的品味。这些才是存在于我们体内的东西。
