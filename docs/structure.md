# Structure

> Where things go. If you're creating a file, check here first.
> If a new kind of file has no home, propose one and add it here.

## Repository layout
```
/
├── .claude/            # agent setup (this template)
├── src/                # {{application code}}
│   ├── {{feature}}/    # {{one folder per feature/domain}}
│   ├── components/     # {{shared UI components}}
│   ├── lib/            # {{shared utilities, clients}}
│   └── types/          # {{shared types}}
├── tests/              # {{test files, mirror src/ layout}}
├── scripts/            # {{one-off and dev scripts}}
├── docs/               # {{human-facing docs, if any}}
└── {{config files}}
```

## Placement rules
- New feature → `src/{{feature}}/` with its own components, logic, tests.
- Code used by 2+ features → move to `src/lib/` or `src/components/`.
- Tests live {{next to the file as *.test.ts | in tests/ mirroring src/}}.
- No file over {{300}} lines — split it.

## Naming
| Thing | Convention | Example |
|---|---|---|
| Files | {{kebab-case}} | `user-profile.ts` |
| Components | {{PascalCase}} | `UserProfile.tsx` |
| Functions / vars | {{camelCase}} | `getUser()` |
| Constants | {{UPPER_SNAKE}} | `MAX_RETRIES` |
| Branches | `{{type}}/{{short-desc}}` | `feat/login-form` |

## Do not touch
- {{generated folders, vendored code, migrations already applied}}
