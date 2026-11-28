# Code diff trace of `floyd-warshall`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:4",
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
  "hls_div": "NR",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 1000,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_WEIGHTED_CLIQUE_COVERING",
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
| 1 | reject | 0.846 | `i1` | constrain a wildcard-matched callee only when it has two or more call points | [patch](gen-001.patch) |
| 2 | reject | 0.769 | `i1` | charge one 2-to-1 multiplexer of the carried width for every chained connection in the datapath | [patch](gen-002.patch) |
| 3 | accept | 0.524 | `i1` | charge a sub-additive delay for a chain of operations that share one control step | [patch](gen-003.patch) |
| 4 | reject | 0.525 | `i1` | rate a register by the weakest pairing it holds instead of the sum over its members | [patch](gen-004.patch) |
| 5 | reject | 0.524 | `m1` | bound the instance count of every area dominant functional unit by the operations it serves, so its replication is decided on area and not on scheduled slack | [patch](gen-005.patch) |
| 6 | reject | 0.524 | `m2` | raise the chained path delay law reference period from one scheduling clock period to two | [patch](gen-006.patch) |
| 7 | reject | 0.525 | `e2` | charge the one write-port multiplexer input a register binding forces, instead of charging once per value already in the register | [patch](gen-007.patch) |
| 8 | reject | 0.523 | `s1` | declare an operation class inside a flattened function shareable, by giving it a finite instance count that no schedule can reach | [patch](gen-008.patch) |
| 9 | reject | 1.03 | `m1` | let a write be chained behind a read that the memory controller issued in an earlier control step | [patch](gen-009.patch) |
| 10 | reject | 1.06 | `m2` | credit an empty register the weight of the weakest pairing that still forces a write multiplexer, so only same-instance values share one | [patch](gen-010.patch) |
| 11 | reject | 1.03 | `e2` | rate a called function's instance budget by its busiest single caller with a sub-additive allowance for the total, and leave it unconstrained when that budget already covers its whole demand | [patch](gen-011.patch) |
| 12 | reject | 1.05 | `s1` | refuse to share a functional unit only where the clock period cannot absorb the multiplexer sharing forces | [patch](gen-012.patch) |
| 13 | reject | 0.511 | `m1` | price a pair with the multiplexer area and delay it would really force before giving it a compatibility edge, instead of with input counts alone | [patch](gen-013.patch) |
| 14 | reject | 0.511 | `m2` | give a called function whose constraint carries no explicit count two instances instead of one | [patch](gen-014.patch) |
| 15 | reject | 0.511 | `e2` | rate a connection by its bottleneck correction instead of the sum over the corrections on it | [patch](gen-015.patch) |
| 16 | accept | 0.454 | `s1` | settle the refusal to chain a memory access after a load against the control step budget instead of refusing it outright | [patch](gen-016.patch) |
| 17 | reject | 0.535 | `e2` | cap a countless-constrained function at the instances each caller can occupy, the direct call points on its own call graph edge, instead of at one flat count | [patch](gen-017.patch) |
| 18 | reject | 0.528 | `e2` | cap a datapath unit at the instances one basic block needs when the unit costs more than the multiplexers sharing it forces | [patch](gen-018.patch) |
| 19 | reject | 0.528 | `e2` | refuse chaining a memory access only for the load it pairs with directly, not for one anywhere behind it in the control step | [patch](gen-019.patch) |
| 20 | reject | 1.06 | `e1` | price a sharing clique by the device multiplexer characterization and by its widest port, not one functional unit per output coincidence | [patch](gen-020.patch) |
| 21 | reject | 0.521 | `e2` | rate a unit for sharing against one multiplexer per data input it actually has, instead of against a single nominal one | [patch](gen-021.patch) |
| 22 | reject | 0.521 | `e2` | floor the chained path charge at the chain dominant member so the sub-additive law can discount a chain but never shrink it | [patch](gen-022.patch) |
| 23 | reject | 0.527 | `m1` | give a register no write enable when it is loaded in every state its content must survive | [patch](gen-023.patch) |
| 24 | reject | 0.521 | `m2` | let a callee the constraints pass caps at exactly one instance stay eligible for dominator allocation, instead of excluding every explicitly constrained callee | [patch](gen-024.patch) |
| 25 | reject | 0.448 | `e2` | refuse chaining a memory access only after a load that feeds it directly over a scalar data-flow edge, not after one that merely has to happen first | [patch](gen-025.patch) |
| 26 | reject | 0.521 | `s1` | refuse a module binding compatibility edge when the input multiplexers the sharing forces cost at least as much as the one unit instance it saves, whatever the slack | [patch](gen-026.patch) |
| 27 | reject | 0.527 | `m1` | budget a wildcard-constrained function against its own concurrent call points and an operation cap for duplication, instead of pinning every function the wildcard matches to one instance | [patch](gen-027.patch) |
| 28 | reject | 0.527 | `m2` | charge every operation half of its characterized execution time and stage period, so a chain the library can really hold in one clock period may occupy one control step | [patch](gen-028.patch) |
| 29 | reject | 0.512 | `e2` | rate a register by the write port multiplexer input a candidate would leave behind, free when the candidate own producer already feeds it | [patch](gen-029.patch) |
| 30 | reject | 0.527 | `s1` | rate a function sharing decision by the port multiplexer inputs one shared instance would leave behind against the callee body a proxy saves duplicating | [patch](gen-030.patch) |
| 31 | reject | 0.510 | `e1` | rate a connection by the one interconnection and the one output stage that bind it, instead of by the sum of every correction the model names for it | [patch](gen-031.patch) |
| 32 | reject | 0.691 | `e2` | charge the per-connection datapath multiplexer of every chained edge in full and let the sub-additive law discount only the foldable logic | [patch](gen-032.patch) |
| 33 | reject | 0.512 | `m1` | exempt a callee with a single call site from the blanket wildcard function constraint | [patch](gen-033.patch) |
| 34 | reject | 0.512 | `m2` | weigh a functional unit at twice its area in multiplexers, so the module binding stops vetoing the small units of the datapath as too small to share | [patch](gen-034.patch) |
| 35 | reject | 0.512 | `e2` | settle the ready operations one functional unit mobility cannot separate by the worst value each would retire inside the control step | [patch](gen-035.patch) |
| 36 | reject | 0.520 | `s1` | price the write port multiplexer input a candidate would leave behind by the room the tightest path into that register has left inside its control step | [patch](gen-036.patch) |
| 37 | reject | 0.527 | `m1` | take a datapath unit that can pay for the multiplexers sharing it costs out of the module binding slack regime, by giving it a finite but unreachable instance budget | [patch](gen-037.patch) |
| 38 | reject | 0.508 | `m2` | give a chain of operations 0.35 of the control step instead of the whole step, so the scheduler registers the rest of it | [patch](gen-038.patch) |
| 39 | reject | 0.525 | `e2` | count the write port multiplexer inputs of a register exactly, one per distinct driver plus the one a write enable adds, instead of rating a candidate by a rank over its pairings | [patch](gen-039.patch) |
| 40 | reject | 0.527 | `s1` | weigh the copies a shared function instance removes against the scope that would hold them, instead of sharing a callee on the user count alone | [patch](gen-040.patch) |
| 41 | reject | 0.521 | `e2` | rate a chain of operations by its dominant member charged in full plus the sub-additive law over the rest, instead of by the sum | [patch](gen-041.patch) |
| 42 | reject | 0.507 | `m1` | keep a write enable the register does not need wherever it stands idle in some state, and drop it only where it would be the constant one | [patch](gen-042.patch) |
| 43 | reject | 0.508 | `m2` | grant two instances, not one, for every callee a bare function constraint caps | [patch](gen-043.patch) |
| 44 | reject | 0.491 | `e2` | let a unit whose area covers the one multiplexer input its sharing really adds be shared, and price that input at a share of the clock budget instead of a library delay | [patch](gen-044.patch) |
| 45 | reject | 0.541 | `s1` | keep the compatibility edge of a small resource pair when both its operations hold the multiplexer delay twice over | [patch](gen-045.patch) |
| 46 | reject | 0.510 | `e1` | rate the use set of a callee by the one caller that binds it, instead of by the size of the set and whether the allocation scope is in it | [patch](gen-046.patch) |
| 47 | reject | 0.521 | `e2` | rate the correction time by its dominant wrapper proxy charged in full plus the sub-additive law over the rest, instead of by the sum over the proxies that happen to apply | [patch](gen-047.patch) |
| 48 | reject | 0.525 | `m1` | measure the chain step share from the end of the chain head instead of from the control step boundary | [patch](gen-048.patch) |
| 49 | reject | 0.491 | `m2` | ask for two proxied callers before sharing one instance of a called function, instead of one | [patch](gen-049.patch) |
| 50 | reject | 0.491 | `e2` | price the multiplexer a merge adds at the operand port width it really carries, instead of at the power of two the library has an entry for | [patch](gen-050.patch) |
| 51 | reject | 0.525 | `s1` | bound the charge a chain of operations carries inside one control step at half that step chain budget, so chain depth stops buying control steps | [patch](gen-051.patch) |
| 52 | reject | 0.527 | `e2` | rate a candidate register by its dominant member charged in full plus the sub-additive law over the rest, with a member charged the width mismatch it leaves on the register as well as its compatibility | [patch](gen-052.patch) |
| 53 | reject | 0.743 | `m1` | price a multiplexer at the marginal area per bit the library itself reports, instead of at the characterized area of the whole multiplexer module | [patch](gen-053.patch) |
| 54 | reject | 0.790 | `m2` | cut the share of a control step one chain may fill from 0.35 to 0.30 | [patch](gen-054.patch) |
| 55 | reject | 0.504 | `e2` | gate the module binding too-small-to-share veto on the multiplexer inputs the pair really adds, instead of on a constant worst case of two | [patch](gen-055.patch) |
| 56 | reject | 0.507 | `s1` | derive the instance count a wildcard function constraint implies from the call graph and the function bodies, instead of handing every called function one instance | [patch](gen-056.patch) |
| 57 | reject | 0.521 | `e2` | charge the sub-additive chain law on the recurrence that bounds a pipelinable loop initiation interval, instead of on its standalone sum | [patch](gen-057.patch) |
| 58 | reject | 0.525 | `m1` | rate a register sharing candidate by the flip-flops it wastes as well as by its producer, so a narrow value is not parked in a wide register | [patch](gen-058.patch) |
| 59 | reject | 0.525 | `m2` | budget two instances, not one, for a function constraint that names no count | [patch](gen-059.patch) |
| 60 | reject | 0.491 | `e2` | price a logic net fanout with the multiplexer tree law this component already uses for memory and call nets, over the exact number of loads the net drives | [patch](gen-060.patch) |
| 61 | reject | 0.525 | `s1` | give the narrow-unit arm of the module binding too-small-to-share veto an area bar instead of refusing every unit of 8 bits or fewer outright | [patch](gen-061.patch) |
| 62 | reject | 0.510 | `e1` | rate the instances of a callee by the caller that binds them, instead of by the caller times its static call points | [patch](gen-062.patch) |
| 63 | reject | 0.521 | `e2` | rate the phi multiplexers one value has to drive by the widest of them plus the sub-additive law over the rest, instead of by the widest alone | [patch](gen-063.patch) |
| 64 | reject | 1.10 | `e2` | keep the interconnect of a chained hop out of the sub-additive discount and charge it one multiplexer, priced at a tenth of the control step | [patch](gen-064.patch) |
| 65 | reject | 0.491 | `m1` | share a function across its own call points when one caller holds more than one of them, instead of skipping the sharing decision whenever it has a single caller | [patch](gen-065.patch) |
| 66 | reject | 0.547 | `m2` | measure a functional unit against half a multiplexer per operand port instead of a whole one in the module binding too-small-to-share floor | [patch](gen-066.patch) |
| 67 | reject | 0.601 | `e2` | charge the interconnection and controller correction on a chained edge in full, and let the sub-additive chain law discount only the delay inside the functional units | [patch](gen-067.patch) |
| 68 | reject | 0.491 | `s1` | rank a register merge by the flip-flops it adds, the bits by which the candidate value is wider than the register it joins | [patch](gen-068.patch) |
| 69 | reject | 0.527 | `e2` | stop keying a functional unit allocation identity on its constant operand, so the operations the library implements with one module at one precision share one sharing partition | [patch](gen-069.patch) |
| 70 | reject | 0.527 | `e2` | spend the chain step share only on an operation whose unit the module binding would admit for sharing, and leave the whole step to one it would veto | [patch](gen-070.patch) |
| 71 | reject | 0.491 | `m1` | charge a register merge the write enable it forces, in the multiplexers that enable really costs on this device | [patch](gen-071.patch) |
| 72 | reject | 0.491 | `m2` | share a callee reached from one function too, lowering the caller-count threshold for one shared instance in the dominator scope from two to one | [patch](gen-072.patch) |
| 73 | reject | 0.491 | `e2` | gate the do-not-chain-a-load-on-a-shared-memory-port veto on the multiplexer delay that port really adds, instead of refusing the chain outright | [patch](gen-073.patch) |
| 74 | reject | 0.508 | `s1` | order each multiplexer tree sources by the time their data arrives, so the latest arriving source traverses the fewest multiplexers | [patch](gen-074.patch) |
| 75 | reject | 0.521 | `e2` | bound the one operation class whose unit module allocation never specializes on a constant, so its 28 operations are decided on area instead of replicated one per operation | [patch](gen-075.patch) |
| 76 | reject | 0.521 | `e2` | charge the uncapped units of the datapath for the multiplexer that sharing a pair of their operations adds, where this component charges only the units a constraints file caps | [patch](gen-076.patch) |
| 77 | reject | 0.506 | `m1` | charge a clique multiplexer tree against the delay of the unit it shares instead of against the slack left inside the control step | [patch](gen-077.patch) |
| 78 | reject | 0.508 | `m2` | a function constraint that names no count grants two instances of the called function instead of one | [patch](gen-078.patch) |
| 79 | reject | 0.508 | `e2` | price the multiplexer a merge adds at the exact characterized cell delay instead of a constant share of the clock budget | [patch](gen-079.patch) |
| 80 | reject | 0.508 | `s1` | let a store through the memory controller be chained into the control step its loads data arrives in, priced at the controller delay instead of vetoed | [patch](gen-080.patch) |
| 81 | reject | 0.510 | `e1` | rate the entries of a function by the in-edges that place a call, instead of by the size of its call graph in-edge set | [patch](gen-081.patch) |
| 82 | reject | 0.527 | `e2` | refuse a chain after a store only where the successor really has to wait for it, a memory access or an operation whose primary inputs are registered, instead of refusing every successor | [patch](gen-082.patch) |
| 83 | accept | 0.441 | `e2` | charge an indirect memory access only what is left of its allotment from where it starts in the control step, and let a store chain behind the load whose data it writes | [patch](gen-083.patch) |
| 84 | reject | 0.491 | `e2` | charge the module binding compatibility weight the multiplexer inputs a pair adds net of the ones it takes away in front of the consumers it already shares | [patch](gen-084.patch) |
| 85 | reject | 0.506 | `m1` | credit a multi-cycle unit the delay the library characterizes it at in its last cycle, instead of one whole clock period | [patch](gen-085.patch) |
| 86 | reject | 0.641 | `m2` | flatten the chained path delay law, raising its reference period from two scheduling clock periods to four | [patch](gen-086.patch) |
| 87 | reject | 0.508 | `e2` | set the share of a shared unit delay a clique multiplexer tree may take to the share of that unit area the merge actually returns, instead of a constant half | [patch](gen-087.patch) |
| 88 | reject | 0.506 | `s1` | constrain a called function to a single instance only when more than one call point can share it | [patch](gen-088.patch) |
| 89 | reject | 0.509 | `e2` | grade the chain step share by what the cut would leave behind, the tight share where the value is wanted by another consumer too and the whole step where this operation is its only consumer | [patch](gen-089.patch) |
| 90 | reject | 0.520 | `e2` | give a memory access a channel of its own while the unit still has one free, instead of multiplexing two accesses onto one channel | [patch](gen-090.patch) |
| 91 | reject | 0.521 | `e2` | decide an operation class instance count on the area a share returns against the multiplexing it adds, instead of leaving every class unbounded | [patch](gen-091.patch) |
| 92 | reject | 0.521 | `e2` | credit a net between two modules one setup time from the library where the device declares no connection offset, instead of the bare zero every ASIC target falls back to | [patch](gen-092.patch) |
| 93 | reject | 0.512 | `m1` | grade the share of a shared unit delay a clique multiplexer tree may take by how deep into its control step the clique starts, so only cliques on the long paths are held to the area they return | [patch](gen-093.patch) |
| 94 | reject | 0.508 | `m2` | leave a count-less function constraint pattern unconstrained instead of capping every matched callee at one instance | [patch](gen-094.patch) |
| 95 | reject | 0.508 | `e2` | price a multiplexer by the share of the longest characterized unit path in the design that the unit it fronts would occupy with the multiplexer on it, instead of a constant share of the control step | [patch](gen-095.patch) |
| 96 | reject | 0.508 | `s1` | re-anchor a memory controller access allotment to the clock grid so a chained access is not charged its prefix twice, and let a store chain behind the load whose data it writes | [patch](gen-096.patch) |
| 97 | reject | 0.527 | `e2` | share a callee behind the wrapped proxy when its one and only user would instantiate two or more copies of it, instead of skipping sharing on the user count alone | [patch](gen-097.patch) |
| 98 | reject | 0.510 | `e1` | rate the refusal a store puts on the step behind it by what the operation behind it needs of that step, instead of by the first operation being a store | [patch](gen-098.patch) |
| 99 | reject | 0.491 | `e2` | apply the chain step share only to a chain that would become the control step longest path, and measure every other chain against the whole step | [patch](gen-099.patch) |
| 100 | reject | 0.491 | `e2` | count the multiplexers a pair of differing operand arity really adds, instead of giving it no marginal count and the flat weight both sharing vetoes fire on | [patch](gen-100.patch) |
