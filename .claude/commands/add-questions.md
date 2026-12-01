---
description: Add questions to the question bank for one subject, grade and level
argument-hint: <subject> <grade-1|grade-2|grade-3> <level 1-5> [count]
---

Add questions to the Math WorkOut! question bank.

Arguments: $ARGUMENTS (subject, grade, level, and optionally how many; default 10).

1. Use the `question-bank` skill for the file format and writing rules.
2. Open `content/questions/<subject>/<grade>/level-<n>.json`. Create it (and the grade folder) if
   it does not exist, using the file wrapper from `content/schema/question.schema.json`.
3. Read the existing questions in that file and the levels next to it, so new ones are not
   duplicates and the difficulty fits between the level below and the level above.
4. Write the new questions. Give each a unique id: `<subject>-<grade>-l<n>-<3-digit number>`.
5. Hand the new questions to the `math-checker` agent. Fix anything it flags.
6. Check the file is valid JSON (`python3 -m json.tool <file>`).
7. Report how many questions were added and the file path.
