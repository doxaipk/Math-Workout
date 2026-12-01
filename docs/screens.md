# Screens

The app is one page with two tabs at the bottom (icons only): **Home** and **Settings**.
Tests and pickers open as a bottom sheet over the current tab.
Reference: [`design/mocks/mock-v19.html`](../design/mocks/mock-v19.html).

## Choose user
Not in the mock yet. Pick or add a profile when the browser has more than one user.

## Header
Dumbbell logo on the left, current user's name on the right.

## Home
One dark "equalizer" panel with 9 rows, one per subject:
- Subject icon (name shown as a tooltip)
- Horizontal segmented LED bar: 20 segments, green, yellow from 60%, red for the last 4, glowing when lit
- Grade code for the profile's school system (e.g. `M2`), with 5 blue glowing dots for the level

Tap a row to open a test.

## Test (bottom sheet)
- Header: icon, subject name, "M2 · Level 3 of 5", the subject's LED bar
- Card: "QUESTION n / 5 · easier | at your level | harder", then the question
- Answer: 4 choice buttons, or a number field with Check
- Feedback line, then Next (or "See result" after question 5)
- "Stop" closes the test (progress so far is kept)

## Result (bottom sheet)
Title: "Grade up! Now M3", "Down to M1", "Level up! Now Level 4", "Down to Level 2" or
"Test complete". Subtitle: "n of 5 correct · bar went up/down". Button: Done.

## Settings
- **You:** Name, School system, Starting grade
- **App:** Theme (Light, Dark; default Light), Export progress (JSON), Reset progress (confirm)
