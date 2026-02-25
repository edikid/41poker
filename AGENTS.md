# AGENTS.md

## Cursor Cloud specific instructions

This is **41poker**, a self-contained JavaScript library for Texas Hold'em poker hand evaluation and simulation. It has zero external service dependencies (no databases, no Docker, no APIs).

### Quick reference

| Task | Command |
|------|---------|
| Install deps | `npm install` |
| Run tests | `npm test` (Jest, 7 suites / 16 tests) |
| Lint | `npx eslint src/` |
| Run examples | `node example/<script>.js` (e.g. `node example/01-deal-card.js`) |

### Non-obvious caveats

- **Webpack build broken on Node >= 18:** The repo pins `webpack-cli@^2` which is incompatible with modern Node.js. Running `npx webpack` will crash. The core library, tests, and all example scripts work fine without the webpack bundle.
- **Pre-existing lint errors:** `npx eslint src/` reports ~5000 errors, almost entirely from auto-generated lookup table files (`src/tables/preflop-hs.js`). These are cosmetic and pre-existing in the repo.
- **`handname` output quirk in `example/01-deal-card.js`:** The example labels all hands as "straight flush" regardless of actual hand rank. This is a known pre-existing issue in the repo and does not affect the hand evaluator's numeric ranking (`handval`), which is correct.
- **No build step required for development:** The library is pure CommonJS; just `require('./src/index.js')` from Node.js.
