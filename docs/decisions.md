# Decisions

Newest first. Don't delete old entries; mark them "Superseded by …".

Template:
```
## YYYY-MM-DD: Title
**Decision:** …
**Why:** …
**Considered:** …
```

## 2026-12-01: Theme is Light or Dark only
**Decision:** Settings offers two themes, Light and Dark (default Light). No "System" option.
**Why:** The person asked to keep only Light and Dark.
**Considered:** Following the device theme with a System option (dropped).

## 2026-12-01: Repository layout
**Decision:** Stack-agnostic folders: `app/`, `backend/`, `content/`, `design/`, `docs/`,
`scripts/`, `tests/`, plus Claude Code setup in `CLAUDE.md` and `.claude/`.
**Why:** No stack is chosen yet; the layout should hold any stack without moving content or docs.
**Considered:** Scaffolding a framework now (rejected: no stack chosen).

## 2026-12-01: Question bank as data
**Decision:** Questions are JSON files per subject × grade × level, validated by a JSON Schema,
with optional generator references for changing numbers.
**Why:** Editable without code, works offline and with a future backend, easy to review.
**Considered:** Questions only as code generators (harder to review, needs a stack);
a database only (needs a backend first).

## 2026-12-01: Tech stack and framework
**Decision:** Not chosen yet. Until then, plain HTML, CSS and JavaScript with no build step.
**Why:** Prototype stage; mocks are single HTML files.

## 2026-12-01: Backend
**Decision:** A cloud backend is planned; provider not chosen. The app stays local-first:
progress is saved on the device and the app works without a server.
**Why:** Keep the prototype simple and shareable as a link, while leaving room for accounts and sync.

## 2026-12-01: Delivery
**Decision:** No GitHub Actions or other CI for now. Push straight to `main`.
**Why:** Owner's preference at the prototype stage.

## Hosting and sharing
Open: shared as a simple link that opens in any browser; host not chosen.
