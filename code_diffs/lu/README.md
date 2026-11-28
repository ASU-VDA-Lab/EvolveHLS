# Code diff trace of `lu`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 1.62,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "auto",
  "function_proxy": true,
  "hls_div": "nr1",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 160,
  "memory_policy": "ALL_BRAM",
  "module_binding": "WEIGHTED_COLORING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "Os",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "no",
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
| 1 | reject | 0.648 | `i1` | fun_dominator_allocation gives every large callee an explicit one-instance budget | [patch](gen-001.patch) |
| 2 | reject | 0.633 | `i1` | estimate_call_delay prices a call by the callee's own measured longest path instead of the caller's whole clock budget | [patch](gen-002.patch) |
| 3 | reject | 0.611 | `i1` | parametric_list_based lets a load chain behind its own address arithmetic when it is the only access to that memory unit in the control step | [patch](gen-003.patch) |
| 4 | reject | 0.602 | `i1` | cdfc_module_binding prices a compatibility edge by the area the share saves instead of by the slack the schedule has left over | [patch](gen-004.patch) |
| 5 | accept | 0.560 | `m1` | a bounded callee pays for its inner stages with its own cycles, so the caller is charged the measured path divided by the callee stage count | [patch](gen-005.patch) |
| 6 | reject | 0.600 | `m2` | the list scheduler treats an operation whose own delay is at most one setup+hold time as negligible when deciding whether a chained operation overruns the control step | [patch](gen-006.patch) |
| 7 | reject | 0.602 | `e2` | module binding charges a sharing pair the multiplexer delay estimate_muxes measured on that very pair, in place of the blanket one-level mux delay, for units large enough for sharing to pay | [patch](gen-007.patch) |
| 8 | reject | 0.617 | `s1` | a wildcard function constraint budgets a callee one instance per call site, up to one spare, instead of a flat single instance | [patch](gen-008.patch) |
| 9 | reject | 0.622 | `m1` | a chained operation whose own delay is below one setup+hold time is admitted into the control step and accounted as finishing at that step boundary, so admitting it cannot make the step multicycle | [patch](gen-009.patch) |
| 10 | reject | 0.547 | `m2` | the module binding refinement loop ranks the bindings it produced with multiplexer area charged at twice functional unit area | [patch](gen-010.patch) |
| 11 | reject | 0.654 | `e2` | a wildcard function constraint pins a callee only when two of its direct call points share a basic block, so a callee whose call points are one per basic block is left unconstrained | [patch](gen-011.patch) |
| 12 | reject | 0.547 | `s1` | a bounded multi-cycle call is charged the measured path of the state it completes in whenever that is tighter than the per-stage share | [patch](gen-012.patch) |
| 13 | reject | 0.628 | `m1` | slack based module binding may buy a second copy of a functional unit with timing slack alone only while that copy costs no more than eight multiplexer areas, so a large resource keeps its sharing and pays one more multiplexer level instead | [patch](gen-013.patch) |
| 14 | reject | 0.547 | `m2` | a wildcard function constraint budgets a non-contending callee two instances instead of leaving it unconstrained, so the call multiplexer goes while the cap on module binding stays | [patch](gen-014.patch) |
| 15 | reject | 0.654 | `e2` | a call is priced by the measured tail of the callee output path, the ending time of the statement that defines the returned value, whenever that is tighter than the parent per-stage share of the whole measured path | [patch](gen-015.patch) |
| 16 | reject | 0.651 | `s1` | an unbounded call is charged only the path into its inputs against the control step boundary, because the step ends on the done handshake and not on a path through the module | [patch](gen-016.patch) |
| 17 | reject | 0.547 | `m1` | a wildcard function constraint resolves the instance budget in each calling scope, at the smallest value that cancels that callers own call multiplexer, instead of one flat number every caller reads | [patch](gen-017.patch) |
| 18 | reject | 0.625 | `m2` | the scheduler reads every characterized operation delay through a 5 percent margin, so a module stops packing its states until the modelled delay reaches the budget exactly | [patch](gen-018.patch) |
| 19 | reject | 0.557 | `e2` | an operation whose own delay is at most one setup+hold time is chained into the control step it lands in, and its recorded ending time is clamped to the step boundary so the admission never makes it live into the next step | [patch](gen-019.patch) |
| 20 | reject | 0.553 | `s1` | the chordal register binder keeps its minimum register count but spends the choice left over on affinity, so a value lands in the register whose contents the same unit instance wrote and that register input needs no multiplexer | [patch](gen-020.patch) |
| 21 | reject | 0.659 | `e1` | the connection model charges an arithmetic unit output carry only where a second carry-propagating unit continues it | [patch](gen-021.patch) |
| 22 | reject | 0.553 | `m1` | inside a control step the list scheduler serves the ready functional unit type whose most urgent ready operation is the most urgent of all, instead of the static unit order, so the mobility the scheduler is built on decides the order between unit types and not only inside one | [patch](gen-022.patch) |
| 23 | reject | 0.553 | `m2` | the register affinity rule counts a resident only from compatibility weight 5 up, so only a value written by the same functional unit instance attracts a value and every weaker class leaves it in the stock lowest free register | [patch](gen-023.patch) |
| 24 | reject | 0.553 | `e2` | a wildcard pin gives a non-contending callee the smallest instance budget at which the call multiplexer charge vanishes, so the budget follows that callee own call-point count instead of a flat two | [patch](gen-024.patch) |
| 25 | reject | 0.553 | `s1` | an unbounded call is admitted into the control step a running operation holds when every operation still running there is a bounded direct access read, because the wait the call brings absorbs the read instead of the read costing the call a step of its own | [patch](gen-025.patch) |
| 26 | reject | 0.611 | `e2` | the ten module binding iterations are compared on the area-delay product, area times the path the binding leaves, instead of on estimated area alone | [patch](gen-026.patch) |
| 27 | reject | 0.557 | `m1` | a callee with one direct call point reached once keeps no instance cap, because no cap can change what one call point builds | [patch](gen-027.patch) |
| 28 | reject | 0.573 | `m2` | the measured call path is charged to the call site at seven tenths, because the delay model over-states a synthesized soft float module by about half again | [patch](gen-028.patch) |
| 29 | reject | 0.557 | `e2` | the chordal register binder spends its free choice on the consumer side, so a value lands in the register whose residents the same functional unit input port already reads and that port sees one source where it saw two | [patch](gen-029.patch) |
| 30 | reject | 0.557 | `s1` | only a named --constraints entry hides a callee from the dominator allocation, because the blanket wildcard budget is a no-replication cap and not a decision about where the callee lives | [patch](gen-030.patch) |
| 31 | reject | 0.547 | `e2` | the multiplexer charged behind a shared unit counts only the operations that can hold it in the same control step, the ones in the producer own basic block | [patch](gen-031.patch) |
| 32 | reject | 1.41 | `e1` | parametric_list_based holds back an operation whose result has to be stored anyway, while it still owns ALAP mobility, to shorten the lifetime the register binder is handed | [patch](gen-032.patch) |
| 33 | reject | 0.622 | `m1` | the design gets one spare instance of a wildcard-pinned callee, and it goes to the callee with the smallest body among those with two or more call points | [patch](gen-033.patch) |
| 34 | reject | 0.573 | `m2` | the cycle in which a call result appears is charged at most half the control step, instead of the whole step the cap used to allow | [patch](gen-034.patch) |
| 35 | reject | 0.622 | `e2` | the chaining tolerance is spent out of the room the control step still has, so an operation is admitted into the step only when its own combinational path still ends inside the step | [patch](gen-035.patch) |
| 36 | reject | 0.622 | `s1` | the chordal register binder compacts its colouring, emptying the least populated register into the registers its values do not conflict with, so the count falls to what the conflict graph requires instead of what one colouring pass produced | [patch](gen-036.patch) |
| 37 | reject | 0.547 | `m1` | a bounded multi-cycle callee charges the caller only the logic that reaches its return port, measured from the operation that defines the returned value, instead of its worst state path | [patch](gen-037.patch) |
| 38 | reject | 0.616 | `m2` | the phi output multiplexer charge the scheduler adds to every operation is weighted at one half instead of applied whole | [patch](gen-038.patch) |
| 39 | reject | 0.622 | `e2` | a multiplexer tree is built by merging the two inputs that settle earliest, so the source that settles last crosses the fewest multiplexer levels | [patch](gen-039.patch) |
| 40 | reject | 0.685 | `s1` | a wildcard function constraint leaves its largest shared callee unconstrained, so module binding may give each of its call points its own instance and the operand multiplexer in front of the shared one leaves the netlist | [patch](gen-040.patch) |
| 41 | reject | – | `e2` | a consumer of an unbounded call is admitted into the call own control step and timed from the start of the done cycle plus one controller delay, instead of from the step boundary the call fills | [patch](gen-041.patch) |
| 42 | reject | 0.547 | `m1` | a commutative operation puts its operands on the input ports of the unit instance it shares so that each port sees as few distinct sources as possible, through the port swap predicate bambu carries and never sets | [patch](gen-042.patch) |
| 43 | reject | 0.547 | `m2` | a wildcard function constraint budgets a callee one spare instance above its call-site count, so the resource table the scheduler reads is slack instead of exactly tight | [patch](gen-043.patch) |
| 44 | reject | 0.547 | `e2` | a call is charged the area its callee own module binding measured, the instance count of every unit it allocated times that unit area, instead of the flat fake number add_library credits every synthesized function with | [patch](gen-044.patch) |
| 45 | reject | 0.547 | `s1` | the chordal register binder keeps its minimum register count but spends the choice left over on the read side, so a value lands in the register whose residents are read by the same functional unit input port and that port multiplexer loses an input | [patch](gen-045.patch) |
| 46 | reject | 0.697 | `e1` | a callee the wildcard pin already fixed at one instance, and reached from two or more call points of one caller, is shared through its proxy wrapper instead of through operand multiplexers in the caller datapath | [patch](gen-046.patch) |
| 47 | reject | 0.547 | `m1` | a store blocks chaining only for the operation that reaches the memory too, instead of for everything that follows it | [patch](gen-047.patch) |
| 48 | reject | 0.547 | `m2` | an operation whose start is within one setup+hold of the control step boundary counts as the first operation of that step, not as a chained one, so the six refusals written for a shared step are not applied to it | [patch](gen-048.patch) |
| 49 | reject | 0.547 | `e2` | a wildcard function constraint hands the free spare instance to every callee whose call points never share a basic block, whatever its call point count, and keeps the counted budget only where the call points can contend | [patch](gen-049.patch) |
| 50 | reject | 0.547 | `s1` | the price module binding pays for sharing a unit counts one multiplexer on each of the unit operand ports, instead of one multiplexer in total | [patch](gen-050.patch) |
| 51 | reject | 0.547 | `m1` | a combinational operation with a whole control step of ALAP slack, and no consumer that can run in the current step, is held back one step instead of being taken as soon as it is ready, so its value feeds its consumer directly rather than through a register | [patch](gen-051.patch) |
| 52 | reject | 0.547 | `m2` | module binding keeps a share whose execution frame overshoots the scheduled clock by up to a quarter, instead of derating that clock by three percent before refusing | [patch](gen-052.patch) |
| 53 | reject | 0.610 | `e2` | every functional unit nothing else constrained is published with an instance budget equal to the largest number of its operations one basic block holds, instead of unconstrained | [patch](gen-053.patch) |
| 54 | reject | 0.547 | `s1` | a chained external call pays only the part of the controller delay that the measured producer-consumer select path does not already cover, instead of that flat delay on top of it | [patch](gen-054.patch) |
| 55 | reject | 0.613 | `e2` | a register whose every storage value is live-in to one state and live-out of one state is built without a write enable, as register_STD instead of register_SE | [patch](gen-055.patch) |
| 56 | reject | 0.547 | `m1` | a wildcard-budgeted callee is budgeted again one caller at a time, by the call points on that caller own edge, so no caller carries an instance for a call it does not make | [patch](gen-056.patch) |
| 57 | reject | 0.547 | `m2` | the modulo scheduler budgets its search by the number of operations in the loop body, three refusals each, instead of by the bare constant maxII plus II | [patch](gen-057.patch) |
| 58 | reject | 0.563 | `e2` | the chordal register binder spends a finite budget of two extra registers per function, giving the value written by the function's slowest producer a register of its own where the stock choice would have mixed it with another unit instance | [patch](gen-058.patch) |
| 59 | reject | 0.547 | `s1` | a callee whose instance budget came from a wildcard constraint still takes part in the dominator and proxy allocation, because a cap says how many instances may exist and not which function holds them | [patch](gen-059.patch) |
| 60 | reject | 0.573 | `e2` | module binding weighs a unit against one multiplexer before it decides the unit is too small to share; weigh it against every instance folding could remove, one for each basic block past the first that its operations live in | [patch](gen-060.patch) |
| 61 | reject | 0.538 | `m1` | the chordal register binder keeps its register count but picks the colour by width, best fit, so a value lands in the narrowest register it already fits in and the wider registers stay free for the wider values | [patch](gen-061.patch) |
| 62 | reject | 0.628 | `m2` | the dominator allocation declares a callee a shared function of its one caller, so a single-caller helper becomes a wrapped proxy pinned to one instance instead of an unbounded work-library unit | [patch](gen-062.patch) |
| 63 | reject | 0.531 | `e2` | the operand ports of a shared unit are charged the multiplexer the binder really builds there, counted over every operation bound to the instance and not over the contending ones, because an input port is one wire whichever state drives it | [patch](gen-063.patch) |
| 64 | reject | – | `s1` | a one-cycle direct access read is charged to the control step only for the path that produces its address, not for the access the cycle it owns already pays for | [patch](gen-064.patch) |
| 65 | reject | 0.696 | `e1` | the wildcard instance pin is priced instead of taken on faith, and withheld from a callee whose call points cannot drive a selection | [patch](gen-065.patch) |
| 66 | reject | 0.613 | `m1` | an operation reaching a unit the module binder may share is charged the one multiplexer level that share would build, so the schedule leaves the slack the binder asks for before it decides to replicate instead | [patch](gen-066.patch) |
| 67 | reject | 0.531 | `m2` | the ban on chaining across a one-cycle direct-access memory port fires only when the array reference count exceeds four times the port channel count, instead of exceeding it at all | [patch](gen-067.patch) |
| 68 | reject | 0.531 | `e2` | two storage values share a register when they round to the same register width, whatever their front-end type, because a register is flip-flops and carries no type | [patch](gen-068.patch) |
| 69 | reject | 0.531 | `s1` | a bounded callee with a state boundary of its own returns its result from its own register, so the caller is charged only the handshake decode and that register setup, not a share of the callee path | [patch](gen-069.patch) |
| 70 | reject | 0.538 | `m1` | every functional unit type the allocator leaves unconstrained gets a concurrency ceiling, so an operation that still has slack is pushed out of a control step already holding the busiest count instead of widening the peak module binding reads | [patch](gen-070.patch) |
| 71 | reject | 0.538 | `m2` | the module binder measures every operation slack and its execution-frame test against the whole scheduled clock period plus a margin, instead of against 3 percent less clock than the scheduler itself used | [patch](gen-071.patch) |
| 72 | reject | 0.538 | `e2` | the wildcard instance pin is budgeted one instance per call point, counted on the dominator subgraph, instead of one instance categorically | [patch](gen-072.patch) |
| 73 | reject | 1.95 | `s1` | every functional unit type the allocator leaves unconstrained gets a balanced share of each control step, the type operations of the block divided by the length of its relaxation, and an operation over the share waits a step while the relaxation still allows it somewhere later | [patch](gen-073.patch) |
| 74 | reject | 0.644 | `e2` | the chordal register binder re-colours its own colour classes with Culberson iterated greedy and installs the result only when it uses strictly fewer registers | [patch](gen-074.patch) |
| 75 | reject | 0.531 | `e2` | a callee the allocator leaves to module binding is budgeted at its direct call point count instead of at infinity, the most copies of it any schedule can reach | [patch](gen-075.patch) |
| 76 | reject | 0.531 | `m1` | the cost of sharing a functional unit is one multiplexer per operand port, not one per unit, because the binder puts a selection on each port and each port is a separate wire | [patch](gen-076.patch) |
| 77 | reject | 0.548 | `m2` | the module binder calls a functional unit too small to share when it is worth less than one multiplexer, not less than two, because a unit with one varying operand buys only one multiplexer when it is shared | [patch](gen-077.patch) |
| 78 | reject | 0.686 | `e2` | a callee becomes one shared module when the design would otherwise hold more than one instance of it, not when more than one function names it | [patch](gen-078.patch) |
| 79 | reject | 0.531 | `s1` | a store closes a control step only against another memory access, because a store returns no value and nothing after it has a combinational path from it | [patch](gen-079.patch) |
| 80 | reject | 1.59 | `m1` | a chained combinational cone may grow only as long as the slowest indivisible operation already admitted into the same control step, and an operation with ALAP mobility that would make it longer waits a step | [patch](gen-080.patch) |
| 81 | reject | 0.686 | `m2` | a callee reached from several points inside a single caller is allocated as a shared function, so the skip that keeps it out now asks for one call point as well as one caller | [patch](gen-081.patch) |
| 82 | reject | 0.531 | `e2` | the steering multiplexer of a shared unit is charged only where the operations bound to it genuinely dwarf its instance budget, with a margin of two on the budget, because an operation count taken over the whole function and an instance count taken in one control step are not on the same scale | [patch](gen-082.patch) |
| 83 | reject | 0.548 | `s1` | once a region is scheduled, the deepest operation of its deepest control step is moved into the next step whenever the move disturbs nothing, so the longest chained cone falls without a control step being spent | [patch](gen-083.patch) |
| 84 | reject | 0.684 | `e1` | a compatibility edge is priced by the multiplexers the share really builds on the operand ports, against the one copy of the datapath it saves, instead of by a constant standing in for that multiplexer count | [patch](gen-084.patch) |
| 85 | reject | 0.531 | `e2` | the multiplexer in front of a memory port is charged for the accesses that can hold the port in the same control step, the ones in the asking access own basic block, instead of every access to the array in the function | [patch](gen-085.patch) |
| 86 | reject | 1.96 | `m1` | every functional unit type the allocator leaves unconstrained gets a concurrency ceiling, and an operation with slack in the ASAP/ALAP relaxation is deferred a control step at a time rather than widening the peak count a control step holds | [patch](gen-086.patch) |
| 87 | reject | 0.531 | `m2` | a pair of operations may share a unit only when both keep three multiplexer delays of slack spare, the cost of a whole mux tree level, instead of one multiplexer delay | [patch](gen-087.patch) |
| 88 | reject | 0.531 | `e2` | a wildcard function constraint budgets a callee one instance per call point of its busiest caller, under a ceiling, instead of a flat one | [patch](gen-088.patch) |
| 89 | reject | 0.531 | `s1` | an operation a whole control step clear of the critical chain is refused a chained start once the chain in that step already passed half the clock period, so the step the greedy pass fills first stops being the one that sets the achieved path | [patch](gen-089.patch) |
| 90 | reject | 0.564 | `e2` | the operand multiplexer tree is built by merging the two earliest-arriving sources first, instead of by the one two-valued register against everything else split | [patch](gen-090.patch) |
| 91 | reject | 0.613 | `e2` | an unconstrained leaf callee is budgeted one instance in each caller, because a module driven by a start and done handshake can only have one call running at a time | [patch](gen-091.patch) |
| 92 | reject | 0.531 | `m1` | the test that calls a functional unit too small to share is scaled by the share of its own path the unit keeps once a multiplexer is put in front of it, so the break-even is stated in area and in delay together | [patch](gen-092.patch) |
| 93 | reject | 0.531 | `m2` | the module binder reads its small-unit threshold as a cost break-even rather than an area one, four multiplexers per multiplexed port over two ports, so a merge that builds any new operand multiplexer is refused | [patch](gen-093.patch) |
| 94 | reject | 0.548 | `e2` | a callee leaves the dominator sharing analysis when the unit the backend builds for it is combinational, instead of when its name is one of five | [patch](gen-094.patch) |
| 95 | accept | 0.528 | `s1` | a small unit that feeds an operation pinned to a state boundary of its own, a multi-cycle call or a memory access, has to be worth its own area plus the multiplexer a merge puts in front of it | [patch](gen-095.patch) |
| 96 | reject | 0.531 | `e2` | the list scheduler serves the functional unit types of a control step tightest bin first, the units whose instance budget can run out before the units whose budget cannot, instead of fastest first | [patch](gen-096.patch) |
| 97 | reject | 0.613 | `m1` | a large callee reached from more than one call point is given an instance budget of one, instead of being left free to be replicated once per concurrent call | [patch](gen-097.patch) |
| 98 | reject | 0.531 | `m2` | the module binder credits a merge with the two-level multiplexer tree a clique really builds, instead of the single 2-to-1 level a pair would build, so its slack test refuses mux-heavy merges on operations with less than a full tree of slack | [patch](gen-098.patch) |
| 99 | reject | 0.531 | `e2` | the list scheduler serves the unit types that pin a control step to a state boundary of their own last, a memory access or a call of more than one cycle, so that everything which closes nothing is packed in beside them first | [patch](gen-099.patch) |
| 100 | reject | 0.574 | `s1` | the chordal register binder spends its free colour choice on the multiplexer the merge builds, taking the free colour whose values already leave this value own source instead of the lowest free colour index | [patch](gen-100.patch) |
