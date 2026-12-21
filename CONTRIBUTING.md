# Contributing to ARA 2694 · Landscape Guide · Horizons

Thanks for helping read the landscape. This project is **local-first**: one static `index.html`, no backend, no tracking, no network calls, and all favorites, notes, and quiz progress stay in the visitor's own browser.

## Ground rules

1. **Local-first stays.** Never add analytics, remote fonts, CDNs, or APIs. New features must work offline from a plain file and from GitHub Pages.
2. **i18n parity.** Every user-visible string exists in English, Portuguese (pt-BR), and Spanish with the same keys. If you add a fact, quiz question, or label in one language, add it in all three in the same change.
3. **Landscape honesty.** Separate observation from interpretation, mark distances as estimates shaped by haze and refraction, and never present access, trail, or hazard information as verified unless you checked it locally and say when.
4. **Accessibility and safety.** Keep contrast high, targets large, and every control reachable by keyboard; guiding content must include turnaround, water, light, and leave-no-trace considerations.

## Before you commit

Run the test suite:

```bash
node tests/run.mjs
```

It must pass cleanly. The tests check the horizon formulas, the trilingual content, and the local-first guarantees.

## Good contributions

- New landscape facts with a source you can cite in the commit message.
- Clearer explanations of skyline grammar, watersheds, terraces, or atmospheric perspective.
- Scenario write-ups in `examples/` following the existing EN + PT/ES summary format.
- Accessibility and wording fixes in any of the three languages.

## Commit style

Small, focused commits with imperative English messages, for example `Add terrace fact in three languages`. One topic per commit keeps history readable and contributions countable.
