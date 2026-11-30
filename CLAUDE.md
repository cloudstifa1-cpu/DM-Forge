# DM Forge — rules and map for Claude

Read this first in any new chat. Update "Done" and "Next" at the end of every work session.
Raven works from an Android phone (2 GB RAM, Android 12) by voice and doesn't write code. Claude writes, tests, pushes.

## What it is
DM Forge: A Progressive Web App (PWA) dungeon master toolkit for tabletop RPG. Built for mobile-first use on low-end Android phones. Works fully offline after first load.

## Rules
- Add features, never remove existing ones (unless Raven says so).
- Every feature gets tests.
- Edit only the parts that need changing; don't reread whole files.
- Text bright and high contrast.
- Built-in AI assistant in every app.
- Avoid passwords; no paid services without warning Raven first with the cost.
- This repo is public on purpose. Don't make it private.

## How builds work
Push to `main` → GitHub Actions runs the checks (`.github/basic_checks.py` + `node --test tests/*.test.js`).
Run `python3 .github/basic_checks.py` before pushing.

## More detail
- `README.md` (features and status)

## Done
- See README / blueprint files.

## Next
- (Raven to fill in)
