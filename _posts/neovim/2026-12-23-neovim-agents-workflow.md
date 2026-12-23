---
title: "How I Run All My AI Agents From One Neovim Note"
description: >-
  I run all of my AI agents from my daily note in Neovim. Every task gets its
  own heading, every heading is its own conversation with Claude Code, and the
  files change in the repo I pick. These are the four real tasks from the video,
  the prompts, the code that came out of them, all the keymaps, and how you can
  build your own.
image:
  path: ./../../assets/img/imgs/261223-thux-neovim-agents-workflow.avif
date: '2026-12-23 21:45:32 +0000'
categories:
  - neovim
tags:
  - neovim
  - ai-agents
  - claude-code
  - markdown
  - workflow
  - dotfiles
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [How it works](#how-it-works)
  * [The note is only the control center](#the-note-is-only-the-control-center)
  * [Several repos at once](#several-repos-at-once)
  * [It runs on my Claude subscription](#it-runs-on-my-claude-subscription)
- [A new keymap](#a-new-keymap)
  * [The question box](#the-question-box)
  * [Quit Neovim while an agent is working](#quit-neovim-while-an-agent-is-working)
  * [The code of the keymap](#the-code-of-the-keymap)
- [Fixing my blog](#fixing-my-blog)
  * [Why the images were cropped](#why-the-images-were-cropped)
  * [The CSS](#the-css)
- [More agents at once](#more-agents-at-once)
  * [Why aq missed the questions from yesterday](#why-aq-missed-the-questions-from-yesterday)
  * [Which heading is the old one](#which-heading-is-the-old-one)
- [Handing off a task](#handing-off-a-task)
- [Is it worth it?](#is-it-worth-it)
- [All the keymaps](#all-the-keymaps)
- [What happens when I send a request](#what-happens-when-i-send-a-request)
- [Build your own](#build-your-own)
- [Things I said in the video that need more detail](#things-i-said-in-the-video-that-need-more-detail)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='SyQSSolVeA0' %}

## How it works

The video is about 19 minutes and most of it is me working on four real tasks.
This post holds what didn't fit: the exact cause of each problem, the code that
came out, all the keymaps, and how you can build your own.

My daily note is a normal markdown file, with a new one for each day, and it's
open in Neovim. Each task gets an H2 heading, and each heading is a separate
conversation with an AI agent, which in my setup is Claude Code. An agent can
open files, change them and run commands on the computer.

### The note is only the control center

A lot of people think that the AI is only writing in my notes. The note is only
the control center, the place where I give orders and read the answers. The real
work happens in another folder, the one that I pick.

The first time I send a request from a heading, Neovim asks me where it should
work:

![Image](./../../assets/img/imgs/261223-agents-workflow-folder.avif)

From then on, that heading's agent works from that folder, and the code changes
are made there. In the note, the agent only writes text, like its answers.

### Several repos at once

Two headings can work in two different repos at the same time. Under each
heading I can see the name of its folder, the size of the conversation in
tokens, the model, and a status: working, question waiting, pending or done.

The note stays free the whole time, so I can write the next request while the
agents work.

### It runs on my Claude subscription

Neovim runs the Claude Code CLI with `claude -p`, so it uses my existing Claude
subscription and I don't have to pay for API usage. It still counts toward the
limits of the plan. Anthropic's help page says that when you sign in with a
Claude plan, "the Claude Agent SDK and `claude -p` still draw from your
subscription limits."

## A new keymap

I wanted a keymap that copies the heading I'm on as a wikilink, so I can paste
it in another note. I pressed `<leader>an` for a new idea and dictated this:

> I want a new Neovim keymap that allows me to copy the heading that I'm on
> somewhere else. So if I run the keymap, it's going to copy the wikilink, that
> is what I use the most, I think, to my clipboard and I can paste it. I want to
> use a keymap that starts with A for my Claude workflow.

Then `<leader>aa` to send it, and I picked my `dotfiles-latest` repo.

### The question box

When an agent needs a decision, a box shows up in Neovim:

![Image](./../../assets/img/imgs/261223-agents-workflow-question.avif)

At the top it shows the name of the heading and what I asked. When you're
working with four or five agents, it's pretty difficult to know which one is
which, so this helps me a lot.

- `j` and `k` move through the options, and `Ctrl-s` picks one
- `R` lets me type my own answer
- `q` leaves the question for later, and `<leader>aq` brings it back
- `V` shows the changes it already made, as a diff

The boxes don't interrupt me while I'm typing. They wait until I'm back in
normal mode, and then 10 more seconds. If I don't want to wait, I press
`<leader>aq`.

### Quit Neovim while an agent is working

The blog agent was still working, and I quit Neovim on purpose. When I opened it
again, its heading said pending:

![Image](./../../assets/img/imgs/261223-agents-workflow-pending.avif)

Quitting Neovim does stop the agent, but the conversation isn't lost. The ID of
the Claude Code session is saved in the note, in a hidden line under the
heading. So I pressed `K` on that heading, then `C` to continue, and it went on
from there.

### The code of the keymap

`<leader>ay` now copies `[[note#Heading]]` to the system clipboard. On a heading
or its closed fold it copies that heading, and from the text below it takes the
nearest heading above. I paste the link anywhere and `gd` takes me to it.

This is a shorter version you can paste in your own config:

```lua
vim.keymap.set("n", "<leader>ay", function()
  local row = vim.api.nvim_win_get_cursor(0)[1]
  local closed = vim.fn.foldclosed(row)
  if closed ~= -1 then
    row = closed
  end
  -- from the top, to skip "# comment" lines inside code blocks
  local title, in_code = nil, false
  for _, line in ipairs(vim.api.nvim_buf_get_lines(0, 0, row, false)) do
    if line:match("^%s*```") then
      in_code = not in_code
    elseif not in_code then
      title = line:match("^#+%s+(.-)%s*$") or title
    end
  end
  if not title then
    vim.notify("No heading above the cursor", vim.log.levels.WARN)
    return
  end
  local link = "[[" .. vim.fn.expand("%:t:r") .. "#" .. title .. "]]"
  vim.fn.setreg("+", link)
  vim.notify("Copied " .. link)
end, { desc = "Copy this heading's wikilink" })
```

The one I use is `copy_heading` in `wikilink.lua`, linked in the sources.

## Fixing my blog

The second task was on this blog. The main page showed the images cropped in a
weird way, but inside the article they were good:

![Image](./../../assets/img/imgs/261223-agents-workflow-cropped.avif){: width="500" }

I pasted two screenshots under the request, one of the main page and one of the
article, and told it to find out what was going on without committing anything.

### Why the images were cropped

The Chirpy theme makes each image as tall as the text beside it. A title on two
lines makes a taller card, so the sides of the 16:9 thumbnail get cut off. The
article page doesn't have text beside the image, so it looks good there.

It gave me two options, a wider image or an image of the same size. I went with
the wider one, but I used `R` to tell it that I wanted to test it first in my
local Chirpy site before we push it to the main one.

### The CSS

This is the whole fix, at the end of `assets/css/custom.css`:

```css
#post-list .card .preview-img {
  aspect-ratio: 16 / 9;
}

@media (min-width: 768px) {
  #post-list .post-preview > .col-md-5 {
    width: 49%;
  }

  #post-list .post-preview > .col-md-7 {
    width: 51%;
  }
}
```

The image went from 42% to 49% of the card, so the text has a bit less room, but
now the whole thumbnail shows:

![Image](./../../assets/img/imgs/261223-agents-workflow-fixed.avif)

I didn't see the change at first because of the browser cache. I asked the agent
how to do a hard refresh, and `Cmd+Shift+R` conflicts with one of my keymaps, so
I held shift and clicked the reload button.

## More agents at once

While the blog agent was working, I sent two more requests, both to my dotfiles.
Those two worked in the same repo.

I don't use worktrees for this. The agents can read and investigate at the same
time, but only one of them writes in a repo at a time. The first one that
changes a file takes a lock, and the other one waits until it's done. Before it
writes, it's told what the first one committed, so it reads those files again.
I'll talk about worktrees in another video.

### Why aq missed the questions from yesterday

`<leader>aq` shows the questions that are waiting for me, but a question from
yesterday's note wasn't in the menu. The question was never lost, it was saved
in a file. The problem is that after restarting Neovim, a saved question only
came back when its own note was opened. So with just today's note open,
yesterday's question wasn't there.

Now `<leader>aq` finds the notes that have a question waiting and loads them in
the background, and I stay in the note I'm in.

### Which heading is the old one

When I hand off a task, I end up with two headings that have almost the same
title, and I found it difficult to know which one I should be working on. My
idea was to add an emoji to each one, but I wasn't sure if that would break the
links between my notes.

The agent tested it with markdown-oxide, the language server I use for the
links. A heading with an emoji works, as long as the link has the emoji too. But
if you add an emoji to a heading that already has links, those links break.

So Neovim draws a label on the heading instead. The label isn't text in the
file, so no link changes.

## Handing off a task

I usually do a handoff when the context is getting too big, like around 300,000
tokens. `<leader>aH` creates a new heading with the same title and `(part 2)` at
the end, and links both ways: the old heading says where it continues, and the
new request has a link to the old heading.

The new heading is a new conversation, so it starts with a clean context. The
new agent reads the old section, and it can search the old conversation if it
needs something that isn't there.

This is what the labels looked like in the video:

![Image](./../../assets/img/imgs/261223-agents-workflow-handoff.avif)

I wasn't happy with the color of the old one, because it looked like the gray
line below it. After recording I went back to that heading and asked for a
different color and less text. Now they only say `OLD`, in orange, and `NEW`, in
cyan.

## Is it worth it?

I've been doing it for the past month or so, and I love it. I'm not going to go
back to the Claude app or any of the other applications, because I love doing
everything inside Neovim. I can edit text really fast, and I can customize
whatever I want.

I don't work with remote hosts, so I haven't figured that out yet. It's not a
priority for me. Once it becomes a priority, I'll figure it out and share it.

And this is not a plugin. Is it going to become one in the future? I don't know,
maybe, we'll see.

## All the keymaps

This is the menu that shows up when I press `<leader>a`. My leader key is space:

![Image](./../../assets/img/imgs/261223-agents-workflow-menu.avif)

| Keymap       | What it does                                                 |
| ------------ | ------------------------------------------------------------ |
| `<leader>an` | New idea, a heading with a request ready to type             |
| `<leader>aN` | New idea that links the one I'm in, as context               |
| `<leader>aa` | Sends the requests of this heading                           |
| `<leader>aq` | Shows the question that's waiting, or the last answer        |
| `<leader>ar` | Replies with a new request line below                        |
| `<leader>aH` | Hands off this idea to a new heading, linked both ways       |
| `<leader>ay` | Copies the heading as a wikilink                             |
| `<leader>ap` | Lists what's pending, from every day                         |
| `<leader>ah` | Lists all the ideas, latest first                            |
| `<leader>ag` | Diff of what the last run changed                            |
| `<leader>aG` | Diffs of all the runs of this idea, to pick one              |
| `<leader>ad` | What changed in the note since the last run                  |
| `<leader>al` | The entire conversation in a sidebar                         |
| `<leader>af` | This idea in a floating window                               |
| `<leader>as` | Stops this idea                                              |
| `<leader>ai` | Stops this idea and sends the new lines now                  |
| `<leader>aA` | Archives every idea that's done                              |
| `<leader>au` | Archives this idea, or brings it back                        |

`K` on a heading shows its last answer and what it's waiting on. From there:

- `R` replies
- `C` continues
- `D` marks it as done
- `N` starts a new idea that links to it
- `H` hands it off

## What happens when I send a request

This is what the note looks like. A request is a line that starts with
`@claude:`, or `@cl;` because it's shorter:

```md
## New idea

- @cl; My aq keymap only works within this same file. Check and let me know
  what's going on.
```

After I send it, there's a hidden line under the heading that has the
conversation and the folder, and Claude gives the heading a real name:

```md
## Claude ideas aq keymap misses pending questions from other daily notes

<!-- claude session=0e8d60f2-... cwd=~/github/dotfiles-latest started=2026-12-23 -->
```

1. Neovim runs `claude -p` in the background, from the folder in `cwd`. The
   first time it creates the session with that ID, and after that it uses
   `--resume`, so every reply continues the same conversation.
2. Claude can't touch the note on disk. It gets an MCP server with a few tools:
   read the note, edit its own section, and ask me a question. Those go through
   a socket to the Neovim I have open, so I can keep typing in the note while it
   writes.
3. Permissions show up as a box in Neovim too, like the questions.
4. When it finishes, my request moves to a `### Claude log` at the end of the
   section, with the time and one line with the result. So weeks later I can
   still see what I asked.

## Build your own

It's written for my setup (macOS, kitty, SketchyBar, my notes folder and my
keymaps), so it won't work perfectly in yours. I'm not a programmer, all of it
was written by Claude Code. So my advice is, give this to your own agent and let
it adapt it. This prompt is also in the README of my dotfiles:

```text
Clone https://github.com/linkarzu/dotfiles-latest and read the "My Neovim setup
for working with AI agents" section of its README. Start with the comments at
the top of neovim/neobean/lua/config/modules/claude_ideas.lua and
claude/claude-ideas-mcp.py. Then port the core of it into my own Neovim config:
change the hardcoded paths (~/github/notes, ~/github/dotfiles-latest), the
keymaps and anything macOS, kitty or SketchyBar specific to fit my setup. Ask me
before adding any of the optional extras.
```

You need the Claude Code CLI, `python3`, and Neovim 0.13, which is what I use.

<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
 
<!-- tip=green, info=blue, warning=yellow, danger=red -->
 
> The keymaps only load if the file `~/github/dotfiles-private/neovim/claude-ideas-on` exists, because I'm still testing this. Remove that check from `keymaps.lua` in your config, or nothing will show up when you press `<leader>a`.
{: .prompt-warning }
 
<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

If you still have questions, I have two longer videos about this workflow. And
if you want to see all of it, I go over it in my livestreams while I'm using it
for real work. I transmit them publicly, and after that they become members
only. They're all in the sources.

## Things I said in the video that need more detail

- **"Let's follow two real tasks"**: I ended up doing four, the keymap, the
  blog, the questions from other days, and the handoff labels.
- **"I don't have to pay for API usage"**: that's right, but it's not unlimited
  either. It uses the same limits as the rest of your Claude plan.
- **"Even if they're working, it doesn't matter, I can restart it"**: the agent
  does stop when I quit Neovim, and I have to continue it with `K` and `C`. I
  quit while the blog agent was publishing the fix. The push had already gone
  through, and the only thing missing was its last check.

## Sources

**My code**

- [My Neovim setup for working with AI agents (Claude Code)](https://github.com/linkarzu/dotfiles-latest#my-neovim-setup-for-working-with-ai-agents-claude-code){:target="\_blank"}
- [claude_ideas.lua](https://github.com/linkarzu/dotfiles-latest/blob/main/neovim/neobean/lua/config/modules/claude_ideas.lua){:target="\_blank"}
- [claude-ideas-mcp.py](https://github.com/linkarzu/dotfiles-latest/blob/main/claude/claude-ideas-mcp.py){:target="\_blank"}
- [claude-ideas-write-lock.py](https://github.com/linkarzu/dotfiles-latest/blob/main/claude/claude-ideas-write-lock.py){:target="\_blank"}
- [wikilink.lua](https://github.com/linkarzu/dotfiles-latest/blob/main/neovim/neobean/lua/config/modules/wikilink.lua){:target="\_blank"}

**Claude Code**

- [Use the Claude Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan){:target="\_blank"}

**Tools**

- [markdown-oxide](https://github.com/Feel-ix-343/markdown-oxide){:target="\_blank"}
- [Chirpy, the Jekyll theme of this blog](https://github.com/cotes2020/jekyll-theme-chirpy){:target="\_blank"}

**My other videos about this workflow**

- [Neovim Runs My AI Agents Now - Why I Stopped Using Their Apps](https://youtu.be/6hhzBRIdEKk){:target="\_blank"}
- [Neovim Is Not Dead: My AI Workflow for 2027](https://youtu.be/Mrzqv0vkRU0){:target="\_blank"}
- [Why Neovim Can't Tell My Edits From AI Agents'](https://youtu.be/M1IZe3I4fNU){:target="\_blank"}, and its [blogpost](https://linkarzu.com/posts/neovim/neovim-undo-ai-agents/){:target="\_blank"}

**Livestreams, members only**

- [Neovim as My Agent Command Center](https://youtube.com/live/J7SDXbwfGlo){:target="\_blank"}
- [Fixing My Neovim AI Workflow Live](https://youtube.com/live/sJIsQ_bHtO0){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
