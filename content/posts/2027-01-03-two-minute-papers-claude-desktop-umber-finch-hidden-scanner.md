---
title: "主持人称 Anthropic 把「善意」变成了保密借口：Claude Desktop 隐藏扫描器 Umber Finch 的四个载荷只知其一"
date: 2027-01-03T00:50:24+08:00
draft: false
tags: ["灰色信源", "Two Minute Papers", "Anthropic", "Claude", "AI安全", "网络安全", "开源模型"]
categories: ["podcast-summary"]
summary: "Two Minute Papers 评 Claude Desktop 隐藏加密模块 Umber Finch 争议：主持人以「可信学者进屋偷看门锁」作比，称 Anthropic 服务器可在 12 月 15–27 日远程解锁它、检查 136 个字段，独立开发者抓包后才曝光，删除承诺却只列七类、无完整清单。其引用的报告称文件含四个载荷、外界只知其一，每次上报固定 8,291 字节，受监管账户可豁免、普通用户无法关闭。主持人认为善意是最古老的保密借口，出路在开源权重模型。数字与指控均为主持人转述口径。"
---

## 先说结论

Two Minute Papers 这期 5 分钟的视频讲的是 Claude Desktop 隐藏加密模块 Umber Finch 的争议：据主持人称，Anthropic 的服务器可在 12 月 15 日至 27 日间远程解锁它，检查用户电脑的 136 个字段，直到独立开发者抓包、离线测试才被发现。真正的矛盾不在「检查设备」本身，而在于它从未询问过用户，被发现后外界也只能听信「已删除数据」的承诺——Anthropic 列了七个宽泛类别，没有完整清单。主持人引用的研究报告称，文件里有四个载荷、外界只知其一，每次上报固定 8,291 字节让人无法判断发出了多少信息，而受监管账户可被豁免、普通用户无从关闭。他的结论是：善意是最古老的保密借口，而结构性的出路是可下载、可离线运行的开源权重模型。读者该关心的不是这一次 Anthropic 有没有越线，而是当软件握在别人手里时，我们究竟凭什么相信它。本片由 Lambda 赞助，末段约 [240s–301s] 为赞助口播，与主持人的开源、本地运行主张并存，阅读时请注意这层关系。

## 信源说明

