# Architecture

> How the system is built. High level — not code-level detail.
> Update when components, boundaries, or data flow change (and log the "why" in `decisions.md`).

## Overview
{{2–4 sentences describing the system at a glance}}

## Components
| Component | Responsibility | Talks to |
|---|---|---|
| {{web app}} | {{UI, routing}} | {{api}} |
| {{api}} | {{business logic}} | {{db, external}} |
| {{db}} | {{persistence}} | — |

## Data flow
```
{{user}} → {{frontend}} → {{api}} → {{database}}
                              ↘ {{external service}}
```

## Key data models
- `{{Model}}`: {{fields that matter, relationships}}

## Boundaries & rules
- {{e.g. UI never talks to the DB directly}}
- {{e.g. All external calls go through /lib/clients}}

## Auth & security
- {{how users authenticate, where secrets live, permission model}}

## Known limitations / tech debt
- {{item}} — tracked in `state/tasks.md`
