# Code diff trace of `nussinov`

[final.patch](final.patch) is the final evolved code against stock Bambu (see [../README.md](../README.md)). Its tuned
hyperparameters:

```json
{
  "bram_high_latency": "off",
  "channels": "MEM_ACC_NN:2",
  "clock_scale": 1.45,
  "constdiv_lowering_mode": "auto",
  "constmul_enable": true,
  "constmul_kcm_enable": true,
  "constmultdiv_score": "weighted",
  "cprf": 0.9,
  "distram_threshold": 256,
  "enable_fsmx": true,
  "fsm_encoding": "auto",
  "function_proxy": false,
  "hls_div": "NR",
  "hls_fpdiv": "SRT4",
  "inline_max_cost": 250,
  "memory_policy": "ALL_BRAM",
  "module_binding": "TS_WEIGHTED_CLIQUE_COVERING",
  "mux_margins": 0.0,
  "no_async_memories": false,
  "no_chain_memories": false,
  "no_chaining": false,
  "opt_level": "O2",
  "register_allocation": "CHORDAL_COLORING",
  "registered_inputs": "no",
  "rom_duplication": false,
  "scheduler": "sdc",
  "shared_input_registers": false,
  "timing_model": "EC"
}
```

Each generation file holds the commit message of the generation and its code change against its parent commit.
[../README.md](../README.md) explains the proposal operators and the terms of the commit messages.

