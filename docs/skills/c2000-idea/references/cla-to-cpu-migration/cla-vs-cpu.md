# CLA and C28x differences

Read by the sub-agents of Phases 3, 6 and 8. Each rule here is a way in which the same C line does
something else on the CPU. Refer to a rule by its number (T1, I2, …) in reports.

## Reading the TRM

Section and chapter numbers differ between devices and change with every TRM revision. Never use one from
memory, from another device or from an old log, and never write one down. Name the topic or the title.

1. `search_trm_keywords(device, "<topic>")`.
2. Take the result whose title fits the topic, and pass the `sectionId` of that result to
   `get_trm_section`.
3. If no title fits, search with other words. Or take the chapter from any result about the same peripheral
   and choose by title from `list_trm_headings(device, limit: 4, chapter: <that chapter>)`.

CLA topics to look up when a task depends on them:

| Topic | Search for |
|---|---|
| Task order, triggers and priority | `CLA tasks and interrupt vectors` |
| Time from the trigger to the first instruction, waiting tasks | `CLA task execution latency` |
| Background task | `background task` |
| Message RAM, memory the CLA can use | `CLA message RAM`, `CLA memory` |
| A CLA register, such as the task flags | its name alone: `MIFR`, `MIFRC`. The word "register" finds other chapters |
| Rounding and flag bits (`_MSTF`) | the headings of the CLA chapter, step 3 |
| A CLA instruction | its name, such as `MMACF32` |

These are search words, not fixed titles: read the titles that come back and choose.

## Types

| Type | CLA compiler | C28x compiler |
|---|---|---|
| `char`, `short`, `int16_t`, `bool` | 16 bits | 16 bits |
| `int`, `unsigned int`, `enum` | **32 bits** | **16 bits** |
| `long`, `int32_t`, `float` | 32 bits | 32 bits |
| `double` | 64 bits in EABI, 32 bits in COFF | the same |
| `long long` | 64 bits in EABI, 32 bits in COFF | 64 bits |
| pointer | **16 bits** | **32 bits** |

- **T1.** Write a CLA `int` as `int32_t` and a CLA `unsigned int` as `uint32_t`. Never leave a plain `int`,
  `unsigned` or `enum` variable in ported code.
- **T2.** Use a normal pointer where the source hides a CLA pointer in a `uint16_t` or a union.

## Integer arithmetic

The CLA first extends every 16-bit operand to a signed 32-bit `int`. The CPU calculates in 16 bits, and
unsigned when one operand is `uint16_t`.

- **I1.** Cast one operand to `int32_t` in every `*`, `+`, `-` and `<<` on 16-bit operands whose result is
  stored in 32 bits, converted to `float`, divided, shifted right or compared:
  `(int32_t)a * b`, `((int32_t)a - b) < 0`, `((uint32_t)a + b + c) >> 2`.
  The cast is not needed when the result only goes into a 16-bit variable.
- **I2.** The difference of two `uint16_t` can be negative on the CLA and never on the CPU. Check every
  comparison and every `if`, `while` and `? :` on such a difference.
- **I3.** Integer constants: `1 << 20` and `50000 * 2` are 32-bit on the CLA. Write `1UL << 20`,
  `50000L * 2`.
- **I4.** An array index calculated from a `float` or a product follows I1 too.

## Floating point

- **F1. Rounding.** The CLA cuts off the result of `+`, `-` and `*` (round to zero) unless the code sets
  `RNDF32=1` (`MSETFLG RNDF32=1`, `__msetflg`; the DCL functions do). A C28x interrupt function rounds to
  the nearest value. The last bit can differ. The setting
  stays when a task ends: a task that does not set it gets what the last task left. This matters only when a decision depends on it: a comparison
  with a value that is built up by repeated addition, or a conversion to integer close to a whole number.
  A task that needs the CLA result bit for bit starts with `__asm(" SETFLG RNDF32=0");`. That instruction is
  the only way to match the rounding: never replace the calculation with an integer or a shorter formula that
  happens to give the same results.
- **F2. Division.** The CLA compiler turns `a / b` into a fast estimate with two correction steps. The C28x
  compiler calls a slow library function, except with `--tmu_support` and `--fp_mode=relaxed`. Use
  `__divf32(a, b)` on a device with a TMU.
- **F3. Constants.** `0.1` is a `double`. In a COFF project a `double` is a `float`; in an EABI project it
  makes the whole expression 64-bit and very slow. Write `0.1f`.
