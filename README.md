# Rubik's Cube Solver — make.fun bounty entry

[![make.fun bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/bowxxx/rubiks-cube-solver-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/bowxxx/rubiks-cube-solver-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-20261206)

Entry for the make.fun bounty at https://make.fun/bounty/rubiks-cube-solver-01-run-20261206
("Build the best Rubik's Cube solver, 6 December 2026").

## Approach

`main.ts` is a self-contained Node 22 program (standard library only) written
from scratch for this bounty. It models the cube geometrically: every facelet
gets a 3D position and normal, the 18 moves are layer rotations, and the
cubie permutation/orientation tables are derived from that geometry at
startup. On top of the cubie model it runs a Kociemba-style two-phase search:

- Phase 1 drives corner twist, edge flip and the UD-slice edges into the
  phase-2 subgroup, guided by breadth-first pruning tables
  (twist×slice, flip×slice and twist×flip) built at runtime.
- Phase 2 solves inside the subgroup with the 10 subgroup moves, guided by
  corner-permutation×slice-permutation and edge-permutation×slice-permutation
  pruning tables.
- The search enumerates phase-1 solutions of increasing depth and keeps
  improving the best total solution until a fixed, deterministic work budget
  (counted in search nodes, never wall-clock time) is spent on each cube, so
  repeated runs produce byte-identical output.
- The whole search runs on six equivalent forms of each cube — three choices
  of which axis plays the U/D role, times the cube and its inverse — and the
  shortest solution found, mapped back to the original cube and verified
  against it, is the answer.

It reads `/input/i001` … `/input/i010` (`cube.txt`, 54-letter facelet string)
and writes `/output/<id>/solution.txt` for each.

## License

MIT — see `LICENSE`.
