# Code diff trace of `fdtd-2d`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 1.9,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": true,
  "hls_div": "NR",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 400,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_WEIGHTED_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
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
| 1 | reject | 0.805 | `i1` | pin a called function to one instance only where a single basic block reuses it | [patch](gen-001.patch) |
| 2 | accept | 0.669 | `i1` | credit a multiplexer with the width-dependent part of its characterized area | [patch](gen-002.patch) |
| 3 | reject | 0.683 | `i1` | make the ALAP bound the real longest path to the end of the region, so list scheduling takes the critical path first | [patch](gen-003.patch) |
| 4 | reject | 0.712 | `i1` | chordal register colouring spends its freedom on affinity, taking the free register whose occupants share a producing unit instead of the lowest-numbered one | [patch](gen-004.patch) |
| 5 | reject | 0.698 | `m1` | charge one multiplexer cell of delay at every width instead of the width own characterized sample | [patch](gen-005.patch) |
| 6 | reject | 0.669 | `m2` | serve the slowest and largest functional-unit types first when the list scheduler fills a control step | [patch](gen-006.patch) |
| 7 | reject | 0.662 | `e2` | chordal register colouring holds its register count and improves affinity by relocating and swapping values between the registers the colouring already opened | [patch](gen-007.patch) |
| 8 | reject | – | `s1` | open a second instance of a callee that one caller reaches from many call points, by pinning its call points alternately to two functional-unit instances | [patch](gen-008.patch) |
| 9 | accept | 0.632 | `m1` | hold the starts of one unconstrained functional unit type per control step, and walk that cap down while the block still fits in the control steps the stock schedule used | [patch](gen-009.patch) |
| 10 | reject | 0.662 | `m2` | raise the minimum compatibility weight that counts in the chordal register affinity search from 2 to 5, so only same-producing-instance pairs drive a move | [patch](gen-010.patch) |
| 11 | reject | 0.662 | `e2` | a callee is routed through the shared-function proxy path only when the copies it removes outweigh the multiplexed interconnect and the registered-input cycle the path adds | [patch](gen-011.patch) |
| 12 | reject | 0.714 | `s1` | charge module binding the multiplexer tree that sharing a unit type really builds, taken as its operations over the instances the schedule forces open, instead of one 2-to-1 level | [patch](gen-012.patch) |
| 13 | reject | 0.663 | `m1` | the affinity local search in chordal register colouring now charges every move the control decode it builds, as a convex penalty on the number of states in which each register is written | [patch](gen-013.patch) |
| 14 | reject | 0.695 | `m2` | the single-user skip in dominator function allocation now applies only to a callee with one call point, so a callee its one caller calls many times is declared a shared function of its scope | [patch](gen-014.patch) |
| 15 | reject | 0.644 | `e2` | measure the characterization harness at the width wanted, so the multiplexer credit and the resource area are both real hardware | [patch](gen-015.patch) |
| 16 | reject | 0.639 | `s1` | cap the values a basic block holds across a control step, walking the list scheduler register pressure down while the block still fits in the control steps the stock schedule used | [patch](gen-016.patch) |
| 17 | accept | 0.606 | `m1` | tell the callers of a callee that many call points share one instance of it, without also telling the FSM builder to register that callee parameters | [patch](gen-017.patch) |
| 18 | reject | 0.595 | `m2` | weigh the corrected multiplexer area credit down to a third of the width-dependent part it kept | [patch](gen-018.patch) |
| 19 | reject | 0.595 | `e2` | read the values born in a control step out of that step where a ready operation can, so they are chained instead of registered | [patch](gen-019.patch) |
| 20 | reject | 0.595 | `s1` | the affinity local search in chordal register colouring now treats the write load of a register as a veto on every move and never as a reward | [patch](gen-020.patch) |
| 21 | reject | – | `e1` | bind every unconstrained functional unit type to the instances its region could use, so the price based filters of module binding stop deleting compatibility edges | [patch](gen-021.patch) |
| 22 | reject | 0.603 | `e2` | the list scheduler register pressure descent now pays the convex write-state charge of the registers its schedule forces, and keeps a cap only while that charge does not rise | [patch](gen-022.patch) |
| 23 | reject | 0.675 | `m1` | the affinity local search in chordal register colouring now counts the data inputs each register multiplexer really has, by the functional unit instance that writes each value, and charges their concentration convexly | [patch](gen-023.patch) |
| 24 | reject | 0.603 | `m2` | the dominator function allocation shares a called function only from three distinct callers up, replicating it per caller below that, instead of skipping sharing only at one caller | [patch](gen-024.patch) |
| 25 | reject | 0.603 | `e2` | the list scheduler register model is measured in real hardware -- the pressure cap is metered in bits and the write-state charge is width-weighted over the values that really cross a state boundary | [patch](gen-025.patch) |
| 26 | reject | 0.599 | `s1` | the affinity local search in chordal register colouring is now driven by the read side of the register file -- the number of distinct registers each functional unit input port has to select between, weighted by the port width | [patch](gen-026.patch) |
| 27 | reject | – | `e2` | give each function a resource constraint on the operation names whose characterized width-dependent area exceeds a multiplexer own, capped at the operation count of its busiest basic block | [patch](gen-027.patch) |
| 28 | reject | 0.599 | `m1` | charge a chained connection the driver tree the fanout of its producer needs | [patch](gen-028.patch) |
| 29 | reject | 0.599 | `m2` | the read side register model now charges the kth input of a functional unit input port k times the port width, instead of charging every input of every port alike | [patch](gen-029.patch) |
| 30 | reject | 0.599 | `e2` | an operation name is given an instance count only when the unit the reuse removes is dearer per bit than the multiplexers the reuse adds, both measured on their own cells | [patch](gen-030.patch) |
| 31 | reject | 0.623 | `s1` | a functional unit is credited the width-dependent part of its characterized area in the ratio the small-resource sharing rule weighs against the multiplexer credit | [patch](gen-031.patch) |
| 32 | reject | 1.61 | `e1` | the list scheduler buys functional unit sharing with slack -- an operation off the critical path is held one control step instead of opening a second concurrent start of an unconstrained unit type | [patch](gen-032.patch) |
| 33 | reject | 0.717 | `e2` | function allocation now also decides how many copies of each expensive arithmetic unit a function may build, by capping multiply, divide and remainder operations at half the concurrency their own dataflow offers | [patch](gen-033.patch) |
| 34 | reject | 0.604 | `m1` | charge every functional unit instance the control decode it forces, on top of the harness-corrected datapath area | [patch](gen-034.patch) |
| 35 | reject | 0.605 | `m2` | spend the unit reuse cap only on basic blocks wide enough for the trade, at least eight operations started per control step of their stock schedule | [patch](gen-035.patch) |
| 36 | reject | – | `e2` | the chordal register colouring local search is driven by both sides of the register interconnect -- the width-weighted inputs each functional unit port multiplexer selects between, and a convex charge on the fan-out each register output net drives | [patch](gen-036.patch) |
| 37 | reject | 0.605 | `s1` | charge the whole control step budget for an input multiplexer in front of a unit that is not worth the multiplexers a merge builds | [patch](gen-037.patch) |
| 38 | reject | 1.93 | `e2` | level the list scheduler per-type concurrency to the average a schedule spread over the basic block dependence-critical depth would need | [patch](gen-038.patch) |
| 39 | reject | 0.702 | `m1` | the affinity choice in chordal register colouring now runs behind a saturation look-ahead, so it never takes the last free register away from a value it conflicts with and the register count stays at the stock colouring's | [patch](gen-039.patch) |
| 40 | reject | 0.702 | `m2` | the dominator function allocation also shares a called function whose only caller is the scope it is allocated in, its minimum-caller threshold tuned from two to one | [patch](gen-040.patch) |
| 41 | reject | 0.702 | `e2` | the list scheduler holds a start out of a control step when a peer of the same unit type already started there shares most of its operand bits, so the pair binding would merge cheapest is the pair made non-concurrent | [patch](gen-041.patch) |
| 42 | reject | 0.803 | `s1` | the chordal register choice is scored by three terms of hardware -- the port multiplexer inputs the packing saves, the register output fan-out charged convexly, and the flip-flops the packing forces -- in place of the write-side compatibility weight, which becomes its tie-break | [patch](gen-042.patch) |
| 43 | reject | – | `m1` | an instance budget in function allocation -- a callee held by one calling function is pinned to a single shared instance only when it has a single call site | [patch](gen-043.patch) |
| 44 | reject | – | `m2` | weigh the width-dependent multiplexer area credit down to 0.75, so the port count the sharing area test stops at is the one the device cells ask for | [patch](gen-044.patch) |
| 45 | reject | 0.760 | `e2` | chordal register colouring is driven by both sides of one incidence table -- the read-side multiplexer inputs each functional unit port selects between, and a convex charge on the number of distinct ports each register output drives | [patch](gen-045.patch) |
| 46 | reject | – | `s1` | charge the shared-instance pin the multiplexer tree it forces, with the depth model buildFSM already uses, and refuse the pin past one level | [patch](gen-046.patch) |
| 47 | reject | – | `e1` | credit a multiplexer one bit slice of delay plus the select net fanout the width really forces, not the characterization harness width slope | [patch](gen-047.patch) |
| 48 | reject | – | `e2` | the unit reuse descent in list scheduling keeps a cap only while the block also holds the minimum slack the scheduler credits it with | [patch](gen-048.patch) |
| 49 | reject | 0.719 | `m1` | tell a reused callee's one caller how many copies of it the call points could ever keep busy, read off the basic blocks they sit in | [patch](gen-049.patch) |
| 50 | reject | 0.719 | `m2` | the multiplexer area correction is raised to 1.25 narrowest cells, the one parameter gen-02 introduced in this component | [patch](gen-050.patch) |
| 51 | reject | 0.777 | `e2` | the list scheduler unit reuse cap is now priced on both sides -- a cap is kept only while the functional unit instances it saves are worth more than the operand port multiplexing it forces, counted the way the interconnection binding counts it | [patch](gen-051.patch) |
| 52 | reject | 0.603 | `s1` | the write load in the chordal register colouring local search becomes a veto and never a reward -- affinity gain is the whole move score again, and no move may leave a register written in more states than the colouring already wrote one | [patch](gen-052.patch) |
| 53 | reject | – | `e2` | a functional unit stops being split by the value of its constant operand wherever this device characterizes one fully variable unit as cheaper than the two constant specialized ones it replaces | [patch](gen-053.patch) |
| 54 | reject | 0.619 | `m1` | the list scheduler now bounds the combinational depth of a control step, measured in chained operations, walking the ceiling down from the stock schedule's own deepest chain while the block still fits in the control steps the stock schedule used | [patch](gen-054.patch) |
| 55 | reject | 0.603 | `m2` | the floor of the affinity objective in chordal register colouring rises from 1 to 4, so only a pair above 4 -- the same functional unit instance, or the phi that reads the value -- scores, and only by its excess over the floor | [patch](gen-055.patch) |
| 56 | reject | 0.603 | `e2` | the dominator allocation no longer refuses to share a function just because it has one caller -- it counts both sides of the concentration in bits and shares when the datapath the removed copies save exceeds the port bits the single instance concentrates on its read side and its fan-out | [patch](gen-056.patch) |
| 57 | reject | 0.684 | `s1` | the unit reuse descent in the list scheduler now spends the block control step slack on the unconstrained unit type whose single instance carries the most area, instead of on the type that happens to be the most replicated | [patch](gen-057.patch) |
| 58 | reject | 0.725 | `e2` | build each port input multiplexer tree by the arrival time of its sources, so the latest-arriving source crosses the fewest multiplexer levels | [patch](gen-058.patch) |
| 59 | reject | 0.604 | `m1` | function allocation decides the single-caller case too, holding a callee as one shared instance when its body outweighs the operand selection the sharing forces | [patch](gen-059.patch) |
| 60 | reject | 0.616 | `m2` | credit the operand multiplexer that sharing builds with the depth of the tree it really is, two levels and not one 2-to-1 cell | [patch](gen-060.patch) |
| 61 | reject | 0.599 | `e2` | the chordal register colouring local search is driven by the read side of the register file, with the register output fan-out as a ceiling that buys no move and forbids some | [patch](gen-061.patch) |
| 62 | reject | 0.604 | `s1` | function allocation bounds the copies of a single-caller callee at the most its caller can keep busy at once, instead of choosing only between one shared instance and unbounded replication | [patch](gen-062.patch) |
| 63 | reject | 0.714 | `e1` | the module binding sharing rule charges a unit the multiplexers its own operand positions really need, instead of the two of a binary unit it charges every unit | [patch](gen-063.patch) |
| 64 | reject | 0.603 | `e2` | the unit reuse cap in list scheduling is charged the input multiplexer it forces on the instances it makes operations share, with bambu own sharing formula and the cap as the instance count | [patch](gen-064.patch) |
| 65 | reject | 0.605 | `m1` | share a callee that has several call points inside its only caller, the case the dominator allocation drops | [patch](gen-065.patch) |
| 66 | reject | 0.606 | `m2` | charge the resource side only 85 percent of the characterization harness, so the bit-wise units are not clamped to the floor | [patch](gen-066.patch) |
| 67 | reject | 0.643 | `e2` | the unit reuse cap descent carries the read side of the schedule as a ceiling -- no cap may leave a unit type selecting between more distinct sources per instance than the stock schedule already forced somewhere | [patch](gen-067.patch) |
| 68 | reject | 0.602 | `s1` | the module binding merge veto charges a member of a candidate clique only what it waits for in its own control step -- the controller decoding the multiplexer select -- and no longer the latest start of members that never run beside it | [patch](gen-068.patch) |
| 69 | reject | – | `e2` | every wide single-cycle library unit type is given an explicit instance budget instead of being declared unbounded, so module binding stops deleting its compatibility edges | [patch](gen-069.patch) |
| 70 | reject | 0.603 | `m1` | the register price gating the list scheduler pressure descent now pays for the flip-flops of a register as well as its write decode | [patch](gen-070.patch) |
| 71 | reject | 0.603 | `m2` | the affinity local search in chordal register colouring pays only the compatibility weights that delete a multiplexer leg, and a move must gain at least one such deletion | [patch](gen-071.patch) |
| 72 | reject | 0.603 | `e2` | a callee with one caller is shared as one instance when the width-weighted selection its call points force is cheaper in bits than the one copy of its body the sharing saves, under a fan-out ceiling read off the caller | [patch](gen-072.patch) |
| 73 | reject | 0.596 | `s1` | the unit reuse cap becomes a property of the whole function -- the caps a basic block ends with are carried to the next block, which relaxes only the ones it cannot meet inside its own stock control step count | [patch](gen-073.patch) |
| 74 | reject | 0.713 | `e2` | module binding chooses the operand port orientation of the commutative operations that share an instance, so that a shared operand port selects between as few sources as it can | [patch](gen-074.patch) |
| 75 | reject | 0.603 | `e2` | the one decision this pass owns on a single-caller kernel becomes a cap on how many instances of the callee the flow may build, set from the read side of the interconnect and floored by the call points one basic block holds | [patch](gen-075.patch) |
| 76 | reject | 0.654 | `e2` | credit a multiplexer with the width-dependent part of its characterized delay, measured on the narrowest cell of the family, the same probe the area credit of this component already uses | [patch](gen-076.patch) |
| 77 | reject | 0.603 | `e2` | the chordal register colouring local search may now remove a register, evacuating the least-occupied one whenever every occupant has a conflict-free home among the registers already open | [patch](gen-077.patch) |
| 78 | reject | 0.599 | `m1` | the single-caller callee this pass refuses to share stops being left unconstrained and is bounded by the call points one basic block holds, written only into the caller's own constraints and never into the global map | [patch](gen-078.patch) |
| 79 | reject | 0.603 | `m2` | the controller decode floor in the module allocation delay model is charged at a third of its old size, so the module binding slack guard stops deleting compatibility edges for a decode that is not on the critical path | [patch](gen-079.patch) |
| 80 | reject | 0.720 | `e2` | the list scheduler reuse cap is now priced in the read side of the units it shares -- a cap is kept only when the instances it closes are worth more than the port multiplexer inputs the sharing puts in their place | [patch](gen-080.patch) |
| 81 | reject | 0.599 | `s1` | the single-caller callee is bounded not by the call points one basic block holds but by how many of them the dependences inside that block leave able to run at once | [patch](gen-081.patch) |
| 82 | reject | – | `e1` | the connection delay model charges a value net the buffer stages its destinations really force, where the one fan-out term it had fired on sign extensions alone | [patch](gen-082.patch) |
| 83 | reject | 0.623 | `m1` | the register pressure descent is unconditional again and its cap is metered in bits, the width of the values the block holds across a control step, instead of in their number | [patch](gen-083.patch) |
| 84 | reject | 0.623 | `m2` | the read-side multiplexer descent in chordal register colouring takes a move only when it saves at least one multiplexer input at the widest port the moved value feeds | [patch](gen-084.patch) |
| 85 | reject | 0.715 | `e2` | a functional unit is worth the multiplexer that would share it when it exceeds it in area or in depth, the larger of the two harness-free ratios at the same width | [patch](gen-085.patch) |
| 86 | reject | 0.623 | `s1` | the register pressure descent keeps one cap per width class, walking the most populated width down on its own instead of bounding all the held values with one budget | [patch](gen-086.patch) |
| 87 | reject | 0.717 | `e2` | the chordal register colouring vacates the registers the greedy colouring did not need, relocating every occupant of the emptiest register into another register it fits in, before the affinity search runs | [patch](gen-087.patch) |
| 88 | reject | 0.603 | `e2` | the instances of a single-caller callee are capped at the call points one basic block of the caller holds, because every instance above that number forces its control decode and buys no control step | [patch](gen-088.patch) |
| 89 | reject | 0.603 | `e2` | the list scheduler register pressure descent is no longer gated at all -- the control step invariant alone admits a cap, and among the schedules it admits the descent ends on the one that leaves the read side of the register file cheapest | [patch](gen-089.patch) |
| 90 | reject | 0.613 | `m1` | the chordal register colouring local search prices the multiplexers in front of the functional unit input ports in levels of delay and not cells of area, and minimises the peak of that depth and not its sum | [patch](gen-090.patch) |
| 91 | reject | 0.603 | `m2` | the escape that leaves a function unshared when its only user is the function hosting it is parametrised by the call point count, and a single caller that calls it twice or more now gets one shared instance | [patch](gen-091.patch) |
| 92 | reject | 0.603 | `e2` | the small-resource sharing filter prices the multiplexer on the read side of the functional unit input port -- one input per port that really has more than one distinct source, at the width of the values that cross it -- with the nominal credit as its ceiling | [patch](gen-092.patch) |
| 93 | reject | 0.603 | `s1` | the read-side driver of the chordal register colouring local search is bounded on both sides of the register, the output fan-out it builds and the input sources it collects, neither allowed above what the stock colouring already paid | [patch](gen-093.patch) |
| 94 | reject | 0.713 | `e2` | a callee its own allocation scope is the only caller of becomes a shared wrapped-proxy module anyway, once that caller has spread its call points over more than one basic block | [patch](gen-094.patch) |
| 95 | reject | 0.603 | `e2` | credit every functional unit instance the one selection its own result forces on the storage side, bounded by its datapath area, so both sides of a shared unit are priced alike | [patch](gen-095.patch) |
| 96 | reject | 0.706 | `e2` | the unit reuse descent in list scheduling ends on the cap vector that leaves the largest minimum scheduler slack, the stock schedule included, so a cap is kept only when it shortens the critical path of the block | [patch](gen-096.patch) |
| 97 | reject | 0.595 | `e2` | the instance cap of a single-caller callee is read off the dependence order of its call points instead of their count, because a chain of dependent call points needs one instance however long it is | [patch](gen-097.patch) |
| 98 | reject | 0.631 | `e2` | the small-resource rule now measures the read side of each functional unit type on its own operand ports -- the narrowest port more than one distinct value reaches -- instead of standing one 2-to-1 multiplexer at the unit nominal precision in for it | [patch](gen-098.patch) |
| 99 | reject | 0.786 | `e1` | the list scheduler caps how many starts of one functional unit type may read the same value in one control step, which is the register output fan-out the schedule forces on that value, and pays for every hold out of a mobility ledger charged to the whole dependence cone | [patch](gen-099.patch) |
| 100 | reject | 0.615 | `e2` | the register binding affinity local search is unblocked by a one-step eviction chain, spent only on the producer piles wide enough for the collapse to thin a multiplexer | [patch](gen-100.patch) |
