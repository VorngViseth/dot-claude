# Design — UI / UX

> How the product looks and behaves. Delete this file if the project has no UI.
> System/architecture design lives in `architecture.md`, not here.

## Principles
- {{e.g. Clarity over decoration}}
- {{e.g. Mobile-first}}
- {{e.g. Every action has visible feedback}}

## Design tokens
| Token | Value | Use |
|---|---|---|
| `--color-primary` | {{#hex}} | buttons, links |
| `--color-bg` | {{#hex}} | page background |
| `--color-text` | {{#hex}} | body text |
| `--color-danger` | {{#hex}} | errors, destructive |
| `--font-sans` | {{font}} | all UI text |
| `--radius` | {{px}} | cards, inputs |
| Spacing scale | {{4, 8, 12, 16, 24, 32}} | margins, padding |

Source of tokens in code: `{{path/to/theme}}` — the code is authoritative for values; keep this table in sync.

## Components
- Use existing components from `{{path}}` before creating new ones.
- UI library: {{e.g. shadcn/ui, none}}
- Icons: {{library}}

## Layout & responsiveness
- Breakpoints: {{sm 640 / md 768 / lg 1024}}
- Max content width: {{px}}

## Accessibility (MUST)
- Color contrast ≥ WCAG AA.
- All interactive elements keyboard reachable with visible focus.
- Images have alt text; form inputs have labels.

## States every screen needs
- Loading · Empty · Error · Success

## Copy / tone
- {{e.g. Friendly, short, no jargon. Sentence case for buttons.}}

## References
- Figma / mockups: {{link}}
