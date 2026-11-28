# Code diff trace of each design

One folder per benchmark holds the 100 generations of its design-specific EvolveHLS run.

- `gen-NNN.patch`: the commit message of generation NNN and its code change against its parent commit. The parent is
  the tree node that the controller selected for this generation, and it is not always the previous generation. The
  message gives the summary and hypothesis of the agent, the proposal operator, the tuned hyperparameters, the cost of
  the inherited trial, the decision on the code with its reason, and the changed files.
- `final.patch`: the final evolved code against stock Bambu.
- `README.md`: one line per generation, and the final tuned hyperparameters.

Stock Bambu is PandA-Bambu at commit `380f327c` with five build fixes. [base.patch](base.patch) holds these fixes.
They change build scripts only and no HLS algorithm. All patches apply on top of them.

## Proposal operators

The `operator` field of a commit message names the proposal operator with a code. The paper (Section II) describes the
operators in words:

| Code | Proposal operator in the paper |
| --- | --- |
| `i1` | The first four generations each create one draft from the original code. |
| `m1` | The agent adds a new mechanism to the heuristic. |
| `m2` | The agent changes thresholds, weights, or constants. |
| `e2` | The agent reuses an idea from another low-cost revision. The hash after `e2` names that revision. |
| `s1` | The agent proposes the next change from the edits and costs along the path from the root to the parent. |
| `e1` | A child that progressive widening adds reuses ideas from revisions in other branches. The three hashes after `e1` name these revisions. |

The four generations of a selected leaf apply `m1`, `m2`, `e2`, and `s1` in turn.

## Terms of the commit messages

The commit messages are the records of the runs, and they use the names of the implementation. The paper uses these
terms:

| In the commit messages | In the paper |
| --- | --- |
| `itr-count` | generation |
| origin, `origin commit` | root: the original code |
| `parent commit` | parent |
| `best commit`, incumbent | best accepted code |
| `tuned config`, flags, knobs | tuned hyperparameters |
| pre-run | initial tuning |
| attribution trial | inherited trial |
| reference trial | diagnostic trial |
| `nangate45: score` | cost of the inherited trial |
| `best`, bar | cost of the best accepted code, which the inherited trial must go below |
| `t001`, `t002`, ... | trials of the generation |
| component | active stage |
| `verification` | validity of the result |
| `decision: accept`, `decision: reject` | the code is accepted, the code is rejected |
| `targeted files` | files that the code change edits |
| `experiment` | name of the run (lane = one of six run drivers that ran in parallel) |
| `nangate45` | Nangate45 cell library |
| `suite fingerprint` | hash of the evaluation inputs |

## Benchmarks

| Benchmark | Accepted generations | Final cost | Final code from |
| --- | ---: | ---: | --- |
| [`2mm`](2mm/README.md) | 4 | 0.532 | generation 46 |
| [`3mm`](3mm/README.md) | 3 | 0.361 | generation 95 |
| [`adi`](adi/README.md) | 4 | 0.709 | generation 84 |
| [`atax`](atax/README.md) | 2 | 0.546 | generation 39 |
| [`bicg`](bicg/README.md) | 3 | 0.585 | generation 36 |
| [`cholesky`](cholesky/README.md) | 3 | 0.621 | generation 10 |
| [`correlation`](correlation/README.md) | 3 | 0.570 | generation 56 |
| [`covariance`](covariance/README.md) | 5 | 0.560 | generation 82 |
| [`deriche`](deriche/README.md) | 4 | 0.539 | generation 40 |
| [`doitgen`](doitgen/README.md) | 3 | 0.616 | generation 36 |
| [`durbin`](durbin/README.md) | 2 | 0.760 | generation 50 |
| [`fdtd-2d`](fdtd-2d/README.md) | 3 | 0.592 | generation 17 |
| [`floyd-warshall`](floyd-warshall/README.md) | 3 | 0.441 | generation 83 |
| [`gemm`](gemm/README.md) | 4 | 0.563 | generation 45 |
| [`gemver`](gemver/README.md) | 6 | 0.477 | generation 84 |
| [`gesummv`](gesummv/README.md) | 7 | 0.526 | generation 88 |
| [`gramschmidt`](gramschmidt/README.md) | 4 | 0.524 | generation 34 |
| [`heat-3d`](heat-3d/README.md) | 5 | 0.493 | generation 52 |
| [`jacobi-1d`](jacobi-1d/README.md) | 4 | 0.344 | generation 52 |
| [`jacobi-2d`](jacobi-2d/README.md) | 6 | 0.368 | generation 47 |
| [`lu`](lu/README.md) | 2 | 0.528 | generation 95 |
| [`ludcmp`](ludcmp/README.md) | 4 | 0.449 | generation 84 |
| [`mvt`](mvt/README.md) | 8 | 0.415 | generation 97 |
| [`nussinov`](nussinov/README.md) | 2 | 0.694 | generation 38 |
| [`seidel-2d`](seidel-2d/README.md) | 0 | 0.741 | stock Bambu (no accepted code) |
| [`symm`](symm/README.md) | 1 | 0.619 | generation 15 |
| [`syr2k`](syr2k/README.md) | 1 | 0.557 | generation 2 |
| [`syrk`](syrk/README.md) | 4 | 0.552 | generation 13 |
| [`trisolv`](trisolv/README.md) | 2 | 0.526 | generation 94 |
| [`trmm`](trmm/README.md) | 1 | 0.653 | generation 6 |
