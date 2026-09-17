<!-- draft:verified | prev:Tool---ticks.original.md -->

# Tool — ticks (`z88dk-ticks`)

Ticks is a command-line CPU emulator used to **run** small binaries and **count T-states**. Prefer it over wall-clock timing for library and benchmark work. It includes a debugger, hotspot histogram, and optional function profiler.

## Quick start

```text
zcc +test -vn prog.c -o prog.bin -m
z88dk-ticks -mz80 prog.bin
```

8085 binary (must match the CPU model):

```text
zcc +test -clib=8085 -vn prog.c -o prog.bin -m -lndos
z88dk-ticks -m8085 prog.bin
```

## Help path (important)

Do **not** use `z88dk-ticks -h`. The tool treats `-h` as an input file name and fails.

Run **`z88dk-ticks`** with no arguments to print usage.

## Capability summary

| Area | Live options (this tree) |
|------|---------------------------|
| CPUs | `-m8080`, `-m8085`, `-mvm1`, `-mgbz80`, `-mz80`, `-mz80_strict`, `-mz180`, `-mz80n`, `-mez80_z80`, `-mr800`, `-mkc160`, `-mkc160_z80`, Rabbit `-mr2ka` … `-mr6k` |
| Control | `-pc`, `-start`, `-end`, `-counter`, `-w`, `-trace`, `-d` / `-debug` debugger |
| Memory | `-l` load address, `-b` model, `-rom`, `-output` dump |
| Symbols | `-x` map/symbol file (use **before** `-start`/`-end` when symbols name those addresses) |
| I/O | `-iochar`, `-ide0`, `-ide1` |

Wrong CPU model → wrong illegal-opcode behaviour and wrong timings. Always match `-m…` to the binary.

### Corrected names (old wiki was wrong)

| Old wiki text | Live tool |
|---------------|-----------|
| `-gbz80` | **`-mgbz80`** |
| `-mz80-zxn` | **`-mz80n`** |
| `-mr2k` | **`-mr2ka`** |

On z80n, `push nnnn` stacks the immediate little-endian, the same as `ld hl,nnnn` then `push hl`. Match ticks to that hardware order.

---

## Timed region (preferred for performance)

Instrument C with TIMER labels (classic benchmarks under `support/benchmarks` already do):

```c
#ifdef TIMER
  #define TIMER_START() intrinsic_label(TIMER_START)
  #define TIMER_STOP()  intrinsic_label(TIMER_STOP)
#endif
```

Compile with a **map file** (`-m` on zcc), then bound the counter:

```text
zcc +test -clib=8085 -vn -DSTATIC -DTIMER -D__Z88DK -O2 prog.c -o prog.bin -m -lndos
z88dk-ticks -m8085 prog.bin -x prog.map \
  -start TIMER_START -end TIMER_STOP -counter 999999999999
```

| Detail | Why |
|--------|-----|
| `-x prog.map` | Resolves symbolic start/end; helps disassembly |
| `-counter` | Must exceed the expected cycle count or the run aborts early |
| Output | A **single integer**: cycles between start and end |

### Whole-program run

```text
z88dk-ticks -m8085 prog.bin
```

Prints suite / printf output, then a tick count. Use for **correctness**. Prefer TIMER bounds for **performance** so CRT and I/O do not dominate.

### Common timing pitfalls

1. Missing **`-m8085`** (or the matching CPU) on a non-Z80 binary.
2. Start/end swapped, or wrong label name (`TIMER_END` vs `TIMER_STOP`).
3. Counter too small → truncated measurement near the counter value.
4. Comparing different `zcc` lines (for example with/without `--opt-code-speed`) and blaming a library edit.
5. Historical published ticks vs today’s compiler/lib — remeasure both sides of a patch on the **same** toolchain when attributing a delta.

---

## Debugger + hotspots (PC histogram)

When a cycle count is bad, do not guess. Record **where** PCs burn cycles.

### Scriptable workflow

Write the `hotspots` file in the **current working directory**:

```text
printf 'hotspot on\nbreak TIMER_STOP\ncont\nquit\n' | \
  z88dk-ticks -m8085 -x prog.map -debug -start TIMER_START prog.bin \
    -counter 999999999999
```

On exit (or `quit`), ticks writes **`hotspots`**.

### `hotspots` file format

Whitespace-separated columns (conceptually):

```text
<hit_count>  <cycle_sum>  <disassembly including [addr]>
```

| Sort | Command |
|------|---------|
| By cycles | `sort -nrk2 hotspots \| head` |
| By hits | `sort -nrk1 hotspots \| head` |

### Aggregate to symbols

Map file addresses give symbol bases. Attribute each hotspot PC to the nearest preceding symbol, then roll up by:

- **symbol** (for example `l_long_div_0`, a loop label)
- **source file** from the map path field
- **category** (app C vs runtime vs math library)

First check after a “library is slower” claim: is the suspect symbol **in the map**?

```text
rg 'l_long_div_0' prog.map
```

If the symbol is missing, that routine cannot explain a TIMER delta.

