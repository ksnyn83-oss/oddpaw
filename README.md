# 🐾 ODD PAW

**Find the 1 odd animal before time runs out!**
A super cute, instant-play eye game — tap the one animal in the grid that is *slightly* different from all the others.

**Play:** https://ksnyn83-oss.github.io/oddpaw/

## What's in it

- **0 lines of rules** — tap PLAY and go. Grids grow from 3×3 → 4×4 → 5×5 → 6×6 → 7×7 as you level up.
- **8 hand-drawn SVG animals** — cat, shiba, bunny, panda, bear, frog, penguin, chick — each with 14–19 subtly different "odd" traits (sunglasses, wink, tongue out, nose color, crown, bow, folded ear, one missing cheek blush, angry brows, missing whisker, mouth change, tiny fang, eye-glint shift, 6° head tilt…).
- **Fair for color-blind players** — most traits are shape / expression changes, not color.
- **Juicy feedback** — touch particles (hearts, stars, paws), `+3s` time bonus, `COMBO x3!` pop, a golden ring that points out the odd one when time runs out, and a chunky *pop!* sound that climbs with your combo.
- **SFX only, no background music** — synthesized live with the Web Audio API (works on iOS Safari), with a 🔊/🔇 toggle.
- **Beat your friend (`?vs=` battles)** — the result screen gives you a **Challenge Friend** link (`?vs=14`). When a friend opens it, a *"A friend hit Lv.14 — beat it!"* badge appears on the home screen and the result compares your levels.
- **Copy Score** — an emoji share card with your level, percentile rank, average speed, best combo and battle link.
- **Ranks & percentile** — from *Curious Kitten 🐾* to *ODD PAW GOD 🌟* (Lv.14 = Top 3.2% · Hawk Eye 🦅).
- **BEST LV** saved in `localStorage`.
- **Zero external requests** — one self-contained `index.html` with inlined fonts (Fredoka + Nunito Sans) and inline SVG art.

## Stack

Single static HTML file: vanilla JavaScript, CSS, inline SVG sprite, Web Audio API. No backend, no trackers, no network calls.

## Local run

Open `index.html` in any modern browser, or serve the folder:

```
python3 -m http.server 8000
```

## Files

- `index.html` — the whole game
- `README.md` — this file
