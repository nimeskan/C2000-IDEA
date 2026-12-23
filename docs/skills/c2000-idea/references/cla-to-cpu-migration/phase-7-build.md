# Phase 7 — Build

Start only if the log shows Phase 6 COMPLETE and every file in the Phase 6 table has a sub-agent in
**Converted by**. If not, go back to Phase 6.

Build the target project until it has no errors.

## 7.1 Clean build

Delete the active configuration's build output (`*.obj`, `*.d`, `*.out` in its build directory), then
`buildProject`. Read the `output` it returns.

## 7.2 Fix the errors

Send each error to a sub-agent for the file it names, with the briefing of Phase 6, step 6.2 and the error
text. Typical causes:

- A CLA name still in use (`Cla1Task1`, `Cla1funcsRunStart`, `CLA_TRIGGER_…`).
- A CLA library function without its CPU replacement (rules L1 to L3).
- `__divf32` or a TMU intrinsic without `--tmu_support`.
- A section in a pragma that the linker file no longer has.
- The program does not fit in RAM: use the LSRAM blocks the CLA had. Do not drop code.

Read the warnings about the converted files too. "Pointless comparison of unsigned integer with zero" and
"integer conversion resulted in truncation" are almost always a missed rule I1, I2 or I3: fix them.

Rebuild after each round of fixes. If the same error survives two rounds, stop and ask the user.

## 7.3 Other configurations

`buildProject` builds only the active configuration, and no MCP tool changes it. The flash configurations use
other linker files and `#ifdef _FLASH` code, so they need a build too. Build them with the CCS command line in
a temporary workspace. It copies the project there and does not touch the open CCS or the target project:

```
<ccs>/eclipse/ccs-server-cli.sh -noSplash -workspace <temp folder> -application projectImport -ccs.location <target project dir> -ccs.copyIntoWorkspace
<ccs>/eclipse/ccs-server-cli.sh -noSplash -workspace <temp folder> -application projectBuild -ccs.projects <target project name> -ccs.configuration <configuration> -ccs.buildType full -ccs.listProblems
```

On Windows the file is `ccs-server-cli.bat`. The last lines of the output give the number of errors. Fix
errors in the target project, then import and build again with a new temporary folder. Do not import a
temporary project into the open CCS.

Record the builds, the errors, the warnings and their fixes in the log, set Phase 7 to COMPLETE and return
to `cla-to-cpu-migration.md`.