### Useful debugger commands

Entered after `-debug` (or interactive debugger):

| Command | Role |
|---------|------|
| `hotspot on` / `off` | PC / cycle histogram |
| `break <addr\|label>` | Breakpoint (`b` alias) |
| `cont` | Continue |
| `step` / `next` | Single-step |
| `disassemble` | Disasm around PC |
| `registers` | CPU state |
| `print` / `examine` | Values / memory |
| `backtrace` / `frame` | Call stack when symbols allow |
| `profiler` | Function-level profile (needs debug symbols) |
| `trace` | Instruction trace (verbose; use sparingly) |
| `quit` | Exit (flush hotspots if enabled) |

Pipe commands on stdin for unattended runs. Keep the working directory intentional so `hotspots` lands where you expect.

`-script <file>` can also drive the console (see bare usage). Put `-x` before symbol-dependent options.

---

## A/B methodology (did this patch matter?)

1. **Hypothesis** — name the function or file you blame.
2. **Link check** — map / [z80nm](Tool---z80nm) must show that symbol in the timed binary.
3. **Controlled rebuild** — only that source differs; same `zcc` flags.
4. **Binary identity** — `cmp a.bin b.bin` or checksums; if identical, the patch cannot affect TIMER.
5. **Ticks** — same `-start` / `-end` / `-m` / `-counter`.
6. **Hotspots** — optional but decisive: top cycles by symbol or file.
7. **Correctness** — suite or small probe (see math suite under `test/suites/math`).

If a run **never hits `TIMER_STOP`**, suspect an infinite loop (debugger break at the loop is more useful than a larger counter alone).

---

## Classic benchmark recipes

Typical 8085 TIMER pattern (see each bench’s `z88dk-classic/readme.txt`):

```text
zcc +test -clib=8085 -vn -DSTATIC -DTIMER -D__Z88DK -O2 … \
  -o bench.bin -m -lndos
z88dk-ticks -m8085 bench.bin -x bench.map \
  -start TIMER_START -end TIMER_STOP -counter 999999999999
```

Publishable numbers: tree readmes under `support/benchmarks/` and wiki [Benchmarks](Benchmarks). Prefer numbers, sizes, and dates over marketing prose.

---

## Full usage (from bare `z88dk-ticks`)

```text
z88dk-ticks is derived from a silent Z80 emulator by Antonio Villena (v0.14c beta)

  z88dk-ticks [-x <file>] [-pc X] [-start X] [-end X] [-counter X] <input_file>

  <input_file>   File between 1 and 65536 bytes with Z80 machine code
  -trace         outputs register values and disassembly while executing
  -pc X          X in hexadecimal is the initial PC value
  -start X       X in hexadecimal is the PC condition to start the counter
  -end X         X in hexadecimal is the PC condition to exit
  -counter X     X in decimal is another condition to exit
  -int X         X in decimal are number of cycles for periodic interrupts
  -d             Enable debugger
  -v             Verbose logging
  -l X           Load file to address
  -b <model>     Memory model (zxn/zx/z180/msx)
  -m8080         Emulate an 8080
  -m8085         Emulate an 8085 (mostly)
  -mgbz80        Emulate a gbz80 (mostly)
  -mz80          Emulate a z80
  -mz80_strict   Emulate a z80
  -mz180         Emulate a z180
  -mr2ka         Emulate a Rabbit 2000
  -mr3k          Emulate a Rabbit 3000
  -mr4k          Emulate a Rabbit 4000
  -mr5k          Emulate a Rabbit 5000
  -mr6k          Emulate a Rabbit 6000
  -mz80n         Emulate a Spectrum Next z80n
  -mez80_z80     Emulate an ez80 (z80 mode)
  -mr800         Emulate a r800 (ticks may not be accurate)
  -mkc160        Emulate a kc160
  -mkc160_z80    Emulate a kc160 (z80 mode)
  -ide0 <file>    file to be ide device 0
  -ide1 <file>   Set file to be ide device 1
  -iochar X      Set port X to be character input/output
  -output <file> dumps the RAM content to a 64K file
  -rom X         write-protect memory, X in hexadecimal is first RAM address
  -w X           Maximum amount of running time (400000000 cycles per unit)
  -x <file>      Symbol or map file to read
  -script <file> Script file to run at the console
                 Use before -pc,-start,-end to enable symbols

  Default values for -pc, -start and -end are 0000 if omitted.
  When the program exits, it'll show the number of cycles between start and end trigger in decimal
```

## Source notes

`src/ticks/ticks.txt`: bare invocation prints help. Changelog: Rabbit 5k/6k (v2.4); r800 / r4k / kc160 earlier.

## Related

- [Benchmarks](Benchmarks)
- [Tool — zcc](Tool---zcc) (`-m` map files)
- [Tool — z80nm](Tool---z80nm) (prove a symbol is in a library)
- [Tool — dis](Tool-z88dk-dis)
- [tools](tools) (goal → tool map)
- Tree: `support/benchmarks/`, `test/suites/math/`, `src/ticks/`
