# Phase 2 — Inventory

List everything in the project that belongs to the CLA. These tables are the checklist for Phases 3 to 8: a
task, setting or shared variable missing from them is lost.

Read the clone's files; they are still identical to the source. Write each table to the log under its
heading.

## 2.1 Files

List the files of the active build configuration from the project folder and from the `<link>` entries in
its `.project`. Skip the build configuration folders. Put each file in one class:

| Class | How to recognize it |
|---|---|
| CLA | `*.cla`, and assembly files with CLA instructions. |
| CLA library | A CLA library or its source: `cla*_math*.lib`, `DCL_*_L*.asm`, CLAmath tables. |
| Shared | A header or C file that both a CLA file and a C28x file include. |
| CPU | A C28x file that has any CLA touchpoint (2.3). |
| Settings | `*.syscfg`, `*.cmd`. |
| Other | Everything else. It does not change. |

```
## Phase 2 — Files
| File | Class | Included by |
|---|---|---|
```

## 2.2 Tasks

One row per task the CPU maps (`CLA_mapTaskVector`, `CLA_mapBackgroundTaskVector`, `Cla1Regs.MVECTn`, or the
CLA module in SysConfig):

```
## Phase 2 — Tasks
| Task | Function | File | Trigger source | Started by software at | Enabled | End-of-task ISR | Used |
|---|---|---|---|---|---|---|---|
```

- **Trigger source:** from `CLA_setTriggerSource`, `CLA1TASKSRCSEL`, or the generated `syscfg/board.c`
  (`readGeneratedArtifact`). Write the exact name, for example `CLA_TRIGGER_ADCA1`.
- **Started by software at:** every `CLA_forceTasks`, `Cla1ForceTask…`, `IACK` or `MIFRC` write, with
  file:line, and whether the CPU waits for the task to finish.
- **End-of-task ISR:** the CPU function registered for `INT_CLA1_n` (`CLA1_n_INT`), if any.
- **Used:** `no` only if the function is empty, or if nothing ever triggers or starts it. Unused tasks are
  dropped; everything else is converted.
- A background task is a task of its own. Write how it starts (software or trigger) and whether it loops
  forever.

## 2.3 CPU touchpoints

Every line of C28x code that touches the CLA. Search all C28x files and headers for `CLA`, `Cla`, `cla`,
`MemCfg`, `MSEL`, `CLAPGM`, `MSGRAM`, `MsgRAM`, `LSx`, `SECCTRL`, `GPIO_CORE_CPU1_CLA1`, `IACK`, and for
each shared variable of 2.4.

```
## Phase 2 — CPU touchpoints
| # | File:line | Code | Kind |
|---|---|---|---|
```

Kind is one of:

| Kind | Examples |
|---|---|
| setup | vector mapping, trigger source, task enable, IACK enable, CLA clock |
| memory | LSRAM ownership and type, message RAM init, copying `Cla1funcs` or CLA tables to RAM |
| ownership | `GPIO_setControllerCore(…, GPIO_CORE_CPU1_CLA1)`, secondary controller select |
| start | software start of a task |
| wait | waiting for a task: run status, flags, `NOP` delays after a start |
| control | enabling or disabling a task while the application runs |
| isr | registering, enabling and writing the end-of-task ISR |
| data | reads and writes of shared variables |

SysConfig-generated code counts too: list what `Board_init()` does for the CLA (`CLA_init`, `MEMCFG_init`,
interrupt registration), with `syscfg/board.c` as the file.

## 2.4 Shared and CLA-only data

Every variable a CLA file uses that is not local to a function:

```
## Phase 2 — Data
| Variable | Type | Section | Defined in | Written by | Read by | Initial value |
|---|---|---|---|---|---|---|
```

- **Written by / Read by:** the tasks, and the CPU functions with their context (`main`, an ISR name).
- **Initial value:** the initializer; the CPU code or the CLA task that sets it; or `none`. A variable
  defined in a CLA file is not cleared at start-up.
- Mark unions and `uint16_t` fields used to pass pointers to the CLA. CLA pointers are 16 bits.

## 2.5 Conditional code

Every `#if` or `#ifdef` whose result differs between the CLA compiler and the C28x compiler
(`__TMS320C28XX_CLA__`, `__TMS320C28XX__`), and every project define that turns CLA code on or off:

```
## Phase 2 — Conditional code
| File:line | Condition | The CLA compiles | The CPU compiles | Differs in |
|---|---|---|---|---|
```

After the migration the shared file is compiled only by the C28x compiler, which takes the other branch. If
that branch does something else, the task silently changes.

## 2.6 Memory, linker and build settings

1. From every `.cmd` file and the SysConfig CMD module: each CLA section (`Cla1Prog`, `.scratchpad`,
   `.bss_cla`, `.const_cla`, `Cla1ToCpuMsgRAM`, `CpuToCla1MsgRAM`, `CLADataLSx`, user sections with shared
   data), where it is placed, and its load and run addresses.
2. From `getToolFlags` for the compiler and the linker, for every configuration: `--cla_support`, other
   `--cla_…` flags, CLA defines, CLA include paths and CLA libraries. Also note `--opt_level`,
   `--float_support`, `--tmu_support` and `--fp_mode`.
3. From SysConfig: the CLA module instances, and every `memcfg` setting that gives memory to the CLA.

```
## Phase 2 — Memory and settings
| Item | Where | Setting |
|---|---|---|
```

## 2.7 Checkpoint

Tell the user the tasks and their triggers, the unused tasks that will be dropped, the number of
touchpoints and shared variables, and any conditional code that differs.

Set Phase 2 to COMPLETE and return to `cla-to-cpu-migration.md`.
