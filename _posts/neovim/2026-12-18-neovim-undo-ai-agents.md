---
title: "Why Neovim Can't Tell My Edits From AI Agents'"
description: >-
  AI agents write into the daily note I have open in Neovim while I type, and
  Neovim has one undo history per buffer, so u took back their work instead of
  mine. This is the selective undo I added to my config, the bug that crashed
  Neovim live on stream, the fix, how you can try it, and two small ideas for
  Neovim core.
image:
  path: ./../../assets/img/imgs/261218-thux-neovim-undo-ai-agents.avif
date: '2026-12-18 18:30:07 +0000'
categories:
  - neovim
tags:
  - neovim
  - vim
  - undo
  - ai-agents
  - lua
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [A question from chat](#a-question-from-chat)
  * [One undo history per buffer](#one-undo-history-per-buffer)
- [Selective undo](#selective-undo)
- [A good bug](#a-good-bug)
  * [Why it crashed](#why-it-crashed)
  * [The fix](#the-fix)
- [The real test](#the-real-test)
- [An idea for Neovim](#an-idea-for-neovim)
  * [1. Let an edit say where it came from](#1-let-an-edit-say-where-it-came-from)
  * [2. Let a plugin read an old version without moving the buffer](#2-let-a-plugin-read-an-old-version-without-moving-the-buffer)
  * [Other editors already do this](#other-editors-already-do-this)
- [How it works](#how-it-works)
  * [Every agent edit is its own undo step](#every-agent-edit-is-its-own-undo-step)
  * [u skips the agent steps](#u-skips-the-agent-steps)
  * [The reverse of my change, as a new edit](#the-reverse-of-my-change-as-a-new-edit)
  * [The marks survive a restart](#the-marks-survive-a-restart)
- [Try it yourself](#try-it-yourself)
- [Two things I said in the video that need more detail](#two-things-i-said-in-the-video-that-need-more-detail)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='M1IZe3I4fNU' %}

## A question from chat

This video is cut from my livestream on December 16, 2026. I was working on my
daily note with AI agents, and nxstynate5505 asked in chat:

> I'm still trying to understand what you have going on. AI is ported into
> Neovim. It comes back and reports to you under the designated markdown
> heading?

It's not ported into Neovim. I write a request under an H2 heading in my daily
note, that request goes to Claude Code through the CLI, and the agent writes its
answer back into that same note, in the Neovim buffer I have open, through a
socket. The note is never edited on disk behind my back, so I can keep typing in
it while the agents work. Earlier that day I had up to four agents writing into
that one file at the same time, and me as well.

The video is about 8 minutes, so a lot didn't fit: how the code actually works,
the exact reason it crashed, how you can try it in your own Neovim, the two
ideas for Neovim core in more detail, and all the links. That's what this post
is for.

### One undo history per buffer

The problem is that if I hit `u`, I want to undo my changes. I don't want to
undo Claude's changes, because why would I undo someone else's changes? But
Neovim has one undo history per buffer, in order of time, and a step doesn't
know who made it. So if an agent wrote into the note after my last change, `u`
takes back the agent's text first.

And if I need an agent to undo something, I can just ask that agent to fix its
own text. I don't need `u` for that.

It was even worse before my first fix, on December 10. Neovim only closes an
undo step when I start my next command, and the agents write while I'm idle. So
a whole agent run (and sometimes my last change too) ended up as one undo step.
A single `u` took all of it back, auto-save wrote that to disk, and an agent
that was still working found its text gone.

## Selective undo

The idea is called selective undo (also called local undo): `u` takes back only
your own changes and leaves everyone else's edits where they are. In the video
you can see the recommendation in my note, and that's what I built. It's a
config module, not a plugin, `agent_undo.lua` in my neobean config.

- Each agent edit is its own undo step, marked as the agent's.
- When I press `u`, it skips the agent steps, finds my latest change, works out
  the text just before and just after my step, and applies the reverse of my
  change as a new edit on top. The agents' text stays.
- If my change and an agent edit touched the same lines, `u` refuses and tells
  me, instead of guessing.
- Nothing leaves the undo history. `:undo N`, `g-` and `:Undotree` still reach
  every state of the file.

To test it, I asked an agent to add each letter of the alphabet under an H2
heading, one bullet every 5 seconds, from A to Z. While it was writing, I typed
a line of my own and pressed `u`.

## A good bug

And Neovim died. I hit `u`, then I hit `u` again, and the daily note quit, right
there on stream. Okay, this is a good bug.

### Why it crashed

The first version needed the text before and after my change, so it jumped
around the undo history with `:undo N` in the note itself, and then came back.
But every one of those jumps rebuilt the folds, and my folds come from
treesitter. So treesitter's markdown parser had to parse a half-undone buffer on
every jump, and on the second `u` the parser crashed Neovim. The crash report
says SIGSEGV in tree-sitter-markdown's scanner.

So the selective undo idea was fine. The problem was moving the real buffer
around just to read old text.

### The fix

Now `u` never moves the note. It copies the undo history to a temporary file
with `:wundo`, opens a hidden scratch buffer with no filetype and no folds,
loads that history into it with `:rundo`, and does the time traveling there. The
note itself only gets the final edit, one change per `u`.

I tested it with my full config, treesitter folds on: 8 rounds of my edits and
agent edits, `u u` after each one. No crash, all my lines taken back, and the 16
agent lines kept.

## The real test

Then the test I actually care about. Two agents writing into the same note at
the same time: one typing numbers (1, 2, 3...), the other one letters, from A to
H. Normally you don't want to mess up what your agents are doing, right? You
just let them cook.

While they were writing, I typed my own lines, went to the very bottom and hit
`u`. My lines went away. The letters agent was on L and kept going, the numbers
agent was on 12 and kept going to 13, 14. The `u` keys I sent didn't affect what
the agents were doing, and that's the way it's supposed to work.

If an agent needs to fix something in its own heading, I go to that agent's
session and ask it, and it fixes it in that conversation. I shouldn't be able to
mess those things up from my keyboard.

We're not living in the age anymore in which just one person edits a file.
Multiple people edit a file now, and by multiple people I mean you and your
agent, or your agents.

## An idea for Neovim

In the stream I said this undo idea is something I'll probably talk to Justin
(Neovim's lead maintainer) about. So the video ends with an idea for Neovim
core. It's a brainstorm, not a demand, and whether it's useful or silly is up to
the Neovim core team. It's one idea that may or may not make sense.

The ask isn't "make Neovim agentic". It's 2 small building blocks. Both are
additive, nothing that works today would change. Selective undo stays a plugin,
core just stops hiding who made each change.

### 1. Let an edit say where it came from

Today an undo step in `undotree()` is only a number and a time:

```text
step 41 · 12:03:51
step 42 · 12:03:52
```

The idea is that an edit can carry a source label, and `undotree()` shows it:

```text
step 40 · typed
step 41 · LSP format
step 42 · plugin: foo
```

Right now my config has to keep its own list of which steps are the agents', in
a separate file, and check it against the undo history every time the file opens
(more on that below). With a label in core, any plugin could read it.

### 2. Let a plugin read an old version without moving the buffer

Something like "what did the text look like before step 42?", answered without
`:undo 42` on the open note. That jump is exactly what crashed my first version.
My workaround (`:wundo`, a scratch buffer, `:rundo`) works, but it's a lot of
moving parts for "give me the old text".

And it helps any second editor too, not only AI agents: LSP fixes, formatters,
shared-editing plugins, and other apps driving Neovim.

There's already an open Neovim issue that's related, issue #30463, asking for
undo by region (some variant of `u` that applies only to a visual selection). It
was opened in September 2024 and is still open.

### Other editors already do this

The idea isn't new. Atul Prakash and Michael Knister wrote "A framework for
undoing actions in collaborative systems" in 1994.

Zed explains it on their blog about CRDTs: "When you undo, you expect to undo
text that you yourself typed. Each participant needs their own undo stack." And
also: "In practice, we currently only allow users to undo their own operations,
but we may eventually introduce the ability to undo operations of
collaborators."

In Google Docs, JR Raphael writes in Computerworld that the Undo command "works
only if you're the one who made the edit in question and if you just did it."

## How it works

The whole thing is `agent_undo.lua`, about 390 lines. I'm not a programmer, I'm
an infra guy, and all of it was written by Claude Code, like the rest of my AI
agents setup. These are the parts that matter.

### Every agent edit is its own undo step

Whatever code writes the agent's text into the buffer calls `wrap()`. Setting
`'undolevels'` to its own value breaks the undo sequence (`:help undo-break`),
so the agent's edit can't merge with my last change:

```lua
local function break_undo(buf)
  api.nvim_buf_call(buf, function()
    vim.bo.undolevels = vim.bo.undolevels
  end)
end
```

`wrap()` breaks the undo sequence before and after the agent's edit, and if the
edit made a new step, it marks that step as the agent's (`kind = "claude"` plus
the step's time).

### u skips the agent steps

`u` and `<C-r>` are mapped only in buffers that have agent steps. Everywhere
else they're the normal `u` and `<C-r>`. In a buffer with agent steps, `u` walks
back from the current step through `undotree()`, skips the agent steps, skips my
own changes that were already taken back, and stops at my latest change that's
still in the text. `<C-r>` does the same with my latest undo.

### The reverse of my change, as a new edit

With the text before and after my step (read from the scratch buffer, see "The
fix" above), it diffs them with `vim.diff()`, then diffs "after my step" against
the text as it is now, to know how far the agents' edits moved my lines. If one
of my lines changed since, that's a conflict and it stops:

```text
Can't take back that change: Claude edited the same lines after it.
Use :Undotree or g- if you need the old text
```

Otherwise it applies the reverse as one new change and tells me how many agent
edits it kept, like `Undid your change at line 4 (kept 1 Claude edit after it)`.

### The marks survive a restart

Neovim doesn't store who made a step, so the marks go in their own file,
`agent_undo.json` in `stdpath("state")`, by file and step, with each step's
time. When a file is read, a mark is used only if the undofile still has that
step with that time. Files that are gone, or not touched in 30 days, are
dropped. So `u` keeps skipping the agents' edits after I restart Neovim.

## Try it yourself

You need Neovim 0.13 (what I use). This runs in a throwaway folder with
`--clean`, so your config isn't touched:

```bash
mkdir -p /tmp/agent-undo/lua && cd /tmp/agent-undo
curl -so lua/agent_undo.lua https://raw.githubusercontent.com/linkarzu/dotfiles-latest/main/neovim/neobean/lua/config/modules/agent_undo.lua
printf '# Note\n\n' > note.md
nvim --clean --cmd 'set rtp^=.' -c 'lua require("agent_undo").setup()' note.md
```

There's no agent here, so fake one. This function adds a line at the bottom of
the buffer as an agent edit:

```vim
:lua A = function(t) require("agent_undo").wrap(0, function() vim.api.nvim_buf_set_lines(0, -1, -1, false, { t }) end) end
```

Now:

1. `:lua A("- agent line 1")`
2. Type a line of your own (`o- my line`, then `Esc`)
3. `:lua A("- agent line 2")`
4. Press `u`. Your line goes away, both agent lines stay.
5. Press `<C-r>`. Your line comes back.

To use it in your own config, put the file in your `lua/` folder, call
`require("agent_undo").setup()` once, and wrap whatever writes your agent's text
into the buffer:

```lua
require("agent_undo").wrap(buf, function()
  vim.api.nvim_buf_set_lines(buf, row, row, false, lines)
end)
```

The messages say "Claude" because that's what I use, change them if you want.

The rest of my setup for working with AI agents in Neovim (the module that runs
the agents from H2 headings, the MCP server they use to edit the note, a prompt
you can give your own agent to port it) is in the README of my dotfiles, linked
below. It was written for my macOS setup, so use it as a starting point and let
your own agent adapt it.

<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
 
<!-- tip=green, info=blue, warning=yellow, danger=red -->
 
> The marks file is written to `stdpath("state")`, so even with `--clean` it lands in `~/.local/state/nvim/agent_undo.json` (unless you set `NVIM_APPNAME` or `XDG_STATE_HOME`). Delete it when you're done testing.
{: .prompt-warning }
 
<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

## Two things I said in the video that need more detail

- **"I have to type u twice if I remember correctly"**: that was the version
  before the selective one. `u` stopped before an agent's edit and told me whose
  it was, and a second `u` within 10 seconds undid it. So my own older changes
  were stuck behind the agents' edits. I replaced it with the selective version
  during that same stream.
- **"My computer exploded"**: the computer was fine. Neovim crashed, the daily
  note quit, and the crash report pointed at tree-sitter-markdown's scanner, for
  the reason in "Why it crashed" above.

## Sources

**Neovim**

- [Neovim issue #30463, undo region](https://github.com/neovim/neovim/issues/30463){:target="\_blank"}

**Selective undo in other places**

- [Prakash and Knister, A framework for undoing actions in collaborative systems (1994)](https://doi.org/10.1145/198425.198427){:target="\_blank"}
- [Zed, How CRDTs make multiplayer text editing part of Zed's DNA](https://zed.dev/blog/crdts){:target="\_blank"}
- [JR Raphael, fast fixes for common Google Docs problems (Computerworld)](https://www.computerworld.com/article/1613696/6-fast-fixes-for-common-google-docs-problems.html){:target="\_blank"}

**My code**

- [agent_undo.lua](https://github.com/linkarzu/dotfiles-latest/blob/main/neovim/neobean/lua/config/modules/agent_undo.lua){:target="\_blank"}
- [My Neovim setup for working with AI agents (Claude Code)](https://github.com/linkarzu/dotfiles-latest#my-neovim-setup-for-working-with-ai-agents-claude-code){:target="\_blank"}

**The livestream**

- [Full livestream, December 16, 2026](https://youtube.com/live/J7SDXbwfGlo){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
