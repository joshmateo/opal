# Opal

Headless behavioral primitives, structural CSS, and a minimal semantic token contract for Josh Mateo's personal sites (`joshmateo.com`, `onstandby.design`, and future builds).

- **Zero theme, zero accent, zero visual opinion:** Sites own 100% of color, typography, surfaces, and editorial expression. Opal only writes `data-*`, `aria-*`, `role`, `hidden`, `inert`, `tabindex`, and `disabled` (on created rail buttons).
- **Zero runtime dependencies, zero build step:** Plain standard ES modules (`primitives/<name>/<name>.js`), a single `@layer opal` stylesheet (`structural.css`), and standard CSS custom properties (`contract.json`).
- **Agent-first entry point:** [`OPAL.md`](OPAL.md) is auto-generated from [`manifest.json`](manifest.json) and stays under 200 lines.

## Install in a Consuming Site

Pin to a release tag via Git URL (no npm registry publishing required):

```json
{
  "dependencies": {
    "@joshmateo/opal": "github:joshmateo/opal#v0.1.0"
  }
}
```

## Primitives (`v0.1.0`)

| Primitive | Root Hook | Export |
| --- | --- | --- |
| `toggle-group` | `[data-opal="toggle-group"]` | `@joshmateo/opal/toggle-group` |
| `carousel-rail` | `[data-carousel="rail"]` | `@joshmateo/opal/carousel-rail` |
| `dialog` | `dialog[data-opal="dialog"]` | `@joshmateo/opal/dialog` |
| `theme-toggle` | `[data-opal="theme-toggle"]` | `@joshmateo/opal/theme-toggle` |

## Contract & CLI Tools

Consuming sites declare `@layer opal` first and define the 8 required semantic tokens in [`contract.json`](contract.json) (`--bg`, `--bg-elevated`, `--ink`, `--ink-secondary`, `--ink-muted`, `--line`, `--line-strong`, `--focus-ring`):

```bash
# Warn in dev, fail when CI=true or --strict
npx opal-contract-check dist/styles/main.css

# Verify headless boundary on opal source
npm run lint

# Full check (unit tests, headless lint, OPAL.md sync, Playwright + Axe)
npm run check
```

See [`OPAL.md`](OPAL.md) for the complete attribute, keyboard, event, and graduation contract.
