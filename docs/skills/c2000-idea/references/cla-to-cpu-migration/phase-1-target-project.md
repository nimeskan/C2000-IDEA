# Phase 1 — Target project and CLA reference

Clone the source project, build the clone while it still has its CLA code, and keep the disassembly of that
build. It shows what the CLA really executes, and Phases 3 and 8 use it.

## 1.1 Clone the project

Propose `<sourceProjectName>_cpu` and confirm the name with the user. `copyProject(projectName, newName)`.
Work only in the clone from here on.

If the clone's `.project` has `<link>` entries for the user's own files, editing the clone's file edits the
source. Copy each of those files into the clone folder and delete its `<link>` from the clone's `.project`.
Leave the links to SDK files.

Call `get_projects(rescan: true)` and check the clone is listed with the source's device.

## 1.2 Build the clone unchanged

`buildProject` on the clone. Read the `output` it returns. It must build with no errors. The first build of a
new clone can stop at a missing file in `syscfg/`: build once more. If it still fails, stop and tell the
user what the build reported: the source project has the same problem.

## 1.3 Keep the CLA reference

Create the folder `<cloneDir>/cla_reference/` and put three files in it:

1. `source.out`: a copy of `<cloneDir>/<active configuration>/<name>.out`.
2. `source.map`: a copy of the `.map` file next to it.
3. `source.dis`: the output of `<dis2000> source.out`.

Check `source.dis`: it must have a `TEXT Section` with CLA instructions (their names start with `M`:
`MMOV32`, `MSTOP`) and a label for each task function.

## 1.4 Create the log

Create `c2000-cla-to-cpu.md` in the clone's directory:

```markdown
# CLA-to-CPU Migration Log

| Field | Value |
|---|---|
| Source project | `<name>` |
| Source project directory | `<path>` |
| Source device | `<family>` |
| Target device | `<family>` |
| Target project | `<name>` |
| Target project directory | `<path>` |
| C2000Ware | `<path>`, `<version>` |
| Compiler | `<version>`, `<dis2000 path>` |
| Build configurations | `<names>`, active `<name>` |
| Output format | `<EABI (ELF) / COFF>` |
| Register style | `<driverlib / bitfield / both>` |

## Pre-flight (Phase 0)

| MCP | Status |
|---|---|
| IDEA MCP | live |
| CCS Project MCP | live |
| CCS SysConfig MCP | `<live / not needed>` |
| TI ASM MCP | live |

## Phase Status

| Phase | Status | Notes |
|---|---|---|
| 0 — Pre-flight | COMPLETE | |
| 1 — Target project | COMPLETE | clone builds with its CLA code |
| 2 — Inventory | PENDING | |
| 3 — Specification | PENDING | |
| 4 — CPU plan | PENDING | |
| 5 — Project settings | PENDING | |
| 6 — Convert | PENDING | |
| 7 — Build | PENDING | |
| 8 — Verify | PENDING | |
| 9 — Target device | PENDING | |
| 10 — Report | PENDING | |
```

If the target device is the source device, set Phase 9 to SKIPPED now.

## Phase 1 complete

Tell the user the target project name and that the clone builds. Return to `cla-to-cpu-migration.md`.
