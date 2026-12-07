---
title: 'Why AI Agents Run Slower on macOS Than Linux, on the Same Mac'
description: >-
  I ran the same test on the same M4 Pro, once on macOS and once on Linux.
  Deleting a JavaScript project took 23 seconds on macOS and 3 on Linux. These
  are all my numbers, the commands so you can run it yourself, and every source
  I used for the video.
image:
  path: ./../../assets/img/imgs/261207-thux-macos-agents-slow.avif
date: '2026-12-07 06:10:00 +0000'
categories:
  - macos
tags:
  - macos
  - linux
  - ai-agents
  - apfs
  - xprotect
  - benchmark
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Same Mac, macOS vs Linux](#same-mac-macos-vs-linux)
- [What an AI agent actually does](#what-an-ai-agent-actually-does)
- [The myth: it's the kernel](#the-myth-its-the-kernel)
- [Culprit one: the security checks](#culprit-one-the-security-checks)
  * [2019: every new program gets scanned](#2019-every-new-program-gets-scanned)
  * [The day Macs couldn't open apps](#the-day-macs-couldnt-open-apps)
  * [The checks keep growing](#the-checks-keep-growing)
- [Culprit two: the file system](#culprit-two-the-file-system)
- [I tested my own machines](#i-tested-my-own-machines)
  * [Every round](#every-round)
  * [Two things I said in the video that need more detail](#two-things-i-said-in-the-video-that-need-more-detail)
- [Run the test yourself](#run-the-test-yourself)
- [Can you fix it?](#can-you-fix-it)
  * [Developer Tools, for the security checks](#developer-tools-for-the-security-checks)
  * [No switch for the file system](#no-switch-for-the-file-system)
- [Why none of this was a mistake](#why-none-of-this-was-a-mistake)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='7ij0EZQdq-U' %}

## Same Mac, macOS vs Linux

I ran the exact same test twice, on the exact same Mac. Same chip, same SSD,
same files. On macOS it took 23 seconds. On Linux it took 3.

Nothing changed in the hardware, only the operating system. And if you use AI
agents on a Mac like I do, that's the gap you pay every single day. So I wanted
to understand why.

The video is only 8 minutes, so a lot didn't fit: every round of my tests, how
each machine was set up, the commands so you can run it yourself, and all the
links. That's what this post is for.

## What an AI agent actually does

When you ask an agent to fix something, it doesn't just think. It runs programs.
`git status`, `rg`, `node`, your tests, `git` again. Hundreds of tiny programs
in a few minutes, and every sub-agent starts its own.

It also creates and deletes thousands of small files: worktrees, `node_modules`,
build folders.

So the question is not "is my Mac fast". The question is: how fast can macOS
start a program, and how fast can it create and delete a file?

## The myth: it's the kernel

You're going to hear people say it's the kernel. macOS is built on Mach, a
research kernel that started at Carnegie Mellon in 1985. NeXT used it, Apple
bought NeXT in 1997, and that became the core of Mac OS X in March 2001.

But Apple's own Kernel Programming Guide says they put Mach and BSD into one
kernel "primarily for performance". And after two research passes I couldn't
find a single source that shows the kernel is the problem. So I dropped that
one. The real story starts in 2007.

## Culprit one: the security checks

- **2007**, Mac OS X Leopard starts putting a quarantine flag on files you
  download in Safari, Mail and other apps. Those apps set the flag, not every
  file gets it.
- **2009**, Snow Leopard ships XProtect, a built-in malware check that Apple
  presented as an improvement to quarantine and barely talked about.
- **2012**, Gatekeeper, which by default only lets you open apps from the App
  Store or from developers registered with Apple.

Each one of these was a good idea. Malware on the Mac is real. But each one adds
a step between you pressing Enter and the program actually running.

### 2019: every new program gets scanned

The big one was Catalina, in 2019. Apple's own Platform Security guide says
XProtect checks a program when it's first launched, and every time it changes.
Not just downloads.

Now think about what developers do all day: build, test, build again. Every
build is a new program.

In May 2020 Michael Tsai collected a post called "macOS 10.15: Slow by Design",
where a one-line script sometimes waited almost a second before it ran. The
original post by Allan Odgaard is gone now (404), so I linked Michael's copy
below.

### The day Macs couldn't open apps

November 12, 2020, Big Sur launch day. Starting around 3:25 PM EST, Macs all
over the world couldn't open apps. Apple's check server, `ocsp.apple.com`,
stopped answering, and apps just sat there waiting until the check gave up. For
about an hour, how fast your Mac opened an app depended on a server in Apple's
data center.

I was on Big Sur back then, and I don't even remember this happening. That's how
invisible these checks are, until the day they break.

Apple never said what caused it, so I'm not giving a cause either.

That same year Apple silicon showed up, and every arm64 program now has to be
signed, even the ones you compile yourself. An ad-hoc signature is enough, and
the linker adds it for you, but it's still one more step.

### The checks keep growing

- **May 2025**, Howard Oakley timed the first-run check: 0.195 seconds on
  Ventura and 0.303 on Sequoia. The XProtect rules went from 218 to 381.
- **September 2025**, Nicholas Nethercote wrote about faster Rust builds on Mac.
  The Rust compiler's `tests/ui` suite took 9 minutes 42 seconds on a Mac, and 3
  minutes 33 with the terminal excluded from the scan. That measurement is Mads
  Marquart's, quoted in the post.
- **June 2026**, someone opened issue 25719 in the Codex repo. Codex started so
  many processes (1,503 of them) that `syspolicyd`, the process behind these
  checks, was using 181% of the CPU and up to 8.5 GB of RAM, and WindowServer
  panicked.

To be fair, part of that last one was a bug in Codex, and a fix was reported in
Codex 26.901.51231. But it shows you where the pressure is.

## Culprit two: the file system

The checks are only half of it. The 23 seconds at the beginning were mostly file
work: deleting a huge folder full of tiny files.

Since 2017, Macs with SSDs use APFS, a file system built for snapshots, clones
and encryption on flash storage. Hard drives and Fusion Drives followed in 2018.
Great features.

A developer called NullVoxPopuli made a simple benchmark: delete a big
JavaScript project, then install it again. People send their results as pull
requests, and the table in the repo is huge now. Two rows from it:

| Machine         | OS                        | Clean (s) | Install (s) |
| --------------- | ------------------------- | --------- | ----------- |
| Apple M1, 16 GB | macOS 15.3.1, APFS        | 37.8      | 33.3        |
| Apple M1, 16 GB | Asahi Linux (NixOS), ext4 | 2.8       | 12.3        |

In the video I said "on the same M1 Mac". Going back to the table for this post,
those two rows come from two different people with the same chip (one has a 500
GB SSD, the other 1 TB). Same chip, not the same machine. That's exactly why I
ran the test on my own Mac, keep reading.

And no, it's not Spotlight. In the same table, an M4 Air on macOS 26.5.1 took
31.7 seconds with Spotlight on and 33.0 with it off.

## I tested my own machines

I'm not a programmer, I'm an infra guy. Network and monitoring engineer. So when
somebody shows me a number, I want to measure it myself.

I ran the NullVoxPopuli test on 3 machines on 2026-12-06. Install once to fill
the cache, then 3 rounds of clean + install.

| Machine                                   | Clean (avg) | Install (avg) |
| ----------------------------------------- | ----------- | ------------- |
| M4 Pro, macOS 15.7.5, APFS                | 23.1 s      | 24.0 s        |
| Same M4 Pro, Linux (OrbStack), btrfs      | 3.1 s       | 16.6 s        |
| docker4, 2018 mini PC in my homelab, ext4 | 11.2 s      | 45.3 s        |

On the same chip, Linux deletes the files 7.4 times faster (23.07 ÷ 3.13). And a
VM with 2 cores of a 2018 mini PC and 3 GB of RAM deleted the folder 2.1 times
faster than my M4 Pro (23.1 ÷ 11.2). It did lose the install, because installing
needs real CPU.

So it's not the chip. Deleting files is where macOS loses.

### Every round

**M4 Pro, macOS 15.7.5 (APFS)**

- Clean: 23.6 / 23.0 / 22.6 s
- Install: 23.8 / 24.0 / 24.3 s

**Same M4 Pro, OrbStack `node:22` container on a Linux volume** (btrfs, 14
cores, 11 GB)

- Clean: 3.3 / 3.0 / 3.1 s
- Install: 16.4 / 17.1 / 16.3 s

**docker4** (Xen VM in my homelab, 2 vCPU of an i7-8700T from 2018, 3 GB of RAM,
ext4, `node:22` container)

- Clean: 12.7 / 9.3 / 11.6 s
- Install: 44.3 / 48.5 / 43.2 s

pnpm was 10.2.1 everywhere.

### Two things I said in the video that need more detail

- **"Linux in a virtual machine"**: on the Mac it was an OrbStack container, and
  the project lived on a Linux volume (btrfs), not on a folder shared from
  macOS. OrbStack runs its containers inside its own lightweight Linux VM, so
  the files were handled by the Linux kernel and its file system, on the same
  SSD. If you share a macOS folder into the VM instead, you're back on APFS and
  you won't see the same numbers.
- **macOS version**: my Mac was on Sequoia 15.7.5 when I ran this, not Tahoe.
  The Tahoe change I mention at the end is about notarized apps, and it doesn't
  help the programs your agent builds anyway.

## Run the test yourself

You need `node` 22.11 or newer and `pnpm` 10.2 or newer.

```bash
git clone https://github.com/NullVoxPopuli/disk-perf-git-and-pnpm.git
cd disk-perf-git-and-pnpm

# Fill the cache so you don't hit the network during testing
pnpm install

# The clean test
time ( git clean -Xfd; git clean -fd )

# The install test
time ( pnpm install )
```

In zsh your number is `total`, in bash it's `real`. Run the clean and install
pair 3 times and write down every round, not just the best one.

To try Linux on the same Mac, the way I did it, run the same commands inside a
container in OrbStack, with the repo cloned inside the container (or on a Docker
volume), not in a folder mounted from macOS.

If you run it, put your numbers in the YouTube comments, I want to see them. And
send them to NullVoxPopuli's repo as a pull request too, that table is the best
data out there.

## Can you fix it?

### Developer Tools, for the security checks

Partly. Go to System Settings, Privacy & Security, and scroll down to Developer
Tools. Add your terminal there, and the programs it starts skip that malware
scan. That's how the Rust tests got almost 3 times faster in Nethercote's post.

But be honest with yourself here: you're turning off a security feature for
everything that terminal runs, including whatever your agent downloads and
executes. Nethercote warns about this too. I'm not telling you to do it, I'm
telling you it exists.

<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
 
<!-- tip=green, info=blue, warning=yellow, danger=red -->
 
> Adding your terminal to Developer Tools only helps with the security checks. It doesn't make APFS delete files any faster.
{: .prompt-warning }
 
<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

### No switch for the file system

For the file system, there's no switch. Your options are a Linux VM or container
on your Mac, like the one I used, or a separate Linux box for agent work, which
is exactly what Theo did this year (videos linked below).

## Why none of this was a mistake

Every check was added for a real reason, one year at a time, back when a person
started a few programs a minute. Then agents showed up and started thousands.

Apple is moving. Since Tahoe, notarized apps skip the up-front scan. But the
programs your agent builds and runs are not notarized.

So the security you never noticed for 19 years (counting from the 2007
quarantine flag) is now the thing you notice the most.

I'm going to keep using my Mac. I just know now where the seconds go.

## Sources

**The tests**

- [NullVoxPopuli, disk-perf-git-and-pnpm (the test I ran, and its results table)](https://github.com/NullVoxPopuli/disk-perf-git-and-pnpm){:target="\_blank"}

**The kernel**

- [Apple Kernel Programming Guide, Mach](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/Mach/Mach.html){:target="\_blank"}

**The security checks**

- [Kolide, the evolution of macOS Gatekeeper](https://kolide.com/blog/the-evolution-of-macos-gatekeeper){:target="\_blank"}
- [Eclectic Light, a short history of malware protection in macOS](https://eclecticlight.co/2021/07/26/a-short-history-of-malware-protection-in-macos/){:target="\_blank"}
- [Apple Platform Security, protecting against malware](https://support.apple.com/guide/security/protecting-against-malware-sec469d47bd8/web){:target="\_blank"}
- [Michael Tsai, macOS 10.15: Slow by Design](https://mjtsai.com/blog/2020/05/22/macos-10-15-slow-by-design){:target="\_blank"}
- [TidBITS, the November 12, 2020 outage](https://tidbits.com/2020/11/13/apple-network-failure-destroys-an-afternoon-of-worldwide-mac-productivity/){:target="\_blank"}
- [Big Sur 11.0.1 universal apps release notes](https://developer.apple.com/documentation/macos-release-notes/macos-big-sur-11_0_1-universal-apps-release-notes){:target="\_blank"}
- [Howard Oakley, checking code can take longer now](https://eclecticlight.co/2025/05/04/last-week-on-my-mac-checking-code-can-take-longer-now/){:target="\_blank"}
- [Nicholas Nethercote, faster Rust builds on Mac](https://nnethercote.github.io/2025/09/04/faster-rust-builds-on-mac.html){:target="\_blank"}
- [Codex issue 25719](https://github.com/openai/codex/issues/25719){:target="\_blank"}
- [Howard Oakley, is Tahoe quicker to launch apps first time?](https://eclecticlight.co/2025/10/13/is-tahoe-quicker-to-launch-apps-first-time/){:target="\_blank"}

**The file system**

- [Apple, APFS in High Sierra](https://support.apple.com/HT208018){:target="\_blank"}

**Running agents on Linux instead**

- [Theo, video 1](https://www.youtube.com/watch?v=9tGrhrVKCrE){:target="\_blank"}
- [Theo, video 2](https://www.youtube.com/watch?v=4wVNFaFDIn8){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
