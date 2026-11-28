# Code diff trace of `cholesky`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 1.05,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 2048,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "as",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 200,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O1",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "list0",
  "shared_input_registers": true,
  "timing_model": "EC"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.828 | `i1` | the wildcard function constraint budgets call points, capped at 2, instead of a flat single instance | [patch](gen-001.patch) |
| 2 | accept | 0.698 | `i1` | a select_node is credited no more than the MUX2_GATE primitive of its own width | [patch](gen-002.patch) |
| 3 | reject | 0.727 | `i1` | equal-mobility operations are ordered by the longest dependence chain still waiting on them instead of by vertex name | [patch](gen-003.patch) |
| 4 | reject | 0.723 | `i1` | chordal register coloring picks, among the feasible registers, the one whose members the value is most compatible with, instead of the lowest numbered one | [patch](gen-004.patch) |
| 5 | accept | 0.647 | `m1` | an addition is credited no more than the library unit that strictly contains it -- the ternary adder of its own width and family | [patch](gen-005.patch) |
| 6 | reject | 0.658 | `m2` | the list scheduler offers each control step to the slowest functional-unit type first instead of the fastest | [patch](gen-006.patch) |
| 7 | reject | 0.649 | `e2` | chordal register coloring picks the feasible register with the strongest single bond to the value, not the one with the largest sum of bonds | [patch](gen-007.patch) |
| 8 | reject | 0.658 | `s1` | a pinned instance count no longer vetoes the dominator allocation, and a single-caller function pinned to one instance keeps the shared-module boundary | [patch](gen-008.patch) |
| 9 | reject | 0.658 | `m1` | the interconnect allowance of a chain inside one control step is charged by its largest hop instead of by the sum of its hops | [patch](gen-009.patch) |
| 10 | accept | 0.642 | `m2` | module binding admits a merge of small or narrow functional units that costs one multiplexer, not only a mux-free one | [patch](gen-010.patch) |
| 11 | reject | 0.645 | `e2` | the shared-module give-up reads how many copies of the callee the design builds, not how many distinct callers it has | [patch](gen-011.patch) |
| 12 | reject | 0.663 | `s1` | a select is credited the cheapest multiplexer the library prices -- the NOT-AND-OR composition of its own width, not the width-grown MUX2_GATE | [patch](gen-012.patch) |
| 13 | reject | 0.653 | `m1` | chordal register coloring leaves the leftmost feasible register only when its strongest bond reaches the weight-5 cliff that removes a multiplexer input | [patch](gen-013.patch) |
| 14 | reject | 0.653 | `m2` | the implied one-instance function budget is recorded only on a function whose busiest caller can exceed it | [patch](gen-014.patch) |
| 15 | reject | 0.652 | `e2` | a functional unit is worth the multiplexers its logic alone is worth, measured over the library bitwise and of the same width | [patch](gen-015.patch) |
| 16 | reject | 0.653 | `s1` | the list scheduler stretches an operation to fill the clock period only where feasibility needs it, at the start of a control step, not when the operation is tried chained | [patch](gen-016.patch) |
| 17 | reject | 0.736 | `m1` | a function the program calls from a single site is built with one instance of each operator whose area outgrows the multiplexers sharing it costs | [patch](gen-017.patch) |
| 18 | reject | 0.647 | `m2` | one multiplexer level is priced at the registered MUX2_GATE macro less two setup/hold times, not one | [patch](gen-018.patch) |
| 19 | reject | 0.641 | `e2` | among the ready operations one mobility value cannot separate, list scheduling takes the one that lets a predecessor value die inside the control step instead of the one with the lowest vertex name | [patch](gen-019.patch) |
| 20 | reject | 0.652 | `s1` | the multiplexers a merge of a small or narrow unit may cost is read from its own normalized area, not fixed at one | [patch](gen-020.patch) |
| 21 | reject | 0.725 | `e1` | the memory address-port multiplexer is charged only on the hop that carries an address, not on the hop that carries the datum a store writes | [patch](gen-021.patch) |
| 22 | reject | 0.673 | `m1` | a loop-carried consumer that starts too early for the trial II is delayed by the list scheduler instead of refusing the II, whatever node kind it is | [patch](gen-022.patch) |
| 23 | reject | 0.673 | `m2` | module binding asks a quarter of a modelled multiplexer level of slack, not a whole one, before a mux-costing merge of a unit that is neither narrow nor small may exist | [patch](gen-023.patch) |
| 24 | reject | 0.673 | `e2` | a function the call graph instantiates exactly once is left unconstrained, because the blanket one-instance bound there shares nothing | [patch](gen-024.patch) |
| 25 | reject | 0.673 | `s1` | the per-hop interconnect allowance is discounted along a chain only while the chain stays cheap, and charged in full once it has come out of an operation that dominates its control step | [patch](gen-025.patch) |
| 26 | reject | 0.653 | `e2` | chordal register coloring leaves the left-edge choice alone unless the bond reaches the weight-5 cliff, where a multiplexer input is genuinely saved | [patch](gen-026.patch) |
| 27 | reject | 0.653 | `m1` | a function-level resource constraint is published globally, and so licenses the callee to register its operand ports, only where that port multiplexer is more than one level deep | [patch](gen-027.patch) |
| 28 | reject | 0.653 | `m2` | the cap on what load sharing charges a read-data edge is lowered from two and a half setup-hold times to one | [patch](gen-028.patch) |
| 29 | reject | 0.653 | `e2` | a register affinity deviation is admitted only when it shuts the bonded register for no more than one uncoloured value beyond what the leftmost register would have shut | [patch](gen-029.patch) |
| 30 | reject | 0.653 | `s1` | a function the constraints cap at one instance is admitted to the dominator placement instead of excluded from it, and the refusal of that placement is keyed on the callee rather than on the scope that would host it | [patch](gen-030.patch) |
| 31 | reject | 0.653 | `m1` | the register overhead the MUX2_GATE macro's number holds is deducted once per multiplexer tree, not once per level | [patch](gen-031.patch) |
| 32 | reject | 0.655 | `m2` | a chained single-cycle operation may fill nine tenths of a control step, not all of it, while the capacity of an operation that starts at the step boundary is untouched | [patch](gen-032.patch) |
| 33 | reject | 0.647 | `e2` | a called function is kept out of shared allocation by the size of its body, not by its name in a list of five | [patch](gen-033.patch) |
| 34 | reject | 0.647 | `s1` | a comparison is credited no more than the cheapest library unit of its own equivalence class -- the relation it is the port exchange or the negation of | [patch](gen-034.patch) |
| 35 | reject | 0.696 | `e1` | a load or store is kept out of a control step only by a load whose value reaches it on a scalar data edge, not by every load behind it on an anti-dependence, output-dependence or control edge | [patch](gen-035.patch) |
| 36 | reject | 0.649 | `m1` | the input multiplexer tree is built in the order its sources arrive, so the latest-arriving source crosses the fewest multiplexer levels | [patch](gen-036.patch) |
| 37 | reject | 0.631 | `m2` | the NOT-AND-OR select composition carries two of the library stage overheads, not one | [patch](gen-037.patch) |
| 38 | reject | 0.630 | `e2` | the list scheduler control-step fit forgives one multiplexer level of the phi output mux it reserves | [patch](gen-038.patch) |
| 39 | reject | 0.630 | `s1` | a multiplexer level in the module-binding slack budget costs what the library composes one multiplexer from, not what the MUX2_GATE harness charges | [patch](gen-039.patch) |
| 40 | reject | – | `e2` | an operation is admitted no more instances than its largest count in a single basic block | [patch](gen-040.patch) |
| 41 | reject | 0.747 | `e2` | the characterization harness is charged once per control step instead of once per chained operation | [patch](gen-041.patch) |
| 42 | reject | 0.628 | `m1` | a register whose content nothing ever reads in a state it is not written in has its write enable held asserted, so the enable multiplexer in front of its flip-flops is never built | [patch](gen-042.patch) |
| 43 | reject | 0.630 | `m2` | the instance budget an implied function constraint grants is two, not one | [patch](gen-043.patch) |
| 44 | reject | 0.691 | `e2` | a functional unit is too small to share only when it costs less than the one multiplexer its merge adds, not less than two | [patch](gen-044.patch) |
| 45 | reject | 0.630 | `s1` | two storage values of exactly equal width share a register whatever their type tags say | [patch](gen-045.patch) |
| 46 | reject | 0.692 | `e1` | a callee is too simple to be worth one shared instance when its own body is small, measured, instead of when its name is one of five hardcoded spellings | [patch](gen-046.patch) |
| 47 | reject | 0.628 | `m1` | the controller state decode is credited the multiplexer tree the library prices over the state count, not a 16-bit multiplier scaled by an exponential | [patch](gen-047.patch) |
| 48 | reject | 0.628 | `m2` | the end delay an operation is charged at the close of its control step is weighted for the write enable selection and the state decode in front of the multiplexer selects, not the PHI multiplexer tree alone | [patch](gen-048.patch) |
| 49 | reject | 0.628 | `e2` | an implied function constraint grants the instance demand of the busiest caller, not a fixed count | [patch](gen-049.patch) |
| 50 | reject | 0.628 | `s1` | the slack the module binder demands before it will merge is one bit-sliced multiplexer level, not the width-grown MUX2_GATE macro | [patch](gen-050.patch) |
| 51 | reject | 0.630 | `m1` | the floor of the initiation interval search is the counting bound, not the recurrence delay estimate | [patch](gen-051.patch) |
| 52 | reject | 0.630 | `m2` | the multiplexer inputs a merge saves downstream are credited as multiplexer inputs, not as whole functional units | [patch](gen-052.patch) |
| 53 | reject | 0.630 | `e2` | the path into a phi-bound register carries that register write enable selection, not only the multiplexer over the phi live inputs | [patch](gen-053.patch) |
| 54 | reject | 0.630 | `s1` | the head of a chain is charged the state-selected multiplexing of the control-step boundary it reads across, not nothing | [patch](gen-054.patch) |
| 55 | reject | 0.638 | `e2` | two storage values share a register when the register is the same width, whatever C type the front end gave them | [patch](gen-055.patch) |
| 56 | reject | 0.630 | `e2` | the instance bound pushed into a caller is the strongest demand that caller itself holds, not the design-wide number | [patch](gen-056.patch) |
| 57 | reject | 0.630 | `m1` | the ALAP bound propagates the reverse longest path through the dependence graph instead of stopping at each operation own latency | [patch](gen-057.patch) |
| 58 | reject | 0.701 | `m2` | a functional unit is small, and so refused every mux-costing merge, below one modelled multiplexer of its own area and not below two | [patch](gen-058.patch) |
| 59 | reject | 0.630 | `e2` | an implied instance bound that cannot bind is not installed in the caller at all | [patch](gen-059.patch) |
| 60 | reject | 0.630 | `s1` | a merge is priced on the logic alone -- the characterization-harness area is subtracted from both sides of the unit-against-multiplexer ratio before it is taken | [patch](gen-060.patch) |
| 61 | reject | 0.630 | `m1` | the register colouring prefers a colour already fed by this storage value own writer, so a register gathers one source and needs no input multiplexer | [patch](gen-061.patch) |
| 62 | reject | 0.630 | `m2` | a callee bounded to two instances is still a candidate for dominator sharing, not only a single-instance one | [patch](gen-062.patch) |
| 63 | reject | 0.630 | `e2` | the end delay of a value a state writes to a register carries the write enable selection that register is built with | [patch](gen-063.patch) |
| 64 | reject | 0.630 | `s1` | the interconnect charged for chaining two operations inside one control step is bounded by the register that chaining removes | [patch](gen-064.patch) |
| 65 | reject | 0.692 | `e1` | the candidate host of a callee is the function that calls it, and the measured instance count decides how far up the host must move, instead of the caller being replaced by its immediate dominator whenever it has more than one incoming call edge | [patch](gen-065.patch) |
| 66 | reject | 0.639 | `m1` | the net a value drives between two chained operations is charged the library fanout price the model already charges a widening conversion | [patch](gen-066.patch) |
| 67 | reject | 0.634 | `m2` | the chaining admission tests reserve the floor bambu sets on a path out of the state register, one and a half setup-hold times, not one | [patch](gen-067.patch) |
| 68 | reject | 0.634 | `e2` | the register allocator colours for the write enable, keeping the values that need one out of the registers that do not, and prices the segregation against the flip-flops it costs | [patch](gen-068.patch) |
| 69 | reject | 0.680 | `s1` | the register-capture selection is priced at the width of the word it captures, as every other multiplexer in this model is | [patch](gen-069.patch) |
| 70 | reject | 0.630 | `e2` | the loop-exit condition of a pipelined loop is held back only by an unbounded operation still in flight, not by a bounded one crossing the initiation-interval boundary | [patch](gen-070.patch) |
| 71 | reject | 0.638 | `e2` | register colouring takes the order the conflict graph itself chooses, by saturation degree, and keeps it only when it opens fewer registers than the left-edge order | [patch](gen-071.patch) |
| 72 | reject | 0.648 | `m1` | an implied single instance is given its own module boundary in its only user, not instantiated into that user's datapath | [patch](gen-072.patch) |
| 73 | reject | 0.628 | `m2` | an operation that costs less than a setup and hold time chains into a control step whose budget is spent, the threshold the model already uses to decide an operation is complex | [patch](gen-073.patch) |
| 74 | reject | 0.653 | `e2` | the register colouring settles the choice among the colours a value may legally take by where the value comes from, preferring a register that already holds a value written by the same functional unit instance | [patch](gen-074.patch) |
| 75 | reject | 0.628 | `s1` | the instance demand an implied constraint grants is read per basic block, the busiest block of the busiest caller, not the whole caller | [patch](gen-075.patch) |
| 76 | reject | 0.630 | `e2` | the memory-port demand a memory operation is charged is the strongest demand its own basic block holds, not the function-wide total | [patch](gen-076.patch) |
| 77 | reject | 0.639 | `m1` | the storage values are repacked among the registers the colouring already allocated, so that whole registers need no write enable, and no move is allowed to cost a flip-flop | [patch](gen-077.patch) |
| 78 | reject | 0.628 | `m2` | the demand an implied function constraint grants counts every call point that can reach the callee, the calls that name it and the calls that reach it through a pointer alike | [patch](gen-078.patch) |
| 79 | reject | 0.628 | `e2` | the accesses that contend for a shared memory port are the ones one basic block holds, not the ones the whole function makes | [patch](gen-079.patch) |
| 80 | reject | 0.684 | `s1` | an operation whose own execution time is less than half of a predecessor wholly inside the same control step is not chained into that step | [patch](gen-080.patch) |
| 81 | reject | 0.692 | `e1` | the sharing decision counts the functions that really reach a callee and ignores which function ended up hosting it, instead of insisting the one direct caller also be the host | [patch](gen-081.patch) |
| 82 | reject | 0.630 | `e2` | a sharing charge in the connection time is the busiest server's demand, not the average sharer's | [patch](gen-082.patch) |
| 83 | reject | 0.628 | `m1` | among the ready operations a unit tie on priority, the list scheduler takes the one that keeps the most values inside the current control step, not the one whose name sorts first | [patch](gen-083.patch) |
| 84 | reject | 0.628 | `m2` | up to four states may read a value in the single transition after the one that writes it, not exactly one, before its register keeps its write enable | [patch](gen-084.patch) |
| 85 | reject | 0.664 | `e2` | the carry connection surcharge is charged only when the consumer own delay clears setup_hold_time, the threshold the model already states for that very difference | [patch](gen-085.patch) |
| 86 | reject | 0.636 | `s1` | a ready operation with slack whose result would only sit in a register is deferred one control step, toward the step that can first use it | [patch](gen-086.patch) |
| 87 | reject | 0.703 | `m1` | a register whose write enable is redundant is named one transition at a time instead of one value at a time, so holding it asserted no longer needs every value of it to live for a single transition | [patch](gen-087.patch) |
| 88 | reject | 0.684 | `m2` | the instance count an implied function constraint derives from the call graph is taken up to a ceiling of two | [patch](gen-088.patch) |
| 89 | reject | 0.628 | `e2` | the refusal to chain a tail behind a dominating stage is taken only in a basic block that lies in no loop, where the control step it costs is paid once | [patch](gen-089.patch) |
| 90 | reject | 0.695 | `s1` | a storage value takes the register whose values the compatibility weight ranks most like its own, not the one with the lowest colour index | [patch](gen-090.patch) |
| 91 | reject | 0.638 | `e2` | a callee the design builds several copies of is given a shared module even when it has a single caller | [patch](gen-091.patch) |
| 92 | reject | 0.638 | `e2` | a comparison is credited no more than the cheapest unit of its own class -- the relational four and the equality pair are each one comparator up to a port swap and an output inversion | [patch](gen-092.patch) |
| 93 | reject | 0.630 | `e2` | a commutative operation puts its two reads on the operand ports of the instance it shares so that a port is given a multiplexer input only for a source some state selects on it | [patch](gen-093.patch) |
| 94 | reject | 0.628 | `e2` | a shared module is hosted by the lowest single-instance function that dominates its direct users, not by the common dominator of the call graph dominator set | [patch](gen-094.patch) |
| 95 | reject | 0.668 | `m1` | the multiplexer a share builds is credited its select driver as well as its data path, so a share whose select has no room is refused | [patch](gen-095.patch) |
| 96 | reject | 0.636 | `m2` | the lifetime deferral requires two steps of static mobility, not one, so a deferred operation keeps a step of slack in reserve after the move | [patch](gen-096.patch) |
| 97 | reject | 0.636 | `e2` | a callee whose implied instance bound cannot bind is read as unconstrained by both halves of this pass, not only by the half that granted it | [patch](gen-097.patch) |
| 98 | reject | 0.659 | `s1` | an equality comparison is not credited the output delay of a carry, because it has no carry chain | [patch](gen-098.patch) |
| 99 | reject | 0.670 | `e2` | a chained edge out of a shared unit carries the state decode that selects its multiplexer | [patch](gen-099.patch) |
| 100 | reject | 0.639 | `e2` | the values that force a register to keep a write enable are repacked into the registers that already have one, so the registers they leave hold only single-transition values and lose their enable multiplexer | [patch](gen-100.patch) |
