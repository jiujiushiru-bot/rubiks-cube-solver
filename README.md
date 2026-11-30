# Rubik's Cube Solver — make.fun bounty `rubiks-cube-solver-01-run-20261129`

A short-solution 3x3 solver: my own implementation of Kociemba's two-phase
algorithm, written from scratch. It reads one scrambled cube per instance
and writes a move string that solves it, as short as possible in the
half-turn metric.

## How it works

- **Cubie model.** Corner/edge permutation + orientation. The 18 move
  tables were derived from 3D rotation geometry (positions and normals of
  the 54 facelets), not copied from any library. The facelet order
  (U,R,F,D,L,B) and the 18-move numbering follow the bounty spec.
- **Coordinates.** Twist (2187), flip (2048), FRtoBR (11880), URFtoDLF
  (20160), URtoDF (20160, via a merge of URtoUL/UBtoDF), and corner parity.
  Move tables and pruning tables are built at runtime by BFS, so the
  repository stays tiny and no large data files are shipped.
- **Search.** Phase 1 (iterative deepening, depth at most 12) finds a short
  prefix taking the cube into the subgroup `<U,D,R2,F2,L2,B2>`; phase 2
  finishes inside that subgroup. One search per cube keeps improving on
  the best solution found until a deterministic **node-count budget**
  (10,000,000 nodes per cube) is spent — never the wall clock, so two runs
  produce byte-identical output.
- **Determinism and limits.** Node 22, builtins only, no network, no clock
  reads. Table construction is ~2 s; the whole practice set solves in
  ~6 s on this machine, well inside the grader's 60 s wall budget.

## Practice-set result (verified locally)

| instance | par | this solver | house baseline |
|----------|-----|-------------|----------------|
| i001 | 14 | 16 | 21 |
| i002 | 15 | 21 | 22 |
| i003 | 14 | 20 | 22 |
| i004 | 14 | 21 | 22 |
| i005 | 16 | 19 | 22 |
| i006 | 14 | 20 | 22 |
| i007 | 14 | 20 | 22 |
| i008 | 15 | 19 | 22 |
| i009 | 16 | 20 | 22 |
| i010 | 15 | 21 | 21 |

- This solver: **653,831** (mean 654/instance), 10/10 solved, ~6.3 s.
- House baseline (first solution of at most 22 moves): **564,967**
  (mean 565/instance), 10/10 solved, ~1.9 s.
- Margin: **+88,864 (+15.7%)** over the baseline. A reward needs a score
  strictly above the baseline's, so this entry clears the bar on the
  practice set.

Every solution was verified independently by applying its moves to the
scrambled cube with a separate facelet model (derived from 3D rotations)
and checking that all faces come out uniform.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `$MAKEFUN_INPUT_DIR/<id>/cube.txt`, writes
`$MAKEFUN_OUTPUT_DIR/<id>/solution.txt` (whitespace-separated moves).
Defaults are `/input` and `/output`.

## Files

- `main.ts` — the whole solver (21,983 bytes).
- `README.md` — this file.
- `LICENSE` — MIT.

## Notes / limits

- Two-phase search is capped around 19–21 moves on these shallow
  scrambles: the optimal solution usually enters the subgroup late
  (phase-1 depth ~14–15), which the phase-1 cap of 12 cannot reach
  cheaply. A fundamentally shorter solver (e.g. IDA* with pattern
  databases) could score higher, but is a much larger build.
- The per-cube node budget is the only tuning knob that matters here:
  6M nodes scores 641k, 10M scores 654k, 20M scores 658k. 10M is the
  chosen balance of score against the grader's 60 s wall budget on a
  slower machine.
