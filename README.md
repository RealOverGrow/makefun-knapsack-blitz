# 0/1 Knapsack Blitz — Fastest Solver Wins

[![make.fun](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/c/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/RealOverGrow/makefun-knapsack-blitz/rank.svg)](https://make.fun/c/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/RealOverGrow/makefun-knapsack-blitz/reward.svg)](https://make.fun/c/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

One Python 3.13 program (`main.py`, standard library only, no network)
that solves a batch of exact 0/1 knapsack cases. It reads the batch from
`/input/<id>.in` and writes one maximum-value line per case to
`/output/<id>.out`. Every answer is the exact optimal integer.

## How it is fast

The brief guarantees every case meets at least one of four bounds, and
the solver picks the cheapest exact method per case instead of paying
for one method everywhere:

| Bound the case meets | Method |
|---|---|
| All usable items fit (`total weight <= W`) | Sum of values — no DP at all |
| `n × W <= 2,000,000` | DP over capacities, tight descending loop |
| `n × total value <= 2,000,000` | DP over values (min weight per value) |
| `n <= 30` | Meet in the middle, pruned frontier + binary search |

Other speed details:

- One bulk read and one bulk `int` parse; no per-line I/O.
- Zero-value items and overweight items are dropped while parsing.
- The DP loops were benchmarked against a `map(max, ...)` slice
  version on every hidden-test shape (W = 60…8000, n = 100…20000):
  the plain loop is 1.7–2.5× faster here, because the slice version
  pays two list copies per item.
- No imports beyond `os`, `sys`, `bisect`; nothing printed.

## Local results (this machine, Python 3.12; graders run ~4–5× slower
## plus 0.05–0.25 s startup, so the margin below is what counts)

| Test | Result | Time | Cap |
|---|---|---|---|
| ex1-brief | PASS | 0.030 s | 1.0 s |
| ex2-brief | PASS | 0.028 s | 1.0 s |
| ex3-edges | PASS | 0.028 s | 1.0 s |
| p1-practice (20 cases) | PASS | 0.113 s | 1.6 s |

Stress tests mimicking each hidden test (generated locally, same
shapes and caps as the brief lists) all pass, worst case 0.16 s
locally against a 1.6 s cap. Correctness was also fuzzed against
brute force (300 small cases) and independent references (120
mixed-shape cases, Pareto-frontier cross-checks): 0 mismatches.

## Run it

```sh
python3 main.py <input-file> <output-file>
```

With no arguments it reads the single file in `/input` and writes the
matching `<id>.out` in `/output`, as the grader runs it.

## License

MIT — see `LICENSE`.
