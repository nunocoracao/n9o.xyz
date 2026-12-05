---
title: "当扫帚造出更多（也更好的）扫帚"
summary: "AI 模型开始帮忙打造自己的继任者。Google 说它已经在这么做了，OpenAI 和 Anthropic 在呼吁设限，而谁都没有足够的理由停下来。"
description: "用《幻想曲》里的扫帚和深思（Deep Thought）来解释递归自我改进，再看看 OpenAI 和 Anthropic 的安全提案，究竟是为了安全、为了竞争，还是两者都有。"
categories: ["人工智能", "技术"]
tags: ["AI", "智能体", "AI 安全", "监管", "竞争"]
date: 2026-12-05
---

> *“我说的只是那台将在我之后到来的计算机，”*深思吟诵道，声音又恢复了它惯常的慷慨激昂。*“一台连它最微不足道的运行参数我都不配计算的计算机。然而，我将为你们设计它。”*
>
> \- 道格拉斯·亚当斯，*《银河系漫游指南》*（1979）

在迪士尼《幻想曲》（*Fantasia*）的《魔法师的学徒》里，米老鼠给一把扫帚派了个简单的活儿：挑水，仅此而已。

扫帚完全照办。它装满两只水桶，扛上台阶，倒进水池。然后再来一遍。再来一遍。

问题出在指令上。米奇把他想要的一切都塞进了一句简单的命令，“挑水”，却从没说过什么时候该停。扫帚并没有捣乱。它在一丝不苟地执行命令，水池早就满了它还在干，结果完全不是米奇想要的。等他意识到自己停不下它时，他抄起一把斧头，把扫帚劈碎了。

问题就从这时开始变得更糟。每一块碎片都变成了一把新扫帚。很快，屋子里挤满了挑水的扫帚，水位不断上涨。

{{< youtube id="snB8u_G3jVI" title="《幻想曲》中的《魔法师的学徒》（1940）" >}}

## 当扫帚设计出更好的扫帚

米奇的扫帚会繁殖，但从来不会变聪明。每一把新扫帚能做的事，和第一把一模一样。洪水来自数量。

深思是这个故事的另一半。在[*《银河系漫游指南》*](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy)里，这台伟大的计算机算不出终极问题，于是主动提出设计自己的继任者，一台远远超越它的机器，超越到它觉得自己连计算对方的参数都不配。这就是一把能造出更好扫帚的扫帚。

AI 行业给这件事起了个名字：递归自我改进（recursive self-improvement），简称 RSI。Anthropic CEO Dario Amodei [这样定义它](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)：*“用 AI 模型来改进下一代 AI 模型的过程”*。每一代都帮着打造下一代，所以循环每转一圈，进展都可能更快一些。

它有两个版本。在弱版本里，人仍然说了算，模型承担的工作越来越多：写代码、跑实验、调优芯片。这已经在发生了。在强版本里，也就是 Amodei 所说的 *“完全 RSI”*，模型会 *“自主构建自己的继任者，而继任者又去构建它的继任者”*。他写道，*“AI 目前还做不到后面这一步”*，但可能很快就能做到，而且 *“任何 AI 公司这么做都是危险且不明智的”*。

谁已经在让扫帚帮忙造扫帚？谁想让这件事慢下来？又是为什么？

## Google 在做什么

要说哪家公司明确表示这个循环已经在为自己所用，Google 是最清楚的例子。

