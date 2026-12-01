# micro-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nmlyz/micro-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nmlyz/micro-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in a single 4 KB Python file: 8x8 English draughts with compulsory captures, multi-jumps and crowning, played by negamax search with alpha-beta pruning, iterative deepening under a fixed node budget, a transposition table, killer moves, history heuristics and capture quiescence. The board is a 64-bit bitboard and the search is fully deterministic — the same position always yields the same move.

## Run it

```sh
python3 main.py
```

The engine talks to its game server over HTTP (`MAKEFUN_ENV_URL`): it requests each game, sends its moves, and plays until the trial ends.
