# EvolveHLS: Supplementary material

This repository holds the supplementary material of the EvolveHLS paper.

Contents:

1. [Tool revisions](#tool-revisions)
2. [Benchmarks](#benchmarks)
3. [Hyperparameters](#hyperparameters)
4. [Framework parameters](#framework-parameters)
5. [Cost reduction from code and from hyperparameters](#cost-reduction-from-code-and-from-hyperparameters)
6. [Code diff trace](#code-diff-trace)
7. [Optimization runtime and tokens](#optimization-runtime-and-tokens)
8. [Transfer to unseen designs: family rule and best of four](#transfer-to-unseen-designs-family-rule-and-best-of-four)
9. [Time of the family rule on one unseen design](#time-of-the-family-rule-on-one-unseen-design)
10. [Stage profiles](#stage-profiles)
11. [Number of families: heat maps for k = 1 to 6](#number-of-families-heat-maps-for-k--1-to-6)

## Tool revisions

Paper: Experimental Setup, platform and tools.

| Item | Revision |
| --- | --- |
| Server | One AMD EPYC 7713 64-core processor, Ubuntu 22.04.4 LTS |
| Agent harness and LLM | Claude Code with Claude Opus 5 (`claude-opus-5`) |
| HLS compiler | PandA-Bambu at commit `380f327c`, built with GCC 13.3.0 |
| C frontend of Bambu | Clang 16.0.4 |
| C/RTL co-simulation | Verilator 5.026 |
| Logic synthesis | Yosys 0.67 (`2d1509d1b`) |
| Timing analysis | OpenROAD `26Q3-1305-gf552262465` |
| Synthesis flow | OpenROAD-flow-scripts revision `6101364b2d79` |
| Cell library | Nangate45, typical corner |
| Hyperparameter tuner | OpenTuner revision `b6597860b98c` |

## Benchmarks

Paper: Experimental Setup, benchmarks and cost.

The 30 PolyBench/C benchmarks by suite category. The suite categories are separate from the design families.

| PolyBench suite category | Count | Benchmarks |
| --- | ---: | --- |
| Data Mining | 2 | `correlation`, `covariance` |
| Linear Algebra: BLAS | 7 | `gemm`, `gemver`, `gesummv`, `symm`, `syr2k`, `syrk`, `trmm` |
| Linear Algebra: Kernels | 6 | `2mm`, `3mm`, `atax`, `bicg`, `doitgen`, `mvt` |
| Linear Algebra: Solvers | 6 | `cholesky`, `durbin`, `gramschmidt`, `lu`, `ludcmp`, `trisolv` |
| Medley | 3 | `deriche`, `floyd-warshall`, `nussinov` |
| Stencils | 6 | `adi`, `fdtd-2d`, `heat-3d`, `jacobi-1d`, `jacobi-2d`, `seidel-2d` |

## Hyperparameters

Paper: Experimental Setup, Bambu hyperparameters.

The table lists the 27 Bambu hyperparameters: nine high-level algorithm choices and eighteen lower-level
hyperparameters of the four compiler stages or shared across them. It also lists clock scale $\alpha$, which is not a
Bambu hyperparameter. EvolveHLS introduces clock scale and tunes it together with the Bambu hyperparameters. It sets
the requested clock period $\alpha \times 5$ ns that Bambu and the synthesis flow receive.
The last column gives the key of each hyperparameter in the tuned hyperparameters of the
[code diff trace](code_diffs/README.md).

| Group | Hyperparameter | Choices | Key |
| --- | --- | --- | --- |
| Clock-period control (EvolveHLS, not Bambu) | Clock scale | Real [0.5, 2.0] | `clock_scale` |
| High-level algorithm choices | Scheduler | List priorities 0, 1, 2; SDC | `scheduler` |
| | Module binding | Weighted TS; weighted coloring; coloring; TTT (standard, fast, v2); TS; bipartite matching; unique | `module_binding` |
| | Register allocation | Weighted TS; weighted coloring; coloring; chordal coloring; bipartite matching; TTT; unique | `register_allocation` |
| | Optimization level | `O1`, `O2`, `O3`, `Os` | `opt_level` |
| | Memory policy | `ALL_BRAM`, `LSS`, `GSS`, `GLSS`, `NO_BRAM` | `memory_policy` |
| | Memory channels | `MEM_ACC_11`:1; `MEM_ACC_N1`:2; `MEM_ACC_NN`:2 or 4 | `channels` |
| | Integer division | `NR`, `nr1`, `nr2`, `as`, `none` | `hls_div` |
| | Floating-point division | `SRT4`, `G` | `hls_fpdiv` |
| | Constant-division lowering | `auto`, `llvm_magic`, `linarch`, `btcd` | `constdiv_lowering_mode` |
| Function allocation | Function proxies | Off, on | `function_proxy` |
| Module allocation | Timing model | `EC`, `SIMPLE` | `timing_model` |
| | BRAM high latency | Off, 3, 4 | `bram_high_latency` |
| | ROM duplication | Off, on | `rom_duplication` |
| | Disable asynchronous memories | Off, on | `no_async_memories` |
| | Distributed-RAM threshold | Integer [32, 2048] | `distram_threshold` |
| Scheduling | Clock-period resource fraction | Real [0.6, 1.0] | `cprf` |
| | Multiplexer margin | Real [0.0, 1.0] | `mux_margins` |
| | Disable operation chaining | Off, on | `no_chaining` |
| | Disable memory chaining | Off, on | `no_chain_memories` |
| Binding | Shared input registers | Off, on | `shared_input_registers` |
| Shared across stages | FSM encoding | `auto`, `one-hot`, `binary` | `fsm_encoding` |
| | Registered inputs | `auto`, `yes`, `no` | `registered_inputs` |
| | Inlining cost limit | Integer [10, 1000] | `inline_max_cost` |
| | FSMX | Off, on | `enable_fsmx` |
| | Constant multiplication | Off, on | `constmul_enable` |
| | KCM multiplication | Off, on | `constmul_kcm_enable` |
| | Constant arithmetic score | `weighted`, `area`, `delay`, `atp` | `constmultdiv_score` |

## Framework parameters

Paper: Experimental Setup, EvolveHLS budget.

| Parameter | Value |
| --- | ---: |
| Latency weight $w_{\mathrm{L}}$ | 0.6 |
| Area weight $w_{\mathrm{A}}$ | 0.4 |
| OpenTuner trial requests of initial tuning | 300 |
| Maximum concurrent trials of initial tuning | 32 |
| Generations of code evolution $G$ | 100 |
| Drafts from the original code (first generations) | 4 |
| Initial exploration weight $\lambda_0$ | 0.1 |
| Progressive-widening exponent $\beta$ | 0.5 |
| Elite pool size | 10 |
| Subtrees of the root for a child that progressive widening adds | 3 |
| Maximum proposal trials per generation | 8 |
| High-level choices that the agent can change per generation | 1 |
| Trial timeout | 3,600 s |

Reused ideas come from an elite pool of ten revisions and, for a child that progressive widening adds, from three
subtrees of the root.

## Cost reduction from code and from hyperparameters

Paper: Results, design-specific EvolveHLS (the 62.2% split).

Initial tuning with OpenTuner gives the cost after initial tuning. The 100 generations of code evolution then lower it
to the final cost. We split this drop between the code and the hyperparameters with the rule of the paper:

- In a generation that accepts code, the code gets $C(P,\theta)-C(P',\theta)$, the drop from the cost before the
  generation to the cost of the inherited trial. The inherited trial uses the new code $P'$ with the unchanged tuned
  hyperparameters $\theta$. The hyperparameters get the rest of the drop in that generation.
- In a generation that rejects code, the code gets 0. The hyperparameters get the drop of the retest on the retained
  code.

The 103 accepted generations lower the cost on 29 of the 30 benchmarks. The code share is above the
hyperparameter share on 11 of them. The shares of the Mean row use the summed drops of the 30 benchmarks.

| Benchmark | Cost after initial tuning | Final cost | Drop from code | Drop from hyperparameters | Code share (%) | Hyperparameter share (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `2mm` | 0.606 | 0.532 | 0.0588 | 0.0148 | 79.9 | 20.1 |
| `3mm` | 0.611 | 0.361 | 0.0443 | 0.205 | 17.7 | 82.3 |
| `adi` | 0.731 | 0.709 | 0.0166 | 0.00525 | 76.0 | 24.0 |
| `atax` | 0.648 | 0.546 | 0.0255 | 0.0765 | 25.0 | 75.0 |
| `bicg` | 0.725 | 0.585 | 0.0457 | 0.0946 | 32.6 | 67.4 |
| `cholesky` | 0.811 | 0.621 | 0.0624 | 0.128 | 32.8 | 67.2 |
| `correlation` | 0.723 | 0.570 | 0.118 | 0.0362 | 76.5 | 23.5 |
| `covariance` | 0.682 | 0.560 | 0.0716 | 0.0502 | 58.8 | 41.2 |
| `deriche` | 0.712 | 0.539 | 0.0174 | 0.156 | 10.0 | 90.0 |
| `doitgen` | 0.768 | 0.616 | 0.122 | 0.0307 | 79.8 | 20.2 |
| `durbin` | 0.876 | 0.760 | 0.0275 | 0.0889 | 23.6 | 76.4 |
| `fdtd-2d` | 0.725 | 0.592 | 0.0454 | 0.0876 | 34.1 | 65.9 |
| `floyd-warshall` | 0.846 | 0.441 | 0.237 | 0.168 | 58.5 | 41.5 |
| `gemm` | 0.732 | 0.563 | 0.0730 | 0.0963 | 43.1 | 56.9 |
| `gemver` | 0.744 | 0.477 | 0.0951 | 0.172 | 35.7 | 64.3 |
| `gesummv` | 0.668 | 0.526 | 0.0408 | 0.101 | 28.8 | 71.2 |
| `gramschmidt` | 0.752 | 0.524 | 0.136 | 0.0922 | 59.6 | 40.4 |
| `heat-3d` | 0.774 | 0.493 | 0.159 | 0.122 | 56.5 | 43.5 |
| `jacobi-1d` | 0.809 | 0.344 | 0.0840 | 0.381 | 18.1 | 81.9 |
| `jacobi-2d` | 0.705 | 0.368 | 0.138 | 0.198 | 41.0 | 59.0 |
| `lu` | 0.648 | 0.528 | 0.0442 | 0.0755 | 36.9 | 63.1 |
| `ludcmp` | 0.691 | 0.449 | 0.0416 | 0.201 | 17.2 | 82.8 |
| `mvt` | 0.656 | 0.415 | 0.164 | 0.0761 | 68.4 | 31.6 |
| `nussinov` | 0.852 | 0.694 | 0.00247 | 0.155 | 1.57 | 98.4 |
| `seidel-2d` | 0.796 | 0.741 | 0.00 | 0.0553 | 0.00 | 100 |
| `symm` | 0.783 | 0.619 | 0.0224 | 0.142 | 13.6 | 86.4 |
| `syr2k` | 0.633 | 0.557 | 0.0416 | 0.0337 | 55.2 | 44.8 |
| `syrk` | 0.708 | 0.552 | 0.145 | 0.0109 | 93.0 | 6.99 |
| `trisolv` | 0.831 | 0.526 | 0.00325 | 0.301 | 1.07 | 98.9 |
| `trmm` | 0.747 | 0.653 | 0.00697 | 0.0872 | 7.40 | 92.6 |
| **Mean** | 0.733 | 0.549 | 0.0696 | 0.115 | 37.8 | 62.2 |

## Code diff trace

Paper: Results, design-specific EvolveHLS.

[code_diffs/](code_diffs/README.md) holds the code change of each of the 100 generations of each design, with the
reasoning of the agent and the decision, and the final evolved code of each design.

## Optimization runtime and tokens

Paper: Results, optimization time and tokens.

### One design-specific EvolveHLS run

Times are elapsed hours of one run, from the start of the stock build to the final tuned hyperparameters. Each
instant of a run counts in one column:

- **Initial tuning**: the OpenTuner session of 300 trial requests.
- **Code evolution**: the 100 generations, in which the LLM agent edits the code and proposes the hyperparameters.
  Three columns split them:
  - **Code edits**: agent work in a generation before its first trial, except the hyperparameter proposals.
  - **Hyperparameter proposals**: agent steps before the first trial that read the tuning feedback or write proposed
    hyperparameters, and the rebuild and measurement of the retained code between generations.
  - **Trials**: from the first trial of a generation to its end (trials, cost, commit), and attempts that resume an
    interrupted generation.
- **Other active work**: the stock build before initial tuning, the time from initial tuning to the first generation,
  and gaps between generations with no logged wait and no restart.
- **Interruptions and waits**: logged waits, such as usage-limit waits, and the gaps in which the driver restarted.
- **Summed worker time**: the sum of the durations of all trials. Trials run in parallel, so this sum is above the
  elapsed total.

| Benchmark | Initial tuning | Code evolution: code edits | Code evolution: hyperparameter proposals | Code evolution: trials | Other active work | Interruptions and waits | Total | Summed worker time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2mm` | 1.16 | 19.4 | 3.34 | 15.6 | 0.365 | 0.00 | 39.9 | 66.6 |
| `3mm` | 3.26 | 20.7 | 3.88 | 9.41 | 0.0956 | 0.00 | 37.4 | 111 |
| `adi` | 3.28 | 19.5 | 3.82 | 12.9 | 0.259 | 0.00 | 39.7 | 142 |
| `atax` | 0.976 | 18.5 | 3.30 | 9.95 | 0.141 | 0.00 | 32.8 | 55.0 |
| `bicg` | 3.09 | 18.5 | 4.03 | 11.2 | 0.326 | 0.00 | 37.1 | 125 |
| `cholesky` | 1.42 | 18.2 | 5.14 | 12.5 | 0.147 | 0.00 | 37.5 | 82.4 |
| `correlation` | 2.72 | 22.1 | 5.94 | 13.8 | 0.179 | 0.00 | 44.7 | 138 |
| `covariance` | 1.05 | 17.7 | 3.93 | 11.8 | 0.138 | 0.00 | 34.6 | 68.0 |
| `deriche` | 3.26 | 16.2 | 9.32 | 15.7 | 0.142 | 0.00 | 44.6 | 174 |
| `doitgen` | 1.43 | 22.8 | 6.28 | 12.6 | 0.174 | 0.0132 | 43.3 | 88.4 |
| `durbin` | 0.963 | 19.8 | 6.46 | 12.5 | 0.132 | 0.167 | 40.0 | 84.0 |
| `fdtd-2d` | 0.958 | 18.6 | 4.51 | 12.4 | 0.128 | 0.00 | 36.6 | 70.4 |
| `floyd-warshall` | 1.00 | 20.4 | 6.06 | 12.9 | 0.133 | 0.0295 | 40.5 | 77.6 |
| `gemm` | 0.930 | 19.9 | 4.36 | 10.6 | 0.114 | 0.00 | 36.0 | 58.7 |
| `gemver` | 0.944 | 18.3 | 4.53 | 10.6 | 0.147 | 0.00 | 34.5 | 64.1 |
| `gesummv` | 0.964 | 15.8 | 4.12 | 12.0 | 0.112 | 0.00 | 33.1 | 64.6 |
| `gramschmidt` | 1.06 | 19.5 | 5.20 | 14.6 | 0.132 | 0.00 | 40.5 | 84.9 |
| `heat-3d` | 2.19 | 23.0 | 5.06 | 15.2 | 0.225 | 0.00 | 45.6 | 106 |
| `jacobi-1d` | 2.13 | 18.4 | 5.90 | 13.5 | 0.411 | 11.0 | 51.4 | 96.2 |
| `jacobi-2d` | 2.20 | 21.2 | 7.38 | 12.6 | 0.119 | 1.86 | 45.4 | 123 |
| `lu` | 1.30 | 19.5 | 4.50 | 10.1 | 0.179 | 0.00 | 35.6 | 81.0 |
| `ludcmp` | 1.38 | 21.2 | 6.85 | 13.8 | 0.129 | 0.00 | 43.3 | 106 |
| `mvt` | 1.27 | 20.2 | 4.14 | 12.2 | 0.176 | 0.00 | 38.0 | 77.8 |
| `nussinov` | 0.824 | 20.5 | 5.27 | 11.7 | 0.173 | 1.91 | 40.3 | 71.8 |
| `seidel-2d` | 2.07 | 20.7 | 6.27 | 12.2 | 0.224 | 0.0157 | 41.4 | 109 |
| `symm` | 0.973 | 17.4 | 3.35 | 10.1 | 0.113 | 0.00 | 32.0 | 58.8 |
| `syr2k` | 1.44 | 19.3 | 3.09 | 10.3 | 0.168 | 0.00 | 34.3 | 74.1 |
| `syrk` | 1.36 | 24.5 | 3.71 | 10.4 | 0.253 | 0.00 | 40.2 | 65.6 |
| `trisolv` | 1.38 | 22.1 | 3.95 | 11.7 | 0.129 | 0.00 | 39.3 | 66.4 |
| `trmm` | 1.38 | 20.9 | 5.76 | 11.9 | 0.161 | 0.00 | 40.1 | 81.7 |
| **Mean** | 1.61 | 19.8 | 4.98 | 12.2 | 0.177 | 0.500 | 39.3 | 89.1 |

Mean LLM tokens of one run, in millions. Input includes uncached input and cache creation. Cached counts cache reads.
Output includes reasoning tokens.

| Benchmark | Input (M) | Cached (M) | Output (M) | Total (M) |
| --- | ---: | ---: | ---: | ---: |
| `2mm` | 15.9 | 693 | 6.11 | 715 |
| `3mm` | 16.0 | 679 | 6.32 | 701 |
| `adi` | 21.1 | 956 | 6.21 | 983 |
| `atax` | 15.2 | 634 | 5.93 | 655 |
| `bicg` | 18.6 | 785 | 6.53 | 810 |
| `cholesky` | 18.4 | 747 | 6.07 | 772 |
| `correlation` | 18.9 | 831 | 6.47 | 856 |
| `covariance` | 17.5 | 708 | 5.90 | 731 |
| `deriche` | 13.5 | 511 | 4.93 | 529 |
| `doitgen` | 18.9 | 799 | 6.79 | 825 |
| `durbin` | 18.0 | 707 | 5.76 | 730 |
| `fdtd-2d` | 18.3 | 792 | 6.13 | 817 |
| `floyd-warshall` | 21.7 | 993 | 6.16 | 1,020 |
| `gemm` | 21.0 | 954 | 6.49 | 982 |
| `gemver` | 15.0 | 625 | 5.79 | 646 |
| `gesummv` | 14.7 | 586 | 5.63 | 607 |
| `gramschmidt` | 21.5 | 1,050 | 6.33 | 1,080 |
| `heat-3d` | 19.5 | 815 | 6.71 | 841 |
| `jacobi-1d` | 22.2 | 884 | 5.51 | 911 |
| `jacobi-2d` | 15.9 | 652 | 6.00 | 674 |
| `lu` | 15.1 | 615 | 5.70 | 636 |
| `ludcmp` | 15.4 | 614 | 5.83 | 635 |
| `mvt` | 20.3 | 883 | 5.88 | 909 |
| `nussinov` | 16.0 | 668 | 6.07 | 690 |
| `seidel-2d` | 21.5 | 922 | 6.22 | 949 |
| `symm` | 20.1 | 864 | 5.75 | 890 |
| `syr2k` | 20.8 | 922 | 6.24 | 949 |
| `syrk` | 20.8 | 950 | 7.80 | 978 |
| `trisolv` | 20.0 | 923 | 7.27 | 950 |
| `trmm` | 21.9 | 996 | 6.40 | 1,020 |
| **Mean** | 18.5 | 792 | 6.16 | 817 |

### One-time offline step of family-specific EvolveHLS

Each fold builds its families and library from its 29 source designs. The values are means over the 30 folds. The
folds use 8 different sets of four representatives, whose runs take
152 h to 166 h. Family identification makes no LLM call.

| Part of the one-time offline step | Time (h) | Tokens (B) |
| --- | ---: | ---: |
| EvolveHLS runs of the four representatives | 155 | 3.89 |
| OpenTuner runs of the 29 source designs, 3,000 trial requests each | 332 | 0 |
| 812 transfer-response runs (29 × 28 pairs of source designs) | 51.8 | 0 |
| **Total** | 539 | 3.89 |

For one unseen design, family-specific EvolveHLS needs 23.3 min and no tokens (next section). Design-specific
EvolveHLS needs 39.3 h and 817 M tokens.

## Transfer to unseen designs: family rule and best of four

Paper: Results, transfer to unseen designs (Table II, columns EH-FS; Table III, family rule and best of four).

Each of the 30 benchmarks is the unseen design of one fold. The other 29 benchmarks give the four families, the family
rule, and the four representatives of the fold (paper Section III). The unseen design takes the evolved code and the
tuned hyperparameters of the representative of its predicted family, with no further evolution or tuning.

- **Cost, $L/L_0$, and $A/A_0$**: the measured values of the transfer, relative to stock Bambu (1.00).
- **Failed transfer**: the build fails, C/RTL co-simulation fails, or the hardware does not meet the 5 ns timing
  requirement. A failed transfer has the cost 1.00. The family rule has no failed transfer.
- **Best of four**: the four representatives of the fold run once each, and the lowest cost is kept. The last two
  columns give that cost and its representative.

The Mean row gives the Mean row of paper Table II (columns EH-FS): cost 0.701 (29.9% below stock Bambu), $L/L_0$
0.669, and $A/A_0$ 0.749. The cost 0.701 and the best-of-four cost 0.602 are the costs of paper Table III(a).

The paper prints the values of the table below in two ways:

- **Rows of paper Table II**: a value above 1.00 is printed as 1.00. These values are the cost of `floyd-warshall`
  (1.03) and the $L/L_0$ of `floyd-warshall` (1.09), `deriche` (1.16), and `nussinov` (1.05).
- **Mean row of paper Table II and costs of paper Table III**: they use the measured values, without the fallback.
  `floyd-warshall` counts with the cost 1.03 and the $L/L_0$ 1.09 there.

The means do not use the fallback value, because a mean measures the transfers themselves. A failed transfer gives no
valid hardware and has no measured cost, so it takes the stock cost 1.00. A valid transfer has a measured cost, and the
mean keeps this cost, also when it is above 1.00. Thus the mean shows each transfer that is worse than stock Bambu, and
the fallback does not hide it.

| Unseen design | Predicted family | Representative used | Cost | $L/L_0$ | $A/A_0$ | Best of four: cost | Best of four: representative |
| --- | :-: | --- | ---: | ---: | ---: | ---: | --- |
| `2mm` | F0 | `syr2k` | 0.595 | 0.468 | 0.784 | 0.485 | `gramschmidt` |
| `3mm` | F0 | `syr2k` | 0.559 | 0.538 | 0.589 | 0.346 | `gramschmidt` |
| `adi` | F1 | `deriche` | 0.924 | 0.994 | 0.818 | 0.878 | `syrk` |
| `atax` | F2 | `syrk` | 0.538 | 0.417 | 0.719 | 0.497 | `gramschmidt` |
| `bicg` | F2 | `syrk` | 0.581 | 0.436 | 0.799 | 0.547 | `gramschmidt` |
| `cholesky` | F3 | `gramschmidt` | 0.699 | 0.650 | 0.773 | 0.640 | `syrk` |
| `correlation` | F1 | `adi` | 0.889 | 0.945 | 0.806 | 0.655 | `syrk` |
| `covariance` | F3 | `gramschmidt` | 0.544 | 0.497 | 0.616 | 0.544 | `gramschmidt` |
| `deriche` | F3 | `cholesky` | 0.971 | 1.16 | 0.688 | 0.745 | `adi` |
| `doitgen` | F2 | `syrk` | 0.653 | 0.565 | 0.786 | 0.638 | `gramschmidt` |
| `durbin` | F3 | `gramschmidt` | 0.798 | 0.801 | 0.793 | 0.776 | `syrk` |
| `fdtd-2d` | F0 | `syr2k` | 0.682 | 0.671 | 0.699 | 0.573 | `gramschmidt` |
| `floyd-warshall` | F2 | `bicg` | 1.03 | 1.09 | 0.932 | 0.647 | `jacobi-2d` |
| `gemm` | F0 | `syr2k` | 0.633 | 0.558 | 0.746 | 0.560 | `gramschmidt` |
| `gemver` | F0 | `syr2k` | 0.650 | 0.629 | 0.681 | 0.504 | `syrk` |
| `gesummv` | F2 | `bicg` | 0.641 | 0.561 | 0.762 | 0.504 | `gramschmidt` |
| `gramschmidt` | F3 | `cholesky` | 0.761 | 0.767 | 0.751 | 0.570 | `syrk` |
| `heat-3d` | F0 | `gemver` | 0.546 | 0.436 | 0.710 | 0.546 | `gemver` |
| `jacobi-1d` | F0 | `syr2k` | 0.751 | 0.697 | 0.833 | 0.751 | `syr2k` |
| `jacobi-2d` | F0 | `syr2k` | 0.689 | 0.708 | 0.660 | 0.419 | `syrk` |
| `lu` | F3 | `gramschmidt` | 0.562 | 0.504 | 0.650 | 0.562 | `gramschmidt` |
| `ludcmp` | F1 | `adi` | 0.789 | 0.841 | 0.710 | 0.437 | `gramschmidt` |
| `mvt` | F2 | `syrk` | 0.457 | 0.329 | 0.650 | 0.446 | `gramschmidt` |
| `nussinov` | F0 | `syr2k` | 0.965 | 1.05 | 0.843 | 0.928 | `adi` |
| `seidel-2d` | F3 | `gramschmidt` | 0.826 | 0.944 | 0.647 | 0.800 | `syrk` |
| `symm` | F0 | `syr2k` | 0.662 | 0.564 | 0.810 | 0.579 | `gramschmidt` |
| `syr2k` | F2 | `syrk` | 0.562 | 0.446 | 0.737 | 0.543 | `gramschmidt` |
| `syrk` | F2 | `bicg` | 0.666 | 0.558 | 0.828 | 0.558 | `gramschmidt` |
| `trisolv` | F3 | `gramschmidt` | 0.723 | 0.658 | 0.822 | 0.703 | `syrk` |
| `trmm` | F2 | `bicg` | 0.682 | 0.595 | 0.813 | 0.672 | `syr2k` |
| **Mean** | | | 0.701 | 0.669 | 0.749 | 0.602 | |

### Other ways to select the library entry

Paper: Results, alternatives to the family rule (Table III(b)). All selections use the same 30 folds. A failed transfer
has the cost 1.00, and every other transfer has its measured cost, also when this cost is above 1.00. The mean cost
does not use the fallback value, for the reason given above.

| Selection of the library entry | HLS runs per unseen design | Failed transfers | Failed (%) | Mean cost |
| --- | ---: | ---: | ---: | ---: |
| Family rule | 1 | 0 of 30 | 0.00 | 0.701 |
| Best of four | 4 | 0 of 30 | 0.00 | 0.602 |
| Random library entry | 1 | 131 of 870 | 15.1 | 0.817 |
| Random representative | 1 | 13 of 120 | 10.8 | 0.799 |
| One family | 1 | 5 of 30 | 16.7 | 0.697 |

- **Random library entry**: the mean over the 29 library entries of the other designs, each used alone on the unseen
  design (30 × 29 = 870 transfers).
- **Random representative**: the mean over the four representatives of the fold (30 × 4 = 120 transfers).
- **One family**: all designs share one family. The representative is the design whose tuned hyperparameters give the
  lowest mean cost on the other 29 designs. It is `gramschmidt` in 28 folds, `syr2k` in one, and `bicg` in one. Its
  transfers fail on `adi`, `correlation`, `deriche`, `jacobi-1d`, and `nussinov`.
- **Best of four** has a failed transfer only if all four representatives fail on the unseen design.

### Transfer error and clustering error

Paper: Results, transfer error and clustering error.

The **lowest-cost set** is the set of four library entries with the lowest mean cost over the 30 designs. An
exhaustive search over all sets of four gives `fdtd-2d`, `gramschmidt`, `syrk`, and `trisolv`. Each design takes the
lowest cost of the four entries, and it does not use its own entry.

| Value | Mean cost over the 30 designs |
| --- | ---: |
| Design-specific EvolveHLS | 0.550 |
| Lowest-cost set of four | 0.564 |
| Family rule | 0.701 |
| Transfer error: lowest-cost set above design-specific EvolveHLS | 0.0142 |
| Clustering error: family rule above the lowest-cost set | 0.137 |

The clustering error is 90.6% of the sum of the two errors. For this comparison, the cost of design-specific EvolveHLS
is the cost of each library entry on its own design in the transfer runs (mean 0.550). The final cost of the
design-specific runs has the mean 0.549 (paper Table II). The errors and the share come from the values before
rounding.

## Time of the family rule on one unseen design

Paper: Results, optimization time and tokens (the family rule is 101× faster than design-specific EvolveHLS).

The family rule classifies the unseen design from one run of stock Bambu. It then needs one HLS run, the transfer
(paper Table III, row #HLS runs). Its time covers the stock run, the transfer, the validation, and any fallback:

- **Stock run**: stock Bambu with default hyperparameters on the unseen design. The family rule takes its features
  from the design and from this run.
- **Transfer**: the HLS run with the evolved code and tuned hyperparameters of the representative of the predicted
  family.
- **Validation**: C/RTL co-simulation, synthesis, and the timing check of the transfer. The transfer column includes
  it.
- **Fallback**: a design falls back to the stock result with the cost 1.00 when its transfer fails C/RTL
  co-simulation or timing, or has a cost above 1.00 (paper Section III). A fallback adds no run.

With the family rule, every transfer is valid: the build succeeds, C/RTL co-simulation passes, and the hardware meets
the timing requirement. The transfer to `floyd-warshall` has the cost 1.03, above 1.00, so it falls back to the
stock result, and paper Table II prints its cost as 1.00. The Failed row of paper Table III counts invalid transfers
only: a failed build, a failed C/RTL co-simulation, or a missed timing requirement.

The feature extraction and the rule lookup read the outputs of the stock run and have no time record of their own.
The design-specific column is the elapsed time of the full EvolveHLS run on the same benchmark (previous section). The
Mean row gives the ratio of the two means.

| Unseen design | Representative used | Stock run (min) | Transfer and validation (min) | Family rule (min) | Design-specific EvolveHLS (h) | Ratio |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `2mm` | `syr2k` | 20.3 | 2.97 | 23.3 | 39.9 | 103 |
| `3mm` | `syr2k` | 20.5 | 4.08 | 24.6 | 37.4 | 91.3 |
| `adi` | `deriche` | 21.1 | 5.55 | 26.7 | 39.7 | 89.3 |
| `atax` | `syrk` | 20.2 | 13.1 | 33.3 | 32.8 | 59.1 |
| `bicg` | `syrk` | 20.2 | 13.3 | 33.5 | 37.1 | 66.4 |
| `cholesky` | `gramschmidt` | 20.5 | 8.19 | 28.7 | 37.5 | 78.3 |
| `correlation` | `adi` | 20.9 | 22.1 | 43.0 | 44.7 | 62.4 |
| `covariance` | `gramschmidt` | 20.6 | 8.39 | 29.0 | 34.6 | 71.6 |
| `deriche` | `cholesky` | 22.2 | 8.80 | 31.0 | 44.6 | 86.3 |
| `doitgen` | `syrk` | 19.6 | 11.6 | 31.2 | 43.3 | 83.1 |
| `durbin` | `gramschmidt` | 20.1 | 8.98 | 29.0 | 40.0 | 82.7 |
| `fdtd-2d` | `syr2k` | 19.8 | 4.28 | 24.1 | 36.6 | 91.1 |
| `floyd-warshall` | `bicg` | 20.3 | 12.0 | 32.4 | 40.5 | 75.1 |
| `gemm` | `syr2k` | 20.1 | 3.95 | 24.1 | 36.0 | 89.7 |
| `gemver` | `syr2k` | 9.26 | 4.13 | 13.4 | 34.5 | 155 |
| `gesummv` | `bicg` | 9.01 | 6.49 | 15.5 | 33.1 | 128 |
| `gramschmidt` | `cholesky` | 9.18 | 10.7 | 19.9 | 40.5 | 122 |
| `heat-3d` | `gemver` | 9.08 | 7.85 | 16.9 | 45.6 | 162 |
| `jacobi-1d` | `syr2k` | 8.88 | 4.10 | 13.0 | 51.4 | 237 |
| `jacobi-2d` | `syr2k` | 8.82 | 3.83 | 12.7 | 45.4 | 215 |
| `lu` | `gramschmidt` | 8.73 | 10.9 | 19.7 | 35.6 | 109 |
| `ludcmp` | `adi` | 19.9 | 21.5 | 41.4 | 43.3 | 62.7 |
| `mvt` | `syrk` | 8.54 | 12.4 | 20.9 | 38.0 | 109 |
| `nussinov` | `syr2k` | 8.53 | 3.66 | 12.2 | 40.3 | 199 |
| `seidel-2d` | `gramschmidt` | 8.45 | 10.5 | 19.0 | 41.4 | 131 |
| `symm` | `syr2k` | 8.36 | 3.67 | 12.0 | 32.0 | 159 |
| `syr2k` | `syrk` | 8.39 | 13.2 | 21.6 | 34.3 | 95.0 |
| `syrk` | `bicg` | 8.13 | 6.18 | 14.3 | 40.2 | 169 |
| `trisolv` | `gramschmidt` | 7.95 | 10.4 | 18.4 | 39.3 | 128 |
| `trmm` | `bicg` | 7.02 | 5.78 | 12.8 | 40.1 | 188 |
| **Mean** |  | 14.5 | 8.76 | 23.3 | 39.3 | 101 |

## Stage profiles

Paper: Results, stage profiles of code evolution.

The four compiler stages are function allocation (FA), module allocation (MA), scheduling (SC), and binding (BI). Each
profile gives each stage its share of a benchmark's total, in percent:

- **Tuning profile**: the cost increase on stock Bambu when the hyperparameters that one stage owns return to their
  defaults. All other hyperparameters keep their tuned values, which are those of the family construction (OpenTuner,
  3,000 trial requests). A negative increase counts as zero.
- **Code-evolution profile**: the sum of the cost drops of the accepted code changes whose generation had that stage as
  its active stage. `seidel-2d` has no accepted code change.

A stage owns its lower-level hyperparameters of the [hyperparameter table](#hyperparameters) and the high-level
choices that act in it. The other hyperparameters belong to no stage, and the tuning profile does not revert them.

| Stage | Reverted hyperparameters |
| --- | --- |
| Function allocation (FA) | Function proxies |
| Module allocation (MA) | BRAM high latency, Disable asynchronous memories, Distributed-RAM threshold, Memory policy, ROM duplication, Timing model |
| Scheduling (SC) | Clock-period resource fraction, Disable memory chaining, Disable operation chaining, Multiplexer margin, Scheduler |
| Binding (BI) | Memory channels, Module binding, Register allocation, Shared input registers |

Mean profiles by family, as in the paper (number of benchmarks in parentheses):

| Family | Tuning FA | Tuning MA | Tuning SC | Tuning BI | Code evolution FA | Code evolution MA | Code evolution SC | Code evolution BI |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **F0** (11) | 5.00 | 63.4 | 9.87 | 21.8 | 50.0 | 21.0 | 15.2 | 13.8 |
| **F1** (5) | 9.90 | 57.9 | 16.1 | 16.1 | 20.0 | 18.2 | 11.1 | 50.6 |
| **F2** (8) | 0.00 | 47.1 | 33.9 | 18.9 | 1.16 | 26.1 | 56.2 | 16.6 |
| **F3** (6) | 0.00 | 51.8 | 24.0 | 24.2 | 27.2 | 47.4 | 10.2 | 15.1 |

**Tuning does not separate the families.** The share of the variance between the four families is
R² = 0.115 for the tuning cost increases (p = 0.335) and R² = 0.130 for the
tuning shares (p = 0.259). For the code-evolution shares it is R² = 0.216
(p = 0.0234). Each p-value comes from 20,000 permutations of the family labels.

**Tuning does not predict the stage in which code evolution helps.** The top stage of the tuning profile equals the
top stage of the code-evolution profile on 8 of the 29 benchmarks with accepted
code. Random pairs of the two profiles give 7.35 on average (p = 0.452).

The shares hide the size of each effect. The median sum of the four tuning values of a benchmark is 0.557. The median
sum of the four code-evolution values is 0.0456.

Profiles of each benchmark:

| Benchmark | Family | Tuning FA | Tuning MA | Tuning SC | Tuning BI | Code evolution FA | Code evolution MA | Code evolution SC | Code evolution BI |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2mm` | F0 | 0.00 | 78.9 | 2.38 | 18.7 | 81.8 | 0.00 | 0.00 | 18.2 |
| `3mm` | F0 | 0.00 | 41.4 | 17.2 | 41.4 | 98.7 | 1.27 | 0.00 | 0.00 |
| `doitgen` | F0 | 0.00 | 100 | 0.00 | 0.00 | 0.00 | 5.75 | 91.4 | 2.87 |
| `fdtd-2d` | F0 | 0.00 | 43.4 | 27.8 | 28.8 | 12.0 | 78.1 | 9.87 | 0.00 |
| `gemver` | F0 | 0.00 | 66.9 | 12.5 | 20.6 | 50.3 | 30.9 | 0.00 | 18.8 |
| `gesummv` | F0 | 0.00 | 96.8 | 0.00 | 3.24 | 4.94 | 2.00 | 33.5 | 59.6 |
| `heat-3d` | F0 | 16.4 | 47.4 | 9.02 | 27.2 | 75.1 | 0.00 | 7.43 | 17.5 |
| `jacobi-1d` | F0 | 0.00 | 45.6 | 7.57 | 46.9 | 83.3 | 0.00 | 0.00 | 16.7 |
| `jacobi-2d` | F0 | 20.1 | 41.9 | 1.30 | 36.8 | 92.0 | 5.25 | 0.511 | 2.25 |
| `mvt` | F0 | 18.5 | 55.6 | 20.8 | 5.02 | 52.1 | 7.69 | 24.7 | 15.5 |
| `syr2k` | F0 | 0.00 | 79.3 | 10.0 | 10.7 | 0.00 | 100 | 0.00 | 0.00 |
| `adi` | F1 | 0.00 | 56.2 | 22.4 | 21.5 | 0.00 | 0.00 | 2.52 | 97.5 |
| `correlation` | F1 | 4.23 | 65.5 | 9.91 | 20.4 | 22.1 | 71.8 | 0.00 | 6.12 |
| `deriche` | F1 | 32.8 | 41.8 | 12.8 | 12.5 | 58.1 | 0.00 | 41.9 | 0.00 |
| `durbin` | F1 | 12.4 | 58.4 | 14.2 | 15.0 | 0.00 | 1.02 | 0.00 | 99.0 |
| `seidel-2d` | F1 | 0.00 | 67.7 | 21.0 | 11.3 | – | – | – | – |
| `atax` | F2 | 0.00 | 63.4 | 22.1 | 14.5 | 0.00 | 56.7 | 0.00 | 43.3 |
| `bicg` | F2 | 0.00 | 5.68 | 78.5 | 15.8 | 0.00 | 26.6 | 0.00 | 73.4 |
| `floyd-warshall` | F2 | 0.00 | 42.2 | 0.00 | 57.8 | 0.00 | 0.00 | 100 | 0.00 |
| `gemm` | F2 | 0.00 | 68.0 | 22.0 | 10.0 | 5.00 | 0.00 | 92.7 | 2.30 |
| `nussinov` | F2 | 0.00 | 55.4 | 29.3 | 15.3 | 4.26 | 0.00 | 95.7 | 0.00 |
| `symm` | F2 | 0.00 | 69.0 | 22.1 | 8.96 | 0.00 | 100 | 0.00 | 0.00 |
| `syrk` | F2 | 0.00 | 73.3 | 17.1 | 9.56 | 0.00 | 25.8 | 60.8 | 13.4 |
| `trmm` | F2 | 0.00 | 0.00 | 80.3 | 19.7 | 0.00 | 0.00 | 100 | 0.00 |
| `cholesky` | F3 | 0.00 | 69.5 | 24.8 | 5.74 | 0.00 | 92.2 | 0.00 | 7.76 |
| `covariance` | F3 | 0.00 | 64.5 | 12.0 | 23.5 | 8.07 | 21.3 | 61.2 | 9.46 |
| `gramschmidt` | F3 | 0.00 | 67.1 | 20.1 | 12.8 | 0.00 | 71.2 | 0.00 | 28.8 |
| `lu` | F3 | 0.00 | 47.8 | 0.00 | 52.2 | 0.00 | 100 | 0.00 | 0.00 |
| `ludcmp` | F3 | 0.00 | 61.7 | 13.6 | 24.7 | 96.4 | 0.00 | 0.00 | 3.61 |
| `trisolv` | F3 | 0.00 | 0.00 | 73.8 | 26.2 | 58.9 | 0.00 | 0.00 | 41.1 |

## Number of families: heat maps for k = 1 to 6

Paper: Cross-Design Optimization Transfer (Section III), family identification (paper Figure 4 shows k = 2, 3, and 4).

Each heat map gives the cost of each design (column) on stock Bambu under the tuned hyperparameters of each source
design (row). The diagonal boxes mark the design-specific cost. k-means clusters the 30 designs into k families from
these costs (2,000 random starts), and the outlines mark the families. k = 4 gives the four reference families F0 to
F3. For family identification, a run that fails C/RTL co-simulation or timing has the cost 1.00, and a cost above 1.00
stays as measured. [heatmaps/heatmaps.pdf](heatmaps/heatmaps.pdf) has the six heat maps as vector graphics.

The label above each family gives its **family mean cost**: the mean cost of the designs of the family under the tuned
hyperparameters of the other designs of that family. It leaves out the diagonal. Paper Figure 4 prints the block
means, which include the self results: 0.772 and 0.789 for k = 2; 0.756, 0.830, and 0.698 for k = 3; and 0.709 (F0),
0.830 (F1), 0.734 (F2), and 0.698 (F3) for k = 4. The title of each heat map gives the
average over the families of the 30 designs. The paper gives this average as a mean over the 30 folds. Each fold
clusters the 29 designs that remain when one design is removed:

| Number of families k | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Average family mean cost | 0.905 | 0.795 | 0.780 | 0.766 | 0.761 | 0.756 |

![Family clusters for k = 1](heatmaps/k1.png)

![Family clusters for k = 2](heatmaps/k2.png)

![Family clusters for k = 3](heatmaps/k3.png)

![Family clusters for k = 4](heatmaps/k4.png)

![Family clusters for k = 5](heatmaps/k5.png)

![Family clusters for k = 6](heatmaps/k6.png)
