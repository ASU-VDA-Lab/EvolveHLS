# Code diff trace of `covariance`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 1.88,
  "constdiv_lowering_mode": "llvm_magic",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.85,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "binary",
  "function_proxy": false,
  "hls_div": "nr2",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 100,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_WEIGHTED_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "list0",
  "shared_input_registers": true,
  "timing_model": "SIMPLE"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.682 | `i1` | function_allocation grants a second module to the single-instance callee with the highest reuse pressure per unit of area | [patch](gen-001.patch) |
| 2 | reject | 1.14 | `i1` | module_allocation charges a purely combinational unit 0.90 of its characterised delay when the scheduler chains it inside a control step | [patch](gen-002.patch) |
| 3 | reject | 0.913 | `i1` | scheduling caps how far into a control step a chain of operations may reach, at half the step, leaving the step budget itself untouched | [patch](gen-003.patch) |
| 4 | reject | 0.682 | `i1` | module binding admits an input mux only out of the slack an operation has above the function's tightest operation | [patch](gen-004.patch) |
| 5 | reject | 0.682 | `m1` | module_allocation charges a merge one multiplexer per data input port of the unit, not one multiplexer in total | [patch](gen-005.patch) |
| 6 | reject | 0.682 | `m2` | scheduling resolves the ASAP and ALAP bounds in whole control steps, so static mobility leads the list priority instead of the readiness bonus | [patch](gen-006.patch) |
| 7 | accept | 0.660 | `e2` | interconnection binding shapes each multiplexer tree by when its inputs arrive inside the control step, so the latest arrival gets the fewest multiplexer levels in front of it | [patch](gen-007.patch) |
| 8 | reject | 0.667 | `s1` | function_allocation tests a callee body size before granting it extra modules, so a cap is only raised where the schedule can hold two calls of the callee at once | [patch](gen-008.patch) |
| 9 | reject | 0.692 | `m1` | scheduling funds each operation chained input budget out of its own ALAP-minus-ASAP mobility, so a chain is cut by a register only where deferring the operation cannot lengthen the schedule | [patch](gen-009.patch) |
| 10 | reject | 0.664 | `m2` | module binding lowers the cut-off below which a functional unit is held too small to share, from two multiplexers of its own width to one | [patch](gen-010.patch) |
| 11 | reject | 0.660 | `e2` | function_allocation sizes each callee module cap by its own call points and pays for it in declared modules instead of duplicated body operations | [patch](gen-011.patch) |
| 12 | reject | 0.658 | `s1` | module_allocation hands a call the callee own measured scheduling slack back, instead of charging the caller the whole step budget, where the callee registered inputs mean the caller is already charged the call site on its own | [patch](gen-012.patch) |
| 13 | reject | 0.674 | `m1` | module binding chooses among its ten binding solutions on the area-time product -- estimated area scaled by the share of the scheduled clock budget that solution sharing multiplexers overrun -- instead of on estimated area alone | [patch](gen-013.patch) |
| 14 | reject | 0.674 | `m2` | function_allocation widens the duplicable body ceiling to admit the soft-float adder and caps any one callee at two modules, buying interconnect relief rather than concurrency | [patch](gen-014.patch) |
| 15 | reject | 0.674 | `e2` | module_allocation prices the one multiplexer level that the arrival-ordered sharing tree still puts in front of a late-arriving source feeding a shared functional unit | [patch](gen-015.patch) |
| 16 | accept | 0.614 | `s1` | scheduling balances the chains inside the control steps a basic block already occupies, keeping the tightest per-step reach cap that costs the block neither a control step nor initiation interval | [patch](gen-016.patch) |
| 17 | reject | 0.613 | `m1` | function_allocation writes a bounded instance count for the arithmetic operation classes the top function allocates, extending the callee module budget to the datapath | [patch](gen-017.patch) |
| 18 | reject | 0.613 | `m2` | module_allocation sizes the input multiplexer of a shared functional unit for the clique the covering really builds, four operations rather than a pair, when it credits that multiplexer a delay | [patch](gen-018.patch) |
| 19 | reject | 0.650 | `e2` | scheduling measures its chained reach cap over the whole register-to-register depth of a control step, charging the multiplexer tree in front of an operand that arrives out of a register and the one its own output must drive | [patch](gen-019.patch) |
| 20 | reject | 0.636 | `s1` | interconnection binding gives each multiplexer the input that is live in fewer control states as its TRUE input, so the controller decodes every selector from the smaller of its two candidate activation sets | [patch](gen-020.patch) |
| 21 | reject | 0.671 | `e1` | module_allocation bounds each repeated adder class of the root function to four instances, written at the library walk where the constraint key is the name the admitted unit declares | [patch](gen-021.patch) |
| 22 | reject | 0.636 | `m1` | scheduling picks its per-step chained reach cap by the depth the schedule actually reaches rather than by the cap value, keeping the loosest cap that reaches the smallest depth | [patch](gen-022.patch) |
| 23 | reject | 0.641 | `m2` | interconnection binding re-chooses the cheaper TRUE input only at the leaf multiplexers of a tree, leaving every internal level at the stock labelling so the nested selector disjunctions stay shared | [patch](gen-023.patch) |
| 24 | reject | 0.693 | `e2` | function_allocation withdraws the one-module pin from the most-shared callee that cannot use a second module, so module binding rather than a resource constraint decides its instance count and the schedule stops being charged its output multiplexer | [patch](gen-024.patch) |
| 25 | reject | 0.625 | `s1` | scheduling bisects the feasibility boundary of its per-step chained reach cap, so each basic block keeps the tightest cap it can afford rather than the tightest rung of a 0.1 grid | [patch](gen-025.patch) |
| 26 | reject | 0.675 | `e2` | module binding suspends the covering area break-even until an over-instantiated root-function unit class has merged down to its per-channel instance budget | [patch](gen-026.patch) |
| 27 | reject | 0.687 | `m1` | function_allocation takes the deepest-nested call point of the most shared callee out of sharing, writing a binding constraint that forces it a module of its own | [patch](gen-027.patch) |
| 28 | reject | 0.650 | `m2` | module_allocation raises the floor the controller delay estimate is held to, from one and a half setup-hold times to four, that floor being the whole controller model on a design whose state count is far below the normalization the scaled term divides by | [patch](gen-028.patch) |
| 29 | reject | 0.647 | `e2` | module binding lifts the covering area break-even off the compatibility edges of a root-function unit class that is over its per-channel instance budget, leaving the per-pair slack test as the only ground for refusing the pair | [patch](gen-029.patch) |
| 30 | reject | – | `s1` | function_allocation leaves the deepest-nested call point of the most shared callee alone on the pool module and segregates every shallower call point of it onto one dedicated module | [patch](gen-030.patch) |
| 31 | reject | 0.625 | `m1` | module_allocation charges every selector the controller decode that drives it, one two-input gate per control state per select signal, on top of the data cells the mux area model has always counted alone | [patch](gen-031.patch) |
| 32 | reject | 0.614 | `m2` | scheduling holds the floor of its per-step chained reach ladder within a rung of the caps the deep blocks can afford and resolves the refused rungs to a sixty-fourth, so the blocks that are up against no wall stop paying registers for a path that never set the period | [patch](gen-032.patch) |
| 33 | accept | 0.593 | `e2` | function_allocation raises the instance budget of the callees the binder cannot duplicate, because on a multi-cycle callee the count buys no body and only decides how many instances the covering may use | [patch](gen-033.patch) |
| 34 | reject | 0.598 | `s1` | module_allocation prices a call by the worst control step its callee was measured to occupy instead of the whole resource budget, so the slack a callee leaves in its last cycle becomes time the caller may chain into | [patch](gen-034.patch) |
| 35 | reject | 0.660 | `e1` | scheduling charges the sharing selector in front of a producer whose operation class nobody has constrained, on the chained edges where the connection model prices it at zero | [patch](gen-035.patch) |
| 36 | reject | 0.702 | `e2` | register binding chooses, among the registers a storage value may legally enter, the one whose state-decoded input multiplexer it does not widen, rather than the lowest-numbered one | [patch](gen-036.patch) |
| 37 | reject | 0.593 | `e2` | module_allocation charges an operation for the sharing selector that a finite instance budget forces in front of its unit, the delay stock bambu computes in GetConnectionTime and then throws away under --timing-model=SIMPLE | [patch](gen-037.patch) |
| 38 | reject | 0.625 | `e2` | scheduling charges the sharing selector of an unconstrained shared unit only in a basic block that pays neither a control step nor an initiation interval for it | [patch](gen-038.patch) |
| 39 | reject | – | `m1` | register binding packs two storage values into one register when they feed the same functional-unit input port, so that port loses a multiplexer input | [patch](gen-039.patch) |
| 40 | reject | 0.625 | `m2` | function_allocation opens its duplication budget and its per-function module cap so every multi-call-point callee is budgeted at one module per call point, the ceiling of the instance-budget lever | [patch](gen-040.patch) |
| 41 | reject | 0.674 | `e2` | scheduling spends the sharing-selector charge on the chaining decision and keeps it out of the schedule it records, so the charge is levied once at the producer-consumer boundary and a block keeps it only when its own minimum slack does not fall | [patch](gen-041.patch) |
| 42 | reject | 0.641 | `s1` | interconnection binding shapes every multiplexer tree by arrival instead of by the order its sources are stored in, so the selector the controller needs the deepest decode for crosses the fewest multiplexer levels | [patch](gen-042.patch) |
| 43 | reject | 0.580 | `m1` | function_allocation bounds each arithmetic operation class to the most of it that sits in any one basic block, the largest instance count the list scheduler can ever use and the weakest bound that cannot cost a block a control step | [patch](gen-043.patch) |
| 44 | reject | 0.575 | `m2` | module_allocation lets the sharing selector charge overdraw an operation correction by one setup-hold time, so a selector deeper than the correction is charged past the point where the modelled delay equals the characterised execution time | [patch](gen-044.patch) |
| 45 | reject | 0.575 | `e2` | module binding measures the execution frame of a shared functional unit against the longest chain the schedule already runs, not against a step budget with 4.8 ns to spare | [patch](gen-045.patch) |
| 46 | reject | 0.580 | `s1` | function_allocation holds the concurrency-derived instance budget no deeper than it is wide, capping each class selector fan-in at the instance count the schedule justifies | [patch](gen-046.patch) |
| 47 | reject | 0.686 | `e1` | module_allocation charges an operation for the sharing selector a finite instance budget forces in front of its unit, and sizes the part charged past zero per unit, by the ratio of the selector tree to the unit own logic delay | [patch](gen-047.patch) |
| 48 | reject | 0.607 | `e2` | scheduling counts the sharing selectors the connection model prices at zero against the per-block chained reach cap, so the cap cuts the chains that are deepest once those multiplexers are in the netlist | [patch](gen-048.patch) |
| 49 | reject | 0.586 | `m1` | function_allocation writes the concurrency-derived instance budget for the datapath operation classes of the called functions only, withholding it from the root function whose state register decodes every shared callee instance | [patch](gen-049.patch) |
| 50 | reject | 0.607 | `m2` | module_allocation prices the selector module binding has to build in front of a shared unit as the two-level tree a unit shared by three or four operations really gets, instead of the single multiplexer cell stock bambu credits | [patch](gen-050.patch) |
| 51 | reject | 0.608 | `e2` | scheduling grants each basic block the largest share of the selectors priced at zero that it can afford against its chained reach cap, instead of charging the whole selector or none of it | [patch](gen-051.patch) |
| 52 | reject | 0.592 | `s1` | binding merges, where the chordal coloring is free to, the storage values that feed the same input port of the same shared functional unit, so each merge takes one input off that port multiplexer tree at no cost in registers | [patch](gen-052.patch) |
| 53 | reject | 0.696 | `e2` | module_allocation charges the controller state-decode floor under the SIMPLE timing model, the 1.5 setup-hold times stock bambu clamps its own controller delay to and then returns zero instead of | [patch](gen-053.patch) |
| 54 | reject | 0.659 | `e2` | scheduling holds the chains inside each basic block to the number of operations in series the block second-deepest control step already carries, measured in operations and not in modelled time | [patch](gen-054.patch) |
| 55 | reject | 0.575 | `m1` | module binding carries its own clique filter shared-consumer credit back to the compatibility edges, keeping the edge the area break-even refuses when the share removes at least as many multiplexer inputs downstream as it creates | [patch](gen-055.patch) |
| 56 | reject | 0.575 | `m2` | function_allocation retunes the two body-size numbers that refuse a multi-cycle callee a raised instance count, admitting both soft-float callees of this design at one module per call point | [patch](gen-056.patch) |
| 57 | reject | 0.705 | `e2` | scheduling floors every block of a function at the depth its own deepest step already reaches, so no chain is cut below the limit the function cannot get under anyway | [patch](gen-057.patch) |
| 58 | reject | 0.580 | `s1` | register binding re-takes its first-fit color choice against the storage value affinity bambu already measures, so a merge that removes a multiplexer input beats the lowest-numbered register that happens to be free, under a hard cap at the first-fit register count | [patch](gen-058.patch) |
| 59 | reject | 0.601 | `m1` | function_allocation writes the concurrency-derived instance budget for the root functions datapath classes only, withholding it from the called functions whose own covering has already merged what it can | [patch](gen-059.patch) |
| 60 | reject | 0.608 | `m2` | module_allocation lets the sharing selector charge overdraw an operation's correction by six setup-hold times, so the charge is the depth of the selector tree rather than the size of the correction it is taken out of | [patch](gen-060.patch) |
| 61 | reject | 0.582 | `e2` | binding re-tests the merges of a concurrency-budgeted unit against the slack of the operations it serves, the clique covering filter that writing the budget had switched off, with one setup-hold time of overdraft on the selector the budget forces | [patch](gen-061.patch) |
| 62 | reject | 0.609 | `s1` | function_allocation extends the concurrency-derived instance budget to the integer comparison classes, whose unit is an adder-sized borrow chain and whose one-bit result leaves the datapath for the controller | [patch](gen-062.patch) |
| 63 | reject | 0.696 | `e1` | module_allocation charges a sharing selector its cells once per level of tree depth, in estimate_muxNto1_area, the one number the module binding covering reads for what sharing costs | [patch](gen-063.patch) |
| 64 | reject | 0.607 | `e2` | scheduling keeps the per-block chained reach cap that leaves the block deepest step the shallowest, instead of the lowest cap the control-step count allows | [patch](gen-064.patch) |
| 65 | reject | 0.632 | `e2` | function_allocation makes a datapath operation class finite only where the units the bound removes outweigh the sharing-selector depth it forces, which on this design writes the root function add_node class alone | [patch](gen-065.patch) |
| 66 | reject | 0.583 | `m1` | module_allocation lets the sharing selector charge overdraw an operation correction only on a unit whose selector tree is deeper than its own combinational delay, and only by the part that is deeper, capped at one setup-hold time | [patch](gen-066.patch) |
| 67 | reject | 0.580 | `m2` | scheduling lets a pipelined loop body spend one control step on a tighter per-step chained reach cap, the allowance its pinned initiation interval can absorb | [patch](gen-067.patch) |
| 68 | reject | 0.582 | `e2` | binding charges a budgeted unit only the selector depth beyond the one its own instance budget declares, and the covering that produces is bit-identical to a flat one setup-hold time, so the price of a forced selector does not reach the netlist either | [patch](gen-068.patch) |
| 69 | accept | 0.564 | `s1` | module_allocation grants the sharing selector charge a setup-hold time of room past a zero correction only on a unit no heavier than the selector its instance budget forces in front of it, so the deeper charge is answered by duplicating cheap logic and never by registering a chain | [patch](gen-069.patch) |
| 70 | reject | 0.663 | `e2` | scheduling charges the controller decode once per chain, where the chain enters a control step at a register boundary, instead of nowhere or once per link | [patch](gen-070.patch) |
| 71 | reject | 0.677 | `e2` | interconnection binding orders the leaves of every datapath multiplexer tree by a modelled arrival time inside the control step, so the earliest source absorbs the deep levels and the latest source sits one mux from the target | [patch](gen-071.patch) |
| 72 | reject | 0.564 | `m1` | function_allocation decides by measurement rather than by name which operation classes the instance budget may be written for, admitting a multiply class wherever the bound costs it no constant-operand and no per-precision unit | [patch](gen-072.patch) |
| 73 | reject | 0.564 | `m2` | scheduling extends its per-step chained reach ladder two rungs below where it stopped, so a block that was refused no rung is no longer held at the ladder floor | [patch](gen-073.patch) |
| 74 | reject | 0.564 | `e2` | binding charges a forced selector one setup-hold time deeper than the slack of the operations behind it on a unit light enough to duplicate, and the stock area test one line above picks exactly those units first, so the deeper charge is unreachable wherever it is earned | [patch](gen-074.patch) |
| 75 | reject | 0.565 | `s1` | function_allocation asks a class constraint for the merging alone where the derived budget would cap nothing, writing it at the operation count so the covering may merge units no basic block can then be refused | [patch](gen-075.patch) |
| 76 | reject | 0.575 | `e2` | module_allocation prices a unit against the selector tree the covering would really build rather than against one 2-to-1 mux, so the sharing test refuses the merges whose selector was never worth it | [patch](gen-076.patch) |
| 77 | reject | 0.619 | `e2` | module binding charges a sharing merge the depth the schedule really left, refusing a merge whose worst-case frame would reach deeper than the deeper of the two operations own achieved reaches | [patch](gen-077.patch) |
| 78 | reject | 0.616 | `e2` | function_allocation genericises an operation class only where its operands sit within a quarter of the class widest precision, so the covering is given permission to merge without being asked to pad a narrow operation onto a wide array | [patch](gen-078.patch) |
| 79 | reject | 0.696 | `e1` | module_allocation measures a unit against the selector sharing really forces instead of against a two-input one, in compute_normalized_area, the number the module binding reads to decide whether the unit is worth sharing at all | [patch](gen-079.patch) |
| 80 | reject | 0.565 | `m1` | scheduling prices each tightening of its per-step chained reach cap in the storage values the cut forces and stops the search by diminishing returns, so a cut the cycle-side guard would take for nothing is refused | [patch](gen-080.patch) |
| 81 | reject | 0.585 | `m2` | function_allocation drops add_node from the set of operation classes the instance budget is written for, keeping only sub_node, so the class whose merged arrays sit in front of the float adder operands keeps its per-width and per-constant specialisation | [patch](gen-081.patch) |
| 82 | accept | 0.560 | `e2` | module_allocation grades the sharing selector charge room by the surplus a unit leaves in the price of its own selector, so the unit that is duplicated for nearly nothing of what the selector refunds buys nearly the whole overdraft and the unit whose duplicate costs the refund back buys almost none | [patch](gen-082.patch) |
| 83 | reject | 0.565 | `s1` | scheduling keeps, of the per-step chained reach caps a block can afford, the loosest one that reaches the least deep single-step chain, so a tightening that removes no depth is given back instead of bought | [patch](gen-083.patch) |
| 84 | reject | 0.591 | `m1` | interconnection binding orders the leaves of every multiplexer tree by the span of binary state codes each source transfers from, so each selector decodes a near-contiguous range of codes rather than an arbitrary subset of states | [patch](gen-084.patch) |
| 85 | reject | 0.585 | `m2` | module_allocation raises the gate on the sharing selector overdraft from a unit no heavier than its own forced selector to one no heavier than a quarter above it, the boundary that falls between the generic array a class constraint forces and the per-constant variant it replaces | [patch](gen-085.patch) |
| 86 | reject | 0.587 | `e2` | scheduling measures a chain reach into a control step with the part of the sharing selector in front of its unit that no correction has charged, so the cap it is tested against prices the delay the timing model throws away | [patch](gen-086.patch) |
| 87 | reject | 0.600 | `s1` | module binding re-takes its cond2 compatibility-edge deletion against the selector the pair in hand would actually build, so a merge that needs one multiplexer where the stock rule charged two, or none at all, is no longer refused | [patch](gen-087.patch) |
| 88 | reject | 0.651 | `e2` | function_allocation asks the covering for permission to merge the root function own add_node and sub_node arrays, writing the count at the operation total so it caps nothing, and asks for nothing inside either soft-float callee | [patch](gen-088.patch) |
| 89 | reject | 0.696 | `e2` | scheduling gates the chain-entry controller decode charge on a producer whose result is registered whatever the chain does, and that gate is silent on this kernel | [patch](gen-089.patch) |
| 90 | reject | 0.575 | `e2` | interconnection binding charges a multiplexer side twice for an activation state it covers on only some of the transitions out of it, so the TRUE input goes to the side that pulls fewer datapath conditions into the selector decode | [patch](gen-090.patch) |
| 91 | reject | 0.584 | `m1` | function_allocation gives a datapath operation class the instance budget only where constraining it would not widen an operation, so the genericisation may merge same-width variants and never carries a narrow operation on an array wider than it needs | [patch](gen-091.patch) |
| 92 | reject | 0.591 | `m2` | module_allocation tunes the gate ratio of the sharing selector overdraft from the implicit 1.0 to 0.5, so the room past a zero correction is granted only where duplicating the unit still leaves half of what reclaiming its selector refunds | [patch](gen-092.patch) |
| 93 | reject | 0.574 | `e2` | interconnection binding splits the multiplexer tree leaves by whether a source activation pulls a datapath condition into the selector decode, then orders each part by the binary code interval of its fully covered states, so the blocks decoded from the state register alone are contiguous runs of codes | [patch](gen-093.patch) |
| 94 | reject | 0.584 | `s1` | function_allocation gates the instance budget on position rather than width, refusing the genericisation in a function whose datapath drives a multi-cycle module operand multiplexers and granting it everywhere else | [patch](gen-094.patch) |
| 95 | reject | 0.613 | `e2` | module_allocation charges a sharing multiplexer tree the later of its two parallel paths, the data path it already charged and the controller decode of its root selector, so the scheduler stops chaining behind a multiplexer whose select is its slower input | [patch](gen-095.patch) |
| 96 | reject | 0.607 | `e2` | scheduling lets a loop-pipelined block buy one control step of iteration latency for a tighter chained reach cap, keeping the strict guard everywhere a control step is a state on every call | [patch](gen-096.patch) |
| 97 | reject | 0.585 | `e2` | function_allocation asks for a class genericisation only where the merges inside one result width outnumber the width conversions bringing the widths together, charging a mismatched merge twice | [patch](gen-097.patch) |
| 98 | reject | 0.580 | `e2` | module_allocation grants the sharing selector charge one level of its own selector past a zero correction only on a unit whose users all lie in one control-equivalent region, where the selector decodes from the state code alone | [patch](gen-098.patch) |
| 99 | reject | 0.696 | `e1` | scheduling fills a control step with the operations of a shared unit class whose read values are disjoint, leaving the ones that repeat a value already read for a later step where the covering can merge them onto one unit for no selector input | [patch](gen-099.patch) |
| 100 | reject | 0.593 | `m1` | interconnection binding orders the condition-bearing part of every multiplexer tree by the set of condition-qualified transitions each source pulls into the selector decode, so sources reading the same datapath condition literals land in one subtree | [patch](gen-100.patch) |
