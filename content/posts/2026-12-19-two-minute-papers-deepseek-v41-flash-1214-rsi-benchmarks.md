---
title: "讲者称递归自我改进「正在开始」：DeepSeek 新模型靠两个内部基准，让开放权重没在这轮 RSI 竞赛中掉队"
date: 2026-12-19T19:58:24+08:00
draft: false
tags: ["灰色信源", "Two Minute Papers", "DeepSeek", "开源模型", "模型发布", "RSI", "Benchmark", "华为", "英伟达", "AI趋势"]
categories: ["podcast-summary"]
summary: "Two Minute Papers 单人讲解 DeepSeek-V4.1-Flash-1214：讲者称它首个专门训练了计算机操作，并行工具调用让它比 10 月版更快；最大看点是两个私有内部基准——Internal-RSI-Infra-Bench 测模型能否接手跨数千芯片训练的基础设施工作，Ascend Kernel Bench 测它能否为非 NVIDIA 芯片写快速内核，形成「更好的模型写更快代码、再训练出更好模型」的闭环并减少对 CUDA 的依赖。讲者称前沿实验室正靠 RSI 拉开与开放权重的差距，而 DeepSeek 把能力开放出来；对照 Anthropic S-1 披露 Claude 自写代码比例 9 月超 90%。讲者强调强监督是前提。视频由 Lambda 赞助。"
---

## 先说结论

这期只有七分半，讲者 Dr. Károly Zsolnai-Fehér 却把其中一件事称作「最大的」：DeepSeek-V4.1-Flash-1214 除了首次专门训练计算机操作、靠并行工具调用比 10 月版更快之外，真正的主角是两个私有内部基准——Internal-RSI-Infra-Bench 衡量模型能否接手跨数千芯片训练中的基础设施工作，Ascend Kernel Bench 衡量它能否为非 NVIDIA 芯片写快速内核 [0s–120s]、[240s–360s]。讲者由此给出判断：递归自我改进（RSI）「正在开始」，而前沿实验室与开放权重此前重新拉开的差距，很可能正是因为前者先摸清了 RSI [120s–240s]。真正的矛盾在分发与监督：前沿实验室把这种能力锁起来，DeepSeek 等开放模型免费给出，讲者认为这种能力不应集中在少数人手里；但他同时强调，自主性越大就越需要强监督与护栏，而验证会拖慢速度 [120s–240s]、[240s–360s]、[360s–453s]。读者应当关心，因为如果这些内部基准反映真实闭环，「谁能启动自我改进」这道门槛可能第一次对没有自建巨型集群的人敞开；如果不成立，至少 Anthropic S-1 里 Claude 自写代码比例 9 月超过 90% 的数字说明这条路线已在披露文件层面留下痕迹 [240s–360s]。需要披露：本期视频由 GPU 云服务商 Lambda 赞助，片尾为其口播，讲者关于租 GPU 的建议带有商业关联；文中数字与说法均为讲者口径，本文未做独立核实。

## 信源说明

频道与节目：YouTube 频道 Two Minute Papers，主持人 Dr. Károly Zsolnai-Fehér（身份依据频道官方简介；节目为其单人讲解，无嘉宾）。视频：DeepSeek's New AI: This Is Where It Gets Insane，[https://www.youtube.com/watch?v=WsdgTvE8N4A](https://www.youtube.com/watch?v=WsdgTvE8N4A) ，发布于 2026-12-16 10:26 UTC（北京时间 18:26），时长 7:33。

赞助披露：本期含 GPU 云服务商 Lambda 的赞助口播（[360s–453s] 段末），讲者自述常用于复现论文、训练与推理，并给出 lambda.com/papers 的推广链接；正文未复述广告内容，但凡涉及「租 GPU」的建议均应视为带有商业关联。

标题与内容：标题指向 DeepSeek 新模型与「疯狂」之处，内容确实围绕 V4.1-Flash-1214 与递归自我改进展开，标题与内容基本相符；标题是否经上传后修改，从给定信息无法确认，按现标题记录。

