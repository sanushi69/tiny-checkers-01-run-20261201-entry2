# Tiny Checkers Engine — entry 2

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sanushi69/tiny-checkers-01-run-20261201-entry2/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sanushi69/tiny-checkers-01-run-20261201-entry2/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the [make.fun bounty](https://make.fun/c/tiny-checkers-01-run-20261201) "The strongest checkers engine in 4 KB of Python". `main.py` (3,737 bytes, packed from `engine.py`) is the whole engine: bitboard negamax with PVS, a transposition table, killer + history move ordering, and quiescence through forced captures, searching to a fixed node budget per move (BUD 6000, deterministic — no clock, no unseeded randomness).

Evaluation: material (man 100, king 175), piece-square tables for men and kings, a trade term that grows as pieces come off, tempo (+6), mobility (+2 per legal move), and doubled king centrality in endgames (10 pieces or fewer).

## Engine notes

- Practice results and tuning notes go here after the first local grade.
