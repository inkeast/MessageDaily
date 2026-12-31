---
title: "Gemini 4「代码副本」被窃：主播称 Google 披露里缺了「权重」二字，其他前沿实验室可能早已同样失守"
date: 2026-12-31T13:09:41+08:00
draft: false
tags: ["灰色信源", "Wes Roth", "谷歌", "Gemini", "网络安全", "AI安全", "AI趋势"]
categories: ["podcast-summary"]
summary: "Google 12 月 29 日披露攻击者取得 Gemini 4 Hydrogen 与 Carbon 的「代码副本」，却未提「权重」。Wes Roth 据此梳理：Google 按 RAND 五级自评仅 SL2，而 8-K 披露义务只覆盖上市公司，OpenAI 等私人实验室无需公开；他推测 Mistral 与 Google 接连出事意味着其他实验室可能早已失守，并以密码学防护与曼哈顿计划类比论证实验室可能已发现危险的东西；若权重外泄属实，拆护栏、追平前沿与「暂停 AI」悖论随之而来。所有推测均为主播口径，本文未独立核实。"
---

## 先说结论

Google 在 12 月 29 日披露，外部攻击者取得了 Gemini 4 Hydrogen 与 Gemini 4 Carbon 的「代码副本」，Alphabet 同日以 8-K 重大网络安全事件上报——这是主播 Wes Roth 本期的起点。真正的矛盾不在「代码被偷」，而在披露列出的三件「没有发生的事」（无模型篡改、无内部人员参与、无客户/用户/训练数据被访问）之外，唯独没有一句「权重未被访问」；主播与 Andrew Curran、Zvi Mowshowitz 等人都盯着这个缺席，但权重是否被窃至今只是未经证实的传闻。读者该关心的是主播认为被低估的两条推论：一是 Google 自评仅 SL2 且作为上市公司必须披露，「第一个被发现的」未必是「第一个发生的」，OpenAI 等私人实验室并无同样的披露义务；二是若权重真的外泄，护栏与蒸馏防护都可被绕过，连「暂停 AI」的辩论也要重算。需要强调：谁干的（主播倾向中国）、其他实验室是否已失守、实验室是否已发现危险的密码学突破，全部是主播的推测，正文均按「主播认为/推测」标注，与公开事实并列、不替主播背书。

## 信源说明

