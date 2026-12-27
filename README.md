<div align="center">

<img src="docs/images/logo.svg" width="88" alt="Cortex Rail logo" />

# Cortex Rail

**An operating system for AI software development,<br />with a free desktop app to run it.**

Your AI coding agents plan first, wait for your approval, test what they build,<br />and share a project memory that never forgets. You run it all from one chat.

[![Latest version](https://img.shields.io/github/v/release/AgileCrafts/cortex-rail?label=latest&display_name=release&color=8b5cf6)](https://github.com/AgileCrafts/cortex-rail/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/AgileCrafts/cortex-rail/total?label=downloads&color=6d28d9)](https://github.com/AgileCrafts/cortex-rail/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%C2%B7%2011-0078D4)
![Linux](https://img.shields.io/badge/Linux-Ubuntu%20%C2%B7%20Debian%20%C2%B7%20Fedora-FCC624?logo=linux&logoColor=black)
![Free to use](https://img.shields.io/badge/price-free-10b981)
<br />
![Code locked until you approve](https://img.shields.io/badge/code-locked%20until%20you%20approve-5ff3d0?labelColor=1f2937)
![Security checked](https://img.shields.io/badge/every%20change-tested%20%C2%B7%20security%20checked-5ff3d0?labelColor=1f2937)
![Memory on your computer](https://img.shields.io/badge/memory-on%20your%20computer-a78bfa?labelColor=1f2937)
![Fewer tokens](https://img.shields.io/badge/context-only%20what%20the%20task%20needs-a78bfa?labelColor=1f2937)
![Plain text rules](https://img.shields.io/badge/rules-plain%20text-a78bfa?labelColor=1f2937)

<sub><b>WORKS WITH</b></sub><br />
<a href="https://www.anthropic.com/claude-code" title="Claude Code"><img src="docs/images/ai/claude-code.svg" width="88" alt="Claude Code" /></a>
<a href="https://github.com/openai/codex" title="Codex"><img src="docs/images/ai/codex.svg" width="88" alt="Codex" /></a>
<a href="https://opencode.ai" title="OpenCode"><img src="docs/images/ai/opencode.svg" width="88" alt="OpenCode" /></a>
<a href="https://github.com/google-gemini/gemini-cli" title="Gemini CLI"><img src="docs/images/ai/gemini-cli.svg" width="88" alt="Gemini CLI" /></a>
<a href="https://github.com/QwenLM/qwen-code" title="Qwen Code"><img src="docs/images/ai/qwen-code.svg" width="88" alt="Qwen Code" /></a>
<a href="https://cursor.com/cli" title="Cursor CLI"><img src="docs/images/ai/cursor-cli.svg" width="88" alt="Cursor CLI" /></a>
<a href="https://github.com/github/copilot-cli" title="GitHub Copilot CLI"><img src="docs/images/ai/copilot-cli.svg" width="88" alt="GitHub Copilot CLI" /></a>
<a href="https://aider.chat" title="Aider"><img src="docs/images/ai/aider.svg" width="88" alt="Aider" /></a>

[Website](https://cortexrail.com) · [Install](#install) · [How it works](#how-it-works) · [What you get](#what-you-get) · [Supported AIs](#supported-ais) · [Questions](https://cortexrail.com/faq/) · [What's new](https://cortexrail.com/whats-new/)

<br />

<img src="docs/images/chat.webp" alt="The chat in Cortex Rail: the AI answers a question about the project, and each step it took is listed in plain words" />

</div>

<br />

## Why

AI coding agents are fast, and they drift fast. They skip the plan, forget what was decided last week, and change things nobody asked for. The usual fix is more documents and more prompts, which the agent then half-reads at your expense.

Cortex Rail puts the agent on a rail instead. There is one path from idea to release. The agent cannot write code before you approve the plan, and everything it learns along the way is kept where the next session, the next teammate or a different AI will find it.

## Install

**Windows.** Paste into PowerShell:

```powershell
irm https://github.com/AgileCrafts/cortex-rail/releases/latest/download/install.ps1 | iex
```

**Linux.** Paste into a terminal:

```sh
curl -fsSL https://github.com/AgileCrafts/cortex-rail/releases/latest/download/install.sh | sh
```

That is the whole setup. Both lines:

- install into your own folders, with no administrator rights;
- check the download against its published fingerprint;
- add Cortex Rail to your app menu and open it.

The app keeps itself up to date. Already have Node.js? `npx @agilecrafts/agent-os-dashboard` works too.

## How it works

```mermaid
flowchart LR
    A[Describe<br />what you want] --> B[The AI asks,<br />then plans]
    B --> C{You approve}
    C -- not yet --> B
    C -- yes --> D[Build,<br />one task at a time]
    D --> E[Test and check]
    E --> F[Release]
    D -. saves what it learns .-> M[(Project memory)]
    M -. hands back what matters .-> D
```

1. **Open a project.** Pick any folder: an empty one, or code you already have. Cortex Rail adds a small set of rules to it: plain text files your AI tools read.
2. **Choose your AI.** One box asks which AI to use. It becomes your main AI for every step.
3. **Say what you want.** Describe the product in the chat. The AI asks its questions in plain words, then writes the plan and the task list.
4. **Approve.** Until you say yes, the AI is blocked from writing code. This is a lock enforced by the tools themselves, not an instruction the AI can talk its way around.
5. **Build.** The AI works through the tasks one at a time, right there in the chat. You see each step in plain words and can stop, steer or take over at any point.
6. **Come back any time.** Tomorrow, next month, on another computer or with a different AI, the project knows where things stand and why.

## What you get

### A project memory that never forgets

<img src="docs/images/memory.webp" alt="The memory map in Cortex Rail: each dot is a named note (a decision, a rule, something to watch out for or a lesson), joined to the notes it relates to" />

- **It writes things down by itself.** Decisions, rules, pitfalls and lessons are saved as short notes inside your project. When a task is done, the AI records what it learned, with nothing to press, and every save can be undone.
- **It finds the right note by meaning.** Before each message, the notes that matter are picked out and handed to the AI. You stop repeating yourself, and the AI stops re-reading everything.
- **It works in any AI tool.** The same memory is there in the app and in Claude Code, Codex, OpenCode and the others used by themselves, also when the app is closed.
- **It stays on your computer.** The search runs locally. Your notes are not sent anywhere to be searched.
- **It knows when it might be wrong.** A note that names something no longer in your project is marked "check this", so the AI looks before trusting it.
- **It stays small.** Old notes are put away and reports of finished work move into searchable notes by themselves, word for word. What every AI starts with stays small, however long the project runs.
- **You can see it.** Browse the notes as a list, or as a map of how they connect.

More: [how the memory works, step by step](https://cortexrail.com/memory/).

### One chat that does the work

Almost everything the app does can be asked for in the chat, in your own words: start work, approve a plan, check progress, choose a model, add an AI. What leaves your computer, or cannot be brought back, waits for a press on a card. Your AI works right there in the conversation: what it said, the steps it took, what it said next. Steps read "Looked at the task list" or "Ran the checks", never raw terminal text. When the AI needs you, "Your turn" says what to check and what each answer does.

<img src="docs/images/board.webp" alt="The board in Cortex Rail: the tasks of a project sorted into Not started, In progress, Stuck and Done" />

### The right AI for each step

Your main AI does every step until you pick another AI for a step. Planning is short but decides everything. Writing the code is long but only follows the plan. So you can put your strongest AI on the thinking, a cheaper one on the typing, and a different one again to check the result.

<img src="docs/images/ais.webp" alt="The AIs and models screen in Cortex Rail: your main AI does every step, and any step can be given to another AI or model" />

The app finds the AIs you have installed, lists every model each one offers, and says how well each model suits a step. It can suggest a whole team, and changes nothing until you accept it. Whichever ones you use, they follow the same rules and share the same memory, so a task planned by one can be built by another and checked by a third.

### Your own models too

- **On your own computer.** The app looks at your memory and graphics card and marks each model Runs well, Runs, but slowly, or Too big for this computer. It downloads the one you pick, starts it when a step needs it, and puts it away when it is quiet. Models you already have in LM Studio or Ollama are used where they are.
- **From a provider you have a key for.** OpenRouter, DeepSeek, Groq and many more, for Claude Code, Codex or OpenCode where the provider supports that tool. The key is kept only on your computer and never lands in your project.

### AIs that look at what they build

When a task changes something people see, the AIs open the page in a hidden browser and use it the way you would: they press, type and scroll, and see it at computer and phone size. A button that does nothing is found by the AI that checks the work. You can watch on the Preview screen, and if no AI could look, the app says so.

### Your files, right there

Open, change and save any file of the project inside the app. Notes and plans read as pages, pictures show as pictures. A page called "About this project" shows what the app knows about your project: what it is, what it is built with and how it is laid out.

<img src="docs/images/files.webp" alt="The Files screen in Cortex Rail: the project's folders on the left and an open file you can change and save" />

### Lower AI bills

Each step starts with only what it needs and knows where your project's files are, so the AI reads less. The board shows what the work has used so far.

We measured it against Claude Code and Codex on their own, on 26 and 27 December 2026, with the same tasks on the same shop. Every task came out right both ways:

| Project | Model | Tokens | Cost at list price |
| :-- | :-- | :-- | :-- |
| 90 files | Haiku | 44% fewer | 23% less |
| 90 files | Sonnet | 24% fewer | 35% less |
| 410 files | Haiku | 25% fewer | 15% less |
| 410 files | Codex | 40% fewer | 16% less |
| 20 files | Haiku | 13% more | 11% more |

These are averages of two to four runs each way. Codex also finished in 42% less time; with Haiku the work takes a little longer. On a tiny project there is nothing to save.

### A plan sized to the project

A quick demo gets a light plan and a quick check. A product that handles real users and real data gets the full treatment: deeper planning, more testing, more approval points. You pick the size; the quality rules stay the same.

### Built for teams

See who is on which task. Get a heads-up before two people start the same thing. Pick up where a teammate stopped from a short handoff note, with no meeting.

### A live view of the work

A board that moves as the AI works, a terminal you can watch or type into, and a list of every change made to your code. The menu, the lists and the panels can all be dragged to the size you like.

### Yours, on your computer

Cortex Rail runs locally. There is no Cortex Rail account and no Cortex Rail server holding your code. Your AI tools keep using their own sign-ins.

## Supported AIs

Use one, or mix them. Cortex Rail finds the ones you have installed and can help you add the rest.

<sub>Logos from <a href="https://github.com/lobehub/lobe-icons">LobeHub Icons</a> (MIT licence). Each logo belongs to its owner.</sub>

| | | | |
| :-- | :-- | :-- | :-- |
| Claude Code | Codex | OpenCode | Gemini CLI |
| Qwen Code | Cursor CLI | GitHub Copilot CLI | Aider |

## What gets added to your project

| Added | What it is |
| :-- | :-- |
| `.agent-os/` | The rules your AI tools follow. Plain text. |
| `documents/` | The plan, the task list and the memory notes. |
| A few small pointer files | They tell each AI tool where the rules are. |

Read them, keep them in git with the rest of your project, and change the rules to suit how you work.

## Requirements

- Windows 10 or 11 (64-bit), or 64-bit Linux: Ubuntu 20.04+, Debian 11+, Fedora 34+ and similar.
- At least one supported AI coding tool. Cortex Rail can help you install and sign in to them.

## Removing it

<details>
<summary>Windows</summary>

```powershell
& ([scriptblock]::Create((irm https://github.com/AgileCrafts/cortex-rail/releases/latest/download/install.ps1))) -Uninstall
```

</details>

<details>
<summary>Linux</summary>

```sh
curl -fsSL https://github.com/AgileCrafts/cortex-rail/releases/latest/download/install.sh | sh -s -- --uninstall
```

</details>

Your projects are never touched.

## Problems and ideas

Found a bug, or want something added? [Open an issue](../../issues). Say what you did, what you expected and what happened. A screenshot helps.

Short answers to the usual questions are on the website: [questions and answers](https://cortexrail.com/faq/).

## License

Cortex Rail is free to use, for personal and commercial work. The app itself is not open source. The rules it adds to your projects are yours to read and change. Full terms: [LICENSE.md](LICENSE.md).

<div align="center">
<br />
Made by <a href="https://agilecrafts.com">AgileCrafts</a>
</div>
