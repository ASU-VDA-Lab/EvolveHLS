# Code diff trace of `seidel-2d`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 0.783,
  "constdiv_lowering_mode": "llvm_magic",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.95,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "nr1",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TTT_CLIQUE_COVERING_FAST",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O1",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "yes",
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
| 1 | reject | 0.796 | `i1` | a blanket wildcard function constraint gives a multiply-called leaf callee two instances instead of one | [patch](gen-001.patch) |
| 2 | reject | 0.757 | `i1` | unconstrained cheap datapath units get a finite instance cap in functions whose schedule is dominated by multi-cycle work | [patch](gen-002.patch) |
| 3 | reject | 0.800 | `i1` | the list scheduler holds back an operation whose result no consumer is waiting for, as long as it costs no control step | [patch](gen-003.patch) |
| 4 | reject | 0.801 | `i1` | the chordal register allocator takes, among the feasible colors, the one holding the most affine value instead of the lowest one | [patch](gen-004.patch) |
| 5 | reject | 0.833 | `m1` | the delay model charges every connection for the buffer tree the produced value needs to reach all of its readers | [patch](gen-005.patch) |
| 6 | reject | 0.934 | `m2` | a chained operation is charged 8 per cent of the control step, on top of the setup+hold, phi and mux margins, before it may be packed behind another operation | [patch](gen-006.patch) |
| 7 | reject | 0.800 | `e2` | the chordal register allocator recolors inside the same register budget by the consumer operand ports a register already feeds, instead of taking the lowest feasible color | [patch](gen-007.patch) |
| 8 | reject | 1.22 | `s1` | a called function whose single instance would need a mux tree deeper than one level is left unconstrained, so module binding and not this pass decides how many instances it gets | [patch](gen-008.patch) |
| 9 | reject | 0.775 | `m1` | each basic block takes the largest chaining reserve that does not cost it a control step, so the fullest control steps give up their last chained operation for free | [patch](gen-009.patch) |
| 10 | reject | 0.757 | `m2` | the affinity recoloring weighs a register occupancy above affinity, so it balances the values over the register budget instead of packing them | [patch](gen-010.patch) |
| 11 | reject | 0.801 | `e2` | a blanket constraint pattern writes no instance count for a function with a single call point in the whole design, where one instance is the only count possible | [patch](gen-011.patch) |
| 12 | reject | 0.801 | `s1` | the delay model charges a value only for the buffer stages beyond the four unit loads its producer is characterized to drive | [patch](gen-012.patch) |
| 13 | reject | 0.839 | `m1` | the chordal register allocator levels the register occupancy with single value moves that keep every value feasible, instead of replacing the whole coloring | [patch](gen-013.patch) |
| 14 | reject | 0.757 | `m2` | the implicit instance ceiling of a bare constraint pattern is two rather than one, so the ceiling stops being the number of instances and becomes room the binder may use | [patch](gen-014.patch) |
| 15 | reject | 0.946 | `e2` | the connection delay charges only the part of a value fanout buffer tree above the single unit load the library already characterized, so a net with at most two readers pays nothing | [patch](gen-015.patch) |
| 16 | reject | 0.757 | `s1` | an unconstrained functional unit takes at most one instance per control step while the operation still owns a control step of mobility, so the scheduler spreads the work it is not paid to parallelize | [patch](gen-016.patch) |
| 17 | reject | 0.775 | `m1` | the instance count of a called function is the concurrency of its call points, the widest level of them in the dependence graph, instead of an unconditional single instance | [patch](gen-017.patch) |
| 18 | reject | 0.775 | `m2` | the area a shared functional unit is normalized by is the multiplexing the sharing really costs, one 2-to-1 multiplexer per input port of the unit instead of one in total | [patch](gen-018.patch) |
| 19 | reject | 0.801 | `e2` | the chaining reserve is charged once for every operation a control step already holds chained, so a step holding one operation alone pays nothing and a deep chain pays per link | [patch](gen-019.patch) |
| 20 | reject | 0.775 | `s1` | a compatibility edge in module binding is dropped when the multiplexing the pairing adds costs at least as much area as the second unit it saves | [patch](gen-020.patch) |
| 21 | reject | 0.757 | `e1` | the multiplexer charged on an edge entering a call with registered inputs follows the sources that actually reach the argument port, with the callee own results counted as one leg | [patch](gen-021.patch) |
| 22 | reject | 0.839 | `m1` | the SDC code motion refuses a hoist that no operand dies at, so a hoist never adds a value live across the blocks it crosses | [patch](gen-022.patch) |
| 23 | reject | 0.847 | `m2` | the register occupancy move rule takes the most affine feasible destination first and uses the occupancy drop only to break an affinity tie | [patch](gen-023.patch) |
| 24 | reject | 0.839 | `e2` | the instance budget the wildcard constraint gives a called function is the number of its call points that share a basic block and a dependence level, instead of a flat one | [patch](gen-024.patch) |
| 25 | reject | 0.902 | `s1` | an operation chained behind another in the same control step is charged three quarters of its characterized delay, because the logic optimizer merges the two | [patch](gen-025.patch) |
| 26 | reject | 0.786 | `m1` | a register occupancy move is admitted only when the destination already holds a value written by the same functional unit instance, so no move can mint an input multiplexer leg | [patch](gen-026.patch) |
| 27 | reject | 0.847 | `m2` | the instance count a countless constraints entry gives a called function goes from 1 to 2, so a chain of calls the dependences already serialise is not also bounded to one unit | [patch](gen-027.patch) |
| 28 | reject | 0.840 | `e2` | the connection delay model charges the fanout buffer tree of a value whose reader count reaches the top octave of what its own function produces | [patch](gen-028.patch) |
| 29 | reject | 0.770 | `s1` | the multiplexer tree over the sources of a port pairs the two earliest arriving at each step, so a functional unit output reaches the target through fewer levels, and the refuted chordal recoloring is dropped | [patch](gen-029.patch) |
| 30 | reject | 0.801 | `e2` | the instance count of a shared function is derived from its call-point count, so a function whose call points would overfill one instance keeps the multiplexer in front of it within two levels | [patch](gen-030.patch) |
| 31 | reject | 0.770 | `m1` | module allocation admits no more instances of a called function than its own data dependences can keep busy, capping the count at k - L + 1 over the longest dependence chain | [patch](gen-031.patch) |
| 32 | reject | 0.770 | `m2` | the SDC refinement that moves an indirect memory access out of the control step of an external call is tuned from a distance of one step to zero | [patch](gen-032.patch) |
| 33 | reject | 0.770 | `e2` | a called function is shared only with the callers whose call points merge inside the multiplexer levels its busiest caller already pays alone, instead of with all of them | [patch](gen-033.patch) |
| 34 | reject | 0.780 | `s1` | module allocation credits a combinational operation narrower than its unit the delay interpolated between the two width rungs of the library that bracket it, instead of the upper rung | [patch](gen-034.patch) |
| 35 | reject | 0.757 | `e1` | the SDC scheduler balances an unconstrained functional unit over the control steps the multi-cycle work of a block already costs, instead of leaving its operations packed in the earliest feasible step | [patch](gen-035.patch) |
| 36 | reject | 0.774 | `m1` | a register is built without a write enable when no value it holds is live-in at two states the FSM joins by an edge, so the enable multiplexer and the controller term that selects it both disappear; the refuted chordal recoloring is dropped | [patch](gen-036.patch) |
| 37 | reject | 0.813 | `m2` | the delay charged to a connection leaving an adder, a compare or a gep is tuned from 0.6 of the setup and hold time down to 0.15, because this device has no carry chain for a value to pay for leaving | [patch](gen-037.patch) |
| 38 | reject | 0.786 | `e2` | the SDC timing constraint cuts a chained chain evenly over the step boundaries it already needs instead of filling each step to the clock period in turn | [patch](gen-038.patch) |
| 39 | reject | 0.757 | `s1` | the chordal order gets a second opinion from a saturation degree order and the register count keeps whichever of the two is smaller; the refuted occupancy recoloring is dropped | [patch](gen-039.patch) |
| 40 | reject | 0.757 | `e2` | a called function is shared when its call points contend for the one instance, not when it has two callers, and a function already pinned to one instance enters the dominator map instead of being excluded from it | [patch](gen-040.patch) |
| 41 | reject | 0.757 | `m1` | the SDC scheduler delays every operation its solution leaves slack on, as far as that operation own constraints and its basic block end allow, to cut the number of values live at the fullest control step | [patch](gen-041.patch) |
| 42 | reject | 0.757 | `m2` | two storage values share a register when their widths round up to the same power of two, not only when the widths are exactly equal | [patch](gen-042.patch) |
| 43 | reject | 0.757 | `e2` | the wildcard function constraint gives one extra instance to the single called function that dominates the call point ranking, instead of one instance to every called function alike | [patch](gen-043.patch) |
| 44 | reject | 0.757 | `s1` | module allocation prices a functional unit sharing against one multiplexer per data input port the sharing has to multiplex, and against none on a port tied to the characterizing constant of the unit, instead of against a single multiplexer whatever the operand count | [patch](gen-044.patch) |
| 45 | reject | 0.757 | `e2` | the affinity recoloring is spent only on the storage values no consumer is waiting for, and a waited-for value keeps a register of its own | [patch](gen-045.patch) |
| 46 | reject | 0.757 | `e1` | a callee becomes one shared module only when the copies it saves cost more than the multiplexers and the proxies that sharing needs | [patch](gen-046.patch) |
| 47 | reject | 0.764 | `m1` | a chained connection is charged for the load the value crossing it drives, counted in loaded bits, so a producer with many sinks costs the step more than one with a single sink | [patch](gen-047.patch) |
| 48 | reject | 0.757 | `m2` | one control step of waiting is worth one control step of static slack in the dynamic-mobility priority of the list scheduler, instead of a thousand | [patch](gen-048.patch) |
| 49 | reject | 0.741 | `e2` | the one-instance cap a called function gets is taken from the widest set of its call points no dependence orders, instead of from the constant 1 | [patch](gen-049.patch) |
| 50 | reject | 0.840 | `s1` | every boundary between two operations chained into one control step is charged one gate level at the width of the value crossing it, where this device charged it nothing | [patch](gen-050.patch) |
| 51 | reject | 0.805 | `m1` | an operation whose result would otherwise cross a control step boundary is delayed, inside its own constraints, until it ends in the step its consumers start, so the value is chained instead of registered | [patch](gen-051.patch) |
| 52 | reject | 0.805 | `m2` | a waited-for storage value takes the lowest feasible register instead of the lowest empty one, and a parked value left no clean register ranks the rest by affinity instead of taking the lowest | [patch](gen-052.patch) |
| 53 | reject | 0.805 | `e2` | the load a value drives is charged where the value is registered too, as a third candidate for the end delay of a producer whose consumer sits in a later control step, adopted only when it beats the phi and DSP register delays already there | [patch](gen-053.patch) |
| 54 | reject | 0.805 | `s1` | the SDC scheduler asks its own system for one more constraint per value, that the producer start no more than its own cycle latency before the step its earliest consumer starts, and keeps the constraint when the re-solved system is feasible and the schedule has not grown | [patch](gen-054.patch) |
| 55 | reject | 0.805 | `m1` | the affinity recoloring prefers, among the feasible parked registers, the one that already drives the most of this value's read ports, with the parent's affinity weight kept as the tie-break | [patch](gen-055.patch) |
| 56 | reject | 0.805 | `m2` | a function reached through more than one direct call point is mapped as a shared single-instance module even when it has only one caller, so the single-caller skip becomes a threshold on the call points rather than on the callers | [patch](gen-056.patch) |
| 57 | reject | 0.805 | `e2` | the sdc scheduler takes a second opinion on its step assignment in which every multi-sink producer gives up one step of the lead the ASAP solution gives it over its earliest consumer, adopted only when the loaded bit-steps waiting in a register fall and no control step is spent | [patch](gen-057.patch) |
| 58 | reject | 0.802 | `s1` | the parked-only affinity recoloring is rebuilt on the lowest-feasible sweep, so a value never leaves its lowest feasible register to occupy an empty one, only to join a register that already holds an affine parked value | [patch](gen-058.patch) |
| 59 | reject | 0.799 | `e2` | a function reached from several call points of a single caller is shared as one wrapped module in that caller, because call points and not callers are what contend for it | [patch](gen-059.patch) |
| 60 | reject | 0.802 | `m1` | the load charge counts the distinct functional units the sinks of a value land on instead of its uses, so uses that share a unit collapse to one port | [patch](gen-060.patch) |
| 61 | reject | 0.802 | `m2` | the waited-for exclusion in the chordal affinity recoloring becomes a rung of the compatibility ladder instead of an absolute gate, so a parked value may join a register a consumer is waiting on when it shares that register driver | [patch](gen-061.patch) |
| 62 | reject | 0.802 | `e2` | the blanket one-resource constraint is written only where the call structure does not already bound the function at one instance, and a propagated constraint only ever tightens the caller count | [patch](gen-062.patch) |
| 63 | reject | 0.802 | `s1` | the multiplexer area the model charges a shared unit counts the select side too, one byte-wide slice of multiplexer per select bit of the tree, clamped so the select charge never exceeds the legs it controls | [patch](gen-063.patch) |
| 64 | reject | 0.741 | `e1` | the SDC order that decides which operation of a shared unit gets it first is taken from how much work the dependences still owe from each of them on, instead of from the vertex index | [patch](gen-064.patch) |
| 65 | reject | 0.768 | `m1` | the blanket one-instance constraint is written as one resource per call point when the call points are totally ordered by the dependences of their caller, because the count then decides an input multiplexer and not an area | [patch](gen-065.patch) |
| 66 | reject | 0.802 | `m2` | the sharing bar weighs a unit against a multiplexer leg on marginal area, with the library characterization offset taken off both sides instead of one unit of area off the leg | [patch](gen-066.patch) |
| 67 | reject | 0.802 | `e2` | the SDC system is solved a second time under a critical path queue for the shared functional units and the shorter of the two schedules is kept, so a loop can only lose control steps | [patch](gen-067.patch) |
| 68 | reject | 0.802 | `s1` | the ban on merging a parked value into a register that holds a waited-for value becomes the test that pays for it, so the merge is allowed exactly when every waited-for value there is written by the same functional unit instance | [patch](gen-068.patch) |
| 69 | reject | 0.741 | `e2` | module allocation prices the module binder sharing gate at the multiplexer the sharing group really builds, not at one 2-to-1 level | [patch](gen-069.patch) |
| 70 | reject | 0.928 | `m1` | the list scheduler holds a ready operation back by the slack its own basic block has for it, so a value is produced near the step that consumes it instead of as early as the dependences allow | [patch](gen-070.patch) |
| 71 | reject | 0.761 | `m2` | a parked value leaves its lowest feasible register only for a register whose affinity reaches 3, the lowest weight that names something the two values share, so a merge that collapses no multiplexer leg is not spent | [patch](gen-071.patch) |
| 72 | reject | 0.768 | `e2` | the chain proof asks for a total order only inside each basic block, because the scheduler never puts two basic blocks in one control step | [patch](gen-072.patch) |
| 73 | reject | 0.768 | `s1` | the end-of-step reserve the list scheduler holds back is charged only to the operations whose output a phi really reads, and to a multi-way branch, because that reserve is the output multiplexer sitting before the capture and nothing else | [patch](gen-073.patch) |
| 74 | reject | 0.800 | `e2` | a waited-for storage value exchanges registers with a parked value in a lighter one whenever both stay feasible, so the values a consumer waits on carry fewer co-tenants at the register count the coloring already reached | [patch](gen-074.patch) |
| 75 | reject | 0.800 | `e2` | the blanket one-instance count is raised to the depth of the deepest chain of call points, the largest count no schedule can spend on a second module | [patch](gen-075.patch) |
| 76 | reject | 0.761 | `m1` | an operation is credited the load on the function parameters it reads, the one input net this model charges nothing for anywhere | [patch](gen-076.patch) |
| 77 | reject | 0.761 | `m2` | module binding tests a pair for sharing against the whole scheduling period instead of a third derate of it, so the execution frame test stops charging the multiplexer a price the slack gate already charges | [patch](gen-077.patch) |
| 78 | reject | 1.19 | `e2` | a function whose call points cannot be replicated gets no resource constraint at all, instead of the count of its call points | [patch](gen-078.patch) |
| 79 | reject | 0.761 | `s1` | the multiplexer that module binding weighs a unit against is taken at the live width of the values the unit carries instead of at the characterized width rung the operations were rounded up to | [patch](gen-079.patch) |
| 80 | reject | 0.805 | `e2` | the ceil in the sdc timing constraint grants a chained pair up to eight per cent of the scheduling period before it forces a control step boundary, in inverse proportion to the load the chain head drives | [patch](gen-080.patch) |
| 81 | reject | 1.20 | `e1` | a wildcard-matched callee keeps its one-instance cap only where the dependences leave two of its awaited call points independent, instead of always | [patch](gen-081.patch) |
| 82 | reject | 0.741 | `e2` | module allocation weighs a unit against the multiplexers sharing its candidate operations really builds, counted over the distinct sources of each operand port, instead of against exactly one | [patch](gen-082.patch) |
| 83 | reject | 0.761 | `m1` | the control steps the SDC solver returns are load balanced after the solve, each datapath operation moved to a later control step its own basic block already occupies and only while every difference constraint still holds | [patch](gen-083.patch) |
| 84 | reject | 0.815 | `m2` | two storage values may share a register when the narrower fills at least half of the wider, so the width rule thresholds the bits a merge wastes instead of the power-of-two rung the widths land on | [patch](gen-084.patch) |
| 85 | reject | 0.773 | `e2` | module allocation writes a finite instance budget for a unit type, the most of its operations that any one basic block holds, when the model says the merge pays | [patch](gen-085.patch) |
| 86 | reject | 0.761 | `s1` | the weight between an operation and the conditional branch that closes its own basic block is taken over the chains ending inside that block instead of over every chain the operation starts | [patch](gen-086.patch) |
| 87 | reject | 0.802 | `e2` | the parked value picks its merge target by the occupancy of the candidate register, charged max_weight per value it already holds, so a merge lands on the least loaded feasible register and affinity decides only between equally loaded ones | [patch](gen-087.patch) |
| 88 | reject | 0.761 | `e2` | the blanket one-instance constraint is written as one resource per call point when the call points are one chain through the results of the called function, because the count decides a multiplexer depth and not an area | [patch](gen-088.patch) |
| 89 | reject | 0.761 | `m1` | the SDC solution is read as one extreme point and not as the answer: every operation its successors do not wait for is moved to the latest step its own recorded bounds allow, so a result is not written into a register steps before the step that reads it | [patch](gen-089.patch) |
| 90 | reject | 0.798 | `m2` | two storage values share a register only when their widths are equal, so the width rule drops the power-of-two bucket that is its only live rung inside a soft-float body | [patch](gen-090.patch) |
| 91 | reject | 0.761 | `e2` | the chain split is written at the smallest count the connection time charge cannot tell from one resource per call point, because that charge is an integer division and every count above half the call points writes the same zero | [patch](gen-091.patch) |
| 92 | reject | 0.761 | `s1` | a shift by a constant is credited no execution time wherever allocation gave it a unit, which is the rule this file already applies wherever it gave it none | [patch](gen-092.patch) |
| 93 | reject | 0.798 | `m1` | a storage value pair written by one instance of one functional unit keeps the right to share a register when its two widths differ, because that merge adds no multiplexer leg | [patch](gen-093.patch) |
| 94 | reject | 0.805 | `m2` | the resource count written for a chained call set is halved, so one multiplexer level is charged on the shared adder instead of none | [patch](gen-094.patch) |
| 95 | reject | 0.798 | `e2` | the load charge counts a value sink once per operand port that exists instead of once per static use, folding the uses of one functional unit type down to the instances module allocation gives it | [patch](gen-095.patch) |
| 96 | reject | 0.798 | `s1` | a parked producer is moved to the step its consumer reads it in, so a value is not born at the front of its block and then held in a register of its own | [patch](gen-096.patch) |
| 97 | reject | 0.786 | `e2` | the blanket count the pass invents for a bare constraint pattern is two instances, not one, for a function that a single caller reaches from several call points: one multiplexer level of the count delay charge given back for one licensed instance | [patch](gen-097.patch) |
| 98 | reject | 0.741 | `e2` | the blanket no-chaining veto in front of a load from a contended memory port becomes an address path budget test, and the veto turns out to be unreachable on a block RAM design | [patch](gen-098.patch) |
| 99 | reject | 0.805 | `m1` | a scalar definition is held within two control steps of the first operation that reads it, under the ASAP schedule length as a cap, so a value stops occupying a register over the dead interval the ASAP solution leaves before its first read | [patch](gen-099.patch) |
| 100 | reject | 0.805 | `m2` | the width granularity parameter of the storage value compatibility rule is set to its middle rung, the power-of-two bucket for a mixed pair, so the two soft-float leaves stop splitting one register per width | [patch](gen-100.patch) |
