# Code diff trace of `deriche`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_11:1",
  "clock_scale": 1.3,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": true,
  "hls_div": "nr1",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": true,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "no",
  "rom_duplication": false,
  "scheduler": "list1",
  "shared_input_registers": false,
  "timing_model": "EC"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.712 | `i1` | function_allocation: a wildcard function constraint gives a cheap callee two instances instead of one | [patch](gen-001.patch) |
| 2 | reject | 0.598 | `i1` | module allocation charges the operand muxes of every data input port before it calls a unit worth sharing | [patch](gen-002.patch) |
| 3 | reject | 0.596 | `i1` | list1 falls back to the height of an operation, in execution time, when the constraints file names no priority | [patch](gen-003.patch) |
| 4 | reject | 0.593 | `i1` | chordal register coloring picks the free register a value has the most affinity with instead of the lowest numbered one | [patch](gen-004.patch) |
| 5 | reject | 0.593 | `m1` | module binding weighs a share against the mux tree the shared instance will really carry, not against one two-to-one mux | [patch](gen-005.patch) |
| 6 | accept | 0.577 | `m2` | the list scheduler packs a control step against its own budget, five percent above the clock period, instead of against the period itself | [patch](gen-006.patch) |
| 7 | reject | 0.623 | `e2` | chordal register coloring discounts the affinity of a register by the height, in execution time, of the value it would hold | [patch](gen-007.patch) |
| 8 | reject | 0.602 | `s1` | a called leaf function gets two instances in the one caller that calls it most, instead of one everywhere | [patch](gen-008.patch) |
| 9 | accept | 0.555 | `m1` | the computed list priority charges each operation for its slack, so the height of an off-critical subtree no longer outranks the longest path of the region | [patch](gen-009.patch) |
| 10 | reject | 0.561 | `m2` | module binding gets the whole scheduled clock period, plus a tenth, as its budget for sharing a functional unit, instead of ninety-seven percent of it | [patch](gen-010.patch) |
| 11 | reject | 0.677 | `e2` | a called function is shared through a proxy only when the module copies it saves pay for the interconnect its call points install | [patch](gen-011.patch) |
| 12 | reject | 0.561 | `s1` | the controller delay is charged for the control fan-out of the units the datapath allocates, not for the number of FSM states alone | [patch](gen-012.patch) |
| 13 | reject | 0.638 | `m1` | chordal register coloring binds a value to the least loaded free register instead of the lowest numbered one | [patch](gen-013.patch) |
| 14 | reject | 0.564 | `m2` | a shared function is placed in the lowest caller that is itself instantiated once, because one caller instance builds one callee instance however many call points it has | [patch](gen-014.patch) |
| 15 | reject | 0.573 | `e2` | module allocation credits the sharing value of a functional unit with the control fan-out the datapath already drives, so the small units of a wide function stop being refused a share | [patch](gen-015.patch) |
| 16 | reject | 0.555 | `s1` | the computed list priority is quantized to whole control steps, so two operations less than a step apart in criticality keep the stock name order | [patch](gen-016.patch) |
| 17 | accept | 0.543 | `m1` | a called function whose call points concentrate in one caller's loop leaves the proxy share and that caller gets two private instances of it | [patch](gen-017.patch) |
| 18 | reject | 0.559 | `m2` | the control fan-out band of the controller delay is tuned below one, so the charge is a discount on the state-count delay instead of a surcharge on it | [patch](gen-018.patch) |
| 19 | reject | 2.66 | `e2` | an operation whose slack is at least a quarter of the longest path of the region may start a control step but may not chain into one | [patch](gen-019.patch) |
| 20 | reject | 0.548 | `s1` | the mux tree orders its sources by how many state transfers each carries, so the busiest source of every pair becomes the default input and needs no selector decode | [patch](gen-020.patch) |
| 21 | reject | 0.580 | `e1` | the delay model takes a chaining correction off every ordinary datapath unit, the larger of a share of the operation own delay and one mux level of the operand width | [patch](gen-021.patch) |
| 22 | reject | 2.43 | `m1` | the list scheduler refuses to chain across an edge whose producer has more than one data consumer, so a chained wire is admitted only where it replaces the storage the value would otherwise need | [patch](gen-022.patch) |
| 23 | reject | 0.580 | `m2` | module binding credits every operation with fifteen percent of the scheduling clock budget as slack instead of discounting it three percent, so the slack test that refuses a compatibility edge has something to spend | [patch](gen-023.patch) |
| 24 | reject | 0.600 | `e2` | the shared functions are ranked by how many of their call points sit inside one single loop and the busiest leave the proxy share, busiest first, until a global budget of module copies is spent | [patch](gen-024.patch) |
| 25 | reject | – | `s1` | the list scheduler caps how many operations of one functional unit type may start in one control step, and every refusal is paid out of that operation own ASAP/ALAP mobility | [patch](gen-025.patch) |
| 26 | reject | 0.577 | `m1` | the affinity register choice caps how many distinct producers one register input mux may collect, at four, and admits a value whose producer is already there for free | [patch](gen-026.patch) |
| 27 | reject | 0.549 | `m2` | the dominator allocation charges one calling instance with one instance of a callee, not one per call point, so a shared function is no longer pushed above the caller that owns it | [patch](gen-027.patch) |
| 28 | reject | 0.553 | `e2` | the module allocator charges a multiplexer tree the select path of the levels a source is the decoded input at, half of them, not of every level it crosses | [patch](gen-028.patch) |
| 29 | reject | 0.559 | `s1` | module binding reads the schedule in the control step length the schedule was written with, instead of rebuilding that length from the clock period | [patch](gen-029.patch) |
| 30 | reject | 0.579 | `m1` | function allocation prices sharing against the wrapper and proxies it costs, and leaves a function unshared when its body is cheaper to duplicate than to proxy | [patch](gen-030.patch) |
| 31 | reject | 0.580 | `m2` | the chaining correction is a fixed credit per operation boundary, three mux levels of the operand width, instead of a share of the unit's own delay | [patch](gen-031.patch) |
| 32 | reject | 0.580 | `e2` | the list scheduler ranks the ready operations of equal priority by how many data transfers each one feeds, busiest first, instead of by operation name | [patch](gen-032.patch) |
| 33 | reject | 0.713 | `s1` | function allocation refuses to share a function whose busiest caller issues it four or more times and which has at most two users, so that unit goes back to an unconstrained instance count | [patch](gen-033.patch) |
| 34 | reject | 0.546 | `e1` | module allocation charges a unit the sharing value its operand mux is worth where that mux is walked, so a unit used inside a loop body must be worth proportionally more before the covering may merge its operations | [patch](gen-034.patch) |
| 35 | reject | 0.605 | `m1` | the list scheduler issues the operations lying on a loop-carried dependence cycle before every other ready operation of the same functional unit type | [patch](gen-035.patch) |
| 36 | reject | 0.599 | `m2` | the affinity register choice is indifferent at compatibility weight 3 instead of 1, so a member that only crowds a register input mux subtracts from its affinity | [patch](gen-036.patch) |
| 37 | reject | 0.557 | `e2` | a path through a mux tree is charged the select path of one crossing and the one bit data ride of the other levels, instead of the full width select path of every level | [patch](gen-037.patch) |
| 38 | reject | 0.574 | `s1` | the list scheduler's fixed priority is a liveness objective, so an operation that ends a value's life leaves the ready list before one that starts a new one | [patch](gen-038.patch) |
| 39 | reject | 0.568 | `m1` | the busiest-input-is-the-default rule is applied at every multiplexer of the tree, not only at the pairs the sorted source list forms | [patch](gen-039.patch) |
| 40 | accept | 0.539 | `m2` | one calling instance is charged with at most one instance of a callee, so a function whose callers all sit inside one singly instantiated scope is allocated in that scope instead of the top | [patch](gen-040.patch) |
| 41 | reject | 0.548 | `e2` | the computed list priority charges an operation for the queue at its functional unit, call points over instances, so the height stops crediting a parallelism the shared units do not have | [patch](gen-041.patch) |
| 42 | reject | 0.569 | `s1` | a source is ordered in the mux tree by how many distinct FSM states its transfers leave from, not by how many transfers it carries | [patch](gen-042.patch) |
| 43 | reject | 0.650 | `m1` | a called function is shared only when it holds enough operations to be worth the proxy plumbing, so the smallest soft-float operator is replicated per caller instead | [patch](gen-043.patch) |
| 44 | reject | 0.556 | `m2` | a call to a shared function is charged four fifths of the control step instead of the whole of it, so the operations around a call may be chained into the step the call ends in | [patch](gen-044.patch) |
| 45 | reject | 0.567 | `e2` | the sources of a multiplexer tree are ordered by their share of the port traffic, and that order outranks the register before non-register partition by a credit that rises with the width of the port | [patch](gen-045.patch) |
| 46 | reject | 0.542 | `s1` | a callee with one calling function is never proxied, wherever the dominator walk allocated it, so it becomes a plain submodule of its caller | [patch](gen-046.patch) |
| 47 | reject | 0.546 | `e1` | the module binding slack test is charged the operand multiplexer tree of the shared instance, one input per candidate operation, instead of the two-to-one multiplexer of a single pair | [patch](gen-047.patch) |
| 48 | reject | 0.598 | `m1` | the fixed list priority charges each operation for the change it makes to the number of live scalar values, so the operations that free registers leave the ready queue first | [patch](gen-048.patch) |
| 49 | reject | 0.592 | `m2` | a callee with fewer than two distinct calling functions is left a plain submodule of its caller instead of a shared module reached through a proxy | [patch](gen-049.patch) |
| 50 | reject | 0.593 | `e2` | the module allocator charges every multiplexer selector the state register decode that drives it, on top of the cell it switches | [patch](gen-050.patch) |
| 51 | reject | 0.657 | `s1` | the list scheduler charges the controller state decode once at the head of every chain it packs into a control step | [patch](gen-051.patch) |
| 52 | reject | 0.559 | `e2` | one clustered operation is credited with at most one instance of a consumer functional unit, however many edges reach it, so the sharing credit counts shared consumers and not uses | [patch](gen-052.patch) |
| 53 | reject | 0.896 | `m1` | the connection time model charges the output multiplexer of a unit that carries no instance limit, instead of charging it only for a unit whose instances are capped | [patch](gen-053.patch) |
| 54 | reject | 0.559 | `m2` | the computed list priority is resolved at one control step instead of a thousandth of one, so the height no longer re-orders operations that sit inside one step | [patch](gen-054.patch) |
| 55 | reject | 0.569 | `e2` | the width of a selector decode is measured in distinct source states instead of data transfers, so a source that leaves one state many times is no longer charged many times for it | [patch](gen-055.patch) |
| 56 | reject | 0.561 | `s1` | the callees one loop calls leave the proxy share as a whole set, each with the instances its own call points in that loop need, under a budget counted in module copies | [patch](gen-056.patch) |
| 57 | reject | 0.558 | `m1` | the control step is spent on the longest path first, by serving the functional unit types in the order of the criticality of the operation each is about to issue | [patch](gen-057.patch) |
| 58 | reject | 0.564 | `m2` | the register before non-register partition of the sources of a multiplexer tree is tuned to zero strength, so the share of the port traffic orders the sources at every port width | [patch](gen-058.patch) |
| 59 | reject | 0.674 | `e2` | the busiest callee, by its share of the direct call points, keeps a private instance in each of its callers instead of one shared instance reached through proxies | [patch](gen-059.patch) |
| 60 | reject | 0.564 | `s1` | a share is priced for the select path of the multiplexer it installs as well as for its area, so the wide units whose share puts a wide selector on the controller to register path keep private instances | [patch](gen-060.patch) |
| 61 | reject | 0.549 | `m1` | the affinity register choice prefers a free register that already carries the source of the value being placed, and falls back to affinity when no free register carries it | [patch](gen-061.patch) |
| 62 | reject | 0.549 | `m2` | the dominator allocation lets a caller reached from two call graph edges hold its own callees, instead of handing them to its immediate dominator one level up | [patch](gen-062.patch) |
| 63 | reject | 0.582 | `e2` | a chained connection is charged the data ride of the multiplexer tree it crosses instead of the select path of every level, while the binder keeps the full structural charge | [patch](gen-063.patch) |
| 64 | reject | – | `s1` | an operation chained behind work already placed in a control step is given back a quarter of what that chain was charged inside the step, instead of every step getting the same flat relaxation | [patch](gen-064.patch) |
| 65 | reject | 0.566 | `e1` | the proxy share is priced in both currencies it is paid in, the plumbing it installs and the single instance it pins, so a callee whose callers sit in one singly instantiated scope is lowered into it and a callee one caller drives from inside a loop leaves the share | [patch](gen-065.patch) |
| 66 | reject | 0.568 | `m1` | the memory port multiplexer charged to every edge that ends in a load or a store is bounded by the ceiling the load side of the same function already applies to its own copy of that estimate | [patch](gen-066.patch) |
| 67 | reject | 0.563 | `m2` | the computed list priority discounts the height it inherits from a successor by a fifth per step, so an operation is ranked by the work hanging immediately below it instead of by its distance from the sink | [patch](gen-067.patch) |
| 68 | reject | 0.567 | `e2` | a multiplexer input is weighed by the number of distinct FSM states its transfers leave from, not by the number of transfers | [patch](gen-068.patch) |
| 69 | reject | 0.568 | `s1` | a multiplexer tree is charged the controller decode of its selectors on top of the data ride through its levels | [patch](gen-069.patch) |
| 70 | reject | 0.546 | `e2` | among the ready operations whose height ties within a tenth of a control step, list1 issues first the one that is the last unscheduled reader of its operands | [patch](gen-070.patch) |
| 71 | reject | 0.595 | `m1` | the chordal register binder picks among the free registers the one that already carries the producer of the value, and otherwise the one carrying the fewest distinct producers, instead of the smallest free index | [patch](gen-071.patch) |
| 72 | reject | 0.558 | `m2` | the dominator allocation charges one calling instance with one instance of a callee, not one per call point, so the instance estimate counts units and not call sites | [patch](gen-072.patch) |
| 73 | reject | 0.546 | `e2` | among the ready operations whose height ties within a tenth of a control step, list1 issues first the one that reads the most operands the control step being filled already reads | [patch](gen-073.patch) |
| 74 | reject | 0.556 | `s1` | the chordal register binder spends its choice among the registers already open on the storage value affinity it already carries, and opens a new register only when every open one conflicts | [patch](gen-074.patch) |
| 75 | reject | 0.564 | `m1` | a function with exactly one calling function is never shared, so it stays a plain submodule of that caller wherever the instance estimate put it | [patch](gen-075.patch) |
| 76 | reject | 0.556 | `m2` | the controller delay is priced on the basic block scale whichever state count it has, so the state count the FSM reports is normalized by 200 and not by 1000 | [patch](gen-076.patch) |
| 77 | reject | 0.598 | `e2` | the chordal register binder keeps only the merges that add no multiplexer input, and sends every other value to the register with the fewest distinct sources so that no one input tree is deepened twice | [patch](gen-077.patch) |
| 78 | reject | 0.562 | `s1` | a shared function is allocated at the shallowest legal scope, the top of its allocation thread, instead of the deepest one the instance estimate allows | [patch](gen-078.patch) |
| 79 | reject | 0.598 | `m1` | the connection model saturates the multiplexer tree into a memory port the same way it already saturates the tree out of it, instead of trusting the static reference count on the address side only | [patch](gen-079.patch) |
| 80 | reject | 0.598 | `m2` | the list1 ready list tie band narrows from a tenth of a control step to a fortieth, so the retire-first key spends only the heights that are equal up to one gate | [patch](gen-080.patch) |
| 81 | reject | 0.589 | `e2` | the dominator allocation leaves unshared the one called function that carries the most call points and gets nearly all of them from a single caller | [patch](gen-081.patch) |
| 82 | reject | 0.633 | `s1` | the connection model charges the multiplexer tree of a shared functional unit on whichever end of the edge is shared, not on the producer alone | [patch](gen-082.patch) |
| 83 | reject | 0.546 | `e1` | the empty fixed priority of list1 is filled with the loop-weighted demand that an operation and its direct successors press on the functional unit instances the hardware really has | [patch](gen-083.patch) |
| 84 | reject | 0.557 | `e2` | multiplexers asserted on the same state transitions share one selector port, instead of each multiplexer owning a decode of its own | [patch](gen-084.patch) |
| 85 | reject | 0.553 | `m1` | the connection time of an edge that crosses a controller-selected multiplexer carries the controller decode that drives the select, once per connection, instead of the multiplexer cell alone | [patch](gen-085.patch) |
| 86 | reject | 0.557 | `m2` | the computed list priority resolves heights to a tenth of a control step instead of a thousandth, so operations the schedule cannot separate keep the stock order | [patch](gen-086.patch) |
| 87 | reject | 0.556 | `e2` | a multiplexer selector is asserted on the transitions out of a state on which the multiplexer output is not read, so the controller folds the state into the present_state default instead of decoding the next state condition | [patch](gen-087.patch) |
| 88 | reject | 0.550 | `s1` | a function the allocator will share is counted as the one copy it becomes, instead of as one copy per call point of every caller | [patch](gen-088.patch) |
| 89 | reject | 0.556 | `m1` | among the ready operations of one functional unit whose height ties, list1 issues first the one that reads no value produced in the control step being filled | [patch](gen-089.patch) |
| 90 | reject | 0.556 | `m2` | a unit is small, and so refused every share that costs a multiplexer, up to four multiplexers of its own area instead of two | [patch](gen-090.patch) |
| 91 | reject | 0.557 | `e2` | a function with exactly one user is skipped by the sharing analysis whatever scope the dominator climb put it in, because one reader means one instance and the wrapper, the proxy and the one-instance constraint are plumbing for nobody | [patch](gen-091.patch) |
| 92 | reject | 0.556 | `s1` | the reader of a synchronous memory is charged the fanout of the port output, not the port input multiplexer, which the edge into the memory operation already pays | [patch](gen-092.patch) |
| 93 | reject | 0.556 | `m1` | a mux source is charged one decode term for every FSM state whose whole fan-out its transfers drive and one further term for every outgoing transition of a shared state it leaves to the other sources | [patch](gen-093.patch) |
| 94 | reject | 0.560 | `m2` | the dominator climb stops at the first scope whose instance estimate is within sixteen, instead of demanding exactly one | [patch](gen-094.patch) |
| 95 | reject | 0.569 | `e2` | the module allocator charges the normalized area of a unit for the register-side multiplexers a share installs, not for the input one alone | [patch](gen-095.patch) |
| 96 | reject | 0.569 | `s1` | the list scheduler charges the controller select on the write path of a result that reaches its output multiplexer before present_state has been decoded | [patch](gen-096.patch) |
| 97 | reject | 0.561 | `e2` | a called function with a single direct user and no indirect call is allocated in that user, so a share with one last user is retired instead of climbing the dominator tree | [patch](gen-097.patch) |
| 98 | reject | 0.556 | `m1` | every level of a multiplexer tree below the top one is charged a share of the controller decode that drives its selectors | [patch](gen-098.patch) |
| 99 | reject | 0.556 | `m2` | the computed list priority charges a multi-cycle operation its execution time, not the whole control steps it occupies | [patch](gen-099.patch) |
| 100 | reject | 0.559 | `e2` | the partner of a mux source is the one among its decode-term ties whose transfers add the fewest new decode terms to the pair, so the selector above the pair decodes a union and not a sum | [patch](gen-100.patch) |
