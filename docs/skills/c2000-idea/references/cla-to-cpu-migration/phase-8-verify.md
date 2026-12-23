# Phase 8 — Verify

Check that the CPU does what the specification says, with the accepted differences of Phase 4 and no others.

## 8.1 Leftovers

Search the target project, without `cla_reference/`, the log and the build configuration folders, for:

- `Cla1`, `CLA1_`, `CLA_`, `cla_support`, `CLAmath`, `DCLCLA`, `MsgRAM`, `MSGRAM`, `CORE_CPU1_CLA1`,
  `__TMS320C28XX_CLA__`;
- `.cla` files and CLA sections in the `.cmd` files;
- in the generated `syscfg/board.c`: `CLA_init`, `MEMCFG_LSRAMCONTROLLER_CPU_CLA1`.

Each hit is a defect. The driver files of the SDK in the project (`device/driverlib/`) do not count.

## 8.2 Disassembly

Call the Agent tool with this briefing:

```
Check the compiled CPU code of <target project dir>. Read
<skill dir>/references/cla-to-cpu-migration/phase-8-disassembly.md and follow it.
Program: <target project dir>/<active configuration>/<name>.out. Disassembler: <dis2000>.
CLA reference: <target project dir>/cla_reference/source.dis.
Log: <target project dir>/c2000-cla-to-cpu.md, all "Phase 3", "Phase 4" and "Phase 6" sections.
Write only the file cpu_target.dis in cla_reference/. Edit nothing else. Return the report the file
describes.
```

## 8.3 Test vectors

Call the Agent tool with this briefing:

```
Check the CPU code of <target project dir> with test vectors. Read
<skill dir>/references/cla-to-cpu-migration/phase-8-test-vectors.md and follow it.
CPU files: <the new task files and the changed shared headers>.
Log: <target project dir>/c2000-cla-to-cpu.md, all "Phase 3" sections and "Phase 4 — Accepted differences".
Node.js: <ccs>/tools/node/node.
Write only files in <target project dir>/cla_reference/. Edit nothing else. Return the report the file
describes.
```

## 8.4 Timing

Call the Agent tool with this briefing:

```
Follow <skill dir>/references/timing-analyzer.md on the project <target project name>.
Its "Running as a sub-agent" section applies. Project directory: <target project dir>.
Device family: <source device>. Write only the report file the analyzer defines, into the project directory
<target project dir>/cla_reference/. Return the result block the analyzer defines.
```

Compare the result with the source's result of Phase 3, step 3.1. Every peripheral must run at the same rate.
A difference Phase 4 does not list is a defect.

## 8.5 Review

Call the Agent tool with this briefing:

```
Review the move of the CLA code of <source project dir> to the CPU in <target project dir>.
Both projects are read only. Log: <target project dir>/c2000-cla-to-cpu.md.
Read <skill dir>/references/cla-to-cpu-migration/cla-vs-cpu.md first.
Compare the CPU code directly with the CLA code, not only with the specification in the log: the
specification can be wrong too. Go through it task by task and report:
1. every step, register write, limit or state variable that differs, and every formula that was replaced by
   another one, even if the results are the same;
2. every line where a rule of cla-vs-cpu.md applies and is not followed: check each arithmetic line for its
   width on the CLA and on the CPU;
3. every new interrupt: right INT_ name for the CLA trigger, registered after the vector table is
   initialized, enabled once, peripheral flag cleared, right PIE group acknowledged, end-of-task code kept;
4. every software start: called once, at the right place, with the right protection;
5. every variable or register both an interrupt function and other code change, without protection;
6. every shared variable: volatile where needed, start value kept, defined once;
7. every setting for the CLA that is left, and every setting changed that has nothing to do with the CLA.
Do not report the differences listed in "Phase 4 — Accepted differences".
Cite TRM content by title, never by section number. Edit nothing.
```

## 8.6 Fix the defects

Put every defect of 8.1 to 8.5 in the log:

```
## Phase 8 — Defects
| # | Found by | Defect | Fix | Checked again |
|---|---|---|---|---|
```

Send each one to a sub-agent for its file with the briefing of Phase 6, step 6.2 and the defect. If the
specification was wrong, correct the Phase 3 section first. Rebuild (Phase 7), then run the check that found
the defect again. Repeat until there are none.

A finding you decide not to fix stays in the table with the reason.

## 8.7 CPU load

Put the cycles the disassembly check counted in place of the Phase 4 estimates:

```
## Phase 8 — CPU load (from the disassembly)
| Interrupt function | Rate | Cycles | Load at <source> | Load at <target> |
|---|---|---|---|---|
| Total | | | | |
```

Judge the total with the table of Phase 4, step 4.7. If it does not fit, work through the list there again.
If it still does not fit, this is `BLOCKER: CPU load`.

## 8.8 Checkpoint

Phase 8 is COMPLETE only if the log has the results of all four sub-agents: disassembly, test vectors, timing
and review. If one is missing, run it first.

Show the user the result of each check, the defects with their fixes and the CPU load. Record them in the
log, set Phase 8 to COMPLETE and return to `cla-to-cpu-migration.md`.

The next phase is Phase 9 (`phase-9-target-device.md`), or Phase 10 (`phase-10-report.md`) if Phase 9 is
SKIPPED. The migration is not finished until Phase 10 is COMPLETE.
