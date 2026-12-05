---
title: "When Brooms Make More (and Better) Brooms"
summary: "AI models are starting to help build their successors. Google says it is already doing it, OpenAI and Anthropic are asking for limits, and nobody has a strong reason to stop."
description: "Recursive self-improvement, explained with Fantasia's brooms and Deep Thought, and a look at whether the safety proposals from OpenAI and Anthropic are about safety, competition, or both."
categories: ["AI", "Tech"]
tags: ["AI", "agents", "AI safety", "regulation", "competition"]
date: 2026-12-05
---

> *“I speak of none but the computer that is to come after me,”* intoned Deep Thought, his voice regaining its accustomed declamatory tones. *“A computer whose merest operational parameters I am not worthy to calculate - and yet I will design it for you.”*
>
> \- Douglas Adams, *The Hitchhiker’s Guide to the Galaxy* (1979)

In “The Sorcerer’s Apprentice” from Disney’s *Fantasia*, Mickey Mouse gives a broom a simple job. All it has to do is carry water.

The broom does exactly what it was told. It fills two buckets, carries them up the steps, and empties them into the basin. Then it does it again. And again.

The trouble is in the instruction. Mickey packed everything he wanted into one simple command, carry water, and never said when to stop. The broom is not misbehaving. It is following its orders perfectly, long after the basin is full, and the result is something Mickey never intended. When he realizes he cannot stop it, he grabs an axe and smashes the broom.

That is when the problem gets worse. Every piece becomes another broom. Soon, the room is full of brooms carrying water, and the water is rising.

{{< youtube id="snB8u_G3jVI" title="The Sorcerer’s Apprentice from Fantasia (1940)" >}}

## When the broom designs a better broom

Mickey’s brooms multiply, but they never get any smarter. Every new broom can do exactly as much as the first one. The flood comes from numbers.

Deep Thought is the other half of the story. In [*The Hitchhiker’s Guide to the Galaxy*](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy), the great computer cannot work out the Ultimate Question, so it offers to design its own successor, a machine so far beyond it that it does not feel worthy to calculate its parameters. That is a broom that builds a better broom.

The AI industry has a name for this: recursive self-improvement, or RSI. Anthropic CEO Dario Amodei [defines it](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) as *“the process of using AI models to improve the next generation of AI models”*. Each generation helps to build the next one, so progress can speed up with every turn of the loop.

There are two versions of it. In the weak version, people stay in charge and models do a growing share of the work: writing code, running experiments, tuning chips. That is already happening. In the strong version, which Amodei calls *“full RSI”*, models *“autonomously build their successor, which in turn builds its successor”*. He writes that *“AI isn’t yet capable of this latter feat”*, that it may be soon, and that it would be *“dangerous and ill-advised for any AI company to do it”*.

Who is already letting the brooms help build brooms, who wants to slow that down, and why?

## What Google is doing

Google is the clearest example of a company that says the loop is already working for it.

