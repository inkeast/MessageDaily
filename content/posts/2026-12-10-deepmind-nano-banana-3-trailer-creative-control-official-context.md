---
title: "从生成到可编辑：Nano Banana 3 宣传片只谈掌控，官方称新增单对象编辑与图层拆分、定价不变"
date: 2026-12-10T12:48:18+08:00
draft: false
tags: ["灰色信源", "DeepMind", "Google", "图像生成", "模型发布", "多模态"]
categories: ["podcast-summary"]
summary: "Google DeepMind 频道 2026-12-08 上传的 90 秒宣传片《Nano Banana 3: Built for creative work》只有一段画外音：好工具意味着对作品的「完全掌控」，应带创作者从起点走到终点。本文先转述旁白，再梳理官方发布稿背景：官方博客称新增单对象隔离编辑、图层拆分、按色值上色与 SVG 输出，并正集成到 Adobe、Figma Weave 等平台；Google Cloud 博客称定价与上一代相同。写作者推断竞争点正从生成转向可编辑，全文均为官方口径，未做独立实测。"
---
## 先说结论

这条 90 秒的宣传片没有对谈、没有数据、没有出镜讲者，全片只有一段画外音：片中旁白称，合适的工具意味着对作品的「完全掌控」，好的创意工具应当带创作者从起点走到终点、扫清把想法带到现实世界的障碍 [0s–90s]。真正的看点不在旁白本身，而在它与官方发布稿的对照：片中点的两个卡点——「颜色不对」与「客户有新想法」[0s–90s]——在官方发布稿里能找到对应的能力：官方博客称新增了按十六进制色值重新上色、隔离编辑单个对象、图层拆分等，并改进了多轮编辑（这一对应是写作者推断）。写作者的推断是：图像模型的竞争点正从「生成得像不像」转向「能不能像设计工具一样被反复编辑」，而模型能力正通过集成进入 Adobe、Figma Weave、Unreal Engine 等既有工作流。Google Cloud 博客还称其定价与上一代相同（1K 分辨率每张 0.034 美元）。但读者应把这篇文章当作一份官方口径的梳理而非评测：文中所有产品信息均来自官方发布稿，本文未做独立实测，也没有第三方评测可供对照。

## 信源说明

- **视频性质（请先看这一条）**：这是一条 90 秒的产品宣传片，全片为画外音独白，无对谈、无数据、无出镜讲者，不是访谈或评测节目；片中没有出现产品名，也不含任何事实性声明。
- **正文分两层**：「宣传片旁白的转述」写作「片中旁白称/宣传片的说法」；「官方发布稿背景」写作「官方博客称/发布稿称」。文中关于产品能力、集成与定价的描述均来自官方发布稿，本文未做独立实测。
- 频道：YouTube 频道 Google DeepMind（官方）。
- 视频标题：Nano Banana 3: Built for creative work。
- 发布日期：2026-12-08T16:56:53Z（北京时间 2026-12-09 00:56）。
- 时长：90 秒。
- 转写：本地 Qwen3-ASR 对英文音轨的转写，附录附逐段中文翻译；共 1 段，覆盖 0–90 秒，全部读取；全片只有旁白，无说话人标签，未发现疑似识别错误；正文中的时间段均指视频秒数。
- 讲者：无出镜讲者、无嘉宾，旁白未署名，因此没有需要核实的讲者身份。
- 官方背景的出处：Google DeepMind 博客《Introducing Nano Banana 3》、Google Cloud 博客《Announcing Nano Banana 3》、DeepMind 模型页与 Google 博客《Bringing Nano Banana 3 to Google Flow》，均见文末参考来源；视频页只用于核对标题、上传时间与时长，本文未引用视频页简介。
- 标题与内容：相符——标题里的「为创意工作而造」对应旁白对「好的创意工具」的定义；但宣传片本身不提供任何可核对的信息，具体能力、集成与定价全部来自官方发布稿。
- 本文所有产品信息均为官方口径，本文未做独立核实。

## 九十秒旁白：好工具等于掌控，卡点在颜色与客户

这是一条没有对谈、没有数据、也没有出镜讲者的 90 秒宣传片，全片只有一段画外音。片中旁白先给出一个等式：「手头有合适的工具，意味着你能完全掌控自己的作品」（Having the right tool for the job means having ultimate control over your work）[0s–90s]。接着它承认创作流程因人而异——也许你喜欢即兴发挥，也许你习惯按计划来 [0s–90s]。

