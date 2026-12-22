---
title: "OpenAI 称 ChatGPT 插件目录已超两万：审核自动化之后，质量把关可能更多落在开发者自己身上"
date: 2026-12-22T13:23:22+08:00
draft: false
tags: ["灰色信源", "OpenAI", "ChatGPT", "Agent", "开发者工具", "MCP", "Coding"]
categories: ["podcast-summary"]
summary: "OpenAI 的 5 分半官方演示片介绍了 ChatGPT 插件开发者的三项更新：插件扩展新增 WebMCP 与摄像头、麦克风等设备权限；提交流程只需一个 zip，自动校验的问题可交给 Codex 修复，MCP 服务器每日自动扫描、工具更新免重传；新的分析面板展示激活漏斗、留存与工具使用，示例数据里每 100 个安装仅 29 个真正用上。全片为厂商自述，插件总数口播两万、简介两万五，两说并列。"
---

## 先说结论

OpenAI 这段 5 分半的演示片没有发布新模型，而是把 ChatGPT 插件平台的「审核」与「运营」两件事部分交还给开发者：提交前的自动校验和 Codex 代修替代了人工来回，MCP 服务器的每日自动扫描让工具更新不再需要重新上传，新的分析面板则把激活流失、留存和工具调用数据直接摆到开发者面前。真正的矛盾在于规模——讲者称目录已有超过 20,000 个插件（视频简介写 25,000），这个量级下逐次人工复审已不现实，平台于是用「机器预检 + 持续扫描 + 事后数据」替代「每次人工把关」。代价是质量责任前移：讲者自己的示例数据里，每 100 个安装只有 29 个成功用上，他给的建议是开发者用新账号亲自把引导流程走一遍。对开发者而言值得关心的不是某个按钮，而是这套流程把「通过审核」与「被用起来」拆成了两件事。需要提醒的是，全片为 OpenAI 单方演示，没有第三方数据或独立评测，下文所有数字与说法均归属讲者或视频简介。

## 信源说明

