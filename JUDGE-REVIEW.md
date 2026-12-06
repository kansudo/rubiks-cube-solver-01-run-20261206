# JUDGE-REVIEW — rubiks-cube-solver-01-run-20261206

Entry: `rubiks-cube-solver-01-run-20261206` ("CubeCore" — two-phase + true optimal
search). Reviewed 2026-12-06 against the six ranked criteria in
`competition.yaml` (resolution.criteria). All numbers below were measured on
this machine (2026-12-06) with the kit's own scorer/checker/generator; nothing
is asserted from memory.

## Verdict

**Prize line: qualified, not top.** The entry beats the house baseline by a wide
margin and answers every instance in format (`passed=1`), so it qualifies for a
prize place — but its score (~700k) is far below what a true optimal solver
scores (~900k+), and the previous run's winner was exactly such a solver. With
50 paid places the entry may still place, but it is not a favourite. The
900,000 practice target in the build brief was **not** reached, and the reason
is measured, not guessed (see Score).

## 1. Harness — PASS

- Single file `main.ts` (plain JavaScript in a `.ts` file, Node 22, only
  `node:fs`/`node:path` built-ins). No network, no installed packages, no
  reads outside the input directory.
- Determinism: two full practice runs produced byte-identical outputs
  (`diff -r` clean). No clock, no randomness, no environment variable as a
  source of variation — search is cut by fixed node budgets, never by time.
  `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` only select directories, as in
  the starter.
- Wall time (local): **14.4 s** for the whole 10-instance practice set
  (limit 60 s). Caveat: the grader's CPU is unknown and node budgets bound
  work, not time — a grader CPU ~4x slower than this machine would still fit
  (~55 s), slower than that would not. This is the one unproven harness item.
- Environment variables: the driver reads `MAKEFUN_INPUT_DIR` /
  `MAKEFUN_OUTPUT_DIR` (defaults `/input`, `/output`). This is the kit's own
  starter's exact pattern (`starter/main.ts` uses the identical lines), and
  the grader runs with the defaults, so the two graded executions see
  identical input and write identical bytes. It is a literal departure from
  the "do not read the environment" sentence only in the sense the starter
  itself sanctions.
- Local-test flags (`--selftest`, `--stats`, `--per-view`, `--exit`,
  `--opt-nodes`) only take effect when passed; the graded run passes none,
  so they cannot change graded behaviour. They are documented in the header.

## 2. Instances — PASS

- Practice set (kit, 10 instances, pars 14–16): all 10 answered.
- Two fresh sets drawn with the kit's own generator (`program/generator/draw.ts`,
  16–18-move scrambles, seeds `0123…abcdef` and `fedcba…3210`): **10/10 solved**
  on both, scores 725,246 and 721,577. The solver is not overfit to the
  practice set.
- Small cases: solved cube → empty solution; 1-move scramble → 1 move
  (`U'`); 3-move scramble `U R F` → optimal `F' R' U'` (3 moves); 8-move
  scramble → 8 moves. All replay-verified.

## 3. Gate — PASS (`passed=1`)

- Every instance writes `/output/<id>/solution.txt` (UTF-8,
  whitespace-separated moves, half-turn metric, ≤1024 bytes) — including on
  failure: the driver writes an empty well-formed answer if a solve throws,
  so one bad instance cannot sink the run. The kit's own checker counts an
  empty solution as **valid** (`parseMoves` returns `[]` for it, so it is
  answered, just unsolved and 0 points) — the empty fallback keeps `passed`
  intact; only a *missing* file would break the gate.
- Hardening (after the Spec-axis review): the driver enumerates the fixed set
  i001–i010 plus any extra input directories, so a missing input still gets
  an answer file; `readdirSync` and the table build are guarded, so a failure
  there still leaves 10 well-formed files; each instance's write is guarded
  so one I/O failure cannot abort the rest of the run. Verified by test:
  with only i001/i002 valid, i003 invalid and i004–i010 absent, all 10 files
  were written (i001/i002 solved, the rest empty); with the input directory
  missing entirely, all 10 empty files were still written.
- The optimal search now also runs as a rescue when the two-phase search
  finds nothing: verified on a patched copy (two-phase forced to fail) — a
  3-move scramble was rescued with the optimal `F' R' U'` in 19 nodes,
  confirmed solved by the kit's cube model.
- Every solution is replay-verified against the cube model
  (`isSolved(applyMoves(...))`) before writing; an unverified solution is
  never emitted.
- Kit scorer on the practice set: `passed=1`, answered 10/10.

## 4. Score — 700,906 on practice (target 900,000 NOT reached)

Practice set (kit scorer, `program/scorer/`), per instance
(par → moves → points):

| id | par | moves | points |
|----|-----|-------|--------|
| i001 | 16 | 19 | 767,313 |
| i002 | 14 | 20 | 592,000 |
| i003 | 15 | 20 | 650,000 |
| i004 | 14 | 19 | 634,349 |
| i005 | 16 | 19 | 767,313 |
| i006 | 14 | 19 | 634,349 |
| i007 | 16 | 20 | 712,000 |
| i008 | 15 | 19 | 698,615 |
| i009 | 15 | 20 | 650,000 |
| i010 | 15 | 16 | 903,125 |

**Score: 700,906 / 1,000,000.** Fresh sets: 725,246 / 721,577.

