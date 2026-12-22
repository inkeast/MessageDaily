---
title: "GPT-6.3 Astra 官方演示：OpenAI 称编码代理学会「删代码」，持久模式用时间换细节"
date: 2026-12-22T19:54:44+08:00
draft: false
tags: ["灰色信源", "OpenAI", "GPT-6", "Coding", "模型发布", "开发者工具", "AI趋势"]
categories: ["podcast-summary"]
summary: "OpenAI 发布 GPT-6.3 Astra，开发者体验负责人 Romain Huet 在 8 分钟官方演示片中称：订阅用量提高到三倍，文档案例减少近 12% 的 HTML、构建耗时缩短 38%，并更主动删除无用代码；Codex 持久模式允许模型在已有可用结果后继续打磨，圣米歇尔山 3D 项目跑了近 48 小时；模型还原生理解音频与视频。全部数字均为 OpenAI 自述，无对谈、无独立实测。"
---

## 先说结论

这是一支 OpenAI 官方产品演示片：没有对谈、没有独立实测、没有第三方数据，下文所有能力与数字均为 OpenAI 与讲者 Romain Huet（OpenAI 开发者体验负责人）的自述。

片中传达的核心变化有三条：其一，OpenAI 称 GPT-6.3 Astra 在编码上从「多写」转向「敢删」——文档站案例减少近 12% 的 HTML、构建耗时减少 38%，讲者还称多处案例删掉了 10% 到 15% 的代码；其二，Codex 的持久模式把「尽快交付」变成可调参数，允许模型在已有可用结果后继续打磨，讲者自己的圣米歇尔山 3D 项目跑了近 48 小时；其三，模型原生理解音频与视频，不再依赖转写加逐帧抽检。

真正的矛盾在于：这些演示全部发生在 OpenAI 自家场景、自家产品里，没有基线、样本与复现方法；「用时间换质量」的代价——token 消耗、等待时长、结果可控性——片中一字未提。读者应关心的是方向而非数字：当模型可以在没人盯着的情况下连续工作数十小时，评估编码代理的标准正在从「一次能不能写对」转向「长时运行里能不能自己发现并修正问题」。

## 信源说明

- **频道与节目**：OpenAI 官方 YouTube 频道，视频《GPT-6.3 Astra for Developers》，链接 https://www.youtube.com/watch?v=rULRmRt6UT0 ，发布于 2026-12-19（UTC），时长 495 秒（约 8 分钟）。官方章节：0:00 Introduction｜1:09 Coding with GPT-6.3 Astra｜2:52 Persistent mode in Codex & 3D modeling｜5:01 Frontend design｜6:09 Native audio and video understanding。
- **讲者身份**：Romain Huet，OpenAI 开发者体验负责人（Head of Developer Experience）。核实依据为该视频的官方简介：「Romain Huet, Head of Developer Experience at OpenAI, walks you through what's new in GPT-6.3 Astra and how to use it in Codex and the OpenAI API」。片中提到的 Thomas、Dom 为 OpenAI 团队同事，片中只提到名字与各自的作品，其余身份未核实。
- **赞助披露**：本片无赞助口播，但整支视频是 OpenAI 的产品发布物料，讲者是 OpenAI 员工，所有能力与数字均为 OpenAI 自述，请按「厂商演示」口径理解。
- **标题与内容**：标题为 OpenAI 原标题，未经改动，与内容相符（面向开发者演示新模型在 Codex 与 API 中的新能力）。
- **转写方式与覆盖情况**：本地 ASR 转写，共 5 段（[0s–120s]、[120s–240s]、[240s–360s]、[360s–480s]、[480s–495s]），全部覆盖，无缺失或为空时段；末段仅 15 秒为收尾致谢。已应用的校正：GPT 6.3 Astra → GPT-6.3 Astra（官方写法）；were saying to your phone → were sending to your phone（语境核实）。另有「You can simplify it here on the right」「the ability to watch the telescope」两处疑似转写错误但无法确认，附录保留原文。
- **声明**：本文为转写整理与归纳，数字与说法归属节目（OpenAI）与讲者，本文未做独立核实。

## 编码：先学会删代码，再把 CI 变快（[0s–240s]）

这支发布视频本身就是第一个案例：讲者 Romain Huet 称，片中几乎全部画面出自同一个 Codex 线程，Astra 写了界面动画与逐帧转场的代码，并用 Blender 完成所有 3D 模型，起点只是一个简单的 prompt（制作过程写在同事 Dom 的文章里，片中不展开）。

