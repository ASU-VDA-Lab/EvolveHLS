# Code diff trace of `symm`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 1.8,
  "constdiv_lowering_mode": "btcd",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.7,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "as",
  "hls_fpdiv": "G",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_WEIGHTED_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "Os",
  "register_allocation": "BIPARTITE_MATCHING",
  "registered_inputs": "no",
  "rom_duplication": false,
  "scheduler": "list1",
  "shared_input_registers": false,
  "timing_model": "SIMPLE"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.856 | `i1` | a wildcard function constraint gives a second instance to its most call-point-contended match instead of one instance to every match | [patch](gen-001.patch) |
| 2 | reject | 0.752 | `i1` | a called function last cycle is credited with the slack its own schedule left instead of the whole clock period, less one 32-bit mux delay held back for the proxy | [patch](gen-002.patch) |
| 3 | reject | 0.738 | `i1` | a multi-cycle operation takes a step of a pipelined loop only when its unit is free in every slot the operation spans, not only in the slot it starts in | [patch](gen-003.patch) |
| 4 | reject | 0.732 | `i1` | the register sharing weight credits a pair of values read by the same functional unit instance on the same input port, instead of leaving every pair without producer-side affinity at the floor weight | [patch](gen-004.patch) |
| 5 | reject | 0.716 | `m1` | a call to a separately synthesized module ends its control step, so whatever reads its result starts the next one instead of chaining behind the module core and its input multiplexer | [patch](gen-005.patch) |
| 6 | reject | 0.831 | `m2` | the list scheduler serves the functional unit with the longer worst execution time first in a control step, instead of the faster one | [patch](gen-006.patch) |
| 7 | reject | 0.732 | `e2` | the fan-in register-merge bonus is withheld from the single unit instance with the widest fan-in, and granted on every other unit instance | [patch](gen-007.patch) |
| 8 | reject | 0.779 | `s1` | an extra instance goes to the wildcard-constrained callee with the highest in-loop occupancy, the call points inside one loop of the caller times the depth of the callee data-flow graph, instead of to the most call-point-contended match | [patch](gen-008.patch) |
| 9 | reject | 0.732 | `m1` | a load on a channel-multiplexed memory may be chained inside a control step when the load, its setup and hold, its output connection and the controller delay on the shared address port all still fit that step | [patch](gen-009.patch) |
| 10 | reject | 0.691 | `m2` | the fan-in register-merge bonus is withheld from every unit instance whose fan-in is at least half the widest in the function, instead of from the widest instance alone | [patch](gen-010.patch) |
| 11 | reject | 0.732 | `e2` | the extra instance from a wildcard function constraint goes to the callee a cycle of the contended loop runs through, read as a call that uses a phi result of that loop, instead of to the callee with the most call points | [patch](gen-011.patch) |
| 12 | reject | 0.732 | `s1` | the multiplexer that distributes a shared instance result is sized by the operations of that unit inside one basic block, instead of by every operation of the function | [patch](gen-012.patch) |
| 13 | reject | 0.734 | `m1` | a storage value prefers the register whose write multiplexer already carries its producing instance, and a new input is charged one unit per input that multiplexer already has | [patch](gen-013.patch) |
| 14 | reject | 0.839 | `m2` | a function constraint pattern that carries no count of its own grants two instances of every function it matches instead of one | [patch](gen-014.patch) |
| 15 | accept | 0.668 | `e2` | a bounded function module is credited the delay of the last control step of its own schedule instead of the whole clock budget | [patch](gen-015.patch) |
| 16 | reject | 0.730 | `s1` | every operation on a loop-carried recurrence cycle is lifted above every other ready operation in the list scheduler priority, under loop pipelining only | [patch](gen-016.patch) |
| 17 | reject | 1.16 | `m1` | a function constraint pattern that carries no count leaves a single-caller callee unconstrained instead of capping it at one instance | [patch](gen-017.patch) |
| 18 | reject | – | `m2` | a caller is charged 0.8 of the measured delay of the callee last control step instead of all of it | [patch](gen-018.patch) |
| 19 | reject | 0.646 | `e2` | the ready operation a control step is offered is the one whose operands arrive first, not the one whose name sorts first | [patch](gen-019.patch) |
| 20 | reject | 0.638 | `s1` | the slack of a multi-cycle operation is the measured delay inside the control step it ends in, instead of the whole clock budget | [patch](gen-020.patch) |
| 21 | reject | – | `e1` | a bounded non-pipelined function module publishes the delay measured inside the control step its own schedule ends in as its stage period, instead of no stage period at all | [patch](gen-021.patch) |
| 22 | reject | 1.19 | `m1` | an unconstrained functional unit type is admitted at most its balanced share of the ASAP-ALAP window per control step, and an operation with mobility left is deferred instead of opening one more instance | [patch](gen-022.patch) |
| 23 | reject | 1.19 | `m2` | the module binding slack veto charges a merge half of one estimated multiplexer tree delay instead of a whole one | [patch](gen-023.patch) |
| 24 | reject | 0.623 | `e2` | a bare function constraint pattern leaves a callee unconstrained only when it has a single direct call point, instead of a single direct caller | [patch](gen-024.patch) |
| 25 | reject | 1.03 | `s1` | the list scheduler separates two operations of equal priority by their measured remaining critical path instead of by their name | [patch](gen-025.patch) |
| 26 | reject | 0.681 | `e2` | the consumer-side register merge bonus goes only to pairs that share at least two functional unit input ports, ranked by the net multiplexer inputs the merge saves, instead of to every pair that shares one | [patch](gen-026.patch) |
| 27 | reject | 0.623 | `m1` | a callee the wildcard pattern caps at one instance is no longer hidden from the dominator analysis, and two or more direct call points make it a shared module of its single caller instead of a direct instance | [patch](gen-027.patch) |
| 28 | reject | – | `m2` | the setup-hold time credited back to every operation is two register crossings instead of one | [patch](gen-028.patch) |
| 29 | reject | 0.623 | `e2` | the consumer-side register merge bonus survives on a congested instance when the ports it shares outnumber the one write multiplexer input it adds, ranked by that net saving, instead of being withheld from every congested instance | [patch](gen-029.patch) |
| 30 | reject | 0.623 | `s1` | the wildcard instance count is written under the library that actually holds the callee module as well as under WORK_LIBRARY, so a matched callee the technology manager supplies from one of its own libraries is capped too | [patch](gen-030.patch) |
| 31 | reject | – | `e2` | a bounded function module is credited the controller delay, one setup and hold and the multiplexer in front of its output register in its last control step, instead of the whole clock budget | [patch](gen-031.patch) |
| 32 | reject | 0.681 | `e1` | the fixed-priority list metric charges each operation the longest chain of unchainable calls still waiting behind it, each weighted by its span, instead of giving every operation the same priority and letting the alphabetical order of SSA names decide | [patch](gen-032.patch) |
| 33 | reject | 0.623 | `e2` | a callee the wildcard pattern caps gets a second instance when its body is at most a quarter of the widest capped callee body | [patch](gen-033.patch) |
| 34 | reject | 0.647 | `e2` | a functional unit is credited the area that sharing it inside its busiest loop recovers, the area of one copy times the uses one instance there absorbs, instead of the area of one copy | [patch](gen-034.patch) |
| 35 | reject | 0.623 | `e2` | a chained external multi-cycle call is charged the controller delay only when two or more of its predecessors are already placed in this control step, instead of whenever any one of them is | [patch](gen-035.patch) |
| 36 | reject | 0.706 | `e2` | the consumer-side register merge bonus counts every shared functional unit input port, double where that port sits on a congested fan-in instance, and is taken only when the count outweighs the one write multiplexer input the merge adds | [patch](gen-036.patch) |
| 37 | reject | 0.706 | `e2` | a functional unit whose own area exceeds the multiplexer that sharing it would add is declared a finite instance budget, instead of the unbounded budget that lets module binding refuse every merge for want of slack | [patch](gen-037.patch) |
| 38 | reject | 0.623 | `e2` | the fixed scheduling priority, the constant zero wherever the constraints declare none, becomes the data-flow consumers an operation releases, counted double where the consumer is pinned to a congested functional unit type and net of the one control step the displaced operation pays | [patch](gen-038.patch) |
| 39 | reject | 0.623 | `e2` | the cost of putting a storage value into a register counts the read multiplexer inputs that whole register saves, once per port and net of the one write multiplexer input the merge adds, instead of summing a per-pair consumer-side bonus over its members | [patch](gen-039.patch) |
| 40 | reject | 0.701 | `e2` | the extra instance goes to the wildcard-capped callee with the fewest direct call points, the sharing whose cap saves the fewest copies, instead of to the most contended one | [patch](gen-040.patch) |
| 41 | reject | 0.623 | `e2` | the control step is offered first to the functional unit type whose ready operations overrun its instances, instead of to the fastest and then smallest unit type | [patch](gen-041.patch) |
| 42 | reject | 0.689 | `e2` | the input multiplexer tree of a port is ordered by when each source data arrives, so the latest-arriving source takes the shallow end of the tree, instead of only registers being pushed to the deep end | [patch](gen-042.patch) |
| 43 | reject | 0.752 | `e1` | the extra instance goes to the wildcard-capped callee whose one instance is charged the largest occupancy in a single basic block, its body size times that block call points, and only when two of those call points are independent in the caller data flow | [patch](gen-043.patch) |
| 44 | reject | 0.676 | `m1` | the multiplexer charged on the way out of a shared functional unit instance is as wide as that unit's operations measured in the producer's own basic block, instead of its average occupancy over the whole function | [patch](gen-044.patch) |
| 45 | reject | 0.676 | `m2` | the module binding slack budget is the whole clock period instead of the clock_period_resource_fraction of it that the scheduler packed into | [patch](gen-045.patch) |
| 46 | reject | 0.622 | `e2` | a second instance is granted only to a wildcard-capped callee none of whose direct call points feeds another inside an iteration, instead of to the one with the fewest call points | [patch](gen-046.patch) |
| 47 | reject | 0.676 | `s1` | a call to a synthesised module that reads another such call's result in the same basic block is charged the whole clock budget for its last step instead of the measured credit of the callee's own schedule | [patch](gen-047.patch) |
| 48 | reject | 1.13 | `e2` | an unconstrained functional unit type whose instance costs more than the multiplexers that sharing one costs is held to a single instance per control step, instead of opening one more instance for every ready operation | [patch](gen-048.patch) |
| 49 | reject | 0.703 | `e2` | the one-instance cap of a bare function constraint pattern is withheld from a callee whose body is small both in itself and beside the largest callee of the design, instead of being written for every callee the pattern matches | [patch](gen-049.patch) |
| 50 | reject | 0.693 | `e2` | a data edge is charged the input multiplexer of the unit it goes into, sized from that unit own sharing, and not only the one sized from the unit the value comes out of | [patch](gen-050.patch) |
| 51 | reject | 0.622 | `m1` | ready operations the priority metric cannot tell apart are ordered by how many operations of the basic block they unblock, instead of by the lexicographic order of their vertex names | [patch](gen-051.patch) |
| 52 | reject | 0.622 | `m2` | the congested fan-in band that withholds the register merge bonus is the top two thirds of the fan-in widths with a floor of three, instead of the top half with a floor of four | [patch](gen-052.patch) |
| 53 | reject | 0.622 | `e2` | one multiplexer level is charged on the way out of a functional unit whose instance count is not bounded, whenever two or more of its operations lie in the basic block of the producer, where the stock model charges nothing at all | [patch](gen-053.patch) |
| 54 | reject | 0.622 | `s1` | a store on a memory controller is measured by the arrival of its inputs inside the control step, instead of by a whole access time counted from that arrival | [patch](gen-054.patch) |
| 55 | reject | 0.622 | `m1` | the fan-in-port measurement prices the two producer-side rungs that remove no interconnect by themselves, two instances of one functional unit type and one type with no fixed instance, instead of being consulted only after the producer-side branch has returned | [patch](gen-055.patch) |
| 56 | reject | 0.622 | `m2` | the net test refuses a second instance of a wildcard-capped callee below the call-point count at which the module copy pays for itself, 126 as measured on this pair, instead of below two | [patch](gen-056.patch) |
| 57 | reject | – | `e2` | at most two operations of a functional unit whose instance count is not bounded may share one control step, where the stock scheduler lets as many of them share it as are ready | [patch](gen-057.patch) |
| 58 | reject | 0.622 | `s1` | the register assignment cost reports the largest compatibility weight the configuration can really produce, 5 with input register sharing off, instead of the constant 8 that only the input register sharing analysis can reach | [patch](gen-058.patch) |
| 59 | reject | 0.703 | `e1` | the blanket wildcard function constraint is written only for a callee two or more of whose direct call points lie in one basic block, instead of for every callee the wildcard matches | [patch](gen-059.patch) |
| 60 | reject | 0.693 | `e2` | a functional unit is credited its area against one 2-to-1 multiplexer per data input port a share has to multiplex, instead of against a single multiplexer | [patch](gen-060.patch) |
| 61 | reject | 0.635 | `e2` | the consumer-side register merge bonus is withheld from the unit instances the schedule measures as having no room for one more multiplexer level, instead of from those inside a band of the widest fan-in | [patch](gen-061.patch) |
| 62 | reject | 0.635 | `m1` | a bare constraint pattern caps a callee at one instance per direct caller instead of one instance for the whole design, because the proxy that would share a single design-wide instance across callers is disabled in this configuration | [patch](gen-062.patch) |
| 63 | reject | 0.635 | `m2` | a share of a functional unit is credited the unit area against two 2-to-1 multiplexers, the inputs a two-operand unit has to multiplex, instead of against one | [patch](gen-063.patch) |
| 64 | reject | 0.625 | `e2` | a functional unit whose instance count is not bounded may hold only the instances the pipeline needs of it in one modulo slot, ceil(its operations in the block / II), instead of as many as the ready list offers | [patch](gen-064.patch) |
| 65 | reject | 0.635 | `s1` | a callee reached from a single other function is refused a shared placement only when that caller calls it from a single point, so the rule counts call points instead of callers | [patch](gen-065.patch) |
| 66 | reject | 0.703 | `e2` | an operation that reads and writes no memory may share a control step with the store it is ordered after, instead of every successor of a store being pushed into a later step | [patch](gen-066.patch) |
| 67 | reject | 3.98 | `e2` | a bounded datapath operation on a functional unit with no instance bound is held back one control step when no operation reading it can run in the next step, instead of being placed as early as the clock allows | [patch](gen-067.patch) |
| 68 | reject | 0.752 | `m1` | the execution frame refusal charges each operation the multiplexer level that sharing really adds to its own control step, instead of composing the in-step starting offset of one operation with the in-step duration of the other | [patch](gen-068.patch) |
| 69 | reject | – | `m2` | a call is credited 0.45 of the clock budget for its last control step instead of the whole of it, so two callee calls may share one control step | [patch](gen-069.patch) |
| 70 | reject | 1.32 | `e2` | the one functional unit of a basic block whose instance count is not bounded and whose occupancy there is the largest may not have two of its operations chained inside one control step | [patch](gen-070.patch) |
| 71 | reject | 0.774 | `s1` | the inputs of every multiplexer tree are ordered, inside the stock register-before-other split, by how many state transitions each one carries, fewest first, so that the deepest multiplexer of the tree is the one whose selector decodes the fewest transitions | [patch](gen-071.patch) |
| 72 | reject | 0.703 | `m1` | the design-wide instance budget of one is written here for every reached function no constraint pattern named, instead of arriving from the blanket pattern that exists only while function proxies are disabled | [patch](gen-072.patch) |
| 73 | reject | 0.703 | `m2` | the correction that pulls an operation back inside the step reserved for it is measured against the control steps it actually holds and is reached at that bound, instead of against one step and only past it | [patch](gen-073.patch) |
| 74 | reject | 0.703 | `e2` | a functional unit input port counts as read by both values even where the binder has not fixed the instance yet, whenever two or more of that unit s operations lie in one basic block, instead of only where the instance is already definite | [patch](gen-074.patch) |
| 75 | reject | 0.703 | `s1` | a blanket wildcard constraint pattern caps only the callees a module is really built for and stops claiming them as named by the user, instead of capping and claiming every reached function | [patch](gen-075.patch) |
| 76 | reject | 0.689 | `m1` | a chained edge is charged the multiplexer depth its own source sees, one level less than the tree whenever the sources are not a power of two, instead of the full tree depth charged alike to every source | [patch](gen-076.patch) |
| 77 | reject | 0.698 | `m2` | the consumer-side fan-in port merge is credited 5, the top of the weight span this configuration can reach, instead of 3 | [patch](gen-077.patch) |
| 78 | reject | 0.770 | `e2` | a bare function constraint pattern gives a second instance to the one callee with the most direct call points in a single basic block that no other of them feeds, instead of capping every matched callee at one | [patch](gen-078.patch) |
| 79 | reject | 0.689 | `s1` | the flat carry output connection charge is paid only onto a consumer that continues the carry chain, instead of onto any carry result whose basic block holds anything at all with delay | [patch](gen-079.patch) |
| 80 | reject | 0.703 | `e1` | a memory access may be chained behind a load of the same memory unit while that unit still has a channel free in the control step, instead of being refused the step whenever a load it depends on ends there | [patch](gen-080.patch) |
| 81 | reject | 0.693 | `m1` | a callee whose only user is the scope it is allocated in is declared that scope shared function when two or more direct call points reach it, instead of being skipped outright for want of a proxy | [patch](gen-081.patch) |
| 82 | reject | – | `m2` | a call on a bounded function module is credited half its clock budget for its last control step instead of the whole budget | [patch](gen-082.patch) |
| 83 | reject | 0.693 | `e2` | the chaining of an asynchronous load is refused on the loads of its memory variable, the count its own read path is made of, instead of on every reference the variable takes, stores included | [patch](gen-083.patch) |
| 84 | reject | 0.693 | `s1` | the bare same-unit-type register merge, which takes no multiplexer input off anything and adds one input to the write multiplexer of the register the pair lands in, is ranked below the floor weight instead of above it | [patch](gen-084.patch) |
| 85 | reject | 0.693 | `e2` | a function module is characterised with the area of the functional units its own binding allocated, instead of the same constant for every module | [patch](gen-085.patch) |
| 86 | reject | 0.625 | `m1` | the instances a modulo slot still has of a unit are reserved for the operations on the block loop-carried recurrence, so an operation on no recurrence takes one only while enough are left for the recurrence operations ready now | [patch](gen-086.patch) |
| 87 | reject | 0.645 | `m2` | a functional unit has to be worth half a multiplexer, not two, before module binding lets a share of it cost a multiplexer at all | [patch](gen-087.patch) |
| 88 | reject | 0.625 | `e2` | the instance count a bare constraint pattern buys a callee is the one whose parameter-multiplexer levels removed pay for the copies of the module they cost, instead of a written one | [patch](gen-088.patch) |
| 89 | reject | 0.625 | `s1` | a loop-carried PHI is placed at the step the recurrence measures it needs at this II, instead of being pulled back to the start of the modulo stage that step falls in | [patch](gen-089.patch) |
| 90 | reject | 0.645 | `m1` | a share that really grows a multiplexer has to leave both of its operations one multiplexer delay of slack whatever its compatibility weight, not only when that weight is at most threshold1 | [patch](gen-090.patch) |
| 91 | reject | 0.645 | `m2` | a callee becomes one shared module only from three users up, instead of from two, in the dominator allocation | [patch](gen-091.patch) |
| 92 | reject | 0.645 | `e2` | the call delay credited to a caller is the measured delay of the path carrying the returned value inside the module last control step, instead of the longest path inside that step | [patch](gen-092.patch) |
| 93 | reject | 0.655 | `s1` | the inputs of every multiplexer tree are ordered, inside the stock register-before-other split, by how many state transitions each one carries, most first, and the module binding area bar goes back to its stock break-even | [patch](gen-093.patch) |
| 94 | reject | 0.749 | `e2` | the bare wildcard function constraint gives two instances to the single reachable callee with the smallest body and one to every other, instead of one instance to all of them | [patch](gen-094.patch) |
| 95 | reject | 0.622 | `e2` | the input multiplexer of a called module is charged on the edges entering the call, where it stands, instead of on the edges leaving it | [patch](gen-095.patch) |
| 96 | reject | 2.51 | `m1` | an operation is held back from a control step in a non-pipelined block when every consumer of its result is still waiting on an operand that is neither scheduled nor ready | [patch](gen-096.patch) |
| 97 | reject | 0.622 | `m2` | the instance count model weights a calling edge by the caller instances alone, one per instance, instead of by the caller instances times the direct call points on the edge | [patch](gen-097.patch) |
| 98 | reject | 0.622 | `e2` | a phi counts its constant sources as data inputs of the register write multiplexer it becomes, so a loop-carried value initialised by a constant is charged one multiplexer level on the way into its register instead of nothing | [patch](gen-098.patch) |
| 99 | reject | 0.622 | `s1` | the last free instance of a scarce functional unit goes to the ready operation whose result can be consumed in the control step being filled, instead of to the one the mobility order puts first | [patch](gen-099.patch) |
| 100 | reject | 0.633 | `e1` | the bipartite register matcher is charged the bits a merge wastes -- the difference between the two values widths, once for every value already in the register -- on top of the flat affinity rank that is all the stock cost is | [patch](gen-100.patch) |
