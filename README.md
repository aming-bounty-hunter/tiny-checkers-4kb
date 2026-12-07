# tiny-checkers-4kb

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/aming-bounty-hunter/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/aming-bounty-hunter/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic English-draughts engine in 4 KB of Python. `main.py` is the
`makefun compress` packing of a ~10 KB readable source.

- 36-bit padded bitboards (square (x,y) is bit (9y+x)/2); moves are xor
  tuples; captures by depth-first search from the pieces that can capture.
- Iterative-deepening PVS, game-long transposition table, killers, history,
  late-move reductions; forced captures searched out.
- Evaluation fitted by logistic regression to house and own games: men and
  king values by square and piece count, king mobility, men en prise, tempo;
  faded toward the draw score past 16 plies without a capture.
- Exact king-only endings of 2 to 5 pieces: a retrograde table (7.8M
  positions, 40-ply rule included) built at start-up, before the first game.
  Its draws and our wins are exact; a house win is left to the search.
- No clock in the search: 56M nodes a trial shared over the games left; per
  move the game's rest over the moves expected (3k-140k nodes, doubled when
  the best line drops by 30). A guard shrinks the budget only if the clock
  left cannot cover it at the pace so far.

## Practice

The kit's env (schedule, ballots, house), practice instances 0-6, two house
seeds each, clock frozen:

| instance | Elo | W/D/L |
|---:|---|---|
| 0 | 1537, 1582 | 3/17/4, 7/14/3 |
| 1 | 1476, 1550 | 3/13/8, 5/16/3 |
| 2 | 1519, 1504 | 3/15/6, 4/15/5 |
| 3 | 1502, 1492 | 8/11/5, 10/7/7 |
| 4 | 1579, 1544 | 8/9/7, 6/11/7 |
| 5 | 1557, 1577 | 3/17/4, 5/14/5 |
| 6 | 1535, 1543 | 8/9/7, 3/16/5 |

Mean 1535.5 over 14 trials; the previous release on the same instances and
seeds 1507.0 (paired +28.5, 90% CI +5.5 to +51.5). Kit `grade-local`
trial 0: 1540 (5/14/5, 212 s of clock).

## Run it

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --instances 7
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=2w8a90d1&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