- **F4. Float to integer.** The cast cuts off on both. The `…16r` intrinsics round on both.
- **F5. Min, max and compare** give the same result on both.

## Intrinsics and libraries

| CLA | CPU |
|---|---|
| `__meallow()` / `__medis()` | `EALLOW` / `EDIS` |
| `__meinvf32`, `__meisqrtf32` | `__einvf32`, `__eisqrtf32` |
| `__mmaxf32`, `__mminf32` | `__fmax`, `__fmin` |
| `__mf32toi16r`, `__mf32toui16r`, `__mfracf32` | `__f32toi16r`, `__f32toui16r`, `__fracf32` |
| `__mswapf` | `__swapff` |
| `__mdebugstop()` | remove |
| `__mnop()`, `asm(" MNOP")` | see the plan: a delay, or nothing |
| `asm(" MSETFLG RNDF32=1")` | remove: the CPU already rounds to nearest |

- **L1. CLAmath** (`CLAsin`, `CLAatan2`, `CLAsqrt`, …): `<c2000ware_path>/libraries/math/CLAmath/c28/include/CLAmath.h`
  lists the C28x name next to each CLA name (`#define __sin CLAsin`). Use the TMU intrinsic if the device
  has a TMU and the function exists as an intrinsic; otherwise the `math.h` function (`sinf`, `expf`).
- **L2. DCL** (`DCL_run…_L1` to `_L6`, `DCL_…_CLA` structures): the CPU functions are `DCL_run…_C1` to `_C7`
  in `DCLF32.h`. **The numbers do not match**: `DCL_runPI_L4` is `DCL_runPI_C3`. Compare the two bodies in
  `<c2000ware_path>/libraries/control/DCL/c28/include/` line by line and take the one with the same
  equations. The structures differ too.
  Many CPU functions write a test point through the `css` pointer of the structure, and the default
  `PI_DEFAULTS` leaves it `NULL`: that is a write to address 0 in every run. If the body uses `p->css`, point
  `css` to a `DCL_CSS` variable. If no CPU function has
  the same equations, write the equations in C.
- **L3. SFRA, CLA FFT and other CLA libraries:** use the C28x version of the same library. If there is none,
  stop and report it.

## CLA assembly

Read each instruction in the TRM as described above. Write down what it does to the registers, then the C
expression the whole block calculates.

- **A1.** `||` runs two operations at once. The second uses the values from before the first.
- **A2.** `MBCNDD`, `MCCNDD` and `MRCNDD` work late. The three instructions after them always run, whether
  the branch is taken or not. The three instructions before them can set flags, but the branch does not see
  it: it uses the flags the fourth instruction before it left.
- **A3.** `MMOVIZ` / `MMOVXI` load the upper and lower half of a constant. `#0x3F80` is 1.0.
- **A4.** A load of `MAR0` or `MAR1` works late: the next two instructions still use the old address.
- **A5.** `MEINVF32` and `MEISQRTF32` are 8-bit estimates. With the two correction steps after them they are
  a division or a square root: write it as one.
- **A6.** `MI32TOF32` followed by a multiply with a power of two converts an IQ number to `float`.

## Execution

- **X1.** A task runs beside the CPU. On the CPU it takes time from everything else.
- **X2.** Tasks do not interrupt each other. The waiting task with the lowest number runs next. On the CPU,
  interrupt functions do not interrupt each other either, but the PIE group and channel decide the order.
- **X3.** The background task is the exception: every other task interrupts it.
- **X4.** A CLA task start needs no acknowledge. A CPU interrupt needs its PIE group acknowledged, or it
  comes only once.
- **X5.** The CLA can read an ADC result in the same cycle it appears, with the ADC interrupt set early. The
  CPU needs at least 14 cycles to enter an interrupt function, and the time varies.
- **X6.** Variables defined in a CLA file have no initial value in a COFF build. In an EABI build they are
  zero when `source.map` lists their section under the zero-init records. On the CPU they are zero.
- **X7.** CLA code always runs from RAM. CPU code runs from flash unless it is placed in `.TI.ramfunc`.
- **X8.** The set-up of the message RAMs (`MemCfg_initSections`, `MSGxINIT`) fills them with 0. If the
  application writes a message RAM variable before it, the CLA never sees that value. On the CPU the value
  survives, and the application does something it never did before, such as driving a power stage. Keep what
  the CLA saw: set the variable to 0 at that place, with a comment, unless the user decides otherwise. Put it
  first in the report.