宣传片的说法是，麻烦都出在「按计划来」这条路上，它点了两个卡点：其一，「也许这算是个不错的开头，可颜色总不太是你想要的那种」（the color isn't quite what you had in mind）；其二，「也许镜头已经拍好了，客户却冒出一个新想法」（the client has a new idea），中间还插进一句「哦，等一下」（Oh, wait a minute）[0s–90s]。片中旁白称，一款好的创意工具应该带你从起点走到终点（from A to Z），「扫清把脑中的东西带到现实世界的障碍」，让你有能力把它做成它该有的样子并「让它出彩」（make it pop），然后「交付出去」（Then ship it）[0s–90s]。全片收在两句上：「一款好的创意工具，成就于你用它做出的东西」（A good creative tool is what you make of it），以及一句反问：「你会创造什么？」（What will you build?）[0s–90s]。

需要说明的是，旁白从头到尾没有出现产品名，没有任何功能描述，也没有可核对的事实性声明——它只给了一把尺子：能不能掌控、能不能走完全程、能不能交付。

## 官方发布稿里的背景：新增能力对准反复修改

片中没说的部分，要到官方发布稿里去找。Google DeepMind 官方博客《Introducing Nano Banana 3》（2026-12-08 发布）称，Nano Banana 3 是「迄今最好的图像模型」，其设计直接回应了过去一年用户反馈中最集中的四点：更细粒度的控制、透明背景、可靠的角色一致性、高质量的多轮编辑。

官方博客称，新增的能力包括：点选或用提示词隔离并编辑画面中的单个对象，其余部分保持不动；把一张平面图拆成背景、对象、文字等图层，并补全被遮挡的部分；用十六进制色值重新上色、按字体名改文字样式；把任意背景透明化；在 API 与 Google Flow 中输出 SVG，其中的文字可实时编辑、效果随场景变化。官方博客列出的改进项则有多轮一致性、主体一致性、文字渲染与本地化、画质与放大（原生 1K/2K，可放大到 4K/8K）、基于多张参考图的品牌与风格控制、基于 Gemini 模型现实世界知识（含网页搜索）的画面准确性，以及宽高比适配。

从这些信息可以推断（写作者推断，不是片中陈述）：旁白里的两个卡点正好落在其中两项能力上——「颜色不对」对应按十六进制色值重新上色，「客户有新想法」对应高质量的多轮编辑与单个对象的隔离编辑。宣传片没有点破这层对应，它只是把功能问题还原成创作者熟悉的日常场景；而「迄今最好」是官方的自评，本文没有见到支撑它的第三方评测。

## 集成、定价与出处：能力怎样进入既有工作流

官方博客称，Nano Banana 3 正陆续集成到 Adobe、Figma Weave、Comfy、Unreal Engine 等平台，并与 ZHA、Temi Coker 等创作者合作；所有生成或编辑的图像都带不可见的 SynthID 水印与 C2PA 内容凭证。官方博客列出的可用渠道分几层：Gemini 应用、Google 搜索、Gemini Notebook 面向所有人；Google Pics 及 Docs/Slides/Drive 面向 Google AI Pro/Ultra 订阅者；Google Flow 面向创作者；Google Antigravity、Gemini API 付费层与 Google AI Studio 面向开发者；企业版经 Gemini for business via API、Google Ads 等提供，可用性因产品而异。

Google Cloud 博客《Announcing Nano Banana 3》（2026-12-08）称，其定价与 Nano Banana 2.1 相同，1K 分辨率每张 0.034 美元；提供 Standard/Priority 按量付费与 Provisioned Throughput，以及 Batch、Off-peak、Context Caching 等选项；Interactions API 可把多轮编辑会话保留在服务端，结果直接存入 Cloud Storage。

DeepMind 模型页称，它「把图像编辑变成交互式的」——移动、标注并编辑画面任意部分，「兼具设计工具的精度与点击或一句提示的便捷」，页面列出的用途示例有建筑效果图、游戏美术、时装、透明底贴纸和可打印纸模。Google 博客《Bringing Nano Banana 3 to Google Flow》（2026-12-08）称，Flow 中支持最多 14 张参考图、原生透明背景 PNG 与图层拆分，并推出新的交互式图片编辑器（网页端，批量编辑最多 5 张）与八项新的 Flow Tools。

从这些信息可以推断（写作者推断）：其一，图像模型的竞争点正从「生成得像不像」转向「能不能像设计工具一样被反复编辑」，旁白里的「从起点走到终点」说的正是这件事；其二，模型能力越来越多地通过集成嵌入既有的创意工作流，而不是要求用户换一套软件；其三，「与上一代同价」只是官方口径，多轮编辑到底省下多少返工，本文没有数据。必须强调，本文关于产品能力、集成与定价的描述均来自官方发布稿，本文未做独立实测。

## 行业机制与启发

**链条一：图像模型的竞争点从「生成」转向「可编辑」**（推断）。信号：片中旁白把好工具定义为「完全掌控」与从起点到终点 [0s–90s]，官方博客称新增能力集中在隔离编辑单个对象、图层拆分、按色值上色。→ 直接原因：官方博客称这些对应过去一年用户反馈中最集中的几点。→ 获得：需要多轮返工的创作者与设计团队；受压：只比单张画质的模型。→ 二阶影响：评测重心可能从画质转向多轮编辑的稳定性。→ 观察指标：第三方评测是否加入多轮编辑与图层项目。→ 启发：拿自己流程里最常返工的那一步当测试用例。

