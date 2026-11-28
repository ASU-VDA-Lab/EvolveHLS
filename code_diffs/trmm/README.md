# Code diff trace of `trmm`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 1.616718414088906,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "as",
  "hls_fpdiv": "G",
  "inline_max_cost": 150,
  "memory_policy": "ALL_BRAM",
  "module_binding": "WEIGHTED_COLORING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "Os",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "sdc",
  "shared_input_registers": true,
  "timing_model": "EC"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.747 | `i1` | function_allocation: give a large single-caller callee one shared instance instead of leaving it unconstrained | [patch](gen-001.patch) |
| 2 | reject | 0.756 | `i1` | module_allocation: charge the sharing decision its operand mux marginal area instead of a whole mux instance | [patch](gen-002.patch) |
| 3 | reject | 0.713 | `i1` | scheduling: hold a basic block branch only for the longest path inside that block, not for paths into sibling blocks | [patch](gen-003.patch) |
| 4 | reject | 0.732 | `i1` | binding: order the register conflict graph one compatibility class at a time, over its liveness edges only | [patch](gen-004.patch) |
| 5 | reject | 0.976 | `m1` | module_allocation: charge every operation-to-operation link inside a control step one 1-bit multiplexer delay when the device declares no connection offset | [patch](gen-005.patch) |
| 6 | accept | 0.668 | `m2` | scheduling: give the SDC code-motion hoisting admission test one control step of tolerance | [patch](gen-006.patch) |
| 7 | reject | 0.688 | `e2` | binding: choose the register for each storage value by the multiplexer inputs the merge actually adds, not the lowest free one | [patch](gen-007.patch) |
| 8 | reject | 0.658 | `s1` | function_allocation: map a called function as a shared single-instance function when its one caller calls it more than once | [patch](gen-008.patch) |
| 9 | reject | – | `m1` | scheduling: offer a basic block postponed branch back to the control step that has just tried every other candidate | [patch](gen-009.patch) |
| 10 | reject | 0.658 | `m2` | binding: require a port-affinity compatibility weight, not any weight, before a storage value is moved off the lowest free register | [patch](gen-010.patch) |
| 11 | reject | 0.741 | `e2` | function_allocation: pin a called function to one instance only where the blanket wildcard constraint is load bearing, and hand every other function to the module allocator area over multiplexer area test | [patch](gen-011.patch) |
| 12 | reject | 0.680 | `s1` | module_allocation: charge the end of a chain the register write multiplexer tree the connection binder will really build, constants counted and no cap on its inputs | [patch](gen-012.patch) |
| 13 | reject | 0.658 | `m1` | binding: choose which input port each operand of a commutative operation reads, to remove multiplexer inputs in front of the shared functional units | [patch](gen-013.patch) |
| 14 | reject | 0.658 | `m2` | function_allocation: admit a callee pinned to two instances, not only one, into the dominator and proxy analysis | [patch](gen-014.patch) |
| 15 | reject | 0.658 | `e2` | module_allocation: charge a call the delay the callee own schedule measured, less the multiplexer its call sites add, instead of the whole clock budget | [patch](gen-015.patch) |
| 16 | reject | 0.658 | `s1` | scheduling: do not let two heavy arithmetic operations share a control step, whatever the chaining budget says is left | [patch](gen-016.patch) |
| 17 | reject | 0.658 | `e2` | function_allocation: pin a wildcard-constrained callee to one shared instance only where its body outweighs the interconnection sharing it costs | [patch](gen-017.patch) |
| 18 | reject | 0.658 | `e2` | module_allocation: charge a sharing one multiplexer for every operand port the shared unit reads, not one multiplexer, in the area test that decides which compatibility edges exist | [patch](gen-018.patch) |
| 19 | reject | 0.653 | `e2` | scheduling: order two operations competing for one shared functional unit by the dependence chain still ahead of each, not by the vertex the operation graph was built in | [patch](gen-019.patch) |
| 20 | reject | 0.668 | `e1` | binding: charge a pair of operations sharing one functional unit the delay of the longer of the two, at each of their own offsets, instead of one offset against the other whole chained control step | [patch](gen-020.patch) |
| 21 | reject | 0.662 | `e2` | module_allocation: give a shared memory controller only the channels this function's accesses can reach, not one per channels-number | [patch](gen-021.patch) |
| 22 | reject | 0.662 | `m1` | scheduling: spend the SDC solution's slack by moving an operation later only when that shortens the value it writes and holds no operand longer | [patch](gen-022.patch) |
| 23 | reject | 0.660 | `m2` | binding: let two operations share a module when sharing costs one new operand multiplexer, not only when it costs none | [patch](gen-023.patch) |
| 24 | reject | 0.662 | `e2` | function_allocation: keep the blanket wildcard pin on the instance count and stop it from also suppressing the dominator analysis | [patch](gen-024.patch) |
| 25 | reject | 0.662 | `s1` | scheduling: take a link out of the control step it shares with its producer whenever no basic block then covers more control steps | [patch](gen-025.patch) |
| 26 | reject | 0.662 | `e2` | binding: charge a register its write enable only where the controller does not already write it on every transition that needs its content | [patch](gen-026.patch) |
| 27 | reject | 0.662 | `m1` | function_allocation: cap a blanket wildcard constraint at the call points one basic block can offer the scheduler at once, not at one instance always | [patch](gen-027.patch) |
| 28 | reject | 0.681 | `m2` | module_allocation: price the carry connection of an arithmetic operation at nothing instead of 0.6 of a setup-hold time | [patch](gen-028.patch) |
| 29 | reject | 0.679 | `e2` | binding: take the write enable off a register only where the enable multiplexer stands alone, that is where one source drives the data input directly | [patch](gen-029.patch) |
| 30 | reject | 0.662 | `s1` | function_allocation: let a function the blanket wildcard pins to one instance still be placed by the dominator analysis, and keep the exclusion only for a pin of more than one | [patch](gen-030.patch) |
| 31 | reject | 0.668 | `e1` | module_allocation: charge a call the duration the callee's own schedule needs, measured from that schedule, instead of the whole clock budget | [patch](gen-031.patch) |
| 32 | reject | 0.679 | `m1` | scheduling: sequence two concurrent operations of one shareable unit wherever the as-soon-as-possible SDC solution leaves the control steps to pay for it | [patch](gen-032.patch) |
| 33 | reject | 0.679 | `m2` | function_allocation: draw the too-small-to-share line consistently, adding abs, __builtin_abs and __builtin_select64 to the callees the dominator analysis skips | [patch](gen-033.patch) |
| 34 | reject | 0.679 | `e2` | module_allocation: charge the carry connection only where combinational logic follows the adder, not in front of a load whose own characterization already measures its input path | [patch](gen-034.patch) |
| 35 | reject | 0.679 | `s1` | scheduling: give each loop its own chaining budget, larger with nesting depth, so the clock period buys control steps where the trip counts are | [patch](gen-035.patch) |
| 36 | reject | 0.667 | `m1` | binding: spend the sharing allowance on a pair only where the multiplexers it buys cost less area than the functional unit the share saves | [patch](gen-036.patch) |
| 37 | reject | 0.803 | `m2` | module_allocation: price a call to a function module at 0.6 of a control step's budget instead of the whole budget | [patch](gen-037.patch) |
| 38 | reject | 0.660 | `e2` | scheduling: once the SDC has settled, cut the longest combinational chain that lies inside one control step wherever the cut costs no control step | [patch](gen-038.patch) |
| 39 | reject | 0.696 | `s1` | binding: build each multiplexer tree so the source that arrives last crosses the fewest multiplexers, instead of only putting the registers deepest | [patch](gen-039.patch) |
| 40 | reject | 0.653 | `e2` | function_allocation: cap a called function at the instances one basic block of a caller can keep busy, not at a flat one | [patch](gen-040.patch) |
| 41 | reject | 0.678 | `e2` | scheduling: give a loop the whole per-step delay budget only where the whole budget buys it a control step | [patch](gen-041.patch) |
| 42 | reject | 0.671 | `m1` | binding: price the sharing allowance against the slack of the pair the merge binds, not against the cells of the unit it saves | [patch](gen-042.patch) |
| 43 | reject | 0.671 | `m2` | function_allocation: grant a called function two instances, not one, when its constraint names no count | [patch](gen-043.patch) |
| 44 | reject | 0.667 | `e2` | module_allocation: price one instance of a unit in delay as well as in cells, so a unit cheap in cells but slow is no longer refused a shared multiplexer on cell count alone | [patch](gen-044.patch) |
| 45 | reject | 0.667 | `s1` | binding: read port affinity off the operand ports of a called function module, not off a list of integer operation labels | [patch](gen-045.patch) |
| 46 | reject | 0.955 | `e1` | function_allocation: allocate a callee a constraint pins to one instance as one shared instance, decided on its call points rather than on the proxy switch, on which pass named the pin, or on how many functions call it | [patch](gen-046.patch) |
| 47 | reject | 0.667 | `m1` | module_allocation: charge the multiplexer a share would add the arrival of its select from the controller, not its own level alone | [patch](gen-047.patch) |
| 48 | reject | 0.667 | `m2` | scheduling: spend a control step only where the chained-delay estimate overflows the clock period by more than a tenth of it, not on any overflow at all | [patch](gen-048.patch) |
| 49 | reject | 0.667 | `e2` | function_allocation: decide the shared allocation of a called function by its call points instead of its callers, and let a callee pinned to one instance by a constraint into the dominator analysis | [patch](gen-049.patch) |
| 50 | reject | 0.683 | `s1` | module_allocation: charge the carry connection only to the operations that have a carry chain, and not to the equality tests that merely share its kind list | [patch](gen-050.patch) |
| 51 | reject | 0.679 | `m1` | scheduling: push an operation off the control step boundaries it does not have to cross, priced on the boundary counts the register allocator colours | [patch](gen-051.patch) |
| 52 | reject | 0.671 | `m2` | binding: price the sharing allowance against two instances of the unit a merge saves, not one | [patch](gen-052.patch) |
| 53 | reject | 0.671 | `e2` | module_allocation: refuse a load its chaining for the accesses its own basic block can bring to one channel, not for every reference the design makes to the array | [patch](gen-053.patch) |
| 54 | reject | 3.61 | `s1` | scheduling: admit a chained operation only inside the shadow of the longest operation already landing in its control step, so chaining never lengthens the realized critical path | [patch](gen-054.patch) |
| 55 | reject | 0.735 | `m1` | binding: refuse a module merge that would give an operand port a second chained producer | [patch](gen-055.patch) |
| 56 | reject | 0.673 | `m2` | function_allocation: grant a called function three instances, not one, when its constraint names no count | [patch](gen-056.patch) |
| 57 | reject | 0.672 | `e2` | scheduling: refuse a chain after a called function whose own delay already takes a quarter of the clock period, and after no weaker producer | [patch](gen-057.patch) |
| 58 | reject | 0.681 | `s1` | binding: assert each operand mux selector on the smaller of its two input groups, so the controller decodes fewer transitions per mux | [patch](gen-058.patch) |
| 59 | reject | 0.672 | `m1` | function_allocation: grant a called function a second instance only where two of its call points share a basic block, and grant it per caller | [patch](gen-059.patch) |
| 60 | reject | 0.674 | `m2` | module_allocation: credit an operand mux half a one-bit mux of overhead when the sharing ratio is formed, not a whole one | [patch](gen-060.patch) |
| 61 | reject | 0.656 | `e2` | binding: place a multiplexer tree leaf by when its data arrives, so a constant and an input port go as deep as a register instead of taking the shallow slot a functional-unit output needs | [patch](gen-061.patch) |
| 62 | reject | 0.672 | `s1` | function_allocation: share a called function only where the whole instances the sharing saves are at least the multiplexer levels its shared ports must carry | [patch](gen-062.patch) |
| 63 | reject | 0.700 | `e1` | module_allocation: charge the connection out of a carry producing operation the carry chain its result actually has, instead of one flat delay for every add, compare and address adder alike | [patch](gen-063.patch) |
| 64 | reject | 0.719 | `m1` | scheduling: let a called function whose own delay already takes a quarter of the clock period block a chain into any consumer, another called function included | [patch](gen-064.patch) |
| 65 | reject | 0.746 | `m2` | function_allocation: grant the blanket star constraint two instances of a called function instead of one, and leave a constraint that names a function at one | [patch](gen-065.patch) |
| 66 | reject | 0.700 | `e2` | module_allocation: read the carry settling charge on the chain the carry actually enters, so a carry whose consumer is itself a carry producing operation is charged the two chains it has to cross and not one | [patch](gen-066.patch) |
| 67 | reject | 0.700 | `s1` | scheduling: take the controller launch off the datapath budget of a control step in the SDC step quantization, so a chain pays one launch for every step it crosses | [patch](gen-067.patch) |
| 68 | reject | 0.673 | `m1` | binding: let a storage value take the register of a storage value it is a phi copy of, so the chordal coloring coalesces copies instead of ignoring them | [patch](gen-068.patch) |
| 69 | reject | 0.922 | `m2` | module_allocation: charge every producer to consumer edge the interconnect offset this ASIC target leaves at zero | [patch](gen-069.patch) |
| 70 | reject | 0.673 | `e2` | scheduling: break a tie in the list scheduler ready queue by when an operation data arrives, so one that can start at the control step boundary takes the contested instance before one that can only start after a producer | [patch](gen-070.patch) |
| 71 | reject | 0.673 | `s1` | binding: let two integers of the same bit width share a register whatever their signedness | [patch](gen-071.patch) |
| 72 | reject | 0.681 | `m1` | function_allocation: read the callee when granting its instances, so an unnumbered constraint gives one instance per call point only to a callee small enough to be worth a second body | [patch](gen-072.patch) |
| 73 | reject | 0.681 | `m2` | scheduling: credit the SDC step-boundary rounding a fifth of the clock period, so a path that overruns a step by less than that stays in the step | [patch](gen-073.patch) |
| 74 | reject | 0.674 | `e2` | binding: order the leaves of each operand multiplexer tree by the arrival time of their data, so the slowest functional unit takes the shallowest slot and the registers, the constants and the rewirings pay the levels | [patch](gen-074.patch) |
| 75 | reject | 0.681 | `s1` | function_allocation: grant a callee one instance per direct call point only where sharing one instance needs two or more multiplexer levels | [patch](gen-075.patch) |
| 76 | reject | 0.673 | `m1` | module_allocation: take the characterization's fixed per-instance floor off the unit side of the sharing ratio as well as the multiplexer side, so the test compares one unit's logic with one multiplexer's logic | [patch](gen-076.patch) |
| 77 | reject | 0.656 | `m2` | binding: halve the spare slack a candidate merge must leave, from a whole estimated multiplexer delay to half of one, so a compatibility edge survives unless the merge eats more than half the slack of the pair | [patch](gen-077.patch) |
| 78 | reject | 0.656 | `e2` | function_allocation: give a callee a shared module by how many call points share it, not by how many callers, and let a callee the bare constraint caps at one instance reach that decision | [patch](gen-078.patch) |
| 79 | reject | 0.656 | `s1` | module_allocation: charge an operand multiplexer tree one input less than the inputs it carries beyond the first, because one of them is paid back at the register inputs | [patch](gen-079.patch) |
| 80 | reject | 0.676 | `e2` | scheduling: charge a chained one-cycle direct-access memory read its one arbitration delay instead of a whole control step | [patch](gen-080.patch) |
| 81 | reject | 0.668 | `e1` | function_allocation: publish a bare constraint's cap as a globally constrained unit only where the input register stage it authorizes on the callee's ports is not paid once per loop iteration | [patch](gen-081.patch) |
| 82 | reject | 0.668 | `m1` | module_allocation: charge the multiplexer a fold really builds on the units whose instance count is unconstrained, the one class the finite-count charge leaves at zero | [patch](gen-082.patch) |
| 83 | reject | 0.725 | `m2` | scheduling: let a chained operation overrun the control step by a tenth of it in the model before the list scheduler refuses it and spends a step | [patch](gen-083.patch) |
| 84 | reject | 0.674 | `e2` | binding: order the leaf queue of a multiplexer tree by the width of the source as well as by its arrival class, so the narrow transfers share the deep multiplexers and the wide ones stay at the root | [patch](gen-084.patch) |
| 85 | reject | 0.912 | `s1` | module_allocation: charge the multiplexer in front of a register the allocator packs, on the end delay of a result that dies inside its own basic block | [patch](gen-085.patch) |
| 86 | reject | 0.674 | `m1` | scheduling: price the controller multiplexer in front of a combinationally read load instead of forbidding every chaining into its address | [patch](gen-086.patch) |
| 87 | reject | 0.669 | `m2` | binding: quantize the width key of the multiplexer tree leaf queue into a narrow class and a wide class at 16 bits, so the order resolves the one width gap that pays bits and leaves every within-scale pair at the stock order | [patch](gen-087.patch) |
| 88 | reject | 0.674 | `e2` | function_allocation: withdraw a bare constraint publication only where the input register stage it authorizes is paid once per loop iteration and has no multiplexer tree to bypass, so a callee whose two call points share one instance keeps it | [patch](gen-088.patch) |
| 89 | reject | 0.674 | `s1` | scheduling: charge the phi multiplexer end delay only where the value has no reader left inside its own basic block, so an interior control step boundary stops paying a selector that stands one step further on | [patch](gen-089.patch) |
| 90 | reject | 0.670 | `m1` | binding: give the selector-TRUE input of every multiplexer to the side whose data transfers span fewer states, so the controller decodes the smaller state set and the larger one rides the free FALSE side | [patch](gen-090.patch) |
| 91 | reject | 0.674 | `m2` | function_allocation: grant a called function two instances, not one, when its constraint names no count | [patch](gen-091.patch) |
| 92 | reject | 0.770 | `e2` | module_allocation: bill the operand multiplexer of a share on the side whose multiplexer the chained value really enters, the consumer of the edge and not its producer | [patch](gen-092.patch) |
| 93 | reject | 0.709 | `s1` | binding: cap a register at two storage values and spread the overflow over the registers the colouring already opened | [patch](gen-093.patch) |
| 94 | reject | 0.653 | `e2` | function_allocation: let a blanket constraint cap only the callees it actually restricts, by counting their call points instead of capping on bare reachability | [patch](gen-094.patch) |
| 95 | reject | 0.678 | `e2` | module_allocation: charge a multiplexer source the depth its own leaf occupies in the tree the connection binder builds, not the depth of the whole tree | [patch](gen-095.patch) |
| 96 | reject | 0.662 | `e2` | scheduling: keep in the SDC delay graph only the chains one state can hold, so a dependence a register already breaks at a basic block boundary stops being charged as one combinational path | [patch](gen-096.patch) |
| 97 | reject | 0.671 | `m1` | function_allocation: price the blanket constraint cap against the operand multiplexers one shared instance needs, instead of granting one instance on membership alone | [patch](gen-097.patch) |
| 98 | reject | 1.04 | `m2` | module_allocation: charge an uncharacterized device the connection floor its characterized siblings charge, three setup-hold times instead of zero | [patch](gen-098.patch) |
| 99 | reject | 0.889 | `e2` | scheduling: charge a chain inside a control step the state decode that stands in front of its head, once, instead of on every data edge or on none | [patch](gen-099.patch) |
| 100 | reject | 0.679 | `s1` | binding: send a storage value no port affinity speaks for to the free register with the fewest distinct write sources, instead of to the lowest free one | [patch](gen-100.patch) |
