# Battleship vs AI

A single-file, browser-based Battleship game. Play against an AI opponent — no install, no login, no backend.

## How to play

1. Open `index.html` in any modern browser, or visit the GitHub Pages URL.
2. Your fleet is shown on the left; the enemy fleet is on the right.
3. Rows are labeled A–J, columns 1–10.
4. Click any untried cell on the **enemy grid** to fire.
5. After your shot, the AI fires automatically after a short delay.
6. Results are shown in the status line: **MISS**, **HIT**, or **SUNK** (with the ship name).
7. Use **Re-randomize fleet** before your first shot if you want a different starting layout.
8. When all 17 enemy ship cells are hit, you win. If the AI sinks all your ships first, it wins.
9. After the game ends, the AI's remaining ships are revealed and a **New game** button resets everything.

## AI targeting

The AI uses a simple hunt/target strategy. In hunt mode it fires at random untried cells. When it scores a hit, it switches to target mode and tries the orthogonal neighbors of the hit. After a second hit on the same ship, it infers the ship's orientation and continues firing along that line in both directions until the ship sinks or the line is exhausted. When a ship sinks, the AI discards that target queue and returns to hunt mode, unless other unresolved hits remain (possible when ships are touching), in which case it targets around those first. The AI never fires at the same cell twice.
