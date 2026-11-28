# Code diff trace of `gemm`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 1.92,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.9,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "nr1",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 150,
  "memory_policy": "ALL_BRAM",
  "module_binding": "COLORING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "sdc",
  "shared_input_registers": false,
  "timing_model": "EC"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.732 | `i1` | function_allocation: admit a callee pinned to one instance into the dominator sharing analysis | [patch](gen-001.patch) |
| 2 | reject | 0.747 | `i1` | module_allocation: credit back the delay overlap of two cascaded bit-parallel operators | [patch](gen-002.patch) |
| 3 | reject | 0.660 | `i1` | scheduling: bisect each loop chaining budget down to the tightest one that costs no control step | [patch](gen-003.patch) |
| 4 | reject | 0.694 | `i1` | binding: choose each storage value its register by writer affinity instead of by lowest colour index | [patch](gen-004.patch) |
| 5 | reject | 0.694 | `m1` | module_allocation: charge a bounded call its callee measured critical path instead of the whole clock budget | [patch](gen-005.patch) |
| 6 | reject | 0.694 | `m2` | scheduling: budget the SDC chaining thresholds separately from the clock period, at 1.11 times it | [patch](gen-006.patch) |
| 7 | reject | 0.646 | `e2` | binding: gate the writer affinity re-colouring by how late in its control step each storage value is written | [patch](gen-007.patch) |
| 8 | reject | 0.671 | `s1` | function_allocation: pin a callee to the most call points any one caller has instead of to a single instance | [patch](gen-008.patch) |
| 9 | reject | 0.646 | `m1` | scheduling: price the shared memory port select on a chained load instead of refusing the chaining | [patch](gen-009.patch) |
| 10 | reject | 0.670 | `m2` | binding: take a writer affinity merge only on a compatibility weight above 4, and reserve a register only for the peak write | [patch](gen-010.patch) |
| 11 | reject | 0.641 | `e2` | function_allocation: pin a callee to the call points that can be in flight together in one basic block, not to every call point in the caller | [patch](gen-011.patch) |
| 12 | reject | 0.641 | `s1` | module_allocation: charge a call to a synthesized module the path its own scheduling measured instead of the whole control step budget | [patch](gen-012.patch) |
| 13 | reject | 0.641 | `m1` | binding: place each storage value on the register whose input multiplexer tree stays shallowest instead of on the lowest free colour index | [patch](gen-013.patch) |
| 14 | reject | 0.703 | `m2` | function_allocation: pin a wildcard-constrained callee to two instances instead of one | [patch](gen-014.patch) |
| 15 | reject | 0.670 | `e2` | module_allocation: charge a module binding merge the multiplexer levels it really adds to a shared instance instead of one full level | [patch](gen-015.patch) |
| 16 | reject | 0.670 | `s1` | scheduling: let the timing constraints, not a structural refusal, decide a chain the contended load port rejects | [patch](gen-016.patch) |
| 17 | reject | 0.641 | `m1` | function_allocation: allocate a callee pinned to one instance as a shared function when its call points sit in one caller | [patch](gen-017.patch) |
| 18 | reject | 0.641 | `m2` | module_allocation: raise the controller delay floor from 1.5 to 4.0 setup-hold times | [patch](gen-018.patch) |
| 19 | reject | 1.36 | `e2` | scheduling: bound each unconstrained functional unit per control step by this block work-over-time ratio instead of leaving it unbounded | [patch](gen-019.patch) |
| 20 | reject | 0.641 | `s1` | binding: improve the stock colouring in place, moving a storage value only where the move strictly removes a multiplexer leaf, instead of re-colouring the function from scratch | [patch](gen-020.patch) |
| 21 | reject | 0.641 | `e1` | module_allocation: charge sharing a functional unit one multiplexer on each operand port instead of one in all | [patch](gen-021.patch) |
| 22 | reject | 0.714 | `m1` | scheduling: let the branch of a pipelined loop share its step with a live bounded multi-cycle operation | [patch](gen-022.patch) |
| 23 | reject | 0.714 | `m2` | binding: admit a module sharing edge when the consumers the two operations share pay for the multiplexers the merge adds | [patch](gen-023.patch) |
| 24 | reject | 0.670 | `e2` | function_allocation: pin a callee to the call points one control step could hold instead of to every call point one caller has | [patch](gen-024.patch) |
| 25 | accept | 0.584 | `s1` | scheduling: hold the sink of a loop-carried dependence back into the body instead of giving up on the II when it starts too early | [patch](gen-025.patch) |
| 26 | reject | 0.729 | `e2` | binding: send each writer affinity merge to the register whose producers settle earliest instead of to the most compatible one | [patch](gen-026.patch) |
| 27 | reject | 0.581 | `m1` | function_allocation: pin a callee to the callers that can be in flight at once instead of to the call points one caller has | [patch](gen-027.patch) |
| 28 | reject | 0.587 | `m2` | module_allocation: charge every chained pair the per-edge connection offset this device leaves uncalibrated at zero | [patch](gen-028.patch) |
| 29 | reject | 0.587 | `e2` | binding: cap the distinct sources a register may collect so its input multiplexer tree stays shallow, instead of filling the lowest free colour index | [patch](gen-029.patch) |
| 30 | reject | 0.578 | `s1` | function_allocation: write no resource count for a callee whose call points one caller holds, instead of pinning it to that caller's call point count | [patch](gen-030.patch) |
| 31 | reject | 0.597 | `m1` | module_allocation: credit a carry-chain unit the delay of the chain it really builds instead of the delay of the power-of-two width its library cell was characterized at | [patch](gen-031.patch) |
| 32 | reject | 0.578 | `m2` | scheduling: refuse a chained load only when its address arrives later into the control step than the arbiter address multiplexer takes to settle, instead of refusing any chaining at all | [patch](gen-032.patch) |
| 33 | reject | 0.578 | `e2` | function_allocation: write a count for a callee only where two or more callers can be in flight, and then the smaller of the caller count and the call point ceiling | [patch](gen-033.patch) |
| 34 | reject | 0.578 | `s1` | module_allocation: charge the sharing decision one input multiplexer per input port of a unit instead of one multiplexer whatever the unit takes | [patch](gen-034.patch) |
| 35 | reject | 0.605 | `e1` | scheduling: hold a non-PHI loop-carried dependence sink at the step its own source finishes at, through the pass own tabu retry | [patch](gen-035.patch) |
| 36 | reject | 0.602 | `m1` | binding: put the input carrying fewer state transitions on the selected port of each 2:1 multiplexer, instead of whichever one the allocation queue happens to present first | [patch](gen-036.patch) |
| 37 | reject | 0.604 | `m2` | module_allocation: charge the register overhead the model removes from each operation at one and a half times the library value, so a step is credited per chained operation rather than per step | [patch](gen-037.patch) |
| 38 | reject | 0.587 | `e2` | scheduling: clamp the loop-carried sink hold to the step the body length imposes, and let the recurrence verification rather than the rounded recMII decide which initiation intervals a loop may try | [patch](gen-038.patch) |
| 39 | reject | 0.605 | `s1` | binding: reclaim the colour the greedy leaves on a non-chordal conflict graph by Kempe chain recolouring, instead of accepting the first proper colouring it finds | [patch](gen-039.patch) |
| 40 | reject | 0.602 | `m1` | function_allocation: hold every multiply unit to one instance in a leaf function, where this pass has no callee left to share | [patch](gen-040.patch) |
| 41 | accept | 0.568 | `m2` | scheduling: hold a non-PHI loop-carried dependence sink to the step the length of the body leaves it, instead of to the step its own source finishes at on the un-held schedule | [patch](gen-041.patch) |
| 42 | reject | 0.598 | `e2` | binding: put the multiplexer input whose transitions the controller already builds OR terms for on the selected port, instead of the input carrying fewer transitions | [patch](gen-042.patch) |
| 43 | accept | 0.564 | `s1` | function_allocation: give the one instance of a shared callee half a step to fit its body into, so the caller can no longer chain through the whole of it | [patch](gen-043.patch) |
| 44 | reject | 0.585 | `m1` | module_allocation: stop charging a pipelined load's fetch stage again in the cycle its registered output is read, so whoever consumes the datum can share that cycle | [patch](gen-044.patch) |
| 45 | accept | 0.563 | `m2` | binding: require a multiplexer input to carry more than one state transition fewer before it is exchanged onto the selected port, instead of exchanging on any difference | [patch](gen-045.patch) |
| 46 | reject | 0.884 | `e2` | function_allocation: give the one instance of a shared callee one stage of the step per serial re-entry its caller makes, instead of half a step for the two sides of the chain | [patch](gen-046.patch) |
| 47 | reject | 0.564 | `s1` | module_allocation: charge an edge into a shared callee the depth of the input multiplexer the pin put in front of it, instead of nothing | [patch](gen-047.patch) |
| 48 | reject | 0.755 | `e1` | scheduling: charge a chained access to a multiplexed one-cycle memory its address multiplexer and let the step budget decide, instead of refusing every chained access outright | [patch](gen-048.patch) |
| 49 | reject | 0.882 | `m1` | function_allocation: divide the caller step into one share for the shared callee body and one per level of its operand select tree, instead of always halving it | [patch](gen-049.patch) |
| 50 | reject | 0.563 | `m2` | module_allocation: price the cost of sharing a unit at the multiplexers a sharing step really adds, one per input port, instead of at a single multiplexer | [patch](gen-050.patch) |
| 51 | reject | 0.563 | `e2` | scheduling: hold a non-PHI loop-carried dependence sink one step at a time where its own source lies downstream of it, instead of at the step the un-held schedule says its source asks for | [patch](gen-051.patch) |
| 52 | reject | 0.564 | `s1` | binding: put the functional-unit source driven by the slowest unit last in the multiplexer allocation queue, so it sits nearest the target and crosses the fewest multiplexers, instead of leaving the order of those sources to whatever the connection map iterates | [patch](gen-052.patch) |
| 53 | reject | 0.699 | `m1` | module_allocation: credit the register overhead the model removes from an operation whose result has one use in its own block four times over instead of one and a half times, so the extra credit lands on a chain link and not on the operations sitting beside it | [patch](gen-053.patch) |
| 54 | reject | 0.604 | `m2` | scheduling: start the loop pipelining search one control step below the recurrence bound the delay model computes, instead of refusing every II under it | [patch](gen-054.patch) |
| 55 | reject | 0.596 | `e2` | binding: exchange the two inputs of a 2:1 multiplexer onto the selected port only when the selected side carries at least two state transitions fewer, instead of leaving the choice to the allocation queue | [patch](gen-055.patch) |
| 56 | reject | 0.918 | `s1` | function_allocation: give the one instance of a shared callee one share of the caller step per call point it serves, so its body is cut into as many stages as the sharing costs | [patch](gen-056.patch) |
| 57 | reject | 0.587 | `e2` | scheduling: hold each non-PHI loop-carried dependence sink to the step its own source finishes at in the unpipelined body, decided before the traversal that places the body rather than through a failed-verification retry | [patch](gen-057.patch) |
| 58 | reject | 0.581 | `m1` | binding: put the source whose value leaves a register at the deep end of the multiplexer allocation queue and the combinational ones at the shallow end, instead of ordering every functional-unit source by the delay of the unit that drives it | [patch](gen-058.patch) |
| 59 | reject | 0.842 | `m2` | function_allocation: give the one instance of a shared callee a third of a step to fit its body into instead of half of one | [patch](gen-059.patch) |
| 60 | reject | 0.564 | `e2` | module_allocation: refuse to chain a one-cycle memory read onto a delayed producer only where the references of the read own basic block outnumber the port channels, instead of where the whole function references do | [patch](gen-060.patch) |
| 61 | reject | 0.612 | `s1` | binding: even the storage values out over the registers the chordal colouring found, by legal single-value moves that cannot change the register count, instead of leaving every value on the lowest free colour index | [patch](gen-061.patch) |
| 62 | reject | 0.598 | `m1` | function_allocation: reserve the select charge the FSM builder demands as callee slack on top of the shared instance half step, instead of calling the other half of the step that reservation | [patch](gen-062.patch) |
| 63 | reject | 0.610 | `m2` | module_allocation: charge an ASIC adder, comparison or gep output edge none of the setup-hold time the uncalibrated FPGA fallback charges it | [patch](gen-063.patch) |
| 64 | reject | 0.581 | `e2` | scheduling: stop counting a loop-carried sink own hold against the infeasibility budget that abandons the II, instead of treating a step this pass itself reserved as evidence the II cannot be met | [patch](gen-064.patch) |
| 65 | reject | 0.623 | `s1` | function_allocation: halve the step the callee scheduler may actually fill, less the select cone in front of the shared instance, and hold the pin in each function own constraints instead of in the global map the FSM builder reads as a licence | [patch](gen-065.patch) |
| 66 | reject | 0.755 | `e1` | module_allocation: charge a call the combinational logic the callee last control step really holds, instead of the whole clock budget | [patch](gen-066.patch) |
| 67 | reject | 0.602 | `e2` | scheduling: let the instances the allocation really holds decide whether a unit can take the next iteration of a pipelined loop, instead of refusing the II as soon as one instance cannot | [patch](gen-067.patch) |
| 68 | reject | 0.597 | `m1` | binding: pair the two entries of the multiplexer allocation queue whose values are ready earliest, leaf or already-built multiplexer alike, instead of the front two, so the tree is balanced in arrival time and not in leaf count | [patch](gen-068.patch) |
| 69 | reject | 0.598 | `m2` | module_allocation: charge the state decode three setup-hold times where the controller delay estimate falls back on its floor, instead of one and a half | [patch](gen-069.patch) |
| 70 | reject | 0.574 | `e2` | scheduling: cap the hold of a non-PHI loop-carried dependence sink at the step the body own length imposes, instead of the later step its source asks for on the schedule the hold destroys | [patch](gen-070.patch) |
| 71 | reject | 0.618 | `s1` | binding: pair the two narrowest entries of the multiplexer allocation queue, so narrow transfers share narrow multiplexers instead of being averaged into wide ones, instead of pairing the front two | [patch](gen-071.patch) |
| 72 | reject | 0.605 | `e2` | function_allocation: reserve the select cone and the capture boundary out of the caller fillable step before the one shared instance gets its budget, instead of handing the body a fraction of the step | [patch](gen-072.patch) |
| 73 | reject | 0.600 | `e2` | scheduling: hold the sink of a loop-carried dependence at the deep end of the body instead of at the shallowest step that closes the recurrence | [patch](gen-073.patch) |
| 74 | reject | 0.607 | `m1` | binding: among the multiplexer allocation queue entries whose values are ready together, pair the two carrying the fewest state transitions, instead of letting the queue position decide the tie | [patch](gen-074.patch) |
| 75 | reject | 0.871 | `m2` | function_allocation: give the one instance of a shared callee a quarter of the step for its body instead of a half, so the body is cut three ways and the stage the caller path ends in is thinner | [patch](gen-075.patch) |
| 76 | reject | 0.597 | `e2` | module_allocation: refuse to chain after a store only against an operation that can observe the write, instead of against every successor the store has | [patch](gen-076.patch) |
| 77 | reject | 0.591 | `s1` | binding: give each storage value the register it shares the most with among the ones its conflicts leave free, instead of the lowest free colour index | [patch](gen-077.patch) |
| 78 | reject | 0.994 | `e2` | function_allocation: cap each operation type inside a single-instance shared callee at the units a body spread over its budget stages could use, instead of leaving its own allocator unbounded | [patch](gen-078.patch) |
| 79 | reject | 0.602 | `e2` | module_allocation: charge a call of a synthesised sub-module the content of that module own last control step, instead of the content of its worst control step anywhere | [patch](gen-079.patch) |
| 80 | reject | 0.591 | `m1` | scheduling: give the source of a loop-carried dependence its functional unit ahead of every operation that carries none | [patch](gen-080.patch) |
| 81 | reject | 0.566 | `m2` | function_allocation: reserve an eighth of the select charge beside the shared callee half step, instead of a whole charge on top of it | [patch](gen-081.patch) |
| 82 | reject | 0.608 | `e2` | module_allocation: charge no exit multiplexer to a producer whose unit has its primary inputs registered, because the sharing select stands in front of it and the entry edge already pays for it | [patch](gen-082.patch) |
| 83 | reject | 0.606 | `s1` | scheduling: give a shared functional unit to the contender whose remaining dependence chain is longer, instead of to whichever of two unordered operations boost numbered first | [patch](gen-083.patch) |
| 84 | reject | 0.729 | `e1` | binding: let two storage values of equal width share a register across their signed, unsigned and real labels wherever the merge costs no multiplexer level | [patch](gen-084.patch) |
| 85 | reject | 0.605 | `e2` | module_allocation: price a share of a functional unit against the multiplexer tree the sharing really builds, instead of against one 2:1 multiplexer | [patch](gen-085.patch) |
| 86 | reject | 0.564 | `e2` | scheduling: hold a non-PHI loop-carried dependence sink to the smaller of the step its own source asks for and the deepest step the body the II has room for, instead of always to the step the source asks for | [patch](gen-086.patch) |
| 87 | reject | 0.569 | `e2` | binding: put on a multiplexer selected port the input whose state transitions another selector already activates, and the input carrying fewer of them only where neither side is already asked for | [patch](gen-087.patch) |
| 88 | reject | 0.599 | `m1` | function_allocation: stop charging the pin's select tree against the shared callee's body, and give the body two fifths of the step instead of half | [patch](gen-088.patch) |
| 89 | reject | 0.764 | `m2` | scheduling: hold a non-PHI loop-carried dependence sink one step inside the step its own source finishes at, instead of at that step | [patch](gen-089.patch) |
| 90 | reject | 0.563 | `e2` | binding: require the demand-charged saving on a multiplexer selected port to be worth a whole product term before the two inputs are exchanged, instead of exchanging on any difference in the charge | [patch](gen-090.patch) |
| 91 | reject | 0.569 | `s1` | function_allocation: stop charging the pin select tree against the shared callee body and keep the half step, so the budget decides the cut and nothing else | [patch](gen-091.patch) |
| 92 | reject | 0.563 | `m1` | module_allocation: charge a carry chain that drives another carry chain the consumer own carry delay as well, so cascaded arithmetic cannot stay in one control step | [patch](gen-092.patch) |
| 93 | reject | 0.563 | `m2` | binding: give the module-binding sharing threshold a margin of one multiplexer per operand over the pure-area break-even, so a functional unit is shared only where its area is worth twice the multiplexers sharing it needs | [patch](gen-093.patch) |
| 94 | reject | 0.563 | `e2` | function_allocation: halve the shared callee body step only where the pin builds more than one level of select in front of it, instead of on any sharing at all | [patch](gen-094.patch) |
| 95 | reject | 0.725 | `s1` | module_allocation: charge a carry chain the latency of the chain serialized behind it through zero-delay logic, so a cascade that the first level of bit logic hides cannot stay in one control step | [patch](gen-095.patch) |
| 96 | reject | 0.602 | `e2` | scheduling: take a pipelined loop body exactly as long as its II and refuse only a body shorter than it, instead of refusing every body the II already covers | [patch](gen-096.patch) |
| 97 | reject | 0.640 | `m1` | function_allocation: price the pin select tree, the controller decode in front of it and the capture register behind it from the library, and keep that much of the step beside the shared callee half, instead of a notional other half | [patch](gen-097.patch) |
| 98 | reject | 0.577 | `m2` | module_allocation: charge the hop into a serialized carry chain half of that chain latency instead of the whole of it | [patch](gen-098.patch) |
| 99 | reject | 0.725 | `e2` | scheduling: require an estimated chain delay to overrun the control step budget by an eighth of a period before the SDC solver is made to cut the chain at a step boundary, instead of cutting on any overrun | [patch](gen-099.patch) |
| 100 | reject | 0.725 | `s1` | binding: give each storage value, among the registers its conflicts leave free, the one that has to grow least to hold it, instead of the lowest free colour index | [patch](gen-100.patch) |
