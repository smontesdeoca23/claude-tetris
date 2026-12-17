# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas, no dependencies). No `package.json`, build step, linter or tests. The README is in Spanish, and so is the UI text.

## Running

Open `index.html` directly (`open index.html`), or serve statically (`python3 -m http.server 8000`). Reload the browser to see changes.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css`, and `game.js` (all logic, one global script, `'use strict'`, no modules).

- `game.js` keeps all state in top-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`, ...). `init()` resets them, and it is also the restart handler.
- The board is a `ROWS × COLS` matrix. `0` is empty, `1–7` is an index into both `COLORS` and `PIECES` (the same index identifies the piece type and its color).
- Flow: `loop` (requestAnimationFrame) drops the piece when `dropAccum >= dropInterval`, and either moves it or calls `lockPiece()`. `lockPiece()` runs `merge()`, then `clearLines()` (updates lines, score, level and `dropInterval`), then `spawn()`. `spawn()` calls `endGame()` if the new piece collides immediately.
- Input is a single `keydown` listener at the bottom of `game.js`. Soft drop and hard drop add score directly (1 point per row for soft drop, 2 per row for hard drop). Pause cancels the animation frame and restarts `loop` on resume.
- Rotation is `rotateCW` plus `tryRotate`, which tries horizontal kicks `[0, -1, 1, -2, 2]`. Pieces use per-shape square matrices, not SRS tables.

## Gotchas

- `COLS`, `ROWS` and `BLOCK` in `game.js` must match the `width`/`height` attributes of `<canvas id="board">` in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`, currently 300×600). The next-piece canvas is a fixed 120×120 with a 4×4 grid of 30px cells.
- `index.html` references element IDs (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`) that `game.js` looks up at load. Renaming one without the other breaks the script at startup.
