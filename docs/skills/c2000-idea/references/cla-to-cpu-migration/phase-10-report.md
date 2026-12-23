# Phase 10 — Report

Write the final report to the log under `## Phase 10 — Report` and show it to the user:

1. **Projects:** source project, target project, source and target device, C2000Ware version. If Phase 9 ran:
   the migrated project.
2. **Blockers:** every `BLOCKER`, first and in plain words: what does not work, and what the user can choose.
   Write "none" if there is none.
3. **Tasks:** each CLA task, what it does, and the CPU function that does it now, with its trigger and
   interrupt. The unused tasks that were dropped.
4. **Changes in the rest of the application:** software starts, end-of-task interrupts, protection added,
   shared variables, ADC interrupt position.
5. **Settings:** SysConfig, linker and build settings that changed, and the RAM the CLA no longer needs.
6. **CPU load:** the table of Phase 8 (and Phase 9), and what is left for the main loop.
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

If the list in item 12 is missing a sub-agent, go back and run it. Do not set Phase 10 to COMPLETE without it.

Set Phase 10 to COMPLETE. The migration is complete.
