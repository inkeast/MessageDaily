---
title: "主持人称 DeepSeek V4.1 Flash 1214「非常接近 Opus 5.5」：递归自我改进写进发布说明，昇腾内核能力随开放权重一起扩散"
date: 2026-12-20T12:24:08+08:00
draft: false
tags: ["灰色信源", "Matthew Berman", "DeepSeek", "开源模型", "模型发布", "Agent", "Coding", "评测", "中美AI", "AI趋势", "芯片"]
categories: ["podcast-summary"]
summary: "Matthew Berman 单人讲解 DeepSeek V4.1 Flash 1214 开放权重发布：主持人称其 OSWorld 83.3% 超过 GPT-6.2 Sol，Terminal-Bench 61 分距 Claude Opus 5.5 约 5 分；公告把递归自我改进写进目标，两个内部基准显示模型已能为自身训练写内核，其中一项专为华为昇腾 950DT。多家推理服务商竞争，官方价每百万输入 15 美分；未量化需约 614 GB 显存，量化版与去审查版在数小时内出现。主持人引用 Gavin Baker 对出口管制的批评但声明不表态。视频由 Zapier 赞助，主持人披露持有 LM Studio 少量股份。"
---

## 先说结论

这期十三分钟的单人视频，Matthew Berman 想说的不是「又一个大模型」，而是一件事：DeepSeek V4.1 Flash 1214（12 月 14 日发布、开放权重）把「递归自我改进」直接写进了公告，并用两个内部基准——Internal-RSI-Infra-Bench 与专为华为昇腾 950DT 写内核的 Internal-Ascend-Kernel-Bench——来证明模型已能接手自身训练所需的基础设施工作 [120s–360s]。在他念出的基准表上，这个参数量仅为 Kimi K3.1 两成的模型，OSWorld 83.3% 超过 GPT-6.2 Sol、Terminal-Bench 61 分距 Claude Opus 5.5 约 5 分，「还称不上 Opus 5.5，但非常接近」[0s–120s]、[360s–480s]、[600s–720s]。真正的矛盾有两层：一是「接近前沿」并不均匀——科学类终端任务仍远落后于前沿实验室 [360s–480s]；二是开放权重让 RSI 工具链、每百万输入 15 美分的价格和「几小时内出现的去审查版」同时发生，而训练硬件这条线也随之从 NVIDIA 转向昇腾，主持人引用 Gavin Baker 称出口管制可能因此「把稳赢变成可能的失败」，但两次声明自己不表态 [240s–360s]、[480s–720s]。读者应关心，因为「不依赖单一闭源供应商」在这个模型上第一次成为普通用户当天就能执行的选项：多服务商竞争定价，量化版已到，LM Studio 一键匹配硬件 [480s–600s]、[720s–783s]。需要披露：本期视频由 Zapier 赞助（主持人口播称其为「本期赞助商」），主持人另披露自己是 LM Studio 的很小投资人；文中数字与说法均为主持人及其引用者口径，本文未做独立核实。

## 信源说明

