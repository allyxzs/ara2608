# Contributing to ARA 2608 — Seasons Chronicler · Volcanoes

Thanks for helping improve this local-first, trilingual (EN/PT/ES) volcano seasons chronicle agent.

## Principles
- **Local-first:** `index.html` works offline with no account, server, tracking, or external assets.
- **i18n parity:** all user-visible strings and chronicle templates exist in English, Portuguese (pt-BR), and Spanish, with identical dates and numbers.
- **Observation before interpretation:** dated, credited observations; seasonal comparisons cite evidence and avoid climate claims from a single season.
- **Safety and consent:** observe only from safe, permitted places outside exclusion zones; credit local observers and obtain consent for community stories.
- **Specific content:** snowline, meltwater, rainy-season lahar watch, ash-soil farming, and revegetation guidance stay concrete for the Seasons Chronicler role and Volcanoes theme.

## Before you commit
1. Open `index.html` and switch through EN / PT / ES.
2. Run:

   ```bash
   node tests/run.mjs
   ```

   CI runs the same command on push and pull requests.
3. Keep `docs/guide.md` and `examples/scenarios.md` in three-language parity.

## Commits and issues
Short imperative messages, focused commits, `CHANGELOG.md` for user-visible changes, and test results in pull requests. Issues include place, season, language, browser, and reproduction steps.