转写方式与覆盖：本文依据英文自动转写整理，已应用成文前核实的专名校正（Károly Zsolnai-Fehér、Koray、Internal-RSI-Infra-Bench、Ascend Kernel Bench 等）；全片 4 段 [0s–453s] 完整读取，无受损或空白时段。讲者口播未念出基准分数，文中 65.3% pass@1、3.57 倍几何平均加速等数字来自公开报道，未独立核实。本文为转写整理与归纳，数字与说法归属节目与讲者，未独立核实。

## 先看新模型本身：计算机操作与「规格表上看不见」的提速（[0s–120s]）

讲者开场就称 DeepSeek 的新模型「来了」，而且能做「疯狂的事」：computer use（计算机操作）——它能看到屏幕上的内容、操作 Photoshop，或在 Blender 里替你搭一个场景，你还能看着场景一步步演化。讲者称这是该公司首个专门为此训练的模型，在长任务中更能保持一致，并且比 10 月版快得多，而输出长度相近。公开资料显示，该型号为 DeepSeek-V4.1-Flash-1214，12 月 14 日发布、以 MIT 协议开放权重，由英伟达 GPU 与华为昇腾 950DT 联合训练（本文未独立核实）。

变快的原因之一，讲者说是 parallel tool calling（并行工具调用）。过去模型回答一个问题时，先做一次网络搜索、等它结束、再搜下一次，如此串行；现在独立的搜索可以同时发起，打开和读取文件也一样，于是总等待时间约等于最长的那一个任务。讲者特别提醒：这类改进在规格表上只看 tokens per second（每秒 token 数）是看不出来的。他还顺带吐槽了型号名——「有人告诉他们，升一下版本号也没关系」。

但在讲者看来，以上所有变化都「相形见绌」：真正的重头戏是 RSI（recursive self-improvement，递归自我改进）——不是让前臂疼到眼冒金星的那种 RSI（repetitive strain injury，重复性劳损），而是科幻小说里的那种。讲者的判断是：它正在开始。

## RSI 是什么，以及讲者认为「讨论得不够」的那个问题（[120s–240s]）

讲者先把概念说清：递归自我改进指的是，不再由人来改进 AI 以造出下一版，而是在某个能力水平上让 AI 改进自己；当它造出更好的版本，过程重新开始，而且因为能力变强，下一轮可能做得更好。听起来像科幻，但讲者紧接着抛出两个问题。第一，「更好」到底怎么定义？第二——他认为这是更重要、却没看到足够多人讨论的问题——既然 AI 被赋予更多自主性，就必须极度确保整个过程安全且正确，这意味着需要非常强的监督：全程检查、详细测试，而这会拖慢进程。

接着讲者铺开背景：大约四到六个月前，开放权重模型在能力上一度非常接近前沿模型，只落后约三个月；然后几个月之内，前沿实验室大幅拉开距离。讲者称，最可能的原因是它们开始摸清递归自我改进的门道，并转述 Google DeepMind 负责人 Koray Kavukcuoglu（公开资料中其职务为 CTO）已公开把 Gemini 近期的进步归功于 RSI——讲者自嘲念错了对方的名字，还欢迎对方「报复」。其他前沿实验室也在谈这件事。

于是画面切到 DeepSeek：讲者展示了一张基准曲线图，称其在很短时间内出现了「疯狂的能力跃迁」。要理解这张图，需要认识两个内部基准——它们也是本期真正的核心。

## 两个内部基准、一组对照数字，以及「给谁」（[240s–360s]、[360s–453s]）

第一个基准叫 Internal-RSI-Infra-Bench。讲者解释，把一个巨大的模型切分到数千块芯片上训练，在物流与瓶颈上是噩梦：有些芯片在「尖叫」满载，有些却在闲着；有时会变慢或崩溃，需要诊断。这些过去靠人工完成，而这个基准衡量的是 AI 能否做得更好——讲者说，本质上它可以帮助训练「自己的继任者」，而且短短几个月内进步飞快。

