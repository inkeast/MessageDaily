---
title: "Matt Wolfe 冷门精选：会看脸的通话 AI、记得焦黑地面的世界模型，和用身体教机器人"
date: 2026-12-16T18:56:36+08:00
draft: false
tags: ["灰色信源", "Matt Wolfe", "AI趋势", "世界模型", "具身智能", "宇树", "开源模型"]
categories: ["podcast-summary"]
summary: "Matt Wolfe 本期盘点 11 件没进周五新闻的 AI 项目：Simulon Spaces 把一张图变成能站进去的 3D 布景，FLUX 3.1 把编辑压到约 4 秒；OpenMOSS 的 ZETA 看屏幕、按手柄，在没训练过的 GTA 6 里也能甩掉警察；Nuance Labs 的 Emma 用单一模型边看边听边回应；美团 LongCat-Video-Avatar 1.6 可下载、能撑过十分钟；ABot-World 与英伟达 A Mesh to Remember 让生成的世界记住操作痕迹；LightNav 只在代码生成的虚拟世界里学导航；宇树 Embodied Avatar V3.0 让你用身体示范。文章按「看屏幕—看脸—进世界练习—用身体教」的主线重组，官方数字与主持人口述分开标注，均未独立核实。"
---

## 先说结论

这一期不是 Matt Wolfe 每周五的新闻，而是他不定时做的「冷门好物」盘点——11 件没挤进周报的 AI 项目。按能力而不是按发布顺序排好，它们讲的是同一件事：生成模型正在从「输出一段好看的画面」变成「维持一个它能行动、能记住痕迹的世界」，而这些能力最后都汇到了机器人身上。

真正的矛盾不在某一件产品里，而在「开放」的两种含义之间：ZETA 只有代码没有权重、英伟达的 A Mesh to Remember 只有论文没有代码、宇树的 Embodied Avatar 没有价格也没有日期；而 LongCat 的 30GB 权重、LightNav 的开源导航模型、VisionPsy2 的 1GB 视觉模型虽然都能下载，硬件与许可证的门槛却各不相同。

主持人的保留值得照单记下：Emma 时序匹配 89% 对 35%、宇树 99.8% 的同步、ABot-World 的物理评分，全部出自厂商自测，他一句「这是他们自己的测试」就是全部的折扣理由。

读者真正该关心的是他结尾自己串起来的那条线：AI 靠看人握手柄学会了 GTA，机器人在编造出来的世界里学会了穿过城市，而遥操作让你用自己的身体向机器人示范——三条数据入口合在一起，他的判断是「会比人们预想的更快变得有用」。

## 信源说明

- **频道与节目**：YouTube 频道 Matt Wolfe，视频《Sneaky AI Breakthroughs Everybody Missed》，链接 https://www.youtube.com/watch?v=Bf2pAcn394M ，发布于 2026-12-09，时长 17 分 59 秒。
- **主持人与嘉宾**：Matt Wolfe 单人出镜，无嘉宾。他是频道主、AI 工具导航站 futuretools.io 的站长，每周五发布 AI 新闻视频并运营免费邮件通讯（身份依据频道官方简介与官网核实）。
- **节目性质**：非周五新闻的「冷门好物」盘点，主持人口述「这个视频是那些没进周五新闻的东西」；11 件项目按 Simulon Spaces、FLUX 3.1、ZETA、Nuance Labs Emma、LongCat-Video-Avatar 1.6、腾讯 HY3D 3.6、阿里 ABot-World、英伟达 A Mesh to Remember、Tether VisionPsy2、LightNav 0.5、宇树 Embodied Avatar V3.0 的顺序展开，其中「闪电回合」四件较短。
- **赞助披露**：视频简介无品牌赞助口播；片尾为自家网站与邮件通讯的推广，不涉及第三方赞助。
- **标题与内容是否相符**：官方标题意为「人人都漏掉的隐蔽 AI 突破」，与内容相符，11 件均在片中逐一展示并附官方链接；标题修改历史未核查。
- **转写方式与覆盖情况**：本地 Qwen3-ASR 对英文音轨转写，共 9 段，覆盖 0–1079 秒，无空段或明显受损段；文末附校正后的英文原文与中文逐段译文。
- **声明**：本文为转写整理与归纳，数字与说法均归属节目与主持人口述，未独立核实。

## 一张图换掉整个房间：Simulon Spaces 与「快在编辑上」的 FLUX 3.1（[0s–360s]）

Matt Wolfe 在开场就把这期节目的身份说清楚了：每周五他做大新闻，这期专收「没进周五视频的东西」（[0s–120s]）。预告片里四件事——用控制器玩《侠盗猎车手》的 AI、会盯着你的脸看的视频通话 AI、靠文字指路穿过商场的机器人、把穿熊套装的人按着打的机器人——正好是后面几条线的预演。但他选择从最轻的一件开始：一个人站在自家客厅里，手机屏幕却把他放到了一条雨中的街道上。

