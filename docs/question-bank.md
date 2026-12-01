# Question bank

## Recommendation
Store questions as **data files**, not in code:

- One JSON file per subject × grade × level: `content/questions/<subject>/<grade>/level-<n>.json`
  (9 × 3 × 5 = up to 135 files).
- Every file follows one JSON Schema (`content/schema/question.schema.json`), so mistakes are
  caught before they reach students.
- For drills that need fresh numbers, a question can point to a **generator** instead of fixed
  text. Generator specs live in `content/generators/`.

Why:
- Questions can be added, reviewed and fixed without touching app code or picking a stack.
- Works the same with no backend (files ship with the app) and later with a cloud backend
  (the same files can be loaded into a database).
- Easy to review in pull requests and to check with Claude (`/add-questions`, `math-checker`).

## Format
The full field list and writing rules are in
[`.claude/skills/question-bank/SKILL.md`](../.claude/skills/question-bank/SKILL.md).
Example: [`content/questions/arithmetic/grade-1/level-1.json`](../content/questions/arithmetic/grade-1/level-1.json).
