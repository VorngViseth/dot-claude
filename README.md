# .claude Template — How to Use It

A reusable setup that turns Claude Code into a small dev team: a project manager (the
main session) plus specialist agents that plan, build, verify, and review your code —
one task at a time, with you approving the important steps.

---

## Contents
1. [Quick start](#1-quick-start)
2. [Setup — once per project](#2-setup--once-per-project)
3. [Daily workflow](#3-daily-workflow)
4. [Walkthrough example](#4-walkthrough-example)
5. [How it works](#5-how-it-works)
6. [What's in the folder](#6-whats-in-the-folder)
7. [Commands](#7-commands)
8. [Agents](#8-agents)
9. [Rules that keep it safe](#9-rules-that-keep-it-safe)
10. [Customizing](#10-customizing)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Quick start

```bash
cp -r ~/Documents/claude-template/.claude  ~/path/to/your-project/
cd ~/path/to/your-project
claude
```
Then, inside Claude Code:
```
/start                          ← where are we?
/plan <what you want to build>  ← break it into tasks
/run T-001                      ← build + check + review one task
/handoff                        ← end of the day
```

---

## 2. Setup — once per project

### Step 1 — Copy the folder
Put `.claude/` in the **root** of your project (next to `package.json`, `.git`, etc.).

### Step 2 — Fill the docs
The agents are only as good as the facts they're given. Either fill the files yourself,
or let Claude draft them from your code. Start `claude` in the project and paste:

> Read this repo and fill in `.claude/docs/facts.md`, `structure.md`, `code-standards.md`,
> `architecture.md`, and the Quick reference in `.claude/CLAUDE.md`. Only write what you
> can verify from the code; mark anything else UNVERIFIED and ask me.

### Step 3 — Review what it wrote
Check **`facts.md`** carefully — every agent trusts it. Fix anything wrong.
Then search for leftover placeholders:
```bash
grep -rn "{{" .claude/
```

### Step 4 — Adjust permissions
Open `.claude/settings.json`. The defaults assume an npm project. Change the
`npm run …` commands to your project's commands (e.g. `pytest`, `cargo test`).

### Step 5 — Delete what you don't need
- No UI? Delete `docs/design.md` and its row in `CLAUDE.md`.

### Step 6 — Commit it
```bash
git add .claude && git commit -m "chore: add .claude agent setup"
```
Now teammates and future sessions all share the same rules.

---

## 3. Daily workflow

```
/start  →  /plan <goal>  →  /run T-001  →  "yes" to PR  →  you merge  →  /run T-002  →  …  →  /handoff
```

| # | You type | What Claude does | Waits for you? |
|---|---|---|---|
| 1 | `/start` | Reads the last handoff and the task list, checks git, suggests next step | ✅ confirm today's goal |
| 2 | `/plan <goal>` | Architect agent splits the goal into tasks with "done when…" criteria | ✅ approve the tasks |
| 3 | `/run T-001` | Builds → verifies → reviews → fixes, automatically | ✅ "Push and open PR?" |
| 4 | `yes` | Pushes the branch and opens a PR | — |
| 5 | *(you)* | Review and merge the PR on GitHub, then tell Claude "merged" | — |
| 6 | `/run T-002` | Next task from the same plan | ✅ same as step 3 |
| 7 | `/handoff` | Writes exactly where you stopped, for next time | — |

**You don't plan every task.** One `/plan` produces several tasks; you `/run` them one by one.
Plan again only for a new feature or goal.

**Any time:** `/status` for a 10-line summary, `/review` to review uncommitted changes.

---

## 4. Walkthrough example

```
You:    /start
Claude: Last session finished T-004 (profile page). Tests: 42 passing.
        Nothing in progress. Next up: none planned. What's today's goal?

You:    /plan add login with email and password
Claude: (architect agent plans)
        T-005  Login API endpoint         — done when: valid creds → 200 + token; bad → 401
        T-006  Login form UI              — done when: form submits, shows errors, redirects
        T-007  Protect /dashboard route   — done when: logged-out users redirected to /login
        Needs your approval: add dependency `bcrypt`. Approve?

You:    yes, approved
Claude: Saved to state/tasks.md. Start with /run T-005?

You:    /run T-005
Claude: Baseline: typecheck ✓ lint ✓ tests 42.
        developer → done. qa-verifier → FAIL (1 test failing).
        developer fixes → qa-verifier → PASS (45 tests, +3 explained).
        reviewer + security-auditor → APPROVE.
        Push feat/t005-login-api and open a PR to main?

You:    yes
Claude: PR #31 opened. T-005 → In review. Stopping.

        (you merge PR #31 on GitHub)

You:    merged. /run T-006
        …
You:    /handoff
Claude: Handoff written. T-005, T-006 done; T-007 next.
```

---

## 5. How it works

### Two loops

```
/run T-001
  │
  ├─ 1. Record baseline (typecheck / lint / test counts)
  ├─ 2. developer      builds the task on its own branch, with tests, commits
  ├─ 3. qa-verifier    reruns every check itself, compares to baseline ── FAIL ─┐
  ├─ 4. reviewer       judges the code (+ security-auditor if sensitive) ─ CHANGES ─┤
  │          ▲                                                                   │
  │          └──────────── developer fixes ◄─────────────────────────────────────┘
  │                        INNER LOOP: automatic, max 3 rounds, then asks you
  │
  └─ 5. All pass → asks you "Push and open PR?" → STOPS

OUTER LOOP (task → task): manual. You type /run for each task.
```

- **Inner loop is automatic.** Building, checking, reviewing, and fixing happen without you.
- **Outer loop is manual on purpose.** You check each finished piece before the next one
  builds on top of it. One task = one branch = one PR you can actually review.
- **It does not build a whole product unattended.** You stay in charge between tasks.

### The main session is the project manager
You talk to the main Claude session. It reads the plan, hands each job to the right
agent, passes their reports along, and keeps `state/` up to date. Agents never talk
to each other directly and can't start other agents.

### Why the work can be trusted
- **Baseline:** test counts are recorded *before* a task. Any change after must be
  explained by the diff — tests can't silently disappear.
- **Independent QA:** `qa-verifier` doesn't trust the developer's report; it reruns everything.
- **Fresh-eyes review:** the reviewer didn't write the code and is read-only.
- **Fixed report formats:** every agent reports in the same structure, so nothing gets lost
  when the main session passes results along.

### Memory between sessions
Claude doesn't remember past sessions. The files do:
- `state/handoff.md` — where you stopped (written by `/handoff`, read by `/start`)
- `state/tasks.md` — every task, its branch, baseline, and status
- `docs/decisions.md` — why things are the way they are

### One fact, one place
Every kind of information has exactly one home (see the map in `CLAUDE.md`).
Other files link to it instead of copying it, so nothing goes out of date in two places.
When sources conflict, `CLAUDE.md` says which wins — and the agent asks you rather than guessing.

---

## 6. What's in the folder

```
.claude/
├── CLAUDE.md            ← entry point, loaded automatically every session (keep short)
├── README.md            ← this guide (for humans)
├── settings.json        ← what Claude may run: allow / ask first / never
│
├── docs/                ← RULES & TRUTH — stable; changes need your approval
│   ├── facts.md         ← ground truth: stack, envs, constraints, glossary
│   ├── decisions.md     ← append-only log of why we chose things
│   ├── architecture.md  ← components, data flow, boundaries
│   ├── structure.md     ← where files go, naming
│   ├── code-standards.md← how code must be written (MUST / SHOULD)
│   ├── design.md        ← UI/UX: tokens, components, accessibility (delete if no UI)
│   └── workflow.md      ← the process, agent roster, definition of done, git rules
│
├── state/               ← PROGRESS — updated every session by Claude
│   ├── tasks.md         ← goal, in progress, in review, next, blocked, done
│   └── handoff.md       ← where the last session stopped
│
├── agents/              ← the team
│   ├── architect.md  developer.md  tester.md  qa-verifier.md
│   └── reviewer.md   security-auditor.md  debugger.md  docs-writer.md
│
└── commands/            ← slash commands
    ├── start.md  status.md  plan.md  run.md  review.md  handoff.md
```

**`docs/` vs `state/`:** `docs/` is *how things are and must be* — Claude proposes changes,
you approve. `state/` is *what's happening now* — Claude updates it freely.

---

## 7. Commands

| Command | Use it when | Result |
|---|---|---|
| `/start [focus]` | Beginning of every session | Status report + suggested next step; waits for your go |
| `/plan <goal>` | Starting a new feature/goal | Tasks with acceptance criteria in `state/tasks.md` |
| `/run <task>` | Building one planned task | Built, verified, reviewed branch → asks to push/PR |
| `/status` | Any time | ≤10 lines: in flight, waiting on you, blocked, next |
| `/review [scope]` | Reviewing changes outside `/run` | Reviewer verdict + must-fix list |
| `/handoff [notes]` | End of every session | Updated `tasks.md` + `handoff.md` |

You can also just talk normally — "fix the typo in the header" works without any command.
Small, obvious fixes don't need the full pipeline.

---

## 8. Agents

| Agent | Job | Edits files? | Used in |
|---|---|---|---|
| `architect` | Senior engineer: designs the approach, splits work into tasks | No | `/plan` |
| `developer` | Implements one task with tests, commits (never pushes) | Yes | `/run` |
| `qa-verifier` | Reruns all checks vs baseline, verifies each criterion — PASS/FAIL | No | `/run` |
| `reviewer` | Plan compliance + code quality — APPROVE/CHANGES REQUESTED | No | `/run`, `/review` |
| `security-auditor` | Finds vulnerabilities in auth, data, secrets, dependencies | No | `/run` (sensitive tasks) |
| `tester` | Writes new tests, reproduces bugs with a failing test | Tests only | bugs, coverage |
| `debugger` | Finds the root cause of a failure with evidence | Temporary debug only | bugs |
| `docs-writer` | Keeps docs in sync with the code | Docs only | after features land |

**Pipelines** (from `docs/workflow.md`):
- **Feature:** architect → developer → qa-verifier → reviewer (+ security) → docs-writer
- **Bug:** tester (failing test) → debugger → developer → qa-verifier → reviewer
- **Small change:** developer → qa-verifier → reviewer

You can call any agent directly: *"use the debugger agent on this error: …"*

---

## 9. Rules that keep it safe

Claude will **never**, without your explicit yes:
- push, open a PR, or merge
- add a dependency, change the database schema, or run migrations
- change the rules in `docs/` (facts, standards, design, workflow)
- delete files as part of a plan

And `settings.json` **blocks outright**: force-push, `git reset --hard`, `git clean`,
merging PRs, `rm -rf`, and reading `.env` files.

When facts are missing or two files disagree, Claude **stops and asks** instead of guessing.

---

## 10. Customizing

- **New agent** (e.g. `devops`, `data`, `frontend-dev`): copy `agents/reviewer.md`, change
  `name`, `description`, `tools`, and the job. The `description` decides when it gets used.
- **Model / effort per agent:** edit the `model:` (`opus`, `sonnet`, `haiku`) and `effort:`
  (`low`, `medium`, `high`) lines in each agent's header.
- **Project-specific doc** (e.g. `api.md`, `deployment.md`): add it to `docs/` and add a row
  to the map in `CLAUDE.md`.
- **Repo also has `AGENTS.md`** (for other AI tools): keep commands/conventions there and
  let `CLAUDE.md` point to it — don't copy facts into both.
- **Personal settings** you don't want to share: put them in `.claude/settings.local.json`
  (add it to `.gitignore`).

---

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| A command does nothing or does something else | It may clash with a built-in Claude Code command (e.g. `/status`, `/review`). Rename the file, e.g. `commands/pm-status.md` → `/pm-status`. |
| Agents make wrong assumptions | `docs/facts.md` is incomplete. Fill it and mark guesses `UNVERIFIED`. |
| Developer stops with "baseline mismatch" | Tests were already failing before the task. Fix or record the real baseline, then `/run` again. |
| `/run` stops after 3 rounds | QA/review keeps failing. Read the last report — the task may be too big (split it) or unclear (rewrite its criteria). |
| Claude keeps asking permission for a safe command | Add it to `allow` in `settings.json`. |
| Next session doesn't know what happened | You skipped `/handoff`. Run `/start` and tell it what changed. |
| Docs out of date with the code | Ask: *"use the docs-writer agent to sync docs with the code."* |
