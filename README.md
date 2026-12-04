<div align="center">

# cheeseByte

**A complete Dots and Boxes game with a CPU — packed into 1,005 bytes.**

Normal CPU · 😈 Hard mode · 5 × 5 board · Offline · One HTML file

[Download the game](https://github.com/reathloo/cheeseByte/releases/latest/download/cheeseByte.html) · [Packed HTML](cheeseByte.html) · [Editable source](cheeseByte.source.html)

</div>

<p align="center">
  <img src="docs/screenshots/game-start.png" alt="A new cheeseByte round" width="46%">
  <img src="docs/screenshots/game-over.png" alt="A finished cheeseByte game" width="46%">
</p>

## A lot of game in 1 KB

- **Two CPU modes.** Normal mode mixes strategy with randomness; 😈 mode always chooses the best move found by the built-in heuristic.
- **Polished game feel.** The CPU pauses before moving, free lines preview on hover, and the dark canvas keeps gold and red boxes easy to read.
- **A fresh opening.** Every round begins with one random neutral line.
- **Zero setup.** Download one HTML file, open it, and play offline.

## Play

You are **gold**; the CPU is **red**. Click between adjacent dots. Closing a box scores a point and gives you another turn.

Toggle **😈** for hard mode. Press **⟳** for a new round. The higher score wins.

## Byte budget

`cheeseByte.html` is **1,005 bytes** — CPU, hard mode, scoring, canvas UI, and all. That leaves 19 bytes below the 1 KiB limit.

The editable [source](cheeseByte.source.html) is packed with RegPack 5.0.1. The game has no runtime dependencies.
