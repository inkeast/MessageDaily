---
title: "OpenAI 自制演示片称 Codex 配 Physical Engineering 插件从零设计无人机 Lantern 65：四个安装孔全对上、飞控板却撞机架八处，全片无对谈、无独立实测"
date: 2026-12-19T19:58:23+08:00
draft: false
tags: ["灰色信源", "OpenAI", "Agent", "Coding", "开发者工具", "硬件工程", "无人机"]
categories: ["podcast-summary"]
summary: "OpenAI 官方频道 12 月 15 日发布五分半演示片：演示者（官方简介署名 Tony Loehr）用 Codex 加 Physical Engineering 插件，围绕 BetaFPV 0702SE II 电机与自制四层飞控板，从零画出室内四轴无人机 Lantern 65，生成 BOM、STL 与 Gerber 文件，并拿到 JLCPCB 五块板的报价。片中核心矛盾是四个安装孔全对上、板子却在八处撞到机架，凸显跨 CAD 与 PCB 的干涉检查价值。本文为转写整理：厂商自制、无对谈、无独立实测，无人机是否真能飞片中未展示。"
---

## 先说结论

OpenAI 官方频道 12 月 15 日发布了一段五分半的产品演示片：一位演示者用 Codex 加一个叫 Physical Engineering 的插件，从零设计出一架名为 Lantern 65 的室内四轴无人机——机架、四层飞控板、物料清单、Gerber 文件，一直到 JLCPCB 给五块板报价。片中真正的看点不是「AI 造了一架无人机」，而是一个具体的失败模式：四个安装孔全部对上，方形飞控板却在八处撞到机架——局部约束满足不等于整体不干涉，而这个插件的价值恰恰在于把这类跨 CAD 与 PCB 的冲突在下单前抓出来。对做硬件或做 Agent 工具链的读者，这条片子的信号是：Agent 的交付物正从代码扩展到「几何 + 电路 + 制造文件」这一整条可直接送进供应链的链条。

需要先说明的是，这是厂商自制的宣传性演示片：没有对谈、没有独立实测，全片没有起飞镜头，报价没有金额，人工介入多少次也没有交代。文中所有说法均为片中演示者与官方视频简介的陈述，本文未做独立核实。

## 信源说明

