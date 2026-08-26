# LIFE — Unbounded Field

Conway's Game of Life (B3/S23) on a borderless grid, running in the browser.
No build step, no dependencies — open `index.html` and it runs.

Unlike the usual fixed-array implementation, the world here has no edges. Live
cells are stored sparsely, so a glider genuinely travels outward forever and the
camera can zoom out to follow a pattern as it grows.

## Running it

```
# any static server works; from this directory:
python -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly via `file://` also works.

Tests (no test runner needed):

```
node tests/engine.test.js
```

They cover the rule itself (blinker period, still life, glider translation),
negative coordinates, bounding boxes, save/restore round-trips, and unbounded
growth from a Gosper gun.

## The rule

Every tick, each cell looks at its 8 neighbours:

- **Alive** → survives on 2 or 3 live neighbours, otherwise dies.
- **Dead** → becomes alive on exactly 3 live neighbours.

No memory, no randomness, no goals. Everything you see — still lifes,
oscillators, gliders, guns that emit a new glider every 30 ticks — falls out of
those two lines.

## Files

| File | What it is |
| --- | --- |
| `life.js` | The engine. `LifeEngine` + the built-in pattern library. No DOM access, so it also runs under Node. |
| `ui.js` | Canvas renderer, camera, tools, seeding, and the archive. |
| `index.html` | Layout and controls. |
| `styles.css` | Styling. |
| `tests/engine.test.js` | Engine tests. |
| `note` | Background notes on the rule and on external tools (Golly, apgsearch, Catagolue). |
| `*.json` | Archived runs — see below. |

## How the engine works

Live cells live in a `Set` of packed integer keys rather than a 2D array, so
memory tracks population instead of world size. Coordinates are capped at
±2²⁰ (a ~2-million-cell-wide universe) so that `(x + LIMIT) * SPAN + (y + LIMIT)`
stays exactly representable in a float64.

`step()` builds a neighbour-count map by having each live cell increment its 8
neighbours, then keeps every key with count 3, or count 2 if it was already
alive. Cost is proportional to the number of live cells, not to the area they
cover.

## Controls

**Transport** — Start/Stop (or `space`), Step, Clear. The speed slider is
exponential, roughly 0.5 to 500 generations/second; pushed all the way right it
switches to MAX, which runs as many generations as fit in a ~28 ms frame budget.
The `Speed` stat shows what was actually achieved.

**View** — zoom buttons, `Fit` to frame the current pattern, and `Follow growth`,
which continuously eases the camera toward the live bounding box so an expanding
pattern stays in frame. `Extent box` draws the dashed bounding box and its
dimensions. Wheel zooms toward the cursor; the world point under the pointer
stays put.

**Tools** — Draw, Erase, Pan (middle-drag pans regardless of tool). Strokes are
interpolated between pointer events, so drawing fast doesn't leave gaps.

**Seeding** — place a library pattern (glider, blinker, R-pentomino, acorn,
Gosper glider gun, pulsar) at the view centre, or sow a random soup of a given
size and density.

## Archive format

`Save` writes to `localStorage` under `gol.saves.v1`; `Export` downloads the same
object as JSON. Saved runs are resumable — the generation counter is preserved,
and evolution continues bit-identically from where it stopped.

```json
{
  "format": "life-state",
  "version": 1,
  "rule": "B3/S23",
  "name": "static_state_1",
  "savedAt": "2026-07-14T00:03:33.000Z",
  "generation": 6968,
  "cells": [[x, y], ...]
}
```

The JSON files checked in here are runs worth resuming — a couple of settled
static states, one field with internal activity throwing off escapers, and one
dense configuration that stays internally stable while leaking a few gliders.
Import any of them with the `Import` button.

Since the archive is a plain list of coordinates, files scale with population,
not with how far the pattern has spread. `localStorage` will eventually fill up;
when it does, the app says so and you should use `Export` instead.
