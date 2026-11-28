# Code diff trace of `3mm`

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
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "binary",
  "function_proxy": false,
  "hls_div": "as",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_WEIGHTED_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O1",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "sdc",
  "shared_input_registers": true,
  "timing_model": "SIMPLE"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | accept | 0.568 | `i1` | publish a function's single-instance constraint record only when its shared-input mux is deep enough to be worth a register stage | [patch](gen-001.patch) |
| 2 | reject | 0.633 | `i1` | charge a function call the delay its own schedule measured, not the whole clock period | [patch](gen-002.patch) |
| 3 | reject | 0.566 | `i1` | discount only the accumulated combinational margin of a chained SDC path, by a bounded factor that falls with the number of operations on the path | [patch](gen-003.patch) |
| 4 | reject | 0.587 | `i1` | coalesce the highest-affinity non-conflicting storage values before DSATUR colours the register conflict graph, under a hard register-count budget | [patch](gen-004.patch) |
| 5 | reject | 0.579 | `m1` | take the characterization harness off both areas that decide whether a resource is worth sharing | [patch](gen-005.patch) |
| 6 | reject | 0.389 | `m2` | give the SDC chaining constraints their own budget, 0.80 of the clock period, apart from the period that rates the functional units | [patch](gen-006.patch) |
| 7 | reject | 0.378 | `e2` | withhold a module binding compatibility edge when the merge has no affinity and the unit it saves is worth less than three of the multiplexers it pays for | [patch](gen-007.patch) |
| 8 | reject | 0.378 | `s1` | widen the wildcard single-instance constraint to the smallest bound that stops the connection time charging a shared function unit for its own output fan-out | [patch](gen-008.patch) |
| 9 | reject | 0.378 | `m1` | give each chained producer a fixed credit on its combinational delay, so the SDC timing model stops charging a chain the arithmetic sum of every member worst case | [patch](gen-009.patch) |
| 10 | reject | 0.378 | `m2` | let a storage value share a register with one of the same exact width but the other real or non-real class, keeping the signed-unsigned guard | [patch](gen-010.patch) |
| 11 | reject | 0.378 | `e2` | decide a called function single shared instance by counting its body against the interface sharing it would multiplex, in place of a name list and an untested wildcard | [patch](gen-011.patch) |
| 12 | reject | 0.378 | `s1` | register a synthesized function in the library with the area its own binding cost, not the constant that ranks every function below a 32-bit adder | [patch](gen-012.patch) |
| 13 | reject | 0.378 | `e2` | colour the register conflict graph widest value first, so each register is sized by the value that opened it, with the clique binder's compatibility weight as the tie-break | [patch](gen-013.patch) |
| 14 | reject | 0.489 | `m1` | withhold the implicit single-instance cap from a callee with few call sites, so the module binder decides its instance count against the schedule | [patch](gen-014.patch) |
| 15 | reject | 0.378 | `m2` | credit a call to another function with four fifths of the clock budget instead of all of it, so a call no longer owns a whole control step by construction | [patch](gen-015.patch) |
| 16 | reject | 0.378 | `e2` | take the characterization harness off the connection time each chained edge spends against the SDC chaining budget | [patch](gen-016.patch) |
| 17 | reject | – | `s1` | cap each library operation at one more instance than its busiest basic block holds, so the binder leaves slack-based binding for them as it already does for the called functions | [patch](gen-017.patch) |
| 18 | reject | 0.489 | `m1` | charge module binding's sharing gate the delay of the multiplexer sharing adds, not only its area | [patch](gen-018.patch) |
| 19 | reject | 0.489 | `m2` | separate the budget the SDC step-packing test divides by from the clock period it was spelled as, and widen it by a quarter | [patch](gen-019.patch) |
| 20 | reject | 0.489 | `e2` | take the characterization harness off both areas of the sharing-worth ratio, in the one binding test the harness makes wrong | [patch](gen-020.patch) |
| 21 | reject | 0.382 | `s1` | publish a called function as the area its own module binding allocated, not the flat placeholder that tells every caller to copy it | [patch](gen-021.patch) |
| 22 | reject | 0.546 | `e1` | hold a basic blocks multi-way branch only behind the longest delay path that ends inside that same basic block, not behind the longest path leaving the operation anywhere in the loop | [patch](gen-022.patch) |
| 23 | reject | 0.489 | `m1` | charge the sharing-worth test for the literal the shared unit loses, so a pair that folds a constant into its own unit is not credited with a whole unit | [patch](gen-023.patch) |
| 24 | reject | 0.392 | `m2` | narrow the uncapped-callee threshold to the one call count at which withholding the instance cap cannot lose sharing | [patch](gen-024.patch) |
| 25 | reject | 0.489 | `e2` | move an operation off its earliest control step, inside its own slack, so the module binder sees a compatible pair the SDC solution made concurrent | [patch](gen-025.patch) |
| 26 | reject | 0.489 | `s1` | let the silicon duplication wastes overrule the multiplexer delay veto in the clique filter, where the scheduler leaves no slack for any multiplexer to fit | [patch](gen-026.patch) |
| 27 | reject | 0.378 | `e2` | rank the shared-input multiplexers by depth times the bits they carry and buy at most one register stage, the heaviest | [patch](gen-027.patch) |
| 28 | reject | 0.392 | `m1` | price sharing by the multiplexers it really builds, one on every data input port of the shared unit | [patch](gen-028.patch) |
| 29 | reject | 0.378 | `m2` | raise the sharing veto's area threshold to where the harness-corrected scale puts the stock judgement, so a 32-bit adder no longer buys itself a multiplexer | [patch](gen-029.patch) |
| 30 | accept | 0.366 | `e2` | decide the sharing of a called function on the multiplexers it really builds against the body it shares, and publish the honest instance count where that decision is taken here | [patch](gen-030.patch) |
| 31 | reject | 0.368 | `s1` | price the sharing of a unit by every multiplexer it builds, one on each operand port, read from the precision list the unit was specialized with | [patch](gen-031.patch) |
| 32 | reject | 0.543 | `e1` | charge a chained edge out of a contended memory port the multiplexer that contention really builds, instead of the controllers own delay | [patch](gen-032.patch) |
| 33 | reject | 0.366 | `m1` | keep an instance budget behind a shared callee only while one more copy of its body is cheaper than the fan-out multiplexers the honest count charges the schedule | [patch](gen-033.patch) |
| 34 | reject | 0.564 | `m2` | take the first pipelined variant of a multiplier instead of the combinational one whenever both fit the clock | [patch](gen-034.patch) |
| 35 | reject | 0.362 | `e2` | stop offering the binder the collapses that cost more than they save, by packing operations of a unit not worth sharing into one control step wherever that costs no control step | [patch](gen-035.patch) |
| 36 | reject | 0.372 | `s1` | break the register colouring tie on the affinity the netlist pays for, so a value joins the register whose multiplexer input it already shares rather than the one of lowest index | [patch](gen-036.patch) |
| 37 | reject | 0.381 | `e2` | charge a call the area of the body it instantiates, read from the callee own module binding, instead of the constant the library entry called fake | [patch](gen-037.patch) |
| 38 | reject | 0.381 | `e2` | spread the operations of a shareable functional unit over the slack the ASAP schedule already has, keeping a separation only when the loop keeps its control-step count | [patch](gen-038.patch) |
| 39 | reject | 0.381 | `m1` | refuse a module binding merge whose multiplexer lands on one of the longest combinational chains the binder may touch, measured against the datapath rather than against the scheduling budget | [patch](gen-039.patch) |
| 40 | reject | 0.381 | `m2` | publish the implicit wildcard cap as an instance budget of two, so the schedule is not charged for the shared callee output fan-out it was charged for at a count of one | [patch](gen-040.patch) |
| 41 | reject | 0.381 | `e2` | cut the longest combinational chains the schedule allows wherever the cut is free, deciding on the register-to-register delay the netlist really contains instead of a characterized area ratio | [patch](gen-041.patch) |
| 42 | reject | 0.372 | `s1` | join the sources of a multiplexer tree in the order their data arrives, so the late-arriving chained unit sits nearest the target instead of wherever the source list put it | [patch](gen-042.patch) |
| 43 | reject | 0.488 | `m1` | publish the implicit single-instance cap only for a callee its call sites reach from more than one caller, and leave a single-caller callee to module binding | [patch](gen-043.patch) |
| 44 | reject | 0.372 | `m2` | charge the characterized delay model at 0.8 of its stated time, so a control step is priced against the clock budget at the scale the netlist actually meets | [patch](gen-044.patch) |
| 45 | reject | 0.382 | `e2` | build each multiplexer tree against the width every multiplexer in it really carries, pricing a level at its own bits and giving the deep places to the narrow sources | [patch](gen-045.patch) |
| 46 | reject | 0.372 | `s1` | withhold the shared callee input register stage above the call-site count at which the control steps it costs outrun the multiplexer levels it removes | [patch](gen-046.patch) |
| 47 | reject | 0.540 | `e1` | price the sharing of a unit by the multiplexers it really builds, one on each operand port that has a choice to make, and withhold the charge on the ports where every operation of the unit reads the same value | [patch](gen-047.patch) |
| 48 | reject | 0.381 | `m1` | level the control steps a shared unit type occupies, by moving each operation inside the mobility the SDC constraint set leaves it | [patch](gen-048.patch) |
| 49 | reject | 0.381 | `m2` | widen a shared callee published instance count only once its fan-out is as deep as the one this file already calls worth a register stage | [patch](gen-049.patch) |
| 50 | reject | 0.381 | `e2` | decide a called function instance budget where module allocation hands it to the binder, on the body it instantiates against the multiplexers its sharing builds | [patch](gen-050.patch) |
| 51 | reject | 0.381 | `s1` | publish, in the times the SDC solve hands module binding, the multiplexer that sharing itself puts on a unit inputs | [patch](gen-051.patch) |
| 52 | reject | 0.381 | `m1` | let a shared unit choose which operand reaches which port, so that where a commutative operation can be turned round the sharing builds one multiplexer input fewer | [patch](gen-052.patch) |
| 53 | reject | 0.381 | `m2` | hold the per-operand multiplexer charge to units of at most two operand ports, so an address node with more ports keeps the single-multiplexer bill | [patch](gen-053.patch) |
| 54 | reject | 0.381 | `e2` | once the loop's length is settled, spend the slack the solution left on cutting the longest combinational chain it holds, one control step at a time | [patch](gen-054.patch) |
| 55 | reject | 0.499 | `s1` | bind a storage value to the register whose data-in multiplexer it deepens least, and open a register rather than cross into a new multiplexer level | [patch](gen-055.patch) |
| 56 | reject | 0.381 | `e2` | buy the shared callee its input register stage against the depth of its own body, not against an absolute multiplexer depth | [patch](gen-056.patch) |
| 57 | reject | 0.381 | `m1` | break the list scheduler equal-mobility tie on the operand sharing the datapath really contains, instead of the lexicographic order of the two operations names | [patch](gen-057.patch) |
| 58 | reject | 0.371 | `m2` | price module binding sharing vetoes against the clock the netlist must close, not the relaxed one the scheduler was given | [patch](gen-058.patch) |
| 59 | reject | 0.381 | `e2` | decide whether the single-instance cap is published at all on what the forced sharing really builds against the body it shares, weighed per call site and in the body own chain rather than against a constant | [patch](gen-059.patch) |
| 60 | reject | 0.381 | `s1` | charge a call the clock budget its callee own schedule did not use, keeping back the multiplexer the sharing builds, instead of the whole budget whatever the callee is | [patch](gen-060.patch) |
| 61 | reject | 0.381 | `e2` | keep a compatibility edge only while the multiplexers the sharing builds cost less than the one copy of the unit it saves, instead of sorting units into a small class whose weak edges all die and a large class the area veto never touches | [patch](gen-061.patch) |
| 62 | reject | 0.474 | `e1` | publish the implicit single-instance record only where the sharing it forces builds no multiplexer at all, and leave every other callee uncapped for module binding to count | [patch](gen-062.patch) |
| 63 | reject | 0.381 | `e2` | charge the sharing of a unit for the multiplexers this design really builds on it, one on each operand port its own operations disagree on, instead of one 2-to-1 multiplexer whatever the unit is | [patch](gen-063.patch) |
| 64 | reject | 0.381 | `e2` | charge the phi multiplexer the netlist builds on an operation result in the SDC scheduler timing model, the one connection delay this scheduler never asks for | [patch](gen-064.patch) |
| 65 | reject | 0.381 | `e2` | publish the instance count the netlist selectors argue for, counting only the multiplexers conn_binding really builds, in place of the count that silences the delay model fan-out charge | [patch](gen-065.patch) |
| 66 | reject | 0.381 | `m1` | charge a bit level unit the area the netlist builds for it once its constant operand is folded, so the clique covering stops buying a multiplexer to share wiring | [patch](gen-066.patch) |
| 67 | reject | 0.381 | `m2` | raise the SDC chaining budget to 1.10 of the clock period inside sdc_schedule alone, past the cap the resource fraction knob stops at | [patch](gen-067.patch) |
| 68 | reject | 0.381 | `e2` | withhold a compatibility edge when the merge builds at least as much multiplexer as the unit it saves is worth, with the characterization harness taken off the worth | [patch](gen-068.patch) |
| 69 | reject | 0.381 | `s1` | specialize every scalar functional unit at the next width the device is characterized at, so operations that differ only below that step reach binding in one class | [patch](gen-069.patch) |
| 70 | reject | 0.381 | `e2` | give a pipelined loop body its recurrence at the head of a control step, so the work that only feeds the cycle stops lengthening it | [patch](gen-070.patch) |
| 71 | reject | 0.371 | `m1` | keep the value that closes a loop-carried recurrence in a register its own writer drives alone, so the cycle the pipeline cannot hide carries no multiplexer of the binding making | [patch](gen-071.patch) |
| 72 | reject | 0.474 | `m2` | let the binder count the instances of a called function, by tuning the implicit constraint from one instance to unconstrained | [patch](gen-072.patch) |
| 73 | reject | 0.381 | `e2` | hold back the work a pipelined body does not need early, so a value is produced near the operation that reads it and crosses no pipeline stage it need not cross | [patch](gen-073.patch) |
| 74 | reject | 0.381 | `s1` | choose the operand orientation of every commutative operation sharing a functional unit instance, so the instance two input ports carry as few distinct sources as the binding allows | [patch](gen-074.patch) |
| 75 | reject | 0.371 | `m1` | spend the budget that hides a shared callee output fan-out on the one callee whose own body is the deepest chain of operations, and keep the honest single instance everywhere else | [patch](gen-075.patch) |
| 76 | reject | 0.371 | `m2` | make a unit area cover four multiplexers of its own precision, not one, before the binder will share it | [patch](gen-076.patch) |
| 77 | reject | 0.371 | `e2` | decide the recurrence isolation on the multiplexer inputs it really takes off and the registers it really costs, and take it off the invocation where no writer instance is readable | [patch](gen-077.patch) |
| 78 | reject | 0.377 | `s1` | hand the instance count of the shared callee whose body is the deepest chain over to module binding, rather than publish a cap this step wrote before there was a schedule to weigh it against | [patch](gen-078.patch) |
| 79 | reject | 0.474 | `e2` | charge the phi multiplexer only where the phi closes a loop-carried recurrence, so the schedule budgets the cycle the pipeline cannot hide and stops paying for the multiplexers it overlaps | [patch](gen-079.patch) |
| 80 | reject | 0.540 | `e1` | offer module binding the collapses the schedule refuses for nothing, by separating the operations of a unit whose sharing really pays when the SDC solution leaves them in one control step | [patch](gen-080.patch) |
| 81 | reject | 0.362 | `m1` | keep the instance budget behind a shared callee whose call sites can never be live together, because a budget the clique covering cannot spend costs nothing and the fan-out charge it takes off the schedule is then free | [patch](gen-081.patch) |
| 82 | reject | 0.362 | `m2` | quote the tolerance that forgives a resource barely bigger than the multiplexer that would share it as a share of that multiplexer, not as four absolute area units | [patch](gen-082.patch) |
| 83 | reject | 0.362 | `e2` | charge every chained dependence for the multiplexer that sharing the target unit puts on the operand port the edge enters | [patch](gen-083.patch) |
| 84 | reject | 0.384 | `s1` | price the area veto of module binding against the multiplexers the pair really builds, not against the one multiplexer the bar assumed | [patch](gen-084.patch) |
| 85 | reject | 0.381 | `e2` | charge the module binder the multiplexer tree a clique covering can really build on the unit types that close a loop-carried recurrence, instead of the one two-to-one multiplexer it charges every type alike | [patch](gen-085.patch) |
| 86 | reject | 0.381 | `e2` | ask the SDC schedule to separate the concurrent operation pairs a module binding could then fold onto one unit, everywhere except on the loop-carried recurrence | [patch](gen-086.patch) |
| 87 | reject | 0.483 | `e2` | refuse a sharing that puts a multiplexer on a loop-carried recurrence unless the unit is worth more than one multiplexer by the harness-corrected ratio | [patch](gen-087.patch) |
| 88 | reject | 0.496 | `m1` | hand the instance decision for a shared callee to the clique covering wherever its call sites never contend and its body is not the deepest one this step sees, because only a body that fills a control step can make the covering refuse to share it | [patch](gen-088.patch) |
| 89 | reject | 0.362 | `m2` | widen the list scheduler's step-boundary tolerance, so an operation whose inputs are ready inside a tenth of the control step still counts as starting at the step boundary | [patch](gen-089.patch) |
| 90 | reject | 0.366 | `e2` | price a multiplexer saved at the consumer as a multiplexer in the clique filter area test, not as a whole functional unit, and credit it whether or not the merge builds more multiplexers than it saves | [patch](gen-090.patch) |
| 91 | reject | 0.362 | `s1` | weigh one copy of a shared callee body against the multiplexers one more call site builds, not against the multiplexers every call site past the first builds | [patch](gen-091.patch) |
| 92 | reject | 0.381 | `e2` | admit a chain into a shared memory unit when the address multiplexer it crosses still fits its share of the clock budget, instead of refusing every such chain | [patch](gen-092.patch) |
| 93 | reject | 0.375 | `e2` | carry the recurrence isolation onto the parent line and gate it on a known writing instance, so the preliminary register binding the module binder prices itself from stays the stock one | [patch](gen-093.patch) |
| 94 | reject | 0.386 | `e2` | withhold the implicit single-instance cap from one callee only, the one whose own body is the deepest chain of operations, and keep it on every other callee | [patch](gen-094.patch) |
| 95 | accept | 0.361 | `m1` | take the characterization harness off every area this component credits, so the binder weighs the logic a unit and its multiplexers really carry | [patch](gen-095.patch) |
| 96 | reject | 0.362 | `m2` | forgive an estimated chain fifteen percent of a control step before the SDC scheduler charges it another one | [patch](gen-096.patch) |
| 97 | reject | 0.362 | `e2` | price the sharing of a called function per copy of the body it avoids, and charge it only for the parameter ports the call points really multiplex | [patch](gen-097.patch) |
| 98 | reject | 0.362 | `s1` | charge a chained edge leaving a shared unit one multiplexer level, not a tree deep enough to select among every operation that shares the instance | [patch](gen-098.patch) |
| 99 | reject | 0.518 | `e2` | spend the whole control step of chaining budget on the chain that closes a loop-carried recurrence, and cut every other chain at three quarters of the step | [patch](gen-099.patch) |
| 100 | reject | 0.518 | `e1` | weigh a sharing decision on the logic a unit and its multiplexers really carry, and on the multiplexers the pair really builds, in the two tests this component takes that decision with | [patch](gen-100.patch) |
