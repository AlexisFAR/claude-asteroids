# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids-style arcade game in pure HTML5 Canvas + vanilla JS (ES6+, `'use strict'`). No frameworks, no bundler, no dependencies, no build step, no tests, no linter. UI text and code comments are in Spanish — keep new strings/comments consistent with that.

## Running

Open `index.html` directly in a browser, or serve the folder:

```bash
npx serve .   # then visit http://localhost:3000
```

Deployed via GitHub Pages (see README demo link), so `index.html` at the repo root is the entry point.

## Architecture

All game logic lives in `game.js`, loaded by a plain `<script>` tag in `index.html` (fixed 800×600 `<canvas id="canvas">`). Everything is global module-level state; there are no imports.

- **Main loop**: `loop()` via `requestAnimationFrame` computes `dt` in seconds (clamped to 0.05) and calls `update(dt)` then `draw()`. All movement is time-based (`px/s`, `rad/s`), so new speeds/timers should be expressed per second and multiplied by `dt`.
- **Entities**: `Ship`, `Asteroid`, `Bullet`, `Particle` classes, each with `update(dt)` / `draw()` and a `dead` flag. Global arrays (`bullets`, `asteroids`, `particles`) are pruned with `.filter(x => !x.dead)` each frame — mark entities dead rather than splicing.
- **Toroidal space**: positions wrap with `wrap(v, max)` for ship, bullets and asteroids (particles do not wrap).
- **State machine**: `state` is `'playing' | 'dead' | 'gameover'`. `killShip()` decrements lives and enters `'dead'` (2s respawn timer) or `'gameover'`; `update()` branches early on non-playing states. Clearing all asteroids triggers `nextLevel()` (spawns `3 + level` large asteroids away from center via `spawnAsteroids`).
- **Asteroid sizes** are indices 1–3 (small→large) into parallel lookup arrays `RADII`, `SPEEDS`, `POINTS`; `split()` returns two asteroids of `size - 1`.
- **Collisions** are circle-distance checks (`dist`) in `update()`; ship collision uses `a.radius * 0.82` for leniency and is skipped while `ship.invincible > 0` (also drives the blink effect in `Ship.draw`).
- **Input**: `keys[code]` for held keys; `pressed(code)` for edge-triggered presses (consumes the `justPressed` flag). Uses `KeyboardEvent.code` values (`ArrowLeft`, `Space`, ...).

## Notes

- The README still mentions power-ups and a "shooting star" asteroid; those were removed from the code (commit `13e713f`). Don't assume they exist.
