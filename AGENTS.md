# Opal Agent Guide

Read [`OPAL.md`](OPAL.md) first — it is the auto-generated (<200-line) specification for every primitive, attribute contract, token floor, and rule.

## Non-Negotiables
1. **Headless boundary:** Never write visual CSS (colors, fonts, radii, shadows, filters, or class selectors other than `.sr-only`) and never write `class`, `style`, `innerHTML`, `localStorage`, or `fetch` inside `primitives/**` or `structural.css`. Verified by `npm run lint`.
2. **Token floor:** `structural.css` may only read tokens declared in [`contract.json`](contract.json). Opal has no theme and no accent.
3. **Manifest parity:** Whenever a primitive, attribute, event, or rule changes, update [`manifest.json`](manifest.json) and run `npm run doc` (verified by `npm run doc:check`).
4. **Verification:** Run `npm run check` (unit tests + headless lint + `OPAL.md` sync + Playwright keyboard/ARIA/Axe fixtures) before tagging or opening a PR.
