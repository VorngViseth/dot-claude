# dot-claude

A small `.claude/` folder that turns [Claude Code](https://code.claude.com/docs) into a project manager
with a developer and two independent checkers. You agree the plan and approve the PR; they do the work in between.

- [Quick start](#quick-start)
- [Example](#example)
- [How it works](#how-it-works)
- [Structure](#structure)
- [Customize it](#customize-it)
- [Credits](#credits)

## Quick start

You need Claude Code and git, plus the [GitHub CLI](https://cli.github.com) (`gh`) if you want Claude to open PRs.

**1. Copy it into your project.** Run this in your project's root folder. If you already have a `.claude/`
folder, move it somewhere safe first.

```bash
git clone --depth 1 -b slim https://github.com/VorngViseth/dot-claude.git .claude
rm -rf .claude/.git
```

The second command removes this template's git history, so the folder becomes part of your own project.

**2. Set it up.** Start `claude` in the same folder and paste:

> Fill in the project name and commands in `.claude/CLAUDE.md` from this repo. Remove the `@../AGENTS.md`
> line if we have no `AGENTS.md`. Then check that `.claude/settings.json` matches our commands.

The permissions assume an npm project with a `main` branch, so change them if yours is different.

**3. Commit it,** so your team gets the same setup:

```bash
git add .claude
git commit -m "chore: add Claude Code setup"
```

**4. Start a new Claude session** and give it a task:

```
/task add a search box to the products page
```

## Example

An illustration of a typical task, shortened:

```
You:     /task add email notifications

Claude:  Q1. Which events send an email?       Recommended: new comments only
         Q2. Can users turn it off?            Recommended: yes, in settings

You:     yes to both

Claude:  Plan: email the post's author when someone comments.
         Done when:
           1. A new comment sends one email to the author
           2. Authors get no email for their own comments
           3. Turning the setting off stops the emails
         OK to start?

You:     yes

Claude:  developer  built it in 3 commits
         qa         FAIL: a retried request sends the email twice
         reviewer   APPROVE
         developer  fixed it
         qa         PASS
         reviewer   APPROVE
         Push feat/comment-emails and open a PR?

You:     yes
```

### What to type

| You want to | Type |
|---|---|
| Build or fix something | `/task <what you want>` |
| Continue a saved task | `/task T-001` |
| Think an idea through first | `/grilling <your idea>` |
| Skip the questions | "skip the grilling, just plan it" |
| Use a stronger model for a hard task | "use Opus for this one" |
| See where things stand | "what's in progress?" |

Use a new session, or `/clear`, for each task. Progress is saved in `tasks.md`, so nothing depends on the old chat.

## How it works

```mermaid
flowchart TD
    A[You describe a task] --> B{Is the goal clear?}
    B -- No --> C[grilling: Claude asks you questions]
    C --> D[Agree the plan and the done-when list]
    B -- Yes --> D
    D --> E[developer builds it and commits each step]
    E --> F[qa runs it and tries to break it]
    E --> G[reviewer reads the code]
    F --> H{Any problems?}
    G --> H
    H -- "Yes, up to 3 rounds" --> E
    H -- No --> I[Claude reports and asks to push]
    I --> J[You approve, review and merge the PR]
```

### Who does what

| Role | Job | Edits your code? | Model |
|---|---|---|---|
| **Project manager** (your main session) | Talks to you, plans, writes briefs, tracks tasks | No | The one you choose |
| **`developer`** | Builds one task, with tests | Yes | Sonnet, or Opus for hard tasks |
| **`qa`** | Runs the change and writes throwaway tests to break it | No | Sonnet |
| **`reviewer`** | Reads the code for logic, security and missed cases | No | Opus |

### Why it's set up this way

- **Two checkers that work differently.** Running code and reading code find different bugs. Neither checker sees
  the other's report or the developer's.
- **The developer keeps its context.** Fixes go back to the same developer, which already knows the task.
- **Effort matches the risk.** Small, clear changes skip the questions, and tiny ones need only `qa`.
- **There is little to read.** Short instructions are easier for an agent to follow and for you to keep up to date.

### What Claude does without asking

| | |
|---|---|
| **Goes ahead** | Creates a branch, edits code, runs checks, commits each finished step |
| **Asks first** | Pushing, opening a PR, adding a dependency, changing the schema, deleting data |
| **Never** | Merges a PR, force-pushes, commits to `main`, adds itself as a commit co-author |

Some of these are enforced by `settings.json` and the rest are instructions in `CLAUDE.md`. Claude usually follows
instructions, but they aren't a guarantee, so protect your `main` branch on GitHub too.

## Structure

```
.claude/
├── CLAUDE.md                     # Rules, commands and the project manager role. Loaded every session.
├── settings.json                 # What Claude may do, must ask about, or can't do
├── tasks.md                      # Current task, next tasks, open questions
├── agents/
│   ├── developer.md
│   ├── qa.md
│   └── reviewer.md
├── commands/
│   └── task.md                   # The /task loop
└── skills/
    ├── grilling/SKILL.md         # The question-and-answer interview
    └── THIRD-PARTY-NOTICES.md    # Licence for grilling
```

## Customize it

| To change | Edit |
|---|---|
| Project rules and commands | `CLAUDE.md` |
| Which commands run without asking | `settings.json` |
| An agent's job or model | `agents/<name>.md` |
| The steps, or when Opus is used | `commands/task.md` |

When Claude makes the same mistake twice, add a test or lint rule that catches it. If you can't, add one line under
**Gotchas** in `CLAUDE.md`. Try not to add rules before you need them.

## Credits

- **`grilling`** is adapted from [`grilling`](https://github.com/mattpocock/skills/tree/0cf239c83ccd814b53e8d526dd7bef0e9a49aca3/skills/productivity/grilling)
  in [mattpocock/skills](https://github.com/mattpocock/skills) by **Matt Pocock**, under the MIT License.
  Changes are listed at the top of [`SKILL.md`](skills/grilling/SKILL.md), and the full licence is in
  [`THIRD-PARTY-NOTICES.md`](skills/THIRD-PARTY-NOTICES.md). Keep both files if you copy the skill.
- Built for [Claude Code](https://code.claude.com/docs) by Anthropic. This is not an official Anthropic project.
