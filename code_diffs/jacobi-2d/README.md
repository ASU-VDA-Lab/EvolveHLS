# Code diff trace of `jacobi-2d`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 1.0,
  "constdiv_lowering_mode": "linarch",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "as",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TTT_CLIQUE_COVERING2",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O1",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "list0",
  "shared_input_registers": false,
  "timing_model": "EC"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | accept | 0.610 | `i1` | size the catch-all function constraint from the call graph instead of granting every callee exactly one instance | [patch](gen-001.patch) |
| 2 | reject | 0.583 | `i1` | size the controller-delay floor from the controller instead of charging every design a flat 1.5 setup-hold times | [patch](gen-002.patch) |
| 3 | reject | 0.570 | `i1` | charge a control step output-capture margin only to operations whose value no successor can chain onto in that step | [patch](gen-003.patch) |
| 4 | reject | 0.598 | `i1` | chordal colouring takes the legal register with the highest mean affinity to the values already in it, not the lowest-numbered free one | [patch](gen-004.patch) |
| 5 | reject | 0.500 | `m1` | size a shared multi-cycle unit from the busy time it has to absorb in one loop body, not from the count the function constraints asked for | [patch](gen-005.patch) |
| 6 | reject | 0.598 | `m2` | place a loop-carried PHI at the latest control step its consumers allow instead of rounding that step down to a multiple of the initiation interval | [patch](gen-006.patch) |
| 7 | reject | 0.574 | `e2` | build each input multiplexer tree by merging the two earliest-ready sources, so the latest-arriving source crosses the fewest levels | [patch](gen-007.patch) |
| 8 | reject | 0.500 | `s1` | size the catch-all function constraint from the square root of the calls one basic block issues, instead of granting every callee exactly one instance | [patch](gen-008.patch) |
| 9 | reject | 0.500 | `m1` | defer an operation out of a control step when nothing can read its result there, so no value is registered for longer than the schedule needs | [patch](gen-009.patch) |
| 10 | reject | 0.499 | `m2` | a pair of cheap single-cycle units shares when it already reads a common value on one input port, not only when its operands match on every port | [patch](gen-010.patch) |
| 11 | reject | 0.513 | `e2` | size the catch-all function constraint from the peak number of calls one basic block issues, undamped, so a shared unit stops exactly at the floor its own call latency sets | [patch](gen-011.patch) |
| 12 | reject | 0.500 | `s1` | price a candidate unit against the multiplexer tree its own sharing degree builds, instead of against a single 2:1 multiplexer | [patch](gen-012.patch) |
| 13 | reject | 0.500 | `m1` | orient every commutative operation on its shared unit so the unit two input ports see as few distinct sources as possible | [patch](gen-013.patch) |
| 14 | reject | 0.553 | `m2` | tune the per-block demand damping from round(sqrt(n)) to one copy per two concurrent calls plus a base copy | [patch](gen-014.patch) |
| 15 | reject | 0.500 | `e2` | measure a unit against the multiplexing one share of it costs, one 2-to-1 multiplexer per operand port, instead of against a single multiplexer | [patch](gen-015.patch) |
| 16 | reject | 0.500 | `s1` | retry an initiation interval after a feedback-edge conflict, holding the blocking operation back, instead of abandoning the interval on its first conflict | [patch](gen-016.patch) |
| 17 | reject | 0.499 | `m1` | size the bare catch-all from the calls of a loop body that can be in the callee at the same time, not from how many calls the body issues | [patch](gen-017.patch) |
| 18 | reject | 0.499 | `m2` | reserve a quarter of the modelled controller delay out of each control step and each sharing decision, instead of all of it | [patch](gen-018.patch) |
| 19 | reject | 0.532 | `e2` | inside a pipelined loop body a functional unit type may start at most as many operations per control step as its own demand spread over the initiation interval, not as many as the allocation granted | [patch](gen-019.patch) |
| 20 | reject | 0.499 | `s1` | chordal colouring picks the legal register by best fit on width, so a value never widens a register while a register wide enough for it is free | [patch](gen-020.patch) |
| 21 | reject | 0.570 | `e1` | size the multiplexer a constrained unit output is charged for from the operations in the producer basic block, not from every operation of that type in the function | [patch](gen-021.patch) |
| 22 | reject | 0.565 | `m1` | release an operation of a pipelined loop body no earlier than one initiation interval before any consumer can take its result | [patch](gen-022.patch) |
| 23 | reject | 0.543 | `m2` | charge the estimated multiplexer area at twice the functional-unit area it saves when admitting a sharing clique | [patch](gen-023.patch) |
| 24 | reject | 0.500 | `e2` | cap the per-block copy demand by the copies the memory can keep fed, and never below the floor one instance was measured to cost | [patch](gen-024.patch) |
| 25 | reject | 0.553 | `s1` | fold the tail of a pipelined loop body into its last stage, by letting the one control step per interval that would open another stage spend the chaining reserve instead | [patch](gen-025.patch) |
| 26 | reject | 0.654 | `e2` | a storage value takes the legal register whose write multiplexer it would not widen, ranking the registers by their writer sets before the mean affinity | [patch](gen-026.patch) |
| 27 | reject | 0.500 | `m1` | grant the catch-all a copy per call that can be in flight together, read off the block dependence chain, plus one copy to overlap the next iteration when the calls are serialized | [patch](gen-027.patch) |
| 28 | reject | 0.512 | `m2` | charge the sharing of a functional unit one multiplexer of its own precision instead of two, so module binding stops vetoing every unit that costs less than two muxes | [patch](gen-028.patch) |
| 29 | reject | 0.510 | `e2` | module binding charges a sharing pair only the multiplexers that will survive register binding, discounting every port whose two operands the register allocator can and wants to merge | [patch](gen-029.patch) |
| 30 | accept | 0.439 | `s1` | pipeline a shared called leaf instead of replicating it, and grant the copies a pipelined leaf needs rather than one per call the block issues | [patch](gen-030.patch) |
| 31 | reject | 0.438 | `m1` | charge a call the callee own measured longest control step, not the whole clock budget that step was allowed to use | [patch](gen-031.patch) |
| 32 | reject | 0.422 | `m2` | let a load on an asynchronous read memory chain behind its address arithmetic until the variable has more than two references per channel, instead of more than one | [patch](gen-032.patch) |
| 33 | reject | 0.422 | `e2` | pipeline every called leaf that can be pipelined, not only one that a single basic block queues two or more calls on | [patch](gen-033.patch) |
| 34 | reject | 0.422 | `s1` | cap an unconstrained single-cycle unit at the instances its own block bottleneck can keep busy, instead of leaving it one instance per operation | [patch](gen-034.patch) |
| 35 | reject | 0.563 | `e1` | refuse a load on a one cycle direct access memory only when the address multiplexer it really crosses does not fit in the control step, instead of refusing it categorically whenever the variable has more references than channels | [patch](gen-035.patch) |
| 36 | reject | 0.420 | `m1` | two storage values that differ only in signedness and carry the same width no longer conflict, so the register allocator may colour them alike | [patch](gen-036.patch) |
| 37 | accept | 0.416 | `m2` | credit a call six tenths of the control step instead of the whole of it, so the cheap work around a call may share the step it occupies | [patch](gen-037.patch) |
| 38 | reject | 0.450 | `e2` | price the address multiplexer a load on an asynchronous read memory sits behind, and refuse the chaining only when the control step cannot absorb it, instead of refusing it categorically past a reference count | [patch](gen-038.patch) |
| 39 | reject | 0.450 | `s1` | charge each operation its own end delay in the module binding execution frame test, instead of charging one operation the output delay of the other | [patch](gen-039.patch) |
| 40 | reject | 0.449 | `e2` | ask the single shared instance of a called leaf to accept a call every cycle, instead of buying a second copy to take the next one | [patch](gen-040.patch) |
| 41 | accept | 0.406 | `m1` | give the body of a function-pipelined leaf one more stage than the clock period asks for, so its stage stops being the longest path in every caller | [patch](gen-041.patch) |
| 42 | reject | 0.460 | `m2` | a functional unit is too cheap to be worth sharing when it costs less than one multiplexer of its own width, not less than two | [patch](gen-042.patch) |
| 43 | reject | 0.438 | `e2` | read the instance count from what a pipelined copy really serves -- one call per cycle -- so a leaf whose busiest block queues calls on it gets the one doubling worth buying | [patch](gen-043.patch) |
| 44 | reject | 0.443 | `s1` | give a templated pipelined unit one more stage when the variant that merely fits the clock takes more than three quarters of the period | [patch](gen-044.patch) |
| 45 | accept | 0.372 | `m1` | order the sources of every multiplexer tree by the precision they carry, so the levels near the leaves stay as narrow as the values crossing them | [patch](gen-045.patch) |
| 46 | reject | 0.418 | `m2` | the catch-all function constraint grants two instances instead of one, and the offer to accept a call every cycle reaches both of them | [patch](gen-046.patch) |
| 47 | accept | 0.368 | `e2` | credit a call the path the called module was measured to have, with one multiplexer level added where a proxy stands in the way, instead of the whole clock budget | [patch](gen-047.patch) |
| 48 | reject | 0.469 | `s1` | keep splitting the body of a function-pipelined leaf while each further stage really shortens its longest stage path, instead of stopping at one stage more than the period asks | [patch](gen-048.patch) |
| 49 | reject | 0.665 | `e1` | size the catch-all instance count from the deepest queue one basic block builds on a callee, and spend one shared area budget where that queue is deepest | [patch](gen-049.patch) |
| 50 | reject | 0.421 | `m1` | charge the tail of a called module to the control step that reads its result, so the caller holds the result in a register before another module reads it | [patch](gen-050.patch) |
| 51 | reject | 0.451 | `m2` | offer the body of a function-pipelined leaf two stages more than the clock period asks for instead of one, deepest offer first | [patch](gen-051.patch) |
| 52 | reject | 0.372 | `e2` | credit a multi-cycle operation with the path the schedule measured for it, instead of the whole clock budget, so the cheap work beside it keeps the slack that pays for a shared unit | [patch](gen-052.patch) |
| 53 | reject | 0.372 | `s1` | measure a unit against the multiplexing one share of it really costs, one multiplexer per operand port, instead of against a single multiplexer | [patch](gen-053.patch) |
| 54 | reject | 53.5 | `e2` | hold an operation back, step by step, while it runs on a unit with no instance limit, still carries ASAP/ALAP mobility and chains with nothing in the step it would leave | [patch](gen-054.patch) |
| 55 | reject | 0.855 | `m1` | choose a storage value's register among the colours the chordal elimination order leaves free by affinity to the values already in them, instead of by lowest index | [patch](gen-055.patch) |
| 56 | reject | 0.664 | `m2` | the catch-all function constraint grants two instances instead of one, so a block that queues four calls on a plain multi-cycle shared leaf stops paying the whole of its latency four times over | [patch](gen-056.patch) |
| 57 | reject | 0.849 | `e2` | charge a chained load the address multiplexer only when another reference to the same memory unit is already in its control step, so the first reference in a step crosses nothing and chains | [patch](gen-057.patch) |
| 58 | reject | 0.841 | `s1` | order the sources of every multiplexer tree by when the value they carry actually arrives, so the one source chained out of a functional unit crosses a single 2:1 mux instead of log2 N of them | [patch](gen-058.patch) |
| 59 | reject | 0.590 | `m1` | size the catch-all instance count from the call imbalance inside the busiest calling block, so a callee that block queues on is levelled against the next busiest callee there | [patch](gen-059.patch) |
| 60 | reject | 0.839 | `m2` | size the multiplexer in front of a callee registered input from the call sites one instance of it can see, not from every call site of the callee in the program | [patch](gen-060.patch) |
| 61 | reject | 0.846 | `e2` | give each multiplexer tree leaf position to a source by how many states the controller would have to decode it in, so the busiest source sits where no selector ever names it | [patch](gen-061.patch) |
| 62 | reject | 0.435 | `s1` | pipeline the one instance the catch-all grants a called leaf, so the callee latency leaves the product a calling block pays while the instance count stays at one | [patch](gen-062.patch) |
| 63 | reject | 0.849 | `e1` | price a call from the arrival the called module measured and the multiplexer its callers really share, instead of crediting it the whole clock budget | [patch](gen-063.patch) |
| 64 | reject | 0.628 | `m1` | reserve every control step a multi-cycle unit holds in the modulo table of a pipelined loop, and hold an operation back from closing a slot while an emptier one is within the interval | [patch](gen-064.patch) |
| 65 | reject | 0.665 | `m2` | raise the catch-all replication floor to three static call sites, so a leaf called once in each of two loops keeps one instance | [patch](gen-065.patch) |
| 66 | reject | 0.664 | `e2` | charge a sharing multiplexer the bits that actually cross it, instead of the unit precision rounded up to the next library width | [patch](gen-066.patch) |
| 67 | reject | 0.612 | `s1` | give a shared leaf no caller queues on half a period per control step, so its chain is split over more and shorter stages | [patch](gen-067.patch) |
| 68 | reject | 0.662 | `m1` | among the registers a storage value may legally enter, give it the one it already shares a writer with, and keep the colouring only when it costs no extra register | [patch](gen-068.patch) |
| 69 | reject | 0.665 | `m2` | quote the price of sharing a unit at the four-way input multiplexer the binder really builds, not at a two-way one | [patch](gen-069.patch) |
| 70 | reject | 0.665 | `e2` | order the functional-unit types a control step is offered to by the time each really takes from it, the precision it carries included, instead of by its raw speed and then its area | [patch](gen-070.patch) |
| 71 | reject | 0.665 | `s1` | give a multi-cycle operation the slack its last control step really leaves, instead of charging it the whole clock budget | [patch](gen-071.patch) |
| 72 | reject | 0.437 | `m1` | make the one instance the catch-all grants a called leaf accept a new call every cycle, so the callee latency leaves the product every calling block pays | [patch](gen-072.patch) |
| 73 | reject | 0.728 | `m2` | measure the minimum slack over the callee's last control step alone, so the arrival a caller is charged for a call stops being the whole clock budget by arithmetic | [patch](gen-073.patch) |
| 74 | reject | 0.855 | `e2` | choose which register a storage value takes by the flip-flops it adds and the interconnect it already shares, not by colour index | [patch](gen-074.patch) |
| 75 | reject | 0.612 | `s1` | a wildcard instance bound is a count the callers hold, not a design-wide shared-resource declaration that costs the called leaf an input-register stage | [patch](gen-075.patch) |
| 76 | reject | 0.447 | `m1` | give a pipelined shared unit as many instances as its busiest basic block can keep busy, and not one more | [patch](gen-076.patch) |
| 77 | reject | 0.437 | `m2` | hand a functional unit to the timing rule once it is worth half the multiplexer sharing it would need, instead of two of them | [patch](gen-077.patch) |
| 78 | reject | 0.439 | `e2` | ask for the pipelined instance only where a basic block actually queues two or more calls on the leaf, and leave every other leaf its plain single instance | [patch](gen-078.patch) |
| 79 | reject | 0.398 | `s1` | charge a call to a fixed-rate pipelined leaf what the call site crosses, not the callee own worst control step | [patch](gen-079.patch) |
| 80 | reject | 0.446 | `m1` | deepen a fixed-rate called leaf one stage at a time while its chain still splits, so one stage stops being the clock path of every caller | [patch](gen-080.patch) |
| 81 | reject | 0.452 | `m2` | raise the bar for the fixed-rate offer from two call points to four, so a leaf the design calls once per block keeps a plain instance that may register its own inputs | [patch](gen-081.patch) |
| 82 | reject | 0.437 | `e2` | price the multiplexer that sharing puts in front of a unit at the bits its own values really carry, interpolated between the library widths, instead of at the width the unit was stocked at | [patch](gen-082.patch) |
| 83 | reject | 0.437 | `s1` | order by the values they end and start the operations the list scheduler mobility metric leaves tied, so the schedule hands the register allocator fewer values alive at once | [patch](gen-083.patch) |
| 84 | reject | 0.849 | `e1` | charge a shared operation the multiplexer its own control step crosses, not the start offset of the latest member of its clique | [patch](gen-084.patch) |
| 85 | reject | 0.849 | `m1` | size the select in front of a shared functional unit by the distinct values that converge on its widest port, not by the operations that are never live at once on it | [patch](gen-085.patch) |
| 86 | reject | 0.849 | `m2` | give one modulo-schedule attempt three times the retry budget, so a low II is abandoned for being infeasible rather than for running out of effort | [patch](gen-086.patch) |
| 87 | reject | 0.849 | `e2` | charge a shared unit input multiplexer the width of the values that really cross each port, not the precision of the unit behind it | [patch](gen-087.patch) |
| 88 | reject | 0.437 | `s1` | what the catch-all grants a called leaf is a per-caller instance bound and nothing else, neither a hold on the instance for the whole callee latency nor a design-wide shared resource declaration | [patch](gen-088.patch) |
| 89 | reject | 0.431 | `m1` | tighten the end of every control step of a basic block as far as it goes without costing that block a control step or widening its initiation interval, so the longest step is as short as the schedule it already has allows | [patch](gen-089.patch) |
| 90 | reject | 0.434 | `m2` | ask a functional unit only that sharing it not be a loss, one multiplexer of its own precision, instead of twice that before it is allowed to be shared at all | [patch](gen-090.patch) |
| 91 | reject | 0.423 | `e2` | the fixed call rate is granted on the queue one basic block forms in front of the instance, not on the call points the whole design holds | [patch](gen-091.patch) |
| 92 | reject | 0.438 | `s1` | charge a caller the control step of the callee it actually reaches, the first one, instead of the callee own worst control step | [patch](gen-092.patch) |
| 93 | reject | 0.588 | `m1` | let the chordal register allocator choose, among the registers a value may legally join, the one already written by the same unit instance, so the register write multiplexer reuses an input it already has | [patch](gen-093.patch) |
| 94 | reject | 0.664 | `m2` | the levelling rule grants at most two copies of a callee instead of four, on the reading that every copy a block gains past the second is masked by the latency of the callee | [patch](gen-094.patch) |
| 95 | reject | 0.660 | `e2` | charge a shared unit output the wider of its two selection trees, the operations queueing on one instance and the instances feeding one consumer, so extra instances stop making the interconnect look free | [patch](gen-095.patch) |
| 96 | reject | 0.589 | `s1` | among operations the mobility cannot separate, the list scheduler issues first the one that ends more operand lifetimes than it opens, instead of the one whose vertex name sorts first | [patch](gen-096.patch) |
| 97 | reject | 0.472 | `m1` | the queue a block forms does not only decide whether a called leaf is given a fixed call rate, it sizes the instance count, at one instance per two queued calls | [patch](gen-097.patch) |
| 98 | reject | 0.413 | `m2` | credit a call fifty-five hundredths of the control step instead of the whole of it, so the cheap work around a call may share the step it occupies | [patch](gen-098.patch) |
| 99 | reject | 0.423 | `e2` | serve a control step ready functional units by the delay the operation actually waiting on them carries, not by the worst operation their library cell declares | [patch](gen-099.patch) |
| 100 | reject | 0.423 | `s1` | charge the multiplexer that decides how large a clique may be the precision that really crosses the port, not the precision the functional unit declares | [patch](gen-100.patch) |
