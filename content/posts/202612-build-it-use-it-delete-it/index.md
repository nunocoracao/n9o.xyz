---
title: "Build It, Use It, Delete It"
summary: "My kid asked about equinoxes and solstices, so I had a model of the Earth built to answer her. Software got cheap enough to make for one person and throw away. In 2026 that was true for builders. I think 2027 is when it starts being true for everyone else."
description: "Software became cheap enough to build for one person and throw away. What that looked like in 2026, from throwaway apps to rebuilt Adobe tools, and what I expect in 2027."
categories: ["AI", "Tech"]
tags: ["AI", "agents", "software", "vibe coding", "reverse engineering", "predictions"]
date: 2026-12-21
draft: true
alt: ""
---

My kid wanted to understand equinoxes and solstices.

They are hard to explain with words. An equinox or a solstice is a moment in the Earth's trip around the sun, and it only makes sense once you can see the planet, its tilt and its orbit at the same time. A few years ago I would have gone looking for a video or a globe. This time I asked an AI agent to build a model of the Earth she could play with: a planet turning on its tilted axis as it goes around the sun. It took a few minutes.

Once it existed, it explained more than the question. The same model that shows a solstice also shows why we have seasons, where north is, and why the sun comes up in the east. She played with it, got it, and moved on. She never asked for it again.

A coupl of months later I needed something similar. I was buying a new car, and I had a small website built to compare the cars and models I was considering, and the prices different dealerships were quoting for them. It helped me see the options side by side. Once I had bought the car, I never opened it again.

Neither of these are a product. Nobody else will ever use them. And I would not have built either of them three years ago, because they were not worth a weekend. They were worth a few minutes.

## Software as a consumable

In February 2020, the writer Robin Sloan [described](https://robinsloan.com/notes/home-cooked-app/) a messaging app he made for his family: *“It is ruthlessly simple; we love it; no one else will ever use it.”* He compared it to cooking at home. *“I am the programming equivalent of a home cook.”*

I love that essay, and it is the closest thing I know to what I am describing. But there is a difference. Sloan can program, his app took real work, and his family kept it for years. My model of the Earth took a request and a few minutes, and nobody kept it.

In April I built [30 apps in 30 days]({{< ref "posts/202604-vibe30/wrapup" >}}), and it felt like a stunt. By the end of the year it is how I answer a question.

Software used to be an asset. It was expensive to make, so you made it once, for as many people as possible, and you kept it for years. For a growing number of things it is now a consumable. You build it, you use it, you delete it (or just forget where you put the code).

## You no longer need to be a builder

The obvious objection is that I am not a normal user. Most people are never going to open a coding agent.

They may not have to. On December 14, Anthropic [shipped a beta](https://claude.com/changelog/home-screen-widgets-from-claude) where *“you can now ask Claude for a personal Home Screen widget”* in its iPhone, iPad and Android app. You describe what you want in a chat, and it shows up next to your other apps. Within a day, Federico Viticci of MacStories [had made](https://www.macstories.net/ios/a-closer-look-at-claudes-personal-widgets-for-ios/) an RSS reader, a monitor for his Macs, and an iPod classic that controls Spotify.

It is a small feature with real limits. It is a beta on paid plans, and Viticci notes that a widget can use *“only one connector”*. But it is software made for exactly one person, and you get it by asking for it in a chat app on your phone.

## The same thing from the other direction

While I was building things from nothing, other people were rebuilding things that already exist.

[REA](https://github.com/morluto/rea), short for Reverse Engineer Anything, is an open-source tool that lets a coding agent drive decompilers and inspect apps. Its [npm package](https://www.npmjs.com/package/rea-agents) was downloaded about 5,500 times in total from July to September. In October it was downloaded about 2 million times. One tracker, [Reversed with AI](https://reversedwithai.com/), now lists 1,020 projects.

In the same month, developer Brandon Thomas released open-source versions of seven Adobe apps, including Photoshop, Premiere and Lightroom, written in Rust with Claude as his coding assistant, as [Notebookcheck reported](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html). He calls it a *“clean-room reimplementation”*, meaning it was written from scratch and not from Adobe's code.

This is less than it sounds. That tracker marks only 483 of its 1,020 projects as working, and most of them are games. Notebookcheck reports that Thomas *wants* to match Adobe's features, not that he has, and adds that *“whether Adobe sees it the same way remains to be seen”*. REA's own README limits it to software *“you own or are authorized to examine”*.

Still, the direction is the same as mine. If you can describe a piece of software, an agent can build it. If you can run it, an agent can study it. Either way, the code is becoming the cheap part.

## What you can't regenerate

So what is still worth paying for?

My first answer was *“anything that needs a server”*. That is wrong. An agent writes a backend as easily as a frontend.

I now think there are two things I cannot have built for me in an evening.

{{< inlinesvg src="regenerate.svg" alt="Animated diagram. On the left, a grid of small app icons that keep appearing and fading away. On the right, separated by a dashed line, two things that stay put: three people connected to each other, and a padlock." caption="Apps I can ask for come and go. Other people, and the things nobody can copy, are still there tomorrow." >}}

The first is **other people**. I can rebuild a chat app. I cannot rebuild the fact that everyone I work with is already on one.

The second is **what you can't copy**: the data a company has collected, a model that cost billions to train, a banking license, a payment network.

Everything else, the timers, trackers, converters and small tools that only I use, is something I can now ask for.

## 2027

2026 was the year this became normal for people who build software. My guess is that 2027 is the year it starts to become normal for people who don't, one widget at a time.

I don't think paid software disappears. Most people will keep paying for things that work, because asking still takes effort and the result is not always right. But the list of things worth paying for gets shorter, and I expect a lot of small, single-player apps to notice.

Which leaves me with a question for you. What are you still paying for that only you use?
