# Phase 8 — Disassembly check (sub-agent)

You check what the C28x compiler made of the converted code. The instructions show mistakes the C code hides:
a 16-bit multiply, a slow library call, a write in the wrong order.

## 1 Disassemble

Run `<dis2000> <program>.out` and write the output to `cla_reference/cpu_target.dis`. Find each new interrupt
function and task function by its label. A `static inline` task can be inside its interrupt function.

There must be no CLA instructions in the file (`MMOV32`, `MSTOP`, a `Cla1Prog` section).

## 2 Check each function

| Check | Defect when |
|---|---|
| Place | The function is not where Phase 4 puts it. In RAM, its address is in the run address of `.TI.ramfunc`. |
| Calculation width | A step the specification does in 32 bits is done with 16-bit instructions: `MPY ACC,T,loc16` followed by `MOV ACC,AL` or `MOVU ACC,AL`, or `ADD AL,…`, `SUB AL,…`, `LSR AL,…` where a 32-bit result is needed. |
| Library calls | `LCR` to a function whose name starts with `__c28xabi_` or `FS$$`, `FD$$`, `I$$`, `L$$`: a 64-bit float operation, or a float division on a device with a TMU (F2). Report any other call, such as an integer division, with its cycles. It is a defect only if the function then misses its deadline, or the load is over 70%. |
| 64-bit float | A `double` operation where the CLA used `float`. |
| Rounding | Phase 4 asks for the CLA rounding and `SETFLG RNDF32=0` is not the first instruction after the entry code. |
| Register writes | A write of the specification's output table is missing, in another order, has another width, or is a protected register without `EALLOW` before it and `EDIS` after it. |
| Volatile | A shared variable is read once and kept in a register across a loop or a wait. |
| Acknowledge | The function does not write `PIEACK` (address 0x0CE1) with the bit of its PIE group. |

Follow each function through every branch. Compare it with the same task in `source.dis`: the same constants,
the same register addresses and the same number of peripheral writes must be there.

## 3 Count the cycles

Count the longest path of each interrupt function, with the functions it calls:

| Instruction | Cycles |
|---|---|
| Interrupt entry, before the first instruction | 14 |
| Most instructions, and each `NOP` | 1 |
| Conditional branch taken (`B`, `SB`) | 7, not taken 4 |
| `BF`, `SBF`, unconditional branch | 4 |
| `BANZ` | 4, last pass 2 |
| `LCR` / `LRETR` / `IRET` | 4 / 8 / 8 |
| `RPT #n` with the next instruction | n + 2 |

Add the wait states of the flash for code that runs from flash. The count is an estimate, good to about 15%.

## Return

```
### Functions
| Function | Address, section | Cycles, longest path | CLA instructions, longest path |
|---|---|---|---|

### Checks
| Function | Place | Width | Library calls | 64-bit float | Rounding | Register writes | Volatile | Acknowledge |
|---|---|---|---|---|---|---|---|---|

### Defects
| Function | Instruction and address | C line | What is wrong |
|---|---|---|---|
```
