# Opal

Headless behavioral primitives, structural CSS, and a minimal semantic token contract for Josh Mateo's personal sites (`joshmateo.com`, `onstandby.design`, and future builds).

- **Zero theme, zero accent, zero visual opinion:** Sites own 100% of color, typography, surfaces, and editorial expression. Opal only writes `data-*`, `aria-*`, `role`, `hidden`, `inert`, `tabindex`, and `disabled` (on created rail buttons).
- **Zero runtime dependencies, zero build step:** Plain standard ES modules (`primitives/<name>/<name>.js`), a single `@layer opal` stylesheet (`structural.css`), and standard CSS custom properties (`contract.json`).
- **Agent-first entry point:** [`OPAL.md`](OPAL.md) is auto-generated from [`manifest.json`](manifest.json) and stays under 200 lines.

## Install / Sync in a Consuming Site

Vendor a pinned release tag directly into a site's `opal/` directory (zero npm registry, zero `node_modules` required, verified by SHA-256 checksum in `opal/.upstream.json`):

```bash
# Bootstrap into a new site (or update an existing site to a new tag)
node opal/tools/sync.mjs v0.1.0

# Verify zero local drift in CI
node opal/tools/sync.mjs --check
```

## Primitives (`v0.1.0`)

| Primitive | Root Hook | Module |
| --- | --- | --- |
| `toggle-group` | `[data-opal="toggle-group"]` | `opal/primitives/toggle-group/toggle-group.js` |
| `carousel-rail` | `[data-carousel="rail"]` | `opal/primitives/carousel-rail/carousel-rail.js` |
| `dialog` | `dialog[data-opal="dialog"]` | `opal/primitives/dialog/dialog.js` |
| `theme-toggle` | `[data-opal="theme-toggle"]` | `opal/primitives/theme-toggle/theme-toggle.js` |

## Contract & CLI Tools

Consuming sites declare `@layer opal` first and define the 8 required semantic tokens in [`contract.json`](contract.json) (`--bg`, `--bg-elevated`, `--ink`, `--ink-secondary`, `--ink-muted`, `--line`, `--line-strong`, `--focus-ring`):

```bash
# Warn in dev, fail when CI=true or --strict
node opal/tools/contract-check.mjs dist/styles/main.css

# Verify zero local drift against upstream release tag
node opal/tools/sync.mjs --check

# Verify headless boundary on opal source
npm run lint

# Full check (unit tests, headless lint, OPAL.md sync, Playwright + Axe)
npm run check
```

See [`OPAL.md`](OPAL.md) for the complete attribute, keyboard, event, and graduation contract.
