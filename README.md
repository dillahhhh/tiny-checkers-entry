# Tiny Checkers Engine

A checkers engine in 4,096 bytes of Python, for make.fun's
tiny-checkers-01-run-20261201 bounty ($250).

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

`main.py` is the whole engine: a bitboard negamax search with a
transposition table, quiescence through forced captures, and iterative
deepening to a fixed node budget — written from scratch in Python's
standard library, no clock, no randomness, no model calls.

`engine.py` is the readable source; `main.py` is its `makefun compress`
packing. The engine talks to the env at `MAKEFUN_ENV_URL` and plays
every game of the trial through it.
