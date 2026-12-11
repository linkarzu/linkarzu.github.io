---
title: 'Why tmux Was Created'
description: >-
  I asked Nicholas Marriott, the creator of tmux, for an interview and he said
  no, so I went and found what he already wrote. This post goes from the
  teletypes of 1971 to the TTY, the PTY, screen in 1987 and tmux in 2007, with
  his own words, the commands to try it yourself, and every source I used.
image:
  path: ./../../assets/img/imgs/261209-thux-why-tmux-was-created.avif
date: '2026-12-11 12:00:22 +0000'
categories:
  - terminals
tags:
  - tmux
  - screen
  - terminal
  - tty
  - pty
  - unix
  - openbsd
  - history
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Why I made this video](#why-i-made-this-video)
- [What tmux does](#what-tmux-does)
- [1971: the terminal was a typewriter (TTY)](#1971-the-terminal-was-a-typewriter-tty)
  * [Try it: your own TTY](#try-it-your-own-tty)
- [1978: the VT100 and the TTY driver](#1978-the-vt100-and-the-tty-driver)
- [The phone line hang-up](#the-phone-line-hang-up)
- [The PTY, a fake teletype](#the-pty-a-fake-teletype)
- [1987: screen in Berlin](#1987-screen-in-berlin)
  * [screen 2.0 and detach](#screen-20-and-detach)
  * [GNU screen](#gnu-screen)
- [Why Nicholas Marriott made tmux](#why-nicholas-marriott-made-tmux)
- [Why the prefix is Ctrl+B](#why-the-prefix-is-ctrlb)
- [What made tmux different](#what-made-tmux-different)
- [2009: OpenBSD and tmux 1.0](#2009-openbsd-and-tmux-10)
- [A job that survives a dropped SSH connection](#a-job-that-survives-a-dropped-ssh-connection)
  * [Try it yourself](#try-it-yourself)
- [Where I still use tmux](#where-i-still-use-tmux)
- [Why I moved to kitty on my Mac](#why-i-moved-to-kitty-on-my-mac)
- [The timeline](#the-timeline)
- [Things I said in the video that need more detail](#things-i-said-in-the-video-that-need-more-detail)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='TV55Dh0wKto' %}

## Why I made this video

In March of 2025 I sent a message to the tmux-users mailing list. I asked
Nicholas Marriott, the creator of tmux, for an interview, because I wanted him
to tell the history of tmux in his own words. His answer was two lines:

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261209-tmux-thread-reply.avif){: width="500" }

And you know what? I respect that. So I went and found what he already wrote
about it: one interview from 2009 and a paper from 2011. I used tmux every
single day for years, and I never knew why it was created.

I'm not a developer, you know, I'm a network engineer. To understand tmux I went
down a rabbit hole I didn't expect: typewriters, a program called screen, and
something called a PTY. I didn't know what a TTY or a PTY was. The video is
about 9 minutes, so a lot didn't fit: his full quotes, the dates, the commands
to try each part yourself, and every source. That's what this post is for. If I
got something wrong, tell me in the comments of the video.

## What tmux does

tmux runs inside your terminal. It lets you split into panes, open windows and
group them in sessions. Sessions were my favorite feature, but the most
important feature is a different one: you can detach from tmux, close
everything, and your programs keep running. Then you attach again and everything
is where you left it.

The tmux man page says it the same way. Sessions survive "accidental
disconnection (such as ssh(1) connection timeout)", and "all sessions are
managed by a single server". That one feature is the reason why tmux exists, and
to understand it, we need to go back to 1971.

## 1971: the terminal was a typewriter (TTY)

Before screens, a terminal was a typewriter wired to the computer. You typed the
command, and the computer's answer was printed on paper. These were called
teletypewriters, or teletypes, and the short name is TTY.

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261209-tmux-teletype-model-33.avif){: width="500" }
_Teletype Model 33 ASR. Photo by
[Jason Scott](https://commons.wikimedia.org/wiki/File:Living_Computer_Museum_IMG_9970_%289636187383%29.jpg){:target="\_blank"},
[CC BY 2.0](https://creativecommons.org/licenses/by/2.0/){:target="\_blank"},
cropped_

The first Unix manual is dated November 3rd, 1971. It calls its terminals `tty0`
to `tty5`, and it says "the system expects to be used by a TTY 37". That's a
Teletype Model 37. Dennis Ritchie even wrote that "the original manuals were
typed on a Model 37 Teletype terminal".

![Image](./../../assets/img/imgs/261209-tmux-unix-1971-tty0.avif)

That's why Linux and macOS still call a terminal a TTY, more than 50 years
later.

### Try it: your own TTY

Type this in your terminal:

```bash
tty
```

On my Mac it prints `/dev/ttys` and a number, like `/dev/ttys003`. Every tab
gets its own number. Keep that number in mind, we'll come back to it in the PTY
part.

## 1978: the VT100 and the TTY driver

In August of 1978, Digital Equipment Corporation released the VT100. Same idea,
but the paper became a screen. The terminal apps we use today are called
terminal emulators, because they emulate terminals like this one.

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261209-tmux-vt100.avif){: width="500" }
_DEC VT100. Photo by
[Jason Scott](https://commons.wikimedia.org/wiki/File:DEC_VT100_terminal.jpg){:target="\_blank"},
[CC BY 2.0](https://creativecommons.org/licenses/by/2.0/){:target="\_blank"}_

Between your keyboard and your program there's a piece of the kernel, the TTY
driver. When you press backspace, the TTY driver fixes the line before your
program sees it. When you press Ctrl+C, the TTY driver tells the program to stop
(it sends `SIGINT`). Linus Åkesson's "The TTY demystified" calls that normal
mode "cooked (or canonical) mode".

Neovim is my favorite text editor, and it turns most of that off, because it
wants every key for itself. That's called raw mode. You can see the settings of
your own TTY with:

```bash
stty -a
```

## The phone line hang-up

Now think about a terminal far away from the computer, on a phone line. The
problem is, phone lines drop. When the line dropped, the system sent the hang-up
signal (`SIGHUP`) to your programs, and your programs died. Whatever you were
doing, gone.

Today it's the same with SSH. Your Wi-Fi drops, the connection times out, and
your long job on the server dies. Åkesson's article says it too: the system "now
has to handle a modem hangup situation", and programs like "nohup(1) and
screen(1), detach from their session (and TTY), so that their child processes
won't notice a hangup".

## The PTY, a fake teletype

To fix that, you need something in the middle, and that something is a PTY, a
pseudo-terminal. It's a fake TTY made of software, and it has two ends. On one
end, your program thinks it's talking to a real terminal. On the other end,
another program plays the keyboard and the screen. The OpenBSD man page says it
like this: "a pair of character devices, a master device and a slave device",
where the slave end has "another process manipulating it through the master
half" instead of real hardware.

BSD Unix had a "Pseudo-teletype Driver" at the end of 1982: the file is
`tty_pty.c`, dated `82/12/05`, in 4.1cBSD. It shipped to everyone in 4.2BSD, in
August of 1983 ("The pty driver appeared in 4.2BSD", says the man page).

Your terminal app uses one right now, SSH uses one on the server, and so do
screen and tmux. The Linux `pty(7)` page lists them: `ssh(1)`, terminal
emulators like `xterm(1)`, `script(1)`, `screen(1)` and `tmux(1)`. And in tmux,
every pane is its own pseudo-terminal.

Remember the number from `tty` on my Mac? That's not a real teletype, it's one
end of a PTY. I didn't know this: every terminal tab I open is a fake teletype.
You can see the other side too:

```bash
ls -l /dev/ptmx /dev/ttys*
```

## 1987: screen in Berlin

In March of 1987, Oliver Laumann at the Technical University of Berlin posted a
program called screen to Usenet (net.sources), titled "BSD screen manager". His
man page, dated March 2nd, 1987, describes it as "a window manager that allows
you to handle several independent screens (UNIX ttys) on a single physical
terminal". So several terminals inside one real terminal, and it "uses
pseudo-ttys", those new BSD PTYs, to do it.

But guess what? The first version couldn't detach.

### screen 2.0 and detach

Detach came a year and a half later, in screen 2.0. The version string in the
code says October 1988:

![Image](./../../assets/img/imgs/261209-tmux-screen-2-version.avif)

And the hang-up handler in that same code is one line, it detaches instead of
dying:

```c
SigHup () { Detach (0); }
```

The README posted in February 1989 explains it: screen "allows you to 'detach'
the 'screen' session from the physical terminal and resume it at a later point
in time (possibly on a different terminal ...)". So when the line dropped, your
programs kept running, and you could attach again later, even from a different
terminal.

### GNU screen

screen moved to the GNU license (version 3.1.1, "now under the GNU copyleft
license"), it was maintained in Erlangen from 1993, and people used it for
decades. Then it slowed down: version 4.0.3 came out in August 2008, and the
next one, 4.2.0, in April 2014. But it's not dead: screen 5.0 came out in
August 2024.

So when people mention screen, that's the program they mean. The older one, the
one tmux came from.

## Why Nicholas Marriott made tmux

In July 2009, the OpenBSD Journal (undeadly.org) interviewed Nicholas Marriott
and asked him why he wrote tmux when screen already existed. In the video I
paraphrased it, so this is his full answer, as written:

> I was a heavy screen user and I was vaguely unhappy with it. It was another of
> those programs with a lot of baggage - poor documentation, a strange
> configuration file and an unintuitive command-line interface. And that isn't
> mentioning the code.

And this is what he wanted that screen couldn't do:

> There were a few things I wanted. In particular, being able to share a single
> window between multiple terminals, with other windows in the same session but
> entirely separate. Adding this to screen was implausible; it became one of my
> goals to have a codebase that was readable and could be extended.

So he started from scratch: "tmux began with a quick prototype (called "nscr")
and a few basic functions." He also said "tmux is not intended to be a copy of
screen."

The tmux `CHANGES` file has the dates. The first entry is July 9th, 2007:
"Initial import to CVS. Basic functions are working, albeit with a couple of
showstopper memory bugs". And on November 20th, 2007: "tmux 0.1 released."

## Why the prefix is Ctrl+B

I love this detail. The tmux prefix is Ctrl+B, right? The tmux FAQ explains why:
"the prototype of tmux was originally developed inside screen and C-b was chosen
not to clash with the screen meta key." screen uses Ctrl+A ("By default, each
command begins with a control-a", says its man page).

So tmux was born inside screen.

## What made tmux different

In a 2011 paper for AsiaBSDCon, "The tmux terminal multiplexer", he listed three
differences from screen:

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261209-tmux-asiabsdcon-paper.avif){: width="500" }

1. **Client-server.** One tmux server runs all your sessions, and your terminals
   are only clients.
2. **A BSD license**, not the GPL.
3. **Clean code** that's easy to extend.

And he was honest about the downside. In the old FAQ (tmux 1.8), under "How is
tmux different from GNU screen?":

![Image](./../../assets/img/imgs/261209-tmux-faq-game-over.avif)

"If the server crashes, game over, all sessions die." That same FAQ also says
"tmux has two objects, windows and panes; screen has just windows", and "screen
has builtin serial and telnet support; this is bloat".

## 2009: OpenBSD and tmux 1.0

On June 1st, 2009, tmux was imported into OpenBSD (that's revision 1.1 of
`tmux.c` in OpenBSD's CVS). I think the BSD license is a big reason why. That's
my own guess, the interview only says another OpenBSD developer, Paul Irofti,
brought it up at a hackathon.

On September 20th, 2009, tmux 1.0 came out with splits in both directions. And
on October 18th, OpenBSD 4.6 shipped it:

![Image](./../../assets/img/imgs/261209-tmux-openbsd-46.avif)

The release notes say "Imported the tmux(1) terminal multiplexer, replacing
window(1)."

screen only got official vertical splits in 2014, in 4.2.0 ("'-v' parameter to
'split' command for vertical splits"). And tmux is still very much alive:
version 3.8 came out on September 9th, 2026, and 3.8a on December 9th.

![Image](./../../assets/img/imgs/261209-tmux-38-release.avif)

## A job that survives a dropped SSH connection

This is why all of it matters. In the video I animate it with a made-up
`user@server`:

- **Without tmux:** I SSH into a server and start a long job. My connection
  drops, the hang-up comes, and the job dies.
- **Inside tmux:** I start the job inside a tmux session and detach. The
  connection drops again, but the job runs inside the tmux server, on its own
  pseudo-terminal. I SSH back in, attach, and it's still running.

The same thing screen did in 1988.

### Try it yourself

On any server you SSH into (replace `user@server` with yours):

```bash
ssh user@server
tmux new -s job
```

Inside that session, start something long, for example:

```bash
for i in $(seq 1 600); do echo "$i"; sleep 1; done
```

Detach with `Ctrl+B` then `d`. You'll see:

```text
[detached (from session job)]
```

Now close your terminal, or drop the connection. Then come back:

```bash
ssh user@server
tmux ls
tmux attach -t job
```

The counter kept going while you were gone. Do the same without tmux and the
loop dies with the connection.

## Where I still use tmux

On servers, to protect a long process. That's exactly what tmux was made for. I
made a whole video about it,
[Tmux is a Server Tool. Stop Using it Wrong](https://youtu.be/u5bLEsxebw0){:target="\_blank"}.

On my Mac I use it for one thing. When I finish a livestream, my scripts render
the clips and the podcast, and that takes a long time. So every render runs in a
detached tmux session named after the livestream. My terminal only attaches to
it, so if I close my terminal, the render keeps going. And my Mac stays awake
(with `caffeinate`) exactly as long as that tmux session exists.

## Why I moved to kitty on my Mac

I was a huge tmux user, and sessions were my favorite feature. But when kitty
released sessions, I moved my local setup to kitty. I have a video about it,
[Kitty vs tmux - Why I Stopped Using tmux Locally](https://youtu.be/7Or7KfAou5A){:target="\_blank"},
so I won't repeat it here.

As far as I know, kitty doesn't keep your programs running like tmux does. kitty
sessions bring back the layout and the commands, but if you close kitty, the
programs themselves are gone. On my Mac I don't really need that, so I haven't
looked into it yet. But I will. If you want a video about it, let me know in the
comments.

I respect tmux a lot more now, because I know where it comes from. A typewriter
on a phone line, a program from Berlin, and one guy who was vaguely unhappy with
it.

## The timeline

| Year        | What happened                                                  |
| ----------- | -------------------------------------------------------------- |
| 3 Nov 1971  | Unix 1st Edition manual: terminals are `tty0`-`tty5`, a TTY 37 |
| Aug 1978    | DEC VT100 video terminal                                       |
| 5 Dec 1982  | BSD "Pseudo-teletype Driver" (`tty_pty.c`, 4.1cBSD)            |
| Aug 1983    | 4.2BSD ships PTYs to everyone                                  |
| Mar 1987    | screen by Oliver Laumann, TU Berlin, no detach yet             |
| 19 Oct 1988 | screen 2.0a adds detach (posted February 1989)                 |
| 1993        | screen maintained in Erlangen, under the GPL                   |
| 2007        | Nicholas Marriott's prototype, "nscr"                          |
| 9 Jul 2007  | tmux first commit, "Initial import to CVS"                     |
| 20 Nov 2007 | tmux 0.1                                                       |
| 1 Jun 2009  | tmux imported into OpenBSD                                     |
| 12 Jul 2009 | His OpenBSD Journal interview                                  |
| 20 Sep 2009 | tmux 1.0, splits in both directions                            |
| 18 Oct 2009 | OpenBSD 4.6 ships tmux, replacing window(1)                    |
| 2011        | His AsiaBSDCon paper, "The tmux terminal multiplexer"          |
| 2014        | screen 4.2.0 gets official vertical splits                     |
| Aug 2024    | screen 5.0                                                     |
| 9 Sep 2026  | tmux 3.8                                                       |
| 9 Dec 2026  | tmux 3.8a                                                      |

## Things I said in the video that need more detail

- **"A program from 1997 called screen."** I misspoke at the start of the video.
  screen is from 1987, and there's a correction on screen at that point.
- **"Typewriters from the 60s."** The Teletype Model 33 is from the 60s (the
  sources I found say 1963 or 1964), and Unix in 1971 expected the Model 37.
- **"Screen moved to the GNU license."** That was version 3.1.1, in the early
  90s. I couldn't pin down the exact date, so I didn't say one.
- **"Share one window between several terminals."** His exact words are in the
  quote above: "share a single window between multiple terminals, with other
  windows in the same session but entirely separate."
- **"Version 3.8 came out in September of this year."** And 3.8a came out on
  December 9th, the day I recorded the video.
- **"As far as I know kitty doesn't keep your programs running."** kitty
  sessions restore your windows, tabs and the commands in them, but the programs
  end when kitty closes. That's my understanding, tell me if I'm wrong.

## Sources

**My question and his answer**

- [History behind TMUX, tmux-users (March 2025)](https://groups.google.com/g/tmux-users/c/LQ6K9SRh8rc){:target="\_blank"}

**Teletypes, TTY and PTY**

- [UNIX Programmer's Manual, 1st Edition (1971), Dennis Ritchie](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/1stEdman.html){:target="\_blank"}
- [tty0(IV), 1st Edition Unix](https://www.tuhs.org/cgi-bin/utree.pl?file=V1/man/man4/tty0.4){:target="\_blank"}
- [VT100 (1978), vt100.net](https://www.vt100.net/timeline/1978.html){:target="\_blank"}
- [The TTY demystified, Linus Åkesson](https://www.linusakesson.net/programming/tty/){:target="\_blank"}
- [tty_pty.c, 4.1cBSD (1982)](https://www.tuhs.org/cgi-bin/utree.pl?file=4.1cBSD/a/sys/sys/tty_pty.c){:target="\_blank"}
- [Twenty Years of Berkeley Unix, Marshall Kirk McKusick](https://www.oreilly.com/openbook/opensources/book/kirkmck.html){:target="\_blank"}
- [pty(4), OpenBSD](https://man.openbsd.org/pty.4){:target="\_blank"}
- [pty(7), Linux](https://man7.org/linux/man-pages/man7/pty.7.html){:target="\_blank"}

**screen**

- [BSD screen manager, net.sources (March 1987)](https://groups.google.com/g/net.sources/c/5V9QWdIynTY){:target="\_blank"}
- [screen 2.0 source (1988)](https://sources.vsta.org/comp.sources.unix/volume17/screen2/part02){:target="\_blank"}
- [screen on comp.sources.unix (February 1989)](https://www.tuhs.org/Usenet/comp.sources.unix/1989-February/005958.html){:target="\_blank"}
- [GNU screen releases](https://ftp.gnu.org/gnu/screen/){:target="\_blank"}

**tmux**

- [Interview with Nicholas Marriott, OpenBSD Journal (July 2009)](https://undeadly.org/cgi?action=article&sid=20090712190402){:target="\_blank"}
- [The tmux terminal multiplexer, AsiaBSDCon 2011](https://github.com/tmux/tmux/blob/master/presentations/tmux_asiabsdcon11.pdf){:target="\_blank"}
- [tmux CHANGES](https://raw.githubusercontent.com/tmux/tmux/master/CHANGES){:target="\_blank"}
- [tmux FAQ](https://github.com/tmux/tmux/wiki/FAQ){:target="\_blank"}
- [tmux FAQ, tmux 1.8](https://raw.githubusercontent.com/tmux/tmux/1.8/FAQ){:target="\_blank"}
- [tmux.c in OpenBSD CVS](https://cvsweb.openbsd.org/src/usr.bin/tmux/tmux.c){:target="\_blank"}
- [OpenBSD 4.6](https://www.openbsd.org/46.html){:target="\_blank"}
- [tmux(1)](https://man.openbsd.org/tmux){:target="\_blank"}
- [tmux releases](https://github.com/tmux/tmux/releases){:target="\_blank"}

**Photos**

- [Teletype Model 33 ASR, Jason Scott, CC BY 2.0](<https://commons.wikimedia.org/wiki/File:Living_Computer_Museum_IMG_9970_%289636187383%29.jpg>){:target="\_blank"}
- [DEC VT100, Jason Scott, CC BY 2.0](https://commons.wikimedia.org/wiki/File:DEC_VT100_terminal.jpg){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  * [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
