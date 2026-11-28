# Code diff trace of `syr2k`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 1.745,
  "constdiv_lowering_mode": "btcd",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.9,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "NR",
  "hls_fpdiv": "G",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TTT_CLIQUE_COVERING2",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "Os",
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
| 1 | reject | 0.672 | `i1` | function_allocation gives a wildcard-constrained callee an instance budget from its direct call-point count instead of a flat single instance | [patch](gen-001.patch) |
| 2 | accept | 0.591 | `i1` | module_allocation amortizes a bounded multi-cycle callee worst control step over its steps instead of charging it again as its last step | [patch](gen-002.patch) |
| 3 | reject | 0.633 | `i1` | scheduling gives the earliest slot of a shared functional unit to the operation with the longest dependence chain leaving it, instead of to the first one in program order | [patch](gen-003.patch) |
| 4 | reject | 0.618 | `i1` | binding breaks the chordal register allocator lexicographic ties by compatibility affinity to the storage value numbered just before, instead of by storage value index | [patch](gen-004.patch) |
| 5 | reject | 0.585 | `m1` | module_allocation reads a bounded multi-cycle callee call tail from the last control step of the callee own schedule instead of sharing its worst step out evenly | [patch](gen-005.patch) |
| 6 | reject | 0.591 | `m2` | scheduling lets a chained operation charged completion overrun its control step by a tunable fraction of the step budget instead of testing the step boundary exactly | [patch](gen-006.patch) |
| 7 | reject | 0.603 | `e2` | binding refuses a shared register to two storage values whose defining operations both still have a long dependence chain leaving them, instead of letting liveness alone decide sharing | [patch](gen-007.patch) |
| 8 | reject | 0.626 | `s1` | function_allocation budgets the implicit one-instance cap by how many of a callee calls share one basic block, and spends one extra instance on the single worst case | [patch](gen-008.patch) |
| 9 | reject | 0.591 | `m1` | scheduling declines to chain a combinational operation behind a called module inside one control step when the operation has a whole control step of mobility | [patch](gen-009.patch) |
| 10 | reject | 0.591 | `m2` | binding buckets a signed integer or real storage value width to a power of two before testing whether two values may share a register, as the rule already does for every other value, instead of demanding exact equality | [patch](gen-010.patch) |
| 11 | reject | 0.627 | `e2` | function_allocation budgets a chain-critical callee by how many of its calls inside one basic block are mutually independent in the dependence graph, instead of by how many there are | [patch](gen-011.patch) |
| 12 | reject | 0.591 | `s1` | module_allocation charges a bounded multi-cycle callee the measured occupancy of its last control step instead of its worst step divided by its step count | [patch](gen-012.patch) |
| 13 | reject | 0.557 | `m1` | binding isolates a chain critical storage value from the other chain critical ones only when its variable is also read no more often than the average storage value, instead of isolating the whole chain critical band | [patch](gen-013.patch) |
| 14 | reject | 0.835 | `m2` | function_allocation reads a function-constraints pattern that carries no resource count as no instance limit instead of exactly one instance, so the scheduler and the module binder choose how many copies of a callee the datapath holds | [patch](gen-014.patch) |
| 15 | reject | 0.587 | `e2` | module_allocation refuses a control step that holds both a called module and a chain critical tail it feeds, in the kernel only | [patch](gen-015.patch) |
| 16 | reject | 0.587 | `s1` | scheduling defers a ready operation by one control step when the deferral shortens a live range and the ALAP bound says the step was going to be spent anyway | [patch](gen-016.patch) |
| 17 | reject | – | `m1` | function_allocation bounds the internal width of a callee it pins to one instance by the most operations of each type a single basic block of its body holds | [patch](gen-017.patch) |
| 18 | reject | – | `m2` | module_allocation puts the modelled callee control step charge on one calibration weight of 0.6, so that a one state callee is discounted too | [patch](gen-018.patch) |
| 19 | reject | 0.557 | `e2` | scheduling gives a contended functional unit first to the operation with the longest data flow chain still standing in front of it inside its own basic block, instead of to the one the vertex index happens to name first | [patch](gen-019.patch) |
| 20 | reject | 0.597 | `s1` | binding gives a storage value the least loaded register the chordal colouring may legally use, instead of the lowest numbered one, so the register input multiplexers are spread evenly instead of piled on the low numbered registers | [patch](gen-020.patch) |
| 21 | reject | 0.587 | `e1` | module_allocation takes a quarter off the charged execution time of an operation that is read no more often than the average and sits in the lower half of the def-use chain heights of its own basic block, instead of charging every operation of a unit type the same corrected time | [patch](gen-021.patch) |
| 22 | reject | 0.587 | `m1` | scheduling splits a chained combinational path over two control steps when the split costs no control step, instead of admitting every chained path whose charged delay fits the step budget | [patch](gen-022.patch) |
| 23 | reject | 0.587 | `m2` | binding makes a sharing candidate keep two mux levels of timing headroom for the input mux its sharing inserts, instead of the one 2-to-1 mux delay reserved for a mux tree the clique covering may build deeper | [patch](gen-023.patch) |
| 24 | reject | – | `e2` | function_allocation gives a called function one instance per concurrently usable call point, measured as its call points in the busiest caller basic block divided by the longest def-use chain among them, instead of stamping a single instance on every called function | [patch](gen-024.patch) |
| 25 | reject | 0.587 | `s1` | scheduling delays the tail of a chain its own solution packs into one control step into the mobility that solution leaves unused, instead of leaving every operation at the earliest step its constraints allow | [patch](gen-025.patch) |
| 26 | reject | 0.581 | `m1` | binding numbers the storage value with the longest dependence chain still in front of it first when the chordal elimination order has a tie, instead of the one the storage value index names first | [patch](gen-026.patch) |
| 27 | reject | 0.731 | `m2` | function_allocation grants two instances of a called function when a constraint specification names no count, instead of one, so that a group of calls no dependence orders can issue side by side | [patch](gen-027.patch) |
| 28 | reject | 0.557 | `e2` | module_allocation charges a bounded single-state callee the worst control step its own scheduler measured instead of the whole clock budget | [patch](gen-028.patch) |
| 29 | reject | 0.597 | `s1` | binding gives a storage value the free register that holds the fewest values so far instead of the one with the smallest index, so that the tenant counts of the registers are levelled | [patch](gen-029.patch) |
| 30 | reject | 0.557 | `e2` | function_allocation budgets the implicit one-instance cap from the independent width of a callee call points inside one basic block and from the share of the design its own body holds, instead of from a flat count of those call points | [patch](gen-030.patch) |
| 31 | reject | 0.557 | `m1` | module_allocation credits a synthesized callee to its callers with the area its own module binding measured on it, instead of the flat 2000 stand-in | [patch](gen-031.patch) |
| 32 | reject | 0.557 | `m2` | scheduling keeps only the setup and hold time free at a control step boundary, instead of also reserving the clock room the resource fraction has already held back | [patch](gen-032.patch) |
| 33 | reject | 0.557 | `e2` | function_allocation also prices one extra instance of a callee against the average callee body of the design, so the relaxation needs the copy to be both a small share of the design and no larger than the share its peer callees each hold, instead of a share gate read off one constant | [patch](gen-033.patch) |
| 34 | reject | 0.557 | `s1` | module_allocation prices one sharing of a unit against one multiplexer per data input the unit carries, instead of against exactly one multiplexer whatever shape the unit has | [patch](gen-034.patch) |
| 35 | reject | 0.613 | `e1` | scheduling forces a control step boundary across the longest chained combinational path reaching an operation whenever the SDC span says the separation costs no control step, instead of letting every path the per step budget admits chain | [patch](gen-035.patch) |
| 36 | reject | 0.557 | `m1` | binding gives a storage value the free register that holds the fewest tenants so far, instead of the first free register the colour index names | [patch](gen-036.patch) |
| 37 | reject | 0.557 | `m2` | module_allocation measures a resource normalized area in two full precision multiplexers instead of one, so module binding shares it only when it is worth more than four input multiplexers | [patch](gen-037.patch) |
| 38 | reject | 0.557 | `e2` | scheduling shares the urgency a waiting operation gains at the end of a control step out by the work left behind it, instead of giving every waiting operation one whole control step | [patch](gen-038.patch) |
| 39 | reject | 0.574 | `s1` | binding orders every datapath multiplexer tree by the traffic each source carries, Huffman style, instead of by the object kind the stock queue sorts on | [patch](gen-039.patch) |
| 40 | reject | 0.557 | `m1` | function_allocation makes the extra instance of a callee repay its area with the time it gives back, measuring the steps one call holds the instance, instead of granting it under a flat one eighth size share | [patch](gen-040.patch) |
| 41 | reject | 0.557 | `m2` | scheduling counts a chain control step boundaries against the whole clock period, instead of against the period the resource fraction has already reduced | [patch](gen-041.patch) |
| 42 | reject | 0.584 | `e2` | binding picks, among the registers a storage value may take, the one whose tenants already carry its producer, instead of the smallest free one | [patch](gen-042.patch) |
| 43 | reject | 0.557 | `s1` | function_allocation writes the implicit one instance cap of a callee whose call points are one dependence chain without recording it as user constrained, so that callee keeps its dominator placement and its proxies | [patch](gen-043.patch) |
| 44 | reject | 0.585 | `e2` | module_allocation prices one multiplexer at the marginal area the library states for it instead of at the characterized area of the whole MUX2_GATE module, so module binding stops calling every resource of this design too small to share | [patch](gen-044.patch) |
| 45 | reject | 0.565 | `m1` | binding credits the copies a clique of a stateless unit gives up at the characterized area left once one multiplexer of the port precision is taken off each copy, instead of at the whole characterized area, so a combinational unit has to be worth more than the multiplexers the sharing inserts | [patch](gen-045.patch) |
| 46 | reject | 0.802 | `m2` | function_allocation leaves the instance count of a wildcard-constrained callee to module binding instead of writing a flat one-instance cap for it | [patch](gen-046.patch) |
| 47 | reject | 0.585 | `e2` | module_allocation prices a single cycle bounded callee at the average of the control steps its FSM merged into that cycle instead of at the deepest of them, floored at its largest single operation | [patch](gen-047.patch) |
| 48 | reject | 0.569 | `s1` | scheduling stops charging a bounded non-pipelined multi-cycle operation own cycles and tail against the producer chain that feeds its first cycle, so the two starts are separated only by the steps the operand really needs | [patch](gen-048.patch) |
| 49 | reject | 0.613 | `e1` | function_allocation decides the implicit instance cap by weighing the port multiplexing a shared single instance forces against the body logic a second copy duplicates, instead of granting one instance from a constant | [patch](gen-049.patch) |
| 50 | reject | 0.565 | `m1` | module_allocation asks the memory allocator whether HLS knows enough to narrow a pointer, instead of asking whether the address bus came out a different width from the compiler pointer size | [patch](gen-050.patch) |
| 51 | reject | 0.565 | `m2` | scheduling reserves the multiplexer a shared unit needs and the state decode that selects it in the room a control step keeps free at its boundary, instead of only the setup time and the clock the resource fraction holds back | [patch](gen-051.patch) |
| 52 | reject | 0.565 | `e2` | binding keeps the marginal credit for the copies a stateless unit clique gives up only when the clique values are read no more often than the average produced value of the function, instead of granting that credit to every stateless clique | [patch](gen-052.patch) |
| 53 | reject | 0.737 | `s1` | module_allocation charges one setup-hold time for every hand-off between two operations the SDC scheduler cannot fuse, the price this component already states for the list scheduler, instead of the connection offset this library never declared | [patch](gen-053.patch) |
| 54 | reject | 0.557 | `m1` | scheduling pins an operation that would wait longer than the chain it still carries to the latest step the schedule can give it, instead of leaving every operation at the earliest step the solver allows | [patch](gen-054.patch) |
| 55 | reject | 0.557 | `m2` | binding calls a functional unit too small to be worth sharing when it is worth less than eight of its own multiplexers instead of less than two, so a mid sized combinational unit is duplicated rather than shared behind a multiplexer | [patch](gen-055.patch) |
| 56 | reject | 0.557 | `e2` | function_allocation keeps the implicit one-instance cap unless the call points of a callee inside one basic block outnumber the dependence chain of that block, instead of granting one instance from a constant | [patch](gen-056.patch) |
| 57 | reject | 0.557 | `s1` | scheduling bounds the start step of a multi-cycle operation by the step the path through it has to complete in, less the steps the operation itself spans, instead of pinning that start at the completion step | [patch](gen-057.patch) |
| 58 | reject | 0.557 | `e2` | binding gives a storage value the legal register that already holds the most values written by the same functional unit instance, instead of the lowest numbered legal register | [patch](gen-058.patch) |
| 59 | reject | – | `m1` | function_allocation budgets every operation kind of a function at the concurrency its own dependences allow, instead of leaving every unit but the capped callees with no bound at all | [patch](gen-059.patch) |
| 60 | reject | 0.557 | `m2` | module_allocation normalizes a unit area for the sharing trade against a two level multiplexer tree instead of a single 2-to-1 gate | [patch](gen-060.patch) |
| 61 | reject | 0.582 | `e2` | binding separates only the chain critical storage values that have room to spare, the ones with no stock conflict with the most other values, instead of making the whole chain critical band a clique | [patch](gen-061.patch) |
| 62 | reject | 0.557 | `s1` | function_allocation decides a callee instance cap by trading the share of the design execution weighted work the cap serialises against the share of the design statements the extra copy adds, instead of by a width gate and a fixed one eighth size share | [patch](gen-062.patch) |
| 63 | reject | 0.613 | `e1` | module_allocation prices a share of a functional unit as one 2-to-1 mux on every input port that unit multiplexes, measured as the largest operand count among the operations that can map on it, instead of as a single 2-to-1 mux whatever the port count | [patch](gen-063.patch) |
| 64 | reject | 0.557 | `m1` | scheduling bounds the step of the multi-way branch that ends a basic block against the part of a combinational chain that stays inside that block, instead of against the worst timing path leaving the operation wherever that path ends | [patch](gen-064.patch) |
| 65 | reject | 0.845 | `m2` | function_allocation leaves a callee that no constraint names at the instance count its own schedule and binding ask for, instead of pinning it at one instance | [patch](gen-065.patch) |
| 66 | reject | 0.557 | `e2` | module_allocation prices sharing a functional unit by the operand ports that really need a multiplexer, measured over the operations the unit can implement, instead of by one multiplexer at the unit precision | [patch](gen-066.patch) |
| 67 | reject | 0.557 | `s1` | scheduling prices as a timing constraint the control step boundary that a load from an arbitrated memory is refused, instead of imposing that boundary whatever room the clock period has | [patch](gen-067.patch) |
| 68 | reject | 0.557 | `m1` | binding asks the producer affinity rule only of the floating point storage values and leaves every other value on the stock smallest free colour | [patch](gen-068.patch) |
| 69 | reject | – | `m2` | module_allocation amortizes a bounded callee call tail over its control steps plus one half, so a one-step callee pays two thirds of the clock budget and a two-step callee two fifths | [patch](gen-069.patch) |
| 70 | reject | 0.584 | `e2` | scheduling prices the arbitration charge on a load edge by the multiplexer the contention actually needs, instead of charging a whole controller decode whenever references outnumber channels | [patch](gen-070.patch) |
| 71 | reject | 0.557 | `s1` | binding scores a candidate register by the compatibility weight summed over the storage values it already holds, instead of maximised over them | [patch](gen-071.patch) |
| 72 | reject | 0.587 | `e2` | function_allocation admits a callee its own implicit cap holds to one instance into the dominator analysis, gating on the resolved instance count instead of on membership in the set of names a constraints pattern matched | [patch](gen-072.patch) |
| 73 | reject | 0.557 | `e2` | scheduling charges the arbitration delay of a memory that arbitrates on the edge entering the access, where the controller drives the selection, instead of on every edge leaving it | [patch](gen-073.patch) |
| 74 | reject | 0.557 | `m1` | binding also refuses a shared register to a chain critical storage value and a co-tenant read more often than the average storage value, not only to two chain critical values | [patch](gen-074.patch) |
| 75 | reject | 0.557 | `m2` | function_allocation prices a call point at the control steps one instance of the callee is held for, two, instead of at the one step the parent charged it | [patch](gen-075.patch) |
| 76 | reject | – | `e2` | module_allocation admits one memory channel unless the memory accesses of a basic block outnumber that block dependence chain, instead of the channel count the option names | [patch](gen-076.patch) |
| 77 | reject | 0.591 | `s1` | binding places a storage value in the register colour whose write multiplexer would grow least, the colour already carrying the same functional unit instance or else the narrowest one, instead of always the smallest free colour | [patch](gen-077.patch) |
| 78 | reject | 0.557 | `e2` | function_allocation reads the implicit one-instance cap from how long one call holds the instance, granting the extra module only to a callee whose body loops, instead of from the constant one | [patch](gen-078.patch) |
| 79 | reject | 0.557 | `m1` | module_allocation normalizes a unit area against the mux cost sharing actually pays, one mux per input port that carries a variable, instead of against a single mux whatever the unit reads | [patch](gen-079.patch) |
| 80 | reject | 0.557 | `m2` | scheduling asks whether an operation starts at a control step boundary with a physical tolerance, one thousandth of the step it schedules against, instead of the numerical guard of ten epsilons | [patch](gen-080.patch) |
| 81 | reject | 0.557 | `e2` | function_allocation prices one extra copy of a callee against the module room of the design, the body statements of the callees that are instantiated as shared modules, instead of against a flat one eighth of every statement reachable from the top | [patch](gen-081.patch) |
| 82 | reject | 0.583 | `s1` | module_allocation credits a carry-chain operation the characterized delay scaled by its own carry width over the width the library characterized, instead of the full delay of the rounded-up unit | [patch](gen-082.patch) |
| 83 | reject | 0.613 | `e1` | scheduling measures every SDC bound that names a completion against the objects own span from its own start, instead of against a path delay running through other operations | [patch](gen-083.patch) |
| 84 | reject | 0.576 | `m1` | binding gives a storage value, among the registers it may take, the one that already holds a value read at the same operand port of the same functional unit instance, instead of the smallest free one | [patch](gen-084.patch) |
| 85 | reject | – | `m2` | module_allocation amortizes a bounded callee worst control step over the callee steps plus the caller step the tail sits in, instead of over the callee steps alone | [patch](gen-085.patch) |
| 86 | reject | 0.557 | `e2` | scheduling refuses a shared control step to two external calls only when they compete for the same unit room, instead of to every pair of external calls whatever they contend for | [patch](gen-086.patch) |
| 87 | reject | 0.576 | `s1` | binding spends a shared operand port on the least loaded register that offers it and refuses the move onto a register already carrying more than its share of the values placed, instead of on the smallest such register | [patch](gen-087.patch) |
| 88 | reject | 0.557 | `e2` | function_allocation decides a callee implicit instance cap by what sharing really pays at its input ports, the mux a second instance could remove, against the copy that removal costs, instead of pinning every callee to one instance whatever the multiplexing | [patch](gen-088.patch) |
| 89 | reject | 0.557 | `m1` | scheduling charges a chained path against the whole clock period, leaving the resource fraction its own job of sizing one unit, instead of derating the chain by that fraction a second time and then adding the register setup time on top | [patch](gen-089.patch) |
| 90 | reject | 0.557 | `m2` | binding narrows the chain critical band from the top quarter of chain height to the top eighth and loosens its fan out bound from the average storage value to twice the average, instead of the quarter and the average the band started with | [patch](gen-090.patch) |
| 91 | reject | 0.557 | `e2` | function_allocation folds the constant sources of a callee parameter position into one input of its selector, so a shared instance is charged the mux it really pays, instead of a full word-wide mux level for every distinct constant | [patch](gen-091.patch) |
| 92 | reject | 0.557 | `s1` | module_allocation identifies a functional unit by its operation and its precision alone, so operations that differ only in the value of a constant operand are one unit type the clique covering may share, instead of one type each | [patch](gen-092.patch) |
| 93 | reject | 0.576 | `m1` | binding colours a storage value into the register that already feeds the operand port the value is read on, among the registers the conflict graph allows, instead of into the smallest free colour whatever port it feeds | [patch](gen-093.patch) |
| 94 | reject | 0.557 | `m2` | function_allocation moves the burden of the instance relaxation from the price gate to the width gate, asking three independent call points in one basic block instead of two and letting the copy hold two thirds of the module room instead of half of it | [patch](gen-094.patch) |
| 95 | reject | 0.557 | `e2` | module_allocation charges a bounded multi-cycle call the delay of the callee own last control step, measured from the callee schedule, instead of the worst step spread flat over every step | [patch](gen-095.patch) |
| 96 | reject | 0.557 | `s1` | scheduling orders each shared functional unit resource sequence by criticality, the operation with the longest chain still to run after it going first, instead of ordering two operations neither of which reaches the other by their vertex descriptor | [patch](gen-096.patch) |
| 97 | reject | – | `e2` | function_allocation states an instance budget for every parameterized unit of the design, the number of statements it holds, instead of leaving the whole datapath with no budget at all | [patch](gen-097.patch) |
| 98 | reject | 0.753 | `m1` | module_allocation lets a function that is instantiated as a module inside another one hold only three quarters of a control step, and charges its caller that step back in the caller own units, instead of letting a callee fill the whole clock budget and then charging the caller the full step it filled | [patch](gen-098.patch) |
| 99 | reject | 0.557 | `m2` | scheduling charges the resource derating once in the movability test, keeping only the margin the derated period does not already withhold, instead of quantizing against the derated period and then subtracting a margin that contains that same derating again | [patch](gen-099.patch) |
| 100 | reject | 0.557 | `e2` | binding charges the small unit sharing gate one mux per input port that carries a variable, instead of a single mux whatever the unit reads | [patch](gen-100.patch) |
