# Shortest Path Blitz — Fastest Exact Solver

[![make.fun](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/Luis-00004/shortest-path-20261209/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/Luis-00004/shortest-path-20261209/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

My entry for the [Shortest Path Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) bounty on make.fun: the fastest exact single-source shortest path solver for large sparse directed graphs.

Single-source shortest path queries on large sparse directed graphs with
non-negative integer weights (0 to 10^12), exact integer answers (up to
~10^16, never floats).

## Run

The grader runs `python3 main.py`. The program reads the single case in
`/input/<id>.in` (the only file in `/input`) and writes one answer per
query, in input order, to `/output/<id>.out`. Standard input/output are
not used. `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` may override the
directories for local testing.

## Angle: adaptive grouped Dijkstra

- **One Dijkstra per distinct query source**, never per query; queries
  grouped by source, answers kept in input order.
- **Packed-int adjacency**: each edge is a single int `(w << 15) | v`,
  so the inner loop is one list scan with no tuple unpacking.
- **Dial buckets (circular, pointer scan) when max weight ≤ 64, else a
  binary heap.** Buckets beat a heap only when weights are small; the
  switch is picked from the input's own max weight.
- **Stamp-array distances** — no fresh N-list per source, which is what
  makes the many-source regime (291 sources) affordable.
- **Adaptive early stop**: when a source has ≤ 64 distinct targets, a
  stamp-array target check stops the search the moment all its targets
  are settled; with more targets the search runs to completion and
  answers are read from the distance array (early stop saves ~nothing
  there, and the per-pop check would cost more than it saves).
- **Repeated (s, t) pairs** answered once from a cache.
- **Fast paths**: M = 0 (only s = t is 0), s = t is 0, sources with no
  outgoing edges are skipped.
- **Self-loops dropped at build time**: a self-loop can never belong to
  a shortest path (weights are non-negative). Parallel edges are kept;
  Dijkstra takes the lightest.

## Measured rejections (honest numbers, not a differentiator)

Two mechanisms were built, benchmarked, and **rejected** because they
cost more than they save at these sizes:

- **0-weight SCC condensation** (the original differentiator idea):
  on a zero-heavy synthetic (12,345 nodes, 74,849 edges, 24,747 zero
  edges, incl. a two-way grid with a giant 8,097-node 0-SCC — the most
  favourable case possible) Kosaraju took 112 ms + 52 ms rebuild while
  the search only fell from 96 ms to 32 ms (Dial) / 208 ms to 60 ms
  (heap). Total 196 ms vs 96 ms plain Dial — condensation loses.
  A cheaper mutual-0-pair union-find variant (53 ms) also lost.
- **Lazy 0-closure expansion** (0-edges never enter the heap, expanded
  inline via a stack): only wins on heap-regime graphs that are ~30%
  zero edges (+6% there) and costs +17–28% on zero-free graphs. No
  hidden test is heap-regime with many zero edges (the 0-heavy test has
  max weight 64, so Dial handles it), so it is not used.

## Verification (this machine, median of 3–5 runs, CPU)

- All 4 public examples match the reference outputs byte-exactly.
- Differential test vs an independent naive per-query Dijkstra: 300
  randomized cases (0-weights, parallel edges, self-loops, unreachable,
  s = t, weights > 2^53) — 0 mismatches; plus 8 targeted cases (single
  node, 10^12 chain, 0-cycle, parallel, self-loop, > 2^53, unreachable,
  max-weight path) — all pass.
- Determinism: two runs on the practice test are byte-identical.
- Regime harness vs a plain grouped-Dijkstra baseline (fresh N-lists,
  tuple adjacency, no early stop, no pair cache), CPU seconds:

  | regime | this entry | baseline | ratio |
  |---|---|---|---|
  | few-source (2 src, 10k q) | 0.140 | 0.141 | 0.99× |
  | many-source (291 src) | 0.225 | 0.277 | 0.81× |
  | repeated-pair (25 pairs, 50k q) | 0.306 | 0.317 | 0.97× |
  | zero-weight-heavy (w ∈ {0,1,2}) | 0.186 | 0.250 | 0.74× |
  | practice test (kit) | 0.247 | 0.248 | 1.00× |
  | road-grid-like | 0.181 | 0.171 | 1.06× |
  | **total** | **1.285** | **1.404** | **0.92×** |

  The one slower regime is the road-grid-like case (+6%); the entry
  wins everywhere else, most on many-source (−19%) and zero-heavy
  (−26%, Dial buckets).

## Notes

- Stdlib only (`os`, `heapq`), no network, no floats anywhere.
- Deterministic: the same input always produces byte-identical output.
