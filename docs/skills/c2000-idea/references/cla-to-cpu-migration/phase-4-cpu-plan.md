# Phase 4 — CPU plan

Decide how the CPU does what Phase 3 describes. Take every fact from the device's TRM
(`ti-asm-mcp`), driverlib (`get_driverlib_function`) and the C2000Ware files named below. Phases 5 and 6
implement this plan and nothing else.

The code runs on the source device. If the log names a final device, the plan must also fit there: where the
two differ in speed or instructions, plan for the slower one.

## 4.1 The CPU

```
## Phase 4 — CPU
| Item | Source device | Final device |
|---|---|---|
| SYSCLK | | |
| FPU | | |
| TMU | | |
```

- SYSCLK: for the source device, what the project sets. For the final device, the maximum in
  `<c2000ware_path>/device_support/<final device>/common/include/device.h`.
- FPU and TMU: search the device TRM for `Floating-Point Unit` and `Trigonometric Math Unit`. The device has
  the unit if a section describes it as part of the CPU; a mention elsewhere is not enough. The value for
  `--tmu_support` is in the `.projectspec` files of `<c2000ware_path>/driverlib/<device>/examples`.
- No final device: leave its column empty.

## 4.2 Where each task runs

Choose one place for each used task:

| The CLA task | On the CPU |
|---|---|
| Triggered by a peripheral | An interrupt function on the same peripheral interrupt. |
| Triggered by a peripheral whose interrupt already has a CPU interrupt function | The task's code first, then the existing code, in the existing function. |
| Started by software, and the CPU waits for it | A function call in place of the start and the wait. |
| Started by software, and the CPU goes on | A function call in place of the start. If the start is in an interrupt function with a short deadline, ask the user. |
| Started once at start-up to set variables | A function call at the same place in `main()`, before the interrupts are enabled. |
| Background task that loops forever | A function called from the main loop, one pass per call. |
| Background task started by a trigger | An interrupt function that lets the other interrupts through (4.4). |

```
## Phase 4 — Placement
| Task | Runs in | CPU function | Replaces |
|---|---|---|---|
```

A background task that waits for a flag stops the main loop while it waits. Keep the wait only if the main
loop has no other work. Otherwise the function checks the flag, returns if it is not set, and continues at the
same place in the next call.

Name the functions after the task's purpose, not its number (`pwmControlTask`, `pwmControlISR`).

A function called from `main()` or a longer interrupt function can now be interrupted by the other tasks;
on the CLA it could not (X2). If it shares variables or registers with another task, plan to disable
interrupts around the call.

## 4.3 Interrupts

For each task that runs in an interrupt function, find the CPU interrupt of the same event: the `INT_` name
in `<c2000ware_path>/driverlib/<source>/driverlib/inc/hw_ints.h` (`CLA_TRIGGER_ADCA1` → `INT_ADCA1`). Its
comment gives the PIE group and channel.

```
## Phase 4 — Interrupts
| Task | CLA trigger | CPU interrupt | PIE group.channel | ACK group | Peripheral flag cleared by | Enabled at |
|---|---|---|---|---|---|---|
```

- **Peripheral flag cleared by:** the task usually clears it already (`EPWM_clearEventTriggerInterruptFlag`,
  `ADC_clearInterruptStatus`). If it does not, find out from the TRM whether the peripheral sends the next
  interrupt without it (ADC continuous mode, CPU timer). If not, the source runs only once: report it.
- **Enabled at:** the code that set up the CLA trigger. The CPU interrupt is registered and enabled there. If
  the application switches the task on and off (`CLA_enableTasks`, `CLA_disableTasks`), it switches the CPU
  interrupt there.
- **End-of-task ISR:** its code runs at the end of the new interrupt function, after the task's code. Its
  own registration, enable and acknowledge (`INT_CLA1_n`, group 11) go away.
- **ADC interrupt set early** (`ADC_PULSE_END_OF_ACQ_WIN`, an interrupt offset): the CLA used it to read the
  result just in time (X5). Work out from the TRM's ADC timing table, in SYSCLK cycles, when the result is
  latched and when the CPU reads it: the interrupt + 14 + the instructions before the read. Also work out when
  the output is written, and compare it with the deadline of Phase 3. Then choose:
  - end of conversion (`ADC_PULSE_END_OF_CONV`), if the output is still in time with at least 20% of the
    period to spare: the read is then always safe;
  - the early interrupt of the source, if the end of conversion is too late and the read still comes after
    the result is latched. Write the margin of both in the log.

