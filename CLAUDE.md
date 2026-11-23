# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no `package.json`, no build, lint, or test tooling. UI text and README are in Spanish.

## Running

Open `index.html` directly, or serve statically (e.g. `python -m http.server 8000`) and visit `http://localhost:8000`. There is no test suite; verify changes by playing in the browser.

## Architecture

Three files, with all game logic in `game.js` (a single script loaded by `index.html`, using top-level globals and `'use strict'`):

- **State** lives in module-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`, ...) and is fully reset by `init()`. The restart button just calls `init()`.
- **Board** is a `ROWS × COLS` matrix; `0` = empty, `1–7` = index into `COLORS`/`PIECES` (index 0 is `null` in both so the piece type doubles as the color index).
- **Pieces** are square matrices holding their own type id as cell values; rotation is `rotateCW` (new matrix) and `tryRotate` applies simple wall kicks `[0,-1,1,-2,2]`. The O piece is 2×2 and I is 4×4.
- **Flow**: `loop` (requestAnimationFrame) accumulates `dropAccum` and gravity-steps the piece → `lockPiece` = `merge` → `clearLines` (updates score/level/`dropInterval`) → `spawn` (calls `endGame` if the new piece collides). Keydown handler in `game.js` does input; pause cancels/restarts the rAF loop via `togglePause`.
- **Rendering**: `draw()` redraws the whole main canvas each frame (grid, board, ghost via `ghostY()`, current piece); `drawNext()` renders the preview only on `spawn`. Both use `drawBlock`.

## Gotchas

- Canvas size is hardcoded in `index.html` (`#board` 300×600, `#next-canvas` 120×120). If `COLS`, `ROWS`, or `BLOCK` change in `game.js`, update the canvas `width`/`height` to `COLS*BLOCK` × `ROWS*BLOCK`.
- Scoring: `LINE_SCORES[cleared] * level`; soft drop +1/row, hard drop +2/row. Level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`.
- Overlay (`#overlay`) is shared by pause and game over; toggled via the `hidden` class and the title/score text elements.