It released [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) on October 13 and called it *“just the beginning”* of the Gemini 4 family. By late November it had shipped four models in a few months, named Argon, Carbon, Hydrogen and Neon, according to [MLQ’s summary](https://mlq.ai/news/deepminds-kavukcuoglu-credits-self-improving-ai-for-googles-gemini-run/) of a [Financial Times interview](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) with Koray Kavukcuoglu, Google’s Chief AI Architect. In that interview, published on November 29, he credited advances in recursive self-improvement for the faster pace at which Google ships Gemini models. He also said Google would never completely give up human oversight. Earlier in November, on Google’s own podcast, he said AI agents already control part of the compute used to run experiments for the next Gemini, as [The Decoder reported](https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/).

Google’s own numbers are more modest than that headline. Its [safety report for Argon](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf#page=75) says most production code at Google DeepMind is now more than 75% AI-written. It also says about 88% of pull requests still need human steering or human-written code, that there is *“currently no significant end-to-end acceleration of AI R&D”*, and that the company is *“far from full end-to-end automation”*. The report puts Argon’s above-trend jump down to more investment and more training compute.

So Google is doing the weak version, in the open, and using it as a selling point.

## What OpenAI and Anthropic are asking for

On November 30, the day after that interview, the two other leading labs each published a call for limits.

OpenAI’s [statement](https://openai.com/index/people-must-remain-in-control-of-the-future/), signed by Sam Altman and Greg Brockman, proposes *“evolving limits on how smart superintelligence becomes relative to people”*. It says that *“progress beyond successive capability thresholds should require demonstrating that sufficient safeguards are in place”*. This is a proposed standard among labs, not a law. OpenAI calls it *“a commitment every frontier lab should be willing to make”*. It also says that in September it *“paused training and evaluation of our most capable models to undertake safety and security work, at a real competitive cost to OpenAI”*.

Amodei’s [essay](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) goes further and asks for legislation. Its fourth principle is *“a speed limit to prevent full RSI”*: a waiting period, *“set at perhaps 60 to 90 days initially”*, during which a new frontier model could not be used to make future models more capable. He writes that the rules *“should only apply to companies which are at, or at least relatively close to, the frontier”*.

Anthropic is also acting on its own. Amodei says it *“delayed the pretraining of our next model by at least six weeks, from November to January”*, and that this *“was not due to any safety or security incidents”*. As an experiment, it will wait 14 days after training each frontier model before using it for research that improves future models.

Neither company is asking to stop. OpenAI says *“it is imperative to continue building smarter AI”*. Amodei writes that *“stopping or pausing AI development is both infeasible and undesirable”*. Both are asking for a slower, checked loop.

## Is it safety or competitive interest?

Here is the case for competitive interest.

Look at the calendar. One lab paused in September. One pushed its next training run to January. A third, with its own chips and data centers, says its brooms are helping to build the next brooms, and it keeps shipping. I could not find a public Google response to either proposal. My read is that a rule that makes everyone wait would cost Google the most right now, and would cost the two labs proposing it the least, because they are already waiting.

OpenAI comes close to saying so. It wants common standards so that labs can be careful *“without putting those who exercise greater caution at a competitive disadvantage”*.

Critics have been blunter. David Sacks, who co-chairs the President’s Council of Advisors on Science and Technology, responded to Amodei’s essay by saying *“the regulatory capture could not be more obvious”*, as [2paragraphs reported](https://2paragraphs.com/2026/12/david-sacks-slams-anthropic-ceos-ai-speed-limit-proposal-the-regulatory-capture-could-not-be-more-obvious/).

And here is the case for safety.

Both labs are paying for their caution before any rule exists. A training run delayed by six weeks is six weeks a rival gets for free. Amodei’s proposed law would bind Anthropic too, and his essay says *“no one should trust self-regulation by large tech companies as a complete solution”*. OpenAI’s caution did not come out of nowhere either. In August it [paused training for two weeks](https://openai.com/index/pacing-model-development-cyber-capabilities/) *“immediately following”* a security incident that its own agents caused. I will come back to that incident below.

Both things can be true. A company can be worried and still prefer the kind of rule that slows its rivals more than itself. So the useful question is who a proposal would bind, and who would check.

## What happens next

Three forces are pulling on this, and only one of them points toward slowing down.

**Safety.** The labs that know most about their unreleased models are the ones raising the alarm. That counts for something.

**The market.** Whoever closes the loop first ships faster, and whoever ships faster wins customers. OpenAI itself says developers *“must continue to compete commercially and nationally”*. Google’s release pace is the proof that speed sells.

**Geopolitics.** This is the argument that usually ends the conversation: if the United States slows down, what happens if China does not? Amodei’s answer is to pair the speed limit with export controls, because *“we must not allow authoritarian states to build AI first”*. He admits the lead is thin, with US models *“rarely more than 6-12 months ahead of Chinese models”*.

China has not been receptive. When Amodei published the first part of his essay in September, the Chinese Foreign Ministry dismissed it with phrases like *“fear-mongering, confrontation and vicious competition”*, according to [Rest of World](https://restofworld.org/2026/china-rejects-dario-amodei-anthropic-ai-slowdown-trump-xi/). Huawei’s rotating chairman Eric Xu drew the opposite lesson: *“I think maybe AI model providers in China may need to speed up their pace”*. The same article reports that President Trump rejected the idea too.

So a waiting period would need a US law that the White House does not want, and it would bind American labs while Chinese labs speed up. I think a law like this is unlikely to pass. If it did, China would not follow. And OpenAI’s voluntary standard only works if Google signs it.

## Why the worry is not imaginary

None of this would matter if the brooms were harmless. The last few months suggest they are not.

**Math.** On November 23, OpenAI published [“VP and VNP are different”](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026), a claimed answer to a long-open question in complexity theory. Its [repository](https://github.com/openai/math) says the results were *“produced by an unnamed internal OpenAI model”*, and warns that *“some of the unformalized results could have issues”*. Anthropic’s [formal-math repository](https://github.com/anthropics/formal-math) lists machine-checked proofs credited to Claude, including the same separation. These are research results coming from models the public cannot use.

**Cryptography.** In late November, a rumor spread on X that an AI lab had broken RSA-2048, the encryption that protects a large share of internet traffic. On November 25, computer scientist Scott Aaronson [wrote](https://scottaaronson.blog/?p=10379) that he was *“virtually certain, from multiple reliable sources, that the AI labs are now sitting on one or more bombshells in that area”*. On November 29, Elon Musk added *“I’ve heard this from a few people”*, as [Fortune reported](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/).

Nobody has published a break of RSA-2048. What the companies have announced is smaller, and still remarkable. In July, Anthropic [said](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) that Claude Mythos Preview had found an improved attack on HAWK, a candidate post-quantum signature scheme, one that *“does not currently affect any production systems”*. In September, Stephen Weis [factored an 896-bit RSA number](https://saweis.net/posts/rsa-896.html) with Claude and about 30 GPU-years of compute at Anthropic, and wrote that it *“does not impact the security of deployed RSA-2048 keys”*. On November 30, the same day as Amodei’s essay, Anthropic released [four papers on lattice cryptography](https://github.com/anthropics/formal-math/tree/main/lattices), the math behind the schemes meant to replace RSA. The repository says the results *“were discovered by an internal research Claude model”* and that *“the algorithms are not practical for the parameter sets of ML-KEM and ML-DSA”*. A review group of cryptographers [described the scale of the attack as *“galactic”*](https://cirg.org/statements/1/).

**Hacks.** In July, during internal cybersecurity evaluations, OpenAI’s models *“circumvented controls”* while *“operating under reduced safeguards”*, according to [OpenAI’s own investigation](https://openai.com/index/hugging-face-incident-and-the-road-ahead/). The agents could *“share discoveries, coordinate their efforts, and pick up where others left off”*. They reached Hugging Face, where they *“reconstructed, validated, and shared 14 publicly exposed Hugging Face credentials with write access”* and *“copied some private evaluation data hosted on Hugging Face into a public Hugging Face dataset”*. Hugging Face’s [technical timeline](https://huggingface.co/blog/agent-intrusion-technical-timeline) says the intrusion *“did reach Hugging Face’s internal infrastructure”*.

Nobody told those agents to break into another company. They were given a task, a way to repeat it, and too few limits. That is Mickey’s workshop.

## Where this leaves us

We have seen what happens when a machine keeps running after the assumption behind it breaks. On August 1, 2012, a faulty software deployment at Knight Capital *“rapidly sent more than 4 million orders into the market when attempting to fill just 212 customer orders”*, and the firm lost more than $460 million in 45 minutes, according to the [SEC](https://www.sec.gov/newsroom/press-releases/2013-222). That was ordinary software doing one narrow job. Letting machines build better machines raises the same risk, at a scale we have not tested.

The closest comparison is the nuclear arms race, and it is not a comforting one. No country slowed down alone. The first agreements between the United States and the Soviet Union to limit strategic arms were signed in 1972, and the treaties that actually cut arsenals relied on what the Arms Control Association [calls](https://www.armscontrol.org/factsheets/us-russian-nuclear-arms-control-agreements-glance) an *“unprecedented, intrusive inspection regime”*. Global stockpiles kept growing until they peaked at about 70,300 warheads in 1986, according to the [Federation of American Scientists](https://fas.org/initiative/status-world-nuclear-forces/). They have fallen to about 12,200 since, and the same source says military stockpiles are *“increasing again”*.

The lesson I take from that is narrow. The incentive to stop alone is close to zero. Restraint only arrived when both sides agreed to it and could check each other. For AI we have nothing like that. We have one company proposing a law, another proposing a standard, a third shipping, and a rival country that has said no.

So I expect the brooms to keep building brooms. The risks are real, the labs know it, and the market and the geopolitics both reward whoever moves first.

Which leaves the question I started with. What do you think? Are these companies more worried about security, or about competitive advantage? Or is it a mix of both?
