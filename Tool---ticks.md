<!-- draft:verified | prev:Tool---ticks.original.md -->

# Tool — ticks (`z88dk-ticks`)

Ticks is a command-line CPU emulator used to **run** small binaries and **count cycles**. It includes a debugger and can use map/symbol files.

## Quick start

```text
zcc +test -vn prog.c -o prog
z88dk-ticks -mz80 prog
```

With a map file and limited run:

```text
z88dk-ticks -x prog.map -mz80 prog
```

## Help path (important)

Do **not** use `z88dk-ticks -h`. The tool treats `-h` as an input file name and fails.

Run **`z88dk-ticks`** with no arguments to print usage.

## Capability summary

| Area | Live options (this tree) |
|------|---------------------------|
| CPUs | `-m8080`, `-m8085`, `-mgbz80`, `-mz80`, `-mz80_strict`, `-mz180`, `-mz80n`, `-mez80_z80`, `-mr800`, `-mkc160`, `-mkc160_z80`, Rabbit `-mr2ka` … `-mr6k` |
| Control | `-pc`, `-start`, `-end`, `-counter`, `-w`, `-trace`, `-d` debugger |
| Memory | `-l` load address, `-b` model, `-rom`, `-output` dump |
| Symbols | `-x` map/symbol file, `-script` |
| I/O | `-iochar`, `-ide0`, `-ide1` |

### Corrected names (old wiki was wrong)

| Old wiki text | Live tool |
|---------------|-----------|
| `-gbz80` | **`-mgbz80`** |
| `-mz80-zxn` | **`-mz80n`** |
| `-mr2k` | **`-mr2ka`** |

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

`src/ticks/ticks.txt`: entering the tool with no arguments prints help. That matches live behaviour. Do not use `-h` as a help flag.

Changelog: Rabbit **5k/6k** support in ticks (v2.4); r800 multiply and r4k/kc160 earlier (v2.3). Live CPU list is in the usage dump below.

## Timing notes

1. Default for `-pc`, `-start`, and `-end` is `0000` if omitted.
2. On exit, ticks prints the cycle count between start and end triggers.
3. Classic benchmarks often use `+test` binaries and labels such as `TIMER_START` / `TIMER_STOP` (see `support/benchmarks` and tooling skill).
4. For 8085 images use **`-m8085`**.

## Related

- [Benchmarks](Benchmarks)
- [Tool — zcc](Tool---zcc)
- [Tool — dis](Tool-z88dk-dis)
- Source: `src/ticks/`