回到编码本身，Huet 说这一版主要回应了用户对 6.2 Astra 的反馈：OpenAI 称 Plus、Pro、Business 方案的用量提高到原来的三倍，模型也更主动、更注意细节、「更像一个合作者」。第一个例子是让 Astra 把 OpenAI 开发者文档在手机上变快。片中称它检查了发往手机的 HTML，发现三个在手机上根本打不开的菜单；但到桌面端删掉后，侧边目录也随之消失，Astra 自己察觉了这一点，写了一个小脚本重新检查两种布局。Huet 给出的结果是：文档站 HTML 减少近 12%，同一线程里还削减了 CI 的部分开销且「没有减少任何一个测试」，新构建耗时减少 38%。

更值得注意的是讲者的观察：过去一年编码模型总是乐意写更多代码，却很少退一步重构已有代码；而他见过的多个 Astra 案例删掉了代码库的 10% 到 15%，多是不必要的测试或死代码，「唯一比加代码更好的事就是删代码」。他另称 Astra 写作更好、能用平实英语解释复杂话题，并且当他给出自己的解法时，模型更敢于反驳并提出更好的方案。这些都是 OpenAI 的自述与个人体验，片中没有给出基线或样本。

## 持久模式：把「尽快交付」换成「先打磨再交」（[120s–360s]）

Huet 说，平时让 Codex 构建东西，它会尽快把结果交回来；新的持久模式（persistent mode）则允许 Astra「慢慢来」——即便已经有了可用版本，也可以继续迭代和打磨，再交还给用户。片中称可以在界面右侧用一个小小的无穷符号开启，之前用过 /goal 命令的也会自动触发。这一设计的直接原因，是某些任务的产出质量高度依赖投入的时间：讲者以 3D 资产为例，称模型花 10 分钟和花 10 小时做出来的设计「差距巨大」。

