# Math WorkOut!

A math training app for web and mobile. Prototype stage: planning and mocks, no app code yet.

## What the app is
- English-only, single-page app. Students train 9 subjects: Arithmetic, Number theory, Algebra,
  Geometry, Counting, Probability, Logic, Puzzles, Reasoning.
- Home shows one equalizer-style LED bar per subject, with a grade code and 5 level dots.
- Tests are 5 questions. The bar moves up or down; full bar = level up, empty bar = level down.
- Full rules: `docs/progress-rules.md`. Screens: `docs/screens.md`.

## Constraints
- No tech stack and no framework chosen yet. Until one is chosen: plain HTML, CSS and
  JavaScript, no build step. Do not add a framework, package manager or bundler without a
  recorded decision in `docs/decisions.md`.
- Shared as a simple link that opens in any browser.
- Local-first: works on one device with no server. A cloud backend is planned (provider not
  chosen); it must stay optional so the app keeps working offline.
- Stays in sync across open browser tabs.
- Remembers each user's progress. Several users can log in on the same browser.
- No GitHub Actions or other CI. Work is pushed straight to `main`.

## Repository map
| Path | What lives there |
|------|------------------|
| `app/` | The client app (web + mobile). Empty until a stack is chosen. |
| `backend/` | Future cloud backend. Placeholder only. |
| `content/questions/` | Question bank as data: `<subject>/<grade>/level-<n>.json` |
| `content/schema/` | JSON Schema the question files must follow |
| `content/generators/` | Rules for generated (templated) questions |
| `design/mocks/` | Clickable HTML mocks. `mock-v19.html` is the current one. |
| `design/prompts/` | Prompts used to build mocks |
| `design/references/` | Visual references |
| `docs/` | Product docs and decisions (start at `docs/README.md`) |
| `scripts/` | Dev scripts (none yet) |
| `tests/` | Tests (none yet) |

## Conventions
- Subject ids: `arithmetic`, `number-theory`, `algebra`, `geometry`, `counting`,
  `probability`, `logic`, `puzzles`, `reasoning`.
- Grade ids: `grade-1`, `grade-2`, `grade-3` (shown as M1–M3, G7–G9 or Y8–Y10, see
  `docs/grades.md`). Levels are `1`–`5`.
- Question files must validate against `content/schema/question.schema.json`.
- Any product or tech choice goes in `docs/decisions.md` (newest first, dated, with the why).
- Keep docs in sync when behaviour changes: rules in `docs/progress-rules.md`, UI in
  `docs/screens.md`.
- Never rewrite an old mock: add a new version and move the old one to `design/mocks/archive/`.

## Claude setup
- Commands: `/add-questions`, `/update-mock`, `/record-decision` (`.claude/commands/`).
- Agents: `question-author`, `math-checker` (`.claude/agents/`).
- Skill: `question-bank` (`.claude/skills/`) holds the question format rules.
- Personal overrides go in `.claude/settings.local.json` (git-ignored).
