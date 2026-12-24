# Phase 0 — Inputs and pre-flight

Run this phase once, before Phase 1. Nothing is written yet: the log is created in Phase 1, so keep these
results in your session context.

## 0.1 Inputs

Take the source project from the user's request, and the final device if the project will move to another
device afterwards. If the source project is missing, ask for it. Do not ask for a final device.

## 0.2 Probe the MCP servers

| Server | Probe | If it fails |
|---|---|---|
| IDEA MCP | `get_projects()` | Stop. Ask the user to enable the IDEA MCP. |
| CCS Project MCP | `getProducts` | Stop. Ask the user to register the CCS Project MCP. |
| CCS SysConfig MCP | `listFiles` | Stop if the project has a `.syscfg` file. Ask the user to register it. |
| TI ASM MCP | `list_devices` | Stop. Ask the user to enable the TI ASM MCP. |

## 0.3 Find the project and its device

1. Find the project in `get_projects()`. If it is missing, call `get_projects(rescan: true)` once.
2. The source device is the project's `currentDevice`. If it has none, take the part from
   `targetConfigs/*.ccxml`, map it to its family and confirm the family with the user.
3. Call `getProjectDescriptors` and note the project's `location`, build configurations and active
   configuration.
4. `getProjectProductReferences` gives the project's C2000Ware path (`c2000ware_path`) and version.
5. `getCompilers` gives the `location` of the project's C2000 compiler. `<location>/bin/dis2000` must exist.
   Call this path `<dis2000>`.

## 0.4 Check that there is CLA code

The project must have at least one of these. If it has none, tell the user and stop.

- a `.cla` file;
- an assembly file with a `Cla1Prog` section or CLA instructions (`MSTOP`, `MMOV32`, …).

If the source device is a Gen 2 family (F2803x, F2805x, F2806x), tell the user it is not supported and stop.

## 0.5 Validate the final device

Only when there is a final device:

1. It must be in `list_migration_devices()` and must not be an F29x family.
2. `<c2000ware_path>/driverlib/<final device in lower case>/` must exist.

If a check fails, tell the user which and stop.

## Phase 0 complete

Tell the user the project, its device, the final device if there is one, the CLA files and MCP status, and that Phase 1 creates
the target project. Return to `cla-to-cpu-migration.md`.
