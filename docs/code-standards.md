# Code Standards

> How code must be written. Reviewers check against this file.
> Rules marked **MUST** block a merge; **SHOULD** is strong advice.

## General
- **MUST** pass lint, format, type-check, and tests before a task is "done".
- **MUST** keep changes scoped to the task. No drive-by refactors — log them as tasks.
- **SHOULD** prefer clear over clever. Names explain intent.
- **SHOULD** keep functions small and single-purpose.
- **MUST NOT** leave commented-out code, debug logs, or TODOs without a task reference.

## Language / framework specifics
- {{e.g. TypeScript strict mode; no `any` without a comment explaining why}}
- {{e.g. Server components by default; client only when needed}}
- {{e.g. Use the project's data-fetching wrapper, not raw fetch}}

## Error handling
- **MUST** handle errors at boundaries (API routes, external calls, user input).
- **MUST NOT** swallow errors silently. Log with context or rethrow.
- {{project-specific error pattern}}

## Testing
- **MUST** add or update tests for every behavior change.
- **SHOULD** test behavior, not implementation details.
- Coverage target: {{e.g. 80% on new code}}
- Test types: {{unit | integration | e2e}} — when to use each: {{...}}

## Security
- **MUST NOT** commit secrets, tokens, or `.env` files.
- **MUST** validate and sanitize all external input.
- **MUST** use parameterized queries / the ORM — no string-built SQL.

## Dependencies
- **MUST** get approval (log in `decisions.md`) before adding a new dependency.
- **SHOULD** prefer the standard library or existing deps.

## Git
- Commits: {{Conventional Commits, e.g. `feat: add login form`}}
- Branches: `<type>/t<id>-<slug>` from up-to-date `main` (e.g. `feat/t012-login-form`).
- One logical change per commit; mention the task ID.
- Agents commit but never push; push/PR only on the user's yes. Never force-push.
- PR description: what, why, how tested, screenshots for UI.

## Comments & docs
- Comment the **why**, not the what.
- Public functions/modules get a short doc comment.
