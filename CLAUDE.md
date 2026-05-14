# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This repository contains a single-file web app: `tictactoe.html` — a two-player Tic Tac Toe game (X vs O, local play) with a persistent scoreboard.

## Running

Open directly in any browser — no build step, no dependencies:

```
open tictactoe.html
```

## Architecture

Everything lives in one file (`tictactoe.html`): inline CSS in `<style>`, game logic in a `<script>` block at the bottom.

Key state:
- `board` — 9-element array of `''`, `'X'`, or `'O'`
- `current` — whose turn it is (`'X'` or `'O'`)
- `scores` — `{ X, O, D }` object, persists across rounds (not across page reloads)

Win detection loops `WINS` (8 hardcoded triplets) after every move. `init()` resets the board without clearing scores.