| Generation | Decision | Inherited-trial cost | Operator | Summary | File |
| ---: | --- | ---: | --- | --- | --- |
| 1 | reject | 0.852 | `i1` | size the wildcard function constraint on call-graph evidence instead of a flat one instance per called function | [patch](gen-001.patch) |
| 2 | reject | 0.789 | `i1` | credit a shift by a constant amount its real zero delay once it is bound to a functional unit | [patch](gen-002.patch) |
| 3 | reject | 0.789 | `i1` | order a basic blocks operations for shared-unit serialization by decreasing dependence height instead of by raw vertex descriptor | [patch](gen-003.patch) |
| 4 | reject | 0.828 | `i1` | let chordal coloring pick the register whose values a storage value is most compatible with, instead of the lowest free colour | [patch](gen-004.patch) |
| 5 | reject | 0.907 | `m1` | charge the carry exit connection delay only on a target that owns a dedicated carry chain | [patch](gen-005.patch) |
| 6 | reject | 0.789 | `m2` | discount the accumulated cross-operation delay of a chained path when the SDC timing constraint counts the control steps between its ends | [patch](gen-006.patch) |
| 7 | reject | 0.789 | `e2` | refuse a module binding compatibility edge when sharing costs a mux and an endpoint sits on the critical dependence chain | [patch](gen-007.patch) |
| 8 | reject | 1.03 | `s1` | schedule a call graph leaf against a budget twice its caller s so its states merge and the hot loop s initiation interval falls | [patch](gen-008.patch) |
| 9 | reject | 0.789 | `m1` | measure the branch constraint along the dependence path that reaches the branch instead of the longest path to anywhere in the loop | [patch](gen-009.patch) |
| 10 | reject | 0.789 | `m2` | let the module binder spend 1.25 of the scheduling clock budget instead of 0.97 when it decides whether two operations may share a unit | [patch](gen-010.patch) |
| 11 | reject | 0.882 | `e2` | charge the uncut call boundary to the called functions scheduling budget instead of leaving it reserved by neither side | [patch](gen-011.patch) |
| 12 | reject | 0.789 | `s1` | refuse chaining a load from a shared-port memory only when the address path really does not fit a control step, instead of whenever its producer has any delay at all | [patch](gen-012.patch) |
| 13 | reject | 0.817 | `m1` | let a register whose values each move on exactly one state transition load on every clock edge instead of carrying a write enable | [patch](gen-013.patch) |
| 14 | reject | 0.797 | `m2` | raise the instance cap the wildcard function constraint puts on every called function from one to two | [patch](gen-014.patch) |
| 15 | reject | 0.907 | `e2` | charge the carry output connection delay in proportion to the width of the operands the producer adds or compares instead of one flat margin for every carry producer | [patch](gen-015.patch) |
| 16 | reject | 0.789 | `s1` | price the delay of a load address multiplexer on the chained path instead of refusing the chain outright | [patch](gen-016.patch) |
| 17 | accept | 0.788 | `m1` | give the root of the call graph a scheduling budget a third larger than the device period and leave its called functions at the period | [patch](gen-017.patch) |
| 18 | reject | 0.789 | `m2` | charge a shared unit a multiplexer on both of its operand ports when the module binder decides the unit is too small to be worth sharing | [patch](gen-018.patch) |
| 19 | reject | 0.789 | `e2` | let a control-dependence edge be decided by whether its target may move across the control dependence instead of by whether its source can be chained | [patch](gen-019.patch) |
| 20 | reject | 0.789 | `s1` | let two storage values of exactly the same width share a register whatever their C type, instead of keeping signed integers, reals and everything else in separate register pools | [patch](gen-020.patch) |
| 21 | reject | 0.789 | `e1` | let a store block chaining only for a successor that can observe the write, instead of for every successor it has | [patch](gen-021.patch) |
| 22 | reject | 0.789 | `m1` | let a statement leaving a loop buy a control step in the less often executed dominator it moves to | [patch](gen-022.patch) |
| 23 | reject | 0.789 | `m2` | let two signed integers of different widths share a register when both fit the same power of two, the tolerance the gate already applies to every other integer | [patch](gen-023.patch) |
| 24 | reject | – | `e2` | set the root function scheduling budget from its measured dependence chain against the shallowest chain among the functions it calls, instead of a fixed 4/3 | [patch](gen-024.patch) |
| 25 | reject | 0.789 | `s1` | cut a loop control steps against a budget that grows with its nesting depth, so the model pessimism is given back where the steps are paid | [patch](gen-025.patch) |
| 26 | reject | 0.830 | `m1` | shape each multiplexer tree as the Huffman tree of the instants its sources are ready at, instead of pairing them first in first out with the registers at the head | [patch](gen-026.patch) |
| 27 | reject | 0.799 | `m2` | grant a called function no instance bound at all where the wildcard function constraint names no count, instead of exactly one | [patch](gen-027.patch) |
| 28 | reject | 0.789 | `e2` | credit the root function only half of its small operations characterized delay, the ones that only matter as terms of a chained sum, and leave every larger operation at full credit | [patch](gen-028.patch) |
| 29 | reject | 0.804 | `s1` | let the chordal coloring register allocator pick, among the free colors, the register whose values are most affine to the one being bound, instead of the lowest numbered free color | [patch](gen-029.patch) |
| 30 | reject | 0.758 | `m1` | measure the root function scheduling relaxation from its share of the threads operations instead of fixing it at a third | [patch](gen-030.patch) |
| 31 | reject | 0.882 | `m2` | credit every operation a second register setup and hold time, so a control step that chains stops paying for the registers its chain does not have | [patch](gen-031.patch) |
| 32 | reject | 0.758 | `e2` | deepen the discount on a chained paths accumulated delay with the number of operations that path crosses, measured on the path that reaches the constrained operation | [patch](gen-032.patch) |
| 33 | reject | 0.758 | `s1` | relax the scheduling budget of every body of the thread except its single largest, instead of relaxing the root by its place in the call graph | [patch](gen-033.patch) |
| 34 | reject | 0.886 | `e1` | charge an operation the share of its units characterized delay that its own operand width owns, instead of the width its bucket was rounded up to | [patch](gen-034.patch) |
| 35 | reject | 0.758 | `m1` | break ties in the list schedulers ready list by how deep an operation sits in its basic blocks dependence chain instead of by vertex name | [patch](gen-035.patch) |
| 36 | reject | 0.758 | `m2` | charge the module binders area rule half the modelled price of a multiplexer when it decides whether a clique may share one functional unit | [patch](gen-036.patch) |
| 37 | reject | 0.758 | `e2` | credit zero delay to every operation the netlist builds out of wires, not only to the shift by a constant amount | [patch](gen-037.patch) |
| 38 | accept | 0.756 | `s1` | credit a call to a fixed-latency function the delay its own scheduling measured instead of the whole clock budget | [patch](gen-038.patch) |
| 39 | reject | 0.807 | `e2` | order the leaves of every multiplexer tree by the arrival time the scheduling measured, instead of by whether the source is a register | [patch](gen-039.patch) |
| 40 | reject | 0.756 | `m1` | measure the instance cap of a called function from its call sites and its size against the largest called body instead of fixing it at one | [patch](gen-040.patch) |
| 41 | reject | 0.756 | `m2` | let a loop-carried PHI be pushed back four initiation intervals instead of one before the modulo scheduler abandons an II | [patch](gen-041.patch) |
| 42 | reject | 0.767 | `e2` | let chordal register coloring take, among the registers a storage value may share, the one holding the value it most wants to share with instead of the lowest numbered one | [patch](gen-042.patch) |
| 43 | reject | 0.798 | `s1` | round the root functions scheduling budget up to a whole number of device periods instead of leaving it at the measured fraction | [patch](gen-043.patch) |
| 44 | reject | 0.758 | `m1` | let the terminator of a basic block and the plain datapath operations ordered after a store share the control step of that store, instead of refusing the step to everything | [patch](gen-044.patch) |
| 45 | reject | 0.729 | `m2` | hold the module binders cheap resource gate at the threshold its own weight is measured against, so the credit a pair earns for the operands it already shares survives the gate | [patch](gen-045.patch) |
| 46 | reject | 0.729 | `e2` | charge a call what the callee own body can use, by giving a called function smaller than the largest called body a proportionally smaller scheduling budget | [patch](gen-046.patch) |
| 47 | reject | 0.729 | `s1` | let the terminator of a basic block share the control step of an unbounded operation ordered before it, instead of refusing the step to everything | [patch](gen-047.patch) |
| 48 | reject | 0.903 | `e1` | ask a dependence edge what it carries before asking whether its two ends may share a control step, so a chaining refusal cannot override the control-motion rule on a control-only edge | [patch](gen-048.patch) |
| 49 | reject | 0.982 | `e2` | give a called function whose body is larger than its caller body twice the device period to be scheduled against, so the body stops being cut into several control steps | [patch](gen-049.patch) |
| 50 | reject | 0.758 | `m1` | stop charging the carry correction on the edge leaving a comparison, whose one-bit result is where a carry chain ends and not where one leaves | [patch](gen-050.patch) |
| 51 | reject | 0.729 | `m2` | divide the modulo schedulers resource bound by the ports a unit really has, not by the number of units, so a memory controller with two channels is not charged the throughput of a single-ported one | [patch](gen-051.patch) |
| 52 | reject | 0.732 | `e2` | let the module binders cheap resource gate spend on multiplexers what the shared unit own area pays for, instead of one flat allowance for every pair | [patch](gen-052.patch) |
| 53 | reject | 0.746 | `s1` | give every bound operation back one gate level of this device, the module boundary the backend optimizes away when a control step chains several modules | [patch](gen-053.patch) |
| 54 | reject | 0.859 | `e2` | stop separating two operations the SDC refinements found at one control step when they sit in different basic blocks and so in different states | [patch](gen-054.patch) |
| 55 | reject | 0.923 | `e2` | size the inner multiplexers of a tree to the widest value that actually crosses them, instead of to the width of the port the whole tree drives | [patch](gen-055.patch) |
| 56 | reject | 0.825 | `m1` | measure the largest called body against the root instead of against itself, so the one body whose stage sets the realized period is scheduled against a budget too | [patch](gen-056.patch) |
| 57 | reject | 0.942 | `m2` | weight the delay a chained operation has already accumulated inside the open control step, once per hop, where the live list scheduler accumulates it | [patch](gen-057.patch) |
| 58 | reject | 0.755 | `e2` | drop the write enable from a register that is written on every transition into the one state that reads it, so a phi result whose live-out set is empty stops being refused | [patch](gen-058.patch) |
| 59 | reject | 0.906 | `s1` | stop the device period cutting the thread one real operator into stages, by giving the largest called body twice that period and flooring the root budget at the call it must then hold | [patch](gen-059.patch) |
| 60 | reject | 0.725 | `e2` | price a shared functional unit against the multiplexers its own input ports really build, instead of against a single one | [patch](gen-060.patch) |
| 61 | reject | 0.859 | `e2` | assign the two operands of a commutative operation to the input ports its shared functional unit already drives, instead of to the order the IR listed them in | [patch](gen-061.patch) |
| 62 | reject | 0.823 | `e1` | give a caller the control step it really needs, by relaxing its scheduling budget by exactly what the call it has to hold is charged | [patch](gen-062.patch) |
| 63 | reject | 0.725 | `m1` | let a store end the control step only in front of an operation that can observe its write | [patch](gen-063.patch) |
| 64 | reject | 0.725 | `m2` | re-tune the discount on the accumulated cross-operation delay of a chained path, from 0.85 to 0.55, in the scheduling budget this compiler now works under | [patch](gen-064.patch) |
| 65 | reject | 0.823 | `e2` | measure the root's scheduling relaxation as the ratio of its body to its largest called body, not as its share of their sum | [patch](gen-065.patch) |
| 66 | reject | 0.725 | `s1` | charge a sharing multiplexer once, on the edge entering the shared unit, instead of a second time on the edge leaving it | [patch](gen-066.patch) |
| 67 | reject | 0.859 | `e2` | stop a delay chain that leaves a basic block from holding back that basic block branch terminator | [patch](gen-067.patch) |
| 68 | reject | 0.760 | `m1` | let the chordal register colourer pick the register a value joins by its affinity to the values already there, instead of by the lowest free index | [patch](gen-068.patch) |
| 69 | reject | 0.725 | `m2` | charge a bounded call half the clock budget in the control step its final cycle falls in, instead of all of it | [patch](gen-069.patch) |
| 70 | reject | 0.725 | `e2` | ask for both flags before a call is priced as a memory bus master in the SDC refinement, instead of for either one | [patch](gen-070.patch) |
| 71 | reject | 0.725 | `s1` | spread the storage values over the open registers in the chordal colourer, instead of packing them into the lowest free one | [patch](gen-071.patch) |
| 72 | reject | 0.816 | `e2` | measure the root function scheduling relaxation from the share of its own body that is not a call site, instead of fixing it at a third | [patch](gen-072.patch) |
| 73 | reject | 0.704 | `m1` | let the credit on the accumulated cross-operation delay decay with the number of operations the chained path crosses, from the parent constant on a single edge down to a floor | [patch](gen-073.patch) |
| 74 | reject | 0.704 | `m2` | raise the module binder clock margin from 0.97 to 2.0, so it refuses no sharing merely because the schedule filled the control step it has to bind | [patch](gen-074.patch) |
| 75 | reject | 0.694 | `e2` | cut each called function scheduling budget below the device period by its own share of the thread, as the root is raised above it | [patch](gen-075.patch) |
| 76 | reject | 1.67 | `s1` | give a simple functional unit that carries no constraint of its own the number of instances its busiest single basic block can use, instead of an unbounded number | [patch](gen-076.patch) |
| 77 | reject | 0.744 | `e2` | refuse a module binding compatibility edge when the multiplexers the sharing builds cost at least as much silicon as the functional unit instance the sharing saves | [patch](gen-077.patch) |
| 78 | reject | 0.823 | `e2` | count only called functions synthesis still has to build, so a thread whose operators are all inlined takes the share formula limit instead of the fallback constant | [patch](gen-078.patch) |
| 79 | reject | 0.726 | `m1` | let a select be characterized against the arm that is a compile time constant, refusing the characterization only for the condition that chooses | [patch](gen-079.patch) |
| 80 | reject | 0.694 | `m2` | require the room left in a control step to be a multiple of what a moved operation needs, not merely more than it, before code motion is allowed to chain it in | [patch](gen-080.patch) |
| 81 | reject | 0.735 | `e2` | measure the root scheduling relaxation from the root own size when there is no called function to form a ratio with, instead of handing it a flat third | [patch](gen-081.patch) |
| 82 | reject | 0.694 | `s1` | admit the constant arm of a select only where the library prices that unit no slower than the full three input one | [patch](gen-082.patch) |
| 83 | reject | 0.744 | `e1` | give each loop the scheduling budget its own control steps are worth, cutting it by how far the loop sits below the innermost nesting depth | [patch](gen-083.patch) |
| 84 | reject | 0.744 | `e2` | let two equal-width storage values share a register even when one is a float, one a signed integer and one neither | [patch](gen-084.patch) |
| 85 | reject | 0.730 | `m1` | charge an operation the delay its own operand width earns, interpolated between the two library points that bracket it, instead of the delay of the width resize_1_8_pow2 rounds it up to | [patch](gen-085.patch) |
| 86 | reject | 0.714 | `m2` | credit the part of a path that is chained inside one control step by 0.65 in the list scheduler chaining gates, which are the gates that decide this design schedule | [patch](gen-086.patch) |
| 87 | reject | 0.726 | `e2` | apply the binder cheap unit refusals only to the functional unit types holding less than a twentieth of the operations the binder may share | [patch](gen-087.patch) |
| 88 | reject | 0.735 | `s1` | measure the root scheduling relaxation over every function the thread reaches, and cap the extra budget from the measured period slope instead of at a whole device period | [patch](gen-088.patch) |
| 89 | reject | 0.694 | `e2` | credit only the chained combinational part of the loop-carried recurrence when the recurrence bound on the initiation interval is computed, so whole clock cycles keep full credit | [patch](gen-089.patch) |
| 90 | reject | 0.719 | `e2` | let the chordal register allocator pick among the registers a value may go in by how much of the merge costs no multiplexer, instead of by color index | [patch](gen-090.patch) |
| 91 | reject | 0.694 | `m1` | give the root a unit budget for each operator it uses, set at the number of its operations in its busiest single basic block | [patch](gen-091.patch) |
| 92 | reject | 0.730 | `m2` | stop charging an uncharacterized device the FPGA carry-to-fabric delay on every chained arithmetic edge | [patch](gen-092.patch) |
| 93 | reject | 0.696 | `e2` | price the module binder cheap-resource refusal against the multiplexers the candidate pair really builds, not against one per input port of its unit type | [patch](gen-093.patch) |
| 94 | reject | 0.744 | `s1` | give the root the smallest relaxation its chains can use, three tenths of the device period instead of a third, now that inlining leaves no callee to measure the share against | [patch](gen-094.patch) |
| 95 | reject | 0.744 | `e2` | credit zero delay to every operation that only renames bits, in the execution time the list scheduler reads | [patch](gen-095.patch) |
| 96 | reject | 0.694 | `e2` | give a shareable functional unit type a budget of one start per control step, spent out of the operations own ALAP minus ASAP mobility | [patch](gen-096.patch) |
| 97 | reject | 0.694 | `m1` | cap the root scheduling relaxation by the share of its own operations that sit in a basic block holding enough of them to chain | [patch](gen-097.patch) |
| 98 | reject | 0.744 | `m2` | charge an uncharacterized device half as much again for the carry exit of every chained arithmetic edge | [patch](gen-098.patch) |
| 99 | reject | 0.694 | `e2` | measure the per-step start budget of a shareable unit type from its own share of the control steps its work spans, and spend mobility in the thousandths of a control step the bounds are written in | [patch](gen-099.patch) |
| 100 | reject | 0.694 | `s1` | choose among the registers a storage value may enter by the bits the merge adds and then by how many values the register already holds, instead of by colour index | [patch](gen-100.patch) |
