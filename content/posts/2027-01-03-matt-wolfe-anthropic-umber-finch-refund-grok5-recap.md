---
title: "Matt Wolfe 称 Anthropic 透支信任：Umber Finch 采集、十万美元退款与知识用途之争"
date: 2027-01-03T00:50:26+08:00
draft: false
tags: ["灰色信源", "Matt Wolfe", "Anthropic", "Claude", "OpenAI", "xAI", "AI趋势"]
categories: ["podcast-summary"]
summary: "Matt Wolfe 2027 年首期 AI 新闻回顾：主播称 Anthropic 因 Claude 桌面端 Umber Finch 采集设备信息、拒退研究员十万美元而陷入信任危机，却不掩饰对 Opus 5.6 与 Sonnet 5.6 的赞赏；节目还梳理了 SpaceX 用 Claude 蒸馏 Grok、Grok 5 测试版与每任务 4.27 美元的定价、Codex Cloud 手机开发、GPT-Ada 与 Qwen Image 3.5 等约两周动态。核心问题是：用公众数据训练出的能力，由谁决定用途；在主播看来，信任正在成为独立于模型能力的另一条竞争维度。"
---

## 先说结论

本期是 Matt Wolfe 2027 年第一期 AI 新闻回顾，覆盖约两周动态。主播称 Anthropic 正同时面对两场信任争议：Claude 桌面端的 Umber Finch 被指在用户电脑上采集设备信息，研究员 Victor Taelin 的十万美元退款请求被拒——而他随后又承认新发布的 Opus 5.6 与 Sonnet 5.6「真的非常出色」。真正的矛盾不是某个功能翻车，而是：用全网公开数据训练出的能力，由谁决定可以用来做什么。同期《纽约时报》称 SpaceX 工程师用 Claude 蒸馏 Grok，Grok 5 开启测试并以每任务 4.27 美元对标 Opus 的 15.62 美元；OpenAI 则把应用开发的入口搬到了手机上。对读者来说，值得关心的是：当模型能力与公司治理出现分裂，信任如何被计价、又如何被收回。

## 信源说明

