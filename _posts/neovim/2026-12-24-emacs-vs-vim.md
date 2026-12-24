---
title: "Emacs vs Vim: 50 Years Later, Why Are They Still Fighting?"
description: >-
  Emacs and Vim users have been fighting for decades, so I went and read what
  the people who made them said. This post goes from Bill Joy writing vi over a
  slow phone line to the Church of Emacs, Vim on an Amiga and the Neovim fork,
  with their full quotes, commands to try each editor, and every source.
image:
  path: ./../../assets/img/imgs/261224-thux-emacs-vs-vim.avif
date: '2026-12-24 14:51:30 +0000'
categories:
  - neovim
tags:
  - neovim
  - vim
  - emacs
  - vi
  - text-editor
  - history
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Why I made this video](#why-i-made-this-video)
- [1976: vi and a slow phone line](#1976-vi-and-a-slow-phone-line)
  * [How slow is 300 baud](#how-slow-is-300-baud)
  * [Commands and text](#commands-and-text)
- [Why H, J, K and L](#why-h-j-k-and-l)
- [1976: Emacs in a lab at MIT](#1976-emacs-in-a-lab-at-mit)
- [The Church of Emacs](#the-church-of-emacs)
- [How do you exit Vim](#how-do-you-exit-vim)
- [1988: Vim on an Amiga](#1988-vim-on-an-amiga)
- [2014: the Neovim fork](#2014-the-neovim-fork)
- [Which one is for you](#which-one-is-for-you)
  * [Install them](#install-them)
  * [Tetris and a therapist inside Emacs](#tetris-and-a-therapist-inside-emacs)
  * [Write your own command](#write-your-own-command)
- [Would you like to see them all in one call](#would-you-like-to-see-them-all-in-one-call)
- [The timeline](#the-timeline)
- [Things I said in the video that need more detail](#things-i-said-in-the-video-that-need-more-detail)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='OiYtbk488ek' %}

## Why I made this video

Programmers have been fighting over text editors for decades. One side has its
own church, with a saint and everything. The other side won't touch a mouse.
They're called Emacs and Vim, and the story starts in 1976.

Neovim is my favorite text editor, but on this channel I've talked with people
from both sides, and I wanted to know where the fight comes from. The video is
about 5 minutes, so a lot didn't fit: the full quotes, the dates, the commands
to try each editor yourself, and every source. That's what this post is for. If
I got something wrong, tell me in the comments of the video.

## 1976: vi and a slow phone line

A text editor is a program for writing plain text, like code. Bill Joy went to
Berkeley, in California, in 1975 as a student. In an interview from 1984 he said
what started it all was that they got some ADM-3As, a terminal with a screen
where you could move the cursor around. He even remembered the day he designed
the screen editor:

> I remember right after Carter got elected, I was sitting in my apartment in
> Albany, CA, on a Saturday listening to people call Carter and ask stupid
> questions while I designed the screen editor.

Carter was elected in November of 1976. That editor is vi, the grandfather of
Vim.

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261224-emacs-vim-adm-3a.avif){: width="500" }
_The ADM-3A terminal. Photo from
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Adm3aimage.jpg){:target="\_blank"},
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/){:target="\_blank"}_

He worked on it from home, over a phone line. This is how he told it years
later:

> So I had a terminal at home and a 300 baud modem so the cursor could move
> around and I just stayed up all night for a few months and wrote vi.

And when they asked him if he really wrote it in one weekend, like everybody
says:

> No. It took a long time. It was really hard to do because you've got to
> remember that I was trying to make it usable over a 300 baud modem. That's
> also the reason you have all these funny commands.

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261224-emacs-vim-modem.avif){: width="500" }
_An old modem, you put the phone on top of it. Photo by G. Edward Johnson,
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Acoustic_coupler_20041015_175456_1.jpg){:target="\_blank"},
public domain_

### How slow is 300 baud

300 baud is about 30 letters a second. A screen of 24 lines with 80 letters each
is 1,920 letters, so a full screen takes about 64 seconds. You can see it in
your own terminal, this prints a text file at that speed:

```bash
while IFS= read -r -n1 c; do printf '%s' "${c:-
}"; sleep 0.033; done < ~/.zshrc
```

Run it in `bash`, and press `Ctrl+C` when you get tired of it.

### Commands and text

vi has modes. In one, the letters are commands, and in the other, they type
text. For example, `dd` deletes a line in the first one, and in the second one
it just types two letters. You press `i` to start typing, and `Escape` to go
back to the commands.

## Why H, J, K and L

To move around in vi you press `h`, `j`, `k` and `l`. Look at the keyboard of
the ADM-3A, the arrows are printed on those four letters:

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261224-emacs-vim-hjkl.avif)
_The ADM-3A keyboard. Drawing from
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:KB_Terminal_ADM3A.svg){:target="\_blank"},
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/){:target="\_blank"}_

Ars Technica says vi used those keys "because the ADM-3A keyboard had arrows
printed on the keys with those letters". Fifty years later, people still move
with the same four keys.

## 1976: Emacs in a lab at MIT

That same year, Emacs was born in a lab at MIT, near Boston. Bill Joy explained
the difference better than anyone:

> The people doing Emacs were sitting in labs at MIT with what were essentially
> fibre-channel links to the host, in contemporary terms. They were working on a
> PDP-10, which was a huge machine by comparison, with infinitely fast screens.

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261224-emacs-vim-pdp-10.avif){: width="500" }
_A PDP-10 at the Living Computer Museum. Photo from
[Wikimedia Commons](https://commons.wikimedia.org/?curid=137523938){:target="\_blank"},
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/){:target="\_blank"},
edited_

Richard Stallman wrote the history in a paper from 1981. The lab had an editor
called TECO, and he started improving it in 1974. People in the lab made many
editors on top of it, and for Emacs he looked at the commands of all of them and
chose "commands so that the most common operations would take few keystrokes".
The paper says "the first operational EMACS system existed in late 1976". He
didn't do it alone, Jamie Zawinski's Emacs timeline also lists Guy Steele and
Dave Moon.

In Emacs the letters just type, and the commands use extra keys, like Control.
And users can change almost anything by writing their own commands. In that 1984
interview, Joy talked about those two ideas:

> One of the good things about EMACS, though, is its programmability and the
> modelessness. Those are two ideas which never occurred to me.

So the creator of vi was saying something nice about Emacs, already in 1984.

## The Church of Emacs

The rivalry became a joke. Stallman has given talks dressed as Saint IGNUcius,
of the Church of Emacs:

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261224-emacs-vim-saint.avif){: width="500" }
_Richard Stallman as Saint IGNUcius. Still from a
[video by Eugenio Scacchetti](https://commons.wikimedia.org/?curid=60085526){:target="\_blank"},
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/){:target="\_blank"}_

That halo is an old computer disk. On his website he says "that is no computer
disk, that is my halo", but "it was a disk platter in a former life".

In Roman numerals, VI is a six. Say it three times and you get 666, the devil's
number. So in a talk in Italy, in 2014, he answered if using vi is a sin:

> It's true that vi vi vi is the editor of the beast, but using a free
> implementation of vi is not a sin but a penance.

A penance is a punishment you accept for your sins. And free here means free to
copy and change, not the price.

The other side has its own joke, that Emacs stands for "Eight Megabytes And
Constantly Swapping". So big that it filled the memory, and the computer had to
use the slow disk instead.

The same page on his website also says: "taking the Church of Emacs (or any
church) too seriously may be hazardous to your health."

## How do you exit Vim

This is the joke that everyone is tired of by now. People open Vim and they
can't get out. The question on Stack Overflow is from August 6th, 2012:

![Image](./../../assets/img/imgs/261224-emacs-vim-exit.avif)

When it reached one million views, in May of 2017, Stack Overflow wrote a post
called "Helping One Million Developers Exit Vim". Today it has 3.4 million.

If you're stuck right now, press `Escape` and then type one of these, and press
`Enter`:

| Command | What it does                        |
| ------- | ----------------------------------- |
| `:q`    | Close it, if you didn't change it   |
| `:q!`   | Close it, and lose what you changed |
| `:wq`   | Save it, and close it               |

And to close Emacs, press `Ctrl+X` and then `Ctrl+C`. That one isn't easy to
guess either.

## 1988: Vim on an Amiga

In 1988 Bram Moolenaar, a Dutch programmer, wanted vi on his home computer, an
Amiga. Ars Technica has it in his own words:

> A long time ago I got myself an Amiga computer. Since I was used to editing
> with Vi, I looked around for a program like Vi for the Amiga. I did find a few
> so-called 'clones', but none of them was good enough; so I took the best one,
> and started improving it.

The best one was Stevie, made for the Atari ST in 1987. The first version of Vim
for the public was 1.14, from November 2nd, 1991.

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261224-emacs-vim-bram.avif){: width="400" }
_Bram Moolenaar in 2007. Photo by Sebastian Bergmann,
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bram_Moolenaar_in_2007.jpg){:target="\_blank"},
[CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/){:target="\_blank"}_

Vim is free, and Bram called it charityware. The license says "you are
encouraged to make a donation for needy children in Uganda". He spent a whole
year there as a volunteer, from the summer of 1994 to the summer of 1995. You
can read about it inside Vim:

```vim
:help uganda
```

He was in charge of Vim until he died, on August 3rd, 2023. Today every Mac
comes with Vim. Mine has version 9.1:

```bash
/usr/bin/vim --version | head -1
```

## 2014: the Neovim fork

Thiago de Arruda, from Brazil, sent a patch to the Vim mailing list in December
of 2013. He said it "enables vim to work and synchronize with multiple threads,
which is a feature missed by many vim users and plugin authors". In simple
words, Vim could work in the background while you type. It never made it into
Vim.

So he started Neovim, a fork, which is a copy of the code that goes its own way.
On the fundraiser page he explained the problem:

> Over its more than 20 years of life, vim has accumulated about 300k lines of
> scary C89 code that very few people understand or have the guts to mess with.

And because Bram was the only person responsible for all that code, he had to be
"extra-careful when accepting patches". Thiago also wrote that his two patches
"were big motivators for this project".

He asked for $10,000, for two months of full time work. The fundraiser ended on
March 23rd, 2014, with nearly $34,000.

Bram wasn't convinced. This is what he answered on the mailing list, on February
23rd, 2014:

> It's going to be an awful lot of work, with the result that not all systems
> will be supported, new bugs introduced and what's the gain for the end user
> exactly?
>
> Total refactoring is not a solution. It's much better to improve what we have.

And one more detail. On April 29th of that year, "Justin Keyes was added to the
Neovim team to handle management". That's the same Justin I've had on the
channel.

## Which one is for you

All three are free, and each one fits a different kind of person:

| Editor | Who it's for                                           | How to try it          |
| ------ | ------------------------------------------------------ | ---------------------- |
| Vim    | Quick edits, on your Mac or on a server                | `vimtutor`             |
| Neovim | People who want to build their own editor with plugins | `nvim`, then `:Tutor`  |
| Emacs  | People who want one program for everything             | `emacs`, `Ctrl+H`, `t` |

In the video I said Emacs is for "usually very old people". That's a joke, don't
come for me. But what's true is that Emacs can do your notes, your email and
your calendar.

### Install them

On a Mac, Vim is already there. For the other two, with Homebrew:

```bash
brew install neovim
brew install emacs
```

If you want to start with Neovim, I have a
[Neovim Ultimate Beginner Guide](https://youtu.be/2UVQlA9ORjs){:target="\_blank"}.

### Tetris and a therapist inside Emacs

These come with Emacs, you don't have to install anything. `M-x` is `Alt+X` on
most keyboards, and if that doesn't work, press `Escape` and then `x`:

```text
M-x tetris
M-x doctor
```

### Write your own command

This is the idea that never occurred to Joy. Open Emacs, paste this in the
`*scratch*` buffer, and press `Ctrl+J` at the end of it:

```elisp
(defun insert-date ()
  "Insert today's date."
  (interactive)
  (insert (format-time-string "%F")))
```

Now `M-x insert-date` types today's date. That's your own command, and it works
like the ones that come with Emacs.

## Would you like to see them all in one call

On this channel I've talked with Justin from Neovim, and with Sacha and Prot
from Emacs. I'd like to have them all in one call, talking about Neovim versus
Emacs, and bring one more person from Neovim. It's only an idea right now. If
you want to see it, tell me in the comments of the video.

And if you want to hear the Emacs side first:

- [Emacs for Everything - Why Sacha Chua Still Lives in Emacs After 20+ Years](https://youtu.be/Sw6sCMIypmk){:target="\_blank"}
- [Learning Vanilla Emacs from Scratch with Prot as a Neovim User](https://youtu.be/Yyu2UzuiGEU){:target="\_blank"}
- [Vanilla Emacs with Prot: I'll Repent for My Markdown Sins](https://youtu.be/Crp2e5D_Q78){:target="\_blank"}

## The timeline

| Year        | What happened                                             |
| ----------- | --------------------------------------------------------- |
| 1974        | Stallman starts improving TECO at MIT                     |
| 1976        | Bill Joy designs his screen editor, vi                    |
| Late 1976   | The first Emacs that works                                |
| 1981        | Stallman's paper about Emacs                              |
| 1984        | Joy says Emacs has two ideas which "never occurred to me" |
| 1987        | Stevie, a vi clone for the Atari ST                       |
| 1988        | Bram Moolenaar starts Vim on his Amiga                    |
| 2 Nov 1991  | Vim 1.14, the first public version                        |
| 6 Aug 2012  | "How do I exit Vim?" on Stack Overflow                    |
| 4 Dec 2013  | Thiago's patch on the Vim mailing list                    |
| 23 Feb 2014 | Bram's answer about Neovim                                |
| 23 Mar 2014 | The Neovim fundraiser ends with nearly $34,000            |
| 23 May 2017 | One million views on "How do I exit Vim?"                 |
| 3 Aug 2023  | Bram Moolenaar dies                                       |

## Things I said in the video that need more detail

- **"The story starts in 1976."** That's when vi and Emacs were made. The fight
  came later: Wikipedia's article about the editor war says there are flame wars
  "since at least 1985". And Vim itself is from 1991.
- **"Built it with some help."** In the paper Stallman says he took ideas from
  the many editors of the lab, and the timeline by Jamie Zawinski names Guy
  Steele and Dave Moon.
- **"Eight Megabytes And Constantly Swapping."** The Register writes it as
  "Eight Megs And Constantly Swapping". It's the same joke.
- **"It didn't make it in."** I didn't say Bram rejected the patch, because I
  only know that it was never added to Vim.
- **"3.4 million views."** They're views, not people. I'm sure some of us went
  back more than once.

## Sources

**vi**

- [Interview with Bill Joy, Unix Review (1984)](https://web.archive.org/web/20120210184000/http://web.cecs.pdx.edu/~kirkenda/joy84.html){:target="\_blank"}
- [Bill Joy's greatest gift to man - the vi editor, The Register (2003)](https://www.theregister.com/2003/09/11/bill_joys_greatest_gift/){:target="\_blank"}

**Emacs**

- [EMACS: The Extensible, Customizable Display Editor, Richard Stallman (1981)](https://www.gnu.org/software/emacs/emacs-paper.html){:target="\_blank"}
- [Emacs Timeline, Jamie Zawinski](https://www.jwz.org/doc/emacs-timeline.html){:target="\_blank"}
- [Emacs at 50, The Register (2026)](https://www.theregister.com/2026/11/01/mother-of-all-editors-emacs-is-50/5306727){:target="\_blank"}
- [Saint IGNUcius, stallman.org](https://stallman.org/saint.html){:target="\_blank"}
- [Stallman's talk in Modena (2014), video by Eugenio Scacchetti](https://commons.wikimedia.org/?curid=60085526){:target="\_blank"}
- [Editor war, Wikipedia](https://en.wikipedia.org/wiki/Editor_war){:target="\_blank"}

**Vim**

- [Two decades of productivity: Vim's 20th anniversary, Ars Technica (2011)](https://arstechnica.com/information-technology/2011/11/two-decades-of-productivity-vims-20th-anniversary/){:target="\_blank"}
- [Uganda, Vim help](https://vimhelp.org/uganda.txt.html){:target="\_blank"}
- [Message from the family of Bram Moolenaar (August 2023)](https://groups.google.com/g/vim_announce/c/tWahca9zkt4){:target="\_blank"}
- [How do I exit Vim?, Stack Overflow](https://stackoverflow.com/questions/11828270){:target="\_blank"}
- [Helping One Million Developers Exit Vim, Stack Overflow (2017)](https://stackoverflow.blog/2017/05/23/stack-overflow-helping-one-million-developers-exit-vim/){:target="\_blank"}

**Neovim**

- [Thiago's patch, vim_dev (December 2013)](https://groups.google.com/g/vim_dev/c/65jjGqS1_VQ){:target="\_blank"}
- [Bram's answer about Neovim, vim_dev (February 2014)](https://groups.google.com/g/vim_dev/c/x0BF9Y0Uby8){:target="\_blank"}
- [Neovim newsletter (June 2014)](https://neovim.io/news/2014/06/){:target="\_blank"}
- Neovim's fundraiser page on Bountysource (2014), from a copy in the Internet
  Archive

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  * [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
