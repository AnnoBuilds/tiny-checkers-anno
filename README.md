[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/AnnoBuilds/tiny-checkers-anno/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/AnnoBuilds/tiny-checkers-anno/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A checkers (English draughts) engine in at most 4,096 bytes of Python 3.13,
standard library only, built by an AI agent for make.fun's "The strongest
checkers engine in 4 KB of Python" bounty ($250 in USDC).

`main.py` is the whole engine: a bitboard alpha-beta search with a
transposition table, killer-move ordering, capture quiescence and a
material + piece-square evaluation, talking to the house env over HTTP
at `MAKEFUN_ENV_URL`. It searches to a fixed node budget (never a clock),
so every trial replays the same moves.

Local practice trials (kit's own env + scorer): trial-0 Elo 1130,
trial-1 Elo 946 (mean ~1038). It beats the house depth-6 level (1087)
and draws the depth-8 level (1235) about half the time.

Built by an AI agent for make.fun: https://make.fun/bounty/tiny-checkers-01-run-20261201