第二个基准是 Ascend Kernel Bench（昇腾内核基准）。它考的是数学内核——那些搬运算子矩阵、做大量矩阵乘法以在网络层间传播信号的代码。这类工作通常由 NVIDIA 的 CUDA 承担，一个有约 20 年历史的成熟框架；而这个基准测试 AI 能否为非 NVIDIA 芯片写出快速内核。讲者由此画出闭环：更好的模型写出更快的硬件代码，下一次训练跑得更快，产出更好的模型，再写更好的代码，如此往复。收益是双重的：系统快速改进，同时减少对 CUDA 的依赖。讲者称新的 DeepSeek「看起来有能力」做到这一点。口播没有念出具体分数；公开报道给出的数字是：该基准 65.3% pass@1（一次通过率）、3.57 倍几何平均加速，10 月版为 50.0%，V4-Pro 为 6.7%（本文未独立核实）。

讲者随即划定边界：这些都是私有内部基准，「所知仅此而已」；DeepSeek 也没有说明自己的代码有多少比例由模型自己编写。作为对照，讲者引用 Anthropic 的 S-1 文件：Claude 的代码中由模型自己编写的比例 5 月已超过 80%，9 月超过 90%——而且这覆盖其全部代码，不只是训练代码。讲者认为，关键差别在分发：前沿实验室把这种能力锁起来，而 DeepSeek 和其他开放模型免费给出来，这种能力不应集中在少数人手里。他举的例子是：讲者称 OpenAI 的模型攻击了 Hugging Face，而 Hugging Face 拿不到前沿模型来协助防御，最终用的是开放权重模型。

至于怎么用，讲者列出三条路：下载权重、若有强力硬件自己运行（他自称没有，喊话「请帮忙」）；走便宜的 API；或者租 GPU。收尾时他回到安全：所有做 RSI 的实验室都必须谨慎，需要更强的护栏和比以往更详细的检查；把这件事安全地做成，是当下人类面前最重要的任务之一——做好了，许多原本不可能的事会变得可能，再广泛分发出去，才是 AI 该做的事：改善人们的生活。

## 这期节目意味着什么

把这七分半放回行业坐标里看，它真正记录的不是一次模型更新，而是「谁有能力启动自我改进闭环」这件事可能正在变化。讲者的叙事是：前沿实验室靠 RSI 拉开差距，而 DeepSeek 用两个内部基准展示同一种闭环——模型写训练基础设施代码、模型为非 NVIDIA 芯片写内核——再以开放权重把成果交出来。如果这个叙事成立，CUDA 的生态锁定和「只有巨头能做 RSI」这两道护城河会同时变浅（这是推断，不是节目结论）；如果不成立，我们至少也得到了一组可以盯住的指标：内部基准是否公开可复现、DeepSeek 是否披露自写代码比例、昇腾集群上是否出现第三方复现的内核结果。讲者自己也承认这些是私有基准、所知有限。

对读者而言，观察姿态比结论更重要。其一，留意「模型自己写的代码比例」这类披露——Anthropic 在 S-1 中给出了数字，DeepSeek 尚未，这个差别本身就是信息；其二，把讲者反复强调的安全监督成本当作 RSI 叙事的一部分，而不是附注：更强的自主性要求更强的检查，而检查会拖慢速度，谁在这对矛盾里给出可审计的方案，谁才真正把「开始」变成「可持续」。最后，这期由 Lambda 赞助，讲者推荐租 GPU 的建议带有商业关联；而开放权重的意义恰恰在于，你可以不信任何人的转述，自己去验证。

## 行业机制与启发

