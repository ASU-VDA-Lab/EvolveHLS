# Code diff trace of `doitgen`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 1.87,
  "constdiv_lowering_mode": "linarch",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "one-hot",
  "function_proxy": false,
  "hls_div": "NR",
  "hls_fpdiv": "G",
  "inline_max_cost": 60,
  "memory_policy": "ALL_BRAM",
  "module_binding": "UNIQUE",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "BIPARTITE_MATCHING",
  "registered_inputs": "auto",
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
| 1 | reject | 0.768 | `i1` | function_allocation derives the wildcard function constraint budget from call-graph demand instead of granting a flat single instance | [patch](gen-001.patch) |
| 2 | reject | 0.768 | `i1` | module_allocation credits a call with the callee schedule slack and the multiplexer levels its real call points build, instead of a flat whole clock period | [patch](gen-002.patch) |
| 3 | reject | 0.768 | `i1` | the list scheduler asks for a pipelined loop body no longer than the plain schedule of the same operations before it accepts the stretched one | [patch](gen-003.patch) |
| 4 | reject | 0.875 | `i1` | the bipartite register allocator charges a register crowding penalty in proportion to how late in its control step the arriving value is produced | [patch](gen-004.patch) |
| 5 | reject | 0.986 | `m1` | module allocation refuses to chain a consumer after a producer whose own modeled tail delay fills more than half the control step budget | [patch](gen-005.patch) |
| 6 | reject | 0.930 | `m2` | the list scheduler charges a chained producer-consumer pair only its measured share of the modeled connection delay | [patch](gen-006.patch) |
| 7 | reject | 0.836 | `e2` | the bipartite register allocator bends its register crowding penalty upwards with the number of writers the candidate register already has, so the lateness preference can order the thin registers but can no longer concentrate the sharing | [patch](gen-007.patch) |
| 8 | reject | 0.899 | `s1` | function allocation widens the scheduling budget of a leaf callee to 1.5 times the budget of its caller, because the control step count of a callee is what its caller is charged per call | [patch](gen-008.patch) |
| 9 | accept | 0.657 | `m1` | a combinational leaf function is scheduled against the wider step budget that spends one control step fewer, because its caller is charged whole cycles per call | [patch](gen-009.patch) |
| 10 | reject | 0.808 | `m2` | the bipartite register allocator caps its lateness term below the cost of one more writer and doubles its convexity, so lateness can only break ties between equally crowded registers | [patch](gen-010.patch) |
| 11 | reject | 0.649 | `e2` | function allocation widens a leaf callee scheduling budget by how deep the loop nest around its call site is, saturating at twice the caller budget, because the callee control step count is charged to the caller once per invocation | [patch](gen-011.patch) |
| 12 | reject | 0.775 | `s1` | a call is charged the delay the callee's own schedule measured, capped at a quarter of the control step, instead of the whole control step | [patch](gen-012.patch) |
| 13 | reject | 0.643 | `m1` | every datapath multiplexer tree gives its shallow positions to the paths that end latest in the control step, instead of to everything that is not a register | [patch](gen-013.patch) |
| 14 | reject | 0.637 | `m2` | function allocation spends half a control step, not a whole one, on the hottest leaf callee, because a body that already fits in one step gets nothing back from budget above its own length | [patch](gen-014.patch) |
| 15 | reject | 0.637 | `e2` | a caller is charged the measured occupancy of a callee final control step instead of a whole step, and the measurement is refused because the schedule control step count and the FSM cycle count are not the same coordinate | [patch](gen-015.patch) |
| 16 | reject | 0.632 | `s1` | a basic block inside a loop nest is scheduled against a wider step budget, earned by its nesting depth and kept only when it buys the block a control step | [patch](gen-016.patch) |
| 17 | reject | 0.632 | `m1` | function allocation carries a callee hotness down the call graph and widens every non-root callee step budget by it, against the period the design has to close, instead of reading one call graph edge for a leaf | [patch](gen-017.patch) |
| 18 | accept | 0.625 | `m2` | a called function module is credited half a clock budget in the control step its call finishes in, instead of the whole one, so the caller can chain work behind a callee result | [patch](gen-018.patch) |
| 19 | reject | 0.668 | `e2` | a hot basic block climbs in eighths of a step to the cheapest budget that removes one of its control steps, and every trial of the climb runs against a copy of the functional-unit binding so the probe leaves nothing behind | [patch](gen-019.patch) |
| 20 | reject | 0.645 | `s1` | the bipartite register allocator charges its crowding penalty only to the storage values whose producing chain is within one multiplexer level of the deepest chain in the design, instead of to every value in proportion to the fraction of its control step | [patch](gen-020.patch) |
| 21 | reject | 0.899 | `e1` | a call is charged a third of the modelled occupancy its callee own schedule reports, plus the multiplexer levels its real call points build, instead of the whole clock budget | [patch](gen-021.patch) |
| 22 | reject | 0.668 | `m1` | a call is charged the share of a control step its callee own schedule says its module needs, instead of one whole step of whatever budget the callee was given | [patch](gen-022.patch) |
| 23 | reject | 0.670 | `m2` | the bipartite register allocator caps its lateness term below the cost of one more writer and doubles its convexity, so lateness can only order columns of equal occupancy and the spread force holds every multiplexer tree at two inputs | [patch](gen-023.patch) |
| 24 | reject | 0.668 | `e2` | every leaf callee of one caller is given the share of the hottest leaf budget its own dependence chain is of the longest chain among them, so a leaf whose body is a fraction of a caller step is charged a fraction of one | [patch](gen-024.patch) |
| 25 | reject | 0.668 | `s1` | a memory operation whose control step already holds a predecessor load of the same port class is refused that step by the time left in it rather than by structure, and only an indirect bus access keeps the outright refusal | [patch](gen-025.patch) |
| 26 | reject | 0.891 | `e2` | the bipartite register allocator charges an early value for taking a register nobody else writes, and is given a spare column for each value with no room left in its control step, so the multiplexer-free registers are reserved for the latest values | [patch](gen-026.patch) |
| 27 | reject | 0.653 | `m1` | a call is issued ahead of the work that is paid once, at a fixed scheduling priority equal to the loop nesting depth of its own call site | [patch](gen-027.patch) |
| 28 | reject | 0.635 | `m2` | a called function module is credited a quarter of a clock budget in the control step its call finishes in, instead of the whole one | [patch](gen-028.patch) |
| 29 | reject | 0.653 | `e2` | a multiplexer tree reads a call to another function module as having used half of its last control step, not the whole step its charge puts it at | [patch](gen-029.patch) |
| 30 | reject | 0.653 | `s1` | only the leaf callee with the deepest body earns a scheduling overdraft, and the overdraft is half a caller step instead of a whole one | [patch](gen-030.patch) |
| 31 | reject | 0.796 | `e2` | a called module whose own FSM is a single state is charged the input to output path its own scheduler measured, clock budget minus minimum slack, instead of the whole control step budget | [patch](gen-031.patch) |
| 32 | reject | 0.827 | `e1` | the list scheduler charges a chained memory edge the multiplexer that the real references of the array build over its channels, instead of a whole controller delay | [patch](gen-032.patch) |
| 33 | reject | 0.620 | `m1` | a hot leaf callee earns one further caller control step of scheduling budget for each statement of the call's own basic block that consumes the call's result | [patch](gen-033.patch) |
| 34 | reject | 0.620 | `m2` | the share of a clock budget that a called function module is credited in the control step its call finishes in is tuned down from half to 0.15 | [patch](gen-034.patch) |
| 35 | reject | 0.620 | `e2` | each control step of a basic block inside a loop nest is offered to the functional unit with the longest worst-case execution time first, so the step is packed around the biggest charge in it instead of being handed to the quickest units while that charge waits for the next step | [patch](gen-035.patch) |
| 36 | accept | 0.616 | `s1` | the bipartite register allocator charges a storage value the flip-flops it would add to a candidate register, so the sharing follows the register widths instead of being blind to them | [patch](gen-036.patch) |
| 37 | reject | 0.632 | `e2` | a call is charged, for the control step it finishes in, the callee own measured register to register chain, its clock period less the minimum slack its schedule left plus the multiplexing its call site sharing implies, instead of a whole step of whatever clock the caller was given | [patch](gen-037.patch) |
| 38 | reject | 1.12 | `e2` | the list scheduler holds back a bounded combinational operation by one control step when every operand it reads is already registered and still has another unscheduled reader, so that its result is produced closer to its own readers | [patch](gen-038.patch) |
| 39 | reject | 0.630 | `m1` | the bipartite register allocator charges the crowding of a candidate register by the lateness of the latest writer it already has as well as by the lateness of the value arriving, because one write multiplexer level is in series with every writer of that register | [patch](gen-039.patch) |
| 40 | reject | 0.632 | `m2` | a function constraint that names no count of its own installs a ceiling of two instances of that function's module, not one | [patch](gen-040.patch) |
| 41 | reject | 0.632 | `e2` | an operation whose modelled delay overruns a whole control step is charged that step minus a margin earned by the bits of its result, so that a full-width hand-off leaves its consumer room to chain into the same step instead of being registered | [patch](gen-041.patch) |
| 42 | reject | 0.673 | `s1` | the bipartite register allocator exempts from its crowding cost the one join that deletes a multiplexer input instead of moving it, the pair of storage values written by the same object, and charges every other join the input it creates | [patch](gen-042.patch) |
| 43 | reject | 0.630 | `m1` | a leaf callee is scheduled against three quarters of its caller control step, because the charge its call makes on that step is the budget it was handed and not the length of its body | [patch](gen-043.patch) |
| 44 | reject | 0.646 | `m2` | a called function module is credited three quarters of a clock budget in the control step its call finishes in, the largest share expected to still clear the one caller operation that rides behind a call | [patch](gen-044.patch) |
| 45 | reject | 0.629 | `e2` | the bipartite register allocator prices a write multiplexer level in cells rather than in levels, scaling the crowding penalty by the width of the register the level sits in front of, and charges the flip-flops the arriving value adds to that register | [patch](gen-045.patch) |
| 46 | reject | 0.646 | `s1` | the share of its caller control step a leaf callee scheduling budget is narrowed to follows that leaf own dataflow depth, so a short leaf is charged less than the longest one needs | [patch](gen-046.patch) |
| 47 | reject | 0.865 | `e1` | module_allocation charges every value the fan-out its real width and its real extra users build, instead of pricing fan-out only for a widening signed conversion | [patch](gen-047.patch) |
| 48 | reject | 2.81 | `e2` | the list scheduler holds a combinational operation back one control step when nothing waiting for its value can be scheduled in the current step, so the value is produced closer to where it is consumed | [patch](gen-048.patch) |
| 49 | reject | 0.654 | `m1` | a root caller control step is widened by a quarter of the heaviest call charge it has to host, because that part of the step is spent inside another function and was never the caller to use | [patch](gen-049.patch) |
| 50 | reject | 0.673 | `m2` | a called function module is credited three quarters of a clock budget in the control step its call finishes in, instead of the whole one | [patch](gen-050.patch) |
| 51 | reject | 0.673 | `e2` | the list scheduler leaves an operation to the next control step when the wide value it defines would cross the step boundary and the move holds fewer bits of its operands alive, which it never found a case for | [patch](gen-051.patch) |
| 52 | reject | 0.673 | `s1` | the bipartite register allocator grants its free write-source join only when the arriving value is no wider than the column, which refuses nothing, because the pair that shares a write source is the same variable twice and so always has the width it is joining | [patch](gen-052.patch) |
| 53 | reject | 0.794 | `e2` | a called function module is charged the deepest combinational run its own schedule left between two registers, instead of the whole control step of the caller | [patch](gen-053.patch) |
| 54 | reject | 0.629 | `m1` | a bounded direct-access memory operation is charged a share of its modelled access time against the control step it sits in, instead of all of it | [patch](gen-054.patch) |
| 55 | reject | 0.660 | `m2` | the bipartite register allocator stops charging the lateness of the writers a candidate register already has, leaving the arriving value own lateness, the convexity and the width terms to order the columns | [patch](gen-055.patch) |
| 56 | reject | 0.629 | `e2` | a leaf callee is handed the scheduling budget the logic it really carries needs, measured as its width-weighted dependence chain, instead of a flat share of its caller control step, so every leaf call charge of one caller falls at once | [patch](gen-056.patch) |
| 57 | reject | 0.629 | `s1` | a call whose callee fits in one control step is charged half that step instead of all of it, so the caller can chain into the rest of it | [patch](gen-057.patch) |
| 58 | reject | 0.651 | `m1` | a register that is read in the one state after the state that writes it is bound to a plain flip-flop, without the enable multiplexer in front of its D input | [patch](gen-058.patch) |
| 59 | reject | 0.651 | `m2` | a leaf callee called from inside a loop nest is handed 2.4 caller control steps of scheduling budget instead of 1.8, so each call is charged 0.6 of the step it lands in instead of 0.45 | [patch](gen-059.patch) |
| 60 | reject | 0.635 | `e2` | a chained connection is charged the fanout of the value that crosses it, its bits times its users beyond the first, instead of nothing at all | [patch](gen-060.patch) |
| 61 | reject | 0.651 | `s1` | inside one path-end class every datapath multiplexer tree buries its narrow sources and gives its shallow positions to its wide ones, so a wide source widens only the nodes near the target | [patch](gen-061.patch) |
| 62 | reject | 0.652 | `e1` | a leaf callee reached from a single call point and held to a single instance is scheduled against a budget half again its caller control step, so its body is cut into fewer states and the call costs its loop fewer cycles | [patch](gen-062.patch) |
| 63 | reject | 0.652 | `m1` | a module reached from one call point, held to one instance and not registering its inputs charges a call the delay its own schedule reached instead of the whole budget it was handed | [patch](gen-063.patch) |
| 64 | reject | 0.652 | `m2` | the list scheduler charges a single-cycle operation modelled up to half a control step longer than the step exactly one step, instead of letting its ending time run past the end of its own step | [patch](gen-064.patch) |
| 65 | reject | 0.799 | `e2` | a private leaf callee's scheduling budget is read off its own width-weighted dependence chain in absolute nanoseconds, instead of being a fixed multiple of its caller's control step | [patch](gen-065.patch) |
| 66 | reject | 0.652 | `s1` | a module scheduled against a budget wider than the design clock period charges its caller the share of that budget its body used, carried into the caller own control step, instead of the absolute delay it built in the wider one | [patch](gen-066.patch) |
| 67 | reject | 0.864 | `m1` | a control step of a callee absorbs a bounded overrun of its own end instead of opening another state, charged against a per-step allowance | [patch](gen-067.patch) |
| 68 | reject | 0.812 | `m2` | the register allocator's compatibility ladder is spaced over the whole range its sharing cost reads, so a matched pair of storage values is eight times cheaper to put in one register than an unmatched pair instead of twice | [patch](gen-068.patch) |
| 69 | reject | 0.799 | `e2` | a call is charged the cycle depth the callee own finished schedule reports, instead of the whole clock budget the callee was handed | [patch](gen-069.patch) |
| 70 | reject | 0.652 | `s1` | a private leaf callee control step carries a chain up to 1.6 of the budget it was handed, so a body wider than its budget stays one state | [patch](gen-070.patch) |
| 71 | reject | 0.900 | `e2` | the bipartite register allocator counts register crowding in multiplexer leaves instead of writers, charging nothing for a value whose own functional unit instance already writes the candidate register | [patch](gen-071.patch) |
| 72 | reject | 0.645 | `m1` | a leaf callee whose result is an argument of another call in the same basic block is handed less than one caller control step instead of the widening its call site depth earns, because its steps cannot be taken out of the caller chain while its depth is charged to the caller in full | [patch](gen-072.patch) |
| 73 | reject | 0.631 | `m2` | the step budget a basic block earns for its loop depth is raised to 1.857 of the period at depth 4 and its knee pushed out, so the widening lands on the deepest block and crosses the next point where that block chain splits into fewer control steps | [patch](gen-073.patch) |
| 74 | reject | 0.625 | `e2` | the bipartite register allocator reads a producer that ends on a control step boundary as having no combinational depth behind it, so its deepest-chain gate flags the one value that really sits on the critical path, and it charges every value the flip-flops it would add to the candidate register | [patch](gen-074.patch) |
| 75 | reject | 0.645 | `s1` | the scheduling budget a leaf callee earns for its call site loop depth is granted in whole caller control steps instead of as a fraction of one, because the caller is charged for a call in control steps and in nothing else | [patch](gen-075.patch) |
| 76 | reject | 0.616 | `m1` | a load from a one-cycle direct-access memory may share a control step with a producer that carries delay whenever the two and the glue between them fit the room the model says a step has, instead of being kept out of that step by rule | [patch](gen-076.patch) |
| 77 | reject | 0.657 | `m2` | the bipartite register allocator weighs a value lateness at one sharing level instead of eight, so the depth of a candidate register decides the spread and lateness only orders the values within a depth | [patch](gen-077.patch) |
| 78 | reject | 0.616 | `e2` | a hot leaf callee's scheduling budget is counted in whole caller control steps, claimed by the larger of its call site nesting depth and the statements of the call's own basic block that consume the call's result | [patch](gen-078.patch) |
| 79 | reject | 0.616 | `s1` | a call is charged a share of the callee own measured register to register chain instead of a share of whatever clock budget that callee was handed | [patch](gen-079.patch) |
| 80 | reject | 0.814 | `e2` | the list scheduler slides every zero delay operation of a basic block down to the control step of its earliest consumer in that block, so the value it produces crosses no control step boundary and needs no register | [patch](gen-080.patch) |
| 81 | reject | – | `e1` | a leaf callee's extra scheduling budget is priced in the register bits a control step boundary inside it would hold and divided by the call points its inputs sit behind | [patch](gen-081.patch) |
| 82 | reject | 0.632 | `e2` | module allocation credits an operation back the carry chain it does not have, because the allocator rounded its true operand width up to the next library width, at the per-bit chain delay read from the library own ripple adder | [patch](gen-082.patch) |
| 83 | reject | 0.632 | `m1` | the slack a function publishes to its callers is the share of a control step its logic really used, not the depth it packed into the wider budget it was handed | [patch](gen-083.patch) |
| 84 | reject | 0.652 | `m2` | the bipartite register allocator prices a late write at one existing writer instead of eight, so the occupancy ordering leads and lateness only breaks its ties | [patch](gen-084.patch) |
| 85 | reject | 0.632 | `e2` | the carry output connection charge is paid for the chain the operation really has, not for the library width the allocator rounded that chain up to | [patch](gen-085.patch) |
| 86 | reject | 0.632 | `s1` | a control step of a basic block inside a loop is widened to the smallest width that cuts the block own chain of charges into one control step fewer, read from those charges and never past twice the step the design was given | [patch](gen-086.patch) |
| 87 | reject | 0.649 | `m1` | the bipartite register allocator charges a value for closing a combinational loop around the candidate register, by the lateness of the chain that closes it | [patch](gen-087.patch) |
| 88 | reject | 0.620 | `m2` | the extra scheduling budget a hot leaf callee earns from its call site nesting depth is cut to the smallest value that still holds the call's charge at the caller at its floor, two and a half caller control steps instead of three and four fifths | [patch](gen-088.patch) |
| 89 | reject | 0.620 | `e2` | the per-block scheduling probe reads the bits a trial schedule leaves in registers as well as its control steps, and gets a second offer to read: the list scheduler may pass over a ready operation once when the value it would register is wider than the operands its deferral keeps alive | [patch](gen-089.patch) |
| 90 | reject | 0.620 | `s1` | a register that already closes a combinational loop around itself charges every arriving value that has no part in that loop, so the loop is priced on the column instead of on the pair | [patch](gen-090.patch) |
| 91 | reject | 0.632 | `e2` | a leaf callee earns a wider scheduling step by the shape of its own body, one basic block with no loop, instead of by how hot its call site is, because only there is the control step count decided by the delay chain alone | [patch](gen-091.patch) |
| 92 | reject | 0.632 | `m1` | a call is charged the fraction of its own control step the callee's chain fills, carried into the caller's step, instead of the callee's nanoseconds read as an absolute delay | [patch](gen-092.patch) |
| 93 | reject | 0.680 | `m2` | the bipartite register allocator charges its crowding penalty at the convexity where the writer count decides the register and the lateness of the arriving value only breaks ties between the registers that already hold the same number | [patch](gen-093.patch) |
| 94 | reject | 0.632 | `e2` | a straight-line leaf callee is granted the whole caller control steps its own dependence depth crosses, instead of a flat two, so the grant sees the size of the chain it widens a step for | [patch](gen-094.patch) |
| 95 | reject | 0.620 | `s1` | a call is charged the third of its callee own modelled chain this device delivers, instead of the whole control step the model falls back to when the chain does not fit | [patch](gen-095.patch) |
| 96 | reject | 0.620 | `m1` | an operation starting in a control step is charged three quarters of the modelled combinational chain that step has already accumulated, because the sum of worst-case library delays measures the envelope and not the path | [patch](gen-096.patch) |
| 97 | reject | 0.620 | `m2` | a straight-line leaf callee is granted a quarter step past one of its caller, instead of two whole steps, because what a grant has to clear is the callee own chain overrunning its step and nothing past that | [patch](gen-097.patch) |
| 98 | reject | 0.620 | `e2` | a call to a callee that holds no sequential state of its own is charged no control step at all, only the combinational delay already measured for it, because one state is the fewest a state machine can have and not evidence that a clock edge is needed | [patch](gen-098.patch) |
| 99 | reject | 0.620 | `s1` | among ready operations of the same mobility the list scheduler takes the one that retires storage values first, instead of the one its vertex name puts first | [patch](gen-099.patch) |
| 100 | reject | 0.813 | `e2` | the bipartite register allocator charges a sharing pair the write enable and multiplexer selector terms the controller has to decode to tell the two writes apart, on top of the parent lateness penalty | [patch](gen-100.patch) |
