# Contributing to ARA 2704 — Habitat Guardian · Birds

Thank you for helping this local-first, trilingual habitat guardian give birds food, water, shelter and quiet — with evidence, not good intentions alone.

## Ways to contribute
- **Correct a fact:** cite a reliable field guide, ecological source or local authority guidance, and name the habitat need that changes (food, water, shelter, nesting structure, disturbance season).
- **Add a fact, species or question:** prefer guidance that is safe and legal for volunteers: timing mowing and pruning outside sensitive seasons, native planting sequences, reducing light and cat predation, keeping distance from nests and colonies. Flag anything needing land-manager or expert approval.
- **Improve wording:** clearer habitat language, better local bird and plant names, or a correction in EN, PT or ES.
- **Report a bug:** browser, language, search term or quiz step, expected versus actual. Never include precise nest, roost, burrow or colony locations.

## Run it locally
Open `index.html` in a modern browser. No build step, dependencies or server.

## Run the tests
```bash
node tests/run.mjs
```
Use Node 20, as CI does. Tests must pass before and after your change; when adding facts, species or questions, update test expectations in the same pull request so counts and language parity remain verified.

## i18n rules: EN/PT/ES parity
- Every user-visible string, field fact and quiz question exists in English, Portuguese and Spanish; no language falls back to another.
- Change all three versions in the same commit, keeping measurements, seasons and species meaning identical while adapting local names naturally.
- Update `README.md`, `README.pt-BR.md` and `README.es.md` together when behaviour changes, and mirror `docs/guide.md` across its EN/PT/ES sections.
- Verify search finds each fact from habitat vocabulary in every language.

## Local-first principles
- No accounts, tracking, analytics, network calls or external runtime assets.
- Preferences live only in `localStorage` under the `ara2704:` namespace; never store sensitive wildlife locations.
- The page must work offline from a single `index.html` and degrade gracefully without storage.
- Precaution over action: when guidance could disturb breeding birds or protected habitat, say so and point to local experts and rules.

## Pull requests
One topic per pull request. Describe the habitat scenario improved, state your testing (`node tests/run.mjs` plus manual EN/PT/ES checks), and cite sources. Contributions are licensed under the repository's MIT license.
