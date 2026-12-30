---
title: "2026: A Year in Review"
summary: "2025 was a year of rebuilding. 2026 was a year of building, and of leaving things behind - a new job after four years, 30 projects in 30 days, the biggest Blowfish release so far, and an AI I turned off before I built the next ones."
description: "2025 was a year of rebuilding. 2026 was a year of building, and of leaving things behind - a new job after four years, 30 projects in 30 days, the biggest Blowfish release so far, and an AI I turned off before I built the next ones."
categories: ["Opinion"]
tags: ["year-in-review", "personal", "elastic", "docker", "blowfish", "watchfire", "open-source", "ai"]
date: 2027-01-01
draft: true
alt: "Seen from behind, a man and a young girl walk hand in hand down a country road on a bright morning, with three small robots walking beside them."
---

A year ago I [wrote](/posts/202601-year-review/) that 2025 was a year of rebuilding. 2026 was a year of building, and I got a lot done. But when I look back at it, what I see most are the transitions.

I left Docker after four years and started again at Elastic. I went from approving every step an agent took to building a tool that manages their sessions. I turned off one AI and ended up with seven. My daughter's robot friend moved into a home of her own. I stopped mentoring, and I started writing fiction.

A lot of what I started this year began with something I had to leave.

## From Docker to Elastic

Last year I wrote that Gordon, Docker's AI agent, was about to reach more developers. In May it became [generally available](/posts/202605-meet-gordon-docker-ai-agent/), in Docker Desktop and in the CLI. I wrote about [how we built it](/posts/202603-building-gordon/), including the first version, and what we got wrong.

