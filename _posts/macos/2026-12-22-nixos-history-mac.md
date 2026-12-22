---
title: 'Nix Is All Over YouTube. Do Mac Users Actually Need It?'
description: >-
  My Mac setup script installs everything from Brewfiles, and 44 of my 83
  top-level Homebrew packages aren't in them anymore. People fix that with Nix
  and nix-darwin, so I went back to where Nix came from, the 2024 fight, and
  what it would actually add on my Mac, with the commands to count your own
  drift and every source I used.
image:
  path: ./../../assets/img/imgs/261222-thux-nixos-history-mac.avif
date: '2026-12-22 00:09:13 +0000'
categories:
  - macos
tags:
  - macos
  - nix
  - nixos
  - nix-darwin
  - home-manager
  - homebrew
  - history
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Why I made this video](#why-i-made-this-video)
- [Where Nix came from](#where-nix-came-from)
  * [The problem: DLL hell](#the-problem-dll-hell)
  * [2003: never overwrite a package](#2003-never-overwrite-a-package)
  * [The paper, the thesis and NixOS](#the-paper-the-thesis-and-nixos)
  * [Nixpkgs, the recipes](#nixpkgs-the-recipes)
  * [Build farm, binary cache, foundation](#build-farm-binary-cache-foundation)
  * [Aardvark to Zokor](#aardvark-to-zokor)
- [Flakes and the fight](#flakes-and-the-fight)
  * [Flakes](#flakes)
  * [The open letter](#the-open-letter)
  * [After the letter](#after-the-letter)
- [Nix on a Mac](#nix-on-a-mac)
  * [No NixOS on my M4 Pro](#no-nixos-on-my-m4-pro)
  * [nix-darwin and home-manager](#nix-darwin-and-home-manager)
- [Is it worth it?](#is-it-worth-it)
  * [My Brewfiles are out of date](#my-brewfiles-are-out-of-date)
  * [What Nix would add to a setup like mine](#what-nix-would-add-to-a-setup-like-mine)
  * [For a regular Mac user](#for-a-regular-mac-user)
  * [My question for you](#my-question-for-you)
- [Count your own Brewfile drift](#count-your-own-brewfile-drift)
- [What my settings would look like in nix-darwin](#what-my-settings-would-look-like-in-nix-darwin)
- [The timeline](#the-timeline)
- [Things I said in the video that need more detail](#things-i-said-in-the-video-that-need-more-detail)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='20IAO2Fpn2c' %}

## Why I made this video

Some of you already know that I have a script that sets up a new Mac for me. It
installs all of my packages from lists called Brewfiles, the files Homebrew
installs from. I have 4 of them in my dotfiles: base, essential, nice-to-haves
and optional.

When I checked, 44 out of the 83 top-level Homebrew packages on my Mac, and 25
of my 60 apps (casks), weren't in any of those Brewfiles. So my script is out of
date, it's out of sync with my actual setup.

There's this tool that I hear about a lot, Nix, and nix-darwin. To be honest, I
didn't know what they were or where they came from. So that's what I wanted to
figure out: is Nix worth it for macOS users? I'm not a programmer, I'm an infra
guy, so I learned this while making the video.

The video is about 13 minutes, so a lot didn't fit: the full quotes, the dates,
the commands to count your own Brewfile drift, what my settings would look like
in nix-darwin, and every source. That's what this post is for. If I got
something wrong, tell me in the comments of the video.

## Where Nix came from

### The problem: DLL hell

Installing a program usually means copying files into folders that other
programs share. Two programs can need the same library (code that many programs
use) in different versions. Upgrade it for one, and the other one can stop
working.

In his 2006 PhD thesis, Eelco Dolstra, the creator of Nix, calls it "the
well-known DLL hell, where upgrading or installing one application can cause a
failure in another application due to shared dynamic libraries."

His 2004 paper names a second problem, that upgrades aren't atomic (all or
nothing): "while a component is being overwritten with a newer version, the
component is in an inconsistent state and may well not work correctly." So an
upgrade that stops halfway can leave a program broken.

I haven't suffered from this in macOS itself, and all of the packages I install
go through Homebrew. But I did suffer from it in Linux servers at some point. So
if someone in the comments can explain why I don't run into this on macOS but I
did on Linux servers, let me know. The Homebrew FAQ has one line that might be
part of the answer: "we do not allow formulae to be built against outdated
versions."

### 2003: never overwrite a package

In March 2003 (the first commit is from March 13), Eelco Dolstra, a PhD student
at Utrecht University in the Netherlands, made the first commit of a tool called
Nix. It grew into one idea: never overwrite a package once it's built. The
thesis says it in one line:

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261222-nixos-never-destructive.avif){: width="500" }

Every package goes into its own folder inside one place, the Nix store
(`/nix/store`). The folder's name starts with a hash of everything used to build
that package, like a fingerprint. Change one ingredient and you get a new
folder. The old one stays, so two versions can live side by side. The thesis
again: "Components never change after they have been built".

### The paper, the thesis and NixOS

In 2004, Dolstra, Merijn de Jonge and Eelco Visser, all from Utrecht University,
presented "Nix: A Safe and Policy-Free System for Software Deployment" at LISA,
a conference for system administrators.

So Nix is two things: a package manager that installs programs, and a small
language you write its recipes and settings in. Okay, so it's the manager and
the language. That's what I have to remember.

Dolstra defended his thesis, "The Purely Functional Software Deployment Model",
on January 18, 2006. That same year, Armijn Hemel wrote his master's thesis,
"NixOS: the Nix based operating system" (dated August 24, 2006). NixOS is a
whole Linux system where everything, the programs and the settings, is written
in that language and built by Nix.

The first stable NixOS came out on October 31, 2013. Versions are named after
the year and the month they were planned for (YY.MM), so this one was 13.10:

![Image](./../../assets/img/imgs/261222-nixos-1310-aardvark.avif)

So Nix is the tool and the language, and NixOS is the operating system built
with it.

### Nixpkgs, the recipes

Nix installs programs from Nixpkgs, short for Nix packages. It's not an app
store. It's one big collection of recipes on GitHub. Each recipe says where a
program's source code comes from and how to build it. Nix follows the recipe, or
downloads a copy that was already built from a cache, and puts the result in its
own folder in the Nix store.

Homebrew works the same way, with recipes it calls formulae.

Repology, a site that compares package collections, counts over 121,000 projects
in Nixpkgs, more than any other collection it tracks. Dolstra's thesis, in 2006,
showed 278 ("Figure 7.1 shows 278 components for which Nixpkgs contains
expressions").

### Build farm, binary cache, foundation

- **2008:** Dolstra started Hydra, a build farm, servers that build the recipes
  ahead of time.
- **December 6, 2012:** Nix 1.2 added the binary cache. The release notes call
  it "a new binary substituter mechanism", a simpler way to download those
  ready-made copies instead of building every program on your own computer.
- **2015:** the NixOS Foundation was set up in the Netherlands. The announcement
  says it "was started to improve our ability to maintain and extend the
  infrastructure used by the Nix related projects."

### Aardvark to Zokor

Every NixOS release also gets an animal name, one letter of the alphabet at a
time. 13.10 was Aardvark, then Baboon, Caterpillar, Dingo. NixOS 26.11, out on
December 3, 2026, is Zokor, the letter Z. So the next one, 27.05, starts over at
A, with Axolotl.

Is that the ajolote? The Mexican animal? Yes, the axolotl is the ajolote.

## Flakes and the fight

### Flakes

Nix still had a gap. A NixOS config, the file that describes your whole system,
used whatever version of Nixpkgs your computer pointed to. So rebuilding the
same config later could give you a different system.

On July 15, 2019, Eelco Dolstra proposed a fix called flakes, in RFC 49:

![Image](./../../assets/img/imgs/261222-nixos-rfc49-flakes.avif)

A flake isn't a package. It's your config plus a lock file (`flake.lock`) that
records the exact versions it uses.

The proposal was withdrawn on July 16, 2020, without being accepted. But Nix
shipped flakes anyway in Nix 2.4, on November 1, 2021, as an experimental
feature you turn on yourself. The 2.4 release notes say "Flakes are currently
marked as experimental", and they still are.

Even so, people use them. In the 2025 Nix community survey (nearly 3,400
people), flakes are the top experimental feature:

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261222-nixos-survey-flakes.avif){: width="500" }

So the proposal was never accepted, the feature was never officially finished,
and about four in five people in the survey use it anyway.

### The open letter

This part is about people, so I'm only saying what each side wrote, in their own
words.

In April 2024, an anonymous open letter with more than 100 signatures was
published, titled "Eelco Dolstra's leadership is corrosive to the Nix project".
It asked him to step back: "In our view, Eelco should resign from all of his
formal roles in the project and take at least a 6 months break from involvement
at all, to allow the community ownership of the project to get on its feet in
practice."

What the letter said, in its words:

- **No title, but the final say:** "Although he holds no formal title of such,
  which is indeed symptomatic of the social problems, he tends to be the
  effective Benevolent Dictator for Life (BDFL) of Nix".
- **Overruling decisions:** "decisions like adding members to the team are
  overruled by Eelco on a whim without any recourse for discussion" (the team
  here is the CppNix team, the people who maintain the Nix tool).
- **Blocking a change to how Nix is built:** "Single-handedly blocking Meson,
  which has a passed RFC, for five years".
- **Ignoring, then reopening:** "ignoring people when they are inconvenient,
  then only responding possibly months later after a decision was already made,
  vetoing it." The example in the letter is sponsorship: after months of
  discussion in the board about letting the community veto NixCon sponsors, the
  letter says he "began re-litigating the issue of whether we need to limit
  sponsorship to begin with". Those arguments were over Anduril, a military
  contractor.
- **His company:** a section called "Eelco's repeated undeclared, unmanaged
  conflicts of interest", about his role at Determinate Systems.

The letter also says "a lot of its success today can be attributed to his work,
for which we are very grateful."

I saw a short by Vimjoyer the other day asking if you love dix. Do you? (dix is
a tool that diffs Nix closures, link in the sources.)

### After the letter

Dolstra replied on April 26, 2024, in a post on the Determinate Systems blog,
"On community in Nix". He wrote that he is "just one member of the five-member
Nix team and hold no more formal authority than the others in determining the
direction of the team."

The next day the NixOS Foundation board posted a "Small update from the board".
It said the update posted by Determinate Systems "was made independently by them
and does not reflect the views of the board. The post was published without our
consultation or knowledge."

On May 1, 2024, in "NixOS Foundation board: Giving power to the community", the
board announced that he was stepping down from the board:

![Image](./../../assets/img/imgs/261222-nixos-board-steps-down.avif)

"This decision was made amicably and in mutual agreement with the board that
this is the right thing to do."

Then:

- **May 6, 2024:** a group announced Lix, "an independent variant of the Nix
  package manager", a fork of Nix.
- **September 27, 2025:** five moderators resigned, in "A statement from members
  of the moderation team", "in protest of the Steering Committee's ongoing
  pattern of attempting to interfere with moderation team operation, membership
  and specific moderation decisions."
- **August 7, 2026:** "The Nixpkgs core team has disbanded". It was a two-person
  team.
- **December 3, 2026:** NixOS 26.11 still came out, "made possible due to the
  efforts of 3348 contributors, who authored 73910 commits since the previous
  release."

One thing I want to be clear about: Dolstra left the board, not Nix. The
moderators and the core team members who left later were other people.

## Nix on a Mac

### No NixOS on my M4 Pro

NixOS is Linux. On a Mac with Apple's chips, NixOS relies on Asahi Linux. The
nixos-apple-silicon README says "we rely primarily on their hard work". And
Asahi Linux has no installer for the M4 Pro or M4 Max, like the one I have:

![Image](./../../assets/img/imgs/261222-nixos-asahi-m4.avif)

So I can't install NixOS directly on my Mac.

It does run in a virtual machine. Mitchell Hashimoto, the creator of Ghostty,
uses macOS with NixOS in a VM as his main development setup. In his nixos-config
README: "I like to use macOS as the host OS and NixOS within a VM as my primary
development environment." And: "I've been doing this since late 2020". I didn't
know this, interesting.

Would I run it in a virtual machine? I don't think so. I don't know, we'll see.

Nix itself, the package manager, does run on macOS. The Mac's system disk is
read-only, so Nix gets its own disk volume. The Nix manual says the installer
will "create a new APFS volume for your Nix store".

### nix-darwin and home-manager

A project called nix-darwin brings the NixOS idea to the Mac. It isn't NixOS, it
runs on top of macOS (Darwin is the name of the core of macOS). The README:
"This project aims to bring the convenience of a declarative system approach to
macOS."

You list your apps and settings, like the Dock and the keyboard, in a file. Then
you rebuild (`darwin-rebuild switch`), and the Mac changes to match. There's an
example with my own settings
[further down](#what-my-settings-would-look-like-in-nix-darwin).

Another project, home-manager, does the same for your dotfiles, the config files
of your programs, on Mac and Linux. Both use the Nix language, and the
home-manager README has a warning about it: "Unfortunately, it is quite possible
to get difficult to understand errors when working with Home Manager. You should
therefore be comfortable using the Nix language and the various tools in the Nix
ecosystem."

These are plain text files, so an AI agent can edit them. And I wouldn't worry
about it too much. I don't know how good AI agents are with Nix and its
language. I assume they're proficient, and I hope they are, because I have zero
interest in learning Nix. But I would consider using it, maybe.

## Is it worth it?

### My Brewfiles are out of date

Many Mac apps with a window aren't in Nixpkgs, so nix-darwin can install them
through Homebrew instead. So on a Mac, Nix doesn't fully replace Homebrew.

There's also a bug report from May 24, 2020, Nix issue 3616, and it's still
open:

![Image](./../../assets/img/imgs/261222-nixos-issue-3616.avif)

Then my own numbers, from my Mac on December 21, 2026:

| What                             | On my Mac | Not in any of my 4 Brewfiles |
| -------------------------------- | --------- | ---------------------------- |
| Formulae nothing else depends on | 83        | 44                           |
| Of those, the ones I asked for   | 77        | 38                           |
| Casks (apps)                     | 60        | 25                           |

Homebrew can already remove what isn't in a Brewfile, with
`brew bundle cleanup`. And nix-darwin can do it on every rebuild with
`homebrew.onActivation.cleanup`. It has four settings:

- `"none"` (the default): anything not in the file stays installed.
- `"check"`: the rebuild fails and lists the extra packages.
- `"uninstall"`: it runs `brew bundle` with `--cleanup`, so everything not in
  the file is uninstalled.
- `"zap"`: the same, plus `--zap`, which also removes the files a cask left
  behind.

I think this would be nice, keeping my actual dotfiles in sync with my computer
and not having to worry about them. What I don't know is the drawbacks. It
sounds great on paper, but in practice, how good is it? I'd like to know more,
so let me know.

### What Nix would add to a setup like mine

- **Rollbacks.** Nix keeps old versions: every rebuild is a generation you can
  roll back to. Homebrew removes old versions after an upgrade. Its FAQ:
  "Homebrew automatically uninstalls old versions of each formula that is
  upgraded with `brew upgrade`, and periodically performs additional cleanup
  every 30 days."
- **One config for the Mac and the servers.** With home-manager, one config can
  set up my dotfiles on the Mac and on my Linux servers.
- **Settings that stay applied.** My setup script has 34 lines that change macOS
  settings. They run once, when I set up the Mac. nix-darwin can hold settings
  like those and apply them again on every rebuild.
- **The cost.** A second package manager next to Homebrew, and a new language.
- **Less support for Macs.** The Nixpkgs manual puts Apple-chip Macs in the
  second support tier. Only Linux on Intel and AMD chips is in the first:

<!-- prettier-ignore -->
![Image](./../../assets/img/imgs/261222-nixos-platform-tiers.avif){: width="250" }

But how often do I need to roll back a package? I haven't done that in months. I
did it with yabai a couple of months ago, and it was nothing hard to do. An AI
agent did it for me.

### For a regular Mac user

- nix-darwin installs App Store apps with a tool called mas, on its own or
  through Homebrew (`homebrew.masApps`).
- Rollbacks and one config for many machines are built for rebuilding a Mac or
  keeping several computers the same.
- Using nix-darwin means editing a config file and running a rebuild command in
  the terminal.
- Removing Nix installed with the old install script takes 7 manual steps, in
  the Nix manual. The newer installers come with an uninstaller.

### My question for you

Do people install Nix just because they saw it in a YouTube video, or do they
have a real use case? Do they know what they're doing, do they have a solid
reason to use Nix? Or is it something they're doing because it's a hot topic
now? Or it's not anymore? I don't know. What do you think? Let me know in the
comments of the video.

## Count your own Brewfile drift

These commands only read, they don't install or remove anything. Put your own
Brewfile paths in `BREWFILES` (I have 4, so mine uses a wildcard). It works in
zsh and bash:

```bash
BREWFILES=(~/github/dotfiles-latest/brew/*/Brewfile)

for f in "${BREWFILES[@]}"; do brew bundle list --file="$f" --formula; done | sed 's|.*/||' | sort -u > /tmp/listed-formulae.txt
for f in "${BREWFILES[@]}"; do brew bundle list --file="$f" --cask; done | sed 's|.*/||' | sort -u > /tmp/listed-casks.txt
```

How many formulae and casks you have:

```bash
brew leaves | wc -l
brew list --cask | wc -l
```

Which ones aren't in any of your Brewfiles (add `| wc -l` to count them):

```bash
brew leaves | sed 's|.*/||' | sort -u | comm -23 - /tmp/listed-formulae.txt
brew list --cask | sed 's|.*/||' | sort -u | comm -23 - /tmp/listed-casks.txt
```

On my Mac that's 44 formulae and 25 casks. A few notes:

- `brew leaves` lists the formulae that no other installed formula or cask
  depends on. `brew leaves --installed-on-request` only lists the ones you
  installed yourself (77 on my Mac, 38 of them not in my Brewfiles).
- The `sed` drops the tap part of a name, so `jesseduffield/lazygit/lazygit` in
  a Brewfile matches `lazygit` from Homebrew core. Without it, my count was 45.
- If you only have one Brewfile, `brew bundle dump --file=-` prints everything
  installed as a Brewfile, and you can diff that against yours.

<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
 
<!-- tip=green, info=blue, warning=yellow, danger=red -->
 
> If your packages are split over several Brewfiles like mine, don't run `brew bundle cleanup --force` against one of them. It uninstalls everything that isn't in that one file, including what's in the other Brewfiles. Without `--force`, my Homebrew version asks before removing anything.
{: .prompt-warning }
 
<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

## What my settings would look like in nix-darwin

My setup script sets macOS settings with `defaults write`, like these lines:

```bash
defaults write com.apple.dock autohide -bool true
defaults write com.apple.dock show-recents -bool false
defaults write com.apple.dock mru-spaces -bool false
defaults write com.apple.dock "tilesize" -int "36"
defaults write -g KeyRepeat -int 1
defaults write -g InitialKeyRepeat -int 50
defaults write NSGlobalDomain _HIHideMenuBar -bool true
defaults write com.apple.finder "ShowPathbar" -bool "true"
defaults write com.apple.finder "FXPreferredViewStyle" -string "clmv"
```

In nix-darwin, the same settings, plus two of my casks with cleanup turned on,
would look something like this. The option names are from nix-darwin's source, I
haven't run this on my Mac, and a real config needs more around it (the flake
and the rest of the system):

```nix
{
  system.primaryUser = "linkarzu";

  system.defaults.dock.autohide = true;
  system.defaults.dock.show-recents = false;
  system.defaults.dock.mru-spaces = false;
  system.defaults.dock.tilesize = 36;
  system.defaults.NSGlobalDomain.KeyRepeat = 1;
  system.defaults.NSGlobalDomain.InitialKeyRepeat = 50;
  system.defaults.NSGlobalDomain._HIHideMenuBar = true;
  system.defaults.finder.ShowPathbar = true;
  system.defaults.finder.FXPreferredViewStyle = "clmv";

  homebrew.enable = true;
  homebrew.casks = [ "kitty" "ghostty" ];
  homebrew.onActivation.cleanup = "zap";
}
```

The difference is that my script runs those `defaults write` lines once, and
nix-darwin applies the settings again on every `darwin-rebuild switch`.

## The timeline

| Date        | What happened                                                      |
| ----------- | ------------------------------------------------------------------ |
| 13 Mar 2003 | First Nix commit, Eelco Dolstra, Utrecht University                |
| 2004        | "Nix: A Safe and Policy-Free System for Software Deployment", LISA |
| 18 Jan 2006 | Dolstra defends his PhD thesis                                     |
| 24 Aug 2006 | Armijn Hemel's master's thesis on NixOS                            |
| 2008        | Hydra build farm                                                   |
| 6 Dec 2012  | Nix 1.2, the binary cache                                          |
| 31 Oct 2013 | NixOS 13.10 "Aardvark", the first stable release                   |
| 2015        | NixOS Foundation                                                   |
| 15 Jul 2019 | RFC 49, flakes                                                     |
| 24 May 2020 | Nix issue 3616, macOS updates break Nix (still open)               |
| 16 Jul 2020 | RFC 49 withdrawn                                                   |
| 1 Nov 2021  | Nix 2.4 ships flakes as experimental                               |
| Apr 2024    | The open letter                                                    |
| 26 Apr 2024 | Dolstra's reply, "On community in Nix"                             |
| 1 May 2024  | Dolstra steps down from the NixOS Foundation board                 |
| 6 May 2024  | Lix announced                                                      |
| 27 Sep 2025 | Five moderators resign                                             |
| 7 Aug 2026  | The Nixpkgs core team disbands                                     |
| 3 Dec 2026  | NixOS 26.11 "Zokor", 3,348 contributors                            |

## Things I said in the video that need more detail

- **"A Mac with an M4 chip, like the one I have."** Mine is an M4 Pro. Asahi
  Linux's table for the M4 Pro and M4 Max devices says "no" under installer for
  every model.
- **"44 of my 83 top-level Homebrew packages, the ones I installed myself."**
  The 83 is `brew leaves`, the formulae nothing else depends on. Counting only
  the ones I installed myself (`brew leaves --installed-on-request`), it's 38
  of 77. The commands are in
  [Count your own Brewfile drift](#count-your-own-brewfile-drift).
- **"34 lines that change macOS settings."** That's 33 active `defaults write`
  lines plus `sudo nvram StartupMute=%01` (which turns off the startup sound).
  There's one more `defaults write` line in the script, but it's commented out.
- **The `experimental-features = nix-command flakes` line on screen.** That's
  the line the NixOS wiki gives to turn flakes on. The Nix 2.4 release notes
  only show `nix-command`.
- **"Blocked an approved change to how Nix is built."** The letter's words are
  "Meson, which has a passed RFC". Meson is a build system.
- **"In his reply."** It was a post on the Determinate Systems blog, "On
  community in Nix", on April 26, 2024.
- **"Days later, a group forked Nix into Lix."** Lix was announced on NixOS
  Discourse on May 6, 2024, five days after the board's post.
- **"Zokor, the letter C."** I said C, it's Z, the end of the alphabet. That's
  why the next one starts over at A.
- **"Nixpkgs puts Apple-chip Macs in its second support tier."** That's the
  Platform Support table in the Nixpkgs manual. RFC 46, where the tiers were
  proposed, is from before there were Apple-chip Macs.
- **"Do you love dix?"** dix is a tool that diffs Nix closures (what changed
  between two builds). Vimjoyer's short is in the sources.

## Sources

**Where Nix came from**

- [Eelco Dolstra, The Purely Functional Software Deployment Model, PhD thesis (2006)](https://edolstra.github.io/pubs/phd-thesis.pdf){:target="\_blank"}
- [Nix: A Safe and Policy-Free System for Software Deployment, LISA 2004](https://edolstra.github.io/pubs/nspfssd-lisa2004-final.pdf){:target="\_blank"}
- [Armijn Hemel, NixOS: the Nix based operating system, master's thesis (2006)](https://web.archive.org/web/20231001011857/https://nixos.org/docs/SCR-2005-091.pdf){:target="\_blank"}
- [Nix on GitHub](https://github.com/NixOS/nix){:target="\_blank"}
- [Nixpkgs on GitHub](https://github.com/NixOS/nixpkgs){:target="\_blank"}
- [NixOS release notes](https://nixos.org/manual/nixos/stable/release-notes){:target="\_blank"}
- [Repology statistics](https://repology.org/repositories/statistics/total){:target="\_blank"}
- [Hydra](https://hydra.nixos.org/){:target="\_blank"}
- [Nix 1.2 release notes](https://nix.dev/manual/nix/latest/release-notes/rl-1.2){:target="\_blank"}
- [NixOS Foundation (2015)](https://nixos.org/blog/announcements/2015/nixos-foundation){:target="\_blank"}
- [NixOS 26.11 released](https://nixos.org/blog/announcements/2026/nixos-2611){:target="\_blank"}

**Flakes**

- [RFC 49, flakes](https://github.com/NixOS/rfcs/pull/49){:target="\_blank"}
- [Nix 2.4 release notes](https://nix.dev/manual/nix/latest/release-notes/rl-2.4){:target="\_blank"}
- [Nix community survey 2025](https://nixos.org/surveys/community/2025){:target="\_blank"}

**The 2024 open letter and after**

- [The open letter (archived April 25, 2024)](https://web.archive.org/web/20240425123613/https://save-nix-together.org/){:target="\_blank"}
- [Eelco Dolstra, On community in Nix (Determinate Systems)](https://determinate.systems/posts/on-community-in-nix){:target="\_blank"}
- [Small update from the board (NixOS Discourse)](https://discourse.nixos.org/t/44292){:target="\_blank"}
- [NixOS Foundation board: Giving power to the community (NixOS Discourse)](https://discourse.nixos.org/t/44552){:target="\_blank"}
- [Lix: an independent variant of the Nix package manager (NixOS Discourse)](https://discourse.nixos.org/t/44975){:target="\_blank"}
- [Lix](https://lix.systems/){:target="\_blank"}
- [A statement from members of the moderation team (NixOS Discourse)](https://discourse.nixos.org/t/69828){:target="\_blank"}
- [The Nixpkgs core team has disbanded (NixOS Discourse)](https://discourse.nixos.org/t/79413){:target="\_blank"}
- [Vimjoyer's short about dix](https://www.youtube.com/shorts/cP_zkR1aldE){:target="\_blank"}

**Nix on a Mac**

- [Asahi Linux, M4 support](https://asahilinux.org/docs/platform/feature-support/m4/){:target="\_blank"}
- [nixos-apple-silicon](https://github.com/nix-community/nixos-apple-silicon){:target="\_blank"}
- [Mitchell Hashimoto's nixos-config](https://github.com/mitchellh/nixos-config){:target="\_blank"}
- [nix-darwin](https://github.com/nix-darwin/nix-darwin){:target="\_blank"}
- [Home Manager](https://github.com/nix-community/home-manager){:target="\_blank"}
- [Nix issue 3616, macOS updates break Nix](https://github.com/NixOS/nix/issues/3616){:target="\_blank"}
- [Nixpkgs platform tiers](https://nixos.org/manual/nixpkgs/unstable/#sec-platform-tiers){:target="\_blank"}
- [Uninstalling Nix](https://nix.dev/manual/nix/latest/installation/uninstall){:target="\_blank"}

**Homebrew**

- [Homebrew](https://github.com/Homebrew/brew){:target="\_blank"}
- [Homebrew FAQ](https://docs.brew.sh/FAQ){:target="\_blank"}
- [mas](https://github.com/mas-cli/mas){:target="\_blank"}

**My setup**

- [My Brewfiles](https://github.com/linkarzu/dotfiles-latest/tree/main/brew){:target="\_blank"}
- [My macOS setup script](https://github.com/linkarzu/dotfiles-latest/blob/main/scripts/macos/mac/setup/010-firstTimeSetup.sh){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
