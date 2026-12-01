# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tawashi-mode/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tawashi-mode/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in one small file of Python (3.13, standard library only, nothing to install). The position lives in bitboards and moves are chosen by an alpha-beta search sized by a fixed node budget, never by the clock, so every trial replays byte for byte. It plays through the house env for up to 24 games a trial. Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python" bounty, $250 in USDC.

## Run it

```sh
python3.13 main.py
```

It reads the trial brief from `MAKEFUN_PROMPT_FILE` and plays its games through the env at `MAKEFUN_ENV_URL`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=tawashi-mode&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
