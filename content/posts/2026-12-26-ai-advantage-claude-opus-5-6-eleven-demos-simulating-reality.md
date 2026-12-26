---
title: "主播称 Claude Opus 5.6 把「模拟现实」再推一步：十一个演示里的进步、代价与未定的用途"
date: 2026-12-26T13:12:20+08:00
draft: false
tags: ["灰色信源", "The AI Advantage", "Claude", "Anthropic", "模型发布", "评测", "3D", "内容创作", "AI趋势"]
categories: ["podcast-summary"]
summary: "The AI Advantage 主播 Igor 用 10 分钟演示 Claude Opus 5.6 与 Sonnet 5.6 发布后的 11 个例子：100 个智能体并行搭出的可玩纽约、用 Blender 重建的客厅、三模型同题的奔跑狐狸、动效图形盲测、一年跨度的鹈鹕、海盗船与雨中驾驶。主播称 Opus 在多项基准上击败 GPT-6.3 Astra，但同一动效任务 Opus 跑了 96 分钟、Astra 只要 6 分钟；魔方步数不到 Astra 一半却仍非最快。他判断消费级应用还要 6 到 12 个月，本周唯一值得单独指出的产品是可送 3D 打印的 Claude 3D Builds。"
---

## 先说结论

这期 10 分钟的视频是 The AI Advantage 主播 Igor 对 Claude Opus 5.6 / Claude Sonnet 5.6 发布的演示综述：100 个智能体并行搭出的「可玩的纽约」、在聊天里自己启动计算机调用 Blender 重建的客厅、三模型同题的奔跑狐狸，以及一年跨度的「鹈鹕骑自行车」。主播的判断有两层：一是他称 Opus 5.6 在多项基准上击败了上周的 GPT-6.3 Astra，而且在「模拟现实的物理」这类任务上更接近真实；二是这份逼真有代价——同一动效任务 Opus 跑了 1 小时 36 分钟而 Astra 只要 6 分钟，Pro 版还只在 100 美元计划开放，他个人在两者间仍偏好 Astra 的动效。真正的矛盾不在「谁最强」，而在能力与用途之间的时滞：主播以上一轮「Opus 4.5 发布→两个月后出现 OpenClaw→6 到 12 个月后才有消费级应用」为参照，预计这次也一样，眼下人们只能先把它用在魔方、3D 打印文件和概念视频上。一个值得留意的信号是，比较模型的场景正从答题挪到「重建世界」——而产品层的空白期正是接下来半年的观察窗口。本期没有第三方赞助口播，片尾有主播对自家业务和 Instagram 的自推。

## 信源说明

