# Contributing to ARA 2858 — Time Chronicler · Inventions

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** chronicles stay on the user's device. No accounts, trackers, analytics, or server dependencies without discussion.
- **Dated evidence:** every chronology entry needs a dated source; mark circa and disputed dates, verify anniversaries from primary records.
- **i18n parity:** every user-facing string and document section in English, Português (pt-BR), and Español, with local date conventions.
- **Accessibility:** keyboard navigation, ordered headings, captioned timeline tables, alt text.

## Development
1. Open `index.html` directly — no build step.
2. Keep the single-page, offline-friendly design.
3. Run tests:

```bash
node tests/run.mjs
```

4. Check all three languages and mobile width.
5. Update `CHANGELOG.md`, `docs/guide.md`, `examples/scenarios.md` (EN/PT/ES) when behaviour changes.

## Pull requests
Clear title, sources for content changes, small topical commits, `node tests/run.mjs` passing, CI green.
