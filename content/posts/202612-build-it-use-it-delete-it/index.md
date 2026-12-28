---
title: "Build It, Use It, Delete It"
summary: "I stopped using two or three health apps because I had my own built, and it fits me better. Software got cheap enough to make for one person, for one afternoon, or from something that already exists. So what is still worth paying for, and what do we need to build next?"
description: "Software got cheap enough to build for one person, for one moment, or from something that already exists. What that does to apps, which moats are left, and the layers somebody still has to build."
categories: ["AI", "Tech"]
tags: ["AI", "agents", "software", "vibe coding", "reverse engineering", "product"]
date: 2026-12-28
alt: "Two hands hold a small handmade device showing coloured progress arcs while a little blue robot tightens its last screw. Around them on the desk are a model of the Earth and the sun, a toy car, a basket of discarded gadgets and a jar of glowing beads."
draft: true
---

In April I built [30 apps in 30 days]({{< ref "posts/202604-vibe30/wrapup" >}}), and it felt like a stunt. By the end of the year it is how I solve most of my small problems.

A lot of that is the models. METR, a research group that tests AI systems, [measures](https://metr.org/time-horizons/) how long a software task can be, in the time it takes a human expert, before an AI fails half of the time. In March 2022 the best model they tested got to about 36 seconds. In February 2026 it got to about 12 hours.

{{< timehorizon caption="The longest software task the best AI model could finish half of the time, measured in the time it takes a person. Move over the chart to see each model. The dashed line is the day [ChatGPT launched](https://openai.com/index/chatgpt/). The ranges are wide, so trust the direction more than any single number. Data: [METR, Time Horizon 1.1](https://metr.org/assets/benchmark_results_1_1.yaml)." >}}

The chart stops in April because the models ran out of test. METR says they had [saturated it](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) within a year, and it no longer updates that page.

The models did not stop. This month brought GPT-6.3 Astra and Claude Opus 5.6. On Terminal-Bench 4.1, a newer and harder test, they solve [67.3% and 73.0%](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) of the tasks. Those numbers come from Anthropic, which makes one of the two.

A benchmark is not a product, and half of the time is not a level I would accept from a bank. But most of the software I need for myself takes a person well under 12 hours, and I am there to say what is wrong with it. So I started to ask for it.

## I stopped using my health apps

I was tracking my health goals across several apps, among them Zero for fasting and MyFitnessPal for food. For the way I used them, they were counters with a nice interface. And they kept nagging me, with ads or with one more subscription. In the US App Store, a year of Zero Plus is [listed at $69.99](https://apps.apple.com/us/app/zero-fasting-food-tracker/id1168348542) and a year of MyFitnessPal Premium [at $79.99](https://apps.apple.com/us/app/myfitnesspal-calorie-counter/id341232718), with *“ad-free logging”* as one of the things you pay for.

So I had my own built. It is called Soma, and it runs on my iPhone and my Apple Watch.

{{< gallery >}}
  <img src="soma-home.webp" class="grid-w33" alt="Soma's home screen: level 1, five nested progress rings at 59%, and a fast that has been running for 14 hours" />
  <img src="soma-exercise.webp" class="grid-w33" alt="Soma's exercise card, with push-ups, pull-ups, sit-ups, squats and workout minutes, each with a button to add more" />
  <img src="soma-widgets.webp" class="grid-w33" alt="Two Soma widgets on an iPhone home screen, one for the level and one for the rings" />
{{< /gallery >}}

The first commit was on December 23. Five days later it tracks fasting, water, exercise, sleep, food, supplements and weight. It has widgets, Siri, levels and badges. It has no ads, no account and no server.

When I want something new, I send a message on Telegram to [Watchfire](https://watchfire.io), the tool I build to run coding agents, and it gets built. I wanted rest days that don't break my streak. Now I have them. With the old apps, that would have been a feature request, and then a wait.

I have already stopped using two or three apps. None of them got worse. Mine fits me better, because it only has to fit me.

When I needed a tool, I used to ask which one to buy. Now I first ask whether I can just have it built. The finished program used to be the expensive part. Now it is the output, and I see that happening in three ways.

## Software for one person

Soma is the first one. An app for millions of people is a compromise between all of them, and the settings page is where the arguments ended up. An app for one person has nobody to compromise with.

The idea is older than the agents. In February 2020, the writer Robin Sloan [described](https://robinsloan.com/notes/home-cooked-app/) a messaging app he made for his family: *“It is ruthlessly simple; we love it; no one else will ever use it.”* He called himself *“the programming equivalent of a home cook.”*

Sloan can program. What changed is that you may not need to. On December 14, Anthropic [shipped a beta](https://claude.com/changelog/home-screen-widgets-from-claude) where *“you can now ask Claude for a personal Home Screen widget”* in its phone app. Within a day, Federico Viticci of MacStories [had made](https://www.macstories.net/ios/a-closer-look-at-claudes-personal-widgets-for-ios/) an RSS reader, a monitor for his Macs, and an iPod classic that controls Spotify. It is a beta on paid plans, with real limits. It is also software for exactly one person, and you get it by asking.

## Software for one moment

My kid wanted to understand equinoxes and solstices. They only make sense once you can see the planet, its tilt and its orbit at the same time. A few years ago I would have gone looking for a video or a globe. This time I asked an agent for a model of the Earth she could play with. It took a few minutes. She played with it, got it, and moved on. She never asked for it again.

A couple of months later I was buying a car, and I had a small website built to compare the models and the prices different dealerships were quoting. Once I had bought the car, I never opened it again.

I would not have built either of them three years ago, because they were not worth a weekend. They were worth a few minutes. The same goes for a slide deck, which can now be a small website that exists for one meeting.

## Software from other software

The third way starts from something that already exists.

[REA](https://github.com/morluto/rea), short for Reverse Engineer Anything, is an open-source tool that lets a coding agent drive decompilers and inspect apps. Its [npm package](https://www.npmjs.com/package/rea-agents) was downloaded about 5,500 times in total from July to September. In October it was downloaded about 2 million times. The program on your computer was never meant to be read. Now an agent can read a good part of it.

You don't even need to open it up. Developer Brandon Thomas released open-source versions of seven Adobe apps, including Photoshop, Premiere and Lightroom, written with Claude, as [Notebookcheck reported](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html). His project says it is [*“especially careful not to touch Ghidra”*](https://news.ycombinator.com/item?id=50029182), a popular decompiler. It copies what the apps do, not their code. They are early and they don't match Adobe yet, but watching a program can be enough to start rebuilding it.

Then there is GTA VI. It came out in November for consoles, with no date for PC. Within days, people were [using AI to try to get it running there](https://superpowerdaily.com/posts/coders-use-ai-to-attempt-gta-vi-pc-ports-as-take-two-targets-github-projects). I find this one the most useful, because it shows the limit. Those projects are not a new game. They [take the Xbox version and recompile it](https://github.com/github/dmca/blob/master/2026/11/2026-11-24-take-two.md), and they need its files, which its publisher, Take-Two, says were stolen. GitHub processed that one takedown notice against 3,007 repositories. Asked about the trend, Take-Two's CEO said he [doesn't see a financial threat](https://futurism.com/future-society/gta-publisher-concerned-ai-pc).

The code opened up. The world, the art and the rights did not.

## What doesn't get cheap

If an app is only an interface over a few counters, I am done paying for it. I don't think paid software disappears, because asking still takes effort and the result is not always right. But the list of things worth paying for gets shorter. This is what I think stays on it, strongest first.

**Risk.** Sometimes you pay so that somebody is responsible when it breaks. Nobody wants a homemade payroll system.

**Other people.** I can rebuild a chat app. I cannot rebuild the fact that everyone I work with is already on one. And if each of us has a different version of a tool, we no longer share a tool.

**Data.** Soma's food ideas come from a list of 97 foods. MyFitnessPal has [20.5 million](https://www.myfitnesspal.com/). If I needed those, I would still be paying.

**Maintenance.** For Soma it hardly counts, because I just ask again. Once other people depend on something, it counts a lot.

**Computing power** I would leave off. It is expensive, but anyone can rent it.

There is one more, and it is less comfortable. I stopped renting apps, but I now depend on the company whose model builds them. Futurism [reports](https://futurism.com/future-society/gta-publisher-concerned-ai-pc) that Anthropic has instructed its models not to build recreations of existing games. You can agree with that rule, and I can see why it exists, and still notice who gets to write it.

## What needs to exist now

Those are the moats. Read the same list again and it is also a list of what is missing.

{{< inlinesvg src="layers.svg" alt="Animated diagram. At the top, a row of small app icons that keep appearing and fading away. Below them, four solid layers that stay in place: working together, trust, upkeep and your data." caption="The apps come and go. The layers under them have to stay." >}}

**Your data has to live outside the app.** If the apps are disposable, the data can't be. Apple Health does part of this for Soma: my water and my weight are there, whatever happens to the app. My push-ups are not. If I delete Soma without exporting first, they go with it.

**Somebody has to keep all of this running.** A phone system updates, an API changes, and a hundred tiny apps break without anyone noticing. An iPhone app you sign with a free Apple account [stops working after 7 days](https://developer.apple.com/support/compare-memberships/). The platforms were not designed for software with one user.

**Somebody has to check it.** I have not read all of Soma's code, and it knows when I eat and how I sleep. Most people will never read any of theirs.

**My version has to work with yours.** Soma is single-player, so it never had this problem. Most work is not single-player.

And somebody has to run the agents that build it all. That is the one I work on, with Watchfire, so I am biased.

The model companies will take some of these layers. Claude's widgets already build the thing and put it on your phone. But I would not want the same company to write my software, check it, and hold all the data it runs on. Those layers should be neutral, and I think that is where the space is.

Build it, use it, delete it. But keep the data, and somebody has to build the place where it lives.
