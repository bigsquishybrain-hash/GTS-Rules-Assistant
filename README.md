# GTS Rules Assistant

A single-page, offline-capable rules assistant for MMP's **Grand Tactical Series** (series rules v2.0c), in the same layout as the ASL, BCS and OCS assistants:
Rules in Play, Pre-Game, Turn Phases, Tables (calculators), Ask, Rules Library and Charts.

- Rules are layered by precedence: house rules & SSRs > scenario > errata > exclusive rules > game optional rules > series v2.0c.
- 8 games: The Devil's Cauldron, No Question of Surrender, Where Eagles Dare, Operation Mercury, The Greatest Day: Sword/Juno/Gold, Race for Bastogne, Strike–Counter Strike, The Greatest Day: Utah Beach (all three scenario books).
- Series v1.1 rules, rules summaries and designer/historical notes are included as notes (context, not rules). Older games' citations of series numbers are flagged †.
- Tables: fire combat (all fire types, modifiers, CRT), TQ/Bravery checks, Command & Dispatch roll, actions by chit, unit status, d10 dice.
- Ask uses Claude: inside the Claude app it uses the app's sampling; on GitHub Pages it uses your own Anthropic API key stored only in your browser.

Text was extracted from the rulebook PDFs. The PDFs are the authority.

Deploy: GitHub Pages from `main`, root. Bump `VERSION` in `sw.js` on each release.
