# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ChrisTu117/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ChrisTu117/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in under 4 KB of Python for the make.fun tiny-checkers bounty. It keeps the board as three integers on a padded 35-bit layout where every diagonal is a fixed shift of 4 or 5, searches with PVS alpha-beta, a transposition table, history and killer ordering, late-move reductions and forced-capture extension, and evaluates material, advancement, back-rank guards, king centralisation and the 40-ply no-capture draw rule (the side ahead is pushed to trade and close in). Every move comes from a fixed node budget, so a replay plays the same game.

`main.py` is an LZMA-packed build of the readable source, made with `makefun compress`.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=e6cm03e7&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
