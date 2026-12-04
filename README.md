# cheeseByte

**Dots and Boxes against a CPU, in about 1 KiB of HTML.** One file contains the game, its opponent, and the entire visual interface.

[View the packed game](cheeseByte.html) · [View the editable source](cheeseByte.source.html) · [Download the latest release](https://github.com/reathloo/cheeseByte/releases/latest/download/cheeseByte.html)

## Play

Download `cheeseByte.html` and open it in a browser. No installation or server is needed; it also works offline.

Each game opens with one randomly drawn neutral line; it scores no point and you still move first. Move over an available line on your turn to preview it, then click to draw it. Occupied lines and CPU moves are not highlighted. Complete a box to score a point and take another turn. Your boxes are **gold**, the CPU's are **red**. The CPU pauses briefly before each move, including extra turns after a capture. Enable **😈 mode** for deterministic best-move selection after the random opening; the **⟳** button below the board starts another game. The final **🏆 WIN** or **💀 LOSS** appears above the score without moving the board.

## How it fits

- **One board array:** An 11 × 11 grid maps all 36 dots, 60 possible lines, and 25 boxes. Its occupied-line and box-owner entries also serve as the game state.
- **A random opening:** One of the 60 lines is occupied without awarding a point, so every round starts from a slightly different position.
- **One move routine:** It checks the boxes on both sides of a new line, awards up to two points, and handles the extra turn after a capture.
- **A compact CPU:** It evaluates the remaining lines for captures and risky setups. Normal mode adds randomness and leaves room for mistakes; 😈 mode consistently selects the first highest-rated move. It is a heuristic opponent, not a perfect solver.
- **Drawn in code:** A 356 × 356 canvas renders the dots, valid-move previews, lines, and colored boxes. The fills stay inside the lines. There are no image or style assets.

The distributable `cheeseByte.html`, including JavaScript, canvas drawing, scoring, random opening, delayed CPU turns, stable result display, difficulty control, hover feedback, restart control, and its UTF-8 marker, is **1,005 bytes**—19 bytes below the 1 KiB limit. Verify it with `wc -c cheeseByte.html`.

`cheeseByte.source.html` keeps the editable 1,061-byte source (plus its final newline). The distributable was generated from it with RegPack 5.0.1; RegPack is only needed to rebuild the packed file, not to play it. The game itself has no runtime dependency beyond a browser and works offline.
