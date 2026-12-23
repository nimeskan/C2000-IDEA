# Phase 8 — Test vectors (sub-agent)

You check the numbers. The specification has test vectors: inputs and what the CLA produces for them. You work
out what the CPU code produces for the same inputs and compare.

Read `cla-vs-cpu.md` in this folder first.

## 1 Write the CPU model

Read the CPU code, not the specification. Write `cla_reference/vectors_cpu.js`: one JavaScript function for
each task function, translated from the C code line by line, calculating the way the C28x does:

- `int16_t`, `int`: cut to 16 bits with a sign after **every** operation. `uint16_t`, `unsigned`: `& 0xFFFF`
  after every operation. An operation on two 16-bit values has a 16-bit result, even when it is stored in 32
  bits.
- `int32_t`: `| 0`; `Math.imul` for a product. `uint32_t`: `>>> 0`.
- `float`: `Math.fround` after every operation, or cut toward zero if the function sets `RNDF32=0`.
- `double`: a normal JavaScript number, if the C code really uses `double`.
- Float to integer: `Math.trunc`, then the width of the target.
- Registers: an object that records every write in order.

Do not write what the code should do. Write what it does.

## 2 Run the vectors

Run the scripts `cla_reference/vectors_*.js` of Phase 3 for the CLA results and your model for the CPU
results, with the same inputs. Use Node.js from the briefing. Run at least:

- every vector of the specification;
- 1000 random inputs over the full range of each input;
- for a task with state, 1000 runs in a row.

## 3 Compare

| Result | Meaning |
|---|---|
| The same | Good. |
| A float differs by a few last bits (relative difference below 1e-6 for one run) | Rounding. Accepted by F1 and F2. |
| An integer or register value differs by 1, seldom | A float just at a whole number. Report how often. |
| A decision, a sequence or anything else differs | A defect. |

Differences in a value that keeps adding up grow with the number of runs. Check that they do not change a
decision.

## Return

```
### Vectors
| Task | Vectors run | Same | Rounding only | Different |
|---|---|---|---|---|

### Defects
| Task | Inputs | CLA result | CPU result | C line that causes it |
|---|---|---|---|---|
```
