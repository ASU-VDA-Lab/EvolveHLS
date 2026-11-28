# Code diff trace of `mvt`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 1.95,
  "constdiv_lowering_mode": "llvm_magic",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 1.0,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "binary",
  "function_proxy": false,
  "hls_div": "nr1",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 200,
  "memory_policy": "ALL_BRAM",
  "module_binding": "WEIGHTED_COLORING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "BIPARTITE_MATCHING",
  "registered_inputs": "auto",
  "rom_duplication": false,
  "scheduler": "list1",
  "shared_input_registers": true,
  "timing_model": "SIMPLE"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | accept | 0.577 | `i1` | a bare wildcard constraint gives the largest-bodied callee two instances instead of one | [patch](gen-001.patch) |
| 2 | reject | 0.858 | `i1` | a carry-chain unit is charged the width its operands really use, not its rounded-up precision | [patch](gen-002.patch) |
| 3 | reject | 0.656 | `i1` | a chained load on a shared asynchronous memory is refused only when the address mux it needs does not fit the control step | [patch](gen-003.patch) |
| 4 | reject | 0.656 | `i1` | two values share a register whenever the flip-flops would be the same width, whatever their signedness or integer/real class | [patch](gen-004.patch) |
| 5 | reject | 0.577 | `m1` | a call is charged the depth the callee scheduling used, not the whole clock budget | [patch](gen-005.patch) |
| 6 | reject | 0.589 | `m2` | list scheduling admits a chained operation only while the chain stays under 0.75 of the control step, not up to the whole period | [patch](gen-006.patch) |
| 7 | reject | 0.577 | `e2` | a register sharing pair is ranked by the width it really uses, not by dataflow affinity alone | [patch](gen-007.patch) |
| 8 | reject | 0.577 | `s1` | a wildcard-capped callee is widened when its calls can overlap, not because its body is the largest | [patch](gen-008.patch) |
| 9 | reject | 0.577 | `m1` | a load on an arbitrated memory unit may be chained, charged the controller delay, instead of being refused for starting late in its control step | [patch](gen-009.patch) |
| 10 | reject | 0.577 | `m2` | two storage values may share a register when they need the same register width, whatever their type | [patch](gen-010.patch) |
| 11 | reject | 0.577 | `e2` | a wildcard-capped callee is widened only when its body reaches 0.75 of the largest widenable body, not wherever its calls can overlap | [patch](gen-011.patch) |
| 12 | reject | 0.606 | `s1` | a bounded multi-cycle call is charged its callee s output delay, not the callee s worst internal control step | [patch](gen-012.patch) |
| 13 | accept | 0.564 | `m1` | two values read on one common functional-unit input port may share a register even when different units write them | [patch](gen-013.patch) |
| 14 | reject | 0.535 | `m2` | the one wildcard-capped callee picked for widening is given room for three instances instead of two | [patch](gen-014.patch) |
| 15 | reject | 0.536 | `e2` | a carry is charged to the chain edge only where the result has more than one bit for a carry to ripple into | [patch](gen-015.patch) |
| 16 | accept | 0.491 | `s1` | a cheap operation is chained one of its own execution times past the end of the control step, instead of being pushed into the next step behind a register | [patch](gen-016.patch) |
| 17 | reject | 0.491 | `m1` | a wildcard widening spends an area budget over the largest callee bodies, instead of one extra instance on one | [patch](gen-017.patch) |
| 18 | reject | 0.687 | `m2` | a chained operation is credited back the whole register round trip, two setup-hold times instead of one, against its characterized execution time | [patch](gen-018.patch) |
| 19 | reject | 0.482 | `e2` | an operation whose result is a single bit is a tail of its chain whatever its execution time costs, read off the width of the result instead of off the time | [patch](gen-019.patch) |
| 20 | reject | 0.482 | `s1` | a pair sharing one functional unit is charged that unit's own execution time, not the end of the chain hanging off the other operation | [patch](gen-020.patch) |
| 21 | reject | 0.482 | `e1` | a unit is credited the area of the multiplexer it would be shared through whenever its own area is no larger, read off the two areas instead of off a node-kind flag, and the margin above the multiplexer scales with the width | [patch](gen-021.patch) |
| 22 | reject | 0.482 | `m1` | a control step may use only its balanced share of one functional unit type, the type operation count over the region ASAP critical path, so an unconstrained type stops being bounded by time alone | [patch](gen-022.patch) |
| 23 | reject | 0.491 | `m2` | the bipartite register allocator normalizes its per-member sharing cost against the top of the compatibility ladder its weights can actually reach, not the nominal maximum | [patch](gen-023.patch) |
| 24 | reject | 0.482 | `e2` | a callee too small to be worth sharing is recognised by the size of its own body, read off its control flow graph, instead of by its name on a fixed list | [patch](gen-024.patch) |
| 25 | reject | 0.570 | `s1` | a chained single-cycle operation is admitted whenever its predecessor ended inside the control step, the step overrunning by that one operation own delay up to half a period | [patch](gen-025.patch) |
| 26 | accept | 0.470 | `m1` | a value joining a register is charged the flip-flops that register grows by, so the bipartite allocator packs values of one width together instead of letting a wide value widen a narrow register | [patch](gen-026.patch) |
| 27 | reject | 0.489 | `m2` | a callee the constraints hold to at most two instances is admitted to the dominator-based sharing analysis, instead of only one held to exactly one | [patch](gen-027.patch) |
| 28 | reject | 0.489 | `e2` | a left shift is allocated at the width of its result when that is narrower than its widest operand, read off the result instead of off the name of the operation | [patch](gen-028.patch) |
| 29 | reject | 0.484 | `s1` | the sources of a multiplexer tree are ordered by the widest value each carries, inside the two groups the timing rule already makes, so the tree pairs values of one width instead of pairing them in arrival order | [patch](gen-029.patch) |
| 30 | reject | 0.489 | `m1` | a callee that one caller builds several copies of is shared inside that caller when its own body is large enough to pay for the collapse, instead of being skipped for having no second caller | [patch](gen-030.patch) |
| 31 | reject | 0.622 | `m2` | the schedule is charged seven tenths of the technology library characterized times, so one control step carries what the flattened netlist can carry instead of the sum of the units standalone delays | [patch](gen-031.patch) |
| 32 | reject | 0.489 | `e2` | an operation is admitted to a control step only while the step does not have to grow the number of instances of its functional unit type past the number another step has already paid for, and that growth is charged against a bounded deferral budget rather than forbidden | [patch](gen-032.patch) |
| 33 | reject | 0.481 | `s1` | an operation type whose operations are alike -- every one of them fed by other operations, all at one width -- is named with a resource count equal to its number of operations, so binding may collapse its instances instead of never being allowed to | [patch](gen-033.patch) |
| 34 | reject | 0.489 | `e1` | a producer is charged for the carry it hands on in proportion to the bits of its own result, so a single-bit comparison is charged nothing and a producer wider than a word is charged a word | [patch](gen-034.patch) |
| 35 | reject | 0.489 | `m1` | a ready operation is taken in the order of the live register bits it moves, the bits of the operands it is the sole consumer of less the bits of its own result, instead of the alphabetical order of its name | [patch](gen-035.patch) |
| 36 | reject | 0.484 | `m2` | one rung of the register affinity ladder is worth four members of a register instead of one, so the bipartite allocator groups values by what they have in common rather than filling registers evenly | [patch](gen-036.patch) |
| 37 | reject | 0.489 | `e2` | a producer is charged for the carry it hands on over the bits of its own result plus the bits its consumer widens that result by, so a chain that stays at one width chains free and an edge that widens pays the whole word | [patch](gen-037.patch) |
| 38 | reject | 0.498 | `s1` | a producer whose result can only wait is held back one control step toward its readers, once, when the step already carries work and the wait moves more live register bits off the step boundary than onto it | [patch](gen-038.patch) |
| 39 | reject | 0.475 | `m1` | a value is charged every member of a candidate register that the stock pair screen refuses it a register with, so the bipartite assignment builds registers out of one width and type class and the sharpened affinity ladder only breaks ties | [patch](gen-039.patch) |
| 40 | reject | 0.491 | `m2` | the dominator pass admits a callee the design may build twice to the common-dominator placement, not only one it may build once | [patch](gen-040.patch) |
| 41 | reject | 0.491 | `e2` | among operations the list scheduler priority cannot separate, the one that leaves fewer bits waiting in registers goes first, the bits read off the values the operation defines and the share of the values it reads | [patch](gen-041.patch) |
| 42 | reject | 0.474 | `s1` | the bipartite register allocator charges a value the width distance to the register it is offered, the flip-flops the register grows by at one unit per bit and the register bits the value would leave unused at one unit per four | [patch](gen-042.patch) |
| 43 | accept | 0.456 | `m1` | an operation type is named with a resource count equal to its number of operations whenever module allocation could never have specialized any of its operations on a constant operand, read off the same required-values list allocation itself reads | [patch](gen-043.patch) |
| 44 | reject | 0.463 | `m2` | the sharing screen's area ratio is measured against three quarters of an input multiplexer instead of the whole one, so module binding admits a unit from one and a half multiplexers up instead of two | [patch](gen-044.patch) |
| 45 | reject | 0.468 | `e2` | the bipartite register allocator reads the per-member affinity deficit against the top of the general compatibility ladder instead of against the constant get_max_weight returns, so sharing a register stops being priced above widening one | [patch](gen-045.patch) |
| 46 | reject | 0.507 | `s1` | an operation type is named with a resource count equal to its number of operations when at least two of its operations are carried by a unit worth the multiplexer that sharing it would add, read off the carry and bitwise split module allocation itself prices the kinds by, so a literal operand no longer closes an adder and no literal can open a gate | [patch](gen-046.patch) |
| 47 | reject | 0.489 | `e1` | an allocated unit type is named with a resource count equal to its number of operations at the end of module allocation, where naming it costs no constant specialization, and only where the unit is worth the two input multiplexers a collapse of its instances adds | [patch](gen-047.patch) |
| 48 | reject | 0.857 | `m1` | at most three operations of their own delay may be chained one behind the other inside one control step, counted on the operations themselves and reset at every step boundary, beside the step time budget that already bounds the same chain | [patch](gen-048.patch) |
| 49 | reject | 0.489 | `m2` | a called function with every call coming from one single caller is left unshared only when that caller calls it once, so the skip counts the instances this step already computed instead of counting callers | [patch](gen-049.patch) |
| 50 | reject | 0.557 | `e2` | every allocated unit type is named with a resource count equal to its number of operations unless allocation folded it onto a literal, read off the fu_list key that records the fold instead of the library area the screen it mirrors measures | [patch](gen-050.patch) |
| 51 | reject | 0.512 | `s1` | an operation chained behind another inside one control step is charged a quarter less than the time its predecessor spent in that step, because no register stands between the two and the backend lays the pair out as one logic cone | [patch](gen-051.patch) |
| 52 | reject | 0.489 | `e2` | a pair may share one functional unit when the unit is bigger than the multiplexers that very share was estimated to need, read off the pair instead of off a precision floor and a fixed count of multiplexers | [patch](gen-052.patch) |
| 53 | reject | 0.517 | `m1` | a unit type whose own area is larger than the multiplexer sharing it would cost is named a resource count equal to its number of candidate operations, named inside module allocation after specialization so the count costs nothing, which takes the sharing screen in module binding out of the decision | [patch](gen-053.patch) |
| 54 | reject | 0.469 | `m2` | the list scheduler holds back a tenth of a control step at its end, on top of the technology setup and hold time, before a chain may be admitted into that step | [patch](gen-054.patch) |
| 55 | reject | 0.445 | `e2` | the sharing screen in module binding measures a unit against the multiplexers the collapse of this one pair would build, total_muxes net of the downstream multiplexer inputs it removes, instead of against the type-level two | [patch](gen-055.patch) |
| 56 | reject | 0.488 | `s1` | the width test that decides whether letting binding collapse a type can pay is asked of each operation instead of of the whole type, so one narrow operation no longer vetoes the name for every wide operation carrying it | [patch](gen-056.patch) |
| 57 | reject | 0.460 | `m1` | an operation chained to a predecessor inside the same control step is credited one setup and hold time of its own execution time, because a chained link does not pay a register interface | [patch](gen-057.patch) |
| 58 | reject | 0.461 | `m2` | the module sharing screen opens at one input multiplexer per unit instead of two, so the cheap end of the library that the ratio floor pins there is allowed to share at all | [patch](gen-058.patch) |
| 59 | reject | 0.447 | `e2` | the width screen on which operation types get a resource count becomes a price instead of a veto -- a type is named when its operations average at least half the width of its widest, so halving the instance count pays for the merge, rather than being refused on its first narrow member | [patch](gen-059.patch) |
| 60 | reject | – | `s1` | a resource count is given to an operation type whose unit is deeper than the multiplexer tree its own operation count would build, which clears the per-literal unit key and lets binding collapse the deep types | [patch](gen-060.patch) |
| 61 | reject | 0.473 | `m1` | a value is charged the input its driver adds to the register input multiplexer, so values written by one functional unit instance seek the same register | [patch](gen-061.patch) |
| 62 | reject | 0.463 | `m2` | an operation type is named with a resource count only when it has at least three operations, so the name is never bought for the single merge a two-operation type offers | [patch](gen-062.patch) |
| 63 | reject | 0.469 | `e2` | an operation-name resource count keeps each precision of the named type on its own functional unit entry, instead of merging every precision of the name onto one entry sized for its widest member | [patch](gen-063.patch) |
| 64 | reject | 0.445 | `s1` | an indirect access memory unit whose library time does not fit the cycles it is given is modelled as ending at the clock edge that closes its last cycle, measured from that edge rather than from where its inputs arrived | [patch](gen-064.patch) |
| 65 | reject | 0.513 | `e1` | an operation type is named with a resource count when the multiplexer inputs its collapse would build, counted port by port over the distinct values its operations read, are worth less than the functional unit bits the collapse gives back | [patch](gen-065.patch) |
| 66 | reject | 0.489 | `e2` | the multiplexers a share costs are counted as the input ports the unit really has to multiplex, read off its own operations required values, instead of the two the sharing screen constant assumes | [patch](gen-066.patch) |
| 67 | reject | 0.489 | `e2` | the balanced share is counted over the unit type an operation is actually filed under, every unit of its can_implement_set when it is unbound, and it never refuses an operation chained behind a predecessor ending in this control step | [patch](gen-067.patch) |
| 68 | reject | 0.447 | `m1` | module binding prices the multiplexers a merge adds against the unit instances it removes on the path it takes for every type whose instance count this compiler constrains, the path that until now ran with no cost screen at all | [patch](gen-068.patch) |
| 69 | accept | 0.433 | `m2` | the sharing screen's area ratio is measured against half an input multiplexer instead of three quarters, so module binding admits a unit from one multiplexer up while the multiplexer-sized floor stays refused by the one lut-equivalent gen-21's credit keeps it short of the line | [patch](gen-069.patch) |
| 70 | reject | 0.447 | `e2` | every bounded multi-cycle operation is measured from the clock edge it waits for rather than from where its inputs arrived, so the in-step offset comes back out of the library time instead of sliding the ending time out of the control step | [patch](gen-070.patch) |
| 71 | reject | 0.457 | `s1` | module binding refuses the compatibility edge of a merge whose input multiplexers cost at least the unit instance it saves, for the constrained types whose merges nothing priced, so the price sits on the edge every clique solver reads | [patch](gen-071.patch) |
| 72 | reject | – | `e2` | the multiplexer a merge costs is priced off the operand sources instead of guessed at from the kind of operation -- a type is named when two of its operations read the same signal at all but at most one of their ports, so a merge is admitted when the unit it removes outweighs the multiplexers it builds | [patch](gen-072.patch) |
| 73 | reject | 0.498 | `m1` | a control step keeps an eighth of its clock back from chaining, so every operation in it carries into module binding the slack a sharing edge is priced in | [patch](gen-073.patch) |
| 74 | reject | 0.452 | `m2` | a bit of register growth is charged eight ladder rungs instead of one, so in the bipartite register assignment the flip-flops a value adds outrank a whole member worth of affinity instead of trading against it | [patch](gen-074.patch) |
| 75 | reject | 0.442 | `e2` | the saving a merge gives back is read at the unit result instead of at its operands -- a type is named only when its operations produce at least half the bits their input multiplexers would carry, so a unit that reduces two words to a flag is no longer credited the hardware of a full-width one | [patch](gen-075.patch) |
| 76 | reject | 0.533 | `s1` | the sharing verdict this component computes is bound to the resource count as well as to the screen -- a unit type whose own area exceeds the multiplexer that would share it is given a count equal to its number of operations, so module binding must reuse it instead of merely being allowed to | [patch](gen-076.patch) |
| 77 | reject | 0.476 | `m1` | a register is built without a write enable when every value in it crosses exactly one state boundary, and the bipartite allocator is charged the write-enable multiplexer a merge forces on the register | [patch](gen-077.patch) |
| 78 | reject | 0.485 | `m2` | the width budget this pass names an operation type on falls from a half to a quarter, so a type whose instances the collapse has to more than halve to pay is named too, and every type the budget still refuses now reports its width census | [patch](gen-078.patch) |
| 79 | reject | 0.433 | `e2` | the area of an N-source input multiplexer is read off the levels of its selection tree instead of the cell count of a two-to-one tree, and the reference opening point of one multiplexer comes in with it, so the price module binding adds up for a covering grows with the depth of the multiplexing rather than with every extra source | [patch](gen-079.patch) |
| 80 | reject | 0.503 | `s1` | a control step is given an allowance it spends on the chains that pass its end, bounded at 0.15 of the step in total, so a boundary is opened only when the step has really run out of room | [patch](gen-080.patch) |
| 81 | reject | 0.476 | `e2` | an operation type is named with the demand of its busiest basic block, the instances it can really want at once, instead of with its total number of operations | [patch](gen-081.patch) |
| 82 | reject | 0.489 | `e1` | the sharing screen opens at the multiplexers a merge of the unit type would really build -- one per input port that carries a value, counted off the operations own operand lists -- against the two the stock denominator assumed | [patch](gen-082.patch) |
| 83 | reject | 0.489 | `e2` | only the unit types a merge could pay for are given a balanced share of a control step, so the cap stops flattening the multiplexer-sized gates module binding refuses to merge anyway | [patch](gen-083.patch) |
| 84 | accept | 0.432 | `m1` | a value joining a register is charged the multiplexer input it adds, unless a member of that register is already written by the same unit instance, so register binding packs values behind one driver instead of counting members | [patch](gen-084.patch) |
| 85 | reject | 0.491 | `m2` | every library operation is credited 0.875 of its characterized execution time, so the control step the scheduler measures a chain against is 14.3 percent wider without the clock the backend is constrained with moving | [patch](gen-085.patch) |
| 86 | reject | 0.433 | `e2` | the per-step balanced share is corrected to read an operation's type the way the priority queues read it, and is applied only to the types module binding's own screen admits for merging, so the multiplexer-sized floor keeps its whole concurrency and only a type a merge pays for is serialized | [patch](gen-086.patch) |
| 87 | reject | 0.442 | `s1` | the affinity penalty a value pays to join a register is read as the worst pairing in that register instead of the sum over its members, so the term that grows with how many values a register holds stops outranking the flip-flops the register grows by | [patch](gen-087.patch) |
| 88 | reject | 0.567 | `e2` | an operation type is named with a resource count when its operations are spread over two basic blocks, read two values each, carry one common width of at least a word and read no literal, so only a collapse the scheduler cannot forbid and the netlist cannot waste is paid for | [patch](gen-088.patch) |
| 89 | reject | 0.570 | `e2` | a control step may open only its balanced share of fresh chains, and an operation that extends a chain already inside the step is never charged, because the value it consumes does not cross the closing edge | [patch](gen-089.patch) |
| 90 | reject | 0.445 | `m1` | a value joining a register is also charged the multiplexer input it adds at every port it is delivered to, so register binding packs values that feed the same operand of the same unit instance | [patch](gen-090.patch) |
| 91 | reject | 0.463 | `m2` | the share of a mixed-width type the merge may waste goes from one half to one fifth, so a class whose mean width is a quarter of its widest is named and its instances become shareable | [patch](gen-091.patch) |
| 92 | reject | 0.421 | `e2` | the multiplexer delay a candidate merge is charged is read off the tree the merge can realise, levels(k) over k minus 1 of a level with k bounded by the state count and by the operations of the type, so a pair is asked for the slack of the level it adds rather than for a whole multiplexer | [patch](gen-092.patch) |
| 93 | reject | 0.421 | `s1` | the price of a new multiplexer input in front of a register rises with the number of sources that register already has, so register binding spreads sources over registers instead of deepening one selection tree | [patch](gen-093.patch) |
| 94 | reject | 0.604 | `e2` | the constant a name unfolds becomes a price on the type's members instead of a veto on the type -- a type is named when at most half its operations fold a literal, so the adders and the ors, which one literal had been refusing, are let into the sharing only a name enables | [patch](gen-094.patch) |
| 95 | reject | 0.677 | `e2` | a unit type whose own area exceeds the multiplexer it would be shared through is given a finite instance budget, its largest per-basic-block demand, so its instances are reused across blocks instead of replicated, while the multiplexer-sized floor keeps its unbounded count | [patch](gen-095.patch) |
| 96 | reject | 0.455 | `e2` | an operation is held back one control step when the value it would open across the step closing edge is not paid for by anything that edge stops holding -- every consumer of it is already waiting on a second input, and every input it reads is wanted by someone unscheduled | [patch](gen-096.patch) |
| 97 | accept | 0.418 | `m1` | the width price a name is judged on counts the multiplexers the merge buys as well as the datapath it wastes -- a merged instance carries its input multiplexers at the type widest member, so a narrow member wastes its width difference once per input port on top of wasting it inside the unit, and the budget becomes a function of the type port count instead of a number set here | [patch](gen-097.patch) |
| 98 | reject | 0.427 | `m2` | the slack a pair of operations must show before module binding will share the unit that implements them is charged as a quarter of an input multiplexer delay instead of a whole one, so the gate that protects the clock is read against the slack the netlist actually has | [patch](gen-098.patch) |
| 99 | reject | 0.427 | `e2` | the selection of a shared memory port is priced once, by the multiplexer that is built for it, so a value chained out of a load stops paying a controller state decode on top of the port multiplexer the same selection is already charged as | [patch](gen-099.patch) |
| 100 | reject | 0.454 | `s1` | the price of one multiplexer input in front of a register is read off the library's MUX2_X1 and DFF_X1 cell areas instead of a hand-set quarter of a flip-flop per bit, so the two area terms of the register cost are one estimate in one unit | [patch](gen-100.patch) |
