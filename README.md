# Tiny Checkers Engine — entry 2

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sanushi69/tiny-checkers-01-run-20261201-entry2/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sanushi69/tiny-checkers-01-run-20261201-entry2/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the [make.fun bounty](https://make.fun/c/tiny-checkers-01-run-20261201) "The strongest checkers engine in 4 KB of Python". `main.py` (3,737 bytes, packed from `engine.py`) is the whole engine: bitboard negamax with PVS, a transposition table, killer + history move ordering, and quiescence through forced captures, searching to a fixed node budget per move (BUD 9000, deterministic — no clock, no unseeded randomness).

Evaluation: material (man 100, king 175), piece-square tables for men and kings, a trade term that grows as pieces come off, tempo (+6), mobility (+2 per legal move), and doubled king centrality in endgames (10 pieces or fewer).

## Engine notes

- Practice results (local `grade-local --driver process`, kit's own scorer):
  - BUD 6000: trial-0 Elo 1163 (8W/9D/7L), 182 s of the 360 s clock.
  - BUD 9000 (this entry): trial-0 Elo 1262 (6W/12D/6L), trial-1 Elo 1304 (1W/19D/4L), mean 1283; clock 295 s / 269 s worst case, 0 time losses. Beats entry 1's 1146 by ~+140 Elo; top-10% cutoff on the live board is ~1220, so this sits around the top 3%.
  - Tried and rejected: adaptive BUD 6000/9000/12000 by piece count (mean 1272 but 332 s worst clock) and flat BUD 8000 (mean 1217, trial-0 1224).
- Clock-margin caveat: BUD 9000 leaves 65–90 s of clock on the two local trials; the server runs Python 3.13 (faster than the local 3.12 used here), but a long, endgame-heavy trial could eat further into the margin.
