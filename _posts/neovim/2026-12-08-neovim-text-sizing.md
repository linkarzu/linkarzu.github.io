---
title: "Why Neovim Still Can't Show Big Markdown Headings"
description: >-
  kitty can already draw text twice as big with one escape code. I built the
  draft Neovim pull request that uses it and ran it myself: it looks real, until
  you split the window. These are my tests, Justin's plan, what's still missing,
  which terminals draw it, and how to try it yourself.
image:
  path: ./../../assets/img/imgs/261208-thux-neovim-text-sizing.avif
date: '2026-12-08 06:10:00 +0000'
categories:
  - neovim
tags:
  - neovim
  - kitty
  - markdown
  - terminal
  - text-sizing
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Emacs has big headings, Neovim doesn't](#emacs-has-big-headings-neovim-doesnt)
- [I asked Justin and Kovid](#i-asked-justin-and-kovid)
- [kitty already can](#kitty-already-can)
  * [Try it in your terminal](#try-it-in-your-terminal)
  * [Per character, and still a grid](#per-character-and-still-a-grid)
- [The draft pull request I built](#the-draft-pull-request-i-built)
  * [With a blank line, it looks real](#with-a-blank-line-it-looks-real)
  * [Where it breaks](#where-it-breaks)
  * [Build it yourself](#build-it-yourself)
- [Justin's plan](#justins-plan)
- [What's still missing in Neovim](#whats-still-missing-in-neovim)
- [The plugins are waiting too](#the-plugins-are-waiting-too)
- [Which terminals draw it](#which-terminals-draw-it)
- [Two things I said in the video that need more detail](#two-things-i-said-in-the-video-that-need-more-detail)
- [Justin, this one's for you](#justin-this-ones-for-you)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='at1HMLUVZF4' %}

## Emacs has big headings, Neovim doesn't

Okay, so if you use Emacs in its own window, look at your org headings. They can
be bigger than the rest of your text, and Emacs users love reminding us about
it. In GUI Emacs that's just a face attribute, `:height`, and themes like Modus
let you scale each heading level (`1.5` times the base font for level 1, for
example).

In Neovim, every heading is the same size as everything else. Plugins like
render-markdown and markview give them colors, icons and backgrounds, but not a
bigger font.

But take a look at the screenshots below. That's Neovim, in the kitty terminal,
and that heading is twice as big. It's a draft pull request someone else wrote,
I built it and ran it myself, and it's not finished.

The video is only 6 minutes, so a lot didn't fit: the escape code so you can try
it in your own terminal, how I built the pull request, exactly where it breaks,
Justin's full plan, the terminal support table and all the links. That's what
this post is for.

## I asked Justin and Kovid

On my livestream with Justin Keyes (Neovim's lead maintainer) and Kovid Goyal
(kitty's creator) I asked about variable height lines in Neovim. Justin said
conceal-aware wrap "was probably higher risk than variable height lines", and:

> I don't have any plans or interest in doing variable widths. But variable
> height seems very doable.

And Kovid said kitty's protocol "should be suitable for showing size text in
Neovim. If it's not, please let me know and I will work with you."

That's not new for Justin, by the way. In February 2025, on the issue I link
below, he wrote: "Variable line-height should be quite feasible. We can start
with that. Would allow e.g. markdown headings to be shown at a different
height."

The full interview is linked in the sources.

## kitty already can

The terminal side has been ready since March 2025. That's when kitty 0.40 added
the text sizing protocol, designed by Kovid. A program sends one escape code
(OSC 66) with a scale, and that text is drawn bigger, up to seven times.

The escape code looks like this:

```text
ESC ] 66 ; metadata ; text BEL
```

The metadata is a list of `key=value` pairs separated by `:`, and there are only
six keys:

| Key     | What it does                                           | Values  |
| ------- | ------------------------------------------------------ | ------- |
| `s`     | Overall scale. The text takes `s` rows                 | 1 to 7  |
| `w`     | Width in cells (0 lets the terminal work it out)       | 0 to 7  |
| `n` `d` | A fraction of the scale, numerator over denominator    | 0 to 15 |
| `v`     | Vertical alignment for fractions (top, bottom, center) | 0, 1, 2 |
| `h`     | Horizontal alignment for fractions                     | 0, 1, 2 |

So `s=2` is twice as big, and `n=1:d=2` is half size, which is how you get
superscripts and subscripts.

### Try it in your terminal

In kitty 0.40 or newer, outside tmux (more on tmux below), paste this:

```bash
printf '\e]66;s=2;Big heading\a\n\n'
printf '\e]66;s=3;Bigger heading\a\n\n\n'
printf 'Normal text\n'
```

The extra `\n` are there on purpose. A 2× line takes two rows, and the terminal
doesn't push the next line down for you, so you leave the room yourself. Keep
that in mind, because it's exactly the problem Neovim has later.

If your terminal doesn't support it, you'll just see the text at normal size, or
nothing at all.

### Per character, and still a grid

The old terminal trick (DEC double width and double height lines) made a whole
line double. So it broke as soon as you split the window. Kovid's version works
per character: a 2× letter is one block of 2 rows by 2 columns.

On the stream, Justin asked Kovid if it's still a grid, and Kovid said yes, two
rows and two columns. That's the important part for Neovim. Neovim's screen is a
grid too, so this can work. But Neovim has to know about it.

## The draft pull request I built

There's been an open Neovim issue for this since February 2025: #32539,
"variable font sizes for 'statusline' and friends". And in June 2026 a
contributor, HussainQadri, opened draft pull request #40197, "tui: prototype
kitty text sizing support".

It's a small prototype, 23 lines in 2 files (`highlight.c` and `tui.c`). You put
a `font` string on a highlight group, and Neovim's terminal UI sends kitty's
escape code for that text:

```lua
vim.api.nvim_set_hl(0, "markdownH1", { fg = "#37f499", bold = true, font = "kitty-size:s=2" })
```

I'm not a Neovim developer, I'm an infra guy, so when somebody tells me "it
almost works" I want to see it myself. So I built it, in a throwaway folder, and
ran it in a fresh kitty 0.49.1 window without tmux. Nothing was installed.

### With a blank line, it looks real

The H1 at 2×, the H2 at ¾ size:

![Image](./../../assets/img/imgs/261208-pr40197-blank-line.avif){: width="500" }

But it only looks right because of the blank line under the heading. That blank
line is where the heading's second row lands. Neovim still thinks the heading is
one normal row.

You can also see the ¾ H2 comes out with spaced letters (`S e c o n d`). Each
character is sent as its own 2 cell block, so the smaller letters sit inside
blocks that are too wide for them.

### Where it breaks

Now put normal text right under the heading, split the window, and it breaks:

![Image](./../../assets/img/imgs/261208-pr40197-split.avif)

- **The text leaks across the split.** The heading on the right is twice as wide
  as Neovim thinks. So "This lin" from the next line squeezes in after "it", and
  the rest of that line ("e sits directly under the heading…") ends up in the
  **left** split, on top of its text.
- **The cursor is in the wrong place.** Neovim says my cursor is on column 13
  (`1,13` at the bottom), the `t` of "with". On screen it's on the `i` of
  "Heading", because cell 13 is only the 7th big letter.
- **"Last line." sits next to the H2**, in the heading's second row.

Neovim still thinks that heading is one normal row, one cell per letter. The
terminal draws something else. That's the whole problem.

### Build it yourself

If you want to see it on your own machine, you need kitty 0.40 or newer, and the
tools to build Neovim (`brew install ninja cmake gettext curl` on macOS).

```bash
git clone --branch prototype-kitty-text-sizing --depth 1 \
  https://github.com/HussainQadri/neovim.git nvim-pr40197
cd nvim-pr40197
make CMAKE_BUILD_TYPE=RelWithDebInfo
```

That builds `build/bin/nvim` without touching the Neovim you have installed.
Then create an `init.lua` next to it:

```lua
vim.o.termguicolors = true
vim.o.laststatus = 2
vim.cmd("syntax on")

local function sizes()
  vim.api.nvim_set_hl(0, "markdownH1", { fg = "#37f499", bold = true, font = "kitty-size:s=2" })
  vim.api.nvim_set_hl(0, "markdownH1Delimiter", { fg = "#37f499", bold = true, font = "kitty-size:s=2" })
  vim.api.nvim_set_hl(0, "markdownH2", { fg = "#04d1f9", bold = true, font = "kitty-size:n=3:d=4:s=2" })
  vim.api.nvim_set_hl(0, "markdownH2Delimiter", { fg = "#04d1f9", bold = true, font = "kitty-size:n=3:d=4:s=2" })
  vim.api.nvim_set_hl(0, "@markup.heading.1.markdown", { link = "markdownH1" })
  vim.api.nvim_set_hl(0, "@markup.heading.2.markdown", { link = "markdownH2" })
end

sizes()
vim.api.nvim_create_autocmd("ColorScheme", { callback = sizes })
```

And open any markdown file with it:

```bash
./build/bin/nvim --clean -u init.lua test.md
```

To see it break, use a heading with text right under it, and open it in a
vertical split:

```bash
./build/bin/nvim --clean -u init.lua -c 'vsplit test.md' -c 'wincmd l' -c 'call cursor(1,13)' test2.md
```

The build is about 228 MB, so delete the folder when you're done.

<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
 
<!-- tip=green, info=blue, warning=yellow, danger=red -->
 
> This is a draft prototype, not something to use for your daily notes. And please don't go to the pull request to ask when it's going to be merged, read the next part first.
{: .prompt-warning }
 
<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

## Justin's plan

Justin actually wrote down how he wants it done, right on that pull request
(July 11 and 12, 2026). First he said "i have no time to guide this", so whoever
picks it up needs to work from what he wrote:

1. **A new highlight attribute.** The `font = "kitty-size:..."` string is "a bit
   weird". Instead, something like `fontsize`, next to the other attributes in
   `:help highlight-gui`:

   ```lua
   vim.api.nvim_set_hl(0, "StatusLineSmall", { fontsize = "..." })
   ```

   So a markdown plugin can just make heading one bigger.

2. **Not only the statusline.** "it should work in buffers too."
3. **Every line takes whole rows.** In his words: "every logical line must be a
   multiple of the standard grid-line height. thus: a `0.5pt` font still
   requires a normal line-height, but the UI can show a smaller font on that
   line. a `1.5pt` font occupies 2 lines. the UI decides the vertical
   placement".
4. **Through the UI protocol, no shortcuts.** The terminal UI "should not take
   shortcuts, it should simply handle UI events like any other UI/GUI". If
   highlight attributes aren't enough, the UI protocol (`:help ui-events`) gets
   extended, and "that's a requirement for this PR, not a 'followup'". That's
   what lets GUIs like Neovide use it too, not only kitty.

## What's still missing in Neovim

This part is my own reading of Neovim's code and Justin's comments. I'm not a
Neovim developer, so take it as that.

- **Rows are counted everywhere.** Today a buffer line takes as many screen rows
  as its wrapping needs, plus virtual lines and diff filler. Nothing looks at
  how tall the text is. Scrolling, `j` and `k`, the cursor, mouse clicks, folds,
  `scrolloff` and `smoothscroll` all count rows. A heading that takes two rows
  touches all of that.
- **The UI protocol is one row per cell.** Each cell Neovim sends to a UI is one
  row tall, nothing spans rows. Something has to tell the UI "these cells are
  scaled".
- **Detect support, fall back everywhere else.** kitty's spec has a way to check
  if the terminal supports it (send the code and compare cursor positions). If
  it doesn't, Neovim has to draw normal text and not reserve the extra rows, or
  you'd get blank lines under every heading.
- **A 2× heading is also 2× wide.** So a 100 column window wraps a 2× heading at
  50 letters, and Neovim has to count that too.

But there's good news. Neovim just shipped conceal-aware wrap (PR #42370, merged
October 31, 2026). That taught the cursor, the mouse, `screenpos()` and the row
counting code that one buffer line can lay out differently than its raw text. It
took about 3 and a half months and around 3,700 lines including tests. And
Justin thinks variable height is less risky than that.

## The plugins are waiting too

- **render-markdown.nvim**: in 2024 the maintainer said heading sizes were
  "literally impossible in a terminal". In 2025: "I will definitely pick this up
  if support for this is added in neovim core", through something like highlight
  groups, not by printing escape codes directly.
- **markview.nvim**: the maintainer tried it ("it reserves the space but doesn't
  show the text"), and in February 2026 closed the request until Neovim supports
  it: "I will reopen it after the issue on Neovim's side gets resolved."

So once Neovim has it, I expect the markdown plugins to follow fast.

## Which terminals draw it

As of December 2026:

| Terminal    | Text sizing                                             |
| ----------- | ------------------------------------------------------- |
| kitty       | Yes, since 0.40 (March 2025)                            |
| Ghostty     | No, issue #10333 open, the parser is merged, no drawing |
| WezTerm     | No, issues open                                         |
| foot        | Only the width part, "the scaling part is out of scope" |
| Alacritty   | Said no                                                 |
| GNOME (VTE) | Said no, "vte will never implement this protocol"       |
| tmux        | No, PR #5691 closed in October 2026                     |
| zellij      | Pull request open, not released                         |

The Alacritty answer is clear about why: "Anything that tries to get away from a
grid of characters should be using a GUI instead."

tmux is the one I care about. Its maintainer closed the pull request and said:
"I think this is premature, let's see what happens with ghostty and vim and
others in the next year or so." So if you still use tmux, you won't see it
there, and that's another reason I dropped tmux for kitty sessions.

In my opinion, an editor like Neovim adopting it could be the push they're
waiting for. He literally named vim.

## Two things I said in the video that need more detail

- **"Emacs users, enjoy it while it lasts"**: big org headings are a GUI Emacs
  thing. I didn't find anything showing terminal Emacs can do it, and an Emacs
  reply on bug#79517 called kitty's protocol "an incomplete solution, as far as
  Emacs is concerned". So in the terminal, Neovim could get there first. And
  Kovid, on a kitty issue about Emacs: "Just makes me happy I chose vim thirty
  plus years ago."
- **"No variable widths"**: Justin said he has no interest in variable widths.
  But with kitty's protocol a 2× letter is also 2 columns wide. I think he means
  no proportional fonts (letters of different widths), not "no 2× columns", but
  I'm going to ask him.

## Justin, this one's for you

Kovid said that if his protocol isn't enough for Neovim, he'll work with them on
it. So Justin, this one's for you. I'm asking you about it live on the Neovim
0.13 stream, Sunday December 13, 2026:

- [Neovim 0.13 livestream](https://www.youtube.com/watch?v=fzmGTJTD2rI){:target="\_blank"}

If you know C and want to help, start with the issue and Justin's plan (links
below). Please don't spam the issue, a thumbs up is enough.

And Emacs users, enjoy it while it lasts.

## Sources

**Neovim**

- [Neovim issue #32539, variable font sizes](https://github.com/neovim/neovim/issues/32539){:target="\_blank"}
- [Justin on variable line height (Feb 2025)](https://github.com/neovim/neovim/issues/32539#issuecomment-2672772145){:target="\_blank"}
- [Draft PR #40197, kitty text sizing prototype](https://github.com/neovim/neovim/pull/40197){:target="\_blank"}
- [Justin's plan on the PR](https://github.com/neovim/neovim/pull/40197#issuecomment-4946882071){:target="\_blank"}
- [Conceal-aware wrap, PR #42370, merged Oct 31 2026](https://github.com/neovim/neovim/pull/42370){:target="\_blank"}

**kitty**

- [kitty text sizing protocol](https://sw.kovidgoyal.net/kitty/text-sizing-protocol/){:target="\_blank"}
- [kitty changelog (0.40.0, March 2025)](https://sw.kovidgoyal.net/kitty/changelog/){:target="\_blank"}

**Plugins**

- [render-markdown.nvim, heading sizes](https://github.com/MeanderingProgrammer/render-markdown.nvim/issues/63){:target="\_blank"}
- [markview.nvim, kitty text sizing](https://github.com/OXY2DEV/markview.nvim/issues/329){:target="\_blank"}

**Other terminals**

- [Ghostty, text sizing issue](https://github.com/ghostty-org/ghostty/issues/10333){:target="\_blank"}
- [WezTerm, OSC 66 issue](https://github.com/wezterm/wezterm/issues/7814){:target="\_blank"}
- [Alacritty, declined](https://github.com/alacritty/alacritty/issues/8910){:target="\_blank"}
- [GNOME VTE, rejected](https://gitlab.gnome.org/GNOME/vte/-/issues/2863){:target="\_blank"}
- [tmux PR #5691, closed](https://github.com/tmux/tmux/pull/5691){:target="\_blank"}

**Emacs**

- [Emacs face attributes (`:height`)](https://www.gnu.org/software/emacs/manual/html_node/elisp/Face-Attributes.html){:target="\_blank"}
- [Emacs bug#79517](https://debbugs.gnu.org/cgi/bugreport.cgi?bug=79517){:target="\_blank"}

**My interview with Justin and Kovid**

- [Full interview](https://youtu.be/OWtcgTTgSI8){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
