# Code diff trace of `heat-3d`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 1.15,
  "constdiv_lowering_mode": "linarch",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "nr1",
  "hls_fpdiv": "G",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "WEIGHTED_COLORING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O1",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "no",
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
| 1 | accept | 0.680 | `i1` | function_allocation: a wildcard function constraint scales a leaf callee instance budget with its static reuse instead of pinning every callee to one instance | [patch](gen-001.patch) |
| 2 | reject | 0.670 | `i1` | module allocation drops the constant from a functional unit key when the unit is large next to the mux that would feed that constant, so binding may share operations differing only in their constant | [patch](gen-002.patch) |
| 3 | accept | 0.644 | `i1` | ALAP_fast walks the real successors, so the list scheduler priority is true least-slack-first | [patch](gen-003.patch) |
| 4 | reject | 0.699 | `i1` | chordal register allocation picks which values share a register by datapath affinity, inside the register count the stock coloring already reached | [patch](gen-004.patch) |
| 5 | reject | 0.630 | `m1` | a function module added to the work library is credited with the area its own binding allocated, not a fixed 2000 | [patch](gen-005.patch) |
| 6 | reject | 0.630 | `m2` | the list priority weighs the remaining height twice the spent depth, which on this design only permutes three call sites | [patch](gen-006.patch) |
| 7 | reject | 0.630 | `e2` | module binding scales the small-resource sharing veto by the number of multiplexers the candidate pair really adds, so a pair differing on two ports must sit on a unit twice as large to keep its compatibility edge | [patch](gen-007.patch) |
| 8 | accept | 0.605 | `s1` | the wildcard function constraint grants a leaf callee a second instance only where its calls sit in one basic block, so replication is bought where it can overlap and nowhere else | [patch](gen-008.patch) |
| 9 | reject | 0.605 | `m1` | the list scheduler serves the unit type holding the most critical ready operation, so least-slack-first orders the whole control step and not just each queue | [patch](gen-009.patch) |
| 10 | accept | 0.600 | `m2` | the chordal register allocator numbers the conflict graph by label cardinality, the maximum cardinality search it is named after, instead of by lexicographic rank | [patch](gen-010.patch) |
| 11 | reject | 0.605 | `e2` | the blanket instance budget is the latency the calls in a basic block must absorb over the memory window of that block, not one module per three call points | [patch](gen-011.patch) |
| 12 | reject | 0.605 | `s1` | a call is credited the delay the callee own scheduling measured, the clock budget less its minimum slack, instead of the whole clock period | [patch](gen-012.patch) |
| 13 | reject | 0.600 | `m1` | chordal register allocation gives every storage value the free register whose input multiplexer carries the fewest distinct producers, and one already carrying its producer first | [patch](gen-013.patch) |
| 14 | reject | 0.649 | `m2` | the wildcard function budget grants a leaf callee its second instance as soon as two of its calls can overlap, not three | [patch](gen-014.patch) |
| 15 | reject | 0.535 | `e2` | an unconstrained bambu-generated multi-cycle unit is budgeted at the instances its own latency lets the schedule keep busy, ceil(operations / latency), instead of at infinity | [patch](gen-015.patch) |
| 16 | reject | 1.34 | `s1` | a memory read with slack left is issued just in time instead of as early as a memory port is free | [patch](gen-016.patch) |
| 17 | reject | 0.564 | `m1` | a replicable leaf callee is budgeted at the instances needed to issue its overlapping calls inside the memory window of the block that holds them, with the price of one call point read off the callee body size instead of a constant | [patch](gen-017.patch) |
| 18 | reject | – | `m2` | a call to a bambu-generated module is credited half of one control step of combinational delay instead of the whole step | [patch](gen-018.patch) |
| 19 | reject | 0.521 | `e2` | the control step serves the ready unit whose least-slack operation carries the most schedule still owed, instead of the unit with the shortest worst-case execution time and the smallest area | [patch](gen-019.patch) |
| 20 | reject | 0.545 | `s1` | the chordal register allocator colours a storage value into the free register that already holds a value from the same producer, instead of into the smallest free colour | [patch](gen-020.patch) |
| 21 | reject | 0.684 | `e1` | the instance budget of a multi-cycle shared unit is read off the work it owes the busiest basic block, one instance per two owed operations, instead of the blanket count the function constraint gave it | [patch](gen-021.patch) |
| 22 | reject | 0.521 | `m1` | a control step budgets the memory accesses in flight in it by the ports the memory unit really has, instead of admitting one and failing the attempt on the second | [patch](gen-022.patch) |
| 23 | reject | 0.521 | `m2` | the multiplexer tree gives its shallowest level to the latest arriving source, three arrival classes instead of two, and is provably inert on a design whose multiplexed inputs are only registers and functional units | [patch](gen-023.patch) |
| 24 | reject | – | `e2` | the calls queueing on a replicated leaf callee are partitioned over its copies at function allocation by the values they share, instead of being left to the clique covering in module binding | [patch](gen-024.patch) |
| 25 | reject | 0.521 | `s1` | a pipelined control step whose modulo phase is the one the loop branch must occupy carries no multi-cycle start while that branch is unscheduled | [patch](gen-025.patch) |
| 26 | reject | 0.656 | `e2` | the chordal register allocator asks the storage value compatibility weight which register to share, instead of always taking the lowest free colour | [patch](gen-026.patch) |
| 27 | reject | 0.525 | `m1` | the instance budget is capped by the width of the dependence order over a callee call points in one basic block, the calls that can be in flight at once, instead of by the constant two | [patch](gen-027.patch) |
| 28 | reject | 0.525 | `m2` | the small-unit test that deletes a compatibility edge measures a unit against the multiplexers a share of it really adds, one per data input port, instead of against a single multiplexer | [patch](gen-028.patch) |
| 29 | reject | 0.622 | `e2` | the chordal register allocator breaks a tie between equally compatible free registers by the input multiplexer width each already carries, instead of by the smallest colour index | [patch](gen-029.patch) |
| 30 | reject | 0.574 | `s1` | a budgeted leaf callee gets its own clock budget stretched by its issue demand over the smallest demand among the budgeted callees, so it chains more logic per internal step instead of being given another instance | [patch](gen-030.patch) |
| 31 | reject | 0.531 | `e2` | a call to a bounded module is charged, in its last control step, the depth that module own scheduling measured for its own last control step, instead of a whole clock period | [patch](gen-031.patch) |
| 32 | reject | 0.694 | `e1` | the list scheduler orders two operations of equal mobility by the registers their placement costs, instead of by their names | [patch](gen-032.patch) |
| 33 | reject | 0.531 | `m1` | a round of leaf replication is bought only when the share of the throughput bound it removes is larger than the share of hardware it adds, instead of one instance per three call points up to a cap of two | [patch](gen-033.patch) |
| 34 | reject | 0.625 | `m2` | chaining an operation behind a store, an unbounded call or a multi-referenced load is charged two setup-hold times instead of nothing, the connection offset default this device never declares | [patch](gen-034.patch) |
| 35 | reject | 0.531 | `e2` | the dynamic-mobility priority expresses slack in the same unit as its own aging term, so one control step of waiting consumes one control step of slack instead of outranking every amount of it | [patch](gen-035.patch) |
| 36 | reject | 0.518 | `s1` | a datapath multiplexer declares its selector for the side carrying the fewer transitions, so the controller decodes the lighter of the two inputs instead of whichever one the allocation queue put first | [patch](gen-036.patch) |
| 37 | reject | 0.518 | `m1` | a load result is charged the multiplexer tree of the channels the memory really has, instead of the tree of every load that shares a channel | [patch](gen-037.patch) |
| 38 | reject | 0.524 | `m2` | the list priority is measured at a quarter of a clock period per operation instead of a thousandth, so four chained operations move the mobility instead of none of them | [patch](gen-038.patch) |
| 39 | reject | 0.529 | `e2` | the level a source is given in a port multiplexer tree is ordered, inside its arrival class, by the transitions it really carries, so the heaviest controller decode sits in the multiplexer nearest the port | [patch](gen-039.patch) |
| 40 | reject | – | `s1` | which copy of a replicated callee each call queues on is decided at function allocation by the sources the call reads from, instead of being left to the clique covering | [patch](gen-040.patch) |
| 41 | reject | 0.637 | `e2` | the reverse ALAP path charges the serialization of successors that must share one functional unit, so mobility carries resource pressure as well as depth | [patch](gen-041.patch) |
| 42 | reject | 0.532 | `m1` | the chordal register allocator takes, among the registers no conflicting value holds, the one already written by the same functional unit instance, instead of the first one | [patch](gen-042.patch) |
| 43 | reject | 0.531 | `m2` | the blanket instance budget counts from the one instance every callee needs anyway, so a replicable leaf buys its second module at the group size that was measured instead of at twice it | [patch](gen-043.patch) |
| 44 | reject | 0.524 | `e2` | a result on a constrained unit is charged the select tree over the instances the unit really has, instead of the tree over every operation that shares one | [patch](gen-044.patch) |
| 45 | reject | 0.518 | `s1` | the operations the clique cover piles onto one instance are spread over the instances the cover has already decided to build, by the states the controller really owes each of them | [patch](gen-045.patch) |
| 46 | reject | 0.580 | `e1` | the blanket instance budget is handed out one module at a time to whichever callee is strictly the busiest per module it already holds, and stops when no callee is, instead of being written as one instance for every callee in call-graph walk order | [patch](gen-046.patch) |
| 47 | reject | 0.580 | `m1` | a multiplexer is charged the bits the value crossing it really has, taking the library cell area per bit, instead of the bits of the next power-of-two cell the standard library happens to hold | [patch](gen-047.patch) |
| 48 | reject | 0.580 | `m2` | a constrained unit is charged the rows of the modulo reservation table its operations really hold, the cycle latency of each or the initiation time of a pipelined one, instead of one row per operation | [patch](gen-048.patch) |
| 49 | reject | 0.814 | `e2` | the callees tied at the top of a level queue are handed no count at all, their instance bound released instead of being written a number the hand-out can no longer defend | [patch](gen-049.patch) |
| 50 | reject | 0.546 | `s1` | the input selection of a constrained functional unit is charged to the link that enters it, where the multiplexer stands between the register and the unit, instead of to the link that leaves it, where the netlist has no multiplexer at all | [patch](gen-050.patch) |
| 51 | reject | 0.531 | `e2` | an II attempt raises a loop-carried PHI hold to the next stage boundary instead of abandoning the II the second time that PHI fails | [patch](gen-051.patch) |
| 52 | accept | 0.493 | `m1` | the chordal register allocator colours a storage value into the free register already read at the most of the functional unit input ports this value is read at, instead of into the smallest free colour | [patch](gen-052.patch) |
| 53 | reject | 0.531 | `m2` | a functional unit is priced against the 3-to-1 multiplexer tree a clique cover really builds instead of the 2-to-1 multiplexer a single pair of operations would need | [patch](gen-053.patch) |
| 54 | reject | 0.531 | `e2` | an II attempt holds a loop-carried PHI at the control step the violated feedback pair really owes instead of at the next stage boundary above its own latest step | [patch](gen-054.patch) |
| 55 | reject | 0.527 | `s1` | the operands of a commutative operation are exchanged into the input ports of its shared instance that already carry them, instead of operand 0 always going to port 0 | [patch](gen-055.patch) |
| 56 | reject | 0.493 | `m1` | a leaf callee that touches memory is replicable up to the channels behind that memory, instead of being pinned to one instance because it touches memory at all | [patch](gen-056.patch) |
| 57 | reject | 0.493 | `m2` | a chaining boundary is charged half of the whole-controller decode estimate, instead of all of it once in the starting time and again in the external multi-cycle chaining test | [patch](gen-057.patch) |
| 58 | reject | 0.493 | `e2` | the chordal register colour key weights each shared functional unit input port by the data transfers the value carries at it, so a merge is priced by the decode terms it removes instead of by the count of ports it touches | [patch](gen-058.patch) |
| 59 | reject | 0.493 | `s1` | the blanket instance budget relieves the callee whose issue queue is the strict maximum in the block that holds the calls, and stops when two callees tie at the top, instead of pricing every call point at a constant and capping at two | [patch](gen-059.patch) |
| 60 | reject | 0.637 | `e2` | a shift by a constant amount is credited the delay the model already gives it where no unit is allocated, zero, instead of the delay of a barrel shifter | [patch](gen-060.patch) |
| 61 | reject | 0.493 | `m1` | the chordal register colour key prices each multiplexer input a merge would add by the sources its port already has, so an input that would open a whole new tree outranks two that would only widen trees the ports already pay for | [patch](gen-061.patch) |
| 62 | reject | 0.507 | `m2` | the blanket instance budget gives a replicable leaf one module per two overlapping call points, rounded up, and stops at three, instead of one per three call points stopping at two | [patch](gen-062.patch) |
| 63 | reject | 0.493 | `e2` | a store blocks the control step it ends in only for a successor that accesses the memory, instead of for every successor whatever it is | [patch](gen-063.patch) |
| 64 | reject | 0.508 | `s1` | a zero-delay unconstrained operation is left in the control step before its earliest consumer, instead of in the earliest step its own inputs allow | [patch](gen-064.patch) |
| 65 | reject | 0.594 | `e1` | a leaf callee instance budget counts the calls that are simultaneously ready, the width of its dependence front on the data flow graph, instead of the static call points in a basic block | [patch](gen-065.patch) |
| 66 | reject | 0.531 | `e2` | a share of a functional unit is charged the one multiplexer bit slice it adds to the operand path, instead of the full-width multiplexer cell whose select tree the step already pays for | [patch](gen-066.patch) |
| 67 | reject | 0.493 | `m1` | a pipelined attempt is first given only the instances of each unit its II needs, and every instance allocation gives it only when that attempt fails | [patch](gen-067.patch) |
| 68 | reject | 0.493 | `m2` | the module binder picks which of its ten candidate bindings to keep with a multiplexer charged four units of estimated area per unit it estimates, instead of one, because a multiplexer also buys the selector and the controller decode that set the achieved period | [patch](gen-068.patch) |
| 69 | reject | 0.543 | `e2` | the carry connection charge is paid only where a carry really crosses the edge, a result wider than one bit into a consumer that starts a chain of its own, instead of on every edge out of any carry-chain kind | [patch](gen-069.patch) |
| 70 | reject | 0.493 | `s1` | a refusal that only the modulo retry own hold caused is not charged against the II attempt infeasibility budget, and every way out of an attempt names itself in the log | [patch](gen-070.patch) |
| 71 | reject | 0.516 | `m1` | the multiplexer tree at a functional unit input port orders its leaves by the controller decode each one owes as a selected side, instead of by the two class register first arrival rule | [patch](gen-071.patch) |
| 72 | reject | 0.493 | `m2` | the blanket instance budget rounds its division up once the remainder reaches two thirds of an instance, instead of truncating it | [patch](gen-072.patch) |
| 73 | reject | 0.493 | `e2` | in a pipelined loop body the exit test is refused a control step only by a live unbounded operation, whose completion the controller must observe, instead of by any operation at all that crosses the step boundary | [patch](gen-073.patch) |
| 74 | reject | 0.559 | `s1` | the chordal register allocator breaks a tie in the elimination order toward the value sharing the most read-port transfers with the previous pick, so port-mates are coloured back to back, instead of toward the lowest storage value index | [patch](gen-074.patch) |
| 75 | reject | 0.531 | `e2` | the blanket instance budget grants a replicable leaf the modules its call queue needs to reach the memory floor of the block it queues in, accesses over channels, instead of one module whatever the block looks like | [patch](gen-075.patch) |
| 76 | reject | 0.531 | `e2` | a result on a constrained unit is charged the select tree over the operations of its own basic block, instead of the tree over every operation of the function that can map on the unit | [patch](gen-076.patch) |
| 77 | reject | 0.507 | `m1` | the chordal register colouring is followed by a refinement pass that moves a single storage value into another non-conflicting register whenever the move removes more functional unit input port multiplexer inputs than it adds, instead of trusting the greedy's one pass | [patch](gen-077.patch) |
| 78 | reject | 0.493 | `m2` | the blanket instance budget divides the overlapping call points by two with truncation and a cap of two, so a helper earns a further module only once its calls fill one whole, instead of rounding the division up and capping at three | [patch](gen-078.patch) |
| 79 | reject | 0.507 | `e2` | the carry connection charge out of an add, a comparator or a gep is priced by the meaningful bits of its result instead of flat at 0.6 setup-hold times on every such edge | [patch](gen-079.patch) |
| 80 | reject | 0.507 | `s1` | a unit whose modulo table is exactly full at this interval may start only the operations per control step that it sustains, instead of as many as it has instances standing idle | [patch](gen-080.patch) |
| 81 | reject | 0.580 | `e1` | a copy of a shared callee is bought while it removes a whole level from the multiplexer tree that selects its operand sources, capped by the ready front that can keep the copy busy, instead of every callee being pinned to one instance | [patch](gen-081.patch) |
| 82 | reject | 0.529 | `e2` | the carry connection charge out of an add, a comparator or a gep is priced by the meaningful bits of its result over the width its type declares, instead of flat at 0.6 setup-hold times on every such edge | [patch](gen-082.patch) |
| 83 | reject | 0.543 | `m1` | the list scheduler ranks the producer of a loop-carried value, and its ancestors in the block, above every other operation of a pipelined basic block, instead of by a mobility that cannot see the feedback edge | [patch](gen-083.patch) |
| 84 | reject | 0.543 | `m2` | the chordal register colour price weights every read port by its data width as well as by the transfers it carries | [patch](gen-084.patch) |
| 85 | reject | 0.543 | `e2` | the module binding share price asks the operand ports of the unit, one multiplexer per port a share really has to multiplex and none for a port the characterizing constant wires shut, instead of the two ports a binary unit is assumed to have | [patch](gen-085.patch) |
| 86 | reject | 0.543 | `s1` | an II attempt is abandoned on control steps that placed nothing instead of on how many times one blocked operation was looked at, and it reports which of its nine clears fired | [patch](gen-086.patch) |
| 87 | reject | 0.531 | `e2` | a candidate functional unit share is charged, in the control step of each of its two operations, the input multiplexer the share inserts, instead of the whole duration of the other operation | [patch](gen-087.patch) |
| 88 | reject | 0.493 | `e2` | the blanket instance budget caps a replicable leaf at the number of its call points in one basic block that no data dependence orders, instead of trusting the count of co-located call points however those calls chain | [patch](gen-088.patch) |
| 89 | reject | 0.531 | `e2` | a load is issued at the latest control step its own consumers allow, with the cell it takes in the modulo reservation table rebooked, instead of in the earliest step its address allows | [patch](gen-089.patch) |
| 90 | reject | 0.509 | `m1` | every 2:1 multiplexer decodes the lighter of its two sides, so the state decode pays one term per data transfer of the smaller input instead of per transfer of whichever input the allocation queue happened to put first | [patch](gen-090.patch) |
| 91 | reject | 0.570 | `m2` | the blanket instance budget grants a replicable leaf one module per call point in a block, capped at two and at the calls no data dependence orders, instead of one module per three call points | [patch](gen-091.patch) |
| 92 | reject | 0.493 | `e2` | the memory port multiplexer delay is charged only to the link that carries a value into or out of that port, instead of to every link at a load or a store whatever it carries | [patch](gen-092.patch) |
| 93 | reject | 0.537 | `s1` | the chordal register search numbers the storage values read at one functional unit input port next to each other, breaking the ties in its maximum label order by shared read port transfers instead of by the lowest vertex index | [patch](gen-093.patch) |
| 94 | reject | 0.531 | `e2` | the blanket instance budget splits every call queue of a basic block that is not shallower than the block's second-deepest queue, instead of sizing each callee's queue on its own | [patch](gen-094.patch) |
| 95 | reject | 0.553 | `m1` | the output carry connection charge is paid only where the consumer itself continues a carry chain, instead of on every edge out of an adder, a comparator or an address adder that has anything combinational after it | [patch](gen-095.patch) |
| 96 | reject | 0.596 | `m2` | the list scheduler keeps a fifth of every control step free of chained logic, instead of letting a chain run until the setup and hold time alone stops it | [patch](gen-096.patch) |
| 97 | reject | 0.493 | `e2` | the instance budget grants a replicable helper a further module only where that module strictly shortens the longest queue among the callees co-located with it, measured in calls per instance times the callee own dataflow depth, instead of handing every helper of a body the same tuned ratio of call points | [patch](gen-097.patch) |
| 98 | reject | 0.514 | `s1` | the multiplexer charge on the edge out of a constrained unit is paid only where the result really comes off a selector -- a memory, a proxy, a unit with more than one channel -- instead of on every edge out of every shared unit | [patch](gen-098.patch) |
| 99 | reject | 0.493 | `e2` | the chaining margin the scheduler keeps at the end of every control step is charged only to the operations that are not on a loop-carried dependence cycle, instead of to every operation or to none | [patch](gen-099.patch) |
| 100 | reject | 0.493 | `m1` | among the free registers tied on the read ports they already serve, the chordal allocator takes the one still free for the most of the uncoloured values that share a read port with this value, instead of the smallest colour index | [patch](gen-100.patch) |
