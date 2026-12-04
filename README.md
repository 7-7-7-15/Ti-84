# TI-84 Plus monochrome arcade

Native TI-BASIC game listings for the original monochrome TI-84 Plus. These are source listings, not `.8xp` binaries: create each program in the calculator's program editor (or TI Connect CE's program editor), enter the TI commands as tokens, then send the saved programs to the calculator.

## Games

- `TICTACTOE.txt` — two-player tic-tac-toe. Move the cursor with the arrow keys and press ENTER to place a mark.
- `GAME2048.txt` — playable 2048 with arrow-key movement, merging, random tiles, and game-over detection.
- `PACMAN.txt` — a compact tile-based Pac-Man-style maze. Arrow keys move; the ghost takes a random step after each valid move. CLEAR exits.

## Entering the listings

1. On the calculator, press `PRGM` → `NEW`, then give the program the name shown in the file (names are limited to 8 characters).
2. Enter each statement as its own program line. Use the calculator's menus for command tokens such as `If`, `Then`, `End`, `For(`, `Output(`, `getKey`, `randInt(`, `sub(`, and the store arrow `→`.
3. The displayed source uses common TI-BASIC spellings for readability. On-calc token insertion is the reliable way to enter commands; do not type command names as ordinary text.
4. Save and run the program from `PRGM`.

The games use the standard arrow-key `getKey` codes (left 24, up 25, right 26, down 34), ENTER 105, and CLEAR 45. The Pac-Man game is deliberately text/tile based to fit the 96×64 monochrome display and keep it practical in TI-BASIC.
