# Code diff trace of `2mm`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 2.0,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.8,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "NR",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "BIPARTITE_MATCHING",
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
| 1 | reject | 0.606 | `i1` | budget a wildcard-constrained shared function by the most calls to it in one basic block, capped at two, instead of a flat one instance | [patch](gen-001.patch) |
| 2 | reject | 0.901 | `i1` | credit every operation the delay of its real operand width instead of the delay of the rounded-up library unit it was mapped onto | [patch](gen-002.patch) |
| 3 | reject | 0.606 | `i1` | stop an operation that has a whole control step of static mobility from chaining into a control step that is already half full | [patch](gen-003.patch) |
| 4 | reject | 0.595 | `i1` | charge a register merge the flip-flops it adds and let the old affinity score only break the remaining ties | [patch](gen-004.patch) |
| 5 | reject | 0.595 | `m1` | charge a bounded call the measured end of the called module last control step instead of the whole clock budget | [patch](gen-005.patch) |
| 6 | reject | 0.593 | `m2` | charge the chaining tests two and a half times the output-mux term instead of once | [patch](gen-006.patch) |
| 7 | reject | 0.601 | `e2` | charge a register merge the input multiplexer it adds, counting one data input per writing functional unit instance, above the flip-flop term and above affinity | [patch](gen-007.patch) |
| 8 | reject | 0.627 | `s1` | leave a wildcard-constrained function unconstrained when no basic block holds more than one call to it, and keep the single instance only where calls really compete | [patch](gen-008.patch) |
| 9 | reject | 0.591 | `m1` | start a chain that begins at a shared functional unit after that unit input multiplexer instead of at the control step boundary | [patch](gen-009.patch) |
| 10 | reject | 0.591 | `m2` | charge a multiplexer a margin above the area of its own rows in both places module binding prices a merge | [patch](gen-010.patch) |
| 11 | reject | 0.591 | `e2` | register the single instance of a wildcard-constrained function as a shared function, so the input multiplexer its call sites force is charged | [patch](gen-011.patch) |
| 12 | reject | – | `s1` | hand every single cycle combinational datapath unit back a fixed share of its own logic delay, so a chain of plain logic is budgeted for what the backend really builds | [patch](gen-012.patch) |
| 13 | accept | 0.589 | `m1` | price a shared unit grouping by the multiplexer inputs it creates, where the constrained-resource path prices every grouping the same | [patch](gen-013.patch) |
| 14 | reject | 0.591 | `m2` | lift the floor of the shared-function instance budget from one to two and its ceiling from two to four, so a function the per-basic-block count cannot see competing with itself still gets a second instance | [patch](gen-014.patch) |
| 15 | reject | 0.591 | `e2` | price a merge by the input ports that really get a multiplexer instead of the two the normalized area assumes | [patch](gen-015.patch) |
| 16 | reject | 0.591 | `s1` | test chaining into a multi-cycle operation by when its operands arrive, where the model has already absorbed the chaining offset into its execution time | [patch](gen-016.patch) |
| 17 | reject | 0.594 | `m1` | charge a function pinned to a finite instance count for the caller controller and shared-unit multiplexer in front of it, by shortening the scheduling clock its own schedule works against | [patch](gen-017.patch) |
| 18 | reject | 0.764 | `m2` | give the fallback connection offset the relative form the device data uses, so a chained pair of operations is charged a wire instead of nothing | [patch](gen-018.patch) |
| 19 | reject | 0.591 | `e2` | break a scheduling priority tie by the multiplexer inputs the order creates instead of by the operation name | [patch](gen-019.patch) |
| 20 | accept | 0.581 | `s1` | order the sources of a multiplexer tree by the width they carry, so that wide sources meet in one subtree instead of being spread over all of them | [patch](gen-020.patch) |
| 21 | reject | 0.585 | `e1` | charge a value chained into a shared functional unit the input multiplexer it has to cross, the symmetric counterpart of the output multiplexer the connection model already charges the producer | [patch](gen-021.patch) |
| 22 | reject | 0.612 | `m1` | defer by one control step, in a pipelined body, an operation that starts its control step and kills no operand, so that it stops holding a live value longer than it has to | [patch](gen-022.patch) |
| 23 | reject | 0.599 | `m2` | price a register input multiplexer beside the affinity score instead of above it, at three clique members worth, so the producer term only redirects a value between cliques affinity already rates close | [patch](gen-023.patch) |
| 24 | reject | 0.598 | `e2` | move scheduling clock budget from the pinned callees to the caller that reaches them, taking from each callee the multiplexer levels its own call points build in front of it | [patch](gen-024.patch) |
| 25 | reject | 0.593 | `s1` | cap the interconnect delay a chain may accumulate inside one control step at the bound bambu already uses for one load connection, so the links after the first stop compounding worst cases | [patch](gen-025.patch) |
| 26 | reject | 0.590 | `m1` | order the sources of a multiplexer tree by when they arrive, so that the edge-stable constants and parameters join the registers at the deep end and the chained functional-unit output takes the single level in front of the root | [patch](gen-026.patch) |
| 27 | reject | 0.770 | `m2` | stop the bare wildcard capping a function some basic block already calls twice, and keep the cap only where calls never compete | [patch](gen-027.patch) |
| 28 | reject | 0.587 | `e2` | charge a dependence edge for the multiplexer in front of the consumer own shared unit, which the connection model prices at zero | [patch](gen-028.patch) |
| 29 | reject | 0.581 | `s1` | order a multiplexer tree by when its sources arrive only in front of a shared functional unit, and leave the select-limited register-input trees at the stock order | [patch](gen-029.patch) |
| 30 | reject | 0.590 | `m1` | charge the caller of a pinned callee for the input multiplexer it drives in front of the shared unit, by shortening the scheduling clock its own chains are packed into | [patch](gen-030.patch) |
| 31 | reject | 0.594 | `m2` | give the pipelined-unit admission test a margin for the width gap between a template characterization and the narrower instance that gets built | [patch](gen-031.patch) |
| 32 | reject | 0.594 | `e2` | among operations the list scheduler rates equally urgent, take first the one whose operands the functional unit it competes for has already been given, so the multiplexer in front of that unit gains no new input | [patch](gen-032.patch) |
| 33 | reject | 0.594 | `s1` | charge a pinned callee for its front end in proportion to the cut points its own schedule has, so the charge is spent where a schedule can answer it | [patch](gen-033.patch) |
| 34 | reject | 0.591 | `e1` | price the multiplexer that gates a compatibility edge by the widest value the unit really carries instead of the precision the unit is declared with | [patch](gen-034.patch) |
| 35 | reject | 0.591 | `e2` | break a tie in the list scheduler by the multiplexer inputs the co-scheduling it forces would leave behind, where the queue breaks it by operation name | [patch](gen-035.patch) |
| 36 | reject | 0.581 | `m1` | restrict the arrival-time ordering of multiplexer-tree sources to the ports that feed a functional unit, and restore the stock depth split at every other port | [patch](gen-036.patch) |
| 37 | reject | 0.590 | `m2` | take the memory delay correction coefficient to zero, so a BRAM access is charged its full characterized delay instead of being credited one multiplexer level of it | [patch](gen-037.patch) |
| 38 | reject | 0.590 | `e2` | break a list-scheduling priority tie by the multiplexer inputs the pick creates, taking the candidate that shares the fewest data-flow sources with the operations of its unit type already started in this control step | [patch](gen-038.patch) |
| 39 | reject | 0.590 | `s1` | order the sources of a multiplexer tree by the number of activation terms each would add to a selector, fewest first, so that the small decode cones sit at the deep end and the large ones ride the free second input one level under the root | [patch](gen-039.patch) |
| 40 | accept | 0.568 | `m1` | charge a pinned callee for the front end it sits behind, sized by the multiplexer its own call sites build, instead of by a flat constant | [patch](gen-040.patch) |
| 41 | reject | 0.585 | `m2` | halve the connection time and controller correction charged on each chained edge inside a control step, which the list scheduler accumulates along the whole chain | [patch](gen-041.patch) |
| 42 | reject | 0.584 | `e2` | give the true input of every node of a multiplexer tree to the side that asserts fewer distinct transitions, so the controller builds the smaller of the two select cones | [patch](gen-042.patch) |
| 43 | reject | 0.581 | `s1` | price the front end a pinned callee sits behind in nanoseconds read from the technology library, instead of as a share of its clock | [patch](gen-043.patch) |
| 44 | reject | 0.596 | `e2` | price sharing a functional unit by the multiplexers it really builds, one for each operand port whose sources differ, instead of by a flat single multiplexer | [patch](gen-044.patch) |
| 45 | reject | 0.588 | `m1` | charge a register merge the input it adds to the register write multiplexer, as the set growth it is, and let flip-flops and affinity decide only among merges of equal fan-in | [patch](gen-045.patch) |
| 46 | accept | 0.532 | `m2` | budget a pinned callee for the depth its own delay model reads into it as well as for the front end it sits behind, so the shared adder closes in one state | [patch](gen-046.patch) |
| 47 | reject | – | `e2` | price the part of the clock a control step cannot use in nanoseconds read from the technology library, instead of as a share of the period | [patch](gen-047.patch) |
| 48 | reject | – | `s1` | charge the steering delay of a chain once per control step instead of once per chained edge, so a deep chain is not priced as if it crossed one multiplexer per operation | [patch](gen-048.patch) |
| 49 | reject | – | `e1` | pin a shared function to the instances its concurrent call points need, bounded by the depth of the multiplexer its sharing builds, and give each instance the clock correction for the tree it really sits behind | [patch](gen-049.patch) |
| 50 | reject | 0.604 | `e2` | price the bar that says a unit is too cheap to share by the multiplexer sharing really builds, one per data input port, where the bar prices every unit at one multiplexer | [patch](gen-050.patch) |
| 51 | reject | 0.554 | `m1` | bound the number of delay-carrying operations the list scheduler may chain into one control step, in the functions whose control steps become real states | [patch](gen-051.patch) |
| 52 | reject | 0.554 | `m2` | let the merge of two small functional units cost one new multiplexer instead of none, in the module binding compatibility test | [patch](gen-052.patch) |
| 53 | reject | – | `e2` | credit back the register launch edge the library folds into every unit but a chained consumer never crosses, once per chained edge | [patch](gen-053.patch) |
| 54 | reject | 0.532 | `s1` | charge an operation that several functional units could implement one use spread over them, instead of a whole use against every one, in the loop resource bound | [patch](gen-054.patch) |
| 55 | reject | 0.612 | `e2` | price every candidate merge of a multiplexer tree by the multiplexer it would create and join the cheapest pair, instead of joining whichever two entries the queue offers | [patch](gen-055.patch) |
| 56 | reject | – | `m1` | size a pinned callee to the number of its call points that share one caller basic block, instead of to the flat count its constraint names | [patch](gen-056.patch) |
| 57 | reject | 0.682 | `m2` | double the per-edge connection and controller charge the list scheduler accumulates along a chain inside one control step | [patch](gen-057.patch) |
| 58 | reject | 0.561 | `e2` | price the allowance that lets two small functional units merge in the library own area units, and give none to a merge that would make a constant operand runtime-variable | [patch](gen-058.patch) |
| 59 | reject | – | `s1` | give a pinned callee a larger scheduling budget the deeper the multiplexer it is reached through, turning the per-level term from a charge into a credit | [patch](gen-059.patch) |
| 60 | reject | 0.604 | `e2` | charge an edge into a call with registered inputs the output multiplexer of the unit that produced the operand as well as the call site multiplexer in front of the callee | [patch](gen-060.patch) |
| 61 | reject | 0.602 | `e2` | charge a register merge the functional unit input ports it adds to the read multiplexers, above the flip-flop term and above affinity | [patch](gen-061.patch) |
| 62 | reject | 0.552 | `e1` | budget a pinned callee at one caller control step less the front end its sharing really builds, priced from the technology library and restated in the delay model own units | [patch](gen-062.patch) |
| 63 | reject | – | `m1` | give a pinned callee the instances a pipelinable loop needs where it alone bounds that loop initiation interval, and no more | [patch](gen-063.patch) |
| 64 | reject | 0.636 | `m2` | charge the connection time and the controller correction on each chained edge in the units the rest of the list scheduler budget is spent in, by weighting them at the measured model inflation | [patch](gen-064.patch) |
| 65 | reject | 0.552 | `e2` | reserve the caller front end on top of a pinned callee budget instead of taking it out of it, counting both multiplexed halves a call crosses | [patch](gen-065.patch) |
| 66 | reject | 0.552 | `s1` | price the multiplexer a shared functional unit builds by the sources one instance really selects between, spreading each operation over the units that compete for it and never rounding a real multiplexer down to none | [patch](gen-066.patch) |
| 67 | reject | 0.585 | `e2` | charge an operation for the input multiplexer its own pinned unit really builds, counted from the uses one instance carries, instead of the flat scheduling margin charged to every complex operation alike | [patch](gen-067.patch) |
| 68 | reject | 0.561 | `m1` | take the schedule unused headroom out of the slack a module binding merge may spend on a multiplexer, so a merge is paid for against the chain the design really builds instead of against the clock | [patch](gen-068.patch) |
| 69 | reject | 0.561 | `m2` | floor the controller delay at the library delay of the 32 bit multiplexer the state register drives, instead of at 1.5 setup hold times | [patch](gen-069.patch) |
| 70 | reject | 0.538 | `e2` | let a memory access chain behind the loads that feed it until the loads ending in that control step already hold every port the memory unit has, instead of behind the first one of them | [patch](gen-070.patch) |
| 71 | reject | 0.544 | `s1` | charge a register merge the new input it adds to that register multiplexer tree, so a storage value joins the register its own source already reaches | [patch](gen-071.patch) |
| 72 | reject | – | `e2` | pin a shared function to as many instances as the busiest basic block calling it really needs, instead of to a flat one, and size its front end per instance | [patch](gen-072.patch) |
| 73 | reject | – | `e2` | charge a chained consumer the input multiplexer its own shared functional unit really builds, counted from the operations one instance carries and priced at the width that instance carries | [patch](gen-073.patch) |
| 74 | reject | 0.540 | `m1` | charge a register merge the inputs it adds to the multiplexers in front of the functional unit ports the joining value is read by, as well as the one on the register own data input | [patch](gen-074.patch) |
| 75 | reject | – | `m2` | budget a pinned callee at 2.6 times the caller clock instead of 2.1, to test whether the budget is inert above the edge where the callee closes in one state | [patch](gen-075.patch) |
| 76 | reject | 0.544 | `e2` | charge a call to a pinned callee the input multiplexer its own call points build, the half of a shared unit sharing cost that is priced at nothing | [patch](gen-076.patch) |
| 77 | reject | 0.561 | `s1` | charge a register merge the multiplexer level its new input builds, so a value joins a register whose tree has room before it joins one whose tree must deepen | [patch](gen-077.patch) |
| 78 | reject | 0.552 | `e2` | budget a pinned callee at one caller control step in model units plus the front end its sharing really builds, counted from the call graph alone with no technology library or basic block probe | [patch](gen-078.patch) |
| 79 | reject | 0.592 | `e2` | price a merge of a functional unit at the multiplexer its sharing really builds, one level on every data input port it has, instead of at a single multiplexer | [patch](gen-079.patch) |
| 80 | reject | 0.604 | `e1` | pick, among the ready operations the mobility metric calls equally urgent, the one that adds the fewest new sources to the input multiplexer of the shared functional unit about to take it | [patch](gen-080.patch) |
| 81 | reject | 0.535 | `e2` | budget a pinned callee at one caller control step in model units less the front end its sharing really builds, on the compiler that orders multiplexer sources by arrival time | [patch](gen-081.patch) |
| 82 | reject | 0.593 | `e2` | charge a functional unit the write-multiplexer source one more instance of it really builds, so the merge test prices replication as well as sharing | [patch](gen-082.patch) |
| 83 | reject | 0.535 | `m1` | serve a control step functional unit types in the order of the work one instance of each really has to carry in this basic block, bottleneck first, instead of fastest first | [patch](gen-083.patch) |
| 84 | reject | 0.532 | `m2` | rate a multiplexer source by the depth it can afford rather than by when it arrives, so only a register keeps the deep end of the tree | [patch](gen-084.patch) |
| 85 | reject | – | `e2` | restate a called module recorded execution time from the clock budget its own schedule was packed against into the caller own budget | [patch](gen-085.patch) |
| 86 | reject | 0.535 | `s1` | among the ready operations of one functional unit that tie on priority, serve first the one that is the last unscheduled reader of the most of its operands, so the values the step is done with stop at its boundary | [patch](gen-086.patch) |
| 87 | reject | 0.545 | `m1` | carry the depth rating through the multiplexer tree, so a multiplexer is put back where its own two inputs rate it instead of at the shallow end | [patch](gen-087.patch) |
| 88 | reject | 0.532 | `m2` | raise the per-level front end share and the model inflation together, so the adder budget moves alone from 21.25 to 21.50 and the multiplier is held on 21.00 | [patch](gen-088.patch) |
| 89 | reject | 0.532 | `e2` | charge the list scheduler half of every multiplexer delay it only estimates, keeping the characterized execution times whole | [patch](gen-089.patch) |
| 90 | reject | 0.548 | `s1` | rate a multiplexer source by the decode its selector costs as well as by its own data path, so the source that drives this port in the fewest states takes the deep end | [patch](gen-090.patch) |
| 91 | reject | 0.532 | `e2` | budget a pinned callee at one restated caller control step less the front end its sharing really builds, charged after the restatement at the library price instead of inside it | [patch](gen-091.patch) |
| 92 | reject | 0.532 | `m1` | charge the carry a producer merges into its consumer only where the consumer has a carry chain of its own, and nothing where its result is pure bit steering | [patch](gen-092.patch) |
| 93 | reject | 0.532 | `m2` | charge only half of the modelled multiplexer delay against an operation slack when the module binder builds its compatibility graph | [patch](gen-093.patch) |
| 94 | reject | – | `e2` | pin a shared callee to as many instances as its own front-end measurement says its input tree needs, so the tree keeps one multiplexer level instead of paying for a second | [patch](gen-094.patch) |
| 95 | reject | – | `s1` | give a shared function module the instances the hottest pipelinable loop really issues of it, instead of the count the call graph pinned it to without looking inside the loop | [patch](gen-095.patch) |
| 96 | reject | – | `e2` | grant a control step a chain overrun no larger than the connection time estimated along that chain, and record the operation as ending at the step boundary | [patch](gen-096.patch) |
| 97 | reject | 0.532 | `m1` | charge a pinned callee for the one stage its result is steered through on the way out, as well as for the tree its operands are selected through on the way in | [patch](gen-097.patch) |
| 98 | reject | 0.532 | `m2` | credit module binding with 0.6 of the library multiplexer on a standard-cell target, so a unit worth 1.2 multiplexers rather than 2 is allowed to be shared | [patch](gen-098.patch) |
| 99 | reject | 0.532 | `e2` | release a successor of a pure memory ordering edge one initiation interval after the access was taken, instead of when the result it never reads lands | [patch](gen-099.patch) |
| 100 | reject | 0.532 | `s1` | choose which operand of every commutative operation goes to which input port of the functional unit instance it shares, through the swapped-ports predicate that bambu reads in two passes and never sets | [patch](gen-100.patch) |