- **频道与节目**：Two Minute Papers（YouTube @TwoMinutePapers），视频《What Anthropic Just Slipped Onto Your Computer》，链接 [https://www.youtube.com/watch?v=wcggb08BiX4](https://www.youtube.com/watch?v=wcggb08BiX4) 。发布于 2026 年 12 月 31 日，时长 301 秒（5 分 01 秒）。
- **主持人与嘉宾**：Károly Zsolnai-Fehér，Two Minute Papers 创作者，本期为单人解说、无对谈。本片未自报姓名，身份依据频道主页 @TwoMinutePapers 的官方简介与站内往期文章核实；正文统一写「主持人」。
- **赞助披露**：本片由 Lambda（GPU 云服务商）赞助。末段约 [240s–301s] 为赞助口播，内容涉及 Lambda、NVIDIA GPUs、DeepSeek 与 lambda.com/papers。本文正文不复述口播，但读者应知悉节目与赞助商的关系——主持人主张「可下载、可离线、不联网」的开源权重模型，而赞助方出售的是云端 GPU 算力，两者并不矛盾，但值得读者自行权衡。
- **标题与内容**：标题为频道原题（本片为 YouTube 频道原视频，无转载改题问题）。标题所指「Anthropic 悄悄放到你电脑上的东西」即 Umber Finch，是整片唯一主题，标题与内容相符。
- **官方简介给出的来源**（主持人未在口播中点名，供读者自行核对）：Anthropic 支持文档《Removing a fraud-prevention test from Claude》（support.claude.com/en/articles/19289096，文章 ID 取自官方简介，slug 后缀以页面为准）；LiteLoaderCC 的 device-check-umber-finch-conclusions.md 与 field-reference.md；thereallo.dev 关于 Claude Code 提示词隐写术的博客；The Register 2026 年 7 月 1 日报道「Anthropic is removing its covert code for catching Chinese competitors」。后三者链接见节目官方简介，本文未逐一抓取核实。
- **转写方式与覆盖**：本地 Qwen3-ASR 英文转写，共 3 段（[0s–120s] [120s–240s] [240s–301s]），全程覆盖、无空段或受损段。已应用 3 条经核实的校正：Amber Finch→Umber Finch（Anthropic 文档与站内往期写法）；cloud desktop users→Claude desktop users（语境为 Claude Desktop）；Claude code requests→Claude Code requests（产品官方写法）。其余疑点保留原文。
- **声明**：本文为转写整理与归纳，数字（136 个字段、8,291 字节、四个载荷、不到 10%、12 月 15–27 日、2026 年 6 月）与所有指控均为主持人及其引用的独立研究者报告的口径，本文未做独立核实。对 Anthropic 动机的判断（「善意是最古老的保密借口」、圣诞期间运行等）是主持人的评论，不是已证实的事实。

## 一位「进屋偷看门锁」的学者：Anthropic 在 Claude Desktop 里藏了什么（[0s–120s]）

主持人没有从新闻讲起，而是讲了一个比喻：你请一位可信的学者来家里帮忙，趁你不注意，他悄悄检查门锁、看哪扇窗开着、打量你的家具，还往一个上锁的盒子里塞了张纸条；被撞见后他说，这只是个小测试，我对一些客户也这么做，是为了你的安全，而且我保证没看你的日记。主持人认为，麻烦在于「他从来没问过你」——而他说，这正是 Anthropic 刚刚做的事。

据主持人称，Anthropic 把一个秘密的加密扫描器悄悄装进了「数以百万计」Claude Desktop（Claude 的桌面应用）用户的电脑，不过 Anthropic 的说法是它只在不到 10% 的个人账户上运行。这个藏在应用里、名为 Umber Finch 的加密文件从 12 月 15 日运行到 27 日，Anthropic 的服务器可以远程解锁它，对电脑检查 136 个不同字段的信息：硬件标识符、开放的网络端口、杀毒软件设置，甚至能统计鼠标和键盘的活动量。主持人指出，这些数据有多少真的发回了 Anthropic，外界并不清楚，而「不清楚」本身就是问题——因为它是隐藏的，大家只能听信 Anthropic 的说法。

发现它的是独立开发者：他们注意到应用里多了一个未列出的文件，抓取其网络流量，并放到离线环境里测试。被抓住后，Anthropic 关闭了应用内的测试、移除代码，并承诺删除数据。但主持人追问：删除的到底是什么数据？Anthropic 列出了七个宽泛的类别，却没有完整清单。他说，如果这是第一次，也许还能原谅——但并不是，时间要回到 2026 年 6 月。

## 主持人的三项发现：四个载荷、8,291 字节的「砖头盒子」与关不掉的普通账户（[120s–240s]）

主持人说的「上一次」，是 2026 年 6 月：一位研究者发现 Anthropic 在 Claude Code 的请求里按用户时区悄悄打标记，当时的解释同样是「这只是一个测试」。他的价值判断很直白：善意是最古老的保密借口；他相信一件事如果真的无害，完全可以事先告诉大家——无害的事，不会藏在黑暗里做。也正因为独立研究者解开了文件的一部分，这件事才难以被轻轻带过。他从研究者公布的报告里挑出最刺眼的三点。

第一，可能是最大的炸弹：文件里有四个载荷（payload，功能各自独立的代码或数据块），而外界到目前为止听说的只是其中一个，其余三个装了什么，Anthropic 之外没有人知道。第二，它从设计上就是为了不让你看懂：研究者观察到的每一次上报，大小都完全相同——8,291 字节，哪怕喂给它的是伪造的测试答案。主持人打比方说，这像把一枚硬币装进砖头大小的盒子里寄出，邮差永远猜不出你寄了什么；结果是没人能推断它到底发出了多少真实信息。第三，它会避开受监管的账户——用主持人的话说，「如果你是大狗，你就安全」；而对其余所有人，没有任何关闭它的办法。

批评最终落在矛盾本身：做出这些决定的，是一家整个品牌建立在「安全与信任」上的公司；这场行动偏偏选在圣诞节期间运行，被抓住后才关闭，而且没有止步于电脑——主持人称，类似测试的代码也出现在移动应用里。他认为，在没有明确告知与同意的情况下悄悄检查用户设备，正是隐私监管机构和立法者应该盯住的那类事。

## 为什么他把答案押在开源权重模型上（[240s–301s]）

那么以后怎么防止这种事再发生？主持人的答案是开放科学和开源权重（open-weight）模型——也就是权重可以下载、由你自己持有的系统。用他的话说，你可以永远、免费地拥有它，按自己的条件运行，甚至不需要联网；没有偷偷推送的更新，也没有人在你不看的时候检查你的日志。因此他认为，我们需要开源模型成功。这一段的价值判断同样直接：太多人正在忘记 AI 的目标，而 AI 的目标是让人的生活变得更好。

连起来看，这期 5 分钟的视频讲的不是「某家公司这一次做错了」，而是一个结构性论点：只要软件和更新握在别人手里，用户能依靠的就只剩承诺，而承诺无法被审计。这是从主持人论述里推出的归纳；节目没有展开开源模型在反滥用、安全防护上的代价，留待读者自己权衡。

## 这期节目意味着什么

对行业而言，Umber Finch 争议的价值不在于又一次「大公司做错事」，而在于它把一个结构性问题摆到了台面上：当模型、客户端和更新都由同一家公司远程控制时，用户的知情与同意只能靠这家公司的自我约束，而「事后删除」的承诺在技术上无法被外部验证。主持人把 2026 年 6 月的 Claude Code 时区标记与这次的设备检查串成一条线，指向的不是某一次失误，而是一种「先悄悄做、被发现后再框定为测试」的行为模式；他呼吁隐私监管机构和立法者关注，也是在说这件事已经超出了用户与企业之间可以私下解决的范围。站内另有两篇关于同一事件的整理（[Wes Roth 聊 Umber Finch 与 Codex 自查](https://inkeast.github.io/MessageDaily/posts/2026-12-30-claude-desktop-umber-finch-codex-digging-wes-roth/)、[Matthew Berman 聊 Umber Finch 隐藏设备检查](https://inkeast.github.io/MessageDaily/posts/2026-12-30-claude-desktop-umber-finch-hidden-device-check-berman/)），可与本文对照阅读。

对普通使用者来说，这期节目给出的不是「该不该用 Claude Desktop」的答案，而是一组观察方法：看一家公司是否敢在事前而不是事发后解释自己的实验；看它披露的粒度（七个宽泛类别）是否匹配它采集的粒度（136 个字段）；看它给谁留了豁免、给谁留了关闭开关。主持人押注开源权重模型，是因为「可离线、无秘密更新、无人查日志」在结构上排除了隐性检查的可能——但这条路也意味着放弃服务端的安全防护，由用户自己承担运行与滥用的风险，这笔账节目没有算，读者需要自己算。

## 行业机制与启发

### 链条一：隐藏的客户端设备检查 → 信任成本转移到用户

- 变化/信号：Claude Desktop 内出现未列出的加密文件 Umber Finch，12 月 15–27 日由 Anthropic 服务器远程解锁，检查 136 个字段（[0s–120s]）。
- 直接原因：据主持人转述，Anthropic 称这是针对部分账户的「小测试」「为了你的安全」；技术上以加密文件加服务端解锁实现灰度（[0s–120s]）。
- 谁获得/失去：Anthropic 获得设备指纹信号（可用于反滥用，此为其声称目的）；普通用户失去知情与同意；受监管账户被豁免而个人账户无关闭开关（[120s–240s]）。
- 二阶影响：被发现后只能发布类别级的删除承诺，外部无法验证，于是「品牌建立在安全与信任上」的公司其信任资产被消耗（[0s–120s]、[120s–240s]）。
- 未来观察指标：Anthropic 是否公开字段级清单与第三方删除审计；隐私监管机构是否表态或立案（主持人呼吁，[120s–240s]）；移动端「类似测试」是否有独立披露。
- 对读者的启发：评价一个「善意」的实验，先问它是否敢事前公开，再问它的披露粒度是否对得上采集粒度（主持人：「无害的事不会藏在黑暗里做」）。

### 链条二：定长上报 → 外部审计失效

- 变化/信号：研究者观察到的每次上报都是 8,291 字节，喂入伪造答案也不变；文件含四个载荷，外界只知其一（[120s–240s]）。
- 直接原因：定长填充或加密的设计使流量分析无法推断信息量——「砖头盒子里寄一枚硬币」（[120s–240s]）。
- 谁获得/失去：持有服务端密钥的一方保留完整解读能力；用户、研究者、监管者只能确认「有发送」不能确认「发了什么」。
- 二阶影响：审计从「内容审计」退化为「存在性审计」，公众辩论只能围绕承诺展开（推断；主持人在 [0s–120s] 已点出「只能听信他们」）。
- 未来观察指标：其余三个载荷是否被逆向并公开；Anthropic 是否说明各载荷功能。
- 对读者的启发：一个系统若让外部「无法判断发出了多少」，这本身就是风险信号；选型时优先看是否提供可验证的披露，而非口头承诺。

### 链条三：开源权重模型作为结构性解法

- 变化/信号：主持人把防再犯的答案指向开放科学与开源权重模型（[120s–240s] 末、[240s–301s]）。
- 直接原因：权重可下载、可拥有、可离线运行、无秘密更新、无人查日志——没有远程控制面，隐性检查在结构上不可行（[240s–301s]）。
- 谁获得/失去：用户获得控制权与可审计性；模型提供方失去远程更新与遥测渠道，同时也失去服务端反滥用能力（推断，节目未展开）。
- 二阶影响：若「可离线、可审计、可关闭」成为用户选型标准，闭源客户端的隐性检查会变成竞争劣势；但本地运行的安全与滥用责任转移到用户（推断）。
- 未来观察指标：开源模型能力是否持续逼近闭源旗舰；本地运行工具链的成熟度；闭源客户端是否新增「可审计、可关闭」选项。
- 对读者的启发：把「能否离线、能否审计、能否关闭」写进自己的 AI 工具检查清单；同时清醒地看到节目由 GPU 云服务商 Lambda 赞助，开源、本地运行与云端算力并非同一件事。

### 链条四：时机与重复模式 → 监管关注

- 变化/信号：测试选在圣诞节期间运行、被抓住后关闭；此前 2026 年 6 月已有 Claude Code 时区标记事件，解释同为「只是一个测试」（[0s–120s]、[120s–240s]）。
- 直接原因：假期公众注意力低（推断，主持人只点出时机、未明说机制）；「测试」作为可重复使用的解释框架。
- 谁获得/失去：企业获得低监督窗口；公众与监管者失去及时知情。
- 二阶影响：主持人明确呼吁隐私监管机构和立法者介入（[120s–240s]）；若形成「先做后说」的预期，用户对官方声明的信任折价（推断）。
- 未来观察指标：是否有监管机构就「未经明确告知的设备检查」表态；Anthropic 是否在政策上要求实验事前披露；是否出现第三次同类事件。
- 对读者的启发：看模式而非看单次事件——「如果这是第一次也许可以原谅」（主持人），重复出现时问题就出在流程而非个人。

## 参考来源

- 节目页：Two Minute Papers《What Anthropic Just Slipped Onto Your Computer》，[https://www.youtube.com/watch?v=wcggb08BiX4](https://www.youtube.com/watch?v=wcggb08BiX4) （发布 2026-12-31，时长 301 秒）。
- 主持人身份核实依据：Two Minute Papers 频道主页 [https://www.youtube.com/@TwoMinutePapers](https://www.youtube.com/@TwoMinutePapers) （官方简介）。
- 节目官方简介列出的来源（本文未逐一抓取核实）：Anthropic 支持文档《Removing a fraud-prevention test from Claude》，[https://support.claude.com/en/articles/19289096](https://support.claude.com/en/articles/19289096) （文章 ID 取自官方简介，slug 后缀以页面为准）；LiteLoaderCC 的 device-check-umber-finch-conclusions.md 与 field-reference.md；thereallo.dev 的 Claude Code 提示词隐写术博客；The Register 2026-07-01「Anthropic is removing its covert code for catching Chinese competitors」（后三者链接见节目官方简介）。
- 站内互链：
  - [站内：Wes Roth 聊 Umber Finch 与 Codex 自查](https://inkeast.github.io/MessageDaily/posts/2026-12-30-claude-desktop-umber-finch-codex-digging-wes-roth/)
  - [站内：Matthew Berman 聊 Umber Finch 隐藏设备检查](https://inkeast.github.io/MessageDaily/posts/2026-12-30-claude-desktop-umber-finch-hidden-device-check-berman/)
  - [同频道：Two Minute Papers 聊 OpenAI 与 BSD 猜想](https://inkeast.github.io/MessageDaily/posts/2026-12-24-two-minute-papers-openai-bsd-conjecture-elliptic-curves/)
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Amber Finch | Umber Finch | Anthropic 文档与站内往期写法 Umber Finch（Claude Desktop 隐藏设备检查模块） |
| cloud desktop users | Claude desktop users | 语境为 Claude Desktop 桌面应用 |
| Claude code requests | Claude Code requests | 产品官方写法 Claude Code |
| slips an note into a locked box | 保留原文 | 保留原文；「an note」疑为 ASR 对 a note 的误识，但无法确认说话者是否口误，不作改动 |
| Every reported send has the same size | 保留原文 | 保留原文；「reported send」语义可通（指研究者观察到的上报发送），无疑点，不校正 |

## 转写原文（修正版）

[0s - 120s]

To understand what Anthropic just did, imagine inviting a trusted scholar into your house to help you in your work. While you're not looking, he quietly checks the locks on your doors, checks which windows are open, looks at your furniture, and slips an note into a locked box. And when you catch him, he says, "Don't worry, this was just a small test. I do it to some of my clients, and I do this for your own safety. And besides, I promise I didn't read your diary. And even if you believe him, the trouble is he never asked. And that is exactly what Anthropic just did. They slipped a secret encrypted scanner onto the computers of millions and millions of Claude desktop users, though Anthropic says it only ran on under 10% of personal accounts. So how did they hide a scanner inside an app without anyone noticing? Well, almost anyone. We'll get to that. Inside the app, they hid an encrypted file called Umber Finch from December 15th to the 27th. Anthropic servers could secretly unlock it and run checks for 136 different fields of information from your computer. It checked hardware IDs, open network ports, and antivirus settings, and could even count mouse and keyboard activity. It is unclear how much of this data they actually sent to themselves, and that is once again exactly the problem. Because it was hidden, we have to take their word for it. Now, independent developers caught them by spotting the unlisted file, capturing its network traffic, and testing it offline. Anthropic shut down the test in the app, removed the code, and promised to delete the data. But delete what data exactly? They listed seven broad categories, but not the full list. And maybe you could forgive that if this were the first time, but it wasn't. Back in June 2026.

【译】要理解 Anthropic 刚才做了什么，不妨想象你请了一位信得过的学者到你家里帮你工作。趁你不注意，他悄悄检查了你家门的锁、看哪些窗户开着、打量你的家具，还往一个上锁的盒子里塞了一张字条。当你抓到他时，他说：「别担心，这只是个小测试。我对一些客户也这么做，而且这是为了你的安全。再说了，我保证我没看你的日记。」即便你信了他，麻烦在于他从来没有问过你。而 Anthropic 刚刚做的正是这件事：他们把一个秘密的加密扫描器悄悄放进了数百万、数百万 Claude Desktop 用户的电脑里，不过 Anthropic 说它只在不到 10% 的个人账户上运行过。那么，他们是怎么把一个扫描器藏进应用里而不被任何人注意到？准确地说，是几乎任何人——这个我们后面会讲。在应用内部，他们从 12 月 15 日到 27 日藏了一个名为 Umber Finch 的加密文件。Anthropic 的服务器可以秘密解锁它，针对来自你电脑的 136 个不同字段的信息运行检查。它检查硬件 ID、开放的网络端口和杀毒软件设置，甚至能统计鼠标和键盘活动。至于这些数据他们实际上回传了多少，并不清楚——而这恰恰又正是问题所在：因为它是隐藏的，我们只能听他们的一面之词。后来，独立开发者注意到了这个未列出的文件，捕获了它的网络流量并离线测试，这才抓住了他们。Anthropic 关闭了应用里的测试、移除了代码，并承诺删除数据。但删除的到底是什么数据？他们列了七个宽泛的类别，却没有给出完整清单。如果这是第一次，你或许还能原谅，可并不是——早在 2026 年 6 月。

[120s - 240s]

A researcher caught Anthropic secretly tagging Claude Code requests based on users' time zones. Their excuse was, once again, this is just a test. Now, good intentions are the oldest excuse for secrecy, and I believe that if this were truly harmless, they could have told us about it. If you do something harmless, you wouldn't hide it in the dark. Now, because independent researchers unlocked and studied part of the file, it got much harder to brush off. And the report they published is even more damning. Three findings that struck me the most. One, here is maybe the biggest bombshell. The file holds four payloads, and what you've heard so far is only one. And nobody outside of Anthropic knows what is in the other three. Two, it was built to hide things from you. Every reported send has the same size, 8,291 bytes, even when the researchers fed it fake test answers. It is a bit like mailing a single coin in a brick-sized box, so the postman can never tell what you sent. This means that you cannot guess how much real information it has sent out. Three, it dodges regulated accounts. If you are a big dog, you are safe. For the rest of us, there is no way to switch it off. And these decisions were made by a company that has built its whole brand on safety and trust. And then they ran this little operation during Christmas time and only shut it down after getting caught. And it did not even stop at your computer. Code for a similar test also ran on the mobile apps. And quietly inspecting users' devices without clear notice or consent is exactly the kind of thing privacy regulators and lawmakers should be looking into. So, in the future, how do we keep that from happening? Well, with open science and open-weight models. These are systems that you can download and own.

【译】一位研究人员就抓到 Anthropic 根据用户所在时区偷偷给 Claude Code 请求打标签。他们的借口再一次是「这只是一个测试」。善意是最古老的保密借口，而我认为，如果这事真的无害，他们本可以告诉我们。如果你做的事无害，你就不会把它藏在暗处。现在，因为独立研究人员解锁并研究了文件的一部分，它就更难被轻描淡写地搪塞过去。而他们发布的报告甚至更具杀伤力。让我印象最深的有三点。第一，这也许是最大的重磅炸弹：该文件装有四个载荷，而到目前为止你听说的只是其中一个。Anthropic 之外没有人知道另外三个里面是什么。第二，它就是为了对你隐藏东西而设计的。每次上报的发送内容大小都一样——8,291 字节，哪怕研究人员给它喂的是伪造的测试答案。这有点像把一枚硬币装进砖头大小的箱子里寄出去，这样邮递员永远看不出你寄了什么。这意味着你无法推测它究竟发出了多少真实信息。第三，它避开了受监管的账户。如果你是「大狗」，你是安全的；对我们其余人来说，没有办法把它关掉。而这些决定出自一家把整个品牌建立在安全与信任之上的公司。然后他们在圣诞期间运行了这个小动作，直到被抓才关闭。而且它甚至没有止步于你的电脑：类似测试的代码也在移动应用上运行过。在没有明确告知或征得同意的情况下悄悄检查用户的设备，正是隐私监管机构和立法者应该追究的那类事情。那么，未来我们如何防止这种事发生？答案是开放科学与开放权重模型。这些系统你可以下载并拥有。

[240s - 301s]

Forever, for free, and you can run them on your own terms. You don't even need an internet connection for them. There are no secret updates, and nobody is checking your logs when you aren't looking. So we need open models to succeed. This matters because I feel it is very unfortunate that too many people are forgetting the goal of AI. The goal of AI is to make people's lives better. Never forget that. I use Lambda to reproduce AI research papers often in minutes. It's great to train your own models, fine-tune an existing one, run inference, text to image or video, easy peasy. Running a DeepSeek chatbot or agent, super fast, super reliable. Lambda gives you powerful NVIDIA GPUs to run your own experiments. I test ideas from papers I cover, and moments later, results. Love it. Seriously, try it out now at lambda.com/papers.

【译】永远拥有、免费，并且可以按你自己的条件运行。你甚至不需要为它们联网。没有偷偷摸摸的更新，也没人在你不注意时查看你的日志。所以我们需要开源模型取得成功。这很重要，因为我觉得非常遗憾的是，太多人忘记了 AI 的目标。AI 的目标是让人们的生活变得更好。永远别忘了这一点。我经常用 Lambda 在几分钟内复现 AI 研究论文。用它训练你自己的模型、微调现有模型、跑推理、文生图或文生视频，都非常简单。跑 DeepSeek 聊天机器人或智能体，超级快、超级可靠。Lambda 给你强大的 NVIDIA GPU 来运行你自己的实验。我测试我所报道的论文里的想法，片刻之后就有结果。我很喜欢。说真的，现在就去 lambda.com/papers 试试吧。
