# Code diff trace of `correlation`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 2.0,
  "constdiv_lowering_mode": "linarch",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "nr1",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 20,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TTT_CLIQUE_COVERING2",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "list2",
  "shared_input_registers": true,
  "timing_model": "SIMPLE"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.723 | `i1` | size the wildcard function-constraint instance budget by per-basic-block call concurrency, capped at 2 and only for small callees | [patch](gen-001.patch) |
| 2 | accept | 0.636 | `i1` | credit one register-overhead delay back to every single-cycle non-memory unit, capped at half its own credited delay, so chained operations stop paying it at each link | [patch](gen-002.patch) |
| 3 | reject | 0.731 | `i1` | let an asynchronous-memory load chain inside a control step when its modelled path, address mux included, closes within half the step, instead of banning the chaining outright | [patch](gen-003.patch) |
| 4 | reject | 0.740 | `i1` | give the chordal register allocator an affinity-guided colour choice: keep its elimination order and its register count, but place each storage value in the register whose current occupants it is most related to, instead of the lowest one that happens to be free | [patch](gen-004.patch) |
| 5 | reject | 0.612 | `m1` | let an asynchronous array read share a control step when the clock budget has room for it, and refuse the chain only when the operation ahead of it produces the address it reads | [patch](gen-005.patch) |
| 6 | reject | 0.612 | `m2` | halve the setup-and-hold window the list scheduler reserves at a control step boundary | [patch](gen-006.patch) |
| 7 | accept | 0.605 | `e2` | width-priced affinity recoloring in the chordal register allocator: place each storage value in the register whose current occupants it is most related to, but only among the registers already wide enough to hold it, so a merge never adds a flip-flop | [patch](gen-007.patch) |
| 8 | reject | 0.612 | `s1` | cap a called function at one instance when its body is too large to duplicate, instead of leaving that decision to an explicit function constraint on the command line | [patch](gen-008.patch) |
| 9 | reject | 0.605 | `m1` | defer a chained operation that still has a whole control step of ASAP/ALAP mobility out of a control step whose modelled path has already passed three quarters of the budget, so depth leaves the deepest step at an unchanged step count | [patch](gen-009.patch) |
| 10 | reject | 0.616 | `m2` | raise the width-priced affinity recoloring baseline from 1 to 2, so a merely-same-unit-type occupant stops attracting and an unrelated one repels, and only a producer-consumer pair, common inputs or the same unit instance still pull a storage value into a register | [patch](gen-010.patch) |
| 11 | reject | 0.605 | `e2` | scale a called function step budget by how hot it is on the call graph, giving a cold called function half the clock period to schedule against so its internal chains stop setting the design critical path | [patch](gen-011.patch) |
| 12 | reject | 0.605 | `s1` | charge no delay to a shift by a constant amount, which the netlist wires instead of building a barrel shifter, so a chain through one keeps the control step the scheduler has already paid for | [patch](gen-012.patch) |
| 13 | reject | 0.625 | `m1` | give the true port of every datapath multiplexer to the input fewer distinct states activate, so each selector costs the controller at most half of its port transitions to decode | [patch](gen-013.patch) |
| 14 | reject | 0.612 | `m2` | grant each wildcard-constrained called function two instances instead of one | [patch](gen-014.patch) |
| 15 | reject | 0.612 | `e2` | price the chained-operation register overhead credit by the width of the unit it is credited to: up to three quarters of the credited delay at one bit, the previous half at 32 bits, a quarter at 64, bounded so that no unit is ever credited down to free | [patch](gen-015.patch) |
| 16 | reject | 0.612 | `s1` | price the address multiplexer of a shared asynchronous memory port instead of refusing to chain a load from it inside a control step | [patch](gen-016.patch) |
| 17 | reject | 0.679 | `m1` | give a called function the top function never calls itself one instance of each wide operation type, so its units are shared instead of replicated | [patch](gen-017.patch) |
| 18 | reject | 0.616 | `m2` | credit two register delays back to every single-cycle non-memory unit instead of one, so a chained operation stops paying the capture register window as well as the launching one | [patch](gen-018.patch) |
| 19 | reject | 0.616 | `e2` | let a contended asynchronous memory read be chained when the control step still holds its fully priced ending time, one whole controller decode and the setup-and-hold window, instead of banning the chaining outright | [patch](gen-019.patch) |
| 20 | reject | 0.605 | `s1` | put relation strength ahead of crowd in the width-priced affinity recoloring: among the registers of least width growth prefer the one whose strongest single relation to the storage value is highest, and only then the one of highest summed excess | [patch](gen-020.patch) |
| 21 | reject | 0.735 | `e1` | price the chained-operation register overhead credit by loop nesting: credit one register overhead per level of loop the operation sits in, up to three, nothing at all outside a loop, and never more than half of the operation own delay | [patch](gen-021.patch) |
| 22 | reject | 0.604 | `m1` | contention before merit in the list scheduler: a control step offers itself first to the functional unit type whose operations must queue most heavily on one instance, and speed and area only choose between types under equal sharing pressure | [patch](gen-022.patch) |
| 23 | reject | 0.596 | `m2` | let a merged pair of single-cycle operations overrun the budgeted clock by a tenth instead of having to fit in 97 per cent of it, so the module binding performance conflict test keeps fewer compatibility edges out of the graph the clique coverer is given | [patch](gen-023.patch) |
| 24 | reject | – | `e2` | give a root function a quarter more step budget than the modules it calls, so the function whose control steps are the design cycles may chain more per step | [patch](gen-024.patch) |
| 25 | reject | 0.596 | `s1` | price the chained asynchronous read instead of refusing it: a shared distributed-RAM read may start inside a control step when its chain still ends there with one state decode and one multiplexer delay reserved, so the operation computing its address stops buying a step of its own | [patch](gen-025.patch) |
| 26 | reject | 0.623 | `e2` | width-class subsumption in the register conflict test: two storage values of the same kind may share a register while their register width classes stay within one power of two, instead of needing identical width for signed and floating point values and an identical ceil_pow2 class for everything else | [patch](gen-026.patch) |
| 27 | reject | 0.623 | `m1` | stop a bare wildcard instance constraint from also removing a called function from the dominator analysis when its call sites are no more numerous than the instances it grants | [patch](gen-027.patch) |
| 28 | reject | 0.623 | `m2` | charge every multiplexer input the module binder would add twice its characterized area, so a share has to buy more than the multiplexing it costs | [patch](gen-028.patch) |
| 29 | reject | 0.623 | `e2` | pool pressure decides how far the register width-class subsumption reaches: a pair of storage values gets the width spread its less crowded pool earns, equal classes where a pool holds less than half of the average pool's values, one power of two at the average, and two where both pools hold at least twice as many | [patch](gen-029.patch) |
| 30 | reject | 0.601 | `s1` | charge a caller the operand multiplexer levels that this pass own sharing decision builds, by shortening only that caller scheduling clock period, never a callee one | [patch](gen-030.patch) |
| 31 | reject | 0.609 | `m1` | charge an operation bound to an instance-limited unit the delay of the multiplexer tree that interleaves the operations sharing that instance, under every timing model and not only under the EC connection model | [patch](gen-031.patch) |
| 32 | reject | 0.601 | `m2` | give the modulo scheduler six times the strikes before it abandons an initiation interval, so that a crowded modulo reservation table can be walked past instead of giving up on the interval | [patch](gen-032.patch) |
| 33 | reject | 0.601 | `e2` | credit a leaf shared callee the clock its callers were charged for, one register boundary per call site that has to queue on one instance | [patch](gen-033.patch) |
| 34 | reject | 0.742 | `s1` | charge the chained-operation register overhead credit back at every link of a chain the scheduler holds in one control step, so the overhead is paid once by the step and not once by every operation inside it | [patch](gen-034.patch) |
| 35 | reject | 0.735 | `e1` | let a chained operation overrun the control step boundary by what it needs, out of a per-step budget of a tenth of the scheduling clock and never by more than its own modelled delay, instead of refusing every operation whose window passes the boundary | [patch](gen-035.patch) |
| 36 | reject | 0.604 | `m1` | keep a register for the value that shares its wire: a lookahead key in the width-priced affinity recoloring, so a weakly related value steps aside from a register that an unplaced value it conflicts with needs for a strong relation | [patch](gen-036.patch) |
| 37 | reject | 0.604 | `m2` | raise the chained-operation register overhead credit from one register delay to two, so a single-cycle unit chained inside a control step is credited the overhead at both ends of its register-to-register characterization | [patch](gen-037.patch) |
| 38 | reject | 0.604 | `e2` | a chained edge pays the operand multiplexer tree it crosses, the consumer one, and not the producer one its path never enters | [patch](gen-038.patch) |
| 39 | reject | 0.604 | `s1` | balance the register input mux instead of falling back on the register index: among the registers that tie on width growth, strongest relation and summed affinity, the width-priced recoloring takes the one holding the fewest distinct producers | [patch](gen-039.patch) |
| 40 | reject | 0.662 | `e2` | exempt a callee too small for sharing to be worth its price from the blanket function constraint, so its instance count is left to module allocation instead of being pinned at one for the whole design | [patch](gen-040.patch) |
| 41 | reject | 0.596 | `m1` | charge a chained data edge the decode delay of the state it is chained inside, so a control step that forwards a value combinationally pays for the controller that steers the receiving operation | [patch](gen-041.patch) |
| 42 | reject | 0.596 | `m2` | lower the width-priced affinity recoloring baseline from 2 to 0, so occupancy itself attracts and every non-conflicting occupant pulls a storage value into its register, related or not | [patch](gen-042.patch) |
| 43 | reject | 0.596 | `e2` | offer a wildcard-constrained callee to the dominator sharing decision when merging its per-caller instances into one module costs at most one operand multiplexer level per instance it saves | [patch](gen-043.patch) |
| 44 | reject | 0.742 | `s1` | charge the chained-operation credit back the operand multiplexer level the forwarded value crosses, so a shallow unit whose delay is of the order of one multiplexer keeps no register credit | [patch](gen-044.patch) |
| 45 | reject | 0.631 | `m1` | order every multiplexer tree input by the width of the state decode its selector costs, narrowest deepest, instead of by the source type alone | [patch](gen-045.patch) |
| 46 | reject | 0.623 | `m2` | retune the caller operand multiplexer charge from three percent of the scheduling budget per level to the eight thousandths the netlist says one level is worth | [patch](gen-046.patch) |
| 47 | reject | 0.601 | `e2` | charge a call the longest control step its callee really measured, not the whole clock budget, naming the credit and freeing it from the function-proxy switch | [patch](gen-047.patch) |
| 48 | reject | 0.601 | `s1` | price the state-steered address multiplexer of a chained load on a shared asynchronous array instead of banning the chain | [patch](gen-048.patch) |
| 49 | reject | 0.714 | `e1` | cap a carry-propagate unit in every function at the instances one basic block of it can use, so cross-block replication of adders, subtracters and pointer arithmetic stops being built | [patch](gen-049.patch) |
| 50 | reject | 0.596 | `e2` | price a unit against the whole operand multiplexer network its own sharing builds, one two-to-one multiplexer per operand port, so a unit cheaper than that network is given an instance per operation instead of a multiplexer | [patch](gen-050.patch) |
| 51 | reject | – | `m1` | credit one register boundary back per chained data edge, in the scheduler where the chain is known, instead of per unit type capped at half the unit own delay | [patch](gen-051.patch) |
| 52 | reject | 0.596 | `m2` | double the step between the tiers of the register compatibility weight table, leaving the no-relation and same-unit-type crowd term where the affinity baseline was tuned for them, so a genuinely shared wire outranks a larger crowd of weak relations | [patch](gen-052.patch) |
| 53 | reject | 0.596 | `e2` | let the instance count pay for the operand multiplexer network it builds: a unit type whose queued operations build more multiplexers than another copy of the unit costs is admitted more instances | [patch](gen-053.patch) |
| 54 | reject | 0.604 | `s1` | the step is offered first to every memory-access unit, direct channels included, and only then by sharing pressure, so the contention order cannot displace a load or a store | [patch](gen-054.patch) |
| 55 | reject | 0.603 | `e2` | per-operation execution frames in module binding: a shared functional unit imposes no common frame on the operations bound to it, so each one pays the operand multiplexer the sharing inserts and not the latest operand arrival among its clique | [patch](gen-055.patch) |
| 56 | accept | 0.570 | `m1` | cap a replicated arithmetic unit in every function at the instances one basic block of it can use, so copies that no schedule can keep busy together stop being built | [patch](gen-056.patch) |
| 57 | reject | 0.604 | `m2` | rank the candidate unit types of an operation by area before worst execution time, so an operation with a choice is offered to the smallest variant first instead of the fastest one | [patch](gen-057.patch) |
| 58 | reject | 0.595 | `e2` | probe | [patch](gen-058.patch) |
| 59 | reject | – | `s1` | fold across blocks every unit type whose operands say it is real silicon, not only the carry-width list: a type is capped at its busiest block when the fold takes out at least one unit whose operation reads two or more values that are not constants | [patch](gen-059.patch) |
| 60 | reject | 0.599 | `m1` | charge an operation the width bit-value analysis proves it carries instead of the width of its unit type, priced by this library own adder at the two widths | [patch](gen-060.patch) |
| 61 | reject | 0.592 | `m2` | remove the area side of the small-unit sharing exemption in module binding, lowering it from 2.0 operand multiplexer networks to 0.0, so only the eight-bit precision rule still refuses a cheap pair of operations their shared instance | [patch](gen-061.patch) |
| 62 | reject | 0.616 | `e2` | offer the per-block instance cap to every datapath operation type instead of to a hand-written list of carry-width ones, and let the silicon pricing already in the flow keep only the folds that pay | [patch](gen-062.patch) |
| 63 | reject | 0.596 | `s1` | give one multiplier array to the two multiplies of the square root, which sit on one dependence chain, so no control step can keep two of them busy | [patch](gen-063.patch) |
| 64 | reject | 0.874 | `e1` | cap the instances of a functional unit type the list scheduler may start in one control step at the operations of that type in the basic block divided by the ASAP levels they occupy | [patch](gen-064.patch) |
| 65 | reject | 0.602 | `e2` | fold a unit type across the basic blocks of a function whenever one copy of it carries more multiplexer levels than sharing it builds, the test that admits the variable shifters this design is mostly made of | [patch](gen-065.patch) |
| 66 | reject | 0.583 | `m1` | exempt an operation with a constant operand from an operation-name instance cap, so folding a unit type no longer collapses the constant-characterized units the netlist wires instead of building | [patch](gen-066.patch) |
| 67 | reject | 0.623 | `m2` | give the chained-start test a physical tolerance, one two-to-one multiplexer level of the widest word, instead of a float-comparison epsilon, so a load whose address settles inside that level stops counting as a late start | [patch](gen-067.patch) |
| 68 | reject | 0.610 | `e2` | bound every register in the chordal allocator at the load the register count makes it carry, ceil(storage values / registers), so the affinity choice can no longer pile storage values into one register and deepen its input multiplexer tree | [patch](gen-068.patch) |
| 69 | reject | 0.608 | `s1` | credit one register overhead back for every level after the first of a multiplexer tree, so a cascade stops paying the launch delay at each of its levels | [patch](gen-069.patch) |
| 70 | reject | 0.583 | `m1` | hold an operation with a control step of mobility back one step when its result cannot be read in the step it is offered, so a value stops waiting in a register for a consumer that cannot run yet | [patch](gen-070.patch) |
| 71 | reject | 0.574 | `m2` | spread the register compatibility weight ladder by powers of 64 instead of by one, so the affinity recoloring ranks a register by the strongest relation it has to a storage value and not by how many weak ones it has collected | [patch](gen-071.patch) |
| 72 | reject | 0.591 | `e2` | spend the fold only on the units that carry a result across their width, comparators included by that criterion, and put the cap on the functional unit so the constant-operand exemption no longer hands it back | [patch](gen-072.patch) |
| 73 | reject | – | `s1` | key the refusal to chain a memory operation after a load on which memory each of them touches, so two accesses to two different distributed rams stop costing a control step they cannot contend in | [patch](gen-073.patch) |
| 74 | reject | 0.603 | `e2` | drive the operand port assignment nothing in the tree ever set: give every commutative two-operand operation the orientation that adds the fewest new sources to the two interchangeable input ports of its shared functional unit instance | [patch](gen-074.patch) |
| 75 | reject | 0.603 | `m1` | bound the fold by depth as well as by concurrency -- a shared instance steers at most as many operations as its own unit levels can pay for, so the steering tree is never deeper than the logic it shares | [patch](gen-075.patch) |
| 76 | reject | 0.596 | `m2` | credit two register delays, not one, to every chained single-cycle unit, the characterization's own count of the registers a chained operation neither launches from nor settles into | [patch](gen-076.patch) |
| 77 | reject | 0.590 | `e2` | cap each register at the multiplexer inputs the register count makes unavoidable, counted on distinct writer instances so two values from one module still merge for free | [patch](gen-077.patch) |
| 78 | reject | 0.605 | `s1` | count the instance cap in the library width classes of a type, so an instance it keeps is never the wide unit built to serve a narrow operation | [patch](gen-078.patch) |
| 79 | reject | 0.596 | `e2` | bound a specialized unit delay by the general all-operands-variable unit of the same template and precision, so a specialization is never charged more than the unit whose logic it is a subset of | [patch](gen-079.patch) |
| 80 | reject | 0.609 | `m1` | refuse a combinational chain that would carry a second heavy unit, heavy meaning the operation own modelled duration takes more than a fifth of the control step | [patch](gen-080.patch) |
| 81 | reject | 0.609 | `m2` | give each unit key of the fold two instances per instance it leaves of the operation, one per width class the key was thought to stand for | [patch](gen-081.patch) |
| 82 | reject | 0.592 | `e2` | re-key every instance cap onto the specialized unit it was collapsing, each held at the operations its own busiest basic block can keep busy | [patch](gen-082.patch) |
| 83 | reject | 0.590 | `s1` | let a load chain after the operation that computes its address and charge it the delay of the address multiplexer its memory channel carries, instead of refusing the chain outright | [patch](gen-083.patch) |
| 84 | reject | 0.727 | `e1` | withdraw the small-unit sharing exemption in module binding from a cross-block pair that keeps slack for its operand multiplexer, so the copies no schedule can keep busy together fold in the compatibility graph | [patch](gen-084.patch) |
| 85 | reject | 0.592 | `m1` | fold a lone specialization back under the cap, so a variant earns a unit of its own only when two or more operations can share it | [patch](gen-085.patch) |
| 86 | reject | – | `m2` | let an operation carrying up to three connection offsets of its own delay, and not only a wire, be moved to the latest control step that still reads it inside a pipelined loop | [patch](gen-086.patch) |
| 87 | reject | 0.587 | `e2` | decode only the input a multiplexer forces the controller to decode, and let it be the lighter of the two, so every selector equation narrows at an unchanged datapath | [patch](gen-087.patch) |
| 88 | reject | 0.579 | `s1` | refuse a fold whose shared instance would be steered by more operations than three levels of multiplexer can select, so the deepest state decode the fold builds is never bought | [patch](gen-088.patch) |
| 89 | reject | 0.639 | `e2` | exempt a late-starting load from the port-contention ban when the connection time of its own chain is already charged the address multiplexer of the shared port, and keep the ban below that threshold | [patch](gen-089.patch) |
| 90 | reject | 0.589 | `m1` | repair the first-fit register binding in place with single-value moves, so the affinity grouping and the multiplexer-input cap finally reach the one function whose register file sets the path | [patch](gen-090.patch) |
| 91 | reject | 0.630 | `m2` | lower the steering bound from three levels of multiplexer to two, eight operations to four, so a fold that leaves seven operations decoding one instance is refused with the one that left ten | [patch](gen-091.patch) |
| 92 | reject | 0.590 | `e2` | fold every specialized unit only as deep as two levels of steering multiplexer allow, instead of refusing a deep fold whole, so a cap is a number between one instance and one per operation | [patch](gen-092.patch) |
| 93 | reject | 0.614 | `s1` | order every multiplexer tree by when its inputs are ready instead of by how many there are, so the input the control step waits for meets the target through one level and the early ones absorb the rest | [patch](gen-093.patch) |
| 94 | reject | 0.592 | `e2` | choose the unit types an instance cap folds by what the netlist builds -- every type whose operations all read two values, never one that reads a constant -- instead of by the family the unit belongs to | [patch](gen-094.patch) |
| 95 | reject | 0.573 | `e2` | exempt an operation from an operation-name instance cap only when the netlist builds nothing for it, so the constant shifts stay wires and the adds that read a constant go back under the cap | [patch](gen-095.patch) |
| 96 | reject | 0.590 | `m1` | hold an operation of a share-worthy unit type out of a control step whose instance of it is already busy, for as long as its own float allows, so the schedule stops asking for instances no cap can take back | [patch](gen-096.patch) |
| 97 | reject | 0.599 | `m2` | credit the fold one multiplexer level for removing a whole unit rather than a rank of an operand tree, so a fold that breaks even on the level count is taken instead of refused | [patch](gen-097.patch) |
| 98 | reject | 0.599 | `e2` | size every operation-name instance cap at the operations it is left holding, counted per basic block, so the number the exemption emptied stops permitting the copies it was sized for | [patch](gen-098.patch) |
| 99 | reject | 0.573 | `s1` | hold an operation out of a control step whose clock budget it would spend to the last multiplexer delay, so module binding still has the slack it needs to fold the operation onto a shared instance | [patch](gen-099.patch) |
| 100 | reject | 0.594 | `e2` | take the write enable off every register whose values each live across exactly one state transition, so the controller stops decoding a load term for it and the backend stops building the multiplexer that enable becomes in front of each of its bits | [patch](gen-100.patch) |
