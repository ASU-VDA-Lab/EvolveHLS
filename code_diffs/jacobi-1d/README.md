# Code diff trace of `jacobi-1d`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
  "clock_scale": 1.77,
  "constdiv_lowering_mode": "llvm_magic",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.85,
  "distram_threshold": 256,
  "enable_fsmx": false,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "none",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 400,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TTT_CLIQUE_COVERING2",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O1",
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
| 1 | accept | 0.739 | `i1` | give a called function one instance per direct call point of its busiest caller, capped at two, instead of a flat one | [patch](gen-001.patch) |
| 2 | reject | 0.496 | `i1` | price a shift by a constant amount as wiring in the allocated branch of the delay model too | [patch](gen-002.patch) |
| 3 | reject | 0.496 | `i1` | let a non-PHI consumer of a loop carried value be pinned later and the initiation interval retried, instead of abandoning that II at the first violation | [patch](gen-003.patch) |
| 4 | accept | 0.464 | `i1` | in chordal coloring let a value join the conflict free register holding the value it is most compatible with, instead of the first conflict free one | [patch](gen-004.patch) |
| 5 | reject | 0.464 | `m1` | ask a pair of operations for slack in proportion to what duplicating their functional unit costs, instead of one mux delay flat, before letting them share it | [patch](gen-005.patch) |
| 6 | reject | 0.464 | `m2` | let the modulo scheduler persist three times longer before it abandons an initiation interval, instead of giving up after one deferral of a loop-carried PHI | [patch](gen-006.patch) |
| 7 | reject | 0.549 | `e2` | cap a register at two producer groups in chordal coloring and prefer the least diverse conflict free register over the most affine one | [patch](gen-007.patch) |
| 8 | reject | 0.464 | `s1` | let the wildcard function constraint leave a callee unconstrained when it is at most a quarter of its largest direct caller, instead of pinning every callee to one instance | [patch](gen-008.patch) |
| 9 | reject | – | `m1` | in list scheduling delay the start of an operation that has slack and whose result nothing can consume yet, to shorten the live range of that result | [patch](gen-009.patch) |
| 10 | reject | 0.549 | `m2` | in chordal coloring prefer the most diverse conflict free register over the least diverse one, and drop the producer group cap it made inert | [patch](gen-010.patch) |
| 11 | reject | 0.549 | `e2` | let the wildcard function constraint admit one instance per direct call point of a callee busiest caller, capped at two, and collapse the cap to one when the callee has more than one direct caller | [patch](gen-011.patch) |
| 12 | reject | 0.549 | `s1` | in module allocation cap an area dominant functional unit at the largest number of its operations inside one basic block, so binding cannot keep one instance per operation | [patch](gen-012.patch) |
| 13 | reject | 0.553 | `m1` | give each register in chordal coloring the width of its widest value and, inside a producer group class, bind a value to the conflict free register it widens least | [patch](gen-013.patch) |
| 14 | reject | 0.549 | `m2` | raise the call point replication cap in the wildcard function constraint from two to eight, so the grant is the busiest caller direct call point count | [patch](gen-014.patch) |
| 15 | reject | 0.549 | `e2` | charge the module binder sharing gate the mux the unit whole candidate operation set would install, instead of a flat two to one mux of its precision | [patch](gen-015.patch) |
| 16 | reject | 0.554 | `s1` | charge the chained part of a control step its own tighter budget in list scheduling, so a chain of dependent operations is cut at 0.7 of the step while an operation that starts at the step boundary keeps the full budget | [patch](gen-016.patch) |
| 17 | reject | 0.549 | `m1` | install the wildcard function constraint only where replication cannot be used, deciding that from whether two direct call points of the callee share a basic block | [patch](gen-017.patch) |
| 18 | reject | 0.544 | `m2` | calibrate time_multiplier, the weight every credited delay in module allocation is scaled by, from a flat 1.0 down to 0.75 | [patch](gen-018.patch) |
| 19 | reject | – | `e2` | in list scheduling push a slack combinational operation back one control step when it feeds exactly one data consumer that is still waiting on another predecessor, so its result spends fewer steps in a register | [patch](gen-019.patch) |
| 20 | accept | 0.462 | `s1` | in chordal coloring break the affinity ties by the bits the register would gain, so a value joins the equally affine conflict free register that is already wide enough to hold it | [patch](gen-020.patch) |
| 21 | reject | 0.473 | `e1` | price the module sharing payoff in the bits the input mux really carries, so a unit of odd width is not charged a power-of-two padded mux against its own real area | [patch](gen-021.patch) |
| 22 | reject | 0.455 | `m1` | let a memory access chain after a load already ending in the control step when the two go through different one cycle direct access memory units, instead of refusing every such pair | [patch](gen-022.patch) |
| 23 | reject | 0.472 | `m2` | among the equally affine registers that already cover the value, chordal coloring takes the narrowest one instead of the lowest indexed one | [patch](gen-023.patch) |
| 24 | reject | 0.455 | `e2` | decide which callee is too small to share from the callee itself, its body against its proxied interface, instead of from the hardcoded list of five simple function names | [patch](gen-024.patch) |
| 25 | reject | 0.404 | `s1` | make the memory controller chaining refusal a port budget, so a bus access is denied a control step only once the accesses already ending in it would need more channels than the controller has | [patch](gen-025.patch) |
| 26 | reject | 0.372 | `e2` | seed the maximum cardinality search order by compatibility weight, so each affine cluster of values is coloured just before its members and the affinity choice finds their register still open | [patch](gen-026.patch) |
| 27 | reject | 0.372 | `m1` | leave a callee that one caller owns and calls more than once unconstrained, instead of granting it the blanket single instance | [patch](gen-027.patch) |
| 28 | reject | 0.372 | `m2` | calibrate the multiplexer delay module binding charges as the price of sharing a functional unit, from a flat 1.0 of a standalone multiplexer cell down to 0.5 | [patch](gen-028.patch) |
| 29 | reject | 0.372 | `e2` | let two values of the same kind share a register on the width the register is actually built at, ceil_pow2 of the size, instead of only on an exactly equal size | [patch](gen-029.patch) |
| 30 | reject | 0.372 | `s1` | refuse the blanket single instance of the wildcard function constraint for every callee the allocator is free to size, and keep the cap only where the instance is not a free choice | [patch](gen-030.patch) |
| 31 | reject | 0.372 | `m1` | charge a wiring only functional unit, the data converters and the assignments, no execution time in the allocated branch of the delay model, as the unallocated branch of the same model already charges the same statements | [patch](gen-031.patch) |
| 32 | reject | 0.372 | `m2` | weight the connection time margin charged against a control step in list scheduling down to a half, instead of charging it at its full modelled value | [patch](gen-032.patch) |
| 33 | reject | 0.372 | `e2` | make the refusal of the blanket single instance a budget of one, granted to the callee its single owner calls from the most direct call points | [patch](gen-033.patch) |
| 34 | reject | 0.372 | `s1` | refuse chaining after a store only for the successors that meet the write, another memory access, an unbounded operation or one whose unit registers its primary inputs, instead of refusing every successor | [patch](gen-034.patch) |
| 35 | reject | 0.372 | `e1` | settle the list scheduler equal mobility ties on the register bits an operation releases instead of on its name, so the operation that frees more live bits than it occupies takes the control step first | [patch](gen-035.patch) |
| 36 | reject | 0.372 | `m1` | when the module binding filter rejects a candidate clique for the mux tree its sharing would need, drop the member that frees the most of that tree instead of the member with the least timing slack | [patch](gen-036.patch) |
| 37 | reject | 0.474 | `m2` | calibrate output_carry_connection_ratio, the share of a setup-hold time charged as connection time when a carry-chain producer feeds an operation ending in the same control step, from a flat 0.6 up to 3.0 | [patch](gen-037.patch) |
| 38 | reject | 0.372 | `e2` | rank the list scheduler equal mobility ties first by the width of the register an operation hands on, so an operation that ends the live range of a value exactly as wide as the value it defines takes the control step before one that only frees more bits | [patch](gen-038.patch) |
| 39 | reject | 0.349 | `s1` | price the chordal coloring register choice once in bits, crediting the compatibility weight a share of this value own width and charging the bits the register would gain | [patch](gen-039.patch) |
| 40 | reject | 0.349 | `m1` | share a callee inside its only caller through the proxy wrapper when that caller invokes it from more than one direct call point, instead of refusing to share it there | [patch](gen-040.patch) |
| 41 | reject | 0.349 | `m2` | raise the list scheduler per step boundary reservation by a quarter, so a chain of operations is given less of the control step and the boundary it writes into more | [patch](gen-041.patch) |
| 42 | reject | 0.349 | `e2` | let two signed integer values of unequal width share a register inside one power-of-two window when their compatibility weight is above the trivial 1, the same window two unsigned values already get | [patch](gen-042.patch) |
| 43 | reject | 0.349 | `s1` | hold one copy of a callee that a single caller owns, by capping it at one instance and counting it as the one copy it then is, instead of assuming one copy per direct call point | [patch](gen-043.patch) |
| 44 | reject | 0.349 | `m1` | give every unconstrained, single cycle, fold-profitable library unit a replication budget of half its operations, so module allocation forces the folds module binding refuses | [patch](gen-044.patch) |
| 45 | reject | 0.351 | `m2` | require the exact same size for two values to share a register, instead of only the same power of two bucket | [patch](gen-045.patch) |
| 46 | reject | 0.349 | `e2` | share a callee inside its only caller when that caller reaches it from several call points, instead of skipping it because nothing is shared between two callers | [patch](gen-046.patch) |
| 47 | reject | 0.352 | `s1` | drop the constant operand from the candidate key of a plain library cell, so the operations of one cell at one precision pool into one functional unit id and module binding is offered the fold | [patch](gen-047.patch) |
| 48 | reject | 0.513 | `e1` | give a combinational chain its own deadline inside the control step, so the budget a chain may fill is no longer the same number that prices a memory access in cycles | [patch](gen-048.patch) |
| 49 | reject | 0.491 | `m1` | give each datapath operation name a finite, non-binding instance budget equal to its own operation count, so module allocation pools every specialization of that operation onto one functional unit id | [patch](gen-049.patch) |
| 50 | reject | 0.425 | `m2` | charge the chained-edge connection offset the ASIC device data leaves at zero, at half the setup-hold time, so a step that chains many delay-bearing operations pays for the wires between them | [patch](gen-050.patch) |
| 51 | reject | 0.349 | `e2` | credit the list scheduler liveness tie break a second time for the bits an operation frees at exactly a width it needs again, so a width preserving operation takes the control step before a width changing one | [patch](gen-051.patch) |
| 52 | accept | 0.344 | `s1` | give two values that one functional unit instance reads on the same input port a compatibility edge, so register binding can collapse that input mux to a direct wire | [patch](gen-052.patch) |
| 53 | reject | 0.356 | `m1` | admit, of every unconstrained operation, only the smallest candidate functional units that still run in the fewest cycles, so a faster unit is taken only where nothing smaller runs in as many cycles | [patch](gen-053.patch) |
| 54 | reject | 0.377 | `m2` | price the list scheduler per step boundary reservation as a fixed share of the control step, 0.15 of it, instead of as a small multiple of the technology setup and hold time | [patch](gen-054.patch) |
| 55 | reject | 0.347 | `e2` | grade the shared consumer port compatibility edge by how many input ports of one bound functional unit instance read both values, instead of scoring one shared port as a single weight | [patch](gen-055.patch) |
| 56 | reject | 0.356 | `s1` | refuse the blanket single instance of the wildcard function constraint for a callee whose body, and the bodies it reaches, hold no arithmetic array to replicate | [patch](gen-056.patch) |
| 57 | reject | 0.373 | `e2` | let a memory access that frees register bits enter a control step a load it depends on already ends in, when the memory controller has a channel to spare, instead of refusing every such chain outright | [patch](gen-057.patch) |
| 58 | reject | 0.396 | `m1` | drop the power of two bucket from the register compatibility rule for the untyped multi-bit values, so any two of them with disjoint lifetimes may share a register and the bit price decides which do | [patch](gen-058.patch) |
| 59 | reject | 0.352 | `m2` | grant two instances rather than one for a callee the wildcard function constraint names with no count, so the blanket bound is the demand the schedule shows instead of a single unit | [patch](gen-059.patch) |
| 60 | reject | 0.355 | `e2` | key the plain library cell candidate by the value of its constant operand instead of by the constant IR node, so two operations whose constants are the same number pool into one functional unit id and the rest keep their own | [patch](gen-060.patch) |
| 61 | reject | 0.346 | `s1` | order the sources of every mux tree by the delay with which each arrives in its own cycle, so the latest arriving source sits one level from the root and the sources ready at the clock edge absorb the depth | [patch](gen-061.patch) |
| 62 | reject | 0.347 | `e2` | read the blanket function constraint count off the widest caller edge instead of fixing it at one instance for every callee the wildcard names | [patch](gen-062.patch) |
| 63 | reject | 0.454 | `e1` | charge the module sharing payoff one input mux per data operand port of the unit, instead of one mux for the whole unit | [patch](gen-063.patch) |
| 64 | reject | 8.23 | `m1` | hold a ready operation back one control step when it starts more register bits than it certainly ends, bounded by its own static mobility, instead of only ordering it later inside the step | [patch](gen-064.patch) |
| 65 | reject | 0.347 | `m2` | raise the blanket function constraint cap from two instances to four, so the count follows the widest caller edge instead of stopping one copy past one | [patch](gen-065.patch) |
| 66 | reject | 0.347 | `e2` | charge a fold of a functional unit one multiplexer per input port whose sources differ, and nothing for a port every operation of the unit reads one and the same value on, instead of one multiplexer per unit whatever its shape | [patch](gen-066.patch) |
| 67 | reject | 0.347 | `s1` | bound the register pressure hold by the forward tail each operation still needs instead of by a static mobility, so a hold is offered only while the block still fits the iteration latency its unpipelined schedule achieved | [patch](gen-067.patch) |
| 68 | reject | 0.363 | `m1` | refuse a small unit its sharing edge only when the input muxes this particular pair really adds cost at least as much as the unit instance the pair stops duplicating | [patch](gen-068.patch) |
| 69 | reject | 0.377 | `m2` | charge one operand port a quarter of a padded 2-to-1 mux instead of a whole one, so the stock single-mux price becomes the price of sharing a four-operand unit | [patch](gen-069.patch) |
| 70 | reject | 0.520 | `e2` | reserve one input mux of scheduling time on a chained data edge whose producer keeps its register anyway, so the scheduler only pulls an operation forward when chaining is what retires the register | [patch](gen-070.patch) |
| 71 | reject | 0.454 | `s1` | float the single latest arriving source out of the deep end of each mux tree, leaving every other leaf at the index the stock queue gives it | [patch](gen-071.patch) |
| 72 | reject | 0.513 | `m1` | give every library operation name an instance budget of one shared unit per basic block that holds it, once the call subgraph has collapsed to a single vertex and the dominator sharing decision has nothing left to decide | [patch](gen-072.patch) |
| 73 | reject | – | `m2` | let a combinational chain spend a quarter of a step past the control step boundary instead of being rounded up to the next whole step, by tuning the chain deadline above the step quantum | [patch](gen-073.patch) |
| 74 | reject | 0.513 | `e2` | stop the module binding compatibility bar from cancelling the shared consumer credit it had just paid, so the consumer side can decide whether a small library unit is folded | [patch](gen-074.patch) |
| 75 | reject | 0.513 | `s1` | give an operation name an instance ceiling equal to the largest number of its operations that any single loop body holds, so sibling loops fold onto one set of units without any loop losing an instance it needs | [patch](gen-075.patch) |
| 76 | reject | 0.367 | `m1` | price each operand port of a shared unit at its own width and a constant-characterized operand at nothing, instead of charging every port the unit widest padded precision | [patch](gen-076.patch) |
| 77 | reject | 0.373 | `m2` | require the unit a sharing pair saves to cover the muxes that pair really adds twice over, instead of merely exceeding them | [patch](gen-077.patch) |
| 78 | reject | 0.363 | `e2` | price the blanket wildcard function constraint for the callee it names, one instance only while the callee body is worth more than the ports funnelling its call points through one instance has to multiplex | [patch](gen-078.patch) |
| 79 | reject | 0.377 | `s1` | charge the carry-out connection delay only to a producer that really has a carry leaving its result, not to the equality and inequality tests whose output is a balanced reduction tree | [patch](gen-079.patch) |
| 80 | reject | 0.406 | `m1` | charge every chained level of logic past the fourth inside one control step an extra step boundary reservation, so that only the deepest chains are broken | [patch](gen-080.patch) |
| 81 | reject | 0.383 | `m2` | raise the user count below which a callee keeps a private copy from one to two, so a callee reached from no more than two functions is duplicated in each of them instead of proxying into one shared module | [patch](gen-081.patch) |
| 82 | reject | 0.375 | `e2` | charge the share of a unit the full stock single mux price but spread it over the operand ports that really mux, exempting every port that every operation of the unit drives with the same value | [patch](gen-082.patch) |
| 83 | reject | 0.479 | `s1` | charge a chained edge one third of the estimated connection time, so that more levels of one chain are admitted into one control step | [patch](gen-083.patch) |
| 84 | reject | 0.372 | `e1` | settle the chordal colouring choice among the conflict free registers with one ledger in mux inputs, counting the consumer ports the candidate register already feeds and the writer instance that already drives it | [patch](gen-084.patch) |
| 85 | reject | 0.372 | `m1` | gate the blanket connection offset on one ledger of the mux inputs the consumer input port really has, so a port that carries a single source is charged no scheduling margin | [patch](gen-085.patch) |
| 86 | reject | 0.372 | `m2` | raise the relocation budget of the loop pipelining legalizer by half a setup and hold time, so that an operation dearer than a register boundary is also placed against its earliest consumer | [patch](gen-086.patch) |
| 87 | reject | 0.372 | `e2` | pay the chordal ledger a bonus for the consumer port this merge leaves with a single source, above the ports it merely narrows, so the mux tree input_logic removes is priced apart from the mux input it saves | [patch](gen-087.patch) |
| 88 | reject | 0.372 | `s1` | read the blanket function constraint cap off the call points of one basic block instead of fixing it at one instance for every callee the wildcard names | [patch](gen-088.patch) |
| 89 | reject | 0.383 | `m1` | hold an operation back a control step when no consumer of its result can start in that step and no operand of it pays for the wait, so the list scheduler stops producing every value at its earliest possible step | [patch](gen-089.patch) |
| 90 | reject | 0.372 | `m2` | price the writer side of the register colouring ledger at two mux inputs against one for a consumer port, so a shared writer outranks a single shared consumer port instead of tying with it | [patch](gen-090.patch) |
| 91 | reject | 0.372 | `e2` | count a block call points toward the blanket function constraint cap only where two of them can really run at once, the whole count inside a loop and the chain heads outside every loop | [patch](gen-091.patch) |
| 92 | reject | 0.409 | `s1` | size a multiplier by its widest operand, the constant one included, so a wide constant times a narrow variable stops being labelled with the narrow operand bucket | [patch](gen-092.patch) |
| 93 | reject | 0.347 | `m1` | charge a register the input mux source a value would add, and nothing when that mux already carries the value's writer, on top of the bit price of the chordal coloring choice | [patch](gen-093.patch) |
| 94 | reject | 0.347 | `m2` | lower the blanket function constraint cap from four instances to three, so a call point past the third shares the instance the third copy serves instead of taking a copy of its own | [patch](gen-094.patch) |
| 95 | reject | 0.347 | `e2` | price a functional unit at one multiplexer per operand port that really needs one, instead of one multiplexer whatever the unit shape, so sharing a cheap unit is refused where it adds muxes and kept where a port is a shared wire | [patch](gen-095.patch) |
| 96 | reject | 0.447 | `s1` | hold a slice of every control step budget back in the list scheduler and keep the largest slice each basic block absorbs without gaining a control step, so the same operations spread over the same depth with the longest step shorter | [patch](gen-096.patch) |
| 97 | reject | 0.373 | `e2` | in a call graph thread the dominator analysis abandons because inlining left it one function, cap each pure data operation at the number of such operations in that function busiest basic block, so the blocks that are not the busiest reuse those instances | [patch](gen-097.patch) |
| 98 | reject | 0.360 | `m1` | price a 2-to-1 multiplexer at one mux cell plus one buffer level per eightfold of select fanout, instead of at the characterized delay of a whole fu_prec wide mux module | [patch](gen-098.patch) |
| 99 | reject | 0.513 | `m2` | double the price the list scheduler charges for chaining one operation into the control step a predecessor already ends in, so a long chain is broken across one more step instead of being admitted whole | [patch](gen-099.patch) |
| 100 | reject | 0.346 | `e2` | count the consumer ports a register already feeds over the whole color rather than over one pair of values, and credit each collapsed mux source on top of the producer affinity instead of competing with it | [patch](gen-100.patch) |
