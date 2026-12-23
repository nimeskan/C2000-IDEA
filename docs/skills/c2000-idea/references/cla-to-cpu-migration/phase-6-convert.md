# Phase 6 — Convert (orchestrator)

Write the CPU code with one sub-agent per file. You dispatch, check and record; you do not read
`phase-6-convert-rules.md` yourself and you do not edit the files.

## 6.1 Files

List the files in this order:

1. **Shared headers.** The CLA parts are removed or changed for the CPU.
2. **New task files.** One new C file for each CLA file with used tasks: `<name>.cla` becomes
   `<name>_cpu.c`, and drop a `_cla` at the end of `<name>` first. It holds the task functions and their
   interrupt functions.
3. **CPU files** with CLA touchpoints. The file with `main()` comes last.

```
## Phase 6 — Files
| # | File | From | Status | Converted by | Tasks and touchpoints | Notes |
|---|---|---|---|---|---|---|
```

Status is PENDING, DONE or BLOCKED. **Converted by** is the sub-agent's name or id. A file with no sub-agent
in this column is not DONE.

## 6.2 Dispatch

For each file in order, call the Agent tool with this briefing:

```
Convert <target project dir>/<file> from CLA use to CPU use. <For a new file: Create it from the tasks of
<name>.cla: <tasks>.>
Read <skill dir>/references/cla-to-cpu-migration/phase-6-convert-rules.md and follow it.
Log: <target project dir>/c2000-cla-to-cpu.md. Your inputs are its "Phase 2" sections (the rows of this
file), all "Phase 3" sections and all "Phase 4" sections.
Source project: <source project dir> (read only). C2000Ware: <c2000ware_path>. Device: <source device>.
Use the IDEA MCP for driverlib functions and the TI ASM MCP for the TRM.
Edit only this file. Return the report the rules describe.
```

Run one sub-agent at a time: a later file depends on the names an earlier one defines.

## 6.3 Check each result

When a sub-agent returns:

1. Every task, touchpoint and data row of the file is in its report. A missing row means the file is not
   done: send the sub-agent back.
2. Search the file for what must be gone: `Cla1`, `CLA_`, `CLA1`, `__m` intrinsics, `MMOV`, `MsgRAM`,
   `__TMS320C28XX_CLA__`. A hit that is only a word in a comment about the hardware is allowed; anything else
   goes back.
3. Append the report to the log under `## Phase 6 — <file>` and set the file's row to DONE.

If a sub-agent reports something it cannot decide, set the file to BLOCKED, ask the user and dispatch it
again with the answer.

## 6.4 Remove the CLA files

When every file is DONE, delete the `.cla` and CLA assembly files from the target project. The source project
keeps them.

Set Phase 6 to COMPLETE and return to `cla-to-cpu-migration.md`.
