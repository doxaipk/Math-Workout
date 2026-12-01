---
name: question-bank
description: Format and writing rules for Math WorkOut! question files in content/questions. Use when reading, adding, editing or reviewing questions or generators.
---

# Question bank

Questions are data, not code. One file per subject × grade × level:

```
content/questions/<subject>/<grade>/level-<n>.json
```

- `<subject>`: arithmetic, number-theory, algebra, geometry, counting, probability, logic,
  puzzles, reasoning
- `<grade>`: grade-1, grade-2, grade-3 (Thailand M1–M3 = US G7–G9 = UK Y8–Y10)
- `<n>`: 1–5

Every file must validate against `content/schema/question.schema.json`.
See `content/questions/arithmetic/grade-1/level-1.json` for a complete example.

## File shape

```json
{
  "subject": "arithmetic",
  "grade": "grade-1",
  "level": 1,
  "questions": [ ... ]
}
```

## A fixed question

| Field | Required | Notes |
|-------|----------|-------|
| `id` | yes | `<subject>-<grade>-l<n>-<3 digits>`, unique, never reused |
| `type` | yes | `choice` (pick one of 2–4) or `number` (type a number) |
| `prompt` | yes | Plain text, short, Unicode math symbols |
| `choices` | `choice` only | 2–4 strings, one equals `answer` |
| `answer` | yes | String. For `number`, the simplest form (`"3/4"`, `"-2"`, `"0.5"`) |
| `accept` | no | Other accepted answers, e.g. `["0.75"]` for `"3/4"` |
| `explanation` | no | One line, shown after a wrong answer |
| `tags` | no | Topic tags, e.g. `["fractions"]` |

## A generated question

For drills where numbers should change every time, use a generator reference instead of a
fixed prompt:

```json
{ "id": "arithmetic-grade-1-l1-020", "generator": "add-fractions", "params": { "maxDen": 10 } }
```

The generator name must be described in `content/generators/README.md`.

## How a test picks questions

A 5-question test asks easier, at your level, harder, at your level, harder.
"Easier" draws from the level below, "harder" from the level above (crossing into the
neighbouring grade at the ends). So every level needs enough questions on its own, and
neighbouring levels must clearly differ in difficulty.

## Writing rules
- One correct answer only. Avoid trick wording.
- Fits on a phone screen without scrolling.
- English only, metric units.
- No pictures yet: geometry must be solvable from words alone.
- Original wording; don't copy published problems.
