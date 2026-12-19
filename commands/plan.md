---
description: Break a goal into tasks in state/tasks.md
---

Goal: $ARGUMENTS

1. If the goal is large, unclear, or touches architecture, use the `architect` agent to produce a plan. Otherwise plan it yourself.
2. Show me the proposed tasks (ID, title, acceptance criteria, order) and any open questions.
3. After I approve, write them into `.claude/state/tasks.md` under "Next up" and set the goal under "Current goal".
4. If the plan involves a real decision, draft a `docs/decisions.md` entry and show it to me.
5. Any deletion or irreversible step in the plan needs my explicit approval — list them.
6. Ask whether to start the first task with `/run <task>`.
