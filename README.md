# Rubik's Cube Solver

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/kansudo/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/kansudo/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A solver for the make.fun bounty
[rubiks-cube-solver-01-run-20261206](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206):
one program answers all 10 instances of a set in one run, each a scrambled
3x3x3 cube, with a move string that solves it as short as it can find in the
half-turn metric.

## How it works

Kociemba's two-phase algorithm, built from a geometric model of the cube,
plus a true optimal search on top:

- **Cube model from 3D geometry.** Each of the 54 facelets has a normal and a
  position; that derives the cubie groupings, the six face turns, whole-cube
  rotations, and the facelet/cubie conversions. Nothing is hard-coded from a
  table of permutations — the tables are built from the geometry at run time.
- **Phase 1** reaches the subgroup `<U, D, R2, F2, L2, B2>` (twist, flip and
  slice all zero), guided by two combined pruning tables built by
  breadth-first search: (twist, slice) and (flip, slice).
- **Phase 2** solves inside the subgroup, guided by (corner permutation,
  slice permutation) and (U/D-edge permutation, slice permutation).
- Both phases are iterative-deepening search with the standard move
  restrictions (no face twice running, opposite faces in one order), and the
  search keeps the shortest solution it finds instead of stopping at the
  first. Trying every split of the total length between the two phases makes
  this an optimal search in principle, limited in practice by the node
  budget.
- **Six views.** Each cube is tried from the three choices of phase-2 axis,
  each on the cube and on its inverse, with the solution mapped back to the
  original cube. The shortest over all views wins.
- **Optimal search.** A plain IDA* over all 18 moves, guided by a lower
  bound on the distance to the solved cube (the max of the exact distances
  to solve twist+slice, flip+slice, corner permutation alone, and slice
  edges alone), tries lengths upward from that bound, so the first solution
  it finds is optimal. It runs with a small node budget, for cubes whose
  optimum is short. Measured honestly: on a 16–18 move scramble its tree
  grows about 14x per extra move of depth, so proving a 15–16 move optimum
  needs on the order of a billion nodes in pure JavaScript — past the wall
  budget. The two-phase search above is the workhorse; the optimal search
  is the fallback that catches short optima. See `JUDGE-REVIEW.md` for the
  measurements.

## Determinism and budget

The search is cut off by a fixed node budget per view (3,000,000 nodes),
never by the wall clock, so two executions write the same bytes. The program
reads no clock, no randomness, no environment variable as a source of
variation, and no file outside the input directory. It uses only the Node
standard library and runs as `node main.ts`.

## Measured results

Practice set from the kit (10 instances, scored with the kit's own checker):

| instance | moves | par | points |
|----------|------:|----:|-------:|
| i001 | 19 | 16 | 767.3 |
| i002 | 20 | 14 | 592.0 |
| i003 | 20 | 15 | 650.0 |
| i004 | 19 | 14 | 634.3 |
| i005 | 19 | 16 | 767.3 |
| i006 | 19 | 14 | 634.3 |
| i007 | 20 | 16 | 712.0 |
| i008 | 19 | 15 | 698.6 |
| i009 | 20 | 15 | 650.0 |
| i010 | 16 | 15 | 903.1 |

**Score 700,906** (mean 700.9 points per instance). The house baseline,
make.fun's own two-phase 1.0.0, scores **585,405** on the same set with
solutions of 20–22 moves — this entry beats it by 115,501 points (+19.7%).

- Whole set runs in ~14 s of the 60 s wall (table build ~2 s, search ~1 s
  per cube on this machine).
- Two runs on the practice set write byte-identical output.
- Generalisation: two fresh 10-cube sets drawn with the kit's own generator
  score 725,246 and 721,577, all 20 solved (lengths 17–20). Edge cases: an
  already-solved cube answers with an empty solution, a single `U` turn
  answers `U'`, a 3-move scramble answers with its optimal 3-move inverse.

## Run it

```sh
MAKEFUN_INPUT_DIR=<dir with i001..i010/cube.txt> \
MAKEFUN_OUTPUT_DIR=<dir to write i001..i010/solution.txt> \
node main.ts
```

## Files

- `main.ts` — the whole solver and driver (single file, Node built-ins only)
- `LICENSE` — MIT
- `README.md` — this file
- `JUDGE-REVIEW.md` — review against each ranked criterion in the kit's
  `competition.yaml`
