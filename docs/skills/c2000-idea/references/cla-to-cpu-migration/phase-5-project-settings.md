# Phase 5 — Project settings

Take the CLA out of the target project's settings, as Phase 4 plans. The code still uses the CLA until
Phase 6, so the project does not build at the end of this phase.

## 5.1 SysConfig

Skip this step if the project has no `.syscfg` file. Open it with `openFile`, then:

1. Remove every CLA module instance with `removeModuleInstances`.
2. Set every `memcfg` item that gives memory to the CLA back to its default, with `changeConfiguration` and
   the `choices` from `getInstanceConfiguration`. This covers the owner and type of each LSRAM block and the
   init of the CLA message RAMs. If nothing else in the `memcfg` module is used, remove the module.
3. If the CLA trigger peripheral is set up in SysConfig and its module can register an interrupt, leave
   that off: Phase 6 registers all new interrupts in the code, next to each other.
4. Change nothing else.

`getErrorsAndWarnings` must report no error. `save`, then `closeFile`.

If `Board_init()` only set up the CLA, it is now empty. Keep the call; it does no harm.

## 5.2 Linker files

In every `.cmd` file of the target project (not the ones linked from the SDK):

1. Delete the CLA sections of Phase 2: `Cla1Prog`, `.scratchpad`, `.bss_cla`, `.const_cla`,
   `Cla1ToCpuMsgRAM`, `CpuToCla1MsgRAM`, and the message RAM ranges in `MEMORY` if nothing else uses them.
2. Delete a user section that only held shared data, unless Phase 4 keeps it.
3. The LSRAM blocks the CLA used are now free. Use them only if a section no longer fits.

If the linker file comes from the SDK or the SysConfig CMD module, use the version without CLA: remove the
CLA sections in the CMD module, or copy the SDK file without `_cla_` in its name
(`<c2000ware_path>/device_support/<device>/common/cmd/`) and compare the memory placement of the other
sections. It must not change.

## 5.3 Build settings

Add or change settings with `setToolFlags`, in every build configuration, as Phase 4, step 4.8 plans.

`setToolFlags` cannot remove a setting. Remove these from every `<cconfiguration>` of the target's
`.cproject` by hand. CCS's own AI guide says never to do that; for this step, do it:

- the `<option .../>` lines whose `superClass` ends in `.CLA_SUPPORT`, `.CLA_BACKGROUND_TASK` or
  `.CLA_SIGNED_COMPARE_WORKAROUND`;
- the `<listOptionValue value="..."/>` lines of the CLA defines, CLA libraries and CLA include paths.

Poll `getToolFlags` for the compiler and the linker until they are gone. Change nothing else in the project
before they are: CCS would overwrite the edit. If they are still listed after five polls, leave them and
tell the user: they do no harm without CLA code.

A project define that chooses between CLA and CPU code gets the value for the CPU, if Phase 4 uses that
branch.

## 5.4 Files

Delete the CLA library sources of Phase 2 (`DCL_*_L*.asm`, CLAmath sources) from the target project. Keep
the `.cla` and CLA assembly files until Phase 6 has converted them.

Record every change in the log under `## Phase 5 — Settings changed`, set Phase 5 to COMPLETE and return to
`cla-to-cpu-migration.md`.
