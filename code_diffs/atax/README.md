# Code diff trace of `atax`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 1.85,
  "constdiv_lowering_mode": "llvm_magic",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.75,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "nr2",
  "hls_fpdiv": "G",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "BIPARTITE_MATCHING",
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
  "timing_model": "SIMPLE"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.735 | `i1` | leave single-caller leaf functions out of the blanket one-instance constraint in fun_dominator_allocation | [patch](gen-001.patch) |
| 2 | accept | 0.633 | `i1` | correct the call delay a bounded synthesized function publishes to its callers, floored at the operand mux, start decode and setup | [patch](gen-002.patch) |
| 3 | reject | 0.691 | `i1` | retry a non-phi loop-carried feedback violation under a tabu bound instead of abandoning the initiation interval | [patch](gen-003.patch) |
| 4 | reject | 0.592 | `i1` | let chordal register coloring pick, among the registers a value may take, the one its values share a writer with | [patch](gen-004.patch) |
| 5 | reject | 0.611 | `m1` | credit the module binding sharing gate with the register input multiplexer that replicating a functional unit adds | [patch](gen-005.patch) |
| 6 | reject | 0.592 | `m2` | charge the external multi-cycle chaining gate the margin its sibling multi-cycle gate charges, instead of the whole FSM controller delay | [patch](gen-006.patch) |
| 7 | reject | 0.610 | `e2` | count a register data input in distinct driver instances instead of summed pairwise compatibility weight | [patch](gen-007.patch) |
| 8 | reject | 0.612 | `s1` | give a callee pinned to a single shared instance a scheduling budget scaled by the number of call points it serves | [patch](gen-008.patch) |
| 9 | reject | 0.592 | `m1` | charge a chained multi-cycle external call only the controller start decode in MultiCond0, instead of the whole first-cycle residue of its execution time | [patch](gen-009.patch) |
| 10 | reject | 0.600 | `m2` | raise the affinity offset of the interconnect aware chordal coloring so a value that shares no driver with the one being bound repels instead of counting zero | [patch](gen-010.patch) |
| 11 | reject | 0.588 | `e2` | charge a callee pinned to one shared instance the multiplexer tree its distinct call points build at its input ports, taken out of the budget its body is scheduled against | [patch](gen-011.patch) |
| 12 | reject | 0.671 | `s1` | charge a bounded synthesized call the slack of the callee last control step instead of the minimum slack over all of its steps | [patch](gen-012.patch) |
| 13 | reject | 0.578 | `m1` | move the distinct driver objective out of the chordal colour choice into a colour preserving relocate and exchange pass | [patch](gen-013.patch) |
| 14 | reject | 0.647 | `m2` | leave a callee whose constraint pattern names no resource count unconstrained instead of granting it one instance | [patch](gen-014.patch) |
| 15 | reject | – | `e2` | charge a bounded call the operand multiplexer tree its distinct call points build at the shared instance, instead of the callee body chain | [patch](gen-015.patch) |
| 16 | reject | 0.591 | `s1` | break a list scheduling priority tie by register pressure, taking the ready operation that grows the live value set least | [patch](gen-016.patch) |
| 17 | reject | 0.578 | `m1` | decide the pin of a callee to one shared instance by comparing the body copies it saves against the interconnect cells it builds, instead of by a name list | [patch](gen-017.patch) |
| 18 | reject | 0.717 | `m2` | charge a floor on the link between two chained operations, which the asic device families alone leave unset | [patch](gen-018.patch) |
| 19 | reject | – | `e2` | charge the chaining test the multiplexer tree a shared constrained unit builds at its own input ports | [patch](gen-019.patch) |
| 20 | reject | 0.609 | `s1` | colour twice in the chordal register allocator, driver affinity against left edge, and keep the affinity colouring only when it costs no register | [patch](gen-020.patch) |
| 21 | reject | – | `e1` | charge a bounded call with a registered done port only its boundary structure, the operand multiplexer over its distinct call sites plus start decode and setup, instead of its callee residue | [patch](gen-021.patch) |
| 22 | reject | 0.598 | `m1` | charge the first control step of a multi-cycle call the mean per-state path of the callee, in both chaining gates at once | [patch](gen-022.patch) |
| 23 | reject | 0.598 | `m2` | price a phi relation below a shared functional unit instance in the register compatibility ladder | [patch](gen-023.patch) |
| 24 | reject | 0.599 | `e2` | charge a callee pinned to one shared instance for the distinct call points that converge on its capture ports, taken out of the budget its body is scheduled against | [patch](gen-024.patch) |
| 25 | reject | 0.598 | `s1` | order the ready functional unit types of each control step by the register pressure of the operation waiting on them, instead of by static unit properties alone | [patch](gen-025.patch) |
| 26 | reject | 0.598 | `e2` | credit the operand ports two values share in the interconnect aware chordal colouring, the read side of the register | [patch](gen-026.patch) |
| 27 | reject | 0.663 | `m1` | charge the caller, not the callee, for the call-point multiplexer tree its single-instance pins build in its own datapath | [patch](gen-027.patch) |
| 28 | reject | – | `m2` | credit the last control step of a call a fraction of the scheduling budget for its output path, instead of the whole budget | [patch](gen-028.patch) |
| 29 | reject | 0.563 | `e2` | move the two sided register interconnect objective out of the colour choice into the colour preserving relocate and exchange pass | [patch](gen-029.patch) |
| 30 | reject | 0.592 | `s1` | charge a callee pinned to one shared instance for the call-point multiplexer only at the ports where the pin actually multiplexes distinct values | [patch](gen-030.patch) |
| 31 | reject | 0.563 | `m1` | charge a bounded call the budget less the slack of its own tightest control step, floored just above half the budget so two calls can never share a step | [patch](gen-031.patch) |
| 32 | reject | 0.563 | `m2` | charge the chaining gates only the part of the output connection estimate that the clock period resource fraction has not already reserved | [patch](gen-032.patch) |
| 33 | reject | 0.582 | `e2` | charge the call-point multiplexer to the one pinned callee that limits the caller, instead of to every pinned callee alike | [patch](gen-033.patch) |
| 34 | reject | 0.563 | `s1` | give a leaf function back the part of the clock period the resource fraction reserves for interconnect it cannot build | [patch](gen-034.patch) |
| 35 | reject | 0.604 | `e1` | balance the chaining inside a basic block control steps after the list schedule has fixed how many there are | [patch](gen-035.patch) |
| 36 | reject | 0.604 | `m1` | refuse a module binding compatibility edge when the multiplexers the sharing builds cost at least the functional unit instance it saves | [patch](gen-036.patch) |
| 37 | reject | 0.633 | `m2` | calibrate the pre-synthesis delay model to the netlist by lowering the global time_multiplier from 1.0 to 0.75 | [patch](gen-037.patch) |
| 38 | reject | 0.572 | `e2` | take the scheduling repair pass off the modeled per step delay and onto the two sided interconnect count, with the relocation of a producer into its reader control step as the move | [patch](gen-038.patch) |
| 39 | accept | 0.552 | `s1` | repair the register binding against the two sided multiplexer input count, with each half of an exchange tested against the partner removed | [patch](gen-039.patch) |
| 40 | reject | 0.552 | `m1` | decide a pinned callee instance count from the peak call points any one basic block holds, instead of from the name that matched it | [patch](gen-040.patch) |
| 41 | reject | 0.554 | `m2` | cap the chaining balance ladder at a mild line, an eighth of a control step, instead of letting it reach a quarter of one | [patch](gen-041.patch) |
| 42 | reject | 0.552 | `e2` | widen the colour preserving register repair past pairwise moves to a three register rotation, each leg tested against the partner it displaces | [patch](gen-042.patch) |
| 43 | reject | 0.552 | `s1` | decide the shared callee wrapper by the call points it merges instead of by the number of callers it serves | [patch](gen-043.patch) |
| 44 | reject | 0.552 | `m1` | charge the module sharing gate the operand multiplexers a second user builds on a unit, instead of crediting it only the copy of the unit that sharing saves | [patch](gen-044.patch) |
| 45 | reject | 0.571 | `m2` | charge the k-th input on a register data input or an operand pin k rather than 1, so the register repair flattens the widest multiplexer instead of only shortening the total | [patch](gen-045.patch) |
| 46 | reject | 0.552 | `e2` | count only the call points in a block that can be busy beside one another, so a chained pair never asks for a second instance | [patch](gen-046.patch) |
| 47 | reject | 0.676 | `s1` | refuse to chain an operation behind a producer that runs on a shared instance, so the operand multiplexer and the state decode in front of that instance stop being free | [patch](gen-047.patch) |
| 48 | reject | 0.589 | `e1` | repair the list schedule inside its own control step count against the two sided interconnect count, with exchange tested against the partner removed from the step it enters and every move paid for against the irreducible register boundary | [patch](gen-048.patch) |
| 49 | reject | 0.581 | `m1` | give each caller its proportional share of a callee design-wide instance count, capped by the call points that caller holds, instead of handing every caller the whole count | [patch](gen-049.patch) |
| 50 | reject | 0.581 | `m2` | charge a functional unit normalized area the multiplexers both of its operand ports carry, instead of one, before the module binder decides the unit is too cheap to share | [patch](gen-050.patch) |
| 51 | reject | 0.581 | `e2` | close the scheduling repair floors transitively, so a relocated producer is held against the step its reader is being moved to rather than the one it is leaving | [patch](gen-051.patch) |
| 52 | reject | 0.579 | `s1` | order the sources of each operand multiplexer tree by how late their data settles, so the latest source crosses the fewest 2:1 cells | [patch](gen-052.patch) |
| 53 | reject | 0.546 | `m1` | give a pinned single cycle unit one instance per operation, so that the cap on a replicable unit stops being what forces its operand multiplexers | [patch](gen-053.patch) |
| 54 | reject | 0.560 | `m2` | raise the chaining ladder floor from a quarter of the control step to seven eighths, so stage two shaves the top of a step instead of re-cutting the body of the block | [patch](gen-054.patch) |
| 55 | reject | 0.554 | `e2` | colour the conflict graph against the two sided multiplexer count under a register budget taken from the peak liveness, instead of by the left edge rule | [patch](gen-055.patch) |
| 56 | reject | 0.546 | `s1` | untie the placement of a callee from the pin on it, so a callee reached by two call points of one caller can take a module of its own | [patch](gen-056.patch) |
| 57 | reject | 0.576 | `e2` | replace the parent global chaining line with the reference gated exchange, two operations of one functional unit type trading control steps, taken only when a register disappears and no chain grows | [patch](gen-057.patch) |
| 58 | reject | 0.546 | `m1` | let the register repair cross a plateau, stepping sideways on an equal cost move and keeping the best binding the walk ever reaches | [patch](gen-058.patch) |
| 59 | reject | 0.546 | `m2` | stop a wildcard pin from writing a constraint entry for a callee with one call point, where a cap of one forbids nothing and only the presence of the entry still votes | [patch](gen-059.patch) |
| 60 | reject | 0.546 | `e2` | release the cap on a pinned single cycle unit instead of raising it, because the module binder reads that cap as a flag and any finite value sets it | [patch](gen-060.patch) |
| 61 | reject | 0.546 | `s1` | count the register binding objective in bits of multiplexer and of register rather than in multiplexer inputs | [patch](gen-061.patch) |
| 62 | reject | 0.660 | `m1` | do not write an instance cap that cannot bind, so a callee no basic block can make concurrent reaches the binder unconstrained | [patch](gen-062.patch) |
| 63 | reject | 0.546 | `m2` | key an allocated functional unit on the library width its operands resize to, instead of on their exact precision, so that one module stops being two allocated units | [patch](gen-063.patch) |
| 64 | reject | 0.546 | `e2` | bound the number of instances a control step is allowed to start, so that two operations of one unit type take turns and share a module instead of each getting a copy | [patch](gen-064.patch) |
| 65 | reject | 0.546 | `s1` | release an instance cap only when the whole program holds one call point, because the clique covering counts operations and not concurrency | [patch](gen-065.patch) |
| 66 | reject | 0.594 | `e1` | charge the module binder sharing gate against the operand multiplexer a unit will really carry, ceil(users per instance) inputs wide, instead of against one two input multiplexer | [patch](gen-066.patch) |
| 67 | reject | 0.572 | `e2` | cap the number of values a control step is allowed to leave in flight, so that the fill stops setting the register floor the binder then cannot go under | [patch](gen-067.patch) |
| 68 | reject | 0.563 | `m1` | break the ties the multiplexer input count cannot break by keeping the slowest producers off the registers that carry a multiplexer | [patch](gen-068.patch) |
| 69 | reject | – | `m2` | charge a caller a measured fraction of the modelled worst control step of a called module, instead of the whole of it | [patch](gen-069.patch) |
| 70 | reject | 0.554 | `e2` | search the loop initiation interval from the structural bound instead of from the estimated minII, so that an II the delay model forbids is still put to the modulo scheduler | [patch](gen-070.patch) |
| 71 | reject | 0.554 | `s1` | count the budgeted colour choice in bits of multiplexer and of register rather than in multiplexer inputs | [patch](gen-071.patch) |
| 72 | reject | 0.624 | `e2` | write the one-instance pin only when a control step could ever ask for two, instead of for every name the constraint pattern matches | [patch](gen-072.patch) |
| 73 | reject | 0.567 | `m1` | stop the greedy fill from starting an operation earlier than its consumer needs, so that fewer values have to survive a control step boundary | [patch](gen-073.patch) |
| 74 | reject | 0.546 | `m2` | raise the module binder sharing break even from two multiplexers to four and a half, so a mid sized unit merges only when the merge draws no new multiplexer | [patch](gen-074.patch) |
| 75 | reject | 0.660 | `e2` | stop a constraint pattern that names no count from pinning a callee to one instance, so the binder decides sharing for a callee with more than one call point | [patch](gen-075.patch) |
| 76 | reject | 0.546 | `s1` | give its own allocated unit to every operation on a unit that costs less than one multiplexer of its own width, because unit identity is the one thing this step says that the module binder cannot decline | [patch](gen-076.patch) |
| 77 | reject | 0.585 | `e2` | spend the register repair equal cost ties on the register write path as a min-max, so the binding stops being decided by a sum that cannot see a clock | [patch](gen-077.patch) |
| 78 | reject | 0.546 | `m1` | price the placement of a callee before taking it, so that a module of its own is bought only where it removes a copy, against a handshake on every call point | [patch](gen-078.patch) |
| 79 | reject | 0.546 | `m2` | charge a module merge three times the raw multiplexer area, so that a merge must clear a margin for the select net it also costs | [patch](gen-079.patch) |
| 80 | reject | 0.546 | `e2` | schedule the producer of a loop-carried value first when a modulo schedule has been refused, because its mobility inside the block is the initiation interval and not free slack | [patch](gen-080.patch) |
| 81 | reject | 0.546 | `s1` | write a function resource cap only where a cap can bind, testing the number of call sites that reach the callee instead of the name pattern that pins every reachable function to one instance | [patch](gen-081.patch) |
| 82 | reject | 0.594 | `e1` | charge a bounded call the boundary structure it really holds, raised to the half budget floor that keeps two synthesized calls out of one control step | [patch](gen-082.patch) |
| 83 | reject | 0.661 | `e2` | give a leaf function whose whole body is one cycle a second control step, so that the one chain in this design a scheduler can still cut is cut | [patch](gen-083.patch) |
| 84 | reject | 0.576 | `e2` | order the functional unit leaves of each multiplexer tree by the producing unit library delay, so the slowest producer crosses the fewest multiplexer levels | [patch](gen-084.patch) |
| 85 | reject | 0.546 | `m1` | price a synthesized function by the units the module binder placed inside it, instead of by the constant 2000 the step wrote for a side effect | [patch](gen-085.patch) |
| 86 | reject | 0.558 | `m2` | raise the chaining ladder floor from a quarter of the control step to the whole of it, so the second scheduling stage keeps the cut placement the greedy fill gave it | [patch](gen-086.patch) |
| 87 | reject | 0.546 | `e2` | charge a shared instance the select it draws, and stop a finite cap from replacing the clique cost filter, so a merge is priced by how many operations take turns on it | [patch](gen-087.patch) |
| 88 | reject | 0.660 | `s1` | stop writing a function resource cap that the bare catch-all pattern asked for, because the pattern names nothing about the design and the cap is read downstream as a flag rather than a count | [patch](gen-088.patch) |
| 89 | reject | 0.554 | `m1` | walk the instance bound one unit type at a time, committing each type tightest bound that holds the control step count, and report the peak demand per unit type whatever the outcome | [patch](gen-089.patch) |
| 90 | reject | 0.546 | `m2` | weigh the module binder arc cost with the multiplexer inputs a placement adds, the one number the bipartite solver reads out of this binding step | [patch](gen-090.patch) |
| 91 | reject | – | `e2` | write a resource constraint for an operation a callee uses more than once, so its constant specialized copies collapse into one generic unit the binder can share | [patch](gen-091.patch) |
| 92 | reject | 0.589 | `s1` | stop chaining behind a single cycle call to a synthesized module, so the one block of logic this scope prices second hand keeps its control step to itself | [patch](gen-092.patch) |
| 93 | reject | 0.562 | `e2` | rank the functional unit leaves of each multiplexer tree by the arrival time the schedule gives the operation behind them, so the latest producer crosses the fewest multiplexer levels | [patch](gen-093.patch) |
| 94 | reject | 0.660 | `m1` | decide the implicit one-instance cap in bits of callee interface, releasing it on a callee too wide for a second instance to be in question | [patch](gen-094.patch) |
| 95 | reject | 0.546 | `m2` | raise the replication cycle bound of the pinned unit rule from one cycle to two, so that it reaches the one unit on this design whose instance is held across a control step boundary | [patch](gen-095.patch) |
| 96 | reject | 0.546 | `e2` | make the chaining balance gate pay for a tighter line in the boundaries values are carried across, not in the control step count | [patch](gen-096.patch) |
| 97 | reject | – | `s1` | write the merge switch for every library unit the device prices at or above a body, not only for a called function | [patch](gen-097.patch) |
| 98 | reject | 0.546 | `e2` | admit no more memory channels than the variable has operations able to drive them, so that ports no schedule can reach stop being built | [patch](gen-098.patch) |
| 99 | reject | 0.546 | `m1` | gate the chaining balance on the control step total of the whole function, not of the one block it is scheduling | [patch](gen-099.patch) |
| 100 | reject | 0.546 | `m2` | price the bipartite module binder assignment arcs on the clique they would join, instead of on the single operation the query built by mistake | [patch](gen-100.patch) |
