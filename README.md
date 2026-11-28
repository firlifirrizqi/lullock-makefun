# Lullock — the bedtime puzzle that dims you to sleep

[![make.fun](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)
[![rank](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95/firlifirrizqi/lullock-makefun/rank.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)
[![reward](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95/firlifirrizqi/lullock-makefun/reward.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)

A complete, original, playable web app for the [Lullock bounty](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95) on make.fun.

## What it is

One slow rotating puzzle, built to wind an adult down for sleep. There is no
score, no timer, no fail state and no fast action — only a crescent moon, a
star, and a night that gets darker and quieter as you play.

A session has three phases — **Dusk**, **Nightfall**, **Deep night**:

1. A crescent piece drifts slowly around a moon dial, about one turn every
   couple of minutes. Drag it (or nudge it with the ← / → arrow keys) to guide
   it onto the star.
2. Each time the crescent meets the star, a soft chime sounds, the scene dims
   a little further, the stars thin out, and the low ambient hum gets quieter.
3. After the third alignment the dial fades away and the session closes on a
   short breathing cue: three slow breaths with a glowing orb — 4 seconds in,
   7 seconds out — then a quiet "Goodnight."

## How to open it

No install, no network, no build step. Open `index.html` in desktop Chrome
(or any modern desktop browser) — double-click it, or serve the folder with
any static server. Sound is generated live with the Web Audio API, so there
are no audio files to download; it starts only when you press
"Begin the wind-down".

## Files

- `index.html` — the whole app: markup, styling and script in one file.
- `LICENSE` — MIT.

## Notes

- The drift slows a little more with every phase, and the dimming and
  quieting build smoothly over the whole session rather than jumping.
- Respects `prefers-reduced-motion` (slower drift, shorter transitions).
- Keyboard accessible: ← / → nudge the crescent; the dial is labelled for
  screen readers.