- 频道与节目：Matt Wolfe（YouTube @mreflow），本期视频《AI News: Anthropic Really Messed This Up》，为 2027 年第一期 AI 新闻回顾；单人口播，无嘉宾，主播自称上周五停更一期、本期覆盖约两周新闻。
- 视频链接：[https://www.youtube.com/watch?v=djqWBt0TY1A](https://www.youtube.com/watch?v=djqWBt0TY1A) ；发布日期 2027 年 1 月 1 日（周五）；时长约 18.1 分钟（1088 秒）；视频无章节。
- 主持人身份：Matt Wolfe，AI 领域 YouTube 创作者，据频道官方简介核实。
- 节目官方简介所列资源（主播引用，本文未独立核实其内容）：Claude Desktop Tracking（thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic）、Umber Finch Investigation（objective-see.org/blog/blog_0x8B.html）、Offline Test Results（x.com/wildvariable01）、Anthropic's Disclosure（support.claude.com/en/articles/19289096）。
- 赞助披露：本期无赞助口播，主播未声明与所述厂商的利益关系；主播自述对 Anthropic 持明确批评立场，阅读时请注意这一倾向。
- 标题与内容：标题所指「Anthropic 真把这事搞砸了」对应 Umber Finch 采集与退款争议，集中在节目前半（约 0–600 秒），与内容相符；未见改题信息。
- 转写方式与覆盖情况：Qwen3-ASR 本地英文转写，共 10 段（[0s–120s] 至 [1080s–1088s]），全程覆盖，无空段或受损时段；个别专名转写存疑，正文以「转写为／转写待核」标注。
- 声明：本文为转写整理与归纳，所有数字与说法均归属节目与主播，本文未做独立核实。

## Umber Finch：断网 153 次查询与「少于 10% 账户」（[0s–240s]）

主播称，Anthropic 已从 Claude 桌面应用中移除名为 Umber Finch 的组件，这是过去两周最大的新闻：网传测试显示它在断网的 Windows 上仍发出 153 次查询、生成含 136 个字段的报告，但「并不知道数据是否全部回传 Anthropic」。据其引用 Anthropic 官网，收集项包括是否用 VPN、是否运行杀毒软件、硬盘是否加密、有无被远程访问、设备是否由雇主或学校管理。Anthropic 称这是为了抓批量注册转售账号的人，但主播指出他们从未告知用户——事情因有人在 Twitter 上拆解应用才曝光。主播在直播中称其为「spyware」（间谍软件），Anthropic 则称未读取聊天与文档；Claude Code 团队的 Addy Osmani（转写为 Adi Asmani，据公开报道订正）道歉称代码超出测试所需，CEO Dario Amodei 未置评，主播认为这是团队在「背锅」。据其引用 Anthropic 的说法，测试于 2026 年 12 月 15 至 27 日运行，覆盖少于 10% 的免费、Pro、Max、Ultra 桌面用户，Team 与企业账户除外，但个人账户用在工位电脑上也可能被追踪；功能现已关闭、数据称在删除。周三已有两名 Claude 用户提起集体诉讼提案。

## 十万美元退款与「谁来决定知识的用途」（[240s–480s]）

主播称，研究员 Victor Taelin 发帖表示 Anthropic 拒绝退还他十万美元：他付款是为了用 Claude 做 AI 研究，付款后 Anthropic 却改变了允许用途，研究请求一律被拒，他只要求「要么退钱，要么把我买的服务给我」。据其引用 Anthropic 2026 年 12 月 18 日的公告，从新版 Opus 起封禁预训练等研究用途，这类请求转给旧模型；公开模型的训练也被调整以限制研究能力，但「内部研究模型没有这些限制」。主播认为这正是最让人恼火之处：这些公司爬取全网训练模型，如今却由 Anthropic 决定这些知识能怎么用——「谁任命他们掌管世界知识的用途？」本周三 Dario Amodei 发帖称支持立法把 AI 研究可用算力与安全标准挂钩，主播认为这加深了「Anthropic 自认知道什么对所有人最好」的印象。随后 Anthropic 的 Lydia Hallie 回应称已私下联系、正在调查；主播引用观众 Colleen O'Brien 的评论——要靠公开羞辱公司才能获得客服——并预测今后客服多半是 AI bot。他称若 Taelin 所述属实，第一次就拒绝退款站不住脚：卖了东西、又禁止原定用途、还把钱留下。

## 骂完再夸：Opus 5.6 与 Sonnet 5.6 让主播「心情复杂」（[480s–600s]）

主播称 Anthropic 上周还发布了 Claude Opus 5.6 与 Sonnet 5.6；尽管刚表达不满，他仍称这两个模型「真的非常出色」，直言心情复杂。Sonnet 5.6 已是免费版 Claude 的默认模型，付费用户可试用 Claude 3D builds beta。主播认为 3D 相关工作仍首选 Opus：直播制作 Astrodakota 游戏（转写待核）时 3D 资产也交给 Opus，狼模型对比里 Opus 虽慢但明显更好。他让 Opus 设计的 One Piece 卡盒打印实测锁合完美、仅隔板略高；Opus 还主动做了可拖放卡组、动画预览打印效果的界面——「我只要了打印文件」。主播总结：这是他喜欢 Anthropic 的部分，但「讨厌 Anthropic 正在做的其他一切」。

## SpaceX 蒸馏 Grok 与 Grok 5 测试版（[600s–780s]）

主播引《纽约时报》报道：SpaceX 工程师秘密用 Claude 训练 Grok，手法是「蒸馏」——用「教师模型」的输出训练「学生模型」，持续一年多，被切断就换办法重来；上月 Anthropic 交涉后，SpaceX 与 Tesla 员工双双失去 Claude 访问。主播称讽刺的是，Anthropic 的 GPU 正租自 SpaceX，据其引用 Times 每月为此支付约 30 亿美元——「在给 Claude 提供服务器的公司上班，却用不了 Claude」。周四 SpaceX 上线 Grok 5 测试版，面向编码、工程与知识工作，需申请试用；主播称报道未把蒸馏与 Grok 5 直接挂钩，他不作此假设。SpaceX 自称 Grok 5 在「SpaceX 与 Tesla 的工程工作」上超过所有公开模型，主播点出测试是自家出的；Artificial Analysis 指数上 Grok 5 得 60、Astra 61、Opus 5.6 为 65，Grok 4.7 仅 34。Code Bench 4.1 图表上 Grok 5 每任务均价 4.27 美元、Opus 15.62 美元，主播想看第三方复现。

## 在 iPhone 上造 iPhone 应用：Codex Cloud（[780s–870s]）

主播称 OpenAI 让你直接在 iPhone 上构建并预览 iPhone 应用：功能在 Codex Cloud，需 ChatGPT Plus、Pro 或 Business 计划，先选云环境，电脑与 iPad 预览亦可。示例中用户输入「给我的 iOS 游戏加后空翻」，Codex 改码并回复「空中点按即可翻转」，预览里一气呵成。主播对比平时要用 Apple 的 Xcode、还需要 Mac，这里改完即试；他以父亲的百叶窗公司为例，畅想上门估价时用手机描述并试用报价小工具。限制是预览走私有链接、须登录创建者账号，真机安装仍需 Mac 与 Xcode，上架另算——但至少能验证笔记里的点子好不好玩。

## 快讯：GPT-Ada、代登录、Skydive、音频生成与 Qwen Image 3.5（[840s–960s]）

随后是快讯。OpenAI 展示新模型 GPT-Ada，经 Voyager 计划只开放给部分公司与研究组，并做了一款改编动画电影《Critters》的游戏，主播试玩称画面好但控制过于灵敏。Anthropic 测试让 Claude 保存登录并代为登录网站，默认每次登录需批准，美国区 Mac/iOS 付费用户可用，主播讽刺「偏偏选在这周公布」。Skydive 登陆 ChatGPT Windows 版，他称好玩但极耗用量。OpenAI 改进 ChatGPT 与 Codex 的声音生成，音效、音乐与立体声语音可分层，主播称「OpenAI 对标 ElevenLabs 不在我的年度宾果卡上」。阿里发布 Qwen Image 3.5，主打同图大量编辑。

## 锥桶、人形机器人与下周的 CES（[960s–1088s]）

主播称 Qwen Image 3.5 演示把蒙娜丽莎换装 500 次而笑容与手不变，还能输出透明背景图。研究者让普通 AI 模型开真车绕锥桶：GPT-6.3 Astra 在 Toyota Corolla 完成，Gemini 4 Carbon 在 Tesla 上跑了 35 分钟以上——主播称模型动辄停下思考，「不想被堵在后面，但他们终究会做到」。1X（转写为 One X）开始交付 Neo 人形机器人，首批给朋友、家人与旧金山预购用户，并推人工远程接管，主播想玩但称超预算；Tesla Optimus Gen 3 踢球则称无远程操控、全靠机载相机与计算。他并预告下周全程在 CES，长视频减少、短片很多。

## 这期节目意味着什么

对行业而言，这两周划出了一条越来越清楚的分界线：模型能力的产品竞赛（Grok 5、Opus 5.6、GPT-Ada、Qwen Image 3.5）照常加速，而信任开始成为一条独立的竞争维度——Anthropic 因采集与用途限制失去的好感，不会因为 Opus 更强就自动回来；SpaceX 与 Anthropic 之间「租算力又互相封锁」的纠缠则说明，模型、算力与数据正在变成同一张谈判桌上的筹码。主播自己「骂完再夸」的矛盾，正是普通用户处境的缩影。

对读者来说，观察指标比结论更有用：看 Anthropic 面对的集体诉讼与 Taelin 退款如何收场、Dario Amodei 是否就此表态、Grok 5 每任务 4.27 美元的价格优势能否被第三方复现、Claude 代登录这类高权限功能会不会引发第二轮隐私质疑。在「谁来决定知识用途」没有答案之前，把公司口碑与产品能力分开评估，是更稳的信息消费方式。

## 行业机制与启发

### 链条一：桌面客户端从「工具」变成「数据采集端」

- 变化/信号：Umber Finch 在断网的 Windows 上仍发出 153 次查询、生成 136 字段报告（[0s–120s]）
- 直接原因：Anthropic 称为反账号滥用，但未告知用户（[0s–120s]）
- 谁获得/失去：Anthropic 获得风控信号；免费与个人用户失去知情权；Team 与企业账户豁免（[120s–240s]）
- 二阶影响：两名用户提起集体诉讼提案、口碑受损；员工道歉而 CEO 沉默的归责结构（[120s–240s]）
- 未来观察指标：诉讼进展、Dario Amodei 是否表态、其他桌面 AI 应用是否主动披露类似收集
- 对读者的启发：判断一个 AI 客户端是否可信，看它断网时的行为和披露清单，而不是营销页（推断）

### 链条二：「对外限制、对内放开」的研究用途管制

- 变化/信号：12 月 18 日起封禁 Opus 用于预训练等研究，公开模型训练受限而内部模型不受限（[240s–360s]）
- 直接原因：控制前沿能力扩散（据公告措辞推断目的，主播未展开）
- 谁获得/失去：Anthropic 保持研究领先；外部研究者失去工具；Taelin 十万美元退款被拒（[240s–480s]）
- 二阶影响：「用公开数据训练、却限制公众使用」的公平性争论；用户要靠公开羞辱才获得客服（[240s–480s]）
- 未来观察指标：退款结果、服务条款是否修订、算力与安全标准挂钩的立法进展（[360s–480s]）
- 对读者的启发：为大额预付服务做决策时，把「用途条款可被单方变更」计入风险（推断）

### 链条三：蒸馏与算力互租构成的竞争纠缠

- 变化/信号：《纽约时报》称 SpaceX 用 Claude 蒸馏 Grok 一年多；Anthropic 租 SpaceX 算力、月付约 30 亿美元（[600s–720s]）
- 直接原因：教师模型输出是低成本的能力来源；算力稀缺使双方互相依赖
- 谁获得/失去：SpaceX 快速补强 Grok；Anthropic 失去对模型输出的控制但获得算力；两家公司员工失去 Claude 访问（[600s–720s]）
- 二阶影响：封禁变成双刃剑；Grok 5 以每任务 4.27 美元对 Opus 15.62 美元冲击编码市场（[720s–840s]）
- 未来观察指标：第三方能否复现 Code Bench 4.1 的数字；蒸馏相关条款或诉讼是否收紧
- 对读者的启发：能力可以「租」进来，供应链互赖会让封锁变成谈判筹码而非终局（推断）

### 链条四：应用开发入口向手机迁移

- 变化/信号：Codex Cloud 支持在 iPhone 上构建并预览 iOS 应用（[720s–840s]）
- 直接原因：模型能直接改码，云端提供构建与预览环境
- 谁获得/失去：小企业主与非开发者获得原型能力；Mac 与 Xcode 门槛被绕过；真机分发仍受 Apple 环节限制（[720s–840s]）
- 二阶影响：「笔记里的点子」可被快速验证，应用原型的产出成本大幅下降（推断）
- 未来观察指标：是否出现手机原生开发的现象级应用；Apple 是否调整分发或审核策略
- 对读者的启发：先验证好不好玩，再投入完整开发流程（推断）

## 参考来源

- 节目页：Matt Wolfe《AI News: Anthropic Really Messed This Up》 [https://www.youtube.com/watch?v=djqWBt0TY1A](https://www.youtube.com/watch?v=djqWBt0TY1A) （发布 2027-01-01）
- 主持人身份核实：Matt Wolfe 频道官方简介（YouTube @mreflow）
- 节目官方简介所列资源（主播引用，本文未独立核实其内容）：
  - Claude Desktop Tracking：[https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic)
  - Umber Finch Investigation：[https://objective-see.org/blog/blog_0x8B.html](https://objective-see.org/blog/blog_0x8B.html)
  - Anthropic's Disclosure：[https://support.claude.com/en/articles/19289096](https://support.claude.com/en/articles/19289096) （节目简介只给出短链，完整地址以简介为准）
- 用于订正人名拼写的公开报道：the-decoder.com、CNET、claudefolio.com 对 Addy Osmani（Anthropic Claude Code 团队）道歉帖的报道；Lydia Hallie 为 Anthropic Claude Code 团队工程师，见相关公开视频（拼写有 Haley／Hallie 两说，正文保留主播写法）。
- 站内相关文章：
  - [同频道：12/30 直播（Umber Finch 断网测试与 T3 Code 游戏）](https://inkeast.github.io/MessageDaily/posts/2026-12-30-matt-wolfe-livestream-t3-code-neural-clash-ai-youtuber-fighting-game-wolf-simulator/)
  - [站内：Wes Roth 聊 Umber Finch](https://inkeast.github.io/MessageDaily/posts/2026-12-30-claude-desktop-umber-finch-codex-digging-wes-roth/)
  - [同频道：Matt Wolfe 测 Opus 5.6 与 Sonnet 5.6](https://inkeast.github.io/MessageDaily/posts/2026-12-24-matt-wolfe-claude-opus-5-6-impress-me-tests-sonnet-astra/)
- 声明：本期为单人口播，文中所有口径均为主播在节目中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Dario Amadei | Dario Amodei | Anthropic CEO 官方拼写 Dario Amodei |
| Aster's at 61 | Astra's at 61 | OpenAI GPT-6.3 Astra（站内写法 Astra） |
| Quinn Image 3.5 | Qwen Image 3.5 | 阿里 2026-12-31 发布的 Qwen-Image-3.5（站内往期写法） |
| Eleven Labs | ElevenLabs | 公司官方写法 ElevenLabs |
| GPT Ada | GPT-Ada | OpenAI 模型官方写法 GPT-Ada（站内往期写法） |
| GPT-6 Astro | GPT-6.3 Astra | OpenAI GPT-6.3 Astra（站内写法） |
| Victor Tailin | Victor Taelin | Bend 语言作者 Victor Taelin（@VictorTaelin，公开报道拼写） |
| Victor Lydia Haley over at Anthropic | Victor. Lydia Hallie over at Anthropic | 同频道直播原话「Victor … Lydia Haley over at Anthropic」：Victor 为发帖者、Lydia Hallie 为 Anthropic 回应者；拼写据 AI Engineer 频道演讲页（Lydia Hallie, Anthropic Claude Code 团队） |
| Adi Asmani, who's on the Claude code team | Addy Osmani, who's on the Claude Code team | 公开报道（the-decoder、CNET、claudefolio）：为 Umber Finch 道歉的是 Addy Osmani，Anthropic Claude Code 团队；报道引述原话 code was broader than it needed to be，与转写 went beyond what they needed for the test 一致 |
| One X started delivering its neo humanoid robot | 1X started delivering its Neo humanoid robot | Neo 为 1X（1X Technologies）人形机器人产品，公开资料；转写 One X 为同音误写，且原句已写明 its neo humanoid robot |
| Astrodakota game | 保留原文 | 保留原文；疑为主播直播自制游戏名，未能核实拼写 |
| Code Bench 4.1 | 保留原文 | 保留原文；SpaceX 图表所示基准名，未见公开页核实 |
| Colleen O'Brien | 保留原文 | 保留原文；直播间观众名，无法核实 |

## 转写原文（修正版）

[0s - 120s]

Hey, happy New Year, everybody! Hopefully, you had an awesome Christmas. Welcome to the first AI news recap video of 2027. I actually took last Friday off, so we've got two weeks of AI news to catch up on. And well, the big story over the last couple of weeks is that everybody seems pretty pissed off at Anthropic right now. And to be honest, I'm kind of right there with them. I definitely get it. Like they got caught collecting data off of people's computers, and now there's a guy saying they won't refund them a hundred grand. But that's not all that happened in the last couple weeks. We also got Opus and Sonnet 5.6. We got Grok 5, and we got a way to build iPhone apps right from your iPhone. Lots of interesting stuff. So let's get right into it. Okay, so let's talk about Anthropic first. Anthropic just pulled something out of the Claude desktop app called Umber Finch, and well, let me show you what this thing was doing. You may have actually seen some of these posts going around over Christmas, and this is one that I actually was going through on Monday during my live stream. They ran this thing on Windows, completely disconnected from the internet, and it made 153 different queries and put together a report with 136 fields in it. Like, look how long this list is. Now we don't know that all of this actually got sent back to Anthropic, but let's actually pull up Anthropic's own website. Here's what they say they collected: whether or not you're using a VPN, whether you've got antivirus running, is your hard drive encrypted, has somebody accessed your computer remotely, is it managed by your employer or school? Like, I'm using Claude to have it help me, you know, write emails and do work on my computer. I wasn't quite expecting it to go and actually check if I was doing things like using a VPN. Now they claim they were trying to catch people creating a whole bunch of accounts and then reselling them, but the problem is they weren't telling people that they were doing this. Like we have to find out about this kind of thing because somebody.

【译】嘿，大家新年快乐！希望你们圣诞节过得超棒。欢迎来到 2027 年的第一期 AI 新闻回顾视频。上周五我确实休假了，所以我们要补上两周的 AI 新闻。嗯，过去两周的大新闻是：现在大家似乎都对 Anthropic 相当恼火。说实话，我也算是其中一员，我完全理解。他们被抓到从人们的电脑上收集数据，现在还有个人说他们不肯退给他十万美元。但这还不是过去两周发生的全部。我们还迎来了 Opus 和 Sonnet 5.6，迎来了 Grok 5，还迎来了一种直接在 iPhone 上开发 iPhone 应用的方法。有意思的东西很多，那我们直接开始吧。好，先聊聊 Anthropic。Anthropic 刚刚从 Claude 桌面应用（Claude Desktop）里撤掉了一个叫 Umber Finch 的东西，嗯，让我给你看看这东西都干了什么。你可能已经在圣诞节期间看到过一些这类帖子，这条就是我周一直播时实际翻看的。他们在完全断网的 Windows 上运行了这个东西，它发出了 153 个不同的查询，并汇总出一份包含 136 个字段的报告。看看这份清单有多长。虽然我们并不确定这些数据是否真的全都回传给了 Anthropic，但我们可以翻出 Anthropic 自己的网站。以下是他们声称收集的内容：你是否在使用 VPN、是否开着杀毒软件、硬盘是否加密、有没有人远程访问过你的电脑、电脑是否由你的雇主或学校管理。我是用 Claude 来帮我写邮件、在电脑上干活的，我可没指望它会去检查我是不是在做诸如用 VPN 这类事。他们声称这是为了抓那些批量注册账号然后转卖的人，但问题在于他们没有告诉用户他们在做这件事。就是说，这种事我们居然得靠这个方式才知道，因为有人。

[120s - 240s]

Twitter basically dissected their app. Now, on my live stream, I call this spyware, but Anthropic does claim that they didn't read your chats or your documents or what you were typing. But it is still pretty frustrating, just grabbing the data that they did grab without us knowing or really without our consent. The funny thing is, during that same live stream, I wanted to test: Can I trust these other apps as well? So I asked the models from OpenAI, Anthropic, and Google to go figure out what their apps were sending back to them. So yeah, I I had Claude check to see if Claude was spying on me. Addy Osmani, who's on the Claude Code team, actually apologized, and he says right here that the code went beyond what they needed for the test. One thing that's interesting to note is that Dario has said nothing about this. It's almost like people on the Anthropic team are getting thrown under the bus and being like the whipping boy for this a little bit, and like the person at the top is still kind of insulating themselves from any fault. But anyway, on Wednesday, two Claude users filed a proposed class action suit over this. That's still very fresh, and who knows if anything's actually going to come from that. Now, if you're actually wondering if this was running on your computer, like I was wondering the same thing. So they say it ran between December 15th and the 27th. They claim on fewer than 10% of the free, Pro, Max, and Ultra accounts that were using the desktop app. Team and enterprise accounts weren't included, but it is possible that if you used your personal account on your work computer, this could have been tracking you as well. And if you look at this, even if you find the file on your computer, that doesn't tell you whether they actually ran it on your computer or not. Now, they have since turned it off. They say they're deleting the data, and if you update your Claude desktop app, that'll actually get rid of the code. But that's not where all of the frustration with Anthropic ended this week, because also this week, a guy by the name of

【译】在 Twitter 上把他们的应用彻底解剖了。在我的直播里，我把这称为间谍软件（spyware），不过 Anthropic 确实声称他们没有读取你的聊天、文档或你输入的内容。但未经我们知晓、也谈不上征得我们同意就抓取这些数据，还是让人相当郁闷。有趣的是，就在那场直播里，我想测试一下：其他这些应用我是不是也不能信？于是我让 OpenAI、Anthropic 和 Google 的模型去查清它们各自的应用会回传什么数据。所以没错，我让 Claude 去检查 Claude 是不是在监视我。Claude Code 团队的 Addy Osmani 确实公开道歉了，他就在这里说，这段代码超出了他们测试所需的范围。值得注意的是，Dario 对此一言不发。这感觉就像是 Anthropic 团队里的人在被推出去顶包，有点成了这件事的替罪羊，而顶端的那个人仍然在设法把自己和任何责任隔离开。不过话说回来，周三，两名 Claude 用户就此提起了拟议中的集体诉讼。这事还非常新鲜，谁知道最后会不会有什么结果。如果你在想这东西有没有在你的电脑上运行过——比如我就在想同样的问题。他们说它运行的时间段是 12 月 15 日到 27 日。他们声称只涉及使用桌面应用的免费、Pro、Max 和 Ultra 账号中不到 10% 的用户。Team 和企业账号不在其中，但如果你曾在工作电脑上用个人账号登录，那它也可能一直在追踪你。还有，你就算在电脑上找到了这个文件，也说明不了他们究竟有没有在你的电脑上运行过它。现在他们已经把它关掉了。他们说正在删除数据，而且只要你更新 Claude 桌面应用，那些代码就会被清掉。但本周对 Anthropic 的怒火并没有到此为止，因为同样是在本周，有一位老兄，名叫……

[240s - 360s]

Victor Taelin posted that Anthropic refused to give him a hundred thousand dollars back. He says they paid them a hundred grand specifically to use Claude for his AI research, and that after he paid them, they changed what he was allowed to use it for. He says now all of his research prompts are getting refused, and so he actually follows up down here and basically says, "Well, can I have my money back so I can go pay somebody else to do it, or just give me the service I paid for? Either one is fine. Seems pretty reasonable to me." Now, just for a little additional context, back on December 18th, Anthropic announced that starting with the new Opus model, they're going to block people from using it to do certain types of AI research, specifically pre-training, which is where you feed a model a whole bunch of data to train in the first place. In the Claude app, these requests would generally get kicked over to an older model. And scrolling down a bit, they're actually changing how they train the models they release to the public to limit how good they get at doing some of that research. But if we scroll back up here, they say our internal research models do not have these limits, so their researchers can keep using their best models to figure out how to train the next version of Claude. But if you want to use the latest Opus to figure out how to train your own models, well, that's where they're drawing the line. And yeah, this is what's absolutely driving most people nuts. This has been one of the biggest points of frustration against Anthropic lately. Like, think about it. How many times have you Googled how to do something, and somebody on a forum from 10 years ago had the exact same problem, and then figured it out, and you got the solution? Well, these guys, you know, Anthropic, OpenAI, Google, etc., they go out and they scrape the internet, use what people have shared to train their models, and now Anthropic is saying they get to decide what we're allowed to use that knowledge for. So if you've ever posted anything on the internet at all, taught somebody how to do something, shared something you learned, anything like that, well, Anthropic probably used that information to train its model, so now other people can.

【译】Victor Taelin 发帖说 Anthropic 拒绝退给他十万美元。他说自己专门付了十万美元，用来在 AI 研究中使用 Claude，而在他付款之后，他们却更改了他被允许的用途。他说现在他所有的研究提示词都被拒绝，于是他在下面接着说：「那能不能把我的钱退给我，让我去找别人来做这件事？或者把我付费的服务提供给我也行。哪一个都可以。这要求在我看来相当合理。」再补充一点背景：早在 12 月 18 日，Anthropic 就宣布，从新的 Opus 模型开始，他们将阻止人们用它进行某些类型的 AI 研究，具体来说就是预训练（pre-training）——也就是一开始给模型喂大量数据来训练它的那个过程。在 Claude 应用里，这类请求通常会被转给更老的模型。再往下翻一点，他们实际上还在改变他们公开发布的模型的训练方式，以限制这些模型在做那类研究时的表现。但如果往上翻回这里，他们又说「我们的内部研究模型没有这些限制」，也就是说他们的研究员可以继续用他们最好的模型去研究如何训练下一版 Claude。可如果你想用最新的 Opus 来研究如何训练你自己的模型，那就是他们划下的红线了。没错，这一点绝对最让人抓狂。这是最近大家对 Anthropic 最大的不满之一。想想看：你有多少次用 Google 搜索怎么做某件事，发现十年前论坛上有人遇到过一模一样的问题，后来解决了，你也因此拿到了答案？而这些公司——你知道的，Anthropic、OpenAI、Google 等等——跑去爬取整个互联网，用人们分享的内容来训练他们的模型，现在 Anthropic 却说，这些知识能用来干什么由他们说了算。所以只要你曾在网上发过任何东西、教过别人怎么做某件事、分享过你学到的任何东西，任何这一类的事，那 Anthropic 很可能就用那些信息训练了它的模型，所以现在其他人也可以。

[360s - 480s]

Ask Anthropic for that information, but they're the ones who are now deciding how that information is allowed to be used. Yeah, that just doesn't sit right with a lot of people. I'm kind of one of them. And then on Wednesday of this week, Dario Amodei, the CEO of Anthropic, put out this post about security. And if you scroll all the way down, he says they'd support legislation tying how much computing power you can use for AI research to meeting certain security standards. And I mean, the more we're hearing from Dario, and the more we see Anthropic doing stuff like this, the more myself and most people following AI are starting to get the impression that Anthropic truly thinks they know what's best for everybody. But I mean, like, who put these guys in charge of how the world's knowledge gets used? I don't know. It's just kind of frustrating, and it's just not a great look for Anthropic. All right, now back to Victor. Lydia Hallie over at Anthropic did actually respond to him. She said she'd reached out privately, and they were looking into it. And this was actually something that I was going over on Wednesday's live stream. Somebody in the chat made a really good point, Colleen O'Brien. What a world we live in where you have to publicly shame a company to get any customer service. And it does feel like that lately, doesn't it? Because if you try to reach out to their customer support, guess what you're going to probably get? An AI bot, most likely. Now, I wouldn't be surprised if by the time you're actually seeing this, he has got his money back. And I mean, I hope he has. But still, if it went down the way he claims it did, the fact that the first answer was no is kind of BS. How do you sell somebody something, turn around and tell them they can't use it for the thing they bought it for, and then figure, well, but we still get to keep your money? I don't know. I I feel like I'm coming across really salty in today's video, but let's move on. Let's talk about some other stuff Anthropic did, and I'll try to switch more to the my optimistic version of myself. So last week, Anthropic also released Claude Opus 5.6 and.

【译】向 Anthropic 索取那些信息——可如今决定这些信息允许被如何使用的人，恰恰是他们。是啊，这让很多人心里很不舒服，我也算其中一个。然后就在本周三，Anthropic 的 CEO Dario Amodei 发布了这篇关于安全的帖子。一路往下翻，他说他们会支持立法，把你能用于 AI 研究的算力规模与是否达到某些安全标准挂钩。我是说，我们从 Dario 那里听到的越多，看到 Anthropic 做的这种事越多，我和大多数关注 AI 的人就越容易产生一种印象：Anthropic 真的认为自己知道什么对所有人最好。可是，是谁授权这些人掌管世界的知识该如何使用？我不知道。这实在让人郁闷，对 Anthropic 的形象也实在不太好看。好，回到 Victor 这件事。Anthropic 那边的 Lydia Hallie 确实回应了他。她说她已经私下联系了他，他们正在调查。这也是我周三直播时聊过的内容。聊天区有位观众说得很到位，Colleen O'Brien：「我们竟然活在一个必须公开羞辱一家公司才能获得任何客户服务的世界。」最近确实有这种感觉，不是吗？因为如果你去找他们的客服，猜猜你大概率会得到什么？很可能是一个 AI 机器人。等到你真正看到这期视频的时候，他拿回了钱我也不会惊讶。我是说，我希望他已经拿回了。但即便如此，如果事情真如他所说的那样发展，那么最初的答复是「不」这一点就有点扯淡了。你怎么能卖给别人一样东西，转头就告诉人家不能用它来做购买它的那件事，然后还想着「不过钱我们还是照收」？我真搞不懂。我感觉今天的视频里我显得特别酸，不过我们继续吧。来聊聊 Anthropic 做的其他事，我会尽量切换到那个更乐观版本的自己。所以上周，Anthropic 还发布了 Claude Opus 5.6 和……

[480s - 600s]

Sonnet 5.6, and well, yeah, I know I just got done talking about how frustrated I am with Anthropic, so I kind of hate to say this, but these models are really, really impressive. So, yeah, like really mixed feelings right now. Now, I did a whole video on these models, so I'm not going to go too deep into them. But here's the quick details: Sonnet 5.6 is now the default if you're using the free version of Claude. If you're on Pro, Max, or Ultra, you can try out the new Claude 3D builds beta. And quite honestly, Opus is still the one that I'm going to for anything 3D related. Even when I'm using Astrodakota game on my live streams, I'm still having Opus make the 3D assets. It's just really, really good at making 3D assets right now. Like here's one of the wolves I got out of Astra, and here's one that I got out of Opus. I mean, look at the difference. It did take forever. Opus was kind of slow, but I definitely like this one quite a bit better. I also had it design a holder for my one piece cards that was supposed to lock into the grid in my toolbox drawer. I actually 3D printed it, and then on Monday's live stream, we actually got to see if it actually fit. And then look at that. I've got my little card holder for all of my trading cards. So let's see if the things actually line up properly. Yeah, it locks in perfectly to my like Gridfinity system, but it's slightly too tall with the divider in there, so I need to make the divider that goes in there a little bit smaller. So that's one of the features that I really like about Anthropic, but I hate everything else Anthropic is doing. So yeah, very, very sort of mixed feelings about that right now. And then check this out. It even made this little like screen where I could grab a stack of cards and drop them in and pull the dividers out, and like it animates it all and shows me what it'll look like when it's printed. And I didn't ask for that. I just wanted the 3D print file. But I'll link up the video down below if you want to see everything else I said about Opus and get all of the details.

【译】Sonnet 5.6。嗯，是啊，我知道我刚说完自己对 Anthropic 有多恼火，所以有点不想这么说，但这些模型真的、真的非常出色。所以，是的，现在心情真的很复杂。关于这些模型我做过一整期视频，所以这里就不深入了。简单说几个要点：如果你用的是 Claude 免费版，Sonnet 5.6 现在是默认模型。如果你是 Pro、Max 或 Ultra 用户，可以试用新的 Claude 3D builds beta。而且说实话，凡是和 3D 相关的事，我还是会找 Opus。哪怕我在直播里做 Astrodakota 游戏（转写疑似）的时候，3D 素材也还是让 Opus 来做。它现在做 3D 素材真的真的很强。比如这是我用 Astra 生成的一只狼，这是我用 Opus 生成的。看看这差距。它确实花了很久，Opus 有点慢，但这只我明显喜欢得多。我还让它为我的《航海王》（One Piece）卡牌设计了一个卡盒，本来是要锁进我工具箱抽屉的格栅里的。我真把它 3D 打印出来了，然后周一直播的时候，我们终于能看到它到底合不合适。看啊，我给所有集换式卡牌准备了小卡盒。来看看这些东西是不是真能对齐。是的，它完美地卡进了我的 Gridfinity 系统，但装上隔片后稍微有点太高，所以我得把里面的隔片做得小一点。这是 Anthropic 让我真的很喜欢的一个功能，但 Anthropic 做的其他一切我都讨厌。所以，是的，现在心情非常非常复杂。再看看这个。它甚至还做了这么一个小界面，我可以抓一叠卡牌放进去、把隔片抽出来，它还会全部做成动画，展示打印出来会是什么样。这我可没要求，我只想要 3D 打印文件。如果你想看我对 Opus 的全部评价和所有细节，我把那期视频的链接放在下面了。

[600s - 720s]

I mean, at this point, the model's like two weeks old, so you've probably already heard a ton about it. So, again, I'm not going to dive more into it in this video. Go check out my full recap over at the link below. Also, this week, the New York Times reported that engineers over at SpaceX were secretly using Claude to help train Grok. They were doing what's called distillation, which is where you take the answers from one AI model and then use them to train another one. So, one AI model is what they call the teacher model, and the outputs from that one are training the student model. And according to the Times, they'd been doing this for over a year. And Anthropic would cut them off, and then they'd figure out another way to start doing it again. And then last month, after Anthropic complained to SpaceX, employees at both SpaceX and Tesla lost access to Claude. Now, when I was reading this article on Wednesday during a live stream, there was something I was trying to remember. Doesn't Anthropic rent its GPUs from SpaceX? And well, yeah, they do. Here's Anthropic announcing the deal. And according to the Times, Anthropic expects to pay SpaceX three billion dollars a month to rent that computer power. So you could be working at the company that's literally running Claude servers, and you can't use Claude at work, which fascinating. That's just fascinating. Then on Thursday, SpaceX launched the beta of Grok 5. Now, the parts of the Times stories that I've seen don't actually connect any of this to Grok 5, so I'm not going to assume that's how they built this new model. But there's some implications there. Now, this new Grok model is made for coding, engineering, and knowledge work. And well, most people don't have access yet. You have to apply to get into the beta in order to try it. But SpaceX does say it beats every publicly available model on engineering work from SpaceX and Tesla, which is, you know, a test that they came up with. Now, if you scroll down to the artificial analysis intelligence index, Grok 5 gets a 60, Astra's at 61, and Opus 5.6 is at 65. But Grok 4.

【译】我是说，到这个时候，这模型已经发布差不多两周了，所以你大概率已经听过一大堆相关消息了。所以这条视频里我同样不再深入。去下面链接看我完整的回顾吧。另外，本周《纽约时报》报道，SpaceX 的工程师一直在秘密使用 Claude 来帮助训练 Grok。他们做的这个东西叫蒸馏（distillation），也就是拿一个 AI 模型的答案去训练另一个模型。一个 AI 模型是所谓的教师模型（teacher model），它的输出用来训练学生模型（student model）。据《纽约时报》报道，他们这么干已经一年多了。Anthropic 会把他们切断，然后他们就想出别的办法重新开始。上个月，在 Anthropic 向 SpaceX 投诉之后，SpaceX 和 Tesla 两家的员工都失去了 Claude 的访问权限。我周三直播读这篇文章的时候，一直在努力回想一件事：Anthropic 的 GPU 不是租的 SpaceX 的吗？嗯，没错，确实是。这是 Anthropic 宣布这笔交易的新闻。据《纽约时报》报道，Anthropic 预计每月向 SpaceX 支付 30 亿美元来租用那些算力。也就是说，你可能就在那家实际运行着 Claude 服务器的公司上班，却在工作里用不了 Claude，这真是绝了。实在是太绝了。然后周四，SpaceX 上线了 Grok 5 的测试版。我看到的《纽约时报》报道部分并没有把这一切和 Grok 5 直接挂钩，所以我不会妄下结论说这个新模型就是这么做出来的。但这里头是有些耐人寻味之处的。这个新的 Grok 模型是为编程、工程和知识工作打造的。嗯，大多数人还没有权限，你得申请进入测试版才能试用。但 SpaceX 确实声称，它在 SpaceX 和 Tesla 的工程工作上击败了所有公开可用的模型——而这个测试，你知道的，是他们自己出的。往下翻到 Artificial Analysis Intelligence Index（Artificial Analysis 智能指数），Grok 5 得分 60，Astra 61，Opus 5.6 是 65。但 Grok 4……

[720s - 840s]

4.7 was at 34, so it's a massive jump for a Grok model. Now, what most people are probably interested in is going to be the price. So on SpaceX's chart for Code Bench 4.1, Grok 5 is right there with Astra and a few points ahead of Opus. They've got Grok averaging $4.27 per task, where Opus is $15.62. But I do want to see somebody outside of SpaceX get those same numbers because if you're using this stuff to code all day, it's a pretty big difference. All right, moving on. OpenAI made it so you can build and preview an iPhone app right from your iPhone. This is inside of Codex Cloud. Now you do need to be a ChatGPT Plus Pro or Business user, so you know one of the paid plans, and you have to select a cloud environment before you start. It works from your computer as well, and you can preview iPad apps too. So in OpenAI's example, they've got this snowboarding game, and they type in "Add backflips to my iOS game." Codex goes in, changes the code, and says, "I added a button. Tap flip in midair." And then they've got this game running in the preview. They go off the jump, tap the button, and well, there's your backflip. Normally you'd be doing this in Xcode, which is Apple software for building apps, and well, you need a Mac to run it. Here you can make a change and try it without setting any of that up. On Monday I was actually talking about my dad's shutter company, and I could see something like this being useful for a business like that. Like maybe you want a little app for pulling together an estimate while you're at somebody's house. You can describe it, tap through it, and realize you forgot a spot for the deposit. Then you just ask for it. Now there is a little bit of a catch. This gives you a preview through a private link, and you've got to be signed into the account that made it. So if you actually want to install the app on your phone, you still need a Mac with Xcode for that part. And getting it onto the App Store, well, that's a whole other process. But if you've had an app idea sitting in your notes forever, you can at least find out if it's any fun to use. All right, I know I've covered a lot.

【译】4.7 的得分是 34，所以对 Grok 模型来说这是巨大的飞跃。大多数人可能最关心的还是价格。在 SpaceX 的 Code Bench 4.1 图表上，Grok 5 和 Astra 并驾齐驱，还领先 Opus 几分。他们给出的数据是 Grok 平均每个任务 4.27 美元，而 Opus 是 15.62 美元。不过我确实希望看到 SpaceX 以外的人也跑出同样的数字，因为如果你整天都用这东西写代码，这个差距可不小。好，继续。OpenAI 现在让你可以直接在 iPhone 上构建并预览 iPhone 应用。这是在 Codex Cloud 里面实现的。你需要是 ChatGPT Plus、Pro 或 Business 用户，也就是付费计划之一，而且开始前要先选择一个云环境。它在电脑上也能用，还能预览 iPad 应用。在 OpenAI 的例子里，他们有一个滑雪板游戏，然后输入「给我的 iOS 游戏加上后空翻」。Codex 进去修改代码，然后说：「我加了一个按钮。在空中点按翻转。」接着他们让这个游戏在预览里跑了起来。冲出跳台，点一下按钮，看，后空翻就有了。正常情况下你得在 Xcode 里做这些，那是 Apple 的应用开发软件，而且得有 Mac 才能运行。在这里你可以改完直接试，什么都不用配置。周一我聊过我爸爸的百叶窗公司，我能想到这对那样一家公司会很有用。比如你在客户家里，想做个小应用来汇总一份报价。你可以描述需求、点着试用，然后发现忘了留定金的位置，接着直接开口要就行。不过有个小小的坑。它通过一个私有链接给你预览，而且你必须登录创建它的那个账号。所以如果你想把应用真正装到手机上，那一步还是得靠一台带 Xcode 的 Mac。至于上架 App Store，那就是另一整套流程了。但如果你有个应用创意在备忘录里躺了很久，你至少可以看看它用起来好不好玩。好，我知道这期已经讲了很多。

[840s - 960s]

Lot already this week. It has been kind of hectic with all of this anthropic drama going on, but I do still have eight more things I want to share with you. So let's do it all in a rapid fire. Pew pew pew pew pew pew. OpenAI showed off a new model called GPT-Ada. For now, it's only going to select companies and research groups through a program called Voyager, but they used it to make a game based on the animated film Critters, and you could download that on Mac or Windows. So I actually tried it on my live stream. I don't know. The controls are a little bit wonky. They're like over sensitive. Oh my god, it's actually really hard to control. It looks great. The controls are still a little rough. Anthropics rolling out a feature where Claude could save your logins and sign into websites for you. Here, it's checking on an order for a scarf. By default, you approve each sign in, and right now, it's in beta in the U.S. on Mac and iOS for Pro, Max, and Ultra. And yeah, the irony's not lost on me that they picked this week of all weeks to announce this specific feature. Anyway, moving on. Skydive is now in the ChatGPT app for Windows. It was previously only available for Mac. I showed you this one on Mac two weeks ago, where I was talking to my computer and it was clicking around and changing my lights for me. And honestly, it's a blast. I really, really love this thing, but also it does eat through your ChatGPT usage really, really quickly. So you got to be careful using it all the time. And while we're on ChatGPT, OpenAI improved the sound generation in ChatGPT and in Codex. You can make sound effects, music, and even speech in stereo and layer them together. So if you're already vibe coding a game, you can have it add the sound to that same project. It's on desktop and web for all paid plans right now. OpenAI taking on ElevenLabs wasn't on my bingo card for the year. Alibaba's got a new image model called Qwen Image 3.5, and it's built for making a lot of edits.

【译】这周的内容已经很多了。Anthropic 这场闹得沸沸扬扬的戏码让这一周有点忙乱，但我还有八件事想和你分享。那我们就用快速连发的方式全部讲完。Pew pew pew pew pew pew（突突突突突突）。OpenAI 展示了一个叫 GPT-Ada 的新模型。目前它只通过一个叫 Voyager 的计划开放给选定的公司和研究团队，但他们用它做了一款改编自动画电影 Critters 的游戏，你可以在 Mac 或 Windows 上下载。我在直播里实际试了试。怎么说呢，操作有点怪，太灵敏了。我的天，这真的很难操控。画面很好看，操作还是有点糙。Anthropic 正在推出一个功能，Claude 可以保存你的登录信息并替你登录网站。这里它正在查看一条围巾的订单。默认情况下每次登录都需要你批准，目前该功能在美国地区的 Mac 和 iOS 上面向 Pro、Max 和 Ultra 用户测试。是啊，他们偏偏挑了这一周、而不是别的哪一周来宣布这个特定功能，这个讽刺我不是没看出来。总之，继续。Skydive 现在登上了 Windows 版 ChatGPT 应用，之前只有 Mac 能用。两周前我在 Mac 上给你演示过，我对着电脑说话，它就到处点来点去、替我改灯光。说真的，它超好玩，我真的真的爱死这东西了，不过它消耗 ChatGPT 用量的速度也真的真的很快，所以一直用它的话可得当心。既然聊到 ChatGPT——OpenAI 改进了 ChatGPT 和 Codex 里的声音生成。你可以制作音效、音乐，甚至立体声语音，并把它们分层混在一起。所以如果你已经在用 vibe coding 的方式做游戏，可以让它给同一个项目加上声音。目前桌面端和网页端对所有付费计划开放。OpenAI 向 ElevenLabs 发起进攻，这可不在我的年度宾果清单上。阿里巴巴推出了一个新的图像模型，叫 Qwen Image 3.5，它是为了进行大量编辑而打造的。

[960s - 1080s]

To the same picture. So here, they changed the Mona Lisa's outfit 500 times, and they say her smile and her hands are supposed to stay exactly the same. It can also make images with a transparent background, which is really great for doing things like thumbnails. Researchers have been letting regular AI models drive real cars around cones in a parking lot. So GPT-6.3 Astra made it through in a Toyota Corolla, and the newer round, they put Gemini 4 Carbon in a Tesla, and this run took more than 35 minutes. These models stop to think a lot, and yeah, I don't think I'd want to be stuck behind that. But hey, they'll get it there. 1X started delivering its Neo humanoid robot. The first ones are going to friends and family with pre-orders in San Francisco. They also dropped the mode where a person could take over and control it remotely. And honestly, I want to mess around with one of these at some point, but it is a little out of my budget for the moment. And Tesla's got Optimus Gen 3 out here playing soccer. They say there's nobody controlling these remotely, and it's all running off the cameras and the computer inside the robot. I love robots. Just look at the way this thing runs. Anyway, that's what I got for you this week. I do record these on Thursdays, publish them on Fridays. So if any new news came out late Thursday night or on Friday, it'll most likely end up in next week's video. Now, I like to drink from the fire hose all week. I overwhelm myself trying to keep up with all this stuff, and then I try to distill it down to just what I think you need to know. So if you only want to watch one video a week and feel totally looped in on what's going on in the world of AI, well, that's my goal with these Friday videos. And if that's something that interests you, maybe make sure to like this video and subscribe to this channel. It'll really help make sure more videos like this show up in your YouTube feed. Anyway, once again, that's what I got for you. Thank you so much for hanging out with me and nerding out with me today. I really, really appreciate you. Next week, I'm going to be at CES all week, so there might be a little bit less long-form videos, but I'm going to be dropping a ton of shorts from CES. So look forward to a whole bunch of cool.

【译】对同一张图片进行大量编辑。比如在这里，他们把蒙娜丽莎的服装换了 500 次，而他们说她的微笑和双手应该保持完全不变。它还能生成透明背景的图片，做缩略图这类东西特别好用。研究人员一直在让普通的 AI 模型在停车场里驾驶真车绕锥桶。GPT-6.3 Astra 开着一辆丰田卡罗拉（Toyota Corolla）完成了挑战，而在新的一轮里，他们把 Gemini 4 Carbon 放进了一辆 Tesla，这次跑了超过 35 分钟。这些模型动不动就停下来思考，是啊，我可不想被堵在它后面。不过嘛，他们总会做到的。1X 开始交付它的 Neo 人形机器人了。首批将交付给朋友、家人以及旧金山的预购用户。他们还下线了由人远程接管控制机器人的模式。说实话，我也想找个时间玩玩这东西，只是暂时有点超出我的预算。Tesla 的 Optimus Gen 3 正在这里踢足球。他们说没有任何人在远程控制这些机器人，一切都靠机器人身上的摄像头和内置计算机运行。我爱机器人。就看看这东西跑动的样子。总之，这就是本周我为你准备的内容。我录这些视频是在周四，发布是在周五。所以如果有新闻是周四深夜或周五才出的，那多半会出现在下一周的视频里。我喜欢一整周都对着消防水管猛灌，把自己淹没在这些信息里拼命跟进，然后再把它们提炼成我认为你需要知道的东西。所以如果你一周只想看一个视频，就能完全掌握 AI 世界的动态，嗯，这就是我做这些周五视频的目标。如果这让你感兴趣，也许可以给这期视频点个赞、订阅这个频道。这真的能帮到忙，让更多这样的视频出现在你的 YouTube 信息流里。总之，再说一次，这就是本周的内容。非常感谢你今天陪我一起闲逛、一起宅着研究这些。我真的非常非常感谢你。下周我整周都会在 CES（消费电子展），所以长视频可能会少一点，但我会从 CES 发一大堆短视频。所以敬请期待一大堆酷。

[1080s - 1088s]

Tech coming out of CES next week. Once again, I really appreciate you. Happy New Year once again, and hopefully, I'll see you in the next one. Bye bye.

【译】科技产品将在下周从 CES 涌出。再说一次，真的非常感谢你。再次祝你新年快乐，希望下期视频见。拜拜。
