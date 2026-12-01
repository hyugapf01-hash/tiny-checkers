# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hyugapf01-hash/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hyugapf01-hash/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in a single small Python file. Bitboard move generation over the 32 dark squares, negamax with alpha-beta pruning and a transposition table, capture extensions, capture/crown/killer move ordering, and iterative deepening to a fixed node budget — never a clock, so every game is deterministic and replayable. The evaluation combines material (man 100, king 200) with piece-square tables for advancement, centre control and back-rank defence, plus an endgame trade term. The shipped main.py is the engine source minified and packed (zlib + base85, unpacked at startup); it plays a full gauntlet through the env at MAKEFUN_ENV_URL using only the standard library.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8000 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=xj0pp6s9&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
