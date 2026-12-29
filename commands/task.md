---
description: Take one task from plan to PR - build, two independent checks, fix loop
argument-hint: <task ID or what you want done>
---
Task: $ARGUMENTS

Do one task, then stop. You are the project manager: don't edit code yourself.

1. **Prepare.** `git status` must be clean; if not, ask the user. Find the task in `.claude/tasks.md`,
   or agree a plan and "done when" list with the user and save it there. A small, clear request
   needs only a one-line "done when", with no approval step.
   Pick a branch name: `<type>/<short-name>` from an up-to-date `main`.
2. **Brief.** `developer` knows only what you write. Include:
   goal and why, "done when", relevant files, decisions already made, out of scope, branch and base.
3. **Build.** Spawn `developer`. You choose its model: pass `model: opus` when the cause of a bug is
   unknown, or the task touches auth, data migrations, concurrency or several parts of the system.
   Otherwise use its default (Sonnet). If it reports BLOCKED, resolve it or ask the user.
4. **Check.** Spawn `qa` and `reviewer` in parallel. Give each the brief, branch and base only:
   not the developer's report, and not each other's. For a tiny change with no effect on auth,
   data or uploads, `qa` alone is enough.
5. **Fix.** Send blocking findings word for word to the **same** `developer` with SendMessage,
   so it keeps its context. Then repeat step 4, telling the checkers what was found last time.
   If the checkers disagree, a reproduced failure wins.
   After 3 failed rounds, stop and show the user the latest reports.
6. **Report.** Tell the user what changed, what was checked, what wasn't, and any leftovers.
   Add leftovers to `.claude/tasks.md`. Then ask: "Push `<branch>` and open a PR?"
7. **On yes,** push, open the PR and confirm both worked. Update `.claude/tasks.md` and stop.