他先放了团队同事 Thomas 的例子——用持久模式在 Blender 里复建伦敦水晶宫，并特意让观众看指挥家的手部细节。接着切换到自己的项目：法国地标圣米歇尔山（Mont Saint Michel），离他长大的地方不远。Huet 称 Astra 在 Codex 里用持久模式做了近 48 小时，最令他印象深刻的是模型自主做的「全面研究」——自己找到航拍照片、村庄地图、小店铺的照片，甚至潮汐日历与潮汐规律，并在场景中实时显示。他想要影片可交互，Astra 回来的想法让他很惊喜：随时点击即可「抓住」镜头并无缝进入 3D 场景，还能用望远镜放大潮汐小岛乃至远处的海岸警卫屋。他强调，开工前只给了几个模糊的想法，大量细节是模型自己补出来的。本站此前对 Wes Roth 实测 Astra 持久模式的报道（[链接](https://inkeast.github.io/MessageDaily/posts/2026-12-17-wes-roth-gpt-63-astra-3d-game-worlds-persistent-mode-agent-blitz/)）可与这一口径互为印证。

## 前端设计：五个原型里选方向，细节交给模型（[240s–360s]）

接下来是 Huet 对 Astra「品味」的展示。他称新模型品味更好、对细节的眼力更深，而且速度快得多。为发布博客做界面时，他想在定方向前多探索几种概念，于是让 Astra 做了五个原型：他觉得其中的 Spectrum 很酷，尤其是类似 chromatic console 的条纹动画，但最终更喜欢 Blueprint——随着页面滚动，整台主机逐渐拼合起来。他选了 Blueprint 继续迭代，提了几点修改 UI 的想法，而像电池「斜着滑入」这类小细节完全是 Astra 自己想出来的，他认为正是这些让设计「更让人愉悦」。片中称，文内的这台主机可以直接玩游戏；而搭建整站时，过去花在来回改细节上的时间也因此少了很多。

## 原生音视频理解：不再转写、不再逐帧（[360s–495s]）

最后一项是原生音视频理解。OpenAI 称 Astra 现在能原生理解音频与视频，上周的发布视频里就有一整支用 Astra 拍摄并剪辑的音乐 MV，「这在以前不可能做到」——讲者解释，以往的模型要先把音频转写成文字、再逐帧检查视频，这个过程会丢失大量信息，而 Astra 可以直接「看」和「听」。

现场演示很简单：他用 QuickTime 录下自己弹的几个吉他和弦，把文件拖进 Codex，得到一段叠加了乐谱的标注视频。Huet 称 Astra 不只是识别已有的音乐，而是真正理解上传文件里的语音与和弦，并认为这开辟了从语言学习、唱歌、体育教练到电影制作的一系列新应用，尽管他自己也承认这是个很简单的例子。接入方式上，片中称 Codex 的视频理解插件在所有支持的方案里预装，拖入视频提问即可；通过 API 使用则需启用 video 工具，之后由 Astra 自行决定看视频的哪些部分。片尾他把这些改进归功于用户反馈，并表示最期待看到持久模式下大家能做出什么。成本这条主线片中完全未展开，可参考本站对 The AI Daily Brief 首评的报道（[链接](https://inkeast.github.io/MessageDaily/posts/2026-12-19-ai-daily-brief-gpt-63-astra-first-look-cost-native-audio-video-persistent-mode/)）。

## 这期节目意味着什么

这支 8 分钟的片子没有公布新数据，却把 OpenAI 想让开发者记住的三件事说得很清楚：编码代理的卖点正在从「能写」转向「敢删、会改、能自己验证」；持久模式把计算时间变成一个用户可调的质量旋钮；音视频从「转写加抽帧」的拼接管线变成模型的原生输入。对行业而言，这意味着竞争焦点从单轮基准分数转向长时运行中的可靠性与成本——谁能让模型在数十小时的自主运行里少走偏、少烧钱，谁就拿到开发者的信任。这是本文从片中信号推出的判断，而非 OpenAI 的表述。

对读者来说，更稳妥的态度是把这片子当作功能清单而不是效果证明：12%、38%、三倍用量、48 小时全是厂商口径，没有基线与样本。接下来值得观察的指标包括：持久模式在第三方实测中的 token 消耗与返工率、视频理解 API 的计费方式与「模型自选片段」的可复现性、以及独立开发者能否复现「删 10% 到 15% 代码而不掉测试」。在这些数据出来之前，把它记作 OpenAI 对编码代理下一步方向的表态，比当成已验证的能力更准确。

## 行业机制与启发

**链条一：持久模式——把时间变成质量旋钮。** 变化/信号：Codex 新增持久模式，允许模型在已有可用结果后继续迭代，无穷符号或 /goal 命令触发 [120s–240s]。直接原因：讲者称 3D 资产等任务的产出质量高度依赖投入时间，「10 分钟和 10 小时差距巨大」[120s–240s]；圣米歇尔山项目跑了近 48 小时，自主完成航拍、地图、潮汐等研究 [240s–360s]。谁获得/失去什么：拿到三倍用量的 Plus、Pro、Business 重度用户获得质量上限 [0s–120s]；按 token 计费的 API 用户与轻量用户可能面对更高成本（推断，片中未提）。二阶影响：评估标准从单轮正确率转向长时自主运行中的返工率与成本，算力需求随之上升（推断）。未来观察指标：第三方实测中 48 小时级任务的实际 token 消耗、中断与走偏频率、/goal 自动触发后的账单变化。对读者的启发：把「时间预算」当作与 prompt 同级的一等参数来管理，给意图而非规格，让模型在长时运行里补细节。

**链条二：删代码与自我验证——代理的新卖点。** 变化/信号：文档站 HTML 减少近 12%、构建耗时减少 38%、未减少任何测试，多处案例删掉 10% 到 15% 代码 [120s–240s]；文档案例中 Astra 自己发现桌面端目录消失并写脚本复查两种布局 [0s–120s]。直接原因：OpenAI 称针对 6.2 Astra 的反馈改进了注意力细节与主动性 [0s–120s]；讲者观察过去一年编码模型「乐于写、懒于重构」[120s–240s]。谁获得/失去什么：维护老代码库的团队获得重构杠杆；靠代码行数衡量产出的管理方式失效（推断）。二阶影响：代码库膨胀放缓、CI 成本下降，但也可能引入误删风险（推断）。未来观察指标：第三方复现「删代码不掉测试」的比例、回归缺陷率。对读者的启发：评估代理时把「删了多少、测试是否完整」写进验收标准，而不是只看写出了多少。

**链条三：原生音视频理解——绕过转写管线。** 变化/信号：Astra 原生理解音频与视频，官方用它拍摄并剪辑了一整支 MV，现场用吉他录音生成叠加乐谱的标注视频 [360s–480s]。直接原因：讲者称以往「转写音频加逐帧检查」的管线会丢失大量信息，端到端多模态可以直接看和听 [360s–480s]。谁获得/失去什么：Codex 用户（视频理解插件在所有支持的方案预装）零门槛获得；API 用户需启用 video 工具并由模型自选观看片段 [360s–480s]；做转写或抽帧中间件的工具链面临被绕过（推断）。二阶影响：讲者列举语言学习、歌唱、体育教练、电影制作等新应用类别 [360s–480s]；内容审核与版权问题片中未讨论（推断）。未来观察指标：video 工具的计费方式、模型自选片段的可复现性、第三方对和弦与语音识别准确率的实测。对读者的启发：评估多模态模型时先问是否绕过转写管线，再问基准分数。

**链条四：官方自制发布视频——营销与证据合一。** 变化/信号：OpenAI 称发布视频几乎全部出自单个 Codex 线程，由 Astra 用 Blender 与自写代码完成 [0s–120s]。直接原因：模型在动态设计、3D 生成、视频编辑上的能力跃升，OpenAI 决定让模型「自己做自己的发布视频」[0s–120s]。谁获得/失去什么：OpenAI 获得一个自证式案例；观众失去独立参照——同一主体既是能力方又是证据方（推断）。二阶影响：厂商演示越来越多地由被演示的产品生成，第三方实测的重要性上升（推断）。未来观察指标： Dom 文章中披露的制作过程（返工次数、人工干预）与第三方复现情况。对读者的启发：看到「自己做的发布视频」时，先把它归为营销素材，再去找独立实测。

## 参考来源

- 节目页：OpenAI 官方 YouTube 频道，《GPT-6.3 Astra for Developers》，https://www.youtube.com/watch?v=rULRmRt6UT0 （发布于 2026-12-19 UTC，时长 495 秒；讲者身份依据该视频官方简介核实）
- 站内相关文章：
  - The AI Daily Brief 对 GPT-6.3 Astra 的首评（成本与原生音视频主线，本片未展开成本）：[https://inkeast.github.io/MessageDaily/posts/2026-12-19-ai-daily-brief-gpt-63-astra-first-look-cost-native-audio-video-persistent-mode/](https://inkeast.github.io/MessageDaily/posts/2026-12-19-ai-daily-brief-gpt-63-astra-first-look-cost-native-audio-video-persistent-mode/)
  - Wes Roth 实测 Astra 持久模式（与本片「用时间换细节」口径互为印证）：[https://inkeast.github.io/MessageDaily/posts/2026-12-17-wes-roth-gpt-63-astra-3d-game-worlds-persistent-mode-agent-blitz/](https://inkeast.github.io/MessageDaily/posts/2026-12-17-wes-roth-gpt-63-astra-3d-game-worlds-persistent-mode-agent-blitz/)
  - OpenAI 另一支官方演示片的本站报道（同类「官方自述」口径）：[https://inkeast.github.io/MessageDaily/posts/2026-12-19-openai-codex-physical-engineering-plugin-lantern-65-drone-demo/](https://inkeast.github.io/MessageDaily/posts/2026-12-19-openai-codex-physical-engineering-plugin-lantern-65-drone-demo/)

文中所有讲者口径均为片中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| GPT 6.3 Astra | GPT-6.3 Astra | OpenAI 模型 GPT-6.3 Astra 的官方写法，同片另有正确拼写 |
| HTML here that we were saying to your phone | HTML here that we were sending to your phone | 语境核实（未联网）：讲题是让开发者文档在手机上更快，指「发往手机的 HTML」；saying 不通，sending 为同音近音 ASR 误听 |
| You can simplify it here on the right with the little infinity icon | 保留原文 | 保留原文；疑点：simplify 疑为 spot/set/toggle 之类（开启持久模式），无法确认 |
| the ability to watch the telescope | 保留原文 | 保留原文；疑点：watch 疑为 walk to（走向望远镜再缩放），无法确认 |

## 转写原文（修正版）

[0s - 120s]

Okay, this is my favorite moment of this video when every prompt turns itself into the app that it actually builds. And then a few seconds later, you can see here as we're building a game on persistent mode, you have this one dot morphing itself into the moon magically. We built this launch video entirely with GPT-6.3 Astra. Our models have become really good at motion design, 3D generation, video editing, but this model is a real step change. So this time, we just decided to let 6.3 Astra create its own launch video, and all of this started with a simple prompt right here. And almost everything you saw in that video came out of a single Codex thread. Now Astra wrote all the code to animate the interface, transition every frame, and it used Blender for all of the 3D models. Now I'm not going to show you all of this process in detail, but you can read all about it in Dom's article here. What I'm going to show you is how you can use many of these net new capabilities into your own projects, whether it's persistent mode in Codex, audio and video understanding, and of course much better coding and a better eye for content and design. So let's dive right in. Let's talk about GPT-6.3 Astra for coding. We've really focused on addressing all the feedback on 6.2 Astra. Thank you so much for telling us where we needed to improve. First off, we've increased usage limits, so the new model comes with three x the usage in Plus, Pro, and Business plans. That's a lot more tokens for your most ambitious work. It also works more proactively. It has a better attention to detail, and overall, it just feels like a better collaborator. So let's take a look at an example here together. I asked Astra to make our developer documentation faster on mobile. It looked at all the HTML here that we were sending to your phone, and it found three entire menus that you could not even open. But then watch what happened on desktop here when we took them out. That table of content was gone. Luckily, Astra caught that, wrote a small script, and checked both layouts again.

【译】好，这是这条视频里我最喜欢的时刻：每一条 prompt 都自己变成它实际构建出来的那个应用。然后几秒钟之后，你可以在这里看到，当我们在 Persistent mode 下构建一个游戏时，这一个小点神奇地变形成为了月亮。我们这条发布视频完全是用 GPT-6.3 Astra 制作的。我们的模型已经非常擅长动效设计、3D 生成和视频剪辑，但这个模型是一次真正的跨越式提升。所以这一次，我们干脆决定让 6.3 Astra 自己制作它的发布视频，而这一切都始于这里的这一条简单 prompt。你在那条视频里看到的几乎所有内容都来自同一个 Codex 会话线程。Astra 编写了全部代码来给界面做动画、转场每一帧，并且用 Blender 制作所有的 3D 模型。我不会向你详细展示这整个过程，但你可以在 Dom 的这篇文章里读到全部内容。我要向你展示的是，你如何把其中许多全新的能力用到你自己的项目里——无论是 Codex 中的 Persistent mode、音频和视频理解，还是当然好得多的编码能力，以及对内容和设计更好的眼光。那我们直接开始吧。来聊聊用于编码的 GPT-6.3 Astra。我们真正专注于解决大家对 6.2 Astra 的所有反馈。非常感谢你们告诉我们哪里需要改进。首先，我们提高了用量限制，所以新模型在 Plus、Pro 和 Business 套餐中都附带三倍的用量。这为你最具雄心的工作带来了多得多 的 token。它工作起来也更主动。它对细节更加关注，总体上就是感觉像一个更好的协作者。那我们一起来看一个例子。我让 Astra 把我们的开发者文档在手机上变得更快。它查看了我们发送到你手机上的所有这些 HTML，结果发现有三个完整的菜单根本打不开。但然后看看当我们在桌面端把它们去掉时发生了什么。那个目录（table of content）不见了。幸运的是，Astra 发现了这一点，写了一个小脚本，再次检查了两种布局。

[120s - 240s]

We ended up shipping almost 12% less HTML, and in that same thread, Astra also cut some of the overhead in our CI without dropping a single test. And now our new builds take 38% less time. One thing I've noticed over the past year is that coding models are always happy to write more code, but they rarely take a step back to refactor what's already there. Well, GPT-6.3 Astra is a lot better at that too. In fact, I've seen many examples of Astra deleting 10 to 15% of the codebase, mostly unnecessary tests or dead code, because the only thing better than adding code is deleting code. Now, a couple of other things I've really liked about Astra: it's a much better writer; it can explain some very complex topics in plain English, and when I tell it how I'd solve a problem, it's also much more comfortable pushing back on me and suggesting a better approach. I'm really excited about persistent mode in GPT-6.3 Astra. Normally, when you ask Codex to build something, it will try to get it back to you as quickly as it can. But with the new persistent mode, you can give Astra permission to take its time, even when it's got something working. It can now keep iterating and polishing what it's built before handing it back to you. You can simplify it here on the right with the little infinity icon, but if you were using slash goal before, this will also trigger persistent mode automatically. Let me show you a couple examples. 3D design projects are actually a great fit for persistent mode. With 3D assets, the output largely depends on how much time the model takes. In fact, you'll notice a huge gap when the model takes 10 minutes to create a design versus when it takes 10 hours. You might have seen this one from Thomas on our team. He used GPT-6.3 Astra in persistent mode to recreate London's Crystal Palace in Blender. Now, just look at the conductor's hand. That level of detail is just incredible. Now, let me switch to one that I've been working on.

【译】我们最终少发送了将近 12% 的 HTML，而且在同一个线程里，Astra 还削减了我们 CI 中的一些开销，而没有砍掉任何一个测试。现在我们的新构建所需时间减少了 38%。过去一年里我注意到的一点是：编码模型总是乐于写更多代码，但它们很少退一步去重构已有的代码。而 GPT-6.3 Astra 在这方面也好得多。实际上，我见过很多 Astra 删掉 10% 到 15% 代码库的例子，大多是不必要的测试或死代码，因为唯一比添加代码更好的事情就是删除代码。还有几件我真的很喜欢 Astra 的地方：它是一个好得多的写作者；它能用平实的语言解释一些非常复杂的话题，而当我告诉它我会如何解决某个问题时，它也更敢于反驳我并建议更好的方法。我对 GPT-6.3 Astra 中的 persistent mode 感到非常兴奋。通常，当你让 Codex 构建某样东西时，它会尽可能快地把它交还给你。但有了新的 persistent mode，你可以允许 Astra 慢慢来，即使它已经做出了能用的东西。它现在可以在交还给你之前，持续迭代并打磨它所构建的东西。你可以在右边这里用那个小小的无限符号图标来启用它，而如果你之前用的是 slash goal（/goal），这也会自动触发 persistent mode。让我给你看几个例子。3D 设计项目其实非常适合 persistent mode。对于 3D 素材，产出在很大程度上取决于模型投入多少时间。事实上，你会发现模型花 10 分钟做一个设计和花 10 小时做一个设计之间有巨大的差距。你可能见过我们团队的 Thomas 做的这个。他用 GPT-6.3 Astra 在 persistent mode 下在 Blender 中重建了伦敦的水晶宫。来看看指挥家的手。这种细节水平简直不可思议。现在，让我切换到一个我自己一直在做的项目。

[240s - 360s]

This is Mont Saint Michel, a landmark in France, near where I grew up. For this one, I also used persistent mode in Codex, and Astra worked on it for almost 48 hours. What impressed me the most is the comprehensive research it did on its own. It found aerial photos, maps of the village, pictures of the little shops, even the tide calendar and behavior to display that in real time. I wanted to make the film interactive, and Astra came back with some very clever ideas. Watch this. I can click here to grab the camera at any point in the film with a perfect transition into the 3D scene. And here, the ability to watch the telescope. That's such a clever idea. You can zoom on the little tidal island there, even on this coastal guardhouse in the distance. Before starting the task, I had given Astra a few vague ideas, but the model came back with a lot of these details itself. I was really blown away. Let's take a look at font and design with GPT-6.3 Astra. It has better taste, deeper eye for detail, and it's a lot faster. Here is an example we made for the launch blog. I wanted to explore different concepts before committing to a direction, so I asked Astra to build five different prototypes to get a better feel for them. I thought Spectrum here was quite cool, especially this little stripes animation, like on the chromatic console. But I like Blueprint best. Watch how the whole console comes together as I scroll. It's pretty amazing. So this is the one I chose to iterate on. I suggested a couple more ideas to refine the UI, but Astra really came up with these tiny details on its own, and it's really what made the design so much more delightful. See, for instance, how the batteries slide in here at an angle that was entirely imagined by Astra. And that's what I mean when I talk about the model's taste. When you're building an entire site, that's a lot less time.

【译】这是 Mont Saint-Michel，法国的一处地标，离我长大的地方很近。这一个项目我也用了 Codex 中的 persistent mode，Astra 为它工作了将近 48 小时。最让我印象深刻的是它自己做的全面研究。它找到了航拍照片、村庄的地图、小店铺的照片，甚至还有潮汐日历和潮汐规律，以便实时展示这些。我想让这部影片可以交互，而 Astra 带回了一些非常巧妙的想法。看这个。我可以在影片的任意时刻点击这里来抓住镜头，并完美地过渡到 3D 场景中。还有这里，通过望远镜观看的能力。这真是个巧妙的主意。你可以放大那边的小潮汐岛，甚至放大远处这座海岸警卫小屋。在开始任务之前，我只给了 Astra 几个模糊的想法，但模型自己带回了大量这样的细节。我真的被震撼到了。来看看 GPT-6.3 Astra 在前端与设计方面的表现。它有更好的品味、对细节更深的洞察力，而且快得多。这是我们为发布博客做的一个例子。我想在确定方向之前探索不同的概念，所以我让 Astra 构建五个不同的原型，以便更好地感受它们。我觉得这里的 Spectrum 相当酷，尤其是这个小小的条纹动画，就像在彩色控制台上的那样。但我最喜欢 Blueprint。看看当我滚动时整个控制台是如何组合到一起的。非常惊艳。所以这就是我选择继续迭代的那一个。我又提了几个进一步优化 UI 的想法，但这些微小的细节真的是 Astra 自己想出来的，而正是它们让设计变得愉悦得多。比如，看看电池是如何以一个角度滑入这里的，这完全是由 Astra 想象出来的。这就是我谈论模型的品味时所指的东西。当你在构建一个完整的网站时，这就省下了大量时间——

[360s - 480s]

Spent going back and forth on the details, and you can now play any game. By the way, on the console, I just put together right here inside of the blog post. GPT-6.3 Astra can now natively understand audio and video. You may have already seen this in our launch video last week. We shot and edited an entire music video using Astra. This would not have been possible before. Previous models needed to transcribe audio files and inspect videos frame by frame to understand what was going on, but you lose a lot of information in doing that. GPT-6.3 Astra can now directly see and hear what's going on. So let me start a quick recording here on QuickTime. I'm going to bring that full screen, perfect, and I'm going to grab the guitar to play a few chords. That should be plenty. So let's pause the recording here and drop that into Codex. Astra is not just recognizing music that exists; it's really deeply understanding speech and chords in any file that you would upload. In Codex, the video understanding plugin comes pre-installed on all supported plans. You just drop in a video and ask a question. In the API, you have to enable the video tool, and then Astra will decide which parts of the video to watch. All right, let's take a look. And here is my annotated video with the music sheet overlaid on top. It's pretty awesome. I mean, it's a very simple example, but it creates a whole new range of applications, from language learning to singing or sports coaching to filmmaking and so much.

【译】——花在来回反复打磨细节上的时间，而且你现在可以玩任何游戏。顺便说一句，就在我刚刚于这篇博客文章内部搭建出来的这个控制台上。GPT-6.3 Astra 现在能够原生理解音频和视频。你可能已经在我们上周的发布视频中看到过这一点。我们用 Astra 拍摄并剪辑了一整支音乐视频（MV）。这在以前是不可能做到的。以前的模型需要先转录音频文件、再逐帧检查视频才能理解发生了什么，但这样做会丢失大量信息。GPT-6.3 Astra 现在可以直接看到并听到正在发生的事情。那我在 QuickTime 上开始一段快速录制。我把它调成全屏，很好，然后我拿起吉他弹几个和弦。这样应该就足够了。那我们在这里暂停录制，把它拖进 Codex。Astra 不只是在识别已有的音乐；它是真正深入地理解你上传的任何文件中的语音和和弦。在 Codex 中，视频理解插件在所有受支持的套餐中都是预装的。你只需拖入一段视频并提问。在 API 中，你需要启用 video 工具，然后 Astra 会自己决定观看视频的哪些部分。好，我们来看看。这就是我标注好的视频，上面叠加了乐谱。非常棒。我的意思是，这是一个非常简单的例子，但它开创了一整套全新的应用场景，从语言学习到唱歌，从运动教练到电影制作，还有很多很多。

[480s - 495s]

Much more. A lot of what I've shown you today started with your feedback, so thanks again. I'm really curious to see what you'll be able to accomplish with the new persistent mode. We can't wait to see what you'll create with Astra. Happy building!

【译】还有很多。我今天向你们展示的很多东西都源于你们的反馈，所以再次感谢。我非常好奇你们能用新的 persistent mode 做出什么成就。我们迫不及待想看到你们用 Astra 创造出什么。祝构建愉快！
