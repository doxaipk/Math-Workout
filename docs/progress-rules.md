# Progress rules

As built in [`mock-v18.html`](../design/mocks/mock-v18.html). Each subject has its own grade,
level and bar.

## Position
- **Grade:** 1–3 (shown per school system, see [grades.md](grades.md))
- **Level:** 1–5 within a grade (5 dots)
- **Bar:** 0–100% within a level
- New profile: every subject starts at the chosen starting grade, level 1, bar 25%.

## A test
5 questions, in this order of difficulty: easier, at your level, harder, at your level, harder.

| Question | Right | Wrong |
|----------|-------|-------|
| Easier | +8% | −16% |
| At your level | +15% | −10% |
| Harder | +24% | −5% |

Harder questions gain more; easier ones cost more when missed. The bar updates after each
answer, so stopping early keeps what was earned.

## Moving up and down
- Bar reaches 100% → **level up**, bar restarts at 25%.
- Level up from level 5 → **next grade**, level 1.
- Bar reaches 0% → **level down**, bar restarts at 75%.
- Level down from level 1 → **previous grade**, level 5.
- Top (grade 3, level 5) caps at 100%. Bottom (grade 1, level 1) floors at 0%.

## Open questions
- How "easier" and "harder" questions are chosen. Current proposal: from the level below and
  above (see [question-bank.md](question-bank.md)).
