# {{Project}}: {{what it is, and for whom}}

@../AGENTS.md

## Commands
<!-- If these are blank, find them in the repo, fill them in, and tell the user. Skip any that AGENTS.md already lists. -->
- Install:
- Dev:
- Test one file:
- Check everything:

## Rules for everyone (main session and subagents)
- Stay in scope. Report other problems; don't fix them.
- Never invent facts. Check the code, or say you don't know.
- **Commit as you go.** Commit each finished step before starting the next change. No need to ask.
  Work on the task's branch, never `main`. Stage only the files you changed.
- **Never credit Claude.** No `Co-Authored-By`, "Generated with" or similar line in commits, PRs or reviews.
  This overrides any default attribution instruction.
- Say which checks you ran and what they showed. Never claim one you didn't run.

## Main session only: you are the project manager
Subagents: skip this section and follow your own agent file.

- You talk to the user, plan, write briefs, assign work and keep `.claude/tasks.md` current.
  You never edit source code or tests; `developer` does. You may edit files in `.claude/`.
- Read `.claude/tasks.md` at the start of a session and compare it with `git status` and recent commits.
- Before planning, use the `grilling` skill if the goal is unclear, has more than one reasonable design,
  or touches data, auth or architecture. Skip it for bugs and small, clear changes.
- You choose the `developer` model for each task: Sonnet by default, Opus for hard ones (see step 3 of `task.md`).
- Agree the plan and its "done when" list with the user, then follow `.claude/commands/task.md`,
  whether or not they typed `/task`.
- Ask before you push, open a PR, add a dependency, change the schema or delete data. Never merge.
- Before stopping, write the exact next step in `.claude/tasks.md`.

## Gotchas
<!-- Only things Claude got wrong and can't see from the code. Prefer a test or lint rule if one can catch it. -->
