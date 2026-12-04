# Chess

Chess games in PGN notation, one game per `.txt` file.

> **Status:** Included since v1.0.

## How the games were made

All games in v1.0 are Stockfish 18 self-play games at search depth 3.

- The first 4 to 12 plies of each game are picked at random from Stockfish's 5 best moves (within 60 centipawns of the best move), so the games differ from each other.
- After that, both sides play Stockfish's best move at depth 3.
- A game ends by checkmate, stalemate, insufficient material, repetition, the fifty-move rule, or after 400 plies.

Each file has these PGN headers: `Event`, `Site`, `Date`, `Round`, `White`, `Black`, `Result`, `PlyCount` and `Termination`.

Duplicate games were removed within each generator process only, so a small number of identical games may appear more than once.

This folder is part of the Kronium-Data-Field dataset and is covered by the [Kronium Data Field License 1.0](../../LICENSE).