- **频道与节目**：OpenAI 官方 YouTube 频道短片《Designing a Drone from Scratch with Codex》，[https://www.youtube.com/watch?v=lmYbIq5JTno](https://www.youtube.com/watch?v=lmYbIq5JTno) ，发布于 2026-12-15 16:43 UTC（北京时间 12 月 16 日 00:43），时长 5:32。
- **形式与人物**：产品演示短片，无主持人与嘉宾对谈，全程由一位演示者旁白。音频中他未自报姓名；OpenAI 官方视频简介称演示者为 Tony Loehr（公开的 openai/community-plugins 仓库中，该插件相关的两个 PR 由同名账号 tonyloehr 提交），简介未注明其职务。正文以「演示者称」归属，不替其背书。
- **赞助披露**：片中无赞助口播；但本片本身即 OpenAI 为自家产品 Codex 及其插件制作的厂商自制内容，所有结果描述（设计是否可用、报价是否合理等）均为厂方口径，无第三方实测。
- **标题与内容**：标题与内容相符（确实是从零设计一架无人机）。官方简介给出八个章节：0:00 认识 Lantern 65、0:17 围绕电机配机架、0:56 陀螺仪接飞控、1:35 KiCad 布板与检查、2:57 找出并修复八处碰撞、3:22 整机装配、3:54 零件清单与制造文件、4:58 五块板报价与设计复盘。
- **转写方式与覆盖**：基于英文自动语音识别转写，三段 [0s–120s]、[120s–240s]、[240s–332s] 全部覆盖，无空段或受损时段。专名按官方字幕与公开资料校正：口播「O seven O two SE two」对应 BetaFPV 0702SE II 电机（厂商产品页核实）；转写「CO3V2」官方字幕作 C03 V2；口播「F four O five」即 F405 芯片；转写「fill that out」官方字幕作 fillet（倒圆角）；「seal」应为 seat（电机座）。
- **声明**：本文为转写整理与归纳，数字与说法归属片中的演示者及官方简介，本文未做独立核实；片中未展示飞行、报价金额与人工干预次数。

## 从机架到飞控板：片头四分钟里 Codex 画出了什么（[0s–240s]）

这条五分半的视频没有对谈，只有一位演示者边操作边讲解。开场他就把成品摆到镜头前：Lantern 65，一架室内四轴无人机（官方简介称机身 65 毫米），演示者说这是「我们和 Codex 还有 Physical Engineering 插件一起造出来的」。所谓从零设计，指的是机架；而难点在于，电机和自制飞控必须装进这个从零画出来的机架里。

于是设计从约束开始。演示者称他们选了 BetaFPV 的 0702SE II 电机——一种三螺丝安装的电机——并在机架上留了走线用的槽口。接下来是一句近乎口诀的指令：「先肋条、后螺孔」。Codex 把同一个电机座重复四次，再把四条机臂连成完整机架 [0s–120s]。保护罩要离旋翼足够远，演示者补充说，3D 打印件本来就该留一点公差，以免刮擦或磕碰 [0s–120s]。

飞控是第二步。演示者让 Codex 把陀螺仪通过 SPI（Serial Peripheral Interface，串行外设接口）接到 F405 芯片上：这块 STM 板是飞控，ICM 芯片是陀螺仪。他强调这种接法是「同步的实时通信」，机身一旦跑偏，飞控立刻就知道——他称这是很多无人机做姿态稳定的通行做法，其余大部分元件也都要接到飞控上 [0s–120s]。整块飞控板设计并接线完成后，演示者报了一组数字：26 个贴装元件、相当多的焊盘、4 个安装孔，这些孔要直接钻到机架上；从原理图到电路板这一步用的是 KiCad，把原理图上的每个引脚映射到芯片封装上编号好的铜焊盘 [0s–120s]。

四个安装孔当然得和机架对上。演示者称，按他们的检查与测试，有几条走线离板边太近，于是「很快解决并修好」。他顺带给这块板定性：只是一块四层 PCB，「不是世界上最复杂的东西，但很容易漏掉东西」[120s–240s]。他指着其中一条线解释：这是飞控到电机的信号连接，决定电机何时启动、用多大力。重跑检查后，全部通过 [120s–240s]。

真正的冲突出现在把板子装回机架的那一刻。演示者用 KiCad 自带的 3D 查看器在制造前查看各个元件——STM 板是飞控、ICM 是陀螺仪——然后把板子放到机架上，发现板子的边角会和机架相交，于是把角落倒圆；又注意到 PCB 边缘离座舱盖的支柱在公差上太近，便用一种叫「scalloping」（扇贝形挖除）的做法把支柱的那一部分切掉 [120s–240s]。官方视频简介把这组问题概括为「四个安装孔全对上，飞控板却在八处撞到机架」；「八处」这个数字来自简介，音频里并没有数。

## 从零件清单到打样报价：链条闭合到哪里、哪里还开着口（[120s–332s]）

冲突修完，视角拉回整机。演示者逐一列出这架无人机的全部部件：带保护笼的 C03 V2 摄像头、飞控、机架本身、一块托住电子调速器（ESC，用来驱动四个电机）的下层承载板，以及一块 1S 电池。他称，正因为是单节串联电池，就不需要 BMS（电池管理系统）和相关元件，设计得以保持简单 [120s–240s]。

设计定稿后，演示者称 Codex 可以据此生成物料清单（BOM）：里面有 STL 文件、Gerber 文件，甚至列到电机和螺丝。「你大概不想 3D 打印旋翼，别问我是怎么知道的」，他说，暗示这是踩过的坑。因为整架机是围绕便宜、容易买到的电机设计的，他称这是「开源开发的好处」；连需要采购的运动传感器型号也被明确列出，于是「造这架无人机需要的每一个零件都在清单上」[240s–332s]。

Gerber 文件的另一重作用是把制造环节解开：演示者称，这些文件既可以自己检查有没有问题，也可以拿去任选厂商下单。他们本可以用贴片机自己贴板，「但说实话我没时间」，所以选了 JLCPCB，对方给五块板报了一个「相当合理」的价格；具体金额片中没有提 [240s–332s]。

片尾演示者自己点出两处可改进的地方：旋翼保护罩偏厚，可能增加不必要的重量；另外他想「做一次仿真」。视频到此结束——整条片子没有起飞镜头，没有报价数字，也没有展示任何一次人工修改指令的过程。可查的公开信息是：插件托管在 OpenAI 的 community-plugins 仓库，简介列出从「认识 Lantern 65」到「五块板报价与设计复盘」共八个章节；仓库里由 tonyloehr 提交的两个 PR 分别在 12 月 7 日和 11 日合并，一个把 CAD 与 PCB 设计接通，一个展示 Lantern 65 跨 CAD、PCB 与仿真的「自主修改循环」。也就是说，片中「想做仿真」不是空话，但那是仓库里的另一步，不在这条视频里。

本站写过的两段 Codex 用法——[Matt Wolfe 看 GPT-6.3 Astra 时提到的 Codex 持久模式与社区的 301 个会话](https://inkeast.github.io/MessageDaily/posts/2026-12-19-matt-wolfe-gpt-63-astra-three-days-demos-offworld-busey-bench-community/)，以及 [a16z 对话里生命科学团队把 Codex 当成「一个 agent 调度很多子 agent」](https://inkeast.github.io/MessageDaily/posts/2026-11-24-a16z-openai-life-sciences-orchestra-bio-three-ds/)——场景都在代码和数据；这条片子把场景挪到了实物。

## 这期节目意味着什么

对行业而言，这条片子的信号不在无人机本身，而在 Agent 交付物的形态变了：Codex 在这里输出的不是一段代码，而是一组能直接送进制造流程的文件——STL 给 3D 打印、Gerber 给板厂、BOM 给采购——并且这些文件之间要相互对得上。片中那次「孔全对上、板子却撞机架八处」的修正，正说明了这类工作的难点：它要求同一个工具同时理解机械几何与电路布局，并在下单前把冲突暴露出来。OpenAI 把这个能力做成公开仓库里的可安装插件，而不是模型内置功能，说明它在试水「领域工作流插件」这条路线；至于插件背后有多少是模型推理、多少是预置的检查脚本，片中没有拆开。

对读者来说，看待这类演示可以用三个问题：有没有展示失败与返工（本片有，而且是很真实的那种「局部对、整体错」）；有没有独立于厂商的验证（本片没有）；人工到底介入了几次（本片没说）。把它当作「工具链方向」的信号是合理的，当作「AI 已能独立做硬件工程」的证据则过头了。

## 行业机制与启发

**链条一：约束先行的生成顺序。** 变化/信号：演示者先锁定不可变的现成零件——BetaFPV 0702SE II 电机与自制飞控板——再让 Codex 围绕它们生成机架，口令是「先肋条、后螺孔」，电机座重复四次后连成机臂 [0s–120s]。直接原因：电机的三螺丝孔位和飞控板外形是硬约束，机架几何是可变量。谁获得/失去什么：设计者获得「选件即约束」的确定性，代价是机架必须迁就现成零件。二阶影响：零件选型变成设计的第一决策，供应链可得性（便宜、易买）直接框定设计空间 [240s–332s]。未来观察指标：插件是否支持把采购库存、交期当作约束输入。对读者的启发：做任何生成式设计，先把「不能动的」列清楚，再让模型去动「能动的」（推断）。

**链条二：局部通过不等于全局通过。** 变化/信号：几条走线离板边太近被检查抓出并修正 [120s–240s]；随后板子装上机架，板角与机架相交、PCB 边缘离座舱盖柱太近 [120s–240s]；官方简介称四个孔全对上但板子撞机架八处。直接原因：板内检查规则只看走线与板边距离，装配干涉要在 CAD 里把板放回机架才看得见。谁获得/失去什么：能在下单前发现的人省掉一轮打样与打印；只做板内检查的人把代价推到实物阶段。二阶影响：跨 CAD/PCB 的干涉检查成为插件的差异点——公开仓库里对应的 PR 标题就是「Connect CAD and PCB design」（公开资料，非片中内容）。未来观察指标：第三方复现时的干涉检出率与误报率、是否覆盖运动件与线束。对读者的启发：任何「检查通过」都要追问检查的边界在哪里。

**链条三：标准化制造文件把设计与制造解开。** 变化/信号：Gerber 文件既能自检也能任选厂商下单；演示者因为没时间自己贴片而选 JLCPCB，拿到五块板的报价 [240s–332s]。直接原因：Gerber、STL、BOM 是制造业通用格式，工具只要产出这些格式就能接入现有供应链。谁获得/失去什么：小团队获得「设计—打样」直达能力；打样与贴片厂获得来自 AI 工具的新订单入口。二阶影响：打样厂可能成为插件生态里的分发节点，报价接口成为被争抢的位置（推断）。未来观察指标：插件是否内置厂商报价或下单集成。对读者的启发：评估 Agent 工具时，看它输出的是「给人看的图」还是「给机器用的文件」。

**链条四：电池选型决定系统复杂度。** 变化/信号：演示者称因为是 1S 单节电池，不需要 BMS 及相关元件，设计得以保持简单 [120s–240s]。直接原因：电池串联节数决定是否需要管理电路。谁获得/失去什么：设计者用续航与动力上限换取更少的元件与更简单的布局。二阶影响：整机零件数下降，BOM 更短、更易复制 [240s–332s]。未来观察指标：插件是否把「系统规模」当作可优化的目标而非只做几何。对读者的启发：降低系统规模本身就是一种去风险手段。

**边界与反方。** 全片没有起飞镜头、没有报价金额、没有人工干预计数；演示者自己承认保护罩偏厚、想做仿真 [240s–332s]，「别问我是怎么知道的」一句暗示有未展示的失败迭代；他所说的「开源开发的好处」，从上下文看指的是围绕开源零件生态设计，而非设计文件本身开源（推断）。这些缺口决定了本片只能作为「工具链方向」的信号，而非「AI 已能独立完成硬件工程」的证据。

## 参考来源

- 节目页：OpenAI 官方频道《Designing a Drone from Scratch with Codex》，[https://www.youtube.com/watch?v=lmYbIq5JTno](https://www.youtube.com/watch?v=lmYbIq5JTno) （发布 2026-12-15，时长 5:32；演示者姓名、章节、65 mm 机身、插件链接均取自其官方视频简介）
- Physical Engineering 插件公开仓库：[https://github.com/openai/community-plugins/tree/main/plugins/physical-engineering](https://github.com/openai/community-plugins/tree/main/plugins/physical-engineering)
- 插件相关 PR（公开资料，用于核实演示者账号与插件路线）：[https://github.com/openai/community-plugins/pull/65](https://github.com/openai/community-plugins/pull/65) 、[https://github.com/openai/community-plugins/pull/73](https://github.com/openai/community-plugins/pull/73)
- 电机型号核实：BetaFPV「0702 II Brushless Motors」产品页（列有 0702SE II 23000KV / 27000KV），[https://betafpv.com/products/0702-ii-brushless-motors](https://betafpv.com/products/0702-ii-brushless-motors)
- 站内互链：
  - Matt Wolfe 看 GPT-6.3 Astra 与 Codex 持久模式、社区 301 个 Codex 会话：[https://inkeast.github.io/MessageDaily/posts/2026-12-19-matt-wolfe-gpt-63-astra-three-days-demos-offworld-busey-bench-community/](https://inkeast.github.io/MessageDaily/posts/2026-12-19-matt-wolfe-gpt-63-astra-three-days-demos-offworld-busey-bench-community/)
  - a16z 对话 OpenAI 生命科学团队：Codex 作为「一个 agent 调度很多子 agent」的科研工作流：[https://inkeast.github.io/MessageDaily/posts/2026-11-24-a16z-openai-life-sciences-orchestra-bio-three-ds/](https://inkeast.github.io/MessageDaily/posts/2026-11-24-a16z-openai-life-sciences-orchestra-bio-three-ds/)

文中所有演示者口径均为视频中的陈述，公开资料仅用于核实姓名、型号与章节，本文未做独立核实。

## ASR 校正表

下表列出附录中已落实的机械替换项（「原文」为 ASR 转写原样，「校正」为附录采用的写法）；标「保留原文」者为无法确认的疑似错词，附录保持原样并在此说明疑点。

| 原文 | 校正 | 依据 |
| --- | --- | --- |
| JLP CB | JLCPCB | PCB 打样厂商 JLCPCB，据上下文（报价制造五块板） |
| Beta FPV's O seven O two SE two motors | BETAFPV's 0702SE II motors | OpenAI 官方 YouTube 字幕作 BETAFPV's 0702SE II motors；betafpv.com/products/0702-ii-brushless-motors 产品页列有 0702SE II 23000KV/27000KV 两档 |
| our F four O five chip | our F405 chip | 官方字幕作 the F405 chip；即 STM32F405 飞控主控 |
| repeats that seal four times | repeats that seat four times | 官方字幕作 seat（电机安装座），上下文为电机座重复四次 |
| on the chip's foot. | on the chip's footprint. | 官方字幕作 chip's footprint（芯片封装），原理图引脚映射到封装焊盘 |
| we fill that out | we fillet that out | 官方字幕作 fillet（倒圆角）；上下文为飞控板边角与机架相交 |
| this CO3V2 camera in a cage | this C03 V2 camera and a cage | 官方字幕作 C03 V2 camera and a cage |

## 转写原文（修正版）

[0s - 120s]

You ever wonder how you can build your own drone? Well, this is Lantern sixty-five, a little indoor quad that we co-built with Codex and the Physical Engineering plugin. We essentially are designed the frame of it from scratch, but the catch is that the motors and our custom flight controller actually have to fit in this design. So, in our case, we picked the BETAFPV's 0702SE II motors, which those are basically just a three screw mount motor, and we even have a little notch put together for the cable management and for wires to go through. Ribs first, screw holes last. Codex repeats that seat four times and joins the arms to make this full frame for our drone. We also want to ensure that the guards have enough clearance away from our rotors, so there's no risk of catching or other bumping when you 3D print things as well. It's good to have a little bit of tolerance in there. So, cool. Step one done quite nicely. But I did mention a custom flight controller, now, didn't I? Now we are going to ask Codex to wire the gyroscope over SPI, which is short for Serial Peripheral Interface, to our F405 chip. This STM board is our flight controller, and our ICM chip is our gyroscope. The great part about this is because it's wired in this fashion, it's synchronous real-time communication. So, if our drone gets off kilter, the flight controller will know about it instantaneously, which is how a lot of drones typically do their stability. Most of the rest of the components are going to be wired into our flight controller as well. Now we have the entire flight controller design put together and wired up, so we can get to the perimeter of the board itself that we're going to use. So we have twenty six different fitted components on here, quite a few different solder leads, but and four mounting holes as well, which we'll drill directly to the frame that we have. We're using KiCad in this case to map each schematic pin to the numbered copper pad on the chip's footprint.

【译】你有没有想过怎么自己造一架无人机？这就是 Lantern 65，一架小小的室内四轴飞行器，是我们和 Codex 加上 Physical Engineering 插件一起合作打造的。我们基本上是从零开始设计它的机架，但难点在于，电机和我们定制的飞控必须真的能装进这个设计里。所以在我们这个案例里，我们选了 BetaFPV 的 0702SE II 电机——它基本上就是一种三螺丝安装的电机，我们甚至还做了一个小缺口，用来做线缆管理、让导线穿过去。「先做加强筋，最后打螺丝孔。」Codex 把这个流程重复四次，把几条机臂连起来，组成我们无人机的完整机架。我们还想确保保护罩离旋翼有足够的间隙，这样在 3D 打印时也不会有剐蹭或其他碰撞的风险。在这里留一点公差是有好处的。好，第一步完成得相当漂亮。不过我刚才确实提到了定制飞控，对吧？现在我们要让 Codex 通过 SPI（即 Serial Peripheral Interface，串行外设接口）把陀螺仪接到我们的 STM32F405 芯片上。这块 STM 板就是我们的飞控，而这颗 ICM 芯片就是我们的陀螺仪。这样做最棒的地方在于，因为是以这种方式接线，它是同步的实时通信。所以如果我们的无人机姿态跑偏，飞控会立刻知道，很多无人机的稳定性控制通常就是这么做的。其余大部分元件也会接到我们的飞控上。现在整个飞控设计已经组装、连线完毕，于是我们可以着手处理我们要用的电路板本身的边框了。这上面有 26 个不同的贴装元件、相当多不同的焊接引线，还有四个安装孔，我们会直接把它们钻到我们已有的机架上。在这里我们用 KiCad 把原理图上的每个引脚映射到芯片封装上编号的铜焊盘。

[120s - 240s]

The four mounting holes, of course, do have to match the frame as well. A few of these traces are a little bit too close to the edge, as per our checks and tests that we have. So we're going to quickly resolve and fix that. And notice this is just a four-layer PCB board, not the most complicated thing in the world, but it is easy to miss things. What we're doing here is this trace is the signal connection between the flight controller and the motor, which basically tells it when to to fire the motor and how powerfully. So we rerun our checks here. It looks like we have passed everything. Now let us move on, and we can visualize the board itself. We're using KiCad's 3D viewer natively for this purpose, and this allows us to see the individual components before having it fabricated and manufactured. So the main thing is we have the STM board. This is the flight controller. We have the ICM, which is our gyroscope here, and then when we fit this board to our frame, we see that the corners of it are actually going to intersect with the frame. So of course we fillet that out, and we also notice that our PCB edge is a bit too close in terms of tolerance to the canopy posts. So we're going to use a tool called scalloping, and we're going to just simply cut away that part of the canopy post. Speaking of components, let's take a look at all of the components that will be included within this drone. We of course have this C03 V2 camera and a cage. We have our flight controller. We have our frame itself. We have the lower carrier, which will hold the electronic speed controller to drive all four of our motors, and we have a 1S battery. Thankfully, because it's only one series battery, we don't need a BMS or to deal with any of the associated components with that. So we can keep this design relatively simple. Speaking of design, once we do have this design done, Codex allows us to create a bill of materials or a BOM for these particular.

【译】当然，这四个安装孔也必须和机架匹配。按照我们做的检查和测试，有几条走线离板边有点太近了，所以我们打算快速把它解决、修好。注意这只是一块四层 PCB 板，不是世界上最复杂的东西，但很容易漏掉东西。我们在这里看到的是，这条走线是飞控和电机之间的信号连接，基本上就是告诉电机什么时候启动、力度多大。所以我们在这里重新跑一遍检查，看起来我们全部通过了。现在我们继续往下，可以把电路板本身可视化出来。为此我们直接使用 KiCad 的 3D 查看器，这让我们在送去加工制造之前就能看到各个元件的样子。主要的部分是：我们有 STM 板，这是飞控；我们有 ICM，就是这里的陀螺仪。然后当我们把这块板装到机架上时，发现它的边角其实会和机架相交。所以我们当然要把那部分处理掉，我们还注意到，从公差上讲，我们的 PCB 边缘离座舱罩的支柱有点太近了。所以我们要用一个叫「扇贝切边」（scalloping）的工具，干脆把座舱罩支柱的那一部分切掉。说到元件，我们来看看这架无人机里将包含的所有元件。我们当然有装在保护笼里的这个 C03 V2 摄像头；我们有飞控；我们有 机架本身；我们有下层托架，用来固定驱动四个电机的电子调速器；我们还有一块 1S 电池。谢天谢地，因为它只是一节串联的电池，我们不需要 BMS，也不用处理任何与之相关的元件。所以我们能让这个设计保持相对简单。说到设计，一旦设计完成，Codex 允许我们针对这些特定的

[240s - 332s]

Components. This includes the STL files. This includes the Gerber files. You probably don't want to 3D print your rotors. Don't ask me how I know. And that even includes the motors, the screws, and so on and so forth. Because thankfully we designed it around pretty inexpensive motors. These are very easy to procure and readily available. That's the perk of open source development, now isn't it? And we can even identify the exact motion sensor that we will need to procure as well. So the great part about this is that every single component that we need to build this drone is listed. The good part about this flight controller design as well is all of the files are represented in Gerber, which allows you to, of course, sanity check them, make sure you don't have any issues with those files. But it also lets you order the boards to be fabricated from whichever vendor you choose. We could, of course, use a pick and place machine to build that board ourselves. But I won't lie, I don't really have time to do that. So in our case, we're using JLCPCB, which gave us a pretty reasonable quote for five of these boards. A couple of things I see already that we can improve upon. Namely, I think that the rotor guards are a little bit thick, which normally isn't a problem, but I think that might add a little bit of unnecessary weight to this. I'm thinking that might be really fun to simulate this, and that is how you can use Codex along with the Physical Engineering plugin to design your own drone from scratch.

【译】元件创建一份物料清单，也就是 BOM。它包含 STL 文件，也包含 Gerber 文件。你大概不会想自己 3D 打印旋翼——别问我怎么知道的。清单里甚至还包括电机、螺丝等等。谢天谢地，我们的设计是围绕相当便宜的电机来做的，这些电机很容易采购、随处可得。这就是开源开发的好处，不是吗？我们甚至还能确定我们需要采购的到底是哪一款运动传感器。所以这样做最棒的地方在于，造这架无人机所需的每一个元件都列了出来。这个飞控设计的另一个好处是，所有文件都以 Gerber 格式呈现，这当然让你可以对它们做合理性检查，确保这些文件没有任何问题。但它也让你可以从任何你选择的厂商那里下单制造电路板。我们当然可以用贴片机自己来做这块板。但我不骗你，我真没时间做这个。所以在我们的情况下，我们用的是 JLCPCB，他们给这五块板报了一个相当合理的价格。我已经看到几个可以改进的地方了。具体来说，我觉得旋翼保护罩有点厚，这通常不是问题，但我觉得它可能会给这架无人机增加一点不必要的重量。我在想，把它仿真一下可能会非常有趣。以上就是你可以如何使用 Codex 搭配 Physical Engineering 插件，从零开始设计你自己的无人机。
