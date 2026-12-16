# Contributing to Reseller Kit

Thanks for helping! You don't need to be a programmer. Many of the best contributions here are plain-English skill improvements from people who resell.

## Ways to help

- **Improve a skill.** Skills are just Markdown files (`skills/<name>/SKILL.md`). If Claude gives a bad title, wrong condition grade or weak pricing advice, fix the instructions.
- **Add a skill.** Ideas: cross-listing helper, bundle/lot builder, sourcing trip planner, photo checklist, return/dispute helper, sales-tax-by-state notes (with sources).
- **Add a platform** to `listing-writer` (Vinted, Whatnot, ThredUp, Grailed, Amazon…).
- **Improve the tracker** (`tracker/index.html`, plain HTML + JavaScript, no build step).
- **Report a bug** or request a feature using the issue templates.

## Rules

1. Keep the shared CSV format ([docs/csv-format.md](docs/csv-format.md)) backward compatible. New columns go at the end.
2. Skills must never tell Claude to invent comps, measurements, authenticity or fee rates.
3. The tracker stays a single file with no external libraries or network calls, so it works offline and data never leaves the user's browser.
4. Be kind. Everyone here started as a beginner.

## How to submit

1. Fork the repo and make a branch.
2. Make your change. For tracker changes, open `tracker/index.html` in a browser and click **Load sample data** to test.
3. Open a pull request describing what you changed and why.
