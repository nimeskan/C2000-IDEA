# CLA-to-CPU Migration Workflow

Move the code a C2000 project runs on the CLA (Control Law Accelerator) to the C28x CPU. The result is a
project that builds without CLA code, CLA memory or CLA settings, in which the CPU does what each CLA task
did: on the same trigger, with the same calculation, the same register writes and the same data for the
rest of the application.

CLA code cannot be moved by copying it. The CLA compiler has a 32-bit `int`, the CLA rounds differently,
its tasks run beside the CPU and not on it, and its start-up, memory and interrupts are separate. The
workflow first writes a specification of each task, from the CLA code, the CLA settings and the compiled
CLA instructions. It then writes the CPU code from the specification and checks the result against it.

All register facts come from the TRM through `ti-asm-mcp`; all driverlib facts come from the IDEA MCP.
Never recall either from memory.

## When to use

The user wants CLA code to run on the CPU: the target device has no CLA, the CPU has time to spare, or the
CLA code must be debugged, certified or maintained as normal C code.

Run this workflow **before** `device-migration.md` when the target device has no CLA. The device migration
does not port CLA code.

Gen 2 devices (F2803x, F2805x, F2806x) are not supported as a source.

## Required inputs

1. **Source project** — the CCS project with the CLA code.
2. **Target device** — the device family the CPU code must run on. If the user does not name one, it is
   the source device.

The CLA code is always converted on the source device first, where the original can be built and compared.
If the target is another device, the plan is made for the target's clock and instruction set, and Phase 9
moves the finished project to it.

## Dependencies

**idea-mcp** (required):
- `get_projects()` — the project and its device
- `list_migration_devices()` — the target devices
- `get_driverlib_function(device, names)` — signature and body of driverlib functions

**ccs-project MCP** (required):
- `getProducts`, `getProjectDescriptors`, `getProjectProductReferences`, `getCompilers`
- `copyProject`, `buildProject`, `waitForResult`
- `getToolFlags`, `setToolFlags`

**ccs-sysconfig MCP** (required when the project has a `.syscfg` file):
- `listFiles`, `openFile`, `closeFile`, `save`
- `getModuleInstances`, `getInstanceConfiguration`, `changeConfiguration`, `removeModuleInstances`
- `getErrorsAndWarnings`, `listGeneratedArtifacts`, `readGeneratedArtifact`

**ti-asm-mcp** (required): the device TRM.

**C2000 compiler tools:** `dis2000`, the disassembler. It is in the `bin` folder of the C2000 compiler
(`getCompilers` gives the compiler's `location`).

**References of this skill:** `references/timing-analyzer.md` runs on the source project in Phase 3 and on
the target project in Phase 8. `references/device-migration.md` runs in Phase 9 when the target is another
device.

## Migration log

The log is `c2000-cla-to-cpu.md` in the **target project's directory**. Phase 1 creates it; every later
phase appends its section. It holds the inventory, the task specifications, the plan and the per-file
progress, so it is the record a reviewer and a resumed session work from.

Never overwrite an earlier phase's section. The only in-place edits are the Phase Status rows and the
per-file progress rows. If your context is getting long or you lose track, re-read the log.

## Resuming a paused migration

Read `c2000-cla-to-cpu.md` first. Find the last phase marked COMPLETE and, in Phase 6, the last file marked
DONE. Read only the phase file you resume and continue from there. Never repeat a step the log records as
complete.

## How to run this workflow

### Rules that are never skipped

1. **You never edit a project source file.** A sub-agent writes every file, even a small one. Use the Agent
   tool. If you have no Agent tool, stop and tell the user.
2. **Run phases 0 to 10 in order.** Read phase N only after the log shows phase N-1 COMPLETE or SKIPPED. Do
   not read ahead, and do not stop before Phase 10 is COMPLETE.
3. **The specification comes before the code.** The CPU code implements Phases 3 and 4 and nothing else. If
   the code shows that the specification is wrong, correct the specification first.
4. **Phase 8 always runs its four checks**, each by its own sub-agent: disassembly, test vectors, timing
   and review.
5. **The log is the gate.** Each phase file says what the log must show before the next phase starts. If it
   does not show it, the phase is not complete.

Read one phase file at a time, complete every step in it, then return here and read the next one. The files
marked "sub-agent" are read by the sub-agents, never by you.

0. `cla-to-cpu-migration/phase-0-preflight.md` — inputs, devices and MCP checks.
1. `cla-to-cpu-migration/phase-1-target-project.md` — clone and build the project, disassemble the CLA
   tasks, create the log.
2. `cla-to-cpu-migration/phase-2-inventory.md` — every CLA task, setting, shared variable and CPU line that
   touches the CLA.
3. `cla-to-cpu-migration/phase-3-specify.md` — what each task does, and when it runs (one sub-agent per CLA
   file, rules in `phase-3-specify-rules.md`).
4. `cla-to-cpu-migration/phase-4-cpu-plan.md` — where each task runs on the CPU, interrupts, shared data
   and CPU load, approved by the user.
5. `cla-to-cpu-migration/phase-5-project-settings.md` — remove the CLA from SysConfig, the linker files and
   the build settings.
6. `cla-to-cpu-migration/phase-6-convert.md` — write the CPU code (one sub-agent per file, rules in
   `phase-6-convert-rules.md`).
7. `cla-to-cpu-migration/phase-7-build.md` — clean build of every configuration.
8. `cla-to-cpu-migration/phase-8-verify.md` — check the CPU code against the specification (sub-agents,
   rules in `phase-8-disassembly.md` and `phase-8-test-vectors.md`).
9. `cla-to-cpu-migration/phase-9-target-device.md` — move the project to the target device. Skipped when
   the target is the source device.
10. `cla-to-cpu-migration/phase-10-report.md` — final report.

## Do / Don't

- Don't edit the source project. It is the reference.
- Don't edit anything in the SDK.
- Don't change what a task computes, its rate or its register writes to make it fit or look better. Report
  the problem and let the user decide.
- Don't fix bugs you find in the CLA code. Keep the behavior and report the bug.
- Don't recall register, driverlib or interrupt facts from memory. Every one comes from the MCPs or the
  C2000Ware files a phase names.
- Don't write TRM section or chapter numbers into the log, the code or a sub-agent's briefing. Find TRM
  content by topic and title every time ("Reading the TRM" in `cla-vs-cpu.md`). If a sub-agent's result has a
  number, replace it with the title.
- Do keep the project's style: driverlib code stays driverlib, bitfield code stays bitfield.
- Do keep the names of shared variables, so the rest of the application does not change.
- Do stop and ask the user when an MCP call fails or returns something you cannot interpret.