**链条二：模型能力经由集成进入既有工作流**（推断）。信号：官方博客称正陆续集成到 Adobe、Figma Weave、Comfy、Unreal Engine。→ 直接原因：旁白称要「扫清把脑中的东西带到现实世界的障碍」[0s–90s]，集成是降低切换成本的做法。→ 获得：平台方留住用户，模型方拿到分发；受压：单点独立工具。→ 二阶影响：功能差异更难被感知，竞争转向一致性、延迟与价格。→ 观察指标：各平台集成是否如期上线、功能是否对等。→ 启发：先看自己在用的软件是否已集成，而不是只看榜单。

**链条三：「同价」把成本比较推向编辑环节的用量**（推断）。信号：Google Cloud 博客称定价与上一代相同（1K 每张 0.034 美元），并提供 Batch、Off-peak 等选项。→ 直接原因：官方未解释。→ 获得：高频编辑的用户，前提是多轮编辑确实省去返工。→ 二阶影响：成本从「生成张数」转向「会话轮次」。→ 观察指标：实际账单与第三方成本对比。→ 启发：算总成本时计入多轮编辑，不只看单价。

这三条对理解图像模型意味着：官方叙事的重心已不在「画得像」，而在「改得动」。本文只有官方口径、没有独立评测，以上都是待验证的假设。观察时看三件事：第三方多轮编辑评测、平台集成是否落地、实际账单的变化。

## 参考来源

**视频**

- Nano Banana 3: Built for creative work（YouTube 频道 Google DeepMind，2026-12-08T16:56:53Z 上传，北京时间 2026-12-09 00:56，时长 90 秒）——https://www.youtube.com/watch?v=Np09kWcQXzU
- 这是一条产品宣传片：全片为一段画外音独白，无对谈、无数据、无出镜讲者，片中未出现产品名与功能说明。视频页只用于核对标题、上传时间与时长；本文的产品背景信息取自下列官方发布稿，未引用视频页简介。

**官方发布稿（正文中「官方博客称/发布稿称」的出处）**

- Google DeepMind 博客《Introducing Nano Banana 3》（2026-12-08 发布，2026-12-09 更新；署名 Bea Alessio、Nicole Segaran，均为 Google DeepMind 产品经理）：模型定位、用户反馈四点、新增能力与改进项、平台集成、SynthID 与 C2PA、可用渠道——https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Google Cloud 博客《Announcing Nano Banana 3: Precision and control over every image, at enterprise scale》（2026-12-08；署名 Stanley Tack、Wendi Ding）：定价、付费选项与 Interactions API——https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3
- DeepMind 模型页 Nano Banana 3：「把图像编辑变成交互式的」与用途示例——https://deepmind.google/models/nano-banana/nano-banana-3/
- Google 博客《Bringing Nano Banana 3 to Google Flow》（2026-12-08）：Flow 中的参考图上限、透明背景 PNG、图层拆分、交互式编辑器与 Flow Tools——https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/

**站内相关文章**

- 站内此前对「Nano Banana 杀手」类竞品的盘点（Matt Wolfe 一周六个新模型，其中 Krea 3 的局部编辑被拿来与 Nano Banana 对比）——https://inkeast.github.io/MessageDaily/posts/2026-10-21-matt-wolfe-6-models-nano-banana-killer/

文中所有产品能力与定价信息均来自官方发布稿，本文未做独立实测。

## ASR 校正表

| 原文 | 校正 | 依据 |
|---|---|---|
| （无） | （无） | 本段为 90 秒宣传片旁白，未出现专有名词，未发现疑似识别错误 |

## 转写原文（修正版）

[0s - 90s]

Having the right tool for the job means having ultimate control over your work. Whatever your process might be, maybe you like to improvise. Maybe you stick to the plan, and maybe it's a good start. But the color isn't quite what you had in mind. Maybe you got the shot, but the client has a new idea. Oh, wait a minute. A good creative tool should get you from A to Z, and remove the barriers to getting the thing from your head out into the world, giving you the power to make whatever that thing is and make it pop. Then ship it. A good creative tool is what you make of it. What will you build?

【译】手头有合适的工具，意味着你能完全掌控自己的作品。不管你的流程是怎样的——也许你喜欢即兴发挥，也许你习惯按计划来。也许这算是个不错的开头，可颜色总不太是你想要的那种；也许镜头已经拍好了，客户却冒出一个新想法。哦，等一下。一款好的创意工具应该带你从起点走到终点，扫清把脑中的东西带到现实世界的障碍，让你有能力把它做成它该有的样子、让它足够出彩。然后交付出去。一款好的创意工具，成就于你用它做出的东西。你会创造什么？