- **频道与节目**：YouTube 频道 The AI Advantage（@aiadvantage），视频《How Far Can You Take Claude Opus 5.6? My 11 Favorite Demos》，链接 [[https://www.youtube.com/watch?v=0wNT9Y_y7Ms](https://www.youtube.com/watch?v=0wNT9Y_y7Ms](https://www.youtube.com/watch?v=0wNT9Y_y7Ms](https://www.youtube.com/watch?v=0wNT9Y_y7Ms)) ，2026 年 12 月 24 日发布，时长 10 分 33 秒。
- **形式与身份**：单人讲解，无嘉宾。主播在片尾自报「My name is Igor」；姓氏 Pogany 取自频道官方简介（上游整理时核对）。文中一律称「主播」。
- **赞助披露**：本期没有第三方赞助口播。主播在片尾提到「我们一直在做的业务」并引导观众去 Instagram，属自推，本文不为其背书；片中的动效图形对比是主播团队自测，不是独立评测。
- **标题与内容**：标题所称「11 个 demo」与内容基本相符（纽约、客厅、奔跑的狐狸、动效图形、鹈鹕一年对比、海盗船、雨中驾驶、魔方、「什么是 AI」短片、智能眼镜概念、Claude 3D Builds 猫爬墙），但主播并未逐一编号，清单为编辑归纳；未见标题被改动的记录。
- **转写方式与覆盖**：英文 ASR 转写 6 段，覆盖 0–633 秒，完整，无受损或空段。已应用上游核实的机械校正（Open Claw→OpenClaw、Thoughts, Doit→Thoughts, Duet）；「Thoughts」「Res on Twitter」「agent decoding」等未能核实的专名保留原文；转写中的「Claude 3D Build」在正文按站内写法写作 Claude 3D Builds，附录保留原文。
- **声明**：本文为转写整理与归纳，所有数字与说法归属节目与主播，未做独立核实。

## 一百个智能体搭出的纽约，和一间从没拍过的客厅（[0s–240s]）

主播 Igor 把这期称作圣诞周的「礼物」：Anthropic 发布了 Claude Opus 5.6 和免费计划可用的 Sonnet 5.6。他称 Opus 5.6 在多项能力上「号称最强」，击败了大家称为 AGI 的 GPT-7——这是主播转述，片中没有基准分数。他认为真正的看点是「短时间内走了多远」：一年前最好的模型（他展示的是 Sonnet 3.7）只画得出一只勉强停在车上的鹈鹕；约 12 个月前的 Opus 4.5、4.6 被他视为开启了如今遍布各类产品的「智能体革命」，业界又花了 6 到 12 个月才弄清该在上面建什么。

重头戏是一段据称由一位 Anthropic 工程师发布、100 个 Opus 5.6 智能体并行搭出的「可玩的纽约」：有环境音，点开地图能走到 High Line 一带，街区全部做了 3D 建模。主播引用 Epic Games 创始人 Tim Sweeney 的话——「要理解世界，需要看见它；要证明你理解世界，需要能重建它」——并把这些场景理解为 AI 可独立探索的「操场」：在他看来这是现实的模拟，而不只是好玩的游戏。

接着是个小把戏：他先说这是自己在美国家中厨房拍的自拍，随即改口——那是 Opus 重建的客厅与后院。他解释，模型调用的 Blender 不在本地运行，而是在聊天里自己启动一台计算机来操作，给它视频或参考图就能生成画面；游戏引擎早已用代码模拟物理定律，设计师花了几十年才掌握，所以叶子的摆动接近真实，如今模型可以直接借用。他还提到 X 用户 Res 用 20 个智能体并行做类似的事：按街区分工，或让一个智能体专测所有自行车站点、其余 99 个做别的，不必花上好几天。

## 基准、三只狐狸和一段动效：赢在哪、慢在哪（[150s–480s]）

进入例子前，主播先「快速瞄一眼」基准：Anthropic 基本上是在追赶并击败上周让所有人震撼的 OpenAI 新模型 Astra 6.3，「而且做到了」——在智能体编码（转写为 agent decoding）和法律工作上赢，业务工作流上略落后，机器人和网络安全更强。但他随即说，真正要紧的是实际结果。

第一组是三只同题的奔跑狐狸。主播坦言这类对比以前是「天壤之别」，现在第一眼很难挑出赢家：Astra 和 Sonnet 的物理「看起来不那么真」，顶部的 Opus 更像一只动物真实的运动方式，另两只更像设计师手动调的动画、而且调得不算最好。他也提醒，中间那只出自现在免费计划就能用的 Sonnet。

第二组来自主播团队的工作流。他们周更「AI news you can use」，越来越多用 AI 动效图形，于是把同一提示、同一素材分别交给上周还是首选的 Astra 6.3 和新的 Opus 5.6，先让观众盲选再揭晓。主播说自己一看就知道哪个是 Opus——更俏皮、更圆润、更有趣——但他个人仍更喜欢 Astra 的 logo 描边和更突出的标题，并强调这是个人偏好。代价也摆在桌上：主播称 Opus 跑了 1 小时 36 分钟，Astra 只要 6 分钟，而且这个 Pro 版本只在 100 美元的消费者计划开放。

后面两组是时间跨度和环境模拟。同一「鹈鹕骑自行车」提示下，一年前的 Opus 4.5 在他嘴里像「拿到 iPad 的四岁小孩」画的，本周的新模型细节明显不同。海盗船一组他判 Opus 胜出，理由是水向来是检验模拟水平的好基准，但他承认差距「不是天壤之别」，只是海浪拍岸时 Opus 好很多。雨中驾驶模拟是 Opus 5.6 的 max effort 对 Astra 6.3 的 ultra effort：一如既往 Opus 更慢，用量差不多，差距细微，但水物理、反射和方向盘的转动更像真人。他的总结是「Astra 是 next level，这个是就接近现实而言的 next level 的 next level」。

## 魔方步数、「AI 解释 AI」与眼镜里的菜单：能力边界在哪（[460s–633s]）

那么这些能力怎么落到现实？主播承认这「非常公平也非常难」。他的参照系是上一轮：Opus 4.5 发布后两个月才出现 OpenClaw——他称之为第一个真正发挥模型能力的东西——再过 6 到 12 个月才有消费级应用，所以他预计这次也一样。

眼下人们先把模型导向逻辑题。魔方一组 Astra 仍然最快，但 Opus 比上一代 Opus 5.5 快得多，而且主播称 Claude 用的步数不到 Astra 的一半，他「猜」这说明它更擅长预测和模拟未来。另一段在 X 上疯传的「什么是 AI」解释短片，他的评价是两面的：令人印象深刻，但「也有点不连贯」，仍然缺乏人的指导。结论也直白——很难说清这类能力会落在哪里，但片段至少显示它擅长模拟现实与物理，有一段「比大多数电子游戏都真」。

若非要选应用方向，他给的是 VR 和智能眼镜：Meta 眼镜接入 Google Translate 实时翻译，把整份菜单重映射成自己的语言，没有广告牌的地方变成时代广场，店铺带来全新的体验，「未来一两年」会看到。他的原话是「这是技术，现实得追上它了」。

最后一个被主播称为本周唯一值得单独指出的产品是 Claude 3D Builds：描述一个物体，它不只建模，还给出组件和一个仿真环境，可以送到 3D 打印机在家复刻几乎任何物体，加点电子元件还能做出更复杂的东西。他最喜欢的示例是一个猫玩具，连猫在定制猫爬墙上会怎么互动都模拟了——不过猫爬墙还是得找木工做。

## 这期节目意味着什么

就行业而言，这期视频的价值不在于「Opus 5.6 击败 Astra」这一主播转述的结论，而在于它把比较模型的场景从答题挪到了「借用现成工具链重建现实」：模型在聊天里启动计算机、调用 Blender、继承游戏引擎几十年积累的物理代码，再以 100 个智能体并行分工。可以推断，模拟保真度——鹈鹕、水面、方向盘的转动方式——正在成为一个独立的比较维度；但「更强」与「更慢更贵」在当前阶段仍绑在一起（主播称同一任务 96 分钟对 6 分钟、Pro 版只在 100 美元计划开放）。

对读者来说，观察方法比结论更重要。其一，用自己的素材做盲测再决定工作流用哪个模型——主播的团队就没有因为新模型发布而换掉动效图形的首选；其二，记住主播自己给出的时滞参照（两个月后出现 OpenClaw 一类「第一个真正发挥能力的东西」，6 到 12 个月才有消费级应用），把这当作未来半年的观察窗口，而不是把病毒式短片当成产品；其三，留意「仍缺乏人的指导」这句评价——当模型能把现实模拟得很真，稀缺的反而是有方向的人。

## 行业机制与启发

### 链条一：模型借用成熟工具链，「重建世界」成为新的评估场景（[75s–240s]）

- **变化/信号**：一年前的「鹈鹕骑自行车」只是画一只鸟；现在主播展示的是 100 个 Opus 5.6 智能体并行搭出的可玩纽约，以及 Opus 在聊天里自己启动计算机、调用 Blender 重建的客厅与后院（[75s–120s]、[190s–220s]）。
- **直接原因**：模型不再只生成文本或图片，而是能操作 Blender、游戏引擎这类现成软件，而后者已用代码模拟物理定律、积累了几十年（主播原话，[190s–240s]）。
- **谁获得/失去什么**（推断）：获得方是能直接调用 3D/仿真工具链的模型厂商与早期使用者；承压的是按小时计费的初级 3D 建模与原型制作。
- **二阶影响**（推断）：Tim Sweeney 那句「要证明你理解世界，需要能重建它」（主播引用，[120s–150s]）会推动「模拟保真度」成为独立于问答基准的比较维度——水、叶子、方向盘的手感都成了打分项（[400s–460s]）。
- **未来观察指标**：主流评测是否加入「用真实工具重建场景」类任务；游戏引擎/Blender 是否出现面向智能体的接口；100 智能体并行编排是否有产品化案例。
- **对读者的启发**：评估新模型时，别只看聊天回答，给它一个真实工具和一段素材，看它能否交付可用的产物。

### 链条二：逼真有代价，「最强」不等于「该换」——创作者工作流的多模型并存（[150s–460s]）

- **变化/信号**：同一提示、同一素材的动效图形，Opus 5.6 跑了 1 小时 36 分钟而 Astra 6.3 只要 6 分钟，Pro 版还只在 100 美元计划开放；主播团队上周的首选仍是 Astra，他个人在两者间也偏好 Astra（[290s–370s]）。
- **直接原因**（推断）：更高的努力档位（max effort 对 ultra effort）与更长的推理时间换来更接近真实的物理，但创作者是按迭代周期而不是按单项质量付费的。
- **谁获得/失去什么**：有时间和预算的团队获得更逼真的产出；需要快速出片的创作者继续留在快模型上。基准表上的胜负（主播称赢在智能体编码与法律工作、输在业务工作流，[150s–190s]）对不同工作流意义不同。
- **二阶影响**（推断）：创作工具链会走向多模型并存——按任务选模型，而不是一家通吃；模型切换的摩擦成本成为新的竞争点。
- **未来观察指标**：同类任务的耗时/价格是否收敛；主流创作工具是否内置多模型路由；主播这类自测盲测是否成为常见评测形式。
- **对读者的启发**：换模型前用自己的真实素材做一次盲测，并把时间和费用算进去，再决定是否替换工作流里的默认模型。

### 链条三：能力先到、产品后到——「两个月 / 6 到 12 个月」的时滞参照（[460s–600s]）

- **变化/信号**：主播自问「怎么用到现实」时承认很难回答；眼下人们先把模型用在魔方、「什么是 AI」解释短片这类逻辑题和演示上，而短片被评「有点不连贯、仍缺乏人的指导」（[460s–515s]）。
- **直接原因**：主播以上一轮为参照——Opus 4.5 发布后两个月才出现 OpenClaw，再 6 到 12 个月才有消费级应用——并预计这次也一样（[460s–480s]）；能力到位和「弄清该建什么」之间有系统性时滞。
- **谁获得/失去什么**：早期探索者获得先发优势（Claude 3D Builds 已把「描述物体→组件与仿真环境→3D 打印」串成可用产品，[575s–600s]）；只看演示就下结论的人容易把病毒式短片当成产品。
- **二阶影响**（推断）：可穿戴与 VR 会是优先承接场景——主播举的例子是 Meta 眼镜接入 Google Translate 实时翻译、把菜单重映射成母语（[540s–575s]）；同时「人类指导」成为瓶颈，有方向的人更稀缺。
- **未来观察指标**：发布后两个月内是否出现「第一个真正发挥能力」的应用；6 到 12 个月内有无消费级产品；Claude 3D Builds 从描述到打印的成功率；眼镜端实时翻译与 AR 菜单重映射是否落地。
- **对读者的启发**：把新模型的「OpenClaw 时刻」当作日历上的观察点；在它出现之前，把精力放在给模型「方向」而不是追逐演示。

### 链条四：并行智能体把「几天」压成「几小时」（[100s–120s]、[220s–240s]）

- **变化/信号**：纽约项目由 100 个 Opus 5.6 智能体并行完成；主播提到 X 用户 Res 用 20 个智能体做类似的事，一个智能体专测自行车站点、其余的各管一块（[100s–120s]、[220s–240s]）。
- **直接原因**：任务可按街区/模块切分，智能体各自推进，墙钟时间不再随规模线性增长（主播原话：「不需要几天」）。
- **谁获得/失去什么**（推断）：小团队获得过去需要大型工作室的产能；单纯靠人力堆规模的 3D 内容外包承压。
- **二阶影响**（推断）：并行编排与验收（谁负责测试、如何合并）成为新的工程问题，也是新的产品机会。
- **未来观察指标**：主流模型是否把多智能体并行作为官方能力；是否出现标准化的分工/验收框架；失败率与成本是否公开。
- **对读者的启发**：面对大任务，先想「能不能切成可并行的子任务并单独验收」，而不是先想「一个人做要多久」。

## 参考来源

- 节目页：The AI Advantage，《How Far Can You Take Claude Opus 5.6? My 11 Favorite Demos》，[[https://www.youtube.com/watch?v=0wNT9Y_y7Ms](https://www.youtube.com/watch?v=0wNT9Y_y7Ms](https://www.youtube.com/watch?v=0wNT9Y_y7Ms](https://www.youtube.com/watch?v=0wNT9Y_y7Ms)) （2026-12-24 发布，10 分 33 秒）。
- 身份核实：频道页 [[https://www.youtube.com/@aiadvantage](https://www.youtube.com/@aiadvantage](https://www.youtube.com/@aiadvantage](https://www.youtube.com/@aiadvantage)) （主播 Igor Pogany，官方简介；上游整理时核对）。
- 片中引用：Tim Sweeney（Epic Games）关于「理解世界/重建世界」的推文为主播口头引用，本文未找到原推、未独立核实；X 用户「Res」的 20 智能体项目同样未核实。
- 站内互链（同主播与同主题）：
  - 同主播，GPT-6.3 Astra 十个 demo：[[https://inkeast.github.io/MessageDaily/posts/2026-12-20-ai-advantage-gpt-63-astra-feels-like-gpt-7-ten-demos/](https://inkeast.github.io/MessageDaily/posts/2026-12-20-ai-advantage-gpt-63-astra-feels-like-gpt-7-ten-demos/](https://inkeast.github.io/MessageDaily/posts/2026-12-20-ai-advantage-gpt-63-astra-feels-like-gpt-7-ten-demos/](https://inkeast.github.io/MessageDaily/posts/2026-12-20-ai-advantage-gpt-63-astra-feels-like-gpt-7-ten-demos/))
  - Matt Wolfe 实测 Opus 5.6：[[https://inkeast.github.io/MessageDaily/posts/2026-12-24-matt-wolfe-claude-opus-5-6-impress-me-tests-sonnet-astra/](https://inkeast.github.io/MessageDaily/posts/2026-12-24-matt-wolfe-claude-opus-5-6-impress-me-tests-sonnet-astra/](https://inkeast.github.io/MessageDaily/posts/2026-12-24-matt-wolfe-claude-opus-5-6-impress-me-tests-sonnet-astra/](https://inkeast.github.io/MessageDaily/posts/2026-12-24-matt-wolfe-claude-opus-5-6-impress-me-tests-sonnet-astra/))
  - Matthew Berman 测评 Opus 5.6：[[https://inkeast.github.io/MessageDaily/posts/2026-12-25-matt-berman-claude-opus-5-6-most-confusing-moonslam-scarlet-still-astra/](https://inkeast.github.io/MessageDaily/posts/2026-12-25-matt-berman-claude-opus-5-6-most-confusing-moonslam-scarlet-still-astra/](https://inkeast.github.io/MessageDaily/posts/2026-12-25-matt-berman-claude-opus-5-6-most-confusing-moonslam-scarlet-still-astra/](https://inkeast.github.io/MessageDaily/posts/2026-12-25-matt-berman-claude-opus-5-6-most-confusing-moonslam-scarlet-still-astra/))

文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Open Claw | OpenClaw | 开源项目 OpenClaw 的官方写法（站内既有文章同写法） |
| Thoughts, Doit | Thoughts, Duet | Anthropic 产品 Claude Duet 的名称（站内既有文章同写法），转写误听 |
| called Claude 3D Build. | called Claude 3D Builds. | 官方产品名为 Claude 3D Builds（视频简介链接与章节标题同），转写漏掉复数 s |
| Highline area | High Line area | 纽约高线公园官方写法为 High Line（两词），转写连写；上下文为主播点开地图走到该区域 |
| agent decoding | 保留原文 | 保留原文；疑为 agentic coding（智能体编码），主播在念基准项目名，无法核实 |
| It's been a while, dear. | 保留原文 | 保留原文；疑为 It's been a wild year 一类口语，与圣诞收尾语境更合，无法确认 |
| Grokbot, Thoughts | 保留原文 | 保留原文；主播列举的产品名「Thoughts」，所指未能核实 |
| Res on Twitter | 保留原文 | 保留原文；X/Twitter 用户名，转写写法未能核实 |

## 转写原文（修正版）

[0s - 120s]

It's Christmas week and we got an impressive present. Opus 5.6 claims to be best in class on many things, beating GPT's newest model that everybody is calling AGI, GPT-7, and I think they have a point. Additionally, they released Sonnet 5.6, which is also available on the free plans. And honestly, these models are not just another model, as so many of the past years were. I'm going to show you examples of what this can do, things that we tested ourselves, and comparisons between this and the last Opus and the best model from OpenAI. All of that in this video. But the larger point really is how far we have come in such a short amount of time. It is insane. I mean, remember just a year ago, people were running this test of a pelican sitting on a bike. Remember that? About a year ago, some of the best models produced results like this. This was Sonnet 3.7. I guess the pelican is on top of the bike. But as we move forward and look at some of these other examples, look at how much this progressed so quickly. And pretty much 12 months ago, we hit this big milestone of Opus 4.5 and then 4.6. This is the model that enabled the agentic revolution that we now see in all the products, like like Muse, Grokbot, Thoughts, Duet. It took 6 to 12 months for us to figure out what to build on top of these models. But here, the pelican started looking like a proper pelican riding a bike. And now, today in December, we go beyond that because a model like Opus 5.6 blows all of these things out of the water. The pelicans are just good. But now, if you tell it to rebuild New York and you give it enough resources, well, this is where we transition from the intro into the examples. Because look at this. This is published by one of the anthropic engineers. All built by Opus 5.6. 100 agents collaborating in parallel. But look at that. This is a copy of New York that is playable. All of this stuff. You even get a little audio. Okay. And if I click the map, let's go to the High Line area here, shall we? You can see that all of this has been 3D modeled. Hey, watch it, buddy. Yep, that's New York. But the point of these things is not building games. I mean, it can do that too, sure. But Tim Sweeney, who made Epic Games, who's responsible for some of the world's biggest titles like Fortnite.

【译】这周是圣诞节周，我们收到了一份令人惊艳的礼物。Opus 5.6 声称在许多方面都是同类最佳，击败了 GPT 家最新的、被大家称为 AGI 的 GPT-7，而且我觉得他们说得不无道理。此外，他们还发布了 Sonnet 5.6，免费套餐上也能用。说实话，这些模型可不像过去这些年里那些"又一个大模型"而已。我会给你们展示它能做什么的实例，包括我们自己测试过的东西，以及它和上一代 Opus、OpenAI 最佳模型的对比。都在这期视频里。但更重要的是，我们在这么短的时间里走了多远。这太疯狂了。我是说，记得就在一年前，大家在跑那个"鹈鹕骑自行车"的测试。还记得吗？大约一年前，一些最顶尖的模型给出的结果是这个样子。这是 Sonnet 3.7。我猜鹈鹕是趴在自行车上面了。但随着我们往后看这些其他例子，看看这东西进步得有多快。而就在大约 12 个月前，我们迎来了 Opus 4.5 然后 4.6 这个重大里程碑。正是这个模型催生了我们现在在所有产品里看到的智能体革命，比如 Muse、Grokbot、Thoughts、Duet。我们花了 6 到 12 个月才搞清楚该在这些模型之上构建什么。但到了这里，鹈鹕已经开始像一只正经骑自行车的鹈鹕了。而现在，今天是十二月，我们超越了那个水平，因为像 Opus 5.6 这样的模型把这些东西全都远远甩在了身后。鹈鹕就是画得好。而现在，如果你让它重建纽约，并给它足够的资源，好，这就是我们从开场转入实例环节的地方。来看看这个。这是一位 Anthropic 的工程师发布的。全部由 Opus 5.6 构建。100 个智能体并行协作。看看这个。这是一份可以游玩的纽约复刻。所有这些东西。甚至还带一点音效。好。如果我点一下地图，我们去 High Line 这一片，好吗？你可以看到这些全都做了 3D 建模。嘿，看着点儿，伙计。没错，这就是纽约。但这些东西的意义不在于做游戏。我是说，它当然也能做游戏。但 Tim Sweeney——他创立了 Epic Games，打造过 Fortnite 这样的全球顶级大作——

[120s - 240s]

Put this really well. He said, "To understand the world, you need to see it. To demonstrate that you understand the world, you need to be able to recreate it." So all of these 3D models that you're seeing, all of these games that are being made, you can think of it as a playground for the AI that it can explore independently. And I want you to keep that in mind as we look at some of these other examples, because it goes beyond just oh, a fun game to play. It's simulation of reality. That's what it really is. So if that being said, let's have a quick peek at benchmarks before going into some of these examples. Okay. So long story short, they basically tried to catch up and beat Astra 6.3, which is OpenAI's newest model from last week that everybody was blown away by, and they did it. It wins some things like agent decoding or legal work, but then it's slightly behind Astra on things like business workflows. This is also better at robotics and cybersecurity, but what really matters is some of these examples. So let's get a feeling for what this thing can do by looking at actual results. And I want to start the next segment by showing you a little video I shot of my living room in the U.S. You know, just a little selfie video I shot in my kitchen. Oh no, actually, hold up. This is Opus recreating a living room and a backyard area. I mean, look at this grass. And the way it does it is it uses 3D modeling software called Blender that doesn't even run on your computer. It just runs in the chat. It can spin up its own computer and use Blender. And if you give it videos or reference images, it can create visualizations like this. And just a reminder, in these game engines, they have all the laws of physics simulated through computer code, and that's why the movement of the leaves looks pretty much like the movement of the leaves in the real world. Game designers have been working on this for decades now to master this. Now the model can take advantage of it in some of our other examples. Interestingly, Res on Twitter here built this with 20 agents in parallel, so these agents can you know build New York by tackling different districts or having one agent that tests all the bike stations and if they actually work, while 99 others work on other pieces. So it doesn't take days to come up with something like this. You can just spawn multiple in parallel and work on it quickly. So now before we go deeper, let's look at some comparisons to other models, because yes, this looks.

【译】把这一点说得非常好。他说："要理解世界，你需要看见它。要证明你理解这个世界，你需要能够重现它。"所以你看到的这些 3D 模型、这些正在被做出来的游戏，你可以把它当成一个 AI 可以自主探索的游乐场。我希望你在看后面这些例子时把这一点记在心里，因为它不只是"哦，一个好玩的游戏"这么简单。它是对现实的模拟。这才是它的本质。那么话说到这，在进入这些例子之前，我们先快速看一眼基准测试。好。长话短说，他们基本上就是在追赶并击败 Astra 6.3——就是 OpenAI 上周发布的、让所有人都惊叹不已的最新模型——而他们做到了。它在智能体编程、法律工作这类项目上获胜，但在商业工作流这些方面略逊于 Astra。它在机器人技术和网络安全方面也更强，但真正重要的是其中一些实际例子。所以我们来看看真实结果，感受一下这东西能做什么。下一段我想先给你看一段我在美国自家客厅拍的小视频。就是我在厨房里随手拍的一段自拍小视频。哦不，等等。这是 Opus 复刻的一个客厅和后院区域。我是说，看看这草。它的做法是使用一款叫 Blender 的 3D 建模软件，而这软件甚至不用跑在你的电脑上。它就在聊天窗口里运行。它可以自己起一台电脑然后用 Blender。如果你给它视频或参考图片，它就能做出这样的可视化效果。再提醒一下，在这些游戏引擎里，所有物理定律都是通过计算机代码模拟的，这就是为什么树叶的摆动看起来和现实世界里树叶的摆动几乎一样。游戏设计师们已经钻研了几十年才掌握这一点。而现在模型可以在我们的其他一些例子里利用它。有意思的是，Twitter 上的 Res 用 20 个智能体并行构建了这个，所以这些智能体可以——你知道的——通过攻占不同街区来构建纽约，或者让一个智能体去测试所有自行车站点、看它们是否真的能用，同时另外 99 个智能体在做其他部分。所以搞出这样的东西不需要花上好几天。你只需要并行生成多个，很快就能做完。那么，在我们深入之前，先来看看它和其他模型的对比，因为没错，这看起来——

[240s - 360s]

Looks fantastic, but I don't think I'm the only one who wants to see comparisons between. Okay, is Astra better at this stuff, or is it Opus? So here's an example of a running fox animation created by all three models. I mean, usually these things used to be night and day. At this point, honestly, first look, it's kind of hard to even pick a winner. You need to start getting nitpicky. I will say that the first thing that occurs to me is that Astra and Sonnet, well, the physics that just don't look that real. Honestly, Opus at the top, which is Claude's best model now, looks more like an animal would actually move versus Sonnet and Astra are more like a designer animating it by hand and not doing the best job. But then again, consider that the middle fox is Sonnet, which you can now try on a free plan. I mean, if you have a fresh email, you know, sign up for an account, and boom, you can create things like this while ordering your double caramel oat milk frappuccino in the morning. I guess. Okay, let's get even more concrete on an example that we actually use in our own workflow. You might have seen on these videos that I create every week. I call it AI news you can use. We use more and more AI video editing, and concretely, we use more and more AI motion graphics. So we took the same prompt, same footage, and gave it to Astra 6.3, which was actually our model of choice for our motion graphics in the past week, versus this new one, Opus 5.6. And before I tell you which one is which, just let me know what you think, what you prefer. This is number one, and this is number two. Okay, here's for the reveal. The first one was Astra 6.3, the second one Opus 5.6. Which one did you choose? Leave a comment below. To me, having played with these models so much, I already knew that this would be Opus from just seeing it. It's just a bit more playful, a bit more rounded. It's a bit more fun. I personally, between these two, I think I still like Astra because of the outlines that it did around the logos here, and also the title hops out more. But that's a personal preference thing. If you're curious about the exact test, well, here are the details that we ran. This is the exact prompt.

【译】看起来非常棒，但我觉得不是我一个人想看它们之间的对比。好，到底是 Astra 更擅长这类东西，还是 Opus？这里有一个奔跑的狐狸动画，由三个模型分别创作。我是说，以前这类对比往往是天壤之别。而到了现在，说实话，第一眼看上去甚至很难选出赢家。你得开始吹毛求疵才行。我得说，我脑子里冒出的第一件事是，Astra 和 Sonnet，呃，物理效果看起来就是没那么真实。老实说，上面那个 Opus——Claude 现在最强的模型——看起来更像一只动物真实的移动方式，而 Sonnet 和 Astra 更像是设计师手工做的动画，而且做得还不是最好。不过话说回来，要考虑到中间那只狐狸是 Sonnet 做的，而你现在在免费套餐上就能试用它。我是说，如果你有个新邮箱，注册个账号，然后砰，你就能在早上点双焦糖燕麦奶星冰乐的同时做出这种东西。大概吧。好，让我们用一个我们自己工作流里真实在用的例子来讲得更具体一点。你可能在我每周做的这些视频里见过，我把它叫做"你能用的 AI 新闻"。我们越来越多地使用 AI 视频剪辑，具体来说，我们越来越多地使用 AI 动态图形。所以我们拿同样的提示词、同样的素材，交给了 Astra 6.3——过去一周它其实是我们做动态图形的首选模型——和这个新模型 Opus 5.6。在我告诉你哪个是哪个之前，先告诉我你怎么想、你更喜欢哪个。这是第一个，这是第二个。好，揭晓答案。第一个是 Astra 6.3，第二个是 Opus 5.6。你选了哪个？在下面留言告诉我。对我来说，玩过这么多这些模型，我光看就知道这个会是 Opus。它就是更俏皮一点、更圆润一点，更有趣一点。就我个人而言，在这两个之间，我想我还是更喜欢 Astra，因为它在这里给 logo 描的边框，而且标题也更跳出来。不过那是个人偏好的问题。如果你好奇确切的测试内容，这就是我们跑的详细设定。这是确切的提示词。

[360s - 480s]

And Opus took one hour 36 minutes, while Astra nailed this in six minutes. Now, mind you, this Pro version of the model is only accessible on the hundred-dollar consumer plan. Okay, for the next one, let's look at the concrete progress over a year here, because I pointed out at the beginning that people used to prompt for this pelican on a bicycle as kind of a general benchmark for these models, and you saw that evolution. But what happened to video over the last year? I mean, even a year ago, you could have asked Opus 4.5 to create a pelican on a bicycle, and it basically looked like this. It looks like something made by a four-year-old who got access to an iPad. Now, fast forward to today, the model that came out this week, same exact prompt. The difference uses the newer model. Look at the detail. There you go. One year of AI progress visible. Here's another two quick comparison of a pirate ship in the sea. Oftentimes, water is kind of a fantastic benchmark for how good these things are, because just water is so hard to simulate. It always was. And this one, again, Opus wins out. To be fair, I would not call this night and day. It's a bit more subtle. I mean, as this wave crashes, Opus looks so much better than Astra. Okay, next up, another comparison of a driving simulator here. You have Opus 5.6 on max effort and Astra 6.3 on ultra effort. As per usual, Opus took more time. How much usage you ate up is about the same. It's subtle, but when it comes to like simulating the real world, Opus is just next level. Do you see the water physics? Do you see how the reflections happen and show everything precisely? Do you see how moving the steering wheel is just a bit more akin to how a human would move? I mean, Astra was next level. This is next level, next level in terms of closeness to reality. So, how do we apply all of these capabilities to the real world? That's a very fair question, also very hard one to answer in the moment. As I shared, Opus 4.5 happened a year ago, and it took two months for us to get OpenClaw, which was the first thing that really harness the power of the model. But then it took six to 12 months for us to get consumer-grade application. So I expect the same to happen here. And right now, people are directing it at logic problems like solving Rubik's.

【译】Opus 用了一小时三十六分钟，而 Astra 六分钟就搞定了。不过提醒你，这个模型的 Pro 版本只能在 100 美元的消费者套餐上使用。好，下一个，我们来看看这一年来的具体进步，因为我在开头指出过，大家以前常用"自行车上的鹈鹕"作为这类模型的一种通用基准测试，你也看到了那个演变过程。那过去一年视频方面又发生了什么呢？我是说，哪怕一年前，你让 Opus 4.5 画一只骑自行车的鹈鹕，它基本上就是这个样子。看起来像是一个拿到 iPad 的四岁小孩做的。而现在，快进到今天，本周发布的模型，一模一样的提示词。区别在于这次用的是更新的模型。看看这细节。就是这样。一年的 AI 进步肉眼可见。这里还有另外两个海上海盗船的快速对比。水往往是衡量这些东西有多好的绝佳基准，因为水真的太难模拟了。一直就是这样。而这一次，同样是 Opus 胜出。公平地说，我不会把这叫做天壤之别。差别要更细微一些。我是说，当这道浪拍下来时，Opus 看起来比 Astra 好太多了。好，接下来，再看一个驾驶模拟器的对比。这边是 Opus 5.6 开到 max 强度，Astra 6.3 开到 ultra 强度。和往常一样，Opus 花了更多时间。消耗的用量倒是差不多。差别很细微，但在模拟现实世界这件事上，Opus 就是更高一个层级。你看到水的物理效果了吗？你看到反射是怎么出现、并且精确地映出万物的吗？你看到转动方向盘的动作是怎么更接近人类真实操作方式的吗？我是说，Astra 已经是下一个层级了。而这是层级的层级——在贴近现实的程度上。那么，我们怎么把这些能力应用到现实世界里呢？这是个非常合理的问题，也是当下很难回答的问题。正如我分享的，一年前 Opus 4.5 发布，我们花了两个月才迎来 OpenClaw——第一件真正把这模型的能力利用起来的东西。但之后我们又花了六到十二个月才迎来消费者级别的应用。所以我预计这次也会一样。而现在，大家正把它用在逻辑问题上，比如解魔方——

[480s - 600s]

Cubes already, where Astra is actually still the fastest, but Opus is way faster than the previous Opus 5.5. But mind you, Claude used less than half the moves of Astra, so in that way, guess it's smarter at predicting and simulating the future. And then here's another video clip that went viral on X. It's basically an explainer of what AI is. I mean, it's impressive, but I gotta say, it's also a little incoherent. It still lacks human direction. See that? It's cool. So conclusion: it's really hard to exactly say where this will be applied in the real world. In clips like the ones I've shown you, or in this one, that it's just really good at simulating reality, physics. I mean, look at this clip. Just looks too real, realer than most video games that are out there. But if you were forced to say where this will be applied, well, one thing that comes to mind is virtual reality will just get to the next level. All of a sudden, you can take those Meta glasses and integrate things like Google Translate in real time. You can do things like this video shows, where it remaps the entire menu into your own language, or you can imagine spots that have no billboards turning into Times Square, or shops allowing for these whole new experiences. We will see all that over the course of the next year or two. This is the technology. Reality will have to catch up with it now. And I hope a video like this inspires you and makes you think and makes you want to talk to other people about what this could be applied to. I would love to hear your thoughts in the comments below, as per usual. And finally, if you want something really practical to try today, beyond some of these demos for just giving it videos and reconstructing 3D spaces and simulating reality, well, there's a new product by Claude called Claude 3D Builds. I think this is the one thing worth pointing out beyond Opus and Sonnet this week. So if you describe an object, this thing doesn't just model it, but it also gives you the components and a simulation environment, which you could then really easily take and put into a 3D printer and basically could recreate any object at home really simply. And if you add a little electronics, you could build things like this at home all of a sudden. My favorite one of the examples they showed must be this cat toy, where it even simulated how the cat would be in.

【译】已经开始解了，在解魔方这件事上 Astra 其实仍然是最快的，但 Opus 比上一代 Opus 5.5 快了非常多。不过提醒你，Claude 用的步数不到 Astra 的一半，所以从这点来看，我猜它在预测和模拟未来方面更聪明。然后这里还有另一段在 X 上疯传的视频片段。它基本上是一个讲解"AI 是什么"的说明片。我是说，很惊艳，但我得说，它也有点不连贯。它仍然缺乏人的引导。看到了吗？挺酷的。所以结论是：真的很难准确说这东西会被应用到现实世界的哪个地方。在我给你们看的那些片段里，或者在这个片段里，它就是非常擅长模拟现实、模拟物理。我是说，看看这段。看起来太真实了，比市面上大多数电子游戏还真实。但如果非要你说它会被用在哪里，嗯，我能想到的一点是虚拟现实将直接迈上一个新的层级。突然之间，你可以戴上 Meta 的眼镜，实时整合像 Google 翻译这样的东西。你可以做像这段视频演示的事情——它把整份菜单重新映射成你自己的语言——或者你可以想象那些没有广告牌的地方变成时代广场，或者商店允许这些全新的体验。这一切我们会在接下来一两年里看到。技术已经在这儿了。现在轮到现实去追上它了。我希望这样一期视频能启发你、让你思考、让你想去和别人聊聊这东西能用来做什么。老规矩，我很想在下面的评论里听到你的想法。最后，如果你想要点今天就能真正上手试试的实用东西——除了那些只给它视频、重建 3D 空间、模拟现实的 demo 之外——嗯，Claude 推出了一个新产品，叫 Claude 3D Builds。我觉得这是本周除了 Opus 和 Sonnet 之外唯一值得指出来的东西。只要你描述一个物体，这东西不只给它建模，还会给你零部件和一个仿真环境，然后你可以非常轻松地拿去丢进 3D 打印机，基本上在家就能很简单地复刻任何物体。如果你再加点电子元件，你突然之间就能在家里做出这样的东西。他们展示的例子里我最喜欢的一定是这个猫玩具，它甚至模拟了猫会怎么——

[600s - 633s]

Interacting on this custom cat climbing wall. For this, you would need to take it to a carpenter, though. But I hope you can see how there's a world of possibilities now. Finally, I just want to wish you and your family a Merry Christmas. Hope you have a restful few days. It's been a while, dear. I don't think this is slowing down anytime soon. I'm here to guide you through what is happening in the world. And the next year, I'm looking to share more of my own journey with all of this stuff and the business that we've been building. If you're curious about that right now, check out my Instagram. Probably the best space to connect personally. But yeah, that's pretty much it. That's this week's video. My name is Igor, and I wish you happy holidays.

【译】——在这个定制猫爬墙上互动的样子。不过要做这个的话，你得把它拿去交给木工。但我希望你能看到，现在有一个充满可能性的世界。最后，我只想祝你和你的家人圣诞快乐。希望你有几天好好休息。已经有一阵子了，亲爱的。我不认为这股势头会在短期内慢下来。我会在这里引导你了解世界上正在发生什么。而明年，我打算分享更多我自己在这一切里的旅程，以及我们一直在打造的业务。如果你现在就对此好奇，去看看我的 Instagram。那大概是建立个人联系的最佳地方。好，差不多就是这样了。这就是本周的视频。我是 Igor，祝你节日快乐。
