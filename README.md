# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/aip8ai/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/aip8ai/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny 8x8 English draughts (checkers) engine in one Python file, built for
make.fun's "The strongest checkers engine in 4 KB of Python" bounty.
Alpha-beta search with iterative deepening to a fixed node budget, a
transposition table, killer moves, a history table, capture extensions and
piece-square evaluation. Deterministic: fixed node counts, no clock, so a
replay plays the same moves.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:PORT python3 main.py
```

`main.py` is the whole engine: standard library only, at most 4,096 bytes.
It talks to the env alone over HTTP (`POST /game`, `POST /move`, `POST /resign`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=ywvkx9cp&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
