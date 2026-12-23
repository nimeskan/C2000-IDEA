# Phase 9 — Target device

Move the converted project to the target device. If the target is the source device, this phase is SKIPPED: go
to Phase 10.

The project has no CLA code left, so it can follow the normal device migration.

## 9.1 Migrate the project

1. If the register style in the log is bitfield, run `references/bitfield-to-driverlib-migration.md` on the
   target project first, and use its result as the project to migrate.
2. Follow `references/device-migration.md` from start to end. Its source project is the target project of
   this workflow; its target device is the target device in the log. It creates a third project and keeps
   its own log, `c2000-migration.md`.

Write the name and directory of that project in this log under `## Phase 9 — Migrated project`.

## 9.2 Check the converted code on the target

The device migration can change the interrupts, the peripherals and the build settings of the converted code.
In the migrated project:

1. Every new interrupt function still has the interrupt of its trigger, and acknowledges the PIE group that
   interrupt has on the target (`<c2000ware_path>/driverlib/<target>/driverlib/inc/hw_ints.h`). The groups
   can differ between devices.
2. The build settings of Phase 4, step 4.8 are there: optimization, `--tmu_support` only if the target has a
   TMU, `--fp_mode`.
3. The functions are where Phase 4 puts them.

Then run the disassembly check of Phase 8, step 8.2 on the migrated project, with its `.out` file and with
`cpu_target_<target>.dis` as the file to write. Fix what it finds as in Phase 8, step 8.6.

## 9.3 CPU load on the target

Recalculate the load with the cycles from 9.2, the target's SYSCLK and the trigger rates on the target:

```
## Phase 9 — CPU load on <target>
| Interrupt function | Rate | Cycles | Load |
|---|---|---|---|
| Total | | | |
```

Judge it with the table of Phase 4, step 4.7.

Record the results in the log, set Phase 9 to COMPLETE and return to `cla-to-cpu-migration.md`.