这件东西叫 Simulon。上个月它把一只猩猩放到他桌上——那款应用把 3D 角色放进真实房间的「反应式录制」，本站上月的冷门精选已经介绍过，见[上月那期](https://inkeast.github.io/MessageDaily/posts/2026-11-21-matt-wolfe-under-radar-nov-roundup/)。这次的新功能叫 Spaces，不再往房间里塞角色，而是把整个房间换掉：给它任意一张图，它把图变成一个 3D 布景，然后你站进去拍自己。目前只有 iPhone 版，第一段视频免费。

主持人放了一段创始人的演示：画面上半是成片，下半是房间里实际发生的事。创始人全程站在客厅里，但成片里他一脚踩进水坑，水真的溅起来；他对着片场的「机器人」说去把车启动，车一发动，尾灯的光打在他的手臂上。主持人的结论是：这些都不是打字输进去的，「他只是开口要求」。不过他紧接着重复了上月的提醒——这不是实时的：你拍完，素材上云，几分钟后拿回成片。他自己用一张图试了一次，屏幕先告诉他「28 分钟后准备好」；靠剪辑跳过等待之后，空间建好了，他可以举着手机在里面走动，画面「确实在实时串流」，只是还能看出系统在不停地找他的手臂和麦克风架。第一段免费，之后按点数计费；他上月的经验是点数消耗得很快，但如果你只拍短片、又没有好场地，「值得试一试」。他也承认这次只是快速演示，没给它应得的时间。

布景的起点只是一张图，而那张图是他用 FLUX 3.1 Image 做的——Black Forest Labs 的新模型，可以在其 Image Studio 里免费试用（[120s–240s]）。官方的主打卖点是快：主持人引用的对比是 FLUX 3.1 编辑约 4 秒，次快的 Nano Banana 2.1 约 15 到 16 秒，「大概三倍」。他在 Image Playground 里现场试：提示词「一条乡村风格的城市街道，路牌指向四面八方」，提交后数到五出图；点刷子把路牌上的「South Park」改成「South America」，四五秒后改好；再把「downtown」路牌的背景改成亮霓虹紫，约 4 秒。接着他输入「雨夜东京的小巷，远处霓虹映在湿漉漉的街面上」，想拿它当 Simulon 的布景——这是本期第一次把两件工具串成一条工作流。

有意思的是主持人对「快」的态度（[240s–360s]）。他说自己并不特别在意生成快：「10 秒和 4 秒对我的工作流没有太大区别」；如果另一个平台 10 秒能出质量更高的图，他宁愿多花那 6 秒。他真正在意的是刷子编辑的速度——生成可以慢，改图必须快。几个数字他顺口报了：API 每张 1.5 美分，质量模式翻倍到 3 美分；官方称 4K 图 15 秒内出。他的总结是「很好、而且非常非常快的图像模型」，但更打动他的是编辑而不是生成。

在 Simulon 那段里，创始人得开口让机器人去启动车。接下来这个 AI 不等人开口。

## 从看屏幕到看你的脸：OpenMOSS 的 ZETA 与 Nuance Labs 的 Emma（[240s–600s]）

ZETA 来自中国研究团队 OpenMOSS，是一个玩《侠盗猎车手》（Grand Theft Auto，下称 GTA）的 AI。它看的是和你一样的屏幕画面，然后在控制器上按键——演示视频左上角有按键显示（[240s–360s]）。主持人放的片段里，它已经挂了两颗星（被警察追捕的等级），到片段末尾它自己琢磨出怎么甩掉警察；另一段里它挂在直升机外侧，朝追它的那架直升机开枪。

结构上是两层（主持人称）：快的一层看屏幕选按键，每秒 5 次；慢的一层他们叫「大脑」，负责记住任务进度，是靠看大约 4000 小时的 GTA V 人类游玩录像学出来的。最让主持人觉得有意思的一点是：它只在 GTA V 上训练过，然后 GTA 6 发售，「他们很快发现」它也能玩——片段全部来自这款它从未练习过的新游戏（[360s–480s]）。限制同样明确：它跑不到普通游戏 PC 上，这套设置用了 8 张数据中心 GPU；模型目前不能下载，只有代码和游玩录像。主持人此时给了一个贯穿全片的判断：GTA 大约是游戏里最接近「乱糟糟的真实世界」的东西，一个靠看人玩学会的 AI，正是你会想让它去开机器人的那种 AI——「我们后面会讲到机器人」。

从「看屏幕」到「看你的脸」的过渡来自观众。上月视频下面有人留言「你也该讲讲 Nuance Labs 的 Emma AI」，于是他去试了（[360s–480s]）。Emma 是一个可以视频通话的 AI：免费、在浏览器里、不需要账号，打开摄像头就行；官方的说法是她在说话的同时「真的在看、在听」，像真人视频通话一样。主持人选了 Nora（另一个人格是 Emma）开始通话，对话本身就很有信息量：Nora 先打量他身后的设备，「你到底在那儿做什么？」他说是录 YouTube 视频，Nora 追问「是游戏频道，还是那种给我讲解的人？」他说自己讲 AI 新闻、新技术和那些「感觉很未来」的酷东西，Nora 回了一句「那你 basically 是在做我的工作，只不过多了把胡子」，接着反问他最近看到什么让他觉得「这太离谱了」——他说「我现在正在跟 Nuance Labs 的这个 Emma 说话」。她解释两个人格的区别：Emma 管食物，她管动物，「爱好不同」，两人「从没说过话」；主持人问为什么，Nora 说「我们只是实验室造出来的两个独立的东西，没有一个我们会碰面的休息室」。

主持人没有继续聊下去（「我们明白意思了」），但点出了为什么这条值得记（[480s–600s]）：市面上大多数 AI 虚拟人是一条链——一个模型听、一个写回复、一个做声音、一个驱动脸——而 Nuance 称他们的系统是一个模型同时做完全部，所以她才能在你还在说话时就做出反应。他引用的数据是：Nuance 自称她的时序与真人匹配 89%，而「下一个最好的系统」是 35%——对比对象在转写里是 Persona Plex（写法未核实）。他马上加了限定：「这是他们自己的测试，要打折扣」；但在他自己的体验里「感觉相当自然」。他还把它和上月介绍过的 Dessa——Block 旗下研究实验室的语音模型——放在一起：同一个思路，只是这次有了一张脸，「出奇地真实、有吸引力，比我预想的要多」。限制是：Emma 虽然上线了，但封闭——不能下载、不能在自己电脑上跑。

值得注意的是，Nora 那句「实验室造出来的两个独立的东西」本身也是对这类产品形态的说明：人格是分别训练、分别部署的，彼此之间并没有共享的记忆或交流——这是角色在对话里的自述，更像设计者写进去的设定，而不是经过核实的技术事实。

Emma 是活的，但拿不到。下一个是一张能下载的会说话的脸。

## 能下载的脸与能买到的模型：美团 LongCat-Video-Avatar 1.6 与腾讯 HY3D 3.6（[480s–720s]）

LongCat-Video-Avatar 1.6 来自美团——主持人特意把它介绍为「中国大型外卖公司」。给它一张照片和一段音频，它让照片里的人开口说话（[480s–600s]）。他放了两段：一段是带情绪的独白（「你也紧张，胃里有种感觉，像另一次心跳」），一段是「绝对不是 Marques Brownlee」的 iPhone 测评口吻——「iPhone 已经十多年没有 groundbreaking 的新功能了……但在 Pro 版 iPhone 上，你会发现他们做的最好的 iPhone」。主持人的第一反应是「对我来说还是有点恐怖谷」，但他认为这件东西真正的大事是长度。

「这类模型大多一分钟左右就开始漂移，这个能一直撑过十分钟」，而且会唱歌（[600s–720s]）。他把它和自己两个月前介绍过的 OmniHuman 2.0 放在一起：当时他说唇形同步对他来说还不太行；在美团自己做的盲测里，OmniHuman 仍排第一，LongCat 第二，但排在 HeyGen 和 Kling 前面。他补了一个关键区别：「那些都是付费产品，这个是开放的」；不过他自己的判断没变——「唇形同步还是差一点，感觉还是不对」，接着用一句自嘲收尾：片子里「她大概是在问我要不要这瓶啤酒，所以我只回了一个『别』」。

几条使用层面的提醒（主持人口述）：模型约 30GB，官方说明是跨两张 GPU 跑，大多数笔记本跑不动；页面写着演示仅供学术用途，商用前务必读许可证；文件「现在就能在 Hugging Face 上找到，所有文件都在」。换句话说，「开放」在这里指的是权重可下载，而不是随手可用——硬件门槛和许可证限制两条都得先过。

把 LongCat 和上一节的 Emma 放在一起看，会发现「开放」与「能用」并不是一回事：Emma 免费到不用注册，却不给你权重；LongCat 把全部文件放在 Hugging Face 上，却附带着 30GB 的体积、两张 GPU 的门槛和「仅限学术用途」的许可证。前者是产品，后者是研究资产——这也是为什么主持人一方面说盲测排名里它输给了 OmniHuman，另一方面仍把它单独拿出来讲：排名比的是效果，开放比的是谁能在上面继续做东西。

接下来是「闪电回合」，主持人一口气讲四件短的（后三件见下一节），第一件接着 LongCat 的逻辑——LongCat 把一张照片变成会说话的人，这一件把一张图变成 3D 模型：腾讯的 3D 生成器，以前叫 Hunyuan3D，现在改名 HY3D，本期讲的是 HY3D 3.6。主持人报的数字：模型最高 200 万个面，是旧默认值的 4 倍；导出文件可用于 3D 打印和游戏引擎。这是一项付费 API，约 1 美元一个模型，不开源；腾讯自己的定位是「角色和道具」，不是需要精确尺寸的零件。

主持人顺手把前三件工具接成一条流水线：Simulon 允许你导入自己的 3D 角色，所以 FLUX 出一张图、HY3D 出一个模型，你就有自己的「演员和布景」。这条流水线里每一环的开放程度都不同——FLUX 有免费试用的 Image Studio 和按张计费的 API，HY3D 只有付费 API，Simulon 是点数制的手机应用——但它们已经能彼此衔接。单件产品各自都不完整、接起来才是可用的生产链，这是本期反复出现的一个模式（这一句是本文的归纳，不是主持人的原话）。

但这只是生成一个物件。下一件生成一整个世界，而且你可以在里面走。

## 让世界记住你做过的事：ABot-World、英伟达「A Mesh to Remember」与手机里的 VisionPsy2（[600s–960s]）

ABot-World 来自阿里巴巴的地图团队（项目页署名 AMap，即高德），浏览器里就有演示：用键盘移动，还能用文字输入「发生的事」（[600s–840s]）。主持人放的片段里，有人输入一道火系法术，火就从地上窜出来；等骑手穿过之后，地面仍然留着刚才烧焦的痕迹。他说这正是这个项目在追的东西——「你刚才在世界里做的事，应该在那个世界里留下痕迹」。这条他没能亲测，因为需要中国手机号才能用。开放情况分两档：小模型开放，官方称在 RTX 5090（高端消费级 GPU）上约 20 帧每秒；大模型给视频加了声音，但需要数据中心级硬件。他还提醒物理评分的水分：页面上的分数是另一个 AI 打的，而且只对比了他们自家的两个世界模型，没有和其他任何人的世界模型比。

「操作留痕」听起来像个小细节，但它是生成世界能否被「使用」的分界线。上月的冷门精选里介绍过腾讯 Hy-Nomas 的做法——不靠游戏引擎、靠模型自身记忆保持世界一致；本期两家走的是另外两条路：ABot-World 让模型学会把动作后果写回世界状态，英伟达则干脆用粗糙 3D 网格当骨架、把一致性交给几何而不是交给记忆（后半句是本文的归纳）。

英伟达这个研究项目做的正是同一个问题——让生成的世界「待在原地」，名字叫 A Mesh to Remember（[720s–840s]）。做法是先给一个粗糙的、空白的 3D 场景模型，再把真实感视频「画」在上面，而且是实时画；外观被钉在 3D 表面上，所以你看到的一切都「粘得住」。主持人用抽屉解释：打开、关上、再打开，里面应该是同样的东西。演示里有一辆有轨电车进站、出站、过一阵又回来，还是同一辆；两个角色还能共享同一个环境，视频里多处能看到他们在同一环境里互相看见。这条目前只有论文没有代码，主持人说会盯着，也许以后能玩到。

M2R 的「两个角色共享同一环境」值得多看一眼：如果生成的世界能被多个角色同时「住」进去并且互相看见，它就不再是单机体验，而是可以承载多个智能体（或多个机器人策略）在同一空间里互动的训练场——这是从演示到训练基础设施之间最短的一步，但论文之外没有人验证过（本文的推断）。

「本期最快的一条」是 VisionPsy2，来自 Tether 的 AI 研究团队——主持人特意说「对，就是那家稳定币公司」（[840s–960s]）。它是一个很小的多模态模型：能看图、读文档、读图表、回答关于照片的问题，小到可以在手机上离线跑、不需要联网，免费下载，Hugging Face 和 GitHub 都有。主持人给的数字：在 Galaxy S26 Plus 上只占 1GB 多一点内存；官方自测里它与体积两倍以上的模型打平。压缩的办法是砍掉「不用我们这套字母」的语言，也就是非拉丁字母语言。他的建议是：面向手机的 App 开发者可以把它放进相机应用，甚至小型机器人里。

三条放在一起看，主题其实是「世界和模型的体积」：世界模型在往能留住状态的方向走，视觉模型则在往能塞进手机的方向走——一端大到需要数据中心，一端小到 1GB。而这就把他带到最后、也是他说自己最喜欢的话题——机器人，而且是两个方向。

## 生成的世界是机器人的练习场：LightNav 0.5 与宇树 Embodied Avatar V3.0（[840s–1079s]）

第一个方向是「自己去」。LightNav 0.5 来自 LightOrigins，是机器人身上「决定往哪走」的那部分，开源（[840s–960s]）。主持人放的片段里，一台机器人穿过城区，没有任何人在操控，也没有详细地图；它拿到的是手机导航那种逐转弯的文字指令，「就像你手机会给你的那种」，剩下的靠自己的摄像头算出来。室内同样成立：超市、车库、商场。他认为最酷的一点是：它从没在真实世界里训练过。公司搭了一套「把虚拟世界写成代码」的系统，让模型在 1 万多个这样的世界里训练，然后装进真实机器人——而且是一套模型通吃人形机器人、遥控车、船和无人机。两条保留：页面上最亮眼的提升是公司自家的基准；文章里也没说这需要什么硬件才能跑。

主持人在这里把他全年反复问的问题接上了：「我们一直在问这些生成的世界模型到底有什么用——比如 Genie，还有本期前面看到的东西。答案基本上是：它们是机器人去练习的地方。」这个回答把前面几条串了起来：ABot-World 和英伟达追求的「世界待在原地」，对观众是沉浸感，对机器人训练却是前提——一个每次回头看都不一样的世界，没法用来学会「从这里走到那里」（这一步是本文的推断）。从自己找路的机器人，到有人操控的机器人。

「没说需要什么硬件」这条保留对开源项目尤其关键：代码开放但算力不明，意味着你能读到它，却未必能复现它——这和 ZETA「只有代码和录像、没有权重」是同一类问题的两种形态。

第二个方向是「人带着它」。开场预告里那个把穿熊套装的人当沙袋打的人形机器人，真正出拳的是阳台上的人：这是宇树的 Embodied Avatar 第三代（[960s–1079s]）。人穿戴上动作传感器，机器人跟着复制全身动作——视频里有两者并排做踢腿、旋转、后空翻。帖子称 99.8% 同步、延迟 80 毫秒；有两种模式，运动模式和标准模式，「都很快」。但主持人的保留很具体：宇树没说「同步」是怎么度量的，公司以外也没有人测过。为什么要做这个？宇树给的两个最大理由是远程工作和收集数据：人每驾驶机器人一分钟，它就在记录这件事怎么做，而这就是自主版本之后学习用的数据。

结尾主持人自己把三条线串了起来：「今天：一个 AI 靠看人握手柄学会了 GTA；一台机器人在编造出来的世界里学会了穿过一座城市；而这个让你用自己的身体向机器人示范该做什么。你把这些拼到一起，我觉得它们会很快、比人们预想得更快地变得有用。」三者的数据来源其实各不相同：ZETA 学的是已经存在的 4000 小时游玩录像，LightNav 的训练世界是代码批量生成的，宇树这条则是边遥操作边采集——最后一种是把「示范」变成数据入口，也是唯一一条不依赖现成数据、而是靠使用本身产生数据的路径（这一判断是本文的归纳）。他没有给这件事加价格和时间表——宇树没公布价格和发布日期——只引了帖子最后一句：「请安全、友好地使用此功能。」「也许这话有它的意思。」

## 这期节目意味着什么

这期节目表面上是 11 件互不相关的小产品，按能力而不是按发布时间排好，看到的却是同一件事的不同侧面：生成模型正在从「输出一段好看的画面」变成「维持一个它可以行动的世界」。Simulon 的布景、ABot-World 的焦黑地面、英伟达钉在网格上的电车、LightNav 训练用的上万个代码世界，解决的都是同一个问题——世界要记住刚才发生了什么；而这件事一旦成立，世界就从作品变成了训练场。另一头是数据入口的扩展：ZETA 看屏幕、Emma 看你的脸、宇树的机器人跟着你的身体动，AI 学习的素材从人标注的数据集，变成了人的操作、表情和动作本身。

对读者来说，观察指标比产品清单更有用。一看「能不能下载、在什么硬件上跑、有没有外部测试」：本期真正放出权重的（LongCat、LightNav、VisionPsy2）和只放论文、只放录像、只放 API 的，会在接下来几个月里拉开差距。二看「数字是谁测的」：89% 对 35%、99.8% 同步、物理评分，全部出自厂商自测，主持人的「打折扣」应成为读这类页面的默认动作。三看「世界模型会不会被机器人团队当成训练基础设施买走」——那是主持人那句「机器人去练习的地方」从个人判断变成产业事实的信号。

## 行业机制与启发

1. **录完上云、几分钟后返回 → 绕开手机端实时算力的硬约束 → 用户得到「站进任何图里」的能力，代价是等待与点数 → 二阶影响：这类工具先以「短片、无场地」的创作者为入口，而不是直播或眼镜形态 → 观察指标：云端生成时间能否从主持人实测的 28 分钟压到分钟级、点数定价是否下探 → 启发：当实时做不到时，「异步 + 后期」是能先落地的产品形态**（依据 [0s–120s]、[120s]：「不是实时的……几分钟后拿回成片」「28 分钟后准备好」「首段免费之后扣点数」；二阶影响与指标为本文推断）。

2. **快策略每秒 5 次 + 慢「大脑」记任务、只靠看 4000 小时人类游玩录像学习 → 不依赖人工标注的控制数据 → 在没训练过的 GTA 6 上也能玩，说明学到的是「看屏幕做决策」而不是某款游戏的查表 → 二阶影响：如果这能迁移到机器人，数据瓶颈就从「采集」变成「录像」→ 观察指标：OpenMOSS 是否放出权重、是否有人把它接到非 GTA 的屏幕任务上 → 启发：「看人做」是比「标注人做」便宜几个数量级的数据入口**（依据 [240s–360s]、[360s–480s]：「只在 GTA V 上训练过……GTA 6 也能玩」「8 张数据中心 GPU」「不能下载模型，只有代码和录像」；迁移到机器人的判断是主持人的，数据瓶颈的推断是本文的）。

3. **听、写、说、动脸由一个模型端到端完成 → 省掉链式架构的串行延迟 → 她能在你还在说话时就反应，通话感「相当自然」（主持人实测） → 二阶影响：虚拟人的差异化从「像不像」转向「接得上接不上」，评测也随之转向时序而非画质 → 观察指标：89% 对 35% 这个自测数字会不会有第三方复现；Persona Plex 等对比系统是否公开 → 启发：交互类 AI 的核心指标是延迟与打断，不是单帧质量**（依据 [480s–600s]：「大多数 AI 虚拟人像一条链」「一个模型同时做完全部」「这是他们自己的测试，要打折扣」；二阶影响为本文推断）。

4. **操作留痕（ABot-World 的焦黑地面）与几何绑定（英伟达把视频钉在 3D 网格上） → 世界状态不再每次重新生成 → 生成的世界第一次能被「使用」而不只是「观看」 → 二阶影响：世界模型从内容产品变成训练基础设施——LightNav 在 1 万多个代码生成的世界里学导航、零真实数据，就是这个用途的直接证据 → 观察指标：ABot-World 大模型能否离开数据中心；M2R 是否放出代码；LightNav 的公司基准能否被外部复现 → 启发：判断一个世界模型的成熟度，看「回头一看东西变没变」，而不是看画面**（依据 [720s–840s]、[840s–960s]：「你刚在世界里做的事应该留下痕迹」「外观被钉在 3D 表面上」「从没在真实世界里训练过」「1 万多个世界」；「训练基础设施」的归纳是主持人在 [840s–960s] 给出的，二阶影响为本文推断）。

5. **遥操作复制全身动作 → 人每驾驶一分钟，机器人就记录一段「怎么做」 → 远程工作与数据收集成为宇树给的两个理由 → 二阶影响：示范本身变成数据入口，自主版本从遥操作记录里学；与 ZETA（看录像）、LightNav（合成世界）合成三种数据来源 → 观察指标：99.8% 同步与 80 毫秒延迟有没有外部测试，以及价格与发布日期 → 启发：「开放」要看三层——权重、硬件、评测——本期没有任何一件产品三层全开**（依据 [960s–1079s]：「宇树没说同步是怎么度量的」「公司以外也没有人测过」「没公布价格和发布日期」；三种数据来源的归纳为本文的，主持人的原话是「你把这些拼到一起……比人们预想更快地变得有用」）。

## 参考来源

- 节目视频：Matt Wolfe，Sneaky AI Breakthroughs Everybody Missed，https://www.youtube.com/watch?v=Bf2pAcn394M （发布 2026-12-09，时长 17:59）
- 主持人官网：https://futuretools.io
- 视频简介所附官方项目页（节目引用，本文未独立核实）：
  - FLUX 3.1（Black Forest Labs）：https://bfl.ai/blog/flux-3-1
  - MOSS-ZETA（OpenMOSS）：https://openmoss.ai/MOSS-ZETA/
  - Nuance Labs Emma：https://app.nuancelabs.ai/
  - LongCat-Video-Avatar 1.6（美团）：https://meigen-ai.github.io/LongCat-Video-Avatar-1.6-Page/
  - ABot-World（阿里高德/AMap 团队）：https://amap-cvlab.github.io/ABot-World/
  - A Mesh to Remember（NVIDIA Research）：https://research.nvidia.com/labs/sil/projects/m2r/
  - VisionPsy2（Tether AI 研究团队，Hugging Face 博客）：https://huggingface.co/blog/qvac/visionpsy2-blog
  - LightNav 0.5（LightOrigins）：https://www.lightorigins.com/en/blog/lightnav-0.5
- 站内相关文章：
  - 上月冷门精选（Simulon「反应式录制」与 Dessa 均出自该期）：https://inkeast.github.io/MessageDaily/posts/2026-11-21-matt-wolfe-under-radar-nov-roundup/
  - 两个月前介绍 OmniHuman 2.0 的那期：https://inkeast.github.io/MessageDaily/posts/2026-10-24-matt-wolfe-under-radar-ai/

文中所有数字与说法均为主持人在节目中的陈述或引自其展示的官方页面，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| This is Flux 3.1 Image | This is FLUX 3.1 Image | 视频简介所附官方链接 bfl.ai/blog/flux-3-1：模型名 FLUX 3.1（Black Forest Labs 官方大写写法） |
| So Flux 3.1 edits | So FLUX 3.1 edits | 同上（FLUX 3.1） |
| an image from Flux, | an image from FLUX, | 同上（FLUX） |
| This is Zeta from a Chinese research group called OpenMoss | This is ZETA from a Chinese research group called OpenMOSS | 视频简介所附项目页 openmoss.ai/MOSS-ZETA 与章节标题 ZETA Plays GTA：项目名 MOSS-ZETA、团队名 OpenMOSS |
| so Zeta watches a screen | so ZETA watches a screen | 同上（ZETA） |
| In Matewan's blind test | In Meituan's blind test | 语境：上句说该模型来自美团（Meituan），Matewan 为其误听 |
| OmniHuman two point oh | OmniHuman 2.0 | 字节跳动数字人模型官方写法 OmniHuman 2.0 |
| Marquez Brownlee | Marques Brownlee | 公众人物 Marques Brownlee（MKBHD）的公开拼写 |
| This is TenCents three D generator, which used to be called Hunyon three D, but now it's called High three D. Actually, this one is High three D three point six. | This is Tencent's 3D generator, which used to be called Hunyuan3D, but now it's called HY3D. Actually, this one is HY3D 3.6. | 视频简介所附腾讯官方新闻稿：Hunyuan3D 更名为 HY3D，本期为 HY3D 3.6；章节标题 Tencent Hy3D 3.6 |
| a model from High three D, | a model from HY3D, | 同上（HY3D） |
| TenCents says | Tencent says | 公司名 Tencent（腾讯） |
| A bot world is from the maps team | ABot-World is from the maps team | 视频简介所附项目页 amap-cvlab.github.io/ABot-World/：项目名 ABot-World（高德/AMap 团队） |
| This is Vision Sci two from the | This is VisionPsy2 from the | 视频简介所附 Hugging Face 博客与章节标题：VisionPsy2（Tether 旗下 AI 研究团队） |
| a company called Light Origins | a company called LightOrigins | 官方网址 lightorigins.com，公司名 LightOrigins |
| Longcat | LongCat | 视频简介所附项目页：美团 LongCat-Video-Avatar 1.6，品牌官方写法 LongCat |
| futurertools.io | futuretools.io | 视频简介所附链接：futuretools.io（主持人官网） |
| Same last. | Same lab. | 语境：紧接的下一句为「we're just two separate things the lab built」，Nora 在解释两个人格同出一个实验室；「Same lab. Different obsessions」语义成立，last 疑为同音误听（据上下文推断，未听音轨） |
| Luckily, do the magic of editing | Luckily, due to the magic of editing | 固定搭配 due to the magic of editing，转写 do 为同音误听 |
| It's called a mesh to remember. | It's called A Mesh to Remember. | 视频简介所附英伟达研究页 research.nvidia.com/labs/sil/projects/m2r/ 项目名为 A Mesh to Remember，按官方写法大写专有名 |
| This is Unitree's embodied avatar version three. | This is Unitree's Embodied Avatar V3.0. | 官方章节标题「Unitree Embodied Avatar V3.0 Guardian」；口述 version three 对应版本号 V3.0，按官方写法规范化 |
| Persona Plex | 保留原文 | 主持人提到的对比系统名，按转写保留，写法未核实 |
| Dessa | 保留原文 | 主持人提到的 AI 语音产品名，按转写保留 |

## 转写原文（修正版）

[0s - 120s]

I'm gonna show you some of the coolest AI and tech stuff I've come across recently. Like this guy standing in his living room while his phone puts him on a rainy city street. Every Friday I cover the big AI news. This video is the stuff that, well, didn't make those videos. We've got an AI that plays Grand Theft Auto with a controller, an AI you can video call that watches your face while you talk, a robot that finds its way through a mall from text directions, and a humanoid robot boxing a guy in a bear suit. So let's start with the living room. So this is Simulon. Last month it put a gorilla on my desk. This new feature Spaces replaces the whole room. You give it any image, it turns that into a 3D set, and then you film yourself standing inside of it. Right now it's on iPhone, and they let you do your first video for free. Here's the founder's video. The top half is the finished video. The bottom half is what is happening in the room itself. He's in his living room the whole time, but if you watch his feet, he steps into a puddle, and then it actually splashes. And here he asked the robot to go start the car, and when the car starts, the taillights light up his arm. He didn't type any of that. He just asked it. Now just like when I talked about this last month, it's not actually live. You film, it goes to the cloud, and a few minutes later you get back a finished video. So I actually tried it with my own image, and we can see it's building the space. Although on the screen a second ago it said we'll be ready in 28 minutes. This might take a while. Luckily, due to the magic of editing, you don't have to wait. Okay, so it looks like it's finally ready. Let's create here, and look at that. I can move around in this space. Move your phone slowly to find the surface. Oh, interesting. Okay, I actually want it to be this way so you can see me inside this world. Look at that. This is actually streaming in real time as well. You could kind of tell how it's still glitching and trying to find my arms and microphone stands. Now the first video is free, but after that it starts to cost credits. And well, if I learned anything from my last month's

【译】我要给你们展示一些我最近碰到的最酷的 AI 和科技玩意儿。比如这个家伙站在自家客厅里，手机却把他放到一条下雨的城市街道上。每周五我都会报道重大 AI 新闻，而这条视频里放的，就是那些没挤进周五视频的内容。我们看到一个用手柄玩 Grand Theft Auto 的 AI、一个可以视频通话、边聊边盯着你脸看的 AI、一个靠文字指路就能在商场里找到路的机器人，还有一台人形机器人和一个穿熊套装的人打拳。那就从客厅开始吧。这就是 Simulon。上个月它把一只大猩猩放到了我桌上，而这个新功能 Spaces 则是替换整个房间。你给它任意一张图片，它就把那张图变成一个 3D set（三维场景），然后你拍摄自己站在这个场景里的画面。目前它只在 iPhone 上可用，而且第一个视频是免费的。这是创始人的视频。上半部分是成品视频，下半部分是房间里实际发生的事。他全程都待在客厅里，但如果你看他的脚，他踏进了一个水坑，然后真的溅起了水花。还有这里，他让机器人去把车发动起来，车子一启动，尾灯的光就照亮了他的手臂。这些他一个字都没敲，只是开口要求而已。就像我上个月聊这个的时候说的，它其实不是实时的。你先拍下来，上传到云端，几分钟后拿回一段成品视频。于是我自己的图片实际试了一下，可以看到它正在构建这个空间。不过刚才屏幕上显示说需要 28 分钟才能准备好。这可能得等上一阵子。好在有剪辑的魔法，你们不用干等。好，看起来终于准备好了。我们在这里点创建，瞧瞧。我可以在这个空间里走动。慢慢移动手机来寻找表面。哦，有意思。好，我其实想让它朝这个方向，这样你们就能看见我身处这个世界之中。看那个。这也是在实时流式传输的。你多少能看出来它还在抖动、在努力识别我的手臂和麦克风支架。第一个视频是免费的，之后就要开始消耗 credits（点数/额度）了。嗯，如果说我上个月测试学到了什么的话……

[120s - 240s]

Test those credits do actually go pretty fast, but if you do make short videos and you don't have a good location, this might be worth trying out. I didn't really give it the time it deserves. I just wanted to do a quick demo, but I think you get the idea. It can be really, really cool to put yourself into a set like that. Now, in that last segment, the set started as just a single image. This is the tool that I made that image with. This is FLUX 3.1 Image, the new model from Black Forest Labs. Now you can actually try this one for free over in their Image Studio, and the main pitch on this one is that it is really, really fast. So FLUX 3.1 edits faster than any model, and we can see on this image here that it can edit in about four seconds. The next fastest is Nano Banana 2.1, and looking at this, that's like I don't know, 15, 16 seconds, so like three times as fast. So in their Image Playground, I'll give it a prompt like a rural city street with street signs pointing in all directions. I'll submit it, and we won't speed this up. Watch how fast this is. When I click Submit, we can see our timer here: one, two, three, four, five, and it's done. And this is the image that it created, ultra, ultra fast. And then when we're ready to edit it, we can click this little brush here, and let's say we want this to be instead of South Park, let's change the words to South America. And about four or five seconds later, our sign is edited to say South America. One more test. We'll change this downtown sign and say make the background of this sign a bright neon purple. We'll click Generate, and it changed our background on the downtown side in about four seconds. So I'm prompting it with a dark alley in a rainy Tokyo street with neon lights in the distance reflecting off the wet streets. I think this could be a cool background to test on Simulon, so let's see how it does, and let's also watch how fast it does it. Let's generate the image, and we can see the countdown.

【译】……那就是这些点数确实消耗得相当快，不过如果你只是做短视频，又没有好的取景地，这个或许值得一试。我其实没给它应得的时间，只想快速演示一下，但我想你们已经明白了。把自己放进那样的场景里，真的可以非常非常酷。在上一个环节里，那个场景最初只是一张图片。而这张图就是我用这个工具做的。这是 FLUX 3.1 Image，Black Forest Labs 推出的新模型。这一款你可以在他们的 Image Studio 里免费试用，它主打卖点就是真的非常非常快。FLUX 3.1 的编辑速度比任何模型都快，在这张图上可以看到它大约四秒就能完成编辑。第二快的是 Nano Banana 2.1，看这里大概是需要——我也说不好，15、16 秒吧，也就是说慢了差不多三倍。那么在他们的 Image Playground 里，我给它一个提示词，比如一条乡村城市街道，路牌指向四面八方。我提交上去，这段我们不加速。看看它有多快。我点提交的时候，看这里的计时器：一、二、三、四、五，搞定了。这就是它生成的图片，超级超级快。然后当我们准备编辑时，可以点这里的小画笔，比如说我们不要 South Park 了，把字改成 South America。大约四五秒之后，我们的路牌就被改成了 South America。再测一次。我们改一下这块 downtown 路牌，说"把这块路牌的背景改成亮眼的霓虹紫"。点生成，它大约四秒就改好了 downtown 路牌的背景。所以我现在给它的提示词是：一条黑暗的小巷，下雨的东京街头，远处的霓虹灯映照在湿漉漉的路面上。我觉得这可以当个很酷的背景拿去 Simulon 里测试，那我们看看它表现如何，也顺便看看它有多快。生成图片吧，可以看到倒计时。

[240s - 360s]

Okay, so it took just a few seconds. Here's our image. Cool. I think this will be cool to test inside of Simulon. Where? Back to the future. Now, personally, I don't really care that much about super fast generation. I mean, getting an image in 10 seconds versus 4 seconds doesn't make a huge difference to any of my workflows. What I really like about this is the brush and edit feature and how fast that is. When you generate an image, I'm okay with slower speeds. When I edit an image, I want to be able to move fast. Now, a couple quick notes on this one. It does cost a penny and a half per image using the API, and for quality mode, that cost doubles to three cents per image. They claim it can generate 4K images in under 15 seconds, and yeah, it seems like a really good but really really fast image model. Again, I'm more impressed with the editing than the actual generation because you know the difference between 10 seconds and 4 seconds when generating images isn't really that much. And if I could get a higher quality image from another platform in 10 seconds versus maybe not quite as good in 4 seconds, I'll probably spend the extra six seconds. So in that earlier Simulon clip, he had to ask the robot to go start the car. Well, this next AI, it doesn't wait to be asked. This is ZETA from a Chinese research group called OpenMOSS. It's an AI that plays Grand Theft Auto. It looks at the screen like the same scenes that you would see, and it presses buttons on the controller, as you can see up in the top left here. In this clip here, we can see it's actually got two stars, and by the end of this clip, he actually figures out how to lose the cops on his own. And here it is hanging out the side of a helicopter, shooting at the helicopter that's chasing it. Now, there's two parts to this. There's the fast part that looks at the screen and picks the buttons, and it can do that at five times a second. And then there's a slower part that they call the brain that keeps track of the mission, and it learned by watching about 4,000 hours of people playing GTA V. Now, what's really interesting about this is that it was only trained on GTA V, but then GTA 6 came out.

【译】好，只用了几秒钟。这就是我们的图片。酷。我觉得这个拿去 Simulon 里测试会很酷。什么？《回到未来》。说实话，我个人并不太在意生成速度是不是超快。10 秒出一张图还是 4 秒出一张图，对我的任何工作流来说都没多大差别。我真正喜欢的是它的 brush and edit（画笔编辑）功能，以及那个功能有多快。生成图片的时候，慢一点我可以接受；编辑图片的时候，我就想能快节奏地操作。关于这一款，再补充几点。通过 API 使用的话，每张图花一便士半，而 quality mode（质量模式）费用翻倍，每张图三美分。他们声称可以在 15 秒内生成 4K 图片。是的，它看起来是个非常出色但又非常非常快的图像模型。再说一次，比起生成本身，编辑功能更让我印象深刻，因为你知道，生成图像时 10 秒和 4 秒的差别其实没那么大。如果另一个平台 10 秒能出质量更高的图，而这边 4 秒出的图也许没那么好，我大概会愿意多花那六秒。在前面那段 Simulon 的片段里，他得开口让机器人去发动车子。而接下来这个 AI，可不用等你开口。这是 ZETA，来自一个叫 OpenMOSS 的中国研究团队。它是一个玩 Grand Theft Auto 的 AI。它像你一样看屏幕上的画面，然后按手柄上的按键，你们可以在这里左上角看到。在这段片段里，可以看到它实际上已经有两颗星了，而到片段结尾，它自己就琢磨出了怎么甩掉警察。这里它挂在直升机侧面，朝追它的那架直升机开火。这个东西有两部分：一个快速部分负责看画面、选按键，每秒能做五次；还有一个较慢的部分，他们称之为"大脑"，负责跟踪任务进度，它是通过观看大约 4,000 小时的人玩 GTA V 的录像学来的。这件事真正有趣的地方在于，它只用 GTA V 训练过，可后来 GTA 6 出来了……

[360s - 480s]

And then they figured out pretty quickly that they were able to play GTA 6 with this as well. These clips are from the new game, a game that it never actually practiced on. Now, this isn't going to run on your normal gaming PC. Their setup actually uses eight data center GPUs, and well, you can't download the model yet. You can only download the code and gameplay recordings at the moment. Now, GTA is about as close as a game gets to like the messy real world. An AI that learned by watching people play is the kind of AI you'd want actually driving a robot. And we're going to get to robots later in this video. Okay, so ZETA watches a screen and then reacts. This next one does that with your face, and it actually came from you guys. On last month's video, somebody commented, "You should talk about Emma AI too by Nuance Labs." So I decided to look into it. So Emma AI is an AI that you video call. It's actually free. It's in your browser, and you don't even need an account to use it. You just turn on your camera, and then they claim she's actually watching and listening while she talks like a person on a real video call. So let's go ahead and call her. We have two options, Emma and Nora. Let's go ahead and start the conversation. Hey, I'm Nora. Okay, first thing that's set up behind you is doing a lot. What are you actually doing there? I record YouTube videos. Oh, a YouTuber. What's the channel about? Like, is it gaming, or are you one of those guys who explains things to me? I like to explain what's going on in the world of AI, latest AI news, latest tech advancements, cool tech that I've come across that feels very futuristic, and just sort of nerd out about that kind of stuff. Okay, so you're basically doing my job, but with a beard. What's the thing you've come across lately that actually made you go, "Ah, that's wild"? I mean, right now I'm talking to this Emma thing from Nuance Labs. It seems pretty wild. Emma, you're talking to Nora. Emma's the food one, so if she starts going on about pasta, that's her whole thing. So what's the difference between Nora and Emma? Emma's into food. I'm into animals. Same lab.

【译】……然后他们很快就发现，这个 AI 也能玩 GTA 6。这些片段来自这款新游戏，一个它从来没实际练习过的游戏。不过这东西可跑不在你普通的游戏 PC 上。他们的设置实际上用了八张 data center GPUs（数据中心 GPU），而且目前模型还不能下载，现在只能下载代码和游戏录像。GTA 差不多是游戏里最接近混乱现实世界的了。一个通过看人玩游戏学会的 AI，正是你会想让它真正去操控机器人的那种 AI。这条视频后面我们会讲到机器人。好，ZETA 是看屏幕然后做出反应。接下来这个是用你的脸做同样的事，而且它其实来自你们。上个月的视频下面有人评论说："你也应该聊聊 Nuance Labs 的 Emma AI。"于是我决定去了解一下。Emma AI 是一个你可以视频通话的 AI。它是免费的，在浏览器里运行，甚至不需要注册账号。你只要打开摄像头，然后他们声称她在说话时真的在看着你、听着你，就像真实视频通话里的真人一样。那我们就打给她吧。这里有两个选项，Emma 和 Nora。我们开始对话吧。嘿，我是 Nora。好，你身后布置的那些东西信息量挺大的。你到底在那儿干什么？我录 YouTube 视频。哦，YouTuber 啊。频道是做什么的？是游戏类，还是你属于那种给我讲解各种东西的人？我喜欢讲 AI 领域的动态、最新的 AI 新闻、最新的科技进展、我遇到的很有未来感的酷科技，就是围绕这类东西当个极客。好，所以你基本上是在干我的活儿，只不过多了把胡子。最近你遇到什么让你觉得"哇，太离谱了"的东西了吗？嗯，我现在就在跟 Nuance Labs 的这个 Emma 东西对话。感觉挺离谱的。Emma，你现在是在跟 Nora 说话。Emma 是管美食的那个，所以如果她开始大谈意大利面，那就是她的全部主题。那 Nora 和 Emma 有什么区别？Emma 迷美食，我迷动物。同一个实验室……

[480s - 600s]

Different obsessions, and we've never actually talked, so that's all I know about her. Why haven't you talked? That seems weird. It seems like you should know each other. Honestly, it is a little weird. We're just two separate things the lab built, so there's no break room where we bump into each other. Okay, I'm gonna end the conversation because we we we get the idea. But that's fun. Like she's got some personality, so this one is interesting because most AI avatars are like a chain. You have one model that listens, one that writes the reply, one that does the voice, one that moves the face, and they're all sort of chained together. But Nuance says that theirs is one model doing all of this at once. That's how she's actually able to react while you're still talking. Now they say her timing matched a real person's 89% of the time against 35% for the next best system, which is this Persona Plex here. Now this is their own test, so you know take it with a grain of salt. But in my own testing, it felt fairly natural. So last month I said that Dessa was the most human sounding AI I'd heard so far. Yeah, how you doing, Renato? And this is kind of that same idea, but with a face, surprisingly realistic and engaging, a lot more than I thought it would be. Okay, so Emma is live, but it's still closed off. You can't actually like download her, run her on your computer or anything like that. This one is a talking face that you can download. It's LongCat Video Avatar 1.6 from Meituan, the big Chinese food delivery company. You give it one photo and an audio track, and it makes the person talk. But also nervous, and you've got this feeling in your stomach, almost like another heartbeat. And here's one from definitely not Marques Brownlee. iPhone has not had a groundbreaking new feature in over a decade now. Like that's what the other models are for. But in the Pro iPhone, you will find simply the best iPhone that they make. I mean, it's still a little uncanny to me. But what's a big deal about this one is how long it can actually go.

【译】……不同的执念，而且我们其实从来没说过话，所以我对她的了解也就这么多。为什么没聊过？感觉挺怪的。你们好像应该认识彼此才对。说实话，确实有点怪。我们只是实验室造出来的两个独立个体，所以没有什么能让咱们偶然碰面的茶水间。好，我要结束对话了，因、因、因为我们懂了。但挺有意思的，她是有性格的。这一个之所以有意思，是因为大多数 AI 数字人像是一条链：一个模型负责听，一个负责写回复，一个负责出声音，一个负责驱动面部，全都串在一起。但 Nuance 说他们的方案是一个模型同时完成所有这些。所以她才能在你话还没说完时就做出反应。他们说她的时机把握有 89% 与真人一致，而排名第二的系统——也就是这里的 Persona Plex——只有 35%。当然这是他们自己的测试，所以你们懂的，听听就好、别全信。但在我自己的测试里，感觉确实相当自然。上个月我说过 Dessa 是迄今为止我听过的最像真人的 AI。是啊，你好吗，Renato？而这个基本上是同一个思路，只不过多了张脸，出奇地真实、吸引人，远超我的预期。好，Emma 已经上线了，但仍然是封闭的。你还不能下载她、在你自己的电脑上运行她或做任何类似的事。而这一款是你可以下载的会说话的脸。它是 LongCat-Video-Avatar 1.6，来自中国大型外卖公司美团（Meituan）。你给它一张照片和一段音频，它就能让照片里的人开口说话。「但也有点紧张，你胃里有种感觉，几乎像另一次心跳。」这是来自"绝对不是 Marques Brownlee"的一段。iPhone 已经十多年没有出过突破性的新功能了，那种东西是留给其他机型的。但在 Pro 版 iPhone 上，你会发现它就是你所能买到的最好的 iPhone。是，在我看来还是有一点恐怖谷。但这款真正了不起的地方在于它能持续多久。

[600s - 720s]

Go for most of these drift after about a minute or so. This one can keep going all the way past ten minutes. This one can also sing. Now, two months ago, I showed you OmniHuman 2.0 and said lip sync wasn't quite working for me yet. In Meituan's blind test, OmniHuman still came first. LongCat actually came in second, but it did come in ahead of HeyGen and Kling. However, those are all paid products. This one is open, but I still think lip syncing is just not quite there yet. It still feels off to me. But I think she's asking me if I wanted this beer, so I just said, "Don't." Now, a couple other notes on this one: it is about thirty gigabytes, and their instructions run across two GPUs, so it's not going to run on like most laptops yet. And the page does say the demos are for academic use only, so you know, read the license before doing anything commercial with something like this. But you can find it available right now over on Hugging Face with all of the files available. All right, now I'm going to do a quick lightning round and share four quick ones. So LongCat turns one photo into a talking person. This one turns one image into a three D model. This is Tencent's 3D generator, which used to be called Hunyuan3D, but now it's called HY3D. Actually, this one is HY3D 3.6. Models come out with up to two million faces, four times the old default, and it exports files for three D printing and game engines. Now, this one is a paid API. It comes out to about a dollar a model, and it isn't open source. Tencent says it's for characters and props, not for parts that need like super exact measurements. And earlier we talked about Simulon, which lets you bring in your own three D characters. So an image from FLUX, a model from HY3D, and you've got your own like cast and set. But that's just generating one object. This next one generates a whole world, and you can steer through it. This is

【译】大多数这类模型在大约一分钟之后就会开始漂移。这一款可以一直持续到超过十分钟。这一款还会唱歌。两个月前，我给大家展示过 OmniHuman 2.0，当时说唇形同步（lip sync）对我来说还不够好。在美团的盲测（blind test）里，OmniHuman 仍然排第一，LongCat 实际上排第二，但确实排在 HeyGen 和 Kling 前面。不过，那些都是付费产品。这一款是开放的，但我依然觉得唇形同步就是还差点意思，我看着还是感觉不对劲。不过我想她是在问我要不要这杯啤酒，所以我只说了一个字："不要。"关于这一款再补充几点：它大约有三十 gigabytes（三十 GB），他们的说明是要在两张 GPU 上运行，所以目前在大多数笔记本上还跑不了。页面上确实写着这些演示仅供学术用途，所以你们懂的，拿这种东西做任何商用之前先读一下许可证。不过你现在就可以在 Hugging Face 上找到它，所有文件都开放下载。好，现在来个快速闪电环节，分享四个短平快的项目。LongCat 能把一张照片变成会说话的人。这一款能把一张图片变成 3D 模型。这是 Tencent 的 3D 生成器，以前叫 Hunyuan3D，现在叫 HY3D。实际上这个是 HY3D 3.6。生成的模型最多可达 two million faces（两百万个面），是旧默认值的四倍，而且能导出用于 3D 打印和游戏引擎的文件。这一款是付费 API，算下来大约 a dollar a model（一美元一个模型），而且不是开源的。Tencent 说它适用于角色和道具，不适用于需要超精确尺寸的零件。前面我们聊过 Simulon，它可以让你导入自己的 3D 角色。所以一张来自 FLUX 的图片、一个来自 HY3D 的模型，你就有了自己的演员阵容和场景。但那只是生成一个物体。接下来这个是生成一整个世界，而且你还能在里面穿行。这是……

[720s - 840s]

ABot-World is from the maps team over at Alibaba, and there is a demo in your browser. You move with your keyboard, and you can type in things that happen. Here, someone types a fire spell, and then fire bursts out. And when the rider goes through, the ground is actually still scorched from what they just did. That's what they're going after. Like what you just did in the world should leave a mark in that world. Now, I wasn't able to test this one myself because it does require a Chinese phone number to work. Now, the small version is open, and they say it runs about 20 frames a second on an RTX 5090, which is you know a high-end consumer GPU. Now, the bigger one, this one adds sound to the video, but it does require like data center level hardware. Also, the physics scores on this page were graded by another AI, but there's no comparison to anyone else's world model. Just their two world models. Nvidia also has a research project on that same problem, getting a generated world to stay put. It's called A Mesh to Remember. You give it a rough blank 3D model of a scene, and it paints realistic video on top live. The look is pinned to the 3D surface, so everything you see actually sticks. If you open a drawer and then you close that drawer, and then you reopen that drawer again, well, the same stuff should be in the drawer. Here we see a tram actually coming into a station, leaving the station, and then later on coming back to the station, and it's the same tram. And two characters could actually share the same environment. We can actually see in this video down here that these two characters are in the same environment, and at multiple points in the video, they actually see each other in this same environment. Now, this one is just a paper with no actual code yet, so something we'll keep an eye on. Maybe we'll get to play with it in the future. All right, one more super quick one here, and this one's going to be the quickest one in the video. This is VisionPsy2 from the

【译】……ABot-World，来自 Alibaba 的地图团队，浏览器里就有 demo。你用键盘移动，还可以输入要发生的事件。这里有人输入了一个火球术，然后火焰就喷涌而出。当骑手穿过之后，地面竟然还留有他们刚才那一下烧焦的痕迹。这就是他们追求的东西：你在世界里刚做的动作，应该在那个世界里留下痕迹。我本人没能测试这一款，因为它需要一个中国手机号才能用。小版本是开放的，他们说在 RTX 5090 上大约能跑 20 frames a second（每秒 20 帧），也就是你们知道的高端消费级 GPU。更大的那个版本会给视频加上声音，但确实需要数据中心级别的硬件。另外，这个页面上的物理评分是由另一个 AI 打的，而且没有和其他任何人 world model（世界模型）的比较，只比了他们自己的两个世界模型。NVIDIA 也有一个针对同一问题的研究项目：让生成出来的世界保持不变。它叫 A Mesh to Remember。你给它一个粗糙的、空白的 3D 场景模型，它会在上面实时绘制逼真的视频。画面被钉在 3D 表面上，所以你看到的一切都会真正留在那里。如果你打开一个抽屉，关上它，然后再一次打开它，那么抽屉里应该还是原来那些东西。这里我们看到一辆有轨电车驶入车站、离开车站，后来又回到这个车站，还是同一辆电车。两个角色还能共享同一个环境。在下面这段视频里可以看到，这两个角色处在同一个环境里，而且在视频里的多个时间点，他们真的能在同一个环境里看到彼此。这一款目前还只是一篇论文，没有实际代码，所以我们会持续关注，也许将来能玩上。好，再来一个超级短的，这会是整条视频里最短的一个。这是 VisionPsy2，来自……

[840s - 960s]

AI research team at Tether. Yes, that Tether, the stablecoin company. It's a tiny AI model that can look at images, it can read documents, it reads charts, it can answer questions about photos. However, this is small enough to run on your phone with no internet. So this one is actually free to download. You can find it on Hugging Face and GitHub. And if you're using a Galaxy S26 Plus, it uses a little over a gig of memory. And on their own tests, it ties a model more than twice its size. They managed to get it this small by actually dropping languages that don't use our alphabet. So if you're actually an app developer developing for mobile phones, this is a great little model to use inside of things like camera apps or even small robots. And let's finish with talking about robots. In fact, let's talk about two different robot topics. This first one is LightNav 0.5 from a company called LightOrigins. It's the part of the robot that decides where to go. And this one's actually open source. So here's a robot getting across town, and nobody's actually steering this. It has no detailed map. It got turn-by-turn text directions, like the kind your phone would give you, and it's working out the rest from its own cameras. And it works the same way indoors, like in this supermarket, the garage, or in this mall here. Now, the part that I think is pretty cool is that it's never trained in the real world. The company built a system that writes virtual worlds as code and trained it inside more than 10,000 of them. Then they put it into real robots, and it's one model across a humanoid, an RC car, a boat, and a drone. Now, the biggest wins on this page are actually the company's own benchmarks, and the post doesn't say anywhere what hardware this actually needs to run. But I mean, this is one of my favorite topics. We keep asking what these generated world models are for, from like Genie and some of the stuff we saw earlier in this video. Well, they're basically where robots go to practice. So from robots that figure out their own way to robots that actually have a person controlling it.

【译】……Tether 的 AI 研究团队。对，就是那个 Tether，那家稳定币公司。它是一个 tiny（极小）的 AI 模型，能看图片、读文档、读图表，还能回答关于照片的问题。而且它小到可以在没有网络的手机上运行。这一款实际上是免费下载的，你可以在 Hugging Face 和 GitHub 上找到。如果你用的是 Galaxy S26 Plus，它只占用 a gig of memory（一 GB 多一点）的内存。在他们自己的测试中，它和一个体积两倍以上的模型打成了平手。他们之所以能做到这么小，是把不使用我们这套字母表的语言直接去掉了。所以如果你是面向手机开发的 App 开发者，这是一个很棒的小模型，可以用在相机 App 甚至小型机器人里面。最后我们来聊聊机器人。实际上，我们来聊两个不同的机器人话题。第一个是 LightNav 0.5，来自一家叫 LightOrigins 的公司。它是机器人身上负责决定去哪儿的部分，而这一款其实是开源的。这里是一个机器人在穿越城镇，没有任何人在操控它。它没有详细的地图，拿到的是逐转弯的文字导航指令，就像你手机会给你的那种，剩下的全靠它自己的摄像头来摸索。它在室内也一样管用，比如这家超市、这个车库，还有这个商场。我觉得很酷的一点是，它从来没在现实世界里训练过。这家公司搭建了一套用代码编写虚拟世界的系统，在一万多个虚拟世界里训练了它。然后他们把它装进真实的机器人里，同一个模型通用于一台人形机器人、一辆遥控车、一艘船和一架无人机。这个页面上最亮眼的战绩其实是这家公司自己的基准测试，而且帖子里哪里都没说这东西运行需要什么硬件。不过，要我说，这是我最喜欢的话题之一。我们一直在问 Genie 这类生成的世界模型，还有前面视频里看到的那些东西，到底是干什么用的。答案基本上是：那就是机器人去练习的地方。从自己摸索路线的机器人，到由真人操控的机器人，都是如此。

[960s - 1079s]

What we just saw here is a humanoid robot boxing a guy in a bear suit, but the one who's actually throwing the punches was the guy up on the balcony. This is Unitree's Embodied Avatar V3.0. So a person wears motion sensors, and the robot copies their whole body as they move. Here they are, side by side, doing kicks and spins and backflips and all sorts of cool stuff. Now the post claims 99.8% in sync with an 80 millisecond delay. There's two different modes: motion mode and standard mode. They're both fast, but Unitree hasn't said how they measure in sync, and nobody outside of the company has been able to test this yet. So why build this? Well, Unitree says that remote work and collecting data are two of the biggest reasons. Every minute a person drives that robot, it's recording how to do that thing, and that's what the autonomous versions then learn from. So think about today: an AI learned GTA by watching people hold a controller. A robot learned to cross a city inside of made-up worlds, and this lets you show a robot what to do with your own body. You start putting those all together, and I think these start to get useful very, very fast, like faster than people expect. Now, no price or release date on this one yet, and Unitree's post ends with "Please use this function safely and in a friendly manner." So maybe that means. But that's what I got for you today. Which one of these would you try first? I'd love to know in the comments. And again, if you've seen something cool that nobody's talking about, and I haven't talked about it in one of my videos, make sure to drop that in the comments too. That's how Emma got into this video, so I definitely do read them. Also, I put out an AI news video every Friday, and I've got a free newsletter over at futuretools.io where you can keep up with all of the latest AI news, and I try to keep it as not overwhelming as possible. So check those out if you haven't already. But thanks again for nerding out, and hopefully I'll see you in the next one. Bye bye.

【译】……我们刚才看到的是一台人形机器人和一个穿熊套装的人打拳，但真正出拳的其实是阳台上那位老兄。这是宇树（Unitree）的具身化身 V3.0（Embodied Avatar V3.0）。人穿上动作传感器（motion sensors），机器人就随着他们的一举一动模仿整个身体。这里是他们并排的画面，做踢腿、旋转、后空翻和各种酷炫动作。帖子声称 99.8% 同步（in sync），延迟（delay）为 80 毫秒。它有两种模式：motion mode 和 standard mode。两种都很快，但宇树没有说明他们是怎么测量同步的，公司以外的人也都还没能测试过。那为什么要做这个？宇树说远程作业和数据采集是两个最大的原因。人每操控这台机器人一分钟，它就把怎么做这件事录下来，而那些自主版本之后正是从这些数据里学习的。所以回想今天：一个 AI 通过看人握手柄学会了 GTA；一个机器人凭空造出来的世界里学会了穿越一座城市；而这个让你用自己的身体向机器人示范该做什么。把这些东西组合到一起，我觉得它们会非常非常快地变得实用，比人们预期的更快。这一款目前还没有价格和发布日期，而宇树的帖子结尾写着："Please use this function safely and in a friendly manner."（请安全、友好地使用此功能。）所以也许这意味着什么吧。今天带给你们的就是这些。这些里面你会最先试哪一个？欢迎在评论区告诉我。另外，如果你看到了什么很酷、却没人在聊的东西，而且我在某条视频里也没聊过，也一定要发在评论区。Emma 就是这么进入这条视频的，所以评论区我是真的会看。还有，我每周五都会发一条 AI 新闻视频，另外在 futuretools.io 有一份免费的 newsletter，你可以在那里跟进所有最新的 AI 新闻，我尽量让它不那么让人应接不暇。如果还没看过，去看看吧。再次感谢你们和我一起当极客，希望下条视频再见。拜拜。
