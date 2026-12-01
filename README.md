# Math WorkOut!

A math training app for students, for web and mobile. Prototype stage: planning and mocks.

- **Try the mock:** open [`design/mocks/mock-v18.html`](design/mocks/mock-v18.html) in a browser.
- **What it does:** [`docs/features.md`](docs/features.md)
- **How progress works:** [`docs/progress-rules.md`](docs/progress-rules.md)
- **Decisions so far:** [`docs/decisions.md`](docs/decisions.md)

## Folder structure

```
.
├── CLAUDE.md               Instructions for Claude Code (read first)
├── .claude/                Claude Code setup
│   ├── settings.json       Shared permissions
│   ├── commands/           Slash commands (/add-questions, /update-mock, /record-decision)
│   ├── agents/             Subagents (question-author, math-checker)
│   └── skills/             Skills (question-bank)
├── app/                    The client app (web + mobile), stack not chosen yet
├── backend/                Future cloud backend, provider not chosen yet
├── content/                Question bank, kept as data
│   ├── schema/             JSON Schema for question files
│   ├── questions/          <subject>/<grade>/level-<n>.json
│   └── generators/         Rules for generated questions
├── design/
│   ├── mocks/              Clickable HTML mocks (archive/ holds old ones)
│   ├── prompts/            Prompts used to build the mocks
│   └── references/        Visual references
├── docs/                   Product docs and decisions
├── scripts/                Dev scripts
└── tests/                  Tests
```

Each folder has a README that says what goes in it.