## 4.4 Order and nesting

1. Compare the order in which waiting tasks run on the CLA (task number) with the order of their CPU
   interrupts (PIE group, then channel), and with the application's own interrupts. Write down every pair
   that changes places.
2. The longest wait for a task is the longest interrupt function that can run before it. Check it against
   the deadline of Phase 3.
3. Nest interrupts only if a deadline is missed without it. The interrupt function that must give way saves
   and limits `IER` and its `PIEIERx`, acknowledges its group, and enables interrupts for its body.

```
## Phase 4 — Order
| Interrupt function | Longest wait before it starts | Deadline | Nesting |
|---|---|---|---|
```

## 4.5 Shared data and registers

For each row of the Phase 2 data table:

```
## Phase 4 — Data
| Variable | New section | `volatile` | Start value | Protection |
|---|---|---|---|---|
```

- **New section:** none (normal `.bss` or `.data`), for everything that was in message RAM or CLA data RAM.
  Keep a RAM section with a load and a run address only for a table that must be fast, in a flash build.
- **volatile:** yes, when an interrupt function writes it and other code reads it, or the other way round.
- **Start value:** as in Phase 2. If a CLA start-up task set it, that function still does.
- **Protection:** a variable or register that the task and code outside its interrupt function both change
  (read, change, write back). The code outside must do it with interrupts disabled. On the CLA the source
  avoided this with a phase shift, a handshake, or not at all.

## 4.6 Peripheral and pin ownership

List every `GPIO_CORE_CPU1_CLA1` (it becomes `GPIO_CORE_CPU1`) and every secondary controller setting that
gave a peripheral to the CLA (it goes away).

## 4.7 CPU load

Estimate for each interrupt function, at the lower SYSCLK of 4.1:

- cycles = 1.3 × the CLA instructions of the longest path + 60 for entering and leaving the function, plus
  the cycles of the end-of-task code. Without `--opt_level` 2 or higher, use 3 × instead of 1.3 ×.
- load = cycles × rate / SYSCLK.
- If the total is over 50%, or the source is compiled without optimization, the formula is too rough. Write
  the interrupt function in a scratch folder outside the project, compile it with the planned options and
  count its instructions with `dis2000`. Use instructions × 1.2 + 21 (14 in, 7 out) as the cycles.

```
## Phase 4 — CPU load (estimate)
| Interrupt function | Rate | Cycles | Load |
|---|---|---|---|
| Existing interrupts of the application | | | |
| Total | | | |
```

| Total | What to do |
|---|---|
| Up to 70% | Go on. |
| 70% to 90% | Go on. Tell the user how little is left for the main loop. |
| Over 90%, or one function is longer than its period | It does not fit as it is. Work through the list below. |

1. Turn on optimization (`--opt_level=2`) if the project has it off.
2. Use the TMU and `--fp_mode=relaxed`, if the device has a TMU.
3. Run the interrupt functions from RAM.
4. If it still does not fit, tell the user. The choices are a lower control rate, less work per run, a
   faster device, or keeping the CLA. These change the application: never do one without the user's answer.
   If the user is away, go on with the conversion at the original rate and mark it `BLOCKER: CPU load`.

## 4.8 Build settings

```
## Phase 4 — Build settings
| Setting | Source | Target project | Reason |
|---|---|---|---|
```

Keep the project's settings, except: the CLA flags go away; `--tmu_support` and `--fp_mode=relaxed` are added
if the converted code divides or uses sine, cosine, arc tangent or square root and the device has a TMU;
the optimization level changes only if 4.7 needs it. `--fp_mode=relaxed` and the optimization level change
the user's own code too: list them as differences.

## 4.9 Accepted differences

List everything that will not be exactly as before: the last-bit differences of F1 and F2, or `SETFLG
RNDF32=0` where Phase 3 found that a decision depends on it; the ADC interrupt position; changed order;
changed build settings. Phase 8 reports every other difference as a defect.

```
## Phase 4 — Accepted differences
| # | Difference | Why it is acceptable |
|---|---|---|
```

## 4.10 Checkpoint

Show the user the placement, interrupts, order, protection, CPU load, build settings and accepted
differences. Ask for approval or changes. Record the answer in the log, set Phase 4 to COMPLETE and return
to `cla-to-cpu-migration.md`.
