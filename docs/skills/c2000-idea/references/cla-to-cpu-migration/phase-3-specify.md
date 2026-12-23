# Phase 3 — Specification (orchestrator)

Write down what each CLA task does, so that the CPU code can be written from it and checked against it. One
sub-agent specifies the tasks of each CLA file. You add when the tasks run. You do not read
`phase-3-specify-rules.md` yourself.

## 3.1 Timing of the source

Call the Agent tool with this briefing. It tells you how often each task runs.

```
Follow <skill dir>/references/timing-analyzer.md on the project <source project name>.
Its "Running as a sub-agent" section applies. Project directory: <source project dir>.
Device family: <source device>. Write only the report file the analyzer defines, into the project directory
<target project dir>/cla_reference/. Return the result block the analyzer defines.
```

## 3.2 Specify the tasks

For each CLA file with used tasks, call the Agent tool with this briefing:

```
Write the specification of the CLA tasks in <target project dir>/<file>.
Read <skill dir>/references/cla-to-cpu-migration/phase-3-specify-rules.md and follow it.
Tasks: <the used tasks of this file, with their functions>.
Log: <target project dir>/c2000-cla-to-cpu.md. Your inputs are its "Phase 2" sections.
CLA instructions of the build: <target project dir>/cla_reference/source.dis.
C2000Ware: <c2000ware_path>. Device: <source device>. Use the IDEA MCP for driverlib functions and the
TI ASM MCP for the TRM.
Write only the test vector script, into cla_reference/. Edit nothing else. Return the specification the
rules describe.
```

Check each result: every used task has every heading of the rules, every variable of the Phase 2 data table
that the task uses is in it, and no register write is missing. Search the CLA file for `HWREG`, `Regs.` and
driverlib calls to check. Send the sub-agent back for anything missing. Append the result to the log under
`## Phase 3 — Tasks of <file>`.

## 3.3 Rates and deadlines

For each task, work out how often it runs and how long it may take:

```
## Phase 3 — Rates
| Task | Trigger | Rate | Period (source CPU cycles) | Result must be ready by | CLA instructions, longest path |
|---|---|---|---|---|---|
```

- **Rate:** the trigger's rate from 3.1, with event prescalers (ePWM interrupt every n-th event, ADC
  trigger). Use the highest rate the code can set. For a task started by software, use the rate of the
  code that starts it. If the trigger comes from outside the device, ask the user for its highest rate.
- **Result must be ready by:** what uses the task's output. For a PWM compare value it is the event that
  loads the shadow register. For data the CPU reads in the end-of-task ISR it is that ISR. If nothing sets a
  limit, it is the next trigger.

## 3.4 How the tasks work with the rest

Describe in a few lines: which task feeds which CPU code, in what order things happen in one period, what
runs at the same time as what, and any register or variable that both a task and CPU code write.

```
## Phase 3 — Interaction
```

## 3.5 Checkpoint

Show the user, for each task, its purpose, rate and steps, and the bugs or doubts the sub-agents reported
in the CLA code. Ask them to confirm that this is what the CLA does, or to correct it. Record the answer in
the log, set Phase 3 to COMPLETE and return to `cla-to-cpu-migration.md`.
