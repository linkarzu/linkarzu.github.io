---
title: "Why Ghostty, Neovim, fish and Alacritty Use kitty's Protocols"
description: >-
  Kovid Goyal designed the terminal protocols behind the squiggly lines in
  Neovim, images in your terminal, a keyboard that finally tells Tab and Ctrl+I
  apart, and big headings. This post has his own words from my four interviews
  with him, the commands to try each one, who adopted them, and how to support
  him.
image:
  path: ./../../assets/img/imgs/261209-thux-kovid-kitty-protocols.avif
date: '2026-12-09 11:48:50 +0000'
categories:
  - terminals
tags:
  - kitty
  - terminal
  - protocols
  - neovim
  - ghostty
  - calibre
  - kovid-goyal
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Who made the squiggly lines possible](#who-made-the-squiggly-lines-possible)
  * [Try the squiggly lines yourself](#try-the-squiggly-lines-yourself)
- [Images: Sixel was not enough](#images-sixel-was-not-enough)
  * [Three ways to send an image](#three-ways-to-send-an-image)
  * [Images inside tmux and Vim](#images-inside-tmux-and-vim)
  * [Show an image in your terminal](#show-an-image-in-your-terminal)
- [The keyboard: Tab, Ctrl+I and Escape](#the-keyboard-tab-ctrli-and-escape)
  * [See it with your own keys](#see-it-with-your-own-keys)
  * [Bram, Vim and Neovim](#bram-vim-and-neovim)
- [Text sizing: big headings in the terminal](#text-sizing-big-headings-in-the-terminal)
  * [Try big text yourself](#try-big-text-yourself)
- [How he designs protocols](#how-he-designs-protocols)
- [Who adopted them](#who-adopted-them)
- [kitty is his hobby, calibre is his job](#kitty-is-his-hobby-calibre-is-his-job)
- [The quantum PhD gigalord](#the-quantum-phd-gigalord)
- [How to support Kovid](#how-to-support-kovid)
- [Things I said in the video that need more detail](#things-i-said-in-the-video-that-need-more-detail)
- [My interviews with Kovid](#my-interviews-with-kovid)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='HAqvlaIWM8k' %}

## Who made the squiggly lines possible

Okay, so if you use Neovim, you've seen those colored squiggly lines under a
spelling mistake or a compiler error. Terminals couldn't draw those. One person
changed that: Kovid Goyal, the creator of the kitty terminal.

I've interviewed Kovid four times on this channel, so in the video he explains
the protocols he designed in his own words. And it all started with those lines.
When he moved from GVim (Vim in its own window) to Vim in the terminal, they
were gone:

> It was silly. It was color and styled underlines. So when I switched from GVim
> to terminal Vim, one thing I missed is, you know, those squiggly lines under
> spelling errors or compiler errors or warnings or whatever. So I said, I want
> some squiggly lines. So I invented a protocol for drawing those things in
> terminals. And nowadays it's widely adopted, everyone uses it.

I'm not a terminal developer, you know, I'm a network engineer. I went down this
rabbit hole to understand it myself. The video is about 7 minutes, so a lot
didn't fit: the commands to try each protocol in your own terminal, more of what
Kovid told me, who adopted what and when, and every source. That's what this
post is for.

A quick word on "protocol", because it's in every section. A program running in
your terminal can only send text. So when it wants something special, like a red
squiggly line, it sends an "escape code": a few invisible characters that start
with the Escape character, and the terminal reads them as an instruction instead
of printing them. A protocol is just an agreed list of those instructions, so
any program and any terminal that know the list understand each other.

![Image](./../../assets/img/imgs/261209-kitty-undercurl.avif)

### Try the squiggly lines yourself

In kitty (and in any terminal that adopted it), paste this:

```bash
printf 'A \e[4:3m\e[58;2;255;85;85mspeling\e[59m\e[4:0m mistake\n'
```

- `\e[4:3m` turns on the curly underline. `4:1` is straight, `4:2` double, `4:4`
  dotted and `4:5` dashed.
- `\e[58;2;255;85;85m` sets the underline color, red here. It works like the
  normal text color codes.
- `\e[59m` and `\e[4:0m` turn both off again.

In Neovim you don't need any of this. Run `:set spell` in a terminal that
supports it, and misspelled words get the squiggly line.

## Images: Sixel was not enough

There was already a way to show pictures in a terminal. It's called Sixel, from
DEC terminals in the 1980s. Kovid tried it:

> I found something called sixel, which is an ancient protocol for images that's
> existed from the seventies or eighties or whatever. So, but then I had various
> limitations. It didn't support 24 bit color. It's, you know, the pictures were
> fuzzy and the library that existed for working with sixel was not in good
> shape. So I said, okay, let me come up with my own protocol that gets past
> these limitations.

And he had a very practical reason to want images:

> One of the things that I used to do was run some numerics and, you know, I'd
> like to visualize the results. And I should SSH into a server and run them.
> And it was painful to visualize the results. [...] So I said, okay, let me
> make a graphics protocol for the terminal. So I can just, you know, cat a
> simple PNG image and just view it conveniently.

He opened the design discussion on kitty's GitHub in January 2017 (issue #33,
"Graphics rendering"), and kitty 0.4.0 shipped the kitty graphics protocol on
October 22, 2017.

In another interview he gave me a second reason. kitty has a side-by-side diff
tool, and calibre has hundreds of icons. When an icon changed, he had to leave
the terminal to see the difference. He doesn't like doing that.

### Three ways to send an image

This is the part I found interesting. Kovid explained on the stream that a
program can send an image three ways:

1. **As escape codes.** The image is turned into text (base64) and sent through
   the terminal. It works everywhere, even over SSH, but it's the slowest.
2. **As a file.** The program tells kitty "the picture is in this file", and
   kitty reads it.
3. **Through shared memory.** The fastest one. And it's what makes video in the
   terminal possible, for example mpv has a kitty backend.

The shared memory part got him some criticism, and he answered it like this:

> The graphics protocol supports transmission via shared memory which we've got
> a lot of flack for because you know people are why the hell do you have shared
> memory, it's so, you know, finicky, it's difficult to get right, it has
> security issues, blah blah blah blah. But because I had support for that, that
> allows these kind of use cases. You can watch videos, you can run a UI, you
> can show a GUI inside a TUI efficiently using shared memory.

And on security, his point is that it's not new: any program on your computer
can already read images sent as files, or even as escape codes. "You can't
really protect yourself, your data, from local programs."

### Images inside tmux and Vim

People quickly told him it didn't work inside tmux or Vim. So kitty 0.28.0
(April 2023) added Unicode placeholders. Instead of drawing the picture
directly, the program prints special placeholder characters, and kitty draws the
image where they are. tmux and Vim just see normal text and move it around like
text, so the image follows.

### Show an image in your terminal

kitty comes with a small tool for this:

```bash
kitten icat image.png
```

![Image](./../../assets/img/imgs/261209-kitty-icat.avif)

That's the plot from the video, drawn right in the terminal. It also works over
SSH.

## The keyboard: Tab, Ctrl+I and Escape

Kovid kept getting bug reports like "this key combination is not working". So he
looked into how terminals handle the keyboard:

> It was an absolute disaster. So, you know, I mean, words fail me. [...] And a
> lot of keys encoded to the same bytes. So like, for example, the classic
> example is a tab key and the control I key [encode] to the same bytes.

The Escape key has its own problem, and he explained why. The terminal has only
one channel: the text you type and the escape codes travel through the same
pipe. So when you press Escape, a program like Vim or Neovim sees an Escape
character and can't know if it's your key, or the start of an escape code that
just hasn't finished arriving. So they wait a moment to find out. That's the
small delay you feel when you leave insert mode.

The kitty keyboard protocol (kitty 0.20.0, April 2021) fixes this by sending
every key, Escape included, as its own unambiguous code. It also adds key
release and repeat events, and all modifiers: Ctrl, Shift, Alt, Super and even
Hyper. That's why you can map something like Super+S in Neovim, which wasn't
possible before.

### See it with your own keys

kitty has a tool that shows what your keys send. First the old way:

```bash
kitten show-key
```

Press Tab, then Ctrl+I, then Escape:

![Image](./../../assets/img/imgs/261209-kitty-show-key-legacy.avif){:
width="500" }

Tab and Ctrl+I are both `^I`. The program has no way to tell them apart. Now the
same keys with the kitty keyboard protocol:

```bash
kitten show-key -m kitty
```

![Image](./../../assets/img/imgs/261209-kitty-show-key-kitty.avif){: width="400"
}

Tab is `CSI 9 u`, Ctrl+I is `CSI 105 ; 5 u`, and Escape is `CSI 27 u`. Three
different keys, and you even get the release events.

### Bram, Vim and Neovim

Kovid didn't start from zero. It builds on an earlier proposal called fixterms,
by Paul Evans, and fixes its problems. On the stream he said it was actually his
second attempt, and that the old Terminal WG discussions were inputs too. And
getting it into Vim took a lot of talking:

> I remember having long discussions with Bram, this was before he passed away,
> about getting it into Vim. And he had a lot of solid opinions about it, but
> finally, eventually, he agreed and made it into Vim, and made it into Neovim
> and various other terminals.

He's also honest that it's not perfect: "this is not a solved problem, even the
kitty protocol does not solve it completely, but it does do a much better job
than most such solutions".

## Text sizing: big headings in the terminal

In March 2025, kitty 0.40.0 added the text sizing protocol. A program can now
draw text bigger (up to 7 times) or smaller, per character. So when you cat a
Markdown file, the headings are big, and you can even have superscripts.

The old terminal trick was a double-size line, from the hardware terminal days.
Kovid on why that wasn't good enough:

> The traditional solution for this in terminals was, from the hardware terminal
> days, was a double line. [...] What the biggest is it doesn't work with
> multiplexers or like in Vim if you have two panes next to each other in the
> same terminal. If you make, you know, the whole line double, it becomes double
> across both panes. So it doesn't work really. So that was my motivation in
> making the text sizing protocol. And so that is at an individual character
> level. So you can have the left hand pane having big text and the right hand
> pane having small text. It doesn't interfere.

It actually started as a way for programs and the terminal to agree on how wide
a piece of text is (emoji make that really hard). While working on that, he
realized he missed big text in the terminal, so the width protocol became the
text sizing protocol. It took him a few months, and it costs a little
performance, which he called "sad but unavoidable".

![Image](./../../assets/img/imgs/261209-kitty-text-sizing.avif)

### Try big text yourself

In kitty 0.40 or newer, outside tmux:

```bash
printf '\e]66;s=2;Big heading\a\n\n'
printf 'Normal text, and a superscript: E = mc\e]66;n=1:d=2:v=0;2\a\n'
```

`s=2` makes it twice as big. `n=1:d=2` is half size, and `v=0` puts it at the
top of the cell, which is how you get the `²`. The extra `\n` after the big
heading leaves room for its second row.

Neovim can't do this yet. I made a separate video and post about exactly that,
with a draft Neovim pull request I built and tested:

- [Why Neovim Still Can't Show Big Markdown Headings](https://linkarzu.com/posts/neovim/neovim-text-sizing/){:target="\_blank"}

## How he designs protocols

So how does one person design protocols that other projects actually adopt? I
asked him on the stream with Justin Keyes. First, he designs them for the
programs that use them, not for the terminal:

> The most important thing that guided my protocol design was the fact that I
> wanted to use the protocol in my own TUI programs. So I looked at it very much
> from a perspective of what a TUI would need rather than what a terminal
> emulator would find easy to implement. So, you know, that's actually a common
> theme in most protocols that I design. I don't spare terminal emulator
> developers. The protocols put much more burden on the terminal emulator
> developer than the TUI developer on the theory that there are far more TUI
> programs than there are terminals.

(A TUI is a program with a text interface that runs in your terminal, like
Neovim, Yazi or lazygit.)

Second, he makes them so they can grow without breaking:

> One of the principles I have in designing protocols for this reason is I try
> to make them extensible. [...] So an example of that is the graphics protocol.
> It's gone through a ton of iterations since it was released and it's got a
> whole bunch of new features. And it hasn't sacrificed backward compatibility
> because I had designed it from day one to be extensible.

Animations are an example: they weren't in the plan at the start, people asked
for them, and they could be added. And old programs keep working, a program only
gets the new behavior if it asks for it.

Third, there's no magic: "it was basically just hard work and experience. There
was no secret sauce." The keyboard protocol took months of iterating, after
years of dealing with keyboard bugs in calibre.

And he's honest about adoption:

> These protocols take years and years to get adopted. I mean, I don't have any
> magic wand and I can't force other people to adopt them. [...] Many, many
> protocols that I design may fail and never get adopted. I don't know, I have
> no way of, you know, I don't have a crystal ball.

I also asked why terminals still use escape codes at all, instead of a separate
channel for instructions. His answer: that needs support in the operating system
kernels (Linux, macOS, Windows), maintained by organizations he has no influence
with. "Most things that I do can be done by me alone."

## Who adopted them

A lot of them did get adopted. This is what I could confirm, with the dates from
each project's own release notes:

| Who              | Protocol           | Since                                                                      |
| ---------------- | ------------------ | -------------------------------------------------------------------------- |
| Helix            | Keyboard           | 23.03, March 2023                                                          |
| Alacritty        | Keyboard           | 0.13.0, December 2023                                                      |
| fish             | Keyboard           | 4.0, February 2025 (its notes say the protocol was "created by kitty")     |
| Windows Terminal | Keyboard           | Preview 1.25, March 2026                                                   |
| Ghostty          | Graphics, keyboard | 1.4.0, October 2026: graphics "covers 100% of the published specification" |
| WezTerm          | Graphics, keyboard | Graphics is partial and behind an option (`enable_kitty_graphics`)         |
| Neovim           | Keyboard           | One of the early adopters, in Kovid's words                                |
| foot             | Keyboard           | Yes, but no kitty graphics (it uses Sixel)                                 |

kitty's own docs list many more programs that use the keyboard protocol (Vim,
Emacs through a package, kakoune, Yazi, nushell, iTerm2 and others) and the
graphics protocol (Yazi, ranger, mpv, chafa and others).

About the graphics protocol, Kovid told me: "I think the first terminal other
than kitty that supported it was wezterm. And now the new kid on the block,
ghostty, also supports it." The big holdout is GNOME's VTE library, used by
GNOME Terminal and many others, which doesn't support any image protocol.

And Neovim adopting fast is actually one reason Kovid uses it:

> I used to be a Vim user. I've been a Vim user for 20 plus years. But after
> Bram passed away, I decided to look around. [...] And I was impressed with how
> quickly Neovim was adopting some of kitty's protocols. So I decided to switch.

## kitty is his hobby, calibre is his job

Now, this one blew my mind when I first interviewed him. kitty is his hobby. In
his words: "calibre is my main job. Kitty is my hobby."

calibre is the e-book manager. In 2006 Kovid was a grad student at Caltech, he
reads around a hundred books a year, and he couldn't afford to buy them all.
Sony released its first e-ink reader in the US, the PRS-500, and he bought it
the day after. But Sony's USB protocol was closed, and the reader wouldn't talk
to his Linux computer. So he reverse-engineered it. He printed the USB packet
dumps on paper and studied them at lunch, with help from someone on the
MobileRead forums. He released it as libprs500 (October 31, 2006), and in 2008
it became calibre, for Windows and macOS too.

Then the donate button:

> So at some point I decided, okay, let me put out a donate button for this
> thing. Maybe I'll get a pizza, I'll be good. So I put out a donate button on
> the download page for libprs500. So then I started getting a lot more money
> than I expected. People were supporting me. I was surprised.

After his PhD, he and his wife, both theoretical physicists, couldn't easily get
postdoc jobs at the same place. calibre was making "something like a thousand
dollars a month at the time", so he took a break from physics to work on it full
time for a year or two. That was around when the Kindle came out and e-books
took off. That was almost 20 years ago, and in his words: "I would tell my wife
I'll be doing this for another year maybe then I'll get back to physics, but you
know, I've been saying that for 20 years".

Today calibre's own stats page shows 2,887,925 active installs (installs started
in the last 60 days, the page has no date, I read it on December 7, 2026).

## The quantum PhD gigalord

Kovid has a PhD in physics from Caltech (2009). His thesis is "Using Graph
States for Quantum Computation and Communication", and his field is quantum
error correction. That's why I call him the "quantum PhD gigalord".

To be clear, that nickname is my own joke. I've said it in so many Reddit
comments and YouTube videos that if you search it on Google, the AI answer now
repeats it, and it even names me:

![Image](./../../assets/img/imgs/261209-google-ai-gigalord.avif){: width="600" }

That's my fault. (By the way, the AI answer says his PhD is "in quantum
computing". The thesis is about quantum computation, but the degree itself is in
physics.) So obviously I had to ask him about it on the stream. His answer:
"Hmm, this is the first time hearing about it, and I'm hoping it's the last."
Then: "Oh no."

## How to support Kovid

Kovid has worked full time on open source, funded by donations, for almost 20
years. He told me he handles about a hundred user messages a day, merges pull
requests and writes code, and he writes most of kitty himself. And he doesn't
even need most of the features for his own use, he does it because he loves
coding.

So if kitty or calibre saves you time, this is how he says you can support him:

> Whatever works for you. If you go to the calibre website, you can make a
> donation by PayPal, by credit card, Patreon, or GitHub sponsors. It's all
> there, whatever works for you. [...] I've been working full-time on
> open-source, supported by donations for now 20 years almost. So I hope to
> continue doing so for many years more.

- [GitHub Sponsors](https://github.com/sponsors/kovidgoyal){:target="\_blank"}
- [Patreon](https://www.patreon.com/kovidgoyal){:target="\_blank"}
- [Liberapay](https://liberapay.com/kovidgoyal/donate){:target="\_blank"}
- [calibre donations (one time)](https://calibre-ebook.com/donate){:target="\_blank"}

And money isn't the only way. In our first interview he said you can also
contribute a translation, documentation or code.

## Things I said in the video that need more detail

- **Two words I misread.** At one point I read "Ctrl L" where the script says
  Ctrl+I, and "0.4" for the text sizing release, which is kitty 0.40 (March
  2025). kitty 0.4 is the 2017 release with the graphics protocol. The video has
  on-screen corrections for both.
- **"Terminals couldn't draw those at all"** is about the colored, styled
  underlines. kitty didn't invent everything in the modern terminal though:
  Sixel is DEC's from the 1980s, inline images in iTerm2 came before kitty's
  protocol, and clickable links (OSC 8) came from Egmont Koblinger's proposal,
  added to iTerm2 and GNOME Terminal in 2017. kitty supports those links too,
  but not Sixel.
- **"Ghostty covers 100% of the spec"** is Ghostty's own claim in its 1.4.0
  release notes. Its notes also say some newer kitty protocols (notifications,
  drag and drop) are only parsed for now, not implemented. And Kovid said
  Ghostty's graphics performance is "not on par with kitty".
- **"Almost 2.9 million active installs"** is calibre's stats page. Kovid
  himself says "about 3 million users", so I used the page's number.
- **"Kovid thinks WezTerm was the first"**: those are his words, not something I
  could confirm with a date.

## My interviews with Kovid

- [(Full Interview) Creator of Kitty Terminal and Calibre (July 2025)](https://youtu.be/8PYLPC3dzWQ){:target="\_blank"}
- [Second interview (December 2025)](https://youtu.be/SY8L-cj4x6k){:target="\_blank"}
- [Third interview (April 2026)](https://youtu.be/UDNVICQMXB0){:target="\_blank"}
- [Livestream with Justin Keyes and Kovid (November 2026)](https://youtu.be/OWtcgTTgSI8){:target="\_blank"}

## Sources

**kitty**

- [kitty changelog (graphics 0.4.0, keyboard 0.20.0, text sizing 0.40.0)](https://sw.kovidgoyal.net/kitty/changelog/){:target="\_blank"}
- [Colored and styled underlines](https://sw.kovidgoyal.net/kitty/underlines/){:target="\_blank"}
- [Terminal graphics protocol](https://sw.kovidgoyal.net/kitty/graphics-protocol/){:target="\_blank"}
- [Keyboard protocol](https://sw.kovidgoyal.net/kitty/keyboard-protocol/){:target="\_blank"}
- [Text sizing protocol](https://sw.kovidgoyal.net/kitty/text-sizing-protocol/){:target="\_blank"}
- [kitty issue #33, "Graphics rendering" (January 2017)](https://github.com/kovidgoyal/kitty/issues/33){:target="\_blank"}
- [kitty support page](https://sw.kovidgoyal.net/kitty/support/){:target="\_blank"}

**Sixel**

- [Sixel on Wikipedia](https://en.wikipedia.org/wiki/Sixel){:target="\_blank"}

**Who adopted them**

- [Helix 23.03 highlights](https://helix-editor.com/news/release-23-03-highlights){:target="\_blank"}
- [Alacritty 0.13.0 changelog](https://alacritty.org/changelog_0_13_0.html){:target="\_blank"}
- [fish 4.0](https://fishshell.com/blog/new-in-40/){:target="\_blank"}
- [Windows Terminal Preview 1.25](https://devblogs.microsoft.com/commandline/windows-terminal-preview-1-25-release/){:target="\_blank"}
- [Ghostty 1.4.0 release notes](https://ghostty.org/docs/install/release-notes/1-4-0){:target="\_blank"}
- [WezTerm kitty graphics tracking discussion](https://github.com/wezterm/wezterm/discussions/986){:target="\_blank"}
- [LWN, Kitty chases the mouse](https://lwn.net/Articles/1080821/){:target="\_blank"}

**calibre and Kovid**

- [About calibre (libprs500)](https://calibre-ebook.com/about){:target="\_blank"}
- [calibre usage statistics](https://calibre-ebook.com/dynamic/calibre-usage){:target="\_blank"}
- [Kovid's thesis, Caltech 2009](https://thesis.caltech.edu/2177){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
