# Code diff trace of `ludcmp`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 2.0,
  "constdiv_lowering_mode": "llvm_magic",
  "constmul_enable": false,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "binary",
  "function_proxy": false,
  "hls_div": "NR",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_WEIGHTED_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "no",
  "rom_duplication": false,
  "scheduler": "list0",
  "shared_input_registers": true,
  "timing_model": "SIMPLE"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | accept | 0.654 | `i1` | function_allocation: size the catch-all instance budget from direct call points, capped at 2 | [patch](gen-001.patch) |
| 2 | reject | 0.646 | `i1` | charge a bounded callee the registered hand-over, not the whole clock budget, so a call no longer fills its last control step | [patch](gen-002.patch) |
| 3 | reject | 0.738 | `i1` | list scheduling visits the functional-unit type whose most urgent ready operation has the highest priority, with the static unit order only as the tie-break | [patch](gen-003.patch) |
| 4 | reject | 0.733 | `i1` | binding: chordal register coloring takes the free color whose members are structurally closest, not the first free one | [patch](gen-004.patch) |
| 5 | reject | 0.738 | `m1` | floor the bounded callee hand-over charge at the callee own measured worst control step instead of a flat half budget | [patch](gen-005.patch) |
| 6 | reject | 0.599 | `m2` | raise the references-per-channel threshold that refuses chaining of a load from a shared one-cycle memory, from 1 to 8 | [patch](gen-006.patch) |
| 7 | accept | 0.582 | `e2` | binding: a chordal register color is charged by the distinct write sources it carries, so a value joins the register that already holds its own source | [patch](gen-007.patch) |
| 8 | accept | 0.569 | `s1` | share a callee only when not sharing it would really cost several instances, so a cheap callee is not put behind one module its callers have to queue for | [patch](gen-008.patch) |
| 9 | reject | 0.910 | `m1` | keep an operation that still has scheduling mobility out of the tail of a control step, so the deepest chains lose a level while the critical chain keeps stock chaining | [patch](gen-009.patch) |
| 10 | reject | 0.572 | `m2` | binding: charge a register that does not already carry the value write source above every reachable source count, so a matching register always wins and the multiplexer width only breaks ties | [patch](gen-010.patch) |
| 11 | reject | 0.572 | `e2` | function allocation charges each wildcard-defaulted callee by the call multiplexer it carries and splits only the widest one, and only when the second copy is cheap | [patch](gen-011.patch) |
| 12 | reject | 0.572 | `s1` | charge a chained hop the datapath crossing it really makes, one multiplexer of the data width, in a datapath that holds complex operations | [patch](gen-012.patch) |
| 13 | reject | 0.572 | `m1` | binding: a chordal register color is also charged the free joins it destroys, so a value avoids the color an uncolored conflicting value still needs | [patch](gen-013.patch) |
| 14 | reject | 0.550 | `m2` | a callee earns a shared allocation in its dominator from one using function, not two, so a single-caller callee is allocated once instead of left unconstrained | [patch](gen-014.patch) |
| 15 | reject | 0.537 | `e2` | charge a hop into a shared multi-cycle unit the input selection multiplexer that unit really has, instead of the device zero connection offset | [patch](gen-015.patch) |
| 16 | reject | 1.12 | `s1` | cap how many operations with logic may be chained in series inside one control step, so the depth of a chain is bounded by a count instead of by the clock budget | [patch](gen-016.patch) |
| 17 | reject | 0.682 | `m1` | the blanket function constraints pin is applied only to a callee at least as large as the root function, so a small callee is left for module binding to size | [patch](gen-017.patch) |
| 18 | reject | 0.573 | `m2` | normalize a unit area by the two multiplexers that sharing it really installs, one per input port, instead of one, so a unit worth less than its sharing cost loses its compatibility edges | [patch](gen-018.patch) |
| 19 | reject | 0.556 | `e2` | a loop body pipelined at II gets only the instances the II can use of an unconstrained unit that costs more than the multiplexers sharing it installs, ceil(operations/II), instead of as many as the dependences allow | [patch](gen-019.patch) |
| 20 | reject | 0.556 | `s1` | binding: a chordal register color is also charged the reader ports it does not already drive, so a value joins the register its consumers already read | [patch](gen-020.patch) |
| 21 | reject | 0.676 | `e1` | credit a unit the instances its contention really saves, two when more than a lone pair of operations is mapped on it, so a marginal unit keeps the compatibility edges the sharing break-even takes away | [patch](gen-021.patch) |
| 22 | reject | 0.666 | `m1` | a value that comes out of a shared constrained unit is registered before it is used, instead of being chained into its consumer inside one control step | [patch](gen-022.patch) |
| 23 | reject | 0.537 | `m2` | binding: a sharing pair must hold two levels of input selection in its slack, not one, before module binding admits its compatibility edge | [patch](gen-023.patch) |
| 24 | reject | 0.528 | `e2` | a callee called at most once per basic block keeps one shared instance, and only a callee whose call points collide inside one basic block earns a second, so the wildcard constraint spends the budget the call graph asks for instead of the same number for everyone | [patch](gen-024.patch) |
| 25 | reject | 0.528 | `s1` | the contended slot of a control step goes to an operation that can still consume a value produced in that step, instead of to the first name in the mobility order | [patch](gen-025.patch) |
| 26 | reject | 0.528 | `e2` | binding: the member a clique sheds when module binding refuses it on area is the one whose removal saves the most multiplexer inputs, not the one with the least slack | [patch](gen-026.patch) |
| 27 | reject | 0.528 | `m1` | the instance cap a wildcard function constraint grants is the largest number of call points to that callee in one basic block, not a flat one | [patch](gen-027.patch) |
| 28 | reject | 0.528 | `m2` | a bounded call is charged a third of the step budget instead of half, so that a pair of chained calls fits one control step and a triple still does not | [patch](gen-028.patch) |
| 29 | reject | 0.528 | `e2` | binding: a commutative operation chooses which operand takes port 0, so it enters a shared unit through a port that already carries that source | [patch](gen-029.patch) |
| 30 | reject | 0.761 | `s1` | a wildcard function constraint caps a callee at one instance only where one call point makes the cap vacuous, so a callee called from several places has its sharing decided by module binding instead of by fiat | [patch](gen-030.patch) |
| 31 | reject | 0.572 | `e2` | charge a single-cycle unit the logic alone, its characterized time less the one register hand-over the control step already pays, so a chain of operations stops paying a flip-flop pair per operation | [patch](gen-031.patch) |
| 32 | reject | 0.666 | `e1` | a plain operation may cross one memory level inside a control step while memory chaining is off, paying the controller hand-over once | [patch](gen-032.patch) |
| 33 | reject | 0.837 | `m1` | every standard datapath unit is given an instance count of its own, which is what puts a unit on the unfiltered side of module binding, so the datapath is shared by compatibility instead of by the slack of its tightest control step | [patch](gen-033.patch) |
| 34 | reject | 0.535 | `m2` | give the register hand-over back only to a unit that carries at least twice the hand-over in logic, so wire-like glue keeps a charge and stops chaining without limit in front of a call | [patch](gen-034.patch) |
| 35 | reject | 0.775 | `e2` | the operand of a call whose callee does not register its inputs is latched, so its producer is kept out of the call control step and the chain stops at the call boundary | [patch](gen-035.patch) |
| 36 | reject | 0.572 | `s1` | binding: a chordal register color is charged the multiplexer input the join really adds, so a register that already carries the value write source is always preferred over a smaller one | [patch](gen-036.patch) |
| 37 | reject | 0.658 | `m1` | charge a bounded call the room its own callee schedule left, whenever that callee does not register its ports, so the caller cannot chain in front of a call that latches nothing | [patch](gen-037.patch) |
| 38 | reject | 0.535 | `m2` | the initiation interval floor of a pipelinable block spreads a bounded multi-cycle operation over the copies its binder may instantiate, instead of taking the whole latency as the bound | [patch](gen-038.patch) |
| 39 | reject | 0.535 | `e2` | binding: the chordal recoloring spends its ties on the functional unit operand port, so a value joins the equally cheap register that an operand port it feeds already reads | [patch](gen-039.patch) |
| 40 | reject | 0.619 | `s1` | the callee the call graph reaches through the fewest instances may keep only half as many units of any one operation class as it has operations of that class, so the coldest soft-float core folds its interior | [patch](gen-040.patch) |
| 41 | reject | 2.02 | `e2` | an operation that would open a value lifetime and close none waits one control step, so a value is not latched earlier than it has to be | [patch](gen-041.patch) |
| 42 | reject | 0.602 | `m1` | binding: the inputs of a multiplexer tree are ordered by when they are ready, so the latest source crosses one level instead of four | [patch](gen-042.patch) |
| 43 | reject | 0.572 | `m2` | the implicit instance budget of the wildcard function constraint is two, not one, so a callee may be instantiated twice where a loop body calls it once per iteration | [patch](gen-043.patch) |
| 44 | reject | 0.555 | `e2` | a functional unit is credited the register side multiplexer input that a private instance installs, so module binding shares a unit as soon as the cells of that unit are worth one input multiplexer instead of two | [patch](gen-044.patch) |
| 45 | reject | 0.598 | `s1` | binding: a small unit keeps its compatibility edge when the multiplexers the pair installs cost less than the one instance the sharing saves, the break-even the clique filter already applies | [patch](gen-045.patch) |
| 46 | reject | 0.657 | `e1` | the instance budget of a constrained callee is spent in the currency of the design, one copy of the costliest callee paying for the copies of the cheap ones | [patch](gen-046.patch) |
| 47 | reject | 0.657 | `e2` | a bounded callee is charged what its own scheduling measured, the clock period less its recorded minimum slack, instead of a flat half of the step budget | [patch](gen-047.patch) |
| 48 | reject | 0.565 | `m1` | a load may chain its address arithmetic, because what --do-not-chain-memories refuses is a memory output in a combinational cone and a load has no data input | [patch](gen-048.patch) |
| 49 | reject | 0.528 | `m2` | the instance count a wildcard function constraint stands for is the callee own direct call point count, not a flat one, which takes the input selection multiplexer the timing model charges a call hop down to nothing | [patch](gen-049.patch) |
| 50 | reject | 0.544 | `e2` | the registered hand-over is charged only to a callee that really registers its result; a callee whose body fits one cycle is charged the internal depth its own scheduler measured | [patch](gen-050.patch) |
| 51 | reject | 2.64 | `s1` | a ready operation is held back rather than raise the peak concurrency of its unit type, spending its alap-asap mobility to do it | [patch](gen-051.patch) |
| 52 | reject | 0.553 | `m1` | binding: an operation may absorb a multiplexer level only up to the longest chain the datapath really has, instead of up to the clock budget it was scheduled against | [patch](gen-052.patch) |
| 53 | reject | 0.553 | `m2` | a unit characterized with a constant operand is priced against the one input multiplexer sharing it really installs, not against two | [patch](gen-053.patch) |
| 54 | reject | 0.553 | `e2` | the memory level budget is spent per direct operand, so the waiver goes to the operation that reads a load of this step and never to one that reads what another operation produced here | [patch](gen-054.patch) |
| 55 | reject | 0.545 | `s1` | binding: where several registers are free for a value, chordal colouring takes the one already holding the value it shares a writer or a reader with, instead of the lowest numbered one | [patch](gen-055.patch) |
| 56 | reject | 0.545 | `m1` | a callee earns its shared allocation when replicating its body costs more than the selection logic reaching one copy, instead of only when two functions call it | [patch](gen-056.patch) |
| 57 | reject | 0.545 | `m2` | a chained unregistered external call is charged half the controller delay, the half bambu already charges on the controller own feedback, instead of the whole of it | [patch](gen-057.patch) |
| 58 | reject | 0.528 | `e2` | binding: a value and the value it is computed from count as a matching pair for register sharing whatever functional units the two ends were bound to, which bambu own compatibility weight only ever scores inside one unit type | [patch](gen-058.patch) |
| 59 | reject | 0.602 | `s1` | the catch-all function constraint keeps its pin on every callee but the most shared one, which is handed to the slack based binder instead | [patch](gen-059.patch) |
| 60 | reject | 0.553 | `m1` | a multiplexer is charged the area of the bits the datapath really carries, instead of the area of the power-of-two library part the lookup rounded up to | [patch](gen-060.patch) |
| 61 | reject | 0.553 | `m2` | binding: the longest chain of the datapath lets an operation on it give up one level of selection instead of none, so the chain top may still share a unit but may not carry a stack of multiplexers | [patch](gen-061.patch) |
| 62 | reject | 0.553 | `e2` | a callee earns its single-instance pin when its body is dearer than the input selection one shared copy builds, instead of by fiat for every reached callee | [patch](gen-062.patch) |
| 63 | reject | 0.553 | `s1` | a function module is credited the area of the units it really instantiates, instead of one flat fake number shared by every function in the design | [patch](gen-063.patch) |
| 64 | reject | 0.528 | `e1` | a ready operation that still has mobility left and frees no value by starting waits, so the value it defines is latched later and crosses fewer control step boundaries | [patch](gen-064.patch) |
| 65 | reject | 1.28 | `m1` | every operation type inside a callee the catch-all pins is given an instance budget it cannot exceed, so the callee interior is bound by compatibility instead of being refused by the slack filter | [patch](gen-065.patch) |
| 66 | reject | 0.545 | `m2` | one of the input multiplexers sharing installs is charged three quarters of a standalone two-to-one cell instead of all of one, so the bar a unit must clear falls from two multiplexers to one and a half | [patch](gen-066.patch) |
| 67 | reject | 0.553 | `e2` | the contended slot of a control step goes to an operation that can still chain on the memory budget this scheduler now spends, instead of to the first name in the mobility order | [patch](gen-067.patch) |
| 68 | reject | 0.553 | `s1` | binding: a sharing pair with one end chained into a unit pinned to the whole control step keeps its own instances, because the selection it would install lands on the longest chain that step holds | [patch](gen-068.patch) |
| 69 | reject | 0.553 | `m1` | module allocation prices the worth of sharing a unit as its area against one multiplexer per data input port it has, instead of against one multiplexer whatever the unit shape | [patch](gen-069.patch) |
| 70 | reject | 0.553 | `m2` | the waived memory hand-over is charged three controller delays instead of one, so only a chain with that much room left in its control step keeps the waiver | [patch](gen-070.patch) |
| 71 | reject | 0.553 | `e2` | binding: a functional unit sharing edge exists only when the input multiplexers the sharing creates cost less than the one unit instance it buys back, instead of only weighing that trade | [patch](gen-071.patch) |
| 72 | reject | 0.585 | `s1` | the wildcard function pin is spent from three direct call points up, so a callee that can at worst double is left to the binder instead of being held to one instance | [patch](gen-072.patch) |
| 73 | reject | 0.553 | `e2` | a chain is charged a third of the control step for every memory level it crosses, instead of the flat controller hand-over the parent charges once | [patch](gen-073.patch) |
| 74 | reject | 0.557 | `m1` | binding: the sources of a multiplexer tree are ordered by the width they carry, so the narrow transfers share the nodes near the leaves | [patch](gen-074.patch) |
| 75 | reject | 0.584 | `m2` | the one-instance pin a wildcard function constraint installs is withheld from a callee reached from more than three call points, instead of being installed on every reached callee | [patch](gen-075.patch) |
| 76 | reject | 0.553 | `e2` | sharing a unit is priced at one 2-to-1 selector per data input port of that unit, instead of a single selector of the unit output width | [patch](gen-076.patch) |
| 77 | reject | 0.541 | `s1` | binding: the leaf order of a multiplexer tree is keyed per group, the register sources by the width they carry and the unit outputs by when they are ready | [patch](gen-077.patch) |
| 78 | reject | 1.27 | `m1` | the bare wildcard function constraint is read as standing for the operations a function implements itself as well as for the functions it calls, so every unit leaves the slack based filter and is shared by the same fiat the called functions already get | [patch](gen-078.patch) |
| 79 | reject | 0.543 | `m2` | one input selector of a sharing is charged half a standalone two-to-one cell group instead of a whole one, so the bar a unit must clear to keep its compatibility edges falls from two selectors to one | [patch](gen-079.patch) |
| 80 | reject | 0.528 | `e2` | the register input multiplexer a result would pay on the way into a register is charged only to an operation whose result has to cross the control step boundary, and not to one whose consumer can still join the step | [patch](gen-080.patch) |
| 81 | reject | 0.528 | `s1` | the bare wildcard function constraint is given only to a callee whose own module is bigger than the input selection one shared instance adds, instead of to every reached callee on the same terms | [patch](gen-081.patch) |
| 82 | reject | 0.528 | `e1` | a chained data hop is handed back the register hand-over its consumer characterized delay still carries, because a value that stays inside one control step is never latched | [patch](gen-082.patch) |
| 83 | reject | 0.544 | `m1` | nothing is chained into a control step behind a predecessor whose own logic already fills at least half of it, so a dominant functional unit owns what is left of its step | [patch](gen-083.patch) |
| 84 | accept | 0.527 | `m2` | a functional unit is shared as soon as it is worth the multiplexer the share adds, instead of having to be worth twice it | [patch](gen-084.patch) |
| 85 | reject | 0.515 | `e2` | the register hand-over is handed back only to a value exactly one statement reads, because a value two statements read is latched whatever control step its producer lands in | [patch](gen-085.patch) |
| 86 | reject | 0.515 | `s1` | a pipelined body is squeezed one control step at a time at the initiation interval already proved feasible, instead of keeping the length the first feasible attempt happened to produce | [patch](gen-086.patch) |
| 87 | reject | 0.473 | `m1` | a functional-unit share is refused only when the multiplexers that pair actually needs cost more than the unit the merge saves, instead of comparing the unit to a fixed multiple of one multiplexer | [patch](gen-087.patch) |
| 88 | reject | 0.486 | `m2` | the count the bare wildcard function constraint stands for is the callee own peak number of direct call points inside one basic block, not a flat one, because call points in different basic blocks never ask for the unit in the same control step | [patch](gen-088.patch) |
| 89 | reject | 0.486 | `e2` | a second operation of one functional unit type is held out of a control step that already holds one, when the unit is worth more than the multiplexer a share would add and the operation still has a whole control step of its own slack | [patch](gen-089.patch) |
| 90 | reject | 0.449 | `s1` | the small-unit gate asks one question of every unit, is it worth the multiplexer a share adds, on the areas the library states instead of on a clamped ratio and a width proxy | [patch](gen-090.patch) |
| 91 | reject | 0.576 | `m1` | a called function is held to one shared instance only while the select tree that share needs is one level deep, and a deeper one is left with no count so the module binder decides it | [patch](gen-091.patch) |
| 92 | reject | 0.466 | `m2` | a multiplexer is priced at the share of the area synthesis really leaves it, a third of its stand-alone library cell, because yosys folds a datapath multiplexer into the gate that drives it | [patch](gen-092.patch) |
| 93 | reject | 0.449 | `e2` | the multiplexers a merge frees at the consumers are credited against the multiplexers it adds at the inputs, so the small-unit gate prices the pair instead of charging it one multiplexer flat | [patch](gen-093.patch) |
| 94 | reject | 0.449 | `s1` | a called function that only one function calls is held to one shared instance by this step itself, instead of being left to take an instance per call point because it needs no proxy | [patch](gen-094.patch) |
| 95 | reject | 0.473 | `m1` | an unbounded call is charged the depth its own schedule measured instead of the whole control step, and the step in front of it is kept closed so the freed budget can only buy work beside the call | [patch](gen-095.patch) |
| 96 | reject | 0.449 | `m2` | a ready operation gains one control step of priority for every control step it waits, in the unit its mobility is already measured in, instead of the thousand the internal ASLAP grid counts | [patch](gen-096.patch) |
| 97 | reject | 0.449 | `e2` | the count a bare function constraint stands for is the price of the share, the callee body against the input multiplexers one more call point adds, instead of a flat one | [patch](gen-097.patch) |
| 98 | reject | 0.449 | `s1` | a store blocks the control step only for another memory access, because a store hands over no value to a datapath operation that runs beside it | [patch](gen-098.patch) |
| 99 | reject | 0.469 | `m1` | a chained hop is charged three quarters of the delay it brings into the control step, because two units worst cases laid end to end is not a path the composed datapath has | [patch](gen-099.patch) |
| 100 | reject | 0.465 | `m2` | the module binder is given the whole control step the scheduler used, instead of ninety-seven percent of it, so every slack-based refusal in the step is measured against the budget the schedule was actually fixed against | [patch](gen-100.patch) |
