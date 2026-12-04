# TI-84 Plus monochrome arcade

This repository contains four separate TI-BASIC programs for the original monochrome TI-84 Plus:

| Program name on calculator | File | Purpose |
|---|---|---|
| `ARCADE` | `ARCADE.txt` | Launcher menu |
| `TICTACTO` | `TICTACTO.txt` | Two-player Tic-Tac-Toe |
| `GAME2048` | `GAME2048.txt` | 2048 |
| `PACMAN` | `PACMAN.txt` | A compact Pac-Man-style maze game |

Program names must be at most 8 characters. `TICTACTO` is intentionally shortened from Tic-Tac-Toe. The launcher calls the other three programs by name; send all four programs to the calculator. After a game ends, it returns to the launcher.

## About testing

These are hand-reviewed TI-BASIC listings, not calculator-tested `.8xp` binaries. The source format alone cannot guarantee successful conversion or runtime behavior. Convert each listing with a TI-BASIC-aware tool that targets the TI-83+/84+ monochrome family, then test on an emulator or calculator. If a converter reports syntax errors, enter the command using the calculator's token menus and verify the exact token spelling.

## Controls

- **Launcher:** choose a game from the menu.
- **Tic-Tac-Toe:** arrows move the cursor; ENTER places the current player's mark. Two players share the calculator.
- **2048:** arrows move/merge tiles; CLEAR returns to the launcher. Each valid move creates a tile.
- **Pac-Man:** arrows move; CLEAR returns to the launcher. The ghost moves randomly after each valid player move.

The programs use TI-84 `getKey` codes: left 24, up 25, right 26, down 34, ENTER 105, CLEAR 45.

## Creating and transferring programs

Each file is a source listing, not a `.8xp` binary. Program names on the calculator are limited to 8 characters. Use a TI-BASIC-aware editor/converter to produce one `.8xp` per program, then transfer each `.8xp` using software compatible with the original monochrome TI-84 Plus. The calculator does not behave like a USB flash drive.