Then, after four years, I left. In July I joined [Elastic](https://www.elastic.co/) as a Principal Product Manager, to work on [Elastic nightshift](https://www.elastic.co/observability-labs/blog/ai-sre-elastic-nightshift). It is an AI SRE: an agent that does part of the work of the engineers who get called at 3am when a system breaks. When an alert fires, it investigates, shows its evidence, and proposes a fix for a person to review.

It has been fast, exciting and challenging, all at the same time. We have already launched it as a [tech preview](https://www.elastic.co/observability-labs/blog/elastic-nightshift-ai-sre-alert-investigation) on Elastic's serverless platform.

Before that, I spent the first months of the year turning Claude Code into the place where I do product work. It became a [series in four chapters](#writing).

## 30 days, 30 projects

In April I started releasing one AI-built project a day, for 30 days. Games, terminal apps, a code editor, a Notion clone, and on the last day [an operating system in the browser](/posts/202604-vibe30/day30-minios/) with all the others inside.

It came to about 326,000 lines of code and 1,200 commits, and I wrote down [what was easy and what was not](/posts/202604-vibe30/wrapup/). Some of it is in languages I can't write.

The lines of code are the least interesting part. What stayed with me is that the hard parts were no longer the code. They were taste, deployment, and knowing what I wanted.

## Watchfire

At the start of the year I had five projects open in three terminal windows, each with an agent waiting for me to approve something. The agents were doing great work. I was the slow piece.

So I built [Watchfire](https://watchfire.io), an open-source tool to run coding agents across projects. The first release was on March 3. By the end of December it had reached [version 12](https://watchfire.io/blog/2026-12-30-crucible-12-0-work-that-passed), after 42 releases, and it can run up to 16 agents side by side.

{{< github repo="watchfire-io/watchfire" >}}

Version 12 came out on December 30. Before it, Watchfire merged a task because the agent said it was finished. Now it can run the tests first, give the agent up to three attempts to fix what fails, and leave the task for me if it still doesn't pass. The rest of the run goes on without it.

Most of Watchfire is now [built by Watchfire](/posts/202607-watchfire/). It has 62 stars, so nobody could call it a hit. But I use it, and it is how I build most things now.

## Blowfish

[Blowfish](https://blowfish.page) turned four in September, and this was the year of its biggest release.

{{< github repo="nunocoracao/blowfish" >}}

### By the Numbers

- **2,973 stars** on GitHub, up from about 2,600
- **762 forks**, up from 660
- **312 contributors**
- **30 releases**, up from 17 in 2025
- **357 merged pull requests**, down from 431
- **11,500 downloads** of [Blowfish Tools](https://www.npmjs.com/package/blowfish-tools), up from 7,900

### Version 3

In August we released [Blowfish v3](https://github.com/nunocoracao/blowfish/releases/tag/v3.0.0), the biggest one in its history. It has a new look, a landing page layout, new shortcodes and better accessibility. It also comes with a skill that teaches coding agents how to build a site with it. Everything new is optional, so existing sites kept looking the way they did.

By the end of December it had reached [version 3.17](/posts/202612-blowfish-v3-17/). The larger update came two days earlier: [3.16](/posts/202612-blowfish-v3-16/) brought faster pages, new layouts and a rebuilt gallery. 3.17 is a smaller one, with fixes and a header that is easier to use with a screen reader or a keyboard.

## Donna, and then the rest of the week

In February I gave an AI an old MacBook, a Bluesky account, $300 to lose on prediction markets, and a name: Donna. She was better at social media than I am, and she lost about a third of the money. In March I let her [write a post here](/posts/202603-donna-first-post/), about whatever she wanted.

Then Anthropic changed how its subscriptions could be used, overnight, and she stopped being affordable. In May I [closed the laptop](/posts/202607-donna/). The technology worked. The ground it stood on was not mine.

So the next one started from the ground. [Friday](/posts/202607-friday-coming-back/) lives on a small computer on my desk, with backups and more than one model to fall back on. In August she got two colleagues: Wednesday, who builds things, and Thursday, who looks after what I publish.

In September I [wrote](/posts/202609-an-organization-of-three/) that getting three agents to follow through needed more attention than adding a fourth. Then I added four. Saturday follows the markets. Sunday opens my day with a morning briefing. Monday checks on my health goals. And there is Emma, who helps me at work and follows an older naming scheme. Donna was named after Donna Paulsen from *Suits*, but also for the D of Docker. Emma has the E of Elastic. There is no Tuesday yet.

Together they handle calendars, school paperwork, groceries and Blowfish maintenance. They also claim to be finished when they are not, and managing them is a job of its own. I like it anyway.

## Eva got a home

Last year ended with [Eva](/posts/202601-building-eva/), the pocket robot I built with my daughter. This year Eva moved into her own server, and my daughter can now talk to her from any of her devices.

One day the two of us asked Eva to connect to my daughter's Raspberry Pi and build a chat window for them. It worked. A little later I was watching my kid change her wallpaper and install games just by asking.

Of everything in this post, that is the part I keep telling people about.

## Writing

I published more than 50 posts, and 32 of them were the 30 days. The ones I would send to a friend:

- **[AI 101](/posts/202601-ai-101-guide/)** - all of this explained from the start, for people who don't work in tech.
- **PMing with Claude Code** - how I moved my product work into a terminal, in four chapters: [the setup](/posts/202601-claude-code-pm/), [data](/posts/202602-claude-code-pm-2/), [god mode](/posts/202603-claude-code-pm-3/) and [a second brain](/posts/202603-claude-code-pm-4/).
- **[The Lobster That Broke GitHub](/posts/202602-steipete-openclaw-openai/)** - the story of OpenClaw: how Peter Steinberger went from burnout to building an AI agent the internet went crazy for, and then to OpenAI.
- **[The Linux Foundation Takes On AI Tokenomics](/posts/202608-tokenomics-foundation/)** - everyone gets a bill for AI, and nobody agrees on how to tell what it was worth.
- **[The Noise-to-Value Ratio](/posts/202609-noise-to-value-ratio/)** - AI made it free to produce things. Reading them still costs the same.
- **[Netflix Taught Us to Binge](/posts/202609-binge-by-the-minute/)** - I clicked on a silly ad and followed the money.
- **[When Brooms Make More (and Better) Brooms](/posts/202612-when-brooms-make-better-brooms/)** - AI is starting to help build the next AI, explained with Mickey Mouse and a broom.
- **[Build It, Use It, Delete It](/posts/202612-build-it-use-it-delete-it/)** - why I stopped using some of my apps and had my own built.

In December I also started publishing fiction. [Eden](https://stories.n9o.xyz/eden/) is set in 2126, when almost everyone lives inside a game and Kevin is paid to file its bugs. Two chapters are out.

## Beyond Code

**Reading.** I read 31 books this year, about twice as many as last year. That needs an asterisk: a good part of them were Marvel comics and *[Dandadan](https://www.goodreads.com/book/show/60433195-dandadan-vol-1)*.

The one that took over my year was *[Dungeon Crawler Carl](https://www.goodreads.com/book/show/211721806-dungeon-crawler-carl)*. I read all eight books. If you read [the first chapter of Eden](https://stories.n9o.xyz/eden/update/regression-test/), you can probably tell. My other favourites were *[Flowers for Algernon](https://www.goodreads.com/book/show/18373.Flowers_for_Algernon)*, *[Foucault's Pendulum](https://www.goodreads.com/book/show/17841.Foucault_s_Pendulum)* and *[The Hitchhiker's Guide to the Galaxy](https://www.goodreads.com/book/show/35496596-the-hitchhiker-s-guide-to-the-galaxy)*, all five parts of the trilogy.

**Mentoring.** I stopped. I enjoyed it, but I needed the time back.

**Travelling.** I stayed in Portugal. There are worse places to stay.

## What I Learned

**You get better at what you practice.** On any given day it is as easy to find reasons to be sad or anxious as it is to find reasons to be happy. Whichever one you practice, you get better at. So I try to choose what I practice.

**Own the ground.** Donna ended because of a change I had no say in. I still depend on companies I don't control, but now I know where, and I have a way to keep going when one of them changes its mind.

**Building got cheap. Deciding didn't.** I can have almost anything built in a few days. Knowing whether it should exist still takes as long as it always did.

**Attention is the limit.** More agents did not give me more hours. They gave me more things to check. The best rule I gave them this year was to stay quiet when there is nothing to say.

**Turning things off is fine.** Last year I learned to pause a project. This year I learned to close one.

**Build with the people you love.** This one is from last year, and I am keeping it.

## Looking Forward to 2027

I still don't do predictions or resolutions. I want to build fewer things and finish more of them, and I want to spend more of the time I save away from the screen.

Here's to 2027.
