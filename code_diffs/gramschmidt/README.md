# Code diff trace of `gramschmidt`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 2.0,
  "constdiv_lowering_mode": "linarch",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "area",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "binary",
  "function_proxy": false,
  "hls_div": "none",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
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
| 1 | reject | 0.752 | `i1` | function_allocation: rank the wildcard-constrained callees by body size and give the cheapest half two instances instead of one | [patch](gen-001.patch) |
| 2 | accept | 0.698 | `i1` | module_allocation: cap a carry chain operation at what the same library credits the comparison of the same width, instead of its own ripple carry characterization | [patch](gen-002.patch) |
| 3 | reject | 0.752 | `i1` | scheduling: list scheduling holds a mobile operation out of a control step that already runs one instance of its functional unit type | [patch](gen-003.patch) |
| 4 | reject | 0.786 | `i1` | binding: two storage values of exactly the same width may share a register whatever their scalar class, instead of having to agree on signedness and on integer versus real | [patch](gen-004.patch) |
| 5 | reject | – | `m1` | module_allocation: cap a select operation at what the same library credits its own multiplexer gate of the same width, instead of its own select characterization | [patch](gen-005.patch) |
| 6 | reject | 0.698 | `m2` | scheduling: let the modulo schedule search try an initiation interval four times longer before it gives the interval up | [patch](gen-006.patch) |
| 7 | accept | 0.659 | `e2` | binding: read the bar below which a unit is too cheap to share off the ranking of this function own candidate units by area in multiples of their mux, instead of a fixed two muxes | [patch](gen-007.patch) |
| 8 | reject | 0.698 | `s1` | function_allocation: read the bare wildcard constraint instance count off the call structure, as the most call points to the callee any one basic block holds, instead of one instance whatever the program looks like | [patch](gen-008.patch) |
| 9 | reject | 0.646 | `m1` | scheduling: each basic block keeps the narrowest chaining window that still closes it in the same number of control steps | [patch](gen-009.patch) |
| 10 | reject | 0.692 | `m2` | binding: read the cheap-to-share bar at the median of this function own candidate units by normalized area instead of the 75th percentile, so that only a unit cheaper than its own multiplexer is refused | [patch](gen-010.patch) |
| 11 | reject | 0.765 | `e2` | function_allocation: leave the callee this design own body size ranking calls cheapest to duplicate with no instance constraint at all, so that module binding decides its instance count on slack instead of being told to share it | [patch](gen-011.patch) |
| 12 | reject | 0.630 | `s1` | module_allocation: bound what a call costs the last control step of its caller by the longest register to register path the callee own schedule measured, instead of the whole clock period | [patch](gen-012.patch) |
| 13 | reject | 0.664 | `m1` | binding: refuse the merge of a cheap functional unit only when one of its two operations has less slack than the multiplexer the merge adds, as the refusal beside it already does, instead of refusing every such merge whatever slack the schedule left | [patch](gen-013.patch) |
| 14 | reject | 0.630 | `m2` | function_allocation: keep one shared instance of a callee in its only caller, instead of handing the callee back whenever fewer than two functions call it | [patch](gen-014.patch) |
| 15 | reject | 0.630 | `e2` | module_allocation: bound every mux tree charged into a connection delay by the limit the load branch beside them already uses, instead of charging three of the four in full | [patch](gen-015.patch) |
| 16 | reject | 0.630 | `s1` | scheduling: reserve the multiplexer in front of a phi register once, in the control step the block exits in, instead of in the step of every operation a phi reads | [patch](gen-016.patch) |
| 17 | reject | 0.630 | `m1` | function_allocation: spend the bare wildcard instance cap only on the callees the caller really shares, those reached from at least two call points, and leave a callee reached from one call point unconstrained | [patch](gen-017.patch) |
| 18 | reject | 0.630 | `m2` | module_allocation: scale the carry chain bound by the all-prefix depth ratio of the operation own width instead of the flat factor two that ratio only reaches at infinite width | [patch](gen-018.patch) |
| 19 | reject | 0.630 | `e2` | scheduling: charge the control step of a non-pipelined multi-cycle operation whose unit registers its primary inputs with the chain that reaches that register, instead of the whole last stage the library prices at a full clock period | [patch](gen-019.patch) |
| 20 | reject | 0.630 | `s1` | binding: charge the clique filter the controller decode delay once for every multiplexer select the merge hangs off it, instead of once however wide the tree | [patch](gen-020.patch) |
| 21 | reject | 0.834 | `e1` | module_allocation: price a 2:1 multiplexer at the one gate level it is, bounded by the comparison of the same width divided by its prefix depth, instead of the MUX2_GATE characterization | [patch](gen-021.patch) |
| 22 | reject | 0.630 | `m1` | scheduling: charge a memory access that is still live when a control step opens to the ports of the memory it reaches, instead of to a design-wide one-access-per-step bit | [patch](gen-022.patch) |
| 23 | reject | 0.630 | `m2` | binding: charge a merge the multiplexers of model slack the model period is inflated by, instead of the one multiplexer a margin of exactly 1.0 charges | [patch](gen-023.patch) |
| 24 | reject | 0.643 | `e2` | function_allocation: give a single-caller callee whose own body carries a loop the register boundary the stock pass only ever gives a callee two callers have to share | [patch](gen-024.patch) |
| 25 | reject | 0.630 | `s1` | scheduling: place a loop-carried PHI at the step the dependence itself requires, instead of flooring that step to a multiple of the initiation interval and giving up the interval when the floored step breaks the dependence | [patch](gen-025.patch) |
| 26 | reject | 0.650 | `e2` | binding: let chordal register coloring spend the freedom the conflict graph leaves on the affinity between storage values, giving each value the register holding the value it is most compatible with instead of the lowest numbered free one | [patch](gen-026.patch) |
| 27 | reject | 0.650 | `m1` | function_allocation: tell the allocator the module budget the call graph proves is enough for each unshared callee, its number of direct call points, instead of leaving every called function unbounded | [patch](gen-027.patch) |
| 28 | accept | 0.600 | `m2` | module_allocation: price one multiplexer level at what the same library credits its one bit multiplexer, instead of what it credits the multiplexer of the whole word | [patch](gen-028.patch) |
| 29 | reject | 0.648 | `e2` | binding: let chordal register coloring leave its smallest free colour only where the connection binding provably collapses two sources into one multiplexer input, instead of wherever the compatibility ladder ranks one open colour above another | [patch](gen-029.patch) |
| 30 | reject | 1.41 | `s1` | function_allocation: give every standard functional unit the library prices above the multiplexer of the word width a declared module budget, instead of leaving all of them unbounded | [patch](gen-030.patch) |
| 31 | reject | 0.590 | `m1` | module_allocation: bound the controller delay by the gate levels the state encoding forces on the control decode, instead of a fraction of a 16 bit multiplier floored at 1.5 setup and hold | [patch](gen-031.patch) |
| 32 | reject | 0.588 | `m2` | scheduling: let one control step of waiting be worth one control step of priority in the dynamic mobility metric, instead of the thousand sub-step units ASLAP measures time in | [patch](gen-032.patch) |
| 33 | reject | 0.588 | `e2` | function_allocation: give a callee whose own body carries a loop one instance per call point, instead of the single instance the blanket function constraint pins every callee to whatever its body costs | [patch](gen-033.patch) |
| 34 | accept | 0.566 | `s1` | module_allocation: price a multiplexer by the per bit slope of the library own multiplexer series, instead of the series absolute number with the characterization constant every cell in the library carries | [patch](gen-034.patch) |
| 35 | reject | 0.724 | `e1` | scheduling: list scheduling holds a mobile operation out of a control step that already runs a unit ranked in the expensive half of this function own candidates by the area left once the library characterization harness cancels | [patch](gen-035.patch) |
| 36 | reject | 0.560 | `m1` | binding: run the preliminary register bindings module binding prices its candidate merges over with the stock colouring, and spend the affinity only on the binding that reaches the netlist | [patch](gen-036.patch) |
| 37 | reject | 0.575 | `m2` | module_allocation: price a sum at one of the carry chains its own library comparison measures instead of two, because the backend builds the adder as a ripple chain of library full and half adder cells and not as a parallel prefix tree | [patch](gen-037.patch) |
| 38 | reject | 0.544 | `e2` | scheduling: let an operation take the control step a store ends in when no value flows from the store and the two accesses land in different memory units, instead of refusing that step to every successor of a store | [patch](gen-038.patch) |
| 39 | reject | 0.575 | `s1` | binding: let each member of a candidate clique keep the slack of its own control step, instead of charging it the offset at which the clique latest starting member starts | [patch](gen-039.patch) |
| 40 | reject | 0.748 | `e2` | function_allocation: withhold the bare wildcard resource constraint from a callee whose call structure already allows one instance at a time, instead of asking for one instance whatever the program looks like | [patch](gen-040.patch) |
| 41 | reject | 0.546 | `m1` | scheduling: order two equally mobile ready operations by the deadline their own ALAP measured, instead of by which of their statement names comes first in the alphabet | [patch](gen-041.patch) |
| 42 | reject | 0.546 | `m2` | binding: rank the register affinity by the multiplexer it saves -- the same unit instance having written both values above the complex operation port match, and the three port labels equally -- instead of by the raw compatibility weight | [patch](gen-042.patch) |
| 43 | reject | 0.692 | `e2` | function_allocation: register the parameters of the one shared single-instance callee whose call sites sit behind more than one multiplexer level, the callee the backend chains into its caller's control step | [patch](gen-043.patch) |
| 44 | reject | 0.574 | `s1` | module_allocation: ask the sharing test about the structures, by taking the width-proportional characterization harness off both sides of the normalized area, so the answer no longer reverses with the operand width | [patch](gen-044.patch) |
| 45 | reject | 0.561 | `m1` | binding: give chordal register coloring the other side of the multiplexer, crediting a colour whose value is read by the same input port of the same functional unit instance, because that port keeps one multiplexer input per distinct register that feeds it | [patch](gen-045.patch) |
| 46 | reject | 0.575 | `m2` | function_allocation: let a function constraint that names no count admit two instances of a called function instead of one, so that the call sites of one shared soft float unit can split the multiplexer tree in front of it | [patch](gen-046.patch) |
| 47 | reject | 0.540 | `e2` | module_allocation: charge the connection out of an unbounded unit type the multiplexer module binding will leave in front of the instances it merges it into, instead of the bare wire the model credits a type whose count it never bounded | [patch](gen-047.patch) |
| 48 | reject | 0.768 | `s1` | scheduling: bound how many complex combinational operations list scheduling puts in series inside one control step, instead of filling the step until the believed delay budget is spent | [patch](gen-048.patch) |
| 49 | reject | 0.725 | `e1` | function_allocation: bound how many instances of each numerous datapath operation type module allocation admits, at the most operations of it any one block of the deepest loop level holds, instead of leaving every type unbounded | [patch](gen-049.patch) |
| 50 | reject | 0.597 | `e2` | module_allocation: price every operation that sits on the same width-W carry propagation from the one library unit that measures it, counting the prefix depth it needs in levels and the gate levels it needs around it | [patch](gen-050.patch) |
| 51 | reject | 0.524 | `m1` | scheduling: give every unbounded unit type a width budget of one control step, the ceiling of its operations over the region dependence height, so a step buys only as many instances of a type as the critical path can use | [patch](gen-051.patch) |
| 52 | reject | 0.544 | `m2` | binding: let module binding share a small functional unit when the merge costs one multiplexer, instead of only when it costs none | [patch](gen-052.patch) |
| 53 | reject | 0.993 | `e2` | module_allocation: refuse to chain a producer and its consumer when one instance of their shared unit type could have carried both, because a functional unit runs one operation per control step and chaining them makes them conflict in module binding | [patch](gen-053.patch) |
| 54 | reject | 0.754 | `s1` | scheduling: cap how much of the resource clock period one control step may fill by chaining operations behind each other, at half of it or the widest single operation of the region, whichever is larger, and only outside the loop pipelining path | [patch](gen-054.patch) |
| 55 | reject | 0.671 | `e2` | binding: let two storage values of exactly the same bit width share one register whatever their declared type is, instead of refusing every pair whose signed-integer or real flag differs | [patch](gen-055.patch) |
| 56 | reject | – | `e2` | function_allocation: bound how many instances of each datapath operation type module allocation admits, at the most operations of it any one basic block holds, instead of leaving every type unbounded | [patch](gen-056.patch) |
| 57 | reject | 0.544 | `m1` | scheduling: hold a functional unit type whose instance count is unconstrained to one operation per control step while the operation asking for the extra instance still has the mobility to wait for the next one | [patch](gen-057.patch) |
| 58 | reject | 0.600 | `m2` | binding: give the clique covering loop one round instead of ten, so module binding keeps the first cover it finds rather than the one of four rounds its own area estimate scores best | [patch](gen-058.patch) |
| 59 | reject | 0.544 | `e2` | function_allocation: let the catch-all function constraint leave a called function uncapped when the whole specification calls it from one point, instead of handing every reachable function the same single instance | [patch](gen-059.patch) |
| 60 | reject | 0.584 | `s1` | module_allocation: price a functional unit one of whose operands is a constant at its structure alone, taking off the characterization harness its own library series implies, instead of at the whole area the library credits the constant folded cell | [patch](gen-060.patch) |
| 61 | reject | 0.524 | `e2` | binding: give each member of a shared clique the operand order that reuses the sources the instance already holds on its input ports, for an operation the library itself declares commutative | [patch](gen-061.patch) |
| 62 | reject | – | `e1` | function_allocation: bound each numerous datapath operation type at the widest demand one basic block makes, its full count in a pipelinable body and the Dilworth bound n - c + 1 on the width of its own dependence order elsewhere, instead of leaving every type unbounded | [patch](gen-062.patch) |
| 63 | reject | 0.659 | `e2` | module_allocation: price the sharing of a functional unit at one multiplexer in front of each of its varying inputs, read off the library own template parameters, instead of one in front of the instance | [patch](gen-063.patch) |
| 64 | reject | 4.97 | `m1` | scheduling: let an operation spend its own dependence slack to stay out of a control step where its functional unit type is already busy, instead of starting every ready operation as early as the clock allows | [patch](gen-064.patch) |
| 65 | reject | 0.584 | `m2` | function_allocation: raise the instance ceiling a numberless constraint clause stands for from one to two, so module allocation may admit a second copy of a called function whose count the clause never spelled out | [patch](gen-065.patch) |
| 66 | reject | 0.584 | `e2` | module_allocation: ask the sharing quotation module binding prices its candidate merges over for the price the library gives the unit, and take the characterization harness off only in the one reader whose answer reaches the netlist | [patch](gen-066.patch) |
| 67 | reject | 0.584 | `s1` | scheduling: ask the blocking load whether it still holds its memory unit request port, using the unit own initiation time, instead of refusing a memory operation the control step in which an earlier load merely retires | [patch](gen-067.patch) |
| 68 | reject | 0.718 | `m1` | binding: rank the units module binding may refuse a multiplexer to by get_area minus estimate_mux_area among this problem own candidates, instead of cutting the ratio of those two numbers at an absolute 2.0 | [patch](gen-068.patch) |
| 69 | reject | 0.704 | `m2` | module_allocation: take the whole width-independent characterization harness off the multiplexer area this library credits, instead of the 1.0 area unit the stock correction takes off | [patch](gen-069.patch) |
| 70 | reject | 0.725 | `e2` | scheduling: the mobility throttle fires only on the unit types module binding will actually merge, read off the gate of its own compute_condition1 and the normalized area bar of its compute_condition2, instead of the median of this problem own candidates by area minus multiplexer area | [patch](gen-070.patch) |
| 71 | reject | 0.725 | `s1` | binding: charge the multiplexers a candidate clique costs against its headroom to the longest path of the binding problem, instead of against the slack left in a clock budget the design is not timed at | [patch](gen-071.patch) |
| 72 | reject | 0.725 | `m1` | function_allocation: select the datapath operation types to bound by their operation name and TYPE_GENERIC, and publish each bound through the manager global resource constraints, instead of masking TYPE_ASSIGN and writing a function HLS_C that does not exist yet | [patch](gen-072.patch) |
| 73 | reject | 0.725 | `m2` | scheduling: measure the mobility the ready list is ordered by in dependence levels, one control step per operation, instead of at a thousandth of a stretched clock period, where every operation of a basic block ends up with the same mobility | [patch](gen-073.patch) |
| 74 | reject | 0.725 | `e2` | binding: keep the compatibility edges of a unit type whose operations outnumber the instances this design can keep busy, counted as the most operations of it any one state holds, instead of refusing them on the slack of one multiplexer | [patch](gen-074.patch) |
| 75 | reject | 1.63 | `s1` | function_allocation: select the datapath operation types to bound by their operation name together with TYPE_GENERIC, keeping the parent per-function HLS_C channel that module allocation actually reads | [patch](gen-075.patch) |
| 76 | reject | 0.671 | `m1` | module_allocation: read a characterization off the library own width series at the width an operation really carries, instead of at the rung resize_1_8_pow2 rounded that width up to | [patch](gen-076.patch) |
| 77 | reject | 0.671 | `m2` | binding: let only the two integer pools cross at equal width in the storage value compatibility rule, instead of every declared type class crossing | [patch](gen-077.patch) |
| 78 | reject | 0.750 | `e2` | function_allocation: constrain a called function to one instance only when more than one function calls it, instead of giving every reached function the blanket one the wildcard constraint installs | [patch](gen-078.patch) |
| 79 | reject | 0.602 | `s1` | module_allocation: charge a multiplexer the data path delay its own one bit member measures, instead of the width-dependent number the library credits a multiplexer of that width | [patch](gen-079.patch) |
| 80 | reject | 0.671 | `e2` | scheduling: serve the functional unit types of a control step in the order of the least mobility among their ready operations, instead of in the fixed order of unit speed and area | [patch](gen-080.patch) |
| 81 | reject | 0.734 | `e1` | function_allocation: bound each datapath operation type at the most operations of it one basic block holds, for the types whose operations read a constant operand in the minority and whose unit the library still credits something past its characterization harness, instead of leaving every type unbounded | [patch](gen-081.patch) |
| 82 | reject | 0.597 | `m1` | module_allocation: price a shift by a variable amount at the multiplexer stages its own amount has, instead of at the whole ceil_log2(W) stage network the library characterizes for that width | [patch](gen-082.patch) |
| 83 | reject | 0.597 | `m2` | scheduling: charge an unbound operation one over the number of functional unit types that could implement it to each of them when computing the resource bound on the initiation interval, instead of a whole use to every candidate | [patch](gen-083.patch) |
| 84 | reject | 0.597 | `e2` | binding: refuse module binding a compatibility edge whose merge would put a multiplexer on a constant operand, because the backend folds a constant into the unit and the multiplexer destroys the folding | [patch](gen-084.patch) |
| 85 | reject | 0.579 | `s1` | module_allocation: price a multiplexer at the structure the library measured of it by taking off the width-independent characterization harness its own series exposes, instead of the whole characterized area | [patch](gen-085.patch) |
| 86 | reject | 0.584 | `m1` | scheduling: let the loop pipelining search measure a run of control steps that placed nothing, instead of counting every refusal an operation ever suffered, before it abandons an initiation interval | [patch](gen-086.patch) |
| 87 | reject | 0.579 | `m2` | binding: reserve a fifth of a control step for what the netlist adds to a shared unit input path, instead of the three per cent the stock margin reserves | [patch](gen-087.patch) |
| 88 | reject | 0.615 | `e2` | function_allocation: let module binding settle the instance count of a directly called, loop free function, instead of pinning every reached function to the one resource the proxy free default wildcard expands to | [patch](gen-088.patch) |
| 89 | reject | 0.584 | `s1` | scheduling: order the resource types offered a control step by how scarce allocation made each one, instead of by which of them is fastest | [patch](gen-089.patch) |
| 90 | reject | 0.541 | `e2` | binding: price the multiplexer a merge pays for at the structure the library measured of it, by taking off the width-independent characterization harness its own series exposes, in the two predicates that decide which merges exist | [patch](gen-090.patch) |
| 91 | reject | 0.659 | `e2` | function_allocation: declare the resource-constraint key for every unshared callee the call graph shows behind an input multiplexer, so the FSM builder is allowed to reach its own registered-inputs decision instead of having it gated off on every design without a user constraints file | [patch](gen-091.patch) |
| 92 | reject | 0.541 | `m1` | module_allocation: price a call at the path the callee own scheduler measured plus the multiplexers its proxy adds, instead of the whole clock budget the model charges whenever function proxies are left enabled | [patch](gen-092.patch) |
| 93 | reject | 0.541 | `m2` | binding: raise the cut on the compatibility ladder the affinity register colouring reads to the instance class, so a relation that leaves the register inputs distinct no longer moves a value off the stock colour | [patch](gen-093.patch) |
| 94 | reject | 0.541 | `e2` | function_allocation: price the sharing of a called function at the multiplexers its own call points put in front of the one shared instance, and assert that single instance only where the body behind them is bigger than they are | [patch](gen-094.patch) |
| 95 | reject | 3.06 | `s1` | module_allocation: admit one instance of a functional unit type per the number of operations its own normalized area says one instance can carry, instead of the unbounded count every standard library type gets | [patch](gen-095.patch) |
| 96 | reject | 3.42 | `m1` | scheduling: hold each postponed operation to its own alap control step, so the slack it spends staying out of a busy unit type cannot be granted again at every node of a dependence chain | [patch](gen-096.patch) |
| 97 | reject | 4.97 | `m2` | function_allocation: give the blanket wildcard constraint an instance budget of two instead of one, so the count stays finite and only the cap and the memory branch move, leaving module binding the covering it already does | [patch](gen-097.patch) |
| 98 | reject | 4.97 | `e2` | module_allocation: leave the identity of a constant operand out of the functional unit type key for a sum, a difference and a pointer offset, so module binding holds every one of them in one compatibility graph and prices the merge itself | [patch](gen-098.patch) |
| 99 | reject | 0.558 | `s1` | scheduling: spend only the slack the finished schedule already shows, moving an operation down to the last control step still strictly before every consumer of its result, instead of spending dependence slack to keep a functional unit type narrow | [patch](gen-099.patch) |
| 100 | reject | 0.671 | `e2` | binding: give a register no write enable when every value it holds is defined by a bounded single control step operation and crosses exactly one state boundary, instead of giving every register a synchronous enable | [patch](gen-100.patch) |
