# Content

The question bank, kept as data so questions can be added and reviewed without touching app code.

- `schema/question.schema.json`: the format every question file must follow
- `questions/<subject>/<grade>/level-<n>.json`: the questions (9 subjects × 3 grades × 5 levels)
- `generators/`: rules for questions whose numbers change each time

Why data files: see "Question bank as data" in [`../docs/decisions.md`](../docs/decisions.md).
Full format and writing rules: [`../docs/question-bank.md`](../docs/question-bank.md).

Example: [`questions/arithmetic/grade-1/level-1.json`](questions/arithmetic/grade-1/level-1.json).
The other subject folders are empty for now.
