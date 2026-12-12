---
title: "I Can Build Anything Now. That's the Problem"
description: >-
  I get about three emails a day from people who built an app and want me to
  review it, and every time I ask myself why, when an agent builds what I need.
  This post has every number from the video, where each one comes from, the full
  quotes, and the three things I said wrong.
image:
  path: ./../../assets/img/imgs/261211-thux-purpose-of-software.avif
date: '2026-12-12 13:00:28 +0000'
categories:
  - news
tags:
  - ai
  - vibe-coding
  - software
  - claude-code
  - neovim
  - iphone
  - opinion
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Why I made this video](#why-i-made-this-video)
- [I'm not against AI](#im-not-against-ai)
- [Apps anyone can build](#apps-anyone-can-build)
- [Companies do it too](#companies-do-it-too)
- [Is AI code slop?](#is-ai-code-slop)
  * [The METR numbers](#the-metr-numbers)
  * [The Veracode numbers](#the-veracode-numbers)
- [What's software worth?](#whats-software-worth)
- ["You're not building big enough"](#youre-not-building-big-enough)
- [Who can't afford it](#who-cant-afford-it)
  * [The math for Guatemala and the US](#the-math-for-guatemala-and-the-us)
  * [Open models need a lot of memory](#open-models-need-a-lot-of-memory)
- [The iPhone exception](#the-iphone-exception)
- [What still has value](#what-still-has-value)
- [To the resistance](#to-the-resistance)
- [The human touch](#the-human-touch)
- [Every number in the video](#every-number-in-the-video)
- [Three things I said wrong in the video](#three-things-i-said-wrong-in-the-video)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='tZHpTd9GNfU' %}

## Why I made this video

I get about three emails a day from people who built an app. They want me to try
it and review it on my channel, and some of them even send me a lifetime
license. And every time I ask myself the same question: why? If I need a
feature, I ask my AI agent and it builds it for me. So what's the purpose of
software now?

To be honest, I don't know the answer. I'm not a programmer, you know, I'm a
network engineer, so this is me thinking out loud. The video is about 10
minutes, so a lot didn't fit: the exact numbers, where each one comes from, the
full quotes and the things I said wrong. That's what this post is for. If I got
something wrong, tell me in the comments of the video.

## I'm not against AI

I want to make this clear first. I'm not against AI at all, I use it every
single day. An AI agent is a program that writes code and runs it for you. I run
all of my agents from Neovim, the text editor I live in: I type a line asking
for something in my daily note, an agent picks it up in the background, asks me
right there if it has a question, and writes the result under the same heading.

So I'm not here to say that AI is bad. I'm here because I build my own tools
now, and that makes me wonder what everyone else's tools are worth.

## Apps anyone can build

A lot of the apps in my inbox are clones of something that already exists: a
to-do app, a file manager, a screenshot tool. The names in this screenshot from
the video are made up, but the emails are real.

![Image](./../../assets/img/imgs/261211-purpose-inbox.avif)

Heisenbug, who is in my chat all the time, joked about it during a stream:
"please try my vibecoded clone of X". Vibe coding means you tell the AI what you
want, and you don't read the code. Simon Willison put it this way: "building
software with an LLM without reviewing the code it writes".

Five years ago, an app like that took skill and months of work. Today an agent
builds a version of it in a couple of hours. Not a perfect one, but one that
does what I need. That's my opinion, I don't have a number for it.

## Companies do it too

It's not just people like me. In October I had a stream with DistroTube, Matt
and Drew about AI and jobs, and Heisenbug joined the call. His company used
Datadog and PagerDuty. Datadog watches your servers and your apps, and PagerDuty
wakes someone up when something breaks. Those are paid tools, and they're not
cheap. This is what he said, at 1:14:38 of that stream:

> "I remember that at my work, sorry, in my current job, I was just like okay,
> we are using Datadog, we are using PagerDuty, we are using some tools. And but
> now we can automate and create all of them in one day and we did that. We
> created just like a service called Jarvis that is just like a mix of all of
> them. So we just review the PR and we are now the the bottleneck right?
> because they create like a lot of PRs, a lot of commits and now it's
> impossible for us to review the code."

So they built one tool that does the job of both. And look at the last part: now
the people are the slow part, because they can't review all the code.

## Is AI code slop?

Some people say the code AI writes is slop, garbage basically. I'm not a
programmer, so I don't know if the code is good or not. But it does get the job
done, at least what I need, and I see that it keeps getting better. I also have
a rule for this: I keep my slop to myself. I don't put it out there on GitHub
for people to use. That's a security risk I'm willing to take on my own
machines, not on yours. My dotfiles are public, so you can get some of the stuff
there.

### The METR numbers

METR is a research group that measured how fast developers work with AI.

![Image](./../../assets/img/imgs/261211-purpose-metr.avif)

- **2025:** experienced developers were 19% slower with AI.
- **2026 update:** the developers who came back for the new study looked about
  18% faster, but the range goes from 38% faster to 9% slower. The new recruits
  were about 4% faster.
- **In their own words:** "only very weak evidence". So take it with a grain of
  salt.

### The Veracode numbers

The problem is security. Veracode, a company that sells code security tools,
tested more than 100 AI models. In 45% of the tests, the AI picked an insecure
way to write the code.

![Image](./../../assets/img/imgs/261211-purpose-veracode.avif)

Veracode sells the fix for this problem, so keep that in mind too. The report is
linked in the sources.

## What's software worth?

For a long time, software was valuable because it was hard to make. You needed
skill, time and a team. That's not true anymore.

Think about gold. Gold is valuable because there's not a lot of it. Now imagine
we find gold under every house on the planet. What is gold worth at that point?
Pretty much nothing. That's how software feels to me right now. Everyone has
unlimited gold.

## "You're not building big enough"

Then you have the people who say you're just not building big enough: build
something huge, and AI can't touch you.

In February of 2024, Fortune reported that Sam Altman predicted a one-person
billion-dollar company "will happen". As far as I know, nobody has done it yet.

And Heisenbug's company rebuilt two big paid products in about a day. If big
products can be rebuilt that fast, big is not safe either. It doesn't matter if
it's a huge application or a small one.

## Who can't afford it

There's another side to this that I don't see a lot of people talk about. I'm
fortunate enough that I can pay $100 a month for Claude, the AI I use the most.
What about a student? What about a junior developer looking for their first job?

- **The free Claude plan** doesn't include Claude Code, its coding agent. Pro is
  $20 a month, and Max starts at $100.
- **Students get GitHub Copilot for free**, but GitHub's plans page says that
  for students "access to models is available through auto model selection
  only". So they can't choose which AI model they get.
- **Entry-level jobs:** in early 2026, only 4.5% of software development job
  posts on Indeed were for entry-level roles.

### The math for Guatemala and the US

I used the World Bank's GNI per capita for 2025, which is the country's income
divided by its people. It's not the same as a salary, but it's the number the
World Bank publishes for every country.

| Country       | Per year | Per month    | $100 is |
| ------------- | -------- | ------------ | ------- |
| Guatemala     | $6,360   | about $530   | 18.9%   |
| United States | $88,810  | about $7,400 | 1.35%   |

![Image](./../../assets/img/imgs/261211-purpose-guatemala.avif)

That's why I said "almost 20%" for Guatemala and "under 2%" for the US.

### Open models need a lot of memory

Yes, there are open models you can run on your own computer. The problem is the
memory they need:

- **A good one:** Qwen3-Coder-Next (80 billion parameters) needs about 46 GB of
  memory, even compressed to 4-bit, according to Unsloth's guide.
- **The best ones:** Qwen3-Coder-480B needs more than 150 GB, even compressed to
  1-bit.

That's a computer most students don't have.

## The iPhone exception

There's one place where buying an app still makes sense to me: the iPhone. I can
build an iPhone app for myself, no problem. Putting it on my phone is the hard
part.

![Image](./../../assets/img/imgs/261211-purpose-iphone.avif)

- **With a free Apple account,** the app stops working after 7 days, and you can
  only have 3 of them on the same phone.
- **To get past that,** you pay Apple $99 a year for the developer program.
- **Other app stores** exist only in Europe, Japan and Brazil, and Apple still
  checks those apps.

So on the iPhone, the code is not the hard part. Apple's gate is.

## What still has value

So is all software worthless now? I don't think so. This is what I think still
has value:

1. **The things the AI itself runs on.** The core of Linux, web browsers, the
   tools that turn code into programs, Neovim itself. Nobody vibe codes those,
   and the AI needs them to work. Even Neovim has a rule about it now. A pull
   request is a change you send to someone else's code, and since November 6th
   Neovim's CONTRIBUTING.md says "Do not send AI 'one-shot' PRs", a change the
   AI wrote in one go with nobody checking it.

   ![Image](./../../assets/img/imgs/261211-purpose-neovim-rule.avif)

2. **The things code can't copy.**
3. **Trust.** Your bank, your doctor, your security tools. When those break,
   someone has to answer for it.
4. **Hardware.** Heisenbug's company installs sensors on machines. On the same
   stream he said that part can't be automated, at least for now: a technician
   still has to go and install them by hand.
5. **The people who don't want to build.** Most people still won't, even if they
   can. If you're an indie developer, I think that's where you are: you sell the
   support, the community and the person behind the app.

## To the resistance

To everyone in the resistance, the people who are against all of this: I
understand how you feel. You used to provide value, and now a lot of that is
gone. For a lot of us, the purpose is gone too. And I know you wish you could
wake up from this nightmare. To be honest, I don't have any advice for what's
going on, I really don't. But hang in there.

## The human touch

Personally, I go up and down with all of this. The things that made me valuable
in the past, models do better now. Some days I feel depressed about it. Other
days I feel great, because I can build anything I want. But the things I build
are not special anymore. Everyone has unlimited gold, remember?

So what's left for me to offer? Maybe the human touch. You're not watching this
for the code. You're watching a person go through the same things you are. I
think that's the one thing the models can't give you. Not yet, at least.

## Every number in the video

| What I said                           | The number                                      | Source            |
| ------------------------------------- | ----------------------------------------------- | ----------------- |
| Experienced developers slower with AI | 19% (2025)                                      | METR              |
| The developers who came back, faster  | about 18%, range 38% faster to 9% slower (2026) | METR              |
| AI picked an insecure way             | 45% of tests, 100+ models                       | Veracode          |
| One-person billion-dollar company     | "will happen" (February 2024)                   | Sam Altman        |
| Claude Max                            | $100 a month, Free has no Claude Code           | Anthropic         |
| Average income in Guatemala           | $6,360 a year, about $530 a month (2025)        | World Bank        |
| $100 in Guatemala and the US          | 18.9% and 1.35%                                 | my math           |
| Entry-level software job posts        | 4.5% (Q1 2026)                                  | Indeed Hiring Lab |
| Memory for a good open model          | about 46 GB (4-bit)                             | Unsloth           |
| Memory for the best ones              | over 150 GB (1-bit)                             | Unsloth           |
| Free Apple account                    | 7 days, 3 apps per phone                        | Apple             |
| Apple Developer Program               | $99 a year                                      | Apple             |
| Neovim's rule                         | "Do not send AI 'one-shot' PRs" (November 2026) | Neovim            |

## Three things I said wrong in the video

- **"They can choose which AI model they get"** (about 6:25). I meant students
  **can't** choose: Copilot for students gives "auto model selection only". The
  screen says it right.
- **"I can't build an iPhone app for myself, no problem"** (about 7:00). I meant
  I **can** build it. Putting it on the phone is the hard part.
- **"He said that part can be automated"** (about 8:24). Heisenbug said it
  **can't** be automated, at least for now. The screen says it right.

## Sources

**Vibe coding and Heisenbug's company**

- [AI Code in the Linux Kernel - DistroTube, Matt and Drew Debate AI Doom and Jobs (October 27, 2026), Heisenbug at 1:14:38](https://youtu.be/UiucBnJ2UTY){:target="\_blank"}
- [Not all AI-assisted programming is vibe coding, Simon Willison (March 2025)](https://simonwillison.net/2025/Mar/19/vibe-coding/){:target="\_blank"}

**AI code quality**

- [METR uplift update (February 2026)](https://metr.org/blog/2026-02-24-uplift-update/){:target="\_blank"}
- [Veracode 2025 GenAI Code Security Report](https://www.veracode.com/reports/2025-genai-code-security-report/){:target="\_blank"}

**Building big**

- [Sam Altman and the one-person unicorn, Fortune (February 2024)](https://fortune.com/2024/02/04/sam-altman-one-person-unicorn-silicon-valley-founder-myth/){:target="\_blank"}

**Who can't afford it**

- [Claude pricing](https://claude.com/pricing){:target="\_blank"}
- [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans){:target="\_blank"}
- [World Bank GNI per capita, Guatemala and the US (2025)](https://api.worldbank.org/v2/country/GTM;USA/indicator/NY.GNP.PCAP.CD?date=2025){:target="\_blank"}
- [The labor market is tilting toward seniority, Indeed Hiring Lab (July 2026)](https://hiringlab.indeed.com/2026/07/23/the-labor-market-is-tilting-toward-seniority/){:target="\_blank"}
- [Qwen3-Coder-Next, Unsloth](https://unsloth.ai/docs/models/qwen3-coder-next){:target="\_blank"}

**The iPhone**

- [Apple membership comparison](https://developer.apple.com/support/compare-memberships){:target="\_blank"}
- [Apple Developer Program](https://developer.apple.com/programs/){:target="\_blank"}
- [Apple announces changes to iOS in Brazil (June 2026)](https://www.apple.com/newsroom/2026/06/apple-announces-changes-to-ios-in-brazil/){:target="\_blank"}
- [How to sideload apps on iOS, Engadget (November 2026)](https://engadget.com/2315074/how-to-sideload-apps-ios-even-in-united-states/){:target="\_blank"}

**What still has value**

- [Neovim CONTRIBUTING.md](https://github.com/neovim/neovim/blob/master/CONTRIBUTING.md){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  * [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
