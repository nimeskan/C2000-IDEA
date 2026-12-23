# Phase 3 — Specification rules (sub-agent)

You write the specification of the CLA tasks in one file. Someone who never sees the CLA code will write the
CPU code from it, so it must hold everything the task does and nothing you only assume.

Read `cla-vs-cpu.md` in this folder first.

## Sources

1. The CLA file, and every header, inline function, macro and library function it uses. Follow each call to
   its body. For driverlib functions use `get_driverlib_function`.
2. The conditional code table of Phase 2: read the branch the **CLA** compiles.
3. The TRM, for registers, CLA instructions and how tasks run: "Reading the TRM" in `cla-vs-cpu.md`.
4. `source.dis`: the instructions the CLA runs. Use it to settle every question about widths, rounding and
   order. If the C code and the instructions seem to disagree, the instructions are right.

Do not use comments, names or example descriptions as facts. If a comment says something else than the code,
write what the code does and report the difference.

## Write one section per task

````
### Task <n> — `<function>`

**Purpose:** <one sentence>
**Runs when:** <trigger, or the software start>

**Inputs**
| Name | Kind (register / shared variable / constant) | Type on the CLA | Range |
|---|---|---|---|

**State kept between runs**
| Name | Type on the CLA | Start value | Set by |
|---|---|---|---|

**Steps**
1. <one operation per step, in the order the CLA does it>

**Outputs**
| # | Register or variable | Value | Width | Protected (EALLOW) |
|---|---|---|---|---|

**Number rules:** <the rules of cla-vs-cpu.md that apply, each with the line it applies to>
**End of task:** <flags cleared, end-of-task interrupt, software interrupt>
**CLA instructions:** <count on the normal path> / <count on the longest path>

**Test vectors**
| # | Inputs and state before | Outputs and state after |
|---|---|---|
````

## Steps

- Write formulas, not C code: `duty = 0.1 + total / 15360` with the types of the inputs, the intermediate
  values and the result on the CLA: `total: int32 (16-bit operands extended)`.
- Do not shorten a formula or give another one with the same results.
- Keep the order of register reads and writes. Name the register, the field and the value.
- Write every limit, clamp, wrap-around and `if`, with the exact comparison (`>` or `>=`).
- Write every loop with its number of passes.
- Write a read-modify-write of a register as a read and a write, and say which bits change.
- For a library function write its equations from its body or its documentation, not only its name.
- For assembly, write the C expression each block calculates (rules A1 to A6).
- A delay loop: write its length in CLA cycles and in time, and what it waits for.

## Number rules

Go through the rules of `cla-vs-cpu.md` one by one and name each line of the task they apply to. For **F1**,
look for a comparison or a float-to-integer conversion on a value that is built up over several runs. If
there is one, work out with test vectors whether cutting off and rounding give a different decision, and
write the answer.

## Counting instructions

Count the instructions of the task function in `source.dis`, from its label to `MSTOP`, with called
functions included. Each CLA instruction takes one cycle. Multiply loop bodies by their number of passes.

## Test vectors

Write at least one vector for each branch, and one for the smallest and largest value of each input. Add a
sequence of runs when the task keeps state (at least five, and enough to reach each limit or wrap-around).

Calculate them with a small script, not by hand. Write it in the folder `cla_reference/`, name it
`vectors_<file>.js` and run it with Node.js: CCS has one at `<ccs>/tools/node/node`. The script must
calculate the way the CLA does:

- `int32`: `| 0` after every operation; `Math.imul` for a product.
- `float`: after every `+`, `-`, `*` cut the exact result to a 32-bit float **toward zero**, or round with
  `Math.fround` if the task sets `RNDF32=1`.
- Store to 16 bits: `& 0xFFFF`, or sign-extended.

## Return

The task sections, and:

```
### Doubts
<bugs you found in the CLA code, with the line; comments that are wrong; anything you could not settle>
```