- 频道与节目：Wes Roth（YouTube @WesRoth），单人新闻评论视频，标题「did someone just STEAL Gemini 4...?」，无对谈嘉宾。
- 视频链接：[https://www.youtube.com/watch?v=nawYK1_mJ4g](https://www.youtube.com/watch?v=nawYK1_mJ4g) ；发布日期 2026-12-30；时长 20.2 分钟（1212 秒）；官方章节：The Christmas Hack / Model Weights / AI Lab Security / Removing Guardrails / AI and Cryptography / AI Espionage / Who Hacked Google? / Pausing AI。
- 主持人与嘉宾身份：主播即频道主 Wes Roth，本期无嘉宾；身份按频道官方简介核实。主播自述每天使用 Google 的 Gemini 4 Neon 模型，本期为旅行途中录制。
- 赞助披露：本期无赞助口播。视频简介列出的来源为 Google 官方博客（Heather Adkins、Chris Betz 署名）、Alphabet SEC 8-K（Item 1.05）、Google Secure AI Framework、RAND《Five AI Security Levels》(RRA2849)、Gemini 4 Carbon Safety & Security Report。主播在片中引用 Andrew Curran（@AndrewCurran_）、Zvi Mowshowitz、Semgrep 创始人兼 CEO Isaac Evans 与 X 用户 Chubby 的帖文，并称其信任 Curran。
- 标题与内容是否相符：相符——全片围绕 Gemini 4 代码被窃事件展开，章节与正文一一对应；标题为疑问句，主播在片中明确表示权重是否被窃尚未确认。未发现标题被修改的迹象（无法核实 YouTube 标题修改历史）。
- 转写方式与覆盖情况：Qwen3-ASR 本地英文转写，共 11 段，覆盖 [0s–1212s] 全程，无空段或受损段；专名已按公开资料与站内既有写法校正（见 ASR 校正表）；「Chubby on X」的姓氏与「approaching our size」一处无法核实，保留原文。
- 声明：本文为转写整理与归纳，数字与说法归属节目/主播，本文未独立核实；主播的推测（中国、奥卡姆剃刀、其他实验室被入侵、密码学猜测）在正文中均标注为「主播认为/推测」。

## 「代码副本」而不是「权重」：Google 披露里缺的那个词（[0s–240s]）

Google 在 12 月 29 日披露，外部攻击者取得了两个广泛可用模型——Gemini 4 Hydrogen 与 Gemini 4 Carbon——的「代码副本」。主播称之为很多人一直担心的事，但提醒，目前并不知道入侵者是否拿到了可运行的模型，因为「代码」可以指很多东西 [0s–120s]。

值得注意的是 Google 列出的「没有发生的事」：没有模型篡改、没有内部人员参与、没有对客户、用户或训练数据的未授权访问 [0s–120s]。主播说，任何人的第一个问题都是「那权重呢？」——只要加一句「权重也未被访问」就能澄清，而这个词恰恰缺席。他引用 Andrew Curran 的帖子：Curran 认为 Google 特意用「material incident」一词，暗示这是投资者会视为重要的事；自那条帖子发出后，持续有未经证实的传闻称 Carbon 与 Hydrogen 的权重已在四天前的圣诞夜被外泄。「不是 Grinch 偷走了圣诞，而是有人偷走了 Gemini」——主播强调这还不是事实，但 Google 只需加一两个词就能说清，却没有加 [0s–120s]。

主播还注意到，Google 只说「没有迹象表明攻击者访问了我们的其他模型，包括未发布的下一代模型」——这反而像在暗示「模型本身被访问了」。Zvi Mowshowitz 和 X 用户 Chubby 的结论类似：如果确定权重没被偷就请明说，而所有报道里 Google 一次都没否认 [120s–240s]。

## SL2 的自评，与「第一个被发现的」未必是「第一个发生的」（[120s–480s]）

主播认为，比措辞更大的问题是 Google 早就预警过这一切：它谈过「模型外泄」（model exfiltration），并按 RAND 的五级 AI 安全等级给自己评为 SL2——只能挡住专业、机会型、非定向的攻击；SL3 对抗网络犯罪集团或内部威胁；SL4 面对国家支持的领先网络能力机构；之上还有 SL5。他吐槽：五级里的「二」不太对劲 [120s–360s]。

由此他判断：在所有前沿实验室里，Google 很可能网络安全最强、最可能发现这类攻击，而且作为上市公司必须披露——首次被记录并公布、可能偷走权重的网络攻击恰恰发生在它身上，「概率能有多低？」几天前 Mistral AI 也披露了类似入侵（主播承认它是开源公司、情况不同）[240s–360s]。

主播强调「这是推测」，用奥卡姆剃刀给出两种可能：安全不如 Google 的实验室此前也发生过类似入侵，要么没被发现，要么被发现了但没有披露 [240s–360s]。公开靠的是 Form 8-K，它只约束上市公司的重大网络安全事件；据主播所知，私人公司没有类似要求，OpenAI 若遇到同样的事并不需要披露 [360s–480s]。

至于权重真的被复制，主播把「有算力跑起来」排在最不值得担心的一项；更要紧的是可以微调、逆向工程、拆掉护栏，可疑生物研究、黑客攻击或宣传等限制一并失效。他提到之前关于 [abliterated 开源模型](https://inkeast.github.io/MessageDaily/posts/2026-12-25-wes-roth-abliterated-hermes-venice-guardrails/)的视频：去除护栏比想象中容易。也正是在这个背景下，主播称 Google 几天前开始为 Gemini Carbon 与 Neon 推出专门的密码分析（cryptanalysis）防护 [360s–480s]。

## 从密码学到「食谱与工厂」：主播为什么赌实验室已经发现了什么（[480s–720s]）

密码分析防护把话题引向密码学。主播称，与 Anthropic 等公司类似（站内：[Anthropic 触发密码学紧急评审小组](https://inkeast.github.io/MessageDaily/posts/2026-12-02-wes-roth-anthropic-cirg-cryptography-lattices/)），你已不能用 Gemini 做密码学研究；恐惧在于有人搞出「P = NP」之类的东西，打破支撑网站、服务乃至全球银行系统的密码学 [480s–600s]。过去几个月 AI 模型几乎解决了所有千禧年大奖问题，唯独 P 与 NP 及邻近领域没有任何发表，而所有实验室都禁止模型涉足这一领域——主播认为这与曼哈顿计划期间核裂变研究的「熄灯」如出一辙。他引述 Anthropic 数学家 Levent Alpöge（转写为 Levant；主播称其为黎曼假设证明的幕后人物）的话：「我发现了 something，担心对网络安全的影响，所以没有发表，正在通过正当渠道处理。」再加上 NSA 正强力推动转向量子-proof 加密（见站内 [AI 密码威胁重燃密码战争](https://inkeast.github.io/MessageDaily/posts/2026-12-10-ai-daily-brief-openai-anthropic-joint-statement-nsa-secret-regulation-crypto-wars/)），他的结论是「我的赌注是他们发现了什么」——某种落到错误的人手里会很危险的东西；他随即限定，这多是 educated guesses [480s–720s]。

主播称之为首例公开已知的领先 AI 公司代码被窃，但引 Semgrep 创始人兼 CEO Isaac Evans 的观点：这可能只是因为 Google 安全卓越，更容易检测到泄露 [600s–720s]。拿到权重的人可以逆向、自建版本、微调、去护栏；权重不只是通过 API 拿到的输出，「更像是拿到了食谱书和工厂」。「前沿 AI 间谍活动」不再是理论，「它已经在这里，可能已经有一阵子了」——恰逢各实验室声称接近 recursive self-improvement（递归自我改进），主播表示相信它们在这一点上是真诚的 [600s–720s]。

## 谁干的、别的实验室是否也失守、以及「暂停 AI」为什么变复杂（[720s–1212s]）

主播认为，实验室在防护上的投入「不可思议」：Anthropic 因在 Claude Desktop 上装了可视为「间谍软件」的东西遭强烈反弹（见[上一条视频](https://inkeast.github.io/MessageDaily/posts/2026-12-30-claude-desktop-umber-finch-codex-digging-wes-roth/)），在他看来目的是阻止蒸馏而非监视用户。他的结论很尖锐：若有人能直接把权重拿走，这一切就是个笑话——护栏防的是你和我问敏感问题，真正危险的人恰恰是能黑进 Google 偷权重的人 [720s–840s]。

至于谁是「偷走 AI 权重的 Grinch」，主播承认未获确认：「没有人明确说中国，但他们 kinda 在说」[720s–840s]。他引约 12 月 5 日的报道：获取各家模型推理轨迹与输出的蒸馏攻击，最近因 Anthropic 加强防蒸馏而转向 Gemini 4，几周后就出了这事 [840s–960s]。核心问题是：中国是否已拿到某家前沿实验室的当前一代权重？主播说，昨天多数人还会赌概率很低，但这件事显示可能并非如此——就像 OpenAI 谈 Hugging Face 事件时的比喻：厨房里看到两只蚂蚁，屋里肯定不止两只。因此他判断，「相当可能」中国或其他有此能力的行动者已掌握某家前沿模型的权重——Google、Anthropic、OpenAI 或全部；即便 Google 日后否认权重外泄，接连出事也不是好兆头；若 Grok AI 等其他实验室也出事，他不会震惊 [840s–1080s]。

最后是对「暂停 AI」争论的影响。主播称，Gemini 4 Carbon 的护栏与测试若被外泄就「全白费」 [960s–1200s]。他的推断是：若此事属实，幕后者已基本追平前沿；美国实验室按下停止键，会拖慢理解与建防御的速度，也会拖慢他人的进攻性应用，但无法保证对方也停 [1080s–1200s]。报道称 FBI 已介入，主播认为只是冰山一角；更让他不安的是，Google 是发现后才切断入侵者访问——说明是远程操作而非优盘拷贝，拿到的东西可能已有数百万份拷贝 [1080s–1200s]。

## 这期节目意味着什么

对行业而言，这期的真正信息量不在「Google 被黑」本身，而在它暴露的两层不对称：一层是披露措辞的不对称——上市公司只否认能确认的事，而「权重」这个最要紧的问题恰好悬空；另一层是披露义务的不对称——8-K 只约束公众公司，于是公众看到的「首例」在统计上更接近「首例被迫公开的」，而非「首例发生的」。主播引用 Isaac Evans 的检测能力论证与自己的奥卡姆剃刀，指向的是同一个判断：前沿模型权重外泄的真实基线很可能比新闻流显示的更高。至于实验室是否真的因为发现了密码学上的危险东西而集体「熄灯」，那是主播的类比与赌注，证据链只有禁令、NSA 指南和他引述的 Alpöge 片段，读者应当把它当作一个待验证的假设，而不是结论。

对读者来说，可观察的指标比立场更有用：Google 是否在后续声明里明确回答「权重是否被访问」；OpenAI、Anthropic 等私人实验室是否主动发表同类声明，或随上市进入 8-K 约束；是否出现 Gemini 4 的开源「复刻」或 abliterated 版本（这是权重外泄最硬的旁证）；蒸馏攻击的目标是否再次随领先者移动；以及 NSA 量子加密迁移指南的节奏。在这些信号落地之前，把主播的概率判断当作一种视角而非事实，是读这期节目最稳妥的方式。

## 行业机制与启发

### 链条一：安全披露的「选择性否定」如何制造信任缺口

变化/信号：Google 的披露列出三项「没有发生的事」，却没有提「权重」（[0s–240s]）。
直接原因：按主播的解读，调查未完成前只否认能确认的事，而「权重未被访问」恰恰是当时未予确认的一项（推断）。
谁获得/失去：Google 获得法律安全边际，失去公众与开发者对「模型完整性」的默认信任；竞争对手与评级机构则得到一个持续的不确定性来源。
二阶影响：行业对前沿模型的信任从「默认安全」转向「要求明示声明」，「未提即疑」成为默认读法（推断）。
未来观察指标：Google 是否发布明确针对权重的后续声明；8-K 是否修订；其他实验室是否主动声明「权重未外泄」。
对读者的启发：读安全公告先看它否定了什么、没否定什么，缺席的关键词本身就是信息。依据：[0s–240s] 主播与 Zvi Mowshowitz、Chubby 的读法。

### 链条二：8-K 披露义务的覆盖差异如何扭曲「首例」叙事

变化/信号：Google 被窃被称为主播所知首例公开的领先 AI 公司代码被窃（[600s–720s]）。
直接原因：Form 8-K 只约束上市公司的重大网络安全事件；据主播所知，私人公司无类似要求，OpenAI 遇同样事无需披露（[360s–480s]）。
谁获得/失去：上市公司承担声誉损失但获得透明度；私人实验室保留沉默选项，公众失去可见性。
二阶影响：检测能力最强、披露义务最重的公司最容易被记为「首例」，安全事件的真实分布被系统性低估（Isaac Evans 的检测论证 + 主播的奥卡姆剃刀，[240s–360s]、[600s–720s]）。
未来观察指标：OpenAI、Anthropic 的上市进程与随之而来的 8-K 义务；是否出现实验室自愿披露；州级或联邦数据泄露法规是否扩展到模型权重。
对读者的启发：把「没听说」与「没发生」分开；评估一家实验室的安全，看它的检测能力与披露激励，而不是新闻条数。

### 链条三：权重外泄为何让护栏与蒸馏防护同时失效

变化/信号：主播称 Google 开始为 Carbon 与 Neon 推出密码分析防护，并强调权重的「食谱与工厂」属性（[360s–480s]、[600s–720s]）。
直接原因：权重是可复制的参数集合；一旦复制，持有者可微调、逆向、去护栏，不再经过任何 API 层的检查（[360s–480s]）。
谁获得/失去：攻击者获得不受护栏约束的模型能力；实验室失去对模型行为的垄断与对齐投入的价值；监管失去「管住 API 就管住模型」的抓手。
二阶影响：前沿实验室的竞争壁垒从「模型能力」部分转向「模型保管」，安全等级（SL 级别）与权重的隔离方式成为估值与监管的新变量（推断）。
未来观察指标：是否出现 Gemini 4 的开源复刻或 abliterated 版本；蒸馏攻击目标是否变化；实验室是否公开 SL 等级提升计划。
对读者的启发：模型安全不再只是「实验室会不会做坏事」，而是「谁能拿到权重」；对权重保管的投资比对齐宣传更能说明一家实验室的风险判断。

### 链条四：「暂停 AI」辩论为何因权重外泄而改写

变化/信号：主播称若此事属实，幕后者已基本追平前沿（[1080s–1200s]）。
直接原因：权重外泄意味着领先优势可以被复制，单边暂停只约束暂停方。
谁获得/失去：暂停方失去理解与防御的进度，获得道义立场；不暂停方获得追赶窗口。
二阶影响：暂停论的前提——领先者能控制节奏——被削弱，政策辩论从「该不该停」转向「谁能验证对方也停了」（推断）。
未来观察指标：各大实验室对暂停倡议的表态是否提及外部泄露风险；政府是否把模型权重纳入出口管制类框架。
对读者的启发：评估任何「暂停」倡议时，先问它的执行假设是否依赖对手配合。依据：[1080s–1200s]，整条链为主播推断的展开。

## 参考来源

- 节目页：Wes Roth，did someone just STEAL Gemini 4...?（2026-12-30，20.2 分钟）[https://www.youtube.com/watch?v=nawYK1_mJ4g](https://www.youtube.com/watch?v=nawYK1_mJ4g)
- 视频简介列出的来源（主播引用；本文未独立核实其内容）：
  - Google 官方博客（Heather Adkins、Chris Betz 署名，2026-12-29）：[https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
  - Alphabet 向 SEC 提交的 Form 8-K（Item 1.05，2026-12-29）——见 SEC EDGAR，本文未附直链
  - Google Secure AI Framework（模型外泄风险章节）
  - RAND《Five AI Security Levels》(RRA2849)
  - Gemini 4 Carbon Safety & Security Report
- 片中引用的帖文与人物：Andrew Curran（X @AndrewCurran_，2026-12-29）；Zvi Mowshowitz（X @TheZvi）；Isaac Evans（Semgrep 创始人兼 CEO）；X 用户 Chubby（姓氏未核）；Levent Alpöge（Anthropic 数学家，写法依站内既有文章）。
- 站内相关文章：
  - [同频道：Claude Desktop 隐藏扫描器 Umber Finch](https://inkeast.github.io/MessageDaily/posts/2026-12-30-claude-desktop-umber-finch-codex-digging-wes-roth/)
  - [同频道：abliterated 开源模型接进常驻代理](https://inkeast.github.io/MessageDaily/posts/2026-12-25-wes-roth-abliterated-hermes-venice-guardrails/)
  - [同频道：Anthropic 触发的密码学紧急评审小组](https://inkeast.github.io/MessageDaily/posts/2026-12-02-wes-roth-anthropic-cirg-cryptography-lattices/)
  - [站内：OpenAI 与 Anthropic 联合声明与密码学风险](https://inkeast.github.io/MessageDaily/posts/2026-12-10-ai-daily-brief-openai-anthropic-joint-statement-nsa-secret-regulation-crypto-wars/)
- 文中所有嘉宾口径均为对话中的陈述，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| Gemini for hydrogen | Gemini 4 Hydrogen | Google 官方博客：Gemini 4 Hydrogen / Gemini 4 Carbon |
| Gemini for carbon | Gemini 4 Carbon | Google 官方博客 |
| both carbon and hydrogen | both Carbon and Hydrogen | 同上（模型名大写） |
| Gemini Carbon and Niano | Gemini Carbon and Neon | Gemini 4 Neon（站内写法） |
| Opus or Soul | Opus or Sol | OpenAI GPT-6.x Sol（站内写法） |
| Zvi Mashkowitz | Zvi Mowshowitz | AI 评论人 Zvi Mowshowitz（X 账号 @TheZvi） |
| Isaac Evan says | Isaac Evans says | Semgrep 创始人兼 CEO Isaac Evans |
| West Roth | Wes Roth | 频道主 Wes Roth |
| Levant, the mathematician that works with Anthropic | Levent Alpöge, the mathematician that works with Anthropic | 站内 20 篇文章一致写法：Anthropic 数学家 Levent Alpöge（黎曼假设证明相关；同频道 2026-12-22 一期转写亦有「the Riemann hypothesis proof out of Anthropic and Levent Alpöge」）；转写 Levant 为同音误写并漏掉姓氏 |
| with a cloud desktop | with Claude Desktop | 主播紧接说「I'll link that video below」，即同频道前作《Claude Desktop 的隐藏扫描器 Umber Finch》（站内 2026-12-30-claude-desktop-umber-finch-codex-digging-wes-roth）；cloud 与 Claude 同音误写 |
| Form 8K | Form 8-K | SEC 表格正式写法为 Form 8-K（Item 1.05 Material Cybersecurity Incidents） |
| material cybersecurity incidences | material cybersecurity incidents | SEC 8-K Item 1.05 标题为 Material Cybersecurity Incidents；incidences 为同音误写 |
| how many total hands are are present | how many total ants are present | 上下文为主播引 OpenAI 谈 Hugging Face 事件时的「厨房里两只蚂蚁」比喻（two ants in your kitchen）；hands 为 ants 同音误写，are are 为口吃重复 |
| Chubby on X | 保留原文 | 保留原文；X 用户昵称，姓氏未核，站内此前多篇同样按转写保留为 Chubby on X |
| approaching our size | 保留原文 | 保留原文；下文紧接 Recursive self-improvement，疑为修饰语（如 RSI / autonomous）误听，无法确认 |
| Claude Fable 5.1 | 保留原文 | 保留原文；与站内既有型号写法 Claude Fable 5.1 一致（站内 130 处），未另行核实 |

## 转写原文（修正版）

[0s - 120s]

So there are strong rumors that Google's Gemini AI models were stolen. Google disclosed it today, December twenty ninth, saying that outside attackers obtained copies of code from versions of two widely available AI models, Gemini 4 Hydrogen and Gemini 4 Carbon. Now this is of course the really scary thing that a lot of us were dreading. Some frontier AI lab develops super intelligence, and then that is stolen. Now it's important to understand that we right now we don't know if the intruders got a working copy of a Gemini model. Notice Google says that they've obtained copies of code, which could mean a lot of different things. We'll dive into that just a second. And notice they specifically said what didn't happen. They know there was no model tampering, as in the intruders didn't replace your AI model with some evil AI model. There was no insider involvement, so no spies, and there was no unauthorized access to customer, user, or training data. Now of course anybody reading this, the first question is what about the weights? Like literally, if they said also no access to the weights, like that would clear everything up. And notice that that word is missing. Andrew Curran, who very often breaks a lot of stuff that you know isn't sort of widely available, so definitely somebody that I trust, somebody that obviously has some insider knowledge or insider access knows people. You think the fact that they specifically call it a material incident implies it is something investors would consider significant. There have been sustained unverified rumors ever since this post was made that the weights for both Carbon and Hydrogen were successfully exfiltrated four days ago on Christmas Eve. So instead of the Grinch stealing Christmas, someone stole Gemini. Now again, we don't know that that's a fact, but as a lot of people at this point have already specified, it would have been very easy for Google to just add one or two words in that blog post that you just saw, saying that the weights were not.

【译】所以，有强烈的传言说 Google 的 Gemini AI 模型被窃取了。Google 今天，也就是 12 月 29 日披露了这件事，称外部攻击者获取了两个广泛可用的 AI 模型——Gemini 4 Hydrogen 和 Gemini 4 Carbon——若干版本的代码副本。当然，这正是我们很多人一直担心的那种真正可怕的事情：某个前沿 AI 实验室开发出超级智能，然后它被偷走了。现在重要的是要明白，我们目前并不知道入侵者是否拿到了可用的 Gemini 模型副本。注意 Google 说的是他们获取了"代码副本"，这可能意味着很多不同的事情。我们马上会深入探讨这一点。还要注意他们专门说明了"没有发生"什么：他们确认没有模型被篡改，也就是说入侵者没有把你的 AI 模型替换成某个邪恶的 AI 模型；没有内部人员参与，所以没有间谍；也没有未经授权访问客户、用户或训练数据的行为。当然，任何读到这份声明的人，第一个问题都是：那权重呢？说白了，如果他们说"也没有访问权重"，那一切都清楚了。注意这个词是缺失的。Andrew Curran——他经常爆出很多并不广为人知的消息，所以绝对是我信任的人，显然有内部消息或内部渠道、认识相关的人——他认为他们特意把它称为"重大事件"（material incident），就意味着这是投资者会认为重要的事情。自从这条帖子发布以来，一直有持续的、未经证实的传言，称 Carbon 和 Hydrogen 两个模型的权重已于四天前的平安夜被成功窃取外泄。所以，不是 Grinch 偷走了圣诞节，而是有人偷走了 Gemini。再强调一次，我们并不知道这是否属实，但正如很多人此时已经指出的，Google 本可以很容易地在刚才你看到的那篇博客里加上一两个词，说明权重没有被

[120s - 240s]

Access. They weren't touched. They knew it would be the first thing on everyone's mind. So please understand this is a developing story. Maybe later today we're going to see some sort of follow up. Some Google official saying, in fact, that Gemini weights are safe. When Google is talking about the different components of AI development, they talk about data, infrastructure, model, and application. And notice here they're saying there's no signs of access to the data, the training data. And they say we have seen no indication that the perpetrator accessed our other models, including the unreleased next gen models that they're working on behind the scenes. Now, boy, does that read as if the models themselves were accessed? Here's Zvi Mowshowitz saying, if we are sure that they did not steal the model weights, I would love a statement saying they definitely did not steal the model weights. Chubby on X kind of has the same conclusion. He's saying he read every article about this incident, and this is again brand new. Not once did Google deny that the weights were stolen. But interesting enough, that might not even be the biggest problem. Here's the thing: Google warned about this in advance. They've talked about model exfiltration. They've talked about how someone could hack into a cloud environment and steal a generative AI model. Google rated its own protections as SL2, so it's a system that can thwart most professional opportunistic efforts by attackers. So this is kind of like moderate efforts, non-targeted attacks. That's SL2, like you'll be protected from those. SL3 is the level they can thwart cyber crime syndicates or insider threats, right? And that's not even SL4, where it's like leading cyber capable institutions like nations, etc., or you know, state sponsored groups. And that's not even SL5. So Google rated themselves at the time as being SL2, and it was working towards SL3. Now here's the huge problem. I mean, first of all, I don't know if most people knew this, right? If you knew about this, this seems a little.

【译】访问。它们没被碰过。他们知道这会是所有人脑子里的第一个问题。所以请理解，这是一个正在发展中的故事。也许今天晚些时候我们会看到某种后续，某位 Google 官方人员出来说 Gemini 的权重实际上是安全的。Google 在谈 AI 开发的各个组成部分时，讲的是数据、基础设施、模型和应用。注意这里他们说没有访问数据——训练数据——的迹象。他们还说"我们没有发现任何迹象表明肇事者访问了我们的其他模型，包括他们在幕后开发、尚未发布的下一代模型"。天哪，这读起来不就像模型本身被访问了吗？Zvi Mowshowitz 是这么说的：如果我们确定他们没有偷走模型权重，我非常希望看到一份声明，明确说他们绝对没有偷走模型权重。Chubby（转写疑似）在 X 上也得出了基本相同的结论。他说他读了关于这次事件的每一篇文章——再说一次，这是刚刚发生的新事件——Google 一次都没有否认权重被窃。但有意思的是，这可能还不是最大的问题。关键在于：Google 事先就警告过这件事。他们谈过模型外泄（model exfiltration）。他们谈过有人可能如何入侵云环境并窃取一个生成式 AI 模型。Google 把自己的防护评级为 SL2，也就是说这是一个能阻止大多数专业攻击者机会主义行动的系统。所以这大概相当于中等强度、非针对性的攻击。这就是 SL2，你会受到保护、免受这类攻击。SL3 是能够阻止网络犯罪集团或内部威胁的等级，对吧？而这甚至还不是 SL4——SL4 是能对抗领先的网络能力机构，比如国家等等，或者你知道的，国家支持的团体。而这甚至还不是 SL5。所以 Google 当时把自己评为 SL2，并且正在向 SL3 努力。现在，巨大的问题来了。我是说，首先，我不知道大多数人是否知道这一点，对吧？如果你知道这件事，这看起来有点

[240s - 360s]

A little bit troubling, does it not? Like if you have a ranking of security from one to five, five being the best, then we're like, where's our you know Frontier AI models kept? Oh, out of two, that doesn't sound good. But here's the thing: out of all the Frontier AI labs, which one likely has the most hardened cybersecurity? It's probably Google, who is the most likely to spot an attack like this. It's probably Google. So that's the important part to understand here: that this was the first recorded and sort of announced record of a cyber attack that maybe stole models' weights. So what this means is the company that's most likely to spot one of these attacks and the one that is legally forced to disclose these attacks and is like the best and most secure company out of all the Frontier AI labs. The first ever recorded incident of this happened to that company. What is the chance of that? Now, if you're saying there's a low chance of that, maybe zero, you're probably right because just a few days prior to that, Mistral AI also said that there was a similar security breach. Now, of course, Mistral is an open-source AI company, so the situation is different. The point being is that a lot of people are showing surprise at the fact that Google, with all their security layers, that they can't stop these sort of attacks. Other people are surprised that this hasn't happened more and to others. Think of all the data centers needed that necessarily have a copy of Opus or Sol with all the staff that that must entail. So again, I'll spell it out. If you're looking at it, again, we don't know. Again, we don't know. This is a speculation, but common sense kind of thinking, Occam's razor would state that there have been other breaches of this sort before to other Frontier Labs that probably don't have the same level of security that Google has. They either went unnoticed, as in the infiltrators were able to get in, copy what they needed, and get out without anyone else noticing. That's one of the possibilities, or

【译】有点令人不安，不是吗？假如你有一个从一到五的安全评级，五是最好的，那我们就会问：我们的前沿 AI 模型存放在哪个等级？哦，满分五分里只有两分——听起来可不妙。但问题在于：在所有前沿 AI 实验室里，哪一家可能拥有最强固的网络安全？大概是 Google，而最有可能发现这类攻击的是谁？也大概是 Google。所以这才是这里需要理解的重点：这是有记录以来、而且是公开宣布的第一起可能窃取了模型权重的网络攻击。这意味着，最有可能发现这类攻击的公司、在法律上被强制披露这类攻击的公司、而且是所有前沿 AI 实验室里最好、最安全的那家公司——有史以来第一起被记录的此类事件就发生在它身上。这概率有多大？当然，如果你说概率很低，可能是零，你可能是对的，因为就在那之前几天，Mistral AI 也说发生了类似的安全入侵。当然，Mistral 是一家开源 AI 公司，所以情况不同。重点是，很多人感到惊讶的是，Google 有那么多安全层，却拦不住这类攻击。另一些人则惊讶于这种事没有更常发生、没有发生在更多其他公司身上。想想所有那些必然存有 Opus 或 Sol 副本的数据中心，以及这必然涉及的全体人员。所以我再明说一遍：如果你在看这件事——再说一次，我们不知道，真的，我们不知道。这是一种推测，但按常识思考，奥卡姆剃刀会告诉你：以前在其他前沿实验室也发生过这类入侵，只是这些实验室大概没有 Google 那样的安全水平。它们要么没被发现，也就是入侵者进得去、复制所需的东西、然后离开而没有任何人注意到。这是一种可能，或者

[360s - 480s]

Two, it was noticed, but it wasn't disclosed. The thing that disclosed this to the public was Form 8-K. That has to do with publicly traded companies, specifically material cybersecurity incidents. So that means that most of the frontier AI labs either don't have to file this if something like that happens, or if they recently became public companies, then they would have to, I assume, do this sort of stuff moving forward. As far as I'm aware, there's nothing like this for private companies. If personal user data is exposed, there may be some state requirements. But for example, OpenAI, if this exact thing happened to them, would not have to disclose it. So if the weights were indeed copied over, that is, in a word, incredibly bad for a whole host of reasons. Yes, those people, if they had the right infrastructure, the right amounts of compute, they could run that model, which is probably the least of our concerns. More importantly, they could, you know, fine-tune it, reverse-engineer it. They could take off the guardrails. So everything that makes that model, you know, not willing to do various biology research into questionable areas, the things that prevented from doing, you know, hacking attempts or spreading propaganda or whatever you can think of. In one of my previous videos, we actually took one of these ablated models, where a community took an open-source model and removed all the guardrails. It's actually easier than you might imagine because a lot of those refusals, how they're sort of trained into the model, they all have a certain signature, and just kind of like reversing that signature makes the model less likely to refuse the things that that model would be willing to talk about. Is in a word shocking. That's important to understand. It's by default the models they'll do whatever you ask to the best of their ability, and the abilities of these frontier AI models are incredible right now. So what this means, among all the other implications, is that for example, a few days ago, Google began rolling out dedicated cryptanalysis safeguards for its Gemini Carbon and Neon.

【译】第二，被发现了，但没有披露。把这件事披露给公众的是 Form 8-K。这跟上市公司有关，专门针对重大网络安全事件。这意味着大多数前沿 AI 实验室要么在发生这种事时根本不必提交这类文件，要么——如果它们最近才成为上市公司——我想今后就得做这类事情。据我所知，对私营公司没有任何类似的要求。如果个人用户数据被泄露，可能有一些州级的要求。但比如 OpenAI，如果一模一样的事发生在他们身上，他们不需要披露。所以，如果权重真的被复制走了，用一个词说，这因为一大堆原因而极其糟糕。是的，那些人如果有合适的基础设施、合适数量的算力，就能运行那个模型，而这大概是我们最不用担心的一点。更重要的是，他们可以微调它、逆向工程它。他们可以拆掉护栏。所有让那个模型不愿意做各种可疑领域生物学研究的东西、阻止它做黑客攻击或传播宣传或任何你能想到的事情的东西，都能被拆掉。在我之前的一个视频里，我们实际上就用过一个这种消融（ablated）模型——社区拿一个开源模型，移除了所有护栏。这其实比你想象的容易，因为很多拒绝行为，也就是它们被训练进模型的方式，都有某种特定的签名特征，只要反向利用那个签名特征，模型就不太会拒绝那些它原本能谈的东西。用一个词说，令人震惊。这一点很重要：默认情况下，模型会尽力做你要它做的任何事，而这些前沿 AI 模型的能力现在是非凡的。所以，在所有其他含义之外，这意味着，比如几天前 Google 开始为 Gemini Carbon 和 Neon 推出专门的密码分析防护。

[480s - 600s]

Models so similar to Anthropic and others, you are no longer able to use Gemini's models to do various cryptographic research. The fear is somebody's going to mess around and find out that P equals NP or something similar that's going to break a lot of the cryptography, a lot of the security that we have, a lot of the websites, the services that we use, global banking systems. Like a lot of the stuff runs on this idea that we understand certain math problems correctly. In last few months, various AI models pretty much beat and solved all of the Millennium Prize problems, or at least made some strong advances. One of the OpenAI model made some breakthroughs here, although it's still an open problem. You know where strangely there hasn't been any published work or any breakthroughs is this P versus NP and anything kind of in that general vicinity. At the same time, all the AI labs are like you can't use our models to do anything in this area. Now this is very similar to the Manhattan Project, the development of the atom bomb. That right around that time when everything was being developed, publication of nuclear fission and related research effectively went dark, either through self censorship by the scientists or through strict military, you know, enforcement. We've literally seen a lot of people kind of say this. Levent Alpöge, the mathematician that works with Anthropic, the one that's behind the proof of the Riemann hypothesis. I mean, he's pretty much spelled it out. He said, "I found something. I was worried about the implications for cybersecurity, and so I didn't publish it. And I'm working through the, you know, the proper channels to make sure that it's all okay. So if you have any other explanation for what's happening other than it's you know identical to what happened in the 1940s, I'd love to hear it. Right now, the NSA is strongly encouraging everyone to move to stronger quantum-proof encryption methods. At the same time, all these AI models, they're not allowed to do research in that area. I don't know. My money is on they found.

【译】模型——所以类似 Anthropic 等公司的做法，你不再能用 Gemini 的模型做各种密码学研究。人们担心的是有人乱试一通，结果发现 P = NP 或类似的东西，那会破坏大量的密码学、我们拥有的大量安全机制、大量的网站、我们使用的服务、全球银行系统。很多这类东西都建立在"我们正确理解某些数学问题"这一想法之上。过去几个月里，各种 AI 模型几乎攻克并解决了所有千禧年大奖难题（Millennium Prize problems），或至少取得了一些重大进展。OpenAI 的一个模型在这方面取得了一些突破，尽管它仍是一个未解问题。你知道，奇怪的是一直没有已发表的工作或突破的领域，正是这个 P versus NP 以及大致在这一带的问题。与此同时，所有 AI 实验室都说：你不能用我们的模型在这个领域做任何事。这非常像曼哈顿计划——原子弹的研发。就在一切都还在研发的那个时期，核裂变及相关研究的发表实际上彻底沉寂了，要么是科学家的自我审查，要么是严格的军事管制。我们确实看到很多人就是这么说的。Levent Alpöge，那位与 Anthropic 合作、站在黎曼假设证明背后的数学家——我是说，他几乎已经把它明明白白说出来了。他说："我发现了一些东西。我担心它对网络安全的影响，所以我没有发表。我正在通过正规渠道处理，确保一切没问题。"所以如果你对正在发生的事有其他解释，而不是说它与 1940 年代发生的事情如出一辙，我洗耳恭听。现在，NSA 正强烈建议所有人转向更强的抗量子加密方法。与此同时，所有这些 AI 模型都不被允许在那个领域做研究。我不知道。我赌的是他们发现了

[600s - 720s]

Something, something that could be very dangerous if the wrong people got their hands on it. So again, I understand that a lot of what I'm saying is, you know, conjecture, educated guesses. I'm sure some of you don't believe this stuff, or you have certain doubts. But to I think most people that are following this stuff, this is what people believe is happening. So Google's hack marks the first publicly known occurrence of code theft from a leading AI company. But as Isaac Evans says, he's the founder and CEO of software security firm Semgrep. He said that simply might be because Google's excellence at security means they might be more likely to detect a leak like this than the other players. So this may not be the first successful attack of this sort. This may not be the last. And these models, even though they have their safeguards, and they're connected to, you know, the Google's cloud or OpenAI, you're connected to their servers when you're using their models. You're connected to Anthropic's servers when you're using their models. Even with all of those securities and all of those guardrails, you know, these AI labs are still worried about these capabilities being used by, you know, the bad guys being used by people for, you know, truly horrible outcomes. That means that the weights being copied. Number one, those people could reverse engineer them, build their own versions of it, fine tune it, get rid of the guardrails. The weights aren't just the outputs that you can get through it. If you have the actual weights, it's like you have the recipe book and the factory that you can do a lot with it that you can't through a private model. That's where you don't have access to the weights, just to the outputs. And this is a pretty big wake up call again because Google is one of the most advanced tech companies on earth. And since we can kind of say that this idea of frontier AI espionage, it's no longer theoretical. Like it's here. It might have been here for a while, and it's happening exactly as all these AI labs are claiming, and I believe they are sincere in this. They're claiming to be approaching our size.

【译】某些东西——某些如果落入错误之人手中可能非常危险的东西。所以再说一次，我明白我说的很多内容都是推测、是有根据的猜测。我肯定你们有些人不信这些，或者有疑虑。但我认为，对大多数关注这件事的人来说，这就是大家相信正在发生的事。所以 Google 被黑标志着已知第一起从领先 AI 公司窃取代码的公开案例。但正如 Isaac Evans——软件安全公司 Semgrep 的创始人兼 CEO——所说，这可能仅仅是因为 Google 在安全方面的卓越意味着他们比其他玩家更可能检测到这样的泄露。所以这可能不是第一起成功的此类攻击。也可能不是最后一起。而这些模型，尽管有安全保障，而且它们连接着 Google 的云或 OpenAI——你使用他们的模型时就连着他们的服务器，你使用 Anthropic 的模型时就连着 Anthropic 的服务器——即便有所有这些安全措施和护栏，这些 AI 实验室仍然担心这些能力被坏人利用、被人用来造成真正可怕的后果。这就意味着，权重被复制走了。第一，那些人可以逆向工程它们、构建自己的版本、微调它、去掉护栏。权重不只是你能通过它得到的输出。如果你拥有真正的权重，就像你拥有了食谱和工厂，你能用它做很多通过私有模型做不到的事——私有模型是你无法访问权重、只能访问输出。这再次是一个相当大的警钟，因为 Google 是地球上最先进的科技公司之一。既然我们大致可以说，前沿 AI 谍报这个概念不再是理论上的了，它就在这里，它可能已经存在一段时间了，而且它的发生正如所有这些 AI 实验室所声称的那样——我相信他们在这点上是真诚的。他们声称正在接近 our size（转写疑似）。

[720s - 840s]

Recursive self-improvement. Anthropic is going to great lengths to not spill any secrets to the outside world about the capabilities of their models, or even letting other people do machine learning research through their latest models. Yes, Anthropic had a massive backlash because they were installing what could be considered spyware on anyone with Claude Desktop. I'll link that video below if you haven't seen it. But the reason they're doing that is not—I don't think it's really to spy on you necessarily. It is to prevent the people that are trying to distill those models. A lot of it is aimed specifically at players in Asia. In fact, some of their previous sort of attacks were specifically targeted if your computer was in that sort of time zone. So the amount of like effort and money and everything that's just being poured into keeping these models secure and preventing bad actors from using them for you know training their own next-generation models, like it's absolutely incredible. It's insane, and also it's a joke if people are able to just take the weights and exfiltrate them out of these frontier AI labs because all those guardrails—they'll prevent you and I from asking it, you know, slightly sensitive questions. But the people that are really the true danger are also the people with the capabilities of hacking into Google and stealing those weights. Anyways, hopefully Google will come out once they finish their you know investigations, their research. Again, this happened like December 25th, which by the way is no accident. This wasn't done to steal our Christmas spirit. This was done because it's a major national holiday. A lot of people are on shorter shifts or they're at home. If you choose any day to sort of commit an attack like this, yeah, that Christmas Eve to Christmas Day—that's maybe the best one of the year. You know, here in the states, for example. Now, by the way, if you're wondering who the Grinch is that stole potentially maybe stole these AI weights, again, that hasn't been confirmed. But you know, a lot of people—no one's saying specifically China. You know, they're not like actively saying it, but you know, they kind of are saying it.

【译】递归自我改进。Anthropic 正在不遗余力地不向外界泄露任何关于其模型能力的秘密，甚至不让其他人通过他们最新的模型做机器学习研究。是的，Anthropic 曾因为给任何使用云桌面的人安装可以被视作间谍软件的东西而遭遇了大规模反弹。如果你没看过那个视频，我会把链接放在下面。但他们这样做的原因——我认为不一定是真的要监视你。而是为了阻止那些试图蒸馏这些模型的人。其中很多是专门针对亚洲的玩家。事实上，他们之前的一些这类攻击就是专门针对你的计算机是否处于那个时区。所以，为了保护这些模型的安全、阻止恶意行为者用它们来训练自己的下一代模型而投入的努力、金钱和一切，简直令人难以置信。这很疯狂，而且如果人们能够直接把权重从这些前沿 AI 实验室里窃取外泄，那所有那些护栏就成了一个笑话——它们会阻止你我问它一些稍微敏感的问题，但真正构成危险的人，恰恰也是那些有能力黑进 Google、偷走那些权重的人。总之，希望 Google 在完成调查、研究后会出面说明。再强调一次，这大约发生在 12 月 25 日，顺便说这不是巧合。这么做不是为了偷走我们的圣诞精神。这么做是因为这是一个重要的全国性节日。很多人值缩短的班或在家。如果你要挑一个日子来实施这样的攻击，是的，平安夜到圣诞节那天——大概是全年最好的一天。比如在美国这里。那么，顺便说一句，如果你想知道那个可能、也许偷走了这些 AI 权重的 Grinch 是谁——再说一次，这尚未得到证实。但你知道，很多人——没有人明确说是中国。他们没有主动这么说，但你知道，他们某种程度上就是在这么说。

[840s - 960s]

They're like, well, China. You know, the thing is, there's been massive amounts of these distillation attacks trying to get the reasoning traces, trying to get the outputs from these models, like from Anthropic and OpenAI and foreign AI labs, and any AI lab really can use those to train their own version of a model that has a lot of the same or similar capabilities. And recently, those efforts have sharply turned towards Google's Gemini 4 instead of, for example, Anthropic because they really increased their protections against distillation. This was reported right around December 5th, right? So you have Sauron's Eye that's now instead of being focused on Anthropic shifts its gaze over to Google and Gemini 4, and within weeks, this happens. So to sum everything up, I mean, the big question right now in everyone's minds is this: Does China have access to either Google or somebody else's some frontier AI lab? Their kind of current generation, you know, the frontier AI weights. You know, I think as of yesterday, most people would bet probably they wouldn't say it's zero percent chance, but I feel like most people would guess it's low. This really shows that that might not be the case. You know, we've had this idea when OpenAI talked about the Hugging Face incident. The idea is like if you see, you know, two ants in your kitchen, if you were to guess how many total ants are present in your house, you know, it's probably not two. It's probably a lot more. So guessing that the only two that you saw were that's it, that would be foolish. And of course, later we find out that yes, these hacks are occurring frequently from different frontier AI labs. Like it was a lot more widespread than just that one incident that OpenAI disclosed. So at this point, I think it's reasonable to give it a fairly good probability that China or some other actor capable of these sort of hacks that they do in fact have access to some frontier models' weights. Maybe it's Google or Anthropic or OpenAI.

【译】他们就好像在说：嗯，中国。你知道，问题是，一直有大量的这类蒸馏攻击，试图获取推理轨迹，试图获取这些模型的输出——比如来自 Anthropic、OpenAI 和外国 AI 实验室的——而任何 AI 实验室其实都可以用这些来训练自己版本的、具备很多相同或相似能力的模型。而最近，这些努力已经急剧转向 Google 的 Gemini 4，而不是比如 Anthropic，因为 Anthropic 大大加强了针对蒸馏的防护。这大约是在 12 月 5 日左右报道的，对吧？所以原本聚焦在 Anthropic 上的 Sauron's Eye（索伦之眼）现在把目光移到了 Google 和 Gemini 4 上，而几周之内，这件事就发生了。总结一下，我是说，现在每个人心中的大问题是：中国是否已经获取了 Google 或其他某个前沿 AI 实验室的——他们某种意义上的当代前沿 AI 权重？你知道，我想截至昨天，大多数人会赌——他们大概不会说几率是零，但我觉得大多数人会猜很低。这件事真的表明情况可能并非如此。你知道，当 OpenAI 谈论 Hugging Face 事件时，我们就有过这个想法：如果你在厨房里看到两只蚂蚁，要你猜你家里总共有多少只蚂蚁，大概不会是两只，大概要多得多。所以以为只有你看到的那两只，那就太蠢了。当然，后来我们发现，是的，这些黑客攻击正在不同的前沿 AI 实验室频繁发生，比 OpenAI 披露的那一起要普遍得多。所以此时此刻，我认为给它一个相当高的概率是合理的：中国或某个其他有能力实施这类攻击的行为体，确实已经掌握了某个前沿模型的权重。可能是 Google 或 Anthropic 或 OpenAI。

[960s - 1080s]

Or all of the above, the distillation attacks tend to focus heavily on whoever's kind of like in the front, in the lead with these AI models. So there's a time where it was mainly OpenAI, then it switched a lot to Anthropic, Gemini 4. When I think it was Gemini 3 Pro or whatever came out, that had a big leap. It was focused on that, and Google dropped off a little bit. So there wasn't as much effort to distill them. They turned back to Anthropic, and now Anthropic improved a lot of the protections against the distillation attacks. And at the same time, Gemini 4 is just incredible. That sort of era of models is is absolutely excellent. Like Google's back and very much at the front of the pack, either nose to nose with everybody, or like they're definitely not lagging behind by any stretch of the imagination. Certainly, I use the Neon model on a daily basis. The two models that were stolen, they are kind of in that same ballpark of capabilities. So this is not good. And of course, you know, keep your eyes on for how things develop. But I think at this point, even if Google comes out and says that the weights weren't exfiltrated, like the fact that Mistral was affected and Google, again, those are not good signs. This is definitely not the last of these events that have happened. And you know, chances are I would not bet against them, and I would not bet against them not being the first. Like if it later comes out that similar things have happened at Grok AI and Anthropic and OpenAI, I would not be shocked. This is the chart of Gemini 4 Carbon, by the way. So it first announced on October 28th, and it was limited access for various cybersecurity and trusted partners. November 10th, Google opened it up for general access. So it's been out for six plus weeks. But notice on cybersecurity, it has exceptionally strong scores as well as all of the other benchmarks, stronger than Claude Fable 5.1. So it's without a doubt one of the frontier AI models. So with the amount of effort and delay, and you know, putting the guardrails that went into it and testing all of that, all.

【译】或者以上全部。蒸馏攻击往往高度聚焦于在 AI 模型上处于最前沿、领先的那一方。所以有一段时间主要目标是 OpenAI，后来大量转向 Anthropic，Gemini 4——我想大概是 Gemini 3 Pro 还是别的什么发布的时候，有了个大飞跃，焦点就集中在那上面，而 Google 稍微淡出了一点，针对他们的蒸馏努力就没那么多。然后又转回 Anthropic，而现在 Anthropic 大大改进了针对蒸馏攻击的防护。与此同时，Gemini 4 简直不可思议。那一代模型绝对出色。Google 回来了，而且稳稳处在第一梯队，要么和所有人并驾齐驱，要么——反正无论怎么想他们都绝对没有落后。当然，我每天都在用 Neon 模型。被窃的那两个模型，能力大致也在同一个档次。所以这可不妙。当然，请继续关注事态发展。但我认为此时此刻，即使 Google 出面说权重没有被外泄，Mistral 受影响、Google 也受影响这个事实本身——再说一次，这些不是好迹象。这绝对不是此类事件的最后一次。而且你知道，很可能我不会押注反对它们，也不会押注反对它们并非第一次。比如以后如果曝出 Grok AI、Anthropic 和 OpenAI 也发生了类似的事情，我不会震惊。顺便说一句，这是 Gemini 4 Carbon 的图表。它最早是在 10 月 28 日发布的，先是向各种网络安全和可信合作伙伴限量开放。11 月 10 日，Google 向公众全面开放。所以它已经推出六周多了。但注意在网络安全上，它的得分异常强劲，其他所有基准也很强，比 Claude Fable 5.1 更强。所以它毫无疑问是前沿 AI 模型之一。所以，投入其中的那么多努力和延迟，还有加进去的护栏以及对这一切的测试，所有

[1080s - 1200s]

That is just useless. It's a joke. If that model was exfiltrated, because now not only do you have the model, you have kind of not the recipe, but you have a lot of the pieces you need to construct other similar models that are fine-tuned, that were without guardrails. So it's not like they just got access to that model that we have. This is a lot more than that. Anyways, pay attention to what's happening here because this also kind of really affects this idea of stopping or pausing AI development. Because now, if this is true, if this has been happening, then whoever did this, the people behind this, the organizations, nations, whatever it is, have basically caught up to the frontier. So what happens if U.S. and Google and Anthropic open AI? What happens when they all push the stop button? Very, very likely, our ability to build various defenses against this, well, they would slow down our ability to understand how this stuff works. It would slow down the potential offensive applications by other people out there in the world. There's no guarantee that they would also stop. In fact, I don't think the point of stealing something like this would be to not do anything with it. Chances are they're going to take whatever they find and keep running with it, keep developing it. So the reports are that FBI is involved, which I think is just the tip of the iceberg. I would not be surprised if the entire alphabet soup of any and all shadowy government agencies that you know we've heard or haven't heard about are hoping to spin up to figure out exactly what happened here. What's scary is it doesn't sound like this was a hardware thing where somebody copied on a thumb drive and left. How Google is describing it is they at some point when they found this, they cut off the intruders' access. So it sounds like it was accessed remotely. So whatever they got from it, it could be anywhere in the world. You can have millions of copies on it. It's not like somebody with a thumb drive is hurrying off to the airport to fly it out the country or anything like that. It's out there. So yeah, I guess a Merry Christmas and a happy, happy New Year.

【译】那一切都白费了。就是个笑话。如果那个模型被外泄了，因为现在你不仅拥有了模型，你还拥有——不算食谱，但你拥有构造其他类似的、经过微调的、没有护栏的模型所需的很多组件。所以这不像是他们只是拿到了我们手上那个模型的访问权。这比那多得多。总之，密切关注这里正在发生的事，因为这也真的影响到"停止或暂停 AI 开发"这个想法。因为现在，如果这是真的，如果这种事一直在发生，那么无论谁做了这件事——背后的人、组织、国家，不管是什么——基本上已经追上了前沿。那么如果美国和 Google 和 Anthropic 和 OpenAI——如果他们都按下停止按钮会发生什么？非常非常有可能，我们构建各种防御手段的能力——嗯，他们会拖慢我们理解这些东西如何运作的能力。它会拖慢世界上其他人潜在攻击性应用的进展。但没有任何保证他们也会停下来。事实上，我不认为偷这种东西的目的会是不拿它做任何事。很可能他们会拿着找到的东西继续跑下去、继续开发。所以报道称 FBI 已经介入，我认为这只是冰山一角。如果整个"字母汤"——任何所有我们听说过或没听说过的神秘政府机构——都希望介入进来彻底查明这里发生了什么，我不会惊讶。可怕的是，这听起来不像是什么有人用 U 盘复制了东西然后离开的硬件事件。按 Google 的描述，他们在发现这件事的某个时刻切断了入侵者的访问。所以听起来是远程访问的。所以无论他们从中拿到了什么，它可能在世界任何地方。它可以有数百万份副本。这不像某个拿着 U 盘的人匆忙赶往机场把它带出境之类的情况。它已经在外面了。所以，是的，我想说圣诞快乐，新年快乐。

[1200s - 1212s]

We'll see. This is a little bit scary, but if you made this far, thank you so much for watching. I'm traveling right now, so you can see the backdrop is a little bit different. But with that said, my name is Wes Roth. Thank you so much for watching. I will see you in the next one.

【译】我们拭目以待。这事有点吓人，但如果你看到这里了，非常感谢你的观看。我现在正在旅行，所以你可以看到背景有点不一样。话虽如此，我是 Wes Roth。非常感谢你的观看。我们下一个视频见。
