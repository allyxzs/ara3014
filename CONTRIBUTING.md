# Contributing to ARA 3014 — Fantasy Guide · Fairies

Thanks for helping the Fantasy Guide plan safer, kinder journeys through fairy realms. This is a small, local-first, trilingual (EN/PT/ES) dreams & fantasy agent: a single `index.html`, documentation, and a Node test script. There is no build step and no backend.

## Getting started
1. Open `index.html` directly in a browser, or serve the folder with any static server.
2. Read `docs/guide.md` for the guide workflow and `examples/scenarios.md` for worked examples.
3. Run the tests before and after your change:

```bash
node tests/run.mjs
```

CI runs the same command on every push and pull request (Node 20, `.github/workflows/ci.yml`).

## i18n parity (EN/PT/ES)
- Every user-visible string must exist in English, Português and Español — never add a string in only one language.
- Keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync, and mirror guide changes across its three sections.
- Prefer natural, idiomatic translations over word-for-word ones; greetings and warnings should sound like a guide speaking, in each tongue.

## Local-first principles
- No accounts, no analytics, no network calls for core features.
- Itineraries are saved only in the visitor's browser; export/copy happens only by explicit user action.
- Do not add trackers, remote fonts or third-party scripts.

## Pull requests
- Keep changes focused: one fix or one feature per pull request.
- Update `CHANGELOG.md`, and the guide/scenarios when behaviour changes.
- Make sure `node tests/run.mjs` passes and the page works opened from disk (`file://`) as well as from GitHub Pages.
