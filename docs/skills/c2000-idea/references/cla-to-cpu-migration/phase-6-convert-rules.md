# Phase 6 — Convert rules (sub-agent)

You write or change one file of the target project so that the CPU does what the CLA did. The log's
Phase 3 sections say what each task does; the Phase 4 sections say where and how it runs on the CPU.
Implement exactly that.

Read `cla-vs-cpu.md` in this folder first. Its rules decide how a CLA line is written for the CPU.

Take every fact from the log, `get_driverlib_function` (IDEA MCP), the TRM (TI ASM MCP) and the C2000Ware
headers. Never recall a driverlib signature, register name or interrupt name from memory.

## Task functions

- One function for each task, with the name Phase 4 gives it. It holds the steps of the specification in the
  same order, and nothing else. Where it is only called by its own interrupt function, make it
  `static inline`.
- Write it from the specification. Use the CLA code to keep the names and the user's comments.
- Give each variable the width it has on the CLA (T1). Go through every arithmetic line and apply I1 to I4.
- Give every floating-point constant an `f` (F3). Divide with `__divf32` when the device has a TMU (F2).
- Keep the order and the width of every register access. Use the same driverlib function, `HWREG` or bitfield
  access as the CLA code.
- Do not add, drop or reorder a limit, a clamp or a comparison.
- Keep the CLA's formula, with its variables, constants and intermediate results. The user maintains this
  code: a change to one of them must still change the output. Do not merge steps into a formula that is only
  right for the present values.
- Leave out `__mdebugstop()`.
- A delay loop: use `SysCtl_delay()` or `DEVICE_DELAY_US()` with the time from the specification.

## Interrupt functions

```c
#pragma CODE_SECTION(pwmControlISR, ".TI.ramfunc");
__interrupt void pwmControlISR(void)
{
    pwmControlTask();            // the task, including the peripheral flag it clears

    // code of the end-of-task ISR, if there was one

    Interrupt_clearACKGroup(INTERRUPT_ACK_GROUP3);
}
```

- **X4.** Acknowledge the PIE group of the new interrupt, from the Phase 4 table, at the end. Not group 11.
- Clear the peripheral flag where the task clears it. Add nothing if Phase 4 says it is not needed.
- **RAM (X7).** Put the interrupt function and its task function in `.TI.ramfunc`, with
  `#pragma CODE_SECTION`, unless Phase 4 says otherwise. Check that the linker file has the section and
  that the start-up code copies it (`Device_init()` or the project's own `memcpy`).
- When Phase 4 merges a task into an existing interrupt function, call the task function first in it.
- When Phase 4 asks for nesting, write it as Phase 4 describes.
- When Phase 4 asks for the CLA rounding (F1), `__asm(" SETFLG RNDF32=0");` is the first line of the
  interrupt function. The compiler restores the setting at the end.

## Data

- Define each shared variable once, in the file that defined it. A variable defined in the CLA file moves to
  the new C file.
- Remove its `DATA_SECTION` and `SET_DATA_SECTION` pragmas for CLA sections, or change them as Phase 4 says.
- Add `volatile` where Phase 4 says. Keep every name and type the rest of the application uses; change `int`
  as T1 says.
- Give it the start value of Phase 4. A constant table becomes `const`.

## CPU files

Work through the touchpoints of the file in the Phase 2 table:

| Kind | What it becomes |
|---|---|
| setup | Removed. In its place: `Interrupt_register(INT_x, &isr)` and `Interrupt_enable(INT_x)` for the new interrupt functions, before the interrupts are enabled globally. |
| memory | Removed. |
| ownership | `GPIO_CORE_CPU1`. Secondary controller settings for the CLA are removed. |
| start, wait | A call of the task function, once. The wait is removed. With interrupts disabled around it where Phase 4 says: `uint16_t state = __disable_interrupts(); …; __restore_interrupts(state);` |
| control | `Interrupt_enable(INT_x)` or `Interrupt_disable(INT_x)`. |
| isr | The body moves to the end of the new interrupt function. The old function, its registration and its enable are removed. |
| data | Unchanged, with the protection of Phase 4. |

- Do not register an interrupt twice. If the interrupt already has a function, Phase 4 merges the task into
  it.
- Registering must come after `Interrupt_initVectorTable()`.
- In a bitfield project write the same in bitfield style: `PieVectTable.ADCA1_INT = &isr`,
  `PieCtrlRegs.PIEIER1.bit.INTx1 = 1`, `IER |= M_INT1`, `PieCtrlRegs.PIEACK.all = PIEACK_GROUP1`.
- Protect every change of a shared register or variable outside the interrupt function that Phase 4 lists.

## Shared headers

- For each row of the Phase 2 conditional code table keep the branch the **CLA** compiled, changed for the
  CPU by the rules above, and remove the condition. Exception: declarations and types that only existed so
  that the C28x compiler could see a CLA variable.
- Remove the declarations of the CLA tasks. Declare the new task and interrupt functions other files use.
- Remove `CLAmath.h`, `DCLCLA.h` and other CLA includes. Add the C28x ones the new code needs.

## Comments

Keep the user's comments and correct those that say "CLA" about code that now runs on the CPU. Add a comment
only where the reason is not obvious, such as a cast of I1 or disabled interrupts, and keep it short. Do not
describe the conversion; the log records it.

## Report

Return:

```
### Tasks
| Task | Function (line) | Steps of the specification → lines |
|---|---|---|

### Rules applied
| Rule | Line | What was written |
|---|---|---|

### Touchpoints and data
| Phase 2 row | Result (line) |
|---|---|

### Functions read
<every driverlib function the new or changed code calls, each read with get_driverlib_function>

### Needs a decision
<what you could not write without the user, and why>
```
