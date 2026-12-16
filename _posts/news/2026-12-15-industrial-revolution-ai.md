---
title: "AI Is Taking Jobs. This Already Happened Once"
description: >-
  A lot of people say AI is the Industrial Revolution all over again, and I had
  no idea how that went for the people living it. So I went down the rabbit
  hole: the weavers, where the money went, the punched cards that led to IBM,
  and what the numbers say about jobs today. This post has every number from the
  video, where each one comes from, and the full quotes.
image:
  path: ./../../assets/img/imgs/261215-thux-industrial-revolution-ai.avif
date: '2026-12-16 00:11:39 +0000'
categories:
  - news
tags:
  - ai
  - jobs
  - history
  - industrial-revolution
  - programming
  - opinion
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Layoffs, and a weaver's breakfast](#layoffs-and-a-weavers-breakfast)
- [The weavers](#the-weavers)
  * [Why there were so many weavers](#why-there-were-so-many-weavers)
  * [What a weaver earned](#what-a-weaver-earned)
  * [The Luddites](#the-luddites)
- [Where the money went](#where-the-money-went)
  * [Engels' pause in numbers](#engels-pause-in-numbers)
  * [Companies don't care about people](#companies-dont-care-about-people)
- [From loom to code](#from-loom-to-code)
  * [Jacquard's cards](#jacquards-cards)
  * [Babbage and Lovelace](#babbage-and-lovelace)
  * [Hollerith and IBM](#hollerith-and-ibm)
- [Jobs nobody pictured](#jobs-nobody-pictured)
  * [Stenographers and typists](#stenographers-and-typists)
  * [The Harvard computers](#the-harvard-computers)
  * [Six in ten jobs](#six-in-ten-jobs)
- [Who pays this time](#who-pays-this-time)
  * [The Stanford study](#the-stanford-study)
  * [Software jobs and code written by AI](#software-jobs-and-code-written-by-ai)
  * [Network admins like me](#network-admins-like-me)
- [Video games and GPT-6.3 Astra](#video-games-and-gpt-63-astra)
- [Why would a client pay you?](#why-would-a-client-pay-you)
- [Every number in the video](#every-number-in-the-video)
- [Four things I said in the video that need more detail](#four-things-i-said-in-the-video-that-need-more-detail)
- [Sources](#sources)
- [Picture credits](#picture-credits)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='zb_9IT4K14g' %}

## Layoffs, and a weaver's breakfast

In the companies I've worked for, I'm seeing a lot of layoffs. In some of those
teams, work that used to take ten people, two people do now. Two highly skilled
people with a good taste for automating stuff, because it all comes down to
automation, right?

A lot of people say this already happened before, with the Industrial
Revolution. To be honest, I had no idea how that went for the people living it.
I'm not a historian, I'm a network engineer, so I went down this rabbit hole
while making the video. The video is about 11 minutes, so a lot didn't fit: the
exact numbers, the full quotes, where each one comes from and the parts I had to
simplify. That's what this post is for. If I got something wrong, tell me in the
comments of the video.

The video starts with a breakfast. In 1840, the British government published a
set of reports about the handloom weavers. In the one for the West of England,
the commissioner wrote down what one wool weaver in Gloucestershire told him.
These are the exact words:

> "A journeyman weaver, named William Evans, states that 'his breakfast is warm
> water with a little salt or some pepper in it, and a crust of bread--but he
> cannot have enough of that at times.'"

A journeyman is a trained worker who works for someone else. So that's warm
water and a crust of bread, and some days not even that.

Now compare that to 1806. According to the wage numbers George Wood put together
in 1910, which Daron Acemoglu and Simon Johnson use in their 2024 paper, a
cotton weaver made about 20 shillings a week in 1806. Factory workers made
about 10. So a weaver earned about twice a factory worker's pay. That was a good
job. By 1840, a weaver in England couldn't even afford a real breakfast.

## The weavers

Okay, first, what is a handloom weaver? A weaver makes cloth by hand, on a big
wooden frame called a loom. You push threads up and down and pass another thread
through the middle, over and over.

### Why there were so many weavers

I didn't know this: for a while, machines made weaving a great job. Machines
were spinning cotton thread really fast, so there was a lot of cheap thread, and
somebody had to weave it. Robert Allen, an economic historian at Oxford, wrote
it like this in 2016:

> "With the expansion of factory spinning in the 1780s, the demand for hand loom
> weavers soared in order to process the newly available cheap yarn."

Manufacturers told a committee of the House of Commons in 1780 that "there are
Three Times as many Looms employed now as there were Ten Years ago". So a lot of
people became weavers:

| Year | Cotton handloom weavers in Britain |
| ---- | ---------------------------------- |
| 1780 | about 37,000                       |
| 1820 | about 240,000                      |
| 1850 | about 40,000 to 43,000             |
| 1862 | about 3,000                        |

The 1780, 1820 and 1850 numbers are from Nicholas Crafts (2020), who cites
Allen. Wood's table gives 240,000 for the 1820s, 40,000 for 1850 and 3,000
for 1862. That's why in the video I said "about a quarter of a million" for the
1820s and "only a few thousand" for 1862.

The problem is that pay was already falling before the power loom, the loom run
by steam, was a big deal. There were too many weavers. Wood counted only about
3,000 power-loom workers in 1813 and 11,000 in 1820, against about 240,000
handloom weavers. That grew to 49,000 in 1825 and 75,000 in 1833. The historian
E. P. Thompson wrote that "It is an over-simplification to ascribe the cause of
the debasement of the weavers' conditions to the power-loom." That's why the
video says "too many weavers" first, and "later, power looms spread".

### What a weaver earned

Shillings don't mean much today, so I'll put the numbers next to each other. A
shilling was 12 pence (d), and these are weekly averages from Wood's table:

| Year | A cotton weaver's week of pay                         |
| ---- | ----------------------------------------------------- |
| 1805 | 276d, about 23 shillings (the top)                    |
| 1806 | 240d, about 20 shillings                              |
| 1820 | 99d, a little over 8 shillings                        |
| 1830 | 75d, 6 shillings and 3 pence, about a quarter of 1805 |

The MIT Stone Center put it this way: "Handloom weavers had previously earned
twice as much as factory workers. By 1820, they earned 25% less."

The flour numbers in the video come from Parliament. On July 28, 1835, a member
of Parliament, John Maxwell, told the House of Commons about "a very intelligent
Hand-loom Weaver, who was examined before the late Committee of the House". This
is what he said, from Hansard, the record of what is said in Parliament:

> "in 1797 his wages amounted to 26s. and 27s. per week, with which he could
> command 281 pounds of flour ... whereas in 1834 his wages were reduced to 5s.
> 6d. a-week, notwithstanding he gave two hours additional labour a day, with
> which he could only command 81 pounds of flour"

So 81 out of 281 is 29%. Same man, more hours, and less than a third of the
food.

### The Luddites

Earlier, in 1811 and 1812, some textile workers fought back, smashing machines.
They were called the Luddites. From what I read in Thompson's book, it started
with the stocking knitters in Nottinghamshire in 1811, then the croppers in
Yorkshire (they finished wool cloth) and cotton workers in Lancashire in 1812.
Most of them were not handloom weavers.

The government came down hard. JSTOR Daily says the 1812 law "made the
destruction of mechanized looms a capital felony", a crime you could be hanged
for. At the trials in York in January 1813, 17 men were sentenced to hang,
according to Thompson and JSTOR Daily. Some for a murder, the rest for an attack
on a mill or raids for weapons.

Today, people call the ones against AI Luddites. I call them the resistance,
people who see AI as a nightmare. A lot of them lost value they spent years
building. And from what I read, the Luddites weren't against machines in
general. They were against machines being used to cut their pay. Thompson wrote:

> "the conventional picture of the Luddism of these years as a blind opposition
> to machinery as such becomes less and less tenable. What was at issue was the
> 'freedom' of the capitalist to destroy the customs of the trade, whether by
> new machinery, by the factory-system, or by unrestricted competition,
> beating-down wages, undercutting his rivals, and undermining standards of
> craftsmanship."

The historian Eric Hobsbawm wrote in 1952 that "The great East Midland movements
of 1811-12 were not, as we have seen, directed against new machinery at all." He
called that kind of protest "collective bargaining by riot". So to the
resistance, I don't think you're wrong to be angry.

## Where the money went

But the country was getting richer, right? So where did the money go? Robert
Allen estimated it in a 2009 paper. He calls this period "Engels' pause", after
Friedrich Engels: output went up, but pay barely moved.

> "output per worker rose by 46% between 1780 and 1840. Over the same period,
> Feinstein's real wage index rose by only 12%."

Real pay means what the money could actually buy, after prices. So the machines
made a lot more stuff, but workers didn't get much of it.

### Engels' pause in numbers

These are Allen's numbers:

| Period    | Output per worker | Real pay |
| --------- | ----------------- | -------- |
| 1780-1840 | up 46%            | up 12%   |
| 1840-1900 | up 90%            | up 123%  |

- **Profits:** Allen found that the rate of profit "roughly doubled" between
  1800 and 1840.
- **Workers' share:** the part of the country's income that went to workers
  "dropped from 50% in 1801 to 45% in 1841".
- **When pay caught up:** between 1830 and 1860, pay still grew slower than
  output (0.86% a year against 1.12%). Between 1860 and 1900 it grew faster
  (1.61% against 1.03%).

Other historians think the gap was smaller. More on that in the section about
the things I said that need more detail. So yes, in the end, life got better.
But by Allen's numbers, workers waited about 60 years for their pay to catch up.
If you were a weaver in 1820, that's pretty much your whole life.

### Companies don't care about people

So this is a reminder for today too. I think companies don't care about people,
they care about maximizing their own profit. If people go broke, it doesn't
matter to them. They're not humanists. They're greedy, selfish money-making
machines. And yes, I work at a company too. I'm talking about how companies
work, not the people in them.

## From loom to code

Now, there's a part of this story I didn't know at all. Looms gave computers one
of their first ideas: instructions on cards.

### Jacquard's cards

According to the Computer History Museum, in 1801 a Frenchman, Joseph Marie
Jacquard, showed a loom in Lyon that let unskilled workers weave complex
patterns in silk. The Science Museum in London dates his invention to 1804, the
year of the patent.

It read the pattern from cards with holes punched in them. The Science Museum
explains it better than I can:

> "When a card is pushed towards a set of pins on the jacquard head, where there
> are punched holes, the pins go through, activating corresponding hooks which
> raise their warp threads. Where there are no holes, the pins press against the
> card, stopping the corresponding hooks from raising their threads."

So a hole means a thread goes up, no hole means it stays down. Change the cards,
and the same loom weaves a different pattern. That's pretty much a program,
right?

In 1839, the company Didier, Petit and Co. wove a portrait of Jacquard in silk,
using about 24,000 cards.

### Babbage and Lovelace

Charles Babbage, an English mathematician, had one of those portraits hanging at
home. He wrote about it in his autobiography in 1864: "a portrait of Jacquard,
which was at that time hanging up in my drawing-room, as it would greatly assist
in explaining the nature of Calculating Machines."

His idea was the Analytical Engine, a machine that could calculate, and it would
read its instructions from punched cards. Babbage himself wrote that "The
analogy of the Analytical Engine with this well-known process is nearly
perfect." It had a "store" to keep numbers and a "mill" to work on them. Today
we would call those the memory and the processor.

Babbage never finished building it. The Science Museum, which has the trial
model, says "Only part of the machine as a trial piece was completed before
Babbage's death in 1871."

In 1843, Ada Lovelace wrote notes for a paper about the machine, and in Note A
she wrote the famous line:

> "We may say most aptly, that the Analytical Engine weaves algebraical patterns
> just as the Jacquard-loom weaves flowers and leaves."

She meant it could do math the way the loom makes patterns.

### Hollerith and IBM

Then, in 1890, the United States counted its people with punched cards. The
census before that one, in 1880, wasn't done being tabulated until 1887, so
about seven years. With Herman Hollerith's machines, the US Census Bureau says
the 1890 count "finished months ahead of schedule and far under budget".

IBM describes Hollerith as "a young engineer and former census clerk". He
started the Tabulating Machine Company in 1896. In 1911 it was joined with two
other companies into C-T-R, and in 1924 C-T-R was renamed International Business
Machines. So through mergers, his company became IBM.

So too many weavers, and then the power loom, crushed the weavers. But a loom
also gave us one of the first ideas of a program.

## Jobs nobody pictured

Now, the jobs. A lot of jobs showed up, or got way bigger, in ways nobody in
1820 could picture. Most of the numbers I found here are from the United States.

### Stenographers and typists

A stenographer is a person who writes down speech fast, in shorthand. Donald
Hoke wrote a paper in 1979 called "The Woman and the Typewriter":

- **1870:** the US counted 154 stenographers. Only 7 of them were women, 4.5%.
- **July 1, 1874:** the Sholes and Glidden typewriter went on sale.
- **1900:** "the proportion of women was 76.7 percent" of stenographers and
  typists. More than three in four.

### The Harvard computers

Back then, a computer was a person who did math by hand. In 1881, Williamina
Fleming started working full time as one at the Harvard College Observatory.
According to the American Institute of Physics, in 1900 Fleming made about 50
cents an hour, and most of the other women computers made 25 cents an hour.
Today a computer is a machine, and that job is gone.

### Six in ten jobs

An economist at MIT, David Autor, looked at how new jobs show up. In MIT News in
May 2026, his work with Chin, Salomons and Seegmiller is summed up like this:
"about 6 in 10 US jobs in 2018 were in specialties that broadly emerged after
1940". The same article says a lot of the new work is done by young college
graduates in cities.

So the new jobs came. But I couldn't find any study that follows the weavers
into those jobs. From what I read, those jobs came decades later, so they went
to a new generation. Many of them were young, and many were women.

## Who pays this time

So, is this happening again?

### The Stanford study

In August 2026, researchers at Stanford (Brynjolfsson, Chandar and Chen) looked
at US payroll data from ADP, the payroll company, up to June 2026. They looked
at young workers, 22 to 25, in jobs where AI does a lot. These are their words:

> "employment of young workers (ages 22-25) in AI-exposed occupations now stands
> 19% below where it would be had it kept pace with that of their less-exposed
> peers; experienced workers show no comparable gap."

And this part matters:

> "It operates primarily through reduced hiring of young workers rather than
> increased separations."

So young people mostly aren't getting fired, companies just hire fewer of them.
The authors call their numbers early, descriptive indicators, not proof that AI
caused it.

### Software jobs and code written by AI

- **Indeed:** on the job site Indeed, software developer posts were at 81.9 on
  December 4, 2026, where February 1, 2020 is 100 (the FRED series from the St.
  Louis Fed). That's about 18% below early 2020. In July, Indeed's Hiring Lab
  said "71% of the increase in software development job postings between May
  2025 and May 2026 is from senior roles".
- **Google:** in April 2026, Sundar Pichai wrote that "75% of all new code at
  Google is now AI-generated and approved by engineers, up from 50% last fall."
- **Anthropic:** "As of May 2026, more than 80% of the code we merge into
  Anthropic's codebase was authored by Claude." Merging is when a change is
  accepted into the main code. Keep in mind those last two are the companies
  talking about themselves.

### Network admins like me

For network and computer systems admins, the Bureau of Labor Statistics expects
323,600 jobs in 2025 to go down to 310,400 by 2035, 4% fewer. That forecast
doesn't mention AI. It says the work is "increasingly being done by software
developers focused on DevOps", "outsourced to companies who provide
Networks-as-a-Service", and that "systems administrators are increasingly
automating routine tasks". To be honest, the data for IT jobs is still thin.

## Video games and GPT-6.3 Astra

Video games are a clearer case. Amir Satvat keeps a public count of game
industry layoffs. GamesBeat reported his numbers in July 2026: "The five-year
cumulative total (2022-2026P) now stands at an estimated 58,087 layoffs." The P
means 2026 is a projection, his estimate for the rest of the year.

| Year | Game industry layoffs (Satvat)                |
| ---- | --------------------------------------------- |
| 2022 | about 8,500                                   |
| 2023 | about 10,500                                  |
| 2024 | 15,631                                        |
| 2025 | 9,197                                         |
| 2026 | 14,259 projected (9,781 confirmed by July 26) |

Not all of that is AI, but that's a lot of people. And the people making games
don't like it either. In the 2026 State of the Game Industry survey from GDC,
the Game Developers Conference, 52% said generative AI has a negative impact on
the industry, "up from 30% last year and 18% the year before".

In December, OpenAI released GPT-6.3 Astra. The ChatGPT release notes for
December 11, 2026 say "We're rolling out GPT-6.3 Astra with improvements to
coding, visual design, and analysis." Wccftech reported that a developer named
Shikhar made a game demo like Cyberpunk 2077 with it, and with Unreal Engine 5,
Blender and the fal platform, "reportedly put together in just 12 hours".
Wccftech also said "the extent of human intervention required for this
particular project remains unclear", and that it's "still a far cry from a fully
fledged AAA video game".

It's a demo, not a finished game. To be honest, that demo still looks like
low-quality AI slop to me. But I think AI is only going to get better and
better. For my own stuff, I use these tools every day.

But I think even seniors are going to feel it. For juniors, it's going to get
way worse. To move fast with AI you need a subscription, and that costs money. I
talked about that in my last video,
[I Can Build Anything Now. That's the Problem](https://youtu.be/tZHpTd9GNfU){:target="\_blank"},
and the numbers are in
[its blog post](https://linkarzu.com/posts/news/purpose-of-software/){:target="\_blank"}.

One of the benefits that I see is that you don't need a huge company anymore.
One person can be a one-man band, and compete with big companies at a smaller
scale. A really smart person, even without much experience, can be augmented
with AI. That person can now build the product a whole team built in the past. I
think AI can help with the things you don't have experience with. But building
is only one part.

## Why would a client pay you?

But if you build things for other people, then there's another question. Why
would a client pay you to build something, if they can build it with AI?

I think not everyone wants to build something from scratch and maintain it. A
few of us take that responsibility, but a regular person out there won't. And
the clanker, the AI, is not good enough to do everything by itself just yet.
We'll see how that plays out in the future. But as of now, I think skilled
people who build and maintain things are still good, for a few years at least,
hopefully.

Last time, pay took about 60 years to catch up, and one generation of weavers
paid for it. This time, I think it's the people starting out.

## Every number in the video

| What I said                                         | The number                                 | Source                         |
| --------------------------------------------------- | ------------------------------------------ | ------------------------------ |
| William Evans' breakfast                            | warm water, salt or pepper, a crust (1840) | Hand-Loom Weavers' report      |
| A cotton weaver earned about twice a factory worker | about 20s against 10s a week (1806)        | Wood, via Acemoglu and Johnson |
| Handloom weavers in the 1820s                       | about a quarter of a million               | Wood, Allen, Crafts            |
| Flour a week of pay bought                          | 281 pounds (1797), 81 pounds (1834)        | Hansard, 1835                  |
| More hours                                          | two more hours a day                       | Hansard, 1835                  |
| The Luddites                                        | 1811 and 1812                              | Thompson                       |
| Weavers left in 1862                                | about 3,000                                | Wood, via Acemoglu and Johnson |
| What each worker produced                           | up 46% (1780-1840)                         | Allen, 2009                    |
| Real pay                                            | up 12% (1780-1840)                         | Allen, 2009                    |
| Rate of profit                                      | roughly doubled (1800-1840)                | Allen, 2009                    |
| Waiting for pay to catch up                         | about 60 years                             | Allen, 2009                    |
| Jacquard's loom                                     | patented 1804                              | Science Museum                 |
| Cards in the silk portrait                          | about 24,000 (1839)                        | Science History Institute      |
| Lovelace's line                                     | 1843, Note A                               | Lovelace                       |
| US census with punched cards                        | 1890, months ahead of schedule             | US Census Bureau               |
| Stenographers in the US                             | 154 (1870)                                 | Hoke                           |
| First typewriters on sale                           | 1874                                       | Hoke                           |
| Women stenographers and typists                     | 76.7% (1900)                               | Hoke                           |
| Women computers at Harvard                          | 25 cents an hour (1900)                    | American Institute of Physics  |
| US jobs in work that began after 1940               | about 6 in 10 (2018)                       | Autor and others, via MIT News |
| Young workers in jobs where AI does a lot           | 19% fewer than expected                    | Stanford, August 2026          |
| Software developer posts                            | about 18% below early 2020                 | Indeed, via FRED               |
| Google's new code written by AI                     | 75%                                        | Google, April 2026             |
| Anthropic's code written by Claude                  | over 80% (as of May 2026)                  | Anthropic                      |
| Network and systems admin jobs                      | 4% fewer by 2035                           | Bureau of Labor Statistics     |
| Game industry layoffs                               | about 58,000 (2022-2026, 2026 projected)   | Amir Satvat, via GamesBeat     |
| GPT-6.3 Astra                                       | December 11, 2026                          | OpenAI                         |
| The game demo                                       | reportedly 12 hours                        | Wccftech                       |

## Four things I said in the video that need more detail

- **The 1806 weaver and William Evans.** The weaver who earned twice a factory
  worker's pay in 1806 is a cotton weaver, from Wood's averages. William Evans
  was a wool weaver in Gloucestershire, a different trade in a different part of
  England. That's why the video says "a weaver in England" for 1840, not the
  same weaver.
- **"About a quarter of a million" and "a few thousand".** These are historians'
  estimates, not a count. Wood himself said his early numbers were "not intended
  so much for definite estimates". The historian Bythell said "200,000 to
  250,000 will not over-represent" the peak, and Allen says "close to a quarter
  million". The 3,000 for 1862 is Wood's estimate only.
- **The 46% and 12%, and the 60 years.** Nicholas Crafts went back over Allen's
  numbers in 2020 and got smaller gaps: output up about 39%, and real pay up 18%
  using Allen's own prices, or 35% to 46.5% with other wage series. He also says
  "labour's share of national income changed little". So the size of the gap is
  still argued about. The 60 years is from 1780 to 1840. By Allen's numbers, pay
  only grew faster than output after about 1860, so you could also say longer.
- **From loom to IBM.** Babbage and Lovelace wrote down that they took the idea
  from Jacquard's cards. I didn't find a source that says Hollerith took his
  idea from the loom, and from what I read, today's computers didn't come from
  Babbage's machine either. So the cards are one of the first ideas of a
  program, not a straight line from the loom to your computer.

<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
 
<!-- tip=green, info=blue, warning=yellow, danger=red -->
 
> Most of the 1800s numbers in this post are estimates by historians, built from old records. Read them as "about", not as exact counts.
{: .prompt-warning }
 
<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

## Sources

**The weavers**

- [Reports from Assistant Hand-Loom Weavers' Commissioners, William Evans (1840)](https://archive.org/details/reports-from-assistant-hand-loom-weavers-commissioners_1840-1841_part-4){:target="\_blank"}
- [Learning from Ricardo and Thompson: Machinery and Labor in the Early Industrial Revolution, and in the Age of AI, Acemoglu and Johnson (2024)](https://economics.mit.edu/sites/default/files/2024-04/Learning%20from%20Ricardo%20and%20Thompson%20-%20Machinery%20and%20Labor%20in%20the%20Early%20Industrial%20Revolution%20-%20and%20in%20the%20Age%20of%20AI.pdf){:target="\_blank"}
- [MIT Stone Center research insight (May 2026)](https://shapingwork.mit.edu/wp-content/uploads/2026/05/Stone-Center-Research-Insight_Industrial-Revolution-and-AI.pdf){:target="\_blank"}
- [Robert Allen, Oxford Discussion Paper 142 (2016)](https://ora.ox.ac.uk/objects/uuid:91793a57-9a64-47cc-8b57-189f1c775939/files/s4t64gn545){:target="\_blank"}
- [Hand-loom weavers, Hansard, House of Commons (July 28, 1835)](https://api.parliament.uk/historic-hansard/commons/1835/jul/28/hand-loom-weavers){:target="\_blank"}
- [Sugden and Erickson, Cambridge Working Papers in Economic and Social History 36](https://www.econsoc.hist.cam.ac.uk/docs/CWPESH36.pdf){:target="\_blank"}
- E. P. Thompson, The Making of the English Working Class (1963), chapters 9 and
  14
- [The Machine Breakers, Eric Hobsbawm (1952)](https://libcom.org/article/machine-breakers-eric-hobsbawm){:target="\_blank"}
- [Luddites on Trial, JSTOR Daily](https://daily.jstor.org/luddites-on-trial){:target="\_blank"}

**Where the money went**

- [Engels' pause, Robert Allen (2009)](https://www.nuffield.ox.ac.uk/Users/Allen/engelspause.pdf){:target="\_blank"}
- [Real wages, Nicholas Crafts (2020)](https://warwick.ac.uk/fac/soc/economics/research/workingpapers/2020/twerp_1268_-_crafts.pdf){:target="\_blank"}

**From loom to code**

- [1801: Punched cards control Jacquard loom, Computer History Museum](https://www.computerhistory.org/storageengine/punched-cards-control-jacquard-loom/){:target="\_blank"}
- [Ribbon loom with jacquard head, Science Museum Group](https://collection.sciencemuseumgroup.org.uk/objects/co8404795/ribbon-loom-with-jacquard-head){:target="\_blank"}
- [The French Connection, Science History Institute (2015)](https://www.sciencehistory.org/stories/magazine/the-french-connection/){:target="\_blank"}
- [Passages from the Life of a Philosopher, Charles Babbage (1864)](https://www.gutenberg.org/ebooks/57532){:target="\_blank"}
- [Analytical Engine trial model, Science Museum](https://collection.sciencemuseumgroup.org.uk/objects/co62245/babbages-analytical-engine-1834-1871-trial-model){:target="\_blank"}
- [Ada Lovelace's notes (1843)](https://www.fourmilab.ch/babbage/sketch.html){:target="\_blank"}
- [Tabulation and processing, US Census Bureau](https://www.census.gov/about/history/bureau-history/census-innovations/technology/tabulation-and-processing.html){:target="\_blank"}
- [The origins of IBM, IBM](https://www.ibm.com/history/ctr-and-ibm){:target="\_blank"}

**Jobs nobody pictured**

- [The Woman and the Typewriter, Donald Hoke (1979)](https://thebhc.org/drupal10/web/sites/default/files/beh/BEHprint/v008/p0076-p0088.pdf){:target="\_blank"}
- [Williamina Fleming, American Institute of Physics](https://www.aip.org/williamina-fleming-computers){:target="\_blank"}
- [Labor status of the women computers, American Institute of Physics](https://www.aip.org/history/harvard-observatory/labor-status-women-computers){:target="\_blank"}
- [David Autor, MIT News (May 2026)](https://news.mit.edu/2026/technology-creates-jobs-young-skilled-workers-ai-0521){:target="\_blank"}

**Who pays this time**

- [Canaries in the Coal Mine?, Stanford Digital Economy Lab (August 2026)](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf){:target="\_blank"}
- [Indeed software development job postings, FRED](https://fred.stlouisfed.org/series/IHLIDXUSTPSOFTDEVE){:target="\_blank"}
- [AI and Job Postings: From Destruction to Creation?, Indeed Hiring Lab (July 2026)](https://hiringlab.indeed.com/?p=20708){:target="\_blank"}
- [Sundar Pichai at Cloud Next 2026, Google](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/){:target="\_blank"}
- [When AI builds itself, Anthropic (2026)](https://www.anthropic.com/institute/recursive-self-improvement){:target="\_blank"}
- [Network and Computer Systems Administrators, Bureau of Labor Statistics](https://www.bls.gov/ooh/computer-and-information-technology/network-and-computer-systems-administrators.htm){:target="\_blank"}

**Video games and GPT-6.3 Astra**

- [Game industry layoffs projected to hit 14,259 in 2026, Amir Satvat, GamesBeat (July 2026)](https://gamesbeat.com/game-industry-layoffs-projected-to-hit-14259-in-2026-amir-satvat/){:target="\_blank"}
- [GDC 2026 State of the Game Industry](https://gdconf.com/article/gdc-2026-state-of-the-game-industry-reveals-impact-of-layoffs-generative-ai-and-more/){:target="\_blank"}
- [ChatGPT release notes, OpenAI](https://help.openai.com/en/articles/6825453-chatgpt-release-notes){:target="\_blank"}
- [Introducing GPT-6.3 Astra, OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/){:target="\_blank"}
- [GPT-6.3 Astra game demo in 12 hours, Wccftech (December 2026)](https://wccftech.com/openais-gpt-6-3-astra-helps-build-stunning-cyberpunk-2077-like-game-demo-in-just-12-hours-using-unreal-engine-5/){:target="\_blank"}

## Picture credits

- [Portrait of Ada Lovelace (c.1840), Alfred Edward Chalon, Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=28131684){:target="\_blank"}
- [Analytical Engine trial model, Science Museum, Bruno Barral (ByB), CC BY-SA 2.5, via Wikimedia Commons](https://commons.wikimedia.org/?curid=6839854){:target="\_blank"}
- [Babbage's Analytical Engine, 1834-1871, Science Museum London / Science and Society Picture Library, CC BY-SA 2.0, via Wikimedia Commons](https://commons.wikimedia.org/?curid=28024313){:target="\_blank"}
- [Census clerk using a pantograph punch (c.1908), U.S. Census Bureau, Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=61119180){:target="\_blank"}
- [Charles Babbage (1860), Unknown photographer, Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=15392737){:target="\_blank"}
- [Reports from Assistant Hand-Loom Weavers' Commissioners, Part V (1840), W. A. Miles, public domain, scan via Internet Archive (University of London Library)](https://archive.org/details/reports-from-assistant-hand-loom-weavers-commissioners_1840-1841_part-4){:target="\_blank"}
- [Hand Loom Weaver, Frederick William Jackson (Manchester Art Gallery), CC BY-SA 3.0, via Wikimedia Commons](https://commons.wikimedia.org/?curid=14155133){:target="\_blank"}
- [Hansard's Parliamentary Debates, 3rd series, vol. 29 (1835), public domain, scan via Internet Archive](https://archive.org/details/parliamentary-debates_june-august-1835_29){:target="\_blank"}
- [Harvard computers (c.1891), Harvard College Observatory, Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=10392913){:target="\_blank"}
- [Herman Hollerith (c.1888), Charles Milton Bell, Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=68180927){:target="\_blank"}
- [The Hollerith census tabulator, Erik Pitti, CC BY 2.0, via Wikimedia Commons](https://commons.wikimedia.org/?curid=80779181){:target="\_blank"}
- [Hollerith punched card (1895), Unknown, Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=30538485){:target="\_blank"}
- [Hollerith tabulator and sorting box (replica), Adam Schuster, CC BY 2.0, via Wikimedia Commons](https://commons.wikimedia.org/?curid=13310425){:target="\_blank"}
- [Jacquard loom cards, Robert-brook, CC0, via Wikimedia Commons](https://commons.wikimedia.org/?curid=162618615){:target="\_blank"}
- [A Jacquard loom showing information punchcards, Stephencdickson, CC BY-SA 4.0, via Wikimedia Commons](https://commons.wikimedia.org/?curid=79746138){:target="\_blank"}
- [Joseph Marie Jacquard (1839), woven silk, Didier, Petit et Cie, The Metropolitan Museum of Art, Bequest of William G. Jenkins, 1931, public domain](https://www.metmuseum.org/art/collection/search/222531){:target="\_blank"}
- [The Leader of the Luddites (1812), Unknown artist, Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=2603296){:target="\_blank"}
- [Sketch of the Analytical Engine, Notes by A.A.L. (Ada Lovelace), Scientific Memoirs vol. 3 (1843), public domain, scan via Internet Archive](https://archive.org/details/india.history.resource.53369){:target="\_blank"}
- [Power loom weaving (1835), Thomas Allom (illustrator), J. Tingle (engraver), Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=9430141){:target="\_blank"}
- [Sholes-Glidden 1874, Dr. Bernd Gross, CC BY-SA 4.0, via Wikimedia Commons](https://commons.wikimedia.org/?curid=47081077){:target="\_blank"}
- [Sholes & Glidden typewriter (Remington No. 1), Daderot, CC0, via Wikimedia Commons](https://commons.wikimedia.org/?curid=30867244){:target="\_blank"}
- [Webkeller im Kanton Appenzell, Kaspar Burkhardt, Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=124610242){:target="\_blank"}
- [Williamina Fleming (c.1890s), Unknown photographer (Harvard College Observatory), Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=9430839){:target="\_blank"}
- [Woman typist (1900), Unknown photographer (Library of Congress), Public domain, via Wikimedia Commons](https://commons.wikimedia.org/?curid=67988463){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
