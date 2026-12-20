# Contributing to ARA 2782 — Wildlife Chronicler · Cats

Thanks for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent.

## Before you start
- Open `index.html` locally; no build step, account or network access is needed.
- Keep the local-first promise: no trackers, remote fonts, analytics or uploads of chronicle entries or locations.
- Preserve i18n parity: strings and docs change in English, Portuguese and Spanish with identical fields.

## Tests
Run before every pull request:

```bash
node tests/run.mjs
```

All checks must pass. New chronicle fields (voices, effort, individual ID) need coverage in all three languages.

## Pull requests
1. One topic per pull request, described as a chronicler would verify it.
2. Update `CHANGELOG.md`, and `docs/guide.md` / `examples/scenarios.md` (EN/PT/ES) when behaviour changes.
3. Fictional examples only; never commit real den, kill-site or camera locations, or people's words without permission.

## Chronicle standards
- Separate fact from interpretation, date every entry, and mark uncertainty plainly.
- Credit local voices and preserve local names for cats and places.