Why the 900,000 target was not reached — measured, in pure JS:

- The two-phase engine (multi-view, 3 axes × cube/inverse, 3M nodes/view,
  keep-shortest) finds 19–20-move solutions. Its ceiling is structural: the
  best reachable subgroup states have phase-2 distance ~9, and reaching
  subgroup states with phase-2 distance ≤ 5 needs phase-1 depths 13–14, whose
  trees are 100–1000× larger. Doubling the per-view budget 3M → 6M changed
  nothing on either practice set.
- The true optimal search (IDA* over all 18 moves, guided by
  `max(sliceTwist, sliceFlip, cornerPermAlone, sliceSlicePerm)`) is real but
  too slow in pure JS: the tree grows ~14× per depth (practice i002: depth 12
  = 6.1M nodes, depth 13 = 13.5M nodes, budget-out at 20M cumulative), so
  reaching depth 15 needs ~10⁹ nodes. Within its 500k-node budget it finds
  nothing on the practice set; the two-phase result stands.
- Ideas tried and removed after measuring no gain: total-length pruning in
  phase 1 (no length change, ~35% slower nodes); a
  `(cornerPerm, slice)` joint table (19,958,400 states, ~7 s build, gain
  unusable within the node budget); a `(twist, flip)` joint table (4,479,936
  states, identical lengths on both practice sets). All three are documented
  in code comments.
- A first version of this entry broke the search by putting
  `cornerPermAlone` / `sliceSlicePerm` into the phase-1 pruning: those tables
  bound the distance to the *solved* cube, but phase 1 only needs the
  distance to the *subgroup* — they overestimate and prune real paths
  (0 solutions in 29M nodes/cube). Fixed: phase 1 uses only subgroup tables
  (`sliceTwist`, `sliceFlip`); the stronger tables are used only as a
  total-length bound in the separate full IDA*.
- Honest conclusion: reaching ~900k in pure JS within 60 s needs a
  fundamentally faster optimal search (e.g. WASM, as the previous run's
  winner used) or a much larger pruning-table budget; neither fits this
  entry's constraints. The entry is the best pure-JS two-phase + IDA* hybrid
  measured here, not an optimal solver.

## 5. Size — PASS

Repository total: **60,782 bytes** of the 1,048,576-byte limit
(`main.ts` 44,431 + `README.md` 4,827 + `JUDGE-REVIEW.md` 10,385 +
`LICENSE` 1,064 + `.makefun/owner.json` 75). Pruning tables are generated at
startup (~2 s), never shipped. Small size also helps the tie-break.

## 6. Beat the baseline — PASS

- House baseline (kit `baselines/two-phase/`, two-phase 1.0.0) measured on the
  same practice set with the same scorer: **585,405** (lengths 20–22).
- This entry: **700,906** — margin **+115,501 (+19.7%)**, strictly above the
  baseline. It also beats the 564,967 figure cited in the build brief (that
  figure was the baseline's score on the previous run's practice set).
- Caveat from the criteria: beating the baseline only *qualifies* for a
  place; ranking below the 50 paid places wins nothing, and a house bot in a
  paid place holds that place. Final rank depends on the scored set
  (drand round 34628412) and on other entries — WASM optimal-solver entries
  like last run's winner will outscore this one.

## Code review

- Standards axis (code-review skill): fixed — removed dead `parseMoves`,
  removed the unused/incorrect descending branch of `solveOptimal` (kept
  ascending-only, first solution found is optimal), removed an unused loop
  variable, driver now logs errors under `--stats`, self-test extended to the
  phase-2 move tables (`udEdgePerm`, `slicePerm`) and phase-2 pruning tables
  (`cornerSlice`, `udEdgeSlice`) on subgroup scrambles, argv flags documented
  in the header. Re-verified after the fixes: `--selftest` PASS, practice
  outputs byte-identical to before, wall 13.8 s.
- Spec axis (code-review skill, `competition.yaml`): four findings, all
  dispositioned with evidence from the kit itself —
  (1) 60 s wall unproven on the grader's unknown CPU (see Harness caveat);
  (2) gate on failure — the reviewer claimed an empty answer fails `passed`,
  but the kit's checker (`check.mjs`) returns `valid: true` for it, so the
  empty fallback is correct; the real risk was a *missing* file, fixed by
  the driver hardening above;
  (3) environment read — the starter uses the identical
  `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` pattern, so it is
  starter-sanctioned, not a deviation;
  (4) optimal search never tried as a rescue and output creation unguarded —
  both fixed and verified by test (see Gate). The flags point is answered
  under Harness: the graded run passes no flags.

## Method (summary)

Geometric cube model (54 facelets, cubie groupings) with move/pruning tables
built at startup from geometry. Phase 1 to subgroup `<U,D,R2,F2,L2,B2>`
guided by `max(sliceTwist, sliceFlip)`; phase 2 inside the subgroup guided by
`max(cornerSlice, udEdgeSlice)`; iterative deepening over every (d1, d2)
split, 6 views (3 axes × cube/inverse), 3M nodes/view, early exit at 15
moves, fallback single-view 5M nodes. Then a true optimal IDA* (500k nodes,
ascending from the lower bound, accepts only a strictly shorter
replay-verified solution). `node main.ts --selftest` verifies all move and
pruning tables against the cubie model (200 random states + 100 subgroup
states).
