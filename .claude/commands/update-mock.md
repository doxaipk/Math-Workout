---
description: Make a new version of the clickable HTML mock with the requested changes
argument-hint: <what to change>
---

Update the Math WorkOut! mock. Requested change: $ARGUMENTS

1. Find the current mock: the highest `design/mocks/mock-vNN.html`.
2. Copy it to `mock-v<NN+1>.html` and make the change in the new file only.
3. Move the previous version to `design/mocks/archive/`.
4. Keep the mock a single self-contained HTML file: inline CSS and JS, no external
   requests, English only, follows light and dark theme.
5. If the change affects behaviour or layout, update `docs/screens.md` and/or
   `docs/progress-rules.md` to match.
6. Update the "current mock" line in `design/README.md` and the root `README.md`.
7. Summarize what changed between the two versions.