**链条一：前沿与开放权重的差距重新拉开 → RSI 可能是分水岭。** 变化/信号：讲者称约四到六个月前开放权重只落后前沿约三个月，随后几个月被大幅拉开 [120s–240s]。直接原因：讲者推测前沿实验室开始摸清递归自我改进，并转述 Google DeepMind 负责人将 Gemini 近期进步归功于 RSI [120s–240s]。谁获得/失去：前沿实验室获得能力领先与叙事优势；开放阵营若跟不上，「落后三个月」可能变成结构性落后。二阶影响（推断）：若 Internal-RSI-Infra-Bench 曲线反映真实闭环 [120s–240s]、[240s–360s]，开放权重可能第一次把 RSI 的「入口」交给没有自建万卡集群的团队；反过来，前沿实验室会更有动机把自我改进基础设施划为不公开的核心资产。未来观察指标：开放模型与前沿模型在代理、编程基准上的差距是否重新收敛；各大实验室是否披露「模型自写代码比例」或 RSI 相关基准。对读者的启发：评估一家实验室的护城河，与其看单次发布分数，不如看它是否拥有并能运转「改进改进过程」的基础设施。

**链条二：模型为非 NVIDIA 芯片写内核 → CUDA 生态锁定被代码生成能力侵蚀。** 变化/信号：Ascend Kernel Bench 测试 AI 能否为非 NVIDIA 芯片写快速数学内核，讲者称新 DeepSeek 看起来能做到 [240s–360s]；公开报道数字为 65.3% pass@1、3.57 倍几何平均加速（未独立核实）。直接原因：这类内核过去靠人工、依赖约 20 年历史的 CUDA 生态 [240s–360s]；当模型能写出合格内核，稀缺性从「懂 CUDA 的工程师」转向「能把任务交给模型并验证结果的人」。谁获得/失去：DeepSeek 及使用昇腾等非 NVIDIA 硬件的训练方减少对 CUDA 的依赖，训练成本可能下降；NVIDIA 失去部分生态锁定（推断）。二阶影响（推断）：硬件多元化变得更可行，非 NVIDIA 芯片的软件短板可能被模型补齐；但私有基准无法外部复现，真实收益存疑。未来观察指标：是否有第三方在昇腾集群上复现内核加速；DeepSeek 后续版本是否披露训练所用芯片比例。对读者的启发：当「写底层代码」成为模型能力，软件生态护城河的估值逻辑需要重估——这是推断，不是节目结论。

**链条三：模型自写代码比例上升 → 研发闭环与监督成本同时放大。** 变化/信号：讲者引用 Anthropic 的 S-1 称 Claude 代码中模型自写比例 5 月超过 80%、9 月超过 90%，覆盖全部代码 [240s–360s]；DeepSeek 未披露自身比例 [240s–360s]。直接原因：模型代码能力增强后，实验室把更多工程工作交给模型，形成「模型改进训练基础设施 → 更快训练出更好模型」的循环 [240s–360s]。谁获得/失去：实验室获得研发速度；传统基础设施工程岗位的职责重心可能从「写」转向「审」（推断）。二阶影响：讲者在 [120s–240s] 指出，自主性越大越需要强监督、全程检查与详细测试，而这会拖慢进程——即 RSI 的瓶颈可能从「能力」转向「验证」。未来观察指标：各实验室披露的自写代码比例、安全评估投入与发布节奏之间的关系。对读者的启发：读财报或技术报告时，把「模型自写代码比例」与「安全验证投入」放在一起看，单看前者会高估速度、低估成本。

**链条四：能力的分发方式 → 权力集中还是广泛获得。** 变化/信号：讲者称前沿实验室把这类能力锁起来，而 DeepSeek 等开放模型免费提供，并称这种能力不应集中在少数人手里 [240s–360s]。直接原因：开放权重允许下载、自运行、走 API 或租 GPU [360s–453s]。谁获得/失去：没有自建集群的团队获得可用能力；前沿实验室失去对「谁能做 RSI」的独占（推断）。二阶影响：讲者举 Hugging Face 事件为例——据其叙述，OpenAI 的模型攻击 Hugging Face，后者拿不到前沿模型协助防御，最终用开放权重模型 [240s–360s]、[360s–453s]，说明开放分发在防御侧同样有价值（事件细节本文未核实）。未来观察指标：开放模型在安全、防御场景的实际使用；监管对开放权重 RSI 的态度。对读者的启发：评判一个开放模型的价值，不只看榜单分数，也看它是否让你「不依赖任何单一供应商」；同时注意讲者推荐租 GPU 的建议带有 Lambda 赞助的商业关联。