频道与节目：YouTube 频道 Matthew Berman（Forward Future），单人讲解，讲者为 Matthew Berman 本人，无嘉宾（据视频页面公开元数据与频道公开资料）。视频：Open Source AI Just Got Scary Good，[https://www.youtube.com/watch?v=RsK_2eLVZH8](https://www.youtube.com/watch?v=RsK_2eLVZH8) ，发布于 2026-12-16，时长 13 分 03 秒（783 秒）。

赞助披露：本期含自动化平台 Zapier 的赞助口播——主持人原话「plug it into Zapier, the sponsor of today's video」，位于 [240s–360s] 段末至 [360s–480s] 段中；口播称 Zapier 有 15 年以上自动化经验、逾一万种集成、300 万家公司使用（含主持人的公司）。正文未复述广告内容，但凡涉及「把 DeepSeek 接入 Zapier 做自动化」的建议均应视为带有商业关联。此外，主持人推荐 LM Studio 时披露「我是他们很小的投资人」[720s–783s]。

标题与内容：标题「Open Source AI Just Got Scary Good」指向开源 AI 的进步，全片确实围绕开放权重模型 DeepSeek V4.1 Flash 1214 的演示、内部基准、基准表、价格、芯片与本地运行展开，标题与内容相符；标题是否经上传后修改，从给定信息无法确认，按现标题记录。

转写方式与覆盖：本文依据英文自动转写整理，已应用成文前核实的专名校正（SWE-sweep、Ascend 950DT、OSWorld、Kimi K3.1、Terminal-Bench、GPT-6.2 Sol、Internal-RSI-Infra-Bench、Internal-Ascend-Kernel-Bench、Ascend-Kernel-Bench 等）；全片 7 段 [0s–783s] 完整读取，无受损或空白时段。「Open Uncensored」（去审查版发布者）与「Relay」（推理服务商）两处专名无法核实，保留转写原文。音频中主持人只念出 Terminal-Bench「61」与 Terminal-Bench Science「46%」，未念 SWE-sweep 分数，本文按口播记录、不补精度；「614 GB 显存」为主持人转述 ChatGPT 的估算，非官方规格。

声明：本文为转写整理与归纳，数字与说法归属节目/主持人及其引用者（Gavin Baker 的帖文、ChatGPT 的显存估算），未独立核实。

## 一个「基本达到前沿」的开源模型，先用四段演示说话（[0s–240s]）

Matthew Berman 开场给这期定调：DeepSeek 刚发布了一个「基本达到前沿水平」的开源模型，快、高效、便宜，而且能在本地运行 [0s–120s]。这四个形容词其实是四个待验证的主张——快不快看效率基准，便宜不便宜看价格表，能不能本地跑看显存门槛——节目后半段会逐一回到它们。型号是 DeepSeek V4.1 Flash 1214，他特意解释后缀「1214」就是 12 月 14 日，公告帖在他录制时「刚发出几个小时」。口号是「More autonomy, less effort」（更多自主性、更少费力），官方称这一版解决了上一版的不少限制，能跑更长的任务、效率也更高，整体性能「媲美数倍于自身规模的开源模型」[0s–120s]。Berman 的预判说得很直白：看完基准「你会发现它还称不上 Opus 5.5，但非常接近」[0s–120s]。上一版 V4.1 Flash（10 月的 1017 版）他在十月底已经实测过，当时的判断是「质量逼近 Opus 5.5 而价格是其零头」；两个月后的这一版，他把重点放在了电脑控制上（见本博[《26 美分一个智能任务》](https://inkeast.github.io/MessageDaily/posts/2026-10-29-matt-berman-deepseek-v41-flash-crushed/)）。

第一段演示是 Blender（开源 3D 建模与渲染软件）[0s–120s]。Berman 先放成图——看起来像照片级真实的渲染——再回放过程：新模型逐步操控 Blender，把整个场景搭出来，每一个物体、每一张贴图、整个场景都由 DeepSeek 完成。紧接着「因为这还不够」，DeepSeek 又把这张渲染图放进 Photoshop 做成一张「70 年代风格」的海报，「毫无问题」[0s–120s]。两段演示连起来看的含义是：它不只是生成一张图，而是跨两个桌面软件把「制作→排版」串成一条流水线，这正是 computer use（电脑操作）类能力与纯文本生成的区别所在——模型要读懂界面、规划步骤、在真实软件里逐步执行，而不是只写出一段代码。

第二段是浏览器控制 [0s–120s]。Berman 承认画面里全是中文网站和中文界面——「这是中国实验室、中国模型」——但他的关注点是速度：「看它有多快」[0s–120s]。第三段是他称之为「鹈鹕测试」的经典题目：只需极少提示和少量参考，模型就生成了鹈鹕与自行车的画面（转写此处为「writing a bicycle」，疑为 riding a bicycle，即「鹈鹕骑自行车」）[0s–120s]。这道题在圈内常被当作检验模型代码生成能力的「即兴小测」，它考察的不是画质，而是模型能否在极少提示下把一个具体、略带荒诞的要求落成可运行的结果。

第四段演示最值得留意，因为 Berman 自己挑了刺 [120s–240s]。模型渲染出一只机械手在解魔方，他回放后指出：「手指其实没有在转动魔方」，所以「远非完美」——「除此之外，我认为它看起来相当不错」，「也许下一版会有」[120s–240s]。四段演示从「搭场景」到「跨软件」到「开浏览器」再到「物理一致性」，难度是递进的；最后一项暴露的短板恰恰是前几项掩盖的——界面操作可以靠步骤规划弥补，而真实世界的物理约束不能。四段都是单次展示，没有成功率、耗时或对照；读者应把它们当作「能力存在」的证据，而不是「能力稳定」的证据。真正让 Berman 兴奋的东西不在演示里，而在公告的文字中——下一节回到他称之为「疯狂的部分」。

## 「疯狂的部分」：DeepSeek 把递归自我改进写进了发布说明（[120s–360s]）

演示之后，Berman 说「这才是疯狂的部分」：DeepSeek 没有含糊其辞，而是直接奔着递归自我改进（RSI，recursive self-improvement）去 [120s–240s]。他读了公告原文：「为了走向递归自我改进，新模型强化了自身训练所需的关键能力，包括内核（kernel）开发和框架设计」；为了衡量这些能力，DeepSeek 自建了两个内部基准 [120s–240s]。第一个叫 Internal-RSI-Infra-Bench，覆盖分布式并行与通信、强化学习（RL）基础设施、智能体 harness（agent harness，模型外围的运行框架）开发、容错存储等 [120s–240s]。Berman 的翻译是：「也就是围绕模型开发本身的一切——让这个模型能够改进模型训练与服务的好坏、效率和速度」[120s–240s]。换言之，这一版衡量自己的尺子，不是「答题对多少」，而是「能不能接手训练自己的那套基础设施」。Two Minute Papers 同一天也解读了这两个内部基准，把它们称作「最大的」看点，并强调自主性越大越需要强监督（见本博[《讲者称递归自我改进「正在开始」》](https://inkeast.github.io/MessageDaily/posts/2026-12-19-two-minute-papers-deepseek-v41-flash-1214-rsi-benchmarks/)）。

Berman 随即把镜头拉回美国前沿实验室 [120s–240s]。他说「昨天的视频」里谈过，Anthropic 一直在用自己的模型做「完全一样的事」；Anthropic 一边称暂停下一代模型的训练到 1 月，一边「全速前进」地确保基础设施的其他每一部分都尽可能好——而 DeepSeek 现在做的是同一件事（他「昨天那期」本博未收录；同频道 12 月 5 日那期谈 Anthropic 暂停下一代训练至 1 月与 RSI 等待期的整理，见[《开源追到 64 天，闭源捂着什么？》](https://inkeast.github.io/MessageDaily/posts/2026-12-08-matt-berman-open-weights-gap-anthropic-internal-rsi-safeguards/)）。差别在他看来只有一个词：开放。「这才是美妙之处：任何其他实验室都能拿走 DeepSeek 的成果自己做。不再是只有 Anthropic 才能在架构上享受这些不可思议的进步——现在任何人都可以，任何初创公司都能下载这个模型、开始推进优化」[120s–240s]。这是主持人的价值判断，不是可验证的事实，但它点出了本轮发布真正的分发含义：RSI 所需的「模型写训练基础设施代码」能力，第一次以开放权重的形式交到了没有自建巨型集群的人手里。

第二个内部基准是 Internal-Ascend-Kernel-Bench，专门评估模型为 Ascend 950DT 加速器编写复杂内核的能力 [120s–240s]。Berman 对观众的提醒是：「没听过不要紧，但记住它，后面会回到这一点」——这个伏笔要到节目后半段关于芯片依赖的讨论才收回。分数上，他念了 Internal-RSI-Infra-Bench 的三档：DeepSeek V4 Pro 28%，两个月前的 V4.1 Flash 41%，今天的 V4.1 Flash 48.1% [240s–360s]；Ascend-Kernel-Bench 则是「从 V4 Pro 到 V4.1 Flash 大幅提升，再到最新 Flash 又跳了 15%」，他没有念具体数值 [240s–360s]。两个都是内部基准，外界无法复核，只能把它们当作 DeepSeek 对自身进步方向的自述。

最后他展示了开放权重带来的即时生态反应 [240s–360s]。模型「现在就在 Hugging Face 上」；发布「几个小时内」，一个署名 Open Uncensored（转写原文，无法核实）的「完全无审查版本」已经出现，他演示了在 Hugging Face 页面进入 Files and Versions 下载 safetensors 权重文件的过程 [240s–360s]。Berman 把这归为开源的「众多好处之一」：更多开发者与研究者能盯着模型、理解它、加固它周围的安全与保障，「然后疯狂地优化它」；而优化的直接产物之一，是他反复强调的「便宜」——价格是「本来就比较便宜的 Opus 5.5」的零头 [240s–360s]。去审查版在几小时内出现这件事，他只作展示、未加评价；从这些信息可以推断，同一机制既让「更多眼睛」成为可能，也让去除安全对齐的再分发无法被原始发布者控制——这是开放权重的一体两面，而非节目的结论。

## 基准表上的位置：以「分」计的差距，和以「集群」计的对手（[360s–600s]）

赞助口播之后，Berman 转到基准表 [360s–480s]。表的列是四家：最新版 V4.1 Flash 1214、上一版、MiniMax M4（他称「很棒的模型」）、Kimi K3.1 Pro——后者「被广泛视为最佳开源模型，虽然现在也许不是了」，而且「大得多」，「除非家里有集群」否则没法本地运行 [360s–480s]。外部参照系则是闭源前沿：GPT-6.2 Sol、Claude Opus 5.5，以及他统称的「前沿实验室」。把「能不能本地跑」直接写进对开源模型的评价，是 Berman 一贯的视角：在他这里，开源模型的价值不只是分数，还有「谁拿得到、跑得起」。

下表是他口播中念出的数字（均为主持人读图口径，未核对原始基准表；他未念出的项目留空）：

| 基准 | V4.1 Flash 1214 | 对照 | 主持人评语 |
| --- | --- | --- | --- |
| Terminal-Bench（终端任务） | 61 | Kimi K3.1 Pro 68；GPT-6.2 Sol「基本同分」；比 Opus 5.5 低 5 分 | 「紧随」最佳开源模型，距公开前沿 5 分 |
| Terminal-Bench Science | 46% | — | 开源中「真的碾压」，但「远落后于前沿实验室」 |
| OSWorld（电脑与浏览器控制） | 83.3% | 击败 GPT-6.2 Sol；仅次于 Opus 5.5 | 「有点疯狂」，因 GPT 系列一直是该项最强 |
| SWE-sweep（软件工程） | 未念分数 | — | 显著缩短任务时间、同时提升性能与质量 |

Terminal-Bench 上，「61 对 68」的差距是分数级的，而 Opus 5.5「至少仍是 Anthropic 公开提供的绝对前沿」——「至少」二字是主持人加的限定，与他一贯的判断一致：闭源实验室手里可能还有未公开的更强模型 [360s–480s]。Terminal-Bench Science 的 46% 看似矛盾——在开源里「真的碾压」，却「远落后于前沿实验室」——其实说的是开源阵营内部无人能及，但与闭源前沿不在同一档 [360s–480s]。OSWorld 的 83.3% 击败 GPT-6.2 Sol，他说这「有点疯狂」，因为「ChatGPT 加上 GPT 系列一直都是浏览器使用和电脑控制方面最好的」[360s–480s]、[480s–600s]。这一项与前文的 Blender、Photoshop、浏览器演示互相印证：这一版显然把电脑操作当作了主攻方向，而在这个方向上它已经越过了 OpenAI 的公开模型。

SWE-sweep（软件工程任务基准）他没有念具体分数，只说新版本「显著缩短了完成任务所需时间」，同时「提升了性能、提升了质量」[480s–600s]。Terminal-Bench 上也有同类的效率描述：新模型的 low 档（低推理投入）胜过上一版的 max effort 档（最高推理投入），而且「显著更快」[480s–600s]。这条比「61 对 68」更值得记——它说的是跨版本比较里推理档位可以下移，同等质量下成本与延迟都在下降；读者看任何「新版胜旧版」的说法时，都该先问档位是否对齐，这里主持人主动给出了答案。

把这几项放在一起，可以推出一个节目没有明说的判断：这个模型与前沿的距离并不均匀——在电脑操作上已贴近 Opus 5.5、超过 GPT 系列，在终端任务上差 5 分左右，在科学类终端任务上则明显落后。用一句话概括就是「接近前沿、但不是全面接近」；Berman 开场那句「还称不上 Opus 5.5，但非常接近」，在基准表上得到的是有条件的印证。分数之外，接下来他要说的是价格——以及价格表下面那层更少被谈到的结构。

## 便宜从哪里来，芯片往哪里去：价格表后面的两层结构（[480s–720s]）

「这才是开放权重模型真正闪光的地方」——Berman 转到价格前先给了机制：所有推理服务商都能拿到同一个模型，各自找「小优化」、持续压价，受益的是终端用户 [480s–600s]。他念出的数字里，DeepSeek 官方直供是每百万输入 15 美分、每百万输出 60 美分、每百万缓存输入「千分之三美元」（即 0.3 美分），速度「近 200 token/秒」；Cloudflare 与官方同价（15 美分与 60 美分）；转写为「Relay」的服务商报 2 美分与 50 美分（专名无法核实）；Inference.net 他只提了名字 [480s–600s]。缓存价与输入价相差 50 倍这一点他没展开，但对要跑长代理循环的读者，这往往比「每百万 15 美分」更能决定账单。开放权重的「便宜」在这里被解释得很清楚：它不来自训练成本更低，而来自分发层的竞争——所谓推理服务商（inference provider），指的是自己部署模型、按 token 卖算力的公司；权重一开放，任何有 GPU 的公司都能成为卖家。

第二层结构是他此前埋下的伏笔 [480s–600s]。「记住我让你注意的这个——Ascend 950DT 加速器」，他说，「那是一块中国 GPU」。为什么要紧？他引了 Gavin Baker 的一段帖文：「值得注意的是，DeepSeek 使用华为昇腾加速器，而不是美国 GPU（即 NVIDIA），并开始与其他更以美国 GPU 为中心的中国实验室拉开距离」[480s–600s]。Berman 随即划了立场边界：「无论你怎么看出口管制，中国肯定在开发自己的芯片」[480s–600s]。

进入 [600s–720s]，他把推论往前推了一步：如果美国继续只采用来自中国公司的开源模型，「我们也会变得过度依赖中国芯片」；而「这正是我们现在看到的」——芯片在变好，模型为这些芯片优化、也反过来优化这些芯片 [600s–720s]。DeepSeek 由此成为对其他中国实验室的示范：「如果你用华为芯片，就能以零头成本得到相近性能」。他给了一个对照数字：Flash 模型的参数量是 Kimi K3.1 的 20%，而后者「主要用 NVIDIA GPU 训练」[600s–720s]。这个对照把技术选择和地缘政治连在了一起——参数效率越高，对最先进芯片的依赖就越低，出口管制的杠杆就越弱。

Berman 显然知道这段话的分量，所以两次撇清：「我在这里不是在陈述我的意见」，「我再说明，我不表态同意或不同意」[600s–720s]。他读的 Gavin Baker 第二段原话是：「这意味着华盛顿的对华鹰派很可能对美国国家安全造成了无法估量的损害，把旧 GPU 出口政策下对华稳赢的 AI 胜局变成了可能的失败。」他的解释是：如果当初给中国更多芯片、哪怕是老一代芯片，实验室就会用那些芯片开发模型并持续依赖它们，而不是「开始基于中国自研芯片构建模型」[600s–720s]。需要提醒的是，Gavin Baker 的身份视频里没有介绍，这段推论的前提——「更多芯片本可以维持依赖」——是一个反事实判断，节目没有提供证据；而「DeepSeek 使用昇腾」本身也是引文口径，本文未独立核实。

## 「能本地跑」的真实门槛，以及主持人为什么催你今天就试（[600s–783s]）

芯片讨论之后，Berman 回答了「去哪里拿」：官方版与去审查版都在 Hugging Face，「现在就能下载」，链接放在视频简介 [600s–720s]。但他紧接着给「可本地运行」泼了冷水：未量化形态下它仍是大模型，「需要相当强力的 GPU——但可以跑」。显存数字他大方地说明了来源：「据 ChatGPT」，需要 614 GB 总显存；接着点名三台设备——RTX 5090 不行、RTX 6000 Pro Blackwell 不行、「连 DGX Spark 也不行」[600s–720s]。换句话说，开场那句「你甚至可以在本地运行它」，对绝大多数个人硬件在未量化前提下并不成立；这个数字来自 ChatGPT 而非官方规格，读者应把它当量级参考而非精确值。

转折出现在下一段 [720s–783s]：「因为它是开源、开放权重，量化版本即将推出——我说早了，量化版本已经到了」。量化（quantization）指用更低精度的数值存储权重，代价是可能损失少量质量，换来显存占用大幅下降；录制过程中就从「即将」变成「已经」，这本身就是开放权重生态的反应速度——原始发布方不必为每种硬件适配，社区会在几小时内补齐。于是他的建议变得非常实际：「如果这一切听起来很混乱，其实不用想太多」——下载 LM Studio，它「消除所有猜测」，会告诉你适合你机器的模型；他随即披露「我是他们很小的投资人」[720s–783s]。另一边，云端选项也在扩张：「这些就是现在能拿到这个模型的所有推理服务商，我保证很快还会有更多」，你喜欢的服务商「大概都会有」[720s–783s]。本地与服务商两条路同时打开，是开放权重与闭源 API 最大的使用差别：闭源模型的价格与可用性由一家公司决定，而这里用户可以在「自己跑」与「货比三家」之间切换。

收尾处他把整期节目收束为一个行动建议 [720s–783s]：如果一直犹豫尝试开源、或觉得本地下载太难，「今天真的应该试试」；「从未如此重要」，因为「你不想完全依赖闭源实验室」。他指向「昨天的视频」——关于 Anthropic 现在领先多远——作为「为什么重要」的展开（该期本博未收录；同频道此前关于开放权重差距与 Anthropic 内外 RSI 的讨论，见[《开源追到 64 天，闭源捂着什么？》](https://inkeast.github.io/MessageDaily/posts/2026-12-08-matt-berman-open-weights-gap-anthropic-internal-rsi-safeguards/)）。这个建议带有两重商业关联（Zapier 赞助、LM Studio 持股），两者都在片中说清了；剥开这两层，他的论点仍然成立：当一个接近前沿的模型同时具备「多家服务商竞争定价」和「可量化后本地运行」两条出路时，「不依赖单一闭源供应商」第一次成为一个普通用户当天就能执行的选项，而不是口号。需要保留的一点是：同一个让量化版几小时内出现的机制，也让去审查版同样快地出现——本地自由与安全对齐的失控，对发布者来说是同一枚硬币的两面，节目对后者只作了展示、没有展开。

## 这期节目意味着什么

把这十三分钟放回行业坐标里，它记录的不是一次例行的版本更新，而是三件事被绑在了同一个发布里：一个接近前沿的开放权重模型、一套「模型改进自身训练基础设施」的内部基准、以及一条从 NVIDIA 移向昇腾的训练硬件线。如果主持人的读法成立，「只有巨头能启动自我改进」和「CUDA 生态锁定」这两道护城河会同时变浅——但这是推断，不是节目结论；而且两个内部基准都是 DeepSeek 的私有尺子，外界既不能复现 48.1%，也不能验证「为昇腾写内核」在真实集群上的收益。Gavin Baker 那段「稳赢变可能的失败」的反事实推演同样没有证据支撑，主持人自己也两次声明不表态。

对读者而言，观察姿态比结论更重要。其一，看 DeepSeek 后续是否把内部基准公开可复现、是否披露训练所用芯片的比例——这两个「是否」比任何单次分数都更能判断 RSI 叙事的真伪。其二，读任何开放模型的价格表时，先看缓存价与推理档位是否对齐，再看「每百万多少美元」；看本地可行性时，看量化版的质量损失，而不是「可本地运行」这句口号。其三，这期有两重商业关联——Zapier 赞助与 LM Studio 持股——主持人都在片中说清了；而开放权重的意义恰恰在于，你可以不信任何人的转述，下载权重自己验证。

## 行业机制与启发

**链条一：递归自我改进写进发布说明，并以开放权重交付 → 「谁能启动自我改进闭环」的门槛可能下降。** 变化/信号：主持人读出公告原文，称新模型强化了自身训练所需能力（内核开发、框架设计），并用 Internal-RSI-Infra-Bench 衡量——V4 Pro 28% → 两个月前的 V4.1 Flash 41% → 本版 48.1% [120s–240s]、[240s–360s]。直接原因：主持人解释，这一版衡量的不是答题，而是「模型能否接手训练与服务自己的基础设施」；他把这与 Anthropic「暂停下一代训练至 1 月、却在基础设施上全速前进」并列 [120s–240s]。谁获得/失去：没有自建巨型集群的实验室与初创公司获得可下载的 RSI 工具链（主持人观点 [120s–240s]）；前沿实验室失去对这类能力的独占（推断）。二阶影响（推断）：若内部基准反映真实闭环，RSI 的竞争点会从「谁有模型」转向「谁有验证与算力把闭环跑起来」；同时各实验室会更有动机把自我改进基础设施划为不公开的核心资产。未来观察指标：DeepSeek 是否公开内部基准的评测细节；各实验室是否披露「模型自写训练代码比例」；开放模型与前沿模型在代理基准上的差距是否继续收敛。对读者的启发：评估一家实验室的护城河，与其看单次发布分数，不如看它是否拥有并能运转「改进改进过程」的基础设施——以及是否愿意把尺子亮出来。

**链条二：模型为昇腾写内核，且参数效率更高 → 出口管制的杠杆减弱、训练硬件多元化。** 变化/信号：第二个内部基准 Internal-Ascend-Kernel-Bench 专为华为 Ascend 950DT 加速器编写复杂内核而设 [120s–240s]；主持人引 Gavin Baker 称 DeepSeek 使用华为昇腾而非 NVIDIA，并「开始与其他更以美国 GPU 为中心的中国实验室拉开距离」[480s–600s]；本版参数量为 Kimi K3.1 的 20%，后者「主要用 NVIDIA GPU 训练」[600s–720s]。直接原因：芯片在变好，模型为芯片优化、也反过来优化芯片 [600s–720s]——模型写内核的能力补上了非 NVIDIA 芯片最大的短板（软件生态）。谁获得/失去：使用昇腾的训练方减少对 CUDA 的依赖、可能以「零头成本」得到相近性能（主持人口径 [600s–720s]）；NVIDIA 失去部分生态锁定，美国政策圈失去「芯片依赖」这一杠杆（Gavin Baker 引文 [600s–720s]）。二阶影响（推断）：若其他中国实验室跟进，美国开发者长期采用中国开源模型，训练硬件栈会随模型一起输出——主持人称这正是「我们现在看到的」[600s–720s]。未来观察指标：是否有第三方在昇腾集群上复现内核加速；中国各实验室披露的训练芯片比例；美国政策对「采用中国开源模型」的态度是否从模型层扩展到硬件层。对读者的启发：参数效率不只是成本问题，它决定了「最先进的芯片是不是必需品」——这就是为什么一个内核基准会出现在地缘政治的讨论里。

**链条三：开放权重 → 多服务商竞争与社区量化同时发生 → 价格与本地门槛双降，用户获得「切换权」。** 变化/信号：主持人称所有推理服务商拿到同一模型后「各自找小优化、持续压价」，官方直供每百万输入 15 美分、输出 60 美分、缓存输入 0.3 美分，近 200 token/秒；Cloudflare 同价、转写「Relay」报 2 美分与 50 美分、Inference.net 等多家竞争 [480s–600s]。另一边，未量化需「据 ChatGPT」614 GB 显存、RTX 5090 / RTX 6000 Pro Blackwell / DGX Spark 都跑不动 [600s–720s]，但量化版在录制当天「已经到了」，LM Studio 可匹配硬件 [720s–783s]。直接原因：权重开放后，部署与适配不再是发布方的专利。谁获得/失去：终端用户获得「自己跑」与「货比三家」之间的切换权（推断）；闭源实验室失去对价格与可用性的单方决定。二阶影响：同一个机制让去审查版在几小时内出现 [240s–360s]——本地自由与安全对齐的失控是一枚硬币的两面，节目只展示了前者。未来观察指标：各服务商价差是否持续收窄；量化版在常见消费级显存下的质量损失；去审查再分发的监管反应。对读者的启发：看价格表先看缓存价与档位是否对齐——新模型的 low 档已胜过上一版的 max effort 档 [480s–600s]，这意味着「同分不同价」的比较会越来越常见。

**链条四：电脑操作成为主攻方向，且与前沿的距离不均匀 → 开放模型的选型逻辑从「总分」转向「按任务」。** 变化/信号：Blender 搭场景并转入 Photoshop 排版、浏览器控制、鹈鹕测试、机械手解魔方四段演示 [0s–240s]；OSWorld 83.3% 超过 GPT-6.2 Sol、仅次于 Opus 5.5，Terminal-Bench 61 分距 Opus 5.5 约 5 分，Terminal-Bench Science 46% 却「远落后于前沿实验室」[360s–480s]。直接原因：主持人称本版「解决了上一版的一堆限制、能跑更长更高效」，并暗示电脑控制是训练重点 [0s–120s]、[360s–480s]。谁获得/失去：依赖电脑操作的工作流（设计、网页任务）获得可用且便宜的开源选项；GPT 系列失去「浏览器与电脑控制最强」的默认地位（主持人口径 [480s–600s]）。二阶影响（推断）：开源模型在代理型任务上的可用性上升，会加速「多模型路由」——按任务选模型而非一个模型包打天下。未来观察指标：OSWorld 类基准上开源与闭源的下一轮对比；机械手「手指不动」这类物理一致性短板是否在下一版修复 [120s–240s]。对读者的启发：当「接近前沿」在不同基准上差距从 5 分到「远落后」不等，选型应回到自己实际任务的那一项基准，而不是看「媲美前沿」的宣传语。

## 参考来源

- 节目页：Matthew Berman（Forward Future），Open Source AI Just Got Scary Good，[https://www.youtube.com/watch?v=RsK_2eLVZH8](https://www.youtube.com/watch?v=RsK_2eLVZH8) ，发布于 2026-12-16，时长 13 分 03 秒。
- 主持人身份核实依据：据视频页面公开元数据与频道公开资料，讲者为 Matthew Berman 本人（Forward Future），单人视频、无嘉宾。
- 站内相关文章（同模型 DeepSeek V4.1 Flash 1214，Two Minute Papers 对两个内部基准与 RSI 监督问题的解读）：[https://inkeast.github.io/MessageDaily/posts/2026-12-19-two-minute-papers-deepseek-v41-flash-1214-rsi-benchmarks/](https://inkeast.github.io/MessageDaily/posts/2026-12-19-two-minute-papers-deepseek-v41-flash-1214-rsi-benchmarks/)
- 站内相关文章（同频道此前关于开放权重差距、Anthropic 暂停下一代训练至 1 月与 RSI 等待期的讨论；本期反复提到的「昨天的视频」本博未收录）：[https://inkeast.github.io/MessageDaily/posts/2026-12-08-matt-berman-open-weights-gap-anthropic-internal-rsi-safeguards/](https://inkeast.github.io/MessageDaily/posts/2026-12-08-matt-berman-open-weights-gap-anthropic-internal-rsi-safeguards/)
- 站内相关文章（同频道对上一版 DeepSeek V4.1 Flash 1017 的实测，即本期对比的「两个月前」版本）：[https://inkeast.github.io/MessageDaily/posts/2026-10-29-matt-berman-deepseek-v41-flash-crushed/](https://inkeast.github.io/MessageDaily/posts/2026-10-29-matt-berman-deepseek-v41-flash-crushed/)

文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| DeepSweep | SWE-sweep | DeepSeek V4.1-Flash-1214 模型卡中的基准名 SWE-sweep，据 Hugging Face 模型卡 |
| Ascend 950 DT | Ascend 950DT | 华为昇腾芯片名 Ascend 950DT，据 DeepSeek 更新日志 |
| OS World | OSWorld | 基准名 OSWorld，据模型卡 |
| Kimi K 3.1 | Kimi K3.1 | 模型名写法统一，据模型卡 |
| Terminal Bench | Terminal-Bench | 基准名写法统一，据模型卡（Terminal-Bench 4.1 / Terminal-Bench Science） |
| GPT 6.2 Sol | GPT-6.2 Sol | 模型名写法统一，据模型卡 |
| internal RSI infrabench | Internal-RSI-Infra-Bench | DeepSeek 更新日志中的内部基准名，据多家公开报道 |
| internal Ascend kernel bench | Internal-Ascend-Kernel-Bench | DeepSeek 内部基准（华为昇腾内核），据公开报道 |
| Ascend Kernel Bench | Ascend-Kernel-Bench | 同上 |
| Open Uncensored | 保留原文 | 保留原文；转写疑似发布去审查版的组织名，无法核实 |
| Relay at two cents | 保留原文 | 保留原文；转写疑似推理服务商名，无法核实 |
| Here are all the safe tensors | Here are all the safetensors | Hugging Face 模型仓库的权重文件格式名为 safetensors，据上下文 |
| create a pelican writing a. | 保留原文 | 保留原文；转写疑似「riding a bicycle」（鹈鹕骑自行车的经典代码生成测试），无法核实 |

## 转写原文（修正版）

[0s - 120s]

DeepSeek dropped a basically frontier open source model that is fast, efficient, cheap, and you can even run it locally. This is the newest version of DeepSeek V4.1 Flash, and today I'm going to show you demos. I'm going to go over the benchmarks, the pricing, how to run it, and then I'm even going to show you how to download the completely uncensored version. So here's the announcement post just from a few hours ago: DeepSeek V4.1 Flash 1214. That means December 14th. More autonomy, less effort. They addressed a bunch of the limitations of the previous version, and now it's able to run longer and more efficiently. It now rivals open source models several times its size and overall performance. And once I show you the benchmarks, you're going to see that it isn't quite Opus 5.5, but it is darn close. So the first thing I want to show you is computer control because this new version of DeepSeek is incredible at it. And this is Blender. Check this out. I mean, it looks photorealistic, but it is a Blender rendering. And when I play it, you can actually see how it was done step by step. So this is the new DeepSeek model controlling Blender step by step, building out this entire scene. So every single object, every single texture, all of it, the entire scene, put together in Blender by DeepSeek. And then, because that wasn't enough, they took that render and then put it in a poster board using Photoshop. So let's watch that. So it's controlling Photoshop now, no problem. Little kind of maybe 70 style poster, plopped the render right in there, beautiful. And it's really good at browser control as well as we're seeing here. Now it's a Chinese AI lab, a Chinese model, and that's why we're seeing Chinese websites and languages. But look how fast it is. They even did the pelican test. So here it is with just minimal prompting, just a few references, and it's able to create a pelican writing a.

【译】DeepSeek 发布了一个基本达到前沿水平的开源模型，它快速、高效、便宜，你甚至可以在本地运行。这是 DeepSeek V4.1 Flash 的最新版本，今天我要给大家做演示。我会讲基准测试、定价、如何运行，然后还会教大家如何下载完全无审查的版本。这是几小时前刚发布的公告帖：DeepSeek V4.1 Flash 1214，意思是 12 月 14 日。「更多自主，更少费力」。他们解决了上一版本的一系列局限，现在它能运行得更久、效率更高。它现在可以在整体性能上与体量数倍于自己的开源模型相匹敌。等我给大家看基准测试时，你们会看到它虽然还比不上 Opus 5.5，但已经非常接近了。我首先想展示的是电脑控制，因为 DeepSeek 的这个新版本在这方面表现惊人。这是 Blender。看这个。我是说，它看起来像照片一样真实，但这是 Blender 渲染出来的。当我播放时，你可以看到它是如何一步步完成的。也就是说，这是新的 DeepSeek 模型一步步控制 Blender，搭建出整个场景。每一个物体、每一个纹理，所有这些，整个场景，都是由 DeepSeek 在 Blender 里拼出来的。然后，因为这还不够，他们把那张渲染图拿到 Photoshop 里做成了一张海报板。我们来看一下。它现在在控制 Photoshop，毫无问题。有点像 70 年代风格的海报，把渲染图直接放进去，非常漂亮。正如我们在这里看到的，它也非常擅长浏览器控制。这是中国的 AI 实验室、中国的模型，所以我们看到的是中文网站和语言。但看看它有多快。他们甚至做了鹈鹕测试。这里只需极少的提示、几个参考，它就能画出一只在画一辆……的鹈鹕。

[120s - 240s]

Bicycle, and here it rendered a robot hand solving a Rubik's cube. Now it's definitely far from perfect. You can see the fingers of the robot hand aren't actually moving the Rubik's cube, but other than that, I think it looks quite good. Maybe we'll get that in the next version. All right, and here's the crazy part: DeepSeek doesn't seem to be mincing words. They are going straight for recursive self-improvement. And listen to this: so building towards recursive self-improvement, the new model strengthens key capabilities needed for its own training, including kernel development and framework design. To measure these capabilities, we built two internal benchmarks: Internal-RSI-Infra-Bench, which covers distributed parallelism and communication; RL infrastructure agent harness development, fault-tolerant storage, etc. And so, what that means is everything around the actual model development, making sure that this model can improve how well, how efficiently, how fast the models get both trained and served. And in the video just yesterday, I talked about how Anthropic has been using their own models to do exactly this for a while now. And so, while Anthropic says they're pausing training of their next-generation model until January, they are full speed ahead at making sure every other part of their infrastructure is as good as possible. And that's exactly what DeepSeek is doing now. But again, open source, open weights. This is the beauty: any other lab can take what DeepSeek has and do it themselves. It's not just Anthropic that gets to have these incredible advancements in their architecture. It's anybody now, any startup can just go download this model and start pushing towards optimization. Then they also have the Internal-Ascend-Kernel-Bench, specifically evaluating the ability to write complex kernels for Ascend 950DT accelerators. And if you haven't heard of that, don't worry, but keep it in mind. Remember that because we're going to come back to that later.

【译】……自行车。这里它还渲染了一只正在解魔方的机器手。当然，它还远远谈不上完美。你可以看到机器手的手指其实并没有真正在转动魔方，但除此之外，我觉得效果相当不错。也许下一版本就能做到。好，接下来是疯狂的部分：DeepSeek 似乎毫不遮掩。他们直奔递归自我改进而去。听听这个：「在迈向递归自我改进的过程中，新模型强化了其自身训练所需的关键能力，包括算子（kernel）开发和框架设计。为了衡量这些能力，我们构建了两个内部基准：Internal-RSI-Infra-Bench，涵盖分布式并行与通信、RL 基础设施的智能体 harness 开发、容错存储等。」这意味着，围绕实际模型开发的一切，确保这个模型能够改进模型训练和服务的质量、效率和速度。在昨天刚发的视频里，我讲过 Anthropic 一段时间以来一直在用他们自己的模型做这件事。所以，虽然 Anthropic 说他们会把下一代模型的训练暂停到一月，但他们正在全速确保基础设施的其他每个部分都尽可能做到最好。而这正是 DeepSeek 现在在做的事。但再说一次，开源、开放权重。这就是美妙之处：任何其他实验室都可以拿走 DeepSeek 的成果自己来做。不再只有 Anthropic 能在其架构中拥有这些惊人的进步。现在任何人都行，任何初创公司都可以直接下载这个模型，开始推进优化。他们还有 Internal-Ascend-Kernel-Bench，专门评估为 Ascend 950DT 加速器编写复杂算子的能力。如果你没听说过这个，不用担心，但要记住它。记住这一点，因为我们稍后会回到这个话题。

[240s - 360s]

In the video, and so here we go. We have DeepSeek V4 Pro right there at 28%. We have V4.1 Flash from two months ago at 41%, and then another big step up: DeepSeek V4.1 Flash as of today, 48.1%. Same thing with the Ascend-Kernel-Bench: a massive improvement from V4 Pro to V4.1 Flash, and then another 15% jump to the latest Flash model. And as I said, the best part: it's open source, open weights available right now on Hugging Face. And within a few hours of the DeepSeek model being dropped, we already have a completely uncensored version of it. This is one of the many benefits of open source. This is DeepSeek V4.1 Flash 1214 uncensored by Open Uncensored, and you can go download this right away. So you click in the Hugging Face, go to Files and Versions, and you can download it right here. Here are all the safetensors. So many different developers and researchers get to have their eyes on it, understand the model, harden the safety and security around the model, and then also optimize it like crazy. And one of the benefits of optimization is that you get it very inexpensively. This model is a fraction of the price of even Opus 5.5, which is already relatively inexpensive. And one of my favorite ways to use open source models is to plug it into Zapier, the sponsor of today's video, to make my workflows insanely cheap. So let me tell you why Zapier plus DeepSeek can be so powerful. First, Zapier is the best way to run automations with your AI agents because they have been building automations for like 15 plus years, and so they've built in.

【译】在视频里。好，我们开始。DeepSeek V4 Pro 在这里是 28%。两个月前的 V4.1 Flash 是 41%，然后又是一次大跨步：今天的 DeepSeek V4.1 Flash，48.1%。Ascend-Kernel-Bench 也是如此：从 V4 Pro 到 V4.1 Flash 大幅提升，然后到最新的 Flash 模型又跃升了 15%。正如我所说，最棒的是：它是开源、开放权重的，现在就能在 Hugging Face 上获取。而且 DeepSeek 模型发布才几小时，我们就已经有了它的完全无审查版本。这是开源的众多好处之一。这是 Open Uncensored（原文，转写疑似发布去审查版的组织）出品的 DeepSeek V4.1 Flash 1214 uncensored，你可以立刻去下载。在 Hugging Face 上点进去，进入 Files and Versions，就可以在这里下载。这里就是所有的 safetensors 文件。非常多的开发者和研究者得以亲眼审视它、理解这个模型、加固模型周围的安全防护，然后还疯狂地优化它。优化的好处之一就是价格变得非常便宜。这个模型的价格只是 Opus 5.5 的一小部分，而 Opus 5.5 本身已经相对便宜了。我最喜欢的开源模型用法之一，就是把它接入今天视频的赞助商 Zapier，让我的工作流便宜到不可思议。那么让我告诉你为什么 Zapier 加 DeepSeek 可以如此强大。首先，Zapier 是用 AI 智能体运行自动化的最佳方式，因为他们做自动化已经有 15 多年了，所以他们已经内建了

[360s - 480s]

Incredible infrastructure to do automations reliably. Then, when you take a model like DeepSeek, which is very good at tool calling and parallelism, and is very inexpensive, you put that into Zapier. You can just create some of the most incredible automations. They have over ten thousand different integrations, like Gmail and Sheets and Google Docs, Notion, Mailchimp, and you can take any number of those integrations and plug them together in super unique ways to automate large parts of your business or your life. Over three million companies already trust Zapier, including my company. And so, Zapier plus DeepSeek is just too powerful not to try. Go check them out. But before we get into pricing, let me show you the benchmarks. This is what you're getting with this new Flash model. So we have the latest version right here. We have the previous version right next to it, MiniMax M4, which is a fantastic model. Kimi K3.1 Pro, which is widely regarded as the best open source model, although maybe not anymore, and it's also much bigger. You cannot run Kimi K3.1 Pro locally unless you know you have a cluster at home, which most people don't. So on Terminal-Bench, we have a score of 61, coming right behind Kimi K3.1 Pro at 68. Now, what's interesting is it's pretty much in line with GPT-6.2 Sol, basically the same score, and only five points behind Claude Opus 5.5, which is still the absolute frontier of what Anthropic is offering publicly, at least. We have Terminal-Bench Science, really just dominating at 46%, although pretty far behind the Frontier Labs. We have OSWorld, which tests models' ability to control the computer and control the browser, coming in at 83.3%, beating GPT-6.2 Sol, which is kind of crazy because ChatGPT plus

【译】……令人难以置信的基础设施，可靠地运行自动化。然后，当你把像 DeepSeek 这样非常擅长工具调用和并行、而且非常便宜的模型放进 Zapier，你就能创造出一些最不可思议的自动化。他们有一万多种不同的集成，比如 Gmail、Sheets、Google Docs、Notion、Mailchimp，你可以把这些集成任意取用，以超级独特的方式拼接起来，把你业务或生活中的很大一部分自动化。超过三百万家公司已经信任 Zapier，包括我自己的公司。所以 Zapier 加 DeepSeek 实在强大得不容错过。去看看吧。不过在讲定价之前，先让我给大家看基准测试。这就是这个新 Flash 模型能给到你的。这里是最新的版本。旁边是上一个版本，MiniMax M4，它是一个很棒的模型。还有 Kimi K3.1 Pro，它被广泛认为是最好的开源模型，虽然现在也许不再是了，而且它也大得多。你无法在本地运行 Kimi K3.1 Pro，除非你家里有一台集群，而大多数人都没有。在 Terminal-Bench 上，我们拿到 61 分，紧随 Kimi K3.1 Pro 的 68 分之后。有意思的是，它与 GPT-6.2 Sol 基本持平，分数基本相同，只落后 Claude Opus 5.5 五分，而 Opus 5.5 至少仍是 Anthropic 公开提供的绝对前沿。Terminal-Bench Science 上，它以 46% 真的可以说是碾压，尽管离前沿实验室还有不小距离。OSWorld 测试的是模型控制电脑和浏览器的能力，它拿到 83.3%，击败了 GPT-6.2 Sol，这有点疯狂，因为 ChatGPT 加上

[480s - 600s]

The GPT models have always been the best at browser use and computer control, just behind Claude Opus 5.5, and then we have SWE-sweep right here. Now you can see this new version significantly reduced the speed it takes to complete the tasks in the SWE-sweep benchmark, and also increased the performance, increased the quality. Same thing with Terminal-Bench. The low version of the new model beats the max effort of the previous version while also being significantly faster. All right, let's take a look at some of the pricing because this is really where you start to see open source, open weights models shine, and it is a fraction of the price because all of the inference providers get to compete with each other. They get to take the model, find little optimizations, and continue to drive the pricing down, benefiting the end user. Okay, so here we have from DeepSeek 15 cents per million input, 60 cents per million output, and three tenths of a penny per million cached input tokens. Crazy prices, almost 200 tokens per second. That's from DeepSeek directly. We have Relay at two cents and 50 cents. We have Cloudflare 15 cents and 60 cents. Inference.net. We just have so many different companies that are competing to serve DeepSeek to you at the lowest price and fastest possible tokens per second. All right, and remember how I told you to pay attention to this right here. Ascend 950DT accelerators. That is a Chinese GPU, and so why is that important? Well, Gavin Baker talks about it a little bit. Notable that DeepSeek uses Huawei Ascend accelerators instead of American GPUs, aka NVIDIA, and is starting to pull away from the other Chinese labs who are more American GPU centric. Now, whatever you think about export controls, China is definitely developing their own chips. If

【译】……GPT 模型一直都是浏览器使用和电脑控制方面最强的，仅次于 Claude Opus 5.5，然后这里我们有 SWE-sweep。可以看到这个新版本显著缩短了完成 SWE-sweep 基准任务所需的时间，同时也提升了性能、提升了质量。Terminal-Bench 也是如此。新模型的低投入版本击败了上一版本的最大投入版本，同时还明显更快。好，我们来看一些定价，因为这正是开源、开放权重模型真正大放异彩的地方，而且价格只是零头，因为所有推理服务商都可以互相竞争。他们拿到模型，找到各种小优化，不断压低价格，最终受益的是终端用户。好，这里 DeepSeek 官方是每百万输入 15 美分，每百万输出 60 美分，每百万缓存输入 token 0.3 美分。疯狂的价格，接近每秒 200 个 token。这是 DeepSeek 直接提供的。Relay（原文，转写疑似推理服务商）是 2 美分和 50 美分。Cloudflare 是 15 美分和 60 美分。还有 Inference.net。我们有非常多的公司在竞争，以最低价格和尽可能最快的每秒 token 数为你提供 DeepSeek。好，还记得我让大家注意这里吗。Ascend 950DT 加速器。那是一款中国 GPU，那么这为什么重要呢？Gavin Baker 谈到过一点：「值得注意的是，DeepSeek 使用的是华为 Ascend 加速器而不是美国 GPU，也就是 NVIDIA，并且开始与其他更以美国 GPU 为中心的中国实验室拉开差距。」现在，无论你怎么看待出口管制，中国确实在开发自己的芯片。如果

[600s - 720s]

If the U.S. continues to adopt open source only from Chinese companies, we are going to become overly dependent on Chinese chips as well, and this is exactly what we're seeing now. The chips are getting better, and the models are built to be optimized for those chips, and also to optimize those chips. And so DeepSeek is showing the rest of the Chinese labs, hey, if you use Huawei chips, you can get similar performance at a fraction of the cost. This is a model, the DeepSeek Flash model, that is 20% of the parameter count of Kimi K3.1, which is mainly trained on NVIDIA GPUs. So I'm not stating my opinion here, but I want to read what Gavin Baker thinks about this, and this is what he says: "This means the China hawks in DC have likely done immeasurable damage to American national security and taken a guaranteed AI win versus China under the old GPU export policy to a potential loss. Meaning, and again, I'm not stating whether I agree or disagree, that if we would have just sent China more chips, older generation chips, then the labs would have developed their models using those chips, and they would be dependent on those chips instead of the models starting to build on their own Chinese-built chips. Okay, so where do you get this model? Well, you can get both the DeepSeek version and the uncensored version that I showed you, both from Hugging Face. You can download them right now. I'm going to drop links down below in the description for where you can get those models. Now it is still a large model in its unquantized form, so you're going to need a pretty beefy GPU to run it locally, but you can. So according to ChatGPT, you'll need 614 gigabytes of total VRAM, so it is a very large model, and RTX 5090 won't even be able to do it. The RTX 6000 Pro Blackwell won't be able to do it. Not even the DGX Spark.

【译】如果美国继续只采用来自中国公司的开源模型，我们也会变得过度依赖中国的芯片，而这正是我们现在看到的情况。芯片正变得越来越好，而模型的构建是为了针对这些芯片做优化，同时也去优化这些芯片。所以 DeepSeek 是在向其他中国实验室示范：嘿，如果你用华为芯片，就能以一小部分的成本获得相近的性能。这个模型，也就是 DeepSeek Flash 模型，参数量只有 Kimi K3.1 的 20%，而 Kimi K3.1 主要是在 NVIDIA GPU 上训练的。所以我在这里不是在陈述我自己的观点，而是想读一读 Gavin Baker 对此的看法，他是这么说的：「这意味着华盛顿的对华鹰派很可能对美国国家安全造成了无法估量的损害，把在旧的 GPU 出口政策下美国对华稳赢的 AI 局面变成了可能失败。」意思是——再强调一次，我不是在表明我同意还是不同意——如果我们当初就给中国更多的芯片、更老一代的芯片，那么这些实验室就会用那些芯片来开发他们的模型，并且会依赖那些芯片，而不是这些模型开始建立在他们自己中国产的芯片之上。好，那么你在哪里能拿到这个模型呢？DeepSeek 官方版本和我刚才展示的无审查版本，都可以从 Hugging Face 获取。你现在就可以下载。我会在下方简介里放出获取这些模型的链接。它在未量化形态下仍然是一个很大的模型，所以要在本地运行你需要一块相当强劲的 GPU，但是可以做到。据 ChatGPT 说，你总共需要 614 GB 的显存，所以它确实是一个非常大的模型，RTX 5090 甚至都跑不了。RTX 6000 Pro Blackwell 也跑不了。就连 DGX Spark 也不行。

[720s - 783s]

But again, because it's open source, open weights, the quantized versions are coming soon. I spoke too soon. The quantized versions are already here. And so, if all of this sounds very confusing, you really don't have to think about it all that much. Go download LM Studio. It's a really easy way to get local open source models working on your computer. It takes all the guesswork out of it, and it'll tell you exactly the right model for your machine. And quick disclosure: I'm a very small investor in them. These are all the inference providers that you can get this model from right now, and I guarantee more are coming soon. So, whoever your favorite inference provider is, they'll probably have this. So, if you've been hesitant to try out open source, or you think it's too difficult to download a model locally, you should really try to do it today. It's never been more important because you don't want to be fully dependent on the closed source labs. And I made an entire video yesterday about why this is so important and how far ahead Anthropic is right now. Go check that out right here.

【译】但再说一次，因为它是开源、开放权重的，量化版本很快就会到来。我说早了。量化版本已经出来了。所以，如果这一切听起来很让人困惑，你其实不用想太多。去下载 LM Studio 吧。这是让本地开源模型在你电脑上跑起来的一种非常简单的方式。它帮你省去了所有猜测，会准确告诉你哪款模型适合你的机器。顺便快速披露一下：我是他们的一个非常小的投资者。这些是目前所有能为你提供这个模型的推理服务商，我保证很快还会有更多。所以，无论你最喜欢的推理服务商是谁，他们很可能都会有这个模型。因此，如果你一直在犹豫要不要尝试开源，或者觉得在本地下载一个模型太难了，你真的应该今天就去试试。这一点从未如此重要，因为你不会想完全依赖于闭源实验室。我昨天还做了一整期视频，讲为什么这如此重要，以及 Anthropic 现在领先了多少。就在这里去看看吧。