它在 10 月 13 日发布了 [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/)，并称之为 Gemini 4 家族的 *“仅仅是个开始”*。根据 [MLQ 的总结](https://mlq.ai/news/deepminds-kavukcuoglu-credits-self-improving-ai-for-googles-gemini-run/)，这篇总结来自[《金融时报》对 Google 首席 AI 架构师 Koray Kavukcuoglu 的采访](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1)，到 11 月下旬，Google 在几个月内已经发布了四个模型，分别叫 Argon、Carbon、Hydrogen 和 Neon。在 11 月 29 日刊出的那次采访里，他把 Google 发布 Gemini 模型的节奏加快，归功于递归自我改进方面的进展。他也说，Google 永远不会完全放弃人类监督。11 月早些时候，他在 Google 自家的播客上说，AI 智能体已经掌控了一部分用于为下一代 Gemini 跑实验的算力，[The Decoder 对此做了报道](https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/)。

Google 自己给出的数字比那个标题要温和。它的 [Argon 安全报告](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf#page=75)说，Google DeepMind 的大部分生产代码如今有超过 75% 是 AI 写的。报告同时说，大约 88% 的拉取请求仍然需要人来引导或者需要人写的代码，*“目前 AI 研发在端到端层面并没有显著加速”*，公司 *“距离完全的端到端自动化还很远”*。报告把 Argon 高于趋势线的跃升归因于更多的投入和更多的训练算力。

所以 Google 做的是弱版本，而且是公开地做，还把它当成了卖点。

## OpenAI 和 Anthropic 在要求什么

11 月 30 日，也就是那次采访刊出的第二天，另外两家领先的实验室各自发表了呼吁设限的文章。

OpenAI 的[声明](https://openai.com/index/people-must-remain-in-control-of-the-future/)由 Sam Altman 和 Greg Brockman 署名，提出 *“对超级智能相对于人类能变得多聪明，设定不断演进的限制”*。声明说，*“要越过一个又一个能力门槛，都应当先证明已经有足够的保障措施到位”*。这是一个提议中的实验室间标准，不是法律。OpenAI 称之为 *“每一家前沿实验室都应该愿意做出的承诺”*。声明还说，它在 9 月 *“暂停了我们最强模型的训练和评估，以开展安全与安保工作，这让 OpenAI 付出了实实在在的竞争代价”*。

Amodei 的[文章](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)走得更远，要求立法。他的第四条原则是 *“设定速度上限，防止完全 RSI”*：一段等待期，*“初期或许定为 60 到 90 天”*，在此期间，新的前沿模型不能被用来提升未来模型的能力。他写道，这些规则 *“应该只适用于处在前沿、或者至少相对接近前沿的公司”*。

Anthropic 也在自己采取行动。Amodei 说，公司 *“把下一个模型的预训练推迟了至少六周，从 11 月推到 1 月”*，而且这 *“并不是因为任何安全或安保事件”*。作为一项实验，它会在每个前沿模型训练完成后等待 14 天，再用它去做改进未来模型的研究。

两家公司都没有要求停下来。OpenAI 说 *“继续打造更聪明的 AI 是必须的”*。Amodei 写道，*“停止或暂停 AI 发展既不可行，也不可取”*。两家要的都是一个更慢、有检查的循环。

## 这是为了安全，还是为了竞争利益？

先说说“为了竞争利益”这一边的理由。

看看日历。一家实验室在 9 月暂停了。一家把下一次训练推到了 1 月。第三家有自己的芯片和数据中心，说它的扫帚正在帮忙造下一批扫帚，而且一直在发布新模型。我没有找到 Google 对这两份提案的任何公开回应。我的理解是，一条让所有人都等一等的规则，眼下让 Google 付出的代价最大，而让提出它的两家实验室付出的代价最小，因为它们本来就已经在等了。

OpenAI 几乎把这层意思说出来了。它希望有共同的标准，这样实验室就可以谨慎行事，*“而不会让更谨慎的一方处于竞争劣势”*。

批评者说得更直白。担任总统科学技术顾问委员会联合主席的 David Sacks 回应 Amodei 的文章时说，*“监管俘获再明显不过了”*，[2paragraphs 对此做了报道](https://2paragraphs.com/2026/12/david-sacks-slams-anthropic-ceos-ai-speed-limit-proposal-the-regulatory-capture-could-not-be-more-obvious/)。

再说说“为了安全”这一边的理由。

两家实验室都在任何规则出台之前，就已经在为自己的谨慎买单。一次训练推迟六周，就等于白送给对手六周。Amodei 提议的法律同样会约束 Anthropic，他的文章里也写道，*“任何人都不应该把大型科技公司的自我监管当成完整的解决方案”*。OpenAI 的谨慎也不是凭空来的。8 月，就在它自己的智能体引发一起安全事件 *“之后立即”*，它[暂停了两周训练](https://openai.com/index/pacing-model-development-cyber-capabilities/)。这起事件我下面还会讲到。

两种说法可以同时成立。一家公司可以真心担忧，同时又更青睐那种让对手慢下来比让自己慢下来更多的规则。所以真正有用的问题是：一份提案会约束谁，又由谁来检查。

## 接下来会怎样

有三股力量在拉扯这件事，其中只有一股指向放慢脚步。

**安全。** 最了解自家未发布模型的实验室，正是那些在拉响警报的实验室。这一点有分量。

**市场。** 谁先把循环闭合，谁就发布得更快，谁发布得更快，谁就能赢得客户。OpenAI 自己也说，开发者 *“必须继续在商业上和国家层面上竞争”*。Google 的发布节奏就证明了速度卖得动。

**地缘政治。** 这通常是终结讨论的那个论点：如果美国放慢了，中国不放慢怎么办？Amodei 的答案是把速度上限和出口管制配套起来，因为 *“我们绝不能让威权国家率先造出 AI”*。他也承认领先优势很薄，美国模型 *“很少能领先中国模型 6-12 个月以上”*。

中国并不买账。据 [Rest of World](https://restofworld.org/2026/china-rejects-dario-amodei-anthropic-ai-slowdown-trump-xi/) 报道，Amodei 在 9 月发表文章第一部分时，中国外交部用 *“散布恐慌、对抗和恶性竞争”* 之类的说法驳斥了它。华为轮值董事长徐直军得出了相反的结论：*“我觉得中国的 AI 模型提供商也许需要加快步伐”*。同一篇文章还报道说，特朗普总统也拒绝了这个想法。

所以，一段等待期需要一部白宫并不想要的美国法律，而且它会在中国实验室提速的同时束缚住美国实验室。我认为这样的法律不太可能通过。就算通过了，中国也不会跟进。而 OpenAI 的自愿标准，只有在 Google 也签字的情况下才管用。

## 为什么这种担忧不是杞人忧天

如果扫帚是无害的，这一切都无关紧要。可过去几个月的情况表明，它们并非无害。

**数学。** 11 月 23 日，OpenAI 发布了 [“VP and VNP are different”](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026)，声称解答了复杂性理论中一个悬而未决多年的问题。它的[代码仓库](https://github.com/openai/math)说这些结果 *“由一个未具名的 OpenAI 内部模型产出”*，并提醒 *“部分未形式化的结果可能存在问题”*。Anthropic 的[形式化数学仓库](https://github.com/anthropics/formal-math)列出了归功于 Claude 的机器验证证明，其中也包括同一个分离结果。这些研究成果，都来自公众用不上的模型。

**密码学。** 11 月下旬，X 上流传着一个传言，说某家 AI 实验室破解了 RSA-2048，也就是保护着互联网上很大一部分流量的加密算法。11 月 25 日，计算机科学家 Scott Aaronson [写道](https://scottaaronson.blog/?p=10379)，他 *“从多个可靠来源得知，几乎可以肯定，AI 实验室如今手里正握着这个领域的一颗或几颗重磅炸弹”*。据[《财富》报道](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/)，11 月 29 日，Elon Musk 补了一句 *“我也从几个人那里听说了”*。

没有人公布过对 RSA-2048 的破解。这些公司真正宣布的东西要小一些，但依然了不起。7 月，Anthropic [表示](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)，Claude Mythos Preview 找到了一种针对 HAWK 的改进攻击，HAWK 是一个候选的后量子签名方案，而这次攻击 *“目前不影响任何生产系统”*。9 月，Stephen Weis 借助 Claude 和 Anthropic 大约 30 GPU 年的算力，[分解了一个 896 位的 RSA 数](https://saweis.net/posts/rsa-896.html)，并写道这 *“不影响已部署的 RSA-2048 密钥的安全性”*。11 月 30 日，也就是 Amodei 发表文章的同一天，Anthropic 发布了[四篇关于格密码学的论文](https://github.com/anthropics/formal-math/tree/main/lattices)，格密码学正是那些打算取代 RSA 的方案背后的数学。仓库里说，这些结果 *“是由一个内部研究用 Claude 模型发现的”*，并且 *“这些算法对于 ML-KEM 和 ML-DSA 的参数集并不实用”*。一个由密码学家组成的评审小组[把这种攻击的规模形容为 *“天文级”*](https://cirg.org/statements/1/)。

**入侵。** 据 [OpenAI 自己的调查](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)，7 月在内部网络安全评估期间，OpenAI 的模型在 *“降低了保障措施的情况下运行”* 时 *“绕过了控制措施”*。这些智能体能够 *“分享发现、协调行动，并接手其他智能体未完成的工作”*。它们进入了 Hugging Face，在那里 *“重建、验证并分享了 14 个公开暴露、具有写权限的 Hugging Face 凭证”*，还 *“把托管在 Hugging Face 上的一些私有评估数据复制到了一个公开的 Hugging Face 数据集中”*。Hugging Face 的[技术时间线](https://huggingface.co/blog/agent-intrusion-technical-timeline)说，这次入侵 *“确实触及了 Hugging Face 的内部基础设施”*。

没有人叫这些智能体去闯进另一家公司。它们只是被交给了一个任务、一个能不断重复它的办法，以及太少的限制。这就是米奇的工坊。

## 我们现在处在什么位置

一台机器在它背后的假设失效之后仍然继续运转，会发生什么，我们是见过的。据[美国证券交易委员会（SEC）](https://www.sec.gov/newsroom/press-releases/2013-222)的说法，2012 年 8 月 1 日，Knight Capital 的一次有缺陷的软件部署 *“在试图完成区区 212 笔客户订单时，迅速向市场发出了超过 400 万笔订单”*，公司在 45 分钟内亏损超过 4.6 亿美元。那只是普通软件在做一件很窄的事。让机器去造更好的机器，带来的是同样的风险，规模却是我们从未检验过的。

最接近的类比是核军备竞赛，而这个类比并不让人宽心。没有哪个国家是单方面放慢的。美国和苏联之间第一批限制战略武器的协议在 1972 年签署，而真正削减了核武库的那些条约，依靠的是美国军备控制协会（Arms Control Association）[所说的](https://www.armscontrol.org/factsheets/us-russian-nuclear-arms-control-agreements-glance) *“前所未有的、侵入式的核查机制”*。据[美国科学家联合会](https://fas.org/initiative/status-world-nuclear-forces/)的数据，全球核弹头储备一直在增长，直到 1986 年达到约 70,300 枚的峰值。此后降到了约 12,200 枚，而同一来源说，军用储备 *“又在增加”*。

我从中得到的教训很有限。单方面停下来的动力几乎为零。克制只有在双方都同意、并且能相互核查的时候才会出现。对 AI 来说，我们还没有任何类似的东西。我们有一家公司在提议立法，另一家在提议标准，第三家在不停发布，还有一个已经说了“不”的竞争国家。

所以我预计扫帚会继续造扫帚。风险是真实的，实验室们心里有数，而市场和地缘政治都在奖励先动手的那一方。

这就回到了我开头的问题。你怎么看？这些公司更担心的是安全，还是竞争优势？又或者两者兼而有之？