- 频道与节目：OpenAI 官方 YouTube 频道，视频《What's new for ChatGPT plugin developers》，链接 [https://www.youtube.com/watch?v=bu_S9DR5cjs](https://www.youtube.com/watch?v=bu_S9DR5cjs) ，发布 2026 年 12 月 18 日，时长 5 分 30 秒。
- 形式与讲者：产品演示片，无对谈、无嘉宾；讲者 Corey Ching（OpenAI），身份依据视频简介点名与频道归属（官方频道）核实。
- 赞助披露：片中无赞助口播；但整段视频是 OpenAI 对自家插件平台的介绍，所有功能描述与数字均为厂商口径，本站未做独立评测。
- 标题与内容：官方标题与内容相符，未被改动；官方章节共 11 段，从插件扩展演示、提交流程、自动扫描到分析面板。
- 口径差异：插件总数口播「超过 20,000 个」、视频简介「超过 25,000 个（含 ChatGPT 与 Codex）」，两说并列。
- 转写方式：本地 Qwen3-ASR 转写（无说话人标签），文末附校正后的完整转写与逐段中文翻译；3 段覆盖 0–330 秒全片，无受损或空白时段。
- 站内相关：同频道此前「Codex 配 Physical Engineering 插件从零设计无人机」的演示片本站已单独成文（[https://inkeast.github.io/MessageDaily/posts/2026-12-19-openai-codex-physical-engineering-plugin-lantern-65-drone-demo/](https://inkeast.github.io/MessageDaily/posts/2026-12-19-openai-codex-physical-engineering-plugin-lantern-65-drone-demo/) ），本文不重复其内容。
- 声明：本文为转写整理与归纳，数字与说法归属讲者或视频简介，未独立核实。

## 插件扩展的新能力：从 3D 零件深链接到摄像头与麦克风（[0s–89s]）

OpenAI 官方频道在 2026 年 12 月 18 日发布了一段 5 分 30 秒的产品演示片，由 OpenAI 的 Corey Ching 一个人对着屏幕讲完，主题是 ChatGPT 插件开发者的更新。开场第一个数字就有两个版本：讲者口播称 ChatGPT 目录「已有超过 20,000 个插件」，视频简介则写「开发者为 ChatGPT 和 Codex 构建了超过 25,000 个插件」[0s–19s]。两处口径不同——简介多了 Codex、数值也更高——本文并列呈现，不替任何一方取舍。

讲者说今天宣布两件事：插件分析（plugin analytics），以及更容易的发布与更新流程。但在讲这些之前，他先展示了自 DevDay 以来插件扩展（plugin extensions）新增的能力 [19s–89s]。演示用的是官方自建的示例插件 Bits and Bolts，它让用户在 ChatGPT 里直接操作 3D 模型。讲者在对话框里输入「我在为 Codex Micro 设计一个携带盒，在 Bits and Bolts 里找到组件和摇杆帽，并给我每个零件的链接」——这里的 Codex Micro 转写如此，疑为演示中的设备名——ChatGPT 返回的链接点开后直接在完整的 3D 查看器里打开对应零件，讲者顺带打趣，没拿到 Codex Micro 的人可以在这里先试试。

接着是 WebMCP 支持 [50s–89s]。讲者解释，此前 ChatGPT 加载插件时，调用的是他服务器上的 MCP 工具来查零件；有了 WebMCP，开发者可以直接从前端暴露工具，于是 ChatGPT 能直接操控 3D 模型的控件。再按麦克风按钮，就能对着插件说话，屏幕上的波形随声音起伏。讲者称这是新开放的能力，可以调用更多本机原生权限——摄像头、位置信息，本例中是音频。片中没有说明这些权限的审批流程与隐私边界，这是演示未覆盖的部分。

## 发布流程：一个 zip、自动校验，问题直接丢给 Codex（[89s–176s]）

插件做完，下一个问题是怎么把它送到用户手里。讲者演示的入口是 platform.openai.com/plugins，整个流程的起点只是一个 zip 文件，里面装着插件的元数据、开发者写好的 skills（技能），以及 MCP 服务器的配置；选择开发者身份、上传，就算进入了提交流程 [89s–120s]。

讲者故意漏掉了一个 skill 的 description——这段描述决定 ChatGPT 何时该调用该技能。上传后，系统自动检查元数据与 skills，把问题逐条列出并附上改进建议；讲者强调，这些问题可以直接复制进 Codex，让 Codex 帮你修 [120s–152s]。如果插件用了 MCP 服务器，还要验证域名并连接服务器，之后系统会自动发现并扫描你暴露的工具 [134s–152s]。最后一步是填写审核材料：几个「应该用」和「不该用」的示例、一段简短的视频演示，若插件需要登录还得提供测试账号；提交后会得到一个预计的回复时间，而一旦批准，什么时候上线由开发者自己决定 [152s–176s]。讲者没有说审核通常要多久，只说是「估计」。

## 每日自动扫描：改 MCP 服务器不再需要重新上传（[176s–216s]）

对已经发布过插件的开发者，讲者预先回答了一个问题：每次改 MCP 服务器都要走一遍完整流程吗？答案是不用 [176s–206s]。据讲者称，OpenAI 会每天自动扫描你托管的 MCP 服务器；新增或修改的工具只要通过检查就会自动上线，不需要上传新版本的插件。刚部署完不想等，也可以手动触发一次扫描。如果被标记了问题，页面会显示具体改了什么、当前线上是什么、哪些需要你处理。

但有一条边界：插件元数据或 skills 的变更仍然需要重新打包上传 [206s–216s]。换句话说，审核被拆成了两层——包内的静态内容人工审一次，服务器侧的动态内容靠每日自动扫描持续监控。

## 分析面板：每 100 个安装只有 29 个真正用起来（[216s–330s]）

插件上线之后，讲者引入了今天的主角：新的分析面板（plugin analytics）[216s–235s]。演示用的是示例插件 Ink Pollen（用于生成图片和短视频广告）的示例数据，首页能看到安装数、每周使用人数和首周留存。

讲者打开激活漏斗（activation funnel），选最近 90 天：每 100 个安装用户，约 50 个连接了账号，最终只有 29 个成功用上插件。讲者直言「这是相当显著的流失」，并给出自己的排查方法：用全新账号把 onboarding（新用户引导）走一遍——为什么要在这里登录、能不能简化、有没有人碰到认证错误 [235s–264s]。留存页则显示首次使用后 1 周、2 周、4 周的回访比例，改进插件后可以回来看数字是否变化 [264s–277s]。

最后一页是工具与技能使用：每个工具的调用次数、独立用户数、响应时长和错误率 [277s–330s]。讲者特意提醒要同时看调用量和独立用户数——生成一段视频时，ChatGPT 可能反复调用同一个工具检查是否完成，所以调用最多的工具未必是最多人在用的功能。这是全片最有迁移价值的细节：平台给出的原始计数，需要开发者自己判断它到底在度量什么。

## 这期节目意味着什么

对行业而言，这段演示片的意义不在于某个新按钮，而在于平台规模到了一定量级后审核方式的改变：当目录里的插件以万计，逐次人工复审既审不动也审不准，OpenAI 选择的是「提交前机器预检、上线后每日扫描、事后用数据暴露问题」的组合。应用商店与浏览器扩展平台也有类似的自动化审核（这是本文的推断，片中未提及），真正值得观察的是自动扫描的「通过检查」标准是否公开、被误判时开发者有没有申诉渠道——片中对此都没有说明。

对开发者和普通用户来说，更实际的是把「通过审核」和「被用起来」当成两件事来看。讲者自己的示例数据已经说明了这一点：100 个安装、50 个连接、29 个真正用上，审核通过只是入场券，激活和留存要靠开发者盯着数据自己改。后续可以看三个指标：OpenAI 是否公布审核时长与扫描标准、插件分析面板是否开放导出或更细的维度，以及目录里的插件总数口径是否统一。

## 行业机制与启发

**链条一：插件数量过万 → 人工逐次复审不可持续 → 审核拆成「机器预检 + 每日扫描 + 数据反馈」**

- 变化/信号：讲者称目录已有超过 20,000 个插件（视频简介写 25,000）[0s–19s]；同一片里宣布自动校验、每日扫描与分析面板 [114s–216s]。
- 直接原因：插件数量与更新频率上升后，每次变更都人工复审的成本与延迟都不可接受（推断，讲者未直接说明动机）。
- 谁获得/失去：开发者获得更快的迭代——工具更新无需重传 [176s–216s]；OpenAI 把一部分质量责任转给开发者；用户面对的则是「通过检查」标准不透明的自动流程。
- 二阶影响：审核标准从「人工判断」转向「规则检查 + 事后数据」，写给机器读的说明（skill description、用/不用示例）成为能否被正确调用的关键 [120s–152s]。
- 未来观察指标：OpenAI 是否公布自动检查项与扫描标准、审核时长「估计」的准确度、被标记问题的申诉机制。
- 对读者的启发：在平台生态里做产品，把「机器能读的说明」写好，和把功能做好同样重要。

**链条二：插件扩展开放设备权限（摄像头、位置、麦克风）→ 插件从「软件工具」变成「感知入口」**

- 变化/信号：讲者称新能力可调用更多本机原生权限 [50s–89s]，演示中麦克风输入驱动屏幕波形，ChatGPT 直接操控 3D 模型。
- 直接原因：WebMCP 让前端直接暴露工具，省掉自建后端，UI 与工具同源 [50s–89s]。
- 谁获得/失去：前端开发者获得更低门槛；用户获得更自然的多模态交互，但同时让渡了设备权限（推断）。
- 二阶影响：权限审批、隐私与数据留存成为插件平台的新争议点——片中完全未提 [50s–89s]。
- 未来观察指标：ChatGPT 插件权限模型的文档、权限提示的设计、是否出现权限滥用事件。
- 对读者的启发：评估一个插件平台是否成熟，不只看它能做什么，也看它对「不能做什么」的边界说明。

**链条三：分析面板暴露激活漏斗 → 质量责任前移给开发者**

- 变化/信号：示例数据每 100 个安装只有约 50 个连接账号、29 个成功使用 [235s–264s]。
- 直接原因：账号连接与引导流程是激活的主要卡点；讲者的建议是开发者用新账号亲自走一遍 [240s–264s]。
- 谁获得/失去：开发者获得此前不可见的流失数据，也因此失去了「没人用是平台曝光不够」的借口；用户受益于被改进的引导流程。
- 二阶影响：留存（1/2/4 周）成为迭代效果的衡量尺 [264s–277s]；工具调用量被轮询放大，需要用独立用户数校正 [277s–330s]。
- 未来观察指标：分析面板是否开放数据导出、是否出现针对引导流程的模板化最佳实践。
- 对读者的启发：看到任何「使用量」指标，先问它度量的是调用次数还是在用的人。

## 参考来源

- 节目页：OpenAI 官方频道《What's new for ChatGPT plugin developers》 [https://www.youtube.com/watch?v=bu_S9DR5cjs](https://www.youtube.com/watch?v=bu_S9DR5cjs) （发布 2026-12-18，时长 5 分 30 秒；讲者身份核实依据：该视频简介与官方频道归属）
- 站内相关：OpenAI Codex 配 Physical Engineering 插件从零设计无人机的演示片 [https://inkeast.github.io/MessageDaily/posts/2026-12-19-openai-codex-physical-engineering-plugin-lantern-65-drone-demo/](https://inkeast.github.io/MessageDaily/posts/2026-12-19-openai-codex-physical-engineering-plugin-lantern-65-drone-demo/)

文中所有讲者口径均为视频中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Web MCP | WebMCP | 视频章节「WebMCP and device permissions」 |
| Codex Micro | 保留原文 | 保留原文；上下文为演示用硬件/设备名，未能核实 |
| Ink Pollen | 保留原文 | 保留原文；示例插件名，无法核实 |
| over 20,000 plugins | 保留原文 | 保留原文；视频简介写 25,000，口播听作 20,000，未核实 |

## 转写原文（修正版）

[0s - 120s]

There are now over 20,000 plugins in the ChatGPT directory. Today, we're announcing plugin analytics and making it easier to publish and update your plugins. You can now see how many people are using your plugin, which features they're using, and how often they keep coming back to it. But first, let me show you a few things we've added to plugin extensions since DevDay. So this is Bits and Bolts, a sample plugin we built that lets you work with 3D models right inside ChatGPT. And if you didn't get a Codex Micro for yourself, well, you can try it out here in a plugin extension. So let's start in a prompt, and I'm going to type this in and say, I'm designing a carrying case for the Codex Micro, and find me the assembly and the joystick cap in Bits and Bolts, and give me a link to each part of it so I can inspect that. There you go. I can click this link, and it directly opens me into the Codex Micro in the full 3D model viewer. We've also added support for WebMCP. Earlier, when ChatGPT loaded the plugins, it called our MCP tool on my server to find these parts. With WebMCP, I can also expose tools directly from my front end. So in this case, I've given ChatGPT access to some of its same controls, and I can have it manipulate the 3D model. But if I hit the microphone button, I can talk to it directly. As you can see, my voice is resonating with the screen, and the waveforms are responding to it. This is a new feature that we've opened up to tap into more of the native permissions on your computer, from the camera to your location, or in this case, for audio. So let's say you've built a plugin like this, and you're ready to get it into the hands of your users. How do you actually publish it? Open up platform.openai.com/plugins. We've made a number of improvements to the submissions process, and I want to walk you through what that looks like. To get started, all you need is a zip file. So you can see this one here, and this contains your plugin's metadata, any skills you've written, and the configuration of your MCP server. I'll go ahead and select my developer identity and upload my plugin. Now I've intentionally left something out here. You can see that I'm missing

【译】ChatGPT 目录里现在已经有超过 20,000 个插件。今天，我们要发布插件分析功能，并让插件的发布和更新变得更加容易。你现在可以看到有多少人在使用你的插件、他们在使用哪些功能，以及他们多久会回头再来使用它。不过首先，让我给大家展示一下自 DevDay 以来我们为插件扩展新增的一些东西。这是 Bits and Bolts，我们做的一个示例插件，可以让你直接在 ChatGPT 里处理 3D 模型。如果你还没给自己弄一台 Codex Micro，那你可以在这里通过插件扩展先体验一下。我们先从一个提示开始，我要输入这样的内容：我正在为 Codex Micro 设计一个携带盒，帮我在 Bits and Bolts 里找到装配组件和摇杆帽，并给我每个零件的链接，好让我检查一下。好了。我可以点击这个链接，它会直接在完整的 3D 模型查看器中把我带到 Codex Micro 面前。我们还新增了对 WebMCP 的支持。之前，ChatGPT 加载插件时，会调用我服务器上的 MCP 工具来查找这些零件。有了 WebMCP，我还可以直接从前端暴露工具。在这个例子里，我让 ChatGPT 可以使用其中一部分相同的控件，这样我就能让它操作 3D 模型。而如果我按下麦克风按钮，我就可以直接跟它对话。可以看到，我的声音正在和屏幕产生共鸣，波形会随声音做出反应。这是我们新开放的一项功能，可以调用你电脑上更多的原生权限，从摄像头到位置信息，或者像这里一样，调用音频。那么假设你已经做出了这样一个插件，准备把它交到用户手中，你要怎么把它发布出去呢？打开 platform.openai.com/plugins。我们对提交流程做了一系列改进，我想带大家看看它现在是什么样子。开始时，你只需要一个 zip 文件。大家可以看到这里的这个文件，它包含了你插件的元数据、你编写的所有 skills，以及 MCP server 的配置。我接下来选择我的开发者身份并上传我的插件。这里我故意漏掉了一样东西。可以看到，我缺少

[120s - 240s]

A description for one of my skills. That description helps ChatGPT understand when to use it. So let's go ahead and fix it. As a part of the submissions process, we automatically check your plugin's metadata and skills and surface any issues we find. You can see what needs to be fixed before you submit, along with recommendations for improving your plugin. You can even copy those issues directly into Codex and have it help you resolve them. So if your plugin uses an MCP server, you'll verify your domain and connect your server. From there, we automatically discover and scan the tools you expose. Okay, at this point, I've uploaded my plugin and all I need to do is enter my review details. This includes a few examples of where your plugin should be used, when it shouldn't be used, and a short video walkthrough, a test account if your plugin requires authentication, and once you submit it, you'll get an estimate of when you can expect to hear back from us. And once your plugin's approved, you decide when to publish it. Now, one thing you might be wondering is, do I have to go through this entire process every time I make a change to my MCP server? And the answer is no. We automatically scan your hosted MCP server every day. So if you add a new tool or update an existing one, we'll pick up those changes and make them available automatically once they pass our checks. You don't need to upload a new version of your plugin. And if you just deployed something and you don't want to wait, you can trigger another scan right here. If we flag an issue, you can see exactly what's changed, what's currently live, and what needs your attention. So changes to your plugin's metadata or skills will still require a new zip. Okay, so your plugin's live. How many people are installing it? Which of these tools are they using? And how many people are coming back? We're introducing a new analytics dashboard that gives you visibility into all of this. I'm using some sample data here for a plugin called Ink Pollen, which lets you create images and short video ads. Right away, I can see how many people have installed my plugin, how many of them are using it each week, and what my week one retention looks like. So I'm going to open up the adoption page here and click on this activation funnel.

【译】其中一个 skill 的描述。这个描述能帮助 ChatGPT 理解什么时候该使用它。那我们就来把它修好。作为提交流程的一部分，我们会自动检查你插件的元数据和 skills，并把发现的任何问题呈现出来。在提交之前，你就可以看到哪些地方需要修复，以及改进插件的建议。你甚至可以把这些问题直接复制到 Codex 里，让它帮你解决。如果你的插件使用了 MCP server，你需要验证你的域名并连接你的服务器。之后，我们会自动发现并扫描你暴露的工具。好，到了这一步，我已经上传了插件，接下来只需要填写审核信息。这包括几个示例，说明你的插件应该在什么场景下使用、什么场景下不该使用，还有一段简短的视频演示；如果你的插件需要身份验证，还要提供一个测试账号；提交之后，你会得到一个预计的回复时间。而一旦你的插件通过审核，什么时候发布就由你决定。你可能会问一个问题：每次我改动 MCP server，都要把整个流程重新走一遍吗？答案是不需要。我们每天都会自动扫描你托管的 MCP server。所以如果你新增了工具或更新了已有工具，只要通过我们的检查，我们就会获取这些变更并自动上线。你不需要上传新版本的插件。而如果你刚刚部署了什么东西、不想等，可以就在这里触发一次新的扫描。如果我们标记了某个问题，你可以清楚地看到具体改动了什么、当前线上是什么、以及哪些需要你关注。不过，插件元数据或 skills 的变更仍然需要上传新的 zip 文件。好，现在你的插件已经上线了。有多少人在安装它？他们在使用哪些工具？又有多少人会回来？我们推出一个新的分析看板，让你对所有这些一目了然。我这里使用的是一个名为 Ink Pollen 的插件的示例数据，这个插件可以让你创建图片和短视频广告。我一眼就能看到有多少人安装了我的插件、其中多少人每周都在使用，以及我第一周的留存情况。接下来我打开这里的使用采纳页面，点击这个激活漏斗。

[240s - 330s]

And select the last 90 days. So for every 100 people who've installed this plugin, only about 50 of them have connected their account, and 29 have gone on to successfully use it. That's a pretty significant drop-off. So if I were developing this plugin, one of the first things I do is go through that onboarding experience myself with a brand new account. Is it clear why I need to sign in here? Is there something I could simplify? And are people running into any authentication errors? Now let's take a look at retention. So I can also see how many people come back to it one, two, and four weeks after using my plugin for the first time. And as I make improvements to my plugin, I can come back here and see whether those numbers are improving. Now let's take a look at usage and my MCP tool specifically. I can look at the individual tool calls and skills. I can see how often each tool is being called, how many unique users are calling it, and how long it takes to respond, and how often it returns an error. It's worth looking at both the tool calls and the unique users here. For example, if I'm generating a video, ChatGPT might call a tool several times to check whether that video is ready. So the tool with the most calls might not actually be the feature that most people are using. That's the kind of thing you can start to understand with this dashboard. If you've already published a plugin, I'd encourage you to open up your analytics and take a look how people are using it. And if you're building your plugin for the first time, I'll leave you our links to our documentation, our examples, and the submissions page below. Thanks for watching, and I'll see you in the next one.

【译】然后选择最近 90 天。可以看到，每 100 个安装了这个插件的人里，只有大约 50 人关联了账号，而最终成功使用它的只有 29 人。这是一个相当明显的流失。所以如果我是这个插件的开发者，我首先会做的事情之一，就是用一个全新的账号亲自走一遍新手引导流程。在这里需要登录，理由清楚吗？有没有什么地方可以简化？用户会不会遇到身份验证错误？接下来我们看看留存。我还可以看到在首次使用我的插件之后一周、两周和四周，各有多少人回来使用。而当我不断改进插件时，我可以回到这里看看这些数字是否在变好。现在我们来看看使用情况，具体看看我的 MCP 工具。我可以查看各个工具调用和 skills。我能看到每个工具被调用的频率、有多少独立用户在调用它、响应需要多长时间，以及它返回错误的频率。这里同时看工具调用量和独立用户数是很有必要的。举例来说，如果我在生成一段视频，ChatGPT 可能会多次调用某个工具来检查视频是否已经生成完毕。所以调用量最高的工具，未必就是最多人在使用的功能。有了这个看板，你就能开始理解这类问题。如果你已经发布过插件，我建议你打开你的分析页面，看看大家是怎么使用它的。而如果你是第一次开发插件，我会在下方留下我们的文档、示例和提交页面的链接。感谢观看，我们下期再见。
