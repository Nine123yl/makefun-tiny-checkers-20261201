# Tiny checkers engine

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
