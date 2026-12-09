# OpenKolam (Kolam Harness)

[![CI](https://github.com/LogicIncZo/OpenKolam/actions/workflows/ci.yml/badge.svg)](https://github.com/LogicIncZo/OpenKolam/actions/workflows/ci.yml)
[![App on GitHub Pages](https://img.shields.io/badge/app-github%20pages-e8b04b)](https://logicinczo.github.io/OpenKolam/)
[![License: MIT](https://img.shields.io/badge/license-MIT-7ec8a9)](LICENSE)
[![powered by dotkolam](https://img.shields.io/badge/powered%20by-%40logicinczo%2Fdotkolam-b9a88f)](https://github.com/LogicIncZo/dotkolam)

**Run it**: [Kolam Harness in the browser](https://logicinczo.github.io/OpenKolam/) (fully offline once loaded)

**OpenKolam** is the Kolam Harness: an offline **infinite-canvas web app** for
rule-bound **sikku kolam**. The kolam model itself — grid, gates, trace,
validator, generator, prompt parser, renderer — comes from the
[`@logicinczo/dotkolam`](https://github.com/LogicIncZo/dotkolam) package
(Kolam-JSON spec + reference implementation, published on GitHub Packages);
this repo is the app around it.

## Features

- **Infinite canvas**: pan (drag or `H`/space), zoom (wheel), zoom-to-fit
  (`Z`); kolams are world objects with exact undo/redo for every operation.
- **Idea → Prompt → Draw**: type e.g. `15 pulli dense sikku kolam, 4-fold,
  seed pongal`; the deterministic parser reads grid shape (incl. Tamil
  conventions like `7-1`), symmetry, density, one-stroke vs multi-loop, seed
  and motifs, generates, and places the kolam with a live draw-in animation.
- **Native drawing tools** (tldraw-style, kolam primitives first):

  | tool | key | what it does |
  |---|---|---|
  | Select | `V` | click / shift-click / marquee multi-select of kolams **and ink**; drag to move them together with alignment snapping guides (ink moves as a whole stroke, undoable); floating mini-toolbar (rotate, mirror, duplicate, raise/lower, delete); Ctrl+C/Ctrl+V |
  | Pan | `H` | drag to pan (space holds it temporarily, middle-drag pans in any tool) |
  | Pulli | `G` | click to place one pulli (grows a draft's lattice, keeps it stationary), drag to sow a rect or diamond dot grid — hand-drawn kolams are just kolams with a `custom` grid |
  | Gate pen | `P` | sweep through channels between pulli to flip gates **live** — the sikku curve re-traces as you draw and the badge counts loops (flip / paint-open / paint-closed modes) |
  | Ink | `I` | freehand rice-flour decorations; pure scene ornament, never enters the kolam model |
  | Eraser | `E` | sweep to erase: drafts lose pulli one by one, generated kolams go whole, strokes vanish |

  Ink strokes can be selected, moved, and deleted like kolams, while staying
  pure scene decoration that never enters a KolamDoc.

  Every gesture is a data command with an exact inverse — you cannot break
  the traditional rules, because every gate configuration is a valid kolam
  by the permutation model, and all edits round-trip through the dotkolam
  bridge (`sysFromDoc → mutate → docFromSys`).
- **Persistence**: autosaves to the browser; save/load `.harness.json`
  scenes; import Kolam-JSON; export per-kolam JSON/SVG/PNG or the whole
  canvas (kolams + ink) as SVG.

## Quick start

```bash
npm install
npm run serve      # → http://127.0.0.1:4173/app/
```

No registry auth needed: the `@logicinczo/dotkolam` dependency resolves as a
**git dependency** on the public
[dotkolam](https://github.com/LogicIncZo/dotkolam) repo (SHA-pinned in
`package.json`; npm runs its `prepare` build on install). The same package is
also published to GitHub Packages
([`@logicinczo/dotkolam`](https://github.com/LogicIncZo/dotkolam/pkgs/npm/%40logicinczo%2Fdotkolam))
for registry-style installs.

Development:

```bash
npm run build      # tsc typecheck (src/ + app/ + test/) + esbuild bundle → app/bundle.js
npm test           # P8 harness laws: exact undo/redo, round-trips, NaN-free camera
```

**Deploy previews per PR**: every pull request builds the app and publishes
it to `https://logicinczo.github.io/OpenKolam/preview/pr-<N>/` (a bot comment
links it; removed when the PR closes). Production (the site root) deploys
from `main` via the same `gh-pages` branch — previews never touch it.

## Architecture

```
ROADMAP.md            release roadmap (v0.0.1 baseline → milestones)
app/main.ts           DOM app: canvas, tools, prompt form, inspector, persistence
app/index.html        static chrome (bundle loaded relatively — deployable anywhere)
src/harness/scene.ts  scene model: kolams on the canvas, camera, placement (pure data, no DOM)
src/harness/commands.ts  command algebra with exact inverse (undo/redo)
test/harness.test.ts  P8 law suite (uses dotkolam's generator/validator as oracles)
```

Every scene command is data with an exact inverse, and kolam validity is
invariant under every command — the UI cannot produce an invalid kolam
(verified by the P8 property tests against `dotkolam`'s validator).

## License

MIT. The Kolam-JSON specification and docs live in
[dotkolam](https://github.com/LogicIncZo/dotkolam) (code MIT, docs CC-BY-4.0).
Traditional art form belongs to its practitioners — these projects only
formalize a respectful computational model of it.
