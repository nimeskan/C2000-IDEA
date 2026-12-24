# Phase 9 — Report

Write the final report to the log under `## Phase 9 — Report` and show it to the user:

1. **Projects:** source project, target project, device, final device if there is one, C2000Ware version.
2. **Blockers:** every `BLOCKER`, first and in plain words: what does not work, and what the user can choose.
   Write "none" if there is none.
3. **Tasks:** each CLA task, what it does, and the CPU function that does it now, with its trigger and
   interrupt. The unused tasks that were dropped.
4. **Changes in the rest of the application:** software starts, end-of-task interrupts, protection added,
   shared variables, ADC interrupt position.
5. **Settings:** SysConfig, linker and build settings that changed, and the RAM the CLA no longer needs.
6. **CPU load:** the table of Phase 8, and what is left for the main loop.
7. **Accepted differences:** the list of Phase 4.
8. **Verification:** the result of the disassembly check, the test vectors, the timing comparison and the
   review, and the defects that were fixed.
9. **Doubts about the CLA code:** the bugs and wrong comments found in it. They are still there.
10. **To check on hardware:** the length of each interrupt function (toggle a GPIO or use the ERAD), the time
    from the trigger to the output, the main loop's remaining time, and each accepted difference that affects
    an output.
11. **Builds:** the configurations built and the configurations not built.
12. **Sub-agents run:** one for the source timing, one per CLA file for the specification, one per file for the
    conversion, and the four checks of Phase 8.

If the list in item 12 is missing a sub-agent, go back and run it. Do not set Phase 9 to COMPLETE without it.

## Hand-over table

If the project moves to another device later, the converted code must be checked there again. Add what that
check needs to the log:

```
## Phase 9 — Hand-over
| Interrupt function | Trigger | Interrupt, PIE group | Rate | Cycles | Placed in |
|---|---|---|---|---|---|

Build settings the code needs: <optimization, --tmu_support, --fp_mode>
```

Write under it what can change on another device: the PIE group of an interrupt, the ADC timing, the clock and
so the CPU load, and whether there is a TMU.

Set Phase 9 to COMPLETE. The migration is complete. If another workflow called this one, return to it.