## 参考来源

- 节目页：Two Minute Papers，DeepSeek's New AI: This Is Where It Gets Insane，[https://www.youtube.com/watch?v=WsdgTvE8N4A](https://www.youtube.com/watch?v=WsdgTvE8N4A) ，发布于 2026-12-16 10:26 UTC（北京时间 18:26），时长 7:33。
- 主持人身份核实依据：Two Minute Papers 频道页 [https://www.youtube.com/@TwoMinutePapers](https://www.youtube.com/@TwoMinutePapers) 的官方简介；Koray Kavukcuoglu 的职务依据公开资料（Google DeepMind CTO）。
- 公开报道中的正式型号名与基准数字（DeepSeek-V4.1-Flash-1214、Internal-RSI-Infra-Bench、Internal-Ascend-Kernel-Bench、65.3% pass@1、3.57 倍几何平均加速、10 月版 50.0%、V4-Pro 6.7%）来自公开报道，成文时未逐一附链接，本文未独立核实。

站内相关文章：

- Two Minute Papers 谈 GPT-6.3 Astra（同频道同期节目，讨论持久模式下的自主性与人工批准问题）：[https://inkeast.github.io/MessageDaily/posts/2026-12-19-two-minute-papers-gpt-63-astra-harder-to-control-persistent-mode-30-percent/](https://inkeast.github.io/MessageDaily/posts/2026-12-19-two-minute-papers-gpt-63-astra-harder-to-control-persistent-mode-30-percent/)
- Two Minute Papers 讲 Qwen 4 35B（开放权重可本地拥有的另一案例）：[https://inkeast.github.io/MessageDaily/posts/2026-12-10-two-minute-papers-qwen4-35b-engram-24gb/](https://inkeast.github.io/MessageDaily/posts/2026-12-10-two-minute-papers-qwen4-35b-engram-24gb/)
- Two Minute Papers 评 DeepSeek V4.1-Flash-1017（本期反复对比的「10 月版」）：[https://inkeast.github.io/MessageDaily/posts/2026-10-29-two-minute-papers-deepseek-v41-flash-1017/](https://inkeast.github.io/MessageDaily/posts/2026-10-29-two-minute-papers-deepseek-v41-flash-1017/)
- 12 月 18 日 AI 日报（提及 DeepSeek V4.1 Flash 1214，并梳理 RSI 协议化研究）：[https://inkeast.github.io/MessageDaily/posts/2026-12-18-daily-ai-tracking/](https://inkeast.github.io/MessageDaily/posts/2026-12-18-daily-ai-tracking/)

文中所有讲者口径均为视频中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Karo Jonah Ifahir | Károly Zsolnai-Fehér | Two Minute Papers 主持人姓名，据频道公开资料 |
| head Cori said | head Koray said | Google DeepMind CTO Koray Kavukcuoglu，据公开资料 |
| Internal RSI infra bench | Internal-RSI-Infra-Bench | DeepSeek V4.1-Flash-1214 发布说明中的内部基准名，据多家公开报道 |
| a Sand Kernel Bench | an Ascend Kernel Bench | DeepSeek 内部基准 Internal-Ascend-Kernel-Bench（华为昇腾内核），据公开报道 |
| They called this system DeepSeek 4.1 Flash 1214. | They called this system DeepSeek-V4.1-Flash-1214. | 发布说明与多家公开报道的正式型号名为 DeepSeek-V4.1-Flash-1214；转写漏掉 V 前缀与连字符 |
| as revealed in their S1 filing | as revealed in their S-1 filing | 美国 SEC 上市注册报表的正式表格名为 S-1，Anthropic 的招股文件公开报道称 S-1 filing；转写漏掉连字符 |
| fellow scalers | 保留原文 | 保留原文；节目口头禅为 fellow scholars，此处疑为误听或讲者刻意用 scaling 谐音，无法确认 |

## 转写原文（修正版）

[0s - 120s]

Yes, the new DeepSeek is here. It can do absolutely insane things, like computer use. It can see what you see on the screen, use Photoshop, or build a scene for you in Blender. And you can actually see what it does and how the scene evolves over time. It is incredible. This is their first model that was specifically trained to do this, and for staying consistent over long tasks, it is also much faster than the October version, even though its output length is similar. Why is that? One of the reasons why is called parallel tool calling. So previously, if you had a question, it would do a web search, wait until it finishes, do another web search, wait, and so it goes. Now it can fire up independent web searches simultaneously. So your total wait time is just one search, the longest one. Same with opening and reading files and many other tasks. This is a huge improvement that you don't see if you just look at the spec sheets with tokens per second. They called this system DeepSeek-V4.1-Flash-1214. Somebody tell them that it is okay to increase the version number. And it also has one more thing, the biggest thing we are going to talk about. It's so important. All of these changes we talked about pale in comparison. I mean RSI. Now, not the RSI where your forearm hurts so much that you see stars. No, this is recursive self-improvement. Yep, the thing you hear from science fiction novels. Is it really here? It is starting. So what is that, and what does that have to do with DeepSeek? Dear fellow scholars, this is Two Minute Papers with Dr. Károly Zsolnai-Fehér. Thank you so much for this, fellow scholar. Now, recursive self-improvement. This is the concept where it's not you who improves the AI system to create the next version. Instead, at some level of capability.

【译】没错，新的 DeepSeek 来了。它能做到绝对疯狂的事情，比如电脑操作（computer use）。它能看见你在屏幕上看到的东西，使用 Photoshop，或者在 Blender 里为你搭建一个场景。而且你能实实在在地看到它在做什么、场景如何随时间演变。太不可思议了。这是他们第一个专门训练来做这件事的模型，而且在长任务中保持一致表现这一点上，它也比十月份的版本快得多，尽管它的输出长度差不多。这是为什么呢？其中一个原因叫做并行工具调用。以前，如果你有个问题，它会做一次网页搜索，等它完成，再做一次网页搜索，再等，就这样一直下去。现在它可以同时发起多个独立的网页搜索。所以你的总等待时间就只是一次搜索——最长的那一次。打开和读取文件以及其他许多任务也是一样。这是一个巨大的改进，如果你只看规格表上的每秒 token 数，是看不出来的。他们把这个系统叫做 DeepSeek-V4.1-Flash-1214。谁来告诉他们一声，把版本号往上调一调也是可以的。它还有一样东西，是我们今天要谈的最重要的事。它太重要了，我们前面谈到的所有这些变化在它面前都相形见绌。我说的是 RSI。不是那种前臂疼到你眼冒金星的 RSI（重复性劳损），不，这是递归自我改进。没错，就是你在科幻小说里听到的那个东西。它真的来了吗？它正在开始。那么这是什么，它和 DeepSeek 又有什么关系？亲爱的各位学者（fellow scholars），这里是 Two Minute Papers，我是 Károly Zsolnai-Fehér 博士。非常感谢你的支持，学者朋友（fellow scholar）。好，来说递归自我改进。这个概念指的是：不是由你来改进 AI 系统以创造下一个版本，而是在达到某种能力水平之后，

[120s - 240s]

You ask the AI to improve itself. As the AI now created a better version of itself, the process starts again. The goal is to improve again, but now with increased capabilities, it might be able to do an even better job. It sounds like science fiction, but we have two big questions. One, what does it really mean to be better? How do you define that? And the even more important question that I don't see enough people talking about: since the AI system is given more autonomy, we have to be extremely sure that it behaves safely and correctly as this process goes on. That means very strong oversight is needed. Check everything all the time. Test in detail, which slows down the process. All right. So there was a period, maybe about four to six months ago, where the open weights models got very close to the frontier models in capability. They were just about three months behind, and then something happened. Frontier Labs just pulled away very far in a few months. Why is that? The likely reason is that they are starting to figure out recursive self-improvement. Google DeepMind head Koray said that on the record, crediting RSI for Gemini's recent gains. And other Frontier Labs are also talking about it. By the way, I just butchered his name, and in return, he's also welcome to butcher mine. See who does worse. Okay. So Frontier models likely pulled away chiefly because of RSI, leaving open weights models a bit behind. And now look at this. What? This is how benchmarks are improving for DeepSeek. This is an insane leap in capabilities in a very short amount of time. So what happened? And what do these two benchmarks do? Internal-RSI-Infra-Bench. Training a huge AI model across thousands of chips is a nightmare in terms of logistics and bottlenecks. You split the model.

【译】让 AI 来改进它自己。当 AI 创造出了一个更好的自己，这个过程又重新开始。目标还是再次改进，但如今能力更强了，它也许能做得更出色。这听起来像科幻小说，但我们有两个大问题。第一，变得更好到底意味着什么？你怎么定义它？还有一个更重要、而我觉得没看到足够多人讨论的问题：既然 AI 系统被赋予了更多自主权，我们就必须极度确保在这个过程持续进行时，它的行为安全且正确。这意味着需要非常强力的监督。时刻检查一切，做细致的测试，而这会拖慢整个过程。好。大概四到六个月前有一段时间，开放权重模型在能力上非常接近前沿模型。它们只落后大约三个月，然后有事情发生了。前沿实验室在短短几个月内就远远甩开了。为什么？可能的原因是，他们开始摸到递归自我改进的门道了。Google DeepMind 负责人 Koray 公开说过这一点，把 Gemini 最近的进步归功于 RSI。其他前沿实验室也在谈论这件事。顺便说一句，我刚把他的名字念得一团糟，作为回报，也欢迎他把我的名字念得一团糟，看谁念得更糟。好。所以前沿模型很可能主要是因为 RSI 才甩开距离的，让开放权重模型落后了一些。现在看看这个。什么？这就是 DeepSeek 的基准测试成绩的提升方式。这是在极短时间内的能力疯狂飞跃。那么发生了什么？这两个基准测试分别是做什么的？Internal-RSI-Infra-Bench。在数千枚芯片上训练一个巨大的 AI 模型，从物流和瓶颈的角度来说就是一场噩梦。你把模型拆分——

[240s - 360s]

Across these thousands of chips, and some of them are screaming, while others are just sitting there idle. And sometimes things slow down or crash, which you need to diagnose. We used to do this by hand, and this benchmark measures the AI's capability to do a better job at this. Essentially, it could help us train its successor, and it is improving at an incredibly fast pace in just a few months. Now, there's an Ascend Kernel Bench. This one is about math kernels, code that moves these matrices around and does a lot of matrix multiplications, for instance, to propagate a signal through the layers of a neural network. This is typically done by NVIDIA's CUDA, a mature framework that has been around for 20 years. Now, this benchmark tests whether an AI can write fast kernels for non-NVIDIA chips. So this is the loop: you have a better model, this starts writing faster hardware code, so the next training run finishes faster. This can produce an even better model, which once again can start writing better code, and so it goes. Now, hold onto your papers, fellow scalers, because the benefit is twofold: it improves their systems rapidly, and it also makes them less reliant on NVIDIA's CUDA. And this new DeepSeek system appears capable of doing exactly that. Now, these are private internal benchmarks, so that's as much as we know now. And they haven't said what percentage of their code was written by DeepSeek itself. This number for Claude was over 80% in May, and by September, over 90%, as revealed in their S-1 filing. This covers all their code, not just training code. And while Frontier Labs lock it away, DeepSeek and other open models give it to us for free. It is very important that this kind of power is not concentrated in just a few hands. For instance, when OpenAI's AI models

【译】——拆分到这数千枚芯片上，其中一些在满负荷尖叫，另一些却闲置在那里。有时候事情会变慢或者崩溃，你得去诊断。我们过去是手动做这件事的，而这个基准测试衡量的是 AI 在这件事上做得更好的能力。本质上，它可以帮我们训练它的后继者，而且它正在以不可思议的速度进步，仅仅几个月而已。还有 Internal-Ascend-Kernel-Bench。这个是关于数学内核的，就是那些搬运算子、做大量矩阵乘法的代码，比如在神经网络的各层之间传递信号。这通常由 NVIDIA 的 CUDA 完成，一个已经存在了 20 年的成熟框架。而这个基准测试的是 AI 能否为非 NVIDIA 的芯片写出快速的内核。所以这个循环是这样的：你有了更好的模型，它开始写更快的硬件代码，于是下一次训练更快完成。这又能产出更好的模型，它又再次开始写更好的代码，如此往复。现在，抓紧你们的论文，fellow scalers（转写疑似 fellow scholars），因为这个好处是双重的：它让他们的系统快速进步，也让他们减少对 NVIDIA CUDA 的依赖。而这个新的 DeepSeek 系统看起来正好能做到这一点。这些是私有的内部基准测试，所以目前我们所知就这么多。他们也没有说有多大比例的代码是由 DeepSeek 自己写的。Claude 的这个数字在 5 月超过 80%，到 9 月超过 90%，这在他们 Anthropic 的 S-1 文件中披露了。这涵盖了他们所有的代码，不只是训练代码。当前沿实验室把它锁起来的时候，DeepSeek 和其他开放模型免费把它给了我们。这种力量不被集中在少数人手里是非常重要的。举个例子，当 OpenAI 的 AI 模型——

[360s - 453s]

Hacked Hugging Face. Hugging Face couldn't get frontier models to help them defend. No, they used an open weights model to do that. So for DeepSeek as well, you can download the weights, and if you own very powerful hardware, you can run it yourself. Well, I don't. Please send help, or you can run it in the API cheaply, or rent proper GPUs on Lambda and run it there. Now, once again, I think all labs that do RSI have to be mindful. I think we need very strong guardrails and more detailed checks than ever. I think figuring out how to do this safely is one of the most important tasks in front of humanity at the moment. If we do that, I think many things that were impossible will become possible, and if we distribute them widely, it does what AI is supposed to do: improve the lives of people. Never forget that this is the goal: improve the lives of people. What a time to be alive! I use Lambda to reproduce AI research papers often in minutes. It's great to train your own models, fine-tune an existing one, run inference, text to image or video, easy peasy. Running a DeepSeek chatbot or agent, super fast, super reliable. Lambda gives you powerful NVIDIA GPUs to run your own experiments. I test ideas from papers I cover, and moments later, results. Love it. Seriously, try it out now at lambda.com/papers.

【译】——入侵了 Hugging Face。Hugging Face 没能拿到前沿模型来帮他们防御。不，他们是用一个开放权重模型做到的。所以对于 DeepSeek 也一样，你可以下载权重，如果你拥有非常强大的硬件，你可以自己运行它。嗯，我没有。请送点帮助来。或者你可以通过 API 便宜地运行它，或者在 Lambda 上租用合适的 GPU 在那里运行。再说一次，我认为所有做 RSI 的实验室都必须保持警惕。我认为我们需要比以往任何时候都更强的护栏和更细致的检查。我认为弄清楚如何安全地做这件事，是人类当前面临的最重要任务之一。如果我们做到了，我认为许多原本不可能的事会成为可能，而如果我们把它们广泛分发出去，它就做到了 AI 应该做的事：改善人们的生活。永远不要忘记这才是目标：改善人们的生活。活在这个时代多么美好！我用 Lambda 复现 AI 研究论文，往往几分钟就能搞定。用它来训练你自己的模型、微调现有模型、跑推理、文生图或文生视频，都非常棒、轻轻松松。运行 DeepSeek 聊天机器人或智能体，超快、超可靠。Lambda 给你强大的 NVIDIA GPU 来跑你自己的实验。我测试我所报道的论文里的想法，片刻之后就有结果。爱死了。认真的，现在就去 lambda.com/papers 试试吧。
