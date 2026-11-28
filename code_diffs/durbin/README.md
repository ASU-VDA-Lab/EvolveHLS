# Code diff trace of `durbin`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 1.7,
  "constdiv_lowering_mode": "llvm_magic",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.8,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": true,
  "hls_div": "NR",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "BIPARTITE_MATCHING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "COLORING",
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
| 1 | reject | 0.876 | `i1` | function_allocation: a wildcard constraints policy promotes the most-called small callee to two instances instead of pinning every callee to one | [patch](gen-001.patch) |
| 2 | reject | 0.818 | `i1` | module binding charges one input multiplexer per operand, not one in total, when it decides a functional unit is too small to share | [patch](gen-002.patch) |
| 3 | reject | 0.802 | `i1` | list scheduling serves the functional unit type whose most urgent ready operation is the most critical, instead of the fixed resource order | [patch](gen-003.patch) |
| 4 | reject | 0.821 | `i1` | the coloring register allocator spends the DSATUR register count on the sharings the interconnect prefers, picking the free color with the highest compatibility-weight affinity | [patch](gen-004.patch) |
| 5 | reject | 0.821 | `m1` | the connection-time model charges the input multiplexer of a resource-constrained shared functional unit, the mirror of the output multiplexer it already charged | [patch](gen-005.patch) |
| 6 | reject | 0.821 | `m2` | in a pipelined loop the list scheduler no longer postpones the loop-exit multi-way-if because a bounded multi-cycle operation is still in flight | [patch](gen-006.patch) |
| 7 | accept | 0.774 | `e2` | the affinity recolouring breaks its ties on register fan-in, joining the register that already holds a value written by the same functional-unit instance and then packing, instead of taking the emptiest colour | [patch](gen-007.patch) |
| 8 | reject | 0.869 | `s1` | the dominator allocation counts call points, not callers, so a library operator called from several points of the single top function is allocated once behind its wrapped proxy instead of being dropped as called only by one other function | [patch](gen-008.patch) |
| 9 | reject | 0.907 | `m1` | list scheduling postpones an operation to the next control step when chaining it into the current one can free no register, spending one step of its mobility | [patch](gen-009.patch) |
| 10 | reject | 0.798 | `m2` | the register fan-in the concentration rule may build is capped at two writers, past which a new writer goes to the shallowest open colour instead of the deepest | [patch](gen-010.patch) |
| 11 | reject | 0.774 | `e2` | function allocation states an instance budget for the functions it leaves unshared, replicating a callee only when its body is cheaper than the multiplexer input and controller select one more sharing step costs | [patch](gen-011.patch) |
| 12 | reject | 0.774 | `s1` | the end-of-step phi connection charge counts the distinct writers of a phi, not its distinct incoming values, so the schedule stops paying control steps for register input multiplexer levels register binding no longer builds | [patch](gen-012.patch) |
| 13 | reject | 0.798 | `m1` | the recolouring carries a second budget beside the writer fan-in cap, on how many distinct control states one register enable decode may cover | [patch](gen-013.patch) |
| 14 | reject | 0.867 | `m2` | a callee with a single caller is hosted as a shared function once that caller has at least two direct call points to it, instead of always being skipped | [patch](gen-014.patch) |
| 15 | reject | 0.902 | `e2` | the connection time of a chain charges the multiplexer input it adds when the producer value is written into a register anyway | [patch](gen-015.patch) |
| 16 | reject | 0.798 | `s1` | the list scheduler breaks its ready-queue ties on the live-value balance of an operation, the one that ends more values than it starts going first, instead of on the operation name | [patch](gen-016.patch) |
| 17 | reject | 0.843 | `m1` | a function reached from one caller is shared explicitly in that caller, behind its proxy wrapper, once it has at least two direct call points there | [patch](gen-017.patch) |
| 18 | reject | 0.798 | `m2` | a multiplexer of the delay model is credited with three measured MUX2 levels instead of one, so the two sharing tests in module binding compare like with like against the slack they are given | [patch](gen-018.patch) |
| 19 | reject | 0.805 | `e2` | a chain whose producer value certainly crosses the basic block or feeds a phi is given up by exchanging the operation for another ready one in the same control step, never by spending schedule length | [patch](gen-019.patch) |
| 20 | reject | 0.799 | `s1` | the colouring order follows writer continuity, taking next a value written by the instance that wrote the previous one, and the fan-in cap and the enable budget come off | [patch](gen-020.patch) |
| 21 | reject | 0.818 | `e1` | the sharing test prices a functional unit by the multiplexer the interconnection really builds for it, one input per operand port per distinct writer, amortized over the instances the sharing would save, instead of by one flat 2-to-1 multiplexer | [patch](gen-021.patch) |
| 22 | reject | 0.799 | `m1` | among the ready operations of one contended unit, within one control step of mobility, list scheduling takes the one that ends the most value lifetimes and opens the fewest, instead of the alphabetically first | [patch](gen-022.patch) |
| 23 | reject | 0.801 | `m2` | the affinity baseline goes from 1 to 2, so an indifferent member of a register is a cost instead of free and the affinity key takes the register holding this value own writer first and the emptiest register otherwise, instead of the fullest | [patch](gen-023.patch) |
| 24 | reject | 0.799 | `e2` | the one-instance share is refused when a caller holds two call points of the function in one basic block with no dependence between them, so the share never buys itself with a control step | [patch](gen-024.patch) |
| 25 | reject | 0.799 | `s1` | the chain budget charges the input multiplexer of the operation at the head of the chain, where the chain reads its operands out of registers | [patch](gen-025.patch) |
| 26 | reject | 0.799 | `e2` | the affinity recolouring prices a sharing by the consumer multiplexer inputs it removes, counting the operand ports of one unit instance that two values are both read at, and keeps the compatibility weight only to break ties | [patch](gen-026.patch) |
| 27 | reject | 0.830 | `m1` | a large callee with a single user is budgeted one instance in that user instead of being left unconstrained | [patch](gen-027.patch) |
| 28 | reject | 0.805 | `m2` | the sharing admission bar measures how far above one multiplexer a unit still counts as too small to share in multiplexer areas, three of them, instead of in a flat four absolute lut equivalents | [patch](gen-028.patch) |
| 29 | reject | 0.814 | `e2` | the reference writer continuity colouring order runs under the parent fan-in cap and enable budget, so a writer is offered one colour while that colour is still free and no register passes two writers or two write states | [patch](gen-029.patch) |
| 30 | reject | 0.841 | `s1` | a callee reached from more than one call point takes registered primary inputs, so its input multiplexer leaves the clock period | [patch](gen-030.patch) |
| 31 | reject | 0.774 | `e2` | the sharing test prices one merge from both sides, the multiplexer inputs it adds at the operand ports of the shared instance less the consumer inputs it removes, and never below one flat 2-to-1 multiplexer | [patch](gen-031.patch) |
| 32 | reject | 0.801 | `e1` | the ready list tie-break inside a functional unit type goes from the vertex name to chaining affinity, taking first the equally urgent operation with the most operands produced in this control step, counted by distinct producing unit and credited double for a producer the step already chains from | [patch](gen-032.patch) |
| 33 | reject | 0.807 | `m1` | a callee reached from several call points of one caller is scheduled against a clock period reduced by the caller-side state decode and operand multiplexer that stand in front of its inputs | [patch](gen-033.patch) |
| 34 | reject | 1.03 | `m2` | the setup-hold correction eats half of a unit characterized execution time instead of all of it, so a chain of thin single-cycle units is no longer priced at zero | [patch](gen-034.patch) |
| 35 | reject | 0.801 | `e2` | the list scheduler ready queue breaks its mobility ties on the live values an operation ends rather than on the operation name, counting the operands it is the sole reader of less the result it defines | [patch](gen-035.patch) |
| 36 | reject | 0.781 | `s1` | a register colour is graded by the delay already bound to it, the largest writer execution time among its values, instead of by its population, and the cardinality grading and the writer-continuity order the path measured as costs come off | [patch](gen-036.patch) |
| 37 | reject | 0.798 | `e2` | the price of sharing a functional unit is the multiplexer the interconnection really builds in front of one of its operand ports, one input per operation an instance serves, instead of a fixed 2-to-1 | [patch](gen-037.patch) |
| 38 | reject | 0.821 | `e2` | the list scheduler breaks a priority tie by register pressure, taking from the tie group the operation that ends the most operand lifetimes and starts the shortest new one | [patch](gen-038.patch) |
| 39 | reject | 0.810 | `m1` | a register colour is graded by a real delay sum, the writer cone already bound to it plus the multiplexer delay its own fan-in implies through allocation_information estimate_muxNto1_delay, instead of by the writer cone alone | [patch](gen-039.patch) |
| 40 | reject | 0.781 | `m2` | the bar at which a callee is centralized behind one shared instance goes from two distinct users to three, so a two-user callee is duplicated in both users instead of proxied and budgeted | [patch](gen-040.patch) |
| 41 | reject | 0.802 | `e2` | the list scheduler gives up a chain whose consumer operand port is already a multiplexer tree, counted at the (functional-unit type, operand) slot, and only when the producer is the long side of the chain, funded by an exchange with another ready operation of the same unit | [patch](gen-041.patch) |
| 42 | reject | 0.791 | `s1` | the delay grade moves under the concentration key, so a register colour is chosen by the most distinct writers first, as the incumbent does, and the shallowest colour only decides the ties the incumbent broke on the colour index | [patch](gen-042.patch) |
| 43 | reject | 0.809 | `e2` | the wrapper of a function with one caller is priced instead of counted, and is spent once, on the function whose call points remove the most multiplexer inputs per loop-weighted handshake cycle | [patch](gen-043.patch) |
| 44 | reject | 0.781 | `e2` | the interconnect delay a dependence edge is charged counts the multiplexer inputs of the operand slot the value is read at, the distinct writer sources arriving at that consumer unit and port, instead of averaging one input per operation that shares the producer unit | [patch](gen-044.patch) |
| 45 | reject | 0.805 | `e1` | the multiplexer tree over the sources of one port is paired by what the controller decodes, joining the cheapest pair first and giving the true port, the only one a selector is asserted for, to the side with the fewer present states | [patch](gen-045.patch) |
| 46 | reject | 0.781 | `m1` | a called function the dominator analysis allocates in one scope is bounded to one instance there even when no proxy wrapper is needed, instead of being left with an unlimited instance count | [patch](gen-046.patch) |
| 47 | reject | 0.774 | `m2` | the interconnect delay a dependence edge is charged takes the smaller of the counted operand-slot multiplexer inputs and the stock average over the operations sharing the producer unit, so the slot count may only lower the charge and never raise it | [patch](gen-047.patch) |
| 48 | reject | 0.781 | `e2` | among the ready operations the mobility metric leaves tied for one functional unit, the list scheduler takes the one that closes the control step with the least delay bound at its end, its ending time plus the interconnect its own result must cross, instead of the first vertex name | [patch](gen-048.patch) |
| 49 | reject | 0.871 | `s1` | a function this analysis allocates as a unit inside another one is constrained at 0.8 of the scope clock, so the margin left of its own budget is the room its callers get to read the call result inside the control step the call ends in | [patch](gen-049.patch) |
| 50 | accept | 0.774 | `m1` | the delay credited to a call is the clock budget less the clock the callee own schedule measured it never uses, so a call no longer fills the control step it sits in by construction | [patch](gen-050.patch) |
| 51 | reject | 0.822 | `m2` | the control step is offered to the scarcest functional unit first, slowest and then largest, instead of the fastest and smallest, so the cheap one-cycle units no longer take a step before the single-instance multi-cycle ones | [patch](gen-051.patch) |
| 52 | reject | 0.805 | `e2` | a register colour is graded by the delay its input would have once the value joined it, the deepest writer cone it would then hold plus the multiplexer its fan-in would then imply, instead of by the count of distinct writers it already holds | [patch](gen-052.patch) |
| 53 | reject | 0.822 | `s1` | a called function is credited with the area its own binding allocated, every unit it holds times the instances of it, instead of one fake 2000 for every function, floored at that number so the credit may only rise | [patch](gen-053.patch) |
| 54 | reject | 0.800 | `e2` | the list scheduler gives a scarce unit to a ready operation that can be chained in this control step, ahead of one that cannot, within one control step of mobility | [patch](gen-054.patch) |
| 55 | reject | 0.789 | `m1` | the register colour grade carries the controller side of the register input, the present state decode of the write enable and selector ORs over the transitions the colour would be written on, taken as a maximum against the writer cone instead of the cone alone | [patch](gen-055.patch) |
| 56 | reject | 0.815 | `m2` | the caller-side select delay a multiplexed callee reserves out of its own clock budget is halved, from 0.10 of the period for the state decode and 0.04 per multiplexer level to 0.05 and 0.02, so a four-call-point callee keeps 0.91 of the period instead of 0.82 | [patch](gen-056.patch) |
| 57 | reject | 0.805 | `e2` | inside one control step the ready functional-unit types are offered deepest-first, graded by the delay the step would stand at once that type own next ready operation joined it, instead of fastest-unit-first; the reorder is bit-identical to the parent and the node is inert | [patch](gen-057.patch) |
| 58 | reject | 0.805 | `s1` | a register colour grade prices the cells the join would add beside the delay it would add, the multiplexer area at the resulting width and fan-in plus the flip-flops the register would gain, and a same-writer sharing counts as free only when the colour is already at least as wide as the value | [patch](gen-058.patch) |
| 59 | reject | 0.804 | `m1` | a call graph leaf is scheduled against the whole clock period instead of the clock_period_resource_fraction share of it, so the margin that fraction holds back for interconnect is returned to the functions that have none | [patch](gen-059.patch) |
| 60 | reject | 0.849 | `m2` | a call is credited half the clock budget in the control step its last cycle sits in, instead of the whole budget, so the step a call occupies is no longer full by construction | [patch](gen-060.patch) |
| 61 | reject | 0.798 | `e2` | the register colour grade prices the writer cone already bound to the colour rather than the cone it would carry once this value joined it, so the value own cone, a constant over every open colour, no longer clips the whole key from below | [patch](gen-061.patch) |
| 62 | reject | 0.789 | `s1` | the top function of the call graph is scheduled against its clock period less the present state decode its own controller implies, while every callee keeps its full period | [patch](gen-062.patch) |
| 63 | reject | 0.812 | `e1` | the output interconnection delay credited to a resource-bounded producer counts the destinations its own result really has, by distinct consuming statement, and keeps the unit-wide average as the ceiling | [patch](gen-063.patch) |
| 64 | reject | 0.822 | `e2` | a chain in front of a non-pipelined multi-cycle operation is charged to the rounding slack of that operation own budget and to the reserve the clock period resource fraction holds back, instead of to one more control step, where the chain removes a storage value | [patch](gen-064.patch) |
| 65 | reject | 0.798 | `m1` | function allocation derives each called function instance budget from its body size against the calling thread, holding a callee that does not fit even once to a single hardware instance | [patch](gen-065.patch) |
| 66 | reject | 0.798 | `m2` | the producer-output multiplexer-input estimate is divided by the operand slots a shared unit's results fan out to, not by the unit's instances alone | [patch](gen-066.patch) |
| 67 | reject | 0.798 | `e2` | the list scheduler takes, among the ready operations of equal priority competing for one unit type, the one with the least delay already bound in front of it inside this control step, instead of the first in vertex_name order | [patch](gen-067.patch) |
| 68 | reject | 0.798 | `s1` | a register already in use comes before a fresh one in the affinity recolouring, above the input delay grade, so the pass may spend fewer registers instead of the same number differently | [patch](gen-068.patch) |
| 69 | reject | 0.804 | `e2` | the multiplexer a dependence edge is charged is billed one level whenever the counted operand slot says a multiplexer is there, instead of the ceil(log2(inputs)) levels of its whole tree | [patch](gen-069.patch) |
| 70 | reject | 0.800 | `e2` | the list scheduler charges the present state decode on an operand chained into a functional unit that runs more operations than it has instances, because that operand reaches the unit through a multiplexer the FSM selects | [patch](gen-070.patch) |
| 71 | reject | 0.799 | `e2` | among the registers already fed by this value own writing instance the colouring takes the one with the most distinct writers, and the parent register-input delay grade decides only where that fan-in ties | [patch](gen-071.patch) |
| 72 | reject | 0.799 | `m1` | a callee whose every call point sits in one caller is published as one instance in that caller constraints, so the count the module binding converges to is stated instead of left open | [patch](gen-072.patch) |
| 73 | reject | 0.799 | `m2` | the modulo-schedule search spends a tuned multiple of its postponement budget on each candidate II, and pushes a recurrence-blocking PHI later for as long as the bound it computes advances instead of exactly once | [patch](gen-073.patch) |
| 74 | reject | 0.783 | `e2` | a register colour takes the value only if the cone already bound to it is no deeper than the cone the value carries anyway, and the parent concentration key ranks the colours inside that affordable class | [patch](gen-074.patch) |
| 75 | reject | 0.796 | `s1` | a callee whose every call point sits in one caller is published as a shared function when it has more than one call point there, so the wrapped proxy unit the caller allocates for it is one counted instance instead of an unconstrained one | [patch](gen-075.patch) |
| 76 | reject | 0.822 | `e2` | the multiplexer delay a dependence edge leaving a shared functional unit is charged saturates at one level, the same cap the load charge above it already applies, instead of growing a full level per doubling of the operations sharing the unit | [patch](gen-076.patch) |
| 77 | reject | 0.780 | `m1` | a register takes a multiplexer input it does not already have only where the input multiplexer tree it already pays for has a spare slot, so a placement that would deepen that tree by a level loses to one that costs no level | [patch](gen-077.patch) |
| 78 | reject | 0.804 | `m2` | the dominator allocation builds a shared-function wrapper for a called function reached from one distinct caller as well as from two, so the caller threshold the stock rule enforces drops from two to one | [patch](gen-078.patch) |
| 79 | reject | 0.989 | `e2` | the interconnect charge on a dependence edge is graded by delay instead of population, so the counted multiplexer inputs of the operand slot are charged on the one deepest source read there and the stock average keeps the ceiling on every shallower source | [patch](gen-079.patch) |
| 80 | reject | 0.783 | `s1` | a store may share the control step the load feeding it ends in, because the write port captures its address and its data at the clock edge and needs nothing at the start of the cycle | [patch](gen-080.patch) |
| 81 | reject | 0.812 | `e1` | function_allocation sizes each callee instance constraint from the calls that share one basic block, and takes the pin only where the call sites reaching that callee still fit the instances it is given | [patch](gen-081.patch) |
| 82 | reject | 0.792 | `e2` | the call delay of a function is the control step budget less the slack the callee own schedule measured, with one multiplexer charged back for the shared ports of a proxy | [patch](gen-082.patch) |
| 83 | reject | 0.920 | `e2` | the list scheduler carries a second budget beside the delay budget a control step is filled against, on how many register write enables the state of that step has to decode, and holds a third write to the next step when it has a step of mobility to pay with | [patch](gen-083.patch) |
| 84 | reject | 0.792 | `e2` | the concentration key goes back on top of the register-input delay grade, so a colour is taken by the most distinct writers first and the delay the input would have once the value joined it decides only the ties the fan-in leaves | [patch](gen-084.patch) |
| 85 | reject | 0.780 | `m1` | the normalized area that decides whether a weak compatibility edge survives module binding charges a sharing one multiplexer input at every operand slot of the unit whose sources really differ, counted, instead of one single two-input multiplexer | [patch](gen-085.patch) |
| 86 | reject | 0.780 | `m2` | the reverse pass that sets the ALAP bound accumulates over the successors of a node instead of reading the node back through its own in-edge, so the mobility the list priority weighs is the real distance to the sink rather than a per-node constant | [patch](gen-086.patch) |
| 87 | reject | 0.782 | `e2` | the cone gate and the capacity gate merge into one price, the multiplexer level a placement adds charged against the cone that level stands in front of, so a deep register with a spare slot is free and not demoted | [patch](gen-087.patch) |
| 88 | reject | 0.777 | `s1` | a called function small enough for scheduling to leave it in a single state is given a registered input boundary, so the operand select ends at its input register instead of running on through its whole combinational depth inside the caller cycle | [patch](gen-088.patch) |
| 89 | reject | 0.800 | `e2` | the multi-cycle occupancy floor the list scheduler puts under a pipelined loop initiation interval is divided by the instances the unit type was allocated, and dropped where the allocator left the type unconstrained | [patch](gen-089.patch) |
| 90 | reject | 0.814 | `e2` | a register colour is graded by the delay joining it would add to its own input, the cone it would then carry plus the multiplexer its resulting fan-in and width imply, less the two terms it pays now, so the parent concentration is priced rather than replaced | [patch](gen-090.patch) |
| 91 | reject | 0.789 | `e2` | the registered input boundary goes to the one called function the caller shared present state decode fans into from the most call points, among those small enough for scheduling to leave them without a register of their own, and to no other | [patch](gen-091.patch) |
| 92 | reject | 0.777 | `m1` | a called function that reads its operands through a multiplexer over its call points pays, in its own control step budget, the caller share of the cycle its first step runs in: the multiplexer levels over those call points plus the state decode that selects them | [patch](gen-092.patch) |
| 93 | reject | 0.791 | `m2` | the cone gate reads its two cones to the resolution of the one multiplexer level it rations, so a register deeper than the value by less than the level the placement would add is still affordable | [patch](gen-093.patch) |
| 94 | reject | 0.794 | `e2` | the registered input boundary carries the price of the operand multiplexer it stands behind, the call points of the callee published with the grant, so the caller scheduler charges that multiplexer levels instead of nothing | [patch](gen-094.patch) |
| 95 | reject | 0.823 | `s1` | the operations that read a value arriving on this function input ports pay the share of the cycle the caller spends in front of those ports, the multiplexer levels over the call points plus one state decode, and no other operation pays anything | [patch](gen-095.patch) |
| 96 | reject | 1.06 | `e2` | a chained operation is admitted into a control step only while the delay standing at its output inside that step stays inside 1.5 times the delay the function cannot get under anyway, the deepest single-step operation and the controller decode, instead of up to the whole clock period | [patch](gen-096.patch) |
| 97 | reject | 0.854 | `e2` | a called function whose body fits a single state and whose one pinned instance is reached from more than one call point takes a registered input boundary, so the multiplexer tree over those sources ends at its input register instead of running on through its whole combinational depth | [patch](gen-097.patch) |
| 98 | reject | 0.817 | `e2` | a combinational carry or barrel unit is credited the depth of the width it really drives, not the depth of the power-of-two width its operands were rounded up to | [patch](gen-098.patch) |
| 99 | reject | 0.812 | `e1` | a multi-cycle call chained inside a control step is charged the decode its own start really needs, the OR levels of its call points against the levels of the whole present state word, instead of the function-wide controller delay | [patch](gen-099.patch) |
| 100 | reject | 0.775 | `m1` | the one multiplexer level the cone gate forgives is charged once to the colour that spends it and not once per placement into it, so every colour carries the cone depth already forgiven on it and the margin open on it is that level less what it has spent | [patch](gen-100.patch) |
