---
title: "Build It, Use It, Delete It"
summary: "I stopped using two or three health apps because I had my own built, and it fits me better. Software got cheap enough to make for one person, for one afternoon, or from something that already exists. So what is still worth paying for, and what do we need to build next?"
description: "Software got cheap enough to build for one person, for one moment, or from something that already exists. What that does to apps, which moats are left, and the layers somebody still has to build."
categories: ["AI", "Tech"]
tags: ["AI", "agents", "software", "vibe coding", "reverse engineering", "product"]
date: 2026-12-29
alt: "Two hands hold a small handmade device showing coloured progress arcs while a little blue robot tightens its last screw. Around them on the desk are a model of the Earth and the sun, a toy car, a basket of discarded gadgets and a jar of glowing beads."
---

In April I built 30 apps in 30 days, and it felt like a stunt. Now, by the end of the year, it is how I solve most of my small problems.

{{< article link="/posts/202604-vibe30/wrapup/" showSummary=true compactSummary=true >}}

A lot of that is the models. METR, a research group that tests AI systems, [measures](https://metr.org/time-horizons/) how long a software task can be, in the time it takes a human expert, before an AI fails half of the time. In March 2022 the best model they tested got to about 36 seconds. In February 2026 it got to about 12 hours.

{{< timehorizon caption="The longest software task the best AI model could finish half of the time, measured in the time it takes a person. Move over the chart to see each model. The dashed line is the day [ChatGPT launched](https://openai.com/index/chatgpt/). The ranges are wide, so trust the direction more than any single number. Data: [METR, Time Horizon 1.1](https://metr.org/assets/benchmark_results_1_1.yaml)." >}}

The chart stops in April because the models outgrew the test. METR says they had [saturated it](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) within a year, and it no longer updates that page.

The models did not stop. This month brought [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) and [Claude Opus 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). On Terminal-Bench 4.1, a newer and harder test, they solve [67.3% and 73.0%](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) of the tasks. Those numbers come from Anthropic, which makes one of the two.

Most of the software I need is much smaller than what those tests measure. So I started to ask for it.

## I stopped using my health apps

I was tracking my health goals across several apps, among them Zero for fasting and MyFitnessPal for food. For the way I used them, they were counters with a nice interface. And they kept nagging me, with ads or with one more subscription. In the US App Store, a year of Zero Plus is [listed at $69.99](https://apps.apple.com/us/app/zero-fasting-food-tracker/id1168348542) and a year of MyFitnessPal Premium [at $79.99](https://apps.apple.com/us/app/myfitnesspal-calorie-counter/id341232718), with *“ad-free logging”* as one of the things you pay for.

So I had my own built. It is called Soma, and it runs on my iPhone and my Apple Watch.

{{< gallery >}}
  <img src="soma-home.webp" class="grid-w33" alt="Soma's home screen: level 1, five nested progress rings at 59%, and a fast that has been running for 14 hours" />
  <img src="soma-exercise.webp" class="grid-w33" alt="Soma's exercise card, with push-ups, pull-ups, sit-ups, squats and workout minutes, each with a button to add more" />
  <img src="soma-widgets.webp" class="grid-w33" alt="Two Soma widgets on an iPhone home screen, one for the level and one for the rings" />
{{< /gallery >}}

The first commit was on December 23. Five days later it tracks fasting, water, exercise, sleep, food, supplements and weight. It has widgets, Siri, levels and badges. It has no ads, no account and no server.

When I want something new, I send a message on Telegram to [Watchfire](https://watchfire.io), the tool I build to manage coding agent sessions, and an agent builds it. I wanted rest days that don't break my streak. Now I have them. With the old apps, that would have been a feature request, and then a wait.

I have already stopped using two or three apps. Mine fits me better, because it only has to fit me.

When I needed a tool, I used to ask which one to buy. Now I first ask whether I can just have it built. The finished program used to be the expensive part. Now it is the output, and I see that happening in three ways.

## Software for one person

Soma is the first one. An app for millions of people is a compromise between all of them, and the settings page is where the arguments ended up. An app for one person has nobody to compromise with.

The idea is older than the agents. In February 2020, the writer Robin Sloan [described](https://robinsloan.com/notes/home-cooked-app/) a messaging app he made for his family: *“It is ruthlessly simple; we love it; no one else will ever use it.”* He called himself *“the programming equivalent of a home cook.”*

Sloan can program. What changed is that you don't need to anymore. On December 14, Anthropic [shipped a beta](https://claude.com/changelog/home-screen-widgets-from-claude) where *“you can now ask Claude for a personal Home Screen widget”* in its phone app. Within a day, Federico Viticci of MacStories [had made](https://www.macstories.net/ios/a-closer-look-at-claudes-personal-widgets-for-ios/) an RSS reader, a monitor for his Macs, and an iPod classic that controls Spotify. It is a beta on paid plans, with real limits. It is also software for exactly one person, and you get it by asking.

## Software for one moment

My kid wanted to understand equinoxes and solstices. They only make sense once you can see the planet, its tilt and its orbit at the same time. A few years ago I would have gone looking for a video or a globe. This time I asked an agent for a model of the Earth she could play with. It took a few minutes. She played with it, got it, and moved on. She never asked for it again.

A couple of months later I was buying a car, and I had a small website built to compare the models and the prices different dealerships were quoting. Once I had bought the car, I never opened it again.

I would not have built either of them three years ago, because they were not worth a weekend. They were worth a few minutes. The same goes for a slide deck, which can now be a small website that exists for one meeting.

## Software from other software

The third way starts from something that already exists.

[REA](https://github.com/morluto/rea), short for Reverse Engineer Anything, is an open-source tool that lets a coding agent drive decompilers and inspect apps. Its [npm package](https://www.npmjs.com/package/rea-agents) was downloaded about 5,500 times in total from July to September. In October it was downloaded about 2 million times. The program on your computer was never meant to be read. Now an agent can read a good part of it.

{{< github repo="morluto/rea" >}}

You don't even need to open it up. Developer Brandon Thomas released open-source versions of seven Adobe apps, including Photoshop, Premiere and Lightroom, written with Claude, as [Notebookcheck reported](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html). His project says it is [*“especially careful not to touch Ghidra”*](https://news.ycombinator.com/item?id=50029182), a popular decompiler. It copies what the apps do, not their code. They are early and they don't match Adobe yet, but watching a program can be enough to start rebuilding it.

Then there is GTA VI. It came out in November for consoles, with no date for PC. Within days, people were [using AI to try to get it running there](https://superpowerdaily.com/posts/coders-use-ai-to-attempt-gta-vi-pc-ports-as-take-two-targets-github-projects). I find this one the most useful, because it shows the limit. Those projects are not a new game. They [take the Xbox version and recompile it](https://github.com/github/dmca/blob/master/2026/11/2026-11-24-take-two.md), and they need its files, which its publisher, Take-Two, says were stolen. GitHub processed that one takedown notice against 3,007 repositories. Asked about the trend, Take-Two's CEO said he [doesn't see a financial threat](https://futurism.com/future-society/gta-publisher-concerned-ai-pc).

The code opened up, even in compiled form. The world, the art and the rights did not.

So I also tried the opposite: a 3D game from scratch, with its own world and its own creatures. The results are amazing. This is one of them, running in a browser:

{{< figure src="creature.webp" alt="A small four-legged 3D creature with huge dark eyes ringed in teal, branch-like antlers, a coat of leaves and pale fur, and clawed paws, standing under warm studio light" caption="Nobody modelled this creature. The agents wrote code that grows it, from the antlers to the leaves in its coat." >}}

There is no 3D model file behind it, and no artist's asset pack. Its body, fur, leaves and eyes are all generated by code, and so is the way it moves. Even the hatching is code:

{{< video src="hatching.mp4" poster="hatching.webp" ratio="1080/862" autoplay=true loop=true muted=true caption="An egg hatching in the browser. The egg, the nest and the newborn are all drawn by code." >}}

It is not a finished game yet, and making it fun is still on me. But I did not expect to get this far by asking.

## Not only for toys

You could say that all of this is small stuff, for me and my family. So here is the software I make for other people.

[Blowfish](https://blowfish.page), my open-source theme for websites, has [almost 3,000 stars](https://github.com/nunocoracao/blowfish) on GitHub, and this blog runs on it. Yesterday I released [version 3.16](https://blowfish.page/blog/202612-blowfish-v3-16/), the biggest update since version 3. The home page of its docs went from 2.2 MB to 190 KB, and on a simulated phone its main content now shows up in 2.3 seconds instead of 12.9. An agent did all of my part of [that release](https://github.com/nunocoracao/blowfish/releases/tag/v3.16.0), and of the matching one for its sibling, [Blowfish Tools](https://github.com/nunocoracao/blowfish-tools/releases/tag/v3.16.0). The rest came from people who use the theme and sent fixes.

{{< github repo="nunocoracao/blowfish" >}}

I also just released [version 12 of Watchfire](https://watchfire.io/blog/2026-12-30-crucible-12-0-work-that-passed), and it was built entirely with Watchfire: agents wrote it in sessions that the previous version managed. The biggest change is that finished work can now be checked before it lands. If a test fails, the agent gets the error and up to three tries to fix it, and if it still can't, the task waits for me. There is also one inbox for everything that needs my attention, a page to review the changes and send comments back to the agent, and runs that pick up where they were after a crash or a usage limit.

{{< github repo="watchfire-io/watchfire" >}}

These don't get deleted. Other people's websites run on Blowfish, and when a release breaks one of them, they come to me, not to the agent. The writing got cheap. Being the person they come to did not.

## What doesn't get cheap

Investors are already asking what will still be worth paying for. Chegg, which sells homework help, [lost 48% of its share price](https://fortune.com/2025/10/28/chegg-layoffs-ceo-dan-rosensweig-poster-child-ai-slashing-staff-shares/) in a day in 2023, when it warned that ChatGPT was hurting its growth. Two years later it cut 45% of its staff and blamed the *“new realities of AI”*. This year the fear reached much bigger companies. By early December, Adobe, Intuit, Salesforce and ServiceNow had [lost $298.6 billion in market value](https://stockdecider.com/research/software-stocks-ai-sell-off-2026) between them, almost 44% of what they were worth at the start of the year.

But their sales have not fallen. The same analysis shows the combined revenue of those four growing by 13.6%, and Adobe just reported [a record year](https://news.adobe.com/news/2026/12/adobe-q4fy26-financial-results), although it [expects to grow more slowly](https://ppc.land/adobes-recurring-revenue-growth-to-slow-to-3-as-ai-reroutes-its-buyers/) in the next one. Chegg lost customers. The other four have lost the benefit of the doubt.

If an app is only an interface over a few counters, I am done paying for it. I don't think paid software disappears, because asking still takes effort and the result is not always right. But the list of things worth paying for gets shorter. This is what I think stays on it, strongest first.

**Risk.** Sometimes you pay so that somebody is responsible when it breaks. Nobody wants a homemade payroll system, or homemade fraud detection, to fail on them without warning.

**Other people.** I can rebuild a chat app. I cannot rebuild the fact that everyone I know is already on one. And if each of us has a different version of a tool, we no longer share a tool. The same applies to collaboration on documents, projects, or any shared resource.

**Data.** Soma's food ideas come from a list of 97 foods. MyFitnessPal has [20.5 million](https://www.myfitnesspal.com/). If I needed those, I would still be paying. Proprietary data is worth paying for, because it cannot be easily reconstructed.

**Maintenance.** For Soma it hardly counts, because I just ask again. Once other people depend on something, it counts a lot. It is also not clear yet how much of this software will break as systems update and security patches arrive.

**Computing power.** Some things need a lot of it. You can rent it, but then you have a bill and a dependency to manage. The largest AI models are the obvious example: today you can't run them at home without spending a lot on hardware.

There is one more, and it is less comfortable. I stopped renting apps, but I now depend on the company whose model builds them. Futurism [reports](https://futurism.com/future-society/gta-publisher-concerned-ai-pc) that Anthropic has instructed its models not to build recreations of existing games. You can agree with that rule, and I can see why it exists, and still notice who gets to write it.

## What needs to exist now

Those are the moats. Read the same list again and it is also a list of what is missing. It is also what everyone seems to be building at the moment. These are crowded spaces, with many players going after the same problems. I don't think any of them is solved.

{{< inlinesvg src="layers.svg" alt="Animated diagram. At the top, a row of small app icons that keep appearing and fading away. Below them, four solid layers that stay in place: working together, trust, upkeep and your data." caption="The apps come and go. The layers under them have to stay." >}}

**Your data has to live outside the app.** If the apps are disposable, the data can't be. Today most apps keep their own copy, so deleting the app can mean deleting your history with it. It should work the other way around: the data stays in one place that you control, and each new app asks for permission to use it. Apple Health already does this for health data. Most of the rest of your life has nothing like it.

**Somebody has to keep all of this running.** A phone system updates, an API changes, and a hundred tiny apps break without anyone noticing. An iPhone app you sign with a free Apple account [stops working after 7 days](https://developer.apple.com/support/compare-memberships/). The platforms were not designed for software with one user.

**Somebody has to check it.** Most people will never read the code of the software they ask for, and they shouldn't have to. But that software will see their health, their money and their messages. Something has to test it, limit what it can touch, and say in plain words what it does.

**My version has to work with yours.** If everyone on a team has their own tool, they still need to work on the same project. The apps can all be different, as long as what they share is not: the same data, the same permissions and the same history.

And somebody has to keep track of the work. Once you have several agents going at the same time, you need to see what each one is doing, which one is waiting for you, and what is finished. That is the one I work on, so I am biased. Watchfire doesn't make the agents. It manages the sessions they work in.

The model companies will take some of these layers. Claude's widgets already build the thing and put it on your phone. But I would not want the same company to write my software, check it, and hold all the data it runs on. Those layers should be neutral. The space is crowded, but I think that part of it is still open.

## What is worth making

All of that is about products. But when making something is expensive, it needs a reason that pays for it: customers, a market, a plan. When it is easy, the reason can be anything.

It can be art. I like my creatures, and I would keep making them even if nobody ever plays the game. It can be a way to say something that you never had the skills to say. It can be something to share, like [the AI companion I built with my daughter]({{< ref "posts/202601-building-eva" >}}). And it can be help. A model of the Earth is a terrible business and a very good answer to a question from your kid. Blowfish is free, and other people build their own place on the internet with it.

None of these would survive a business plan, and they don't have to anymore. If anyone can make almost anything, being able to make it says very little. Why you made it, and who you made it for, says a lot more.

If I had to make a prediction, it is that the software industry is about to change a lot, and soon. A few big winners will own the expensive parts, like the models and the cloud. Around them there will be far more small tools, made by far more people. And the apps in the middle, the ones that are mostly an interface, will have a hard time.

What should you do about it? I don't know. It is exciting and existential at the same time, often on the same day. What works for me is to stay curious, learn the tools and try things.

So build it, use it, delete it. And if you can't bring yourself to delete it, you probably made something worth keeping.
