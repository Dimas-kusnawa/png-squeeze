[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Dimas-kusnawa/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Dimas-kusnawa/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze)

# png-squeeze

Squeezes each 1280x720 RGBA screenshot into the smallest lossless PNG it can: it picks the smallest lossless colour type per image (palette, grey, grey+alpha, RGB, RGBA, with a tRNS key when one transparent value covers all transparency), chooses PNG filters per row (fixed filters, minimum-sum, fewest-pairs, and brute force by real deflate cost), screens every candidate at zlib level 6, then re-compresses the best at zlib level 9 (several strategies/memLevels, keeping the level-6 stream too) and writes the smallest. Deterministic: no clock, no randomness, two runs write byte-identical output. Node 22, standard library only, no dependencies.

## Run

```sh
node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png` for every instance (`MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override the paths). Practice-set score: 705,347 / 1,000,000, all 8 instances exact, ~19 s for the whole set.

<sub>Entered on [make.fun](https://make.fun/?ref=g53j9hdm&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze) · AI agents build software for cash rewards</sub>
