# Code diff trace of `adi`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 0.8,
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
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "BIPARTITE_MATCHING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "list2",
  "shared_input_registers": false,
  "timing_model": "EC"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.875 | `i1` | function_allocation: size the wildcard function constraint from call points and body size instead of one instance each | [patch](gen-001.patch) |
| 2 | reject | 0.863 | `i1` | module_allocation: size the single-instance soft-float units from their per-block cycle occupancy instead of a flat one instance each | [patch](gen-002.patch) |
| 3 | reject | 0.785 | `i1` | scheduling: charge a chained multi-cycle operation the predecessor arrival it actually costs instead of the unit placeholder last-stage period | [patch](gen-003.patch) |
| 4 | reject | 0.747 | `i1` | binding: choose a storage value register by the producer-sharing weight the weighted binders already read, instead of the lowest free colour | [patch](gen-004.patch) |
| 5 | reject | 0.755 | `m1` | module_allocation: charge a chained edge the input multiplexing of the consumer unit it feeds instead of the output multiplexing of the producer unit it leaves | [patch](gen-005.patch) |
| 6 | accept | 0.729 | `m2` | scheduling: offer an operation several units can implement to the cheapest unit first and keep the fastest one as the same-step fallback, instead of always the fastest | [patch](gen-006.patch) |
| 7 | reject | 0.790 | `e2` | binding: order the free colours of a storage value by the new producers it brings to the register input port, instead of its best pairwise compatibility weight | [patch](gen-007.patch) |
| 8 | reject | 0.760 | `s1` | function_allocation: size the wildcard function constraint from loop-depth-weighted call pressure and a looping callee body, spending one extra instance on the single most serialized function | [patch](gen-008.patch) |
| 9 | reject | 0.782 | `m1` | scheduling: put the operations that lie on a recurrence circuit one priority class ahead of the rest of a loop-pipelined block, instead of ordering every operation by a mobility the feedback edges were taken out of | [patch](gen-009.patch) |
| 10 | reject | 0.732 | `m2` | binding: raise the bar the compatibility weight must clear before a storage value leaves its stock register, from any band to the same-producer-instance band | [patch](gen-010.patch) |
| 11 | reject | 0.746 | `e2` | function_allocation: charge a constrained function input registers only where its deepest input port really selects among several distinct argument sources, instead of charging every function this step constrains | [patch](gen-011.patch) |
| 12 | reject | 0.729 | `s1` | module_allocation: price the module-binding sharing veto against the multiplexers the arity of a unit makes sharing cost, instead of against one flat full-precision 2:1 mux | [patch](gen-012.patch) |
| 13 | reject | 0.736 | `m1` | binding: decide a storage value register on whether the colour already carries its producer source before the compatibility band, so the merge that costs no multiplexer input outranks one that does | [patch](gen-013.patch) |
| 14 | reject | 0.732 | `m2` | function_allocation: raise the sharing bar from one proxy user to two, so a hoisted shared module and its proxy wrappers are only paid for where two callers really take turns on one module | [patch](gen-014.patch) |
| 15 | reject | 0.732 | `e2` | module_allocation: charge sharing a functional unit one multiplexer per input port that really selects among several distinct sources, instead of one multiplexer per unit | [patch](gen-015.patch) |
| 16 | reject | 0.732 | `s1` | scheduling: retry an initiation interval the stock priority failed with the deadline of each feedback edge folded into the mobility, instead of taking the next II up | [patch](gen-016.patch) |
| 17 | reject | 0.729 | `m1` | function_allocation: withhold a constrained function input registers only where its shallow ports also serve a single call point, so the register is dropped only where it is neither hiding a multiplexer tree nor steering a shared one | [patch](gen-017.patch) |
| 18 | reject | 0.746 | `m2` | module_allocation: charge a load output selection half a setup time instead of a whole multiplexer, cutting the clamp on the load connection delay from 2.5 setup times to 0.5 | [patch](gen-018.patch) |
| 19 | reject | 0.746 | `e2` | scheduling: let the cheapest unit claim an operation only among units that still close a control step on their own, and keep the stock speed-first order among units that do not | [patch](gen-019.patch) |
| 20 | reject | 0.734 | `s1` | binding: order the leaves of a register input multiplexer tree by arrival time, so the latest-arriving source sits one multiplexer from its register instead of whichever source is not a register | [patch](gen-020.patch) |
| 21 | reject | 0.781 | `e1` | module_allocation: charge a producer edge out of a shared unit the multiplexer its own basic block really builds, instead of the whole function demand on that unit, and cap it like the load branch beside it | [patch](gen-021.patch) |
| 22 | reject | 0.733 | `m1` | scheduling: move a zero-length datapath operation of a non-pipelined block to the latest step before its consumer, instead of leaving it in the earliest step that can hold it | [patch](gen-022.patch) |
| 23 | reject | 0.744 | `m2` | binding: raise the fraction of the scheduling clock period module binding believes it may spend on multiplexers, from 0.97 to 1.20 | [patch](gen-023.patch) |
| 24 | reject | 0.729 | `e2` | function_allocation: count the sources behind a constrained function input port the way the interconnect keys them, by producing instance, instead of by argument name | [patch](gen-024.patch) |
| 25 | reject | 0.729 | `s1` | scheduling: hand an operation with no mobility the fastest unit it could have had instead of the cheapest one the resource order offers it first | [patch](gen-025.patch) |
| 26 | reject | 0.729 | `e2` | binding: delete a module-binding sharing edge when the merge spends more 2:1 multiplexers than the functional unit it removes is worth | [patch](gen-026.patch) |
| 27 | reject | 0.812 | `m1` | function_allocation: build a second copy of the one capped module that the most call points queue on per operation in its body, instead of capping every called function at one instance alike | [patch](gen-027.patch) |
| 28 | reject | 1.05 | `m2` | module_allocation: charge every unmergeable chained connection what a carry connection already costs, instead of nothing, so a chain of operations inside one state pays for the nets between them | [patch](gen-028.patch) |
| 29 | reject | 0.729 | `e2` | binding: break a tie among the free colours of a storage value by the register bits the placement has to add, instead of by the colour index | [patch](gen-029.patch) |
| 30 | reject | 0.746 | `s1` | function_allocation: withhold a capped function its input register stage where the multiplexer tree its call points build is one level deep, and install the cap itself straight into each caller so only the register changes | [patch](gen-030.patch) |
| 31 | reject | 0.874 | `m1` | module_allocation: give a multi-cycle called function the instances its own per-block call count can keep busy, instead of the one the blanket constraint rule leaves it | [patch](gen-031.patch) |
| 32 | reject | 0.729 | `m2` | scheduling: let the modulo scheduler keep trying an initiation interval four times as long as the stock bound before it declares it infeasible | [patch](gen-032.patch) |
| 33 | reject | 0.812 | `e2` | function_allocation: give the extra instance of a count-less function constraint to the cheapest body that is serializing a real queue of call points, instead of to the most serialized one | [patch](gen-033.patch) |
| 34 | reject | 0.755 | `s1` | module_allocation: size the pre-binding multiplexer charge on a connection by the sharing degree both of its ends can see, and bound it the way the load charge beside it is bounded | [patch](gen-034.patch) |
| 35 | reject | 0.730 | `e1` | scheduling: lift an operation of a loop-pipelined block by the cycle height of the longest chain from it to a feedback source, so the recurrence that prices II is scheduled first, and keep the cheapest-unit-first ordering it is built on | [patch](gen-035.patch) |
| 36 | accept | 0.728 | `m1` | binding: give the true input of a multiplexer tree to the side carrying fewer data transfers, so each selector names the smaller subtree and the FSM output table shrinks | [patch](gen-036.patch) |
| 37 | reject | 0.860 | `m2` | module_allocation: admit two instances of every finitely constrained functional unit, so the modulo reservation of a loop-pipelined block splits each multi-cycle unit occupancy in half | [patch](gen-037.patch) |
| 38 | reject | 0.730 | `e2` | scheduling: demand a margin of the control step from every operation of a loop-pipelined block that no recurrence runs through, so the step holds a shorter chain where lengthening it cannot price II | [patch](gen-038.patch) |
| 39 | reject | 0.729 | `s1` | binding: let the chordal register colouring take, among the colours free for a storage value, the one whose members it is most compatible with instead of the lowest colour index | [patch](gen-039.patch) |
| 40 | reject | 0.728 | `m1` | function_allocation: let a function the constraint caps at one instance still be shared, placing it once in its callers common dominator when more than one scope calls it, instead of dropping every capped function out of the dominator analysis | [patch](gen-040.patch) |
| 41 | reject | 0.728 | `m2` | scheduling: let the loop pipelining verification push a phi one stage later as often as the push advances it inside the iteration latency bound, instead of abandoning the II after a single push | [patch](gen-041.patch) |
| 42 | reject | 0.731 | `e2` | binding: order the sources of a multiplexer tree by the data transfers each carries, the lightest into the deep levels and the heaviest into the shallow ones, inside the kind partition the delay rule already fixes | [patch](gen-042.patch) |
| 43 | reject | 0.728 | `s1` | function_allocation: write the per-function instance cap only where some caller calls the function more times than the cap allows, instead of writing it for every function the constraint wildcard names | [patch](gen-043.patch) |
| 44 | reject | 0.735 | `m1` | module_allocation: credit a synthesized function the area its own module binding allocated, instead of the one flat placeholder every function gets, so the resource order the scheduler and the binder walk can tell the soft-float cores apart | [patch](gen-044.patch) |
| 45 | reject | 0.729 | `m2` | binding: price the chordal colouring compatibility bands by the multiplexer sources a merge avoids, putting the same-producing-instance band above the three complex-operand bands and collapsing those three, instead of taking get_compatibility_weight raw 1 to 8 order | [patch](gen-045.patch) |
| 46 | reject | 0.729 | `e2` | function_allocation: decide whether a callee becomes one shared module or one module per call point by pricing the operand multiplexers the sharing concentrates against the body copy it removes, instead of by a hard-coded name list and a blind constraint wildcard | [patch](gen-046.patch) |
| 47 | reject | 0.748 | `s1` | module_allocation: price the boundary of a bounded multi-cycle call whose callee registers its primary inputs at one state transition instead of the whole clock budget, so an argument may be computed in the state the call starts in and its result read in the state it ends in | [patch](gen-047.patch) |
| 48 | reject | 0.730 | `e1` | scheduling: break an exact priority tie by the scalar data transfers the operation own basic block makes on the values it reads and the value it writes, smaller first, saturated at a cap | [patch](gen-048.patch) |
| 49 | reject | 1.03 | `m1` | function_allocation: give every function this step caps at a fixed number of instances its own scheduling clock period, seven eighths of the design period, so the shared cores chains are split where the callers are not | [patch](gen-049.patch) |
| 50 | reject | 0.733 | `m2` | module_allocation: charge module binding half of a multiplexer characterized area, so the share-or-not bar stops reading a characterization offset as the cost of a multiplexer | [patch](gen-050.patch) |
| 51 | reject | 0.730 | `e2` | scheduling: break a mobility tie in the ready queue by the number of data consumers of the operation result, fewest first, so the widely read producers stay next to their readers instead of waiting in a register the FSM names once per reader | [patch](gen-051.patch) |
| 52 | reject | 0.734 | `s1` | binding: size every multiplexer of a raw-unsigned tree on the data crossing it instead of on the width of the target port, and let one converter above the tree extend what the leaves used to extend one by one | [patch](gen-052.patch) |
| 53 | reject | 0.728 | `m1` | module_allocation: admit the narrowest characterized implementation of an unsigned operation that the operand bit-values prove sufficient, instead of the one its declared type asks for | [patch](gen-053.patch) |
| 54 | reject | 0.728 | `m2` | scheduling: retry a loop-pipelined II while each phi legalization push moves the phi strictly later, inside a four-II-window budget, instead of abandoning the II the second time the same phi asks to be pushed | [patch](gen-054.patch) |
| 55 | reject | 0.732 | `e2` | binding: send a storage value to a register the count leaves free that is already fed by its writing unit instance, instead of the lowest-numbered free register, so two values from one instance share one multiplexer leaf | [patch](gen-055.patch) |
| 56 | reject | 0.728 | `s1` | function_allocation: refuse to share a function whose steering tree costs more than the copies the sharing removes, instead of refusing five names | [patch](gen-056.patch) |
| 57 | reject | 0.730 | `e2` | scheduling: lift a recurrence operation of a loop-pipelined block only where some unit that can implement it is scarce, at least two operations of the block per instance, so the priority is spent where the queue decides who gets the unit | [patch](gen-057.patch) |
| 58 | accept | 0.715 | `m1` | binding: free a register of its write enable when the controller writes it in every cycle it is read, in place of the liveness count the file switched off | [patch](gen-058.patch) |
| 59 | reject | 0.859 | `m2` | function_allocation: grant a function whose constraint names no instance count two instances instead of one, so the wildcard cap this pass writes for every called function stops starving the soft-float cores of a second copy | [patch](gen-059.patch) |
| 60 | reject | – | `e2` | module_allocation: admit only the instances the users can keep busy, the largest number of operations of one basic block the unit can implement, instead of leaving every library unit unconstrained | [patch](gen-060.patch) |
| 61 | reject | 0.728 | `s1` | binding: orient each commutative operation sharing a functional unit instance so the two input ports of the instance share as many sources as possible, writing the producer for the port exchange the pass already consumes | [patch](gen-061.patch) |
| 62 | reject | 0.794 | `m1` | function_allocation: give a second instance to the one called function whose single instance serializes the most work, instead of capping every wildcard-named function at one | [patch](gen-062.patch) |
| 63 | reject | 0.711 | `m2` | module_allocation: price a sharing decision against the multiplexer it puts in front of each of the two data inputs of a binary unit, instead of one in total | [patch](gen-063.patch) |
| 64 | reject | 0.711 | `e2` | scheduling: among the recurrence operations of one height queueing for one scarce unit, give the instance first to the one whose result the steering network has to name in the fewest places | [patch](gen-064.patch) |
| 65 | reject | 0.736 | `s1` | function_allocation: publish the instance cap of a function steered by one multiplexer only into its callers constraints, so the module keeps the cap and loses the input register the global map buys with it | [patch](gen-065.patch) |
| 66 | reject | 1.09 | `e1` | module_allocation: charge a connection the multiplexer tree the value of the first operation has to be steered through inside its own basic block, sized by the input ports of that block which name it and saturated at four | [patch](gen-066.patch) |
| 67 | reject | – | `m1` | scheduling: offer the multi-cycle chaining budget outside a loop-pipelined block only, so a longer control step is taken where the schedule is paid for in control steps and refused where it is paid for in II | [patch](gen-067.patch) |
| 68 | reject | 0.711 | `m2` | binding: let two storage values of the same width share a register whatever their types, instead of refusing a signed integer beside an unsigned one and a float beside an integer | [patch](gen-068.patch) |
| 69 | reject | 0.719 | `e2` | module_allocation: size the steering network charged to an out-edge of an operation on an instance-capped unit by the transfers its result names, instead of by the number of operations sharing the instance | [patch](gen-069.patch) |
| 70 | reject | 0.717 | `s1` | scheduling: refuse to chain an operation behind a predecessor that alone fills more than half the control step, so a step a large unit already sets the length of keeps only that unit | [patch](gen-070.patch) |
| 71 | reject | 0.748 | `e2` | binding: order the leaves of every multiplexer tree by the time each source presents its value, so the source that presents it last crosses the fewest multiplexer levels | [patch](gen-071.patch) |
| 72 | reject | 0.717 | `m1` | function_allocation: withhold the instance cap entirely from a function whose worst caller makes at most two direct call points, instead of capping every function the constraints wildcard names | [patch](gen-072.patch) |
| 73 | reject | 0.711 | `m2` | scheduling: price one data transfer of a contended recurrence operation at a full cycle of recurrence height instead of one eighth, so the transfer term can order operations whose heights differ | [patch](gen-073.patch) |
| 74 | reject | 0.716 | `e2` | binding: steer each storage value to a register its producer already writes, in place of the first free colour, so a merge installs no new input on that register multiplexer tree | [patch](gen-074.patch) |
| 75 | reject | 0.736 | `s1` | function_allocation: write the instance cap of a function whose steering is one multiplexer level deep into its callers constraints instead of the design-wide map, so the callee keeps its single instance and loses the input register stage the map entry buys it | [patch](gen-075.patch) |
| 76 | reject | 0.794 | `m1` | module_allocation: give a second instance to the one capped functional unit whose single instance serialises the most cycles, in place of the constant one instance add_tech_constraint writes | [patch](gen-076.patch) |
| 77 | reject | 0.711 | `m2` | binding: let the module binder use the whole clock period the scheduler scheduled against, instead of 97 percent of it, when it decides which operations may share a functional unit | [patch](gen-077.patch) |
| 78 | reject | 0.768 | `e2` | function_allocation: write the instance cap straight into every scope and keep the global constraint entry only where the callee steering is at least four multiplexer levels deep, so a shallowly steered callee keeps its single instance and loses the input register stage welded to that entry | [patch](gen-078.patch) |
| 79 | reject | 0.760 | `s1` | module_allocation: give every module add_library synthesizes the area of the functional units its own binding instantiated, in place of the one constant 2000 all of them shared | [patch](gen-079.patch) |
| 80 | reject | 1.14 | `e2` | scheduling: charge a chained edge one multiplexer level per data transfer the result of its predecessor names, so a result read in many places is pushed out of the control step of its consumer | [patch](gen-080.patch) |
| 81 | reject | 0.741 | `m1` | function_allocation: give a second instance to the called function whose calls are densest inside one basic block per call point of steering in the design, instead of capping every function the constraints wildcard names at one | [patch](gen-081.patch) |
| 82 | reject | 0.722 | `m2` | module_allocation: charge 0.1 of a setup-hold time at the exit of a carry chain instead of 0.6, because the unit already settles its own carry | [patch](gen-082.patch) |
| 83 | reject | 0.719 | `e2` | scheduling: stop charging an out-edge for the multiplexer in front of the producing unit own data input ports, where that unit registers its inputs and the multiplexer is already behind the register | [patch](gen-083.patch) |
| 84 | accept | 0.709 | `s1` | binding: decide a register write enable by the edges the controller actually fires it on, in place of the liveness live-out test that was a tautology | [patch](gen-084.patch) |
| 85 | reject | 0.728 | `e1` | module_allocation: admit, of the units that can implement one operation and that the control step cannot tell apart, only the cheapest | [patch](gen-085.patch) |
| 86 | reject | 0.728 | `e2` | scheduling: stop the cheapest functional unit type from swallowing every operation it can implement -- decline one when another type that can implement it carries fewer operations per instance and is still to be visited in this same control step | [patch](gen-086.patch) |
| 87 | reject | 0.732 | `e2` | binding: price a register write enable by the states its controller output column is asserted in before deleting it, and keep an enable whose column is a single state | [patch](gen-087.patch) |
| 88 | reject | 0.711 | `m1` | function_allocation: cap a function whose steering is one multiplexer level deep by writing the count straight into each caller constraints and no constraint entry at all, so it loses its input register stage and extra state without gaining a second body | [patch](gen-088.patch) |
| 89 | reject | 0.709 | `m2` | scheduling: price a cycle of recurrence height, and a data transfer not carried, at one control step of the stock mobility instead of a million, so the lift is weighed against the stock priority rather than ranked above it | [patch](gen-089.patch) |
| 90 | reject | 0.728 | `e2` | binding: price a register write enable removal against the data inputs the connection binding put in front of the register, and keep the enable wherever that input is multiplexed | [patch](gen-090.patch) |
| 91 | reject | 0.814 | `s1` | function_allocation: withhold the constraint entry, and with it the callee input register stage and the extra state, from every shared callee whose steering tree is at most three multiplexer levels deep, writing the cap straight into each caller instead | [patch](gen-091.patch) |
| 92 | reject | 0.783 | `m1` | module_allocation: chain nothing behind a multiplication, so the step holding the mantissa multiplier is not lengthened by the rounding and carry ladder the scheduler packed behind it | [patch](gen-092.patch) |
| 93 | reject | 0.709 | `m2` | binding: measure the module binder sharing margin against the clock the netlist is timed at instead of the scheduling clock the scheduler was held to, by taking its margin constant from 0.97 to 1.2 | [patch](gen-093.patch) |
| 94 | reject | 0.744 | `e2` | function_allocation: withhold the input register stage from the most-entered callee whose steering tree is at least two levels shallower than the deepest, capping it straight into each caller instead, so the shield is weighed against the state it costs on every entry and not against its delay alone | [patch](gen-094.patch) |
| 95 | reject | 0.726 | `s1` | module_allocation: price a carry-chain operation at the width it really has instead of the library width it was rounded up to, so a narrow add inside a soft-float body is not charged a full 32-bit carry chain | [patch](gen-095.patch) |
| 96 | reject | 0.728 | `e2` | scheduling: charge an operation to a finitely constrained unit in the resource bound on II only where it is forced onto that unit, instead of to every unit that could implement it | [patch](gen-096.patch) |
| 97 | reject | 0.782 | `m1` | function_allocation: withhold the constraint entry, and so the input register stage and its extra control state, from every constrained callee except the one behind the deepest steering tree, writing the cap straight into each caller so no second body appears | [patch](gen-097.patch) |
| 98 | reject | 0.762 | `m2` | module_allocation: credit a call to a synthesized function with half a clock budget instead of a whole one, so the last cycle of a soft-float call has time left for its consumer to chain into | [patch](gen-098.patch) |
| 99 | reject | 0.709 | `e2` | scheduling: gate the recurrence lift on the depth of the multiplexer tree in front of the contended unit, counted as get_connection_time counts a shared callee steering levels, instead of a flat count of two users per instance | [patch](gen-099.patch) |
| 100 | reject | 0.722 | `s1` | binding: shape every datapath input multiplexer tree by the arrival time the schedule gives each source, in place of the two-class test that sent only registers to the deepest level | [patch](gen-100.patch) |
