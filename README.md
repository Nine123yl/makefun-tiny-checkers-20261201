# makefun-tiny-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Nine123yl/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Nine123yl/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in one file of Python 3.13 standard library, written for
the make.fun bounty "The strongest checkers engine in 4 KB of Python".

`main.py` plays through the env at `MAKEFUN_ENV_URL`: `POST /game {}` serves
the game in play, `POST /move {"game": n, "move": "c3d4"}` plays a move.
It is a bitboard alpha-beta engine: compulsory captures, multi-jumps,
crowning ends the move, 40-ply no-capture and 400-ply draws, iterative
deepening to a fixed node budget per move (never a clock), transposition
table, killer and history move ordering, and a material + piece-square
evaluation with a trade term. Deterministic: the same position always
gets the same move.

## Run it

```sh
MAKEFUN_ENV_URL=<env-url> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=8aa8n53w&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
