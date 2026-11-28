# Code diff trace of `gemver`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 2.0,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.9,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "auto",
  "function_proxy": true,
  "hls_div": "NR",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "WEIGHTED_COLORING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O1",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "list1",
  "shared_input_registers": true,
  "timing_model": "EC"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.816 | `i1` | scale the wildcard function-constraint instance budget with the static direct call-site count, one instance per 3 sites capped at 2, instead of a flat 1 | [patch](gen-001.patch) |
| 2 | reject | 0.734 | `i1` | credit a proxied call with the clock budget minus half the called function's measured slack, instead of always charging a whole clock budget | [patch](gen-002.patch) |
| 3 | reject | 0.588 | `i1` | measure the modulo scheduler give-up budget in pipeline stages of LP_II control steps instead of in one non-pipelined body length plus one II | [patch](gen-003.patch) |
| 4 | reject | 0.589 | `i1` | let the chordal register allocator pick among the free colors by storage-value compatibility weight instead of by lowest index | [patch](gen-004.patch) |
| 5 | reject | 0.589 | `m1` | measure a unit sharing worth against the interconnect sharing it adds, one 2-to-1 multiplexer per datapath input port, instead of against one multiplexer whatever the unit arity | [patch](gen-005.patch) |
| 6 | reject | 0.641 | `m2` | give an operation that is being chained after another only 0.9 of the control step, while the operation that starts the step keeps the whole step | [patch](gen-006.patch) |
| 7 | reject | 0.642 | `e2` | bound how many storage values one register may absorb in the chordal coloring by a budget that scales with the storage values per register and is capped, instead of letting the affinity choice pack a register without limit | [patch](gen-007.patch) |
| 8 | reject | 0.654 | `s1` | give a leaf helper function a period budget 1.3 times the one its caller is scheduled against, instead of scheduling every function against the same period | [patch](gen-008.patch) |
| 9 | reject | 0.641 | `m1` | spend the chained operation reduced control step budget only on an operation that would raise its functional unit type per step count above the largest this schedule has yet needed | [patch](gen-009.patch) |
| 10 | reject | 0.638 | `m2` | make the chordal register allocator leave the lowest free color only when another free color gains a full strength partner of affinity over it, instead of any affinity at all | [patch](gen-010.patch) |
| 11 | reject | 0.704 | `e2` | bound the unbounded instance budget of a function whose only caller is also its allocation scope to one shared instance, when the call points it carries reach the call points the caller holds per distinct callee | [patch](gen-011.patch) |
| 12 | reject | 0.641 | `s1` | credit a proxied call with the called module own measured last-state slack, instead of charging every proxied call a whole clock budget | [patch](gen-012.patch) |
| 13 | reject | 0.656 | `m1` | free a blocked color by moving the values that block it, instead of opening a register above the lower bound, on top of the parent occupancy budget | [patch](gen-013.patch) |
| 14 | reject | 0.768 | `m2` | register a called function as shared at its dominator from one distinct user function instead of two, so a single-caller soft-float helper is reached through a wrapped proxy with one declared instance | [patch](gen-014.patch) |
| 15 | reject | 0.642 | `e2` | charge module binding the multiplexer tree the static demand on a functional unit really builds, floored at the stock one level and capped at five, instead of one 2-to-1 level whatever the unit | [patch](gen-015.patch) |
| 16 | reject | 0.642 | `s1` | give the loop pipelining II search one retry per operation per II, by recording the control step a non-PHI back edge needs as a tabu instead of abandoning the II after a single pass | [patch](gen-016.patch) |
| 17 | reject | 0.589 | `m1` | give the shallower of a caller's leaf helpers 0.92 of the caller's period and leave the deepest leaf on the full period, instead of relaxing every leaf by one flat factor | [patch](gen-017.patch) |
| 18 | reject | 0.654 | `m2` | price the multiplexing cost of sharing a functional unit at a 3-to-1 multiplexer instead of a 2-to-1 one, so module binding leaves a wider band of cheap units unshared | [patch](gen-018.patch) |
| 19 | reject | 0.705 | `e2` | keep a ready operation with two whole control steps of dependence slack out of a control step that is already doing work, once, instead of starting every ready operation as early as it fits | [patch](gen-019.patch) |
| 20 | reject | 0.654 | `s1` | score a free color in the chordal register allocator by its strongest single partner of compatibility, instead of by the total over its partners | [patch](gen-020.patch) |
| 21 | reject | 0.588 | `e1` | measure the sharing charge in compute_normalized_area against every operand input port the unit presents, instead of against one flat multiplexer | [patch](gen-021.patch) |
| 22 | reject | 0.589 | `m1` | retry an initiation interval whose loop-carried pair has a non-phi sink, by recording the control step that pair needs in the tabu table, instead of abandoning that II outright | [patch](gen-022.patch) |
| 23 | reject | 0.603 | `m2` | share a functional unit whose own area merely covers the muxes that would share it, instead of requiring it to be worth two of them | [patch](gen-023.patch) |
| 24 | reject | 0.589 | `e2` | make a shallow leaf helper earn its period cut in units, one unit of 0.04 of the period per quarter of the deepest leaf's depth it is below and at most two, instead of giving every shallower leaf one flat cut | [patch](gen-024.patch) |
| 25 | reject | 0.589 | `s1` | let the functional unit types bid for a control step by what it costs to refuse them, scarce before unconstrained and slowest first among the scarce, instead of fastest and smallest first | [patch](gen-025.patch) |
| 26 | reject | 0.589 | `e2` | let two storage values share a register whenever they occupy the same storage width class, instead of also requiring the same signed-integer and real source type | [patch](gen-026.patch) |
| 27 | reject | 0.604 | `m1` | pay the deepest leaf helper, out of the units the shallower leaves gave up, a budget above the caller's period, instead of pinning it at the period and throwing the pooled units away | [patch](gen-027.patch) |
| 28 | reject | 0.590 | `m2` | charge a call 0.75 of the called module clock budget for its last control step, instead of the whole budget | [patch](gen-028.patch) |
| 29 | reject | 0.616 | `e2` | price a register color by what taking it refuses the conflicting values still uncolored, charging each only the affinity it cannot get from another color it may still take, instead of taking the free color with the highest affinity to this value alone | [patch](gen-029.patch) |
| 30 | accept | 0.574 | `s1` | widen the budget of the function holding the call sites to 1.15 of the period asked for, leaving every leaf helper on the whole period, so the caller chains its own work into the residue a call leaves at the end of its state | [patch](gen-030.patch) |
| 31 | reject | 0.603 | `m1` | scale the flat carry connection charge by the depth a carry chain of the operation own operand width builds, instead of charging every adder, comparator and address computation one constant | [patch](gen-031.patch) |
| 32 | reject | 0.603 | `m2` | let the modulo scheduler spend four times the stock budget before it declares an initiation interval infeasible, instead of abandoning the attempt after one iteration latency plus one II of refusals | [patch](gen-032.patch) |
| 33 | accept | 0.558 | `e2` | widen the caller to 1.15 of the period while the shallower leaf helper is still charged only 0.92 of it, so the residue the caller chains its own work into is widest behind the calls that can afford to give it | [patch](gen-033.patch) |
| 34 | reject | 0.604 | `s1` | charge a call the callee's own measured longest control step chain, clock_period minus minimumSlack, instead of the callee's whole clock budget, whether or not the function proxy is on | [patch](gen-034.patch) |
| 35 | reject | 0.608 | `e1` | refuse a memory access the control step only for the same-step loads it reads a datum through, and charge it one controller delay for each load it is merely ordered behind | [patch](gen-035.patch) |
| 36 | reject | 0.556 | `m1` | choose the free color that adds the fewest bits to a register width, and only then by sharing affinity | [patch](gen-036.patch) |
| 37 | reject | 0.556 | `m2` | charge a call 0.90 of the called module clock budget for its last control step, instead of the whole budget | [patch](gen-037.patch) |
| 38 | reject | 0.556 | `e2` | offer the end of a control step one relaxation of 0.10 of the budget, spent only on an operation the ASAP and ALAP bounds pin to that step, instead of testing every operation against the same wall | [patch](gen-038.patch) |
| 39 | reject | 0.579 | `s1` | build every multiplexer tree by combining the two earliest arriving sources, so a chained functional unit output sits one multiplexer from the port instead of at the balanced depth | [patch](gen-039.patch) |
| 40 | reject | 0.604 | `e2` | size a shallow leaf helper period cut as an absolute residue in nanoseconds, capped by a maximum proportion of the period, instead of as a fixed fraction of it | [patch](gen-040.patch) |
| 41 | reject | 0.595 | `e2` | repair a feedback pair whose first vertex is not a PHI by carrying it later, the same way the modulo scheduler already repairs a PHI, instead of abandoning the initiation interval at the first such pair | [patch](gen-041.patch) |
| 42 | reject | 0.610 | `m1` | rank the free colors of the chordal register allocator by the multiplexer depth the register would carry, and only then by the sharing affinity | [patch](gen-042.patch) |
| 43 | reject | 0.567 | `m2` | widen the function holding the call sites to 1.25 of the period asked for instead of 1.15, leaving both leaf budgets where they are | [patch](gen-043.patch) |
| 44 | reject | 0.551 | `e2` | give a call back the share of the called module own measured worst-step slack as the residue at the end of its control step, instead of a flat fraction of its budget | [patch](gen-044.patch) |
| 45 | reject | 0.551 | `s1` | charge a share of a functional unit the depth of the multiplexer tree it is heading for, counting the partners each operation has already been granted, instead of one multiplexer | [patch](gen-045.patch) |
| 46 | reject | 0.640 | `e1` | earn each leaf helper its own period budget from the number of direct call sites the design holds to it, instead of scheduling every function against one flat period | [patch](gen-046.patch) |
| 47 | reject | 0.595 | `e2` | charge a call the called module budget less the larger of a flat tenth of that budget and 0.75 of the called module own measured slack, instead of the whole budget | [patch](gen-047.patch) |
| 48 | reject | 0.548 | `m1` | let a control step open width on an unconstrained functional unit type only as far as the operations that had spent their measured mobility forced it to, instead of opening one more instance for every operation that asks | [patch](gen-048.patch) |
| 49 | reject | 0.548 | `m2` | cut the shallow leaf helper from 0.92 of the period to 0.80, buying residue behind the multiply calls at the one end of the lever that costs no period | [patch](gen-049.patch) |
| 50 | reject | 0.561 | `e2` | give a call back the wider of the flat share of the budget and the whole of the called module own measured slack, so a measurement can only widen the residue behind a call and never tighten it | [patch](gen-050.patch) |
| 51 | reject | 0.548 | `s1` | give a failed loop-pipelining attempt the second chance the scheduler already has the mechanism for, by handing the feedback constraint its own bound to the tabu table instead of clearing it | [patch](gen-051.patch) |
| 52 | reject | 0.561 | `m1` | hold every register to the even share of the storage values, so the affinity choice in the chordal allocator packs a color only while that color is below the ceiling | [patch](gen-052.patch) |
| 53 | reject | 0.557 | `m2` | calibrate the multiplexer area the module binder charges a share against, so its fixed bound of two falls on the break-even this technology actually has | [patch](gen-053.patch) |
| 54 | reject | 0.557 | `e2` | grant a control step the caller budget relaxation only when it holds a call, and hold every other step of the same function to the period asked for | [patch](gen-054.patch) |
| 55 | reject | 0.548 | `s1` | charge a functional unit share a quarter of a modelled multiplexer level of slack instead of a whole one, since the netlist closes its clock with 5.16 ns to spare | [patch](gen-055.patch) |
| 56 | reject | 0.642 | `e2` | charge every leaf helper 0.75 of the period the design asks for, so the chain it carries splits into the same number of states made more even and its fullest state stops sitting at the whole period | [patch](gen-056.patch) |
| 57 | reject | 0.607 | `e2` | narrow the period budget of each function to the width its own schedule needs, keeping its control steps and every loop initiation interval, instead of filling every control step to the budget handed down | [patch](gen-057.patch) |
| 58 | reject | 0.632 | `e2` | rank the free colors of the chordal register allocator by what the value costs that register write multiplexer in levels, taking the register whose existing level still has room, instead of by the affinity sum alone | [patch](gen-058.patch) |
| 59 | reject | 0.645 | `m1` | allocate a second hardware instance of the deepest leaf helper, the one whose cycle count the callers initiation intervals are counted in, when several call sites compete for it | [patch](gen-059.patch) |
| 60 | reject | 0.561 | `m2` | give a measured callee back the whole of its measured slack rather than three quarters of it, and cap the residue at half the callee budget rather than a quarter | [patch](gen-060.patch) |
| 61 | reject | 0.558 | `e2` | exempt a functional unit share from the area veto when the pair it joins costs at most one multiplexer, instead of refusing every share that costs a multiplexer at all | [patch](gen-061.patch) |
| 62 | accept | 0.536 | `s1` | give the deepest leaf helper, the one whose state count bounds every caller loop initiation interval, a budget wide enough to hold its chain in one state, instead of pinning it at the period asked for | [patch](gen-062.patch) |
| 63 | reject | 0.615 | `e1` | credit a chained pair of operations a quarter of the smaller of their two standalone characterized delays, as the boundary synthesis removes, instead of charging every unit in a chain its full standalone delay | [patch](gen-063.patch) |
| 64 | reject | – | `e2` | let a multi-cycle call issue in the control step that produced its operands, charging that step the operand path up to the call input ports instead of a whole cycle of the callee | [patch](gen-064.patch) |
| 65 | reject | 0.536 | `e2` | budget every leaf helper in proportion to its own dependence depth, anchored at 1.30 of the period on the deepest, instead of ranking the leaves and giving the shallow one a flat cut and the deepest a flat relaxation | [patch](gen-065.patch) |
| 66 | reject | – | `m1` | bill a call the chain the called module own scheduler measured, deflated by a calibration taken from the gap between that model and the netlist, instead of the whole period budget the callee happened to be given | [patch](gen-066.patch) |
| 67 | reject | 0.536 | `m2` | give one loop pipelining attempt four body spans of search budget before it declares the II infeasible, instead of exactly one | [patch](gen-067.patch) |
| 68 | reject | 0.567 | `e2` | score a free register by the strongest affinity any value already in it has to this value instead of the sum over all of them, and break ties toward the least loaded register instead of the lowest index | [patch](gen-068.patch) |
| 69 | reject | 0.536 | `s1` | let the work that follows a store into the control step the store already owns, refusing only a second load, a second store or an unbounded operation, instead of ending the step for everything behind a store | [patch](gen-069.patch) |
| 70 | reject | 0.622 | `e2` | hold every unconstrained functional unit type in a pipelined attempt to the width the loop body needed when it was scheduled without pipelining, instead of opening one more instance for every operation a modulo slot holds | [patch](gen-070.patch) |
| 71 | reject | 0.635 | `e2` | pick among the free colors by the write multiplexer fan-in the choice leaves the register with, using the storage value compatibility weight only to break a tie, instead of by that weight alone | [patch](gen-071.patch) |
| 72 | reject | 0.537 | `m1` | measure the caller period budget against the widest call it is billed for instead of against the period asked for, so that call stops filling its whole control step | [patch](gen-072.patch) |
| 73 | reject | 0.567 | `m2` | let one loop-carried PHI be pushed four initiation intervals out before the attempt at that II is abandoned, instead of exactly one | [patch](gen-073.patch) |
| 74 | reject | 0.536 | `e2` | score a free register by how many values that still need one would lose it, instead of by how little it is loaded, so the free-colour tie-break defends the register count rather than the write multiplexer | [patch](gen-074.patch) |
| 75 | reject | 0.582 | `s1` | cap every budgeted leaf helper at one instance per caller, instead of leaving the number of functional units for a called function at infinity | [patch](gen-075.patch) |
| 76 | reject | 0.622 | `e2` | cap the replication of a functional unit a copy of which is worth more than eight multiplexers of its own width, instead of letting the schedule build as many copies of any unconstrained unit as it wants | [patch](gen-076.patch) |
| 77 | reject | 0.634 | `e2` | break the register colouring order label ties by the fewest still unnumbered conflicting values instead of by the lowest storage value index, so the most constrained values are coloured first | [patch](gen-077.patch) |
| 78 | accept | 0.524 | `m1` | measure the caller period budget against the widest call it is billed for instead of against the period asked for, so the call that fills its whole control step leaves a residue | [patch](gen-078.patch) |
| 79 | accept | 0.495 | `m2` | price a bound multiplexer at the fifth of its characterized macro that the mapped netlist actually pays, so the module binder two area tests weigh a share against what it costs rather than against a macro built standing alone | [patch](gen-079.patch) |
| 80 | reject | 0.536 | `e2` | let the loop-pipelining legalisation move a loop-carried PHI whatever its fan-in, bounding the move by its consumers instead of refusing it on an input count | [patch](gen-080.patch) |
| 81 | reject | – | `s1` | size the caller period budget to the widest pair of calls it is billed for, so a producer call and the consumer call it feeds can share one control step instead of taking one each | [patch](gen-081.patch) |
| 82 | reject | 0.609 | `e1` | strip the characterization harness the library measures with its own one-bit ASSIGN cell from both sides of the module binder sharing ratio, then charge the select that is left the share of it a mapped path pays | [patch](gen-082.patch) |
| 83 | reject | 0.579 | `e2` | retry a loop pipelining attempt with the offending loop-carried consumer held back, instead of abandoning the initiation interval the first time a consumer that is not a PHI lands too early | [patch](gen-083.patch) |
| 84 | accept | 0.477 | `m1` | refuse a share on area only when the multiplexers that pair actually buys cost at least the unit the share saves, instead of charging every pair the two that a pair with nothing in common would cost | [patch](gen-084.patch) |
| 85 | reject | 0.495 | `m2` | price a bound multiplexer at the three fortieths of its characterized macro that the incumbent netlist actually pays, instead of the one fifth the first step guessed at | [patch](gen-085.patch) |
| 86 | reject | 0.514 | `e2` | measure the list scheduler control step against the widest bill it is about to be charged instead of against the period asked for, so the operation that fills its step leaves a residue | [patch](gen-086.patch) |
| 87 | reject | 0.495 | `s1` | bind a clique loosest member first, so the one member the post-clique feasibility pass never checks is the one with the most room rather than whichever the iteration order reached first | [patch](gen-087.patch) |
| 88 | reject | 0.524 | `e2` | measure the caller period budget against the widest call it is billed for, so the leaf relaxation this branch already pays for buys a residue instead of nothing | [patch](gen-088.patch) |
| 89 | reject | 0.622 | `e2` | serve the most oversubscribed functional unit type first inside a control step, instead of serving the unit types in the allocation table's static rank of memory kind, speed and area | [patch](gen-089.patch) |
| 90 | reject | 0.477 | `m1` | charge a pair the multiplexers it nets, its input-side total_muxes less the n_shared the same call finds it removes at its consumers, instead of the multiplexers it buys gross | [patch](gen-090.patch) |
| 91 | reject | 0.537 | `m2` | take the caller period budget past the call-delay fit, 1.15 of the period to 1.40, so the deepest call is billed its published delay instead of the whole control step | [patch](gen-091.patch) |
| 92 | reject | 0.477 | `e2` | price the multiplexer delay the module binder timing guards charge a share at half the characterized macro, the share a select folded into the gates already on the path adds once the controller-delay floor has paid for its select arriving | [patch](gen-092.patch) |
| 93 | reject | 0.534 | `s1` | charge each operation of a candidate pair only the controller delay its own control step imposes, instead of the gap to the pair latest start offset, which is an offset measured inside the other operation step | [patch](gen-093.patch) |
| 94 | reject | 0.595 | `e2` | take the caller past the widest call it is billed for by only the residue its own chain was measured to use, while the deepest leaf is granted the budget that folds its chain and every shallower leaf is cut below it by depth | [patch](gen-094.patch) |
| 95 | reject | 0.536 | `e2` | charge a call the part of its callee budget the callee own scheduler measured as used, on the function-proxy branch as well as the disable-proxy one, instead of the whole budget the callee was allowed | [patch](gen-095.patch) |
| 96 | reject | 0.605 | `e2` | charge a call the control steps its callee state machine actually uses, instead of letting the caller narrower control step inflate the callee published delay into one step more | [patch](gen-096.patch) |
| 97 | reject | 0.477 | `m1` | hold a leaf helper period budget under the caller own budget, so the call delay it publishes is billed inside one of the caller control steps instead of spilling into a second one | [patch](gen-097.patch) |
| 98 | reject | 0.477 | `m2` | price a bound multiplexer at the seventh of its characterized macro that the incumbent netlist measures, instead of the fifth the first cut of that constant guessed at from the stock netlist | [patch](gen-098.patch) |
| 99 | reject | 0.477 | `e2` | let the channel count be the only gate on memory concurrency inside a loop pipelining attempt, instead of a step attribute that refuses every live load or store after the first one the walk reaches | [patch](gen-099.patch) |
| 100 | reject | 0.477 | `s1` | let the module binder choose among its candidate bindings by the module count whenever their estimated areas differ by less than the error this lineage measured in that estimate, instead of by the estimate alone | [patch](gen-100.patch) |
