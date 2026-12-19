# Facts — Ground Truth

> Verified facts only. If something is a guess, it doesn't belong here — put it in
> `state/tasks.md` as an open question.
> Format: one fact per line. Add `(verified YYYY-MM-DD)` when it was checked.
> Mark anything uncertain as `UNVERIFIED` until confirmed.

## Product
- Name: {{PROJECT_NAME}}
- Purpose: {{what problem it solves}}
- Users: {{who uses it}}
- Out of scope: {{what we are explicitly NOT building}}

## Tech stack
- Language(s): {{e.g. TypeScript 5.x}}
- Framework(s): {{e.g. Next.js 15}}
- Database: {{e.g. Postgres 16}}
- Hosting / infra: {{e.g. Vercel, AWS}}
- Package manager: {{e.g. pnpm}}

## Environments
| Env | URL | Branch | Notes |
|---|---|---|---|
| local | http://localhost:{{port}} | any | |
| staging | {{url}} | {{branch}} | |
| production | {{url}} | main | |

## External services & APIs
- {{service}}: {{what it's used for}} — credentials in `{{where, never the value}}`

## Constraints
- {{e.g. Must support Safari 16+}}
- {{e.g. No PII stored outside EU}}
- {{e.g. Budget / deadline}}

## People
- Owner / decision-maker: {{name}}
- Reviewers: {{names}}

## Glossary
| Term | Meaning in this project |
|---|---|
| {{term}} | {{definition}} |
